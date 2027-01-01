# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 09:15** · publicado em **01/01/2027 09:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 09:15 · sessao 342c05116ef4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar conferencia e seguir a VEZ | onde: CLAUDE.md:213 [nao verificado]

**Conferência por item**

- (1) **Verde.** 12/25 linhas, uma volta, prova nas duas imagens e troca no ar pelo Ronald. A suíte especial não certifica o pouso. `app/docs/CORTES.md:3793,5072`
- (2) **Verde.** 6/20 linhas, uma volta. A alternativa de subir com a foto como hoje está expressamente autorizada e é compatível com a retirada da parte defeituosa. `app/docs/CORTES.md:4935,5066`
- (3) **Verde.** Limite de 90 segundos na VM, pista apenas informativa, ligação na lista de limites e regra da guarda preservada. `app/docs/CORTES.md:4701-4704,4710`
- (4) **Verde.** Fatia 8 com 6/15, fatia 10 com 8/15, uma volta cada. Fatia 9 condicionada à aprovação da 8. Fatias 11 e 12 somente em leitura. `app/docs/CORTES.md:5001-5008`
- (5) **Verde.** 60/80, uma volta, cinco proteções, duas rodadas de 100 pedidos antes do verificador. Segunda reserva após o opus, com pelo menos 45 certos e zero erro grave. `app/docs/CORTES.md:4724-4738`
- (6) **Verde condicionado à leitura da saída.** 30/50, uma volta. Aviso simples ao DP é compatível com a lei. A construção depende de encontrar canal que sirva. `CLAUDE.md:179-183,277` [nao verificado]

**Observações**

1. Bibliotecas: permanece o início da suíte especial até as 16h e a interrupção por necessidade de corrigir defeito em produção. A bateria dos comboios seguintes espera enquanto ela roda. `app/docs/CORTES.md:5072`
2. Gaveta: a saída sem mexer na foto exige repetir as provas na árvore resultante, inclusive as anteriores de teclado nas duas cascas. O clique do Ronald segue após o pouso. `app/docs/CORTES.md:4935,5076,5078`
3. **`push_dp` não serve hoje.** Exige ficha de colaborador e assinatura ativa. Há registro anterior de que nenhuma conta de gestão recebe esse push, cuja cura ainda espera autorização. `app/chamados/push_utils.py:20-26`, `app/docs/BACKLOG.md:3141`
4. A Pauta DP é uma saída existente, com destinatário e contador próprios. Sua adequação ao aviso agrupado ainda requer conferência. O PWA envia batidas separadamente, portanto a deduplicação deve considerar a pessoa, a hora do aparelho e o tipo original, inclusive quando a gravação retorna batida existente. `app/pautas/services.py:176-212`, `app/static/pwa.js:150-176`, `app/ponto/registro_batida.py:195-203`
5. O aval novo, os anexos como arquivos e as árvores guardadas não foram confirmados localmente. Usei o conteúdo fornecido na mensagem. [nao verificado]

**Lei do aviso:** não encontrei proibição específica por ruído ou horário. A L-099 orienta encaminhar problemas de batida ao admin. O destinatário efetivo precisa ser conferido antes da construção. `app/docs/LEIS.md:124`, `app/chamados/push_utils.py:64-86`

**Conclusão:** os seis itens estão de acordo com os tetos e exceções do aval fornecido. Os itens (1) a (5) seguem. O (6) segue primeiro em leitura e, sem saída adequada, volta ao Ronald conforme o próprio aval. O c72 segue independente. `CLAUDE.md:193-208`

## 01/01 09:04 · sessao d927c34d019e · ENTRADA-LOTE21-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1034,1141,2221-2224

**Entrada ENTRADA-LOTE21-0101 — 01/01/2027.** Diagnóstico pela cópia e pelos registros históricos. Produção atual e confirmação independente do HASH [nao verificado]. Nenhuma escrita ou teste executado. [nao verificado]

**Regra comum.** Menos de 10 pessoas sem dinheiro errado exportado segue para cadastro, aviso ou lista ao DP. Motor v2, gravado exportado e alteração de escala ou vínculo exigem `!`. CLAUDE.md:193-195,255-283.

**Sondas D.** Executar futuramente, somente em leitura, por empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`. Usar `ini,fim=janela_fechamento(m,a,e)`, `agora=timezone.now()`, `hoje=timezone.localdate(agora)`. Para cada conjunto `S` de pares pessoa-dia, contar `len({p[0] for p in S}),len(S)`. app/ponto/janelas.py:66-69. Valores atuais [nao medido].

### 1. COPIAR-TIPO-PERDE-HORARIO — BACKLOG:837
- **A/B/0/1.** Defeito vivo. Exemplo de teste em 05/12: escala com sábado 07h–11h, duplicação anuncia sucesso e perde o horário particular. O admin pode vincular alguém à cópia incompleta. `copiar_tipo` omite mapa e blocos, `derivar_tipo` já copia ambos. app/escala/views.py:569-579; app/escala/services/cadastro_tipo.py:508-562. Caso atual [nao verificado].
- **2/3/4/5/6/C.** 12/12, 11 cópias, 8 divergentes, 3 colaboradores vigentes, zero perdas provadas. A dona TIPOESCALA-SEM-TRILHA também fechou. FECHAR, teto zero. Eventual cura substituiria as 23 linhas de `copiar_tipo` pelo reaproveitamento de `derivar_tipo`. Sem cruzamento comprovado, alteração de dado existente exige `!`. app/docs/RELATO.md:11243-11246; app/docs/BACKLOG.md:837,882.
- **D.** `EscalaColaborador.objects.filter(colaborador__empresa=e,tipo_escala__is_template=True,tipo_escala__template_nome__endswith=' (copia)').select_related('tipo_escala')`. Para cada vínculo, buscar origem de mesmo `template_pai_id` e nome anterior ao sufixo. Contar dias cobertos por `vinculo_cobre_a_data` com diferença em `marcos_do_dia`, `eh_dia_trabalho` ou `blocos_ciclo`. A origem exata e a perda histórica carecem de trilha [nao verificado]. app/escala/models.py:181-203,261,1130-1137,1810-1818.

### 2. LISTA-DE-QUARENTENA — BACKLOG:839
- **A/B/0/1.** Continua pendente. O admin encontra arquivamento por chamado, mas carece da lista por colaborador, causa, período e itens isolados. Exemplo histórico #3057, col41, 04/07, dúvida entre uma ou duas janelas de isenção. app/chamados/views_arquivar.py:174-209; app/docs/RELATO-ARQUIVO.md:46482.
- **2/3/4/5/6/C.** FATIA DE QUARENTENA-DO-COLAB. O corte de 28/10 manda criar entidade, juiz, porta e lista na UI existente. Os oito casos históricos são chamados, quantidade de pessoas/dias [nao medido]. Toca `chamados/models.py`, `views_arquivar.py`, `services/painel.py` e partial de arquivamento. Migration exige `!`, tamanho e teto da fatia [nao verificado]. Possível cruzamento com contratos da PIRAMIDE [nao verificado]. O corte tem vigência sem término indicado. app/docs/CORTES.md:852-856; app/docs/BACKLOG.md:934,3516.
- **D.** Consulta exata de quarentena indisponível até existir a entidade. Sonda mínima `qs_na_fila(agora=agora).filter(colaborador__empresa=e).exclude(modulo_origem='desligamento_revisao')`. Contar `(ch.colaborador_id,dia_do_fato(ch,fortes=True))` dentro da janela se `isento_ponto(ch.colaborador)`. Separar itens sem dia. A flag atual não certifica período histórico. app/chamados/models.py:52-67; app/chamados/juizes.py:92-145; app/core/constants.py:13-18.

### 3. E4-CAL-DIA-COM-FIM-LE-A-FOLHA — BACKLOG:1007
- **A/B/0/1.** JA FAZ. O teste de 15/09, dia previsto encerrado sem célula, espera `sem_certidao`. O admin já recebe o estado do D4 no calendário. app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:166-196; app/colaboradores/services/calendario.py:857-868; app/ponto/status_dia.py:329-340.
- **2/3/4/5/6/C.** Absorvida pelo pouso E4-L1 de 03/11. Medida específica [nao medido]. Zero linhas, zero voltas. Restrição de esperar E4 cumprida. app/docs/RELATO-ARQUIVO.md:48021; app/docs/CORTES.md:863.
- **D.** Para cada `Colaborador.objects.filter(empresa=e)`, obter `_,dias=motivos_retencao_celula(c,ini,fim,hoje=hoje,com_dias=True)` e `cal=contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=agora)['dias']`. Contar pares retidos por `sem_celula` cujo mesmo dia em `cal` diga `falta`. app/folha/export.py:1427-1464; app/colaboradores/services/calendario.py:404-430.

### 4. E4-CALENDARIO-QUEM-PUBLICA-EH-TRABALHO — BACKLOG:1021
- **A/B/0/1.** JA FAZ. O predicado antigo perdeu a condição `eh_trabalho`. Exemplo de teste em 18/08, dia irregular sem vínculo ativo pode oferecer Resolver dia. O admin obtém a oferta pelo status oficial. app/colaboradores/services/calendario.py:93-111,912-914; app/colaboradores/tests/test_e4cal_l1_r8_resolver_pela_lavra.py:33-78.
- **2/3/4/5/6/C.** Pouso 03/11, ofertas 3.041→4.453. Também houve 1.946 dias de 146 desligados no recorte aceito. Zero linhas, zero voltas, dependência E4 cumprida. app/docs/RELATO-ARQUIVO.md:48021,48033; app/docs/CORTES.md:865,3436.
- **D.** Mesmo `cal` do item 3. Contar por status os pares com `d['resolver_dia_oferecido'] is True` e comparar com `resolver_dia_oferecido_nas_datas(c,[d['data'] for d in cal],agora=agora)`. Separar respostas `None`. app/colaboradores/services/calendario.py:332-372,1064-1067.

### 5. STATUS-ESCALA-SUSPEITA-VOCAB — BACKLOG:1034
- **A/B/0/1.** Sim, pelo código. Caso histórico col327, 10/11, quatro batidas e `escala_suspeita`. O texto diz “Sem batida”. O correto é informar a dúvida no cadastro sem negar as batidas. Admin pode procurar batida faltante indevidamente. app/docs/RELATO-ARQUIVO.md:56985; app/ponto/status_dia.py:40-41,145-148; app/ponto/tests/test_e3_status_lavrado.py:45-50.
- **2/3/4/5/6/C.** [nao medido]. Cura de origem em 1–2 linhas de `app/ponto/status_dia.py:40-41`, mais teste. A porta grava o rótulo em `app/ponto/portas/celula.py:1848-1869,1932-1957`. Teto proposto uma volta após medida e aval. Cruzamento exato com obra guardada [nao verificado]. BACKLOG exige aval; corte nominal específico [nao verificado]. CORTES.md:863,866 preserva D4 e alcance para frente.
- **ESPERA PALAVRA.** Autoriza corrigir o rótulo na lavra sem alterar veredito, apenas para frente?
- **D.** `S={(c.colaborador_id,c.data) for c in CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),status_dia='escala_suspeita').select_related('colaborador') if (s:=status_do_dia_lavrado(c.colaborador,c.data,agora=agora))['status']=='escala_suspeita' and s['rotulo'].startswith('Sem batida') and batidas_do_dia_turno(c.colaborador,c.data)}`. app/escala/models.py:1978-1982,2115-2116; app/ponto/turnos.py:3571-3598.

### 6. E4-NAO-LAVRADO-PASSADO — BACKLOG:1107
- **A/B/0/1.** JA FAZ. Dia de trabalho encerrado sem lavra passa a `sem_certidao`. Painel Operacional lê D4 após encerramento. O admin já recebe a indicação correta. app/core/services/painel_op.py:304-329; app/core/tests/test_e4_7iii_lote_d4.py:118-121; app/templates/core/_painel_card.html:67.
- **2/3/4/5/6/C.** Absorvida em 03/11, medida específica [nao medido]. Zero linhas e voltas. PILULA-UMA-MEDIDA abrange o Painel Operacional, arquivo comum exato [nao verificado]. app/docs/RELATO-ARQUIVO.md:48021; app/docs/CORTES.md:4389.
- **D.** `S={(c.pk,d) for c in Colaborador.objects.filter(empresa=e) for i in range((min(fim,hoje)-ini).days+1) if (d:=ini+timedelta(days=i)) and dia_encerrado(c,d,agora=agora) and status_do_dia_lavrado(c,d,agora=agora)['status']=='previsto'}`. Esperado zero pela regra. app/ponto/turnos.py:2135; app/ponto/status_dia.py:287-340.

### 7. COBPARC-B-CAUSA-NO-MOTOR — BACKLOG:1141
- **A/B/0/1.** A causa específica ainda falta no motor/Cadastro x Realidade. Exemplo col327, 10/11, a parcial sem período deve levar à conferência da ausência. O retrato já oferece essa ação quando retida, enquanto a lista CXR carece da causa do motor. app/ponto/motor_calculo_v2.py:1925-1945; app/escala/services/cadastro_realidade.py:1114-1120; app/folha/tests/test_retrato_porta_pelo_motivo.py:229-239.
- **2/3/4/5/6/C.** 58 dias em 01/11. Cabe lista ao DP agora. A cura específica CXR exige motor, teto zero até `!`. Cruza a área do motor novo em `app/ponto/services/cartorio.py` se alterar o julgamento. CORTES.md:823,827 determina cadastro e porta de edição. CORTES.md:3698,3747-3750 congela os saldos da DIA até corte próprio/v3. Sem autorização de construção.
- **D.** `S=set(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),ata__cobertura_parcial=True,ata__periodo_parcial='sem_periodo').values_list('colaborador_id','data'))`. Conferir a cobertura existente com `dias_que_seguram(e,m,a,hoje=hoje)['dias']`, protesto `PARCIAL_SEM_PERIODO`. app/escala/models.py:2072-2077; app/ponto/services/cartorio.py:807-812; app/folha/portas_retencao.py:17-55.

### 8. BO-[nome]-DESTRAVA — BACKLOG:1171
- **A/B/0/1.** JA FAZ. Caso original #35888, escala 33, avisava que o colaborador devia responder. Hoje a lavra publica aviso cadastral por data e a gaveta o lê. O admin encaminha a correção cadastral. app/folha/portas_retencao.py:357-427; app/folha/retrato_folha.py:1277-1284,1432-1433.
- **2/3/4/5/6/C.** 30/10: 159 dias/71 pessoas. Medida anterior ao pouso em dezembro: comp11 210/56, comp12 281/76. Pousada 18/12, a2f671609. Zero linhas e voltas. Arquivo comum com a data da Folha guardada: `app/folha/retrato_folha.py`. app/docs/BACKLOG.md:1171; app/docs/RELATO.md:16261,16506.
- **D.** `R=dias_que_seguram(e,m,a,hoje=hoje); S={(cid,d['data']) for cid,(_,dias) in R['dias'].items() for d in dias if d['motivo']=='espelho_indefinida' and (ec:=vinculo_do_dia_carregado(cid,d['data'])) and ec.defeito_folga_nao_definida(d['data'])}`. Subtrair os pares publicados por `avisos_cadastrais_da_linha(l)` em `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a)`, suas `linhas` e `l['colab']`. app/folha/models.py:450-470; app/escala/models.py:1524-1536; app/escala/alimentacao.py:309; app/folha/portas_retencao.py:420-427.

### 9. COL900-VINCULO-X-CELULA — BACKLOG:1313
- **A/B/0/1.** PAREI antigo superado. Col900, 01/09, DNA 12h50 versus cadastro correto 07h, primeira batida 06h56. O103 recebeu `!`, regenerou 16 dias e relavrou. TXT emp3 ficou idêntico. Padrões A e B agora têm porta própria e saída cadastral. app/ponto/management/commands/censo_col900.py:13-19; app/docs/BACKLOG.md:1447,1451.
- **2/3/4/5/6/C.** 30/09: inicialmente 84/7, censo revisto 96/8 e zero a regenerar após col900. O103 fechada, saldo cadastral O99 encaminhado ao DP. Teto zero de obra independente. Nova regeneração exige `!`. Cruzaria `app/colaboradores/services/vinculo.py` e `app/ponto/services/fechamento.py`. app/docs/RELATO-ARQUIVO.md:28738-28753; app/ponto/portas/celula.py:1489-1520; app/docs/LEIS.md:71,124.
- **D.** Para cada `c` de `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim))`, obter `v=vinculo_do_dia(c.colaborador_id,c.data,list(EscalaColaborador.objects.filter(colaborador_id=c.colaborador_id).select_related('tipo_escala')),{})`. Comparar `(montar_dna(v,c.data,v.eh_dia_trabalho_calculado(c.data)).get('marcos') or {})` com `(c.dna or {}).get('marcos')`. Estratificar `v.pk!=c.escala_geradora_id` (A), igualdade (B). Confirmar lado correto pela primeira batida antes de classificar dano. app/escala/models.py:1980-2027; app/escala/alimentacao.py:248-307; app/ponto/management/commands/censo_col900.py:104-170.

### 10–11. BO-TRI-R6-4 e R6-5-CDV-D4-CONTADOR — BACKLOG:1369-1370
- **A/B/0/1.** Ambos conservam defeito de diagnóstico. Exemplo histórico col1041, código inválido, comp11: export retém, contador de faltantes pode omitir. Admin/DP pode deixar cadastro sem correção. Há dois sítios, correspondência individual #4/#5 [nao verificado]. app/colaboradores/services/cadastro.py:81-137; app/api/views_mensageria.py:1291-1302; app/folha/export.py:1061-1075.
- **2/3/4/5/6/C.** Dona fechada em 13/12, três pessoas na sombra, lista DP. Teto zero, sem cruzamento comprovado. Uma eventual cura pequena ocuparia os predicados desses dois serviços. Tamanho exato do diff [nao verificado]. Corte REGISTRO-LIMPO de 18/12 libera código pela vez após medida, sem prazo final. app/docs/BACKLOG.md:2224; app/docs/CORTES.md:1091.
- **D4.** `I={i['colaborador_id'] for i in classificar_export(e,m,a) if i['motivo']=='codigo_dominio_invalido'}`. Contar `Colaborador.objects.filter(pk__in=I,situacao='ativo').count()`. app/colaboradores/models.py:313-328; app/colaboradores/services/cadastro.py:111-137.
- **D5.** Mesmo `I`, contar `Colaborador.objects.filter(pk__in=I,isento_ponto=False).count()`. app/api/views_mensageria.py:1291-1302; app/colaboradores/models.py:323-327. Para ambos, dias afetados não se aplicam à retenção cadastral por competência. Dias com célula na janela podem ser contados por `CelulaDia.objects.filter(colaborador_id__in=I,data__range=(ini,fim)).count()`. app/folha/portas_retencao.py:67-69; app/escala/models.py:2129-2134.

### 12. BO-TRI-R6-6-CDV-D2-ROTULO — BACKLOG:1371
- **A/B/0/1.** Chave crua `codigo_dominio_invalido` ainda pode chegar ao copiloto onde deveria vir explicação em português. Exemplo col1041, comp11. DP pode interpretar mal a retenção. mensageria/nucleo/ferramentas.py:1198-1204,1244-1252; app/docs/BACKLOG.md:2220.
- **2/3/4/5/6/C.** Fechada/absorvida em 18/12, cinco ocorrências outubro–dezembro, três cadastros ao DP. Reabre com 10+ pessoas. Teto zero, cura eventual no mapa do leitor, tamanho exato [nao verificado]. Arquivo comum com HAIKU guardado [nao verificado]. app/docs/BACKLOG.md:2222; app/docs/RELATO.md:17010; app/docs/CORTES.md:1091.
- **D.** `MetricaSnapshot.objects.filter(chave='prontidao_folha',escopo='empresa',escopo_id=e.pk,detalhe__mes=m,detalhe__ano=a).order_by('-data_ref','-calculado_em').first()`; ler `detalhe['bloqueios'].get('codigo_dominio_invalido',0)` e cruzar `I` do item 10. Sem fotografia disponível [nao verificado]. Dias não se aplicam. app/inteligencia/models.py:81-97; app/api/views_mensageria.py:210-238.

### 13. BO-TRI-R6-7-CDV-D1-PREVIA — BACKLOG:1372
- **A/B/0/1.** Defeito potencial permanece. Exemplo col1041, comp11: prévia pode dizer “passaria a entrar” após proposta de ajuste de batida, embora código cadastral ainda retenha o TXT. DP pode decidir com promessa incorreta. app/folha/previa.py:123-129,181-184; app/folha/export.py:1061-1075.
- **2/3/4/5/6/C.** Fechada em 13/12, zero pessoas na sombra. Teto zero. Eventual guarda do motivo em `app/folha/previa.py:123-129`, sete linhas do trecho. Cruzamento exato com O280 [nao verificado]. Reabertura exige prova pela ENTRADA-DE-OBRA. app/docs/BACKLOG.md:2221; app/docs/CORTES.md:1091.
- **D.** `R=[r for r in montar_previa(e,m,a)['linhas'] if r['efeito']=='passaria a entrar' and r['motivo'] in {'sem_codigo_dominio','codigo_dominio_invalido','rescisao_modulo_proprio'}]`. Contar pessoas distintas e `S={(r['colaborador_id'],d['data']) for r in R for d in r['dias'] if d['proposta']}`. app/folha/previa.py:29-37,83-104,123-129.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 837 | Copiar tipo | FECHAR | Zero perda provada, dona fechada | RELATO.md:11243 |
| 839 | Lista quarentena | FATIA DE QUARENTENA-DO-COLAB | Depende do juiz e entidade | CORTES.md:852 |
| 1007 | Calendário com fim | JA FAZ | D4 distingue dia encerrado sem certidão | status_dia.py:336 |
| 1021 | Publicação eh_trabalho | JA FAZ | Oferta migrou para status lavrado | calendario.py:93 |
| 1034 | Vocabulário escala suspeita | ESPERA PALAVRA | Rótulo incorreto gravado, aval pendente | BACKLOG.md:1034 |
| 1107 | Não lavrado passado | JA FAZ | Painel lê D4 após encerramento | painel_op.py:304 |
| 1141 | Causa parcial no motor | ESPERA ! | Motor protegido, saída cadastral disponível | CLAUDE.md:123 |
| 1171 | Destrava | JA FAZ | Aviso cadastral pousado | RELATO.md:16506 |
| 1313 | DNA x vínculo | JA FAZ | Porta por dia entregue, saldo ao DP | BACKLOG.md:1447,1451 |
| 1369 | R6 #4 | LISTA AO DP | Três pessoas medidas, dona fechada | BACKLOG.md:2224 |
| 1370 | R6 #5 | LISTA AO DP | Mesmo contador, mesmo destino | BACKLOG.md:2224 |
| 1371 | R6 #6 | FECHAR | Cinco ocorrências, abaixo do limite | BACKLOG.md:2222 |
| 1372 | R6 #7 | FECHAR | Zero pessoas afetadas na medida | BACKLOG.md:2221 |

**Nenhuma obra independente abre.** As sondas de dezembro e janeiro permanecem [nao verificado]. A decisão segue os fechamentos existentes e os portões da ENTRADA-DE-OBRA, CLAUDE.md:255-283.

## 01/01 09:04 · sessao 53243095dc35 · ENTRADA-LOTE22-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1096

A cópia não contém `x_1_linhas.md` como arquivo separado. Usei o anexo da mensagem. O hash da cópia não pôde ser confirmado por Git [nao verificado].

A regra de entrada exige impacto medido, aproveitamento das saídas existentes e respeito à obra dona. Menos de dez colaboradores, sem dinheiro exportado errado, segue para aviso ou DP. `CLAUDE.md:255-283`.

## Julgamento dos itens

1. **LENVIVOS-COBRANCAS-VIVAS.** Permanece a divergência. Uma ausência parcial dispensa o marco cobrado, outro marco continua apagado, o chamado deixa de protestar, mas seu fio ainda entra na contagem que pode impedir a cobrança restante. O correto é cobrar o resto. A segunda passada pode corrigir após o fechamento. Duração [nao verificado]. Censo de 31/10 [nao medido]. `app/ponto/services/cartorio.py:1648,1739-1767,1806,1144-1164`; `app/ponto/supra_juiz.py:394-455`.
2. **MEMO-C6.** Contrato incompleto confirmado. Pergunta julgada viva, ata alterada em memória para marco aceso, mesma instância consultada novamente: o memo pode devolver a resposta anterior. A medida de 31/10 registrou ausência de caminho real. O memo termina com a instância. Fecha a entrada independente e conserva o assunto para a próxima intervenção no C6. `app/chamados/juizes.py:921-1003`; `app/chamados/services/fio.py:1439`; `app/docs/BACKLOG.md:1077`.
3. **MEMO-C6-BATIDAS-PREFETCH.** O caminho denunciado foi protegido. O cartório abre transação antes do julgamento, termina a leitura e somente então executa a regularização pendente pelo `on_commit`. A batida desencadeia novo julgamento. Duração nessa hipótese, zero dentro do ato. Outros caminhos [nao verificado]. `app/ponto/services/cartorio.py:1077-1106,1280-1286`; `app/chamados/signals.py:134-158`; `app/ponto/signals.py:102-114`.
4. **V-FASE-AS-OF-UNIVERSO.** Já inclui vínculos históricos 12x36, mesmo quando o último vínculo é de outro ciclo. O juiz identifica o vínculo de cada dia e os carimbos posteriores reabrem a janela antiga. Rotina diária às 08:33. [nao medido]. `app/ponto/management/commands/censo_fase_12x36.py:109-170`; `app/escala/services/fase_12x36.py:151-203`; `app/config/crons.py:718`.
5. **DST-2A, declaração.** Ainda refaz a pergunta. `trabalha=None` sem tipo na ata vira `indefinido` na grade, a declaração pula o dia, embora o C18 permita cobrar. Com marco apagado, deveria oferecer a declaração correspondente. Caso produtivo [nao medido]. Rotina corretiva [nao verificado]. `app/escala/services/leitor_celula.py:532-564`; `app/chamados/services/declaracao_texto.py:123-125`; `app/chamados/juizes.py:529-544`.
6. **DST-2A, supra.** Ainda existe predicado próprio. Uma parcial com `trabalha=False` e previsto positivo pode alcançar o ramo que acusa furo, embora C18 cale o dia. A ocorrência real desse conjunto [nao verificado]. Repetir o julgamento conserva o predicado. `app/ponto/supra_juiz.py:360-397,519-520`; `app/chamados/juizes.py:542-544`.
7. **E3-GRADE-SUBTIPO-FOLGA.** Permanece. Lança-se folga compensatória, A2 reconhece folga, a grade produz ausência e o status mostra ausência. Deve transportar a faixa A2 ao status. O cartório diário repete a classificação. [nao medido]. Preservar o rótulo utilizado no dinheiro. `app/escala/utils.py:1336-1356`; `app/ponto/precedencia.py:78-79`; `app/ponto/status_dia.py:141-149`.
8. **E3-HASH-A2.** Permanece. Dia indefinido lavrado como escala suspeita, acrescenta-se feriado ou folga sem alterar os demais insumos, impressão permanece igual, cartório pula a célula. Deveria mostrar a folga reconhecida por A2. Pode durar até outro insumo mudar. [nao medido]. Já destinada à E2. `app/ponto/services/cartorio.py:504-519,1657-1685`; `app/ponto/status_dia.py:178-185`; `app/docs/BACKLOG.md:1095,1160`.
9. **ISENTO M2.** Fragilidade do teste permanece, mas outros testes verificam diretamente a impressão do isento e seu horizonte. Sem erro funcional demonstrado. `app/ponto/tests/test_e3_isento_na_impressao.py:52-56,78-101,239-248`.
10. **ISENTO M3.** Absorvido pelo teste `test_sem_bump_do_horizonte_do_isento`. `app/ponto/tests/test_e3_isento_na_impressao.py:103-107`.
11. **ISENTO M4.** Restam quatro leitores crus. Hoje a resposta coincide com o juiz que lê a mesma flag booleana. Sem dano demonstrado. `app/ponto/services/cartorio.py:1010,1517,1545,2214`; `app/core/constants.py:13-18`.
12. **ISENTO M7.** A exceção histórica é expressamente autorizada. Comp até setembro conserva a fotografia, fato novo rejulga, backfill único no fim. `app/docs/ADR/0003-celula-tres-naturezas.md:27-30`; `app/docs/CORTES.md:866`; `app/docs/LEIS.md:147`.
13. **ISENTO M8.** Permanece. Célula de outra competência recebe julgamento novo, o marco global do colaborador envelhece a pergunta antiga e esta pode ser relavrada sem mudar seu veredito. Medida do anexo em 02/11, uma pergunta. Cron de cinco minutos, até 500 perguntas por rodada, consome o stale, mas mantém sua causa. Dinheiro errado [nao verificado]. `app/chamados/veredito_lavrado.py:151-233`; `app/chamados/management/commands/lavrar_perguntas_stale.py:51-90`; `app/docs/CRONS.md:27`.
14. **E3-L02-PENDENTE.** O status ainda não incorpora CXR, porém a saída lavrada já existe. O C12 leva o caso de cadastro à lista existente, por lavra diária do motor. A condição original de esperar V3 por falta de saída perdeu fundamento. [nao medido]. `app/ponto/status_dia.py:115-165`; `app/ponto/services/cxr_na_lista.py:150-185`; `app/escala/services/cadastro_realidade.py:447-468`; `app/docs/CRONS.md:68`.
15. **F1C4(1).** Emissor e supra antigo migraram. Vigia ainda seleciona `trabalha=True`; dia do colaborador, frota e passivo podem tratar `None` como folga. O limbo perde visibilidade ou cobrança. Vigia roda a cada dez minutos, cartório diariamente, duração efetiva [nao verificado]. Fila por causa pergunta previsto de vizinhos; métricas de preenchimento têm outra pergunta. `app/chamados/management/commands/disparar_perguntas_competencia.py:162-191`; `app/ponto/supra_juiz.py:575-579`; `app/ponto/services/vigia_de_hora.py:29`; `app/ponto/services/dia_do_colab.py:136`; `app/relatorios/dia_da_frota.py:50`; `app/ponto/services/passivo_s84.py:96`; `app/chamados/services/fila_por_causa.py:202-244`; `app/inteligencia/calculadores.py:52,149`; `app/relatorios/furos.py:122-160,224`.
16. **F1C4(2).** A parcial passou a cobrar o resto tanto no C18 como no supra. A divergência residual está no DST acima. `app/chamados/juizes.py:516-544`; `app/ponto/supra_juiz.py:360-397`.
17. **F1C4(3).** Intermitente sem âncora deve cobrar quando há assinatura real. Cluster e intervalo consultam o juiz. O corte confirma essa regra. `app/ponto/services/cluster_espurio.py:23-39`; `app/ponto/management/commands/detectar_intervalo_ausente.py:49-73`; `app/docs/CORTES.md:864`.
18. **F1C4(4).** Absorvido em testes de nascimento de pergunta, Pauta DP e chamado de cluster. Cobertura integral de variantes e execução atual [nao verificado]. `app/chamados/tests/test_f1c4_3_emissores.py:201-218`; `app/ponto/tests/test_varredura_cluster_evento.py:36-48`.
19. **O261-E-PAI-TERMINAL-RESIDUAL.** Fechamento e reapontamento existentes têm guarda por pergunta e competência. Resta o nascimento: disputa com pai terminal, nova pergunta viva sem destino, fio ancorado no pai terminal. O nascimento ainda grava sem aquela guarda. Deveria ter âncora viva do próprio dia. Eventos podem reatar órfãs elegíveis, cron é vigia. Duração [nao verificado], [nao medido]. `app/chamados/models.py:367-446,3664-3710`; `app/chamados/services/fio.py:100-121,1373-1382`; `app/chamados/reconciliador.py:1955-2011`.
20. **BO-TRI-R5-7-E4D-ROTA-B.** Registro de 02/12 declara BO provado em memória, sem dinheiro. O anexo não descreve o defeito, impedindo verificar sua sobrevivência, sequência de atos, rotina e impacto. A dona está registrada e pousou em 29/11. `app/docs/BACKLOG.md:1368,850`; [nao verificado].
21. **O172.** A data segue fora da impressão. Medida de 04/10, uma pessoa e dois dias de setembro com hash igual. As comparações continuam por célula, portanto o resultado está correto para sua finalidade. Sem dano demonstrado. `app/ponto/services/cartorio.py:504-519,1501,1668`; `app/docs/BACKLOG.md:1646`.

## Sondas somente de leitura

Para cada `(m,a)` em `[(12,2026),(1,2027)]` e `e in Empresa.objects.all()`, usar `i,f=janela_fechamento(m,a,e)` e `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=hoje).select_related('colaborador','colaborador__empresa')`. Formar conjuntos `R` de pares `(colaborador_id,dia)` e contar `len({p for p,d in R}),len(R)`. Competência corrente parcial. `app/ponto/janelas.py:66-69`; `app/escala/models.py:1978-1983`.

- **LENVIVOS:** `R={(c.colaborador_id,c.data) for c in C for ch in chamados_que_falam_de_batida(c.colaborador).get(str(c.data),[]) if ch.status_local in VIVOS and fio_vivo(ch.perguntas_que_resolvem.all()) and (dia_sem_trabalho(c) or marcos_acesos(ch,c) is True)}`. Candidatos à divergência, dano intrato [nao verificado]. `app/ponto/services/cartorio.py:133-160`; `app/chamados/models.py:67,4337-4343`.
- **MEMO-C6:** `P=PerguntaDisputa.objects.filter(celula__in=C).select_related('celula','disputa__colaborador').prefetch_related('decisoes')`. Comparar `pergunta_viva(p,agora=agora)` com `_pergunta_viva_calc(p,agora=agora)` na mesma instância. O banco atual não reconstitui mutações intrato. `app/chamados/models.py:3038-3061`; `app/chamados/juizes.py:963-1003,1622`.
- **PREFETCH:** `RegularizacaoItemBatida.objects.filter(regularizacao__colaborador__empresa=e,data__range=(i,f),regularizacao__materializada_em__isnull=False).values_list('regularizacao__colaborador_id','data').distinct()`. Conta candidatos; a ordem intrato histórica [nao verificado]. `app/chamados/models.py:5507-5519,5557-5589`.
- **V-FASE:** `E=Colaborador.objects.filter(escalas__tipo_escala__tipo_ciclo='12x36')`; `R=C.filter(escala_geradora__tipo_escala__tipo_ciclo='12x36').exclude(colaborador_id__in=E.values('pk')).values_list('colaborador_id','data')`. A relação garante conjunto vazio para vínculos históricos preservados. `app/escala/models.py:1130-1136,1990-1995`.
- **DST:** usar `D(c)` como o dia devolvido por `grade_da_celula(c.colaborador,c.data,c.data)` e `J=dia_sem_trabalho`. Declaração: `J(c)!=(D(c)['tipo_dia']!='trabalho' and not ausencia_parcial_cobra_o_resto(D(c)))`. Supra: `J(c)==(D(c)['tipo_dia']=='trabalho' or (D(c)['tipo_dia']=='ausencia' and bool(D(c).get('cobertura_parcial'))))`. Confirmar faltantes e demais guardas do ramo antes de contar dano. `app/chamados/services/declaracao_texto.py:91-148`; `app/ponto/supra_juiz.py:360-397`.
- **E3-GRADE:** `R={(c.colaborador_id,c.data) for c in C.filter(ata__tipo_dia='ausencia',status_dia='ausencia') if fatos_do_dia(c.colaborador,c.data)['tipo_do_dia'] in ('folga_compensatoria','feriado_folga')}`. `app/ponto/precedencia.py:274-289`; `app/escala/models.py:2077,2115`.
- **E3-HASH:** `R={(c.colaborador_id,c.data) for c in C.filter(veredito='indefinida',status_dia='escala_suspeita') if folga_humana_ou_feriado(fatos_do_dia(c.colaborador,c.data))}`. Divergência atual de status, causa exclusiva pelo hash [nao verificado]. `app/ponto/status_dia.py:145-185`; `app/ponto/precedencia.py:208-223`.
- **M2/M3/M4/M7:** M2/M3 são testes, sem predicado de incidente no banco. M4: `bool(c.colaborador.isento_ponto)!=isento_ponto(c.colaborador)`. M7: `C.filter(colaborador__isento_ponto=True)` com `(versao_para(c.data,e) or 0)<4`. `app/colaboradores/models.py:296`; `app/core/constants.py:13-18`; `app/ponto/services/cartorio.py:288,576-581`.
- **M8:** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),chamado_destino__status_local__in=VIVOS)`; `M=marcos_do_lote({p.colaborador_id for p in P},ate=agora)`. Selecionar `esta_stale(p,M,agora) and not esta_stale(p,{},agora)` e `CelulaDia.objects.filter(colaborador_id=p.colaborador_id,julgada_em=M.get(p.colaborador_id)).exclude(data__range=(i,f)).exists()`. Conta candidatos presentes. Excesso histórico já relavrado [nao verificado]. `app/chamados/veredito_lavrado.py:151-233`; `app/chamados/models.py:3038-3056,3220-3236`.
- **L02:** `R={(x['colab'],x['data']) for x in ultimo_lavrado().get('itens',[]) if x['empresa']==e.pk and x['competencia']==f'{m:02d}/{a}' and x['data']}`. Usar leitor de `cxr_na_lista`, obtendo também minutos publicados. `app/ponto/services/cxr_na_lista.py:63-92,150-185`; `app/inteligencia/models.py:81-106`.
- **F1C4:** (1) `J(c)!=(not c.trabalha)` para textos e placares; vigia `c.trabalha is not True and not J(c)`, confirmar marcos vencidos. (2) sonda DST supra. (3) `C.filter(ata__sem_ancora=True)` com ciclo intermitente pela escala vigente e leitura real de `_leitura_da_celula(c)` ou `furos_intervalo(c.colaborador,c.data,dias=1)`. (4) nascimento ausente não se reconstrói pelo estoque [nao medido]. Referências nos itens 15-18.
- **PAI-TERMINAL:** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f)).filter(Q(chamado_destino__status_local__in=TERMINAIS)|Q(chamado_destino__isnull=True,disputa__chamado__status_local__in=TERMINAIS))`; contar `(p.colaborador_id,p.data_evento)` quando `pergunta_viva(p)` e `competencia_do_dia_entregue(p.data_evento,e) is False`. `app/chamados/models.py:3038-3056,4337-4343`; `app/chamados/services/vigia_fio.py:839-861`.
- **BO ramo 5:** falta o predicado do caso original para escrever consulta específica [nao verificado].
- **O172:** `C.filter(julgada_em__isnull=False,impressao__isnull=False).values('colaborador_id','impressao').annotate(n=Count('data',distinct=True)).filter(n__gt=1)`. Contar pessoas distintas e somar `n`. `app/escala/models.py:2042-2043`.

## Cortes, cruzamentos e teto

- **DST:** declaração já é fatia da PIRAMIDE desde 23/12. Corte de 31/12 mantém a P4 fechada, exige outra palavra para cada conserto e deixa o mapa em leitura. O corte de 01/01 mantém a proibição. **Autoriza corrigir os dois leitores do C18 na fatia da obra dona?** `app/docs/BACKLOG.md:1096`; `app/docs/CORTES.md:4698,4705,4825,5065`.
- **PAI-TERMINAL:** registro de 13/11 manda esperar o corte da tabela. A referência antiga `CORTES.md:397` hoje corresponde a outro corte. Literal e prazo final [nao verificado]. **Autoriza liberar o residual por pergunta e dia, preservando a separação de competências?** `app/docs/BACKLOG.md:1046`; `app/docs/PROMPTS.md:2249`.
- **Cruzamentos:** cartório pertence à área indicada do motor novo (`app/ponto/services/cartorio.py`); C18 e seus testes de contrato cruzam a Pirâmide (`app/core/juizes.py:314`). Sobreposição exata dos diffs guardados e com as demais seis peças indicadas [nao verificado]. O bloco do motor permanece aguardando Ronald. `app/docs/CORTES.md:4982`.
- **Teto:** zero voltas para saídas encerradas ou em espera; proposta de uma volta para cada fatia comprovada, após medida e liberação. Qualquer alteração de motor v2, gravado exportado, dado de escala/vínculo ou migration exige o `!` conforme o pedido e `CLAUDE.md:123,193-196`. E3-GRADE e E3-HASH devem preservar esses dados.

## Fecho

| BACKLOG | Item | Saída | Motivo | Evidência |
|---|---|---|---|---|
| 1076 | LENVIVOS | FECHAR | Divergência sem dano produtivo provado | cartorio.py:1750 |
| 1077 | MEMO-C6 | FECHAR | Contrato latente sem caminho real medido | juizes.py:952 |
| 1078 | PREFETCH | JA FAZ | Regularização aguarda commit do julgamento | cartorio.py:1106 | [nao verificado]
| 1082 | V-FASE | JA FAZ | Universo inclui vínculos históricos | censo_fase_12x36.py:109 |
| 1091 | DST declaração | ESPERA PALAVRA | Fatia da Pirâmide já registrada | BACKLOG.md:1096 |
| 1091 | DST supra | ESPERA PALAVRA | Mesmo juiz, correção aguarda aval | CORTES.md:4698 |
| 1093 | E3-GRADE | FECHAR | Subtipo divergente, nenhum caso medido | escala/utils.py:1356 |
| 1095 | E3-HASH | FATIA DE E2 | Dona da impressão já indicada | BACKLOG.md:1160 |
| 1113 | M2 | FECHAR | Fragilidade de teste sem dano | test_e3_isento_na_impressao.py:78 | [nao verificado]
| 1113 | M3 | JA FAZ | Teste substituído | test_e3_isento_na_impressao.py:103 | [nao verificado]
| 1113 | M4 | FECHAR | Respostas atualmente equivalentes | core/constants.py:18 |
| 1113 | M7 | FECHAR | Horizonte autorizado | CORTES.md:866 |
| 1113 | M8 | FECHAR | Um caso histórico, sem dinheiro errado demonstrado | BACKLOG.md:1113 |
| 1126 | L02 | LISTA AO DP | C12 já publica a lavra | cadastro_realidade.py:447 |
| 1143 | F1C4(1) | LISTA AO DP | Saída de cadastro já decidida em dezembro | BACKLOG.md:1088 |
| 1143 | F1C4(2) | JA FAZ | Parcial cobra o restante | juizes.py:542 |
| 1143 | F1C4(3) | JA FAZ | Sem âncora cobra pela lei | CORTES.md:864 |
| 1143 | F1C4(4) | JA FAZ | Testes de nascimento existentes | test_f1c4_3_emissores.py:201 | [nao verificado]
| 1046 | PAI-TERMINAL | ESPERA PALAVRA | Residual aguarda corte da tabela | BACKLOG.md:1046 |
| 1368 | BO-R5-7 | FATIA DE E4D | BO registrado na dona, caso específico indisponível | BACKLOG.md:1368 |
| 1646 | O172 | FECHAR | Comparação por célula preserva identidade do dia | cartorio.py:1668 |

**Nenhuma obra independente abre.** As medidas atuais de produção permanecem [nao medido] e as fatias identificadas têm dona ou corte de espera, conforme `CLAUDE.md:255-283`.

## 01/01 09:02 · sessao 542b6921685d · - · - · origem=Ronald (tmux)

- **STATUS-ESCALA-SUSPEITA-VOCAB — ESPERA PALAVRA.** Defeito de texto vivo em `app/ponto/status_dia.py:40-41,145-148`. O teste com batida confirma `escala_suspeita` em `app/ponto/tests/test_e3_status_lavrado.py:45-50`. O calendário exibe o rótulo gravado. A alteração exige aval segundo `app/docs/BACKLOG.md:1034`, com guarda de competências exportadas em `CLAUDE.md:193-195`. Corte nominal [nao verificado].
- **E4-NAO-LAVRADO-PASSADO — JA FAZ.** Pouso da E4-L1 em 03/11, `app/docs/RELATO-ARQUIVO.md:48021`. O painel só mostra D4 após encerramento, e o golden já espera `sem_certidao` no passado e no dia encerrado sem lavra. `app/core/services/painel_op.py:304-329`, `app/core/tests/test_e4_7iii_lote_d4.py:118-121`.
- **COBPARC-B-CAUSA-NO-MOTOR — ESPERA !.** Continua ausente a causa C12 específica, mas já existe caminho de conferência da ausência no retrato, inclusive teste do col327 em 10/11. `app/folha/portas_retencao.py:17-55`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:229-239`. O cadastro pode ser resolvido pela lista ao DP. Motor protegido por `CLAUDE.md:123`.
- **BO-[nome]-DESTRAVA — JA FAZ.** Pousada em 18/12, `app/docs/RELATO.md:16506`. Aviso cadastral por data na gaveta e A11 na lista, `app/folha/portas_retencao.py:372-389`, `app/folha/retrato_folha.py:1277-1284`, `app/escala/services/cadastro_realidade.py:644-695`.

Sondas detalhadas enviadas ao agente principal. Nenhuma medição atual executada.

## 01/01 09:01 · sessao 57c91ed52e4b · - · - · origem=Ronald (tmux)

- **E3-HASH-A2 — FATIA E2/O280.** A2 continua decidindo o status, sem integrar a impressão. Folga lançada após lavra `indefinida` pode deixar `escala_suspeita` quando deveria aparecer `folga`. O cron pula impressão igual até mudança de outro insumo. Caso produtivo [nao verificado], [nao medido]. Uma volta. Arquivo comum `app/ponto/services/cartorio.py:1657-1685`, `app/ponto/status_dia.py:145-148,178-185`, `app/docs/BACKLOG.md:1095`.
- **M2 — FECHAR.** Mutante ainda muda a versão inteira, mas golden testa diretamente o horizonte e a impressão do isento. Nenhum dano observado. `app/ponto/tests/test_e3_isento_na_impressao.py:52-56,78-101,239-248`.
- **M3 — JA FAZ.** Teste antigo substituído pelo selo de versões até a competência 10. `app/ponto/tests/test_e3_isento_na_impressao.py:103-107`.
- **M4 — FECHAR.** Quatro leitores crus restantes. A resposta atual equivale ao juiz, cuja fonte é a flag booleana. `app/ponto/services/cartorio.py:1010,1517,1545,2214`, `app/core/constants.py:13-18`, `app/colaboradores/models.py:296`.
- **M7 — FECHAR.** Exceção histórica é deliberada. Passado permanece foto até fato novo ou BACKFILL-UNICO. `app/docs/ADR/0003-celula-tres-naturezas.md:27-30`, `app/docs/CORTES.md:866`, `app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:576-581`.
- **M8 — FECHAR como obra independente.** Relavra desnecessária permanece possível: célula de outra competência atualiza marco do colaborador, pergunta fica stale, cron relavra mesmo veredito. Anexo, 02/11, uma pergunta p28416. Cron de cinco minutos, teto 500, só destinos vivos. `app/chamados/veredito_lavrado.py:151-233`, `app/chamados/management/commands/lavrar_perguntas_stale.py:51-90`, `app/docs/CRONS.md:27`.
- **E3-L02-PENDENTE — LISTA AO DP.** Status continua sem CXR, porém C12 lê a saída do motor lavrada em rotina diária desde 08/11. O caso de cadastro já chega à lista. Se for necessário integrar o status, fatia O280. `app/docs/LEIS.md:176`, `app/ponto/status_dia.py:115-165`, `app/ponto/services/cxr_na_lista.py:150-185`, `app/escala/services/cadastro_realidade.py:447-468`, `app/docs/CRONS.md:68`.

Sondas e referências de modelos encaminhadas ao agente principal. Nenhuma consulta executada, nenhuma alteração realizada.

## 01/01 09:01 · sessao ac27210cb9ff · - · - · origem=Ronald (tmux)

- **DST-2A** continua em `chamados/services/declaracao_texto.py:124` e `ponto/supra_juiz.py:360`. Limbo sem tipo vira `indefinido` no leitor e cala a declaração, embora C18 permita cobrar (`escala/services/leitor_celula.py:532-564`, `chamados/juizes.py:543-544`). O supra pode acusar parcial de célula `trabalha=False` com previsto positivo. Casos reais [nao verificado]. Declaração já incorporada à PIRÂMIDE em 23/12 (`app/docs/BACKLOG.md:1096`). **ESPERA PALAVRA**, `CORTES.md:4698,4705,5065`. Autoriza corrigir os dois leitores na fatia da obra dona?
- **E3-GRADE-SUBTIPO** vivo. Grade reduz subtipo a ausência (`escala/utils.py:1336-1356`), A2 define folga (`ponto/precedencia.py:78-79`) e status acusa ausência antes da guarda humana (`ponto/status_dia.py:141-149`). Repetir julgamento mantém a regra. Dona ESPINHA-E (`app/docs/GRADE-MESTRA.md:691`). Transportar faixa A2, preservar tipo financeiro; se mudar dinheiro, exige `!`. **FECHAR** independente sem caso medido, ou fatia da dona após medida. Teto proposto uma volta.
- **F1C4(1)** disparar e supra antigo :443 migraram (`disparar_perguntas_competencia.py:162-191`, `supra_juiz.py:575-579`), relatório principal usa D4 (`relatorios/furos.py:122-160`). Restam vigia `trabalha=True` (`vigia_de_hora.py:29`), textos/placar/passivo que achatam None (`dia_do_colab.py:136`, `relatorios/dia_da_frota.py:50`, `passivo_s84.py:96`). Registro de 20/12, 30 dias de um colaborador em 12 e 01, lista de cadastro (`BACKLOG.md:1088`), sonda original [nao verificado]. **LISTA AO DP** para esse limbo, demais divergências sem medida aguardam fatia da dona. Fila de vizinhos previstos e métricas de preenchimento possuem outra pergunta (`fila_por_causa.py:202-244`, `inteligencia/calculadores.py:11-23,52-56`, ADR0004:11-23).
- **F1C4(2) JA FAZ**, parcial cobra resto no C18 e supra (`juizes.py:516-544`, `supra_juiz.py:360,394-397`), residual DST acima.
- **F1C4(3) JA FAZ**, limbo cobra quando assinatura real; `cluster_espurio.py:23-39`, `detectar_intervalo_ausente.py:49-73`, testes `test_f1c4_3_emissores.py:132-155`. Cron alarme `config/crons.py:559,673,2204-2206`.
- **F1C4(4) JA FAZ**, testes de nascimento pergunta/Pauta DP `test_f1c4_3_emissores.py:201-218`, chamado cluster `test_varredura_cluster_evento.py:36-48`, vigia limbo `test_vigia_de_hora.py:184-207`. Registro sombra 23→1 chamado novo em 31/10 (`BACKLOG.md:1109`). Execução atual [nao verificado]. [nao verificado]

Sondas por `janela_fechamento(mes,ano,empresa)` (`ponto/janelas.py:66-69`) em `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim)).select_related('colaborador','colaborador__empresa')` (campos `escala/models.py:1978-1983,2077,2115`). Contar pares `(colaborador_id,data)` e IDs distintos:

- DST declaração: `J(c)!=(t!='trabalho' and not P(a))`, `a=c.ata or {}`, `t=a.get('tipo_dia') or ('trabalho' if c.trabalha else 'folga' if c.trabalha is False else 'indefinido')`, `J=dia_sem_trabalho`, `P=ausencia_parcial_cobra_o_resto`. Confirmar lâmpadas apagadas no leitor real, `declaracao_texto.py:91-148`.
- DST supra: `J(c)==(t=='trabalho' or (t=='ausencia' and bool(a.get('cobertura_parcial'))))`, refinar portão completo `supra_juiz.py:360-397`.
- E3: `ata__tipo_dia='ausencia',status_dia='ausencia'`, `f=fatos_do_dia(c.colaborador,c.data)`, `f['faixa']=='folga' and f['tipo_do_dia'] in ('folga_compensatoria','feriado_folga')` (`precedencia.py:274-289`).
- F1C4: `J(c)!=(not c.trabalha)` para textos/placar, intersectar com pares retornados por `passivo_s84.classificar()` para passivo (:62-105). Vigia `c.trabalha is not True and not J(c)`, confirmar por `marcos_vencidos` (`cartorio.py:937`). Intermitente `ata__sem_ancora=True`, vínculo vigente de ciclo intermitente, `_leitura_da_celula(c)` ou `furos_intervalo(c.colaborador,c.data,dias=1)`. Nascimento não tem medida retrospectiva específica [nao verificado].

## 01/01 09:01 · sessao c70df4c7cba2 · - · - · origem=Ronald (tmux)

- COL900 — **JA FAZ**. O103 fechada em 30/09 às 23:3x, com regeneração por dia, relavra e TXT idêntico da emp3. O105 guarda o saldo da emp2. Os 84 dias/7 pessoas eram uma medida histórica, posteriormente revista. `app/docs/BACKLOG.md:1445-1447`; `app/docs/RELATO-ARQUIVO.md:28738-28753`; `app/ponto/portas/celula.py:1489-1520`. Nova alteração de vínculo, célula ou exportada exige `!`.
- CDV R6 #4 e #5 — **LISTA AO DP**. Os dois diagnósticos ainda omitem códigos inválidos, mas a dona fechou em 13/12 com três colaboradores. A correspondência individual #4/#5 aos dois sítios está [nao verificado]. `app/colaboradores/services/cadastro.py:81-137`; `app/api/views_mensageria.py:1291-1302`; `app/docs/BACKLOG.md:2224`.
- CDV R6 #6 — **FECHAR**, absorvida em 18/12. Ainda existe chave crua ao copiloto, cinco ocorrências em outubro–dezembro, três cadastros destinados ao DP. Reabre com dez colaboradores. `mensageria/nucleo/ferramentas.py:1198-1204,1244-1252`; `app/docs/BACKLOG.md:2222`; `app/docs/RELATO.md:17010`.
- CDV R6 #7 — **FECHAR**, medida de zero colaboradores em 13/12. Ainda é possível a prévia prometer entrada para retenção cadastral, pela ausência de guarda do motivo. `app/folha/previa.py:123-129,181-184`; `app/docs/BACKLOG.md:2221`.

Sondas exatas encaminhadas ao agente principal. Medidas de 12/2026 e 01/2027 [nao verificado]. Nenhuma escrita ou teste executado. [nao verificado]

## 01/01 09:01 · sessao 47e696faced6 · - · - · origem=Ronald (tmux)

- **COPIAR-TIPO-PERDE-HORARIO — FECHAR.** Erro presente em `app/escala/services/cadastro_tipo.py:508-530`; a cópia completa existe em `:538-562`. Em 12/12, 11 cópias e zero colaboradores com perda provada. A dona TIPOESCALA-SEM-TRILHA também foi fechada. `app/docs/BACKLOG.md:837,882`.
- **LISTA-DE-QUARENTENA — FATIA DE QUARENTENA-DO-COLAB.** A lista depende do juiz e da entidade ainda ausentes. A tela atual consulta arquivamento por chamado. `app/chamados/views_arquivar.py:174-209`. Corte vigente `app/docs/CORTES.md:852,856`. Pergunta pendente sobre 16 versus 15 janelas registrada em `app/docs/RELATO-ARQUIVO.md:46482`.
- **E4-CAL-DIA-COM-FIM-LE-A-FOLHA — JA FAZ.** Calendário lê D4, que distingue trabalho encerrado sem certidão de falta decidida. `app/colaboradores/services/calendario.py:857-868`, `app/ponto/status_dia.py:329-340`. Pouso registrado em 03/11. `app/docs/RELATO-ARQUIVO.md:48021`.
- **E4-CALENDARIO-QUEM-PUBLICA-EH-TRABALHO — JA FAZ.** O predicado lê o status oficial. O campo `eh_trabalho` perdeu seu leitor. `app/colaboradores/services/calendario.py:93-111,912-914`. Medição de 03/11 de 3.041 para 4.453 ofertas, aceita pelo Ronald. `app/docs/RELATO-ARQUIVO.md:48021,48033`.

Sondas, modelos, exemplos e dependências encaminhados ao agente principal. Nenhuma obra independente indicada por esses quatro itens.

## 01/01 09:01 · sessao 1bd15ac1a69b · - · - · origem=Ronald (tmux)

- **LENVIVOS** — FECHAR. Divergência ainda existe, mas dano em produção não demonstrado. `cartorio.py:1648,1750,1765,1806`, `supra_juiz.py:394-396`.
- **MEMO-C6** — FECHAR como obra independente, anotação para próxima intervenção no C6. Contrato incompleto, sem caminho real demonstrado. `BACKLOG.md:1077`, `juizes.py:921-1004`.
- **PREFETCH** — JA FAZ. Julgamento atual mantém transação até terminar, regularização roda após commit. `processar_cartorio.py:69-71`, `cartorio.py:1077-1106,1280-1286`, `signals.py:134-158`. [nao verificado]
- **O172** — FECHAR. Impressão identifica insumos e comparação considera a própria célula. `cartorio.py:504-519,1501,1668`, `BACKLOG.md:1646`.

Sondas, exemplos e ressalvas encaminhados ao agente principal.

## 01/01 08:50 · sessao c0c4f7e3878b · ENTRADA-LOTE20-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1361

Nenhuma obra independente reúne hoje medida suficiente, ausência de cruzamento e autorização. Há curas já pousadas e casos que pertencem a obras existentes. Os anexos foram lidos do texto fornecido, pois os arquivos correspondentes não estavam na cópia. Incidência atual em produção [nao verificado].

## Entrada das 12 linhas

**1. BO-TRI-R3-8 — FD6.** Vivo. 12x36 com dobra, pausa de 420 min, batidas 07:00–13:40 e 17:00–19:00. Regra 520−420=100 min HE100; motor paga 120; vigia encontra teto 100. Teste FD6 continua `expectedFailure`. Motor novo ainda depende da classificação da fatia 8, guardada. [nao medido] em produção. Fatia da FERIADO-12X36-PASSADA-POR-DIA, cruzando O280 pela bateria. Teto proposto de uma volta, após `!` próprio. A dona previa pergunta até 05/12. `app/ponto/motor_calculo_v2.py:3300–3304`, `app/folha/porta_export.py:321–378`, `app/ponto/tests/test_o280_bateria_da_lei.py:6408–6434`, `app/docs/BACKLOG.md:3001`, `app/docs/CORTES.md:4983–5005`.

**2. BO-TRI-R2-1 — L097.** Vivo apesar do pouso da dona em 29/11. Folga de feriado elegível, 6x1, janela ativa, 07:00–11:00, limite 240. Regra 240 HE100; recusa automática vigente produz zero. Recusa administrativa e automática revogada continuam bloqueando. Motor novo também perde a distinção de origem. Bateria caso 22 cobre feriado recusado, sem distinguir as duas origens. [nao medido] para este defeito. A cura anterior mediu +62,40 h em nove pessoas na comp 10. Uma volta proposta, `!` motor, fatia da dona e cruzamento O280. `app/docs/LEIS.md:117`, `app/docs/RELATO.md:17779,17785`, `app/ponto/motor_calculo_v2.py:1655–1676,1735–1750`, `app/ponto/calculador/pausa_janela.py:72–74`, `app/ponto/tests/test_o280_bateria_da_lei.py:6689`, `app/docs/BACKLOG.md:2381`.

**3. BO-TRI-R2-2 — O214.** Vivo. Mesmo cadastro e batidas do item 2. A porta grava recusa automática sem recalcular; 240→0 min na apuração seguinte, conforme ensaio de 02/12. A origem é a mesma do item 2. A bateria O273 exercita recusa/envelhecimento, sem esse feriado. [nao medido] em produção. Fatia da O214 com a cura da L097 na origem; uma volta compartilhada, `!` motor. `app/ponto/portas/he.py:418–421`, `app/ponto/motor_calculo_v2.py:1735–1750`, `app/ponto/tests/test_o280_bateria_da_lei.py:2816–2837`, `app/docs/BACKLOG.md:1345,1363`.

**4. BO-TRI-R4-3 — O24.** Vivo na resposta da tela, embora a dona tenha marca de baixa em 07/12. Um colaborador vetado, zero processados, HTTP 204 com sucesso. O serviço já oferece `retornar_barrados=True` e registra o veto; a view descarta os motivos. Rubricas não mudam neste caso. O contrato L-007 exige resposta de recusa com trilha. Bateria O280 específica [nao verificado]. [nao medido] em produção. Fatia da O24, uma volta proposta, usando o retorno existente; cruza O280 pelo serviço de fechamento se este for alterado. A ordem original exige CARTÃO=ESPELHO 6/6. `app/ponto/views.py:1255–1282`, `app/ponto/services/fechamento.py:1597–1634`, `app/core/respostas.py:147–162`, `app/docs/CORTES.md:703`, `app/docs/BACKLOG.md:1504`.

**5. V3-MOTOR-FERIADO-HE100-NOTURNA.** Pousado em 07/11, `8ba232561`. Caso F11, 6x1 partido, feriado, 21:00–00:00: HE100 180 min, parte noturna 120 min. Antes zero; hoje o ramo da dobra escreve 120. Novo motor calcula a parte noturna quando recebe a cota HE100; sem cota declara indefinição. Medida original 01/11: dez pessoas; em 19/12 restavam divergências motor/oráculo em 6/9/1 dias nas comps 10/11/12, com cobertura parcial. Isso não prova retorno do defeito. Zero voltas novas. `app/docs/BACKLOG.md:2337,2585`, `app/ponto/motor_calculo_v2.py:2102–2124,3562–3578`, `app/ponto/services/fechamento.py:1235–1258`, `app/ponto/calculador/noturno.py:57–67`, `app/ponto/tests/test_o280_bateria_da_lei.py:1802–1821`.

**6. V3-NOTURNO-RECORTE-LONGO.** Vivo. Plantão 24h, 00:00–00:00, prorrogação ligada, sem pausa: regra 1.440 min relógio; função atual 1.560. Acima de 26h retorna zero, limite também observado pelo pareador. Motor novo une as janelas; B14 específico, com pausa de 60 min, espera 1.380. Bateria O280 A7/A7b cobre fronteira de 26h. Medida 19/12: zero pares acima de 26h, cobertura parcial; duplicação de 24h [nao medido]. Aval de 06/11 liberava o item após medida, mas saiu da grade em 11/12. Uma volta proposta, confirmar `!` para retomar. `app/ponto/motor_calculo_v2.py:82–118`, `app/ponto/calculador/noturno.py:24–55`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:100`, `app/ponto/tests/test_o280_bateria_da_lei.py:2432–2446`, `app/docs/BACKLOG.md:1142,2337,2585`, `app/docs/PROMPTS.md:1921`.

**7. V3-P5-PRORROGACAO-POR-INTERVALO.** Pousado em 01/11, `16c27de8`, impacto medido zero. Turno 22:00–07:00, pausa 05:30–06:30, prorrogação: antes 540 min noturnos de relógio, regra e resultado atual 480. Novo motor também desconta a pausa dentro da janela. Bateria F7f/F7g cobre pausa atravessando 05:00; teste P5 específico exercita a parte menor que o todo. Zero voltas. `app/docs/RELATO-ARQUIVO.md:54915–54922`, `app/ponto/motor_calculo_v2.py:141–195`, `app/ponto/calculador/noturno.py:143–160`, `app/ponto/tests/test_o280_bateria_da_lei.py:1970–2015`, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:67–83`.

**8. V3-LAVRAR-ATRASO-CREDITO.** Vivo na testemunha lateral. 12x36 07:00–19:00, batidas 07:30–19:00, abono parcial sem período de 30 min. Regra zero atraso; mensal e DiaPago motor zero; DiaPago oráculo 30. Novo motor abate crédito, bateria B09. [nao medido] em produção. Fecha a entrada independente, mantendo o caso da troca O280. Corte de 29/12 proíbe alterar a lavra lateral neste bloco. Zero voltas independentes. `app/ponto/services/dia_pago.py:278–285,339–345`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235–248`, `app/ponto/calculador/pontualidade.py:150–151`, `app/ponto/tests/test_o280_bateria_da_lei.py:6881–6886`, `app/docs/CORTES.md:3931`.

**9. DEGRAU-HE-100-CADASTRO.** Aberto. Hoje, 150 min de HE ordinária dão 120 a 50% e 30 a 100%, nos dois motores. A convenção aplicável ainda precisa determinar o degrau cadastrado. Bateria 119/120/121 verifica a soma. Dano [nao medido]. L-006 exige cadastro com leitor e UI. Corte de 31/12 mantém 120 na O280 e reserva cadastro, tela e migration à linha própria. Duas voltas propostas, `!` motor e migration; cruzamento `calculador/periodo.py` e `regras.py`. `app/docs/LEIS.md:64`, `app/docs/BACKLOG.md:1056`, `app/docs/CORTES.md:4992`, `app/ponto/motor_calculo_v2.py:3905–3906`, `app/ponto/calculador/periodo.py:164–170,376–387`, `app/ponto/tests/test_o280_bateria_da_lei.py:4058–4081`.

**10. [nome]-NOTURNO-DIA-CIVIL.**
- (1) Emissor absorvido pela E1. A medida de 29/10 encontrou 1.342 perguntas D+1 até 26/10 e constatou cessação naquele levantamento. Hoje a abertura exige dia do turno julgado. Incidência posterior [nao verificado]. Bateria O280 específica [nao verificado]. Corte DIA-FECHA-PELO-CADASTRO de 29/12 congela a cobrança na virada até nova palavra. Zero voltas. `app/docs/RELATO-ARQUIVO.md:49104`, `app/docs/BACKLOG.md:2327`, `app/chamados/models.py:3449–3464,3532–3581`, `app/docs/CORTES.md:3688–3701`.
- (2) Batidas plantadas: 19, sendo 11 caudas legítimas e oito candidatas à conferência. Col960, 12x36 18:30–06:30, pergunta 38542, batida 116594 em folga. Dano em minutos [nao medido]; nenhum dos motores corrige a procedência da marca. Lista ao DP/admin pela porta de retratação existente. Zero voltas. `app/docs/BACKLOG.md:1236`, `app/docs/RELATO-ARQUIVO.md:49104`, `app/ponto/management/commands/vigia_plantio_overnight.py:19–99`, `app/ponto/urls.py:67`.

**11. O277.**
- (1) Intermitente já corrigido, pouso 18/11. Feriado nacional, 07:00–19:00: 720 min trabalhados, zero dobra. Novo motor também injeta calendário vazio. Bateria específica O280 para dobra intermitente [nao verificado]; teste próprio existente. Zero voltas. `app/docs/BACKLOG.md:2565`, `app/ponto/motor_calculo_v2.py:1087–1098,4071–4076`, `app/ponto/calculador/cadastro.py:82–85`, `app/ponto/tests/test_s6_intermitente_feriado.py:1–35`.
- (2) SDF continua aberto. Em SDF semanal, 07:00–11:00 de feriado, trabalho elegível sem suprimido: corte manda 240 trabalhados e zero dobra; pelo ramo atual de dobra, 240 HE100 (caso deduzido do código). O cadastro SDF pousado em 31/12 resolve a pausa, ainda sem leitor da dobra no motor velho ou novo. Bateria específica [nao verificado]. A medida antiga de 35,64 h/3 pessoas na comp 10 precisa ser refeita. O275 retida; corte de 20/11 manda registrar e construir somente com aval próprio, censo e após F5/CADEIA/FERIADO. Uma volta proposta, `!` motor/cadastro. **Autoriza liberar a fatia SDF da O277 depois de resolver a O275 e medir o universo, sim ou não?** `app/docs/CORTES.md:978`, `app/docs/BACKLOG.md:1780,1782,2980`, `app/ponto/motor_calculo_v2.py:3830–3853,4188–4189`, `app/ponto/calculador/cadastro.py:82–89`, `app/ponto/calculador/intrajornada.py:40–42`.
- (3) Leitores e cartão: F3 ainda registra dois leitores com literal 12x36. O cartão já lê os eventos da Folha, mas a promessa de dobra acompanha a autoridade incorreta para SDF. Mesma fatia, sem juiz novo nem ampliação do frozenset. `app/core/juizes.py:511–514`, `app/folha/export.py:500`, `app/core/regua_cct.py:506`, `app/relatorios/cartao_pela_celula.py:77–95`, `app/docs/BACKLOG.md:1782`.

**12. TETO-PAUSA-POR-DURACAO.** Pousado `d45c06645`, fechado 23/12. Comp 12: nove pessoas, 56 dias, 2.267→813 min; dois dias ao DP. Comp 11: lista revista de 14 pessoas. Caso 08:00–17:00, pausa por duração 60, marcas 08:20/12:00/12:30/16:40: 470 trabalhados, previsto líquido 480, teto 10, atraso/antecipada 5+5. Hoje os dois motores aplicam o teto. Bateria B14/B20. Corte inicial de 22/12 e emenda posterior regravaram a 11. Zero voltas novas. `app/docs/BACKLOG.md:2976`, `app/docs/CORTES.md:1247–1258,1524`, `app/ponto/motor_calculo_v2.py:1395–1429`, `app/ponto/calculador/pontualidade.py:140–148`, `app/ponto/tests/test_o280_bateria_da_lei.py:6912–6917`.

## Sondas de produção propostas, somente leitura

Repetir para `(mes,ano) in [(11,2026),(12,2026),(1,2027)]`. Contar pessoas distintas, pares `(colaborador_id,data)` distintos e soma dos minutos afetados. Janeiro será parcial. Ausências de resposta ficam em cobertura própria. Conferir o filtro causal em toda a competência e na anterior, conforme `CLAUDE.md:264–271`.

**Base comum:** `D(v)=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao=v)`. Chave `(colaborador_id,data)`. Para conta viva, iterar `universo_da_competencia(m,a)`; `i,f=janela_fechamento(m,a,c.empresa)`; `A=autoridade_do_periodo(c,i,f,competencia=(a,m))`; `R=A.resultado`; agrupar períodos por `R.dia_da_jornada[id(p)]`, dentro de `i,f`. `app/ponto/models.py:320–345`, `app/ponto/services/fechamento.py:511–572`, `app/ponto/janelas.py:66–69`, `app/ponto/services/espelho.py:997–1026,1057–1080`.

| Item | Consulta ou comparação pela função real |
|---|---|
| 1 | `he_acima_do_teto_por_dia(R.periodos,i,f,dia_da_jornada=R.dia_da_jornada,previsto_do_dia=...,declarado_do_dia=...)`, usando `minutos_previstos_do_dia` e `intervalo_declarado_do_dia` com `A.celulas`. Filtrar 12x36 em dobra pelo vínculo do dia; somar `he_min-teto_he`. Conferir diferenças menores pelo `dobra_sem_o_suprimido` sem arredondamento. `app/folha/porta_export.py:321–378,591–598` |
| 2–3 | `DecisaoHE.objects.vigentes().filter(colaborador=c,data__range=(i,f),origem='sistema',estado='nao')`. Comparar `A` normal e nova leitura retirando apenas essas datas do mapa `_he_decisoes` em memória, preservando revogadas e admin. Somar diferença pela função `dobra_da_folga_feriado(particionar_ft(...)[1],R.dia_da_jornada)` por dia. Falha transitória histórica da O214 [nao verificado]. `app/ponto/models.py:1354–1404`, `app/ponto/motor_calculo_v2.py:1655–1676`, `app/ponto/calculador/regras.py:418–482`, `app/ponto/services/dia_pago.py:126–144` |
| 4 | `LogAuditoria.objects.filter(acao='recalculo_barrado_guarda',descricao__startswith=f'{m:02d}/{a} ').values_list('valor_depois',flat=True)`. Contar chamadas e união de `colaboradores`; lista de cada registro limitada a 200. Origem específica na tela, dias e minutos [nao verificado]; a guarda atual contém somente 09/2026. `app/core/models.py:349–370`, `app/ponto/services/fechamento.py:39–54,70–74,1597–1609` |
| 5 | `D('motor').filter(horas_extras_100_feriado__gt=0,horas_noturnas__gt=0,horas_extras_100_noturna=0)`. Conferir dobra integral sem suprimido; minutos devidos `60*horas_noturnas/fator` conforme régua do dia. Demais casos pela dobra real. `app/ponto/models.py:331–345,379`, `app/core/regua_cct.py:470–495` |
| 6 | Nos pares fechados, comparar `minutos_noturnos(e,s,True)` com `minutos_noturnos_dos_intervalos(e,s,((e,s),),True)` quando a régua do dia tem prorrogação. Somar diferenças positivas; pares acima de 26h e turnos sem fechamento em separado. `app/ponto/motor_calculo_v2.py:82–118,141–195` |
| 7 | Nos mesmos pares, comparar `minutos_noturnos_dos_intervalos(e,s,p.intervalos_do_motor,True)` com a soma de `minutos_noturnos` dos intervalos recortados. Delta positivo mede a antiga perda de desconto. `app/ponto/motor_calculo_v2.py:121–195,255–257` |
| 8 | Cruzar `D('motor')` e `D('oraculo')` pela chave; filtrar `motor.detalhe.get('credito_parcial_min',0)>0` e atraso oráculo maior. Somar `60*(oraculo.horas_atraso-motor.horas_atraso)`, confrontando com o crédito. `app/ponto/models.py:320–340,383`, `app/ponto/services/dia_pago.py:278–285` |
| 9 | Por dia da base comum, somar `p.minutos_extra_50+p.minutos_extra_100-p.minutos_extra_100_feriado`, excluindo `p.folga_trabalhada`. Estratificar até/acima de 120, por régua e decisão `DecisaoHE`. Conta minutos expostos; diferença devida depende do cadastro futuro. `app/ponto/motor_calculo_v2.py:3620–3621,3905–3906`, `app/ponto/models.py:1357–1404` |
| 10 | `PerguntaDisputa.objects.filter(conversa=False,celula__trabalha=False,tipo_resposta='hora',data_evento__isnull=False)`; conferir turno anterior e dia julgado. `Batida.objects.filter(pergunta_origem__in=qs,pergunta_origem__validada_em__isnull=False,aprovada=True,retratada_em__isnull=True)`. Conferir com os dois leitores de `vigia_plantio_overnight`, agrupar por `competencia_do_fato`. Minutos de dano exigem julgamento das jornadas completas. `app/chamados/models.py:3037–3077`, `app/escala/models.py:1978–1997`, `app/ponto/models.py:27–46,68–72`, `app/ponto/services/fechamento.py:2015–2022` |
| 11 | `D('motor').filter(horas_extras_100_feriado__gt=0)`; cruzar `vinculo_do_dia` e `feriados_do_colab`, ciclo intermitente ou `ec.intervalo_pago_na_parcela_sdf_do_dia(d,celulas=A.celulas)`. Somar `60*horas_extras_100_feriado`. Conferir mês entregue por `ExportacaoDominio.objects.filter(mes=m,ano=a,invalidada_em__isnull=True)` e `agregar_export_dominio(conteudo.splitlines())`. TXT não contém dia; marca SDF histórica [nao verificado]. `app/escala/models.py:1511–1522`, `app/folha/models.py:106–127`, `app/folha/export.py:371–381` |
| 12 | Duas passadas da base comum, atual e com `_pausa_duracao_para_teto` retornando zero apenas em memória. Filtrar `p.pausa_duracao_teto_min>0`; comparar atraso após crédito parcial e saída antecipada por dia. Confrontar saldo com `D('motor')`. `app/ponto/motor_calculo_v2.py:1164–1218,1395–1429`, `app/ponto/services/fechamento.py:1280–1287` |

## Cruzamentos e parada

O280 tem as fatias 8 e 10 guardadas; a 9 não abriu. Os cruzamentos relevantes são `app/ponto/calculador/`, `app/ponto/services/fechamento.py`, `app/ponto/services/dia_pago.py` e a bateria O280. A lavra lateral e o motor pagador estão protegidos pelo corte de 29/12. `app/docs/CORTES.md:3931,4982–5006`, `app/docs/BACKLOG.md:1785`.

Nos demais grupos guardados citados pelo pedido, cruzamento direto adicional [nao verificado]. A troca de posto consta como pousada em 31/12. `app/docs/BACKLOG.md:897,2434,3126,3135`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| BO-TRI-R3-8 | FD6 | FATIA DE FERIADO-12X36-PASSADA-POR-DIA | Dobra excede teto; exige ! próprio | app/docs/BACKLOG.md:3001 |
| BO-TRI-R2-1 | Recusa vigente | FATIA DE FERIADO-L097-MOTOR | Sistema recusa feriado elegível indevidamente | app/ponto/motor_calculo_v2.py:1735 |
| BO-TRI-R2-2 | O214 | FATIA DE O214 | Mesma origem da perda de HE100 | app/ponto/portas/he.py:418 |
| BO-TRI-R4-3 | Resposta | FATIA DE O24 | Veto aparece como sucesso | app/ponto/views.py:1282 |
| V3-MOTOR-FERIADO | HE100 noturna | JA FAZ | Cura pousada | app/docs/BACKLOG.md:2337 |
| V3-NOTURNO | Recorte longo | ESPERA ! | Reabrir após medir duplicação | app/docs/BACKLOG.md:1142,2585 |
| V3-P5 | Intervalo | JA FAZ | Cura pousada, janela comum | app/docs/RELATO-ARQUIVO.md:54915 |
| V3-LAVRAR | Crédito | FECHAR | Pagador correto; caso reservado à O280 | app/docs/CORTES.md:3931 |
| DEGRAU-HE-100 | Cadastro | ESPERA ! | Cadastro e migration próprios | app/docs/CORTES.md:4992 |
| NOTURNO-DIA-CIVIL | 1. Emissão | JA FAZ | Emissor usa dia julgado | app/chamados/models.py:3449 |
| NOTURNO-DIA-CIVIL | 2. Batidas | LISTA AO DP | Conferência e retratação pela tela | app/docs/BACKLOG.md:1236 |
| O277 | 1. Intermitente | JA FAZ | Calendário vazio respeitado | app/docs/BACKLOG.md:2565 |
| O277 | 2. SDF | ESPERA PALAVRA | Depende do aval próprio da O275 | app/docs/CORTES.md:978 |
| O277 | 3. Leitores | FATIA DE O277 | Mesma autoridade de dobra e cartão | app/core/juizes.py:513 |
| TETO-PAUSA | Pontualidade | JA FAZ | Cura já pousada | app/docs/BACKLOG.md:2976 |

**Nenhum pedido de construtor abre nesta entrada.** As fatias de feriado devem seguir com suas donas, sem duplicar a cura da L097. As medidas pendentes e os tetos ainda não autorizados impedem uma abertura independente. `CLAUDE.md:255–283`.

## 01/01 08:47 · sessao 7fc5e2f73b37 · - · - · origem=Ronald (tmux)

- **FD6 — FATIA DE FERIADO-12X36-PASSADA-POR-DIA**, exige `!`. Permanece o erro de 120 contra 100 minutos. A bateria declara a falha esperada e mede o comportamento atual. `app/ponto/tests/test_o280_bateria_da_lei.py:6408–6434`, `app/ponto/motor_calculo_v2.py:3300–3304`, `app/docs/BACKLOG.md:3001`. Motor novo ainda sem resposta autônoma para HE de feriado, `app/ponto/calculador/noturno.py:57–66`.
- **L097/O214 — FATIA DE FERIADO-L097-MOTOR/O214**, exige `!`. Recusa automática vigente ainda bloqueia 240 minutos elegíveis, e a porta automática grava sem recalcular. O motor novo repete o predicado. `app/ponto/motor_calculo_v2.py:1669–1676,1735–1750`, `app/ponto/portas/he.py:418–421`, `app/ponto/calculador/dia_e_pares.py:90–92`, `app/ponto/calculador/pausa_janela.py:72–74`. A lei distingue recusa administrativa e revogação automática, `app/docs/RELATO.md:17779,17785`. Incidência atual [nao medido].
- **O277 intermitente — JA FAZ**, cura no ar desde 18/11. Feriado nacional 07–19 conserva 720 minutos trabalhados, zero dobra. `app/docs/BACKLOG.md:2565`, `app/ponto/tests/test_s6_intermitente_feriado.py:1–35`, `app/ponto/motor_calculo_v2.py:1087–1098,4071–4076`. Novo motor também injeta feriados vazios, `app/ponto/calculador/cadastro.py:82–85`.
- **O277 SDF — ESPERA PALAVRA**. O275 retida em pergunta de lei, `app/docs/BACKLOG.md:1780`, `app/docs/CORTES.md:978`. O cadastro SDF de 31/12 resolve intrajornada, ainda sem leitor para dobra, `app/docs/BACKLOG.md:2980`, `app/ponto/calculador/intrajornada.py:40–42`, `app/ponto/motor_calculo_v2.py:4188–4189`. Libera O277 após resolver O275, com cadastro e sonda, sim ou não?
- **Sondas:** encaminhadas ao agente principal com assinaturas, campos, janela de competência, agrupamento por colab-dia e comparação somente em memória. O TXT permite total por matrícula/rubrica, e `DiaPago` permite estratificação diária. `app/folha/export.py:371–380`, `app/ponto/models.py:323–338`. A causalidade histórica da recusa O214 e a marca SDF anterior ao cadastro permanecem [nao verificado].

O280, fatia 8, permanece guardada em 01/01, após esgotar suas voltas. `app/docs/RELATO.md:7,11–12`, `app/docs/CORTES.md:4983–5005`.

## 01/01 08:47 · sessao 7463583eaadc · - · - · origem=Ronald (tmux)

- **V3-MOTOR-FERIADO-HE100-NOTURNA — JA FAZ.** Cura de 07/11, `8ba232561`. Exemplo NPART 6x1, feriado, E21h/S00h, HE100 180 min, HE100 noturna 120 min, antes zero. Motor atual `motor_calculo_v2.py:2102-2124`, fechamento `:1235-1258`, bateria `test_o280_bateria_da_lei.py:1802-1821,1845-1932`. Motor novo calcula o subconjunto quando recebe cotas, deixando feriado sem cota pendente (calculador/noturno.py:57-67,147-160). Medida 19/12 de 6/9/1 dias divergentes entre motor e oráculo em 10/11/12, cobertura parcial de 167/120/35 erros, sem provar regressão da cura (BACKLOG.md:2585).
- **V3-NOTURNO-RECORTE-LONGO — ESPERA !.** Motor atual ainda soma 1560 min no par 00h–00h, regra 1440, com prorrogação. Acima de 26h retorna zero e o pareador deve deixar aberto (`motor_calculo_v2.py:82-118`, bateria `:2432-2446`). Motor novo une janelas e deduz pausas (`calculador/noturno.py:24-35,47-55`), B14 do `test_v3_noturno_dos_julgados.py:100` prova 1380 min com pausa de 60. Medida de 19/12 acima de 26h = zero, cobertura parcial, incidência da duplicação [nao verificado]. Aval histórico exige medir antes da cura (PROMPTS.md:1921-1922, BACKLOG.md:2337). Literal específico de espera em CORTES [nao verificado].
- **V3-P5-PRORROGACAO-POR-INTERVALO — JA FAZ.** Pouso `16c27de8` em 01/11, impacto zero (RELATO-ARQUIVO.md:54915-54922). Turno 22h–07h, pausa 05:30–06:30, prorrogação, hora60, antes 540 min, regra e atual 480 (`motor_calculo_v2.py:141-195,1100-1121`). Novo B01 de `test_v3_noturno_dos_julgados.py:86`, bateria O280 F4d `:4520-4536` e F7f/g `:1970-2015`.
- **V3-LAVRAR-ATRASO-CREDITO — FECHAR entrada independente, caso da O280.** Cadastro 12x36 07h–19h, batidas 07:30–19h, declaração paga sem período de 30 min. FM e motor lavrado zero, oráculo lateral 30 (`test_abono_parcial_abate_a_ponta.py:235-248`). Erro permanece em `dia_pago.py:278-285,339-345`, porém o motor novo desconta o crédito (`calculador/pontualidade.py:150-151`, bateria B09 `:6881-6886`). Incidência [nao medido], pagamento errado [nao verificado]. O280 tem corte proibindo modificar a lavra lateral antes da troca (CORTES.md:3931).

## 01/01 08:47 · sessao cae3e8c66e5b · - · - · origem=Ronald (tmux)

- **DEGRAU-HE-100-CADASTRO — ESPERA !.** Continua em fila própria. O motor atual e o novo repartem, por exemplo, 150 minutos ordinários de HE em 120 a 50% e 30 a 100%. A convenção permanece autorizada até existir cadastro próprio. A bateria confirma a soma, sem certificar o degrau. Impacto [nao medido]. Cruzamento com O280 em `calculador/periodo.py` e `regras.py`; cadastro requer tela e migration. `app/docs/BACKLOG.md:1056`, `app/docs/CORTES.md:4992`, `app/ponto/motor_calculo_v2.py:3905`, `app/ponto/calculador/periodo.py:376`, `app/ponto/tests/test_o280_bateria_da_lei.py:4058`.
- **NOTURNO-DIA-CIVIL — LISTA AO DP/admin.** Emissão absorvida pela E1. A medição de 29/10 encontrou 1.342 perguntas e confirmou cessação da classe. Das 19 batidas plantadas, 11 eram caudas legítimas e oito candidatas à conferência individual. Minutos [nao medido]. A pergunta datada atual passa pelo juiz do turno e pela célula correspondente. O corte de 29/12 congela a cobrança na virada até nova palavra. `app/docs/RELATO-ARQUIVO.md:49104`, `app/docs/BACKLOG.md:2327`, `app/chamados/models.py:3449`, `app/chamados/models.py:3532`, `app/docs/CORTES.md:3688`.
- **TETO-PAUSA-POR-DURACAO — JA FAZ.** Cura pousada em `d45c06645`. Comp 12, nove pessoas, 56 dias recalculados, 2.267→813 minutos. Dois dias encaminhados ao DP. A comp 11 teve 14 pessoas na lista revisada. Hoje ambos os motores descontam a duração elegível do previsto antes do teto. Bateria B14/B20 testa o caso de 08:00–17:00, pausa cadastrada de 60 min, batidas 08:20/12:00/12:30/16:40, 470 minutos reais, teto de dez minutos e desconto de 5+5. `app/docs/BACKLOG.md:2976`, `app/docs/CORTES.md:1247`, `app/ponto/motor_calculo_v2.py:1164`, `app/ponto/motor_calculo_v2.py:1420`, `app/ponto/calculador/pontualidade.py:140`, `app/ponto/tests/test_o280_bateria_da_lei.py:6912`.

Consultas de leitura e referências dos modelos encaminhadas ao agente principal. Nenhuma execução em produção.

## 01/01 08:39 · sessao 218532f031c2 · ENTRADA-LOTE19-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/portas/regen_exportada.py:318

**ENTRADA-LOTE19-0101 — 01/01/2027**

O `x_1_linhas.md` está ausente na cópia. Usei o anexo fornecido. A confirmação independente do hash e do estado em produção fica [nao verificado].

**Regra aplicada:** menos de 10 colaboradores, sem dinheiro errado exportado, segue para saída existente. Juiz em obra vira fatia da dona. Motor v2, escala, vínculo e gravado exportado exigem `!` — CLAUDE.md:193-196,255-283; app/docs/CORTES.md:1042,1205.

### Conferência das 11 linhas

**1. REVERSAO-ANTES-DA-TRAVA-FICA.** Vivo. Os dois comandos ainda escrevem a reversão antes da releitura sob trava, que pode abortar. app/chamados/management/commands/bug_par_103.py:103-113; app/chamados/management/commands/estoque_l130_instante_sem_texto.py:65-111.

- 17/11: nenhum órfão efetivamente contado [nao medido]. Sonda: cruzar os JSON de reversão com `LogAuditoria.objects.filter(modelo='PerguntaDisputa',acao__in=['bug_par_103_devolvida','l130_instante_sem_texto_devolvida'],objeto_id__in=pks,criado_em__gte=quando)`. Contar colaborador e `data_evento` pela PerguntaDisputa. Falta identificador inequívoco da execução. Teto zero. Corte literal de espera [nao verificado]. app/docs/BACKLOG.md:1073; app/core/models.py:349.

**2. PORTAO-DE-FATURAMENTO.** A retenção e o detalhamento leem `motivos_retencao_celula`. A porta `editar_dia` existe, mas usa os marcos do vínculo da data. A tela de feriado permite mudar trabalho/folga. app/folha/export.py:1574; app/folha/fora_da_folha.py:121; app/ponto/portas/celula.py:696; app/ponto/views.py:3741.

- 29/10: um colaborador, um dia. A pergunta de ordem foi respondida pela saída de ausência parcial, quando correspondente ao fato. O DP dispõe de edição do período. As duas obras associadas foram fechadas em 11/12. Teto zero; nova exceção de escala exigiria `!`. app/docs/RELATO-ARQUIVO.md:49100; app/docs/BACKLOG.md:838,1233,1722; app/ponto/views.py:2894; app/docs/CORTES.md:823,858.
- Sonda: `CelulaDia.objects.filter(data__range=(ini,fim),veredito='furo')`, cruzada com `motivos_retencao_celula(...,com_dias=True)` e `ausencia_cobre(colab,data,para='cobranca')`. A autorização real de turno precisa de confirmação administrativa [nao verificado]. app/folha/export.py:1427; app/ponto/turnos.py:2807.

**3. BO-INSS.** Pousada em 25/10. Os dois leitores usam `grade_da_celula`, que transporta `cobertura_parcial` da ata lavrada pelo cartório. Uma autoridade. app/ponto/management/commands/supra_juiz.py:126,188; app/ponto/management/commands/emitir_furo_retroativo.py:69,104; app/escala/services/leitor_celula.py:565-593; app/ponto/services/cartorio.py:808.

- 25/10: dois dos nove dias convergiram, seis sem causa medida. Resíduo atual [nao medido]. Sonda pelas mesmas chamadas de `classificar_dia`, em `CelulaDia` da competência com cobertura aprovada, comparando a ata e os códigos emitidos. Teto zero. app/docs/BACKLOG.md:1260; app/ponto/management/commands/supra_juiz.py:190.

**4. VEREDITO-VELHO-APOS-REGEN.** Fechada. A impressão inclui DNA e marcos. A lavra idempotente preserva a data do veredito. app/ponto/services/cartorio.py:518,1657-1685; app/ponto/portas/celula.py:1936-1956.

- 30/09: contador inicial de 109 células invalidado pela conferência posterior: 207 carimbos antigos, 168 com marcos iguais, 39 diferentes com impressão divergente. Sonda residual: `CelulaDia.objects.filter(data__lt=hoje,veredito_em__lt=F('regenerada_em'))`, cruzar geometria e impressão pela chamada real do cartório em DRY. Teto zero. app/docs/BACKLOG.md:1318; app/docs/RELATO-ARQUIVO.md:19733; app/ponto/management/commands/processar_cartorio.py:49.

**5. O238.**
- (1) O carimbo continua significando escrita. Os leitores de frescor fazem essa pergunta. As duas listas de exclusão do hash continuam iguais. O219 já pousou. 10/10: 123/125 carimbos, quatro competências, um falso negativo na 09. Consumidor atual que confunda carimbo com número [nao verificado]. Sonda: `FechamentoMensal.objects.filter(colaborador__empresa_id=emp,mes=m,ano=a)`, comparar `foto(emp,m,a)`, `hash_do_gravado(colab,m,a)` e carimbos entre duas leituras. Teto zero. app/ponto/services/fechamento.py:2118; app/folha/retrato_folha.py:1706; app/ponto/management/commands/carimbo_gravado.py:29,55; app/ponto/portas/regen_exportada.py:37,56; app/docs/BACKLOG.md:1388,1396.
- Corte PREVISTO-DOIS-INVALIDADORES-1812-2316 autorizou somente os dois invalidadores. Os casos de corrida e aprovação/reabertura ficaram registrados até caso real medido. app/docs/CORTES.md:1094.
- (2) Defeito vivo: a trilha `regen_em_exportada` declara FechamentoMensal e grava ID do colaborador. O ato irmão usa `mensal.pk`. 10/10: sete registros, sem dinheiro errado provado. Sonda: `LogAuditoria.objects.filter(acao='regen_em_exportada',modelo='FechamentoMensal')`; cruzar `objeto_id` e competência da descrição com `FechamentoMensal.objects.get(colaborador_id=...,mes=...,ano=...)`; contar PKs divergentes, pessoas e datas descritas. Teto zero pela entrada. app/ponto/portas/regen_exportada.py:179,318-329; app/docs/BACKLOG.md:1396.

**6. O108.** Os três reparos estão incorporados à autoridade comum. Admin, app e PDF chamam `espelho_do_colab`. app/ponto/views.py:165; app/api/views.py:1347; app/relatorios/pdf_espelho.py:240; app/ponto/services/espelho.py:1335.
- (1) Previsto: `previstas_do_periodo` alimenta `datas_previstas_trabalho`. app/ponto/services/espelho.py:1154,1202.
- (2) Vínculo: carrega vínculos do período, seleciona por data e apura por fatia. app/ponto/services/espelho.py:1140-1152,1257.
- (3) Ausências: usa efeitos, justificadas e suprimidos. app/ponto/services/espelho.py:1155-1157,1201,1220.
- 01/10: DIFF D, 340 colaboradores com furo alterado, 160 com abono, 862 comparados, zero alteração de dinheiro. De 570 vínculos examinados, 87 múltiplos e 10 ativos fora da janela. Teto zero nos três. A espera do antigo `!` não impede reconhecer a implementação presente. app/docs/BACKLOG.md:1442.

**7. PREVISTO-EM-DUAS-[nome].**
- Principal: ainda há dois caminhos. O teto consulta `minutos_previstos_do_dia`. O DiaPago recebe o previsto da grade, que prefere a ata. A grade calcula por marcos e, no intermitente, usa realizado. 01/10: col221, 660 contra 139 minutos. Causa atual [nao verificado]. app/ponto/motor_calculo_v2.py:1236,1497; app/escala/services/leitor_celula.py:535-558; app/ponto/services/dia_pago.py:386; app/escala/utils.py:1794,2257; app/docs/BACKLOG.md:1475.
- Sonda: `universo_da_competencia(m,a)` e `janela_fechamento`; confrontar `minutos_previstos_do_dia(c,d)`, `por_dia_da_grade(grade_da_celula(c,ini,fim))[1].get(d,0)` e `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo=DiaPago.TIPO_DIA,versao='motor',data=d)`. Separar SUPRIME, intermitentes, dias em curso e falta de lavra. Contar pessoas, dias e minutos divergentes. app/ponto/services/fechamento.py:511; app/ponto/services/dia_pago.py:386-420.
- Dona: O280, que consome o mesmo juiz em `app/ponto/calculador/alimentacao.py:642`. Teto proposto: uma leitura e uma volta de bateria, condicionada à medida. Próximo bloco depende da palavra do Ronald; alteração do v2 exige `!`. **Autoriza incluir o caso na próxima fatia da O280?** app/docs/CORTES.md:4982-5011; app/docs/LEIS.md:75.
- Irmão `somente_leitura`: já faz. `recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)` mede inclusive competência guardada sem escrita. Teto zero. app/ponto/services/fechamento.py:663-679,755-773.

**8. JANELA-DA-AUTORIDADE-PERDE-O-DIA-20.** Fechada. Espelho e fechamento usam a mesma janela ampliada somente para buscar batidas. 02/10: último dia aberto 92→13; total 420→330; delta financeiro zero. app/ponto/janelas.py:9-18; app/ponto/services/espelho.py:1107; app/ponto/services/fechamento.py:884; app/docs/BACKLOG.md:1490.
- Resíduo: a porta do export ainda passa `fim+1` e depois recorta os dias. Dano [nao medido]. Sonda: comparar `dias_fora_do_dia_pago(c,m,a,ini,fim)` com a autoridade chamada usando `fim` exato, confrontando `DiaPago` da competência pela função `pago_do_dia`. Teto zero até prova. app/folha/porta_export.py:26,77,102-127.

**9. O171.** Arquivada como feita em 18/12. A lavra de ata/veredito agora emite evento e solicita recálculo. 04/10: col369, três dias, +189 minutos na ata, mensal permaneceu 2310. Atual [nao verificado]. Sonda: `FechamentoMensal.objects.filter(mes=10,ano=2026)` comparado à leitura devida descrita no item 7. Teto zero; divergência entregue vai ao DP. app/ponto/portas/celula.py:1784-1803; app/ponto/services/fechamento.py:2394-2420; app/docs/BACKLOG.md:1645; app/docs/CORTES.md:1091.

**10. BUG-DIA-SEM-SAIDA.**
- (1) LIMBO protegido enquanto filho permanece no defeito. 22/10: 56 pais reparados, zero de 608 exportados. Saldo de 25 sem pai encaminhado à fila; F3 registra 24 sem pai na lista posteriormente, sem prova de identidade entre populações. app/chamados/services/limbo_folgas.py:215-249; app/docs/BACKLOG.md:1716,2102.
- (2) Calendário e oferta da porta leem o mesmo predicado de Resolver dia. 22/10: vigia pendente 381→573 na sombra. app/colaboradores/services/calendario.py:93-111,332-371; app/templates/colaboradores/partials/_calendario_grade.html:159; app/docs/BACKLOG.md:1716.
- (3) Três ausências aguardando decisão, 14 dias, em 22/10. Há balde próprio para o DP. Resíduo [nao medido]: `vigia_fio.censo_alcance(agora=agora,competencia=(m,a),limite=1000000)` cruzado com `dias_que_seguram(emp,m,a,hoje=hoje)`, retidos de 1–3 dias, motivos `espelho_furo`/`espelho_indefinida`. Teto zero. app/chamados/services/vigia_fio.py:252-270,524-705; app/docs/BACKLOG.md:1716.

**11. BUG-RETRATO-VELHO-NA-TELA.**
- (a) Feito: 22/10, 612 linhas e zero divergências. Escritor canônico segue consumindo a classificação da folha. app/folha/management/commands/lavrar_retrato_folha.py:156-191; app/folha/retrato_folha.py:1436; app/docs/BACKLOG.md:1717.
- (b) Feito: frescor é lido pela tela. Na gestão atual aparece na hora e no título. app/folha/views_gestao.py:321-341; app/templates/folha/_gestao_barra.html:6; app/folha/retrato_folha.py:1663.
- (c) Absorvido por RETRATO-POR-EVENTO, registrado no ar em 31/12. Corte de 30/12 reabriu a obra, substituindo a espera do 20/20. A emenda autorizou refazer somente linhas afetadas e deixou fatos sem registro para a manhã. Teto cumprido segundo o registro. app/docs/CORTES.md:4308-4325,4357,4557; app/docs/BACKLOG.md:2846; app/folha/management/commands/lavrar_retrato_folha.py:72-146.
- Sonda residual (a–c): `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a)`, comparar `linhas` por colaborador com `montar_linhas` no mesmo instante. Contar pessoas/datas divergentes, separando fatos registrados, conta por refazer e fatos sem registro. app/folha/retrato_folha.py:1436.
- (d) Os três feriados com defeito da quarta lâmpada têm cura no cartório. Os dois legítimos seguem ao DP, inclusive o complemento HJ-012-U2, col239. 22/10: três de cinco estruturais, dois legítimos. Sonda: `CelulaDia.objects.filter(data=date(2026,10,12))`, `dia_sem_trabalho(cel)` e `motivos_retencao_celula(...,com_dias=True)`. app/ponto/services/cartorio.py:1726-1740; app/chamados/juizes.py:529; app/folha/export.py:1492; app/docs/BACKLOG.md:1717.
- (e) O relato arquivado registra col255, um dia BATIDA, e col673, zero divergências. O anexo não confirma essa medição posterior [nao verificado]. Sonda: `InsumosDoDono(c,ini,fim,hoje,agora=agora).dono(data)` para os dias retidos. Teto zero. app/docs/RELATO-ARQUIVO.md:51293; app/ponto/management/commands/e6_oraculo.py:195-213.

### Cruzamentos

- O280/motor novo: O108, PREVISTO, O171, JANELA, O238(1), BO-INSS e VEREDITO compartilham arquivos de `app/ponto/services/` citados acima. O280 guardada: app/docs/BACKLOG.md:1785.
- A data da lista da Folha compartilha `app/folha/retrato_folha.py:1663` com BUG-RETRATO e o leitor de frescor de O238(1).
- Coincidência adicional com alterações guardadas de PILULA, gaveta de ausência, HAIKU, PIRAMIDE, atos de gestão e troca de posto [nao verificado]. Nenhuma construção independente proposta.

### Fecho

| BACKLOG | Item | Saída | Motivo | Referência |
|---|---|---|---|---|
| REVERSAO | único | FECHAR | Risco no código, órfão real não demonstrado | app/chamados/management/commands/estoque_l130_instante_sem_texto.py:65 |
| PORTAO | único | LISTA AO DP | Caso singular com saída administrativa registrada | app/docs/RELATO-ARQUIVO.md:49100 |
| BO-INSS | único | JA FAZ | Leitores transportam cobertura lavrada | app/escala/services/leitor_celula.py:569 |
| VEREDITO-VELHO | único | FECHAR | Diagnóstico inicial refutado | app/docs/BACKLOG.md:1318 |
| O238 | 1 | FECHAR | Contador morto, listas de exclusão coincidem | app/ponto/management/commands/carimbo_gravado.py:29 |
| O238 | 2 | FECHAR | Sete trilhas, sem dinheiro errado demonstrado | app/ponto/portas/regen_exportada.py:318 |
| O108 | 1 | JA FAZ | Previsto integra autoridade comum | app/ponto/services/espelho.py:1202 |
| O108 | 2 | JA FAZ | Vínculos do período alimentam fatias | app/ponto/services/espelho.py:1257 |
| O108 | 3 | JA FAZ | Efeitos das ausências incorporados | app/ponto/services/espelho.py:1155 |
| PREVISTO | principal | ESPERA PALAVRA | Caso da O280, próximo bloco aguarda aval | app/docs/CORTES.md:4982 |
| PREVISTO | guarda | JA FAZ | Leitura devida sem escrita | app/ponto/services/fechamento.py:755 |
| JANELA | principal | JA FAZ | Limites de busca compartilhados | app/ponto/janelas.py:9 |
| JANELA | resíduo | FECHAR | Dano atual não medido | app/folha/porta_export.py:77 |
| O171 | único | JA FAZ | Lavra dispara recálculo | app/ponto/portas/celula.py:1803 |
| BUG-DIA | 1 | JA FAZ | LIMBO preserva filhos no defeito | app/chamados/services/limbo_folgas.py:215 |
| BUG-DIA | 2 | JA FAZ | Oferta usa predicado comum | app/colaboradores/services/calendario.py:332 |
| BUG-DIA | 3 | LISTA AO DP | Ausências aguardam decisão | app/chamados/services/vigia_fio.py:252 |
| BUG-RETRATO | a–b | JA FAZ | Lavratura e frescor presentes | app/folha/views_gestao.py:321 |
| BUG-RETRATO | c | JA FAZ | Absorvido por RETRATO-POR-EVENTO | app/docs/BACKLOG.md:2846 |
| BUG-RETRATO | d | JA FAZ | Cartório lê juiz de dia sem trabalho | app/ponto/services/cartorio.py:1726 |
| BUG-RETRATO | complemento | LISTA AO DP | Cobrança legítima registrada | app/docs/BACKLOG.md:1717 |
| BUG-RETRATO | e | LISTA AO DP | Conferir divergência pelo dono real | app/docs/RELATO-ARQUIVO.md:51293 |

**Nenhuma obra independente abre.** O próximo passo é a sonda do PREVISTO, para a dona O280, respeitando o corte vigente. CLAUDE.md:262-283; app/docs/CORTES.md:4982-5011.

## 01/01 08:37 · sessao 05498e442a9c · - · - · origem=Ronald (tmux)

- **REVERSAO-ANTES-DA-TRAVA-FICA — FECHAR.** Defeito ainda possível. Os arquivos são gravados antes da trava e da releitura que pode abortar: `app/chamados/management/commands/bug_par_103.py:103`, `estoque_l130_instante_sem_texto.py:65,73,97`. Órfãos efetivamente produzidos [nao medido]. Sonda compara os JSON de reversão com `LogAuditoria.filter(modelo='PerguntaDisputa', acao__in=('bug_par_103_devolvida','l130_instante_sem_texto_devolvida'), objeto_id__in=pks, criado_em__gte=quando)` e conta colaborador/dia via `PerguntaDisputa`. Falta identificador da execução para correspondência inequívoca. Os testes `test_f1nova_b2_leitores.py:322,386` simulam aborto e conferem apenas o banco. O aval foi registrado como fila em `app/docs/RELATO-ARQUIVO.md:45071`. Corte literal [nao verificado].
- **BO-INSS — JA FAZ.** Grade escreve pelo juiz `app/ponto/turnos.py:2807`, `app/escala/utils.py:1295,1315,1357`. Cartório lavra em `app/ponto/services/cartorio.py:808`; leitor transporta a ata em `app/escala/services/leitor_celula.py:569`. Os dois comandos leem `grade_da_celula`, respectivamente `supra_juiz.py:126,188` e `emitir_furo_retroativo.py:69,104`. Fechada 25/10, 2 de 9 convergiram, resíduo de 6 sem causa medida, `app/docs/BACKLOG.md:1260`. Lei L-089, AKITA 2.
- **VEREDITO-VELHO-APOS-REGEN — FECHAR.** Em 30/09, 207 carimbos anteriores à regeneração, 168 marcos iguais, 39 marcos diferentes com impressão divergente, zero diferentes com impressão igual (`app/docs/RELATO-ARQUIVO.md:19733`). Impressão inclui DNA em `app/ponto/services/cartorio.py:518`, gate em `:1657,1682`. Lavra idempotente conserva relógio em `app/ponto/portas/celula.py:1939,1955`; carimbo de insumos em `:2043`. Cartório 06:27 (`app/config/crons.py:697`), todas células passadas (`app/ponto/management/commands/processar_cartorio.py:49`). Sonda usa `CelulaDia.filter(data__lt=hoje,veredito_em__lt=F('regenerada_em'))`, verifica geometria e julgamento pela chamada real em modo DRY. Fila existente `app/escala/services/regeneracao.py:158` usa `cobranca_orfa:141`. Lei L-020.
- **O238(1) — FECHAR.** Contador histórico 123/125 em 10/10, sem prova de consumidor que hoje confunda toque com mudança numérica. `invalidar_previsto` carimba expressamente, exclui competências guardadas, trancadas ou holerite (`app/ponto/services/fechamento.py:2118,2048`). Leitores de frescor usam hora de escrita (`app/folha/retrato_folha.py:1706`, `app/folha/management/commands/lavrar_retrato_folha.py:65`). `carimbo_gravado.py:29,55` e `regen_exportada.py:37,56` mantêm exclusões idênticas. `lavrar_dias_pagos.py:68` conserva carimbos para outra pergunta, integridade da escrita. CORTES:1094 limitou o `!` de 18/12 aos dois invalidadores; restante fica sem construtor até caso real medido.
- **O238(2) — FECHAR pela entrada.** Divergência continua em `app/ponto/portas/regen_exportada.py:318` (`FechamentoMensal` + `colaborador.pk`), enquanto ato irmão correto usa `mensal.pk` em `:179`. Sete linhas medidas em 10/10 (`app/docs/BACKLOG.md:1396`), sem dinheiro errado provado. Sonda `LogAuditoria.objects.filter(acao='regen_em_exportada',modelo='FechamentoMensal')`, cruzar `objeto_id` como colaborador e competência da descrição com `FechamentoMensal.objects.get(colaborador_id=...,mes=...,ano=...)`; contar divergência de PK, colabs e intervalo descrito. Teto zero voltas agora, retificação histórica exige `!`. Critério de entrada `CLAUDE.md:262-270`.

Nenhuma obra independente abre neste grupo.

## 01/01 08:37 · sessao 285177e2d571 · - · - · origem=Ronald (tmux)

- **O171 — JA FAZ.** Arquivada como feita em 18/12 (BACKLOG.md:1645). A lavra de ata ou veredito agora dispara recálculo pelo evento (ponto/portas/celula.py:1784-1803). Fechamento gravado pela mesma porta (ponto/services/fechamento.py:2394-2420). Teto zero.
- **BUG-DIA-SEM-SAIDA (1) e (2) — JA FAZ.** A guarda protege o LIMBO com filhos ainda no defeito (chamados/services/limbo_folgas.py:215-249), e a oferta de Resolver dia lê status lavrado (colaboradores/services/calendario.py:93-111,1067).
- **(3) — LISTA AO DP.** Ausências aguardando decisão têm balde próprio (chamados/services/vigia_fio.py:252-270). Resíduo atual [nao medido]. Sonda `censo_alcance(agora=agora, competencia=(mes,ano), limite=1000000)` (vigia_fio.py:524-705).
- **BUG-RETRATO (a), (b), (c) — JA FAZ.** Cura por evento no ar em 31/12 (BACKLOG.md:2846), escritor único (folha/management/commands/lavrar_retrato_folha.py:72-146). Folha exibe hora e aviso no título (templates/folha/_gestao_barra.html:6-7).
- **(d) — JA FAZ / LISTA AO DP.** Cartório lê o juiz de dia sem trabalho (ponto/services/cartorio.py:1726-1740); casos legítimos permanecem no DP. `espelho_cobrado` identifica retenção, não atribui dono estrutural (folha/export.py:1492-1500).
- **(e) — LISTA AO DP / FECHAR.** Registro histórico aponta col255 BATIDA e col673 sem divergência (RELATO-ARQUIVO.md:51293). Sonda atual pelo juiz `InsumosDoDono.dono(data)` (ponto/management/commands/e6_oraculo.py:195-213).

Nenhuma obra independente demonstrada nesses três itens.

## 01/01 08:36 · sessao b4ad13f54a8a · - · - · origem=Ronald (tmux)

- **O108 (1, 2 e 3) — JA FAZ.** Admin, aplicativo e PDF chamam `espelho_do_colab` (`app/ponto/views.py:165`, `app/api/views.py:1347`, `app/relatorios/pdf_espelho.py:240-243`). Previsto, vínculos do período, faltias e efeitos de ausências entram pela autoridade comum (`app/ponto/services/espelho.py:1140-1157,1201-1202,1257`). DIFF histórico em 01/10: 340 colaboradores com furo alterado, 160 com abono, 862 comparados. Zero alteração de dinheiro (`app/docs/BACKLOG.md:1442`). Teto zero.

- **PREVISTO-EM-DUAS-[nome] — FATIA DE O280.** Teto consulta o juiz em `app/ponto/motor_calculo_v2.py:1236-1243,1497-1511`; grade prefere a ata em `app/escala/services/leitor_celula.py:535-558`; `DiaPago` lê essa grade em `app/ponto/services/dia_pago.py:386-420`. O motor novo também consome o juiz (`app/ponto/calculador/alimentacao.py:642`). A grade calcula pelos marcos antes de observar batidas (`app/escala/utils.py:1794-1813`), salvo intermitente (`:2257-2259`). O histórico de 660 contra 139 em 01/10 é de uma pessoa (`app/docs/BACKLOG.md:1475`), a causa atual permanece [nao verificado]. Sonda enviada ao coordenador. Teto proposto de uma leitura e uma volta de bateria, condicionada à medida. Alterações no v2 aguardam `!` (`CLAUDE.md:123`, `app/docs/CORTES.md:5009`). Leis L-024, L-093, L-095.

- **PREVISTO, guarda somente leitura — JA FAZ.** `app/ponto/services/fechamento.py:755-773,801-815` consulta exportadas e registra trilha exclusivamente quando grava. A medida devida usa `recalcular_fechamento_mes(mes,ano,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)` (`:678-679`). Teto zero.

- **JANELA-DA-AUTORIDADE — JA FAZ.** Espelho e folha usam `limites_das_batidas_da_apuracao`, ±1 dia somente na busca (`app/ponto/services/espelho.py:1107`, `app/ponto/services/fechamento.py:884`, `app/ponto/janelas.py:9-18`). Histórico de 02/10, último dia aberto 92→13 colaboradores, total 420→330, dinheiro delta zero (`app/docs/BACKLOG.md:1490`). Residual da testemunha `app/folha/porta_export.py:77` ainda passa `fim+1`, mas restringe a comparação em `:115-117`. Dano residual [nao medido]. Sonda enviada ao coordenador. Nenhuma obra independente até dano provado.

## 01/01 08:25 · sessao 9a3f5832043d · ENTRADA-LOTE18-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; medir os resíduos e respeitar os cortes | onde: CLAUDE.md:255-283

Leitura da cópia concluída. Git, produção, logs e anexo x_3_feriado [nao verificado]. Os números abaixo são os históricos fornecidos.

**Regra de entrada.** Menos de 10 colaboradores, sem dinheiro errado exportado, leva à lista ou aviso. Só ESTRUTURA vira construção. Tocar motor, gravado exportado, escala ou vínculo exige `!`. Teto zero para entradas fechadas. `CLAUDE.md:193-196,255-283`, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:1205`.

## 1. Guarda da competência 09 — BACKLOG:2751

Continua aberta, parcialmente absorvida. O censo de 28/11 encontrou A=11, B=5, C=56 sítios. Afetados atuais [nao medido]. A guarda continua condicionada à entrega e sua saída exige DIFF, reversão e Pauta DP dos 64. `app/ponto/services/fechamento.py:35-49,1956-1968`.

| Sítios do censo original | Situação na cópia |
|---|---|
| A01–07 | Mensal, frota, DiaPago delegado, restauração, botão, evento e comando protegidos pelo mensal. `app/ponto/services/fechamento.py:575-590,782-815,1124-1150,1754,2323`; `app/ponto/management/commands/recalcular_fechamento.py:194-224`. |
| A08–11 | Veredito velho, corte B e reclassificação exigem sombra; reclassificação ganhou veto antes do cadastro. `app/ponto/management/commands/celula_veredito_velho.py:59-70`, `aplicar_09_corte_b.py:187-192`, `diff_reclassificar_partido.py:233-259`. |
| B01–05 | Regeneração formal, geração TXT, registrar, invalidar e regerar TXT são portas previstas. `CLAUDE.md:472-486`, `app/folha/models.py:182-231`. |
| C01–06 | Detector, estoque, ratificar, restaurar, manter e lavrar par-relâmpago. K6 impede lavra entregue; revisão consulta guarda humana. `app/ponto/services/par_relampago_na_lista.py:121,225-260,327-347`. |
| C07–10 | Apurar furo tem autorização específica histórica; retratar exportada ganhou guarda; lavrar dias delega. `app/ponto/services/dia_pago.py:519-529,669-750`. |
| C11–17 | Aplicar HE intra, folga sumida, desvio O68b, plano B, dois DIFFs de janela HE e aplicar janela total. Este último ainda grava cadastro antes do recálculo. `app/ponto/management/commands/aplicar_janela_he_total.py:108-146`, `app/ponto/services/diff_frota.py:70-97`. |
| C18–24 | DIFF passivo S84 e col900 fazem mutações em rollback; simulador e zerador limitados a ensaio; dois scripts históricos ausentes [nao verificado]; Pauta trava mensal para conferir hash. `app/ponto/services/diff_frota.py:70-97`, `app/folha/management/commands/simular_folha.py:111-124`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:205`. |
| C25–31 | Aprovar individual/lote, reabrir individual/lote/período gravam estado; invalidar previsto e fechamento ganharam guarda. `app/ponto/services/fechamento.py:1647-1701,1817-1838,2118-2177`. |
| C32–37 | Atualizar empresa/admin, salvar tipo/admin, excluir tipo e materializar passivo: cadastro ou fato por portas próprias. `app/colaboradores/services/estrutura.py:88-99`, `app/escala/services/cadastro_tipo.py:392-408,493-535`, `app/chamados/services/passivo_validado.py:443`. |
| C38–43 | Lavrar, mudar estado, pedir, travar linha, cunhar e concluir selo TXT são estados/projeções. `app/folha/porta_export.py:793,1048-1066,1105,1135-1146,1267-1280`. |
| C44–56 | HE pendente, furo sem canal, CXR, teto, foto folgas, fase 12x36, previsto cego, vigência impossível, esmeril, cadastro futuro, métricas, vínculo divergente e fase conflitante lavram projeções. Alcance atual individual [nao verificado]. `app/inteligencia/metricas.py:36-59`, `app/docs/BACKLOG.md:2751`. |

**Complemento do censo, ausente da contagem de novembro:**

- Folha: restauração exata do previsto protegida, lista de participantes TXT, trancar período, marcar/desfazer pagamento externo e lavrar retrato. `app/ponto/portas/regen_exportada.py:122-171`, `app/folha/models.py:233-244`, `app/ponto/services/fechamento.py:1785-1838`, `app/folha/services/competencia_paga.py:94-134`, `app/folha/management/commands/lavrar_retrato_folha.py:116,188`.
- Batida: registrar, anotar, retratar, restaurar, apagar, anexar foto, semear e apagar em ensaio. Fato de chão entra; mensal posterior consulta guarda. `app/ponto/registro_batida.py:171-249,337-509`.
- Célula, geração: regenerar vínculo/dia e reverter consultam K6 ou guarda humana. `gerar_celulas_periodo` ainda pode criar célula ausente ou preencher DNA passado. `app/ponto/portas/celula.py:279-287,1489-1590,1694-1723`.
- Célula, edição: editar dia, trocar plantão, permutar e desfazer permuta consultam as barreiras próprias. `app/ponto/portas/celula.py:746-774,950-977,1099-1111,1310-1335,1445-1469`.
- Célula, lavra e carimbo: lavrar veredito, salvar/emitir, emitir evento, baixar pedido, desfazer futura, carimbar, precedência, insumos em lote e gravar furos. Sem guarda direta nesses escritores. Inventário declarado em `app/ponto/portas/celula.py:81-96,1729-2130`.
- Total atualizado de todos os escritores alcançando a 09 [nao verificado]. Os 56 históricos não equivalem a 56 defeitos. `app/docs/BACKLOG.md:2751`.

**Saída:** ESPERA !. Uma volta proposta de leitura para medir caminhos efetivamente alcançados, colaboradores, dias e minutos. Cruza motor novo em `app/ponto/services/fechamento.py` e `dia_pago.py`. A parte de travas pertence ao MAPA-TRAVAS, cujo corte permite mapa, depois contrato, depois cura. `app/docs/CORTES.md:1189-1194,1230`. Pergunta: autoriza a cura dos escritores comprovadamente fora da guarda após a medida?

## 2. Demais entradas

- **FERIADO(a), BACKLOG:2284.** Reabrir PK antigo permanece e distingue-se do nascimento novo previsto no teste. Dano [nao medido]. Sonda: desfazimentos com volta=início e chave divergente. Cruza troca de posto em `app/colaboradores/services/vinculo.py:1303-1330`; dado de vínculo exige `!`. `app/colaboradores/tests/test_feriado_por_posto.py:677-683`.
- **FERIADO(b).** Vigência sem trilha ainda aceita log genérico por PK ou colaborador, por compatibilidade histórica. Há contador existente. Falsas absolvições [nao medido]; comparar último ato e vigência efetiva. `app/escala/services/vigencia_sem_trilha.py:12-57`, `app/config/crons.py:568-569`.
- **FERIADO(c).** Signal ainda lê relógio próprio. Impacto [nao medido]; medir atos atravessando meia-noite e células divergentes. Cruza vínculo e regeneração. `app/escala/signals.py:67,119`, `app/colaboradores/services/vinculo.py:241,330`, `app/docs/LEIS.md:152`.
- **Encerrar perguntas, BACKLOG:3464.** Continua manual e escreve dentro de atomic, sem a trava canônica. Uso/dano [nao medido]; sonda eventos `pergunta_encerrada_por_fato` contra fato final. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:67-77`, `app/chamados/models.py:3255-3282,4143-4152`.
- **Aplicação CCT, BACKLOG:1866.** Cálculo correto: CLT devolve piso legal antes de consultar aplicação, inclusive no motor. Medida de 19/10: uma linha às 10:54, zero às 18:12; autor e estado atual [nao verificado]. `app/core/regua_cct.py:420-439,511-550`, `app/core/tests/test_regua_pela_empresa.py:139-153`.
- **Aplicação CCT, cadastro.** A porta permite aquela combinação, mas a tela já explica o efeito e permite desativar. Contador específico não localizado [nao verificado]. Sonda mínima: aplicações ativas em empresas `regime_trabalhista != 'cct'`, esperado zero. Cabe na lista existente, dono CADASTRO. `app/core/services/aplicacao_convencao.py:101-152`, `app/templates/core/config/aplicacoes.html:39-49`, `app/docs/LEIS.md:124`.
- **Lote vaza, BACKLOG:1933.** Em 27/10, uma linha diária, col922, 21/09, 0 contra 7,86 horas, FM igual. Hoje há mapas por pessoa e motor por fatia; cura específica [nao verificado]. Sonda: lote versus solo pela função real, ordem invertida, mesmas entradas. Cabe na bateria O280; arquivo comum `app/ponto/services/fechamento.py:853-873,955-1016`.
- **Carimbo desmentido, BACKLOG:1840.** Em 19/10, 86/1420 perguntas, 41 colaboradores. Hoje seletor exclui veredito nulo/vazio, e rejulgamento desfaz carimbo sem lastro pelo C6. Absorção parcial. `app/chamados/reconciliador.py:799-859`, `app/chamados/services/fabrica_da_celula.py:190-211`, `relavra_via.py:171-266`.
- **Carimbo, dono.** Candidatas (i) rejulgamento e (ii) carimbo indevido: dono [nao medido]. Comparar `veredito_em` e `materializada_em` nas 86, confirmar pelo juiz. Já existe vigia por competência e lista ao admin para disputa fechada. `app/chamados/services/vigia_fio.py:752-775,805-867`, `app/docs/CORTES.md:831`.
- **COBPARC, BACKLOG:1011, dispensa.** Escritor compartilhado e testes de justificativa existem. `app/ponto/services/cartorio.py:857-895,1487,1631`, `app/ponto/tests/test_ausencia_ata_dispensa.py:179-183`.
- **COBPARC, sem_marcos.** Resíduo possível em dia totalmente justificado. [nao medido]; estratificar rótulo pelo calculador real. Cruza Pirâmide pelo portão de métrica. `app/inteligencia/calculadores.py:50-66,146-157`, `app/docs/BACKLOG.md:1012`.
- **COBPARC, denominador.** API lê último snapshot; ruptura histórica [nao medido]. Comparar numerador/denominador antes/depois de 02/11. `app/api/views_mensageria.py:613-642`.
- **COBPARC, calendário.** Absorvido pelo D4, pousado em 03/11. `app/colaboradores/services/calendario.py:655-657,927-929`, `app/docs/BACKLOG.md:1030`.
- **COBPARC, propositor.** Dispensa ainda entra na coleção de casadas. Uso/dano [nao medido]; medir `SEM_HORA_NA_ATA` em dispensadas. Instrumento de sombra. `app/ponto/propositor.py:34-54`, `app/config/crons.py:1594`.
- **COBPARC, janela HE.** Dispensa sem delta dá zero. Dano [nao medido]; comparar pendências reais em dias dispensados. `app/ponto/janela_he.py:269-294`.
- **COBPARC, retenção.** Diferença deliberada: ausência aberta segura cobrança; folha exige efeito aprovado. Diferença quantitativa [nao medido]. `app/chamados/juizes.py:564-585`, `app/ponto/turnos.py:2733-2742`.
- **Relógio, BACKLOG:1013.** Estacionada em 02/11, volta 4, censo 28→0 na raia guardada. Impacto [nao medido]. No HEAD ainda há relógio fora do ato. Cruza motor novo em `app/ponto/services/cartorio.py:103-108,387-405,459`. GRADE manda concluir provas, dono Code, destrava nada. Uma volta proposta somente de provas da cópia. `app/docs/GRADE-MESTRA.md:1819`, `app/docs/PROMPTS.md:1811`. Literal no CORTES [nao verificado].
- **D5, BACKLOG:1022.** Via nula ainda pode provocar lavra completa. Zero células na sombra 06–09, em 02/11. Cruza cartório do motor novo. `app/ponto/services/cartorio.py:1499-1504,1668-1671`, `app/ponto/portas/celula.py:1936-1958`.
- **O30-D, BACKLOG:2721.** Porta protege falha própria, mas rollback externo após retorno pode deixar anexo. Dinheiro zero, órfãos [nao medido]; sonda arquivos sem referência há mais de 24h, quantidade e bytes. `app/ponto/services/ausencia.py:492-518,737-778`.
- **O30-D, corte.** RESPOSTAS-2811-1335(5), 28/11: “sem varredor novo agora”. Prazo final [nao verificado]. Produtor indicado exclui mídia atualmente. `app/docs/RELATO.md:17841,17936`, `bin/retencao_disco.py:35-36,78`. Literal no CORTES [nao verificado]. Autoriza acrescentar somente a lista de anexos órfãos ao produtor existente?
- **Passivo(a), BACKLOG:3429.** Em 20/10, segunda corrida plantou uma batida e seis perguntas mudaram de classe. Hoje há reconferência sob trava, mas classificação antecede o plantio do grupo. Recorrência [nao medido]; comparar dois atos idênticos em ensaio. `app/chamados/services/passivo_validado.py:359-405,428-451,623-641`.
- **Passivo(b).** Em 20/10, 65 contadas contra 64 escritas, uma em colaborador de teste. Juiz atual reconhece batida vinculada no slot, mas contador ainda aceita retorno de materialização com reuso. Sonda: plantada versus PKs novos por ato. `app/chamados/juizes.py:834-849`, `app/chamados/services/materializacao.py:2328-2343`, `app/chamados/services/passivo_validado.py:627-644`. Frota afetada [nao medido].

Cruzamentos adicionais com HAIKU, gestão de campo, data da lista Folha e arquivos da moldura da gaveta [nao verificado]. O item O30 trata armazenamento, e o corte da gaveta restringe sua intervenção à interface. `app/docs/CORTES.md:5078`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2751 | Guarda 09 | ESPERA ! | Guarda vigente, alcance residual precisa de medida | `fechamento.py:39` |
| 2284 | a | FECHAR | Reabertura prevista, dano não medido | `vinculo.py:1303` |
| 2284 | b | FECHAR | Heurística histórica com contador existente | `vigencia_sem_trilha.py:43` |
| 2284 | c | FECHAR | Relógios distintos, impacto não medido | `signals.py:119` |
| 3464 | Trava | FECHAR | Comando manual, dano não provado | `encerrar_perguntas_com_fato.py:67` |
| 1866 | CCT | JA FAZ | Piso legal prevalece, cadastro corrigível pela tela | `regua_cct.py:421` |
| 1933 | Lote | FATIA DE O280 | Caso cabe na bateria do motor novo | `fechamento.py:1007` |
| 1840 | Carimbo | LISTA AO DP | Porta de correção existe, dono residual por medir | `vigia_fio.py:805` |
| 1011 | Dispensa | JA FAZ | Escritor compartilhado e teste existente | `cartorio.py:885` | [nao verificado]
| 1011 | Sem marcos | FECHAR | Dano não medido | `calculadores.py:146` |
| 1011 | Denominador | FECHAR | Ruptura histórica não medida | `views_mensageria.py:613` |
| 1011 | Calendário | JA FAZ | D4 absorveu o achado | `calendario.py:927` |
| 1011 | Propositor | FECHAR | Instrumento de sombra sem dano provado | `propositor.py:34` |
| 1011 | Janela HE | FECHAR | Impacto não medido | `janela_he.py:269` |
| 1011 | Retenção | JA FAZ | Finalidades têm efeitos distintos previstos | `juizes.py:564` |
| 1013 | Relógio | FATIA DE COBERTURA-PARCIAL-UM-JUIZ | Há cópia guardada com provas pendentes | `GRADE-MESTRA.md:1819` |
| 1022 | D5 | FECHAR | Zero células afetadas na medida histórica | `BACKLOG.md:1022` |
| 2721 | Anexo | ESPERA PALAVRA | Corte suspendeu novo varredor | `RELATO.md:17841` |
| 3429 | a | LISTA AO DP | Uma batida adicional, sem dinheiro errado demonstrado | `BACKLOG.md:3429` |
| 3429 | b | FECHAR | Um caso de teste, frota não medida | `BACKLOG.md:3429` | [nao verificado]

**Nenhuma obra independente abre neste lote.** Portanto, nenhum pedido de construtor novo. `CLAUDE.md:255-283`.

## 01/01 08:23 · sessao 411c80641d9f · - · - · origem=Ronald (tmux)

GUARDA-09-TODO-ESCRITOR permanece aberta com alcance alterado após novembro. O número histórico de 56 sítios C não representa impacto em colaboradores ou dinheiro. Impacto atual [nao medido]. Guarda vigente e condição de saída em `app/ponto/services/fechamento.py:35–45`.

- Mensal, restore, retrato e invalidação consultam a guarda. `fechamento.py:782–815,1124–1150,1754,2118–2135,2177`; `dia_pago.py:519–529`.
- Cadastro da janela HE ainda precede o recálculo. `aplicar_janela_he_total.py:116–146`.
- Gerador de células pode criar ausentes ou preencher DNA passado antes de a guarda atuar no mensal. `app/ponto/portas/celula.py:1694–1723`.
- O inventário completo dos verbos de célula está declarado em `app/ponto/portas/celula.py:81–96`; foram enviados ao responsável os caminhos específicos com e sem consulta.
- Os arquivos históricos `restore_badge_linha_09_10.py` e `relavrar_o120_col221_09.py` não existem na cópia pesquisada.
- O corte MAPA-TRAVAS manda apenas ler e elaborar contrato antes da cura, preservando a batida de chão. `app/docs/CORTES.md:1189–1194`. A L-113 permite recálculo fora da guarda e aviso ao DP. `app/docs/LEIS.md:161`.

**Saída proposta: ESPERA !**, uma volta de leitura para delimitar os efeitos comprovados da guarda. A parte referente à ordem de travas pertence ao MAPA-TRAVAS. Alterações em competência guardada dependem do Ronald. `app/docs/CORTES.md:1230,3384`.

## 01/01 08:22 · sessao f5881fd23054 · - · - · origem=Ronald (tmux)

- **COBPARC-ROTULO-FILA-V2** — registrada em `app/docs/BACKLOG.md:1011`.
  - **Escritor de dispensa e teste — JA FAZ.** `cartorio.py:857-895,1487,1631`, com teste nos dois ramos em `app/ponto/tests/test_ausencia_ata_dispensa.py:179-183`.
  - **Rótulo sem_marcos — FECHAR.** Ainda pode incluir trabalho justificado sem batidas. Sonda mínima pelos calculadores reais, estratificando `justificado`. [nao medido]. O portão da métrica já pertence à Pirâmide. `app/inteligencia/calculadores.py:50-66,146-157`, `app/escala/utils.py:1387-1392`, `app/docs/BACKLOG.md:1012`.
  - **Denominador histórico — FECHAR.** API consome somente fotografia mais recente. Ruptura histórica [nao medido]. Sonda mínima dos numeradores e denominadores antes/depois de 02/11. `app/api/views_mensageria.py:613-642`.
  - **Calendário — JA FAZ.** Juízo próprio removido e D4 consumido, E4 L1 pousada em 03/11. `app/colaboradores/services/calendario.py:655-657,927-929`, `app/docs/BACKLOG.md:1030`.
  - **Propositor — FECHAR.** Dispensa entra nas casadas e pode tornar dia não avaliável. Único chamador localizado é instrumento da sombra sem cron. Sonda mínima pelo `dia_degenerado` sobre dias dispensados. [nao medido]. `app/ponto/propositor.py:34-54`, `app/config/crons.py:1594`.
  - **Janela HE — FECHAR.** Dispensa sem delta resulta em zero. Sonda mínima comparando pendências reais nos dias dispensados. [nao medido]. `app/ponto/janela_he.py:269-294`.
  - **Retenção — JA FAZ.** Ausência aberta cala cobrança, enquanto folha exige efeito aprovado. Diferença quantitativa [nao medido]. `app/chamados/juizes.py:564-585`, `app/ponto/turnos.py:2733-2742`.
- **COBPARC-FILA-RELOGIO — FATIA DE COBERTURA-PARCIAL-UM-JUIZ.** Defeito subsiste fora do julgamento em `app/ponto/services/cartorio.py:103-108,387-405,459`, `app/ponto/services/cluster_espurio.py:156-171` e `app/chamados/services/disputa_emissao.py:1030-1056`. Na raia guardada, censo 28→0 sítios na volta 4, 02/11, mas impacto [nao medido]. A próxima ação registrada é concluir provas quando abrir vaga, dono Code. `app/docs/GRADE-MESTRA.md:1819`, `app/docs/RELATO-ARQUIVO.md:48579`. O aval de estacionamento consta em `app/docs/PROMPTS.md:1811`; literal correspondente no CORTES [nao verificado]. O padrão já existe, L-128 em `app/docs/LEIS.md:152`. Cruza `app/ponto/services/cartorio.py` com motor novo. Teto proposto de uma volta para provas da cópia guardada, sem novo código.
- **D5-VIA-NULA — FECHAR.** Defeito potencial continua em `app/ponto/services/cartorio.py:995-1010,1499-1504,1668-1671` e `app/ponto/portas/celula.py:1936-1958`. Zero células afetadas na sombra 06–09, medida de 02/11. `app/docs/BACKLOG.md:1022`. Competência entregue exige `!` para qualquer alteração do gravado. `CLAUDE.md:193-196`. Teto zero, sem caso produtivo comprovado.

_2840 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
