# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 22:57** · publicado em **06/12/2026 23:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 22:57 · sessao 5f427d66a2e9 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: achado | proximo: confirmar os marcos da quarta noturna no dado raspado | onde: app/ponto/turnos.py:1437

**(2) Lei falta para decidir se o template pode fornecer o teto de fecho na ORACULO quando faltam marcos no DNA.** O corte de outubro manda usar o “teto do dia”. A regra da célula soberana prevê fallback para **ler marcos**. Nenhum dos dois diz expressamente que esse fallback também pode **vetar o fecho**. A cópia passa o mapa de DNA ao ramo de fecho. O fallback de `_MarcosDeFecho.get` foi relatado na sonda c6 do anexo. `app/docs/PROMPTS.md:1484` `app/docs/PROMPTS.md:1486` `CLAUDE.md:126` `app/ponto/turnos.py:1437` `app/ponto/turnos.py:3114` `r_wt.md`, “Achado no teto sem DNA”

| Candidata | Texto literal e efeito nos casos sem marcos no DNA |
|---|---|
| **Teto também pelo template** | “fora dela o portao usa o teto do dia” + “EC.eh_dia_trabalho e EC.marcos_do_dia LEEM a celula (fallback aritmetico/template).” Se o fallback alimentar o teto, **A6b 840 > 780** e **C9 780 > 732** separam. No A6b, as distâncias aos marcos são **0 e 300 min**. No C9, **240 e 48 min**. Em ambos, só uma ponta passa de 180 min. `app/docs/PROMPTS.md:1486` `CLAUDE.md:130` `app/ponto/turnos.py:1446` `app/ponto/tests/test_o280_bateria_da_lei.py:2328` `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` |
| **Teto só pelos marcos congelados** | “dia + marcos sao DADO com DNA congelado, irretroativo” + “26 h segue sendo o teto do dia sem jornada declarada”. Se a falta de marcos no DNA deixar o fecho no envelope de **1.560 min**, **A6b 840** e **C9 780** fecham. Com os marcos `21:30–05:42` fornecidos ao fecho, o C9 volta a separar em **780 > 732**. `app/docs/LEIS.md:71` `app/ponto/tests/test_h_portao_teto_do_dia.py:1` `app/ponto/turnos.py:73` `app/ponto/turnos.py:390` `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` |

- **a) L-084 — não responde porque** seus 180 min medem a distância de **cada ponta** ao marco. O corte de 26/10 estende essa exceção ao fecho quando **as duas** passam de 3 h. O texto da lei cita um marco de template na origem da regra de pontualidade. As lápides registram essa história e o erro do `ou`. O corte `LAUDOS-[nome]-2810` exige um juiz único para o par, sem especificar a origem dos marcos para o teto. `app/docs/LEIS.md:116` `app/docs/PROMPTS.md:1486` `app/docs/LAPIDES.md:193` `app/docs/LAPIDES.md:581` `app/docs/LAPIDES.md:590` `app/docs/CORTES.md:505`
- **b) Célula soberana, L-020 — responde pela fonte dos marcos.** `CelulaDia.dna` é o snapshot congelado e admite nulo. `EC.marcos_do_dia` usa o template se faltar `dna.marcos`. **Não responde pelo veto de fecho porque** esse leitor devolve horários, enquanto o ramo de fecho da cópia recebe o mapa de DNA da janela, que omite dias sem `marcos`. `app/docs/LEIS.md:71` `CLAUDE.md:126` `app/escala/models.py:1708` `app/escala/models.py:1135` `app/escala/utils.py:103` `app/ponto/turnos.py:1437` `app/ponto/turnos.py:3114`
- **c) L-097 emendada em 25/11 e L-032 — não respondem porque** RAMO2 (b) preserva o trabalhado e o noturno após o marco de saída **de um par**, deixando a classificação da HE à L-097. A L-032 rege a pausa cadastrada e seu desconto. Nenhuma escolhe os marcos que podem impedir a formação do par. `app/docs/LEIS.md:115` `app/docs/PROMPTS.md:2928` `app/docs/LEIS.md:80`
- **d) Bateria O280 — não resolve o alcance do teto.** **A6** mede **1.020 min fechados** pelo envelope e cita art. 59 §1 e Súmula 376 II. O **pino A6** cita **O316(3)/O276** para cobrar **aberto, 0 min**, diante de **1.020 > 960**. A **L-099** dá o dono ESTRUTURA. **A6b** cita **HX-TETO-ENVELOPE/O276** e usa **L-117** como regra de conduta. Seus **840 min** são uma caracterização medida. **A9** cita **L-073** para o instante futuro e **L-099** para o dono no contrato da matriz. Seus **900 min** também são uma caracterização medida. `app/ponto/tests/test_o280_bateria_da_lei.py:2253` `app/ponto/tests/test_o280_bateria_da_lei.py:2264` `app/ponto/tests/test_o280_bateria_da_lei.py:2290` `app/ponto/tests/test_o280_bateria_da_lei.py:2322` `app/ponto/tests/test_o280_bateria_da_lei.py:2334` `app/ponto/tests/test_o280_bateria_da_lei.py:528` `app/ponto/tests/test_o280_bateria_da_lei.py:2385`
- **e) C9 — não responde porque** o anexo mostra a quarta **sintética** e a publicação `[]` às 06:00 e `[(780, 732)]` às 06:30. A criação de `CelulaDia` com DNA na fixture E6 está **[nao verificado]**. `test_e6_quatro_regras_do_oraculo.py` não consta da cópia disponível. O teste anterior injeta `21:30–05:42` em `marcos_por_dia`, e o teste de lavra dubla `marcos_dna_periodo`. Ambos exercitam **marcos fornecidos ao pareador**. O DNA da quarta real em PROD está **[nao verificado]**. Portanto, afirmar que o C9 sem DNA é fixture incompleta ou regra está **[nao verificado]**. `r_wt.md`, “Achado no teto sem DNA” `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` `app/ponto/tests/test_col129_teto_vira_lista.py:33` `app/ponto/tests/test_col129_teto_vira_lista.py:58`

O corte de **28/10** manteve o teto e mandou os **30 pares** à lista. O corte posterior **PAR-PELO-TURNO-V6** responde pela mudança da obra PAR com o texto “teto previsto+4h (turnos.py:66-82/1430) deixa de cortar -> C9 teto_na_lista; 26h segue cortando”. Ele dá destino ao teto nessa obra. A distinção pedida na ORACULO, **fechar A6b e separar C9 com ambos sem marcos no DNA**, segue sem resposta escrita nas fontes lidas. `app/docs/PROMPTS.md:1599` `app/docs/PROMPTS.md:2852` `app/docs/BACKLOG.md:2137` `app/docs/RELATO.md:787`

## 06/12 22:57 · sessao 43c5cec987e0 · ACORDA-FATIA2-0612 · construtor · origem=Code

`PROXIMO.md` e os lançadores da obra voltaram a colher o rc quando escritos mais de 5 s depois dele, conforme o critério da base e o filtro das pastas da cadeia. [bin/rc_sem_colher.py:239](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:239)

- `test_rc_sem_colher.sh` imprimiu `rc_sem_colher: OK` e saiu com `rc=0`. `test_acorda.sh` passou os 24 casos e saiu com `rc=0`. [bin/r.md:10](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:10) [nao verificado]
- Na c4, `caso_colhe_proximo` e `caso_colhe_lanca` retornaram 1. Com a cura, ambos retornaram 0. O mutante que exclui `PROXIMO.md` de `outro` voltou a listar `RC SEM COLHER OBRA-PX v1/r.rc 22:47 rc=1` e derrubou `caso_colhe_proximo`. O mutante que exclui os lançadores do plano derrubou `caso_colhe_lanca`. [bin/r.md:6](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:6)
- `ESPERA_UNICA` consulta o veredito do juiz na entrada e no laço. O hook fornece a prova de `ESPERANDO` que o juiz consulta. [bin/disjuntor.py:3053](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/disjuntor.py:3053) [bin/hook_stop_fila1.py:635](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/hook_stop_fila1.py:635) [bin/hook_stop_fila1.py:713](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/hook_stop_fila1.py:713)

O commit ficou pendente porque os metadados Git da worktree ficam fora da área gravável. As linhas `OBRA` e `LEI-AKITA` estão no relatório para a entrega ao Code e ao opus. [bin/r.md:12](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:12) [nao verificado]

## 06/12 22:55 · sessao ec2e94e2d22f · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter as fichas nominais b das voltas c4, c8, c10, c12 e c13 | onde: app/docs/RELATO.md:776

# PIRAMIDE-DOS-JUIZES · P0 c15 · r.md

O censo parcial abaixo cobre **124 fichas `b` marcadas `Sim` nos anexos**, com **1.311 pares ficha × sítio** e **51 sítios de recálculo dentro desse subtotal**. A divergência entre a gaveta e o CSV está provada na ficha existente **HL31**, fora do subtotal `Sim`. O total exaustivo permanece **[nao verificado]**. A c13 acumulou 683 faces `b` e o anexo c5 identifica nominalmente 25 delas. Faltam os vínculos de 658 faces históricas a ficha, pergunta e marcação financeira. A c8, por exemplo, registra 11 perguntas novas com dinheiro, sem publicar seus IDs no relato. `p0_c5.md:15–17`, `app/docs/RELATO.md:672,684,719,748,766,776`, `app/docs/MAPA-JUIZES.md:3–11`, `app/holerite/views.py:432,1077`

## HL31 · Que estados entram no CSV da célula?

| Predicado | Mesma entrada para a mesma empresa e competência | Resultado para uma linha sintética `lido` |
|---|---|---|
| Gaveta | `?chip=sem_ciencia`, demais filtros ausentes. `chip` vira `estado`. A gaveta aplica `x['estado'] ∈ BADGE_ESTADOS['sem_ciencia']`. O conjunto é `sem_app`, `sem_notificacao`, `notificacao_negada`, `falhou`, `novo`, `enviado`, `lido`. | **Inclui.** `app/holerite/urls.py:12`, `app/holerite/views.py:395–408,425–436`, `app/core/filtro.py:88–91,173–192`, `app/holerite/matriz.py:379–380` |
| CSV | `?chip=sem_ciencia`, demais filtros ausentes. O CSV aplica `chip == 'todos' or chip == x['estado']`. | **Exclui.** `app/holerite/urls.py:26`, `app/holerite/views.py:1068–1083` |

Um recibo da própria empresa com `visto_em` preenchido e sem assinatura produz `lido`. Executei em memória o juiz de estado, o normalizador, o aplicador e a seleção do CSV extraídos da cópia. Para esse universo sintético de uma linha, a gaveta selecionou **1** e o CSV **0**. A ficha `b` **HL31** tem os dois predicados acima e **1 leitor com regra própria**, o CSV em `views.py:1077`. A prova cobre a população exportada de estados e carimbos. A ligação desse CSV a cálculo ou guarda monetária, seu acionamento por cliente externo e sua ocorrência em produção ficam **[nao verificado]**. `app/holerite/matriz.py:465–499`, `app/holerite/views.py:425–436,1075–1097`, `app/holerite/tests/test_selo_barra_drawer.py:254–266`

## Censo parcial por ficha

`n` conta coordenadas de código distintas por ficha. Um sítio repetido em outra ficha conta para aquela pergunta também. A lista inclui chamadas, despachos resolvidos, leituras identificáveis de campos publicados e sondas com chamada explícita. Testes ficam fora de `n`. A coluna **R** marca sítios de `n` com derivação própria da resposta ou recomposição em lugar de consumir o resultado disponível. Uma releitura sob trava pelo mesmo juiz fica na coluna de leitores. `CLAUDE.md:14–16`, `app/docs/MAPA.md:75–82`, `app/ferias/views.py:675,684–691`, `app/ferias/services.py:577–578`

Os caminhos abreviados partem de `app/`, salvo `bin/` e `mensageria/`. Na coluna **[nao verificado]**, **M** indica falta da implementação do cliente móvel para seguir o campo, **E** indica que a trilha termina em resposta, documento ou saída sem consumidor identificado, **C** indica invocação externa de comando ou agendamento instalado ausente das fontes, **D** indica resolução dependente de registro, extensão ou receptor sem vínculo completo na cópia. Um `—` nessa coluna indica ausência de pendência específica adicional registrada na linha. O limite de exaustividade vale para o quadro inteiro. `app/api/views.py:3053`, `app/holerite/views.py:1094–1097`, `app/config/crons.py:1853–1864,1928`, `app/docs/MAPA.md:78–82`

### Colaboradores

`V` = `colaboradores/views.py`, `U` = `colaboradores/urls.py`, `S/` = `colaboradores/services/`, `M/` = `colaboradores/management/commands/`, `T/` = `templates/colaboradores/`, `E` = `folha/export.py`.

| ID | Pergunta | Juiz/sítio | Leitores (`n`) | R | [nao verificado] |
|---|---|---|---|---|---|
| CO02 | Que posto sem município tem correspondência inequívoca? | `M/backfill_municipio_posto.py:44` | **3** `M/backfill_municipio_posto.py:42,75,93` | — | C · `config/crons.py:1468` cataloga ato sob ordem |
| CO04 | Quando corrigir escala retroativamente e até onde regenerar? | `M/corrigir_escala_retroativa.py:53,90,164` | **4** `M/corrigir_escala_retroativa.py:51,126,151,162` | — | C · `config/crons.py:1460` |
| CO06 | Que opções permitem marcar, sugerir ou retomar feriado? | `M/marcar_feriado_do_posto.py:41` | **4** `M/marcar_feriado_do_posto.py:76,119,122,124` | — | C · `config/crons.py:1383–1387` |
| CO09 | Qual cargo administrativo muda o regime do feriado? | `M/sincronizar_feriado_admin.py:20` | **4** `M/sincronizar_feriado_admin.py:63` · `S/feriado_do_posto.py:189,201` · `escala/models.py:920` | — | C · `config/crons.py:1458` |
| CO10 | Como aliases, grupos e precedência determinam o perfil eficaz? | `colaboradores/mixins.py:86,110,126,154` | **13** `chamados/models.py:144` · `chamados/utils.py:59` · `colaboradores/mixins.py:166,193,196,209,247` · `S/troca_pelo_chat.py:72` · `V:406` · `core/views.py:150,350` · `core/views_ia.py:965` · `escala/regua_defesa.py:319` | — | — |
| CO11 | Que pessoa e posto estão no alcance do perfil? | `colaboradores/mixins.py:200,238` | **11** `colaboradores/mixins.py:259` · `core/views.py:354` · `escala/views.py:538` · `folha/views_rescisao.py:30,38,46,54,64,91,109` · `ponto/services/par_relampago_na_lista.py:407` | — | — |
| CO13 | Quando disputa ativa veta POST? | `colaboradores/mixins.py:300` | **6** `V:1448,1496,1517,1695,1861,1969`. O decorador resolve a isenção em `colaboradores/mixins.py:292–307`. | — | — |
| CO14 | Que permissão ou padrão de competência autoriza o ato? | `colaboradores/mixins.py:322,390` | **255** · lista nominal abaixo | — | D · inventário nominal das ligações Python demonstradas, `colaboradores/mixins.py:322,334,342` |
| CO17 | Quando exigir posto e quando conservar ou mudar o pareamento? | `colaboradores/models.py:930` · `S/aparelho.py:16` | **6** `colaboradores/models.py:928,947` · `api/views.py:2745,481` · `api/views_core.py:1058,465` | — | M · cliente da prova, `api/views.py:481–485` |
| CO18 | Quantos dias úteis multiplicam o custo de VT e VA? | `colaboradores/models.py:993` | **7** `colaboradores/models.py:825` · `V:2235` · `inteligencia/views.py:148,152,452,460` · `T/linhas_transporte.html:59` | `inteligencia/views.py:152,460` refazem a fórmula de custo a partir dos dias lidos | — |
| CO19 | Que código identifica o trabalhador no TXT? | `S/cadastro.py:53` | **3** `V:1180,1341` · `E:982` | — | E · consumo do TXT fora da cópia |
| CO20 | Que dados barram cadastro ou geram pendência? | `S/cadastro.py:63,78,84` | **8** `V:1190,1361,1434,3293` · `S/cadastro.py:121,130` · `E:978,982`. A chave renomeada é resolvida em `S/cadastro.py:49–50,87–92`. | — | Efeito financeiro da pendência isolada sem consumidor ligado a `S/cadastro.py:78–92` |
| CO21 | Que alteração de situação e campos pode ser gravada? | `S/colaborador.py:55,110,164` | **11** `S/colaborador.py:91,129,143,157,169,180,190` · `colaboradores/fcm.py:61` · `M/backfill_plataforma_fossil.py:73` · `M/normalizar_identificadores.py:109` · `ponto/views.py:1993` | — | C · invocação dos backfills, `config/crons.py:1461` |
| CO23 | Quando a escrita de posto recusa marca ou reavalia município? | `S/estrutura.py:67` | **4** `V:888` · `S/estrutura.py:62,78,106` | — | — |
| CO24 | Quando feriado no posto afasta cobrança? | `S/feriado_do_posto.py:60` | **3** `config/crons.py:364` · `ponto/management/commands/detectar_ausencias.py:631` · `S/feriado_do_posto.py:352` | — | C · execução do cron |
| CO26 | Que cargo, ciclo e vínculo recebem a marca, e com qual chave? | `S/feriado_do_posto.py:179,192,207` | **8** `M/sincronizar_feriado_admin.py:56` · `S/feriado_do_posto.py:223,231,291,368` · `S/vinculo.py:1128,1162` · `M/vinculos_divergentes_da_marca_do_posto.py:18` | — | C · invocação dos comandos |
| CO27 | Que chamados e vínculos entram na aplicação ou retomada? | `S/feriado_do_posto.py:241,269,296` | **6** `M/marcar_feriado_do_posto.py:122` · `S/feriado_do_posto.py:285,331,350,378,418` | — | C · acionamento manual |
| CO29 | Que adesão pode fechar após batida no período? | `S/pos_vinculo.py:17` | **4** `S/pos_vinculo.py:95` · `ponto/signals.py:233,261` · `chamados/services/adesao.py:46`. Registro em `ponto/apps.py:7–8`. | — | — |
| CO30 | Que templates o chat oferece e quando exige início? | `S/troca_pelo_chat.py:18,41` | **2** `core/views_ia.py:446,523` | — | Efeito financeiro da lista isolada, `S/troca_pelo_chat.py:18–39` |
| CO31 | Quando herdar ou sincronizar calendário do template? | `S/vinculo.py:152,453` | **8** `S/vinculo.py:285,301,468` · `V:246` · `escala/views.py:412` · `escala/folgas.py:688,689` · `escala/alimentacao.py:100` | — | — |
| CO33 | Que vigências fechar, reabrir, absorver ou encerrar? | `S/vinculo.py:583,677,759,829` | **11** `S/vinculo.py:215,242,254,865,1121,1154` · `M/fechar_vinculo_de_desligado.py:57` · `escala/management/commands/corrigir_vinculo_vigencia.py:86,107,120` · `escala/views.py:272` | — | C · `config/crons.py:1037–1047,1462–1467` |
| CO34 | Quando chave de feriado ou município obriga a relavrar? | `S/vinculo.py:872,937` | **9** `M/sincronizar_feriado_admin.py:73` · `S/feriado_do_posto.py:370` · `S/estrutura.py:62` · `S/vinculo.py:918,925,967,971` · `ponto/portas/celula.py:137` · `escala/folgas.py:689` | — | C · invocação manual |
| CO35 | Quando restaurar retrato ou desfazer ajuste preservando a geradora? | `S/vinculo.py:1008,1132` | **7** `chamados/services/acoes_chamado.py:149` · `escala/services/escala_auto_executor.py:145` · `S/vinculo.py:1046,1048,1151,1154` · `ponto/portas/celula.py:971` | — | — |
| CO37 | Quando reativar posto e que disputas recebem o evento? | `colaboradores/signals.py:51` · `V:902` | **7** `U:41` · `V:919` · `S/estrutura.py:86` · `colaboradores/signals.py:49,77` · `T/partials/painel_posto.html:67` · `escala/signals.py:174`. Registro em `colaboradores/apps.py:7–8`. | — | — |
| CO39 | Quando mudar isenção e com qual motivo? | `V:152` | **12** `U:10` · `V:183,211,213` · `templates/core/config/hub.html:14` · `core/constants.py:18` (`getattr` literal) · `E:434,1017,1156,1326,1345` · `ponto/services/fechamento.py:487` | — | — |
| CO40 | Que empresa ou praça a tela grava, com corte e regime? | `V:511,584` | **15** `U:28,29,33,34` · `V:547,558,606,609` · `ponto/janelas.py:62` · `core/regua_cct.py:264,353` · `T/empresas.html:8,42` · `T/pracas.html:8,32` | — | — |
| CO41 | Quem é candidato ao posto e que dados geográficos podem ser gravados? | `V:637,740,3167,3215,3239` | **12** `U:38,39,42` · `V:751,822,834,845,888` · `ponto/services/geofence.py:206,259` · `T/postos.html:26` · `T/partials/painel_posto.html:63` | — | Efeito financeiro da busca isolada, `V:3167,3215,3239` |
| CO42 | Quem vê o retrato financeiro e que portas são publicadas? | `V:940,944,953` | **10** `U:48` · `V:948,1043,1049` · `folha/management/commands/sondar_botoes_do_retrato.py:34,40,43` · `T/partials/painel_colaborador.html:26` · `templates/folha/_retrato_raiox.html:68` · `folha/views_retrato.py:287` | — | — |
| CO43 | Que admissão ou edição grava código, data e posto? | `V:1169,1311` | **12** `U:49,50` · `V:1256,1284,1341,1434` · `E:946,978,982` · `T/lista.html:22` · `T/editar.html:25` · `T/partials/painel_colaborador.html:155` | — | — |
| CO45 | Que lançamentos entram em conferência, CSV ou consulta pessoal? | `V:1754,1984,2015` | **17** `U:68,72,73` · `V:1773,1839,1856,1857,1992,2001,2020,2021` · `T/beneficios_lista.html:24,59,63` · `T/_tabela_beneficios.html:23,36` · `T/beneficios_colaborador.html:26` | `V:1992` recorta mês/ano e ativos. `V:2020` recorta titular e ativos em todas as competências. A lista usa empresa, tipo e estado em `V:1773–1782,1825–1839`. | E · destino do CSV |
| CO46 | Que benefício é lançado, pulado por duplicata ou cancelado? | `V:1862,1913,1970` | **11** `U:69,70,71` · `V:1889,1942,1977,1773,1992,2179` · `T/beneficios_lista.html:9,10` | — | — |
| CO47 | Que solicitação nasce e qual aprovação gera VA ou VT inicial? | `V:2068,2149` | **8** `U:74,76` · `V:2092,2158,2179,2190,1992` · `T/painel_solicitacao_beneficio.html:15` | — | — |
| CO48 | Que linha de VT e valor de VA entram na configuração? | `V:2212,2244,2253` | **16** `U:78,79,80` · `V:2234,2235,2248,2269` · `inteligencia/views.py:152,160,460,481` · `colaboradores/models.py:825,826` · `T/linhas_transporte.html:59,61` · `templates/core/config/hub.html:52` | No ramo de custo VT, `colaboradores/models.py:826` · `inteligencia/views.py:152,460` calculam os produtos. | — |

**CO14 · lista nominal.** São **234 linhas de chamadas diretas** e **21 aplicações do decorador** que chega à guarda por `colaboradores/mixins.py:334,342`. Há duas chamadas em cada uma das linhas `colaboradores/views.py:941`, `ponto/services/par_relampago_na_lista.py:386` e `ponto/views.py:931`. Os usos da guarda compartilhada entram no subtotal por pertencerem à mesma ficha. `colaboradores/mixins.py:322,334,342,390`

- `chamados/services/fio.py:731` · `chamados/services/proposta_no_fio.py:136,168` · `chamados/views.py:81,155,968,1309,1411,1529` · `chamados/views_arquivar.py:26,54,97,158` · `chamados/views_cobrar.py:25,64,149,268,301,334,359`
- `colaboradores/mixins.py:342` · `colaboradores/services/drawer.py:21,160` · `colaboradores/signals.py:30` · `colaboradores/views.py:26,158,230,271,316,331,408,485,504,512,577,585,623,625,639,641,659,686,708,741,904,941,976,982,1077,1170,1312,1451,1499,1520,1539,1553,1570,1593,1613,1632,1661,1679,1699,1706,1740,1755,1863,1914,1971,1985,2017,2032,2044,2062,2117,2140,2151,2215,2245,2257,2299,2375,2423,2453,2520,2666,2931,3065,3126` · `colaboradores/views_fase.py:38,120`
- `comunicados/views.py:91` · `core/ia_acoes.py:69` · `core/portas_da_tela.py:186` · `core/views.py:159,348,602,627,692,755,905,978,1159` · `core/views_config.py:13,514` · `core/views_ia.py:177,657,688,776,853,991,1014` · `core/views_quadro.py:14` · `core/views_usuarios.py:17`
- `escala/views.py:526,533` · `escala/views_plano_folgas.py:28,32` · `ferias/views.py:25,116,134,290,350,388,436,500,580,644,711,762,784,796,858,885,916,940,1026`
- `folha/views.py:32,88,106,287,301,425,448,455,476,490,507,539,567,702,812,834,861` · `folha/views_retrato.py:257,380,517` · `holerite/views.py:49,346,419,608,724,733,853,920,958,966,1073,1108,1144,1242,1539,1614,1659,1730,1768` · `inteligencia/views.py:28`
- `ponto/portas/he.py:197` · `ponto/services/par_relampago_na_lista.py:386` · `ponto/services/retratar_humano.py:141` · `ponto/views.py:175,382,455,802,931,992,1001,1085,1127,1260,1291,1424,1471,1496,1556,1697,1729,1798,1894,1945,1957,2099,2103,2156,2182,2393,2434,2475,2515,2764,2852,2915,2950,3023,3234,3263,3310,3441,3455,3469,3481,3519,3534,3561,3642` · `ponto/views_motivos_retratacao.py:28` · `ponto/views_tipos_ausencia.py:20` · `relatorios/views.py:24,349,350,753,843,874,933`
- Decoradores em `escala/views.py:81,122,143,158,187,234,258,286,318,378` · `escala/views_wizard.py:64,97,136,225` · `folha/views_rescisao.py:27,35,43,51,61,88,106`

### API

`V`, `K`, `G`, `U` e `UK` = `api/views.py`, `api/views_core.py`, `api/views_mensageria.py`, `api/urls.py` e `api/urls_core.py`.

| ID | Pergunta | Juiz/sítio | Leitores (`n`) | R | [nao verificado] |
|---|---|---|---|---|---|
| AP01 | O corpo chegou integralmente? | `api/corpo_recebido.py:45` | **4** `V:1728,3104` · `ponto/views.py:2544,2669` | — | — |
| AP03 | Que foto e pergunta do episódio podem ser validadas? | `api/foto_recebida.py:48,64,99` · `V:846` · `K:828` | **10** `U:59` · `UK:8` · `V:868` · `K:850` · `api/foto_recebida.py:74,91,93,114` · `chamados/services/validacao.py:844` · `chamados/signals.py:228` | — | M · consumo da resposta nas rotas de foto |
| AP04 | Que instante do aparelho entra na batida? | `api/hora_do_aparelho.py:124` | **8** `V:514,661,673` · `K:498,650,662` · `ponto/registro_batida.py:216,249` | — | — |
| AP09 | Que prova do aparelho é verificada na batida? | `V:138` · `K:56` | **4** `V:481,2316` · `K:465,890` | — | M · implementação do cliente que forma a prova |
| AP10 | Que tentativa entra, reaproveita batida ou altera tipo e motivo? | `V:394` · `K:378` | **8** `U:67` · `UK:14` · `static/pwa.js:153` · `templates/ponto/bater_ponto_v2.html:360` · `ponto/registro_batida.py:216,249` · `V:622,643` | — | M · outros clientes da resposta |
| AP11 | Que ato do titular entra no fio e quando há comprovante ou declaração? | `V:972` | **5** `U:73,83` · `V:1076,3124` · `templates/chamados/partials/_card_atendimento.html:70` | — | M · leitura das chaves de `V:1076–1093`. O formulário web liga à porta de anexo. |
| AP12 | De quem é o PDF e quando download sela o visto? | `V:1214` | **8** `U:77` · `V:1206,1288` · `holerite/matriz.py:474` · `holerite/views.py:1091,1289,1487` · `holerite/servicos.py:103` | `holerite/views.py:1289` decide o carimbo inicial na porta web até `:1295`. | M · uso de `download_url`, `V:1206` |
| AP13 | Quando o titular pode assinar ciência? | `V:1257` | **13** `U:79` · `V:1197` · `holerite/comprovante.py:26,35` · `holerite/matriz.py:160` · `holerite/motor.py:442` · `holerite/views.py:1019,1092,1173,1492` · `holerite/management/commands/lembrar_holerites.py:50,79` · `holerite/servicos.py:70` | `holerite/views.py:1492` tem guarda própria de titular e gravação. A prova é compartilhada em `:1510` e `V:1288`. | M · uso da resposta nativa |
| AP14 | Que ausência é recusada, criada ou reaproveitada para anexo? | `V:1660` | **6** `U:82` · `ponto/services/ausencia.py:262,1006` · `ponto/signals.py:289` · `folha/export.py:844` · `ponto/views.py:2544` | — | — |
| AP16 | Quando abrir ou reutilizar chamado e justificar dia? | `V:1918` | **7** `U:84` · `chamados/services/vinculos.py:81` · `ponto/services/justificativa.py:142,188,205` · `ponto/services/regularizacao.py:91,105` | — | — |
| AP19 | Que pergunta ancora o payload e entra no histórico ou pendentes? | `V:2487` | **7** `U:92` · `V:2571,2572,2576,2577,2578,2579` | — | M · chaves do GET. O POST busca por pk e titular em `U:93`, `V:2613–2617`. |
| AP20 | Que opção de hora é ofertável? | `V:2515` | **7** `V:2519,2535,2629` · `U:92,93` · `chamados/services/disputa_emissao.py:1439,1471` | `V:2519–2522` refaz o recorte das opções persistidas e retira `OUTRO_MOTIVO` para hora. | M · consumo de `opcoes`, `V:2535` |
| AP21 | Que aparelho é pareado e quando muda plataforma principal? | `V:2712` · `K:1025` | **7** `U:62` · `UK:11` · `colaboradores/services/aparelho.py:16,33,43` · `V:481` · `K:465` | — | Efeito da plataforma isolada, `V:2760–2773`, `K:1072–1086` |
| AP23 | Quando o titular pode anexar comprovante? | `V:3066` | **6** `U:83` · `templates/chamados/partials/_card_atendimento.html:70` · `ponto/services/ausencia.py:1020,1034,1058` · `folha/export.py:844` | — | M · clientes além do formulário localizado |
| AP24 | Quando prontidão vem de snapshot, empresa ao vivo ou frota? | `G:166` | **7** `U:21` · `G:272,283,285` · `mensageria/nucleo/core_client.py:131,142` · `mensageria/nucleo/ferramentas.py:1239` | `G:272` deriva retidos dos campos do snapshot. `G:283` relê ao vivo pelo classificador e agrega em `:285–288`. | E · chamada de empresa exposta por `core_client.py:131`, sem consumidor externo ligado |
| AP28 | Quem aparece sem plano, adesão ou código cadastral? | `G:1208` | **10** `U:20` · `G:1271,1284` · `mensageria/nucleo/core_client.py:421` · `mensageria/nucleo/ferramentas.py:1366,1371,1372` · `folha/export.py:946,978,982` | `G:1284–1288` usa `NULL` ou vazio literal. Um ativo não isento com código `ABC` escapa desse contador e falha no crivo TXT em `folha/export.py:978–984`. | Efeito autônomo de plano e adesão, `G:1249–1289` |

### Relatórios e Holerite

Nesta tabela, `R/` = `relatorios/`, `H/` = `holerite/`, `RV` = `relatorios/views.py`, `HV` = `holerite/views.py`, `Z` = `holerite/matriz.py`, `PE` = `folha/porta_export.py`, `HP` = `holerite/management/commands/processar_lote_holerite.py`, `HT/` = `template

[truncado em 20000 de 46914 caracteres]

## 06/12 22:53 · sessao 9744af3ff8c2 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Achado na causa 1.** As curas das causas 2 a 11 estão na cópia. O [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:1) registra a LEI-AKITA, os comandos e os REDs.

Na sonda com o colab sintético PK 1, retirar o teto implícito fechou **A6b**, 08:00–22:00, com 840 min e teto de 780. Esse é o resultado esperado por A6b. A mesma alteração fechou **C9**, 17:30–06:30 do dia seguinte, com 780 min e teto de 732. C9 exige entrada aberta e saída órfã. Passar o mesmo mapa explicitamente reproduziu as separações atuais. As duas passagens finais também responderam à troca do mapa. O alcance do teto ficou pendente. `app/ponto/tests/test_o280_bateria_da_lei.py:2346`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:632`, `app/ponto/turnos.py:1581`

**Mutantes ensaiados**

- **2–4.** Exigir `ate` no dublê, extrair só `datas_saida_orfa` e substituir o manager inteiro de C9. As sondas reproduziram `TypeError`, falhas de calendário e `AttributeError`, respectivamente. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:274`, `app/chamados/tests/e3_lu3_apoio.py:117`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:728`
- **5–8.** Retirar a guarda do modo livre devolveu 510 min em vez de 570. Recolocar `-ativa` fez o censo contar 1 contra 0. Publicar `dias` no lugar de `dias_civis` errou a data da saída e restaurar as duas projeções elevou o contador de 71 para 72. Retirar `bordas_do_realizado` do registro derrubou `CLASSIFICAR`. `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:413`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:277`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:260`, `app/core/tests/test_medida_turno_do_par.py:654`
- **9–11.** Retirar os valores padrão de `distancia` restaurou quatro B023. Trocar `_cel_ini` por `data_ini` derrubou O81. Remover a publicação da data de R1 derrubou o selo de host, e aceitar rodada vazia provocou `ZeroDivisionError` na checagem da série. `app/ponto/turnos.py:736`, `app/ponto/tests/test_o81_celula_da_competencia.py:46`, `bin/tests/test_r1_termometro_uma_medicao.sh:22`, `app/core/tests/test_r1_termometro_uma_medicao.py:50`

A bateria `manage.py test` saiu com código 1 antes de iniciar, por falta de `django.core`. A execução Django está **[nao verificado]**. Passaram 53 testes estruturais em memória, 15 testes do Resolver, o selo R1 de host e `ruff check . --no-cache --output-format concise` com Ruff 0.17.4. A execução com a versão fixada 0.16.4 está **[nao verificado]**. [Comandos e resultados](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:44) [nao verificado]

O commit ficou pendente pela proibição explícita do brief de executar `git commit` e escrever em `.git`. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:68) [nao verificado]

## 06/12 22:49 · sessao 83bc21ece254 · - · - · origem=Ronald (tmux)

A base histórica fica [nao verificado] por ficha. A c13 acumulou 683 faces `b`. Retiradas as 25 faces identificadas no anexo c5, faltam os vínculos nominais de 658 faces com ID, pergunta e classificação financeira. O relato confirma 11 perguntas novas com dinheiro na c8, mas registra apenas o agregado. Os laudos históricos são referenciados em `logs/PIRAMIDE-DOS-JUIZES/P0`, fora do material recebido. O mapa de juízes cobre o registro de autoridades e a resolução por import, sem identificar a classe `b` ou `Dinheiro?` por ficha. `p0_c5.md:17,29–41`, `app/docs/RELATO.md:672,684,719,748,766,776`, `app/docs/MAPA.md:75–82`, `app/docs/MAPA-JUIZES.md:3–11`

Passei à consolidação as 14 fichas c5 com os sítios individualizados. Os principais acréscimos foram o `getattr` do motor e a derivação própria da geração de células em H15, o teto duplicado na tela em NE2, os consumidores Python e JS em NC4, o leitor de unidade do PDF em NK25, o despacho por chaves do selo em NK26/NK27 e a conferência de vigência que falta no alerta de aplicação de convenção em NK31. `app/ponto/motor_calculo_v2.py:1533,2549–2550`, `app/ponto/management/commands/gerar_celulas.py:128–131`, `app/escala/services/fase_na_tela.py:25`, `app/escala/models.py:977`, `mensageria/nucleo/ferramentas.py:197–218,1533–1543`, `app/templates/core/_copiloto.html:232–256`, `app/folha/pdf_export.py:91–101,117–119`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:238–271`, `app/core/services/aplicacao_convencao.py:61–64`, `app/core/regua_cct.py:261–274`

Em NC3, o reexport no anexo é o reexport de um símbolo Python. O disparo demonstrado é o receptor de `post_save` de disputa fechada, com `on_commit`. A retomada por reabertura da competência fica [nao verificado]. `app/chamados/models.py:5422–5423`, `app/chamados/signals.py:126–150`, `app/chamados/services/regularizacao_ext.py:195–198`

## 06/12 22:49 · sessao c8b8c4e63630 · - · - · origem=Ronald (tmux)

Cobri as 49 fichas `Sim` de Colaboradores e API da c14 e encaminhei as coordenadas por ficha. O levantamento inclui rotas, HTML/JS, sinais e crons demonstráveis. Os leitores dos campos pelo APK e as invocações externas de comandos ficam [nao verificado]. `p0_c14.md:§3`, `app/api/urls.py:73–93`, `app/config/crons.py:364,1383,1458–1468`

- CO14 tem 255 coordenadas Python localizadas, sendo 234 linhas de chamadas diretas e 21 aplicações do decorador intermediário. Três linhas têm duas chamadas cada. `app/colaboradores/mixins.py:322,334,342,390`, `app/colaboradores/views.py:941`, `app/ponto/services/par_relampago_na_lista.py:386`, `app/ponto/views.py:931`, `app/escala/views.py:81`, `app/escala/views_wizard.py:64`, `app/folha/views_rescisao.py:27`
- CO18 identifica duas derivações da fórmula monetária do VT no painel, ambas lendo os dias úteis do juiz. `app/colaboradores/models.py:825–826,993`, `app/inteligencia/views.py:148,152,452,460`
- CO45 tem recortes distintos em lista, CSV e consulta pessoal. A lista admite cancelados e filtra empresa, tipo e estado. O CSV recebe mês e ano e exporta somente ativos. A consulta pessoal recorta por titular sem competência única. `app/colaboradores/views.py:1773–1782,1825–1839,1990–1994,2020`, `app/templates/colaboradores/beneficios_lista.html:59`
- AP28 conta código de folha ausente por `NULL` ou vazio literal. Um ativo não isento com código `ABC` fica fora desse contador e falha no crivo do TXT. `app/api/views_mensageria.py:1276–1288`, `app/folha/export.py:946,978–984`, `app/colaboradores/services/cadastro.py:53–60`
- AP12 e AP13 têm consumidores indiretos demonstráveis por estado persistido, incluindo CSV, cálculo de `chip` e guardas de substituição. O CSV acessa `assinatura` por `getattr` com nome literal e lê data e IP. `app/holerite/views.py:1086,1091–1093,1173–1174,1487`, `app/holerite/matriz.py:160,474`, `app/holerite/motor.py:439–443`

## 06/12 22:48 · sessao cba982a6730a · - · - · origem=Ronald (tmux)

Corrigi as causas 5, 6 e 9 em `app/ponto/turnos.py:630`, `app/ponto/turnos.py:1645` e `app/ponto/turnos.py:736`. O teste noturno mantém 300 minutos e 30 de pausa descontada, com o vínculo fixo explícito na fixture. O caso novo cobre duas janelas no DNA e uma pausa batida no modo duração. `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:406`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:413`

Os mutantes isolados falharam nas sondas locais.

- Retirar a guarda do modo livre devolveu 510 minutos, contra 570 esperados no espelho, E6, porta direta e grade. `app/ponto/turnos.py:637`
- Recolocar `-ativa` devolveu uma ocorrência no censo, contra zero. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:277`
- Retirar os valores padrão de `distancia` restaurou duas variáveis livres na análise por `symtable`. `app/ponto/turnos.py:736`

A bateria Django parou no import de `django.core`. O comando `ruff check . --no-cache --output-format concise` retornou 127. Resultados desses selos completos [nao verificado]. `app/manage.py:11`, `app/core/tests/test_contract_esmeril.py:22`

## 06/12 22:48 · sessao 31c8aaaec1c6 · - · - · origem=Ronald (tmux)

Conferi as 28 fichas `Sim` de Relatórios e Holerite em `p0_c14.md:37,34`, com 124 sítios enumerados no inventário parcial enviado ao agente principal. A exaustividade permanece [nao verificado], sobretudo para leitores externos e consultas ORM que compartilham registros de origens diferentes.

**HL31.** A entrada `?chip=sem_ciencia` seleciona `lido` na gaveta e exclui a mesma linha do CSV. A gaveta normaliza `chip` para `estado` e expande o badge. O CSV exige igualdade literal. Com `?estado=assinado` e `chip` ausente, a gaveta exclui `lido` e o CSV inclui. Validei ambos os casos com uma linha sintética e código extraído em memória. `app/core/filtro.py:88–91,173–192`, `app/holerite/matriz.py:368–381,472–475`, `app/holerite/views.py:425–436,1075–1077`.

**HL07.** Para um titular com primeiro recibo assinado e segundo sem assinatura, a matriz conta o titular em `sem_ciencia` e o resumo de entrega o exclui desse total. São dois predicados sobre os mesmos documentos. `app/holerite/matriz.py:154–160,247–265,472–475`.

**RL09.** Sem certificação, o comando emite `?`. O script de cobrança descarta esse valor, converte a ausência em zero e publica `FEITO`. O portão de exportação preserva a ausência e falha a tentativa. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:38–42`, `bin/gate_cobranca.sh:40–41,54–63`, `app/core/gate_cobranca.py:52–57,76–77`, `app/folha/porta_export.py:701–708,1277–1280`.

Ocorrência em produção e identidade da cópia com o hash solicitado ficam [nao verificado].

## 06/12 22:47 · sessao f275675772d4 · - · - · origem=Ronald (tmux)

**Achado na causa 1.** Na sonda com o colaborador sintético 1, retirar o fallback do template fecha A6b (`08:00–22:00`, 840 min, teto cadastrado de 780) nas duas portas do motor e no histórico. A mesma alteração fecha C9 (`17:30–06:30 +1d`, 780 min, teto da quarta de 732), cujo teste exige entrada aberta e saída órfã nas três portas. Passar o mesmo mapa explicitamente reproduz as separações atuais. O DNA explícito continua separando C9. `app/ponto/tests/test_o280_bateria_da_lei.py:2344`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:640`, `app/ponto/turnos.py:1267`, `app/ponto/turnos.py:1606`

As portas do motor passam `marcos_por_dia`; o único chamador que entrega `marcos_fecho` de fora do pareador é o histórico. O mesmo mapa alimenta as duas passagens finais. Na sonda com `07:00–20:00`, ambas fecham com o mapa vazio e mantêm o turno aberto com o teto de 720 min fornecido pelo template ou DNA. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/motor_calculo_v2.py:985`, `app/ponto/turnos.py:1577`, `app/ponto/turnos.py:2090`

Executei ambas as sondas com `PYTHONDONTWRITEBYTECODE=1 python3 -`, carregando os corpos da cópia e dublando timezone e carga. O mutante em memória substituiu `_MarcosDeFecho.get` por `return self.marcos.get(dia)`. Deixei a causa 1 pendente de decisão sobre o alcance do teto sem DNA. A execução das duas baterias Django está [nao verificado]. `app/ponto/turnos.py:1613`

## 06/12 22:47 · sessao 4339f32915b1 · - · - · origem=Ronald (tmux)

Corrigi as causas 2, 3, 4, 10 e 11. O dublê C11 aceita `ate` opcional, a fixture carrega as duas funções no mesmo namespace, o mock C9 intercepta `get` e o selo O81 confere os argumentos posicionais pela AST. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:274`, `app/chamados/tests/e3_lu3_apoio.py:117`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:728`, `app/ponto/tests/test_o81_celula_da_competencia.py:40`

O selo R1 de publicação passou para o host. A checagem da série pura permanece no Django. `bin/tests/test_r1_termometro_uma_medicao.sh:20`, `app/core/tests/test_r1_termometro_uma_medicao.py:50`

- O Resolver passou 15 testes via `unittest`. Os dois métodos C11 de calendário passaram. O mutante que carrega só `datas_saida_orfa` falhou nos cinco subcasos. `app/ponto/tests/test_resolver_passa_na_frente.py:116`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:55`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:415`
- Com `_hoje` extraído por AST e fuso dublado, C11 executou 33 testes. Passaram 31 e os outros dois pararam no import de `django.template`. O mutante que exige `ate` falhou nos dois subcasos selecionados com `TypeError` na chamada do PDF. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:718`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:820`, `app/relatorios/pdf_espelho.py:250`
- Em memória, o mutante de C9 que restaura o patch do manager inteiro reproduziu `AttributeError`. O mutante O81 que troca `_cel_ini` por `data_ini` falhou no selo corrigido. `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:728`, `app/ponto/tests/test_o81_celula_da_competencia.py:44`
- O selo host passou. Retirar a atribuição de `med['R1']` manteve `5/10` e apagou a data publicada, fazendo o selo falhar. O teste puro falhou quando o mutante passou a aceitar `comparados=0`. `bin/tests/test_r1_termometro_uma_medicao.sh:22`, `bin/gerar_estado.py:94`, `app/core/placar_estrutural.py:59`

`python3 manage.py test --settings=config.settings_test …` parou por falta de `django.core`. Os seis testes F1a executados diretamente pararam por falta de `django.template`. A execução Django permanece [nao verificado]. `app/manage.py:11`, `app/ponto/tests/test_resolver_f1a_grade.py:23`

## 06/12 22:42 · sessao 7961137fa2f5 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: revalidar a c7 sem crontab do host apos o pouso da trilha A da CRON-NAO-CABE-SOMBRA-87-MIN | onde: app/docs/BACKLOG.md:875

### 1. Vizinho, piso e dependências

- **05:25 é `pre_fechamento --apply`**, cron diário da madrugada que escreve a pauta de bloqueios do DP. **04:05 é `PISO_DEPOIS_DO_DUMP`**, após o backup das 04:00 que fornece o dump do dia. `VIZINHO_SOMBRA` alimenta a derivação de `sombra.sh`, com dois minutos de tolerância. `app/config/crons.py:182` `app/config/crons.py:219` `app/config/crons.py:282` `app/config/crons.py:350` `app/config/crons.py:406` `app/folha/management/commands/pre_fechamento.py:7`
- **A corrente existente depende do fim de `processar_cartorio`.** Conferi na declaração da cópia que `corrente('pre_fechamento')` é vazia e que nenhuma entrada declara `depende` dele. `cron_run.sh` pode gravar `logs/fim/pre_fechamento.-.<dia>` em rc 0 ou 2. O primeiro elo do cartório, `apurar_furos_diarios`, espera os carimbos do cartório por empresa. O minuto do pré-fechamento entra no render, na ordem do bloco ensaiado, no placar e no diagrama. `app/config/crons.py:1564` `app/config/crons.py:1864` `app/config/crons.py:1898` `app/config/crons.py:1944` `app/config/crons.py:1974` `bin/cron_run.sh:22` `bin/encadeado.sh:84` `app/core/management/commands/pipeline_placar.py:39` `app/core/management/commands/gerar_diagrama.py:164`
- **Os portões leem sinais distintos.** `deploy_agendado.sh` agenda a hora recebida em `/etc/cron.d` e grava o `.done` da fatia. O portão de publicação em `deploy.sh` chama `sombra.sh --conferir`, que exige o carimbo **de hoje e `OK`** e verifica se o banco de ensaio responde. A janela **06:00–07:30**, com bordas inclusas, é a do portão do Codex quando já há outra vaga viva. Ele consulta o relógio e `/health/`. Nenhum desses trechos consulta o minuto de `pre_fechamento`. `bin/deploy_agendado.sh:49` `bin/deploy_agendado.sh:73` `bin/deploy.sh:132` `bin/sombra.sh:542` `bin/codex_pergunta.sh:712` `bin/codex_pergunta.sh:735`

### 2. Prazo, obra dona e saída da CRON-15

**Prazo duro até 12/12/2026 às 23:59, horário de São Paulo.** O item dono é **`CRON-NAO-CABE-SOMBRA-87-MIN`**, com a prorrogação vinculada a `CRON-15-SOMBRA-CABE` e `SOMBRA-DA-VIRADA`. A marca cobre 15 testes nomeados. No install ela só preserva a sombra se houver exatamente uma linha ativa correspondente no host e se a linha reproduzida coincidir com a original. `app/core/tests/marca_cron15.py:7` `app/core/tests/marca_cron15.py:30` `app/core/tests/marca_cron15.py:55` `app/core/management/commands/crons.py:93` `app/core/management/commands/crons.py:116` `app/docs/BACKLOG.md:2399` `app/docs/BACKLOG.md:2400`

O **CORTES** registra a decisão original de medir e encurtar na origem, com sombra incremental por comando enquanto a cura de escala não pousasse. O **BACKLOG** registra a saída posterior e explícita da marca: **a trilha A move `pre_fechamento` e `health_crawl` para depois de 05:34 e retira a CRON-15 inteira no mesmo pouso**. A trilha B troca o horário fixo desses dois pelo fim comprovado da sombra. O **RELATO** registra o despacho das duas trilhas e o aval está transcrito no `PROMPTS`. `app/docs/CORTES.md:494` `app/docs/BACKLOG.md:874` `app/docs/BACKLOG.md:875` `app/docs/BACKLOG.md:876` `app/docs/RELATO.md:2042` `app/docs/PROMPTS.md:3531`

### 3. Origem do vermelho e candidatas

A cura de origem cabe à **`CRON-NAO-CABE-SOMBRA-87-MIN`**, que já está aberta. Esta obra de selos verifica o crontab que a candidata consegue renderizar. O item 5 da PARADA dá ao Code a decisão técnica dos minutos, e `app/config/crons.py` cabe ao Opus construtor. Na cópia, reproduzi a recusa do render puro e da função usada pelo install com entrada vazia, executada isoladamente. Com **5.188 s**, o cálculo dá **05:25 − 2 min − 87 min = 03:56**, nove minutos antes do piso. A recusa acontece antes de sair um crontab completo. `app/docs/BACKLOG.md:875` `app/docs/BACKLOG.md:1188` `app/docs/RELATO.md:778` `.claude/skills/paradas-e-avais/SKILL.md:40` `bin/codex_pergunta.sh:283` `app/config/crons_duracao.json:78` `app/config/crons.py:266` `app/core/management/commands/crons.py:93`

| Candidata | Efeito e leitores |
|---|---|
| **Trilha A — reencaixe e retirada da marca** | O aval manda passar de **05:34**. A c6 da obra de cron registrou `pre_fechamento` **05:25 → 05:35 (+10 min)** e `health_crawl` **05:30 → 05:37 (+7 min)**. Mover só o pré-fechamento deixaria o health às 05:30 como vizinho efetivo, ainda cedo demais. Leem a grade o render, os contratos A5/B6, a sombra, o placar e o diagrama. O RELATO registra reencaixes posteriores, inteira verde e Opus final aprovando a c14, com pouso ainda na fila naquele registro. Os minutos finais instalados estão [nao verificado]. `app/config/crons.py:266` `app/docs/RELATO.md:2055` `app/docs/RELATO.md:1062` `app/docs/RELATO.md:998` `app/docs/RELATO.md:1001` |
| **`SOMBRA-DA-VIRADA` — antecipar o ensaio** | A volta registrada moveu `sombra.sh` de **04:11 para 00:13 (−3 h 58 min)** com `--dump-agora`, e inicialmente moveu `noturno.py` de **02:48 para 04:53 (+2 h 05 min)**. Uma volta posterior registrou render do noturno às **05:02**. A mudança antecipa o carimbo consumido pelo deploy e afeta os leitores da grade e da janela da esteira. O RELATO registra a virada incorporada à candidata da trilha A. `app/docs/RELATO.md:2418` `app/docs/RELATO.md:2428` `app/docs/RELATO.md:1065` `app/docs/RELATO.md:2072` `bin/sombra.sh:327` `bin/trava.sh:22` |
| **Trilha B — disparar pelo fim da sombra** | `pre_fechamento` e `health_crawl` passam a executar após o fim com carimbo **OK do dia**, sem deslocamento fixo. O recorte registrado mantém `calcular_metricas` e o eval fora da corrente. O consumidor passa a depender do fato de fim, e o desenho precisa distinguir esse OK do carimbo genérico de `cron_run.sh`, que aceita rc 2. A construção em `crons.py` vem depois do pouso de A. `app/docs/BACKLOG.md:876` `app/docs/RELATO.md:2064` `bin/cron_run.sh:19` `bin/sombra.sh:542` |
| **Encurtar na origem / portão por comando — caminho original** | A cura de escala previa N1 e `lavrar_he_pendente`, sem mover cron. Com a grade da cópia, a sombra precisa cair de **5.188 s para no máximo 4.680 s** no orçamento (**508 s a menos**, p95 bruto de até **3.120 s**). O portão incremental mudaria a cobertura exigida pelo deploy para os comandos tocados pela fatia. O BACKLOG registra as duas otimizações como pousadas, mas a duração versionada da cópia ainda recusa o render. `app/docs/CORTES.md:494` `app/docs/BACKLOG.md:874` `app/docs/BACKLOG.md:903` `app/docs/BACKLOG.md:904` `app/docs/BACKLOG.md:906` `app/core/tests/marca_cron15.py:32` `app/config/crons_duracao.json:78` |

### 4. Fonte do host no `bwrap` e veredito da c7

**A bateria da cópia não fornece um crontab do host.** O `bwrap` monta `/` em leitura e sobrepõe a árvore viva com a candidata. Portanto, o backup `logs/crontab_backup_*.txt` escrito antes de um install fica sob o caminho sobreposto e, mesmo fora dele, é uma captura anterior à instalação. A bateria não monta nem injeta um espelho ou render gravado. A montagem de `/` também não prova que o spool esteja ilegível em todo host. A leitura efetiva do spool e o hook instalado ficam [nao verificado]. O `pre-push.sh` versionado explicita que não roda a pasta inteira de selos. `bin/suite_impacto_host.sh:26` `bin/suite_impacto_host.sh:38` `bin/suite_impacto_host.sh:47` `bin/crons.sh:35` `.gitignore:53` `bin/pre-push.sh:12`

**O selo deve continuar vermelho com entrada vazia até a cura de origem.** No anexo c6, `host_vazio` deu **rc 1**, `host_real` deu **rc 0** pela preservação da linha, e a matriz de **25 casos** deu **rc 0** incluindo a recusa esperada sem host. A cópia disponível ainda contém o selo anterior, que lê `crontab -l` diretamente. A execução da c6 vem dos anexos. O hash da wt, a suíte inteira sob `bwrap` e o estado publicado ficam [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:30` `app/docs/RELATO.md:778` `app/core/management/commands/crons.py:97` `bin/suite_impacto_host.sh:13`

## 06/12 22:38 · sessao 3f8b668df938 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: completar o censo estático dos leitores financeiros | onde: app/docs/MAPA.md:80

# PIRAMIDE-DOS-JUIZES · P0 c14 · r.md

**Fechei os 816 candidatos dos 12 módulos.** O delta foi **198 `a`, 348 `b` e 270 `c`**. O acumulado final é **1.258 `a` + 1.031 `b` + 2.055 `c` + 0 sem classe = 4.344**. Os três SHA-256 históricos coincidiram. O `r.md` está no corpo da resposta, em cumprimento à regra de só leitura. `p0_c5.md:15`, `p0_c5.md:29–41`, `p0_c13.md:5`, `app/core/medida_turno_do_par.py:231`, `app/docs/PROMPTS.md:3602`

**Achado de código.** O CSV de holerites se apresenta como exportação do filtro atual. A lista da gaveta aplica o filtro composto, enquanto o CSV seleciona por igualdade de `chip` com o estado. Os predicados podem selecionar populações diferentes. A ocorrência em produção fica [nao verificado]. `app/holerite/views.py:425–436`, `app/holerite/views.py:1068–1083`

## 1. Reprodução e cobertura

Executei o predicado, o recorte e os manifestos das seções fornecidas da c4 e da c5 em `python3 -B -`, com o script pelo stdin. Usei `ARVORES` para o identificador raspado. O resultado teve **796 arquivos Python e 4.344 chaves distintas** por caminho, linha, coluna AST e símbolo qualificado. A identidade Git da cópia com `209540555c67af30ad5a68e520774c879afd1cd0` fica [nao verificado]. `p0_c5.md:15–17`, `app/core/medida_turno_do_par.py:231`, `app/core/juizes.py:190`, `app/docs/RELATO.md:672,708`

| TSV reproduzido | SHA-256 calculado | Referência |
|---|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` | `p0_c5.md:15` |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` | `p0_c5.md:15` |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` | `p0_c5.md:15` |

| Etapa | `a` | `b` | `c` | Sem classe | Total | Evidência |
|---|---:|---:|---:|---:|---:|---|
| c5 executada | 319 | 59 | 1.167 | 2.799 | 4.344 | `p0_c5.md:15–17`, `app/docs/RELATO.md:684` |
| c8 recomposta, delta 401/20/289 | 720 | 79 | 1.456 | 2.089 | 4.344 | `p0_c5.md:23–24`, `app/docs/RELATO.md:719` |
| c10 recomposta, delta 19/66/4 | 739 | 145 | 1.460 | 2.000 | 4.344 | `app/docs/RELATO.md:748` |
| c12 recomposta, escala 68/139/51 e core 37/43/96 | 844 | 327 | 1.607 | 1.566 | 4.344 | `p0_c5.md:25,27`, `p0_c13.md:5` e quadro da seção 1 |
| c13, delta 216/356/178 | 1.060 | 683 | 1.785 | 816 | 4.344 | `p0_c13.md:5`, `p0_c5.md:26`, `app/chamados/juizes.py:241` |
| **c14, delta 198/348/270** | **1.258** | **1.031** | **2.055** | **0** | **4.344** | Manifestos abaixo, `p0_c5.md:29–41` |

Reexecutei a contagem do manifesto c13. Suas **750 coordenadas distintas, em 96 arquivos**, coincidiram com todo o saldo c5 de `chamados/`. O SHA-256 de `caminho:linha\n`, com caminho relativo a `app/` e ordenação lexicográfica, foi `9130cfc0639a31463e0db6664c1d0e6bef1c00cc30c7efdc7617013573754723` nos dois conjuntos. Para c8, c10 e c12, a recomposição usa os deltas fornecidos. A auditoria das decisões individuais dessas voltas e a comparação com o texto integral das fichas c1–c3, c10 e c12 ficam [nao verificado]. `p0_c5.md:23–27`, `p0_c13.md:5`, `app/docs/RELATO.md:719,748`

| Módulo | Arquivos com saldo c13 | Novos `a` | Novos `b` | Novos `c` | Decididos | Saldo final | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| `colaboradores/` | 41 | 67 | 110 | 51 | 228 | 0 | `p0_c5.md:30` |
| `api/` | 8 | 57 | 46 | 45 | 148 | 0 | `p0_c5.md:29` |
| `relatorios/` | 20 | 25 | 38 | 50 | 113 | 0 | `p0_c5.md:37` |
| `holerite/` | 11 | 15 | 43 | 42 | 100 | 0 | `p0_c5.md:34` |
| `ferias/` | 9 | 21 | 44 | 28 | 93 | 0 | `p0_c5.md:33` |
| `pautas/` | 10 | 10 | 27 | 18 | 55 | 0 | `p0_c5.md:36` |
| `comunicados/` | 3 | 0 | 15 | 5 | 20 | 0 | `p0_c5.md:31` |
| `config/` | 2 | 0 | 4 | 18 | 22 | 0 | `p0_c5.md:32` |
| `inteligencia/` | 8 | 3 | 12 | 8 | 23 | 0 | `p0_c5.md:35` |
| `tenants/` | 5 | 0 | 6 | 1 | 7 | 0 | `p0_c5.md:38` |
| `tools/` | 1 | 0 | 0 | 2 | 2 | 0 | `p0_c5.md:39` |
| Direto em `app/` | 2 | 0 | 3 | 2 | 5 | 0 | `p0_c5.md:40` |
| **Total c14** | **120** | **198** | **348** | **270** | **816** | **0** | `p0_c5.md:29–41` |

Validei, módulo a módulo, que caminhos e linhas são únicos e que a união `a ∪ b ∪ c` coincide exatamente com o saldo nominal c5 herdado na c13. O SHA-256 das 816 linhas `caminho:linha\n` é `a755391c162909f96e997e7f1887c51d181c7554ff25f24ff0ae163715d4e7f9`. Incluindo a classe, no formato `caminho:linha<TAB>classe\n`, é `61aaa562df16da57339093b7480eae472c8ece7a9ed6a7a430249f14f447159c`. Ambos usam caminho relativo a `app/` e ordenação lexicográfica. **3.528 herdados + 816 decididos = 4.344.** `p0_c5.md:17,23–41`, `p0_c13.md:5`, `app/core/medida_turno_do_par.py:231`

## 2. Manifesto das 816 decisões

`a` cobre faces, composições e delegações de perguntas inventariadas. `b` exige diferença de universo, resposta ou efeito. `c` cobre execução mecânica, carga, formato, instrumentação e ensaio. Por exemplo, a edição comum de férias delega às guardas já inventariadas, a edição administrativa tem alcance próprio e o tripwire mede a divergência. Cada linha abaixo traz as coordenadas `a | b | c` do arquivo. Dentro de cada módulo, acrescente `.py` ao nome. `M/` expande para `management/commands/` e `S/` para `services/`. `p0_c5.md:17,43`, `app/core/juizes.py:190`, `app/ferias/views.py:471,708,744`, `app/ferias/management/commands/tripwire_status_ferias.py:26`

```text
[colaboradores]
fcm -|33|-
legenda_calendario -|-|43
M/backfill_municipio_posto -|44|26
M/backfill_plataforma_fossil -|43|35
M/corrigir_escala_retroativa -|53,90,164|-
M/diagnostico_login -|12|-
M/efetivar_desligamentos_agendados 32|-|-
M/fechar_vinculo_de_desligado 33|-|-
M/importar_telefones_nexti -|-|12,16
M/marcar_feriado_do_posto 103|41|-
M/normalizar_identificadores -|26|-
M/pauta_aparelhos_compartilhados -|42|-
M/regerar_senhas_iniciais -|21|-
M/seed_municipios -|-|10
M/sincronizar_feriado_admin -|20|13
M/tripwire_vinculo_orfao -|-|42
mixins 184,339|86,110,126,154,200,238,269,300,322,390|-
models 444|12,411,465,515,930,993|164,205,591,638,977,982
painel_cell 11|-|75
S/aparelho -|16|59
S/cadastro 109|53,63,78,84|100
S/calendario 61,106,141,177,185,218,451|-|274,286,959
S/colaborador 84,94,126,140,184|55,110,164|105
S/conta_bancaria -|8|-
S/detalhe 10|-|-
S/drawer 17|-|-
S/estrutura -|67|18,36,99
S/feriado_do_posto 47,149,389|60,74,137,179,192,207,241,269,296|226,432,439
S/ficha 99|-|27,31,44,61,67,79,255,275
S/geofence_raios -|35|78
S/historico_vinculo -|-|7
S/pos_vinculo 56|17|-
S/senha_provisoria -|7|-
S/situacao_exibida 40,53,69|-|-
S/situacional 65|26,34,56|16
S/troca_pelo_chat 50,64|18,41|11,37
S/vinculo 171,482,1097|152,453,508,583,677,759,829,872,937,1008,1132|29,47,1056,1061
signals -|10,51,87,106|-
telefone -|17|-
views 24,219,269,329,399,483,503,576,621,657,684,707,980,1076,1449,1497,1518,1538,1739,2030,2115,2138,2289,2506,2558,2657,3056,3102,3122|152,511,584,637,740,902,940,944,953,1169,1311,1552,1569,1586,1609,1629,1651,1678,1696,1754,1862,1913,1970,1984,2015,2068,2149,2212,2244,2253,2365,2419,2444,2844,2922,3142,3167,3215,3239|419,764,926,3156,3197,3206
views_fase 36,118|-|29

[api]
corpo_recebido -|45|-
credencial -|56,87,105|71,153,187,201
foto_recebida -|48,64,99|-
hora_do_aparelho -|124|72,85,98,156,189
login_helpers -|86,114,123,169|76,101,105
views 16,210,258,290,381,905,1313,1327,1554,2090,2190,2523,2585,2673,2826,2963,2986|65,79,138,394,846,972,1214,1257,1660,1895,1918,2283,2422,2487,2515,2712,2888,3066|59,62,269,1180,1402,1875,2035,2228,2451,2468,2647,3020
views_core 13,194,244,276,365,1139,1276,1299|56,133,378,828,857,996,1025,1201|255
views_mensageria 145,390,524,656,677,776,974,994,1115,1140,1177,1314,1357,1408,1512,1533,1559,1589,1624,1653,1674,1704,1778,1789,1815,1838,1936,1982,2022,2069,2145,2206|166,427,478,696,859,1208,1300,1739|33,94,116,307,353,556,583,911,922,1055,1281,1438,1466,1493,1639,1664,1729,1857,1879,1897

[relatorios]
cartao_pela_celula 27,55,73,119,146,189,268,289|204|-
dia_da_frota -|25|20
furos 36,53,192|17,105|176
furos_pdf -|-|25,73
lote_espelho -|49,66,83,150,188|117,170,177
M/cartao_x_txt_divergentes -|26|-
M/diff_extrato_parcial -|-|33
M/gerar_cartoes_em_lote -|-|33,47
M/pdf_x_espelho_divergentes -|-|35
M/selo_leitores_no_mesmo_numero -|43,70|59
M/vinculo_do_dia_divergentes -|-|32,77
models -|150|76,145
pdf_base -|-|92,106
pdf_chamados -|-|25,158
pdf_espelho 174,727,767|777|135,320,334,346,401
pendencias -|17,48,65,120,135|33,40,61,103
services 298|15,51,124,190|101,139,146,325
utils_audit -|-|11,23,31
views 63,135,404,456,1378,1657|21,186,255,347,505,656,750,926,1026,1075,1105,1210,1356,1490,1570|28,838,862,1319,1345,1387,1413,1426,1451,1456,1533,1632,1647
views_pend 14,54,75,88|-|36

[holerite]
comprovante -|105|24,41,54,82,110
link_temporario -|38|-
M/backfill_empresa_folha -|-|21
M/enviar_holerites_em_lote -|37|27
M/lembrar_holerites -|35,61,123|28
M/processar_lote_holerite -|48|36,76
matriz 24,220,280|52,59,80,104,138,455|213,421,495,502
models -|68,272|63,267
motor -|60,85,124,175,181,200,261,312,414|191,517,533
servicos 24,145|51|-
views 38,101,193,249,412,602,731,1395,1420,1537|339,550,619,678,846,868,891,1068,1142,1216,1234,1274,1440,1470,1492,1582,1657,1727|333,442,721,747,779,813,914,949,964,974,1010,1023,1052,1101,1251,1298,1345,1375,1560,1568,1611,1622,1766

[ferias]
M/alertar_retornos -|9|-
M/listar_ferias_dp -|-|26,46,89
M/pautas_de_ferias 96|99,145|106,111,122,130
M/realinhar_concedidos_ferias -|101,110|44,63,67,76,81
M/tripwire_status_ferias -|-|26
models 255,264,334,396|166,233,241,245,340,344,351,539|543
services 49,256,273,367,405,940|180,220,243,416,504,556,694,748,805,813,829,864,895,917|73,135,172,460,629
situacao 68,115|72,102,138,309|131
views 289,349,372,708,833,884,915,1024|24,108,133,246,421,471,575,639,761,795,852,938,983|16,145,383,431,494,718,783,872

[pautas]
context_processors 16|-|-
M/lavrar_pautas 42|-|-
M/pauta_dia_em_aberto -|76|26,46
M/pauta_folga_nao_definida_exportada -|48|-
M/pauta_pago_x_devido_exportada -|74,98,143,235,249|279
M/suporte_hasner 127,143|69,117|52,59
models -|-|136,173
semanal -|139,171,202|69,76,102,149
services 256,396,434|42,51,72,98,113,176,215,227,279,304,327,334,378,474|105,126,367,415,424
views 29,37,72|16|22,129

[comunicados]
models -|49,59|-
services -|11,43,53,85|36
views -|32,41,59,105,139,168,180,194,207|16,73,82,94

[config]
crons -|245,1867,1875,1961|24,29,36,92,96,102,146,1539,1543,1549,1921,1928,2359,2364,2395,2403
esteira -|-|22,39

[inteligencia]
calculadores 185,304|11,114,242|-
M/calcular_scores -|19,30|-
M/gerar_alertas -|21|-
M/lavrar_fabrica -|-|32
M/lavrar_jornada_lixo -|-|37
metricas -|-|24,36
resumo -|-|10,18
views 14|25,32,55,202,445,496|419,432

[tenants]
bootstrap -|13|-
cron -|13|-
M/criar_cliente -|-|20
services -|5|-
views -|8,25,43|-

[tools]
check_frontend_urls -|-|40,69

[app]
manage -|-|7
sse_server -|18,31,60|51
```

## 3. Fichas das 348 faces `b`

Cada coordenada de juiz na tabela corresponde a uma face `b` do manifesto. Agrupei faces relacionadas na mesma ficha e qualifiquei por ramo quando o caminho financeiro muda. `J` é `app/core/juizes.py` e `E` é `app/folha/export.py`. **JUIZES?** indica ausência de destino exato em todas as faces e aponta o vizinho quando há um. Caminhos do juiz partem do módulo da subseção. Caminhos de outros módulos partem de `app/`, salvo `bin/` e `mensageria/`. `NV` significa **[nao verificado]**. O tamanho é o dos sítios estáticos indicados. Usei **Sim** para lançamento, recálculo, guarda ou conferência financeira demonstrados no código. `app/core/juizes.py:190,338–362`, `app/docs/PROMPTS.md:3602`, `app/docs/MAPA.md:75–80`, `app/folha/porta_export.py:723–749`

### Colaboradores · 110 faces

`V` é `app/colaboradores/views.py`. `S/` e `M/` conservam as expansões do manifesto. `app/colaboradores/views.py:24`, `app/colaboradores/services/vinculo.py:53`

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|---|---|---|
| CO01 | Quando limpar o token e gravar motivo? | Push | 3 | `fcm.py:33` | — | C0, alvo, motivo e token | — | — | Não, higiene do canal | — | [nao verificado]
| CO02 | Que posto sem município tem correspondência inequívoca? | Feriado | 2/3 | `M/backfill_municipio_posto.py:44` | `J:321` | C0/C1, UF, nome normalizado e divergência | `M/backfill_municipio_posto.py:93`, `S/estrutura.py:62,106`, `S/vinculo.py:967` | `V:845,888` | Sim, regeneração do posto | 1 comando, 1 escritor |
| CO03 | Que plataforma corrige o cadastro antigo? | Aparelho | 2/3 | `M/backfill_plataforma_fossil.py:43` | — | C0, último aparelho ativo | — | — | Não, metadado | — |
| CO04 | Quando cabe correção retroativa e até onde regenerar? | Escala | 3 | `M/corrigir_escala_retroativa.py:53,90,164` | `J:352,1341` | C0–3, vigência, entrega, âncora e previsão | `M/corrigir_escala_retroativa.py:156,185,229,238`, `escala/services/propositor.py:765` | `S/vinculo.py:325,341` | Sim, regeneração e reconciliação | 1 comando |
| CO05 | Que cadastro entra no diagnóstico que troca credencial ou na regeneração de senha? | Acesso | 3 | `M/diagnostico_login.py:12`, `M/regerar_senhas_iniciais.py:21` | — | C0, alvo, escopo e modo | — | — | Não, credencial | — |
| CO06 | Que opções permitem marcar, sugerir ou retomar feriado? | Feriado | 3 | `M/marcar_feriado_do_posto.py:41` | `J:322` | C0–2, exclusão entre opções e reexecução | `M/marcar_feriado_do_posto.py:103,122`, `S/feriado_do_posto.py:354,370` | `S/feriado_do_posto.py:269` | Sim, guarda da marca que regenera | 1 comando |
| CO07 | Que lote de identificadores pode ser saneado? | Cadastro | 3 | `M/normalizar_identificadores.py:26` | — | C0, validade, colisão e aplicação | — | — | NV | — |
| CO08 | Quando aparelhos compartilhados entram na pauta? | Aparelho | 3 | `M/pauta_aparelhos_compartilhados.py:42` | `J:1074` | C0–2, evidência, corte e autoria | — | — | Não na publicação | — |
| CO09 | Qual cargo administrativo muda o regime do feriado? | Feriado | 1 | `M/sincronizar_feriado_admin.py:20` | `J:322` | C0, catálogo normalizado | `M/sincronizar_feriado_admin.py:63,73`, `escala/models.py:920`, `S/feriado_do_posto.py:188,201` | `S/feriado_do_posto.py:192` | Sim, chave do vínculo | ≥4 sítios |
| CO10 | Como aliases, grupos e precedência determinam o perfil eficaz? | Permissão | 1/2 | `mixins.py:86,110,126,154` | `J:1074` | C0/C1, prioridade e fallback | `mixins.py:184,209,247`, `V:406`, `S/troca_pelo_chat.py:72`, `escala/regua_defesa.py:319` | `chamados/utils.py:59` | Sim, autorização de ato sobre vínculo | ≥6 sítios |
| CO11 | Que pessoa e posto estão no alcance do perfil? | Permissão | 2 | `mixins.py:200,238` | `J:1074` | C0–2, função, posto e praça | `mixins.py:259`, `ponto/services/par_relampago_na_lista.py:407`, `folha/views_rescisao.py:30,38,46,54,64,91,109` | `escala/views.py:538` | Sim, ato de ponto e conferência rescisória | ≥9 sítios |
| CO12 | Quando trocar senha e quais etapas de ingresso faltam? | Acesso | 1/2 | `mixins.py:269`, `models.py:411` | — | C0, autenticação, flag e etapas | — | — | Não, ingresso | — |
| CO13 | Quando disputa ativa veta POST? | Disputa | 3 | `mixins.py:300` | `J:301,1074` | C0/C2, porta, alvo e disputa | `V:1448,1496,1517,1695,1861,1969` | `chamados/juizes.py:2326` usa outra guarda | Sim, guarda de transferência e benefício | 6 decoradores |
| CO14 | Que permissão ou padrão de competência autoriza o ato? | Permissão | 1/2 | `mixins.py:322,390` | `J:1074` | C0/C1, permissão, superusuário e mapa | `V:158,2375`, `signals.py:30`, `ponto/services/par_relampago_na_lista.py:407` | `mixins.py:339` delega | Sim, isenção e ponto | ≥1 por face |
| CO15 | O identificador passa pelo crivo cadastral? | Cadastro | 1 | `models.py:12` | — | C0, formato e validação | — | — | NV para efeito autônomo | — |
| CO16 | Que salário-base vigora na data e quando as faixas colidem? | Salário | 1/2 | `models.py:465,515` | — | C0 direto, início na leitura e dois extremos no crivo | — | — | NV para consumo pela folha | — |
| CO17 | Quando o dispositivo exige posto e quando conservar ou mudar o pareamento? | Aparelho | 1/3 | `models.py:930`, `S/aparelho.py:16` | `J:1221` | C0, tipo, titular e registro anterior | `api/views.py:2733–2773`, `S/aparelho.py:33,43–54` | `api/views_core.py:1046–1086` | Sim no ramo que grava a chave lida na batida, `api/views.py:481–485` | 2 portas de pareamento |
| CO18 | Quantos dias úteis multiplicam o custo de VT e VA? | Benefício | 2 | `models.py:993` | `J:321` | C0/C1, mês e feriado local opcional | `models.py:825`, `V:2235`, `inteligencia/views.py:148,452`, `templates/colaboradores/linhas_transporte.html:59` | `inteligencia/views.py:152,460` | Sim, estimativa de custo | 5 sítios citados |
| CO19 | Que código identifica o trabalhador no TXT? | Exportação | 1 | `S/cadastro.py:53` | `J:339` | C0, código cadastrado | `V:1180,1341`, `E:982,984` | `E:978` distingue ausência | Sim, guarda do TXT | 3 chamadas |
| CO20 | Que dados barram o cadastro ou geram pendência? | Cadastro | 1/2 | `S/cadastro.py:63,78,84` | `J:1154` | C0, operação, campo, alias e vazio | `V:1190,1361,1434,3293`, `S/cadastro.py:121,130` | `E:978,982` criva código | Sim na guarda de admissão. Efeito da pendência isolada NV | ≥1 por ramo citado |
| CO21 | Que alteração de situação e campos pode ser gravada, inclusive em lote? | Cadastro | 3 | `S/colaborador.py:55,110,164` | `J:285` | C0/C1, matriz de campos e releitura sob trava | `S/colaborador.py:91,129,143,169,180,190`, `ponto/views.py:2583`, `E:972` | `S/colaborador.py:195` | Sim, situação e cadastro financeiro | ≥1 por face |
| CO22 | Quem pode gravar conta nova ou registrar a anterior? | Conta | 3 | `S/conta_bancaria.py:8`, `V:1696` | `J:1162` | C0/C1, existência, titular, permissão e campos | — | — | NV para uso em pagamento | — |
| CO23 | Quando a escrita de posto recusa marca ou reavalia município? | Feriado | 3 | `S/estrutura.py:67` | `J:321,322` | C0/C1, campo exclusivo e município anterior | `V:888`, `S/estrutura.py:59,62,78`, `S/vinculo.py:967` | `S/estrutura.py:99` | Sim, dono do feriado e regeneração | 1 chamada da view |
| CO24 | Quando feriado no posto afasta cobrança? | Feriado | 2 | `S/feriado_do_posto.py:60` | `J:321,322` | C0/C1, posto, marca e dia | `ponto/management/commands/detectar_ausencias.py:631` | `S/feriado_do_posto.py:352` retrata | Sim, emissão e retenção | 1 chamada |
| CO25 | Que amostra recomenda operar ou fechar em feriado? | Feriado | 2/3 | `S/feriado_do_posto.py:74,137` | `J:321,322` | C1/C2, célula, posto, lâmpadas e diferença | — | — | Não na proposta. Uso humano NV | — |
| CO26 | Que cargo, ciclo e vínculo recebem a marca, e com qual chave? | Feriado | 1/2 | `S/feriado_do_posto.py:179,192,207` | `J:322` | C0/C1, cargo, ciclo, posto e vigência | `S/feriado_do_posto.py:223,291,368,370`, `S/vinculo.py:1128,1162` | `escala/models.py:920` | Sim, chave e regeneração | ≥1 por face |
| CO27 | Que chamados e vínculos entram na aplicação e na retomada da marca? | Feriado/disputa | 2/3 | `S/feriado_do_posto.py:241,269,296` | `J:299,321` | C0–3, dia, dono, município e releitura | `S/feriado_do_posto.py:284,331,350,354,370,378,418`, `M/marcar_feriado_do_posto.py:122` | `S/feriado_do_posto.py:389` é prévia | Sim, retratação e regeneração | ≥1 por face |
| CO28 | Que raios, senhas, plataformas e LEDs entram nas listas? | Diagnóstico | 2/3 | `S/geofence_raios.py:35`, `S/senha_provisoria.py:7`, `S/situacional.py:26,34,56` | `J:750,753` | C0–2, raio, janela, flags, presença e aparelho | — | — | Não nas listas | — |
| CO29 | Que adesão pode fechar após batida no período? | Chamado | 3 | `S/pos_vinculo.py:17` | `J:296,302` | C0–2, categoria, vida, data e batida | `ponto/signals.py:261`, `S/pos_vinculo.py:95` | `chamados/services/adesao.py:46` | Sim, fecho e retenção | 2 chamadas |
| CO30 | Que templates o chat oferece e quando exige início? | Escala | 2/3 | `S/troca_pelo_chat.py:18,41` | `J:1341` | C0/C1, 

[truncado em 20000 de 69787 caracteres]

## 06/12 22:37 · sessao 70690a22645b · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 82 | proximo: corrigir a expansão do teto e os dublês, recuperar a cauda e repetir o recorte | onde: app/ponto/turnos.py:1264

O anexo permite atribuir causa a **79 ocorrências**: 36 erros e 43 falhas, contando cada subteste como uma ocorrência. Das três falhas restantes no total informado, uma tem apenas o início do cabeçalho, `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve`, e duas ficaram fora do trecho. As três causas finais estão **[nao verificado]**. O relatório da suíte inteira do main também está **[nao verificado]**. Entrego o conteúdo de `r.md` nesta resposta, em modo somente leitura. `app/ponto/tests/test_resolver_passa_na_frente.py:507`

As referências marcadas **c5** usam a numeração do lado `+` do diff ou do traceback. As demais usam a cópia disponível. As curas abaixo são propostas para c6. O resultado de uma nova rodada está **[nao verificado]**.

## Causas e curas mínimas

### 1. Teto do template passou a separar pares antes fechados — 18 falhas, tipo (a) [nao verificado]

| Arquivo de teste | Qtde. | Prova no assert final | [nao verificado]
|---|---:|---|
| `app/ponto/tests/test_avancados_grade.py:72` | 1 | `_enviar_push_nivel3` foi chamado uma vez. O caso bate entrada às 19h e saída às 12h do dia seguinte, 17 h para uma escala de 12 h. `app/ponto/tests/test_avancados_grade.py:31`, `app/ponto/tests/test_avancados_grade.py:53` |
| `app/ponto/tests/test_bordas_realizado.py:41` | 1 | `diag` veio `None` para 07:06–23:03. O diagnóstico depende de um turno fechado que marque `.longo`. `app/ponto/tests/test_bordas_realizado.py:35`, `app/escala/regua_defesa.py:361` |
| `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:477` | 2 | C8, competências 10 e 11. O par de 18 h chega à FT com `(T, S) = (0, 0)`, esperado `(1080, 60)`. A mensagem `fixture` é o nome da checagem dos períodos produzidos pelo fechamento. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:448`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:515` |
| `app/ponto/tests/test_o280_bateria_da_lei.py:1312` | 13 | A6, A6b, A7, A9 e A15 falham duas vezes cada, com par aberto e zero trabalhado. Somam-se `V3Familia2` e B-I27g, com `relidos=0, abertos=1`, e F11b, com 240 em vez de 840 min e zero noturno. `app/ponto/tests/test_o280_bateria_da_lei.py:1776`, `app/ponto/tests/test_o280_bateria_da_lei.py:3943`, `app/ponto/tests/test_o280_bateria_da_lei.py:4343`, `app/ponto/tests/test_o280_bateria_da_lei.py:4876` |
| `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:331` | 1 | B26, o par de 1.440 min aparece aberto. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:327` |

**Causa.** `_MarcosDeFecho.get` passou a preencher dias sem DNA com marcos do template, tanto pela criação implícita em `parear_turnos` quanto pela carga em `_turnos_do_colab_puro`. O fecho em fluxo e as duas passagens finais consomem essa alimentação. Assim o teto de jornada + 4 h alcança pares que antes passavam pelo envelope de 26 h. Reproduzi em memória a separação nas geometrias da tabela, alterando a alimentação dos três pontos de fecho. Para A9, o caminho do teste entrega as marcas diretamente ao motor, e a separação se reproduz sem filtro de hora corrente. `c5 app/ponto/turnos.py:1124`, `c5 app/ponto/turnos.py:1264`, `c5 app/ponto/turnos.py:1504`, `c5 app/ponto/turnos.py:1574`, `c5 app/ponto/turnos.py:1597`, `c5 app/ponto/turnos.py:2052`, `app/ponto/turnos.py:73`, `app/ponto/tests/test_o280_bateria_da_lei.py:2406`

**Cura c6.** Em `parear_turnos` e `_turnos_do_colab_puro`, retirar o preenchimento implícito do teto pelo template dos chamadores existentes e preservar o teto por DNA onde esse DNA foi fornecido. Aplicar a mesma decisão ao fecho em fluxo e às duas passagens finais. Há um conflito de alcance a resolver nessa cura: os novos casos L-084/C9 pedem teto sem célula também nas portas do motor. Se esse comportamento integrar c6, precisa de alimentação explícita que preserve os pares dos vizinhos ou de uma mudança de contrato validada para eles. A bateria distingue o gêmeo medido A6 do pino do teto do dia. `c5 app/ponto/turnos.py:1264`, `c5 app/ponto/turnos.py:1574`, `c5 app/ponto/turnos.py:2082`, `c5 app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:1`, `app/ponto/tests/test_o280_bateria_da_lei.py:2264`, `app/ponto/tests/test_o280_bateria_da_lei.py:2290`

### 2. Dublê exige `ate` de um leitor que o omite — 33 erros, tipo (b)

Todos em `test_razao_sobra_c11_sem_banco.py`. O hunk tornou `ate` obrigatório na `lambda` de `RazaoSobraC11Test.coletar`. O PDF chama o dublê sem essa palavra-chave e termina em `TypeError: ... missing 1 required keyword-only argument: 'ate'`. Em c6, usar `lambda *_, ate=None: ()` no dublê. Se houver asserção do corte, fazê-la na chamada do espelho que ganhou `ate=agora`. `c5 app/ponto/tests/test_razao_sobra_c11_sem_banco.py:274`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:293`, `app/relatorios/pdf_espelho.py:250`, `c5 app/ponto/services/espelho.py:613`, `app/ponto/turnos.py:1862`

### 3. Extrator do calendário deixou uma dependência fora do namespace — 13 falhas, tipo (a)

| Arquivo de teste | Qtde. | Prova no assert final | [nao verificado]
|---|---:|---|
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:77` | 2 | `em_aberto_perguntado=False` nos dois valores de `minutos`. |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:437` | 3 | Mesmo `False` para `gravado=None`, `0` e `3`. |
| `app/ponto/tests/test_resolver_f1a_grade.py:148` | 6 | Um `warning('calendario: dia em aberto falhou …', exc_info=True)` por caso. |
| `app/ponto/tests/test_resolver_passa_na_frente.py:389` | 2 | O mesmo warning nos casos `c3` e `c6`. `app/ponto/tests/test_resolver_passa_na_frente.py:396`, `app/ponto/tests/test_resolver_passa_na_frente.py:480` |

O c5 fez `datas_saida_orfa` depender de `turnos_com_saida_orfa`. A fixture comum extrai só `datas_saida_orfa`, com globais vazios. Reproduzi em memória o `NameError: name 'turnos_com_saida_orfa' is not defined` usando o extrator da cópia e o corpo do hunk. Esse é o caminho que o calendário captura ao publicar `em_aberto_perguntado=False`. A exceção interna da rodada ficou fora do traceback fornecido **[nao verificado]**. Em c6, carregar as duas funções no mesmo namespace em `e3_lu3_apoio.py::calendario_inteiro`. `c5 app/ponto/turnos.py:239`, `c5 app/ponto/turnos.py:255`, `app/chamados/tests/e3_lu3_apoio.py:121`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/services/espelho.py:356`, `app/colaboradores/services/calendario.py:697`

### 4. Mock tenta sobrescrever a propriedade do manager — 2 erros, tipo (b)

Os dois subtestes de C9, às 06:00 e 06:30, param ao instalar `mock.patch('colaboradores.models.Colaborador._base_manager')`. O erro final é `AttributeError: property '_base_manager' of 'ModelBase' object has no deleter`, na limpeza do patch. Em c6, interceptar `get` no manager existente com `mock.patch.object(Colaborador._base_manager, 'get', return_value=COLAB)` dentro de `QuatroRegrasVizinhosTest.test_c9_selecao_e_dono_usam_a_mesma_carga_as_06_e_as_0630`. `c5 app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:1`, `/usr/local/lib/python3.13/unittest/mock.py:1617`, `/usr/local/lib/python3.13/unittest/mock.py:1641`, `app/ponto/services/teto_na_lista.py:66`

### 5. A migração para múltiplas pausas perdeu o modo livre — 1 falha, tipo (a)

`test_vinculo_do_dia_pela_celula.py` recebeu **480 em vez de 540 min**. `_realizado_do_dia_tela` ainda consulta `vinculo_do_dia`, mas o hunk retirou `livre` e passou as janelas congeladas. O DNA do fixture tem 12h–13h, enquanto a geradora está em modo duração. O assert mede a perda dessa hora e sua mensagem atribui o valor ao vínculo ativo. Em c6, preservar o modo livre do vínculo escolhido na alimentação de `janelas_de_pausa_do_dia` e `realizado_do_dia`, com a mesma decisão no E6, no espelho e na grade. Conferir os casos novos de DNA noturno e de duas pausas junto com O69. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:103`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:202`, `c5 app/ponto/services/espelho.py:268`, `c5 app/ponto/turnos.py:614`, `c5 app/escala/utils.py:2178`, `c5 app/ponto/management/commands/e6_oraculo.py:126`

### 6. Carga de vínculos introduziu ordenação por `ativa` — 1 falha, tipo (a)

O censo de `test_vinculo_do_dia_pela_celula.py` encontrou `1` ocorrência em `turnos.py`, com teto `0`. O hunk de `_escalas_da_ata` introduz `.order_by('colaborador_id', '-ativa', '-data_inicio')`, exatamente a forma detectada pelo AST. Em c6, retirar `'-ativa'` dessa carga, conservar a seleção em lote e deixar a precedência a cargo de `vinculo_do_dia`. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:269`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:281`, `c5 app/ponto/turnos.py:1642`, `app/escala/alimentacao.py:281`

### 7. Duas projeções civis novas na prova da cauda — 6 falhas, tipo (a)

Uma em `test_contract_no_batida_date.py`, que lista os dois `tz.localdate` de `_caudas_por_dia`, e cinco em `test_medida_turno_do_par.py`. Nestas cinco há uma diferença de ocorrências por sítio, três `72 > 71` e um `AssertionError not raised`: o mutante subtrai um de 72, cai em 71 e deixa de acionar o selo de baixa. O hunk do teste atualizou apenas a contagem de `minutos_do_oraculo`, de 3 para 2. Em c6, expor em `ApuracaoDaJanela` a data civil por PK que `_carregar_dias_das_batidas` já monta e usá-la em `_caudas_por_dia` para conferir as duas pontas. Recontar os registros por sítio na mesma alteração. `c5 app/ponto/management/commands/e6_oraculo.py:238`, `c5 app/ponto/management/commands/e6_oraculo.py:239`, `c5 app/ponto/turnos.py:3254`, `app/ponto/tests/test_contract_no_batida_date.py:527`, `c5 app/core/tests/test_medida_turno_do_par.py:296`, `app/core/tests/test_medida_turno_do_par.py:520`, `app/core/tests/test_medida_turno_do_par.py:949`

### 8. Candidato informativo novo no censo — 1 falha, tipo (a)

`test_medida_turno_do_par.py` também falha numa checagem distinta. O assert de `CLASSIFICAR` mostra `bordas_realizado.py::bordas_do_realizado`, que ganhou `timezone.localdate(agora)`. O detector conta essa projeção em B2. Em c6, registrar o sítio em `CLASSIFICAR` após conferir o delta completo. O assert fornecido abrevia o restante da diferença **[nao verificado]**. `c5 app/ponto/services/bordas_realizado.py:54`, `app/core/medida_turno_do_par.py:217`, `app/core/tests/test_medida_turno_do_par.py:653`

### 9. Função de ordenação captura variáveis do laço — 1 falha, tipo (a)

`test_contract_esmeril.py::test_ruff_zero` recebe retorno 1. São quatro apontamentos `B023` na mesma função `distancia`, que captura `a` e `z` do laço de `pausas_no_trecho_realizado`. Em c6, ligar `a` e `z` como parâmetros com valores padrão no `def distancia`, preservando o critério de sobreposição e distância. `app/core/tests/test_contract_esmeril.py:22`, `c5 app/ponto/turnos.py:709`, `c5 app/ponto/turnos.py:734`

### 10. Selo O81 compara a grafia antiga da chamada — 1 falha, tipo (a)

`test_o81_celula_da_competencia.py:42` exige a chamada literal terminada logo após `data_fim_mes`. `montar_dias` mantém `_cel_ini` como segundo argumento e acrescenta a carga de células. Em c6, ajustar `test_RED_a_celula_e_lida_de_max_data_ini_apur_ini` para verificar os argumentos posicionais via AST, aceitando os argumentos nomeados e preservando a checagem de `max(data_ini, apur_ini)`. `app/ponto/tests/test_o81_celula_da_competencia.py:38`, `c5 app/ponto/services/espelho.py:521`

### 11. Script do estado fora da montagem — 1 erro, tipo (c)

`test_r1_termometro_uma_medicao.py:56` termina em `FileNotFoundError` para `/bin/gerar_estado.py`. O teste novo calcula a raiz a partir de `/app/core/tests`, e a rota da cópia descrita pela suíte monta `app/` em `/app`. A causa imediata é arquivo ausente no ambiente em que esse teste decidiu procurá-lo. A correção de empacotamento do teste é manter a checagem pura de `resumir_serie_r1` em `core` e executar a checagem de `_placar_estrutural` no ambiente de `bin/tests`, que tem acesso à raiz. `c5 app/core/tests/test_r1_termometro_uma_medicao.py:56`, `bin/suite.sh:607`, `bin/suite.sh:890`, `bin/tests/test_suite_impacto.py:810`, `c5 bin/gerar_estado.py:87`

### 12. O RELATO lido perdeu o registro da fatia 2 — 1 falha, tipo (c)

`test_tela_gestao_he_fatia2_lote_limite.py:257` acusa a ausência de `url_autorizar_marcados` no texto de `docs/RELATO.md`. O assert prova a ausência do nome na versão lida. A rotação do RELATO e a ocorrência na rodada do main foram informadas no enunciado **[nao verificado]**. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`

## Vizinhos atingidos

**30 ocorrências com causa atribuída ao c5 estão em arquivos de teste fora do diff.** São as 18 do teto, oito dos dois arquivos Resolver, duas de vínculo pela célula, uma do Ruff e uma do O81. O PDF também está fora do diff, mas os 33 `TypeError` foram registrados no arquivo de teste C11, que o diff tocou. Há ainda a falha contextual do RELATO em arquivo fora do diff. O cabeçalho cortado de `r2` identifica outro teste no arquivo Resolver, com causa final **[nao verificado]**. `app/ponto/tests/test_avancados_grade.py:72`, `app/ponto/tests/test_bordas_realizado.py:41`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:477`, `app/ponto/tests/test_o280_bateria_da_lei.py:1312`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:331`, `app/ponto/tests/test_resolver_f1a_grade.py:148`, `app/ponto/tests/test_resolver_passa_na_frente.py:389`, `app/ponto/tests/test_resolver_passa_na_frente.py:507`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:202`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:281`, `app/core/tests/test_contract_esmeril.py:22`, `app/ponto/tests/test_o81_celula_da_competencia.py:42`, `app/relatorios/pdf_espelho.py:250`, `c5 app/ponto/tests/test_razao_sobra_c11_sem_banco.py:274`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257`

## 06/12 22:32 · sessao e388d3b097a9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

A matriz c6 conferiu os **25 casos** por `rc` e motivo. O selo usa o render do `install` com CRON-15, expande o glob sobre o `bin` da cópia, separa linhas por `\n` e aceita `>>caminho` e `>> caminho`. A tabela completa está em [bin/r.md:11](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:11).

**Achado:** com a entrada do crontab do host vazia, o selo devolve **rc=1**. Os **5.188 s** de `sombra.sh` exigem início às **03:56**, antes do piso **04:05**. A linha de host usada nos ensaios da CRON-15 é fictícia. O `main` publicado e o crontab efetivo do host ficam [nao verificado]. [bin/r.md:3](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:3) [nao verificado]

**Mutantes executados em memória**

- Desativar a expansão do glob ou voltar a `splitlines()` fez voltar os dois verdes indevidos. Comparar a grafia da linha fez `redir_colado` voltar a falhar. [bin/r.md:47](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:47)
- Reduzir a sombra a 60 s ou fixar o horário da sessão em `*/20` ocultou as respectivas recusas. Apagar a condição de prazo ou a igualdade exata da linha do host fez o `install` aceitar os casos que deveria recusar. [bin/r.md:50](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:50)

A certificação cabe ao Code e ao Opus. [bin/r.md:55](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/r.md:55)

## 06/12 22:29 · sessao f9b56862dc06 · - · - · origem=Ronald (tmux)

Fechei `api/` em **57 a, 46 b, 45 c** e `ferias/` em **21 a, 44 b, 28 c**. Os dois módulos somam **241 candidatos**, com manifestos completos e fichas para as **90 faces `b`** enviados para consolidação. A cobertura financeira é estática e parcial. Uso efetivo, frequência, minutos e valores em produção ficam [nao verificado]. `p0_c5.md:29`, `p0_c5.md:33`, `app/api/views.py:394`, `app/ferias/services.py:694`

Reexecutei a contagem do manifesto c13. Conferi **750 coordenadas de definições em 96 arquivos**, com delta **216 a, 356 b, 178 c** e SHA-256 `9130cfc0639a31463e0db6664c1d0e6bef1c00cc30c7efdc7617013573754723`. Somado ao consolidado c12 informado, reproduz **1.060 a, 683 b, 1.785 c e 816 sem classe**. `p0_c5.md:26`, `app/chamados/juizes.py:241`, `app/docs/RELATO.md:748`

## 06/12 22:28 · sessao 34428a3406c4 · - · - · origem=Ronald (tmux)

Fechei **213 candidatos** em `relatorios/` e `holerite/`, com **40 a, 81 b, 92 c e zero sem classe**. Os manifestos e as fichas foram enviados para consolidação. `p0_c5.md:34`, `p0_c5.md:37`

| Módulo | a | b | c | Total | SHA-256 das coordenadas |
|---|---:|---:|---:|---:|---|
| `relatorios/`, `p0_c5.md:37` | 25 | 38 | 50 | 113 | `0041d6c5ece450d60759ec1616b001405e0a112c56e5665c76af4d5032a1d49c` |
| `holerite/`, `p0_c5.md:34` | 15 | 43 | 42 | 100 | `3597d28c9e5d5ac7f752a847b0ef2aa249bbc6a6eceec32981e7194e0d85a541` |

A cobertura dos leitores financeiros é estática e parcial. Em relatórios, o contador cartão × TXT alimenta a guarda da exportação. Em holerite, K9 lê a publicação do lote para decidir o fechamento da célula. Ramos tomados e efeitos em produção ficam [nao verificado]. `app/folha/porta_export.py:703`, `app/folha/porta_export.py:799`, `app/folha/porta_export.py:1424`, `app/folha/export.py:723`, `app/folha/export.py:729`

## 06/12 22:27 · sessao ea815edd12a0 · - · - · origem=Ronald (tmux)

Fechei os 32 candidatos dos três recortes, com **0 a, 24 b e 8 c**. Os três hashes de coordenadas coincidiram com os do nominal c5. Enviei ao relatório principal os manifestos e as dez fichas que cobrem as 24 faces `b`. `p0_c5.md:31`, `p0_c5.md:38`, `p0_c5.md:40`, `app/comunicados/services.py:11`, `app/tenants/bootstrap.py:13`, `app/sse_server.py:18`

## 06/12 22:26 · sessao ea815edd12a0 · - · - · origem=Ronald (tmux)

Fechei `colaboradores/` em **67 a / 110 b / 51 c = 228** e `pautas/` em **10 a / 27 b / 18 c = 55**. As 283 coordenadas foram conferidas contra o predicado AST da c4 e o saldo nominal da c5. `p0_c5.md:30`, `p0_c5.md:36`, `app/core/juizes.py:190`, `app/core/medida_turno_do_par.py:231`

Enviei os manifestos e as 62 fichas que cobrem as 137 faces `b`. Os leitores financeiros têm cobertura estática parcial. Execução, frequência, população e valores em produção ficam [nao verificado]. `app/docs/MAPA.md:79`, `app/docs/MAPA.md:80`, `app/docs/PROMPTS.md:3602`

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

_11124 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
