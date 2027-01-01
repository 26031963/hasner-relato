# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 10:45** · publicado em **01/01/2027 10:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 10:45 · sessao 258db93d80e2 · ENTRADA-LOTE23-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma, medir as classes restantes | onde: CLAUDE.md:255

**Base da leitura.** O arquivo `x_1_linhas.md` não estava na cópia. Usei o anexo do pedido. Houve uma releitura parcial de `app/ponto/services/espelho.py:1345`. As sondas abaixo não foram executadas. [nao verificado]

**Regra comum:** menos de 10 colaboradores sem dinheiro errado exportado vai ao DP; juiz em obra vira fatia da dona. Teto proposto: zero voltas para saídas simples, uma volta de medição para pendências. Motor atual, escala, vínculo, migration e gravado exportado exigem `!`. CLAUDE.md:194,264,272; app/docs/LEIS.md:67.

**Sondas comuns**, separadamente para `(mes,ano)=(12,2026),(1,2027)`: percorrer `Colaborador.objects.select_related('empresa')`; obter `i,f=janela_fechamento(mes,ano,c.empresa)`; contar dias distintos `P={(c.pk,d)}` e pessoas `len({p[0] for p in P})`. Janeiro parcial até hoje. app/colaboradores/models.py:323; app/ponto/janelas.py:66.
- `C=CelulaDia.objects.filter(colaborador=c,data__range=(i,f))`; `D=DiaPago.objects.filter(colaborador=c,mes=mes,ano=ano,tipo='dia',versao='motor')`; `F=FechamentoMensal.objects.filter(colaborador=c,mes=mes,ano=ano)`. app/escala/models.py:1978; app/ponto/models.py:320,410.
- `E=espelho_do_colab(c,hoje,i,f,agora=agora,periodo_exato=True)`; `R=E['resultado']`; `V={d['data']:d for d in E['dias']}`. Medidas atuais [nao medido], salvo a peneira de dezembro fornecida. app/ponto/services/espelho.py:1293,1425.

## Exame dos itens

**O67.1** — Vivo parcialmente. Em 11/09, 21:01 S deveria cumprir E das 21:00; resultado atual [nao verificado]. O juiz já corrige papel pela ata, porém recusa luz sem batida, duplicada ou desalinhada. Sonda: `periodos_do_dia(cel,None,com_intervalo=False)['papeis']`, selecionar `tipo_divergente` cujo `instante_luz` não recebe o papel esperado de `papel_por_minuto_da_ata(c,i,f)`. Cruza O280 em `app/ponto/calculador/dia_e_pares.py:35`. app/ponto/juiz_batida.py:115; app/ponto/turnos.py:1738.
**O67.2** — Absorvido pela O71. Contador existe; rejulgamento integral pendente [nao verificado]. RED 12/09, 20:55/00:58/02:06/06:57. Sonda mínima `C.filter(veredito_em__isnull=False)`; comparação exata exige o cartório, cujo medidor escreve e reverte, portanto falta sonda estritamente de leitura. Mudando dinheiro, `!`. app/docs/BACKLOG.md:1577; app/ponto/management/commands/celula_veredito_velho.py:150,208.
**O67.3** — O197 fechada. Dia 26/09 às 18h, marco 21h: previsto, zero falta. Sonda `C.filter(status_dia__in=('falta','irregular'),veredito_em__isnull=False)`, confrontar `marcos_vencidos(c,cel,cel.data,cel.veredito_em)`; chamados históricos [nao verificado]. app/docs/BACKLOG.md:1671; app/ponto/status_dia.py:285; app/ponto/services/cartorio.py:937.
**O67.4** — Já abona conforme previsto. Folgas 06–07/09 sob atestado: zero minutos abonados. Sonda `D.filter(data__in=C.filter(trabalha=False).values('data'),minutos_abonados__gt=0)` intersectada com atestados de `cobertura_ausencia_periodo(c,i,f,para='folha')`. app/ponto/services/dia_pago.py:386,420; app/ponto/turnos.py:3001.
**O67.5** — Chip já tem tipo e período em duas linhas. Ausências cobertas pela função anterior dão o universo; contar corte exige medir o navegador. Corte atual [nao medido]. Eventual ajuste cruza PILULA-UMA-MEDIDA no template de colaboradores. app/templates/colaboradores/partials/_calendario_grade.html:17,110; app/docs/CORTES.md:5018.
**O67b.6** — Absorvido O156, fechada 18/12. RED antigo 82h44×90h32 e 63h05×64h03. Corte de 03/10 preservou badge e coluna, explicitou folga e somou linhas no rodapé. Sonda `_coletar_dados_espelho_mes(c,mes,ano,agora=agora)`, comparar rodapé com `sum(_minutos_inteiros(d['pago_h'] or 0) for d in dados['dias'])`; noturno com a soma de `rubricas['noturnas']`. app/docs/BACKLOG.md:1628; app/relatorios/pdf_espelho.py:448,615,698; app/docs/CORTES.md:717.
**O67b.7** — Atribuição já usa `dia_da_jornada`. RED 12/09 HE 3h02×1h44, 19/09 1h55; valores atuais [nao verificado]. Sonda períodos de `R` agrupados por `R.dia_da_jornada[id(p)]`, confrontar HE de `D` por data, incluindo partição de folga/feriado. Cruza O280 em `diff_calculador.py:282`. app/ponto/services/fechamento.py:1484; app/ponto/services/dia_pago.py:188.
**O67b.8** — Já projeta marca pelo dia do turno, inclusive saída órfã. RED 22/08 às 07h lançado em 23/08; 26/08 02h e 27/08 01h partidos. Sonda `dia_das_batidas(c,i,f)` versus PK de cada batida em `V[d]['batidas']`; contar data divergente, ausente ou duplicada. app/ponto/turnos.py:241,3170,3248.
**O67b.9** — Rótulo ainda pode dizer abonado em folga. Peneira 19/12: 17/34 em 10, 19/40 em 11, 20/50 em 12, pessoas/dias, zero abono. Sonda itens de O67.4 com `minutos_abonados=0` e `V[d]['palavra_dia']` contendo abonado. Aviso ao DP; aparência cruzaria PILULA. app/docs/BACKLOG.md:1572; app/ponto/services/dia_decidido.py:271,397.
**O70 (a–e)** — Fecha pela peneira 19/12: zero em 08,09,11,12, ante 6.848 dias em 09. (a) sonda `C.filter(escala_geradora__isnull=True).values('data','origem','gerada_em','regenerada_em','dna')`; (b) preenchimento já feito pela O69; (c) diff atual [nao medido]; (d) nascimento e regeneração já gravam geradora; (e) fallback permanece para ausência de geradora legítima, inclusive futuro sem vínculo. Separar casos com vínculo retornado por `vinculo_do_dia_carregado(c.pk,d)`. Retirada indiscriminada cruzaria O280, `app/ponto/calculador/cadastro.py:40`, e exigiria `!`. app/docs/BACKLOG.md:1576; app/escala/alimentacao.py:248,309; app/ponto/portas/celula.py:323,365.
**O75** — Vivo. Medidor ainda aceita lista de 10 campos. Em 27/09: 20 revertidos, +105,45h HE100 noturna, −15/+15 DSR, +11,84h reflexo invisíveis. Sonda por `F`: comparar `fechamento_lido(c,mes,ano)` com gravado em todos os campos numéricos de `FechamentoMensal._meta.fields`, destacar os omitidos pelo medidor. Dias: comparar versões motor/oráculo de `D` nos campos comuns; semanas DSR não têm atribuição diária provada. FATIA O280, arquivo comum `app/ponto/management/commands/diff_calculador.py:630`. app/docs/BACKLOG.md:1581; app/ponto/services/diff_frota.py:45; app/ponto/services/fechamento.py:2282; app/docs/LEIS.md:111.
**O96** — Vivo. Tetos 3h/0/8h continuam no motor e no calculador. A ata completa já dispensa teto. Sonda `papel_por_minuto_da_ata(c,i,f,intra_max_s=x)` para `x=0,10800,28800`, comparar mapas e agrupar diferenças pelo dia do turno. Mede sensibilidade; teto correto por escala [nao verificado]. Corte R2b previa depois do export 09; literal específico no CORTES [nao verificado]. `!` para campo/migration e motor. Cruza O280 em `app/ponto/calculador/dia_e_pares.py:34`. app/ponto/motor_calculo_v2.py:840,3350,3999; app/docs/BACKLOG.md:1591; app/docs/LEIS.md:64.
**O92** — Calendário já alimentado, 69→48 consultas em 03/10; os antigos números de linha mudaram. Sonda comum: `CaptureQueriesContext(connection)` sobre `minutos_previstos_do_dia(c,d,celulas=...)` e `intervalo_declarado_do_dia(c,d,celulas=...)`, repetindo com `escalas=escalas_do_periodo(c.pk,i,f)`. Contar pares com consulta de vínculo evitada e minutos diferentes. app/docs/BACKLOG.md:1594; app/escala/tests/test_escalas_alimentadas_do_dia.py:138.
- Calculador ainda chama sem `escalas=`; FATIA O280. Exportação também, nos dias de HE/intra; custo atual [nao medido]. app/ponto/calculador/alimentacao.py:642; app/folha/porta_export.py:594.
- PDF já lê espelho. `Ausencia.save` ainda pergunta por dia; sonda de exposição `Ausencia.objects.filter(colaborador=c,tipo='falta',status='aprovada',data__lte=f)` com interseção de `data_fim` na janela. Cópia inline aposentada; antes 932 consultas/27 colaboradores. app/relatorios/pdf_espelho.py:241; app/ponto/models.py:891,905; app/escala/utils.py:2324.
**O229 — sonda comum:** `R.dias_cadastro_x_realidade`, filtrar causas chegada/saída fora da janela de HE; `G=V[r['dia']]['realizado_grade']`, `H=V[r['dia']]['he_fora_da_janela']`; ponta primeira E ou última S de G, mudo quando sentido ausente em H. Medidas seguintes são de 08/10, app/docs/BACKLOG.md:1685; app/ponto/janela_he.py:350.
1. Vivo: atribuída a marcos diferentes, testemunha cala. 9 pessoas/16 dias/2.042min, 48/50/56 contra 64/172/178; sonda mudo + ponta existente sem `missing`. app/ponto/janela_he.py:374.
2. Vivo: grade vazia. 9 pessoas/17 dias/7.212min, 959–1.369min sem testemunha; sonda mudo + `not G`. app/ponto/janela_he.py:350,374.
3. Vivo: um dia sem célula do tipo; sonda mudo + G presente + ponta ausente; horário [nao verificado]. app/ponto/janela_he.py:350.
4. Vivo no resumo estreito, mas portão já lê ambas as pontas. Col51 24/09, 116min; col204 29/09, 130min. Sonda saída em R ausente de `E['resumo']['dias_acima_do_teto_da_janela']`. app/ponto/services/espelho.py:1353.
5. Vivo na origem, deduplicado no leitor. Col253, duas linhas iguais por data; sonda `Counter(tuple(sorted(r.items())) for r in R.dias_cadastro_x_realidade)`, frequência >1. Dano monetário [nao verificado]; motor exigiria `!`. app/ponto/motor_calculo_v2.py:1940; app/ponto/janela_he.py:395.
6. Col221 21/09, distância 88 dentro de 90, missing. Sonda mudo + ponta missing + distância circular entre `real` e `cadastrado` ≤90; razão atual [nao verificado]. app/escala/utils.py:617; app/ponto/janela_he.py:374.
7. Já faz. 60min exatos não são acima de 60min. Sonda pendência com minutos iguais a `empresa.janela_he_teto_min` ou `janela_he_saida_teto_min` indevidamente acusada acima do teto. app/ponto/janela_he.py:136,200; app/docs/LEIS.md:117.
8. Três representações subsistem. Sonda comparar marco normalizado (`hora_marco`, `hora_prevista`, `hora` somente se missing) com `grade_da_celula(c,i,f)` no mesmo dia/ponta. Dano isolado [nao medido]; novo juiz cruzaria PIRAMIDE, `app/core/juizes.py`. app/ponto/janela_he.py:390; app/escala/services/leitor_celula.py:494.
9. O197 pousou, mas calendário ainda pode calar. Col253 18:56×21:00, 124min. Sonda comparar H com `contexto_calendario(c,{'modo':'competencia','mes':mes,'ano':ano},agora=agora)['dias']`, campos `fora_da_janela`, `minutos_fora`, `sentido_fora` das marcas. app/colaboradores/services/calendario.py:651,886; app/ponto/services/espelho.py:775. Itens 1–9 têm medida atual [nao medido]; cura da atribuição cruza O280 em `app/ponto/calculador/dia_e_pares.py:35`.
**O281.1** — Já faz por corte O316, 18/10, régua legais exclusiva de turno partido. Sonda dias com vínculo `v=vinculo_do_dia_carregado(c.pk,d)`, base comercial/12x36 e `regua_para(c,f,v.tipo_escala.tipo_ciclo)['regua_excedente']=='legais'`; exposição permitida. app/docs/BACKLOG.md:1825; app/core/regua_cct.py:98,445.
**O281.2** — Erro reproduzível no código. Exemplo hipotético 15/12, 08h–17h, escala indenizável, mínimo 60min, par único sem pausa: responde zero, regra 60min. Sonda períodos de R por `dia_da_jornada`, turno partido, `intervalo_indenizavel=True`, um período fechado, sem `intervalos_do_motor`, `piso_intervalo_art71(p.minutos_trabalhados)>0` e indenizada zero. FATIA O280, `app/ponto/calculador/intrajornada.py:28`; motor antigo exige `!`. app/ponto/motor_calculo_v2.py:3445,3464; app/docs/CORTES.md:4595.
**O281.3** — Anotar/retratar chama fechamento por evento; ausência invalida projeção. Sonda `LogAuditoria.objects.filter(modelo='Batida',objeto_id=b.pk)` comparar último ato com `D.filter(data__in=dias_do_salvamento(b),lavrado_em__lt=ato.criado_em)` e `F.derivado_em`; ausências aprovadas cruzar dias cobertos com `projecoes_vencidas_qs(mes,ano)`. Competência guardada vai ao DP. Exemplos atuais [nao medido]. app/ponto/registro_batida.py:274,399; app/ponto/services/ausencia.py:276; app/core/models.py:361; app/ponto/models.py:379,469.
**O281.4** — Já faz, intermitente recebe feriados injetados vazios. Sonda `D.filter(horas_extras_100_feriado__gt=0)` em dias de vínculo intermitente pertencentes a `feriados_do_colab(c,i,f)`. Dobra atual [nao medido]. app/ponto/motor_calculo_v2.py:4061,4076; app/core/juizes.py:507.
**FERIADO-DIA-CHAVE** — Já faz desde competência 11. `particionar_ft` usa `resultado.dia_da_jornada`; ambas as contas recebem a mesma partição. RED de teste: 02/11, 21h, 240min => 4h HE100 feriado mesmo com calendário avulso vazio. Sonda cruzar versões `motor` e `oraculo` de `DiaPago` por colaborador/data, comparar `horas_extras_100_feriado`, selecionar períodos cujo dia publicado difere da entrada civil. Arquivo comum O280 `app/ponto/calculador/regras.py:418`. app/ponto/tests/test_feriado_um_juiz.py:1271; app/ponto/services/fechamento.py:1243,1533; app/folha/export.py:446.
**VIGENCIA-SOBREPOSTA-COL515** — 11 dias sobrepostos, 19h–07h contra 10h–22h, ambos inativos, dano zero medido. Sonda por dia `EscalaColaborador.objects.filter(colaborador=c,ativa=False,data_inicio__lte=d,data_fim__gte=d)`, selecionar horários distintos em `tipo_escala`; ativos pelo juiz `vigencias_sobrepostas()`. Decisão absorvida 18/12, preserva histórico. Item 7 do corte 20/11 registrado no BACKLOG; literal correspondente em CORTES [nao verificado]. **Ronald autoriza construir a recusa motivada de reativação conflitante, sim ou não?** app/docs/BACKLOG.md:1275,2278; app/colaboradores/services/vinculo.py:613; app/escala/models.py:1130.
**O179** — Lista ao DP desde 17/12. 09: zero; 10: três dias, duas pessoas com horas e mensal zero, sem TXT vigente. Sonda `F.filter(minutos_previstos__gt=0,horas_trabalhadas=0)` e dias de V com `minutos_realizados>0`; medir minutos, separar cadastro/batida/estrutura. Caso antigo 9.900min previstos×0h trabalhadas; horários [nao verificado]. app/docs/BACKLOG.md:1653; app/ponto/services/espelho.py:854; app/docs/LEIS.md:124.
**E4-CARGA-PARIDADE** — Pousada 15/11. Selo misto com mutante de geradora removida; turno 17/09 19h→18/09 00h ainda aberto às 08h, encerrado às 12h. Sonda comparar `CargaDaJanela([c],i,f).dias_encerrados(c,agora,motivos=True)` com `dias_encerrados(c,i,f,agora=agora,motivos=True)` por dia. app/docs/TICKETS.md:1328; app/ponto/tests/test_e4_carga_paridade.py:130,153.

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| O67 | 1 | FATIA DE O280 | Mesmo juiz de papéis; medir recusas | app/ponto/calculador/dia_e_pares.py:35 |
| O67 | 2 | FATIA DE O71 | Contador existe, aplicação pendente | app/docs/BACKLOG.md:1577 |
| O67 | 3 | JA FAZ | Futuro protegido | app/ponto/status_dia.py:285 |
| O67 | 4 | JA FAZ | Abono limitado ao trabalho | app/ponto/services/dia_pago.py:386 |
| O67 | 5 | JA FAZ | Chip em duas linhas | app/templates/colaboradores/partials/_calendario_grade.html:17 |
| O67b | 6 | JA FAZ | O156 fechada pelo corte posterior | app/docs/BACKLOG.md:1628 |
| O67b | 7 | JA FAZ | Lavra usa dia da jornada | app/ponto/services/fechamento.py:1487 |
| O67b | 8 | JA FAZ | Projeção da saída órfã corrigida | app/ponto/turnos.py:241 |
| O67b | 9 | LISTA AO DP | Rótulo errado, abono zero | app/docs/BACKLOG.md:1572 |
| O70 | a | FECHAR | Peneira zero | app/docs/BACKLOG.md:1576 |
| O70 | b | JA FAZ | Geradoras preenchidas | app/docs/RELATO-ARQUIVO.md:7847 |
| O70 | c | FECHAR | Sem diferença atual medida | app/docs/BACKLOG.md:1576 |
| O70 | d | JA FAZ | Nascimento normal grava geradora | app/ponto/portas/celula.py:365 |
| O70 | e | FECHAR | Pode existir futuro sem vínculo | app/ponto/portas/celula.py:323 |
| O75 | 1 | FATIA DE O280 | Medidor parcial ainda existe | app/ponto/services/diff_frota.py:45 |
| O96 | 1 | ESPERA ! | Cadastro, migration e motor | app/ponto/motor_calculo_v2.py:840 |
| O92 | Calculador | FATIA DE O280 | Alimentação incompleta | app/ponto/calculador/alimentacao.py:642 |
| O92 | Exportação | FECHAR | Custo atual sem medida | app/folha/porta_export.py:594 |
| O92 | PDF | JA FAZ | Lê espelho | app/relatorios/pdf_espelho.py:241 |
| O92 | Ausência | FECHAR | Dano atual sem medida | app/ponto/models.py:905 |
| O92 | Cópia inline | JA FAZ | Aposentada | app/escala/utils.py:2324 |
| O229 | 1 | LISTA AO DP | Nove pessoas medidas | app/docs/BACKLOG.md:1685 |
| O229 | 2 | LISTA AO DP | Nove pessoas medidas | app/docs/BACKLOG.md:1685 |
| O229 | 3 | LISTA AO DP | Um caso | app/docs/BACKLOG.md:1685 |
| O229 | 4 | LISTA AO DP | Portão já enxerga ambas as pontas | app/ponto/services/espelho.py:1353 |
| O229 | 5 | FECHAR | Leitor deduplica | app/ponto/janela_he.py:395 |
| O229 | 6 | LISTA AO DP | Caso isolado | app/docs/BACKLOG.md:1685 |
| O229 | 7 | JA FAZ | Teto estritamente superior | app/ponto/janela_he.py:136 |
| O229 | 8 | FECHAR | Dano isolado sem prova | app/ponto/janela_he.py:390 |
| O229 | 9 | LISTA AO DP | Remanescente sem dez pessoas medidas | app/docs/BACKLOG.md:1685 |
| O281 | 1 | JA FAZ | Corte restringe régua | app/core/regua_cct.py:113 |
| O281 | 2 | FATIA DE O280 | Pausa de par único | app/ponto/motor_calculo_v2.py:3445 |
| O281 | 3 | JA FAZ | Evento e invalidação já existem | app/ponto/registro_batida.py:283 |
| O281 | 4 | JA FAZ | Intermitente sem dobra | app/ponto/motor_calculo_v2.py:4076 |
| FERIADO-DIA-CHAVE | 1 | JA FAZ | Partição compartilhada | app/ponto/services/fechamento.py:1533 |
| VIGENCIA-SOBREPOSTA | 1 | ESPERA PALAVRA | Registro proíbe construir | app/docs/BACKLOG.md:2278 |
| O179 | 1 | LISTA AO DP | Triagem 17/12 já decidiu | app/docs/BACKLOG.md:1653 |
| E4-CARGA-PARIDADE | 1 | JA FAZ | Pousada 15/11 | app/docs/TICKETS.md:1328 |

**Nenhuma obra independente abre.** O280 recebe as pendências compatíveis com suas fatias mediante medida e autorização vigente. As fatias 11 e 12 ainda esperam a palavra do Ronald. app/docs/BACKLOG.md:1785; CLAUDE.md:272.

## 01/01 10:42 · sessao 0602e89049af · - · - · origem=Ronald (tmux)

O229: itens 1–4, 6 e 9 para lista ao DP. Itens 5 e 8 fecham por dano não comprovado. Item 7 já atende à L-097 (`app/docs/LEIS.md:117`). As medidas de dezembro e janeiro permanecem [nao verificado].

O281: itens 1, 3 e 4 já atendidos pelo código. Item 2 deve integrar a bateria da O280, condicionado à medição, conforme `app/docs/CORTES.md:4594-4595`.

Sondas, referências e campos dos modelos encaminhados ao agente principal.

## 01/01 10:41 · sessao b10a6b01763c · - · - · origem=Ronald (tmux)

O67 e O70 — parecer enviado à raiz.

- **O67(1)** FATIA O280. Juiz posicional corrige o papel, e guardas ainda podem impedir a emissão. Impacto atual [nao verificado]. `app/ponto/turnos.py:1652,1738,1932`.
- **O67(2)** JA FAZ contador, absorvido pela O71. A consulta existente escreve dentro de transação revertida, portanto não atende leitura estrita. Aplicação atual [nao verificado]. `app/docs/BACKLOG.md:1577`, `app/ponto/management/commands/celula_veredito_velho.py:150`.
- **O67(3)** JA FAZ. O197 fechada 20/10, zero futuro e hoje em 557 ativos na sombra. `app/docs/BACKLOG.md:1671`, `app/ponto/status_dia.py:285`.
- **O67(4)** JA FAZ. Abono da folga tem previsto zero. `app/ponto/services/dia_pago.py:386`.
- **O67(5)** JA FAZ em 1366/1920. Chip em duas linhas, corte medido historicamente em 1024. Eventual correção de aparência é fatia PILULA-UMA-MEDIDA. `app/templates/colaboradores/partials/_calendario_grade.html:17`.
- **O67b(6)** JA FAZ, O156 fechada em 18/12. Total da tabela soma valores exibidos e explicita folga já incluída. `app/docs/BACKLOG.md:1628`, `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:193`.
- **O67b(7)** JA FAZ atribuição diária pela O116. Montante do caso original [nao verificado]. `app/ponto/services/fechamento.py:1487`.
- **O67b(8)** JA FAZ projeção pelo dia do turno e identidade da marcação. `app/ponto/turnos.py:241,3170,3248`.
- **O67b(9)** LISTA AO DP/aviso. Peneira 19/12, 20 colaboradores e 50 dias na 12, abono zero. `app/docs/BACKLOG.md:1572`, `app/ponto/services/dia_decidido.py:397`.
- **O70(a–e)** FECHAR. Peneira zero, O69 preencheu geradoras. Fallback continua válido para ausência de vínculo, e futura sem cobertura pode legitimamente nascer sem geradora. `app/docs/BACKLOG.md:1576`, `app/docs/RELATO-ARQUIVO.md:7847`, `app/escala/alimentacao.py:248`, `app/ponto/portas/celula.py:323`.

## 01/01 10:40 · sessao 260336a07ed5 · - · - · origem=Ronald (tmux)

| Linha | Saída | Motivo | Referência |
|---|---|---|---|
| O75 | FATIA DE O280 | Medidor ainda permite campos parciais; cruza medição do motor novo. | app/ponto/services/diff_frota.py:45; app/ponto/management/commands/diff_calculador.py:121 |
| O96 | FATIA DE O280, exige ! | Tetos continuam constantes; cadastro e motor exigem aval. | app/ponto/calculador/dia_e_pares.py:34; app/docs/LEIS.md:64,67 |
| O92 | FATIA DE O280 | Calculador ainda consulta previsto sem alimentação de vínculos. | app/ponto/calculador/alimentacao.py:642 |
| O92 | JA FAZ | PDF alimentado pelo espelho; cópia inline aposentada. | app/relatorios/pdf_espelho.py:241; app/escala/utils.py:2324 |
| O92 | FECHAR | Porta de exportação e ausência ainda consultam por dia; dano atual não medido. | app/folha/porta_export.py:594; app/ponto/models.py:905 |
| E4-CARGA-PARIDADE | JA FAZ | Pousada em 15/11; teste misto com mutante atualizado. | app/docs/TICKETS.md:1328; app/ponto/tests/test_e4_carga_paridade.py:148,153 |

Teto proposto de uma volta de medição para cada pendência. Construção em O280 depende da autorização vigente da obra. [app/docs/BACKLOG.md:1785; CLAUDE.md:275]

Sondas detalhadas e evidências encaminhadas ao agente principal. Nenhuma consulta em produção executada.

## 01/01 10:39 · sessao 2a1ac52480c1 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/colaboradores/tests/test_postos_no_modelo.py:59

Construção entregue na cópia, sem commit. [nao verificado]

### Decisões

| Item | Entrega | Onde |
|---|---|---|
| P-1 | H1 com total | `postos.html:22` |
| P-2 | Campos do modelo, Filtrar, Limpar e seleção imediata de empresa e situação | `postos.html:28-41` |
| P-3 | Busca persistida pelo mecanismo da casa. **Enter equivale a Filtrar.** | `postos.html:39-40` |
| P-4 | Sete colunas, medidas da casa, redimensionamento e paginação de 50 | `_postos_tabela.html:1-34`, `hasner-table.js:135-187,286-329` |
| P-5 | `rev` amarelo, SVG de GPS, raio e travessão. Ordem lexicográfica preservada pelo `data-value` | `_postos_tabela.html:18,24-29` |
| P-6 | Nome com botão, foco, reticências e abertura pelo clique da linha | `postos.html:12-15`, `_postos_tabela.html:14-19` |
| P-7 | Painel lateral e rodapé morto retirados | `postos.html:45-53`, `_postos_tabela.html:36-42` |
| P-8 | Prova com 60 postos, oito combinações de navegador, consultas e recusa de acesso | `test_postos_no_modelo.py:59-90` |

### Teto

| Arquivo | Linhas que entram |
|---|---:|
| `postos.html` | 11 |
| `_postos_tabela.html` | 14 |
| **Produto** | **25/50** |
| `test_postos_no_modelo.py` | **90/90** |

Maior linha dos três arquivos: 237 colunas. Sintaxe Python e JavaScript conferida.

### Oito mutantes para plantar

Todos atingem `PostosNoModeloTest.test_postos_no_modelo`.

| Nº | Trecho literal → troca | Asserção que deve cair |
|---|---|---|
| 1 | `<h1>` → `<span>`, com fechamento correspondente | `Título`, linha 34 |
| 2 | `class="hx-campo-filtro"` → remover da empresa | `Campos`, linha 35 |
| 3 | `type="submit"` → `type="button"` em Filtrar | `Botões`, linha 36 |
| 4 | `data-volta-campo="q"` → remover | `Busca e praça no GET`, linha 50 |
| 5 | `<td data-col="empresa">` → `<td data-col="empresa" style="font-size:12px;">` | `Linhas de 28 e letra 11`, linha 38 |
| 6 | `class="badge badge-warn"` → `class="badge badge-danger"` | `Rev e nome longo`, linha 40 |
| 7 | `<use href="#icon-pin"/>` → remover | `GPS`, linha 41 |
| 8 | `class="pos-nome"` → `class="pos-nome" onclick="abrirPainelPosto({{ p.pk }}, this.closest('tr'))"` | `Abertura única`, linha 28 |

### Provas pendentes

- RED previsto no título da BASE, `test_postos_no_modelo.py:34` — [nao verificado].
- Execução dos oito mutantes, navegador, fotos e suíte dos leitores — [nao verificado]. [nao verificado]
- Contagem de 63 consultas próprias da tela completa e 61 da parcial, excluindo os processadores de contexto da casca, codificada em `test_postos_no_modelo.py:72-76`. Total HTTP e execução das contagens — [nao verificado].
- Na modalidade mouse, empresa e situação são exercitadas por evento `change`, conforme `test_postos_no_modelo.py:32`.

**Registro para outra obra:** a busca continua sensível a acentos em `app/static/js/hasner-table.js:236-239`.

## 01/01 10:34 · sessao 08a70fc3368b · ESMERIL-V2 · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: conferir a suite prevista no aval e acertar a mensagem | onde: app/api/corpo_recebido.py:72

Nenhuma regressão demonstrada que bloqueie pelo PRINCÍPIO (`CLAUDE.md:167`).

**1. Recusa indevida de pedido inteiro**

- Com tamanho declarado correto, o corpo guardado inteiro responde `True`. Relê-lo não altera a medida (`app/api/corpo_recebido.py:44-81`).
- Cabeçalho ausente, inválido, zero ou negativo responde `None`. Espaços são aceitos pelo `int`. Corpo vazio com tamanho positivo responde `False` após leitura (`app/api/corpo_recebido.py:59-81`).
- Compressão, alteração de tamanho pelo proxy e transmissão em pedaços na produção [nao verificado]. O Caddy da cópia não apresenta transformação explícita do corpo (`Caddyfile:10`).
- Campo repetido não altera a contagem de bytes. Arquivo multipart em disco continua medido pelo fluxo quando não há `_body`. Arquivos grandes efetivamente testados [nao verificado].

**2. O cortado que passa**

- Formulário simples e JSON válido cortado, com tamanho positivo e corpo guardado menor, recebem `False` (`app/api/corpo_recebido.py:70-81`).
- JSON inválido no POST recebe `corpo_ilegivel` antes do juiz. Na porta de anexo, a exceção do parser sobe ao DRF (`app/api/views.py:1735-1752`, `app/api/views.py:3101`).
- Multipart comum conserva a comparação anterior. Multipart previamente lido por `request.body` passa de `None` para `True` ou `False`, conforme os bytes guardados (`app/api/corpo_recebido.py:70-81`).
- Sem tamanho declarado, as quatro guardas continuam deixando passar ao restante da validação (`app/api/corpo_recebido.py:59-65`).

**3. Antes da leitura**

- Continua `None` enquanto `_read_started=False`. `_body` pode conter corpo cortado, como demonstra o próprio teste (`app/api/corpo_recebido.py:67`, `app/api/tests/test_corpo_chegou_inteiro.py:130-137`).
- A biblioteca nova também atribui `_body` antes da última conferência de tamanho (`x_4_biblioteca_nova.txt:26-42`).

**4. Registros**

- Ambos registram o tamanho declarado e usam a mesma medida do juiz para os bytes entregues (`app/api/views.py:1778-1779`, `app/api/views.py:3114-3115`).
- Os eventos específicos não acontecem quando o parser falha antes da guarda. O POST possui registro próprio dessa falha (`app/api/views.py:1740-1752`).

**5. Portas web**

- Ambas leem POST e FILES, consultam o juiz e retornam antes de criar a ausência se receberem `False` (`app/ponto/views.py:2555-2570`, `app/ponto/views.py:2688-2703`).
- Formulário simples cortado que antes passava pela guarda agora recebe a mensagem de interrupção. Multipart guardado também muda. Os formulários reais usam multipart (`app/templates/ponto/lancar_ausencia.html:12`, `app/templates/ponto/submeter_ausencia.html:16`).

**6. Import**

- Sem ciclo identificado. O módulo importado não possui dependências de outros módulos. Nenhum teste encontrado usando o alvo antigo de `patch` (`app/api/corpo_recebido.py:44`, `app/api/views.py:19`).

**7. Testes e fila** [nao verificado]

- RED e os sete mutantes falharam nos testes esperados (`x_6_placar.txt:3-10`). Os 11 verdes nas duas versões foram informados pelo solicitante. Execução independente [nao verificado]. [nao verificado]
- **Fila 1.** O teste das portas verifica zero chamadas a `criar_ausencia`, mas não verifica o escritor de anexo, o banco, o tamanho declarado no registro ou a aceitação do pedido inteiro pela porta (`app/api/tests/test_corpo_chegou_inteiro.py:139-150`).

**8. Mensagem, teto e escopo**

- A correção, a medida única, os dois registros e o terceiro estado correspondem ao código (`app/api/corpo_recebido.py:44-81`).
- **Fila 2.** Ajustar “Foto e documento não mudam” para contemplar multipart guardado e as portas web. A aceitação efetiva do formulário inteiro mencionada no CASO-DE-ORIGEM [nao verificado].
- Teto conferido pelo diff fornecido, 12 linhas de produto e 25 de teste, em três arquivos autorizados (`x_1_diff.patch:1`, `x_2_construtor.md:19`). Hash, demais alterações e atos fora da cópia [nao verificado]. [nao verificado]

## 01/01 10:29 · sessao fea3ccbd23a5 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e tempo na VM | onde: app/core/juizes.py:2424

- **L-1.** Composição retirada e entrada do chamado duplicado preservada. `app/core/juizes.py:1776-1781`.
- **L-2.** Limite inscrito com motivo, nove lugares, dez chamadas e destino ESMERIL-V2. `app/core/juizes.py:2424-2438`.
- **L-3.** Regressão acrescentada em memória ao teste `test_p3_limites_do_laudo_ficam_no_passivo`. `app/core/tests/test_piramide_dos_juizes.py:120-125`.
- **L-4.** Guarda preservada. `app/core/management/commands/gerar_diagrama.py:1048-1064`.

**Contagem conferida por AST:** 221 → 220 composições, 32 → 33 limites, zero juízes novos. Registro com 15 linhas adicionadas e duas retiradas. Fora dele, produto 0, teste 6. Maior linha adicionada: 157 colunas. [nao verificado]

**RED previsto:** na base, a composição declarada faz `saldo[0]` retornar vazio. O teste exige `limite mudou de sitios` para o par específico. `app/core/tests/test_piramide_dos_juizes.py:125`.

**Dois defeitos para plantar**

1. Retirar o novo limite e recolocar em `COMPOSICOES_PIRAMIDE`:

   ```python
   (('chamado', 'por onde alguem chega a este dia (porta alcancavel, com o verbo do painel)?'),
    ('ausencia/ferias', 'o colaborador esta desligado?')),
   ```

2. Acrescentar indevidamente aos lugares aceitos do novo limite:

   ```python
   ('chamados/juizes.py::porta_alcancavel_do_dia -> colaboradores/services/desligamento.py::esta_desligado', 1),
   ```

Ambos devem derrubar `test_p3_limites_do_laudo_ficam_no_passivo`, na asserção de `app/core/tests/test_piramide_dos_juizes.py:125`. Execução [nao verificado].

**Sem prova:** RED executado, mutantes executados, suíte, bateria dos 17 defeitos e tempo na pista e na VM [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. Sintaxe e escopo conferidos estaticamente. [nao verificado]

## 01/01 10:28 · sessao 40730ab0db89 · O280 · leitura · origem=Code

TRIAGEM: segue | fila 13 | onde: app/ponto/calculador/he_diaria.py:104

**1. Fato.** A leitura acertou a mudança de `None` para 60 minutos (`x_5_medida_base.txt:1-2`, `x_6_medida_volta.txt:1-2`).

Conta à mão: real 300, teto 480−300=180, devolução 60, saldo −240, extra declarada 60. HE50=60, desconto e pendência zero. `app/ponto/calculador/intrajornada.py:28-60,94-98`, `app/ponto/calculador/he_diaria.py:112-152`.

A sonda usa as funções reais do motor novo, mas fabrica o par fechado e o cadastro. O teste Z1 usa a porta de carga real e uma terceira batida para provar o encerramento. `app/ponto/tests/test_v3_noturno_dos_julgados.py:26-64`, `app/ponto/management/commands/diff_calculador.py:81-97`, `app/ponto/tests/test_o280_bateria_da_lei.py:4577-4588`.

**2. Regra.** Os 60 minutos são devidos. O corte O146 autoriza expressamente a extra declarada nas duas pontas. O abono cobre o previsto descoberto. `app/docs/DOSSIES.md:168-187`, `app/docs/CORTES.md:782`, `app/docs/LEIS.md:123`.

O molde usa CLT, cujo art. 59 §1º estabelece adicional mínimo de 50%. O v2 computaria 300 minutos trabalhados, HE zero e desconto zero. `app/ponto/tests/test_v3_noturno_dos_julgados.py:31-32`, `app/ponto/calculador/periodo.py:164`, `app/ponto/motor_calculo_v2.py:1264-1279,3880-3900`. Pagamento efetivo [nao verificado].

**3. Vizinhos.** Às 10:50, ainda havia dúvida, pois são 70 minutos do almoço, dentro do raio de 90. Às 10:00, a BASE já respondia 60. `app/escala/regua_defesa.py:390,440-454`, `x_5_medida_base.txt:9-12`.

**4. Alcance.** A publicação dos 60 é consequência correta da volta. O F5-S trata da dúvida para desconto. O aval posterior exige recuperar a causa e o teto de 240 no dia integralmente abonado. `app/docs/CORTES.md:4990`, `x_8_aval.txt:8`, `app/ponto/calculador/pontualidade.py:114-120,166-170`.

**5. Procura de contraexemplo.**

- Folga e feriado têm tratamento próprio. HE negada preserva a declarada, e minutos depois da saída exigem trabalho efetivo nesse trecho. `app/ponto/calculador/he_diaria.py:79-139`.
- Pausa não confirmada, turno aberto e dia misto sem classificação conservam suas guardas. `app/ponto/calculador/pausa_janela.py:135-139`, `app/ponto/calculador/noturno.py:46-99`.
- Examinei também 06:40–12:00, com 60 declarados. Os 20 minutos de ponta continuam registrados, mesmo com zero HE adicional autorizável. `app/ponto/calculador/pausa_janela.py:112-130`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:54-62`.

Nenhum desses ramos demonstrou HE errada criada pela volta. Execução independente desses vizinhos [nao verificado].

**6. Mesma classe? Sim**, quanto ao bloqueio 2 anterior. Antes, a tolerância restaurada publicava noturno. Agora, a retirada da dúvida de almoço publica HE. Ambos apontam repercussão em outra rubrica. `x_2_leitura_anterior.md:33-36`, `x_1_leitura.md:20-23`.

**7. Decisão.** Segue. O número novo está correto pela regra, e a L-110 estabelece a regra como referência. Não identifiquei regressão que satisfaça o PRINCÍPIO de bloqueio. `app/docs/LEIS.md:138`, `CLAUDE.md:166-175`.

Fila 13: os dez itens anteriores, mais DOIS, TRÊS e brutos do dia misto abonado, expressamente dispensados pelo aval. `x_2_leitura_anterior.md:48-58`, `x_8_aval.txt:8`.

Hash conferido por Git, RED independente, suíte e ocorrência em produção [nao verificado]. [nao verificado]

## 01/01 10:27 · sessao 77fcd5375a3b · - · - · origem=Ronald (tmux)

Não encontrei HE monetária errada pela condição da volta nos vizinhos examinados. Folga e feriado têm ramo próprio, a declaração permanece válida quando a decisão geral é negada e as dúvidas de pausa, turno aberto e dia misto sem classificação continuam protegidas. `he_diaria.py:79-120`, `noturno.py:46-99`.

O caso 06:40–12:00, com 60 declarados, deixa 20 minutos de ponta e zero HE adicional pendente. A ponta continua registrada e `pendente_min` representa o excedente hipotético se autorizado. `pausa_janela.py:112-130`, `test_v3_he_diaria_dos_julgados.py:54-62`.

O caso 07:57–12:00 com três minutos declarados responde três minutos. Seria zero numa jornada completa tolerada, mas isso exigiria outras batidas. O juiz já encerrou o par registrado, e F5-S especifica a dúvida para desconto. Não considero isso prova de regressão. `turnos.py:1126-1128,1168-1187`, `CORTES.md:4990`, `test_v3_noturno_dos_julgados.py:102,120`.

## 01/01 10:25 · sessao b4e909f97611 · ESMERIL-V2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite nas duas imagens | onde: app/api/corpo_recebido.py:44

**Entrega:** diff na cópia autorizada, sem commit. [nao verificado]

### C-1 a C-6

- **C-1:** `bytes_recebidos` centraliza a medida, usada pelo juiz e pelos dois registros. `app/api/corpo_recebido.py:44`, `app/api/views.py:1779` e `:3115`.
- **C-2:** comparação corrigida para o corpo em cache, preservando os três estados. `app/api/corpo_recebido.py:59-81`.
- **C-3:** import no topo. `app/api/views.py:19`.
- **C-4:** documentação atualizada. `app/api/corpo_recebido.py:6` e `:28`.
- **C-5:** testes de formulário, JSON, tamanho ausente e recusa das duas portas com registro dos bytes recebidos. Multipart preservado. `app/api/tests/test_corpo_chegou_inteiro.py:72-90` e `:130-150`.
- **C-6:** escopo restrito aos três arquivos autorizados. Portas web preservadas em `app/ponto/views.py:2567` e `:2698`.

### Teto conferido

| Arquivo | Linhas que entram |
|---|---:|
| `app/api/corpo_recebido.py` | 9 |
| `app/api/views.py` | 3 |
| `app/api/tests/test_corpo_chegou_inteiro.py` | 25 |

Produto **12/12**, testes **25/25**. Maior linha nova com 133 colunas. Sintaxe Python e `git diff --check` conferidos nos três arquivos. [nao verificado]

### Quatro defeitos para plantar

| Sítio | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `corpo_recebido.py:46` | `return len(base._body) if hasattr(base, '_body') else getattr(getattr(base, '_stream', None), '_pos', None)` → `return getattr(getattr(base, '_stream', None), '_pos', None)` | `test_formulario_e_json_guardados` |
| `corpo_recebido.py:59` | `declarado = base.META.get('CONTENT_LENGTH')` → `declarado = base.META.get('CONTENT_LENGTH', bytes_recebidos(base))` | `test_formulario_e_json_guardados` |
| `views.py:1779` | `entregue=bytes_recebidos(request)` → `entregue=getattr(getattr(_base, '_stream', None), '_pos', None)` | `test_portas_recusam_e_logam_corpo_guardado` |
| `views.py:3115` | `entregue=bytes_recebidos(request)` → `entregue=getattr(getattr(_base, '_stream', None), '_pos', None)` | `test_portas_recusam_e_logam_corpo_guardado` |

### Provas pendentes

RED previsto pela leitura do código original. O teste das portas também confere que o escritor de ausência não foi chamado (`app/api/tests/test_corpo_chegou_inteiro.py:149`).

RED executado, mutantes, suites nas duas imagens e gravação efetiva do pedido inteiro **[nao verificado]**. Certificação reservada ao Code e ao verificador.

**Perguntas de lei:** 0.

## 01/01 10:25 · sessao f6fbf2bcd4d9 · - · - · origem=Ronald (tmux)

- A sonda usa as mesmas funções de pontualidade, intrajornada e HE que o comando de comparação, mas fabrica pares, identidade e cadastro, sem passar pelo juiz real. `app/ponto/tests/test_v3_noturno_dos_julgados.py:26-64`, `app/ponto/management/commands/diff_calculador.py:81-97`.
- A terceira batida é necessária para demonstrar encerramento de um turno cuja última saída foi reconhecida como pausa. O teste Z1 fornece essa batida no dia seguinte. `app/ponto/turnos.py:1126-1129,1160-1187`, `app/ponto/tests/test_o280_bateria_da_lei.py:4577-4588`.
- Na sonda 07–12, real 300, teto 180, devolução 60, saldo −240, declarada 60, HE50 60 e pendência zero. `app/ponto/calculador/intrajornada.py:28-60,94-97`, `app/ponto/calculador/pontualidade.py:147-170`, `app/ponto/calculador/he_diaria.py:112-152`.
- 10:50 está a 70min do almoço, portanto dentro do raio de 90min. BASE indeterminada. 10:00 está a 120min, portanto fora do raio e BASE já dava 60. `app/escala/regua_defesa.py:390,440-454`, `x_5_medida_base.txt:9-12`.
- O F5-S determina dúvida quanto à saída e decisão do DP para desconto. A suspensão da HE declarada não está expressa nesse corte. `app/docs/CORTES.md:4990`.
- Mesma classe quanto ao mecanismo alegado: a pontualidade restaurada afeta outra rubrica. `x_1_leitura.md:20-23`, `x_2_leitura_anterior.md:33-36`. A violação da regra precisa ser demonstrada individualmente. `CLAUDE.md:166-171,221-225`.

## 01/01 10:24 · sessao 5e4fddfe3726 · - · - · origem=Ronald (tmux)

- Pela regra, 60 minutos são HE autorizados pela escala. O corte O146 manda pagar a extra efetivamente trabalhada nas duas pontas, mesmo sem `DecisaoHE` (`app/docs/DOSSIES.md:168-187`). O abono integral elimina o desconto (`app/docs/LEIS.md:123`, `app/ponto/motor_calculo_v2.py:1264-1279`).
- A sonda usa CLT (`app/ponto/tests/test_v3_noturno_dos_julgados.py:31-32`). O adicional mínimo de 50% tem fundamento no art. 59, §1º (`app/ponto/calculador/periodo.py:164`).
- O v2, para par fechado, calcula 300 minutos trabalhados contra 480 previstos, HE zero e desconto zero. Isso vale tanto no motor comercial (`app/ponto/motor_calculo_v2.py:3880-3900`) como no motor correspondente à base padrão do molde (`app/escala/models.py:228-232`, `app/ponto/motor_calculo_v2.py:3324-3343`).
- Pagamento efetivo em produção [nao verificado].

## 01/01 10:24 · sessao dfefcb4d33cd · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: guardar a fatia 10 com AVISO | onde: app/ponto/calculador/lavratura_dia.py:83

**1. Contas à mão, em minutos, BASE → volta.**

- 16:59:57 — trabalho 479,95, tolerado 0,05, resto +1,13659e-14 → zero. Furo verdadeiro → falso. `app/ponto/calculador/lavratura_dia.py:89-102`.
- 17:00:03 — trabalho 480,05, tolerado −0,05, resto −1,13659e-14 → zero. Excedente indevido eliminado. `app/ponto/calculador/lavratura_dia.py:89-102`.
- Entrada 08:00:07 — trabalho 479,883333, tolerado 7/60, resto +7,58e-15 → zero. `app/ponto/calculador/lavratura_dia.py:89-102`.
- Quatro marcas 08:00:02, 12:00:04, 13:00:03, 16:59:55 — trabalho bruto 479,9, financeiro 479,95, resto +2,27e-14 → zero. `app/ponto/calculador/noturno.py:142-144`; `app/ponto/calculador/lavratura_dia.py:93-98`.
- Noturno 21:00, 01:00, 02:00, 06:00:07, previsto 480 — trabalho 480,116667, tolerado −7/60, resto −7,58e-15 → zero. `app/ponto/calculador/lavratura_dia.py:89-102`.
- Entrada 08:06:03, crédito de seis minutos — trabalho 473,95, abono 6, atraso 0,05, resto +1,15e-14 → zero. `app/ponto/calculador/lavratura_dia.py:86-99`.
- Execução integral dos quatro casos próprios [nao verificado].

**2. Corte.**

- 1 s, 0,99999999999909 s por ruído e 2 s passam. 0,999 s é zerado. O arredondamento desloca teoricamente o limite em meio nanossegundo. `app/ponto/calculador/lavratura_dia.py:97`.
- O número publicado em `descoberto` muda quando o resto positivo é zerado. `tolerado` permanece igual. A identidade pode perder até quase um segundo. `app/ponto/calculador/lavratura_dia.py:94-107`.
- Nenhuma alteração entre dias identificada no laço. Igualdade de todos os demais dias [nao verificado]. `app/ponto/calculador/lavratura_dia.py:45-48`.

**3. Dúvida preservada.**

- Resto `None` conserva descoberto indeterminado e impede causa de excedente. Sem decisão, o furo depende do previsto, encerramento e isenção. Com decisão ou motivo de não encerramento, fica falso. `app/ponto/calculador/lavratura_dia.py:95-102`.

**4. BLOQUEIA — outra porta para o mesmo erro numérico.**

- Cadastro com três trechos, 08:00–08:43, 09:13–10:52 e 11:52–17:30. Saídas reais 08:43:25, 10:51:52 e 17:29:43, entradas exatas. São 480 minutos matemáticos. `app/ponto/calculador/noturno.py:15-16`.
- A soma em ponto flutuante dá 479,99999999999994. Saldo +5,68e-14. `app/ponto/calculador/lavratura_dia.py:60`.
- Às 17:29:44, com motivo `relogio`, descoberto fica indeterminado pelo saldo ruidoso. Furo falso. `app/ponto/turnos.py:2225`; `app/ponto/calculador/lavratura_dia.py:99-102`.
- Após 17:30, com justificativa pendente e HE recusada, o mesmo saldo torna as pontas indeterminadas. O resto é zerado, mas o furo continua verdadeiro. Contraexemplo aritmético em ramo existente na BASE. `app/ponto/calculador/lavratura_dia.py:83-102`; `app/ponto/calculador/pontualidade.py:53-56`.
- A execução desse cenário completo [nao verificado].

**5. B11, gabaritos e placar.**

- B11 preserva previsto 480, trabalho e realizado 470, abono, falta, pontas, descoberto, crédito e extra zero, tolerado 10, furo falso e identidade 480. `app/ponto/tests/test_v3_lavratura_dia.py:126-144`.
- Segundo cadastro restaurado. Crédito do dia seguinte conferido em zero. O mutante entrega 10 e cai no teste correspondente, conforme placar. `app/ponto/tests/test_v3_lavratura_dia.py:136-145`; `x_6_placar.txt:34`.
- B01–B10, 1b, 1c, S1, casos 2–7, B12–B20 conservam suas conferências pelo diff fornecido. Nenhuma retirada adicional identificada. `x_1_volta.patch:22-72`.
- Cinco curas verdes e 30 mutantes capturados, todos com `certo=sim`. `x_6_placar.txt:1-35`.

**6. Teto e Proibido.**

- Acréscimos 7/8 de produto e 15/15 de teste. Nenhum proibido identificado nos patches. Chamada produtiva exclusiva do comando de comparação. `x_1_volta.patch:1-72`; `app/ponto/management/commands/diff_calculador.py:93-101`.

**Fila (8)**

- Dúvida indevida por saldo ruidoso durante o dia em curso. `app/ponto/calculador/lavratura_dia.py:99`.
- Convergência dos leitores na fatia 13. `app/docs/CORTES.md:3928` [nao verificado].
- Retratação retroativa. `app/ponto/turnos.py:3150-3157` [nao verificado].
- Consolidação perde multiplicidade das causas. `app/ponto/calculador/lavratura_dia.py:31-35`.
- Teste do comando sem conferir publicação e argumentos posicionais. `app/ponto/tests/test_v3_lavratura_dia.py:38-41`.
- RED na BASE exata, lint e suíte integral [nao verificado]. [nao verificado]
- Hash e contagem independente da fatia inteira [nao verificado].
- Igualdade financeira e desempenho [nao verificado].

## 01/01 10:22 · sessao 2216a3070b46 · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/ponto/calculador/pontualidade.py:114

**Z-1.** Troca de x_1 aplicada literalmente. Os hashes dos dois arquivos resultantes coincidem com os do patch ensaiado. Sintaxe e `git diff --check` conferidos. (`pontualidade.py:114`, `test_o280_bateria_da_lei.py:4577`) [nao verificado]

**Conta à mão — 04/01/2027, comp. 01/2027**

- Previsto: 540 − 60 = 480 minutos.
- Trabalhado: 240 minutos.
- Teto: 480 − 240 = **240 minutos**.
- Desconto: zero. Causa única: `ausência integral`.

O abono parcial de 60 minutos conserva a dúvida da saída para almoço. (`pontualidade.py:114-119,166-170`, `test_o280_bateria_da_lei.py:4584-4589`)

**Z-2. Quatro vizinhos conferidos à mão**

| Caso | BASE | Troca | No ar (`366072e09f`) |
|---|---|---|---|
| Abonado com turno aberto | Zero, teto `None`, causas da abertura¹ | Zero, teto `None`, causas da abertura | Igual à troca |
| Abonado 08:00–12:06, com entrada posterior | Zero, teto `None`, duas causas | Zero, teto 234, causa integral | Igual à troca |
| Folga abonada com par fechado válido | Zero, teto zero, causa integral | Igual | Igual |
| Sem abono, 08:00–12:00, com entrada posterior | Desconto e teto `None`, dúvida do almoço | Igual | Desconto e teto 240, causa `None` |

¹ Quando também existe par fechado junto ao marco do almoço, sem descanso julgado, a BASE acrescenta a dúvida do almoço. A troca elimina essa causa adicional e preserva as pendências da abertura.

Fontes: `pontualidade.py:97-119,136-138,166-170`, `turnos.py:1166-1185`, `366072e09f:app/ponto/calculador/pontualidade.py:99-117,145-151`.

**Teto**

| Categoria | Usado | Limite |
|---|---:|---:|
| Produto | 1 | 6 |
| Teste | 15 | 15 | [nao verificado]

`pontualidade.py:114`, `test_o280_bateria_da_lei.py:4576-4590`.

**RED e mutante.** Retirar exclusivamente `base is pendente and` da linha 114 restaura a BASE. O teste `test_Z1_abono_integral_saida_no_almoco` deve cair no atestado integral pelo teto `None` e pela causa adicional, diante do gabarito de 240 minutos e causa única. (`test_o280_bateria_da_lei.py:4589`) [nao verificado]

LEI-AKITA: origem=app/ponto/calculador/pontualidade.py:114, testemunha=pares, ausências e cadastro julgados, RED=test_Z1_abono_integral_saida_no_almoco, quem-mais-le=diff_calculador.py:90, juizes novos=0, padrao=Single Source of Truth.

**Sem prova executada:** RED, mutantes, bateria, suíte, equivalência dos demais campos e impacto em produção [nao verificado]. A certificação cabe à sessão e ao opus verificador. [nao verificado]

## 01/01 10:20 · sessao c6adecb3cf36 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 13 | proximo: guardar a fatia 8 com AVISO | onde: app/ponto/calculador/he_diaria.py:104

**1. Caso do aval e vizinhos**

Considerando o par fechado e sem outra pendência:

- BASE: previsto 480, real 240, desconto zero, duas causas e teto `None`. `x_1_volta.patch:9`
- Volta e ar: 480 − 240 = **240 de teto**, desconto zero, causa `ausência integral`. Conforme. `app/ponto/calculador/pontualidade.py:166-170`, `x_7_no_ar.txt:36-38`
- Saída 12:06: BASE sem teto; volta e ar com teto 234. Se houver pausa não confirmada pela ata, os três conservam teto indeterminado. `app/ponto/calculador/pausa_janela.py:135-139`, `app/ponto/calculador/pontualidade.py:114-120`
- Turno aberto: os três conservam desconto zero, teto indeterminado e causa de abertura. `app/ponto/calculador/pontualidade.py:103-120`, `x_7_no_ar.txt:25-35`
- Pausa por duração, escala 08–17 sem marcos internos, real 240: os três dão teto 300 e desconto zero. `app/escala/utils.py:2465-2517`, `app/ponto/calculador/pontualidade.py:166-170`
- Folga abonada com par fechado: os três dão desconto e teto zero, causa `ausência integral`. `app/ponto/calculador/pontualidade.py:137-139`, `x_7_no_ar.txt:36-38`

**2. Sem abono inteiro**

- Par fechado 08–12: permanece a dúvida de saída para almoço. Atestado parcial, declaração de 60 minutos e crédito solto preservam essa dúvida. `app/ponto/calculador/pontualidade.py:31-39,97,114-120`, `app/ponto/turnos.py:2807-2823,2946-2958`

**3. BLOQUEIO — outro dia passa a responder HE**

- Contraexemplo por leitura: escala 08–17, pausa 12–13 indenizável, abono inteiro, par fechado 07–12, HE autorizada e 60 minutos declarados antes da entrada. Cenário compatível com o molde de teste. `app/ponto/tests/test_v3_noturno_dos_julgados.py:26-59`
- BASE: tolerância `None`, HE indeterminada. A causa do almoço é consumida diretamente pela HE. `x_1_volta.patch:9`, `app/ponto/calculador/he_diaria.py:104-105`
- Volta: real 300, teto 180, tolerância falsa, devolução 60, extra declarada 60. **HE50 passa de `None` para 60 minutos**, fora do acerto autorizado. `app/ponto/calculador/pontualidade.py:147-170`, `app/ponto/calculador/intrajornada.py:28-60,94-98`, `app/ponto/calculador/he_diaria.py:112-152`
- A dúvida de almoço, portanto, tinha outro consumidor. Execução independente e ocorrência em produção [nao verificado].

**4. Alcance da condição e W-3**

- `base is pendente` preserva integralmente o caminho dos dias sem abono inteiro. `app/ponto/calculador/pontualidade.py:95-120`
- Cadastro indeterminado e turno aberto conservam suas causas e teto `None`, como no ar, considerando as mesmas pendências. `app/ponto/calculador/pontualidade.py:103-120`, `x_7_no_ar.txt:25-35`
- As três guardas W-3 permanecem na BASE e na volta. Desconto zero, teto indeterminado e causa correspondente. A causa adicional do almoço pode desaparecer quando coincidia com outra guarda. `app/ponto/calculador/pontualidade.py:117-146`, `x_1_volta.patch:5-13`

**5. Testes, teto e Proibido** [nao verificado]

- Z1 usa células, batidas, cadastro e carga de ausências reais do teste. O gabarito de 240 deriva da regra do teto. `app/ponto/tests/test_o280_bateria_da_lei.py:4577-4588`
- A terceira batida prova o encerramento. Sem batida posterior, o juiz conserva o turno aberto deliberadamente. BASE, volta e ar dão real e desconto zero, teto `None` e causas de abertura com ausência integral. `app/ponto/turnos.py:1126-1129,1160-1187`, `app/ponto/calculador/dia_e_pares.py:55-64`
- Placar fornecido: quatro curas verdes, 34 defeitos pegos, inclusive Z1, Z3 e Z4. `x_6_placar.txt:1-38`
- Teto cumprido: uma linha de produto substituída e 15 linhas de teste acrescentadas. `x_1_volta.patch:5-39` [nao verificado]
- A porta continua no comando de comparação. O patch fornecido respeita o Proibido quanto ao v2 e às fatias posteriores. `app/ponto/management/commands/diff_calculador.py:90-100`, `x_1_volta.patch:1-39`
- Hash, RED anterior, reexecução dos testes e competência gravada [nao verificado]. [nao verificado]

**Fila:** dez itens anteriores, mais DOIS, TRÊS e brutos do dia misto abonado, conforme o aval. `x_4_leitura_que_guardou.md:1`, `x_3_aval.txt:8`

## 01/01 10:20 · sessao 7cd375aaff12 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 8 | proximo: leitura final no rito do aval | onde: app/templates/core/_drawer_generico.html:215

**1. Teclado**

- Com a foto aberta, a gaveta inteira fica `inert`, inclusive Aprovar, Rejeitar e X. Isso vale mesmo se o foco estiver fora da foto. `_drawer_generico.html:215-216`.
- Tab e Shift+Tab, partindo da foto ou do link, levam sempre a Abrir em aba. Enter na foto não tem ação própria. Espaço e setas conservam o comportamento normal do navegador. `_drawer_generico.html:74-86`.
- Enter no link abre outra aba. O foco esperado ao voltar é o próprio link. A volta real entre abas está [nao verificado]. `_drawer_generico.html:82`.
- O restante da página continua acessível ao teclado se receber foco. A gaveta permanece protegida. `_drawer_generico.html:86,215`.

**2. Saída**

- Esc fecha primeiro a foto. O clique no fundo também fecha. Ambos liberam imediatamente a gaveta aberta e tentam devolver o foco à origem. `_drawer_generico.html:85,96,117`.
- Uma segunda chamada substitui a foto e sobrescreve a origem do foco. Perde-se a primeira origem. Não encontrei caminho normal para essa chamada enquanto a gaveta estiver inerte. `_drawer_generico.html:89-92`, `painel_ausencia.html:262`.
- Se a gaveta fechar durante a foto, continua inerte depois. Se a origem tiver sido removida, fechar a foto continua funcionando, mas falta destino alternativo para o foco. `_drawer_generico.html:96-103,215`.

**3. Outros usuários da foto**

- O único chamador de produto encontrado é o Histórico da ausência. Folha e ficha do colaborador chegam ao mesmo painel. `painel_ausencia.html:262`, `_retrato_o_que_fazer.html:78`, `painel_colaborador.html:26`.
- PDF e HEIC conservam suas portas próprias. `painel_ausencia.html:250-260`.

**4. Abertura e Supervisores**

- A liberação agora acontece na própria chamada, antes do GET. Trocar conteúdo conserva a regra, e respostas aposentadas são descartadas. `_drawer_generico.html:18-38`.
- Supervisores consegue focar o título imediatamente. Na resposta com erro, a mensagem vermelha aparece. `_supervisores_script.html:583-585`, `_drawer_generico.html:56-58`.
- As três portas diretas de mapa continuam acompanhadas pelo observador. `geo-colab-map.js:37`, `fio_colaborador.html:314`, `painel_gestao.html:555`, `_drawer_generico.html:219`.

**5. Sem moldura**

- A função exige os elementos da moldura. Se o JavaScript sobreviver à remoção deles, quebra. As duas cascas incluem função e elementos juntos. Não encontrei tela normal que use a foto sem eles. `_drawer_generico.html:3-11,213-219`, `base.html:406`, `base_app.html:154`.

**6. Provas**

- Teclas e mouse reais pelo DevTools. A prova exige foco, zero POST e registros iguais, nas duas cascas. `test_smoke_supervisao_campo.py:148-152`, `test_smoke_gaveta_ausencia.py:44-81,175-190`.
- Supervisores tem teste próprio com mouse e teclado, que verifica o foco após a resposta. A prova nova do foco imediato usa Ausências. `test_smoke_supervisao_campo.py:802-862`, `test_smoke_gaveta_ausencia.py:79-81`. [nao verificado]
- O dublê do calendário continua permitindo conferir os três argumentos, o processamento e a abertura do espelho somente no retorno correspondente. Conserva a asserção antiga. `test_volta_calendario_drawer.py:22-31,57-76`.
- Os 30 defeitos plantados foram pegos. Todas as curas apresentadas estão verdes, com uma omissão de teste nas telas da casa. `x_6_placar.txt:1-49`. [nao verificado]

**7. Teto e Proibido**

- Produto 6/6. Teste 19 linhas no smoke mais 1 no dublê, total 20/20. `_drawer_generico.html:22,74,86,92,96,215`, `test_smoke_gaveta_ausencia.py:15,46-50,69-81,178-179`, `test_volta_calendario_drawer.py:31`. [nao verificado]
- A volta fornecida restringe-se aos pontos autorizados. Sem mudanças no motor, competência entregue, fatias 11/12 ou imagem, pelo patch fornecido. `x_1_volta.patch:1-91`.
- Histórico de voltas, gravações pelo chat e atos em produção [nao verificado]. Nenhum nome ou CPF real reproduzido neste parecer.

**Fila (8)**

1. Foco na mensagem de erro de Supervisores, aceito. `x_3_aval.txt:5`.
2. Retorno à linha externa ao fechar ausência aberta pela ficha. `_drawer_generico.html:16,106-109`.
3. Segunda foto e origem removida, sem caminho normal demonstrado. `_drawer_generico.html:92-96`.
4. Testar retorno real da outra aba, Espaço, setas e foco externo. `test_smoke_gaveta_ausencia.py:74-78`.
5. Proteção para a hipótese de moldura ausente. `_drawer_generico.html:214-216`.
6. Navegadores da portaria, leitor de tela e mapas sem simulador [nao verificado].
7. Esc com confirmação simultânea ou ouvintes duplicados pelo histórico HTMX [nao verificado].
8. Ordem cronológica do RED e suíte sobre a árvore final com o dublê [nao verificado]. `x_6_placar.txt:36-49`. [nao verificado]

## 01/01 10:20 · sessao c2ead73172d9 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar a suíte | onde: app/colaboradores/tests/test_volta_calendario_drawer.py:31

Diff idêntico ao x_1 anexado.

- `app/colaboradores/tests/test_volta_calendario_drawer.py:31` — adicionado o dublê de `sincronizarTecladoDrawer`.
- `app/ponto/tests/test_smoke_gaveta_ausencia.py:76–77` — três linhas condensadas em duas, preservando todas as conferências e sua ordem.

Somente esses dois testes foram alterados. Nenhuma linha de produto, nenhum teste novo e nenhum commit. [nao verificado]

**Sem prova:** execução dos testes, suíte e RED [nao verificado]. [nao verificado]

## 01/01 10:19 · sessao 22f911178b98 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: construtor Codex, RED primeiro, na vez do aval | onde: app/templates/colaboradores/detalhe.html:7

O aval foi lido no anexo fornecido. Cópia avulsa de `x_1_aval.txt` [nao verificado]. Nenhuma construção executada.
Nas referências abaixo, `detalhe.html` é `app/templates/colaboradores/detalhe.html`, e `CSS` é `app/static/css/hasner-ponto.css`.

### a) O título

- Usar `h1` sem classe especial e `p` abaixo, conservando matrícula, empresa, posto e escala. O modelo está em `CSS:298-301`, `app/templates/colaboradores/lista.html:35` e `app/templates/core/_gestao_campo_pessoa.html:3-4`.
- As atuais `hx-page-header`, `hx-page-title` e `hx-page-subtitle` pertencem ao CSS legado. As duas cascas carregam `hasner-ponto.css`. `app/static/css/hasner-ui.css:410-425`, `app/templates/base.html:17`, `app/templates/base_app.html:17`.
- Voltar mantém o tag `voltar`, origem recebida e fallback `core:painel_operacional`. O include omite o link quando há `app` na query. `detalhe.html:9`, `app/templates/core/_voltar.html:6-11`. A prova exige um único Voltar e retorno exato à origem. `app/core/tests/test_setas_voltar_origem.py:262-292`.

### b) Os números

N = existe `score_360`. F = existe `fechamento_360`. As novas cores seguem o item (2b) do anexo.

| Nome atual | Variável | Aparece | Cor atual | Quadro/cor nova | Fonte |
|---|---|---|---|---|---|
| batidas | `total_batidas` | Sempre | #374151 | Batidas/cinza | detalhe.html:17 |
| com GPS | `total_geo` | Sempre | #166534 | Batidas/verde | detalhe.html:18 | [nao verificado]
| fora do posto | `total_ponto_fora` | > 0 | #991b1b | Batidas/vermelho | detalhe.html:19 |
| sem GPS | `total_sem_gps` | > 0 | #c2410c | Batidas/amarelo | detalhe.html:20 |
| Score total | `score_360.score_total` | N | #1a3a6b | Nota/azul | detalhe.html:29-30 |
| Assiduidade | `score_360.score_assiduidade` | N | #16a34a | Nota/azul | detalhe.html:33-34 |
| Pontualidade | `score_360.score_pontualidade` | N | #0078d4 | Nota/azul | detalhe.html:37-38 |
| Escala | `score_360.score_escala` | N | #d97706 | Nota/azul | detalhe.html:41-42 |
| Incidentes | `score_360.score_incidentes` | N | #7c3aed | Nota/azul | detalhe.html:45-46 |
| HE no mês | `fechamento_360.horas_extras` | N e F | #dc2626 | Mês/azul | detalhe.html:50-51 |
| Inconsistências | `fechamento_360.inconsistencias` | N e F | #dc2626 | Mês/vermelho se > 0, senão azul | detalhe.html:54-55 |
| DSR perdido | `fechamento_360.semanas_dsr_perdido` | N e F | #d97706 | Mês/amarelo se > 0, senão azul | detalhe.html:58-59 |

- Sem nota, desaparecem Nota, Mês e Ausências recentes, mesmo havendo fechamento e ausências. Sem fechamento, desaparece somente Mês. `detalhe.html:26-82`.
- Preservar `floatformat:1` seguido de `h` na HE. Os totais vêm das batidas apuráveis e dos alertas vigentes, enquanto o mapa mostra marcações cruas. `detalhe.html:50`, `app/colaboradores/services/detalhe.py:15-69`.
- Montar `quadros=[{'titulo': ..., 'itens': [{'rotulo': ..., 'numero': ..., 'cor': ...}]}]` com os valores já carregados. Incluir `core/_barra_gestao.html` com `barra_quebra=True`. `app/templates/core/_barra_gestao.html:12-33,64-73`.
- Sem `href`, `attrs`, `atalho` e `pilula_link`, cada número sai como `span.hx-stat.hx-stat-fx`. A mão vem de `cursor:pointer` inline no partial. O movimento vem de `CSS:576-578`.
- Solução local em `#ficha-numeros .hx-stat-fx`: `cursor:default!important`, `transition:none`, `transform:none`, `box-shadow:none`. A especificidade do ID vence os estados de hover e active. `app/templates/core/_barra_gestao.html:69`, `CSS:576-578`.

### c) Os seis quadros

Usar `hx-card` e `h2.hx-card-title`, como em `app/templates/core/config/_contas_setores_atividades.html:2-4`. A medida efetiva vem das regras `hx-card` e `h2` em `CSS:299,413-420`.

| Quadro | Linhas atuais | Preservar |
|---|---|---|
| Ausências recentes | detalhe.html:63-82 | Condição, mês atual, data, tipo e ordem |
| Localização das batidas | detalhe.html:92-106 | Quantidade, período, mapa e estado vazio |
| Pautas | detalhe.html:108-126 | `data-pautas-do-colab`, estados, texto, data, rolagem 160px |
| Alertas de localização | detalhe.html:128-151 | Tipos, data, coordenadas, link Ver, rolagem 110px |
| Batidas com GPS | detalhe.html:153-197 | Cinco colunas, ordem, período, foto, link GPS, rolagem 240px |
| Calendário de Ponto | detalhe.html:201-218 | Subtítulo, área de carregamento, calendário e ações internas |

- Nas duas tabelas usar exclusivamente `hx-table-modelo`: letra 11, linha 28px, cabeçalho fixo de letra 10, sem mão ou realce de ordenação. `CSS:432-477`.
- `hx-table` acionaria JavaScript de ordenação, redimensionamento, preferências, busca quando presente e paginação quando configurada. A inicialização seleciona `.hx-table`. `app/static/js/hasner-table.js:63-245,281-367`.

### d) O período e os ícones

- Ver envia GET `de` e `ate` para `/colaboradores/<cid>/detalhe/`. Limpar é `href="?"`, visível quando algum campo está preenchido. Preservar ambos os comportamentos. `detalhe.html:157-163`, `app/colaboradores/urls.py:33`.
- Usar `hx-campo-filtro` nos campos, `hx-btn hx-btn-primary` em Ver e `hx-btn` em Limpar. Permitir quebra da linha dos controles. `CSS:342-395`.
- Sem período válido vêm as últimas 50 marcações com coordenadas completas. Com período, vale o intervalo solicitado, limitado a 366 dias quando ambas as datas existem. `app/colaboradores/services/detalhe.py:15-43`.
- Cinco emojis: 🎯 das batidas vira chave `historico` da barra, 📍 com GPS vira `gestao_campo`, 🔴 fora do posto vira `aviso`. Os 📍 do mapa vazio e link GPS viram `#icon-pin`. `detalhe.html:17-19,102,188`, `app/templates/core/_icone_barra.html:8`, `app/templates/includes/icons.html:42`.

### e) Editar e Vincular

- Gaveta usa `/colaboradores/<cid>/editar/` e `/colaboradores/vincular/?q=<nome>`. `irComRetorno` acrescenta `next` com caminho e query da página que abriu a gaveta. `app/templates/colaboradores/partials/painel_colaborador.html:154-176`, `app/templates/core/_drawer_generico.html:103-107`.
- Na ficha, os dois links `hx-btn` voltam à própria ficha com `de`, `ate` e origem anterior. Usar `{% next_para 'colaboradores:editar_colaborador' colaborador.pk %}` e `{% next_para 'colaboradores:vincular' q=colaborador.nome %}`. `app/core/templatetags/nav_extras.py:60-107`.
- `detalhe_colaborador` já chama `tem_acao(request.user,'ver_cadastro')`. Acrescentar `pode_editar_cadastro=tem_acao(request.user,'editar_cadastro')` no contexto e condicionar os dois links. `app/colaboradores/views.py:557-568`.
- `tem_acao` consulta `get_all_permissions()`. A primeira verificação já carrega as permissões do usuário e a segunda aproveita o cache. O menu Vincular usa `is_staff`. `app/colaboradores/mixins.py:348-366`, `app/escala/tests/test_horarios_por_dia.py:273-278`, `app/templates/base.html:126,152-160`.
- Custo adicional esperado de zero consultas, execução [nao verificado]. Ambos os destinos já exigem login e `editar_cadastro`, com redirecionamento ao dashboard se negado. `app/colaboradores/views.py:93-97,1503-1508`.

### f) Mapa e calendário

- Preservar `#mapa` com 130px, estado vazio de 120px, `pontos_mapa_json`, `ensureGmaps`, marcadores, popup e resize aos 300ms. `detalhe.html:98-105,222-253`, `app/static/js/geo-colab-map.js:109`.
- Preservar literalmente `#calendario-container` e seu padding 14px. O evento load pede `/calendario/` por HTMX, levando os parâmetros de calendário reconhecidos. `detalhe.html:207-217`, `app/templates/core/_drawer_generico.html:157-164`.
- Setas e períodos fazem swap na própria raiz `data-calendario-raiz`. Os cliques de localização dependem de `#geo-modal` e `#geo-modal-body`. `app/templates/colaboradores/calendario_partial.html:42-78`, `app/templates/colaboradores/partials/_calendario_grade.html:85-90`.
- Manter largura `hx-view-lg`, grid `420px 1fr` e pai direto do calendário com overflow hidden. Testar recorte provocado pelo novo `backdrop-filter` do card, altura do mapa, sete colunas e rolagem até o último dia. `CSS:293,413-420`, `detalhe.html:87,202`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:278-286`.

### g) Quem lê e quem prova

Entradas e retornos passam pela gaveta, Inteligência, Escala, Holerite, Chamados e Folha. `app/templates/colaboradores/partials/painel_colaborador.html:147`, `app/templates/inteligencia/index.html:62`, `app/templates/escala/_quem_usa.html:12`, `app/templates/holerite/_celula_lista.html:151`, `app/chamados/views_cobrar.py:435`, `app/templates/folha/_retrato_o_que_fazer.html:72`.

| Prova | O que cobra e tratamento |
|---|---|
| app/colaboradores/tests/test_detalhe_caracterizacao.py:37-100 | Números, filtros, mapa, contexto e direito. Preservar |
| app/colaboradores/tests/test_detalhe_total_apuravel.py:48-58 | Totais apuráveis e mapa cru. Preservar |
| app/colaboradores/tests/test_detalhe_360_competencia.py:51-62 | Fechamento pela competência. Preservar |
| app/colaboradores/tests/test_detalhe_meia_coordenada.py:35-40 | Coordenada incompleta. Preservar |
| app/colaboradores/tests/test_detalhe_mapa_localtime.py:42-51 | Horário do mapa. Preservar |
| app/colaboradores/tests/test_guarda_views_smoke.py:40-41 | Rota. Preservar |
| app/pautas/tests/test_pauta_do_dia.py:47-63 | Pautas e marcador HTML. Preservar |
| app/core/tests/test_selo_performance.py:158,426-430 | Teto de 29 consultas. Preservar |
| app/chamados/tests/test_pergunta_chegou_e_viu.py:178-185 | GET sem gravação. Preservar |
| app/colaboradores/tests/test_volta_calendario_chamado.py:89-116 | Retorno e competência. Preservar |
| app/colaboradores/tests/test_calendario_sete_colunas.py:138-181 | Chromium, geometria e rolagem. Preservar |
| app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:171-185,442-481 | Chromium, chips e casca literal. Preservar |
| app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:754-799 | Clique real do calendário. Preservar |
| app/escala/tests/test_o122_etapa4_quem_usa.py:81-100 | Direito de acessar a ficha. Preservar |
| app/ponto/tests/test_o10d_troca_no_navegador.py:232-259 | Clique real de troca e desfazer. Preservar |
| app/ponto/tests/test_contract_no_batida_date.py:198-200 | Filtro civil do GPS. Preservar |
| app/folha/tests/test_vigia_retido_calado.py:105 | Ficha como destino. Preservar |

As duas provas do calendário costuram HTML pelo container literal. Mantendo-o, evitam-se ajustes. O desenho proposto toca somente `colaboradores`, portanto dispensa leitura final Opus por caminho. Se editar qualquer teste de `ponto` ou `folha`, exige APROVA-DIFF conforme anexo. [nao verificado]

### h) Leis e estilos

- L1, contador fiel ao universo. L2, mesmo direito da ação. L4, botão que age. L6, filtro comum. L10, SVG. L12 e L13, medidas e autorização da aparência. `app/docs/LEIS-UI.md:12-54,68-75,121-137,203-227`.
- Medidas do modelo em `app/docs/CORTES.md:4567-4577`. Testemunha sem recálculo, RED e escopo literal em `CLAUDE.md:14-34`. Prova das duas cascas em `.claude/skills/front-ui/SKILL.md:14-17`.
- Contagem confirmada de 110 `style=`: cabeçalho 7, cartões 25, ausências 9, grid 2, mapa 9, pautas 9, alertas 14, GPS 28, calendário 7. Dos 16 de mapa/calendário, oito pertencem aos miolos. `detalhe.html:7-253`.
- Alvo de retirada de 87 estilos antigos, preservando 23 ligados principalmente a geometria, rolagem, foto e miolos. Contagem final [nao verificado].

### i) RED para o construtor

- Quatro combinações nota × fechamento, incluindo fechamento existente sem nota. Fixar 01/01/2027 e uma ausência no mês. Usar cinco notas distintas, HE 1,5h, inconsistências 2 e DSR 3. Conferir valores, cores e desaparecimentos. `app/inteligencia/models.py:5-19`, `app/colaboradores/services/detalhe.py:99-117`.
- Repetir com zeros. Batidas e com GPS permanecem, alertas zerados somem, inconsistências e DSR zerados ficam azuis. Duas contas comuns com `ver_cadastro`, somente uma com `editar_cadastro`. Conferir botões, retorno, recusa direta e consultas. `detalhe.html:17-82`, `app/colaboradores/views.py:557-568`.
- Molde exato de navegador em `app/colaboradores/tests/test_lista_no_modelo.py:13-22,72-87`. Duas cascas × 1920×950 e 1366×650 × mouse e teclado. Simular a segunda casca somente no teste, pois a ficha estende `base.html` literalmente. `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:442-481`.
- Conferir Ver, Limpar, links, mapa com altura positiva, calendário clicável, sete colunas, rolagem e números estáticos. Fotos de antes/depois no caminho do aval.

### j) Conta e dez defeitos

Estimativa de linhas entrantes, ainda sem diff [nao verificado].

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| app/templates/colaboradores/detalhe.html | 88 | |
| app/colaboradores/services/detalhe.py | 28 | |
| app/colaboradores/views.py | 5 | |
| app/colaboradores/tests/test_detalhe_caracterizacao.py | | 35 |
| app/colaboradores/tests/test_ficha_no_modelo.py (novo) | | 90 |
| Total | **121/130** | **125/130** |

Dez mutantes propostos e respectivas provas:

1. Trocar total por GPS → matriz de números. `detalhe.html:17-18`.
2. Esconder batidas zero → matriz de zeros. `detalhe.html:17`.
3. Mostrar alerta zero → matriz de zeros. `detalhe.html:19-20`.
4. Mostrar Mês sem Nota → matriz nota × fechamento. `detalhe.html:26,48`.
5. Mostrar ausência sem nota → mesma matriz. `detalhe.html:63-82`.
6. Colorir DSR/inconsistência zero como alerta → cores computadas.
7. Expor Editar ou Vincular sem direito → conta negativa. `app/colaboradores/views.py:93-97,1503-1508`.
8. Perder período na volta → navegação real. `app/core/tests/test_setas_voltar_origem.py:262-292`.
9. Trocar para `.hx-table` ou reativar hover da barra → prova de aparência e interação. `CSS:432-477,576-578`.
10. Zerar altura do mapa ou romper target do calendário → geometria e clique. `detalhe.html:99,215`.

### k) Perguntas de lei

**0.** O modelo e a autorização de aparência cobrem o desenho. `app/docs/CORTES.md:4567-4577`, `app/docs/LEIS-UI.md:203-227`. Consultas efetivas, navegador e teto real serão provados na construção [nao verificado].

## 01/01 10:19 · sessao 07da6166dc2d · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED do selo e construcao na brecha autorizada | onde: x_1_aval.txt:13-15

Os anexos foram conferidos pelo texto fornecido. A cópia não contém os anexos, `logs/` nem `.git` [nao verificado].

**1. Receita e ordem de execução**

- Receber pasta e título, resolver a pasta, conferir as entradas, ler `sha.txt` e armar os traps. O título compõe a mensagem da foto descartável. `x_4_lancador_r_f8k.sh:3-6`, `x_1_aval.txt:5`.
- Ler `recursos.sh`, depois `pistas.sh`, que lê `p2.sh`. A função `cabe` declarada depois substitui a anterior, inclusive para chamadas feitas dentro de `pede_sha`. `x_4_lancador_r_f8k.sh:5`, `x_5_pistas.sh:2-7`.
- Desaparecem a admissão automática dos dois primeiros pedidos, o teto de quatro e a folga especial da pista 2. Valem menos de oito pedidos e peso total até núcleos menos três, nas duas pistas. Ordem `pista pista3`. `x_4_lancador_r_f8k.sh:5`, `x_5_pistas.sh:4-6`.
- Ler `nome~labels separados por espaços~alvo`. Lançar cada linha em segundo plano. Cura recebe paralelo 3 e árvore sem patch. Mutante recebe paralelo 1 e `mut/<nome>.patch`. `x_4_lancador_r_f8k.sh:6-10`.
- `foto` usa índice temporário, aplica o patch, grava árvore e commit descartável, preservando a declaração OBRA do pai. `x_5_pistas.sh:15-18`. [nao verificado]
- `pede_sha` publica a referência, disputa a vez compartilhada, consulta disponibilidade, pede o job e guarda o aceite. `p2espera` recolhe recibo e log na pista que aceitou. `x_5_pistas.sh:7-14`, `x_6_p2.sh:3-4`.
- Esperar todos, julgar as curas e os mutantes, produzir faltantes, concatenar vereditos na ordem da lista e gravar `r.rc`. `x_4_lancador_r_f8k.sh:10-14`.
- De x_5 entram `foto` e `pede_sha`, com o `cabe` de x_4. De x_6 entra somente `p2espera`. A função `p2` inteira fica dispensada. `x_5_pistas.sh:7-18`, `x_6_p2.sh:3-14`.
- `recursos.sh` fornece variáveis de recursos e funções de Docker. Nenhuma delas é consumida pela prova apresentada. `bin/recursos.sh:40-82`, `x_4_lancador_r_f8k.sh:5-14`.
- P é a pasta da prova, PP guarda P, S guarda o SHA. A alegada sobrescrita de P, PP e V pelos arquivos fornecidos não aparece nas fontes. Proteger pasta, título e SHA com nomes próprios. `x_4_lancador_r_f8k.sh:3-5`, `bin/recursos.sh:40-234`.

**2. Formatos e leitores**

- `.v` tem uma linha `nome p2rc=N <último Ran> <último OK/FAILED> | certo=sim/NAO/- | <contagens de FAIL/ERROR>`. As contagens são ordenadas e limitadas a 300 caracteres. Falha de aplicação escreve `nome nao aplicou`. `x_4_lancador_r_f8k.sh:6-9`.
- `faltou.txt` contém um nome reprovado por linha, na ordem da lista. `placar.txt` concatena os `.v` nessa mesma ordem. `x_4_lancador_r_f8k.sh:11-13`.
- `r.rc` normal contém `rc=0 <sha> HH:MM:SS` ou `rc=1 <sha> HH:MM:SS`. Sem veredito contém `rc=9 lancador saiu sem veredito HH:MM:SS`. `x_4_lancador_r_f8k.sh:4,14`.
- O código de saída normal do processo tende a ser zero, pois termina com `echo`. O veredito contratado mora no arquivo. `x_4_lancador_r_f8k.sh:14`.
- `rc_sem_colher` enumera arquivos `.rc` e extrai o número. ACORDA reconhece `rc=0` ou `0` no primeiro campo e usa a existência de `r.rc` para avançar a cadeia. `bin/rc_sem_colher.py:219-265`, `bin/acorda.py:81-106`.
- Os dois lançadores fornecidos leem seus `.v`. A sessão registra a colheita pelo placar e pelo rc. `x_4_lancador_r_f8k.sh:12-14`, `x_7_lancador_r_gaveta9c.sh:12-14`, `app/docs/RELATO.md:2318`.

**3. Defeitos e limites herdados**

- O `while` com redirecionamento de arquivo roda no shell atual. Portanto, `r=1` persiste. A checagem posterior de `faltou.txt` ainda reforça esse resultado. `x_4_lancador_r_f8k.sh:12-14`.
- Mutante passa quando aparece ` FAILED (` e não aparece `certo=NAO`. A ausência de alvo produz `certo=-` e também passa. Preservar esse julgamento. `x_4_lancador_r_f8k.sh:8-12`.
- Lista sem quebra final perde a última linha nos três laços `read`. O aval não autoriza alterar esse comportamento geral. `x_4_lancador_r_f8k.sh:10-13`, `x_1_aval.txt:5`.
- O nome entra em regex e caminhos sem proteção suficiente. Ponto pode casar como curinga e barra altera o caminho. Validação nova de nomes excederia as recusas enumeradas. `x_4_lancador_r_f8k.sh:6-13`, `x_1_aval.txt:5`.
- Morte do pai pode deixar filhos ativos e pedidos ocupando vagas. Adicionar cancelamento distribuído mudaria o contrato atual. `x_4_lancador_r_f8k.sh:4,10`, `x_1_aval.txt:5-7`.

**4. Recusas**

Ordem proposta, seguindo a enumeração do aval, com frases que ele permite definir. `x_1_aval.txt:5`.

1. `falta sha.txt`
2. `falta lista.txt`
3. `falta mut/`
4. `lista.txt vazia`
5. `lista.txt sem linha cura`
6. `r.rc ja existe`

Conferir arquivos regulares, diretório `mut/` e existência de `r.rc`, inclusive vazio. Todas as recusas ocorrem antes do trap EXIT, com saída de uso não zero, zero pedidos e nenhum `r.rc` novo. `x_1_aval.txt:5`, `x_4_lancador_r_f8k.sh:4`.

**5. Morte no meio**

- TERM, INT e HUP disparam `exit 9`. O EXIT escreve o recibo de morte se ainda não existe veredito preenchido. SIGKILL, sinal 9, é incapturável. Para ele vale o limite do lançador atual. `x_4_lancador_r_f8k.sh:4`.
- A pista cria seu executor em sessão independente. Perder o coletor local não cancela o pedido aceito. A reserva termina pelo executor remoto, podendo permanecer inconclusiva se ele próprio falhar. `bin/pista.sh:131-176`, `bin/pista_roda.sh:120-148`.

**6. Arquivos e selos**

- Três arquivos de ferramenta em `bin/`, mais um selo em `bin/tests/`. A receita chama as duas bibliotecas recortadas. `x_1_aval.txt:5-6`.
- Mapa dos selos de pouso: cadastro novo custa **0 linhas obrigatórias**. Selo sem cadastro roda sempre. `bin/selos_pouso.py:41,65-78`, `.claude/skills/suite-e-pistas/SKILL.md:24`.
- Mapa de bolhas e inventário pessoal: **0 linhas**. Seus universos são o app e os modelos pessoais. `bin/gerar_mapa.py:28-46`, `bin/inventario_pessoal_dos_modelos.py:4-7`.
- Ruff, diagrama, CLASSIFICAR e MAPA.md: **0 linhas cada**. São instrumentos do universo `app/`. `app/core/tests/test_contract_esmeril.py:12-24`, `app/core/management/commands/gerar_diagrama.py:435-453,861-911`, `app/core/medida_turno_do_par.py:5-8`.
- JUIZ-FECHADA: **0 linhas** de cadastro. Arquivos novos comuns são permitidos ao construtor. A mudança na skill exige o rito de pétrea e APROVA-DIFF. `bin/codex_pergunta.sh:338-358`, `CLAUDE.md:345-354`.
- Regras preservadas: **1 linha** na skill e **1 hash** novo na referência de linhas. `bin/tests/test_claude_md_regras_preservadas.sh:120-140`.
- O selo novo entra automaticamente na bateria de host. `bin/suite_impacto_host.sh:482`, `.claude/skills/suite-e-pistas/SKILL.md:48-50`.

**7. Prova do Pronto**

- São 20 pastas, de `O280/r_f8m` até `PILULA-UMA-MEDIDA/r_gaveta7b`. Há 43 candidatas elegíveis informadas. `x_9_pastas_iguais.txt:1-21`.
- A sessão fornece as cópias temporárias dos arquivos originais, incluindo `.log`, `.job`, `.v` e `r.rc` esperados. A disponibilidade integral desse material precisa ser conferida [nao verificado].
- Comparar a árvore Git de cada pedido com a árvore histórica, labels e paralelo registrados, log, `.v`, placar, faltantes e número do rc. Normalizar somente a hora do recibo final. `x_1_aval.txt:17`, `x_4_lancador_r_f8k.sh:6-14`.
- Usar repositório temporário independente, com objetos disponíveis e referências próprias. Worktree sozinho compartilha o banco de objetos e referências. `x_5_pistas.sh:7,16-18`.
- SSH falso pelo PATH, conforme o molde existente. Registrar pedidos e rejeitar chamadas inesperadas. As esperas absolutas de 2 e 15 segundos precisam ser substituíveis no ambiente isolado do teste. `bin/tests/test_suite_rota_pista.sh:20-21,50-72`, `x_5_pistas.sh:11-12`.
- O selo permanente deve gerar entradas e logs pequenos e determinísticos. A equivalência das 20 provas, com dados históricos, fica como recibo da sessão. `logs/` é ignorado pelo Git. `.gitignore:53-54`, `x_1_aval.txt:17`.
- Os dez segundos precisam ser medidos pelo construtor [nao verificado].

**8. Teto e oito defeitos plantados**

Orçamento proposto, ainda sujeito à contagem do diff. Receita 33 linhas, adaptações das bibliotecas até 8, skill e referência 2. Total **43/60**. Selo até **90/90**. Linhas idênticas de x_5 e x_6 são isentas. `x_1_aval.txt:15` [nao verificado].

| Defeito plantado | Caso que deve cair |
|---|---|
| Omitir patch | Comparação das árvores |
| Trocar paralelo da cura | Pedido observado |
| Perder um label | Lista com dois labels |
| Usar teto antigo de pista | Admissão nos limites de peso |
| Aceitar falha de teste errado | `certo=NAO` e rc 1 | [nao verificado]
| Perder p2rc 71 | Pista sem aceite |
| Permitir pasta com r.rc | Recusa e recibo intacto |
| Retirar trap EXIT | TERM durante a prova |

Casos derivados de `x_4_lancador_r_f8k.sh:4-14`, `x_5_pistas.sh:7-18`, `x_1_aval.txt:17`.

**9. Linha pronta para a skill**

`Prova com defeitos plantados: bash bin/prova.sh <pasta> "<titulo>"; quando a cadeia pede lanca.sh, ele chama essa receita em uma linha.` `x_1_aval.txt:8` (nome proposto).

**10. Lei**

Zero perguntas de lei. O aval excepciona expressamente a moratória, o fechamento do runner e o pouso separado, preservando o registro e o orquestrador encerrado. `x_1_aval.txt:10-16`, `app/docs/CORTES.md:3116-3128`, `app/docs/BACKLOG.md:3442`, `app/docs/LEIS.md:133`.

## 01/01 10:19 · sessao a866034e9a8b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: pronto | perguntas 0 | proximo: RED da peça 1 | onde: app/templates/colaboradores/postos.html:25

Aval conferido pelo anexo fornecido. O hash da cópia não pôde ser confirmado por Git [nao verificado]. Nenhuma escrita realizada.

### a) As cinco mudanças do modelo

- **(a)** Colaboradores usa `<h1>` com total em `span` de 12px. Postos deve repetir com `{{ postos|length }}`. `app/templates/colaboradores/lista.html:35`, `app/templates/colaboradores/postos.html:25`.
- **(b)** Empresa, situação e busca ganham `hx-campo-filtro`. Novo posto conserva `hx-btn hx-btn-primary`, com a medida da casa. `app/templates/colaboradores/lista.html:36,47-65`.
- **(c)** Conservar `hx-table`, `data-key="postos"` e as sete colunas. Retirar os tamanhos escritos nas células e marcas. `app/templates/colaboradores/partials/_postos_tabela.html:2-32`.
- Retirar a importação particular de `ui-table.css`, seguindo o molde. As duas cascas já fornecem o redimensionador. `app/templates/colaboradores/postos.html:4-6`, `app/templates/base.html:72-81`, `app/templates/base_app.html:66-75`.
- **(d)** `rev` vira `<span class="badge badge-warn">rev</span>`. GPS conserva `badge badge-ok`, raio em metros e travessão quando ausente. `app/templates/colaboradores/partials/_lista_tabela.html:31`, `app/templates/colaboradores/partials/_postos_tabela.html:17-27`.
- **(e)** Copiar `.col-nome` e seu `:focus-visible` como `.pos-nome`. Usar `<button type="button" class="pos-nome"><strong>{{ p.nome }}</strong></button>`. `app/templates/colaboradores/lista.html:15-16`, `app/templates/colaboradores/partials/_lista_tabela.html:21`.
- O botão recebe o clique do mouse ou teclado e deixa o evento subir até o `onclick` da linha. Assim há uma abertura única. A linha inteira continua clicável e marcada como ativa. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32`.

### b) Filtros

- `fpFiltra` mostra as opções. `fpPick` preenche `#fp-pk`, escreve o nome em `#fp-inp` e fecha a lista. Nenhum envio ocorre. `app/templates/core/_filtro_praca.html:18-35`.
- O GET atual envia `empresa`, `status` e `praca`. Praça usa campo oculto; o texto visível e a busca não têm `name`. `app/templates/core/_filtro_praca.html:3-7`, `app/templates/colaboradores/postos.html:31-46`.
- Empresa e situação usam `this.form.submit()`. Se houver praça escolhida e pendente, ela também segue nesse envio. Preservar esse comportamento. `app/templates/colaboradores/postos.html:32,37`.
- Filtrar deve ser `<button type="submit" class="hx-btn">Filtrar</button>`, enviando os três filtros e a palavra `q`. `app/templates/colaboradores/lista.html:47,64`.
- A busca atual permanece no valor do input e no estado das linhas em memória. O motor aplica minúsculas, `includes` e `data-row-text`, após 120ms. `app/static/js/hasner-table.js:19-21,233-246`.
- O recarregamento perde a palavra porque ela não segue no GET. Colaboradores resolve sua persistência com `name="q"` e `value="{{ busca }}"`. `app/templates/colaboradores/postos.html:42-44`, `app/templates/colaboradores/lista.html:47`.
- Em Postos, acrescentar `name="q" data-volta-campo="q"` ao `#hx-search`. A casa já restaura o valor da URL e dispara `input` ao carregar. `app/templates/core/_posicao_volta.html:134-142`.
- Esse mecanismo mantém a busca no navegador. A view desconhece `q`, portanto o banco continua recebendo as consultas atuais. `app/colaboradores/views.py:885-911`.
- Limpar deve ser link para `{% url 'colaboradores:lista_postos' %}`, sem parâmetros. Isso elimina `q`, empresa, praça e situação, retornando aos ativos. `app/colaboradores/views.py:887-897`.
- Antes de seguir o link, excluir `order` de `localStorage['hx.table.v2:postos']`, preservando larguras e demais preferências. `app/static/js/hasner-table.js:46-85,105-111`.
- A página é variável em memória e reinicia em zero na recarga. `hxTable.reset()` apagaria todas as preferências e recarregaria o endereço corrente. `app/static/js/hasner-table.js:276,285-301`.
- Registrar a busca sensível a acentos para outra obra. `app/static/js/hasner-table.js:236-239`.

### c) Prova da retirada dos dois blocos

- `#pos-painel` é escrito somente em `app/templates/colaboradores/postos.html:54-58`. O CSS próprio está nas linhas 11-15. A busca global não encontrou consumidor funcional nem teste específico.
- Há uma divergência factual com o aval: `.pos-right{display:flex}` vem depois de `.hidden{display:none}` e pode tornar o quadro visível. `app/templates/colaboradores/postos.html:11,55`, `app/static/css/hasner-ponto.css:544`. Visibilidade efetiva no navegador [nao verificado].
- O quadro contém apenas a instrução para selecionar um posto. A gaveta real usa `abrirDrawer`. A condição de retirada por ausência de consumidor está atendida. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32`.
- O único leitor local de `page_obj` é o rodapé de `app/templates/colaboradores/partials/_postos_tabela.html:42-52`. Seu único fornecedor possível entrega o queryset inteiro, sem `page_obj`. `app/colaboradores/views.py:900-911`.
- Remover ambos os blocos e o CSS morto. A paginação real continua sendo criada pelo navegador. `app/static/js/hasner-table.js:285-329,359-365`.

### d) Quem mais lê

- O partial da tabela é incluído por Postos e servido diretamente no GET HTMX. `app/templates/colaboradores/postos.html:49-50`, `app/colaboradores/views.py:909-911`.
- A outra tela é Gestão de campo, que compartilha o **script** da gaveta. `app/templates/core/painel_campo.html:23`, `app/core/tests/test_painel_campo_postos.py:237-240`.
- Conservar `tr[data-posto]`, `.pos-row`, `tbody[data-tabela-postos]`, `data-row-text`, `td[data-col]` e `data-value` do nome. A gaveta depende deles para atualizar as células após alterações. `app/templates/colaboradores/partials/_postos_tabela.html:12-32`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:251-279`.
- `#pos-tabela` tem como leitores os dois links do rodapé morto. Pode conservar o identificador. `app/templates/colaboradores/partials/_postos_tabela.html:45,49`.
- `SmokeGavetaDoPostoTest` seleciona `data-posto` e clica na célula do nome. `app/core/tests/test_smoke_gaveta_do_posto.py:60-78,256-269`.
- `TrocaDePostoLevaAEscala` também clica na linha. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:29-45,262-286`.
- Selos gerais a manter verdes incluem `app/core/tests/test_contract_template_bem_formado.py:162-205`, `app/core/tests/test_hx_nao_se_captura_no_load.py:67-89`, `app/core/tests/test_todo_template_compila.py:34-60`.
- A busca pelos seletores e caminhos não encontrou teste que exija o visual antigo de Postos. As provas funcionais acima devem permanecer intactas. [nao verificado]

### e) O que permanece

- Consultas próprias da tela completa: `3 + N`, sendo postos, empresas, praças e uma contagem de colaboradores ativos por posto. Para 60 postos, 63 consultas, por leitura estática. `app/colaboradores/views.py:885-903`, `app/colaboradores/models.py:281-282`, `app/colaboradores/queries.py:83-92`.
- Total HTTP, incluindo autenticação e barra superior [nao verificado]. O selo existente mede a gaveta, com teto 18. Nenhum contador específico da lista foi encontrado. `app/core/tests/test_selo_performance.py:159,432-435`.
- Ordem inicial por nome; páginas de 50; ordenação e larguras pelo motor atual. `app/colaboradores/views.py:885`, `app/static/js/hasner-table.js:67-111,192-219,287`.
- Cuidado com a ordem de GPS: trocar o emoji altera o texto usado na comparação. Preservar a ordem relativa com `data-value="— {{ p.raio_metros }}m"` nos que têm GPS e `—` nos demais. `app/static/js/hasner-table.js:193-212`.
- Endereço `/colaboradores/postos/`, login e `ver_postos`. A gaveta também exige `ver_cadastro`. Novo posto conserva `editar_postos` na porta. `app/config/urls.py:28`, `app/colaboradores/urls.py:47-50`, `app/colaboradores/views.py:714-716,881-884,915-917`.

### f) Leis de tela

- H1 18/600, campos 12px, borda `#cbd5e1`, canto 6px, botões 12,5px, tabela 11px e linhas de 28px. `app/static/css/hasner-ponto.css:298,342-392,432-455`.
- GPS usa SVG `<use href="#icon-pin"/>`, 12px, com título de geolocalização e raio ao lado. `app/templates/includes/icons.html:42-45`, `app/templates/colaboradores/partials/vinculo_row.html:15-17`.
- Contraste dos pares da casa: aviso amarelo 6,38:1, GPS verde 6,49:1, inativo vermelho 5,30:1. `app/static/css/hasner-ponto.css:507-509`.
- Botão para abrir gaveta e enviar Filtrar. Links reais para Novo posto e Limpar. `app/docs/CORTES.md:4570-4574`, `app/templates/colaboradores/lista.html:64-65`.
- Aplicam-se L10, L12 e L13, com autorização expressa, SVG e fotos antes/depois. Provar ambas as cascas. `app/docs/LEIS-UI.md:121-141,203-227`, `.claude/skills/front-ui/SKILL.md:15-17`.

### g) Casos RED para o construtor

Novo arquivo `app/colaboradores/tests/test_postos_no_modelo.py`. Molde `ListaNoModeloTest`, em `app/colaboradores/tests/test_lista_no_modelo.py:60-87`.

| Caso | Prova |
|---|---|
| HTML e consultas | 60 postos, dois recortes de praça, um sem GPS, um `rev` e um inativo. Conferir GET normal, parcial, valores e custo atual. |
| Aparência | H1, quatro campos, três controles, sete colunas, 11px/28px, marcas e SVG, ausência dos blocos mortos. |
| Paginação | Todos: 50 + 10. Ativos: 50 + 9. Conferir identidades e ordem, não apenas contagens. |
| Filtros | Escolher praça sem aplicar; Filtrar aplica. Empresa e situação enviam imediatamente, inclusive praça pendente. |
| Busca e Limpar | Palavra continua filtrando após GET. Limpar recupera ativos, página inicial e ordem inicial. |
| Gaveta | Mouse, Tab/Enter, foco visível, abertura única, clique na célula e atualização após fechar. |

- Executar aparência e gestos nas oito combinações das duas cascas, 1920×950 e 1366×650, mouse e teclado; usar `ExtendsNode` como no molde. `app/colaboradores/tests/test_lista_no_modelo.py:19-58,72-83`.
- A praça hoje tem opções `div` acionadas por mouse. Para cumprir o teclado integralmente, dar foco e ativação Enter/Espaço às opções nesta tela, chamando o mesmo `fpPick`. `app/templates/core/_filtro_praca.html:9-13,27-31`.

### h) Teto e defeitos plantados

- Estimativa de entradas [nao verificado]: `postos.html` 28 linhas; `_postos_tabela.html` 14; produto 42/50. View, gaveta, CSS e JS comuns ficam com zero.
- Testes [nao verificado]: `test_postos_no_modelo.py` 86 linhas; `test_modelo_da_casa.py` 2 para cadastrar a prova futura. Total 88/90. Molde do cadastro em `app/core/tests/test_modelo_da_casa.py:22,37`.
- Oito mutantes e asserções que devem cair, todos no RED proposto: título sem H1 → título; campo sem classe → medidas; letra 12 → tabela; `rev` rosa → marca; emoji GPS → SVG; abertura dupla → contador da gaveta; praça omitida no GET → filtro; busca perdida ou Limpar sem zerar ordem → retorno. Execução dos mutantes [nao verificado].

### i) Perguntas de lei

**0.** A retirada do quadro está condicionada à ausência de consumidor, confirmada pela leitura. A divergência de visibilidade fica registrada para a foto anterior. As demais decisões têm cobertura no aval e no modelo vigente. `app/docs/LEIS-UI.md:216-227`, `app/docs/CORTES.md:4570-4577`, `CLAUDE.md:203-207`.

_2883 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
