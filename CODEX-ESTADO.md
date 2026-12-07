# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 22:22** · publicado em **06/12/2026 22:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 22:22 · sessao 3b226f0dc56d · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: preservar a recusa de agenda, fechar os verdes indevidos e aceitar renderizações equivalentes | onde: bin/tests/test_alarme_vigia_a_sessao.sh:45

**1. Os quatro casos que motivaram os dois bloqueios da c4 foram corrigidos.** Repeti a matriz na cópia. `antiga_aspas` deu `rc=1` por chamada antiga e `render_recortado` deu `rc=1` por sessão ausente. `cabecalho_extra` e `espaco_extra` deram `rc=0`. A rodada confirmou `rc=0` sem mutação e `rc=1` nos 15 mutantes de defeito. Os contraexemplos abaixo mantêm o bloqueio da c5. `bin/tests/fixture_alarme_crons.py:21` `bin/tests/fixture_alarme_crons.py:49` `bin/tests/test_alarme_vigia_a_sessao.sh:75` `bin/tests/test_alarme_vigia_a_sessao.sh:87` `bin/tests/test_alarme_vigia_a_sessao.sh:94`

**2. Bloqueio 1 — o ensaio mascara uma recusa real do render integral.** A sessão tem horário fixo `*/20` em `app/config/crons.py:311`. Quem estoura a janela na cópia é `sombra.sh`, declarada em `app/config/crons.py:350`. Com os 5.188 s medidos, o início calculado é `03:56`, antes do piso `04:05`. A exceção em `app/config/crons.py:271` impede `render()` de devolver o crontab inteiro, incluindo a sessão. O selo troca a duração por 60 s e fica verde. `app/config/crons_duracao.json:78` `app/config/crons.py:1934` `app/config/crons.py:2009` `bin/tests/test_alarme_vigia_a_sessao.sh:52`

- O `check` usa o render puro. O `install` tem a exceção CRON-15 para preservar uma única linha idêntica da sombra que já esteja no host, dentro do prazo. Com dados fictícios, confirmei que esse caminho emite a sessão quando a linha da sombra atende à regra e recusa o render quando ela falta ou o prazo vence. `bin/crons.sh:23` `app/core/management/commands/crons.py:97` `app/core/management/commands/crons.py:116` `app/core/tests/marca_cron15.py:30`
- O ajuste de 60 s vale também para a própria sessão. Em memória, fiz o horário em `app/config/crons.py:311` devolver `*/20` só após passar pela verificação da janela. Com 120 s e vizinho às `04:08`, o render puro recusou a sessão às `04:04`. O selo encurtou a sessão e a sombra, então deu `rc=0`. O `install` só admite a exceção para `sombra.sh`. `app/config/crons.py:245` `app/config/crons.py:271` `bin/tests/test_alarme_vigia_a_sessao.sh:45` `bin/tests/test_alarme_vigia_a_sessao.sh:52` `app/core/management/commands/crons.py:97`

**3. Bloqueios 2 e 3 — novos verdes indevidos e um falso vermelho.**

- **Verdes indevidos.** Acrescentei um RAW com `bash …/alarme_sem_fati[a].sh --push` e log em `/dev/null`. O selo deu `rc=0`. O Bash expandiu o padrão para `alarme_sem_fatia.sh` na cópia, enquanto o selo comparou o nome literal. Outro mutante prefixou a linha da sessão com `#` e um tab vertical (`\v`). A saída tinha zero linhas da sessão fora de comentários quando dividida por `\n`, mas `splitlines()` separou o tab vertical e o selo deu `rc=0`. `app/config/crons.py:312` `app/config/crons.py:2009` `bin/cron_run.sh:11` `bin/tests/test_alarme_vigia_a_sessao.sh:75` `bin/tests/test_alarme_vigia_a_sessao.sh:89`
- **Falso vermelho.** Trocar `>> caminho` por `>>caminho` no render do RAW preservou os tokens do comando e do redirecionamento. O selo deu `rc=1` por sessão ausente, porque compara a grafia da linha. `app/config/crons.py:1934` `bin/tests/test_alarme_vigia_a_sessao.sh:68` `bin/tests/test_alarme_vigia_a_sessao.sh:91` `bin/tests/test_alarme_vigia_a_sessao.sh:94`

**4. Chamadores e `bwrap`.** A suíte de impacto segue rodando `test_*.sh` da candidata com `bash` sob `timeout`, inclusive pelo caminho com `bwrap`. A régua segue chamando o mesmo glob com `bash` quando chega ao laço. O pre-push versionado chama selos específicos e suítes Django. O laço de selos de host está na régua e na suíte de impacto. `bin/suite_impacto_host.sh:7` `bin/suite_impacto_host.sh:13` `bin/suite_impacto_host.sh:47` `bin/regua.sh:84` `bin/regua.sh:138` `bin/pre-push.sh:15` `bin/pre-push.sh:38` `bin/pre-push.sh:186`

A dependência de `crontab -l` foi removida do selo. Simulei `crontab` inacessível com `rc=126` e o selo deu `rc=0`. O `bwrap` local recusou a criação do namespace. A execução completa no `bwrap`, o hook instalado, o `main` publicado, o crontab do host e a execução em produção ficam [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:63` `bin/tests/test_alarme_vigia_a_sessao.sh:98`

## 06/12 22:14 · sessao b6cd47236dd2 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: triar os 816 candidatos dos módulos restantes | onde: p0_c5.md:29

## PIRAMIDE-DOS-JUIZES · P0 c13 · r.md

**Fechei os 750 candidatos de `chamados/` em 96 arquivos.** O delta é **216 `a`, 356 `b` e 178 `c`**. O acumulado fica em **1.060 `a`, 683 `b`, 1.785 `c` e 816 sem classe**, total **4.344**. Entrego o `r.md` no corpo da resposta, em modo somente leitura. `p0_c5.md:17`, `p0_c5.md:26`, `app/docs/RELATO.md:748`

### 1. Reprodução da c12

Executei a seção 5 da c4 e a extensão c5 em memória, por `python3 -B -` com o script via stdin. Na transcrição, usei `ARVORES` no lugar do identificador raspado `[nome]`. Os três SHA-256 coincidiram. O recorte produziu **796 arquivos Python e 4.344 chaves únicas** `(arquivo, linha, coluna AST, símbolo qualificado)`. A identidade Git da cópia com o hash informado fica [nao verificado]. `p0_c5.md:15`, `p0_c5.md:17`, `app/core/medida_turno_do_par.py:231`, `app/core/juizes.py:190`

| TSV | SHA-256 calculado | Fonte |
|---|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` | `p0_c5.md:15` |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` | `p0_c5.md:15` |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` | `p0_c5.md:15` |

| Base ou delta | `a` | `b` | `c` | Sem classe | Total | Fonte |
|---|---:|---:|---:|---:|---:|---|
| c5 reproduzida | 319 | 59 | 1.167 | 2.799 | 4.344 | `app/docs/RELATO.md:684` |
| c8 recomposta | 720 | 79 | 1.456 | 2.089 | 4.344 | `app/docs/RELATO.md:719` |
| c10 recomposta | 739 | 145 | 1.460 | 2.000 | 4.344 | `app/docs/RELATO.md:748` |
| Delta c12 `escala/` | +68 | +139 | +51 | −258 | 0 | `p0_c5.md:25`, `app/escala/alimentacao.py:373` |
| Delta c12 `core/` | +37 | +43 | +96 | −176 | 0 | `p0_c5.md:27`, `app/core/busca.py:42` |
| **c12 reproduzida** | **844** | **327** | **1.607** | **1.566** | **4.344** | `p0_c5.md:25`, `p0_c5.md:27`, `app/docs/RELATO.md:748` |
| Delta c13 `chamados/` | +216 | +356 | +178 | −750 | 0 | `p0_c5.md:26`, manifesto abaixo |
| **c13 final** | **1.060** | **683** | **1.785** | **816** | **4.344** | `p0_c5.md:17`, `p0_c5.md:26`, manifesto abaixo |

As **258 coordenadas de 35 arquivos** de `escala/` e as **176 de 33 arquivos** de `core/` transcritas do manifesto c12 coincidiram com os respectivos conjuntos pendentes do nominal c5. Recompus a c10 com o delta **19/66/4** informado na c12 e o acumulado registrado no RELATO. A atribuição individual das três classes da c10 fica [nao verificado] nesta volta, pois o anexo nominal c10 integral não veio no dado. `p0_c5.md:25`, `p0_c5.md:27`, `app/docs/RELATO.md:748`

### 2. Divergência histórica de `ponto/`

**Valem 767 membros**, pelo manifesto nominal c5. A soma das **135 linhas da c8 colada neste pedido** é **390 `a`, 8 `b`, 280 `c` e 89 `?`**. Os 135 totais por arquivo batem com o nominal c5. As **89 coordenadas `?` são distintas, estão em 45 arquivos e pertencem ao saldo nominal**. Assim, a c8 literal também confirma o delta publicado. A origem da contagem histórica **386/8/291 + 89 = 774**, relatada na c12, fica [nao verificado]. **O acumulado da c12 continua em 844/327/1.607/1.566.** `p0_c5.md:23`, `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/ponto/calculador/periodo.py:370`

| Arquivo | Total histórico relatado na c12 | `a/b/c/?` na c8 colada | Total que vale | Linhas do nominal c5 |
|---|---:|---:|---:|---|
| `app/ponto/services/efeito_ausencia.py:28` | 2 | 1/0/0/0 | **1** | 28 |
| `app/ponto/services/entrada_sincronizada.py:19` | 2 | 1/0/0/0 | **1** | 19 |
| `app/ponto/services/gestao_he.py:69` | 5 | 3/0/0/0 | **3** | 69, 234, 397 |
| `app/ponto/services/passivo_s84.py:50` | 2 | 1/0/2/0 | **3** | 50, 62, 108 |
| `app/ponto/services/pautas_dos_deslogados.py:31` | 4 | 0/0/3/0 | **3** | 31, 39, 52 |
| `app/ponto/services/vigia_de_hora.py:34` | 4 | 2/0/0/1 | **3** | 34, 70, 128 |
| `app/ponto/utils.py:9` | 7 | 3/0/0/2 | **5** | 9, 71, 141, 222, 240 |

### 3. Manifesto das 750 decisões

Apliquei `a` a faces, composições e delegações de perguntas inventariadas, `b` a decisões com universo, resposta ou efeito próprio, e `c` a carga, formato, instrumentação e execução mecânica. Por exemplo, `models.py:601` recebe o prazo já decidido e persiste o valor, enquanto `models.py:541` decide se a urgência pode subir. A comparação com o texto integral das fichas c1–c3 fica [nao verificado]. `p0_c5.md:43`, `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:295`, `app/chamados/models.py:541`, `app/chamados/models.py:601`

| Recorte em `app/chamados/` | `a` | `b` | `c` | Membros | Âncora |
|---|---:|---:|---:|---:|---|
| Raiz e catálogo, exceto views | 90 | 96 | 47 | 233 | `app/chamados/juizes.py:241` |
| Views e tags | 24 | 26 | 18 | 68 | `app/chamados/views.py:30`, `app/chamados/templatetags/chamados_tags.py:35` |
| `services/` | 83 | 195 | 85 | 363 | `app/chamados/services/abertura.py:19` |
| `management/commands/` | 19 | 39 | 28 | 86 | `app/chamados/management/commands/arquivar_competencia_encerrada.py:90` |
| **Total** | **216** | **356** | **178** | **750** | `p0_c5.md:26` |

Cada linha abaixo traz as coordenadas de `a | b | c` sob `app/chamados/`. `S/` expande para `services/`, `M/` para `management/commands/`, e todos os nomes têm sufixo `.py`. A união contém **750 coordenadas distintas**, exatamente as do saldo nominal c5. O controle do conjunto, SHA-256 de `caminho:linha\n` em ordem lexicográfica com caminho relativo a `app/`, deu `9130cfc0639a31463e0db6664c1d0e6bef1c00cc30c7efdc7617013573754723` nos dois lados. `p0_c5.md:17`, `p0_c5.md:26`, `app/core/medida_turno_do_par.py:231`

```text
arquivo                               a | b | c
canal                                 -|53|23
catalogo/modulos                      -|253,268,275,281|208,287,306,312
catalogo/motivos                      -|-|59
catalogo/natureza                     -|36,41|-
classificador                         -|268|-
data_evento                           16|-|7
detector_anomalias                    -|19,126|-
juizes                                256,290,294,346,520,584,600,645,1501,1704,1709,1715,1876,2066,2114,2165,2241,2313,2746|241,308,367,437,1030,1939,1947,1962,1983,2038,2097,2220,2264,2371,2419,2502,2694|359,1532
models                                141,356,376,669,686,692,727,731,784,840,867,1100,1121,1170,1185,1311,1319,1771,1788,2019,2088,2192,2355,3563,3584,3937,3948,3978,3987,4004,4771,4832,4945,4972,4999,5041,5060,5227|401,437,487,516,535,541,622,876,1050,1385,1429,1535,1603,2182,2343,2374,2561,2600,2621,2629,2652,2743,3222,3256,3271,3301,3350,3650,3779,3815,3825,3896,3962,4178,4200,4227,4777,4789,4846,4880,4911,4964,4988,5015,5052,5118,5176,5207|214,503,601,646,762,1114,1222,1258,1291,2167,2510,2543,2769,3146,3176,3847,3872,4751,5103,5200,5249
push_utils                            -|89|12,114 [nao verificado]
reconciliador                         83,162,182,239,341,607,678,796,827,904,940,1149,1310,1696,1770,1815,1888,2000|118,440,949,1210,1245,1261,1315,1506,1543,1661,1864|313,431,1633
rejuncao                              50,98|66,119|114
rotulos                               -|32,36|41,50,77,108,114
signals                               20,57,94,127,154,242,287,301,343,368|196,267|78,187
veredito_lavrado                      107,263|119,151,213|95,163,166,240
views                                 141,356,660,870,962,1288|37,43,71,213,271,1009,1042,1186,1229,1317,1377,1514|30,49,58,64,312,344,374,560,603,722,772,883,1129,1140,1160,1167,1401,1483
views_arquivar                        24|52,93,153,185|-
views_cobrar                          250,292,326,356,375,396|24,61,145|-
views_disputa_admin                   63|38|-
views_regularizacao                   19,188|42,60,74,137,154|-
templatetags/chamados_extras          15,37,50|6|-
templatetags/chamados_tags            35,280,287,294,301|-|-
S/abertura                            -|19,122|-
S/acoes_chamado                       -|21,84,127,171,251,292|244,337
S/acoes_disputa                       204,217|105,124,185,242,311,359|77
S/adesao                              27|46|14
S/arquivo                             -|141,177|-
S/aviso_pendencia                     -|-|12
S/becos                               21|25,38,80|-
S/celula_carimbada                     -|74|31,115
S/cobranca                            75|98,140,221|51,122,199,261
S/cobrar_dia                          -|16|-
S/competencia_trancada                188|66,241,264,305|54,335
S/contexto                            -|-|55,62,82,108,131
S/declaracao_texto                    76,217,280,339|87,151,177,190,232,259,308,455,510,523,622,669|29,583
S/desenlace                           -|44|36
S/desvio_escala                       -|38|21,93,100
S/disputa_emissao                     45,648,804,930,2006|97,166,257,300,483,705,736,823,837,864,901,959,1007,1041,1316,1399,1439,1471,1632,1724,1772,1815,1930,2050,2071,2079|144,148,1870,1882,1917
S/explicador                          151|47,96|-
S/fabrica_da_celula                   87,160,178,288,354|35,52,223,234,251,268|308,339
S/fecho_runtime                       146|95|-
S/feriado_reavaliar                    44|24,69|15
S/fila                                53|-|49,78,88,145
S/fila_por_causa                      -|139,214,295,304,349|120,278,389
S/fio                                 40,160,225,239,254,680,1468,1580,1586,1733,1822,1925,1942,1972,2004,2059,2115,2440|97,136,184,351,361,379,388,399,404,1019,1268,1309,1385,1448,1554,1568,1592,1670,1848,2080,2096,2132,2206,2232,2308,2448,2576|259,297,447,694,742,1089,2566
S/janela_colab                        40|49|-
S/limbo_folgas                        226|19,58,74,161,173,214,250,298|49
S/materializacao                      60,175,781,792,928,1402,1867,2311|96,140,186,266,389,422,490,542,629,755,767,823,900,998,1010,1044,1086,1217,1253,1366,1420,1449,1737,1804,2014,2302,2419|298,313,524,563,609,743,1282,1720,1994
S/na_fila                             10|-|-
S/nota                                -|75|68
S/ordem_perguntas                     -|-|1
S/painel                              -|158|96,198
S/passivo_validado                    104,122|306,465,487,545|83,87,138,158,256,288,531,634
S/pergunta_no_app                     45,254|106,199,274|121,155,221
S/proposta_no_fio                     96,124,158|59|36
S/raiox                               51|10,65,75,166,177|-
S/regularizacao_ext                   234|265,313,343|335
S/relavra_via                         82|171|-
S/resposta_tardia                     -|31|18
S/silencio_isentos                    34,52|20|-
S/sla                                 33,56|17,42,48|-
S/solicitacoes_no_app                  -|13|-
S/tarefa_do_dia                       82,97,112,119,136,624,983,1137,1146,1193|960,997,1162,1201|1099
S/texto                               -|-|21
S/universo_bug_par                    -|33|12
S/validacao                           195,210,219,663,1295|249,347,421,448,515,520,937,983,1066|238,1119
S/verbos                              30|188,242,277,303|25,149,162,180
S/vinculos                            -|81,93,121,139|73,105
M/arquivar_competencia_encerrada       148,178|90,166|-
M/arquivar_prescritos                  -|37|-
M/arquivar_sem_dia_irrecuperavel        -|43|-
M/backfill_decisoes_pergunta           138,486,528|121,175,193,389|44,95,108,442,466
M/backfill_fio_morto_e4b               79,150,186,407|85,140,202,241,288,343,365|59,129,322
M/bug_par_103                         -|37,130|143,154,160
M/consumir_eventos_celula              -|-|17,25
M/curar_perguntas_em_limbo             -|26,43|-
M/dedup_perguntas_fato                 49|-|-
M/disparar_perguntas_competencia        -|-|25,39,77,147
M/encerrar_perguntas_com_fato          -|27|-
M/encerrar_por_competencia_trancada     19|-|-
M/estoque_l130_instante_sem_texto       -|30,117|-
M/fechar_becos_disputa                 27|-|-
M/geofence_registrados_para_analise     -|18|-
M/lavrar_furo_sem_canal                29|-|-
M/lavrar_perguntas_stale               -|50|-
M/marcar_corte_sla                     -|15|-
M/materializar_passivo_validado        201|189|67,144,154,172,227,305
M/migrar_data_evento_dia_do_turno       83,477|66,95,130,196,286,315,384|305,369,470
M/nomear_marco_por_lampada             -|41|-
M/perguntar_chamados_sem_pergunta      19|-|-
M/reatar_beco_folga_ao_limbo           -|46|36
M/reconciliar_chamados                 -|-|46
M/relavrar_via_i6                     82|44|-
M/retratar_chamados_lei_cala           -|26|-
M/silenciar_chamados_isentos           31|-|-
M/validar_classe_a                    -|30,55|-
```

### 4. Fichas das `b` e leitores financeiros

As fichas cobrem as **356 faces `b`**. Cada coordenada do juiz aponta para a definição. `J` = `app/core/juizes.py`, `E` = `app/folha/export.py`, `V` = `app/chamados/views.py`, `P` = `app/chamados/models.py` e `Q` = `app/chamados/juizes.py`. Caminhos de chamados sem prefixo partem de `app/chamados/`. Caminhos de outros módulos partem de `app/`. `:linha` retoma o arquivo do juiz da ficha quando usado sozinho. A coluna **JUIZES?** indica **sem destino exato** para todas as novas `b` e cita a autoridade vizinha quando identificada. `NV` = `[nao verificado]`. As camadas seguem o aval. A coluna de leitura indica as camadas observadas e explicita leitura direta quando relevante. O tamanho é de sítios estáticos, rotas ou despachos indicados. `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:190`, `app/docs/MAPA.md:75`, `app/docs/MAPA.md:79`

Dois percursos comuns às fichas financeiras aparecem abreviados nas tabelas. **Plantio** chama o escritor de batida e solicita recálculo. **Retenção** lê o veredito lavrado, que pode mudar pelo julgamento disparado no sinal do chamado. O caminho concreto de cada ficha passa pelos sítios nela citados. `app/chamados/services/materializacao.py:1630`, `app/chamados/services/materializacao.py:1748`, `app/ponto/registro_batida.py:216`, `app/ponto/registro_batida.py:249`, `app/chamados/signals.py:228`, `app/chamados/signals.py:230`, `app/folha/export.py:1424`

#### Raiz e catálogo

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|---|---|---|
| R01 | Que pergunta muda tem resposta no fio da mesma pessoa e dia? | Chamado | 3 | `canal.py:53` | `J:300,315` | C0–2, nota, dia canônico e pergunta sem resposta `:61–73` | NV | NV | NV | NV |
| R02 | Que módulo é de cadastro e fica fora da tranca? | Chamado/folha | 1 | `catalogo/modulos.py:253,268` | `J:308,314` | C0, dono dos dois catálogos e atos do DP `:259,272` | `P:1108`, `S/competencia_trancada.py:113` | `S/fila_por_causa.py:270` | Sim, seleção da tranca e renascimento `P:1076` | 2 chamadas por face |
| R03 | Que módulo cala a cobrança do isento? | Isenção | 1 | `catalogo/modulos.py:275` | `J:310` | C0, lista de módulos `:277` | `reconciliador.py:1038` | `ponto/management/commands/detectar_intervalo_ausente.py:151` | Sim, guarda de reemissão | 2 sítios |
| R04 | Que tipos cada porta humana pode abrir? | Chamado | 1 | `catalogo/modulos.py:281` | `J:302` | C0, autorização declarada por porta `:283` | NV | NV | NV | NV |
| R05 | Que módulo é acionável e de quem fica a pendência? | Chamado | 1/2 | `catalogo/natureza.py:36,41` | `J:295,313` | C0–2, auditoria, validação, resposta e cadastro `:38–54` | `P:1118` na face de nascimento | `:44` | Sim na face que separa emitir de registrar. Efeito do dono publicado NV | 2 sítios na primeira face |
| R06 | Que área e categoria vencem na classificação do texto? | Chamado | 2 | `classificador.py:268` | — | C0 direto, módulo, palavras e pontuação `:277–309` | NV | NV | NV | NV |
| R07 | Que anomalias alimentam disputa e que desvio é grave, leve ou informativo? | Batida | 2 | `detector_anomalias.py:19,126` | `J:192,216,302` | C0–2, vínculo, posto, turno, folga, marcos e 15/30 min `:63,101,166,225,239,245` | `api/views.py:441,711,776`, `api/views_core.py:425,700,768` | Ramo leve em `api/views.py:727` | Sim, no ramo que abre disputa e alcança julgamento/retenção | 2 sítios por face |
| R08 | Quem recebe o push de supervisão? | Push | 1 | `push_utils.py:89` | — | C0, setor ativo, grupo e empresa opcional `:98–111` | — | — | Não, envio de aviso | 1 despacho no corpo | [nao verificado]
| R09 | Que chamado ou pergunta pode religar a célula do fato? | Célula | 2/3 | `rejuncao.py:66,119` | `J:299,300` | C0–2, escopo dia, vínculo, marco aceso, alcance e C6 `:78–95,130–152` | `:103`, `reconciliador.py:1669,1670`, `S/fio.py:1100` | `S/vinculos.py:93` | Sim, célula consumida no julgamento e na retenção | 3 sítios citados |
| R10 | Que módulo representa uma solicitação humana? | Chamado | 1 | `rotulos.py:32,36` | — | C0, dois módulos `:26,33,38` | NV | NV | Efeito dos usos além do rótulo NV | NV |
| R11 | Que gravação aciona julgamento ou acorda a célula? | Célula | 3 | `signals.py:196,267` | `J:299,300,315` | C0–2, mudança de status, data, lastro, campos e origem da gravação `:197–230,268–275` | `:195,266`, `ponto/portas/celula.py:1072`, `P:3892` | `P:5172` acorda pela porta de atos | Sim, julgamento e retenção `E:1424` | 2 receptores |
| R12 | Quando vence a lavra e que fato posterior a torna obsoleta? | Disputa | 2/3 | `veredito_lavrado.py:119,151,213` | `J:300,313` | C0–3, janela, relógio, batida, célula e mudança posterior `:140–148,177–209,224–233` | `:283`, `S/tarefa_do_dia.py:483,485`, `S/raiox.py:38` | `Q:645`, `M/backfill_veredito_lavrado.py:111` | Sim, seleção de relavra ou materialização `S/tarefa_do_dia.py:182–190` | ≥2/3/2 por face |
| R13 | Qual batida existente ocupa a janela do plantio? | Batida | 2 | `Q:241` | `J:216,1221` | C0/C1, pessoa, tipo, tolerância e primeira por horário `Q:245–253` | `Q:909`, `S/materializacao.py:233,245,1000,1004` | `S/carga_pergunta_viva.py:169` | Sim, evita novo plantio | 6 sítios citados |
| R14 | Em qual dia civil cai a hora respondida no noturno? | Turno | 2 | `Q:308` | `J:216,223` | C0–2, marcos e envelope de 90 min `Q:324–343` | `S/materializacao.py:723`, `ponto/services/veredito_celula.py:344,345` | `M/medir_passivo_slot_celula.py:47` | Sim, data da batida | 3 sítios |
| R15 | Qual slot ou impedimento vale e quando a saída fechada testemunha o fato? | Disputa | 2 | `Q:367,437` | `J:216,300` | C0–2, resposta vigente no horizonte, tipo, slot e turno `Q:369–434,437` | `Q:832,915`, `S/carga_pergunta_viva.py:115`, `S/validacao.py:1330` | `S/explicador.py:51` | Sim, seleção de materialização e validade da pergunta | ≥4 e 1 |
| R16 | O próprio marco da pergunta está aceso? | Célula | 2 | `Q:1030` | `J:190,300` | C0–2, motivo, DNA, tipo e luz da ata `Q:1030` | `Q:848,1515,1624,1641`, `P:1580`, `reconciliador.py:1287`, `rejuncao.py:146`, `S/materializacao.py:279` | `M/encerrar_perguntas_com_fato.py:44` | Sim, prova de fato para carimbo e retenção | 9 sítios |
| R17 | Quais respostas da disputa podem voltar a pendente? | Disputa | 2 | `Q:1939` | `J:300,315` | C0–2, respondida e viva ou sem lastro `Q:1942–1944` | `P:2702,2726`, `S/acoes_disputa.py:117` | `templatetags/chamados_tags.py:248`, `templates/chamados/partials/modal_fio.html:405` | Sim, universo da reabertura | 4 sítios citados |
| R18 | Que respostas vivas entram na fila global de validação? | Disputa | 2 | `Q:1947` | `J:300,315` | C0–2, texto, validade e ordem por instante/PK `Q:1949–1958` | `S/validacao.py:1384`, `api/views_mensageria.py:541` | NV | Sim, insumo da validação em lote | 2 sítios |
| R19 | O texto declara hora e que via o fato sustenta? | Disputa | 2 | `Q:1962,1983` | `J:300,315` | C0–2, escape, adesão, ausência e fim de turno `Q:1977–1980,2011–2035` | `S/materializacao.py:1141`, `S/validacao.py:204`, `S/disputa_emissao.py:2186,2248` | `S/relavra_via.py:97,103` | Sim, via e carimbo | ≥3 por face |
| R20 | Que distância torna resposta implausível e qual classe de validação resulta? | Disputa | 2 | `Q:2038,2097,2220` | `J:315`, NC4 | C0–2,

[truncado em 20000 de 77353 caracteres]

## 06/12 22:13 · sessao ff4e1fd9cb16 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

Cura entregue na cópia. O selo sem mutação saiu com `rc=0`. Os 13 mutantes anteriores e os dois defeitos da c5 saíram com `rc=1` pelo motivo esperado. As duas mudanças cosméticas saíram com `rc=0`. [Relatório e saídas da rodada](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:38)

O selo chama o `render()` integral. Quando a duração da sombra provoca `CronNaoCabe`, repete a chamada com 60 s sintéticos em memória e restaura o mapa de durações ao final. [Implementação](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:38)

A retirada isolada de cada regra reproduziu o resultado indevido da base:

- Trocar `shlex` por `split()` deixou passar `alarme_sem_"fatia".sh`. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:87)
- Entregar ao produtor só a entrada da sessão escondeu o defeito de `CRONS[:1]`. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:75)
- Descartar só a primeira linha do cabeçalho fez o segundo comentário falhar. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:77)
- Comparar a linha literal fez o espaço extra antes do runner falhar. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:91)

`bash -n` e Ruff `0.17.4` passaram. Ruff `0.16.4`, fixado nas dependências, [nao verificado]. A certificação fica com Code e Opus. [Verificações locais](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:144) · [Próximo passo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:1)

## 06/12 22:07 · sessao 5a601165b593 · PAR-PELO-TURNO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 06/12 22:05 · sessao 62889cf761e7 · - · - · origem=Ronald (tmux)

Reproduzi os três SHA-256 da c5 em memória com `python3 -B -` por stdin. Os 796 arquivos deram 4.344 chaves únicas e a partição c5 `319 a / 59 b / 1.167 c / 2.799 sem classe`. A igualdade dos manifestos de `escala/` e `core/` confirmou as 434 decisões nominais da c12. O acumulado anterior à c13 permanece `844 a / 327 b / 1.607 c / 1.566 sem classe`. A identidade Git da cópia fica [nao verificado]. `p0_c5.md:15`, `p0_c5.md:17`, `p0_c5.md:25`, `p0_c5.md:27`, `app/docs/RELATO.md:748`

Recontrei as 135 linhas do quadro literal da c8. Elas dão `390 a / 8 b / 280 c / 89 sem classe = 767`. Os totais por arquivo coincidem com o nominal c5 e as 89 coordenadas pendentes são distintas e pertencem ao nominal. Nos sete arquivos, os valores válidos são 1, 1, 3, 3, 3, 3 e 5, respectivamente. A origem da soma histórica 774 fica [nao verificado]. `p0_c5.md:23`, `app/ponto/services/efeito_ausencia.py:28`, `app/ponto/services/entrada_sincronizada.py:19`, `app/ponto/services/gestao_he.py:69`, `app/ponto/services/passivo_s84.py:50`, `app/ponto/services/pautas_dos_deslogados.py:31`, `app/ponto/services/vigia_de_hora.py:34`, `app/ponto/utils.py:9`

O nominal de `chamados/` contém 750 chaves em 96 arquivos. A partição de trabalho foi raiz e catálogo 233, comandos 86, serviços 363, templatetags 9 e views 59. Encaminhei ao agente principal as coordenadas e as fichas solicitadas, com leitores confirmados e limites de cobertura. `p0_c5.md:26`, `app/chamados/signals.py:195`, `app/chamados/signals.py:266`, `app/chamados/services/tarefa_do_dia.py:482`

## 06/12 22:05 · sessao cc3e0fa73c69 · - · - · origem=Ronald (tmux)

Fechei 154 chaves do manifesto nominal da c5 em 36 arquivos de `app/chamados/`, com **43 a, 65 b e 46 c**. As views e tags somam **24 a, 26 b e 18 c**. Os comandos somam **19 a, 39 b e 28 c**. Entreguei ao coordenador o manifesto por linha e as 42 fichas agrupadas das funções `b`, com leitores estáticos nos caminhos financeiros confirmados. Uso em produção [nao verificado]. `p0_c5.md:17`, `p0_c5.md:26`, `app/chamados/urls.py:9`, `app/chamados/management/commands/disparar_perguntas_competencia.py:130`

## 06/12 22:05 · sessao 560187fdea77 · - · - · origem=Ronald (tmux)

`app/chamados/services/` fechou **363 candidatos em 46 arquivos**, com **83 a, 195 b, 85 c e zero sem classe**. Comparei as coordenadas com o manifesto nominal c5 reproduzido. O manifesto e as fichas das 195 faces `b` foram enviados em cinco blocos. `p0_c5.md:26`, `app/chamados/services/abertura.py:19`, `app/chamados/services/vinculos.py:139`

Os leitores com caminho financeiro têm cobertura estática parcial. As cadeias incluem plantio e recálculo de batida, regeneração após alteração de escala, retenção por veredito de célula e reparo de competência entregue. Chamadas dinâmicas adicionais, clientes externos, ramo efetivo, frequência e efeito em minutos ou reais ficam [nao verificado]. `app/chamados/services/materializacao.py:1630`, `app/ponto/registro_batida.py:216`, `app/ponto/registro_batida.py:249`, `app/colaboradores/services/vinculo.py:1046`, `app/folha/export.py:1424`, `app/chamados/services/passivo_validado.py:509`

## 06/12 22:04 · sessao 2c0d7c6a65a7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

C.5 implementada na cópia, com o diff sem commit. O caso #13 no corte 25 agora recusa no lote e no escritor avulso, com zero chamadas à REGEN. A grade preserva a fase com marcas reservadas, a reconciliação compara instantes com fuso e o escritor grava a batida de chão dentro da janela de S148. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5) [nao verificado]

Os testes focados passaram, os cinco mutantes foram derrubados e o Ruff passou nos 20 arquivos Python tocados. [RED-CERTO e testes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:7) [nao verificado]

**Bloqueio restante.** `api/tests` registrou `Ran 107 tests` e `FAILED (errors=88)` por dependências de importação ausentes. HTTP e ORM seguem [nao verificado]. A certificação fica com o Code e o opus verificador. [Resultado da suíte](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:20) [nao verificado]

## 06/12 22:04 · sessao bd5d56489cd1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar os verdes indevidos e aceitar mudanças cosméticas no render | onde: bin/tests/test_alarme_vigia_a_sessao.sh:55

**1. Os dois bloqueios da c3 foram curados.** `ramo_negado` (`! true && …`) deu `rc=1` por alarme ausente. `antiga_source` (`source …/bin/alarme_sem_fatia.sh`) deu `rc=1` por chamada antiga. `bin/tests/fixture_alarme_crons.py:30` `bin/tests/fixture_alarme_crons.py:31` `bin/tests/test_alarme_vigia_a_sessao.sh:68` `bin/tests/test_alarme_vigia_a_sessao.sh:74`

**2. A matriz passou, mas há verdes indevidos.** Repeti o selo na cópia. Com o `crons.py` sem mutação, deu `rc=0`. Os 13 mutantes deram `rc=1`, sete por alarme ausente e seis por chamada antiga. O selo chama o `render()` da fonte com uma entrada por vez. Na cópia, o `render()` integral levantou `CronNaoCabe` para `sombra.sh` (`03:56` antes do piso `04:05`). A identidade da árvore completa com o hash informado, o `main` publicado e o crontab instalado ficam [nao verificado]. `bin/tests/fixture_alarme_crons.py:21` `bin/tests/test_alarme_vigia_a_sessao.sh:59` `bin/tests/test_alarme_vigia_a_sessao.sh:78` `app/config/crons.py:271` `app/config/crons.py:350`

- **Chamada antiga sobrevive.** Logo após `app/config/crons.py:312`, acrescentei em memória `RAW('0 * * * *', 'bash ' + HOME + '/bin/alarme_sem_"fatia".sh', '/dev/null', estagio='alerta'),`. O selo deu `rc=0`: o texto bruto passa pelo filtro porque as aspas interrompem o nome procurado. Confirmei com um marcador que o Bash recompõe o caminho `bin/alarme_sem_fatia.sh` como argumento de `bash`. A execução do alarme antigo fica [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:54` `app/config/crons.py:1546` `bin/cron_run.sh:11`
- **A sessão some do crontab.** Troquei em memória `for e in CRONS:` por `for e in CRONS[:1]:` em `app/config/crons.py:1931`. O selo deu `rc=0`, pois a sessão é a primeira entrada do recorte que ele monta. Com a lista inteira, o mesmo mutante emitiu apenas o backup. `app/config/crons.py:282` `app/config/crons.py:311` `bin/tests/test_alarme_vigia_a_sessao.sh:59`

**3. A folga zero gera falso vermelho.** Acrescentei uma segunda linha de comentário ao cabeçalho de `render()`. As linhas ativas ficaram idênticas e o selo deu `rc=1` por alarme ausente, pois descarta só a primeira linha do cabeçalho. Um espaço extra entre o horário e o runner também deu `rc=1`. Para comparar os renders integrais nessa sondagem, ajustei somente em memória as durações de `sombra.sh` e `noturno.py`. Pela LEI-AKITA, chamar o produtor real atende à leitura da fonte. Exigir a grafia inteira só se justifica se ela fizer parte do contrato. O contrato que o selo anuncia é a chamada do alarme da sessão e a ausência da chamada antiga. Para esse contrato, o falso vermelho é um bloqueio. `app/config/crons.py:1934` `app/config/crons.py:2009` `bin/crons.sh:29` `bin/tests/test_alarme_vigia_a_sessao.sh:45` `bin/tests/test_alarme_vigia_a_sessao.sh:61` `bin/tests/test_alarme_vigia_a_sessao.sh:74` `CLAUDE.md:14`

**4. Os dois chamadores seguem iguais.** A suíte de impacto usa o glob `test_*.sh` da candidata e executa cada selo com `bash` sob `timeout`. A régua usa o mesmo glob e chama `bash` quando chega ao laço. Um carimbo verde coincidente pode fazê-la sair antes. A execução integral dos dois chamadores fica [nao verificado]. `bin/suite_impacto_host.sh:7` `bin/suite_impacto_host.sh:13` `bin/regua.sh:84` `bin/regua.sh:138` `bin/regua.sh:140`

## 06/12 21:55 · sessao 21a903168ad5 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Implementei as cinco correções da c11. O [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:1) traz a LEI-AKITA e os resultados antes e depois. Os nove testes novos produziram 18 falhas de asserção nos blobs c10. Na c11, passaram 33 testes focados e 184 no recorte ampliado, sem banco. [Registro da execução](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:3) [nao verificado]

**Mutantes executados em memória**

- **B1.** Colapsar as ocorrências de `S07:00` na grade, copiar a primeira luz na lavra ou aceitar a pausa como saída voltou a quebrar a prova da ponta. [Testes B1](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:202) [nao verificado]
- **B2.** Omitir a origem no nascimento, voltar a inferi-la pela FK ou descartá-la na projeção quebrou a emissão, a prova após `SET_NULL` simulado ou a rejunção. [Testes B2](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:513) [nao verificado]
- **B3.** Omitir a releitura sob trava voltou a carimbar a ata entregue. Retirar o adiamento do signal ou inverter a ordem das travas na regeneração quebrou os testes de ordem. [Teste da ata entregue](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67) · [Teste da regeneração](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_e4b_c5_sem_banco.py:1462) [nao verificado]
- **B4.** Restaurar o inventário c10 escondeu `S16:00` e devolveu 1/1 no indicador. Restaurar a worklist c10 voltou a tratar a luz indefinida como dia completo. [Testes B4](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:403) [nao verificado]
- **B5.** Exigir tipo nominal em toda leitura derrubou **419 para 359 minutos** e reteve o furo só de pausa. Remover a guarda do sem par lavrado liberou a ponta aberta. Na c11, só a pausa libera e a ponta aberta retém. O blob do motor permaneceu igual ao da base. [Testes B5](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:604) · [Registro do blob](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:13) [nao verificado]

A migração atribui `nominal` às linhas anteriores e ficou sem execução. Origem histórica de perguntas sem par, ORM, concorrência PostgreSQL, tetos de consultas e efeitos em competências reais ficam [nao verificado]. A certificação cabe ao Code e ao opus. [Limites da verificação](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:19)

## 06/12 21:53 · sessao e76fbcc7c7df · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

Entreguei a c4 em [app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:1). O selo exige a linha inteira de `render()`, com espaçamento literal. Qualquer RAW descomentado que mencione o alarme antigo gera `chamada antiga`. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:45)

Na cópia, o selo sem mutação e `bash -n` deram `rc=0`. Os oito mutantes anteriores mantiveram `rc=1`. Os cinco novos passaram de `rc=0` indevido na base para `rc=1` na c4. [Matriz](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:9) · [Saída completa](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:36)

- Ao substituir a linha renderizada pela linha esperada antes da comparação, `! true &&` e `| cat` voltaram a `rc=0`. [Mutante da forma canônica](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:29)
- Ao remover a marcação do RAW antigo, `source`, `eval` e `.` voltaram a `rc=0`. [Mutante da chamada antiga](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:30)

O ambiente recusou `ptrace`. Auditoria por chamadas de sistema, produção e certificação pelo Code e pelo opus [nao verificado]. [Condições da execução](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:34)

## 06/12 21:51 · sessao d5bfb7365794 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: c12 em chamados/ (750) | onde: app/docs/RELATO.md:719

## P0 · PIRAMIDE-DOS-JUIZES · recorte c11

**Fechei as 434 pendências do recorte.** Sobre a base c10 publicada, o acumulado passa a **844 a, 327 b, 1.607 c e 1.566 sem classe**. Os três SHA-256 bateram. A conferência encontrou uma divergência na tabela por arquivo da c8, detalhada abaixo. As 434 decisões desta volta foram verificadas contra o manifesto nominal da c5. `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/core/medida_turno_do_par.py:231`, `app/escala/alimentacao.py:373`, `app/core/busca.py:42`

O texto desta resposta é o `r.md`, entregue em modo somente leitura. A identidade Git da cópia com o hash informado fica [nao verificado].

### Reprodução da base

Executei o predicado e os manifestos da seção 5 da c4 e da extensão da c5 em memória, com `python3 -B -` por stdin. Usei `ARVORES` para o identificador raspado `[nome]`. A execução confirmou **796 Python e 4.344 chaves únicas** `(arquivo, linha, coluna AST, símbolo qualificado)`. `p0_c5.md:15`, `p0_c5.md:17`, `app/core/medida_turno_do_par.py:231`, `app/core/juizes.py:190`

| TSV | SHA-256 calculado, igual ao publicado | [nao verificado]
|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` · `p0_c5.md:15` |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` · `p0_c5.md:15` |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` · `p0_c5.md:15` |

**Divergência histórica.** A soma das 135 linhas de `ponto/` no anexo c8 dá **386 a, 8 b, 291 c e 89 pendentes**, total **774**. O manifesto c5 dá **767** pendentes nesse módulo. O delta publicado e usado no acumulado c8 é **390 a, 8 b e 280 c**, que, com os 89 pendentes, soma **767**. Em `folha/`, as 14 linhas do anexo fecham **11 a, 12 b e 9 c**, e cada total por arquivo bate com o manifesto. `p0_c5.md:23`, `p0_c5.md:24`, `app/docs/RELATO.md:684`, `app/docs/RELATO.md:719`

| Arquivo com diferença em `ponto/` | Total na linha do anexo c8 | Pendentes no nominal c5 |
|---|---:|---:|
| `app/ponto/services/efeito_ausencia.py:28` | 2 | 1 |
| `app/ponto/services/entrada_sincronizada.py:19` | 2 | 1 |
| `app/ponto/services/gestao_he.py:69` | 5 | 3 |
| `app/ponto/services/passivo_s84.py:50` | 2 | 3 |
| `app/ponto/services/pautas_dos_deslogados.py:31` | 4 | 3 |
| `app/ponto/services/vigia_de_hora.py:34` | 4 | 3 |
| `app/ponto/utils.py:9` | 7 | 5 |

Apliquei os **deltas agregados publicados** da c8 à c5 reproduzida. Para a c10, conferi as **89 coordenadas distintas** da tabela c8 contra o pendente c5 e confirmei que são exatamente as 89 decisões `19 a / 66 b / 4 c` do anexo c10. Assim, o **acumulado publicado** da c10 se recompõe por aritmética e pelas chaves dos 89. A distribuição nominal integral `a/b/c` da c8, diante da divergência acima, fica [nao verificado]. `p0_c5.md:23`, `p0_c5.md:24`, `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/ponto/calculador/periodo.py:370`, `app/ponto/views.py:1795`

### Acumulado e prova de cobertura

| Recorte | a | b | c | Sem classe | Total | Âncora |
|---|---:|---:|---:|---:|---:|---|
| c5 reproduzida | 319 | 59 | 1.167 | 2.799 | 4.344 | `app/docs/RELATO.md:684` |
| c8 com os deltas publicados | 720 | 79 | 1.456 | 2.089 | 4.344 | `app/docs/RELATO.md:719` |
| c10 com as 89 decisões conferidas | 739 | 145 | 1.460 | 2.000 | 4.344 | `app/docs/RELATO.md:748` |
| Delta `escala/` | +68 | +139 | +51 | −258 | 0 | `p0_c5.md:25`, manifesto abaixo |
| Delta `core/` | +37 | +43 | +96 | −176 | 0 | `p0_c5.md:27`, manifesto abaixo |
| **Acumulado desta volta** | **844** | **327** | **1.607** | **1.566** | **4.344** | `app/docs/RELATO.md:748`, manifesto abaixo |

O conjunto das decisões é igual ao dos pendentes nominais em `escala/` e `core/`, com uma decisão por chave em **35 + 33 arquivos**. `68 + 139 + 51 = 258`, `37 + 43 + 96 = 176` e `105 + 182 + 147 = 434`. A partição acumulada fecha **`844 + 327 + 1.607 + 1.566 = 4.344`**. `p0_c5.md:25`, `p0_c5.md:27`, `app/core/medida_turno_do_par.py:231`, `app/docs/RELATO.md:748`

| Módulo | Saldo | Fonte |
|---|---:|---|
| `chamados/` | **750** | `p0_c5.md:26`, `app/docs/RELATO.md:748` |
| `api/` | 148 | `p0_c5.md:29` |
| `colaboradores/` | 228 | `p0_c5.md:30` |
| `comunicados/` | 20 | `p0_c5.md:31` |
| `config/` | 22 | `p0_c5.md:32` |
| `ferias/` | 93 | `p0_c5.md:33` |
| `holerite/` | 100 | `p0_c5.md:34` |
| `inteligencia/` | 23 | `p0_c5.md:35` |
| `pautas/` | 55 | `p0_c5.md:36` |
| `relatorios/` | 113 | `p0_c5.md:37` |
| `tenants/` | 7 | `p0_c5.md:38` |
| `tools/` | 2 | `p0_c5.md:39` |
| Direto em `app/` | 5 | `p0_c5.md:40` |
| `escala/` | 0 | `p0_c5.md:25`, manifesto abaixo |
| `core/` | 0 | `p0_c5.md:27`, manifesto abaixo |
| `ponto/` | 0 | `app/docs/RELATO.md:748` |
| `folha/` | 0 | `p0_c5.md:24`, `app/docs/RELATO.md:719` |
| **Total** | **1.566** | `p0_c5.md:25` a `p0_c5.md:41`, `app/docs/RELATO.md:748` |

### Manifesto das 434 decisões

Usei `a` para faces e delegações de pergunta já inventariada, `b` para decisão própria com universo, resposta ou efeito distinto e `c` para carga, formato, instrumentação, consulta ou execução mecânica. Por exemplo, `feriado_vira_folga` ficou em `a` por ser insumo explícito do predicado F2, e `_num` ficou em `c` por aplicar a conversão e o padrão passado pelo chamador. A comparação com as linhas integrais de c1–c3 fica [nao verificado]. `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:321`, `app/ponto/precedencia.py:369`, `app/escala/models.py:1384`, `app/core/views_config.py:275`

As três colunas abaixo são as linhas de `a`, `b` e `c`, na ordem, sob o diretório indicado. `M/` abrevia `management/commands/` e `S/` abrevia `services/`. As linhas `b` também aparecem nas fichas, com **182 faces em 108 perguntas agrupadas**. `p0_c5.md:25`, `p0_c5.md:27`, `app/escala/alimentacao.py:373`, `app/core/busca.py:63`

```text
app/escala/                              a | b | c
alimentacao.py                           -|373|-
detector_proposta.py                     -|58,115,156|151
folgas.py                                238,387,422,444,578|6,18,43,59,83,94,179,251,263,318,364,491,520,611,620,654,694,714,777|124,145
M/ajustar_escalas_auto.py                -|31|-
M/corrigir_vinculo_vigencia.py            -|45|-
M/desfazer_corroboracao_regua.py          20|-|-
M/fechar_avisos_regua_na_lista.py         -|24|-
M/lavrar_foto_folgas.py                   90|59,101,144|-
M/propostas_de_escala.py                  -|27|-
models.py                                224,326,578,816,1146,1263,1384|233,243,262,281,347,667,707,806,905,1177,1252,1635|417,724,931
orfa_classe.py                            19,53|-|48
proposta_pdf.py                           27|-|-
regua_defesa.py                          36,329,348,445,557|16,118,246,291,398,462,501,506,591,602,623,637,644,650,680,700,733|113,425
S/agenda.py                              -|11|-
S/cadastro_realidade.py                  205,354,611,813,1180,1245,1270|139,269,500,643,736,886,907,1234|185,247,329,830,931
S/cadastro_tipo.py                       376|63,74,118,143,334,362|425
S/escala_auto.py                         -|61,72,76,163|47,51
S/escala_auto_executor.py                -|24,61,87,118,155|39,43,52
S/escala_certa.py                        49|19|-
S/fase_12x36.py                          113,245|27,54,117,151|-
S/fase_na_tela.py                        40,216|28,50,98,125,168|-
S/furos_diarios.py                       12,123,167|25,60,247|-
S/impacto_troca.py                       16|22|-
S/leitor_celula.py                       71|85|14,63,114,160
S/meio_periodo.py                        44|-|60,67,120
S/pausa.py                               52|29|20
S/propositor.py                          106,264,597,617|121,136,145,162,200,211,235,246,280,288,308,382,656,668,693,705,730|158,285,378,638,723
S/regua_na_lista.py                       -|-|22
S/semana_do_posto.py                      59,90,168|126,182|51,82,219
S/vinculos_inconsistentes.py              -|-|16
servico_jornada.py                       69,97,495,558|220,513|117,167,263
signals.py                               186|35,87,156|19
utils.py                                 27,111,216,502,511,552,932,1044,1212,1696,2225|173,437,477,694,851,1258,1389,1441,1709,2234,2338,2464|257,954,1024,1131,1490
views.py                                 259,471,479|159,379|14,144,319
views_plano_folgas.py                     -|134,181|115

app/core/                                a | b | c
busca.py                                 -|63,93,116|42,48,59,86,152,159,172,180,190,207
canal.py                                 -|19|33
cell.py                                  -|-|7
context_processors.py                    59,131|-|5,102,116,194
credenciais.py                           -|126|84,100,150,196
erros.py                                 -|-|33,58
ia_acoes.py                              -|66|-
intake.py                                -|191,219,280,315,327,359,389,411,451,475|213,348,365,376
intake_conversa.py                       -|29|34,55,62,70,90
live_cell.py                             -|-|18
M/alarme_arvore.py                        -|-|27
M/alarme_esteira.py                       -|-|26
M/cron_quebrado.py                        -|-|21
M/lavrar_badge_navbar.py                  -|-|23
M/lavrar_placar_situacional.py            -|-|41,63
M/replay_credenciais.py                   -|-|46
M/semear_aplicacao_convencao.py           48|-|-
media_protegida.py                       -|-|7
middleware.py                            -|-|24,76,111,131,165,207,253,291
models.py                                -|76|-
placar_leitura.py                        -|-|28,37
respostas.py                             51|-|38,73,115,173
S/crons_quebrados.py                      -|-|24,51,57,76
S/painel_op.py                           27,38,142,313|-|-
signals.py                               29|-|15,47,73
templatetags/hasner_filters.py            -|-|164,181
utils.py                                 -|-|45,67
validacao.py                             -|-|36,46,62
views.py                                 42,118,277,339,476,625,753,1046,1077,1106,1123,1153,1264|-|79,89,447,532,537,564,593,690,903,932,958,972,1222
views_config.py                          156,390|41,127,261|185,275
views_ia.py                              154,172,598,680,721,766,801,846,936,957,983,1009|97,103,124,231,250,270,287,308,342,433,497,528,574,652,871|32,45,64,191,226,382,399,419
views_quadro.py                          -|-|13
views_usuarios.py                        309|44,70,191,239,262,324,356|93,139,148,217
```

### Fichas das novas `b`

Os caminhos começam em `app/`. Nas fichas `ES`, `S/` e `M/` partem de `escala/`. `J` é `core/juizes.py`. Na coluna **JUIZES?**, `—` indica ausência de entrada própria pelo destino exato. A referência ao lado indica juiz ou pergunta vizinha. `NV` significa **[nao verificado]**. O tamanho conta sítios confirmados ou indica rotas, comandos e sinais quando esse é o despacho. As cadeias nas fichas com dinheiro **Sim** são os leitores confirmados no recorte estático. `app/core/juizes.py:190`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:79`

#### Escala · modelos, grade e atos

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|---|---|---|
| ES01 | Quais dias previstos entram no motor do espelho? | Escala | C2 | `escala/alimentacao.py:373` | — · `J:192,1341` | C0–2, união das fatias com piso e exclusão de suprimidos `:400–411` | `ponto/services/espelho.py:1106,1152` → `ponto/motor_calculo_v2.py:2891,3771` | `ponto/services/fechamento.py:940,951` | Sim, conferência `ponto/services/espelho.py:1234` | 1 operacional e 3 no diff |
| ES02 | Quando o cadastro declara pausa fixa ou suprime seus marcos? | Escala | C1 | `escala/models.py:233,243` | — · `J:223` | C0, par completo e supressão pelo modo duração `:236–250` | `escala/models.py:306,335,791`, `ponto/management/commands/gerar_celulas.py:111` | Rótulo `escala/models.py:554`, leituras `escala/utils.py:284,1485,1766,2185` | Sim, DNA e regeneração `S/cadastro_tipo.py:325,353` | 1 e ≥6 por face |
| ES03 | Quais pares de pausa o template e o dia declaram? | Escala | C2 | `escala/models.py:262,281,1177` | — · `J:223` | C0/C1, par completo, override e prioridade do DNA `:275–279,304–308,1200–1219` | `escala/utils.py:271,736,1738,2432`, `ponto/services/cartorio.py:2105`, `ponto/juiz_batida.py:132` | Primeira pausa `escala/models.py:1174` → `ponto/turnos.py:777`; HTML `templates/escala/wizard_tipo_escala.html:104,105` | Sim, previsto líquido `escala/utils.py:2446–2461` | ≥8 sítios |
| ES04 | Quais combinações de hierarquia, ciclo e base são válidas? | Escala | C2 | `escala/models.py:347` | — · `J:226,230` | C0/C1, coerência entre base, cruzamento e pai `:358–384` | `escala/models.py:798` → `S/cadastro_tipo.py:309,325,353` | Seleção do motor `ponto/motor_calculo_v2.py:3928` | Sim, guarda de alteração do template | 1 despacho `full_clean`, 1 entrada wizard |
| ES05 | Qual mapa de horários por dia da semana pode ser gravado? | Escala | C1 | `escala/models.py:667` | — · `J:223` | C0, chave de 0 a 6, entrada/saída, par de intervalo e piso `:674–705` | `escala/models.py:351,798`, `S/cadastro_tipo.py:309,325,353` | Formulário `templates/escala/wizard_tipo_escala.html:20,481` | Sim, guarda da escrita com regeneração | 1 chamada e 1 HTML |
| ES06 | Quando a falta da lista de dias invalida o ciclo semanal? | Escala | C1 | `escala/models.py:707` | — · `J:192` | C0, ciclo semanal exige dias `:712` | `escala/models.py:350,798` → `S/cadastro_tipo.py:309,325,353` | Fallback de leitura `escala/models.py:816`, campo `templates/escala/wizard_tipo_escala.html:21` | Sim, guarda da escrita | 1 chamada e 1 HTML |
| ES07 | De qual nível se herda o valor efetivo de um campo? | Escala | C1 | `escala/models.py:806` | — | C0, vazio, zero ou `None` sobem ao pai `:811–814` | Autorreferência `escala/models.py:814` | NV | NV | 1 autorreferência, externo NV |
| ES08 | Com que flag de trabalho em feriado nasce o vínculo? | Feriado | C1 | `escala/models.py:905` | — · `J:196,322` | C0/C1, cargo administrativo, posto explícito e padrão comercial `:919–928` | `colaboradores/services/vinculo.py:298`, `colaboradores/services/feriado_do_posto.py:203`, `colaboradores/management/commands/sincronizar_feriado_admin.py:62` | Leitura do dia `escala/models.py:1380` | Sim, regime da rubrica `ponto/calculador/regras.py:430` | 3/3 diretos |
| ES09 | Quando a folga 6×1 está indefinida no mês? | Folga | C1 | `escala/models.py:1252` | — · `J:192,212` | C0, 6×1 sem folga fixa nem foto `:1257–1261` | `escala/folgas.py:248,257`, `ponto/supra_juiz.py:214`, `ponto/management/commands/detectar_ausencias.py:145,188,659,750`, `chamados/services/limbo_folgas.py:200,322` | Diagnóstico `escala/regua_defesa.py:145,176` | Sim, julgamento/relavra e retenção `ponto/portas/celula.py:396`, `folha/export.py:1424` | ≥9 sítios |
| ES10 | Qual veredito vence entre os códigos da célula? | Célula | C2 | `escala/models.py:1635` | — · `J:207` | C1/C2, precedência de vocabulário, vazio concorde `:1637–1643` | `ponto/portas/celula.py:1147`, `ponto/services/cartorio.py:1384` | Veredito explícito no ramo `ponto/portas/celula.py:1147` | Sim, lavra → retenção `ponto/portas/celula.py:1258`, `folha/export.py:1424` | 2/2 |
| ES11 | Quando turno noturno completo afasta furo no dia civil? | Turno | C2 | `escala/servico_jornada.py:220` | — · `J:200,216,226,251` | C0/C1, previsão cruzada, fechamento e dia inicial ou seguinte `:236–260` | `escala/servico_jornada.py:364,566` → `ponto/services/triagem_batida.py:669,741–748` | `api/views.py:389`, `api/views_core.py:373` | Sim, indireto pelo crivo da disputa e retenção `chamados/services/disputa_emissao.py:288,820`, `chamados/signals.py:228`, `folha/export.py:1424` | 1/1 direto |
| ES12 | Que procedência o saldo E/S e a escala dão à disputa? | Chamado | C2 | `escala/servico_jornada.py:513` | — · `J:192,216` | C0/C1, saldo do tipo gravado e fallback trabalho/folga/ambiguidade `:531–555` | Ensaio `M/hub_smoke.py:130` | Furo `escala/servico_jornada.py:280` | Uso financeiro NV | 0 nominal produtivo localizado |
| ES13 | Quando uma entrada é abertura no diagnóstico de fantasma? | Turno | C2 | `escala/utils.py:173` | — · `J:219,223` | C0/C1, compara distância circular à entrada e volta `:179–204` | `ponto/management/commands/reconciliar_fantasmas.py:108,205` | A decisão de fechar usa núcleo e catálogo `:245–258` | Não no diagnóstico localizado | 1/1 |
| ES14 | Quando os papéis de turno são explícitos ou inferidos? | Turno | C2 | `escala/utils.py:437,477,1709` | — · `J:216,222,224` | C0–2, fechamento único ou sequência E/S alternada na janela `:445–474,484–499,1714–1717` | `escala/utils.py:615,617,632,1823` → `ponto/services/cartorio.py:1275,1283` | Alinhamento posicional `escala/utils.py:647–655` | Sim, grade → retenção `folha/export.py:1424` | ≥3 sítios diretos |
| ES15 | Quais marcas repetidas saem antes do alinhamento? | Batida | C2 | `escala/utils.py:694,1441` | — · `J:222` | C0/C1, última aceita do mesmo tipo e distância <10 min `:709–717,1445–1451` | `escala/utils.py:1095,1453,1602` → `ponto/services/cartorio.py:1275` | Dedup na gravação com outra janela `ponto/services/triagem_batida.py:664` | Sim, insumo da retenção `folha/export.py:1424` | 1 e 2 sítios |
| ES16 | Que marcos e status a grade publica para o isento? | Isenção | C2 | `escala/utils.py:851` | — · NT1, `J:207,223` | C1/C2, neutraliza falta/pontualidade e exige trabalho com célula conhecida para isenção de dia `:884–929` | `escala/utils.py:949`, `S/leitor_celula.py:299`, `ponto/status_dia.py:182`, `ponto/services/espelho.py:865` | Isenção direta do TXT `folha/export.py:435,1328`, HTML `templates/ponto/espelho.html:157,201,233` | Sim, grade avaliada no cartório e na retenção `ponto/services/cartorio.py:1275`, `folha/export.py:1424` | 2/2 diretos |
| ES17 | Como ausência ou justificativa aprovada muda o protesto da grade? | Ausência | C2 | `escala/utils.py:1258` | — · `J:194,198,264,276,279` | C0–2, falta preserva folga, parcial dispensa marcos internos, justificada pode limpar furo `:1294–1371` | `escala/utils.py:839,1087,1976` → `ponto/services/cartorio.py:1336,1346` | Recomposição da ata `S/leitor_celula.py:512` | Sim, insumos de retenção `folha/export.py:1424` | 3/1 diretos |
| ES18 | Que linha da grade recebe turno e ocorrências? | Escala | C2 | `escala/utils.py:1389` | — · `J:192,216,222,1341` | C0–2, vigência, consumo compartilhado e pré-busca do intermitente `:1425–1454,1592–1629,1719–1830` | `escala/utils.py:2228`, `ponto/management/commands/detectar_par_relampago.py:89`, `ponto/services/cartorio.py:1275` | Via anterior `escala/utils.py:1044` | Sim, lavra/retém `folha/export.py:1424` | 2/2 diretos, mais despacho |
| ES19 | Quando uma troca ou reaproveitamento invalida a âncora antiga? | Escala | C2 | `escala/utils.py:2234` | — · NE2, `J:1341` | C0/C1, preserva explícita e invalida anterior incoerente `:2244–2264` | `colaboradores/services/vinculo.py:312,331,341,997–1005` | Teto futuro de NE2 `escala/models.py:949` | Sim, regenera grade e mensal `ponto/portas/celula.py:553` | 1/1 direto |
| ES20 | Quanto de pausa prevista o teto e a supressão recebem de volta? | HE | C2 | `escala/utils.py:2338` | — · `J:192,193,223` | C0–2, primeiro par válido `:2349–2368` | `ponto/motor_calculo_v2.py:1499`, `ponto/calculador/periodo.py:516`, `ponto/calculador/alimentacao.py:605`, `ponto/services/espelho.py:1194`, `folha/porta_export.py:600` | O previsto desconta também pausas adicionais válidas `escala/utils.py:2446–2461` | Sim, teto/conferência `ponto/calculador/regras.py:869`, `folha/porta_export.py:600` | 5/5 |
| ES21 | Que janela recorta a grade viva para tela, PDF e folha? | Escala/folha | C3 | `escala/utils.p

[truncado em 20000 de 57176 caracteres]

## 06/12 21:49 · sessao bca632e297f4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Cura entregue na cópia. O agendamento consulta `competencia_entregue` sob as travas Empresa → Colaborador, antes da invalidação e da lavra. O RED c1, o escritor único e `GUARDA_COMPETENCIA` foram conferidos contra o HEAD. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:3)

**168 testes sem banco passaram.** Compilei 23 arquivos Python em memória. Seis mutantes falharam por asserção ao retirar o disparo do desfazer, do wizard, do cadastro ou da exclusão de feriado, a consulta à entrega ou a proteção herdada pela cascata. [Resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:25) [nao verificado]

Para regime, régua e aplicação, usei todas as competências já materializadas nas empresas candidatas, inclusive quando a aplicação é por praça. O relatório descreve esse recorte, os demais mutantes por sítio e os testes esperados para cada um. [Recorte e matriz](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:23) [nao verificado]

A suíte Django e os mutantes de persistência seguem **[nao verificado]: sessão roda**. As labels estão na entrega para certificação pelo Code e verificação pelo Opus. [Labels](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:60) [nao verificado]

## 06/12 21:47 · sessao f3c5e58cb4dc · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Bloqueia 2.** O texto operacional da L-114 está pronto para o Opus, e a bateria Django parou antes da coleta por falta de `django.core`. Em memória, os nove testes focais deram dez falhas de assertiva na base `f80e61790`, contando as duas portas do motor. Com a correção, passaram os 55 testes dos três módulos focais. [Relato da obra](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:1)

1. **L-032.** `565/0 → 505/60`. Grade e ata mostram 505 min. No vizinho de 450 min com 510 previstos, o mapa produz 60 min de abono e passa ao Fechamento e ao DiaPago. O mutante que procura só janelas pendentes volta a `565/0`. [Prova por leitor](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:7)
2. **L-084.** Histórico e duas portas do motor dão 0 min, com separação `780 > 732`. Descartar o DNA no teto de duas pausas devolve 780 min nas portas do motor. [Prova do teto](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:21)
3. **Corte do ato.** Espelho, dono e C9 usam os vínculos da mesma carga. A grade com `GRADE_POR_TURNO=False` usa as mesmas batidas. Os mutantes restauram as releituras avulsas ou a chamada da lista como função. [Provas do corte](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:27)
4. **L-114.** A linha exata está no relato. A substituição passou em memória, e restaurar a descrição antiga reproduziu o RED. [Texto para o Opus](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:35) [nao verificado]
5. **Lei 1.** A rodada `0/0` preserva o ponto `5/10` e sua data. O CSV vazio carimba a versão no cabeçalho. Aceitar a rodada vazia, gravar seu ponto ou omitir o carimbo derruba as respectivas assertivas. [Provas da série](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:46)
6. **Dono propagado.** Pelo caminho do espelho, col922 deu `577 × 402`, **BATIDA**, origem 28/10. Col1010 deu `982 × 687`, **BATIDA**, origem 04/11. Omitir o sinal da origem, suprimir a propagação no juiz ou retirar a projeção do turno próprio derruba as provas correspondentes. [Provas dos dois casos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:52)

O relato registra o comando Django com os **594 rótulos** selecionados e o resultado `rc 1`. Certificação e impacto em produção [nao verificado]. [Comando e resultado](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:65)

## 06/12 21:43 · sessao 8c709ece7b66 · PAR-PELO-TURNO · construtor · origem=Code

A falha estava na **fixture da classe 19**. O `bulk_create` inseria as batidas sem acionar o Cartório. Sem a ata, o espelho recebia uma grade vazia e descartava o relato de 300 minutos antes de entregá-lo à Gestão. [Fixture:473](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/tests/test_par_pelo_turno_matriz.py:473) · [Leitor da ata:460](/home/ronald/wt-codex-par-pelo-turno-191435/app/escala/services/leitor_celula.py:460) · [Janela de HE:372](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/janela_he.py:372)

A fixture agora chama a porta real `julgar_celula` antes de `apurar`. A alteração ficou restrita à preparação do teste. As asserções originais foram preservadas. [Matriz:692](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/tests/test_par_pelo_turno_matriz.py:692) · [Laudo:9](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:9) [nao verificado]

No recorte em memória, a ata produziu `sem_decisao=300` e `nao=300`. O **mutante** remove a chamada `julgar_celula`. Sem a ata, o recorte voltou às duas listas vazias. A suíte da c6 e o mutante com banco ficam **[nao verificado]**, a cargo do Code e do opus verificador. [r.md:13](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:13) [nao verificado]

## 06/12 21:43 · sessao 8b53e79644e1 · - · - · origem=Ronald (tmux)

Decidi 187 candidatos de `escala/` em 29 arquivos, com **43 a, 108 b e 36 c**. O manifesto e as fichas cobrem as 108 b por coordenada única. O recorte nominal coincide com o saldo c5 reconstruído pelo agente principal. `p0_c5.md:25`, `app/escala/folgas.py:6`, `app/escala/services/propositor.py:730`, `app/escala/signals.py:186`

A cobertura dos leitores financeiros é estática e parcial. A busca literal de campos selecionados percorreu 284 HTML e 15 JS. Despacho adicional, ramo tomado e impacto em produção ficam [nao verificado]. `app/docs/MAPA.md:79`, `app/docs/MAPA.md:80`, `app/templates/escala/plano_folgas.html:173`, `app/templates/chamados/partials/modal_fio.html:52`

O piso efetivo da sugestão de âncora é **seis dias** e a documentação da função informa **oito**. `app/escala/services/fase_12x36.py:23`, `app/escala/services/fase_12x36.py:40`, `app/escala/services/fase_12x36.py:49`

## 06/12 21:42 · sessao 20b589a28b9f · - · - · origem=Ronald (tmux)

`core/` fechado em **37 a, 43 b, 96 c e zero sem classe**. A conferência encontrou **176 coordenadas distintas em 33 arquivos**, com uma definição AST por coordenada. O manifesto enviado ao agente principal abrange as 176 decisões. `app/core/busca.py:42`, `app/core/views_usuarios.py:356`, `p0_c5.md:27`

As **43 funções b** correspondem a **28 perguntas**. Em **24** há caminho estático para escrita, guarda ou conferência financeira. Os demais casos são sugestões de nomes, disponibilidade de push, seleção de período de férias sem chamador nominal e a ficha de credenciais administrativas. As fichas enviadas trazem as colunas da c2 e as coordenadas de leitores confirmados. `app/core/busca.py:93`, `app/core/canal.py:19`, `app/core/views_ia.py:270`, `app/core/views_usuarios.py:324`, `app/core/models.py:76`, `app/folha/views.py:106`

A cobertura dos leitores é estática e parcial. O recorte web contém 284 HTML e 15 JS. Despachos externos, equivalência integral com as perguntas de c1–c3 e efeitos em produção ficam [nao verificado]. `app/docs/MAPA.md:75`, `app/docs/MAPA.md:79`, `app/core/views_ia.py:920`

## 06/12 21:41 · sessao 3d29034fe5cb · - · - · origem=Ronald (tmux)

Classifiquei as 71 coordenadas do recorte nominal de `escala/` em **25 a, 31 b e 15 c**. Validei por AST uma decisão por coordenada. As 31 faces `b` correspondem a 24 perguntas, com colunas da c2 e leitores financeiros encaminhados à consolidação. `app/escala/alimentacao.py:373`, `app/escala/models.py:224`, `app/escala/servico_jornada.py:69`, `app/escala/utils.py:27`, `app/escala/views.py:14`, `app/escala/views_plano_folgas.py:115`

`feriado_vira_folga` ficou em **a**. O juiz de F2 usa a função como predicado explícito. `app/escala/models.py:1384`, `app/core/juizes.py:171`, `app/core/juizes.py:321`, `app/ponto/precedencia.py:369`

A leitura estática mostrou dois recortes para as pausas. O teto recebe a duração do primeiro par e o previsto líquido pode descontar todos os pares. Ocorrência, frequência e efeito financeiro em produção ficam [nao verificado]. `app/escala/utils.py:2359`, `app/escala/utils.py:2446`, `app/ponto/calculador/regras.py:869`, `app/folha/porta_export.py:600`

## 06/12 21:38 · sessao feecc101ca41 · - · - · origem=Ronald (tmux)

Reproduzi as perdas em B1 e B5 sem banco, usando as funções da cópia. A grade c10 repetiu o estado da saída na pausa e na ponta. Com a ponta apagada, ambas ficaram apagadas. Com a ponta às 07:14, ambas receberam 07:14. A testemunha precisa conferir as duas luzes, incluindo a pausa às 07:00. [app/escala/utils.py:810, app/ponto/services/cartorio.py:672]

Na sonda de dinheiro, a c10 deu **359 min**, reteve o furo só de pausa e reteve a ponta aberta. Remover em memória a rejeição geral por tipo nominal devolveu **419 min**, liberou a pausa e manteve `espelho_furo` para a ponta aberta. A conferência estrita continua cabendo à prova de sem par. [app/ponto/juiz_batida.py:287, app/ponto/services/lastro.py:162, app/ponto/motor_calculo_v2.py:664, app/folha/export.py:1272]

O cartório ainda tem um consumidor que agrega a luz da pausa à da ponta por tipo e hora ao calcular `tem_saida`. A existência de atas com essa colisão em produção fica [nao verificado]. [app/ponto/services/cartorio.py:877, app/ponto/services/cartorio.py:2151]

## 06/12 21:37 · sessao a7dcb00840fd · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir `!` em pipelines e `source` na leitura do RAW, depois repetir a matriz | onde: bin/tests/test_alarme_vigia_a_sessao.sh:189

A c3 cura **os dois bloqueios exatos da c2** no hash `432c41ab20fa3e37de9f17274cde364cfb8a703d`. Repeti os casos na cópia e reverti cada regra isoladamente em memória. Dois outros mutantes ainda dão verde indevido. [fixture_alarme_crons.py:28](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:28) [test_alarme_vigia_a_sessao.sh:181](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:181)

| Bloqueio da c2 | Testemunha na c3 | Mutante que morde |
|---|---|---|
| `exit 0;` antes do alarme | `saida_antes` passou de `rc=0` na c2 para `rc=1`, **alarme ausente**. | Removi o corte da rota que executou `exit`. `saida_antes` voltou a `rc=0` e `antiga_env` continuou em `rc=1`. [Fixture:28](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:28) [Selo:200](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:200) | [nao verificado]
| Script velho via `env bash -e` | `antiga_env` passou de `rc=0` na c2 para `rc=1`, **chamada antiga**. | Removi o laço que abre o comando encapsulado por `env`. `antiga_env` voltou a `rc=0` e `saida_antes` continuou em `rc=1`. [Fixture:29](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:29) [Selo:165](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:165) | [nao verificado]

**Vermelhos preservados.** Declaração removida, comentário Python, horário `#*/20` e `false &&` deram `rc=1` por alarme ausente. `bash -n` e `bash -o noexec` antes do alarme deram o mesmo diagnóstico. O script velho via `bash` ou `bash -e` deu `rc=1` por chamada antiga. [Fixture:21](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:21) [Selo:61](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:61) [Selo:214](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:214) [Selo:235](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:235)

**Contraexemplos confirmados em memória**

1. `! true && …/bin/alarme_sessao_ociosa.py --push` como única entrada da sessão deu **`rc=0` indevido**. No `bash -c`, o teste com marcador inofensivo deu `rc=1` e saída vazia. O leitor trata `!` como nome de comando de resultado desconhecido, então aceita a rota à direita de `&&`. [cron_run.sh:11](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/cron_run.sh:11) [Selo:144](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:144) [Selo:189](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:189) [nao verificado]
2. Manter a sessão e acrescentar `source …/bin/alarme_sem_fatia.sh` deu **`rc=0` indevido**. No `bash -c`, `source` executou o marcador inofensivo fornecido por `/dev/stdin`. O leitor registra `source` e perde o caminho do script que ele carrega. [cron_run.sh:11](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/cron_run.sh:11) [Selo:163](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:163) [Selo:237](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:237)

**Verde sem crontab real.** Com ambiente limpo, `TMPDIR=/dev/null` e uma função `crontab` que retorna `125`, a base `c7f51db7a` deu `rc=1` e a c3 sem mutação deu `rc=0`. A c3 lê `app/config/crons.py` da cópia e chama seu `render()` sobre o recorte RAW dos dois alarmes. O `render()` integral da cópia deu `CronNaoCabe` para `sombra.sh`, com início calculado em `03:56` e piso `04:05`. Execução da bateria dentro do `bwrap`, crontab instalado e produção [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:31` em `c7f51db7a`. [Selo:223](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:223) [crons.py:271](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/config/crons.py:271) [suite_impacto_host.sh:47](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/suite_impacto_host.sh:47)

**Quem mais lê.** A suíte de impacto e a régua executam o selo pelo glob `test_*.sh`. O atalho de carimbo da régua pode sair antes do glob. O pre-push chama outros selos explicitamente e consulta o carimbo para decidir se roda o arsenal. A busca literal nos selos versionados encontrou os nomes dos dois arquivos da obra apenas no próprio selo e na docstring da fixture, que fica fora do glob. [suite_impacto_host.sh:7](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/suite_impacto_host.sh:7) [regua.sh:84](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/regua.sh:84) [regua.sh:138](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/regua.sh:138) [pre-push.sh:14](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/pre-push.sh:14) [pre-push.sh:65](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/pre-push.sh:65) [Fixture:1](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:1) [nao verificado]

**Pétrea.** Apliquei o juiz do wrapper aos caminhos e aos textos da base e da cópia. O selo e a fixture ficam fora da lista fechada. O diff da c3 e a simulação de merge da obra contêm só esses dois arquivos, fora de `crons.py`, `.claude/` e `.git*`. As 12 exclusões de `RELATO.md` no diff direto vêm dos commits do lado de `c7f51db7a`. Outros selos nomeiam `RELATO.md`, como `test_acorda.sh`. `app/docs/RELATO.md:724` em `c7f51db7a`. [codex_pergunta.sh:283](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:283) [codex_pergunta.sh:297](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:297) [codex_pergunta.sh:347](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:347) [test_acorda.sh:279](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_acorda.sh:279)

_11106 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
