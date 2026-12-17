# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 04:42** · publicado em **17/12/2026 04:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 04:42 · sessao 4cfdcf0e7688 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir O122-ETAPA-2 e ESMERIL-EXIGE-MEMOS-NO-TRY nas respectivas raias, e rodar a sonda na sombra | onde: app/docs/BACKLOG.md:1913, app/ponto/services/esmeril_espelho.py:174

Conferi as 99 linhas do anexo. A numeração diverge em parte da cópia, então a primeira coluna usa o número do anexo e as provas usam as linhas da cópia. Por exemplo, `SAIDA-NOTURNA-NO-DIA-CERTO` veio como 2603 e está na linha 2602. O hash informado, as rodadas de teste e o estado atual em produção ficam [nao verificado]. [app/docs/BACKLOG.md:2292] [app/docs/BACKLOG.md:2602] [nao verificado]

Na tabela, **cabe?** responde pelo código ou pelo saldo técnico. **Fechar** segue a decisão registrada da fila, inclusive quando o código ainda admite o sintoma. **Espera** indica uma dependência documentada. [app/docs/BACKLOG.md:1803] [app/docs/BACKLOG.md:2128]

### Funil

| Linha do anexo | Cabe? | Prova e decisão encontrada | Destino |
|---|---|---|---|
| 1723 C5-LISTA-DE-FROTA | parte | A lavra hoje recebe a falta do rateio de ausências aprovado. O rateio ainda usa os minutos cadastrados sem comparar com o previsto do dia. Os 27 casos históricos foram absorvidos pelo BUG-FERIADO. [app/folha/export.py:114] [app/folha/export.py:125] [app/ponto/services/dia_pago.py:305] [app/docs/BACKLOG.md:1723] | fechar |
| 1724 HAIKU-CELULA-E-FOLGA | parte | Já existe contador de folga com marcos. O contador irmão e o caso histórico de ponta a ponta ficam [nao verificado]. A conciliação baixou a linha. [app/escala/management/commands/celulas_contra_o_template.py:43] [app/docs/BACKLOG.md:1724] | fechar |
| 1728 LISTA-POR-COMPETENCIA | parte | A lavra chama `assinaturas_do_colab` uma vez por pessoa na janela escolhida. A lista consome essa lavra. A linha foi absorvida pela ESCALA-CERTA-DETERMINISTICA. [app/ponto/services/esmeril_espelho.py:233] [app/escala/services/cadastro_realidade.py:1060] [app/docs/BACKLOG.md:1728] | fechar |
| 1730 O137-ESTA-EXPORTADA-K6 | não | O wrapper memoriza a resposta de `competencia_entregue`. O predicado de entrega fica no K6. [app/chamados/services/passivo_validado.py:132] [app/chamados/services/passivo_validado.py:144] [app/folha/export.py:668] [app/docs/CORTES.md:86] | fechar |
| 1731 PORTAO-FATURAMENTO-A1 | parte | `furo_sem_canal.medir` calcula os dias sem rota no universo que seleciona. A cobertura do A1 inteiro fica [nao verificado]. A linha foi baixada. [app/chamados/services/furo_sem_canal.py:44] [app/chamados/services/furo_sem_canal.py:105] [app/docs/LEIS.md:143] [app/docs/BACKLOG.md:1731] | fechar |
| 1739 VIGIA-FIO-BEST-EFFORT | parte | O emissor de `tipo_marco_divergente` existe. O caminho atual de `censo()` até ele fica [nao verificado]. A conciliação baixou a linha. [app/chamados/services/materializacao.py:607] [app/chamados/services/vigia_fio.py:296] [app/docs/BACKLOG.md:1739] | fechar |
| 1743 O264 | parte | O motor ainda resolve a dobra pelo ciclo e a lista de feriado simples contém `12x36`. O corte posterior levou a decisão sobre SDF/intermitente à O277, vinculada ao cadastro da O275. Os dois zeros antigos ficam registrados como históricos. [app/ponto/motor_calculo_v2.py:3868] [app/ponto/motor_calculo_v2.py:3925] [app/ponto/motor_calculo_v2.py:3996] [app/docs/BACKLOG.md:239] [app/docs/BACKLOG.md:1756] | espera O277/O275 e PAR no motor |
| 1744 O265 | sim | O retrato lê a foto gravada. A lavra está encadeada a `vigiar_txt_dominio`, e o corte da O265 pede o encerramento do dia como gatilho. A PAR também reservou a fatia de retrato e PDF. [app/folha/views_retrato.py:252] [app/config/crons.py:1769] [app/docs/BACKLOG.md:1744] [app/docs/BACKLOG.md:3330] | espera PAR e FOLHA-ONLINE-DEFASAGEM |
| 1745 O266 | parte | `vinculo_do_dia` existe e a E5 baixou o último tomador do carimbo. A geradora usa `vinculo_cobre_a_data`; a troca para `vinculo_que_cobre` e o DIFF 09+10 ainda são o recorte do corte. [app/escala/alimentacao.py:240] [app/ponto/management/commands/gerar_celulas.py:284] [app/escala/folgas.py:491] [app/docs/CORTES.md:443] [app/docs/BACKLOG.md:1745] | espera DIFF 09+10 do corte |
| 1746 O267 | não | A lavra conta os dias da retenção e o PDF usa `dias` com o rótulo pedido. [app/folha/retrato_folha.py:1213] [app/folha/retrato_folha.py:1238] [app/folha/views_retrato.py:438] [app/folha/views_retrato.py:456] | fechar |
| 1747 O268 | parte | O alerta de turno já consulta a janela e passa o instante. A família de ausência ainda tem comparação de prazo por data. A migração dos quatro crons fica [nao verificado]. O aval fixa a ordem depois do export da 10. [app/ponto/management/commands/processar_alertas_avancados.py:70] [app/ponto/services/ausencia.py:1307] [app/docs/BACKLOG.md:1747] | espera confirmação do pré-requisito do aval da O268 |
| 1753 O274 | parte | O partial ainda aponta para `#fio-conteudo`; o drawer genérico fornece `#drawer-geral-corpo`. O clique pelo caminho atual do Retrato fica [nao verificado]. A conciliação baixou a linha. [app/templates/chamados/partials/modal_fio.html:50] [app/templates/core/_drawer_generico.html:9] [app/docs/BACKLOG.md:1753] | fechar |
| 1767 O287 | parte | É o esmeril da troca V3, com publicação e zero item aberto antes do `!`. O cumprimento dessas condições fica [nao verificado]. [app/ponto/management/commands/diff_calculador.py:28] [app/docs/BACKLOG.md:1767] [app/docs/BACKLOG.md:1118] | espera V3 e `!` |
| 1777 O297 | não | A retenção injeta aviso no topo do ESTADO. O BACKLOG registra o pouso. [bin/relato.sh:70] [bin/relato.sh:82] [app/docs/BACKLOG.md:1777] | fechar | [nao verificado]
| 1795 O315 | parte | O compositor distingue `sem_turno_pareado` e `em_aberto`. O caso completo P/N/C e o I9 ficam [nao verificado]. O corte pertence ao esmeril V3. [app/ponto/services/dia_decidido.py:217] [app/ponto/services/dia_decidido.py:231] [app/docs/BACKLOG.md:1795] | espera esmeril V3 |
| 1803 EXPIRA-EM-ANDA-COM-HOJE | sim | `max(hoje, data_evento)` ainda faz um evento vencido devolver o dia da consulta. A lavra grava a data e `relogio_virou` lê o campo. A linha foi baixada. [app/chamados/veredito_lavrado.py:107] [app/chamados/veredito_lavrado.py:139] [app/chamados/veredito_lavrado.py:286] [app/docs/BACKLOG.md:1803] | fechar |
| 1805 FIO-MORTO-NASCE-NO-DIA-21 | parte | `censo_alcance` é a função para medir a distribuição por dia. O anexo traz três casos históricos no primeiro dia e a fila manda registrar sem construir. Concentração atual [nao verificado]. [app/chamados/services/vigia_fio.py:524] [app/docs/BACKLOG.md:1805] | fechar |
| 1828 REGUA-DO-PERIODO-COMPLEMENTO | parte | O fechamento já apura e carimba por fatia. A convergência dos nove leitores e o censo 09+10 ficam [nao verificado]. A linha entrou na REGUA-DO-PERIODO. [app/ponto/services/fechamento.py:279] [app/ponto/services/fechamento.py:342] [app/docs/BACKLOG.md:1828] | fechar |
| 1842 EXCEDENTE-IGNORA-O-SINDICATO | sim | A régua atribui `legais` por decisão registrada e o motor lê a opção. Alterar cadastro hoje não altera esse valor. A conciliação baixou a linha. [app/core/regua_cct.py:378] [app/ponto/motor_calculo_v2.py:3417] [app/docs/BACKLOG.md:1842] | fechar |
| 1843 TOLERANCIA-SEM-LEITOR | parte | O catálogo ainda documenta a lacuna nas tolerâncias de marcação e do dia. O aval decide a régua e manda conferir na main pós-comboio. [app/core/regua_cct.py:74] [app/docs/LEIS.md:617] [app/docs/BACKLOG.md:1843] [app/docs/BACKLOG.md:2160] | espera PAR + INTERVALO |
| 1844 INTERVALO-MINIMO-SEM-LEITOR | parte | O campo tem escritor e validação de cadastro. O catálogo ainda declara que a regra do motor é fixa. A linha foi baixada. [app/core/models.py:63] [app/core/views_config.py:285] [app/core/regua_cct.py:76] [app/docs/LEIS.md:661] [app/docs/BACKLOG.md:1844] | fechar |
| 1845 TETO-SEMANAL-12X36 | parte | A opção semanal explícita localizada é `semanal_44`. Um campo e leitor específicos para o teto histórico dos bombeiros ficam [nao verificado]. A linha foi baixada. [app/ponto/motor_calculo_v2.py:845] [app/ponto/motor_calculo_v2.py:3405] [app/docs/BACKLOG.md:1845] | fechar |
| 1847 FURO-APURADO-FALSE-EM-VEZ-DE-NONE | sim | O filtro exclui o dia ainda em voo e o escritor grava `False` para toda data fora do conjunto fornecido. O vigia do export usa `NULL` com outro significado hoje. `dia_pago.py` também aparece no recorte da PAR. [app/ponto/services/fechamento.py:481] [app/ponto/services/fechamento.py:1451] [app/ponto/services/dia_pago.py:378] [app/folha/porta_export.py:486] [app/docs/BACKLOG.md:2160] | espera PAR |
| 1850 LAPIDE-DO-O197 | parte | O juiz existe. O corte de 10/10 teve revogação e nova redação em 12/10. A atualização da prosa foi registrada para viajar com o marco do O197, conforme L-106. [app/core/juizes.py:232] [app/docs/CORTES.md:59] [app/docs/CORTES.md:62] [app/docs/LEIS.md:134] [app/docs/BACKLOG.md:1850] | espera marco do O197 |
| 1851 O323 | não | A tela envia o booleano, o formulário grava e a edição chama a trilha antes/depois. [app/templates/core/config/sindicato_form.html:98] [app/core/views_config.py:300] [app/core/views_config.py:324] | fechar |
| 1853 O324 | sim | `erro_parse` continua entrando como falha no placar geral e no noturno. A conciliação baixou a linha. [eval/juiz.py:276] [eval/juiz.py:331] [eval/noturno.py:53] [app/docs/BACKLOG.md:1853] | fechar |
| 1855 O326 | sim | O modelo da pergunta expõe os carimbos posteriores de resposta e validação. `entrada_em` pertence ao modelo de decisão. A linha foi baixada. [app/chamados/models.py:2923] [app/chamados/models.py:2969] [app/chamados/models.py:4753] [app/docs/BACKLOG.md:1855] | fechar |
| 1880 PAR-RELAMPAGO-PELO-TURNO | não | O comando usa a janela preparada e consulta `par_completo` nos dois ramos. [app/ponto/management/commands/detectar_par_relampago.py:178] [app/ponto/management/commands/detectar_par_relampago.py:240] [app/docs/BACKLOG.md:1880] | fechar |
| 1889 ADMIN-RESOLVE-FLAP | parte | A ordem da trilha foi corrigida na origem e o vigia lê a última transição. A possível reentrada via `analisar()` ganhou linha própria. A reincidência atual fica [nao verificado]. [app/chamados/models.py:214] [app/chamados/models.py:867] [app/chamados/services/vigia_loop.py:102] [app/docs/BACKLOG.md:1168] | fechar |
| 1895 S-ORFA-EM-ABERTO | não | O compositor incorpora o turno aberto no universo do dia. O BACKLOG registra o pouso e retencão zero na rodada histórica. [app/ponto/services/dia_decidido.py:281] [app/ponto/services/dia_decidido.py:356] [app/docs/BACKLOG.md:1895] | fechar | [nao verificado]
| 1898 DIAPAGO-ATRAS-DA-RETRATACAO | não | A porta de retratação passa o motivo ao evento que relavra. A lateral de competência pela saída civil tem registro próprio e foi baixada após sonda. [app/ponto/registro_batida.py:359] [app/ponto/registro_batida.py:383] [app/docs/BACKLOG.md:2296] | fechar |
| 1899 SILENCIO-SEM-PRAZO | parte | O painel lê `silenciado_ate` e faz o retorno pelo relógio. O anexo registra prazos longos, inclusive até 2036. Prazo e volume atuais ficam [nao verificado]. A linha foi baixada. [app/chamados/services/arquivo.py:141] [app/chamados/services/painel.py:169] [app/docs/BACKLOG.md:1899] | fechar |
| 1901 ABONADO-COM-SAIDA-ANTECIPADA | não | O motor lê a ausência integral e o calculador recebe a mesma alimentação no caminho de pontualidade. O BACKLOG registra o apply em oito pessoas. [app/ponto/motor_calculo_v2.py:1187] [app/ponto/calculador/alimentacao.py:592] [app/docs/BACKLOG.md:1901] | fechar |
| 1903 ORACULO-RECUSA-LINHA-SO-FOLGA | parte | Folga e dia bloqueado ganharam alimentação. Um mapa vazio ainda cabe, e a recusa atual depende de haver campos sem dono nos dias com minutos. Os 79 históricos não medem a guarda de hoje. [app/ponto/calculador/alimentacao.py:541] [app/ponto/calculador/alimentacao.py:547] [app/ponto/services/dia_pago.py:344] [app/docs/BACKLOG.md:1903] | sonda |
| 1905 PERIODO-RELER-SEM-CHAMADOR | sim | `reler` e sua pontualidade continuam presentes. As chamadas localizadas são da bateria. A regra de remoção é L-111, e a linha foi baixada. [app/ponto/calculador/periodo.py:537] [app/ponto/calculador/periodo.py:812] [app/ponto/tests/test_o280_bateria_da_lei.py:3632] [app/docs/LEIS.md:139] [app/docs/BACKLOG.md:1905] | fechar |
| 1906 RELAMPAGO-DURACAO-REMEDIR | sim | O fallback continua 20 s. `_dur_medida()` lê `dur_s`; a rodada atual fica [nao verificado]. `turnos.py` é comum à janela do cron e à PAR. [app/config/crons.py:142] [app/config/crons.py:154] [app/ponto/management/commands/detectar_par_relampago.py:226] [app/docs/BACKLOG.md:2128] | espera PAR para a medida de referência |
| 1908 ESMERIL-EXIGE-MEMOS-NO-TRY | sim | `exige_memos` levanta `MotorSemMemo`; o esmeril captura a exceção, deixa `r=None` e devolve assinaturas sem A1/A6. [app/ponto/calculador/nucleo.py:478] [app/ponto/services/esmeril_espelho.py:173] [app/ponto/services/esmeril_espelho.py:180] [app/docs/BACKLOG.md:1908] | obra |
| 1912 PAR-COMPLETO-ROTA-A | parte | O cruzamento pelo mesmo dia foi corrigido para membros do mesmo turno. A rota A ainda oferece o par degenerado à guarda comum e descarta se ela devolver `None`. Alcance desse descarte [nao verificado]. [app/ponto/turnos.py:2174] [app/ponto/management/commands/detectar_par_relampago.py:72] [app/ponto/management/commands/detectar_par_relampago.py:245] [app/docs/BACKLOG.md:2128] | espera PAR em `turnos.py` |
| 1913 O122-ETAPA-2 | sim | A lista ainda agrega `uso` por vínculo `ativa=True`. O aval pede o vínculo do dia e os filtros da lista. O FECHAR que segurava a etapa consta no ar. [app/escala/views.py:85] [app/escala/views.py:91] [app/docs/BACKLOG.md:1893] [app/docs/BACKLOG.md:1913] [app/docs/CORTES.md:450] | obra |
| 1914 ESMERIL-7-ACHADOS | parte | Há funções remanescentes, como `datas_abonadas` e o ajudante de teste da porta. O censo de todos os chamadores atuais fica [nao verificado]. A linha manda tratar no marco de cada família. [app/folha/export.py:201] [app/folha/porta_export.py:910] [app/folha/retrato_folha.py:1461] [app/docs/LEIS.md:139] [app/docs/BACKLOG.md:1914] | espera marcos das famílias | [nao verificado]
| 1915 C2-OS-19-SEM-PRAZO | sim | O geofence preserva a união C8 + chamado vivo; o vigia normal só observa. A quantidade de vivos fora da lista hoje fica [nao verificado]. [app/ponto/services/geofence.py:69] [app/ponto/management/commands/reconciliar_vinculo.py:29] [app/docs/BACKLOG.md:1915] | sonda |
| 1916 PASSADO-SEM-MARCOS-SEM-TETO | parte | O cartório tem verificação por instante. A emissão também mantém ramos que consultam `classificar_falta`. O caso exato de passado sem marcos fica [nao verificado]. A linha foi baixada. [app/ponto/services/cartorio.py:928] [app/chamados/services/disputa_emissao.py:1250] [app/docs/BACKLOG.md:1916] | fechar |
| 1917 LAUDO-COL33-0310 | não | A fila registra a cura e o rejulgamento do universo A, com 18 mudanças de célula e zero dinheiro. Residual fora daquele recorte [nao verificado]. [app/ponto/services/cartorio.py:1490] [app/docs/BACKLOG.md:1917] | fechar |
| 1919 LEGADO-51-ACESAS | parte | Há contador real que separa materializadas vivas abertas e exportadas. O estado atual das 51 fica [nao verificado]. A linha foi baixada. [app/chamados/services/vigia_fio.py:805] [app/chamados/services/vigia_fio.py:864] [app/docs/BACKLOG.md:1919] | fechar |
| 1921 UI-MARQUE-AS-CAIXAS-E-PDF-POSTO | sim | O texto continua no POST de ciência sem itens. O PDF agrupa por PK de posto e imprime o título por nome, então dois postos homônimos podem aparecer em duas seções. Os IDs históricos ficam [nao verificado]. A linha foi baixada. [app/ponto/views.py:604] [app/templates/ponto/gestao_he.html:73] [app/relatorios/views.py:1422] [app/docs/BACKLOG.md:1921] | fechar |
| 1928 PERGUNTA-DO-DIA-EM-CURSO | não | O vigia consulta marcos vencidos no instante da rodada e emite pelo evento. A conciliação registra pouso. [app/ponto/services/vigia_de_hora.py:88] [app/ponto/services/vigia_de_hora.py:173] [app/docs/BACKLOG.md:1928] | fechar | [nao verificado]
| 1939 R1-H-TURNO-DE-21H | não | O fechamento do par consulta o teto do dia. Com marcos, o teto usa a jornada prevista mais quatro horas. O BACKLOG registra o apply histórico. [app/ponto/turnos.py:73] [app/ponto/turnos.py:1440] [app/docs/BACKLOG.md:1939] | fechar |
| 1940 BUG-RETRATO-HE-COMP-ANTERIOR | não | O cron usa `competencias_a_lavrar`, que mantém a anterior enquanto aplicável. O pouso está registrado. [app/ponto/management/commands/lavrar_he_pendente.py:36] [app/ponto/services/he_pendente_lavrado.py:328] [app/docs/BACKLOG.md:1940] | fechar | [nao verificado]
| 1943 FOTOS-SO-A-DE-HOJE | parte | `previsto_cego` usa janela corrente. O medidor de furo aceita competência e o default literal `[9, 10]` saiu do censo de fase. A conciliação baixou a linha. [app/escala/services/previsto_cego.py:165] [app/chamados/services/furo_sem_canal.py:44] [app/ponto/management/commands/censo_fase_12x36.py:86] [app/docs/BACKLOG.md:1943] | fechar |
| 1944 R1-DONO-LE-A-TELA | não | O E6 consulta `realizado_do_dia(...).aberto` e as batidas apuráveis. [app/ponto/management/commands/e6_oraculo.py:198] [app/ponto/management/commands/e6_oraculo.py:208] [app/docs/BACKLOG.md:1944] | fechar |
| 1945 R1-B-CXR-DIA | não | A acusação `l084_do_dia` inclui `dia` na origem. O BACKLOG registra o DIFF e o pouso. [app/ponto/motor_calculo_v2.py:1807] [app/docs/BACKLOG.md:1945] | fechar | [nao verificado]
| 1947 R1-F-ECO-FLUSH-SEM-TETO | não | `dt_evento` tem teto no predicado que marca o eco. [app/ponto/turnos.py:351] [app/ponto/turnos.py:377] [app/docs/BACKLOG.md:1947] | fechar |
| 1949 PRACA-TOLERANCIA-SEM-LEITOR | sim | O campo persiste e a configuração o registra sem leitor. O cron usa o teto do juiz do dia. A linha foi baixada. [app/colaboradores/models.py:184] [app/core/configuracao_efeito.py:89] [app/ponto/management/commands/detectar_ausencias.py:476] [app/docs/BACKLOG.md:1949] | fechar |
| 1955 BUG-LASTRO-VAI-E-VOLTA | não | Absorvido pela REABRIR-PERGUNTA-A-PREMISSA. O LASTRO passa pelo gate de `reconciliaria()` e pela transição da porta. [app/docs/BACKLOG.md:1881] [app/ponto/services/lastro.py:376] [app/ponto/services/lastro.py:494] | fechar |
| 1962 CRONS-DURACAO-CRESCERAM | parte | O leitor aceita durações do disco e os horários do auditor e do censo mudaram. Os quatro choques do anexo no cron atual ficam [nao verificado]. A linha foi baixada. [app/config/crons.py:154] [app/config/crons.py:582] [app/config/crons.py:692] [app/docs/BACKLOG.md:1962] | fechar |
| 1964 R1-ESTRUTURA-91 | parte | Há classes já curadas e saldo histórico após o pouso. O comando E6 atual abre divergências por dono e classe. Os 91 são a base histórica, e o residual atual fica [nao verificado]. [app/docs/BACKLOG.md:1964] [app/ponto/management/commands/e6_oraculo.py:182] [app/ponto/management/commands/e6_oraculo.py:429] | sonda | [nao verificado]
| 1967 AUDITOR-ESPELHO | parte | Há fontes distintas para a conta do espelho e para a referência E6. Auditor de PDF em lote e cartão assinado pelo DP [nao verificado]. A linha foi baixada. [app/ponto/management/commands/e6_oraculo.py:242] [app/docs/BACKLOG.md:1965] [app/docs/BACKLOG.md:1967] | fechar |
| 1968 RBAC-ESCRITA-POR-PAPEL | parte | Há guardas por ação em endpoints de escrita, como copiar escala. A matriz completa por papel fica [nao verificado]. O corte da linha foi baixado pela conciliação. [app/escala/views.py:154] [app/docs/BACKLOG.md:1968] | fechar |
| 1974 V-FASE-FILA-LAVRA-TODAS-AS-COMPS | sim | O default cobre corrente e anterior, mais reaberturas no modo de lavra. O comando aceita meses explícitos em leitura. O aval condiciona a troca ao custo. [app/ponto/management/commands/censo_fase_12x36.py:80] [app/ponto/management/commands/censo_fase_12x36.py:86] [app/docs/BACKLOG.md:1974] | sonda |
| 1975 HOLERITE-SHARE-WEBVIEW | parte | A rota de link temporário existe para a saída pelo servidor. A fila registra o pouso e pede o clique de Ronald nas três plataformas. [app/holerite/views.py:1407] [app/holerite/views.py:1429] [app/docs/BACKLOG.md:1975] | espera smoke de Ronald | [nao verificado]
| 1977 TOAST-E-N

[truncado em 20000 de 39631 caracteres]

## 17/12 04:40 · sessao be30e8089089 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: app/docs/BACKLOG.md:1293

**Nenhuma candidata a obra imediata.** Os resíduos com caminho livre pedem medição, cadastro ou validação na origem. Os demais têm baixa registrada, obra dona ou decisão pendente. `app/docs/BACKLOG.md:929`, `:1293`, `:1373`, `:1594`, `:1661`, `:1722`, `:2344`, `:2934`, `:3329`.

Li as 99 linhas do anexo em modo somente leitura. A cópia veio sem metadados Git acessíveis, então a correspondência com o hash informado é [nao verificado]. Os números históricos abaixo vêm do anexo. A situação atual da frota é [nao verificado].

### Funil

A coluna **Linha** dá a referência em `app/docs/BACKLOG.md`. **Cabe?** descreve o mecanismo na cópia. **Fechar** também cobre baixa administrativa ou absorção, com o resíduo indicado na prova quando existe.

| Linha | Cabe? | Prova | Destino |
|---|---|---|---|
| 750 OTIMIZA-1 carga | sim | O vigia ainda retém os censos e o carimbo não mede RSS. `app/chamados/management/commands/vigiar_fio_morto.py:152`, `:187` | espera contrato e aval de instrumento |
| 760 HJ-091 | parte | Pouso histórico registrado. A porta atual monta a LISTA-DP por motivo. Exclusão nominal hoje [nao verificado]. `app/ponto/management/commands/vincular_ausencias_ferias.py:54`, `:61`, `app/docs/CORTES.md:541` | fechar |
| 770 FRACAO-14 | não | O texto exige uma fração de 14 dias. O piso das demais segue na FRAC5. `app/templates/ferias/agendar.html:10`, `app/ferias/test_frac5_texto_agendar.py:42`, `app/docs/CORTES.md:544` | fechar |
| 822 ADR-NAS-LEIS | não | Formato já declarado no plano e retroativo baixado. `app/docs/PLANO-PADROES.md:36`, `app/docs/CORTES.md:98` | fechar |
| 823 O-BITEMPORAL-2 | parte | Há histórico de reescrita da célula. O programa geral foi baixado. `app/escala/models.py:1853`, `app/docs/PLANO-PADROES.md:13` | fechar |
| 828 JORNADA-EXCEPCIONAL | parte | O cadastro oferece override semanal. A extensão por data era proposta de funcionalidade, baixada. `app/escala/models.py:335`, `app/docs/BACKLOG.md:1216` | fechar |
| 861 REPETIR-CONFIRMA | não | Confirmação e quebra de linha já implementadas. `app/templates/escala/folga_calendario_editar.html:131`, `app/templates/core/_dialogo.html:123` | fechar |
| 866 VALIDADO-POR | parte | Cartão genérico. O histórico do fio já mostra o validador. `app/templates/chamados/partials/_card_atendimento.html:225`, `app/templates/chamados/partials/modal_fio.html:215` | fechar pelo histórico |
| 873 LAUDO-COL94 | parte | A paridade ainda lê tipo gravado e há escrita de timestamp. O vigia já conta pergunta viva em disputa fechada. O corte posterior manda preservar a escolha e não repetir o censo. `app/chamados/services/materializacao.py:124`, `app/chamados/services/regularizacao_ext.py:157`, `app/chamados/services/vigia_fio.py:752`, `app/docs/CORTES.md:457` | espera PERGUNTA-SEM-SELO pós-[5] e PAR-PELO-TURNO no `app/ponto/turnos.py:942`. A fatia de exibição da ESPURIA já pousou, `app/docs/BACKLOG.md:2268` |
| 897 POUSOS-CONDICIONAIS | parte | F1 B1 e LOTE3 constam como pousados. Pouso LOTE7 c7 [nao verificado]. `app/docs/CORTES.md:229`, `app/docs/LEIS.md:460` | fechar o registro histórico |
| 915 TENTATIVA-DO-ADMIN | sim | Salvar vigência ainda regenera e sinaliza o cartório. A decisão posterior fecha sem obra. Frota [nao verificado]. `app/escala/signals.py:57`, `:73`, `app/ponto/portas/celula.py:302`, `app/docs/CORTES.md:469` | fechar |
| 962 DOIS-CONTRATOS | parte | As duas formas de chave seguem nas portas de turno. O calendário migrou e a E4 absorveu a linha. `app/ponto/turnos.py:1873`, `:2115`, `app/colaboradores/services/calendario.py:714`, `app/docs/BACKLOG.md:994` | fechar |
| 963 E4-CONTRATO-20 | parte | Os quatro crons já saíram da lista de juízes. Há vigia que lê a porta de domínio. `app/config/crons.py:2181`, `:2189`, `:2202`, `:2205`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27` | fechar como plano superado |
| 964 GRADE-FOLGA | não | Grade consulta a precedência da folga e do vínculo. `app/escala/utils.py:1240`, `:1249`, `app/docs/CORTES.md:164` | fechar |
| 973 ADR-0003 | não | ADR corrigida, reescrita do DNA e foto do TXT nas fontes designadas. `app/docs/ADR/0003-celula-tres-naturezas.md:31`, `app/escala/models.py:1857`, `app/folha/models.py:86` | fechar |
| 989 B3 tardio | sim | Reprovação ainda alimenta o disparo. Recorrência do caso histórico [nao verificado]. `bin/disjuntor.py:1828`, `:1864` | espera aval explícito para tocar o disjuntor |
| 995 PARCIAL-NA-PORTA | sim | Filtro no cartório. A porta de veto do chamado continua sendo outro ponto. `app/ponto/services/cartorio.py:424`, `:2076`, `app/chamados/models.py:1193` | espera E4, medida da impressão e alinhamento com COBPARC no cartório, `app/docs/BACKLOG.md:929`, `:995` |
| 1025 CONTENCAO | não | Substituída pela v2, depois baixada. `app/docs/BACKLOG.md:1027` | fechar |
| 1043 AS-OF-SEM-CELULA | parte | Save normal leva origem, destino e D-1. O carimbo da fase ainda depende de célula existente. `app/ponto/turnos.py:3265`, `app/ponto/signals.py:136`, `app/escala/services/fase_12x36.py:188` | fechar por baixa |
| 1066 AS-OF-ATRASO | sim | Censo ainda depende só de `reconciliar_vinculo`. `app/config/crons.py:690` | fechar por baixa |
| 1068 AS-OF-SOBREPOSTA | sim | Cobertura por dia e reabertura por tripla continuam distintas. `app/escala/services/fase_12x36.py:113`, `:179` | fechar por baixa |
| 1069 AS-OF-INTRADIA | sim | `update_or_create` diário continua sobrescrevendo a referência. `app/escala/services/fase_12x36.py:91` | fechar por baixa |
| 1070 PROPOSITOR-JANELA | sim | Janela livre do proponente lê a última lavra de duas competências. `app/escala/services/propositor.py:416`, `:493`, `app/ponto/management/commands/censo_fase_12x36.py:74` | fechar por baixa |
| 1071 FILA-POR-CAUSA | sim | Chamado passado lê `colabs_de_desvio` da última lavra. `app/chamados/services/fila_por_causa.py:184` | fechar por baixa |
| 1102 ENCADEADO | parte | A dependência existe. A causa identificada no anexo foi corrigida. Demais carimbos [nao verificado]. `app/config/crons.py:1645`, `:1657`, `app/pautas/services.py:469` | fechar |
| 1106 NOREVERSE | não | Link corrigido e coberto sob `urls_core`. `app/pautas/services.py:469`, `app/pautas/tests/test_pauta_do_dia.py:83` | fechar |
| 1107 ISENTO-INSUMOS | não | ISENTO-H10 entrou com horizonte. `app/ponto/services/cartorio.py:576`, `app/docs/CORTES.md:165`, `app/docs/BACKLOG.md:1097` | fechar |
| 1119 V3-PERIODOS | parte | Alimentação já usa períodos e a HE noturna ancora por período. O saldo P4/P5 segue no corte. `app/ponto/calculador/alimentacao.py:5`, `app/ponto/calculador/regras.py:923` | espera corte e `!` do motor, junto da PAR em grade/ata/espelho, `app/docs/BACKLOG.md:1119`, `:3329` |
| 1123 GRADE-FOLGA-C5 | sim | C5 ainda pode aceitar folga de outro vínculo que cobre a data. `app/chamados/management/commands/auditar_invariantes_chamados.py:1557` | fechar por baixa |
| 1141 RESPONDIDA-SEM-TEXTO | não | O vigia importa o predicado único. `app/chamados/services/vigia_fio.py:786`, `app/chamados/juizes.py:1767` | fechar |
| 1153 JUIZ-DA-ANCORA | parte | Ainda há caminhos de sugestão. Equivalência dos quatro sítios [nao verificado]. `app/escala/services/fase_12x36.py:27`, `app/escala/services/fase_na_tela.py:50`, `app/ponto/management/commands/censo_fase_12x36.py:204` | fechar por baixa |
| 1171 TESTE-DESLIGADO | sim | A célula da preparação é de outro colaborador. Mutante [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:37`, `:67` | fechar a linha. Se reaberta, espera DESLIGADO na porta `app/chamados/models.py:1193`, `app/docs/BACKLOG.md:2344` |
| 1176 CXR-FALHA | parte | Exceção tem log e a lista segue parcial. Um aviso de leitura incompleta é a saída simples se voltar. `app/escala/services/cadastro_realidade.py:955`, `:977`, `app/escala/views.py:526` | fechar por baixa |
| 1184 PALAVRA-BANDAID | não | O ramo citado migrou ao leitor D4. Commit histórico [nao verificado]. `app/colaboradores/services/calendario.py:709` | fechar |
| 1188 HOJE-SEM-PREVISTO | parte | Sem batida ou lavra ainda pode sair `previsto`. Há teste com batida. Teste do subramo exato [nao verificado]. `app/ponto/status_dia.py:277`, `:316`, `app/ponto/tests/test_e4cal_l1_d4_natureza.py:409` | fechar por baixa |
| 1206 POSICAO-FERIAS | sim | `situacao_de_ferias` recebe hoje e lista períodos, sem recorte proporcional pelo dia. `app/ferias/situacao.py:156` | fechar por baixa |
| 1214 BO2910 | parte | Módulos do reconciliador restritos. Parcial sem período pode chegar ao cadastro. Transferência simples ainda difere da transferência de empresa. Veredito humano é preservado por decisão. `app/chamados/reconciliador.py:339`, `app/ponto/services/ausencia.py:1199`, `app/ponto/services/cartorio.py:435`, `app/colaboradores/views.py:365`, `:1504`, `app/ponto/portas/celula.py:1328` | fechar por baixa. Eventual retomada cruza DESLIGADO no desligamento e O10-D na porta da célula, `app/colaboradores/services/desligamento.py:186`, `app/ponto/portas/celula.py:763`, `app/docs/BACKLOG.md:2344`, `:2780` |
| 1222 RELATO-CUSTO | sim | Etapas passam pelo shell sem o recorte de medição pedido. Duração atual [nao verificado]. `bin/relato.sh:39`, `:53`, `:167` | fechar por baixa |
| 1223 GRADE-JANELA | parte | A montagem ainda recebe janela. Divergência atual do mesmo dia [nao verificado]. `app/escala/utils.py:1444`, `:1596`, `:2245` | fechar por baixa. Se reaberta, espera PAR na grade, `app/docs/BACKLOG.md:3329` |
| 1225 PREFILTRO-REPETIDO | sim | O comando ainda pré-filtra e pergunta ao dono outra vez. O oráculo já aceita borda de um dia. `app/ponto/management/commands/pautas_discordantes.py:102`, `:118`, `app/ponto/e6_oraculo.py:159` | fechar por baixa |
| 1226 OUTBOX-DUPLO | sim | A porta aceita eventos repetidos. O consumidor agrupa e um dos chamadores já deduplica. `app/ponto/portas/celula.py:1087`, `app/chamados/reconciliador.py:1545`, `app/chamados/services/fio.py:1260` | fechar por baixa |
| 1228 E2-QUAL-ATO | parte | O cron virou vigia e compartilha o juiz com os eventos. Um emissor lê precedência, outros leem a célula. `app/config/crons.py:2202`, `app/chamados/services/feriado_reavaliar.py:24`, `app/ponto/management/commands/detectar_ausencias.py:622`, `app/chamados/reconciliador.py:1001` | sonda do resíduo vivo. A causa de cada um dos 22 históricos é [nao verificado] |
| 1235 DESLIGAMENTO-RESPONDIDA | não | Corte anterior revogado e absorvido. `app/colaboradores/services/desligamento.py:120`, `app/chamados/models.py:2081`, `app/docs/BACKLOG.md:2344` | fechar a linha antiga. A execução do substituto espera DESLIGADO |
| 1286 HAIKU-INVESTIGA | parte | Fase e proposta existem. O conjunto de ferramentas proposto é [nao verificado]. `app/config/crons.py:674`, `app/escala/views.py:493` | fechar por baixa |
| 1288 DIA-PAGO S5 | parte | Escrita das duas versões existe e já teve baixa. A troca segue pendente. `app/ponto/services/fechamento.py:1452`, `:1506`, `app/docs/BACKLOG.md:1297` | espera `!` da troca e PAR no motor, `app/docs/BACKLOG.md:2160` |
| 1293 NASCE-EM-EXPORTADA | sim | A porta admite emissão e renascimento. NASCE-EM-ENTREGUE mediu zero elegível em 1.701 numa janela. `app/chamados/models.py:1063`, `:1127`, `app/docs/BACKLOG.md:2911` | sonda no instante do nascimento |
| 1296 VINCULO-X-CELULA | parte | A guarda da competência existe. O anexo prova 84 dias em sete colaboradores e deixa a causa do padrão B em aberto. `app/ponto/portas/celula.py:331` | espera `!` da 09 guardada |
| 1298 COL882 | sim | Vínculo fora da vigência é recusado. O anexo separa 44 dias sem sucessor e cinco no vão entre vínculos. `app/escala/alimentacao.py:294`, `app/docs/LEIS.md:67` | espera `!` de cadastro |
| 1300 S84 PASSIVO | parte | Guarda da origem já entrou. O passivo tem classificador próprio. `app/chamados/services/materializacao.py:1492`, `:1566`, `app/ponto/services/passivo_s84.py:62`, `app/docs/CORTES.md:578` | sonda. Apply segue no escopo do `!` e na porta de exportada. Exibição cruza ESPURIA no espelho, `app/docs/BACKLOG.md:2268`, `:3325` |
| 1309 REGULARIZAR-UI | sim | Jargão e ID ainda aparecem. O aviso de disputa vem no escritor depois da ação de tela. `app/templates/chamados/regularizacao_painel.html:13`, `app/templates/chamados/regularizacao_editar.html:56`, `app/chamados/services/regularizacao_ext.py:61` | espera POS-20 e aval de tela |
| 1319 FOLGA-DIA-ERRADO | parte | O 6x1 já encaminha ao Plano de Folgas. A rota geral segue em corte. `app/escala/services/cadastro_realidade.py:809`, `app/docs/CORTES.md:613`, `app/docs/BACKLOG.md:2866` | cadastro no recorte existente. Generalização espera Ronald |
| 1337 ORFAOS-MOTOR | parte | A função de feriado ganhou leitores. `horas_extra_100_normal` segue só com a definição no código de produção encontrado. `app/ponto/calculador/regras.py:425`, `:787`, `app/ponto/motor_calculo_v2.py:355` | espera PAR no mesmo motor, `app/docs/BACKLOG.md:2160` |
| 1366 PAR-NAO-ADJACENTE | sim | A extração do papel ainda exige adjacência. `app/escala/utils.py:480` | espera PAR na grade/ata/espelho e o corte do par aninhado, `app/docs/BACKLOG.md:1366`, `:3329` |
| 1369 REABERTURA-DEDUP | parte | Veto principal deduplica. Outro ramo ainda grava evento direto. `app/chamados/models.py:1223`, `:1239`, `:1488` | fechar por cancelamento |
| 1373 ADMIN-EMPRESA | sim | O admin restringe o regime, e a outra porta escreve com trilha. Motor e export leem configurações de HE. `app/colaboradores/admin.py:8`, `:19`, `app/colaboradores/services/estrutura.py:18`, `app/ponto/motor_calculo_v2.py:1562`, `app/folha/porta_export.py:721` | espera classificação e aval pós-contratos |
| 1380 O239 | parte | A trava geral mudou e a guarda específica da 09 está no escritor. Autor das duas escritas [nao verificado]. `app/docs/LEIS.md:160`, `app/ponto/services/fechamento.py:39`, `:1079` | fechar diagnóstico. Ato sobre paga espera `!` |
| 1386 ROTULO-EFEITO | sim | Avisos escritos no HTML e tag disponível. `app/templates/core/config/sindicato_form.html:57`, `:113`, `app/core/templatetags/core_extras.py:35` | fechar por baixa |
| 1388 BATERIA-LAVRATURA | não | Bateria presente e pouso registrado. `app/ponto/tests/test_bateria_lavratura.py:1489` | fechar |
| 1390 DIETA-DE-CARGA | não | Entrega registrada e histórico movido. `app/docs/LAPIDES.md:3`, `app/docs/LEIS.md:33` | fechar |
| 1393 O128 | não | A view passa `quadros` e o template os consome. `app/escala/views.py:120`, `app/templates/escala/tipos_lista.html:21` | fechar |
| 1404 N+1 DISPUTA | parte | Coleta tem prefetch e memo, ainda classifica por disputa. As 318 consultas hoje são [nao verificado]. `app/chamados/relatorios_disputa.py:47`, `:53`, `app/docs/BACKLOG.md:908` | fechar por baixa |
| 1408 O117 | sim | O caminho sem marcos ainda usa template e o teste fixa 480. O anexo mediu zero dias de trabalho nas 20.317 células sem marcos. `app/escala/utils.py:2461`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:41` | espera corte e `!` se a colisão for retomada |
| 1417 ESPELHO-ZERO-FURO | não | A chamada já passa `datas_previstas_trabalho`. Número atual da frota [nao verificado]. `app/ponto/services/espelho.py:1161` | fechar a causa descrita |
| 1445 HE-COMO-LINHA | sim | A linha existente guarda decisão. A janela ainda apura a pendência na corrida. `app/ponto/models.py:1290`, `app/ponto/services/espelho.py:428` | espera `!` da S5b |
| 1456 FOLGA-TRES-NUMEROS | parte | O mensal grava e o TXT lê a rubrica de 100%. A divergência tripla atual é [nao verificado]. `app/ponto/services/fechamento.py:1216`, `app/folha/export.py:460` | espera `!` e PAR no motor/espelho, `app/docs/BACKLOG.md:2160`, `:3329` |
| 1459 ZERO-COM-BATIDA | parte | A porta atual pode reter cadastro sem previsto. O anexo separa quatro sem vínculo e três sem par, sete colaboradores e 107 batidas. `app/folha/export.py:1083`, `app/escala/services/previsto_cego.py:170`, `app/docs/BACKLOG.md:1592` | cadastro pela porta `app/colaboradores/services/vinculo.py:972`, com `!` da L-009 |
| 1531 REGEN-09 | não | Apply histórico encerrado com prova registrada. Porta de restauração presente. `app/ponto/portas/regen_exportada.py:111` | fechar |
| 1533 B3-POR-DELTA | não | Desenho fechado sem pouso. Mão dupla passa pelo ramo atual. `bin/disjuntor.py:2405` | fechar |
| 1577 O131 | não | Carregador plural já é chamado pelo turno e pelo singular. `app/ponto/turnos.py:2394`, `app/escala/alimentacao.py:188` | fechar |
| 1585 O138 | sim | Rodapé continua gravado e o instrumento o compara com Git. `app/docs/TICKETS.md:801`, `bin/tickets_rodape.sh:38`, `:78` | fechar por baixa |
| 1587 CHAMADO-EM-RAIA | parte | Programa pousado. Há porta de arquivo e guarda central. O desligamento residual tem dono. `app/chamados/services/arquivo.py:167`, `app/chamados/models.py:962`, `app/docs/BACKLOG.md:2344` | fechar programa. Saldo espera DESLIGADO em `chamados/models.py` |
| 1594 O147 | parte | Mensal grava atraso e a folha emite a 8069. O anexo prova três colaboradores da 09 exportada. Dias e R$ [nao verificado]. `app/ponto/services/fechamento.py:1241`, `app/folha/export.py:400`, `:465` | sonda. Ato sobre a 09 espera `!` |
| 1598 O151 | parte | `--forcar` existe. O placar já separa nove desse caminho, quatro do cron e sete nascidos resolvidos. Lastro atual [nao verificado]. `app/ponto/management/commands/processar_cartorio.py:29`, `app/core/placar_estrutural.py:430` | fechar por baixa |
| 1600 O154 | não | Busca nome canônico e tenta nome quando o termo numérico não casa horário. `app/escala/views.py:235`, `:242` | fechar |
| 1605 O159 | parte | H06 já deriva o previsto na origem. Legado positivo de 720 pode persistir. O anexo prova 90 casos, 53 pessoas e 25 descontos históricos. `app/chamados/services/materializacao.py:1146`, `app/ponto/models.py:893`, `app/docs/BACKLOG.md:2102`, `:2104` | fechar recorte absorvido |
| 1606 O153 | parte | O exemplo é rota declarada pública e devolve estado da sessão. Cobertura de autorização das demais rotas [nao verificado]. `app/core/rotas_publicas.py:57`, `app/api/views.py:2625` | fechar por baixa |
| 1608 O161 | parte | Editar pai entrou. Copiar ainda aparece na filha. `app/templates/escala/tipos_lista.html:98`, `:132`, `app/docs/BACKLOG.md:2159` | fechar por baixa |
| 1609 O162 | sim | Rótulo concatena tipo. A data nula pode representar dois sentidos na origem. `app/colaboradores/views.py:966`, `app/templates/ponto/partials/painel_ausencia.html:124`, `app/ponto/services/ausencia.py:236` | espera aval do programa O30, `app/docs/BACKLOG.md:2662` |
| 1610 O163 | parte | Agente registrado depois da falha. Família e mapa presentes, quatro entregáveis completos [nao verificado]. `app/core/contratos_estruturais.py:250`, `app/docs/MAPA.md:135`, `app/docs/BACKLOG.md:1583` | fechar |
| 1611 O164 | parte | Arquivo escreve pela porta com idempotência. Estoque antigo [nao verificado]. `app/chamados/services/arquivo.py:162`, `:167`, `app/docs/BACKLOG.md:1587` | fechar recorte absorvido. Ato sobre estoque espera `!` e saldo da porta espera DESLIGADO |
| 1613 O166 | não | Papel de prazo e migrações estão declarados. `app/config/crons.py:2141`, `:2169`, `:2496`, `app/docs/LEIS.md:129` | fechar |
| 1631 O183 | parte | A origem passou a normalizar urgência. Estoque atual [nao verificado], com 494 registros fora das opções no anexo. `app/chamados/models.py:963`, `:1152`, `app/chamados/juizes.py:2755` | fechar a origem por baixa. Ato sobre estoque espera `!` |
| 1632 O184 | não | Função removida na CASA-ESCALA-E4. `app/escala/utils.py:2287`, `app/docs/BACKLOG.md:1878` | fechar |
| 1641 O193 | não | Pausa com dono barra o alarme e a autocura e resolve o alarme velho. `app/core/esteira_vigia.py:589`, `:598` | fechar |
| 1649 O201 | sim | Um selo ainda lê impressão crua. Outro já tira comentário. O anexo rejeita a cura simétrica. `app/ponto/tests/test_contract_juiz_celula.py:74`, `app/escala/tests/test_contract_juiz_escala.py:215` | espera decisão sobre a regra 2 e vez de instrumento |
| 

[truncado em 20000 de 34374 caracteres]

## 17/12 04:39 · sessao c12264bae811 · - · - · origem=Ronald (tmux)

Conferi as 24 linhas do anexo entre 3288 e 3328. Na cópia, aparecem entre `app/docs/BACKLOG.md:3286` e `app/docs/BACKLOG.md:3326`.

As duas candidatas que encontrei são o contador de correntes vazias, cujo evento hoje sai antes de qualquer carimbo de fim, e a edição de cadastro que pode sobrescrever o posto já transferido com o valor antigo. O primeiro pede RED com três disparos da mesma raiz contando uma ocorrência. O segundo pede RED com transferência gravada entre a leitura e o salvamento de uma edição de cargo. [bin/encadeado.sh:43](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/encadeado.sh:43) [bin/placar_code.sh:35](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/placar_code.sh:35) [app/colaboradores/views.py:1448](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/views.py:1448) [app/colaboradores/services/colaborador.py:152](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/services/colaborador.py:152)

O registro histórico identifica expressamente os 16 dias como passado pós-cura. A comparação com 1.170 ainda pede duas árvores na mesma sombra, com o mesmo instante, calendário de competência e universo. A causa da diferença permanece [não verificado]. [app/docs/RELATO-ARQUIVO.md:39398](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/RELATO-ARQUIVO.md:39398) [app/docs/RELATO-ARQUIVO.md:480](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/RELATO-ARQUIVO.md:480) [bin/sonda_leitura.sh:232](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/sonda_leitura.sh:232)

## 17/12 04:39 · sessao 704a357ee51f · - · - · origem=Ronald (tmux)

Grupo 3359–3448 conferido. A numeração do anexo diverge da cópia. Por exemplo, HJ-066 está em `app/docs/BACKLOG.md:3412` e ORIGEM-DISPUTA-ANCORA-FORA-DAS-OPCOES em `app/docs/BACKLOG.md:3441`.

- **Obras candidatas.** HJ-066 já tem aval registrado e os quatro cards continuam nos dois templates. A alteração é exclusivamente de markup e o RED pode renderizar as duas versões, verificar a remoção dos cards e preservar os outros links. `app/docs/BACKLOG.md:3412`, `app/docs/RELATO.md:10345`, `app/templates/core/dashboard_colaborador.html:154`, `app/templates/core/dashboard_colaborador_v2.html:104`. O rótulo “estoque antigo” também pode ser corrigido como instrumento. A função seleciona pela via, pelo tipo e pelo lastro. O RED usa uma pergunta recente elegível, conserva a contagem e exige o rótulo factual. `app/chamados/services/vigia_fio.py:871`, `app/chamados/management/commands/vigiar_fio_morto.py:237`.
- **Sondas antes de produto.** 3425 compara o vínculo eleito pelo endpoint com `vinculos_dos_dias` durante os 14 dias da rota. `app/api/views.py:897`, `app/escala/alimentacao.py:346`. 3421 mede a declaração de comparecimento por status e período preenchido via `periodo_da_parcial_no_dia`. `app/ponto/models.py:674`, `app/ponto/turnos.py:2713`. 3448 conta batidas com `disputa_ancora` e rótulo cru por `rotulo_da_origem`, agrupando pela data de turno dada por `dias_das_batidas_identificadas`. `app/chamados/services/materializacao.py:1827`, `app/ponto/models.py:16`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/turnos.py:3066`. A origem dos anexos de 3427 segue [não verificado], pois a sonda monta `/app/media` em tmpfs. `bin/sonda_leitura.sh:203`.
- **Saídas na origem.** Em 3441, aos 17/12 00:00, 74 de 350 cortes começavam com “recebido” seguido de sufixo, tinham mais de 24 h e ficavam fora do alarme pela função real. Desses, 34 usavam `recebido -- `. O alarme real apontou 12. Os estados reais dos 74 pedem revisão na fonte, conforme o precedente dos lotes anteriores. `bin/gerar_cortes.py:31`, `bin/gerar_cortes.py:60`, `bin/gerar_cortes.py:69`, `app/docs/CORTES.json:958`, `app/docs/CORTES.json:1049`, `app/docs/BACKLOG.md:898`, `app/docs/BACKLOG.md:3430`. Em 3428, a porta ainda aceita ativo fora do mapa. A validação na origem cabe no contrato da LASTRO. `app/ponto/services/ausencia.py:1946`, `app/ponto/precedencia.py:76`, `app/docs/BACKLOG.md:2249`.
- **Fechamentos.** O futuro já é regenerado em 3400. `app/colaboradores/services/vinculo.py:335`, `app/ponto/services/cadastro_futuro.py:65`. O item c de 3412 foi revogado. `bin/tests/test_lei_akita.sh:520`. As antigas ordens de E3 de 3389 e 3414 perderam objeto após absorção e pouso do restante. `app/docs/BACKLOG.md:2563`, `app/docs/BACKLOG.md:780`. A regra de nascimento do vínculo de 3423 já delega ao juiz, com passivo separado na obra sucessora. `app/docs/BACKLOG.md:737`, `app/escala/models.py:1033`, `app/colaboradores/services/vinculo.py:299`. As frases do selo de 3436 já estão publicadas. `app/docs/CORTES.md:516`, `app/docs/CORTES.md:522`, `app/docs/CORTES.md:533`.
- **Esperas.** 3359 segue o corte de vagas e prioridade PAR, 3362 e 3364 seguem fonte O10-D e `!` de escala. `app/docs/BACKLOG.md:3352`, `app/docs/BACKLOG.md:3355`, `app/docs/BACKLOG.md:3357`, `app/ponto/portas/celula.py:763`. 3390 segue a QUARENTENA interrompida por desenho. `app/docs/BACKLOG.md:920`, `app/chamados/services/painel.py:158`. 3395 ainda tem chamada de nascimento sem C20 no caminho examinado e compartilha `models.py` com DESLIGADO. `app/chamados/services/disputa_emissao.py:848`, `app/chamados/models.py:3313`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:3388`. 3396 aguarda lei. `app/docs/BACKLOG.md:3389`, `app/colaboradores/services/desligamento.py:273`. 3405 aguarda corte sobre o universo do contador. `app/docs/BACKLOG.md:3398`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1554`. 3415 aguarda RED e vaga, pois o ramo `navigate` retorna antes do cache de ponto. `app/docs/BACKLOG.md:3408`, `app/static/sw.js:46`, `app/static/sw.js:68`. 3418 fica no complemento, com P13 já corrigindo a chave da pergunta datada e um fallback por contexto ainda presente. `app/chamados/models.py:3313`, `app/chamados/services/disputa_emissao.py:1277`, `app/docs/BACKLOG.md:3411`. 3422 aguarda censo e F0. `app/chamados/services/verbos.py:30`, `app/chamados/views.py:483`, `app/docs/BACKLOG.md:3415`. 3424 aguarda print, causa do aparelho [não verificado]. `app/docs/BACKLOG.md:3417`. 3426 aguarda O30/rebuild, com detector HEIC implementado e normalização de extensão na entrada. `app/docs/BACKLOG.md:1305`, `app/docs/BACKLOG.md:2662`, `app/ponto/services/ausencia.py:827`, `app/ponto/services/ausencia.py:851`.

## 17/12 04:36 · sessao a53f32962d3a · - · - · origem=Ronald (tmux)

Auditoria das 28 linhas repassada ao agente principal com provas da cópia, cortes, dependências e destinos. Nenhuma ficou demonstrada como obra imediata. As passagens que podem ser medidas sem escrita usam `feriado_reavaliar.espurios` para 1228, `dias_do_fato` e `competencia_entregue` para 1293, e `passivo_s84.classificar` para 1300. [app/chamados/services/feriado_reavaliar.py:24] [app/chamados/juizes.py:179] [app/folha/export.py:668] [app/ponto/services/passivo_s84.py:62]

O registro de NASCE-EM-ENTREGUE fecha uma janela de 1.701 chamados com zero elegíveis. A medida no instante do nascimento precisa dos carimbos do TXT, pois a composição usual responde pela vigência atual. [app/docs/BACKLOG.md:2911] [app/chamados/services/vigia_fio.py:839] [app/folha/models.py:75]

## 17/12 04:36 · sessao 33d9ac74c7a7 · - · - · origem=Ronald (tmux)

Triagem das linhas 2605–3089 entregue ao agente principal. A FOLHA-ONLINE espera PAR-PELO-TURNO, com `app/folha/export.py` em comum. [app/docs/RELATO.md:4318] [app/docs/RELATO.md:5172]

O encerramento de disputa exige motivo, mas o POST genérico de chamado ainda aceita texto em branco para uma transição terminal permitida. A saída simples é validar na origem. [app/chamados/models.py:2343] [app/chamados/services/acoes_chamado.py:295] [app/chamados/services/acoes_chamado.py:322]

Para a sonda 2680, a fila local, o perfil real, a autorização contextual, a geometria da transição e a regularização do furo têm leitores disponíveis. A população histórica da sonda original está [nao verificado]. [app/chamados/services/painel.py:158] [app/colaboradores/mixins.py:154] [app/chamados/utils.py:68] [app/chamados/models.py:132] [app/chamados/models.py:1319]

## 17/12 04:36 · sessao b900f68c9c9a · - · - · origem=Ronald (tmux)

Recorte 750–1188. A classificação distingue o comportamento possível no código do destino já registrado no `BACKLOG.md`. Nenhuma candidata livre neste recorte. `BACKLOG.md:750,873,915,989,995,1119,1123,1171,1176`.

| Linha | Cabe? | Prova / destino |
|---|---|---|
| 750 | sim | `app/chamados/management/commands/vigiar_fio_morto.py:134,152,187` não registra RSS por si e a tarefa mantém carga. Espera contrato e aval de instrumento, `app/docs/BACKLOG.md:750`. |
| 760 | parte | A lista nominal é ato histórico fechado. O comando atual chama a porta genérica e monta LISTA-DP por motivo, `app/ponto/management/commands/vincular_ausencias_ferias.py:54,61`; exclusões nominais hoje [nao verificado]. Fechar, `app/docs/BACKLOG.md:760`, `app/docs/CORTES.md:541`. |
| 770 | não | `app/templates/ferias/agendar.html:10`, teste `app/ferias/test_frac5_texto_agendar.py:42`. Fechar. Piso de 5 segue separado, `app/docs/CORTES.md:544`. |
| 822 | não | Formato já instituído `app/docs/PLANO-PADROES.md:36`, `app/docs/CORTES.md:98`. Fechar, `app/docs/BACKLOG.md:822`. |
| 823 | parte | Proposta de arquitetura, histórico imediato de célula `app/escala/models.py:1853`; P3 condicionado e depois fechado, `app/docs/PLANO-PADROES.md:13`, `app/docs/BACKLOG.md:823`. Fechar. |
| 828 | parte | Proposta de funcionalidade, escala tem override por dia da semana `app/escala/models.py:335–345`; defeito produtivo [nao verificado]. Fechar, `app/docs/BACKLOG.md:828`. |
| 861 | não | Confirmação `app/templates/escala/folga_calendario_editar.html:131`, `pre-line` `app/templates/core/_dialogo.html:123`. Fechar, `app/docs/BACKLOG.md:861`. |
| 866 | parte | Cartão genérico `app/templates/chamados/partials/_card_atendimento.html:225`, histórico com autor `app/templates/chamados/partials/modal_fio.html:215`. Fechar pelo caminho simples já registrado, `app/docs/BACKLOG.md:866`. |
| 873 | parte | Guardas ainda leem tipo gravado `app/chamados/services/materializacao.py:124`, `app/ponto/services/regularizacao.py:52` e a regularização sobrescreve na porta `app/chamados/services/regularizacao_ext.py:157`. Espera PERGUNTA-SEM-SELO pós-[5], PAR no `app/ponto/turnos.py:942` e limite do corte `app/docs/CORTES.md:457`. Pergunta em disputa fechada já tem contador `app/chamados/services/vigia_fio.py:752`. Tela de retratação `app/ponto/views.py:3543`, ESPURIA já pousou `app/docs/BACKLOG.md:3325`. Medida de intervalos `app/chamados/services/materializacao.py:313` cobre só metade de intervalo; todo o caso col94 [nao verificado]. |
| 897 | parte | Avals históricos e dois pousos registrados, terceiro [nao verificado], `app/docs/CORTES.md:229–231`, `app/docs/LEIS.md:460–462`, `app/docs/BACKLOG.md:897`. Fechar registro histórico. |
| 915 | sim | Vínculo salva e regenera `app/escala/signals.py:57,73`, regeneração sinaliza ao cartório `app/ponto/portas/celula.py:302`. Fechar sem obra por decisão. Frota [nao verificado] e suspender emissão pede corte, `app/docs/BACKLOG.md:915`, `app/docs/CORTES.md:469`. |
| 962 | parte | Duas chaves seguem deliberadas `app/ponto/turnos.py:1873,2115,2126`; calendário migrou `app/colaboradores/services/calendario.py:714`, E4 absorve a linha `app/docs/BACKLOG.md:994`. Fechar. |
| 963 | parte | Os quatro crons saíram da lista de juízes, inclusive a exceção, `app/config/crons.py:2181,2189,2202,2205`. Alguns vigias atuais leem a porta de domínio, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:56`. Fechar plano superado, `app/docs/BACKLOG.md:958,963`. |
| 964 | não | Grade usa a precedência comum `app/escala/utils.py:1240,1249`, corte `app/docs/CORTES.md:164`. Fechar. |
| 973 | não | ADR corrigido `app/docs/ADR/0003-celula-tres-naturezas.md:31–33`, reescrita do DNA `app/escala/models.py:1857`, TXT preservado `app/folha/models.py:86`. Fechar, `app/docs/BACKLOG.md:1097`. |
| 989 | sim | B3 registra reprovações e dispara por limiar `bin/disjuntor.py:1828,1864`; reprodução [nao verificado]. Espera aval explícito para o instrumento, `app/docs/BACKLOG.md:989`. |
| 995 | sim | Filtro na emissão `app/ponto/services/cartorio.py:424,2076`, não provado na porta `app/chamados/models.py:1193`. Espera COBPARC/ordem da E4 e medida da impressão, `app/docs/BACKLOG.md:929,995`. |
| 1025 | não | Substituída e a própria v2 fechada, `app/docs/BACKLOG.md:1025,1027`. Fechar. |
| 1043 | parte | Save normal julga origem/destino `app/ponto/turnos.py:3265–3271,3290`, mais D-1 `app/ponto/signals.py:136–138`; quando não existe célula, a reabertura por `Max` continua cega `app/escala/services/fase_12x36.py:188`. Fechar por decisão `app/docs/BACKLOG.md:1043`. |
| 1066 | sim | Censo ainda depende só de reconciliar vínculo, hoje 08:33, `app/config/crons.py:690–693`. Fechar por decisão `app/docs/BACKLOG.md:1066`. |
| 1068 | sim | Cobertura por dia e reabertura por tripla exata `app/escala/services/fase_12x36.py:113,179`. Frota [nao verificado]. Fechar por decisão `app/docs/BACKLOG.md:1068`. |
| 1069 | sim | Lavra sobrescreve referência diária `app/escala/services/fase_12x36.py:91`. Fechar por decisão `app/docs/BACKLOG.md:1069`. |
| 1070 | sim | Janela arbitrária contra última lavra de anterior+atual `app/escala/services/propositor.py:416,493`, `app/ponto/management/commands/censo_fase_12x36.py:74`. Fechar por decisão `app/docs/BACKLOG.md:1070`. |
| 1071 | sim | Lê `colabs_de_desvio` da última lavra `app/chamados/services/fila_por_causa.py:184`. Fechar por decisão `app/docs/BACKLOG.md:1071`. |
| 1102 | parte | Dependência da cadeia segue `app/config/crons.py:1645,1657`; causa nomeada corrigida `app/pautas/services.py:469`; demais carimbos [nao verificado]. Fechar `app/docs/BACKLOG.md:1102`. |
| 1106 | não | Link usa `TELA_CALENDARIO`, `app/pautas/services.py:469`; selo `urls_core` `app/pautas/tests/test_pauta_do_dia.py:83,87`. Fechar `app/docs/BACKLOG.md:1106`. |
| 1107 | não | ISENTO-H10 implementado com horizonte `app/ponto/services/cartorio.py:576–577`, `app/docs/CORTES.md:165`, pouso `app/docs/BACKLOG.md:1097,1107`. Fechar. |
| 1119 | parte | Alimentação usa períodos do motor `app/ponto/calculador/alimentacao.py:5`, HE noturna por período `app/ponto/calculador/regras.py:923,928`. Espera corte para período e `!` motor `app/docs/BACKLOG.md:1119`; PAR compartilha grade/ata/espelho `app/docs/BACKLOG.md:3329`. |
| 1123 | sim | C5 aceita folga por outro vínculo cobrindo a data e compara `trabalha`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1557–1574`; exportada fora `:1571`. Fechar por decisão, `app/docs/BACKLOG.md:1123`. |
| 1141 | não | Vigia importa o mesmo predicado `app/chamados/services/vigia_fio.py:786`, definição `app/chamados/juizes.py:1767`. Fechar, `app/docs/BACKLOG.md:1141`. |
| 1153 | parte | Ainda há cálculo `prop_anc` `app/ponto/management/commands/censo_fase_12x36.py:204`, produtores `app/escala/services/fase_12x36.py:27`, `app/escala/services/fase_na_tela.py:50`. Equivalência dos quatro sítios [nao verificado]. Fechar por decisão, `app/docs/BACKLOG.md:1153`. |
| 1171 | sim | Teste planta a célula na preparação de outro colaborador, enquanto usa o desligado na emissão `app/chamados/tests/test_emissao_reata_orfa.py:37–45,67–75`. Fechar linha encerrada. Eventual reabertura é do DESLIGADO, `app/chamados/models.py:1034,1193`, `app/docs/BACKLOG.md:1171,2344`. Mutante [nao verificado]. |
| 1176 | parte | Leitores registram exceções, mas tela segue lista parcial `app/escala/services/cadastro_realidade.py:955–958,977–979`; painel lê `app/escala/views.py:526`. A saída simples é aviso de leitura incompleta se reaberta. Fechar por decisão `app/docs/BACKLOG.md:1176`. |
| 1184 | não | Ramo do calendário migrou ao D4 `app/colaboradores/services/calendario.py:709–714`. Commit histórico [nao verificado]. Fechar `app/docs/BACKLOG.md:1184`. |
| 1188 | parte | Trabalho hoje sem fim, sem batida/lavra, resulta `previsto` `app/ponto/status_dia.py:277,316`. Teste cobre hoje+sem previsto com batida `app/ponto/tests/test_e4cal_l1_d4_natureza.py:388,409,414`; teste do subramo exato [nao verificado]. Fechar por decisão `app/docs/BACKLOG.md:1188`. |

## 17/12 04:34 · sessao 838d4332efd5 · - · - · origem=Ronald (tmux)

Triagem das 20 linhas de `BACKLOG.md:1445` a `BACKLOG.md:1632` enviada ao agente principal. O147 requer sonda em horas da rubrica 8069. A conversão para reais e a quantidade de dias afetados ficaram [nao verificado]. Nenhuma candidata independente a obra nesse trecho. [app/docs/BACKLOG.md:1594] [app/folha/export.py:400]

## 17/12 04:28 · sessao 346ee1fcc88d · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: autorizar o ajuste do smoke de Chromium e rodar o RED-CERTO pelo Code | onde: app/folha/tests/test_retrato_folha_smoke_chromium.py:197

O diff está nos sete arquivos do brief. O smoke de Chromium também procura o `href` literal sem query string, tanto na medição quanto no controle que força uma nova fileira. O novo link do Retrato tem query string, então esses seletores deixam de encontrá-lo. A incompatibilidade foi identificada por leitura. A execução está [nao verificado]. [Smoke de Chromium](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_retrato_folha_smoke_chromium.py:197) · [Controle da medição](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_retrato_folha_smoke_chromium.py:215)

| Percurso | Mudança e leitores |
|---|---|
| Folha | O atalho leva empresa, mês e ano, inclusive com empresa vazia. O navegador atualiza o link quando os seletores mudam. Na volta, a view lê a query e preenche os três seletores. [Atalho e atualização](/home/ronald/wt-codex-ui-setas-classe-042002/app/templates/folha/index.html:17) · [Leitura da seleção](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/views.py:450) |
| Retrato | **Tela anterior** leva a competência e usa como origem o recorte da página inteira. A barra recebida por HTMX usa o mesmo contexto. PDF e Raio-X do Retrato também leem a query do recorte. O O48 confere a rota resolvida e a presença do atalho após a troca. [Contexto da barra](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/views_retrato.py:321) · [Atalho](/home/ronald/wt-codex-ui-setas-classe-042002/app/templates/folha/_retrato_barra.html:93) · [Inclusão HTMX](/home/ronald/wt-codex-ui-setas-classe-042002/app/templates/folha/_retrato_parcial.html:8) · [O48](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344) |
| Prévia e Raio-X | Os links usam o endereço da página pai pelo juiz existente e levam os filtros enviados ao fragmento. O `href` sai escapado. Quando o juiz não aceita a origem do fragmento, o padrão escolhido é a Folha. Exportar recebe os filtros na URL. Seu formulário abre com empresa vazia e competência atual. [Prévia](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/views.py:368) · [Raio-X](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/views.py:697) · [Formulário de Exportar](/home/ronald/wt-codex-ui-setas-classe-042002/app/templates/folha/exportar.html:26) |
| Fechamento | As duas setas de competência repassam o envelope recebido. A seta de volta continua consultando `destino_volta`, com o Painel de Gestão como padrão. [Setas de competência](/home/ronald/wt-codex-ui-setas-classe-042002/app/templates/ponto/fechamento.html:35) · [Juiz](/home/ronald/wt-codex-ui-setas-classe-042002/app/core/respostas.py:80) |

**RED e mutantes para o Code**

- **Folha**: retirar o envelope leva ao Painel. Ignorar os parâmetros recebidos perde a seleção. Retirar a atualização do `href` após a mudança mantém a competência anterior no teste de navegador. [Testes da Folha](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_volta_do_fechamento.py:97) [nao verificado]
- **Retrato**: restaurar o `href` puro leva ao Painel. Usar a URL do fragmento na troca devolve `parcial=1`. Remover ou deslocar **Tela anterior** quebra a verificação de presença na barra. [Testes do Retrato](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_volta_do_fechamento.py:154) · [Selo de presença](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:203) [nao verificado]
- **Prévia e Raio-X**: restaurar o `href` puro de cada fragmento perde o pai. Retirar `da_pagina_pai` faz a Prévia de Exportar voltar à Folha. Retirar `filtros_origem` devolve a competência antiga da URL pai. [Testes dos fragmentos](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_volta_do_fechamento.py:183) [nao verificado]
- **Troca de competência**: retirar o envelope de qualquer seta perde a origem nessa direção. O mesmo teste percorre o acesso direto antes e depois da troca e confere a origem externa contra o destino padrão. [Teste da troca e do padrão](/home/ronald/wt-codex-ui-setas-classe-042002/app/folha/tests/test_volta_do_fechamento.py:206) [nao verificado]

`git diff --check` e a compilação Python em memória passaram. Nas sondas isoladas, conferi empresa vazia, filtros com `&`, `+` e acentos, troca de competência nos dois sentidos, rejeição de origem `//externo.example` e perda do pai de Exportar ao retirar `da_pagina_pai`. O RED de base e a rodada com o diff pararam no import de `django.core`. A suíte, o navegador e os mutantes de integração ficam [nao verificado]. [Empacotamento dos filtros](/home/ronald/wt-codex-ui-setas-classe-042002/app/core/templatetags/nav_extras.py:60) · [Import que bloqueou a suíte](/home/ronald/wt-codex-ui-setas-classe-042002/app/manage.py:11) [nao verificado]

## 17/12 04:27 · sessao 4d47f2e97fac · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: barrar superusuário inativo nas duas portas e provar com RED | onde: app/colaboradores/mixins.py:326

**BLOQUEIA — permissão na origem.** J13 acrescentou as ações certas: `editar_escalas` como na edição de dia e `editar_ausencias` como na decisão de ausência. O aval segue aberto porque `tem_acao` libera o superusuário inativo, inclusive na repetição da permuta. Para usuário comum, o juiz delega a `get_all_permissions`. Nas três portas, `None` ou autor sem PK dá `ValueError`. Um `User` com ação pode atuar sem vínculo com colaborador. `app/docs/BACKLOG.md:2780`, `app/colaboradores/mixins.py:322`, `app/ponto/views.py:2160`, `app/ponto/views.py:3713`, `app/ponto/portas/carta_permuta.py:22`, `app/ponto/portas/carta_permuta.py:51`, `app/ponto/portas/celula.py:1129`, `app/ponto/tests/test_o10d_permuta_reciproca.py:98`

**Ordem e caminhos.** A recusa por permissão antecede as travas, a leitura da trilha e as escritas. A permuta devolve `recusada` e, se recebeu lista, inclui `{dias: 0, de: None, ate: None, texto: ...}`, compatível com os leitores. A decisão levanta `ValueError`. A troca pública barra `CartaPermuta`; o auxiliar privado aplica o par sem guarda própria e seu ramo de carta é alcançado pela permuta na cópia. O censo atribui as duas escritas de carta à mesma porta. `app/ponto/portas/celula.py:824`, `app/ponto/portas/celula.py:1135`, `app/ponto/portas/celula.py:1185`, `app/ponto/portas/celula.py:1224`, `app/ponto/portas/celula.py:1243`, `app/ponto/portas/carta_permuta.py:53`, `app/ponto/views.py:3744`, `app/core/tests/test_censo_escritas.py:361`

**Testes e campos.** Os positivos com uma só ação preservam as provas de trava, autoria e trilha. O superusuário da fixture deixa essas provas de autorização a cargo dos REDs, mas o R3 ainda exige a recusa por empresa e o teste de tenants ainda compara documento, status e trilha por schema. `registrar` grava `criado_por` e a carta pendente. `decidir` grava `status`, `decidido_por` e `decidido_em` e audita o antes/depois com autor e motivo. A permuta lê status e documento e usa `carta_modelo`, `permuta_id` e `cartas` na repetição. G01 lê `celulas`, `pedido_id` e o ID propagado às trilhas filhas. `app/ponto/tests/test_carta_permuta.py:27`, `app/ponto/tests/test_o10d_permuta_reciproca.py:214`, `app/ponto/tests/test_o10d_permuta_reciproca.py:442`, `app/tenants/test_isolamento.py:50`, `app/ponto/portas/carta_permuta.py:26`, `app/ponto/portas/carta_permuta.py:67`, `app/ponto/portas/celula.py:1171`, `app/ponto/portas/celula.py:1185`

**FILA**

1. `registrar` aceita usuário inativo com PK e grava documento, carta pendente e trilha. Encontrei chamadas só em testes na cópia. A tela é fatia 2 e dano em produção fica [nao verificado]. `app/ponto/portas/carta_permuta.py:18`, `app/ponto/tests/test_carta_permuta.py:21`, `app/docs/BACKLOG.md:3355`
2. O recorte relata 1.253 testes OK. **a/d** caem nos mesmos dois REDs da permuta, **b** nos dois subcasos da decisão e **c** no positivo e em um subcaso. A causa exata de cada morte e o vínculo da execução com o hash ficam [nao verificado]. O RED da decisão verifica estado final e ausência de trilha, sem capturar SQL. O selo da permuta observa só a primeira trava por tabela. `x_red.txt:1`, `app/ponto/tests/test_carta_permuta.py:52`, `app/ponto/tests/test_o10d_permuta_reciproca.py:181`, `app/ponto/tests/test_o10d_permuta_reciproca.py:608`
3. A docstring agora acerta `pedido_id` opcional. Ainda generaliza a recusa em `barrados`, que depende de lista e não cobre os `ValueError` de entrada. No pós-commit, o cartório ainda pode reler o relógio. `app/ponto/portas/celula.py:1106`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1243`, `app/ponto/portas/celula.py:536`, `app/ponto/services/cartorio.py:2405`

## 17/12 04:27 · sessao 99b9f1f4660e · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, mutantes e suíte, depois Opus verificar | onde: app/core/tests/test_setas_voltar_origem.py:45

- **Histórico.** Corrigi o include e a seta aponta para **Exportar**. O componente compartilhado renderiza o link. `app/templates/folha/historico_exportacoes.html:4`, `app/templates/core/_voltar.html:6`
- **Inteligência.** O alerta e a tabela levam a URL de origem com os filtros. A tabela codifica o envelope para a URL e aplica `escapejs`. A seta do Detalhe usa a tag existente, que consulta o juiz de destino. `app/templates/inteligencia/index.html:62`, `app/templates/inteligencia/index.html:315`, `app/templates/colaboradores/detalhe.html:9`, `app/core/templatetags/nav_extras.py:42`
- **Holerite.** O botão PDF recebe a origem da lista, da busca ou da célula. Os fragmentos usam a página pai e adotam a lista do DP quando o cabeçalho não fornece uma origem válida. O visualizador consulta `destino_volta` e usa **Meus holerites** como padrão do titular e **Holerites do DP** como padrão do gestor. A âncora conserva a classe e aparece no modo app. A rota atual da lista renderiza a matriz, por isso o teste da lista antiga renderiza seu template diretamente. `app/templates/holerite/lista_dp.html:67`, `app/templates/holerite/_busca_resultado.html:9`, `app/templates/holerite/_busca_resultado.html:29`, `app/templates/holerite/_celula_lista.html:11`, `app/templates/holerite/_celula_lista.html:148`, `app/templates/core/_btn_pdf.html:35`, `app/core/respostas.py:80`, `app/holerite/views.py:90`, `app/holerite/views.py:1338`, `app/templates/holerite/ver.html:56`, `app/core/tests/test_setas_voltar_origem.py:165`

**RED e mutantes**

| Caso | Mutante e falha esperada |
|---|---|
| Histórico e selo de includes | Restaurar `_voltar.html` faz o GET falhar na renderização e o selo apontar o arquivo ausente. Suprimir a acusação do selo faz falhar a prova com o include inexistente. `app/core/tests/test_setas_voltar_origem.py:45`, `app/core/tests/test_setas_voltar_origem.py:99` |
| Inteligência | Restaurar `next=inteligencia` em cada link faz a volta cair no Painel. Retirar a codificação do envelope na tabela perde os filtros. Aceitar a origem externa troca indevidamente o destino esperado do Detalhe. `app/core/tests/test_setas_voltar_origem.py:104` |
| Idas do DP | Restaurar o `url` simples em cada um dos três links perde a origem. Usar a URL do fragmento em vez da página pai faz a busca parcial e a célula devolverem o endpoint do fragmento. `app/core/tests/test_setas_voltar_origem.py:165`, `app/core/tests/test_setas_voltar_origem.py:172`, `app/core/tests/test_setas_voltar_origem.py:183` |
| Visualizador | Fixar **Meus holerites** quebra o padrão do gestor. Ignorar o juiz perde a origem explícita do titular no app. Ocultar a âncora no app quebra a asserção do botão. `app/core/tests/test_setas_voltar_origem.py:190`, `app/core/tests/test_setas_voltar_origem.py:195` |

Os dois selos existentes de navegação passaram. Em memória, a varredura acusou o include antigo e o include de prova, a expressão JavaScript perdeu os filtros na base e no mutante sem codificação, e a view isolada rejeitou a origem externa e distinguiu os padrões do gestor e do titular. `app/core/tests/test_selo_volta_ao_contexto.py:330`, `app/core/tests/test_selo_volta_ao_contexto.py:412`, `app/templates/folha/historico_exportacoes.html:4`, `app/templates/inteligencia/index.html:315`, `app/holerite/views.py:1341`

A suíte nova e seus mutantes nas rotas reais seguem **[nao verificado]**. A execução exige banco de teste, vedado nesta cópia, e o ambiente não disponibilizou Django nem Node. `app/core/tests/test_setas_voltar_origem.py:10`, `app/core/tests/test_setas_voltar_origem.py:70`, `app/core/tests/test_setas_voltar_origem.py:139`

## 17/12 04:27 · sessao c3a41ac27f7d · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e certificar o RED | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:4

Os dois invalidadores consultam `empresas_com_competencia_guardada` para cada competência cadastrada com mensal candidato. A guarda usa `colaborador__empresa_id` lido do mensal. Em `invalidar_fechamento`, a consulta fica dentro do savepoint e a mesma seleção alimenta `somente_leitura` e a escrita. Os updates avançam `atualizado_em` nas linhas invalidadas. [app/ponto/services/fechamento.py:1954](/home/ronald/wt-codex-previsto-zerado-sem-guarda-042200/app/ponto/services/fechamento.py:1954) · `app/ponto/services/fechamento.py:1995`

**RED-CERTO.** Com ORM e sinais simulados em memória, a base falhou em quatro dos oito testes. A candidata passou nos oito, e cada um dos 13 mutantes provocou falha. Na base, B conservou o previsto, a leitura retornou `(0, 0)` em vez de `(0, 1)`, e os mensais dos casos de transferência e revogação ficaram protegidos. A execução com Django parou na importação de `django.contrib`. A suíte Django e a certificação pelo Code e pelo Opus ficam [nao verificado]. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:4`, `:71`, `:85`, `:101`, `:115`

| Teste | Mutantes que fizeram o teste falhar em memória | [nao verificado]
|---|---|
| `post_save` de A e B · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:71` | Vetar pelo dict no previsto preserva B. Retirar a guarda do previsto invalida A. |
| Derivado de setembro · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:78` | Retirar a guarda do fechamento invalida setembro. Proteger pelo TXT sem chave também veta outubro e muda a contagem. |
| Leitura e escrita de A e B · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:85` | Vetar pelo dict conta zero em B. Retirar a guarda ou contar a protegida só em leitura conta um em A. |
| Transferência · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101` | Vetar pelo dict em qualquer escritor preserva a linha transferida. Consultar a empresa da instância antiga no fechamento mantém o veto de A. |
| TXT revogado · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:115` | Vetar pelo dict em qualquer escritor ou aceitar TXT revogado preserva o carimbo. Consultar o juiz sem carimbo candidato em qualquer escritor falha na segunda chamada. |
| TXT fora do dict · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137` | Aceitar TXT vigente como guarda sem chave, em qualquer escritor, preserva outubro. |
| Chave movida para outubro · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:151`, `:160` | Fixar setembro ou retirar a guarda no escritor correspondente invalida outubro. Aceitar TXT sem chave preserva setembro. |

**Consultas adicionais, por leitura do código.** `invalidar_previsto` faz uma pré-seleção por chamada quando o dict tem chaves. `invalidar_fechamento` faz uma pré-seleção por competência do fato com chave. Cada candidato acrescenta quatro `SELECT`s do juiz sem registro de TXT ou cinco com registro, inclusive revogado. No fechamento, a competência liberada ainda executa o `COUNT` ou `UPDATE` antes pulado. A medição SQL fica [nao verificado]. `app/ponto/services/fechamento.py:1827`, `:1965`, `:1995` · `app/folha/export.py:700` · `app/folha/models.py:203`

**Quem consome a mudança.** O sinal da escala chama o invalidador do previsto. Frota de células, ausências, justificativas e a view de aprovação em lote chamam o do derivado. A prontidão da folha lê `previsto_em`, a listagem de projeções vencidas e a ausência sem fim leem `derivado_em`, e o retrato da folha lê `atualizado_em`. A REGEN lê os três carimbos. `app/escala/signals.py:146` · `app/ponto/portas/celula.py:129` · `app/ponto/services/ausencia.py:185`, `:233` · `app/ponto/services/justificativa.py:242` · `app/ponto/views.py:1884` · `app/folha/export.py:1176` · `app/ponto/services/fechamento.py:2052` · `app/folha/retrato_folha.py:1429` · `app/ponto/portas/regen_exportada.py:173`

## 17/12 04:20 · sessao 8f37ba2b1b23 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: achado | proximo: continuar e usar o juiz por empresa nos dois invalidadores | onde: app/ponto/services/fechamento.py:1958

### 1. Decisão pela lei viva

**DECIDIDO PELA LEI L-113 e LEI-AKITA 1, 4–6 — continuar | contestavel.** O laço disparou porque os laudos apontaram o mesmo arquivo e a contagem subiu de 0 para 1. A lei manda corrigir o bug provado na fonte, consultar a autoridade existente e começar pelo RED. O Backlog põe a guarda na porta e exige selo com mutante. O corte K6 define a entrega pela tripla empresa, mês e ano, com TXT vigente. A L-113 rege o caminho fora da guarda. Cabe ao Code conferir e registrar a decisão antes de abrir a volta 7. `x_3_laudo_c4.md:1` · `x_1_laudo_c6.md:1` · `CLAUDE.md:11` · `CLAUDE.md:19` · `CLAUDE.md:212` · `app/docs/BACKLOG.md:1530` · `app/docs/CORTES.md:434` · `app/docs/LEIS.md:161`

### 2. Empresa do mensal e transferência

Vale **a empresa do cadastro atual do colaborador**. O mensal é único por `(colaborador, mês, ano)` e a montagem normal do TXT seleciona pela empresa atual desse colaborador. O recálculo e a invalidação mensal na porta de célula usam `empresas_com_competencia_guardada`, que exige chave cadastrada e delega ao K6 a vigência do TXT da empresa. A escrita da **célula em si** tem outra pergunta, respondida pelo K9, que também considera holerite publicado da própria pessoa. `app/ponto/models.py:409` · `app/ponto/models.py:489` · `app/folha/export.py:830` · `app/ponto/services/fechamento.py:745` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1867` · `app/ponto/portas/celula.py:128` · `app/ponto/management/commands/gerar_celulas.py:182` · `app/folha/export.py:729`

Numa transferência A→B já gravada, o mesmo mensal passa a ser julgado pela guarda de B. Para a mesma competência cadastrada, se apenas A tem TXT vigente, o juiz libera. Se B tem TXT vigente, veta. O TXT antigo segue registrado em A. Para um fato retroativo, até a competência pode mudar se o corte de B for diferente. Se a empresa muda durante o recálculo, a escrita é pulada com `empresa_alterada`. A frota mensal hoje agrupa pela instância recebida, que pode ser anterior à transferência. Transferências na sonda [nao verificado]. `app/colaboradores/views.py:1491` · `app/folha/models.py:75` · `app/ponto/services/dia_pago.py:748` · `app/ponto/services/fechamento.py:1106` · `app/ponto/portas/celula.py:124` · `app/ponto/portas/celula.py:622`

### 3. Sonda de 09/2026

**3 de 607 linhas mudam de veto**, todas da empresa 1. As outras 604 continuam protegidas. Das três liberadas, **2** têm `previsto_em` preenchido e **0** têm `derivado_em` preenchido. São candidatas pelos filtros dos respectivos invalidadores. Execução e efeito em produção [nao verificado]. Contagens do recorte fornecido de `sonda.py`, linha da fonte [nao verificado]. `app/ponto/services/fechamento.py:1875` · `app/ponto/services/fechamento.py:1957` · `app/ponto/services/fechamento.py:2004`

### 4. Custo no `post_save`

A volta 6 faz **1 `UPDATE`** no invalidador a cada chamada do sinal. Para a seleção proposta abaixo, com a única chave atual, o custo adicional deduzido do código é **+1 `SELECT`** se faltar mensal candidato, **+5** se houver candidato sem registro de TXT e **+6** se houver registro, inclusive revogado. A pré-seleção custa um `SELECT`. Por empresa e competência consultadas, o juiz faz três `EXISTS` de marcos e o K6 faz uma leitura do TXT, mais uma para anotar a vigência quando a lista vem preenchida. Com o cadastro de chaves vazio, são **+0**. Contagem executada e latência [nao verificado]. `app/escala/signals.py:137` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1786` · `app/ponto/services/fechamento.py:1824` · `app/ponto/services/fechamento.py:1842` · `app/folha/export.py:700` · `app/folha/models.py:203`

As catracas inspecionadas deixam o `save` de escala fora da captura. Uma mede batida, chamado e reconciliação. A outra conta `SELECT` de `CelulaDia` no gerador. Efeito na suíte inteira [nao verificado]. Qualquer aumento de teto exige justificativa escrita ao lado do número pelo C8. `app/ponto/tests/test_selo_chokepoint_escrita.py:325` · `app/ponto/tests/test_selo_chokepoint_escrita.py:343` · `app/ponto/tests/test_selo_chokepoint_escrita.py:380` · `app/escala/tests/test_gerador_lote.py:19` · `PLANO_PISCADA.md:8`

### 5. Mínimo da volta 7

- **`invalidar_previsto`.** Em `:1957`, selecione numa consulta os pares exatos cadastrados que já têm `previsto_em`, trazendo `(mes, ano, colaborador__empresa_id)`. Em `:1958`, substitua a exclusão por chave pela decisão de `empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_id,))`. No `UPDATE`, admita as linhas fora das chaves e as liberadas no par e empresa consultados. Grave `previsto_em=None` e avance `atualizado_em` no mesmo `UPDATE`. `app/ponto/services/fechamento.py:1867` · `app/ponto/services/fechamento.py:1957` · `app/ponto/services/fechamento.py:1961`
- **`invalidar_fechamento` e frota.** Em `:1998`, releia o colaborador com `select_related('empresa')` e use essa instância para obter as competências do fato. Mova o veto de `:2001` para dentro do savepoint de `:2003` e consulte o mesmo juiz com o ID da empresa relida. A seleção liberada alimenta tanto `count()` quanto `update()`. Na frota, agrupe com o cadastro relido e delegue a decisão ao invalidador, retirando o pré-veto de `celula.py:128`. Proteção contra entrega concorrente entre consulta e escrita [nao verificado]. `app/ponto/services/fechamento.py:1992` · `app/ponto/services/fechamento.py:1998` · `app/ponto/services/fechamento.py:2003` · `app/ponto/services/fechamento.py:1102` · `app/ponto/portas/celula.py:124`
- **RED.** Na mesma competência cadastrada, crie dois mensais com os dois carimbos e TXT vigente só em A. Pelo `post_save` real, A conserva previsto e toque, B perde previsto e avança o toque. Para derivado, rode `somente_leitura` antes da escrita. Exija **A=0 e B=1** nos dois modos, os três carimbos intactos após a leitura e só o derivado e o toque de B alterados após a escrita. Cubra transferência A→B com instância antiga, TXT revogado sem substituta e o controle com TXT vigente fora do cadastro de chaves. Preserve o caso que move a chave para outubro. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:24` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:44` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:68` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81` · `app/folha/export.py:703`
- **Mutantes.** Trocar o juiz por presença no dict em cada escritor deve falhar em B. Retirar a guarda deve falhar em A. Fixar setembro deve falhar com a chave em outubro. Contar a protegida só no modo leitura deve falhar na paridade. Aceitar TXT revogado deve falhar no caso de revogação. Usar a empresa antiga deve falhar na transferência. A morte dos mutantes na volta 7 [nao verificado]. `app/ponto/services/fechamento.py:1958` · `app/ponto/services/fechamento.py:2001` · `app/ponto/services/fechamento.py:2006` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81` · `app/folha/export.py:703`

Os três blobs locais do diff conferem com os índices do anexo. O vínculo da cópia com o hash do commit inteiro [nao verificado]. `x_2_diff.patch:2` [nao verificado]

## 17/12 04:20 · sessao 5e48b9686f70 · - · - · origem=Ronald (tmux)

**Continuar a volta 7 pelos dois invalidadores**, com `empresas_com_competencia_guardada`. O mesmo `onde:` com a contagem de bloqueios de 0 para 1 aciona o rito de leitura. A origem, o juiz único e a cura do bug no caminho já são exigidos. O contrato da obra determina guarda na porta, escritor único e RED com mutante. [CLAUDE.md:11](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/CLAUDE.md:11) · [CLAUDE.md:212](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/CLAUDE.md:212) · [app/docs/BACKLOG.md:1530](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/docs/BACKLOG.md:1530)

A L-113 vale fora da guarda. O corte K6 define entrega pelo TXT vigente da empresa e competência. O juiz da guarda combina esse predicado com a chave. A cura mais restritiva é escolhida entre as que satisfazem o contrato. [app/docs/LEIS.md:110](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/docs/LEIS.md:110) · [app/docs/LEIS.md:161](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/docs/LEIS.md:161) · [app/docs/CORTES.md:434](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/docs/CORTES.md:434) · [app/ponto/services/fechamento.py:1867](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:1867)

O recálculo e a porta de frota consultam a empresa do cadastro carregado. O mensal tem identidade colaborador/mês/ano. Transferência anterior à carga faz a guarda seguir a empresa de destino. Se a empresa mudar entre a carga e a releitura protegida no recálculo, ele barra com `empresa_alterada`, caso exercitado pelo teste. [app/ponto/models.py:409](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/models.py:409) · [app/ponto/models.py:489](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/models.py:489) · [app/ponto/services/fechamento.py:767](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:767) · [app/ponto/services/fechamento.py:1084](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:1084) · [app/ponto/services/fechamento.py:1106](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:1106) · [app/ponto/portas/celula.py:126](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/portas/celula.py:126) · [app/ponto/tests/test_feriado_guarda_c11n.py:267](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/tests/test_feriado_guarda_c11n.py:267)

Pelo caminho direto do juiz, com a única chave atual e busca da empresa do colaborador, o custo estático é **5 SELECTs adicionais sem registros de TXT ou 6 com registros**. São um do cadastro, três dos demais marcos, um do TXT e, se houver registros, um para anotar a vigência. O teste do save de escala cobre o efeito funcional. A catraca de escrita examinada mede batida, chamado e reconciliação. Resultado da volta integrada `[nao verificado]`. [app/ponto/services/fechamento.py:39](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:39) · [app/ponto/services/fechamento.py:1819](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:1819) · [app/ponto/services/fechamento.py:1842](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/services/fechamento.py:1842) · [app/folha/export.py:700](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/folha/export.py:700) · [app/folha/models.py:203](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/folha/models.py:203) · [app/ponto/tests/test_nucleo_chokepoint_escala.py:42](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/tests/test_nucleo_chokepoint_escala.py:42) · [app/ponto/tests/test_selo_chokepoint_escrita.py:380](/home/ronald/codex_ws/5d1440ed7680ad17fca5ed042e86ae3fc7e92fae/app/ponto/tests/test_selo_chokepoint_escrita.py:380)

Os três blobs locais do diff coincidem com os índices de `x_2_diff.patch`. A associação ao commit inteiro `[nao verificado]`. [nao verificado]

## 17/12 04:19 · sessao 4f0498fa1c19 · - · - · origem=Ronald (tmux)

A volta 6 executa um `UPDATE` por chamada de `invalidar_previsto`, sem `SELECT`. O `post_save` passa somente `instance.colaborador_id`. Com a única chave atual, uma versão que primeiro leia a competência candidata e a empresa do mensal e então invoque `empresas_com_competencia_guardada` acrescenta **1 SELECT sem candidato, 5 sem registro TXT, 6 com registro TXT**. O juiz percorre `marcos_da_competencia`, que cobra 3 `EXISTS`, e o K6 cobra 1 `SELECT`, mais 1 quando há registros para anotar. `app/escala/signals.py:137` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1954` · `app/ponto/services/fechamento.py:1824` · `app/ponto/services/fechamento.py:1842` · `app/ponto/services/fechamento.py:1786` · `app/folha/export.py:700` · `app/folha/models.py:203`

Com o K6 alimentado como em `tarefa_do_dia` e seu resultado passado em `exportadas=` ao juiz da guarda, o orçamento estático cai para **+1/+2/+3 SELECTs** nos mesmos três casos. A latência e a contagem executada ficam [nao verificado]. `app/chamados/services/tarefa_do_dia.py:608` · `app/ponto/services/fechamento.py:1867` · `app/folha/export.py:694` · `app/folha/models.py:203`

Nos selos inspecionados, o chokepoint cria a escala fora da captura e mede batida, chamado e reconciliação. O gerador de lote conta somente `SELECT` de `CelulaDia`. O teste dos invalidadores cobra os carimbos, o toque e o retorno. Nenhum desses sela diretamente o custo novo do sinal. Efeito na suíte inteira [nao verificado]. C8 exige justificativa ao lado de qualquer teto que subir. `app/ponto/tests/test_selo_chokepoint_escrita.py:325` · `app/ponto/tests/test_selo_chokepoint_escrita.py:380` · `app/escala/tests/test_gerador_lote.py:19` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:50` · `PLANO_PISCADA.md:8`

Em `invalidar_fechamento`, a consulta à guarda deve ficar no savepoint por competência, antes da bifurcação `count()`/`update()`. A frota hoje consulta o mesmo juiz antes de delegar, então remover ali o `if` externo evita leitura duplicada e deixa a decisão na porta do mensal. `app/ponto/services/fechamento.py:1992` · `app/ponto/services/fechamento.py:2003` · `app/ponto/portas/celula.py:115`

## 17/12 04:18 · sessao 1b29a397134b · - · - · origem=Ronald (tmux)

O mensal segue `Colaborador.empresa_id` do cadastro. Seu identificador é `(colaborador, mês, ano)`. A seleção normal do TXT também filtra pela empresa atual do colaborador. `app/ponto/models.py:409` · `app/ponto/models.py:489` · `app/folha/export.py:830`

O juiz dos recálculos ordinários e da invalidação mensal da frota é `empresas_com_competencia_guardada`. Ele exige a chave cadastrada e usa K6 para o TXT vigente da tripla `(empresa, mês, ano)`. A guarda da escrita da célula chama K9, que combina K6 com holerite publicado da própria pessoa. `app/ponto/services/fechamento.py:745` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1867` · `app/ponto/portas/celula.py:128` · `app/ponto/management/commands/gerar_celulas.py:182` · `app/folha/export.py:729`

Numa transferência A→B já gravada, o mesmo mensal é avaliado pela guarda de B quando se usa o cadastro atual. Se apenas A tem TXT vigente, o juiz mensal libera B. Se apenas B tem TXT vigente, veta. O TXT de A continua registrado para A. A janela do fato retroativo também pode mudar conforme o corte de B. Uma troca detectada durante o recálculo causa `empresa_alterada` e pula a escrita. A frota usa a instância recebida, que pode vir de antes da transferência. A porta de edição de célula, por sua vez, relê o cadastro. Ocorrência desse cenário na sonda [nao verificado]. `app/colaboradores/views.py:1491` · `app/ponto/services/fechamento.py:1106` · `app/ponto/services/fechamento.py:1916` · `app/ponto/portas/celula.py:124` · `app/ponto/portas/celula.py:622` · `app/folha/models.py:75`

Com o juiz atual e uma empresa previamente resolvida, cada tripla consultada custa quatro `SELECT`s se faltar qualquer registro de TXT e cinco se houver algum registro, mesmo revogado. O caminho mais curto por `colaborador_ids` relê a empresa por chave, elevando a cinco ou seis. Uma pré-seleção dos mensais candidatos restringe o custo a uma consulta para os pares cadastrados mais quatro ou cinco por candidato. Isso é custo deduzido do código. Execução em banco [nao verificado]. `app/ponto/services/fechamento.py:1815` · `app/ponto/services/fechamento.py:1842` · `app/folha/export.py:700` · `app/folha/models.py:203`

## 17/12 04:15 · sessao e5e6cc50fb05 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: usar o juiz por empresa nos dois invalidadores e provar o caso com e sem TXT vigente | onde: app/ponto/services/fechamento.py:1958

## BLOQUEIO

**1. Os dois invalidadores introduzem uma segunda resposta para a guarda.** `empresas_com_competencia_guardada` exige a chave `(mês, ano)` e exportação vigente da empresa, consultada pelo K6. A c6 pula qualquer chave cadastrada, inclusive para uma empresa sem TXT vigente. A diferença é demonstrável na própria fixture: setembro está no dict, o único TXT criado é de outubro e os dois testes exigem preservar setembro. Na porta de célula de frota, o juiz pode liberar a chamada e `invalidar_fechamento` pode vetá-la pelo dict. O anexo não contém resultado por empresa em produção. Empresa atingida, quantidade de linhas e efeito observado em produção ficam **[nao verificado]**. `app/ponto/services/fechamento.py:1846`, `:1867`, `:1958`, `:2001` · `app/folha/export.py:700` · `app/ponto/portas/celula.py:128` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:36`, `:44`, `:47`, `:55`, `:61`

**Efeito possível.** Se a escala mudou e a linha ainda tem `previsto_em` e `minutos_previstos`, `prontidao` aceita os minutos gravados pelo simples preenchimento do carimbo. A lista de fechamento com empresa selecionada pode exibir horas previstas, percentual ou motivo de cegueira antigos. `simular_folha` também pode publicar o percentual e o motivo dos retidos quando lê o gravado. Se o veto conserva `derivado_em`, a projeção fica fora do contador de vencidas. A coluna de prontidão e o veredito de entrada no TXT são calculados por chamadas distintas. `app/folha/export.py:1176`, `:1181`, `:1210`, `:1226` · `app/ponto/services/fechamento_lista.py:77`, `:89`, `:104` · `app/templates/ponto/_fech_linha.html:5` · `app/folha/management/commands/simular_folha.py:74`, `:87` · `app/ponto/services/fechamento.py:2052`

## FILA

1. **Aprovação individual.** `aprovar` faz `save()` inteiro, regrava os dois carimbos carregados na instância e avança `atualizado_em` via `auto_now`. A view consulta a leitura do fechamento e as travas de aprovação, mas estas não vetam a escrita pela guarda. O caminho já constava na base e ficou fora do diff da obra. `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:483`, `:496` · `app/ponto/views.py:1504`, `:1529`, `:1539` · `x_2_laudo_c4.md:12`
2. **Reabertura da competência.** `reabrir_periodo` muda os mensais `aprovado` para `aberto` e avança `atualizado_em` sem consultar a guarda. O caminho já constava na base e ficou fora do diff da obra. `app/ponto/services/fechamento.py:1738`, `:1755` · `app/ponto/views.py:1564` · `x_2_laudo_c4.md:13`

## Censo dos carimbos

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `previsto_em` | Recálculo, pelos ramos `save` e `update`. `invalidar_previsto`, acionado pelo `post_save` da escala. Restauração se o campo vier nomeado. REGEN nominal e a aprovação individual acima. `app/ponto/services/fechamento.py:1332`, `:1345`, `:1370`, `:1414`, `:1642`, `:1672`, `:1696`, `:1961` · `app/escala/signals.py:137` | Prontidão, filtro do invalidador e conferência do valor anterior na REGEN. `app/folha/export.py:1176` · `app/ponto/services/fechamento.py:1957` · `app/ponto/portas/regen_exportada.py:158` |
| `derivado_em` | Os dois ramos do recálculo, `invalidar_fechamento`, restauração que zera por padrão e o `save` inteiro da aprovação. `app/ponto/services/fechamento.py:1369`, `:1415`, `:1607`, `:1685`, `:2010` | Filtro do invalidador, contador/listagem de vencidas, teto da ausência sem fim e snapshot da REGEN. `app/ponto/services/fechamento.py:2005`, `:2052` · `app/ponto/management/commands/projecoes_vencidas.py:64` · `app/ponto/services/ausencia.py:180` · `app/ponto/portas/regen_exportada.py:173` |
| `atualizado_em` | `auto_now` nos saves completos, além dos updates explícitos do recálculo, REGEN, restauração, reabertura da competência e dois invalidadores. `app/ponto/models.py:483` · `app/ponto/services/fechamento.py:1387`, `:1642`, `:1696`, `:1758`, `:1961`, `:2010` | Frescor do retrato, por `Max(atualizado_em)` contra `lavrado_em`, e REGEN, para fuso e snapshot. `app/folha/retrato_folha.py:1427` · `app/ponto/portas/regen_exportada.py:166`, `:173` |

A foto E4B lê os três campos concretos e o hash de `lavrar_dias_pagos` inclui `previsto_em` e `derivado_em`. A REGEN nominal já existia na base e **exige** a guarda sob trava antes de gravar `previsto_em` e `atualizado_em`. A restauração genérica já tem veto explícito por chave cadastrada. `app/chamados/services/foto_e4b.py:258`, `:301` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` · `app/ponto/portas/regen_exportada.py:146`, `:156`, `:177` · `app/ponto/services/fechamento.py:1638`, `:1675` · `x_2_laudo_c4.md:14`

## Integração e escopo

A conclusão da c4 sobre a remoção do setembro fixo continua valendo. O verde integral cai pelo veto mais amplo que o juiz por empresa. Nos deltas fornecidos, criação, edição e decisão de ausência continuam chegando ao mesmo invalidador por `_acordar_projecao`, inclusive quando a edição muda o estado. A rejeição de justificativa grava a própria justificativa. No recálculo, a main mudou o trecho que adquire a trava do mensal no ramo com aviso ao DP, depois da guarda por empresa. Nenhum desses deltas abre outro escritor dos carimbos. Os cinco blobs locais conferem com os índices dos anexos. O vínculo com o hash do commit inteiro fica **[nao verificado]**. `app/ponto/services/ausencia.py:233`, `:704`, `:777`, `:1137`, `:1285` · `app/ponto/services/justificativa.py:329` · `app/ponto/services/fechamento.py:1085`, `:1102`, `:1164` · `x_1_diff.patch:2` · `x_3_main_desde_a_c4.patch:2`

A 09/2026 inteira fica fora dos dois updates, inclusive o toque. A escrita diminui e o veto se amplia para empresas sem TXT vigente. Os trechos alterados só escrevem carimbos e usam o relógio que já estava nos updates da base. A competência do fato continua delegada, e a mudança não acrescenta trava explícita nem reaproveita `atualizado_em` como carimbo de derivação. Estado efetivo da 09 em produção **[nao verificado]**. `app/ponto/services/fechamento.py:39`, `:1918`, `:1957`, `:1998` · `app/ponto/models.py:457`, `:468`, `:483` · `x_1_diff.patch:5`

## Mordida dos testes [nao verificado]

| Teste | Resultado esperado ao retirar a cura | [nao verificado]
|---|---|
| `:55` | Falha porque o sinal zera `previsto_em` de setembro e move o toque. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:55` · `x_1_diff.patch:5` |
| `:61` | Falha porque setembro perde `derivado_em` e muda o toque. A seleção antiga também alcança duas linhas, contra a contagem esperada de uma. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:61` · `x_1_diff.patch:32` |
| `:68` | Passa na base. É o controle que exige invalidar a exportada sem chave no dict, com um toque para cada operação. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:68` · `x_1_diff.patch:5`, `:32` |
| `:82` e `:91` | Sem o filtro, falham pela perda dos carimbos de outubro. Com setembro fixo, falham já em setembro, que deveria ser invalidado. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81`, `:90` · `x_2_laudo_c4.md:5` |

O teste anterior da falta movida passou a usar outubro, novembro e dezembro e continua cobrando a preservação do mês intermediário. O RED fornecido registra 72 verdes na candidata e quatro mutantes mortos, com 2/2/1/2 falhas. Fiz conferência estática em leitura. A atribuição das falhas a cada teste na c6 e a suíte inteira da c6 ficam **[nao verificado]**. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403` · `x_5_red.txt:1`

**Mutante que falta para o bloqueio:** trocar o juiz por empresa por presença no dict. O selo precisa de duas empresas na mesma competência cadastrada, com TXT vigente em apenas uma, e deve exigir a invalidação dos dois carimbos só na outra. Falta também exercitar `somente_leitura` contra um mutante que conte a protegida, com a contagem igual à da escrita e os carimbos intactos na sonda. `app/ponto/services/fechamento.py:1867`, `:2001`, `:2006` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:24`, `:44`, `:61`, `:91`

## 17/12 04:14 · sessao 90bf939724b9 · UI-SETAS-CLASSE · censo · origem=Code

RESUMO: achado | proximo: decidir o pai de Ponto e devolver UI-09/10/11 ao dono da volta | onde: app/templates/base.html:244

## 1. Censo da cópia

**90 sítios em 89 templates**, contando 72 chamadas a include, 12 chamadas à tag `voltar` e 6 links em HTML à mão. O universo são os 284 arquivos HTML sob diretórios `templates/` de `app/`, todos em `app/templates/`. A contagem inclui declarações sem entrada encontrada e o include quebrado do Histórico. As duas chamadas condicionais do Fechamento contam como dois sítios. O número 79 é o registro da cópia de novembro. A identidade Git da cópia fornecida é `[nao verificado]`. `app/config/settings/base.py:71`, `app/templates/ponto/fechamento.html:6`, `app/templates/folha/historico_exportacoes.html:4`, `app/docs/BACKLOG.md:3363`

O recorte é o cabeçalho ou o primeiro bloco de ações da página. A seta de competência, “Tela anterior” do Retrato, os controles de etapa e as voltas depois do conteúdo ficam fora. O partial compartilhado conta nos sítios de chamada. O `detalhe_local.html` legado fora de `app/templates/` é fixture de teste. `app/templates/ponto/fechamento.html:35`, `app/templates/folha/_retrato_barra.html:95`, `app/templates/escala/wizard_tipo_escala.html:209`, `app/templates/ponto/historico_atestados.html:52`, `app/templates/holerite/busca_dp.html:7`, `app/templates/ferias/saldo.html:92`, `app/templates/ferias/solicitacoes.html:42`, `app/templates/holerite/confirmacao.html:37`, `app/templates/core/_voltar.html:6`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:27`

Na tabela, os caminhos da primeira e da quarta coluna são relativos a `app/templates/`, salvo quando começam por `app/`. **Include** é `core/_voltar.html`, salvo indicação. **Origem → padrão** descreve a seleção feita pelo juiz. O include compartilhado esconde o controle quando `request.GET.app` tem valor. As entradas são as que consegui localizar no código. `app/core/respostas.py:38`, `app/core/respostas.py:80`, `app/core/templatetags/nav_extras.py:41`, `app/templates/core/_voltar.html:6`

| Sítio | Destino de hoje | Forma | Entradas localizadas | Classe e motivo |
|---|---|---|---|---|
| `chamados/detalhe.html:11` | Origem → Central por perfil | Tag | `chamados/fio_colaborador.html:288`, `chamados/partials/tabela_chamados.html:46`, `chamados/partials/modal_fio.html:726` | Back, com padrão por perfil em `app/core/templatetags/url_perfil.py:13` |
| `chamados/detalhe_local.html:13` | Origem → Central por perfil | Tag | `chamados/partials/_busca_arquivados.html:43`, `chamados/partials/_meus_arquivados.html:29`, `chamados/partials/painel_chamado_turno.html:89`, `colaboradores/partials/_calendario_grade.html:115` | Back, entradas passam origem |
| `chamados/disputa_admin.html:6` | Fio do colaborador | HTML | `chamados/fio_colaborador.html:13` | Up, ficha dona das disputas |
| `chamados/fio_colaborador.html:11` | Origem → Central de gestão | Include | `chamados/painel_gestao.html:504`, `chamados/disputa_admin.html:6`, `chamados/regularizacao_painel.html:45` | Back pelo juiz na view, `app/chamados/views.py:689` |
| `chamados/form_abertura.html:7` | Central de gestão ou Meu Atendimento conforme `is_staff` | Include | `chamados/painel_gestao.html:17`, `chamados/meu_atendimento.html:48`, `chamados/partials/tabela_chamados.html:64`, `core/dashboard_colaborador.html:97`, `core/dashboard_colaborador_v2.html:82`, `core/dashboard2.html:137`, `ponto/partials/painel_justificativa.html:102`, `ponto/bater_ponto.html:167` e `:197`, `app/ponto/views.py:1588` | Up, Central fixa por perfil |
| `chamados/painel_gestao.html:13` | Origem → Central de gestão, se houver contexto | Tag | `base.html:173`, `core/_painel_card.html:45` e `:70`, `core/_d2_alertas.html:13`, `core/_copiloto.html:565`, `ponto/espelho.html:249`, `ponto/partials/painel_justificativa.html:80` | Back, aparece na entrada contextual |
| `colaboradores/admitir.html:12` | Colaboradores | Include | `colaboradores/lista.html:22` | Up, lista do cadastro |
| `colaboradores/beneficio_form.html:6` | Benefícios | Include | `colaboradores/beneficios_lista.html:10` | Up, lista do cadastro |
| `colaboradores/beneficio_lote.html:6` | Benefícios | Include | `colaboradores/beneficios_lista.html:9` | Up, lista do cadastro |
| `colaboradores/beneficios_colaborador.html:11` | Dashboard `/` | Include | `core/dashboard_colaborador.html:166`, `core/dashboard_colaborador_v2.html:104` | Up, painel com o cartão |
| `colaboradores/configuracao_va.html:4` | Configurações | Include | `core/config/hub.html:52` | Up, hub com a entrada |
| `colaboradores/conta_bancaria.html:6` | Edição do colaborador | Include | `colaboradores/editar.html:206`, `colaboradores/conta_bancaria_historico.html:11` | Up, cadastro dono da conta |
| `colaboradores/conta_bancaria_historico.html:11` | Conta bancária do colaborador | Include | `colaboradores/conta_bancaria.html:83` | Up, tela dona do histórico |
| `colaboradores/detalhe.html:9` | Origem → Painel Operacional | Tag | `inteligencia/index.html:61` e `:313`, `chamados/fio_colaborador.html:44`, `holerite/_celula_lista.html:148`, `relatorios/ranking_furos.html:69`, `ponto/partials/painel_fechamento.html:20`, `colaboradores/partials/painel_colaborador.html:147`, `colaboradores/partials/painel_vinculo.html:8` e `:53`, `folha/_retrato_o_que_fazer.html:73` | Back, depende da origem que chega |
| `colaboradores/editar.html:14` | Origem → Colaboradores | Tag | `colaboradores/partials/painel_colaborador.html:155`, `colaboradores/conta_bancaria.html:6`, `colaboradores/linhas_transporte.html:10` | Back, lista como padrão |
| `colaboradores/empresa_form.html:4` | Empresas | Include | `colaboradores/empresas.html:8` e `:42` | Up, lista do formulário |
| `colaboradores/empresas.html:4` | Configurações | Include | `base.html:229`, `colaboradores/empresa_form.html:4` e `:59` | Duvidoso, abre em Cadastros e a seta sobe para Configurações |
| `colaboradores/fila_solicitacoes_beneficio.html:4` | Benefícios | Include | `base.html:251`, `colaboradores/beneficios_lista.html:8` | Up, lista do mesmo benefício também abre a fila |
| `colaboradores/gestao_usuarios.html:4` | Configurações | Include | Rota em `app/colaboradores/urls.py:56`, menu de entrada `[nao verificado]` | Up aparente, pai clicável para esta rota `[nao verificado]` |
| `colaboradores/linhas_transporte.html:10` | Edição do colaborador | Include | Rota em `app/colaboradores/urls.py:78`, tela de entrada `[nao verificado]` | Up, cadastro do mesmo colaborador |
| `colaboradores/passe_livre.html:4` | Configurações | Include | `core/config/hub.html:14` | Up, hub com a entrada |
| `colaboradores/posto_form.html:8` | Postos | Include | `colaboradores/postos.html:26`, `colaboradores/partials/painel_posto.html:63` | Up, lista do cadastro |
| `colaboradores/praca_form.html:4` | Praças | Include | `colaboradores/pracas.html:8` e `:32` | Up, lista do cadastro |
| `colaboradores/pracas.html:4` | Configurações | Include | `base.html:230`, `colaboradores/praca_form.html:4` e `:42` | Duvidoso, abre em Cadastros e a seta sobe para Configurações |
| `colaboradores/solicitar_beneficio.html:4` | Dashboard | Include | Rota em `app/colaboradores/urls.py:74`, tela de entrada `[nao verificado]` | Up aparente, pai clicável `[nao verificado]` |
| `colaboradores/vincular.html:23` | Origem → Dashboard, se houver contexto | Tag | `base.html:163`, `colaboradores/partials/painel_colaborador.html:170` | Back, aparece na entrada contextual |
| `comunicados/console.html:5` | Central com `voltar=chamados`; destino interno fornecido; ou Configurações | HTML | `chamados/painel_gestao.html:97`, `base.html:253`, `app/colaboradores/views.py:2686` | Duvidoso como classe única, tem retorno contextual e padrão fixo na view em `app/comunicados/views.py:94` |
| `core/config/aplicacao_form.html:4` | Aplicações de convenção | Include | `core/config/aplicacoes.html:8` e `:97` | Up, lista do formulário |
| `core/config/aplicacoes.html:4` | Configurações | Include | `core/config/hub.html:44`, `core/config/aplicacao_form.html:4` e `:59` | Up, hub |
| `core/config/feriado_form.html:4` | Feriados | Include | `core/config/feriados.html:12` e `:38` | Up, lista do formulário |
| `core/config/feriados.html:4` | Configurações | Include | `core/config/hub.html:25`, `core/config/feriado_form.html:4` e `:49` | Up, hub |
| `core/config/parametros.html:4` | Configurações | Include | `core/config/hub.html:60` | Up, hub |
| `core/config/saude.html:4` | Configurações | Include | `core/config/hub.html:61` | Up, hub |
| `core/config/sindicato_form.html:5` | Sindicatos | Include | `core/config/sindicatos.html:8` e `:31` | Up, lista do formulário |
| `core/config/sindicatos.html:4` | Configurações | Include | `core/config/hub.html:33`, `core/config/sindicato_form.html:5` e `:122` | Up, hub |
| `core/config/usuarios_ad.html:4` | Configurações | Include | `core/config/hub.html:13` | Up, hub |
| `core/exclusao_dados.html:3` | Dashboard | Include | `base.html:397`, `base_app.html:152` | Up, saída fixa da página acessada pela casca |
| `core/glossario.html:5` | Dashboard | Include | `base.html:274`, `core/manual.html:352` | Up, saída fixa da Ajuda |
| `core/manual.html:4` | Dashboard | Include | `base.html:275` | Up, saída fixa da Ajuda |
| `core/painel_operacional.html:120` | Dashboard | HTML | Atalho do painel situacional em `app/colaboradores/views.py:2680`, retorno de `colaboradores/detalhe.html:9` | Up, atalho de entrada também aponta a volta para `/` |
| `core/painel_tv.html:98` | Dashboard `/` | HTML | `core/painel_operacional.html:140`, atalho direto em `app/colaboradores/views.py:2682` | Up plausível, saída para o painel com atalho direto. Pai imediato único `[nao verificado]` |
| `core/qrcode_empresa.html:4` | Configurações | Include | `core/config/hub.html:62` | Up, hub |
| `core/trocar_senha.html:7` | Dashboard | Include | `base.html:320`, `base_app.html:148` | Up, saída fixa da tela de conta |
| `escala/folga_calendarios_lista.html:4` | Configurações | Include | `core/config/hub.html:50`, `escala/folga_calendario_editar.html:67` | Up, hub |
| `escala/minha_escala.html:5` | Dashboard | Include | `core/dashboard_colaborador.html:64`, `core/dashboard_colaborador_v2.html:60`, `core/dashboard2.html:123` | Up, painel com o cartão |
| `escala/plano_folgas.html:4` | Configurações | Include | `core/config/hub.html:49` | Up, hub |
| `escala/tipos_lista.html:5` | Configurações | Include | `core/config/hub.html:45`, `escala/wizard_tipo_escala.html:6` | Up, hub |
| `escala/wizard_tipo_escala.html:6` | Escalas, na página cheia | Include | `escala/tipos_lista.html:55`, `:98`, `:100` e `:125` | Up, lista do formulário |
| `ferias/agendar.html:4` | Férias | Include | `ferias/saldo.html:47`, `ferias/_secao_colab.html:60` | Up para o módulo. O cancelamento específico volta ao saldo em `ferias/agendar.html:31` |
| `ferias/agendar_lote.html:7` | Origem → Férias | Tag | `ferias/cancelar_admin_massa.html:10` | Back implementado com padrão de módulo. O atalho irmão hoje cai no padrão |
| `ferias/cancelar_admin_massa.html:7` | Origem → Férias | Tag | `ferias/lista.html:8`, `ferias/agendar_lote.html:10` | Back implementado com padrão de módulo. O atalho irmão hoje cai no padrão |
| `ferias/criar_periodo.html:4` | Férias | Include | `ferias/saldo.html:10` e `:88`, `ferias/_secao_colab.html:6` | Up para o módulo. O cancelamento específico volta ao saldo em `ferias/criar_periodo.html:28` |
| `ferias/solicitar.html:4` | Férias | Include | Ligação com view ou tela de entrada `[nao verificado]` | Up aparente pelo destino; uso `[nao verificado]` |
| `folha/exportar.html:6` | Rubricas | Include | `ponto/fechamento.html:79` | Duvidoso, ida comprovada do Fechamento e saída para Rubricas |
| `folha/historico_exportacoes.html:4` | Sem destino resolvido | Include `_voltar.html` | `folha/exportar.html:59`, `app/folha/views.py:535` | Duvidoso, nome do include não resolve na cópia; o partial está em `core/_voltar.html:6` |
| `folha/index.html:5` | Origem → Dashboard | Tag | `base.html:255`, `folha/rubricas_quadro.html:4`, `folha/integracoes_lista.html:4`, `ponto/fechamento.html:8` na volta de `folha/index.html:38` | Back implementado, mas entrada normal do menu cai no padrão. Decisão VI-02 pendente |
| `folha/integracao_editar.html:6` | Integrações | Include | `folha/integracoes_lista.html:33` | Up, lista do formulário |
| `folha/integracao_nova.html:6` | Integrações | Include | `folha/integracoes_lista.html:11` | Up, lista do formulário |
| `folha/integracoes_lista.html:4` | Folha | Include | `folha/rubricas_quadro.html:11`, `folha/integracao_nova.html:6`, `folha/integracao_editar.html:6` | Up para o módulo |
| `folha/rubricas_quadro.html:4` | Folha | Include | `folha/index.html:135`, `folha/exportar.html:6` | Up para o módulo |
| `holerite/meus.html:4` | Dashboard | Include | `core/dashboard_colaborador.html:138`, `core/dashboard_colaborador_v2.html:100`, `core/exclusao_dados.html:13`, `holerite/ver.html:56` | Up, painel do colaborador |
| `holerite/upload.html:4` | Holerites do DP | Include | `holerite/lista_dp.html:11`, `holerite/_drawer_modo_avulso.html:11` pelo POST | Up, lista dona do envio |
| `holerite/ver.html:56` | Meus holerites | HTML | `holerite/meus.html:22`, `holerite/lista_dp.html:66`, `holerite/_busca_resultado.html:22`, `holerite/_celula_lista.html:145` | Back necessário para as entradas do DP. O destino atual só coincide com a entrada do titular |
| `inteligencia/index.html:3` | Dashboard | Include | `base.html:193` | Up aparente de tela principal. O erro UI-11 está nas saídas desta tela |
| `ponto/ausencias.html:33` | Origem → lista de Ausências, se houver contexto | Tag | `base.html:246`, `colaboradores/partials/_calendario_grade.html:104`, `ponto/lancar_ausencia.html:4`, `ponto/historico_atestados.html:52` | Back, a entrada de menu sem contexto fica sem seta |
| `ponto/batidas_offline_pendentes.html:12` | Dashboard | HTML | `base.html:248` | Duvidoso, Up pedido e pai de Ponto indefinido |
| `ponto/espelho_bloqueado.html:4` | Dashboard | Include | Tela de entrada `[nao verificado]` | Up aparente pelo destino; uso `[nao verificado]` |
| `ponto/fechamento.html:8` | Origem válida → Dashboard | Tag | `folha/index.html:38`, atalho situacional em `app/colaboradores/views.py:2684` | Back, ramo com contexto |
| `ponto/fechamento.html:10` | Dashboard, rótulo “Painel de Gestão” | Tag | `folha/_retrato_barra.html:95`, `folha/index.html:17`, links gerados em `app/folha/views.py:365` e `:679`, mudança de competência em `ponto/fechamento.html:35` e `:38` | Duvidoso como Up da entrada direta. Nos percursos comprovados é a queda indevida do Back |
| `ponto/importar_aej.html:4` | Configurações na declaração | Include | A rota dá HTTP 410 em `app/ponto/views.py:58` e `:65` | Up declarado em template fora da rota ativa |
| `ponto/justificativa_form.html:5` | Dashboard | Include | Porta do colaborador em `app/core/templatetags/url_perfil.py:20`, GET com pendência em `app/ponto/views.py:1586` | Up aparente, tela de origem clicável `[nao verificado]` |
| `ponto/lancar_ausencia.html:4` | Ausências | Include | `ponto/ausencias.html:45` | Up, lista do formulário |
| `ponto/materializar_saida_retroativa.html:7` | Fila de justificativas | Include | Rota em `app/ponto/urls.py:44` e render em `app/ponto/views.py:3387`, tela de entrada `[nao verificado]` | Up aparente para a fila |
| `ponto/regularizar_retorno.html:4` | Dashboard | Include | Rota em `app/ponto/urls.py:45` e render em `app/ponto/views.py:3498`, tela de entrada `[nao verificado]` | Duvidoso, vínculo com um pai de menu `[nao verificado]` |
| `ponto/submeter_ausencia.html:4` | Dashboard | Include | `core/dashboard_colaborador.html:109`, `core/dashboard_colaborador_v2.html:88` | Up, painel com o cartão |
| `relatorios/absenteismo.html:7` | Relatórios | Include | `relatorios/index.html:163` | Up, hub |
| `relatorios/afastados.html:7` | Relatórios | Include | `relatorios/index.html:193` | Up, hub |
| `relatorios/atestados.html:7` | Relatórios | Include | `relatorios/index.html:173`, `relatorios/atestados_lote.html:5` | Up, hub |
| `relatorios/atestados_lote.html:6` | Atestados acumulados | Include | `relatorios/atestados.html:12` | Up, relatório dono do lote |
| `relatorios/beneficios_consolidado.html:9` | Relatórios | Include | Rota em `app/relatorios/urls.py:19`, tela de entrada `[nao verificado]` | Up aparente para o hub |
| `relatorios/builder.html:6` | Relatórios | Include | `relatorios/index.html:215` | Up, hub |
| `relatorios/espelho_lote.html:6` | Relatórios | Include | `relatorios/index.html:134`, `relatorios/_lote_espelho_progresso.html:86`, redirecionamento em `app/relatorios/urls.py:40` | Up, hub |
| `relatorios/espelho_lote_job.html:14` | Relatórios | Include | `relatorios/espelho_lote.html:17`, estado do lote em `app/relatorios/views.py:1352` | Up para o módulo. O retorno ao formulário é outro controle em `relatorios/_lote_espelho_progresso.html:86` |
| `relatorios/espelho_pdf_avulso.html:7` | Relatórios | Include | Rota em `app/relatorios/urls.py:29`, tela de entrada `[nao verificado]` | Up aparente para o hub |
| `relatorios/extrato_parcial.html:8` | Relatórios | Include | `relatorios/index.html:203` | Up, hub |
| `relatorios/ferias_vencendo.html:7` | Relatórios | Include | `relatorios/index.html:183` | Up, hub |
| `relatorios/furos.html:4` | Relatórios | Include | `relatorios/index.html:102`, `ponto/fechamento.html:81` | Up, relatório tem entrada pelo hub |
| `relatorios/historico_chamados.html:8` | Relatórios | Include | `relatorios/index.html:225` | Up, hub |
| `relatorios/horas_mes.html:8` | Relatórios | Include | `relatorios/index.html:143` | Up, hub |
| `relatorios/inconsistencias.html:7` | `/relatorios/` | Include | `relatorios/index.html:153` | Up, hub |

## 2. Quais mudam

| Tela afetada | Percurso que falha na cópia |
|---|---|
| **Fechamento antigo — UI-09/10** | **Retrato → Tela anterior → Fechamento → Painel.** O `href` do Retrato chega sem origem. **Folha sem empresa selecionada → Fechamento → Painel.** O `href` puro continua ativo nesse ramo. Com empresa selecionada, a seta já chega a `/folha/`, mas perde empresa, mês e ano selecionados. Prévia e Raio-X também emitem links para o Fechamento com competência e empresa, sem origem. Trocar a competência dentro do Fechamento também descarta o contexto recebido. `app/docs/BACKLOG.md:3361`, `app/templates/folha/_retrato_barra.html:95`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:33`, `app/templates/folha/index.html:74`, `app/folha/views.py:440`, `app/folha/views.py:365`, `app/folha/views.py:679`, `app/templates/ponto/fechamento.html:6`, `app/templates/ponto/fechamento.html:35` |
| **Detalhe do colaborador — UI-11** | **Inteligência → Ver perfil ou link do resultado tabular → Detalhe → Painel Operacional.** Ambos passam `next=inteligencia`. O juiz rejeita o nome solto e a tag usa o padrão do Detalhe. A correção é na ida e vale para os dois links. `app/docs/BACKLOG.md:3361`, `app/templates/inteligencia/index.html:61`, `app/templates/inteligencia/index.html:313`, `app/core/respostas.py:51`, `app/core/respostas.py:80`, `app/templates/colaboradores/detalhe.html:9` |
| **Visualizador de holerite** | **Holerites do DP → visualizador → Meus holerites de quem está operando.** A busca e a célula também abrem o visualizador. O acesso admite gestor com `ver_folha`, mas `Meus` consulta o cadastro do próprio usuário ou redireciona ao Dashboard se ele não tiver cadastro. O percurso **Meus → visualizador → Meus** já dá o destino esperado para o titular. `app/templates/holerite/lista_dp.html:66`, `app/templates/holerite/_busca_resultado.html:22`, `app/templates/holerite/_celula_lista.html:145`, `app/templates/holerite/ver.html:56`, `app/holerite/views.py:1216`, `app/holerite/views.py:1234` |
| **Histórico de exportações** | **Exportar → Histórico de exportações → falha de render antes de haver seta.** A view renderiza o template, que pede `_voltar.html`. O arquivo disponível

[truncado em 20000 de 32967 caracteres]

## 17/12 04:14 · sessao 03b71e36bd5d · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar ajuste do fixture de isolamento e rodar RED-CERTO no Code | onde: app/tenants/test_isolamento.py:52

As duas portas conferem a permissão antes da primeira escrita. `permutar_plantoes` exige `editar_escalas` antes de consultar a trilha, inclusive na repetição, e devolve `recusada` com o motivo em `barrados`. `carta_permuta.decidir` exige `editar_ausencias` e recusa com `ValueError`. A docstring da permuta registra `pedido_id` como opcional. `app/ponto/portas/celula.py:1111`, `app/ponto/portas/celula.py:1136`, `app/ponto/portas/celula.py:1245`, `app/ponto/portas/carta_permuta.py:53`

**Pendência para a suíte.** O `self.admin` herdado era apenas `is_staff` e recebeu `is_superuser` no fixture compartilhado pelos dois arquivos autorizados. O teste de isolamento, fora desse recorte, também cria seu autor apenas com `is_staff`. Pela regra nova, a chamada desse teste a `decidir` deve receber `ValueError`. A execução desse teste fica [nao verificado]. `app/ponto/tests/test_o10b_editar_dia_troca.py:74`, `app/ponto/tests/test_o10d_permuta_reciproca.py:55`, `app/tenants/test_isolamento.py:52`, `app/tenants/test_isolamento.py:59`, `app/colaboradores/mixins.py:322`

**Catracas.** O import local segue o molde de `he.py`. A checagem de bolha e as duas regras de direção A16 passaram sem banco. `CLASSIFICAR` reproduziu o registro publicado e `CartaPermuta` segue registrada na mesma porta. `app/ponto/portas/he.py:191`, `app/core/tests/test_selo_bolha_nao_importa.py:27`, `app/core/tests/test_contract_direcao_a16.py:112`, `app/core/tests/test_contract_direcao_a16.py:123`, `app/core/tests/test_medida_turno_do_par.py:634`, `app/core/portas.py:484`

Os testes cobrem a recusa antes da trilha, o estado de células, cartas e auditoria, a recusa na repetição e os dois caminhos autorizados com uma única ação RBAC. As funções das portas reproduziram os REDs da base e os efeitos dos quatro mutantes com dublês em memória. A suíte Django e a morte dos mutantes nela ficam [nao verificado], para o Code e o opus verificador. `app/ponto/tests/test_o10d_permuta_reciproca.py:181`, `app/ponto/tests/test_o10d_permuta_reciproca.py:204`, `app/ponto/tests/test_o10d_permuta_reciproca.py:214`, `app/ponto/tests/test_carta_permuta.py:27`, `app/ponto/tests/test_carta_permuta.py:52`

### Mutantes independentes

Cada diff passou em `git apply --check` contra a candidata. Os quatro alteram o tamanho do arquivo. `app/ponto/portas/celula.py:1136`, `app/ponto/portas/carta_permuta.py:53`, `app/ponto/portas/celula.py:1210`

**A · −141 bytes.** A primeira chamada sem ação retorna `permutada`. `app/ponto/tests/test_o10d_permuta_reciproca.py:181`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1133,6 +1133,4 @@
     _locais = []
     try:
-        if not tem_acao(autor, 'editar_escalas'):
-            raise _PermutaRecusada('permuta: o autor precisa da permissao editar_escalas')
         with transaction.atomic():
             if colab_a is None or colab_b is None or colab_a.pk == colab_b.pk:
```

**B · −140 bytes.** O autor sem ação aprova a carta e a chamada deixa de levantar `ValueError`. `app/ponto/tests/test_carta_permuta.py:52`

```diff
--- a/app/ponto/portas/carta_permuta.py
+++ b/app/ponto/portas/carta_permuta.py
@@ -51,6 +51,4 @@
     if not getattr(autor, 'pk', None):
         raise ValueError('carta da permuta: autor obrigatorio')
-    if not tem_acao(autor, 'editar_ausencias'):
-        raise ValueError('carta da permuta: o autor precisa da permissao editar_ausencias')
     motivo = (motivo or '').strip()
     if not motivo:
```

**C · −2 bytes.** O autor com apenas `editar_escalas` aprova a carta. `app/ponto/tests/test_carta_permuta.py:54`

```diff
--- a/app/ponto/portas/carta_permuta.py
+++ b/app/ponto/portas/carta_permuta.py
@@ -51,5 +51,5 @@
     if not getattr(autor, 'pk', None):
         raise ValueError('carta da permuta: autor obrigatorio')
-    if not tem_acao(autor, 'editar_ausencias'):
+    if not tem_acao(autor, 'editar_escalas'):
         raise ValueError('carta da permuta: o autor precisa da permissao editar_ausencias')
     motivo = (motivo or '').strip()
```

**D · +8 bytes.** A repetição sem ação retorna `igual`. `app/ponto/tests/test_o10d_permuta_reciproca.py:204`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1133,6 +1133,4 @@
     _locais = []
     try:
-        if not tem_acao(autor, 'editar_escalas'):
-            raise _PermutaRecusada('permuta: o autor precisa da permissao editar_escalas')
         with transaction.atomic():
             if colab_a is None or colab_b is None or colab_a.pk == colab_b.pk:
@@ -1209,4 +1207,6 @@
                             raise _PermutaRecusada(None)
                         return 'igual'
+            if not tem_acao(autor, 'editar_escalas'):
+                raise _PermutaRecusada('permuta: o autor precisa da permissao editar_escalas')
             _emp = _empresa_do_colab(colab_a.pk)
             if _emp is None or _emp != _empresa_do_colab(colab_b.pk):
```

## 17/12 04:13 · sessao bb5a38df5a0b · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte com PostgreSQL, medir 148/224 e aplicar os mutantes pendentes | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:526

A rodada ampliada passou **224 testes sem banco**. Os mutantes em memória de 7a a 7f falharam pelas asserções de negócio. O selo do vigia também detectou a volta do filtro cru no JSON. O recorte de 19.011 testes, o SQL real dos dois tetos e a mordida dos mutantes com banco ficam **[nao verificado]**. `app/chamados/tests/test_cef_c3_sem_banco.py:104` `app/chamados/tests/test_e4b_c6_memoria.py:148` `app/chamados/tests/test_raiz_disputa_costura.py:129` `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:108` `app/ponto/tests/test_atela_pergunta_sem_par.py:623` `app/ponto/tests/test_dia_batida_c1.py:56` `app/core/tests/test_selo_leitores_de_desligamento.py:183`

### Causas e curas

| Causa | Tipo | Cura |
|---|---|---|
| 1 | Produto | `criar` voltou a abrir savepoint para isolar o veto da transação do chamador. `app/chamados/models.py:1168` |
| 2 | Produto | A captura externa da anuência abrange a escrita e o push, registra a exceção e devolve a mensagem neutra. `app/ponto/services/triagem_batida.py:330` `app/ponto/services/triagem_batida.py:394` |
| 3a | Produto | A decisão final da ressuscitação relê a tranca em consulta fria depois de C → D → Ch → P. O caso com C herdado cobra zero compensações e carimbos preservados. `app/chamados/models.py:1723` `app/chamados/models.py:1747` `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:288` |
| 3b | Teste | A retirada da aquisição inicial de C devolveu a âncora única ao mutante do relógio. A transformação AST compilou. A mordida temporal fica [nao verificado]. `app/chamados/models.py:1723` `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:89` |
| 4a | Produto | O núcleo trava D abertas e Ch vivos. A borda de emissão procura estoque e, quando o encontra, cobre o fecho antes da escrita. O cadastro confirmado sob C é compartilhado no ato, com Empresa e situação. `app/chamados/services/disputa_emissao.py:539` `app/chamados/services/disputa_emissao.py:654` `app/chamados/services/trava_do_colaborador.py:103` `app/chamados/services/trava_do_colaborador.py:145` |
| 4b | Teste | Os A3 mantêm as ablações originais. O núcleo estreito deixa a cobertura da D fechada e do Ch anterior a cargo das duas portas de declaração. A mordida dos dois A3 fica [nao verificado]. `app/chamados/services/declaracao_texto.py:359` `app/chamados/services/declaracao_texto.py:689` `app/chamados/tests/test_e1_fila.py:209` `app/chamados/tests/test_e1_fila.py:450` |
| 4c | Teste | O cenário semeia D aberta, exige C antes do `FOR UPDATE` de D e confirma a atualização do motivo na mesma disputa. `app/chamados/tests/test_e1_volta2.py:169` |
| 5a | Teste | A relavra nomeia o dono de P e o dono de D, confirma ambos na releitura e consulta o juiz para os dois. Os dois sentidos de divergência estão cobertos. `app/chamados/services/relavra_via.py:228` `app/chamados/services/relavra_via.py:249` `app/chamados/tests/test_desligado_porta_do_chamado.py:165` |
| 5b | Produto | O filtro do histórico no JSON vem de `esta_desligado`, aplicado a `valor_depois`. `app/chamados/services/trilha_reabertura.py:57` |
| 6a | Teste | As fixtures nascem antes da ablação. Validação e relavra exigem `ColaboradorNaoTravado` e evidência SQL de P sem C. `app/chamados/tests/test_e1_v5_ordem_trava.py:264` `app/chamados/tests/test_e1_v5_ordem_trava.py:283` |
| 6b | Teste | A emissão exige zero perguntas e zero chamado do dia. O C2 também é exercitado com uma órfã criada enquanto o cadastro estava ativo. `app/chamados/tests/test_emissao_reata_orfa.py:70` |
| 6c | Teste | O encerrado nasce com cadastro ativo. O emissor recebe a instância antiga após o desligamento no banco e deve devolver `(None, False)`, preservando estado e via. `app/chamados/tests/test_selo_dedup_premissa_viva.py:128` |
| 7a | Teste | O CEF recebe o veredito ativo no namespace e usa rótulos serializáveis nos subtestes. `app/chamados/tests/test_cef_c3_sem_banco.py:51` `app/chamados/tests/test_cef_c3_sem_banco.py:124` |
| 7b | Teste | O dublê de `fio` exporta a exceção que a ação real importa. O teste continua exigindo uma pauta. `app/chamados/tests/test_e4b_classe_e_memoria.py:339` `app/chamados/tests/test_e4b_c6_memoria.py:157` |
| 7c | Teste | O dublê entrega o veredito ativo. A prova mantém o mesmo PK, as FKs nulas e a trilha de recusa. `app/chamados/tests/test_raiz_disputa_costura.py:129` |
| 7d | Teste | O POST isolado recebe a trava, a fronteira transacional e o veredito ativo. Os três subcasos continuam conferindo a cobrança escolhida ou o 400 por ambiguidade. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:129` |
| 7e | Teste | O repasse em memória recebe o veredito ativo, a classe de recusa e a tupla de retorno de `abrir`. As duas origens seguem na comparação. `app/ponto/tests/test_atela_pergunta_sem_par.py:635` |
| 7f | Teste | O aviso isolado recebe a trava e o veredito ativo. O caso continua exigindo 07h e 30 minutos no turno anterior. `app/ponto/tests/test_dia_batida_c1.py:56` |
| 8a | Teste | O mutante retira `UniversoMudouSobATrava` da tupla capturada. O selo em memória passou. A integração das três portas com banco fica [nao verificado]. `app/chamados/tests/test_e1_fila_v2_2_recusa.py:167` `app/chamados/tests/test_e1_fila_v2_2_integracao.py:298` |
| 8b | Teste | O gancho normaliza o primeiro argumento para um conjunto de PKs e exige o dono esperado na primeira aquisição. `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:143` |
| 8c | Teste | O mutante escreve o estado diretamente, expondo o cenário desligado ao bypass real. `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:250` |

O fecho de emissão inclui a D fechada pela FK de P e inclui o Ch anterior pelo destino de P ou pelo pai de D. A borda toma C, relê o fecho, trava D → Ch → P, confirma o conjunto e só então entra na agregação e na geração. Se o ato já trouxe C, um dono descoberto fora da cobertura provoca a recusa de universo. `app/chamados/services/disputa_emissao.py:668` `app/chamados/services/disputa_emissao.py:710` `app/chamados/services/disputa_emissao.py:1007` `app/chamados/services/disputa_emissao.py:1055`

A transação da API começa no POST que pode escrever. A do aviso começa no ramo que chegou à cobrança. O executor de vínculo ficou com um único decorador `atomic`. Toquei dois arquivos adicionais ao brief. A fábrica compartilha a leitura do cadastro entre emissão e geração. O selo em memória de ressuscitação recebeu o dublê da consulta fria. `app/api/views.py:1929` `app/ponto/services/triagem_batida.py:450` `app/colaboradores/services/vinculo.py:178` `app/chamados/services/fabrica_da_celula.py:160` `app/chamados/tests/test_e4_expand.py:105`

### Consultas de `registrar_batida`

O anexo informa excessos de 19 e 32 sobre os tetos, portanto **167 antes para 1 furo** e **256 antes para 3 furos**. Os tetos seguem **148 e 224**. A tabela conta as consultas por entrada de cada ramo. A quantidade de entradas por origem e o total depois da cura nos dois cenários ficam [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:277` `app/ponto/tests/test_selo_chokepoint_escrita.py:291` `app/ponto/tests/test_selo_chokepoint_escrita.py:501`

| Origem | Antes | Depois, pelo código |
|---|---|---|
| Emissão sem estoque | Três fases de fecho, três `SELECT`s por rodada em cada fase. Com duas rodadas por fase, **18 `SELECT`s simples**, além das travas. Dois pares de savepoint quando aninhada. | **1 `SELECT` de existência** com C herdado, **2** se C for adquirido ali. Uma consulta de trava por classe C, D e Ch, e um par de savepoint quando aninhada. `app/chamados/services/disputa_emissao.py:539` `app/chamados/services/disputa_emissao.py:654` `app/chamados/services/disputa_emissao.py:1055` |
| C2 sem candidato a renascer | Duas fases do fecho de donos. Com duas rodadas por fase, **12 `SELECT`s simples**, além da trava C e da leitura do cadastro. | **0 `SELECT`s de fecho**. Mantém a trava C e o dedup sob C. Se a borda ainda precisar adquirir C e a chave admitir encerrado, faz **1 busca prévia** de candidato. `app/chamados/reconciliador.py:1100` `app/chamados/models.py:999` |
| Cadastro no agregado, pai, nascimento de P e costura | **1 `SELECT` com Empresa** por entrada de guarda ou entrega do dono. | **1 carga por dono no ato**, em lote quando vários donos são pedidos juntos. Os passos seguintes sob a mesma aquisição usam essa carga. `app/chamados/services/trava_do_colaborador.py:103` `app/chamados/services/disputa_emissao.py:724` `app/chamados/models.py:3509` `app/chamados/services/fio.py:1047` |
| Emissão com estoque e repasse | Fecho nas três fases e travas por classe. | A emissão faz a sondagem e mantém as três fases quando encontra estoque. O repasse mantém as confirmações de C/D/Ch/P. `app/chamados/services/disputa_emissao.py:668` `app/chamados/services/disputa_emissao.py:1055` `app/chamados/services/disputa_emissao.py:1128` |
| Relavra e ressuscitação, quando alcançadas | Relavra lia o cadastro por dono. Ressuscitação fazia uma aquisição antecipada de C e tinha dois blocos transacionais. | Relavra mantém a foto e a releitura de P, com **1 carga em lote** dos donos ainda ausentes. Ressuscitação toma a trava completa em um bloco e consulta a tranca fria. O SQL do C6 depende das perguntas que restarem. `app/chamados/services/relavra_via.py:223` `app/chamados/models.py:1719` `app/chamados/models.py:1747` |

### Mutantes

- **1 e 2.** Em `criar`, trocar `@transaction.atomic` por `@transaction.atomic(savepoint=False)`. Na anuência, remover o `except Exception:` com o log e a mensagem, e desindentar todo o corpo do `try`, incluindo `push_supervisao`. `app/chamados/models.py:1168` `app/ponto/services/triagem_batida.py:330` `app/ponto/services/triagem_batida.py:394`
- **3a e 3b.** Remover `with tranca_da_consulta([]):` e desindentar `_relido = set(self._universo_da_ressuscitacao()[0])`. Para o relógio, mover `from django.utils import timezone as _tz_r` e `_agora_r = _tz_r.now()` para imediatamente antes da trava completa. `app/chamados/models.py:1747` `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:89`
- **4a.** Trocar o corpo de `_trava_da_emissao` por `_trava_do_repasse(colaborador, ())` para repor o fecho incondicional. Em outro mutante, trocar `memo = _DONOS_DO_ATO.get()` por `memo = None` dentro de `donos_relidos_sob_a_trava` para repor a leitura por entrada. A mordida isolada de cada um nos tetos fica [nao verificado]. `app/chamados/services/disputa_emissao.py:668` `app/chamados/services/trava_do_colaborador.py:103`
- **4b e 4c.** Trocar `_trava_do_ato(colab, ch)` por `None` em cada declaração. Para o teste da D aberta, mover o bloco `if _cids:` da catraca para depois do laço que trava as disputas e antes de `pks = _pks(...)`. `app/chamados/services/declaracao_texto.py:359` `app/chamados/services/declaracao_texto.py:689` `app/chamados/models.py:3308`
- **5a e 5b.** Na relavra, trocar `any(esta_desligado(dono) for dono in donos.values())` por `esta_desligado(donos[cid])` e, em outra execução, por `esta_desligado(donos[dono_disputa])`. Cada variante alcançou o C6 no caso errado em memória. Para o vigia, remover `esta_desligado(filtro=True, relacao='valor_depois')` e juntar `valor_depois__situacao='desligado'` a `acao='editar'`. A catraca detectou a troca. `app/chamados/services/relavra_via.py:250` `app/chamados/services/trilha_reabertura.py:57`
- **6a a 6c.** Na porta alvo, trocar o argumento C de `trava_na_ordem` por `None` e calar o atalho `trava_do_colaborador`, como faz o helper do teste. Em `_nascer`, apagar o `if dono_desligado_sob_trava(...)` e seu retorno. Em `ChamadoColaborador.abrir`, apagar o `if recusa_nascimento(...)` e seu `return None, False`. `app/chamados/tests/test_e1_v5_ordem_trava.py:55` `app/chamados/models.py:3509` `app/chamados/models.py:1015`
- **7a a 7c.** No merge, trocar `ctx[k].get('id') == v['id']` por `True` ou `ctx[k] = {**ctx[k], **v}` por `ctx[k] = v`. Na ação de detalhe, trocar a chamada `transicionar_com_pauta(...)` por `None`. No reuso, inserir `if upd: ex.save(update_fields=upd)` logo após `preparar_celula_da_costura(ex, celula, upd)`. As variantes falharam em memória. `app/chamados/tests/test_cef_c3_sem_banco.py:29` `app/chamados/services/acoes_chamado.py:302` `app/chamados/models.py:3630`
- **7d a 7f.** Trocar `dia_do_fato(chamado) == dia` por `(chamado.contexto_json or {}).get('data_turno') == dia.isoformat()`. Trocar `origem_marco=origem_marco` por `origem_marco='nominal'`. Trocar `dia = dia_do_turno_da_batida(colaborador, tentativa=(agora_local, tipo))` por `dia = agora_local.date()`. As três variantes falharam em memória. `app/ponto/services/justificativa.py:29` `app/chamados/services/disputa_emissao.py:904` `app/ponto/services/triagem_batida.py:412`
- **8a a 8c.** Trocar `except (UniversoMudouSobATrava, RepasseDeDesligado) as exc:` por `except RepasseDeDesligado as exc:`. Trocar `if veta_absorcao_vigente and DecisaoPergunta.absorcao_vigente(p):` por `if False:`. Trocar `if not ch._renascer_por_premissa_viva():` por `if not ChamadoColaborador.objects.filter(pk=ch.pk).update(status_local='em_analise', via_encerramento='', resolvido_em=None):`. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:302` `app/chamados/services/disputa_emissao.py:1617` `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:250`

_3591 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
