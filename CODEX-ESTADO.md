# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 06:17** · publicado em **02/01/2027 06:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 06:17 · sessao f11de92f2e07 · - · - · origem=Ronald (tmux)

- **1255 — FATIA DE O280**, BATIDA para LISTA AO DP. Em 22/10, 109 dias/26 pessoas de estrutura e 13 dias/10 pessoas de batida. O gate do atraso permanece em `app/ponto/motor_calculo_v2.py:2547-2569`; `app/ponto/calculador/pontualidade.py:144-146` declara causa e teto indisponível. Col79, 29/09, 0 contra 4,25h na leitura histórica da regra. Horário e resultado atual [nao verificado]. L-084, L-093, L-099, L-110 (`app/docs/LEIS.md:118,113,124,138`). Sem teto independente.
- **1286 — JA FAZ.** Fechado 28/09, 205 pessoas, três contadores zerados (`app/docs/BACKLOG.md:1286`). A porta confere o carimbo e recusa o TXT (`app/folha/views.py:208-223`). E6 deixou de ser critério (`app/docs/LEIS.md:159`). Resultado de dezembro/janeiro [nao medido].
- **1305 — FATIA DE O280.** A lavratura lateral `oraculo` e `motor` já existe (`app/ponto/services/fechamento.py:1516-1556`), leitores usam DiaPago (`app/ponto/services/espelho.py:477-479`). O novo motor tem porta própria, paga somente após fatia 12 e troca com `!` (`app/docs/CORTES.md:3926-3942,4985-5008`; `app/docs/BACKLOG.md:1785`). Impacto atual da construção 0, segundo corte; exemplo de teste 04–10/01, 120min HE, reflexo atual 48min, correto 20min. Três voltas por fatia 8–10, prorrogadas por cortes posteriores.
- **1335 — FECHAR critério antigo**, cadastro/batida confirmados à lista DP, casos estruturais à bateria O280. Os 14 eram 19 em 02/10 (`app/docs/BACKLOG.md:1349`); critério E6 aposentado em 11/12 (`app/docs/BACKLOG.md:2980-2981`). A remoção do instrumento espera palavra (`app/docs/CORTES.md:3750`). Hoje [nao medido].
- **1349 — FECHAR.** Entregáveis fechados em 02/10, 89,2%/87,4%, distância 695/296 dias, 242 pessoas, 8/22 contratos (`app/docs/BACKLOG.md:1349`). Placar existente (`app/core/espelho_verdade.py:169-225`), R1 somente termômetro pela L-114. Medida atual [nao medido].

**Sondas propostas, sem execução**

Para cada competência, 12/2026 e 01/2027, sem `--csv`:

- 1255/1305: `diff_calculador --mes M --ano A --contra-gravado` (`app/ponto/management/commands/diff_calculador.py:35-67,603-631`). Mede impacto por rubrica, pessoas e dias, sem certificar.
- 1335/1349: `e6_oraculo --mes M --ano A`, acrescentar `--so-txt` para 1335 (`app/ponto/management/commands/e6_oraculo.py:294-347,423-457`).
- 1286: `R=[medir(e,M,A) for e in Empresa.objects.filter(ativa=True)]; P={(x['colab'],x['dia']) for r in R for x in r['espelho_x_dia_pago']}; print(len({c for c,d in P}),len(P))`. `medir` em `app/folha/porta_export.py:378,725-789`; chaves em `:26-129`. Campos reais em `app/colaboradores/models.py:40-44`, `app/ponto/models.py:341-375,424-453`. Cartão × TXT mensal conta colabs, não dias divergentes.

Nenhuma obra independente abre neste conjunto (`CLAUDE.md:255-283`).

## 02/01 06:11 · sessao 61104b7b1f35 · ENTRADA-LOTE81-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/CORTES.md:3701

As 15 linhas foram localizadas no BACKLOG. O anexo físico e a confirmação independente do hash estão [nao verificado]. Usei o anexo textual e a cópia disponível.

**Critério comum:** nenhuma obra independente sem impacto demonstrado e teto definido. Alterações no motor, escala, vínculo e gravado exportado exigem `!`. CLAUDE.md:194,255–283.

## Leitura e sondas

Para todas as sondas abaixo, repetir em `(12,2026)` e `(1,2027)`, usando `janela_fechamento(mes,ano,colaborador.empresa)`. Contar o conjunto `S` de pares distintos `(colaborador_id,dia)` e `len({i for i,d in S})`. Separar dias ainda em curso e dias desconhecidos. Nenhuma sonda foi executada. app/ponto/janelas.py:66; CLAUDE.md:38.

**946 — SELO-FECHAR3-INSTAVEL.** Pousado 28/10, 18:1x. Antes: explicava #175 quando o teste esperava #174. Hoje C8 escolhe o mais novo por `-criado_em,-pk`; o gate preserva esse sobrevivente. O teste cobre ambas as ordens. Impacto atual [nao medido]. Cruza PIRAMIDE em `chamados/juizes.py`. Teto novo zero. app/docs/BACKLOG.md:946; app/docs/CORTES.md:848; app/chamados/juizes.py:2494; app/chamados/models.py:842; app/chamados/tests/test_fechar3_retorno_do_gate.py:85.
**Sonda 946.** `ChamadoColaborador.objects.filter(status_local__in=VIVOS,modulo_origem__in=CALADOS_POR_ISENCAO)`. Agrupar pelo `dia_do_fato(ch,fortes=True)`; nos grupos com irmãos e premissa ainda furada, testar se `cobranca_viva_do_dia(ch.colaborador,CALADOS_POR_ISENCAO,d)._gate_premissa_do_fechamento(registrar=False)` permite fechar. Esperado zero. app/chamados/models.py:53,811; app/chamados/juizes.py:92,2494.

**951 — ACERVO.** Em 24/12, 00:49, cinco grupos de cinco pessoas da competência 09 exportada, emp2. A exclusão é deliberada; o código veta o componente inteiro. Estoque atual [nao medido]. Destino REGEN com DIFF e Pauta DP, somente após `!`. Cruza identidade E1 e exportação. Teto [nao verificado]. TRES-DO-TOPO consta no BACKLOG; literal correspondente no CORTES [nao verificado]. app/docs/BACKLOG.md:951; app/chamados/management/commands/backfill_decisoes_pergunta.py:389,656; app/docs/LEIS.md:127.
**Sonda 951.** Para cada colaborador `c`, `G=[pks for _,_,pks in fio.grupos_de_colisao(colaborador_id=c.pk)]`; `fora,grupos,sem=_grupos_fora(G,lambda ds: fio.veto_de_competencia(c.empresa,ds,{}) if ds else None)`. Contar `PerguntaDisputa.objects.filter(pk__in=fora)` por `colaborador_id,data_evento`. app/chamados/services/fio.py:1995,2804; app/chamados/models.py:3051.

**954 — A2 e origem.** (A) Ainda devolve a chave quando A2 alcança zero dias. (B) A porta já distingue origem inexistente e estrangeira, porém o fecho ainda admite ambas; deveriam sair do universo como a retratada. Caso atual com data, hora e número [nao verificado]. Cruza DIA, PIRAMIDE e AEJ pela identidade da batida. Teto zero. app/chamados/services/fio.py:2360–2413,2488–2525,2695; app/docs/BACKLOG.md:954.
**Sonda 954.** `PerguntaDisputa.objects.filter(conversa=False,data_evento__isnull=False).exclude(via_resolucao__in=PerguntaDisputa.VIAS_FORA_DO_FATO)`. A: filtrar `batida_origem__isnull=True,instancia_marco=''` e contar `not fio._dias_alcancados_sem_dia([p],{},dia_da_chave=p.data_evento)`. B: filtrar origem não nula, classificar `getattr(fio._episodio_sem_dia(p,{}),'motivo',None)` nas duas causas e testar pertença a `fio.fecho_do_fato([p])`. app/chamados/models.py:3051–3076; app/chamados/services/fio.py:2562,2620. [nao medido].

**961 — CODEX-ESTADO.** Pousada 29/10, 01:1x, `0161967a`. Schema, seleção de finais, raspagem isolada, erro de leitura, histórico, atos sem prova e truncamento existem. Medida de 29/10: 23 finais, máximo 17.521 caracteres, teto 20.000. Achado: uma final com cabeçalho `NAO PUBLICAR` passa pelo filtro atual; o selo não injeta esse caso. Publicação efetiva dessa classe, URL e dano [nao verificado]. Sonda de host: contar finais com esse cabeçalho nos JSONL e conferir o arquivo publicado. Instrumento, sem ORM de pessoas/dias. Teto novo zero. app/docs/BACKLOG.md:961; bin/gerar_codex_estado.py:6–28,77–159; bin/codex_estado.sh:24–38; bin/tests/test_codex_estado.sh:30–68.

**963 — JUIZ DO PAR, grupo 1.** Pouso 1 em 29/10, 20:1x, DIFF zero. Detector ainda chama `_match_marcos(...,derivar=False)` sem turno: segunda resposta declarada. A ata, declaração e lastro já leem caminhos comuns. Restam leitores no propositor, flip, materialização, reorganização e desvio. Caso atual e frota [nao medido]. app/docs/BACKLOG.md:963; app/chamados/detector_anomalias.py:186–200; app/ponto/propositor.py:128,265,331; app/ponto/services/flip_auto.py:243; app/chamados/services/materializacao.py:435; app/ponto/management/commands/propor_reorganizacao.py:107; app/chamados/services/desvio_escala.py:80; app/ponto/services/cartorio.py:462; app/chamados/services/declaracao_texto.py:123; app/ponto/services/lastro.py:85.
**Sonda 963.** Por `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim))`, carregar `turnos_do_colab(c,d,d)` e `marcos_turno(ec.tipo_escala,d,ec=ec)`, com `ec=escala_vigente(c,d)`. No universo do detector, comparar `_match_marcos(marcos,locs,[False]*len(locs),90,derivar=False)` com a chamada incluindo `turno=t`; `locs=sorted((timezone.localtime(b.timestamp),b.tipo) for b in t.batidas)`. Contar divergência de ocupantes, para julgamento pela regra. app/escala/models.py:1978; app/escala/utils.py:608–645; app/escala/servico_jornada.py:15,69.

**964 — MOTOR PASSA TURNO.** A chamada ainda entrega somente o período. Medida de 29/10: 573/5.505 dias, com 565 na coluna do BACKLOG; diferença entre números [nao verificado]. Caso col911, 06/10, E13:44:02/S14:42:26: sem a guarda atribuiria a entrada à volta e cobraria 438 minutos antecipados. A L-084 manda Cadastro x Realidade; a guarda atual protege esse caso. Resíduo atual [nao medido]. Cruza motor, DIA e O280. O `!` antigo ficou suspenso; teto atual zero no v2. app/ponto/motor_calculo_v2.py:2542; app/escala/regua_defesa.py:457; app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:301; app/docs/CORTES.md:3753.
**Sonda 964.** Capturar em memória as chamadas `(d,m,e,s,resposta)` de `cumpriu_a_volta_do_intervalo` durante `autoridade_do_periodo(c,ini,fim,competencia=(ano,mes))`, em conexão somente leitura. Localizar `e` na volta reconhecida por `intervalos_do_turno(t)+pausas_abaixo_do_piso(t)`; comparar a resposta com o ocupante de `hfi` do `_match_marcos(...,turno=t)` e tolerância de 10 minutos. Contar divergências por dia do turno; dinheiro e correção pela lei exigem julgamento separado. app/ponto/services/espelho.py:1057; app/ponto/turnos.py:499,546,1993; app/ponto/models.py:12; app/ponto/motor_calculo_v2.py:60.

**Corte comum 954, 963 e 964:** DIA-FECHA-PELO-CADASTRO, 29/12, 01:45, itens (1) e (7), congela os lugares restantes até corte próprio. O280 recebe os lugares do motor e fechamento na troca. **Ronald, autoriza retomar A2, fecho e leitores restantes do par na DIA?** app/docs/CORTES.md:3695,3701,3750–3753.

**967 — O261 complemento.** Obra independente fechada em 24/12, absorvida pela O261-E-CELULA-20-UM-DONO. Origem: col292, 21/09, #4376, p#34412/p#51322, 4h14; hora [nao verificado]. (A) 453 dias históricos, alcance pelo juiz da porta. (B) 2.970 carimbos históricos, guarda C6 instalada. (C) 807 casos históricos, emissão busca chamado vivo; exportada tem tratamento próprio pelo DP. (D) vigia mede alcance e carimbos. Estoque atual [nao medido]. Cruza PIRAMIDE, CENTRAL e Resolver do supervisor. Teto independente zero. app/docs/BACKLOG.md:967,1045; app/docs/CORTES.md:865; app/chamados/juizes.py:1940; app/chamados/models.py:3930; app/chamados/services/disputa_emissao.py:491; app/chamados/reconciliador.py:2051.
**Sonda 967.** A/D: `vigia_fio.censo_alcance(agora=agora,competencia=(mes,ano),limite=10**9)['alcance_dias']`, pares `(r[1],r[2])` por rota `r[4]`, causa `r[5]` e detalhe `r[6]`. B: `carimbos_sem_lastro_por_dono()` e `PerguntaDisputa.objects.filter(pk__in=ids,respondida_em__isnull=True,resposta_colab='')`. C: `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas())`, aplicar `pergunta_viva(p)` e verificar `ChamadoColaborador.objects.filter(pk=chamado_que_lista(p),status_local__in=TERMINAIS).exists()`. app/chamados/services/vigia_fio.py:526,631,807; app/chamados/services/fio.py:100; app/chamados/models.py:3075,4266.

**969 — C6 TETO.** Já fechado. Em 14/12, 00:02, 30 perguntas de 27 pessoas, nenhuma do próprio marco pendente. Caso histórico #46480, 21/10, 14:45:08: carimbo antes das 14:50. Hoje emissão espera vencimento e C6 preserva a pergunta até o teto. Teto zero; cruza PIRAMIDE. app/docs/BACKLOG.md:969; app/ponto/services/cartorio.py:934; app/chamados/services/fabrica_da_celula.py:35; app/chamados/juizes.py:1681; app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:1–16.
**Sonda 969.** `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),celula__isnull=False,motivo__in=MARCO_DA_PERGUNTA)`. Aplicar `pergunta_viva(p,agora=agora)` e testar todos os instantes de `instantes_dos_marcos_para_texto(p)` ainda anteriores ao vencimento (`agora < t+timedelta(minutes=TETO_MARCO_MIN)`). Para carimbos, consultar `materializada_em__isnull=False,via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU`; comparar com o teto. Reconstrução de cadastro histórico [nao verificado]. app/chamados/juizes.py:963,1023,1102; app/chamados/models.py:4266.

**973 — DUAS PISTAS.** STATUS pousada, programa base 7da04cc63, baixa 11/12. E2 no caminho O261, E3 lavra status e rótulo, E4 catraca 7→0. V3 segue O280, casos L-110 e DIFF de impacto por rubrica; fatias 8–10 autorizadas, 11 em diante espera palavra. Impacto pago dessas fatias zero pelo contrato, caso real atual [nao verificado]. Tetos da dona, nenhuma volta independente. app/docs/BACKLOG.md:972,973; app/escala/models.py:2115; app/core/medida_leitor_do_dia.py:302–339; app/docs/CORTES.md:4985–5008.
**Sonda 973.** Status: `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim),status_dia__isnull=True)` e separar pelas fontes de `status_dos_dias_lavrados`. V3: `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao__in=['motor','oraculo'])`; comparar por pessoa/dia as rubricas comuns, contando ausentes separadamente. Isso mede diferença lavrada; a certificação é pela bateria. app/ponto/status_dia.py:224–302; app/ponto/models.py:338–362; app/docs/LEIS.md:138.

**977 — E4 CONTRATO 20.** Os sete leitores chegaram a zero; os três crons viraram vigias em 04, 05 e 06/11; disparar perguntas também em 09/11. O corte E4-1 de 31/10, 14:5x, manda feriado perguntar A2: ler a coluna diretamente fecharia indevidamente 11 chamados. Sistema já segue a decisão. Cruza PIRAMIDE e O261; resíduo atual [nao medido], teto zero. app/core/medida_leitor_do_dia.py:339; app/config/crons.py:2196–2257; app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1–18.
**Sonda 977.** Feriado: pares retornados por `feriado_reavaliar.espurios(feriado_reavaliar.universo())`. Lastro: pares de `com_lastro_sem_evento(julgar())`. Reconciliação: `ChamadoColaborador.objects.filter(status_local__in=VIVOS)`, excluir colaboradores de `eventos_pendentes()`, selecionar `_veredito_premissa(ch)` existente e morto, aplicar guarda CSF, `retencao_da_retratacao(...) is None` e `ch.reconciliaria(agora=agora)`; datar por `dia_do_fato(ch)`. app/chamados/services/feriado_reavaliar.py:15–41; app/ponto/services/lastro.py:238,512; app/chamados/management/commands/reconciliar_chamados.py:65–104.

**979 — GRADE EXPORTADA.** Substituída pela GRADE-v5 em 31/10, 16:2x. Dezesseis dias de célula, oito de tipo de dia, na medida histórica. Grade viva usa juiz da folga; PDF lê espelho, simulação e mapa usam grade comum. A 09 permanece guardada; diferença vai ao DP. Cruza PIRAMIDE e PILULA/calendário. Novo caso [nao medido], teto zero. app/docs/BACKLOG.md:979,995–996; app/docs/CORTES.md:868; app/escala/utils.py:1229; app/relatorios/pdf_espelho.py:240; app/ponto/services/simular_dia.py:5; app/ponto/management/commands/mapa_divergencia.py:104; app/ponto/services/espelho.py:523.

**981/982 — B3.** Ambos implementados: primeira reprovação do opus e terceira volta procedente do Codex. Liberação atual exige palavra do Ronald para desenho, ou aprovação independente para erro bobo. Corte posterior restringe o bloqueio ao merge. Sonda de host: contar reprovações e triagens procedentes por obra e conferir o estado B3. Datas e impacto atual [nao medido]. Instrumento, sem ORM aplicável e teto novo zero. bin/disjuntor.py:11–28,151–152,1678–1706,1953–1985,4363–4383; app/docs/CORTES.md:993,995.

**983 — TRAVA.** (1) Inteira com motivo pre-opus/pouso e volta intermediária já existem. (2)(3) Histórico e aviso ficaram registrados no runner ESMERIL. Em 20/12, 18:18, dois jobs aguardavam 2h35 e 2h29; reincidência em dois dias [nao verificado]. Sonda de host: observar entrada e aquisição da vez por obra, total em 24h e dias acima de 30 minutos. Histórico necessário ainda sem escritor localizado. Teto novo [nao verificado]. ESMERIL reaberta 01/01, 09:52, exclusivamente para receita da prova, uma volta. **Ronald, autoriza reabrir histórico da fila e aviso de espera acima de 30 minutos em dois dias?** CLAUDE.md:150; bin/suite.sh:290–347; bin/trava_teste.sh:231–250; app/docs/BACKLOG.md:3525; app/docs/CORTES.md:1207,5147–5161.

**987 — ADR.** Correção incorporada. Célula contém fato e referência viva; fotografia no gravado e versões do TXT. L-113 posterior limita guarda à 09; alteração de exportada gera aviso DP. Selo de natureza consta como futuro. Caso atual [nao verificado], teto zero. app/docs/ADR/0003-celula-tres-naturezas.md:18–35,128; app/docs/LEIS.md:161; app/ponto/services/fechamento.py:619–630.
**Sonda 979/987.** Para cada `ExportacaoDominioParticipante` com `arquivo__mes=mes,arquivo__ano=ano,arquivo__invalidada_em__isnull=True`, obter `por_dia_da_grade(grade_da_celula(c,ini,fim))`; comparar seus mapas de abono, previsto e realizado com `DiaPago.objects.filter(colaborador=c,mes=mes,ano=ano,versao='motor',tipo='dia')` nos três campos `minutos_abonados,minutos_previstos,minutos_realizados`. Contar dias divergentes e ausentes separadamente. O TXT dá fotografia mensal; diferença financeira diária histórica [nao verificado]. app/folha/models.py:106,248; app/ponto/models.py:375–377; app/ponto/services/dia_pago.py:386; app/escala/services/leitor_celula.py:494.

## Fecho

| BACKLOG | Item | Saída | Motivo | Fonte |
|---|---|---|---|---|
| 946 | Gate | JA FAZ | Sobrevivente determinístico | app/chamados/juizes.py:2494 |
| 951 | Cinco grupos | ESPERA ! | Competência 09 protegida | app/docs/BACKLOG.md:951 |
| 954 | A2 vazio | ESPERA PALAVRA | DIA congelada | app/docs/CORTES.md:3701 |
| 954 | Origem inválida | ESPERA PALAVRA | Fecho permanece incompleto | app/chamados/services/fio.py:2406 |
| 961 | 1 Schema | JA FAZ | Schema medido | bin/gerar_codex_estado.py:6 |
| 961 | 2 Final | JA FAZ | Seleção explícita da fase | bin/gerar_codex_estado.py:96 |
| 961 | 3 Raspagem | JA FAZ | Raspador instalado | bin/codex_estado.sh:30 |
| 961 | 4 Falha | JA FAZ | Publicação isolada | bin/codex_estado.sh:24 |
| 961 | 5 Data | JA FAZ | Histórico e carimbo | bin/gerar_codex_estado.py:132 |
| 961 | 6 Prova | JA FAZ | Rotula ato sem evidência | bin/gerar_codex_estado.py:117 |
| 961 | Cabeçalho | FECHAR | Lacuna sem publicação indevida demonstrada | bin/gerar_codex_estado.py:107 |
| 963 | Grupo 1 | ESPERA PALAVRA | Detector mantém segunda resposta | app/chamados/detector_anomalias.py:196 |
| 964 | Turno | ESPERA PALAVRA | Motor de hoje congelado | app/docs/CORTES.md:3753 |
| 967 | A Alcance | FATIA DE O261 | Estoque pertence à dona | app/docs/BACKLOG.md:967 |
| 967 | B Carimbo | FATIA DE O261 | Porta instalada, medir passivo | app/chamados/models.py:3930 |
| 967 | C Pai terminal | FATIA DE O261 | Emissão e reate na origem | app/chamados/services/disputa_emissao.py:491 |
| 967 | D Vigia | FATIA DE O261 | Censo instalado | app/chamados/services/vigia_fio.py:526 |
| 969 | Teto C6 | JA FAZ | Emissão respeita vencimento | app/chamados/services/fabrica_da_celula.py:35 |
| 973 | E2/E3/E4 | JA FAZ | Status lavrado e catraca zero | app/core/medida_leitor_do_dia.py:339 |
| 973 | V3 | FATIA DE O280 | Motor novo tem contrato próprio | app/docs/CORTES.md:4985 |
| 977 | Feriado | JA FAZ | Vigia lê A2 | app/config/crons.py:2227 |
| 977 | Lastro | JA FAZ | Evento substituiu varredura | app/config/crons.py:2216 |
| 977 | Reconciliação | JA FAZ | Vigia sem escrita | app/config/crons.py:2230 |
| 977 | Disparar | JA FAZ | Exceção encerrada em novembro | app/config/crons.py:2207 |
| 977 | Telas | JA FAZ | Catraca zerada | app/core/medida_leitor_do_dia.py:339 |
| 979 | Grade exportada | FECHAR | Aval substituído por GRADE-v5 | app/docs/BACKLOG.md:995 |
| 981 | B3 Opus | JA FAZ | Limiar um instalado | bin/disjuntor.py:151 |
| 982 | B3 Codex | JA FAZ | Limiar três instalado | bin/disjuntor.py:152 |
| 983 | 1 Suite | JA FAZ | Porta de motivo instalada | bin/suite.sh:290 |
| 983 | 2 Histórico | ESPERA PALAVRA | Saldo do runner guardado | app/docs/CORTES.md:5157 |
| 983 | 3 Aviso | ESPERA PALAVRA | Reincidência ainda sem medida | app/docs/BACKLOG.md:3525 |
| 987 | ADR | FECHAR | Correção já incorporada | app/docs/ADR/0003-celula-tres-naturezas.md:18 |

**Nenhuma obra independente abre.** Os resíduos comprovados do produto pertencem à DIA congelada ou a donas existentes; os demais carecem de caso atual medido e teto. Não cabe pedido de construtor neste lote. CLAUDE.md:255–283; app/docs/CORTES.md:3701,5157.

## 02/01 06:11 · sessao 0a731656631a · ENTRADA-LOTE82-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: app/docs/BACKLOG.md:1009,1012,1014; CLAUDE.md:265-283

**Critério aplicado.** Os números de outubro e novembro são históricos. Impacto em 12/2026 e 01/2027 [nao medido]. As sondas abaixo ficam propostas, sem execução. Exemplos sintéticos identificam o comportamento deduzido do código, pela L-110. A entrada exige medida, saída existente, dependência e teto. (CLAUDE.md:255-283; app/docs/LEIS.md:138)

### Base comum das sondas

Para cada `(m,a)` em `[(12,2026),(1,2027)]`, percorra `Colaborador.objects.select_related('empresa').all()`. Para `co`, use `I,F=janela_fechamento(m,a,co.empresa)`, `D` como todas as datas de I a F inclusive e `C=CelulaDia.objects.filter(colaborador=co,data__range=(I,F)).select_related('colaborador','ausencia')`. Fixe `agora` uma vez. Cada sonda acumula pares distintos `R={(colaborador_id,data)}`. Pessoas = `len({p for p,d in R})`; dias = `len(R)`. (app/colaboradores/models.py:323-327; app/escala/models.py:1978-1989,2090; app/ponto/janelas.py:22-35,66-69)

As sondas de estoque precisam de confirmação da causa e dos falsos positivos e negativos antes de constituírem medida de abertura. (app/docs/CORTES.md:1045)

### As 15 linhas

**988 — PADRAO-DE-CIMA.** Interrompida em 31/10, 22:01, após nove voltas. O B3 continua contando por obra. Exemplo sintético, 01/01 às 12h, dois DESENHOS de obras distintas sobre a mesma entidade: falta comprovação do bloqueio conjunto pedido. Instrumento, sem consulta ORM de pessoas/dias aplicável. Sonda mínima: contar DESENHOS por entidade em 24h. Teto consumido; sem mudança de produto. (app/docs/BACKLOG.md:988; bin/disjuntor.py:1952-1966)
PDC-DESENHO, registrado em 31/10, exige novo desenho do harness. Prazo e literal em CORTES [nao verificado]. **ESPERA PALAVRA:** autoriza uma volta para redesenhar o harness? (app/docs/PROMPTS.md:1768; app/docs/RELATO-ARQUIVO.md:48136)

**999 — E4-7-D4-ABERTO-SEM-TURNO.** Já faz. Teste de 17/09, entrada 07h e saída 11h, às 12h, previsto até 19h: 240 minutos, status aberto e rótulo de andamento, corretamente. Medida histórica: 171 em 31/10. Cruza PILULA-UMA-MEDIDA e PIRAMIDE pelo calendário e juiz do turno. Teto zero. (app/ponto/tests/test_e4cal_l1_d4_natureza.py:140-172; app/ponto/status_dia.py:286-296; app/docs/BACKLOG.md:999; app/colaboradores/services/calendario.py:862-867)
Sonda: `L=CargaDaJanela([co],I,F); S=status_dos_dias_lavrados([(co,d) for d in D],agora=agora,carga=L); M=L.dias_encerrados(co,agora,motivos=True)`. Conte os pares em que `S[co.pk,d]['status']=='aberto' and M.get(d) not in ('turno_aberto','turno_aberto_relogio') and S[co.pk,d]['rotulo']!=ROTULO_EM_ANDAMENTO`. (app/ponto/status_dia.py:197-224,286-296; app/ponto/turnos.py:3529-3533)

**1006 — CODEX-CUSTO-POR-OBRA.** Dossiê pronto, esperando ordem. Agregação ainda por papel. Exemplo sintético, 01/01 às 12h, duas chamadas de obras diferentes no mesmo papel: agregado de duas chamadas, pedido exige uma linha por obra. Em 31/10, 0 disparos ANEXO-ENXUTO para 35 verificadores. Sonda: chamadas finalizadas por obra/papel, tokens das sessões e triagem. Consulta de pessoas/dias inaplicável. Cruza instrumento pétreo. Teto proposto de uma volta. (app/docs/BACKLOG.md:1006; bin/disjuntor.py:4526-4599,4805-4818; bin/codex_limite_estado.py:49-82)
Corte SOLTA-O-QUE-SO-A-ORDEM-SEGURA, 26/12 19:05, devolve a ordem ao Ronald, permitindo construção em cópia. **ESPERA PALAVRA:** autoriza liberar esta obra para o próximo pouso de instrumentos? (app/docs/CORTES.md:2517-2529; app/docs/RELATO.md:652)

**1009 — PARCIAL-NA-PORTA.** Guarda nos emissores existe; falta na porta de nascimento. AST exclui justamente `ChamadoColaborador.abrir`. Caso de teste 28/10, 480 minutos previstos, declaração de 300 sem período, batidas 08:00 e 11:01: emissão normal zero; nascimento direto potencialmente um, quando os demais vetos permitem. Regra exige zero. Cruza PIRAMIDE e Central (`chamados/views.py:1172`). (app/ponto/services/cartorio.py:428-460; app/chamados/models.py:1061-1071,3501-3550; app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:10-23,299-346)
Sonda: para cada `c` de C com `parcial_so_lista(co.pk,c.data,c.ata,c.julgada_em,agora)`, conte se `c.chamados.filter(status_local__in=VIVOS,modulo_origem__in=modulos_do_veto()).exists()` ou `any(p.viva for p in c.perguntas.filter(conversa=False,motivo__in=motivos_da_familia(FAMILIA_MARCO)))`. Estratifique sem período/com período; estoque atual, não emissão indevida histórica. (app/chamados/models.py:51-67,3038-3062,4317; app/ponto/services/cartorio.py:428-460)
Corte de 01/11: sem construir até E4-L1, já pousada. Literal específico em CORTES [nao verificado]. A cura dos lugares da Pirâmide exige outra palavra desde 31/12. **ESPERA PALAVRA:** autoriza medir a porta e incluir sua cura na dona, com uma volta? (app/docs/BACKLOG.md:1007,1009; app/docs/CORTES.md:4703-4708)

**1012 — PORTAO-PARCIAL-JUIZ-UNICO.** Restam cinco portões. Sintético 22/12, folga, declaração 10–11h (60 minutos): expressão admite passagem, juiz diz sem trabalho; dano efetivo [nao verificado]. (app/relatorios/furos.py:224; app/inteligencia/calculadores.py:52,149; app/escala/services/furos_diarios.py:45; app/chamados/services/declaracao_texto.py:124; app/chamados/juizes.py:516-543)
Sonda: `g=grade_da_celula(co,c.data,c.data)['dias'][0]`; conte quando `g['tipo_dia'] not in ('fora_vinculo','sem_celula') and (g['tipo_dia']!='trabalho' and not ausencia_parcial_cobra_o_resto(g)) != dia_sem_trabalho(c)`. Fatia PIRAMIDE, juiz C18 registrado em app/core/juizes.py:314. Teto proposto uma volta.
Corte PIRAMIDE-VOLTA, 31/12, mantém paradas as fatias de 23/12. Em 01/01 soltou somente a guarda. **ESPERA PALAVRA:** autoriza consolidar os cinco portões após a medida? (app/docs/CORTES.md:4693-4716,5092)

**1014 — MATERIALIZACAO.** Ainda deriva a cobertura do cadastro. Sintético 22/12: ata parcial 14–17h, 180 minutos; cadastro vencedor agora integral, 480 minutos. Materializador cala a cobrança, ata ainda indica resto. Divergência persistente [nao verificado]. K1 já pousou. Cruza Central pela materialização e PIRAMIDE pelo juiz da cobertura. (app/chamados/services/materializacao.py:60-87; app/chamados/reconciliador.py:1069-1094; app/chamados/services/resolver_caso.py:27; app/docs/BACKLOG.md:1014,2243)
Sonda: `t=c.ata or {}; bool(t) and _coberto_por_ausencia(co,c.data)!=(t.get('tipo_dia')=='ausencia' and (not t.get('cobertura_parcial') or t.get('periodo_parcial')=='sem_periodo'))`. Separar pelo status de `ausencia_cobre(co,c.data,para='cobranca')`, pois pendência pode calar legitimamente. FATIA DE PARCIAL-NA-PORTA, dentro do teto dela. (app/ponto/turnos.py:2733-2743)

**1016 — PARCIAL-DEMISSAO.** Já faz com dispensa. Teste 21/10, 08–12/13–17, quatro dispensas, ausência de 480 minutos. Borda sintética 22/12, parcial 10–11h, zero batidas e zero dispensas: fora_vinculo, zero minutos. Regra que obrigue 480 nessa borda [nao verificado]. Cruza motor novo/O280 pelo vínculo e AEJ pelo cadastro. (app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:80-97; app/escala/services/leitor_celula.py:49-71,524-528; app/ponto/calculador/cadastro.py:40-59; app/colaboradores/models.py:327)
Sonda: `t=c.ata or {}`; conte `c.data==co.data_demissao and t.get('cobertura_parcial') and t.get('periodo_parcial') not in (None,'sem_periodo') and not(t.get('minutos_realizados') or t.get('n_orfas') or any(l.get('luz') for l in t.get('lampadas',[]))) and grade_da_celula(co,c.data,c.data)['dias'][0]['tipo_dia']=='fora_vinculo'`. Teto zero agora; eventual mudança de motor, exportada ou dado de vínculo exige !. (app/ponto/services/cartorio.py:770-815; CLAUDE.md:193-196)

**1017 — VOCABULARIO.** Colisão possível. Sintético 22/12, jornada 08–17h, pausa 12–13h, quatro lâmpadas dispensadas pelo tipo denominado `justificativa`: leitor devolve justificado=True sem justificativa aprovada; correto False. Zero tipos em 01/11. Cruza AEJ em `ponto/models.py`. Cabe na validação de cadastro; o código reservado ainda não é validado. (app/ponto/models.py:603; app/ponto/services/ausencia.py:2051-2082; app/escala/services/leitor_celula.py:134-145; app/docs/BACKLOG.md:1017)
Sonda: `TipoAusencia.objects.filter(codigo='justificativa').count()`; pares de C em que `_justificado_lavrado(c.ata or {}) and c.ausencia_id and c.ausencia.tipo=='justificativa' and not Justificativa.objects.filter(colaborador=co,data_turno=c.data,status='aprovada').exists()`. Teto zero sem caso; validação simples se necessária. (app/ponto/models.py:162-186; app/escala/models.py:2090)

**1018 — PARCIAL-JUSTIF.** Mecanismo permanece. Sintético 15/12, previsto 480 minutos, parcial 08–13h, zero batidas, esqueci_saida aprovada sem marco casado: pode resultar FURO_SEM_COBRANCA, quando a classe deve ir ao cadastro. A dona encerrou como lista DP e bateria V3 em 23/12. Cruza O280/motor novo. (app/escala/utils.py:1335-1392; app/ponto/supra_juiz.py:394-454; app/docs/CORTES.md:843,860,922; app/docs/BACKLOG.md:2585)
Sonda: `J=set(Justificativa.objects.filter(colaborador=co,status='aprovada',data_turno__range=(I,F)).values_list('data_turno',flat=True)); A=cobertura_ausencia_periodo(co,I,F,para='folha')`. Conte C filtrada por `veredito_via='cartorio',protestos__contains=['FURO_SEM_COBRANCA']`, com `c.data in J and c.data in A and cobre_parte_do_dia(A[c.data])`. Teto zero para obra independente; motor v2 somente com novo ! e DIFF. (app/ponto/models.py:162-186; app/escala/models.py:2043-2077; CLAUDE.md:193-196)

**1019 — H10-PARCIAIS-09.** Absorvida por BACKFILL-UNICO. Medida 02/11, dump 01:34: 38 parciais; rejulgar 09 acrescentava 15 batida_ausente, 56 perguntas e 12 disputas. Pela L-124, correto preservar a foto até fato novo. Horários individuais [nao verificado]. Cruza PIRAMIDE/fechamento e O280. (app/docs/BACKLOG.md:1019,1115; app/docs/LEIS.md:147; app/ponto/services/fechamento.py:39-54)
Sonda: `A=cobertura_ausencia_periodo(co,I,F,para='folha')`; conte `d,a` com `cobre_parte_do_dia(a) and versao_para(d,co.empresa)==1`. A versão aplicável nas duas competências já é posterior à 1. Corte HORIZONTE-PARA-FRENTE de 02/11 13:38, registrado até o último horizonte; solta o backfill único no fim. Teto próprio [nao verificado]; gravado exportado exige !. (app/ponto/services/cartorio.py:162-165,288-307; app/docs/CORTES.md:869)

**1020 — H10-COL926.** Lista DP, 1 pessoa e 1 dia, 03/09, dono BATIDA. Horário, valores comparados e pauta efetivamente gravada [nao verificado]. L-099 determina destino administrativo. Cruza BACKFILL-UNICO/fechamento somente para eventual ato posterior. Teto zero. (app/docs/BACKLOG.md:1020,1115; app/docs/LEIS.md:124)
Sonda: `P=Pauta.objects.vivas().filter(ancora_tipo='dia',destinatario_departamento='dp').values_list('ancora_id',flat=True)`; conte `d in D` com `f'{co.pk}:{d.isoformat()}' in P`, parcial vigente e `InsumosDoDono(co,I,F,timezone.localdate(agora),agora=agora,sem_motor=True).dono(d)=='BATIDA'`. (app/pautas/models.py:45-83; app/ponto/management/commands/e6_oraculo.py:118-151,195-213)

**1024 — PAREI-FM-CORRENTE.** Instrumento antigo; arquivo citado ausente na cópia. Em 02/11, empresa 2, 22:00–22:04, disparo falso por alteração legítima da competência 11. Hoje, repetição [nao verificado]. E4 pousada em 03/11. Fechar, teto zero. (app/docs/BACKLOG.md:1024; app/docs/RELATO-ARQUIVO.md:48021)
Sonda: comparar duas fotos ordenadas de `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa_id=e).order_by('pk').values()` nas triplas onde `competencia_entregue(e,m,a)` responde verdadeiro. Pessoas pelas linhas modificadas; dias não identificáveis pelo FM mensal. (app/ponto/models.py:424-435; app/folha/export.py:731-768)

**1025 — SELO-CAMPOS-ACORDAM.** Teste ainda incompleto. Código correto: em 22/09 às 13h, D5 altera status, deve gerar zero EventoCelula e uma auditoria da mudança; mutante poderia gerar evento adicional sem ser visto pela foto do teste. O121 absorveu a contagem e encerrou em 24/12. Cruza o juiz de competência da PIRAMIDE. Teto zero. (app/ponto/tests/test_e3_status_lavrado.py:287-331; app/ponto/portas/celula.py:1726,1788-1793,1940-1953; app/docs/CORTES.md:1239; app/docs/BACKLOG.md:1419-1422)
Sonda: nas competências entregues, C filtrada por `data__lt=hoje,julgada_em__isnull=False,status_dia__isnull=True`. Conte pessoas/dias elegíveis e consulte `EventoCelula.objects.filter(celula_id__in=C.values('pk'))` e `LogAuditoria.objects.filter(modelo='CelulaDia',objeto_id__in=C.values('pk'),acao='veredito_celula')`. Estoque atual não prova emissão histórica. (app/escala/models.py:2115,2160-2164; app/core/models.py:360-371)

**1031 — DOCS-VELHAS.** Já corrigido no código: comentário atualizado, calendário lê D4, TELA-66 atualizada. Mensagem original de 95aa4fe1 [nao verificado]. Nenhum erro numérico atual demonstrado; consulta ORM inaplicável. Sonda mínima: referências AST a `eh_trabalho`. Cruza PIRAMIDE e calendário PILULA-UMA-MEDIDA; teto zero. (app/core/juizes.py:952-954; app/colaboradores/services/calendario.py:93-108; app/docs/BACKLOG.md:3229)

**1032 — PAREADOR-JANELA-ORFA.** Já faz: histórico carregado antes de recortar a janela. Teste com saída órfã 09/09 às 07h e par 13/09 19h–14/09 07h, 720 minutos. Sonda: reutilize S da linha 999 e conte `S[co.pk,d]!=status_do_dia_lavrado(co,d,agora=agora)`. Cruza PIRAMIDE, O280 e calendário PILULA. Teto zero. (app/ponto/turnos.py:3283-3390; app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:151-161,202-218)

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 988 | Desenho | ESPERA PALAVRA | Nove voltas consumidas, desenho interrompido. | app/docs/BACKLOG.md:988 |
| 999 | Aberto sem turno | JA FAZ | Rótulo diferencia andamento de saída faltante. | app/ponto/status_dia.py:286 |
| 1006 | Custo por obra | ESPERA PALAVRA | Dossiê pronto, liberação de ordem pendente. | app/docs/RELATO.md:652 |
| 1009 | Porta parcial | ESPERA PALAVRA | Guarda ausente na porta; cura cruza juízes. | app/chamados/models.py:1061 |
| 1012 | Portão parcial | ESPERA PALAVRA | Cinco repetições; fatias permanecem paradas. | app/docs/CORTES.md:4708 |
| 1014 | Materialização | FATIA DE PARCIAL-NA-PORTA | Mesma dependência entre cadastro, ata e cobrança. | app/docs/BACKLOG.md:1014 |
| 1016 | Demissão | JA FAZ | Dispensa reconhecida; borda restante sem dano provado. | app/escala/services/leitor_celula.py:68 |
| 1017 | Vocabulário | FECHAR | Zero tipos medidos; cabe validação de cadastro. | app/docs/BACKLOG.md:1017 |
| 1018 | Parcial e justificativa | LISTA AO DP | Dona encerrada; casos destinados ao DP e V3. | app/docs/BACKLOG.md:2585 |
| 1019 | Horizonte 09 | FATIA DE BACKFILL-UNICO | Foto protegida até fato novo ou backfill. | app/docs/CORTES.md:869 |
| 1020 | Col926 | LISTA AO DP | Um dia de dono BATIDA. | app/docs/BACKLOG.md:1020 |
| 1024 | Hash FM | FECHAR | Episódio antigo, dano atual sem prova. | app/docs/BACKLOG.md:1024 |
| 1025 | Selo D5 | FECHAR | Absorvido pela O121 encerrada. | app/docs/CORTES.md:1239 |
| 1031 | Documentos velhos | JA FAZ | Referência obsoleta retirada do código. | app/core/juizes.py:952 |
| 1032 | Janela órfã | JA FAZ | Pareamento anterior ao recorte da janela. | app/ponto/turnos.py:3283 |

**Nenhum pedido de construtor abre nesta entrada**, pelas perguntas (2), (3), (4) e pelos cortes de espera. (CLAUDE.md:265-283; app/docs/CORTES.md:4693-4716)

## 02/01 06:10 · sessao a55ad846bee7 · IMPORT-TARDIO-PREMISSA-DO-TOPO · construtor · origem=Code

RESUMO: achado | proximo: Opus integrar o bloco do selo e Code certificar | onde: bin/tests/test_import_tardio_contra_o_ar.sh:14

**Cura construída.** O modo `--lidos-tarde` calcula o fecho pelo commit no ar e confere os imports de topo dos módulos lidos tarde. `bin/import_tardio_contra_o_ar.py:197-214`

### Medições locais

- Sem argumento, BASE e cópia produziram saída idêntica, com 6.944 imports e rc 0. `bin/import_tardio_contra_o_ar.py:283`
- Modo novo: 313 módulos ao subir, 194 lidos tarde, zero nomes acusados, em **26,34 segundos**. `bin/import_tardio_contra_o_ar.py:282`
- Commit ilegível e boot vazio retornaram rc 2. `bin/import_tardio_contra_o_ar.py:208,230-232`

### Selo e RED

O selo está reservado ao Opus pela JUIZ-FECHADA, pois na BASE nomeia exclusivamente `deploy.sh` da lista fechada. `bin/tests/test_import_tardio_contra_o_ar.sh:14,28`; `bin/codex_pergunta.sh:351-356`

Preparei o [bloco temporário de 40 linhas](/tmp/tmp.WB7GmcBxbt/import_tardio_lidos_tarde.bloco.sh:1). Na BASE, o caso (a) falhou pelo motivo esperado. Na cópia, os quatro casos retornaram respectivamente 1, 0, 0 e 0. Certificação pendente pelo Code.

**Três mutantes experimentados**

| Trecho literal a substituir | Substituição | Caso que cai |
|---|---|---|
| `if m in tarde and a[1] in boot and a[2]` | `if m in tarde and a[1] not in boot and a[2]` | (a) |
| Mesmo trecho | `if m in novo and a[1] in boot and a[2]` | (c) |
| `tarde = _fecho(novo, sementes, boot \| (comandos - sementes))` | `tarde = (set(novo) & sementes) - boot` | (d) |

`bin/import_tardio_contra_o_ar.py:212-213`

**Limites do fecho:** chamada com argumento novo, método novo em objeto velho e import montado por texto. `bin/import_tardio_contra_o_ar.py:17`

**Teto:** instrumento 90/90 linhas acrescentadas. Selo 0/45 na cópia, com bloco proposto de 40/45. O diff permanece sem commit. [nao verificado]

## 02/01 06:10 · sessao 91b4db5dd902 · - · - · origem=Ronald (tmux)

- **963 — ESPERA PALAVRA.** O detector segue deliberadamente usando `derivar=False`, com selo que declara a dívida. Os leitores posicionais restantes precisam da DIA congelada. A retomada exige novo corte. [detector_anomalias.py:196](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/chamados/detector_anomalias.py:196), [CORTES.md:3701](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/docs/CORTES.md:3701).
- **964 — ESPERA PALAVRA.** O v2 ainda passa somente o período à régua. O caso col911, 06/10, 13:44–14:42, já tem guarda para impedir 438 minutos indevidos. Resíduo de dezembro/janeiro [nao medido]. [motor_calculo_v2.py:2542](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/ponto/motor_calculo_v2.py:2542), [test_juiz_do_par_ata_casa_pelo_turno.py:301](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:301).
- **973 — JA FAZ (STATUS), FATIA DE O280 (V3).** A catraca caiu de sete para zero. A construção do motor novo permanece subordinada aos cortes próprios. [medida_leitor_do_dia.py:302](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/core/medida_leitor_do_dia.py:302), [CORTES.md:5094](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/docs/CORTES.md:5094).
- **977 — JA FAZ.** Os quatro crons saíram dos juízes por varredura. O selo do feriado proíbe expressamente a leitura da coluna `status_dia`, pois fecharia indevidamente 11 chamados medidos em 31/10. [crons.py:2196](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/config/crons.py:2196), [test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1](/home/ronald/codex_ws/f600735826abbf8e08360b0058b44bc748521037/app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:1).

As sondas detalhadas, assinaturas e limites das competências por empresa foram encaminhados ao agente principal. Nenhuma alteração ou execução em produção.

## 02/01 06:08 · sessao ce6ba3b3e323 · - · - · origem=Ronald (tmux)

- **999 — JA FAZ.** D4 distingue `aberto` com saída faltante de dia ainda em andamento. Exemplo do teste de 17/09, 07–11, às 12h, previsto até 19h. O rótulo correto já é devolvido. 171 casos históricos em 31/10; dezembro/janeiro [nao medido]. `app/ponto/status_dia.py:56-59,286-296`, `app/ponto/tests/test_e4cal_l1_d4_natureza.py:140-172`.
- **1018 — LISTA AO DP/V3.** O conflito entre parcial e justificativa permanece no `elif` que exclui a justificativa. Caso sintético 15/12, 480 min previstos, parcial de 240 min, zero batidas, esqueci_saida aprovada sem marca casada. Pode emitir `FURO_SEM_COBRANCA`; classe deve ir ao cadastro. `app/escala/utils.py:1335-1392`, `app/ponto/supra_juiz.py:394-454`, `app/docs/CORTES.md:843,860,922`. Dona encerrada em 23/12 como lista ao DP e bateria V3. Novo toque no motor v2 exige DIFF e !. `app/docs/BACKLOG.md:2585`. [nao medido].
- **1019 — FATIA DE BACKFILL-UNICO.** Regra 1 permanece na 09, pela L-124; 38 parciais e deltas históricos +15/+56/+12 em 02/11. Registro sem construção até o último horizonte. `app/docs/BACKLOG.md:1019,1115`, `app/docs/CORTES.md:869`, `app/ponto/services/cartorio.py:162-165,288-307`. Comp09 guardada, exige DIFF, reversão e Pauta DP dos 64. `app/ponto/services/fechamento.py:39-54`.
- **1020 — LISTA AO DP.** 1 pessoa, 1 dia, 03/09, dono BATIDA. `app/docs/BACKLOG.md:1020`, `app/docs/LEIS.md:124`. Horário, valores e Pauta efetivamente gravada [nao verificado]. Sem obra autônoma.
- **1032 — JA FAZ.** Carrega histórico completo, julga antes de recortar e apresenta apenas turnos da janela pedida. `app/ponto/turnos.py:3283-3390`. Selo P16 comprova a propriedade mensal/unitário na fixture com saída solta e turno noturno. `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:151-161,202-218`. [nao medido] em produção. 

Sondas ORM e funções reais, com respectivos campos e referências, transmitidas ao agente principal. Nenhum arquivo alterado ou teste executado. [nao verificado]

## 02/01 06:08 · sessao 5bc2ccac1f74 · - · - · origem=Ronald (tmux)

**1009 — PARCIAL-NA-PORTA:** Guardas nos emissores funcionam (`ponto/services/cartorio.py:428-460,2102-2119`; `chamados/services/fabrica_da_celula.py:122`). As portas de nascimento ainda não aplicam esse predicado (`chamados/models.py:1061-1071,3501-3590`). Caso nominal de 28/10, 480 minutos previstos, declaração de 300 minutos sem período, batidas 08:00 e 11:01, exige zero emissão (`chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:10-23,140-151`). Dano atual [nao medido]. E4 já pousou (`BACKLOG.md:1007`), mas cruzamento com juízes e Central exige coordenação. **ESPERA PALAVRA**, teto proposto de uma volta após medida.

**1012 — PORTÃO:** Cinco repetições permanecem (`relatorios/furos.py:224`, `inteligencia/calculadores.py:52,149`, `escala/services/furos_diarios.py:45`, `chamados/services/declaracao_texto.py:124`). Em folga com parcial, portão permite continuar e juiz responde sem trabalho (`chamados/juizes.py:516-543`). Dano [nao medido]. **ESPERA PALAVRA**, fatia da PIRÂMIDE, explicitamente parada pelo corte (`CORTES.md:4693-4716,5087-5093`).

**1014 — MATERIALIZAÇÃO:** Ainda consulta cadastro vencedor, inclusive ausência pendente (`materializacao.py:60-87`; `ponto/turnos.py:2733-2743`). O reconciliador lê a ata também (`chamados/reconciliador.py:1069-1094`). K1 já pousou (`BACKLOG.md:2243`). **FATIA DE PARCIAL-NA-PORTA**, sem abertura independente.

**1016 — DEMISSÃO:** Dispensa lavrada já conta como fato no vínculo (`escala/services/leitor_celula.py:49-71,524-528`). Atestado em 21/10, 08–12/13–17, quatro dispensas, retorna ausência de 480 minutos (`escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:80-97`). Parcial hipotética 10–11, sem batida nem dispensa, resulta fora_vinculo/0. Regra dessa borda [nao verificado], impacto [nao medido]. **ESPERA !** para eventual alteração de vínculo/dinheiro.

**1017 — VOCABULÁRIO:** Colisão permanece possível (`ponto/models.py:603`; `ponto/services/ausencia.py:2051-2082`; `cartorio.py:857-891`; `leitor_celula.py:134-145`). Tipo `justificativa` integral, quatro dispensas e zero justificativas aprovadas seria lido como justificado. Anexo registra zero tipos em 01/11. **FECHAR** pela validação de cadastro existente, sem obra independente.

Sondas ORM completas, campos conferidos e referências enviados ao agente principal. Nenhum acesso a produção ou escrita realizado.

## 02/01 06:08 · sessao 06125233821d · - · - · origem=Ronald (tmux)

- **961 — JA FAZ.** Pousada 29/10 01:1x, `0161967a` (BACKLOG.md:961). O gerador seleciona respostas finais, rotula atos, datas e truncamento, aplica raspagem isolada (`bin/gerar_codex_estado.py:77-159`, `bin/codex_estado.sh:24-38`, `bin/relato.sh:159-166`). O selo não injeta uma resposta final com cabeçalho `NAO PUBLICAR` (`bin/tests/test_codex_estado.sh:30-68`), e esse cabeçalho escaparia ao filtro atual (`bin/gerar_codex_estado.py:107-159`). Dano real [nao verificado]. Teto histórico medido sobre 23 respostas em 29/10, máximo 17.521 caracteres, teto 20.000 (`bin/gerar_codex_estado.py:17-19`). Sonda de host, sem ORM.

- **981 e 982 — JA FAZ.** Limiares 1 e 3 efetivamente implementados (`bin/disjuntor.py:151-152,1678-1706,1953-1985`), com selo da primeira reprovação (`bin/tests/test_disjuntor.sh:483-489`). Pelo corte posterior SIMPLIFICA-V3, B3 segura somente o merge (`app/docs/CORTES.md:995`, `bin/disjuntor.py:4363-4383`). DESENHO exige palavra do Ronald; ERRO-BOBO exige aprovação independente de nova árvore (`bin/disjuntor.py:11-28`). Impacto atual [nao medido]; sonda de host por obra, sem ORM.

- **983(1) — JA FAZ.** `CLAUDE.md:150-154`, `bin/suite.sh:290-347`, `bin/volta_intermediaria.sh:73-91`. Cinco inteiras indevidas na noite 10–11/11, cerca de 15 minutos cada (`bin/suite.sh:291-292`). **983(2)(3) — ESPERA PALAVRA**, fatia de ESMERIL explícita no BACKLOG.md:3525. Fila atual tem classe, ordem, obra e titular (`bin/trava_teste.sh:163-189,231-250,293-326`), sem histórico de espera localizado. Em 20/12 18:18 dois jobs esperavam 2h35 e 2h29 (`app/docs/CORTES.md:1207`), sem confirmação de reincidência em dois dias. Teto pendente. ESMERIL só reaberta para receita de prova em 01/01, uma volta (BACKLOG.md:3062); moratória de ferramenta e bancada encerrada (BACKLOG.md:3445, CORTES.md:4267). **Autoriza reabrir o histórico de fila e o aviso de duas esperas diárias acima de 30 minutos?**

- **987 — FECHAR.** Correção vigente como desenho (`app/docs/ADR/0003-celula-tres-naturezas.md:18-35,104-130`), selo futuro expressamente sem obra agora. Foto no gravado FM/ED (`app/ponto/models.py:424-462`, `app/folha/models.py:106-139`), célula viva (`app/escala/models.py:1977-2026`). Lei posterior limita proteção ao cadastro de guarda (`app/docs/LEIS.md:161`); aviso DP implementado (`app/ponto/services/fechamento.py:619-630,1205-1217,1571-1572`). Sonda de pessoas divergentes em cada competência: `recalcular_fechamento_mes(mes,ano,somente_leitura=True,calcular_devido=True)` comparado a `valores_do_gravado(c,mes,ano)` pelos campos comuns (`fechamento.py:654-683`, `regen_exportada.py:77-90`). Totais mensais não identificam dias divergentes; `DiaPago` fornece o universo diário (models.py:307-350), comparador diário atual [nao verificado].

## 02/01 06:08 · sessao ad6b1db5d889 · - · - · origem=Ronald (tmux)

- 946 — **JA FAZ**. C8 conserva o chamado mais novo, com desempate pelo PK. O gate aplica a decisão independentemente da ordem. `app/chamados/juizes.py:2494`, `app/chamados/models.py:842`, `app/docs/CORTES.md:848`.
- 951 — **ESPERA !**. Os cinco grupos da competência exportada permanecem integralmente fora do apply. `app/chamados/management/commands/backfill_decisoes_pergunta.py:276`, `:656`, `app/docs/LEIS.md:127`.
- 954 — **ESPERA PALAVRA**. O fallback A2 persiste. O fecho ainda admite origens inexistentes ou estrangeiras, embora as portas de escrita as recusem. `app/chamados/services/fio.py:2406`, `:2522`, `:2695`, `app/docs/CORTES.md:3701`.
- 967 — **FATIA DE O261-E-CELULA-20-UM-DONO**. Alcance, carimbo e reate imediato têm caminhos instalados, com passivo atual [nao medido]. `app/chamados/services/vigia_fio.py:526`, `:807`, `app/chamados/models.py:3930`, `app/chamados/services/disputa_emissao.py:491`.
- 969 — **JA FAZ**. Emissão espera o teto do marco e C6 impede absolvição prematura. Medição de 14/12 comprova zero perguntas do próprio marco pendente entre 30 examinadas, de 27 pessoas. `app/docs/BACKLOG.md:969`, `app/chamados/services/fabrica_da_celula.py:35`, `app/chamados/juizes.py:1681`.

Sondas e referências completas encaminhadas ao agente principal. Nenhuma consulta de produção executada.

## 02/01 06:07 · sessao 6a0d283f877b · - · - · origem=Ronald (tmux)

| Linha | Saída | Motivo | Referência |
|---|---|---|---|
| 988 | ESPERA PALAVRA | Nove voltas, desenho interrompido por Ronald. | PROMPTS.md:1768; RELATO-ARQUIVO.md:48136 |
| 1006 | ESPERA PALAVRA | Dossiê pronto, liberação de ordem ainda pendente. | RELATO.md:652; CORTES.md:2517-2529 |
| 1024 | FECHAR | Instrumento antigo ausente, dano atual não comprovado. | BACKLOG.md:1024; RELATO-ARQUIVO.md:48021 |
| 1025 | FECHAR | Contagem absorvida pelo censo da O121, encerrada. | CORTES.md:1239; BACKLOG.md:1419 |
| 1031 | JA FAZ | Campo retirado, comentário atualizado e tela corrigida. | calendario.py:93-108; core/juizes.py:952-954 |

- **988:** B3 atual conta reprovação e voltas por obra (`bin/disjuntor.py:151-152,1952-1966`). O detector por entidade não foi localizado. PDC-DESENHO registrado 31/10 22:02, sem prazo explícito (PROMPTS.md:1768). Pergunta: autoriza redesenhar o harness para explicitar a causa da morte do mutante, em uma volta? Impacto atual [nao medido].
- **1006:** agregado atual tem chamadas e tokens por papel, sem tabela por obra (`bin/disjuntor.py:4526-4599,4805-4818`; `bin/codex_limite_estado.py:49-82,185-210`). Medida histórica 31/10: 0 disparos ANEXO-ENXUTO, 35 verificadores (BACKLOG.md:1006). Contrato V2 determina dia civil e pp sem calibração = sem medida (RELATO-ARQUIVO.md:48282). Corte de 26/12 manda devolver ao Ronald as travas exclusivamente de ordem (CORTES.md:2525-2529). Pergunta: autoriza soltar esta obra para o próximo lote de instrumentos, teto de uma volta?
- **1024:** episódio histórico emp2, comp. 11, 22:00–22:04, hash acusou alteração legítima (BACKLOG.md:1024). Sonda: comparar fotos ordenadas de `FechamentoMensal.objects.filter(colaborador__empresa_id=e,mes=m,ano=a).values()` somente para triplas com `competencia_entregue(e,m,a)` (`ponto/models.py:424-435`; `folha/export.py:731-760`). Dias e pessoas afetados [nao medido].
- **1025:** defeito do selo permanece em `ponto/tests/test_e3_status_lavrado.py:287-331`. Exemplo sintético 22/09 13h: mutante emitiria +1 EventoCelula, correto 0. A implementação atual está certa (portas/celula.py:1726,1788-1793,1940-1953), inclusive deixando a trilha de auditoria prevista. Sonda D5 dry por colaborador, janela real, contando `status_completaveis` de `julgar_colab(... apply_=False, completar_status=True)` (comando `lavrar_status_competencia.py:35-58`; cartorio.py:995-1013). Produção [nao medido]. O121 encerrada de vez em 24/12 (BACKLOG.md:1419-1422). 
- **1031:** `eh_trabalho` removido em 03/11, item correlato fechado em 01/01 (BACKLOG.md:1021). TELA-66 passou a mencionar espelho (BACKLOG.md:3229). Mensagem de 95aa4fe1 [nao verificado]. Sonda AST por campo e leitores, sem consulta ORM aplicável. 

Instrumentos 988/1006 sem consulta de pessoas/dias aplicável. Sonda mínima dos registros de desenho ou chamadas/sessões/triagem. Pouso próprio pela L-105 (LEIS.md:133), rito pétreo pelos arquivos de fábrica (CLAUDE.md:344-355; bin/codex_pergunta.sh:345), sem alteração de motor, gravado, escala, vínculo ou migration. Nenhuma dessas cinco abre obra independente.

## 02/01 05:58 · sessao 54d7a7945d5c · FILA-POR-CAUSA-EM-LOTE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: reforçar o teste de partição e corrigir a mensagem | onde: app/chamados/tests/test_fila_por_causa.py:307

## Bloqueadores

**B1 — A mensagem promete uma constância de consultas que o código não garante.**

A tranca faz uma consulta por combinação de empresa, mês e ano. Acrescentar chamados de novas competências ou empresas aumenta o número de consultas. A própria sonda registra 55 consultas na amostra e 57 na fila inteira. `app/chamados/juizes.py:1225-1229`, `x_5_comparacao.txt:6-7`.

A mensagem deve declarar que foram eliminadas as consultas individuais de disputa e perguntas, mantendo o custo dependente das combinações de empresa e competência.

**B2 — O teste admite uma regra de partição quebrada.** [nao verificado]

Defeito a plantar em `app/chamados/services/fila_por_causa.py:221`:

```python
if pergunta.celula_id:
    por_disputa[pergunta.disputa_id].append(pergunta)
```

Isso excluiria respostas válidas de perguntas sem célula. Todas as perguntas respondidas da classe nova têm célula. As perguntas sem célula dos testes anteriores estão sem resposta. A cobrança de 20 consultas também permaneceria intacta. `app/chamados/tests/test_fila_por_causa.py:215-218`, `app/chamados/tests/test_fila_por_causa.py:257-264`, `app/chamados/tests/test_fila_por_causa.py:307-326`.

O mutante sobreviveria pela leitura estática. Execução do mutante [nao verificado].

## 1–2. Mesma resposta e eleição da disputa

| Caso | Verificação |
|---|---|
| Disputa própria e pelo destino | A própria aberta prevalece. `app/chamados/services/fio.py:177-182` |
| Mais de uma própria aberta | Maior `aberta_em`, desempate pela maior PK. `app/chamados/services/fio.py:155-164` |
| Mais de uma pelo destino | Prevalece a pergunta de maior PK. `app/chamados/services/fio.py:185-195` |
| Disputa fechada | Excluída das duas eleições. `app/chamados/services/fio.py:145-154`, `:185-187` |
| Pergunta sem célula | Continua elegível. A tranca lê `data_evento`. `app/chamados/juizes.py:373-377` |
| Decisão por pergunta | Continua lendo a sequência de atos. `app/chamados/models.py:5058-5100` |
| Competência trancada | Preserva o juiz e o toque humano posterior. `app/chamados/juizes.py:1225-1244` |
| Sem empresa | O juiz devolve falso para a tranca. A FK é obrigatória no modelo. `app/chamados/juizes.py:1174-1178`, `app/colaboradores/models.py:323` |
| Colaborador fora da fila | Carregado por `in_bulk`. `app/chamados/services/fila_por_causa.py:210-214` |
| Chamado sem colaborador | A FK é obrigatória. `app/chamados/models.py:52` |

A eleição unitária já delegava ao próprio leitor em lote. Portanto, compartilham o mesmo predicado e desempate. `app/chamados/services/fio.py:123-136`.

Não encontrei mudança efetiva de causa nesses casos, considerando os registros estáveis durante a leitura. `app/chamados/services/fila_por_causa.py:215-244`.

## 3. Perguntas carregadas

- A consulta traz todas as perguntas das disputas eleitas, com campos completos e decisões carregadas. Preserva a ordenação por ID. `app/chamados/services/fila_por_causa.py:216-221`, `app/chamados/models.py:4456-4459`.
- O juiz continua lendo resposta, validação, materialização e tranca pelo mesmo corpo. A sequência de decisões conserva o desempate por instante e PK. `app/chamados/models.py:2137-2151`, `:5091-5100`, `:5184-5198`.
- A associação manual de `pergunta.disputa` usa a PK da própria FK. O colaborador também é identificado pela sua PK. Não identifiquei troca de empresa introduzida pela obra. `app/chamados/services/fila_por_causa.py:210-221`.
- A eleição pelo destino já admitia uma disputa de outro colaborador. A existência de registros assim entre empresas na produção está [nao verificado]. `app/chamados/services/fio.py:185-195`.

## 4. Tranca

Correta quanto ao escopo. É aberta antes dos julgamentos e encerrada ao sair do `with`, inclusive por exceção. Todas as perguntas participam da carga, com a competência determinada pelo corte da empresa respectiva. `app/chamados/services/fila_por_causa.py:224-233`, `app/chamados/juizes.py:1224-1229`, `:1335-1359`.

## 5. Falha da busca

| Leitor | Consequência |
|---|---|
| Placar | Interrompe a lavra antes da gravação. `app/core/management/commands/lavrar_badge_navbar.py:64-93` |
| Robô | A rota falha, mas o consumidor captura a exceção e devolve `sem_medida`. `app/api/views_mensageria.py:1612`, `mensageria/nucleo/ferramentas.py:1558-1566` |
| Pré-fechamento | Interrompe a execução antes das pautas. `app/folha/management/commands/pre_fechamento.py:42-63` |
| Comando | Propaga a exceção. `app/chamados/management/commands/fila_por_causa.py:12-13` |

A navbar lê o placar lavrado e dispõe de caminhos alternativos. Não identifiquei uma tela comum que passe a cair diretamente por essa alteração. `app/core/context_processors.py:65-100`, `:137-162`.

A propagação está expressamente autorizada em F-7. `x_1_pedido.md` ([nao verificado] quanto à execução).

## 6. Outros leitores e `dias`

**`dias` já existia na partição anterior.** O diff fornecido demonstra isso. A alteração passa a aproveitá-lo em `toques`, preservando a possibilidade de receber uma partição antiga sem essa chave. `x_4_commit.patch`, `app/chamados/services/fila_por_causa.py:233`, `:335-338`.

- O robô retira `_particao` antes de serializar e guarda o JSON resultante por cinco minutos. `app/api/views_mensageria.py:1616`, `mensageria/nucleo/ferramentas.py:1465-1471`.
- A pauta semanal também consome `toques`. `app/escala/services/fase_12x36.py:268`, `app/chamados/services/fila_por_causa.py:408-425`.
- O placar do Code extrai apenas os números. `bin/placar_code.sh:217-225`.

Não encontrei consumidor de produção que conte as chaves da partição ou serialize seu conteúdo integral.

## 7. Testes [nao verificado]

Há testes reais por identidade do chamado e gaveta esperada. O teste de custo cobra 20 consultas, com 4 e 16 chamados pertencentes a 3 e 12 disputas, e verifica uma chamada do juiz por disputa. `app/chamados/tests/test_fila_por_causa.py:266-305`, `:307-326`.

Além de B2, a verificação coletiva usa comprimentos das gavetas. Uma troca de chamados entre gavetas que conserve os totais escaparia dessa asserção. `app/chamados/tests/test_fila_por_causa.py:322-324`.

No dado fornecido, m1–m6 foram detectados. O resultado de m7–m9 está [nao verificado], pois o anexo traz somente a lista desses três.

## 8. Mensagem e teto

| Afirmação | Veredito |
|---|---|
| Antes consultava chamado por chamado | Correta. `x_4_commit.patch`, `app/chamados/services/fio.py:136` |
| Levava de quatro a oito minutos | Compatível com o dado de origem fornecido. [nao verificado] independentemente |
| Placar a cada cinco minutos | Correta. `app/config/crons.py:436` |
| Robô desiste em 45 segundos | Correta. `mensageria/nucleo/core_client.py:249-251` |
| Consultas não crescem com a fila | **Imprecisa. B1.** `app/chamados/juizes.py:1225-1229` |
| Cada conversa aberta é julgada uma vez | Correta para as disputas eleitas. `app/chamados/services/fila_por_causa.py:224-227` |
| Mesma causa, ordem e contagem | Confirmada na amostra fornecida. `x_5_comparacao.txt:9-11` |
| Erro na busca derruba a conta inteira | Correta. `app/chamados/services/fila_por_causa.py:209` |

**Teto aprovado**, pelo numstat fornecido em `x_4_commit.patch:14-15`.

| Arquivo | Entradas | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 36 | 45 | 9 |
| Teste | 89 | 90 | 1 | [nao verificado]

## Fila — 1 achado

**Ordem em caso de empate.** A ordenação SQL anterior já não tinha desempate final por PK. A partição preserva a ordem recebida, mas a estabilidade entre consultas com empates está [nao verificado]. `app/chamados/services/painel.py:112`, `app/chamados/services/fila_por_causa.py:228-232`.

A sonda fornecida é favorável à obra, com zero diferenças em 1.041 chamados, ordem e toques iguais, e 32,3 segundos para a fila inteira. `x_5_comparacao.txt:5-11`.

Nenhum arquivo alterado. Nenhum teste ou acesso ao banco executado. [nao verificado]

## 02/01 05:56 · sessao d5725039164a · ENTRADA-LOTE80-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:933

O anexo `x_1_linhas.md` não existe na cópia. As 15 linhas fornecidas conferem com o BACKLOG. O hash Git está [nao verificado].

**Régua comum.** Abaixo de 10 colaboradores, sem dinheiro exportado errado, cabe saída existente. Alterar motor v2, dados de escala, vínculo ou competência exportada exige `!` (CLAUDE.md:123,266-281; app/docs/LEIS.md:67,149). Nenhuma sonda foi executada.

### Entrada dos itens

- **874 — Docstring.** Ainda descreve o mutante ao contrário. Remover a condição atual deixa a marca visível na grade preenchida. Os testes cobram corretamente a marca. Dano [nao medido]. FECHAR, teto 0. (app/escala/tests/test_editor_calendario_tres_grades.py:17,94-112; app/templates/escala/folga_calendario_editar.html:47).
- **876 — Validado por.** O cartão omite o autor vigente, mas a autoria está gravada e tem leitor próprio. O histórico nem sempre mostra o nome. Caso real com dia e hora [nao verificado]. A entrada de 13/12 determinou só registro, sem vaga. Cruza Central/supervisor. Teto 0. (app/chamados/models.py:4239-4257; app/chamados/services/validacao.py:923; app/templates/chamados/partials/modal_fio.html:229; app/docs/BACKLOG.md:876).
- **879 — Itens 1, 3 e 4.** Pousados. Projeção de dois meses, calendário padrão, título e link já existem. Caso original cal 51→154, dia/hora [nao verificado]. Cruza PILULA-UMA-MEDIDA, painel do vínculo. Teto 0. (app/colaboradores/views.py:358-394; app/templates/colaboradores/partials/painel_vinculo.html:207-224; app/docs/CORTES.md:4178).
- **882 — Criar, copiar, excluir.** A falta de trilha geral persiste. Exceção de carga tem trilha, edição comum/cópia/exclusão não garantem. Exemplo sintético em 02/01 às 10h, uma cópia normal gera 0 linhas, L-007 exige 1. Em 12/12 às 23:58, três colaboradores em 27 dias. FECHAR. Alterar dados exigiria `!`. (app/escala/services/cadastro_tipo.py:408-421,508-535; app/docs/LEIS.md:65; app/docs/BACKLOG.md:882).
- **888 — Régua e comentário.** Pousados em 28/10 às 04h3x. A porta registra antes/depois, autor, motivo e só mudanças reais. O teste descreve 100→80, uma linha. Limite corrigido para 20 por avaliação. Falha excepcional da auditoria ainda pode ser absorvida, ocorrência produtiva [nao verificado]. Teto 0. (app/colaboradores/services/vinculo.py:1166-1200; app/escala/regua_defesa.py:578; app/core/auditoria.py:8-26).
- **889 (1) — Duração.** Colisão antiga fechada. Em 27/10 às 16h3x, 72 min exigiam início 04:01 abaixo do piso 04:05. Hoje a cópia calcula 00:13 + 200 min + 2 min = 03:35, antes de 04:25. Instrumento por comando existe. Noite real [nao verificado]. (app/config/crons.py:248-249,291-311; app/config/crons_duracao.json:91,127; bin/sombra.sh:521-524; app/docs/CORTES.md:2564).
- **889 (2)/925 — Portão.** Incremental e cobertura já existem. O deploy ainda exige ensaio inteiro do dia. Saldo absorvido por CRON-NAO-CABE-SOMBRA-155-MIN. Corte de 30/12 liberou duas voltas, 180 linhas de instrumento, 120 de teste, zero produto. (bin/sombra.sh:195-231,545-568; bin/deploy.sh:144-145; app/docs/CORTES.md:4069-4070).
- **910 — Folha.** K2 ainda julga retenção pela célula. C6/C19 não formam o juiz determinado pelo corte. Exemplo condicional, 02/01 às 10h, uma pergunta viva com ação humana, sem isenção L-033 e demais portas liberadas, K2 diz entra, a regra exige fora. Caso produtivo [nao medido]. Cruza PIRAMIDE e autoridade da folha. O121 fechada em 24/12, sem liberar esta construção. (app/folha/export.py:1174-1178,1574; app/docs/BACKLOG.md:1419; app/docs/CORTES.md:956-957).
- **910 — ESPERA PALAVRA.** CORTE-FOLHA-UNIDADE-1711 e JUIZ-PESSOA-SEGURA-A-FOLHA-1725 exigem novo aval citando o pré-desenho. Teto de construção [nao verificado]. Ronald autoriza construir o juiz pessoa_segura_a_folha_por_pergunta após remedir? (app/docs/CORTES.md:956-957).
- **931 (D) — Instrumento.** Já varre semanticamente AST, atributos, literais e apelidos. Teto caiu de 3 para 1. Em 27/10 às 22h2x, card 4165→3524, saíram 478 registrados e 163 silenciados. (app/core/tests/test_tripwire_contagem_de_pendencia.py:7-34,132-142; app/docs/CORTES.md:836).
- **931 — Badge.** Já conta mensagens humanas não lidas. Nenhuma divergência comprovada nesta finalidade. Teto 0. (app/chamados/services/pergunta_no_app.py:134-165; app/api/views.py:337; app/api/views_core.py:317).
- **932 (1)/933 — Silêncio.** Defeito ainda está no código. Exemplo sintético, 02/01 às 10h, cobrança com silêncio vencido às 09h, juiz conta 1, lista mostra 0; correto 1/1. O total da lista também inclui silenciosos sem verbo. Cruza Central e PIRAMIDE. (app/chamados/services/painel.py:193-194,346-360; app/chamados/services/verbos.py:48-51; app/chamados/juizes.py:1837-1869).
- **933 — Medida e saída.** Em 28/10 às 07:22, lista 2957, juiz 2935, 12 omitidos e 34 incluídos. Em 24/12 às 00:59, saldo de um caso legítimo para conferir, chamado 37690, col123, 08/11, hora [nao verificado]; zero nas duas competências então medidas. Fechamento mantido, lista ao admin. Janeiro atual [nao medido]. (app/docs/BACKLOG.md:933; app/docs/CORTES.md:842,855; app/docs/LEIS.md:98).
- **932 (2).** Fio já usa juiz da fila. Medida de 28/10, 604→442 colaboradores com contador. Cruza supervisor em views.py. Teto 0. (app/chamados/views.py:1092-1096).
- **932 (3).** Ranking já usa juiz da fila. Em 28/10 saíram 43 silenciados de 26 linhas. Teto 0. (app/escala/services/furos_diarios.py:192-215).
- **941 — Ata.** Ainda reproduzível pelo código. Col211 em 03/09, entrada 14:51, pausa 21:01–22:00, batida solta 21:02, saída 02:50. Ata correta 660 min, recálculo 599. A condição exige pontas adjacentes. (app/escala/utils.py:480; app/ponto/tests/test_v3_par_nao_adjacente.py:22-35,98-110).
- **941 — Saída.** Pago 09 correto. Abertas, seis pessoas, sete dias, zero minutos em 24/12 às 00:49. LISTA AO DP e caso da V3, cruza O280 e juiz do turno. Alterar exportada ou motor exige `!`. (app/docs/BACKLOG.md:941,1383; app/docs/LEIS.md:119,121,127).
- **945 — Cobertura.** MAPA gerado do código, com contadores e selos. Já faz. Cruza PIRAMIDE em `core/juizes.py`. Corte liberou apenas a camada de cobertura, restante espera 20/20. Teto 0. (app/docs/MAPA.md:85-105; app/core/management/commands/gerar_diagrama.py:1340-1403; app/docs/CORTES.md:824).
- **913 — Índice.** Já corrigido. O regex aceita espaços e parênteses. Conferência estática encontrou 730 IDs e zero ausentes, ante 72 em 16/11. Teto 0. (bin/tests/test_leis_indice.sh:37-53; app/docs/LEIS.md:212-962).
- **907 (3).** Em 17/11 às 14h2x, 351 dias: 48 iguais, 96 diferença de 4 min, 50 par único, 8 ímpares, 149 sem marca. Erro estrutural individual, horários e dono [nao verificado]. Lista de conferência. (app/docs/BACKLOG.md:907; app/docs/LEIS.md:124).
- **907 (4).** Trabalhadas 0/13 batem, noturno 9/13. Divergência financeira efetiva [nao verificado]. Sete pessoas aguardam mapa nominal. Texto integral do aval [nao verificado]. Ronald entrega o mapa dos sete restantes? (app/docs/BACKLOG.md:907).

### Sondas exatas propostas, somente leitura

Usar ORM Django com as classes dos arquivos citados. Para `(m,a)` em `(12,2026),(1,2027)`, definir `J(c)=janela_fechamento(m,a,c.empresa)`, `D(c)=[ini+timedelta(days=i) for i in range((fim-ini).days+1)]`, onde `ini,fim=J(c)`. Para cada conjunto **P** de pares pessoa-dia, contar `len({p for p,d in P}),len(P),len({d for p,d in P})`. (app/ponto/janelas.py:66; app/colaboradores/models.py:285,323).

- **874/879.** `P={(c.pk,d) for c in Colaborador.objects.all() for d in D(c) for e in EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(d),colaborador=c) if d in datas_que_o_calendario_manda(e.folga_calendario or e.tipo_escala.folga_calendario_padrao,d.year,d.month)}`. Mede exposição ao calendário. Dano da docstring não é mensurável por banco. (app/escala/models.py:145,1131-1149; app/escala/alimentacao.py:235; app/escala/folgas.py:47).
- **876.** `P={(c.pk,d) for c in Colaborador.objects.all() for d in PerguntaDisputa.com_validacao_vigente(PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=J(c),conversa=False)).filter(validacao_vigente_em__isnull=False).values_list('data_evento',flat=True)}`. Exposição ao selo sem autoria, dano [nao medido]. (app/chamados/models.py:3051-3077,4239).
- **882.** `P={(e.colaborador_id,d) for e in EscalaColaborador.objects.select_related('colaborador__empresa') for d in D(e.colaborador) if vinculo_cobre_a_data(e,d) and LogAuditoria.objects.filter(modelo='TipoEscala',objeto_id=e.tipo_escala_id,criado_em__date__range=J(e.colaborador)).exists()}`. Conta exposição aos atos rastreados. Sem trilha histórica, não se contam exatamente os atos omitidos. (app/core/models.py:349-370; app/escala/alimentacao.py:223-235).
- **888.** `P={(e.colaborador_id,timezone.localtime(l.criado_em).date()) for e in EscalaColaborador.objects.select_related('colaborador__empresa') for l in LogAuditoria.objects.filter(modelo='EscalaColaborador',objeto_id=e.pk,descricao__startswith='regua do vinculo:',criado_em__date__range=J(e.colaborador))}`. Mede mudanças auditadas. Falhas históricas da gravação [nao medido]. (app/core/models.py:349-370; app/colaboradores/services/vinculo.py:1197).
- **910.** Percorrer `FechamentoMensal.objects.filter(mes=m,ano=a).select_related('colaborador__empresa')`. Para cada `f`, `c=f.colaborador`, selecionar pessoas sem `competencia_entregue(c.empresa_id,m,a)` e com `classificar_export(c.empresa,m,a,fechamentos=[f])[0]['status']=='entra'`. (app/ponto/models.py:431-438; app/folha/export.py:731,960).
- Para essas pessoas, selecionar `PerguntaDisputa.objects.filter(colaborador=c,conversa=False,data_evento__range=J(c))`; incluir `(c.pk,p.data_evento)` em P quando `pergunta_viva(p,agora=t)`, houver `any(x['de'] in ('admin','colaborador') for i in tarefa_do_dia(c,p.data_evento,t)['instancias'] for x in i['acoes'])` e a célula do dia não satisfizer `nao_retem_pela_pausa`. `t=timezone.now()`. (app/chamados/models.py:3051-3063; app/chamados/juizes.py:963; app/chamados/services/tarefa_do_dia.py:76,1317; app/folha/export.py:1409).
- **931–933.** `B=qs_vivos(); F=set(qs_na_fila(_base=B,agora=t).values_list('pk',flat=True)); M=particionar_verbos(B,agora=t)['mapa']; L=set(B.filter(status_local__in=COBRANCA).exclude(pk__in=[k for k,v in M.items() if v in FORA_DA_LISTA_PADRAO]).values_list('pk',flat=True))`. (app/chamados/services/painel.py:139,162,346; app/chamados/services/verbos.py:30).
- Sondar separadamente `I=F-L`, `I=L-F` e, para 933, `I=(F-L)&set(B.filter(silenciado_ate__lte=t).values_list('pk',flat=True))`. Contar `P={(ch.colaborador_id,d) for ch in ChamadoColaborador.objects.filter(pk__in=I).select_related('colaborador__empresa') if (d:=dia_do_fato(ch,fortes=True)) and J(ch.colaborador)[0]<=d<=J(ch.colaborador)[1]}`. (app/chamados/models.py:52,61-66,105; app/chamados/juizes.py:92).
- **932 (2)/(3).** Repetir P com `I=set(B.values_list('pk',flat=True))-F`. No ranking restringir aos módulos `CALADOS_POR_ISENCAO` ou `sem_previsao_escala/nunca_bateu` e à coorte `FuroDiario.objects.filter(data__range=J(c),colaborador=c)`. (app/escala/services/furos_diarios.py:175-215; app/escala/models.py:2183-2184).
- **941.** Para cada fechamento da competência, consultar `turnos_do_colab(c,*J(c),ate=t)`. Em cada turno fechado, obter índices dos timestamps ordenados de `t.batidas`. Selecionar `(c.pk,t.data_turno)` quando um par de `intervalos_do_turno(t)+pausas_abaixo_do_piso(t)` tiver índices não adjacentes. Conferir minutos contra `CelulaDia.objects.filter(colaborador=c,data=t.data_turno).values_list('ata',flat=True)`. Sonda da classe candidata, saldo [nao medido]. (app/ponto/turnos.py:499,546,1993; app/escala/models.py:1978,2077).
- **907.** Extrair `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor').values_list('colaborador_id','data','minutos_realizados','horas_trabalhadas','horas_noturnas')` e marcas dos turnos pelo leitor anterior. Contar divergências após juntar pelo mapa físico pessoa-dia, indisponível. (app/ponto/models.py:341-377; app/ponto/turnos.py:1993).
- **889/925/945/913.** Sem entidade pessoa-dia aplicável. Sondas mínimas são duração por comando, cobertura do carimbo, `gerar_diagrama --check` e comparação dos IDs de CORTES.json com LEIS.md. (bin/sombra.sh:521-524; app/core/management/commands/gerar_diagrama.py:1539-1559; bin/tests/test_leis_indice.sh:37-53).

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 874 | Docstring | FECHAR | Erro textual sem dano demonstrado | app/escala/tests/test_editor_calendario_tres_grades.py:17 |
| 876 | Autor | FECHAR | Registro de tela sem vaga | app/docs/BACKLOG.md:876 |
| 879 | 1, 3, 4 | JA FAZ | Projeção, título e padrão pousados | app/colaboradores/views.py:358 |
| 882 | Criar, copiar, excluir | FECHAR | Três pessoas medidas, abaixo do teto | app/docs/BACKLOG.md:882 |
| 888 | Trilha e comentário | JA FAZ | Porta auditada e comentário corrigido | app/colaboradores/services/vinculo.py:1166 |
| 889 | 1 | JA FAZ | Instrumento pousado e colisão antiga encerrada | app/docs/CORTES.md:2564 |
| 889/925 | 2 | FATIA DE CRON-NAO-CABE-SOMBRA-155-MIN | Contrato vigente do ensaio | app/docs/CORTES.md:4069 |
| 910 | Retenção | ESPERA PALAVRA | Exige novo aval após pré-desenho | app/docs/CORTES.md:957 |
| 931 | AST | JA FAZ | Tripwire semântico existente | app/core/tests/test_tripwire_contagem_de_pendencia.py:132 |
| 931 | Badge | JA FAZ | Conta mensagem não lida | app/chamados/services/pergunta_no_app.py:134 |
| 932 | 1 | FECHAR | Saldo absorvido pela entrada 933 | app/docs/BACKLOG.md:933 |
| 932 | 2 | JA FAZ | Fio consulta juiz | app/chamados/views.py:1092 |
| 932 | 3 | JA FAZ | Ranking consulta juiz | app/escala/services/furos_diarios.py:192 |
| 933 | Silêncio | FECHAR | Saldo de novembro na lista do admin | app/docs/BACKLOG.md:933 |
| 941 | Ata | LISTA AO DP | Pago correto, caso registrado na V3 | app/docs/BACKLOG.md:941 |
| 945 | Cobertura | JA FAZ | Mapa gerado do código | app/docs/MAPA.md:85 |
| 913 | Índice | JA FAZ | Zero IDs ausentes na conferência estática | bin/tests/test_leis_indice.sh:37 |
| 907 | 3 e 4 | LISTA AO DP | Divergências exigem identificação do dono | app/docs/LEIS.md:124 |
| 907 | Sete restantes | ESPERA PALAVRA | Falta mapa nominal | app/docs/BACKLOG.md:907 |

Nenhuma obra independente abre pelas perguntas da ENTRADA-DE-OBRA (CLAUDE.md:259-283).

## 02/01 05:55 · sessao 632df7f3f643 · - · - · origem=Ronald (tmux)

- **874 — FECHAR.** Docstring incorreta persiste, mas os testes verificam corretamente a marca: `app/escala/tests/test_editor_calendario_tres_grades.py:17,94-112`; `app/templates/escala/folga_calendario_editar.html:47`. Sem dano produtivo medido.
- **876 — FECHAR como obra.** O selo omite o autor da validação vigente. A autoria existe no ato e na trilha. `app/templates/chamados/partials/modal_fio.html:217,229`; `app/chamados/models.py:4239-4257`; `app/chamados/services/validacao.py:923-927`. Sem vaga ou dano medido, conforme BACKLOG:876.
- **879 — JA FAZ.** Projeções, padrão e link implementados em `app/colaboradores/views.py:358-394` e `app/templates/colaboradores/partials/painel_vinculo.html:207-224`.
- **882 — FECHAR.** Falta trilha geral de criação, cópia e exclusão. Existe trilha para exceções de carga e regenerações. `app/escala/services/cadastro_tipo.py:392-421,469-489,508-535`; `app/ponto/portas/celula.py:466-484`. Medida de 12/12 abaixo do limite, BACKLOG:882.
- **888 — JA FAZ.** Trilha normal e comentário corrigidos em `app/colaboradores/services/vinculo.py:1166-1200` e `app/escala/regua_defesa.py:578-583`. Falha de auditoria excepcional ainda pode ser absorvida em `app/core/observ.py:94-139`, sem dano produtivo comprovado.

Consultas e referências complementares enviadas ao agente principal. Nenhuma obra independente recomendada nesses cinco itens.

## 02/01 05:53 · sessao db94fb582861 · - · - · origem=Ronald (tmux)

- **931 — JA FAZ.** O instrumento semântico existe em `app/core/tests/test_tripwire_contagem_de_pendencia.py:7-34,132-142,358-381`. O teto caiu de 3 para 1. O badge usa mensagem humana não lida em `app/chamados/services/pergunta_no_app.py:134-165`. Corte `app/docs/CORTES.md:836`.
- **932 (2) e (3) — JA FAZ.** O fio e o ranking consultam `qs_na_fila` em `app/chamados/views.py:1092-1096` e `app/escala/services/furos_diarios.py:192-215`. Medidas de outubro: 604→442 colaboradores no fio, 43 chamados silenciados em 26 linhas do ranking.
- **932 (1) e 933 — FECHAR como obra independente, saldo ao admin.** O defeito persiste na cópia: `app/chamados/services/painel.py:193-194,346-360` e `app/chamados/services/verbos.py:48-51`. Exemplo sintético, em 02/01 às 10h, cobrança aberta com silêncio vencido às 09h conta 1 no placar e 0 na lista. A regra exige 1 nos dois. `app/docs/CORTES.md:842`, `app/docs/LEIS.md:98`. A medida de 24/12 encerrou a obra com um caso de novembro, sem saldo nas duas competências então medidas (`app/docs/BACKLOG.md:933`). Janeiro atual [nao medido].
- Cruzamentos da eventual cura: Central/Resolver em `app/chamados/services/resolver.py:41-55`, Pirâmide em `app/chamados/juizes.py:1837-1869`. A consulta de produção para medir os conjuntos divergentes por competência, pessoas e pessoa-dia foi enviada ao agente principal. Nenhuma consulta foi executada.

## 02/01 05:53 · sessao 5142c3c1962d · - · - · origem=Ronald (tmux)

- **889:** FECHAR colisão antiga. Corte de encerramento `app/docs/CORTES.md:2564`. Hoje agenda 00:13–04:25, medida versionada 11.986 s em 12/12, cabe em 250 min (`app/config/crons.py:248-249,291-311`, `app/config/crons_duracao.json:91,127`). Instrumento de duração pousado (`bin/sombra.sh:521-524`). Produção atual [nao verificado].
- **925:** JA FAZ incremental e cobertura (`bin/sombra.sh:195-231`, `app/core/sombra_cobertura.py:32-49`). Portão ainda exige bloco inteiro (`bin/deploy.sh:144-145`, `bin/sombra.sh:545-568`). FATIA DE CRON-NAO-CABE-SOMBRA-155-MIN, autorizada em 30/12, duas voltas, 180 linhas de instrumento, 120 teste, zero produto (`app/docs/CORTES.md:4069-4070`).
- **945:** JA FAZ (`app/docs/MAPA.md:85-105`, `app/core/management/commands/gerar_diagrama.py:1340-1413`). Cruza PIRAMIDE-DOS-JUIZES (`app/core/juizes.py:1519`), teto 0. Sonda local somente leitura: `manage.py gerar_diagrama --check` (`gerar_diagrama.py:1539-1559`).
- **913:** JA FAZ. Inventário estático obtido com `rg`: 730 IDs de CORTES.json, nenhum ausente nos dois blocos em LEIS.md:212–962. Regex atual aceita espaços e parênteses (`bin/tests/test_leis_indice.sh:37-53`), exemplo `app/docs/CORTES.json:1725` declarado em `app/docs/LEIS.md:446`. Os 72 anteriores eram de 16/11 (`app/docs/BACKLOG.md:913`). Nenhuma suíte executada.

Itens de instrumento/documentação não têm entidade pessoa/dia correspondente. Impacto humano em dezembro e janeiro [nao medido]. Nenhuma obra independente abre.

## 02/01 05:53 · sessao 2041600713d0 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code certificar o RED | onde: app/chamados/tests/test_e3_r3_c5_sem_banco.py:54

- **V-1.** O teste usa `fio='sistema'` na porta real e exige `nao_sei`. A nova linha 61 exige `nada` quando `nao_sei=False`. (`app/chamados/tests/test_e3_r3_c5_sem_banco.py:54–62`).
- **V-2.** Unificadas as antigas linhas 129–130 de `app/chamados/tests/test_e3_pendentes_app.py:129` (143 colunas) e 180–181 de `app/chamados/tests/test_o261e_f5b_juiz_porta.py:180` (160 colunas). Todos os asserts preservados.
- **V-3.** Diff desta volta restrito aos três arquivos de teste acima. [nao verificado]

**RED previsto:** em `app/folha/fora_da_folha.py:96`, substituir o retorno por `return porta['fio'] if porta.get('nao_sei') else FIO_SEM_PORTA`. O assert da linha 62 deverá receber `sistema` onde exige `nao_sei`. Execução pendente [nao verificado].

**Teto**, medido por `git diff HEAD^ --numstat`:

- Produto: **9/10**.
- Testes: **60/60** (60 + 2 − 1 − 1). [nao verificado]

`git diff --check` passou. Diff entregue sem commit. Nenhuma suíte executada, conforme solicitado. [nao verificado]

## 02/01 05:52 · sessao 2f59db1abf8f · FILA-POR-CAUSA-EM-LOTE · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED, mutante e suíte | onde: app/chamados/services/fila_por_causa.py:224

### Decisões

- **M-1.** Uma chamada ao juiz por disputa aberta eleita, antes de distribuir os chamados. Ordem das gavetas preservada. `app/chamados/services/fila_por_causa.py:224`
- **M-2.** Os conjuntos de respostas são locais à chamada de `particionar`. `app/chamados/services/fila_por_causa.py:225`
- **M-3.** O teste cobra exatamente uma leitura por disputa, com lotes de 4 e 16 chamados. `app/chamados/tests/test_fila_por_causa.py:307`

### Teto contra o pai da BASE

| Arquivo | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 30 | 36 | 45 |
| Teste | 90 | 89 | 90 | [nao verificado]

Os 15 métodos de teste foram preservados. A maior linha da classe tem 146 colunas. `app/chamados/tests/test_fila_por_causa.py:248`

### RED-CERTO

Na BASE, espera-se que o primeiro lote produza quatro chamadas ao juiz para três disputas. A cobrança está em `app/chamados/tests/test_fila_por_causa.py:322`. Execução [nao verificado].

**Defeito a plantar** em `app/chamados/services/fila_por_causa.py:226`.

Trecho literal:

```python
com_resposta = {pk for pk in abertas
                if disputas_por_id[pk].respostas_sem_veredito(perguntas=por_disputa[pk])}
```

Troca:

```python
com_resposta = {pk for pk in disputa_id_por_chamado.values() if pk in abertas
                if disputas_por_id[pk].respostas_sem_veredito(perguntas=por_disputa[pk])}
```

Teste que deve matar o mutante: `ParticaoEmLoteTest.test_consultas_independem_do_tamanho`, na asserção da linha 322. [nao verificado] [nao verificado]

Sintaxe e `git diff --check` conferidos. Diff restrito aos dois arquivos autorizados. Sem commit, execução de suíte ou acesso ao banco. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fila_por_causa.py:142, testemunha=app/chamados/models.py:2099, RED=app/chamados/tests/test_fila_por_causa.py:322, quem-mais-le=placar, robô, pré-fechamento e comando, juizes novos=0, padrao=Single Source of Truth.

## 02/01 05:50 · sessao a65c1b655102 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: liberar a volta | onde: bin/recursos.sh:81

**1. Os dois bloqueios foram curados.**

- O selo limpa a variável herdada antes de carregar `recursos.sh`. Valores vazios ou inferiores a 192 MiB dão vermelho. `bin/tests/test_recursos_sourced.sh:104`, `x_4_prova.txt:6-7`
- As duas mensagens podem sair juntas, mas já são compatíveis. A remoção do volume ficou condicionada à rotação da senha. `bin/sombra_db.sh:69-83`

**2. Nenhuma regressão encontrada.** O rc, a ordem e o comando da cura foram preservados. Os demais blocos do selo estão intactos. `bin/sombra_db.sh:57-88`, `x_3_commit.patch`

**3. Mensagem do commit** [nao verificado]

- Nascimento com 256 MiB, recusa de tamanho inferior e selo com mínimo de 192 MiB confirmados. `bin/recursos.sh:83`, `bin/sombra_db.sh:68,98`, `bin/tests/test_recursos_sourced.sh:104`
- Recriação manual com preservação do volume e ressalva sobre a senha confirmadas. `bin/sombra_db.sh:69-83`
- **Fila 1.** O pico e o estouro estão registrados em `bin/recursos.sh:81-82`. O incidente efetivo, o passo 0732, a espera do deploy e a recriação em produção estão [nao verificado].

**4. Teto respeitado.** Produto 12/25, teste 7/15, contando linhas que entram. `x_3_commit.patch:14-16` [nao verificado]

## 02/01 05:47 · sessao 9bc9f41ef3dc · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: repor a conferência viva de K4 | onde: app/folha/fora_da_folha.py:92

## Bloqueio

**A-5 descumprida.** O K4 apagado conferia uma regra ainda viva da Folha. Quando a tarefa publica `rota=None`, `fio='sistema'` e `nao_sei=True`, a Folha deve responder `nao_sei`. A projeção do comparador executava o verdadeiro `_fio_da_porta`. A conferência desapareceu com `app/chamados/tests/test_e3_r3_c6_sem_banco.py:204` (BASE).

As testemunhas indicadas na entrega deixam escapar esse caso.

- `app/chamados/tests/test_e3_volta7_sem_banco.py:80` confere somente a projeção da tarefa.
- `app/chamados/tests/test_e3_r3_c6_sem_banco.py:38` fornece um envelope cujo fio já é `nao_sei`.
- `app/chamados/tests/test_e3_r3_c5_sem_banco.py:49` também fornece o fio já normalizado.

O defeito de devolver `porta['fio']` diretamente quando há desconhecimento escaparia dessas conferências. A normalização continua sendo responsabilidade de `app/folha/fora_da_folha.py:92`. Outra testemunha específica permanece [nao verificado].

## 1. Decisões do pedido

| Decisão | Resultado |
|---|---|
| A-1 | Cumprida. `app/chamados/juizes.py:1830,1863,1927`. |
| A-2 | Cumprida. `app/core/juizes.py:293,1566,1725,2347`. |
| A-3 | Cumprida. A órfã já recebe defeito em `app/core/tests/test_piramide_dos_juizes.py:97`. O novo alvo tem limite inscrito em `app/core/juizes.py:2134` e teste em `app/core/tests/test_piramide_dos_juizes.py:146`. |
| A-4 | Cumprida para a catraca nominal de chamadores. `app/chamados/tests/test_e3_pendentes_app.py:12,124`. Proibição da Folha preservada em `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21`. |
| A-5 | **Descumprida**, conforme bloqueio acima. |
| A-6 | Entrada integral retirada em `app/config/crons.py:915–918`. |
| A-7 | Mapas acertados em `app/docs/MAPA-JUIZES.md:195,200`, `app/docs/MAPA.md:100` e `app/docs/JUIZES.md:95`. Autoria separada das alterações da sessão [nao verificado]. |

## 2. Leitores restantes

Zero referências executáveis aos dois nomes encontradas na varredura da cópia, incluindo `bin/`, cron, painel, robô e templates. As ocorrências restantes em produção são históricas (`app/chamados/juizes.py:1753`, `app/chamados/services/vigia_fio.py:122`, `app/folha/fora_da_folha.py:26`).

## 3. Corpos preservados

Nenhuma linha executável das quatro funções mudou, conforme x_3 e os corpos atuais em `app/chamados/juizes.py:1830,1863,1927` e `app/chamados/services/tarefa_do_dia.py:1236`.

## 4. Testes apagados [nao verificado]

Conferência da tabela de x_4. Os números dos testes retirados referem-se à BASE. [nao verificado]

| Retirado | Testemunha vigente conferida |
|---|---|
| F5B:133 — terminal | `app/chamados/tests/test_o261e_f5b_juiz_porta.py:104,133,139`. |
| F5B:183 — silêncio/histórico | `app/chamados/tests/test_e3_portas_tarefa.py:106,486,493`. |
| F5B:221 — lote | `app/chamados/tests/test_e3_portas_tarefa.py:135`; paridade efetiva em `app/chamados/tests/test_e2_tarefa_do_dia.py:909`. |
| F5B:354 — registro | Autoridade aposentada. `app/chamados/tests/test_e3_pendentes_app.py:127`. |
| M6 — contrato C17 | Respostas vigentes em `app/chamados/tests/test_o261e_f5b_juiz_porta.py:133,152,165,176,186`. Resposta vazia em `app/chamados/tests/test_o261e_f5_alcance.py:186`. |
| DIFF:26,41,53,71,89,99,103 | Contratos exclusivos do instrumento aposentado. `app/chamados/tests/test_e3_pendentes_app.py:132`. |
| DIFF:131 — fachada | `app/chamados/tests/test_e3_volta7_sem_banco.py:80`. |
| DIFF:148 — consumidores | `app/chamados/tests/test_e3_leitores_c17_chamadores.py:124,137,156,172` e `app/folha/tests/test_os6_fio_unico_sem_banco.py:212–255`. |
| DIFF:160 — papel do vigia | `app/chamados/tests/test_e3_bloqueantes.py:213` e `app/chamados/tests/test_o261e_f5_alcance.py:393`. |
| DIFF:173 — A/B | `app/chamados/tests/test_e3_portas_tarefa.py:56`. |
| DIFF:192 — fila/isento | `app/chamados/tests/test_e3_portas_tarefa.py:47,73`. |
| K4:204 — envelope | **Conferência parcial perdida**, conforme bloqueio. Beco preservado em `app/chamados/tests/test_e3_r3_c5_sem_banco.py:212`; pauta em `app/chamados/tests/test_e3_r3_c6_sem_banco.py:161`. |
| K4:224 — assinatura | Exclusiva do comparador aposentado. `app/chamados/tests/test_e3_pendentes_app.py:132`. |
| D2 — concordância | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:142`. |
| Volta7 — DIFF A/B | `app/chamados/tests/test_e3_portas_tarefa.py:56,428`. |
| OS6 — DIFF | `app/folha/tests/test_os6_fio_unico_sem_banco.py:215,231,250,255`. |

## 5. Testes que mudaram de alvo [nao verificado]

- **F5B:** A/B exige rota, fila, ambos os verbos e fio; membro sem verbo exige preservação do mapa e ausência de porta. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:152,245`. O mutante m5 derrubou este último segundo x_5.
- **F3:** conserva a conferência do dia no C11 e dos dois contraexemplos da tarefa. `app/escala/tests/test_f3_beco1_folga_na_lista.py:74,233,251`.
- **CxR:** conserva a pré-condição de ausência conhecida de porta e exige resultado positivo do C11, inclusive a consulta ao juiz. `app/ponto/tests/test_cxr_tela_le_o_motor.py:385,410`.

## 6–9. Registro, cron, mensagem e teto

- **Registro:** x_3 confirma a retirada exclusiva de uma constante, um registro, uma camada, nove composições e três limites. Nenhum outro limite foi aumentado. `app/core/juizes.py:131,294,1567,1725,2347`.
- **Cron:** somente as cinco linhas da entrada aposentada saíram. `app/config/crons.py:915–918`.
- **Mensagem:** identifica a aposentadoria do juiz e do comparador e sua razão. O impacto efetivo em produção permanece [nao verificado]. `app/chamados/juizes.py:1753`.
- **Tetos:** produto **9/10**, testes **60/60**, pela soma da primeira coluna de x_3 [nao verificado independentemente]. [nao verificado]

## Fila

1. Dar baixa no achado do comparador aposentado, ainda listado em `app/docs/BACKLOG.md:2684`.
2. Ampliar futuramente a catraca nominal. Ela verifica chamadas resolvidas por AST, mas deixa de fora imports isolados e arquivos de `bin/` e templates. `app/chamados/tests/test_e3_pendentes_app.py:30,69,77`.

A prova integral de `r_juiz4b` permanece [nao verificado]. Nenhum teste foi executado nesta conferência. [nao verificado]

## 02/01 05:46 · sessao a571ce3f93b2 · ENTRADA-LOTE79-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; medir e colher os avais pendentes | onde: app/docs/BACKLOG.md:809,811,840,750

O anexo não existe como arquivo na cópia. Usei as 15 linhas fornecidas na mensagem. Hash Git [nao verificado]. Nenhuma escrita, suíte ou consulta à produção foi executada. [nao verificado]

**Regra de entrada.** Sem dano medido ou caso comprovado, fecha-se a entrada independente. Obra guardada exige liberação. Teto para as entradas fechadas: zero voltas. Motor v2, gravado exportado, escala e vínculo exigem `!`. CLAUDE.md:193-196,255-283; app/docs/CORTES.md:1208.

### Leitura das 15 linhas

- **780 (1–3), E3-RESTO.** Fechada em 24/12. A L-129 determina colaborador antes do admin quando existe ação alcançável. A tarefa aplica a regra e a Folha lê sua resposta. Medida de 14/11: 120 dias e seis divergências adicionais. Quantos mudariam na Folha [nao medido]. Cruza Pirâmide e Central. app/chamados/services/tarefa_do_dia.py:848-876; app/folha/fora_da_folha.py:72-96; app/docs/LEIS.md:151; app/docs/CORTES.md:891,898.
- **788, degrau do dono.** O residual de cobrança não ganha dono colaborador; pergunta alcançável precede admin. C9 considera vencido quando prazo ≤ agora. Medida de 14/11: 38 sem pergunta e 30 sem devida no aplicativo. A nova porta administrativa para pergunta vencida continua esperando palavra. **O admin pode decidir quando o colaborador não responde?** app/chamados/services/tarefa_do_dia.py:865-876; app/chamados/catalogo/motor.py:54-56; app/docs/CORTES.md:898; app/docs/BACKLOG.md:790.
- **809, tolerância.** Ainda há diferença. Exemplo condicionado a régua 5/10: 02/12, entrada 08:09 para marco 08:00, saída pontual; v2 desconta zero, regra manda nove minutos. Caso real [nao verificado]. O corte de 31/12 determina régua sindical no motor novo e preserva o v2. Cruza O280 e calculador. **Autoriza retomar a tolerância do v2, com `!` e DIFF da competência 11?** Teto novo [nao verificado]. app/ponto/motor_calculo_v2.py:2431-2435; app/ponto/calculador/pontualidade.py:148-151; app/docs/CORTES.md:885,3691-3703,4640-4641.
- **811, filtro do TXT.** Persiste a duplicidade. Mensal exportado com demais portas verdes pode receber `entra` do juiz e produzir zero registros no TXT; a regra do corte exige exclusão pelo próprio juiz. Dia e horário reais [nao verificado]. Cruza Pirâmide, K2. Corte preserva TXT e competências 09/10. Fecha independente sem impacto medido; eventual cura da dona exige palavra. app/folha/export.py:862,911,980,1031; app/core/juizes.py:341; app/docs/CORTES.md:887,4693-4713.
- **820, feriado.** Fechada em 13/12. O flag corrente continua decidindo a rubrica, sem fotografia no DNA. Caso condicionado: feriado de 25/12, 08–17h, intervalo 60 min, potencial troca de rubrica de 480 minutos após alteração do flag. Ocorrência [nao verificado]. Medida de 15/11: zero de 31 colab-comp; col940 pertence ao fallback G. Cruza O280 e Pirâmide. app/ponto/calculador/regras.py:418-452; app/ponto/services/fechamento.py:1241-1252; app/docs/BACKLOG.md:820; app/docs/LEIS.md:71,120.
- **826, outbox.** Pousado em 29/10. Evento e lavra entram na mesma transação; consumidor a cada minuto, idempotência na função e vigia de pendência. Teste de 05/08, 09:59 UTC: dois eventos, uma retratação, zero duplicatas na reentrega. Produção atual [nao medido]. Cruza a Pirâmide pelo fechamento. app/ponto/portas/celula.py:1729-1800; app/config/crons.py:454; app/ponto/tests/test_o_outbox_celula.py:155-193; app/docs/CORTES.md:858.
- **828, lastro.** Fechado em 08/11. Caso de teste de 12/12: marco 13:00, batida 13:02, uma cobrança encerrada pelo evento; vigia apenas conta. app/chamados/reconciliador.py:1802-1803; app/config/crons.py:807; app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:36-45,97-110.
- **828, órfãs.** O evento encerra pela lâmpada do próprio marco; furo real permanece vivo. Vigia somente leitura. As duas metades saíram da varredura; pessoas/dias atuais [nao medido]. Cruza Pirâmide, especialmente `chamados/juizes.py` e `ponto/turnos.py`. app/chamados/reconciliador.py:1369-1398,1515-1530,1795; app/config/crons.py:2240-2242; app/docs/LEIS.md:129; app/docs/CORTES.md:847.
- **836, 6x1.** A tela já mostra e grava domingo. Chave antiga `06` permanece problema de cadastro; leitor espera `6`. Col89 relatado em 28/10; horário e dano atual [nao verificado]. Lista ao DP, conforme L-099. app/escala/views_wizard.py:107-135; app/templates/escala/wizard_tipo_escala.html:278-280; app/escala/models.py:290-297; app/docs/BACKLOG.md:836.
- **840 (1).** Sem uso, edição correta. Com uso, ainda sobrescreve o mesmo calendário. Exemplo condicionado de 02/01 às 10h: mudar folga de 5 para 12 mantém o ID e perde a definição anterior; a lei exige versão com vigência. Dano [nao medido]. app/escala/folgas.py:824-864; app/docs/CORTES.md:982.
- **840 (2).** Arquivamento/exclusão conforme uso ainda ausente; modelo sem flag de arquivo. Permissão, confirmação e auditoria dessa ação [nao verificado]. Exige avaliação de migration e `!` para vínculo. app/escala/urls.py:36-38; app/escala/models.py:1831-1858; app/docs/CORTES.md:798.
- **840 (3).** Lista sem busca comum, embora o componente exista na tela de tipos. Dano [nao medido]. app/templates/escala/folga_calendarios_lista.html:8-45; app/templates/escala/tipos_lista.html:52-54.
- **840 complemento (2).** Lista já mostra uso e nomes; deduplicação por nome pode juntar dois homônimos. Caixa do vínculo ainda sem número de usuários. app/escala/views.py:724,734; app/templates/escala/folga_calendarios_lista.html:34-37; app/templates/colaboradores/painel_vinculo.html:204-224.
- **840 complemento (3).** Nome repetido já é recusado; igualdade de conteúdo, busca comum e arquivamento ainda pendentes. Corte de 27/10 manda arquivar com uso e excluir sem uso. Complemento de 16/11 diz arquivar sem uso, divergência que requer palavra. app/escala/folgas.py:802-823; app/docs/CORTES.md:798; app/docs/BACKLOG.md:840.
- **840, decisão conjunta.** O121 encerrou em 24/12. O corte de 20/11 exige aval próprio, sem prazo fixo, depois das obras indicadas. Cruza Pirâmide (`fechamento.py`) e Pílula (`colaboradores/views.py`). Teto futuro [nao verificado]. **Autoriza construir O148 agora, mantendo a regra de arquivar com uso e excluir sem uso?** app/docs/BACKLOG.md:1419; app/docs/CORTES.md:982,4167-4178; app/escala/folgas.py:865-886.
- **845, U163.** Já faz: K6 consulta inclusive as 163, pela L1/L5. Corte de 16/11, um caso registrado; novo ato humano tem guarda própria, F6 preservada. Cruza Pirâmide e supervisor. app/chamados/services/materializacao.py:888-910; app/docs/CORTES.md:939,942,1232.
- **860, meia-respostas.** Lista ao DP. Medida de 24/12: 111 perguntas, 12 pessoas na 09, duas abertas na 10. L-130 e porta do estoque aberto existentes. Entregue permanece preservada. Dia/horário individual [nao verificado]. app/docs/BACKLOG.md:860; app/docs/LEIS.md:153; app/chamados/services/validacao.py:418-445.
- **868 K9.** Já faz: declaração consulta a guarda da competência, inclusive sob trava. app/ponto/services/declarar_dia.py:98-134,197-225; app/ponto/services/fechamento.py:2048-2094.
- **868 (a).** Recusa formato antigo de reversão sem prova de gravação. Dano [nao medido]. app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503-543.
- **868 (b–c).** Ainda existem dois predicados de religação. A escrita possui porta comum e trilha; contador de perguntas religadas continua ausente. Dano [nao medido]. app/chamados/rejuncao.py:133-152; app/chamados/services/fio.py:1436-1461,1591-1600; app/chamados/reconciliador.py:1778-1782.
- **868 (d–e).** A FK nula continua possível, mas indicação sem formulário perde botão e recebe aviso. Medida registrada de 17/12: 558 indicações, quantidade de pessoas/dias [nao medido]. Cruzam Pirâmide e supervisor. app/chamados/models.py:3038,3577-3580; app/chamados/services/tarefa_do_dia.py:1075-1093; app/folha/portas_retencao.py:138-148; app/docs/BACKLOG.md:868.
- **871, Repetir e modal.** Ambos pousados em 16/11. Há confirmação na grade preenchida e `pre-line` no diálogo. Smoke registrado; dano atual [nao verificado]. app/templates/escala/folga_calendario_editar.html:124-155; app/templates/core/_dialogo.html:122-123.
- **873, clique interno.** A condição correta continua presente. Falta o teste específico de clique na caixa/texto; demais lacunas do opus [nao verificado]. Sem falha funcional comprovada, fecha-se a entrada independente. app/templates/core/_dialogo.html:159; app/docs/BACKLOG.md:873; app/docs/LEIS.md:100.
- **750, desligado.** A porta comum já recusa sistema/cron e exige autor autorizado e motivo. Entretanto, as duas cópias `VIA_CASCADE` continuam presentes, inclusive para ativo. A porta comum admite reabertura após readmissão; os emissores ainda podem recusá-la. Nenhum caso atual comprovado; registro de 13/12 informa zero vivos. Cruza Pirâmide. app/chamados/models.py:1107-1121,1445-1446,1497-1500; app/chamados/services/adesao.py:94; app/chamados/services/trilha_reabertura.py:29-42; app/chamados/tests/test_desligado_porta_do_chamado.py:135-145.

### Sondas propostas, somente leitura

Para todas, repetir `(m,a)=(12,2026),(1,2027)` por `Empresa.objects.all()`, usando `ini,fim=janela_fechamento(m,a,e)`. `N(R)` conta pessoas distintas, datas distintas e pares pessoa-dia distintos. Janeiro representa o estoque disponível hoje. Nenhuma sonda foi executada, resultados [nao medido]. app/ponto/janelas.py:22-35,66-70; app/colaboradores/models.py:46,323.

- **780/788:** `u=dias_que_seguram(e,m,a,hoje=timezone.localdate(agora))`; para cada `cid,(_,dias)` em `u['dias'].items()`, contar `N((cid,d['data']) ...)` por `_fio_do_dia(u['colabs'][cid],d['data'],carga)`, com `carga=carga_da_tarefa(list(u['colabs'].values()),ini,fim,agora)`. Para DIFF, usar o laço de `diff_e3_sombra.Command.comparar` e selecionar pares cuja projeção `'fora_da_folha._porta'` muda; separar `competencia_entregue(e.pk,m,a)`. app/folha/fora_da_folha.py:82,131-187; app/chamados/management/commands/diff_e3_sombra.py:107-155.
- **809:** `ps=list(universo_da_competencia(m,a,e.pk)); cs=cadastro_dos_dias(ps,ini,fim); ids=[c.pk for c in ps]; rs=carga_dia_e_pares(ids,ini,fim,empresa=e,classificacao={i:{d:(c.trabalha,d in c.feriados,None) for (cid,d),c in cs.items() if cid==i} for i in ids}); cr=carga_creditos_v3(ids,ini,fim)`. Por pessoa, comparar `pontualidade_dos_julgados` com cadastro original e cópia em memória dos parâmetros 10/20, passando `ausencias_inteiras_por_dia=cr[cid][0],parciais=cr[cid][1],creditos_por_dia=cr[cid][2]`. `N` dos dias com atraso/antecipada diferentes e soma em minutos. Isola tolerância no v3; DIFF exato do candidato v2 ainda indisponível. app/ponto/management/commands/diff_calculador.py:65-96; app/ponto/calculador/pontualidade.py:86-170.
- **811:** `fs=ler_fechamentos_export(e,m,a); ids={i['colaborador_id'] for i in classificar_export(e,m,a,fechamentos=fs) if i['status']=='entra'}; bad={f.colaborador_id for f in fs if f.status not in STATUS_NO_TXT and f.colaborador_id in ids}`. Contar `len(bad)` e `N(DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',colaborador_id__in=bad).values_list('colaborador_id','data'))`. Dias expostos; erro mensal. app/folha/export.py:862-868,960; app/ponto/models.py:341-349,424-437.
- **820:** por pessoa do `universo_da_competencia(m,a,e.pk)`, ler `autoridade_do_periodo(c,ini,fim,competencia=(a,m))`. Comparar `particionar_ft` original com cópia em memória do vínculo usando o `valor_antes['trabalha_em_feriado']` da primeira `LogAuditoria` de `EscalaColaborador` posterior à última geração/regeneração/edição da célula, ordenada por `criado_em,pk`. Contar `N` dos dias cuja rubrica muda. Sem trilha histórica, classificar como indeterminado. app/ponto/services/espelho.py:1057; app/ponto/calculador/regras.py:418-473; app/core/models.py:349-374; app/escala/models.py:1981-2026.
- **826:** `q=EventoCelula.objects.filter(colaborador_id__in=Colaborador.objects.filter(empresa=e).values('pk'),data__range=(ini,fim),processado_em__isnull=True)`; `N(q.filter(tentativas__lt=5).values_list('colaborador_id','data'))`, repetir `tentativas__gte=5`. Processados antigos são apagados após sete dias. app/escala/models.py:2145-2173; app/chamados/reconciliador.py:1539,1582,1740.
- **828:** lastro `N((ch.colaborador_id,d) for ch,marca,d in com_lastro_sem_evento(julgar()) if ch.colaborador.empresa_id==e.pk and ini<=d<=fim)`; órfãs `N(PerguntaDisputa.objects.filter(pk__in=orfas_pela_lampada_sem_evento(),colaborador__empresa=e,data_evento__range=(ini,fim)).values_list('colaborador_id','data_evento'))`. app/ponto/services/lastro.py:238,512-524; app/chamados/reconciliador.py:1515-1530; app/chamados/models.py:3038-3077.
- **836:** `N(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),data__week_day=1,trabalha=True,escala_geradora__tipo_escala__tipo_ciclo='6x1',escala_geradora__tipo_escala__horarios_por_dia__has_key='06').values_list('colaborador_id','data'))`; controle com `'6'`. app/escala/models.py:261,1131-1135,1978-1994.
- **840 (1–3 e complementos):** `N(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim)).filter(Q(escala_geradora__folga_calendario__isnull=False)|Q(escala_geradora__tipo_escala__folga_calendario_padrao__isnull=False)).values_list('colaborador_id','data'))`; folga materializada: `N(FolgaDia.objects.filter(escala_colaborador__colaborador__empresa=e,data__range=(ini,fim),calendario_origem__isnull=False).values_list('escala_colaborador__colaborador_id','data'))`. Mede exposição; edição perdida e cliques sem versão/trilha [nao verificado]. app/escala/models.py:145-146,1149-1152,1879-1895.
- **845:** `Q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim),tipo_resposta='hora',motivo__in=('intervalo_saida','intervalo_volta'),validada_em__isnull=True,materializada_em__isnull=True)`; `N((p.colaborador_id,p.data_evento) for p in Q if no_universo_163(p) and pergunta_respondida(DecisaoPergunta.composta(p)) and entrega_que_barra_a_validacao(p))`. app/chamados/models.py:3038-3077,5184; app/chamados/services/universo_bug_par.py:33; app/chamados/services/validacao.py:218.
- **860:** mesmo modelo, `PerguntaDisputa.objects.filter(q_respondida_sem_texto(),colaborador__empresa=e,data_evento__range=(ini,fim))`; agrupar pares por `impedimento_estoque_l130(p,hoje=timezone.localdate())`. app/chamados/juizes.py:1794; app/chamados/services/validacao.py:421-445.
- **868 K9:** para cada pessoa/dia, contar `motivo_que_barra_ato_humano(c,d)` verdadeiro com `_recusa_do_dia(c,d,'folga',timezone.localdate(),ato_humano=True) is None`. app/ponto/services/declarar_dia.py:98-134; app/ponto/services/fechamento.py:2048-2094.
- **868 (a):** sem arquivo original de reversão, consulta exata impossível [nao verificado]. Sonda mínima: IDs de registros antigos sem `gravada=True`, cruzados com `PerguntaDisputa.data_evento` e `colaborador_id`. app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503-543.
- **868 (b–e):** para (b/e), `Q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim),conversa=False,celula__isnull=True,motivo__in=MARCO_DA_PERGUNTA)`; classificar existência da célula do mesmo colaborador/dia, `pergunta_viva` e lâmpada. Para (c), cruzar `LogAuditoria` de `acao='religar_celula_da_pergunta',modelo='PerguntaDisputa'` pelo `objeto_id` da pergunta. Para (d), passar portas reais dos dias retidos a `destinos_das_datas` e contar pares cujo retorno tem estado `acao_indisponivel` e destinos vazios. app/chamados/rejuncao.py:133-152; app/chamados/services/fio.py:1458; app/chamados/services/tarefa_do_dia.py:1031-1093.
- **871/873:** inexistência de registro persistido de cliques [nao verificado]. Sonda mínima no navegador, com dados artificiais, clicar caixa e texto e conferir diálogo aberto; testar Cancelar e confirmação. app/templates/core/_dialogo.html:159; app/templates/escala/folga_calendario_editar.html:124-155.
- **750:** para cada grupo de `classificar_vivos_desligados()`, consultar `ChamadoColaborador.objects.filter(pk__in=ids,colaborador__empresa=e)` e contar pares pelo `dia_do_fato(ch,estruturado=True)` dentro da janela. Para as cópias, consultar também `colaborador__situacao='ativo',status_local__in=ENCERRADOS,via_encerramento=VIA_CASCADE` e selecionar `ch.recusa_da_reabertura()[0] is None`. Mede candidatos, não tentativas históricas. app/chamados/services/trilha_reabertura.py:45-85; app/chamados/models.py:52-82; app/chamados/juizes.py:92-140.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 780 | 1 | JA FAZ | Colaborador precede admin | app/chamados/services/tarefa_do_dia.py:865 |
| 780 | 2 | JA FAZ | Folha lê a porta única | app/folha/fora_da_folha.py:82 |
| 780 | 3 | FECHAR | Recontagem histórica sem obra | app/docs/BACKLOG.md:780 |
| 788 | Degrau | JA FAZ | Ação alcançável governa | app/chamados/services/tarefa_do_dia.py:876 |
| 788 | Porta vencida | ESPERA PALAVRA | Falta lei da decisão administrativa | app/docs/CORTES.md:898 |
| 809 | Tolerância v2 | ESPERA PALAVRA | Corte vigente congela mudança, exige ! | app/docs/CORTES.md:3691 |
| 809 | Tolerância v3 | FATIA DE O280 | Régua na dona do motor novo | app/docs/CORTES.md:4640 |
| 811 | Filtro | FECHAR | Divergência estrutural sem impacto medido | app/folha/export.py:911 |
| 820 | Flag | FECHAR | Zero de 31 afetados | app/docs/BACKLOG.md:820 |
| 826 | Outbox | JA FAZ | Evento e consumidor instalados | app/config/crons.py:454 |
| 828 | Lastro | JA FAZ | Evento fecha, vigia conta | app/config/crons.py:806 |
| 828 | Órfãs | JA FAZ | Carimbo pelo evento | app/config/crons.py:2240 |
| 836 | Domingo | JA FAZ | Tela mostra e grava | app/escala/views_wizard.py:132 |
| 836 | Chave antiga | LISTA AO DP | Corrigir cadastro | app/docs/BACKLOG.md:836 |
| 840 | 1, edição | ESPERA PALAVRA | Versão exige aval próprio | app/docs/CORTES.md:982 |
| 840 | 2, exclusão | ESPERA PALAVRA | Arquivamento aguarda construção | app/docs/CORTES.md:798 |
| 840 | 3, busca | ESPERA PALAVRA | Componente comum aguarda aval | app/docs/BACKLOG.md:840 |
| 840 | Compl. 2 | ESPERA PALAVRA | Caixa ainda incompleta | app/templates/colaboradores/painel_vinculo.html:204 |
| 840 | Compl. 3 | ESPERA PALAVRA | Arquivamento diverge do primeiro corte | app/docs/CORTES.md:798 |
| 845 | U163 | JA FAZ | K6 inclui universo | app/chamados/services/materializacao.py:888 |
| 860 | Entregue | LISTA AO DP | Preservar competência entregue | app/docs/BACKLOG.md:860 |
| 868 | K9 | JA FAZ | Guarda consultada na declaração | app/ponto/services/declarar_dia.py:98 |
| 868 | a | FECHAR | Reversão antiga sem prova de gravação | app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:534 |
| 868 | b | FECHAR | Dois contextos, dano não medido | app/chamados/rejuncao.py:144 |
| 868 | c | FECHAR | Trilha disponível, contador sem dano comprovado | app/chamados/services/fio.py:1458 |
| 868 | d | JA FAZ | Botão retirado, aviso presente | app/chamados/services/tarefa_do_dia.py:1093 |
| 868 | e | FECHAR | FK religada pelo evento | app/chamados/rejuncao.py:119 |
| 871 | Repetir | JA FAZ | Confirmação presente | app/templates/escala/folga_calendario_editar.html:124 |
| 871 | Texto | JA FAZ | Quebras preservadas | app/templates/core/_dialogo.html:122 |
| 873 | Selo | FECHAR | Lacuna de teste, sem erro demonstrado | app/templates/core/_dialogo.html:159 |
| 750 | Reabertura | JA FAZ | Exige assinatura autorizada | app/chamados/models.py:1497 |
| 750 | Cópias | FECHAR | Sobras presentes, dano não comprovado | app/chamados/models.py:1110; app/chamados/services/adesao.py:94 |

**Pedido do construtor:** nenhuma entrada passou pelas condições de abertura independente. O148 permanece registrado conjuntamente, aguardando palavra. CLAUDE.md:259-283; app/docs/CORTES.md:982.

_3446 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
