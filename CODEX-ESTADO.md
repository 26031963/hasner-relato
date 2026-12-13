# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 14:54** · publicado em **13/12/2026 14:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 14:54 · sessao 8ba15bec1370 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir a leitura literal dos IDs e completar o indice no registro de cada corte | onde: bin/tests/test_leis_indice.sh:25

A comparação na cópia reproduziu os **138 IDs** do anexo. `RED (1)` conta uma falha do selo para a lista inteira. O hash informado não pôde ser confirmado porque a cópia não tem metadados Git disponíveis [nao verificado]. `bin/tests/test_leis_indice.sh:19–20,25–41,67–68`

## 1. Classificação dos 138 cortes

Usei **LEI** quando a regra decisiva já está escrita em uma L-NNN. Um aval pontual, uma declaração de juiz que conserva o predicado ou um corte substituído entra como **ATO**. Uma regra própria sem L-NNN equivalente entra em **regra sem lei**, com a localização que pude verificar na cópia. Nos dois IDs raspados, mantive `[nome]` como no anexo. `app/docs/LEIS.md:3–4,24–29,140,214–215,267–285,398–408` · `app/docs/CORTES.json:1466,1973`

### LEI — 11

| ID | Classificação | Frase decisiva e lei escrita |
|---|---|---|
| `E3-V10-QUAL-MAIN` | LEI L-129 | “dia em que o colab deve resposta a uma pergunta e do colab, mesmo que o admin ja possa validar”. `app/docs/CORTES.json:1519` · `app/docs/LEIS.md:151` |
| `LU-17` | LEI L-007 | “motivo = nome da nascente carimbado pela porta”. O corte escolhe a forma de cumprir a trilha do escritor único e cita expressamente a LEI-AKITA 7. `app/docs/CORTES.json:1652` · `app/docs/LEIS.md:65` |
| `LU-22` | LEI L-002 | “mesma autoridade do fio”. `app/docs/CORTES.json:1687` · `app/docs/LEIS.md:60` |
| `LAUDO-3010-JUIZ-DA-ACAO-DO-ADMIN` | LEI L-002 | “folha […], raio-X […] e vigia_fio.censo_alcance passam a LER esse juiz e perdem o predicado proprio”. `app/docs/CORTES.json:1771` · `app/docs/LEIS.md:60` |
| `CORTE-JUIZ-RESPONDIDA-JUIZ-NASCE` | LEI L-130 | “‘respondida’ = tem instante (respondida_em) E texto nao vazio apos o trim”. `app/docs/CORTES.json:1871` · `app/docs/LEIS.md:153` |
| `DST-L2-1800` | LEI L-061 | “o cartorio […] pergunta ao juiz dia_sem_trabalho”. O consumidor lê a decisão sobre a célula lavrada. `app/docs/CORTES.json:1991` · `app/docs/LEIS.md:97` |
| `END-L3-1800` | LEI L-040 | “a lista e ordenada por carga de orfa, para todos”. A própria L-040 já cita esse ID. `app/docs/CORTES.json:2012` · `app/docs/LEIS.md:90` |
| `CORTE-CADERNO-1330-3-DONO-DO-DIA` | LEI L-099 | “o que for CADASTRO ou BATIDA vai a lista do admin; so ESTRUTURA fica com o sistema”. `app/docs/CORTES.json:2198` · `app/docs/LEIS.md:124` |
| `NOTURNO-A-JANELA-NO-DIA-DO-TURNO-2411-0210` | LEI L-097 | “a janela de HE ancora no DIA DO TURNO do par”. A emenda da L-097 já remete ao dia do turno da L-085. `app/docs/CORTES.json:2446` · `app/docs/LEIS.md:117,119` |
| `ORDEM-ACERTO-0303-0850-RAZAO-1` | LEI L-002 | “HTML, PDF e folha_manda leem so dele”, para a razão da sobra. `app/docs/CORTES.json:2482` · `app/docs/LEIS.md:60` |
| `ORDEM-ACERTO-0303-0850-RAZAO-2` | LEI L-002 | “HTML, PDF e folha_manda leem so dele”, para o dia aberto descontada a sobra. `app/docs/CORTES.json:2490` · `app/docs/LEIS.md:60` |

### ATO — 60

| ID | Classificação | Frase decisiva |
|---|---|---|
| `O168-JUIZ-CSF` | ATO | “juiz pode_executar_csf nasce”. Declaração do juiz existente. A afirmação “MESMO predicado” foi superada pelo corte do veredito. `app/docs/CORTES.json:1405–1407` |
| `JANELA-NAO-SEGURA-POUSO` | ATO | “fim de semana NAO barra deploy que toca sitio de auth”. Regra histórica da janela por horário, retirada em 06/12. `app/docs/CORTES.json:1463` · `bin/deploy.sh:127–130` |
| `SMOKE-DO-APP-E-DO-[nome]` | ATO | “vale para HJ-091-POUSA-HOJE e JANELA-NAO-SEGURA-POUSO”. Nomeia o responsável pelo smoke desses pousos. `app/docs/CORTES.json:1470` |
| `EXCECAO-NOMINAL-6` | ATO | “FECHADA […] para estes 6 hashes e so eles”. A cura do hook é uma tarefa do mesmo aval. `app/docs/CORTES.json:1477` · `bin/tests/test_lei_akita.sh:389` |
| `E3-FIO-NAO-POUSA` | ATO | “nada pousa, P13 nao inverte, a copia […] fica guardada com ref”. `app/docs/CORTES.json:1484` |
| `FRAC5-SO-O-QUE-O-CORTE-MANDOU` | ATO | “pousa so o texto do agendar.html:10 dizendo o que o juiz cobra HOJE”. `app/docs/CORTES.json:1491` |
| `E3-V10-E-A-PROXIMA` | ATO | “em voo termina e pousa”. Essa decisão consta do `estado`, pois a `frase` remete ao texto integral. `app/docs/CORTES.json:1497–1498` |
| `LIBERA-B3-HOOKMSG` | ATO | “libera B3 HOOKMSG […] falta so o opus final”. `app/docs/CORTES.json:1505` |
| `LIBERA-B3-FRAC5` | ATO | “libera B3 FRAC5 […] refazer a suite na arvore final do texto […] e UM opus”. `app/docs/CORTES.json:1512` |
| `E3-V10-COMPLEMENTO-L129` | ATO | “pergunta VENCIDA sem resposta devolve o dia ao admin” foi substituído pelo critério de porta alcançável. As outras instruções são do pouso da v10. `app/docs/CORTES.json:1526,1533` |
| `LU-10` | ATO | “retirar o campo sem leitor”. Decisão de remoção no contrato de entrada do fio. `app/docs/CORTES.json:1602–1603` |
| `LU-13` | ATO | “B so DIRECAO […] medir frota antes; apply retroativo pede ! proprio”. `app/docs/CORTES.json:1624` |
| `LU-14` | ATO | “A so DIRECAO (remover com trilha); medir frota antes”. `app/docs/CORTES.json:1631` |
| `BO-DISPUTA-PARA-DE-DAR-VOLTA` | ATO | “o recorte c25 ja enfileirado termina […] depois dele a obra NAO recebe volta nova”. `app/docs/CORTES.json:1694` |
| `BO-DISPUTA-DESENHO-RAIZ` | ATO | “fica ESTACIONADA com a copia guardada” e a matriz “vira insumo da fase F1”. `app/docs/CORTES.json:1708` |
| `RESTART-PROGRAMADO` | ATO | “No PRIMEIRO destes dois momentos que chegar” roda o handoff e prepara o restart daquela sessão. `app/docs/CORTES.json:1715` |
| `EXCECAO-NOMINAL-5-E3` | ATO | “para estes 5 shas e so eles”. `app/docs/CORTES.json:1722` · `bin/tests/test_lei_akita.sh:392` |
| `FIO-E0-V4-E2 (LEI-TRANCA-E2-JUIZ)` | ATO | “Declara autoridade que JA era unica” e mantém “MESMO predicado e universo IGUAL” ao dar forma de lote. `app/docs/CORTES.json:1729` · `app/core/juizes.py:159` |
| `JUIZ-DIA-SEM-TRABALHO (F1C4-3-EMISSORES)` | ATO | “juiz dia_sem_trabalho nasce” e “os 4 emissores […] perguntam a ele”. Registra o juiz e a migração, com o predicado remetido ao aval anterior. `app/docs/CORTES.json:1736` · `app/core/juizes.py:139` |
| `JUIZ-ESTA-DESLIGADO-NASCE` | ATO | “o mesmo juiz serve o item 3”. A declaração extrai o predicado da unidade já cortada em `LEI-DESLIGADO-NAO-TRAVA`. `app/docs/CORTES.json:1743` · `app/colaboradores/services/desligamento.py:26–33` |
| `MODO-COMUM-PASSADO-SEM-TURNO (MODO-COMUM (d) da E4a-1, aval LEI-PASSADO-SEM-MARCOS)` | ATO | “JA e a unica autoridade MEDIDA” e “MESMO predicado […] e universo igual antes e depois”. `app/docs/CORTES.json:1764` · `app/chamados/services/fabrica_da_celula.py:317` |
| `JUIZ-TEM-GPS-NASCE` | ATO | “MESMA semantica da expressao que verificar_geofence tinha em linha”. Extrai e declara o predicado existente. `app/docs/CORTES.json:1792` · `app/ponto/services/geofence.py:126` |
| `JUIZ-DECISAOHE-VIGENTES-NASCE` | ATO | “Declara autoridade que ja era unica” com `revogada_em__isnull=True`. `app/docs/CORTES.json:1797` · `app/ponto/models.py:1282` |
| `CORTES-F2-F9-1611` | ATO | “as 8 perguntas […] respondidas pela lei do desenho ja escrita” e “REGISTRAR os cortes […] e nas matrizes”. Pacote de decisões de fatia. `app/docs/CORTES.json:1807` |
| `TRAVA-E-SITIO-1911` | ATO | “entra no brief da volta da BUG-PAR”. O pacote decide o sítio do plantio e a ordem da trava e da cota naquele recorte. `app/docs/CORTES.json:1815` · `app/chamados/services/materializacao.py:422` |
| `PISTA-2-EM-USO-1611` | ATO | “trava da VM = espinha […], pouso e push”. Essa distribuição foi superada pela rota escrita na skill, em que a inteira de pouso tem pista e a VM fica fora. `app/docs/CORTES.json:1823` · `.claude/skills/suite-e-pistas/SKILL.md:16–18,46` |
| `COMPLEMENTO-1-CORTES-F2-F9-1611` | ATO | “A marca [DEPENDE-F1] vale da LINHA ou do CONTRATO, o que for mais restritivo”. Decide a seleção dos REDs do pacote e o encaminhamento do cadastro citado. `app/docs/CORTES.json:1831` |
| `POUSOS-CONDICIONAIS-1611` | ATO | “Respondo ADIANTADO as tres paradas de pouso”. Condições dos lotes identificados. `app/docs/CORTES.json:1839` |
| `COMPLEMENTO-1-POUSOS-CONDICIONAIS-1611` | ATO | “So ORDEM; as condicoes dos itens 1, 2 e 4 nao mudam”. `app/docs/CORTES.json:1847` |
| `COMPLEMENTO-2-POUSOS-CONDICIONAIS-1611` | ATO | “a frase […] entra no CORTES.json” e “nenhum .py da obra muda”. Aval de registro do juiz e de pouso dos lotes, com conduta limitada ao resto do dia. `app/docs/CORTES.json:1855` |
| `REGISTROS-E-O10D-1611` | ATO | “Itens 1-3 REGISTRAR e LER; item 4 PREPARAR e depois CONSTRUIR”. `app/docs/CORTES.json:1863` |
| `CORTE-LU2-06-PAGA` | ATO | “a competencia 10/2026 das empresas 2, 3 e 4 foi PAGA fora do sistema”. Registra o tratamento desse pagamento pelo cadastro. `app/docs/CORTES.json:1879` |
| `EXCECAO-NOMINAL-7` | ATO | “so para o sha 4633d2c17”. `app/docs/CORTES.json:1886` · `bin/tests/test_lei_akita.sh:396` |
| `CORTE-LU2-07-EMPRESA-1` | ATO | “emp1 NAO esta em operacao; autoridade = Empresa.em_rollout”. A decisão é sobre o cadastro dessa empresa. `app/docs/CORTES.json:1893` |
| `COMPLEMENTO-2-PREPARA-ANTECIPADA` | ATO | “preparacao antecipada estendida a F3, F5, F6, F8 e F9”. `app/docs/CORTES.json:1900` |
| `COMPLEMENTO-3-PREPARA-ANTECIPADA` | ATO | “as cinco leituras […] partem sem esperar a volta 2”. `app/docs/CORTES.json:1907` |
| `RESPOSTAS-DEVOLVIDOS-1711` | ATO | “o RED fixa o caso inteiro”; “medir a causa de 4633d2c17”. Responde dois itens de revisão. `app/docs/CORTES.json:1914` |
| `O10-D-CONSTROI-NA-VAGA` | ATO | “construtor opus da sessao em copia do HEAD” para a O10-D, com portões próprios. `app/docs/CORTES.json:1921` |
| `COMPLEMENTO-2-QUEIMA-1711` | ATO | A `frase` remete ao “texto integral” e o `estado` registra “item 1 B3 liberado” e itens 2–4 substituídos. O resumo do contador está em `PROMPTS.md`. `app/docs/CORTES.json:1933–1935` · `app/docs/PROMPTS.md:2460` |
| `ENSAIO-DA-FOLHA-11` | ATO | A `frase` remete ao “texto integral”. O registro descreve o ensaio da competência 11 e auditoria “so medida, antes de 20/11”. `app/docs/CORTES.json:1940–1942` · `app/docs/PROMPTS.md:2461` |
| `COMPLEMENTO-1-PISTA-VOLTOU-1711` | ATO | A `frase` remete ao “texto integral”. O `estado` diz “item 3 RETIRADO” e remete a rota da espinha à PISTA-CERTIFICA-POUSO. `app/docs/CORTES.json:1947–1949` |
| `RESPOSTAS-1711-0900` | ATO | A `frase` remete ao “texto integral”. O pacote trata da série, do contador e do ensaio da folha da vez. `app/docs/CORTES.json:1954–1956` · `app/docs/PROMPTS.md:2463` |
| `[nome]-D1-1800` | ATO | “ate 15 min da vizinha E a mais de 90 min do proprio marco”. Essa formulação foi expressamente substituída às 19:50. `app/docs/CORTES.json:1975–1977,2118` |
| `VESPERA-1800` | ATO | “de quarta 18/11 18:00 ate o fim da simulacao de quinta 19/11”. Janela datada. `app/docs/CORTES.json:2019` |
| `CURA-DE-FASE-1800` | ATO | “o Ronald roda na quarta de manha, so --mes 11 --ano 2026”. `app/docs/CORTES.json:2026` |
| `B2-ENTRA-NA-VESPERA-2034` | ATO | “pousa so depois do fim da simulacao de quinta 19/11”. Aplica a janela datada à B2 e aos dependentes indicados. `app/docs/CORTES.json:2033` |
| `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES` | ATO | “1 opus + 3 Codex”. Emenda histórica ao teto de dois da L-126. A skill posterior escreve dois opus e o teto do wrapper em separado. `app/docs/CORTES.json:2230` · `app/docs/LEIS.md:149` · `.claude/skills/codex-e-agentes/SKILL.md:48,58` |
| `VIGIA-DO-TMUX-2311-1315` | ATO | “descongela […] SO a obra VIGIA-DO-TMUX”. O vigia voltou a ser congelado no corte das 18:10. `app/docs/CORTES.json:2334,2398` |
| `PAR-PELO-TURNO-2311-1320` | ATO | “esses periodos viram hora extra”. O texto inteiro foi substituído pela V2, que separa pareamento de apuração de HE. `app/docs/CORTES.json:2342,2374` |
| `RESPOSTA-LEI-PAR-PELO-TURNO-2311-1350` | ATO | “‘maior jornada continua real’, com nome e leitor na UI”. O corte inteiro foi substituído e o cadastro voltou no texto da V2. `app/docs/CORTES.json:2350,2374` |
| `RESPOSTA-DESENHO-F5-7A-2311-1350` | ATO | “o C6 decide sobre o estado de ANTES do ato; a F5 nao muda semantica”. Decide o escopo do item 7.a. `app/docs/CORTES.json:2358` |
| `VIGIA-DO-TMUX-INSTALA-2311-1350` | ATO | “excecao a marca CRON-15 SO para a linha do vigia”. Revogada expressamente no mesmo dia. `app/docs/CORTES.json:2366,2398` |
| `REORDENA-VAGA2-2311-1416` | ATO | “passa NA FRENTE da A-TELA-DO-DIA-LE-UM-JUIZ na vaga 2”. `app/docs/CORTES.json:2382` |
| `PISTA-CAMADAS-ULTIMA-VOLTA-2311-1812` | ATO | “a v5 […] e a ultima”. Limite dessa tentativa, sucedido pelo descongelamento citado na skill. `app/docs/CORTES.json:2406` · `.claude/skills/suite-e-pistas/SKILL.md:46` |
| `RESPOSTA-F0-2411-0050` | ATO | “F6 conta 2 chamadores de producao […] M1 fica na F0”. `app/docs/CORTES.json:2422` |
| `RESPOSTA-DESENHO-RESOLVER-2411-0110` | ATO | “o ato do Resolver entra como via nova em VIAS_QUE_VENCEM_A_RESPOSTA”. Escolha de implementação do Resolver. `app/docs/CORTES.json:2438` · `app/chamados/models.py:3045` |
| `APPLY-DXG-PASSIVO-11` | ATO | “passivo comp 11 DECLARADO-X-GRAVADO: hora declarada prevalece”. Aval de aplicação desse passivo. `app/docs/CORTES.json:2451` |
| `RETOMA-TUDO-1212-0725` | ATO | “ler o PROXIMO.md de cada obra e despachar JA”. Retomada das obras nomeadas após o restart. `app/docs/CORTES.json:2547` |
| `LIMPEZA-1-1212-0850` | ATO | “Apagar os 19 scripts sem chamador” e “FABRICANTE […] tirar o conceito”. Limpeza com escopo expresso. `app/docs/CORTES.json:2579` |
| `LIMPEZA-2-ALARME-1212-0850` | ATO | “o alarme_sessao_ociosa sai da maquina” e a cura anterior “FECHA SEM POUSO”. `app/docs/CORTES.json:2587` |

### Regra sem lei — 67

| ID | Classificação | Frase decisiva e onde a regra está escrita hoje |
|---|---|---|
| `PROPORCAO-POR-RISCO` | Regra sem lei | “CLASSE A […] escada inteira; CLASSE B […] UMA preverif Codex, opus final, smoke”. Princípio proporcional na conduta e classes no selo. `app/docs/CORTES.json:1372` · `CLAUDE.md:171–176` · `bin/selo_proporcao.py:1–16` |
| `PROPORCAO-POR-RISCO-B3-RESPOSTA` | Regra sem lei | “CLASSE B so se TODO arquivo […]” e “o selo checa CAMINHO”. `app/docs/CORTES.json:1379` · `bin/selo_proporcao.py:12–16,85` |
| `PROPORCAO-POR-RISCO-DOCS-E-PWA` | Regra sem lei | “app/docs/*.md entra na LISTA FECHADA” e a PWA de batida tem “EXCECAO nominal”. A L-106 citada trata do commit dos docs. `app/docs/CORTES.json:1386` · `bin/selo_proporcao.py:15,31–32,85` · `app/docs/LEIS.md:134` |
| `CONGELA-O-20` | Regra sem lei | “a lista so cresce por corte dele”; achado novo vai a `POS-20`, com as exceções do corte. Guarda específica na cópia [nao verificado]. `app/docs/CORTES.json:1393` |
| `PROPORCAO-FECHA-NA-V10` | Regra sem lei | “a prova de smoke da classe B e o clique dele, nao a flag” e `bater_ponto_v2.html` entra na exceção A. `app/docs/CORTES.json:1400` · `bin/selo_proporcao.py:15,85` |
| `O168-JUIZ-DO-VEREDITO` | Regra sem lei | “pai/destino seguro so com resposta SEM veredito; validada/materializada fecha normal”. `app/docs/CORTES.json:1414` · `app/chamados/models.py:2022` · `app/ponto/supra_juiz.py:777` |
| `RESPOSTAS-COERENCIA-1.1` | Regra sem lei | “sem comprovante a ausencia RECEBE em aguardando_documento”. `app/docs/CORTES.json:1421` · `app/ponto/services/ausencia.py:926–943` |
| `RESPOSTAS-COERENCIA-1.2` | Regra sem lei | “vencendo EXCLUI vencido”. `app/docs/CORTES.json:1428` · `app/ferias/models.py:255–261` |
| `RESPOSTAS-COERENCIA-1.3` | Regra sem lei | “basta UMA fracao >= 14 dias”. O juiz testa a maior fração. `app/docs/CORTES.json:1435` · `app/ferias/models.py:251,264–273` |
| `RESPOSTAS-COERENCIA-1.4` | Regra sem lei | “5 min por marcacao com teto de 10 no dia”. Constantes no motor. A aplicação conjunta nos caminhos do motor [nao verificado]. `app/docs/CORTES.json:1442` · `app/ponto/motor_calculo_v2.py:47–51,2204` |
| `RESPOSTAS-COERENCIA-1.5` | Regra sem lei | “dna.marcos NULO preve 480 com pausa do template; 540 so com pausa zero explicita”. O leitor documenta a colisão e conserva o caminho da pausa. Cobertura integral do caso de pausa zero explícita [nao verificado]. `app/docs/CORTES.json:1449` · `app/escala/utils.py:2447–2477` |
| `RESPOSTAS-COERENCIA-1.6` | Regra sem lei | “so STATUS_NO_TXT entra no TXT e o filtro mora DENTRO do juiz”. `app/docs/CORTES.json:1456` · `app/folha/export.py:799,819–834,876` |
| `E3-V10-DEGRAU-DONO-E-PORTA` | Regra sem lei | “primeiro, na ordem colab > admin, que tem ACAO ALCANCAVEL”; “sem porta” explícito. A L-129 cobre o caso de dívida do colab, e a escada está na tarefa do dia. `app/docs/CORTES.json:1533` · `app/docs/LEIS.md:151` · `app/chamados/services/tarefa_do_dia.py:48–56` |
| `LU-01` | Regra sem lei | “residual decidir: dono admin; chamado e rota”. `app/docs/CORTES.json:1540` · `app/chamados/services/tarefa_do_dia.py:790–795` |
| `LU-02` | Regra sem lei | “residual historico/None nao da dono: sem porta”. `app/docs/CORTES.json:1547` · `app/chamados/services/tarefa_do_dia.py:34–36,1191` |
| `LU-03` | Regra sem lei | “acao direta do admin com tela = porta; baldes do vigia leem o juiz”. `app/docs/CORTES.json:1554` · `app/chamados/services/tarefa_do_dia.py:54` · `app/chamados/services/vigia_fio.py:382` |
| `LU-04` | Regra sem lei | “pergunta em marco dispensado, fora de marco ou porta None NAO da dono”. A escada usa ação alcançável. As três guardas específicas juntas no código [nao verificado]. `app/docs/CORTES.json:1561` · `app/chamados/services/tarefa_do_dia.py:48–56` |
| `LU-05` | Regra sem lei | “balde proprio ‘sem acao disponivel’ na Folha”. `app/docs/CORTES.json:1568` · `app/folha/retrato_folha.py:195–196,227–230` |
| `LU-06` | Regra sem lei | “regra unica = particao_do_app”. A parte de resposta vazia remete à cura do escritor, coberta pela L-130. `app/docs/CORTES.json:1575` · `app/chamados/services/pergunta_no_app.py:106` · `app/docs/LEIS.md:153` |
| `LU-07` | Regra sem lei | “rota leva a porta do dono: porta_app”. `app/docs/CORTES.json:1582` · `app/chamados/services/tarefa_do_dia.py:847,1191–1192` |
| `LU-08` | Regra sem lei | “conferencia vale so para o par conferido”. Aplicação literal no código [nao verificado]. `app/docs/CORTES.json:1588–1589` |
| `LU-09` | Regra sem lei | “por episodio via batida_origem” e “foto fora do prazo tambem extingue”. `app/docs/CORTES.json:1596` · `app/api/foto_recebida.py:100,122` |
| `LU-11` | Regra sem lei | “via propria desligamento tambem para as mudas”. O caminho de desligamento está no código. A extensão às mudas [nao verificado]. `app/docs/CORTES.json:1610` · `app/chamados/juizes.py:2696–2697` |
| `LU-12` | Regra sem lei | “so chamado; disputa de desligado nao reabre”. O código registra a guarda de reabertura por cascata. `app/docs/CORTES.json:1617` · `app/chamados/models.py:1056` |
| `LU-15` | Regra sem lei | “chave do catalogo + dia do fato”. O lookup usa motivo e `data_evento`, com tratamento de episódio quando aplicável. `app/docs/CORTES.json:1638` · `app/chamados/models.py:3234–3259,4212` |
| `LU-16` | Regra sem lei | “silencio nao fecha; so fato na celula”. A L-125 escreve a regra de lastro para **cluster**. A mesma regra geral de chamado em outro sítio [nao verificado]. `app/docs/CORTES.json:1645` · `app/docs/LEIS.md:148` |
| `LU-18` | Regra sem lei | “admin nao da a primeira resposta pelo colab”. O ato posterior de Resolver encerra a pergunta pela via do supervisor. Uma guarda separada para a primeira resposta [nao verificado]. `app/docs/CORTES.json:1659,2326` |
| `LU-19` | Regra sem lei | “dia segue do colab ate ele decidir”. A cláusula “so depois de C9 vencida” foi superada pelo Resolver com pergunta aberta. O efeito na folha está aberto no próprio corte. `app/docs/CORTES.json:1666,2326` |
| `LU-20` | Regra sem lei | “nao validavel”. A frase disponível não identifica o caso. O predicado específico no código [nao verificado]. `app/docs/CORTES.json:1672–1673` |
| `LU-21` | Regra sem lei | “reinicia, com registro de cada recobranca”. `app/docs/CORTES.json:1680` · `app/chamados/models.py:607` · `app/chamados/services/disputa_emissao.p

[truncado em 20000 de 37246 caracteres]

## 13/12 14:53 · sessao da408e0e5cf6 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: ancorar CMP-16 e AUS-06 e regenerar o mapa com o selo de par relâmpago | onde: bin/gerar_inventario.py:266

## A. Inventário

**São duas causas para os 25 REDs.** Reproduzi 24 falhas de `CMP-16` e uma de `AUS-06` nos 21 testes da cópia. Com apenas os dois ponteiros corrigidos em memória, passaram os 21 testes e os dois casos de publicação que o selo roda em seguida. A etiqueta de `CMP-16` está na linha **475** da cópia. A linha **472** é o `def` que aparece no diagnóstico. [bin/tests/test_inventario_gerador.sh:6, bin/tests/test_grade_fonte_em_dados.py:895, bin/tests/test_grade_publicada.py:923, app/folha/tests/test_inventario_competencia.py:472, app/folha/tests/test_inventario_competencia.py:475]

| REDs | Causa observada | Onde cada grupo falha |
|---:|---|---|
| **17** | `CMP-16` aponta para `app/folha/export.py:1376`, em branco. O gerador para em `bin/gerar_inventario.py:266` antes das verificações de frase e lei que os testes querem exercitar. | Em `bin/tests/test_grade_fonte_em_dados.py`: frase e lei ausentes `:764`, `:767` (2), lei fora do cadastro e linha do RELATO `:770`, `:777` (2), corte com artigo ou pendência `:783`, `:788` (2), cortes válidos `:794` (3 subtestes), tipos/títulos/aval como corte `:803` (4 subtestes), sem lei vazia ou sem âncora `:810`, `:816` (2), formatos CLT `:824`, `:830` (2). |
| **7** | A mesma `CMP-16` impede a geração inicial esperada pelo teste. | Em `bin/tests/test_grade_fonte_em_dados.py`: validador compartilhado `:844`, novo carimbo `:952`, manifesto inválido `:975`, reuso da emissão `:993`, pedido de cópia `:1001`, fonte inválida `:1021`, JSON malformado `:1034`. |
| **1** | `AUS-06` aponta para `app/ferias/services.py:504`, também em branco. O censo percorre ausência antes de competência e para em `AUS-06`, mesmo quando o teste quer conferir `CMP-16`. | `app/folha/tests/_inventario_bateria.py:5`, `app/folha/tests/_inventario_c3_mutantes.py:104`, `app/folha/tests/_inventario_c3_mutantes.py:134`, `bin/tests/test_grade_fonte_em_dados.py:849`. |

### As 65 etiquetas da cópia

Encontrei **65 etiquetas literais**, distribuídas em 15 de escala, 12 de ausência, 16 de folha e 22 de competência. O censo também exige 65. Nas tabelas, **⚠** indica uma linha preenchida que passa pela checagem de `nascente`, mas caiu em outro assunto, cobre só parte da frase ou descreve uma decisão ainda documentada como pendente. **RED** indica linha em branco. Os dois leitores atuais conferem existência e conteúdo da linha, sem confrontar a frase com o código. [app/folha/tests/_inventario_bateria.py:5, app/folha/tests/_inventario_c3_mutantes.py:131, app/folha/tests/_inventario_c3_mutantes.py:163, bin/gerar_inventario.py:262]

**Escala** · a linha da etiqueta fica em [app/ponto/tests/test_inventario_escala.py](/home/ronald/codex_ws/2a8c89fd6d965c71a9e1fc208569e89eb9015e85/app/ponto/tests/test_inventario_escala.py:189).

| Etiqueta | Linha citada hoje | O que a frase descreve e onde ancorar |
|---|---|---|
| ESC-01 `:191` | `app/escala/utils.py:2284` · `return 0` de `recalibrar_ancora_retroativa` | ⚠ Soma a semana de segunda a sábado e preserva o repouso dominical. A grade vem de `grade_da_celula` e a apuração de `autoridade_do_periodo`. `app/ponto/tests/test_inventario_escala.py:202`, `app/escala/services/leitor_celula.py:487`, `app/ponto/services/espelho.py:1008`. |
| ESC-02 `:212` | `app/escala/utils.py:2284` · o mesmo `return 0` | ⚠ Dois plantões diurnos e o descanso entre eles. O teste lê a grade e os períodos de `autoridade_do_periodo`. `app/ponto/tests/test_inventario_escala.py:221`, `app/escala/services/leitor_celula.py:487`, `app/ponto/services/espelho.py:1008`. |
| ESC-03 `:230` | `app/escala/alimentacao.py:240` · `def vinculo_do_dia` | Aplica o vínculo antigo e o novo nos respectivos dias. |
| ESC-04 `:254` | `app/ponto/turnos.py:2943` · `out = []` em `dias_da_ausencia` | ⚠ Atribui o plantão noturno ao dia da entrada. O juiz é `turnos_do_colab` e o motor lê sua geometria em `MotorBase._dia_do_turno_do_par`. `app/ponto/turnos.py:1864`, `app/ponto/motor_calculo_v2.py:1039`. |
| ESC-05 `:274` | `app/ponto/motor_calculo_v2.py:1089` · `def calcular_noturnas` | Calcula a hora noturna reduzida a partir das marcações. |
| ESC-06 `:296` | `app/ponto/motor_calculo_v2.py:1037` · retorno de `_feriado_dobra_no_dia` | Aplica a regra de feriado ao plantão previsto. `app/ponto/motor_calculo_v2.py:1017`. |
| ESC-07 `:311` | `app/ponto/precedencia.py:259` · `def fatos_do_periodo` | Trata a folga do plantão quando coincide com feriado. |
| ESC-08 `:330` | `app/ponto/services/dia_pago.py:254` · incrementa `horas_folga_trabalhada` | Lança o trabalho autorizado na folga em campo próprio, uma vez. `app/ponto/services/dia_pago.py:160`. |
| ESC-09 `:354` | `app/docs/BACKLOG.md:2097` · `O169-CONTADOR-NAO-MEDIDO` | ⚠ Alerta de descanso abaixo de 11 h. A obra está em `INTERJORNADA-ALERTA` e o caso está pulado por falta do alerta. `app/docs/BACKLOG.md:2163`, `app/docs/FILA.md:23`, `app/ponto/tests/test_inventario_escala.py:349`. |
| ESC-09-HE50 `:385` | `app/docs/BACKLOG.md:2097` · o mesmo `O169` | ⚠ Decisão pendente sobre lançar o déficit em HE50. Âncora `pergunta-esc-09-he50`. `app/docs/FILA.md:41`. |
| ESC-10 `:390` | `app/ponto/motor_calculo_v2.py:1837` · inclui `autorizado` no retorno de `_janela_do_dia` | Conta a extra autorizada além da jornada. A linha é o insumo de autorização e o teste confere a apuração. `app/ponto/motor_calculo_v2.py:1677`, `app/ponto/tests/test_inventario_escala.py:395`. |
| ESC-11 `:405` | `app/ponto/motor_calculo_v2.py:3713` · põe o excedente de 120 min em `minutos_extra_100` | Conta todas as extras devidas, inclusive acima de duas horas. `app/ponto/motor_calculo_v2.py:3602`. |
| ESC-12 `:433` | `app/ponto/services/dia_pago.py:254` · acumula a rubrica de folga trabalhada | ⚠ A rubrica corresponde à frase. A dobra está descrita na exportação e o caso de domingo continua pulado pelo problema de pareamento. `app/folha/export.py:458`, `app/docs/FILA.md:19`, `app/ponto/tests/test_inventario_escala.py:424`. |
| ESC-13 `:457` | `app/ponto/services/dia_pago.py:267` · incrementa `horas_extras_100_feriado` | Separa em rubrica própria as horas em dobro do feriado que seria livre. `app/ponto/services/dia_pago.py:261`. |
| ESC-15 `:475` | `app/ponto/services/espelho.py:968` · campo `Autoridade.previstas` | ⚠ Mostra saída antecipada num dia de quatro horas sem inflar a falta. O caso chama `autoridade_do_periodo`, o motor registra a antecipação e `somar_periodos` a totaliza. `app/ponto/services/espelho.py:1008`, `app/ponto/motor_calculo_v2.py:2479`, `app/ponto/services/espelho.py:116`. |

**Ausência e férias** · a linha da etiqueta fica em [app/ponto/tests/test_inventario_ausencia.py](/home/ronald/codex_ws/2a8c89fd6d965c71a9e1fc208569e89eb9015e85/app/ponto/tests/test_inventario_ausencia.py:37).

| Etiqueta | Linha citada hoje | O que a frase descreve e onde ancorar |
|---|---|---|
| AUS-01 `:37` | `app/ponto/motor_calculo_v2.py:3773` · `dsr_ok = not faltas` | Efeito da falta confirmada no repouso pago do horista. `app/ponto/motor_calculo_v2.py:3602`. |
| AUS-02 `:55` | `app/ponto/services/dia_pago.py:431` · abona previsto menos coberto | Abona as horas devidas do dia de atestado. `app/ponto/services/dia_pago.py:399`. |
| AUS-03 `:74` | `app/escala/utils.py:1262` · docstring de `direcoes_da_linha`, sobre sobras | ⚠ Preservar a folga com atestado. O conflito está em `_marcar_ausencias`; o comportamento desejado está no achado. `app/escala/utils.py:1274`, `app/escala/utils.py:1328`, `app/docs/FILA.md:24`. |
| AUS-04 `:92` | `app/ponto/services/dia_pago.py:296` · acumula `horas_atraso` | Desconta atraso sem lançar falta integral. `app/ponto/services/dia_pago.py:160`. |
| AUS-05 `:111` | `app/ponto/services/dia_pago.py:378` · passa `furo_apurado` na lavra | A marcação incompleta é um furo com pergunta aberta, sem falta decidida. A linha fica em `lavrar`; o caso segue como achado. `app/ponto/services/dia_pago.py:160`, `app/docs/FILA.md:25`. |
| AUS-06 `:148` | `app/ferias/services.py:504` · **em branco** | **RED.** A frase inclui 30 dias e o terço de salário fixo. `registrar_gozo_historico` conta dias corridos; o teste marca o recibo e o terço como campo sem prova e confere só o gozo e a apuração do ponto. A âncora da frase inteira é `pergunta-ferias-recibo`. `app/ferias/services.py:511`, `app/ferias/services.py:531`, `app/ponto/tests/test_inventario_ausencia.py:157`, `app/docs/FILA.md:55`. |
| AUS-07 `:166` | `app/folha/export.py:90` · filtro de sobreposição de datas em `ausencias_na_janela` | O mesmo gozo atravessa dois recortes. `app/folha/export.py:71`, `app/ponto/tests/test_inventario_ausencia.py:173`. |
| AUS-08 `:184` | `app/ferias/services.py:49` · `def ferias_na_janela`, consulta de sobreposição | ⚠ O sítio consulta gozos. Quem conta os dias corridos, incluindo o feriado, é `registrar_gozo_historico`; `em_gozo_hoje` verifica a cobertura. `app/ferias/services.py:59`, `app/ferias/services.py:531`, `app/ponto/tests/test_inventario_ausencia.py:194`. |
| AUS-09 `:205` | `app/ponto/catalogo/ausencias.py:93` · cadastro `afastamento_inss` com efeito `SUPRIME` | Suspende faltas e cobranças durante o INSS e volta a contar trabalho no retorno. A linha é a fonte do efeito cadastrado. `app/ponto/tests/test_inventario_ausencia.py:202`. |
| AUS-10 `:231` | `app/ponto/services/dia_pago.py:431` · abona previsto menos coberto | Abona as horas previstas dos três dias de casamento. `app/ponto/services/dia_pago.py:399`. |
| AUS-11 `:260` | `app/ponto/models.py:565` · `class TipoAusencia` | Remete a licença particular ao efeito cadastrado. Para ancorar a consulta do efeito, `efeito_vigente`. `app/ponto/catalogo/ausencias.py:293`. |
| AUS-12 `:268` | `app/folha/export.py:207` · lápide sobre férias e abono fora do import mensal | ⚠ O comentário explica o destino do recibo. Para ausência e falta nos dois recortes, o teste lê `ausencias_na_janela` e `minutos_de_falta_por_dia`. `app/ponto/tests/test_inventario_ausencia.py:282`, `app/folha/export.py:71`, `app/folha/export.py:125`. |

**Folha** · a linha da etiqueta fica em [app/folha/tests/test_inventario_folha.py](/home/ronald/codex_ws/2a8c89fd6d965c71a9e1fc208569e89eb9015e85/app/folha/tests/test_inventario_folha.py:134).

| Etiqueta | Linha citada hoje | O que a frase descreve e onde ancorar |
|---|---|---|
| FOL-01 `:134` | `app/folha/export.py:419` · `def eventos_do_fechamento` | ⚠ Horas comuns no TXT. A lista de eventos tem extras, adicional e descontos; a rubrica de normais é `pergunta-normais-txt`. `app/folha/export.py:453`, `app/docs/FILA.md:56`. |
| FOL-02 `:150` | `app/folha/export.py:455` · evento `hora_extra_diurna` | Envia as extras autorizadas ao campo correspondente. |
| FOL-03 `:163` | `app/folha/export.py:460` · evento `folga_trabalhada_diurna` | Envia trabalho no repouso ao campo próprio. |
| FOL-04 `:179` | `app/folha/export.py:457` · evento `hora_extra_feriado_diurna` | Envia trabalho no feriado ao campo próprio. |
| FOL-05 `:193` | `app/folha/export.py:447` · comentário sobre adicional noturno | Envia as horas da base do adicional. O evento de `eventos_do_fechamento` está em `app/folha/export.py:461`. |
| FOL-06 `:208` | `app/ponto/motor_calculo_v2.py:3780` · incrementa `semanas_dsr_ok` | Preserva o repouso pago do horista assíduo. `app/ponto/motor_calculo_v2.py:3602`. |
| FOL-07 `:221` | `app/folha/export.py:215` · `def montar_bloco_falta` | ⚠ A frase fala em horas; o TXT testado leva um dia e sua data. `montar_bloco_falta` é o sítio da emissão e `pergunta-falta-unidade` é a âncora para horas. `app/folha/tests/test_inventario_folha.py:228`, `app/docs/FILA.md:58`. |
| FOL-08 `:242` | `app/folha/export.py:215` · `def montar_bloco_falta` | ⚠ Falta e perda do repouso em campos distintos. A função cobre a falta; o exportador trata DSR como reflexo e a rubrica procurada está em `pergunta-dsr-txt`. `app/folha/export.py:467`, `app/docs/FILA.md:57`. |
| FOL-09 `:257` | `app/folha/export.py:400` · `def rubrica_atraso_parcial` | Envia o atraso sem criar falta ou antecipação. A soma vira evento `atraso_diurno`. `app/folha/export.py:463`. |
| FOL-10 `:271` | `app/folha/export.py:419` · `def eventos_do_fechamento` | ⚠ Separa normais, extras e descontos. A função responde pela separação de extras e descontos; normais continua na fila. `app/folha/export.py:453`, `app/docs/FILA.md:56`. |
| FOL-11 `:294` | `app/ponto/janelas.py:26` · docstring do corte da janela | Põe dias de lados diferentes da virada nas folhas correspondentes. `app/ponto/janelas.py:22`. |
| FOL-12 `:317` | `app/ponto/services/dia_pago.py:109` · `def _dia_de` | Mantém o plantão noturno no período do dia da jornada, mesmo na virada. |
| FOL-13 `:335` | `app/folha/export.py:565` · junta linhas com CRLF em `conteudo_do_txt` | Mesmo TXT e mesmos totais ao repetir os dados. O sítio serializa os bytes; o teste compara também `agregar_export_dominio`. `app/folha/export.py:310`, `app/folha/tests/test_inventario_folha.py:344`. |
| FOL-14 `:360` | `app/folha/views.py:276` · `import json as _json` do aviso de reexportação | ⚠ Reemite e preserva o histórico. A função que emite é `gerar_dominio_txt`; quem grava cada versão é `ExportacaoDominio.registrar`. `app/folha/views.py:105`, `app/folha/views.py:264`, `app/folha/models.py:174`. |
| FOL-14-AVISO `:370` | `app/docs/LEIS.md:156` · **L-133**, sobre o juiz do par | ⚠ Aviso ao DP por mudança de valores. A lei citada na etiqueta é L-113 e o aviso específico está registrado como achado ainda pulado. `app/docs/LEIS.md:160`, `app/docs/FILA.md:22`, `app/folha/tests/test_inventario_folha.py:364`. |
| FOL-15 `:453` | `app/folha/export.py:34` · `def montar_linha_10`, leiaute local | ⚠ A aprovação externa de códigos e unidades está em `pergunta-fol-15`. `montar_linha_10` é a referência do formato local. `app/folha/export.py:35`, `app/docs/FILA.md:39`. |

**Competência** · a linha da etiqueta fica em [app/folha/tests/test_inventario_competencia.py](/home/ronald/codex_ws/2a8c89fd6d965c71a9e1fc208569e89eb9015e85/app/folha/tests/test_inventario_competencia.py:176).

| Etiqueta | Linha citada hoje | O que a frase descreve e onde ancorar |
|---|---|---|
| CMP-01 `:176` | `app/ponto/janelas.py:26` · docstring do corte da janela | Separa o feriado do dia 20 e o sábado 21. `app/ponto/janelas.py:22`. |
| CMP-02 `:195` | `app/folha/export.py:457` · evento `hora_extra_feriado_diurna` | Lança a dobra do feriado municipal trabalhado sem compensação. |
| CMP-03 `:223` | `app/ponto/services/fechamento.py:1142` · comentário sobre `inconsistencias` | ⚠ Preservar as horas e retirar a dobra com compensação integral. A decisão corrente de dobra é `MotorBase._feriado_dobra_no_dia`; a compensação desse caso está em `ACHADO-CMP-03` e `pergunta-cmp-03-etiqueta`. `app/ponto/motor_calculo_v2.py:1017`, `app/docs/FILA.md:20`, `app/docs/FILA.md:67`. |
| CMP-04 `:255` | `app/ponto/motor_calculo_v2.py:3780` · incrementa `semanas_dsr_ok` | Um só repouso quando domingo também é feriado. O contador pertence a `MotorComercial.calcular_mes`; a pergunta específica tem âncora própria. `app/ponto/motor_calculo_v2.py:3602`, `app/docs/FILA.md:68`. |
| CMP-05 `:272` | `app/ponto/motor_calculo_v2.py:3925` · `CICLOS_FERIADO_SIMPLES = frozenset({'12x36'})` | Plantão diurno de Natal sem dobra. A constante é insumo; `get_motor` resolve o ciclo e `_feriado_dobra_no_dia` aplica a regra. `app/ponto/motor_calculo_v2.py:3928`, `app/ponto/motor_calculo_v2.py:1017`. |
| CMP-06 `:292` | `app/core/regua_cct.py:477` · condição de dobra 12x36 em `get_motor_cct` | ⚠ Quanto pagar pelo plantão iniciado no Ano-Novo está em `pergunta-cmp-06`. A linha é da configuração atual. `app/core/regua_cct.py:428`, `app/docs/FILA.md:31`. |
| CMP-07 `:301` | `app/ponto/motor_calculo_v2.py:987` · `def _dia_do_turno` | ⚠ Horas civis de feriado no plantão da véspera de Natal. O método atribui o dia da jornada; a questão da rubrica está em `pergunta-cmp-07`. `app/ponto/motor_calculo_v2.py:1039`, `app/docs/FILA.md:32`. |
| CMP-08 `:309` | `app/ponto/motor_calculo_v2.py:987` · o mesmo `_dia_do_turno` | ⚠ Equivalente para a véspera de Ano-Novo. Âncora `pergunta-cmp-08`. `app/docs/FILA.md:33`. |
| CMP-09 `:318` | `app/ponto/motor_calculo_v2.py:3787` · começa a contar `dias_trab` no reflexo de DSR | ⚠ Divisor e arredondamento do primeiro DSR após admissão no sábado. Âncora `pergunta-cmp-09`. `app/docs/FILA.md:34`. |
| CMP-09-PONTO `:326` | `app/docs/LEIS.md:120` · **L-086**, sobre dobra de plantão | ⚠ Primeiro repouso sem falta, desconto ou cobrança. A lei indicada pela etiqueta é L-088. `app/docs/LEIS.md:122`. |
| CMP-10 `:352` | `app/ponto/motor_calculo_v2.py:3787` · o mesmo `dias_trab` | ⚠ Base de DSR após admissão no dia 21. Âncora `pergunta-cmp-10`. `app/docs/FILA.md:35`. |
| CMP-10-PONTO `:360` | `app/docs/LEIS.md:120` · **L-086** | ⚠ Admissão no sábado e repouso na folha nova, sem descontar o feriado anterior. Âncoras L-026 e L-088; o recorte vem de `periodo_apuracao`. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:122`, `app/ponto/janelas.py:22`. |
| CMP-11 `:390` | `app/ponto/motor_calculo_v2.py:3787` · o mesmo `dias_trab` | ⚠ Base de dois repousos após admissão no dia 20. Âncora `pergunta-cmp-11`. `app/docs/FILA.md:36`. |
| CMP-11-PONTO `:398` | `app/docs/LEIS.md:120` · **L-086** | ⚠ Preserva dois repousos sem desconto ao separar dias entre folhas. Âncoras L-026 e L-088. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:122`. |
| CMP-12 `:430` | `app/folha/export.py:974` · comentário do fechamento até a demissão para o TRCT | Encaminha o acerto de quem sai dia 20 à rescisão e informa o dia pendente ao DP. `classificar_export` encaminha e `informativo_rescisao` informa. `app/folha/export.py:876`, `app/folha/export.py:980`, `app/folha/export.py:1350`. |
| CMP-16 `:475` | `app/folha/export.py:1376` · **em branco** | **RED.** Os chamados ligados ao motivo de retenção saem de `_dias_sem_decisao`, no campo `chamados_acusadores`. `motivos_retencao_celula` chama esse laço. `app/folha/export.py:1311`, `app/folha/export.py:1387`, `app/folha/export.py:1421`. |
| CMP-13 `:495` | `app/folha/export.py:974` · comentário do TRCT | Encaminha eventos de janeiro à rescisão de quem saiu em 21/12. `classificar_export` chama `sai_pela_rescisao` com o fim da janela. `app/folha/export.py:54`, `app/folha/export.py:980`. |
| CMP-13-MOVIMENTO `:512` | `app/folha/export.py:453` · `return [` da lista de eventos | ⚠ Decisão sobre exportar normais de dezembro. Âncora `pergunta-cmp-13`. `app/docs/FILA.md:37`. |
| CMP-14 `:542` | `app/folha/export.py:974` · comentário do TRCT | Conta até a demissão e encaminha o acerto à rescisão. `app/folha/export.py:973`, `app/folha/export.py:980`. |
| CMP-14-DSR `:562` | `app/ponto/motor_calculo_v2.py:3773` · `dsr_ok = not faltas` | ⚠ A linha testa assiduidade dentro do recorte; a limitação do repouso está no recorte de dias usado por `MotorComercial.calcular_mes`. `app/ponto/motor_calculo_v2.py:3602`, `app/ponto/motor_calculo_v2.py:3766`, `app/ponto/motor_calculo_v2.py:3792`. |
| CMP-15 `:589` | `app/folha/export.py:207` · lápide sobre férias fora do import mensal | ⚠ A lápide explica o módulo próprio. A decisão sobre o recibo que atravessa dia 21 está em `pergunta-cmp-15`. `app/docs/FILA.md:38`. |
| CMP-15-PONTO `:599` | `app/folha/export.py:207` · a mesma lápide | ⚠ Preserva gozo sem desconto nas duas folhas e conta o retorno. O caso usa `ausencias_na_janela` e `autoridade_do_periodo`. `app/folha/tests/test_inventario_competencia.py:639`, `app/folha/export.py:71`, `app/ponto/services/espelho.py:1008`. |

### Cura e lista fechada

**Menor diff para os dois selos de host, ainda com linhas fixas, são três arquivos.** Em `app/folha/tests/test_inventario_competencia.py:475`, usar `app/folha/export.py:1387`. Em `app/ponto/tests/test_inventario_ausencia.py:148`, usar `app/docs/FILA.md:55`. O terceiro é `app/docs/MAPA-JUIZES.md:35`, com a linha da seção B. Os 23 casos do selo de inventário passaram com essas duas substituições em memória. A 

[truncado em 20000 de 27842 caracteres]

## 13/12 14:50 · sessao e9c2d09a4bee · PUBLICADOR-NUMA-PASSADA · leitura · origem=Code

RESUMO: achado | proximo: cronometrar a rodada e fechar a cadencia do alarme de disco | onde: bin/relato.sh:48

## 1. Já faz?

**Ainda não.** O disco roda sob a trava da publicação, o `ESTADO` nasce no início e uma rodada completa pode chamar `raspar_publico.py` três vezes. O anexo descreve o pedido. A execução abaixo vem do código da cópia. A identidade Git do hash não pôde ser confirmada nesta cópia. `bin/relato.sh:31–53`, `bin/relato.sh:154–167`, `bin/relato.sh:226–241`, `bin/codex_estado.sh:24–30` [nao verificado]

| Ordem | O que roda |
|---|---|
| 1 | Confere `markdown_it`, cria o temporário, espera até 600 s por `relato.lock` e exige que `DEST` seja um repositório Git. `bin/relato.sh:21–32` |
| 2 | Extrai a lista de nomes uma vez pelo `relato_nomes.sh`, via Django no schema `juliani`, e gera `BACKLOG-TOPO.md`. `bin/relato.sh:34–39`, `bin/relato_nomes.sh:8–24` |
| 3 | Executa retenção e depois medição de disco. Falhas são registradas e a rodada segue. Gera `ESTADO.md` e `SESSAO.md`, com saída fatal se um gerador falhar. `bin/relato.sh:41–57` |
| 4 | Confere afirmações de ato em `RELATO.md` e `RELATORIOS-PLANO.md`. Em caso de recusa, guarda o diagnóstico e insere o aviso após o título de `ESTADO.md`. A seleção exclui o **novo `RELATO`**. `RELATORIOS-PLANO.md` continua na lista geral. `bin/relato.sh:69–88`, `bin/relato.sh:226–241` |
| 5 | Copia a Grade privada, emite o `PLACAR`, confere a tomada e reconstrói o par raspado em temporário. Falha aqui encerra a rodada. `bin/relato.sh:93–143`, `bin/placar_grade.py:629–656` |
| 6 | Se o `RELATO` foi retido e existe cópia em `DEST`, raspa essa cópia em seu próprio caminho. Depois tenta o `CODEX-ESTADO` pela rede periódica. O produtor gera e raspa em temporário e só copia se o hash de conteúdo mudou. Falha fica restrita à página do Codex. `bin/relato.sh:145–167`, `bin/codex_estado.sh:22–38,54–56` |
| 7 | Tenta emitir o Inventário, confere e raspa a emissão, e instala o conjunto com os caminhos que serão incluídos no commit. Uma recusa do gerador ou da raspagem retém o Inventário. `bin/relato.sh:169–210`, `bin/gerar_inventario.py:549–600` |
| 8 | Regenera `AVAIS`, seleciona `NN_*.md` dos mapas, copia o par Grade/Placar já conferido e chama o raspador geral. Faz `git add`, verifica o índice, faz commit com caminhos explícitos e tenta o push. Índice sem diferença encerra sem commit. `bin/relato.sh:216–262` |

O **lote geral** recebe `AVAIS`, `ESTADO`, `SESSAO`, `RELATO` privado se liberado, `LEIS`, `MAPA`, `MAPA-JUIZES`, `GLOSSARIO`, `PLANO-PADROES`, `ARQUITETURA.mmd`, `RELATORIOS-PLANO`, `BACKLOG-TOPO`, `BACKLOG`, `CLAUDE.md` e os mapas selecionados. O segundo ponto direto é exclusivo do `RELATO` público retido. O ponto indireto recebe só `CODEX-ESTADO.md` e é alcançado se seu gerador passar. São **duas chamadas na rodada que chega ao fim com o gerador Codex bem-sucedido**, ou **três** se também houver `RELATO` retido com cópia pública. Sem alcançar a raspagem do Codex, subtraia uma. `bin/relato.sh:154–167,221–241`, `bin/codex_estado.sh:24–32`

Cada processo relê e decodifica `nomes.json`, monta tokens e alvos, compila o padrão por token solto e lê integralmente cada origem que recebeu. `CPF` e `APOS_ID` são compilados na importação de cada processo. Os nomes completos e prefixos ainda implicam buscas por alvo em cada texto, com regex em ramos da política de gerados. As chamadas repartem arquivos, portanto a repetição evitável é sobretudo preparar o mesmo universo. Grade/Placar e Inventário relêem o mesmo JSON e montam universos próprios, por portas estruturadas. O evento `.path` é uma execução independente. `bin/raspar_publico.py:15–40`, `bin/nome_no_texto.py:39–76,95–153`, `bin/relato.sh:125–142,179–188`, `bin/placar_grade.py:629–656`, `bin/gerar_inventario.py:561–600`, `bin/hasner-codex-estado.path:9–11`

## 2. Disco fora da publicação

- **Retenção.** `--aplicar --carimbo` faz até uma passada por hora sob `disco.lock`, com orçamento de 300 s para a passada e 120 s por produtor. Mede sessões e temporários, pode remover cópias elegíveis, comprimir logs e podar cache de build. Também usa `du` para medir diretórios e registra `df` antes e depois em `retencao.tsv`. `bin/retencao_disco.py:67–76,97–100,486–491,520–588,613–642`
- **Medição.** `--gravar` consulta `df` da raiz e do volume do Postgres. Quando falta o carimbo de consumidores ou ele tem pelo menos uma hora, roda `du -sxk` e `docker system df`. Grava tendência, fotografia e alarme. Vale o pior dispositivo medido, com `AVISO` a partir de 75% e `PAREI` a partir de 85%. `bin/disco_estado.py:44–51,82–102,130–187,236–265,461–474`
- **Leitores.** `gerar_estado.py` lê `logs/disco/linha.md` pela função `linha_gravada`, que informa idade e devolve `NAO MEDIDO` se a foto faltar, estiver malformada ou passar de duas horas. O handoff lê a linha irmã no topo do `RELATO` privado. O `PAREI` do disco sozinho não devolve o turno pelo Stop. Se apenas remover as chamadas, a foto envelhece, as trilhas deixam de avançar e a linha antiga do topo pode ficar lá sem reapuração. `bin/gerar_estado.py:302–303`, `bin/disco_estado.py:341–374,389–446`, `bin/handoff_sessao.sh:94–119`, `bin/tests/test_disco_estado.sh:559–582`
- **Chamador proposto.** O timer atual continua disparando `hasner-relato.service`. A unit aciona uma `hasner-disco.service` irmã por `Wants=`, sem ordenação que faça a publicação esperar. A irmã roda retenção e depois medição, com o mesmo `disco.lock` e afinidade dos vCPU de teste. Assim, o `ESTADO` pode pegar a última foto concluída e o novo alarme pode sair no próximo ciclo público. Validar essa ligação e a instalação da unit faz parte do ensaio. `bin/hasner-relato.timer:4–8`, `bin/hasner-relato.service:9–19`, `bin/recursos.sh:198–206`, `bin/relato.sh:41–50`, `bin/disco_estado.py:470–474` [nao verificado]

## 3. `ESTADO` no fim

O gerador foi colocado logo após o disco, o que permite ler a foto recém-gravada quando a medição passa. A dependência intermediária direta de `$TMP/ESTADO.md` é o aviso de retenção, que abre, lê e reescreve o arquivo. Depois dele, o consumidor é o lote geral. `bin/relato.sh:41–57,69–88,226–230`, `bin/gerar_estado.py:302–303`

O ponto de chegada proposto é **depois dos preparos e imediatamente antes do lote único**. A checagem guarda `RELATO_RETIDO` no meio e o aviso entra logo depois de gerar `ESTADO`. Git, painel tmux e horário serão capturados mais tarde na rodada. O Git consultado pelo gerador é o da raiz da aplicação, enquanto o commit de publicação ocorre em `DEST`. Se o gerador falhar, a rodada ainda deve parar antes de stage, commit e push. `bin/relato.sh:69–88,216–246`, `bin/gerar_estado.py:179–185,302–312,395–399`

## 4. Segurança, RED e mutante

**Uma passada significa uma chamada e um universo por lote geral.** Cada arquivo continua passando pelas substituições na ordem atual e por conferência de resíduo antes da escrita. Os exemplos abaixo são casos sintéticos propostos. A execução dos REDs e mutantes está [nao verificado]. `bin/raspar_publico.py:19–40`, `bin/nome_no_texto.py:95–153`

| Garantia a preservar | Caso RED | Mutante que deve cair |
|---|---|---|
| **Autoridade e recusa.** A lista vem do banco. Se o helper não obtém um arquivo com conteúdo, a publicação para. JSON ilegível ou inválido falha antes de processar pares. | Lista ausente ou JSON inválido. Nenhum documento do lote entra em stage ou commit. | Trocar a falha por universo vazio e seguir. `bin/relato_nomes.sh:8–24`, `bin/relato.sh:36`, `bin/raspar_publico.py:19–23` |
| **Nome inteiro e prefixos.** Primeiro alvos longos, incluindo prefixos de dois a quatro termos e o piso de oito caracteres. | Usar sobrenomes sintéticos de três letras e conferir a saída literal para nome inteiro e prefixo separados. Isso exercita a substituição de prefixo mesmo quando o detector de token solto não alcança o caso. | Remover a inclusão dos prefixos no universo. `bin/nome_no_texto.py:59–76,95–105,134–151` |
| **Contexto de ID.** Depois de `colNN`, a máscara consome o trecho inicial de tokens reconhecidos e preserva o ID e o restante. O detector contextual usa o critério de todos os tokens do trecho reconhecidos. | Com `ABC` no cadastro sintético, `col17 ABC OUTRO` precisa virar `col17 [nome] OUTRO`. `ABC` tem três letras e escapa da regra de token solto. | Remover `APOS_ID.subn`. `bin/nome_no_texto.py:41–42,63–74,107–118,144–151` |
| **Token solto e caixa.** A etapa cobre token elegível em caixa alta na prosa e também em Title Case no destino `SESSAO.md`. A política do token preserva a forma toda minúscula e as exceções de prosa. | Mesmo token sintético em coluna separada, em Title Case no `argv` da `SESSAO` e em minúsculas em frase de prosa. Comparar as três saídas. | Escolher a política pela origem temporária ou reduzir todo destino à regra de caixa alta. `bin/raspar_publico.py:28–31`, `bin/nome_no_texto.py:39–56,86–92,119–151`, `bin/tests/test_publicacao_sem_nome.sh:78–102` |
| **CPF.** Aplicar o padrão atual nos formatos compacto e pontuado e conservar a busca de resíduo. | Inserir as duas formas sintéticas e exigir `[cpf]` em ambas. | Remover `CPF.subn`. A conferência deve recusar o arquivo. `bin/nome_no_texto.py:41,118,152–153` |
| **Recusa e prova final.** Reusar `achados` antes de escrever e manter o selo de todos os caminhos de `git ls-files` do público. Falha de item obrigatório barra commit. Falha do `CODEX-ESTADO` conserva a cópia anterior e deixa o restante seguir. | Injetar resíduo depois da máscara. Repetir como item obrigatório e como `CODEX-ESTADO` opcional. Conferir saída, índice e commit em ambos. | Ignorar `resta` ou tratar toda falha opcional como fatal. `bin/raspar_publico.py:32–46`, `bin/codex_estado.sh:24–38`, `bin/relato.sh:166–167,241–262`, `bin/tests/test_publicacao_sem_nome.sh:51–76` |
| **Retenção com higiene.** O gate de `PROVA:` continua decidindo qual `RELATO` entra no lote. | Nova afirmação sem prova e cópia pública antiga com dado pessoal sintético. Exigir aviso no `ESTADO`, `SESSAO` publicada e cópia antiga higienizada, com conteúdo novo retido. | Omitir o par da cópia pública quando `RELATO_RETIDO` está preenchido. `bin/relato_afirma_com_prova.py:30–50,94–118`, `bin/relato.sh:69–88,145–156,229–238` |

Dois limites do código atual importam para a prova. `achados` compartilha o juiz da máscara e não testa separadamente todos os prefixos curtos, então o RED de prefixo precisa comparar o texto. E o diagnóstico de resíduo inclui o CPF literal, apesar do comentário no raspador. Na mudança proposta, o diagnóstico do lote deve imprimir só a classe do resíduo e o arquivo. A ocorrência desse diagnóstico em produção está [nao verificado]. `bin/nome_no_texto.py:134–154`, `bin/raspar_publico.py:32–39`

## 5. Censo de escritores, leitores e selos

| Artefato | Escritor → leitor |
|---|---|
| `nomes.json` da rodada | `bin/relato_nomes.sh:8–24` → `bin/raspar_publico.py:19–21`, `bin/relato.sh:135–142,179–188`, `bin/codex_estado.sh:24–30`. O selo do público obtém sua própria lista em `bin/tests/test_publicacao_sem_nome.sh:37–57`. |
| `ESTADO`, `SESSAO`, `BACKLOG-TOPO`, `AVAIS` | `bin/gerar_estado.py:398` e complemento em `bin/relato.sh:78–86`, `bin/gerar_sessao.py:96,114`, `bin/gerar_backlog_topo.py:41`, `bin/gerar_avais.py:94–105` → `bin/relato.sh:226–241`. |
| `RELATO` privado, `RELATO` público e documentos do lote geral | Para a linha de disco, `bin/disco_estado.py:413–446` usa o escritor de `app/core/esteira_vigia.py:850–866,919–931`. Leitores do privado no fluxo e no topo: `bin/relato.sh:70–71,231`, `bin/hook_stop_fila1.py:518–527`, `bin/handoff_sessao.sh:96–115`. Escrita pública pelo raspador e publicação pelo shell em `bin/raspar_publico.py:23–40`, `bin/relato.sh:154–156,221–262`. Origem externa dos mapas de `logs/MAPA-DOS-RIOS/` [nao verificado]. |
| `CODEX-ESTADO`, Grade/Placar, Inventário | `bin/gerar_codex_estado.py:162–178` → `bin/codex_estado.sh:24–38,70–85`. Grade/Placar: `bin/relato.sh:93–142,224`, `bin/placar_grade.py:610–656`. Inventário: `bin/gerar_inventario.py:70–78,549–600,723–729` → `bin/relato.sh:175–204,252`. |
| `consumidores.tsv`, `df.tsv`, `retencao.tsv`, `linha.md` | Consumidores e tendência são lidos e gravados em `bin/disco_estado.py:210–217,236–255`. Retenção é gravada em `bin/retencao_disco.py:486–491` e lida em `bin/retencao_disco.py:594–610`, inclusive pelo medidor em `bin/disco_estado.py:268–270`. Foto: `bin/disco_estado.py:341–374` → `bin/gerar_estado.py:302–303`. |

- **Selos pétreos a rodar.** `test_codex_estado.sh`, `test_codex_estado_evento.sh` e `test_relato_publica_claude_md.sh` nomeiam o raspador. `test_disco_estado.sh` e `test_parei_estaciona_so_a_obra.sh` nomeiam o hook e cobrem foto ou topo. `test_hook_esperando_com_prova.sh` leva o módulo de disco junto com o hook na fixture. `bin/codex_pergunta.sh:293–302,347–357`, `bin/tests/test_codex_estado.sh:11–13,100–119`, `bin/tests/test_codex_estado_evento.sh:27–30,57–82`, `bin/tests/test_relato_publica_claude_md.sh:9–20`, `bin/tests/test_disco_estado.sh:30,112–122,570–582`, `bin/tests/test_parei_estaciona_so_a_obra.sh:14,296–308`, `bin/tests/test_hook_esperando_com_prova.sh:198–203`
- **Selos fora da pétrea a rodar.** `test_publicacao_sem_nome.sh` varre o público com o mesmo juiz. `test_relato_afirma_com_prova.sh` cobre o gate. `test_placar_grade.sh`, `test_grade_fonte_em_dados.py` e `test_grade_publicada.py` cobrem Grade, Placar, Inventário e as fronteiras de publicação. `bin/codex_pergunta.sh:297–302`, `bin/tests/test_publicacao_sem_nome.sh:51–103`, `bin/tests/test_relato_afirma_com_prova.sh:20–45`, `bin/tests/test_placar_grade.sh:11–21`, `bin/tests/test_grade_fonte_em_dados.py:179–204,289–304,401–415`, `bin/tests/test_grade_publicada.py:1058,1247–1248`
- **Lista fechada proposta para o diff.** Opus construtor: `bin/raspar_publico.py`, `bin/tests/test_codex_estado.sh` e `bin/tests/test_disco_estado.sh`. Codex construtor: `bin/relato.sh`, `bin/codex_estado.sh`, `bin/disco_estado.py`, `bin/hasner-relato.service`, a nova `bin/hasner-disco.service`, `bin/recursos.sh` e `bin/tests/test_grade_fonte_em_dados.py`. O juiz usa a lista literal e o conteúdo dos selos na base e na cópia. A fixture da Grade precisa acompanhar a nova posição do `ESTADO` e do preparo Codex. `bin/codex_pergunta.sh:293–302,347–357`, `bin/disjuntor.py:4101–4116`, `bin/tests/test_grade_fonte_em_dados.py:179–232`

## 6. O que cronometrar

Pelo código, os candidatos mais fortes a dominar o tempo decorrido **com carimbo vencido** são as varreduras do disco e a retenção. Com carimbo vigente, medir a extração Django, a varredura dos JSONL, a reconstrução de Grade/Inventário, a máscara por alvo/token e o push. Ordem real de custo, duração e ganho estão [nao verificado]. `bin/disco_estado.py:130–187,247–250`, `bin/retencao_disco.py:520–588`, `bin/relato_nomes.sh:17–21`, `bin/gerar_sessao.py:45–53`, `bin/gerar_codex_estado.py:77–95`, `bin/placar_grade.py:629–656`, `bin/gerar_inventario.py:561–600`, `bin/nome_no_texto.py:95–153`, `bin/relato.sh:262`

Na sessão de construção, prefixar com `/usr/bin/time -f 'real=%e user=%U sys=%S rss=%M rc=%x'` em ambiente de ensaio. Comparar os mesmos documentos, carimbo de disco vigente e vencido, `RELATO` liberado e retido, e rodada com e sem push. Medir a espera de `flock` à parte. Os comandos a instrumentar são: [nao verificado]

- `bin/relato.sh`, `flock -w 600 9`, `git add`, `git commit` e `git push -q origin HEAD`. `bin/relato.sh:31,243–262`
- `bin/relato_nomes.sh "$TMP/nomes.json"`, `gerar_estado.py`, `gerar_sessao.py`, `relato_afirma_com_prova.py`, `placar_grade.py --placar`, `gerar_inventario.py --se-novo-deploy`, `gerar_avais.py`, geração do `CODEX-ESTADO` e cada chamada de raspagem. Depois, registrar o tempo e a contagem do lote único. `bin/relato.sh:36,53–71,107–114,154–188,216–241`, `bin/codex_estado.sh:24–38`
- `nice -n 19 ionice -c3 python3 bin/retencao_disco.py --aplicar --carimbo --quieto` e `python3 bin/disco_estado.py "$RAIZ" --gravar`, antes dentro do tempo da rodada e depois no serviço irmão. Separar `du -sxk` de `docker system df` na coleta. `bin/relato.sh:48–50`, `bin/disco_estado.py:130–187`

## 7. Menor diff e pergunta de lei

1. **Um lote.** Montar um par `RELATO` a partir do privado aprovado ou do público retido. Usar os mesmos bytes privados na checagem e na raspagem, pois o disco passa a poder escrever o topo em paralelo. `codex_estado.sh` prepara o bruto e instala a saída conferida usando o hash atual. O lote único recebe o `CODEX-ESTADO` como opcional e o raspa em temporário com o universo já carregado. Preservar a CLI vigente para o evento e a sonda. Grade/Placar e Inventário conservam suas portas de projeção e conferência. `bin/relato.sh:69–88,125–167,175–204,226–252`, `bin/codex_estado.sh:22–38,54–85`, `bin/codex_pergunta.sh:847,883`, `bin/placar_grade.py:610–656`, `bin/gerar_inventario.py:549–600`
2. **`ESTADO` por último no preparo.** Gerar após os demais preparos, inserir o aviso guardado e passar o arquivo pelo lote antes de qualquer stage. `bin/relato.sh:53,69–88,216–249`
3. **Disco em paralelo.** Mover as duas chamadas para a unit irmã, com retenção primeiro, medição depois e falhas independentes. Conferir afinidade e testar que um disco ocupado não prende `relato.lock`, que foto vencida continua explícita e que o alarme continua chegando ao topo. `bin/relato.sh:31,41–50`, `bin/recursos.sh:198–206`, `bin/retencao_disco.py:613–642`, `bin/disco_estado.py:355–374,461–474`

**Pergunta de lei 1.** O `AVISO` e o `PAREI` precisam sair no **mesmo ciclo público** em que o `df` detecta a mudança? Se a última foto concluída bastar, vale a unit irmã acima. Se o mesmo ciclo for obrigatório, separar `df` e atualização do topo numa etapa leve e tirar somente `du`, `docker system df` e retenção do caminho. O código atual dá ao disco a primeira oportunidade antes de ler o `ESTADO` e publicar o `RELATO`. O anexo não fixa a tolerância ao atraso. `bin/relato.sh:41–53,69–71,226–241`, `bin/disco_estado.py:236–265,470–474` [nao verificado]

## 13/12 14:50 · sessao 6c5e647ac8a1 · O235 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o recorte e conferir RED e mutante | onde: app/escala/tests/test_o235_ajuda_do_intervalo.py:57

- **D5.** A ajuda da grade informa que, ao salvar um dia com horário próprio sem par de pausa, o cadastro só confere o intervalo mínimo quando a jornada passa de 6 horas. O diff de produção se limita a essa frase. [wizard_tipo_escala.html](/home/ronald/wt-codex-o235-144736/app/templates/escala/wizard_tipo_escala.html:112)
- **D6.** O teste novo exige a frase e cobre, pela porta `salvar_tipo`, a aceitação da segunda 08h–13h sem par e a recusa da segunda 08h–17h pelo piso de 60 minutos, sem criar registro. Ambos os casos usam 5x2 com padrão 08h–17h e pausa 12h–13h. O smoke conserva as demais asserções. [Teste do cadastro](/home/ronald/wt-codex-o235-144736/app/escala/tests/test_o235_ajuda_do_intervalo.py:57) · [Smoke](/home/ronald/wt-codex-o235-144736/app/escala/tests/test_smoke_clique_wizard_preview.py:206) [nao verificado]
- **D7 e RED.** O mutante repõe “O modo da escala e o piso da jornada continuam valendo.” e remove a explicação sobre a conferência ao salvar. Apliquei e reverti o patch com `git apply` na raiz da cópia. As duas asserções textuais isoladas falharam na base e com o mutante, e passaram com a frase nova. [01.patch](/home/ronald/wt-codex-o235-144736/app/mutantes_c2/01.patch:9) · [r.md](/home/ronald/wt-codex-o235-144736/app/r.md:5) [nao verificado]

**[nao verificado]** Execução integral dos testes Django, gravação e recusa no banco, smoke no Chromium e certificação. [r.md](/home/ronald/wt-codex-o235-144736/app/r.md:6) [nao verificado]

## 13/12 14:49 · sessao 6bd4dd7994e4 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c57 retira a dispensa de `_fechar_disputa_se_quitada` do selo. O Vigia exclui âncoras `data_hora` na consulta e continua contando perguntas de marco com luz `None` ou `False`. [Selo](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/chamados/tests/test_contract_leitores_vitalidade.py:115) · [Vigia](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/chamados/services/vigia_fio.py:871)

Os dois testes novos falharam na BASE. Com a correção, passaram 33 checagens locais sem banco. Para rodar o selo com `django.test` indisponível, usei `unittest.TestCase` no lugar de `SimpleTestCase`. [Relato](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/r.md:8) [nao verificado]

- **01** Remove a exclusão da âncora. O teste recebe os dois PKs e total `2`. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/mutantes_c57/01-ancora-no-contador.patch:8) [nao verificado]
- **02** Descarta toda luz `None`. A pergunta de hora some e o total cai para `0`. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/mutantes_c57/02-excluir-luz-indeterminada.patch:9)
- **03** Restaura a dispensa. O selo deixa passar a leitura crua plantada. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/mutantes_c57/03-dispensa-no-selo.patch:8)

Os três patches foram aplicados na raiz da cópia, falharam por asserção e foram revertidos. Execução com Django, certificação pelo Code, verificação pelo opus e efeitos em produção [nao verificado]. [Relato](/home/ronald/wt-codex-saida-noturna-no-dia-certo-144421/app/r.md:16) [nao verificado]

## 13/12 14:46 · sessao 909428f0f734 · ORIGEM-DISPUTA-S84-RETRO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o teste Django, o mutante e a suíte | onde: app/ponto/tests/test_procedencia_batida.py:61

O único arquivo alterado foi `app/ponto/tests/test_procedencia_batida.py`. O subteste usa `filtro.choices(changelist)` e exige que a opção retornada pelo Admin reúna `?origem__exact=disputa_s84_retro` e `Marcação retroativa de disputa (S84)`. Usei apenas o estado do `ChangeList` necessário para gerar as opções sem consultar o banco. As asserções de campo, display e registro do filtro foram preservadas. `app/ponto/tests/test_procedencia_batida.py:42`, `:48`, `:50`, `:54`, `:57`, `:61`

| Decisão | Regra e RED |
|---|---|
| **D1** | A choice S84 está declarada no modelo. Retirá-la derrubou a checagem da tupla em memória. A validação do campo e o display no Django ficam [nao verificado]. `app/ponto/models.py:23` · `app/ponto/tests/test_procedencia_batida.py:48`, `:50` |
| **D2** | A procedência usa o rótulo do modelo. A função passou em memória com e sem pergunta. Restaurar o rótulo fixo derrubou a comparação do rótulo. `app/ponto/services/procedencia_batida.py:28`, `:75` · `app/ponto/tests/test_procedencia_batida.py:78`, `:91` |
| **D3** | A `0079` depende da `0078` e tem um único `AlterField`. O RED original informado na c1 foi a ausência da `0079`. Nesta volta, a troca da dependência pela `0077` derrubou a comparação em memória. `app/ponto/migrations/0079_alter_batida_origem_s84.py:6`, `:11` · `app/ponto/tests/test_procedencia_batida.py:97`, `:99` |
| **D4** | A chave gravada segue literal e a S84 segue dispensada de selfie. A BASE passou na sonda em memória. Incluir a S84 entre as origens de aparelho fez a função exigir selfie aos 91 minutos e derrubou a asserção. `app/chamados/services/materializacao.py:1704` · `app/ponto/registro_batida.py:101` · `app/ponto/tests/test_procedencia_batida.py:109` |
| **D5** | O diff da c2 ficou restrito ao teste. Acrescentar um `RunPython.noop` derrubou a checagem em memória da quantidade de operações, que passou de uma para duas. O estado das batidas em produção fica [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:24`, `:100` |
| **D6** | O RED de partida foi o `AttributeError` em `lookup_choices`, informado no brief na linha 55 da BASE. O mutante restaura esse acesso. Em memória, a nova asserção rejeitou separadamente a query incorreta e o rótulo incorreto. `app/ponto/tests/test_procedencia_batida.py:60`, `:61` |
| **D7** | O mutante de D1 também cobre D7. Sem a chave em `ORIGEM_CHOICES`, a asserção da linha 61 falhou em memória porque o par de query string e rótulo ficou ausente. A falha no `ChoicesFieldListFilter` real fica [nao verificado]. `app/ponto/models.py:23` · `app/ponto/tests/test_procedencia_batida.py:61` |

`git diff --check`, a compilação do arquivo de teste e `git apply --check` dos seis patches passaram. O Python local não importa `django.test`. **Pendências:** execução do subteste com o Django real, confirmação do RED de D7 pelo Code, suíte completa e verificação pelo opus [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:28`, `:61`

### Mutantes

**D1 e D7 — Retirar a choice da S84.** `app/ponto/models.py:23`

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -21,5 +21,4 @@
         ("excecao_autorizada", "Exceção autorizada pelo DP (CLT Art.468)"),
         ("reg_externa",        "Regularizacao externa (supervisao + confirmacao colab)"),
-        ("disputa_s84_retro",  "Marcação retroativa de disputa (S84)"),
     ]
 
```

**D2 — Restaurar o rótulo fixo.** `app/ponto/services/procedencia_batida.py:28`

```diff
diff --git a/app/ponto/services/procedencia_batida.py b/app/ponto/services/procedencia_batida.py
--- a/app/ponto/services/procedencia_batida.py
+++ b/app/ponto/services/procedencia_batida.py
@@ -28,4 +28,6 @@
 def rotulo_da_origem(origem):
     """Usa o rótulo de Batida.ORIGEM_CHOICES para as origens declaradas."""
+    if origem == 'disputa_s84_retro':
+        return 'plantada por resposta de disputa (passivo S84)'
     from ponto.models import Batida
     return dict(Batida.ORIGEM_CHOICES).get(origem, origem or 'origem nao registrada')
```

**D3 — Trocar a dependência da `0079` pela `0077`.** `app/ponto/migrations/0079_alter_batida_origem_s84.py:7`

```diff
diff --git a/app/ponto/migrations/0079_alter_batida_origem_s84.py b/app/ponto/migrations/0079_alter_batida_origem_s84.py
--- a/app/ponto/migrations/0079_alter_batida_origem_s84.py
+++ b/app/ponto/migrations/0079_alter_batida_origem_s84.py
@@ -5,5 +5,5 @@
 
     dependencies = [
-        ('ponto', '0078_ausencia_agendamento_ferias'),
+        ('ponto', '0077_ausencia_minutos_help_text_grade'),
     ]
 
```

**D4 — Classificar a S84 como origem de aparelho.** `app/ponto/registro_batida.py:101`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -99,5 +99,5 @@
 # CANAL NULL (batida de aparelho anterior ao deploy de 27/10, o campo nao se retropreenche): prazo de APK, que e o que o [nao verificado]
 # retro SEMPRE aplicou a toda batida de app, sem olhar o canal -- nenhuma disputa nasce nem some em relacao a antes.
-ORIGENS_DE_APARELHO = ('app',)
+ORIGENS_DE_APARELHO = ('app', 'disputa_s84_retro')
 PRAZO_SELFIE_MIN = {'pwa': 0, 'apk': 90}
 
```

**D5 — Acrescentar uma operação de dados inerte.** `app/ponto/migrations/0079_alter_batida_origem_s84.py:10`

```diff
diff --git a/app/ponto/migrations/0079_alter_batida_origem_s84.py b/app/ponto/migrations/0079_alter_batida_origem_s84.py
--- a/app/ponto/migrations/0079_alter_batida_origem_s84.py
+++ b/app/ponto/migrations/0079_alter_batida_origem_s84.py
@@ -9,4 +9,5 @@
 
     operations = [
+        migrations.RunPython(migrations.RunPython.noop),
         migrations.AlterField(
             model_name='batida',
```

**D6 — Restaurar o acesso a `lookup_choices`.** `app/ponto/tests/test_procedencia_batida.py:60`

```diff
diff --git a/app/ponto/tests/test_procedencia_batida.py b/app/ponto/tests/test_procedencia_batida.py
--- a/app/ponto/tests/test_procedencia_batida.py
+++ b/app/ponto/tests/test_procedencia_batida.py
@@ -22,7 +22,6 @@ from types import SimpleNamespace
 from unittest.mock import patch
 
 from django.contrib.admin import AdminSite, FieldListFilter
-from django.contrib.admin.views.main import ChangeList
 from django.contrib.auth.models import User
 from django.db import migrations
 from django.test import RequestFactory, SimpleTestCase, TestCase
@@ -53,12 +52,7 @@ class OrigemDisputaS84Test(SimpleTestCase):
             request = RequestFactory().get('/')
             self.assertIn('origem', admin.get_list_filter(request))
             filtro = FieldListFilter.create(campo, request, {}, Batida, admin, 'origem')
-            # Inicializar o ChangeList completo consultaria o banco.
-            changelist = ChangeList.__new__(ChangeList)
-            changelist.filter_params = {}
-            changelist.add_facets = False
-            opcoes = [(opcao['query_string'], opcao['display']) for opcao in filtro.choices(changelist)]
-            self.assertIn((f'?origem__exact={ORIGEM_S84}', ROTULO_S84), opcoes)
+            self.assertIn((ORIGEM_S84, ROTULO_S84), filtro.lookup_choices)
 
     def test_procedencia_s84_diz_o_vinculo_e_le_o_rotulo_do_modelo(self):
         from chamados.models import PerguntaDisputa
```

## 13/12 14:46 · sessao a366e28326a3 · O235 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: ajustar em D2 o alcance do piso no cadastro e repetir o recorte | onde: app/templates/escala/wizard_tipo_escala.html:112

## 1. Decisões do brief

- **D1 — cumprida.** A ajuda reproduz as três cláusulas pedidas. `app/templates/escala/wizard_tipo_escala.html:99`
- **D2 — cumprida na redação literal.** A ausência de janela fixa está correta. No contexto do cadastro, a frase sobre o piso tem o contraexemplo abaixo. `app/templates/escala/wizard_tipo_escala.html:112` · `app/escala/models.py:758` · `app/escala/models.py:806`
- **D3 — cumprida no diff fornecido.** As duas alterações de produção são texto. Os três blobs da cópia batem com o diff anexado. A identificação independente do commit e da base fica [nao verificado]. `x_diff_obra.txt:1` · `app/templates/escala/wizard_tipo_escala.html:99` · `app/templates/escala/wizard_tipo_escala.html:112`
- **D4 — cumprida pela porta `salvar_tipo`.** O teste confere 60 gravados na criação com vazio, 90 preservados na edição com vazio, 0 gravado em 4h e recusa em 9h pelo piso de 60, sem criar registro. `app/escala/tests/test_o235_ajuda_do_intervalo.py:29` · `app/escala/tests/test_o235_ajuda_do_intervalo.py:45`

## 2. BLOQUEIO — a obra criou a generalização sobre o piso

Em um **5x2 com padrão 08h–17h e pausa fixa 12h–13h**, declare uma segunda-feira própria **08h–13h sem par de pausa**. O padrão satisfaz o piso de 60 e fixa o modo. O dia próprio fica sem janela fixa. Para esse dia de 5h, a tabela dá piso de 15, mas o cadastro só verifica o dia nessa faixa quando há par explícito. Sem par, o laço pula toda jornada de até 6h. O cadastro aceita a combinação. A regra de apuração ainda pode aplicar o piso na sua própria etapa. A diferença é que a nova ajuda, dentro do cadastro, deixa entender que esse piso também é conferido ao salvar o dia. A lacuna da validação já vinha da main segundo o diff fornecido. A generalização no aviso veio com a obra. `app/templates/escala/wizard_tipo_escala.html:112` · `app/escala/models.py:6` · `app/escala/models.py:241` · `app/escala/models.py:345` · `app/escala/models.py:764` · `app/escala/models.py:783` · `app/escala/models.py:806` · `app/ponto/calculador/periodo.py:197`

## 3. Quem lê e quem escreve, por porta e combinação

| Porta ou caso | Comportamento |
|---|---|
| **Criar e editar no wizard** | O GET lê a duração para o input e o mapa do banco para montar a grade. O POST lê a duração como texto e decodifica o JSON da grade. `salvar_tipo` atribui a duração se o texto passar em `isdigit()` e atribui o mapa se a chave vier no payload. `TipoEscala.save()` deriva o modo, valida e então escreve. Vazio deixa 60 no objeto novo e conserva o valor anterior na edição, inclusive um zero prévio. Uma gravação ainda pode ser recusada pelo restante do cadastro. `app/templates/escala/wizard_tipo_escala.html:96` · `app/escala/views_wizard.py:34` · `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:80` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:177` · `app/escala/services/cadastro_tipo.py:246` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/models.py:109` · `app/escala/models.py:920` |
| **Grade e início de pausa preenchido** | A grade envia `{hi,hf}` quando o dia marcado tem entrada e saída, mas falta uma ponta da pausa, ou quando a caixa “sem pausa” está marcada. Na reabertura, `{hi,hf}` marca a caixa. Uma grade visível toda desmarcada envia `{}` e limpa o mapa. Ciclo sem grade envia vazio e a edição preserva o mapa. No padrão, só a hora de início da pausa também é insuficiente para derivar modo fixo. Um par completo em outro dia pode fixar o modo do tipo. `app/templates/escala/wizard_tipo_escala.html:313` · `app/templates/escala/wizard_tipo_escala.html:438` · `app/templates/escala/wizard_tipo_escala.html:478` · `app/escala/views_wizard.py:53` · `app/escala/models.py:241` |
| **Modo, duração `0` e duas pausas** | O `0` digitado chega como `'0'` e é atribuído. Em modo duração, o padrão de 4h aceita zero, o de mais de 4h até 6h exige 15 e o de mais de 6h exige 60, ressalvada a indenização no ramo de 60. Em modo fixo, as janelas comandam o piso. No padrão acima de 6h, dois pares completos podem somar para o piso. Num dia próprio sem par, nenhuma das duas janelas padrão é herdada. Um segundo par isolado pode ficar gravado sem fixar o modo. `app/escala/services/cadastro_tipo.py:234` · `app/escala/services/cadastro_tipo.py:246` · `app/escala/models.py:6` · `app/escala/models.py:313` · `app/escala/models.py:594` · `app/escala/models.py:783` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:872` |
| **Dia próprio acima de 6h e 12x36** | Em dia próprio de trabalho acima de 6h, sem par e sem indenização, o cadastro consulta a duração no modo duração e julga zero no modo fixo. A grade também aparece no 12x36 e define o horário quando o plantão cai naquele dia. A fase vem do vínculo. O ciclo por si só não liga `intervalo_indenizavel`, cujo default é `False`. `app/escala/models.py:105` · `app/escala/models.py:797` · `app/escala/models.py:822` · `app/escala/models.py:1429` · `app/templates/escala/wizard_tipo_escala.html:263` · `app/templates/escala/wizard_tipo_escala.html:295` |
| **Duplicar, admin e derivação** | “Copiar esta escala” chama `copiar_tipo`, que omite ambos os campos. Um original com 90 e grade própria gera, se a cópia passar, duração 60 e mapa nulo. O admin grava o objeto do `ModelForm` por `salvar_tipo_no_admin`, fora da interpretação de vazio do wizard. `derivar_tipo` parte do registro completo, aplica ajustes e salva. O executor pode sobrescrever a duração no ajuste A4. Um `0` inteiro passado diretamente a `salvar_tipo` também difere do `'0'` do formulário, pois `or ''` descarta o inteiro. Essas diferenças já existiam na main segundo o diff. `app/escala/views.py:155` · `app/escala/services/cadastro_tipo.py:246` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:24` · `app/escala/models.py:202` · `app/escala/services/escala_auto_executor.py:75` |

## 4. FILA — prévia, cascas e ajuda restante

- **Prévia, já na main.** Com o campo vazio, o objeto da prévia nasce com 60 na criação e parte da duração persistida na edição. A prévia não aplica a duração enviada e não exibe esses números. Com o mesmo horário padrão de 4h, o trecho de prévia não distingue os 60 da criação dos 90 conservados na edição. Para a grade enviada, a view passa a contagem, sem sobrepor o mapa no objeto usado pelo rótulo. `app/escala/views_wizard.py:226` · `app/escala/views_wizard.py:258` · `app/templates/escala/_wizard_preview.html:4` · `app/templates/escala/_wizard_preview.html:11` · `app/escala/models.py:575`
- **Cascas.** O mesmo template serve aos GETs de criar, criar sob pai e editar. `HX-Request` escolhe o fragmento do drawer e a URL direta usa a página cheia. As duas cascas recebem o mesmo texto. A ajuda de duração fica oculta na personalizada e a da grade aparece nos ciclos com grade. O texto novo permite quebra de linha. A largura mínima de 340 px do formulário já existia na main e pode exceder o espaço em telas estreitas. Encaixe visual nas duas cascas [nao verificado]. `app/escala/urls.py:21` · `app/escala/urls.py:25` · `app/escala/views_wizard.py:65` · `app/escala/views_wizard.py:89` · `app/templates/escala/wizard_tipo_escala.html:17` · `app/templates/escala/wizard_tipo_escala.html:279` · `app/templates/escala/tipos_lista.html:263`
- **Ajuda restante, já na main.** A ajuda das horas fixas ainda sugere que deixá-las vazias torna a intrajornada indenizada, embora a flag seja independente. Na personalizada, a instrução de deixar a pausa vazia quando o dia não tem intervalo também pode ser lida como ausência de desconto. A ficha usa “sem pausa declarada” e o quadro do DP lista violações de piso de 60 e erros de horário. A frase literal antiga apareceu na documentação histórica consultada. Outras superfícies do app fora da cópia [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:89` · `app/templates/escala/wizard_tipo_escala.html:293` · `app/escala/models.py:105` · `app/colaboradores/services/ficha.py:31` · `app/relatorios/pendencias.py:138` · `app/docs/BACKLOG.md:1665`

## 5. Sonda, RED e mutantes

**A obra preserva o que a sonda anterior prova.** A medição padrão retorna `undefined`, então `estado` é omitido do JSON nos chamadores antigos. Continuam as verificações do último POST, da rota e do header HX, da quarta com e sem clique, do reenvio à view real e das checagens de banco que já existiam. O novo caso mede a caixa na configuração do POST de prévia, chama `salvar_tipo` diretamente e reabre pelo GET real. Seu alcance é o sábado de 4h no drawer de edição. `app/escala/tests/test_smoke_clique_wizard_preview.py:58` · `app/escala/tests/test_smoke_clique_wizard_preview.py:106` · `app/escala/tests/test_smoke_clique_wizard_preview.py:164` · `app/escala/tests/test_smoke_clique_wizard_preview.py:178` · `app/escala/tests/test_smoke_clique_wizard_preview.py:201`

| Teste novo | Motivo esperado na produção da main e no mutante | [nao verificado]
|---|---|
| **Vazio** | A primeira asserção exige a frase com conservação na edição. A main trazia a ajuda antiga. M1 troca a cláusula de conservação por 60 e já é detectado na renderização de criação, onde as duas cláusulas aparecem juntas. `app/escala/tests/test_o235_ajuda_do_intervalo.py:29` · `x_red.txt:5` · `x_red.txt:8` |
| **Zero** | A primeira asserção exige a ressalva de validação. A main e M2 omitem essa ressalva. `app/escala/tests/test_o235_ajuda_do_intervalo.py:45` · `x_red.txt:6` · `x_red.txt:10` |
| **Dia próprio** | A primeira asserção exige a ausência de janela fixa. A main omite o aviso. M3 promete herança da pausa padrão com a caixa desmarcada. `app/escala/tests/test_smoke_clique_wizard_preview.py:206` · `x_red.txt:4` · `x_red.txt:12` |

O recorte registra **7/7 na candidata**, os três testes novos falhando sobre a produção da main e exatamente o teste correspondente falhando em cada mutante. Os nomes batem com os motivos esperados pelo código. A linha efetiva de cada falha no runner, a suíte inteira e efeitos em produção ficam [nao verificado]. `x_red.txt:2` · `x_red.txt:3` · `x_red.txt:7` · `x_red.txt:9` · `x_red.txt:11` [nao verificado]

## 13/12 14:44 · sessao 93f98bd2fd89 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: obter aval literal para fechar D4 no motor e rodar a íntegra pelo Code | onde: app/ponto/motor_calculo_v2.py:1066

Fechei as três entradas do TXT a partir de 11/2026 e apliquei o recorte à sombra, às projeções e à seleção do Partido. Rodei **15 testes novos da c30 em memória**, com dublês de infraestrutura, e **11 controles existentes**, incluindo C37 e os casos de 510, 675 e 530 minutos. Os **67 arquivos Python alterados** compilaram em memória e `git diff --check` passou. A suíte Django, o rollback em banco, Ruff, Vulture e o desempenho do calendário ficam **[nao verificado]**. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c30.py:19` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:241` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:229` · `app/core/tests/test_contract_esmeril.py:22` · `app/core/tests/test_selo_performance.py:409`

### Decisões

| Decisão | Entrega |
|---|---|
| **D1** | Seis dos sete arquivos do retorno integral ficaram iguais à main. Em `escala/utils.py`, ficou a passagem do instante real ao motor do Partido. O caso paga **180 + 240 min** e cobra **60 min de atraso**. O mutante que publica o instante do marco conserva o trabalhado e zera o atraso. A grade usa a forma legada. `app/escala/utils.py:315` · `app/escala/utils.py:620` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:414` |
| **D2** | `_turnos_do_colab_puro` voltou à previsão por segmento da main e transporta identidade, recusas e avisos. A reversão literal isolada da ata, em memória, trocou **180 por 120 min** em C11, **720 por 240 min** em C12 e desfez o envelope de C36. Mantive esses trechos. O recorte mínimo completo de `parear_turnos` ainda está **[nao verificado]**. `app/ponto/turnos.py:1195` · `app/ponto/turnos.py:1706` · `app/ponto/turnos.py:2070` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:393` · `app/ponto/tests/test_par_pelo_turno_he_c21.py:228` · `app/ponto/tests/test_par_pelo_turno_he_c21.py:410` |
| **D3** | O adaptador distingue envelope do juiz, bloco julgado do Partido e proposta da segunda receita. No RED mensal, a resposta do juiz conserva IDs, dia, **480 min** e **60 min de pausa**. A montagem anterior entregava o fragmento de **120 min**. Os controles de **510, 675 e 530 min** passaram em memória. A prova do envelope C9 repetido foi reescrita com as duas respostas explícitas. Sua execução fica **[nao verificado]**. `app/ponto/adaptador_motor.py:67` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:242` · `app/ponto/tests/test_par_pelo_turno_p3.py:44` · `app/ponto/tests/test_par_pelo_turno_p36.py:92` · `app/ponto/tests/test_par_pelo_turno_p6.py:104` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:34` |
| **D4** | O juiz desempata por instante e identidade. As 24 permutações do contato entregaram dois pares de **120 min**, sem perguntas. Os quatro B27 passaram a cobrar invariância sem `expectedFailure`. O motor ainda usa `tipo` na chave da deduplicação. O brief traz aval para o contrato, mas o aval literal para editar esse arquivo fica **[nao verificado]**. `app/ponto/turnos.py:1222` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:269` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378` · `app/ponto/motor_calculo_v2.py:1066` · `CLAUDE.md:119` |
| **D5** | `alimentacao.py` e o DIFF voltaram à main. `periodo.py` recebeu os dois cálculos legados locais. O fechamento e o DIFF passam `batidas_locais`. Na mesma fixture de 10 e 11, comparei as dez rubricas afirmadas pela sombra com a main. O ramo de falha técnica continua propagando com a flag ligada e distingue `RecusaDeProcedencia`. O fechamento real com essa flag fica **[nao verificado]**. `app/ponto/calculador/alimentacao.py:416` · `app/ponto/calculador/periodo.py:287` · `app/ponto/services/fechamento.py:1533` · `app/ponto/services/fechamento.py:1560` · `app/ponto/management/commands/diff_calculador.py:414` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:343` |
| **D6** | Preservei a partição publicada, `particionar_ft`, a noturna da dobra e a vigência de C37. Os controles deram **HE240 em 10** e **HE360 em 11**. O caso do Partido provou atraso **60** e antecipada **0**. A igualdade do atraso com célula isolada e em lote fica **[nao verificado]**. `app/ponto/calculador/regras.py:391` · `app/ponto/services/cartorio.py:286` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:229` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:414` · `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:130` |
| **D7** | `registrar` consulta a porta antes do `create`. O comando consulta nos dois modos e, desde 11, publica os `NOVO` após concluir as conferências do lote. O POST já consultava antes de aprovar. Uma recusa no registro agora sai do savepoint que contém aprovação e trilhas. O controle direto de outubro passou em memória. As aprovações independentes de Ponto ficaram fora da edição. `app/folha/models.py:174` · `app/folha/management/commands/regerar_txt_dominio.py:74` · `app/folha/management/commands/regerar_txt_dominio.py:156` · `app/folha/views.py:133` · `app/folha/views.py:152` · `app/ponto/views.py:1386` · `app/ponto/views.py:1539` |
| **D8** | `medir` lê o aviso mensal antes de pular o retido. O RED de `cadastro_zero` manteve outro colaborador apto e publicou um caso **NÃO MEDIDO**, com data. A matriz também cobrou C9 de 1.379 e 1.380, 12x36, Partido noturno, dobra e folga-feriado. Retirei `datas_conhecidas_da_retencao` e voltei o retrato à main. `app/folha/porta_export.py:394` · `app/folha/porta_export.py:577` · `app/folha/export.py:1439` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:289` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:301` |
| **D9** | Os REDs em memória conferiram o mesmo ID, conteúdo, hash e vigência após a recusa. O teste de segunda empresa também cobrou zero `NOVO` no lote recusado. A preservação no banco fica **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno_he_c30.py:65` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:152` |
| **D10–D11** | Os destinos dos 71 nomes estão abaixo. Os REDs novos estão em `he_c30`, e os mutantes seguem em texto. A íntegra, os rótulos de toda a matriz v5.1 e a passagem pelo fechamento real em 10 e 11 ficam **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno_he_c30.py:19` · `x_contrato_v5_1.md:180` |

### Produção que ainda difere de `07659dc8a`

| Arquivos | Regra que sustenta o delta |
|---|---|
| `app/core/medida_turno_do_par.py:261` | Selo das duas escritas de herança. A necessidade do delta após todo o recorte fica **[nao verificado]**. |
| `app/core/regua_cct.py:428` · `app/ponto/services/cartorio.py:286` · `app/ponto/management/commands/vigiar_motor_autoridade.py:34` | Vigência de C37 na fábrica, no cartório e na fábrica direta do vigia. |
| `app/escala/utils.py:315` | Instante real da marca para a pontualidade do Partido. O controle distingue 60 de 0 min de atraso. |
| `app/folha/export.py:1439` | Aviso da apuração na foto candidata e leitura da data publicada. |
| `app/folha/porta_export.py:382` · `app/folha/models.py:174` · `app/folha/views.py:152` · `app/folha/management/commands/regerar_txt_dominio.py:74` | Atestado, veto, rollback do POST e ordem de publicação do `NOVO`. |
| `app/ponto/adaptador_motor.py:67` · `app/ponto/turnos.py:1195` | Identidade, procedência, crédito único e transporte do julgamento. O recorte de semântica do pareador ainda é parcial. |
| `app/ponto/calculador/periodo.py:287` · `app/ponto/calculador/regras.py:391` | Compatibilidade da releitura legada e partição pagadora da dobra. |
| `app/ponto/janela_he.py:192` | Arredondamento por ponta publicada e leitura horária legada do riscado. |
| `app/ponto/motor_calculo_v2.py:2056` | Delta já presente na base da obra para partição, janela, seleção e excedente. O desempate por tipo em `:1066` permanece pendente de aval. |
| `app/ponto/services/dia_pago.py:168` · `app/ponto/services/fechamento.py:639` | Lavra, retenção do dia e encaixe da sombra. |

### Destino dos 71 nomes

A classificação segue o laudo. Os nomes agrupados compartilham a mesma intervenção. A execução de cada grupo, salvo os controles em memória descritos acima, fica **[nao verificado]**. `x_laudo_laco_c29.md:7` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:19`

**23 de porta, classe c.** As fixtures positivas declaram versão vigente e lista vazia. Os cenários de tentativa errada e ausência de medição continuam cobrando recusa.

- `test_Ra_cinco_textos` · `app/folha/tests/test_porta_estado_na_tela.py:33`
- `test_R4_lavrar_A_depois_B_no_mesmo_dia_conferir_A_passa`, `test_R5_clique_com_o_CRON_medindo_compartilha_a_medicao`, `test_R5_job_do_clique_mede_e_o_segundo_clique_recebe_o_TXT_ou_a_recusa` · `app/folha/tests/test_porta_sem_beco.py:28`
- `test_R8_concluir_da_A_levanta_e_B_passa`, `test_R8_A_levanta_e_B_passa_cada_uma_com_o_seu_estado`, `test_R8_A_sem_cartao_x_txt_e_B_passa`, `test_R8_numero_que_nao_fecha_na_A_e_FALHOU_dela_e_B_passa`, `test_R8_assumir_da_A_levanta_a_tentativa_do_clique_vira_FALHOU_e_B_passa`, `test_R8_encerrar_que_levanta_nao_aborta_a_seguinte` · `app/folha/tests/test_porta_sem_beco_item2.py:173`
- `test_R9_costura_real_a_cunhagem_levanta_uma_vez_e_a_recuperacao_cunha_a_MESMA_tentativa_e_a_falha`, `test_R9_costura_real_o_vigia_da_aberta_levanta_e_a_aberta_do_outro_fica_como_estava`, `test_R9_cron_cujo_assumir_levanta_deixa_FALHOU_com_o_motivo_e_B_passa_no_MESMO_disparo`, `test_R9_manual_sem_tentativa_cujo_medir_levanta_deixa_FALHOU_no_registro_que_ele_criou`, `test_R9_nao_rouba_nem_fecha_a_tentativa_aberta_de_outro_processo` · `app/folha/tests/test_porta_sem_beco_item2.py:517`
- `test_CONCLUIDO_sem_o_carimbo_DESTA_tentativa_nao_le_o_verde_antigo`, `test_tentativa_atrasada_nao_carimba_por_cima_da_sucessora`, `test_estado_le_o_relogio_UMA_vez`, `test_lavrar_verde_para_teste_passa_pelo_job` · `app/folha/tests/test_porta_sem_beco_item2.py:84` · `app/folha/porta_export.py:973`
- `test_R4_4_controle_sem_outra_aberta_assume_a_linha_do_dia_e_nao_ha_linha_propria`, `test_V1a_FALHOU_depois_do_verde_do_dia_e_FALHA` · `app/folha/tests/test_porta_sem_beco_item4.py:108` · `app/folha/tests/test_porta_sem_beco_v1.py:32`
- `test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais`, `test_FOL_14_correcao_reemite_e_preserva_historico_e_controles`. O registro de controle da empresa B também recebe o carimbo próprio. `app/folha/tests/test_inventario_folha.py:333` · `app/folha/tests/test_inventario_folha.py:397`

**10 de seleção, classe a.** A cura está no adaptador. As provas de dinheiro leem o resultado pagador, e as duas fixtures de receita concorrente declaram a origem separadamente.

- `test_partido_publica_as_pontas_e_o_vao_curto_sem_gozo`, `test_releitura_do_partido_tira_so_o_vao_ainda_fora_da_pausa_carimbada` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1051` · `app/ponto/tests/test_par_pelo_turno_he_c10.py:222`
- `test_c9_do_juiz_prevalece_sobre_a_divisao_do_partido`, `test_c9_partido_exclui_da_ponta_o_vao_que_nao_foi_gozo` · `app/ponto/tests/test_par_pelo_turno_p1.py:164` · `app/ponto/tests/test_par_pelo_turno_p1.py:529`
- `test_partido_preserva_vao_sem_gozo_no_par_unico_do_c9`, `test_partido_com_pausa_curta_conserva_o_trabalho_com_e_sem_c9`, `test_pausa_batida_de_45_min_publica_15_suprimidos_nos_pares_com_apuracao_legada`, `test_vao_marcado_sem_gozo_tem_geometria_propria_no_partido` · `app/ponto/tests/test_par_pelo_turno_p25.py:51` · `app/ponto/tests/test_par_pelo_turno_p3.py:44` · `app/ponto/tests/test_par_pelo_turno_p36.py:92` · `app/ponto/tests/test_par_pelo_turno_p6.py:104`
- `test_D6_envelope_julgado_vence_fragmento_da_segunda_receita`, `test_E2_envelope_C9_repetido_com_bloco_uma_vez` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:103` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:34`

**Outros 38.**

| Destino | Nomes e evidência |
|---|---|
| **c. Dublê da testemunha com a entrada completa** | `test_export_usa_o_dia_da_jornada_na_borda`, `test_periodo_sem_chave_e_medido_no_dia_civil`, `test_resultado_composto_vazio`, `test_he_da_cauda_entra_na_lista_e_nas_falhas_da_porta`. O controle civil passa pela competência 10. Em 11, chave ausente gera indisponibilidade. A testemunha da cauda conserva HE80 e teto zero. `app/ponto/tests/test_ramo2b_c2l_red_motor.py:181` · `app/ponto/tests/test_ramo2b_c2u_export.py:15` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:47` |
| **c. Assinaturas das entradas** | `test_leitor_expoe_n_ok_e_n_casadas_da_ata`, `test_grade_completa_reserva_turno_fixo_anterior_a_vespera_da_janela`, `test_reserva_fixa_nao_esconde_a_ancora_do_intermitente`. `app/ponto/tests/test_contagem_unica.py:91` · `app/escala/tests/test_dia_batida_c1.py:160` · `app/escala/tests/test_dia_batida_c1.py:218` |
| **c. Dublês escalares pelo leitor legado** | `test_MORDE_a_pontualidade_do_dia_sobrevive_ao_lote_da_frota`, `test_decl_60_pausa_na_cauda`, `test_excesso_le_a_base_gravada_pelo_motor`, `test_parcial_chega_ao_juiz_de_pontualidade`. Os gabaritos financeiros permanecem. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:130` · `app/ponto/tests/test_ramo2b_c2h_saida.py:217` · `app/ponto/tests/test_ramo2b_c2h_saida.py:307` |
| **c. Fonte, retenção e selo** | `test_releitura_do_c9_autorizado_conserva_desconto_e_he_do_motor` alimenta a foto. `test_g06_backfill_retido_devolve_foto_sem_escrita` injeta o aviso na apuração consumida pelo fechamento. `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` reconhece o sítio atual da exceção de sistema. `app/ponto/tests/test_par_pelo_turno_he_c10.py:199` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:103` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:296` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:508` |
| **d. Sombra legada** | `test_MORDE_do_dia_recebe_os_nomes_POR_DIA`, `test_par_inteiro_com_pausa_noturnas_descontam_a_pausa_uma_vez`, `test_v3_B_P4b_o_par_REPETIDO_paga_UM_turno_UMA_vez`, `test_v3_B_P4c_par_INTEIRO_antes_do_marco_ainda_inverte_e_o_portao_conta`. `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` conserva as asserções de dinheiro no motor, na lavra pagadora e no TXT. `app/ponto/tests/test_s5b_porta_unica.py:182` · `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:129` · `app/ponto/tests/test_o280_bateria_da_lei.py:4810` · `app/ponto/tests/test_o280_bateria_da_lei.py:4974` · `app/ponto/tests/test_feriado_um_juiz_porta.py:936` |
| **d. Retrato e Cadastro x Realidade** | `test_RED_lavra_furo_com_turno_grava_a_decisao_e_retencao_le_o_painel` voltou à main. `test_D12_mesmo_dia_duas_causas_e_aviso_sem_dia_na_foto` cobra as duas causas datadas e o aviso sem dia no leitor mantido. `test_MORDE_dono_ESTRUTURA_sem_porta_de_regularizacao`, `test_MORDE_vinculo_que_cobre_o_dia_e_par_fechado_dono_ESTRUTURA`, `test_RED_dono_BATIDA_com_entradas_reais_sem_saida_abre_regularizacao` voltaram aos controles da main no arquivo. `app/folha/tests/test_os6_botao_do_dia_c6.py:37` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:164` · `app/ponto/tests/test_col129_teto_vira_lista.py:195` |
| **d. Projeção visual e mensagem** | `test_MORDE_a_palavra_da_PONTA_vem_do_dado_e_nao_do_markup`, `test_MORDE_o_espelho_le_as_duas_pontas_publicadas`, `test_a_tela_risca_o_relogio_e_diz_o_artigo` voltaram aos controles legados de riscado, com as duas pontas preservadas no teste do núcleo. `test_resumo_publica_o_estado_e_o_rotulo_apenas_para_a_ponta` saiu com a projeção e tem os controles legados de estado pendente e recusado. `test_falha_capturada_da_folha_nao_vira_negativa_certa` voltou à mensagem da main. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:80` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:108` · `app/ponto/tests/test_dstl1_espelho_le_a_decisao_de_he.py:109` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:822` |
| **b. Dia e invariância** | `test_l2_a_resposta_da_lei_caso_a_caso` cobra T720 e I60 em D e a pergunta da última marca com zero crédito em D+1. `test_v3_B_B27_a_ORDEM_da_lista_de_batidas_MOVE_o_dinheiro_do_dia`, `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia`, `test_l2_B27b_PINADO_o_dia_EM_ABERTO_depende_da_ordem_de_entrada`, `test_l2_B27c_PINADO_a_ordem_de_entrada_MOVE_DINHEIRO` agora cobram invariância. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378` |
| **a. Pendente de aval** | `test_MORDE_o_motor_nao_pareia_batida_por_tipo` ainda encontra `b.tipo == 'E'` na chave do motor. `app/ponto/tests/test_bug100_intra_da_autoridade.py:168` · `app/ponto/motor_calculo_v2.py:1066` |
| **Selos transversais** | `test_vulture_zero` recebeu de volta um consumidor de `batidas_locais`. Em `test_ruff_zero`, tratei as origens apontadas no log fornecido. `test_calendario` conserva o teto de 55 consultas e precisa de nova medição. Os três resultados ficam **[nao verificado]**. `app/ponto/calculador/alimentacao.py:518` · `app/core/tests/test_contract_esmeril.py:22` · `app/core/tests/test_selo_performance.py:409` |

### Mutantes para o relato

| Regra | Alteração a aplicar e efeito esperado |
|---|---|
| **D1, exceção do recorte** | Em `_celula_do_marco`, trocar `instante.isoformat()` por `dt_prev.isoformat()` na publicação. Em memória, o atraso caiu de **60 para 0 min**. `app/escala/utils.py:329` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:414` |
| **D2** | Substituir `papel_por_minuto_da_ata` pela função da main. Em memória, C11 mudou do par `1/3` com **180 min** para `2/3` com **120 min**. `app/ponto/turnos.py:1706` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:393` |
| **D3** | Substituir `periodos_de_turnos` pela função de `d56d0ef6`, mantendo as duas respostas da fixture. Em memória, o teste recebeu `101/102` com **120 min** em lugar de `1/4` com **480 min**. `app/ponto/adaptador_motor.py:67` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:242` |
| **D4** | Em `parear_turnos`, trocar a chave `(b.timestamp, identidade_da_batida(b))` por `b.timestamp`. O RED de contato cobra os dois pares e zero perguntas. A ordem antiga produziu um aberto em memória. O mutante do desempate dentro do motor fica **[nao verificado]**. `app/ponto/turnos.py:1222` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:269` |
| **D5** | Repor `segmentos_do_motor` e `rubricas_por_dia` de `d56d0ef6`. Em memória, o dia desapareceu da sombra em 10 e 11. Para o encaixe real, trocar `batidas_locais=` por `para_lavratura=True` no fechamento. A execução desse segundo mutante fica **[nao verificado]**. `app/ponto/calculador/alimentacao.py:42` · `app/ponto/services/fechamento.py:1533` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:343` |
| **D6** | No ensaio em memória, elevar `VERSAO_HE_POR_JORNADA` de `6` para `7`. O C37 de 11 voltou de **360 para 240 min**. `app/ponto/motor_calculo_v2.py:3317` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:233` |
| **D7** | Remover, separadamente, a consulta de `registrar`, a primeira consulta do comando, o savepoint do POST e a publicação deferida do lote. O retorno conjunto das entradas antigas foi vermelho em memória. Os mutantes isolados ficam **[nao verificado]**. `app/folha/models.py:174` · `app/folha/management/commands/regerar_txt_dominio.py:83` · `app/folha/management/commands/regerar_txt_dominio.py:156` · `app/folha/views.py:152` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:70` |
| **D8** | No ramo de item retido de `medir`, retirar a leitura de `avisos_mensais` e saltar direto. Com o `medir` anterior, o RED em memória caiu de **1 caso não medido para 0**, com o outro colaborador ainda apto. `app/folha/porta_export.py:577` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:289` |

A dúvida operacional é o aval específico para retirar o desempate por tipo no motor. A dúvida técnica restante é quanto do pareador ainda pode voltar à main preservando C09, C11, C12 e C36. Igualdade da sombra no fechamento real, SQL do calendário, produção 

[truncado em 20000 de 20232 caracteres]

## 13/12 14:22 · sessao 38235c57291c · LOST-UPDATE-AUSENCIA · construtor · origem=Code

Corrigi o teste para executar `_insumo_da_folha` e injetar a divisão por zero no `SELECT` após o `INSERT`, independentemente dos aliases. O teste confirma que o anexo novo existe no momento da injeção, exige exatamente uma injeção e mantém as verificações de SQLSTATE `22012`, ausência de linha e storage vazio. [Teste](/home/ronald/wt-codex-lost-update-ausencia-125715/app/ponto/tests/test_lost_update_ausencia_c7.py:156) [nao verificado]

A conferência dos filtros `INSERT`, `SELECT`, `FOR UPDATE`, `UPDATE` e `RELEASE SAVEPOINT` está no relatório. O contexto que mudou foi o da injeção no teste. [D4 e D5](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:6) [nao verificado]

**Mutantes para o RED.** Restaurar o prefixo sem `AS` ou trocar a leitura do produto por `insumo_depois = {}` deixa a contagem em zero. Substituir a limpeza por `_anexo_orfao_apagado = False` deve deixar o anexo no storage. A simulação sem banco reproduziu essas falhas. [Mutantes e resultados](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:7)

O Ruff **0.17.4** passou. A versão fixada **0.16.4**, a execução no PostgreSQL, a lista completa dos mutantes c7 e a certificação pelo Code e pelo opus ficam [nao verificado]. [Relatório](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:9) [nao verificado]

## 13/12 14:18 · sessao 2c8051692ced · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir | onde: app/ponto/motor_calculo_v2.py:2694

## 1. Triagem dos 71 nomes

A he_c28 teve 43 nomes vermelhos e a he_c29 teve 71. São 11 recorrentes, 32 que saíram e 60 que entraram. Contando cada método uma vez, x2 traz 69 nomes em 74 ocorrências, incluídos os subtestes. Os dois nomes sem ocorrência em x2 estão identificados abaixo. A execução da íntegra na main, a reexecução após o recorte e o efeito em produção ficam [nao verificado]. `x1_duas_voltas.md:3` · `x1_duas_voltas.md:16` · `x1_duas_voltas.md:78` · `app/ponto/tests/test_o280_bateria_da_lei.py:5019` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:371`

### 23 positivos da porta com carimbo legado — (c)

Os positivos de novembro usam `_zero` ou `lavrar_verde_para_teste`. Ambos entregam zero sem os dois campos novos. O escritor só copia os campos presentes, e `estado_da_porta` exige versão vigente e `par_nao_medido=[]` desde 11. A main aceitava zero da tentativa correspondente com esse carimbo. A cura é declarar a medição vigente nas fixtures positivas e conservar os casos de recusa. `app/folha/tests/test_porta_sem_beco.py:27` · `app/folha/porta_export.py:859` · `app/folha/porta_export.py:969` · `app/folha/porta_export.py:1471` · `07659dc8a:app/folha/porta_export.py:1425`

| Arquivo | Métodos |
|---|---|
| `app/folha/tests/test_porta_estado_na_tela.py:46` | `test_Ra_cinco_textos` |
| `app/folha/tests/test_porta_sem_beco.py:171` | `test_R4_lavrar_A_depois_B_no_mesmo_dia_conferir_A_passa`, `test_R5_clique_com_o_CRON_medindo_compartilha_a_medicao`, `test_R5_job_do_clique_mede_e_o_segundo_clique_recebe_o_TXT_ou_a_recusa` |
| `app/folha/tests/test_porta_sem_beco_item2.py:175` | `test_R8_concluir_da_A_levanta_e_B_passa`, `test_R8_A_levanta_e_B_passa_cada_uma_com_o_seu_estado`, `test_R8_A_sem_cartao_x_txt_e_B_passa`, `test_R8_numero_que_nao_fecha_na_A_e_FALHOU_dela_e_B_passa`, `test_R8_assumir_da_A_levanta_a_tentativa_do_clique_vira_FALHOU_e_B_passa`, `test_R8_encerrar_que_levanta_nao_aborta_a_seguinte` |
| `app/folha/tests/test_porta_sem_beco_item2.py:520` | `test_R9_costura_real_a_cunhagem_levanta_uma_vez_e_a_recuperacao_cunha_a_MESMA_tentativa_e_a_falha`, `test_R9_costura_real_o_vigia_da_aberta_levanta_e_a_aberta_do_outro_fica_como_estava`, `test_R9_cron_cujo_assumir_levanta_deixa_FALHOU_com_o_motivo_e_B_passa_no_MESMO_disparo`, `test_R9_manual_sem_tentativa_cujo_medir_levanta_deixa_FALHOU_no_registro_que_ele_criou`, `test_R9_nao_rouba_nem_fecha_a_tentativa_aberta_de_outro_processo` |
| `app/folha/tests/test_porta_sem_beco_item2.py:90` | `test_CONCLUIDO_sem_o_carimbo_DESTA_tentativa_nao_le_o_verde_antigo`, `test_tentativa_atrasada_nao_carimba_por_cima_da_sucessora` |
| `app/folha/tests/test_porta_sem_beco_item2.py:330` | `test_estado_le_o_relogio_UMA_vez`, `test_lavrar_verde_para_teste_passa_pelo_job` |
| `app/folha/tests/test_porta_sem_beco_item4.py:113` | `test_R4_4_controle_sem_outra_aberta_assume_a_linha_do_dia_e_nao_ha_linha_propria` |
| `app/folha/tests/test_porta_sem_beco_v1.py:34` | `test_V1a_FALHOU_depois_do_verde_do_dia_e_FALHA` |
| `app/folha/tests/test_inventario_folha.py:342` | `test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais`, `test_FOL_14_correcao_reemite_e_preserva_historico_e_controles` |

### 10 vermelhos de seleção e crédito — (a)

O Partido combina duas respostas de pareamento. O adaptador monta blocos e só associa um fragmento ao envelope C9 quando satisfaz contenção e identidade compartilhada. O filtro mensal preserva candidatos que chegam como donos da própria identidade. Nas fixtures de x2, envelope e blocos sobrevivem juntos. Isso explica tanto as contagens de períodos quanto os valores em dobro, 510→1.020, 675→1.350 e 530→1.060. D1b e P7 dão um único crédito. A seleção precisa preservar a procedência do candidato e os blocos realmente julgados como separados. `app/ponto/motor_calculo_v2.py:605` · `app/ponto/adaptador_motor.py:74` · `app/ponto/adaptador_motor.py:133` · `app/ponto/motor_calculo_v2.py:2694` · `x5_contrato_v5_1.md:31`

| Arquivo | Métodos |
|---|---|
| `app/ponto/tests/test_feriado_um_juiz_porta.py:1105` | `test_partido_publica_as_pontas_e_o_vao_curto_sem_gozo` |
| `app/ponto/tests/test_par_pelo_turno_he_c10.py:24` | `test_releitura_do_partido_tira_so_o_vao_ainda_fora_da_pausa_carimbada` |
| `app/ponto/tests/test_par_pelo_turno_p1.py:164` | `test_c9_do_juiz_prevalece_sobre_a_divisao_do_partido`, `test_c9_partido_exclui_da_ponta_o_vao_que_nao_foi_gozo` |
| `app/ponto/tests/test_par_pelo_turno_p25.py:61` | `test_partido_preserva_vao_sem_gozo_no_par_unico_do_c9` |
| `app/ponto/tests/test_par_pelo_turno_p3.py:53` | `test_partido_com_pausa_curta_conserva_o_trabalho_com_e_sem_c9` |
| `app/ponto/tests/test_par_pelo_turno_p36.py:109` | `test_pausa_batida_de_45_min_publica_15_suprimidos_nos_pares_com_apuracao_legada` |
| `app/ponto/tests/test_par_pelo_turno_p6.py:123` | `test_vao_marcado_sem_gozo_tem_geometria_propria_no_partido` |
| `app/ponto/tests/test_par_pelo_turno_he_c27.py:114` | `test_D6_envelope_julgado_vence_fragmento_da_segunda_receita`. A fixture injeta o fragmento 08–10 com IDs próprios na mesma lista do juiz. O filtro deixa 480+120. A prova precisa declarar de qual resposta veio a proposta vencida. `app/ponto/motor_calculo_v2.py:2696` |
| `app/ponto/tests/test_par_pelo_turno_he_c28.py:38` | `test_E2_envelope_C9_repetido_com_bloco_uma_vez`. Envelope repetido, bloco com a mesma entrada e uma batida concorrente às 09h deixam `[120, 480]`; o esperado é `[480]`. `app/ponto/adaptador_motor.py:141` · `app/ponto/motor_calculo_v2.py:2700` |

### Os outros 38

| Classe e causa na origem | Métodos |
|---|---|
| **(c), dublê do espelho sem `dias`.** A fixture só entrega `resultado`. A medição de 11 indexa `esp['dias']` para obter feriados. A leitura nova inexiste naquele trecho da main. O diagnóstico legado pode ser testado com sua entrada completa. Para o caso sem chave, o controle de 11 deve cobrar `NÃO MEDIDO`, conforme D2. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:31` · `app/folha/porta_export.py:644` · `07659dc8a:app/folha/porta_export.py:577` | `test_export_usa_o_dia_da_jornada_na_borda`, `test_periodo_sem_chave_e_medido_no_dia_civil`, `test_resultado_composto_vazio` |
| **(c), escritor removido.** O dublê ainda chama `MotorBase._escrever_base_da_he`. A main tinha o método. A prova da testemunha deve receber a base publicada, mantendo o confronto de 80 min de HE com teto zero. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:52` · `07659dc8a:app/ponto/motor_calculo_v2.py:1976` · `app/ponto/motor_calculo_v2.py:2106` | `test_he_da_cauda_entra_na_lista_e_nas_falhas_da_porta` |
| **(c), assinatura inventada no teste.** A chamada ganhou `dia=`; `_celulas_da_ata(ata, n_ok)` tem a mesma assinatura nas duas árvores. `app/ponto/tests/test_contagem_unica.py:98` · `app/escala/services/leitor_celula.py:170` · `07659dc8a:app/ponto/tests/test_contagem_unica.py:97` | `test_leitor_expoe_n_ok_e_n_casadas_da_ata` |
| **(c), dublês de grade.** Os lambdas novos exigem `celulas` como argumento nomeado. A chamada real pode omiti-lo. `app/escala/tests/test_dia_batida_c1.py:195` · `app/escala/utils.py:1543` | `test_grade_completa_reserva_turno_fixo_anterior_a_vespera_da_janela`, `test_reserva_fixa_nao_esconde_a_ancora_do_intermitente` |
| **(c), escalares na alimentação da sombra.** O dublê de 09–17 tem 480 min sem partição. `segmentos_do_motor` o descarta e a rubrica do dia some. O controle é atraso de 60, antecipada zero, iguais isolado e em lote. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:98` · `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:135` · `app/ponto/calculador/alimentacao.py:41` · `07659dc8a:app/ponto/calculador/alimentacao.py:91` | `test_MORDE_a_pontualidade_do_dia_sobrevive_ao_lote_da_frota` |
| **(c), escalares na releitura.** Os períodos dos três dublês chegam sem partição. `reler` pula a entrada e entrega trabalhado zero ao cálculo seguinte. Preservar os controles de T780/B720, T800/B720 e da passagem do parcial ao juiz da pontualidade. `app/ponto/tests/test_ramo2b_c2h_saida.py:216` · `app/ponto/tests/test_ramo2b_c2h_saida.py:233` · `app/ponto/tests/test_ramo2b_c2h_saida.py:307` · `app/ponto/calculador/periodo.py:579` · `app/ponto/calculador/periodo.py:631` | `test_decl_60_pausa_na_cauda`, `test_excesso_le_a_base_gravada_pelo_motor`, `test_parcial_chega_ao_juiz_de_pontualidade` |
| **(c), foto de HE.** O teste semeia o memo antigo antes do mensal. A nova foto limpa o memo e retorna sem CID. A autorização precisa vir da fonte da foto. `app/ponto/tests/test_par_pelo_turno_he_c10.py:207` · `app/ponto/motor_calculo_v2.py:1617` · `app/ponto/motor_calculo_v2.py:2615` | `test_releitura_do_c9_autorizado_conserva_desconto_e_he_do_motor` |
| **(c), fixture G06.** O helper recebe o `lote` com `VereditoAusente` e nunca o usa. Apura as batidas da fixture, 08–12 em D e 08:10–12:30 com recorte às 12 em D+1. A lavra normal chega a 240/230 e cai na comparação com a semente 480/480, antes da chamada de backfill. A cura é fazer a ausência de veredito chegar à entrada real e manter a asserção de zero escritas. `app/ponto/tests/test_par_pelo_turno_he_c29.py:110` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:80` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:227` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:354` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:365` | `test_g06_backfill_retido_devolve_foto_sem_escrita` |
| **(c), selo preso à forma antiga.** A exceção financeira restrita às recusas automáticas mudou de função e de alias. A consulta atual ainda compõe a exceção com `vigentes()`. O selo precisa reconhecer esse sítio e continuar acusando uma leitura crua nova. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:516` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549` · `app/ponto/motor_calculo_v2.py:1632` · `07659dc8a:app/ponto/motor_calculo_v2.py:1585` | `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` |
| **(d), formato da sombra.** O AST exige um `for` sobre variável local de nome `periodos_por_dia`. A cópia agrupa em `out['periodos_por_dia']`; a main passa pela forma legada. `app/ponto/tests/test_s5b_porta_unica.py:204` · `app/ponto/calculador/alimentacao.py:32` · `app/ponto/calculador/alimentacao.py:408` · `07659dc8a:app/ponto/tests/test_s5b_porta_unica.py:182` | `test_MORDE_do_dia_recebe_os_nomes_POR_DIA` |
| **(d), envelope da sombra.** `segmentos_do_motor` emite trechos onde o teste espera um envelope. No split, a asserção financeira de 300 min noturnos de relógio vem depois. No C9 04–13, as asserções do motor já cobram HE240 e noturno de relógio 60; a falha vem na projeção 04–08/08–13. O teste também pede que a sombra copie o adicional novo. A prova da lavra fica, e a prova da emissão segue para a fatia 2. `app/ponto/calculador/alimentacao.py:41` · `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:139` · `app/ponto/tests/test_feriado_um_juiz_porta.py:973` · `app/ponto/tests/test_feriado_um_juiz_porta.py:977` | `test_par_inteiro_com_pausa_noturnas_descontam_a_pausa_uma_vez`, `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` |
| **(d), efeitos da releitura.** P4b injeta uma cópia após o motor e `reler` a conta sem zerar os 720 min. P4c adultera os efetivos de um par com partição e a releitura só acusa inversão na forma sem partição. A main zera a cópia e confere os efetivos. As provas do núcleo são crédito único na entrada e C22 `T0/R60/G60`. `app/ponto/tests/test_o280_bateria_da_lei.py:4817` · `app/ponto/tests/test_o280_bateria_da_lei.py:5104` · `app/ponto/calculador/periodo.py:579` · `app/ponto/calculador/periodo.py:588` · `07659dc8a:app/ponto/calculador/periodo.py:702` · `07659dc8a:app/ponto/calculador/periodo.py:738` | `test_v3_B_P4b_o_par_REPETIDO_paga_UM_turno_UMA_vez`, `test_v3_B_P4c_par_INTEIRO_antes_do_marco_ainda_inverte_e_o_portao_conta` |
| **(d), retrato.** OS6 fornece um módulo falso de `folha.export` sem os auxiliares novos importados pelo retrato. D12 fornece `motivos_espelho`; o retrato publica `avisos_apuracao`, mas `motivos_diarios` só lê `motivos_por_dia`. Ambos são da apresentação adiada. `app/folha/tests/test_os6_botao_do_dia_c6.py:48` · `app/folha/retrato_folha.py:1229` · `07659dc8a:app/folha/retrato_folha.py:1217` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:181` · `app/folha/retrato_folha.py:102` · `app/folha/retrato_folha.py:1253` | `test_RED_lavra_furo_com_turno_grava_a_decisao_e_retencao_le_o_painel`, `test_D12_mesmo_dia_duas_causas_e_aviso_sem_dia_na_foto` |
| **(d), texto de Cadastro x Realidade.** Os três testes passaram pelas checagens de dono e ação e pararam no rótulo novo. O formatador continua emitindo `par separado, nao fechado por codigo`, como na main. `app/ponto/tests/test_col129_teto_vira_lista.py:215` · `app/ponto/tests/test_col129_teto_vira_lista.py:224` · `app/ponto/tests/test_col129_teto_vira_lista.py:253` · `app/escala/services/cadastro_realidade.py:438` | `test_MORDE_dono_ESTRUTURA_sem_porta_de_regularizacao`, `test_MORDE_vinculo_que_cobre_o_dia_e_par_fechado_dono_ESTRUTURA`, `test_RED_dono_BATIDA_com_entradas_reais_sem_saida_abre_regularizacao` |
| **(d), projeção visual.** Dois testes pedem `c.pontas_recortadas` e `p.sentido` no template legado. O terceiro injeta recortes com uma chave nova enquanto o consumidor ainda usa a chave por hora/sentido; o dublê também omite a flag de saída. P18 pede o estado no resumo, mas o fluxo o preenche em `montar_dias`. Os casos de riscado e de distinção visual 60/245 estão adiados. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:82` · `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:139` · `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:151` · `app/ponto/tests/test_feriado_l097_c11.py:239` · `app/templates/ponto/espelho.html:250` · `app/ponto/services/espelho.py:454` · `app/ponto/tests/test_par_pelo_turno_p18.py:150` · `app/ponto/services/espelho.py:962` | `test_MORDE_a_palavra_da_PONTA_vem_do_dado_e_nao_do_markup`, `test_MORDE_o_espelho_le_as_duas_pontas_publicadas`, `test_a_tela_risca_o_relogio_e_diz_o_artigo`, `test_resumo_publica_o_estado_e_o_rotulo_apenas_para_a_ponta` |
| **(d), mensagem de outro ramo.** O teste passou pela asserção de `nao_sei`. A exceção chega ao `warning` de dia em aberto, igual à main. A expectativa mudou para o ramo da oferta de Resolver dia. `app/chamados/tests/e3_lu3_apoio.py:85` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:830` · `app/colaboradores/services/calendario.py:711` · `07659dc8a:app/chamados/tests/test_e3_degrau_dono_e_porta.py:828` | `test_falha_capturada_da_folha_nao_vira_negativa_certa` |
| **(b), dia da pergunta no B22.** A última E às 07:05 cai em D+1; a janela da fixture termina em D. L-088, L-115 e D2 preservam T720/I60 em D e a pergunta da marca sem fecho. O teste deve abrir D+1 e conferir o ID e zero crédito. Esse resultado ampliado está [nao verificado]. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:213` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:234` · `app/ponto/turnos.py:295` · `app/ponto/motor_calculo_v2.py:2838` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:158` | `test_l2_a_resposta_da_lei_caso_a_caso` |
| **(b), ordem B27.** O primeiro fixa a distribuição histórica 14×540, 4×600, 6×300; x2 mostra 24×540. O segundo tem sucesso inesperado sob `expectedFailure`. P10 exige invariância e os testes devem continuar cobrando o dinheiro e as perguntas pelos IDs. A main podia descontar duplicatas com gap negativo. `app/ponto/tests/test_o280_bateria_da_lei.py:5002` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:423` · `07659dc8a:app/ponto/motor_calculo_v2.py:1007` · `app/ponto/motor_calculo_v2.py:1066` · `x5_contrato_v5_1.md:83` | `test_v3_B_B27_a_ORDEM_da_lista_de_batidas_MOVE_o_dinheiro_do_dia`, `test_l2_B27b_PINADO_o_dia_EM_ABERTO_depende_da_ordem_de_entrada` |
| **(b) candidata, resultado [nao verificado].** São os dois pinos B27 que só aparecem em x1. O código prova o marcador e a propriedade cobrada. x2 não permite atribuir a nenhum dos dois o sucesso inesperado do B27b. `app/ponto/tests/test_o280_bateria_da_lei.py:5019` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:371` | `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia`, `test_l2_B27c_PINADO_a_ordem_de_entrada_MOVE_DINHEIRO` |
| **(a), desempate chega ao juiz.** O motor usa `tipo == 'E'` na nova chave de ordenação. O juiz reordena só por timestamp com ordenação estável, então o desempate do motor sobrevive quando E/S coincidem. P10 exige estabilidade e a L-087 reserva o papel à autoridade. O efeito financeiro desse empate na frota está [nao verificado]. `app/ponto/tests/test_bug100_intra_da_autoridade.py:180` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/turnos.py:1222` · `app/docs/LEIS.md:121` | `test_MORDE_o_motor_nao_pareia_batida_por_tipo` |
| **(d), código morto da sombra.** `batidas_locais` ficou sem uso na assinatura nova. A versão legada o consome. `app/core/tests/test_contract_esmeril.py:26` · `app/ponto/calculador/alimentacao.py:306` · `07659dc8a:app/ponto/calculador/alimentacao.py:518` | `test_vulture_zero` |
| **Múltiplas origens.** (a) B023 nos lambdas da medição que capturam `c` e `celulas`; (d) F601 por `autoridade` repetida no espelho; (c) B023 na fixture que captura `motor`, mais import ocioso no teste. O log do selo é truncado, então os demais diagnósticos ficam [nao verificado]. `app/folha/porta_export.py:654` · `app/ponto/services/espelho.py:1398` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:94` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:129` · `app/core/tests/test_contract_esmeril.py:24` | `test_ruff_zero` |
| **Classe e SQL exatos [nao verificado].** O selo mediu 57 queries para teto 55. A foto de HE ganhou `atomic` aninhado no caminho do calendário, compatível com dois comandos de savepoint. A leitura de previsto também ganhou savepoint. O dado traz só o total. Voltar a projeção à main e medir o caminho do núcleo permite distinguir (a) de (d). `app/core/tests/test_selo_performance.py:282` · `app/core/tests/test_selo_performance.py:351` · `app/colaboradores/services/calendario.py:697` · `app/ponto/motor_calculo_v2.py:174` · `app/ponto/motor_calculo_v2.py:1481` · `app/ponto/motor_calculo_v2.py:1625` | `test_calendario` |

**Classe (e).** Nenhum dos 71 ficou comprovado como vermelho da íntegra de `07659dc8a`. O nome `RedHerdadoDoMainTest` identifica a origem do caso, enquanto o `KeyError` de x2 vem da leitura nova. O gap negativo de B27 é um defeito histórico demonstrável no código, mas os vermelhos observados nessa família são de caracterização ou pino. `app/ponto/tests/test_ramo2b_c2l_red_motor.py:147` · `app/folha/porta_export.py:644` · `07659dc8a:app/ponto/motor_calculo_v2.py:1007`

## 2. Decisão pela lei viva

**DECIDIDO PELA LEI — reduzir ao v5.1, contestável.** Os 11 recorrentes disparam o LACO-SUITE. Dez passam por sombra ou por provas da sombra, e o B22 restante cobra o dia antigo da pergunta. Dos 60 novos, 23 são positivos com carimbo legado. Ao mesmo tempo, os dez REDs de seleção alcançam o crédito canônico nas fixtures, e o registro direto e o regerador ainda escapam do portão. Isso exige cortar os trabalhos adjacentes e corrigir as origens que ficam. O LACO manda o Code conferir, aplicar e registrar a decisão antes de abrir outro construtor. `CLAUDE.md:205` · `app/docs/PROMPTS.md:3733` · `app/ponto/calculador/periodo.py:579` · `app/folha/porta_export.py:1471` · `app/ponto/motor_calculo_v2.py:2694` · `app/folha/models.py:174` · `app/folha/management/commands/regerar_txt_dominio.py:90`

O desenho escrito já dá uma resposta verificável: uma partição por par, dia e pausa vindos dos donos existentes, um crédito e uma lavra. A L-095 dá a lavra pagadora ao motor v2. A L-114 e APOSENTA reservam à sombra o papel de termômetro até o pouso próprio. MENOS-E-MAIS favorece resolver o crédito na seleção e a emissão no portão que já existe. A exceção de escopo é o veto mínimo de pouso

[truncado em 20000 de 41908 caracteres]

## 13/12 14:17 · sessao 1ea296f2d8c7 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: achado | proximo: retirar a dispensa órfã do selo e conferir o Vigia com âncora nova | onde: app/chamados/tests/test_contract_leitores_vitalidade.py:115

**BLOQUEIO**

Nenhum demonstrado. A âncora volta a receber carimbo na colisão, sai da fila do lote e libera nova confirmação. O seletor voltou à forma da main e o terminal legado validado segue fora das duas reaberturas. Alteração de batida, TXT ou dinheiro em produção [nao verificado]. `app/chamados/models.py:3709` · `app/chamados/services/materializacao.py:2391` · `app/chamados/services/disputa_emissao.py:1368` · `app/chamados/juizes.py:1997` · `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:385`

**5. Concorrência.** A ordem segue Colaborador → Disputa → Chamado → Pergunta. A emissão datada resolve dia, célula e identidade sob Colaborador. **Corrigir** relê cartão, validação, fechamento, tipo e declaração sob C→D→Ch. Validação, lote e passivo tomam as quatro travas, reconferem principal e irmãs e usam a linha relida. A colisão relê também o vínculo da célula. Tela e Vigia leem sem trava de escrita. Supervisão reelege disputa e quantidade sob C→D→Ch. Colaborador relê cartão, teto e fechamento e intersecta os conjuntos. O `UPDATE` trava P nas duas portas. O TXT usa Empresa. Corrida entre conexões [nao verificado]. `app/chamados/models.py:3150` · `app/chamados/models.py:3387` · `app/chamados/services/acoes_disputa.py:394` · `app/chamados/services/validacao.py:765` · `app/chamados/services/materializacao.py:1938` · `app/chamados/services/materializacao.py:2365` · `app/chamados/services/passivo_validado.py:432` · `app/chamados/views.py:1429` · `app/chamados/models.py:2702` · `app/chamados/services/disputa_emissao.py:1748` · `app/folha/export.py:599`

**6. Campos.** Emissão e costura escrevem dia e vínculos. D1 grava a data civil prevista no texto. A API também envia `data_evento`, que é dia do turno na datada e dia do pedido na conversa. O plantio da âncora lê o instante declarado. Geração e Cartório escrevem DNA e ata. D1 lê a geometria e D2/Vigia leem a luz. Resposta e validação alimentam a composta. O carimbo e a lavra escrevem via, autor, instante e vigência, lidos por C6, lote e relavra. Materializador, resposta de escape, recusa humana e porta de identidade escrevem o motivo mostrado no modal. `app/chamados/models.py:3331` · `app/chamados/models.py:3557` · `app/chamados/services/fio.py:1067` · `app/api/views.py:1136` · `app/chamados/services/materializacao.py:1795` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/services/cartorio.py:2183` · `app/chamados/models.py:5003` · `app/chamados/models.py:3667` · `app/chamados/veredito_lavrado.py:213` · `app/chamados/services/materializacao.py:1944` · `app/chamados/services/disputa_emissao.py:1592` · `app/chamados/services/validacao.py:1030` · `app/chamados/models.py:3840` · `app/templates/chamados/partials/modal_fio.html:234`

**7–8. Main, escopo e testes.** Os nove blobs de produção batem com o diff. Permanecem K6 do Resolver, K6 das metades antes e depois do ato, F6 e a guarda de slot da âncora. Ancestralidade e perdas fora do diff [nao verificado]. D1 reutiliza a geometria e conserva o texto quando a data é indeterminada. D2 reutiliza luz, C6 e lavra. A prova positiva sem banco também fixa uma chamada interna, e o teste do par injeta luz `True`. `x_diff_producao.patch:1` · `app/ponto/services/veredito_celula.py:266` · `app/chamados/services/validacao.py:805` · `app/chamados/services/validacao.py:845` · `app/ponto/registro_batida.py:205` · `app/chamados/services/materializacao.py:1821` · `app/chamados/juizes.py:1110` · `app/chamados/models.py:3764` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116` · `app/chamados/tests/test_bug_par_projetado.py:961`

Os mutantes atingem as regras anunciadas pelo código. **01** tira o carimbo e impede nova confirmação (A1/A3). **02** e **03** carimbam com luz `None` e `False` (A5). **04** carimba a recusa de competência (A4). **05** remove os dois filtros e reprocessa a âncora (A2). O recorte registra 926 testes verdes e falhas nos cinco mutantes. A asserção efetivamente atingida em cada execução fica [nao verificado]. `app/chamados/tests/test_saida_noturna_c56_ancora.py:134` · `app/chamados/tests/test_saida_noturna_c56_ancora.py:203` · `app/chamados/tests/test_saida_noturna_c56_ancora.py:257` · `app/chamados/tests/test_saida_noturna_c56_ancora.py:217` · `app/chamados/tests/test_saida_noturna_c56_ancora.py:162` · `x_red_c56.txt:2`

**FILA**

- **Dispensa órfã criada pela obra.** O selo libera `_fechar_disputa_se_quitada`, que já consulta o juiz e não lê carimbo cru. A dispensa mascara uma futura leitura crua nesse sítio. A entrada do selo não tem produtor de dados de produção. `app/chamados/tests/test_contract_leitores_vitalidade.py:115` · `app/chamados/tests/test_contract_leitores_vitalidade.py:362` · `app/chamados/services/materializacao.py:2304`
- **Vigia mistura âncora nova com estoque antigo.** A emissão e a colisão produzem uma âncora legítima com luz `None`. O contador novo a inclui sob o rótulo “estoque antigo”. O efeito demonstrável é no relatório informativo, fora do alarme. `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/models.py:3709` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/management/commands/vigiar_fio_morto.py:217` · `app/chamados/management/commands/vigiar_fio_morto.py:236`
- **Duas lacunas herdadas.** A emissão da âncora checa chamado e duplicata antes de C, sem repetir essas guardas. A validação também agenda recálculo pelo `data_evento` da âncora, que é o dia do pedido, embora o plantio use o instante declarado. Duplicação efetiva ou impacto em exportada e dinheiro [nao verificado]. `app/chamados/services/disputa_emissao.py:1362` · `app/chamados/services/disputa_emissao.py:1376` · `app/chamados/services/validacao.py:821` · `app/chamados/models.py:3331` · `app/chamados/services/materializacao.py:1819`

## 13/12 14:16 · sessao 4a431db9dc6b · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o smoke e os mutantes nas duas cascas | onde: app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:115

- **D1.** Em `ok`, `d.tipo` define o visual e `d.mensagem` fornece o texto inteiro. Na base, a sonda mostrou o visual verde do toque `E` e omitiu a hora. Com a correção, mostrou o visual de saída e `Saída registrada às 08:03`. O mutante do relógio troca `08:03` por `08:00`. [Template:162](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:162) · [Smoke:132](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:132) [nao verificado]
- **D2.** `ja_registrada` e `ignorada_intervalo` exibem `d.mensagem` via `textContent`. A base mostrou frases fixas. Os mutantes devolveram as frases fixas ou renderizaram as tags inertes `<b>` e `<em>` das amostras. [Template:157](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:157) · [Template:174](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:174) · [Smoke:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:143)
- **D3.** `status` escolhe o visual. JSON ilegível, status desconhecido ou resposta sem mensagem textual caem na confirmação indeterminada. Erro HTTP segue pelo toast e offline pelo registro local. Na sonda, trocar `status` por `sucesso` deu visual de sucesso aos avisos. O mutante da confirmação falhou nos casos de status desconhecido, ausente e JSON ilegível. [Template:169](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:169) · [Template:370](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:370) · [Smoke:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:143)
- **D4.** Nos seis casos 2xx simulados, houve um POST com o tipo do toque, uma volta agendada em 3.000 ms e zero chamadas à fila offline. Duplicar o POST, mudar a volta para 4.000 ms ou enfileirar a batida fez a sonda falhar nos seis casos. [Template:160](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:160) · [Template:365](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:365) · [Smoke:128](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:128)
- **D5.** O diff ficou restrito ao template e ao smoke. Conferi o escopo com `git diff --exit-code` para as APIs, os serviços e a fila PWA. [API core:798](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views_core.py:798) · [API:809](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views.py:809) · [Serviço:27](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/services/resposta_batida.py:27) · [PWA:153](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/static/pwa.js:153)

**Verificação e dúvidas.** `git diff --check` e `git apply --check` passaram para os patches abaixo, conferidos um por vez a partir da raiz da cópia. Os resultados de RED acima vieram de uma sonda síncrona em memória com DOM e rede simulados. O smoke real nas duas cascas ficou [nao verificado]: `django.test` não está disponível no Python local e o Chromium não foi encontrado no PATH. A incidência em produção segue [nao verificado]. [Smoke:115](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:115) · [Executor Chromium:76](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/core/tests/test_smoke_chromium.py:76)

### Mutantes independentes para `git apply`

**D1 — usar o tipo do toque**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -172,3 +172,3 @@
     if(d && typeof d.mensagem==='string'){
-      if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
+      if(d.status==='ok'){ v2Sucesso($('v2-tipo').value, d.mensagem); return; }
       if(d.status==='ja_registrada' || d.status==='ignorada_intervalo'){
```

**D1 — usar a hora do navegador**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -172,3 +172,4 @@
     if(d && typeof d.mensagem==='string'){
-      if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
+      if(d.status==='ok'){ var agora=new Date();
+      v2Sucesso(d.tipo, d.mensagem.replace(/\d{2}:\d{2}$/, String(agora.getHours()).padStart(2,'0')+':'+String(agora.getMinutes()).padStart(2,'0'))); return; }
       if(d.status==='ja_registrada' || d.status==='ignorada_intervalo'){
```

**D2 — restaurar os avisos fixos**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -174,3 +174,3 @@
       if(d.status==='ja_registrada' || d.status==='ignorada_intervalo'){
-        v2Aviso(d.mensagem);
+        v2Aviso(d.status==='ja_registrada' ? 'Essa batida já estava registrada' : 'Não registramos esta batida. Você bateu há pouco.');
         return;
```

**D2 — renderizar as tags inertes usadas pela sonda**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -156,3 +156,3 @@
     rotulo.style.cssText='font-size:19px;font-weight:700;color:#0f172a;';
-    rotulo.textContent=texto;
+    rotulo.innerHTML=texto.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/&lt;(\/?(?:b|em))>/g,'<$1>');
     ov.appendChild(rotulo);
```

**D3 — escolher o sucesso por `sucesso`**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -172,3 +172,3 @@
     if(d && typeof d.mensagem==='string'){
-      if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
+      if(d.sucesso){ v2Sucesso(d.tipo, d.mensagem); return; }
       if(d.status==='ja_registrada' || d.status==='ignorada_intervalo'){
```

**D3 — retirar a frase de confirmação indeterminada**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -178,3 +178,3 @@
     }
-    v2Aviso('Não foi possível confirmar. Confira no seu espelho.');
+    v2Aviso(d && d.mensagem);
   }
```

**D4 — duplicar o POST**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -369,3 +369,3 @@
         if(r.redirected){location.href=r.url; return;}
-        if(r.ok){ await v2RespostaDoServidor(r); return; }
+        if(r.ok){ await fetch('/api/ponto/bater/', {method:'POST', body:fd}); await v2RespostaDoServidor(r); return; }
         var _err=null; try{_err=await r.json();}catch(_){}
```

**D4 — adiar a volta para quatro segundos**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -159,3 +159,3 @@
     document.body.appendChild(ov);
-    setTimeout(function(){ location.href="{% url 'core:dashboard' %}"; }, 3000);
+    setTimeout(function(){ location.href="{% url 'core:dashboard' %}"; }, 4000);
   }
```

**D4 — enfileirar uma batida após 2xx**

```diff
--- a/app/templates/ponto/bater_ponto_v2.html
+++ b/app/templates/ponto/bater_ponto_v2.html
@@ -369,3 +369,3 @@
         if(r.redirected){location.href=r.url; return;}
-        if(r.ok){ await v2RespostaDoServidor(r); return; }
+        if(r.ok){ await window.JulianiPWA.registrarBatidaOffline(tipo, lat, lng, window._gpsAccuracy, window._gpsCapturedAt, _fotoBlob); await v2RespostaDoServidor(r); return; }
         var _err=null; try{_err=await r.json();}catch(_){}
```

## 13/12 14:16 · sessao 226ad31f5f93 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: verde | proximo: cruzar com a metade b | onde: app/chamados/models.py:3709

**BLOQUEIO — 0 nesta metade.** A sequência da c55 perdeu o caminho para novas colisões da âncora. O primeiro S148 pode gravar `fato_ocupado`, autor, instante e motivo. O lote seguinte exclui a linha na seleção e pula se encontrar carimbo na releitura. Assim, uma competência fechada depois da colisão já não troca o motivo nem devolve a âncora validada à correção. `app/chamados/services/materializacao.py:1940` · `app/chamados/services/materializacao.py:2394` · `app/chamados/services/materializacao.py:2502` · `app/chamados/juizes.py:1997`

**1. Quem carimba sem lâmpada.** A exceção é por tipo `data_hora`. O produtor identificado é a supervisão pedindo confirmação de `ancora_ausente`. Depois da resposta e da validação, o lote tenta a primeira entrada e encaminha o S148 ao escritor. A unidade também é usada na validação direta de `hora` e no reparo do passivo. Para `hora`, `False` e `None` deixam motivo e eventual ocorrência, sem carimbo. `True` ainda passa pelas demais guardas. `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/services/materializacao.py:1812` · `app/chamados/services/materializacao.py:1940` · `app/chamados/services/validacao.py:838` · `app/chamados/services/passivo_validado.py:617` · `app/chamados/models.py:3703`

**1b. Depois do carimbo.**

| Porta | Efeito sobre a pergunta |
|---|---|
| Lote e passivo | O lote pula a carimbada. O passivo a classifica como `com_registro` pela via de identidade. Resposta, validação, motivo e batidas ficam intactos. `app/chamados/services/materializacao.py:2394` · `app/chamados/services/vigia_carimbo.py:65` · `app/chamados/juizes.py:774` |
| Devolução e relavra | A devolução pula a carimbada e só atua em `hora`. A relavra de via trabalha com `declaracao` e `completude_turno`. A porta de desfazer por falta de lastro exclui vias de identidade. Nenhuma dessas portas limpa os quatro campos ou toca a batida. `app/chamados/services/validacao.py:294` · `app/chamados/services/relavra_via.py:77` · `app/chamados/services/relavra_via.py:181` |
| Nova emissão | Chamado de âncora ainda vivo e sem confirmação pendente admite outra `data_hora`, vazia. A antiga fica intacta. A emissão datada pode reutilizar a identidade e atualizar vínculos. `app/chamados/services/disputa_emissao.py:1362` · `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/models.py:3549` |
| Colaborador e supervisão | As duas reaberturas excluem o terminal validado. Para uma irmã elegível, fotografam e limpam resposta, validação e carimbo, preservando motivo e batida. `Corrigir` e `Rejeitar` avulsos barram a validação vigente. `app/chamados/models.py:2726` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1696` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/acoes_disputa.py:317` · `app/chamados/services/validacao.py:983` |

**1c. Retratação.** Salvar a retratação rejulga os dias. Se houver furo, o cartório pode emitir ou atualizar a cobrança do dia. A fábrica deduplica pela identidade, então o mesmo marco carimbado pode continuar sem nova pergunta. Para a âncora, o limbo permite novo pedido pela porta acima ou declaração da fase pelo RH. O botão do modal exige status `aberto`, e a primeira emissão chama `analisar`. Essa limitação de tela já vinha da main. `app/ponto/registro_batida.py:377` · `app/ponto/signals.py:159` · `app/ponto/services/cartorio.py:2154` · `app/chamados/services/fabrica_da_celula.py:147` · `app/chamados/services/disputa_emissao.py:1424` · `app/chamados/models.py:867` · `app/templates/chamados/partials/modal_fio.html:678`

**2. Diferenças frente à main.**

- **D1.** No nascimento de `hora` datada com célula, troca a primeira data do texto se a ponta indicar uma única data civil. Reuso, conversa e leitura sem data única preservam o texto. A identidade conserva o dia do turno. `app/docs/PROMPTS.md:2161` · `app/chamados/models.py:3555` · `app/chamados/juizes.py:1110`
- **D2.** Dedup do mesmo tipo → chave exata → F6 → S148 conservam a ordem. A colisão avulsa de `hora` ganha `vs batida #…` no erro bruto. O par mantém a frase própria e o rollback. A colisão passa da porta de identidade para a porta de fato, na ordem fora do fato → modo de resposta → luz, salvo `data_hora` → C6 → par ato/coluna → retenção → lavra estrita. Motivo e ocorrência ficam no mesmo atomic da colisão. Se a validação de `hora` for devolvida, o aviso informa que ela caiu. `app/ponto/registro_batida.py:192` · `app/chamados/services/materializacao.py:1727` · `app/chamados/services/materializacao.py:1747` · `app/chamados/models.py:3700` · `app/chamados/models.py:3764` · `app/chamados/services/materializacao.py:1916` · `app/chamados/services/acoes_disputa.py:44`
- **Data e correção.** Invalidar o memo após releitura sob trava faz valer a recusa de data que já existia, conforme o controle preservado na decisão c52. Formato → motivo → PK → cartão → validação → disputa fechada → tipo → declaração quando há PK explícito mantêm frase, tipo e ordem. O seletor volta ao da main. D3 segue adiada. `app/chamados/services/validacao.py:767` · `app/chamados/services/materializacao.py:2140` · `app/chamados/services/acoes_disputa.py:311` · `app/chamados/services/acoes_disputa.py:367` · `app/chamados/juizes.py:1997` · `app/docs/BACKLOG.md:2596`

**3. Data em disputa.** O juiz do par veta a metade divergente. A unidade recusa antes do plantio e `_carimbar_recusa` grava o motivo e a ocorrência quando há destino. Na nova validação de `hora`, ficam os atos `VALIDACAO` e `DEVOLUCAO`, com validação vigente zerada. Plausibilidade e K6 podem recusar antes. A conferência humana libera o dia da pergunta e registra ambos os dias. `app/chamados/services/materializacao.py:224` · `app/chamados/services/materializacao.py:2164` · `app/chamados/services/validacao.py:315` · `app/chamados/services/validacao.py:797` · `app/chamados/services/validacao.py:850` · `app/chamados/services/validacao.py:1099`

**4. Retornos.** Só `acao_corrigir_resposta` chama `_recusa`, antes e sob a trava, e repassa `tipo, msg`. Detalhe e fio/modal exibem esse retorno e conservam a correção quando a validação posterior recusa. O Resolver converte qualquer tipo diferente de `sucesso` em falha e desfaz as escritas da tentativa, inclusive resposta e trilhas internas. A casca registra a recusa depois do rollback. Nenhum desses chamadores apresenta a recusa retornada pela ação como sucesso. `app/chamados/services/acoes_disputa.py:381` · `app/chamados/services/acoes_disputa.py:401` · `app/chamados/services/acoes_disputa.py:437` · `app/chamados/views.py:537` · `app/chamados/services/fio.py:910` · `app/ponto/services/veredito_celula.py:305` · `app/ponto/views.py:3614` · `app/core/respostas.py:150`

**FILA**

- **Data, herdada e alcançável.** Validar uma já materializada pode deixar validação vigente e anunciar sucesso. S144 pode carimbar pelo lastro, sem plantar. O lote pode preservar validação anterior. `Regularizar` pode omitir a causa no retorno de vazio ou fecho e mandar push de regularização. Escrita de batida em dia errado, alteração de TXT ou dinheiro nesses caminhos [nao verificado]. `app/chamados/services/validacao.py:812` · `app/chamados/services/validacao.py:838` · `app/chamados/services/validacao.py:915` · `app/chamados/services/materializacao.py:2563` · `app/chamados/services/acoes_disputa.py:153` · `app/chamados/services/acoes_disputa.py:167`
- **Apresentação e Vigia.** A tradução herdada omite o ID novo da oposta no aviso e na ocorrência, embora o fio possa exibir o motivo bruto. O Vigia introduzido pela obra inclui âncoras novas no balde `None` rotulado “estoque antigo”. São efeitos de texto e medição, sem alarme ou escrita em batida ou TXT por essas saídas. `app/chamados/catalogo/recusa.py:85` · `app/templates/chamados/partials/modal_fio.html:234` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/management/commands/vigiar_fio_morto.py:236`

Os nove blobs de produção conferem com o diff fornecido. O recorte anexado registra 926 testes verdes e falha nos cinco mutantes. Identidade Git do commit, execução independente, casos nominais e efeitos em produção [nao verificado]. `x_diff_producao.patch:2` · `x_red_c56.txt:2` · `x_red_c56.txt:4` [nao verificado]

## 13/12 14:15 · sessao aef618d80b04 · O235 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda a suíte e os três mutantes | onde: app/escala/tests/test_o235_ajuda_do_intervalo.py:29

A cura e os testes estão nos três arquivos autorizados. A pendência é a execução integral da suíte com Django, banco de teste e Chromium [nao verificado]. [nao verificado]

| Decisão | Entrega |
|---|---|
| D1 | A ajuda diz que vazio grava 60 min na criação, conserva a duração na edição e que `0` declara zero minutos, sujeito à validação da jornada. `app/templates/escala/wizard_tipo_escala.html:99` |
| D2 | A grade explica que dia próprio sem o par de pausa fica sem horário fixo de pausa e que o modo da escala e o piso da jornada continuam valendo. O smoke marca sábado das 07h às 11h, confere o payload sem o par de pausa e verifica a caixa marcada ao reabrir. `app/templates/escala/wizard_tipo_escala.html:112` · `app/escala/tests/test_smoke_clique_wizard_preview.py:201` |
| D3 | O diff de produção contém as duas ajudas. A comparação com a base confirmou que campos, defaults, JavaScript e serviço ficaram intactos. `app/templates/escala/wizard_tipo_escala.html:99` · `app/templates/escala/wizard_tipo_escala.html:112` |
| D4 | Os testes chamam `salvar_tipo` e conferem o registro após criar com vazio e após editar com vazio um tipo de 90 min. Também conferem zero gravado em 4h e a recusa pelo piso de 60 min em 9h, sem criação do registro. `app/escala/tests/test_o235_ajuda_do_intervalo.py:29` · `app/escala/tests/test_o235_ajuda_do_intervalo.py:45` |

**RED observado.** Executei as três asserções de texto sobre o HTML-fonte. Cada uma falhou pela ausência da frase esperada na base, passou com a cura e voltou a falhar com seu mutante. Em JavaScript isolado, o sábado serializou como `{"5":{"hi":"07:00","hf":"11:00"}}` e a regra de reabertura marcou a caixa. A persistência e o smoke completo em Chromium seguem [nao verificado]. `app/escala/tests/test_o235_ajuda_do_intervalo.py:31` · `app/escala/tests/test_o235_ajuda_do_intervalo.py:46` · `app/escala/tests/test_smoke_clique_wizard_preview.py:206` · `app/templates/escala/wizard_tipo_escala.html:313` · `app/templates/escala/wizard_tipo_escala.html:438`

**Mutantes independentes.** Cada patch passou em `git apply --check` sobre a cura. `app/templates/escala/wizard_tipo_escala.html:99` · `app/templates/escala/wizard_tipo_escala.html:112`

**Vazio.** Faz a edição prometer os mesmos 60 min da criação. A asserção da ajuda deixa de encontrar a cláusula de conservação. `app/escala/tests/test_o235_ajuda_do_intervalo.py:31`

```diff
diff --git a/app/templates/escala/wizard_tipo_escala.html b/app/templates/escala/wizard_tipo_escala.html
--- a/app/templates/escala/wizard_tipo_escala.html
+++ b/app/templates/escala/wizard_tipo_escala.html
@@ -98,3 +98,3 @@
                    style="padding:6px;border:1px solid #cbd5e1;border-radius:6px;width:90px;">
-            <span style="font-size:10px;color:var(--hx-slate-500);margin-left:6px;">Ao criar, vazio grava 60 min. Ao editar, vazio conserva a duração atual. Digitar 0 declara zero minutos, sujeito à validação da jornada.</span>
+            <span style="font-size:10px;color:var(--hx-slate-500);margin-left:6px;">Ao criar, vazio grava 60 min. Ao editar, vazio grava 60 min. Digitar 0 declara zero minutos, sujeito à validação da jornada.</span>
           </div>
```

**Zero.** Troca a condição de validação por uma promessa incondicional de pausa sem desconto. A asserção da ajuda deixa de encontrar a condição. `app/escala/tests/test_o235_ajuda_do_intervalo.py:46`

```diff
diff --git a/app/templates/escala/wizard_tipo_escala.html b/app/templates/escala/wizard_tipo_escala.html
--- a/app/templates/escala/wizard_tipo_escala.html
+++ b/app/templates/escala/wizard_tipo_escala.html
@@ -98,3 +98,3 @@
                    style="padding:6px;border:1px solid #cbd5e1;border-radius:6px;width:90px;">
-            <span style="font-size:10px;color:var(--hx-slate-500);margin-left:6px;">Ao criar, vazio grava 60 min. Ao editar, vazio conserva a duração atual. Digitar 0 declara zero minutos, sujeito à validação da jornada.</span>
+            <span style="font-size:10px;color:var(--hx-slate-500);margin-left:6px;">Ao criar, vazio grava 60 min. Ao editar, vazio conserva a duração atual. Digitar 0 deixa a jornada sem pausa descontada.</span>
           </div>
```

**Dia próprio.** Faz a caixa desmarcada prometer herança da pausa padrão. A asserção da grade deixa de encontrar a ausência de horário fixo. `app/escala/tests/test_smoke_clique_wizard_preview.py:206`

```diff
diff --git a/app/templates/escala/wizard_tipo_escala.html b/app/templates/escala/wizard_tipo_escala.html
--- a/app/templates/escala/wizard_tipo_escala.html
+++ b/app/templates/escala/wizard_tipo_escala.html
@@ -111,3 +111,3 @@
           <div id="hpd-ajuda" style="font-size:10px;color:var(--hx-slate-500);margin-bottom:6px;"></div>
-          <div style="font-size:10px;color:var(--hx-slate-500);margin-bottom:6px;">Dia com horário próprio e sem o par de pausa fica sem horário fixo de pausa. O modo da escala e o piso da jornada continuam valendo.</div>
+          <div style="font-size:10px;color:var(--hx-slate-500);margin-bottom:6px;">Dia com horário próprio e a caixa sem pausa desmarcada herda a pausa padrão. O modo da escala e o piso da jornada continuam valendo.</div>
           <div id="perso-grade"></div>
```

**Dúvida pendente.** Resultado integral da suíte e dos mutantes no ambiente do Code [nao verificado]. [nao verificado]

## 13/12 14:14 · sessao eeb3d21fe169 · - · - · origem=Ronald (tmux)

**Reduzir.** Dez dos onze nomes recorrentes passam pela sombra ou por asserções sobre a sombra. O outro é B22, cujo gabarito precisa acompanhar o dia julgado da marca órfã. O v5.1 preserva a partição pagadora, a lavra e o veto do TXT. A sombra fica como compatibilidade até a retirada própria. Anexos x1, x4, x5 §§0 e 6. `CLAUDE.md:167-171`, `CLAUDE.md:205-214`, `app/docs/PROMPTS.md:3765`.

**Achados que mudam o brief**

- G06 falha antes do backfill. O teste constrói um `VereditoAusente` sintético, mas `verificar_publicacao` nunca consome seu parâmetro `lote`. O fechamento reapura as batidas normais do setup e grava 240/230, quando o teste esperava preservar 480/480. Injete a ausência no caminho realmente chamado e preserve a asserção de zero `get_or_create`, `save` e `bulk_create` na segunda chamada. `app/ponto/tests/test_par_pelo_turno_he_c29.py:110-114`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:80-81`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:227`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:296`, `app/ponto/tests/test_par_pelo_turno_he_c25.py:356-370`, `app/ponto/services/fechamento.py:1197-1206`.
- A restauração de G2 inclui o leitor diagnóstico. `diff_calculador` hoje usa `insumos['periodos_por_dia']`, ausente na alimentação da main, e omite `batidas_locais`. Restaure esse bloco e a chamada de produção. Mova os cálculos legados de leitura da base e soma das pausas para a releitura. Preserve a propagação herdada, `particionar_ft` e o adicional da dobra na lavra. Igualdade da sombra por rubrica [nao verificado]. `app/ponto/management/commands/diff_calculador.py:418-431`, `07659dc8a:app/ponto/management/commands/diff_calculador.py:414-429`, `07659dc8a:app/ponto/calculador/alimentacao.py:55-79`, `app/ponto/services/fechamento.py:1533-1577`, `07659dc8a:app/ponto/calculador/periodo.py:753`, `07659dc8a:app/ponto/calculador/periodo.py:769`, `app/ponto/calculador/regras.py:398-407`.
- C37 depende da fábrica que injeta a versão de HE e do horizonte seletivo no cartório. O teste 240/360 injeta a versão à mão e prova o motor. Falta prova pela fábrica/escritor real. O cache de CCT só tem chamador no espelho e pode sair com esse hunk. `app/core/regua_cct.py:439-451`, `app/ponto/services/cartorio.py:163-165`, `app/ponto/services/cartorio.py:286-307`, `app/ponto/services/fechamento.py:961-968`, `app/ponto/tests/test_par_pelo_turno_he_c23.py:224-236`, `app/ponto/services/espelho.py:1162-1176`.
- A regra de bloqueio escrita às 18:40 foi retirada às 18:51. Vale a emenda das 18:50 e o corte de pouso da PAR às 19:25. `app/docs/PROMPTS.md:3855-3859`.

**Triagem do recorte explorado**

| Testes | Classe e origem | [nao verificado]
|---|---|
| `test_vulture_zero` | (d7). `batidas_locais` deixou de ser consumido pela sombra. A main o consome. `app/ponto/calculador/alimentacao.py:306`, `07659dc8a:app/ponto/calculador/alimentacao.py:518-522`. |
| `test_ruff_zero` | Causas visíveis (a), B023 no portão, (d8), F601 na chave `autoridade` em duplicidade, e (c), fechamento sobre variável do laço e import morto no teste c27. O teste trunca a saída a 3000 caracteres. Restante [nao verificado]. `app/folha/porta_export.py:654-655`, `app/ponto/services/espelho.py:1398`, `app/ponto/tests/test_par_pelo_turno_he_c27.py:94`, `app/ponto/tests/test_par_pelo_turno_he_c27.py:129`, `app/core/tests/test_contract_esmeril.py:24`. |
| `test_calendario` | (d) provisória para a rota externa. O teste e o calendário são idênticos à main, mas o calendário chama a autoridade do espelho, cujo código mudou. Origem das duas consultas e resultado na main [nao verificado]. `app/core/tests/test_selo_performance.py:257`, `app/core/tests/test_selo_performance.py:349`, `app/core/tests/test_selo_performance.py:409`, `app/colaboradores/services/calendario.py:695-704`. |
| `test_grade_completa_reserva_turno_fixo_anterior_a_vespera_da_janela`, `test_reserva_fixa_nao_esconde_a_ancora_do_intermitente` | (c/d8). Os dois dublês novos exigem `celulas`, opcional na função real, e o chamador não passa o argumento. `app/escala/tests/test_dia_batida_c1.py:195-196`, `app/escala/utils.py:28`, `app/escala/utils.py:85`, `app/escala/utils.py:1543-1544`. |
| `test_leitor_expoe_n_ok_e_n_casadas_da_ata` | (c/d8). A asserção da cópia passa `dia=` para função com dois argumentos nas duas árvores. `app/ponto/tests/test_contagem_unica.py:98`, `app/escala/services/leitor_celula.py:170`, `07659dc8a:app/ponto/tests/test_contagem_unica.py:97`. |
| `test_MORDE_a_pontualidade_do_dia_sobrevive_ao_lote_da_frota` | (c/d7). Fixture escalar 09–17 descartada pela sombra sem partição. Preserve 60 min de atraso e 0 antecipada e igualdade de célula isolada/lote. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:95-105`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:135`, `app/ponto/calculador/alimentacao.py:41`. |
| `test_decl_60_pausa_na_cauda`, `test_excesso_le_a_base_gravada_pelo_motor`, `test_parcial_chega_ao_juiz_de_pontualidade` | (c/d7). Períodos escalares descartados sem partição, inclusive no teto de pontualidade. Controles T780/B720/pausa20/I60/HE0; T800/B720/I60/HE50 60; T630/B610/atraso 30 sem parcial e 20 com parcial. `app/ponto/calculador/periodo.py:579-587`, `app/ponto/calculador/periodo.py:631`, `app/ponto/tests/test_ramo2b_c2h_saida.py:216`, `app/ponto/tests/test_ramo2b_c2h_saida.py:233`, `app/ponto/tests/test_ramo2b_c2h_saida.py:307`. |
| `test_MORDE_do_dia_recebe_os_nomes_POR_DIA` | (d7). AST novo espera variável local, produtor escreve `out['periodos_por_dia']`, consumidor lê o mapa. O teste main preserva o controle dos argumentos por dia. `app/ponto/tests/test_s5b_porta_unica.py:204-210`, `app/ponto/calculador/alimentacao.py:32`, `app/ponto/calculador/alimentacao.py:44`, `app/ponto/calculador/alimentacao.py:408`, `07659dc8a:app/ponto/tests/test_s5b_porta_unica.py:182`. |
| `test_par_inteiro_com_pausa_noturnas_descontam_a_pausa_uma_vez` | (d7). A sombra hoje emite trechos, e a asserção pede o envelope no mapa. O teste já provou um período e uma pausa, mas para antes de provar 300 min de relógio e 342,857 legais. `app/ponto/calculador/alimentacao.py:47-51`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:139-145`. |
| `test_he_da_cauda_entra_na_lista_e_nas_falhas_da_porta` | (c/d6). Fixture idêntica à main ainda chama `_escrever_base_da_he`, substituído pelo novo publicador. Se o teste mantiver competência 11, o dublê também precisa declarar o espelho e resultado esperados pela medição. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:31-32`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:50-52`, `07659dc8a:app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:2106`, `app/folha/porta_export.py:382`, `app/folha/porta_export.py:644`. |
| `test_MORDE_a_palavra_da_PONTA_vem_do_dado_e_nao_do_markup`, `test_a_tela_risca_o_relogio_e_diz_o_artigo` | (d8). Asserções novas pedem `p.sentido` e `c.pontas_recortadas`. O template, igual na main, lê `c.sentido_fora` e `c.fora_da_janela`. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:82`, `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:139`, `app/templates/ponto/espelho.html:250`. |
| `test_MORDE_o_espelho_le_as_duas_pontas_publicadas` | (d8/c). Dublê injeta chaves por identidade e instante quando o chamador pede por hora, omite a flag de saída e pede `marco_fora`, campo ausente da célula legada. Projeção do riscado C35 pertence à fatia 3/4. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:151-170`, `app/ponto/tests/test_feriado_l097_c11.py:239`, `app/ponto/tests/test_feriado_l097_c11.py:273-274`, `app/ponto/services/espelho.py:454`, `app/ponto/services/espelho.py:761`, `app/ponto/janela_he.py:231-239`, `app/ponto/janela_he.py:313-319`. |
| `test_MORDE_dono_ESTRUTURA_sem_porta_de_regularizacao`, `test_MORDE_vinculo_que_cobre_o_dia_e_par_fechado_dono_ESTRUTURA`, `test_RED_dono_BATIDA_com_entradas_reais_sem_saida_abre_regularizacao` | (d8). Os donos e links passam antes de parar no texto novo `par fechado`; o formatador, igual à main, diz `par separado, nao fechado por codigo`. `app/ponto/tests/test_col129_teto_vira_lista.py:215`, `app/ponto/tests/test_col129_teto_vira_lista.py:224`, `app/ponto/tests/test_col129_teto_vira_lista.py:253`, `app/escala/services/cadastro_realidade.py:438-440`. |
| `test_resumo_publica_o_estado_e_o_rotulo_apenas_para_a_ponta` | (d8). Teste novo pede chave que `resumo_abertos_do_periodo` jamais trouxe. A decisão segue publicada por dia em `montar_dias`. `app/ponto/tests/test_par_pelo_turno_p18.py:150`, `app/ponto/services/espelho.py:404-408`, `app/ponto/services/espelho.py:962-969`, `07659dc8a:app/ponto/services/espelho.py:389-395`. |

Pergunta necessária de lei para executar v5.1: **nenhuma**. Inverter o veto técnico da sombra seria decisão de outro escopo. L-095 identifica quem paga, L-110/L-114 tratam da prova, APOSENTA dá destino à sombra e BUG-144 separa procedência. Nenhuma decide um novo resultado transacional nesse ato. O comportamento herdado está na main e a compatibilidade resolve a fatia. `app/docs/LEIS.md:115`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/PROMPTS.md:3765`, `app/ponto/services/dia_pago.py:356`, `07659dc8a:app/ponto/services/fechamento.py:1499-1529`.

## 13/12 14:14 · sessao 237c2b7dbaeb · ORIGEM-DISPUTA-S84-RETRO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite Django e opus verificar | onde: app/ponto/tests/test_procedencia_batida.py:41

A correção e os testes estão na cópia. As quatro checagens parciais passaram com a correção, e os cinco mutantes falharam nas checagens correspondentes. Usei inspeção estática para as choices e a migration, e executei as funções reais de procedência e selfie com substitutos em memória para os modelos. O Python disponível não importa `django.test`. A suíte Django, o filtro renderizado no Admin e o SQL efetivo da migration ficam [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:41` · `app/ponto/services/procedencia_batida.py:28` · `app/ponto/registro_batida.py:110`

| Decisão | Entrega e RED |
|---|---|
| **D1** | Declarei `disputa_s84_retro` como **Marcação retroativa de disputa (S84)**. Na base e no mutante, a inspeção de `ORIGEM_CHOICES` falhou pela ausência da chave. O teste Django cobre validação do campo, display e opção do filtro. `app/ponto/models.py:23` · `app/ponto/admin.py:14` · `app/ponto/tests/test_procedencia_batida.py:43` |
| **D2** | Removi `NAO_DECLARADOS`. A frase lê o rótulo do modelo e informa a trilha da validação ou a ausência de pergunta. Na base e no mutante, os dois casos devolveram o rótulo antigo. O teste também verifica que a frase acompanha uma alteração no rótulo do modelo. `app/ponto/services/procedencia_batida.py:28` · `app/ponto/services/procedencia_batida.py:75` · `app/ponto/tests/test_procedencia_batida.py:57` |
| **D3** | A `0079` depende da `0078` e contém um único `AlterField`. Em relação à definição anterior, só as choices mudam. O RED da base foi a ausência da `0079`. O mutante falhou pela dependência incorreta. `app/ponto/migrations/0079_alter_batida_origem_s84.py:6` · `app/ponto/migrations/0031_alter_batida_origem.py:16` · `app/ponto/tests/test_procedencia_batida.py:89` |
| **D4** | O escritor continua gravando a chave literal. Os leitores por chave, prefixo e lista de intocáveis continuam reconhecendo a S84, que segue dispensada de selfie. Esse teste de preservação passa na base. O mutante tornou a selfie S84 exigível aos 91 minutos e derrubou o teste. `app/chamados/services/materializacao.py:1704` · `app/ponto/registro_batida.py:224` · `app/chamados/management/commands/auditar_disputas.py:103` · `app/ponto/management/commands/detectar_par_relampago.py:115` · `app/ponto/services/veredito_celula.py:20` · `app/ponto/tests/test_procedencia_batida.py:101` |
| **D5** | O diff ficou restrito aos quatro arquivos do brief. A migration tem somente a alteração de choices. O mutante acrescentou um `RunPython` inerte e falhou na contagem de operações, sem executá-lo. O estado das batidas em produção fica [nao verificado]. `app/ponto/models.py:23` · `app/ponto/services/procedencia_batida.py:28` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:10` · `app/ponto/tests/test_procedencia_batida.py:94` |

Cada patch passou em `git apply --check` a partir da raiz da cópia. Os mutantes foram executados individualmente em memória. `app/ponto/tests/test_procedencia_batida.py:43` · `app/ponto/tests/test_procedencia_batida.py:57` · `app/ponto/tests/test_procedencia_batida.py:89` · `app/ponto/tests/test_procedencia_batida.py:101`

**D1 — Remover a choice S84**

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -21,5 +21,4 @@
         ("excecao_autorizada", "Exceção autorizada pelo DP (CLT Art.468)"),
         ("reg_externa",        "Regularizacao externa (supervisao + confirmacao colab)"),
-        ("disputa_s84_retro",  "Marcação retroativa de disputa (S84)"),
     ]
 
```

**D2 — Restaurar o rótulo fixo de passivo**

```diff
diff --git a/app/ponto/services/procedencia_batida.py b/app/ponto/services/procedencia_batida.py
--- a/app/ponto/services/procedencia_batida.py
+++ b/app/ponto/services/procedencia_batida.py
@@ -28,4 +28,6 @@
 def rotulo_da_origem(origem):
     """Usa o rótulo de Batida.ORIGEM_CHOICES para as origens declaradas."""
+    if origem == 'disputa_s84_retro':
+        return 'plantada por resposta de disputa (passivo S84)'
     from ponto.models import Batida
     return dict(Batida.ORIGEM_CHOICES).get(origem, origem or 'origem nao registrada')
```

**D3 — Trocar a dependência da `0079` pela `0077`**

```diff
diff --git a/app/ponto/migrations/0079_alter_batida_origem_s84.py b/app/ponto/migrations/0079_alter_batida_origem_s84.py
--- a/app/ponto/migrations/0079_alter_batida_origem_s84.py
+++ b/app/ponto/migrations/0079_alter_batida_origem_s84.py
@@ -5,5 +5,5 @@
 
     dependencies = [
-        ('ponto', '0078_ausencia_agendamento_ferias'),
+        ('ponto', '0077_ausencia_minutos_help_text_grade'),
     ]
 
```

**D4 — Classificar a S84 como origem de aparelho**

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -99,5 +99,5 @@
 # CANAL NULL (batida de aparelho anterior ao deploy de 27/10, o campo nao se retropreenche): prazo de APK, que e o que o [nao verificado]
 # retro SEMPRE aplicou a toda batida de app, sem olhar o canal -- nenhuma disputa nasce nem some em relacao a antes.
-ORIGENS_DE_APARELHO = ('app',)
+ORIGENS_DE_APARELHO = ('app', 'disputa_s84_retro')
 PRAZO_SELFIE_MIN = {'pwa': 0, 'apk': 90}
 
```

**D5 — Acrescentar uma operação de dados inerte**

```diff
diff --git a/app/ponto/migrations/0079_alter_batida_origem_s84.py b/app/ponto/migrations/0079_alter_batida_origem_s84.py
--- a/app/ponto/migrations/0079_alter_batida_origem_s84.py
+++ b/app/ponto/migrations/0079_alter_batida_origem_s84.py
@@ -9,4 +9,5 @@
 
     operations = [
+        migrations.RunPython(migrations.RunPython.noop),
         migrations.AlterField(
             model_name='batida',
```

## 13/12 14:13 · sessao 2b46afa0994e · - · - · origem=Ronald (tmux)

Classifiquei os 23 nomes de ponto atribuídos. Os dois pinos B27 sem quadro no x2 têm classe provável, com resultado **[nao verificado]**. A triagem deve distinguir os 71 nomes do x1 dos 69 nomes e 74 blocos do x2, incluindo cinco repetições de subtestes. `x1_duas_voltas.md` · `x2_vermelhos_he_c29.md` · `app/ponto/tests/test_o280_bateria_da_lei.py:5019` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:371`

- **(a), envelopes e blocos recebem crédito juntos.** `test_partido_publica_as_pontas_e_o_vao_curto_sem_gozo`, `test_releitura_do_partido_tira_so_o_vao_ainda_fora_da_pausa_carimbada`, `test_c9_do_juiz_prevalece_sobre_a_divisao_do_partido`, `test_c9_partido_exclui_da_ponta_o_vao_que_nao_foi_gozo`, `test_partido_preserva_vao_sem_gozo_no_par_unico_do_c9`, `test_partido_com_pausa_curta_conserva_o_trabalho_com_e_sem_c9`, `test_pausa_batida_de_45_min_publica_15_suprimidos_nos_pares_com_apuracao_legada` e `test_vao_marcado_sem_gozo_tem_geometria_propria_no_partido`. O Partido combina duas receitas, e a guarda de crédito só remove os fragmentos associados ao envelope por identidade. Nos subcasos do x2, isso materializa 510→1.020, 675→1.350 e 530→1.060. `app/ponto/motor_calculo_v2.py:605` · `app/ponto/adaptador_motor.py:133` · `app/ponto/motor_calculo_v2.py:2694` · `app/ponto/tests/test_par_pelo_turno_p36.py:109`
- **(a), mesma falha de seleção com outras entradas.** `test_D6_envelope_julgado_vence_fragmento_da_segunda_receita` paga 600 em vez de 480 com fragmento injetado de IDs 101/102 aceito como turno de identidade própria. `test_E2_envelope_C9_repetido_com_bloco_uma_vez` paga `[120, 480]` em vez de `[480]`. A seleção deve respeitar procedência do candidato e conservar somente o crédito vencedor. O teste D6 injeta ambas as respostas na mesma lista do juiz, portanto a prova deve declarar a procedência da resposta vencida. `app/ponto/tests/test_par_pelo_turno_he_c27.py:114` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:39` · `app/ponto/adaptador_motor.py:74` · `app/ponto/motor_calculo_v2.py:2694`
- **(a), desempate por tipo antes do juiz.** `test_MORDE_o_motor_nao_pareia_batida_por_tipo` vê `.tipo == 'E'` na nova ordem. O `sorted(timestamp)` do juiz é estável e conserva o desempate prévio, que portanto pode afetar a geometria simultânea. O efeito financeiro desse empate na frota fica **[nao verificado]**. Conservar ordenação determinística, provar C06/P10 e deixar o papel com o juiz pela L-087. `app/ponto/tests/test_bug100_intra_da_autoridade.py:168` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/turnos.py:1222` · `app/docs/LEIS.md:121`
- **(b), B22.** `test_l2_a_resposta_da_lei_caso_a_caso` termina a janela em D. O último E, às 07:05, cai em D+1, sem fecho para herdar. Preservar T720/I60 em D, zero abertos nessa janela e provar pergunta D+1 pelo ID. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:213` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:234` · `app/ponto/turnos.py:295` · `app/ponto/motor_calculo_v2.py:2835` · `app/docs/LEIS.md:122`
- **(b), B27, P10.** `test_v3_B_B27_a_ORDEM_da_lista_de_batidas_MOVE_o_dinheiro_do_dia` fixa a distribuição do bug 14×540, 4×600, 6×300 e o x2 mostra 24×540. `test_l2_B27b_PINADO_o_dia_EM_ABERTO_depende_da_ordem_de_entrada` deu sucesso inesperado. Seus três cenários ainda devem apresentar pergunta. `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` e `test_l2_B27c_PINADO_a_ordem_de_entrada_MOVE_DINHEIRO` têm pinos da mesma origem, sem resultado nominal no x2. O defeito de gap negativo é demonstrável no código da main, o resultado da suíte na main fica **[nao verificado]**. `app/ponto/tests/test_o280_bateria_da_lei.py:5002` · `app/ponto/tests/test_o280_bateria_da_lei.py:5019` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:371` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:423` · `07659dc8a:app/ponto/motor_calculo_v2.py:1007` · `app/ponto/motor_calculo_v2.py:1066`
- **(c), foto HE.** `test_releitura_do_c9_autorizado_conserva_desconto_e_he_do_motor` semeia `_he_decisoes_lidas=True` antes de `calcular_mes`, como a interface antiga permitia. A foto nova limpa o estado e sem CID retorna. O reler deixa o C9 como veio, portanto a HE fica 0. Dar resposta autorizada à fonte da foto. `app/ponto/tests/test_par_pelo_turno_he_c10.py:207` · `app/ponto/motor_calculo_v2.py:1617` · `app/ponto/motor_calculo_v2.py:2615` · `app/ponto/calculador/periodo.py:600`
- **(c), selo estrutural.** `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` exige a forma AST de uma exceção identificada por nome de função e alias. A exceção financeira herdada passou de `_carregar_decisoes_he` a `_consultar_decisoes_he`, junto e combinada com `vigentes()`. Ajuste a forma mantendo uma única exceção restrita. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:516` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549` · `app/ponto/motor_calculo_v2.py:1632` · `07659dc8a:app/ponto/motor_calculo_v2.py:1585`
- **(c), G06.** `test_g06_backfill_retido_devolve_foto_sem_escrita` cria um `lote` com `VereditoAusente`, mas o helper recebe `lote` e jamais o lê. O fechamento normal calcula as batidas reais da fixture, 08–12 em D e 08:10–12:30 em D+1 com recorte às 12, formando 240/230 e substituindo a semente 480/480. O x2 para antes da chamada backfill. Injetar o veredito na fronteira usada e preservar o controle de zero escritas e 480/480. `app/ponto/tests/test_par_pelo_turno_he_c29.py:103` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:53` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:80` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:227` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:354` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:365`
- **(d), sombra.** `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` espera envelope 04–13, mas `segmentos_do_motor` projeta os papéis publicados e reparte 04–08/08–13. `test_v3_B_P4b_o_par_REPETIDO_paga_UM_turno_UMA_vez` injeta a cópia depois da apuração e a sombra conta o duplicado sem zerar as rubricas. `test_v3_B_P4c_par_INTEIRO_antes_do_marco_ainda_inverte_e_o_portao_conta` adultera os escalares efetivos, e a sombra atual só acusa a inversão na forma sem partição. A main testa a inversão e zera a cópia. Preservar G2 com compatibilidade e provar P7/C22 no motor. `app/ponto/tests/test_feriado_um_juiz_porta.py:977` · `app/ponto/calculador/alimentacao.py:41` · `app/ponto/calculador/periodo.py:579` · `app/ponto/calculador/periodo.py:588` · `07659dc8a:app/ponto/calculador/periodo.py:702` · `07659dc8a:app/ponto/calculador/periodo.py:738`
- **(d), retrato.** `test_D12_mesmo_dia_duas_causas_e_aviso_sem_dia_na_foto` passa `motivos_espelho` e nenhum `motivos_por_dia`. O escritor publica `avisos_apuracao`, enquanto `motivos_diarios` lê `motivos_por_dia` e devolve vazio. Contagem/renderização pertencem à fatia 4/4. P8 ainda exige linha e aviso na foto candidata à medição. `app/ponto/tests/test_par_pelo_turno_he_c27.py:181` · `app/folha/retrato_folha.py:102` · `app/folha/retrato_folha.py:1253` · `app/folha/retrato_folha.py:1280`

Para o recorte, preserve os sítios de partição, conta e publicação em `motor_calculo_v2.py:1952`, `:2013`, `:2056`, `:2106`, `:2170` e `:3162`, com C35, C23 e C33. Preserve o transporte de identidade do juiz em `turnos.py:48-71` e a seleção em `adaptador_motor.py:27`, `:45`, `:58` e `:74`, com C06/C07/P7 e as provas de perda acima. Preserve a união noturna, foto de HE e dia/saída julgada, com C39 e P10–P12. `app/ponto/tests/test_par_pelo_turno_he_c22.py:210` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:122` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:193` · `app/ponto/tests/test_par_pelo_turno_he_c21.py:70` · `app/ponto/tests/test_par_pelo_turno_he_c21.py:116` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:135` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:147` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:186` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:218`

Acima do recorte está a alteração de significado em `parear_turnos`, `papel_por_minuto_da_ata` e nas rotas de turno de colaborador e julgamento de evento. A adaptação deve carregar a resposta existente. Só se justifica um hunk adicional com prova de que sua remoção corrompe a lavra e a regra citada. `app/ponto/turnos.py:1195` · `app/ponto/turnos.py:1528` · `app/ponto/turnos.py:1872` · `app/ponto/turnos.py:2007` · `app/ponto/turnos.py:2042` · `app/ponto/turnos.py:3462` · `x5_contrato_v5_1.md:11`

## 13/12 14:12 · sessao 66a2975e2195 · - · - · origem=Ronald (tmux)

- **23 testes, classe (c).** Os positivos de novembro ainda geram verde legado. Dezoito passam por `_zero`, cinco por `lavrar_verde_para_teste`. O escritor não inventa os campos ausentes, e o juiz exige versão vigente e lista explicitamente vazia. A main aceitava o zero da mesma tentativa sem esses campos. Os 23 nomes foram comunicados à raiz. `app/folha/tests/test_porta_sem_beco.py:27` · `app/folha/porta_export.py:859` · `app/folha/porta_export.py:969` · `app/folha/porta_export.py:1471` · `07659dc8a:app/folha/porta_export.py:1425`
- **OS6, classe (d), por incompatibilidade de dublê.** `test_RED_lavra_furo_com_turno_grava_a_decisao_e_retencao_le_o_painel` fornece um módulo simplificado de `folha.export`. O uso dos novos auxiliares vem do retrato adiado à fatia 4. A versão da main não faz esse import. `app/folha/tests/test_os6_botao_do_dia_c6.py:48` · `app/folha/retrato_folha.py:1229` · `07659dc8a:app/folha/retrato_folha.py:1217`
- **Três `KeyError: 'dias'`, classe (c).** `test_export_usa_o_dia_da_jornada_na_borda`, `test_periodo_sem_chave_e_medido_no_dia_civil` e `test_resultado_composto_vazio` passam pelo mesmo dublê, que publica apenas `resultado`. A nova testemunha indexa `dias` em novembro. Preservar a prova financeira legada e cobrar, em teste separado, que ausência do dia julgado gere `NÃO MEDIDO` em 11. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:31` · `app/folha/porta_export.py:644` · `app/folha/porta_export.py:384` · `07659dc8a:app/folha/porta_export.py:577`
- **Chamados, classe (d).** `test_falha_capturada_da_folha_nao_vira_negativa_certa` trocou a mensagem esperada para um ramo diferente. A falha injetada sobe pela apuração do espelho e é capturada por `dia em aberto falhou`, exatamente como na main. O teste já havia confirmado `nao_sei` antes da asserção vermelha. `app/chamados/tests/e3_lu3_apoio.py:85` · `app/ponto/services/espelho.py:395` · `app/colaboradores/services/calendario.py:711` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:823` · `07659dc8a:app/chamados/tests/test_e3_degrau_dono_e_porta.py:828`

**G4.** A prova atual cobre o estado com dublês. Faltam provas nas três entradas, inclusive no regerador seco e com apply, na recusa tardia que desfaz aprovação e trilha e na leitura do aviso mensal de `cadastro_zero` junto de outro colaborador apto. A folha de controle da empresa B em novembro no FOL_14 também precisa de medição vigente quando `registrar` passar a conferir. `app/ponto/tests/test_par_pelo_turno_he_c29.py:29` · `app/folha/views.py:154` · `app/folha/views.py:220` · `app/folha/views.py:266` · `app/folha/models.py:174` · `app/folha/management/commands/regerar_txt_dominio.py:90` · `app/folha/porta_export.py:562` · `app/folha/export.py:1076` · `app/folha/tests/test_inventario_folha.py:401`

A cópia já tem `models.py`, `views.py`, `regerar_txt_dominio.py` e `retidos_pdf.py` iguais à main. O excesso em `retrato_folha.py` está nos hunks de aviso e suas datas. Em `export.py`, o único auxiliar potencialmente necessário em G4 é o parser de aviso mensal, que pode morar no seu leitor. A reescrita financeira do teto reordena a testemunha e altera sua função também para antes de 11. A adaptação indispensável é consumir a base publicada ou preservar a compatibilidade legada na fronteira, com uma prova de 10. `app/folha/models.py:174` · `app/folha/views.py:105` · `app/folha/management/commands/regerar_txt_dominio.py:43` · `app/folha/retrato_folha.py:1179` · `app/folha/export.py:1439` · `app/folha/export.py:1463` · `app/folha/porta_export.py:319` · `app/folha/porta_export.py:641` · `07659dc8a:app/folha/porta_export.py:577`

Os dois comandos SQL a mais no calendário são compatíveis com o novo savepoint da foto de HE em `TestCase`, mas a sonda só fornece a contagem. A atribuição precisa dos SQLs e o resultado da suíte na main ficam [nao verificado]. `app/core/tests/test_selo_performance.py:282` · `app/core/tests/test_selo_performance.py:341` · `app/ponto/motor_calculo_v2.py:174` · `app/ponto/motor_calculo_v2.py:1625` · `app/ponto/motor_calculo_v2.py:2615`

## 13/12 14:10 · sessao 8fe7487dbbe9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: resolver índice e inventário no escopo autorizado e colher a prova pareada do mapa | onde: app/docs/PROMPTS.md:3614

Dos três selos consultados, **índice e inventário têm vermelho na candidata e falham em (c)**. O mapa cumpre (c), mas seu resultado na candidata e a prova de (a) e (b) estão [nao verificado]. O x1 dispensa os censos de célula, chamado e turno listados no BACKLOG. São outros selos. `x3_diff_do_pouso.txt:11`, `x4_leis_indice.out.txt:1`, `x5_inventario_gerador.out.txt:1`, `bin/tests/test_mapa_juizes.sh:12–25`, `x1_aval_1405.txt:1`, `app/docs/BACKLOG.md:3317`.

### 1. `test_leis_indice`

**DECIDIDO PELA LEI `app/docs/PROMPTS.md:3614` — (c) não cumprida.** O selo lê os `id` de `app/docs/CORTES.json` e abre `app/docs/LEIS.md` inteiro. Extrai IDs entre crases dos blocos **CORTES que são ATO** e **CORTES que viraram lei**. Nas linhas `| **L-NNN** |`, verifica a quantidade de campos, as colunas obrigatórias, IDs duplicados e a contagem de leis. Também busca um ID sintético no texto inteiro. `CORTES.md` fica fora dessa leitura. `bin/tests/test_leis_indice.sh:16–70`, `app/docs/LEIS.md:212`, `app/docs/LEIS.md:398`.

As três linhas entram na contagem de leis e na checagem de formato. **O conteúdo de `PROTEGE` pode ser vazio**. O x7 preserva os campos e os IDs, portanto esvaziar as células não explica o vermelho de cortes sem índice em x4. Para (c), porém, a unidade é o **arquivo lido**. O x3 modifica `LEIS.md`. O x1 autoriza a edição e manda rodar novamente os leitores. A dispensa que ele dá alcança os três censos do BACKLOG. `bin/tests/test_leis_indice.sh:25–50,53–70`, `x7_diff_leis.txt:9–14`, `x4_leis_indice.out.txt:1`, `x3_diff_do_pouso.txt:11`, `x1_aval_1405.txt:1`, `app/docs/PROMPTS.md:3614`.

### 2. `test_inventario_gerador`

**DECIDIDO PELA LEI `app/docs/PROMPTS.md:3614` e `x2_aval_0010.txt:4–7` — se só o tempo impresso diferir, (a) falha.** O precedente registrado contou seis saídas que diferiam apenas em caminho temporário ou tempo à parte das 29 saídas iguais. A tolerância a texto variável do aval anterior é nominal para `Fatia2RegistroTest`. `app/docs/RELATO.md:3746`, `app/docs/PROMPTS.md:3617`.

**LACUNA — falta um par bruto deste selo.** A medição que cabe no x2 é executar o mesmo selo na mesma montagem e no mesmo caminho visível, guardar os dois SHAs, RCs, stdout e stderr completos e comparar os bytes. Se os tempos impressos coincidirem naturalmente e o restante também coincidir, (a) fecha. Um método registrado que garanta essa coincidência está [nao verificado]. Filtrar a linha, arredondá-la depois da captura ou trocar o relógio usado pelo runner não prova que as duas saídas originais foram iguais. O x5 traz só a candidata, e o wrapper chama `unittest.main()` pelo primeiro processo Python. `x2_aval_0010.txt:3–8`, `app/docs/RELATO.md:3700,3746`, `bin/tests/test_inventario_gerador.sh:3–9`, `bin/tests/test_grade_fonte_em_dados.py:1044–1045`.

**DECIDIDO PELA LEI `app/docs/PROMPTS.md:3614` — (c) falha mesmo com as duas variáveis ausentes.** Retirar `INVENTARIO_SUITE` e `INVENTARIO_DIFF_DP` fecha essas duas entradas opcionais. O universo ainda é derivado da árvore: há `test_inventario_*.py` nos diretórios de testes de folha e ponto, e as etiquetas selecionam caminhos sob `app/`. Dá para enumerar essas entradas para dois SHAs com montagem e ambiente fixados. A enumeração do par efetivo está [nao verificado]. Já há uma interseção certa: gerador e censo leem `LEIS.md` para validar os IDs das leis. `bin/tests/test_grade_fonte_em_dados.py:935–944`, `bin/gerar_inventario.py:103–139,224–267,712–713,756–757`, `app/folha/tests/_inventario_bateria.py:5–12,51–58`, `app/folha/tests/_inventario_c3_mutantes.py:94–105,131–134`, `x3_diff_do_pouso.txt:11`.

### 3. `test_mapa_juizes`

**DECIDIDO PELA LEI `app/docs/PROMPTS.md:3614` — (c) cumprida.** O selo testa e lê `app/core/juizes.py` e `app/docs/MAPA-JUIZES.md`. Extrai famílias e referências do dicionário `JUIZES` por AST e busca as strings no mapa, sem abrir os arquivos referenciados. Também confere no mapa a marca de geração e a ausência da referência sintética. Nenhum desses dois arquivos, nem o próprio selo, consta de x3. **LACUNA:** faltam o resultado da candidata e o par exigido por (a) e (b). `bin/tests/test_mapa_juizes.sh:12–66`, `x3_diff_do_pouso.txt:1–84`, `x2_aval_0010.txt:4–6`.

### 4. Menor cura na origem

- **Índice — DECIDIDO PELA LEI `app/docs/LEIS.md:3–7,54–55,140`.** Completar em `app/docs/LEIS.md` o vínculo dos cortes já decididos com a lei existente ou com a lista de ATOS. **LACUNA:** falta conferir a classificação de cada ID e reconciliar os IDs compostos. Por exemplo, `E3-STATUS-JUIZ (ADR 0002 D4)` está em `CORTES.json`, mas o parser exige IDs sem espaços ou parênteses. Se o ID literal for o canônico, a correção do leitor em `bin/tests/test_leis_indice.sh` teria de preservar a cobrança exata de todos os IDs. Tamanho da cura completa [nao verificado]. Classificar registros existentes é distinto de reescrever leis. O x1 autoriza somente as três células em `LEIS.md` e proíbe afrouxar o selo. `app/docs/CORTES.json:1774`, `bin/tests/test_leis_indice.sh:26–35`, `app/docs/BACKLOG.md:899`, `x1_aval_1405.txt:1`.
- **Inventário — DECIDIDO PELA LEI `CLAUDE.md:11–13`.** Para os dois defeitos mostrados, corrigir as etiquetas em `app/ponto/tests/test_inventario_ausencia.py:148` e `app/folha/tests/test_inventario_competencia.py:475`. As linhas apontadas estão vazias. Para CMP-16, o lastro aparece em `app/folha/export.py:1415–1426`. Para AUS-06, o teste prova gozo e ausência de faltas, mas registra o recibo como pendente. A nascente que sustenta a frase inteira sobre valor e terço e o verde completo após a cura estão [nao verificado]. O x1 proíbe os dois caminhos de teste, em `ponto` e `folha`. `app/ferias/services.py:504`, `app/folha/export.py:1376`, `app/ponto/tests/test_inventario_ausencia.py:146–162`, `app/docs/FILA.md:55`, `app/docs/RELATO.md:382–391`, `x1_aval_1405.txt:1`.
- **Mapa — DECIDIDO PELA LEI `app/docs/MAPA-JUIZES.md:3–5`.** Se o vermelho for o descompasso já registrado para `dia_aberto_descontada_a_sobra`, regenerar `app/docs/MAPA-JUIZES.md` a partir de `app/core/juizes.py`. A cura gera um arquivo de docs, sem editar o juiz. O caminho fica fora da lista autorizada pelo x1, embora não seja texto de lei nem pertença aos seis apps vedados. O vermelho da candidata permanece [nao verificado]. `app/docs/RELATO.md:2619,3748`, `app/core/juizes.py:221`, `bin/gerar_mapa_juizes.py:39–47,66`, `x1_aval_1405.txt:1`.

### 5. Células e comboio em commits separados [nao verificado]

**DECIDIDO PELA LEI `app/docs/LEIS.md:133–135` e `x1_aval_1405.txt:1` — a ordem geral de produto primeiro e instrumento depois existe, mas não autoriza separar estas células do comboio.** A L-106 manda os docs no commit do marco que fecha o item. A exceção nominal do `pos_push.sh` só grava `TICKETS.md`. O x1 põe as três células no próprio pouso do comboio e exige nova rodada dos leitores. Dois commits no mesmo pouso também preservam `LEIS.md` no diff entre base e candidata. `app/docs/CORTES.md:397–398,528`, `.claude/skills/raias-e-pouso/SKILL.md:41–54`, `bin/pos_push.sh:22–30`, `app/docs/PROMPTS.md:3614`.

**LACUNA — falta um aval para dois pousos independentes.** Se um novo aval pusesse as células primeiro num marco real, esse pouso teria de rodar os leitores de `LEIS.md` e resolver os vermelhos ou ter dispensa expressa, pois ali (c) continuaria falhando. O comboio viria sobre a nova base e teria de provar seu próprio diff, a bateria de host e a inteira certificada, com opus final, APROVA-DIFF, B3 e DINHEIRO 1 nos termos do aval. Pousar o comboio primeiro deixaria por cumprir a entrega das células no pouso exigido pelo x1. `app/docs/LEIS.md:133–135`, `.claude/skills/raias-e-pouso/SKILL.md:41–54`, `app/docs/PROMPTS.md:3614`, `x1_aval_1405.txt:1`.

## 13/12 14:08 · sessao fa73899fb275 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 3 | proximo: declarar a origem S84 e corrigir os dois avisos | onde: app/ponto/models.py:16

A análise é da cópia entregue como `96ad814d30ca1c990bfc7ad6859c595a96ef2397`. A cópia não traz metadados Git, então a identidade do commit fica [nao verificado]. O pouso `149a38f6d` consta em `app/docs/RELATO.md:2` e `app/docs/RELATO.md:4190`. Os REDs abaixo foram especificados por leitura. Execução dos testes e smoke [nao verificado].

## ORIGEM-DISPUTA-S84-RETRO — TEXTO/AVISO

**Já faz?** O escritor está vivo. A validação e o fechamento da disputa chegam ao ramo `hora`, que exige anuência, tenta reaproveitar uma marca compatível e, quando precisa criar, passa `disputa_s84_retro` à porta de batida. A porta persiste a chave recebida. O materializador liga a pergunta e registra a trilha. O ramo `data_hora` usa outra chave, `disputa_ancora`. O defeito permanece no vocabulário do campo `Batida.origem`: o escritor usa uma chave ausente das choices. `app/chamados/services/validacao.py:843` · `app/chamados/services/acoes_disputa.py:146` · `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:1566` · `app/chamados/services/materializacao.py:1585` · `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1760` · `app/chamados/services/materializacao.py:1779` · `app/chamados/services/materializacao.py:1824` · `app/chamados/services/materializacao.py:2174` · `app/ponto/registro_batida.py:223` · `app/ponto/models.py:16` · `app/ponto/models.py:48`

**O que cada leitor vê.**

| Leitor | Comportamento na cópia |
|---|---|
| Operador no Django Admin | `origem` é coluna e filtro de Batida em um admin de leitura. A chave S84 fica sem opção própria no filtro por choices. O display do modelo devolve a chave crua, como medido pela sonda. O texto exato da célula renderizada no Admin fica [nao verificado]. `app/ponto/admin.py:11` · `app/core/admin.py:53` · `app/ponto/models.py:16` · `x3_sonda_d.txt:25` |
| DP ou gestor no calendário | Nas linhas que renderizam procedência, o ícone abre a frase **“plantada por resposta de disputa (passivo S84)”**, inclusive quando há pergunta vinculada. A frase acrescenta a trilha disponível ou informa a falta de pergunta. A linha de órfã para quem está sem permissão de veredito mostra a razão da sobra. `app/colaboradores/services/calendario.py:742` · `app/templates/colaboradores/partials/_calendario_grade.html:136` · `app/templates/colaboradores/partials/_calendario_grade.html:138` · `app/templates/core/_origem_batida.html:14` · `app/ponto/services/procedencia_batida.py:34` · `app/ponto/services/procedencia_batida.py:95` |
| Colaborador ou gestor no espelho web e no PDF | O espelho web mostra hora e tipo nas listas de marcações, sem consumir a procedência que o montador anexa. O PDF consome a frase nas observações, cujo texto combinado é cortado em 120 caracteres. `app/ponto/views.py:119` · `app/ponto/views.py:211` · `app/templates/ponto/espelho.html:77` · `app/templates/ponto/espelho.html:155` · `app/templates/ponto/espelho.html:254` · `app/ponto/services/espelho.py:761` · `app/relatorios/pdf_espelho.py:650` |
| Operador no painel e no detalhe do colaborador | O modal do painel imprime a chave crua na origem e no histórico. A tabela e o mapa do detalhe também leem a chave crua quando a batida entra no recorte de geolocalização. `app/core/views.py:975` · `app/core/views.py:1005` · `app/templates/core/dashboard2.html:271` · `app/templates/core/dashboard2.html:287` · `app/colaboradores/services/detalhe.py:71` · `app/colaboradores/services/detalhe.py:86` · `app/templates/colaboradores/detalhe.html:184` · `app/templates/colaboradores/detalhe.html:242` |
| Consumidores JSON | O espelho v2 da API e o diagnóstico dia-do-colab devolvem a chave crua. A apresentação no cliente nativo fica [nao verificado]. `app/api/views.py:1436` · `app/ponto/services/dia_do_colab.py:61` |

**Quem filtra.** Além do Admin, `auditar_disputas` seleciona a chave exata. `passivo_s84` exige também pergunta nula e batida não retratada. O vigia de plantio dá dois usos à chave, para examinar turno em dia errado e turno divergente da pergunta. A guarda do par-relâmpago exclui pelo prefixo `disputa`. O veredito de célula e o flip automático protegem a origem pela lista de intocáveis. A procedência exclui `app`. O cron e o juiz de selfie selecionam origem de aparelho, hoje `app`, e por isso dispensam S84. O filtro de adesão por batida também seleciona `app`. `app/ponto/admin.py:14` · `app/chamados/management/commands/auditar_disputas.py:103` · `app/ponto/services/passivo_s84.py:53` · `app/ponto/management/commands/vigia_plantio_overnight.py:16` · `app/ponto/management/commands/vigia_plantio_overnight.py:30` · `app/ponto/management/commands/vigia_plantio_overnight.py:73` · `app/ponto/management/commands/detectar_par_relampago.py:113` · `app/ponto/services/veredito_celula.py:20` · `app/ponto/services/veredito_celula.py:420` · `app/ponto/services/flip_auto.py:238` · `app/ponto/services/flip_auto.py:294` · `app/ponto/services/procedencia_batida.py:62` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:68` · `app/ponto/registro_batida.py:101` · `app/ponto/registro_batida.py:116` · `app/colaboradores/services/senha_provisoria.py:24`

**Quanto afeta?** A x3 conta **1.019 batidas, 177 colaboradores, 27 dias e 359 pares colaborador-dia**. É o mesmo conjunto nos quatro checks: rótulo da procedência, display cru do modelo, recusa do campo em memória e dispensa de selfie no caso controlado. A x3 não separa quantas têm pergunta, quantas apareceram em cada tela ou quantas foram criadas recentemente. Os **618** são a medida anterior de x1, em outro recorte. Dinheiro errado já exportado [nao verificado]. `x3_sonda_d.txt:24` · `x3_sonda_d.txt:25` · `x1_backlog.md:1865`

**Origem, lei e diff.** A L-002 manda a testemunha ler a mesma autoridade. A L-030 mantém a porta de gravação e o corte de selfie mantém a classificação de aparelho. O menor diff é declarar a chave existente com um rótulo que sirva com e sem pergunta, por exemplo **“Marcação retroativa de disputa (S84)”**, e retirar sua entrada de `NAO_DECLARADOS`. **Sim, gera migration `AlterField` de choices**, como a alteração anterior do mesmo campo. A migration proposta é de estado do modelo, sem operação de dados. Isso resolve a validação e dá opção humana ao filtro do Admin. Os leitores que imprimem a chave diretamente e o espelho web que omite procedência têm o comportamento descrito acima. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:78` · `app/docs/CORTES.md:442` · `CLAUDE.md:225` · `app/ponto/models.py:16` · `app/ponto/services/procedencia_batida.py:32` · `app/ponto/migrations/0031_alter_batida_origem.py:12`

**Arquivos e REDs.** Alterar `app/ponto/models.py:16`, `app/ponto/services/procedencia_batida.py:34`, `app/ponto/tests/test_procedencia_batida.py:85` e acrescentar a migration de `ponto`. Nenhum dos arquivos desse diff consta em x2. Entre os leitores e escritores censados, `app/chamados/services/materializacao.py:1703` e `app/chamados/services/validacao.py:843` estão em `b91e263bf`. `app/ponto/services/espelho.py:761` e `app/relatorios/pdf_espelho.py:650` estão em `par-pelo-turno-124700`. `app/api/views.py:1441` está em `lost-update-ausencia-125715` e `271e6f962`. `x2_em_voo.txt:1`

- **Choice e identidade.** Uma batida com a chave S84 passa na validação do campo e ganha rótulo no display e filtro. A chave continua selecionável pelos leitores que a comparam literalmente. **Mutante:** deixar a chave só em `NAO_DECLARADOS`. `app/ponto/models.py:16` · `app/ponto/admin.py:14` · `app/ponto/tests/test_procedencia_batida.py:90` · `app/chamados/management/commands/auditar_disputas.py:103`
- **Procedência e selfie.** Uma S84 com pergunta mostra a trilha disponível. Outra sem pergunta informa a ausência de vínculo. Uma S84 sem foto após 90 minutos continua dispensada. **Mutantes:** rotular toda S84 como passivo e incluir S84 em `ORIGENS_DE_APARELHO`, respectivamente. `app/ponto/services/procedencia_batida.py:95` · `app/ponto/registro_batida.py:101` · `app/ponto/registro_batida.py:110`

## O235 — TEXTO/AVISO

**Já faz?** O wizard de quem tem `editar_escalas` envia a duração como string a `salvar_tipo`. Na criação, o serviço começa com um objeto novo. Na edição, começa com o objeto existente. Só atribui a duração se a string aparada passar em `isdigit()`. O `save()` deriva o modo e roda `full_clean()` antes da escrita. Após o pouso registrado, o campo continua com `default=60` e o rótulo ainda diz **“0 ou vazio = sem pausa descontada”**. `app/escala/views_wizard.py:34` · `app/escala/views_wizard.py:95` · `app/escala/services/cadastro_tipo.py:177` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/models.py:109` · `app/escala/models.py:920` · `app/templates/escala/wizard_tipo_escala.html:99` · `app/docs/RELATO.md:4190`

| Operação | Campo vazio | Campo `0` |
|---|---|---|
| Criação | Grava **60** se o cadastro passar. | Atribui **0** e grava **0** se passar. |
| Edição | Preserva o valor anterior se passar, inclusive um zero anterior. | Atribui **0** e troca o valor anterior por **0** se passar. Uma recusa mantém o registro anterior. |

O zero é um valor declarado. Em modo duração, numa jornada padrão de 08h–17h sem janela fixa e sem a exceção de indenização, zero é recusado pelo piso de 60. Vazio na criação chega ao mesmo valor de um `60` digitado. O valor persistido e o desconto são perguntas distintas. A derivação inicial de `minutos_jornada` ainda tem um `or 60` no ramo comercial/partido acima de seis horas sem janela fixa, e o motor também consulta o piso diário. `app/escala/services/cadastro_tipo.py:246` · `app/escala/services/cadastro_tipo.py:285` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/models.py:109` · `app/escala/models.py:594` · `app/escala/models.py:783` · `app/escala/models.py:926` · `app/ponto/motor_calculo_v2.py:2077`

**Horário próprio e o que aparece.** Um dia marcado com entrada e saída, mas sem o par completo de pausa, envia `{hi,hf}`, inclusive com a caixa “sem pausa” desmarcada. Ao reabrir a edição, esse dia aparece com a caixa marcada. Dia sem marca herda o padrão nos ciclos com sobreposição. O cadastro sem janela própria ainda pode usar a duração do tipo para validar jornada longa em modo duração. Em modo fixo, um dia de 9h sem pausa própria fornece zero ao piso e pode ser recusado. O operador recebe a mensagem da validação. O DP já tem no Plano de Escalas o quadro de tipos com vínculo vigente que violam o piso **de 60** e de horários ilegíveis. A ficha do colaborador pode exibir janela, duração ou “sem pausa declarada”. `app/templates/escala/wizard_tipo_escala.html:291` · `app/templates/escala/wizard_tipo_escala.html:312` · `app/templates/escala/wizard_tipo_escala.html:437` · `app/escala/models.py:345` · `app/escala/models.py:804` · `app/escala/views_wizard.py:110` · `app/escala/views.py:121` · `app/relatorios/pendencias.py:138` · `app/templates/escala/tipos_lista.html:33` · `app/colaboradores/services/ficha.py:31`

**Quanto afeta?** A x3 entregue não tem medição de O235. A x1 registra historicamente **355 tipos, 333 com valor 60, 22 com outras durações e zero com valor 0**. Os 333 são um teto para a classe de vazios no estoque medido. O valor 60 sozinho não distingue vazio de `60` digitado, e a contagem não dá criações desde 24/08, colaboradores ou dias atingidos. Dinheiro errado já exportado [nao verificado]. `x3_sonda_d.txt:36` · `x1_backlog.md:1666` · `app/escala/models.py:109` · `app/escala/services/cadastro_tipo.py:246`

**Origem, lei e diff.** A LEI-AKITA 8 exige que o rótulo diga o que a conta faz. O piso já tem autoridade no cadastro e no quadro do DP. Basta trocar a ajuda em `app/templates/escala/wizard_tipo_escala.html:99` por **“Ao criar, vazio grava 60 min. Ao editar, vazio conserva a duração atual. Digitar 0 declara zero minutos, sujeito à validação da jornada.”** Na ajuda da grade, explicar **“Dia com horário próprio e sem o par de pausa fica sem horário fixo de pausa. O modo da escala e o piso da jornada continuam valendo.”** Cobrir no smoke do wizard. `CLAUDE.md:29` · `CLAUDE.md:225` · `app/docs/LEIS.md:60` · `app/docs/CORTES.md:360` · `app/escala/models.py:6` · `app/escala/models.py:830` · `app/templates/escala/wizard_tipo_escala.html:291` · `app/escala/tests/test_smoke_clique_wizard_preview.py:1`

**Censo do campo e da grade.** Formulário, preview e serialização em `app/templates/escala/wizard_tipo_escala.html:15`, `:96`, `:214`, `:437` e `:479`. O preview recebe o payload e mostra a contagem de dias próprios, sem atribuir a duração submetida ao objeto de prévia. Escrita do wizard em `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:240`, `:269` e `app/escala/models.py:920`. Portas adjacentes do tipo em `app/escala/admin.py:24`, `app/escala/services/cadastro_tipo.py:376`, `:391`, `:425` e `app/escala/services/escala_auto_executor.py:78`. Leitores do contrato em `app/escala/models.py:335`, `:758`, `:830`, `app/relatorios/pendencias.py:138`, `app/colaboradores/services/ficha.py:31`, `app/ponto/juiz_batida.py:136`, `app/ponto/calculador/periodo.py:510` e `app/ponto/motor_calculo_v2.py:934`. O template e o smoke propostos não constam em x2. Os três leitores de cálculo citados constam em `par-pelo-turno-124700`. `app/escala/views_wizard.py:226` · `app/escala/views_wizard.py:258` · `x2_em_voo.txt:20`

- **Vazio.** Em jornada de 4h, criar com vazio grava 60 e mostra a ajuda de criação. Editar um tipo com 90, apagar o campo e salvar preserva 90 e mostra a ajuda de edição. **Mutante:** aplicar a frase de criação à edição. `app/escala/services/cadastro_tipo.py:177` · `app/escala/services/cadastro_tipo.py:246` · `app/escala/models.py:109`
- **Zero.** Em jornada de 4h sem janela, criar ou editar com `'0'` grava 0. Em jornada padrão de 9h nas condições acima, a porta devolve a recusa de piso e não grava. **Mutante:** exibir zero como promessa incondicional de “sem pausa descontada”. `app/escala/models.py:6` · `app/escala/models.py:594` · `app/escala/views_wizard.py:110`
- **Dia próprio.** Sábado 07h–11h, pausa em branco e caixa desmarcada, sai como `{hi:"07:00",hf:"11:00"}`. O aviso explica a ausência de janela fixa e a edição reabre com a caixa marcada. **Mutante:** afirmar que a pausa padrão será herdada só porque a caixa ficou desmarcada. `app/templates/escala/wizard_tipo_escala.html:312` · `app/templates/escala/wizard_tipo_escala.html:453` · `app/escala/models.py:345`

## TELA-DIZ-TIPO-DO-TOQUE — TEXTO/AVISO

**Já faz?** O colaborador abre a tela v2 com uma sugestão de tipo. O toque envia essa sugestão a `/api/ponto/bater/`. Nas duas APIs, para batida ao vivo até cinco minutos do instante efetivo, o servidor pode trocar E por S ou vice-versa antes de chamar o escritor. Em `ok`, devolve `tipo`, `timestamp` e `mensagem` com a hora local gravada. A tela já distingue `ok`, `ja_registrada` e `ignorada_intervalo`, mas ainda passa o **tipo do toque** ao sucesso, omite a hora e usa frases fixas nos dois avisos 2xx. Para erro HTTP já tenta mostrar `erro`. Em offline mostra a marca como salva no celular com hora local do aparelho. O DP e o operador têm a marca persistida em suas telas de consulta. `app/ponto/services/triagem_batida.py:198` · `app/ponto/urls.py:12` · `app/templates/ponto/bater_ponto_v2.html:104` · `app/templates/ponto/bater_ponto_v2.html:158` · `app/templates/ponto/bater_ponto_v2.html:168` · `app/templates/ponto/bater_ponto_v2.html:345` · `app/api/views_core.py:555` · `app/api/views_core.py:649` · `app/api/views_core.py:782` · `app/api/views.py:571` · `app/api/views.py:660` · `app/api/views.py:793` · `app/templates/ponto/espelho.html:77` · `app/core/views.py:1001`

**Quanto afeta?** A x3 entregue não mede divergência toque × tipo gravado, omissão de horário, avisos genéricos, colaboradores ou dias para esse item. A x1 descreve casos e aceite, sem contagem. Dinheiro errado já exportado [nao verificado]. `x3_sonda_d.txt:36` · `x1_backlog.md:2622`

**Origem, lei e diff.** Pela L-002, a tela lê o resultado da autoridade. No sucesso, usar `d.tipo` para a apresentação e `d.mensagem` para o texto com tipo e hora que a API já formatou a partir do gravado. Nos dois retornos conhecidos sem nova marca, exibir `d.mensagem` como texto no aviso. Manter `status` como seletor do estado visual e o aviso de confirmação indeterminada para resposta ilegível ou desconhecida. O diff cabe em `app/templates/ponto/bater_ponto_v2.html:150` e no smoke `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:51`. Nenhum dos dois consta em x2. `app/docs/LEIS.md:60` · `CLAUDE.md:225` · `app/api/views_core.py:526` · `app/api/views_core.py:668` · `app/api/views_core.py:792` · `x2_em_voo.txt:1`

**Censo do retorno.** Entradas pelas duas cascas em `app/templates/core/dashboard_colaborador.html:39`, `app/templates/core/dashboard_colaborador_v2.html:31` e `app/ponto/views.py:375`. Rotas e produtores em `app/api/urls.py:67`, `app/api/urls_core.py:14`, `app/api/views.py:660`, `app/api/views_core.py:649` e `app/ponto/services/resposta_batida.py:7`. Escritor comum em `app/ponto/registro_batida.py:223`. A tela v2 consome a resposta em `app/templates/ponto/bater_ponto_v2.html:365`. A fila PWA chama a mesma API e, em HTTP OK, retira a pendência em `app/static/pwa.js:153`. O POST HTML tem seu ramo próprio em `app/ponto/views.py:365`. Em x2, `app/api/views.py:660` e `app/ponto/views.py:365` estão em `lost-update-ausencia-125715` e `271e6f962`. `app/ponto/services/triagem_batida.py:699` está em `271e6f962`. `x2_em_voo.txt:1`

- **Tipo e hora.** Nas duas cascas, toque `E` com relógio local 08h00 e retorno `ok`, `tipo=S`, hora 08h03 e mensagem “Saída registrada às 08:03” deve mostrar **Saída às 08h03** com visual de sucesso. **Mutantes:** ler o tipo do toque e ler a hora do navegador, um para cada regra. `app/api/views_core.py:782` · `app/templates/ponto/bater_ponto_v2.html:158` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:140` · `app/ponto/tests/test_camera_alternativa_previa.py:38`
- **Motivo e estado.** `ignorada_intervalo`, mesmo com `sucesso: true`, mostra a frase devolvida e fica em aviso. `ja_registrada` mostra a frase sobre a marca anterior. JSON ilegível mostra confirmação indeterminada. Cada resposta 2xx faz um POST, agenda a volta em três segundos e deixa a fila offline sem incremento. **Mutantes:** voltar à frase fixa para o motivo e usar `sucesso` em vez de `status` para escolher o visual. `app/api/views_core.py:668` · `app/ponto/services/resposta_batida.py:17` · `app/templates/ponto/bater_ponto_v2.html:156` · `app/templates/ponto/bater_ponto_v2.html:168` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:135`

_2974 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
