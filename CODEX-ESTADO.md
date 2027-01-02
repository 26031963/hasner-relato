# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 07:06** · publicado em **02/01/2027 07:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 07:06 · sessao f95b24cb4b87 · ENTRADA-LOTE89-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3074

O erro de autoria na remarcação de férias permanece, mas já tem saída pela lista ao DP. Nenhuma entrada demonstrou condições para abrir obra independente. `app/docs/BACKLOG.md:3074`, `CLAUDE.md:261-283`.

**Base da leitura:** a linha 2653 do anexo passou para 2648. O arquivo `x_1_linhas.md` e os logs citados não estão disponíveis na cópia [nao verificado]. Usei o anexo recebido e os registros versionados. [nao verificado]

**Sondas comuns:** nas consultas abaixo, `S(P)` conta, para cada competência, `len(P)` pares distintos `(colaborador_id,data)` e `len({c for c,d in P})` pessoas distintas. A competência é determinada pelo fim de `janela_atual(d,colaborador.empresa)`, para 12/2026 e 01/2027. Janeiro é medido até 02/01. Campos e juiz em `app/colaboradores/models.py:46,285`, `app/ponto/janelas.py:66-75`. Resultados atuais [nao medido], inclusive a prova de falsos positivos e negativos exigida por `CLAUDE.md:263-269`.

### Leitura das dez linhas

**2012 — V-FASE-FILA-FIO-ADMIN-SEM-PORTA.** JA FAZ. Fechada em 17/12. C10 oferece o Plano de Folgas do vínculo daquele dia mesmo antes do piso. O vigia lê o dono publicado pela lista. Caso de teste 17/10/2026, 07:00–19:00, hoje aparece a porta que faltava. `app/escala/services/cadastro_realidade.py:1176-1183`, `app/chamados/services/vigia_fio.py:204-210`, `app/escala/tests/test_o261_v_fase_na_lista.py:210-245`.
B. Por empresa e competência, chamar `lista(empresas=[e.pk],hoje=h,agora=instante)` com `h=min(fim_da_competencia,hoje)`. `S({(v['colab_id'],date.fromisoformat(x['data'][:10])) for _,ls in dados['postos'] for v in ls for x in v['assinaturas'] if x['codigo']=='C10' and not x['aplicavel'] and x['dono_do_dia']=='CADASTRO' and not x.get('url_folga')})`. A lista tem horizonte próprio, portanto o passado integral [nao verificado]. Cruza CENTRAL-F5 e PIRÂMIDE. Teto 0. `app/escala/services/cadastro_realidade.py:475-488,918-921,1212-1214`.

**2105 — LASTRO-PARTE-2.** JA FAZ. Fechada 24/11, 09:14. O evento fecha pelo marco e o cron somente vigia. Medida de 05/11, 11:3x: zero escapes, cinco retidos, 31 notas, 28 no laço #29292. Casos #35623/#33126/#36045, dias e horas [nao verificado]. `app/docs/BACKLOG.md:2105`, `app/ponto/services/lastro.py:448-524`, `app/config/crons.py:806-807`. L-060/L-061, `app/docs/LEIS.md:96-97`.
B. `r=lastro.julgar(); S({(ch.colaborador_id,d) for ch,marca,d in lastro.com_lastro_sem_evento(r)})`. Contar retidos separadamente com `r['retido_pelo_fechamento']`. Mede sobreviventes atuais da fila. Histórico dos já encerrados [nao verificado]. Cruza PIRÂMIDE em `app/chamados/reconciliador.py:1799-1803`. Teto 0.

**2106 — LASTRO-PARTE-2-FILA-OPUS.** Pouso parcial em 17/12, 22:24. A situação atual de cada achado segue abaixo. `app/docs/BACKLOG.md:2106`, `app/docs/RELATO.md:16359`.

- Hora: FECHAR. `or hora` permanece, mas 00:00 é texto não vazio. A suspeita de col194 foi descartada em 06/11. Nenhum erro demonstrado. `app/ponto/services/lastro.py:398`, `app/escala/utils.py:327`, `app/docs/BACKLOG.md:2107`.
- Isenção: FECHAR. A contagem do cartório diverge do status, mas o juiz devolve absolvição antes de usar essa contagem. Dano [nao medido]. `app/ponto/services/cartorio.py:1700-1703`, `app/ponto/services/status_dia.py:184-191`, `app/ponto/supra_juiz.py:271-274`.
- Leitores da lâmpada: JA FAZ. Isenção às 07:00, `bateu=False`, `acendeu_por=isencao`, `marcou_as=None`. Medida de 17/12, 07:55, 1.268 dias de 234 pessoas. `app/ponto/services/lastro.py:401-405`, `app/ponto/services/dia_do_colab.py:42`, `app/ponto/services/diagnostico_escala.py:162`, `app/docs/RELATO.md:15341`.
- `batida_ausente`: JA FAZ. O signal de nascimento emite evento quando há lastro. Absorvida pela C20-FIO-MUDO em 17/12. Teste das duas portas com marco 07:00 e ata estável. `app/chamados/signals.py:206-234`, `app/ponto/tests/test_o_outbox_celula.py:410-451`, `app/docs/BACKLOG.md:2305`.
- Comentários e docstring: FECHAR. A referência antiga deslocou-se. Sem alteração de comportamento demonstrada. `app/ponto/services/lastro.py:401-405`, `app/ponto/signals.py:190-199`.
- F1–F6, V7/D1: identidade de cada achado nos laudos [nao verificado]. Sem dano demonstrado, fechar a entrada independente. `app/docs/RELATO.md:16345-16359`, `CLAUDE.md:258-275`.
B. `S({(c.colaborador_id,c.data) for c in CelulaDia.objects.all() for l in (c.ata or {}).get('lampadas',[]) if (l.get('isencao') or l.get('dispensada')) and leitura_da_lampada(l)['bateu']})`. Para hora, sondar lâmpada acesa sem `luz`, isenção ou dispensa. Para evento, repetir sonda 2105 filtrando `ch.modulo_origem=='batida_ausente'`. Campo `ata` e chave do dia em `app/escala/models.py:1975-1982,2070`. A ausência histórica do evento não prova omissão, pois há descarte de processados. `app/chamados/reconciliador.py:1740`.
Cruza AEJ-GERADOR e PIRÂMIDE, especialmente `chamados/models.py`, `ponto/supra_juiz.py` e `chamados/reconciliador.py`. Teto 0. Achado estrutural novo fica registrado conforme CONGELA-O-20, vigente desde 11/11, até corte ou prova numérica de quebra de contrato ou fio morto. `app/docs/CORTES.md:877`.

**2108 — PEP-REENTRADA.** JA FAZ. No ar 06/11, 11:4x, suíte histórica 13.816 OK. O materializador mantém sinal de voo no atomic, carimba uma vez e a emissão respeita o sinal. Teste de 26/05/2026, 07:00, matrícula fictícia 86431, um carimbo de declaração. `app/docs/BACKLOG.md:2108`, `app/chamados/services/materializacao.py:2120-2130,2256,2314`, `app/chamados/services/disputa_emissao.py:2338-2343,2459-2463`, `app/chamados/tests/test_pep_reentrada.py:107-159`.
B. `S({(p.colaborador_id,p.data_evento) for p,classe,_ in classificar() if classe!='com_registro' and p.materializada_em is not None})`. É sonda do passivo suspeito, pois a reentrada transitória não é recuperável do estado final. `app/chamados/services/vigia_carimbo.py:82-127`, `app/chamados/models.py:3030-3073,4345-4352`. Cruza PIRÂMIDE e materialização. Teto 0. Fila posterior fechada em 11/12. `app/docs/BACKLOG.md:2109`.

**2110 — OTIMIZA-3-LOADER.** ESPERA PALAVRA. Encerrada sem pouso em 07/11, 11:2x. O caminho dinâmico ainda existe. A reprovação 2/2 registrou falso zero para `find_spec` e `import_module` via argumento. Medida por sítios de código, sem pessoas ou dias mensuráveis. `bin/gerar_estado.py:141-146`, `app/core/espelho_verdade.py:200-229`, `app/docs/BACKLOG.md:2110`. Consulta de produção não aplicável. Teto de duas voltas consumido. Reabre somente por corte, sem data estipulada. Literal em `app/docs/PROMPTS.md:1893` e `app/docs/RELATO-ARQUIVO.md:47422`. Registro específico no CORTES.md [nao verificado].
**Pergunta ao Ronald:** autoriza reabrir OTIMIZA-3-LOADER após o encerramento das duas voltas?

**2139 — C20-O169.** JA FAZ. Fechada 05/11. L-125, cluster conserva assinatura mesmo depois de 15 dias. Fecha quando perde o lastro próprio. Data, hora e número do chamado real [nao verificado]. Em 17/12 havia quatro vivos e zero sem fato. `app/docs/LEIS.md:148`, `app/ponto/services/cluster_espurio.py:15-79`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74-85`, `app/docs/BACKLOG.md:2141`.
B. `S({(c.colaborador_id,dia_do_fato(c,fortes=True)) for c in ChamadoColaborador.objects.filter(pk__in=contador_cluster_encerrado_sem_lastro()['pks'])})`. `app/ponto/services/cluster_espurio.py:90-149`, `app/chamados/models.py:59-78`, `app/chamados/juizes.py:92`. Cruza PIRÂMIDE. Teto 0.

**2144 — F-346.** Remarcar já passa pelo escritor único e limpa as ausências pela origem. No ar 05/11, 23:4x. Col168, 20/10, agendamento 109, ficou para lista do admin. Hora [nao verificado]. `app/docs/BACKLOG.md:2144`, `app/ferias/services.py:711-763`, `app/ponto/services/ausencia.py:1735-1754`.

- Corrida: mesmo agendamento protegido por trava. Entre períodos, zero sobreposições em 109 pessoas medidas. FECHAR o restante. `app/ferias/services.py:636-659`, `app/docs/RELATO.md:7036`.
- Órfãs: contador existe. Em 13/12, 54 pessoas/59 dias sem origem válida e duas pessoas/cinco dias sem ausência aprovada. LISTA AO DP. `app/ferias/services.py:135-165`, `app/docs/BACKLOG.md:767`.
- Veto 500: JA FAZ. A porta devolve erro de negócio. `app/ferias/views.py:749-752`.
- Autoria: ainda erra. Remarca em nome de quem agendou quando o correto é quem remarcou. 33 registros, fechamento como obra em 26/12, 15:53. Dias, horários e agendamentos individuais [nao verificado]. LISTA AO DP. Reabre por medida superior a dez pessoas. `app/docs/BACKLOG.md:3074`, `app/ponto/services/ausencia.py:1669-1675`.
- Relógio, confirmação herdada e selo AST parcial: FECHAR. A remarcação recebe o dia da borda. Preservar confirmação é deliberado no escritor. Dano atual dos três achados [nao medido]. `app/ferias/services.py:719-748`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118,203-229`.
B. `r=ferias_espelho_x_agendamento(); S(set(Ausencia.objects.filter(pk__in=r['ferias_ausencia_sem_agendamento']).values_list('colaborador_id','data'))); M=dict(AgendamentoFerias.objects.values_list('pk','periodo_aquisitivo__colaborador_id')); S({(M[g],d) for g,d in r['ferias_dia_sem_ausencia']})`. Para sobreposição, buscar `AgendamentoFerias.objects.filter(status__in=STATUS_QUE_ESPELHAM).values_list('periodo_aquisitivo__colaborador_id','data_inicio','data_fim','pk')` e contar a interseção de datas de pares distintos da mesma pessoa. `app/ferias/models.py:311-330`, `app/ponto/models.py:774-827`.
B. Autoria, candidatos: `_com_agendamento(LogAuditoria.objects.all()).filter(agendamento__isnull=False,do_agendamento=False)` e cruzar agendamento com colaborador e dia registrado. O autor real ausente da trilha é irrecuperável por essa consulta. `app/core/atos_de_gestao.py:559-574`, `app/core/models.py:359-371`. Histórico de 500 e relógio [nao verificado].
Cruza PIRÂMIDE (`ferias/models.py` e `ponto/precedencia.py`), GESTÃO-DE-CAMPO no painel de atos. Corte da volta do painel vedou alterar a escrita de férias, `app/docs/CORTES.md:1991-1995`. Teto 0. Gravar retroativamente dinheiro exportado exigiria !.

**2148 — LEI-H12H06-B-A.** Complemento JA FAZ. Atestado de 720 minutos é dia inteiro, crédito parcial zero. O teste de 07/10/2026, jornada 08:00–17:00, conserva o DSR. O limite de parcial é 479 minutos. `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:7-17,147-175`, `app/ponto/turnos.py:2807-2825`, `app/ponto/services/fechamento.py:941-953`.
Apply comp11 FECHAR. Em 06/11, 20:01:02, 28 aplicadas, duas rejeitadas após dry, segunda rodada zero. Col444 em 24/10, falta #5198, passou de 720 a 420 minutos. Horário do dia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48636-48645`.
Comp08 LISTA AO DP. Faixa DSR autorizada 07/08/10/11 = 0/7/12/3. Pauta08 pousou, com seis entregues e uma não entregue. A execução da pauta ficou suspensa pelas três diferenças de previsto. Entrega posterior [nao verificado]. `app/docs/BACKLOG.md:2148-2149`, `app/docs/RELATO-ARQUIVO.md:47585-47587,59814`.
B. Para cada `c` em `universo_da_competencia(m,a)`, obter `cobertura_ausencia_periodo(c,ini,fim,para='folha')`. Contar com `S` os pares cujo registro vencedor satisfaz `a.tipo in Ausencia.TIPOS_PAGOS and a.minutos>0 and not cobre_parte_do_dia(a)`. Essa é a classe do predicado antigo, já curado. Para falta legada, comparar `Ausencia.objects.filter(tipo='falta',status='aprovada')` com a soma de `minutos_previstos_do_dia` nos dias de cada registro. `app/ponto/models.py:691-723,781-799,909-929`, `app/ponto/turnos.py:3001-3086`, `app/escala/utils.py:2428`.
Cruza PIRÂMIDE (`turnos.py`, `fechamento.py`) e O280 (`calculador/pontualidade.py:34`). Teto 0. O ! antigo era específico da faixa autorizada. L-113/L-124 e nova alteração de exportada exigem !. `app/docs/LEIS.md:147,160-161`, `app/docs/PROMPTS.md:1896`, `CLAUDE.md:194-198`.

**2199 — GUARDA-10-B.** JA FAZ. Só a competência 09/2026 permanece na guarda. A 10 tinha zero exportações. Em 25/11, 21:04, foram recalculados 147 mensais, 144 coincidentes com o DIFF. A lista de 155 linhas foi registrada. `app/ponto/services/fechamento.py:39-67,1956-1967`, `app/docs/BACKLOG.md:2199`, `app/docs/RELATO.md:18243`.
B. Para cada competência, `g=empresas_com_competencia_guardada(m,a); S(set(DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa_id__in=g).values_list('colaborador_id','data')))`. Para lista externa, utilizar `competencias_ja_pagas(triplas,fontes=True)` e selecionar `paga_fora_do_sistema`. O número pago manualmente não é armazenado nesse cadastro. Consulta exata do DIFF contra pagamento externo [nao verificado]. `app/ponto/models.py:340-350`, `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:30-63`.
LISTA AO DP para diferenças externas. O aval manda usar o DIFF existente e não inventar o pago. Cruza PIRÂMIDE K6/K10 e fechamento. Teto 0, eventual toque na guarda ou gravado exportado exige !. `app/docs/PROMPTS.md:2967,2970`, `app/docs/CORTES.md:938,1020`, `app/docs/LEIS.md:161`.

**2653 (atual 2648) — E4B-SCA-25.** JA FAZ. Pousada 06/12, 15:50. Caso histórico col246, 01/11, 25 colab-dia medidos em 13/11, horários [nao verificado]. Teste #36424: 10:04, 15:04, 16:06, 22:08, chamado em análise passa a resolvido pelo sistema, uma nota mesmo com replay. `app/docs/RELATO.md:7370`, `app/ponto/tests/test_o_outbox_celula.py:808-934`.
Contrato CSF, helper das folgas e pedido durável de recálculo estão pousados. O juiz lê lavra, marco, relógio e conversa. Regen registra pedido e baixa ou veto explícito. `app/ponto/supra_juiz.py:679-716,808-819`, `app/ponto/portas/celula.py:1751-1792`, `app/chamados/reconciliador.py:1690-1770,1775-1850`.
B. `S(set(CelulaDia.objects.filter(chamados__in=qs_na_fila(agora=agora).filter(modulo_origem__in=FURO_MODULES),veredito='cobranca_indevida').values_list('colaborador_id','data')))`. Conferir também chamados sem FK de célula pelo juiz `dia_do_fato`. Sonda de regen: `S(set(EventoCelula.objects.filter(pedido_recalculo__isnull=False,recalculado_em__isnull=True).values_list('colaborador_id','data')))`, contando pedidos pendentes por competência. `app/chamados/services/painel.py:162,191`, `app/chamados/models.py:65-67`, `app/escala/models.py:2065-2069,2158-2166`. Sonda A2 original [nao verificado].
Cruza PIRÂMIDE (`core/juizes.py:320`, `ponto/turnos.py`, `fechamento.py`) e AEJ. Teto 0. O contrato foi liberado e pousado, inclusive a vedação de trava geral de empresa. Nova intervenção em escala, vínculo ou exportada exige !. `app/docs/CORTES.md:879-880`, `app/docs/PROMPTS.md:3549,3574,3591`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2012 | C10 | JA FAZ | Porta alcançável pelo vínculo do dia | `app/escala/services/cadastro_realidade.py:1176` |
| 2105 | Fecho pelo marco | JA FAZ | Evento fecha e cron vigia | `app/ponto/services/lastro.py:448` |
| 2106 | Hora | FECHAR | Nenhum escritor produz o defeito | `app/docs/BACKLOG.md:2107` |
| 2106 | Isenção | FECHAR | Juiz absolve antes da contagem | `app/ponto/supra_juiz.py:271` |
| 2106 | Leitores | JA FAZ | Leem a lâmpada comum | `app/ponto/services/lastro.py:401` |
| 2106 | Evento | JA FAZ | Signal específico na abertura | `app/chamados/signals.py:218` |
| 2106 | Comentários e docstring | FECHAR | Dano sem prova | `app/ponto/signals.py:190` |
| 2106 | F1–F6, V7/D1 | FECHAR | Laudos indisponíveis, dano sem prova | `app/docs/BACKLOG.md:2106` |
| 2108 | Reentrada | JA FAZ | Materializador carimba uma vez | `app/chamados/services/materializacao.py:2314` |
| 2110 | 1a/1b | ESPERA PALAVRA | Reprovação consumiu teto | `app/docs/BACKLOG.md:2110` |
| 2110 | 1c/3/4 | ESPERA PALAVRA | Reabertura depende de Ronald | `app/docs/RELATO-ARQUIVO.md:47422` |
| 2139 | Idade do cluster | JA FAZ | Lastro decide o fecho | `app/ponto/services/cluster_espurio.py:55` |
| 2144 | Remarcar | JA FAZ | Escritor único limpa a origem | `app/ferias/services.py:758` |
| 2144 | Corrida | FECHAR | Trava existente, residual sem caso provado | `app/docs/RELATO.md:7036` |
| 2144 | Órfãs | LISTA AO DP | Contador e passivo identificáveis | `app/ferias/services.py:135` |
| 2144 | Veto 500 | JA FAZ | Validação devolvida à porta | `app/ferias/views.py:749` |
| 2144 | Autoria | LISTA AO DP | 33 registros, obra fechada | `app/docs/BACKLOG.md:3074` |
| 2144 | Relógio | FECHAR | Dia fornecido pela borda | `app/ferias/services.py:719` |
| 2144 | Confirmação | FECHAR | Preservação deliberada | `app/ferias/services.py:743` |
| 2144 | Selo AST | FECHAR | Dano sem prova | `app/ferias/test_remarcar_limpa_janela_f346.py:203` |
| 2148 | Complemento | JA FAZ | Leitores perguntam ao juiz parcial | `app/ponto/services/fechamento.py:941` |
| 2148 | Apply comp11 | FECHAR | Aplicação e segunda rodada concluídas | `app/docs/RELATO-ARQUIVO.md:48636` |
| 2148 | Pauta comp08 | LISTA AO DP | Porta existe, conciliação pendente | `app/docs/BACKLOG.md:2149` |
| 2199 | Guarda comp10 | JA FAZ | Guarda retirada e mensal recalculado | `app/ponto/services/fechamento.py:39` |
| 2199 | Pago fora | LISTA AO DP | DIFF existente, pagamento externo desconhecido | `app/docs/PROMPTS.md:2970` |
| 2653 | SC-A e contrato CSF | JA FAZ | Juiz encerra cobrança indevida | `app/ponto/supra_juiz.py:679` |
| 2653 | NameError | JA FAZ | Helper presente na porta | `app/ponto/portas/celula.py:1774` |
| 2653 | Regen | JA FAZ | Pedido explícito com baixa ou veto | `app/chamados/reconciliador.py:1744` |

**Nenhuma obra abre para o construtor.** As curas comprovadas já pousaram, os passivos identificados têm saída existente e a OTIMIZA-3 depende da palavra do Ronald. `CLAUDE.md:258-283`, `app/docs/BACKLOG.md:2110,3074`.

## 02/01 07:04 · sessao ca91716a854f · - · - · origem=Ronald (tmux)

- **3129 — JA FAZ.** A edição com marca antiga recebe recusa e preserva 13:15, conforme teste escrito para 23/12/2026. Caminho `app/escala/views_wizard.py:104,134-141` → `app/escala/services/cadastro_tipo.py:370-405`. Pouso 27/12 15:30, `app/docs/BACKLOG.md:3124`. Impacto real [nao medido]. A recusa não deixa trilha persistida.
- **3136 — JA FAZ.** Baixa quando só conversa segura e decisão reemite. Teste de 03/12 23h e 04/12 15h em `app/chamados/tests/test_evento_preso_pela_conversa.py:13-45`. Pendente caiu de 699 para 162 em 28/12, `app/docs/BACKLOG.md:3130`.
- **3136 — vigia.** Ainda pode acusar impropriamente. `app/chamados/reconciliador.py:1604-1614` omite guarda de conversa lida em `:1298-1307`. Impacto [nao medido]. FECHAR até caso medido; se houver, FATIA DE PIRAMIDE-DOS-JUIZES/PILHA-DA-BATIDA.
- **3136 — órfã.** LISTA AO DP existente, `app/escala/services/regeneracao.py:158-198`. 120 eventos de uma pessoa, 21 dias de idade em 28/12, `app/docs/BACKLOG.md:3130`.
- **3136 — teste combinado.** FECHAR. Testes isolados cobrem origem própria e destino cruzado, `app/chamados/tests/test_evento_preso_pela_conversa.py:111-151`. Dano da combinação [nao verificado].
- **3137 — JA FAZ.** Nota 24/12 07:00 hoje lida 07:00, antes 12:07. `app/chamados/services/declaracao_texto.py:30-41,166-173,680-683`. 283 notas/133 pessoas, quatro ofertas/três chamados e duas batidas erradas, zero oferta viva errada após pouso de 28/12, `app/docs/BACKLOG.md:3131`.
- **3137 — duas batidas erradas.** LISTA AO DP. Saída 12:08 indevida, entrada declarada 08:00, IDs 188125/188126. Porta existente `app/ponto/views.py:3545-3554`; eventual competência exportada exige `!` conforme `CLAUDE.md:194-196`.
- **3137 — Unicode.** FECHAR, 0/21.808 mensagens em 28/12 (`app/docs/BACKLOG.md:3131`). Exemplo sintético 24/12, `٠٧:٠٠` pode ser interpretado 12:07; `app/chamados/services/declaracao_texto.py:30-41,168-173,330,460-466`, `app/chamados/services/disputa_emissao.py:1616-1634`. Corte `app/docs/CORTES.md:3278`.
- **3137 — duas saídas.** LISTA AO DP. Cinco de 77 ofertas de 28/12, duas abertas de agosto em competência entregue 09/2026, `app/docs/BACKLOG.md:3131`. Ainda escolhe pela distância entre marcos do mesmo tipo e dia, `app/chamados/services/declaracao_texto.py:155-164,680-696`. Caso real dezembro/janeiro [nao verificado].

Sondas exatas, modelos conferidos e referências enviadas ao agente principal. Nenhuma consulta executada contra produção.

## 02/01 07:04 · sessao cb8f3af30898 · - · - · origem=Ronald (tmux)

- **2548 — OBRA, 1 volta.** O50 fechada pelo corte de 23/12, `app/docs/CORTES.md:1612–1617`. Ambas as âncoras continuam quebradas em `app/chamados/tests/e4b_c7_mutantes.py:42,231–256`. A execução lança ValueError antes de verificar o mutante, `:347–370`. Dano comprovado na bateria, sem incidência de produto mensurável.
- **2835 — FATIA DE SOMBRA-CARIMBO-MENTE.** A dona já inclui múltiplos relógios e aguarda SONDA-SEM-GRANT, `app/docs/BACKLOG.md:2829`. Defeito persiste em `bin/sombra.sh:83,199,427,573` e `app/core/sombra_cobertura.py:32–45`. Incidência [nao medido]. Teto proposto de 1 volta.
- **2916 — relógios dos dois helpers: FECHAR.** Permanecem os defaults independentes, `app/ponto/management/commands/tripwire_celulas.py:85,249,362,380,391`. Incidência [nao medido].
- **2916 — vigia: ESPERA PALAVRA.** Duplicado em `app/docs/BACKLOG.md:2899`. Vigia consulta data civil, `app/ponto/services/vigia_pareador_celula.py:111–115`, embora o produtor atribua sobras tanto por turno quanto por data civil, `app/escala/utils.py:1929,1986–2012`. A dívida da sobra da DIA permanece congelada pelo corte `app/docs/CORTES.md:3750`. Libera medir e corrigir o vigia junto à dívida da sobra na grade?

Consultas, exemplos e contrato do construtor enviados ao agente principal.

## 02/01 07:04 · sessao 76be2c8404f3 · - · - · origem=Ronald (tmux)

**3121 → BACKLOG.md:3116.** Os itens 5 e 18 já têm cura no código. O item 19 aparece como cura ainda destinada ao c78 no anexo, mas a cópia conserva o caminho anterior. Os demais não justificam obra independente pela ENTRADA-DE-OBRA, CLAUDE.md:255-283.

**3123 → BACKLOG.md:3118.** Os dois testes pedidos no item 2 já existem. O código órfão do item 1 permanece em `_drawer_generico.html:139-146`, sujeito à L-111. Os itens 3 e 4 continuam presentes sem dano demonstrado. `app/core/tests/test_modelo_da_casa.py:132-157`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:229-300`, `app/docs/LEIS.md:139`.

As classificações individuais, referências, medidas e consultas de exposição foram entregues ao agente principal. Nenhuma suíte executada e nenhum arquivo alterado. [nao verificado]

## 02/01 07:04 · sessao f3568745361f · - · - · origem=Ronald (tmux)

- 2012 — **JA FAZ**. Porta do Plano de Folgas do vínculo do dia confirmada em `app/escala/services/cadastro_realidade.py:1176-1183`, com teste em `app/escala/tests/test_o261_v_fase_na_lista.py:210-245`.
- 2105 — **JA FAZ**. Fecho pelo evento, cron exclusivamente vigia. `app/ponto/services/lastro.py:448-524`, `app/config/crons.py:806-807`.
- 2106 — **JA FAZ** para leitores e nascimento de `batida_ausente`. O receiver explícito em `app/chamados/signals.py:218-234` cobre essa emissão, com teste em `app/ponto/tests/test_o_outbox_celula.py:410-451`. **FECHAR** o fallback de hora, a diferença de contagem da isenção sem dano demonstrado e os comentários. Laudos F1–F6/V7/D1 indisponíveis [nao verificado]. `app/docs/BACKLOG.md:2106-2107`, `app/docs/RELATO.md:16345-16359`.
- 2108 — **JA FAZ**. ContextVar no atomic, guarda dos dois laços e do fecho, materializador como escritor único. `app/chamados/services/materializacao.py:2120-2130`, `:2256`, `:2314`; `app/chamados/services/disputa_emissao.py:2338-2343`, `:2418-2419`, `:2459-2463`.

Nenhuma obra independente recomendada. As sondas exatas e suas limitações foram encaminhadas ao agente principal. Medidas atuais de produção [nao medido]. Nenhuma escrita ou suíte executada. [nao verificado]

## 02/01 07:04 · sessao 3a87c8344baf · - · - · origem=Ronald (tmux)

- **3104 (BACKLOG atual:3099)**: botões, cobrança única, Mais, trilha, porta da Folha, quadro Equipe e retirada visual do Raio-X já implementados. Permanecem guardados a decisão GPS individual, limpeza das rotas/botões, ampliação da permissão da Resolver, histórico de sete dias e melhorias de HE. Cortes CORTES.md:2585–2593, 3905–3920, 4055, 4085, 4873–4884.
- **3105 (BACKLOG atual:3100)**: itens 4–9 absorvidos pela lista em 27/12, confirmados pelo código. Item 1 já usa leitura curta para listar HE. Itens 2–3 pertencem à velocidade da CENTRAL-DE-ACAO-LISTA-F4 e dependem de nova medida. CORTES.md:2309–2311, 2738, 3801.
- Nenhuma obra independente abre pelas duas linhas. Evidências detalhadas, consultas propostas e perguntas de autorização encaminhadas ao agente principal. Produção atual [nao verificado].

## 02/01 07:04 · sessao 004530f0a705 · - · - · origem=Ronald (tmux)

- **3107** — Desligar, prévia, TXT e troca no menu já pousaram. Aviso trabalhado/indenizado, prazo, conferência anterior e fechar/reabrir mês seguem registrados e dependem de nova palavra. `app/docs/CORTES.md:2147,3093,3804`; `app/docs/BACKLOG.md:1546,3104,3132`; `app/folha/views_rescisao.py:197`.
- **3108, itens 1–3** — JA FAZ, respectivamente PDF com vocabulário da Folha, filtro Dias removível e barra responsiva. `app/folha/views_retrato.py:446`; `app/templates/folha/_gestao_barra.html:8`; `app/folha/tests/test_smoke_gestao_folha.py:1127`.
- **3113** — ESPERA PALAVRA. O endereço antigo preserva a casca, mas liberar administração no celular continua registrado sem data de liberação. `app/core/views_supervisao_campo.py:95`; `app/docs/CORTES.md:2168,4008`.
- **3114** — JA FAZ 1, 3, 5, 7, 8, 11 e 12 quanto aos fluxos originais. FECHAR 2, 4, 6, 9, 10 e 13 por ausência de dano demonstrado. Evidências individuais e consultas foram enviadas à coordenação.
- Exposição registrada de 581 pessoas na Folha, 25/12 18:41, e 553 pessoas em 216 postos, 25/12 19:28, ambas sem minutos alterados. `app/docs/CORTES.md:2139,2157`. Erros individuais em produção, horário e quantidade [nao verificado]. Nenhuma obra independente demonstrada.

## 02/01 07:03 · sessao 1049ba3ebeeb · - · - · origem=Ronald (tmux)

2413 — **ESPERA PALAVRA**. Os dois eventos existem, mas ainda há caminhos condicionais sem emissão ou sinal. A restrição de construção permanece registrada; sua liberação não foi localizada. `app/docs/BACKLOG.md:2412`, `app/ponto/nucleo.py:64`, `app/chamados/signals.py:386`.

2636 — **ESPERA PALAVRA**. F0/F1 pertence à RAIZ-DA-DISPUTA. A eleição automática ainda diverge da regra da disputa encerrada mais recente. O construtor exige aval próprio após F5. `app/docs/CORTES.md:923`, `app/docs/CORTES.md:983`, `app/chamados/services/disputa_emissao.py:580`.

2820 — **JA FAZ**. A idade deixou de determinar o fechamento, o contador e o mutante existem, e o legado não trancado tem porta de reabertura. Eventual legado trancado continua condicionado à autorização `!`, com dano atual [nao verificado]. `app/ponto/services/cluster_espurio.py:55`, `app/ponto/services/cluster_espurio.py:90`, `app/ponto/services/cluster_espurio.py:229`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:222`.

Consultas propostas, exemplos e referências complementares entregues ao agente principal. Nenhuma consulta de produção foi executada.

## 02/01 07:03 · sessao 29495d14cc22 · - · - · origem=Ronald (tmux)

- **3140 — JA FAZ.** Absorvida por RETRATO-POR-EVENTO, no ar em 31/12 05:01. O consumidor refaz as linhas afetadas a cada cinco minutos e informa a duração. A conferência de produção está marcada para 03/01. [BACKLOG.md:2848] [consumir_eventos_celula.py:40] [lavrar_retrato_folha.py:72] [CORTES.md:4327]
- **3146.1 — ESPERA PALAVRA.** O sinal colorido permanece registrado sem autorização de construção. Ronald autoriza os cinco estados por pessoa agora? [CORTES.md:2186]
- **3146.2 — FECHAR.** O selo não reconhece chamadas pelo módulo. Dano em produção [nao verificado]. [test_pergunta_chegou_e_viu.py:492]
- **3146.3 — JA FAZ.** A pergunta de disputa fechada aparece no histórico da API e pode ser resolvida pelo admin sem reabertura. A chegada permanece registrada somente para pendentes. [api/views.py:2504] [api/views.py:2568] [vigia_fio.py:754]
- **3146.4 — FECHAR.** A corrida de exclusão pode criar registro órfão. Nenhum produtor conhecido pela linha do BACKLOG. [pergunta_no_aparelho.py:47] [models.py:5641] [BACKLOG.md:3140]
- **3146.5 — FECHAR.** A atualização concorrente permanece sem ordem explícita. Erros são registrados sem alterar a resposta. Incidência [nao medido]. [pergunta_no_aparelho.py:34] [pergunta_no_aparelho.py:55]

Sondas, cortes e referências detalhadas já encaminhados ao agente principal.

## 02/01 07:03 · sessao b5b196ca35c0 · - · - · origem=Ronald (tmux)

Linha 3606 do anexo corresponde a `app/docs/BACKLOG.md:3600` nesta cópia. As peças da Central pousaram em 31/12 e 01/01 (`BACKLOG.md:3125`).

| Item | Saída | Evidência |
|---|---|---|
| Arquivado contado como registro | FECHAR | Defeito acessível pelo filtro direto, sem caso medido. `painel.py:350,497,509`. A porta normal abre a gaveta (`painel_gestao.html:364-367`). |
| Pílula e lista em duas leituras | FECHAR | Corrida possível, sem dano medido. `painel.py:251,258,490-497`. Reabre como fatia da Central se medida. |
| Bytes dos contextos reais | FECHAR | Prova complementar na fila da dona. `test_central_filtro.py:16,57-59`. |
| Rolagem extra | FECHAR | Medição complementar. `test_central_filtro.py:128`. |
| Altura nas variações | FECHAR | Medição complementar. `test_central_filtro.py:121,135-139`. |

Exemplos sintéticos em 31/12, 12h, um chamado arquivado aparece como Registro 1 quando deveria ser Arquivado 1. Um encerramento às 12h00min01s entre leituras deixa pílula 1 e lista 0 até a atualização de 120s. Produção [nao verificado] (`painel.py:497,509`, `painel_gestao.html:324-325`). Demais itens, defeito visual [nao verificado].

Sondas de leitura propostas, sem executar:

```python
from chamados.models import ChamadoColaborador as Ch
from chamados.services.painel import montar_qs_filtrado, qs_vivos
from chamados.services.verbos import particionar_verbos
from chamados.catalogo.motor import COBRANCA, TERMINAIS
from django.db.models.functions import TruncDate

b = montar_qs_filtrado(leve=True).filter(status_local__in=COBRANCA)
p = particionar_verbos(qs_vivos(_base=b))['mapa']
q1 = Ch.objects.filter(pk__in=[i for i,v in p.items() if v=='arquivado'],
                       status_local__in=COBRANCA)
q2 = Ch.objects.filter(pk__in=[i for i,v in p.items() if v in ('validar','decidir','cobrar')],
                       status_local__in=TERMINAIS)
for q in (q1,q2):
    for a,m in ((2026,12),(2027,1)):
        s=q.filter(criado_em__year=a,criado_em__month=m).order_by()
        print(a,m,s.values('colaborador_id').distinct().count(),
              s.annotate(d=TruncDate('criado_em')).values('colaborador_id','d').distinct().count())
```

Campos conferidos em `chamados/models.py:52,67,82,105`. Juiz `services/verbos.py:30-62`, leitor sem escrita `services/raiox.py:138-142`. Conta candidatos atuais por data de criação e corrida observada na passada. Ocorrência histórica e exposição real [nao verificado]. As três lacunas de teste exigem renderização dos contextos reais e medição no navegador, sem contagem histórica por pessoa/dia comprovável.

Cruzamento com CENTRAL-DE-ACAO-LISTA-F5. Teto da peça 2 originalmente duas voltas, depois terceira exclusivamente de teste (`CORTES.md:4625,4915-4922`). Teste mais frouxo e prova complementar ficam na fila até 03/01 às 21h, sem abrir volta exclusiva (`CORTES.md:4936-4940`). Nenhum item exige alteração de motor, competência, vínculo, escala ou migration (`CORTES.md:4538-4539,4943`). Nenhuma obra independente abre (`CLAUDE.md:260-282`). [nao verificado]

## 02/01 07:03 · sessao 37aa08217659 · - · - · origem=Ronald (tmux)

- **2540 (quatro transições) JA FAZ.** A2 decide folga/feriado, cobertura e rejeição precedem, e o ícone lê o veredito `ponto/services/dia_decidido.py:400-432`, `ponto/services/espelho.py:317-347`. Remedição 19/11 10:3x: 928, 358, 38, 105 mudanças, 0 erros/56.362 dias. Exemplo sintético 25/12 00h, um dia feriado: Feriado = Feriado. Cruza PILULA e precedência/turnos. Zero voltas.
- **2774 (1,2,4) JA FAZ**, merge f14753762; API, PDF, SLA, manual têm testes de leitura da fonte `chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-172`. **(3) FECHAR**, alcance zero, localização [nao verificado]. **(5) JA FAZ**, 720 logins, zero usos registrados em 179; guarda atual `chamados/views.py:1614-1619`, registro da reabertura :1692. Zero voltas.
- **2775 (1) FECHAR**, fallback desconhecido ainda Encerrado `chamados/services/verbos.py:162-167`. Exemplo sintético 22/12 10h, estado inválido: Encerrado → estado desconhecido; [nao medido].
- **(2) FECHAR**, SLA diz “sem resposta há 26h” sem indicar DP, em caso sintético às 12h de 22/12, última resposta às 10h de 21/12; `chamados/services/sla.py:17-25`, `chamados/management/commands/alertar_chamados_sla.py:42-50`; aviso simples, [nao medido].
- **(3,6,7,8) FECHAR**, locais individuais [nao verificado]. Manual usa vocabulário `templates/core/manual.html:203-208,247-257`; texto cru residual “Este chamado está fechado” `templates/chamados/detalhe_local.html:392`; associação ao número [nao verificado].
- **(4) FATIA CENTRAL/supervisor se medida provar alcance**, entrada independente fecha hoje. Seletor oferece destino recusado `templates/chamados/detalhe_local.html:367-375`, `chamados/catalogo/motor.py:100-108,147-155`. Exemplo sintético 22/12 10h, chamado resolvido, gestor comum: oferta Reabrir → omitir destino recusado; [nao medido].
- **(5) JA FAZ**, 380 pessoas/3.687 chamados históricos, API `api/views.py:1119-1120,1148`, `chamados/services/fio.py:252-279`; pendente passa a “Falta a sua resposta”. Corte `docs/CORTES.md:1212` soltou opção b, aceita janela de uma leitura, teto 1 e opus, pousado 21/12.
- **(9) FECHAR**. Dois relógios persistem: `alertar_chamados_sla.py:25,29` e `chamados/services/painel.py:162,192-194`. Exemplo sintético, 31/12 23:59:59 → 01/01 00h, um silêncio vencendo entre leituras: entra na fila da segunda foto, deveria respeitar primeira. [nao medido].
- Sondas, por competência `ponto.janelas.janela_fechamento(m,a,c.empresa)` (21/11–20/12 e 21/12–20/01 no corte 21; truncar observação em 02/01), `ponto/janelas.py:22-33,49-70`. Agregar conjuntos distintos de colaboradores e pares colaborador/dia.
- C11: `espelho_do_colab(c,timezone.localdate(agora),ini,fim,agora=agora,periodo_exato=True)['dias']` (`espelho.py:1293-1329,1422-1425`), contar `(c.pk,d['data'])` quando `(d['classe_dia'] or {}).get('tipo') != (d['veredito_dia'] if d['veredito_dia'] in ('folga','feriado') else None)`.
- Chamados: `C=ChamadoColaborador`, data `c.celula.data if c.celula_id else timezone.localdate(c.criado_em)` (`chamados/models.py:51,65-83`, `escala/models.py:1978-1982`). Item 1: `C.objects.exclude(status_local__in=[k for k,_ in C.STATUS_CHOICES])`; item 4: `c.pode_transicionar(s,perfil='dp')[0]` falso para destino oferecido (model:134-140).
- SLA/reabertura: `FollowupChamado.objects.filter(autor_tipo='sistema',conteudo__startswith='⚠️ SLA estourado — sem resposta há')` ou `conteudo__startswith='[Reabertura do questionario - '`, agrupar chamado.colaborador_id e data de criado_em (`models.py:1892-1909`). Item 9: `C.objects.filter(status_local__in=COBRANCA,silenciado_ate__gt=t1,silenciado_ate__lte=t2)`.
- RF2.5: `foto={}; qs=chamados_visiveis_colab(c,hoje=H,fotografia=foto)`; por chamado, perguntas de `foto['perguntas_do_fio'].get(ch.pk,())`, contar `p.colaborador_id,p.data_evento` quando `pergunta_viva(p,hoje=H)` e `espera_o_texto_do_colaborador(p)` (`chamados/models.py:3038-3061`, `services/janela_colab.py:96-108`, `services/fio.py:252-279`). Mede classe exposta, divergência histórica [nao verificado].

Nenhuma obra independente abre. Todos os itens dispensam `!`; eventual correção de seletor cruza a Central/supervisor e integra a dona.

## 02/01 07:03 · sessao e53cc39c2479 · - · - · origem=Ronald (tmux)

2653 — E4B-SCA-25: **JA FAZ**, teto 0 voltas. Pousada em 06/12, 15:50, dd003c450, deploy OK (app/docs/RELATO.md:7370). A linha atual é app/docs/BACKLOG.md:2648.

Caso histórico: col246, 01/11, 25 colab-dia na classe em 13/11. Horário real [nao verificado]. O teste sintético reproduz chamado 36424, célula 136215, batidas 10:04, 15:04, 16:06, 22:08. O consumidor passa de `em_analise` para `resolvido/sistema`, sem duplicar nota no replay (app/ponto/tests/test_o_outbox_celula.py:808–934). Produção atual [nao medido].

Correção pelo consumidor e juiz CSF, incluindo guardas de lavra, marco, relógio, regeneração e conversa (app/chamados/reconciliador.py:1775–1850, app/ponto/supra_juiz.py:679–716,808–819). Regen deixa pedido explícito e baixa financeiramente ou registra veto (app/ponto/portas/celula.py:1751–1780, app/chamados/reconciliador.py:1744–1770). Cruza PIRÂMIDE (app/core/juizes.py:320), fechamento e vínculo; migration existente app/escala/migrations/0045_eventocelula_pedido_recalculo.py:7. Nenhuma construção nova indicada.

Cortes O168-JUIZ-CSF e O168-JUIZ-DO-VEREDITO vigentes (app/docs/CORTES.md:879–880). Contrato único substituiu desenho anterior em 05/12; PACOTE-0612 autorizou decisão técnica e vedou trava geral de empresa. Ronald soltou a árvore em 06/12 às 15:50 (app/docs/PROMPTS.md:3549,3574,3591). Espera palavra específica posterior [nao verificado].

Sonda estrita SC-A, leitura apenas: `CelulaDia.objects.filter(chamados__in=qs_na_fila(agora=a).filter(modulo_origem__in=FURO_MODULES),veredito='cobranca_indevida').select_related('colaborador__empresa').distinct()`. Para cada célula, `fim=janela_atual(c.data,c.colaborador.empresa)[1]`; acumular distintos `(colaborador_id,data)` por `(fim.year,fim.month)` nos dois períodos pedidos. Contar IDs e pares. Campos conferidos em app/chamados/models.py:65–67 e app/escala/models.py:1982,2069; fila app/chamados/services/painel.py:162,191; conceito de lâmpada acesa app/chamados/services/vigia_fio.py:318–368; janela app/ponto/janelas.py:72. Sonda A2 original [nao verificado].

## 02/01 07:03 · sessao d638a6e51bba · - · - · origem=Ronald (tmux)

**2110 — ESPERA PALAVRA.** Encerrada sem pouso em 07/11, teto de duas voltas consumido. A chamada dinâmica permanece em `bin/gerar_estado.py:141-146`. A reabertura depende do Ronald. Pergunta: autoriza reabrir OTIMIZA-3-LOADER? `app/docs/BACKLOG.md:2110`, `app/docs/PROMPTS.md:1893`, `app/docs/RELATO-ARQUIVO.md:47422`. Corte específico em CORTES.md [nao verificado].

**2139 — JA FAZ.** L-125 aplicada em `app/ponto/services/cluster_espurio.py:15-79`. Com 15 dias e assinatura presente, preserva o chamado. Sem assinatura medida, fecha. Testes em `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74-85`. Medida de 17/12: quatro vivos, nenhum sem fato medido. `app/docs/BACKLOG.md:2141`. Sonda pelo `contador_cluster_encerrado_sem_lastro()['pks']`, agrupando colaboradores e dias pelo juiz `dia_do_fato`. `app/ponto/services/cluster_espurio.py:90-149`, `app/chamados/juizes.py:92`.

**2144 — JA FAZ**, com pendências classificadas abaixo. Pousada em 05/11. A porta remarca pelo escritor único, com trava, limpeza pela origem e veto traduzido em erro. `app/docs/BACKLOG.md:2144`, `app/ferias/views.py:741-756`, `app/ferias/services.py:711-763`.

| Pendência 2144 | Saída | Prova |
|---|---|---|
| Concorrência no mesmo agendamento | JA FAZ | `app/ferias/services.py:636-659` |
| Concorrência entre períodos | FECHAR | Zero sobreposições em 109 pessoas. `app/docs/RELATO.md:7036` |
| Órfãs | LISTA AO DP | Contador existente, 54 pessoas/59 dias e 2 pessoas/5 dias em 13/12. `app/docs/BACKLOG.md:767` |
| Veto 500 | JA FAZ | `app/ferias/views.py:749-752` |
| Remarcação sem trilha | LISTA AO DP | 33 registros, fechada em 26/12. `app/docs/BACKLOG.md:3074` |
| Relógio misto | FECHAR | Remarcação recebe dia da borda. `app/ferias/services.py:719-747` |
| Confirmação herdada | FECHAR | Preservação deliberada. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118` |
| Selo AST | FECHAR | Selo parcial, dano [nao medido]. `app/ferias/test_remarcar_limpa_janela_f346.py:203-229` |

Sonda das órfãs validada pelo formato real de `ferias_espelho_x_agendamento()` em `app/ferias/services.py:135-165`. O primeiro resultado contém PKs de `Ausencia`; o segundo contém pares de PK de agendamento e data. Nenhuma das três entradas abre obra independente.

## 02/01 07:00 · sessao cbb34ca7f12e · IMPORT-TARDIO-PREMISSA-DO-TOPO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: seguir para pouso | onde: bin/import_tardio_contra_o_ar.py:208

**1. O bloqueio fechou nos dois sentidos.**

- Falso verde: o fecho conserva os imports internos do módulo velho, alcançando a tela que ele ainda pode carregar. `bin/import_tardio_contra_o_ar.py:208`.
- Falso vermelho: o corpo novo de um módulo já carregado fica fora do julgamento daquele servidor. `bin/import_tardio_contra_o_ar.py:213-216`.
- Os dois defeitos plantados foram rejeitados respectivamente pelos casos i e j. `x_3_defeitos.txt:4-5`.

**2. Cada servidor usa o corpo certo.**

- `b` fecha os imports de topo do commit no ar, separadamente por URL. `bin/import_tardio_contra_o_ar.py:206-207`.
- Em `t`, a união de dicionários dá precedência ao corpo velho dos módulos de `b`. Os demais recebem topo e corpo novos. A subtração de `b` deixa somente os módulos lidos tarde. `bin/import_tardio_contra_o_ar.py:208`.
- `boot` e `tarde` guardam os pares por servidor. O julgamento exige `m in t` naquele mesmo par. Um módulo pode, portanto, ter corpo velho na UI e novo no core. `bin/import_tardio_contra_o_ar.py:209-218`.

**3. Regressão em caso real.**

- Procurei nas portas de upload de foto e de disputa. Não encontrei resposta errada nova demonstrável. `app/api/views_core.py:842`, `app/api/views.py:869`, `app/chamados/views_disputa_admin.py:11`.
- Das 38 peças fornecidas, duas foram acusadas e 36 ficaram verdes. As duas acusações foram consideradas corretas no dado fornecido. `x_5_pecas.txt:1-38`.
- A equivalência da corrida sem argumento é compatível com o código e com a medição informada. `bin/import_tardio_contra_o_ar.py:231-246`. Comparação executada nesta cópia [nao verificado].

**4. Os casos novos do selo.**

- g: prova que o topo novo não altera o fecho da subida. `bin/tests/test_import_tardio_contra_o_ar.sh:73-74`.
- h: prova a recusa quando nenhum fecho de subida existe. `bin/tests/test_import_tardio_contra_o_ar.sh:79`.
- i: prova que a aresta interna velha continua alcançando a tela, mesmo apagada do disco novo. `bin/tests/test_import_tardio_contra_o_ar.sh:75-76`.
- j: prova que o import interno novo do módulo carregado não é julgado. `bin/tests/test_import_tardio_contra_o_ar.sh:77`.
- k: exercita tanto o caminho relativo até a tela quanto o import relativo que deve ser acusado. `bin/tests/test_import_tardio_contra_o_ar.sh:53,78`.

Os cinco defeitos correspondentes foram rejeitados, e ambas as curas passaram. `x_3_defeitos.txt:2-6,11-13`.

**5. Tetos e mensagem.**

- Instrumento: **90/90** linhas acrescentadas pelo diff fornecido. `x_1_diff.txt:13`.
- Selo: **36/45** linhas acrescentadas. `bin/tests/test_import_tardio_contra_o_ar.sh:44-79`.
- A comparação direta contra `f600735826` ficou [nao verificado]. A cópia não contém histórico Git.
- A mensagem descreve a mudança implementada. Os 48 verdes históricos continuam [nao verificado]. A acusação da peça 2 consta em `x_5_pecas.txt:2`.

**Fila — 1 item**

- Acrescentar um caso com o mesmo módulo tendo corpos internos diferentes nos dois servidores. O caso d prova a separação pelo topo, enquanto i e j provam a conservação do corpo velho. `bin/tests/test_import_tardio_contra_o_ar.sh:68-77`.

Limite da conferência: solicitei por engano uma janela de 149 linhas, cuja saída foi truncada. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 06:56 · sessao 06a61b607157 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: concluir a prova na pista | onde: app/chamados/tests/test_fila_por_causa.py:97

**1. Bloqueio fechado.** As quatro filhas herdam o relógio congelado. As duas classes independentes consultam apenas constantes. Nenhuma classe mantém leitura da hora real. (`app/chamados/tests/test_fila_por_causa.py:44-119,132,182,209,248`)

**2. Preparação preservada.** Nenhuma das quatro filhas sobrescreve `setUpTestData`, `setUpClass`, `setUp` ou `tearDown`. (`app/chamados/tests/test_fila_por_causa.py:132-326`)

**3. As provas mantêm seu sentido.**

- Partição exclusiva: o vínculo cobre os sete dias da semana desde 2020, inclusive as datas de 07 a 10/08/2026. (`app/chamados/tests/_vinculo_do_dia.py:15-26`, `app/chamados/tests/test_fila_por_causa.py:134-179`)
- Feriados: o nacional alcança, Curitiba fica de fora e Londrina alcança. A comparação continua sendo feita pelo município do vínculo. (`app/chamados/tests/test_fila_por_causa.py:182-206`, `app/core/feriados.py:57-67`)
- Toques: 10, 11 e 12/08 pertencem à mesma semana. 03/08 pertence à anterior. Permanecem as exigências de três chamados para um toque e dois chamados para dois toques. (`app/chamados/tests/test_fila_por_causa.py:221-241`, `app/chamados/services/fila_por_causa.py:312-318`)

**4. Mensagem correta.** Descreve a hora fixa na gaveta, o congelamento na base das quatro classes e a retirada da lista. (`app/core/tests/test_smoke_gaveta_do_posto.py:101`, `app/chamados/tests/test_fila_por_causa.py:97`, `app/core/tests/testes_sem_relogio.txt:78-79`)

Resultado da execução na pista [nao verificado].

## 02/01 06:53 · sessao d74c80f9d945 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: conferir freezegun e rodar na pista | onde: app/chamados/tests/test_fila_por_causa.py:97

- **J-1.** Decorador transferido para `_Base`, com uma linha adicionada e uma removida. Teto respeitado. (`app/chamados/tests/test_fila_por_causa.py:97,248`)
- **J-2.** O feriado usa `self.DIA`, os toques usam semanas derivadas dessa data e o lote usa datas fixas. Nenhum ajuste adicional necessário pela leitura. (`app/chamados/tests/test_fila_por_causa.py:186,225,235,249-250`)
- **J-3.** `FormaDaParticaoTest` e `GavetaDeSobraTest` consultam apenas constantes. (`app/chamados/tests/test_fila_por_causa.py:44-94`)

**RED por leitura:** na BASE, três subclasses herdavam a preparação com relógio real. O mutante é devolver o decorador à classe do lote, restaurando essa falha. (`app/chamados/tests/test_fila_por_causa.py:119,132,182,209,248`)

O freezegun está declarado em `app/requirements.txt:43`, mas não foi localizado no ambiente Python disponível. A implementação de `setUpClass` e `tearDownClass` permanece [nao verificado].

Diff entregue na cópia. Suíte e banco não executados. Sem commit. [nao verificado]

## 02/01 06:50 · sessao 5ec0a8562495 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: congelar o relógio da classe _Base | onde: app/chamados/tests/test_fila_por_causa.py:118

**1. Gaveta do posto — correta.**

- A classe congela em 02/01/2027 às 12h UTC. `hora(8)` corresponde a 23/12/2026 às 8h de Brasília. A ligação já está vigente no instante congelado. (`app/core/tests/test_smoke_gaveta_do_posto.py:91`, `app/chamados/tests/test_resolver.py:43`, `app/core/tests/test_painel_campo.py:34-40`).
- A conta é criada sem fim de vigência e continua habilitando Ana a receber o posto. (`app/colaboradores/tests/test_ligacao_conta.py:35-42`, `app/colaboradores/services/estrutura.py:441-444,465-484`).
- A prova mantém as duas portas, duas cascas, teclado, celular, leitor, identificação da supervisora e 30 avisos. Nenhum caso foi retirado. (`app/core/tests/test_smoke_gaveta_do_posto.py:63-85,121-134`).

**2. Selo — verde pela regra implementada.** [nao verificado]

- Varredura estática de 2.858 arquivos. Encontrei 422 nomes soltos e 422 na lista, com diferença vazia nos dois sentidos. (`app/core/tests/test_selo_teste_sem_relogio.py:24-74`).

**3. Retirada prematura — bloqueia.**

- O único nome retirado foi `test_fila_por_causa.py`. O selo aceita a retirada porque qualquer ocorrência de `freeze_time` dispensa o arquivo inteiro. (`app/core/tests/testes_sem_relogio.txt:77-79`, `app/core/tests/test_selo_teste_sem_relogio.py:28-35`).
- Entretanto, `_Base` ainda chama `timezone.localdate()` sem congelamento. Três classes herdam essa preparação. Somente `ParticaoEmLoteTest` está decorada com `freeze_time`. (`app/chamados/tests/test_fila_por_causa.py:97-118,131,181,208,247-248`).
- A retirada satisfaz o varredor, mas contraria a regra declarada da lista. (`app/core/tests/testes_sem_relogio.txt:1-3`).

**4. Mensagem do commit — fila 1.** [nao verificado]

- A afirmação de que a fila por causa parou de ler a hora real precisa ser corrigida. (`x_1_diff.txt:9`, `app/chamados/tests/test_fila_por_causa.py:118`).

Resultado da execução na pista [nao verificado]. Sem contá-lo como falta.

## 02/01 06:49 · sessao 4c1624c242a1 · IMPORT-TARDIO-PREMISSA-DO-TOPO · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code | onde: bin/import_tardio_contra_o_ar.py:208

**Cura entregue**

- J-1: o fecho usa os imports internos velhos dos módulos carregados. `bin/import_tardio_contra_o_ar.py:208`
- J-2: somente módulos lidos tarde são julgados. `bin/import_tardio_contra_o_ar.py:215`

**Execuções medidas**

| Verificação | Resultado | Tempo |
|---|---|---:|
| RED na base, caso i | rc 1 | 22,16 s |
| Selo inteiro após cura | rc 0 | 15,29 s |
| Bloco LIDO TARDE | 12/12, rc 0 | 0,67 s |
| Modo novo | Zero acusados, rc 0 | 9,46 s |
| Sem argumento | Saída idêntica pelo `cmp`, rc 0 | 5,56 s |

Referências: `bin/tests/test_import_tardio_contra_o_ar.sh:44`, `bin/import_tardio_contra_o_ar.py:285`.

**Medida com `COMMIT_NO_AR=f600735826`**

```text
IMPORT_TARDIO lidos_ao_subir=308+167 lidos_tarde=185+243 nomes_acusados=0
IMPORT_TARDIO no_ar=f6007358 imports_tardios=2851 acusados=0 defeitos_declarados=0/0
```

**Mutantes executados**

| Mutante | Caso que o rejeitou | rc |
|---|---|---:|
| Usar o corpo novo do módulo carregado | i, selo:76 | 1 |
| Julgar o corpo novo do módulo carregado | j, selo:77 | 1 |
| Ignorar imports relativos | k, selo:78 | 1 |
| Unificar os fechos dos servidores | d, selo:69 | 1 |

Selo: `bin/tests/test_import_tardio_contra_o_ar.sh`.

**Teto:** 90/90 linhas acrescentadas, 8 removidas contra `f600735826`.

Diff entregue exclusivamente em `bin/import_tardio_contra_o_ar.py:208`, sem commit.

Certificação pelo Code e opus final [nao verificado].

## 02/01 06:47 · sessao bb5118a2ef3d · ENTRADA-LOTE87-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1733

**Alcance.** As 16 linhas foram conferidas na cópia. O anexo estava no pedido. O hash, os logs originais e os resultados atuais de produção permanecem [nao verificado].

**Convenção das consultas B.** Para cada empresa, usar `a,b=janela_fechamento(m,y,empresa)`, com `(m,y)` igual a `(12,2026)` e `(1,2027)`. Contar pessoas distintas e pares distintos `(colaborador_id,data)`. Janeiro é parcial em 02/01. Todas as consultas abaixo são propostas de leitura, sem execução. `app/ponto/janelas.py:22,66`.

**Regra comum.** Abaixo de dez pessoas, sem dinheiro errado exportado, cabe lista ao DP. Cruzamento de autoridade vira fatia da dona. Motor v2 exige aval explícito. `CLAUDE.md:123,265-281`; `app/docs/LEIS.md:67,124`. Impacto atual das sondas abaixo: [nao medido].

### Conferência dos itens

**1658 — O184 (1 e 2).** Pousada em 25/10 pela CASA-ESCALA-E4. A função foi apagada. O contador vigente pergunta o previsto diário e exclui intermitentes. Em 04/10, 07:4x, eram 15 supostos cegos, oito intermitentes, cujo previsto zero era correto. Ambos os itens fechados, teto zero. `app/escala/utils.py:2324,2428`; `app/escala/services/previsto_cego.py:91,208`; `app/docs/BACKLOG.md:1658`.
B — Sonda do contador sobrevivente: para `Colaborador.objects.filter(situacao='ativo',isento_ponto=False,empresa__ativa=True)`, obter `bs=batidas_apuraveis(c,inicio_ts,fim_ts)` e `causa,ni=_causa_do_colab(c,a,b,list(c.escalas.select_related('tipo_escala')),lambda e:e.tipo_escala.tipo_ciclo=='intermitente')`. Com duas batidas ou mais, causa presente e sem exclusão intermitente, contar `(c.pk,timezone.localdate(x.timestamp))` em `bs`. `app/escala/services/previsto_cego.py:208-278`; `app/ponto/models.py:27-28`; `app/colaboradores/models.py:323`.

**1675 — O201.** Continua parcialmente vivo. Chamado e feriado ainda leem texto cru. Escala já remove comentários. Exemplo de instrumento: uma impressão citada somente na lápide mantém um pendente, quando deveria contar zero. Em 05/10 eram 268 pendentes, cinco somente na prosa, dois deles comentários legítimos e 30 fontes incompatíveis com o stripper. `app/chamados/tests/test_contract_juiz_chamado.py:39`; `app/ponto/tests/test_contract_juiz_feriado.py:39`; `app/escala/tests/test_contract_juiz_escala.py:217`; `app/docs/BACKLOG.md:1675`.
B — Censo das impressões de `core/juizes.py` pelos leitores contratuais. Pessoas e dias não são dimensão desse instrumento. Cruza PIRAMIDE, pouso separado pela L-105. Ordem de 08/10 condicionava a lateral ao pouso posterior à O211, `app/docs/PROMPTS.md:1086`; `app/docs/BACKLOG.md:694-696`; `app/docs/LEIS.md:133`. Corte nominal no CORTES [nao verificado]. **ESPERA PALAVRA:** autoriza corrigir a regra 2 preservando impressões legítimas em comentários e fontes não Python? Teto zero até resposta.

**1699 — O248.** Absorvida pela O258. Juiz existe, flip e supra leem dele. Caso sintético registrado: entrada 15/06 às 19h, observação 16/06 às 06h, turno ainda aberto. Predicado antigo respondia encerrado; atual responde aberto, corretamente. `app/docs/CORTES.md:750,754,758`; `app/ponto/turnos.py:2135-2226`; `app/ponto/services/flip_auto.py:284`; `app/ponto/supra_juiz.py:330`; `app/ponto/tests/test_juiz_dia_encerrado.py:38-56`.
B — `CelulaDia.objects.filter(data__range=(a,b),colaborador__empresa=empresa, trabalha=True)`; contar pares em que `dia_encerrado(cel.colaborador,cel.data,agora=T)!=(cel.data<timezone.localdate(T))`. Mede alcance da regra antiga. Cruza PIRAMIDE, teto zero. `app/escala/models.py:1978-1986`; `app/ponto/turnos.py:2135`.

**1715 — C7.** Fechada em 18/12. `DisputaSupervisao.pode_fechar` consulta o C6 e recusa resposta sem veredito. Em 21/10, o histórico registrava 13 regras em 20 sítios e 3.923 absolvições por relógio, em 413 pessoas. `app/docs/BACKLOG.md:1715`; `app/docs/CORTES.md:779`; `app/chamados/models.py:2154-2186`.
- (a) Desligamento chama a porta de fechamento. (b) Competência trancada usa porta própria, preservando a história da L-051. `app/colaboradores/services/desligamento.py:270`; `app/chamados/services/competencia_trancada.py:173,223`; `app/docs/LEIS.md:94`.
- (c) Idade deixou de absolver. Acervo inconsistente tem vigia para o admin. Caso sintético: pergunta de 01/12, 07h, ainda viva após 31 dias, responde fechamento recusado, como deve. `app/chamados/management/commands/arquivar_competencia_encerrada.py:61`; `app/chamados/services/vigia_fio.py:756-777`.
- (4) Escritor único possui portas declaradas e censo de escritores. `app/chamados/models.py:628-670`; `app/core/contratos_estruturais.py:526`. B comum — `PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),disputa__fechada_em__isnull=False,data_evento__range=(a,b),colaborador__empresa=empresa)`; contar pares para `pergunta_viva(p)==True`. `app/chamados/models.py:3037-3066`; `app/chamados/juizes.py:963`. Cruza PIRAMIDE e vigia do AEJ, teto zero.

**1733 — TURNO-ABERTO-UM-EMISSOR.** O corte de 25/10, 00:1x, suspendeu expressamente 1, 2, 5 e 6 para diagnóstico. Os cortes posteriores liberaram partes determinadas. `app/docs/PROMPTS.md:1435`; `app/docs/CORTES.md:790-793`.
- (1) e (2) Emissão ainda tem três portas e fechador próprio. Risco dedutível: dois turnos consecutivos, 01/12 e 02/12 às 07h, podem reutilizar chamado de outro dia pelo ramo de 24h. Ocorrência real [nao verificado]. **ESPERA PALAVRA:** autoriza unificar a emissão e o fechador restantes, preservando prazos e efeitos? `app/ponto/management/commands/processar_alertas_turno.py:324`; `app/ponto/management/commands/processar_alertas_avancados.py:105-148`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:118-155`.
- B(1,2) `ChamadoColaborador.objects.filter(modulo_origem__in=('turno_aberto','turno_aberto_24h'),status_local__in=VIVOS,colaborador__empresa=empresa)`; agrupar por `(ch.colaborador_id,dia_do_fato(ch))`, selecionar duplicidade e confrontar `turno_aberto_ha(ch.colaborador,dia,T)`. `app/chamados/models.py:53-68`; `app/chamados/juizes.py:92`; `app/ponto/turnos.py:3673`.
- (3) Fantasmas já consultam núcleo e premissa. B — chamados vivos de `MODULOS_FANTASMAS`, com dia de `dia_do_fato(ch,estruturado=True)` dentro da janela, `_tem_turno_aberto(ch.colaborador,dia)==False` e `avaliar(ch.modulo_origem,ch.subcategoria,fatos={FATO_TURNO_ABERTO:False})` retornando escopo verdadeiro e viva falsa. Medida atual [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:157-190,227-240`.
- (4) Órfã pela lâmpada pousada. Histórico de 469 entre 3.550 em 25/10. Consulta e prova na linha 1896 abaixo. `app/docs/BACKLOG.md:1733,1896`; `app/chamados/reconciliador.py:1372`.
- (5) Vínculo do dia e juízes de prazo já existem. B — mesma população de (1,2), comparar prazo efetivo por `turno_aberto_ha` e vínculo por `vinculo_do_dia_carregado(c,dia)`. `app/ponto/management/commands/processar_alertas_turno.py:100-128`; `app/ponto/turnos.py:3673-3727`; `app/docs/CORTES.md:791-793`.
- (6) Suspenso, anteriormente cancelado. B — censo dos leitores de `turno_aberto_24h` e população de (1,2). Dano [nao verificado]. **ESPERA PALAVRA:** autoriza retomar o item 6? `app/docs/PROMPTS.md:1434-1435`.
- (C) Selfie já tem juiz. Suspensão levantada em 27/10, 09:0x. Caso sintético APK com batida às 08h sem foto: às 08h59 não cobra, às 09h30 cobra. PWA cobra no ato. Histórico de 25/10, 03:4x, 12.484 com tsd e 13.146 sem. `app/docs/CORTES.md:790`; `app/ponto/registro_batida.py:94-122`; `app/docs/BACKLOG.md:1733`.
- B(C) `Batida.objects.filter(origem='app',retratada_em__isnull=True,timestamp__date__range=(a,b),colaborador__empresa=empresa)`; selecionar pelo juiz `selfie_ausente(origem=b.origem,canal=b.canal,tem_foto=bool(b.foto or FotoBatida.objects.filter(batida_id=b.pk).exists()),decorrido_min=(T-b.timestamp).total_seconds()/60)`. `app/ponto/models.py:27-81,1098`.
- Push: ainda imprime “Saida estimada”. Texto correto aprovado e dano [nao verificado]. B — população do nível de alerta correspondente em (1,2), entrega individual não demonstrada. FECHAR. Cruzamentos da linha 1733: PIRAMIDE em `turnos.py` e `chamados/juizes.py`, AEJ em `ponto/models.py`. Teto zero. `app/ponto/management/commands/processar_alertas_avancados.py:240-253`.

**1769 — O264.** Absorvida pela O277, com cura intermitente S6 pousada em 18/11. (1) Docstring correta e motor devolve feriado falso para intermitente. (2) Cura dos dois zeros cancelada pelo DP em 14/10, 21:4x. Os 23,74h de 12/10 não deviam dobrar; os 35,64h em três pessoas eram medida anterior. Caso de teste 21/04, 07–19h: 720 minutos trabalhados, zero HE100-feriado, correto. `app/docs/BACKLOG.md:1769,2567`; `app/docs/PROMPTS.md:1231`; `app/ponto/motor_calculo_v2.py:4061-4075,1087-1098`; `app/ponto/tests/test_s6_intermitente_feriado.py:119-151`.
B — `DiaPago.objects.filter(ano=y,mes=m,tipo='dia',versao='motor',horas_extras_100_feriado__gt=0)`; selecionar pelo vínculo vigente no dia, ciclo intermitente ou `e.intervalo_pago_na_parcela_sdf_do_dia(r.data)`. Contar pares e somar horas. Registro posterior encaminha resíduo cadastral ao DP, `app/docs/BACKLOG.md:1782`. Cruza O280 e motor novo, v2 exige `!`; teto zero. `app/ponto/models.py:341-358`; `app/escala/models.py:1511`; `app/docs/CORTES.md:4822-4824`.

**1770 — O265.** Encaixe parcialmente absorvido. Existe retrato gravado e consumidor que o refaz por eventos e fechamento. Exclusividade do gatilho dia encerrado [nao verificado]. Caso atual com dia, horário e diferença monetária [nao verificado]. O corte de 13/10 valia até exportação da 10; em 17/12 a FOLHA-ESTRATIFICA encerrou a defasagem e destinou resíduos às donas e ao DP. `app/folha/models.py:455`; `app/folha/management/commands/lavrar_retrato_folha.py:43-125`; `app/docs/CORTES.md:774,1045`; `app/docs/LEIS.md:115`.
B — Para `RetratoFolha.objects.filter(ano=y,mes=m)`, comparar `foto.linhas` com `montar_linhas(foto.empresa,m,y,agora=T)`, indexando por `colab`. Contar divergências de `status,motivo,datas`; dias pela diferença simétrica de `datas` quando disponíveis. Cruza PIRAMIDE e O280 pelo fechamento. Teto zero. `app/folha/retrato_folha.py:1436-1518`; `app/ponto/services/fechamento.py:494`.

**1851 — CONTROLE SEM PLANTIO.** Instrumento ainda não possui corrida sem plantio. Em 19/10, 08:2x, col518 teve zero plantio e hash mudou. O anexo registra 17 perdas de 333,70h e oito ganhos de 236,87h. A separação causal permanece [nao medido]. Há retratação posterior dos agrupamentos históricos em `app/docs/PROMPTS.md:1281`. O317 encerrou em 18/12. `app/chamados/management/commands/materializar_passivo_validado.py:49-113`; `app/docs/CORTES.md:1112`; `app/docs/BACKLOG.md:1851`.
B — `reparar(apply=False,competencias=[f'{y}-{m:02}'],agora=T)['competencias']` conta pessoas candidatas por `colab_id`. Para dias, iterar `classificar(com_slot=True)` e selecionar os admitidos por `_dia_admitido_no_lote(p,_dia_do_plantio(p,slot.ts),slot)`, aplicando os mesmos guardas de `reparar`. O contrafactual exige relavra na sombra desfeita. **ESPERA !** para retomar ensaio sobre exportadas. Teto proposto de uma volta de instrumento, zero autorizadas. `app/chamados/services/passivo_validado.py:316-420`; `app/docs/LEIS.md:67,133`.

**1855 — PRAÇA DA CONVENÇÃO.** Absorvida pela PERGUNTA-SEM-SELO. A régua usa vínculo do período. Em 19/10, 14:5x, 38 de 594 tinham praça divergente e zero sindicato diferente. Hoje a praça histórica vence a ativa de hoje. `app/docs/BACKLOG.md:1855`; `app/core/regua_cct.py:385-393,433`.
B — Para `CelulaDia.objects.filter(colaborador__empresa=empresa,data__range=(a,b))`, em empresa CCT, comparar sindicato retornado por `_aplicacao_vigente(empresa,praca,dia)` usando a praça de `vinculo_do_dia_carregado(c,dia)` e a de `c.escalas.filter(ativa=True).first()`. Teto zero; futura mudança de dinheiro cruza O280. `app/escala/models.py:1130-1136,1978`; `app/core/regua_cct.py:252-295`.

**1860 — PACKER DA PAUTA.** Duplicação ainda existe. Caso sintético em 02/01 às 10h: item com 501 caracteres pode chegar ao corte de 500; o packer canônico recusa item maior que o teto. Comando era ato único, fora do cron. Dano real [nao medido]. `app/pautas/management/commands/pauta_dia_em_aberto.py:46-60`; `app/pautas/services.py:126-171,209`; `app/config/crons.py:1394`.
B — `pas=passivo_da_competencia(empresa,m,y,limite=10)`; selecionar blocos de `_textos_filhas(pas)` com `len(t)>500`, relacionar os itens afetados de `pas['top']` por `colab_id` e `dias`. Para histórico, `Pauta.objects.filter(ancora_tipo='competencia',ancora_id__endswith=f':{y}-{m:02}')`. Texto truncado anterior não é recuperável desse campo. FECHAR, teto zero, sem cruzamento identificado. `app/ponto/services/dias_em_aberto.py:77-148`; `app/pautas/models.py:84-103`.

**1892 — PLACAR R6.** Pousado em 25/10, 11:29, quando 15/20 passou a 18/20. A frase atual acompanha o juiz e possui selo. B — comparar `linha_do_placar()` e `declaradas()` pelo selo existente; pessoas/dias não se aplicam a essa divergência de código. PIRAMIDE, teto zero. `app/core/tests/test_selo_r6_frase_do_juiz.py:21-25`; `app/core/contratos_estruturais.py:1048-1078`; `app/docs/BACKLOG.md:1892`.

**1895 — TRANCA.** Pousado em 25/10, 11:04. Contador e parâmetro `--trancar` removidos. Exemplo sintético 02/01, 09h, uma competência paga sem tranca: zero nova pauta, correto pela L-113. `app/folha/management/commands/pre_fechamento.py:18-38`; `app/ponto/tests/test_tranca_sem_efeito_nao_e_defeito.py:17-33`; `app/docs/LEIS.md:160`.
B — `E=[e.pk for e in Empresa.objects.filter(ativa=True) if (r:=marcos_da_competencia(e.pk,m,y))['paga'] and not r['trancada']]`; `DiaPago.objects.filter(colaborador__empresa_id__in=E,ano=y,mes=m,tipo='dia',versao='motor').values_list('colaborador_id','data').distinct()`. Mede exposição legal. PIRAMIDE, teto zero. `app/ponto/services/fechamento.py:1910`; `app/ponto/models.py:341-350`.

**1896 — ÓRFÃ PELA LÂMPADA.** Fechada em 18/12. A pergunta morre pelo marco próprio e pelo evento da célula. O comando antigo virou vigia. Exemplo sintético: 02/01 às 07h, uma lâmpada acesa e guardas satisfeitas, uma órfã deixa de viver. `app/chamados/reconciliador.py:1372-1490`; `app/ponto/management/commands/reconciliar_perguntas_orfas.py:1-16`.
B — `PerguntaDisputa.objects.filter(pk__in=orfas_pela_lampada_sem_evento(),data_evento__range=(a,b),colaborador__empresa=empresa).values_list('colaborador_id','data_evento').distinct()`. Cruza PIRAMIDE e F5, teto zero. `app/chamados/reconciliador.py:1515`; `app/chamados/models.py:3042-3066`.

**1901 — CASA-CHAMADO-C1.** Pousado 25/10 às 16:46. Histórico de zero dias passados alterados e 16 do próprio dia acusados. A autoridade da janela preserva o turno noturno aberto do exemplo O248. B — comparar `dias_encerrados(c,a,b,agora=T)[d]` com `dia_encerrado(c,d,agora=T)` para pares de `CelulaDia`. PIRAMIDE, teto zero. `app/ponto/management/commands/supra_juiz.py:117-118`; `app/ponto/supra_juiz.py:330-334`; `app/ponto/tests/test_c1_dias_encerrados.py:25-51`; `app/docs/BACKLOG.md:1901`.

**1917 — REGRAVADOS.** Fechada 26/10, 14:1x. Às 09:14, #28571 tinha 385 regravações em sete dias e #29292 tinha 173; depois das curas, zero regravados nos 12 crons, ressalvado o passivo mencionado. B — `LogAuditoria.objects.filter(ator__in=['sistema:reconciliar_chamados','sistema:fechar_cobranca_com_lastro','sistema:termometro_regua'],criado_em__range=(inicio_ts,fim_ts)).values('ator','modelo','objeto_id').annotate(n=Count('id')).filter(n__gt=3)`. Para `modelo='ChamadoColaborador'`, resolver IDs em `(colaborador_id,celula__data)`. Demais modelos sem mapeamento demonstrado [nao verificado]. Teto zero. `app/docs/BACKLOG.md:1917`; `app/chamados/services/vigia_loop.py:68-98`; `app/core/models.py:349-369`.

**1940 — MARCO DO TURNO VIZINHO.** Original arquivada. Caso de 24/10, col868, turno 19–07h, #34548 cobrava marco da madrugada já batido; correto era zero cobrança indevida. Hoje o cartório encadeia os marcos, mas subsiste dívida relacionada à virada. `app/ponto/services/cartorio.py:2287-2349`; `app/chamados/services/disputa_emissao.py:787-821`; `app/docs/BACKLOG.md:1940,1951`.
B — `ChamadoColaborador.objects.filter(status_local__in=VIVOS,celula__data__range=(a,b),colaborador__empresa=empresa)`; selecionar `motivo_fora_da_fabrica(ch)=='turno_fechado_na_virada'` e conferir lâmpada do próprio dia. O corte de 29/12 congelou a cobrança, destinou casos à lista do DP e exige outra palavra. **ESPERA PALAVRA:** autoriza nova volta da cobrança na virada cujo teto se esgotou? PIRAMIDE, teto zero. `app/chamados/services/disputa_emissao.py:852-891`; `app/docs/CORTES.md:3695,3750`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 1658 | 1 | FECHAR | Função removida | `app/escala/utils.py:2324` |
| 1658 | 2 | FECHAR | Docstring removida junto | `app/escala/utils.py:2324` |
| 1675 | O201 | ESPERA PALAVRA | Instrumento com decisão pendente | `app/docs/BACKLOG.md:695` |
| 1699 | O248 | JA FAZ | Juiz único em uso | `app/ponto/turnos.py:2135` |
| 1715 | C7 | JA FAZ | Fechamento pelo C6 e veredito | `app/chamados/models.py:2154` |
| 1715 | a | JA FAZ | Porta de desligamento | `app/colaboradores/services/desligamento.py:270` |
| 1715 | b | JA FAZ | Porta de competência | `app/chamados/services/competencia_trancada.py:223` |
| 1715 | c | JA FAZ | Idade deixou de absolver | `app/chamados/management/commands/arquivar_competencia_encerrada.py:61` |
| 1715 | 4 | JA FAZ | Escritores declarados | `app/core/contratos_estruturais.py:526` |
| 1733 | 1 | ESPERA PALAVRA | Emissores ainda distintos | `app/docs/PROMPTS.md:1435` |
| 1733 | 2 | ESPERA PALAVRA | Fechador ainda existente | `app/docs/PROMPTS.md:1435` |
| 1733 | 3 | JA FAZ | Premissa governa fantasmas | `app/ponto/management/commands/reconciliar_fantasmas.py:227` |
| 1733 | 4 | JA FAZ | Órfã pela lâmpada | `app/chamados/reconciliador.py:1372` |
| 1733 | 5 | JA FAZ | Juízes de prazo pousados | `app/ponto/turnos.py:3673` |
| 1733 | 6 | ESPERA PALAVRA | Suspensão expressa | `app/docs/PROMPTS.md:1435` |
| 1733 | C | JA FAZ | Selfie julgada pelo canal | `app/ponto/registro_batida.py:110` |
| 1733 | Push | FECHAR | Dano e texto pretendido não demonstrados | `app/ponto/management/commands/processar_alertas_avancados.py:251` |
| 1769 | 1 | JA FAZ | Intermitente sem dobra | `app/ponto/motor_calculo_v2.py:4061` |
| 1769 | 2 | FECHAR | Dois zeros eram corretos | `app/docs/BACKLOG.md:1769` |
| 1770 | O265 | LISTA AO DP | Resíduos destinados pelo corte posterior | `app/docs/CORTES.md:1045` |
| 1851 | Controle | ESPERA ! | Ensaio envolve relavra de exportadas | `app/docs/LEIS.md:67` |
| 1855 | Praça | JA FAZ | Régua usa vínculo histórico | `app/core/regua_cct.py:391` |
| 1860 | Packer | FECHAR | Truncamento real não demonstrado | `app/pautas/management/commands/pauta_dia_em_aberto.py:46` |
| 1892 | R6 | JA FAZ | Frase conferida pelo selo | `app/core/tests/test_selo_r6_frase_do_juiz.py:21` |
| 1895 | Tranca | JA FAZ | Contador e opção removidos | `app/folha/management/commands/pre_fechamento.py:18` |
| 1896 | Órfã | JA FAZ | Lâmpada própria encerra | `app/chamados/reconciliador.py:1372` |
| 1901 | C1 | JA FAZ | Supra lê juiz da janela | `app/ponto/supra_juiz.py:330` |
| 1917 | Regravados | FECHAR | Cura registrada e contador disponível | `app/docs/BACKLOG.md:1917` |
| 1940 | Virada | ESPERA PALAVRA | Dívida relacionada congelada pelo Ronald | `app/docs/CORTES.md:3695` |

**Nenhuma obra independente abre.** Nenhum pedido de construtor é emitido. `CLAUDE.md:255-283`.

## 02/01 06:44 · sessao f65cc72589a0 · ENTRADA-LOTE86-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/RELATO.md:7720

O anexo `x_1_linhas.md` não estava na cópia. Usei as 15 linhas fornecidas. Produção atual [nao verificado].

**Regra comum:** teto de **0 voltas independentes** neste lote. Abaixo de 10 pessoas, sem dinheiro exportado errado, cabe saída existente. Motor, escala, vínculo e gravado exportado exigem `!`. CLAUDE.md:193-196,255-283; app/docs/CORTES.md:1208.

## Leitura das 15 linhas

**1473 — Pontualidade.** Fechada em 01/10. Col221, 06:56/09:15/10:40, antecipada 8,74→0h; col99, 06:55/11:04/12:04, 6,92→0h; col890, 22/09, 07:34/10:20/11:20, 10,66→0h. A guarda atual zera ambas as pontas do turno aberto e preserva o julgamento do fechado. DIFF histórico: −28,55h antecipadas, −0,79h atraso, um TXT alterado. Cruza O280, exige `!` para tocar motor. app/ponto/motor_calculo_v2.py:1290-1346; app/docs/LEIS.md:102,113,118; app/docs/BACKLOG.md:1473.

**1473, segundo e terceiro defeitos.** Col221, previsto gravado 139 contra juiz 660. Fechado em 01/01, com registro de 15.570 dias nas comps 12/01, zero divergências entre previstos positivos e zero desconto de atraso. Col99, 4,08h contra realizado zero, precisa distinguir previsto zero, recorte de HE e contradição real. Cabe bateria O280. app/docs/BACKLOG.md:1475,1329; app/ponto/services/dia_pago.py:386-419.

**1477 — Vínculo 1296.** Troca cancelada em 01/10 às 20h. Pausa observada 12:09–14:04 em 11 dias, contra cadastro 11:00–12:00. O 1313 permanece e a absorção por início posterior possui porta. O passivo 22/09–18/09 pertence à O50. Alteração exige `!`. app/docs/BACKLOG.md:1477; app/colaboradores/services/vinculo.py:656,864-918.

**1488 — Folga.** Col369, 28 dias trabalhando e uma folga em 29. Em 25 e 28/09 houve zero batidas. Pauta 908 aberta em 01/10. O juiz atual acusa corretamente folga indefinida. Cabe supervisão decidir qual dia; cruza Editar colaborador/PÍLULA e dado do vínculo. app/escala/models.py:1524-1536; app/chamados/services/limbo_folgas.py:242,364; app/docs/BACKLOG.md:1488.

**1520 — O40.** Os três itens já faziam certo em 25/09: 19/08 trancado, 21/08–20/09 aberto nas três empresas, zero erros entre 1.994 perguntas. #20655, fato de 22/07, competência 08. FM4590 aberto mede outro estado. O44 determinou preservar o histórico e impedir novas perguntas pela via antiga. Cruza PIRÂMIDE em `chamados/juizes.py`. app/chamados/juizes.py:2364-2381,2406; app/ponto/janelas.py:66-75; app/docs/CORTES.md:723,726-727.

**1521 — O41.** Fechada 25/09, 44 testes e smoke registrados em 02/10. #16386 antes saía do fio; hoje POST encerra e atualiza o fio, com relatório recolhido. Horário original [nao verificado]. Cruza CENTRAL-F5 e supervisor escolhido nos templates e serviços de chamados. app/templates/chamados/partials/modal_fio.html:533-570; app/chamados/services/fio.py:1018-1041; app/docs/BACKLOG.md:1521.

**1530 — O50.** Escrita nova curada: vínculo 25/09–31/08 deve ser recusado. Medição de 25/09: 62 inválidos, 58 escondidos na comp 09, 40 alteravam previsto. Migration 0041 já contém constraint `NOT VALID`, registrando 53 antigos, 43 cruzando exportadas. Resta passivo, pela porta existente. Cruza vínculo, AEJ e cadastro. **ESPERA !:** autoriza sanear o passivo após DIFF por pessoa, preservando competências entregues? app/colaboradores/services/vinculo.py:656-852; app/escala/migrations/0041_ec_vigencia_not_valid.py:3-45; app/docs/LEIS.md:72,127; app/docs/BACKLOG.md:1530.

**1534 — Complemento O50 (a,b).** Absorvido em 18/12. A porta ainda recusa fechar vínculo iniciado depois da demissão; regenera células futuras nos vínculos que consegue encerrar. Col373, saída 31/10, 20 dias trabalhando e seis cobranças indevidas. O corte de 23/12 encerrou expressamente a construção, destinando 214 células de quatro pessoas ao DP antes do fechamento da 12. app/colaboradores/services/vinculo.py:761-778,963-973; app/docs/CORTES.md:911-912,1612-1617; app/docs/BACKLOG.md:1532-1534.

**1567 — O66.** A coluna “livre” envelheceu. Pousada em 07/12 às 05:31. Em 27/09 eram 99 dias/34 pessoas. Col970, sete dias na 12 sem batida, deve sair da cobrança; col510, dez dias com batida, fica para DP. O contador atual pergunta à porta real da tarefa. Reconciliador e fechamento consultam a célula. Prescrição por idade foi revogada. app/docs/RELATO.md:7178,7720; app/chamados/services/furo_sem_canal.py:44-114; app/chamados/reconciliador.py:798-866; app/chamados/models.py:2154-2178; app/chamados/management/commands/arquivar_competencia_encerrada.py:37,58.

**1567, saldo.** Fatia de exportação encerrada em 23/12: uma pessoa na 11, zero TXT entregue. Passivo de setembro exige `!`. Cruza PIRÂMIDE, CENTRAL-F5 e supervisor escolhido em `chamados/juizes.py`, `reconciliador.py` e `services/disputa_emissao.py`. Residual col246 espera aval conforme registro de 05/12; corte literal correspondente no CORTES [nao verificado]. **ESPERA PALAVRA:** autoriza curar somente eventual cobrança residual sem rota, após nova medida? app/docs/BACKLOG.md:1567-1568; app/docs/CORTES.md:1171; app/chamados/services/disputa_emissao.py:1455-1466.

**1589 — O86.** Diagnóstico corrigido e arquivado. Col349, 14/09, 06:59 E/13:57 S/14:02 E: saída final inexistente, turno aberto correto. Dos 833 abertos, 782 tinham próxima entrada, 35 eram últimos e 16 tinham S órfã 27–96h depois. As classes anteriores 84+8 são da autópsia superada. Cruza PIRÂMIDE/O280 pelo pareador. app/docs/BACKLOG.md:1589; app/ponto/turnos.py:1028-1104; app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:71-111.

**1602 — O81 (a,b,c).** Em 27/09: 3.986 dias/338 pessoas, 63 trabalhavam, interseção zero com O70, todos julgados; zero na janela 09. Em 28/09 o recorte reduziu 96/205 usuários do builder a zero, sem mover dinheiro. Contador e porta de exportação existem. Ata agregada dentro da própria competência ainda causa degradação declarada. Cruza PIRÂMIDE pelo leitor da célula. app/docs/BACKLOG.md:1352,1602; app/ponto/services/espelho.py:549-611; app/folha/porta_export.py:570,726.

**1618 — O143.** No ar desde 14/12. Col882, vínculo encerrado em 06/09, 20 batidas posteriores. Correto: conservar fato e abrir pauta de cadastro. Em 17/12, saldo de oito pessoas/33 dias destinado ao DP. C14 e pauta com prazo existem. Cruza PIRÂMIDE em `turnos.py`. app/escala/services/previsto_cego.py:127-205; app/chamados/services/fabrica_da_celula.py:409-450; app/docs/BACKLOG.md:1618,3456.

**1663 — O189.** Medição concluída em 04/10: distinguir `None` de zero mudaria 73/73 vereditos, seis dos outros 15, dois entrariam no TXT e zero sairiam; nenhum dos 73 mudaria TXT. Col174, 23/09, perderia protesto indevidamente. Hora [nao verificado]. A lei posterior exige zero declarado e palavra sem número. Cruza PIRÂMIDE e O280. app/docs/RELATO-ARQUIVO.md:37476-37510; app/docs/LEIS.md:130-131; app/ponto/supra_juiz.py:277,597-619.

**1671 — O197.** Futuro e hoje em curso curados. Col951, 18 futuros; col205, 23; col218, 22. Na sombra de 20/10, 557 ativos, zero futuros e zero hoje. Furo passado continua visível. O escritor central aplica teto e consulta turno vivo. Cruza PÍLULA no calendário e PIRÂMIDE no juiz de encerramento. app/docs/BACKLOG.md:1671; app/relatorios/cartao_pela_celula.py:467-492; app/ponto/services/dia_decidido.py:347-356.

**1671, caso 5.** Col499, 02 e 04/10, `ok` com «Em aberto», quatro dias residuais na medição. A resposta de 24/11 determinou corrigir a lavra primeiro, com exceção de jornada já integralmente cumprida. A obra correspondente pousou. A cópia ainda apresenta caminhos separados de status e palavra; reincidência [nao verificado]. app/docs/CORTES.md:1007; app/docs/BACKLOG.md:2167; app/ponto/supra_juiz.py:519-531; app/colaboradores/services/calendario.py:928,982-1003.

**1711 — Sobra.** Col190, 26/09, 07:00/18:54:26/18:55:54: de um minuto para 715, #26219 encerrado. Classe 10 passou de três casos para zero/8.450 em 15/10. Col270 sem divergência; col655, pausa de nove minutos, outra classe. Origem curada e teste preserva pausa verdadeira. Cruza PIRÂMIDE/O280. app/docs/BACKLOG.md:1711-1712; app/escala/utils.py:1826-1853; app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:138,169.

**1730 — Contador.** Entrega realizada. Dos 87 dias originais: 84 D2, dois D1 e um B. Em 25/10 o vigia registrou 12 bordas em dez pessoas na comp 11. O contador existe, inclusive indicador de cegueira. D2 atual [nao medido]; eventual cura pertence à PIRÂMIDE. app/docs/BACKLOG.md:1730; app/docs/RELATO-ARQUIVO.md:50519-50531; app/ponto/services/vigia_pareador_celula.py:42-116.

## Sondas de dezembro/2026 e janeiro/2027

Todas [nao medido], exceto a medida documental de 1473(b). Consultas propostas para execução somente leitura. Para `(m,a)` em `[(12,2026),(1,2027)]`, por empresa `e`, usar `ini,fim=janela_fechamento(m,a,e)`; `D` são os dias inclusivos dessa janela, `C=Colaborador.objects.filter(empresa=e)`. Em cada conjunto `P` de `(colaborador_id,data)`, retornar `len({c for c,d in P}),len(P)`. app/ponto/janelas.py:66; app/colaboradores/models.py:323-327.

- **1473:** `DP=DiaPago.objects.filter(colaborador__empresa=e,tipo='dia',versao='motor',mes=m,ano=a)`. (a) Selecionar `p` com `horas_atraso>0 or horas_saida_antecipada>0` e `any(t.aberto for t in turnos_do_colab(p.colaborador,p.data,p.data,ate=p.lavrado_em))`. (b) `n=minutos_previstos_do_dia(p.colaborador,p.data)`; selecionar `n>0 and p.minutos_previstos>0 and n!=p.minutos_previstos`. (c) `DP.filter(horas_trabalhadas__gt=0,minutos_realizados=0)`, separar previsto zero e positivo. Histórico exato da lavra [nao verificado]. app/ponto/models.py:342-406; app/ponto/turnos.py:1993; app/escala/utils.py:2428.
- **1477 e 1530:** `bad=vigencias_impossiveis([e.pk]); P={(c,d) for _,c,i,f,_ in bad for d in D if f<d<=i}`. Contar também `CelulaDia.objects.filter(data__range=(ini,fim),escala_geradora_id__in=[x[0] for x in bad]).values_list('colaborador_id','data')`. Mede intervalo impossível e células referenciadas; dano financeiro exige DIFF. app/colaboradores/services/vinculo.py:587-610; app/escala/models.py:1982-1993.
- **1488:** `P={(c.pk,d) for c in C for d in D if (ec:=escala_vigente(c,d)) and ec.defeito_folga_nao_definida(d)}`. app/escala/servico_jornada.py:15; app/escala/models.py:1524-1536.
- **1520:** `PerguntaDisputa.objects.filter(colaborador__empresa=e,via_resolucao='competencia_trancada',data_evento__range=(ini,fim))`; selecionar `not dia_em_competencia_trancada(e,q.data_evento)`, contar `(q.colaborador_id,q.data_evento)`. Separar reaberturas posteriores. Para fronteira: `FechamentoMensal.objects.filter(colaborador__empresa=e,mes=m,ano=a,status='aberto')` quando `PeriodoFechado.objects.filter(empresa=e,mes=m,ano=a,reaberto_em__isnull=True).exists()`. app/chamados/models.py:3051,3061,3196; app/ponto/models.py:424-435,982-1004.
- **1521:** `AlertaGeofence.objects.filter(colaborador__empresa=e,batida__isnull=False,tipo='ponto_fora')`; contar `(colaborador_id,timezone.localtime(batida.timestamp).date())` dentro de D. Mede exposição, pois navegação errada não é campo do modelo. app/ponto/models.py:253-277.
- **1534:** `P={(x.colaborador_id,x.data) for x in CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),trabalha=True) if dia_posterior_ao_desligamento(x.colaborador,x.data)}`. Para (a), por `d` em D, selecionar `EscalaColaborador` ativo cobrindo d, com `data_inicio>colaborador.data_demissao` e o mesmo juiz. app/escala/models.py:1130-1136,1978-1995; app/escala/services/leitor_celula.py:39-46.
- **1567:** `medir(mes=m,ano=a,agora=timezone.now())` de `chamados.services.furo_sem_canal`; ler `colaboradores,total,por_veredito,universo`. app/chamados/services/furo_sem_canal.py:44-114; app/escala/models.py:2133.
- **1589:** para cada `c` em C, `ts=turnos_do_colab(c,None,None)`; selecionar `(c.pk,t.data_turno)` em D quando `t.aberto and t.entrada and u.entrada is None and u.saida`, para `t,u in zip(ts,ts[1:])`; classificar pelo `pares_separados_pelo_teto(ts)`. S tardia legítima fica fora do dano. app/ponto/turnos.py:190-220,1993-2013.
- **1602:** `P=set(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),ata__n_celulas__gt=0,ata__lampadas=[]).values_list('colaborador_id','data'))`. app/escala/models.py:1978-1982,2042; app/ponto/services/cartorio.py:770-804.
- **1618:** `q=CargaDaJanela(list(C),ini,fim); P={(c.pk,d) for c in C for d in q.dia_das_batidas(c,ate=agora).values() if ini<=d<=fim and q.vinculo(c,d) is None}`. Para fila efetiva C14 usar `medir_batida_sem_vinculo(hoje,agora=agora)['lista']`, filtrando empresa e dia. app/ponto/turnos.py:3535-3545; app/escala/services/previsto_cego.py:199-205.
- **1663:** por vínculo ativo com tipo de escala, `g=grade_da_celula(c,ini,fim)`, `ts=turnos_do_colab(c,ini-timedelta(days=1),fim)`; para cada dia de trabalho passado da grade, chamar `realizado_do_dia(c,d,livre=ec.tipo_escala._intervalo_livre(),previsto_min=int(dia.get('minutos_previstos') or 0),turnos=ts,intervalo=ec.intervalo_do_dia(d))`. Selecionar `r.sem_turno and _teve_batida_na_ata(dia,bool(g.get('isento_ponto')))`, separar grade realizada zero e positiva. app/ponto/services/bordas_realizado.py:54-89.
- **1671:** `contexto_calendario(c,{'modo':'competencia','mes':m,'ano':a},agora=agora)['dias']`; separar `veredito_dia=='em_aberto'` em futuro, hoje com `not dia_encerrado(c,d,agora=agora)` e passado com `status=='ok'`. Contar também `em_aberto_perguntado==False` como sonda sem resposta. app/colaboradores/services/calendario.py:404-428,994-1003; app/ponto/turnos.py:2135-2180.
- **1711:** `medir_sobra_com_tipo_trocado(ini,fim)[0]`, filtrar pelos IDs de C, contar os dois primeiros campos de cada resultado. app/ponto/management/commands/tripwire_celulas.py:201-244.
- **1730:** `r=censo(m,a,[e.pk])` de `ponto.services.vigia_pareador_celula`; `P={(c,d) for c,d,_,_ in r['casos']}`. Publicar `cego` junto. app/ponto/services/vigia_pareador_celula.py:42-116.

## Fecho

| BACKLOG | Item | Saída | Motivo | Fonte |
|---|---|---|---|---|
| 1473 | Turno aberto | JA FAZ | Guarda zera pontualidade | app/ponto/motor_calculo_v2.py:1332 |
| 1473 | Previsto divergente | FECHAR | Censo posterior encerrou | app/docs/BACKLOG.md:1475 |
| 1473 | Realizado zero | FECHAR | Dano atual sem prova; bateria O280 | app/docs/BACKLOG.md:1329 |
| 1477 | Trocar vínculo | FECHAR | Troca cancelada pelo Ronald | app/docs/BACKLOG.md:1477 |
| 1477 | Vigência invertida | ESPERA ! | Passivo da O50 | app/docs/BACKLOG.md:1530 |
| 1488 | Folga indefinida | LISTA AO DP | Pauta e juiz existentes | app/escala/models.py:1524 |
| 1520 | Itens 1–3 | JA FAZ | Janela da competência correta | app/ponto/janelas.py:66 |
| 1520 | Fronteira FM | FECHAR | Estados de escopos distintos | app/docs/CORTES.md:723 |
| 1521 | Volta do GPS | JA FAZ | POST retorna ao fio | app/chamados/services/fio.py:1018 |
| 1530 | Nova vigência | JA FAZ | Guarda e constraint existentes | app/escala/migrations/0041_ec_vigencia_not_valid.py:35 |
| 1530 | Passivo | ESPERA ! | Saneamento de vínculo e exportadas | CLAUDE.md:193 |
| 1534 | a/b | LISTA AO DP | Encerramento literal de 23/12 | app/docs/CORTES.md:1615 |
| 1567 | Cura e contador | JA FAZ | Pouso posterior comprovado | app/docs/RELATO.md:7720 |
| 1567 | Residual sem rota | ESPERA PALAVRA | Cura condicionada a aval | app/docs/BACKLOG.md:1567 |
| 1567 | Passivo setembro | ESPERA ! | Reabertura expressamente condicionada | app/docs/BACKLOG.md:1567 |
| 1589 | Pareador | FECHAR | Diagnóstico original corrigido | app/docs/BACKLOG.md:1589 |
| 1602 | Recorte e contador | JA FAZ | Degradação histórica isolada | app/ponto/services/espelho.py:549 |
| 1602 | Relavratura histórica | FECHAR | Corte arquivou; novo dano sem prova | app/docs/CORTES.md:1094 |
| 1618 | Batida sem vínculo | LISTA AO DP | C14 e pauta existentes | app/docs/BACKLOG.md:3456 |
| 1663 | 73 e 15 | FECHAR | Medição cumprida e lei respondida | app/docs/LEIS.md:131 |
| 1671 | Futuro/hoje | JA FAZ | Teto no escritor central | app/relatorios/cartao_pela_celula.py:489 |
| 1671 | Caso 5 | FECHAR | Obra posterior pousada; reincidência sem prova | app/docs/BACKLOG.md:2167 |
| 1711 | Sobra | JA FAZ | Cura na origem com selo | app/escala/utils.py:1826 |
| 1730 | Contador | JA FAZ | Vigia real existente | app/ponto/services/vigia_pareador_celula.py:42 |

**Nenhuma obra independente abre.** Não há pedido de construtor neste lote. A regra de entrada e o corte da PIRÂMIDE destinam eventual divergência nova, medida, à dona do arquivo, com nova palavra do Ronald. CLAUDE.md:269-283; app/docs/CORTES.md:4700-4708.

_3494 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
