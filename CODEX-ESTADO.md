# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 06:47** · publicado em **02/01/2027 06:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 02/01 06:44 · sessao a2443c3251b0 · ENTRADA-LOTE88-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: bin/rc_sem_colher.py:643,650,663

**ENTRADA-LOTE88-0201 — 02/01/2027**

Dois defeitos de instrumento permanecem comprovados, com travamento registrado em dezembro. Ambos esperam palavra do Ronald. `app/docs/RELATO.md:1658,11236`, `app/docs/CORTES.md:1050,2524`.

O anexo foi lido pelo texto fornecido. A identidade Git da cópia e os arquivos de `logs/` estão [nao verificado].

**Regra aplicada.** ENTRADA-DE-OBRA, `CLAUDE.md:255-283`. Instrumento novo exige bug provado travando a fila, `app/docs/PROMPTS.md:3502`. Instrumento pousa separado, L-105. Atos protegidos exigem aval, L-009 e `CLAUDE.md:123`. `app/docs/LEIS.md:67,133`.

### Entrada e fecho por item

A coluna de impacto distingue a medida histórica da prova de dano desde 01/12 (B). O teto de todas as entradas abaixo é **zero voltas novas**. Para fatias existentes, vale o contrato da dona. Nos instrumentos de `bin/` e nas regras de conduta, os caminhos examinados ficam fora dos arquivos de produto indicados. Cruzamentos adicionais com cópias guardadas estão [nao verificado].

| BACKLOG | Item | Estado atual, defeito (A) e caminho certo | Impacto e prova (B) | Saída existente, cruzamento e corte | Saída | Motivo |
|---|---|---|---|---|---|---|
| 1479 | Suíte por árvore | Fechada 02/10. A: não. `bin/arvore_hash.sh:25-28`, `bin/pre-push.sh:65-75`. | 9.155 testes duplicados, 18+9,5 min em 01/10. BACKLOG:1479. B [nao verificado]. | Carimbo existente. | FECHAR | Pre-push já compara a árvore. |
| 1485 | 1. S5b | Lavratura paralela existe. Motor atual ainda paga. `app/ponto/services/dia_pago.py:314-382`, `app/ponto/services/fechamento.py:1497,1519-1524`. | 1.578 linhas, 88 colabs na 10. BACKLOG:1314. B [nao verificado]. | Troca pertence à O280. Exige ! na região protegida. `app/docs/CORTES.md:3926`. | FECHAR | Ordem antiga cumprida; troca pertence ao motor novo. |
| 1485 | 2. AVAIS | A: não. Frases das pendências publicadas. `bin/gerar_avais.py:63-85`. | 3 abertos, 4 respondidos em 01/10. BACKLOG:1474. B [nao verificado]. | AVAIS existente. | FECHAR | Painel já entrega a lista. |
| 1485 | 3. Gestão HE | Tela existe. `app/templates/ponto/gestao_he.html:73-85,158-182`. Pouso registrado no BACKLOG:1330. | 4.198/5.767 dias em 01/10. BACKLOG:1330. B [nao verificado]. | Tela existente. | FECHAR | Entrega antiga registrada. |
| 1485 | 4. Resposta diz o que é | A: não. `app/chamados/rotulos.py:114-153`, `app/templates/chamados/partials/_pergunta_card.html:95-109`. | 5 respostas apagadas em 28/09. BACKLOG:1482. B [nao verificado]. | Cruza supervisor e juiz de chamados, `app/chamados/juizes.py:2165,2292`. | FECHAR | Rótulo e consequência já aparecem. |
| 1485 | 5. Suíte única | Fechada. Mesmo caminho da 1479. | Mesma medida de 01/10, BACKLOG:1479. B [nao verificado]. | Carimbo existente. | FECHAR | Duplicata da entrada 1479. | [nao verificado]
| 1485 | 6. Censos | Realizados. FOLHA-ZERO arquivada, BACKLOG:1484. Empresa decide CCT em `app/core/regua_cct.py:419-435`. | 42/1.516 colab-mês. DIFF emp3 zero, 01/10. `app/docs/RELATO-ARQUIVO.md:26245-26268,22868-22886`. B [nao verificado]. | Lista existente. Mudança de vínculo ou dinheiro exige !. | FECHAR | Leitura entregue. |
| 1485 | 7. Pautas | Registradas. Col369: vínculo mantido. `app/docs/PENDENTES_RONALD.json:1947-1956`. | Col650: 24 chamados/61 células. Col935: 9,11 h. Fase: 51/58 propostas. 21/09, `app/docs/PENDENTES_RONALD.json:983-990,1074-1081,219-226`. B [nao verificado]. | DP e supervisão existentes. Dado de escala/vínculo exige !. BACKLOG:1488-1489. | FECHAR | Pautas antigas já possuem encaminhamento. |
| 1485 | 8. Fila 1 | Fechada 02/10. Hook julga estado e itens andáveis. `bin/hook_stop_fila1.py:157-188,288-324`. | Cinco obras fechadas após a lista. BACKLOG:1485. B [nao verificado]. | Fila e AVAIS existentes. | FECHAR | Regra da lista incorporada. |
| 1494 | O16 | Fechada. Classificação e dono existem em `bin/esteira_classes.py:51-72`. | 6 portas em 24/09; posteriormente 0/67 sem classe. BACKLOG:1494. B [nao verificado]. | Relance e dono existentes. | FECHAR | Classe desapareceu na medida registrada. |
| 1495 | O17 | Fechada. Contador distingue pausa. `bin/trava_a_vazia.sh:22-65`, `bin/placar_code.sh:350-355`. | 8 h em 24/09; 132 h explicadas pela pausa. BACKLOG:1495. B [nao verificado]. | Placar existente. | FECHAR | Contador implantado. |
| 1547 | Juiz cego UI-rescisão | Medida entregue e absorvida pela 1548. A: sim. `bin/rc_sem_colher.py:643,663`. | **B: sim.** Pouso 16:24; retomada 17:43 em 05/12. `app/docs/RELATO.md:5692,10009-10010`. | Correção do PROXIMO pela sessão, corte 26/12. `app/docs/CORTES.md:2524`. | FECHAR | Medida absorvida pela TRAVA-VENCIDA-FONTE. |
| 1548 | Fonte de pouso | A: sim. `pousos()` lê HEAD; `paradas()` e `cabecas()` leem estado de BACKLOG. `bin/rc_sem_colher.py:431-444,643,663,717-725`. | **B: sim.** 05/12, 130 obras/166 commits; 65 abertas apesar do pouso. `app/docs/RELATO.md:5814`. | Dona antiga CUSTO encerrada. Registro destinado ao ESMERIL. Corte 26/12 e pergunta pendente. `app/docs/CORTES.md:2524,2530,4947-4948`, `app/docs/RELATO.md:1658`. | ESPERA PALAVRA | Duas fontes ainda divergem; desenho pendente. |
| 1550 | Selos lentos | Fechada pelo teto gasto em 23/12. Censo ainda tem teto 420 s. `bin/suite_impacto_host.sh:23-30,56-69`. | **B: sim**, baterias caíram dividindo VM. Em 01/01, 148/149 ≤200 s; último 270 s. BACKLOG:1550, `app/docs/CORTES.md:1640-1649`. | Bateria única e VM vazia. Meta ainda medida. Mesmo corte encerra construção. | FECHAR | Teto gasto; selo cabe no limite vigente. |
| 1551 | RC sem produtor | A: sim. `paradas()` exige existência do RC. `bin/rc_sem_colher.py:650-653`. | **B: sim.** 12/12, espera 10:31–22:05 por RC que nunca nasceu. BACKLOG:1551, `app/docs/RELATO.md:11236`. | ESMERIL. Só registro, sem construir nem fechar, até nova palavra. `app/docs/PROMPTS.md:3867`, `app/docs/CORTES.md:1050`. | ESPERA PALAVRA | Espera sem produtor comprovadamente deixou obra parada. |
| 1553 | Colheita num Bash | Pousada. `.claude/skills/relato-e-pendentes/SKILL.md:33-39`, `app/docs/RELATO.md:7223`. | 296 Bash/h, cerca de 14 comandos/acordada em 05/12. BACKLOG:1553. Adesão atual [nao medido], sonda: contagem por hora. B [nao verificado]. | Conduta escrita. | FECHAR | Regra pousada; dano atual sem prova. |
| 1554 | 1. Pousar colheita | Cumprido. `app/docs/RELATO.md:7223`. | Mesma medida da 1553. B [nao verificado]. | Skill existente. | FECHAR | Colheita já pousou. |
| 1554 | 2. Mão única | A: não no rito. `bin/mao_unica.py:254-293`, `CLAUDE.md:163-176,352-357`. | 05/12: 542 mensagens, 276 Bash/h, cerca de 33 opus finais. BACKLOG:1554. Adesão [nao medido], sonda: contagem por classe. B [nao verificado]. | Rito proporcional existente. | FECHAR | Juiz e conduta já escritos. |
| 1558 | E4B PROXIMO velho | Absorvida pela ACORDA-NA-PORTA-USO. A: parcialmente; RC consumido ainda sai de `paradas()`, mas `sem_proxima()` examina passo posterior. `bin/rc_sem_colher.py:577-600,650`, `bin/colher_rc.py:108-125`. | **B: sim.** 05–06/12, c27 pronta 22:48, parada constatada 00:10. `app/docs/RELATO.md:7201`, `app/docs/PROMPTS.md:3555`. | Porta e correção da sessão existentes. BACKLOG:2599, `app/docs/CORTES.md:2524`. Recorrência após a cura [nao verificado]. | FECHAR | Caso absorvido; nova ocorrência sem prova. |
| 1569 | BECO rearma | Pousada 07/12 05:31. `app/docs/RELATO.md:7720`. | DIFF 07/12: comp 10/11/12, 658/614/563, zero movidos. `app/docs/RELATO.md:7694`. | Ordem pontual cumprida. Cruza PIRAMIDE, `app/ponto/supra_juiz.py:184,207`, `app/ponto/services/cartorio.py:1310`. | FECHAR | Rearme e pouso concluídos. |
| 1570 | 1. CURA-DE-FASE | Pousada 06/12 23:17. `app/docs/RELATO.md:7665`. `app/colaboradores/services/vinculo.py:367-378`. | Dano funcional posterior [nao medido]. Sonda: vínculos com falha de reagendamento. B [nao verificado]. | Dado de vínculo exige !. | FECHAR | Soltura autorizada já consumada. |
| 1570 | 2. EXPIRACAO | Pousada 07/12 05:33. `app/docs/RELATO.md:7721`. | Dano posterior [nao medido]. Sonda: expirados que permanecem vivos. B [nao verificado]. | Cruza PIRAMIDE, `app/core/juizes.py:221`, `app/ponto/turnos.py:2461-2489`. | FECHAR | Pouso da árvore autorizada registrado. |
| 1606 | 1. O65 pareamento | Registro fechado. Célula verde; turno com dívida. `app/core/contratos_estruturais.py:165-168,225-229`, `app/ponto/turnos.py:1191-1215,1307`. | 29/12: 23 lugares J. `app/docs/CORTES.md:3747-3750`. | 14 do motor v2 e 3 de fechamento têm destino O280; PIRAMIDE cruza turno. ! dos 14 suspenso até v3. | FATIA DE O280 | Dezessete lugares já destinados ao motor novo. |
| 1606 | 1. Saldo dos seis lugares J | Ainda guardados. `app/docs/CORTES.md:3750-3754`. | Impacto do registro: zero colabs, zero min, 29/12. Mesmo corte. | Sem vez até outra palavra. Motor e competência protegidos. | ESPERA PALAVRA | Corte guarda os seis lugares restantes. |
| 1606 | 2. Ausência | Verde. `app/core/contratos_estruturais.py:250-262`, `app/ponto/turnos.py:2991`. | 49→0, 03/10. Mesmo contrato. B [nao verificado]. | PIRAMIDE, juiz de ausência. | FECHAR | Contrato fechado. |
| 1606 | 3. Escala | Verde. `app/core/contratos_estruturais.py:449-456`, `app/escala/alimentacao.py:221,248`. | 8 pontos em 03/10, BACKLOG:1606. B [nao verificado]. | PIRAMIDE, `app/core/juizes.py:1345-1346`. Escala/vínculo exige !. | FECHAR | Autoridade da escala consolidada. |
| 1606 | 4. R3/R6 | Placar existe, ambos parciais. `app/core/placar_estrutural.py:149-191,436-458`. | 244/193 dias em 533 colabs, 09/10. Matriz 19/20 em 29/12, `app/docs/CORTES.md:3750`. B novo [nao verificado]. | Saldo registrado na DIA e O280. Sonda mínima R6: passos manuais após corrigir cadastro em sombra. | FECHAR | Resíduo possui destino expresso no corte. |
| 1606 | 5. Folha | Verde. `app/core/contratos_estruturais.py:358-379`, `app/folha/export.py:731,772,960`. | 19→13→0 pontos, outubro. Mesmo contrato. B [nao verificado]. | PIRAMIDE, `app/core/juizes.py:340-364`; competência exportada exige !. | FECHAR | Pendências do contrato zeradas. |
| 1606 | 6. Batida | Verde. `app/core/contratos_estruturais.py:380-393`. | 2+46 pontos, 03/10. BACKLOG:1606. B [nao verificado]. | O280, `app/ponto/motor_calculo_v2.py:3192`; PIRAMIDE, `app/core/juizes.py:1225-1227,1307`. | FECHAR | Contrato registrado como verde. |
| 1606 | 7. Chamado | Verde. `app/core/contratos_estruturais.py:265-275`. O123 fechada, BACKLOG:1429. | 07/12, listas zeradas. `app/docs/RELATO.md:7851`. B [nao verificado]. | PIRAMIDE, Central e supervisor. `app/chamados/juizes.py`. | FECHAR | Família de chamados tem autoridade consolidada. |
| 1630 | O158 | Fechada. Marcador determina item existente e aberto. `bin/hook_stop_fila1.py:242-286`, `bin/tests/test_hook_nao_cobra_congelado.sh:105-161`. | 61 vivos, 15 estacionados, 46 candidatos em outubro. BACKLOG:1630. B [nao verificado]. | Selo existente. | FECHAR | Marcador já é autoridade. |
| 1656 | O182 | Curada. `CLAUDE.md:145-153`, `.claude/skills/suite-e-pistas/SKILL.md:12-19`, `bin/suite.sh:835-897`. | Duas suítes concorrentes em 04/10. BACKLOG:1656. B [nao verificado]. | Porta única com trava. | FECHAR | Comando canônico passa pela trava. |
| 1659 | 1. Janela contra o ar | Absorvida pela JANELA-VIRA-SMOKE em 06/12. `app/docs/RELATO.md:9928,9989`. | 1 sítio de auth escapava, 04/10. BACKLOG:1659. B desse defeito [nao verificado]. | Corte de remoção `app/docs/PROMPTS.md:3564`. Portão atual `bin/deploy.sh:126-130`. | FECHAR | Instrumento de origem removido. |
| 1659 | 2. --forcar fantasma | Absorvido pela mesma remoção. `app/docs/RELATO.md:9989`. | Saída anunciada falhava em 04/10. BACKLOG:1659. B [nao verificado]. | Mesmo corte de 06/12. | FECHAR | Saída fantasma deixou de existir. |
| 1660 | O186 | Fechada. `bin/pre-push.sh:12-16`, `bin/tests/test_lei_protege_sitio.sh:158-213`. | 70 leis, 1 sítio protegido, 4 provas em 04/10. BACKLOG:1660. B [nao verificado]. | Selo existente. | FECHAR | Proteção de sítio já implantada. |
| 1734 | Hook PAREI com andável | Fechada e ampliada em 05/12. `bin/hook_stop_fila1.py:1732-1802`. | Stop indevido 02:14–09:25 em 24/10. `app/docs/RELATO-ARQUIVO.md:50843-50853`. B [nao verificado]. | Estacionamento por obra, `app/docs/PROMPTS.md:3540`. | FECHAR | PAREI já respeita obras despacháveis. |
| 1739 | Sonda Ronald | No ar. `bin/sondas.sh:27-36`, `bin/sondas_rollback.py:49-72`. | 3 escritas tentadas, zero mudadas em 23/10. `app/docs/RELATO-ARQUIVO.md:50882`. B [nao verificado]. | Porta de sonda, rollback e canário existentes. | FECHAR | Envelope e selo de rollback implantados. |
| 1764 | Cron sombra | Absorvida 18/12 pela CRON-NAO-CABE-SOMBRA-65-MIN. BACKLOG:1764,2001. Grade mudou, `app/config/crons.py:248-249,403,473`. | 3.856 s em 24/10. Recorrência posterior desde 17/12, 9.289 s. BACKLOG:894. | Dona atual CRON-NAO-CABE-SOMBRA-155-MIN, teto 2 voltas, autorização 30/12. `app/docs/CORTES.md:4069-4070`. | FECHAR | Colisão antiga absorvida pela dona atual. |
| 1783 | O278 | Fechada. A: não. Estado julgado pela coluna correta. `bin/hook_stop_fila1.py:157-188`, `bin/handoff_sessao.sh:182-184`. | 384 itens, 7 fechados pela descrição, 1 errado em 14/10. BACKLOG:1783. B [nao verificado]. | Selo existente, `bin/tests/test_hook_estado_e_a_coluna.sh:52-74`. | FECHAR | Prosa deixou de determinar encerramento. |

### Perguntas que esperam palavra

- **1548:** O POUSO retira definitivamente a obra da cabeça OCIOSA? `app/docs/RELATO.md:1658`.
- **1551:** Autoriza tratar a espera por RC sem produtor na fatia do runner ESMERIL? `app/docs/CORTES.md:1050`.
- **1606, saldo J:** Autoriza dar vez a algum dos seis lugares guardados pelo corte de 29/12? `app/docs/CORTES.md:3750-3754`.

**Nenhuma obra independente abre.** Os dois defeitos de instrumento com dano comprovado aguardam decisão, e a dívida estrutural tem destino expresso. `app/docs/CORTES.md:1050,2524,3750-3754`. Não há pedido de construtor a emitir.

## 02/01 06:44 · sessao c5d3c82b738c · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e pelo opus | onde: app/core/tests/test_smoke_gaveta_do_posto.py:101

- **J-1:** aplicada `criar_campo(self.ana, hora(8))` e removido o import de `timezone`. A hora fixa é 23/12/2026 às 8h, anterior ao relógio congelado de 02/01/2027. (`app/core/tests/test_smoke_gaveta_do_posto.py:91`, `app/core/tests/test_painel_campo.py:38`).
- **J-2:** removido apenas `test_fila_por_causa.py`. Lista de 423 para 422 nomes. (`app/core/tests/testes_sem_relogio.txt:79`).
- **RED → VERDE:** a leitura estática com as funções do selo encontrou as duas divergências na BASE e nenhuma após a cura. (`app/core/tests/test_selo_teste_sem_relogio.py:67` e `:72`).
- **Mutantes em memória:** restaurar `timezone.now()` reproduz a primeira divergência. Recolocar o nome removido reproduz a segunda.

Diff entregue na cópia, sem commit. Teto respeitado, com uma linha acrescentada no teste e zero na lista. [nao verificado]

Suíte e banco não executados. Certificação pendente pelo Code. [nao verificado]

## 02/01 06:44 · sessao f834822e7e96 · - · - · origem=Ronald (tmux)

- **1658 O184 — FECHAR.** Função removida em 25/10, com lápide e testes, pela CASA-ESCALA-E4. Contador vigente usa previsto diário e exclui intermitentes. `app/escala/utils.py:2324-2327`, `app/escala/services/previsto_cego.py:208-278`.
- **1675 O201 — ESPERA PALAVRA.** Regra 2 continua lendo prosa em diversos contratos, mas já houve migração na escala. Instrumento aguarda ordem própria. `app/chamados/tests/test_contract_juiz_chamado.py:39-40`, `app/escala/tests/test_contract_juiz_escala.py:217-219`, `app/docs/BACKLOG.md:694-695`.
- **1699 O248 — JA FAZ.** Absorvida pela O258, com autoridade registrada e os dois leitores migrados. `app/docs/CORTES.md:62`, `app/core/juizes.py:247`, `app/ponto/turnos.py:2135-2226`, `app/ponto/services/flip_auto.py:292`, `app/ponto/supra_juiz.py:330-334`.
- **1715 C7 — JA FAZ.** Fechamento único, portas de exceção, silêncio sem absolvição, vigia do acervo e escritores cercados. `app/chamados/models.py:2154-2186`, `app/colaboradores/services/desligamento.py:270`, `app/chamados/services/competencia_trancada.py:223-227`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:61-68`.
- **1733 — ESPERA PALAVRA** para unificação residual dos emissores; item 3, item 4, prazos, vínculo do dia e selfie já fazem. Texto do push segue antigo, sem enunciado aprovado. `app/docs/PROMPTS.md:1435`, `app/docs/CORTES.md:94-96`, `app/config/crons.py:2224-2242`, `app/ponto/management/commands/processar_alertas_avancados.py:251`.
- **1769 O264 — JA FAZ.** Dobra intermitente corrigida pela S6 em 18/11, sob aval específico. `app/docs/BACKLOG.md:2567`, `app/docs/PROMPTS.md:2535-2536`, `app/ponto/motor_calculo_v2.py:4061-4075,1087-1098`, `app/ponto/tests/test_s6_intermitente_feriado.py:119-151`. Trabalho futuro do motor novo pertence à O280.

Consultas exatas, campos dos modelos e exemplos sintéticos foram enviados ao agente principal. Resultados de dezembro/janeiro em produção permanecem [nao verificado]. Nenhum arquivo foi alterado ou teste executado. [nao verificado]

## 02/01 06:43 · sessao b14e2d52ac01 · IMPORT-TARDIO-PREMISSA-DO-TOPO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: corrigir o fecho dos módulos já carregados | onde: bin/import_tardio_contra_o_ar.py:208

### 1. Corrida sem argumento

- Mesmos imports examinados, mesma saída e mesmo rc, por comparação estática com o diff. A execução comparativa direta ficou [nao verificado]. `bin/import_tardio_contra_o_ar.py:229-300`.
- `_nomes_de_topo` ganhou cache ilimitado. A chave é o texto da fonte e nenhum consumidor altera o conjunto retornado. O resultado permanece equivalente. `bin/import_tardio_contra_o_ar.py:104-133,262-276`.
- A função chamada `_le_do_ar` na pergunta chama-se `_fonte_no_ar` no arquivo. Com dicionário comum, trocar a indexação por `.get()` preserva inclusive valores `None`. No modo novo, a ausência no cache imutável encerra a busca sem consultar o Git. `bin/import_tardio_contra_o_ar.py:145-151,199-200`.
- A volta intermediária e as duas chamadas antigas do selo continuam sem argumento. A montagem manda rodar o próprio selo, cujo bloco novo exercita o argumento. `bin/volta_intermediaria.sh:71`, `bin/tests/test_import_tardio_contra_o_ar.sh:23,37,59`, `app/docs/CORTES.md:4123`.

### 2. Falso verde — BLOQUEIO 1 [nao verificado]

O fecho parte corretamente do topo velho, mas usa o **corpo novo das funções dos módulos já carregados**. O servidor conserva o corpo velho. `bin/import_tardio_contra_o_ar.py:207-208`.

Contraexemplo estático usando uma porta real desta cópia:

- O upload de foto do core importa `api.foto_recebida` dentro da função. A UI tem o mesmo import. `app/api/views_core.py:821,842`, `app/api/views.py:848,869`.
- Tome a cópia atual como o ar. Na próxima peça, suba esses dois imports ao topo e faça `foto_recebida` importar um nome recém-criado em `chamados.models`.
- O conferente descartará os novos imports de topo dos dois módulos já carregados. Perderá a aresta que alcançava `foto_recebida`. O core velho continuará executando o import interno e poderá ler `foto_recebida` novo, que encontrará `chamados.models` velho. `bin/import_tardio_contra_o_ar.py:202-208,215-218`.

O contraexemplo usa uma rota existente, `app/api/urls_core.py:8`. Sua execução e ocorrência em produção estão [nao verificado].

A mesma falha produz o vermelho inverso: acrescentar um import dentro de `api_upload_foto` que só existe na versão nova fará o conferente acusar uma instrução que o worker velho ainda não executa. `bin/import_tardio_contra_o_ar.py:215-216`, `app/api/views_core.py:821-845`.

A docstring declara expressamente três limites: argumento novo, método novo e import montado por texto. O defeito acima está fora desses limites. `bin/import_tardio_contra_o_ar.py:17`.

### 3. Falso vermelho

- **TYPE_CHECKING:** `chamados/services/fio.py` importa `DiaDoTurno` somente para tipagem. O grafo considera essa aresta executável. Se o nome faltar no ar, pode acusar um import que nunca será executado. `app/chamados/services/fio.py:226-228`, `bin/import_tardio_contra_o_ar.py:168-174`. Commit afetado [nao verificado].
- **ImportError:** se `PushSubscription` faltar, o próprio código devolve `{'ok': False, 'motivo': 'pywebpush_ausente'}`. O conferente pode anunciar um 500 que esse trecho trata. `app/chamados/push_utils.py:12-18`, `bin/import_tardio_contra_o_ar.py:275-298`. Ausência histórica do símbolo [nao verificado].
- **Apelido:** `from . import views_core as views` resolve corretamente `api.views_core`. O grafo usa `a.name` e o exportador reconhece `a.asname`. `app/api/urls_core.py:5`, `bin/import_tardio_contra_o_ar.py:122-124,172-187`.
- **Submódulo:** `from chamados.services import nota as _nota` está coberto pela busca do arquivo e pelo filtro de submódulos lidos tarde. `app/chamados/views.py:32`, `bin/import_tardio_contra_o_ar.py:136-142,218,275-276`.
- **Reexporte em `__init__`:** o explícito é reconhecido, inclusive com apelido. O reexporte por `import *` não é expandido. Um caso de produção nesta cópia ficou [nao verificado]. `bin/import_tardio_contra_o_ar.py:122-124`.

### 4. Servidor sem entrada

O caminho existe. `_commit_no_ar` aceita qualquer commit fornecido pelo ambiente. `_fecho` descarta sementes ausentes e mantém as demais raízes. Basta um dos fechos ser preenchido para passar pela guarda. `bin/import_tardio_contra_o_ar.py:48-55,189-212`.

A existência de um commit real do ar sem uma dessas entradas ficou [nao verificado]. Fila já registrada. [nao verificado]

### 5. Selo e tetos

- O dado demonstra que os sete defeitos plantados foram rejeitados e as duas curas passaram. `x_3_defeitos.txt:1-9`.
- **Mutante sobrevivente:** ignorar todos os imports relativos, acrescentando `and not n.level` ao ramo de `ast.ImportFrom`. Os casos do selo usam imports absolutos. Essa mutação comprometeria a entrada real do core. `bin/import_tardio_contra_o_ar.py:172`, `bin/tests/test_import_tardio_contra_o_ar.sh:50-73`, `app/api/urls_core.py:5`.
- O selo também deixa passar o bloqueio 1. Nenhum caso troca um import interno velho por um import de topo novo no módulo carregado. `bin/tests/test_import_tardio_contra_o_ar.sh:64-73`.
- **Tetos pelo diff fornecido:** instrumento **90/90** linhas acrescentadas, selo **30/45**. A contagem diretamente contra `f600735826` ficou [nao verificado], pois a cópia não contém o histórico Git.

### 6. Mensagem e texto

A peça 2 foi acusada conforme anunciado. `x_2_pecas.txt:2`. Os 48 verdes históricos estão [nao verificado].

Ficaram falsas ou incompletas as afirmações de que a pergunta é exata, examina apenas imports internos e que toda acusação representa um 500 agendado. `bin/import_tardio_contra_o_ar.py:10-17,125-129,294`.

### Fila — 6 itens

1. Respeitar os imports sob `TYPE_CHECKING`. `app/chamados/services/fio.py:227-228`.
2. Considerar o tratamento de `ImportError`. `app/chamados/push_utils.py:14-18`.
3. Exigir a entrada de cada servidor no commit do ar. `bin/import_tardio_contra_o_ar.py:206-212`.
4. Cobrir imports relativos no selo. `bin/tests/test_import_tardio_contra_o_ar.sh:50-73`.
5. Corrigir as promessas da docstring e da mensagem de erro. `bin/import_tardio_contra_o_ar.py:10-17,294`.
6. Conferir a contagem do anexo: aparecem 32 peças, sendo duas vermelhas e 30 verdes. `x_2_pecas.txt:1-33`.

Nenhum arquivo alterado.

## 02/01 06:43 · sessao fc6a9b3c49d2 · - · - · origem=Ronald (tmux)

| BACKLOG | Saída | Motivo | Prova |
|---|---|---|---|
| 1770 O265 | LISTA AO DP | Foto reage a fatos, resíduos já destinados ao DP | `app/docs/CORTES.md:1045`, `app/docs/BACKLOG.md:2670` |
| 1851 Controle | ESPERA ! | Ensaio causal ausente; depende de retificação e medida autorizada | `app/chamados/management/commands/materializar_passivo_validado.py:54`, `app/docs/LEIS.md:67` |
| 1855 Praça | JA FAZ | Praça histórica sai do vínculo do dia | `app/core/regua_cct.py:385` |
| 1860 Packer | FECHAR | Ato único de deploy, truncamento em produção não demonstrado | `app/config/crons.py:1394` |
| 1892 R6 | JA FAZ | Selo confronta frase e declarações com juiz | `app/core/tests/test_selo_r6_frase_do_juiz.py:21` |
| 1895 Tranca | JA FAZ | Contador e opção removidos, selo impede retorno | `app/ponto/services/fechamento.py:1945`, `app/ponto/tests/test_tranca_sem_efeito_nao_e_defeito.py:19` |

Todas as referências, medidas históricas, sondas e ressalvas foram encaminhadas ao agente principal. Impacto de janeiro e dezembro em produção permanece [nao verificado]. Nenhum arquivo foi alterado.

## 02/01 06:43 · sessao 216853270c45 · - · - · origem=Ronald (tmux)

- **1896 — JA FAZ.** A órfã é encerrada pelo evento da célula, quando sua própria lâmpada acende e as guardas permitem. O comando antigo só vigia. Histórico de 28/10 de 116 carimbos indevidos entre 287. Nova incidência [nao medido]. Teto zero. `app/chamados/reconciliador.py:1372`, `app/ponto/management/commands/reconciliar_perguntas_orfas.py:11`.
- **1901 — JA FAZ.** O supra-juiz recebe o julgamento da janela. O caso sintético de 15/06 às 19h, observado dia 16 às 06h, permanece aberto corretamente. Histórico de 25/10 de 16 dias correntes acusados e zero passados alterados. `app/ponto/management/commands/supra_juiz.py:118`, `app/ponto/tests/test_c1_dias_encerrados.py:48`, `app/docs/BACKLOG.md:1901`.
- **1917 — FECHAR.** A medição de 26/10 registrou zero regravados depois das curas, com a ressalva histórica do chamado #29292. O contador canônico continua disponível. Atual [nao medido]. `app/docs/BACKLOG.md:1917`, `app/chamados/services/vigia_loop.py:71`.
- **1940 — ESPERA PALAVRA.** A linha original está arquivada. A dívida relacionada à cobrança na virada está congelada desde 29/12, após esgotar o teto e encaminhar 16 pessoas ao DP. A guarda ainda usa datas civis. Reabertura depende de Ronald. `app/docs/BACKLOG.md:1940`, `app/docs/BACKLOG.md:1951`, `app/chamados/services/disputa_emissao.py:787`, `app/docs/CORTES.md:3695`, `app/docs/CORTES.md:3750`.

Consultei os modelos e encaminhei ao agente principal as sondas de somente leitura e suas limitações. Nenhuma obra independente abre neste grupo.

## 02/01 06:42 · sessao 2b20c2d54c27 · - · - · origem=Ronald (tmux)

- 1479 JA FAZ. `bin/arvore_hash.sh:25-28`, `bin/pre-push.sh:65-75`.
- 1485(1) JA FAZ a lavratura paralela. A troca ficou no motor novo O280, `app/ponto/services/fechamento.py:1497,1519-1524,1554`, `app/docs/CORTES.md:3926`.
- 1485(2) JA FAZ. `bin/gerar_avais.py:63-85`.
- 1485(3) JA FAZ. `app/templates/ponto/gestao_he.html:73-85`.
- 1485(4) JA FAZ. `app/chamados/rotulos.py:114-153`.
- 1485(5) JA FAZ. Mesma prova de 1479.
- 1485(6) FECHAR. Censo 42/1.516 colab-mês e DIFF emp3 zero, `app/docs/RELATO-ARQUIVO.md:26245-26268,22868-22886`.
- 1485(7) LISTA AO DP. Pautas e decisões históricas já registradas, `app/docs/BACKLOG.md:1478,1488-1489`.
- 1485(8) JA FAZ. `bin/hook_stop_fila1.py:157-188,288-324`.
- 1494 FECHAR. `bin/esteira_classes.py:51-72`, `app/docs/BACKLOG.md:1494`.
- 1495 JA FAZ. `bin/trava_a_vazia.sh:22-65`, `bin/placar_code.sh:350-355`.
- 1547 FECHAR, medida absorvida pela 1548. `app/docs/RELATO.md:10010,5814,5841`.
- 1548 ESPERA PALAVRA, defeito confirmado. `bin/rc_sem_colher.py:431-444,643,663,717-725`, `app/docs/RELATO.md:1658,5824`. O POUSO retira definitivamente a obra da cabeça OCIOSA? `app/docs/CORTES.md:2524,2530` não responde essa pergunta.
- 1550 FECHAR pelo teto gasto. `app/docs/BACKLOG.md:1550`, `bin/suite_impacto_host.sh:23,29-30,56-69`, `app/docs/CORTES.md:1640-1649`.

## 02/01 06:42 · sessao bcb6e89e45bb · - · - · origem=Ronald (tmux)

- **1530 — ESPERA !**. O defeito de escrita foi curado pela validação e pela constraint `NOT VALID`, que preserva o passivo. Em 25/09 eram 62 vínculos, 58 invisíveis à competência 09, 40 alteravam previsto. A migration registra 53 remanescentes, 43 cruzando exportadas. Corrigir pela porta de reparo existente, com DIFF e autorização. Teto 0 voltas. [app/colaboradores/services/vinculo.py:656–778](app/colaboradores/services/vinculo.py:656), [app/escala/migrations/0041_ec_vigencia_not_valid.py:3](app/escala/migrations/0041_ec_vigencia_not_valid.py:3), BACKLOG:1530, LEIS:72,127.
- **1534(a/b) — LISTA AO DP**. A porta ainda recusa encerrar vínculo futuro e registra o caso, mas regenera células futuras existentes quando encerra vínculo já iniciado. A obra absorvente foi encerrada explicitamente em 23/12, com 214 células de quatro pessoas destinadas ao DP. Teto zero. app/colaboradores/services/vinculo.py:761–778,963–973; CORTES:1612–1617; BACKLOG:1532–1534.
- **1567 — JA FAZ / ESPERA ! para passivo**. Pouso confirmado em 07/12 05:31, `703fa07b3`. O contador lê a porta efetiva da tarefa. A cura consulta o juiz `_fora`, preserva o furo com fato para o DP e protege competência fechada. As 99 células de 34 pessoas medidas em setembro são históricas; zero atual [nao verificado]. Passivo requer aval. RELATO:7720; app/chamados/services/furo_sem_canal.py:44–115; app/ponto/services/cartorio.py:1310–1331,1642,1753,1783; BACKLOG:1567.
- **1618 — JA FAZ / LISTA AO DP**. A C14 e a pauta com prazo já existem, inclusive para batida posterior ao desligamento. Em 17/12, oito pessoas e 33 dias. Teto 0. app/escala/services/previsto_cego.py:127–205; app/escala/services/cadastro_realidade.py:790–805; app/chamados/services/fabrica_da_celula.py:409–450; BACKLOG:3456.

Sondas e referências específicas dos fechadores foram encaminhadas ao agente principal. Nenhum arquivo alterado.

## 02/01 06:42 · sessao e3b67601d5b9 · - · - · origem=Ronald (tmux)

- **1589 O86 — FECHAR.** Diagnóstico corrigido em 27/09. Dos 833 turnos abertos, somente 16 tinham saída órfã seguinte, todas 27–96h depois. Col349, 14/09, 06:59 E, 13:57 S, 14:02 E permanece aberto corretamente. Juiz e selo em `app/ponto/turnos.py:1028-1104` e `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:71`. PIRÂMIDE, teto 0.
- **1602 O81 — JA FAZ.** Ata agregada histórica deixa a competência corrente intacta. Em 28/09, 96/205 passaram a 0 usuários do builder, sem alteração financeira. Contador e recorte em `app/ponto/services/espelho.py:518,558,604-611`, `app/folha/porta_export.py:570-571,726`, `app/docs/BACKLOG.md:1352`. Teto 0.
- **1663 O189 — FECHAR.** Medição concluída em 04/10, 73/73 mudaram veredito na simulação, zero alteraram TXT. Lei final determina palavra na tela e zero declarado no juiz. `app/docs/RELATO-ARQUIVO.md:37476-37510`, `app/docs/LEIS.md:130-131`, `app/ponto/supra_juiz.py:277,597-619`. Teto 0.
- **1711 BUG-SOBRA-TIPO-TROCADO — JA FAZ.** Col190, 26/09, 07:00 E, 18:54:26 E, 18:55:54 S passou de 1 a 715 minutos. Classe 3→0 em 15/10. `app/docs/BACKLOG.md:1711`, `app/escala/utils.py:1826-1853`, selo `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:138`. Cruza PIRÂMIDE/O280, teto 0.
- **1730 CONTADOR-PAREADOR-X-CELULA — JA FAZ.** Vigia existe, com 12 bordas/10 pessoas na competência 11 em 25/10. D2 residual depende de medição atual. `app/ponto/services/vigia_pareador_celula.py:42-116`, `app/docs/RELATO-ARQUIVO.md:50519-50531`, `app/escala/utils.py:2081-2145`. Cruza PIRÂMIDE, teto 0.

Arquivo das obras fechadas pelo corte `app/docs/CORTES.md:1094`. Sondas de leitura e campos confirmados enviados ao coordenador. Dezembro/janeiro [nao medido], produção atual [nao verificado].

## 02/01 06:42 · sessao 33de341de268 · - · - · origem=Ronald (tmux)

O134 é registro fechado em `app/docs/BACKLOG.md:1606`. A dívida atual de turno e R6 tem destino explícito. Dezessete lugares vão para O280, seis esperam palavra do Ronald. O corte de 29/12 mantém o placar em 19/20 e proíbe abrir esses seis por conta própria. `app/docs/CORTES.md:3746-3755`, `app/docs/RELATO.md:29208-29220`.

| Linha | Item | Saída | Prova |
|---|---|---|---|
| 1606 | 1, pareamento | JA FAZ | `app/ponto/turnos.py:1191,1307,2092` |
| 1606 | 2, ausência | JA FAZ | `app/core/contratos_estruturais.py:250-262` |
| 1606 | 3, escala | JA FAZ | `app/core/contratos_estruturais.py:449-456` |
| 1606 | 4, R3/R6 | FECHAR | `app/core/placar_estrutural.py:149-191,436-458` |
| 1606 | 5, folha | JA FAZ | `app/core/contratos_estruturais.py:358-379` |
| 1606 | 6, batida | JA FAZ | `app/core/contratos_estruturais.py:380-393` |
| 1606 | 7, chamado | JA FAZ | `app/core/contratos_estruturais.py:265-275` |
| 1630 | Marcador | JA FAZ | `bin/tests/test_hook_nao_cobra_congelado.sh:105-161` |
| 1656 | Suite travada | JA FAZ | `bin/suite.sh:835-897` |
| 1659 | Diff contra AR | FECHAR | `app/docs/RELATO.md:9989,9928` |
| 1659 | `--forcar` | FECHAR | `bin/deploy.sh:126-130` |
| 1660 | Lei protege sítio | JA FAZ | `bin/pre-push.sh:12-16`, `bin/tests/test_lei_protege_sitio.sh:158-213` |

A remoção integral da janela de autenticação foi autorizada em 06/12 e pousou no mesmo dia. `app/docs/PROMPTS.md:3564`, `app/docs/RELATO.md:9928`. O corte anterior de novembro está em `app/docs/CORTES.md:888`. Registro do corte de dezembro nesse arquivo [nao verificado].

Recorrência dos defeitos de instrumento desde 01/12 [nao verificado]. Nenhuma obra independente abre neste recorte.

## 02/01 06:42 · sessao e69397da8c4e · - · - · origem=Ronald (tmux)

- **1473:** pontualidade curada, JA FAZ. Segundo defeito, previsto divergente, FECHAR pela medição registrada em 01/01. Realizado incoerente exige estratificação pelo juiz do turno, com eventual caso na O280. Teto 0 para obra independente. `BACKLOG.md:1473,1475,1329`, `ponto/motor_calculo_v2.py:1307,1333`, `ponto/services/dia_pago.py:386`, `LEIS.md:102,113`.
- **1477:** FECHAR. Troca explicitamente descartada em 01/10. Passivo de vigência pertence à O50 e exige `!`. `BACKLOG.md:1477`, `colaboradores/services/vinculo.py:656,864`.
- **1488:** LISTA AO DP. Pauta 908 já aberta, decisão de cadastro pendente. O juiz identifica corretamente o defeito da folga. `BACKLOG.md:1488`, `escala/models.py:1524`, `LEIS.md:124`.
- **1520:** JA FAZ para os itens 1–3. FECHAR a fronteira FM/tranca pela lei da O44; são perguntas de escopos distintos, e as 1.994 perguntas antigas permanecem como história. `CORTES.md:723,726,727`, `chamados/juizes.py:2364,2406`, `ponto/janelas.py:66,87`.
- **1521:** JA FAZ. Relatório recolhido, ação HTMX, encerramento e foco no próximo item. 44 testes e smoke registrados em 02/10. Teto 0. `BACKLOG.md:1521`, `templates/chamados/partials/modal_fio.html:533`, `chamados/services/fio.py:1018`, `chamados/views.py:1153`.

As sondas exatas e respectivas ressalvas foram encaminhadas à consolidação. Produção atual [nao verificado].

## 02/01 06:42 · sessao 1a5fb0405318 · - · - · origem=Ronald (tmux)

- 1551 — **ESPERA PALAVRA**. Defeito ainda presente em `bin/rc_sem_colher.py:650`. Espera de 12/12, 10:31–22:05, comprovada no BACKLOG:1551 e RELATO:11236. `CORTES.md:1050` manda registrar o destino runner sem construir nem fechar. Autoriza essa fatia da ESMERIL?
- 1553 — **JA FAZ**. Regra pousada em `.claude/skills/relato-e-pendentes/SKILL.md:33-39`, RELATO:7223.
- 1554(1) — **JA FAZ**. Pouso da regra, RELATO:7223. [nao verificado]
- 1554(2) — **JA FAZ**. `CLAUDE.md:163-176,352-357`, `bin/mao_unica.py:254-293`. Adesão medida atualmente [nao verificado].
- 1558 — **JA FAZ**, absorvida pela ACORDA-NA-PORTA-USO, BACKLOG:2599, RELATO:15675,15737. `bin/colher_rc.py:108-125` e `bin/rc_sem_colher.py:577-600`. Recorrência atual [nao verificado].
- 1569 — **FECHAR**. BECO pousada 07/12 05:31, RELATO:7720, dinheiro zero movido nas três competências, RELATO:7694.
- 1570(1) — **FECHAR**. CURA pousada 06/12 23:17, RELATO:7665. Falha desfaz segmento, `app/colaboradores/services/vinculo.py:367-378`.
- 1570(2) — **FECHAR**. EXPIRAÇÃO pousada 07/12 05:33, RELATO:7721. Juiz único registrado em `app/core/juizes.py:221` e implementado em `app/ponto/turnos.py:2461-2489`.

Nenhuma obra independente abre entre estes itens.

## 02/01 06:39 · sessao d9b2fea496e8 · ENTRADA-LOTE87-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

O anexo informa 15 linhas do BACKLOG. A classificação definitiva exige conferir os arquivos da cópia, inclusive os modelos, os cortes vigentes e as implementações posteriores. [nao verificado]



## 02/01 06:39 · sessao a585e99ca84f · ENTRADA-LOTE87-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: [nao verificado]

A leitura do commit não foi executada. Assim, não há fundamento para declarar obra aberta, confirmar as consultas pelos modelos ou emitir pedido de construtor. [nao verificado]

O anexo contém 16 linhas, com registros históricos de fechamento, absorção e pendências. A situação atual de cada uma permanece [nao verificado].

## 02/01 06:39 · sessao 6efff2db17e4 · BO-354 · sonda · origem=Code

RESUMO: achado | fila 2 | proximo: lista ao DP e conferir o pareamento dos 12 sem par | onde: app/chamados/reconciliador.py:1361

### 1. As causas

**Há 12 perguntas de marco especial e cinco de marco nominal.** Elas obedecem a caminhos diferentes de encerramento. `app/chamados/juizes.py:1054-1066`

- **A — Casos 4, 5, 6, 8, 10, 11, 13 e 15.** A última lâmpada é S, mas a batida gravada é E. O caso 8 tem também a entrada invertida e o 6 tem inversões na pausa. Todos têm origem `batida_sem_par`. Dado raspado, causalidade do pareamento [nao verificado].
- **B — Casos 1, 2 e 14.** Falta exclusivamente a volta da pausa. Deveria ser perguntado `intervalo_volta`. `app/ponto/marcos.py:86-87`
- **C1 — Casos 3, 12, 16 e 17.** Todas as lâmpadas acesas, inclusive a saída com tipo real S. O caso 12 tem inversões anteriores. A ata registra `batida_sem_par`, mas o dado não traz as sobras nem o pareamento que justificaram essa lavra. [nao verificado]
- **C2 — Caso 7.** Todas as lâmpadas acesas, pergunta nominal, disputa fechada e veredito `cobrado`. Esse veredito ainda pertence aos que acusam. `app/escala/models.py:2066-2067`
- **D — Caso 9.** Entrada apagada, saída acesa com tipo real E. Pela ata, o marco nominal a cobrar é a entrada. `app/ponto/marcos.py:78-81`

### 2. Quem escreve e quem mantém viva

**A e C1:** o cartório recebe a indicação de turno aberto, lavra `batida_sem_par` e o repasse cria a pergunta especial. `app/escala/orfa_classe.py:48-55`, `app/ponto/services/cartorio.py:842-851`, `app/chamados/services/disputa_emissao.py:1331-1338`

É desenho deliberado. A regra admite furo sem par mesmo com todas as lâmpadas nominais acesas, quando o realizado é inferior ao previsto. `app/docs/CORTES.md:1007`, `app/ponto/supra_juiz.py:373-386`

O lastro especial permanece falso enquanto existir o marcador correspondente na ata. A pergunta deve viver se esse furo estiver comprovado. `app/ponto/services/lastro.py:165-177`

A inversão do tipo merece conferência porque o pareador já prevê que o papel da ata prevaleça sobre o tipo gravado. `app/ponto/turnos.py:1200-1215`

**B, C2 e D:** são nominais. A fábrica pela ata já conhece os motivos corretos, mas o repasse por episódio ainda pode emitir o motivo de `classificar_falta` antes de complementar pela ata. `app/chamados/services/fabrica_da_celula.py:52-74`, `app/chamados/services/disputa_emissao.py:1377-1392`

Não há histórico da ata no nascimento dessas cinco perguntas. Qual emissor as criou e se o marco já estava aceso naquela hora são [nao verificado].

**O ponto comum aos 17:** o juiz exige `materializada` para encerrar pela lâmpada acesa. Sem carimbo, encontra o veredito acusador e devolve VIVA em `app/chamados/juizes.py:1673-1680`. O lote chama esse mesmo juiz em `app/chamados/juizes.py:2889-2898`.

Nas cinco nominais há um agravante comprovado: todas estão em disputas fechadas. O consumidor que carimba perguntas satisfeitas seleciona exclusivamente disputas abertas. `app/chamados/reconciliador.py:1356-1363`

### 3. Quem vê e o que segura

- **Aplicativo:** os 12 casos especiais são pendentes. Os cinco nominais ficam no histórico das perguntas vivas, pois suas disputas estão fechadas. `app/chamados/services/pergunta_no_app.py:119-131`
- **Robô de alerta:** seleciona disputas abertas e pode avisar nos 12 especiais. O serviço de cobrança também usa os pendentes do aplicativo. Entrega efetiva dos avisos [nao verificado]. `app/ponto/management/commands/alertar_disputas_pendentes.py:33-64`, `app/chamados/services/cobranca.py:45-48`
- **Resolver:** julga as perguntas associadas ao chamado pelo mesmo C6, inclusive quando procura perguntas de outro dia do chamado. A exposição de cada cartão específico é [nao verificado]. `app/chamados/services/resolver_caso.py:505-518`
- **Folha:** B tem a isenção L-033, que permite pagar quando falta somente a pausa. Os outros 14 apresentam vereditos potencialmente retentores. A retenção efetiva e o dinheiro calculado são [nao verificado]. `app/folha/export.py:1363-1406`, `app/folha/export.py:1492-1499`, `app/folha/export.py:1563-1567`

### 4. Se a pessoa responder

A hora passa pelo C6, é gravada por `DecisaoPergunta.registrar` e fica aguardando validação. `app/api/views.py:2609-2639`, `app/chamados/services/disputa_emissao.py:1748-1752`

Como os 17 dias ainda acusam, a simples concordância da hora com a lâmpada não encerra a pergunta respondida. `app/chamados/juizes.py:1592-1596`

Na validação, o materializador deriva o tipo pelo marco, procura batida existente, verifica paridade e pode chamar `registrar_batida`. `app/chamados/services/materializacao.py:540-556`, `app/chamados/services/materializacao.py:1616-1637`, `app/chamados/services/materializacao.py:1753-1763`

- A: declarar o horário da batida gravada como E pode gerar colisão com o S pretendido.
- B, C2 e D: pode reutilizar uma batida existente, recusar ou plantar outra, conforme a hora e o contexto do chamado.
- C1: o mesmo mecanismo depende do lastro especial e das demais batidas.

O resultado individual depende da resposta e do conjunto completo de batidas [nao verificado]. As opções Falta e Atestado seguem diretamente ao materializador de ausência. `app/chamados/services/disputa_emissao.py:1779-1782`

### 5. Menor cura na origem

- **A e C1:** conferir primeiro o resultado de `realizado_do_dia` que alimentou a lavra. Se houver erro, corrigir sua origem. O teste existente exige furo especial com premissa válida e o rejeita quando ela inexiste. Tamanho da correção [nao verificado]. `app/escala/utils.py:2234-2249`, `app/ponto/tests/test_atela_pergunta_sem_par.py:77-100`
- **B, C2 e D:** testar a inclusão das disputas fechadas no consumidor de perguntas satisfeitas, usando a porta `encerrar_fantasma` existente. Estimativa de 1–3 linhas de produto e 15–25 de teste [nao verificado]. `app/chamados/reconciliador.py:1361`, `app/chamados/models.py:4154-4162`, `app/chamados/tests/test_orfas_pelo_evento.py:96`
- **Nascimento de B e D:** se comprovado que nasceram com a ata já lavrada, fazer os dois caminhos do repasse respeitarem os faltantes retornados pela ata. Estimativa de 6–12 linhas de produto e 25–40 de teste [nao verificado]. `app/chamados/services/disputa_emissao.py:1381-1392`, `app/chamados/services/disputa_emissao.py:1413-1424`, `app/chamados/tests/test_fabrica_pela_ata.py:53`
- Preservar a exigência do carimbo no C6. Existe teste explícito dessa decisão. `app/chamados/tests/test_bug117_marco_no_espelho.py:137-143`

A mudança no consumidor evita tocar `juizes.py`, arquivo da PIRAMIDE-DOS-JUIZES. Cruza o domínio da O261. Uma alteração no pareador exige coordenação com O280 e AEJ-GERADOR. Sobreposição exata das alterações em andamento [nao verificado]. `app/docs/BACKLOG.md:1713`, `app/docs/BACKLOG.md:1785`, `app/docs/BACKLOG.md:2436`, `app/docs/BACKLOG.md:2940`

### 6. A conta

Contagem do anexo em **perguntas / pessoas / datas distintas**. A identidade foi retirada, portanto algumas quantidades de pessoas só admitem limites. [nao verificado]

| Causa | 12/2026 | 01/2027 |
|---|---:|---:|
| A | 7 / 6–7 / 7 | 1 / 1 / 1 |
| B | 2 / 2 / 2 | 1 / 1 / 1 |
| C1 | 2 / 1–2 / 2 | 2 / 2 / 2 |
| C2 | 1 / 1 / 1 | 0 |
| D | 1 / 1 / 1 | 0 |
| **Total perguntas** | **13** | **4** |

Saída proposta: A e C1 ao DP para conferir os pares e minutos. B para cobrar somente a volta da pausa. C2 para encerrar a pergunta satisfeita e rejulgar o chamado. D para conferir a entrada. Nenhuma causa isolada alcança dez pessoas neste recorte. Dinheiro errado [nao verificado]. `app/docs/CORTES.md:1331`

### 7. O emissor original da BO-354

O defeito potencial continua no código: `detectar_bloqueio_turno_orfao` chama `parear_turnos` sem alimentar os papéis da ata. Nessas condições o pareador usa o tipo gravado. `app/ponto/utils_turno_orfao.py:28-32`, `app/ponto/turnos.py:1214-1215`

O detector ainda acrescenta `orfao_14h` e a API encaminha o motivo à emissão. `app/chamados/detector_anomalias.py:29-53`, `app/api/views_core.py:752-762`

Os 12 especiais têm outro escritor identificado. Das cinco nominais, nenhuma pode ser atribuída com certeza ao emissor original. Também não se pode confirmar emissão errada recente com este dado. [nao verificado]

A BO-354 permanece congelada conforme a linha do anexo, também localizada em `app/docs/BACKLOG.md:1334`.

## 02/01 06:23 · sessao ab651c3f8039 · ENTRADA-LOTE85-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/PROMPTS.md:3502

**ENTRADA-LOTE85-0201 — 02/01/2027**

O critério vigente exige bug provado travando a fila para abrir instrumento novo. A existência de um mutante sobrevivente, sozinha, não satisfaz esse corte. `app/docs/PROMPTS.md:3502`

**Respostas comuns às perguntas (2)–(6)**

- B — Dano ou bloqueio desde 01/12/2026 [nao verificado] para todos os itens, salvo 1211, cuja cura já pousou. Os logs citados não estão disponíveis [nao verificado]. [nao verificado]
- (3) — As saídas existentes são os selos, avisos e registros indicados na tabela. Aplica-se o encerramento pela `CLAUDE.md:267-283`.
- (4) — Pelos arquivos identificados, nenhum instrumento cruza diretamente as obras guardadas. Exceção de leitura indireta no piloto 1225, indicada abaixo. Dependências adicionais [nao verificado].
- (5) — Teto de **0 voltas de construção** para todas as saídas propostas. Nenhuma exige alteração de motor, exportada, escala, vínculo ou migration. `app/docs/CORTES.md:1208`, `app/docs/LEIS.md:67`
- (6) — FOCO-PRODUTO-V2-1312-0225 esperava três pousos, cumpridos em 13/12 às 14:22. Permanecem o corte FIM-DAS-FERRAMENTAS e as exceções expressamente autorizadas. `app/docs/PROMPTS.md:3870,3502`, `app/docs/RELATO.md:11044-11045`, `app/docs/CORTES.md:3510,4267,4296,5157`

**Tabela de decisão.** A coluna BACKLOG refere-se a `app/docs/BACKLOG.md`. As sondas são propostas de medição, sem execução nesta leitura.

| BACKLOG | Item | A / (0)–(1): situação no commit | (2) Medida ou sonda mínima | Saída | Motivo | [nao verificado]
|---|---|---|---|---|---|
| 1042 | Hora de lista/log | Sim. Selo só lê títulos do RELATO. Mãe fechada em 11/12. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33-54,75-85`, `app/docs/BACKLOG.md:1041` | 3 reincidências em 01/11, BACKLOG:1042. Sonda: horários contra publicação. | FECHAR | Obra-mãe encerrada, dano recente sem prova. |
| 1063 | Opus cancelado | Não. Conta handback REPROVADO. `bin/disjuntor.py:880-895,1467-1468` | 1 disparo em 17/11, BACKLOG:1063. | JA FAZ | Cancelamento sem veredito não alimenta contador. |
| 1064 | Frase/número | Não. Igualdade da frase inteira FP/FR. `bin/tests/test_recusa_estado.sh:137-186` | [nao medido]. Sonda: divergência frase/contador. | JA FAZ | Selo compara frase completa. |
| 1065 | Saída escondida | Sim. Descarte de saída permanece. `bin/tests/test_recusa_estado.sh:230` | [nao medido]. Sonda: falhas com motivo oculto. | FECHAR | Falha diagnóstica sem bloqueio recente comprovado. |
| 1066 | Dois relógios | Parcial. Recusas compartilham dia; outros placares releem relógio. `bin/gerar_estado.py:80,250-256,275-280,407` | Igualdade host/container anotada em 17/11, :250. Sonda: virada do dia. | FECHAR | Caminho principal corrigido; dano residual sem prova. |
| 1067 | Reatribuição AST | Não para Assign comum. Igualdade e uma atribuição exigidas. `bin/tests/test_recusa_estado.sh:33-47` | [nao medido]. Sonda: mutante de reatribuição. | JA FAZ | Reatribuição comum coberta. |
| 1068 | 1. `hoje` reatribuído | Sim, lacuna do selo. Código corrente recebe dia único. `bin/tests/test_recusa_estado.sh:39-47`, `bin/gerar_estado.py:251-256,407` | Mutante rc=0 em 17/11, BACKLOG:1068. | FECHAR | Lacuna sintética sem dano recente provado. |
| 1068 | 2. Walrus | Sim. Selo inspeciona Assign, não NamedExpr. `bin/tests/test_recusa_estado.sh:39-47` | Mutante rc=0 em 17/11, BACKLOG:1068. | FECHAR | Lacuna sintética sem dano recente provado. |
| 1069 | 3. Dict | AST permissiva; hash protege alteração. `bin/tests/test_recusa_estado.sh:57-83` | [nao medido]. Sonda: dict alterado. | JA FAZ | Guarda existente já impede alteração. |
| 1069 | 4. Esperado duplicado | Sim. `bin/recusa_estado.py:67`, `app/core/recusa_critica.py:138` | [nao medido]. Sonda: divergência dos esperados. | FECHAR | Duas fontes sem divergência real provada. |
| 1069 | 5. Relógio CLI | Sim. `bin/recusa_estado.py:41,64,81-82` | [nao medido]. Sonda: execução na meia-noite. | FECHAR | Corrida residual sem ocorrência comprovada. |
| 1069 | Mensagem do selo | Sim, mensagem genérica. `bin/tests/test_recusa_estado.sh:19,47,230` | [nao medido]. Sonda: motivo oculto por falha. | FECHAR | Diagnóstico insuficiente sem bloqueio provado. |
| 1104 | Relógio PDC | PDC não pousada; CLI atual opera disjuntor sem PDC. `app/docs/BACKLOG.md:988`, `bin/disjuntor.py:4913-4918` | 9 voltas em 31/10, BACKLOG:988. | ESPERA PALAVRA | Desenho da obra-mãe estacionado por Ronald. |
| 1105 | Painel PDC | PDC não pousada; painel genérico representa dúvida. `bin/disjuntor.py:4829-4832` | [nao medido]. Sonda da candidata guardada. | ESPERA PALAVRA | Mesmo corte de desenho da PDC. |
| 1127 | 1. Outra obra na pergunta | Não. Parser separa cabeça e pergunta. `bin/disjuntor.py:1125-1134`, `bin/tests/test_disjuntor.sh:936-938` | [nao medido]. Sonda: caso 25 existente. | JA FAZ | Obra citada na pergunta não libera B3. |
| 1127 | 2. Mutante uppercase | Parcial. Caso 25 cobre linha inteira; caixa isolada ainda escapa. `bin/tests/test_disjuntor.sh:909-911,936,954-959` | [nao medido]. Sonda: O9A versus O9a. | FECHAR | Lacuna residual sem consequência provada. |
| 1127 | 3. Fullmatch | Não. Validação e casos presentes. `bin/disjuntor.py:753-758`, `bin/tests/test_disjuntor.sh:900-911` | [nao medido]. Sonda: cauda inválida. | JA FAZ | Cauda já julgada pelo parser. |
| 1127 | 4. Segundo RELATO | Não. Marcador encerra topo após linha útil. `bin/hook_stop_fila1.py:540-570` | [nao medido]. Caso existente `bin/tests/test_parei_estaciona_so_a_obra.sh:206-213`. | JA FAZ | Limite do topo implementado. |
| 1127 | 5. UTF-8 após 8 KB | Sim, possível cauda não decodificada. `bin/disjuntor.py:1320-1352` | [nao medido]. Sonda: byte inválido após 8 KB. | FECHAR | Nenhuma recusa indevida recente provada. |
| 1129 | PISTA no anexo | Sim. ANEXO_CHEIO não inclui PISTA; rito atual também mora na skill. `bin/disjuntor.py:2967-2970,3098-3105`, `.claude/skills/suite-e-pistas/SKILL.md:16-18` | [nao medido]. Sonda: instrução perdida por chamada. | FECHAR | Ausência de PISTA sem dano demonstrado. |
| 1131 | Contexto sem conduta | Gerador não localizado nesta cópia [nao verificado]. Candidata guardada, teto resolvido por ponteiros. `app/docs/BACKLOG.md:1212`, `app/docs/PROMPTS.md:1729` | 42,7 KB em 31/10; A/B do complemento [nao medido]. `app/docs/RELATO-ARQUIVO.md:48234` | FECHAR | Complemento sem efeito próprio comprovado. |
| 1147 | Universo do push | Não. Universo de commits delimitado. `bin/tests/test_lei_akita.sh:475-481,507-539` | [nao medido]. Sonda: universo do próximo push. | JA FAZ | Selo julga universo correto. |
| 1147 | Lápides e padrão | Presentes os dois registros e mutante. `app/docs/LAPIDES.md:804-805`, `bin/tests/test_lei_akita.sh:816-841` | 2 commits identificados em 31/10, BACKLOG:1147. | JA FAZ | Padrão e lápides registrados. |
| 1148 | Pre-push e JA VERDE | Não. Selo executado antes do atalho. `bin/pre-push.sh:33-38,66-70` | [nao medido]. Sonda: commit posterior à régua. | JA FAZ | Guarda antecede o atalho. |
| 1148 | Mutantes merge/piso | Casos presentes. `bin/tests/test_lei_akita.sh:818-841,1006-1011` | [nao medido]. Sonda: mutantes existentes. | JA FAZ | Merge e piso têm cobertura escrita. |
| 1174 | a. p_teste | Absorvido. Testes agora são do Codex pela regra nova. `CLAUDE.md:329-335`, `bin/codex_pergunta.sh:320-335` | [nao medido]. Sonda: recusa indevida por caminho. | JA FAZ | Corte posterior substituiu a restrição. |
| 1174 | b. Caminho relativo | Não. p_fora deixou de liberar opus; retorna NEG_MODELO. `bin/disjuntor.py:4023,4126-4150,4220-4226` | [nao medido]. Sonda: ARQUIVOS relativo a app/. | JA FAZ | Caminho sozinho não autoriza opus. |
| 1174 | c. RAIAS 3 | Não. Lista literal comparada. `bin/tests/test_agente_no_modelo.sh:387-391` | [nao medido]. Sonda: alterar lista sintética. | JA FAZ | Selo já compara a lista. |
| 1174 | d. tblib | Contador, dependência e teste existentes. `app/chamados/management/commands/tblib_ausente_na_imagem.py:15-20`, `app/requirements.txt:50`, `app/core/tests/test_contract_tblib_no_paralelo.py:24-49` | [nao medido]. Sonda: contador existente. | FECHAR | Ausência efetiva na imagem [nao verificado]. |
| 1182 | Clear sem marco | Risco permanece se SessionStart não dispara. Caso correlato fechado em 11/12 sem mexida. `bin/hook_stop_fila1.py:1379-1415`, `.claude/settings.json:49-57`, `app/docs/BACKLOG.md:2871` | 64% versus 17,6% em 30/10, BACKLOG:1182. Sonda: evento clear versus marco. | FECHAR | Reincidência desde dezembro [nao verificado]. |
| 1206 | B4-CODEX | Absorvido por aviso e medida. `bin/disjuntor.py:160-162,2925-2932,4810-4818`, `app/docs/PROMPTS.md:3044-3045` | [nao medido]. Sonda: orçamento diário publicado. | JA FAZ | Corte posterior converteu B4 em aviso. |
| 1206 | ANEXO-ENXUTO | Implementado. `bin/disjuntor.py:2965-2968,3093-3105` | [nao medido]. Sonda: negativas de anexo cheio. | JA FAZ | Guarda existe. |
| 1206 | C1-PISO | Implementado pelo piso medido. `bin/hook_stop_fila1.py:1414-1429`, `bin/orcamento_contexto.py:287-294,435-439` | [nao medido]. Sonda: limiar versus disparo. | JA FAZ | Gatilho lê piso medido. |
| 1206 | ESTADO | Publica medidas. `bin/gerar_estado.py:276-282`, `bin/disjuntor.py:4821-4847` | [nao medido]. Sonda: publicação corrente. | JA FAZ | Medidas já aparecem no ESTADO. |
| 1211 | Máscara 0x | Não. Ordem corrigida e casos fixos escritos. `bin/tests/test_b3_solta_sozinho.sh:2012-2017,2148-2189` | 17/12, 1 falso vermelho entre 140 selos. Em 20/12, 142 verdes. `app/docs/RELATO.md:15457,4798` | JA FAZ | Absorvida pela B3-SOLTA-INSTAVEL, BACKLOG:1208. |
| 1212 | AGENTS e selo | Candidata guardada; gerador não localizado [nao verificado]. `app/docs/BACKLOG.md:1212` | A/B original 4×4, 30/10. `app/docs/RELATO-ARQUIVO.md:48739` | FECHAR | A/B neutro, nenhum desbloqueio demonstrado. |
| 1212 | Brief independente | Wrapper recebe pergunta integral. `bin/codex_pergunta.sh:955-981`; conduta atual em `app/docs/CORTES.md:1154` | [nao medido]. Sonda: viés por hipótese no brief. | FECHAR | Conduta existente; dano não comprovado. |
| 1212 | Texto GPT-6 e remedição | Candidata não pousada. `app/docs/BACKLOG.md:1212` | Remedição neutra, 30/10. `app/docs/RELATO-ARQUIVO.md:48736` | FECHAR | Nenhum ganho comprovado. |
| 1225 | B1 dias | Absorvido pela UI-RESCISAO, pousada em 06/12. `app/templates/folha/_rescisao_posicao.html:43-52`, `app/docs/BACKLOG.md:1545` | [nao medido]. Sonda: divergência dos dias exibidos. | JA FAZ | Dias já apresentados na gaveta. |
| 1225 | B4 retenções | Absorvido pelo informativo ao DP. `app/folha/export.py:1466-1478`, `app/templates/folha/_rescisao_posicao.html:76-78`, `app/docs/CORTES.md:881` | [nao medido]. Sonda: informação faltante ao DP. | JA FAZ | Corte posterior governa a saída. |
| 1225 | Papel construtor | Absorvido pela L-126. `app/docs/LEIS.md:149`, `bin/codex_pergunta.sh:1145-1149` | [nao medido]. Sonda: chamadas pelo papel. | JA FAZ | Construtor é papel implementado. |
| 1230 | Cópia, sandbox, cabeçalho | Pousado em 29/10. `bin/codex_pergunta.sh:928-981,1158-1159`, `app/docs/RELATO-ARQUIVO.md:49079-49083` | [nao medido]. Sonda: chamada pelo wrapper. | JA FAZ | Via de leitura implementada. |
| 1230 | Teto e sessão | Teto atual 6, sessão registrada. `bin/codex_pergunta.sh:147-148,1268`, `CLAUDE.md:340` | [nao medido]. Sonda: simultaneidade efetiva. | JA FAZ | Teto posterior e registro implementados. |
| 1230 | Conduta do verificador | Escrita na skill. `.claude/skills/cura-e-selos/SKILL.md:32-37` | [nao medido]. Sonda: briefs com hipótese. | JA FAZ | Regra de independência registrada. |

**Cortes que merecem registro específico**

- **1104/1105:** PDC-DESENHO, de 31/10, mandou estacionar antes da décima volta, sem prazo de retomada. Pergunta: **Ronald autoriza reabrir a PDC com juiz único da causa da morte do mutante e novo teto?** `app/docs/PROMPTS.md:1768`, `app/docs/RELATO-ARQUIVO.md:48136,46220`. Literal próprio no CORTES [nao verificado].
- **1212:** CONSTRUTORES-EM-VOO condicionou o pouso à entrega dos briefs F1/V-FASE. Palavra pessoal obrigatória [nao verificado]. `app/docs/BACKLOG.md:1212`, `app/docs/RELATO-ARQUIVO.md:46522`
- **1225:** Eventual mudança dos juízes de turno e férias cruzaria PIRAMIDE-DOS-JUIZES. A gaveta já consome essas fontes. `app/folha/services/rescisao.py:127-134`

**Nenhuma obra abre.** Portanto, não há pedido de construtor a preparar pelo critério de `app/docs/PROMPTS.md:3502` e `CLAUDE.md:273-283`.

## 02/01 06:23 · sessao e69cee8719b6 · ENTRADA-LOTE83-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1059

As 15 linhas do anexo conferem com o BACKLOG. O arquivo `x_1_linhas.md` e os metadados Git estão indisponíveis na cópia [nao verificado].

**Regra de entrada.** Abaixo de 10 pessoas, sem dinheiro exportado errado, cabe lista ao DP. Juiz em obra pertence à sua dona. Toda obra precisa de teto (CLAUDE.md:255-283). A PIRÂMIDE voltou em 31/12 para leitura e guarda P3. Cada conserto exige outra palavra do Ronald (app/docs/CORTES.md:4693-4709,4828-4831).

## Julgamento das 15 linhas

- **1036 — TT6.** O calendário já lê a lavra D4, mas o pendente foi mantido expressamente. A descrição antiga merece revisão, porém a baixa exige condição literal, censo não vazio, contador e reversão. [nao medido]. Cruza PIRÂMIDE e PILULA pelo calendário. Autoriza baixar TT6 após cumprir as quatro condições da L-118? (app/core/juizes.py:891-896, app/colaboradores/services/calendario.py:867, app/docs/LEIS.md:141, app/docs/CORTES.md:768).
- **1058 — LEN-VIVOS (c).** Pousado. A execução já lê a lavra por `pode_executar_csf`. O emissor retroativo continua passando `len(vivos)`, mas consome apenas FURO_SEM_COBRANCA, para o qual esse parâmetro é inerte. A diferença entre universos permanece no alarme. (app/docs/BACKLOG.md:1058,1061, app/ponto/management/commands/supra_juiz.py:193-234, app/ponto/management/commands/emitir_furo_retroativo.py:106-115).
- **1059 — A6.** Defeito permanece. Em 31/10, 23:3x, acusava cobrança sem furo em 2 dias-pessoa da empresa 2 e 1 da empresa 3. A lavra dizia cobrado. IDs, dias e incidência atual [nao verificado]. Cruza PIRÂMIDE. Autoriza migrar o alarme A6 para a lavra na obra dona? (app/docs/BACKLOG.md:1059, app/ponto/supra_juiz.py:545-552, app/ponto/management/commands/supra_juiz.py:243-254, app/docs/CORTES.md:4701).
- **1071 — LIVE-CELL.** Encerrada em 23/12. Linha escondida deixa de receber busca normal. Uma requisição já em voo ainda pode recolocar a linha filtrada. [nao medido]. Sem ocorrência persistida, mantém encerramento. Eventual reabertura exige prova nas duas cascas. (app/docs/BACKLOG.md:1071, app/static/js/live-cell.js:29-63).
- **1072 — BUGPAR103.** A corrida permanece em outro endereço. A pergunta é selecionada antes da trava, e a lista pode usar a instância antiga após a recusa. Em 17/12, universo de 103 perguntas, 44 pessoas. Dano da corrida [nao medido]. Cabe na próxima execução manual, pela lista impressa prevista no corte do K6. (app/chamados/management/commands/bug_par_103.py:54,119-128, app/chamados/services/validacao.py:370-378, app/docs/BACKLOG.md:1072, app/docs/CORTES.md:942).
- **1088 — NONE-LEITORES.** Cartório já pergunta ao juiz. Alertas, emissão retroativa, explicação do dia e relatório da frota ainda podem calar ou chamar de folga o indeterminado. Em 20/12, 30 dias de uma pessoa nas competências 12 e 01. A regra manda cobrar o limbo quando a ata não absolve. Lista de cadastro ao DP, eventual alteração de escala exige `!`. (app/docs/BACKLOG.md:1088, app/ponto/services/cartorio.py:1492-1495,1737-1740, app/ponto/management/commands/processar_alertas_avancados.py:49, app/ponto/management/commands/emitir_furo_retroativo.py:144, app/ponto/services/dia_do_colab.py:136, app/relatorios/dia_da_frota.py:50, app/docs/CORTES.md:867).
- **1096 — EMIS, três leitores.** `flip_auto` recusa a véspera indeterminada, auditor ignora a candidata, declaração omite seus marcos. O juiz distingue indeterminado de folga. [nao medido]. COBERTURA-PARCIAL pousou em 11/12. A dependência antiga acabou, mas a P4 continua fechada. Autoriza migrar os três leitores na obra dona? (app/ponto/services/flip_auto.py:222, app/chamados/management/commands/auditar_invariantes_chamados.py:1576, app/chamados/services/declaracao_texto.py:124, app/chamados/juizes.py:529-544, app/docs/BACKLOG.md:936,1096, app/docs/CORTES.md:4701).
- **1122 — ISENTO.** Superada por ISENTO-H10. `impressao_insumos` inclui isenção na regra 4+. Em 02/11, a tentativa antiga alcançava 868 status, 12 atas, 4 exportadas, 2 entradas e 5 saídas. L-124 revogou os avais antigos e reservou o passado ao BACKFILL-UNICO. A cura vigente já existe. (app/docs/BACKLOG.md:1122, app/ponto/services/cartorio.py:571-582,1657-1663, app/docs/LEIS.md:147, app/docs/CORTES.md:869).
- **1146(1) — DIFF.** Já lê HE100 feriado e partilha a folga pelo cálculo do fechamento. Divergência atual [nao medido]. (app/ponto/management/commands/diff_calculador.py:325,339, app/ponto/services/fechamento.py:1241-1258).
- **1146(2) — Noturnas.** Em 31/10, divergências estruturais de +372/+157 horas, com suspeita de régua e intermitente. Pessoas e dias [nao medido]. A O280 absorve expressamente as filhas V3. Noturno é fatia 7, teto de 3 voltas, pelo motor novo. (app/docs/BACKLOG.md:1146, app/docs/CORTES.md:3947,4635-4650).
- **1146(3) — CCT.** O caminho antigo ainda resolve régua pelo início da janela; o cadastro novo resolve por dia. Exemplo nominal [nao verificado]. Pertence à O280, fatia 4, teto de 1 volta. O motor pagador segue sob a guarda do Ronald. (app/escala/alimentacao.py:488-504,662, app/ponto/calculador/cadastro.py:27-55, app/docs/CORTES.md:3930-3945).
- **1146(4) — Cadastro.** Um dia da competência 09 tinha célula gerada por vínculo intermitente encerrado. Hoje o juiz devolve vínculo ausente quando a geradora perdeu vigência. Lista ao DP, correção de vínculo mediante `!`. (app/docs/BACKLOG.md:1146, app/escala/alimentacao.py:289-306).
- **1151(1) — Travas.** Ordem global e releitura já existem, inclusive no reapontamento. Deadlock atual [nao medido]. (app/chamados/models.py:789-809,3264-3365, app/chamados/services/fio.py:1530-1572).
- **1151(2) — Ramo admin morto.** O trecho citado foi substituído. Dano [nao medido]. Fecha a entrada. (app/ponto/portas/celula.py:640-670).
- **1151(3) — SUPERAR.** A porta antiga morreu, mas a matriz ainda responde SUPERAR. A etiqueta também tem leitor histórico legítimo. L-111 exige tratar o juiz sobrevivente. [nao medido]. Autoriza retirar a transição órfã preservando a leitura histórica? (app/chamados/models.py:888-892, app/chamados/catalogo/motor.py:97,118, app/ponto/services/cluster_espurio.py:140, app/docs/LEIS.md:139).
- **1151(4) — Limbo de folgas.** A recusa de reata hoje mantém o furo vivo e desfaz a reata. A condição denunciada deixou de justificar obra. [nao medido]. (app/chamados/services/limbo_folgas.py:292-338).
- **1151(5) — Marco aceso.** C2 ainda usa veto geral sem a exceção explícita do marco. Há outros caminhos que consultam o marco corretamente. Ocorrência [nao medido]. Autoriza a fatia da PIRÂMIDE para unificar esse leitor? (app/chamados/reconciliador.py:1112-1116,1378-1400, app/ponto/marcos.py:169-210, app/docs/CORTES.md:4701).
- **1151(6) — Comentário.** O comentário agora corresponde à guarda de fato novo após decisão administrativa. (app/chamados/models.py:1441-1455).
- **1151(7) — Marca de árvore.** A prova moderna identifica a árvore. O `.out` antigo e seu dano [nao verificado]. Fecha. (bin/selos_pouso.py:44,79,102-113).
- **1151(8) — Ressuscitar.** Existe leitura pura do universo e trilha do ato. O corte de 17/11 determina competência entregue para lista DP e aberta para admin. Registrado até a fatia dona do leitor da tarefa, que deve publicar estoque antes do pouso. [nao medido]. (app/chamados/models.py:1574-1658,4907, app/docs/CORTES.md:955, app/docs/BACKLOG.md:2264).
- **1183 — ANALISAR.** Já relê sob trava antes de decidir. Um chamado encerrado por outro escritor encontra a matriz que recusa ANALISAR. Caso histórico concreto [nao medido]. (app/chamados/models.py:789-809,894-903, app/chamados/catalogo/motor.py:113-118).
- **1237 — E2 EMISSORES.** Defeito permanece: em 17/12, 05:02, 8 faltas em folga, 4 pessoas. A porta veta feriado e consulta célula, mas não veta diretamente a folga avulsa da pessoa. O correto é calar a cobrança quando essa folga vence. Cruza PIRÂMIDE, cabe lista DP. (app/docs/BACKLOG.md:1237, app/ponto/management/commands/detectar_ausencias.py:618-642, app/ponto/precedencia.py:244-288, app/docs/CORTES.md:868).
- **1250(3) — Pergunta viva.** Em 27/11, 99 chamados retidos. Col824, #36444 e #39230, disputa #5271. Hora e dia do fato [nao verificado]. A guarda ainda retém chamados com pergunta viva sem reata. O juiz já absolve parte desses casos; reincidência atual [nao verificado]. Autoriza tratar o saldo na PIRÂMIDE? (app/docs/BACKLOG.md:1250, app/chamados/models.py:427-479, app/chamados/juizes.py:1671-1700).
- **1250(5) — Resposta concordante.** A lei já foi respondida SIM em 27/11, 19:19, com trilha e sem vez imediata. C6 já reconhece concordância em certas condições; O168 ainda seleciona respostas sem veredito, inclusive concordantes. A via literal «confirmada pela batida» [nao verificado]. Autoriza construir a fatia registrada? (app/docs/RELATO-ARQUIVO.md:56803, app/chamados/juizes.py:1537-1599,1648-1658, app/chamados/models.py:2119-2151). Registro correspondente em CORTES.md [nao verificado].
- **1310 — Nasce em exportada.** #27308 nasceu em 30/09, 11:20, para 01/09 do col900. Em 17/12, 12 de 6.234 chamados, 10 pessoas. As portas ainda não têm veto geral de exportação. L-092 protege o gravado; o corte de 28/12 autorizou guarda específica da virada, depois encerrada em 29/12, com lista ao DP. Autoriza guardar apenas o nascimento automático em competência entregue, preservando o ato humano? (app/docs/BACKLOG.md:1310, app/chamados/models.py:1002-1020,1158-1195, app/docs/LEIS.md:127,160, app/docs/CORTES.md:3578-3589,3694-3704).
- **1317 — Origem S84.** Já faz. A materialização exige resposta conforme L-130 e recusa plantio sem anuência. O lote histórico de 16/08, 13:52, tinha 1.753 batidas em 329 pessoas, com golden col438. A origem está curada. (app/docs/BACKLOG.md:1317, app/chamados/services/materializacao.py:1518-1573, app/docs/LEIS.md:153).
- **1317 — Passivo.** Em 17/12, 819 batidas vivas, 191 pessoas, 566 dias, 7 folgas e 258 sem célula. O `!` histórico foi dado para 07–09/2026. O classificador ainda chama `None` de FOLGA. O comando retrata com trilha, mas sua execução não demonstra REGEN-EM-EXPORTADA. Ato adicional exige `!`, cruzando AEJ e PIRÂMIDE. (app/docs/BACKLOG.md:1317, app/ponto/services/passivo_s84.py:88, app/escala/models.py:1983-1986, app/ponto/management/commands/passivo_disputa_retro.py:35-43,119-175).
- **1317 — Marca no espelho.** Hoje a procedência diz «Sem pergunta de origem registrada». O corte pede «lançada sem resposta». Ocorrência atual em 12/01 [nao verificado]. Cruza AEJ pelo modelo de Batida. Autoriza explicitar a marca do passivo no espelho? (app/ponto/services/procedencia_batida.py:73-89, app/ponto/services/espelho.py:789-790, app/ponto/models.py:24,36-47, app/docs/BACKLOG.md:1317,2940).

## Sondas somente leitura para 12/2026 e 01/2027

Executar futuramente por empresa `e`, para `(m,a)=(12,2026),(1,2027)`, com `i,f=janela_fechamento(m,a,e)`. Para cada resultado `S={(colaborador_id,dia)}`, contar pessoas por `len({c for c,d in S})` e dias-pessoa por `len(S)`. Competência segue a janela empresarial (app/ponto/janelas.py:22-69, app/colaboradores/models.py:46). Nenhuma sonda foi executada [nao medido].

- **Base.** `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f))`; `H=ChamadoColaborador.objects.filter(colaborador__empresa=e)`; `V=H.filter(status_local__in=VIVOS)`; `P=PerguntaDisputa.objects.filter(disputa__colaborador__empresa=e,data_evento__range=(i,f))`; `d(ch)=dia_do_fato(ch,estruturado=True)`. (app/escala/models.py:1978-1986, app/chamados/models.py:53-82,3040-3075, app/chamados/juizes.py:92-143, app/chamados/catalogo/motor.py:24).
- **1036.** Por pessoa, chamar `contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=agora)`. Comparar `(status,status_rotulo)` de cada dia com `status_dos_dias_lavrados`, usando a mesma carga da janela. Contar pares divergentes. (app/colaboradores/services/calendario.py:404-469,867-928, app/ponto/status_dia.py:224-251).
- **1058/1059.** `call_command('supra_juiz',empresa=e.pk,ini=str(i),fim=str(f),dump=True,stdout=StringIO())`; do dump, extrair pares `COBRANCA_SEM_FURO` cuja `C.filter(colaborador_id=cid,data=d,veredito='cobrado').exists()`. Separar ausência de lavra. Para os dois universos, comparar nos chamados vivos do dia `len(vivos)` com a seleção `not dia_sem_trabalho(cel) and marcos_acesos(ch,cel) is not True`, sobre a ata publicada. A ata em voo original [nao verificado]. (app/ponto/management/commands/supra_juiz.py:49-65,193-254, app/ponto/services/cartorio.py:1739-1767).
- **1071.** Corrida de navegador sem persistência no modelo. Sonda mínima é disparar atualização e aplicar filtro durante a requisição, nas duas cascas. Contagem histórica de pessoas/dias [nao verificado]. (app/static/js/live-cell.js:29-63).
- **1072.** `P.filter(pk__in=_carregar_universo_bug_par().U103)`; selecionar `paridade_absolvida_bug_par_103(p)` e estratificar por `competencia_do_fato(p,e)`. Conta candidatas atuais. A mudança durante execução antiga [nao verificado]. (app/chamados/services/universo_bug_par.py:12-27, app/chamados/services/materializacao.py:279-292,872-887).
- **1088.** `S={(c.colaborador_id,c.data) for c in C.filter(trabalha__isnull=True) if not dia_sem_trabalho(c)}`. Para os emissores, conferir ainda `escala_vigente(c.colaborador,c.data).eh_dia_trabalho(c.data)` quando houver vínculo. Esse é o universo da divergência de predicado (app/chamados/juizes.py:529-544, app/escala/models.py:1339).
- **1096.** Flip: dias `C.filter(trabalha=False)` com marco que cruza meia-noite, comparar véspera `(v.trabalha is not True)!=dia_sem_trabalho(v)`. Auditor: iterar `FolgaDia.objects.filter(escala_colaborador__colaborador__empresa=e,data__range=(i,f))`, aplicar vigência e guarda exportada do próprio C5, comparar o mesmo predicado. Declaração: `grade_da_celula(c,d,d)['dias']`, comparar `tipo_dia!='trabalho' and not ausencia_parcial_cobra_o_resto(dia)` com `dia_sem_trabalho(cel)`. (app/ponto/services/flip_auto.py:211-225, app/chamados/management/commands/auditar_invariantes_chamados.py:1562-1580, app/chamados/services/declaracao_texto.py:124, app/escala/models.py:1879-1897).
- **1122.** `C.filter(colaborador__isento_ponto=True,julgada_em__isnull=False)` conta candidatas à comparação da impressão. A divergência exige comparar a impressão real pelos insumos do cartório, com `versao_para`. (app/ponto/services/cartorio.py:288,504,571-582, app/escala/models.py:2042, app/colaboradores/models.py:294).
- **1146(1)(2).** `diff_calculador --mes M --ano A --periodos-do-fechamento --pares-da-autoridade`, sem `--csv`, para cada competência. O comando fornece horas e pessoas/dias divergentes por rubrica. (app/ponto/management/commands/diff_calculador.py:35-67,625-631,731-734).
- **1146(3)(4).** Comparar `impressao_da_regua(get_motor_cct(c,i,tipo_escala=te))` com a régua do dia `k` e seu vínculo vigente, pelo `cadastro_dos_dias`. Cadastro: `C.filter(origem='gerada',escala_geradora__tipo_escala__tipo_ciclo='intermitente',escala_geradora__data_fim__lt=F('data'))`, mantendo existência de `EscalaColaborador.objects.filter(colaborador_id=cel.colaborador_id,tipo_escala__tipo_ciclo='6x1').filter(q_vinculo_cobre_a_data(cel.data))`. (app/core/regua_cct.py:463-511, app/ponto/calculador/cadastro.py:27-55, app/escala/alimentacao.py:221-245).
- **1151(1)(2)(6)(7).** Deadlock, ramo removido, comentário e arquivo de prova não têm contagem exata de pessoas/dias demonstrável pelos modelos [nao verificado].
- **1151(3)(4).** `H.filter(status_local='superado')` conta o acervo histórico por `d(ch)`. Para agrupamento, `H.filter(contexto_json__has_key='agrupado_em')`, separar terminal com pergunta ainda viva por `pergunta_viva(p)` e pai ainda vivo. (app/chamados/models.py:67-70,905-925, app/chamados/services/limbo_folgas.py:292-338).
- **1151(5)(8).** C2: `P.filter(chamado_destino__isnull=True,motivo__in=MOTIVOS_DO_DIA_SEM_FECHAR)` e reunir candidatas com `fato_do_marco_no_espelho(p) is True`, `pergunta_viva(p)` e `celula_veta_cobranca(p.colaborador_id,p.data_evento)`. Ressuscitadas efetivas: `DecisaoPergunta.objects.filter(da_ressuscitacao=True,ato='reabertura',pergunta__in=P).values_list('pergunta__colaborador_id','pergunta__data_evento').distinct()`. Estoque potencial por `ch.perguntas_a_ressuscitar()`. (app/chamados/reconciliador.py:998-1116, app/chamados/models.py:1574-1658,4907).
- **1183.** `LogAuditoria.objects.filter(modelo='ChamadoColaborador',acao='estado_chamado').order_by('objeto_id','id')`. Procurar atos consecutivos cujo primeiro termina em estado terminal e o segundo declara anterior aberto/registrado e posterior em análise. Mapear ao chamado por `objeto_id` e `d(ch)`. Causa concorrente exata [nao verificado]. (app/core/models.py:349-371, app/chamados/models.py:328-333).
- **1237.** `V.filter(modulo_origem='batida_ausente')`, selecionar `f=fatos_do_dia(ch.colaborador,d(ch))` com `f['faixa']=='folga' and f['fatos']['folga_lancada']`. Separar folga manual de vínculo antigo por `FolgaDia.objects.filter(escala_colaborador__colaborador=ch.colaborador,data=d(ch),calendario_origem__isnull=True)`. (app/ponto/precedencia.py:274-288,418-499, app/escala/models.py:1879-1897).
- **1250(3).** `V.filter(modulo_origem='batida_ausente')`; selecionar `ch.premissa_regularizada()` e `v,r=ch._plano_pergunta_viva('resolvido')` com `bool(v) and r is None`. (app/chamados/models.py:427-450,1358-1415).
- **1250(5).** `DisputaSupervisao.sem_veredito_entre(P.filter(conversa=False),ignorar_tranca=True)`; selecionar `_resposta_concorda_com_a_luz(p,DecisaoPergunta.composta(p).resposta_colab) is True`. (app/chamados/models.py:2119-2151, app/chamados/juizes.py:1537-1599).
- **1310.** Para cada `ch` de `H`, com `d(ch)` na janela, buscar `x=ExportacaoDominio.objects.filter(empresa_id=e.pk,mes=m,ano=a,gerado_em__lte=ch.criado_em).order_by('-gerado_em','-pk').first()`. Conta se `x and (x.invalidada_em is None or x.invalidada_em>ch.criado_em)`. Agrupar também `modulo_origem`. Mudança posterior de empresa ou dia impede reconstrução histórica integral [nao verificado]. (app/folha/models.py:106-125,150-171, app/folha/export.py:731-769).
- **1317.** `ponto.services.passivo_s84.classificar()` é leitura. Agrupar por `competencia`, `classe`, `colaborador_id`, `dia`; conferir FOLGA exclusivamente com `CelulaDia.trabalha is False`. Separar indeterminado e sem turno. O comando `passivo_disputa_retro` escreve arquivo inclusive no dry. (app/ponto/services/passivo_s84.py:50-105, app/ponto/management/commands/passivo_disputa_retro.py:105-114).

## Fecho

Teto de **zero voltas de obra independente** para estas entradas. As fatias da O280 conservam seus tetos autorizados. Alterar motor pagador, gravado exportado, escala, vínculo ou migration exige o aval correspondente (CLAUDE.md:193-195,275-283, app/docs/CORTES.md:3938-3945,4648-4650).

| Linha | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1036 | TT6 | ESPERA PALAVRA | Falta condição literal para baixar pendente | app/core/juizes.py:891 |
| 1058 | c | JA FAZ | Escritor já consulta lavra | app/ponto/management/commands/supra_juiz.py:214 |
| 1059 | A6 | ESPERA PALAVRA | PIRÂMIDE exige autorização | app/docs/CORTES.md:4701 |
| 1071 | Live-cell | FECHAR | Encerramento existente, corrida sem dano medido | app/docs/BACKLOG.md:1071 |
| 1072 | Pauta | LISTA AO DP | Corrigir leitura no próximo ato manual | app/chamados/management/commands/bug_par_103.py:119 |
| 1088 | Cartório | JA FAZ | Consulta juiz único | app/ponto/services/cartorio.py:1737 |
| 1088 | Demais leitores | LISTA AO DP | Uma pessoa, saída de cadastro | app/docs/BACKLOG.md:1088 |
| 1096 | Flip | ESPERA PALAVRA | Fatia PIRÂMIDE | app/ponto/services/flip_auto.py:222 |
| 1096 | Auditor | ESPERA PALAVRA | Fatia PIRÂMIDE | app/chamados/management/commands/auditar_invariantes_chamados.py:1576 |
| 1096 | Declaração | ESPERA PALAVRA | Fatia PIRÂMIDE | app/chamados/services/declaracao_texto.py:124 |
| 1122 | Isento | JA FAZ | Absorvida pelo horizonte H10 | app/docs/CORTES.md:869 |
| 1146 | 1 | JA FAZ | Instrumento lê a p

[truncado em 20000 de 21850 caracteres]

## 02/01 06:22 · sessao 8d2980b72edc · O280 · leitura · origem=Code

RESUMO: achado | proximo: aprovar a troca de 6 linhas e rodar os REDs | onde: app/ponto/calculador/he_diaria.py:169

Referências: C = `app/ponto/calculador/`, T = `app/ponto/tests/`, L = `app/docs/LEIS.md`.

### 1. Os três casos pela regra

Quatro dias autorizados de 528 min somam 2.112. Carga semanal de 2.520. A L-097 exclui a entrada antecipada diurna do trabalho e conserva a saída tardia, sujeita à decisão. L:117.

- **Segunda partida recusada:** 07–12/16:40–20:20. Trabalho = 300−60+220 = 460. Excedente semanal = 460+2.112−2.520 = 52. Retenção = 20. **Autorizados = 32.** L:117.
- **Feriado com recusa expressa:** 07–12/16:45–20:30. Trabalho = 300−60+225 = 465. Excedente = 57. Retenção = 30. **Autorizados = 27.** A dobra automática pela escala certa continua sendo a regra geral. A hipótese de recusa expressa já está contemplada em T/test_v3_ajustes_semanais.py:118–120 e L:117.
- **Saída indecisa:** 07–12/17:10–20:20. Trabalho = 300−60+190 = 430. Excedente = 22. Retenção da saída = 20. **Autorizados = 2.** Os 20 minutos ficam sujeitos à decisão administrativa. L:117.

### 2. A menor troca

```diff
diff --git a/app/ponto/calculador/he_diaria.py b/app/ponto/calculador/he_diaria.py
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -99,7 +99,10 @@ def he_diaria(rs, c, p, intra, trabalho, base, janela):
         certa = not any('escala incerta' in r.pendencias for r in rs)
         campos = (*RUBRICAS[:4],*RUBRICAS[6:]) if feriado else RUBRICAS[4:6]
         if negada:
-            return _resultado(retidos=_retidos(trabalho,janela,_medida(trabalho)-(0 if folga else c.regua.previsto_min or 0)))
+            pontas = _fora(trabalho,base)
+            saldo = max(0,_medida(trabalho)-(0 if folga else c.regua.previsto_min or 0)-_medida(pontas))
+            retidos = _unir((*pontas,*_retidos(_fora(trabalho,pontas),janela,saldo,minimo=1e-7)))
+            return _resultado(retidos=retidos if sobra(_medida(pontas)+saldo) else ())
         if folga and any('classificação do cadastro indisponível' in r.pendencias for r in rs):
             return _resultado(causa='classificação do cadastro indisponível',campos=campos,pendente=None)
         if feriado and intra.indenizado is None:
@@ -167,7 +170,7 @@ def he_diaria(rs, c, p, intra, trabalho, base, janela):
     livres = _fora(trabalho,_unir(t for q in cotas for t in q.trechos))
     livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres
-    retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
-    pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
+    pontas = _dentro(livres,ponta) if not autorizada else ()
+    retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
     retidos = _unir((*pontas,*_retidos(_fora(livres,pontas),janela,retido-medida(pontas),fator,minimo=1e-7))) if sobra(retido) else ()
     espera_100 = max(0,pendencia-degrau) if pendencia is not None else 0
     noturna = _medida(_dentro(retidos,janela))
```

**6 linhas entram.** A ponta física estabelece o mínimo da retenção. O saldo adicional ocupa somente os trechos restantes. A semana desconta esses trechos na unidade legal correspondente. C/he_diaria.py:137–171, C/ajustes_semanais.py:27–41.

O feriado precisa da primeira alteração porque seu ramo retorna antes da retenção normal. C/he_diaria.py:98–102.

### 3. Guardas refeitas com a troca

| Caso | Conta após a troca | Referência |
|---|---|---|
| Entrada recusada | 5×528−2.520−0 = **120** | T/test_v3_ajustes_semanais.py:126–131 |
| Entrada e saída recusadas | 2.640+60−2.520−60 = **120** | T/test_v3_ajustes_semanais.py:128–132 |
| Noite 22–07, entrada às 21 | 5×480×8/7+60−2.520−60 = **222,857** | T/test_v3_ajustes_semanais.py:133–139 |
| Partida, entrada às 07 | 480+4×528−2.520−0 = **72** | T/test_v3_ajustes_semanais.py:140–142 |
| Entrada 07:57, saída 17:52 | 2.644−2.520−4 = **120** | C/noturno.py:108–116, C/ajustes_semanais.py:35–37 |
| CCT, partida 10–14/18–22 | Sem aval = 60+60×8/7 = 128,571. Retido = max(68,571;128,571−60) = **68,571** | C/he_diaria.py:129–151,169–171 |
| 12x36 com dobra | 14×660 = 9.240. Dobra = **660**. Semana fora do cálculo | T/test_o280_fechamento.py:86–92, C/ajustes_semanais.py:19–23 |
| Horista | Retenção física = 0. 5×480÷6 = **400**. Reflexo pendente = 60÷6 = 10 | T/test_v3_ajustes_semanais.py:143–147 |
| Folga recusada | Trabalho 240, retenção 240. Excedente adicional autorizado = **0** | C/he_diaria.py:102, T/test_o280_fechamento.py:150–155 |
| Duas jornadas | Normal 630 + folga 420 = 1.050. Folga autorizada = **420**. No misto feriado recusado, 1.140−660 = **480** retidos | T/test_v3_he_diaria_dos_julgados.py:129–154 |

### 4. Testes para colar [nao verificado]

Em `AjustesSemanaisTest`, após T/test_v3_ajustes_semanais.py:142. São 12 linhas, contando as vazias.

```python
    def confere_ponta_real(self, decisao, feriado, volta, saida, trabalho, autorizado):
        js = dict.fromkeys(range(1,5), jornada('17:48',528))
        c,n = semana(JAN,js|{0:('08:00 20:00 12:00 16:00',f'07:00 12:00 {volta} {saida}',480,dict(decisao=decisao,feriado=feriado,dobra=feriado))})
        s, = apura(c,n)
        self.assertEqual((n[JAN].trabalho_min,s.excedente,s.autorizada,s.pendente),(trabalho,trabalho+2112-2520,autorizado,0))
        self.assertEqual(n[JAN].semana.tolerados,((instante('20:00',JAN),instante(saida,JAN)),))
    def test_RED_ponta_recusada_com_atraso(self):
        self.confere_ponta_real('nao',False,'16:40','20:20',460,32)  # L-097: hoje 52.
    def test_RED_ponta_recusada_no_feriado(self):
        self.confere_ponta_real('nao',True,'16:45','20:30',465,27)  # L-097: hoje 57.
    def test_RED_ponta_indecisa_com_atraso(self):
        self.confere_ponta_real(None,False,'17:10','20:20',430,2)  # L-097: hoje 22.
```

Vermelhos previstos por leitura. O primeiro tem sem aval = 80−40 = 40; o terceiro, 80−70 = 10. Ambos perdem a retenção ao descontar 60. O feriado perde porque 465−480 < 0. C/he_diaria.py:102,129–171.

### 5. Três defeitos para plantar

- `retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))` → cai `test_RED_ponta_recusada_com_atraso`, 52 em vez de 32. C/he_diaria.py:169–171.
- `pontas = ()` no ramo de feriado recusado → cai `test_RED_ponta_recusada_no_feriado`, 57 em vez de 27. C/he_diaria.py:101–102.
- `pontas = _dentro(livres,ponta) if negada else ()` no ramo normal → cai `test_RED_ponta_indecisa_com_atraso`, 22 em vez de 2. C/he_diaria.py:169–171.

### 6. Limites

- A quantidade diária à espera ainda merece estudo próprio. No terceiro caso, `pendente_min` continua 10, embora existam 20 minutos físicos retidos. C/he_diaria.py:151–155,174–177.
- Decisões diferentes em duas jornadas e o ramo especial do feriado misto continuam sujeitos à composição existente. C/noturno.py:79–99,116.
- Permanecem as duas ocorrências da fila anterior, causas repetidas e espera inferior a um segundo. C/ajustes_semanais.py:81–93, C/fechamento.py:66–67.

Veredito por leitura. Nenhum arquivo alterado. Execução dos testes, hash independente e ocorrência em produção [nao verificado]. [nao verificado]

_3476 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
