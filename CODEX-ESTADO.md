# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 17:13** · publicado em **11/12/2026 17:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 17:13 · sessao 0ef81f25f8c0 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar se cabe na origem | onde: x_aval.txt:2
O10	16	18	33	36	nao-medido	OBRA	`pedido_sem_par` na saída raspada: 16 colabs e 17 dias em 10, 18 colabs e 19 dias em 11, 33 distintos e 36 dias no total. O total supera o corte de x_aval.txt:2. A saída registra `sem_txt` 16/18 e 0200 mensal zerado. Erro em TXT já entregue [nao verificado] (app/folha/models.py:86). O10 consta em app/docs/GRADE-MESTRA.md:204. Comentário inicial de O10.py [nao verificado].

## 11/12 17:13 · sessao 669753a9e715 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A c61 está na cópia, com o diff, os mutantes e a mensagem de commit em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1). [nao verificado]

- As ausências passaram a usar o usuário da fixture do próprio alias. O FAIL do feriado também era de fixture. O vínculo precisava declarar folga no feriado. [Ausências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:163) · [Feriado](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:680)
- O reconciliador agora propaga a falha já identificada no pai, preservando sua origem nos dois eventos pendentes. [Reconciliação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/chamados/reconciliador.py:1220)
- `TipoEscala.save()` valida a unicidade no banco da gravação. Zero modelos herdam esse save. O novo RED grava o mesmo PK e código em dois aliases. O mutante restaura a consulta pelo manager padrão e faz o segundo save falhar. [Validação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/escala/models.py:807) · [RED](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:130)

Passaram 74 testes sem banco, a compilação em memória e `git diff --check`. As 290 asserções existentes foram preservadas. O recorte PostgreSQL e a reaplicação dos cinco mutantes na pista ficam com o Code [nao verificado]. [Conferência](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:29) [nao verificado]

## 11/12 17:12 · sessao f74f2dd5bbb2 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir os valores nos TXT entregues de 10 e 11/2026 | onde: app/folha/models.py:86
JV1-MERGE-FILA	0	0	0	0	nao-medido	OBRA	ID em app/docs/BACKLOG.md:2774. Raspado traz 0/0 em cada competência e 0 na união. Script da sonda [nao verificado]. Dinheiro exportado [nao verificado], então o requisito de SAIDA-SIMPLES do x_aval.txt:2 fica pendente.

## 11/12 17:11 · sessao fb7592f015f4 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os valores exportados dos 5 dias | onde: app/docs/GRADE-MESTRA.md:60
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao-medido	OBRA	Saída fornecida: `10 sem_dono_na_lista 1 4`, `11 sem_dono_na_lista 1 1`, `10+11 1 5`. Os `ERROR` registram divergência e o cálculo segue até o retorno (app/chamados/services/materializacao.py:606, app/chamados/services/materializacao.py:611, app/core/observ.py:79). Ausência de dinheiro errado exportado [nao verificado]. Aplica-se o «senão» do corte (x_aval.txt:2). Comentário da primeira linha do script [nao verificado].

## 11/12 17:10 · sessao 259c57b56841 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir o adicional noturno exportado nas CCTs sem faixa | onde: app/folha/export.py:461
JANELA-DO-NOTURNO-CRAVADA	0	0	0	0	nao-medido	OBRA	Saída raspada de 10 e 11 com `0 0` em cada mês e `10+11 0 0` no total. Dinheiro exportado errado [nao verificado]. Pelo corte de x_aval.txt:2, falta comprovar a condição financeira para SAIDA-SIMPLES.

## 11/12 17:06 · sessao 286947b9d124 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta (3) do aval | onde: app/docs/BACKLOG.md:1688
INTERVALO-DECLARADO	70	82	82–152	340	nao-medido	OBRA	saída fornecida:3 e saída fornecida:5 registram 157 + 183 dias com saída ausente e retorno batido, recorte de app/docs/BACKLOG.md:1688. O mínimo de 82 colabs já supera o corte de x_aval.txt:2. Total distinto exato, comentário da primeira linha do script e dinheiro errado efetivamente exportado [nao verificado].

## 11/12 17:06 · sessao 9c4f12755c00 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: devolver ACONTECE a VIVA para as 3 perguntas do ENTRADA-DE-OBRA e sondar MEDIR | onde: app/ponto/services/cartorio.py:1513

NAO-ACONTECE=32 | ACONTECE=20 | MEDIR=10 | total=62. Linhas conferidas na cópia. Hash Git [nao verificado]. bin/codex_pergunta.sh:34

```tsv
id	veredito	prova	sonda_se_medir
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	ACONTECE	app/escala/utils.py:1332 mantém folga com falta aprovada. app/ponto/services/cartorio.py:1472 e :1513 ainda forçam nunca_bateu nesse ramo antes do horizonte 11/2026 (:306).	-
HE100-SEM-PREVISTO-SOZINHA	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:1655 zera a HE no caso da janela. A exceção de feriado elegível está em :1651. app/ponto/services/espelho.py:753 publica a pendência.	-
ESMERIL-EXIGE-MEMOS-NO-TRY	ACONTECE	app/ponto/services/esmeril_espelho.py:174 exige memos dentro do try. :178 engole a exceção e omite A1/A6.	-
H12H06-SEPARA-E-CRONTAB	MEDIR	app/ponto/management/commands/rederivar_minutos_h06_comp11.py:196 entrega o comando B. Execução na base [nao verificado].	11/2026: ler ponto_ausencia.minutos e identidade por PK da LISTA. Igual ao alvo limpa o registro, valor antigo comprova passivo, identidade alterada exige revisão.
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	ACONTECE	app/config/crons_duracao.json:78 traz 5.188 s. app/config/crons.py:219 e :266 dão 87 min para 78 min de janela. bin/crons.sh:27 recusa no check.	-
ODOMETRO-DE-REGRAS	NAO-ACONTECE	app/docs/BACKLOG.md:962. Dinheiro é predicado textual do controle de tamanho e duplicidade das instruções internas.	-
ADR-0003-CELULA-TRES-NATUREZAS	NAO-ACONTECE	app/docs/ADR/0003-celula-tres-naturezas.md:20 e :31 documentam fato, referência viva e fotografia do exportado. O selo é obra futura em :125.	-
CONTENCAO-QUE-MORDE-V2	NAO-ACONTECE	app/docs/BACKLOG.md:1023. TXT é o contrato de execução e revisão dos agentes.	-
CODS-ORFAO14H-SEM-GATILHO	NAO-ACONTECE	app/config/crons.py:367 aciona o vigia e app/ponto/services/vigia_de_hora.py:173 e :183 reavaliam marcos vencidos. A renomeação pendente é de teste.	-
CODEX-LICOES	NAO-ACONTECE	app/docs/BACKLOG.md:1113. Tokens são da leitura do Codex e TXT é o contrato de lições.	-
CODEX-RETORNO-0511	NAO-ACONTECE	app/docs/BACKLOG.md:1204. Tokens medem o uso semanal da leitura automática.	-
GATE-EXPORT-10	MEDIR	app/folha/views.py:136 exige a porta. app/folha/porta_export.py:723 inclui HE quando a trava está ligada. Situação da 10 [nao verificado].	10/2026 emp2–4: TXT vigente e último MetricaSnapshot. Vigente encerra o gate. Sem TXT, detalhe.he_pendente_trava=true com dias confirma trava, zero afasta HE, sem carimbo é inconclusivo.
FILA-FORA-DO-BLOCO-QUE-O-HOOK-LE	NAO-ACONTECE	bin/gerar_backlog.py:119 e app/docs/BACKLOG.md:1247. Export está no ID usado como exemplo de linha de fila. Falta é a guarda do gerador.	-
~~PROVA-DOMINIO~~	NAO-ACONTECE	app/docs/BACKLOG.md:1268 registra o cancelamento do comparativo com recibos antigos. Domínio identifica a fonte do comparativo.	-
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	ACONTECE	bin/regua.sh:167 e bin/pre-push.sh:186 chamam a suíte do core. O teste de autenticação em mensageria/nucleo/tests/test_api_perguntar.py:50 segue fora das duas portas.	-
O237	NAO-ACONTECE	bin/r5_idempotencia_frota.sh:16 e app/docs/BACKLOG.md:1373. Folha é objeto de simulação. Falta é o selo que exige a porta única da sombra.	-
O242	NAO-ACONTECE	bin/tests/test_furo_encadeado_ao_cartorio.sh:18 e app/docs/BACKLOG.md:1378. Domínio aparece no nome de um elo. Dinheiro é a nota de escopo do selo da corrente.	-
O212	NAO-ACONTECE	bin/sombra_incremental.sh:33 e :68. A FK ausente quebra a réplica de ensaio. Senha remete ao contexto de conexão da cópia.	-
O42	NAO-ACONTECE	bin/fabricante_alvo.py:105, :135 e :259 aplicam seleção e ordem. bin/pre-push.sh:186 passa a credencial por arquivo de ambiente.	-
O64	NAO-ACONTECE	app/docs/BACKLOG.md:1530 e app/folha/export.py:1439. O achado é a paridade do contador de inconsistências. Dinheiro aparece no contexto do apply.	-
O75	ACONTECE	app/ponto/management/commands/diff_reclassificar_partido.py:90 fixa 10 campos. HE100 noturna e DSR ficam de fora do DIFF.	-
O79	ACONTECE	app/ponto/services/espelho.py:369 e :1326 usam a mesma lista para furo apurado e falta no recorte sem lavratura parcial. app/docs/LEIS.md:120 registra cobertura parcial.	-
O132	NAO-ACONTECE	bin/crons_duracao.py:43 e :75 tratam amostras de cron. Dinheiro aparece na nota de escopo em app/docs/BACKLOG.md:1569.	-
O165	NAO-ACONTECE	app/docs/PROMPTS.md:860 registra o censo da separação de auth. TXT é a lista de sítios usada no censo em app/docs/BACKLOG.md:1603.	-
O187	NAO-ACONTECE	bin/gerar_mapa_juizes.py:38 e app/docs/BACKLOG.md:1626. Fechamento nomeia os campos inventariados no mapa de leitores.	-
O196	ACONTECE	app/ponto/management/commands/recalcular_fechamento.py:57 fotografa só FechamentoMensal. app/ponto/services/fechamento.py:1425 também grava DiaPago.	-
PORTAO-FATURAMENTO-RESTO	ACONTECE	bin/gerar_estado.py:420 publica os placares existentes. bin/placar_code.sh:187 ainda deixa foto × vivo à parte, sem o quadro N/15 de app/docs/LEIS.md:141.	-
O285	ACONTECE	bin/simular_folha.sh:73 força --recalcular na sombra. app/folha/management/commands/simular_folha.py:123 grava e :130 oferece leitura.	-
O293	ACONTECE	app/folha/porta_export.py:798 separa as falhas. :817 grava a soma e :819 monta o detalhe sem as duas parcelas.	-
O294	MEDIR	app/folha/models.py:86 e app/folha/services/vigia_txt.py:253 permitem comparar. Reincidência e autoria do episódio original [nao verificado].	11/2026 emp4: ExportacaoDominio.conteudo vigente × TXT do FechamentoMensal. 0270→0243 reproduz a classe, igual limpa só o recorte, sem TXT é inconclusivo.
O299	NAO-ACONTECE	bin/gerar_backlog_topo.py:31 rotula obras. Dinheiro está no contexto da nota de escopo em app/docs/BACKLOG.md:1770.	-
O301	NAO-ACONTECE	app/ponto/tests/test_o280_bateria_da_lei.py:1114 confere o catálogo de testes. Dinheiro está na nota de escopo em app/docs/BACKLOG.md:1772.	-
O302	NAO-ACONTECE	bin/suite.sh:895 executa testes. Dinheiro está na nota de escopo da identificação dos containers de teste em app/docs/BACKLOG.md:1773.	-
O303	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:3062, :3204 e :3526 carimbam períodos fechados. Segurança nomeia o invariante do teste em app/docs/BACKLOG.md:1774.	-
CITACAO-POR-LINHA-DERIVA	NAO-ACONTECE	app/core/configuracao_efeito.py:88 e app/docs/BACKLOG.md:1793. Fechamento exemplifica trecho localizado por citação de código.	-
TRAVA-FILA1-STRING-E-TRUTHY	NAO-ACONTECE	bin/gerar_avais.py:60 ordena avais. Export é parte do ID de exemplo e falta é a guarda de tipo em app/docs/BACKLOG.md:1811.	-
CELULA-DE-ESTADO-TEM-FORMA	NAO-ACONTECE	bin/hook_stop_fila1.py:427 lê o backlog. Fechamento é estado da obra e falta refere-se ao selo de formato em app/docs/BACKLOG.md:1812.	-
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	ACONTECE	bin/snapshot_relavratura_10_2026.py:31 e bin/restore_relavratura_10_2026.py:81 omitem os quatro carimbos gravados em app/ponto/services/fechamento.py:1411.	-
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	MEDIR	app/core/services/aplicacao_convencao.py:120 admite gravar ativo. app/core/regua_cct.py:354 e :363 ignoram a aplicação fora de CCT. Cadastro vigente [nao verificado].	11/2026: core_aplicacaoconvencao.ativo com empresa.regime_trabalhista≠cct e sindicato vigente. >0 confirma cadastro ativo ignorado, 0 limpa o recorte.
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	MEDIR	app/core/regua_cct.py:182 e app/ponto/models.py:416 mostram a régua e as horas apuradas. Comparação com prática e pagamento [nao verificado].	10/2026: por grupo, CelulaDia.ata e FechamentoMensal.horas_noturnas × horas pagas e devidas pela régua confirmada. Devido maior confirma diferença, igualdade afasta, sem pago é inconclusivo.
BREAKER-COSMETICO-DISPARA-SEM-CONTADOR	NAO-ACONTECE	app/core/service_class.py:70 limita rotas cosméticas com 503. HE era o contexto da investigação, e falta é a contagem desses disparos.	-
CODEX-BANCO-DIRETO	ACONTECE	bin/codex_pergunta.sh:877 usa envelope e :883 raspa o resultado. bin/sonda_leitura.sh:42 usa papel leitor comum. Falta a via direta com papel dedicado.	-
HJ-INGESTAO-0511	MEDIR	app/chamados/services/tarefa_do_dia.py:1226 fornece o estado. Unidades e conferência dos 56 relatos [nao verificado].	11/2026: cruzar pessoa/dia dos HJ raspados com Colaborador.id e CelulaDia.data e ler tarefa_do_dia. Vínculo único com estado fecha a unidade, ausência ou ambiguidade mantém pendente.
ESPURIA-E-O-QUE-E	MEDIR	app/ponto/services/cartorio.py:813 registra razões de órfãs. Resíduo e decisões de produção [nao verificado].	11/2026: contar CelulaDia.ata.n_orfas>0 por razoes_orfas e cruzar DecisaoHE vigente por pessoa/dia. Positivo sem decisão mantém a classe aberta, zero encerra o recorte.
DEPLOY-RESPAWN-SEM-PORTAO	ACONTECE	app/gunicorn.conf.py:21 mantém timeout e :36 desliga só reciclagem por contagem. bin/deploy.sh:308 confirma que worker novo importa a árvore viva.	-
AUDITORIA-TRAVAS-POS-RESET-PADRAO-NA	NAO-ACONTECE	bin/tests/test_lei_akita.sh:152 e :350 classificam caminhos de commits. TXT é a extensão do aval para auditar mudanças de comentário.	-
ACHADO-POR-CASA-TOKEN-EM-PROSA	NAO-ACONTECE	bin/achado_por.py:30 e :66 tratam o token literal no texto do commit e o trailer de atribuição.	-
AUDITORIA-0911	MEDIR	app/chamados/models.py:2944 e app/chamados/services/materializacao.py:603 permitem recortar o passivo. Contagens e dossiês atuais [nao verificado].	10/11 de 2026: por classe, ler PerguntaDisputa.data_evento,motivo,via_resolucao, CelulaDia.ata e Ausencia.status, incluindo col39/94/50. Resíduo mantém aberto, zero encerra.
CAL-RODAPE-E-PDF-SEM-CERTIDAO	ACONTECE	app/colaboradores/services/calendario.py:928 conta dias sem certidão. app/relatorios/furos_pdf.py:11 e :56 ainda deixam sem_certidao na cor genérica.	-
AVISO-ENTRADA-ANTECIPADA	NAO-ACONTECE	app/docs/BACKLOG.md:1273 e app/api/views.py:802. Faltam significa minutos até a entrada. A obra pede só uma frase no aviso.	-
AVISO-ESPURIA-JANELA (desenho)	NAO-ACONTECE	app/docs/BACKLOG.md:1274. Folha identifica quem aprova o desenho. A proposta trata da classificação e da mensagem do aviso no app.	-
BUG-APP-SESSAO-401	MEDIR	app/api/credencial.py:251 inclui motivo no 401. app/ponto/services/deslogados.py:73 só permite refutar pelo login. Aviso nas cascas [nao verificado].	11/2026: cruzar 401/200 de /api/me/ com FuroDiario.data e conferir aviso por casca. 401 terminal sem aviso confirma, aviso ou retomada refuta a classe, sem telemetria é inconclusivo.
AVISO-DO-DONO	NAO-ACONTECE	app/docs/BACKLOG.md:1315 e app/holerite/views.py:1746. Holerite identifica o serviço de push a reutilizar para avisos sobre a fila de obras.	-
F2	ACONTECE	app/templates/ferias/_secao_colab.html:52 mostra a contagem. app/ferias/models.py:147 restringe ao literal falta e a ficha segue sem a relação de ausências decididas.	-
O39	ACONTECE	app/templates/ponto/_fech_linha.html:55 esconde Reabrir com período fechado. app/ponto/views.py:1463 e :1477 usam editar_folha e registram o ato sem motivo informado.	-
O74	NAO-ACONTECE	app/templates/escala/tipos_lista.html:55 usa o desenho. app/escala/servico_jornada.py:193 e :194 classificam vão e cruzamento da meia-noite.	-
O235	ACONTECE	app/templates/escala/wizard_tipo_escala.html:99 equipara zero e vazio. app/escala/services/cadastro_tipo.py:246 conserva o valor no vazio e :300 pode usar 60 min.	-
O251	NAO-ACONTECE	app/templates/chamados/partials/_js_cobranca.html:42 renderiza a prévia do servidor em texto. app/templates/core/config/sindicato_form.html:98 e app/core/views_config.py:300 entregam o parâmetro.	-
O308	ACONTECE	app/colaboradores/views_fase.py:83 e :93 substituem a data pela mudança sugerida. app/templates/colaboradores/partials/_fase_12x36.html:41 repõe esse valor no campo de apuração.	-
HOLERITE-SHARE-WEBVIEW	ACONTECE	app/templates/holerite/ver.html:270 retorna quando canShare(files) é falso. :208 e :229 oferecem link do servidor para abrir no navegador.	-
ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA	ACONTECE	app/colaboradores/admin.py:8 e :19 deixam os campos de HE editáveis pelo admin, fora do escritor em app/colaboradores/services/estrutura.py:18.	-
CARIMBO-QUE-A-CELULA-DESMENTE	MEDIR	app/chamados/reconciliador.py:814 veta veredito vazio ou acusatório no carimbo novo. Resíduo legado ou posterior ao rejulgamento [nao verificado].	11/2026: PerguntaDisputa via celula_absolveu com CelulaDia.veredito acusatório. veredito_em>materializada_em indica rejulgamento, anterior/nulo aponta estrutura, zero limpa.
```

- **FALTA-EM-FOLGA-VIRA-NUNCA-BATEU** ainda acusa no ramo anterior à 11 (app/ponto/services/cartorio.py:1513) · **ESMERIL-EXIGE-MEMOS-NO-TRY** perde A1/A6 quando falta memo (app/ponto/services/esmeril_espelho.py:178).
- **SOMBRA-NAO-CABE-ANTES-DO-VIZINHO** segue maior que a janela (app/config/crons_duracao.json:78, app/config/crons.py:266) · **SUITE-DO-NUCLEO-ENTRA-NA-REGUA** deixa os testes de autenticação do núcleo fora das verificações obrigatórias (bin/regua.sh:167, bin/pre-push.sh:186).
- **O75** omite rubricas no DIFF (app/ponto/management/commands/diff_reclassificar_partido.py:90) · **O79** ainda reutiliza a mesma lista para furo e falta no resumo (app/ponto/services/espelho.py:369, :1326).
- **O196** comprova só a mudança mensal (app/ponto/management/commands/recalcular_fechamento.py:57) · **PORTAO-FATURAMENTO-RESTO** segue sem o quadro N/15 (bin/gerar_estado.py:420, app/docs/LEIS.md:141).
- **O285** sobrescreve a referência da sombra ao fotografar (bin/simular_folha.sh:73) · **O293** grava as falhas da empresa e da competência em uma soma (app/folha/porta_export.py:817).
- **REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO** deixa quatro carimbos de fora (bin/snapshot_relavratura_10_2026.py:31, app/ponto/services/fechamento.py:1411) · **CODEX-BANCO-DIRETO** segue pelo envelope com papel leitor comum (bin/codex_pergunta.sh:877, bin/sonda_leitura.sh:42).
- **DEPLOY-RESPAWN-SEM-PORTAO** permite que o worker substituto importe o disco (app/gunicorn.conf.py:21, bin/deploy.sh:308) · **CAL-RODAPE-E-PDF-SEM-CERTIDAO** ainda usa a cor genérica no PDF (app/relatorios/furos_pdf.py:11, :56).
- **F2** mostra só a contagem de faltas do literal cadastrado (app/templates/ferias/_secao_colab.html:52, app/ferias/models.py:147) · **O39** esconde a ação em período fechado e aceita reabertura sem motivo informado (app/templates/ponto/_fech_linha.html:55, app/ponto/views.py:1477).
- **O235** promete o mesmo efeito para zero e vazio (app/templates/escala/wizard_tipo_escala.html:99, app/escala/services/cadastro_tipo.py:246) · **O308** reabre o assistente com data sugerida no campo de apuração (app/colaboradores/views_fase.py:83, :93).
- **HOLERITE-SHARE-WEBVIEW** cai no link para abrir no navegador quando a partilha de arquivo falha (app/templates/holerite/ver.html:208, :270) · **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** mantém a edição de HE pelo admin fora do escritor da estrutura (app/colaboradores/admin.py:19, app/colaboradores/services/estrutura.py:18).

## 11/12 17:06 · sessao 54fb3e94f3d4 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: devolver ACONTECE a VIVA para as 3 perguntas do ENTRADA-DE-OBRA e sondar MEDIR | onde: app/chamados/juizes.py:1670
NAO-ACONTECE = 11 | ACONTECE = 36 | MEDIR = 16 | total = 63

```tsv
id	veredito	prova	sonda_se_medir
C6-TETO-MARCO-PENDENTE	ACONTECE	app/chamados/juizes.py:1670 da a pergunta por viva pelo veredito do dia com marco pendente. app/chamados/services/relavra_via.py:246 pode desfazer o carimbo.	-
PASSIVO-VALIDADO-K6	NAO-ACONTECE	app/chamados/services/passivo_validado.py:144 chama K6. app/folha/export.py:696 exclui o TXT revogado.	-
E1-PERGUNTA-AO-DP-CONTADOR	MEDIR	app/pautas/models.py:99 guarda respostas em pauta. As respostas do DP/contador estao [nao verificado].	11/2026: Pauta.texto/pai_id por C17, C16 e C06. Tres respostas escritas fecham. Faltantes seguem pendentes. Resposta externa fica [nao verificado].
BACKFILL-UNICO	ACONTECE	app/ponto/services/cartorio.py:574 deixa o passado a espera do backfill. app/ponto/portas/regen_exportada.py:186 trata retificacao individual.	-
O-DIA-PAGO	NAO-ACONTECE	app/ponto/services/fechamento.py:1425 lavra DiaPago junto do mensal. app/ponto/services/espelho.py:829 e app/colaboradores/services/calendario.py:423 leem o lavrado.	-
L111-ORFAOS-DO-MOTOR	ACONTECE	app/ponto/motor_calculo_v2.py:355 conserva o calculo orfao de HE100 normal. app/ponto/calculador/regras.py:425 ja usa o de feriado.	-
O129	NAO-ACONTECE	app/docs/BACKLOG.md:1389 usa 'dinheiro' em 'nao e fatia de dinheiro'. A obra declara efeitos do wizard no contrato de app/core/configuracao_efeito.py:240.	-
O117	ACONTECE	app/escala/utils.py:2475 desconta a pausa do template quando a celula tem marcos nulos. app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:43 fixa 480.	-
O105	ACONTECE	app/folha/export.py:844 rederiva faltas ao montar o TXT. Os outros eventos leem o mensal em app/folha/export.py:836.	-
O92	ACONTECE	app/ponto/calculador/alimentacao.py:604 e app/folha/porta_export.py:599 omitem escalas=. app/escala/utils.py:2340 busca vinculo por dia sem carga.	-
O136	ACONTECE	app/ponto/motor_calculo_v2.py:3961 consulta o juiz so para vetar rotulo partido. app/ponto/motor_calculo_v2.py:3994 usa o rotulo nos demais.	-
DOSSIES-DAS-CELULAS	NAO-ACONTECE	app/core/juizes.py:405,442,489,729,1301,1383 deixa vazias as listas de pendentes de celula, turno, ausencia, folha, batida e escala.	-
O177	NAO-ACONTECE	app/ponto/juiz_batida.py:162 soma pausas cadastradas. app/ponto/juiz_batida.py:385 soma as pausas batidas.	-
O178	ACONTECE	app/ponto/services/pautas_dos_discordantes.py:205 destina a pauta ao DP sem prazo nem responsavel nominal. app/pautas/services.py:177 aceita prazo nulo.	-
O179	MEDIR	app/ponto/models.py:415,435 guarda trabalhadas e previsto. Ocorrencia e causa atuais [nao verificado].	10/2026: FechamentoMensal previsto>0 e trabalhadas=0, col366/948/30, com Batida apuravel. Turno fechado perdido=estrutura, sem par=batida, zero fecha no recorte.
O180	MEDIR	app/ponto/portas/celula.py:303 corrige a celula vencida sob condicoes. Estoque e entrega ao DP [nao verificado].	10/11-2026: CelulaDia.data>escala_geradora.data_fim e trabalha=True, cruzada com Pauta.ancora_id por dia/colab. Sem pauta=pendente de entrega, zero pendencias fecha.
O229	ACONTECE	app/ponto/services/espelho.py:1299 inclui so chegada no resumo acima do teto. Incidencia dos outros baldes [nao verificado].	-
O216	MEDIR	app/ponto/turnos.py:1864 fornece o pareador atual. Republicacao dos numeros [nao verificado].	10/11-2026: Batida.timestamp/tipo e CelulaDia.ata recontados por turnos_do_colab, com TXT vigente. Delta confirma analogo, zero exclui no recorte. Historico [nao verificado].
ESPELHO-VERDADE-REMEDIDO	NAO-ACONTECE	app/core/espelho_verdade.py:116,140,182,186 registra as quatro provas. app/core/espelho_verdade.py:188 registra a remedicao posterior.	-
FERIADO-DIA-CHAVE	ACONTECE	app/ponto/calculador/alimentacao.py:611 ainda exige calendario do motor na 10. app/ponto/calculador/regras.py:414 usa feriado_vira_folga no dia da jornada.	-
RETIFICACAO-DA-10-8069-PRIMEIRO	MEDIR	app/folha/models.py:86 guarda o TXT entregue. app/folha/export.py:462,465 compoe as rubricas. Retificacao dos casos [nao verificado].	10/2026: ExportacaoDominio.conteudo vigente, 8069 e depois 0243, por colab contra a regra aprovada. Delta mantem o item. Igualdade fecha. Sem lastro, inconclusivo.
LOTE-VAZA-ENTRE-COLABS	MEDIR	app/ponto/services/fechamento.py:1425 lavra por colab. A diferenca lote x solo no recorte atual [nao verificado].	10/2026: DiaPago versao=motor do col922 na borda inicial. Reapure a empresa e o colab em memoria com a mesma entrada. Delta confirma. Igualdade exclui no recorte.
FIO-E0-V4-E4-ESCRITORES	ACONTECE	app/chamados/models.py:5157 ainda grava a projecao junto dos atos. app/chamados/models.py:4874 ainda consulta o passivo da projecao.	-
RETRATO-POR-EVENTO	ACONTECE	app/config/crons.py:1687 encadeia o lavrador no cron. app/folha/models.py:293 identifica o comando como escritor unico. Falta o consumo por evento.	-
PILHA-DA-BATIDA-RECALCULO-INLINE	ACONTECE	app/ponto/registro_batida.py:261 agenda e app/ponto/services/fechamento.py:2194,2215 recalcula no on_commit. Latencia atual [nao verificado].	-
IA-DOMINIO-POR-FERRAMENTA	ACONTECE	app/core/ia_acoes.py:63,69 usa a uniao das acoes. app/core/views_ia.py:920 encaminha sem escopo de permissao por ferramenta e empresa.	-
FECHAR3-SOBREVIVENTE-NO-RECONCILIAR	NAO-ACONTECE	app/chamados/models.py:816 poupa o sobrevivente do dedup. app/chamados/models.py:679 protege com atomic. app/chamados/models.py:711 decide a premissa antes da trilha.	-
V-FASE-AS-OF-CUSTO	NAO-ACONTECE	app/escala/services/fase_12x36.py:132 usa 'falta' para dias ainda sem cobertura da lavra. A obra mede custo de leitura.	-
DEGRAU-HE-100-CADASTRO	ACONTECE	app/ponto/calculador/periodo.py:169 fixa 120 min. app/ponto/calculador/periodo.py:380 aplica a constante.	-
GRADE-09-PAUTA	MEDIR	app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197 tem a porta geral. Entrega da pauta historica [nao verificado].	11/2026 entregue: Pauta.ancora_id/texto com pago x devido, contra DiaPago e TXT vigente. Delta sem pauta confirma lacuna analoga. Pauta correta comprova entrega no recorte.
ISENTO-FLAG-ATEMPORAL	ACONTECE	app/colaboradores/models.py:294 guarda flag sem vigencia. app/ponto/services/cartorio.py:1391,576 usa a flag atual na impressao dos dias a partir do horizonte.	-
GRADE-FOLGA-GERADOR	ACONTECE	app/ponto/portas/celula.py:1038 chama o calculo que le FolgaDia do proprio vinculo em app/escala/models.py:1297,1321. A folga manual no anterior pode sumir.	-
P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO	ACONTECE	app/chamados/services/validacao.py:796,811 aceita a confirmacao sem motivo escrito. app/chamados/views.py:483 exige gestor.	-
BO-[nome]-DESTRAVA	NAO-ACONTECE	app/folha/portas_retencao.py:50 resolve o destino de cadastro. app/folha/tests/test_retrato_porta_pelo_motivo.py:245 cobre plano, vinculo e agenda para o admin.	-
AVISO-ATIVO-SEM-VINCULO-NO-DIA	ACONTECE	app/ponto/management/commands/detectar_ausencias.py:140 pula dia sem vinculo. app/inteligencia/management/commands/gerar_alertas.py:113 alerta so a ausencia de qualquer escala.	-
COL309-SETEMBRO	MEDIR	app/ponto/portas/celula.py:431 registra regeneracao. Recalculo e TXT do caso historico [nao verificado].	10/11-2026: CelulaDia de col309, escala_geradora/regenerada_em, com DiaPago e TXT. Geradora vencida ou delta confirma analogo. Zero exclui no recorte. Historico [nao verificado].
POSICAO-FALTAS-E-AUSENCIAS	ACONTECE	app/ponto/services/espelho.py:369 tira furos da apuracao. app/ponto/services/espelho.py:588,594 consulta ausencias em separado.	-
CHAMADO-NASCE-EM-EXPORTADA	MEDIR	app/chamados/models.py:59,80 guarda emissor e criacao. Incidencia em competencia ja entregue [nao verificado].	10/11-2026: ChamadoColaborador.criado_em/modulo_origem e dia_do_fato x ExportacaoDominio vigente na criacao. Positivo confirma e nomeia emissor. Zero exclui no recorte.
COL369-TRES-RESTANTES	MEDIR	app/ponto/models.py:329,354 guarda horas e minutos. A repeticao dos tres casos de col369 [nao verificado].	10/2026 col369: Batida.tipo/timestamp, DiaPago horas/intra/realizado, Ausencia e vigencia do vinculo. Reapure em memoria. Cada divergencia reabre. Zero exclui no recorte.
O236	NAO-ACONTECE	app/folha/export.py:1299,1373 isenta o furo so de pausa da retencao. app/folha/export.py:1084 usa o portao na classificacao. Populacao e hash atuais [nao verificado].	-
O121	ACONTECE	app/colaboradores/services/vinculo.py:73 mantem o piso e app/ponto/portas/celula.py:247 a guarda. app/escala/services/cadastro_tipo.py:156 assume 12x36 sem escolha.	-
HE-OCORRENCIA-COMO-LINHA	ACONTECE	app/ponto/services/he_pendente_lavrado.py:241 guarda o bloco em MetricaSnapshot. app/ponto/models.py:1289 guarda decisao por dia. Falta linha por ocorrencia/ponta.	-
LOTE-1-PENDENTES	MEDIR	O anexo registra o censo do item 1. Entregas dos outros itens [nao verificado]. app/colaboradores/models.py:150 e app/pautas/models.py:83 guardam insumos.	10/2026: DiaPago x regra CLT emp3, Pauta.ancora_id/texto col650/935, EscalaColaborador 12x36 x MetricaSnapshot.detalhe. Entrega comprovada fecha o item, pendencia reabre.
LOTE-ATRASO-ADMITIDO	ACONTECE	app/chamados/services/validacao.py:1196 restringe o lote a classe A. O atraso admitido segue sem lote proprio com teto cadastrado e DIFF.	-
O38	ACONTECE	app/chamados/services/validacao.py:914 diz 'ponto gravado' apos escolha bem-sucedida que resolve sem Batida em app/chamados/services/materializacao.py:1888.	-
O43	ACONTECE	app/core/signals.py:46 reage ao login bem-sucedido de staff. app/core/middleware.py:151 trata o anonimo sem lavrar perda de sessao.	-
O96	ACONTECE	app/ponto/motor_calculo_v2.py:550 usa AUT_INTRA_MAX_S, fixado em app/ponto/motor_calculo_v2.py:826,3172,3806.	-
O144	NAO-ACONTECE	app/relatorios/views.py:211,298 usa dias_da_ausencia com teto em hoje nas duas telas. app/relatorios/views.py:308 soma dias_empresa pelo catalogo.	-
O147	MEDIR	app/folha/export.py:465 gera a 8069. app/colaboradores/models.py:488 guarda salario vigente. O valor historico dos tres casos [nao verificado].	11/2026 col418/414/438: 8069 do TXT vigente x devido, valorado pela base de HistoricoSalario e divisor aplicavel. Delta confirma analogo, zero exclui no recorte. Sem base, inconclusivo.
O157	ACONTECE	app/ferias/models.py:148 conta so tipo=falta. app/ferias/services.py:408 usa a contagem e deixa suspensao de fora da projecao.	-
REGEN-EXPORTADA-SEM-EFEITO	MEDIR	app/ponto/portas/celula.py:244 abre a guarda por motivo. O aval do anexo tinha prazo. Efeito atual por lote [nao verificado].	11/2026 entregue: CelulaDia fora da geradora com outro vinculo. Simule em memoria. FM, DiaPago, TXT e contagens de chamados/perguntas iguais, so alvos mudam=sem efeito. Delta exclui.
O269	ACONTECE	app/ponto/services/dia_pago.py:440 mantem retratar_exportada. app/ponto/management/commands/lavrar_dias_pagos.py:125 ainda a chama.	-
O270	ACONTECE	app/ponto/calculador/regras.py:862 e app/ponto/motor_calculo_v2.py:3538 ainda exigem mais de 360 min para indenizar.	-
O281	ACONTECE	app/ponto/motor_calculo_v2.py:3262 pula turno partido de um bloco. app/ponto/services/ausencia.py:1123 e app/ponto/services/fechamento.py:2006 invalidam sem relavrar.	-
O282	ACONTECE	app/ponto/services/fechamento.py:1385 preserva aprovacao. app/ponto/services/geofence.py:258 e app/ponto/models.py:268 usam postos diferentes.	-
O314	MEDIR	app/ponto/services/fechamento.py:1137,1291 mostra os dois caminhos. A coincidencia de desconto nos dias do recorte [nao verificado].	10/2026: FechamentoMensal.horas_falta>0, Ausencia aprovada e CelulaDia.ata. Mesmo dia com previsto reduzido e falta em rubrica=dupla incidencia. Zero fecha o censo.
ESCREVER-CORTA-PAUTA-EM-SILENCIO	ACONTECE	app/pautas/services.py:208 grava texto[:500] e retorna a pauta sem indicar a perda.	-
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	MEDIR	app/folha/export.py:890 parte de FechamentoMensal. Presenca de col30 na foto atual [nao verificado].	10/2026 emp4, col30: FechamentoMensal e EscalaColaborador na janela. Compare TXT/retidos/fora nas previas em memoria. Elegivel ausente dos tres reabre. Presente fecha.
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	MEDIR	app/core/models.py:43,150 guarda registro e praca aplicavel. Abrangencia nos quatro PDFs [nao verificado].	10/11-2026: Sindicato.cct_registro_mte/vigencia x AplicacaoConvencao.praca/ativo dos quatro. Falta ou divergencia mantem aberto. Concordancia com os PDFs fecha.
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	ACONTECE	app/core/regua_cct.py:73 marca adicional_noturno_pct sem efeito. app/ponto/motor_calculo_v2.py:3928 nao recebe o percentual.	-
RUBRICA-DE-PRONTIDAO-INEXISTENTE	ACONTECE	app/core/models.py:45,63,74 cadastra adicional e intervalo sem regra de prontidao. app/folha/models.py:13 lista eventos sem prontidao de intervalo.	-
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	ACONTECE	app/ponto/services/fechamento.py:1450 manda a lista filtrada. app/ponto/services/dia_pago.py:378 grava False para dia fora dela, inclusive em voo.	-
ORIGEM-DISPUTA-S84-RETRO	ACONTECE	app/chamados/services/materializacao.py:1704 grava disputa_s84_retro, ausente das opcoes em app/ponto/models.py:16.	-
```

- **C6-TETO-MARCO-PENDENTE** pode descarimbar antes do teto (`app/chamados/juizes.py:1670`, `app/chamados/services/relavra_via.py:246`) · **BACKFILL-UNICO** ainda tem passado esperando a porta comum (`app/ponto/services/cartorio.py:574`) · **L111-ORFAOS-DO-MOTOR** conserva um cálculo órfão de HE100 (`app/ponto/motor_calculo_v2.py:355`) · **O117** desconta pausa do template na célula sem marcos (`app/escala/utils.py:2475`).
- **O105** rederiva a falta ao gerar o TXT (`app/folha/export.py:844`) · **O92** consulta vínculo por dia sem carga em lote (`app/escala/utils.py:2340`) · **O136** só consulta o juiz para vetar o rótulo partido (`app/ponto/motor_calculo_v2.py:3961`) · **O178** envia pauta ao DP sem prazo nem pessoa designada (`app/ponto/services/pautas_dos_discordantes.py:205`).
- **O229** omite saídas no resumo acima do teto (`app/ponto/services/espelho.py:1299`) · **FERIADO-DIA-CHAVE** conserva o predicado separado na 10 (`app/ponto/calculador/alimentacao.py:611`) · **FIO-E0-V4-E4-ESCRITORES** ainda grava ato e projeção (`app/chamados/models.py:5157`) · **RETRATO-POR-EVENTO** segue na cadeia do cron (`app/config/crons.py:1687`).
- **PILHA-DA-BATIDA-RECALCULO-INLINE** recalcula no callback do commit (`app/ponto/services/fechamento.py:2194,2215`) · **IA-DOMINIO-POR-FERRAMENTA** carece de autorização por ferramenta e empresa (`app/core/views_ia.py:920`) · **DEGRAU-HE-100-CADASTRO** usa 120 min fixos (`app/ponto/calculador/periodo.py:169`) · **ISENTO-FLAG-ATEMPORAL** relê a flag atual para dias históricos dentro do horizonte (`app/ponto/services/cartorio.py:576,1391`).
- **GRADE-FOLGA-GERADOR** só lê folgas do vínculo gerador (`app/escala/models.py:1297`) · **P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO** aceita a confirmação sem justificativa (`app/chamados/services/validacao.py:796`) · **AVISO-ATIVO-SEM-VINCULO-NO-DIA** pula lacunas de vigência no dia (`app/ponto/management/commands/detectar_ausencias.py:140`) · **POSICAO-FALTAS-E-AUSENCIAS** lê furos e ausências em separado (`app/ponto/services/espelho.py:369,588`).
- **O121** conserva piso e guarda de lavra (`app/colaboradores/services/vinculo.py:73`, `app/ponto/portas/celula.py:247`) · **HE-OCORRENCIA-COMO-LINHA** grava o bloco de HE (`app/ponto/services/he_pendente_lavrado.py:241`) · **LOTE-ATRASO-ADMITIDO** carece de lote próprio (`app/chamados/services/validacao.py:1196`) · **O38** informa batida gravada após decisão sem batida (`app/chamados/services/validacao.py:914`, `app/chamados/services/materializacao.py:1888`).
- **O43** deixa perda de sessão sem trilha (`app/core/middleware.py:151`) · **O96** fixa teto de pausa em código (`app/ponto/motor_calculo_v2.py:826,3172,3806`) · **O157** exclui suspensão da projeção de férias (`app/ferias/models.py:148`) · **O269** mantém a porta de retrato da exportada (`app/ponto/services/dia_pago.py:440`).
- **O270** exclui da indenização a faixa até 360 min (`app/ponto/calculador/regras.py:862`) · **O281** pula turno partido de bloco único (`app/ponto/motor_calculo_v2.py:3262`) · **O282** preserva aprovação após recálculo (`app/ponto/services/fechamento.py:1385`) · **ESCREVER-CORTA-PAUTA-EM-SILENCIO** corta o corpo em 500 caracteres (`app/pautas/services.py:208`).
- **PERCENTUAL-DO-NOTURNO-SEM-LEITOR** deixa o percentual sem efeito (`app/core/regua_cct.py:73`) · **RUBRICA-DE-PRONTIDAO-INEXISTENTE** carece de regra cadastrável (`app/core/models.py:45,63,74`) · **FURO-APURADO-FALSE-EM-VEZ-DE-NONE** grava `False` em dia em voo (`app/ponto/services/dia_pago.py:378`) · **ORIGEM-DISPUTA-S84-RETRO** grava origem fora do catálogo (`app/chamados/services/materializacao.py:1704`, `app/ponto/models.py:16`).

## 11/12 17:05 · sessao 1d500d6c04e8 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir o TXT ja exportado contra o devido dos 9 colabs nas competencias 10 e 11/2026 | onde: app/folha/export.py:836
INTERMITENTE-K-FORA-DO-DNA	9	8	9	464	nao-medido	OBRA	Saida fornecida, linhas 3 a 5: 233 dias em 10 e 231 em 11, com 9 colabs distintos no total. ID em app/docs/BACKLOG.md:1712. O corte de x_aval.txt:2 exige ausencia de erro no exportado para SAIDA-SIMPLES [nao verificado].

## 11/12 17:05 · sessao 82917d9fdff8 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c14 acrescenta uma asserção ao teste existente do par. Depois de confirmar as duas batidas e os carimbos, o teste exige uma única chamada a `fechar` com o texto de quitação granular de total `2`. A alteração de código ficou no teste. [app/ponto/tests/test_resolver_f1a.py:373](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/ponto/tests/test_resolver_f1a.py:373) [nao verificado]

O mutante **m1** limita a `1` o total enviado pelo Resolver à quitação. Ele passou no teste da c13 e falhou na nova asserção, com as duas batidas ainda confirmadas. O diff passou em `git apply --check`. [app/r.md:7](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:7) [nao verificado]

Passaram **72 testes locais sem banco**. O relato contém o comando Django para o Code e a mensagem de commit. Recorte Django, suíte inteira e produção [nao verificado]. [app/r.md:24](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:24) [nao verificado]

## 11/12 17:05 · sessao 64453c40637f · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os valores nos TXT entregues das competências 10 e 11 | onde: app/folha/models.py:86
FIO-E0-V4-E3-LEITORES	1–2	3–6	4–8	4 por métrica em 10+11; total distinto [nao verificado]	nao-medido	OBRA	ID pelo banner fornecido e app/docs/GRADE-MESTRA.md:122; comentário da primeira linha do script [nao verificado]. Lista × contador e silêncio vencido omitido registram 1/3/4 colabs e 1/3/4 dias cada. Tarefa × contador registra 0 nos três recortes (saída da sonda:3–11). Sobreposição e valores exportados [nao verificado]. O limite de colabs é atendido; falta confirmar a condição sobre dinheiro para SAIDA-SIMPLES (x_aval.txt:2).

## 11/12 17:03 · sessao 67498efb9b2d · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar (3) CABE NA ORIGEM | onde: app/ponto/services/fechamento.py:1294
ESMERIL-SEM-DIAS-PREVISTOS	180	174	283	2932	nao-medido	OBRA	Saida raspada, linhas 10, 11 e 10+11. Os 283 colabs distintos atingem o corte da pergunta (2), x_aval.txt:2. ID na app/docs/GRADE-MESTRA.md:278. Comentario da primeira linha do script e dinheiro exportado errado [nao verificado].

## 11/12 17:03 · sessao 92e377ee1132 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta (3) | onde: app/ponto/views.py:2290
ESMERIL-SEM-BORDA	26	30	42	1112	nao-medido	OBRA	Saída raspada `10 uniao 26 554`, `11 uniao 30 558` e `10+11 42 1112`. Os 42 colabs distintos excedem o corte de x_aval.txt:2. A cópia filtra o painel por vigência em app/ponto/views.py:2289–2290. ID pelo nome do script no cabeçalho (bin/sonda_leitura.sh:221 e app/docs/BACKLOG.md:2269). Comentário da linha 1 da sonda e dinheiro exportado [nao verificado].

## 11/12 17:02 · sessao ffa6f9701524 · - · - · origem=Ronald (tmux)

22. LOTE-VAZA-ENTRE-COLABS — MEDIR. [nao verificado] Faça a leitura de `DiaPago` versão motor de col922 na 10/2026 e compare `horas_trabalhadas` no dia 21/09, derivada em memória com os mesmos insumos em lote e solo. Delta confirma, igualdade exclui no recorte. `app/ponto/services/fechamento.py:814,828,1425`.
23. FIO-E0-V4-E4-ESCRITORES — ACONTECE. A validação ainda grava a projeção junto com o ato, e a leitura ainda injeta o passivo da projeção. `app/chamados/services/validacao.py:176`, `app/chamados/models.py:4874`.
24. RETRATO-POR-EVENTO — ACONTECE. A lavra segue agendada pelo vigia do TXT, com escritor único no comando. `app/config/crons.py:1687`, `app/folha/models.py:293`.
25. PILHA-DA-BATIDA-RECALCULO-INLINE — ACONTECE. O registro agenda o callback que recalcula no próprio commit. Latência atual [nao verificado]. `app/ponto/registro_batida.py:228,261`, `app/ponto/services/fechamento.py:2194,2215`.
26. IA-DOMINIO-POR-FERRAMENTA — ACONTECE. O portão usa a união das ações e encaminha a consulta sem escopo individual por ferramenta ou empresa. `app/core/ia_acoes.py:63,69`, `app/core/views_ia.py:920`.
27. FECHAR3-SOBREVIVENTE-NO-RECONCILIAR — NAO-ACONTECE. O sobrevivente C8 é excluído do dedup. Premissa, trilha e gravação estão protegidas pelo bloco atômico. `app/chamados/models.py:679,711,724,805,815`.
28. V-FASE-AS-OF-CUSTO — NAO-ACONTECE. “Falta” se refere a cobertura das lavras. O custo descrito é da varredura de leitura. `app/escala/services/fase_12x36.py:132`.
29. DEGRAU-HE-100-CADASTRO — ACONTECE. O patamar é a constante 120, usada diretamente na divisão de minutos. `app/ponto/calculador/periodo.py:169,380`.
30. GRADE-09-PAUTA — MEDIR. [nao verificado] O código prevê o ato próprio e tem porta geral. Em 10/11, confronte `Pauta.ancora_id/texto` e diferenças do fechamento pago/devido. Delta sem pauta confirma a lacuna análoga, pauta com ambos prova entrega análoga. O ato histórico segue indeterminado. `app/ponto/services/cartorio.py:211`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197`.
31. ISENTO-FLAG-ATEMPORAL — ACONTECE. A isenção atual entra na impressão dos dias históricos a partir da regra 4. `app/colaboradores/models.py:294`, `app/ponto/services/cartorio.py:576,1391`.
32. GRADE-FOLGA-GERADOR — ACONTECE. O gerador calcula pelo vínculo gerador, cujo filtro de folga olha apenas o próprio vínculo. `app/ponto/portas/celula.py:1038`, `app/escala/models.py:1291`.
33. P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO — ACONTECE. A confirmação aceita apenas a indicação booleana, com gestor exigido na view. `app/chamados/services/validacao.py:711,796`, `app/chamados/views.py:483`.
34. BO-[nome]-DESTRAVA — NAO-ACONTECE. A tarefa aponta vínculo, plano ou agenda ao admin no caso de retenção indefinida que exige cadastro. `app/folha/portas_retencao.py:14,50`, `app/chamados/services/tarefa_do_dia.py:782,942`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:244`.
35. AVISO-ATIVO-SEM-VINCULO-NO-DIA — ACONTECE. O detector pula o dia sem vínculo e o alerta geral só consulta ativos sem escala alguma. `app/ponto/management/commands/detectar_ausencias.py:140`, `app/inteligencia/management/commands/gerar_alertas.py:113`.
36. COL309-SETEMBRO — MEDIR. [nao verificado] Consulte `CelulaDia.escala_geradora/regenerada_em` e `LogAuditoria` da regeneração de col309 em 10/11. Vencida indica persistência análoga, válida exclui nesse recorte. O ato histórico segue indeterminado. `app/escala/models.py:1703,1729`, `app/ponto/portas/celula.py:431`.
37. POSICAO-FALTAS-E-AUSENCIAS — ACONTECE quanto a reunir faltas apuradas e ausências tipadas. O espelho carrega coberturas separadas das faltas apuradas. A linha do tempo reúne tipos lançados em `Ausencia`. `app/ponto/services/espelho.py:369,588,594`, `app/ponto/services/dia_decidido.py:642`.
38. CHAMADO-NASCE-EM-EXPORTADA — MEDIR. [nao verificado] Em 10/11, confronte dia do fato, `criado_em` e `modulo_origem` de `ChamadoColaborador` com TXT vigente no instante da emissão. Positivo identifica emissor, zero exclui no recorte. `app/chamados/models.py:59,80,1038`, `app/folha/export.py:693`.
39. COL369-TRES-RESTANTES — MEDIR. [nao verificado] Comp. 10/2026 de col369, confronte `Batida.timestamp/tipo`, `DiaPago.horas_trabalhadas/horas_intra_indenizada`, `Ausencia.tipo` e vigência. Cada divergência confirma a respectiva pendência no recorte. `app/ponto/models.py:329,340`, `app/colaboradores/services/vinculo.py:696`.
40. O236 — NAO-ACONTECE quanto à violação da L-033. O exportador exclui da retenção comprovadamente limitada à falta de pausa. A população e o hash de produção seguem [nao verificado]. `app/folha/export.py:1280,1299,1373,1430`.
41. O121 — ACONTECE. A tela ainda pode ser barrada pela lavra, o ciclo só é escolhido na criação e omissão vira 12x36. `app/colaboradores/services/vinculo.py:330`, `app/ponto/portas/celula.py:244,332`, `app/escala/services/cadastro_tipo.py:154,181`.
42. HE-OCORRENCIA-COMO-LINHA — ACONTECE. As ocorrências continuam no `MetricaSnapshot.detalhe`, enquanto a linha `DecisaoHE` registra a decisão por dia. `app/ponto/services/he_pendente_lavrado.py:241`, `app/ponto/models.py:1289,1321`.

## 11/12 17:02 · sessao f736da445170 · - · - · origem=Ronald (tmux)

```tsv
id	veredito	prova	sonda_se_medir
LOTE-1-PENDENTES	MEDIR	app/docs/BACKLOG.md:1448 registra o censo do item 1. Os demais permanecem [nao verificado].	10/2026: Batida × FechamentoMensal zero, Empresa.regime_trabalhista(emp3), Pauta.ancora_id(col650/935) e EscalaColaborador 12x36. Pendência encontrada reabre o item.
LOTE-ATRASO-ADMITIDO	ACONTECE	app/chamados/services/validacao.py:1196 restringe o lote à classe A. O atraso admitido segue sem lote próprio com teto cadastrado e DIFF.	-
O38	ACONTECE	app/chamados/services/validacao.py:914 diz ponto gravado após escolha bem-sucedida que resolve sem Batida em app/chamados/services/materializacao.py:1888.	-
O43	ACONTECE	app/core/views.py:68 audita sucesso. A recusa de login só preenche o erro em app/core/views.py:72.	-
O96	ACONTECE	app/ponto/motor_calculo_v2.py:550 usa o teto fixado em app/ponto/motor_calculo_v2.py:826, app/ponto/motor_calculo_v2.py:3172 e app/ponto/motor_calculo_v2.py:3806.	-
O144	NAO-ACONTECE	app/relatorios/views.py:211 e app/relatorios/views.py:298 usam dias_da_ausencia com teto em hoje. app/relatorios/views.py:308 soma dias_empresa pelo catálogo.	-
O147	MEDIR	app/folha/export.py:465 gera a 8069. O diferencial histórico dos três permanece [nao verificado].	10/11-2026: col418/414/438, compare 8069 de ExportacaoDominio.conteudo com o devido em leitura via FechamentoMensal. Delta confirma recorrência. Sem pago, inconclusivo.
O157	ACONTECE	app/ferias/models.py:148 conta apenas tipo=falta. app/ferias/services.py:408 usa esse contador para calcular o direito.	-
REGEN-EXPORTADA-SEM-EFEITO	MEDIR	app/ponto/portas/celula.py:244 abre a guarda por motivo. A pré-aprovação expirou em app/docs/BACKLOG.md:1697. Efeito por lote [nao verificado].	11/2026 entregue: CelulaDia após fim da geradora, com outro vínculo. Simule em memória. FM, DiaPago, TXT, Chamado e Pergunta iguais e só alvos mudam = elegível a novo aval.
O269	ACONTECE	app/ponto/services/dia_pago.py:440 ainda define retratar_exportada e app/ponto/management/commands/lavrar_dias_pagos.py:125 ainda a chama.	-
O270	ACONTECE	app/ponto/calculador/regras.py:862 mantém o gatilho acima de 360 minutos. app/ponto/motor_calculo_v2.py:3068 mantém a mesma barreira.	-
O281	ACONTECE	app/ponto/motor_calculo_v2.py:3262 pula turno partido de um bloco. app/ponto/services/ausencia.py:1123 só invalida a projeção na decisão de ausência.	-
O282	ACONTECE	app/ponto/services/fechamento.py:1385 mantém aprovação. Geofence compara o posto efetivo em app/ponto/services/geofence.py:258 e o atual em app/ponto/models.py:268.	-
O314	MEDIR	app/ponto/services/fechamento.py:1137 soma a falta e app/ponto/services/fechamento.py:1291 filtra o previsto. Interseção na frota [nao verificado].	10/2026, FechamentoMensal.horas_falta>0: cruze Ausencia aprovada e falta diária com CelulaDia.ata e previsto do dia. Previsto reduzido e falta>0 no mesmo dia reabre.
ESCREVER-CORTA-PAUTA-EM-SILENCIO	ACONTECE	app/pautas/services.py:208 grava texto[:500] e retorna a pauta sem informar truncamento.	-
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	MEDIR	app/folha/export.py:890 define o universo da classificação. A inclusão atual de col30 permanece [nao verificado].	10/2026 emp4, col30: FechamentoMensal e vínculo na janela. Compare TXT/retidos/fora nas prévias lida e gravada. Ausência das três com elegibilidade reabre.
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	MEDIR	app/core/models.py:43 cadastra o registro e app/core/models.py:150 cadastra a praça. Os quatro PDFs permanecem [nao verificado].	10/11-2026: Sindicato.cct_registro_mte/vigência e AplicacaoConvencao.praca/ativo dos quatro. Cadastro faltante mantém aberto. Cadastro completo exige confronto com os PDFs.
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	ACONTECE	app/core/regua_cct.py:73 declara adicional_noturno_pct sem efeito. O motor em app/ponto/motor_calculo_v2.py:3928 não recebe o percentual.	-
RUBRICA-DE-PRONTIDAO-INEXISTENTE	ACONTECE	O cadastro da CCT em app/core/models.py:45 e os eventos de exportação em app/folha/models.py:13 não oferecem a prontidão de intervalo.	-
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	ACONTECE	app/ponto/services/fechamento.py:1450 envia a lista filtrada. app/ponto/services/dia_pago.py:378 grava False para dia fora dela.	-
ORIGEM-DISPUTA-S84-RETRO	ACONTECE	app/chamados/services/materializacao.py:1704 grava disputa_s84_retro, ausente das opções de app/ponto/models.py:16.	-
```

## 11/12 17:02 · sessao a47998b85416 · - · - · origem=Ronald (tmux)

Auditoria dos IDs 1–21 em ordem, com leitura estática da cópia.

```tsv
id	veredito	prova	sonda_se_medir
C6-TETO-MARCO-PENDENTE	ACONTECE	app/chamados/juizes.py:1670 e app/chamados/services/relavra_via.py:246: veredito do dia pode derrubar carimbo enquanto o marco segue pendente.	-
PASSIVO-VALIDADO-K6	NAO-ACONTECE	app/chamados/services/passivo_validado.py:144 chama K6; app/folha/export.py:696 exclui TXT revogado.	-
E1-PERGUNTA-AO-DP-CONTADOR	MEDIR	app/docs/GRADE-MESTRA.md:49 registra a pendencia. Respostas atuais [nao verificado].	10/11-2026: Pauta.texto/pai_id do DP por C17,C16,C06; 3 respostas escritas fecham, faltantes seguem; respostas externas [nao verificado].
BACKFILL-UNICO	ACONTECE	app/ponto/services/cartorio.py:574 conserva foto a espera do backfill; app/ponto/portas/regen_exportada.py:186 corrige um colab por ato.	-
O-DIA-PAGO	NAO-ACONTECE	app/ponto/services/fechamento.py:1425 lavra DiaPago junto do mensal; app/ponto/services/espelho.py:829 e app/colaboradores/services/calendario.py:423 leem o lavrado.	-
L111-ORFAOS-DO-MOTOR	ACONTECE	app/ponto/motor_calculo_v2.py:355 conserva HE100 normal sem leitor de producao; app/ponto/calculador/regras.py:425 ja usa a outra funcao.	-
O129	NAO-ACONTECE	app/docs/BACKLOG.md:1389 diz que a obra so declara efeitos. 'dinheiro' aparece na negacao; app/core/configuracao_efeito.py:240 mostra o contrato de declaracao.	-
O117	ACONTECE	app/escala/utils.py:2475 ainda desconta a pausa do template; app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:43 fixa 480 min.	-
O105	ACONTECE	app/folha/export.py:844 deriva faltas ao gerar o TXT; :836 usa o mensal para os outros eventos.	-
O92	ACONTECE	app/ponto/calculador/alimentacao.py:604 e app/folha/porta_export.py:599 seguem sem escalas=; app/escala/utils.py:2340 consulta por dia.	-
O136	ACONTECE	app/ponto/motor_calculo_v2.py:3961 usa o juiz so para vetar rotulo partido; :3994 despacha os demais pelo rotulo.	-
DOSSIES-DAS-CELULAS	NAO-ACONTECE	app/core/juizes.py:405,:442,:489,:729,:1301,:1383: listas dos cinco grupos estruturais vazias; a dieta era editorial.	-
O177	NAO-ACONTECE	app/ponto/juiz_batida.py:162 soma pausas cadastradas e :377–385 soma pausas batidas.	-
O178	ACONTECE	app/ponto/services/pautas_dos_discordantes.py:205 endereca ao DP sem responsavel nominal nem prazo; app/pautas/services.py:176 permite prazo nulo.	-
O179	MEDIR	app/ponto/models.py:415,:435. Horas zeradas e causa atuais [nao verificado].	10/2026: FechamentoMensal previsto>0,trabalhadas=0 e Batida.timestamp apuravel de col366/948/30; par fechado perdido=estrutura, sem par=batida, zero casos fecha.
O180	MEDIR	app/ponto/portas/celula.py:303 corrige sob condicoes. Estoque e entrega ao DP [nao verificado].	10/11-2026: CelulaDia.data>escala_geradora.data_fim e trabalha=True; cruzar Pauta por dia/colab; sem pauta segue ao DP, zero pendencias fecha.
O229	ACONTECE	app/ponto/services/espelho.py:1299 ainda filtra so chegada no resumo de pontas acima do teto; demais baldes [nao verificado].	-
O216	MEDIR	app/ponto/turnos.py:1864. Nova contagem [nao verificado].	10/11-2026: Batida.timestamp e CelulaDia.ata/veredito sem par; recontar com turnos_do_colab vs TXT vigente; delta reabre, zero encerra analogo.
ESPELHO-VERDADE-REMEDIDO	NAO-ACONTECE	app/core/espelho_verdade.py:116,:140,:182,:186 registra as quatro provas remontadas; :180,:188,:190 contem termometro posterior.	-
FERIADO-DIA-CHAVE	ACONTECE	app/ponto/calculador/alimentacao.py:610 e app/ponto/calculador/regras.py:414 ainda divergem no predicado da 10. App/ponto/services/fechamento.py:1484 partilha a particao da 11 em diante.	-
RETIFICACAO-DA-10-8069-PRIMEIRO	MEDIR	app/folha/models.py:86 e app/folha/export.py:462–466. Retificacao efetiva [nao verificado].	10/2026: ExportacaoDominio.conteudo vigente, 8069 e depois 0243 por colab vs regra aprovada; delta mantem pendencia, igualdade fecha.
```

## 11/12 17:01 · sessao 984a35d1ab08 · - · - · origem=Ronald (tmux)

```tsv
id	veredito	prova	sonda_se_medir
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	ACONTECE	app/escala/utils.py:1332 mantém folga. app/ponto/services/cartorio.py:1513 ainda grava nunca_bateu antes do horizonte 11/2026 (:306).	-
HE100-SEM-PREVISTO-SOZINHA	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:1620 e :1655 bloqueiam e publicam pendência sob janela. Folga em feriado elegível segue exceção expressa em :1651.	-
ESMERIL-EXIGE-MEMOS-NO-TRY	ACONTECE	app/ponto/services/esmeril_espelho.py:174 exige memos dentro do try. A exceção cai em :178 e a assinatura perde A1/A6.	-
H12H06-SEPARA-E-CRONTAB	MEDIR	app/ponto/services/ausencia.py:340 e app/ponto/management/commands/rederivar_minutos_h06_comp11.py:196 entregam a porta. O apply em produção é [nao verificado].	11/2026, ponto_ausencia.minutos nos IDs da LISTA, com identidade/status iguais: todos no alvo encerra, divergente confirma passivo, identidade alterada exige conferir.
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	ACONTECE	app/config/crons_duracao.json:78 traz 5.188 s (87 min). app/config/crons.py:219 e :266 deixam 78 min. A exceção do install está em app/core/management/commands/crons.py:95.	-
ODOMETRO-DE-REGRAS	NAO-ACONTECE	app/docs/BACKLOG.md:962 usa dinheiro como predicado textual das regras internas do CLAUDE.md.	-
ADR-0003-CELULA-TRES-NATUREZAS	NAO-ACONTECE	app/docs/ADR/0003-celula-tres-naturezas.md:18 documenta as naturezas. A foto exportada fica no gravado (:31) e o selo é obra futura (:125).	-
CONTENCAO-QUE-MORDE-V2	NAO-ACONTECE	app/docs/BACKLOG.md:1023 cita .txt como extensão do contrato dos agentes.	-
CODS-ORFAO14H-SEM-GATILHO	NAO-ACONTECE	app/config/crons.py:367 aciona prazo e app/ponto/services/vigia_de_hora.py:173 e :183 rejulgam. O nome residual do teste está em app/ponto/tests/test_cods_do_ato.py:83.	-
CODEX-LICOES	NAO-ACONTECE	app/docs/BACKLOG.md:1113 cita tokens de avaliação do Codex e .txt do contrato de instrumentação.	-
CODEX-RETORNO-0511	NAO-ACONTECE	app/docs/BACKLOG.md:1204 mede tokens e uso dos agentes por semana.	-
GATE-EXPORT-10	MEDIR	app/folha/views.py:136 exige o gate. app/folha/porta_export.py:723 inclui HE quando a trava está ativa. A liberação atual da 10 é [nao verificado].	10/2026, emp2–4: ExportacaoDominio vigente e último MetricaSnapshot da porta. Vigente encerra, sem TXT e HE em detalhe.he_pendente_trava_dias confirma trava, sem carimbo é inconclusivo.
FILA-FORA-DO-BLOCO-QUE-O-HOOK-LE	NAO-ACONTECE	app/docs/BACKLOG.md:1247 cita GATE-EXPORT-10 para exemplificar linha da fila. bin/gerar_backlog.py:119 delimita a preservação do próprio BACKLOG.	-
~~PROVA-DOMINIO~~	NAO-ACONTECE	app/docs/BACKLOG.md:1268 registra comparativo histórico avulso cortado, sem efeito na folha.	-
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	ACONTECE	bin/regua.sh:23 e bin/pre-push.sh:186 rodam o core, deixando de fora a autenticação do núcleo coberta em mensageria/nucleo/tests/test_api_perguntar.py:50.	-
O237	ACONTECE	bin/r5_idempotencia_frota.sh:16 e bin/diff_janela_he_total.sh:30 ainda montam os próprios containers da sombra.	-
O242	ACONTECE	bin/encadeado.sh:37 usa raiz fixa. bin/tests/test_furo_encadeado_ao_cartorio.sh:18 remove os carimbos no diretório onde o teste roda.	-
O212	ACONTECE	bin/sombra_incremental.sh:33 copia quatro tabelas. A FK de app/escala/models.py:1703 ainda aponta para vínculo fora da lista de cópia.	-
O42	NAO-ACONTECE	bin/fabricante_alvo.py:105 e :135 usam o vigia e subtraem após a união. bin/pre-push.sh:186 usa env-file para senha.	-
O64	NAO-ACONTECE	app/folha/export.py:1439 ignora o contador inconsistencias na retenção. Dinheiro casou pelo contexto do apply.	-
O75	ACONTECE	app/ponto/management/commands/diff_reclassificar_partido.py:90 tem dez campos. app/ponto/management/commands/aplicar_09_corte_b.py:71 inclui HE100 noturna e DSR omitidos.	-
O79	ACONTECE	app/ponto/services/espelho.py:1325 publica como falta a fonte usada como furo em :369. app/relatorios/cartao_pela_celula.py:381 só sobrescreve com totais.	-
O132	NAO-ACONTECE	app/docs/BACKLOG.md:1569 trata agendamento do cron no host. bin/crons_duracao.py:43 e :50 operam em horários/durações.	-
O165	NAO-ACONTECE	app/docs/PROMPTS.md:860 registra 31 independentes e 8 dependentes dos 2 de auth. O pouso posterior está em app/docs/RELATO-ARQUIVO.md:34117.	-
O187	NAO-ACONTECE	bin/gerar_mapa_juizes.py:38 gera mapa documental. Fechamento é família catalogada em :18.	-
O196	ACONTECE	app/ponto/management/commands/recalcular_fechamento.py:57 fotografa só o mensal. app/ponto/services/fechamento.py:1425 também lavra DiaPago.	-
```

## 11/12 17:00 · sessao 6a6c69d72d37 · - · - · origem=Ronald (tmux)

```tsv
id	veredito	prova	sonda_se_medir
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	MEDIR	app/core/regua_cct.py:182; app/ponto/models.py:416. Diferença paga/devida [nao verificado].	10/2026: comparar CelulaDia.ata, FechamentoMensal.horas_noturnas e motor pela regra do grupo. Devido maior confirma diferença; igualdade afasta no recorte.
BREAKER-COSMETICO-DISPARA-SEM-CONTADOR	NAO-ACONTECE	app/core/service_class.py:70. HE veio do contexto do achado. A contagem pedida é de 503 em rotas cosméticas.	-
CODEX-BANCO-DIRETO	ACONTECE	bin/codex_pergunta.sh:877 delega a sonda ao Code e :883 raspa; bin/sonda_leitura.sh:42 usa o papel leitor comum. Falta a via direta dedicada.	-
HJ-INGESTAO-0511	MEDIR	app/chamados/services/tarefa_do_dia.py:1226. Unidades e conferência dos 56 relatos [nao verificado].	11/2026: Colaborador.id + CelulaDia.data dos HJ pseudonimizados; conferir tarefa_do_dia. Correspondência única fecha unidade, falta ou ambiguidade deixa pendente.
ESPURIA-E-O-QUE-E	MEDIR	app/ponto/services/cartorio.py:813 mede razões lavradas; app/ponto/views.py:175 oferece decisão HE. Resíduo atual [nao verificado].	11/2026: CelulaDia.ata (n_orfas, razoes_orfas, lampadas) e DecisaoHE vigentes; contar dias por classe. Resíduo sem decisão mantém aberto, zero encerra o censo.
DEPLOY-RESPAWN-SEM-PORTAO	ACONTECE	app/gunicorn.conf.py:21 mantém timeout; :36 desliga só reciclagem por contagem. bin/deploy.sh:308 confirma que worker novo importa a árvore viva.	-
AUDITORIA-TRAVAS-POS-RESET-PADRAO-NA	NAO-ACONTECE	bin/tests/test_lei_akita.sh:152 e :350. Selo classifica paths de commits; txt é a extensão do aval de auditoria.	-
ACHADO-POR-CASA-TOKEN-EM-PROSA	NAO-ACONTECE	bin/achado_por.py:30 e :66. Token é literal no texto do commit; a regra cobra trailer de atribuição.	-
AUDITORIA-0911	MEDIR	app/chamados/models.py:2938 e app/chamados/services/materializacao.py:603. Contagens e dossiês atuais [nao verificado].	10/11 de 2026: PerguntaDisputa.data_evento,motivo,via_resolucao + CelulaDia.ata + Ausencia.status. Contar por causa, incluindo col39/94/50; positivo mantém a classe, zero encerra.
CAL-RODAPE-E-PDF-SEM-CERTIDAO	ACONTECE	app/colaboradores/services/calendario.py:928 conta o rodapé; app/relatorios/furos_pdf.py:11 e :56 deixam sem_certidao na cor padrão.	-
AVISO-ENTRADA-ANTECIPADA	NAO-ACONTECE	app/docs/BACKLOG.md:1273 e app/api/views.py:813. “Faltam” é tempo até a entrada; o pedido só muda a mensagem da resposta.	-
AVISO-ESPURIA-JANELA (desenho)	NAO-ACONTECE	app/docs/BACKLOG.md:1274 e app/api/views.py:813. “Folha” identifica quem aprova o desenho do aviso no app.	-
```

## 11/12 17:00 · sessao 06ae01f247e4 · - · - · origem=Ronald (tmux)

```tsv
id	veredito	prova	sonda_se_medir
PORTAO-FATURAMENTO-RESTO	ACONTECE	bin/gerar_estado.py:420 publica os dois placares, sem o N/15 e a sequência exigidos em app/docs/LEIS.md:141.	-
O285	ACONTECE	bin/simular_folha.sh:73 força recálculo na sombra. app/folha/management/commands/simular_folha.py:123 grava e :130 oferece leitura.	-
O293	ACONTECE	app/folha/porta_export.py:798 separa as falhas. :817 grava a soma e :819 monta detalhe sem as duas parcelas.	-
O294	MEDIR	[nao verificado] app/folha/models.py:75 e app/folha/services/vigia_txt.py:253 dão a comparação, sem atribuir o episódio histórico.	11/2026 emp4: ExportacaoDominio.conteudo vigente × TXT do FechamentoMensal. 0270→0243 confirma recidiva, igual limpa o recorte, sem exportação é inconclusivo.
O299	NAO-ACONTECE	bin/gerar_backlog_topo.py:31 rotula obras. “Dinheiro” está na nota de escopo em app/docs/BACKLOG.md:1770.	-
O301	NAO-ACONTECE	app/ponto/tests/test_o280_bateria_da_lei.py:1114 guarda IDs de testes. “Dinheiro” está na nota de escopo em app/docs/BACKLOG.md:1772.	-
O302	NAO-ACONTECE	bin/suite.sh:895 executa testes. “Dinheiro” está na nota de escopo em app/docs/BACKLOG.md:1773.	-
O303	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:3062, :3204 e :3526 carimbam períodos fechados. “Segurança” é o invariante para o selo de testes em app/docs/BACKLOG.md:1774.	-
CITACAO-POR-LINHA-DERIVA	NAO-ACONTECE	app/docs/BACKLOG.md:1793 cita “fechamento” como trecho do código localizado por referência antiga. A obra trata de citações.	-
TRAVA-FILA1-STRING-E-TRUTHY	NAO-ACONTECE	bin/gerar_avais.py:60 ordena avais. “Export” é o ID de exemplo e “falta” refere-se à guarda da fila em app/docs/BACKLOG.md:1811.	-
CELULA-DE-ESTADO-TEM-FORMA	NAO-ACONTECE	bin/hook_stop_fila1.py:427 lê a forma do backlog. “Fechamento” é estado da obra e “falta” é a guarda de formato em app/docs/BACKLOG.md:1812.	-
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	ACONTECE	bin/snapshot_relavratura_10_2026.py:31 e bin/restore_relavratura_10_2026.py:81 usam lista fixa, omitindo os carimbos de app/ponto/services/fechamento.py:1411.	-
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	MEDIR	[nao verificado] app/core/services/aplicacao_convencao.py:120 admite criar ativo. app/core/regua_cct.py:363 ignora aplicação de empresa fora do regime CCT.	11/2026: core_aplicacaoconvencao ativo, empresa.regime_trabalhista≠cct e convenção vigente em novembro. >0 confirma cadastro ativo ignorado, 0 limpa o recorte.
```

## 11/12 16:58 · sessao e823c764a224 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 16 | proximo: rodar sondas de 10 e 11 | onde: bin/codex_pergunta.sh:10

```tsv
id	numero	fonte	veredito	prova
JUIZ-DE-DONO-DO-DIA	394 dias-colab em 787 perguntas vivas no censo publicado. Colabs distintos sem dono publicado em 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:49373, app/docs/BACKLOG.md:1231, app/escala/services/cadastro_realidade.py:1245
O54	4 dias-colab atribuídos na competência 11. Outra triagem nomeia 2 colabs em 2 dias de novembro civil. União, resíduo da frota e delta atribuível no TXT [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO.md:696,1612, app/core/espelho_verdade.py:76, app/folha/porta_export.py:26
PRE-MAPA-E4D	25 campos, 1.697 leitores detectados, 1.588 descobertos, 48 perguntas e 25 portas. Zero alteração de produção pelo instrumento. Execução histórica rc=0 e zero erro de parse. Reprodução nesta cópia [nao verificado]	RELATO + BACKLOG	SAIDA-SIMPLES	app/docs/RELATO-ARQUIVO.md:48490,48491,48493,48494,48495,48518,48519, app/docs/BACKLOG.md:2556
JV1-MERGE-FILA	7/7 empresas no corte 21 na medição registrada. Efeito do resíduo dos cortes 2/28 em colabs, dias e rubricas de 10/11 [nao verificado]	código + sonda	PENDENTE-SONDA	app/ponto/services/fechamento.py:793,803,815,854, app/docs/BACKLOG.md:2774
FIO-E0-V4-E3-LEITORES	232 dias-colab no universo histórico. BACKLOG registra absorção por 90f3fa66b. Colabs distintos e dias na divergência atual [nao verificado]	BACKLOG + sonda	PENDENTE-SONDA	app/docs/BACKLOG.md:2542,2553, app/docs/RELATO-ARQUIVO.md:46560, app/chamados/services/tarefa_do_dia.py:876
SILENCIO-VENCIDO-VOLTA	12 chamados vencidos no censo inicial, 11 em outra medição da coorte. Identidade das coortes, colabs distintos e dias em 10/11 [nao verificado]	BACKLOG + RELATO + sonda	PENDENTE-SONDA	app/docs/BACKLOG.md:915, app/docs/RELATO-ARQUIVO.md:46533, app/chamados/services/painel.py:190,328, app/chamados/services/verbos.py:51
O10	16 lançamentos, 12 aprovados e 33,22 h na 0200 na prévia histórica. Em 11 há 12 registros-dia classificados como ausência por troca aprovada. Colabs distintos e erro atribuível no TXT de 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:16325,19789,46683, app/ponto/portas/celula.py:819, app/folha/export.py:224,310
O58	1.709 espelhos livres sem hash no censo histórico. Total sem hash 1.716/1.720, contando 7 emitidos por competência. Colabs distintos e dias de emissões livres em 10/11 [nao verificado]	RELATÓRIOS-PLANO + sonda	PENDENTE-SONDA	app/docs/RELATORIOS-PLANO.md:464, app/relatorios/models.py:49, app/relatorios/services.py:112
O243	5/7 famílias com censo declarado. Faltam ausência/férias e folha/export. Placar estrutural publicado 19/20. Zero impacto direto na folha pelo censo. Top 30 por duração e certidões de equivalência [nao verificado]	censo da cópia + RELATO	SAIDA-SIMPLES	bin/esmeril_familias.py:3,35,55, app/docs/RELATO.md:1060, app/docs/BACKLOG.md:1658
INTERVALO-DECLARADO	84 colabs, 132 dias e 131,4 h de intra indenizada na competência 10. Efeito exato de cada aprovação e erro no TXT [nao verificado]	CORTES + BACKLOG	OBRA	app/docs/CORTES.md:424, app/docs/BACKLOG.md:1688, app/chamados/services/validacao.py:811
INTERMITENTE-K-FORA-DO-DNA	A largura tem 2, 4 ou 6 marcos. Colabs e dias históricos que mudam de largura quando o template ganha ou perde uma pausa [nao verificado]	código + sonda	PENDENTE-SONDA	app/escala/utils.py:1441,1483,1519, app/docs/BACKLOG.md:1712
O277	Intermitente em 10 então aberta: 3 colabs, 3 dias e 35,64 h de dobra. O histórico documenta 24,60 h pagas a 2 colabs em competência exportada. SDF e conciliação por rubrica com o TXT de 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:902,904,45028, app/docs/BACKLOG.md:1747,2489, app/docs/CORTES.md:624
JANELA-DO-NOTURNO-CRAVADA	Janela fixa de 22h a 05h. Os 3.057 dias publicados misturam posição da pausa e regra noturna. Colabs, dias e delta isolado da rubrica 0025 [nao verificado]	código + RELATO + sonda	PENDENTE-SONDA	app/ponto/motor_calculo_v2.py:99,1089, app/core/models.py:72, app/docs/BACKLOG.md:1832, app/docs/RELATO.md:58
TOLERANCIA-SEM-LEITOR	Fixture semanal de 0 para 15 min de HE. Colabs, dias e delta de atraso e HE na frota de 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/core/models.py:59, app/core/regua_cct.py:72, app/ponto/motor_calculo_v2.py:2259,3464, app/docs/RELATO.md:1157,1158,1165
ESMERIL-SEM-BORDA	10 sítios no inventário de janelas. Colabs e dias efetivamente perdidos ou duplicados em 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:47581, app/ponto/turnos.py:2931, app/ponto/services/dia_do_colab.py:57, app/ponto/services/abriu_nao_bateu.py:165
ESMERIL-SEM-DIAS-PREVISTOS	2 colabs e 9 dias excedentes na amostra histórica da competência 08. Frota e eventual efeito no TXT de 10/11 [nao verificado]	RELATO + sonda	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:47572,47586, app/ponto/services/fechamento.py:1291,1329, app/docs/BACKLOG.md:2270
```

As sondas usam a janela de apuração de cada empresa e contam pares `(colab, dia)`. `10+11` deduplica os colaboradores entre competências. No cruzamento com o TXT, a rubrica é mensal. O delta mensal e a atribuição a um dia precisam de provas próprias. Execução das sondas [nao verificado]. `app/ponto/janelas.py:22,66`, `app/folha/export.py:224,310,661`, `bin/codex_pergunta.sh:21`, `bin/sonda_leitura.sh:235`.

```python
# JUIZ-DE-DONO-DO-DIA
# app/chamados/models.py:4058, app/chamados/juizes.py:971,
# app/escala/services/cadastro_realidade.py:1245
from django.utils import timezone
from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa as P
from colaboradores.models import Empresa
from escala.services.cadastro_realidade import dias_na_lista, lista
from ponto.janelas import janela_fechamento

agora = timezone.now()
donos = dias_na_lista(lista(agora=agora, falha_da_c5_sobe=True))
total = set()
for mes in (10, 11):
    sem_dono = set()
    for empresa in Empresa.objects.only("dia_inicio_competencia"):
        janela = janela_fechamento(mes, 2026, empresa)
        perguntas = P.objects.filter(
            P.q_vivas(), colaborador__empresa=empresa, data_evento__range=janela,
            conversa=False, via_resolucao__in=(P.VIA_ADESAO, P.VIA_CADASTRO_FOLGA),
        ).select_related("colaborador__empresa", "disputa", "chamado_destino", "celula")
        for p in perguntas:
            if pergunta_viva(p, agora=agora):
                chave = p.colaborador_id, p.data_evento
                if donos.get((chave[0], str(chave[1]))) not in ("CADASTRO", "BATIDA", "ESTRUTURA"):
                    sem_dono.add(chave)
    total |= sem_dono
    print(mes, "sem_dono_na_lista", len({c for c, _ in sem_dono}), len(sem_dono))
print("10+11", len({c for c, _ in total}), len(total))
```

```python
# O54
# Triagem da E3: divergência estrutural no E6 também vista no espelho x DiaPago.
# A identidade causal O54 continua [nao verificado] sem a triagem da geometria.
# app/ponto/management/commands/e6_oraculo.py:328,365,378
# app/folha/porta_export.py:113, app/folha/export.py:310,795,1100
from collections import Counter
from django.utils import timezone
from colaboradores.models import Empresa
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, montar_linhas_export,
)
from folha.porta_export import dias_fora_do_dia_pago
from ponto.janelas import janela_fechamento
from ponto.management.commands.e6_oraculo import (
    InsumosDoDono, diferenca_e_a_janela_declarada, minutos_do_espelho,
)
from ponto.models import FechamentoMensal
from ponto.services.espelho import espelho_do_colab

agora = timezone.now()
hoje = timezone.localtime(agora).date()
total = set()
for mes in (10, 11):
    pares, sem_txt = set(), set()
    soma = Counter()
    for empresa in Empresa.objects.filter(ativa=True):
        ini, fim = janela_fechamento(mes, 2026, empresa)
        candidatos = {}
        fechamentos = FechamentoMensal.objects.filter(
            colaborador__empresa=empresa, mes=mes, ano=2026,
        ).select_related("colaborador__empresa")
        for f in fechamentos.iterator():
            c = f.colaborador
            esp = espelho_do_colab(c, hoje, ini, fim, agora=agora)
            ins = InsumosDoDono(c, ini, fim, hoje, espelho=esp, agora=agora)
            divergencias, motivo = dias_fora_do_dia_pago(c, mes, 2026, ini, fim)
            if motivo:
                continue
            lavrado = {r["dia"] for r in divergencias}
            for dia in esp["dias"]:
                d = dia["data"]
                chave = str(d)[:10]
                if chave not in lavrado or dia.get("isencao") or dia.get("ausencia") is not None:
                    continue
                minutos, _ = minutos_do_espelho(dia)
                if minutos is None:
                    continue
                delta = ins.oraculo.minutos.get(chave, 0) - minutos
                if abs(delta) > 10 and not diferenca_e_a_janela_declarada(delta, dia):
                    if ins.dono(d) == "ESTRUTURA":
                        pares.add((c.pk, d))
                        candidatos[c.pk] = (c.codigo_dominio or "").strip().zfill(10)
        if not candidatos:
            continue
        vigente = competencia_entregue(empresa.pk, mes, 2026, registro=True)
        if not vigente or (not vigente.conteudo and vigente.total_linhas):
            sem_txt.update(candidatos)
            continue
        antes = agregar_export_dominio(vigente.conteudo.splitlines())
        depois = agregar_export_dominio(montar_linhas_export(empresa, mes, 2026)[0])
        codigos = {r.codigo_fopag.zfill(4) for r in _rubricas_map(empresa).values()
                   if r.tipo == "horas"}
        for mat in set(candidatos.values()) - {"0000000000"}:
            for rubrica in codigos:
                soma[rubrica] += depois.get(mat, {}).get(rubrica, 0) - antes.get(mat, {}).get(rubrica, 0)
    total |= pares
    print(mes, "candidatos", len({c for c, _ in pares}), len(pares), "sem_txt", len(sem_txt),
          "gravado_atual_menos_txt_h", {k: v / 100 for k, v in soma.items() if v})
print("10+11", len({c for c, _ in total}), len(total))
```

```python
# JV1-MERGE-FILA
# app/ponto/services/fechamento.py:627,647,804,815,859
# app/ponto/services/espelho.py:52, app/folha/export.py:419
from collections import Counter
from unittest.mock import patch
from colaboradores.models import Empresa
from core import feriados
from escala.alimentacao import celulas_do_periodo
from folha.export import eventos_do_fechamento_da_competencia
from ponto.janelas import corte_da_empresa
from ponto.services import fechamento as f
from ponto.services.espelho import somar_periodos

ler_feriados, apurar = feriados.feriados_do_colab, f.apurar_por_fatia
extremas = [e.pk for e in Empresa.objects.only("dia_inicio_competencia")
            if corte_da_empresa(e) in (2, 28)]
total = set()
for mes in (10, 11):
    ids = list(f.universo_da_competencia(mes, 2026).filter(
        empresa_id__in=extremas).values_list("pk", flat=True))

    def rodada(incluir_bordas):
        dias = {}

        def bordas(c, ini, fim, **kw):
            if incluir_bordas and kw.get("celulas") is not None:
                for d in (ini, fim):
                    kw["celulas"].update(celulas_do_periodo([c.pk], d, d))
            return ler_feriados(c, ini, fim, **kw)

        def captar(c, ini, fim, *args, **kw):
            ap = apurar(c, ini, fim, *args, **kw)
            for d in set(ap.resultado.dia_da_jornada.values()):
                if ini <= d <= fim:
                    dias[c.pk, d] = somar_periodos(ap.resultado, dentro=(d, d))
            return ap

        with patch.object(feriados, "feriados_do_colab", bordas), patch.object(f, "apurar_por_fatia", captar):
            r = f.recalcular_fechamento_mes(
                mes, 2026, colaborador_ids=ids, somente_leitura=True,
                calcular_devido=True, retornar_objeto=True, propagar_falha=True,
            ) if ids else {}
        return dias, {i: dict(eventos_do_fechamento_da_competencia(x)) for i, x in r.items()}

    d0, r0 = rodada(False)
    d1, r1 = rodada(True)
    pares = {k for k in d0.keys() | d1.keys() if d0.get(k) != d1.get(k)}
    afetados = {c for c, _ in pares}
    soma = Counter()
    for c in r0.keys() & r1.keys():
        for rubrica in r0[c].keys() | r1[c].keys():
            delta = round(r1[c].get(rubrica, 0) - r0[c].get(rubrica, 0), 2)
            if delta:
                afetados.add(c)
                soma[rubrica] += delta
    total |= afetados
    print(mes, len(afetados), len(pares), "sem_par_mensal", len(set(ids) - (r0.keys() & r1.keys())),
          "delta_h", {k: round(v, 2) for k, v in soma.items()})
print("10+11", len(total))
```

```python
# FIO-E0-V4-E3-LEITORES
# SILENCIO-VENCIDO-VOLTA
# O silêncio vencido é subconjunto da divergência. app/docs/RELATO-ARQUIVO.md:46560
# app/chamados/services/painel.py:158,316,328, app/chamados/services/verbos.py:51
# app/chamados/services/tarefa_do_dia.py:876, app/chamados/juizes.py:2668
from collections import defaultdict
from django.utils import timezone
from chamados.catalogo.motor import COBRANCA
from chamados.juizes import competencia_do_chamado
from chamados.models import ChamadoColaborador
from chamados.services.painel import qs_na_fila
from chamados.services.tarefa_do_dia import tarefa_do_dia
from chamados.services.verbos import FORA_DA_LISTA_PADRAO, HISTORICO, particionar_verbos

agora = timezone.now()
base = ChamadoColaborador.objects.filter(status_local__in=COBRANCA).order_by()
contados = set(qs_na_fila(_base=base, agora=agora).values_list("pk", flat=True))
verbos = particionar_verbos(base, agora=agora)["mapa"]
listados = {pk for pk, v in verbos.items() if v not in FORA_DA_LISTA_PADRAO}
grupos = defaultdict(set)
tarefas = {}
for ch in base.filter(pk__in=contados ^ listados).select_related("colaborador__empresa", "celula"):
    comp = competencia_do_chamado(ch)
    if comp is None or comp.ano != 2026 or comp.mes not in (10, 11):
        continue
    par = ch.colaborador_id, comp.dia
    grupos[comp.mes, "divergencia_lista_contador"].add(par)
    if par not in tarefas:
        tarefas[par] = tarefa_do_dia(ch.colaborador, comp.dia, agora)["verbos"]
    if (ch.pk in tarefas[par]) != (ch.pk in contados):
        grupos[comp.mes, "divergencia_tarefa_contador"].add(par)
    if ch.pk in contados and verbos.get(ch.pk) == HISTORICO and ch.silenciado_ate <= agora:
        grupos[comp.mes, "silencio_vencido_omitido"].add(par)

for classe in ("divergencia_lista_contador", "divergencia_tarefa_contador", "silencio_vencido_omitido"):
    a, b = grupos[10, classe], grupos[11, classe]
    for comp, pares in ((10, a), (11, b), ("10+11", a | b)):
        print(comp, classe, len({c for c, _ in pares}), len(pares))
```

```python
# O10
# 0200 no TXT é exposição mensal. SOLO segue sem par comprovado.
# app/ponto/portas/celula.py:819, app/ponto/models.py:328, app/folha/export.py:310,661
from collections import defaultdict
from datetime import date
from functools import lru_cache
from django.db.models import Q
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from folha.export import agregar_export_dominio, competencia_entregue
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.models import Ausencia, DiaPago

@lru_cache(None)
def txt(empresa_id, mes):
    r = competencia_entregue(empresa_id, mes, 2026, registro=True)
    return agregar_export_dominio(r.conteudo.splitlines()) if r and r.conteudo else None

lo, hi = periodo_apuracao(10, 2026, 2)[0], periodo_apuracao(11, 2026, 28)[1]
cartas, pares = set(), set()
trilha = LogAuditoria.objects.filter(acao="trocar_plantao", modelo="Ausencia").filter(
    Q(valor_depois__cedente__data__range=(lo.isoformat(), hi.isoformat())) |
    Q(valor_depois__substituto__data__range=(lo.isoformat(), hi.isoformat())),
)
for reg in trilha.values_list("valor_depois", flat=True):
    for papel in ("cedente", "substituto"):
        lado = (reg or {}).get(papel)
        if lado:
            cartas.add(lado["ausencia_id"])
            pares.add((papel, lado["colaborador_id"], date.fromisoformat(lado["data"])))
pedidos = Ausencia.objects.filter(tipo="troca_de_plantao", data__range=(lo, hi))
for c, d in pedidos.exclude(status="rejeitada").exclude(pk__in=cartas).values_list("colaborador_id", "data"):
    pares.add(("pedido_sem_par", c, d))
colabs = Colaborador.objects.select_related("empresa").in_bulk({c for _, c, _ in pares})
total = set()
for mes in (10, 11):
    grupos = defaultdict(set)
    for papel, c, d in pares:
        if c in colabs:
            ini, fim = janela_fechamento(mes, 2026, colabs[c].empresa)
            if ini <= d <= fim:
                grupos[papel].add((c, d))
    dias_pagos = {(r.colaborador_id, r.data): r for r in DiaPago.objects.filter(
        ano=2026, mes=mes, versao="motor", tipo=DiaPago.TIPO_DIA, colaborador_id__in=colabs)}
    for papel in ("cedente", "substituto", "pedido_sem_par"):
        dias = grupos[papel]
        total |= dias
        ids = {c for c, _ in dias}
        linhas = [dias_pagos[k] for k in dias & dias_pagos.keys()]
        mensal, sem_txt = 0, 0
        for c in ids:
            col = colabs[c]
            arquivo = txt(col.empresa_id, mes)
            sem_txt += arquivo is None
            mat = (col.codigo_dominio or "").strip().zfill(10)
            mensal += (arquivo or {}).get(mat, {}).get("0200", 0)
        print(mes, papel, len(ids), len(dias), "sem_lavra", len(dias - dias_pagos.keys()),
              "sem_txt", sem_txt, {"0200_txt_mensal_h": mensal / 100,
              "folga_trabalhada_h": round(sum(r.horas_folga_trabalhada for r in linhas), 2),
              "adicional_noturno_h": round(sum(r.horas_noturnas for r in linhas), 2),
              "intrajornada_h": round(sum(r.horas_intra_indenizada for r in linhas), 2)})
print("10+11", len({c for c, _ in total}), len(total))
```

```python
# O58
# app/relatorios/models.py:23,32,49,56, app/relatorios/services.py:112
from datetime import timedelta
from django.db.models import Q
from colaboradores.models import Colaborador
from ponto.janelas import janela_fechamento, periodo_apuracao
from relatorios.models import RegistroPDFAuditavel as R

lo, hi = periodo_apuracao(10, 2026, 2)[0], periodo_apuracao(11, 2026, 28)[1]
registros = list(R.objects.filter(
    Q(hash_sha256__isnull=True) | Q(hash_sha256=""),
    tipo=R.ESPELHO_LIVRE, data_inicio__lte=hi, data_fim__gte=lo,
).exclude(colaborador_id=None).values_list("colaborador_id", "data_inicio", "data_fim"))
colabs = Colaborador.objects.select_related("empresa").in_bulk({c for c, _, _ in registros})
total = set()
for mes in (10, 11):
    pares = set()
    for c, a, b in registros:
        if c not in colabs:
            continue
        ini, fim = janela_fechamento(mes, 2026, colabs[c].empresa)
        a, b = max(a, ini), min(b, fim)
        pares.update((c, a + timedelta(days=i)) for i in range((b - a).days + 1))
    total |= pares
    print(mes, len({c for c, _ in pares}), len(pares))
print("10+11", len({c for c, _ in total}), len(total),
      "colabs_sem_empresa_atribuivel", len({c for c, _, _ in registros} - colabs.keys()))
```

```python
# INTERVALO-DECLARADO
# Complemento ao censo de 84 colabs. Mede a ATA atual e a lavra após validação.
# Antes/depois da mesma validação e histórico de retorno no ato [nao verificado].
# app/escala/models.py:1663,1791, app/ponto/marcos.py:12,20
# app/chamados/services/validacao.py:811, app/ponto/models.py:340
from chamados.models import DecisaoPergunta
from colaboradores.models import Empresa
from escala.models import CelulaDia
from ponto.janelas import janela_fechamento
from ponto.marcos import chaves_de_ocorrencia, estado_da_lampada
from ponto.models import Batida, DiaPago

for mes in (10, 11):
    abertas, validadas = set(), set()
    for empresa in Empresa.objects.only("dia_inicio_compe

[truncado em 20000 de 37861 caracteres]

_12026 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
