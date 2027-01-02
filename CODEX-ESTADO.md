# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 05:46** · publicado em **02/01/2027 05:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 02/01 05:43 · sessao 368c4bc91cca · - · - · origem=Ronald (tmux)

- **809 — ESPERA PALAVRA e !.** O motor v2 mantém 10 min por marcação; o corte vigente determina tolerância pelo Sindicato, com padrão 5/10. A correção do motor antigo está congelada. O motor novo já aplica a régua diária. [motor_calculo_v2.py:2431] [CORTES.md:3695] [CORTES.md:4640] [calculador/pontualidade.py:148]
- **811 — FECHAR sem dano medido, ou ESPERA PALAVRA se a sonda provar caso.** A divergência estrutural permanece. `classificar_export` pode retornar `entra` para mensal exportado, enquanto a montagem o exclui. O juiz K2 cruza a Pirâmide, cujo corte exige outra palavra para os consertos. [folha/export.py:862] [folha/export.py:911] [folha/export.py:980] [core/juizes.py:341] [CORTES.md:4702]
- **820 — FECHAR.** A regra ainda consulta o flag corrente e o DNA não o congela. A decisão de 13/12 registra 0 de 31 colab-comp afetados. Dezembro/janeiro [nao medido]. [BACKLOG.md:820] [calculador/regras.py:448] [escala/models.py:1662] [gerar_celulas.py:107]

Sondas com campos e assinaturas conferidos foram encaminhadas ao agente principal. Nenhuma consulta produtiva ou suíte executada. [nao verificado]

## 02/01 05:43 · sessao 2d224e1867b4 · - · - · origem=Ronald (tmux)

- 780 (1–3), 788 e 845 — **JA FAZ**. Precedência do colaborador, alcance da porta e K6 das 163 conferidos em `app/chamados/services/tarefa_do_dia.py:848–876`, `app/folha/fora_da_folha.py:72–96` e `app/chamados/services/materializacao.py:888–910`.
- 860 — **LISTA AO DP**, preservando as perguntas entregues. `app/docs/BACKLOG.md:860`, `app/docs/LEIS.md:153`, `app/chamados/services/validacao.py:421–445`.
- 868 K9 e (d) — **JA FAZ**. `app/ponto/services/declarar_dia.py:98–134`, `app/chamados/services/tarefa_do_dia.py:1075–1093`.
- 868 (a), (b), (c), (e) — **FECHAR**, dano atual [nao medido]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:534`, `app/chamados/rejuncao.py:133–152`, `app/chamados/services/fio.py:1436–1461,1591–1600`, `app/chamados/models.py:3038,3580`.

Consultas e referências complementares enviadas ao agente principal. Produção atual [nao verificado].

## 02/01 05:42 · sessao d7e4c356a807 · - · - · origem=Ronald (tmux)

- 836 — JA FAZ. O wizard mostra e grava domingo. A chave antiga `06` pertence à lista ao DP. `app/escala/views_wizard.py:107`, `app/templates/escala/wizard_tipo_escala.html:278`, `app/escala/models.py:290`, `app/docs/BACKLOG.md:836`.
- 840 — ESPERA PALAVRA. O calendário usado ainda é sobrescrito no mesmo registro. Corte exige versão e aval próprio, com censo fechado. O121 encerrou em 24/12. `app/escala/folgas.py:824`, `app/docs/CORTES.md:798`, `app/docs/CORTES.md:982`, `app/docs/BACKLOG.md:1419`.
- 871 — JA FAZ. Confirmação de substituição e quebra de linha implementadas. `app/templates/escala/folga_calendario_editar.html:124`, `app/templates/core/_dialogo.html:122`.
- 873 — FECHAR entrada independente. Clique interno já preserva o diálogo. Lacuna de teste registrada, dano em produção [nao verificado]. `app/templates/core/_dialogo.html:159`, `app/docs/BACKLOG.md:873`.

Consultas e referências complementares encaminhadas ao agente principal. Nenhuma escrita ou suíte executada. [nao verificado]

## 02/01 05:41 · sessao 29c977641f64 · FILA-POR-CAUSA-EM-LOTE · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/chamados/services/fila_por_causa.py:209

**Decisões implementadas**

- G-1. Disputa compartilhada por identidade, colaborador reaproveitado da fila e célula carregada por prefetch. [fila_por_causa.py:210](chamados/services/fila_por_causa.py#L210)
- G-2. Colaboradores ausentes da fila são carregados em lote, com suas empresas. A tranca recebe essas instâncias. [fila_por_causa.py:211](chamados/services/fila_por_causa.py#L211), `chamados/juizes.py:1355`.
- G-3. A carga das perguntas mantém todos os campos e delega o julgamento ao juiz existente. [fila_por_causa.py:216](chamados/services/fila_por_causa.py#L216)
- G-4. O teste espera 20 consultas tanto para 3 quanto para 12 chamados. [test_fila_por_causa.py:322](chamados/tests/test_fila_por_causa.py#L322)

**Consultas previstas por tamanho** (3 e 12)

| Origem | Consultas |
|---|---:|
| Fila — `fila_por_causa.py:163` | 1 |
| Células e vínculos — `escala/alimentacao.py:379` | 2 |
| Feriados, fase, batidas e previstos — `fila_por_causa.py:180-206` | 4 |
| Eleição das disputas — `chamados/services/fio.py:180-195` | 2 |
| Perguntas, células e decisões — `fila_por_causa.py:216-217` | 3 |
| Trancas das duas competências — `chamados/juizes.py:1225` | 2 |
| Usuário de sistema — `chamados/juizes.py:1433` | 1 |
| Leitura dos toques — `chamados/juizes.py:1474-1529` | 5 |
| **Total** | **20** |

Pessoas externas à fila acrescentam uma consulta em lote quando presentes (`fila_por_causa.py:211`). Contagem em execução [nao verificado].

**Objetos por pergunta:** de até cinco objetos ORM na junção para um objeto `PerguntaDisputa`, mais as decisões correspondentes e as relações compartilhadas (`fila_por_causa.py:216-221`). A eleição pelo destino ainda tem sua própria junção em `chamados/services/fio.py:188`.

**Teto acumulado contra o pai da BASE**

| | Entradas | Teto |
|---|---:|---:|
| Produto | 30 | 45 |
| Teste | 90 | 90 | [nao verificado]

Somente os dois arquivos autorizados foram editados. Sintaxe e `git diff --check` passaram.

**RED-CERTO e defeitos a plantar**

Ambos devem morrer em `test_fila_por_causa.py:314`, no teste `test_consultas_independem_do_tamanho`. [nao verificado]

1. Em `fila_por_causa.py:217`, trocar `.prefetch_related('celula', 'decisoes')` por `.select_related('disputa__colaborador__empresa', 'celula').prefetch_related('decisoes')`. Restaura as montagens repetidas e as 19 consultas.
2. Em `fila_por_causa.py:220`, apagar `pergunta.disputa = disputas_por_id[pergunta.disputa_id]`. Reintroduz consultas individuais durante a leitura da tranca.

RED na BASE, mutantes, suíte e desempenho da fila inteira [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

## 02/01 05:41 · sessao 5d68f00315bc · SOMBRA-MEMORIA-COMPARTILHADA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutante | onde: bin/tests/test_recursos_sourced.sh:104

- **K-1.** O selo carrega `recursos.sh` e exige pelo menos 192 MiB. Valor menor ou vazio acusa `recursos.sh/shm-valor`. `bin/tests/test_recursos_sourced.sh:104-105`
- **K-2.** A mensagem restringe a cura destrutiva à senha trocada e manda preservar o volume na cura de memória. Comando e rc preservados. `bin/sombra_db.sh:83-84`

**Mutante:** substituir `268435456` por `67108864` em `bin/recursos.sh:83`. Resultado esperado: `VERMELHO 5`, rc 1. Execução [nao verificado].

**Teto contra o pai da BASE:** 12/25 linhas de produto e 7/15 de teste, conforme `git diff --numstat HEAD^`. [nao verificado]

Sintaxe dos dois scripts e `git diff --check` passaram. Diff entregue na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=bin/sombra_db.sh:83, testemunha=bin/recursos.sh:83, RED=bin/tests/test_recursos_sourced.sh:104, quem-mais-le=bin/sombra.sh:115, bin/sonda_leitura.sh:104, bin/simular_folha.sh:68, juizes novos=0, padrao=n/a (instrumento)

## 02/01 05:39 · sessao 3eedc238b04d · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: sessão executar a suíte | onde: app/core/tests/test_medida_turno_do_par.py:430

- **H-1:** registrado `ponto/management/commands/escalonar_chamados_supervisao.py::_em_janela_comercial` na ordem solicitada (430).
- **H-2:** reunidos os argumentos `uf` e `municipio`, antes nas linhas 499–500 de `app/chamados/tests/test_porta_chamado_ciclo.py`. A linha resultante tem 140 colunas e a AST permaneceu idêntica.

**Teto conferido contra o pai da BASE:**

- Produto: 24/35 linhas.
- Testes: 70/70 linhas (39 + 1 + 30). [nao verificado]

**Mutante:** retirar a entrada da linha 430 reproduz o motivo do RED registrado em `x_1_queda.txt:1`, pela igualdade exigida em `app/core/tests/test_medida_turno_do_par.py:653`.

Diff entregue na cópia, sem commit. Suíte e morte do mutante [nao verificado], conforme solicitado. [nao verificado]

## 02/01 05:28 · sessao 7c3735eca094 · FILA-POR-CAUSA-EM-LOTE · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/chamados/tests/test_fila_por_causa.py:314

Diff entregue na cópia, sem commit. Sintaxe Python e `git diff --check` conferidos. Execução dos testes [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| F-1 | Uma chamada ao leitor de disputas em lote. `app/chamados/services/fila_por_causa.py:208` |
| F-2 | Perguntas e decisões carregadas previamente, entregues ao juiz existente. `app/chamados/services/fila_por_causa.py:209-235` |
| F-3 | Mapa de colaboradores e `tranca_da_consulta` existentes. `app/chamados/services/fila_por_causa.py:211-218` |
| F-4 | Célula carregada junto ao chamado. `app/chamados/services/fila_por_causa.py:163` |
| F-5 | `toques` reaproveita `p['dias']`. `app/chamados/services/fila_por_causa.py:328` |
| F-6 | Preservada a condição de feriado, inclusive FERI-01. `app/chamados/services/fila_por_causa.py:237` |
| F-7 | Erro na busca em lote propaga e interrompe a partição inteira. `app/chamados/services/fila_por_causa.py:208` |
| F-8 | Casos por gaveta e custo com 3 e 12 pessoas distintas. `app/chamados/tests/test_fila_por_causa.py:282-327` |

### Teto

| Arquivo | Linhas adicionadas | Teto |
|---|---:|---:|
| `app/chamados/services/fila_por_causa.py` | 24 | 45 |
| `app/chamados/tests/test_fila_por_causa.py` | 90 | 90 |

15 testes novos, sendo o maior de 14 linhas. `app/chamados/tests/test_fila_por_causa.py:282-327`

### Consultas esperadas

**19 consultas tanto para 3 quanto para 12 chamados**, pela composição estática abaixo. Medição efetiva [nao verificado].

| Origem | Consultas |
|---|---:|
| Fila, colaborador, empresa e célula (`fila_por_causa.py:163`) | 1 |
| Vínculos (`escala/alimentacao.py:354`) | 2 |
| Feriados (`fila_por_causa.py:179`) | 1 |
| Fase (`fila_por_causa.py:186`) | 1 |
| Batidas e dias previstos (`fila_por_causa.py:192-204`) | 2 |
| Disputas diretas e por destino (`chamados/services/fio.py:167`) | 2 |
| Perguntas e decisões (`fila_por_causa.py:209-210`) | 2 |
| Trancas das duas competências (`chamados/juizes.py:1225`) | 2 |
| Usuário sistema e trilhas de toque do dia trancado (`chamados/juizes.py:1426-1532`) | 6 |
| **Total** | **19** |

A leitura da tranca depende das combinações distintas de empresa e competência. `app/chamados/juizes.py:1225-1230`

### RED e cinco defeitos a plantar

O teste de custo deve cair na BASE pelas consultas individuais de disputa, célula, perguntas e tranca. `app/chamados/tests/test_fila_por_causa.py:314` — RED efetivo [nao verificado].

| Defeito | Trecho literal → troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| Busca individual | `disputas_do_chamado_em_lote([ch.pk for ch in fila])` → `{pk: d for ch in fila for pk, d in disputas_do_chamado_em_lote([ch.pk]).items()}` | `test_consultas_independem_do_tamanho` |
| Abandono do juiz | `if disp.respostas_sem_veredito(perguntas=perguntas):` → `if perguntas:` | `test_resposta_validada`, `test_resposta_materializada`, `test_resposta_trancada` |
| Tranca individual | `with tranca_da_consulta(perguntas):` → `with tranca_da_consulta([]):` | `test_consultas_independem_do_tamanho` |
| Célula sob demanda | `.select_related('colaborador__empresa', 'celula')` → `.select_related('colaborador__empresa')` | `test_consultas_independem_do_tamanho` |
| Recálculo dos dias | `dias = p.get('dias')` → `dias = None` em `toques` | `test_consultas_independem_do_tamanho` |

Locais dos mutantes em `app/chamados/services/fila_por_causa.py:208`, `:235`, `:218`, `:163` e `:328`. Certificação dos cinco [nao verificado].

Os casos por regra têm resultado esperado declarado diretamente, incluindo as cinco situações de disputa e as demais gavetas. Seus selos devem passar também na BASE. `app/chamados/tests/test_fila_por_causa.py:282-312`

Redução do tempo em produção [nao verificado].

## 02/01 05:23 · sessao 11a9b5a347ec · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir selo e cura destrutiva | onde: bin/tests/test_recursos_sourced.sh:103 e bin/sombra_db.sh:83

**1. Nascimento — nenhum caminho alternativo encontrado na cópia.**

O nascimento declara `--shm-size` e o ajuste termina na conferência obrigatória. `bin/sombra_db.sh:96-115`

**Fila 1.** O compose principal está ignorado pelo Git e ausente da cópia. Seu conteúdo efetivo está [nao verificado]. A documentação confirma que o banco nasce fora dele. `.gitignore:41`, `app/docs/INFRA.md:45-48`

**2. O que para enquanto o banco tem 64 MiB**

| Leitor | Consequência |
|---|---|
| `sombra.sh` | Mostra a divergência e sai 1. Para o refazer completo, bloco, `--rodar` e `--com-a-sombra`. `bin/sombra.sh:86,113-118,329,455,592,623` |
| `sonda_leitura.sh --sombra` | Sai 1 antes da sonda, ocultando a mensagem detalhada da conferência. `bin/sonda_leitura.sh:103-105` |
| `simular_folha.sh` | Consulta o carimbo e a cobertura da competência. Pode prosseguir com 64 MiB se ambos estiverem válidos. `bin/simular_folha.sh:68-70`, `bin/sombra.sh:545-568,219-231` |

O cron encadeia refazer e bloco com `&&`. Portanto, o ensaio noturno para antes do bloco. `app/config/crons.py:404`

**Fila 2.** A conferência do carimbo, usada também pelo deploy, pela trava e pelo placar, continua sem verificar ShmSize. O refazer incremental também não chama `garantir_sombra_db`. `bin/deploy.sh:144`, `bin/trava.sh:52`, `bin/placar_code.sh:155`, `bin/sombra.sh:195-217,545-568`

**3. Cura — bloqueio adicional**

A cura específica de ShmSize tem a ordem correta e preserva o volume nomeado. O script não executa remoção nem parada automática. `bin/sombra_db.sh:46,69-71,91-115`

**Bloqueio 1.** Se também falhar o login TCP, a mesma conferência imprime uma instrução preexistente de `docker volume rm $VOL`. Segui-la elimina o volume que a nova cura manda preservar. Os dois diagnósticos podem aparecer na mesma execução. `bin/sombra_db.sh:68-84,100`

**4. Memória — fila 3**

- Contêiner: 3.072 MiB − 256 MiB de shm − 384 MiB de `shared_buffers` = **2.432 MiB** para os demais consumos. `bin/recursos.sh:78-83`, `bin/sombra_db.sh:48,97-98`
- Máquina: 16 GB declarados. Seis cadeias de 2 GiB mais o teto de 3 GiB da sombra já somam 15 GiB nominais. `bin/recursos.sh:2,66-78`

O tamanho cabe no teto padrão individual. O consumo simultâneo efetivo e eventuais sobrescritas de `SOMBRA_DB_MEM` estão [nao verificado].

**5. Selo — bloqueio 2**

Trocar `268435456` por `67108864` em `bin/recursos.sh:83` faria o banco nascer novamente com 64 MiB e aceitar esse mesmo tamanho na conferência. `bin/sombra_db.sh:68,98`

O selo continuaria verde por leitura estática. Cobra a referência à variável, mas nunca seu valor. `bin/tests/test_recursos_sourced.sh:97-103`

Falta o quarto defeito no ensaio de mutação. Os três apresentados em `x_4_prova.txt:3-5` não exercitam essa redução.

**6. Mensagem do commit — fila 4** [nao verificado]

- **64 MB, pico e estouro:** sustentados pelo erro raspado e pela medida. `x_2_medida.txt:1-3`
- **Ensaio vermelho em 02/01, passo 0732:** [nao verificado].
- **Sem ensaio verde nada sobe:** afirmação absoluta incorreta. Existem exceções no portão do deploy. `bin/deploy.sh:133-149`
- **Nascimento com 256 MiB e recusa de tamanho inferior:** verdadeiro pela leitura do código. `bin/recursos.sh:83`, `bin/sombra_db.sh:68-71,98`
- **Recriação manual preservando o volume:** verdadeira para a cura específica de ShmSize, ressalvado o bloqueio 1. `bin/sombra_db.sh:69-71,83`
- **Conclusão bem-sucedida da consulta após a recriação:** [nao verificado]. O anexo x_4 comprova o selo, não a consulta.

Conferência exclusivamente por leitura.

## 02/01 05:19 · sessao 437da90a559a · SOMBRA-MEMORIA-COMPARTILHADA · construtor · origem=Code

RESUMO: achado | proximo: certificar RED e recriar o banco no pouso | onde: bin/sombra.sh:115

Diff entregue na cópia, sem commit. [nao verificado]

**Decisões**

- S-1. Declarados 256 MiB, com data e pico medido. `bin/recursos.sh:81-84`
- S-2. Acrescentado `--shm-size "$SOMBRA_DB_SHM_BYTES"`. `bin/sombra_db.sh:98`
- S-3. Conferência em bytes, recusa abaixo do mínimo e instrução de cura manual preservando o volume. `bin/sombra_db.sh:64-71,88`
- S-4. Ramo de `docker update` intacto. `bin/sombra_db.sh:103-106`
- S-5. **Recriação obrigatória no mesmo ato do pouso.** Com 64 MiB, a guarda falhará e encerrará o ensaio antes do bloco. `bin/sombra.sh:86,113-117,455`
- S-6. Três cobranças estáticas acrescentadas ao selo existente. `bin/tests/test_recursos_sourced.sh:97-100`

**RED e mutantes a plantar**

| Trecho literal | Troca | Selo que deve cair |
|---|---|---|
| `--shm-size "$SOMBRA_DB_SHM_BYTES"` (`bin/sombra_db.sh:98`) | Remover a linha | `bin/tests/test_recursos_sourced.sh:97` |
| `{{.HostConfig.ShmSize}}` (`bin/sombra_db.sh:64`) | `{{.HostConfig.Memory}}` | `bin/tests/test_recursos_sourced.sh:99` |
| `rc=1; }` (`bin/sombra_db.sh:71`) | `rc=0; }` | `bin/tests/test_recursos_sourced.sh:100` |

As três cobranças encontram suas respectivas regras ausentes na BASE. RED e mordidas aguardam certificação pelo Code. [nao verificado]

**Teto** (`git diff --numstat`)

| Arquivo | Linhas inseridas |
|---|---:|
| `bin/recursos.sh` | 5 |
| `bin/sombra_db.sh` | 6 |
| `bin/tests/test_recursos_sourced.sh` | 6 |

Produto **11/25**. Teste **6/15**. [nao verificado]

`bash -n` e `git diff --check` passaram nos arquivos alterados. Suíte, mutantes e suficiência em execução [nao verificado]. [nao verificado]

## 02/01 05:19 · sessao 61fcd53946a5 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: liberar cerca, depois Validar | onde: app/ponto/tests/test_reconciliar_geofence.py:141

**1. Preservação dos casos**

Conferidos os dois diffs do x_3. Nenhuma conferência perdida.

| Caso | Conferência preservada | Prova |
|---|---|---|
| Cerca, seis chamados | Seis abertos antes do commit, seis estados finais e trilha dos resolvidos | `app/ponto/tests/test_reconciliar_geofence.py:144-158` |
| Batidas retiradas e posto sem pino | Três cenários, resultado da simulação e estado gravado | `app/ponto/tests/test_reconciliar_geofence.py:133-140` |
| Validar, portas | Texto, 405, três respostas 404 por posto, aviso e latitude | `app/core/tests/test_gestao_campo.py:304-310` |
| Comprovante falso | Duas adulterações, mensagem, registro integral e ausência de trilha | `app/core/tests/test_gestao_campo.py:311-315` |
| Mudança de dono | Transferência durante a trava, 404, latitude e acesso posterior | `app/core/tests/test_gestao_campo.py:316-322` |
| Correção pela central | Redirecionamento, chamada única da trava, ausência de trilha e botão | `app/core/tests/test_gestao_campo.py:323-328` |
| Limite de distância | Mesmas duas latitudes, resultados esperados e redirecionamentos | `app/core/tests/test_gestao_campo.py:329-333` |
| Dois toques | Dois POSTs, parâmetros adulterados, registro integral, trilha única com autor e valores, desaparecimento do botão | `app/core/tests/test_gestao_campo.py:770-781` |

O redirecionamento extraído para `_post_validar` conserva os argumentos do assert original. `app/core/tests/test_gestao_campo.py:59`

**2. Sonda da trava**

- A thread executa a consulta dentro de seu próprio `atomic`, com `nowait=True`, `no_key=True` e o PK recebido. O `finally` fecha sua conexão. `app/ponto/tests/test_reconciliar_geofence.py:14-18`, `app/chamados/tests/test_resolver_lavrado.py:119-123`
- Cada tentativa começa registrada como `None`. Somente a exceção preenche o código SQL. Ambas as portas exigem lista não vazia e conjunto exatamente igual a `{'55P03'}`. `app/ponto/tests/test_reconciliar_geofence.py:154`, `app/core/tests/test_gestao_campo.py:776`
- A sonda ocorre durante a classificação da cerca e durante a leitura do lugar no Validar, após a aquisição da respectiva trava. `app/ponto/services/geofence.py:501-513`, `app/core/views_gestao_campo.py:178-182`

Os quatro defeitos plantados foram detectados pelos respectivos testes testemunhas, conforme `x_4_prova.txt:4-5` e `x_4_prova.txt:9-10`. [nao verificado]

**3. Isolamento**

As duas classes são `TransactionTestCase` e explicitam a ausência de bloco atômico na entrada dos testes testemunhas. Na cerca, a revisão é disparada pelo `on_commit` real. `app/ponto/tests/test_reconciliar_geofence.py:121-154`, `app/ponto/signals.py:337-348`, `app/core/tests/test_gestao_campo.py:766-776`

As montagens recriam os registros necessários, inclusive usuário sistema, permissão e setores. A limpeza segue o ciclo de vida de `TransactionTestCase`. Ambos os relógios usam o decorador `freeze_time`, com escopo da classe. `app/ponto/tests/test_reconciliar_geofence.py:22-77`, `app/ponto/tests/test_reconciliar_geofence.py:121-125`, `app/core/tests/test_gestao_campo.py:64-80`, `app/core/tests/test_gestao_campo.py:766-769`, `app/colaboradores/tests/test_ligacao_conta.py:35-42`

**4. Independência dos comboios**

A dependência agora aponta do Validar para a cerca. A cerca usa `_em_conexao` de chamados. O x_4 registra a cura isolada da cerca com 97 testes verdes. `app/ponto/tests/test_reconciliar_geofence.py:7-18`, `app/core/tests/test_gestao_campo.py:5`, `x_4_prova.txt:2-3`

Existência histórica de cada import na base `3ba7f482f8` [nao verificado]. A cópia não contém metadados Git.

**5. Selo**

As duas portas satisfazem o critério textual do selo, cada uma no seu app. O declarado permanece 5. `bin/tests/test_atomicidade_da_porta.sh:106-121`, `app/ponto/tests/test_reconciliar_geofence.py:122-151`, `app/core/tests/test_gestao_campo.py:767-774`

O RED fornecido no x_2 lista somente a cerca entre essas duas portas. A contagem final efetivamente emitida pelo selo [nao verificado].

**6. Mensagens**

As duas mensagens correspondem ao comportamento demonstrado, inclusive aquisição da trava, entrada fora da transação do teste e preservação dos resultados. A afirmação de alterações exclusivamente em testes é sustentada pelos diffs fornecidos no x_3. `app/ponto/tests/test_reconciliar_geofence.py:141-158`, `app/core/tests/test_gestao_campo.py:770-781`

**7. Tetos**

| Comboio | Entradas por arquivo, conforme x_3 | Total |
|---|---|---:|
| Cerca | `test_reconciliar_geofence.py` 50 + `test_resolver_atos.py` 40 | **90/90** |
| Validar | `test_gestao_campo.py` 63 + `test_smoke_validar_posto.py` 53 + `test_lugar_da_equipe.py` 85 + `test_medida_turno_do_par.py` 1 | **202/210** |

Recontagem independente contra os pais e comparação do uso de `;` com a volta 1 [nao verificado]. As linhas alteradas nos dois diffs respeitam 140 colunas.

Nenhum bloqueio constatado.

## 02/01 05:15 · sessao f9f07a164116 · ENTRADA-DUAS-0201 · leitura · origem=Code

RESUMO: achado | proximo: cura da memoria do banco de ensaio | onde: bin/sombra_db.sh:91

## A — FERI-01

**1. Resposta errada.** O robô atribui ao sistema uma cobrança legítima, indicando “Feriado que a grade nao leu”. A resposta efetivamente enviada a algum usuário está [nao verificado]. app/chamados/services/fila_por_causa.py:96,228-229

Exemplo de teste: 10/12/2026, Londrina, plantão 12x36 das 07h às 19h. O juiz declara trabalho previsto. Se a pessoa bateu nos dois dias previstos vizinhos, a gaveta correta é `dia_sem_declaracao`, da supervisão. app/chamados/tests/test_jv1_volta4_posto_do_dia.py:17-20,149-157; app/chamados/services/fila_por_causa.py:252-255

**2. Menor cura.** Consumir o mesmo predicado de `feriado_so_no_pagamento` da precedência, respeitando o previsto e o vínculo do dia. app/ponto/precedencia.py:403-445

Já existe `vinculos_dos_dias`, leitor em lote usado pela própria partição. Completar a carga com `celulas_do_periodo` e `folgas_do_periodo`. app/escala/alimentacao.py:54,87,354; app/chamados/services/fila_por_causa.py:172-179

O predicado `feriado_vira_folga` aceita feriados previamente carregados. A autoridade deve fornecer o resultado em lote, reaproveitando essas cargas. app/escala/models.py:1668-1691

**3. Tempo.** A partição levou 331 segundos para 6.246 chamados, diante dos 45 segundos do cliente do robô. anexo x_1_gaveta_medida.txt:3-4; mensageria/nucleo/core_client.py:249

- Consulta de disputa dentro do laço. Cura: `disputas_do_chamado_em_lote`, que já existe. app/chamados/services/fila_por_causa.py:207-226; app/chamados/services/fio.py:123-137,167-198
- Respostas pendentes por disputa. Carregar perguntas, decisões e trancas em lote e julgar por disputa. app/chamados/models.py:2099-2152; app/chamados/juizes.py:1335-1358
- Reaproveitar o mapa de dias da partição em `toques`. app/chamados/services/fila_por_causa.py:211,315-318
- Tempo atribuído a cada trecho e duração após a cura [nao verificado].

**4. Cruzamentos.**

- PIRAMIDE-DOS-JUIZES: direto. FERI-01 está registrado como leitor divergente do juiz F2. app/core/juizes.py:323,501; app/docs/BACKLOG.md:2436,3403
- AEJ-GERADOR: cruzamento direto [nao verificado]. app/docs/CORTES.md:4950,4965
- CENTRAL-DE-ACAO-LISTA-F5: os contratos tratam de outros leitores e recortes. Cruzamento direto [nao verificado]. app/docs/CORTES.md:4799-4821
- GESTAO-DE-CAMPO-CELULAR: cruzamento direto [nao verificado]. app/docs/CORTES.md:3617-3625,3154-3165

### Entrada de obra A

(1) Sistema erra a classificação. app/chamados/services/fila_por_causa.py:228-229

(2) Pelo menos 60 chamados de 33 pessoas afetadas, entre 150 chamados de 95 pessoas na gaveta. Restantes, dias distintos, minutos por competência e conferência da competência anterior [nao verificado]. anexo x_1_gaveta_medida.txt:4-5

(3) Cabe na correção do leitor existente, sem nova porta. app/core/juizes.py:501

(4) Depende do F2 da PIRAMIDE. A P4 está fechada e os consertos exigem palavra específica. app/docs/CORTES.md:4701,4708,4714

(5) Teto proposto de 90 linhas de produto, 100 de teste, duas voltas. CLAUDE.md:277-281 [nao verificado]

(6) Levar à próxima colheita da dona, conforme a regra de revisão. CLAUDE.md:284-289

**SAÍDA: ESPERA PALAVRA.** Destino proposto FATIA DE PIRAMIDE-DOS-JUIZES, sujeito à definição da dona e à medida restante. app/docs/CORTES.md:4701; CLAUDE.md:265-276

### Pedido condicional do construtor A

CASO-DE-ORIGEM — Plantão previsto no feriado cai na gaveta errada. anexo x_1_gaveta_medida.txt:5

ARQUIVOS — `app/chamados/services/fila_por_causa.py`, `app/ponto/precedencia.py`, `app/core/juizes.py` e `app/chamados/tests/test_fila_por_causa.py:178-205`.

decisoes — Consumir F2 em lote, baixar o leitor divergente do registro e medir a partição inteira. app/core/juizes.py:501; app/ponto/tests/test_contract_juiz_feriado.py:38-53

RED — Plantão 12x36 previsto deve escapar da gaveta de feriado. Cai hoje pela condição da linha 228. Selar também feriado que suprime trabalho, exclusividade das gavetas e ausência de consultas por chamado. app/chamados/services/fila_por_causa.py:207-229; app/chamados/tests/test_fila_por_causa.py:124-135,178-205

leitores — API, comando, ferramenta do robô e bloqueios do fechamento. app/api/views_mensageria.py:1602; app/chamados/management/commands/fila_por_causa.py:12; mensageria/nucleo/ferramentas.py:1448; app/chamados/services/fila_por_causa.py:349

escritores — Indiretos do placar e pauta. app/core/management/commands/lavrar_badge_navbar.py:59-85; app/folha/management/commands/pre_fechamento.py:42-60

perguntas de lei — 0. L-001 e L-002 já mandam ler a autoridade existente. app/docs/LEIS.md:59-60

PROIBIDO — Segundo juiz, alteração de dinheiro, abertura da P4 por iniciativa própria. app/docs/CORTES.md:4714

TETO — 90 linhas de produto, 100 de teste, duas voltas. Proposta pelas regras de CLAUDE.md:277-281. [nao verificado]

## B — Memória do banco de ensaio

**5. Menor cura.** Proponho 256 MiB (`268435456` bytes), em `SOMBRA_DB_SHM_BYTES`, junto de `SOMBRA_DB_MEM`, cujo teto atual é 3 GiB. bin/recursos.sh:71-79

O pico de 49.524 kB deixa apenas 16.012 kB dos 65.536 kB disponíveis. O erro registra pedido de 32 MiB. A proposta dá aproximadamente cinco vezes o pico medido. Suficiência após a cura [nao verificado]. anexo x_2_memoria_do_ensaio.txt:1-3

- Nascimento com `--shm-size "$SOMBRA_DB_SHM_BYTES"`. bin/sombra_db.sh:86-95
- `--conferir` compara `HostConfig.ShmSize` em bytes, sai 1 quando divergir e informa a necessidade de recriação manual. bin/sombra_db.sh:57-83
- Sob a trava do ensaio, o operador para e remove somente `sombra_db`, preserva `sombra_db_data`, executa novamente `bin/sombra_db.sh` e confere. O nascimento já monta esse volume nomeado. bin/sombra_trava.sh:21-39; bin/sombra_db.sh:46,88-94

**6. Selo.** O bloco 5 já cobra cpuset, restart e memória no nascimento e ajuste. bin/tests/test_recursos_sourced.sh:88-105

Linha RED proposta:

```sh
echo "$_j" | grep 'docker run' | grep -q -- 'shm-size "\$SOMBRA_DB_SHM_BYTES"' || _f5="$_f5 docker-run/shm"
```

Cai hoje porque o nascimento não contém a flag. bin/sombra_db.sh:91-94

**7. Corte.** “Instrumento novo so por bug provado travando a fila.” app/docs/PROMPTS.md:3502

O caso cabe na exceção. O erro de memória está no anexo, e o deploy exige ensaio verde. As seis horas de atraso informadas no enunciado estão [nao verificado] no anexo. app/docs/BACKLOG.md:3445; bin/deploy.sh:144-148

### Entrada de obra B

(1) Bug do instrumento provado. bin/sombra_db.sh:91-94; anexo x_2_memoria_do_ensaio.txt:1-3

(2) Ensaio afetado e dois episódios em produção. Impacto por pessoa, dia e competência [nao verificado]. anexo x_2_memoria_do_ensaio.txt:2-4

(3) Cabe no nascimento e na conferência existentes. bin/sombra_db.sh:57-109

(4) Dependência de juiz de negócio [nao verificado].

(5) Teto proposto de 25 linhas de produto, 15 de teste, uma volta. CLAUDE.md:277-281 [nao verificado]

(6) Instrumento com pouso próprio. A revisão de obras de produto não se aplica. CLAUDE.md:284-289; app/docs/LEIS.md:133

**SAÍDA: OBRA.** Exceção de bug que trava pouso. app/docs/PROMPTS.md:3502

### Pedido do construtor B

CASO-DE-ORIGEM — Ensaio vermelho por falta de memória compartilhada. anexo x_2_memoria_do_ensaio.txt:1-3

ARQUIVOS — `bin/recursos.sh:78`, `bin/sombra_db.sh:57`, `bin/tests/test_recursos_sourced.sh:88`.

decisoes — 256 MiB na fonte, flag no nascimento, conferência exata e recriação manual preservando volume. bin/sombra_db.sh:57-95

RED — Cobrança da flag na criação e conferência recusando os 64 MiB atuais. bin/tests/test_recursos_sourced.sh:92-101

leitores — Ensaio e sonda de leitura. bin/sombra.sh:108-118; bin/sonda_leitura.sh:98-105

escritores — Nascimento do contêiner. bin/sombra_db.sh:86-95

perguntas de lei — 0. Ajuste técnico do instrumento. CLAUDE.md:197-207

PROIBIDO — Apagar automaticamente contêiner ou volume, tocar produção, contornar ensaio. bin/sombra_db.sh:18-21,46; bin/deploy.sh:144-148

TETO — 25 linhas de produto, 15 de teste, uma volta. Proposta conforme CLAUDE.md:277-281. [nao verificado]

## 02/01 05:14 · sessao 6b2482e79a72 · - · - · origem=Ronald (tmux)

- A: FERI-01 continua livre, mas está declarada como desvio do juiz F2 (`app/docs/BACKLOG.md:3403`, `app/core/juizes.py:323,501`). Destino proposto FATIA DE PIRAMIDE-DOS-JUIZES, com ESPERA PALAVRA para construir. A P4 segue fechada, e cada conserto necessita de palavra específica (`app/docs/CORTES.md:4693,4701,4708,4714`).
- AEJ, Central e Gestão de Campo não apresentam cruzamento direto comprovado com FERI-01. Seus contratos tratam de outros leitores e autoridades (`app/docs/CORTES.md:4950,4965,4801-4819,3617-3625,3154-3165`).
- B: OBRA de instrumento. O corte FIM-DAS-FERRAMENTAS-0412-1830 permite instrumento novo por bug provado travando fila (`app/docs/PROMPTS.md:3502`). A moratória anterior foi suspensa (`app/docs/CORTES.md:986`). A recriação exclusivamente do contêiner de ensaio, preservando o volume, não consta nas hipóteses de `!` (`CLAUDE.md:193-196`). Pouso próprio, L-105 (`app/docs/LEIS.md:133`).
- Item (6) exige rever (1), (3) e (5) na próxima colheita de verificador de obra de produto com passo nas últimas 24 horas, ou quando ganhar vaga (`CLAUDE.md:284-289`).
- Leis aplicáveis L-001, L-002, L-005 e L-105 (`app/docs/LEIS.md:59-60,63,133`). Nenhuma pergunta de lei nova identificada.

## 02/01 05:13 · sessao 8c8feee50e38 · - · - · origem=Ronald (tmux)

A leitura confirma o defeito registrado em `app/docs/BACKLOG.md:3403` e `app/core/juizes.py:501`. A autoridade é `_F2`, `fatos_do_dia`, registrada em `app/core/juizes.py:171,323`.

A saída proposta é **FATIA DE PIRAMIDE-DOS-JUIZES**, com teto de 90 linhas de produto, 100 de teste e duas voltas. A estratificação da competência inteira e anterior permanece [nao verificado]. [nao verificado]

A cura envolve alimentar o mesmo predicado de feriado em lote, aproveitar `vinculos_dos_dias` (`app/escala/alimentacao.py:354`), `disputas_do_chamado_em_lote` (`app/chamados/services/fio.py:167`) e julgar as perguntas carregadas via `sem_veredito_entre` (`app/chamados/models.py:2119`), com tranca em lote (`app/chamados/juizes.py:1335`).

O RED deve distinguir plantão previsto no feriado de feriado que suprime trabalho, usando a lei já selada em `app/ponto/tests/test_a2_precedencia.py:278-330`, e impedir consultas por chamado na partição (`app/chamados/services/fila_por_causa.py:207-229`). A troca exige baixar o leitor pendente pelo contrato em `app/ponto/tests/test_contract_juiz_feriado.py:38-53`.

## 02/01 05:13 · sessao 7a647b7e6106 · - · - · origem=Ronald (tmux)

**B — saída proposta OBRA**, instrumento com pouso próprio (app/docs/LEIS.md:133).

- Origem: `bin/sombra_db.sh:86-95` cria o contêiner sem `--shm-size`. O teto de RAM de 3 GiB já mora em `bin/recursos.sh:71-79`.
- Proposta: 256 MiB de memória compartilhada, definidos em bytes ao lado de `SOMBRA_DB_MEM`. É cerca de cinco vezes o pico fornecido em x_2, com margem para a alocação adicional de 32 MiB que falhou. Suficiência após a cura [nao verificado].
- Cobrar `HostConfig.ShmSize` em `bin/sombra_db.sh:57-66`, com igualdade ao valor esperado, saída 1 e instrução de recriação manual.
- Após obter a trava existente (`bin/sombra_trava.sh:21-39`), o operador para e remove apenas `sombra_db`, preserva `sombra_db_data`, executa `bin/sombra_db.sh` e `--conferir`. O nascimento já monta esse volume em `bin/sombra_db.sh:88-94`.
- RED: acrescentar ao bloco 5 de `bin/tests/test_recursos_sourced.sh:92-101` a cobrança de `--shm-size "$SOMBRA_DB_SHM_BYTES"` na linha de `docker run`. Cai hoje pela ausência da flag. Testar também divergência no `--conferir`.
- Leitores: `bin/sombra.sh:108-118`, `bin/sonda_leitura.sh:98-105`. Escritor do nascimento: `bin/sombra_db.sh:86-95`.
- Moratória vigente, com exceção literal para “bug provado que trave pouso de produto” (app/docs/BACKLOG.md:3445). O deploy exige ensaio verde de hoje (`bin/deploy.sh:144-148`, `bin/sombra.sh:545-568`). A exceção cabe neste caso.
- Teto proposto: 25 linhas de produto, 15 de teste, uma volta. Perguntas de lei: 0 (`CLAUDE.md:197-207`). A entrada (6) trata de reexaminar obras de produto vivas, portanto não se aplica ao instrumento (`CLAUDE.md:284-289`). [nao verificado]

## 02/01 05:11 · sessao b2f4e38d9844 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: verde | proximo: Code executar selo, suíte e quatro mutantes | onde: app/ponto/tests/test_reconciliar_geofence.py:14

Diff entregue na cópia, sem commit. Sintaxe, largura das linhas e tetos conferidos. Execução da suíte e dos mutantes [nao verificado]. [nao verificado]

### Decisões

- **V-1** — Sonda transferida para a cerca, com import no sentido correto. `app/ponto/tests/test_reconciliar_geofence.py:14`, `app/core/tests/test_gestao_campo.py:5`.
- **V-2** — Reaproveitamento de `_em_conexao`, montagem compartilhada dos dois casos da cerca e retirada da sonda duplicada. `app/ponto/tests/test_reconciliar_geofence.py:9`, `:122`.
- **V-3** — Imports internos conferidos com `git show 3ba7f482f8`, inclusive `_em_conexao`, presente em `app/chamados/tests/test_resolver_lavrado.py:119`.
- **V-4** — Preservadas a entrada sem transação, a recusa `55P03` e a conferência dos seis chamados abertos antes do commit. `app/ponto/tests/test_reconciliar_geofence.py:142`, `:153`, `:154`, `app/core/tests/test_gestao_campo.py:771`, `:776`.
- **V-5** — Uso de ponto e vírgula reduzido. O maior teste alterado tem 18 linhas. As linhas acrescentadas têm até 140 colunas. `app/ponto/tests/test_reconciliar_geofence.py:141`, `app/core/tests/test_gestao_campo.py:770`.

### Teto conferido por `git diff --numstat`

| Comboio | Arquivo | Linhas novas |
|---|---|---:|
| Cerca | `app/ponto/tests/test_reconciliar_geofence.py:14` | 50 |
| Cerca | `app/chamados/tests/test_resolver_atos.py:256` | 40 |
| | **Total cerca** | **90/90** |
| Validar | `app/core/tests/test_gestao_campo.py:51` | 63 |
| Validar | `app/core/tests/test_smoke_validar_posto.py:25` | 53 |
| Validar | `app/ponto/tests/test_lugar_da_equipe.py:34` | 85 |
| Validar | `app/core/tests/test_medida_turno_do_par.py:389` | 1 |
| | **Total Validar** | **202/210** |

### Conferências preservadas

- Cerca: retiradas, posto efetivo sem pino, substituições, seis estados finais e trilha de encerramento. `app/ponto/tests/test_reconciliar_geofence.py:133`, `:141`, `:155`.
- Validar: portas, comprovante falso, mudança de dono, correção pela central e limites de distância. `app/core/tests/test_gestao_campo.py:304`, `:311`, `:316`, `:323`, `:329`.
- Dois toques, alteração exclusiva das coordenadas, auditoria e desaparecimento do botão. `app/core/tests/test_gestao_campo.py:770`.

### RED e mutantes para o Code

Os dois módulos são nomeados nos respectivos arquivos com `TransactionTestCase`, satisfazendo estaticamente o critério de `bin/tests/test_atomicidade_da_porta.sh:116`.

| Defeito | Trecho literal → troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| Cerca sem transação | `with transaction.atomic():` → `if True:` — `app/ponto/services/geofence.py:501` | `test_origem_edicao_do_posto_e_substituicoes`, `app/ponto/tests/test_reconciliar_geofence.py:141` |
| Cerca sem trava | `travados = set(Posto.objects.select_for_update(no_key=True).filter(` → `travados = set(Posto.objects.filter(` — `app/ponto/services/geofence.py:503` | Mesmo teste, conferência `55P03` na linha 154 |
| Validar sem transação | `with transaction.atomic():` → `if True:` — `app/core/views_gestao_campo.py:178` | `test_validar_dois_toques_so_gravam_coordenadas`, `app/core/tests/test_gestao_campo.py:770` |
| Validar sem trava | `get_object_or_404(Posto.objects.select_for_update(no_key=True), pk=pk, ativo=True)` → `get_object_or_404(Posto.objects, pk=pk, ativo=True)` — `app/core/views_gestao_campo.py:179` | Mesmo teste, conferência `55P03` na linha 776 |

Resultado efetivo do RED e morte dos quatro mutantes [nao verificado].

## 02/01 05:01 · sessao 1dcc81124072 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes, suíte e opus final | onde: app/chamados/juizes.py:1753

Lote 4 construído na cópia, sem commit. A porta antiga e o comparador foram aposentados. A tarefa do dia permanece como autoridade vigente (`app/core/juizes.py:295`).

## Teto

Contagem pelo `git diff --numstat HEAD`:

| Categoria | Entraram | Saíram | Teto |
|---|---:|---:|---:|
| Produto | 9 | 310 | 10 |
| Testes | 60 | 535 | 60 | [nao verificado]

Todo o escopo do construtor coube na primeira volta.

## Decisões

| Decisão | Entrega |
|---|---|
| A-1 | Função antiga e comparador apagados. `alimentar_fila`, `alimentar_portas` e `fio_pelos_verbos` preservados. `app/chamados/juizes.py:1830,1863,1927`. |
| A-2 | Retirados um registro, uma camada, nove composições e três limites. `app/core/juizes.py:295,1506,1630,2078`. |
| A-3 | Defeito transferido para `tarefa_do_dia` → `decidir_tipo_estrito`, pois a BASE já planta outro defeito em `cobranca_orfa`. `app/core/tests/test_piramide_dos_juizes.py:97,146`. |
| A-4 | Catraca nominal exige zero chamadores. Selos de ausência da função e do comparador acrescentados. Proibição da Folha preservada. `app/chamados/tests/test_e3_pendentes_app.py:124,127,132`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21`. |
| A-5 | Inventário de testes e mutantes aplicado. Caso A/B passa a exigir `porta_app`, fila vazia, ambos os verbos e fio colab. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:152`. |
| A-6 | Entrada do cron reservada à sessão, `app/config/crons.py:917–921`. |
| A-7 | Documentos e mapas reservados à sessão, conforme relação abaixo. |

### Medida estática da pirâmide

A BASE já incorpora os lotes anteriores, portanto os totais diferem dos previstos no dossiê.

| Medida | BASE | Cópia |
|---|---:|---:|
| Perguntas registradas | 104 | 103 |
| Autoridades distintas | 91 | 90 |
| Composições | 216 | 207 |
| Limites | 32 | 29 |
| Camadas classificadas | 102 | 101 |

Fonte: `app/core/juizes.py:181,1506,1630,2078`.

O censo estático por AST retornou zero autoridades ausentes, zero erros de classificação, saldo de arestas `([], [], set())` e zero ciclos. `app/core/management/commands/gerar_diagrama.py:836,1048`.

## Testes retirados e testemunhas vigentes [nao verificado]

As linhas dos testes apagados referem-se à BASE. As testemunhas referem-se à cópia. [nao verificado]

| Teste retirado | Testemunha que fica | [nao verificado]
|---|---|
| `test_o261e_f5b_juiz_porta.py:133` — terminal sem porta | Mesmo arquivo, `:133,139`, Folha e vigia. |
| Mesmo arquivo, `:183` — silêncio e histórico | `test_e3_portas_tarefa.py:486,493`. |
| Mesmo arquivo, `:221` — alimentação do C17 | `test_e3_portas_tarefa.py:135` e `test_n1_alimentacao_unica.py:98,104`. |
| Mesmo arquivo, `:354` — registro antigo | `test_e3_pendentes_app.py:127` e `test_piramide_dos_juizes.py:77`. |
| `test_e3_pendentes_app.py:171` — contrato exclusivo C17 | `test_o261e_f5b_juiz_porta.py:133,152,165,176,186,245`. |
| `test_e3_diff_sombra.py:26,41,53,71,89,99,103` — sete testes próprios do instrumento | Contratos aposentados com o instrumento. Selo de sua ausência em `test_e3_pendentes_app.py:132`. | [nao verificado]
| Mesmo arquivo, `:131` — fachada | `test_e3_volta7_sem_banco.py:80`. |
| Mesmo arquivo, `:148` — projeções por consumidor | `test_e3_leitores_c17_chamadores.py:124,137,156,172` e `app/folha/tests/test_os6_fio_unico_sem_banco.py:212–255`. |
| Mesmo arquivo, `:160` — papel do vigia | `test_e3_portas_v6_sem_banco.py:16` e `test_e3_leitores_c17_chamadores.py:179`. |
| Mesmo arquivo, `:173` — A/B | `test_o261e_f5b_juiz_porta.py:152` e `test_e3_portas_tarefa.py:56`. |
| Mesmo arquivo, `:192` — fila e isento | `test_e3_portas_tarefa.py:47,73`. |
| `test_e3_r3_c6_sem_banco.py:204,224` — K4 | `test_e3_volta7_sem_banco.py:80`, `test_e3_portas_v6_sem_banco.py:108` e `test_e3_r3_c6_sem_banco.py:161`. |
| `test_e3_r3_c14_sem_banco.py:167` — D2 | Mesmo arquivo, `:142`, e `test_o261e_f5b_juiz_porta.py:165`. |
| `test_e3_volta7_sem_banco.py:24` — `test_diff_AB` | `test_e3_portas_tarefa.py:56,428`. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:261` — `test_diff` | Matriz dos leitores preservada no mesmo arquivo, `:212–255`. |

Os demais casos do teste F5B mantêm as conferências previstas no inventário. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:176,186,219,223,227,245,264,284,294`.

Os nove mutantes exclusivos do comparador e os três de K4 saíram. Os cinco defeitos sintéticos de retorno ao C17 permanecem. Também corrigi o alvo literal de `fio_v6`, que já estava desatualizado na BASE. `app/chamados/tests/e3_mutantes.py:75,119`, `app/chamados/tests/e3_volta7_mutantes.py:23,34`.

## RED preparados para a sessão

| Caso | Motivo esperado do vermelho na BASE |
|---|---|
| `test_e3_pendentes_app.py:124` | O comparador é um chamador indevido. |
| `test_e3_pendentes_app.py:127` | A definição antiga existe. |
| `test_e3_pendentes_app.py:132` | O arquivo do comparador existe. |
| `test_piramide_dos_juizes.py:77` | Ao apagar somente a função, sua autoridade fica órfã no registro. |

Execução dos RED, suíte e morte dos mutantes **[nao verificado]**. [nao verificado]

## Seis defeitos a plantar

| Defeito | Trecho literal e troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| 1. Retorno do C17 | Acrescentar `from chamados.juizes import porta_alcancavel_do_dia as porta` e `porta(1)`. Variantes de atribuição e `getattr` estão em `app/chamados/tests/e3_mutantes.py:119–131`. Para os selos de existência, repor isoladamente `def porta_alcancavel_do_dia(celula_id, *, alimentacao=None):` com corpo `return None`, ou restaurar o arquivo do comparador da BASE. | `app/chamados/tests/test_e3_pendentes_app.py:124,127,132,145`. |
| 2. Folha relê a porta antiga | Em `app/folha/fora_da_folha.py:79`, substituir `return porta_da_tarefa(tarefa)` pela importação antiga e `return porta_alcancavel_do_dia(tarefa['celula_id'])`. | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79,90`. |
| 3. Limite aumentado | Inserir `from ponto.turnos import decidir_tipo_estrito` seguido de `decidir_tipo_estrito()` no corpo de `tarefa_do_dia`. Limite inscrito em `app/core/juizes.py:2134`. | `app/core/tests/test_piramide_dos_juizes.py:77,146`, mensagem esperada `limite mudou de sitios`. |
| 4. Composição órfã | Repor `(('chamado', 'por onde alguem chega a este dia (porta alcancavel, com o verbo do painel)?'), ('chamado', 'que data foi declarada no chamado?'))` da BASE, `app/core/juizes.py:1738`. | `app/core/tests/test_piramide_dos_juizes.py:77`. |
| 5. Membro sem verbo descartado | Em `app/chamados/juizes.py:1846`, trocar `verbo.setdefault(pk, None)` por `if pk not in verbo:` seguido de `continue`. | `app/chamados/tests/test_o261e_f5b_juiz_porta.py:245` e `test_e3_portas_tarefa.py:588`. |
| 6. Desconhecimento suprimido | Em `app/chamados/services/tarefa_do_dia.py:1249`, retirar `'nao_sei'` da tupla projetada. Alternativamente, retirar `or tarefa.get('nao_sei')` da condição em `:1247`. | `app/chamados/tests/test_e3_volta7_sem_banco.py:80`, nos subcasos com desconhecimento. |

## Entrega à sessão

- Retirar a entrada completa de `diff_e3_sombra` em `app/config/crons.py:917–921`.
- Atualizar a descrição vigente em `app/docs/JUIZES.md:95`.
- Regenerar `app/docs/MAPA-JUIZES.md:114` e `app/docs/MAPA.md:188`.
- Dar baixa em `R3-DIFF-SOMBRA-SEM-ACAO`, `app/docs/BACKLOG.md:2684`.
- Certificar os RED e mutantes e obter `APROVA-DIFF` do opus final.

**AVISO AO RONALD:** aposentados um juiz e um instrumento de medição. A resposta esperada para quem usa o sistema permanece a da tarefa do dia (`app/chamados/services/tarefa_do_dia.py:1236`). Impacto efetivo em produção **[nao verificado]**.

## 02/01 04:59 · sessao ad41a35463d8 · ENTRADA-LOTE78-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:790

**ENTRADA-LOTE78-0201 — leitura de 02/01/2027**

As 15 linhas conferem com `app/docs/BACKLOG.md:751-810`. O anexo foi utilizado a partir do texto do pedido. A confirmação independente do hash e dos logs está [nao verificado].

**Sondas.** Nenhuma foi executada. Os caminhos abaixo são relativos a `app/`. Para cada competência `(m,a)` em `[(12,2026),(1,2027)]`, use `C=Colaborador.objects.select_related('empresa').all()`, `J(c)=janela_fechamento(m,a,c.empresa)`, `D(c)` como as datas inclusivas de `J(c)` e `H=timezone.localdate()`. Para cada conjunto `S` de pares `(colaborador_id,data)`, conte `(len({c for c,d in S}),len(S))`. A janela respeita o corte da empresa (`colaboradores/models.py:323`, `ponto/janelas.py:66`, `docs/LEIS.md:77`).

**Teto geral.** Zero voltas independentes para todos os itens. Alterações futuras de motor v2, competência exportada, escala, vínculo ou migration ficam sujeitas ao `!` correspondente (`CLAUDE.md:123-135,164-166,255-283`; `docs/LEIS.md:67`).

### Leitura dos itens e consultas

**751 — HJ-091-REJEITADA-SOBREVIVE-A-JANELA. LISTA AO DP.** Ainda existe o ramo que apaga ausência vinculada fora da janela, inclusive rejeitada legada. Exemplo sintético de 10/12, uma rejeitada retirada e recolocada pode virar uma aprovada. A rejeição de nova ausência derivada já é barrada. Preservar a rejeição legada requer decisão. Em 13/12, 18 candidatos e zero sequência provada. Cruza PIRAMIDE, `ferias/services.py:746-750`, `ponto/services/ausencia.py:1666-1678,1735-1748,1178`; AEJ pelo vínculo em `ponto/models.py:827`. Aviso específico entregue [nao verificado]. `docs/BACKLOG.md:751`.
- Sonda de candidatos: `S={(c.pk,x.data) for c in C for x in Ausencia.objects.filter(colaborador=c,tipo='ferias',status='rejeitada',agendamento_ferias__status__in=STATUS_QUE_ESPELHAM,data__range=J(c))}`. Campos `ponto/models.py:771-831`, estados `ferias/services.py:132`. A sequência histórica completa é [nao verificado], pois o registro pode ter sido apagado.
- Pergunta de lei: **a rejeição do DP deve sobreviver à retirada e devolução do dia na janela?** `docs/BACKLOG.md:751`.

**753 — PARIDADE-ABSOLVIDAS-168. JA FAZ.** Absorvida no BUG-PAR, pouso de 16/11. Em 13/11, 168 respostas de 70 pessoas, 65 acesas, 87 apagadas, 16 indefinidas. As 103 entraram com as 60 anteriores. Exemplo sintético de 05/12, S às 12h, lâmpada apagada: hoje recusa com motivo e mantém a porta administrativa, como deve. Competência entregue vai ao DP. Cruza PIRAMIDE e CENTRAL-F5, `chamados/services/materializacao.py:279-293,326-402,1694-1719`, `chamados/services/validacao.py:347-409`, `templates/chamados/partials/modal_fio.html:239`. `docs/BACKLOG.md:753,2698`, `docs/CORTES.md:929,939`.
- Sonda do passivo: `r=respostas_intervalo_recusadas_paridade()` e `S={(p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(pk__in=set(r['irma'])|set(r['bug_par_103'])) if (competencia_do_fato(p,p.disputa.colaborador.empresa) or ())[:2]==(m,a)}`. Contar separadamente os PKs de `r['bug_par_103_pauta_dp']`.
- Recorrência: mesma compreensão sobre `PerguntaDisputa.objects.filter(motivo__in=('intervalo_saida','intervalo_volta'),tipo_resposta='hora',via_resolucao=PerguntaDisputa.VIA_PARIDADE_RECUSADA,materializada_em__isnull=False)`, acrescentando `pergunta_respondida(DecisaoPergunta.composta(p)) and fato_do_marco_no_espelho(p) is not True`. Isso encontra candidatos atuais, sujeitos à conferência da trilha. `chamados/models.py:3037-3108`, `chamados/services/materializacao.py:872-885`.

**754 — RAIOX-DIAS-DERIVA. JA FAZ.** Pousada em 13/12, merge `00d5b2e31`. O Raio-X lê as datas do retentor; o preview conta dias. A prova escrita usa 05/10, saída faltante às 17h, e 07/10, discordância: dois dias, corretamente. O resíduo foi destinado à RC1-6. Pessoas/dias [nao medido]. Cruza o juiz da retenção e PIRAMIDE. `folha/views.py:445-447,524,710-740`, `folha/tests/test_raiox_dias_deriva.py:110-152`, `docs/BACKLOG.md:754-755`, `docs/LEIS.md:60`.
- Sonda para cada empresa `e`: `U=dias_que_seguram(e,m,a,hoje=H)`, `S={(cid,d['data']) for cid,(_,ds) in U['dias'].items() for d in ds}`. Assinatura antiga da matriz: diferença simétrica entre as datas publicadas e `{x[0] for x in furos_por_dia(c,*J(c))}`. Preview: dias dos colaboradores com `len(ds)!=len(motivos)`. Mede exposição ao erro antigo. `folha/fora_da_folha.py:131-197`, `relatorios/furos.py:210-236`.

**756 — SITUACAO-LEITOR-CRU. JA FAZ.** Pousada em 03/12, `c06ed46c7`, 3 cascas/rotas. Juiz único aceita objeto, mapa, lote e queryset. Exemplo sintético de 02/01 às 08h, desligado recebe 403 na batida, conforme a guarda vigente. Número do censo prévio [nao medido]. Cruza AEJ pelo cadastro e PIRAMIDE pelo juiz. `colaboradores/services/desligamento.py:29-54`, `api/views_core.py:183,411`, `api/login_helpers.py:128-134`, `inteligencia/resumo.py:63`, `docs/BACKLOG.md:756`, `docs/LEIS.md:78`.
- Sonda: `Q=Colaborador.objects.exclude(situacao__in=['ativo','afastado','desligado'])`, `Q.values('situacao').annotate(n=Count('pk'))`; `S={(c.pk,d) for c in Q for d in CelulaDia.objects.filter(colaborador=c,data__range=J(c)).values_list('data',flat=True)}`. Inclui `ferias`, estado válido. Fotografia atual do cadastro. `colaboradores/models.py:296-327`, `escala/models.py:1982-1992`.

**757 — DESLIGADOS-RETIDOS-UNIVERSO. FECHAR.** O contador permanece restrito a `furo_espelho`. A lei já transforma dias sem decisão do desligado em informativo à rescisão. Teste escrito: demissão em 22/10, três dias informativos, zero retidos. Medida de 13/12: zero desligado com dia retido. Cruza AEJ, `chamados/management/commands/vigiar_fio_morto.py:308`. `folha/fora_da_folha.py:162-187`, `folha/export.py:1447-1477`, `folha/tests/test_lei_desligado_nao_trava.py:67-105`, `docs/BACKLOG.md:757`.
- Sonda ampliada: `U=dias_que_seguram(e,m,a,hoje=H)`, `Q=esta_desligado(lote=Colaborador.objects.filter(empresa=e))`. Para itens de `U['itens']` com `status='fora'` e colaborador em `Q`, conte por motivo os pares das datas de `U['dias']`, `dias_ferias_com_batida` e `dias_he_sem_decisao` (`date.fromisoformat(d['data'])`). Compare com `U['desligados_retidos']`; estratos sem data ficam em contagem de pessoas. `folha/export.py:1076-1085,1219-1228`.

**758 — RETRATO-DOIS-RELOGIOS. FECHAR.** Resíduo existe. `o_que_segura` fixa hoje, porém `classificar_export` consulta outro relógio. Exemplo sintético: 31/12 23:59, dia ainda sem veredito, zero retido; em 01/01 00:00 o segundo relógio pode contar um enquanto a borda conta zero. Em 13/12, zero mudanças medidas na virada. Resíduo compartilhado com RC1-6, PIRAMIDE e juiz da célula. `folha/fora_da_folha.py:341-357`, `folha/export.py:1173,1555-1580`, `docs/BACKLOG.md:755,758`, `docs/LEIS.md:152`.
- Sonda: `R(h)={(c.pk,d['data']) for c in C for d in motivos_retencao_celula(c,*J(c),hoje=h,com_dias=True)[1]}`; conte a união de `R(h)^R(h+timedelta(days=1))` nas viradas até H. Para classificar o TXT, injete os dois valores de `hoje` na função original `motivos_retencao_espelho` com `unittest.mock.patch`, apenas no processo de consulta, e compare `status/motivo` de `classificar_export`. Histórico real [nao verificado].

**761 — RESPOSTA-AUTOMATICA-SOBRE-VALIDADA. FECHAR.** Guarda continua ausente, mas o ato automático preserva a validação anterior. Exemplo sintético: 05/12 08h, validada sem texto; foto às 08h01 pode acrescentar resposta mantendo a validação. Regra proibindo esse acréscimo [nao verificado]. Em 13/12, zero alcançáveis. Cruza PIRAMIDE e CENTRAL-F5, `chamados/services/disputa_emissao.py:1908-1953`, `chamados/models.py:5037-5056`, `api/foto_recebida.py:28-46`, `docs/BACKLOG.md:761`.
- Sonda: `Q=PerguntaDisputa.objects.filter(disputa__fechada_em__isnull=True,disputa__motivos__contains=['foto_ausente'],motivo='foto_ausente',batida_origem__isnull=False,batida_origem__colaborador_id=F('disputa__colaborador_id')).exclude(via_resolucao__in=PerguntaDisputa.VIAS_FORA_DO_FATO)`. Conte os pares de Q na competência por `competencia_do_fato` com `not p.encerrada_no_desligamento()`, texto vazio e `DecisaoPergunta.composta(p).validada_em is not None`. Campos `chamados/models.py:1961-2015,3030-3110`. Candidatos à chamada; foto futura [nao verificado]. Corte CORTES-1358 B registrado em `docs/PROMPTS.md:2347`; literal em CORTES.md [nao verificado].

**762 — PAR-CONFIRMADO-PELO-SUPERVISOR. LISTA AO DP.** Proposta substituída integralmente em 23/11; PAR encerrou sem pouso em 17/12. O corte registra col129/155, domingos 22 e 29/11, entrada 17h30 contra 21h30: ausência do par e da HE na gestão. Regra posterior: teto previsto +4h vira aviso, permanecendo 26h. O código ainda corta pelo teto diário. Medida registrada em 17/12: 2 pessoas, 2.404 min, comps 11/12. `docs/CORTES.md:998,1033,1039,1042`, `ponto/turnos.py:1484-1518`.
- Sonda: `S={(c.pk,p['data_turno']) for c in C for p in pares_separados_pelo_teto(turnos_do_colab(c,*J(c))) if p['data_turno'] in D(c)}`. O juiz exclui separações pelo envelope de 26h. `ponto/turnos.py:190-221,1993`, `ponto/models.py:27-29`.
- Cruza PIRAMIDE, O280 e DIA congelada (`ponto/calculador/alimentacao.py:9`, `docs/BACKLOG.md:2589`). O corte de 29/12 manda os casos da MOTOR à lista do DP/supervisor e suspende as fatias até nova palavra. Motor e exportada exigem `!`. `docs/CORTES.md:3695-3703`.

**777 — RC1-1-AUSENCIA-SEM-COMPROVANTE. JA FAZ.** Pousada em 13/12, migration 0080 de estado. Exemplo sintético de 10/12 às 08h, pedido válido com documento exigido e ausente: entra como `aguardando_documento`, conforme o corte. O PWA ainda mostra “obrigatório” pelo tipo pago, embora o input permita envio vazio. Impacto desse texto [nao medido]. Cruza AEJ e PIRAMIDE. `ponto/models.py:609-610`, `ponto/services/ausencia.py:649-663,1112-1130`, `templates/ponto/submeter_ausencia.html:50-54,81-84`, `docs/CORTES.md:882`, `docs/BACKLOG.md:777`.
- Sonda de exposição: `S={(c.pk,d) for c in C for d in D(c) for x in ausencias_vigentes(d,d,c) if x.status=='aguardando_documento' and x.exige_documento and not x.documento and x.documento_referencia_id is None}`. Pedidos abandonados pelo texto [nao verificado]. `ponto/turnos.py:3629-3652`, `ponto/models.py:754-818`. Cabe em aviso.

**778 — RC1-2-VENCENDO-EXCLUI-VENCIDO. FECHAR.** Erro residual na mensageria. Exemplo sintético em 10/12 às 08h, período adquirido com limite em 09/12: serviço retorna um vencendo; juiz retorna vencido, portanto zero vencendo. Gestão web usa o juiz correto. Em 12/12, zero vencidos entre 28 períodos de três empresas. Reabre com dez pessoas medidas. Cruza PIRAMIDE em férias. `ferias/services.py:256-268`, `ferias/models.py:101-106,257-263`, `api/views_mensageria.py:921`, `ferias/views.py:37-39`, `docs/CORTES.md:883`, `docs/BACKLOG.md:778`.
- Sonda: `S={(c.pk,d) for c in C for d in D(c) if any(status_de_periodo(p,d)=='vencido' for p in periodos_vencendo(hoje=d,colaborador=c))}`. Reaplica o relógio ao cadastro atual. Histórico [nao verificado]. `ferias/models.py:121-132`.

**779 — RC1-3-FRACAO-14. JA FAZ texto e regra de uma fração ≥14.** Exemplo sintético de 10/12, 20+10 dias: aceita, corretamente. O mínimo de cinco nas demais permanece ausente: 14+2 pode passar pelo juiz; deveria recusar a segunda fração. Em 13/12, zero irregular em 40 pessoas. Texto fechado em 24/12. Cruza PIRAMIDE, `ferias/models.py:265-275,364-385`, `templates/ferias/agendar.html:10`, `docs/CORTES.md:884,892`, `docs/BACKLOG.md:779,805-807`.
- Sonda do piso: `S={(c.pk,d) for c in C for d in D(c) if AgendamentoFerias.objects.filter(periodo_aquisitivo__colaborador=c,status__in=('agendado','em_gozo','concluido'),dias__lt=5,data_inicio__lte=d,data_fim__gte=d).exists()}`. Campos `ferias/models.py:309-322`. Saída pelo aviso/lista ao DP.
- FRAC5-MINIMO-5 segue guardada, sem prazo de liberação. **ESPERA PALAVRA: autoriza retomar a cura guardada do mínimo de cinco dias?** `docs/CORTES.md:892`, `docs/BACKLOG.md:807`.

**790 — PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA. ESPERA PALAVRA.** Corte manda registrar, sem construir, até decisão de lei. Em 14/11 às 18h45Z, 2.333 colab-dias na sombra, comps 9-11. Exemplo sintético de 05/12, prazo C9 08h20, às 08h21 sem resposta: o colab continua dono se puder responder; ação administrativa desejada ainda depende do Ronald. Cruza PIRAMIDE, CENTRAL-F5 e Resolver. `docs/CORTES.md:898`, `docs/LEIS.md:151`, `chamados/services/tarefa_do_dia.py:824-909`, `chamados/views_resolver.py:683-703`.
- Sonda: para cada c e d da competência até H, `A=timezone.now()` fixo, `L=carga_da_tarefa([c],*J(c),A)`, `t=tarefa_do_dia(c,d,A,carga=L)`. `anc={p.pk:chamado_que_lista(p) for p in L._perg.get((c.pk,d),())}`, `CH=ChamadoColaborador.objects.in_bulk([v for v in anc.values() if v])`, `I=[(i,x) for i in t['instancias'] for x in i['acoes']]`.
- Conte `(c.pk,d)` quando existir `(i,x)` em I com `x['de']=='colaborador'`, `x['acao']=='responder'`, pergunta em `L._pendentes_app`, âncora em CH e `prazo_estourou(CH[anc[i['pergunta_id']]].prazo_sla,A)`, sem ação admin alcançável.
- Admin alcançável = ação de `admin` com `decidir_ausencia`/`resolver_dia` ou `validar` com porta inteira ou âncora não terminal em `L._portas['ancoras_terminais']`. Estratifique os verbos residuais de admin e `t['nao_sei']` à parte. `chamados/services/tarefa_do_dia.py:750-817,848-865`, `chamados/catalogo/motor.py:54-56`, `chamados/models.py:41-99,3030-3077`.
- **O admin pode decidir o motivo da pergunta sem resposta após vencer o C9?** `docs/CORTES.md:898`.

**796 — TOLERANCIA-NA-JUSTIFICATIVA. FECHAR.** Os 13 dias com excesso ≤16 min medidos em 14/11 pertencem ao corte substituído. A tolerância cadastrada segue sem efeito. Regra substituta paga somente o necessário para completar o previsto. Exemplo sintético de 07/12, 480 previstos e 470 trabalhados, justificativa aprovada: o ramo semanal pode deixar zero de abono; a regra manda dez minutos. Cura financeira pertence à JUSTIFICATIVA-PAGA-O-PERIODO, lista DP e bateria V3. Cruza O280 e motor v2, exige `!`. `core/models.py:59-62`, `core/regua_cct.py:72-75`, `ponto/motor_calculo_v2.py:3065-3089`, `ponto/calculador/pontualidade.py:51-57`, `docs/CORTES.md:922`, `docs/BACKLOG.md:796,2585`.
- Sonda da lavra: `Q=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',data__isnull=False).select_related('colaborador')`. Conte `(p.colaborador_id,p.data)` quando houver `Justificativa.objects.filter(colaborador_id=p.colaborador_id,data_turno=p.data,status='aprovada').exists()` e `p.minutos_abonados != max(0,p.minutos_previstos-p.minutos_realizados)`. Estratifique ausência concomitante por `cobertura_ausencia_periodo(p.colaborador,p.data,p.data,para='folha')`. Os 13 originais não são reconstruíveis pelo corte atual. `ponto/models.py:161-185,341-377`, `ponto/turnos.py:3001`.

**804 (2) — CAL09-FILA, chaves entradas/saídas. ESPERA PALAVRA.** Ainda existem em `colaboradores/services/calendario.py:1017-1018`, sem leitor de produção encontrado. Dano [nao medido]. O cálculo e o desenho usam `batidas`, conforme `templates/colaboradores/partials/_calendario_grade.html:137-142`. Cruza GESTAO-DE-CAMPO-CELULAR (`core/views_gestao_campo.py:243-246`), PIRAMIDE e DIA. A L-111 está em `docs/LEIS.md:139`, sujeita à parada expressa do corte.
- Sonda de exposição: `S={(c.pk,d['data']) for c in C for d in contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)})['dias'] if d['entradas'] or d['saidas']}`. Mede dados produzidos, dano dessas chaves [nao verificado]. `colaboradores/services/calendario.py:404-428,1017-1018`.

**804 (4) — CAL09-FILA, prosa da véspera. ESPERA PALAVRA.** Comentário ainda generaliza a saída isolada como cauda da véspera. O juiz pode atribuí-la ao próprio dia. Exemplo escrito em teste: 10/09, uma S às 07h06 aparece corretamente na tela. A inexatidão está no comentário. Cruza DIA, PIRAMIDE e calendário da PILULA-UMA-MEDIDA. `ponto/turnos.py:293-308`, `templates/colaboradores/partials/_calendario_grade.html:131-137`, `colaboradores/tests/test_cal09_dia_so_com_saidas.py:43-45`, `docs/CORTES.md:5140`.
- Sonda: mesmo contexto do item (2), `S={(c.pk,d['data']) ... if d['batidas'] and all(b.tipo=='S' and timezone.localtime(b.timestamp).date()==d['data'] for b in d['batidas'])}`. Campos `ponto/models.py:27-29`. Impacto da prosa [nao medido].
- Corte DIA-FECHA-PELO-CADASTRO de 29/12, item (7), congela ambos sem prazo, até corte próprio. **Autoriza retirar as duas sobras CAL09 numa única volta futura do calendário?** `docs/CORTES.md:3701`, `docs/BACKLOG.md:804`.

**810 — RC1-5-PREVISTO-MARCOS-NULO. JA FAZ.** Fechada sem obra em 13/12. Exemplo escrito: 08h–17h, pausa 12h–13h, DNA com marcos nulos: previsto 480 pela pausa do template; 540 se a pausa zero estiver declarada. Medida de 13/12 na cópia de ensaio: zero em 50.177 células, 730 pessoas, 08/2026–01/2027. Cruza O280 (`ponto/calculador/cadastro.py:73-76`) e o dado soberano de escala. `escala/utils.py:2467-2517`, `escala/models.py:1372-1409`, `escala/tests/test_leitor_celula_minutos_pela_autoridade.py:41-43`, `docs/CORTES.md:886`.
- Sonda: `S={(c.pk,x.data) for c in C for x in CelulaDia.objects.filter(colaborador=c,trabalha=True,data__range=J(c)) if (x.dna or {}).get('marcos') is None}`; para cada par leia `minutos_previstos_do_dia(c,x.data)`. Se >0 células, PAREI com número. `escala/models.py:1982-1998`, `docs/BACKLOG.md:810`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Evidência |
|---|---|---|---|---|
| 751 | Rejeição legada | LISTA AO DP | Zero sequência provada; aviso decidido | `docs/BACKLOG.md:751` |
| 753 | Absolvidas | JA FAZ | Guarda e porta do passivo pousadas | `chamados/services/materializacao.py:1694` |
| 754 | Matriz e preview | JA FAZ | Leem datas e contam dias | `folha/views.py:524,728` |
| 756 | Situação crua | JA FAZ | Juiz único em lote | `colaboradores/services/desligamento.py:29` |
| 757 | Universo desligado | FECHAR | Zero retido medido | `docs/BACKLOG.md:757` |
| 758 | Relógios | FECHAR | Zero mudança medida; resíduo encaminhado | `docs/BACKLOG.md:755,758` |
| 761 | Resposta automática | FECHAR | Zero alcançáveis; validação preservada | `docs/BACKLOG.md:761` |
| 762 | Par supervisor | LISTA AO DP | Proposta substituída; casos na DIA congelada | `docs/CORTES.md:3698` |
| 777 | Sem documento | JA FAZ | Recebe aguardando documento | `ponto/services/ausencia.py:1112` |
| 778 | Vencendo | FECHAR | Zero vencidos na medida | `docs/BACKLOG.md:778` |
| 779 | Fração ≥14 | JA FAZ | Texto e juiz conferidos | `ferias/models.py:265` |
| 779 | Piso de cinco | ESPERA PALAVRA | Cura guardada por corte | `docs/CORTES.md:892` |
| 790 | Porta vencida | ESPERA PALAVRA | Falta decisão da ação administrativa | `docs/CORTES.md:898` |
| 796 | Tolerância | FECHAR | Corte substituído; cálculo tem dona anterior | `docs/BACKLOG.md:796` |
| 804 | (2) Chaves | ESPERA PALAVRA | DIA congelada | `docs/CORTES.md:3701` |
| 804 | (4) Prosa | ESPERA PALAVRA | Mesmo congelamento | `docs/CORTES.md:3701` |
| 810 | Marcos nulos | JA FAZ | Regra preservada; zero células medidas | `docs/BACKLOG.md:810` |

**Nenhuma obra independente abre.** O critério de entrada e os cortes vigentes deixam as saídas existentes, as sobras encaminhadas e as perguntas indicadas acima (`CLAUDE.md:255-283`). Os números atuais de 12/2026 e 01/2027 permanecem [nao verificado].

## 02/01 04:59 · sessao 43d6d868b10b · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: verde | proximo: Code executar o selo, a suíte e os quatro mutantes | onde: app/ponto/tests/test_reconciliar_geofence.py:138 e app/core/tests/test_gestao_campo.py:778

**Entrega estática concluída.** Diff na cópia, sem commit. Resultado da suíte e dos mutantes [nao verificado]. [nao verificado]

### Decisões executadas

| Decisão | Local |
|---|---|
| T-1 — Seis chamados, com conferência antes e depois do commit real | `app/ponto/tests/test_reconciliar_geofence.py:138` |
| T-2 — Dois toques em `TransactionTestCase` | `app/core/tests/test_gestao_campo.py:775` |
| T-3 — Segunda conexão, NOWAIT, SQLSTATE `55P03` e fechamento da conexão | `app/core/tests/test_gestao_campo.py:50` |
| T-4 — Conferência de entrada fora de transação | `app/ponto/tests/test_reconciliar_geofence.py:139` e `app/core/tests/test_gestao_campo.py:779` |
| T-5 — Montagem reaproveitada em `setUp` e relógios congelados por classe | `app/ponto/tests/test_reconciliar_geofence.py:135` e `app/core/tests/test_gestao_campo.py:774` |
| T-6 — Mixins de montagem compartilhada | `app/ponto/tests/test_reconciliar_geofence.py:14` e `app/core/tests/test_gestao_campo.py:59` |

### Teto conferido

Primeira coluna do `git diff --numstat`, contra os respectivos pais.

| Arquivo | Linhas novas |
|---|---:|
| `app/ponto/tests/test_reconciliar_geofence.py:7` | 50 |
| `app/chamados/tests/test_resolver_atos.py:562` | 40 |
| **Cerca** | **90/90** |
| `app/core/tests/test_gestao_campo.py:50` | 71 |
| `app/core/tests/test_smoke_validar_posto.py:1` | 53 |
| `app/ponto/tests/test_lugar_da_equipe.py:1` | 85 |
| `app/core/tests/test_medida_turno_do_par.py:449` | 1 |
| **Validar** | **210/210** |

Os casos movidos têm 21 e 12 linhas, respectivamente. Todas as linhas novas têm até 140 colunas. A análise sintática passou nos dois arquivos. [nao verificado]

### Conferências preservadas

- Cerca — seis chamados, substituições, batidas retiradas, posto sem pino, estados finais e trilha. `app/ponto/tests/test_reconciliar_geofence.py:126` e `:138`.
- Validar — portas, comprovantes falsos, alteração de dono, correção pela central, limites de 50 e 51 metros, idempotência, coordenadas e autoria da trilha. `app/core/tests/test_gestao_campo.py:312` e `:778`.

O enxugamento reuniu instruções, consultas repetidas e montagem compartilhada. A sonda da cerca verifica as classificações das batidas no pino corrigido. `app/ponto/tests/test_reconciliar_geofence.py:148`.

### Quatro mutantes para o Code

| Defeito | Trecho literal → troca | Teste que deve falhar | [nao verificado]
|---|---|---|
| Cerca sem transação | `with transaction.atomic():` → `if True:` (`app/ponto/services/geofence.py:501`) | `test_origem_edicao_do_posto_e_substituicoes` |
| Cerca sem trava | `Posto.objects.select_for_update(no_key=True).filter(` → `Posto.objects.filter(` (`app/ponto/services/geofence.py:503`) | Mesmo teste, pela ausência de recusa na segunda conexão |
| Validar sem transação | `with transaction.atomic():` → `if True:` (`app/core/views_gestao_campo.py:178`) | `test_validar_dois_toques_so_gravam_coordenadas` |
| Validar sem trava | `Posto.objects.select_for_update(no_key=True)` → `Posto.objects` (`app/core/views_gestao_campo.py:179`) | Mesmo teste, pela ausência de recusa na segunda conexão |

Resultado esperado dos quatro mutantes [nao verificado].

O requisito textual do selo está atendido nos dois arquivos, conforme `bin/tests/test_atomicidade_da_porta.sh:116`. A certificação do RED permanece com o Code e o Opus verificador.

## 02/01 04:59 · sessao 9d8b72dfad36 · ENTRADA-LOTE77-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3551

**ENTRADA-LOTE77-0201.** Os registros do anexo foram localizados na numeração atual da cópia. O arquivo `x_1_linhas.md` não está disponível separadamente, portanto usei o anexo incorporado ao pedido. A identidade Git da cópia está [nao verificado].

**Sondas.** Todas são propostas de leitura, sem execução. Para `(m,y)` em `[(12,2026),(1,2027)]`, percorrer empresas `e`, obter `i,f=janela_competencia(e,m,y)` e contar cada conjunto de pares distintos `P` por `(len({c for c,d in P}),len(P))`. `D` representa as datas inclusivas de `i` a `f`. Resultados de dezembro e janeiro [nao medido]. `app/folha/export.py:51-55`, `CLAUDE.md:264-269`.

Teto desta entrada: **zero voltas de construção**. Alterar escala, vínculo, exportada ou motor v2 exige `!`. Vale a separação entre estrutura, cadastro e batida. `CLAUDE.md:193-195,255-283`, `app/docs/LEIS.md:124`.

## Outubro

**3426 → 3424 — Furo sem DiaPago.** Fechada em 26/10 21:4x. A lavra atual cria linha para cada furo apurado. Em 20/10 09:4x eram 28 dias/24 pessoas, 19 no desligamento, 5 de cadastro e 4 dentro do vínculo. Setembro conserva 10.759 linhas NULL e 134 apuradas. Na competência 10, o registro de fechamento confirma 16/16 vínculos encerrados na data correta. Furo legítimo vai à lista de batida/cadastro. Cruza PIRAMIDE, motor e AEJ. `app/docs/BACKLOG.md:1972,3424`, `app/ponto/services/dia_pago.py:297-301,364-365`.
- Sonda: `F={}; recalcular_fechamento_mes(m,y,empresa_id=e.pk,somente_leitura=True,calcular_devido=True,coletar_furos=F,propagar_falha=True); P={(c,d) for c,ds in F.items() for d in ds}-set(DiaPago.objects.filter(mes=m,ano=y,tipo='dia').values_list('colaborador_id','data'))`. Estratificar por `Colaborador.data_demissao`, `data_admissao` e cobertura. `app/ponto/services/fechamento.py:655-704`, `app/ponto/models.py:341-348`, `app/colaboradores/models.py:328-334`.
- Corte de 26/10 14:4x preserva setembro. `app/docs/PROMPTS.md:1489`; texto correspondente em CORTES [nao verificado].

**3436 → 3434 — Anexos órfãos.** Em 18/10 07:06 sobraram quatro arquivos de 509.496 bytes. A recusa nova já limpa o arquivo recém-gravado. Os quatro antigos continuam aguardando `!`, mesmo após o export de 21/10. `app/ponto/services/ausencia.py:349-369,718-751`, `app/docs/PROMPTS.md:1298,1300`.
- Sonda: comparar nomes existentes no storage `ausencias/documentos/` com `set(Ausencia.objects.exclude(documento='').values_list('documento',flat=True))`. Separar por data do arquivo. Pessoa e dia do fato não são recuperáveis pelo órfão. `app/ponto/models.py:808-812`.
- **Autoriza apagar os quatro órfãos nomeados, depois de confirmar novamente que estão sem referência?** Corte literal em CORTES [nao verificado]. `app/docs/BACKLOG.md:3434`, `CLAUDE.md:193-195`.

**3438 → 3436 — Corrente vazia.** Em 21/10 faltaram 11 elos, carimbos 103→89, constatado 22/10 01:0x. Hoje a derivação é isolada e existe aviso independente de retrato desatualizado. O contador específico ainda não foi demonstrado. `app/config/crons.py:62-100`, `app/folha/retrato_folha.py:1747-1754`, `app/folha/views_retrato.py:222-227`.
- Sonda operacional: por dia civil, confrontar carimbos de `processar_cartorio` e dos elos de `corrente('processar_cartorio')` em `logs/fim/`. Sem esses registros não se distingue corrente vazia de elo interrompido, nem se contam pessoas/dias afetados. Corte de 26/12 preserva a corrente. `bin/cron_run.sh:19-26`, `bin/encadeado.sh:43-53,78-93`, `app/docs/CORTES.md:2553-2564`. Instrumento separado pela L-105.

**3440 → 3438 — Regeneração e situação.** Absorvida por SEM-CELULA-11. Em 25/10 10:19 pousou a391c6e4: 11 afastados, 671 células criadas, ausência de célula 330→0. Ambos escritores passam pela vigência, caminho que deixa de excluir afastados. Cruza PIRAMIDE, O280 e calendário da PILULA. `app/docs/BACKLOG.md:1888`, `app/ponto/portas/celula.py:307,1648-1690`, `app/docs/CORTES.md:794`.
- Sonda por `d in D`: `G=set(EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(d),ativa=True,colaborador__empresa=e).exclude(colaborador__situacao='ativo').values_list('colaborador_id',flat=True)); P|={(c,d) for c in G-set(CelulaDia.objects.filter(data=d,colaborador_id__in=G).values_list('colaborador_id',flat=True))}`. `app/escala/models.py:1130-1136,1983-1994`, `app/escala/alimentacao.py:221-243`.

## Novembro

**3508 → 3506 — BO-ADMIN.** Triagem entregue em 11/11 08:3x: 13/13, estrutura 3, batida 1, admin 2, falta informação 7. O aval de 08:22 autorizava exclusivamente triagem. Identidades, dias e defeitos individuais [nao verificado]. Sonda mínima: recuperar as 13 ocorrências originais e classificá-las pela L-099. Impossível formular consulta exata sem esses casos. Cruzamentos [nao verificado]. `app/docs/BACKLOG.md:3506`, `app/docs/PROMPTS.md:2089`, `app/docs/LEIS.md:124`.

**3525 → 3523 — Nascimento lê tranca.** Ainda pode nascer pergunta em dia trancado. C6 cala a pergunta depois; o emissor deveria consultar C20 antes. Em 12/11, 58 perguntas de três pessoas, horários e dias distintos [nao verificado]. Cruza PIRAMIDE. `app/chamados/models.py:3501-3720`, `app/chamados/juizes.py:1119-1138,1622-1635`, `app/docs/CORTES.md:871`.
- Sonda: `L=LogAuditoria.objects.filter(acao='pergunta_emitida',modelo='PerguntaDisputa'); Qp=PerguntaDisputa.objects.filter(pk__in=L.values('objeto_id'),conversa=False,colaborador__empresa=e,data_evento__range=(i,f))`. Contar `(p.colaborador_id,p.data_evento)` quando `periodo_trancado(e.pk,m,y).fechado_em<=log.criado_em` e confirmar C20. Histórico de retrancas [nao verificado]. `app/core/models.py:349-371`, `app/chamados/models.py:3710-3720`.
- ACERVO-TRANCA item 4, apenas registro e censo antes da construção. **Autoriza a porta de nascimento a consultar C20 após o censo dos emissores?** `app/docs/PROMPTS.md:2170`, `app/docs/BACKLOG.md:3523`. Literal em CORTES [nao verificado].

**3526 → 3524 — Vínculo anterior à reativação.** Oito perguntas em 12/11, todas no acervo trancado. A tranca já as cala. Regra em competência aberta [nao verificado]. Cruza PIRAMIDE e vínculo. `app/chamados/juizes.py:1119-1138`, `app/colaboradores/services/desligamento.py:340-365`.
- Sonda: para `p` em `PerguntaDisputa.objects.filter(colaborador__empresa=e,conversa=False,data_evento__range=(i,f))`, obter `r=HistoricoVinculo.objects.filter(colaborador_id=p.colaborador_id,motivo='reativacao',data__gt=p.data_evento).order_by('data','criado_em').first()` e `v=vinculo_do_dia_carregado(p.colaborador_id,p.data_evento)`. Contar quando `r and v and v.data_fim and v.data_fim<r.data`, separando pela tranca. `app/colaboradores/models.py:550-584`, `app/escala/alimentacao.py:309`.
- ACERVO-TRANCA item 5 reserva a regra geral. **Perguntas de vínculo anterior à reativação devem ser caladas também em competência aberta?** `app/docs/PROMPTS.md:2170`, `app/docs/BACKLOG.md:3524`. Literal em CORTES [nao verificado].

**3535 → 3533 — Folga com célula de trabalho.** Em 16/11 14:0x, 37 conflitos. Existe C5, mas mede outro universo e sem deduplicação. O esperado do contrato novo é zero. Cruza célula e PIRAMIDE. `app/chamados/management/commands/auditar_invariantes_chamados.py:1543-1583`.
- Sonda por `d in D`: interseção de `FolgaDia.objects.filter(q_vinculo_cobre_a_data(d,prefixo='escala_colaborador__'),escala_colaborador__ativa=True,escala_colaborador__colaborador__empresa=e,data=d).values_list('escala_colaborador__colaborador_id','data')` com `CelulaDia.objects.filter(colaborador__empresa=e,data=d,trabalha=True).values_list('colaborador_id','data')`. `app/escala/models.py:1883-1906,1984-1997`.
- RESIDUO-ALEM-DA-COMPETENCIA item 3, só contrato. **Autoriza o contador nesse universo ou determina aproveitar C5?** `app/docs/PROMPTS.md:2406`, `app/docs/BACKLOG.md:3533`. Literal em CORTES [nao verificado].

**3553 → 3551 — HJ-073.** Em 17/12, sombra: 29/161 chamados Decidir, 23 pessoas, cinco supervisores sem ato por veto de área, 252 sem dia excluídos. A fila ainda classifica por verbo; a gaveta respeita o veto. O ajuste seria de encaminhamento, preservando permissões. F0 refeito. Cruza CENTRAL-DE-ACAO-LISTA-F5 e supervisor escolhido. `app/chamados/services/verbos.py:30-55`, `app/chamados/services/resolver_caso.py:486-493`, `app/docs/BACKLOG.md:3544,3099`.
- Sonda: `q=qs_vivos(f_empresa=str(e.pk)); V=particionar_verbos(q,agora=timezone.now())['mapa']; ch=list(q.filter(pk__in=[k for k,v in V.items() if v=='decidir'])); ds=dias_do_fato(ch)`. Para cada usuário ativo de perfil supervisão/supervisor_posto, contar pares com `ds[c.pk] in D and recusa_de_area(u,c)`. Estratificar por área, módulo e supervisor. `app/chamados/services/painel.py:139-160`, `app/chamados/juizes.py:197`, `app/chamados/utils.py:83-91`.
- Corte de 25/12 manda registrar Decidir sem ação, sem construir. **Autoriza essa fatia da Central, preservando o veto de área?** `app/docs/CORTES.md:2129,4805-4815`.

**3555 → 3553 — HJ-075.** Em 13/11 08:52 o servidor do col1032 estava correto; aparelho ainda mostrava escala antiga. Print pendente, cache [nao verificado]. O defeito lateral de escolher `.first()` permanece, mas já foi triado em 17/12, seis pessoas/46 dias. Cruza PIRAMIDE. `app/api/views.py:915-972`, `app/docs/BACKLOG.md:3553-3554`.
- Sonda atual, para cada colaborador da empresa e `d in D`: comparar `v=EscalaColaborador.objects.filter(colaborador=c,ativa=True).first()` com `w=vinculo_do_dia_carregado(c.pk,d)`, e, nos dias de trabalho, `v.tipo_escala.marcos_do_dia(d)` com `w.marcos_do_dia(d)`. Contar divergências por par. Isso mede servidor; histórico/cache do aparelho [nao verificado]. `app/escala/models.py:1343-1409`, `app/escala/alimentacao.py:309`.
- REGISTRAR-HJ-1311 determina aguardar print. `app/docs/PROMPTS.md:2212`.

## Dezembro

**3580 → 3578 — Rótulo C58.** Ainda imprime “estoque antigo” sem filtro de idade. Em 13/12, zero dinheiro; pessoas/dias e hora [nao medido]. A saída de lista ao DP/admin já existe. Cruza AEJ-GERADOR pelo arquivo do vigia, cuja construção aguarda palavra. `app/chamados/management/commands/vigiar_fio_morto.py:239-240`, `app/chamados/services/vigia_fio.py:881-902`, `app/docs/BACKLOG.md:2660,2940`, `app/docs/CORTES.md:4967-4970`.
- Sonda: `r=fatos_ocupados_sem_lastro([e]); P=PerguntaDisputa.objects.filter(pk__in=r['False']+r['None']+r['outros'],conversa=False,data_evento__range=(i,f)).values_list('colaborador_id','data_evento').distinct()`. `app/chamados/models.py:3036-3064`.

**3584 → 3582 — A4, dois itens pousados.** Push passou a dizer a espera real. Em 17/12 eram 25 chamados/12 pessoas em 90 dias e um chamado em 30 dias. O lote agora anuncia CSV/ZIP, eliminando o botão PDF que abria HTML. Cliques antigos [nao medido]. Pouso f14753762. `app/docs/RELATO.md:4914`, `app/ponto/services/ausencia.py:1012-1014`, `app/templates/relatorios/atestados_lote.html:46-47`, `app/relatorios/views.py:383-401`.
- Sonda push: obter IDs em `ChamadoColaborador.objects.filter(modulo_origem='ausencia_colab',colaborador__empresa=e).values_list('contexto_json__ausencia_id',flat=True)`; filtrar `Ausencia.objects.filter(pk__in=ids,status='aguardando_documento')`; expandir cada ausência por `dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)`. `app/ponto/models.py:775-784,840`, `app/chamados/models.py:52-62`, `app/ponto/turnos.py:3056`.
- Sonda lote: `linhas(Colaborador.objects.filter(empresa=e),i,f,tipos=sorted(TIPOS_MEDICOS),status=['aprovada'])`; contar pares por lançamento e intervalo. Mede elegíveis, não cliques. `app/ponto/services/atestados_lote.py:47-66`.

**3597 → 3595 e 3613 → 3609 — Retrato por evento.** Pousou 31/12 05:01. O corte manda aviso em 03/01, com rodadas, duração e maior espera. Teto concedido de duas voltas, mais uma exclusivamente para espera da conta, consumido. Raspado de 31/12 12:43: uma de oito competências atrasada, uma pessoa esperando conta. `app/docs/BACKLOG.md:2848,3595,3609`, `app/docs/CORTES.md:4321-4327,4360,4560`.
- Sonda comum: `r=RetratoFolha.objects.filter(empresa=e,mes=m,ano=y).first(); F,L,corte=_ler_fatos(r); old={l['colab']:l for l in r.linhas}`. Candidatos são pessoas com `visto` diferente, evento presente sem visto anterior, fechamento posterior ao corte sem visto ou presença divergente entre F e old. Separar `L[c][1]` (esperando conta). Contar datas pelos `EventoCelula` desses IDs na janela, com `Q(criado_em__gte=corte)|Q(processado_em__gte=corte)|Q(pk__in=eventos_pendentes().values('pk'))`. `app/folha/management/commands/lavrar_retrato_folha.py:43-103`, `app/folha/models.py:447-464`, `app/escala/models.py:2163-2171`.
- **1. Marca de cinco minutos:** ainda lida depois do consumo; 21/571 rodadas puladas. Correto não perder a rodada devida. Histórico de rodadas não persistido nos modelos; sonda comum mede candidatos prontos há mais de 15 minutos. `app/chamados/management/commands/consumir_eventos_celula.py:32-42`.
- **2. Trava:** continua presa durante montagem. Duração e pessoa/dia causal [nao medido]. Sonda comum mede espera; duração exige registro das rodadas. `app/chamados/management/commands/consumir_eventos_celula.py:19-25,42`.
- **3. Remoção isolada:** pode reduzir a hora de mudanças, pois o máximo é calculado sobre linhas sobreviventes. Sonda comum, candidatos em `old.keys()-F.keys()`, verificar se remoção única reduz o máximo de `refeita_em`. Histórico removido [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`, `app/folha/views_retrato.py:216-218`.
- **4. Empresa oculta:** endereço aceita empresa fora do conjunto visível. 31/12 12:43, zero pessoas e zero preferências. Sonda: `X=Empresa.objects.exclude(pk__in=empresas_visiveis().values('pk')); RetratoFolha.objects.filter(empresa__in=X,mes=m,ano=y)`, contar `colab` e pares das `datas` no JSON; contar `PreferenciaUI.objects.filter(dados__retrato_folha_empresa__in=[str(pk) for pk in X.values_list('pk',flat=True)])`. `app/folha/views_retrato.py:163-177`, `app/colaboradores/models.py:198-218`, `app/colaboradores/queries.py:83-92`.
- **5. Foto da manhã:** ainda apaga o visto, podendo refazer até 19 linhas sem mudança. Sonda comum, candidatos sem `visto` com evento vivo anterior ao corte; comparar `montar_linhas(e,m,y,agora=agora,colaborador_ids=ids)` com old, retirando só `visto/refeita_em`. `app/folha/management/commands/lavrar_retrato_folha.py:91-103,177-190`.
- **6. Pedido aberto:** os dois lugares ainda têm o predicado equivalente; divergência [nao verificado]. Sonda da classe: `eventos_pendentes().filter(pedido_recalculo__isnull=False,recalculado_em__isnull=True,colaborador_id__in=ids,data__range=(i,f)).values_list('colaborador_id','data').distinct()`. Cruza fluxo de eventos do supervisor; nenhum juiz precisa mudar. `app/folha/management/commands/lavrar_retrato_folha.py:58`, `app/chamados/reconciliador.py:1579-1582,1700`.
- **3613** repete os itens 5 e 6. Ambos seguem para o aviso de 03/01. `app/docs/BACKLOG.md:2848,3609`.

## Fecho

| Linha anexo → atual | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 3426 → 3424 | Furo | JA FAZ | Lavra atual contempla furo; setembro preservado | `app/docs/BACKLOG.md:1972` |
| 3436 → 3434 | Órfãos antigos | ESPERA ! | Exclusão expressamente retida | `app/docs/PROMPTS.md:1298` |
| 3438 → 3436 | Alarme | JA FAZ | Derivação isolada e aviso de frescor existente | `app/folha/retrato_folha.py:1747` |
| 3438 → 3436 | Contador próprio | FECHAR | Recorrência e dano adicional não demonstrados | `app/docs/BACKLOG.md:3436` |
| 3440 → 3438 | Células | JA FAZ | Cura absorvida pela SEM-CELULA-11 | `app/docs/BACKLOG.md:1888` |
| 3508 → 3506 | Triagem | FECHAR | Treze itens triados conforme aval | `app/docs/BACKLOG.md:3506` |
| 3525 → 3523 | Nascimento | ESPERA PALAVRA | Censo e autorização da porta C20 | `app/docs/PROMPTS.md:2170` |
| 3526 → 3524 | Reativação | ESPERA PALAVRA | Regra geral ainda pendente | `app/docs/BACKLOG.md:3524` |
| 3535 → 3533 | Contador | ESPERA PALAVRA | Contrato somente registrado | `app/docs/PROMPTS.md:2406` |
| 3553 → 3551 | Decidir | ESPERA PALAVRA | Corte manda registrar na Central | `app/docs/CORTES.md:2129` |
| 3555 → 3553 | App | JA FAZ | Servidor correto; print pendente | `app/docs/BACKLOG.md:3553` |
| 3580 → 3578 | C58 | FECHAR | Rótulo sem dano medido, arquivo guardado | `app/docs/BACKLOG.md:3578` |
| 3584 → 3582 | Push | JA FAZ | Mensagem lê espera real | `app/ponto/services/ausencia.py:1012` |
| 3584 → 3582 | PDF | JA FAZ | Lote anuncia formatos disponíveis | `app/relatorios/views.py:389` |
| 3597 → 3595 | Cinco minutos | FECHAR | Medida vai ao aviso contratado | `app/docs/BACKLOG.md:2848` |
| 3597 → 3595 | Trava | FECHAR | Dano individual não medido | `app/docs/BACKLOG.md:3595` |
| 3597 → 3595 | Remoção | FECHAR | Sem caso individual demonstrado | `app/docs/BACKLOG.md:3595` |
| 3597 → 3595 | Empresa oculta | FECHAR | Zero pessoas e preferências | `app/docs/BACKLOG.md:3595` |
| 3597 → 3595 | Foto manhã | FECHAR | Medida incorporada ao aviso | `app/docs/BACKLOG.md:2848` |
| 3597 → 3595 | Pedido aberto | FECHAR | Predicados equivalentes | `app/chamados/reconciliador.py:1700` |
| 3613 → 3609 | Foto manhã | FECHAR | Duplicado do item anterior | `app/docs/BACKLOG.md:3609` |
| 3613 → 3609 | Pedido aberto | FECHAR | Duplicado do item anterior | `app/docs/BACKLOG.md:3609` |

**Nenhuma obra independente abre.** Não há pedido de construtor a emitir nesta entrada. `CLAUDE.md:264-283`.

_3427 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
