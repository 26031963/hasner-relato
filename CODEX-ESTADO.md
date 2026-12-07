# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 11:10** · publicado em **07/12/2026 11:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 11:10 · sessao 0186927ed6f9 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: vermelho | bloqueia 8 | proximo: restaurar a lavra no ato e rodar os grupos isolados | onde: app/ponto/services/cartorio.py:2370

Das 146 entradas, **126 são OBRA**, **1 reproduz a falha na base `e0455b932`** e **19 ficam [nao verificado]**. O número de bloqueios conta as oito causas atribuídas ao diff. Comparei as duas árvores locais e executei as verificações sem banco em memória. A reprodução no `main` e os resultados de uma nova suíte Django ficam [nao verificado]. `app/ponto/services/cartorio.py:2370`, `app/ponto/tests/test_cadastro_futuro_c5e.py:599`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`

| Causa | Classe | n | Testes (módulo.Classe) | Arquivo:linha | [nao verificado]
|---|---|---:|---|---|
| **1. Quarta leitura de relógio em `julgar_celula`.** O censo inteiro passa a acusar o cartório, inclusive enquanto testa mutantes de outros arquivos. | OBRA | 59 | `ponto.tests.test_cadastro_futuro_c5e.CatracaDoRelogioNoInteriorTest` | Diff `app/ponto/services/cartorio.py:2371`. Teste `app/ponto/tests/test_cadastro_futuro_c5e.py:380`, `:601`, `:630`, `:634`, `:644`, `:697`. |
| **2. A função do leitor recompilada por AST perdeu uma dependência.** O corpo novo chama `estado_da_lampada`, que só é importado no topo do módulo. | OBRA | 6 | `chamados.tests.test_e3_r3_c7_sem_banco.F1FixturesConhecidas` (3) e `.F2FixturesConhecidas` (3) | Diff `app/escala/services/leitor_celula.py:13`, `:121`. Teste `app/chamados/tests/test_e3_r3_c7_sem_banco.py:96`, `:117`, `:138`, `:158`, `:171`. O extrator executa só o nó da função em `app/chamados/tests/e4_apoio.py:7`. |
| **3. A lavra síncrona virou `on_commit` com retorno `None`.** A guarda dispara se houver **qualquer** colaborador registrado na transação e faltar a trava da empresa do alvo. As etapas seguintes leem a célula sem a lavra esperada. Na migração, a fixture perde a prova do plantio, o comando mede `descarimbaria=1` e faz rollback. O teste de colisão para antes, na falta das duas perguntas que o julgamento deveria abrir. | OBRA | 48 | **Migração e reversão (26)** — `chamados.tests.test_e1_c2_reversao_por_grupo.ReversaoPorGrupoTest` (4), `chamados.tests.test_e1_v13d_exportada_fora.MigrarExportadaForaTest` (2) e `.Codexv18MigrarTest` (1), `chamados.tests.test_e1_v15f.ConversaForaDoMigrarTest` (1), `.MatrizApplyTest` (2) e `.OrdemDeTravaMigrarTest` (6, incluindo 3 erros), `chamados.tests.test_e1_v15g.ReverterEspelhoDaIdaTest` (4), `chamados.tests.test_migrar_data_evento_dia_do_turno.CasoVelhoMaterializadaTest` (2) e `.CommandTest` (4, incluindo a colisão).<br>**Demais caminhos (22)** — `chamados.tests.test_limbo_nao_fecha_com_filho_no_defeito.LimboNaoFechaComFilhoNoDefeitoTest` (3), `chamados.tests.test_o44_tranca_nao_barra_o_toque.O44PisoDaEmissaoTest` (1), `ponto.tests.test_x1_folga_sem_adesao.FolgaSemAdesaoTest` (3), `ponto.tests.test_furo_cobranca_morta_reabre.CobrancaMortaReabre` (3), `ponto.tests.test_furo_parcial_sem_cobranca.CasoB_ChamadoDoDiaEspelhoDaCelula` (2), `ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest` (3), `ponto.tests.test_vigia_de_hora.EdnaNoLimboTest` (3), `ponto.tests.test_dst_l2_jz1_rejeita_justificativa.FechoPormRejeitaTest` (1), `ponto.tests.test_dst_l2_jz1_c3_lote_portao.FechoPormOcorrenciaTest` (1), `ponto.tests.test_e4b_c12_conversa.ConversaEmCobrancaTest` (2). | Diff `app/ponto/services/cartorio.py:2370`, `:2376`, `:2381`. Migração: fixture comum em `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:55`, `:80`, `:192`, com trava em `app/chamados/models.py:3379` e rollback em `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:271`. Chamado terminal: `app/chamados/signals.py:118`, `:230` e `app/chamados/services/disputa_emissao.py:2056`. Asserções: `app/chamados/tests/test_limbo_nao_fecha_com_filho_no_defeito.py:81`; `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:645`; `app/ponto/tests/test_x1_folga_sem_adesao.py:71`, `:332`; `app/ponto/tests/test_furo_cobranca_morta_reabre.py:54`, `:65`, `:94`; `app/ponto/tests/test_furo_parcial_sem_cobranca.py:117`, `:152`; `app/ponto/tests/test_cxr_tela_le_o_motor.py:362`, `:377`, `:388`; `app/ponto/tests/test_vigia_de_hora.py:191`, `:199`, `:205`, `:213`; `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:142`, `:160`; `app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:231`, com trava em `app/ponto/services/justificativa.py:129`, `:141`; `app/ponto/tests/test_e4b_c12_conversa.py:96`, `:182`, `:208`, com trava e chamada da lavra em `app/ponto/portas/celula.py:703`, `:756`, `:534`. |
| **4. C6 passou a exigir o alinhamento do turno inteiro para conferir a luz de uma ponta nominal.** Uma ata com apenas `hf` e sua lâmpada perde uma resposta antes conclusiva. Com essa entrada, o corpo antigo retorna `True` e o novo retorna `None`. O C6 então mantém a pergunta viva e pode recusar o carimbo antes da guarda `par_ato_coluna`. | OBRA | 7 | `chamados.tests.test_e4c_f5_a1c_passagem_da_ausencia.PassagemDaAusenciaTest` (3), `chamados.tests.test_e4c_f5_guarda_par_s143.GuardaParS143Test` (2), `chamados.tests.test_e4c_f5_volta3_ausencia.AusenciaVolta3Test` (1), `chamados.tests.test_e4c_f5_c4_red.HorizonteDoCarimboTest` (1) | Diff `app/chamados/juizes.py:1533`, `:1536`, `:1625`. Recusa `app/ponto/management/commands/gerar_celulas.py:46`, `app/ponto/juiz_batida.py:253`, `app/chamados/models.py:3739`. Testes `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:52`, `:150`, `:289`, `:464`; `app/chamados/tests/test_e4c_f5_guarda_par_s143.py:32`, `:49`; `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:230`; `app/chamados/tests/test_e4c_f5_c4_red.py:285`, `:324`, `:335`. |
| **5. O adaptador escondeu os dois produtores de insumo na chamada ao supra-juiz.** A chamada passou a receber `dia_julgado` e `**cadastro` já prontos. As catracas exigem `com_insumo_dia_sem_trabalho(...)` e `**_cadastro(...)` no ponto da chamada. | OBRA | 2 | `ponto.tests.test_fnd_pergunta_a_juiza.ChamadoresPassamPeloCarregadorTest`, `ponto.tests.test_f1c4_3_supra_pergunta_ao_juiz.CatracaProdutoresDoDictTest` | Diff `app/ponto/services/cartorio.py:1322`, `:1323`, `:1437`, `:1672`. Testes `app/ponto/tests/test_fnd_pergunta_a_juiza.py:167`, `app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:227`. |
| **6. O `try/finally` do ato ficou dentro de `ExitStack`.** O dreno continua no corpo, mas o selo o procura no topo e o mutante textual perdeu a âncora. | OBRA | 2 | `ponto.tests.test_out_do_lote.EstruturaTest` — `test_toda_chave_do_ato_sai_no_finally`, `test_MORDE_finally_sem_o_dreno` | Diff `app/ponto/services/cartorio.py:1061`, `:1220`. Teste `app/ponto/tests/test_out_do_lote.py:178`, `:204`, `:259`, `:261`. |
| **7. `out` passou a escapar pelas duas formas que o censo acusa.** O retorno direto expõe o dicionário e `_kw.update(...)` torna `_kw` um uso fora dos repasses aceitos. O censo em memória apontou as mesmas linhas do anexo. | OBRA | 1 | `ponto.tests.test_out_do_lote.EstruturaTest` — `test_chaves_do_ato_sao_exatamente_as_medidas` | Diff `app/ponto/services/cartorio.py:1072`, `:1073`, `:1075`. Teste `app/ponto/tests/test_out_do_lote.py:78`, `:98`, `:199`. |
| **8. A publicação da precedência saiu da borda K6.** O teste substitui `julgar_colab` pelo produtor de uma linha de saída. A precedência passou para dentro dele e a borda chamou `write` sem a publicar. | OBRA | 1 | `ponto.tests.test_a_tela_v18_protestos_gravado.PrecedenciaNaoDependeDoWriteTest` | Diff `app/ponto/services/cartorio.py:1212`, `:1218`, `:2399`, `:2407`. Teste `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:348`, `:362`, `:369`. |
| **O registro da Fatia 2 está ausente do `RELATO.md` lido pelo teste.** Reproduzi a primeira asserção em ambas as cópias com a mesma falta de `url_autorizar_marcados`. O método e o `RELATO.md` são iguais entre as duas árvores. | BASE em `e0455b932` · `main` [nao verificado] | 1 | `ponto.tests.test_tela_gestao_he_fatia2_lote_limite.Fatia2RegistroTest` | `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60`, `:254`, `:257`. O histórico local registra essa falha na base em `app/docs/RELATO.md:664`. |
| **O vigia e o julgamento direto deixam o noturno sem perguntas vencidas.** Um caso registra três candidatas e zero julgadas. Falta confirmar qual guarda interrompeu a lavra nesses sete casos. | [nao verificado] | 7 | `chamados.tests.test_pergunta_do_dia_em_curso.TetoPorInstanteParaToda_a_Data` | `app/chamados/tests/test_pergunta_do_dia_em_curso.py:342`, `:346`, `:358`, `:386`, `:392`, `:400`, `:435`; `app/ponto/services/vigia_de_hora.py:183`; possíveis pontos do diff em `app/ponto/services/cartorio.py:1596`, `:1670`, `:2370`. |
| **A declaração falha antes de testar a guarda do reparo.** Cinco entradas retornam `indeterminado` e a noturna retorna `nao_casa`. Falta identificar a primeira divergência da ata ou do casamento. | [nao verificado] | 6 | `chamados.tests.test_o330_plantio_nao_abre_turno.ReparoNaoAbreTurnoTest` | `app/chamados/tests/test_o330_plantio_nao_abre_turno.py:111`, `:112`, `:150`, `:173`, `:188`, `:205`, `:227`, `:240`; `app/chamados/services/declaracao_texto.py:101`, `:127`, `:347`, `:354`. |
| **O passe retroativo emite onde a fixture esperava que a lavra absolvesse.** O dry e o apply consultam a mesma absolvição. Falta a ata efetiva para distinguir lavra ausente de veredito alterado pelo sem-par. | [nao verificado] | 2 | `ponto.tests.test_passe_turno_aberto_retroativo.PasseTurnoAbertoRetroativoTest` | `app/ponto/tests/test_passe_turno_aberto_retroativo.py:57`, `:118`, `:153`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:134`, `:174`; diff candidato `app/chamados/juizes.py:568`. |
| **A célula do controle ficou sem `status_dia=folga_trabalhada`.** A asserção falha antes da troca. | [nao verificado] | 1 | `ponto.tests.test_o10b_editar_dia_troca.Golden` | `app/ponto/tests/test_o10b_editar_dia_troca.py:119`, `:175`; `app/ponto/status_dia.py:157`. |
| **O retrato conserva `espelho_furo` depois do nascimento do chamado.** O fio mudou para Admin. Falta confirmar por que a relavra esperada ficou ausente. | [nao verificado] | 1 | `folha.tests.test_haiku_fora_da_folha.GoldenDonoDoBloqueadoTest` | `app/folha/tests/test_haiku_fora_da_folha.py:606`, `:619`; `app/chamados/signals.py:230`. |
| **A célula ficou sem `nunca_bateu` com apenas uma batida retratada.** A falha ocorre na leitura do veredito gravado, antes da asserção do rótulo. | [nao verificado] | 1 | `folha.tests.test_retrato_por_que_por_dia.RotuloDizSoOQueOProdutorGaranteTest` | `app/folha/tests/test_retrato_por_que_por_dia.py:1694`, `:1699`; diff no caminho de lavra `app/ponto/services/cartorio.py:1437`, `:1463`. |
| **O vigia publica `porta_acao` para o caso esperado sem porta.** A pergunta continuou viva. Falta identificar qual leitura publicou a ação. | [nao verificado] | 1 | `chamados.tests.test_o261e_f2_ramo_e_i20.FechoSemCredorRamoEI20Test` | `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:185`, `:193`, `:206`. |
| **Total** | | **146** | | |

### Catraca e exceções

- **A catraca morde um arquivo alterado, `app/ponto/services/cartorio.py`.** A linha nova é `agora = agora or _tz.localtime(_tz.now())`, em **`:2371`**. O que conta ali é `_tz.now()`. A chamada de `localtime` recebe um instante. `localdate()` já existia na base. O censo em memória encontrou `localdate` e dois `now` na base, e `localdate` e três `now` na obra. A classe teve 59 falhas na obra e zero na base. Os mutantes de `vinculo.py` e `pos_vinculo.py` produziram a acusação esperada mais o excesso do cartório. `app/ponto/tests/test_cadastro_futuro_c5e.py:380`, `:569`, `:582`, `:620`, `:689`; `app/ponto/services/cartorio.py:2352`, `:2371`, `:2390`, `:2399`.
- **`test_e1_v15f`, 3 erros.** `ValueError: not enough values to unpack (expected 1, got 0)` ao desempacotar `Path(self.dir).glob('reversao_*.json')`. O teste chegou ao `glob` porque a ida reportou contagens da simulação. A guarda do comando fez rollback e o ramo que escreve o JSON ficou fora da execução. O gatilho mostrado nas falhas da mesma fixture é `descarimbaria=1`, com `delta=0` e `erros=0`. `app/chamados/tests/test_e1_v15f.py:221`, `:222`, `:249`, `:250`, `:262`, `:263`; `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:250`, `:263`, `:271`, `:278`.
- **`test_e3_r3_c7_sem_banco`, 6 erros.** `NameError: name 'estado_da_lampada' is not defined`. `_celulas_da_ata` recebe um namespace com dois dublês, e `funcao(...)` compila só o corpo selecionado. O import de módulo fica de fora. Reproduzido seis vezes na obra e zero na base. `app/chamados/tests/test_e3_r3_c7_sem_banco.py:96`, `:97`; `app/chamados/tests/e4_apoio.py:7`, `:18`; `app/escala/services/leitor_celula.py:13`, `:121`.
- **`test_limbo_nao_fecha_com_filho_no_defeito`, 3 erros.** `chamados.models.PerguntaDisputa.DoesNotExist` no `.get()` da pergunta `orfao_14h`. O filho nasce `resolvido`, o receiver S143 registra a trava antes do receiver do cartório, e a lavra que abriria a pergunta fica para o commit. A fixture consulta a pergunta antes de chamar o detector que os três testes pretendem avaliar. `app/chamados/tests/test_limbo_nao_fecha_com_filho_no_defeito.py:72`, `:81`, `:90`, `:97`, `:106`, `:116`; `app/chamados/signals.py:118`, `:230`; `app/chamados/services/disputa_emissao.py:2056`; `app/ponto/services/cartorio.py:1145`, `:2370`.

### Cura na origem

1. **Relógio.** Resolva `agora` uma vez na entrada de `julgar_celula` e derive `hoje` desse instante. Use o mesmo valor no teto, na lavra e no callback, inclusive quando o chamador injeta o instante. `app/ponto/services/cartorio.py:2352`, `:2371`, `:2390`, `:2399`.
2. **Leitor da ata.** Importe `estado_da_lampada` dentro de `_celulas_da_ata`, onde o corpo isolado também resolve a dependência. Preserve o triestado e a leitura legada no helper único. `app/escala/services/leitor_celula.py:116`, `:121`; `app/ponto/marcos.py:20`; `app/chamados/tests/e4_apoio.py:7`.
3. **Ordem das travas.** Adquira Empresa → Colaborador na borda dos atos que precisam da lavra síncrona. Relia a célula sob essa ordem e publique ata, perguntas e fechos antes das leituras que dependem deles. Quando um consumidor puder trabalhar depois, adie a unidade inteira com o evento pendente até concluir a lavra. `app/folha/export.py:599`; `app/ponto/services/cartorio.py:1049`, `:2370`; `app/ponto/portas/celula.py:703`, `:755`; `app/chamados/reconciliador.py:1613`.
4. **Luz nominal no C6.** Leia a ocorrência da ponta cobrada com a prova que a ata realmente contém. Preserve a resposta conclusiva para uma ponta nominal única e comprovada, e use a posição para resolver repetições quando a ata as distingue. Preserve `None` na ambiguidade e a leitura própria de `batida_sem_par`. `app/chamados/juizes.py:1032`, `:1053`, `:1533`; `app/ponto/juiz_batida.py:253`.
5. **Insumos do supra-juiz.** Faça o adaptador receber os dados da célula e do dia. No único ponto de chamada, construa `com_insumo_dia_sem_trabalho(...)` e expanda `**_cadastro(data)` diretamente, usando o carregador já cacheado. `app/ponto/services/cartorio.py:1264`, `:1322`, `:1437`, `:1672`.
6. **Dreno do ato.** Reponha o `try/finally` no topo de `julgar_colab` e organize o contexto transacional de modo que o dreno e a restauração do estado rodem antes da liberação da transação, inclusive nas saídas antecipadas. `app/ponto/services/cartorio.py:1061`, `:1220`; `app/ponto/tests/test_out_do_lote.py:173`, `:258`.
7. **Passagem de `out`.** Passe `out` explicitamente aos corpos que o recebem. Monte os argumentos de trava sem mutar um dicionário que carrega `out` e preserve o contrato de retorno quando a releitura encontrar zero células. `app/ponto/services/cartorio.py:1069`, `:1073`, `:1075`, `:1179`; `app/ponto/tests/test_out_do_lote.py:78`.
8. **Precedência antes do log.** Faça a borda de `julgar_celula` possuir a sequência julgamento → precedência → `write`. Use a célula relida sob a trava, respeite a guarda de competência entregue e solte o buffer após a publicação. `app/ponto/services/cartorio.py:1212`, `:2393`, `:2407`; `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:344`.

### Prova de base para o pouso [nao verificado]

- **Fatia 2.** No `main` exato do pouso, rode `bin/suite.sh --dir <main> --only "ponto.tests.test_tela_gestao_he_fatia2_lote_limite.Fatia2RegistroTest" --parallel 1`. Compare a primeira asserção e o nome ausente com os da candidata. A igualdade em `e0455b932` está demonstrada para a primeira asserção. A igualdade no `main` atual fica [nao verificado]. `bin/suite.sh:226`; `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `:257`.
- **Alarme.** Está fora das 146 entradas do recorte. Para aplicar a exceção, rode `bin/tests/test_alarme_vigia_a_sessao.sh` isolado no `main` com o mesmo invólucro de host da candidata. O código consulta `crontab -l`, e o relato local registra um vermelho anterior com `/run` isolado pelo `bwrap`. O resultado desse par de execuções fica [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:30`, `:34`; `bin/suite_impacto_host.sh:47`; `app/docs/RELATO.md:271`, `:272`.

## 07/12 11:03 · sessao 01406ba22abb · PAR-PELO-TURNO · construtor · origem=Code

Recompus a obra na cópia e registrei os conflitos, as causas dos 10 resultados e os mutantes em [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1).

No ensaio geométrico do col297, as duas batidas da madrugada ficaram no turno de **21/09**, fora da competência encerrada em 20/09. No caso do card, o par **12:50 → 21:20** já estava fechado antes de O68b. [Caso do PDF](/home/ronald/wt-codex-par-pelo-turno-104635/app/relatorios/tests/test_pdf_sem_regra_propria.py:127) · [Caso do card](/home/ronald/wt-codex-par-pelo-turno-104635/app/api/tests/test_espelho_app_fonte_e_geometria.py:292)

As verificações locais sem banco passaram. A suíte Django completa, os RED com banco e a certificação por Code e opus seguem **[nao verificado]**. [Registro das verificações](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:37) [nao verificado]

## 07/12 11:02 · sessao db3cd3937a4a · ACORDA-FATIA2-0612 · construtor · origem=Code

**Cura c8 implementada na cópia.** `PROXIMO.md` e lançadores voltaram a contar como escrita posterior nas duas listas de rc, com a folga de 5 s. A trava nomeada continua valendo com mtime recuado. [Juiz](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:250) [Selo](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:535)

Os quatro selos deram **rc 0**: `test_colher_rc.sh`, `test_rc_sem_colher.sh`, `test_acorda.sh` e `test_disjuntor.sh`. O último foi confirmado em espelho isolado com `python3 -B`. A primeira execução no espelho gerou bytecode na cópia. Removi o arquivo e a varredura após a reexecução encontrou zero `.pyc`. O `r.md` registra **vermelho** pela regra de descarte do brief. [Placar e incidente](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:44)

Sete casos falharam na base c7 pelo motivo esperado. Os mutantes excluíram `PROXIMO.md` do mtime comum, retiraram o marco terminal das listas de rc, combinaram esses dois cortes, excluíram lançadores `.sh` ou desligaram a trava nomeada. Todos falharam pelas asserções registradas. A certificação cabe ao Code e ao opus. [RED e mutantes](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:24)

No armado posterior vencido, a espera ainda acorda por `OBRA PARADA`. O `vercodex` instalado ficou [nao verificado]. O commit ficou pendente pela proibição explícita do brief, com o corpo `LEI-AKITA` preparado. [Leitores](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:38) [Corpo do commit](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:55) [nao verificado]

## 07/12 11:02 · sessao cdf1c141d97f · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a sonda corrigida em leitura na comp 2026-11 | onde: agregado_c4.txt:4

A c4 registrou **1.300 ocorrências**, 855 na empresa 2, 401 na 3 e 44 na 4. O agregado registra zero erros globais e zero empresas com falha na carga inicial do universo. A c4 soma ocorrências, inclusive duas no mesmo dia quando A e B falham. A distribuição por exceção, linha e causa em produção continua **[nao verificado]**. `agregado_c4.txt:1–4`, `sonda_c4.py:51–62`, `sonda_c4.py:386–406`, `sonda_c4.py:448–467`.

### Caminhos da c4

| Caminho | O que o código permite afirmar |
|---|---|
| Instrumentação | `registrar` conserva só a empresa no agregado. A saída opcional inclui identificador individual e procura a origem apenas nos quadros da sonda. As chamadas com `Insumo(...)` construído diretamente chegam sem traceback. Ao terminar, `emitir` imprime o total e retorna normalmente mesmo com erros. `sonda_c4.py:37–62`, `sonda_c4.py:368`, `sonda_c4.py:528`, `sonda_c4.py:448–467`, `sonda_c4.py:571–574`. |
| Inicialização e insumos | `Insumo` pode sair da guarda da geometria, do import vedado ou da validação do TSV. A leitura também pode propagar `OSError`, `UnicodeDecodeError` ou `csv.Error`. O exemplo sintético tem zero linhas `0025`. A cópia contém os dois imports locais e os três usos do limiar esperados pela c4. `sonda_c4.py:66–108`, `sonda_c4.py:548–574`, `formato_sintetico.tsv:2–4`, `app/ponto/turnos.py:1447–1450`, `app/ponto/turnos.py:1708–1712`. |
| Carga e leitura | As capturas de universo, pareamento, marcos, régua, gravado e colaborador aceitam qualquer `Exception`. Exemplos concretos são `Empresa.DoesNotExist` na busca da empresa, `KeyError` se um ID carregado no universo faltar em `in_bulk`, e `ValueError` no parse de hora incompatível com o DNA. A guarda de `TypeError` de `regua_para` exige `date`, tipo que a c4 já passa. A guarda de chaves de `turnos_do_colab` também existe, mas a c4 chama o leitor sem esse argumento. `sonda_c4.py:339–381`, `sonda_c4.py:415–420`, `sonda_c4.py:484–493`, `sonda_c4.py:535–540`, `app/escala/utils.py:19–24`, `app/escala/utils.py:103–107`, `app/core/regua_cct.py:317–320`, `app/ponto/turnos.py:1862–1877`. |
| Cadastro, batida e referência | A c4 registra como erro fase indeterminada, marcos ausentes, pausa incompleta, inválida ou sobreposta, duração sem modelo ou maior que o trecho, turno sem par ou invertido, pausa sem correspondência ou ambígua, regime/CCT/ciclo sem resolução e casamento ambíguo por nome. Dia sem célula e colaborador sem vínculo no recorte precisam de contadores próprios. Dia sem lavratura também é ausência de referência. `sonda_c4.py:138–193`, `sonda_c4.py:197–235`, `sonda_c4.py:262`, `sonda_c4.py:285–291`, `sonda_c4.py:368`, `sonda_c4.py:528`, `app/docs/LEIS.md:122`, `app/escala/alimentacao.py:240–259`, `app/ponto/services/dia_pago.py:947–959`. |
| Defeitos de cálculo ou cobertura | O casamento guloso pode recusar dois pares que, avaliados juntos, têm uma atribuição única. O leitor genérico de duração pode retornar a extensão dos campos horários do modelo mesmo quando o modo efetivo é duração. A c4 usa a falta de pausa de **B** para colocar um **A** exato na faixa. Também soma B só onde havia célula, podendo comparar uma previsão parcial com um gabarito mensal. `sonda_c4.py:185–193`, `sonda_c4.py:217–238`, `sonda_c4.py:408–423`, `sonda_c4.py:435–436`, `app/ponto/juiz_batida.py:129–152`, `app/escala/models.py:326–345`, `app/escala/models.py:1080–1107`. |

A sonda abaixo usa o vínculo vigente para a previsão quando falta célula, registra essa ausência e só compara B se todos os dias considerados tiverem resultado. A população inclui também quem tem apenas `DiaPago` e quem aparece na margem de batidas com turno atribuído à competência. `dias_dif_b=NA` fica explícito porque o TSV fornece uma referência por colaborador e rubrica, sem data. A guarda da c4 para CCT de 60 minutos sem parâmetro para o ciclo vira uma pendência de cobertura. `app/escala/alimentacao.py:240–259`, `app/escala/models.py:1080–1107`, `app/ponto/turnos.py:1846–1877`, `app/ponto/turnos.py:3207–3213`, `formato_sintetico.tsv:1`, `sonda_c4.py:289–291`, `app/core/models.py:45–48`.

Em memória, conferi a compilação da geometria transformada e 13 casos sintéticos dos trechos de pausa e janela. A execução integrada, os novos totais e a identidade Git da cópia disponibilizada estão **[nao verificado]**. `app/ponto/turnos.py:1447–1450`, `app/ponto/turnos.py:1708–1712`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:117`.

```python
import ast
import builtins
import csv
import inspect
import io
import logging
import re
import unicodedata
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from hashlib import sha256
from pathlib import Path
from unittest.mock import patch


ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
DIAS = tuple(INI + timedelta(days=i) for i in range((FIM - INI).days + 1))
EMPRESAS_TSV = {"ja": 2, "jsp": 3, "g3": 4}
EMPRESAS = tuple(EMPRESAS_TSV.values())
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
PREC_DIA = Decimal("0.000001")
MIN_DIA = 1440
MOTOR_MODULO = "ponto.motor_calculo_v2"
ERROS = Counter()
IMPORT_ORIGINAL = builtins.__import__

CAMPOS = (
    "colabs", "dif_a", "dias_dif_a", "dif_b", "dias_dif_b",
    "dias_comparados_a", "colabs_comparados_b", "colabs_b_sem_calculo",
    "sem_horario_cadastrado", "dias_sem_horario_a", "dias_sem_horario_b",
    "dif_a_sem_horario_fora", "dif_a_sem_horario_faixa",
    "dif_b_sem_horario_fora", "dif_b_sem_horario_faixa",
    "dias_sem_celula", "dias_sem_vinculo", "colabs_sem_escala",
    "dias_fase_indeterminada", "dias_sem_marcos_previstos",
    "dias_dna_invalido", "dias_modo_pausa_ausente", "dias_pausa_sem_modelo",
    "dias_pausa_incompleta", "dias_pausa_fora_jornada", "dias_pausa_sobreposta",
    "dias_pausa_ambigua", "dias_pausa_fora_envelope", "dias_duracao_excede_trecho",
    "dias_batida_sem_par", "dias_bordas_invertidas",
    "dias_sem_regime", "dias_cct_sem_aplicacao", "dias_cct_ambigua",
    "dias_sem_ciclo", "dias_hora_cct_sem_parametro", "dias_sem_lavratura",
    "sem_gabarito", "gabarito_ambiguo", "nome_sem_chave_gabarito",
    "colabs_nao_carregados", "janela_divergente", "rubrica_incompativel", "erros",
)


class Insumo(ValueError):
    pass


class Pendencia(ValueError):
    pass


class DependenciaProibida(ImportError):
    pass


class Silencio(io.TextIOBase):
    def write(self, mensagem):
        return len(mensagem)


def registrar(empresa, exc):
    quadro = exc.__traceback__
    while quadro.tb_next is not None:
        quadro = quadro.tb_next

    frame = quadro.tb_frame
    origem = frame.f_code.co_filename
    if frame.f_globals is globals():
        arquivo = "sonda.py"
    elif "/app/" in origem:
        arquivo = "app/" + origem.rsplit("/app/", 1)[1]
    elif "/site-packages/" in origem:
        arquivo = origem.rsplit("/site-packages/", 1)[1]
    else:
        arquivo = Path(origem).name.strip("<>")
    ERROS[(empresa, type(exc).__name__, arquivo, quadro.tb_lineno)] += 1


def tentar(empresa, operacao, *args, pendencias=None):
    try:
        return operacao(*args)
    except Pendencia as exc:
        if pendencias is None:
            registrar(empresa, exc)
        else:
            pendencias.add(exc.args[0])
    except Exception as exc:
        registrar(empresa, exc)
    return None


def importar_sem_motor(nome, globais=None, locais=None, fromlist=(), level=0):
    if (nome in (MOTOR_MODULO, "motor_calculo_v2")
            or nome.startswith(MOTOR_MODULO + ".")
            or "motor_calculo_v2" in (fromlist or ())):
        raise DependenciaProibida()
    return IMPORT_ORIGINAL(nome, globais, locais, fromlist, level)


class GeometriaSemMotor(ast.NodeTransformer):
    def __init__(self):
        self.imports = self.limiares = 0

    def visit_ImportFrom(self, no):
        if no.module == MOTOR_MODULO and no.level == 0:
            if [(a.name, a.asname) for a in no.names] != [("MotorBase", "_MB")]:
                raise Insumo("importacao da geometria mudou")
            self.imports += 1
            return ast.copy_location(ast.Pass(), no)
        return no

    def visit_Attribute(self, no):
        if (isinstance(no.value, ast.Name) and no.value.id == "_MB"
                and no.attr == "CADASTRO_NAO_DESCREVE_MIN"):
            self.limiares += 1
            # L-084, app/docs/LEIS.md:116
            return ast.copy_location(ast.Constant(180), no)
        return self.generic_visit(no)


def geometria():
    fonte = inspect.getsource(turnos)
    arvore = ast.parse(fonte, turnos.__file__)
    transformador = GeometriaSemMotor()
    arvore = transformador.visit(arvore)
    if (transformador.imports, transformador.limiares) != (2, 3):
        raise Insumo("revisar geometria da copia")
    escopo = {
        "__name__": turnos.__name__,
        "__package__": turnos.__package__,
        "__file__": turnos.__file__,
    }
    exec(compile(arvore, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def ler_gabarito():
    texto = globals().get("GAB_TSV")
    entrada = (open(GAB, "r", encoding="utf-8-sig", newline="")
               if texto is None else io.StringIO(texto.removeprefix("\ufeff"), newline=""))
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for linha in leitor:
            if None in linha or any(v is None for v in linha.values()):
                raise Insumo("numero de campos TSV invalido")
            if linha["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = EMPRESAS_TSV.get(linha["empresa"].strip())
            if empresa is None:
                raise Insumo("empresa TSV sem mapa")
            nome_hash = linha["nome_sha256"].strip().lower()
            ref = linha["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo("hash TSV invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo("referencia TSV invalida")
            valores[empresa, nome_hash].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem rubrica 0025")
    return valores


def chave_gabarito(nome):
    normalizado = unicodedata.normalize("NFKD", nome or "")
    normalizado = "".join(c for c in normalizado if not unicodedata.combining(c))
    normalizado = " ".join(normalizado.upper().split())
    if not normalizado:
        raise Pendencia("nome_sem_chave_gabarito")
    return sha256(normalizado.encode("utf-8")).hexdigest()


def ids_de(consulta):
    return set(consulta.order_by().values_list("colaborador_id", flat=True).distinct())


def universo(empresa):
    filtro = {"colaborador__empresa": empresa}
    batidas = turnos.batidas_apuraveis(None).filter(**filtro)
    periodo = (INI, FIM)
    base = ids_de(batidas.filter(timestamp__date__range=periodo))
    base.update(ids_de(CelulaDia.objects.filter(data__range=periodo, **filtro)))
    base.update(ids_de(FechamentoMensal.objects.filter(ano=ANO, mes=MES, **filtro)))
    base.update(ids_de(DiaPago.objects.filter(
        ano=ANO, mes=MES, versao="motor", tipo=DiaPago.TIPO_DIA,
        data__range=periodo, **filtro,
    )))
    margem = ids_de(batidas.filter(timestamp__date__range=turnos.janela_com_pad(INI, FIM)))
    return base, margem - base


def minuto(instante):
    if timezone.is_aware(instante):
        instante = timezone.localtime(instante)
    return instante.date().toordinal() * MIN_DIA + instante.hour * 60 + instante.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def hora_dna(valor):
    try:
        h, m = valor.split(":")
        return time(int(h), int(m))
    except (AttributeError, ValueError, TypeError) as exc:
        raise Pendencia("dias_dna_invalido") from exc


def dna_do_dia(celula):
    if celula is None or celula.dna is None:
        return {}
    if not isinstance(celula.dna, dict):
        raise Pendencia("dias_dna_invalido")
    return celula.dna


def cadastro_do_dia(dia, celula, tipo, dna):
    if celula is not None:
        marcos = dna.get("marcos")
        if marcos is not None and not isinstance(marcos, dict):
            raise Pendencia("dias_dna_invalido")
        horas = {
            chave: hora_dna(hora)
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [(horas.get(a), horas.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA]
        livre = dna.get("intervalo_livre")
    elif tipo is not None:
        hi, hf, pi, pf = tipo.marcos_do_dia(dia)
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
        pausas = [(pi, pf)]
        if not livre and not tipo._override_do_dia(dia):
            pausas = [(getattr(tipo, a), getattr(tipo, z))
                      for a, z in tipo.PARES_PAUSA_CADASTRO]
    else:
        return None, [], 0

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)

    fixas = []
    for inicio, fim in pausas:
        if inicio is None and fim is None:
            continue
        if inicio is None or fim is None or bordas is None:
            raise Pendencia("dias_pausa_incompleta")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not bordas[0] <= a < z <= bordas[1]:
            raise Pendencia("dias_pausa_fora_jornada")
        if fixas and a < fixas[-1][1]:
            raise Pendencia("dias_pausa_sobreposta")
        fixas.append((a, z))

    if fixas:
        return bordas, fixas, 0
    if livre is None:
        raise Pendencia("dias_modo_pausa_ausente")
    if not isinstance(livre, bool):
        raise Pendencia("dias_dna_invalido")
    if livre and tipo is None:
        raise Pendencia("dias_pausa_sem_modelo")
    duracao = int(tipo.intervalo_duracao_min or 0) if livre else 0
    return bordas, fixas, duracao


def turnos_por_dia(calcular, colab):
    por_dia = defaultdict(list)
    for turno in calcular(colab, INI, FIM):
        por_dia[turno.data_turno].append(turno)
    return por_dia


def batidas_do_dia(do_dia):
    posicional = turnos._borda_posicional(do_dia)
    if posicional is not None:
        primeiro, ultimo, (a, z) = posicional
        return ([(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
                [(minuto(a.timestamp), minuto(z.timestamp))])

    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise Pendencia("dias_batida_sem_par")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise Pendencia("dias_bordas_invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def minutos_em(intervalos):
    return {m for a, z in intervalos for m in range(a, z)}


def pausas_pelas_batidas(reais, fixas, duracao):
    if not fixas:
        return reais, max(0, duracao - len(minutos_em(reais)))

    # Maximiza os casamentos em ordem, sem reaproveitar uma pausa real.
    # Se escolhas diferentes deixam as mesmas janelas ausentes, o desconto é o mesmo.
    estados = {(0, ())}
    for a, z in fixas:
        proximas = set()
        for inicio, ausentes in estados:
            proximas.add((inicio, ausentes + ((a, z),)))
            for j in range(inicio, len(reais)):
                r, s = reais[j]
                if abs(r - a) <= 90 and abs(s - z) <= 90:
                    proximas.add((j + 1, ausentes))
        estados = proximas

    menor_falta = min(len(ausentes) for _, ausentes in estados)
    faltantes = {ausentes for _, ausentes in estados if len(ausentes) == menor_falta}
    if len(faltantes) != 1:
        raise Pendencia("dias_pausa_ambigua")
    ausentes, = faltantes
    if ausentes and len(reais) > len(fixas) - menor_falta:
        raise Pendencia("dias_pausa_fora_envelope")
    return [*reais, *ausentes], 0


def minutos_noturnos(dia, trechos, pausas, falta, prorrogacao):
    base = dia.toordinal() * MIN_DIA
    virada = base + MIN_DIA
    cinco = virada + 300
    janela = range(base + 1320, cinco)
    descanso = minutos_em(pausas)
    trabalho, noite, extensoes = set(), set(), []
    for a, z in trechos:
        trecho = set(range(a, z)) - descanso
        trabalho.update(trecho)
        noite.update(trecho.intersection(janela))
        if prorrogacao and a < cinco < z:
            gatilho = trecho.intersection(range(virada, cinco))
            cauda = trecho.intersection(range(cinco, z))
            if gatilho and cauda:
                extensoes.append((gatilho, cauda))

    completa = noite.union(*(cauda for _, cauda in extensoes))
    if not falta:
        return len(completa)
    if falta > len(trabalho):
        raise Pendencia("dias_duracao_excede_trecho")
    minimo = max(0, len(completa) - falta)
    maximo = min(len(completa), len(trabalho) - falta)
    for removidos, _ in extensoes:
        if len(removidos) <= falta:
            restante = noite.union(*(cauda for gatilho, cauda in extensoes
                                      if not gatilho <= removidos))
            minimo = min(minimo, max(0, len(restante) - falta))
    return minimo, maximo


def minutos_legais(dia, trechos, pausas, falta, regua, ciclo, regime):
    relogio = minutos_noturnos(
        dia, trechos, pausas, falta, regua["prorrogacao_noturna_pos5h"],
    )
    faixa = isinstance(relogio, tuple)
    valores = relogio if faixa else (relogio,)
    if max(valores) == 0:
        return (ZERO, ZERO) if faixa else ZERO

    fonte = regua["fonte"]
    if regime != "clt" and regua["regua_excedente"] != "legais":
        if regime != "cct":
            raise Pendencia("dias_sem_regime")
        if fonte.startswith("legal (empresa cct, empate"):
            raise Pendencia("dias_cct_ambigua")
        raise Pendencia("dias_cct_sem_aplicacao")
    if ciclo not in CICLOS:
        raise Pendencia("dias_sem_ciclo")
    if ciclo != "12x36" and any(sigla in fonte.upper() for sigla in
                                ("SINEEPRES", "SINDEPRESTEM")):
        raise Pendencia("dias_hora_cct_sem_parametro")

    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        legais = tuple(Decimal(v) for v in valores)
    else:
        legais = tuple(Decimal(v) * 8 / 7 for v in valores)
    return legais if faixa else legais[0]


def limites(valor):
    return valor if isinstance(valor, tuple) else (valor, valor)


def referencia(minutos):
    return Decimal(round(float(minutos / 60) * 100)) / 100


def referencia_total(valores):
    if not valores or any(v is None for v in valores):
        return None
    if any(isinstance(v, tuple) for v in valores):
        pares = [limites(v) for v in valores]
        return (referencia(sum((a for a, _ in pares), ZERO)),
                referencia(sum((z for _, z in pares), ZERO)))
    return referencia(sum(valores, ZERO))


def comparar(calculado, gravado, precisao=None):
    if calculado is None or gravado is None:
        return None
    a, z = limites(calculado)
    a, z = a - gravado, z - gravado
    if precisao is not None:
        a, z = a.quantize(precisao), z.quantize(precisao)
    if isinstance(calculado, tuple):
        return "fora" if a > 0 or z < 0 else "faixa"
    return "dif" if a != 0 e

[truncado em 20000 de 29622 caracteres]

## 07/12 10:53 · sessao 2b9822d36251 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Cura c6 entregue. O noturno lê a pausa carimbada no período e dá **360 min** no par 19h–07h com pausa de 01h–02h. Na escala por duração sem `CelulaDia`, a sonda confirmou **75 min descontados e zero indenizado** com `False`. Com `True`, confirmou 75 min indenizados sem pausa e 45 min após 30 min gozados. [Noturno](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/tests/test_noturno_desconta_intervalo.py:66) · [Intrajornada](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/tests/test_he_intra_dobrada.py:139)

- **Mutantes do noturno.** Voltar a passar `intervalos` ao escritor em qualquer dos dois ramos faz aquele ramo voltar a 420 min. [12x36](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/motor_calculo_v2.py:3164) · [Comercial](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/motor_calculo_v2.py:3626)
- **Mutantes da intrajornada.** Voltar ao cálculo de suprimido no DNA só com bordas restaura 60 min de indenização. Voltar a exigir célula para ler o modo por duração derruba o desconto de 75 para zero. [MotorBase](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/motor_calculo_v2.py:2136)

Os RED, o censo de leitores e a linha `LEI-AKITA` estão no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md). Suite Django, certificações do Code e do opus, DIFF 243/25 da competência 11 e reversão [nao verificado]. [nao verificado]

## 07/12 10:46 · sessao 9e48f9bfece2 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: obter gabarito diario da 0025 e confirmar o lancador somente leitura na VM | onde: formato_sintetico.tsv:1

**`sonda.py`** — a jornada vem de `EC.marcos_do_dia` e os dois pares de pausa vêm de `EC.pausas_do_dia`, com precedência do DNA da célula. Quando há célula sem vínculo, a sonda lê os mesmos pares diretamente do DNA. A duração sem horário segue o leitor usado na c2. `app/escala/models.py:1109-1144`, `app/escala/models.py:1177-1219`, `app/escala/models.py:1663-1690`, `app/ponto/juiz_batida.py:109-153`

A pausa batida reconhecida conserva seus horários. Cada par cadastrado sem batida correspondente é descontado no próprio horário. A janela vai das 22h do dia do turno às 05h do dia seguinte. Para a pausa sem horário, colocá-la fora da janela minimiza o **desconto** noturno e maximiza os **minutos noturnos**. A sonda imprime a faixa de minutos em ordem crescente e considera a capacidade dos trechos e a prorrogação da régua. `app/docs/LEIS.md:80-83`, `app/docs/CORTES.md:654`, `app/ponto/turnos.py:690-699`

- `dif_a` conta colaboradores com pelo menos uma divergência diária exata em `DiaPago`. `dias_dif_a` e os dois campos `dif_a_sem_horario_*` contam pares colaborador × dia. `sem_horario_cadastrado` conta cada par uma vez, mesmo quando os dois lados têm duração sem horário. `app/ponto/models.py:318-330`, `app/ponto/services/dia_pago.py:947-970`
- `dif_b` e `dif_b_sem_horario_*` contam colaboradores na competência, usando a soma da escala e a referência da rubrica 0025. O TSV fornecido tem referência por colaborador e rubrica. A sonda emite `dias_dif_b=NA`, pois falta uma referência por dia para localizar a divergência. `formato_sintetico.tsv:1-4`, `sonda_c2.py:1`, `app/folha/export.py:34-43`
- A cópia de `bin/sonda_leitura.sh` executa `ALTER ROLE` e rotinas de `GRANT` antes do Python. A versão instalada na VM está [nao verificado]. Com a porta somente leitura confirmada, a sessão pode antepor `GAB_TSV` com o conteúdo do TSV local, como na c2, e `DETALHES_VM = True` para a captura privada. O lançador reúne os fluxos, portanto a sessão deve redirecionar a rodada inteira a um arquivo privado na VM e publicar somente as linhas que começam com `TABELA empresa=` ou `FIM `. Sem `DETALHES_VM`, o Python emite apenas as linhas agregadas. `bin/sonda_leitura.sh:140-164`, `bin/sonda_leitura.sh:191-193`, `bin/sonda_leitura.sh:235-241`, `sonda_c2.py:1`
- Foram exercitados em memória casos sintéticos de duas pausas, virada do dia e faixa com prorrogação. A execução da sonda completa na VM e as contagens da competência estão [nao verificado].

```python
import builtins
import csv
import inspect
import io
import json
import re
import unicodedata
from collections import Counter, defaultdict
from datetime import date, datetime
from decimal import Decimal
from hashlib import sha256
from unittest.mock import patch


ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
EMPRESAS_TSV = {"ja": 2, "jsp": 3, "g3": 4}
EMPRESAS = tuple(EMPRESAS_TSV.values())
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
PREC_DIA = Decimal("0.000001")
MIN_DIA, NOITE_INI, NOITE_FIM = 1440, 22 * 60, 5 * 60
ERROS = []


class Insumo(ValueError):
    pass


def normalizar_nome_gab(s):
    s = unicodedata.normalize("NFKD", s)
    s = "".join(c for c in s if not unicodedata.combining(c))
    return " ".join(s.upper().split())


def detalhe_vm(tipo, empresa=None, colab_id=None, dia=None, **dados):
    if not globals().get("DETALHES_VM", False):
        return
    partes = [tipo]
    if empresa is not None:
        partes.append(f"empresa={empresa}")
    if colab_id is not None:
        partes.append(f"colab_id={colab_id}")
    if dia is not None:
        partes.append(f"dia={dia.isoformat()}")
    carga = json.dumps(dados, ensure_ascii=True, default=str, separators=(",", ":"))
    print(" ".join(partes) + f" dados={carga}")


def registrar(exc, etapa, empresa=None, cid=None, dia=None):
    ERROS.append(empresa)
    local = None
    quadro = exc.__traceback__
    while quadro is not None:
        if quadro.tb_frame.f_globals is globals():
            local = f"sonda.py:{quadro.tb_lineno}"
        quadro = quadro.tb_next
    detalhe_vm(
        "ERRO", empresa, cid, dia, etapa=etapa, em=local,
        classe=type(exc).__name__,
        msg=str(exc) if isinstance(exc, Insumo) else "mensagem ocultada",
    )


def geometria():
    # Pareamento da c2 com o limiar da L-084 (app/docs/LEIS.md:116).
    # Os imports locais do limiar ficam fora da cópia em memória.
    fonte = inspect.getsource(turnos)
    importacao = "from ponto.motor_calculo_v2 import MotorBase as _MB"
    limite = "_MB.CADASTRO_NAO_DESCREVE_MIN"
    if fonte.count(importacao) != 2 or fonte.count(limite) != 3:
        raise Insumo("revisar dependencias da geometria desta copia")
    fonte = fonte.replace(importacao, "pass").replace(limite, "180")
    escopo = {"__name__": turnos.__name__, "__file__": turnos.__file__}
    exec(compile(fonte, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def ler_gabarito():
    texto_vm = globals().get("GAB_TSV")
    entrada = (
        open(GAB, "r", encoding="utf-8-sig", newline="")
        if texto_vm is None
        else io.StringIO(texto_vm.removeprefix("\ufeff"), newline="")
    )
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for row in leitor:
            if None in row or any(valor is None for valor in row.values()):
                raise Insumo(f"TSV linha={leitor.line_num} numero de campos invalido")
            if row["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = EMPRESAS_TSV.get(row["empresa"].strip())
            if empresa is None:
                raise Insumo(f"TSV linha={leitor.line_num} empresa sem mapa")
            nome_hash = row["nome_sha256"].strip().lower()
            ref = row["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo(f"TSV linha={leitor.line_num} hash invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo(f"TSV linha={leitor.line_num} referencia invalida")
            valores[(empresa, nome_hash)].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem linhas da rubrica 25 no recorte")
    return valores


def universo(empresa):
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(INI, FIM),
    )
    batidas = turnos.batidas_apuraveis(None).filter(
        colaborador__empresa=empresa, timestamp__date__range=(INI, FIM),
    )
    mensais = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, ano=ANO, mes=MES,
    ).order_by().values_list("colaborador_id", "horas_noturnas"))
    ids = set(mensais)
    for qs in (celulas, batidas):
        ids.update(qs.order_by().values_list("colaborador_id", flat=True).distinct())
    return ids, mensais


def minuto(ts):
    if timezone.is_aware(ts):
        ts = timezone.localtime(ts)
    return ts.date().toordinal() * MIN_DIA + ts.hour * 60 + ts.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def trechos_previstos(dia, cel, ec, celulas):
    dna = (cel.dna or {}) if cel is not None else {}
    marcos = dna.get("marcos") or {}
    tipo = ec.tipo_escala if ec is not None else None

    for ini, fim in CelulaDia.PARES_PAUSA_DNA:
        if bool(marcos.get(ini)) != bool(marcos.get(fim)):
            raise Insumo("par de pausa incompleto no DNA do dia")

    if ec is not None:
        hi, hf, pi, pf = ec.marcos_do_dia(dia, celulas=celulas)
        if cel is None and ((pi is None) != (pf is None)):
            raise Insumo("par de pausa incompleto no vinculo do dia")
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
    else:
        horas = {
            chave: datetime.strptime(hora, "%H:%M").time()
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [
            (horas[ini], horas[fim])
            for ini, fim in CelulaDia.PARES_PAUSA_DNA
            if ini in horas and fim in horas
        ]

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)
    if bordas is None and cel is not None and cel.trabalha is True:
        raise Insumo("celula de trabalho sem marcos de inicio e fim")

    fixas = []
    for inicio, fim in pausas:
        if inicio is None or fim is None or bordas is None:
            raise Insumo("pausa fixa com marcos incompletos")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not bordas[0] <= a < z <= bordas[1]:
            raise Insumo("pausa fixa fora dos marcos do dia")
        if fixas and a < fixas[-1][1]:
            raise Insumo("pausas fixas fora de ordem ou sobrepostas")
        fixas.append((a, z))

    if fixas:
        return bordas, fixas, 0
    livre = dna.get("intervalo_livre")
    if livre is None and tipo is not None:
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
    if livre and tipo is None:
        raise Insumo("pausa por duracao sem modelo do dia")
    duracao = intervalo_cadastrado(tipo, dia=dia)[0] if livre else 0
    return bordas, fixas, duracao


def batidas_do_dia(do_dia):
    pos = turnos._borda_posicional(do_dia)
    if pos is not None:
        primeiro, ultimo, (a, z) = pos
        return (
            [(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
            [(minuto(a.timestamp), minuto(z.timestamp))],
        )
    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise Insumo("turno sem ambas as bordas confirmadas")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise Insumo("bordas do turno invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def pausas_pelas_batidas(reais, fixas, duracao):
    if not fixas:
        minutos_batidos = {m for a, z in reais for m in range(a, z)}
        return reais, max(0, duracao - len(minutos_batidos))

    # Envelope da c2 (app/ponto/turnos.py:1234-1239).
    usadas = set()
    janelas = list(reais)
    for a, z in fixas:
        candidatas = [
            par for par in reais
            if abs(par[0] - a) <= 90 and abs(par[1] - z) <= 90
        ]
        if len(candidatas) > 1 or any(par in usadas for par in candidatas):
            raise Insumo("casamento ambiguo de pausa batida com pausa fixa")
        if candidatas:
            usadas.add(candidatas[0])
        elif reais and len(fixas) == 1:
            raise Insumo("pausa batida e janela fixa sem correspondencia")
        else:
            janelas.append((a, z))
    return janelas, 0


def minutos_noturnos(data_jornada, trechos, pausas, falta, prorrogacao):
    base = data_jornada.toordinal() * MIN_DIA
    vinte_duas, virada = base + NOITE_INI, base + MIN_DIA
    cinco = virada + NOITE_FIM
    pausa = {m for a, z in pausas for m in range(a, z)}
    trabalho, noite = set(), set()
    extensoes = []
    for a, z in trechos:
        parte = set(range(a, z)) - pausa
        trabalho.update(parte)
        noite.update(parte.intersection(range(vinte_duas, cinco)))
        if prorrogacao and a < cinco < z:
            madrugada = parte.intersection(range(virada, cinco))
            cauda = parte.intersection(range(cinco, z))
            if madrugada and cauda:
                extensoes.append((madrugada, cauda))

    completa = noite.union(*(cauda for _, cauda in extensoes))
    if not falta:
        return len(completa)
    if falta > len(trabalho):
        raise Insumo("duracao cadastrada excede o trecho disponivel")

    maximo = min(len(completa), len(trabalho) - falta)
    minimo = max(0, len(completa) - falta)
    # As madrugadas dos trechos que atravessam o mesmo 05h são aninhadas.
    # O mínimo também considera perder a cauda quando a pausa cobre seu gatilho.
    for removidos, _ in extensoes:
        if len(removidos) <= falta:
            restante = noite.union(*(
                cauda for gatilho, cauda in extensoes if not gatilho <= removidos
            ))
            minimo = min(minimo, max(0, len(restante) - falta))
    return minimo, maximo


def minutos_legais(dia, trechos, pausas, falta, regua, ciclo, cct_pendente):
    relogio = minutos_noturnos(
        dia, trechos, pausas, falta, regua["prorrogacao_noturna_pos5h"],
    )
    faixa = isinstance(relogio, tuple)
    valores = relogio if faixa else (relogio,)
    if max(valores) == 0:
        return (ZERO, ZERO) if faixa else ZERO
    if cct_pendente:
        raise Insumo("regime ou aplicacao CCT sem resolucao")
    if not ciclo:
        raise Insumo("ciclo do turno sem cadastro para resolver hora reduzida")
    fonte = regua["fonte"].upper()
    if ciclo != "12x36" and ("SINEEPRES" in fonte or "SINDEPRESTEM" in fonte):
        raise Insumo("hora de 60 min da clausula sem campo para este ciclo")
    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        legais = tuple(Decimal(v) for v in valores)
    else:
        legais = tuple(Decimal(v) * 8 / 7 for v in valores)
    return legais if faixa else legais[0]


def referencia(minutos):
    return Decimal(round(float(minutos / 60) * 100)) / 100


def limites(valor):
    return valor if isinstance(valor, tuple) else (valor, valor)


def referencia_total(valores):
    if any(valor is None for valor in valores):
        return None
    if any(isinstance(valor, tuple) for valor in valores):
        pares = [limites(valor) for valor in valores]
        return (
            referencia(sum((a for a, _ in pares), ZERO)),
            referencia(sum((z for _, z in pares), ZERO)),
        )
    return referencia(sum(valores, ZERO))


def classificar(calculado, comparado, *, separado=False, precisao=None):
    if calculado is None or comparado is None:
        return None
    inferior, superior = limites(calculado)
    delta_inf, delta_sup = inferior - comparado, superior - comparado
    if precisao is not None:
        delta_inf = delta_inf.quantize(precisao)
        delta_sup = delta_sup.quantize(precisao)
    if separado or isinstance(calculado, tuple):
        return "fora" if delta_inf > 0 or delta_sup < 0 else "faixa"
    return "dif" if delta_inf != 0 else "igual"


def sondar_colab(colab, mensal, calcular_turnos, rubrica_ok, ref_gab):
    eid, cid = colab.empresa_id, colab.pk
    celulas = celulas_do_periodo([cid], INI, FIM)
    linhas = {linha.data: linha for linha in DiaPago.objects.filter(
        colaborador_id=cid, ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    )}
    por_dia = defaultdict(list)
    a_disponivel = calcular_turnos is not None
    if a_disponivel:
        try:
            for turno in calcular_turnos(colab, INI, FIM):
                por_dia[turno.data_turno].append(turno)
        except Exception as exc:
            registrar(exc, "parear", eid, cid)
            a_disponivel = False
            por_dia.clear()

    dias = sorted({d for _, d in celulas} | linhas.keys() | por_dia.keys())
    chaves = [(cid, dia) for dia in dias]
    vinculos = vinculos_dos_dias(chaves)
    contagem = Counter()
    valores_a, valores_b = [], []
    regime = (colab.empresa.regime_trabalhista or "").strip()

    for chave in chaves:
        dia = chave[1]
        cel, ec = celulas.get(chave), vinculos[chave]
        ciclo = (cel.dna or {}).get("tipo_ciclo") if cel is not None else None
        if ciclo is None and ec is not None:
            ciclo = ec.tipo_escala.tipo_ciclo
        do_dia = por_dia.get(dia, ())
        trabalha = cel is not None and cel.trabalha is True
        a = ZERO if a_disponivel and not do_dia else None
        b = ZERO if cel is not None and cel.trabalha is False else None
        if cel is not None and cel.trabalha is None:
            registrar(Insumo("celula com trabalha indeterminado"), "escala", eid, cid, dia)

        cadastro, regua = None, None
        cct_pendente = False
        if do_dia or trabalha:
            try:
                cadastro = trechos_previstos(dia, cel, ec, celulas)
            except Exception as exc:
                registrar(exc, "marcos", eid, cid, dia)
            try:
                regua = regua_para(colab, dia, tipo_ciclo=ciclo)
                cct_pendente = regime != "clt" and regua["regua_excedente"] != "legais"
            except Exception as exc:
                registrar(exc, "regua", eid, cid, dia)
                regua = None

        falta_a = falta_b = 0
        if cadastro is not None:
            bordas, fixas, duracao = cadastro
            if a_disponivel and do_dia:
                try:
                    trechos, reais = batidas_do_dia(do_dia)
                    pausas, falta_a = pausas_pelas_batidas(reais, fixas, duracao)
                    if regua is not None:
                        a = minutos_legais(
                            dia, trechos, pausas, falta_a, regua, ciclo, cct_pendente,
                        )
                except Exception as exc:
                    registrar(exc, "batidas", eid, cid, dia)

            if trabalha:
                falta_b = duracao
                if regua is not None:
                    try:
                        b = minutos_legais(
                            dia, [bordas], fixas, falta_b, regua, ciclo, cct_pendente,
                        )
                    except Exception as exc:
                        registrar(exc, "escala", eid, cid, dia)

        sem_horario = bool(falta_a or falta_b)
        contagem["sem_horario_cadastrado"] += sem_horario
        valores_a.append(a)
        if cel is not None:
            valores_b.append(b)

        gravado = None
        try:
            rub = rubricas_do_dia(linhas.get(dia))
            if rub["lavrada"]:
                gravado = Decimal(str(rub["noturnas"])) * 60
        except Exception as exc:
            registrar(exc, "gravado", eid, cid, dia)

        estado_a = classificar(a, gravado, separado=sem_horario, precisao=PREC_DIA)
        if estado_a == "dif":
            contagem["dias_dif_a"] += 1
        elif estado_a in ("fora", "faixa"):
            contagem[f"dif_a_sem_horario_{estado_a}"] += 1

        detalhe_vm(
            "DIA", eid, cid, dia, min_lei=a, min_gravado=gravado, min_escala=b,
            pausa_sem_horario_a=falta_a, pausa_sem_horario_b=falta_b, estado_a=estado_a,
        )

    contagem["dif_a"] = int(contagem["dias_dif_a"] > 0)
    ref_a = referencia_total(valores_a) if a_disponivel else None
    ref_b = referencia_total(valores_b) if valores_b else None
    estado_b = classificar(ref_b, ref_gab) if rubrica_ok else None
    if estado_b == "dif":
        contagem["dif_b"] = 1
    elif estado_b in ("fora", "faixa"):
        contagem[f"dif_b_sem_horario_{estado_b}"] = 1
    detalhe_vm(
        "COLAB", eid, cid, ref_batidas=ref_a, ref_mensal=mensal,
        ref_escala=ref_b, ref_gab=ref_gab, estado_b=estado_b,
    )
    return contagem


def emitir(resultados, universo_incompleto):
    campos = (
        "colabs", "dif_a", "dias_dif_a", "dif_b", "dias_dif_b",
        "sem_horario_cadastrado", "dif_a_sem_horario_fora", "dif_a_sem_horario_faixa",
        "dif_b_sem_horario_fora", "dif_b_sem_horario_faixa", "sem_gabarito", "er

[truncado em 20000 de 24702 caracteres]

## 07/12 10:45 · sessao e5d000170034 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 25 | proximo: atualizar a base da obra para ae908416b, corrigir os 10 resultados de OBRA e repetir a inteira | onde: app/docs/PROMPTS.md:3613

A foto da pista `5385f44f` é filha de `96098512` e acrescenta apenas `app/r.md`. O diff da obra foi conferido contra a base da worktree `59600163` e os pontos de falha foram comparados com o main `ae908416b`. As linhas abaixo são da foto, salvo quando indiqué o main. `bin/suite.sh:417–437`

```text
relatorios.tests.test_pdf_sem_regra_propria.Col297MadrugadaDeForaTest.test_o_juiz_NAO_reclama_a_madrugada_para_a_competencia | classe: OBRA | A projeção nova descarta a batida de 21/09 fora da janela cujo PK o teste espera encontrar com a data civil. | onde: app/relatorios/tests/test_pdf_sem_regra_propria.py:131, app/ponto/turnos.py:3047, app/ponto/turnos.py:3053
chamados.tests.test_contract_crons.ContratoCronsTest.test_por_empresa_expande_universo | classe: AMBIENTE | A renderização aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:59, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoCronsTest.test_sem_duplicata | classe: AMBIENTE | A renderização aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:51, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoOrquestracaoA5Test.test_allowlist_nao_esta_podre | classe: AMBIENTE | A coleta de pares de cron aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:109, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoOrquestracaoA5Test.test_ordem_dos_estagios_diarios | classe: AMBIENTE | A coleta de pares de cron aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:104, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPipelineB6Test.test_placar_acusa_dependencia_quebrada | classe: AMBIENTE | O cálculo dos horários esperados aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:405, app/core/management/commands/pipeline_placar.py:45, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPipelineB6Test.test_sem_sobreposicao_no_bloco_diario | classe: AMBIENTE | A leitura do horário derivado aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/chamados/tests/test_contract_crons.py:349, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPlacarA5Test.test_MORDE_a_corrente_nao_viaja_INLINE_na_linha | classe: AMBIENTE | A renderização aborta com `CronNaoCabe` antes de o teste inspecionar as linhas. | onde: app/chamados/tests/test_contract_crons.py:155, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPlacarA5Test.test_MORDE_nenhuma_linha_renderizada_passa_do_TETO_do_cron | classe: AMBIENTE | A renderização aborta com `CronNaoCabe` antes da medição do comprimento das linhas. | onde: app/chamados/tests/test_contract_crons.py:140, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPlacarA5Test.test_exit2_e_alarme_nao_erro | classe: AMBIENTE | O placar aborta com `CronNaoCabe` ao calcular os horários esperados. | onde: app/chamados/tests/test_contract_crons.py:201, app/core/management/commands/pipeline_placar.py:45, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPlacarA5Test.test_placar_acusa_nao_rodou_e_erro | classe: AMBIENTE | O placar aborta com `CronNaoCabe` ao calcular os horários esperados. | onde: app/chamados/tests/test_contract_crons.py:181, app/core/management/commands/pipeline_placar.py:45, app/core/tests/marca_cron15.py:27
chamados.tests.test_contract_crons.ContratoPlacarA5Test.test_toda_linha_renderizada_passa_pelo_envelope | classe: AMBIENTE | A renderização aborta com `CronNaoCabe` antes da verificação do envelope. | onde: app/chamados/tests/test_contract_crons.py:121, app/config/crons.py:271, app/core/tests/marca_cron15.py:27
chamados.tests.test_cron_longo_sai_da_medida.CronLongoSaiDaMedidaTest.test_o_derivado_respeita_o_PISO_do_dump | classe: AMBIENTE | A duração de 87 min exige início às 03:56, aquém do piso de 04:05, e a marca da foto venceu. | onde: app/chamados/tests/test_cron_longo_sai_da_medida.py:68, app/config/crons.py:266, app/core/tests/marca_cron15.py:27
chamados.tests.test_cron_longo_sai_da_medida.CronLongoSaiDaMedidaTest.test_o_derivado_termina_ANTES_do_vizinho_com_a_tolerancia | classe: AMBIENTE | Com 87 min e 2 min de tolerância, a sombra excede a janela antes do vizinho e a marca da foto venceu. | onde: app/chamados/tests/test_cron_longo_sai_da_medida.py:57, app/config/crons.py:266, app/core/tests/marca_cron15.py:27
chamados.tests.test_cron_longo_sai_da_medida.MedicaoAusenteLevantaTest.test_MORDE_com_medida_ele_deriva_como_sempre | classe: AMBIENTE | A medida de 5.188 s está presente e excede a janela, então a derivação lança `CronNaoCabe` após o vencimento da marca. | onde: app/chamados/tests/test_cron_longo_sai_da_medida.py:136, app/config/crons_duracao.json:78, app/core/tests/marca_cron15.py:27
core.tests.test_contract_crons_duracao_horario.DuracaoSoDoHorarioTest.test_horario_livre_e_nome_desconhecido_contam_sempre | classe: AMBIENTE | A enumeração lê o horário da sombra e aborta com `CronNaoCabe` depois de vencida a marca da foto. | onde: app/core/tests/test_contract_crons_duracao_horario.py:54, app/config/crons.py:350, app/core/tests/marca_cron15.py:27
chamados.tests.test_e3_c8b_sem_banco.CargaBasicaLeitura.test_carregar_batidas_uma_vez_sem_executar_pareador | classe: OBRA | `CargaDaJanela.turnos` passou a chamar `_turnos_com_contexto`, método ausente no `SimpleNamespace` da fixture. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:538, app/ponto/turnos.py:3146
api.tests.test_espelho_app_fonte_e_geometria.TurnoAbertoPelaGeometriaTest.test_MORDE_o_card_diz_o_que_a_GEOMETRIA_diz_e_nao_o_que_o_motor_diz | classe: OBRA | Após as mudanças de fecho, o motor devolve `False` na pré-condição que exigia período aberto, antes de o teste consultar o card, com o ramo exato do fecho [nao verificado]. | onde: app/api/tests/test_espelho_app_fonte_e_geometria.py:301, app/api/tests/test_espelho_app_fonte_e_geometria.py:318, app/ponto/motor_calculo_v2.py:557
core.tests.test_medida_turno_do_par.CatracaTurnoDoParTest.test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit | classe: OBRA | O censo da composição passou a alcançar novas funções, entre elas `janela_he.marco_de_saida` via `_c9_do_par`, e o registro congelado ficou defasado. | onde: app/ponto/turnos.py:174, app/ponto/turnos.py:322, app/core/tests/test_medida_turno_do_par.py:517
core.tests.test_medida_turno_do_par.CatracaTurnoDoParTest.test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit | classe: OBRA | O diff deslocou ocorrências rastreadas pelo censo, como `_pares_marcados` de 812 para 816, sem atualizar o registro congelado. | onde: app/ponto/turnos.py:816, app/core/tests/test_medida_turno_do_par.py:256, app/core/tests/test_medida_turno_do_par.py:563
chamados.tests.test_e3_c8b_sem_banco.AlimentacaoC6.test_ausencia_alimentada_nao_pode_sumir_ou_ser_de_outro_colab | classe: OBRA | Ao retirar a ausência da carga, o teste chega ao juiz cujo `janela_com_pad` isolado carece do novo `_PAD_FECHO`, e `pergunta_viva` devolve `False` ao capturar a exceção. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:312, app/chamados/tests/e3_c8b_apoio.py:139, app/ponto/turnos.py:1851, app/chamados/juizes.py:1590
chamados.tests.test_e3_c8b_sem_banco.AlimentacaoC6.test_memo_avulso_nao_contamina_nem_e_contaminado_pela_carga | classe: OBRA | A consulta com carga sem ausência alcança o `janela_com_pad` isolado sem `_PAD_FECHO` e devolve `False` antes da comparação do memo. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:325, app/chamados/tests/e3_c8b_apoio.py:139, app/ponto/turnos.py:1851, app/chamados/juizes.py:1590
chamados.tests.test_e3_c8b_sem_banco.AlimentacaoC6.test_turno_textual_fechado_e_trilha_com_e_sem_carga (fechado=True, auditada=False) | classe: OBRA | O juiz registra `juiz_indisponivel` porque o `janela_com_pad` isolado carece de `_PAD_FECHO`, e o teste esperava a lista de erros vazia. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:449, app/chamados/tests/e3_c8b_apoio.py:139, app/chamados/juizes.py:1592
chamados.tests.test_e3_c8b_sem_banco.AlimentacaoC6.test_turno_textual_fechado_e_trilha_com_e_sem_carga (fechado=False, auditada=True) | classe: OBRA | O mesmo `NameError` ocorre na consulta de completude antes da consulta à trilha e deixa a lista de erros preenchida. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:449, app/chamados/tests/e3_c8b_apoio.py:139, app/chamados/juizes.py:865
chamados.tests.test_e3_c8b_sem_banco.AlimentacaoC6.test_turno_textual_fechado_e_trilha_com_e_sem_carga (fechado=False, auditada=False) | classe: OBRA | A captura do erro de `_PAD_FECHO` devolve `False` onde o subteste esperava que a pergunta continuasse viva. | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:447, app/chamados/tests/e3_c8b_apoio.py:139, app/ponto/turnos.py:1851, app/chamados/juizes.py:1593
```

**Cron e montagem.** Os 15 erros de AMBIENTE têm a mesma causa. A foto lê `sombra.sh = 5188` s do JSON versionado, que arredonda para 87 min e excede os 78 min disponíveis. Em 07/12, a marca da foto já tinha vencido em 27/11. O main tem a mesma medida e mantém a falha esperada até 12/12, pelo relógio de São Paulo. Em uma árvore atualizada com essa marca, os 15 devem voltar a ser falhas esperadas dentro do prazo. Resultado de nova execução [nao verificado]. `app/config/crons_duracao.json:78`, `app/config/crons.py:146–160`, `app/config/crons.py:266–271`, `app/core/tests/marca_cron15.py:27,52–65` na foto e `app/core/tests/marca_cron15.py:30,55–82` no main.

Repetir a mesma foto com a montagem padrão, que usa `tmpfs` em `/app/logs` e `/app/media`, não cura nenhum dos 25 resultados do anexo. A derivação lê `/app/config/crons_duracao.json`, já presente na foto. Montagem efetivamente ausente na pista [nao verificado]. `bin/arvore_do_push.sh:81`, `bin/suite.sh:523–526,563–569`, `app/config/crons.py:146–160`, `app/config/crons_duracao.json:78`.

**Confronto com o main.** O main mantém as PKs do pad no mapa civil e usa a carga histórica, exerce o caso do card com divergência injetada, substitui o teste que chamava `turnos` num `SimpleNamespace` e usa `timedelta` diretamente em `janela_com_pad`. As catracas de composição e linhas têm registros próprios no main. Execução comparativa dos casos no main [nao verificado]. `app/ponto/turnos.py:1859,3051–3057,3087–3095,3168,3339–3342`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:307–324`, `app/chamados/tests/test_e3_c8b_sem_banco.py:536`, `app/core/tests/test_medida_turno_do_par.py:128,529,585` no main.

**Pouso.** Dos 25 blocos, 10 são OBRA, 15 são AMBIENTE e zero se enquadram em BASE pela definição pedida. `Fatia2RegistroTest` e `bin/tests/test_alarme_vigia_a_sessao.sh` são as duas exceções admitidas e nenhum aparece no anexo. A inteira fornecida bloqueia o pouso. `app/docs/PROMPTS.md:3613,3616` no main.

Entrega em texto, conforme a regra de somente leitura.

## 07/12 10:42 · sessao 467cfafb3fe1 · CADEIA-DO-CONTRATO-20 · construtor · origem=Code

A célula **(chamado, um juiz por pergunta)** ficou verde após a confirmação de que as duas listas de exceções estão vazias. A função do placar e o R6 agora registram `contratos_estruturais: 19/20 verdes`, com 20 declaradas. [Célula](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/core/contratos_estruturais.py:265) · [R6](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/core/placar_estrutural.py:443) [nao verificado]

**RED e mutante.** Com o R6 em 19/20, voltar apenas a célula para `verde=False` em memória fez o selo falhar na comparação com os 18/20 da função. Com a célula verde, passaram 52 casos locais usando `unittest` em memória. A execução oficial na pista e dois casos da matriz que dependem de Django seguem [nao verificado]. [Selo](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/core/tests/test_selo_r6_frase_do_juiz.py:24) · [Execução local](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/r.md:16) [nao verificado]

O censo explica por que o bloco gerado do TICKETS e os registros históricos foram preservados. As alterações estão na cópia, sem commit pela proibição expressa do brief. O corpo solicitado está no relatório. [Censo](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/r.md:9) · [Corpo do commit](/home/ronald/wt-codex-cadeia-do-contrato-20-103248/app/r.md:22) [nao verificado]

## 07/12 10:41 · sessao 5af1786add82 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: rodar a c3 na VM e colher TABELA/FIM | onde: bin/sonda_leitura.sh:235

O aval nomeia os cenários pela posição da pausa. Para comparar **minutos trabalhados**, a sonda ordena os resultados em `[inferior, superior]`: mais pausa dentro da janela reduz o saldo noturno. Quando a pausa pode eliminar a madrugada trabalhada, a faixa também incorpora o efeito sobre a prorrogação. A c3 mantém os critérios de cadastro da c2. `app/docs/PROMPTS.md:3626`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:83`, `app/docs/LEIS.md:84`.

Em (a), os contadores de colaboradores usam o `FechamentoMensal`, e os de dias usam o `DiaPago`. Em (b), a sonda soma os limites diários da escala e compara com a referência mensal da rubrica 25. O TSV fornecido tem uma referência por colaborador e rubrica, sem data. Por isso, `dias_dif_b_fora` e `dias_dif_b_faixa` saem como `NA` [nao verificado]. `app/docs/PROMPTS.md:3623`, `app/ponto/models.py:322`, `app/ponto/models.py:416`, `app/folha/export.py:34`.

Na VM, antepor `GAB_TSV` como na c2. Para colher também os detalhes, antepor `DETALHAR_NA_VM = True` e redirecionar o envelope inteiro para um arquivo privado da VM, com `umask 077`. Da captura, colher somente as linhas que casam com `^(TABELA empresa=|FIM )`. A execução da c3 na VM está [nao verificado]. `app/docs/RELATO.md:943`, `app/docs/RELATO.md:956`, `bin/sonda_leitura.sh:203`, `bin/sonda_leitura.sh:235`.

### `sonda.py`

```python
import builtins
import csv
import inspect
import io
import json
import re
import unicodedata
from collections import Counter, defaultdict
from datetime import date, datetime
from decimal import Decimal
from hashlib import sha256
from itertools import product
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import _rubricas_map, janela_competencia
from ponto import turnos
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.dia_pago import rubricas_do_dia

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
EMPRESAS = (2, 3, 4)
EMPRESAS_TSV_PADRAO = {"ja": 2, "jsp": 3, "g3": 4}
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
FAIXA_ZERO = (ZERO, ZERO)
PREC_DIA = Decimal("0.000001")
MIN_DIA, NOITE_INI, NOITE_FIM = 1440, 22 * 60, 5 * 60

DETALHAR = globals().get("DETALHAR_NA_VM") is True
ERROS = Counter()
DETALHES = []


class Insumo(ValueError):
    pass


class LeiPendente(ValueError):
    pass


def detalhar(tipo, empresa, cid, **dados):
    if DETALHAR:
        DETALHES.append((tipo, empresa, cid, dados))


def registrar(exc, etapa, empresa=None, cid=None, dia=None):
    ERROS[empresa] += 1
    if not DETALHAR:
        return
    dados = {"etapa": etapa, "dia": dia, "erro": type(exc).__name__}
    if type(exc) in (Insumo, LeiPendente):
        dados["msg"] = str(exc)
    else:
        quadro = exc.__traceback__
        while quadro is not None:
            if quadro.tb_frame.f_globals is globals():
                dados["em"] = f"sonda.py:{quadro.tb_lineno}"
            quadro = quadro.tb_next
        dados["msg"] = "falha de leitura" if isinstance(exc, OSError) else "mensagem ocultada"
    detalhar("ERRO", empresa, cid, **dados)


def geometria():
    # Os dois imports em app/ponto/turnos.py:1447 e :1708 leem o limiar
    # da L-084. Usa a geometria em memoria com os 180 min de app/docs/LEIS.md:116.
    fonte = inspect.getsource(turnos)
    importacao = "from ponto.motor_calculo_v2 import MotorBase as _MB"
    limite = "_MB.CADASTRO_NAO_DESCREVE_MIN"
    if fonte.count(importacao) != 2 or fonte.count(limite) != 3:
        raise Insumo("revisar dependencias da geometria desta copia")
    fonte = fonte.replace(importacao, "pass").replace(limite, "180")
    escopo = {"__name__": turnos.__name__, "__file__": turnos.__file__}
    exec(compile(fonte, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def normalizar_nome_padrao(s):
    s = unicodedata.normalize("NFKD", s)
    s = "".join(c for c in s if not unicodedata.combining(c))
    return " ".join(s.upper().split())


def ler_gabarito():
    normalizar = globals().get("normalizar_nome_gab", normalizar_nome_padrao)
    empresas_tsv = globals().get("EMPRESAS_TSV", EMPRESAS_TSV_PADRAO)
    if not callable(normalizar) or not isinstance(empresas_tsv, dict):
        raise Insumo("normalizador ou mapa de empresas invalido")
    if not set(EMPRESAS).issubset(empresas_tsv.values()):
        raise Insumo("mapa TSV sem todas as empresas do recorte")

    texto_vm = globals().get("GAB_TSV")
    entrada = (
        open(GAB, "r", encoding="utf-8-sig", newline="")
        if texto_vm is None
        else io.StringIO(texto_vm.removeprefix("\ufeff"), newline="")
    )
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for row in leitor:
            if None in row or any(value is None for value in row.values()):
                raise Insumo(f"TSV linha={leitor.line_num} numero de campos invalido")
            if row["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = empresas_tsv.get(row["empresa"].strip())
            if empresa is None:
                raise Insumo(f"TSV linha={leitor.line_num} empresa sem mapa")
            if empresa not in EMPRESAS:
                continue
            nome_hash = row["nome_sha256"].strip().lower()
            ref = row["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo(f"TSV linha={leitor.line_num} hash invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo(f"TSV linha={leitor.line_num} referencia invalida")
            valores[(empresa, nome_hash)].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem linhas da rubrica 25 no recorte")
    return normalizar, valores


def universo(empresa):
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(INI, FIM)
    )
    batidas = turnos.batidas_apuraveis(None).filter(
        colaborador__empresa=empresa, timestamp__date__range=(INI, FIM)
    )
    mensais = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, ano=ANO, mes=MES
    ).order_by().values_list("colaborador_id", "horas_noturnas"))
    ids = set(mensais)
    for qs in (celulas, batidas):
        ids.update(qs.order_by().values_list("colaborador_id", flat=True).distinct())
    return ids, mensais


def minuto(ts):
    if timezone.is_aware(ts):
        ts = timezone.localtime(ts)
    return ts.date().toordinal() * MIN_DIA + ts.hour * 60 + ts.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def trechos_previstos(dia, cel, ec, celulas):
    dna = (cel.dna or {}) if cel is not None else {}
    tipo = ec.tipo_escala if ec is not None else None
    if ec is not None:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
    else:
        marcos = dna.get("marcos") or {}
        horas = {
            chave: datetime.strptime(hora, "%H:%M").time()
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [(horas.get(a), horas.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA]

    livre = dna.get("intervalo_livre")
    if livre is None and tipo is not None:
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
    if livre and tipo is None:
        raise LeiPendente("pausa por duracao sem modelo do dia")
    duracao = intervalo_cadastrado(tipo, dia=dia)[0] if livre else 0

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)

    fixas = []
    for inicio, fim in pausas:
        if inicio is None and fim is None:
            continue
        if inicio is None or fim is None or bordas is None:
            raise LeiPendente("pausa fixa com marcos incompletos")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not (bordas[0] <= a < z <= bordas[1]):
            raise LeiPendente("pausa fixa fora dos marcos do dia")
        if fixas and a < fixas[-1][1]:
            raise LeiPendente("pausas fixas fora de ordem ou sobrepostas")
        fixas.append((a, z))
    if bordas is None and cel is not None and cel.trabalha is True:
        raise LeiPendente("celula de trabalho sem marcos de inicio e fim")
    return bordas, fixas, duracao


def batidas_do_dia(do_dia):
    pos = turnos._borda_posicional(do_dia)
    if pos is not None:
        primeiro, ultimo, (a, z) = pos
        return (
            [(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
            [(minuto(a.timestamp), minuto(z.timestamp))],
        )
    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise LeiPendente("turno sem ambas as bordas confirmadas")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise LeiPendente("bordas do turno invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def pausas_pelas_batidas(reais, fixas, duracao):
    # L-032 em app/docs/LEIS.md:80.
    faltam = max(0, duracao - sum(z - a for a, z in reais))
    usadas = set()
    janelas = list(reais)
    for a, z in fixas:
        candidatas = [
            par for par in reais
            if abs(par[0] - a) <= 90 and abs(par[1] - z) <= 90
        ]
        if len(candidatas) > 1 or any(par in usadas for par in candidatas):
            raise LeiPendente("casamento ambiguo de pausa batida com pausa fixa")
        if candidatas:
            par = candidatas[0]
            usadas.add(par)
            faltam += max(0, (z - a) - (par[1] - par[0]))
        elif reais and len(fixas) == 1:
            raise LeiPendente("pausa batida e janela fixa sem correspondencia")
        else:
            janelas.append((a, z))
    return janelas, faltam


def faixa_relogio(trechos, pausas, sem_posicao, prorrogacao):
    # Minuto civil local em app/ponto/turnos.py:588 e prorrogacao em app/docs/LEIS.md:83.
    pausa = {m for a, z in pausas for m in range(a, z)}
    trabalho, noite = set(), set()
    condicionais = defaultdict(dict)
    for a, z in trechos:
        parte = set(range(a, z)) - pausa
        trabalho.update(parte)
        noite.update(m for m in parte if m % MIN_DIA >= NOITE_INI or m % MIN_DIA < NOITE_FIM)
        if not prorrogacao:
            continue
        for ordinal in range(a // MIN_DIA, z // MIN_DIA + 1):
            virada = ordinal * MIN_DIA
            cinco = virada + NOITE_FIM
            madrugada = frozenset(parte.intersection(range(virada, cinco)))
            cauda = parte.intersection(range(cinco, z))
            if madrugada and cauda:
                if len(madrugada) > sem_posicao:
                    noite.update(cauda)
                else:
                    condicionais[cinco].setdefault(madrugada, set()).update(cauda)
    if not 0 <= sem_posicao <= len(trabalho):
        raise LeiPendente("duracao cadastrada excede o trecho disponivel ou e negativa")

    # Em uma mesma madrugada, os trechos que passam das 05h compartilham
    # o fim da janela. Cobrir a maior janela desativada cobre as menores.
    # Preservar um minuto da menor janela ativa basta para todas as ativas.
    opcoes = []
    for por_madrugada in condicionais.values():
        janelas = sorted(por_madrugada, key=len)
        alternativas = [(janelas[-1], 0, set())]
        cauda_ativa = set()
        for i in range(len(janelas) - 1, -1, -1):
            cauda_ativa.update(por_madrugada[janelas[i]])
            removida = janelas[i - 1] if i else frozenset()
            alternativas.append((removida, 1, cauda_ativa.copy()))
        opcoes.append(alternativas)

    # A duracao livre consome minutos disponiveis. Em cada cenario,
    # o menor saldo maximiza o desconto noturno e o maior o minimiza.
    minimo, maximo = len(trabalho), 0
    for alternativas in product(*opcoes):
        desconto_obrigatorio = set().union(*(p for p, _, _ in alternativas))
        reservas = sum(r for _, r, _ in alternativas)
        restantes = sem_posicao - len(desconto_obrigatorio)
        if not 0 <= restantes <= len(trabalho) - len(desconto_obrigatorio) - reservas:
            continue
        noite_caso = noite.union(*(cauda for _, _, cauda in alternativas))
        dentro = len(noite_caso - desconto_obrigatorio)
        fora = len(trabalho) - len(desconto_obrigatorio) - dentro
        minimo = min(minimo, dentro - min(restantes, dentro - reservas))
        maximo = max(maximo, dentro - max(0, restantes - fora))
    return minimo, maximo


def faixa_legal(trechos, pausas, sem_posicao, regua, ciclo, cct_pendente):
    inferior, superior = faixa_relogio(
        trechos, pausas, sem_posicao, regua["prorrogacao_noturna_pos5h"]
    )
    if superior == 0:
        return FAIXA_ZERO
    if cct_pendente:
        raise LeiPendente("regime ou aplicacao CCT sem resolucao")
    if not ciclo:
        raise LeiPendente("ciclo do turno sem cadastro para resolver hora reduzida")
    fonte = regua["fonte"].upper()
    if ciclo != "12x36" and ("SINEEPRES" in fonte or "SINDEPRESTEM" in fonte):
        raise LeiPendente("hora de 60 min da clausula sem campo para este ciclo")
    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        return Decimal(inferior), Decimal(superior)
    return Decimal(inferior) * 8 / 7, Decimal(superior) * 8 / 7


def faixa_mensal(faixas):
    if any(faixa is None for faixa in faixas):
        return None
    inferior = sum((faixa[0] for faixa in faixas), ZERO)
    superior = sum((faixa[1] for faixa in faixas), ZERO)
    # Soma em minutos e aplica a unidade do TXT em app/folha/export.py:34.
    return tuple(
        Decimal(round(float(minutos / 60) * 100)) / 100
        for minutos in (inferior, superior)
    )


def classificar(faixa, observado, precisao=None):
    if faixa is None or observado is None:
        return None
    inferior, superior = faixa
    abaixo, acima = observado - inferior, observado - superior
    if precisao is not None:
        abaixo, acima = abaixo.quantize(precisao), acima.quantize(precisao)
    if abaixo < 0 or acima > 0:
        return "fora"
    return "faixa" if inferior < superior else "zero"


def sondar_colab(colab, mensal, calcular_turnos, rubrica_ok, ref_gab):
    eid, cid = colab.empresa_id, colab.pk
    celulas = celulas_do_periodo([cid], INI, FIM)
    linhas = {linha.data: linha for linha in DiaPago.objects.filter(
        colaborador_id=cid, ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    )}
    por_dia = defaultdict(list)
    a_disponivel = calcular_turnos is not None
    if a_disponivel:
        try:
            for turno in calcular_turnos(colab, INI, FIM):
                por_dia[turno.data_turno].append(turno)
        except Exception as exc:
            registrar(exc, "parear", eid, cid)
            a_disponivel = False

    dias = sorted({d for _, d in celulas} | linhas.keys() | por_dia.keys())
    chaves = [(cid, d) for d in (dias or [FIM])]
    vinculos = vinculos_dos_dias(chaves)
    faixas_a, faixas_b = [], []
    dias_a = Counter()
    regime = (colab.empresa.regime_trabalhista or "").strip()

    for chave in chaves:
        dia = chave[1]
        cel, ec = celulas.get(chave), vinculos[chave]
        ciclo = (cel.dna or {}).get("tipo_ciclo") if cel is not None else None
        if ciclo is None and ec is not None:
            ciclo = ec.tipo_escala.tipo_ciclo
        try:
            regua = regua_para(colab, dia, tipo_ciclo=ciclo)
            cct_dia = regime != "clt" and regua["regua_excedente"] != "legais"
        except Exception as exc:
            registrar(exc, "regua", eid, cid, dia)
            regua = None
        if not dias:
            continue

        a = FAIXA_ZERO if a_disponivel and not por_dia[dia] else None
        b = FAIXA_ZERO if cel is not None and cel.trabalha is False else None
        if regua is not None:
            cadastro = None
            if por_dia[dia] or (cel is not None and cel.trabalha is True):
                try:
                    cadastro = trechos_previstos(dia, cel, ec, celulas)
                except Exception as exc:
                    registrar(exc, "marcos", eid, cid, dia)

            if a_disponivel and por_dia[dia] and cadastro is not None:
                try:
                    trechos, reais = batidas_do_dia(por_dia[dia])
                    _, fixas, duracao = cadastro
                    pausas, faltam = pausas_pelas_batidas(reais, fixas, duracao)
                    a = faixa_legal(trechos, pausas, faltam, regua, ciclo, cct_dia)
                except Exception as exc:
                    registrar(exc, "batidas", eid, cid, dia)

            if cel is not None and cel.trabalha is True and cadastro is not None:
                try:
                    bordas, fixas, duracao = cadastro
                    b = faixa_legal([bordas], fixas, duracao, regua, ciclo, cct_dia)
                except Exception as exc:
                    registrar(exc, "escala", eid, cid, dia)

        if cel is not None and cel.trabalha is None:
            registrar(LeiPendente("celula com trabalha indeterminado"), "escala", eid, cid, dia)

        faixas_a.append(a)
        if cel is not None:
            faixas_b.append(b)
        rub = rubricas_do_dia(linhas.get(dia))
        gravado = Decimal(str(rub["noturnas"])) * 60 if rub["lavrada"] else None
        classe_a = classificar(a, gravado, PREC_DIA) if rubrica_ok else None
        if classe_a is not None:
            dias_a[classe_a] += 1
        detalhar(
            "DIA", eid, cid, dia=dia, faixa_a_min=a, gravado_min=gravado,
            faixa_b_min=b, dif_a=classe_a, dif_b=None,
        )

    ref_a = faixa_mensal(faixas_a) if a_disponivel else None
    ref_b = faixa_mensal(faixas_b) if celulas else None
    classe_a = classificar(ref_a, mensal) if rubrica_ok else None
    classe_b = classificar(ref_b, ref_gab) if rubrica_ok else None
    detalhar(
        "COLAB", eid, cid, faixa_a_ref=ref_a, ref_mensal=mensal,
        faixa_b_ref=ref_b, ref_gab=ref_gab, dif_a=classe_a, dif_b=classe_b,
    )
    return classe_a, classe_b, dias_a


def main():
    resultados = {eid: Counter() for eid in EMPRESAS}
    try:
        calcular_turnos = geometria()
    except Exception as exc:
        registrar(exc, "geometria")
        calcular_turnos = None
    try:
        gabarito = ler_gabarito()
    except Exception as exc:
        registrar(exc, "gabarito")
        gabarito = None

    universo_incompleto = 0
    for eid, contagem in resultados.items():
        try:
            empresa = Empresa.objects.get(pk=eid)
            ids, mensais = universo(empresa)
            contagem["colabs"] = len(ids)
            colabs = Colaborador.objects.select_related("empresa").in_bulk(ids)
        except Exception as exc:
            registrar(exc, "universo", eid)
            universo_incompleto += 1
            continue

        rubrica_ok = janela_ok = False
        try:
            janela_ok

[truncado em 20000 de 23797 caracteres]

## 07/12 10:27 · sessao d2e764a95922 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: achado | proximo: rodar a c2 na VM com o mesmo GAB_TSV | onde: app/ponto/turnos.py:713

## Causa provável

A c1 passa `a` e `z` diretamente a `minuto()` no ramo de borda posicional. Ali, `_borda_posicional()` devolve duas instâncias de `Batida` como pontas da pausa. O acesso que falha é a leitura de `utcoffset` em `timezone.is_aware(ts)` quando `ts` ainda é uma `Batida`. A correção é ler `a.timestamp` e `z.timestamp`, exatamente como faz o consumidor no app. No ramo comum, `intervalos_do_turno()` já devolve pares de timestamps. `app/ponto/turnos.py:680`, `app/ponto/turnos.py:687`, `app/ponto/turnos.py:713`, `app/ponto/models.py:26`, `app/ponto/turnos.py:528`, `app/ponto/turnos.py:797`, `app/ponto/turnos.py:866`

`Turno` tem `entrada`, `saida` e `aberto`. A borda posicional exige uma entrada e um par de pausa concreto. No ramo comum, a guarda existente transforma a falta de borda em `LeiPendente("turno sem ambas as bordas confirmadas")`. A escala admite vínculo `None`, já tratado pela sonda, e `tipo_escala` é obrigatório quando há vínculo. Na régua, `fonte` vem de texto composto ou de `Sindicato.nome`, que é `CharField`. Esses contratos sustentam os acessos atuais da sonda. `app/ponto/turnos.py:43`, `app/ponto/turnos.py:319`, `app/ponto/turnos.py:675`, `app/ponto/turnos.py:680`, `app/escala/alimentacao.py:347`, `app/escala/models.py:874`, `app/escala/models.py:117`, `app/core/regua_cct.py:354`, `app/core/regua_cct.py:379`, `app/core/models.py:35`

Em memória, reproduzi o `AttributeError` da c1 e conferi a pausa de 45 minutos na c2, o ramo com pausa marcada, o motivo para turno aberto e o último quadro da sonda sob `exec`. A confirmação de que esse defeito responde pelos episódios agregados da VM e a execução integral da c2 em produção ficam [nao verificado]. `app/ponto/turnos.py:658`, `app/ponto/turnos.py:713`, `app/ponto/turnos.py:866`, `bin/sonda_leitura.sh:240`

## Sonda c2

O bloco contém o código completo. Na VM, mantenha antes dele a atribuição `GAB_TSV` da c1, com o mesmo conteúdo. O carregador conserva a leitura pelo caminho `GAB` quando esse arquivo está visível. O envelope monta `/app/logs` em `tmpfs`, por isso a execução pelo mesmo envelope usa o TSV injetado. O conteúdo do `r.md` segue nesta resposta, conforme a regra de só leitura. `sonda_c1.py:7`, `bin/sonda_leitura.sh:203`, `bin/sonda_leitura.sh:238`, `app/docs/RELATO.md:913`

```python
import unicodedata as _ud
def normalizar_nome_gab(s):
    s = _ud.normalize('NFKD', s)
    s = ''.join(c for c in s if not _ud.combining(c))
    return ' '.join(s.upper().split())
EMPRESAS_TSV = {"ja": 2, "jsp": 3, "g3": 4}

import builtins
import csv
import inspect
import io
import json
import re
from collections import Counter, defaultdict
from datetime import date, datetime, timedelta
from decimal import Decimal
from hashlib import sha256
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import _rubricas_map, janela_competencia
from ponto import turnos
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.dia_pago import rubricas_do_dia

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
EMPRESAS = (2, 3, 4)
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
CENT = Decimal("0.01")
PREC_DIA = Decimal("0.000001")
MIN_DIA, NOITE_INI, NOITE_FIM = 1440, 22 * 60, 5 * 60

ERROS = []
DETALHES = []

ATRIBUTO_PUBLICO = re.compile(
    r"'(?:Batida|Turno|NoneType|datetime|date|time|str|dict|list|tuple|int|bool|Decimal|"
    r"EscalaColaborador|TipoEscala|CelulaDia)' object has no attribute "
    r"'(?:timestamp|utcoffset|tzinfo|date|hour|minute|localtime|replace|total_seconds|"
    r"entrada|saida|aberto|batidas|tipo|data_turno|tipo_escala|tipo_ciclo|"
    r"intervalo_modo|INTERVALO_DURACAO|marcos_do_dia|pausas_do_dia|"
    r"dna|trabalha|get|upper|strip|split)'"
)


class Insumo(ValueError):
    pass


class LeiPendente(ValueError):
    pass


def mensagem_publica(exc):
    try:
        msg = " ".join(str(exc).splitlines())
    except Exception:
        return "[mensagem indisponivel]"
    if isinstance(exc, (Insumo, LeiPendente)):
        return msg[:200]
    if isinstance(exc, AttributeError) and ATRIBUTO_PUBLICO.fullmatch(msg):
        return msg[:200]
    if isinstance(exc, OSError):
        return "falha de leitura"
    return "[mensagem ocultada por privacidade]"


def registrar(exc, etapa, empresa=None, cid=None, dia=None):
    partes = [f"etapa={etapa}"]
    if empresa is not None:
        partes.append(f"empresa={empresa}")
    if cid is not None:
        partes.append(f"colab_id={cid}")
    if dia is not None:
        partes.append(f"dia={dia}")
    if not isinstance(exc, (LeiPendente, Insumo)):
        quadro = exc.__traceback__
        linha = None
        while quadro is not None:
            frame = quadro.tb_frame
            if (frame.f_globals is globals()
                    and frame.f_code.co_filename == registrar.__code__.co_filename):
                linha = quadro.tb_lineno
            quadro = quadro.tb_next
        if linha is not None:
            partes.append(f"em=sonda.py:{linha}")
    partes.append(f"msg={mensagem_publica(exc)}")
    ERROS.append((empresa, f"ERRO {type(exc).__name__} {' '.join(partes)}"))


def geometria():
    # Na cópia, os únicos dois imports locais desse cálculo buscam o
    # limiar da L-084 (app/ponto/turnos.py:1447 e :1708).
    # Executa em namespace privado a mesma geometria, com o limiar escrito
    # em app/docs/LEIS.md:116. Não altera o módulo nem o arquivo.
    fonte = inspect.getsource(turnos)
    nome_modulo = "ponto." + "motor_calculo_v2"
    importacao = f"from {nome_modulo} import {'Motor' + 'Base'} as _MB"
    limite = "_MB.CADASTRO_NAO_DESCREVE_MIN"
    if fonte.count(importacao) != 2 or fonte.count(limite) != 3:
        raise Insumo("revisar dependencias da geometria desta copia")
    fonte = fonte.replace(importacao, "pass").replace(limite, "180")
    escopo = {"__name__": turnos.__name__, "__file__": turnos.__file__}
    exec(compile(fonte, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def ler_gabarito():
    normalizar = globals().get("normalizar_nome_gab")
    empresas_tsv = globals().get("EMPRESAS_TSV")
    if not callable(normalizar) or not isinstance(empresas_tsv, dict):
        raise Insumo("faltam normalizador original e mapa de empresas do produtor TSV")
    if not set(EMPRESAS).issubset(empresas_tsv.values()):
        raise Insumo("mapa TSV sem todas as empresas do recorte")

    texto_vm = globals().get("GAB_TSV")
    entrada = (
        open(GAB, "r", encoding="utf-8-sig", newline="")
        if texto_vm is None
        else io.StringIO(texto_vm.removeprefix("\ufeff"), newline="")
    )
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for row in leitor:
            if None in row or any(value is None for value in row.values()):
                raise Insumo(f"TSV linha={leitor.line_num} numero de campos invalido")
            if row["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = empresas_tsv.get(row["empresa"].strip())
            if empresa is None:
                raise Insumo(f"TSV linha={leitor.line_num} empresa sem mapa")
            if empresa not in EMPRESAS:
                continue
            nome_hash = row["nome_sha256"].strip().lower()
            ref = row["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo(f"TSV linha={leitor.line_num} hash invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo(f"TSV linha={leitor.line_num} referencia invalida")
            valores[(empresa, nome_hash)].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem linhas da rubrica 25 no recorte")
    return normalizar, valores


def universo(empresa):
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(INI, FIM)
    )
    batidas = turnos.batidas_apuraveis(None).filter(
        colaborador__empresa=empresa, timestamp__date__range=(INI, FIM)
    )
    mensais = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, ano=ANO, mes=MES
    ).order_by().values_list("colaborador_id", "horas_noturnas"))
    ids = set(mensais)
    for qs in (celulas, batidas):
        ids.update(qs.order_by().values_list("colaborador_id", flat=True).distinct())
    return ids, mensais


def minuto(ts):
    if timezone.is_aware(ts):
        ts = timezone.localtime(ts)
    return ts.date().toordinal() * MIN_DIA + ts.hour * 60 + ts.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def trechos_previstos(colab, dia, cel, ec, celulas):
    dna = (cel.dna or {}) if cel is not None else {}
    tipo = ec.tipo_escala if ec is not None else None
    if ec is not None:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
    else:
        marcos = dna.get("marcos") or {}
        horas = {
            chave: datetime.strptime(hora, "%H:%M").time()
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [(horas.get(a), horas.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA]

    livre = dna.get("intervalo_livre")
    if livre is None and tipo is not None:
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
    if livre and tipo is None:
        raise LeiPendente("pausa por duracao sem modelo do dia")
    duracao = intervalo_cadastrado(tipo, dia=dia)[0] if livre else 0

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)

    fixas = []
    for inicio, fim in pausas:
        if inicio is None and fim is None:
            continue
        if inicio is None or fim is None or bordas is None:
            raise LeiPendente("pausa fixa com marcos incompletos")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not (bordas[0] <= a < z <= bordas[1]):
            raise LeiPendente("pausa fixa fora dos marcos do dia")
        if fixas and a < fixas[-1][1]:
            raise LeiPendente("pausas fixas fora de ordem ou sobrepostas")
        fixas.append((a, z))
    if bordas is None and cel is not None and cel.trabalha is True:
        raise LeiPendente("celula de trabalho sem marcos de inicio e fim")
    return bordas, fixas, duracao


def batidas_do_dia(do_dia):
    pos = turnos._borda_posicional(do_dia)
    if pos is not None:
        primeiro, ultimo, (a, z) = pos
        return (
            [(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
            [(minuto(a.timestamp), minuto(z.timestamp))],
        )
    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise LeiPendente("turno sem ambas as bordas confirmadas")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise LeiPendente("bordas do turno invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def pausas_pelas_batidas(reais, fixas, duracao):
    # L-032 e envelope do pareador em app/ponto/turnos.py:1234-1239.
    faltam = max(0, duracao - sum(z - a for a, z in reais))
    usadas = set()
    janelas = list(reais)
    for a, z in fixas:
        candidatas = [
            par for par in reais
            if abs(par[0] - a) <= 90 and abs(par[1] - z) <= 90
        ]
        if len(candidatas) > 1 or any(par in usadas for par in candidatas):
            raise LeiPendente("casamento ambiguo de pausa batida com pausa fixa")
        if candidatas:
            par = candidatas[0]
            usadas.add(par)
            faltam += max(0, (z - a) - (par[1] - par[0]))
        elif reais and len(fixas) == 1:
            raise LeiPendente("pausa batida e janela fixa sem correspondencia")
        else:
            janelas.append((a, z))
    return janelas, faltam


def minutos_noturnos(trechos, pausas, sem_posicao, prorrogacao):
    # Minuto civil local (app/ponto/turnos.py:567 e :588).
    # União evita contar a mesma marca ou janela duas vezes.
    pausa = {m for a, z in pausas for m in range(a, z)}
    trabalho, noite = set(), set()
    for a, z in trechos:
        parte = set(range(a, z)) - pausa
        trabalho.update(parte)
        noite.update(m for m in parte if m % MIN_DIA >= NOITE_INI or m % MIN_DIA < NOITE_FIM)
        if not prorrogacao:
            continue
        for ordinal in range(a // MIN_DIA, z // MIN_DIA + 1):
            virada = ordinal * MIN_DIA
            cinco = virada + NOITE_FIM
            if z <= cinco:
                continue
            madrugada = sum(m in parte for m in range(virada, cinco))
            cauda = parte.intersection(range(cinco, z))
            if madrugada and cauda:
                if madrugada <= sem_posicao:
                    raise LeiPendente("pausa sem posicao pode mudar a prorrogacao")
                noite.update(cauda)

    if sem_posicao > len(trabalho):
        raise LeiPendente("duracao cadastrada excede o trecho disponivel")
    # Menor e maior desconto noturno possíveis para a duração sem posição.
    minimo = max(0, sem_posicao - len(trabalho - noite))
    maximo = min(len(noite), sem_posicao)
    if minimo != maximo:
        raise LeiPendente("posicao da pausa cadastrada muda os minutos noturnos")
    return len(noite) - minimo


def minutos_legais(trechos, pausas, sem_posicao, regua, ciclo, cct_pendente):
    relogio = minutos_noturnos(
        trechos, pausas, sem_posicao, regua["prorrogacao_noturna_pos5h"]
    )
    if not relogio:
        return ZERO
    if cct_pendente:
        raise LeiPendente("regime ou aplicacao CCT sem resolucao")
    if not ciclo:
        raise LeiPendente("ciclo do turno sem cadastro para resolver hora reduzida")
    fonte = regua["fonte"].upper()
    if ciclo != "12x36" and ("SINEEPRES" in fonte or "SINDEPRESTEM" in fonte):
        raise LeiPendente("hora de 60 min da clausula sem campo para este ciclo")
    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        return Decimal(relogio)
    return Decimal(relogio) * 8 / 7


def referencia(minutos):
    # Mesma unidade e operação de arredondamento do TXT
    # (app/folha/export.py:34-43), aplicada depois da soma mensal.
    if minutos is None:
        return None
    return Decimal(round(float(minutos / 60) * 100)) / 100


def total(valores):
    return None if any(v is None for v in valores) else sum(valores, ZERO)


def subtrair(a, b):
    return None if a is None or b is None else a - b


def json_detalhe(obj):
    return json.dumps(obj, ensure_ascii=True, default=str, separators=(",", ":"))


def sondar_colab(colab, mensal, calcular_turnos, rubrica_ok, ref_gab):
    eid, cid = colab.empresa_id, colab.pk
    celulas = celulas_do_periodo([cid], INI, FIM)
    linhas = {linha.data: linha for linha in DiaPago.objects.filter(
        colaborador_id=cid, ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    )}
    por_dia = defaultdict(list)
    a_disponivel = calcular_turnos is not None
    if a_disponivel:
        try:
            for turno in calcular_turnos(colab, INI, FIM):
                por_dia[turno.data_turno].append(turno)
        except Exception as exc:
            registrar(exc, "parear", eid, cid)
            a_disponivel = False

    dias = sorted({d for _, d in celulas} | linhas.keys() | por_dia.keys())
    chaves = [(cid, d) for d in (dias or [FIM])]
    vinculos = vinculos_dos_dias(chaves)
    valores_a, valores_b, dias_diff = [], [], []
    cct_pendente = False
    sem_linha_diaria = 0
    regime = (colab.empresa.regime_trabalhista or "").strip()

    for chave in chaves:
        dia = chave[1]
        cel, ec = celulas.get(chave), vinculos[chave]
        ciclo = ((cel.dna or {}).get("tipo_ciclo") if cel is not None else None)
        if ciclo is None and ec is not None:
            ciclo = ec.tipo_escala.tipo_ciclo
        try:
            regua = regua_para(colab, dia, tipo_ciclo=ciclo)
            cct_dia = regime != "clt" and regua["regua_excedente"] != "legais"
            cct_pendente |= cct_dia
        except Exception as exc:
            registrar(exc, "regua", eid, cid, dia)
            regua = None
        if not dias:
            continue

        a = ZERO if a_disponivel and not por_dia[dia] else None
        b = ZERO if cel is not None and cel.trabalha is False else None
        if regua is not None:
            cadastro = None
            if por_dia[dia] or (cel is not None and cel.trabalha is True):
                try:
                    cadastro = trechos_previstos(colab, dia, cel, ec, celulas)
                except Exception as exc:
                    registrar(exc, "marcos", eid, cid, dia)

            if a_disponivel and por_dia[dia] and cadastro is not None:
                try:
                    trechos, reais = batidas_do_dia(por_dia[dia])
                    _, fixas, duracao = cadastro
                    pausas, faltam = pausas_pelas_batidas(reais, fixas, duracao)
                    a = minutos_legais(trechos, pausas, faltam, regua, ciclo, cct_dia)
                except Exception as exc:
                    registrar(exc, "batidas", eid, cid, dia)

            if cel is not None and cel.trabalha is True and cadastro is not None:
                try:
                    bordas, fixas, duracao = cadastro
                    b = minutos_legais([bordas], fixas, duracao, regua, ciclo, cct_dia)
                except Exception as exc:
                    registrar(exc, "escala", eid, cid, dia)

        if cel is not None and cel.trabalha is None:
            registrar(LeiPendente("celula com trabalha indeterminado"), "escala", eid, cid, dia)

        valores_a.append(a)
        if cel is not None:
            valores_b.append(b)
        rub = rubricas_do_dia(linhas.get(dia))
        gravado = Decimal(str(rub["noturnas"])) * 60 if rub["lavrada"] else None
        if gravado is None:
            sem_linha_diaria += 1
        dif = subtrair(a, gravado)
        if dif is not None and dif.quantize(PREC_DIA) != 0:
            dias_diff.append(dia.isoformat())
        DETALHES.append((
            "DIA", eid, cid,
            dict(dia=dia, min_lei=a, min_gravado=gravado,
                 min_previsto=b, dif_a_min=dif.quantize(PREC_DIA) if dif is not None else None),
        ))

    ref_a = referencia(total(valores_a)) if a_disponivel else None
    ref_b = referencia(total(valores_b)) if celulas else None
    soma_diaria = (
        referencia(sum((Decimal(str(rubricas_do_dia(l)["noturnas"])) * 60
                        for l in linhas.values()), ZERO))
        if linhas else None
    )
    return dict(
        dif_a=subtrair(ref_a, mensal) if rubrica_ok else None,
        dif_b=subtrair(ref_b, ref_gab) if rubrica_ok else None,
        dias=dias_diff,
        ref_batidas=ref_a, ref_mensal=mensal, ref_escala=ref_b, ref_gab=ref_gab,
        mensal_menos_diarios_disponiveis=subtrair(mensal, soma_diaria),
  

[truncado em 20000 de 26183 caracteres]

## 07/12 10:26 · sessao fa423d7f9452 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Corrigi na cópia o laço introduzido pelo c11. O silenciamento registra a trava do colaborador. Na aprovação, `captureOnCommitCallbacks(execute=True)` executava o callback com a transação ainda aberta, e cada execução enfileirava outra antes de consultar a célula. [Caminho do laço no r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:5)

O cartório agora consulta a célula antes de agendar. Quando precisa adiar, o callback aguarda o fim do `atomic`. O julgamento relê a célula sob a trava da Empresa. Mantive o teste original no `TestCase`, com as asserções de fechamento, lastro e limpeza do marcador. [cartorio.py:2363](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2363) · [cartorio.py:1063](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:1063) · [Teste original:81](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/tests/test_s4_pendente_suspende_cobranca.py:81) [nao verificado]

**RED-CERTO.** Os dois testes novos falharam no c11 e passaram com a cura. Mover a consulta para depois do agendamento deixou **1 callback onde se esperava 0**. Remover a guarda do `atomic` fez a captura deixar **2 onde se esperava 1**. Ao todo, passaram 68 testes locais sem banco. [Provas e mutantes no r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:13) [nao verificado]

O `isola_c5` após a cura segue **[nao verificado]**. O Python local não importa `django.core`, e a integração exige o PostgreSQL de CI. O commit ficou pendente pela proibição expressa nas regras da volta. O corpo solicitado está no `r.md`. [Limite da execução](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:17) · [Corpo do commit](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:24) [nao verificado]

## 07/12 10:23 · sessao 5d2faa1ea471 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Cura c8 aplicada na cópia. **55 testes sem banco passaram**, incluindo os quatro selos afetados pelo `NameError`. [r.md:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:7) [nao verificado]

O extrator compila a constante S148 junto com as funções, a partir do mesmo texto que os selos usam para aplicar mutações. [test_dedup_retratada_c1.py:45](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_dedup_retratada_c1.py:45)  
Os **300 s** continuam definidos uma única vez em produção. [registro_batida.py:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/registro_batida.py:7)

- **RED e mutantes.** Reproduzi os 24 `NameError`. O teste novo também cai na base. Omitir a constante do trecho reproduz o erro. Injetar o valor do módulo importado ignora os 120 s da fonte mutada e falha por `ignorada_intervalo` em vez de `ok`. [test_dedup_retratada_c2.py:262](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_dedup_retratada_c2.py:262) [nao verificado]
- **Relógio, regressão da obra.** Fixei o instante da fixture e removi a entrada obsoleta. Os três testes do selo passaram com `unittest.TestCase` no lugar de `SimpleTestCase`. Repor a entrada faz `test_a_lista_so_encolhe` falhar novamente. [r.md:8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:8) [nao verificado]
- **Fatia 2, falha de base.** O mesmo `assertIn` falha no ancestral comum e no `main` local. Na cópia falta `url_autorizar_marcados`. No `main` atual falta `limite_decisao_rotulo`. O selo foi preservado. [r.md:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:9)

O POST com ORM e a suíte Django integral ficam **[nao verificado]**. O commit ficou pendente porque o diretório Git comum está fora das raízes de escrita. O corpo `OBRA` e `LEI-AKITA` está no relatório. [r.md:11](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:11) [nao verificado]

## 07/12 10:16 · sessao c2b99430d81b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o recorte e os mutantes na pista | onde: app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257

- **PDF da competência 12.** O dublê agora fornece a flag, o dia de trabalho e a lista vazia de pausas. As asserções de dia herdado e igualdade tela/PDF foram preservadas. Retirar qualquer um dos três atributos reproduziu isoladamente o `AttributeError`. `app/ponto/tests/test_ramo2_heranca_vao.py:685` · `app/ponto/tests/test_ramo2_heranca_vao.py:727`
- **L-031.** Os 16 subcasos mantêm as duas apurações e comparam os dias na ordem dos períodos, consultando o mapa de cada resultado. Restaurar a igualdade direta reproduziu a falha por identidade. Fazer `_intervalo_pre_assinalado` retornar `(None, (), 0)` devolveu 60 minutos indenizados em vez de zero no ramo isolado dos dois motores. `app/ponto/tests/test_he_intra_dobrada.py:90` · `app/ponto/tests/test_he_intra_dobrada.py:116` · `app/ponto/motor_calculo_v2.py:2081`
- **I26-D1.** A O271 alinha 12h ao `hii` por custo. Pelo papel no turno fechado, a ata classifica a batida como entrada e deixa os dois marcos da pausa livres. O fixture declara `intervalo_indenizavel=True` só no D1, preservando **426 minutos trabalhados e 234 de atraso**. Retirar essa configuração devolveu **366 e 294** no check isolado. `app/escala/utils.py:403` · `app/escala/utils.py:514` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:111` · `app/ponto/tests/test_o280_bateria_da_lei.py:5849`

O vermelho de base segue com `SELO-LE-O-RELATO-ROTACIONADO`. Sintaxe, `git diff --check` e checks em memória passaram. O recorte Django, o aceite RED-CERTO, o opus e o DIFF da rubrica 243 na sombra ficam **[nao verificado]**. O commit ficou pendente porque o Git da worktree grava metadados fora das raízes autorizadas. [app/r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:9) [nao verificado]

## 07/12 10:14 · sessao ff0bdcb0b199 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar a suíte com Django e registrar o commit | onde: app/ponto/turnos.py:1866

O commit `2e3ccd605` levou a chamada ao pareador para dentro do carregador. A cura devolve a chamada direta a `turnos_do_colab`. O carregador entrega os dados, e a casca e `CargaDaJanela.turnos` usam o mesmo corpo puro. [turnos.py:1866](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/turnos.py:1866) · [turnos.py:3138](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/turnos.py:3138)

**RED-CERTO.** Na base, o selo falhou na asserção da chamada direta. Com a cura, passaram os cinco testes estruturais executados com `unittest.TestCase` em memória. O mutante substitui a chamada da casca por `return []` e faz o selo falhar na mesma asserção. [Selo:187](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:187) · [Comando reproduzível](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:22) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_selo_motor_nao_pareia_pelo_tipo_gravado \
  ponto.tests.test_gestao_he_c9 \
  ponto.tests.test_motor_he_c9 \
  ponto.tests.test_par_pelo_turno
```

O comando terminou com quatro erros de importação do Django. O selo completo e os testes da obra ficam [nao verificado]. O commit ficou pendente pela proibição de `git commit` no brief. A mensagem com `OBRA` e `LEI-AKITA` está no relatório. [Resultado da execução](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:10) · [Mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:74) [nao verificado]

## 07/12 10:14 · sessao a54880a2451d · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o teste do desfazer. Ele agora chama `retratar_humano.desfazer`, a mesma porta da view, e verifica que o mensal passa de `0` a `1` antes dos callbacks. A porta já pede a relavra no ato ao escritor único. O c3 confirma a invalidação da jornada de 23/10, a lavra de 10/2026 e a preservação de 11/2026, marcada como entregue no cenário. [views.py:3481](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/views.py:3481) · [retratar_humano.py:204](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/retratar_humano.py:204) · [teste da publicação:246](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:246) · [c3:69](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:69) [nao verificado]

**RED e mutantes em memória**

- O teste antigo chamava `anotar` sem `relavrar_no_ato` e falhava com `0 != 1`. No teste corrigido, forçar `desfez_retratacao = False` ou adiar a relavra para `on_commit` devolveu o mesmo `0 != 1`. [r.md:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5) · [r.md:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:11) [nao verificado]
- No c3, usar só a data da saída eliminou a consulta de outubro. Antecipar a jornada em um dia produziu `22/10` onde o teste esperava `23/10`. Desativar o veto da competência entregue produziu uma segunda invalidação, em `24/10`. [r.md:12](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12) · [r.md:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13) [nao verificado]

**Validação local:** 20 testes sem banco passaram. O recorte ampliado de 66 casos teve um erro de importação de `django.db`, reproduzido isoladamente. O vermelho de base da fatia 2 segue com `SELO-LE-O-RELATO-ROTACIONADO`. [r.md:17](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:17) · [r.md:18](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18) [nao verificado]

A pista fica com a sessão. Certificação do Code e verificação do opus [nao verificado]. O commit ficou pendente porque os metadados Git da worktree ficam fora das raízes autorizadas para escrita. [r.md:19](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:19) [nao verificado]

## 07/12 10:13 · sessao b11b6d10d35e · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar na VM a normalizacao de nome e o mapa de empresas do gerador do TSV | onde: app/docs/RELATO.md:912

A rubrica **25 / 0025** é `adicional_noturno`. O export lê `FechamentoMensal.horas_noturnas`, em horas, e `_rubricas_map` dá precedência ao cadastro ativo da empresa sobre o global. A sonda confere código e tipo em cada empresa. O corte 21 produz **21/10/2026 a 20/11/2026**, inclusive. O corte efetivo e o mapa das três empresas serão conferidos pela sonda na VM. `app/folha/export.py:34`, `app/folha/export.py:442`, `app/folha/export.py:461`, `app/folha/export.py:1100`, `app/ponto/models.py:416`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:48` [nao verificado]

### Régua da sonda

- **Batidas e dia.** O universo é a união de colaboradores com `CelulaDia`, batida apurável na janela civil ou fechamento da competência, sem filtro de situação ou de status do fechamento. O pareador lê o histórico de batidas apuráveis e atribui a madrugada ao `data_turno`. A sonda usa a borda posicional da L-115 quando o juiz a reconhece. Ela usa os instantes das batidas e conserva o trecho trabalhado após a saída prevista, conforme a emenda da L-097. A classificação desse trecho como HE fica fora da medição. `app/ponto/turnos.py:2997`, `app/ponto/turnos.py:3122`, `app/ponto/turnos.py:3200`, `app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:153`, `app/docs/CORTES.md:645`
- **Pausa.** L-032 retira o intervalo cadastrado da jornada. A pausa efetiva reconhecida pelo pareador usa seus próprios instantes, inclusive quando deslocada dentro do envelope. A pausa fixa sem par reconhecido usa a janela declarada do dia, limitada ao trecho de trabalho. A sonda desconta a interseção da pausa com a mesma janela noturna da jornada, inclusive na prorrogação. As pausas fixas do previsto vêm do DNA da célula, inclusive o segundo par. `app/docs/LEIS.md:80`, `app/ponto/turnos.py:485`, `app/ponto/turnos.py:690`, `app/ponto/turnos.py:1234`, `app/escala/models.py:1177`, `app/docs/BACKLOG.md:2851`, `app/docs/PROMPTS.md:1759`
- **Janela, redução e prorrogação.** A janela-base é 22h–05h. A hora legal é de 52min30s, salvo o afastamento cadastrado da redução no 12x36. Para CLT declarada, a prorrogação fica desligada no 12x36 e ligada na jornada comum. Em CCT vale o flag do sindicato vigente, resolvido por empresa e praça do vínculo do dia. A aplicação da praça vence a geral e o empate é lacuna de cadastro. A sonda consulta essa régua no dia do turno. Usa como evidência de continuidade o trabalho na madrugada e a cauda da mesma jornada fechada, preservando a continuidade através de pausa reconhecida. O percentual do adicional não entra na conversão da referência em horas. `app/docs/LEIS.md:83`, `app/docs/LEIS.md:84`, `app/core/models.py:34`, `app/core/models.py:72`, `app/core/models.py:119`, `app/core/regua_cct.py:153`, `app/core/regua_cct.py:231`, `app/core/regua_cct.py:297`, `app/core/regua_cct.py:352`, `app/docs/PROMPTS.md:1937`, `app/folha/export.py:34`, `app/folha/export.py:461`
- **Escala e gravado.** O previsto diário usa `CelulaDia.trabalha`, `EC.marcos_do_dia` e `EC.pausas_do_dia`, respeitando a virada. O fechamento guarda o total mensal. A leitura diária vem de `DiaPago`, `tipo=dia`, `versao=motor`, via `rubricas_do_dia()['noturnas']`. A ausência de linha diária fica como `null`. A sonda mostra o resíduo entre o mensal e a soma das linhas diárias disponíveis, sem atribuí-lo a um dia. `app/escala/models.py:1109`, `app/escala/models.py:1177`, `app/escala/models.py:1692`, `app/escala/servico_jornada.py:69`, `app/ponto/models.py:314`, `app/ponto/models.py:401`, `app/ponto/services/dia_pago.py:583`, `app/ponto/services/dia_pago.py:947`
- **Diferenças.** `dif_a` é referência pelas batidas menos horas do fechamento. `dif_b` é referência pela escala menos referência do TSV. As duas convertem a soma mensal para horas centesimais no fim. `dias_dif_a` conta diferenças diárias observadas, inclusive quando se cancelam no mês. Uma diferença mensal com dias desconhecidos ou resíduo precisa dessa evidência antes de ser atribuída a defeito com data. `dif_b=0` mostra coincidência com a escala no recorte, sem verificar o procedimento do DP. `app/folha/export.py:34`, `app/ponto/services/fechamento.py:1187`, `app/ponto/services/dia_pago.py:947`, `app/docs/RELATO.md:912` [nao verificado]

lei: L-032 manda deduzir a duração cadastrada, mas não dá posição no relógio à pausa livre ou ao complemento de uma pausa curta. Se posições possíveis mudarem o total noturno, a sonda emite `ERRO LeiPendente` e deixa o lado indeterminado. Também pede revisão se a posição puder mudar a própria incidência da prorrogação. `app/docs/LEIS.md:80`, `app/ponto/turnos.py:690`, `app/ponto/juiz_batida.py:379`, `app/docs/PROMPTS.md:1759`

lei: L-032 não define janela, redução ou prorrogação. A janela-base vem da regra escrita e o cadastro expõe a prorrogação, sem campos de início e fim em `Sindicato`. O código cadastral só representa o afastamento da redução no 12x36, embora o registro da cláusula 10 do SINEEPRES cite hora de 60 minutos. A sonda sinaliza a combinação identificada como SINEEPRES/SINDEPRESTEM fora do 12x36, com noturno positivo, em vez de adjudicar a referência. A identificação e a configuração efetivas na VM estão [nao verificado]. `app/docs/LEIS.md:80`, `app/docs/LEIS.md:83`, `app/docs/LEIS.md:84`, `app/core/models.py:34`, `app/core/regua_cct.py:153`, `app/docs/PROMPTS.md:1293`

### Uso pela sessão

O anexo `base_sonda_contraste5.py` fornecido não contém a função de normalização nem o casamento do TSV. A cópia confirma o contrato de SHA-256 do nome completo, sem `cod_colab`. Na VM, a sessão deve antepor ao bloco a **função pura original** `normalizar_nome_gab(nome)` e o dicionário `EMPRESAS_TSV` com as chaves do produtor, no formato `{rotulo_tsv: empresa_id}`. Os aliases do exemplo não demonstram a correspondência com os IDs. O bloco reporta falta desse insumo sem apresentar `dif_b` ou contar falsos `sem_gabarito`. `app/docs/RELATO.md:912`, `app/docs/RELATO.md:918` [nao verificado]

O wrapper da cópia monta `/app/logs` em `tmpfs` e passa apenas a sonda. Se o TSV não estiver visível no contêiner, a sessão pode antepor `GAB_TSV` com o **texto lido do arquivo na própria VM**, pelo mesmo mecanismo de injeção já registrado. A sonda aceita essa entrada ou abre `GAB` em leitura. Ela escreve as três `TABELA`, os `ERRO` e o `FIM`, nessa ordem, antes de `COLAB` e `DIA`. O bloco está entregue aqui em formato de `r.md`. A execução Django, os totais e os dados da VM estão [nao verificado]. `bin/sonda_leitura.sh:203`, `bin/sonda_leitura.sh:214`, `bin/sonda_leitura.sh:235`, `app/docs/RELATO.md:918`

### Sonda

```python
import builtins
import csv
import inspect
import io
import json
import re
from collections import Counter, defaultdict
from datetime import date, datetime, timedelta
from decimal import Decimal
from hashlib import sha256
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import _rubricas_map, janela_competencia
from ponto import turnos
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.dia_pago import rubricas_do_dia

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
EMPRESAS = (2, 3, 4)
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
CENT = Decimal("0.01")
PREC_DIA = Decimal("0.000001")
MIN_DIA, NOITE_INI, NOITE_FIM = 1440, 22 * 60, 5 * 60

ERROS = []
DETALHES = []


class Insumo(ValueError):
    pass


class LeiPendente(ValueError):
    pass


def registrar(exc, etapa, empresa=None, cid=None, dia=None):
    partes = [f"etapa={etapa}"]
    if empresa is not None:
        partes.append(f"empresa={empresa}")
    if cid is not None:
        partes.append(f"colab_id={cid}")
    if dia is not None:
        partes.append(f"dia={dia}")
    # Mensagens do ORM ou do parser podem incorporar dados individuais.
    if isinstance(exc, (Insumo, LeiPendente, OSError)):
        msg = str(exc) if not isinstance(exc, OSError) else "falha de leitura"
        partes.append(msg.replace("\n", " ").replace("\r", " "))
    ERROS.append((empresa, f"ERRO {type(exc).__name__} {' '.join(partes)}"))


def geometria():
    # Na cópia, os únicos dois imports locais desse cálculo buscam o
    # limiar da L-084 (app/ponto/turnos.py:1447 e :1708).
    # Executa em namespace privado a mesma geometria, com o limiar escrito
    # em app/docs/LEIS.md:116. Não altera o módulo nem o arquivo.
    fonte = inspect.getsource(turnos)
    nome_modulo = "ponto." + "motor_calculo_v2"
    importacao = f"from {nome_modulo} import {'Motor' + 'Base'} as _MB"
    limite = "_MB.CADASTRO_NAO_DESCREVE_MIN"
    if fonte.count(importacao) != 2 or fonte.count(limite) != 3:
        raise Insumo("revisar dependencias da geometria desta copia")
    fonte = fonte.replace(importacao, "pass").replace(limite, "180")
    escopo = {"__name__": turnos.__name__, "__file__": turnos.__file__}
    exec(compile(fonte, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def ler_gabarito():
    normalizar = globals().get("normalizar_nome_gab")
    empresas_tsv = globals().get("EMPRESAS_TSV")
    if not callable(normalizar) or not isinstance(empresas_tsv, dict):
        raise Insumo("faltam normalizador original e mapa de empresas do produtor TSV")
    if not set(EMPRESAS).issubset(empresas_tsv.values()):
        raise Insumo("mapa TSV sem todas as empresas do recorte")

    texto_vm = globals().get("GAB_TSV")
    entrada = (
        open(GAB, "r", encoding="utf-8-sig", newline="")
        if texto_vm is None
        else io.StringIO(texto_vm.removeprefix("\ufeff"), newline="")
    )
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for row in leitor:
            if None in row or any(value is None for value in row.values()):
                raise Insumo(f"TSV linha={leitor.line_num} numero de campos invalido")
            if row["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = empresas_tsv.get(row["empresa"].strip())
            if empresa is None:
                raise Insumo(f"TSV linha={leitor.line_num} empresa sem mapa")
            if empresa not in EMPRESAS:
                continue
            nome_hash = row["nome_sha256"].strip().lower()
            ref = row["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo(f"TSV linha={leitor.line_num} hash invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo(f"TSV linha={leitor.line_num} referencia invalida")
            valores[(empresa, nome_hash)].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem linhas da rubrica 25 no recorte")
    return normalizar, valores


def universo(empresa):
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(INI, FIM)
    )
    batidas = turnos.batidas_apuraveis(None).filter(
        colaborador__empresa=empresa, timestamp__date__range=(INI, FIM)
    )
    mensais = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, ano=ANO, mes=MES
    ).order_by().values_list("colaborador_id", "horas_noturnas"))
    ids = set(mensais)
    for qs in (celulas, batidas):
        ids.update(qs.order_by().values_list("colaborador_id", flat=True).distinct())
    return ids, mensais


def minuto(ts):
    if timezone.is_aware(ts):
        ts = timezone.localtime(ts)
    return ts.date().toordinal() * MIN_DIA + ts.hour * 60 + ts.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def trechos_previstos(colab, dia, cel, ec, celulas):
    dna = (cel.dna or {}) if cel is not None else {}
    tipo = ec.tipo_escala if ec is not None else None
    if ec is not None:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
    else:
        marcos = dna.get("marcos") or {}
        horas = {
            chave: datetime.strptime(hora, "%H:%M").time()
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [(horas.get(a), horas.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA]

    livre = dna.get("intervalo_livre")
    if livre is None and tipo is not None:
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
    if livre and tipo is None:
        raise LeiPendente("pausa por duracao sem modelo do dia")
    duracao = intervalo_cadastrado(tipo, dia=dia)[0] if livre else 0

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)

    fixas = []
    for inicio, fim in pausas:
        if inicio is None and fim is None:
            continue
        if inicio is None or fim is None or bordas is None:
            raise LeiPendente("pausa fixa com marcos incompletos")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not (bordas[0] <= a < z <= bordas[1]):
            raise LeiPendente("pausa fixa fora dos marcos do dia")
        if fixas and a < fixas[-1][1]:
            raise LeiPendente("pausas fixas fora de ordem ou sobrepostas")
        fixas.append((a, z))
    if bordas is None and cel is not None and cel.trabalha is True:
        raise LeiPendente("celula de trabalho sem marcos de inicio e fim")
    return bordas, fixas, duracao


def batidas_do_dia(do_dia):
    pos = turnos._borda_posicional(do_dia)
    if pos is not None:
        primeiro, ultimo, (a, z) = pos
        return (
            [(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
            [(minuto(a), minuto(z))],
        )
    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise LeiPendente("turno sem ambas as bordas confirmadas")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise LeiPendente("bordas do turno invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def pausas_pelas_batidas(reais, fixas, duracao):
    # L-032 e envelope do pareador em app/ponto/turnos.py:1234-1239.
    faltam = max(0, duracao - sum(z - a for a, z in reais))
    usadas = set()
    janelas = list(reais)
    for a, z in fixas:
        candidatas = [
            par for par in reais
            if abs(par[0] - a) <= 90 and abs(par[1] - z) <= 90
        ]
        if len(candidatas) > 1 or any(par in usadas for par in candidatas):
            raise LeiPendente("casamento ambiguo de pausa batida com pausa fixa")
        if candidatas:
            par = candidatas[0]
            usadas.add(par)
            faltam += max(0, (z - a) - (par[1] - par[0]))
        elif reais and len(fixas) == 1:
            raise LeiPendente("pausa batida e janela fixa sem correspondencia")
        else:
            janelas.append((a, z))
    return janelas, faltam


def minutos_noturnos(trechos, pausas, sem_posicao, prorrogacao):
    # Minuto civil local (app/ponto/turnos.py:567 e :588).
    # União evita contar a mesma marca ou janela duas vezes.
    pausa = {m for a, z in pausas for m in range(a, z)}
    trabalho, noite = set(), set()
    for a, z in trechos:
        parte = set(range(a, z)) - pausa
        trabalho.update(parte)
        noite.update(m for m in parte if m % MIN_DIA >= NOITE_INI or m % MIN_DIA < NOITE_FIM)
        if not prorrogacao:
            continue
        for ordinal in range(a // MIN_DIA, z // MIN_DIA + 1):
            virada = ordinal * MIN_DIA
            cinco = virada + NOITE_FIM
            if z <= cinco:
                continue
            madrugada = sum(m in parte for m in range(virada, cinco))
            cauda = parte.intersection(range(cinco, z))
            if madrugada and cauda:
                if madrugada <= sem_posicao:
                    raise LeiPendente("pausa sem posicao pode mudar a prorrogacao")
                noite.update(cauda)

    if sem_posicao > len(trabalho):
        raise LeiPendente("duracao cadastrada excede o trecho disponivel")
    # Menor e maior desconto noturno possíveis para a duração sem posição.
    minimo = max(0, sem_posicao - len(trabalho - noite))
    maximo = min(len(noite), sem_posicao)
    if minimo != maximo:
        raise LeiPendente("posicao da pausa cadastrada muda os minutos noturnos")
    return len(noite) - minimo


def minutos_legais(trechos, pausas, sem_posicao, regua, ciclo, cct_pendente):
    relogio = minutos_noturnos(
        trechos, pausas, sem_posicao, regua["prorrogacao_noturna_pos5h"]
    )
    if not relogio:
        return ZERO
    if cct_pendente:
        raise LeiPendente("regime ou aplicacao CCT sem resolucao")
    if not ciclo:
        raise LeiPendente("ciclo do turno sem cadastro para resolver hora reduzida")
    fonte = regua["fonte"].upper()
    if ciclo != "12x36" and ("SINEEPRES" in fonte or "SINDEPRESTEM" in fonte):
        raise LeiPendente("hora de 60 min da clausula sem campo para este ciclo")
    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        return Decimal(relogio)
    return Decimal(relogio) * 8 / 7


def referencia(minutos):
    # Mesma unidade e operação de arredondamento do TXT
    # (app/folha/export.py:34-43), aplicada depois da soma mensal.
    if minutos is None:
        return None
    return Decimal(round(float(minutos / 60) * 100)) / 100


def total(valores):
    return None if any(v is None for v in valores) else sum(valores, ZERO)


def subtrair(a, b):
    return None if a is None or b is None else a - b


def json_detalhe(obj):
    return json.dumps(obj, ensure_ascii=True, default=str, separators=(",", ":"))


def sondar_colab(colab, mensal, calcular_turnos, rubrica_ok, ref_gab):
    eid, cid = colab.empresa_id, colab.pk
    celulas = celulas_do_periodo([cid], INI, FIM)
    linhas = {linha.data: linha for linha in DiaPago.objects.filter(
        colaborador_id=cid, ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    )}
    por_dia = defaultdict(list)
    a_disponivel = calcular_turnos is not None
    if a_disponivel:
        try:
            for turno in calcular_turnos(colab, INI, FIM):
                por_dia[turno.data_turno].append(turno)
        except Exception as exc:
            registrar(exc, "parear", eid, cid)
            a_disponivel = False

    dias = sorted({d for _, d in celulas} | linhas.keys() | por_dia.keys())
    chaves = [(cid, d) for d in (dias or [FIM])]
    vinculos = vinculos_dos_dias(chaves)
    valores_a, valores_b, dias_diff = [], [], []
    cct_pendente = False
    sem_linha_diaria = 0
    regime = (colab.empresa.regime_trabalhista or "").strip()

    for chave in chaves:
        dia = chave[1]
        cel, ec = celulas.get(chave), vinculos[chave]
        ciclo = ((cel.dna or {}).get("tipo_ciclo") if cel is not None else None)
        if ciclo is None and ec is not None:
            ciclo = ec.tipo_escala.tipo_ciclo
        try:
            regua = regua_para(colab, dia, tipo_ciclo=ciclo)
            cct_dia = regime != "clt" and regua["reg

[truncado em 20000 de 29460 caracteres]

## 07/12 10:05 · sessao 2cdbf1da2bc3 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: completar o duble do PDF, corrigir a comparacao do RED e conferir a elegibilidade B1 no I26-D1 | onde: app/ponto/motor_calculo_v2.py:2087

O recorte tem **18 falhas e 1 erro**. Três métodos concentram os 18 registros da CURA, já contando os 16 subcasos do RED L-031. O outro método é da BASE. `app/ponto/tests/test_he_intra_dobrada.py:115` · `app/ponto/tests/test_o280_bateria_da_lei.py:1321` · `app/ponto/tests/test_ramo2_heranca_vao.py:720` · `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257`

### `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira`

- **CURA.** O teste e o dublê são iguais no main `c42327017` e na cura `f5a87d3f0`. O caminho do main não lê a flag. A cura passou a lê-la durante a apuração da tela, antes da chamada ao PDF. Resultado integral do teste no main [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:680` · `app/ponto/tests/test_ramo2_heranca_vao.py:720` · main `app/ponto/motor_calculo_v2.py:3061` · cura `app/ponto/motor_calculo_v2.py:3114`
- **Causa.** O `SimpleNamespace` de `tipo_escala` não tem `intervalo_indenizavel`, que o novo ramo lê diretamente. `app/ponto/tests/test_ramo2_heranca_vao.py:40` · `app/ponto/motor_calculo_v2.py:2112`
- **Próxima volta.** Completar o dublê local. O cenário usa vínculo sem pausa cadastrada. Declarar a flag e, se usar `False` como no default do modelo, fornecer também o contrato de dia de trabalho e de lista de pausas vazia. Preservar as asserções de dia herdado e igualdade tela/PDF. `app/escala/models.py:108` · `app/ponto/motor_calculo_v2.py:2111` · `app/ponto/tests/test_ramo2_heranca_vao.py:684` · `app/ponto/tests/test_ramo2_heranca_vao.py:724`

### `test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia`

- **CURA, 16 subcasos.** O método foi acrescentado pela cura. São oito casos de `Motor12x36` e oito de `MotorComercial`, com `False` e `True` para cada pausa ausente, completa, curta e abaixo do piso. Todos os tracebacks chegam à última asserção, depois das verificações de previsto, desconto, indenização, trabalhado e HE. Main `app/ponto/tests/test_he_intra_dobrada.py:77` · cura `app/ponto/tests/test_he_intra_dobrada.py:78` · `app/ponto/tests/test_he_intra_dobrada.py:89` · `app/ponto/tests/test_he_intra_dobrada.py:104` · `app/ponto/tests/test_he_intra_dobrada.py:115`
- **Causa.** A igualdade dos dois `ResultadoMes` inclui `dia_da_jornada`. O motor já indexava esse mapa por `id(periodo)`, e cada execução cria outro período para a mesma data. Main `app/ponto/motor_calculo_v2.py:2744` · cura `app/ponto/motor_calculo_v2.py:313` · `app/ponto/motor_calculo_v2.py:2797`
- **Próxima volta.** Manter as duas execuções e os demais asserts. Comparar os dias na ordem dos períodos, consultando o `id()` de cada período no mapa do próprio resultado. `app/ponto/tests/test_he_intra_dobrada.py:115` · `app/docs/LEIS.md:136`
- **Escopo do `MotorComercial`.** Está dentro do aval V2 e já chama `_intervalo_pre_assinalado` neste commit. Seus oito vermelhos pedem a mesma correção no teste. A L-031 já dá a regra, portanto o motor não vira linha de lei. `app/docs/BACKLOG.md:2851` · `app/ponto/motor_calculo_v2.py:3586` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:138`

### `test_i26_D1_a_batida_no_hii_e_saida_PARA_o_intervalo`

- **CURA.** O teste e a expectativa `426 trabalhados / 234 de atraso` já existem no main. No caminho do main, o motor carimba os intervalos julgados. A dedução contratual que explica a diferença foi introduzida pela cura. Execução do teste no main [nao verificado]. Main `app/ponto/tests/test_o280_bateria_da_lei.py:5830` · main `app/ponto/motor_calculo_v2.py:3061` · cura `app/ponto/motor_calculo_v2.py:3125`
- **Causa.** Com a flag `False`, o ramo novo toma as duas pontas do par como prova de ausência de batida na pausa e tira os 60 min de 12h–13h. O trabalhado cai de 426 para 366 e o teto da L-093 sobe de 234 para `660 − 366 = 294`. `app/ponto/tests/test_o280_bateria_da_lei.py:1167` · `app/escala/models.py:108` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/motor_calculo_v2.py:2125` · `app/ponto/motor_calculo_v2.py:3125` · `app/ponto/motor_calculo_v2.py:1331`
- **Próxima volta.** Conferir a batida das 12h pela autoridade da pausa. A O271 a alinha em `hii` para decidir a pontualidade, e o código distingue esse alinhamento por custo do papel da batida. O aval manda decidir por pausa. Zero batidas é B1. Uma ponta segue pela lâmpada. O estado da lâmpada no caso executado fica [nao verificado]. Se houver uma ponta, corrigir o predicado da cura e preservar `426/234`. Se a autoridade confirmar B1, explicitar `intervalo_indenizavel=True` apenas no D1 para conservar a prova numérica da O271/L-093, com `False` coberto pelo RED L-031. `app/escala/utils.py:403` · `app/ponto/juiz_batida.py:294` · `logs/AVAIS-1515/INTERVALO-LEIS-1-4-2611.txt:1` · `app/ponto/tests/test_o280_bateria_da_lei.py:1269` · `app/ponto/tests/test_o280_bateria_da_lei.py:5849` · `app/ponto/tests/test_he_intra_dobrada.py:89`

### `test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`

- **BASE.** O teste existe no main e a cura não altera o teste, o template ou o `RELATO.md` em relação à sua base `91c8ff302`. No `RELATO.md` de `c42327017`, os dois primeiros nomes checados estão presentes e `limite_decisao_rotulo` está ausente. Isso determina a mesma falha no mesmo `assertIn` por inspeção. O `RELATO` registra uma execução anterior no main com falha nesse assert. Execução no SHA exato `c42327017` [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60` · `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254` · main `app/docs/RELATO.md:789` · main `app/docs/RELATO.md:834`
- **Causa.** O selo lê apenas o `RELATO.md` vivo, mas o pedido com `limite_decisao_rotulo` foi movido ao `RELATO-ARQUIVO.md`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` · `app/docs/RELATO-ARQUIVO.md:25723` · `app/docs/BACKLOG.md:1913`
- **Próxima volta.** Registrar o vermelho de base e deixar o reparo com `SELO-LE-O-RELATO-ROTACIONADO`. O aval já aceita o mesmo teste e o mesmo assert quando varia o nome citado na mensagem. `app/docs/BACKLOG.md:1913` · `app/docs/PROMPTS.md:3613` · `app/docs/PROMPTS.md:3616`

Depois das correções, repetir o recorte. A entrega da obra pede também a rubrica 243 da comp. 11 na sombra, antes e depois, com DIFF ao DP. Resultado dessa medição [nao verificado]. `app/docs/PROMPTS.md:3619`

## 07/12 10:04 · sessao 04f62f43a8c9 · BECO-FATIA-3-EXPORT-FORA · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: alinhar o hunk do Raio-X e medir DINHEIRO 1 e lista | onde: app/folha/views.py:600

# BECO-FATIA-3-EXPORT-FORA — Dossiê antes do construtor

Base `ca8d1e6012e9bf03f2c01baf54d66c33df0170ed`. Conferi os três arquivos do mapa contra o objeto Git desse hash, acessível pelas worktrees. O commit `703fa07b3` é ancestral da base. Dossiê entregue na conversa, em leitura estática. As referências sem prefixo de worktree apontam para a cópia. `app/folha/export.py:1209`, `app/folha/views.py:600`, `app/escala/services/leitor_celula.py:38`, `app/docs/RELATO.md:875`.

## 1. Mapa

**T4.2 é `escala.services.leitor_celula._fora(colab)`.** A função devolve `julgar(data, ata) -> ClasseVinculo`. Criar o juiz custa O(1), com zero SQL se os campos do colaborador já estão carregados. Cada dia custa O(1) em Python. Na primeira consulta a um dia posterior à demissão de um **desligado efetivo**, há um `EXISTS` de batida apurável desde D+1. A resposta posterior é memorizada na função devolvida, então há **no máximo um `EXISTS` por colaborador por instância do juiz**, inclusive quando vários dias posteriores são lidos. A consulta ao estado de um objeto em `esta_desligado` é em memória. Latência em produção [nao verificado]. `app/escala/services/leitor_celula.py:34–67`, `app/colaboradores/services/desligamento.py:26–40`, `app/ponto/turnos.py:3021–3029`.

| Sítio no HEAD | O que faz hoje e de onde vem a data | Resposta que deve ler |
|---|---|---|
| **Retenção, recorte** `app/folha/export.py:1382–1398` | Recorta `[ini, fim]` pelos dois campos do `Colaborador`, inclusive. Se a janela colapsa, devolve `([], [])` antes de carregar as células e os vínculos de escala. | T4.2 pode dizer `DENTRO` depois de D para um ativo e antes da admissão se a ata do dia traz fato. A vigência da escala para dia sem célula já vem de `vinculo_cobre_a_data`. `app/escala/services/leitor_celula.py:45–65`, `app/folha/export.py:1393–1398`. |
| **Retenção, borda** `app/folha/export.py:1415–1432` | Compara o dia com `colab.data_demissao`. Em D dispensa `sem_celula`, tanto quando a célula falta quanto quando existe sem veredito e com `trabalha` definido. O ramo de veredito acusatório lê o gravado e aplica suas isenções. | D sem fato é `FORA_NA_BORDA` e dispensa falta de batida. D com fato é `DENTRO` e segue o fluxo de auditoria do dia. O veredito gravado continua sendo a fonte da acusação. `app/escala/services/leitor_celula.py:21–27,60–65`, `app/folha/export.py:1364–1371,1420–1430`. |
| **Prontidão** `app/folha/export.py:1147,1167–1235` | No cálculo ao vivo, `colab.data_demissao` encurta **a variável local** `fim`. O efeito é o retorno antecipado `cego=True, motivo='rescisao'` se D antecede a janela. Se a janela sobrevive, `grade_do_fechamento` busca **a janela inteira** e já lê T4.2. No ramo de snapshot com previsto zero, há outra comparação crua no mesmo leitor, em `:1190`, para escolher `rescisao` ou `sem_escala`. | Para ativo com D anterior à janela, T4.2 devolve `DENTRO` nos dias posteriores, respeitada a borda de admissão. Ao vivo, a grade pode produzir previsto e percentual. Com snapshot zerado e sem base para `rescisao`, o resultado continua cego, com `sem_escala`. `app/folha/export.py:329–338,1172–1193,1203–1235`, `app/escala/services/leitor_celula.py:45–65,512–525`. |
| **Raio-X** `app/folha/views.py:574–608` | Entre itens `fora/furo_espelho`, recarrega `Colaborador`, encurta a consulta a `furos_por_dia` em `c.data_demissao` e pula a linha se D antecede a janela. `furos_por_dia` já chega a T4.2 pela grade, restrito aos dias que recebeu. | Entregar a janela ao leitor existente permite que ele veja D+1 `DENTRO` para ativo. As classes fora da grade e os dias sem marco faltante seguem sem pintura. O acesso à matriz depende da classificação anterior do TXT. `app/relatorios/furos.py:192–215`, `app/escala/services/leitor_celula.py:502,514–525`, `app/folha/views.py:577–604`. |

## 2. Censo em `app/`

Cruzei `data_demissao`, `data_admissao`, `_dia_dem` e `desligad*` em código e templates. O censo registra a pergunta feita em cada sítio, inclusive os portões de janela encontrados na busca. O aval da fatia enumera retenção, prontidão e Raio-X. `app/docs/BACKLOG.md:1532`, `app/docs/RELATO.md:56`.

### Dinheiro — exportação, fechamento e holerite

| Sítio | Pergunta ou efeito | Pergunta ao T4.2? |
|---|---|---|
| `app/folha/export.py:1382–1385` | Quais dias entram na retenção e no informativo de rescisão. | **Não.** Datas cadastrais diretas. |
| `app/folha/export.py:1420–1430` | D está dispensado da pendência `sem_celula`? | **Não.** Igualdade direta com a data de demissão. |
| `app/folha/export.py:54–60,972–977` | H12, roteamento da verba para o módulo de rescisão ou TXT mensal. `D <= fim` dá `rescisao_modulo_proprio`, inclusive para ativo com essa data preenchida. | **Não.** Autoridade própria de destino da verba. O mesmo portão alimenta a tela do fechamento e a posição de rescisão. `app/ponto/services/fechamento_lista.py:107–115`, `app/folha/services/rescisao.py:129–134`. |
| `app/ponto/services/fechamento.py:551–566` | Quem entra no universo mensal do fechamento. Inclui todo não desligado e o desligado com D a partir do início da janela da empresa. Desligado com D nula fica fora. | **Não.** Consulta `esta_desligado` e aplica o corte mensal. Escritor e telas leem esse mesmo universo. `app/ponto/services/fechamento.py:505–513,723`, `app/ponto/views.py:1100,1137`. |
| `app/holerite/matriz.py:80–101` | Quem tinha vínculo no mês civil para a matriz de holerite. Exclui `admissão > fim`, `demissão < início` e desligado com ambas as datas nulas. | **Não.** Consulta `esta_desligado` para a exclusão sem datas e cruza as datas cadastrais com o mês civil. Também alimenta o detalhe da competência. `app/holerite/matriz.py:52–56,89–100,146`, `app/holerite/views.py:259`. |
| `app/folha/export.py:329–338` | Grade da competência para o fechamento. | **Sim**, por `grade_da_celula`. `app/escala/services/leitor_celula.py:502,514–525`. |

O TXT consulta o retentor em `app/folha/export.py:1084–1089,1435–1441`, e o recálculo materializa `motivos_espelho` pelo mesmo caminho em `app/ponto/services/fechamento.py:1311–1314`. A prévia, os dias que seguram e o informativo do Retrato também leem a origem, herdando hoje o recorte cru. `app/folha/previa.py:171`, `app/folha/fora_da_folha.py:124–136`, `app/folha/retrato_folha.py:1291–1305`.

### Tela e operação

| Sítio | Pergunta ou efeito | Pergunta ao T4.2? |
|---|---|---|
| `app/folha/export.py:1185–1193,1203–1217` | Prontidão da lista de fechamento. A data decide `rescisao` no snapshot zerado e no retorno antecipado do cálculo ao vivo. | **Não** nesses dois portões. **Sim** para os dias da grade que o cálculo ao vivo chega a consultar. `app/ponto/services/fechamento_lista.py:89–90,115–121`, `app/folha/export.py:329–338`. |
| `app/folha/views.py:597–608` | Quais dias o Raio-X entrega à consulta de furos. | **Não** no recorte. **Sim** a jusante para os dias entregues. `app/relatorios/furos.py:192–215`. |
| `app/folha/views.py:646` | A presença de D imprime o rótulo `†deslig.` na linha. | **Não.** É outro uso da data nesse leitor, para rótulo de estado. A autoridade de estado é `esta_desligado`. `app/colaboradores/services/desligamento.py:26–40`. |
| `app/ponto/utils.py:141–150,169–181` | Disponibilidade de ativo para cobrir posto. D até o dia final exclui o candidato, inclusive quando a janela é de agendamento. Alimenta tela e serviço de cobertura. | **Não.** É um portão de disponibilidade de outra operação. `app/ponto/views.py:3253,3271`, `app/ponto/services/cobertura.py:49,86`. |
| `app/relatorios/furos.py:192–215` | Dias de trabalho ou ausência parcial com marco apagado na ata. | **Sim**, por `grade_da_celula`. `app/escala/services/leitor_celula.py:502,514–525`. |

A busca também encontrou seleção de registros e períodos da **rescisão** (`app/folha/services/rescisao.py:12–16,47–51`, `app/folha/views_rescisao.py:53–57,90–101`), classificação de **recém-admitidos** (`app/api/views_mensageria.py:1247–1253`, `app/relatorios/views.py:1763`), **efetivação** de desligamento agendado e **reparo** de vínculo legado (`app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:39–58`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:36–57`). São usos cadastrais ou operacionais com perguntas próprias. Na outra ponta, o cartório pergunta diretamente ao T4.2 pela inexigibilidade, e o supra-juiz pergunta pela classe pós-demissão no ramo de célula de trabalho sem vínculo de escala. `app/ponto/services/cartorio.py:1211–1217,1524–1530,1623–1630`, `app/ponto/supra_juiz.py:170–180,205–218`.

## 3. Leis herdadas

- **L-099.** O desacordo entre leitores sobre o mesmo cadastro e dia é de ESTRUTURA. Batida apurável depois do desligamento efetivo é caso de CADASTRO para o DP, pelo corte O66. `app/docs/LEIS.md:122`, `app/docs/RELATO.md:123,297`.
- **L-020 e L-061, célula soberana.** Dia, marcos e veredito vêm de `CelulaDia` e da ata lavrada. O leitor usa esse fato na borda, e a retenção lê a acusação gravada. `app/docs/LEIS.md:71,199`, `app/escala/services/leitor_celula.py:34–35,60–65`, `app/folha/export.py:1298–1306,1424–1428`.
- **Juiz único e LEI-AKITA 2 / L-002.** A testemunha lê a mesma autoridade. T4.2 responde pela classe do dia em relação à vida laboral. `vinculo_do_dia` responde **qual** vínculo de escala vale naquele dia, pela geradora e sua vigência. `CLAUDE.md:14–21,35–36`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:240–259,281–294`.
- **GRADE-E-O66-LEI-0512-2045 item 2 e DESLIGADO-NAO-TRAVA.** Depois de D efetivada, sem batida apurável há dispensa; com batida apurável há caso de cadastro para o DP. Desligado segue sem reter a folha em qualquer dia da competência. Pendência anterior à saída segue no informativo. `app/docs/RELATO.md:123,297`, `app/docs/CORTES.md:525`, `app/folha/export.py:1318–1349`.
- **L-117 e aval da fatia.** A troca de autoridade nos leitores já foi decidida. O aval pede DINHEIRO 1 e lista antes da construção, na vez da obra. `app/docs/LEIS.md:138`, `app/docs/RELATO.md:56`, `app/docs/BACKLOG.md:1532`.

## 4. Contrato de entrada do T4.2

| Campo | Contrato |
|---|---|
| **Fonte e unidade** | Um `Colaborador` com `data_admissao` e `data_demissao` (`DateField` anuláveis) e `situacao` carregados. Cada chamada recebe **um dia** como `date` e a `ata` daquele dia, ou `None` sem ata. Na borda, fato é `minutos_realizados` ou `n_celulas - n_missing > 0`, inclusive lâmpada dispensada já lavrada. `app/colaboradores/models.py:324–325`, `app/escala/services/leitor_celula.py:34–65`. |
| **Universo do dia** | Para não desligado, D+1 em diante é `DENTRO`, salvo a regra de pré-admissão. Antes da admissão e em D, sem fato dá `FORA_NA_BORDA`; com fato dá `DENTRO`. O próprio dia da admissão não é pré-admissão. Uma data cadastral ausente desativa a respectiva borda. `app/escala/services/leitor_celula.py:38–65`. |
| **Universo do pós-demissão** | Para desligado efetivo, D+1 em diante recebe `POS_DEMISSAO_CURA` sem batida apurável, ou `POS_DEMISSAO_DP` se existir qualquer batida apurável desde a meia-noite local de D+1, **sem teto de competência**. Batida retratada fica fora; pendente de DP conta. As duas classes são fora do vínculo. Só `FORA_NA_BORDA` e `POS_DEMISSAO_CURA` dispensam falta de batida. `app/escala/services/leitor_celula.py:15–31,45–59`, `app/ponto/turnos.py:2997–3014,3021–3029`. |
| **Janela e escala** | O chamador fornece a janela inclusiva e reutiliza uma instância por colaborador. A classe usa cadastro e ata, sem receber a lista de `EscalaColaborador`. Assim, `DENTRO` num intervalo entre dois vínculos não cria escala nem célula. Grade, vigência e elegibilidade mensal têm seus contratos próprios. `app/escala/services/leitor_celula.py:38–67,487–525`, `app/escala/alimentacao.py:213–224,240–259`, `app/folha/export.py:1391–1398,1415–1423`. |

## 5. Matriz de transições e REDs

Dias sintéticos na competência `21/10/2026–20/11/2026`, com `hoje=07/12/2026`. **Hoje → pela lei** é leitura estática. Para provar o recorte do Raio-X em isolamento, fornecer à view um item `fora/furo_espelho`. Na rota real, H12 intercepta todo D preenchido até o fim da janela e devolve `rescisao_modulo_proprio` antes de `furo_espelho`. Um teste integrado deve observar esse portão também. `app/ponto/janelas.py:66–69,87–92`, `app/folha/export.py:54–60,972–977,1084–1089`, `app/folha/views.py:577–604`.

| Caso sintético | Retenção e borda hoje → pela lei | Prontidão hoje → pela lei | Raio-X hoje → pela lei |
|---|---|---|---|
| **1. Ativo com D passada.** Admissão `01/09`, D `15/10`, escala vigente e ata acusatória em `28/10`, com 480 min previstos, 240 realizados e marco faltante. Único dia computável da fixture. | `([], [])` pela janela colapsada → `28/10` é `DENTRO`; retorna a acusação lavrada se ela passa pelas isenções do retentor. `app/folha/export.py:1364–1371,1382–1389,1424–1428`, `app/escala/services/leitor_celula.py:45–65`. | Ao vivo, `cego/rescisao` → `previsto=8 h`, `pct=50`. Com snapshot zerado, `cego/rescisao` → `cego/sem_escala`. `app/folha/export.py:1172–1193,1203–1235`. | Com item de furo fornecido, pula a linha → mostra `28/10` pela ata. Na rota real, o item hoje chega como rescisão. `app/folha/views.py:577–608`, `app/relatorios/furos.py:192–215`, `app/folha/export.py:972–977`. |
| **2. Demitido efetivo no meio.** Admissão `01/09`, D `10/11`, pendência lavrada em `08/11`. Rodar sem batida posterior e depois com uma apurável em `24/11`, fora da competência. | Trava vazia; `08/11` no informativo → mesmo destino. Em `11/11`, o corte cru hoje cala as duas variantes; a autoridade distingue `POS_DEMISSAO_CURA` de `POS_DEMISSAO_DP`. A segunda é caso do DP, sem virar trava da folha. `app/folha/export.py:1318–1349,1382–1389`, `app/escala/services/leitor_celula.py:21–31,45–59`, `app/docs/RELATO.md:297`. | Ambas as classes pós-D já ficam fora do denominador ao vivo, pois D cai dentro da janela e a grade inteira é consultada → mesmo resultado. `app/folha/export.py:1203–1228`, `app/escala/services/leitor_celula.py:514–525`. | Rescisão na rota; nenhuma pintura pós-D mesmo com item de furo fornecido → mesmo resultado, com a exclusão posterior vinda da grade. `app/folha/views.py:577–604`, `app/folha/export.py:972–977`, `app/relatorios/furos.py:200–209`. |
| **3. Readmitido com dois vínculos.** Admissão `01/09`, antigo até `31/10`, novo a partir de `06/11`, ativo. Sem célula em `03/11`; ata com furo em `09/11`. Rodar com D limpa pela reativação e repetir com D residual `31/10`. | D limpa: `09/11` acusa e `03/11` fica vazio → idem. D residual: recorte perde `09/11` → T4.2 dá `DENTRO` e o furo volta ao leitor. Sem célula e sem escala, `03/11` continua fora da lista de retenção. `app/colaboradores/services/desligamento.py:273–285`, `app/folha/export.py:1382–1398,1415–1428`, `app/escala/services/leitor_celula.py:45–65`. | Ao vivo, o `fim` local em `31/10` não colapsa a janela. Já lê a ata do vínculo novo e `03/11` fica sem célula → idem nas duas variantes. `app/folha/export.py:1203–1223`, `app/escala/services/leitor_celula.py:514–525`. | D limpa: `09/11` aparece se o item é de furo → idem. D residual: na prova isolada, some pelo recorte → aparece pela ata. Na rota real, a variante residual aciona H12. `app/folha/views.py:577–608`, `app/relatorios/furos.py:192–215`, `app/folha/export.py:972–977`. |
| **4. Admissão no meio.** Ativo, admissão `06/11`, sem D. Em `05/11`, testar primeiro sem fato e depois com ata de trabalho com um marco casado, outro faltante e veredito acusatório. | `05/11` cai fora nas duas variantes → sem fato fica `FORA_NA_BORDA`; com fato fica `DENTRO` e a acusação lavrada pode reter. `06/11` é dia dentro, inclusive se faltar uma célula de escala vigente. `app/folha/export.py:1382–1383,1415–1430`, `app/escala/services/leitor_celula.py:60–65`. | A grade já exclui `05/11` sem fato e leva o dia ao denominador na variante com ata de trabalho → idem. `app/folha/export.py:1217–1223`, `app/escala/services/leitor_celula.py:514–525`. | Se o item chega como furo, a grade já esconde `05/11` sem fato e mostra o marco faltante com fato → idem. Se esse for o único dia acusatório, o retentor atual pode impedir que o item chegue à matriz. `app/folha/views.py:577–604`, `app/relatorios/furos.py:200–215`, `app/folha/export.py:1084–1089,1382–1383`. |
| **5. Demissão no último dia.** Desligado, D `20/11`. Variar em D entre célula sem fato, célula com fato mas sem veredito e célula com fato e acusação lavrada. | A trava é vazia em todas as variantes. No informativo, `_dia_dem` hoje oculta `sem_celula` mesmo com fato → sem fato mantém a dispensa; com fato e `trabalha` definido o dia pendente aparece no informativo. A acusação lavrada com fato continua passando pelas isenções existentes. `app/folha/export.py:1326–1349,1364–1371,1420–1430`, `app/escala/services/leitor_celula.py:60–65`. | Sem corte por `< fim`. Ao vivo, D sem fato fica fora; D com fato e ata de trabalho ou ausência entra no denominador → idem. `app/folha/export.py:1203–1223`, `app/escala/services/leitor_celula.py:60–65,514–525`. | H12 dá rescisão inclusive no último dia → idem. Com item de furo fornecido, D com fato e marco faltante já é visível e D sem fato fica fora. `app/folha/export.py:54–60,972–977`, `app/folha/views.py:593–608`, `app/relatorios/furos.py:200–215`. |

Os casos 1, 3 com D residual, 4 com fato pré-admissão e 5 com fato sem veredito distinguem o recorte cru da resposta do juiz. O caso 2 e as variantes coincidentes são controles de preservação. A força dos REDs executados [nao verificado]. `CLAUDE.md:22–23`, `app/folha/export.py:1382–1432`, `app/escala/services/leitor_celula.py:45–65`.

## 6. Padrão

**`padrao=Single Writer Principle`**, alias **juiz único**. A pergunta sobre a classe do dia tem uma fonte em `_fora`. O retentor continua lendo a ata e o veredito da célula soberana, o **Single Source of Truth** do fato lavrado. Juízes novos previstos pelo dossiê: zero. `app/docs/GLOSSARIO.md:11–12`, `app/docs/LEIS.md:144`, `app/escala/services/leitor_celula.py:38–67`, `app/folha/export.py:1298–1306,1424–1428`.

## 7. Arquivos da fatia e obras em voo

Arquivos de negócio delimitados pelo aval: `app/folha/export.py` e `app/folha/views.py`. Conferi `git -C <wt> diff main...HEAD -- app/folha/` nas três worktrees. Os números de hunk abaixo pertencem à base de cada diff. `app/docs/BACKLOG.md:1532`, `app/folha/export.py:1209,1382,1420`, `app/folha/views.py:600`.

| Worktree | Colisão de hunk |
|---|---|
| `wt-codex-atela-pergunta-propria-sem-par-193658` | **Não.** O diff toca `_furo_so_da_pausa` (`@@ -1271,0 +1272,2`) e `previa_proposta` (base `:724`, `:757–769`). Há encontro funcional pela isenção de pausa que a retenção já chama. `app/folha/export.py:1238,1280–1295,1364–1371`, `app/folha/views.py:689`. |
| `wt-codex-razao-da-sobra-220856` | **Não.** Os hunks ficam em `classificar_export` (base `:869–941`) e `gerar_dominio_txt` (base `:176–255`). O caminho funcional do TXT continua chegando à retenção mais adiante. `app/folha/export.py:869,1084–1089`, `app/folha/views.py:105`. |
| `wt-codex-raiox-dias-deriva-033939` | **Sim, em `views.py`.** O hunk `@@ -631,16 +632,14` remove precisamente o recorte por `data_demissao` que está em `app/folha/views.py:597–604` na cópia. O HEAD da wt passa a ler `dias_que_seguram` para escolher os dias e usa `furos_por_dia` para detalhe. Nenhum hunk em `export.py` nessa wt. A lista da nova view continua dependendo do retentor. `wt-codex-raiox-dias-deriva-033939/app/folha/views.py:614–616,632–644`, `wt-codex-raiox-dias-deriva-033939/app/folha/fora_da_folha.py:155–174`. |

## 8. Perguntas de lei

**0 — abre quanto à lei.** Juiz único, L-002 e o aval da fatia já decidem a migração. A readmissão com dois vínculos usa o contrato existente de vigência para a escala e o T4.2 para a classe do dia. H12, universo do fechamento e universo do holerite ficam registrados no censo com seus contratos e fora dos sítios enumerados 

[truncado em 20000 de 20712 caracteres]

## 07/12 10:04 · sessao 016279089b36 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: alinhar o teste do desfazer à porta real e repetir o recorte pela pista | onde: app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:233

1. **BASE — `test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`.** O teste é idêntico no main `c42327017`, na base `c7f51db7a` e na cura `5a892ea3d`. Reexecutei a asserção em memória com o `RELATO.md` de cada commit. No main falta `limite_decisao_rotulo`. Na base e na cura falta `url_autorizar_marcados`, como no anexo. É o mesmo teste e o mesmo assert, com o nome ausente variando conforme o RELATO, conforme o aval registrado. Rodada Django no SHA exato do main [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–257` · `app/docs/RELATO.md:789,834` (main) · `app/docs/PROMPTS.md:3616` (main).

   **Causa.** O selo lê só `RELATO.md`, e a rotação levou o registro durável a `RELATO-ARQUIVO.md`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` · `app/docs/RELATO-ARQUIVO.md:36` · `app/docs/BACKLOG.md:1913` (main).

   **Próxima volta.** Registrar a evidência de base e encaminhar o selo à dona `SELO-LE-O-RELATO-ROTACIONADO`, cujo escopo já prevê ler o RELATO e o arquivo, com a asserção preservada. `app/docs/BACKLOG.md:1913` (main) · `app/docs/PROMPTS.md:3613,3616` (main).

2. **CURA — `test_anotacao_que_desfaz_retratacao_publica_o_mensal`.** O caso entrou na c2 (`a347ac1f6`). No main e na base, o arquivo passa do caso de troca de tipo direto para `lavra`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:212–223` (main/base) · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:224–235` (c2/cura).

   **Causa.** O teste limpa `retratada_em` chamando `anotar` sem `relavrar_no_ato`, então o ramo que dispara a relavra do desfazer fica inativo e o gravado permanece em `0`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:224–235` · `app/ponto/registro_batida.py:305–307,361–378`.

   **Próxima volta.** Exercitar `retratar_humano.desfazer`, a porta usada pela view, e cobrar a publicação `0 → 1` antes de drenar callbacks. Usar o caso c3 para conferir a jornada da véspera e a preservação da competência entregue. Rodar os casos focados e repetir o `--only` pela pista. `app/ponto/views.py:3475–3481` · `app/ponto/services/retratar_humano.py:204–205` · `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:50–71` · `app/docs/PROMPTS.md:3622` (main).

**Motor e INTERVALO.** RED desta obra falhando no `MotorComercial` [nao verificado]. O aval da FOLHA cobre a defasagem do gravado por evento. O `!` de motor da L-031/V2 é exclusivo de `INTERVALO-PRE-ASSINALADO-CONTRATO`. Se aparecer um RED que exija tocar o motor fora do aval, registrar no topo do RELATO uma linha `lei:` como pergunta com os valores observado e esperado, conforme L-117. `app/docs/BACKLOG.md:2577,2851` (main) · `CLAUDE.md:119` · `app/docs/LEIS.md:79,138`.

## 07/12 10:04 · sessao 787e10749592 · - · - · origem=Ronald (tmux)

**RED L-031, 16 subcasos — CURA.** O método foi acrescentado em `app/ponto/tests/test_he_intra_dobrada.py:78`. No main `c42327017`, `_roda` passa direto ao RED anterior em `app/ponto/tests/test_he_intra_dobrada.py:66–77`. Os oito casos de cada motor chegam à última asserção, depois das verificações de previsto, desconto, indenização, trabalhado e HE. `app/ponto/tests/test_he_intra_dobrada.py:89–115`.

**Causa.** A comparação de dois `ResultadoMes` compara também `dia_da_jornada`, indexado pelo `id()` de cada período recém-criado. As duas execuções têm chaves diferentes para a mesma data. O mapa já existia no main, em `app/ponto/motor_calculo_v2.py:313,2744,3011`, e o RED novo expõe essa diferença na cura em `app/ponto/motor_calculo_v2.py:313,2795–2797,3064`.

**Próxima volta.** Preservar as verificações de negócio e a repetição. Comparar a associação ao dia por período correspondente, consultando o seu `id()` em cada resultado. A idempotência segue exigida pela L-110. `app/ponto/tests/test_he_intra_dobrada.py:104–115`, `app/docs/LEIS.md:136`.

**MotorComercial.** Está no escopo do V2, que autoriza o motor em função da escala e do intervalo cadastrado, e já chama a mesma apuração de pré-assinalação na cura. Os oito subcasos chegaram à mesma comparação de identidades. A correção é no selo e segue a L-117. `app/docs/BACKLOG.md:2851` no main, `app/ponto/motor_calculo_v2.py:3584–3598`, `app/docs/LEIS.md:138`.

**Apoio ao D1.** A cura toma duas extremidades do par como ausência de batida de intervalo, mas o caso existente identifica a primeira batida exatamente em `hii` e cobra pela O271/L-093. O gate deve respeitar a classificação já vigente e preservar os controles E2/E5. Apenas receber o rótulo `hii` por alinhamento de custo não prova uma batida de intervalo cumprida. `app/ponto/motor_calculo_v2.py:2087–2095,2415–2425`, `app/escala/utils.py:477–490,647–655`, `app/ponto/tests/test_o280_bateria_da_lei.py:5840–5851,5896–5904,5926–5930`.

**Apoio à Fatia 2.** O BACKLOG registra o mesmo selo vermelho no main, a rotação do registro e a obra específica que deve corrigir seu leitor. A execução exatamente em `c42327017` permanece [nao verificado]. `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:674`.

_11168 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
