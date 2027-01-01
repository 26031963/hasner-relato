# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 14:11** · publicado em **01/01/2027 14:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 14:11 · sessao 14a458d9618c · ENTRADA-LOTE30-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1538

Leitura da cópia disponível. O anexo foi fornecido no pedido, mas `x_1_linhas.md` e os metadados Git estão indisponíveis. Hash independente [nao verificado].

**Critério comum:** abaixo de dez colaboradores, sem dinheiro exportado errado, cabe saída simples. Dependência de juiz em obra vira fatia da dona. Motor v2, competência exportada, escala/vínculo e migration exigem `!`. CLAUDE.md:199,255-283; app/docs/LEIS.md:59-67.

**Sondas B:** todas propostas, nenhuma executada. Para cada `(m,a) = (12,2026),(1,2027)`, por empresa `e`, usar `i,f=janela_fechamento(m,a,e)` e `C=universo_da_competencia(m,a,e.pk)`. Para cada conjunto `S` de pares pessoa/dia, retornar `len({c for c,d in S}),len(S)`. Janeiro ainda incompleto. app/ponto/janelas.py:66; app/ponto/services/fechamento.py:511-571. Resultados atuais de todas as sondas: **[nao medido]**.

### Leitura dos itens

- **1324 — DASHBOARD-V2-ROTULO-A-MAO.** Baixada em 12/12. Hoje já apresenta Avisos e Chamados separados. Exemplo de teste com três perguntas e dois chamados: indicadores 3 e 2, corretamente. app/templates/core/dashboard_colaborador_v2.html:76-82; app/core/views.py:257-260; app/core/tests/test_dashboard_badge.py:96-128. Corte posterior app/docs/CORTES.md:2049-2055,2426. Teto zero.
  B: para cada `c`, `P=projecao_do_app(c)`, contar `(c.pk,d)` de `P['pendentes_com_dia']` na janela, mais `(c.pk,localdate(t))` dos `FollowupChamado.objects.filter(chamado__in=chamados_nao_lidos_do_colab(c),**filtros_mensagem_nao_lida()).values_list('criado_em',flat=True)` na janela. Exposição atual, histórico diário do indicador [nao verificado]. app/chamados/models.py:1898-1910; app/chamados/services/pergunta_no_app.py:134-172.
- **1325 — ABSOLVIDA-TEXTO-PLANTAO.** Hoje a web faz certo. Exemplo sintético: plantão 31/12 às 19h, saída 01/01 às 07h, cabeçalho 31/12 e pergunta 01/01. A API antiga ainda envia somente a pergunta, sem cabeçalho. Desenho nativo [nao verificado]. app/chamados/models.py:3702-3710; app/chamados/juizes.py:1102-1115; app/templates/chamados/partials/_formulario_pergunta.html:13-23; app/api/views.py:2521-2538.
  B: `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),conversa=False,motivo='orfao_14h',tipo_resposta='hora',celula__isnull=False)`. Contar `(p.colaborador_id,p.data_evento)` quando algum instante de `instantes_dos_marcos_para_texto(p)` cruza a data e sua data formatada não consta em `p.pergunta`. app/chamados/models.py:3037-3069. CADEIA pousada, app/docs/BACKLOG.md:2155. Sem dano medido no leitor antigo, fecha; eventual cura cruza livro/ESMERIL em `app/api/views.py`. Teto zero.
- **1330(1) — Ciência.** Forma principal pousada. Censo de 01/10: 4.198/5.767 dias fora da janela, curados no escritor. app/docs/BACKLOG.md:1330; app/docs/RELATO-ARQUIVO.md:19753. Hoje sobra um erro: exemplo sintético em 31/12, A chegou 06:40 e já recebeu ciência, B chegou 06:30 e está pendente. A confirmação anuncia **1 dia, 2 pessoas**, o ato alcança **1 dia, 1 pessoa**. app/ponto/services/gestao_he.py:388-405,461-463; app/templates/ponto/gestao_he.html:83,347.
  B: `foto,_=he_pendente_lavrado.ler(e,m,a); v=enriquecer(foto,limite=e.limite_decisao_he_min); S={(c,d) for c,d,n in (x.split(':') for x in itens_sem_decisao(e,m,a,limite=e.limite_decisao_he_min,so_acima=False))}`. Comparar pessoas distintas de `S` com `v['totais']['colabs']`. app/colaboradores/models.py:83; app/ponto/models.py:1355-1374. Sem caso atual medido, fecha a entrada independente. Eventual fatia cruza livro em `app/ponto/views.py:557`; retorno da HE à Folha registrado sem construção, app/docs/CORTES.md:4345. Teto zero agora.
- **1330(2) — Autorizar.** Já faz por dia ou período de uma única pessoa, com motivo e prévia. O214 substituiu a restrição de um dia por ato. Exemplo: cinco dias selecionados, cinco decisões individuais. app/docs/BACKLOG.md:1345; app/templates/ponto/gestao_he.html:158-182; app/ponto/views.py:737-775. B: mesma sonda anterior com `so_acima=True,colab=c.pk`, estratificando por pessoa. Teto zero.
- **1330 — Uma ponta.** Ainda decisão por dia inteiro. Exemplo sintético 31/12, 06:40–19:10 contra 07–19: autorizar o dia libera 30 minutos; liberar apenas os 20 da entrada depende da resposta pendente. B: do mesmo retrato, contar dias com `{p['sentido'] for p in d['pontas']} >= {'antes','depois'}`. app/ponto/services/gestao_he.py:218-221; app/ponto/models.py:1329-1360. Corte literal registrado no BACKLOG:1330, texto correspondente no CORTES [nao verificado]. Teto a definir, motor exige `!`. **Autoriza liberar uma ponta mantendo bloqueada a outra?**
- **1499 — O21.** Fechada em 02/10 quanto à palavra. Censo antigo: 3.432/7.693 dias, 120 pessoas. Competência 10: 974 decisões, 862 abonadas, 96 suprimidas, 13 descontadas, três rejeitadas. app/docs/BACKLOG.md:1499. Saldo atual: numa falta sintética de 13/12, 07–19, 720 minutos, a grade pinta o chip de laranja, embora o juiz determine vermelho. PDF e API leem a palavra correta. app/templates/colaboradores/partials/_calendario_grade.html:110-111; app/ponto/services/dia_decidido.py:46-54; app/relatorios/pdf_espelho.py:641-643; app/api/views.py:1417-1424.
  B: `X=contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)})['dias']`; contar dias sem `d['batidas']`, com `d['ausencia']` e `d['veredito_dia'] in {'abonado','descontado','suprimido','rejeitado'}`, separados por classe e pela divergência entre `cor_dia` e a cor literal do chip. app/colaboradores/services/calendario.py:993-1018. Fatia da aparência, arquivo comum `_calendario_grade.html`, app/docs/CORTES.md:5113-5130. Uma volta de apresentação proposta.
- **1505 — O25.** Fechada, já faz. col905, 19/08, admissão e escala nesse dia, primeira batida 21/08: dia 19 aparece com abono aus4420. Horário [nao verificado]. Em 02/10, 163/532 pessoas, 293 dias antes perdidos; 57 recuperaram linhas, zero mudança financeira em 60. app/ponto/services/espelho.py:20-49; app/docs/BACKLOG.md:1505.
  B: `b=batidas_apuraveis(c).first()`; contar `CelulaDia.objects.filter(colaborador=c,trabalha=True,data__range=(max(i,piso_visual(c,hoje)),min(f,hoje)),data__lt=localtime(b.timestamp).date())` quando `b` existe. Conferir os dias na tela e `FechamentoMensal.objects.filter(colaborador=c,mes=m,ano=a).values_list('dias_previstos',flat=True)`. app/escala/models.py:1979-1988; app/ponto/models.py:450-453. Teto zero.
- **1506 — O26.** Fechada, já faz. Teste: domingo 20/09, 08–14, seis horas; segunda 21/09, 07–19, doze horas. Sem override, vale o padrão. app/templates/escala/wizard_tipo_escala.html:268-310; app/escala/models.py:394-410; app/escala/tests/test_w12x36_hpd.py:24-58. Em 02/10: 0/896 dias-tipo alterados, 0/128 tipos declaravam HPD, universo de 338 vínculos e 1.307 plantões. BACKLOG:1506.
  B: `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),trabalha=True,dna__tipo_ciclo='12x36',escala_geradora__isnull=False)`; contar fins de semana em que `te=cel.escala_geradora.tipo_escala` tem `_override_do_dia(cel.data)` e `te.marcos_do_dia(cel.data)[:2]!=(te.hora_inicio,te.hora_fim)`. Exposição, não defeito. app/ponto/management/commands/gerar_celulas.py:73-111. Teto zero, alteração de escala exige `!`.
- **1509 — O29.** Absorvida por O30. Ainda falta PDF com fotos e filtro por colaborador. Exemplo sintético: período 10/10 com um anexo, `formato=pdf` devolve a página; deveria devolver PDF com um documento. CSV e ZIP existem. app/relatorios/views.py:382-399; app/templates/relatorios/atestados_lote.html:10-53. Medição histórica: comentário de 24/09 registra 12 tipos exigindo documento; efeito atual [nao medido]. app/ponto/services/atestados_lote.py:15-17.
  B: `L=linhas(Colaborador.objects.filter(empresa=e),i,f,tipos=None,status=None)`; `S={(x['colaborador'].pk,d) for x in L if x['documento'] for d in dias_da_ausencia(x['tipo'],x['data'],x['data_fim'],i,f)}`; contar também `previa(L)['com_documento']` e separar tipos médicos. app/ponto/models.py:759-787; app/ponto/services/atestados_lote.py:32-83; app/ponto/turnos.py:3056. Fatia da O30-F3, BACKLOG:2479,2722; corte app/docs/CORTES.md:713. Aparência cruza se alterar gavetas de ausência. Uma volta proposta para relatório.
- **1491 — O13.** Fechada, já faz. Entrada 01/09 às 19h, saída 02/09 às 07:01: duas batidas na linha de 01/09, zero na de 02/09. app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:95-108; app/ponto/services/espelho.py:497-505. Oito casos registrados em 01/10, BACKLOG:1491.
  B: `J=dia_das_batidas(c,i,f)`; `M={b.pk:d['data'] for d in espelho_do_colab(c,hoje,i,f,agora=agora,periodo_exato=True)['dias'] for b in d['batidas']}`. Contar dias distintos das divergências `M.get(pk)!=dia` para `pk,dia` de `J` na janela. app/ponto/turnos.py:3170; app/ponto/models.py:28-30. Leitores comuns `app/api/views.py:1348`, `app/ponto/views.py:165`. Teto zero.
- **1535 — O51.** Absorvida pelo O54, já faz. Exemplo sintético: saída prevista 17h, batida 16:45, rubrica lavrada de 15 minutos gera `S.ANT 0h15`. app/relatorios/pdf_espelho.py:548-568,630-634. B: `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',horas_saida_antecipada__gt=0).values_list('colaborador_id','data').distinct()`. app/ponto/models.py:330-340. Sem medida histórica. Teto zero.
- **1536 — O52.** Absorvida pelo O54. Ainda erra pela ordem do juiz: cobertura aprovada antecede folga. Exemplo sintético 06/09, folga com zero minutos previstos e treino vigente: cartão diz Treino (abonado), a E4 pede Folga. Caso registrado 02–13/09, doze dias corridos, dias específicos afetados [nao medido]. app/ponto/turnos.py:3035-3052; app/ponto/services/dia_decidido.py:400-410; app/docs/BACKLOG.md:1538.
  B: células `CelulaDia.objects.filter(colaborador=c,trabalha=False,data__range=(i,f))`; selecionar `a=cobertura_ausencia_periodo(c,i,f,para='folha').get(cel.data)` com `a.tipo=='treinamento'`; conferir palavra no espelho e PDF. O54 congelada expressamente em 29/12, app/docs/CORTES.md:3701-3704. Uma volta proposta, sem alteração de escala ou dinheiro. **Autoriza abrir o saldo do rótulo de treino nas folgas da O54?**
- **1441 — O109.** Fechada pela medição de outubro: nenhuma divergência classificada como turno partido. Hoje a porta antiga ainda entrega o marco externo a cada período; v3 trata as pontas internas. Exemplo sintético 02/12, escala 07–11/15–19, saída 10:40, demais marcas exatas: porta antiga zera antecipada de 20 minutos. app/ponto/calculador/alimentacao.py:325-342; app/ponto/calculador/regras.py:284-289; app/ponto/calculador/pontualidade.py:47-79.
  B: selecionar dias pelo juiz `eh_turno_partido(marcos[2],marcos[3])` de `marcos_por_dia(c,r,i,f)`; executar em memória `diff_calculador --mes M --ano A --pares-da-autoridade --colab IDS` com pessoas obtidas desse universo, contar linhas divergentes de atraso/antecipada nos dias selecionados. Sem `--csv`. app/ponto/management/commands/diff_calculador.py:35-68,603-624. Competência guardada sem DIFF diário fica [nao verificado]. Absorvida por O280; caso na bateria, arquivo comum `calculador/alimentacao.py`. Teto independente zero.
- **1440 — O110.** Distância já unificada. Exemplo sintético: 02/12, marco 23:50, resposta 00:10, distância 20 minutos. Em 02/10, 2.000 pares comparados, 3.033 testes registrados. Os limites 300/660 continuam duplicados, sem diferença de resultado demonstrada. app/escala/regua_defesa.py:393-417; app/chamados/juizes.py:2089-2211; app/docs/BACKLOG.md:1440.
  B: `PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),tipo_resposta__in=('hora','data_hora')).exclude(resposta_colab='')`; contar pares pessoa/dia em que `(classificar_resposta_validacao(p)['classe']==CLASSE_C)!=bool(motivo_implausivel_validacao(p))`. app/chamados/models.py:3040-3076; app/chamados/juizes.py:2270-2312. Fecha duplicação sem dano, teto zero.
- **1439 — O111(1–3).** Fechada em 02/10, hoje usa o mapa do motor. (1) col196 01/10, 18:58–00:00, entrada aberta 01:06: zero de antecipada, correto. (2) col932 23/09, 22:01:45–22:01:53, oito segundos: antes 518 minutos falsos, hoje zero. (3) col516 22/09, 19:06–07:04 contra 19:06–22:14: antes 11,89h contra 3,14h, pares agora vêm da mesma autoridade. Resultado individual atual [nao verificado]. app/ponto/motor_calculo_v2.py:1307-1345; app/ponto/calculador/alimentacao.py:88-101; app/docs/RELATO-ARQUIVO.md:31243. Histórico: dez pessoas, +29,96h → −1,85h, erro de dia zero. BACKLOG:1439.
  B: no `r=autoridade_do_periodo(c,i,f,competencia=(a,m)).resultado`, agrupar `periodos_do_resultado(r)` por `r.dia_da_jornada[id(p)]`. Estratos: (1) período aberto agrupado na jornada anterior, (2) par com duração `0 < segundos <= TETO_RETRATACAO_SEG`, (3) conjunto de pares diferente do entregue por `insumos_do_calculador(c,r,i,f)`. Nos dois primeiros, contar dias com minutos de atraso/antecipada positivos; no terceiro, divergências de pares, além do DIFF B109. app/ponto/calculador/alimentacao.py:258-361; app/ponto/motor_calculo_v2.py:1307-1345. Cruza O280 e motor protegido. Teto zero.
- **1417 — O119.** Pousada e provada em 02/10. Teste de 22/09, pausas 09:15–10:40 e 14:16–15:40: antes 85 minutos, agora 169. Histórico col221: um colaborador, sete dias com uma pausa descontada e um com duas. app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:46,100-115; app/ponto/juiz_batida.py:383-397; app/ponto/motor_calculo_v2.py:775-783; BACKLOG:1417.
  B: `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),trabalha=True,dna__marcos__hii2__isnull=False,dna__marcos__hfi2__isnull=False)`; nas células com geradora, consultar `periodos_do_dia(cel,cel.escala_geradora.tipo_escala)`; comparar as duas pausas julgadas com `intervalos_do_motor` e o desconto efetivo nos períodos fechados. app/escala/models.py:1949-1998; app/ponto/juiz_batida.py:225-268. Teto zero, eventual mudança financeira exige `!`.

### 1427 — GESTAO-DE-CAMPO-F2

Corte de 22/12: uma volta para a casca, cada fatia seguinte com aval novo. App/docs/CORTES.md:1536-1546. Todos os seis itens sem impacto atual medido.

- **(1)** Absorvido pela conta de campo: quadro Outros exclui a permissão antiga, conta ativa recebe Minha equipe. Exemplo sintético, 29/12, uma conta Campo ativa, um direito. app/core/views_quadro.py:20; app/core/views_contas_setores.py:56; app/colaboradores/mixins.py:348-364.
- **(2)** URL sem barra continua sem rota própria. POST com autorização passa pela restrição de método. Resultado real 403/405 sem barra [nao verificado]. Regra esperada para acesso sem direito: 404. app/core/urls.py:32; app/core/views_gestao_campo.py:111-124; app/docs/CORTES.md:1538.
- **(3)** Há prova de ausência do quadro, identidade integral da tela sem ele [nao verificado]. app/core/tests/test_gestao_campo.py:143-160; app/api/tests/test_painel_do_app.py:92-104.
- **(4)** Migration cria e remove a permissão; teste não cobre reversão após concessão. Exemplo de teste necessário: uma permissão concedida, reverter, zero referências residuais. app/colaboradores/migrations/0058_acao_gestao_campo.py:6-19; app/core/tests/test_gestao_campo.py:695-719. Alteração da migration exige `!`.
- **(5)** Sem colaborador, Chamados redireciona ao dashboard. Retorno APK [nao verificado]. A raiz atual do Campo já tem navegação própria. app/chamados/views.py:706-711,774; app/templates/core/gestao_campo.html:6-30.
- **(6)** Superusuário tem teste da rota, faltam provas específicas do quadro com superusuário e APK. app/core/tests/test_gestao_campo.py:139-160.
  B comum: `TokenAcessoWeb.objects.filter(usado_em__year=a,usado_em__month=m)`; contar `(t.usuario_id,localdate(t.usado_em))` por `tem_acao(t.usuario,'gestao_campo')`, plataforma `apk`, `usuario__colaborador__isnull=True` e `usuario__is_superuser=True`. Para (1)/(4), acrescentar `LigacaoConta.objects.filter(especie='campo',fim__isnull=True,usuario__is_active=True)` e titulares da permissão legada. É universo potencial, modelo não guarda rota/resultado HTTP, concessão histórica ou desenho visto. app/core/models.py:393-416; app/colaboradores/models.py:672-687.
  Uma volta de prova proposta, zero para (1). Conta de campo já tem dona própria, app/docs/CORTES.md:3653-3667; aparência cruza se modificar casca compartilhada. **Autoriza abrir uma fatia para as provas restantes da F2?**

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
|1324|Rótulo dashboard|JA FAZ|Indicadores separados pela projeção|app/core/views.py:257|
|1325|Plantão e saída|JA FAZ|Web apresenta as duas datas|app/chamados/models.py:3702|
|1330|1 Ciência|FECHAR|Contagem errada reproduzível, sem impacto atual medido|app/ponto/services/gestao_he.py:400|
|1330|2 Autorizar|JA FAZ|Autorização por pessoa e período|app/docs/BACKLOG.md:1345|
|1330|Uma ponta|ESPERA PALAVRA|Decisão continua por dia|app/ponto/models.py:1355|
|1499|O21|FATIA DE aparência|Chip ainda usa cor própria|app/templates/colaboradores/partials/_calendario_grade.html:110|
|1505|O25|JA FAZ|Primeira batida deixou de elevar piso|app/ponto/services/espelho.py:20|
|1506|O26|JA FAZ|Wizard e célula leem horário declarado|app/escala/models.py:394|
|1509|O29|FATIA DE O30-F3|PDF já pertence à fatia maior|app/docs/BACKLOG.md:2722|
|1491|O13|JA FAZ|Espelho pergunta ao juiz do dia|app/ponto/services/espelho.py:497|
|1535|O51|JA FAZ|Coluna de antecipada presente|app/relatorios/pdf_espelho.py:630|
|1536|O52|ESPERA PALAVRA|Saldo absorvido por obra congelada|app/docs/CORTES.md:3701|
|1441|O109|FECHAR|Motor novo já trata pontas internas|app/ponto/calculador/pontualidade.py:47|
|1440|O110 distância|JA FAZ|Seis leitores usam uma função|app/escala/regua_defesa.py:393|
|1440|O110 limites|FECHAR|Duplicação sem resultado divergente provado|app/chamados/juizes.py:2148|
|1439|O111(1)|JA FAZ|Jornada aberta não gera antecipada|app/ponto/motor_calculo_v2.py:1330|
|1439|O111(2)|JA FAZ|Guarda compartilhada de par relâmpago|app/ponto/motor_calculo_v2.py:1318|
|1439|O111(3)|JA FAZ|Pareamento vem da autoridade|app/ponto/calculador/alimentacao.py:88|
|1417|O119|JA FAZ|Motor recupera as duas pausas|app/ponto/motor_calculo_v2.py:775|
|1427|F2(1)|JA FAZ|Permissão absorvida pela conta Campo|app/colaboradores/mixins.py:348|
|1427|F2(2)|ESPERA PALAVRA|Falta prova da borda da rota|app/docs/CORTES.md:1536|
|1427|F2(3)|ESPERA PALAVRA|Identidade integral ainda sem prova|app/core/tests/test_gestao_campo.py:143|
|1427|F2(4)|ESPERA PALAVRA|Reversão com concessão sem prova; eventual migration exige !|app/core/tests/test_gestao_campo.py:712|
|1427|F2(5)|ESPERA PALAVRA|Retorno APK sem prova|app/docs/CORTES.md:1536|
|1427|F2(6)|ESPERA PALAVRA|Faltam casos específicos do quadro|app/core/tests/test_gestao_campo.py:139|

**Nenhuma obra independente abre.** Os pedidos ainda vivos têm dona, corte de espera ou impacto abaixo do demonstrável pela leitura disponível. CLAUDE.md:263-283.

## 01/01 14:09 · sessao a561e078b982 · ENTRADA-LOTE29-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: app/docs/BACKLOG.md:1095

A entrada exige impacto medido, saída simples, respeito às obras vivas e teto. Motor, exportada, escala e vínculo exigem `!`. Aplicam-se CLAUDE.md:255-283 e app/docs/CORTES.md:1208.

**Sondas:** em cada competência `(m,a) = (12,2026),(1,2027)`, por empresa `e`, usar `i,f=janela_fechamento(m,a,e)`. Seja `U=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f))`. Contar pessoas distintas e pares distintos `(colaborador_id,data)`. Para fatos consumados, limitar a ontem. Fontes: app/ponto/janelas.py:66; app/escala/models.py:1978-2000. Todas as sondas abaixo estão por executar.

### Carimbo, competência entregue e avisos

**1111 — CODS-DO-ATO.** Pousada em 02/11. O lote separa os códigos por ato. Caso de teste de 16/04, julgado em 20/04 às 12h UTC: dois colaboradores, somente um julgou, somente um aciona a fábrica. Impacto registrado em 02/11: 3 ≤ 20. Teto 0. app/ponto/services/cartorio.py:1055-1060; app/ponto/management/commands/processar_cartorio.py:65-71; app/ponto/tests/test_cods_do_ato.py:75-89; app/docs/BACKLOG.md:1111.
- Sonda B: confrontar `U.julgada_em` com `LogAuditoria` de `PerguntaDisputa`, `acao='pergunta_emitida'`, `ator='sistema:processar_cartorio'`, unindo por `colaborador_id,data_evento`. A identidade do ato histórico não está armazenada. Contagem causal [nao verificado]. app/core/models.py:349; app/chamados/models.py:3030-3055.

**1110 — E3-STATUS-EXPORTADA.** Absorvida pela E4CAL-L1-P1. A lavra entregue completa status nulo. Teste de 14/09, 08h–17h: nulo → `ok`. Em 02/11, 35.435 nulos completados em 12 competências, 21 TXT intactos e FM intacto. Hash histórico de DiaPago [nao verificado]. Teto 0. app/ponto/management/commands/lavrar_status_competencia.py:10-16; app/docs/RELATO-ARQUIVO.md:48100; app/docs/LEIS.md:127.
- B: para empresas com `competencia_entregue(e.pk,m,a)`, `U.filter(julgada_em__isnull=False,status_dia__isnull=True)`. Confirmar por colaborador com `julgar_colab(...,apply_=False,completar_status=True)` e contar `status_completaveis`. app/ponto/services/cartorio.py:995-1012; app/folha/export.py:731.

**1145(4) — Gravação em entregue.** A recusa antiga foi retirada por aval de 01/11. Status pode ser lavrado, dinheiro fica protegido pela L-092. Selo específico de ausência de leitores da folha [nao verificado]. Caso de dinheiro errado [nao medido]. Teto 0. app/ponto/management/commands/lavrar_status_competencia.py:10-16; app/docs/LEIS.md:127,160.
- B: obter `ed=competencia_entregue(e.pk,m,a,registro=True)`. Contar células de `U` com `LogAuditoria` de `modelo='CelulaDia',acao='veredito_celula',objeto_id=c.pk,criado_em__gte=ed.gerado_em,valor_depois__has_key='status_dia'`. Mede lavras permitidas. app/core/models.py:349-370.

**1145(5) — Trilha do admin.** Já grava status, antes/depois e ator na porta. Data, horário e número de falhas atuais [nao medido]. Teto 0. app/ponto/portas/celula.py:1892,1945-1965.
- B: `U.filter(veredito_via='admin',status_dia__isnull=False)` sem `LogAuditoria` correspondente a `objeto_id=c.pk,modelo='CelulaDia',acao='veredito_celula',criado_em__gte=c.veredito_em,valor_depois__via='admin',valor_depois__status_dia=c.status_dia`. app/escala/models.py:2070-2074; app/core/models.py:349.

**1145(6) — A2 fora da impressão.** Ainda vivo. Exemplo pela regra, 25/12 às 17h, um dia sem batida com folga humana: `escala_suspeita` armazenada, devido `folga`. O hash omite esse fato e o completador pula status preenchido. Caso real [nao medido]. Já destinado à E2 em 01/01 às 09h14. Teto desta entrada 0. app/ponto/services/cartorio.py:504-596,1002; app/ponto/status_dia.py:145-148; app/docs/BACKLOG.md:1095.
- B: `U.filter(status_dia='escala_suspeita',veredito='indefinida')`, conservar quando `folga_humana_ou_feriado(fatos_do_dia(c.colaborador,c.data))`. Cruza PIRAMIDE pelo juiz registrado em app/core/juizes.py:208,213 e API leitora em app/api/views.py:1496-1498.

**1145(7) — Calendário duplicava folga.** Fechada em 01/01 às 09h14, cura de 03/11. Calendário usa D4. Caso residual, data, horário e número [nao medido]. Teto 0. app/docs/BACKLOG.md:1021; app/colaboradores/services/calendario.py:862-866; app/docs/CORTES.md:866.
- B: para `c` em `U`, contar divergências entre `status_do_dia_lavrado(c.colaborador,c.data,agora=agora)['status']` e `c.status_dia` quando `fonte='lavrado'`. Mesmo juiz da API e PIRAMIDE. app/ponto/status_dia.py:203-221; app/core/juizes.py:2752-2759.

**1124 — ISENTO-FLAG-ATEMPORAL.** Ainda ocorre. Exemplo hipotético: ligar Passe livre em 01/01 às 12h faz o juiz de 30/12 usar a flag nova, quando deveria conservar a vigência anterior. Em 19/12 mediram 1 pessoa/3 dias na 11 e 1/10 na 12. Desenho absorvido por PASSE-LIVRE-PELO-DIA, saída lista do admin. Teto 0. app/colaboradores/models.py:296; app/core/constants.py:13-18; app/ponto/services/cartorio.py:1416-1417; app/docs/BACKLOG.md:2131.
- B: `LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',objeto_id=c.colaborador_id,valor_depois__has_key='isento_ponto').order_by('criado_em','pk')`. Comparar a última flag até `c.data` com `c.colaborador.isento_ponto`, usando o primeiro `valor_antes` para dias anteriores. Sem trilha, [nao verificado]. Exportada e vínculo exigiriam aval. app/colaboradores/views.py:196-209; app/core/models.py:349.

**1097 — EMIS-PAUTA-DEDUP.** Dedup sequencial funciona. Teste de outubro, duas chamadas → uma pauta. O modelo permanece sem unicidade dessa identidade, mas há trava do colaborador. Concorrência danosa e remedição da segunda passada [nao medido]. Fechar entrada independente. Teto 0; migration exigiria `!`. app/chamados/services/fabrica_da_celula.py:253-286; app/pautas/models.py:67-134; app/chamados/tests/test_f1c4_3_emissores.py:220-245.
- B: `Pauta.objects.filter(ancora_tipo='dia',destinatario_departamento='dp',pai__isnull=True,texto__startswith='LIMBO EM COMPETENCIA EXPORTADA').values_list('ancora_id','texto')`. Contar repetições por `ancora_id` (`colab:data`) e marcador `[motivo:...]`, na janela de cada empresa. app/pautas/models.py:86-89; app/chamados/services/fabrica_da_celula.py:251-285.

**1115 — BACKFILL-UNICO.** Registrada. A versão vigente continua declarada por horizonte. A fotografia anterior é comportamento previsto pela L-124. Em 02/11, 38 parciais da 09 ficaram para o backfill. Caso da 09, uma pessoa/um dia, já destinado ao DP em 23/12. app/ponto/services/cartorio.py:162-167,288-307; app/docs/BACKLOG.md:1019-1020.
- B: para `U.filter(veredito_via='cartorio',julgada_em__isnull=False)`, comparar `julgar_celula(c.colaborador,c.data,apply_=False,forcar=True)['cods'].get(c.data)` com `c.protestos`. Contar diferenças. Distinguir fato novo de mudança de regra exige histórico [nao verificado]. app/ponto/services/cartorio.py:1776-1782,2423,2541.
- Corte HORIZONTE-PARA-FRENTE, 02/11 às 13h38, guarda até o backfill único no fim. Teto 0 agora, futuro `!` para exportada. **Ronald, autoriza abrir o BACKFILL-UNICO antes da queda do último horizonte?** app/docs/CORTES.md:869; app/docs/LEIS.md:147.

### Posição do desligamento

**1221 — TOTAL-ATE-A-DATA.** Absorvida pela UI-RESCISAO. Teste soma 5h em 21/12 e 6h em 05/01, total correto 11h até 05/01. Horários das batidas [nao verificado]. O recorte usa DiaPago, conforme L-095. Teto 0. app/folha/tests/test_rescisao.py:451-482; app/folha/services/rescisao.py:126-151; app/relatorios/cartao_pela_celula.py:333-351; app/docs/LEIS.md:115.
- B: `Colaborador.objects.filter(data_demissao__isnull=False)` por competência de `periodo_da_rescisao(c)`, obter `p=posicao(c,agora=agora)`. Comparar `p['resumo']['total_trabalhadas']` com `sum(DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor',data__range=(i,p['ate'])).values_list('horas_trabalhadas',flat=True))`. Contar pessoas e dias abrangidos pelos totais divergentes. Impacto [nao medido]. app/ponto/models.py:318-332.

**1222 — FALTAS-E-AUSENCIAS.** A posição já publica faltas e ausências tipadas. Teste de 09/12, falta de 8h coberta por folga → zero faltas. Horário e impacto atual [nao medido]. Teto 0. app/folha/services/rescisao.py:142-165; app/templates/folha/_rescisao_posicao.html:66-75; app/folha/tests/test_falta_coberta_por_abono.py:167-200.
- B: mesmo universo da 1221, comparar `set(p['faltas'])` com `set(datas_falta_janela(c,i,p['ate'],empresa=e))` e PKs de `p['ausencias']` com `ausencias_do_periodo(c,i,f,para='folha')`. Contar por dia, pessoa e tipo de ausência. app/ponto/turnos.py:2745-2757,3001-3029; app/ponto/models.py:752-779.

**1224 — PORTA-POR-MOTIVO.** Ação alcançável já recebe URL e identidade da pergunta. O caso `nada` publica ausência de porta conforme a regra. Data, horário e número de falhas [nao medido]. Teto 0. app/folha/fora_da_folha.py:327-378; app/chamados/services/tarefa_do_dia.py:903-927,1198-1225; app/docs/CORTES.md:898.
- B: `r=o_que_segura(c,m,a,agora=agora,usuario=dp)` para cada colaborador. Contar `d` em `r['dias']` com fio `admin` ou `colab`, ação existente, sem `portas`, excluindo falta de acesso. Confirmar pelo juiz `tarefa_do_dia`. Motivos gerais sem data contam pessoas. app/folha/fora_da_folha.py:327-378.

**1227 — VIGENCIA-FUTURA.** Parcialmente atendida. Escala futura já entra pelo escritor de vínculo; o painel ainda lê `ativa=True`. Exemplo hipotético: vínculo novo em 01/01 às 19h aparece antecipadamente em 31/12, um dia antes do devido. app/colaboradores/services/vinculo.py:106-191,331-344; app/colaboradores/views.py:329,504; app/escala/alimentacao.py:248-309.
- B: para colaboradores de cada janela, `v=EscalaColaborador.objects.filter(colaborador=c,ativa=True).first()`; contar `(c.pk,d)` quando `v.data_inicio>d` e `vinculo_do_dia_carregado(c.pk,d)` devolve outro vínculo. Para defeito da tela atual, `d=hoje`. Impacto [nao medido]. app/escala/models.py:1130-1136,1273.
- Cruza O280 pelo juiz em app/ponto/calculador/cadastro.py:7,40; PIRAMIDE em app/core/juizes.py:1345; aparência pela tela Vincular. Registro de 29/10 espera complemento do vínculo, literal desse corte em CORTES [nao verificado]. Corte posterior permite troca desde amanhã, app/docs/CORTES.md:4452-4469. Teto proposto após medida: uma volta, com `!`. **Ronald, libera abrir a vigência futura pela porta única do vínculo?**

### Plantio, escala e motor

**1139 — GRADE-FOLGA-GERADOR.** Ainda erra: gerador consulta folga do próprio vínculo. A folga manual anterior pertence à pessoa. Medida de 19/12 às 17h56: duas pessoas, três dias (06, 08 e 13/11), zero na 12 e futuro naquele censo. Horários e dinheiro [nao verificado]. Lista ao DP, teto 0. app/escala/models.py:1570-1601; app/ponto/precedencia.py:226-271; app/docs/CORTES.md:868; app/docs/RELATO.md:7000.
- B: `U.filter(origem='gerada',escala_geradora__isnull=False,trabalha=True)`. Para cada célula, `h=folga_lancada_do_dia(folgas_lancadas_do_periodo(c.colaborador,c.data,c.data).get(c.data),c.escala_geradora)`. Contar quando `h` existe, pertence a outro vínculo, é manual (`calendario_origem_id is None`) e o gerador responde trabalho. app/escala/models.py:1882-1900. Cruza PIRAMIDE pelo juiz registrado em app/core/juizes.py:213, O280 pela entrada do cadastro. Cura futura exige `!`.

**1193 — PLANTIO-ENVELOPE-PELO-GERADOR.** Já faz. Caso de teste de 21/07, DNA indica 07h, template 09h, resultado 07h correto. O plantio passa o vínculo ao leitor dos marcos congelados. Impacto atual [nao medido]. Teto 0. app/chamados/juizes.py:355-361; app/escala/servico_jornada.py:69-96; app/escala/models.py:1368-1403; app/escala/tests/test_celula_dia.py:294-305.
- B: `U.filter(dna__marcos__isnull=False)`, obter `ec=escala_vigente(c.colaborador,c.data)` e comparar `marcos_turno(ec.tipo_escala,c.data,ec=ec)` com a chamada sem `ec`. Contar exposição ao defeito antigo. O juiz de vínculo também é usado pelo livro dos toques e ESMERIL em app/api/views.py:609-614.

**1235 — FIO-MORTO-SEM-REPARADOR.** Há reparação genérica, mas certas vias de identidade impedem ressuscitar pergunta. Registro de 29/10 traz três casos e #22914. Ensaio de 22/11 às 21h36 registrou 224/45, sem separar esta classe. Irreparabilidade residual [nao medido]. Teto 0 construção, uma leitura proposta na dona. app/chamados/models.py:1574-1658,4021-4031; app/chamados/juizes.py:1660-1670; app/docs/RELATO.md:18629.
- B: `D=censo(agora=agora,limite=CelulaDia.objects.count())['celulas_do_fio_morto']`; consultar `ChamadoColaborador.objects.filter(celula_id__in=D,status_local__in=COBRANCA,modulo_origem__in=FURO_MODULES,celula__data__range=(i,f),colaborador__empresa=e)`. Reter pergunta materializada de via de identidade, morta pelo juiz `pergunta_viva`, que `ch.perguntas_a_ressuscitar()` não oferece. Contar pares por via. app/chamados/services/vigia_fio.py:296-330,435-466; app/chamados/models.py:3038-3076.
- Cruzamento direto com livro dos toques em app/chamados/management/commands/vigiar_fio_morto.py. Corte FIO-MORTO-E-ESTRUTURAL manda medir a lâmpada sem fio ou ação. Aval de 29/10 registrado em BACKLOG:1235, literal específico [nao verificado]. app/docs/CORTES.md:760.

**1136 — V3-HE-NOTURNA-POR-PECA.** V2 ainda erra. Em teste de 31/12, 22h–07h, pausa 05h30–06h30, 480 trabalhados e 420 previstos: responde 0 HE noturna, deve 60 minutos. Em 31/10 às 21h16, zero impacto nas competências 09/10, 607/632 pessoas, 33 com flag. O280 fatia 7 absorveu a cura e pousou em 31/12 às 21h24. app/ponto/motor_calculo_v2.py:473-478; app/docs/BACKLOG.md:1136; app/ponto/tests/test_v3_noturno_dos_julgados.py:85; app/docs/RELATO.md:32444.
- B: `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor').filter(Q(horas_extras_50__gt=0)|Q(horas_extras_100__gt=0))`. Comparar, mantendo iguais os totais de HE, as duas rubricas noturnas gravadas com `noturno_dos_julgados` pelo caminho real de `diff_calculador --dia-e-pares-v3 --mes M --ano A`. Estratificar prorrogação ativa e trecho extra após 05h. Contar pessoas/dias divergentes e confirmar a causa no V2. app/ponto/models.py:318-339; app/ponto/management/commands/diff_calculador.py:69-97. Nova medida [nao medido].
- Corte V3-SEGUNDO-BLOCO soltou a fatia 7 em 31/12, protegendo motor atual e entregue. Teto adicional 0; qualquer cura no V2 exige `!`. app/docs/CORTES.md:4635-4650.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1111 | CODS | JA FAZ | Ato isolado desde novembro | app/ponto/services/cartorio.py:1055 |
| 1110 | Status entregue | JA FAZ | D5 completa o carimbo | app/ponto/services/cartorio.py:1008 |
| 1145 | 4 | JA FAZ | Lavra autorizada em entregue | app/ponto/management/commands/lavrar_status_competencia.py:10 |
| 1145 | 5 | JA FAZ | Trilha do admin existente | app/ponto/portas/celula.py:1945 |
| 1145 | 6 | FATIA DE E2 | Lacuna A2 na impressão | app/docs/BACKLOG.md:1095 |
| 1145 | 7 | JA FAZ | Calendário lê D4 | app/docs/BACKLOG.md:1021 |
| 1124 | Isento | LISTA AO DP | Medida pequena, lista do admin | app/docs/BACKLOG.md:2131 |
| 1097 | Pauta | FECHAR | Dano concorrente sem caso provado | app/chamados/services/fabrica_da_celula.py:253 |
| 1115 | Backfill | ESPERA PALAVRA | Horizonte ainda declarado | app/docs/CORTES.md:869 |
| 1221 | Total | JA FAZ | Recorte até desligamento | app/folha/services/rescisao.py:140 |
| 1222 | Faltas | JA FAZ | Posição publica ambas as informações | app/folha/services/rescisao.py:163 |
| 1224 | Porta | JA FAZ | Ação recebe destino | app/folha/fora_da_folha.py:327 |
| 1227 | Vigência | ESPERA PALAVRA | Registro condicionado e dado de vínculo | app/docs/BACKLOG.md:1227 |
| 1139 | Folga | LISTA AO DP | Três dias medidos em duas pessoas | app/docs/RELATO.md:7000 |
| 1193 | Plantio | JA FAZ | Lê os marcos congelados | app/escala/models.py:1368 |
| 1235 | Fio morto | FATIA DE livro dos toques | Medir vias residuais pelo vigia | app/chamados/services/vigia_fio.py:296 |
| 1136 | HE noturna | FATIA DE O280 | Absorvida pela fatia 7 pousada | app/docs/RELATO.md:32444 |

**Nenhum pedido de construtor independente abre.** Os saldos têm dona, saída existente ou autorização pendente. CLAUDE.md:261-283. Contagens atuais de produção sem medida registrada permanecem [nao verificado].

## 01/01 14:08 · sessao bd9dc49d2446 · - · - · origem=Ronald (tmux)

- **1324 — JA FAZ.** Avisos e Chamados têm contagens separadas, vindas da projeção única. Corte posterior em `app/docs/CORTES.md:2049-2055,2426`, código `app/core/views.py:257-260`, `app/templates/core/dashboard_colaborador_v2.html:76-82`.
- **1325 — JA FAZ na web.** Cabeçalho apresenta o plantão, texto apresenta a saída civil, lida do marco. `app/chamados/models.py:3702-3710`, `app/chamados/juizes.py:1102-1115`, `app/templates/chamados/partials/_formulario_pergunta.html:13-23`. API antiga envia somente o texto da saída (`app/api/views.py:2521-2538`), desenho nativo [nao verificado].
- **1330 — achado.** Contador da confirmação de ciência usa todos os colaboradores exibidos, inclusive os totalmente decididos. Dois colaboradores, somente um pendente, resulta em “1 dia, 2 colaboradores”, embora o ato alcance somente um. `app/ponto/services/gestao_he.py:388-405,461-463`, `app/templates/ponto/gestao_he.html:83,347`. Impacto atual [nao medido]. Autorizar período de uma pessoa já foi permitido pela O214 (`app/docs/BACKLOG.md:1345`). A pergunta sobre autorizar apenas uma ponta permanece [nao verificado].
- **O21 — JA FAZ no dado.** A grade ainda usa cor própria no chip de ausência, em vez da cor do veredito publicado. `app/templates/colaboradores/partials/_calendario_grade.html:110-111`. Saldo de aparência, com cruzamento da PILULA-UMA-MEDIDA. `app/docs/CORTES.md:5018-5039,5113-5130`.
- **O25 — JA FAZ.** Primeira batida deixou de determinar o piso. `app/ponto/services/espelho.py:20-49,1329-1335`. Drawer atual começa pelo vínculo. `app/colaboradores/services/drawer.py:134-143`.
- **O26 — JA FAZ.** Wizard de 12x36 aceita horário por dia, autoridade congela os marcos na célula. `app/templates/escala/wizard_tipo_escala.html:268-310`, `app/escala/models.py:394-410`, `app/ponto/management/commands/gerar_celulas.py:73-111`. Teste de domingo 08–14 e segunda 07–19 em `app/escala/tests/test_w12x36_hpd.py:24-58`.

Sondas e detalhes enviados ao agente principal. Nenhuma consulta de produção executada.

## 01/01 14:07 · sessao 9d2df910f3cb · - · - · origem=Ronald (tmux)

- **O109 — FECHAR como independente, absorvido por O280.** A hipótese foi descartada em 02/10, mas o próprio registro exige refazer o DIFF após O111. A porta antiga mantém hi/hf para cada período; o motor novo já alinha as pontas internas do turno partido. `app/docs/RELATO-ARQUIVO.md:31251`, `app/ponto/calculador/alimentacao.py:325`, `app/ponto/calculador/pontualidade.py:47`. Caso sintético 02/12, 07–11/15–19, saída 10:40, demais batidas exatas: calculador antigo zera 20 min de antecipada que o motor deve julgar. Caso atual em produção [nao verificado].
- **O110 — JA FAZ a distância, FECHAR os limiares duplicados sem dano demonstrado.** Seis lugares agora usam a mesma função; 300 e 660 ainda se repetem. Marco 23:50, resposta 00:10, distância correta 20 min. `app/escala/regua_defesa.py:393`, `app/chamados/juizes.py:2089`, `app/chamados/juizes.py:2148`, `app/chamados/juizes.py:2196`, `app/escala/tests/test_distancia_do_marco_tem_um_dono.py:49`. Contagem histórica de 2.000 pares e 3.033 testes em `app/docs/BACKLOG.md:1440`.
- **O111 — JA FAZ os três mecanismos.** col196 01/10, 18:58–00:00 e entrada aberta 01:06: de 357,88 min falsos para zero; col932 23/09, par de oito segundos: de 518 min para zero pela guarda compartilhada de 360 s; col516 22/09, 19:06–07:04 contra 19:06–22:14: os pares agora vêm do motor. `app/ponto/management/commands/diff_calculador.py:221`, `app/ponto/motor_calculo_v2.py:1310`, `app/ponto/calculador/alimentacao.py:8`. Medida histórica +29,96h→−1,85h, dez colaboradores, `app/docs/BACKLOG.md:1439`.
- **O119 — JA FAZ.** Teste de 22/09/2026 com pausas 09:15–10:40 e 14:16–15:40 exige 169 min, antes retornava 85. Juiz entrega duas janelas e motor recupera os segundos. `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:46`, `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:100`, `app/ponto/juiz_batida.py:383`, `app/ponto/motor_calculo_v2.py:775`. Impacto histórico um colaborador; 12,59h HE em nove dias, `app/ponto/juiz_batida.py:376`.

Sondas exatas comunicadas ao agente principal. Medidas dez/jan [nao medido]. Teto zero para cada obra independente. O109/O111 cruzam O280; motor v2 requer `!` (`app/docs/CORTES.md:3934`).

## 01/01 14:06 · sessao 60423b9122b7 · - · - · origem=Ronald (tmux)

- 1111 **JA FAZ**. Isolamento do ato em `app/ponto/services/cartorio.py:1055–1060,1177–1188,1274–1279`; prova de frota em `app/docs/RELATO-ARQUIVO.md:48020`.
- 1110 **JA FAZ**. D5 alcança entregue desde 02/11, com 35.435 status nulos completados e 21 TXT intactos. `app/docs/RELATO-ARQUIVO.md:48100`, `app/ponto/management/commands/lavrar_status_competencia.py:10–16`. DiaPago [nao verificado].
- 1145(4) **JA FAZ**. Liberação expressa da lavra de status em entregue. `app/ponto/management/commands/lavrar_status_competencia.py:10–16`.
- 1145(5) **JA FAZ**. Trilha de status e veredito, incluindo admin. `app/ponto/portas/celula.py:1945–1965`.
- 1145(6) **FATIA DA E2**. Lacuna de A2 na impressão e salto de status preenchido. `app/docs/BACKLOG.md:1095`, `app/ponto/services/cartorio.py:504–596,1002`.
- 1145(7) **JA FAZ**. Calendário lê D4 desde o pouso E4. `app/docs/BACKLOG.md:1021`, `app/colaboradores/services/calendario.py:862–866`.
- 1124 **LISTA AO DP**, absorvida no desenho MODO-COMUM-PASSE-LIVRE-PELO-DIA, medida de 19/12 em 12/2026 de uma pessoa e dez dias. `app/docs/BACKLOG.md:2131`, `app/docs/RELATO.md:6345`.
- 1097 **FECHAR** entrada independente sem dano comprovado. Dedup sequencial existente, concorrência [nao medido]. `app/chamados/services/fabrica_da_celula.py:253–286`, `app/chamados/tests/test_f1c4_3_emissores.py:220–245`.

Sondas e referências dos modelos enviadas ao agente principal. Nenhum comando de produção ou escrita executado.

## 01/01 14:06 · sessao 390ffbe14f9d · - · - · origem=Ronald (tmux)

- **O29 — FATIA DE O30-F3-CONSTRUIR.** Relatório mínimo tem prévia, CSV e ZIP, sem PDF nem seleção de colaborador. `app/relatorios/views.py:382-399`, `app/templates/relatorios/atestados_lote.html:10-53`. A fatia maior permanece aberta. `app/docs/BACKLOG.md:2479,2722`.
- **O13 — JA FAZ.** A saída de 02/09 às 07:01 aparece no plantão iniciado em 01/09 às 19:00, conforme teste existente. `app/ponto/services/espelho.py:497-505`, `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:95-108`.
- **O51 — JA FAZ.** Coluna `S.ANT` existe e imprime a rubrica lavrada. `app/relatorios/pdf_espelho.py:548,558-568,630-634`, `app/ponto/services/dia_pago.py:994-1011`.
- **O52 — ESPERA PALAVRA.** A cobertura aprovada ainda antecede a decisão de folga na palavra do dia. `app/ponto/turnos.py:3035-3052`, `app/ponto/services/dia_decidido.py:400-410`. Absorvido pelo O54, atualmente congelado. `app/docs/BACKLOG.md:1538`, `app/docs/CORTES.md:3701`.
- **GESTAO-DE-CAMPO-F2(1) — JA FAZ.** Direito migrou para conta de campo ativa, com módulo Minha equipe. `app/core/views_quadro.py:20`, `app/core/views_contas_setores.py:56`, `app/colaboradores/mixins.py:348-364`.
- **F2(2–3,5–6) — ESPERA PALAVRA.** Há provas parciais das rotas, ausência do quadro e superusuário, mas faltam os casos específicos registrados, sem impacto medido. `app/core/tests/test_gestao_campo.py:139-160`, `app/core/views_gestao_campo.py:111-124`, `app/chamados/views.py:706-711,774`.
- **F2(4) — ESPERA PALAVRA, e ! se tocar a migration.** O teste de reversão não concede a permissão antes de revertê-la. `app/core/tests/test_gestao_campo.py:695-719`. O corte exige aval novo para cada fatia. `app/docs/CORTES.md:1536`.

Consultas de leitura e respectivas limitações foram enviadas ao agente principal. Nenhuma execução de produção, teste ou escrita foi realizada. [nao verificado]

## 01/01 14:06 · sessao 6f3f4a7a961f · - · - · origem=Ronald (tmux)

- **1139 — LISTA AO DP.** Gerador ainda erra ao ignorar folga manual do vínculo anterior: `app/escala/models.py:1570-1601`. O juiz correto está em `app/ponto/precedencia.py:226-271`, conforme `app/docs/CORTES.md:868`. Entrada de 19/12 às 17:56 mediu 2 pessoas, 3 dias na competência 11, zero na 12 e futuro. Dinheiro [nao verificado]. `app/docs/RELATO.md:7000`. Teto zero agora.
- **1193 — JA FAZ.** Plantio consulta os marcos congelados pela sequência `app/chamados/juizes.py:355-361` → `app/escala/servico_jornada.py:69-96` → `app/escala/models.py:1368-1403`. Caso de 21/07/2026, DNA 07:00, template 09:00, resultado correto 07:00. `app/escala/tests/test_celula_dia.py:294-305`. Teto zero.
- **1235 — FATIA DO LIVRO DOS TOQUES.** Vigia e porta de reparo existem, mas precisam de medição residual por via de identidade. `app/chamados/services/vigia_fio.py:296-466`, `app/chamados/models.py:1574-1658`, `app/chamados/juizes.py:1660-1670`. Histórico de 22/11 às 21:36 registra fio morto 224/45 após ensaio E4D, sem estratificação da classe. `app/docs/RELATO.md:18629`. Cruzamento `app/chamados/management/commands/vigiar_fio_morto.py`. Teto zero até a medida.

Sondas exatas com campos verificados foram enviadas ao coordenador. Nenhuma consulta de produção foi executada.

## 01/01 14:06 · sessao bc1a7feb97af · - · - · origem=Ronald (tmux)

- **1221 — JA FAZ.** UI-RESCISAO absorveu o recorte. `folha_manda` lê `DiaPago` até a saída ou ontem. O teste prevê 11 horas até 05/01, somando 5h e 6h (`app/relatorios/cartao_pela_celula.py:333-351`, `app/folha/tests/test_rescisao.py:451-482`).
- **1222 — JA FAZ.** A posição publica faltas decididas e ausências tipadas. O teste de 09/12 demonstra falta de 8h coberta por folga, resultando em zero faltas (`app/folha/services/rescisao.py:142-165`, `app/folha/tests/test_falta_coberta_por_abono.py:167-200`).
- **1224 — JA FAZ.** As ações alcançáveis recebem URL e identidade da pergunta. A falta de porta é publicada explicitamente conforme o corte (`app/folha/fora_da_folha.py:327-378`, `app/chamados/services/tarefa_do_dia.py:924-927`, `app/docs/CORTES.md:898`).
- **1227 — ESPERA PALAVRA.** Escala futura já pode ser registrada, mas o painel ainda seleciona pelo vínculo ativo. A troca de posto vale amanhã, sem agendamento arbitrário. Exige autorização para vínculo, teto proposto de uma volta após medir. Corte original literal em CORTES [nao verificado]. Registro vigente em `app/docs/BACKLOG.md:1227`, `app/colaboradores/views.py:329`, `app/escala/models.py:1226`, `app/docs/CORTES.md:4452-4469`.

Sondas e evidências adicionais encaminhadas ao agente principal. Produção de dezembro e janeiro [nao medido]. Nenhum arquivo alterado.

## 01/01 13:59 · sessao 20476e260df5 · ENTRADA-LOTE27-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: app/escala/folgas.py:769

As 14 linhas conferem com o BACKLOG da cópia. O anexo separado, os logs e os resultados das sondas de dezembro e janeiro estão [nao verificado].

**Regra de entrada.** Menos de dez colaboradores, sem dinheiro errado exportado, leva à lista ao DP ou aviso. Dependência de juiz leva à fatia da dona. Motor, dado de escala, vínculo e gravado exportado exigem `!`. (CLAUDE.md:194-196,255-283; LEIS.md:124.)

### Consultas somente de leitura

Usar `e` para empresa, `(m,y)` para `(12,2026)` e `(1,2027)`, `a,b=janela_fechamento(m,y,e)` e `t=timezone.now()`. Contar pessoas distintas e pares distintos `(colaborador_id,data)`. Janeiro ainda contém dias futuros. (app/ponto/janelas.py:66-70.) Resultados [nao medido].

| Sonda | Consulta e alcance |
|---|---|
| Q1 — 747(4) | `FechamentoMensal.objects.filter(colaborador__empresa=e,mes=m,ano=y,previsto_em__isnull=True)`. Reter mensais exportados ou guardados por `empresas_com_competencia_guardada`. Conta pessoas. Dias do dano histórico [nao verificado]. (ponto/models.py:403-457; ponto/services/fechamento.py:1956,2118.) |
| Q2 — feriados | `CD=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(a,b))`. Para cada célula, `ec=escala_vigente(c.colaborador,c.data)`. Reter feriados por `eh_feriado_do_posto(ec.posto,c.data)`. (escala/models.py:1978; escala/servico_jornada.py:15; colaboradores/services/feriado_do_posto.py:47.) |
| Q3 — 747(6a) | Q2, vínculo ativo fora da marca declarada do posto, comparar `trabalha_em_feriado` com `padrao_trabalha_em_feriado(ec.tipo_escala,ec.posto,cargo=ec.colaborador.cargo)` e com o desejado pelo sincronizador. Conta divergência candidata de cadastro. (escala/models.py:1165; colaboradores/management/commands/sincronizar_feriado_admin.py:44-61.) |
| Q4 — 747(6b) | Q2, restringir `escala_geradora_id__in=LogAuditoria.objects.filter(modelo='EscalaColaborador',acao='criar',descricao__startswith='TRECHO RETROATIVO').values_list('objeto_id',flat=True)`. Comparar flag com `chave_ao_nascer`. Cargo e marca históricos [nao verificado]. (core/models.py:349; colaboradores/services/feriado_do_posto.py:194.) |
| Q5 — 747(6c) | Q2, selecionar `fatos_do_dia(c.colaborador,c.data)['faixa']=='trabalho'` e `not cobra_no_dia(ec.posto,c.data)`. Conta aplicações legítimas do veto. (ponto/precedencia.py:437; colaboradores/services/feriado_do_posto.py:60.) |
| Q6 — 1023 | `CD.filter(julgada_em__isnull=False,veredito__isnull=False,veredito_via__isnull=True,status_dia__isnull=True).exclude(veredito='')`. Candidatas ao D5, cuja impressão também precisa conferir. (ponto/services/cartorio.py:995-1011,1501; escala/models.py:1978.) |
| Q7 — 1026 | `CD.filter(status_dia='sem_certidao').exclude(status_rotulo=ROTULO_STATUS['sem_certidao'])`. Conferir também status diferente com o mesmo rótulo. Atribuição do dono pela L-099 ainda pendente. (ponto/status_dia.py:48-51,300-302; LEIS.md:124.) |
| Q8 — 1037 | Para cada par de CD, calcular `status_do_app(status_do_dia_lavrado(c.colaborador,c.data,agora=t)['status'])` e confrontar com as onze traduções do aval. O recorte efetivo da API é mês civil. (ponto/status_dia.py:75-93,203; api/views.py:1373,1493-1511.) |
| Q9 — 955 | `PerguntaDisputa.objects.filter(pk__in=sem_dia_na_saida()['pks'],disputa__colaborador__empresa=e,data_evento__range=(a,b))`. Separar pelo `.motivo` de `_episodio_sem_dia(p,{})`, quando houver recusa. Contar separadamente pessoas com `data_evento__isnull=True`, pois o dia é indeterminado. (chamados/services/fio.py:1837-1867,2360-2405.) |
| Q10 — 957/1047 | `censo_alcance(empresas=[e],agora=t,competencia=(m,y),limite=10**9)['alcance_dias']`. Par nos índices 1,2. Classe d no índice 5, e com detalhe `dia_na_lista_dono_*` no 6, sem porta no 4. Guardadas são excluídas. (chamados/services/vigia_fio.py:524-584,629,688-709.) |
| Q11 — 1049(1,7) | `C=ChamadoColaborador.objects.filter(colaborador__empresa=e,celula__data__range=(a,b))`, `V=particionar_verbos(qs_vivos(),agora=t)['mapa']`. Para (1), `silenciado_ate<=t` e `V[ch.pk]==HISTORICO`. Para (7), `silenciado_ate>t`, `V[ch.pk] is None` e ausente de `qs_na_fila(agora=t)`. (chamados/models.py:52-105; chamados/services/verbos.py:30-51; painel.py:162-253.) |
| Q12 — 1049(2) | Q10, selecionar rota `escala_nao_descreve_o_dia` e papel `fora da lista do admin`. Conferir aceites validados na origem. (chamados/services/vigia_fio.py:252-272,524-545.) |
| Q13 — 1049(3) | `CD.filter(trabalha=True)` e `EscalaColaborador.objects.filter(ativa=True,colaborador__empresa=e,colaborador__situacao='ativo')`. Aplicar `periodos_do_dia` e o acumulador C2 de jornada completa, mínimo oito dias e diferença acima de `TOLERANCIA_JORNADA_MIN`. Repetir com janela oficial e janela fixa 21. (escala/services/cadastro_realidade.py:270-321; ponto/juiz_batida.py:225; escala/models.py:1130-1137,1978.) |
| Q14 — 1049(5)/848/858 | `P=PerguntaDisputa.objects.filter(disputa__colaborador__empresa=e,data_evento__range=(a,b),conversa=False)`. Para validação, contar divergências do campo `validada` por `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())`. Para B2b, selecionar `pergunta_viva(p)` e competência entregue do dia real. (chamados/models.py:3040-3077,5123-5158; chamados/services/vigia_fio.py:839.) |
| Q15 — 1049(6) | CD, calcular `tarefa_do_dia(c.colaborador,c.data,t)` e `porta_da_tarefa(tarefa)`. Contar tarefas de chamado com porta de fila e número ausente. (chamados/services/tarefa_do_dia.py:1238,1317; folha/portas_retencao.py:411.) |
| Q16 — 858(F1,F2) | `Pauta.objects.filter(ancora_tipo='competencia',ancora_id=f'{e.pk}:{y}-{m:02d}',texto__startswith='[FIO-E0-V4-E4B-S143]')`. Conta registros candidatos. O rollback impede reconstruir exatamente pessoas e dias do ato desfeito. (pautas/models.py:84-99; chamados/services/fecho_runtime.py:49-69.) |
| Q17 — 858(F4,F5,F8) | Q14 com `q_carimbo_desfazivel(so_disputa_aberta=True)`, comparar a guarda de `p.data_evento` com `_dia_de_turno_da_pergunta(p)`. Separadamente, `conversa=True` para dias civis e comparar `pergunta_respondida(DecisaoPergunta.composta(p))` com `bool(p.respondida_em)` para F8. (chamados/services/vigia_fio.py:818-839; relavra_via.py:171; folha/previa.py:150-154.) |
| Q18 — 898 | Para cada início candidato D em `a..b`, obter vínculo anterior e próximo vínculo pela consulta de `vinculo.py:1262-1268`. `FolgaDia.objects.filter(escala_colaborador=atual,calendario_origem__isnull=True,data__gt=D+timedelta(days=31))`. Reter folgas fora da cobertura do novo intervalo. Tentativas efetivas de troca [nao verificado]. (escala/models.py:1130-1136,1879-1889.) |
| Q19 — 1061 | `emitir_furo_retroativo --empresa E --ini A --fim B`, em dry, contando pares únicos nas linhas `[EMITE]`. A população do emissor é mensurável. O efeito diferencial do parâmetro é zero por leitura do código. (ponto/management/commands/emitir_furo_retroativo.py:107-162; ponto/supra_juiz.py:395-452.) |

### Fecho por item

Caminhos abreviados abaixo partem de `app/`. Teto zero significa nenhuma volta nova. Nos casos antigos cujo dia, horário ou número individual não consta do dado, esse exemplo é [nao verificado].

| BACKLOG | Item | Saída | Motivo | Leitura, impacto, cruzamento e teto |
|---|---|---|---|---|
| 747 | 4. Carimbo | JA FAZ | Proteção já pousada | Em 04/12, dois mensais da competência 09 perderam carimbo. Guarda no ar desde 19/12 02:32. Hoje protege o exportado. Q1. Teto 0. (BACKLOG.md:1555; CORTES.md:1097; ponto/services/fechamento.py:2118-2135.) |
| 747 | 6. Sincronizador | LISTA AO DP | Regra histórica ainda diverge do nascimento | Exemplo sintético 25/12, 08h, um vínculo comercial sem marca: sincronizador propõe True, nascimento responde False. Preferência histórica exige conferência. Q3, [nao medido]. Alterar vínculo ou apagar comando exige `!`. Teto 0. (colaboradores/management/commands/sincronizar_feriado_admin.py:44-61; escala/models.py:1165-1187.) |
| 747 | 6. Trecho retroativo | LISTA AO DP | Copiador ainda pode herdar flag indevida | Exemplo sintético 25/12, 08h, posto declarado fechado e flag anterior True: copia True, juiz responde False. Q4, [nao medido]. Dado de vínculo exige `!`. Teto 0. (colaboradores/services/vinculo.py:1082-1089; feriado_do_posto.py:194-208.) |
| 747 | 6. Veto do posto | JA FAZ | Veto corresponde à regra do posto | Em 25/12 às 08h, um posto declarado fechado veta cobrança mesmo com flag True. Q5. Teto 0. (ponto/management/commands/detectar_ausencias.py:621-637; colaboradores/services/feriado_do_posto.py:48-70.) |
| 1023 | Reverter | FECHAR | Guarda evitou o cenário perigoso | Via nula zero em 02/11, D5 fechada 01/01 08:27. Q6. Reversão do r8 [nao verificado]. Teto 0. (BACKLOG.md:1022-1023.) |
| 1026 | Rótulo | FECHAR | Três células antigas, dano atual sem prova | Medida de 02/11. D5 pula status já gravado. Q7, dono a apurar pela L-099. Teto 0. (BACKLOG.md:1026; ponto/services/cartorio.py:995-1011.) |
| 1037 | Mapa do app | JA FAZ | Adaptador único já entregue | Às 08h de 01/01, um status `irregular` vira `alerta`, conforme o mapa. Q8. Pouso registrado em 04/11. Cruza livro dos toques e ESMERIL-V2 em `api/views.py`. Teto 0. (ponto/status_dia.py:75-93; api/views.py:1493-1511; RELATO-ARQUIVO.md:47966.) |
| 955 | Origem inexistente | FECHAR | Recusa já contada | Q9. Fechada em 13/12 18:22. (BACKLOG.md:955; chamados/services/fio.py:1837-1867,2378-2387.) |
| 955 | Origem de outro colaborador | FECHAR | Recusa já contada | Q9. Mesmo contador, motivo próprio. Teto 0. (chamados/services/fio.py:2387-2405; BACKLOG.md:955.) |
| 955 | Origem sem dia | FECHAR | Recusa já contada | Q9. Mesmo contador, motivo próprio. Teto 0. (chamados/services/fio.py:2387-2405; BACKLOG.md:955.) |
| 957 | Definição d | FECHAR | Definição já distinguida, ganho sem retrato | Em 08/11, d 630→661, zero em `e/dia_na_lista_dono_*`. Exemplo sintético 20/12 08h, um colab na lista com dia ausente dá d. Dia presente com dono ESTRUTURA dá e. Q10. Teto 0. (vigia_fio.py:688-709; BACKLOG.md:957.) |
| 1049 | 1. Silêncio vencido | FECHAR | Dona fechada após nova medida | Ainda existe classificação HISTORICO. Registro de 24/12: dez casos, nove legítimos e um já na lista, zero na competência atual/anterior. Q11. Teto 0. (BACKLOG.md:933; CORTES.md:842; chamados/services/verbos.py:48-51.) |
| 1049 | 2. Aceite sem porta | LISTA AO DP | Cadastro cabe na mesa existente | Dois dias registrados em 31/10. Aceite e dono CADASTRO já têm leitura. Q12. Teto 0. (RELATO-ARQUIVO.md:48334; chamados/services/vigia_fio.py:252-272; LEIS.md:124.) |
| 1049 | 3. Relógio | FECHAR | Dano do relógio sem medida | `date.today()` permanece. Em 31/12 21h30 local, servidor em UTC poderia ler 01/01; fuso real e efeito [nao verificado]. Q13. Teto 0. (escala/services/cadastro_realidade.py:287-321; CLAUDE.md:126.) |
| 1049 | 5. Validação | JA FAZ | Escritores agora declarados | JUIZES registra os caminhos adicionais. Limpeza da decisão anterior é explícita. Q14. Teto 0. (docs/JUIZES.md:43-44; chamados/services/disputa_emissao.py:1725,1846.) |
| 1049 | 5. Tabela de donos | FECHAR | Tradução por chamado, divergência sem prova | Comparar Q11 com a tradução de `ficha.py:159-160`. [nao medido]. Teto 0. (colaboradores/services/ficha.py:159-160; chamados/juizes.py:1921-1937.) |
| 1049 | 5. Selo | FECHAR | Limitação de teste sem caso atual | Cópia de conjunto de donos merece conferência na obra dona quando houver divergência. Q12. Teto 0. (chamados/tests/test_o261e_f5_alcance.py:329; BACKLOG.md:1049.) |
| 1049 | 6. Número na gaveta | JA FAZ | Número já publicado no retrato | Campo `fila` publicado. Exibição literal do número [nao verificado]. Q15. Teto 0. (folha/portas_retencao.py:411; templates/folha/_retrato_o_que_fazer.html:70-86.) |
| 1049 | 7. Universo da fila | FECHAR | Registro silencioso sem prejuízo demonstrado | Chamado sem verbo pode aparecer como registro sem porta de ação. Q11, [nao medido]. Teto 0. (chamados/services/painel.py:194,248-253; tarefa_do_dia.py:862.) |
| 848 | i. F0 | JA FAZ | Instrumentos desligados já pousaram | No ar em 24/11 05:4x, efeito zero registrado. Teto 0. (BACKLOG.md:2528; chamados/services/fio.py:2121-2144.) |
| 848 | ii. Escritas | FATIA DE E4C-F1-B2b | Trabalho pertence à cerca existente | Em 18/11, 39 sítios restantes, três escritas fora da guarda. Q14. Sete fatias restantes, teto de voltas [nao verificado]. (RELATO-ARQUIVO.md:45020,45037; BACKLOG.md:848.) |
| 848 | iii. Portas humanas | FATIA DE E4C-F1-B2b | Corte posterior liberou as portas | Aval de 24/11 08:41, K6 e tardias para Pauta DP. Remedir a guarda após O121. Q14. Migration ou gravado exportado exigem `!`. (PROMPTS.md:2870; BACKLOG.md:849.) |
| 858 | F1. Recusas | FATIA DE E4C-F1-B2b | Lote pode sobreviver ao rollback | Caso sintético 01/01 10h, um ato desfeito e duas perguntas: publica recusa, deveria descartar o lote. Q16. Teto da dona. (chamados/services/fecho_runtime.py:24-39; disputa_emissao.py:2211-2215.) |
| 858 | F2. Exceção | FATIA DE E4C-F1-B2b | Perde a segunda causa da falha | Caso sintético 01/01 10h, um veto seguido de RuntimeError: retorna `(None,vetadas)`, deveria tornar a exceção observável. Q16. Teto da dona. (chamados/services/fio.py:2107-2119.) |
| 858 | F3. Comentário | FECHAR | Comentário obsoleto sem efeito | SAVEPOINT existe. Pessoas/dias não se aplicam ao comentário. Teto 0. (chamados/services/disputa_emissao.py:2200-2202; fio.py:2094.) |
| 858 | F4. Data crua | FATIA DE E4C-F1-B2b | Leitor ainda contorna dia do juiz | Vigia pergunta pela data gravada. Q17, [nao medido]. Teto da dona. Arquivo `vigia_fio.py`. (chamados/services/vigia_fio.py:818-835; chamados/juizes.py:373-377.) |
| 858 | F5. Dois significados | FECHAR | Dia civil da conversa tem significado próprio | Q17. Nenhum dano adicional comprovado. Mudança de migration exigiria `!`. Teto 0. (chamados/models.py:3457,3475; chamados/juizes.py:373.) |
| 858 | F6. RED | JA FAZ | Matriz já distingue quatro abridores | Testes com mutantes distintos no código. Resultado de execução [nao verificado]. Teto 0. (chamados/tests/test_e4c_b2_cerca_retratar.py:599-624.) |
| 858 | F7. Comentário | FECHAR | Escopo textual impreciso sem efeito | A cerca delimita o ato. Sem consulta de dano do comentário. Teto 0. (chamados/reconciliador.py:574-575; chamados/services/fio.py:2097-2099.) |
| 858 | F8. Prévia | JA FAZ | Prévia lê o juiz composto | Q17, impacto contrafactual [nao medido]. Teto 0. (folha/previa.py:150-154; chamados/models.py:5184-5198.) |
| 898 | Frase da folga | ESPERA PALAVRA | Conselho errado, recusa correta | Teste de 28/12 21h30, troca 29/12 e folga 15/02, 48 dias: manda esperar 31 dias, o correto é informar vínculo incompatível. Q18. Uma volta proposta, somente frase. (escala/folgas.py:762-769; colaboradores/tests/test_troca_de_posto_leva_a_escala.py:231-249; CORTES.md:4593.) |
| 1047 | Juiz da porta | JA FAZ | Juiz registrado, leitores migraram | Juiz existe. Folha e vigia usam a tarefa do dia. Q10, nova medida [nao medido]. Cruza Pirâmide em `core/juizes.py`. Teto 0. (chamados/juizes.py:1940; core/juizes.py:155,313; folha/fora_da_folha.py:72-96.) |
| 1061 | Parâmetro inerte | FECHAR | Parâmetro não altera a classe consumida | Emissor continua consumindo FURO_SEM_COBRANCA. Q19. Sem dano provado. Teto 0. (ponto/supra_juiz.py:395-452,549-552; ponto/management/commands/emitir_furo_retroativo.py:107-116.) |
| 917 | Comentário | FECHAR | Escritor legítimo, comentário velho | Lei já atendida pela porta de gravação. Cruza livro dos toques em `ponto/views.py` e Pirâmide em `core/juizes.py`. Teto 0. (ponto/views.py:2592-2624; core/juizes.py:477-495.) |
| 759 | 1. Soltar carga | ESPERA PALAVRA | Instrumento registrado sem construção | 13/11, pico 1237 MB, carga adicional 619 MB. DIFF exigido zero. Cruza livro dos toques em `vigiar_fio_morto.py`. Medir RSS do processo, pessoas/dias não se aplicam. Uma volta proposta. (BACKLOG.md:759; chamados/management/commands/vigiar_fio_morto.py:176-210.) |
| 759 | 2. Teto de pico | ESPERA PALAVRA | Instrumento exige contrato próprio | `_carimbar` ainda não grava RSS. Limite proposto 1500 MB. Cruzamento no mesmo arquivo. Sem modelo histórico de RSS identificado [nao verificado]. Uma volta proposta. (vigiar_fio_morto.py:134-154,283-312; BACKLOG.md:759.) |

**Palavras que faltam**

- 898. Corte RESPOSTA-TROCA-DE-POSTO-2-3112-0201, 31/12 às 02:01, registro sem prazo até decisão. Ronald autoriza corrigir exclusivamente a frase quando a folga estiver fora do vínculo de destino? (CORTES.md:4593.)
- 759. COMPLEMENTO-OTIMIZA-1, 13/11 às 16:53, registrado sem construção, após E3, com contrato próprio do instrumento. Literal em CORTES.md [nao verificado]. Ronald autoriza essa fatia do livro dos toques, incluindo a medição de RSS após o contrato? (PROMPTS.md:2245; BACKLOG.md:759.)

**Pedido ao construtor:** nenhuma obra independente passou pela entrada. As fatias identificadas seguem suas donas e os dois cortes aguardam palavra. (CLAUDE.md:255-283.) [nao verificado]

## 01/01 13:57 · sessao 7bdfb96d1118 · - · - · origem=Ronald (tmux)

Leitura concluída e entregue ao agente principal, incluindo consultas, cortes e situações dos itens 848, 858, 1047 e 1049. Os dados históricos sem trilha suficiente foram marcados como [nao verificado].

## 01/01 13:56 · sessao a1963af56c73 · ENTRADA-LOTE28-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: bin/placar_grade.py:91, bin/disjuntor.py:138

### Critério comum às 17 linhas

- **Entrada:** nenhuma demonstra dano atual suficiente para abrir obra independente. Vale a moratória de ferramenta e a exigência de caso, impacto e teto. `CLAUDE.md:255-283`, `app/docs/CORTES.md:5157`.
- **Produção:** pessoas, dias e minutos afetados em 12/2026 e 01/2027 [nao medido]. Não existe consulta ORM causal para esses instrumentos. `Batida` registra colaborador e timestamp; `LogAuditoria` registra ações, objetos e instantes. Nenhum registra recusas de pouso, selos ou disjuntores. `app/ponto/models.py:27-29`, `app/core/models.py:349-369`.
- **Saída existente:** aviso à sessão, registro da ferramenta ou porta de recuperação existente. Lista ao DP e validação de cadastro não resolvem estes casos. `CLAUDE.md:269-272`.
- **Teto:** zero voltas independentes propostas. Nenhum item exige motor v2, alteração de competência exportada, escala, vínculo ou migration. Contornar selo exigiria `!`. `CLAUDE.md:197-200,274-280`.
- **Colisão:** o smoke pode consumir as portas existentes de `app/api/views.py:221,677-680` e `app/api/views_core.py:199`, compartilhadas com livro dos toques e ESMERIL-V2. O gancho de merge também consome o registro de juízes de `app/core/juizes.py`, pela revisão aprovada. `bin/commit_msg.sh:40-48`. Nos demais itens, colisão direta [nao verificado].

### Casos, medidas e sondas

- **773:** auditoria de 21/11, 13:42, encontrou 172 travas: 169 FICA, 3 MUDA, 0 SAI. Exercício individual de todas as violações plantadas [nao verificado]. Sonda: resultados e minutos por trava na auditoria existente. `app/docs/RELATO.md:18858`, `app/docs/BACKLOG.md:2099`.
- **774–775, 803:** em 14/11, 10:35, HJ-091 exigiu reversão. Em 06/12, 00:15, houve nova recusa após merge. A janela saiu em 06/12, 03:54, com rc0. Hoje o selo exige rc0, um migrate, um HUP e zero chamadas à janela. `app/docs/BACKLOG.md:774`, `app/docs/RELATO.md:7279,9928`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:138`.
- **776:** o deploy já verifica casca, três rotas GET e ImportError. Smoke automático de login e batida continua pendente. Sonda mínima: inventário dessas verificações e contagem de reversões por falha efetiva de login/batida. `bin/deploy.sh:271-285,371-415`.
- **783–785:** em 18/12, 08:39, uma volta consumiu 2.684 segundos e devolveu rc1; às 10:18, duas pastas vazias provocavam rc1 e, removidas, OK. A porta existente resolveu essa classe. Para cada subitem restante, contar recusas e minutos pela respectiva causa nos recibos de dezembro e janeiro. `app/docs/RELATO.md:16724,16809,14400-14403`, `bin/suite.sh:96-103`.
- **786:** 47 commits inicialmente pendentes em 14/11; selo curado em `6fc0dd6a3`, push rc0 às 15:1x. Igualdade atual das referências [nao verificado]. `app/docs/BACKLOG.md:786`, `app/docs/RELATO-ARQUIVO.md:46077,46082`.
- **799–800:** gancho original pousado em 14/11. A bateria atual passou a conter casos de merge e recibo. Dano atual das lacunas de documentação e mutantes [nao medido]. Sonda: commits legítimos recusados e merges incorretamente aceitos. `app/docs/BACKLOG.md:797`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:125-155`.
- **802:** defeito latente persiste. Por leitura, fonte `3 (?)` pode ser aceita embora falte fonte identificável. Caso real com data e horário [nao verificado]. Sonda: contar registros com fonte vazia ou marcador no quadro JSON. `bin/placar_grade.py:91-94,120-131`.
- **1000:** zero ocorrências registradas em 31/10, 16:3x. Sonda: confrontar a raiz dos recibos com a raiz da casa. `app/docs/BACKLOG.md:1000`, `app/docs/RELATO-ARQUIVO.md:48153`.
- **1002:** em 04/12, 08:06–08:10, perda da trilha deixou 40 linhas já lidas; cura pousou às 16:07 e o ato posterior levou 40 a zero. Sonda: ocorrências de NÃO SEI e minutos de recusa. `app/docs/RELATO.md:25362,25608`.
- **991, 1001, 1005:** sonda mínima, respectivamente, cruzar recibos de verificadores com triagens, agrupar identidades equivalentes e confrontar falhas/classificações do gancho com merges e painéis. Ocorrências atuais [nao medido]. `bin/disjuntor.py:753-764,1701-1726,4469-4486,4555-4575`.

### Cortes que governam a espera

- **JANELA-VIRA-SMOKE:** em 14/11 ficou registrada depois da E3. Em 06/12, 01:40, Ronald soltou a retirada do horário e deixou o smoke POST para sua vez. **Ronald, libera agora a fatia 2 de login e batida automáticos?** `app/docs/CORTES.md:888`, `app/docs/PROMPTS.md:3564`.
- **Runner:** corte de 27/12, 21:48, encerrou o orquestrador; desenho futuro depende da medida semanal e de palavra do Ronald. Em 01/01 reabriu exclusivamente a receita de provas, proibindo alterações em `suite.sh`, `codex_pergunta.sh` e `disjuntor.py`. `app/docs/CORTES.md:3118-3131,5147-5163`.
- **B3:** desde o corte de 22/11, Stop avisa e B3 segura o merge. A liberação continua pela mão do Ronald. `app/docs/CORTES.md:992-995`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 773 | Mordida das travas | FECHAR | Auditoria absorveu a medida; nenhuma retirada demonstrada | `app/docs/BACKLOG.md:2099` |
| 774 | Pré-voo | FECHAR | Guarda de horário retirada | `bin/deploy.sh:127-131` |
| 775 | Faixa horária | FECHAR | Pousada em novembro, posteriormente retirada | `app/docs/CORTES.md:888` |
| 776 | Retirada da janela | JA FAZ | Fatia 1 pousada | `bin/deploy.sh:127-131` |
| 776 | Smoke automático | ESPERA PALAVRA | Fatia 2 registrada para sua vez | `app/docs/PROMPTS.md:3564` |
| 783 | 1. Ordem das seções | FECHAR | Organização do teste | `bin/tests/test_rm_com_guarda.sh:63-100` |
| 783 | 2. Mktemp morto | FECHAR | DADOS já criado antes da chamada | `bin/codex_pergunta.sh:895,915-926` |
| 783 | 3. Aspas | FECHAR | Fragilidade permanece; dano [nao verificado] | `bin/molde_fatia/rodar.sh:10`, `bin/molde_autocura/rodar.sh:9`, `bin/tests/test_vigia_sem_veredito.sh:15` |
| 783 | 4. HUP sob nohup | FECHAR | Selo pressupõe sinal capturável; ocorrência [nao verificado] | `bin/tests/test_rm_com_guarda.sh:329-342` |
| 784 | 5. Staticfiles | JA FAZ | Cinco montagens sem staticfiles; seis quando disponível | `bin/arvore_do_push.sh:50-55,80-81` |
| 784 | 6. Docker falso | FECHAR | Desenho da prova | `bin/tests/test_rm_com_guarda.sh:104-125` |
| 784 | 7. Lista `--na-vez` | FECHAR | Chamador normal deriva alvos da porta | `bin/suite.sh:161-175,843-851` |
| 784 | 8. Espaços e glob | FECHAR | Fragilidade latente; dano [nao verificado] | `bin/suite.sh:63-64,91-94` |
| 784 | 9. RC 75 | JA FAZ | Trava ocupada devolve código previsto | `bin/trava_teste.sh:173-175,312-327` |
| 784 | 10. Docker 127 | JA FAZ | Código de retorno preservado | `bin/suite.sh:176-183,937-943` |
| 784 | 11. Sinal real | FECHAR | Falha na corrente real [nao verificado] | `bin/tests/test_rm_com_guarda.sh:310-344` |
| 784 | 12. Portas avulsas | FECHAR | Corrida efetiva [nao verificado] | `bin/suite.sh:96-103` |
| 784 | 13. ALVOS texto | FECHAR | Chamador trabalha com nomes fixos | `bin/suite.sh:843-851,884-889` |
| 785 | Mkdir | FECHAR | Precondição permanece; dano específico [nao verificado] | `bin/simular_folha.sh:48-56`, `bin/sombra.sh:180-190`, `bin/sonda_frota.sh:37-47` |
| 785 | INT | FECHAR | Repasse existe; chegada ao contêiner [nao verificado] | `bin/suite.sh:904-923` |
| 785 | RED pelo recorte | FECHAR | Ajuste de prova | `bin/tests/test_rm_com_guarda.sh:395-419` |
| 785 | Quem mais lê | FECHAR | Afirmação sobre commit antigo [nao verificado] | `app/docs/BACKLOG.md:785` |
| 785 | Resíduo 128+N | JA FAZ | Resíduo preservado até a próxima vez | `bin/suite.sh:179-183` |
| 786 | Selo Codex | JA FAZ | Falso vermelho corrigido | `bin/tests/test_codex_estado.sh:98-115` |
| 786 | Push histórico | JA FAZ | Push registrado com rc0 | `app/docs/RELATO-ARQUIVO.md:46082` |
| 799 | 3. Revert | FECHAR | Complemento documental | `bin/commit_msg.sh:10-11` |
| 799 | 5. Amend | FECHAR | Limite do delta já documentado | `bin/commit_msg.sh:10-11` |
| 799 | 7. Vocabulário | JA FAZ | Juiz consulta árvore do commit | `bin/tests/test_lei_akita.sh:30,96-99` |
| 799 | 9. Selo quebrado | FECHAR | Recusa deliberada; dano atual [nao verificado] | `bin/commit_msg.sh:64-68` |
| 800 | 6. Merge | JA FAZ | Teste atual exige recibo no merge | `bin/tests/test_hook_mensagem_em_toda_copia.sh:125-155` |
| 800 | Trava argv | FECHAR | Guarda presente; falta apenas mutante específico | `bin/tests/test_lei_akita.sh:26-30` |
| 800 | Trava leitura | FECHAR | Erro de leitura já recusa | `bin/tests/test_lei_akita.sh:89-95` |
| 802 | Marcador de portão | FECHAR | Aceitação latente, caso real [nao verificado] | `bin/placar_grade.py:91-94` |
| 802 | Marcador de fonte | FECHAR | Fonte apenas preenchida; dano real [nao verificado] | `bin/placar_grade.py:124-126` |
| 803 | Fuso horário | FECHAR | Janela extinta | `bin/deploy.sh:127-131` |
| 803 | Motivo sem trilha | FECHAR | Janela extinta | `bin/deploy.sh:127-131` |
| 803 | Migrate após 23:20 | FECHAR | Horário deixou de impedir pouso | `bin/deploy.sh:127-131` |
| 803 | Prefixo versus rc | FECHAR | Selo substituído | `bin/tests/test_deploy_portoes_antes_do_migrate.sh:138` |
| 803 | Próxima janela | FECHAR | Função perdeu finalidade | `bin/deploy.sh:127-131` |
| 991 | Volta nunca triada | FECHAR | Contador ausente; obra do placar encerrada | `app/docs/BACKLOG.md:1218`, `bin/disjuntor.py:1810-1811` |
| 1000 | Raiz do wrapper | FECHAR | Zero ocorrências medidas; merge consulta casa | `bin/commit_msg.sh:48` |
| 1001 | Chave dos contadores | FECHAR | Divergência estática permanece; ocorrência [nao verificado] | `bin/disjuntor.py:753-764,1717-1726` |
| 1002 | NÃO SEI sem saída | JA FAZ | Recuperação de trilha implementada | `bin/disjuntor.py:1734-1806` |
| 1005 | 9. Pretool/Stop | FECHAR | Stop avisa; merge efetivamente recusa | `app/docs/CORTES.md:992-995`, `bin/commit_msg.sh:48-52` |
| 1005 | 10. Reconhecedor | FECHAR | Resíduo textual; falha contemporânea [nao verificado] | `bin/disjuntor.py:4378-4384` |
| 1005 | 11. Painel zero | JA FAZ | Painel B3 distingue trilha ilegível | `bin/disjuntor.py:4555-4575` |

Os demais achados dos laudos v5b citados na linha 785 não estão individualizados no dado fornecido. Seu conteúdo é [nao verificado].

**Nenhuma obra independente abre.** A única espera proposta é a decisão sobre a fatia 2 da JANELA-VIRA-SMOKE. `CLAUDE.md:255-283`, `app/docs/PROMPTS.md:3564`.

## 01/01 13:56 · sessao b9ba29d3b0f6 · - · - · origem=Ronald (tmux)

- **898 — ESPERA PALAVRA.** A recusa por folga manual continua correta, mas recomenda esperar 31 dias mesmo quando o problema é a cobertura do vínculo de destino. O teste reproduz essa situação em 28/12/2026 às 21:30, com troca em 29/12 e folga em 15/02/2027, distante 48 dias. O corte de 31/12 às 02:01 manda registrar sem construir. Teto proposto de uma volta. Autoriza corrigir exclusivamente a mensagem de recusa? Produção [nao medido]. `app/escala/folgas.py:762-769`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:231-249`, `app/docs/CORTES.md:4593`.
- **1061 — FECHAR.** O parâmetro `chamados_vivos` permanece inerte para `FURO_SEM_COBRANCA`. O emissor já usa o resultado correto. Sonda read-only por empresa e janela de competência com `emitir_furo_retroativo --empresa E --ini A --fim B`, sem `--apply`, contando pares únicos de colaborador/dia nas linhas `[EMITE]`. Classe ampla pelo `supra_juiz --dump`, sem `--executar`. Impacto histórico [nao medido]. Teto zero. `app/ponto/management/commands/emitir_furo_retroativo.py:107-155`, `app/ponto/supra_juiz.py:395-452`.
- **917 — FECHAR.** Comentário deslocado para `ponto/views.py:2616-2623` ainda anuncia lei aberta. O escritor passa legitimamente por `gravar()`, dentro do mesmo atomic. Corte confirma conformidade, vigia mede divergências nos dois sentidos. Sombra de 03/10 com zero mente, zero cala, 11 afastados. Não há dano do comentário provado nem consulta histórica de pessoas/dias afetados. Cruzamento livro dos toques e Pirâmide dos Juízes. Teto zero. `app/ponto/views.py:2592-2624`, `app/core/juizes.py:477-495`, `app/ponto/services/afastado_avisa.py:147-171`, `app/docs/PROMPTS.md:619-621`.
- **759 (1)-(2) — ESPERA PALAVRA.** O vigia ainda retém carga e não grava RSS. Medida registrada de 13/11, pico 1237 MB, carga adicional 619 MB. Teto de 1500 MB proposto, DIFF exigido zero. Instrumento sem medida de pessoas/dias. Corte registrado às 16:53 em `app/docs/PROMPTS.md:2245` manda registrar sem construir, depois da E3. Texto em CORTES [nao verificado]. Cruza livro dos toques pelo próprio vigia. Autoriza a fatia de liberar carga e, mediante contrato, carimbar RSS? Teto proposto uma volta por item. `app/docs/BACKLOG.md:759`, `app/chamados/management/commands/vigiar_fio_morto.py:176-210`, `app/chamados/management/commands/vigiar_fio_morto.py:283-312`.

## 01/01 13:55 · sessao 7780467fadad · - · - · origem=Ronald (tmux)

- 747(4) **JA FAZ**. Absorvida e pousada em 19/12, proteção dos dois mensais da competência 09, sem alteração monetária. app/docs/BACKLOG.md:1555, app/docs/CORTES.md:1097, app/ponto/services/fechamento.py:2118.
- 747(6a) **LISTA AO DP**. Sincronizador conserva regra própria para não administrativos. Alteração de vínculo exige !. app/colaboradores/management/commands/sincronizar_feriado_admin.py:44–61, app/escala/models.py:1165–1187.
- 747(6b) **LISTA AO DP**. Copiador retroativo conserva flag diretamente, mesmo quando cargo administrativo ou posto declarado exigem consultar juiz. app/colaboradores/services/vinculo.py:1082–1089, app/colaboradores/services/feriado_do_posto.py:194–208.
- 747(6c) **JA FAZ**. Veto do posto permanece por contrato específico de posto fechado. app/ponto/management/commands/detectar_ausencias.py:621–637.
- 1023 **FECHAR**. Via nula zero em 02/11, apply preservou 21 TXT e zero campos alheios ao status. app/docs/BACKLOG.md:1022–1023, app/docs/RELATO-ARQUIVO.md:48100.
- 1026 **FECHAR** nesta entrada, sem dano atual demonstrado. Três células antigas com rótulo congelado, D5 pula status existente. app/docs/RELATO-ARQUIVO.md:48099, app/ponto/services/cartorio.py:995–1011.
- 1037 **JA FAZ**. Pousada 04/11 às 16:3x, mapa integrado à API e campo aditivo. app/docs/RELATO-ARQUIVO.md:47966, app/api/views.py:1493–1511,1558,1623.
- 955 **FECHAR**. Contador e motivos existentes, fechada 13/12 18:22. app/docs/BACKLOG.md:955, app/chamados/services/fio.py:1837–1867,2360–2405.
- 957 **FECHAR** como entrada de construção. Definição distinta já explícita, medir mudança de dono exige dois retratos do mesmo universo. app/chamados/services/vigia_fio.py:505–509,688–709, app/escala/services/cadastro_realidade.py:1417–1441.

Sondas detalhadas e campos conferidos foram encaminhados ao agente principal. Nenhuma medição em produção foi executada.

## 01/01 13:55 · sessao e7113a2ff3a9 · - · - · origem=Ronald (tmux)

- **786 — JA FAZ.** Selo corrigido em 6fc0dd6a3, push registrado com rc 0 às 15:1x de 14/11. Igualdade atual entre referências [nao verificado]. `bin/tests/test_codex_estado.sh:98–115`, `app/docs/RELATO-ARQUIVO.md:46077`, `app/docs/CORTES.md:890`.
- **991 — FECHAR.** Contagem exige triagem procedente. Contador complementar continua ausente, sem dano medido. `bin/disjuntor.py:1701–1726`, `bin/disjuntor.py:1810–1811`, `app/docs/BACKLOG.md:1218`.
- **1000 — FECHAR.** Raiz local ainda existe, merge já consulta raiz da casa. Zero ocorrências registradas em 31/10. `bin/disjuntor.py:138`, `bin/commit_msg.sh:48`, `app/docs/BACKLOG.md:1000`.
- **1001 — FECHAR.** Identidades ainda recebem tratamentos diferentes. Ocorrências [nao medido]. `bin/disjuntor.py:753–764`, `bin/disjuntor.py:1717–1726`.
- **1002 — JA FAZ parcialmente.** Perda da trilha tratada pela obra B3-NAO-SEI-TRIAGEM, pousada em 04/12 às 16:07. Resíduo da chave sem ocorrência demonstrada deve fechar. `app/docs/RELATO.md:25362`, `bin/disjuntor.py:1734–1806`.
- **1005 #9 — FECHAR.** Stop deve avisar, merge recusa erro. Exceção genérica residual sem dano medido. `app/docs/CORTES.md:992–995`, `bin/commit_msg.sh:48–52`.
- **1005 #10 — FECHAR.** Reconhecedor continua textual. Final reconhecido sem obra já é recusado. `bin/disjuntor.py:204–206`, `bin/disjuntor.py:4378–4384`.
- **1005 #11 — JA FAZ.** Painel B3 apresenta “nao sei” quando trilha ilegível. Resíduo distinto no MAIS-CODEX sem dano medido. `bin/disjuntor.py:4555–4575`, `bin/tests/test_disjuntor.sh:1926–1938`.

Nenhuma abertura recomendada. Ocorrências de instrumento não permitem identificar colab-dia por ORM. Impacto de dezembro e janeiro [nao verificado].

## 01/01 13:54 · sessao 9607cca5a347 · - · - · origem=Ronald (tmux)

RMDIR 783–785: nenhum subitem abre obra independente. A decisão combina ausência de dano demonstrado para os subitens específicos e saídas existentes. `CLAUDE.md:255–283`, `app/docs/CORTES.md:5147–5163`.

| Linha | Item | Saída | Evidência |
|---|---|---|---|
| 783 | 1 | FECHAR | Casos e mutantes seguem intercalados. `bin/tests/test_rm_com_guarda.sh:63–100,199–230` |
| 783 | 2 | FECHAR | Criação principal de DADOS precede `_nomes`. `bin/codex_pergunta.sh:895,915–926` |
| 783 | 3 | FECHAR | Aspas ainda ausentes, dano [nao verificado]. `bin/molde_fatia/rodar.sh:10`, `bin/molde_autocura/rodar.sh:9`, `bin/tests/test_vigia_sem_veredito.sh:15` |
| 783 | 4 | FECHAR | Selo pressupõe HUP capturável, dano atual [nao verificado]. `bin/tests/test_rm_com_guarda.sh:329–342` |
| 784 | 5 | JA FAZ | Cinco montagens sem staticfiles, seis quando disponível. `bin/arvore_do_push.sh:50–55,80–81` |
| 784 | 6 | FECHAR | Docker falso é desenho da prova. `bin/tests/test_rm_com_guarda.sh:104–125` |
| 784 | 7 | FECHAR | Chamador normal deriva alvos da porta. `bin/suite.sh:161–175,843–851` |
| 784 | 8 | FECHAR | Fragilidade latente, dano [nao verificado]. `bin/suite.sh:63–64,91–94` |
| 784 | 9 | JA FAZ | Timeout devolve 75 pela lei. `bin/trava_teste.sh:173–175,312–327`, `app/docs/LEIS.md:103` |
| 784 | 10 | JA FAZ | RC 127 preservado, com prova própria. `bin/suite.sh:176–183,937–943`, `bin/tests/test_rm_com_guarda.sh:329–334` |
| 784 | 11 | FECHAR | Prova com trava falsa, falha real [nao verificado]. `bin/tests/test_rm_com_guarda.sh:310–344` |
| 784 | 12 | FECHAR | Porta avulsa segue sem trava, corrida [nao verificado]. `bin/suite.sh:96–103` |
| 784 | 13 | FECHAR | ALVOS segue texto com nomes fixos. `bin/suite.sh:843–851,884–889` |
| 785 | mkdir | FECHAR | Precondição segue no código, falha medida [nao verificado]. `bin/simular_folha.sh:48–56`, `bin/sombra.sh:180–190`, `bin/sonda_frota.sh:37–47` |
| 785 | INT | FECHAR | Repasse existente, chegada ao contêiner [nao verificado]. `bin/suite.sh:904–923` |
| 785 | RED recorte | FECHAR | Ajuste de prova. `bin/tests/test_rm_com_guarda.sh:395–419` |
| 785 | Quem mais lê | FECHAR | Afirmação sobre 0134255e3 [nao verificado]. |
| 785 | 128+N | JA FAZ | Resíduo preservado deliberadamente até próxima vez. `bin/suite.sh:179–183` |

Medidas da família: em 18/12 às 08:39, volta consumiu 2684 segundos e deu rc1 por ponto vazio. Às 10:18, duas pastas vazias davam rc1, removidas davam OK. A saída existente é `--limpa-montagens`. `app/docs/RELATO.md:16724,16809`, `bin/suite.sh:96–103`. Em 21/12 às 19:20, a mesma saída removeu resíduos e permitiu relançar. `app/docs/RELATO.md:14400–14403`.

O runner reabriu apenas para receita de prova r_, com proibição de modificar `bin/suite.sh` ou `bin/codex_pergunta.sh`. Nenhuma dessas filas é fatia dessa autorização. `app/docs/CORTES.md:5147–5163`, `app/docs/LEIS.md:918`. Teto proposto zero. Incidência de cada defeito em 12/2026 e 01/2027 [nao medido]. Sonda pertinente conta recusas e minutos por causa nos recibos da ferramenta, cujos dados não foram fornecidos.

## 01/01 13:54 · sessao daaf5b96e85f · - · - · origem=Ronald (tmux)

| BACKLOG | Item | Saída | Fundamento |
|---|---|---|---|
| 773 | TRAVA-PELA-MORDIDA | FATIA DE AUDITORIA-DE-TRAVAS | Auditoria mediu 172 travas em 21/11, nenhuma saiu. `app/docs/BACKLOG.md:2099`, `app/docs/RELATO.md:18858` |
| 774 | JANELA-NO-PRE-VOO | FECHAR | Guarda abolida em 06/12. `bin/deploy.sh:127-131` |
| 775 | JANELA-NAO-SEGURA-POUSO | FECHAR | Pousada 14/11 12:4x, absorvida pela retirada. `app/docs/CORTES.md:888-889` |
| 776 | JANELA-VIRA-SMOKE, fatia 1 | JA FAZ | Pouso fca200932, 06/12 03:54 rc0. `app/docs/RELATO.md:9928`, `bin/deploy.sh:127-131` |
| 776 | Smoke automático, fatia 2 | ESPERA PALAVRA | Login e batida POST continuam registrados para a vez. `app/docs/PROMPTS.md:3564`, `bin/deploy.sh:130` |
| 803 | Todos os cinco achados | FECHAR | Nenhuma chamada à guarda antiga. `bin/tests/test_deploy_portoes_antes_do_migrate.sh:137-139` |

773: auditoria de 21/11 às 13:42 registrou 169 FICA, 3 MUDA, 0 SAI; três mudanças autorizadas às 14:45. Plantadas por trava [nao verificado]. `app/docs/RELATO.md:18858`. A receita de provas autorizada em 01/01 tem escopo distinto e teto de uma volta. `app/docs/CORTES.md:5146-5163`.

774–775 e 803: HJ-091 teve reversão em 14/11 às 10:35, `a1fddccfa` (`app/docs/BACKLOG.md:774`). Em 06/12 às 00:15 houve rc1 após merge, revert `4acf26490` (`app/docs/RELATO.md:7279`). Hoje o contrato exige, inclusive com a guarda antiga simulando recusa, rc0, um migrate, um HUP e zero chamadas à janela (`bin/tests/test_deploy_portoes_antes_do_migrate.sh:138`). Arquivos `bin/janela_auth.sh` e `bin/tests/test_janela_auth.sh` apagados (`app/docs/RELATO.md:9989`).

776: hoje prova três GET, casca, reciclagem e contador ImportError (`bin/deploy.sh:271-285,371-415`). O corte antigo esperava E3 (`app/docs/CORTES.md:888`), emendado pelo aval de 06/12 01:40 para retirar horário imediatamente e fazer smoke login/batida na vez (`app/docs/PROMPTS.md:3564`). **Ronald, libera agora a fatia 2 do smoke automático de login e batida?** Impacto e teto dessa fatia [nao verificado]. Consumir API existente sem alterar arquivos guardados (`app/api/views.py:221,677-680`, `app/api/views_core.py:199,660-665`).

Todos são instrumentos. Atribuição causal de pessoas/dias a falha de deploy ou trava [nao verificado]. Batidas registram colaborador e timestamp (`app/ponto/models.py:27-29`), auditoria registra ações e horários (`app/core/models.py:349-369`), nenhum desses campos representa tentativa frustrada por instrumento. Sonda mínima de instrumento seria contagem mensal de tentativas, recusas, reversões, tempo e voltas por causa nas trilhas existentes. Sem teto, nenhuma obra independente abre (`CLAUDE.md:274-280`).

## 01/01 13:48 · sessao b1976baf4d64 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: leitura final | onde: app/core/tests/test_piramide_dos_juizes.py:424

**1. Chamadas sobrando**
- Nenhuma chamada residual encontrada na cópia. A agenda perdeu a entrada, e a listagem de comandos é dinâmica. `app/config/crons.py:1483`, `app/core/management/commands/describe.py:76`.
- O homônimo do copiloto continua chamando o serviço correto. `app/core/views_ia.py:140-200`, `mensageria/nucleo/views.py:156`, `bin/gerar_haiku_dentes.py:203`.
- Chamadores externos, agenda instalada e acessos em produção [nao verificado].

**2. Testes retirados, um por um** [nao verificado]
- Confirmação explícita classe A. O juiz geral segue testado. `app/chamados/tests/test_a27_recusa_com_dono.py:141`.
- Conversa fora do lote. Cobertura preservada. `app/chamados/tests/test_validar_lote.py:108`.
- Dry-run sem escrita. A prévia web conserva essa propriedade. `app/chamados/views_cobrar.py:456`.
- Apply sem autor. A porta web exige permissão e POST. `app/chamados/views_cobrar.py:360-365`.
- Apply assinado. Cobertura preservada. `app/chamados/tests/test_validar_lote.py:100-106`.
- M7 texto divergente excluído da listagem. Prova retirada. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:179` (base).
- M7 escolha divergente recusada. Prova retirada. Mesmo arquivo:195 (base).
- Divergência entre ato e projeção sob trava. Prova retirada. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:385` (base).
- Resposta sai da classe A sob trava. Reclassificação continua testada, com classificador simulado. `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752`.
- Validação sem troca. Cobertura preservada. `app/chamados/tests/test_fila_validar_lote.py:407`.
- Dia trancado fora do lote. A fila exige pergunta viva, e a recusa está testada. `app/chamados/juizes.py:1998-2003`, `app/chamados/tests/test_viva_delega_ao_juiz.py:152`.
- CSV com cabeçalho, nome e IP. Prova exclusiva da saída retirada. `app/holerite/tests/test_selo_barra_drawer.py:254` (base).
- Os três testes mistos conservam as demais conferências pelo diff fornecido. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:230`, `test_f5_v7_guarda_sob_trava.py:347`, `test_validacao_respeita_tranca.py:53-106`.

**3–6. Restante**
- Nenhum auxiliar órfão identificado. `_interposto`, `particionar` e `_disputa_do_chamado` seguem usados. `app/chamados/tests/test_f5_v6_guarda_sob_trava.py:177`, `app/chamados/services/fila_por_causa.py:281`, `app/chamados/services/fio.py:1107`.
- Guarda equivalente. O exemplo preserva o predicado e o contraexemplo `sem_ciencia/lido`. HL31 sai do passivo e permanece detectável. `app/core/tests/test_piramide_dos_juizes.py:424-466`, `app/core/juizes.py:2127`, `app/core/management/commands/gerar_diagrama.py:1143-1172`.
- Quatro curas verdes e cinco mutantes derrubados, inclusive M3 e entrada órfã do cron. `x_5_placar.txt:1-9` (anexo).
- PDF e lista de entrega conservam seleção, colunas, assinatura e QR. `app/holerite/views.py:952-1053`.
- Teto cumprido pelo patch fornecido, 2 linhas de produto e 14 de teste. Proibido respeitado. Conferência independente do diff completo e da suíte inteira [nao verificado]. [nao verificado]

**Fila 1.** Repor a prova da recusa de dois textos divergentes entre ato e projeção, inclusive sob trava. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:385` (base).

## 01/01 13:46 · sessao 9e0eeadb7c71 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, suíte e mutantes | onde: app/ponto/views.py:274

Correção entregue na cópia, sem commit. [nao verificado]

## Decisões

- **D-1.** Confirmação com pendência ou validade inferior a cinco minutos conserva o toque original. `app/ponto/views.py:273`
- **D-2.** `confirmacao_ate` nasce na confirmação, com validade de 300 segundos, aproveitando a gravação da sessão existente. `app/ponto/views.py:275`
- **D-3.** Docstring inclui `TRUNCATE`. `app/ponto/livro_marcacao.py:7`
- **D-4.** Fluxo de registro e resposta preservado no diff. `app/ponto/services/triagem_batida.py:684`

## Teto

Medido pelo `git diff --numstat HEAD~1`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 199 | 200 |
| Testes | 320 | 320 | [nao verificado]

Maior linha acrescentada na peça medida em 190 colunas. Sintaxe dos três arquivos alterados conferida.

## Linhas de teste reunidas [nao verificado]

Em `app/ponto/tests/test_livro_da_marcacao.py`:

- Linha 113 — atribuições de `colab` e `iso`.
- Linha 182 — valor esperado incorporado à conferência.
- Linha 185 — atribuições de `batida` e `r`, mantendo a ordem de avaliação.

**RED esperado.** Na BASE, depois de dez minutos, existem três batidas e apenas um toque. O teste exige dois toques com suas respectivas horas de chegada. `app/ponto/tests/test_livro_da_marcacao.py:188`

## Três defeitos para plantar

Todos em `app/ponto/views.py`, com o teste `test_RED_navegador_confirmacao_e_saida_com_pendencia`.

| Linha | Trecho literal | Troca | Conferência que cai |
|---|---|---|---|
| 274 | `if confirmou and 'confirmacao_pendente' in request.session:` | `if confirmou and 'confirmacao_ate' in request.session:` | Linha 182, confirmação conta duas vezes. |
| 275 | `timezone.now().timestamp() + 300` | `timezone.now().timestamp()` | Linha 187, reenvio imediato abre outro toque. |
| 276 | `request.session.get('confirmacao_ate', 0) <= timezone.now().timestamp()` | `'confirmacao_ate' not in request.session` | Linha 190, confirmação tardia perde o toque. |

RED executado, suíte, resultados dos mutantes e comportamento em produção: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/views.py:274, testemunha=o pedido como chegou, RED=app/ponto/tests/test_livro_da_marcacao.py:188, quem-mais-le=o vigia da manhã (app/chamados/management/commands/vigiar_fio_morto.py:216), juizes novos=0, padrao=Immutable event log + compensating event

## 01/01 13:41 · sessao f799255f3c06 · ENTRADA-LOTE26-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente abre | onde: app/docs/BACKLOG.md:2585

**Base da leitura.** O BACKLOG está em `app/docs/BACKLOG.md`. O anexo físico e os metadados Git não estão disponíveis [nao verificado].

**Convenção das sondas.** Para cada `(m,a)` em `(12,2026),(1,2027)`, usar `ini,fim=janela_fechamento(m,a,empresa)`. Contar pares distintos `(colaborador_id,dia)` e colaboradores distintos. As sondas abaixo são propostas de leitura, sem execução. `app/ponto/janelas.py:66`.

**Portão comum.** Menos de dez pessoas, sem dinheiro errado exportado, segue para cadastro ou lista ao DP. Obra sem teto aprovado fica fechada. `CLAUDE.md:263-283`. Nos casos fechados, teto zero voltas.

### Leitura das 13 linhas

- **791 — JUSTIFICATIVA-PELA-SOMA.** Substituída em 14/11, 19:4x. Dos 41 casos, 25 eram cadastro, 16 lista ao admin, incluindo a questão dos 13 excessos de até 16 minutos. Vale a regra seguinte. `app/docs/BACKLOG.md:791,796`; `app/docs/CORTES.md:922`.

- **792 — JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO.** Ainda erra. Caso reproduzido em teste, col789, 11/10, entrada 11h00, abona 0 quando deve abonar 440 minutos. Col428, 25/09, 08h11–19h00 com pausa, abona 0 quando deve abonar 71 dos 660 previstos. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:100-123`; `app/ponto/motor_calculo_v2.py:3065-3087`. Dona JUSTIFICATIVA-PAGA-O-PERIODO, lista ao DP e bateria O280. Motor v2 espera `!` e DIFF. `app/docs/BACKLOG.md:2585`.

- **Sonda 791/792.** Cruzar `Justificativa.objects.filter(status='aprovada',data_turno__range=(ini,fim))` com `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')` por pessoa/dia. Contar diferenças entre `minutos_abonados` e `max(0,minutos_previstos-minutos_realizados)`, separar excessos, `horas_falta>0`, dias sem DiaPago e classe `esqueci_saida` sem `saida_informada`. Resultado de dezembro/janeiro [nao medido]. `app/ponto/models.py:141-165,320-356`.

- **818 — API-RETIDOS-ROTULO, parte 1.** Já faz. Os três retornos separam `rescisao_modulo_proprio`. Exemplo de teste 19/10, 12h00, três pessoas: uma entra, uma retida, uma ressalva. Antes duas retidas, agora uma. Medido 13/12: 140/704 rótulos errados. Pousou 16/12. `app/api/views_mensageria.py:229,280,313`; `app/api/tests/test_prontidao_folha_rotulos.py:46-76`; `app/docs/BACKLOG.md:818`.

- **Sonda 818, API e furo.** Para `Empresa.objects.all()`, contar IDs em `classificar_export(e,m,a)` com `status=='fora'` e `motivo in FORA_DA_CONTA`. A classificação é mensal, dias individuais [nao verificado]. Para furo, `medir(m,a,agora=agora)['colaboradores']` e `['total']`. `app/folha/export.py:960-1032`; `app/chamados/services/furo_sem_canal.py:44-112`.

- **818, parte 2.** Backfill fechado sem pouso. Continua manual, [nao medido]. Sonda: `_alcance(None,hoje,agora)` e `_complemento_classe_e(None,hoje)`, selecionar competência, colher `ato_do_dia(c,d,agora,hoje=hoje)[1]['reabrir_credor']`; contar pessoa/dia quando a pergunta já estiver em `consulta_do_app(c,agora=agora)['pendentes']`, com rota de resposta ao colaborador, e `reabrir_credor_de_pergunta_viva(p,executar=False)=='reabriria'`. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-121,241-287`; `app/chamados/services/disputa_emissao.py:2113-2176`. Fechar a entrada.

- **825 — PERGUNTA-SEM-SELO (1), classe 5 dinheiro.** Pousada, segundo o registro de 11/12. `regen_exportada` e `regua_para` já escolhem vínculo pela data. Sonda: para cada `CelulaDia` comparar `regua_para(c,d,vinculo=vinculo_do_dia_carregado(c.pk,d))` com a mesma função recebendo `c.escalas.filter(ativa=True).first()`. Contar diferenças de régua, ciclo e praça. Efeito atual [nao medido]. Alterar exportada exige `!`. `app/ponto/portas/regen_exportada.py:226-265`; `app/core/regua_cct.py:357-405`; `app/escala/models.py:1978-1996`.

- **825 (2), classe 7.** Os quatro sítios usam batidas apuráveis. Sonda: `Batida.objects.filter(timestamp__date__range=(ini,fim),retratada_em__isnull=False)`, obter o dia pelo `dia_do_turno_da_batida(c,b,reapresentar=True)` e conferir que o PK saiu de `batidas_apuraveis(c)`. Pessoas/dias afetados [nao medido]. `app/ponto/management/commands/supra_juiz.py:105-112`; `app/chamados/services/veredito_celula.py:357-405`; `app/chamados/services/materializacao.py:108-116`; `app/chamados/juizes.py:2059-2065`; `app/ponto/turnos.py:3126-3159`.

- **825 (3), classe 5 restante.** Ainda há leitor da escala ativa em `_marco_esperado_da_grade` e no universo do ranking. Sonda: `PerguntaDisputa.objects.filter(data_evento__range=(ini,fim),conversa=False)`, comparar marco retornado com `vinculo_do_dia_carregado(p.colaborador_id,p.data_evento).marcos_do_dia(p.data_evento)`. No ranking, comparar `universo_empresa` e `apurar_colab` com `ec.eh_dia_trabalho(d)` do vínculo do dia. Impacto [nao medido]. Cruza a PIRAMIDE pelo juiz de `app/chamados/juizes.py:2117-2144`; `app/escala/services/furos_diarios.py:18-51,309-329`; `app/chamados/models.py:3038-3064`. Fecha abertura independente.

- **825 (4), UTC.** Já faz. Teste de 01/10, 21h15 e 22h15 locais, três marcas, uma fatia. Antes podia cair em 02/10. Sonda: contar pares de `batidas_apuraveis(c)` em que `b.timestamp.date()!=data_local(b.timestamp)`, conferindo o dia da fatia. Exposição atual [nao medido]. `app/ponto/services/fechamento.py:228,255-259`; `app/ponto/tests/test_composicao_de_fatias_e_total.py:252-305`.

- **825 (5), classe 1.** O trecho original mudou. `turnos.py:1186` usa data local. O corte de 29/12 destina 14 sítios do motor e três do fechamento a O280, congela seis até outra palavra. Sonda: batidas apuráveis cujo dia do turno difere de `data_local(timestamp)`, comparar marcos dos vínculos dessas duas datas. Classes 3, 4 e 6, sítios e impacto [nao verificado]. `app/docs/CORTES.md:3749`; `app/docs/BACKLOG.md:1951`; `app/ponto/turnos.py:1186`. **Autoriza retomar os seis leitores congelados do dia da batida?**

- **825, classe 8.** Ainda usa tipo gravado antes do juiz do par. Sonda: batidas apuráveis S cujo `dia_do_turno_da_batida(...,com_turnos=True)` identifica a marca como entrada; perguntas com `recusa_motivo__icontains='paridade'`, comparar `_vizinha_mesmo_tipo` com o papel da ata. Dano atual [nao medido]. Cruza juiz do par e leitores `app/api/views.py:2843`, `app/api/views_core.py:1148`. `app/ponto/services/regularizacao.py:48-63`; `app/chamados/services/materializacao.py:124-128`; `app/docs/CORTES.md:805`. Fecha entrada independente.

- **825, classe 9.** Corte manda retratar a original e criar outra, código ainda altera horário no mesmo registro. Sonda: `RegularizacaoItemBatida.objects.filter(acao='corrigir',aplicada_em__isnull=False,data__range=(ini,fim))`, cruzar `LogAuditoria` de `modelo='Batida',acao='corrigir_batida'` e comparar timestamps antes/depois. [nao medido]. Cruza livro dos toques pelo escritor `app/ponto/registro_batida.py:337-396` e API. `app/chamados/services/regularizacao_ext.py:155-162`; `app/chamados/models.py:5556-5587`; `app/core/models.py:349-371`; `app/docs/CORTES.md:805`. **Autoriza preservar a marca original e criar outra na correção de horário?**

- **827 — PILHA, fila guardada e chave.** Ainda há recálculo inline no `on_commit`. Medida 30/12, 19h19: 20/208 batidas acima de 4 segundos contra 522/2.009. Repetições 31/12 e 01/01 [nao medido]. Latência HTTP inexiste no modelo de Batida, impossível contá-la pelo banco sozinho. Cruza livro e ESMERIL em `app/api/views.py:677`, `app/api/views_core.py:660`. `app/ponto/registro_batida.py:275-284`; `app/ponto/services/fechamento.py:2384-2437`; `app/ponto/models.py:27-84`. Corte BATIDA-A-GUARDA registrado em `app/docs/BACKLOG.md:827`, literal em CORTES [nao verificado]. **Autoriza voltar a fila guardada depois das duas novas medidas?**

- **827, rotinas espalhadas.** Pousadas 29/12, 22h20. O corte de 29/12, 16h10, deu uma volta, preserva o consumidor a cada minuto e manda conferir em 24 horas, voltar ao Ronald caso falhe. A medida de 30/12 usa outro limiar, 4 s, e não prova o critério de 5 s do corte. `app/docs/CORTES.md:3802`; `app/docs/BACKLOG.md:827`.

- **827, painel sem conta mensal.** Zero em 39 combinações nas comps 10–12, uma pessoa na 09, segundo registro de 29/12. Sonda: `DiaPago.objects.filter(mes=m,ano=a,data__isnull=False).exclude(colaborador_id__in=FechamentoMensal.objects.filter(mes=m,ano=a).values('colaborador_id')).values_list('colaborador_id','data').distinct()`. Lista da dona sem vez. `app/ponto/models.py:320-327,410-414`; `app/docs/CORTES.md:3781-3788`.

- **827, aprovação e reabertura simultâneas.** Reabrir apaga o carimbo anterior. Sonda disponível só para coincidência da trava: `PeriodoFechado.objects.filter(mes=m,ano=a,reaberto_em=F('fechado_em'))`. Contagem exata de aprovação/reabertura por pessoa/dia [nao verificado]. `app/ponto/services/fechamento.py:1659-1702`; `app/ponto/models.py:970-984`. Lista sem vez pelo corte `app/docs/CORTES.md:3781-3788`.

- **827, HE na Resolver.** Ainda marca `folha_paga=False` nas HEs. Sonda: para empresas cuja `competencia_ja_paga(e.pk,m,a)` seja verdadeira, contar pares retornados por `itens_sem_decisao(e,m,a,limite=int(e.limite_decisao_he_min or 0),so_acima=True,leitura_curta=True)`, formato `cid:dia:minutos`. Caso e dano [nao medido]. Dona Resolver. `app/chamados/services/resolver.py:75-91,193-195`; `app/folha/services/competencia_paga.py:23-64`.

- **827, PDF × espelho.** O comando ainda omite dias sem correspondente no PDF. Sonda: para os que entram em `classificar_export`, comparar `_coletar_dados_espelho(c,ini,fim,agora=agora)` e `espelho_do_colab(c,fim+timedelta(days=1),ini,fim,ano=a,agora=agora)`, sobre a união das chaves de dia, par `(minutos trabalhados,realizado_aberto)`. Impacto [nao medido]. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58-113`. AEJ/espelho guardado, arquivo exato em comum [nao verificado].

- **827, dias em aberto e PDF simultâneo.** A consulta `passivo_da_competencia(e,m,a)` já retorna pessoas e dias pela fonte do PDF. A unicidade do código do PDF continua, mas uma geração recusada não deixa linha para contagem. [nao medido]. `app/ponto/services/dias_em_aberto.py:77-142`; `app/relatorios/models.py:32-49`; `app/relatorios/pdf_base.py:149-173`. Fechar o segundo sem dano provado.

- **830 — O-PROJECOES.** P1 registrado, programa original pousado em 11/12. Há fontes e carimbos parciais; falta comprovar divergência de versão de juiz. Sonda: comparar `montar_linhas(e,m,a,agora=agora)` com `RetratoFolha.objects.get(empresa=e,mes=m,ano=a).linhas`; contar IDs e datas diferentes; contar `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',versao_motor='')` e mensais com `derivado_em__isnull=True` como sinais. `app/folha/retrato_folha.py:1436-1508`; `app/folha/models.py:454-466`; `app/ponto/models.py:379-385,469`. P1 espera REJULGAR-COMP10-RESTO, fim deste [nao verificado]. Cruzamento PIRAMIDE em `app/core/juizes.py:2244-2277`. Teto [nao verificado]. `app/docs/CORTES.md:795`; L-121 `app/docs/LEIS.md:144`.

- **842 — ESPELHO-VERDADE-V2-CAUSAS.** Feita 19/11, 09:3x, 90/90 erros zero; 31 sem obra. Sonda `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem CSV, leitura por proprietário da divergência. Reproduzir exatamente as oito classes antigas [nao verificado]. Cruza motor novo apenas como leitor. `app/ponto/management/commands/e6_oraculo.py:43,293-366,444-462`; `app/docs/BACKLOG.md:842`.

- **870 — BUG-PAR-F6-EXPORTADO.** Já faz. Teste de 26/09, 01h20 e 02h00, competência 10, cobre aprovado; exportado tem a mesma recusa pela F6, quando K6 não barra. Sonda: `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),motivo__in=('intervalo_saida','intervalo_volta'),data_evento__range=(ini,fim))`; aplicar `par_do_intervalo` e `estado_aplicacao_pergunta`, contar pares com estado `bloqueada_competencia` e detalhe `exportado`. [nao medido]. `app/chamados/tests/test_bug_par_volta.py:42-44,220-265`; `app/ponto/janelas.py:87-115`; `app/chamados/services/materializacao.py:937-963`. Resta selo, sem obra.

- **872 — UI-EDITOR-CAL-L7-TEXTO-FIXO.** A marca vazia, modal e Repetir conservam texto fixo. O modal já esclarece que a folga é daquele calendário; Repetir respeita o tamanho do mês. Violação de L7, dano real [nao medido]. Sonda de exposição: para cada dia, `EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(d),folga_calendario__modo='dias_mes')`, selecionar calendário cuja grade do tamanho do mês esteja vazia, contando pessoa/dia. Visualizações do texto [nao verificado]. `app/templates/escala/folga_calendario_editar.html:48,131-132,154-155`; `app/escala/models.py:1149,1831-1878`; `app/docs/LEIS-UI.md:77-85`. Sem arquivo de aparência comum demonstrado. Fechar.

- **880 — VINCULO-DE-UM-DIA.** Lista ao DP já decidida. Origem col824, vínculo 1663, 21/10, hora [nao verificado]. Medida 13/12: 30 vínculos, 26 pessoas, 15 com lacuna/sobreposição. Sonda: `EscalaColaborador.objects.filter(data_inicio=F('data_fim'),data_inicio__range=(ini-timedelta(days=1),fim+timedelta(days=1)))`; em D−1/D/D+1 contar pares onde `sum(vinculo_cobre_a_data(v,d) for v in ec.colaborador.escalas.all())!=1`. Alterar vínculo exige `!`. `app/escala/models.py:1130-1136`; `app/escala/alimentacao.py:221-246`; `app/docs/LEIS.md:72`; `app/docs/BACKLOG.md:880`. Corte de registro em CORTES [nao verificado].

- **978 — GRADE-FOLGA-DO-VINCULO.** Já faz. Sombra antiga: 11 batidas ausentes vivas. Teste de 15/10, escala 07h–17h: folga do calendário encerrado descartada pela grade e precedência. Sonda: `FolgaDia.objects.filter(data__range=(ini,fim),calendario_origem__isnull=False)`, selecionar `not folga_lancada_vale_no_dia(f,vinculo_do_dia_carregado(c.pk,f.data))`, contar quando `fatos_do_dia(c,f.data)['faixa']=='trabalho'` e a grade ainda diga `folgа`. `app/escala/models.py:1879-1902`; `app/escala/utils.py:1229-1254`; `app/ponto/precedencia.py:226-274`; `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:35-94`; `app/docs/CORTES.md:868`.

- **935 — ISENTO-EMISSOR-NAO-PERGUNTA.** Emissor antigo substituído: hoje grava sinal para lista do admin. O corte vigente determina isolamento na leitura, preservando o fato. Origem #27206, col142, 30/09, um caso em 30 dias, hora [nao verificado]. Sonda: `pendentes(agora=agora)` de `par_relampago_na_lista`, selecionar competência e IDs cujo colaborador satisfaz `isento_ponto(c)`, contar pessoa/dia. Vigência histórica sem trilha [nao verificado]. `app/ponto/management/commands/detectar_par_relampago.py:230-271`; `app/ponto/services/par_relampago_na_lista.py:369-404`; `app/docs/CORTES.md:855`.

- **935, desligamento_revisao.** A lei já respondeu: ato do DP fica fora da quarentena. Entretanto, silêncio atual inclui todos os chamados vivos de isentos. Sonda: `qs_na_fila` versus `ChamadoColaborador.objects.filter(colaborador__isento_ponto=True,modulo_origem='desligamento_revisao',status_local__in=COBRANCA,silenciado_ate__gt=agora)`; dia por `dia_do_fato(ch)`. Dano de dezembro/janeiro [nao medido]. Dona QUARENTENA-DO-COLAB, que está interrompida e prevê migration; `!` para abrir. `app/chamados/services/silencio_isentos.py:22-31`; `app/chamados/services/painel.py:162-191`; `app/chamados/models.py:51-107`; `app/docs/CORTES.md:855`; `app/docs/BACKLOG.md:934`.

- **869 — CHECK-DESEMPENHO-CONSUMIR-EVENTOS-CELULA.** Registro de 29/11, 18h51: aproximadamente 90% de um núcleo, saas_db 30%. CPU não consta do modelo. Sonda de consequência: `eventos_pendentes().filter(data__range=(ini,fim)).values_list('colaborador_id','data').distinct()` e o mesmo com `EventoCelula.objects.filter(filtro_evento_morto())`. [nao medido]. N4-CONTRATO-V2 literal em CORTES [nao verificado]. Corte posterior preserva frequência e função. `app/chamados/reconciliador.py:1579-1601`; `app/escala/models.py:2158-2167`; `app/docs/CORTES.md:3802`. **Autoriza medir e, mediante o resultado, abrir contrato para reduzir o custo do consumidor?**

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 791 | Soma | FECHAR | Regra substituída. | app/docs/CORTES.md:922 |
| 792 | Completar previsto | LISTA AO DP | Entrada já decidida. | app/docs/BACKLOG.md:2585 |
| 792 | Cura do motor | ESPERA ! | Motor v2 e dinheiro exigem aval. | CLAUDE.md:123 |
| 818 | Rótulo e furo | JA FAZ | Três retornos corrigidos. | app/api/views_mensageria.py:229 |
| 818 | Backfill | FECHAR | Sem volume comprovado. | app/docs/BACKLOG.md:818 |
| 825 | 1 | JA FAZ | Régua pelo vínculo do dia. | app/core/regua_cct.py:392 |
| 825 | 2 | JA FAZ | Batidas apuráveis nos leitores. | app/ponto/turnos.py:3126 |
| 825 | 3 | FECHAR | Resíduo sem impacto atual medido. | app/chamados/juizes.py:2117 |
| 825 | 4 | JA FAZ | Data local no recorte. | app/ponto/services/fechamento.py:255 |
| 825 | 5, motor/fechamento | FATIA DE O280 | Destino explícito no corte. | app/docs/CORTES.md:3749 |
| 825 | 5, seis leitores | ESPERA PALAVRA | Congelados até autorização. | app/docs/CORTES.md:3749 |
| 825 | 5, classes 3/4/6 | FECHAR | Prova e medida ausentes. | app/docs/BACKLOG.md:825 |
| 825 | Classe 8 | FECHAR | Dano atual sem medida. | app/ponto/services/regularizacao.py:52 |
| 825 | Classe 9 | ESPERA PALAVRA | Cruza a escrita das marcas. | app/docs/CORTES.md:805 |
| 827 | Fila/chave | ESPERA PALAVRA | Fila guardada, falta medida. | app/docs/BACKLOG.md:827 |
| 827 | Rotinas | JA FAZ | Agenda espalhada no ar. | app/docs/CORTES.md:3802 |
| 827 | Painel | FECHAR | Zero na amostra relevante. | app/docs/BACKLOG.md:827 |
| 827 | Aprovação/reabertura | FECHAR | Sem caso provado. | app/docs/CORTES.md:3787 |
| 827 | HE Resolver | FATIA DE CENTRAL-DE-ACAO-LISTA | Mesmo leitor da Resolver. | app/chamados/services/resolver.py:91 |
| 827 | PDF × espelho | FECHAR | Divergência atual sem medida. | app/relatorios/management/commands/pdf_x_espelho_divergentes.py:104 |
| 827 | Dias em aberto | JA FAZ | Consulta existente. | app/ponto/services/dias_em_aberto.py:77 |
| 827 | PDF duplicado | FECHAR | Recusa sem impacto contado. | app/relatorios/models.py:32 |
| 830 | Projeções | FECHAR | Entrada independente sem impacto ou teto. | app/docs/CORTES.md:795 |
| 842 | Causas | FECHAR | Medição concluída. | app/docs/BACKLOG.md:842 |
| 870 | F6 | JA FAZ | Aprovado e exportado no mesmo ramo. | app/ponto/janelas.py:107 |
| 872 | Texto fixo | FECHAR | L7 sem dano comprovado. | app/docs/LEIS-UI.md:77 |
| 880 | Vínculo de um dia | LISTA AO DP | Cadastro e saída já decididos. | app/docs/BACKLOG.md:880 |
| 978 | Folga do vínculo | JA FAZ | Grade consulta a precedência. | app/escala/utils.py:1229 |
| 935 | Emissor | FECHAR | Substituído pela quarentena. | app/docs/CORTES.md:855 |
| 935 | Desligamento | FATIA DE QUARENTENA-DO-COLAB | Exceção do DP na mesma dona. | app/docs/BACKLOG.md:934 |
| 869 | Desempenho | ESPERA PALAVRA | Registro sem construir. | app/docs/BACKLOG.md:869 |

**Nenhum pedido de construtor independente abre.** Há cura de dinheiro esperando `!`, resíduos com donas existentes e registros sem impacto comprovado ou teto concedido. `CLAUDE.md:263-283`.

## 01/01 13:40 · sessao 696c15ca4707 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code executa RED-CERTO, mutantes e suíte, seguido do opus verificador | onde: app/ponto/views.py:274

Diff entregue na cópia, sem commit. Sintaxe dos cinco arquivos conferida. Suíte, RED executado e captura dos mutantes [nao verificado]. [nao verificado]

## V-1 a V-4

- **V-1:** `confirmacao_contada` permanece na sessão depois do consumo da pendência. A segunda confirmação não abre outro toque. `app/ponto/views.py:274`, `app/ponto/views.py:350`.
- **V-2:** gatilho `BEFORE TRUNCATE` criado pelo RunPython, condicionado a `BANCO_DE_ENSAIO`. Na reversão, o RunSQL remove ambos os gatilhos antes da função. `app/ponto/migrations/0084_livro_da_marcacao.py:5`, `:49`, `:54`.
- **V-3:** `agora` antecipado nas duas APIs. Conferência estática confirmou uma única atribuição por função. `app/api/views_core.py:399`, `app/api/views.py:421`.
- **V-4:** escritor, contagens e recuperação da pendência preservados. O portão de plataforma e o CSRF ficam para a próxima volta. `app/ponto/livro_marcacao.py:25`, `:53`, `app/ponto/services/triagem_batida.py:509`.

## Teto

Contagem de entradas pelo `git diff --numstat HEAD~1`.

| Categoria | Resultado | Teto |
|---|---:|---:|
| Produto | 199 | 200 |
| Testes | 320 | 320 | [nao verificado]

Maior linha acrescentada com 190 colunas, em `app/ponto/tests/test_livro_da_marcacao.py:109`.

Reuni as seguintes linhas do teste, preservando os valores e predicados conferidos. [nao verificado]

| Conferências reunidas | Linhas atuais |
|---|---|
| Fixtures e auxiliares | `test_livro_da_marcacao.py:31`, `:36`, `:54`, `:69` |
| Recusas, repetição, reenvio e duas chegadas | `test_livro_da_marcacao.py:85`, `:97`, `:109`, `:123`, `:129` |
| Tipo inválido e corpo malfeito | `test_livro_da_marcacao.py:151`, `:160` |
| Navegador, confirmação e saída | `test_livro_da_marcacao.py:168`, `:180` |
| INSERT quebrado e UPDATE/DELETE | `test_livro_da_marcacao.py:205`, `:220` |
| Consultas e contagens | `test_livro_da_marcacao.py:247`, `:255`, `:266`, `:296`, `:303` |

## RED e cinco defeitos para plantar

Os cinco trechos foram conferidos como únicos nos respectivos arquivos.

| Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `app/ponto/views.py:274` — `and 'confirmacao_contada' in request.session)` | `and 'confirmacao_pendente' in request.session)` | `test_RED_navegador_confirmacao_e_saida_com_pendencia` |
| `app/ponto/views.py:274` — `and 'confirmacao_contada' in request.session)` | `and True)` | `test_RED_navegador_simples_e_confirmacao_solta` |
| `app/ponto/migrations/0084_livro_da_marcacao.py:7` — `if not getattr(settings, 'BANCO_DE_ENSAIO', False):` | `if getattr(settings, 'BANCO_DE_ENSAIO', False):` | `test_RED_truncate_so_no_banco_de_ensaio` |
| `app/api/views_core.py:399` — `agora = timezone.now()` seguido de `erro_toque = toque_da_api(request, colab, 'api_core')` | Inverter as duas linhas | `test_RED_hora_antes_do_livro_nas_duas_apis` |
| `app/api/views.py:421` — `agora = timezone.now()` seguido de `erro_toque = toque_da_api(request, colab, 'api_ui')` | Inverter as duas linhas | `test_RED_hora_antes_do_livro_nas_duas_apis` |

Motivos esperados para os vermelhos na BASE:

- Segunda confirmação produz dois toques. A confirmação solta deve continuar contando. `app/ponto/tests/test_livro_da_marcacao.py:165`, `:173`.
- TRUNCATE é aceito indevidamente com `BANCO_DE_ENSAIO=False`. Com verdadeiro, a limpeza deve funcionar e a transação deve restaurar o toque. `app/ponto/tests/test_livro_da_marcacao.py:225`.
- Cada API grava a hora dez minutos depois da esperada. `app/ponto/tests/test_livro_da_marcacao.py:131`.

LEI-AKITA: origem=app/ponto/livro_marcacao.py:25, testemunha=pedido como chegou, RED=app/ponto/tests/test_livro_da_marcacao.py:131, quem-mais-le=app/chamados/management/commands/vigiar_fio_morto.py:216, juizes novos=0, padrao=Immutable event log + compensating event.

**PERGUNTAS DE LEI: 0.**

_2954 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
