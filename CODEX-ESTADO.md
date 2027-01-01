# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 17:49** · publicado em **01/01/2027 17:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 17:49 · sessao 36aab74b20d7 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar brief e abrir construtor apos c75 | onde: CLAUDE.md:211 [nao verificado]

**a) Conferência dos cinco itens**

- (1) Verde. A exceção da confirmação no navegador está expressamente emendada. A prioridade é preservar cada toque. x_1_aval.txt:5,10. [nao verificado]
- (2) Verde. O corte aceita expressamente a demora nas demais leituras do relógio. x_1_aval.txt:6,10. [nao verificado]
- (3) Verde. As duas provas substituem o critério anterior de igualdade, preservando o RED e os defeitos plantados. x_1_aval.txt:7,10,13. [nao verificado]
- (4) Verde. A decisão sobre numeração fica no contrato da parte 2. app/docs/CORTES.md:4954; x_1_aval.txt:8.
- (5) Verde. Mantém o limite de 20 ms em 95% dos toques e condiciona nova medição ao acréscimo de consulta. x_1_aval.txt:9. [nao verificado]
- Os cinco itens podem seguir. O corte literal do Ronald tem autoridade nos limites escritos. CLAUDE.md:211-214.

**b) Caso de origem**

- 18:50 — apresenta confirmação de turno aberto, guarda a pendência e retorna sem criar batida. app/ponto/views.py:337-351.
- 18:51 — consome a pendência, registra entrada com a hora corrente e retorna a tela com sucesso. app/ponto/services/triagem_batida.py:515-516,645,721-732,776-785; app/ponto/registro_batida.py:229-232.
- 18:53 — retorna JSON `ja_registrada` com o ID da entrada das 18:51, pela janela de cinco minutos. Nenhuma batida adicional. app/ponto/services/triagem_batida.py:686-689.
- Observação 1 — o resultado pressupõe turno inferior a 14 horas e ausência de batida conflitante. Execução do cenário [nao verificado].

**c) Identificação da confirmação**

- A sessão guarda latitude, longitude e, separadamente, foto opcional. `_recuperar_confirmacao_sessao` consome esses dados antes do dedup. app/ponto/views.py:340-349; app/ponto/services/triagem_batida.py:515-524,681-689.
- A pendência pode carregar hora do pedido e indicação de escrita bem-sucedida, permitindo reconhecer o fluxo normal e aplicar o vencimento de cinco minutos. x_1_aval.txt:5.
- Observação 2 — identidade inequívoca da página é impossível com os dados atuais. Duas abas compartilham a pendência e enviam a mesma confirmação. app/templates/ponto/triagem/turno_confirmar.html:8-17; app/ponto/views.py:340-343.
- Duas abas — fecha pelo aceite de linha excedente, desde que toda associação duvidosa grave. x_1_aval.txt:5.
- Oposto colado — fecha. A pendência é consumida antes da resposta `ignorada_intervalo`. app/ponto/services/triagem_batida.py:681-682,736-743.
- Retratada — fecha. A retratação deixa de interferir na identidade do toque. app/ponto/turnos.py:3150-3156; x_1_aval.txt:5.
- Batida reaproveitada — fecha. O ID devolvido pela batida fica independente da identificação do toque. app/ponto/registro_batida.py:187-202; x_1_aval.txt:5.
- Pedido vencido ou cuja linha falhou exige nova linha na confirmação. x_1_aval.txt:5.

**d) Clique duplo**

- Sim. Duas linhas decorrentes das confirmações no mesmo segundo também não seguram. A exceção está escrita literalmente. x_1_aval.txt:5,14.

**e) Vez, teto e rito**

- Vez correta. Bateria do comboio montado primeiro, livro no próximo comboio disponível, vigia na subida seguinte. app/docs/CORTES.md:1640,2678; x_1_aval.txt:12.
- Teto correto. 240/370 no total, migration incluída, uma volta e eventual acerto dentro do mesmo teto. Esgotado, guarda com AVISO. x_1_aval.txt:10,14.
- Os bloqueios são exatamente os cinco do novo teto. x_1_aval.txt:14.
- Rito correto, inclusive suite certificada, Opus final, APROVA-DIFF e merge/deploy juntos. CLAUDE.md:150-154,163-179; .claude/skills/codex-e-agentes/SKILL.md:29-35; .claude/skills/raias-e-pouso/SKILL.md:18-19; .claude/skills/suite-e-pistas/SKILL.md:47.
- Observação 3 — estado efetivo do c75/c76, entrega das 16:52, ref guardada, contagem pronta e medições de produção [nao verificado]. Avais de 01/01 conferidos pelos anexos fornecidos.

## 01/01 16:54 · sessao 80c702a7c84e · ENTRADA-LOTE48-0101 · leitura · origem=Code

RESUMO: achado | proximo: R1-ESTADO-FONTE-UNICA, RED da data e do número publicados | onde: bin/gerar_estado.py:32
O anexo não existe como arquivo separado na cópia. Conferi suas linhas em app/docs/BACKLOG.md. Os logs citados não estavam disponíveis. [nao verificado]
Aplicação da entrada: somente dano estrutural abre obra, com teto, medida e análise de dependência. L-099, L-114 e CLAUDE.md:255-283. Nenhuma consulta em produção foi executada. [nao medido]

**Leitura e sondas**

Nas sondas abaixo, executar para `(m,a)=(12,2026),(1,2027)`, usando `J(c)=janela_fechamento(m,a,c.empresa)` e `N(S)=(quantidade de colaboradores distintos, quantidade de pares distintos colaborador/data)`. Janela da competência: app/folha/export.py:51-55. Resultados novos: [nao medido].

- **2013.4:** primeira proposta permanece sequencial e protegida por assinatura. Sem dano demonstrado, fecha. Sonda: para cada `Colaborador`, obter `propostas(hoje=hoje,colaborador_id=c.pk)['propostas'][1:]` e contar com N os `chamados_que_morreriam`, pela chave `dia` dentro de J. app/chamados/services/proposta_no_fio.py:74-117, app/escala/services/propositor.py:617-635.
- **2013.5–6:** `aplicavel` ainda envelhece até a lavra das 08:33. Exemplo sintético, empresa com mês civil, 01/01 07:00: dia 31/12 marcado True, piso corrente exige False. A ação C10 usa dono, data e vínculo, sem consumir essa marca. Sonda: N dos `(x['colab'],x['data'])` em `ultimo_lavrado(hoje)['itens']` cujo `aplicavel` difere de `data>=piso_de_aplicacao(c.empresa,hoje)`, dentro de J. Teste do rótulo continua por substring. Dano atual [nao verificado]. app/escala/services/cadastro_realidade.py:473-489,1176-1182, app/escala/services/propositor.py:597-615, app/escala/tests/test_o261_v_fase_na_lista.py:205-208, app/docs/CRONS.md:102.
- **2013.7:** C9 continua lendo última lavra sem corte retrospectivo. Sonda: comparar conjuntos de itens por colaborador/data de `MetricaSnapshot.objects.filter(chave='par_separado_pelo_teto',escopo='frota')`, ordenados por `-data_ref,-calculado_em`, com e sem `data_ref__lte=hoje`, dentro de J. Pré-filtro de pautas corrigido: caso de teste 25/10, 09:00, uma entrada → BATIDA. Sonda `pautas_discordantes --mes m --ano a --hoje 2027-01-01`, sem `--apply`. O JUIZES.md continua sem nomear a lavra, sobra documental sem dano medido. app/ponto/services/teto_na_lista.py:120-129, app/inteligencia/models.py:81-96, app/ponto/management/commands/pautas_discordantes.py:48-54,86-118, app/escala/tests/test_o261_v_fase_na_lista.py:425-454, app/docs/JUIZES.md:131-145.
- **2014:** fechado em 18/12. Teste sintético demonstra 11/10 com 0% de paridade, CADASTRO em 25/11 às 07:38. Inserção E07:00/S19:00 às 07:00 provoca relavra. Sonda: N de `dias_de_fase_as_of(c.pk,c.empresa_id,*J(c),ate=hoje)` em comparação com os dias do colaborador em `ultimo_lavrado(hoje)['itens']`. app/docs/BACKLOG.md:2014, app/escala/tests/test_vfase_dono_as_of.py:10-75, app/escala/services/fase_12x36.py:117-148, app/ponto/management/commands/e6_oraculo.py:187-193.
- **2015:** falta medir custo, sem defeito provado. Sonda `censo_fase_12x36 --min-plantoes 6 --mes m --ano a`, sem lavrar, curar ou JSON. Cron já cobre anterior, atual e janelas reabertas. Custo de todas as competências [nao medido]. O aval de 30/10 condiciona a opção (c). **Autoriza substituir (a) por (c), caso a medida caiba no cron?** app/docs/BACKLOG.md:2015, app/ponto/management/commands/censo_fase_12x36.py:72-121. Literal do corte no CORTES [nao verificado].
- **2017:** os dez itens estão arquivados. Em 03/11, 345 dias, 246 na comp10 e 99 na comp11. A tabela de tradução do item 7 e o último clique do 10 faltam. Consulta exata da auditoria original indisponível. app/docs/BACKLOG.md:2017, app/docs/RELATO-ARQUIVO.md:48014,59635-59641.
- **2019 A:** medida entregue em 04/11 08:5x, sombra, 3.016 perguntas, 1.178 chamados, 1.285 dias, 255 pessoas, 373 reaberturas aceitas. Sonda: iterar `PerguntaDisputa` com `data_evento` dentro de J, `pergunta_viva(p,hoje=hoje,agora=agora)` e `ChamadoColaborador.objects.filter(pk=chamado_que_lista(p),status_local__in=TERMINAIS).exists()`. Contar N por `colaborador_id,data_evento`. A cutucada real escreve e pertence à sombra. app/docs/RELATO-ARQUIVO.md:48008-48015, app/docs/PROMPTS.md:1830, app/chamados/models.py:3030-3061, app/chamados/services/fio.py:100-120, app/chamados/juizes.py:963.
- **2019 B:** `classificar_dia` retirado. D4 cobra somente irregular. Antes cobrava indevidamente 174 concordes, 24 furos e 14 parciais em curso. Catraca atual zero. Sonda por empresa: `cards=dataset_furos(emp,*janela_fechamento(m,a,emp),agora=agora)` → `len(cards),sum(x['nfuro'] for x in cards)`. Juiz em comum com PIRÂMIDE, app/core/juizes.py:504. app/relatorios/furos.py:61-67,122-171, app/core/medida_leitor_do_dia.py:325-340.
- **2055:** recorte 07/12 10:59, 12 testes OK, pouso a0311aab1 às 11:55. Contrato verde, 19/20. Consulta estática `MATRIZ[('chamado','um juiz por pergunta')]['verde']`. Pessoas/dias não se aplicam ao certificado. Juiz relacionado à PIRÂMIDE em app/core/juizes.py:302. app/docs/RELATO.md:7821,7851, app/core/contratos_estruturais.py:265-275.
- **2073:** desenho A registrado sem vez em 03/12 00:55. Razão da sobra principal pousou posteriormente, mas a cerca A permanece separada. Cruza PIRÂMIDE, app/core/juizes.py:1348. Medida e consulta da cerca [nao verificado]. **Libera a fatia própria A da cerca dos chamados?** app/docs/PROMPTS.md:3377, app/docs/RELATO-ARQUIVO.md:58869-58874, app/docs/CORTES.md:1016-1020. Corte específico do desenho A no CORTES [nao verificado].
- **2107:** pousado 06/11, fechado 24/11. Às 07:40, zero sem evento. Save e evento juntos, reabertura acorda célula. `or hora` permanece após guardas de dispensa/isenção, sem escritor defeituoso demonstrado. Sonda N dos `(ch.colaborador_id,dia)` em `com_lastro_sem_evento(julgar())`, dentro de J. app/docs/BACKLOG.md:2107, app/chamados/signals.py:271-293, app/chamados/services/disputa_emissao.py:1900-1903, app/ponto/services/lastro.py:385-398,512-526.
- **2113:** medida fechada. 06/11 13:4x, comp10 95,95%/303 divergências, comp11 94,82%/201. R1 atualizado em 24/11 05:38, respectivamente 318 e 391 divergências. Sonda `e6_oraculo --mes m --ano a --hoje 2027-01-01`, sem CSV, informa pessoas, dias, donos e minutos. app/docs/BACKLOG.md:2113,851, app/core/placar_estrutural.py:126-136, app/ponto/management/commands/e6_oraculo.py:447-475.
- **2114–2115:** achado de instrumento ainda reproduzível. Em 06/11 17:1x, ESTADO mostrava 91,5% de 27/09 junto a 95,95%. Em 06/12, R1 com 12 dias aparecia EM DIA, correto AMARELO pela L-114. O glob ainda escolhe data máxima, o segundo número ainda pode ser publicado e o selo compara referências textuais. Item 3 corrigido. Item 6 depende da fonte ausente [nao verificado]. Item 7 precisa identificar a SOMBRA junto ao número. Sonda mínima: confrontar fonte citada, data, ambiente e valores renderizados. Pessoas/dias do defeito de publicação não se aplicam. app/docs/BACKLOG.md:2114-2115,2427, bin/gerar_estado.py:32-56,146-175, app/core/espelho_verdade.py:189, app/core/placar_estrutural.py:120-135,661-698, app/core/tests/test_r1_termometro_uma_medicao.py:49-72.
- **2118:** PAR liberada em 17/12. Em 06/11, extras100 P5 71,75h contra 68,61h, P6 81,78h contra 78,35h. Autoridade2 atual [nao verificado]. Sonda mínima: `diff_calculador --mes m --ano a --pares-da-autoridade`, sem CSV nem `--periodos-do-fechamento`, conta colabs e dias comparados por rubrica. O rótulo antigo autoridade2 precisa ser recuperado para comparação exata. Cruza O280 em app/ponto/management/commands/diff_calculador.py:384-399,607-631. app/docs/BACKLOG.md:2118, app/docs/CORTES.md:1033.
- **2119:** ainda pode devolver `{}` sem pares; dias bloqueados já entram no universo. Em 19/12, sombra, comp12 76 pessoas/1.844 dias. Dano monetário [nao verificado]. Consulta de ausência de lavra: `DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia').exclude(Exists(DiaPago.objects.filter(mes=m,ano=a,versao='oraculo',colaborador_id=OuterRef('colaborador_id'),data=OuterRef('data'))))`, aplicar N. Para confirmar a causa vazia, chamar `autoridade_do_periodo` e `rubricas_por_dia` com os insumos reais e contar `dias_cobertos` de `apurar_por_fatia` quando retorno `{}`. A primeira consulta mede ausência de oráculo. Cruza O280 em app/ponto/calculador/alimentacao.py:445-588. app/docs/BACKLOG.md:2119, app/ponto/models.py:318-346, app/ponto/services/espelho.py:1250-1290, app/ponto/services/dia_pago.py:331-340.
- **2121:** alcance medido 06/11 10:2x, EPERM e módulos ausentes. A saída existente atende leitura de sombra e produção pelo envelope único, credencial 600, raspagem testada e regra 7b. F3-DORMENTE absorvida pelo BACKFILL-UNICO. Pessoas/dias não se aplicam ao instrumento. Acesso direto novo sem necessidade demonstrada. app/docs/BACKLOG.md:1216,2121,2883, app/docs/RELATO-ARQUIVO.md:47677-47679, bin/sonda_leitura.sh:115-139, bin/codex_pergunta.sh:940-952, bin/tests/test_codex_sonda.sh:90-113, .claude/skills/codex-e-agentes/SKILL.md:17-20.
- **2127:** corte de 26/11 00:5x registra até espúrias/E4d, libera a bateria das quatro famílias de dinheiro. Turno/marcos já tinha 16 cenários/64 testes. Cabe no dossiê da O280, cujo arquivo comum é app/ponto/tests/test_o280_bateria_da_lei.py:2021,2110. L-114 determina certificado sintético. Impacto novo [nao medido], consulta de pessoas/dias não se aplica à bateria. app/docs/CORTES.md:1014,3947, app/core/placar_estrutural.py:74-96.
- **2131:** flag atual ainda usada retrospectivamente. Exemplo sintético: trabalho 20/12 08:00, isenção ligada 21/12 09:00. Hoje True, pela vigência False no dia 20. Peneira 19/12: comp11 1 pessoa/3 dias, comp12 1/10. Sonda por colaborador: `LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',objeto_id=c.pk,descricao__startswith='Passe livre (isencao Art.62):').order_by('criado_em','pk')`. Comparar `valor_depois['isento_ponto']` da última mudança anterior ao dia com `isento_ponto(c)` nos `CelulaDia` de J com `trabalha=True`. Sem trilha ou mudança no próprio dia [nao verificado]. Lista DP pelo limiar. Cruza PIRÂMIDE e aparência se houver construção. app/docs/BACKLOG.md:2131, app/core/models.py:349-370, app/escala/models.py:1978-1986, app/core/constants.py:13-18, app/core/juizes.py:1183, app/colaboradores/views.py:196-225, app/docs/PROMPTS.md:1879.
- **2016:** no ar 13/12 08:20. Em 04/11, 2.997/3.000 beacons incompatíveis, 379 usuários. Hoje existe aviso e abertura alternativa, clique real pendente. Sonda: mapear `Holerite.objects.filter(competencia_mes=m,competencia_ano=a).values_list('pk','colaborador_id')` e contar N pelas datas de `LogAuditoria` com `modelo='Holerite',acao='visualizador_falhou',descricao__contains='canShare(files)=false',objeto_id__in=ids`. Mede incompatibilidade; êxito do caminho alternativo [nao verificado]. app/docs/BACKLOG.md:2016, app/holerite/models.py:103-114, app/holerite/views.py:1337-1364,1412-1428, app/templates/holerite/ver.html:254-283.
- **2018 A/B:** no ar. 04/11, 07:34–07:57, quatro POST 400 antes sem motivo visível. Hoje 400 com motivo, toast curto sem `<`. Nome único na origem. Sonda `FolgaCalendario.objects.values('nome').annotate(n=Count('pk')).filter(n__gt=1)`. Recusas HTTP não são persistidas nesse modelo, pessoas/dias [nao medido]. app/docs/BACKLOG.md:2018, app/docs/PROMPTS.md:1828, app/escala/models.py:1831-1846, app/escala/folgas.py:812-829, app/escala/views_wizard.py:204-208,225-227, app/templates/core/_dialogo.html:61-74.

**Fecho**

Teto proposto de uma volta para a única obra nova abaixo. Demais entradas, zero voltas independentes agora. Fatias O280 obedecem à vez e ao teto da dona, ainda sem teto próprio para estes saldos. Mudança de motor v2, dado de escala/vínculo, exportada ou migration exige a autorização aplicável. CLAUDE.md:192-199,275-281, app/docs/CORTES.md:3926-3945.

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2013 | 4 | JA FAZ | Sequência protegida pela porta | app/chamados/services/proposta_no_fio.py:74 |
| 2013 | 5 | FECHAR | Marca envelhecida sem dano à ação | app/escala/services/cadastro_realidade.py:1176 |
| 2013 | 6 | FECHAR | Substring sem caso de produto | app/escala/tests/test_o261_v_fase_na_lista.py:205 |
| 2013 | 7a | FECHAR | C9 retrospectivo sem dano medido | app/ponto/services/teto_na_lista.py:120 |
| 2013 | 7b | JA FAZ | Pré-filtro consulta fase | app/ponto/management/commands/pautas_discordantes.py:99 |
| 2013 | 7c | FECHAR | Sobra documental | app/docs/JUIZES.md:131 |
| 2014 | As-of | JA FAZ | Lavra cobridora e relavra | app/escala/services/fase_12x36.py:117 |
| 2015 | Todas comps | ESPERA PALAVRA | Medir custo antes da opção c | app/docs/BACKLOG.md:2015 |
| 2017 | 1 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 2 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 3 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 4 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 5 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 6 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 7 | FECHAR | Tradução ausente | app/docs/BACKLOG.md:2017 |
| 2017 | 8 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 9 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 10 | FECHAR | Clique ausente | app/docs/BACKLOG.md:2017 |
| 2019 | A | FECHAR | Medida entregue e decisão tomada | app/docs/PROMPTS.md:1830 |
| 2019 | B | JA FAZ | D4 é a fonte | app/relatorios/furos.py:122 |
| 2055 | P4 | JA FAZ | Contrato certificado e pousado | app/docs/RELATO.md:7851 |
| 2073 | A | ESPERA PALAVRA | Desenho separado sem vez | app/docs/PROMPTS.md:3377 |
| 2107 | 1 | FECHAR | Nenhum dano demonstrado | app/docs/BACKLOG.md:2107 |
| 2107 | 3 | JA FAZ | Evento síncrono na origem | app/chamados/signals.py:271 |
| 2113 | Medida | FECHAR | Entregue e atualizada | app/core/placar_estrutural.py:126 |
| 2114 | Número | OBRA | Segunda fonte na mesma página | bin/gerar_estado.py:168 |
| 2115 | 3 | JA FAZ | Exclusões rotuladas | app/core/espelho_verdade.py:189 |
| 2115 | 4 | OBRA | Data diverge da prova | bin/gerar_estado.py:32 |
| 2115 | 5 | OBRA | Selo não confere valores | app/core/tests/test_r1_termometro_uma_medicao.py:49 |
| 2115 | 6 | FECHAR | Fonte indisponível, dano não comprovado | app/docs/BACKLOG.md:2115 |
| 2115 | 7 | OBRA | Ambiente ausente no número SOMA | app/core/placar_estrutural.py:120 |
| 2118 | P5/P6 | FATIA DE O280 | Divergência de autoridade a medir | app/ponto/management/commands/diff_calculador.py:384 |
| 2119 | Vazio | FATIA DE O280 | Autoridade deve declarar cobertura | app/ponto/calculador/alimentacao.py:566 |
| 2121 | 1 | FECHAR | Alcance medido | app/docs/BACKLOG.md:2121 |
| 2121 | 2 | JA FAZ | Envelope de sombra existente | bin/sonda_leitura.sh:5 |
| 2121 | 3 | JA FAZ | Envelope restrito de produção | bin/sonda_leitura.sh:9 |
| 2121 | 4 | JA FAZ | Modo 600 exigido | bin/sonda_leitura.sh:133 |
| 2121 | 5 | JA FAZ | Selo de raspagem existente | bin/tests/test_codex_sonda.sh:90 |
| 2121 | 6 | FECHAR | Absorvida pelo BACKFILL-UNICO | app/docs/BACKLOG.md:2883 |
| 2121 | 7 | JA FAZ | Regra do papel existente | .claude/skills/codex-e-agentes/SKILL.md:17 |
| 2127 | Bateria | FATIA DE O280 | Dossiê antes de casos novos | app/docs/CORTES.md:1014 |
| 2131 | Vigência | LISTA AO DP | Uma pessoa na peneira de dezembro | app/docs/BACKLOG.md:2131 |
| 2016 | Compartilhar | JA FAZ | Alternativa entregue, clique pendente | app/templates/holerite/ver.html:254 |
| 2018 | A | JA FAZ | Veto centralizado | app/escala/folgas.py:812 |
| 2018 | B | JA FAZ | Toast apresenta a recusa | app/templates/core/_dialogo.html:61 |

**Pedido do construtor — R1-ESTADO-FONTE-UNICA**

CASO-DE-ORIGEM — 06/11, 91,5% e 95,95% na mesma página. 06/12, termômetro de 12 dias marcado EM DIA em vez de AMARELO. app/docs/BACKLOG.md:2114,2427.
ARQUIVOS — bin/gerar_estado.py, app/core/placar_estrutural.py, app/core/espelho_verdade.py, app/core/tests/test_r1_termometro_uma_medicao.py. Nenhum dos arquivos guardados enumerados no pedido.
decisoes — Publicar o R1 pela fonte citada, com data e ambiente do próprio número. Retirar o número concorrente. Fazer o selo comparar valores.
RED — Fonte citada de 24/11 e outra de 06/12 no glob. Hoje `_medido_em` escolhe 06/12. Deve escolher 24/11. Segundo caso injeta 91,5% antigo e exige somente o número da fonte vigente. bin/gerar_estado.py:32-56,168-175.
leitores — `_placar_estrutural`, `_placar_espelho_verdade`. bin/gerar_estado.py:61,128.
escritores — Publicador único do ESTADO. bin/gerar_estado.py:398.
perguntas de lei (número) — Zero novas. L-114, L-099 e L-105 respondem. app/docs/LEIS.md:124,133,159.
PROIBIDO — Fonte nova, número inventado, motor, escala, vínculo, exportada, migration. CLAUDE.md:195.
TETO — Uma volta, RED antes, pouso próprio de instrumento. app/docs/LEIS.md:133, CLAUDE.md:275-281.

## 01/01 16:50 · sessao 2cccaeb30ad8 · - · - · origem=Ronald (tmux)

- 2107, LASTRO-PARTE-3 — **JA FAZ**. Fechada em 24/11. O sinal síncrono e a reabertura acordam a célula pela mesma porta. Medida de 06/11 07:40, zero chamados fecháveis sem evento. `app/docs/BACKLOG.md:2107`, `app/chamados/signals.py:271-293`, `app/chamados/services/disputa_emissao.py:1869,1900-1903`.
- 2113, R1-REMEDE — **FECHAR**. Medida entregue em 06/11, posteriormente atualizada em 24/11. `app/docs/BACKLOG.md:2113`, `app/core/placar_estrutural.py:126-136`.
- 2114 e 2115 itens 4–7 — Uma obra de publicação da fonte do R1. A data pode divergir da prova, o número antigo permanece publicável e o selo confere referências textuais. O defeito de data foi confirmado em 06/12. Teto sugerido, uma volta. Item 3 já corrigido, item 6 depende do arquivo de medida ausente. `app/docs/BACKLOG.md:2427`, `bin/gerar_estado.py:32-56,146-175`, `app/core/tests/test_r1_termometro_uma_medicao.py:49-72`, `app/core/espelho_verdade.py:189`.
- 2118 — **FATIA DE O280**. Divergência de horas da comp. 10 medida em 06/11, recorte atual [nao verificado]. `app/docs/BACKLOG.md:2118`, `app/ponto/management/commands/diff_calculador.py:384-399,490-500`.
- 2119 — **FATIA DE O280**. Ainda há possibilidade de mapa vazio sem pares, mas os dias explicitamente bloqueados já passaram a integrar seu universo. Sombra de 19/12 registra 76 pessoas e 1.844 dias na comp. 12; dano ao pagamento [nao verificado]. `app/docs/BACKLOG.md:2119`, `app/ponto/calculador/alimentacao.py:566-588`, `app/ponto/services/dia_pago.py:331-340`, `app/ponto/services/fechamento.py:1517-1565`.

## 01/01 16:50 · sessao 042218ee17ab · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO, mutantes e navegador pela sessão | onde: app/chamados/tests/test_chamado_no_modelo.py:45

Diff entregue na cópia, nos cinco arquivos previstos, dentro do teto. Conferência estática concluída. Homologação pela sessão pendente.

### D-1 a D-12

| Decisão | Entrega | Onde |
|---|---|---|
| D-1 | Cabeçalho da casa, metadados abaixo do título. | `app/templates/chamados/detalhe_local.html:31` |
| D-2 | Marcas de situação e urgência, com textos e títulos preservados. | `detalhe_local.html:46`, `app/static/css/hasner-ponto.css:413` |
| D-3 | Dez quadros com `hx-card` e `hx-card-title`, na ordem original. Faixas de 3px. | `detalhe_local.html:74`, `hasner-ponto.css:414` |
| D-4 | Linha do tempo, autoria, datas, conteúdo e PDF. | `detalhe_local.html:82`, `hasner-ponto.css:427` |
| D-5 | Ícones SVG do sprite da casa. | `detalhe_local.html:24`, `detalhe_local.html:108` |
| D-6 | Quatro botões vermelhos, regra local com hover e demais botões próprios azuis. | `detalhe_local.html:135`, `:176`, `:246`, `:247`, `hasner-ponto.css:406` |
| D-7 | Avisos de restrição e formulários condicionados a `pode_agir`. | `detalhe_local.html:218`, `:275` |
| D-8 | Competência pelo fim da janela da empresa da pessoa. | `app/chamados/services/acoes_chamado.py:565`, `detalhe_local.html:330` |
| D-9 | Título, frase e botão da disputa corrigidos. | `detalhe_local.html:258`, `:264`, `:286` |
| D-10 | Cabeçalho e botões com quebra de linha, campos com largura do formulário. | `hasner-ponto.css:416`, `:422` |
| D-11 | **105 → 0 atributos `style=`**. | `detalhe_local.html:9` |
| D-12 | Matriz por conta, competência, PDF auditável e navegador nas duas cascas por mouse e teclado. | `test_chamado_no_modelo.py:45`, `:77`, `:89` |

A competência acrescenta **uma consulta à empresa quando há empresa vinculada**, pela leitura de `corte_da_empresa`. Sem empresa, a função usa o corte padrão. Contagem efetiva em execução [nao verificado]. `app/ponto/janelas.py:48`, `acoes_chamado.py:568`.

A paridade do rótulo com o aplicativo continua cobrando uma única marca de situação e seu texto. `app/api/tests/test_rotulo_da_espera_no_app.py:85`.

### Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `detalhe_local.html` | 140 |
| `acoes_chamado.py` | 8 |
| `hasner-ponto.css` | 27 |
| **Produto** | **175/175** |
| `test_chamado_no_modelo.py` | 139 |
| `test_rotulo_da_espera_no_app.py` | 1 |
| **Testes** | **140/140** | [nao verificado]

Maior linha adicionada medida com 234 colunas. Conferência por `git diff --numstat HEAD`, incluindo o arquivo de teste novo. [nao verificado]

### RED esperado na base

- `test_quadros_e_restricoes` — faltam os títulos dos quadros no modelo. `test_chamado_no_modelo.py:45`.
- `test_competencia_pelo_fim_da_janela` — o mês e o ano fixos divergem da competência esperada. `test_chamado_no_modelo.py:77`.
- `test_navegador` — a raiz e a aparência exigidas pelo teste ainda não existem. `test_chamado_no_modelo.py:89`. [nao verificado]

### Doze defeitos para plantar

| Nº | Trecho literal e troca proposta | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `<h1>{{ chamado.assunto\|default:chamado.titulo }}</h1>` — mover para depois do parágrafo de metadados. `detalhe_local.html:31` | Navegador, metadados (`:130`). |
| 2 | `<h2 class="hx-card-title">Descrição</h2>` — mover o quadro inteiro para depois de Atualizações. `detalhe_local.html:75` | Página, ordem (`:65`). |
| 3 | `<use href="#icon-warning"/>` — substituir o SVG do título da exceção por `⚠️`. `detalhe_local.html:211` | Página, título da exceção (`:65`). |
| 4 | `class="hx-btn hx-btn-danger">Nao, recuso` — trocar `danger` por `primary`. `detalhe_local.html:135` | Navegador, cor da recusa (`:125`). |
| 5 | `value="autorizar_geofence_advertir" class="hx-btn hx-btn-danger"` — trocar `danger` por `primary`. `detalhe_local.html:246` | Navegador, cor da advertência (`:125`). |
| 6 | `#chamado-aberto button[type="submit"].hx-btn-danger` — ampliar para `#chamado-aberto button[type="submit"]:is(.hx-btn-danger,.hx-btn-sm)`. `hasner-ponto.css:406` | Navegador, cor dos botões incluídos (`:125`). |
| 7 | `or chamado.modulo_origem == "gps_ausente"` — trocar por `or is_gestor and chamado.modulo_origem == "gps_ausente"`. `detalhe_local.html:234` | Página, visibilidade do GPS para titular (`:53`). |
| 8 | `{% if pode_agir %}` antes do formulário de regularização — deslocar a condição para antes do botão, deixando o formulário exposto. `detalhe_local.html:275` | Página, ausência de `resolucao` para outra área (`:75`). |
| 9 | `{% if fu.anexo_pdf %}` — trocar por `{% if fu.anexo_pdf and is_gestor %}`. `detalhe_local.html:97` | Página, PDF visível ao titular (`:67`). |
| 10 | `_, fim = janela_atual(timezone.localdate(), chamado.colaborador.empresa_id)` — trocar por `fim = timezone.localdate()`. `acoes_chamado.py:568` | Competência após o corte (`:82`). |
| 11 | `chamado.colaborador.empresa_id` — trocar por `None` na chamada de `janela_atual`. `acoes_chamado.py:568` | Competência da empresa com corte 25 (`:82`). |
| 12 | `onclick="return (hxConfirmSubmit(this, 'Recusar a nova escala? Sua escala volta a como estava antes.'));"` — trocar por `onclick="return true;"`. `detalhe_local.html:134` | Navegador, confirmação da recusa (`:137`). |

### Sem prova nesta volta

- Execução do RED, morte dos mutantes, suíte inteira e comportamento efetivo no Chromium [nao verificado]. [nao verificado]
- Fotografias de antes e depois [nao verificado].
- Contagem real de consultas e dados de produção [nao verificado].

A sessão recebe o diff para executar essas provas e encaminhar ao verificador.

## 01/01 16:49 · sessao 38a05728292b · - · - · origem=Ronald (tmux)

- 2013.4 — FECHAR. Primeira proposta sequencial, aplicação por assinatura e vínculo. Sonda conta dias cobrados nas demais propostas (`chamados_que_morreriam`), sem dano atual medido. `app/chamados/services/proposta_no_fio.py:74-117`, `app/escala/services/propositor.py:617-635`.
- 2013.5 — FECHAR. A marca `aplicavel` envelhece até a lavra das 08:33, porém a ação C10 usa dono, data e vínculo, ignorando essa marca. `app/config/crons.py:718`, `app/escala/services/cadastro_realidade.py:473-489,1176-1182`.
- 2013.6 — FECHAR. Teste ainda usa substring, sem dano provado. `app/escala/tests/test_o261_v_fase_na_lista.py:205-208`.
- 2013.7 — C9 FECHAR (última lavra sem corte retrospectivo, sem dano medido), pautas JA FAZ (pré-filtro pergunta fase antes do motor), documentação FECHAR. `app/escala/services/cadastro_realidade.py:431-443`, `app/ponto/management/commands/pautas_discordantes.py:86-118`, `app/docs/JUIZES.md:131`.
- 2014 — JA FAZ. Teste sintético 11/10 com 0% de paridade permanece CADASTRO em 25/11 07:38. Par E07:00/S19:00 inserido às 07:00 provoca relavra. Consulta por `dias_de_fase_as_of` e janela de competência. `app/escala/tests/test_vfase_dono_as_of.py:10-75`, `app/escala/services/fase_12x36.py:97-195`.
- 2015 — ESPERA PALAVRA. Medir tempo sem `--lavrar`, `--curar` ou `--json`. Censo atual cobre anterior, atual e passado reaberto. Libera opção (c), caso caiba no cron? `app/ponto/management/commands/censo_fase_12x36.py:72-121`, `app/docs/BACKLOG.md:2015`.
- 2017 — FECHAR. Auditoria morta sem mexida; lista original indisponível. 345 dias em 03/11 (246+99). `app/docs/GRADE-MESTRA.md:1558`, `app/docs/RELATO-ARQUIVO.md:48014`.
- 2019 A — FECHAR medida concluída. 04/11 08:5x, sombra, c10 151 pessoas/561 dias, c11 103/206, total 255/1285. 373 chamados aceitam reabrir, mas decisão posterior proíbe reabrir/morrer em massa. `app/docs/RELATO-ARQUIVO.md:48008-48015`, `app/docs/PROMPTS.md:1830`.
- 2019 B — JA FAZ. `classificar_dia` morreu. D4 cobra apenas `irregular`, anteriormente 174 dias concordes e 24 furo/14 parcial em curso eram cobrados. Catraca chegou a zero. `app/relatorios/furos.py:61-67,122-166`, `app/core/medida_leitor_do_dia.py:325-340`.
- 2055 — JA FAZ. Recorte 12 OK às 10:59, pouso a0311aab1 às 11:55 em 07/12, matriz verde 19/20. Consulta estática `MATRIZ[('chamado','um juiz por pergunta')]['verde']`. Pessoas/dias não aplicáveis. `app/docs/RELATO.md:7821,7851`, `app/core/contratos_estruturais.py:265-275`.
- 2073 — ESPERA PALAVRA. Libera a fatia própria do desenho A da cerca dos chamados? Aval de 03/12 registra sem vez, medida desconhecida. Cruzamento potencial com `app/core/juizes.py:1348` (PIRÂMIDE). Corte específico não localizado em CORTES. `app/docs/PROMPTS.md:3377`, `app/docs/RELATO-ARQUIVO.md:58869-58874`, `app/docs/CORTES.md:1016-1020`.

Consultas complementares e detalhes enviados ao agente principal. Nenhum caso real de dezembro/janeiro demonstrado pelos dados fornecidos.

## 01/01 16:48 · sessao 9bc9df3171ae · - · - · origem=Ronald (tmux)

- **2016 — JA FAZ.** Pouso em 13/12 às 08:20. 2.997/3.000 beacons, 379 usuários em 04/11. O navegador incompatível recebe instrução para baixar pelo link existente. Clique real pendente. `app/docs/BACKLOG.md:2016`, `app/templates/holerite/ver.html:254`, `app/docs/RELATO.md:10810`.
- **2018 A/B — JA FAZ.** Veto centralizado, wizard responde 400 com motivo, toast apresenta texto curto. Quatro POSTs em 04/11, 07:34–07:57. Recusas sem persistência no modelo, contagem posterior de pessoas e dias [nao verificado]. `app/escala/folgas.py:812`, `app/escala/views_wizard.py:225`, `app/templates/core/_dialogo.html:61`, `app/docs/PROMPTS.md:1828`.
- **2127 — FATIA DE O280/BATERIA.** Sem vez até espúrias/E4d, sem teto próprio. O teste comum já contém casos de escala e ausência. `app/docs/CORTES.md:1014`, `app/ponto/tests/test_o280_bateria_da_lei.py:2021`, `app/ponto/tests/test_o280_bateria_da_lei.py:2110`.
- **2131 — LISTA AO DP.** O juiz ainda usa a flag atual para todos os dias; peneira em 19/12: 1 pessoa/3 dias na comp11, 1/10 na comp12. Diferença em exportada vai ao DP. `app/core/constants.py:13`, `app/escala/services/leitor_celula.py:502`, `app/docs/BACKLOG.md:2131`, `app/docs/PROMPTS.md:1879`.

As sondas somente leitura, campos dos modelos e limites de validade foram enviados ao agente principal.

## 01/01 16:45 · sessao 18845d35cdf6 · ENTRADA-LOTE48-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:2013-2131 [nao verificado na cópia]

A leitura dos arquivos ainda não foi executada. As 18 linhas fornecidas permitem identificar registros de fechamento e medidas históricas, mas a situação no commit, as consultas exatas e a classificação definitiva permanecem [nao verificado]. [nao verificado]

## 01/01 16:44 · sessao 6002ddaff3cc · ENTRADA-LOTE47-0101 · leitura · origem=Code

RESUMO: achado | proximo: GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA, abrir instrumento em uma volta | onde: bin/gerar_diagrama.py:15

**Entrada e consultas**

O anexo embutido confere com `app/docs/BACKLOG.md:1987–2010`. O arquivo `x_1_linhas.md` não estava disponível. O estado atual de produção e o HEAD git ficam [nao verificado].
As sondas abaixo são propostas somente leitura, sem execução. Usar `(m,a)=(12,2026),(1,2027)`, `W(c)=janela_fechamento(m,a,c.empresa)` e contar cada conjunto `P` de `(colaborador_id,dia)` por `(len({c for c,d in P}),len(P))`. Janeiro ainda incompleto. `app/ponto/janelas.py:22–68`.
Teto zero para itens encerrados. Alterar motor v2, competência exportada, escala, vínculo ou migration exige a autorização indicada na PARADA 2. `CLAUDE.md:193–196,255–283`. Todas as contagens atuais estão [nao medido].

### Entrada dos 18 itens

**1987 — R1-FLIP-NAO-VIROU.** Fechada em 26/10 21h5x. Dos 92 pares aparentes, restaram 12, 18,4 h, 11 pessoas, classificados BATIDA/CADASTRO. A recusa de inverter marca ambígua está correta. Exemplo de teste: 03/08 11h50, marca S a 15 minutos do marco oposto, conserva S. Saída pela fila humana/admin. L-099. `app/docs/BACKLOG.md:1987`, `app/ponto/turnos.py:2619`, `app/ponto/tests/test_flip_estrito.py:26`.
Sonda: `avaliar_fila(dias=(hoje-ini).days+2,agora=agora)` → `P={(i['cid'],i['dia']) for i in itens if i['veredito']=='humano' and CelulaDia.objects.filter(colaborador_id=i['cid'],data=i['dia'],trabalha=True).exists()}`, recortado por W. Mede recusas humanas. Os 12 casos exatos atuais [nao verificado]. Juiz compartilhado com PIRAMIDE. `app/ponto/services/flip_auto.py:258–331`, `app/escala/models.py:1974–1994`, `app/core/juizes.py:220`.
**1988 — ECO-FLUSH.** Pousada. Col478, E de 18/10 18h58 recebida 19/10 19h01m44s, seguida da E verdadeira 18h59 às 19h01m48s. Antes descartava a entrada verdadeira. Correto: pareamento até 20/10 06h55, 716 minutos brutos. Teto de 14 h já implementado. Medida 26/10: 1 eco ≥20h, 7 entre 3–20h, 1 abaixo de 3h. `app/ponto/turnos.py:351–381`, `app/ponto/tests/test_eco_flush_mesmo_turno.py:29–37`, `app/docs/BACKLOG.md:1988`. Compartilha o juiz de pareamento com o calculador (`app/ponto/calculador/dia_e_pares.py:13`).
Sonda por colaborador: `bs=list(batidas_apuraveis(c)); _marca_ecos_flush(bs,cont_max_s=float('inf')); antigos={b.pk for b in bs if b._eco_flush}; _marca_ecos_flush(bs)`. Contar em W as marcas de `antigos` agora sem eco, pelo dia de `dias_das_batidas_identificadas`. `app/ponto/models.py:26–81`, `app/ponto/turnos.py:3126,3200`.
**1989 — EMPRESA-ID-ISDIGIT.** Fechada. Em 26/10 09h5x, `empresa_id=²` dava HTTP 500. Hoje o selo exige 200, com filtro ignorado. Validação `isdecimal()` e `isascii()`. Pessoas/dias de requisições inválidas [nao medido]. O modelo de auditoria não guarda querystring/status HTTP. `app/relatorios/views.py:1597`, `app/relatorios/tests/test_relatorio_janela_da_empresa.py:62–66`, `app/core/models.py:349–377`.
**1993 — FECHAMENTO-REFERENCIA-POR-POSICAO.** Fechada 26/10 23h5x. Teste de 05/10 às 12h: vínculo A termina 05/10, B cobre o fim da competência. Antigo `[-1]` respondia A, correto B. Hoje `vinculo_de_referencia` pergunta ao juiz. Zero empates nas comps 09–11, DIFF 0/588 na 10. Cruza O280 em `app/ponto/services/fechamento.py:133–151,1106`, `app/ponto/tests/test_referencia_pergunta_a_juiza.py:16–51`, `app/docs/BACKLOG.md:1993`.
Sonda: para `c` em `universo_da_competencia(m,a)`, carregar `C=celulas_do_periodo([c.pk],ini,fim)` e `S=sorted(escalas_do_periodo(c.pk,ini,fim,mais={x.escala_geradora_id for x in C.values() if x.escala_geradora_id}),key=lambda e:e.data_inicio)`. Comparar `S[-1] if S else None` com `vinculo_de_referencia(c.pk,ini,fim,S,C)`. Para divergentes, contar dias de `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor')`. Mede exposição da referência. `app/ponto/services/fechamento.py:511,753`, `app/ponto/models.py:315–329`.
**1994 — CATRACA-DA-PERGUNTA-2.** Pousada 26/10 03h0x com 10 cópias; depois chegou a zero. `copias(APP)` e selo exigem o mapa vazio. Fechamento, exportação e prévia delegam. Medida de código, pessoas/dias inaplicáveis. Registro compartilhado com PIRAMIDE. `app/core/censo_pergunta2.py:33–37`, `app/escala/tests/test_contract_juiz_escala.py:351–385`, `app/docs/CORTES.md:794`, `app/core/juizes.py:1346`, `app/folha/export.py:1529`, `app/folha/previa.py:63`.
**1995 — DOIS-DESTINOS-NA-LINHA.** Ainda existem duas fontes. Em 25/10 21h1x, duas pessoas recebiam PAI-12x36.4 e simultaneamente “sem proposta”. Correto: uma autoridade. Destino individual correto [nao verificado]. `app/escala/services/regua_na_lista.py:23–38`, `app/ponto/services/esmeril_espelho.py:253–306`, `app/templates/escala/cadastro_x_realidade.html:31,51`. Corte original `app/docs/PROMPTS.md:1461`, reforçado em `app/docs/CORTES.md:3739,4181–4197`. Registrada até outra palavra. **Autoriza unificar as duas sugestões de Cadastro x Realidade?**
Sonda por dia `d`: `s(k)=MetricaSnapshot.objects.filter(chave=k,escopo='frota',data_ref__lte=d).order_by('-data_ref','-calculado_em').first()`. Contar IDs com algum `destino` em `s('termometro_regua').detalhe['por_colab']` e texto iniciado por `sem proposta:` em `s('esmeril_espelho').detalhe['destino']`. Dias são fotografias da lista. `app/inteligencia/models.py:81–104`.
**1996 — BUG-LASTRO-VAI-E-VOLTA.** Absorvida. Col868, #29292, 173 trocas em sete dias desde 23/10 23h17. Antes fechava e reabria na rodada, correto zero troca sem fato novo. Hoje a reabertura consulta `recusa_da_reabertura`. `app/docs/BACKLOG.md:1996`, `app/chamados/models.py:1442–1468,1497–1516`.
**1997 — BUG-LASTRO-CLASSE-2.** Absorvida pela mesma cura. Em 25/10 17h5x, 16 chamados, #27920 às 07h02 e #34592 a cada cinco minutos. Registro de 17 trocas/24h e 229/7d. Correto zero. A premissa governa fechamento e reabertura. `app/docs/BACKLOG.md:1997`, `app/docs/RELATO-ARQUIVO.md:59597`, `app/chamados/signals.py:41–43`. Ambas compartilham o juiz registrado em `app/core/juizes.py:2509–2514`.
Sonda 1996/1997: `LogAuditoria.objects.filter(acao='estado_chamado',modelo='ChamadoColaborador',objeto_id__in=ChamadoColaborador.objects.filter(modulo_origem='batida_ausente').values('pk')).order_by('objeto_id','criado_em','pk')`. Aplicar aos pares consecutivos o predicado de `trocas_de_estado_em_loop`, excluindo `houve_fato_novo`; separar pelos atores dos respectivos crons e contar `(ch.colaborador_id,dia_do_fato(ch))` em W. Atribuição sem ator [nao verificado]. `app/chamados/services/vigia_loop.py:19–57`, `app/core/models.py:349–373`, `app/chamados/models.py:51–86`.
**1998 — SETE-CRONS.** O plano foi absorvido. Seis viraram vigia, um virou prazo. A classificação antiga hoje está superada. `app/config/crons.py:2196–2258`. Sondas específicas, sempre agrupadas por pessoa/dia do fato em W:
- **Disparar perguntas:** vigia desde 09/11. `contador_fio_mudo(ini=ini,fim=fim,hoje=hoje,agora=agora)['alvos']` e `motivos_que_o_evento_deixou` nas `CelulaDia` da janela, respeitando `_ontem_em_janela`. Esperado zero. `app/chamados/management/commands/disparar_perguntas_competencia.py:77–126,177–197`.
- **Fechar becos:** vigia desde 26/10. Contar `(d.colaborador_id,dia_do_fato(d.chamado))` para `DisputaSupervisao.objects.filter(fechada_em__isnull=True)` com `becos.classificar(d)==becos.FECHAVEL`. Esperado zero. `app/chamados/management/commands/fechar_becos_disputa.py:27–70`.
- **Fechar lastro:** vigia desde 06/11. `P={(ch.colaborador_id,d) for ch,marca,d in com_lastro_sem_evento(julgar())}`. Outubro: fila 2.887, (a)1, (b)0, (c)0, 13 sem marco. `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49–83`, `app/docs/BACKLOG.md:1998`.
- **Reconciliar chamados:** vigia desde 05/11. Em `ChamadoColaborador.objects.filter(status_local__in=VIVOS)`, excluir colaboradores com evento pendente, aplicar `_veredito_premissa`, CSF, `retencao_da_retratacao` e `reconciliaria`, conforme o bloco real 68–96. Acrescentar pares de perguntas absolvidas, rejunção, células absolvidas sem evento e `EventoCelula` morto pelos predicados 99–119. `app/chamados/management/commands/reconciliar_chamados.py:68–142`.
- **Reconciliar fantasmas:** vigia desde 26/10. Filtrar `ChamadoColaborador` por `modulo_origem__in=MODULOS_FANTASMAS,status_local__in=VIVOS`; incluir dia estruturado sem turno aberto quando `premissa_avaliar` responde escopo verdadeiro e premissa morta. Os dois casos antigos, sem identificação [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:157–222`.
- **Reconciliar órfãs:** vigia desde 29/10. `PerguntaDisputa.objects.filter(pk__in=orfas_pela_lampada_sem_evento()).values_list('colaborador_id','data_evento')`. Esperado zero. `app/ponto/management/commands/reconciliar_perguntas_orfas.py:29–36`, `app/chamados/models.py:3048–3058`.
- **Termômetro:** prazo desde 27/10. Para cada `CelulaDia.objects.filter(data__range=W).select_related('escala_geradora')`, incluir se `deve_vetar_regua(c.escala_geradora)` e contar pessoa/dia. Mede exposição ao escore atual. Cadastro vai à lista. `app/escala/regua_defesa.py:635–645`, `app/escala/models.py:1141–1144`.
1998(a) evento atômico, antirrecursão e selos já existem. (b) S143 consulta `pode_fechar`. (c) prazo L-101. (d) pausa de emissor tem dono, saída e tripwire, L-062. (e) escore tem escritor único e leitores declarados. `app/ponto/portas/celula.py:1783–1793`, `app/ponto/signals.py:102–114`, `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83–112`, `app/chamados/signals.py:100–137`, `bin/pausar.sh:66–72`, `app/docs/LEIS.md:98,129`. Cruzamento de juiz com PIRAMIDE registrado em `app/core/juizes.py:2509–2514`.
**1999 — LASTRO-DEGRAU-2.** Ainda tem comparação linear. O fechamento pelo evento já exige lâmpada. Teste 12/12, E07h05/S19h01 com cobrança E07h00 e sem ata: vigia conta um escape, fechamento permanece impedido. Medida 28/10: 0/2.154 mudariam, 13 sem marco. Sonda dos escapes: `P={(ch.colaborador_id,d) for ch,marca,d in com_lastro_sem_evento(julgar()) if marcos_acesos_do_dia(ch,d) is None}`. A migração continua nominalmente no grupo congelado em 29/12. `app/ponto/services/lastro.py:354–369,512–524`, `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:235–264`, `app/docs/RELATO-ARQUIVO.md:49233`, `app/docs/BACKLOG.md:963`, `app/docs/CORTES.md:3695–3707`. **Autoriza retomar o degrau 2 pelo juiz do papel do par?**
**2000 — GERAR-DIAGRAMA.** Achado vivo. Em 25/10 14h3x, o comando regenerou na árvore viva e deixou a cópia com diagrama antigo e suíte vermelha. Hoje continua fixo em `saas_core`. Correto: regenerar a cópia solicitada. Pessoas/dias inaplicáveis, dano de instrumento documentado. Considero atendida a exceção da moratória para bug que trava pouso de produto. Nenhum arquivo guardado precisa mudar. `bin/gerar_diagrama.py:15–16`, `app/core/tests/test_selo_diagrama_do_codigo.py:47`, `app/docs/RELATO-ARQUIVO.md:50364,51178`, `app/docs/BACKLOG.md:3445`, `app/docs/PROMPTS.md:3870`, `app/docs/CORTES.md:5157`.
**2001 — CRON-SOMBRA-65-MIN.** Fechada. 25/10 14h5x, 65 min contra corredor de 63 min, render recusava. Hoje piso 00h13, vizinho 04h25, duração versionada 11.986 s, cabe. Duração real atual [nao verificado]. Sonda mínima: render da configuração sem instalação; pessoas/dias inaplicáveis. `app/config/crons.py:248–249,276–313`, `app/config/crons_duracao.json:91`.
**2002 — DEPLOY-AGENDADO-OCTAL.** Fechada. 25/10 14h5x, disparo 06h08 aparecia como 06h00. Conversão decimal já implementada. Sonda mínima: fixture de minuto `08`, saída `06:08`. Pessoas/dias inaplicáveis. `bin/deploy_agendado.sh:90–92`, `app/docs/BACKLOG.md:2002`.
**2004 — GESTÃO HE.** Já faz. 25/10 16h3x, quatro usuários antes recebiam 404; correto 200 para `autorizar_he`. A tela aceita ambas as permissões. Sonda atual `len([u.pk for u in User.objects.filter(is_active=True) if tem_acao(u,'autorizar_he') and not tem_acao(u,'ver_folha')])`. Dias de acesso histórico [nao verificado]. Cruza livro em `app/ponto/views.py:924–930`, `app/ponto/tests/test_bo_gestao_he_acesso.py:29–40`, `app/colaboradores/mixins.py:348–365`.
**2005 — R1-ESTRUTURA-91.** 25/10 16h39, 91 dias/444,9h/38 pessoas; 26/10 13h20, 33/91,7h/16. Em 04/12 constam dois deltas −60 e pares +11/+13. Hora e resposta correta individual [nao verificado]. O oráculo e a retomada da DIA estão congelados. Sonda proposta, condicionada à palavra: `e6_oraculo --mes 12 --ano 2026` e `e6_oraculo --mes 1 --ano 2027`, sem opções de gravação. Cruza motor v2 e fechamento da O280. Casos de cadastro/batida vão ao DP. `app/docs/BACKLOG.md:2005`, `app/ponto/management/commands/e6_oraculo.py:291–350,445–470`, `app/docs/CORTES.md:3695–3707,3750`. **Autoriza retomar a medição de uma família R1 pela regra?**
**2006 — CARIMBO CCT.** Fechada. Teste: 21/09–05/10 CCT A, 06–14/10 CCT B. Correto dois carimbos, já exibidos no PDF e tela. Sonda: para `FechamentoMensal.objects.filter(mes=m,ano=a)`, obter `R=autoridade_do_periodo(f.colaborador,*W(f.colaborador)).regua_por_fatia`; contar pares das fatias com fonte ausente e comparar `carimbo_da_convencao(R,ini,fim)` aos leitores. Cruzamento O280 no fechamento. `app/ponto/models.py:410–414`, `app/ponto/services/espelho.py:1021–1054`, `app/ponto/services/fechamento.py:349–354`, `app/relatorios/pdf_espelho.py:425`, `app/ponto/tests/test_carimbo_da_convencao.py:152–196`.
**2007 — RÉGUA VIGILANTES.** Fechada. Em 25/10 18h35, seis atos, seis trilhas; antes zero. Motivo novo obrigatório, parâmetros iguais e zero dinheiro alterado. Sonda `AplicacaoConvencao.objects.filter(empresa_id__in=[1,2,4]).values_list('pk','sindicato_id','ativo','motivo')`; para cada fechamento/dia em W dessas empresas, agrupar `regua_para(c,d)['fonte']` e contar pessoas/dias fora da fonte Vigilantes. Trilha: `LogAuditoria.objects.filter(modelo='AplicacaoConvencao',criado_em__date__range=(ini,fim))`. A porta existente resolve. `app/core/models.py:122–168,349–373`, `app/core/services/aplicacao_convencao.py:67–156`, `app/core/regua_cct.py:357–446`, `app/docs/RELATO-ARQUIVO.md:50296–50301`.
**2010 — V-FASE-FILA-PENDENTE.** Registro ainda existente, agora na linha 1006. View já lê `ultimo_lavrado`. Caso antigo: 30/10, comp 11 omitida; medida de 11/341 vínculos, erro atual da view [nao verificado]. Sonda `censo_fase_12x36 --mes 12 --ano 2026` e correspondente janeiro, sem `--lavrar` nem `--curar`; contar pares retornados por `dias_de_fase_as_of`. Falta comprovar condição literal, universo não vazio, contador com RED e reversão pela L-118. Cruza PIRAMIDE em `app/core/juizes.py:1006–1007`, `app/api/views_mensageria.py:1687–1710`, `app/escala/services/fase_12x36.py:117–148`, `app/docs/CORTES.md:768`, `app/docs/LEIS.md:141`. **Autoriza baixar o pendente pela leitura da lavra, com contador e reversão?**

### Fecho

| BACKLOG.md | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 1987 | Flip | LISTA AO DP | Causa de batida e cadastro | app/docs/LEIS.md:124 |
| 1988 | Eco flush | JA FAZ | Teto de 14 horas | app/ponto/turnos.py:351 |
| 1989 | Empresa ID | JA FAZ | Validação decimal ASCII | app/relatorios/views.py:1597 |
| 1993 | Referência | JA FAZ | Consulta vínculo do dia | app/ponto/services/fechamento.py:133 |
| 1994 | Catraca | JA FAZ | Zero cópias declaradas | app/core/censo_pergunta2.py:35 |
| 1995 | Dois destinos | ESPERA PALAVRA | Tela preservada por corte | app/docs/CORTES.md:4181 |
| 1996 | Lastro vai e volta | JA FAZ | Guarda de reabertura | app/chamados/models.py:1442 |
| 1997 | Classe 2 | JA FAZ | Mesma premissa | app/chamados/models.py:1497 |
| 1998 | Disparar | JA FAZ | Vigia | app/config/crons.py:2209 |
| 1998 | Becos | JA FAZ | Evento fecha | app/config/crons.py:2213 |
| 1998 | Lastro | JA FAZ | Evento fecha | app/config/crons.py:2217 |
| 1998 | Reconciliar | JA FAZ | Consumidor do evento | app/config/crons.py:2235 |
| 1998 | Fantasmas | JA FAZ | Evento da batida | app/config/crons.py:2239 |
| 1998 | Órfãs | JA FAZ | Evento da lâmpada | app/config/crons.py:2243 |
| 1998 | Termômetro | JA FAZ | Papel prazo | app/config/crons.py:2255 |
| 1998 | a–e | JA FAZ | Guardas, prazo e escritores existentes | app/ponto/portas/celula.py:1783 |
| 1999 | Degrau 2 | ESPERA PALAVRA | Grupo nominal congelado | app/docs/BACKLOG.md:963 |
| 2000 | Diagrama | OBRA | Ainda escreve na árvore errada | bin/gerar_diagrama.py:15 |
| 2001 | Sombra | JA FAZ | Corredor comporta duração versionada | app/config/crons.py:248 |
| 2002 | Octal | JA FAZ | Conversão decimal | bin/deploy_agendado.sh:90 |
| 2004 | Gestão HE | JA FAZ | Permissões alternativas | app/ponto/views.py:924 |
| 2005 | R1 | ESPERA PALAVRA | Oráculo e DIA congelados | app/docs/CORTES.md:3750 |
| 2006 | Carimbo | JA FAZ | Fonte por fatia | app/ponto/services/espelho.py:1021 |
| 2007 | Vigilantes | JA FAZ | Porta auditada | app/core/services/aplicacao_convencao.py:67 |
| 2010 | Fase | ESPERA PALAVRA | Condição de baixa pendente | app/docs/LEIS.md:141 |

### Pedido do construtor — GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA

**CASO-DE-ORIGEM** — 25/10 14h3x, diagrama da cópia continuou antigo após regeneração. `app/docs/RELATO-ARQUIVO.md:50364`.
**ARQUIVOS** — `bin/gerar_diagrama.py`, `app/core/tests/test_selo_diagrama_do_codigo.py`, selo de host específico para o atalho.
**decisoes** — Aceitar `--dir <copia>`, conferir destino e usar a montagem de cópia existente. Preservar os chamadores da árvore viva. L-105. `bin/molde_fatia/rodar.sh:19`, `app/docs/LEIS.md:133`.
**RED** — Invocar o atalho de uma cópia com subprocesso simulado. Exigir montagem daquela cópia e recusa de `docker exec saas_core`. Hoje cai pela constante `CMD`. `bin/gerar_diagrama.py:15–16`.
**leitores** — Selo do diagrama e cadeias de marco. `app/core/tests/test_selo_diagrama_do_codigo.py:47`, `bin/molde_fatia/cadeia.sh:41`.
**escritores** — O gerador existente de ARQUITETURA.mmd e MAPA.md. `app/core/management/commands/gerar_diagrama.py:1539–1563`.
**perguntas de lei (0)** — A exceção do instrumento está escrita. `app/docs/BACKLOG.md:3445`.
**PROIBIDO** — Tocar produção durante a prova, motor, juízes, crons, dados e migrations. `CLAUDE.md:158,193–196`.
**TETO** — Uma volta proposta, prova isolada e pouso próprio de instrumento. `app/docs/LEIS.md:133`, `CLAUDE.md:277–281`.

## 01/01 16:42 · sessao 20fb4d4df40d · - · - · origem=Ronald (tmux)

**1996–1997 — JA FAZ.** As duas linhas foram absorvidas por REABRIR-PERGUNTA-A-PREMISSA, pousada em `bdfad18fe`. Fechar e reabrir passam pela mesma premissa. O vigia conta exclusivamente trocas sem fato novo. Janeiro e dezembro [nao medido]. `app/docs/BACKLOG.md:1910`, `app/chamados/models.py:1442-1468`, `app/chamados/services/vigia_loop.py:19-57`.

**1998 — JA FAZ.** Seis crons são vigias e o termômetro é prazo. Os eventos substituíram as varreduras, com guarda de recursão, selo da ordem dos receivers e teto do chokepoint. `app/config/crons.py:2196-2258`, `app/ponto/signals.py:102-114`, `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-112`, `app/ponto/tests/test_selo_chokepoint_escrita.py:73`.

**1999 — ESPERA PALAVRA.** O degrau 2 permanece linear. Sua migração consta nominalmente no grupo congelado em 29/12. Autoriza retomar o degrau 2 perguntando ao juiz do papel do par? `app/ponto/services/lastro.py:354-369`, `app/docs/BACKLOG.md:963`, `app/docs/CORTES.md:3695-3707`.

**2000 — OBRA de instrumento pela exceção da moratória.** O erro determinístico de endereço permanece, com suíte vermelha no marco B2 e escrita na árvore viva documentadas. Um comando de cópia explícito e a orientação correta no selo constituem uma volta sugerida. `bin/gerar_diagrama.py:15-16`, `app/core/tests/test_selo_diagrama_do_codigo.py:47`, `app/docs/RELATO-ARQUIVO.md:50364`, `app/docs/BACKLOG.md:3445`.

**2001–2002 — JA FAZ.** O intervalo atual comporta a duração versionada da sombra e o listar converte os horários em base decimal. `app/config/crons.py:248-249`, `app/config/crons_duracao.json:91`, `bin/deploy_agendado.sh:90-92`.

As consultas detalhadas e os casos de origem foram transmitidos ao agente principal. Nenhuma suíte ou consulta de produção foi executada. [nao verificado] quanto ao estado efetivo de produção. [nao verificado]

## 01/01 16:40 · sessao cbe392b73528 · - · - · origem=Ronald (tmux)

- **1987 — LISTA AO DP/FECHAR.** Medidos 12 pares, 18,4 h, 11 colaboradores em 26/10; todos BATIDA/CADASTRO ou teste. `app/docs/RELATO-ARQUIVO.md:49935`. A regra conserva tipo ambíguo, com limite 10 min e margem 30; `app/ponto/turnos.py:2619`. A fila ainda pode propor múltiplos flips seguros pela célula em `app/ponto/services/flip_auto.py:318`. A sonda atual conta `(cid,dia)` de recusas humanas em `avaliar_fila`, cruzando `CelulaDia.trabalha=True` e a competência. Ela mede a fila; a população exata dos 12 em dezembro/janeiro permanece [nao verificado].
- **1988 — JA FAZ.** `app/ponto/turnos.py:351` impõe teto 14 h. Caso 19/10, E 18:59 chegada 19:01:48, precedida da E retida 18/10 18:58, S 20/10 06:55. Antes pagava 0; regra e teste exigem 716 min. `app/ponto/tests/test_eco_flush_mesmo_turno.py:4`. Sonda compara `_marca_ecos_flush(bs,cont_max_s=float('inf'))` com chamada default sobre `batidas_apuraveis(c)`, agrupando PKs que perderam eco por `dias_das_batidas_identificadas`; campos em `app/ponto/models.py:26`, funções `app/ponto/turnos.py:3126`, `:3200`.
- **1989 — JA FAZ.** `empresa_id=²`, antes 500, hoje teste espera HTTP 200 com filtro ignorado. `app/relatorios/views.py:1597`, `app/relatorios/tests/test_relatorio_janela_da_empresa.py:62`. Contagem colab-dia inaplicável. LogAuditoria não guarda status HTTP nem querystring. `app/core/models.py:349`.
- **1993 — JA FAZ.** Referência consulta `vinculo_do_dia` de fim para trás, retorna None sem vínculo. `app/ponto/services/fechamento.py:133`, `:1106`. Caso sintético 05/10 12:00, A inicia 25/09 termina 05/10, B ativo desde 01/09, janela até 20/10: antigo A, correto B. `app/ponto/tests/test_referencia_pergunta_a_juiza.py:16`. Sonda compara `S[-1]` à função atual com `S=sorted(escalas_do_periodo(...,mais=geradoras),key=lambda e:e.data_inicio)` e `celulas_do_periodo`; usa universo/competência de `fechamento.py:511`, `:906`. Dias associados vêm de `DiaPago(mes,ano,tipo='dia',versao='motor')`. Exposição da referência, não prova de dinheiro errado. Cruza O280 pelo arquivo fechamento.
- **1994 — JA FAZ.** 10→0 cópias em 26/10. `app/core/censo_pergunta2.py:35`, selo `app/escala/tests/test_contract_juiz_escala.py:351`, corte `app/docs/CORTES.md:794`. Fechamento, export e prévia usam autoridades em `app/ponto/services/fechamento.py:906`, `app/folha/export.py:1529`, `app/folha/previa.py:63`. Cruza PIRAMIDE no registro `app/core/juizes.py:1345`. Consulta AST `copias(APP)` mede código, unidade pessoas/dias inaplicável.
- **1995 — ESPERA PALAVRA.** Continua a dupla fonte da lavra: C7 lê `app/escala/services/regua_na_lista.py:23`, coluna lê `app/ponto/services/esmeril_espelho.py:253`; ambas aparecem em `app/templates/escala/cadastro_x_realidade.html:31` e `:51`. Mat 1220/1204, 25/10 21:1x, exibiam Realocar PAI-12x36.4 e sem proposta; a escolha correta de destino individual [nao verificado]. Corte original `app/docs/PROMPTS.md:1461`, registro para construir `app/docs/GRADE-MESTRA.md:811`; cortes posteriores preservam a tela `app/docs/CORTES.md:3739`, `:4181`, `:4197`. Consulta fotos `MetricaSnapshot` de cada dia, última `data_ref<=d`, cruzando `detalhe['por_colab']` de chave `termometro_regua`, itens com destino, com `detalhe['destino']` de chave `esmeril_espelho`, texto iniciado em `sem proposta:`; contagem de pessoas/dias da fotografia disponível. `app/inteligencia/models.py:81`. **Autoriza unificar as duas sugestões na lista Cadastro x Realidade?**

## 01/01 16:40 · sessao 11e1460508ae · - · - · origem=Ronald (tmux)

- **2004 — JA FAZ.** A tela aceita ambas as permissões. Caso de 25/10, 16h33, quatro usuários passaram de 404 para acesso permitido. Teto zero. Cruza o livro em `app/ponto/views.py:924-930`, com teste em `app/ponto/tests/test_bo_gestao_he_acesso.py:29-40`.
- **2005 — ESPERA PALAVRA.** Medida de outubro caiu de 91 para 33 dias estruturais, sem confirmação atual. O corte congela o ESPELHO-VERDADE e determina lista ao DP e supervisor. `app/docs/BACKLOG.md:2005`, `app/docs/CORTES.md:3695-3703,3750`. Motor e fechamento cruzam O280. Autoriza retomar a medição de uma família R1 após separar cadastro e batida?
- **2006 — JA FAZ.** Fonte carregada por fatia, carimbo único na tela e PDF. `app/core/regua_cct.py:545-568`, `app/ponto/services/fechamento.py:349-354`, `app/ponto/services/espelho.py:1021-1054`, `app/templates/ponto/espelho.html:28`, `app/relatorios/pdf_espelho.py:425`. Impacto atual [nao medido].
- **2007 — JA FAZ.** Motivo novo obrigatório e trilha auditável. Seis atos registrados em 25/10, 18h35, sem mudança monetária. `app/core/services/aplicacao_convencao.py:67-156`, `app/core/views_config.py:435-441`, `app/docs/RELATO-ARQUIVO.md:50296-50301`.
- **2010 — ESPERA PALAVRA.** A view já lê a lavra, mas o registro pendente permanece. Cruza PIRAMIDE em `app/core/juizes.py:1006-1007`. As quatro condições de baixa precisam ser satisfeitas por `app/docs/LEIS.md:141`. Autoriza baixar o pendente com contador da frota e nota de reversão?

Consultas exatas, modelos verificados e referências complementares encaminhados ao agente principal.

## 01/01 16:34 · sessao 6365cd2abff9 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/core/tests/test_configuracoes_no_modelo.py:29

Construção concluída na cópia. Conferência estática realizada. Certificação da suíte [nao verificado]. [nao verificado]

### Entrega

| Requisito | Implementação |
|---|---|
| H-1 | Título da casa em `app/templates/core/config/hub.html:5`. |
| H-2 | Quatro quadros `hx-card` com `hx-card-title`, na ordem pedida. `hub.html:11,25,33,65`. |
| H-3 | Quatro SVGs decorativos com `aria-hidden="true"`. `hub.html:11,25,33,65`. |
| H-4 | Os 21 itens possíveis, endereços, condições e comentários conferidos contra o HEAD. `hub.html:13-70`. |
| H-5 | Grade responsiva com mínimo de 280px e CSS restrito à capa. `app/static/css/hasner-ponto.css:442-444`. |
| H-6 | Índice pula de 10 para 12. Capítulo 11 retirado integralmente. `app/templates/core/manual.html:56-57,303-305`. |
| H-7 | Delimitador do teste alterado para `s12`. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160`. |
| H-8 | Matriz de direitos, Manual e 12 combinações de navegador previstas. `app/core/tests/test_configuracoes_no_modelo.py:16-49`. |

O navegador foi parametrizado com o superusuário para alcançar os 21 itens. As demais contas são verificadas pela matriz de respostas Django (`test_configuracoes_no_modelo.py:30-46`).

### Teto

| Arquivo | Linhas de entrada |
|---|---:|
| `hub.html:5` | 14 |
| `hasner-ponto.css:441` | 4 |
| `manual.html:57` | 0 |
| **Produto** | **18/40** |
| `test_configuracoes_no_modelo.py:1` | 49 |
| `test_rotulo_do_estado_nos_leitores.py:160` | 1 |
| **Testes** | **50/50** | [nao verificado]

Maior linha adicionada: 236 colunas. AST dos dois arquivos Python conferida.

### Oito defeitos para plantar

Todos os testes abaixo pertencem a `test_configuracoes_no_modelo.py`. [nao verificado]

| # | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `<h1>Configurações</h1>` → `<h1 style="font-size:16px">Configurações</h1>` (`hub.html:5`) | `test_hub_direitos_e_modelo:18` |
| 2 | Primeiro `class="hx-card"` → `class="card"` (`hub.html:10`) | `test_hub_direitos_e_modelo:19` |
| 3 | `href="#icon-building"` → `href="#icon-calendar"` (`hub.html:11`) | `test_hub_direitos_e_modelo:20` |
| 4 | `class="hx-btn justify-start">Feriados` → `class="hx-btn justify-start" style="font-size:14px">Feriados` (`hub.html:27`) | `test_hub_direitos_e_modelo:24` |
| 5 | `min(280px, 100%)` → `min(400px, 100%)` (`hasner-ponto.css:442`) | `test_hub_direitos_e_modelo:22` |
| 6 | `{% if contas_setores %}` → `{% if request.user.is_authenticated %}` (`hub.html:14`) | `test_hub_direitos_e_modelo:37` |
| 7 | `{% if request.GET.app == '1' %}?app=1{% endif %}` → `?app=1` (`hub.html:14`) | `test_hub_direitos_e_modelo:37` |
| 8 | Reinserir `<h2 id="s11">11. Importação AEJ</h2>` imediatamente antes do capítulo 12 (`manual.html:305`) | `test_manual_sem_11:49` |

### Provas pendentes

- RED anterior à cura, morte dos oito mutantes, suíte e testes leitores [nao verificado]. [nao verificado]
- Navegador nas duas cascas, cliques e fotos de antes/depois [nao verificado].
- Validação final pelo Code e verificador [nao verificado].

Perguntas de lei: **0**.

## 01/01 16:34 · sessao 13531c04a95f · ENTRADA-LOTE46-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; respeitar as esperas e as obras donas | onde: app/docs/CORTES.md:3691–3712

### Critério da entrada

- Menos de 10 pessoas, sem dinheiro errado exportado, leva à saída existente. Dependência de juiz em obra leva à dona. Toda construção exige teto. `CLAUDE.md:255–283`.
- Dezembro e janeiro não foram medidos. O anexo foi fornecido no pedido, mas seu arquivo e a pasta `logs/` não estão na cópia. [nao verificado]
- Nas consultas abaixo, repetir para `(m,a)=(12,2026),(1,2027)`, por empresa `e`, usando `ini,fim=janela_fechamento(m,a,e)`. Para um conjunto `S` de pares colaborador/dia, contar `len({c for c,d in S}),len(S)`. `app/ponto/janelas.py:66–70`. 
- Teto de nova construção de todos os itens abaixo: **zero voltas**. Motor v2, alteração de vínculo, escala, exportada ou migration dependem de autorização. `CLAUDE.md:190–195`; `app/docs/CORTES.md:1208`.

### Leitura dos 18 registros

**1959(a) — Recuperação no DIFF.** Vivo. Recupera o dia pelo juiz, mas o resumo omite quantas recuperações ocorreram. Exemplo sintético: um par recuperado, contador de recuperação ausente; deveria mostrar 1. [nao medido]. Cruza O280 em `app/ponto/management/commands/diff_calculador.py:253–339,625`. Sonda: para o universo da competência, obter `aut=autoridade_do_periodo(c,ini,fim,competencia=(a,m))`, `D=dia_das_batidas(c,ini,fim)`; reproduzir o mapa por `id(p)` das linhas 253–293 e contar os pares com entrada ausente desse mapa e dia único recuperável em `D`. Campos `Batida.pk,timestamp` em `app/ponto/models.py:27–29`. Saldo diagnóstico da O280.

**1959(b) — Autópsia do piso.** Ainda agrupa pelo intervalo entre marcas e atribui tudo ao primeiro dia. Exemplo sintético: 02/12 19h–03/12 07h e 03/12 12h–17h produzem um bloco de 1.020 min; jornadas distintas dariam 720 e 300 min. `app/ponto/management/commands/e6_piso_autopsia.py:77–106`; L-085, `app/docs/LEIS.md:119`. Sonda: `Batida.objects.filter(colaborador=c,retratada_em__isnull=True,timestamp__date__range=(ini,fim))`, incluindo as bordas da janela usadas pela autópsia, comparar os dias das entradas do bloco com `dia_das_batidas`. [nao medido]. Sem dano demonstrado, fechar a entrada.

**1960 — Hora offline.** Fechada em 23/12. O campo aninhado conserva a recepção; exemplo sintético de batida às 07h, recebida às 08h: campo 08h, resposta efetiva 07h, correta. `app/api/views.py:651,770–822`; `app/api/views_core.py:634–652`. Consulta `DisputaSupervisao.objects.filter(contexto__saida_sem_entrada__has_key='hora_tentativa')`, comparar `contexto['ultima_batida']['timestamp']`, `recebida_em` e `hora_tentativa`, agrupando pelo dia do juiz do ID da batida. `app/chamados/models.py:1987–2005`. Retratos anteriores podem ter sido sobrescritos. `app/chamados/services/disputa_emissao.py:593–619`. Cruza livro dos toques e ESMERIL-V2 nas duas views da API. [nao medido]

**1961 — S148 no chão.** Ainda erra perante L-030. Caso de teste de 07/12, 20:59:30 E e 21:00 S, UTC: responde `ignorada_intervalo`, conserva uma marca; a regra determina guardar o toque. `app/ponto/tests/test_bater_colisao_oposto.py:37–51`; `app/ponto/registro_batida.py:219–227`; `app/docs/LEIS.md:78`. A tentativa recusada não vira `Batida`; consulta histórica exata impossível pelo modelo. Sonda mínima: contar respostas `ignorada_intervalo` por pessoa/dia que formariam par, pela função real. [nao medido]. Cruza AEJ/livro e ESMERIL-V2 em `app/api/views.py:694–708`. O corte de 31/12 autoriza dossiê e textos, guarda a construção até nova palavra. **Ronald autoriza tratar os toques opostos no livro e rever S148 após medir o volume?** `app/docs/CORTES.md:4950–4969`.

**1962 — Selo do RELATO.** Absorvido pela VERMELHO-DE-BASE-0612-2210. Continua frágil: procura nomes no RELATO vivo, inclusive em relatos das próprias falhas. Em 06/12 19:22, uma falha em 19.755 testes. `app/docs/RELATO.md:7519,9376–9378`; `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–262`. L-109 manda rotacionar em três dias, `app/docs/LEIS.md:137`. Cura na dona, leitura estável dos dois registros, sem skip. Sonda de instrumento: censo dos testes leitores de RELATO e reprodução com pedido arquivado; pessoas/dias de produção não são unidade desse selo. Selos atuais [nao verificado].

**1963 — 14 sítios C.1.** Pousou em 1bed50241, 87→73; saldo C.1 zero. `app/docs/BACKLOG.md:1963`. As sete decisões permanecem: dia da tentativa, recusa de dia disputado, veto observado, presença apurável, intermitente sem âncora, pendente legado ao humano e ambos os lados pelo turno. `app/docs/CORTES.md:1022`. Em 07/12, 542 noturnas sem erro, `app/docs/RELATO.md:8023`. Caminhos provados por `app/api/tests/test_dia_batida_c1.py:42–100` e `app/ponto/tests/test_dia_batida_c1.py:117–253`. Consulta única dos 14 sítios [nao verificado]; sonda por sítio, comparando a saída com `dia_das_batidas`, sobre `Batida` da competência. Cruza livro/ESMERIL nas views da API e juiz da O280 em `app/ponto/turnos.py:3170`. Não reabrir.

**1964 — Entrada da saída.** Lista ao DP em 13/12, seis justificativas, três pessoas da empresa 2, zero competência entregue. `app/docs/RELATO.md:11961`. A aprovação ainda pode informar saída registrada sem criar marca. O correto seria não afirmar a criação inexistente. Horário real [nao verificado]. Consulta `Justificativa.objects.filter(colaborador__empresa=e,data_turno__range=(ini,fim),status__in=('pendente','aprovada'),saida_informada__isnull=False,batida_entrada__isnull=True,batida_gerada__isnull=True).values_list('colaborador_id','data_turno','status')`. `app/ponto/models.py:141–176`; `app/ponto/services/justificativa.py:385,423–488`. Cruza o livro em `app/ponto/views.py:1828–1855`. Mantém lista ao DP.

**1968 — HE100 dos 32.** Fechada em 26/10. Intermitentes, 47 dias/494,3 h, horas normais corretas; os demais, 124 dias/1.181,6 h, receberam destino na 1969. `app/docs/BACKLOG.md:1968`; `app/ponto/motor_calculo_v2.py:2903–2949`. Consulta `q=DiaPago.objects.filter(ano=a,mes=m,versao='motor',tipo='dia',minutos_previstos=0,horas_trabalhadas__gt=0)`; conferir zero pelo `minutos_previstos_do_dia`, estratificar por `escala_vigente`, tipo intermitente e `eh_dia_trabalho`. `app/ponto/models.py:320–358`; `app/escala/utils.py:2428–2467`. Cruza motor novo em `app/ponto/calculador/regras.py:491–525`.

**1969 — Folga da célula.** Cadastro, encerrada 27/10. Exemplo de teste: 01/10, 06h30–12h, 330 min normais, zero HE pendente, correto sem escala certa. `app/ponto/tests/test_he100_dia_sem_previsto.py:49–63,134–150`. Medidos 88 dias 12x36, 36 dias 6x1 e 415,6 h noturnas. `app/docs/BACKLOG.md:1969`. Consulta `q.filter(detalhe__folga_sem_escala_min__gt=0)` da 1968, confirmando `escala_certa_no_dia` falsa. `app/ponto/models.py:383`; `app/ponto/services/dia_pago.py:265–273`. Cabe em Cadastro x Realidade, `app/escala/urls.py:14–19`. Cruza `app/ponto/calculador/regras.py:503–510`; L-099, `app/docs/LEIS.md:124`.

**1972 — Dia da demissão.** Fechada: em 26/10, 16/16 vínculos fechavam em D e todo D de trabalho tinha DiaPago. O defeito de setembro não se repetiu. `app/docs/BACKLOG.md:1972`. Consulta: selecionar `Colaborador.objects.filter(data_demissao__range=(ini,fim),empresa=e)`; executar `recalcular_fechamento_mes(m,a,empresa_id=e.pk,colaborador_ids=ids,somente_leitura=True,lavrar_dias_pagos=False,coletar_furos=furos,calcular_devido=True)`; contar `(cid,d)` em `furos` com `d==data_demissao` e sem `DiaPago` motor/dia correspondente. `app/colaboradores/models.py:327`; `app/ponto/services/fechamento.py:654–700`; `app/ponto/services/dia_pago.py:299–302`. Separar cadastro e batida. Setembro continua guardado, `app/docs/BACKLOG.md:3424`.

**1973 — Esmeril.** Pousado 01632417. O censo atual vê literais de teto, inclusive os que estavam fora dos seis; existe censo BATIDA e placar de famílias. Em 26/10, 13 literais, 5/7 famílias, zero órfão BATIDA. `app/docs/RELATO-ARQUIVO.md:50008`; `bin/esmeril_turno_censo.py:228–262`, `bin/esmeril_batida_censo.py:268–274`, `bin/esmeril_familias.py:35–58`. Sonda pelos censos AST existentes. Consulta de pessoas/dias não se aplica ao instrumento.

**1977 — Quem acha o bug.** Pousado. Trailer inválido, como `gerente`, é recusado no teste; placar lê o Git e pre-push valida. `bin/tests/test_achado_por.sh:30–50`; `bin/pre-push.sh:17–19`; `bin/placar_code.sh:280–284`. Semente de 26/10, admin 1/4, `app/docs/RELATO-ARQUIVO.md:50004–50008`. Sonda `bin/achado_por.py::contar(commits(...))` por intervalo mensal, `bin/achado_por.py:44–55,78–85`. A unidade é commit, sem correspondência demonstrada com pessoas/dias.

**1978 — ID repetido.** Já curado pela PISTA-PESO, embora a linha antiga diga aberta. Em 19/12, 04:54:27, a volta leu os 24 testes do recorte `1219045427_9ecc7769`; quatro falsos verdes em 30 dias, zero pouso. `app/docs/RELATO.md:6386`. Hoje `pede` avança o segundo sob trava até o ID estar livre em ativos e arquivo. `bin/pista.sh:149–175`; selo `bin/tests/test_pista_admissao.sh:807–832`. Instalação em 24/12, `app/docs/CORTES.md:1767`; fechada 26/12, `app/docs/BACKLOG.md:2966`. Sonda por recibos de jobs, sem modelo de pessoas/dias.

**1980 — Turno de 21h.** Pousado em 26/10. Col879, 17/10 08h–18/10 05h27, 1.287 min brutos, 1.227 pagos antes; o selo espera zero pares fechados por marca errada. `app/ponto/tests/test_h_portao_teto_do_dia.py:6–35`. Frota antiga: 17 turnos acima de 14h. `app/docs/BACKLOG.md:1980`. Lei posterior transforma previsto+4h em aviso; v3 já faz, legado ainda corta. `app/ponto/calculador/dia_e_pares.py:38–54`; `app/ponto/turnos.py:1492–1517`; `app/docs/CORTES.md:3194`. Consulta `carga_dia_e_pares(ids,ini,fim,empresa=e)`, contar `(cid,d)` nas pendências `previsto mais 4h excedido` e comparar os pares legados. Saldo da O280, congelado até palavra própria. `app/docs/CORTES.md:3701,3750`. **Ronald mantém o saldo na bateria O280 até a troca do motor?**

**1981 — Retrato HE anterior.** Pousado a51b5dd4. Hoje o cron inclui a competência atual e a anterior enquanto não entregue. Em 26/10, 12h55–13h03, apareceram 229 dias e 54 pendências antes escondidos. `app/docs/BACKLOG.md:1981`; `app/ponto/management/commands/lavrar_he_pendente.py:32–42`; `app/ponto/services/he_pendente_lavrado.py:330–346`.

**1982 — Foto x vivo.** Fechada em 26/10 21h5x, zero fotos paradas em quatro empresas. O selo compara relógios: 20/10 06h39 contra 26/10 07h00 dá 1; fotos 07h00/07h03 dão 0. `app/ponto/tests/test_foto_x_vivo.py:40–55`; `app/ponto/services/he_pendente_lavrado.py:349–372`. Consulta para 1981 e 1982: `L.ler(e,m,a)` contra `L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,*janela_fechamento(m,a,e)))`; comparar estado e minutos por `(colab,data)` em `colabs[].dias[]`, somente competência não entregue. `app/inteligencia/models.py:81–96`; `app/ponto/services/he_pendente_lavrado.py:98–218`. Divergência atual [nao verificado].

**1983 — Import tardio instável.** Absorvida em 18/12 pela SELOS-DE-HOST-VERMELHOS-NO-MAIN. Duas ocorrências em 26/10, 10:1x e 13:5x, vermelho no laço e verde isolado. `app/docs/BACKLOG.md:1983`; `app/docs/CORTES.md:1094`. O selo ainda verifica a referência no ar, `bin/tests/test_import_tardio_contra_o_ar.sh:23–41`. Sonda: comparar referência e resultado por execução nos dois modos. Instabilidade atual [nao verificado]. Instrumento sem consulta de pessoas/dias.

**1985 — Dono lê a tela.** Pousado. Col980, 08/10 17h44 E, 09/10 06h E/18h S: BATIDA no dia 8, sem órfã no dia 9. `app/ponto/tests/test_dono_le_a_tela.py:7–11,53–63`. Em 26/10 ESTRUTURA 88→39, 49 passaram a BATIDA. `app/docs/BACKLOG.md:1985`. Consulta `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem CSV; estratificar dias divergentes pelo dono BATIDA e `batida_fora_de_turno`. `app/ponto/management/commands/e6_oraculo.py:100–115,216–231,323–346`. Lista ao admin pela L-099. A retirada do oráculo está guardada, `app/docs/BACKLOG.md:2981`.

**1986 — CxR com dia.** Pousado. Teste: 07/10 22h–08/10 06h, previsto 07h–19h; antes acusação sem dia, agora acusa 07/10 e pontualidade zero. CxR 631→770, tela e fechamento zero. `app/ponto/tests/test_l084_acusa_com_dia.py:7–34`; `app/docs/BACKLOG.md:1986`. Consulta `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e)`; para cada pessoa obter `espelho_do_colab(c,hoje,ini,fim,agora=agora)['resultado'].dias_cadastro_x_realidade`, contar pares pela chave `dia` e separar acusações sem dia. `app/ponto/models.py:410–415`; `app/ponto/services/espelho.py:1293–1306`. Cruzamento O280/motor, `app/ponto/motor_calculo_v2.py:2414–2430`. L-084, `app/docs/LEIS.md:118`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1959 | Recuperação DIFF | FATIA DE O280 | Mesmo instrumento da obra dona | `diff_calculador.py:281–302,625` |
| 1959 | Autópsia | FECHAR | Dano em produção não demonstrado | `e6_piso_autopsia.py:77–106` |
| 1960 | Hora offline | FECHAR | Resposta efetiva correta | `app/api/views.py:813–822` |
| 1961 | S148 | ESPERA PALAVRA | Medida pendente e livro fiscal guardado | `app/docs/CORTES.md:4950–4969` |
| 1962 | Selo rotacionado | FATIA DE VERMELHO-DE-BASE | Dona registrada | `app/docs/RELATO.md:9376–9378` |
| 1963 | Sete decisões/14 sítios | JA FAZ | Saldo C.1 zerado | `app/docs/BACKLOG.md:1963` |
| 1964 | Entrada da saída | LISTA AO DP | Três pessoas, nenhuma entregue | `app/docs/RELATO.md:11961` |
| 1968 | Intermitente | JA FAZ | Convocação paga normalmente | `app/docs/BACKLOG.md:1968` |
| 1968 | Demais escalas | LISTA AO DP | Absorvido pela 1969 | `app/docs/BACKLOG.md:1969` |
| 1969 | Folga | LISTA AO DP | Cadastro explica o resultado | `app/docs/LEIS.md:124` |
| 1972 | Demissão | FECHAR | Defeito não reproduzido | `app/docs/BACKLOG.md:1972` |
| 1973 | TURNO | JA FAZ | Censo de literais existente | `bin/esmeril_turno_censo.py:228` |
| 1973 | BATIDA | JA FAZ | Família esmerilhada | `bin/esmeril_batida_censo.py:268` |
| 1973 | Placar | JA FAZ | Contador implementado | `bin/esmeril_familias.py:35` |
| 1977 | Trailer, selo, placar, semente | JA FAZ | Instrumento pousado | `bin/achado_por.py:67–85`; `app/docs/BACKLOG.md:1977` |
| 1978 | ID | JA FAZ | Colisão evitada na origem | `bin/pista.sh:149–161` |
| 1980 | Turno 21h | JA FAZ | Caso original coberto pelo selo | `test_h_portao_teto_do_dia.py:30–35` |
| 1980 | Teto na lei posterior | ESPERA PALAVRA | Saldo guardado para troca do motor | `app/docs/CORTES.md:3750` |
| 1981 | Retrato anterior | JA FAZ | Cron inclui a anterior aberta | `he_pendente_lavrado.py:330–346` |
| 1982 | Foto x vivo | FECHAR | Invariante medida em zero | `app/docs/BACKLOG.md:1982` |
| 1983 | Import tardio | FECHAR | Absorvida pela dona dos selos | `app/docs/BACKLOG.md:1983` |
| 1985 | Dono | JA FAZ | Lê órfã efetivamente apurável | `e6_oraculo.py:100–115` |
| 1986 | CxR | JA FAZ | Acusação contém dia | `motor_calculo_v2.py:2414–2430` |

**Nenhuma OBRA independente abre neste lote.** As fatias seguem suas donas e as esperas seguem os cortes vigentes. `CLAUDE.md:255–283`; `app/docs/CORTES.md:3750,4965–4969`.

## 01/01 16:32 · sessao 3f9f48a98693 · - · - · origem=Ronald (tmux)

- 1959. Dois defeitos nos instrumentos ainda presentes. FATIA DE O280 para o DIFF, autópsia sem medida e sem dano comprovado. `diff_calculador.py:253–339,625`, `e6_piso_autopsia.py:70–106`.
- 1960. FECHAR. Campo aninhado ainda usa recebimento, resposta usa instante da marca. `api/views.py:651,770–778,813–829`. Medir somente contextos preservados, pois são sobrescritos em `chamados/services/disputa_emissao.py:593–619`.
- 1961. ESPERA PALAVRA. O teste de 07/12 demonstra recusa da saída 30 segundos após entrada. `ponto/tests/test_bater_colisao_oposto.py:37–51`. L-030 contrariada, volume [nao medido]. O livro fiscal espera autorização `CORTES.md:4950–4969`.
- 1962. FATIA DE VERMELHO-DE-BASE-0612-2210, dona registrada em `BACKLOG.md:2983`. Defeito de contrato persiste. O teste procura nomes no relato vivo, inclusive referências incidentais às próprias falhas. `ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–262`, `RELATO.md:7634,7793,8164`.
- 1963. JA FAZ. Pouso 1bed50241, 542 noturnas sem erro em 07/12. `RELATO.md:8023`, `CORTES.md:1022`.
- 1964. LISTA AO DP. 13/12, seis justificativas pendentes de três pessoas, nenhuma entregue. `RELATO.md:11961`. A aprovação individual ainda pode informar saída registrada sem criá-la. `ponto/services/justificativa.py:385,423–446,488`.

Consultas e ressalvas específicas das seis linhas encaminhadas à sessão principal.

## 01/01 16:32 · sessao 92cb3e52642e · O280 · leitura · origem=Code

RESUMO: confirma 4 de 4 | faltam 4 na classe | conserto 15 linhas de produto e 35 de teste | recomenda conta sobre os totais | proximo: AVISO com o numero | onde: app/ponto/calculador/pontualidade.py:73

### Os quatro bloqueios

1. **Confirmado.** 6,999999 ÷ 7 = 0,999999857143 segundo adicional noturno. Com seis casas, vira 1 na comparação. A semana devolve excedente positivo onde deveria devolver zero. `noturno.py:77; ajustes_semanais.py:80,87; pontualidade.py:73`.
2. **Confirmado.** Trabalho de 28.798,8 s, atraso e antecipada de 0,6 s cada. A variação absoluta soma 721,2 s, recusando a tolerância. O resíduo fecha antes de as duas parcelas desaparecerem. Resultado: identidade perde 1,2 s, descoberto zero e furo falso. `pontualidade.py:183–200; lavratura_dia.py:89–100`.
3. **Confirmado.** Duas noites de 0,6 s somam 1,2 s. A condição atual apaga ambas separadamente. Deve produzir a causa PR000573 e deixar o ajuste semanal indeterminado. `ajustes_semanais.py:60–62,84–85`.
4. **Confirmado.** No S6 modificado, crédito de 0,5 s e trabalho indeterminado. Abono sai `None` pela igualdade literal. Pela conta, deve sair zero. `test_v3_lavratura_dia.py:96; lavratura_dia.py:65–87`.

Os quatro são possíveis com a porta real. O PWA usa `timezone.now()` e grava o instante no `DateTimeField`, sem truncamento. A frequência efetiva de microssegundos e dos quatro casos é [nao verificado]. `triagem_batida.py:645,721–722; registro_batida.py:231; models.py:28`.

### Outros quatro pontos da classe

5. **Rateio semanal.** Cinco jornadas de 504 min. Na quinta e sexta, grade 12:36–22:00, pausa 16–17. Quinta bate `12:36 16:06 17:06 22:00:01` (HE recusada, janela desativada). Sexta bate `12:36:01 16:06 17:06 22:00:01` (autorizada). Excedente de 9/7 s. O primeiro trecho consome 8/7 s e o laço perde 1/7 s restante. `ajustes_semanais.py:87–97`.
6. **Tolerado e resto.** Grade 08:00:00.600000–17:00, pausa 12–13. Batidas `08:00:01.200000 12:00 13:00 17:00`. Previsto 480 min, tolerado 0,6 s e resto 0,6 s. Ambos desaparecem. O cadastro sem célula admite esses instantes pelo modelo. Ocorrência efetiva [nao verificado]. `lavratura_dia.py:94–96; escala/models.py:106,394–413,1392–1399`.
7. **Conflito de falta.** Grade 08–09, batidas `06:00 08:00:00.600000`, janela ativa, HE recusada, falta integral. O corte da entrada deixa trabalho de 0,6 s. A comparação literal acende conflito. Pela regra, falta de 60 min sem conflito. `pausa_janela.py:113–129; lavratura_dia.py:72–74`.
8. **Extra.** Mesmas batidas, sem falta, HE sem decisão. Trabalho de 0,6 s e pendência de HE. A comparação literal deixa extra indeterminada; a comparação do total do trabalho deve devolver zero, conservando a pendência no detalhe. `lavratura_dia.py:88,108; he_diaria.py:129–152`.

**Conferência restante:** `pontualidade.py:104–112,183,190–205` contém sinais de instantes, limite individual, recortes e rateio aritmético. `lavratura_dia.py:21–22` usa interseções para atribuir destino; previsto, falta e devido são valores cadastrados. `ajustes_semanais.py:23,47,87,99` contém divisor, carga cadastrada e totais já tratados. `cadastro.py:72–90`, `dia_e_pares.py:43–71,109–132` e `escala_certa.py:30–45` operam com cadastro, instantes, identidades e contagens. Nenhum outro ponto confirmado nesses seis arquivos.

### Conserto literal

Três bloqueios têm troca isolada de uma linha cada (1, 3 e 4); o segundo requer composição conjunta, inclusive com o achado 6. Proposta consolidada abaixo, com contagem de linhas que entram a partir desta cópia.

- `pontualidade.py:73` hoje `round(abs(total-limite)*60, 6) < 1`. Nova linha:
  `def sobra(total, limite=0, *, minimo=1): return 0 if round(abs(total-limite)*60, 7) < minimo else total-limite`
- `ajustes_semanais.py:60` hoje `any(sobra(diarios[d].noturno_relogio_min or 0) for d in dias if d in diarios)`. Nova linha:
  `noite_sem_cadastro = any(d in pr000573 for d in dias) and sobra(sum(diarios[d].noturno_relogio_min or 0 for d in dias if d in diarios))`
- `lavratura_dia.py:87` hoje termina em `0 if credito == 0 else None`. Nova linha:
  `abono = (None if conflito else saldo) if integral else min(disponivel, credito) if None not in (disponivel, credito) else (0 if credito is not None and not sobra(credito) else None)`
- `lavratura_dia.py:90` hoje limpa quatro parcelas individualmente. Retirar essa linha e substituir a linha 96, que limpa tolerado e resto, pelas cinco abaixo.

```python
        resto = None if residuo is None else residuo-tolerado
        parcelas = (atraso, antecipada, abono, extra, tolerado, resto)
        limpas = tuple(v and sobra(v) for v in parcelas)
        if not sobra(sum(abs((v or 0)-(l or 0)) for v,l in zip(parcelas,limpas))):
            atraso, antecipada, abono, extra, tolerado, resto = limpas
```

- `lavratura_dia.py:72` trocar `trabalho != 0` por `(trabalho is None or sobra(trabalho))`.
- `lavratura_dia.py:88` trocar `trabalho == 0` por `trabalho is not None and not sobra(trabalho)`.
- `lavratura_dia.py:98` trocar `resto < 0` por `sobra(resto) < 0`.
- `lavratura_dia.py:100` trocar `descoberto != 0` por `descoberto is None or sobra(descoberto)`.
- `lavratura_dia.py:101` trocar a condição `tolerado` por `sobra(tolerado)`.
- `ajustes_semanais.py:88` trocar `falta = max(0,bruto-pago-tolerado)` por `falta = max(0,sobra(bruto-pago-tolerado))`.
- `ajustes_semanais.py:92` trocar `if not sobra(falta):` por `if not sobra(falta,minimo=1e-7):`.

**15 linhas entram.** A limpeza conjunta preserva as parcelas quando a perda acumulada alcança um segundo. As decisões de descoberto e identidade continuam pela conta.

**Precisão:** em 12.480 min, um ULP vale aproximadamente 1,09 × 10⁻¹⁰ s. Sete casas dão resolução de 0,1 microssegundo, distinguindo inclusive o 1/7 de microssegundo real produzido pela hora reduzida. Oito casas também servem. Seis falham no achado 1. Limite para acumulações arbitrárias [nao verificado]. `pontualidade.py:73; noturno.py:77`.

### Cortar na origem

Duas linhas de produto. `dia_e_pares.py:24` acrescentaria `.replace(microsecond=0)` à conversão UTC. `dia_e_pares.py:104` passaria `ultima_batida` igualmente truncada, quando existente, para manter coerência com `turnos.py:1157–1170`.

Cada ponta perderia menos de 1 s. Mantido o pareamento, cada par ganha ou perde menos de 1 s físico, ou 8/7 s legais. Jornada de dois pares, menos de 2 s físicos; semana de cinco jornadas, menos de 10 s físicos. O pareamento também pode mudar junto ao limite de duração. `dia_e_pares.py:56–66; noturno.py:77`.

**A classe permanece mesmo com segundos inteiros.** O achado 5 demonstra isso: a hora de 52m30s produz frações de segundo legal. Recomendo conservar os instantes e limpar os totais, conforme o aval fornecido, item (1). `ajustes_semanais.py:92–97`.

O motor atual trunca segundos para o realizado e para a chave da ata, recuperando depois o instante bruto para dinheiro. `turnos.py:602–603,725–768; motor_calculo_v2.py:654–673,2098`. O espelho apresenta HH:MM (`pdf_espelho.py:589`). A exigência literal da Portaria 671 sobre truncamento é [nao verificado].

### Testes faltantes [nao verificado]

Proposta de **35 linhas**, incluindo o carimbo, distribuídas nas rotinas existentes.

| Caso | Resposta esperada | Linhas |
|---|---|---:|
| Achado 1, sexta deslocada em 6,999999 e 7 s | Excedente 0 e 1 s | 4 |
| Achado 2, duas pontas de 0,6 s | Ambas preservadas, descoberto 0, sem furo | 4 |
| Achado 3, duas noites de 0,6 s | Causa PR000573 integral | 4 |
| Achado 4, S6 com declaração 08–08:01 | Trabalho `None`, abono 0 | 3 |
| Achado 5, quinta e sexta acima | Dois trechos, autorizada 9/7 s | 6 |
| Achado 6, grade fracionária e variante com entrada atrasada 0,6 s, pausa `12:06 13:06:00.600000` | Preservar as duas parcelas de 0,6 s em cada composição | 6 |
| Achados 7 e 8, janela de entrada | Falta 60 sem conflito; extra 0 | 6 |
| Fronteira em 12.480 min, ±0,999999 s e ±1 s | 0, 0, +1, −1 | 1 |
| Carimbo | Causa completa | 1 |

Encaixes em `test_v3_ajustes_semanais.py:39–62` e `test_v3_lavratura_dia.py:129–139`. Devem derrubar os oito defeitos descritos. Execução, RED, mutantes e numstat efetivo [nao verificado].

**Carimbo exato**, `test_v3_ajustes_semanais.py:156`:

```python
                self.assertEqual(sem.causa, None if fechado else f'{dom}: dia não encerrado, {dom}: {conta(r,c[dom],dom)[dom].nao_decide}')
```

O número para o AVISO é 15/35 adicionais propostos. Contagem acumulada contra as refs guardadas e confirmação do hash [nao verificado]. Os anexos foram lidos do texto fornecido. As leituras auxiliares de `he_diaria.py` e `pausa_janela.py` ultrapassaram a janela de 120 linhas. Nenhum arquivo alterado.

## 01/01 16:31 · sessao e3ae187b89d9 · - · - · origem=Ronald (tmux)

- **1980 — JA FAZ, com saldo da lei nova.** Pousado em 26/10. Caso col879, 17/10 08:00–18/10 05:27, 1.287 min brutos, 1.227 pagos antes. Legado hoje separa pelo teto de 780 min. O selo confirma zero pares fechados. `app/ponto/tests/test_h_portao_teto_do_dia.py:6-10,30-35`. Lei posterior deixa previsto+4h como aviso, implementado no v3, mas ainda corta no legado. `app/docs/CORTES.md:1042,3178,3194`; `app/ponto/turnos.py:1492-1517`; `app/ponto/calculador/dia_e_pares.py:38-54`. Tipo errado exclui o caso de julgamento de código. `app/docs/CORTES.md:3700`. Saldo fica na O280/DIA congelada até palavra própria, teto zero. `app/docs/CORTES.md:3701,3750`. Sonda v3: contar `(cid,dia)` únicos retornados por `carga_dia_e_pares` com pendência `previsto mais 4h excedido`, comparar pares com `turnos_do_colab`. `app/ponto/calculador/dia_e_pares.py:73-100`. Produção atual [nao verificado].
- **1981 — JA FAZ.** Pousado, cron lavra atual e anterior não entregue. 26/10 12:55–13:03, +229 dias/+54 pendências. `app/docs/BACKLOG.md:1981`; `app/ponto/management/commands/lavrar_he_pendente.py:32-42`; `app/ponto/services/he_pendente_lavrado.py:330-346`.
- **1982 — FECHAR.** Vigia compara carimbo das fotos, 20/10 06:39 contra 26/10 07:00 dá 1, duas no mesmo ato dão 0. Medido 0/4 às 21:5x de 26/10. `app/ponto/tests/test_foto_x_vivo.py:40-55`; `app/docs/BACKLOG.md:1982`; `app/ponto/services/he_pendente_lavrado.py:349-372`. Sonda de ambos, por empresa/competência não entregue: `L.ler(e,m,a)` contra `L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,*janela_fechamento(m,a,e)))`; agrupar diferenças de estado/minutos por `(colab,data)` nos respectivos `colabs[].dias[]`. Modelos `app/inteligencia/models.py:81-96`, `app/colaboradores/models.py:44,323`. Sem obra, teto zero.
- **1983 — FECHAR.** Absorvida 18/12. Duas ocorrências em 26/10, 10:1x e 13:5x. Selo ainda lê ambiente e força commit anterior para testar que acusa. `app/docs/BACKLOG.md:1983,1209`; `bin/tests/test_import_tardio_contra_o_ar.sh:23-41`; `bin/import_tardio_contra_o_ar.py:46-50`. L-107 `app/docs/LEIS.md:135`. Instrumento, sem pessoas/dias mensuráveis diretamente. Frequência atual [nao verificado].
- **1985 — JA FAZ.** Caso col980, 08/10 17:44 E e 09/10 06:00 E/18:00 S: dia 8 BATIDA com órfã real, dia 9 sem órfã. Retratada não prova BATIDA. ESTRUTURA 88→39, 49 para BATIDA em 26/10. `app/ponto/tests/test_dono_le_a_tela.py:7-11,53-63`; `app/ponto/management/commands/e6_oraculo.py:100-115,216-231`; `app/docs/BACKLOG.md:1985`. Consulta `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027` sem CSV, estratificar divergências pares com `_ins.dono(d)=='BATIDA'` e `batida_fora_de_turno(c,d,_ins.turnos())`. `app/ponto/management/commands/e6_oraculo.py:323-346,443-458`; `app/ponto/models.py:410-415`. Oráculo guardado para retirada. `app/docs/BACKLOG.md:2981`.
- **1986 — JA FAZ.** 07/10 22:00–08/10 06:00, previsto 07:00–19:00, pontualidade (0,0), acusação antes sem dia e agora 07/10. CxR com dia 631→770, tela e fechamento zero. `app/ponto/tests/test_l084_acusa_com_dia.py:7-9,25-34`; `app/ponto/motor_calculo_v2.py:2414-2430`; `app/docs/BACKLOG.md:1986`; lei `app/docs/LEIS.md:118`. Sonda por `FechamentoMensal(mes,ano,colaborador__empresa)` lê `espelho_do_colab(c,hoje,ini,fim,agora=agora)['resultado'].dias_cadastro_x_realidade`; contar pares únicos colaborador/dia na janela e acusações sem dia à parte. `app/ponto/models.py:410-415`; `app/ponto/services/espelho.py:1293-1306`; `app/ponto/management/commands/e6_oraculo.py:176-185`. Teto zero, alteração de motor exigiria !; saldo motor abrangido pela O280. `app/docs/CORTES.md:3750`.

Não houve execução de suíte, consulta de produção ou gravação. Impacto em dezembro/janeiro permanece [nao medido]. [nao verificado]

## 01/01 16:31 · sessao d6b3d3fe2854 · - · - · origem=Ronald (tmux)

- **1968 — JA FAZ / LISTA AO DP.** Intermitente segue período normal e folga sem escala certa entra nas trabalhadas. Medidos 47 dias/494,3 h e 124 dias/1.181,6 h em 26/10. `motor_calculo_v2.py:2903–2949`, `calcular/regras.py:491–525`, `BACKLOG.md:1968`.
- **1969 — LISTA AO DP.** O juiz da célula concorda com o motor. Adicional depende da escala certa, com exceção do feriado. `escala/models.py:1339–1368`, `escala/services/escala_certa.py:19–51`, `ponto/calculador/regras.py:390–397`, `escala/urls.py:14`.
- **1972 — FECHAR.** Outubro teve 16/16 vínculos fechados em D e nenhum dia de trabalho sem DiaPago. A lavra garante linha aos furos afirmáveis. `BACKLOG.md:1972`, `ponto/services/dia_pago.py:299–302`, `escala/services/leitor_celula.py:39–75`.
- **1973 — JA FAZ.** Censo de literais, família batida e contador por família pousados. `bin/esmeril_turno_censo.py:228–262`, `bin/esmeril_batida_censo.py:49`, `bin/esmeril_familias.py:35–58`.
- **1977 — JA FAZ.** Trailer validado, contador lido do Git e selo no pre-push. `bin/achado_por.py:59–85`, `bin/pre-push.sh:17–19`, `bin/placar_code.sh:280–284`.
- **1978 — JA FAZ.** PISTA-PESO absorveu a colisão. O pedido avança o segundo sob trava enquanto o ID existir, inclusive no arquivo histórico. Instalada nas duas pistas em 24/12 e fechada em 26/12. `bin/pista.sh:149–175`, `bin/tests/test_pista_admissao.sh:807–832`, `CORTES.md:1767`, `BACKLOG.md:2966`.

Consultas propostas, campos conferidos e detalhes dos casos foram enviados ao agente principal. Dados atuais de produção [nao verificado]. Nenhuma obra independente abre entre os seis itens.

## 01/01 16:24 · sessao 75d4b5e7189b · ENTRADA-LOTE45-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/CORTES.md:3750

O anexo foi lido pelo texto fornecido. Não existe `x_1_linhas.md` na cópia, nem metadata Git para conferir o HASH [nao verificado].
**Régua:** menos de 10 pessoas e nenhum dinheiro exportado errado → lista ou aviso. Motor v2, apply financeiro, escala, vínculo e migration exigem aval próprio. CLAUDE.md:123,164,255-283; app/docs/LEIS.md:67,124.

**Sondas propostas, somente leitura.** Executar separadamente para `(m,a)=(12,2026),(1,2027)`. Para cada colaborador `c`, `(i,f)=janela_fechamento(m,a,c.empresa)`. `N(S)=(len({cid for cid,d in S}),len(set(S)))`, pessoas e dias-pessoa distintos. Considerar fatos existentes até 01/01. app/ponto/janelas.py:22-70.
Convenções ORM: `P=DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor')`; `K=CelulaDia.objects.filter(colaborador=c,data__range=(i,f))`; `T=TurnoMaterializado.objects.filter(colaborador=c,data_turno__range=(i,f))`. Modelos conferidos em app/ponto/models.py:320-354,1254-1262; app/escala/models.py:1978-1983. Resultados dessas consultas [nao medido].

### Conferência das 17 linhas

- **1930 — Abono.** Pousado 27/10. Col841, 10/10, desconto indevido de 7,32 h → zero; horário [nao verificado]. 11 dias, oito pessoas, 45,37 h; prova posterior sem diferenças. Motor zera pontualidade no abono integral. Sonda `N({(p.colaborador_id,p.data) for p in P.filter(horas_saida_antecipada__gt=0) if p.data in dias_com_ausencia_inteira_do_periodo(p.colaborador,p.data,p.data)})`, somar minutos descontados. O280 compartilha a regra; fatia 8 ainda guarda caso equivalente. Teto novo zero. app/docs/BACKLOG.md:1930,1785; app/ponto/motor_calculo_v2.py:1259-1279; app/ponto/turnos.py:2946-2963.
- **1932 — Oráculo (i)/(ii).** Corrigidos: teste da folga única passa de recusa a 5,5 h; dia bloqueado passa de recusa a zero declarado. Horário real [nao verificado]. Os 79 restantes de 27/10 são universo. Sonda `N(P.filter(~Exists(DiaPago.objects.filter(ano=a,mes=m,colaborador_id=OuterRef('colaborador_id'),versao='oraculo'))).values_list('colaborador_id','data'))`; também contar mensais sem linha oráculo pelo mesmo antijoin em `FechamentoMensal`. Causa da ausência [nao verificado]. O280 compartilha `calculador/alimentacao.py` e `services/fechamento.py`. app/ponto/tests/test_he100_dia_sem_previsto.py:270-285; app/ponto/services/dia_pago.py:331-340; app/docs/BACKLOG.md:1932.
- **1932 — Saldo.** APOSENTA-ORACULO congelada em 29/12, até nova palavra. Teto zero. **Ronald, autoriza retomar a liquidação da recusa restante do oráculo?** app/docs/BACKLOG.md:2981; app/docs/CORTES.md:3750.
- **1935 — Relâmpago.** Arquivado SEM PROVA em 18/12. Declaração 20 s, teto efetivo 30 s no arquivo gerado em 12/12. Duração bruta atual [nao medido]. Sonda por vínculo ativo, `pares_relampago(c,f,(f-i).days)` e `varrer_pares_embutidos(c,f,(f-i).days,agora=agora)`, medir tempo e contar somente pares aceitos por `par_completo` e `classificar_par_novo(...,aplicar=False,agora=agora)`. Teto zero. app/docs/BACKLOG.md:1935; app/config/crons.py:142,155-169; app/config/crons_duracao.json:21,127; app/ponto/management/commands/detectar_par_relampago.py:221-275.
- **1937 — Memos.** O defeito de tratamento permanece: exceção → `r=None`, desaparecem A1/A6. Ocorrências reais de memo ausente em 17/12: 0/555. Dia/hora de falha [nao verificado]. Sonda, para cada `c` com `K` existente, `ec=vinculo_do_dia_carregado(c.pk,f)` e `memos_ausentes(get_motor_cct(c,i,tipo_escala=ec.tipo_escala))`; contar pessoas e dias de `K` expostos. Fecha entrada. Cruza O280 em `calculador/nucleo.py`. app/docs/BACKLOG.md:1937; app/ponto/services/esmeril_espelho.py:185-225; app/ponto/calculador/nucleo.py:414-466.
- **1938 — E1/E2.** Batida aciona reconciliador; regeneração aciona reavaliação e rejunção no `on_commit`. E2 pousou 28/10, ambos viraram VIGIA em novembro. Medida 24 h dos cinco fechadores [nao verificado]. Sondas `N({(ch.colaborador_id,d) for ch,d in feriado_reavaliar.espurios(feriado_reavaliar.universo()) if i<=d<=f})` e `N({(ch.colaborador_id,cel.data) for c in Colaborador.objects.all() for ch,cel in _candidatos(c) if i<=cel.data<=f})` da rejunção; recortar chamados sem evento pendente para o vigia. Teto zero. app/docs/BACKLOG.md:1938; app/ponto/signals.py:245-255; app/ponto/portas/celula.py:616-659; app/chamados/services/feriado_reavaliar.py:15-40; app/chamados/rejuncao.py:50-95; app/config/crons.py:2229-2249.
- **1939 — Revisão por posto.** Ainda conserva acusação após correção de coordenada: só compara posto. Em 17/12 às 05:02, 2/80 já estavam na régua. Horários individuais [nao verificado]. Sonda atual `{cid for cid in colabs_em_revisao() if not vinculo_diverge(Colaborador.objects.get(pk=cid))}`; dias de fotografia `N({(int(cid),s.data_ref) for s in MetricaSnapshot.objects.filter(chave='vinculo_divergente',escopo='frota',data_ref__range=(i,f)) for cid in s.detalhe.get('por_colab',{})})`. A régua histórica exata não é recuperável pela fotografia atual. Fecha pela lavra semanal, teto zero. app/docs/BACKLOG.md:1939; app/ponto/services/vinculo_na_lista.py:140-155; app/ponto/services/geofence.py:36-67; app/inteligencia/models.py:81-96; app/config/crons.py:672.
- **1940 — Turno vizinho.** MORTA, 18/12. Col868, escala 19–07, chamado #29292 de 06/10, 173 trocas em sete dias. Hoje o marco S07 é ancorado no dia seguinte pela cadeia do turno. Sonda `ChamadoColaborador.objects.filter(modulo_origem='batida_ausente',status_local__in=VIVOS)`; confrontar `contexto_json['marcos_faltantes']` com `_marcos_do_furo_parcial(c,ch.celula,d,EscalaColaborador)['marcos']`, `d=dia_do_fato(ch,estruturado=True)`. Contar divergências por dia, confirmar turno vizinho pelo juiz. Teto zero. app/docs/BACKLOG.md:1940; app/ponto/services/cartorio.py:2287-2351; app/chamados/models.py:50-85; app/chamados/juizes.py:92-143.
- **1941 — Par completo.** FEITA, 18/12. Teste 20/07: E08:00 e S17:00 pertencem a dois turnos distintos (08:00–08:01 e 16:59–17:00); antigo verdadeiro, correto falso. Sonda, para `ts=turnos_do_colab(c,i,f)`, `enc=dias_encerrados(c,i,f,agora,turnos=ts)`: contar pares de `pares_relampago` antes aceitos por pertinência ao mesmo dia e hoje recusados por `preparar_par_completo_da_janela(ts,enc)(e,s)`. Teto zero. app/ponto/turnos.py:2297-2327; app/ponto/tests/test_revisar_par_relampago.py:850-862; app/docs/BACKLOG.md:1941.
- **1942 — O122.** Etapa 2 pousada 18/12, cinco pessoas e cinco tipos mudaram em 17/12. Etapas 3/4 autorizadas às 15:12 de 30/12, ambas no ar em 31/12 às 10:15/10:18: 426 escalas, 204 em uso, 577 pessoas. Falta clique final. Sonda por dia `N({(p['colab'].pk,d) for ps in _pessoas_por_tipo(admin,_filtro_tipos({}),d)[0].values() for p in ps})`, acumulando os dias da competência. Cruza aparência em `app/templates/escala/tipos_lista.html` e `app/escala/views.py`. Uma volta por etapa já autorizada, sem migration. app/docs/BACKLOG.md:1942,3040; app/docs/CORTES.md:4181-4208; app/escala/views.py:243-284,441-548.
- **1943 — Sete achados.** Continuam definidos, busca estática não encontrou chamador produtivo: `vigia_ausencia._empresa_do_dp`, `ausencia.contadores_do_dp`, `exige_data_final`; `datas_abonadas`, `lavrar_verde_para_teste`, `marco_da_competencia`, `retratos_desatualizados`. Dívida L-111 no marco de cada família. Dano/pessoas/dias [nao verificado], nenhuma consulta de negócio aplicável a função sem uso. Teto novo zero; O280 cruza `fechamento.py`. app/ponto/services/vigia_ausencia.py:284; app/ponto/services/ausencia.py:1379; app/ponto/catalogo/ausencias.py:208; app/folha/export.py:262; app/folha/porta_export.py:883; app/ponto/services/fechamento.py:1951; app/folha/retrato_folha.py:1747; app/docs/LEIS.md:139; app/docs/CORTES.md:748,3750.
- **1943 — HAIKU/base.** Três ferramentas de uso humano ficam. Base do censo ainda declara 6, pedido era 5; impacto em pessoa/dia [nao medido]. Nenhuma obra independente. app/folha/haiku_export.py:88,144; app/folha/fora_da_folha.py:327; bin/esmeril_celula_censo_de_hoje.txt:5; app/docs/BACKLOG.md:1943.
- **1944 — C2 sem prazo.** União com chamados vivos continua; fechamento por evento GPS válido. Em 17/12, seis chamados/seis pessoas; horário/dia individual [nao verificado]. Sonda `ChamadoColaborador.objects.filter(subcategoria='vinculo_divergente',status_local__in=VIVOS).exclude(colaborador_id__in=colabs_em_revisao())`; contar pessoas distintas e `N` com `dia_do_fato(ch,estruturado=True)`, separar dias nulos. DP confere itinerância/posto pela porta existente. Teto zero. app/docs/BACKLOG.md:1944; app/ponto/services/geofence.py:70-83; app/chamados/reconciliador.py:296-300; app/ponto/management/commands/reconciliar_vinculo.py:31-58.
- **1946 — Col33.** 03/10, célula 120035, FURO_PARCIAL → CONCORDE; #28365 resolvido. Pouso 27/10, 13 pessoas, 18 células, zero dinheiro. Horário e restante da frota [nao verificado]. Sonda exata existente `z=censo(m,a)` de `vigia_pareador_celula`; `N({(cid,d) for cid,d,borda,hh in z['casos']})`, publicar também `cego`. Porta do cartório já existe. Teto zero. app/docs/BACKLOG.md:1946; app/ponto/services/cartorio.py:2423; app/ponto/services/vigia_pareador_celula.py:42-119.
- **1947 — Selfie.** FEITA, 18/12. Teste 14/11, 08:00 e 18:00: retro abre duas perguntas, upload responde apenas o episódio correto. Antes não casava o retro. Sonda `PerguntaDisputa.objects.filter(motivo='foto_ausente',disputa__fechada_em__isnull=True,batida_origem__isnull=False).filter(Q(batida_origem__foto_batida__isnull=False)|(~Q(batida_origem__foto='')&Q(batida_origem__foto__isnull=False)))`; contar perguntas vivas por `(colaborador_id,data_evento)`, legado sem episódio ao admin. Cruza livro/ESMERIL-V2 em `app/api/views.py` e `views_core.py`. Teto zero. app/ponto/management/commands/marcar_foto_ausente_retro.py:91-100; app/api/foto_recebida.py:38-50,102-114; app/ponto/models.py:83,1077-1083; app/chamados/models.py:3037-3077; app/docs/BACKLOG.md:1947.
- **1949 — Falta maior que previsto.** 24/10: 27 dias/18 pessoas. Arquivada SEM PROVA, 18/12; falta declarada e falta apurada têm fontes diferentes. Novo caso estrutural [nao verificado]. Sonda `N({(p.colaborador_id,p.data) for p in P if (k:=CelulaDia.objects.filter(colaborador_id=p.colaborador_id,data=p.data).first()) and 'minutos_previstos' in (k.ata or {}) and 60*p.horas_falta>k.ata['minutos_previstos']})`, somar excedente e conferir `minutos_de_falta_por_dia`. L-099 decide dono; O280 cruza motor/fechamento. Teto zero. app/docs/BACKLOG.md:1949; app/folha/export.py:196-213; app/ponto/services/fechamento.py:1183-1187; app/escala/models.py:2074-2077; app/docs/CORTES.md:1094.

### Autoridade do dia e seus saldos

- **1951 — Parte 1 já pousada.** Entrada anterior ao marco no turno que cruza conta trabalhado, HE continua classificada. Parte 2 guardada: 573 dias, 78 só pausa. Caso col1102, 20/12, 18:57–01:01 e 02:01–06:51, paga 60 min de pausa, certo zero de pausa paga e 655 trabalhados. Sombra de 29/12 às 02:50: 40/46 fecham com cadastro/tipo; quatro pessoas/240 min restantes, duas/120 min na 12. Atribuição individual aos lugares J [nao verificado]. app/docs/BACKLOG.md:1951; app/docs/LEIS.md:117; app/docs/CORTES.md:3691-3707,3746-3756.
- **1951 (a)/(b).** Os 14 lugares do motor e três do fechamento permanecem no teste. Destino O280 na troca, com v2 intocado até ela. Sonda comum: `A=autoridade_do_periodo(c,i,f)`; `M=dia_das_batidas(c,i,f)`; comparar `A.resultado.dia_da_jornada[id(p)]` de cada período normal/FT com `M[b.pk]` da entrada de timestamp único em `A.batidas`; contar dias/pessoas divergentes e minutos por classe. Ambiguidades separadas. app/ponto/tests/test_contract_no_batida_date.py:298-309,334-339; app/ponto/services/espelho.py:997-1018,1251-1288; app/docs/CORTES.md:3750,3926-3939.
- **1951 (c).** Seis lugares, cinco funções: propositor ainda escolhe civil (`app/ponto/propositor.py:341-369`); oráculo tem ramo civil (`app/ponto/calculador/nucleo.py:220`); sobra da grade civil (`app/escala/utils.py:1995-2012`); primeira entrada e duas ocorrências da cobrança na virada tratadas abaixo. Sonda universo `N({(c.pk,M[b.pk]) for b in Batida.objects.filter(colaborador=c,pk__in=M,retratada_em__isnull=True) if timezone.localdate(b.timestamp)!=M[b.pk] and i<=M[b.pk]<=f})`. Cruzamento O280/Pirâmide/AEJ pelo juiz do dia; app/core/juizes.py:2771-2800; app/docs/CORTES.md:4965.
- **1951 (c), sondas específicas.** Propositor: comparar `dia_posicional_completo(c,d)` com existência de turno fechado em `T` para cada `d` de `K`. Oráculo: comparar `minutos_do_oraculo(ts)` e `minutos_do_oraculo(ts,pares=insumos_do_calculador(c,A.resultado,i,f,celulas=A.celulas)['pares'])`, contar datas de minutos diferentes. Grade: em `montar_grade_prevista_periodo_por_turno`, confrontar órfãs com `M` por instante único. São divergências candidatas, sem prova individual de dano. app/ponto/propositor.py:341-369; app/ponto/calculador/nucleo.py:42-140,220; app/ponto/calculador/alimentacao.py:350-365; app/escala/utils.py:1995-2012.
- **1952 (1)/(6).** Falha de vínculo ainda codificada: teste 20/11, 22–02 e 21/11, 06–11, espera 540 min no dia 20; L-132 manda 240 e 300 em dias diferentes. Sonda `A.resultado.periodos+periodos_ft`: selecionar pares posteriores à troca cujo `vinculo_do_dia_carregado(c.pk,localdate(p.entrada))` difere do vínculo do dia publicado; contar dias/pessoas, minutos desses períodos. Universo a classificar, impacto real [nao medido]. Cruza O280, `motor_calculo_v2.py:981-997`; ! próprio. app/ponto/tests/test_ramo2_heranca_vao.py:438-466; app/docs/LEIS.md:155; app/docs/CORTES.md:1368-1374.
- **1952 (2).** Espelho do esmeril ainda monta motor sem última batida; folha fornece `_ultima_batida`. Sonda comparar A1/A6 de `assinaturas_do_colab(c,i,f)` com os mesmos limiares sobre `A.resultado.periodos`, dia por `M`; contar diferença simétrica de dias. Divergência monetária [nao verificado]. Cruza O280 por motor/fechamento. app/ponto/services/esmeril_espelho.py:191-225; app/ponto/services/fechamento.py:345-348,870-872.
- **1952 (3).** Saída dupla inferior a três minutos pode servir de fato posterior. 22/12: zero em 654 pessoas. Sonda `batidas_apuraveis(c,...)` ordenadas por timestamp, pares consecutivos S/S com `0<(s2.timestamp-s1.timestamp).total_seconds()<180`, contar pelo dia de `M[s1.pk]` os candidatos. O fechamento pela última marca permanece em app/ponto/turnos.py:1155-1175; app/docs/BACKLOG.md:1952.
- **1952 (4).** Intra indenizada na transição aberto→fechado, sem caso no DIFF. Sonda `N(P.filter(horas_intra_indenizada__gt=0).values_list('colaborador_id','data'))` intersectada aos turnos fechados de `T`; transição histórica não é distinguível no `EventoCelula`, que recebe vários fatos. Defeito [nao verificado]. app/ponto/models.py:342,1254-1262; app/escala/models.py:2145-2167; app/ponto/nucleo.py:90-99.
- **1952 (5).** `compara.py` ausente na cópia [nao verificado]. DIFF atual compara rubricas e limiar 0,02 h; inconsistência mensal existe. Sonda `FechamentoMensal.objects.filter(ano=a,mes=m,inconsistencias__gt=0)`; contar pessoas, dias de cada inconsistência [nao verificado], pois o campo é mensal. app/ponto/management/commands/diff_calculador.py:604-618; app/ponto/models.py:474.
- **1953 (1).** Primeira entrada confirmada ainda pode levar dia civil à guarda. Sonda `PerguntaDisputa.objects.filter(tipo_resposta='data_hora',validada_em__isnull=False)`: `ts=instante_da_resposta_data_hora(p,[])`, comparar `_dia_do_plantio(p,ts)` e `dia_do_turno_da_batida(p.colaborador,tentativa=(ts,'E'))`; medir diferença das respostas de `competencia_fechada` com ambos. Número/dia real [nao medido]. app/chamados/services/materializacao.py:636-655,1864-1884; app/ponto/janelas.py:87-112; app/chamados/models.py:3037-3077.
- **1953 (2).** Docstring de adesão vencida; cartório já lê o juiz e publica o piso pela primeira PK apurável. Sonda comparar `ids_com_adesao()` com pessoas cujo `dia_das_batidas(c,None,None)` é não vazio; contar divergências e primeiro dia conhecido na competência. Dano atual [nao verificado]. app/ponto/services/adesao.py:1-49; app/ponto/services/cartorio.py:1436-1440.
- **1953 (3).** Regularização externa ainda chama sem `fato_de_chao=False`; o padrão pode dispensar F6. `acoes_chamado` e lote de justificativa já passam pela guarda. Sonda `Batida.objects.filter(origem__in=('reg_externa','excecao_autorizada','manual'),retratada_em__isnull=True)`; comparar resposta atual de `competencia_fechada` pelo juiz de cada PK. Guarda vigente no ato original [nao verificado]. Cruza livro em `ponto/views.py`. app/chamados/services/regularizacao_ext.py:61-83; app/chamados/services/acoes_chamado.py:98; app/ponto/views.py:1835; app/ponto/registro_batida.py:207-215.
- **1953 (4).** Cartório ainda carrega histórico inteiro. Sonda só leitura: cronometrar `dia_das_batidas(c,None,None)`, contar PKs e dias distintos na competência, registrar duração por pessoa. Custo atual e ganho do reaproveitamento [nao medido]. app/ponto/services/cartorio.py:1436-1440; app/ponto/turnos.py:3170-3200; app/docs/CORTES.md:1712.
- **1953 (5), 1951(c) cobrança.** A função de órfão ainda usa dias civis das duas bordas; serviço de jornada usa `t.data_turno` e `+1`. Sonda comparar, em turnos fechados que cruzam com duração ≤26 h, pertinência civil e pertinência pelo dia do juiz. Contar divergências por pessoa/dia e conferir chamados vivos. Dano específico [nao medido]. app/chamados/services/disputa_emissao.py:787-821; app/escala/servico_jornada.py:220-261.
- **1953 C/piso.** `recompute_turnos` reaproveita turnos recebidos, caso contrário consulta juiz; a porta de lavra recusa período sem dia. Sonda comparar `T` e `turnos_do_colab(c,i,f)` pelas chaves `(data_turno,entrada_id,saida_id)` e contar períodos de `A.resultado` sem `dia_da_jornada`. Os cinco itens do laudo C [nao verificado]. app/ponto/nucleo.py:40-86; app/ponto/services/dia_pago.py:108-118; app/docs/BACKLOG.md:1953.
- **Corte dos saldos 1951–1953.** DIA-FECHA-PELO-CADASTRO de 29/12 congela sem prazo, até nova palavra; soltou parte 1, conta única, lista DP e AVISO. ESMERIL-V2-DISPARO mantém 19/20, desloca 17 J para O280 e conserva seis esperando. Teto atual dos saldos zero, sem migration. **Ronald, autoriza reabrir os seis J e os saldos do último dia, da guarda e do piso, com medidas próprias antes de construir?** app/docs/CORTES.md:3691-3707,3746-3756.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1930 | P7.1 | JA FAZ | Abono integral zera desconto. | app/ponto/motor_calculo_v2.py:1259 |
| 1932 | i | JA FAZ | Folga única lavrada. | app/ponto/tests/test_he100_dia_sem_previsto.py:270 |
| 1932 | ii | JA FAZ | Dia bloqueado lavrado com zero. | app/ponto/tests/test_he100_dia_sem_previsto.py:279 |
| 1932 | restante | ESPERA PALAVRA | Oráculo congelado, recusa restante sem medida. | app/docs/CORTES.md:3750 |
| 1935 | duração | FECHAR | Teto atualizado, sem caso real novo. | app/config/crons.py:169 |
| 1937 | memos | FECHAR | Zero falta de memo em 555 pessoas. | app/docs/BACKLOG.md:1937 |
| 1938 | E1 | JA FAZ | Batida aciona reconciliador. | app/ponto/signals.py:253 |
| 1938 | E2 | JA FAZ | Regeneração aciona reavaliação e rejunção. | app/ponto/portas/celula.py:653 |
| 1939 | C2 | FECHAR | Duas pessoas, lavra semanal resolve. | app/docs/BACKLOG.md:1939 |
| 1940 | emissor | FECHAR | Arquivada MORTA. | app/docs/BACKLOG.md:1940 |
| 1941 | rota A | JA FAZ | Exige mesmo turno encerrado. | app/ponto/turnos.py:2298 |
| 1942 | etapa 2 | JA FAZ | Filtro pela autoridade do vínculo. | app/escala/views.py:243 |
| 1942 | etapas 3/4 | JA FAZ | Dois passos pousados, clique final pendente. | app/docs/BACKLOG.md:3040 |
| 1943 | ausência, três sítios | FECHAR | Baixa L-111 no marco da família. | app/docs/LEIS.md:139 |
| 1943 | folha, quatro sítios | FECHAR | Dívida L-111, sem dano demonstrado. | app/docs/BACKLOG.md:1943 |
| 1943 | HAIKU/base | FECHAR | Uso humano declarado, base sem impacto provado. | app/docs/BACKLOG.md:1943 |
| 1944 | C2 | LISTA AO DP | Seis pessoas, conferir itinerância e posto. | app/docs/BACKLOG.md:1944

[truncado em 20000 de 22027 caracteres]

## 01/01 16:23 · sessao 97aa70e446a0 · AEJ-GERADOR · leitura · origem=Code

RESUMO: mesma classe sim | B1 fecha nao | B2 bloqueio | recomenda opção 1 | proximo: guardar com AVISO | onde: CLAUDE.md:169-171

### 1. Mesma classe

- **B1 — Sim.** Antes, “a confirmação ainda pode virar duas linhas”. Agora, “a confirmação ainda pode fazer um toque sumir”. Ambos erram a identificação do mesmo toque. `x_2_leitura_anterior.md:5`, `x_1_leitura_agora.md:5`.
- **B2 — Sim.** Antes, “a hora da batida mudou”. Agora, “a resposta e a batida ainda podem mudar”. Permanece a interferência do livro nas decisões temporais. `x_2_leitura_anterior.md:9`, `x_1_leitura_agora.md:10`.

### 2. Conserto ensaiado

- **10:00, 10:04, 10:06 — fecha.** Reutiliza a batida às 10:04 e abre outra linha às 10:06. O teste acrescentado cobre também 10:05 e 10:08. Execução [nao verificado]. `x_4_conserto_ensaiado.patch:63-75`. [nao verificado]
- **As duas frestas de milésimos — fecham.** A decisão de escrever passa a usar a própria consulta da repetida, inclusive no limite dos cinco minutos. `x_4_conserto_ensaiado.patch:24-34`, `app/ponto/turnos.py:3150-3156`.
- **Duas abas.** Compartilham uma única pendência e nenhum identificador de confirmação. Podem consumir a pendência uma da outra. Reprodução concorrente [nao verificado]. `app/ponto/views.py:345-348`, `app/templates/ponto/triagem/turno_confirmar.html:8-17`.
- **Oposto colado.** A pendência é consumida, a função devolve `ignorada_intervalo` e escapa antes de guardar o identificador. O próximo reenvio pode ganhar segunda linha. `app/ponto/services/triagem_batida.py:515-516,736-743`, `x_4_conserto_ensaiado.patch:41-42`.
- **Retratação pelo admin.** A batida confirmada desaparece da consulta apurável e o reenvio ganha linha. Existe porta de retratação. Ocorrência real [nao verificado]. `app/ponto/views.py:3550-3559`, `app/ponto/turnos.py:3150-3156`.
- **Reaproveitamento.** `registrar_batida` pode devolver batida futura próxima, retratada ou de outro tipo que a primeira consulta não encontrou. O identificador salvo pode nunca coincidir com a repetida. `app/ponto/registro_batida.py:187-202`.
- **Saída.** Continua ganhando linha própria. Se vier com `confirmar`, consome a pendência da entrada. O teste cobre esse caso, mas seu produtor real [nao verificado]. `app/ponto/views.py:274-276`, `app/ponto/services/triagem_batida.py:515-516`, `app/ponto/tests/test_livro_da_marcacao.py:181-194`.
- **Hora.** O INSERT tardio preserva o `agora` já colhido, mas registra uma chegada posterior à verdadeira e acrescenta demora ao `criado_em`. `app/ponto/services/triagem_batida.py:645,723-724`, `app/ponto/livro_marcacao.py:27-36`, `app/ponto/models.py:84`.
- **Vigia.** Para batida nova, o INSERT ainda precede sua criação. Para batida reaproveitada, a chegada tardia pode ficar depois da criação e impedir o casamento por chegada. `app/ponto/livro_marcacao.py:69-81`.
- **Virada do dia.** A janela de cinco minutos atravessa corretamente a meia-noite. A sessão dura 18 horas, o identificador ensaiado não vence e uma confirmação tardia pode ultrapassar as 14 horas do vigia. `app/config/settings/prod.py:49`, `x_4_conserto_ensaiado.patch:20,32-33`, `app/ponto/livro_marcacao.py:64-75`.

### 3. B2 — prova e consultas

A sonda mediu **mediana de 1,44 ms**, pior caso de 8,76 ms e zero acima de 20 ms em 915 toques. `x_5_tempo.txt:1-3`.

Contagem estática mínima de consultas anteriores aos relógios, excluindo o livro:

| Leitura | API core | API views | Navegador |
|---|---:|---:|---:|
| Dia do afastamento | 0 | 0 | 0 |
| Relógio do turno órfão | 1 | 1 | — |
| Relógio da substituição expirada | 3 | 3 | — |
| Dia das férias | 4–5 | 4–5 | — |
| Primeiro `agora` compensado | ≥5 | ≥5 | 2–3 |
| `agora` do ramo quente | — | — | ≥9 |
| Dia do aviso, após nova batida ao vivo | ≥17 + INSERT da batida | ≥17 + INSERT da batida | Dia já fornecido |

- Nas APIs, contam afastamento, batidas do órfão, escalas, ordens, posto e férias. Pendente, colisão de escalas e assinatura acrescentam consultas. `app/ponto/turnos.py:2991-2998`, `app/ponto/utils_turno_orfao.py:22-58`, `app/chamados/detector_anomalias.py:29-118`, `app/api/views_core.py:83,445,508`, `app/api/views.py:173,467,530`.
- No navegador, somam-se vínculo do dia, batidas, turno aberto e tipo sugerido. `app/ponto/services/triagem_batida.py:56-128,148-210,645`, `app/escala/alimentacao.py:309-315`, `app/ponto/turnos.py:2387-2389,2685-2698`.
- Antes do aviso, as APIs ainda consultam repetida, sequência, substituição, autoridade de tipo e registro. `app/api/views_core.py:542-709,811`, `app/api/views.py:564-727,828`, `app/ponto/registro_batida.py:187-227`.
- A contagem parte da pessoa identificada. Carregamento da pessoa, autenticação, consultas condicionais e total efetivo em produção [nao verificado]. `app/api/views_core.py:395-401`, `app/api/views.py:417-423`, `app/ponto/views.py:265-272`.

**A resposta na borda já dependia da demora anterior ao livro.** Entretanto, produtores reais alcançam esses relógios e o livro acrescenta demora antes deles. A reprodução real da divergência [nao verificado]. Também não foi demonstrada a ausência de produtor. Pela letra do PRINCÍPIO, a dúvida ainda bloqueia. `app/templates/ponto/bater_ponto_v2.html:386-399`, `app/static/pwa.js:153-175`, `CLAUDE.md:169-171`.

### 4. Gravar depois da resposta

Colher a chegada na entrada e escrever em `finally` retiraria o INSERT do caminho das decisões temporais, desde que a leitura do corpo conservasse sua ordem original. Porém, viola o nascimento anterior à recusa. Se o processo morrer, perde-se o toque, inclusive aqueles que jamais produziriam batida. O vigia pode acusar a falta quando houver batida correspondente. Considerando as demais correções de B1, estimo **245 linhas de produto e 385 de teste** [nao verificado]. É pior diante do aval vigente. `x_3_aval.txt:5,8-9`, `app/ponto/livro_marcacao.py:69-96`.

### 5. AVISO ao Ronald

1. **Recomendada.** Guardar a peça e pedir novo aval para concluir B1 mantendo a escrita antecipada e resolver a prova de B2. O ensaio x_4 sozinho chega a aproximadamente **207/332**. Com as correções restantes, orçamento estimado de **240/370** [nao verificado]. `x_1_leitura_agora.md:35`, `x_4_conserto_ensaiado.patch:1-92`.
2. Autorizar expressamente a escrita posterior à resposta, aceitando a perda possível por morte do processo. Estimativa **245/385** [nao verificado]. Exige alteração do aval. `x_3_aval.txt:5,15`.

As duas voltas acabaram. Cabe guardar com AVISO. `x_3_aval.txt:15`.

**6. Perguntas de lei: zero.** O aval e o PRINCÍPIO respondem. `CLAUDE.md:169-171,203-207`.

## 01/01 16:22 · sessao 523fba884793 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED da peça 1 | onde: app/templates/chamados/detalhe_local.html:9

**Leitura da cópia.** O aval foi fornecido no anexo textual. O arquivo `x_1_aval.txt` e os metadados Git não estão disponíveis na cópia [nao verificado]. Nenhuma alteração realizada.

## a) Modelo da casa

Nesta leitura, `T` significa `app/templates/chamados/detalhe_local.html` e `CSS` significa `app/static/css/hasner-ponto.css`.

| Elemento | Aplicação |
|---|---|
| Título | `<h1>` sem estilo próprio, 18px, peso 600. CSS:298. |
| Linha inferior | `<p>` como na ficha do colaborador, app/templates/colaboradores/detalhe.html:10-15, CSS:301. |
| Moldura | `.hx-card`, CSS:433-440. |
| Título de quadro | `<h2 class="hx-card-title">`, app/templates/colaboradores/detalhe.html:36. A medida efetiva vem de `h2`, CSS:299. |
| Situação | `.badge.badge-ok`, `.badge.badge-warn`, `.badge.badge-muted`. Para resolvido, marca azul local usando `--hx-primary-bg` e `--hx-primary-text`. CSS:9,518-530. |
| Urgência | `.badge.badge-danger` e `.badge.badge-warn`. CSS:528-529. |
| Atenção | Faixa `border-left:3px solid` com token de perigo ou atenção. Exemplo em T:344. |
| Botão azul | `.hx-btn.hx-btn-primary`, CSS:352-398. |
| Botão vermelho | Acrescentar `.hx-btn-danger` com escopo exclusivo desta tela. CSS:378-398. |
| Campo e lista | `.hx-campo-filtro` nos inputs e selects compactos. Textarea segue a regra da casa e ocupa a largura disponível. CSS:308-348. |
| Linha do tempo | Preservar traço, pontos e ordem. Extrair somente a geometria repetida para CSS local. T:90-123. |
| Visualização | `.hx-alert.hx-alert-info`, CSS:533-536. |

A ficha já segue o modelo. Postos ainda apresenta título com estilo próprio nesta cópia, app/templates/colaboradores/postos.html:25. Suas marcas de situação são o exemplo em app/templates/colaboradores/partials/_postos_tabela.html:31-32. `.hx-card-title` e `.hx-input` possuem definição em hasner-ui.css:500,1391, arquivo que as duas bases não carregam. CSS:7, app/templates/base.html:17, app/templates/base_app.html:17.

**Ícones.** Usar `<svg width="14" height="14" role="img" aria-label="…"><title>…</title><use href="#icon-…"/></svg>`. O sprite está em app/templates/includes/icons.html, incluído por base.html:93 e base_app.html:85. Lei L10, app/docs/LEIS-UI.md:121-154.

- 👁 `icon-lock` (118), 👤 `icon-user` (24), 🚨 `icon-emergency` (14), ⚡ `icon-bolt` (20).
- 🏢 `icon-building` (77), 🤖 `icon-robot` (106), 📋 `icon-clipboard` (35), 📅 `icon-calendar` (65).
- ✅ `icon-check-circle` (9), ❌ `icon-x-circle` (95), ⚠️ `icon-warning` (3), 🔥 `icon-warning` (3).
- 🔧 `icon-settings` (90), ↻ `icon-refresh` (176), 📎 `icon-file` (171), ✏️ `icon-edit` (166), 💬 `icon-message` (47). Referências ao mesmo sprite. Preservar conteúdo gravado das atualizações, T:116.

## b) Quadros, na ordem atual

Gestor é staff ou membro de `dp_rh`, `gestor`, `admin_ti`. `pode_agir` depende do departamento dono, com exceção para gestor geral e legado sem departamento. app/chamados/views.py:44-73, app/chamados/utils.py:40-80.

| Quadro e condição literal | Quem vê e o que NÃO pode sumir |
|---|---|
| Cabeçalho, sempre. T:11-72 | Todos. Voltar, mensagens, título, número, área, categoria, origem, situação com `title`, urgência, datas, autor da resposta. Nome sob `is_gestor`. Troca sob `chamado.celula_id`. Link do titular sob `chamado.aguarda_resposta_do_titular`. Reordenar título e metadados. |
| `chamado.descricao`. T:75-80 | Todos. Descrição inteira e quebras de linha. |
| Atualizações, sempre, com ramo `followups`. T:83-131 | Todos. Contagem, linha do tempo, autoria dos três tipos, usuário, data, conteúdo, PDF e mensagem vazia. |
| `chamado.categoria == "escala_aceite" and not is_gestor and chamado.status_local == "aberto"`. T:134-156 | Titular comum. Descrição, instrução, confirmar e recusar. |
| `chamado.categoria == "agenda_aceite" and not is_gestor and chamado.status_local == "aberto"`. T:157-199 | Titular comum. Datas, blocos de horário, folgas, descrição e duas decisões. |
| `chamado.modulo_origem == "ausencia_colab"`. T:202-222 | Todos. Subcategoria, presença/ausência de comprovante, link e explicação de onde valida. |
| `is_gestor and chamado.modulo_origem == "batida_fora_horario" and chamado.status_local == "aberto"` seguido de `chamado.contexto_json.motivo_anuencia`. T:225-253 | Gestores. Tipo, horário, motivo, aprovação se `pode_agir`, texto de restrição caso contrário. |
| `is_gestor and chamado.subcategoria == "gps_fora_geofence" or chamado.modulo_origem == "gps_fora_geofence" or chamado.modulo_origem == "gps_ausente"`. T:255-274 | Gestores pelo primeiro ramo, todos pelos outros dois. Relatório incluído intacto. Atos sob `pode_agir and chamado.status_local != "resolvido" and chamado.status_local != "fechado"`. Recusar somente se origem `gps_fora_geofence`. |
| `is_gestor and disputa_aberta`. T:277-340 | Gestores. Número, abertura, motivos, perguntas e evidências. Sob `todas_validadas`, regularização conforme `pode_agir`. `elif disputa_aberta.chamado_id == chamado.pk`, aviso de validações pendentes. Reabrir sob `pode_agir and chamado.disputa_obj and perguntas_disputa`. |
| `is_gestor and pode_agir and chamado.colaborador and chamado.status_local != "fechado"`. T:343-372 | Gestor autorizado. Seleção de mês/ano, anexar e explicação do PDF auditável. |
| `chamado.status_local != "fechado" or is_gestor and pode_agir`. T:375-417 | Titular e gestores. Gestor sem ação recebe aviso. Outros recebem formulário, gestor recebe seletor de situação e motivo de reabertura quando resolvido ou fechado. Ramo externo conserva aviso de chamado fechado. |

## c) Atos e contratos

POST sem `action` usa a própria URL `/chamados/local/<id>/`. Todos conservam CSRF e o `contexto_volta` onde existente. app/chamados/urls.py:16, T:142-410.

| Campo e valor | Confirmação, endereço e aparência |
|---|---|
| `acao=aceitar_escala` | `onclick="return (hxConfirmSubmit(this, 'Confirmar a nova escala?'));"` Azul. T:144-146. |
| `acao=recusar_escala` | `hxConfirmSubmit(this, 'Recusar a nova escala? Sua escala volta a como estava antes.')` Vermelho. T:150-152. |
| `acao=aceitar_agenda` | `hxConfirmSubmit(this, 'Aceitar a agenda proposta?\n\nEla passa a valer a partir das datas indicadas.')` Azul. T:181-186. |
| `acao=recusar_agenda` | `hxConfirmSubmit(this, 'Recusar a agenda proposta?\n\nA supervisao sera notificada e podera propor outra.')` Vermelho. T:190-195. |
| Abrir ausência | GET `chamados:ir_para_ausencia`, azul, sem confirmação. Registra ciência e redireciona conforme direito. T:214, app/chamados/views.py:1749-1774. |
| `acao=aprovar_excecao` | Azul, sem confirmação ou `onclick`. T:237-242. O POST exige também `_pode_aprovar`, app/chamados/views.py:479. |
| `resolucao` + `acao=autorizar_geofence` | Azul, sem confirmação. T:263-266. |
| `resolucao` + `acao=autorizar_geofence_advertir` | **Vermelho**, sem confirmação. T:267. |
| `resolucao` + `acao=recusar_geofence` | **Vermelho**, sem confirmação. Motivo obrigatório no servidor, T:268, app/chamados/services/acoes_chamado.py:393-395. |
| `acao=regularizar_disputa`, `resolucao` obrigatório | Azul, sem confirmação. T:298-308. |
| `disputa_anunciada`, `corrigiveis_anunciadas` | POST `chamados:reabrir_disputa_supervisao`. Azul. Se `n`, `onclick="return hxConfirmSubmit(this, this.form.dataset.confirmar, this.form.dataset.confirmarVerbo);"` T:325-335. |
| `mes`, `ano` | POST `relatorios:anexar_espelho_chamado`, azul, sem confirmação. T:348-366, app/relatorios/urls.py:25-26. |
| `conteudo`, `novo_status`, `motivo_reabertura` | POST explícito `chamados:detalhe_local`, azul, sem confirmação. T:385-409. Preservar opções `em_analise`, `resolvido`, `fechado`, `aberto` e manter atual. |

`hxConfirmSubmit` lê o formulário ancestral, argumentos de confirmação e atributos próprios. Nenhum dos cinco `onclick` depende do texto, cor ou classe do botão. app/templates/core/_dialogo.html:237-256. Reabrir usa a confirmação de `_confirmacao_reabrir_disputa.html:1`, inclusive o verbo e a quantidade guardada.

**Recusar:** três botões próprios ficam vermelhos. A recusa da pergunta (`acao=recusar_pergunta`, `pergunta_id`, `recusa_motivo`, botão Rejeitar) pertence ao cartão incluído e conserva sua aparência e POST HTMX. Também conservar `validar_pergunta`, `confirmar_implausivel`, `motivo_implausivel` e a confirmação especial. app/templates/chamados/partials/_pergunta_card.html:81-137.

Trocar permanece com `onclick="abrirDrawer(...)"`, direitos de editar escalas e ausências. app/templates/ponto/partials/_troca_de_plantao_botao.html:3. PDF continua pelo partial, T:117-120.

**Regra proposta:** `#chamado-aberto button[type="submit"].hx-btn-danger` com `background:var(--hx-danger)!important` e `border-color:var(--hx-danger-text)!important`. Repetir o seletor com `:hover` para a cor de hover. O ID na raiz T:9 e a classe exclusiva nos quatro botões vencem CSS:378-398 sem selecionar botão dos três includes.

## d) Botões apagados

- Exceção: texto **Aprovar exceção (restrito a {{ area_label }})**. Colocar formulário inteiro dentro de `pode_agir`. T:235-250.
- Disputa: texto **Regularizar (restrito a {{ area_label }})**. Colocar dentro de `pode_agir` o formulário inteiro, incluindo rótulo, campo `resolucao` obrigatório e ocultos. T:295-314.

Assim a restrição permanece visível sem controle inútil, conforme app/docs/LEIS-UI.md:39-54.

## e) Competência do espelho

Entrar em `montar_contexto_detalhe`, após calcular `pode_agir` uma vez. Apenas quando o quadro do espelho aparece, chamar `janela_atual(timezone.localdate(), chamado.colaborador.empresa_id)[1]`. O fim da janela fornece `.month` e `.year`. app/chamados/services/acoes_chamado.py:564-578, app/ponto/janelas.py:22-75.

O fuso é `America/Sao_Paulo`, app/config/settings/base.py:95. Custo previsto de uma consulta adicional à empresa, pela função `corte_da_empresa`, que aceita PK ou objeto. O colaborador já é lido no contexto atual. app/ponto/janelas.py:48-63, app/chamados/services/acoes_chamado.py:578. Contagem real [nao verificado].

Sem pessoa, o quadro já fica oculto. Sem empresa, manter o quadro e usar corte padrão 21 da própria função. Ambas as FKs são obrigatórias no modelo normal, app/chamados/models.py:52, app/colaboradores/models.py:323. Render de instância excepcional sem vínculo [nao verificado].

Selecionar cada opção com `{% if espelho_mes == 1 %}selected{% endif %}` e assim por diante, substituir `value="2026"` por `{{ espelho_ano }}`. Remover o laço vazio de T:353. Manter `min="2024" max="2030"`. T:352-363. O POST continua lendo os dois números e gerando o mesmo PDF, app/relatorios/views.py:1029-1074.

## f) Disputa

- T:279 → `Disputa #{{ disputa_aberta.pk }}`.
- T:285 → `A disputa nao para o calculo nem o fechamento do mes.`
- T:307 → `Regularizar disputa`.

S117 confirma cálculo e fechamento independentemente da disputa, app/ponto/models.py:497-508. Nenhum assert direto exigindo a frase antiga foi localizado [nao verificado quanto à exaustividade]. A fixture histórica contém os três textos, app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:298,304,326, e deve permanecer histórica.

## g) Colaborador e celular

Titular comum vê os próprios chamados, inclusive antigos, excluídos módulos internos. Pode comentar, responder aceites e abrir Meu Atendimento. Vê ausência e os dois ramos de georreferenciamento cuja condição independe de `is_gestor`. Preservar essa precedência, mesmo que os atos administrativos sejam julgados separadamente no POST. app/chamados/views.py:417-419,525-530,602-611, app/chamados/services/janela_colab.py:49-53, T:134-274,375-417.

A 390px, cabeçalho deve quebrar, formulários lado a lado precisam de `flex-wrap` e `min-width:0`. Textareas com `width:100%;box-sizing:border-box`, seleção mês/ano quebrando naturalmente, textos longos sem extrapolar a moldura. T:29,44,141,178,265,349,389, CSS:557-561.

## h) Testes e contratos existentes [nao verificado]

**Único acoplamento de classe que precisa mudar identificado:** app/api/tests/test_rotulo_da_espera_no_app.py:82-97, `_rotulo_do_detalhe`, usado por R1–R9. A regex exige exatamente `class="hx-badge"`. Ajustar para identificar o marcador de situação com classe adicional, mantendo cardinalidade, texto e paridade API.

**Provas de HTML que devem continuar verdes sem mudar expectativa:**

- app/chamados/tests/test_rotulo_do_estado_um_nome.py:99-101,402-447 — `test_detalhes_mostram_a_pendencia_e_a_porta_so_para_o_titular`, span, título, rótulo e link.
- app/chamados/tests/test_bo_rotulo_encerrado.py:108-143,404-464 — ordem das opções, textos, compilação e mutantes de JS.
- app/chamados/tests/test_slice1b_ui.py:55-70 — `test_GET_detalhe_mostra_box_implausivel` e `test_GET_detalhe_plausivel_sem_box`.
- app/chamados/tests/test_ui_resposta_diz_o_que_e.py:205-282,343-373 — frases, rótulos, cartão atual e confirmação de reabrir. Preservar.
- app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:88-155,282-307 — formulário no corpo, contagem anunciada, perguntas, condição de regularizar. `test_e4d_contrato_rota_b_deploy.py:167-191` prova HTML legado.
- app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:155-159,198-214 — template, recusa e envelopes. `test_e4c_f5_82c3c_cartao_misto.py:735-739` exige ordem das perguntas.
- app/chamados/tests/test_implausivel_exige_motivo.py:419-435 — cartão e motivo obrigatório. `test_pergunta_chegou_e_viu.py:129-143,228-254` — linha de chegada e custo diferencial da consulta.
- app/chamados/tests/test_chamado_interno_colab.py:310-360,405-500,558-581 — título, notas, titularidade e leitura. `test_chamado_interno_fatia2.py:372-402` — igualdade das notas.
- app/colaboradores/tests/test_volta_calendario_chamado.py:85-117,169-181 — origem, competência, Voltar e `app=1`.
- app/chamados/tests/test_geofence_volta_no_fio.py:278-286 — mesmo relatório nos dois lugares. app/core/tests/test_smoke_chromium_fio_geofence.py:206-282 — grafo de includes e raiz `base.html`.
- **Pasta ponto:** app/ponto/tests/test_bo0611_05_templates_geo.py:111,152-204, relatório e GPS nas cascas. app/ponto/tests/test_o10d_troca_na_tela.py:585-602, botão e endereço da troca. Ambos intactos.

**Selos de texto:** `test_ui_fatia0.py:6-8` proíbe ação órfã de âncora. `test_selo_painel_oferece_cobrar.py:211-232` cobra include da confirmação. `test_ui_resposta_diz_o_que_e.py:243-250` proíbe aritmética no template. Manter comentário `ETAPA6_TEMPLATE_DONE`, T:6. Leitor específico desse marcador [nao verificado]. Censo da porta em app/core/juizes.py:1084.

**Gravação e dados, intactos:** app/chamados/tests/test_selo_acoes_orfas.py:51-93, test_guard_s116_detalhe_local.py:57-159, test_validar_materializa_wiring.py:51, test_validar_pergunta_listada.py:145-163, test_validacao_implausivel.py:85-114, test_views.py:333-356, test_paridade_fio_modal_f8.py:115-136, test_agenda_aceite_recusa.py:74-143, test_origem_mensagem_dp.py:126-140,175-193, test_geofence_volta_no_fio.py:306-318. **Pasta folha:** app/folha/tests/test_consumidores_competencia_paga.py:516-548, aceite e célula da competência. PDF, app/relatorios/tests/test_relatorios.py:82-108.

## i) Duas cascas

`saas_ui` serve `/chamados/` por `config.urls`. `saas_core` tem apenas saúde e API em `config.urls_core`. app/config/settings/saas.py:76-77, app/config/urls.py:30, app/config/urls_core.py:4-7.

A tela estende literalmente `base.html`, T:1. A base web possui navbar, a base app possui espaçador e ambas carregam mesmo CSS, sprite, diálogo e gaveta. app/templates/base.html:17,93,113,395-406, base_app.html:17,85-95,145-154. `?app=1` ou POST `app=1` entra em `modo_app`, app/core/utils.py:84-92. O Voltar some quando `request.GET.app` existe, app/templates/core/_voltar.html:6.

## j) RED para o construtor

Novo `test_chamado_no_modelo.py`, duas classes sobre `Cena`, app/chamados/tests/test_resolver.py:35-75.

- `ChamadoNoModeloPaginaTest`: matriz de titular, gestor autorizado, gestor de outra área e gestor geral, incluindo legado sem departamento. Cobrir todos os predicados de **b**, status encerrados, ambos os ramos do relatório, disputa própria/alheia, perguntas validadas/pendentes e ambos os avisos restritos.
- Competência em duas empresas de corte 21, dias 20 e 21 de janeiro de 2027. Repetir com segunda empresa de corte 25, que ainda deve mostrar 01/2027 no dia 21. Testar seleção manual, PDF e hash num chamado sem disputa. app/ponto/janelas.py:36-75, app/relatorios/views.py:1060-1074.
- `ChamadoNoModeloNavegadorTest`: molde exato em app/colaboradores/tests/test_ficha_no_modelo.py:48-67, `FichaNoModeloTest`, com `NavegadorComPortas` e `com_entrada_chromium`. Reusar a substituição de raiz para ensaiar `base.html` e `base_app.html`, preservando a raiz real da tela.
- 1920×950 e 1366×650, supervisão valida pergunta e responde. 390×844 (altura proposta), titular comenta e aceita/recusa escala e agenda em casos separados. Mouse e teclado, foco visível, scroll até o último botão, sem transbordamento.
- Conferir cada quadro e conta da matriz no navegador, cores efetivas, ícones resolvidos e contratos dos formulários. Comparar gravação dos atos pelos mesmos serviços, app/chamados/services/acoes_chamado.py:75-238,241-304,380-479, app/chamados/services/acoes_disputa.py:171-210.

## k) Teto e doze defeitos

Estimativa de linhas que entram, ainda sem diff [nao verificado]. T: 137, CSS: 23, `acoes_chamado.py`: 12, total **172/175**. Teste de página: 58, navegador: 76, ajuste do teste API: 4, total **138/140**. [nao verificado]

Se apertar, cortar CSS redundante, reaproveitar classes e aproveitar as fixtures existentes. Remover duplicação de asserts já protegidos pelos selos. Preservar todos os itens do Pronto. Teto e volta adicional, anexo x_1_aval.txt:22-25.

| Defeitos a plantar | RED que deve cair |
|---|---|
| 1. Metadados acima do h1, 2. quadro fora da ordem, 3. emoji fixo | Navegador, modelo e ordem. |
| 4. Recusar escala azul, 5. Autorizar com advertência azul, 6. vermelho vazando no cartão | Navegador, cores computadas e escopo. |
| 7. Alterar precedência do GPS, 8. deixar textarea obrigatório sem botão, 9. esconder pergunta ou PDF | Página, matriz de visibilidade e estrutura. |
| 10. Mês civil em 21/01, 11. ignorar corte da empresa | Página, competência por empresa. |
| 12. Trocar `acao` do aceite ou perder confirmação | Navegador, POST capturado e fotografia da gravação. |

## l) Somente registro

Irmã GLPI em `/chamados/<ticket_id>/`, `app/chamados/urls.py:13`. Gestor ou titular autorizado abre a página, conforme app/chamados/views.py:275-325. Links em app/templates/chamados/partials/tabela_chamados.html:46, fio_colaborador.html:291 e partials/modal_fio.html:724. Aberturas nos últimos sete dias [nao verificado].

Portas que recusam POST diante de disputa aberta:

- Transferir posto, app/colaboradores/views.py:1656-1657.
- Conta bancária, app/colaboradores/views.py:1915-1916.
- Lançar e cancelar benefício, app/colaboradores/views.py:2081-2082,2189-2190.
- Holerite avulso, app/holerite/views.py:1114-1115.

Todas usam a frase `Colaborador em disputa #<id>. Aguarde regularizacao da supervisao.` app/colaboradores/mixins.py:288-309.

## m) Perguntas de lei

**0.** O aval autoriza a aparência e as duas correções, com limites expressos. Aplicam-se L4, L10, L12 e L13, app/docs/LEIS-UI.md:39,121,203,216. O dossiê deixa decisões técnicas contestáveis para o construtor, conforme CLAUDE.md:197-219. Leitura final Opus se o diff alcançar pasta ponto ou folha, inclusive teste, anexo x_1_aval.txt:21.

_3055 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
