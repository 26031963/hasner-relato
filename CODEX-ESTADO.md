# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:29** · publicado em **18/12/2026 17:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:29 · sessao c204e3fe4010 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas | feita 24 | absorvida 20 | divida 36 (dinheiro 12) | morta 2 | sem prova 17 | proximo: priorizar as 12 dividas de dinheiro e sondar as 17 sem prova | onde: app/docs/BACKLOG.md:1905

Os commits são os registrados nos anexos ou nos documentos da cópia. A confirmação independente do histórico Git e dos resultados em produção permanece [nao verificado]. [nao verificado]

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 1905 | RAIA-DO-CONTRATO-20-NOITE | FEITA | Três pousos: 15e3031d5, 87b42b45e e 83c9e1c60. `detectar_vinculo_divergente.py:48`, `detectar_par_relampago.py:240`, `ponto/models.py:60`. | — | nao |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | `config/crons_duracao.json:21,127` declara 30 s, mas `bin/crons_duracao.py:114` conserva amostra antiga. Remedição específica [nao verificado]. Sonda das durações posteriores ao pouso basta. | — | nao |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SEM PROVA | `ponto/services/cartorio.py:2295-2315` encadeia marcos noturnos, ainda pelas lâmpadas da ata. Persistência dos casos [nao verificado]. Sonda comparando ata, turno e cobrança basta. | — | nao |
| 1915 | PAR-COMPLETO-ROTA-A | FEITA | `ponto/turnos.py:2163-2177` exige ambas as PKs no mesmo turno. Caso de dois turnos no mesmo dia em `test_revisar_par_relampago.py:688`. | — | nao |
| 1917 | ESMERIL-7-ACHADOS | DIVIDA | Permanecem os sete sítios sem chamador de produção: `vigia_ausencia.py:246`, `ausencia.py:1290`, `catalogo/ausencias.py:208`, `folha/export.py:201`, `porta_export.py:873`, `fechamento.py:1927`, `retrato_folha.py:1512`. | nao | nao |
| 1921 | SELFIE-RETRO-SEM-ULTIMA-BATIDA | FEITA | `marcar_foto_ausente_retro.py:98-103` grava `ultima_batida`; `api/foto_recebida.py:44` casa pela FK `batida_origem`. | — | nao |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SEM PROVA | `BACKLOG.md:1923` pede remedição. Estoque atual [nao verificado]. Sonda DiaPago contra minutos previstos da ata, comp. 10, com dono por caso, basta. | — | nao |
| 1930 | ATA-X-TURNO-PAUSA | DIVIDA | `escala/utils.py:599-605` ainda permite desalojar batida com papel atribuído pelo juiz do par. Caso literal atual [nao verificado]. | sim | nao |
| 1939 | DESCARTADAS-SEM-LEITOR | DIVIDA | `api/hora_do_aparelho.py:156` mantém contador sem leitor, identificado também em `bin/esmeril_batida_censo_de_hoje.txt:15`. | nao | nao |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | DIVIDA | `ponto/services/espelho.py:46,213`, `faltas_de_hoje.py:35` e `ponto/turnos.py:2552,2571` escolhem ativo diretamente. O último pode alterar o tipo gravado em `api/views.py:577,661`. | sim | nao |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | SEM PROVA | `bin/tests/test_import_tardio_contra_o_ar.sh:23` e `bin/import_tardio_contra_o_ar.py:45` dependem do deploy.stamp. Instabilidade atual [nao verificado]. Sonda de host comparando laço e execução isolada basta. | — | nao |
| 1951 | EMPRESA-ID-ISDIGIT | FEITA | `relatorios/views.py:1592` exige `isdecimal()` e `isascii()` antes de converter para inteiro. | — | nao |
| 1954 | FICHA-LE-O-CARIMBO | DIVIDA | `colaboradores/services/ficha.py:126-129` ainda chama o juiz sem fornecer a célula. | nao | nao |
| 1957 | DOIS-DESTINOS-NA-LINHA | DIVIDA | `escala/services/regua_na_lista.py:38` e `ponto/services/esmeril_espelho.py:243` consultam juízes distintos, apresentados em `cadastro_realidade.py:1083`. | nao | nao |
| 1958 | BUG-LASTRO-VAI-E-VOLTA | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA absorve o caso em `BACKLOG.md:1884`, commit bdfad18f. | — | nao |
| 1959 | BUG-LASTRO-CLASSE-2 | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, absorção expressa em `BACKLOG.md:1884`. | — | nao |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | DIVIDA | `bin/gerar_diagrama.py:15-16` usa saas_core fixo; `core/tests/test_selo_diagrama_do_codigo.py:47` manda executar o atalho. | nao | nao |
| 1964 | DEPLOY-AGENDADO-LISTAR-OCTAL | FEITA | `bin/deploy_agendado.sh:92` força base decimal. | — | nao |
| 1968 | CARIMBO-DA-CONVENCAO | FEITA | `fechamento.py:346`, `espelho.py:1392`, `templates/ponto/espelho.html:28` e `pdf_espelho.py:425` publicam fonte por fatia. | — | nao |
| 1969 | REGUA-VOLTA-VIGILANTES | FEITA | `core/services/aplicacao_convencao.py:76-96,126-132` exige motivo novo e grava trilha. Ato registrado em `PROMPTS.md:1457`. | — | nao |
| 1973 | V-FASE-FILA-DONO-DEPENDE-DA-JANELA | ABSORVIDA | V-FASE-DONO-AS-OF, `BACKLOG.md:1976`. | — | nao |
| 1975 | V-FASE-FILA-MIUDOS | DIVIDA | `chamados/services/proposta_no_fio.py:70` seleciona somente a primeira proposta; `cadastro_realidade.py:480-484` lê aplicabilidade da última lavra. | nao | nao |
| 1976 | V-FASE-DONO-AS-OF | FEITA | `e6_oraculo.py:174-179` consulta cobertura histórica; `fase_12x36.py:151-195` contempla relavra por mudança. | — | nao |
| 1979 | AUDIT-[nome]-0311 | FEITA | O pedido de registro, incluindo as duas lacunas, está cumprido em `BACKLOG.md:1979`. | — | nao |
| 1981 | F3-RECORTE-E-CAUDA | FEITA | Medida A publicada em `BACKLOG.md:1981`; leitor B consulta D4 em `relatorios/furos.py:62-68,122-138`. | — | nao |
| 1983 | NOITE-0411 | ABSORVIDA | Ordem substituída por MANHA-0511, `BACKLOG.md:1984`. | — | nao |
| 1986 | ORDEM-VIVA-2811-1200 | ABSORVIDA | ORDEM-VIVA-2811-1310, `BACKLOG.md:1987`. | — | nao |
| 1987 | ORDEM-VIVA-2811-1310 | ABSORVIDA | ORDEM-VIVA-2811-1320, `BACKLOG.md:1988`. | — | nao |
| 1988 | ORDEM-VIVA-2811-1320 | ABSORVIDA | ORDEM-VIVA-2811-1350, `BACKLOG.md:1989`. | — | nao |
| 1989 | ORDEM-VIVA-2811-1350 | ABSORVIDA | ORDEM-VIVA-2811-1355, `BACKLOG.md:1990`. | — | nao |
| 1990 | ORDEM-VIVA-2811-1355 | ABSORVIDA | ORDEM-VIVA-2811-1400, `BACKLOG.md:1991`. | — | nao |
| 1991 | ORDEM-VIVA-2811-1400 | ABSORVIDA | ORDEM-VIVA-2811-1405, `BACKLOG.md:1992`. | — | nao |
| 1992 | ORDEM-VIVA-2811-1405 | ABSORVIDA | ORDEM-VIVA-2811-1450, `BACKLOG.md:2052`. | — | nao |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | `reparar_passivo_desligamento.py:19-26` mantém somente dry. Necessidade de aplicar o passivo [nao verificado]. Sonda de estoque basta para medir; decisão de aplicação resolve a condição. Merge b4ba47a7c, 18/12. | — | sim |
| 2049 | OS6-B53B-O222-COMPOR | FEITA | `BACKLOG.md:2187` registra merge a062568df, 04/12. `cartorio.py:2228-2240` integra CSF à releitura; `:1144-1148,1199-1214` mantém B5.3b e O222. | — | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | SEM PROVA | `PROMPTS.md:3234` prescreve a conduta. Adesão e frequência dos compacts [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2053 | PUXA-JA-2811-1405 | FEITA | A abertura dos dois trabalhos está registrada em `BACKLOG.md:2053` e bb3c2d285. | — | nao |
| 2055 | TRAVAS-SEM-MEMORIA | DIVIDA | `bin/suite.sh:330-345` aceita motivo pre-opus sem conferir PRONTO da obra. O recorte de T2 está em `BACKLOG.md:2060`. | nao | nao |
| 2057 | CODEX-N-VAGAS-SIMPLES-2211-1724 | ABSORVIDA | FAXINA-E-N4, `BACKLOG.md:2319`. Fonte versionada `bin/codex_vagas.conf:1` declara quatro vagas. | — | nao |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | `BACKLOG.md:2058` registra devoluções e aprovação de rascunho. Adoção final [nao verificado]. Conferência documental do texto aprovado com a porta basta. | — | nao |
| 2060 | TRAVAS-T2-AVAL-LE-A-COPIA | FEITA | O registro solicitado, com as exclusões de escopo, está em `BACKLOG.md:2060`. | — | nao |
| 2063 | ORDEM-VIVA-0811 | ABSORVIDA | ORDEM-POS-E4A2 substitui a sequência de construção, `BACKLOG.md:1985`. | — | nao |
| 2064 | F3-PORTA-E-CRON-PRAZO | FEITA | `reatar_beco_folga_ao_limbo.py:28,74-91,118`, pouso registrado em `BACKLOG.md:2802`; `crons.py:908-924`; feriado injetado em `motor_calculo_v2.py:1077-1085`. Prazo pelo commit e80fafcfb. | — | nao |
| 2074 | R1-E6PLACAR-2O-NUMERO | DIVIDA | `bin/gerar_estado.py:146,165-175` continua publicando `e6_placar.json` abaixo do R1. | nao | nao |
| 2075 | R1-ROTULOS-FILA | DIVIDA | `bin/gerar_estado.py:44-57` usa máximo das datas da glob; `core/placar_estrutural.py:120-122,133` mantém rótulo PRODUCAO para medida SOMBRA. | nao | nao |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `BACKLOG.md:2077` registra cobertura False. Cobertura integral [nao verificado]. Sonda da sombra com DIFF 10/11 por rubrica, dono e exportadas basta. | — | nao |
| 2079 | V3-ALIMENTACAO-VAZIA | DIVIDA | `alimentacao.py:530-549` limita universo; `dia_pago.py:344-353` recusa campos vazios; `fechamento.py:1545-1555` registra e prossegue. | sim | nao |
| 2083 | H12-DEMISSAO-NA-JANELA | FEITA | `folha/export.py:54-60,983-987` condiciona a rescisão à data-limite da janela. | — | nao |
| 2084 | H06-FALTA-PELA-GRADE | FEITA | `chamados/services/materializacao.py:1107-1113,1146-1153` usa derivação pela grade, retirando o 720 fixo. | — | nao |
| 2087 | BATERIA-DINHEIRO | DIVIDA | `core/placar_estrutural.py:74-101` mantém bateria PARCIAL, declarada para uma família. | nao | nao |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | DIVIDA | `core/constants.py:13-18` lê flag atual sem data; `cartorio.py:1392-1393` reutiliza o resultado na janela. | sim | nao |
| 2092 | BO-[nome]-0511-CENSO | SEM PROVA | Fonte G1–G6 indicada em `BACKLOG.md:2092`, conteúdo [nao verificado]. Com o relatório privado disponível, sonda de leitura do banco basta. | — | nao |
| 2097 | MEDE-CLEAR-X-COMPACT | SEM PROVA | `bin/orcamento_contexto.py:391` mede pisos; comparação de sete dias de `BACKLOG.md:2097` [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2100 | O169-ATA-VAZIA-FOLGA | DIVIDA | `cluster_espurio.py:27` já consulta juiz primeiro, mas `test_o169_cluster_nao_fecha_por_idade.py:107-111` fornece ata com insumos. Falta o caso combinado solicitado. | nao | nao |
| 2102 | O169-LIMIAR-15-DUPLO | DIVIDA | `escala/orfa_classe.py:16-22` e `ponto/services/cluster_espurio.py:37` ainda mantêm o limiar duplicado. | nao | nao |
| 2107 | H12H06-B-COMPLEMENTO | ABSORVIDA | LEI-H12H06-B-A, `BACKLOG.md:2108`. Leitores migrados em `fechamento.py:925-931`, `efeito_ausencia.py:48,55`, `credito_parcial.py:30`. | — | nao |
| 2109 | H12H06-B-PAUTA-08 | FEITA | `pauta_pago_x_devido_exportada.py:28-32,198-226` implementa a porta. Commit 967d48211; execução dos seis casos [nao verificado]. | — | nao |
| 2110 | PAUTA-08-FILA-OPUS | DIVIDA | `pauta_pago_x_devido_exportada.py:283-293` pula pauta feita individualmente, podendo cancelar filha de cabeça feita; usuário sistema fora do atomic em `:197-198`. | nao | nao |
| 2118 | CL14-FERIADO | SEM PROVA | Casos de frota em `BACKLOG.md:2118`. Resultado dos quatro dias após FERIADO-UM-JUIZ [nao verificado]. Sonda da célula, feriado e rubrica basta. | — | nao |
| 2120 | RESPOSTA-P4-TRAVA-N-2211-0845 | ABSORVIDA | P4-SYNC-FERIADO e MAPA-TRAVAS, `BACKLOG.md:2200-2201`. | — | nao |
| 2121 | SUITE-OOM-FAIL-FAST-2211-0852 | ABSORVIDA | SUITE-OOM-ESTADOS-ANTES-2211-1025 e WATCHDOG-NOS-LANCADORES, `BACKLOG.md:2202,2204`. | — | nao | [nao verificado]
| 2122 | HOOK-COBRA-OBRA-CONGELADA | ABSORVIDA | SIMPLIFICA-V3-2211-1726, `BACKLOG.md:2206-2207`; pendência virou aviso em `bin/hook_stop_fila1.py:1925-1931,1971`. | — | nao |
| 2123 | MAPA-F5-2211-0906 | FEITA | Entrega dos sete artefatos e conferência amostral registradas em `RELATO.md:10893-10894`. Conteúdo integral dos artefatos [nao verificado]. | — | nao |
| 2125 | PORTA-CONFERE-TRAVA | FEITA | `chamados/models.py:5321-5328` confere donos; `chamados/juizes.py:1194-1206` usa instância no C20. Merge eb76e7be7. | — | nao |
| 2126 | PORTA-CONFERE-TRAVA-C3 | DIVIDA | `chamados/models.py:2274-2286` lança RecusaDaPorta; `competencia_trancada.py:227-237` chama o fecho antes da pauta, sujeito à interrupção do laço. | nao | nao |
| 2128 | A-TELA-V18-FILA | DIVIDA | `ponto/services/cartorio.py:1223-1224` mantém contagem de protestos em objetos de memória, sem resolver o achado de concorrência. | nao | nao |
| 2131 | REGUA-TICKETS-SO-PADRAO-DE-FATIA | FEITA | `bin/regua_tickets.sh:81-85` exige padrão de fatia e dígito. Merge 0f9029406. | — | nao |
| 2133 | RAIZ-DA-DISPUTA-REAGE-A-REGEN | DIVIDA | `chamados/reconciliador.py:805-819` seleciona células sem acusação; `chamados/juizes.py:1688-1691` conserva pergunta por acusação do dia inteiro. Nova medida registrada em 03/12, `BACKLOG.md:2896`. | nao | sim |
| 2134 | FIO-E0-V4-CARTAO-DIZ-O-FATO | DIVIDA | `chamados/models.py:3020-3049` mantém motivo e FKs sem o acervo completo solicitado; `chamados/juizes.py:2317-2323` recalcula marco esperado. | nao | nao |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | DIVIDA | `regularizacao_ext.py:67-72` omite `fato_de_chao`; `registro_batida.py:202-210` infere True. Falta explicitar a porta e o tratamento da diferença conforme a guarda e a L-113, `LEIS.md:161`. | sim | nao |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | DIVIDA | `core/juizes.py:367-371` ainda descreve data civil da entrada; `motor_calculo_v2.py:2663` mantém fallback civil no dia da jornada. | sim | nao |
| 2138 | SEGREDO-ARGV-VIGIA | DIVIDA | `core/esteira_vigia.py:750-756` injeta DB_PASSWORD no argv do reteste. | nao | nao |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | DIVIDA | `motor_calculo_v2.py:3190-3208` recorta sem mudar saída bruta; `:1138-1143` usa a saída bruta quando base é None. | sim | nao |
| 2140 | VIGIA-IDS-EM-SH | DIVIDA | `core/esteira_vigia.py:740,760-762` lê IDs do log e interpola em `sh -c`. | nao | nao |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | DIVIDA | `motor_calculo_v2.py:3072-3092` mede intra dentro de cada par. `test_o280_bateria_da_lei.py:1655-1677` conserva caso de 60 contra lei 0 em expectedFailure. | sim | nao |
| 2144 | A4-FILA-DO-OPUS | DIVIDA | `dia_decidido.py:479` indexa ESPERA diretamente; `api/views.py:1035` oferece anexo que `ausencia.py:1164` recusa para férias. | nao | nao |
| 2146 | A4-FILA-TEXTO | DIVIDA | A fonte centralizada `dia_decidido.py:148` ainda contém `aguardando decisao do DP`. | nao | nao |
| 2147 | PASTA-HOST-9-RED | SEM PROVA | Os nove vermelhos estão registrados em `RELATO.md:10448`. Estado atual [nao verificado]. Reexecução dos selos no host resolve; sonda somente de banco não basta. | — | nao |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | `LEIS.md:161` e `fechamento.py:39-51` permitem recálculo da 08. Materialização, DIFF e aviso do caso [nao verificado]. Sonda dos itens, FM, trilha e aviso resolve. | — | nao |
| 2151 | E1-PREVISAO-24H | DIVIDA | `escala/models.py:645-669` confere intervalo do template; `:1911-1919` carece de veredito de previsão inválida. Falta juiz completo da célula e contador. | sim | nao |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Porta disponível em `pauta_pago_x_devido_exportada.py:23-26`; a 10 saiu da guarda em `fechamento.py:46-51`. Pauta da 09 e hash [nao verificado]. Sonda de pautas e comparação com hash anterior basta. | — | nao |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Guarda inerte retirada em `BACKLOG.md:2159` e `fechamento.py:46-51`. Resultado v11k e rollback do lote [nao verificado]. Sonda mostra estado final; prova do rollback exige registro do dry. | — | nao |
| 2154 | E1-PREVISAO-LEIS-2511 | ABSORVIDA | E1-PREVISAO-24H reúne o mesmo juiz, porta, lavra retida e contador, `BACKLOG.md:2151`. | — | nao |
| 2155 | E1-INTERMITENTE-PAR-LONGO | DIVIDA | `motor_calculo_v2.py:3868-3882` herda pareamento; `turnos.py:1440-1453` aplica envelope de 26 h sem marcos. A faixa entre 24 e 26 h permanece sem o limite solicitado. | sim | nao |
| 2156 | FILA-DA-TRAVA-2511 | MORTA | Instrumento pontual da sequência de pousos e execução de suite de 25/11, com redv2 superada, `BACKLOG.md:2156`. | — | nao | [nao verificado]
| 2157 | WRAPPER-MODELO-DE-AMEACA-2511 | FEITA | `bin/codex_pergunta.sh:51-59` contém modelo de falha honesta e drenagem. Merge a8623781e. Medida histórica de N=2 [nao verificado]. | — | nao |
| 2160 | QUEIMA-ATE-1800 | MORTA | Ordem pontual de despacho até 18h de 25/11, com execução dos despachos registrada na própria linha, `BACKLOG.md:2160`. | — | nao |
| 2161 | MEDE-PRE-EXPORT-2511 | SEM PROVA | `BACKLOG.md:2161-2163` contém achados da mesa. Universo e entrega integral [nao verificado]. Sonda de leitura do universo e relatório da mesa resolve. | — | nao |
| 2162 | MESA-BOTOES-CEGOS-SEM-TRATADOR | DIVIDA | `modal_fio.html:193,200` envia ações ausentes do despacho `fio.py:745-1019`. O teste `test_corrigir_pergunta_cega.py:55-68` só simula a alteração e a exclusão diretamente. | nao | nao | [nao verificado]
| 2163 | MESA-VALIDA-SEM-BATIDA | DIVIDA | `validacao.py:862-886,912-913` pode anunciar espelho gravado sem verificar existência da batida; `materializacao.py:993-994` aceita carimbo. Casos literais atuais [nao verificado]. | sim | nao |
| 2167 | GUARDA-LE-O-JUIZ | ABSORVIDA | L-113 x DINHEIRO 2 fixa a guarda como cadastro manual, `LEIS.md:161`. `fechamento.py:1932-1944` consulta o juiz da exportação dentro desse escopo. | — | nao |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | DIVIDA | `ponto/views.py:3651-3659` encaminha POST ao veredito; `veredito_celula.py:372-385` verifica tranca e perguntas, sem exigir o predicado de oferta `calendario.py:96`. | sim | nao |
| 2171 | MATERIALIZACAO-HORA-FALTOU-APLICADA | DIVIDA | `materializacao.py:978-994` trata recusas, mas retorna aplicada pelo carimbo `materializada_em` no ramo hora sem conferir fato ou veredito. | nao | nao | [nao verificado]
| 2173 | VIGIA-DO-TMUX | DIVIDA | `bin/keepalive.sh:4-8` mantém empurrão por frase fixa. Falta o vigia de estados, PID e deduplicação descrito em `CORTES.md:665`; construção congelada em `:673`. | nao | nao |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo `~/despertador/acorda_code.sh`, indicado em `BACKLOG.md:2174`. Estado atual [nao verificado]. Sonda de leitura do script e heartbeat externos basta. | — | nao |
| 2176 | FERIADO-BOTAO-CORTADO | FEITA | `_calendario_grade.html:96-104,137` separa ação das marcações roláveis. Merge 627303c71. | — | nao |
| 2177 | FERIADO-BOTAO-FAIXA | FEITA | `_calendario_grade.html:98-105` reserva espaço para faixa; testes em `test_feriado_botao_cortado.py:196,225`. Merge 4f401acdf, 18/12. | — | sim |
| 2178 | FERIADO-NAO-PREVISTO-L086 | ABSORVIDA | FERIADO-UM-JUIZ, `BACKLOG.md:2333`, e L-086, `LEIS.md:120`; juiz do motor em `motor_calculo_v2.py:1017-1037`. Resultado do caso literal [nao verificado]. | — | nao |
| 2179 | RAIZ-DA-DISPUTA-17-SEM-PORTA | FEITA | Merge 7313080f5, 29/11; `fio.py:1240-1251` implementa religação da FK pela porta da costura. Estoque aplicado [nao verificado]. | — | nao |

## Contagem por balde

| Balde | Obras |
|---|---:|
| FEITA | 24 |
| ABSORVIDA | 20 |
| DIVIDA | 36 |
| MORTA | 2 |
| SEM PROVA | 17 |
| **TOTAL** | **99** |

Das 36 dívidas, 12 são de dinheiro e 24 são dos demais escopos, conforme as provas da tabela.

## Lista da DIVIDA

### Dinheiro = sim — 12 obras

| BACKLOG linha | Obra | O que falta |
|---:|---|---|
| 1930 | ATA-X-TURNO-PAUSA | Preservar na ata a pausa reconhecida pelo juiz do par. `escala/utils.py:599`. |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | Migrar leitores diretos de vínculo ativo, inclusive a decisão do tipo da batida. `ponto/turnos.py:2571`. |
| 2079 | V3-ALIMENTACAO-VAZIA | Declarar os dias sem par na alimentação, preservando a recusa de campos sem dono. `alimentacao.py:530`, `dia_pago.py:344`. |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | Ler a isenção vigente na data do fato. `core/constants.py:13`. |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | Explicitar o fato de chão e tratar a diferença da exportada conforme a guarda vigente. `regularizacao_ext.py:67`, `LEIS.md:161`. |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | Eliminar divergências residuais de atribuição do dia da jornada. `motor_calculo_v2.py:2663`. |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | Ancorar a HE noturna na saída efetivamente apurada. `motor_calculo_v2.py:1138`. |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | Computar a pausa gozada entre pares antes de declarar intra suprimida. `motor_calculo_v2.py:3072`. |
| 2151 | E1-PREVISAO-24H | Completar a validação da previsão, o veredito da célula e seu contador. `escala/models.py:645,1911`. |
| 2155 | E1-INTERMITENTE-PAR-LONGO | Resolver o enquadramento dos p

[truncado em 20000 de 23378 caracteres]

## 18/12 17:29 · sessao f56ce76223da · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suite | onde: app/ponto/services/vigia_ausencia.py:50

### Cura

- Retirados o carregamento do usuário, o username da frase e a chave `registrado_por` das ocorrências. Preservados número, datas, janela e link (`app/ponto/services/vigia_ausencia.py:50-75`).
- Os quatro consumidores dispensam a chave removida (`app/pautas/semanal.py:163`, `app/api/views_mensageria.py:1442` e `:2245`, `app/ponto/management/commands/vigiar_familia_ausencia.py:29`).

### RED-CERTO

O novo teste envia o atestado pela API, aprova pelo administrador e verifica a presença da linha antes de testar a ausência do CPF nas seis saídas exigidas (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:238-309`).

**Mutante:** restaurar a leitura do username, o trecho `por <registrador>` e a chave `registrado_por`. Deve cair em `assertNotIn(cpf, texto)`, na linha 308. Execução [nao verificado].

### Ajustes dos selos

- Atualizadas as duas expectativas do A6. Preservada a asserção de ausência de recarga por chave (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:225-230` e `:326-333`).
- Ajustado um terceiro arquivo além dos indicados, pois o selo do Haiku também exigia a chave removida (`app/core/tests/test_haiku_cirurgico.py:142-144`).

Sintaxe Python e `git diff --check` conferidos. Suíte, RED e mutante [nao verificado]. Certificação pendente com Code e opus verificador. [nao verificado]

## 18/12 17:29 · sessao 954195e84d4a · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 41 dívidas reais, 15 com efeito em dinheiro | feita 31 | absorvida 12 | divida 41 (dinheiro 15) | morta 4 | sem prova 11 | proximo: tratar as dívidas de dinheiro e medir os passivos | onde: app/docs/BACKLOG.md:2562–2734

## Cemitério — lote 5 de 6

`passo-depois=sim` indica avanço comprovado após 30/11. Nos demais casos, avanço posterior [nao verificado].

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2562 | E1-FILA-V2-3-A-6 | DIVIDA | `app/chamados/juizes.py:921` mantém leitura direta de disputa.colaborador. O relógio do backfill já usa a borda, `backfill_veredito_lavrado.py:94`. | sim | não |
| 2563 | E1-FILA-OPUS6-FILA | SEM PROVA | `declaracao_texto.py:294` e `disputa_emissao.py:1030` mostram as travas. Sonda de leitura mede acervo, custo SQL e contador. Reprodução do deadlock exige ensaio de concorrência. [nao verificado] | — | não |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | DIVIDA | `app/chamados/models.py:324` e `services/materializacao.py:2367` ainda travam universos locais sem o fecho transitivo comum. | sim | não |
| 2566 | E1-FILA-V2-2-RESIDUOS | DIVIDA | `app/chamados/services/disputa_emissao.py:1133` promete retorno None sem conversão, mas escreve em :1192. Custo SQL [nao verificado]. | não | não |
| 2567 | DEPLOY-PORTAO-RESTOS-V6 | DIVIDA | `bin/deploy.sh:182` aconselha restart em situação que :207 recusa. | não | não |
| 2568 | DEPLOY-EXCLUSAO-ENVELOPE | DIVIDA | `bin/deploy.sh:291` declara proteção por amostragem, com janela de concorrência entre cron e deploy. | não | não |
| 2571 | E3-MATRIZ-DA-RESPOSTA | FEITA | `app/core/portas.py:243` declara Q1/Q2. `test_e3_porta_A_escritor_do_par.py:244` e :261 selam os escritores e mutante. `chamados/models.py:4075` contém o tripwire. | — | não |
| 2572 | E4B-D2-ANCORA-RAIOX | DIVIDA | `app/chamados/services/raiox.py:167` prefere destino vivo. `fio.py:117` devolve destino independentemente desse estado. | não | não |
| 2573 | E4B-D3-ARQUIVAR-PRESCRITOS | SEM PROVA | `app/config/crons.py:1566` mantém cron desligado. Sonda de leitura dos prescritos por dono basta para decidir o alcance. [nao verificado] | — | não |
| 2575 | E3-V15-A-S | FEITA | `app/chamados/services/tarefa_do_dia.py:371` publica ação do admin para fato em ausência sem pergunta viva. | — | não |
| 2577 | E3-X2-NUNCA-JULGADAS | SEM PROVA | `BACKLOG.md:2577` registra o universo antigo. Sonda de leitura dos mesmos dias e vereditos basta. Estoque atual [nao verificado]. | — | não |
| 2578 | E3-COL962-C6-X-LAMPADA | SEM PROVA | `BACKLOG.md:2578`. Sonda de leitura comparando C6 e lâmpada da colaboradora sob o mesmo corte basta. [nao verificado] | — | não |
| 2581 | ORDEM-ATE-O-ZERO | SEM PROVA | `BACKLOG.md:2581` exige três medições em dias distintos e alarme zero. Sondas de leitura nesses cortes resolvem. [nao verificado] | — | não |
| 2582 | INTERMITENTE-SEM-CONVOCACAO | ABSORVIDA | INTERMITENTE-CONVOCACAO-CADASTRO, `BACKLOG.md:1725`, e O10-TROCA-DE-PLANTAO-ENTRA, :2785. Complemento de 04/12 na própria linha :2582. | — | sim |
| 2586 | FIO-E0-V4-E4-RETIRADA-FISICA | MORTA | Rota B, `BACKLOG.md:841`, substituiu a retirada física pela manutenção das colunas como projeção. Campos preservados em `app/chamados/models.py:3050`. | — | não |
| 2587 | FIO-E0-V4-FATO-A03 | DIVIDA | `app/chamados/models.py:2655` executa reabrir_admin sem gravar DP próprio da reabertura. | não | não |
| 2588 | FIO-E0-V4-FATO-A05 | FEITA | `app/chamados/models.py:3886` grava ato físico de validação assinada no instante da assinatura. | — | não |
| 2589 | FIO-E0-V4-FATO-A06 | DIVIDA | `app/chamados/models.py:3949` permite carimbo de identidade sem decisão própria em hipóteses de duplicata. | não | não |
| 2590 | FIO-E0-V4-FATO-A17 | DIVIDA | `app/chamados/services/materializacao.py:992` deriva pendência pelos insumos e :2211 mantém falha pendente sem fato técnico próprio. | não | não |
| 2591 | FIO-E0-V4-FATO-A18 | DIVIDA | `app/chamados/services/materializacao.py:1937` grava motivo e nota da recusa técnica sem ato próprio. | não | não |
| 2594 | FIO-E0-V4-E4B | FEITA | Commit `087fe758a`. `backfill_fio_morto_e4b.py:365` oferece DRY, lista e apply. `fecho_runtime.py:146` contém a porta de fechamento. | — | não |
| 2595 | E4B-C12-DIFF-DE-PAUTA | FEITA | `app/docs/RELATO-ARQUIVO.md:46660` registra DIFF v3, zero Pauta DP e zero fechamento perdido. | — | não |
| 2596 | E4B-FILA-OPUS-C14 | DIVIDA | `backfill_fio_morto_e4b.py:266` lê data_evento cru. `disputa_emissao.py:2132` inclui limbo sem exportada. `e4b_c12_ast.py:255` mantém lacuna no selo. | sim | não |
| 2600 | BO-DISPUTA-MATRIZ-ANTES-DO-OPUS | FEITA | `app/docs/RELATO-ARQUIVO.md:47020` registra matriz entregue, 15 itens e cinco estados que violavam a lei. | — | não |
| 2601 | MAPA-DA-FILA-BO | FEITA | `app/docs/RELATO-ARQUIVO.md:55550` registra censo 9/9 e :55565 registra entrega do lote 4. | — | não |
| 2602 | BO-0611-05-COMPLEMENTO-POUSO | FEITA | `app/docs/RELATO-ARQUIVO.md:46996` registra roteiro, bateria de 32 testes e decisão do PAREI. Achados encaminhados em :55565. | — | não |
| 2603 | BO-0611-05-DESLIGADO-FERIAS | SEM PROVA | `app/api/views_core.py:392` e `app/api/views.py:409` preservam recusas. Falta decisão do DP sobre pagamento e abono, `BACKLOG.md:2603`. Sonda isolada não decide a lei. | — | não |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | DIVIDA | `app/chamados/services/regularizacao_ext.py:118` barra a regularização por disputa aberta do colaborador antes de examinar o dia do item. | sim | não |
| 2607 | EM-DISPUTA-TRES-DERIVACOES | DIVIDA | `app/api/views_core.py:750` e `app/api/views.py:762`, :1320, :2576 conservam critérios distintos. Smoke nativo [nao verificado]. | não | não |
| 2613 | DECLARADO-X-GRAVADO-PASSIVO-11 | SEM PROVA | `BACKLOG.md:2613` e `RELATO.md:10658` registram a parada. `app/ponto/registro_batida.py:297` hoje admite timestamp. Sonda das divergências remanescentes e trilha do apply basta. [nao verificado] | — | não |
| 2615 | COMP11-RELAVRA-FROTA | FEITA | `BACKLOG.md:2615` registra aplicação de 349/610, hash 09/10 igual, zero nascimentos e pushes. | — | não | [nao verificado]
| 2616 | DXG-DONOS-ESTRUTURA-390-920-941 | SEM PROVA | `BACKLOG.md:2616` registra os donos e :2905 aposenta o critério E6. Sonda do gravado contra a autoridade atual dos três colaboradores basta. [nao verificado] | — | não |
| 2617 | DXG-DONOS-CADASTRO-55-502-569 | ABSORVIDA | L-099, `app/docs/LEIS.md:124`, destina os problemas de cadastro à lista do admin. Entrega nominal [nao verificado]. | — | não |
| 2626 | QUEIMA-UTIL-A-MATRIZES | FEITA | `app/docs/CORTES.md:598` registra entrega das oito matrizes F2–F9 e respectivos degraus. | — | não |
| 2627 | QUEIMA-UTIL-B-CENSO-PAREADOR | MORTA | `BACKLOG.md:754` substitui PAR-CONFIRMADO-PELO-SUPERVISOR por PAR-PELO-TURNO, cuja proposta foi encerrada em 17/12 em :3340. O censo perdeu sua finalidade original. | — | sim |
| 2630 | TELA-DIZ-TIPO-DO-TOQUE | FEITA | Commit `af62b1756`, 13/12. `app/templates/ponto/bater_ponto_v2.html:172` lê resposta do servidor, :371 exibe seu erro. `app/api/views_core.py:793` devolve tipo e hora. | — | sim |
| 2631 | TELA-DIZ-NAO-ALCANCA-O-ANDROID | SEM PROVA | `app/ponto/registro_batida.py:83` distingue canal nativo e `ponto/views.py:375` serve a web. Inspeção do APK ou smoke dos três retornos resolve. Sonda de servidor insuficiente. [nao verificado] | — | não |
| 2633 | R3-DIFF-SOMBRA-SEM-ACAO | DIVIDA | `app/chamados/management/commands/diff_e3_sombra.py:56` projeta os estados sem incluir a ação no DIFF. | não | não |
| 2634 | R3-RETRATOS-DESATUALIZADOS-ORFAO | DIVIDA | `app/folha/retrato_folha.py:1512` conserva o contador órfão, ainda referenciado em `test_frescor_do_retrato.py:122`. L-111, `LEIS.md:139`. | não | não |
| 2635 | R3-BACKFILL-E4B-RELOGIO | MORTA | `backfill_fio_morto_e4b.py:380` captura o relógio inicial. :581 declara a segunda medição posterior aos atos, necessária para observar o recém-gravado. | — | não |
| 2636 | RELOGIO-FORA-DA-BORDA | DIVIDA | `app/folha/retrato_folha.py:1330` e `app/folha/export.py:1439` admitem relógio interno. Falta catraca transversal regressiva. | não | não |
| 2640 | ALCANCE-X-RETRATO | SEM PROVA | `app/chamados/services/vigia_fio.py:581` usa competências a lavrar. `app/folha/retrato_folha.py:1432` inclui a anterior. Sonda mede o delta. A decisão de escopo depende do corte. | — | não |
| 2641 | E3-R3-C17-PREDESENHO | FEITA | Commit `988df8bfb`. `BACKLOG.md:2641` registra entrega 7/7 e :781 registra c17 no ar. | — | não |
| 2642 | E3-RESTO-R3-MATRIZ | FEITA | `BACKLOG.md:2642` registra entrega dos 14 degraus e contrato C1–C7. | — | não |
| 2643 | PRE-DESENHO-BUG-PAR-VOLTA | FEITA | `BACKLOG.md:2643` registra entrega, 163 casos, 247 metades e duas perguntas de lei. | — | não |
| 2645 | CENSO-DA-JANELA-VISUAL | FEITA | `BACKLOG.md:2645` registra censo entregue N=0, quatro DIFFs e uma sonda. | — | não |
| 2646 | PERIODO-NA-COMPETENCIA-TRES-LEITURAS | FEITA | `app/folha/porta_export.py:100` usa dia_pago._dia_de e dia_da_jornada. :319 lê essa autoridade no teto. | — | não |
| 2648 | BUG-PAR-PREPARA-VOLTA | ABSORVIDA | BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS, `BACKLOG.md:2767`, e cortes K6 em `CORTES.md:597`, :599 e :607. | — | não |
| 2650 | GRADE-MESTRA | FEITA | `app/docs/GRADE-MESTRA.md:2`, `bin/placar_grade.py:2` e `bin/relato.sh:93`. Merge `3564c24e1` de 05/12 converte a fonte para JSON. | — | sim |
| 2651 | POLITICA-DAS-LATERAIS | DIVIDA | `bin/placar_grade.py:35` mantém esquema sem a coluna cruza espinha. `GRADE-MESTRA.md:9` contém somente a política textual. | não | não |
| 2652 | E3-10-CURA-NO-ESCRITOR | ABSORVIDA | L-130, `app/docs/LEIS.md:153`, redefine o destino do passivo. A cura simétrica existe em `app/chamados/services/fio.py:2065`. | — | não |
| 2653 | E3-MATRIZ-TRANSICOES | ABSORVIDA | E3-RESTO-R3-MATRIZ, `BACKLOG.md:2642`, entrega os 14 degraus. `CORTES.md:566` registra a matriz das classes. | — | não |
| 2654 | E4C-D04-D05 | DIVIDA | D05 existe em `app/api/views.py:2532`. D04 ainda conta perguntas pelo carimbo de validação em `app/chamados/services/painel.py:261`. | não | não |
| 2657 | E3-FORMA-SQL-DO-JUIZ | FEITA | `app/chamados/juizes.py:1795` implementa faces SQL. `models.py:4275` utiliza o juiz. `test_e3_forma_sql_do_juiz.py:84` cobre propriedade e mutante. | — | não |
| 2658 | E3-FIO-PELA-ESCADA-DO-C17 | ABSORVIDA | E3-RESTO-R2, `CORTES.md:560`, e L-129, `LEIS.md:151`, estabelecem fio único e precedência do colaborador. | — | não |
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | SEM PROVA | `BACKLOG.md:751` e :911 registram A3/N1. Resultados históricos A1/A2 [nao verificado]. Exige recuperar os relatórios daquele marco. Sonda atual não basta. | — | não |
| 2661 | ESPERADOR-PGREP-CASA-A-SI | FEITA | `bin/selo_espera_por_processo.sh:39` veda pgrep na esteira, chamado por `bin/regua.sh:70`. | — | não |
| 2662 | PISTA-2 | FEITA | `BACKLOG.md:2662` registra primeiro uso com rc 0 e paridade de 15.875 testes. `bin/pista_certifica.sh:15` consome recibo da pista. | — | não |
| 2663 | PISTA-2-TRABALHA | ABSORVIDA | PISTA2-JA, `BACKLOG.md:2341`, registra execução em 03/12. ROTA-PISTA-PRIMEIRO, :2338, e PISTA-CERTIFICA-POUSO, :2666, cobrem a conduta. Paralelismo 16 no GLPI [nao verificado]. | — | sim | [nao verificado]
| 2664 | PISTA-2-EM-AVALIACAO | FEITA | `BACKLOG.md:2664` registra rodada comparada com 47 vermelhos em cada pista. | — | não |
| 2668 | PISTA-ESCOLHE-SOZINHA-PREPUSH | DIVIDA | `bin/pre-push.sh:65` aceita somente árvore idêntica. :184 roda suite local, sem equivalência por diferenças restritas a docs. | não | não |
| 2669 | PISTA-2-SO-CONDUTA | FEITA | `app/docs/RELATO.md:10668` registra PRONTO e as respostas de CLASSE-D e RESOLVER. | — | não |
| 2670 | PROGRAMA-ATESTADOS-O30 | ABSORVIDA | UI-ANEXO-AUSENCIA, `BACKLOG.md:1308`, O30, :1488, O30-F3-CONSTRUIR, :2671, e HJ-058, :3437, cobrem as fases. | — | não |
| 2672 | O30-F3-ACHADO-D | DIVIDA | `app/ponto/services/ausencia.py:278` apaga pelo nome sem conferir referência viva. :664 limpa nas falhas internas, deixando possível anexo órfão após rollback externo. | não | não |
| 2676 | PARCIAL-BORDA-FILA-OPUS | DIVIDA | `app/escala/utils.py:1355` conserva comentário impreciso. `app/chamados/juizes.py:501` e `JUIZES.md:77` citam o juiz antigo. | não | não |
| 2677 | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | DIVIDA | `app/chamados/reconciliador.py:732` e :1347 compõem aquisições separadamente. `veredito_celula.py:193` repete a composição. | não | não |
| 2679 | AMBIENTE-ROTULOS | DIVIDA | `app/core/tests/test_ambiente_do_run.py:30` grava argv cru. `bin/pista_certifica.sh:80` mantém parser próprio. | não | não |
| 2680 | MAPAS-DOS-RIOS | FEITA | `app/docs/RELATO-ARQUIVO.md:45965` registra 14/14 mapas, rc 0 e classificação L1/L2/L3. | — | não |
| 2681 | LEITURAS-QUE-FALTAM | FEITA | `app/docs/RELATO-ARQUIVO.md:45964`, :45963 e :45946 registram publicação, soma 2.381 e quadro dos 67 donos. | — | não |
| 2682 | F4-PAR-PELA-CELULA | ABSORVIDA | RAIZ-DA-DISPUTA, `BACKLOG.md:2605`, incorpora F3/F4 e explicita o escopo parcial de F4. | — | não |
| 2684 | MAPA-ATE-O-20 | ABSORVIDA | MAPA-20-DERIVADO, `BACKLOG.md:2712`, foi substituído por GRADE-MESTRA, :2650. | — | não |
| 2685 | GABARITO-FABLE-VERIFICADOR | ABSORVIDA | GABARITO-FABLE-VIRA-SOMBRA, `BACKLOG.md:2705`. Substituição explícita em `RELATO-ARQUIVO.md:46787`. | — | não |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | DIVIDA | `app/api/views_core.py:669` responde 200 para ignorada_intervalo. `app/static/pwa.js:158` remove da fila por resp.ok. Há barreira de selfie em `bater_ponto_v2.html:330`. | sim | não |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | DIVIDA | `app/templates/ponto/triagem/apto.html:161` libera online sem câmera, enquanto :253 esconde botão offline. | sim | não |
| 2693 | APP-MENSAGENS-MSG-0 | DIVIDA | `app/api/views.py:1946` e `app/ponto/views.py:1679` mantêm escritores distintos da justificativa. Anexo PROXIMO de 18/12 registra c1 construída na cópia e c2 em curso. | sim | sim |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | DIVIDA | `app/colaboradores/views.py:2525` cria proposta de aceite. `app/chamados/views.py:495` recebe ação específica, oferecida em `templates/chamados/detalhe_local.html:180`. A ação muda AgendaDia em `escala/services/agenda.py:39`. Sintoma iOS [nao verificado]. | sim | não |
| 2698 | VIGILANTE-DO-CODEX-2811-2235 | MORTA | Conduta temporária vinculada ao trabalho até 02/12, conforme `BACKLOG.md:2697` e :2698, superada pelos pousos das obras nomeadas. | — | não |
| 2699 | B5-F4-DONA-DO-PROTESTO | DIVIDA | `app/ponto/services/cartorio.py:500` inclui estado da cobertura sem sua identidade. `app/ponto/portas/celula.py:1865` permite trocar a FK sem nova lavra. | sim | não |
| 2700 | GUARDA-09-TODO-ESCRITOR | DIVIDA | `app/ponto/services/dia_pago.py:481` já guarda retratar_exportada, mas :684–713 ainda grava furo_apurado por outra porta, sem consulta K6. | sim | não |
| 2701 | FDS-FILA-OPUS-FINAL | DIVIDA | `app/colaboradores/views.py:999` já verifica permissão de ausência. `app/folha/portas_retencao.py:401` ainda substitui id do destino de ausência pelo id do colaborador. | não | não |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | DIVIDA | `app/ponto/motor_calculo_v2.py:1585` mantém predicado adicional. `app/ponto/services/he_pendente_lavrado.py:175` lança RuntimeError e :211 repete sem teto. Fatia medida em 02/12 em `BACKLOG.md:1350`. | sim | sim |
| 2703 | WRAPPER-FILA-POS-POUSO | DIVIDA | `bin/codex_pergunta.sh:283` protege models/ com regex sensível à caixa. A lista em :297 não contempla `app/core/hooks/`. | não | não |
| 2704 | CODEX-SONDA-SELO-VERMELHO | FEITA | `app/docs/RELATO.md:3882` registra cura verde, commit `17b46462e`. :4539 registra pouso do comboio `9a9ce8eb9` em 13/12. Selo atual em `bin/tests/test_codex_sonda.sh:291`. | — | sim |
| 2705 | GABARITO-FABLE-VIRA-SOMBRA | FEITA | `app/docs/RELATO-ARQUIVO.md:55644` registra 5/5, três bloqueantes perdidos, sete divergências e decisão de manter Opus. | — | não |
| 2706 | GABARITO-FABLE-SOMBRA-AJUSTE | FEITA | `app/docs/RELATO-ARQUIVO.md:46760` registra placar separado por perda e divergência de gravidade, conferência cega e custo. | — | não |
| 2708 | DATA-EVENTO-CRU | DIVIDA | Catraca reprovada sem pouso em `app/docs/RELATO-ARQUIVO.md:46701`. `app/chamados/services/validacao.py:820` ainda encaminha data_evento cru ao recálculo. | sim | não |
| 2711 | BATIDA-DEDUP-RESIDUOS | DIVIDA | `app/api/views.py:742` conserva ramo `_dia_sse is None`. `app/ponto/registro_batida.py:198` consulta antes de criar em :219, sem tratamento local de corrida sobre a chave única de `models.py:111`. | sim | não |
| 2712 | MAPA-20-DERIVADO | ABSORVIDA | Substituição expressa por GRADE-MESTRA, `BACKLOG.md:2650` e :2712. | — | não |
| 2718 | TRIAGEM-OFFLINE-FILA | DIVIDA | `app/templates/ponto/triagem/apto.html:124` declara selfie obrigatória. `app/static/pwa.js:117` guarda precisão e instante, mas :145–158 não os envia na sincronização. | sim | não |
| 2719 | PRONTO-AUSENTE-RASCUNHO | FEITA | `app/docs/RELATO-ARQUIVO.md:46780` registra rascunho entregue, 14 obras, 134 itens e dois divergentes declarados. | — | não |
| 2720 | BO-0611-05-TEM-GPS-LEITORES | DIVIDA | `app/ponto/services/geofence.py:126` define tem_gps. `vinculo_na_lista.py:48` e `app/chamados/views.py:727` mantêm filtros próprios que aceitam coordenada zero. | não | não |
| 2721 | GPS-ESTADO-NA-TELA | DIVIDA | `app/templates/ponto/bater_ponto_v2.html:201` usa Date.now() no lugar de pos.timestamp. `app/static/pwa.js:145` omite precisão e instante na transmissão. | não | não |
| 2724 | BUG-PLANTIO-NOTURNO-MAIS-1 | FEITA | Commits `51ea1e37b` e `b7ba2839a`. `app/api/views.py:739` usa juiz do turno. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:445` migra pela porta única. | — | não |
| 2725 | ABSOLVIDA-PELA-FOLGA | DIVIDA | `migrar_data_evento_dia_do_turno.py:169` exclui orfao_14h materializada. `app/chamados/juizes.py:351` lê o dia persistido. Os 66 casos foram medidos em `BACKLOG.md:2725`. Estoque remanescente [nao verificado]. | sim | não |
| 2726 | LOTE-VALIDAR-REGRESSAO-0311 | FEITA | `app/docs/RELATO-ARQUIVO.md:46810` entrega medida da causa, custo estável por referência e crescimento do universo. | — | não |
| 2727 | PREVIEW-REOFERECE-RECUSADA | DIVIDA | `app/chamados/services/validacao.py:1382` reconstrói a prévia pela classe A. :1223 devolve recusados sem registrar exclusão para a próxima prévia. | não | não |
| 2732 | PLACAR-FABRICA-MTIME | DIVIDA | `bin/placar_code.sh:382` lê última linha FABRICA e :383 julga frescor pelo mtime do arquivo. | não | não |
| 2733 | FIO-ESTADO-CARIMBO-VELHO | DIVIDA | `bin/fio_estado.py:121` compara somente chaves esperadas presentes no carimbo. Não exige os campos novos publicados em `vigiar_fio_morto.py:295`. | não | não |
| 2734 | CARIMBO-DIA-CIVIL-X-TURNO | FEITA | `vigiar_fio_morto.py:183` usa data civil local. `app/core/management/commands/pipeline_placar.py:88` e :97 leem explicitamente a fotografia do dia civil. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 31 |
| ABSORVIDA | 12 |
| DIVIDA | 41 |
| MORTA | 4 |
| SEM PROVA | 11 |
| **TOTAL** | **99** |

Das 41 dívidas classificadas na tabela, **15 tocam dinheiro** e 26 não.

## Dívidas — dinheiro primeiro

### Dinheiro = sim (15)

- **2562 — E1-FILA-V2-3-A-6:** levar os leitores residuais à autoridade protegida do colaborador (`app/chamados/juizes.py:921`).
- **2565 — E1-FILA-V2-2-OUTRAS-PORTAS:** reunir as portas na ordem global de trava e fecho (`app/chamados/services/materializacao.py:2367`).
- **2596 — E4B-FILA-OPUS-C14:** alinhar competência, alvo de Pauta DP e selo do mesmo chamado (`backfill_fio_morto_e4b.py:266`, `disputa_emissao.py:2132`).
- **2606 — REGULARIZAR-TRAVA-PELO-DIA:** decidir a trava pela pergunta viva do dia regularizado (`regularizacao_ext.py:118`).
- **2691 — BO-0611-05-RESTO-DA-CLASSE:** curar as barreiras residuais da batida e distinguir conflito de registro efetivo (`app/api/views_core.py:669`, `app/static/pwa.js:158`)

[truncado em 20000 de 24899 caracteres]

## 18/12 17:27 · sessao f65b677270cb · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o alcance literal do item 2 | onde: CLAUDE.md:176

**A. Conferência**

- **REMEDE e ACORDA:** REMEDE encerrada em 06/12. ACORDA pousada na c8, merge `4f68724a8`. Divergência histórica corrigida por x_2. O cron permanece definido. `app/docs/RELATO.md:817`, `:1332`, `app/config/crons.py:346`.
- **EV:** 36/242 tipos e 41 colaboradores conferem com a medida registrada. Produção [nao verificado]. PAR encerrada. O cadastro possui juiz reutilizável e ainda permite salvar o noturno contínuo. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:2165`, `app/escala/services/cadastro_tipo.py:88`, `:302`.
- **CUSTO:** `_filho_vivo` existe e impede o disparo. O efeito das 13:13 pertence à ACORDA. Zero ocorrências em 885 agentes [nao verificado]. Manter aberta é correto. `bin/disjuntor.py:589`, `:692`, `app/docs/BACKLOG.md:2546`.
- **PREVISTO:** x_3 sustenta INTERVALO como ordem e O317 como arquivo comum. As interfaces necessárias existem. Censo em voo e medida O317 de 697/653/602 pares, com delta zero, [nao verificado]. A liberação depende da validade do censo. `app/ponto/services/fechamento.py:1106`, `:2019`, `app/folha/export.py:599`, `app/ponto/portas/celula.py:118`.
- **LIMPEZA:** 886 cópias, 490 antigas e execução dos scripts [nao verificado]. Isso altera o tamanho da lista, cuja publicação continua autorizada. `app/docs/RELATO.md:4808`, `app/docs/BACKLOG.md:2967`.

**B/C. Escopo e lei**

O item 2 encolhe o aval. x_1 exige trava na origem com aviso. x_2 prevê somente aviso não impeditivo. MENOS-E-MAIS define trava como validação de cadastro, enquanto o corte anterior protege o cadastro do noturno contínuo. É necessário reconciliar expressamente esses requisitos, preservando o teste existente. `CLAUDE.md:175–177`, `app/docs/LEIS.md:62`, `:126`, `app/escala/tests/test_jm_derivado.py:77`.

Os demais itens cabem no aval, condicionados à construção em série nos arquivos comuns, à preservação do gravado exportado e ao `!` para remoção de cópias. `app/docs/PISTA.md:48–52`, `app/docs/LEIS.md:127`, `CLAUDE.md:190–192`.

**D. PRONTO verificável**

- RAIAS atualizadas e saldos registrados na ESMERIL. `app/docs/BACKLOG.md:9`, `:2965`.
- Destino do aviso definido, com RED da divergência e teste positivo de salvamento. `app/escala/tests/test_jm_derivado.py:77`.
- C12 reapontada, com RED, mutante e hash da 09 estável. `app/docs/BACKLOG.md:1533`.
- Lista seca das cópias elegíveis publicada no RELATO, respeitando os vetos existentes. `app/docs/RELATO.md:4808`.

PRONTO executado [nao verificado].

perguntas de lei: 0

## 18/12 17:26 · sessao c51c6cbaabd1 · - · - · origem=Ronald (tmux)

Bloco 2100–2147, 25 obras conferidas e consolidadas para o agente principal.

- FEITA 4
- ABSORVIDA 4
- DIVIDA 15, das quais 4 de dinheiro
- MORTA 0
- SEM PROVA 2

Passo posterior a 30/11 comprovado para RAIZ-DA-DISPUTA-REAGE-A-REGEN, BACKLOG.md:2896. Nenhum arquivo alterado.

## 18/12 17:25 · sessao d219f9e702be · MOTOR-LE-O-TURNO · construtor · origem=Code

**RESUMO: achado.** Cura do bloqueio 1 entregue em [turnos.py](/home/ronald/wt-codex-motor-le-o-turno-171459/app/ponto/turnos.py:1457), com REDs de pertença e N7 ajustado.

- Os 14 pares conservam a elegibilidade ao aviso pela conferência aritmética. [r.md:25](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md:25)
- `n1e_sem_excesso` retira a guarda nova e restaura a regressão nos dois subcasos.
- `n1e_borda_inclusiva` troca `>` por `>=`. A igualdade é inalcançável nas geometrias contratadas, portanto não há morte prevista desse mutante. [r.md:72](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md:72)

Sintaxe e aplicabilidade dos dois patches conferidas. Django, execução dos REDs, suíte e DIFF de frota [nao verificado]. [nao verificado]

[Relatório completo r.md](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md) entregue para certificação do Code.

## 18/12 17:25 · sessao 49fef4977be6 · - · - · origem=Ronald (tmux)

Bloco 1981–2097, 29 obras.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 1981 | F3-RECORTE-E-CAUDA | FEITA | BACKLOG.md:1981 publica A; app/relatorios/furos.py:62-68,122-138 lê D4, catraca 3→2. | não | não |
| 1983 | NOITE-0411 | ABSORVIDA | MANHA-0511 substitui a ordem, BACKLOG.md:1984. | — | não |
| 1986 | ORDEM-VIVA-2811-1200 | ABSORVIDA | ORDEM-VIVA-2811-1310, BACKLOG.md:1987. | — | não |
| 1987 | ORDEM-VIVA-2811-1310 | ABSORVIDA | ORDEM-VIVA-2811-1320, BACKLOG.md:1988. | — | não |
| 1988 | ORDEM-VIVA-2811-1320 | ABSORVIDA | ORDEM-VIVA-2811-1350, BACKLOG.md:1989. | — | não |
| 1989 | ORDEM-VIVA-2811-1350 | ABSORVIDA | ORDEM-VIVA-2811-1355, BACKLOG.md:1990. | — | não |
| 1990 | ORDEM-VIVA-2811-1355 | ABSORVIDA | ORDEM-VIVA-2811-1400, BACKLOG.md:1991. | — | não |
| 1991 | ORDEM-VIVA-2811-1400 | ABSORVIDA | ORDEM-VIVA-2811-1405, BACKLOG.md:1992. | — | não |
| 1992 | ORDEM-VIVA-2811-1405 | ABSORVIDA | ORDEM-VIVA-2811-1450, BACKLOG.md:2052. | — | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | app/chamados/management/commands/reparar_passivo_desligamento.py:19-26 bloqueia apply. Necessidade de aplicar passivo [nao verificado]. Sonda dry do estoque e decisão resolvem. Pouso b4ba47a7c de 18/12. | — | sim |
| 2049 | OS6-B53B-O222-COMPOR | FEITA | BACKLOG.md:2187 registra pouso 04/12 a062568df; app/ponto/services/cartorio.py:2228-2240 integra CSF antes da releitura, :1144-1148 mantém B5.3b e :1199-1214 O222. | não | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | SEM PROVA | PROMPTS.md:3234 prescreve conduta. Adesão e frequência de compact [nao verificado]; sonda dos transcripts/RELATO basta. | — | não |
| 2053 | PUXA-JA-2811-1405 | FEITA | BACKLOG.md:2053 registra cópias/agentes lançados; bb3c2d285. | não | não |
| 2055 | TRAVAS-SEM-MEMORIA | DIVIDA | .claude/settings.json:62-68 chama disjuntor pretool; bin/suite.sh:330-345 aceita pre-opus sem conferir PRONTO; T2 recortado em BACKLOG.md:2060. | não | não |
| 2057 | CODEX-N-VAGAS-SIMPLES-2211-1724 | ABSORVIDA | FAXINA-E-N4, BACKLOG.md:2319; bin/codex_vagas.conf:1 tem N=4. | — | não |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | BACKLOG.md:2058 registra devoluções e aprovação de rascunho. Adoção [nao verificado]; obter texto final e confrontar a porta. Sonda documental basta. | — | não |
| 2060 | TRAVAS-T2-AVAL-LE-A-COPIA | FEITA | BACKLOG.md:2060 contém o registro solicitado. | não | não |
| 2063 | ORDEM-VIVA-0811 | ABSORVIDA | ORDEM-POS-E4A2, BACKLOG.md:1985. | — | não |
| 2064 | F3-PORTA-E-CRON-PRAZO | FEITA | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:28,74-91,118; BACKLOG.md:2802 registra pouso 3b8d4a3e; app/config/crons.py:908-924 contém pauta DP; app/ponto/motor_calculo_v2.py:1077-1085 lê feriado injetado; e80fafcfb ajustou prazo. | sim | não |
| 2074 | R1-E6PLACAR-2O-NUMERO | DIVIDA | bin/gerar_estado.py:146,165-175 ainda publica e6_placar.json sob R1. | não | não |
| 2075 | R1-ROTULOS-FILA | DIVIDA | bin/gerar_estado.py:44-57 usa max da glob; app/core/placar_estrutural.py:120-122,133 mantém meta PRODUCAO e prova SOMBRA. | não | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | BACKLOG.md:2077 registra cobertura False. Cobertura integral [nao verificado]; DIFF 10/11 por rubrica/dono e lista exportadas, sonda de sombra basta. | — | não |
| 2079 | V3-ALIMENTACAO-VAZIA | DIVIDA | app/ponto/calculador/alimentacao.py:530-549 limita universo; app/ponto/services/dia_pago.py:344-353 recusa campos sem dono; app/ponto/tests/test_feriado_um_juiz.py:532-540,689-701 caracteriza recusa; app/ponto/services/fechamento.py:1545-1555 segue a apuração. | sim | não |
| 2083 | H12-DEMISSAO-NA-JANELA | FEITA | app/folha/export.py:54-60,983-987 aplica data_demissao <= fim_janela. | sim | não |
| 2084 | H06-FALTA-PELA-GRADE | FEITA | app/chamados/services/materializacao.py:1107-1113,1146-1153 deriva pela grade, retirado 720 fixo. | sim | não |
| 2087 | BATERIA-DINHEIRO | DIVIDA | app/core/placar_estrutural.py:74-101 declara PARCIAL e somente uma família com bateria. | não | não |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | DIVIDA | app/core/constants.py:13-18 lê flag atual sem data; app/ponto/services/cartorio.py:1392-1393 reaproveita resultado na janela. | sim | não |
| 2092 | BO-[nome]-0511-CENSO | SEM PROVA | BACKLOG.md:2092 indica fonte privada [nao verificado]. Com relatório G1–G6, sonda do banco basta. | — | não |
| 2097 | MEDE-CLEAR-X-COMPACT | SEM PROVA | BACKLOG.md:2097; bin/orcamento_contexto.py:391 mede pisos, comparação de sete dias [nao verificado]. Sonda dos transcripts basta. | — | não |

Contagem de 29 obras: FEITA 7, ABSORVIDA 10, DIVIDA 6 (dinheiro 2), MORTA 0, SEM PROVA 6.

## 18/12 17:25 · sessao 716114acc877 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 1905 | RAIA-DO-CONTRATO-20-NOITE | FEITA | Commits 15e3031d5, 87b42b45e e 83c9e1c60. `detectar_vinculo_divergente.py:48`, `detectar_par_relampago.py:240`, `ponto/models.py:60`. | — | não |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | `config/crons_duracao.json:21,127` registra 30 s e geração em 12/12, mas o medidor conserva amostras antigas (`bin/crons_duracao.py:114`). Sonda das corridas posteriores ao pouso basta. | — | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SEM PROVA | `ponto/services/cartorio.py:2295` encadeia marcos noturnos, mas ainda usa as lâmpadas da ata. Sonda dos dois casos comparando ata e turno basta. | — | não |
| 1915 | PAR-COMPLETO-ROTA-A | FEITA | `ponto/turnos.py:2163` exige as duas PKs no mesmo turno. `ponto/tests/test_revisar_par_relampago.py:688` cobre dois turnos no mesmo dia. | — | não |
| 1917 | ESMERIL-7-ACHADOS | DIVIDA | Os sete sítios continuam definidos, inclusive `vigia_ausencia.py:246`, `ausencia.py:1290`, `catalogo/ausencias.py:208`, `folha/export.py:201`, `porta_export.py:873`, `fechamento.py:1927`, `retrato_folha.py:1512`. L-111 em `LEIS.md:139`. | não | não |
| 1921 | SELFIE-RETRO-SEM-ULTIMA-BATIDA | FEITA | `marcar_foto_ausente_retro.py:98` grava ultima_batida e `api/foto_recebida.py:44` seleciona pela FK batida_origem. | — | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SEM PROVA | Medição pendente em `BACKLOG.md:1923`. Sonda de DiaPago contra ata por dia na comp. 10, com atribuição de dono, basta. | — | não |
| 1930 | ATA-X-TURNO-PAUSA | DIVIDA | `escala/utils.py:599` ainda permite desalojar batida que recebeu papel pelo juiz do par. A reprodução nominal depende da frota. | sim | não |
| 1939 | DESCARTADAS-SEM-LEITOR | DIVIDA | `api/hora_do_aparelho.py:156` permanece sem leitor de produção, registrado em `bin/esmeril_batida_censo_de_hoje.txt:15`. | não | não |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | DIVIDA | `ponto/services/espelho.py:46,213`, `faltas_de_hoje.py:35`, `ponto/turnos.py:2552,2571` ainda escolhem ativo diretamente. `api/views.py:577,661` grava o tipo decidido por esse último juiz. | sim | não |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | SEM PROVA | `bin/tests/test_import_tardio_contra_o_ar.sh:23` e `bin/import_tardio_contra_o_ar.py:45` dependem do deploy.stamp. Sonda de host comparando laço e execução isolada, com commit capturado, basta. | — | não |
| 1951 | EMPRESA-ID-ISDIGIT | FEITA | `relatorios/views.py:1592` exige isdecimal e isascii antes de int. | — | não |
| 1954 | FICHA-LE-O-CARIMBO | DIVIDA | `colaboradores/services/ficha.py:126` declara a omissão da célula e chama o juiz sem ela. | não | não |
| 1957 | DOIS-DESTINOS-NA-LINHA | DIVIDA | `escala/services/regua_na_lista.py:38` e `ponto/services/esmeril_espelho.py:243` consultam juízes distintos, apresentados em `cadastro_realidade.py:1083`. | não | não |
| 1958 | BUG-LASTRO-VAI-E-VOLTA | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, `BACKLOG.md:1884`, commit bdfad18f. | — | não |
| 1959 | BUG-LASTRO-CLASSE-2 | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, `BACKLOG.md:1884`, absorção explícita. | — | não |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | DIVIDA | `bin/gerar_diagrama.py:15` usa saas_core fixo. `test_selo_diagrama_do_codigo.py:47` manda executar esse atalho. | não | não |
| 1964 | DEPLOY-AGENDADO-LISTAR-OCTAL | FEITA | `bin/deploy_agendado.sh:92` força base decimal. | — | não |
| 1968 | CARIMBO-DA-CONVENCAO | FEITA | `fechamento.py:346`, `espelho.py:1392`, `templates/ponto/espelho.html:28`, `pdf_espelho.py:425` publicam fonte por fatia. | — | não |
| 1969 | REGUA-VOLTA-VIGILANTES | FEITA | `core/services/aplicacao_convencao.py:76,94,129` exige motivo novo e grava trilha. Ato de seis trilhas registrado em `PROMPTS.md:1457`. | — | não |
| 1973 | V-FASE-FILA-DONO-DEPENDE-DA-JANELA | ABSORVIDA | V-FASE-DONO-AS-OF, `BACKLOG.md:1976`. | — | não |
| 1975 | V-FASE-FILA-MIUDOS | DIVIDA | `chamados/services/proposta_no_fio.py:70` seleciona apenas a primeira proposta. `cadastro_realidade.py:480` lê aplicabilidade da última lavra. | não | não |
| 1976 | V-FASE-DONO-AS-OF | FEITA | `e6_oraculo.py:174`, `fase_12x36.py:117,151` consultam cobertura histórica e relavram quando necessário. | — | não |
| 1979 | AUDIT-[nome]-0311 | FEITA | Pedido de registro cumprido, incluindo lacunas, em `BACKLOG.md:1979`. | — | não |

**Contagem:** 9 feitas, 3 absorvidas, 8 dívidas (2 dinheiro), 0 mortas, 4 sem prova = 24.

**Dívidas, dinheiro primeiro**

- 1930 — impedir que a grade invalide a pausa reconhecida pelo juiz do par (`escala/utils.py:599`).
- 1941 — migrar os leitores diretos de vínculo ativo, inclusive o juiz de tipo de batida (`ponto/turnos.py:2571`).
- 1917 — retirar os sete sítios sem chamador pela L-111 (`LEIS.md:139`).
- 1939 — dar leitor ao contador ou retirá-lo (`api/hora_do_aparelho.py:156`).
- 1954 — fornecer a célula à ficha do colaborador (`colaboradores/services/ficha.py:129`).
- 1957 — unificar os destinos sugeridos (`cadastro_realidade.py:1083`).
- 1962 — permitir geração do diagrama na cópia (`bin/gerar_diagrama.py:15`).
- 1975 — tratar as propostas sequenciais e a aplicabilidade desatualizada (`proposta_no_fio.py:70`, `cadastro_realidade.py:480`).

## 18/12 17:25 · sessao 9c2dcd4465ca · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: achado | proximo: devolver ao construtor com escopo reduzido, preservar o C19 e datar a A11 | onde: app/folha/portas_retencao.py:364

## 1. Decidido pela lei L-129 e L-099

**Não há lacuna de lei.** As duas leis respondem a perguntas distintas sobre o mesmo dia.

- **L-129:** quem tem a próxima ação exigível no fio do dia. Colaborador com pergunta devida e alcançável no app tem precedência sobre o admin. `app/docs/LEIS.md:151`
- **L-099:** quem responde pela divergência entre cadastro e realidade. Folga não definida é CADASTRO, inclusive com batidas ímpares, e vai à lista do admin. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`

A sequência dos cortes confirma essa leitura.

| Corte | Consequência vigente |
|---|---|
| CONCORDE-CLASSE-B | Folga indefinida é CADASTRO antes da paridade. `app/docs/BACKLOG.md:1713` |
| FIO-LE-O-JUIZ-EFEITOS, OS-19 e FIO-EXPORTADA-X-O44 | O agrupamento sob LIMBO deixou de decidir o dono. A mudança geral de encaminhamento das perguntas ficou para JUIZ-DE-DONO-DO-DIA. `app/docs/CORTES.md:498-503` |
| BO-[nome] | Exige oferecer a correção cadastral pelo juiz existente. `app/docs/PROMPTS.md:1662`, `app/docs/BACKLOG.md:1157` |
| F3-MES-MANDA-E-REATA-NA-FILA | O defeito é julgado por vínculo e mês, pela autoridade existente. O reatamento tem universo próprio. `app/docs/PROMPTS.md:1864` |
| E3-FIO-PELA-ESCADA-DO-C17 | Proíbe transformar em admin o dia com pergunta devida pelo colaborador. `app/docs/BACKLOG.md:2658`, `app/docs/CORTES.md:560` |
| E3-V10-QUAL-MAIN e DEGRAU-DONO-E-PORTA | Consolidam a precedência dentro da tarefa do dia. Colab com porta precede admin com porta, seguido de sem porta. `app/docs/CORTES.md:565-567` |
| CORTE-CADERNO-1330-3-DONO-DO-DIA | Mantém a classificação L-099 pelo cadastro e pelas batidas do próprio dia. `app/docs/CORTES.md:648` |

A L-129 substitui a precedência anterior do fio, enquanto a L-099 continua determinando o encaminhamento da divergência cadastral. O corte de 20/11 preserva essa classificação sem revogar a L-129. `app/docs/LEIS.md:124,151`, `app/docs/CORTES.md:648`

### Os dois dias do pedido

| Data | Folha — resumo | Folha — detalhe | Lista do admin |
|---|---|---|---|
| 13/12 | Admin | Admin · Validar no fio | CADASTRO · 13/12 · Plano de Folgas |
| 16/12 | Colab | Colab · Responder no app | CADASTRO · 16/12 · Plano de Folgas |

Fundamento: fios publicados informados em `x_4_medida.txt:1-5` e autoridades de `app/chamados/services/tarefa_do_dia.py:815-846`, `app/docs/LEIS.md:124,151`.

O PRONTO significa que cada data tem o mesmo dono operacional no resumo e no detalhe. Ambas carregam também o aviso cadastral. Essa interpretação cumpre o pedido literal de `x_3_aval.txt:1-3` e a L-129.

**Bloqueio 1 procedente.** O diff fabrica uma porta administrativa depois da resposta do C19 e o teste exige expressamente a divergência entre os dois leitores. `app/folha/portas_retencao.py:364-376`, `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`

## 2. Menor desenho

O fio mora em **`tarefa_do_dia`**, com sua precedência interna em `_portas_da_tarefa` e sua saída publicada por `porta_da_tarefa`. `app/chamados/services/tarefa_do_dia.py:790-846,1198-1222,1264`

A próxima volta precisa de três operações de leitura.

1. **Folha:** `publicacao_da_retencao` conserva o fio, dono e ação recebidos do C19. Acrescenta o aviso cadastral datado pela L-099, usando o defeito do vínculo histórico no mês civil do dia. `app/folha/portas_retencao.py:353-400`, `app/escala/models.py:1388-1397`
2. **Resumo e detalhe:** leem os mesmos registros de `tarefas_retencao`. Para o caso medido, o resumo pode apresentar Admin (1) e Colab (1), com as respectivas ações, e o detalhe identifica o dono de cada data junto ao aviso de cadastro. `app/folha/retrato_folha.py:1074-1127,1173-1197`
3. **Lista admin:** incorpora as datas cadastrais à assinatura de folga existente, com o vínculo, posto e mês civil corretos. O desempate continua em `um_dono_por_dia`, pela L-099. `app/escala/services/cadastro_realidade.py:859-861,1246-1309`

A ação cadastral pode coexistir com a ação exigível do fio. A origem da oferta operacional de Plano de Folgas já existe no C19. `app/chamados/services/tarefa_do_dia.py:775-785,945-950`

## 3. Triagem dos bloqueios 2 a 7

O PRINCÍPIO 7b julga cada achado pela regressão, pelo bug provado no caminho da fatia e pelo cumprimento da entrega obrigatória. `CLAUDE.md:158-170`

| Bloqueio | Procedência e origem | Pouso | [nao verificado]
|---|---|---|
| **2 — Data escondida** | Procedente. A ausência de data já existe na A11 da main. O diff cria C15 com data interna, mas deixa a apresentação sem data e falha no PRONTO. `app/escala/services/cadastro_realidade.py:676-679,1189-1192,1402-1405`, `app/templates/escala/cadastro_x_realidade.html:31` | **Bloqueia.** |
| **3 — C14 + C15** | Procedente. Regressão criada pelo ramo `if publicado`, que pode chegar à remoção da C14 com `dia` ausente ou pertencente à iteração anterior. Há produtor real da C14 e selo de remoção seletiva. `app/escala/services/cadastro_realidade.py:1285-1307`, `app/escala/services/previsto_cego.py:149-156`, `app/escala/tests/test_o143_batida_sem_vinculo.py:485-508` | **Bloqueia.** |
| **4 — Foto antiga vence juiz atual** | Procedente. Regressão do diff. A F6 manda resolver discordâncias temporais consultando o juiz atual. O novo ramo dá preferência à C15 antiga. `app/escala/services/cadastro_realidade.py:1250-1258,1285-1304`, `app/docs/PROMPTS.md:1858` | **Bloqueia.** |
| **5 — Relavra de entregue** | Improcedente como violação do gravado financeiro. A relavra periódica do Retrato já existe na main. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79` | **Não bloqueia por L-092.** |
| **6 — Substituição de outra causa** | Procedente. O predicado amplo de `espelho_indefinida` já existia no aviso da main. A regressão nova é substituir a ação causal, inclusive a conferência de ausência parcial. `x_2_diff.patch` [anexo], `app/folha/portas_retencao.py:14-30,339-376`, `app/ponto/supra_juiz.py:437-441` | **Bloqueia.** |
| **7 — Ausência de publicação** | Procedente em parte. A falta de encaminhamento datado é preexistente e está medida. O consumidor novo também ignora fotografias antigas que já contêm `avisos_cadastrais`. `x_4_medida.txt:1-5`, `app/escala/services/cadastro_realidade.py:666-683` | **Bloqueia pelo PRONTO** nos dias abrangidos pela entrega. A ocorrência de fotografia inexistente em produção está [nao verificado]. |

### O que a lei protege no bloqueio 5

`RetratoFolha` é uma projeção persistida para permitir a leitura da tela sem recalcular a frota. Seu escritor substitui periodicamente `linhas` e `lavrado_em`, abrangendo as competências anterior e atual. `app/folha/models.py:283-302`, `app/folha/retrato_folha.py:1464-1479`, `app/folha/management/commands/lavrar_retrato_folha.py:77-79`

O gravado financeiro tem disciplina própria. A L-113 altera a L-092, e a regra consolidada protege o `FechamentoMensal` da competência guardada e preserva o conteúdo e hash dos TXT anteriores. `app/docs/LEIS.md:127,160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:23-45`

A cura pode alterar a apresentação na relavra normal. A igualdade monetária e de hashes após a implantação está [nao verificado].

**Triagem final do diff apresentado: seis bloqueios mantidos, um descartado como bloqueio.** `CLAUDE.md:163-170`

## 4. Contrato da próxima volta

### Sítios

| Sítio | Entrega |
|---|---|
| `app/chamados/services/tarefa_do_dia.py:790-846` | Preservar a precedência L-129 e as ações alcançáveis. |
| `app/folha/portas_retencao.py:316-400` | Publicar a porta recebida e o aviso cadastral correspondente à causa efetiva. |
| `app/folha/retrato_folha.py:580-604,1013-1024,1074-1197` | Resumo, detalhe e união coerentes pelas publicações datadas. |
| `app/escala/services/cadastro_realidade.py:859-861,1188-1192,1246-1350` | A11 datada, cobertura dos dias pertinentes e preservação da F6. |
| `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1402-1405` | Data legível na tela e no PDF. |

### Casos RED pela regra

- **Pergunta pendente no app:** C19, Folha e detalhe dizem Colab. Lista datada diz CADASTRO. Pergunta continua exigível. `app/docs/LEIS.md:124,151`
- **Resposta aguardando validação:** Admin / Validar no fio, com aviso cadastral separado e Plano de Folgas na lista. `app/docs/CORTES.md:567`
- **Terminal, sem âncora ou sem porta:** conservar a resposta publicada pelo C19, inclusive Sem porta ou Sem leitura. `app/chamados/services/tarefa_do_dia.py:775-785,1198-1222`
- **Ímpar com defeito de folga:** CADASTRO na lista. Folga regularizada no mês do vínculo encerra o aviso. `app/ponto/management/commands/e6_oraculo.py:77-110`, `app/escala/models.py:1388-1397`
- **Parcial sem período:** preservar a ação de conferência da ausência. `app/folha/portas_retencao.py:14-18`
- **Vínculo histórico e competência atravessando meses:** datas visíveis no HTML e PDF, com o Plano de Folgas do vínculo e mês corretos. `app/chamados/services/tarefa_do_dia.py:945-950`, `app/escala/views_plano_folgas.py:41-45`
- **C14 corrigida e lavras discordantes:** remoção seletiva da C14 e desempate F6 pelo juiz atual. `app/escala/services/cadastro_realidade.py:1246-1309`
- **Retrato anterior, união e usuário sem edição:** leitura coerente dos campos já publicados e indicação da indisponibilidade da ação. Executar também o lavrador para comprovar a relavra sem alteração dos TXT arquivados e do gravado protegido. `app/folha/retrato_folha.py:1013-1024,1085-1127`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`
- **C11:** os candidatos de reatamento continuam obedecendo ao predicado específico do beco. `app/escala/services/cadastro_realidade.py:538-609`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`

Os casos devem passar pelas portas reais de produção no banco de teste. O selo atual precisa deixar de certificar dois donos operacionais para o mesmo dia. `CLAUDE.md:165-167`, `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`

### Destino do saldo

| Achado da fila de x_1 | Destino |
|---|---|
| F1 — Endereço ausente | O leitor C15 pode sair nesta redução. Produtor de publicação singular incompleta [nao verificado]. `app/escala/services/cadastro_realidade.py:671-679` |
| F2 — C11 + C15 | A retirada da C15 elimina a duplicação introduzida. Preservar o universo próprio da C11. `app/escala/services/cadastro_realidade.py:538-609,1076-1082` |
| F3 — Contagens | Contagens novas do dono devem fechar com o universo declarado nesta fatia. Saldo anterior de união de `dias` e `saldo` vai ao ESMERIL, dono ESTRUTURA. `app/folha/retrato_folha.py:1013-1024,1392-1440` |
| F4 — Permissões | Guarda da oferta nova entra no RED. A divergência preexistente entre permissões da lista e do Plano de Folgas fica no ESMERIL, dono ESTRUTURA. `app/escala/views.py:747-767`, `app/escala/views_plano_folgas.py:133-135,180-182` |
| F5 — Entrega parcial | Defeito de folga permanece CADASTRO, com destino administrativo. Efeito financeiro segue K6 e a porta existente da L-113. O saldo de encaminhamento dos retidos fora do TXT fica para medição, dono ESTRUTURA. `app/folha/export.py:668-705`, `app/docs/CORTES.md:686-688` |

A questão geral de encaminhamento de perguntas pela classificação L-099 continua com **JUIZ-DE-DONO-DO-DIA**, obra já registrada. `app/docs/BACKLOG.md:1239`

## 5. MENOS-E-MAIS — A11 basta?

**Sim, ampliada para representar os dias da pendência.** A classe já descreve a escala sem folga cadastrada e oferece o Plano de Folgas. `app/ponto/services/esmeril_espelho.py:26,96-100`, `app/escala/services/cadastro_realidade.py:859-861`

| Competência | Dias com aviso | Dias cuja pessoa já tem A11 | Saldo de cobertura |
|---|---:|---:|---:|
| 12 | 290 | 251 | 39 |
| 11 | 210 | 150 | 60 |
| Total | 500 | 401 | 99 |

Dados e diferenças aritméticas de `x_4_medida.txt:1-5`.

Acrescentar datas apenas às A11 já presentes deixaria 99 dias descobertos. O produtor atual verifica o vínculo do fim da janela e a lavra conserva somente a quantidade de ocorrências. Para representar esses dias, a A11 precisa consumir também os avisos cadastrais datados pertinentes, inclusive de vínculo histórico, e fornecer `data` e `dono_do_dia` à lista existente. `app/ponto/services/esmeril_espelho.py:96-101,234-257`, `app/escala/services/cadastro_realidade.py:1327-1350`

A C15 é dispensável pela MENOS-E-MAIS. O saldo é uma deficiência de encaminhamento e apresentação da classe de cadastro existente. `CLAUDE.md:175-180`

**Próxima volta:** reduzir o diff a esse contrato dentro de BO-ROTULO-TERCEIRO-VOCABULARIO, com zero juiz novo e revisão pelos casos acima. `x_3_aval.txt:1-3`, `CLAUDE.md:169-174`

Leitura estática, sem alteração de arquivos. Execução dos RED, cobertura efetiva depois do deploy e situação de entrega das competências do caso permanecem [nao verificado]. [nao verificado]

## 18/12 17:25 · sessao d45eaf81a594 · - · - · origem=Ronald (tmux)

Faixa 2613–2659 auditada, com 27 obras.

- FEITA: 10
- ABSORVIDA: 5
- DIVIDA: 5, dinheiro 0
- MORTA: 2
- SEM PROVA: 5

Tabela, referências e correções enviadas ao agente principal.

## 18/12 17:24 · sessao b815a1b52445 · - · - · origem=Ronald (tmux)

Faixa 2562–2607 concluída e enviada ao agente principal.

- FEITA 8
- ABSORVIDA 1
- DIVIDA 13, sendo 4 com dinheiro
- MORTA 1
- SEM PROVA 6

Total de 29 obras, conforme as linhas do lote entre BACKLOG.md:2562 e BACKLOG.md:2607.

## 18/12 17:24 · sessao d0116401e449 · - · - · origem=Ronald (tmux)

Faixa 2661–2693 concluída, com 19 obras e provas encaminhadas ao agente principal.

- FEITA: 6
- ABSORVIDA: 5
- DIVIDA: 8, das quais 3 tocam dinheiro.
- MORTA: 0
- SEM PROVA: 0

Passo depois de 30/11 comprovado em PISTA-2-TRABALHA (BACKLOG.md:2341) e APP-MENSAGENS-MSG-0 (anexo PROXIMO de 18/12).

## 18/12 17:24 · sessao dc9be829bb55 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: registro desatualizado em 36 itens | dono várias obras, principalmente O31 e contratos estruturais | no 20/20 não, para os 242 remanescentes | válidos 105 confirmados | curados, baixados ou conformes 62 | próximo: conciliar registro por pergunta e medir o saldo | onde: app/core/juizes.py:387, app/docs/BACKLOG.md:2970.

## 1. De quem são os 278

Há três origens documentais, com escopos diferentes.

| Dono original | Família | Itens | Fundamento |
|---|---|---:|---|
| O31 — ESTEIRA-RETA-FINAL | Tela e portas | 241 | `app/docs/BACKLOG.md:1489` |
| S6 — feriado/prazo | Feriado/prazo | 13 | `app/docs/TICKETS.md:970` |
| O35, O134 e contratos das famílias estruturais | Ausência, célula, turno, fechamento e batida | 24 | `app/docs/BACKLOG.md:1493,1583,1685` |
| **Total** | | **278** | `app/docs/BACKLOG.md:2970` |

A O31 manda expressamente executar tela **por pergunta**, agrupando os sítios que podem passar a ler a mesma autoridade. Em 26/09, FABRICANTE-DESLIGADO devolveu essa atribuição à sessão. Em dezembro, LIMPEZA-1 retirou o fabricante do código. `app/docs/BACKLOG.md:1489,3324`; `app/docs/TICKETS.md:611`; `app/docs/PROMPTS.md:33`.

A divisão pelos portões originais confirma essa origem.

| Família | Livre | Smoke | Dinheiro | Corte | Total |
|---|---:|---:|---:|---:|---:|
| Tela | 80 | 37 | 0 | 0 | 117 |
| Portas | 124 | 0 | 0 | 0 | 124 |
| Ausência/ferias | 0 | 0 | 0 | 1 | 1 |
| Célula/precedência | 0 | 0 | 1 | 0 | 1 |
| Turno/marcos | 1 | 0 | 0 | 0 | 1 |
| Fechamento | 10 | 0 | 9 | 0 | 19 |
| Feriado/prazo | 8 | 0 | 5 | 0 | 13 |
| Batida | 0 | 0 | 2 | 0 | 2 |
| **Total** | **223** | **37** | **17** | **1** | **278** |

Fonte da contagem: `app/docs/BACKLOG.md:2970–3296`.

### ESMERIL-V2

- **ESMERIL-V2** tem escopo de auditoria técnica, propriedades do motor, complexidade, código morto, testes, segurança e leitores de tela que consultam dentro de laços ou recalculam aquilo que deveria estar lavrado. Seu disparo é manual, após o 20/20 e a palavra de Ronald. `app/docs/BACKLOG.md:1932`; `app/docs/CORTES.md:509,645`.
- **O243 — ESMERIL-3-VALIDACAO** tem mandato de validação posterior dos setores críticos. Abrange cinco famílias presentes nesta tabela, totalizando 35 itens históricos. A família batida segue a trilha própria da O259. `app/docs/BACKLOG.md:1670,1685`.
- **REGISTRO-TELA** entregou o inventário. A condição de saída de cada sítio é a migração efetiva do leitor. `app/docs/TICKETS.md:1104`.
- **CENSO-PORTAS** entregou o inventário de portas, uso e smoke. O registro nomeia JS-CINTURAO como caminho para baixar as portas cujo clique for coberto. `app/docs/TICKETS.md:1132,1143`; `app/core/juizes.py:1065–1072`.

**Conclusão sobre o dono:** os 278 têm origem documental identificável. Os 241 de tela e portas pertencem historicamente à O31, com execução transferida à sessão. A quitação integral dos 241 por uma obra atualmente ativa e nominal está [nao verificado]. O escopo da ESMERIL-V2 é de fiscalização e das fatias expressamente descritas em sua linha.

## 2. A conta do 20/20

O juiz é `app/core/contratos_estruturais.py::verdes()` e `::total()`. O consumidor de leitura é `app/core/arquitetura_leitura.py:49`.

A composição é:

- Sete famílias, com contratos de juiz único, escritor único e parâmetro consumido ou sem efeito.
- Um contrato global de deploy. [nao verificado]
- Duas exclusões de parâmetro por ausência de cadastro nas famílias chamado e escala.

Resultado de \(7 \times 3 + 1 - 2 = 20\). `app/core/contratos_estruturais.py:45–90,1043–1069`; L-100, `app/docs/LEIS.md:128`.

| Família da tabela | Itens originais | Entravam nas exceções da matriz? |
|---|---:|---|
| Tela | 117 | Não |
| Portas | 124 | Não |
| Feriado/prazo | 13 | Não |
| Ausência/ferias | 1 | Sim |
| Célula/precedência | 1 | Sim |
| Turno/marcos | 1 | Sim |
| Fechamento | 19 | Sim |
| Batida | 2 | Sim |
| **Total** | **278** | **24 sim, 254 não** |

Fundamento: `app/core/contratos_estruturais.py:165,225,250,358,380`; `bin/placar_code.sh:507–508`.

Os 24 que integravam exceções da matriz já saíram do registro. Baixar todos os **242 remanescentes mantém o numerador atual em 19**, pela composição declarada da matriz.

### O vigésimo contrato

É **turno/marcos × um juiz por pergunta**, que permanece vermelho por `DIVIDA_DIA_DA_BATIDA`. `app/core/contratos_estruturais.py:225–249`.

A lista J do selo contém 48 sítios na cópia, contados pelos ordinais, incluindo 14 no motor.

- 34 em ponto.
- 9 em chamados.
- 2 em API.
- 2 em escala.
- 1 em folha.

Fonte: `app/ponto/tests/test_contract_no_batida_date.py:150–445,635–641`.

A obra correspondente é **DIA-DA-BATIDA-JUIZ-UNICO**. Nenhuma das 242 impressões remanescentes coincide diretamente com as entradas dessa lista J. A família chamado já tem sua célula verde após CADEIA p4. `app/docs/BACKLOG.md:1925,1928,2115`; `app/core/contratos_estruturais.py:265–275`.

A L-120 mantém também critérios de confiabilidade cotidiana do admin além da matriz. Portanto, a dívida de tela continua relevante para o faturamento. `app/docs/LEIS.md:143`.

## 3. Conciliação dos 278 com os 242

### 3.1. A diferença exata

| Família | BACKLOG | Registro atual | Saíram |
|---|---:|---:|---:|
| Tela | 117 | 108 | 9 |
| Portas | 124 | 123 | 1 |
| Ausência/ferias | 1 | 0 | 1 |
| Célula/precedência | 1 | 0 | 1 |
| Turno/marcos | 1 | 0 | 1 |
| Fechamento | 19 | 0 | 19 |
| Feriado/prazo | 13 | 11 | 2 |
| Batida | 2 | 0 | 2 |
| **Total** | **278** | **242** | **36** |

Fontes: `app/docs/BACKLOG.md:2970–3296`; `app/core/juizes.py:387,417,460,494,517,770,1073,1301`.

Os IDs são ordinais gerados a cada publicação. A baixa de um item renumera os seguintes. `bin/gerar_backlog.py:84–92`.

Correspondência de numeração entre x_3 e x_2, pelo arquivo e impressão:

| IDs de x_3 | IDs de x_2 |
|---|---|
| TELA-01–02 | tela-01–02 |
| TELA-04–08 | tela-03–07 |
| TELA-10–20 | tela-08–18 |
| TELA-22–30 | tela-19–27 |
| TELA-32–37 | tela-28–33 |
| TELA-40–65 | tela-34–59 |
| TELA-67–99 | tela-60–92 |
| TELA-102–117 | tela-93–108 |
| PORT-01–68 | portas-01–68 |
| PORT-70–124 | portas-69–123 |
| FERI-01 | feriado/prazo-01 |
| FERI-04–13 | feriado/prazo-02–11 |

Fonte dos ordinais: `app/docs/BACKLOG.md:2984–3289`; `app/core/juizes.py:495–515,770–1200`.

### 3.2. As 36 baixas, item a item

Os IDs abaixo são sempre os da tabela original.

| Item | Motivo da saída | Commit, obra ou lápide | [nao verificado]
|---|---|---|
| TELA-03 | Geo passou a ler a classificação oficial | O200, `6c53bc46`; `app/docs/BACKLOG.md:1651`; `app/core/tests/test_contract_juiz_tela.py:66` |
| TELA-09 | Dashboard passou a ler a projeção do app | UI-PAINEL e DASHBOARD-V2-ROTULO-A-MAO; `app/core/views.py:248`; `app/docs/BACKLOG.md:1309–1310` |
| TELA-21 | Turnos abertos passaram a ler o juiz em lote | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, `f002d6da7`; `app/docs/RELATO.md:783`; `app/ponto/views.py:384–390` |
| TELA-31 | Prévia passou a ler motivos de retenção com datas | O254, 12/10; `app/folha/previa.py:159–181` |
| TELA-38 | Painel passou a ler a tranca verdadeira | FLUXO 2 M4, 23/10; `app/core/juizes.py:843` |
| TELA-39 | Sem âncora passou a ler travas de aprovação | FLUXO 2 M3, 23/10; `app/core/juizes.py:847` |
| TELA-66 | Oferta de Resolver dia passou a ler juiz próprio | 22/10; lápide `app/core/juizes.py:945–947` |
| TELA-100 | Apuração individual passou a ler competência anterior da empresa | 04/10; lápide `app/core/juizes.py:1017–1022` |
| TELA-101 | `competencia_mais_recente` apagada | 04/10; mesma lápide |
| PORT-69 | Upload ZIP por matrícula, rota e formulário apagados | `052418abf`; `app/docs/LAPIDES.md:985–1000` |
| AUSE-01 | Escritor de situação pela porta legitimado, com vigia campo × afastado_hoje | Corte 03/10; `app/core/juizes.py:470–489` |
| CELU-01 | Montador passou a ler realizado_do_dia nos ramos trabalho e folga | BUG-145; `app/core/juizes.py:388–405` |
| TURN-01 | Derivador órfão de minutos apagado junto dos testes | L-111, 05/10; `app/escala/utils.py:1213`; `app/core/juizes.py:431–439` |
| FECH-01 | Crivo de conta vazia passou a ler classificar_export | 12/10; `app/core/juizes.py:518–525` |
| FECH-02 | Consulta própria de âncora eliminada | FLUXO 2 M3; `app/core/juizes.py:573–589` |
| FECH-03 | Aprovação individual passou a ler travas do juiz | O48 passo 5; `app/core/juizes.py:526–534` |
| FECH-04 | Tranca ao aprovar reconhecida conforme ao desenho | FLUXO 2 M1; `app/core/juizes.py:553–567` |
| FECH-05 | TXT carimbar sem trancar reconhecido conforme | FLUXO 2 M1; mesma lápide |
| FECH-06 | Botão passou a ler as mesmas travas da porta | FLUXO 2 M3; `app/core/juizes.py:573–589` |
| FECH-07 | Recálculo independente da tranca reconhecido conforme | FLUXO 2 M1; `app/core/juizes.py:553–567` |
| FECH-08 | TXT independente da tranca reconhecido conforme | FLUXO 2 M1; mesma lápide |
| FECH-09 | Painel lateral passou a ler período trancado | FLUXO 2 M4; `app/core/juizes.py:593–609` |
| FECH-10 | Tupla LAVRADOS substituída pela competência entregue | K6, 24/10; `app/folha/services/ranking_he.py:36–38` |
| FECH-11 | Mal arquivado. Mês civil do holerite pertence ao universo do documento do Domínio | 04/10; `app/core/juizes.py:633–649`; `app/holerite/matriz.py:52–56` |
| FECH-12 | Competência mais recente substituída por janela_anterior | 04/10; `app/core/juizes.py:619–632` |
| FECH-13 | Fronteira antiga por exportação apagada | O44 SEM FRONTEIRA, 11/10; `app/core/juizes.py:661–669`; L-050, `app/docs/LEIS.md:93` |
| FECH-14 | Default do POST passou a ler janela_atual | 04/10; `app/core/juizes.py:673–677` |
| FECH-15 | Default do GET passou a ler janela_atual | 04/10; mesma lápide | [nao verificado]
| FECH-16 | Default do painel passou a ler janela_atual | 04/10; mesma lápide | [nao verificado]
| FECH-17 | Filtro por mês civil substituído por range da janela | 04/10; mesma lápide |
| FECH-18 | Universo da tela passou a usar a janela da empresa | FLUXO 2 M2; `app/core/juizes.py:712–727` |
| FECH-19 | Universo do escritor passou a usar a mesma janela | FLUXO 2 M2; mesma lápide | [nao verificado]
| FERI-02 | Classificador antigo do calendário apagado, status migrou para D4 | E4-CALENDARIO-L1, 02/11; `app/core/juizes.py:496–500` |
| FERI-03 | Motor intermitente passou a usar feriados injetados | S6-INTERMITENTE-FERIADO-CURA-A, `cfc392c64`; `app/docs/BACKLOG.md:2516`; `app/core/juizes.py:501–504` |
| BATI-01 | Autoridade do cálculo declarada pelo universo do par | O259, 12/10; `app/core/juizes.py:1243–1265` |
| BATI-02 | Retenção exclusivamente por pausa ganhou condição de saída e vigia | L-118, 13/10; `app/core/juizes.py:1267–1299` |

Nos casos identificados pela lápide, o SHA individual adicional está [nao verificado]. O histórico Git completo está indisponível nesta cópia [nao verificado].

### 3.3. Por que o BACKLOG ficou para trás

Há dois mecanismos independentes.

1. A baixa do registro acontece por arquivo e impressão, aplicada pelo integrador sobre `juizes.py`. `app/core/registro_baixa.py:10–19,84–104`.
2. `bin/gerar_backlog.py` gera a tabela a partir do registro e substitui fisicamente o documento quando executado. `bin/gerar_backlog.py:63–100,140–148`.

O publicador chama `gerar_backlog_topo.py`, que trabalha com o bloco das obras. A regeneração da tabela completa fica a cargo do outro gerador. `bin/relato.sh:39`; `bin/gerar_backlog_topo.py:14–42`.

O selo de pendentes de tela verifica a existência da impressão no arquivo de código. Ele admite um teto de 110 e deixa passar o registro atual de 108. A comparação com a tabela publicada está ausente nesse selo. `app/core/tests/test_contract_juiz_tela.py:34–39,56–90`.

A diferença decorre dessa publicação desacoplada. A última ocasião em que o gerador completo rodou está [nao verificado]. [nao verificado]

### 3.4. Validade na cópia

Adotei como válido o sítio que ainda produz o fato por regra, cálculo, filtro ou classificação própria, inclusive quando restou apenas parte da pendência. Isso permite registrar também itens cuja pergunta original precisa ser corrigida.

| Família | Válidos confirmados | Curados, baixados, conformes ou mal classificados | Inconclusivos |
|---|---:|---:|---:|
| Tela, censo dos 117 | 84 | 31 | 2 |
| Portas, amostra de 15 das 123 remanescentes | 12 | 3¹ | 109 |
| Feriado/prazo, censo dos 13 | 9 | 4 | 0 |
| Demais famílias, baixas e amostra de fechamento | 0 | 24 | 0 |
| **Total** | **105** | **62** | **111** |

¹ Inclui PORT-69, já apagado, e duas portas com prova de smoke encontrada na cópia. As 108 portas não amostradas permanecem com validade semântica [nao verificado].

**Os 105 são um mínimo confirmado.** O número exato de pendências verdadeiras da frota permanece [nao verificado]. As evidências individuais de tela estão na seção 4.

#### Feriado/prazo

| IDs | Resultado atual |
|---|---|
| 01 | Válido. Classifica chamado por presença do feriado sem consultar se aquele vínculo trabalha. `app/chamados/services/fila_por_causa.py:228` |
| 02–03 | Baixados, conforme lápides acima. |
| 04–05 | Motivo antigo superado. Os corpos passaram a chamar `_feriado_dobra_no_dia`, que lê `feriado_em_dobra`. `app/ponto/motor_calculo_v2.py:1017–1037,3383,3564,3646` |
| 06 | Literal permanece no ramo histórico. A partir da competência 11, a emissão normal usa o mensal classificado por fatia. `app/folha/export.py:383–396,439,1190–1195` |
| 07 | Literal permanece no produtor CCT. Hoje o conjunto declarado contém exatamente `12x36`. `app/core/regua_cct.py:477`; `app/ponto/motor_calculo_v2.py:3925` |
| 08 | Campo continua gravado sem leitor de produção da flag demonstrado. `app/ponto/views.py:2589,2641`; `app/core/juizes.py:509` |
| 09 | Cálculo de competência próprio permanece. `app/chamados/management/commands/arquivar_competencia_encerrada.py:178–187` |
| 10 | Sem empresa, ainda decide corte comum ou mês civil. `app/api/views_mensageria.py:739–751,900–913` |
| 11 | Clamp próprio permanece. `app/colaboradores/views.py:554` |
| 12 | Backlog fixo de sete dias permanece, embora o SLA por tipo já leia o catálogo. `app/ponto/views.py:1806–1823` |
| 13 | Janela comercial por dia da semana e hora permanece. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24–26` |

#### Amostra declarada de portas

Foram conferidas 15 portas remanescentes, distribuídas entre chamados, ponto, ausência, escala, férias, folha e cadastro. As 123 têm correspondência nominal de rota no código; a PORT-69 perdeu a rota. `app/config/urls.py:26–39`; `app/docs/LAPIDES.md:985`.

| PORT | Resultado da amostra | Sítio |
|---|---|---|
| 01 | Smoke de clique no fio encontrado | `app/core/tests/test_smoke_chromium_fio_geofence.py:159–175` |
| 02, 03 | Portas permanecem; clique específico não identificado | `app/chamados/views.py:1079,1416`; `app/chamados/urls.py:21,45` |
| 20 | Smoke verifica apresentação e botão clicável; submissão da inversão pelo navegador [nao verificado] | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:421–429,674` |
| 26, 28 | Lançar e aprovar ausência continuam com escrita; clique específico não identificado | `app/ponto/views.py:2566,2836` |
| 35 | Vincular escala mantém porta de POST | `app/colaboradores/views.py:428–437` |
| 44 | Criar período aquisitivo mantém porta de POST | `app/ferias/views.py:133–137` |
| 57 | Gerar TXT mantém porta de POST | `app/folha/views.py:105–108` |
| 71, 76 | Aprovar e recalcular mantêm portas de POST | `app/ponto/views.py:1484–1487,1249–1251` |
| 79 | Login mantém POST | `app/core/views.py:42–53` |
| 103 | Cadastro de empresa mantém POST | `app/colaboradores/views.py:540–554` |
| 111 | Smoke de editar sindicato e persistir encontrado; cobertura integral do cadastro novo [nao verificado] | `app/core/tests/test_smoke_clique_sindicato_p5h.py:139–181` |
| 124 | Regularizar retorno mantém POST | `app/ponto/views.py:3416,3452` |

A busca seguiu as famílias de testes que o próprio censo utiliza. Há um problema adicional de precisão. O censo considera correspondência textual do prefixo da rota como smoke. Isso permite que o texto de um teste da rota `/chamados/local/` conte em várias portas diferentes. `app/core/portas_da_tela.py:101–106,130–151`.

Uso humano, quantidade atual de cliques e resultado de execução dos smokes estão [nao verificado].

#### Amostra de fechamento

Conferidos diretamente FECH-01, 02, 03, 06, 09, 11, 14, 17 e 19.

- Aprovações leem `travas_aprovacao`. `app/ponto/views.py:1182–1196,1302–1321,1529–1536`.
- Painel lê `periodo_trancado`. `app/ponto/views.py:1048`.
- A matriz do holerite mantém mês civil legitimamente. `app/holerite/matriz.py:52–56`; `app/core/juizes.py:633–649`.
- A janela e o universo do fechamento passaram à autoridade por empresa. `app/ponto/views.py:1017–1018,1257–1259`; `app/ponto/services/fechamento.py:550–567`.

### 3.5. Os portões continuam certos?

Se regenerada pela regra literal existente, a contagem seria:

| Portão | Tabela antiga | Registro atual | Redução |
|---|---:|---:|---:|
| Livre | 223 | 202 | 21 |
| Smoke | 37 | 36 | 1 |
| Dinheiro-ate-export | 17 | 4 | 13 |
| Corte | 1 | 0 | 1 |
| **Total** | **278** | **242** | **36** |

Cálculo conforme `bin/gerar_backlog.py:29–61`.

A classificação precisa de revisão diante das regras atuais.

- **Livre.** Continua indicando possibilidade de trabalho sem aquele portão específico. Para abertura de obra nova valem as perguntas da ENTRADA-DE-OBRA. `CLAUDE.md:233–239`.
- **Smoke.** O gerador marca todo HTML e JS. A obrigação efetiva de smoke depende do caminho de front alterado, incluindo static/js, service worker e templates-base e inclusões. `.claude/skills/front-ui/SKILL.md:15–17`.
- **Dinheiro-ate-export.** A regra histórica da janela de setembro foi superada por regras de competência guardada e ESPELHO-ONLINE. Motor continua em zona inviolável. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–37`; `CLAUDE.md:189–191`.
- **Corte.** O único item original já teve o corte respondido. `app/core/juizes.py:470–489`.

## 4. Os 117 de tela

A numeração usada nesta seção é a original do BACKLOG.

**Legenda:** `*` saiu de PENDENTES, `†` continua no registro mas a pendência original está superada, `?` inconclusivo. Os demais têm saldo local identificado. A presença de saldo local, isoladamente, não prova divergência de produção.

### 4.1. Por pergunta

As autoridades declaradas estão em `app/core/juizes.py:750–768`. A coluna de troca simples contabiliza apenas os casos em que foi possível demonstrar uma substituição de leitor pelo código.

| Pergunta | N | IDs TELA | Juiz existente | Troca simples demonstrada |
|---|---:|---|---|---|
| Quem está em turno agora? | 10 | 01†, 11–14, 21*, 41, 44–45, 66* | `turno_aberto_de` | 0 demonstradas |
| Colaborador entra na folha? | 9 | 02, 06, 31*, 39*, 40, 42, 46–47, 53† | `classificar_export` | 0 demonstradas |
| Quais são os turnos/pares? | 10 | 03*, 15, 20, 24, 71, 91†, 94†, 95†, 99, 104† | `turnos_do_colab` | 0 demonstradas |
| O dia acusa falta, furo ou OK? | 32 | 04, 07–08, 10, 18–19, 22, 23†, 28, 32, 34, 48, 50–51, 54, 55†, 59†, 61–62, 68, 70, 73–75, 84, 87†, 88, 92, 93†, 103, 106, 117 | `classificar_falta`, fatos e veredito da célula | 0 demonstradas |
| Chamado/pergunta está vivo? | 11 | 05†, 09*, 25–27, 29–30, 67, 85†, 98, 102 | `pergunta_viva`, `VIVOS` | 1, T26 pelo juiz específico de silenciamento |
| Qual competência a tela mostra? | 19 | 16†, 35, 36†, 37†, 57, 64?, 78–81, 82†, 96, 100*, 101*, 105†, 108, 110–112 | `janela_atual`, `janela_anterior` | 3, T57, T108, T110. T35 condicional à empresa |
| Quantos minutos realizou? | 6 | 17, 33, 43, 52†, 56, 89 | `realizado_do_dia` | 1, T56 |
| Totais da competência? | 4 | 38*, 60, 63†, 115 | `eventos_do_fechamento`, mensal lavrado | T115 tem saldo de janela, troca condicionada à decisão do período |
| Férias vencidas ou vencendo? | 5 | 49, 69, 97, 107, 109† | `status_de_periodo` | 1, T49 |
| Número sem autoridade declarada | 4 | 58?, 65, 72, 116 | SEM_JUIZ | 0 |
| Ausência vale no dia? | 7 | 76–77, 83, 86, 90, 113, 114† | `efeito_vigente`, cobertura de ausência | 0 demonstradas |
| **Total** | **117

[truncado em 20000 de 41414 caracteres]

## 18/12 17:20 · sessao bf4c02397cd1 · ORFAS-VOLTOU · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, suíte e mutante | onde: app/chamados/services/disputa_emissao.py:499

**Cura implementada.**

- Releitura condicionada ao retorno verdadeiro e trilha movida para o `else`, fora do atomic. (`app/chamados/services/disputa_emissao.py:498`, `:512`)
- Os retornos falsos preservam os campos observados. O veto da cerca desfaz a costura antes de registrar a retenção. (`app/chamados/reconciliador.py:1981`, `:2015`, `:2027`)

**RED-CERTO preparado.** O novo teste exerce a emissão real em competência entregue. Confere a retenção persistida e a trilha com `retorno=False`, `falhou=False`. (`app/chamados/tests/test_emissao_reata_orfa.py:172`)

**Mutante:** tornar novamente incondicional o `p.refresh_from_db()` dentro do atomic. A falha injetada deverá desfazer a retenção e reprovar o teste na linha 222. [nao verificado] [nao verificado]

Sintaxe Python validada nos dois arquivos. Suíte com banco, RED e mutante não executados conforme o brief. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:498, testemunha=app/chamados/reconciliador.py:2016, RED=app/chamados/tests/test_emissao_reata_orfa.py:172, quem-mais-le=app/chamados/tests/test_emissao_reata_orfa.py:72, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)

## 18/12 17:20 · sessao bb1fa50c9d2c · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas, 26 dívidas comprovadas | feita 41 | absorvida 13 | divida 26 (dinheiro 8) | morta 4 | sem prova 15 | proximo: priorizar as 8 dívidas de dinheiro e sondar as 15 sem prova | onde: app/docs/BACKLOG.md:1369–1890.

## CEMITÉRIO — lote 1 de 6

Em `passo-depois`, não significa ausência de passo posterior comprovado. A cópia não contém o histórico `.git`, portanto as referências a commits provêm do anexo. Os resultados de produção atuais permanecem [nao verificado]. [nao verificado]

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 1369 | PAR-NAO-ADJACENTE | DIVIDA | `app/escala/utils.py:473–481` ainda exige adjacência entre pontas, contrariando o corte da pausa externa em `app/docs/PROMPTS.md:2003`. | sim | não |
| 1370 | O261-E-F2-FILA | DIVIDA | Parte curada em `app/chamados/services/materializacao.py:1216`. Resta relógio próprio em `app/chamados/models.py:3975,4119`. | não | não |
| 1371 | O261-E-F2-FILA-V2 | DIVIDA | Selos presentes em `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:193–198,266–285`, mas o rótulo incorreto permanece em :12, com resposta nula em :157–163. | não | não |
| 1372 | REABERTURA-RECUSADA-DEDUP | MORTA | Cancelamento explícito por decisão registrada em `app/docs/BACKLOG.md:1372`. | — | não |
| 1382 | O238 | DIVIDA | `app/ponto/portas/regen_exportada.py:309–310` ainda identifica colaborador como FechamentoMensal. Conjuntos duplicados em :37 e `app/ponto/management/commands/carimbo_gravado.py:29`. | não | não |
| 1387 | O227 | FEITA | `app/ponto/services/fechamento.py:770–810` distingue leitura e escrita. Cláusula posterior em `app/docs/LEIS.md:160–161`. | — | não |
| 1402 | BUG-8792 | DIVIDA | `app/folha/export.py:169–186` ainda consulta ausência e catálogo diretamente. Leitores em :851,1181. | sim | não |
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | Remedir motor, gravado e calculador para os mesmos dias e vínculos. Autoridades em `app/escala/services/escala_certa.py:49–51` e `app/ponto/calculador/regras.py:471`. Sonda basta. [nao verificado] | — | não |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SEM PROVA | Conferir os sete colaboradores, vínculo do dia, batidas e fechamento pelas autoridades `app/escala/alimentacao.py:280–298` e `app/ponto/turnos.py:1918–1931`. Sonda basta. [nao verificado] | — | não |
| 1464 | S5b-TROCA-NAO-CRIA-DESCONTO | ABSORVIDA | O271, `app/docs/BACKLOG.md:1753`, introduziu pontualidade comercial pela régua comum. Guardas remanescentes em `app/ponto/calculador/regras.py:572–605`. DIFF atual [nao verificado]. | — | não |
| 1465 | S5b-4-REGRAS | FEITA | Quatro regras implementadas em `app/ponto/calculador/regras.py:66,177,324,471,534–542,680`. | — | não |
| 1490 | O32 | FEITA | Entregas registradas em `app/docs/PENDENTES_RONALD.json:1799`. Implementações em `app/core/esteira_vigia.py:1157,1237–1241`, `bin/refabricar.sh:41–45` e `bin/alarme_sem_fatia.sh:96–109`. | — | não |
| 1492 | O34 | MORTA | Fabricante automático desativado, conforme `app/docs/BACKLOG.md:2231` e `bin/fabricante_prompt.md:3`. A premissa operacional perdeu vigência. | — | não |
| 1503 | O45 | FEITA | PDF lê o espelho em `app/relatorios/pdf_espelho.py:176–184,295–297`. Datas em aberto tratadas em `app/ponto/services/espelho.py:1365–1386`. Contador atual de frota [nao verificado]. | — | não |
| 1511 | ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO | ABSORVIDA | PREVISTO-ZERADO-SEM-GUARDA e REGEN-09-PREVISTO-612-935, `app/docs/BACKLOG.md:1533–1534`. Correção dos dois casos em 06/12, commit 8076c2b2d. Universo total [nao verificado]. | — | sim |
| 1512 | O50-COMPLEMENTO-LAUDO-1311 | ABSORVIDA | O50-DESLIGAR-ENCERRA-TUDO e O50-CELULA-APOS-DESLIGAMENTO, `app/docs/BACKLOG.md:1509–1510`. Resíduo ainda presente em `app/colaboradores/services/vinculo.py:883–893`. | — | não |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | SEM PROVA | Falta a relação nominal dos 61 sítios para confronto com as portas atuais. Exemplos em `app/ponto/signals.py:311,346`. Sonda estática de leitura basta. [nao verificado] | — | não |
| 1543 | O65 | FEITA | `app/ponto/turnos.py:1899–1905` alimenta papéis da ata, :1384–1391 os utiliza e :1918–1931 recorta pelo dono do dia. | — | não |
| 1548 | O67 | DIVIDA | Resta o chip de atestado em duas linhas. `app/templates/ponto/espelho.html:206–207` ainda apresenta tipo e período em linha. Medidas atuais das outras classes [nao verificado]. | não | não |
| 1549 | O67b | SEM PROVA | O156 entregou parte da igualdade topo/coluna em 18/12, commit 161af1299. Efeito de atestado em `app/ponto/services/dia_decidido.py:249–267`. Falta remedir HE, caudas, rótulos e totais dos casos. Sonda basta. [nao verificado] | — | sim |
| 1550 | O68 | DIVIDA | `app/ponto/motor_calculo_v2.py:594–623` e `app/ponto/turnos.py:1384–1391` mantêm caminho pelo tipo gravado. A L-087 permanece parcialmente cumprida em `app/docs/LEIS.md:184`. | sim | não |
| 1551 | O51b | FEITA | Colunas de atraso e antecipada em `app/relatorios/pdf_espelho.py:548` e `app/templates/ponto/espelho.html:280–314`. | — | não |
| 1553 | O70 | DIVIDA | `app/escala/alimentacao.py:280–298` ainda escolhe por vigência quando falta geradora. Gerador novo atribui o campo em `app/ponto/portas/celula.py:346–352`. | sim | não |
| 1555 | O72 | FEITA | `app/ponto/motor_calculo_v2.py:2435–2465` consulta cruzamento da meia-noite e ancora a saída na entrada. | — | não |
| 1556 | O73 | FEITA | `app/ponto/motor_calculo_v2.py:2957–3007` aplica pontualidade às pontas pertinentes dos blocos. | — | não |
| 1560 | O77 | FEITA | Caso e controle da L-084 em `app/ponto/tests/test_s5b_regra_pontualidade.py:74–87` e `app/ponto/tests/test_l084_acusa_com_dia.py:26–39`. | — | não |
| 1564 | O88 | ABSORVIDA | ATA-X-TURNO, `app/docs/BACKLOG.md:1893–1894`, e ESCALA-NAO-DESCREVE, :2875, pousada em dezembro. A guarda L-084 está em `app/ponto/turnos.py:1693–1715`. | — | sim |
| 1566 | O86 | FEITA | Diagnóstico corrigido em `app/docs/BACKLOG.md:1566`, commit 5458270de. Pareador em `app/ponto/turnos.py:1051–1086` exige saída disponível e plausível. | — | não |
| 1569 | O94 | SEM PROVA | Código curado segundo `app/docs/BACKLOG.md:1569`. Falta comprovar decisão e situação das 283,01 h dos 14 no gravado e no TXT vigente. Sonda basta. [nao verificado] | — | não |
| 1573 | O90 | FEITA | `bin/tickets_placar.sh:32–36` aceita hash ancestral do origin/main e elimina a exigência problemática de igualdade. | — | não |
| 1577 | O83 | FEITA | Taxonomia entregue no commit d06bb2faa. Espelho e fechamento usam apuração por fatia em `app/ponto/services/espelho.py:1222` e `app/ponto/services/fechamento.py:991`. | — | não |
| 1579 | O81 | FEITA | Fechamento registrado em `app/docs/BACKLOG.md:1338`, commit cfffd8de1. Recorte e contador em `app/ponto/services/espelho.py:536–550,596`. | — | não |
| 1587 | O137-ESCALA | FEITA | Pouso da95f6cb0. Pendentes vazios em `app/core/juizes.py:1383`, documentação em `app/docs/MAPA.md:261–265` e `app/docs/GLOSSARIO.md:27`. | — | não |
| 1591 | O141 | FEITA | Juízes K1/K2/K6 declarados em `app/core/juizes.py:338–352`. Leitores em `app/ponto/views.py:1319–1321,1528–1531` e `app/folha/views.py:187,213`. | — | não |
| 1593 | SITUACAO-E-LAMPADA | DIVIDA | Segundo corte mantém escrita e reversor. Migração dos leitores incompleta em `app/folha/export.py:930` e `app/relatorios/services.py:130`, com filtro cru. | sim | não |
| 1599 | O149 | FEITA | Lista C1 identifica vínculos com vigência impossível e suas datas em `app/escala/services/cadastro_realidade.py:330–353`. Situação atual dos três vínculos [nao verificado]. | — | não |
| 1605 | O156 | FEITA | `app/relatorios/pdf_espelho.py:616–620,699–703` acumula minutos exibidos e folga. Merge 161af1299 e smoke registrados em 18/12 no anexo. | — | sim |
| 1621 | O170 | ABSORVIDA | O167, O-OUTBOX e VARREDURA-VIRA-EVENTO-24-CRONS, `app/docs/BACKLOG.md:1617,818,1702`. Abertura serializada em `app/chamados/models.py:1000–1006`. | — | não |
| 1622 | O171 | SEM PROVA | Recálculo por evento existe em `app/ponto/portas/celula.py:1557–1577,1732`. Falta verificar convergência do col369 e data do evento posterior. Sonda basta. [nao verificado] | — | não |
| 1623 | O172 | DIVIDA | `app/ponto/services/cartorio.py:500–514,584–587` ainda compõe impressão sem a data do dia. | não | não |
| 1640 | O189 | FEITA | Medição entregue no dado fornecido, `app/docs/BACKLOG.md:1640`, com resultado 73/73, dois entram no TXT e zero saem. | — | não |
| 1641 | O190 | DIVIDA | `bin/vigia_arvore.sh:72–89` executa a bateria Django sem chamar `suite_nucleo.sh`. | não | não |
| 1644 | O193 | FEITA | `app/core/esteira_vigia.py:588–601` verifica pausa com dono antes do alarme e da cura. | — | não |
| 1652 | O201 | DIVIDA | `app/ponto/tests/test_contract_juiz_fechamento.py:59–62` lê texto cru. `app/core/juizes.py:506` mantém impressão que é comentário. | não | não |
| 1660 | O210 | SEM PROVA | `app/docs/BACKLOG.md:1660` registra deriva histórica e apply pendente. Remedir competência 10 e consultar trilha do ato. Sonda basta para o estado atual, trilha necessária para o apply histórico. [nao verificado] | — | não |
| 1663 | O215 | SEM PROVA | `app/docs/BACKLOG.md:1663` pede TXT contra TXT e pauta. Comparação por matrícula e rubrica resolve o número mediante sonda, entrega da pauta depende de evidência adicional. [nao verificado] | — | não |
| 1674 | O246 | SEM PROVA | Porta existente em `app/ponto/services/declarar_dia.py:126–170`. Falta confirmar materialização dos aceites e trilha por dia/competência. Sonda basta. [nao verificado] | — | não |
| 1691 | BO-FERIADO-VINCULO-ANTIGO | FEITA | Ato e volta registrados no dado fornecido, `app/docs/BACKLOG.md:1691`. Cadastro correspondente em `app/escala/models.py:1032–1041`. | — | não |
| 1692 | C7-DISPUTA-FECHA-POR-UM-JUIZ | FEITA | Porta e C7 em `app/chamados/models.py:2137–2167`. Desligamento usa a porta em `app/colaboradores/services/desligamento.py:249`. | — | não |
| 1695 | RETRATO-PDF-HORA-DA-GERACAO | DIVIDA | `app/folha/views_retrato.py:396–400,432–439,477` usa o retrato. `app/relatorios/pdf_base.py:145,151` imprime a hora da geração do PDF. | não | não |
| 1698 | BO-B-DIAPAGO-SE-CONTRADIZ | FEITA | Pares fechados do dia aberto tratados em `app/ponto/motor_calculo_v2.py:2779–2848`. Lavra correspondente em `app/ponto/services/dia_pago.py:411–436`. Casos atuais [nao verificado]. | — | não |
| 1701 | [nome]-HE-NAO-POR-MINUTO | DIVIDA | `app/ponto/portas/he.py:521–522` preserva a decisão administrativa integralmente. Revogação em :535–550 alcança recusa do sistema. | não | não |
| 1705 | GRADE-ESC-DO-DIA-E1 | FEITA | Os dois leitores delegam em `app/escala/utils.py:1083–1084,1441–1442`. Commit 825bb46ac. | — | não |
| 1706 | CARIMBO-SEM-VIGENCIA | DIVIDA | A impressão em `app/ponto/services/cartorio.py:500–514,584–587` carece das datas de início e fim do vínculo. | sim | não |
| 1707 | CONTADOR-PAREADOR-X-CELULA | FEITA | Contador, piso e universo em `app/ponto/services/vigia_pareador_celula.py:42–58,96–115`. | — | não |
| 1715 | VIVA-DELEGA-AO-JUIZ | FEITA | `app/chamados/models.py:4281–4291` delega a propriedade ao juiz. Commit 051c3370d. | — | não |
| 1718 | Q-VIVAS-LEITORES-SEM-JUIZ | DIVIDA | `app/chamados/services/janela_colab.py:61–66` conserva leitura do pré-filtro sem refinamento pelo juiz. | não | não |
| 1722 | BUG-FOLGA-COM-MARCOS | FEITA | Premissa refutada e contador reduzido de quatro a zero no dado fornecido. Contador implementado em `app/escala/management/commands/celulas_contra_o_template.py:43–50,70–75`. | — | não |
| 1730 | BUG-117-COMPLEMENTO | ABSORVIDA | PERGUNTA-RESPONDIDA-E-MARCO-ACESO, `app/docs/BACKLOG.md:1876`. Regra posterior aplicada em `app/chamados/juizes.py:1669,1684–1686`. | — | não |
| 1732 | O137-8932-ENTERRAR | DIVIDA | Funções antigas permanecem em `app/folha/export.py:165,193,201–205` e constante em `app/ponto/catalogo/ausencias.py:290`. | não | não |
| 1733 | O137-ESTA-EXPORTADA-K6 | FEITA | `app/chamados/services/passivo_validado.py:132–145` consulta competência entregue pela autoridade. | — | não |
| 1737 | FALTA-ACIMA-DO-PREVISTO-[nome] | ABSORVIDA | C5-FALTA-MAIOR-QUE-PREVISTO, `app/docs/BACKLOG.md:1923`, cobre a classificação e medida dessa classe. | — | não |
| 1739 | AUTORIDADE-DE-FOTO-AUSENTE | FEITA | Autoridade em `app/ponto/registro_batida.py:110`, leitor em `app/ponto/management/commands/marcar_foto_ausente_retro.py:74` e corte em `app/docs/CORTES.md:94`. | — | não |
| 1741 | CRON-SOMBRA-NAO-CABE | ABSORVIDA | CRON-NAO-CABE-SOMBRA-65-MIN, `app/docs/BACKLOG.md:1963`. Corredor ampliado em dezembro em `app/config/crons.py:227–242`. | — | sim |
| 1758 | O276 | ABSORVIDA | MOTOR-LE-O-TURNO, `app/docs/BACKLOG.md:2538` e `app/docs/CORTES.md:710`. Corte de 17/12 transforma previsto+4 h em aviso. Implementação anterior ainda em `app/ponto/turnos.py:1440–1461`. | — | sim |
| 1783 | O300 | DIVIDA | Feriado e marcos parcialmente alimentados. `app/ponto/calculador/periodo.py:510–517` ainda consulta régua do dia sem alimentação da janela. | não | não |
| 1787 | O304 | DIVIDA | `app/ponto/calculador/alimentacao.py:318` emite períodos sem deduplicação. `app/ponto/calculador/regras.py:278–284` soma pontualidade das cópias. | sim | não |
| 1788 | O305 | DIVIDA | `app/ponto/calculador/periodo.py:663` ainda cita offset 1604. Definição atual em `app/ponto/motor_calculo_v2.py:1950`. | não | não |
| 1794 | O311 | SEM PROVA | `app/chamados/views_cobrar.py:44–55` envia push. Falta comprovar recebimento nativo e cobrança efetiva da disputa. Sonda isolada insuficiente, exige smoke do dispositivo. [nao verificado] | — | não |
| 1795 | O312 | SEM PROVA | Existência do colaborador sintético com HE autorizável, solicitado em `app/docs/BACKLOG.md:1795`, depende dos dados. Sonda basta. [nao verificado] | — | não |
| 1798 | O315 | FEITA | Recorte P/N/C em `app/ponto/services/dia_decidido.py:410–431`. Testes em `app/relatorios/tests/test_palavra_do_dia.py:369–410`. | — | não |
| 1800 | O140-FURO-COMPOSTO | ABSORVIDA | Composição curada em `app/ponto/services/fechamento.py:120–122,423–431`. Resíduo do gravado coberto por FURO-APURADO-FALSO-EM-20378-LINHAS, `app/docs/BACKLOG.md:1822`, com medida de 17/12. | — | sim |
| 1803 | L7-AJUDA-DA-REGUA-CCT | DIVIDA | `app/templates/core/config/aplicacoes.html:35–36` conserva a ajuda como prosa do template e declara a extração pendente. | não | não |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | DIVIDA | Comentário original anonimizado em `app/chamados/juizes.py:149–163`. Outro comentário com nome explícito permanece em `app/core/regua_cct.py:348`. | não | não |
| 1811 | O318-DIA-MISTO | FEITA | Projeção por marco em `app/chamados/services/declaracao_texto.py:456–510`, card em `app/templates/chamados/partials/_card_atendimento.html:290–304` e API em `app/api/views.py:1047–1076`. | — | não |
| 1813 | TELA-MENOR-QUE-O-GRAVADO | FEITA | Parcelas lavradas em `app/ponto/services/dia_pago.py:275–303`. Leitura em `app/ponto/services/espelho.py:839–851` e `app/relatorios/cartao_pela_celula.py:350–384`. | — | não |
| 1815 | O319 | SEM PROVA | `app/chamados/services/vigia_carimbo.py:130–140` oferece medida da gravação. Persistência após sair/voltar e fila do supervisor exigem smoke. Sonda isolada insuficiente. [nao verificado] | — | não |
| 1819 | I28-NO-V2 | MORTA | Revogação expressa no mesmo dia em `app/docs/BACKLOG.md:1819`. | — | não |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | DIVIDA | `app/chamados/management/commands/materializar_passivo_validado.py:54–55,70–77,92–100` tem ensaio e apply, sem controle de relavratura sem plantio. | não | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | `app/relatorios/pdf_espelho.py:590–598` lê sobra e `app/ponto/services/espelho.py:779–780` identifica órfã. Falta medir atas, pares, retrato HE e candidatos restantes. Sonda basta. [nao verificado] | — | não |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | DIVIDA | Trilha implementada em `app/core/services/aplicacao_convencao.py:89–97,123–156`. Vigia de régua e tratamento da lavra existente continuam pendentes conforme `app/docs/BACKLOG.md:1828`. | sim | não |
| 1829 | DECIMO-LEITOR-A-PRACA-SAI-DA-ESCALA-DE-HOJE | ABSORVIDA | PERGUNTA-SEM-SELO, `app/docs/BACKLOG.md:817`. `app/core/regua_cct.py:328–330` consulta vínculo do dia. | — | não |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | PDF lê sobra e número pago em `app/relatorios/pdf_espelho.py:592–617`. Falta autópsia comparativa 09/10 dos dois colaboradores e confirmação do RED da estrela. Sonda basta. [nao verificado] | — | não |
| 1834 | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | DIVIDA | `app/pautas/management/commands/pauta_dia_em_aberto.py:46–60` conserva empacotador próprio, apesar do canônico em `app/pautas/services.py:126–169`. | não | não |
| 1835 | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | DIVIDA | `bin/tests/test_import_tardio_contra_o_ar.sh:23–30` continua recusando diretamente a divergência. Falta o instrumento de exceção restrita pedido em `app/docs/BACKLOG.md:1835`. | não | não |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SEM PROVA | O carimbo existe em `app/ponto/models.py:379` e é contado em `app/folha/porta_export.py:291–292`. Falta remedir os 25 dias e determinar o dono. Sonda basta. [nao verificado] | — | não |
| 1852 | SUPRA-JUIZ-AINDA-DERIVA-POR-DATA | FEITA | `app/ponto/supra_juiz.py:304` recebe o veredito de encerramento. Juiz registrado em `app/config/crons.py:2160`. | — | não |
| 1853 | LAPIDE-DO-O197-ESPERA-CORTE-QUE-JA-VEIO | FEITA | Prosa corrigida explicitamente em `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:51–62`. | — | não |
| 1857 | O325 | FEITA | Contador e escritor nomeados em `app/ponto/services/fechamento.py:2086–2139`, carimbo reposto em :1396 e comando de consulta em `app/ponto/management/commands/projecoes_vencidas.py:49–68`. Estoque atual da 09 [nao verificado]. | — | não |
| 1863 | V3-BATERIA-O-RESTO-DOS-38 | ABSORVIDA | V3-BATERIA-DE-CASOS-PELA-REGRA, `app/docs/BACKLOG.md:1763`, cortes específicos em `app/docs/CORTES.md:453–457`, tolerância em BACKLOG.md:801 e degrau HE em :1043. | — | não |
| 1870 | ITEM-4-ORFA-PELAS-LAMPADAS | FEITA | Predicado da lâmpada em `app/chamados/reconciliador.py:1263,1289`. Encerramento por evento em :1317. | — | não |
| 1878 | CASA-CHAMADO-C2 | FEITA | Lavra C8 em `app/ponto/management/commands/detectar_vinculo_divergente.py:43–52`. Fechamento condicionado à lista em `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:28–65`. | — | não |
| 1881 | CASA-ESCALA-E4 | FEITA | Predicados únicos em `app/escala/alimentacao.py:213–238`, declaração em `app/core/juizes.py:1339–1347` e assinatura C6 em `app/escala/services/cadastro_realidade.py:81–85`. | — | não |
| 1882 | CASA-ESCALA-E5 | FEITA | `vinculo_do_dia` declarado em `app/core/juizes.py:1335–1340`. Commit 90f6b54d1. | — | não |
| 1885 | TERMOMETRO-VIRA-LISTA | FEITA | Lavra C7 em `app/escala/management/commands/termometro_regua.py:61,92–94`. Fechamento restrito aos avisos presentes na lista, testado em `app/escala/tests/test_termometro_vira_lista.py:124–141`. | — | não |
| 1887 | REABRIR-PREMISSA-DO-MARCO | MORTA | Premissa do defeito refutada, com caracterização preservada em `app/chamados/tests/test_reabrir_pergunta_o_marco.py:57–73`, commit 23525d19a. | — | não |
| 1888 | CONTADOR-DE-ESCRITA-POR-CRON | FEITA | Contador em `app/chamados/services/vigia_loop.py:71–98`, placar em `bin/placar_code.sh:202–211` e verificador em `.claude/agents/verificador.md:18`. | — | não |
| 1889 | BUILDER-POR-POSTO | FEITA | Filtros e agrupamento em `app/relatorios/views.py:1509–1557`. Testes de CSV, PDF e ausência de N+1 em `app/relatorios/tests/test_builder_por_posto.py:51–106`. | — | não |
| 1890 | O249-RETRATADOR-NO-DIA-IMPERFEITO | ABSORVIDA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, `app/docs/BACKLOG.md:2655`. Auto-retratador retirado em `app/ponto/management/commands/detectar_par_relampago.py:126–128,210–285`. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 41 |
| ABSORVIDA | 13 |
| DIVIDA — dinheiro sim

[truncado em 20000 de 23634 caracteres]

## 18/12 17:20 · sessao 4955a10654cc · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: condicionar o construtor da PREVISTO ao censo de arquivos em voo | onde: app/docs/PISTA.md:48

**A/B — Conferência por item**

1. **REMEDE e ACORDA:** conferem as baixas. x_2 corrige a ACORDA, efetivamente pousada em 07/12 no merge `4f68724a8`. O cron permanece por determinação do aval. `app/docs/RELATO.md:817,1332`; `app/docs/BACKLOG.md:2965`.

2. **EV-NA-BRECHA:** 36/242 tipos e 41 colaboradores constam da medição registrada [nao verificado] em produção. O aviso não bloqueante respeita a L-091 e preserva o cadastro noturno exigido pelo corte de 27/09. `app/docs/RELATO.md:4767`; `app/docs/LEIS.md:126`; `app/docs/PROMPTS.md:166`; `app/escala/tests/test_jm_derivado.py:77`.

3. **CUSTO:** correto manter aberta. `_filho_vivo` existe e impede o disparo B1. O efeito das 13:13 pertence à outra obra. Zero ocorrências em 885 agentes [nao verificado]. Sem efeito comprovado, permanece aberta. `bin/disjuntor.py:589,692`; `app/docs/BACKLOG.md:2546`.

4. **PREVISTO:** as interfaces necessárias já existem. INTERVALO é ordem e O317 tem arquivos comuns. A ausência atual de patch em voo está [nao verificado]. **Divergência:** se O317 reabrir, deve manter construção em série enquanto houver arquivo comum, conforme o próprio x_3. Refazer a junção posteriormente não satisfaz essa condição. `app/ponto/services/fechamento.py:1106,2019`; `app/ponto/portas/celula.py:617`; `app/docs/PISTA.md:48-52`. Os 697/653/602 pares e deltas zero de x_4 [nao verificado] não alteram esta decisão.

5. **LIMPEZA:** antecipar somente o inventário cabe no aval. Preservam-se os vetos e o `!`. As 886 cópias, 490 antigas e a implementação exata de `seco.py`/`ato.py` estão [nao verificado]. `app/docs/RELATO.md:4808,5000`; `app/docs/PROMPTS.md:3883`.

**C — Lei:** a ressalva do item 4 exige correção. Os demais itens respeitam MENOS-E-MAIS, escopo literal e proteção do gravado. `CLAUDE.md:175-180,194-197`; `app/docs/LEIS.md:62,127`.

**D — PRONTO:** verificável pelo RAIAS atualizado, destino nominal do aviso, PROXIMO da PREVISTO corrigido e inventário elegível publicado no RELATO. O fechamento futuro da CUSTO exige efeito real com arquivo e hora. `app/docs/BACKLOG.md:9,834,1533,2967`; `.claude/skills/raias-e-pouso/SKILL.md:67-72`.

perguntas de lei: 0

## 18/12 17:20 · sessao d2e4b987e1dd · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas | feita 20 | absorvida 18 | divida 46 (dinheiro 7) | morta 5 | sem prova 10 | proximo: tratar as 7 dividas de dinheiro e colher as sondas pendentes | onde: app/docs/BACKLOG.md:2357–2554.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | Fatia do Retrato pousada em 04/12, BACKLOG.md:2187. Aceite agregado com zero por classe [nao verificado]. Sonda atual basta para o estado presente, laudo datado para o aceite histórico. | — | sim |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA | DIVIDA | ponto/turnos.py:1217–1225,1363–1372 ainda permite absorver saída pela pausa do template. RED pulado em ponto/tests/test_inventario_escala.py:424–448. | sim | não |
| 2362 | FDS-S1-C2-SEM-ACAO | ABSORVIDA | E4C-F5-82-FALTA, BACKLOG.md:2215, pouso c28aaafc6, RELATO.md:7512. Zero na sonda S1 [nao verificado]. | — | sim |
| 2365 | FDS-S1-C5-SO-DESLIGADO | ABSORVIDA | DESLIGADO-PORTA-DO-CHAMADO, BACKLOG.md:2351, dossiê de 13/12. Aceite S1 [nao verificado]. | — | sim |
| 2369 | INVENTARIO-RETOMA-2811-1905 | ABSORVIDA | INVENTARIO-PELA-REGRA e INVENTARIO-GERADOR, BACKLOG.md:2366,2376. Gerador em bin/gerar_inventario.py:628–647. | — | sim |
| 2370 | TESTE-DO-ESTRANHO-T1 | DIVIDA | bin/hook_stop_fila1.py:248 lê o marcador. GLOSSARIO.md:7–34 continua sem a definição pedida. | não | não |
| 2371 | TESTE-DO-ESTRANHO-T2 | DIVIDA | ARQUITETURA.mmd:286–304 descreve regeneração e disputas sem relacionar o caso 40588 aos três nomes. | não | não | [nao verificado]
| 2372 | TESTE-DO-ESTRANHO-T3 | DIVIDA | Guarda em ponto/motor_calculo_v2.py:1657–1670. Diagrama ARQUITETURA.mmd:353–358 carece dessa explicação. | não | não |
| 2373 | TESTE-DO-ESTRANHO-T4 | ABSORVIDA | TESTE-DO-ESTRANHO-DOCS, BACKLOG.md:2375. | — | não | [nao verificado]
| 2374 | TESTE-DO-ESTRANHO-T5 | ABSORVIDA | TESTE-DO-ESTRANHO-DOCS, BACKLOG.md:2375. | — | não | [nao verificado]
| 2375 | TESTE-DO-ESTRANHO-DOCS | DIVIDA | bin/handoff_sessao.sh:18 escolhe HANDOFF-SESSAO.md. HANDOFF.md:1 e HANDOFF_SESSAO.md:1 ainda são documentos completos. | não | não |
| 2404 | INVENTARIO-CLASSES-ACHADOS-1720 | ABSORVIDA | INVENTARIO-PELA-REGRA, BACKLOG.md:2366, e L-006, LEIS.md:64. Fotografia atual dos fechamentos [nao verificado]. | — | sim |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 | DIVIDA | ESC-12 persiste em ponto/turnos.py:1363–1372. CMP-14 tem RED pulado em folha/tests/test_inventario_competencia.py:556–581. AUS-03 encaminhada em BACKLOG.md:2359, 13/12. | sim | sim |
| 2406 | INVENTARIO-SECAO-TESTES | DIVIDA | bin/gerar_inventario.py:628–647 publica inventário sem classificação por tipo, mutantes e tendência semanal pedida. | não | não |
| 2407 | E4C-F5-L130-DUPLO | DIVIDA | chamados/services/validacao.py:480–490 acorda explicitamente após registrar. O registro já acorda em chamados/models.py:5353. | não | não |
| 2408 | E4C-ABSORCAO-PAR | DIVIDA | chamados/services/materializacao.py:1216,1241–1244 mantém carimbo e registro separados. chamados/models.py:5280–5294,5353. | não | não |
| 2409 | E4C-RETRATACAO-PAR | DIVIDA | chamados/models.py:2556–2563 registra e carimba separadamente. Receiver em chamados/signals.py:280–292. | não | não |
| 2410 | RELAVRA-11-DOS-50 | DIVIDA | ponto/management/commands/recalcular_fechamento.py:57–98,130–151 carece da foto de DiaPago antes da exclusão e da reversão pedidas em RELATO-ARQUIVO.md:45766,45777. Apply dos 47 [nao verificado]. | sim | não |
| 2412 | CONTADOR-ELEGIVEIS-DA-11 | DIVIDA | folha/porta_export.py:374–414 mede leitores sem publicar o contador por dono contratado em RELATO-ARQUIVO.md:45764. | não | não |
| 2413 | E4D-ATO-DE-CONCLUSAO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414, e E4D-CONTRATO-ROTA-B, BACKLOG.md:841. | — | não |
| 2415 | E4D-ENSAIO-PARA-O-CONTRATO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414. Ensaio registrado em BACKLOG.md:2211. | — | não |
| 2416 | E4D-CONTRATO-ATO-FUTURO | DIVIDA | chamados/models.py:4954–4957,5237–5261 admite criação sem PK e compensação pelo último ato. tarefa_do_dia.py:415 corta em agora. | sim | não |
| 2417 | E4D-PUREZA-CONSTANTE-DE-MODULO | DIVIDA | chamados/juizes.py:1628 ainda lê PerguntaDisputa.VIAS_FORA_DO_FATO, embora exista constante em chamados/models.py:2992. | não | não |
| 2419 | ESPINHA-NOITE-1911-0040 | FEITA | F5 pousou ce4a9887e, RELATO.md:10729. E4C-F3 pousou 433e2e57e. Selo F3-LAVRA-FOTO fechado em 13/12, BACKLOG.md:2418. | — | sim |
| 2421 | E4C-F5-CONSTROI | FEITA | Pouso ce4a9887e, RELATO.md:10729. Projeção composta em chamados/models.py:5149 e chamados/juizes.py:1638. | — | não |
| 2422 | SENTINELA-DO-SLOT | FEITA | Retorno com motivo explícito em chamados/juizes.py:359–372,391–418,437–439. | — | não |
| 2423 | RESTORE-CONFERE-RELOGIO | DIVIDA | scripts/restore_tenant.sh:2–9 executa restore sem conferir relógios. | não | não |
| 2425 | E4C-RAJADA-DA-REGENERACAO | SEM PROVA | Gatilhos em escala/signals.py:71–73,118–125. Frequência e causalidade da rajada [nao verificado]. Sonda de leitura das trilhas basta se persistidas. | — | não |
| 2426 | CLEAR-NAO-PARA-A-NOITE | FEITA | Pouso b4798cbf4. Janela e aviso em bin/orcamento_contexto.py:126–132 e bin/hook_stop_fila1.py:1347–1354,1447–1462. | — | não |
| 2444 | ROTA-D-POR-TAMANHO | DIVIDA | bin/suite.sh:518–538 calcula duração pelos últimos cinco recibos indistintamente. | não | não |
| 2446 | SONDA-ESPURIAS-RAMO2 | SEM PROVA | BACKLOG.md:2446. Resultado dos quatro lados para os 14 colaboradores [nao verificado]. Simulação em sombra com rollback basta. | — | não |
| 2447 | CUSTO-DE-COORDENACAO | DIVIDA | Pouso parcial ba5074c67 em 02/12. F4 permanece incompleta em pautas/tests/test_contract_vocabulario.py:18–35. A ESCADA tem corte posterior em BACKLOG.md:3367. | não | sim |
| 2448 | CUSTO-DE-COORDENACAO-F5 | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447–2448. Partes cobertas por PISTA3-NA-ESTEIRA, BACKLOG.md:2337, e CRON-15-FIM-0512-1100, BACKLOG.md:880. | — | não |
| 2454 | MAIS-CODEX-CUMPRE | ABSORVIDA | AGENTE-NO-MODELO-V5, BACKLOG.md:2322, e CODEX-FAZ-TUDO-WRAPPER-2, BACKLOG.md:2045. Cumprimento operacional [nao verificado]. | — | não |
| 2455 | VIGIA-LISTA-ESPACO | DIVIDA | bin/retencao_disco.py:533 mede tmp_code sem executar a retenção pedida. Espaço atual [nao verificado]. | não | não |
| 2456 | E4C-F5-DUBLE | FEITA | Helper em chamados/tests/test_pergunta_viva.py:5 e selo de conformidade em test_e4c_f5_duble_conforme.py:50–64. | — | não |
| 2457 | E4D-F5-CORRIDAS-REGISTRADAS | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2457. | — | não |
| 2458 | E4D-F5-ANCORA-FORA-CONTADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2458. | — | não |
| 2459 | E4D-F5-H4-CARIMBO-FORA-DA-TRAVA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2459. | — | não |
| 2460 | E4D-F5-ITEM-93-AUSENCIA-REJEITADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2460. | — | não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461 deixa aberta a distinção entre lavratura real e artefato do savepoint. Medir os 19 mediante ensaio com rollback. Sonda pura insuficiente. | — | não |
| 2462 | F5-H4-CAMINHO-PELA-TELA | DIVIDA | chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564–588 testa a correção administrativa sem o POST subsequente do colaborador. | não | não |
| 2463 | E4C-F5-CONTADOR-TEXTO | FEITA | Medida em chamados/services/vigia_texto_resposta.py:19–25, publicação em vigiar_fio_morto.py:297 e bin/fio_estado.py:125–126,192–194. | — | não |
| 2465 | E4C-F5-FILA-OPUS | FEITA | Leitores compostos em pergunta_no_app.py:109–114, chamados/models.py:4449–4455, fio.py:249–252. Iterator em vigia_texto_resposta.py:21. Casefold isolado [nao verificado]. | — | não |
| 2466 | E4C-F5-FILA-OPUS-B0935-SELO | DIVIDA | chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:327–330 aceita chamada com pk__in=ids inclusive exclude, e :392–405 limita o reconhecimento a um salto. | não | não |
| 2467 | E4C-F5-FILA-OPUS-B0935-CATRACA | FEITA | chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:126–140,823–842 analisa kwargs, append, extend e aliases. | — | não |
| 2468 | E4C-F5-FILA-OPUS-B0935-RELOGIO | FEITA | Fixture com instantes fixos em cortes_f2_f9_apoio.py:31–40. Reabertura usa máximo entre agora e último ato, chamados/models.py:5229–5261. | — | não |
| 2469 | E4C-F5-FILA-OPUS-B0935-COMENTARIO | DIVIDA | Comentários transitórios ainda presentes em chamados/juizes.py:1617,1791. | não | não |
| 2470 | BUG-PAR-103-MUTANTES-MAIN | DIVIDA | chamados/tests/test_bug_par_103.py:64–76,101–120 deixa abertas as distinções exigidas dos mutantes. | não | não |
| 2471 | T43-ORDEM-DE-QUERIES | DIVIDA | chamados/tests/test_e2_tarefa_do_dia.py:921–945 compara capturas sem controlar o aquecimento inicial. | não | não |
| 2472 | CRON-HOST-FORA-DO-CRONS-PY | FEITA | app/config/crons.py:345 contém o registro RAW de acorda_code.sh a cada cinco minutos. Crontab efetivo [nao verificado]. | — | não |
| 2473 | LOTE-MOTIVO-DO-SUCESSO | DIVIDA | chamados/services/validacao.py:1215–1224 ainda reaproveita mensagem do sucesso quando a releitura acusa recusa. | não | não |
| 2474 | E4B-C12-BASE-ASSINATURA | DIVIDA | e4b_c12_base.json:14 contém assinatura sem hoje. e4b_c12_verificar.py:178–199 injeta a base e test_e4b_c12_orm.py:114 passa hoje. | não | não |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | DIVIDA | escala/signals.py:145–146 chama ponto/services/fechamento.py:2019–2025, que zera o previsto de toda competência. Leitor folha/export.py:1218–1224. | sim | não |
| 2476 | CODEX-MODELO-NO-WRAPPER | DIVIDA | bin/codex_pergunta.sh:1075–1089 invoca sem modelo explícito e :796–815 registra chamada sem modelo efetivo. | não | não |
| 2477 | B3-NAO-CONTOU-A-REPROVACAO-DA-F5 | DIVIDA | bin/disjuntor.py:753–764,1460–1468 mantém identidade literal da obra. B3-POR-DELTA encerrou sem pouso, BACKLOG.md:1536. Causa histórica [nao verificado]. | não | não |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | SEM PROVA | RELATO.md:10606,11128 contém exemplos posteriores. Regularidade da série [nao verificado]. Censo de pousos contra postmortems basta por leitura. | — | não |
| 2484 | ESPURIA-TELA-C11 | FEITA | Pouso f8f9bb34e. Chip lê classe_dia em templates/ponto/espelho.html:187. | — | não |
| 2485 | ESPURIA-TELA-C11-FILA | DIVIDA | ponto/services/espelho.py:156,187,700 e templates/ponto/espelho.html:181 ainda usam folga da grade para existência do card. | não | não |
| 2487 | C11-OPUS-2-SELO-INALCANCAVEL | DIVIDA | ponto/tests/test_espelho_decidiu_icone.py:184–189,235–244 injeta combinação sem passar pela precedência de ponto/precedencia.py:381–398. | não | não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | Faixa confirmada em ponto/services/espelho.py:176–187. Correção do motivo no fila.md [nao verificado]. Leitura desse documento basta. | — | não |
| 2489 | C11-OPUS-4-CARD-DUAS-[nome] | ABSORVIDA | ESPURIA-TELA-C11-FILA, BACKLOG.md:2485, cobre a existência do card. | — | não |
| 2490 | C11-OPUS-5-CITACAO-COMMIT | DIVIDA | ponto/tests/test_espelho_decidiu_icone.py:215 ainda atribui o ramo a do_dia. Sítio correto em dia_decidido.py:400–404. | não | não |
| 2491 | CADEIA-20-PASSO-1 | FEITA | Razão em escala/orfa_classe.py:78–108, ligação em escala/utils.py:1046–1056 e lavra em ponto/services/cartorio.py:1605–1607. BACKLOG.md:2244, passo de 03/12. | — | sim |
| 2492 | AVAL-RASCUNHADO-PELO-CODEX | MORTA | Política piloto suspensa pelo SIMPLIFICA-V3, CORTES.md:656. | — | não |
| 2493 | DST-ESCRITOR-FORA-DA-PORTA | DIVIDA | ponto/services/entrada_sincronizada.py:43–47 e triagem_batida.py:619–626 ainda rejeitam diretamente. | não | não |
| 2494 | COMBOIO-1911-D | FEITA | Pouso dos dois vagões no commit 433e2e57e. | — | não |
| 2496 | REGULARIZACAO-ORDEM-DE-TRAVA | DIVIDA | ponto/services/regularizacao.py:87–104 grava sob atomic e ponto/signals.py:198–204 aciona cartório. Ordem e risco documentados em justificativa.py:127–132. | não | não |
| 2498 | QUEIMA-CODEX-E-PISTA-1911-0045 | MORTA | Rodada pontual de certificação da árvore 477a78ea5 na noite de 19/11, BACKLOG.md:2498. | — | não |
| 2500 | E4C-F2-RESSUSCITAR-ATO | FEITA | chamados/models.py:1655–1664,1780–1788 grava ato compensador REABERTURA por pergunta. | — | não |
| 2502 | CONSTRUIR-R3-C17-E-F1-NOVA | ABSORVIDA | E3-RESTO-R3, BACKLOG.md:781, e E4C-F1-NOVA-JUIZ-RESPONDIDA, BACKLOG.md:2501,837. | — | não |
| 2503 | CONSTRUIR-R3-C17-COMPLEMENTO-1 | FEITA | C17 pousado f8ee770a5, BACKLOG.md:781, e F1 B1 d0cf621ac. | — | não |
| 2506 | LOGIN-PUBLICO-HERDA-SESSAO | DIVIDA | api/views.py:209–211 e api/views_core.py:192–194 usam AllowAny com autenticação padrão, SessionAuthentication em config/settings/base.py:34–41. | não | não |
| 2509 | CLASSE-D-NA-FRENTE-DA-E4D | FEITA | Pouso 16630e80c. C5 por dia e dono em escala/services/cadastro_realidade.py:207–243. | — | não |
| 2511 | PISTA-PLACAR-POR-SUITE | MORTA | Premissa da duplicação de inteiras substituída pela ROTA-PISTA-PRIMEIRO, BACKLOG.md:2338. Roteamento em bin/suite.sh:367–390. | — | não |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | DIVIDA | folha/porta_export.py:1381–1407 libera por carimbo do dia e tentativa concluída sem confrontar alteração dos insumos. | sim | não |
| 2514 | PORTA-MEDE-A-QUE-VAI-SAIR | DIVIDA | relatorios/management/commands/selo_leitores_no_mesmo_numero.py:77–85 seleciona somente a competência corrente. | não | não |
| 2515 | PORTA-TELA-ESTADO-NO-PREVIEW | FEITA | folha/views.py:375–376 inclui bloco_do_estado, renderizado em folha/porta_export.py:1420–1433. | — | não |
| 2517 | R1-REMEDE-1811 | MORTA | Fotografia pontual com prazo em 18/11, BACKLOG.md:2517, substituída pela medida de 24/11 em BACKLOG.md:842. | — | não |
| 2518 | S6-V3-CASO-INTERMITENTE-FERIADO | DIVIDA | Caminho V3 neutraliza feriado em ponto/calculador/alimentacao.py:613–617. O caso V3 cobre 4 h em test_feriado_um_juiz.py:831–855, enquanto o caso de 12 h está no teste do motor test_s6_intermitente_feriado.py:56,133–137. Falta o caso literal V3 pedido. | não | não |
| 2519 | S6-FILA-FERIADO-EM-DOBRA-INTERMITENTE | DIVIDA | ponto/motor_calculo_v2.py:3995–4006 entrega o parâmetro ao intermitente, que neutraliza feriados em :3881–3885. Falta a rotulagem explícita do parâmetro sem efeito. | não | não |
| 2520 | S6-FILA-PROSA-FERIADO | DIVIDA | core/contrato_feriado.py:33–38 ainda descreve o intermitente como caminho de fallback. Comportamento atual em motor_calculo_v2.py:3881–3885,1076–1087. | não | não |
| 2521 | S6-ORACULO-FERIADO-COMPLEMENTO | ABSORVIDA | APOSENTA-ORACULO-1112-1645, BACKLOG.md:2905. Lavra do oráculo ainda presente em ponto/services/fechamento.py:1510–1542, com remoção prevista pela obra sucessora. | — | sim |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | BACKLOG.md:2522 registra 37 pendentes de quatro classes. Estado atual [nao verificado]. Repetir sonda por chamado, vínculo e ação disponível. Leitura basta. | — | não |
| 2523 | PORTA-ESTADO-NA-TELA-FILA | DIVIDA | Parse e encerramento desprotegidos em selo_leitores_no_mesmo_numero.py:196–211. Prazo repartido com folha/porta_export.py:1325–1330. | não | não |
| 2524 | PORTA-FILA-VIGIA-ISOLA-LINHA | DIVIDA | folha/porta_export.py:1341–1353 percorre as tentativas sem isolamento de exceção por linha. | não | não |
| 2525 | PORTA-FILA-DOIS-CRIADORES | DIVIDA | folha/porta_export.py:1109–1112 e :1164–1168 ainda contêm dois criadores da linha diária. | não | não |
| 2526 | PORTA-FILA-RELOGIO-POR-ATO | DIVIDA | folha/porta_export.py:1067–1068 lê agora duas vezes na transição. Dia e instante também são obtidos separadamente em :1103–1106. | não | não |
| 2528 | PORTA-INSTRUMENTO-POUSO | FEITA | Chamador efetivo de porta_export_falhou_hoje em bin/recusa_estado.py:59–68, com selo em bin/tests/test_recusa_estado.sh:50–55. | — | não |
| 2533 | PAGA-COM-CHAMADO-EM-ANALISE | ABSORVIDA | COMPETENCIA-PAGA-UM-JUIZ, BACKLOG.md:2531, cobre a competência paga e a guarda do fio. Passo f11 em 11/12. Estado dos 13 chamados [nao verificado]. | — | sim |
| 2536 | V2-I2-FILA | DIVIDA | ponto/motor_calculo_v2.py:1127–1144 ainda usa entrada crua no split, contra pontas efetivas em calculador/alimentacao.py:97. esmeril_espelho.py:181–188 conserva derivação pela entrada do período. | sim | não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | BACKLOG.md:2537 declara a ata histórica irrecuperável. Recuperar fotografia ou trilha da lavra anterior e comparar com minutos atuais. Sonda atual isolada insuficiente. | — | não |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | Há mapa posterior e matriz, RELATO.md:954,990–991, mas entrega integral das quatro partes do contrato [nao verificado]. Conferência do dossiê basta por leitura. | — | sim |
| 2542 | TRIAGEM-DA-TRAVA-B | MORTA | Guarda proposta expressamente retirada pelo aval POS-REDEFINICAO-1935, BACKLOG.md:2542. | — | não |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | SEM PROVA | Medição estática atual confere os censos com as bases em bin/esmeril_chamado_censo_de_hoje.txt:2,33 e bin/esmeril_turno_censo_de_hoje.txt:6,35,37. Atomicidade tem uma porta sem cobertura nominal, abaixo do teto 5 de test_atomicidade_da_porta.sh:106–122. Veredito do quarto selo depende de git blame, test_hora_da_secao_nao_e_futura.sh:55–68, [nao verificado]. Leitura com histórico basta. | — | não |
| 2544 | MOTOR-TURNO-INSTR-FILA | DIVIDA | bin/turno_do_par_estado.py:50,70 trunca listas sem marca de corte. core/medida_turno_do_par.py:443 publica ilegíveis como lista vazia. | não | não |
| 2552 | HOLERITE-CAMPO-MATCH-LIVRE | FEITA | Commit daa67c803 de 06/12. Lista fechada e validação em holerite/motor.py:172–188,215. | — | sim |
| 2553 | PLACAR-LIVENESS | DIVIDA | Contrato dos cinco indicadores em RELATO-ARQUIVO.md:47549–47554. Composição do ESTADO em bin/gerar_estado.py:290–355 carece do placar contratado. | não | não |
| 2554 | FIO-COM-ASSENTO-E0-V3 | FEITA | Quadro entregue e conferido, RELATO-ARQUIVO.md:47516. Desenho rejeitado posteriormente, BACKLOG.md:2554. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 20 |
| ABSORVIDA | 18 |
| DIVIDA | 46 |
| MORTA | 5 |
| SEM PROVA | 10 |
| **TOTAL** | **99** |

Das 46 dívidas, **7 são de dinheiro e 39 são de outras naturezas**, conforme classificação individual acima.

`passo-depois=não` significa ausência de passo posterior a 30/11 comprovado pelo material disponível. A cópia não forneceu histórico Git acessível. Confirmação independente dos commits citados somente no anexo [nao verificado]. [nao verificado]

## Dívidas — dinheiro=sim (7)

- **2358 — FDS-C6-ESC12-SAIDA-NA-PAUSA.** Impedir que a saída de turno sem pausa declarada seja absorvida como pausa. `ponto/turnos.py:1363–1372`.
- **2405 — INVENTARIO-CLASSES-SEM-OBRA-T2.** Curar ESC-12 e a contagem de DSR após desligamento. `ponto/turnos.py:1363–1372`, `folha/tests/test_inventario_competencia.py:556–581`.
- **2410 — RELAVRA-11-DOS-50.** Implementar foto anterior à exclusão de DiaPago e reversão pelo comando de recálculo. `ponto/management/commands/recalcular_fechamento.py:57–98,130–151`.
- **2416 — E4D-CONTRATO-ATO-FUTURO.** Fechar o contrato temporal do ato e eliminar a divergência entre compensação e leitura no instante corrente. `chamados/models.py:4954–4957,5237–5261`.
- **2475 — INVALIDAR-PREVISTO-ALCANCA-EXPORTADA.** Proteger o previsto das competências entregues contra a invalidação geral. `ponto/services/fechamento.py:2019–2025`.
- **2512 — PORTA-EXPORT-FOTO-NAO-INVALIDA.** Invalidar a conferência quando os dados conferidos mudarem no mesmo dia. `folha/porta_export.py:1381–1407`.
- **2536 — V2-I2-FILA.** Unificar pontas temporais usadas no split de HE noturna e corrigir as derivações de dia remanescentes. `ponto/motor_calculo_v2.py:1127–1144`, `calculador/alimentacao.py:97`, `esmeril_espelho.py:181–188`.

## Dívidas — dinheiro=não (39)

- **2370 — TESTE-DO-ESTRANHO-T1.** Documentar o marcador ORDEM-VIVA-TOPO. `GLOSSARIO.md:7–34`. [nao verificado]
- **2371 — TESTE-DO-ESTRANHO-T2.** Relacionar o caso 40588 e suas três denominações no diagrama. `ARQUITETURA.mmd:286–30

[truncado em 20000 de 25303 caracteres]

## 18/12 17:19 · sessao 65f5ca831ff3 · - · - · origem=Ronald (tmux)

TELA-01–65 conferidos: **46 válidos, 17 curados/conformes e 2 inconclusivos**. Dos 17 curados/conformes, seis saíram formalmente do registro. Os restantes ainda têm entrada em `core/juizes.py:770-944`.

As seis baixas formais são:

- TELA-03 — O200, `6c53bc46`. `app/docs/BACKLOG.md:1651`.
- TELA-09 — UI-PAINEL/DASHBOARD-V2, projeção compartilhada. `app/docs/BACKLOG.md:1309-1310`. Commit específico da baixa [nao verificado].
- TELA-21 — EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, `f002d6da7`, pouso `20fc5accd`. `app/docs/RELATO.md:783,1216`.
- TELA-31 — O254, Marco B, 12/10. `app/docs/TICKETS.md:164`.
- TELA-38 — FLUXO 2 M4, `8730e310`.
- TELA-39 — FLUXO 2 M3, `abc33bca`. Ambos em `app/docs/RELATO-ARQUIVO.md:50898` e `app/core/juizes.py:843-852`.

As tabelas por tela, evidências individuais e candidatos à troca simples de leitor foram encaminhados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:17 · sessao 6b2628879838 · - · - · origem=Ronald (tmux)

**Dono por escopo histórico, sem dupla contagem**

| Família | Itens | Escopo escrito |
|---|---:|---|
| Tela | 117 | O31, ESTEIRA-RETA-FINAL. Transferidos à sessão pelo FABRICANTE-DESLIGADO, por pergunta. |
| Portas | 124 | O31, CENSO-PORTAS e smoke JS-CINTURAO. Mesma transferência. |
| Feriado/prazo | 13 | S6 e validação posterior O243. |
| Ausência, célula, turno, fechamento e batida | 24 | Espinha O134, contratos O35, S2–S7 e S-BATIDA. Todos baixados do registro atual. |
| **Total** | **278** | |

Fontes: `app/docs/BACKLOG.md:1489,1493,1583,1670`; `app/docs/CORTES.md:383`; `app/docs/TICKETS.md:611,955–976,1104,1132,1143`; `app/docs/PROMPTS.md:33`; `app/core/juizes.py:733–740,1065–1072`.

A O31 expressamente manda agrupar os leitores por pergunta. O corte FABRICANTE-DESLIGADO restitui à sessão a execução de tela e portas. Não encontrei obra ativa que assuma a quitação integral dos 241 itens dessas famílias. A ausência de uma obra individual para cada sítio remanescente é [nao verificado].

A ESMERIL-V2 tem escopo próprio de auditoria, propriedades, estrutura Python, segurança, front, código morto, testes e fiscalização de leitores em laços ou recalculando lavra. Seu disparo é manual, depois do 20/20 e da palavra de Ronald. O243 contempla expressamente feriado/prazo e os demais setores críticos, exceto batida. `app/docs/BACKLOG.md:1932,1670`; `app/docs/CORTES.md:509,645`.

**19/20:** a autoridade é `app/core/contratos_estruturais.py:1043–1069`. Sete famílias × três contratos + GLOBAL − dois contratos de parâmetro das famílias sem cadastro, pela L-100. As exceções declaradas são fiscalizadas pelo selo `app/core/tests/test_selo_contratos_estruturais.py:23–43,73–97`.

Os 24 itens antigos das famílias da matriz integravam suas exceções. As outras 254 entradas (117 + 124 + 13) pertencem a contadores independentes. Os 242 remanescentes não alteram diretamente o 19/20.

A célula vermelha é **turno/marcos × um juiz por pergunta**, pois ainda existe `DIVIDA_DIA_DA_BATIDA`. A lista tem **48 sítios J**, contados pelos ordinais declarados, incluindo 14 no motor. A baixa exige a obra DIA-DA-BATIDA-JUIZ-UNICO, com prova pelo selo. `app/core/contratos_estruturais.py:225–249`; `app/ponto/tests/test_contract_no_batida_date.py:150–424,426–445,635–641`; `app/docs/BACKLOG.md:1925,1928`.

A célula chamado × juiz já está verde mediante a CADEIA p4. `app/core/contratos_estruturais.py:265–275`; `app/docs/BACKLOG.md:2115`.

**Portões:** a regra literal do gerador é de setembro. O dinheiro atualmente segue a competência guardada, o ESPELHO-ONLINE e a zona inviolável do motor. O smoke depende do caminho de front realmente alterado. Nova obra exige as três perguntas da ENTRADA-DE-OBRA. `bin/gerar_backlog.py:29–61`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–37`; `.claude/skills/front-ui/SKILL.md:15–17`; `CLAUDE.md:189–191,233–239`.

## 18/12 17:17 · sessao 4a60d8313ead · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 2444 | ROTA-D-POR-TAMANHO | DIVIDA | bin/suite.sh:518-538 usa os últimos cinco recibos indistintamente. | não | não |
| 2446 | SONDA-ESPURIAS-RAMO2 | SEM PROVA | BACKLOG.md:2446. Falta resultado comparativo dos 14 na sombra. Ensaio com rollback basta [não verificado]. | — | não |
| 2447 | CUSTO-DE-COORDENACAO | DIVIDA | Merge ba5074c67 prova avanço. F4 ainda pendente em app/pautas/tests/test_contract_vocabulario.py:18-35, que varre os diários de máquina. | não | sim |
| 2448 | CUSTO-DE-COORDENACAO-F5 | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447-2448. | — | não |
| 2454 | MAIS-CODEX-CUMPRE | ABSORVIDA | AGENTE-NO-MODELO-V5, BACKLOG.md:2322, e CODEX-FAZ-TUDO-WRAPPER-2, BACKLOG.md:2045. | — | não |
| 2455 | VIGIA-LISTA-ESPACO | DIVIDA | bin/retencao_disco.py:324-335,533 apenas mede tmp_code. | não | não |
| 2456 | E4C-F5-DUBLE | FEITA | app/chamados/tests/test_pergunta_viva.py:5 e test_e4c_f5_duble_conforme.py:50-64. | — | não |
| 2457 | E4D-F5-CORRIDAS-REGISTRADAS | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2457. | — | não |
| 2458 | E4D-F5-ANCORA-FORA-CONTADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2458. | — | não |
| 2459 | E4D-F5-H4-CARIMBO-FORA-DA-TRAVA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2459. | — | não |
| 2460 | E4D-F5-ITEM-93-AUSENCIA-REJEITADA | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414,2460. | — | não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461. Comparar lavratura real e savepoint dos 19. Precisa ensaio em sombra com rollback [não verificado]. | — | não |
| 2462 | F5-H4-CAMINHO-PELA-TELA | DIVIDA | app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-588 termina antes do POST subsequente do colaborador. | não | não |
| 2463 | E4C-F5-CONTADOR-TEXTO | FEITA | app/chamados/services/vigia_texto_resposta.py:19-25 e bin/fio_estado.py:192-194. | — | não |
| 2465 | E4C-F5-FILA-OPUS | FEITA | app/chamados/services/pergunta_no_app.py:109-114, chamados/models.py:4449-4455, fio.py:249-252; iterator em vigia_texto_resposta.py:21; selo de nomes em test_e4c_f5_selo_chamada.py:70-124; universo removido em test_e4c_f5_contador_texto.py:68-71. Casefold [não verificado]. | — | não |
| 2466 | E4C-F5-FILA-OPUS-B0935-SELO | DIVIDA | app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:327-330 aceita chamada com pk__in independentemente da operação, e 392-405 segue apenas um salto. | não | não |
| 2467 | E4C-F5-FILA-OPUS-B0935-CATRACA | FEITA | app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:126-140,823-842 cobre kwargs, append e extend. | — | não |
| 2468 | E4C-F5-FILA-OPUS-B0935-RELOGIO | FEITA | app/chamados/models.py:4849,5229-5261 garante a ordem temporal do ato compensador, inclusive com relógio anterior ao instante da fixture. | — | não |
| 2469 | E4C-F5-FILA-OPUS-B0935-COMENTARIO | DIVIDA | app/chamados/juizes.py:1617,1791 mantém comentários Transitório B/C. | não | não |
| 2470 | BUG-PAR-103-MUTANTES-MAIN | DIVIDA | app/chamados/tests/test_bug_par_103.py:64-76,101-120; a lista é recomposta pelo contador em chamados/management/commands/bug_par_103.py:86,143-151. | não | não |
| 2471 | T43-ORDEM-DE-QUERIES | DIVIDA | app/chamados/tests/test_e2_tarefa_do_dia.py:921-945 compara capturas sem aquecimento. Execução atual [não verificado]. | não | não |
| 2472 | CRON-HOST-FORA-DO-CRONS-PY | FEITA | app/config/crons.py:345 registra o cron de acorda_code.sh. Crontab efetivo [não verificado]. | — | não |
| 2473 | LOTE-MOTIVO-DO-SUCESSO | DIVIDA | app/chamados/services/validacao.py:1215-1224 reutiliza mensagem de sucesso no ramo recusado. | não | não |
| 2474 | E4B-C12-BASE-ASSINATURA | DIVIDA | app/chamados/tests/e4b_c12_base.json:14, e4b_c12_verificar.py:178-199, test_e4b_c12_orm.py:114. Assinatura congelada sem hoje. | não | não |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | DIVIDA | app/escala/signals.py:145-146, ponto/services/fechamento.py:2019-2025 e folha/export.py:1218-1224. | sim | não |
| 2476 | CODEX-MODELO-NO-WRAPPER | DIVIDA | bin/codex_pergunta.sh:1075-1078,1088-1089 executa sem modelo explícito e trilha em 796-815 não registra modelo. | não | não |
| 2477 | B3-NAO-CONTOU-A-REPROVACAO-DA-F5 | DIVIDA | bin/disjuntor.py:753-764,1460-1468 mantém chave literal. B3-POR-DELTA foi encerrada sem pouso, BACKLOG.md:1536. | não | não |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | SEM PROVA | .claude/skills/cura-e-selos/SKILL.md:58 exige linha. Cruzar série de pousos e postmortems por leitura basta [não verificado]. | — | não |

Contagem 28 obras, 6 feitas, 6 absorvidas, 13 dívidas (1 dinheiro), 0 mortas, 3 sem prova.

ESCADA não constitui dívida da CUSTO, pois sua permanência consta de bin/disjuntor.py:30-34 e o aval posterior reforça a decisão em BACKLOG.md:3367. O saldo da CUSTO decorre da F4.

_4395 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
