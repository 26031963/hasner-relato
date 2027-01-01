# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 20:45** · publicado em **01/01/2027 20:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 20:45 · sessao 57c6e62d016e · ENTRADA-LOTE63C-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/CORTES.md:4180

O anexo está no texto recebido. Na cópia, as 12 entradas do BACKLOG estão uma linha antes da numeração do anexo. O hash não pôde ser confirmado por Git [nao verificado].

**Critério:** abaixo de dez colaboradores, sem dinheiro errado exportado, cabe lista ou aviso. Juiz compartilhado vira fatia da dona. Teto de obra independente nesta leitura: zero. Alterações protegidas exigem `!`. CLAUDE.md:193,255-283.

**Sondas:** para cada empresa e competência 12/2026 e 01/2027, obtenha `i,f=janela_fechamento(mes,ano,empresa)`. Para qualquer conjunto `S` de pares `(colaborador_id,dia)`, conte `len({c for c,d in S}),len(S)`. Nenhuma consulta foi executada em produção. app/ponto/janelas.py:66.

### Leitura e decisão

- **2728(a–b).** Os dois comentários continuam incorretos. A execução está certa. Exemplo de teste: ausência parcial 02/12, 12h–13h, dispensa o marco das 12h, enquanto a batida S das 12h segue o juiz da borda. Sonda de alcance: `Ausencia.objects.filter(data__range=(i,f),status='aprovada')`, selecionar com `cobre_parte_do_dia(a)` e contar `(a.colaborador_id,a.data)`. Dano [nao medido]. app/escala/utils.py:1362-1382, app/chamados/juizes.py:517-545, app/docs/JUIZES.md:77, app/ponto/models.py:753, app/docs/CORTES.md:1013.
- **2729.** Ordem atual já usa `PerguntaDisputa.trava_na_ordem`. O sinal tem caminho defensivo separado. Exemplo de concorrência em 02/12 às 08h com duas operações e uma recusa [nao verificado]. Sonda `EventoCelula.objects.filter(data__range=(i,f),erro__icontains='deadlock').values_list('colaborador_id','data').distinct()` mede somente erros preservados. app/chamados/reconciliador.py:680,1852, app/chamados/models.py:3264, app/ponto/services/veredito_celula.py:185, app/ponto/signals.py:246, app/escala/models.py:2160.
- **2729 corte.** Registro de 24/11, ordem por dia, sem autorização para construir a porta única. MAPA-TRAVAS-ABRE-V2 de 20/12 libera leitura. Literal do aval original no CORTES [nao verificado]. **Ronald, autoriza construir a porta única de trava do reconciliador?** app/docs/PROMPTS.md:2891-2892, app/docs/CORTES.md:1192-1196.
- **2734.** Absorvida em 18/12 pela RAIZ. O par ainda compara `instancia_marco`. Duas pausas às 09h15 e 14h15 podem gerar identidade insuficiente [nao verificado]. Sonda `PerguntaDisputa.objects.filter(data_evento__range=(i,f),motivo__in=('intervalo_saida','intervalo_volta'),celula__dna__marcos__hii2__isnull=False)` e `par_do_intervalo(p.disputa,p)[2]` por motivo de impedimento. app/chamados/services/materializacao.py:143,198, app/chamados/services/declaracao_texto.py:54, app/chamados/models.py:3038, app/docs/LEIS.md:75, app/docs/BACKLOG.md:2733.
- **2735.** Rótulo corrigido em 30/11: distingue Encerrar e Encerrar e arquivar. Triagem antiga encerrada em 01/01 às 07h07, zero aberturas em oito dias, 50 contas na V2 que aceita batida sem foto. Validação em lote arquivada como feita em 18/12. app/docs/BACKLOG.md:2737,2743,2781, app/chamados/services/verbos.py:132, app/templates/ponto/triagem/apto.html:241, app/chamados/views_cobrar.py:447.
- **2735 sondas.** Rótulo: `ChamadoColaborador.objects.filter(status_local__in=['resolvido','fechado'],resolvido_em__date__range=(i,f))`, contar pelo `dia_do_fato`. Lote: `LogAuditoria.objects.filter(acao='validou_lote_tela',modelo='PerguntaDisputa',criado_em__date__range=(i,f))`, cruzar referências recusadas com as perguntas e respectivos dias. app/chamados/models.py:67,3051, app/chamados/views_cobrar.py:475, app/core/models.py:349.
- **2739.** A primeira sonda mediu universo. Exemplo hipotético: em 10/12 às 08h, um chamado tem transição tecnicamente possível, porém um furo ainda vivo veta a porta. Sonda sobre `ChamadoColaborador`, dia pelo `dia_do_fato(ch,fortes=True)`, comparar `pode_transicionar('resolvido',perfil=get_perfil(supervisor))` com `premissa_regularizada()` e `pode_agir_chamado`. Perfil real por `PostoSupervisor.objects.filter(posto=ch.colaborador.posto,ativo=True)`. [nao medido]. app/chamados/models.py:134,198,1358, app/chamados/utils.py:76, app/colaboradores/models.py:648.
- **2740.** Cura histórica feita: 18/481 fecháveis em 15/11, 18 encerradas às 09h41, zero dinheiro e recusa. C7 já governa `lavrar_sem_turno_aberto` e o explicador. Falta contador geral encontrado pela RAIZ. Sonda `D=DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__data_evento__range=(i,f)).distinct()`, contar dias das perguntas das disputas com `d.pode_fechar()`. Exemplo 02/12 17h, uma disputa fechável ainda aberta [nao verificado]. Juiz comum com PIRÂMIDE em app/core/juizes.py:303. app/chamados/reconciliador.py:411, app/chamados/models.py:2154, app/chamados/services/explicador.py:213, app/docs/BACKLOG.md:2739.
- **2741.** Fechada em 12/12 às 15h17, zero grupos e dois índices. Resta risco no plano D8: duas perguntas do mesmo fato, 02/12 08h, uma sem episódio, podem permanecer duas quando a regra exige uma. Caso real [nao verificado]. Sonda IDs de `grupos_de_colisao()`, filtrar `PerguntaDisputa.objects.filter(pk__in=ids,data_evento__range=(i,f),disputa__fechada_em__isnull=True)` e contar pares. app/chamados/services/fio.py:1948,2804, app/chamados/models.py:4469, app/docs/BACKLOG.md:2740.

**2743 — barreiras de chão.** Sonda-base `B=Batida.objects.filter(colaborador__empresa=empresa,timestamp__date__range=(i,f),retratada_em__isnull=True)`. A lei L-030 ainda declara as exceções de oposta e situação. app/ponto/models.py:27,72, app/docs/LEIS.md:78,173.

- **a. Oposta:** em 10/12, E 08h00 e S 08h00min30s fora do marco próprio, a segunda pode ser recusada. A lei manda receber a batida; falta decidir sua apuração. Sonda pares consecutivos de `B` de tipos diferentes, aplicando `_janela_oposto` e `_casa_marco_proprio`. Recusas [nao medido]. app/ponto/registro_batida.py:124-155.
- **b. Mesmo tipo:** E 08h00 e E 08h04 podem devolver ID anterior; janela de 5 minutos na API e 60 segundos no registro. Sonda pares consecutivos de `B` com mesmo tipo e diferença até 300 segundos, separando 60 segundos. Toque perdido [nao medido]. app/api/views_core.py:532-550, app/ponto/registro_batida.py:187, app/ponto/services/triagem_batida.py:681.
- **c. Selfie:** V2 já envia sem foto; antiga fechada por falta de uso. Sonda `B.filter(origem='app',canal='pwa',foto_batida__isnull=True).filter(Q(foto='')|Q(foto__isnull=True))`. Conta aceitas sem foto. app/templates/ponto/bater_ponto_v2.html:334,391, app/ponto/models.py:56,85,1077, app/docs/BACKLOG.md:2743.
- **d. Confirmação:** E às 08h e nova E às 12h de 10/12 pede confirmação na tela antiga. V2 usa API. A recusa fica na sessão; contagem histórica exata [nao medido]. app/ponto/views.py:337-351, app/templates/ponto/bater_ponto_v2.html:388.
- **e. Onboarding:** POST 10/12 08h sem onboarding pode redirecionar. Sonda de universo `B.filter(colaborador__onboarding_completo=False)`. Situação histórica e tentativas perdidas [nao medido]. app/ponto/views.py:264, app/core/middleware.py:268,307, app/colaboradores/models.py:371.
- **f. Login/refresh:** afastado em 10/12 08h pode receber 401, embora a porta de batida aceite afastado com aviso. Sonda `B.exclude(colaborador__situacao='ativo')` mede somente cadastro atual. Recusas [nao medido]. app/api/login_helpers.py:127,174, app/api/views_core.py:175,403, app/api/views.py:127, app/colaboradores/models.py:325.
- **g. Colisão:** já distingue HTTP 200 com `ignorada_intervalo`, preserva a fila e avisa que o toque não foi registrado. Contagem da fila local histórica [nao medido]. app/api/views_core.py:679, app/static/pwa.js:165, app/docs/BACKLOG.md:2838.
- **h. Coordenada incompleta:** exemplo 10/12 08h, posto com latitude −25 e longitude nula derruba `achar()` por `float(None)`. Sonda `Posto.objects.filter(latitude__isnull=False,longitude__isnull=True)` e `B.filter(colaborador__posto__latitude__isnull=False,colaborador__posto__longitude__isnull=True)`. Lista ao DP. app/ponto/services/vinculo_na_lista.py:49-68, app/colaboradores/models.py:265.
- **2743 dependências.** Arquivos comuns com livro dos toques e ESMERIL-V2: `app/api/views_core.py`, `app/api/views.py`, `app/ponto/views.py`. Apuração da MOTOR passou à DIA em 19/12. Corte histórico manda registrar; liberação própria [nao verificado]. Em a–f sem caso atual provado, fechar a entrada. app/docs/CORTES.md:1136,2066-2076, app/docs/BACKLOG.md:2742.

**2745 — mensagens.**

- **MSG-0.** Pousada 19/12 14h12. API e web usam a porta única. 579 chamados até 11/11, 339 com cobrança viva, 664 em 19/12. Sonda `Justificativa.objects.filter(data_turno__range=(i,f),status='pendente')`, selecionar quem tem `cobranca_da_justificativa(j.colaborador,j.data_turno)[0]` com `justificativa_relacionada_id!=j.pk`. app/ponto/services/justificativa.py:29-185, app/api/views.py:1981, app/ponto/views.py:1665, app/ponto/models.py:141, app/docs/BACKLOG.md:2744.
- **Itens 1–3.** Avisos, Chamados, saída de Justificar e Férias já feitos em 25/12 às 10h04 na PWA e Android 35. Corte posterior preserva Atestados, iPhone e versão 34. Sonda `consulta_do_app(col)['pendentes']` por `data_evento`, e férias `AgendamentoFerias.objects.filter(status__in=('agendado','em_gozo'),data_inicio__lte=f,data_fim__gte=i)`, contando cada dia coberto. app/chamados/views.py:665, app/api/painel_do_app.py:49, app/ferias/models.py:311, app/docs/CORTES.md:2046-2060, app/docs/BACKLOG.md:3075.
- **Item 4.** Abertura livre ainda pode criar chamado independente da cobrança. Exemplo hipotético 12/12 10h: uma cobrança viva e um novo chamado; deveria perguntar “E sobre isto?”. Sonda `ChamadoColaborador.objects.filter(modulo_origem__in=('chamados','app_colaborador'))`, dia pelo `dia_do_fato(c,fortes=True)`, selecionar cobrança existente pelo juiz acima. Impacto [nao medido]. Corte de 25/12 reserva isso para MSG-1; API compartilhada com ESMERIL e livro. app/chamados/services/abertura.py:19, app/api/views.py:2085, app/docs/CORTES.md:2056.
- **D3, duas fontes do dia.** Contagem pousou 19/12 às 23h48. A cascata ainda consulta contexto ou criação, enquanto o juiz prioriza célula. Exemplo hipotético: célula 11/12 e contexto 12/12 às 08h, justificativa de 12/12 pode selecionar o chamado errado. Sonda para cada justificativa do intervalo comparar `dia_do_fato(c)` dos chamados de `_cascata_do_turno(j.colaborador_id,j.data_turno)` com `j.data_turno`. app/ponto/services/justificativa.py:235, app/chamados/juizes.py:92. [nao medido].
- **Origem retida e envelope.** Pode tentar duas vezes a mesma origem, mas a retenção deduplica trilha e soma zero. Sonda `Justificativa.objects.filter(data_turno__range=(i,f),status='pendente',chamado_origem__modulo_origem='justificativa_colab').exclude(chamado_origem__status_local__in=VIVOS).values_list('colaborador_id','data_turno').distinct()`. Saldo informado: zero. app/ponto/services/justificativa.py:225-231, app/chamados/reconciliador.py:442-510, app/docs/BACKLOG.md:2744.
- **R1/R5/R7, selo e ponteiro.** Há cenários montados nos testes, mas correspondência dos três rótulos e selo vacuamente verde [nao verificado]. O ponteiro antigo do CORTES diverge do encerramento de origem de qualquer módulo. Sem dano medido, cabe aviso documental. app/ponto/tests/test_materializar_saida_caracterizacao.py:314,416, app/ponto/services/justificativa.py:189, app/docs/CORTES.md:1146.

**2748 — quatro problemas visuais.** Smoke de 22/12 às 23h34. Toast duplicado, rodapé fixo, número cortado e branco sob convite permanecem como saldo. Aparência compartilha as cascas e eventual CSS em `app/static`. Contagem histórica exata impossível pelos modelos lidos; `TokenAcessoWeb.objects.filter(usado_em__date__range=(i,f)).values_list('usuario__colaborador_id','usado_em__date').distinct()` mede exposição. app/templates/base.html:310,328,401, app/templates/base_app.html:92,146, app/templates/core/onboarding.html:70, app/core/models.py:403.

**Corte visual:** QUADRO-DAS-TELAS-3012-1506, registro em 30/12 até nova palavra. **Ronald, autoriza TELA-DO-COLAB-VISUAL, uma volta, com smoke nas duas cascas?** app/docs/CORTES.md:4180, app/docs/BACKLOG.md:2747,3039.

- **2749 agenda.** Beco permanece. Exemplo hipotético 12/12 10h, dois dias propostos: escrever “aceito” na conversa mantém dois em proposta; botão Sim executa o aceite. Casos informados #41823/#41824 em 28/11. Sonda `AgendaDia.objects.filter(data__range=(i,f),status='proposta',chamado_aceite__categoria='agenda_aceite',chamado_aceite__followups__autor_tipo='colaborador').values_list('colaborador_id','data').distinct()`. Candidatos apenas; intenção de aceite [nao medido]. Fatia MSG-1, com `!` se alterar escrita de escala. Registro de 28/11 até depois do fim de semana, literal no CORTES [nao verificado]. app/colaboradores/views.py:2692, app/chamados/views.py:1244, app/chamados/services/acoes_chamado.py:154, app/escala/services/agenda.py:39, app/escala/models.py:1696, app/docs/PROMPTS.md:3276.
- **2749 iOS.** Backend envia horário real; exibição “agora” atualmente [nao verificado]. Sonda de exposição: `FollowupChamado.objects.filter(autor_tipo='colaborador',criado_em__date__range=(i,f),chamado__colaborador__usuario__tokens_webview__plataforma='ios')`, contar por colaborador do chamado e dia local. Defeito de renderização [nao medido]. app/api/views.py:1139, app/chamados/models.py:1892, app/core/models.py:404.
- **2756 comentários, predicado e ContextVar.** Comentário antigo já deslocado. União de vigentes com recusas do sistema é deliberada pela L-097; projeção reinicia o contexto em `finally`. Sonda `DecisaoHE.objects.filter(data__range=(i,f),origem='sistema',estado='nao',revogada_em__isnull=False).values_list('colaborador_id','data').distinct()`. Mudança no motor exigiria `!`; O280 compartilha o juiz da recusa. app/ponto/motor_calculo_v2.py:1655-1739, app/ponto/models.py:1292-1325, app/docs/LEIS.md:117,920.
- **2756 lote.** RuntimeError após revogação permanece possível, assim como repetição ilimitada se a foto mudar. Exemplo hipotético 12/12 08h, um colaborador falha e impede concluir o lote. Sonda de leitura `apurar_lote(empresa,mes,ano,aplicar=False)` publica erros e dias; histórico de repetição [nao medido]. BO específico encerrado em 01/01. app/ponto/services/he_pendente_lavrado.py:175,186,211,225, app/ponto/services/fechamento.py:1589, app/docs/BACKLOG.md:1364.
- **2756 D+1.** Teste atual exige zero HE feriado para folga comum de D com pares 18h–22h e 03h–07h, vão de cinco horas. O `expectedFailure` restante é outro caso, K1. Medida de 19/12: 10/2026 12/42, 11/2026 5/6, 12/2026 14/35, comportamento deliberado. Sonda pela `autoridade_do_periodo` das pessoas, selecionar `periodos_ft` cujo dia atribuído precede a entrada de D+1 feriado, comparar rubrica em `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor',horas_extras_100_feriado__gt=0)`. app/ponto/tests/test_feriado_um_juiz_porta.py:387,1213,1253, app/ponto/services/espelho.py:1057, app/ponto/models.py:320, app/docs/BACKLOG.md:2755. Convergência do vão pertence à O280, app/docs/CORTES.md:3930.

### Fecho

| BACKLOG (anexo) | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2728 | a | FECHAR | Comentário incorreto, execução correta | app/escala/utils.py:1367 |
| 2728 | b | FECHAR | Nome documental desatualizado | app/chamados/juizes.py:523 |
| 2729 | Trava | ESPERA PALAVRA | Registro ainda sem autorização de construção | app/docs/CORTES.md:1192 |
| 2734 | F4 | FECHAR | Absorvida pela RAIZ | app/docs/BACKLOG.md:2733 |
| 2735 | Rótulo | JA FAZ | Verbos distintos | app/chamados/services/verbos.py:132 |
| 2735 | Offline | FECHAR | Tela antiga sem uso medido | app/docs/BACKLOG.md:2743 |
| 2735 | Lote | JA FAZ | Arquivada como feita | app/docs/BACKLOG.md:2781 |
| 2739 | Sonda | FECHAR | Resta leitura, sem defeito demonstrado | app/docs/BACKLOG.md:2738 |
| 2740 | Encerramento | JA FAZ | Estoque de 18 curado | app/docs/BACKLOG.md:2739 |
| 2740 | Contador | FATIA DE RAIZ-DA-DISPUTA | Mesmo juiz C7 | app/chamados/models.py:2154 |
| 2741 | Duplicatas | FECHAR | Zero grupos na medida de 12/12 | app/docs/BACKLOG.md:2740 |
| 2743 | a | FECHAR | Sem incidência atual medida | app/ponto/registro_batida.py:145 |
| 2743 | b | FECHAR | Sem toque legítimo perdido demonstrado | app/api/views_core.py:549 |
| 2743 | c | JA FAZ | V2 aceita sem selfie | app/templates/ponto/bater_ponto_v2.html:334 |
| 2743 | d | FECHAR | Caminho antigo sem uso medido | app/docs/BACKLOG.md:2743 |
| 2743 | e | FECHAR | Sem caso atual | app/core/middleware.py:268 |
| 2743 | f | FECHAR | Sem incidência atual medida | app/api/login_helpers.py:127 |
| 2743 | g | JA FAZ | Fila preserva colisão recusada | app/static/pwa.js:165 |
| 2743 | h | LISTA AO DP | Cadastro com coordenada incompleta | app/ponto/services/vinculo_na_lista.py:49 |
| 2745 | MSG-0/D3 | JA FAZ | Escritor único e contagem pousaram | app/docs/BACKLOG.md:2744 |
| 2745 | 1–3 | JA FAZ | Avisos pousou pelo corte posterior | app/docs/CORTES.md:2046 |
| 2745 | 4 | FATIA DE APP-MENSAGENS | Porta MSG-1 já é a dona | app/docs/CORTES.md:2056 |
| 2745 | Cascata | FECHAR | Divergência sem dano medido | app/ponto/services/justificativa.py:235 |
| 2745 | Retenção/envelope | FECHAR | Zero saldo informado | app/docs/BACKLOG.md:2744 |
| 2745 | R1/R5/R7 e selo | FECHAR | Falta prova de dano | app/docs/BACKLOG.md:2744 |
| 2745 | Ponteiro | FECHAR | Cabe aviso documental | app/docs/CORTES.md:1146 |
| 2748 | Aviso dobrado | ESPERA PALAVRA | Quadro das telas exige aval | app/docs/CORTES.md:4180 |
| 2748 | Rodapé | ESPERA PALAVRA | Mesmo corte | app/docs/CORTES.md:4180 |
| 2748 | Número | ESPERA PALAVRA | Mesmo corte | app/docs/CORTES.md:4180 |
| 2748 | Branco | ESPERA PALAVRA | Mesmo corte | app/docs/CORTES.md:4180 |
| 2749 | Aceite | FATIA DE APP-MENSAGENS | Beco na porta do colaborador | app/chamados/services/acoes_chamado.py:154 |
| 2749 | iOS | FECHAR | Servidor entrega horário correto | app/api/views.py:1139 |
| 2756 | Comentário | FECHAR | Aviso documental | app/ponto/motor_calculo_v2.py:1729 |
| 2756 | Predicado | JA FAZ | União exigida pela L-097 | app/docs/LEIS.md:117 |
| 2756 | ContextVar | FECHAR | Projeção deliberada e localizada | app/ponto/models.py:1298 |
| 2756 | Lote e repetição | FECHAR | Falha real atual sem prova | app/docs/BACKLOG.md:1364 |
| 2756 | D+1 | JA FAZ | Regra cobrada pelo teste atual | app/ponto/tests/test_feriado_um_juiz_porta.py:1253 |

**Nenhuma obra independente abre.** As três fatias aguardam as respectivas donas. Os itens visuais formam uma única obra de uma volta, mas esperam a palavra do Ronald. CLAUDE.md:273-283, app/docs/CORTES.md:4180.

## 01/01 20:43 · sessao 6ba54ced586c · - · - · origem=Ronald (tmux)

- **2745 MSG-0 — JA FAZ.** Escritor único em `app/ponto/services/justificativa.py:29-185`, chamado pelas portas `app/api/views.py:1981` e `app/ponto/views.py:1665`. Pousado em 19/12. Avisos 1–3 absorvidos em 25/12 (`app/docs/CORTES.md:2046-2063`, `app/docs/BACKLOG.md:3075`).
- **2745 item 4 — FATIA DE APP-MENSAGENS MSG-1.** O corte de 25/12 reservou a pergunta “E sobre isto?” para MSG-1 (`CORTES.md:2056`). As portas atuais de abertura livre não recebem dia estruturado (`app/chamados/services/abertura.py:19-58`, `app/api/views.py:2085-2145`). Impacto real [nao medido]. Arquivo comum com livro dos toques e ESMERIL-V2 `app/api/views.py`.
- **2745 saldos do opus — FECHAR.** Cascata ainda seleciona dia por contexto ou criação, enquanto o juiz começa pela célula (`justificativa.py:235-246`, `chamados/juizes.py:92-145`). Origem retida pode ser visitada duas vezes, mas a trilha deduplica e não soma encerramento (`justificativa.py:225-230`, `reconciliador.py:442-510`). R1/R5 estão nos cenários montados de `test_materializar_saida_caracterizacao.py:314,416`. R7 e selo vazio do laudo [nao verificado]. Ponteiro documental antigo em `CORTES.md:1146` diverge da regra de encerramento da origem de qualquer módulo (`justificativa.py:189-231`). Ausência de dano medido.
- **2748 quatro itens visuais — ESPERA PALAVRA.** Corte posterior `QUADRO-DAS-TELAS-3012-1506`, `CORTES.md:4180`, inclui explicitamente TELA-DO-COLAB-VISUAL, só registro até nova palavra. Rodapé ainda fixo (`base.html:401`, `base_app.html:146`), toast nas duas cascas (`base.html:328`, `base_app.html:92`), usuário (`base.html:310`), convite (`core/onboarding.html:70`). Incidência real por pessoa/dia [nao medido]; exige smoke. **Ronald, autoriza abrir TELA-DO-COLAB-VISUAL, uma volta, com smoke nas duas cascas?**
- **2749 agenda — FATIA DE APP-MENSAGENS.** O beco persiste: texto livre grava followup (`chamados/views.py:1244-1310`), enquanto os botões de detalhe chamam a transição verdadeira (`detalhe_local.html:164-179`, `acoes_chamado.py:154-194`, `escala/services/agenda.py:39-46`). Dois casos em 28/11; alcance atual [nao medido]. Corte de registro no `PROMPTS.md:3276`, literal em CORTES [nao verificado]. Alteração da escrita de agenda exige !.
- **2749 iOS — FECHAR.** Servidor fornece o horário gravado em `api/views.py:1139`, renderização nativa atual [nao verificado]. Nenhum campo comprova apresentação “agora”.

Sondas e respectivas referências encaminhadas ao coordenador. Nenhuma execução contra produção.

## 01/01 20:42 · sessao 7935beb3126f · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar REDs e mutantes | onde: app/templates/colaboradores/editar.html:263

**Troca aplicada integralmente.** Os 11 hashes dos arquivos resultantes coincidem com os do anexo. HEAD permanece na BASE. [nao verificado]

| Decisão | Implementação |
|---|---|
| T-1 | Cor do juiz no calendário e no Espelho. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206` |
| T-2 | Foco no nome do posto antes da abertura. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31` |
| T-3 | Preservação do botão durante a atualização. Mesmo arquivo, linhas 269–275. |
| T-4 | Dez aplicações de `escapejs`. Varredura dos templates encontrou 10 ocorrências cruas na BASE e zero na cópia, conforme o padrão de `app/colaboradores/tests/test_gaveta_da_ficha.py:115`. |
| T-5 | Retorno do foco também sem ficha aberta. `app/templates/core/_drawer_generico.html:108` |

**Teto conferido pelo numstat:** produto **25/25**, testes **39/100**. [nao verificado]

**Ressalvas**

- `app/templates/colaboradores/editar.html:263` passou de 238 para 247 colunas. Preservei a troca exata solicitada.
- Na Gestão de campo, a releitura ainda pode desconectar o elemento de origem. `app/templates/core/partials/_supervisores_script.html:279`. Comportamento no navegador [nao verificado].

**REDs e mutantes propostos**

- Cor — restaurar o laranja fixo, separadamente no calendário e no Espelho. Selo em `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:222`.
- Apóstrofo — retirar individualmente cada um dos dez `escapejs`. Selo em `app/colaboradores/tests/test_gaveta_da_ficha.py:105`.
- Foco — retirar a chamada de foco, restaurar a substituição integral da célula e retirar o fallback da gaveta, individualmente. Conferências no mesmo teste, linhas 94, 100 e 96, respectivamente. [nao verificado]

`git diff --check HEAD` passou. REDs, mutantes e suíte ficam para certificação pela sessão [nao verificado]. [nao verificado]

## 01/01 20:42 · sessao d4284399ba4e · - · - · origem=Ronald (tmux)

As três linhas do anexo correspondem a `app/docs/BACKLOG.md:2734`, `:2738` e `:2742` na cópia atual.

- **RAIA-2-BO-VISIVEL — FECHAR.** Rótulo corrigido; triagem antiga encerrada em 01/01, com zero aberturas em oito dias; validação em lote arquivada como feita. `BACKLOG.md:2737,2743,2781`.
- **SONDA3 — FECHAR entrada como obra.** Resta medir o supervisor real, distinguindo permissão, transição tecnicamente aceita e regularização efetiva. `chamados/models.py:134,198,1358`; `chamados/utils.py:76`.
- **BO-RESTO — FECHAR** os itens oposta, deduplicação, confirmação, onboarding e login como obras independentes, sem incidência real medida. A oposta exige decisão de lei se reaparecer, conforme `LEIS.md:78,173`.
- **Selfie e colisão HTTP 200 — JA FAZ.** V2 aceita selfie ausente e fila preserva recusa com aviso. `bater_ponto_v2.html:334,391,417`; `pwa.js:163`.
- **Coordenada incompleta — LISTA AO DP.** O `float(None)` permanece possível; consulta por latitude preenchida e longitude nula, com campos reais. `vinculo_na_lista.py:49,68`; `colaboradores/models.py:265`.

Consultas e limitações de medição foram encaminhadas ao agente principal. Não há obra nova fundamentada por essas três linhas.

## 01/01 20:41 · sessao 4f6707ed93a1 · - · - · origem=Ronald (tmux)

- 2728, a/b — FECHAR. Comentários incorretos, regra executada corretamente. `app/escala/utils.py:1362-1382`, `app/chamados/juizes.py:517-545`.
- 2729 — ESPERA PALAVRA. Corte vigente autoriza a ordem existente. O mapa posterior libera somente leitura. `app/docs/PROMPTS.md:2891-2892`, `app/docs/CORTES.md:1192-1196`.
- 2734 — FECHAR. Absorvida pela RAIZ-DA-DISPUTA em 18/12. A identificação de duas pausas ainda merece conferência pela dona. `app/docs/RELATO-ARQUIVO.md:61035`, `app/chamados/services/declaracao_texto.py:54-62`.
- 2740 — FATIA DE RAIZ-DA-DISPUTA. As 18 disputas foram encerradas em 15/11. Falta o contador geral de disputas abertas classificadas como fecháveis pelo C7. `app/docs/BACKLOG.md:2739`, `app/chamados/services/becos.py:26-35`.
- 2741 — FECHAR pelo saldo informado de zero grupos em 12/12. O código ainda preserva linhas sem episódio, portanto a cura integral da regra D8 permanece [nao verificado]. `app/docs/BACKLOG.md:2740`, `app/chamados/services/fio.py:1948-1989`.

Sondas e exemplos detalhados enviados ao agente principal. Nenhuma escrita ou execução de suíte. [nao verificado]

## 01/01 20:40 · sessao c8cac346340b · ENTRADA-LOTE62-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2705

O anexo `x_1_linhas.md` e os metadados Git não estão na cópia [nao verificado]. As 13 linhas correspondem às de `app/docs/BACKLOG.md`, com deslocamento de uma linha.

**Critério comum.** Nas sondas abaixo, `m,a` percorrem (12,2026) e (1,2027), por empresa `e`. `i,f=janela_competencia(e,m,a)`, `C=Colaborador.objects.filter(empresa=e)`. Para cada conjunto `R` de pares pessoa/dia, imprimir `len({c for c,d in R}),len(R)`. Nenhuma sonda foi executada. Resultados atuais [nao medido]. `app/folha/export.py:51-55`, `app/colaboradores/models.py:323`.

Os exemplos datados abaixo são casos sintéticos. Produção [nao verificado]. Teto de abertura é zero voltas para itens fechados, encaminhados ou aguardando palavra. Novas fatias precisam de teto próprio. `CLAUDE.md:255-283`. Alterações de escala, vínculo, motor, exportadas e migrations exigem os avais indicados em `CLAUDE.md:123,164-176,194-198`.

## Competência, grade e atos

**2698 — PERIODO-NA-COMPETENCIA.** Fechada em 18/12. A porta de exportação já pergunta pelo dia do juiz. Em 21/12 às 00:02, período de 60 min atribuído a 20/12, corte 21, dezembro recebe 60 e janeiro zero, corretamente. O antigo leitor foi substituído. Em 15/11 houve um leitor de soma identificado, sem número de pessoas e dias [nao medido]. Cruza O280 pelo calculador. `app/docs/BACKLOG.md:2697`, `app/folha/porta_export.py:101-125,321-356`, `app/docs/RELATO-ARQUIVO.md:55749`.

Sonda — para cada `c∈C`, `r=autoridade_do_periodo(c,i,f).resultado`; percorrer `periodos_do_resultado(r)` e selecionar períodos cujo pertencimento a `[i,f]` diverge entre `_dia_de(p,r.dia_da_jornada)`, entrada UTC e entrada local. Contar pessoas, dias do juiz e `sum(p.minutos_trabalhados)`. Conferir divergência efetiva com `dias_fora_do_dia_pago(c,m,a,i,f)`. `app/ponto/services/espelho.py:1057`, `app/ponto/calculador/nucleo.py:346`, `app/ponto/services/dia_pago.py:113`, `app/ponto/models.py:321-331`.

**2703 — POLITICA-DAS-LATERAIS.** Registro vigente. Grade tem dependências, portão e destrava; falta a coluna específica. Em exemplo de 01/01 às 09h, uma lateral sem cruzamento continua sem essa classificação explícita. Sonda de instrumento: interseção de `git diff --name-only main...<raia>` com arquivos das obras vivas. Pessoas/dias não se aplicam. Corte original literal no CORTES [nao verificado]; registro de 15/11 manda apenas registrar, e corte de 31/12 determina atualização pelo JSON. **Autoriza construir a classificação cruza espinha?** `app/docs/BACKLOG.md:2702`, `app/docs/GRADE-MESTRA.md:35,1842-1864`, `app/docs/CORTES.md:4977`.

**2706 D04 — ainda erra.** Em 15/12, validação às 08h, devolução às 08h30 e nova validação às 09h: o contador por pergunta dá 1, a regra manda 2. Painel e Equipe leem `validada_em`, enquanto os atos estão em `DecisaoPergunta`. Sem ocorrência atual medida nem dano financeiro demonstrado. Arquivo comum com obra guardada [nao verificado]. `app/docs/BACKLOG.md:2705`, `app/chamados/services/painel.py:289-314`, `app/chamados/services/verbos.py:253-283`.

Sonda D04 — comparar contadores por pergunta, ator e dia local de `DecisaoPergunta.objects.filter(ato='validacao',entrada_origem='ato',ato_em__date__range=(i,f),ato_por__isnull=False,pergunta__colaborador__empresa=e).exclude(ato_por__username='sistema')` e `PerguntaDisputa.objects.filter(colaborador__empresa=e,validada_em__date__range=(i,f),validada_por__isnull=False).exclude(validada_por__username='sistema')`. Contar pares pessoa/dia divergentes; estoque histórico separado. `app/chamados/models.py:3051-3077,4886-4889,4918-4933`.

**2706 D05 — parcial.** Em 15/12 às 10h, uma validação sem efeito mantém `aguarda_admin=True`, corretamente. Fases conservadas; campo aditivo de exigibilidade ausente. DIFF de 19/11: 17.608 pares iguais, 260 mantêm True. Sonda `P=PerguntaDisputa.objects.filter(colaborador__in=C,data_evento__range=(i,f)); J=exigencia_das_perguntas(P,t)`; selecionar `J[p.pk][0] in ('validada_sem_efeito','efeito_sem_lampada')`. Cruza livro e ESMERIL-V2 em `app/api/views.py`. `app/api/views.py:2521-2537`, `app/chamados/services/tarefa_do_dia.py:508-540`, `app/docs/CORTES.md:930`, `app/docs/LEIS.md:150`, `app/docs/RELATO-ARQUIVO.md:44788`.

**2707 — PAR-RELAMPAGO.** Pós-registro pousado 26/11: cron sem `--retratar`, administrador decide e exportadas vão à Pauta DP. Medidas de 24–26/11: 24 pares; estoque 71, sendo 20 abertas e 51 exportadas; DIFF 11 zero. Sonda `R={(s['colab_id'],s['dia']) for s in pendentes(agora=t) if s['competencia']==[m,a]}`, estratificada por `encaminhamento`. `app/docs/BACKLOG.md:2706`, `app/config/crons.py:682`, `app/ponto/services/par_relampago_na_lista.py:225-259,369-405,543-556`, `app/inteligencia/models.py:81-100`.

Pré-registro ainda erra: 15/12 às 10h E e 10h00min20s S, fora de marco próprio, retorna `ignorada_intervalo`, uma batida; pela regra são dois fatos. Tentativa recusada não deixa a segunda `Batida`; consulta exata do dano histórico indisponível [nao verificado]. Sonda mínima é contar retornos por pessoa/dia. Dona DIA-CHAO-S148-APP, cruzando livro e ESMERIL-V2 em `app/api/views.py:679-708`, `app/api/views_core.py:662-691`. Corte AEJ de 31/12 proíbe construção até nova palavra. **Autoriza abrir a fatia do toque colado?** `app/ponto/registro_batida.py:220-229`, `app/docs/BACKLOG.md:1961`, `app/docs/CORTES.md:4961-4969`, `CLAUDE.md:124-125`.

## Pais e E3

**2708 — O168.** Pousada 13/11. Em 15/12 às 10h, uma resposta sem veredito retém o pai; uma validada com efeito libera. Disputa e regularização seguem seus próprios caminhos. Sonda `P=PerguntaDisputa.objects.filter(data_evento__range=(i,f),colaborador__in=C).filter(Q(disputa__chamado__categoria='disputa_supervisao')|Q(chamado_destino__categoria='disputa_supervisao'))`; recolher `(p.colaborador_id,p.data_evento)` de `DisputaSupervisao.sem_veredito_entre(P,ignorar_tranca=True,agora=t)`. Mede guardados, erros históricos [nao medido]. Juiz comum PIRAMIDE, `app/core/juizes.py:319-320`. `app/chamados/models.py:696-773,2099-2164`, `app/ponto/supra_juiz.py:754-789`, `app/docs/CORTES.md:879-880`.

**2709 — E3 SQL.** Fechada 18/12. Em 15/12 às 10h, uma pergunta carimbada com texto só de espaços Unicode é reconhecida como sem texto nas duas faces. Histórico de 12/11, 8.622 carimbos sem texto. Sonda `P=PerguntaDisputa.objects.filter(colaborador__in=C,data_evento__range=(i,f)); S=set(P.filter(q_respondida_sem_texto()).values_list('pk',flat=True))`; contar pares de `p` onde `(p.pk in S)!=respondida_sem_texto(p)`. `app/docs/BACKLOG.md:2708`, `app/docs/RELATO-ARQUIVO.md:46428`, `app/chamados/juizes.py:1754-1826`, `app/chamados/tests/test_e3_forma_sql_do_juiz.py:89-148`, `app/docs/LEIS.md:153`.

**2710 — E3 C17.** Absorvida pela R2, fechada 24/12. Em 15/12 às 10h, uma resposta devida pelo colaborador junto de uma validação exigível dá fio colab. É a precedência em vigor. Medida antiga: 120/120 dias classificados como admin pela candidata rejeitada. Corte posterior estabelece L-129. Cruza PIRAMIDE pelo juiz e vigia do livro pelo leitor. `app/docs/CORTES.md:891,896`, `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:848-872`, `app/folha/fora_da_folha.py:75-95`, `app/docs/BACKLOG.md:780`.

Sonda 2710/2711 — carregar `L=carga_da_tarefa(C,i,f,t)` e `K={(x.colaborador_id,x.data):x.pk for x in CelulaDia.objects.filter(colaborador__in=C,data__range=(i,f))}`; `A=alimentar_portas(K.values(),colabs=C,agora=t)`. Por pessoa/dia, `T=tarefa_do_dia(c,d,t,carga=L)`, `P=porta_da_tarefa(T)`, `V=porta_alcancavel_do_dia(K.get((c.pk,d)),alimentacao=A)` se houver célula. R10: pendência de resposta do colab em `T['instancias']` e `L._pendentes_app`, com fio diferente de colab. R11: `projecoes(V)!=projecoes(P)`. Usar a guarda SELECT e `tranca_em_lote` do instrumento. `app/chamados/management/commands/diff_e3_sombra.py:30-75,101-166`, `app/escala/models.py:1978-1982`, `app/chamados/services/tarefa_do_dia.py:700-714`.

**2711 A1/A2/A3 — E3 impacto.** Absorvida. Em 13/11: A1 2.387 pares, 351 diferenças; A2 fio morto 294→373, exceções 49.257→58.883; A3 pico 440→1.233 MB. Em 14/11 às 21h23, 728 pessoas, 3.307 pessoa-dias, 682 mudanças, sete TXT iguais. R3 pousada 16/11. R11 acima mede alcance atual; memória e causalidade atuais [nao medido]. `app/docs/RELATO-ARQUIVO.md:46338,46329,46305,46284,45980`, `app/docs/BACKLOG.md:789,2710`.

**2711 B/C — contratos.** B curada: em 15/12 às 10h, uma falta de foto com episódio conhecido passa a entregar a batida à pergunta. Histórico 135: 15 certas, 44 só contexto, 76 sem batida. Sonda `PerguntaDisputa.objects.filter(colaborador__in=C,data_evento__range=(i,f),motivo='foto_ausente',batida_origem__isnull=True).values_list('colaborador_id','data_evento')`. C censo concluído 13/11, 17 desencontros escala, 23 chamados, pelo menos 15 ponto. Novas classes só mediante corte. **Autoriza abrir um desencontro comprovado e medido desse censo?** `app/docs/BACKLOG.md:2912-2913`, `app/chamados/models.py:4439-4454`, `app/docs/PROMPTS.md:2241`.

## Atestados e ausências

**2722 — PROGRAMA O30.** Arquivada por absorção em 18/12. Registro sem construção, fases individuais; lançamento expresso pelo Ronald. O corte QUADRO-DAS-TELAS de 30/12 guarda AUSENCIAS-UI até outra palavra, incluindo a parte visual de anexos. **Autoriza lançar PROGRAMA-ATESTADOS-O30?** Texto literal do aval de novembro no CORTES [nao verificado]. `app/docs/BACKLOG.md:2721`, `app/docs/PROMPTS.md:2890`, `app/docs/CORTES.md:713,4180`.

**2723 — F3 lote.** LOTE-MINIMA pousada 26/11. Já entrega CSV, ZIP, prévia, empresa, competência, período e faltantes. PDF com foto, busca universal, colaborador e tipo ainda ausentes. Em 05/01 às 09h, filtro de uma pessoa entre duas continua retornando duas; esperado uma. Teto novo [nao verificado]; 11 voltas históricas. **Autoriza abrir AUSENCIAS-UI com o saldo do lote?** `app/docs/BACKLOG.md:2479,2722`, `app/relatorios/views.py:350-399`, `app/docs/CORTES.md:4180`.

Sonda comum F3 — `R=linhas(C,i,f,tipos=sorted(CAT.TIPOS_MEDICOS),status=['aprovada']); B=Ausencia.objects.filter(colaborador__in=C,tipo__in=CAT.TIPOS_MEDICOS,status='aprovada',documento_referencia__isnull=True).filter(_q_cobertura(i,f))`. Para cada ausência `x`, contar pares pessoa/dia expandindo de `max(i,x.data)` até `min(f,x.data_fim or (f if x.tipo in Ausencia.TIPOS_EM_ABERTO else x.data))`. `app/ponto/services/atestados_lote.py:46-83`, `app/ponto/turnos.py:3027-3051`, `app/ponto/models.py:699,754-824`.

**2723 — bordas.** Afastamento médico de tipo aberto iniciado em 20/12 às 08h, sem fim, corte 21: relatório 01 mostra zero registros, juiz cobre 31 dias de 21/12 a 20/01. Comp11, medida 26/11: 11 registros e um documento omitidos na comparação. Sonda `B.exclude(pk__in=[x['ausencia'].pk for x in R])`, expandida pela regra acima. Data invertida também não é recusada; em 22/12 o mês implícito pode selecionar comp12 em lugar de 01. Pedidos afetados [nao medido]. `app/ponto/services/atestados_lote.py:40-57`, `app/relatorios/views.py:342-381`, `app/docs/RELATO-ARQUIVO.md:56092-56107`, `app/ponto/janelas.py:72`.

**2723 — dados, documentos e HEIC.** Seis campos `atestado_*` inexistem na cópia; exigem schema e `!`. Uma filha legada com documento e raiz sem documento aparece com zero anexos no lote, esperado um. Sonda `B.filter(Q(documento__isnull=True)|Q(documento='')).filter(Exists(Ausencia.objects.filter(documento_referencia_id=OuterRef('pk')).exclude(documento__isnull=True).exclude(documento='')))`. HEIC detectado pelo conteúdo e disponível para abrir; conversão [nao verificado]. Quatro casos até 13/11. Sonda linhas de `R` com `tipo_doc='heic'`, ou documento cujo `storage.exists(documento.name)` é falso. Cruza aparência em `app/templates/ponto/partials/painel_ausencia.html:112,246-255`. `app/ponto/models.py:670-829`, `app/ponto/services/dia_decidido.py:657-684`, `app/ponto/services/ausencia.py:893-925`, `app/docs/BACKLOG.md:3555`.

**2723 — D, C parcial e alcance.** D órfão de disco espera palavra desde 01/01 às 08h27. Sonda mínima é diferença entre arquivos de `ausencias/documentos` e `Ausencia.documento`; órfão não identifica pessoa/dia. **Autoriza incluir o produtor de órfãos no retencao_disco?** C parcial permanece sem prova atual de dano. Alcance potencial: para cada usuário com as três permissões da porta, `B.exclude(colaborador__in=get_colaboradores_visiveis(u))`; acesso efetivo [nao medido]. Dona ESCOPO-POR-BASE, cruza ESMERIL e livro em `app/ponto/views.py:2148-2173`. `app/docs/BACKLOG.md:2723`, `app/docs/PROMPTS.md:3103`, `bin/retencao_disco.py:35`, `app/docs/CORTES.md:3796,3799,3982`.

**2725 — LOST-UPDATE.** Pousada 14/12 às 23h17. Em 05/01 às 08h, rejeição seguida de aprovação por instância velha às 08h01 é recusada. Edição de 60→120 min, rederivação e descrição de rejeição preservam o estado relido. A cura usa trava e campos explícitos. Sonda candidata: `LogAuditoria.objects.filter(modelo='Ausencia',objeto_id__in=B.values('pk')).values('objeto_id').annotate(n=Count('id')).filter(n__gte=2)`, cruzando com `B`; concorrência histórica [nao verificado]. `app/docs/BACKLOG.md:2724`, `app/ponto/services/ausencia.py:131-145,796-843,1159-1207,1263-1307,2033-2049`, `app/core/models.py:349-374`.

## Atomicidade

**2726 — NO-MAIN.** Pousada 13/12 às 04h02. Das 16 violações registradas em 27/11, o selo chegou a zero, conforme registro do pouso. Travamentos dentro de transação em `app/chamados/models.py:3313-3363`, `app/ferias/services.py:483-499,645-650`, `app/folha/export.py:672-675`, `app/folha/porta_export.py:1140-1141`, `app/ponto/services/ausencia.py:1768-1779`. `app/docs/BACKLOG.md:2725`, `app/docs/RELATO.md:10560`.

**2727 — guardas residuais.** Férias e par-relâmpago têm auxiliares capazes de devolver linhas após liberar sua própria trava quando chamados diretamente em autocommit. Exemplo 15/12 às 08h, uma linha devolvida, contrato de trava externa exigiria recusa. Chamadores normais examinados possuem transação. Justificativa delega à catraca com guarda; fechamento mantém atomic externo; feriado possui segmentos transacionais deliberados. Dano atual [nao medido]. Feriado cruza dado de vínculo, portanto `!` se alterado. `app/ferias/services.py:483-499,645-650,668-669`, `app/ponto/services/par_relampago_na_lista.py:176-192,224-242`, `app/ponto/services/justificativa.py:327`, `app/ponto/services/fechamento.py:1122-1123,1210-1211`, `app/colaboradores/services/feriado_do_posto.py:298-376`.

Sondas de exposição 2726/2727 — férias: `AgendamentoFerias.objects.filter(periodo_aquisitivo__colaborador__in=C,data_inicio__lte=f,data_fim__gte=i)` expandindo dias; justificativa: `Justificativa.objects.filter(colaborador__in=C,data_turno__range=(i,f))`; fechamento: `DiaPago.objects.filter(colaborador__in=C,mes=m,ano=a,tipo='dia',versao='motor')`; par: sonda 2707; feriado: `CelulaDia.objects.filter(colaborador__in=C,data__range=(i,f),escala_geradora__posto__isnull=False)`. Campos conferidos. Estado transacional histórico não está registrado nesses modelos [nao verificado]. `app/ferias/models.py:109-133,293-325`, `app/ponto/models.py:120-183,321-331`, `app/escala/models.py:1978-2000`.

**2727 — dublês e dívida.** Seis dublês historicamente apontados. O selo ainda aceita `SEM=1` com `DIVIDA_DECLARADA=5`, embora a dívida medida em 13/12 fosse zero. Aceitaria até cinco novas omissões. Regressão efetiva [nao verificado]. Sonda mínima é o contador AST e a correspondência TransactionTestCase do selo existente, sem consulta de pessoas/dias. Sem dano comprovado, fechar entrada independente. `bin/tests/test_atomicidade_da_porta.sh:93-129`, `app/docs/BACKLOG.md:2726`.

## Fecho

| BACKLOG anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2698 | Competência | JA FAZ | Dia do juiz já governa o recorte | `app/folha/porta_export.py:321` |
| 2703 | Política das laterais | ESPERA PALAVRA | Coluna pendente, registro sem construção | `app/docs/BACKLOG.md:2702` |
| 2706 | D04 | FECHAR | Erro demonstrado, ocorrência atual ainda sem medida | `app/chamados/services/painel.py:289` |
| 2706 | D05 fases e aguarda_admin | JA FAZ | Conservação implementada | `app/api/views.py:2526` |
| 2706 | D05 campo aditivo | FATIA DE E4C | Contrato pendente cruza API guardada | `app/api/views.py:2521` |
| 2707 | Lista, estoque e decisões | JA FAZ | Cron sinaliza, decisão humana, exportada encaminhada | `app/ponto/services/par_relampago_na_lista.py:369` |
| 2707 | Recusa anterior à gravação | ESPERA PALAVRA | AEJ guarda a porta do toque | `app/docs/CORTES.md:4969` |
| 2708 | Guarda do pai | JA FAZ | Guarda no gate específico | `app/ponto/supra_juiz.py:754` |
| 2709 | Face SQL | JA FAZ | Paridade com juiz registrado | `app/chamados/juizes.py:1754` |
| 2710 | Escada C17 | JA FAZ | R2 absorveu, L129 vigente | `app/chamados/services/tarefa_do_dia.py:848` |
| 2711 | A1, A2, A3 | FECHAR | Medidas históricas entregues, R3 pousada | `app/docs/BACKLOG.md:789` |
| 2711 | B contrato de entrada | JA FAZ | Episódio entregue ao nascimento | `app/docs/BACKLOG.md:2912` |
| 2711 | C censo | FECHAR | Censo concluído | `app/docs/BACKLOG.md:2913` |
| 2711 | C achados restantes | ESPERA PALAVRA | Cada nova classe exige corte | `app/docs/BACKLOG.md:2913` |
| 2722 | Programa | FECHAR | Absorvido pelas obras filhas | `app/docs/BACKLOG.md:2721` |
| 2723 | CSV, ZIP, faltantes | JA FAZ | Lote mínimo publicado | `app/relatorios/views.py:386` |
| 2723 | PDF e filtros | ESPERA PALAVRA | Tela unificada requer novo aval | `app/docs/CORTES.md:4180` |
| 2723 | Seis campos do atestado | ESPERA ! | Schema ainda ausente | `app/ponto/models.py:670` |
| 2723 | Período aberto, filha, arquivo | LISTA AO DP | Conferência documental cabe no atendimento existente | `app/ponto/services/atestados_lote.py:57` |
| 2723 | Período invertido e mês implícito | FECHAR | Defeito de consulta, sem ocorrência medida | `app/relatorios/views.py:375` |
| 2723 | HEIC | JA FAZ | Abertura e identificação disponíveis | `app/ponto/services/ausencia.py:893` |
| 2723 | D órfão | ESPERA PALAVRA | Corte proíbe varredor agora | `app/docs/BACKLOG.md:2723` |
| 2723 | C parcial | FECHAR | Dano atual sem prova | `app/docs/BACKLOG.md:2722` |
| 2723 | Alcance | FATIA DE ESCOPO-POR-BASE | Porta e autorização já têm dona | `app/docs/CORTES.md:3982` |
| 2725 | Editar, rederivar, decidir, rejeitar | JA FAZ | Releitura e escrita sob trava | `app/ponto/services/ausencia.py:131` |
| 2726 | Atomicidade principal | JA FAZ | Zero violações no pouso de 13/12 | `app/docs/BACKLOG.md:2725` |
| 2727 | Guarda férias e par | FECHAR | Nenhum chamado normal defeituoso demonstrado | `app/ferias/services.py:668` |
| 2727 | Justificativa e fechamento | JA FAZ | Transação e catraca existentes | `app/ponto/services/fechamento.py:1122` |
| 2727 | Feriado do posto | JA FAZ | Segmentos protegidos por transação própria | `app/colaboradores/services/feriado_do_posto.py:325` |
| 2727 | Dublês e dívida declarada | FECHAR | Regressão atual sem prova | `bin/tests/test_atomicidade_da_porta.sh:106` |

**Nenhuma obra independente abre.** Os defeitos remanescentes dependem de medida, das donas existentes ou de palavra do Ronald. Não há pedido de construtor habilitado por esta entrada. `CLAUDE.md:255-283`.

## 01/01 20:40 · sessao 21cb2740fd4f · ENTRADA-LOTE61C-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/chamados/services/materializacao.py:759

O arquivo `x_1_linhas.md` não existe na cópia. Usei o anexo do pedido e conferi as 22 entradas. A numeração atual do `app/docs/BACKLOG.md` está uma linha antes da numeração do anexo. Hash Git [nao verificado].

## Entrada de obra

**Regra comum:** abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída administrativa. Obra dependente pertence à dona. Teto zero para entradas fechadas, listas e casos já atendidos. CLAUDE.md:255-283.

**Sondas B:** apenas leitura, para `(m,a)` em `[(12,2026),(1,2027)]`, por empresa `e`. Usar `i,f=janela_fechamento(m,a,e)`. Contar pessoas distintas e pares distintos `(colaborador_id,dia)`, respeitando L-090. app/ponto/janelas.py:66-76, app/docs/LEIS.md:125.

`P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`. `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f))`. Modelos conferidos em app/chamados/models.py:3038-3077 e app/escala/models.py:1978-1982. Resultados de dezembro e janeiro [nao medido]. Exemplos hipotéticos estão marcados individualmente.

### Cadastro e fatos do fio

1. **2628 — E3-CADASTRO-ADMIN.** Viva como lista administrativa. Parcial sem período já é encaminhada ao admin, sem pergunta. Vigência invertida já é recusada. Em 11/12, P=8, X3=16 e três casos nominais no anexo. Dia e hora individuais [nao verificado]. L-099 e corte COBERTURA-PARCIAL-PERIODO de 27/10 determinam essa saída. app/ponto/services/cartorio.py:428-459, app/chamados/services/fabrica_da_celula.py:123, app/colaboradores/services/vinculo.py:656-679, app/docs/CORTES.md:826.
   **B:** `C.filter(ata__cobertura_parcial=True,ata__periodo_parcial='sem_periodo')`. Para TESTE12X36, `C.filter(escala_geradora__tipo_escala__codigo='TESTE12X36')`. Para vigência impossível, `C.filter(escala_geradora_id__in=[v[0] for v in vigencias_impossiveis()])`. Desligamento: apurar dias com `dia_das_batidas` posteriores à `data_demissao`. Definição exata de X3 [nao verificado]. A lista existente conta pessoas por `_pautas_cadastro()`. Correção de vínculo pelo admin exige autorização. app/escala/models.py:1130-1136, app/ponto/turnos.py:3170, app/chamados/services/fabrica_da_celula.py:374-385.

2. **2630 — C6 × LÂMPADA.** Col962 registrada em 11/11. Data, hora e dano [nao verificado]. C6 já consulta o marco próprio e o reconciliador encerra órfã conforme luz, resposta e teto. **B:** `P.filter(pk__in=orfas_pela_lampada_sem_evento(agora=agora))`. Medir divergências brutas separadamente por `pergunta_viva(p)` e `fato_do_marco_no_espelho(p)`. Fecha entrada sem dano provado. Uma futura alteração do C6 cruza o livro e a PIRÂMIDE pelo registro em `app/core/juizes.py:302`. app/chamados/juizes.py:1674-1692, app/chamados/reconciliador.py:1372-1421,1515-1538.

3. **2635 — ESCRITORES.** E4a pousou em 09/11. E4d, rota B, no ar em 29/11. A porta `DecisaoPergunta.registrar` grava decisões e projeção. O teste de 09/11 declara 07:13 e verifica ato e projeção, inclusive devolução idempotente. Base histórica 371/4/4/2, unidades [nao verificado]. **B:** para `p` em `P.filter(conversa=False)`, contar `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())`, por classe e novidade. Resto eventual pertence à E4d. app/docs/BACKLOG.md:850,2634, app/chamados/models.py:5123-5154,5330-5369, app/chamados/tests/test_e4_expand.py:162-184.

4. **2639 — A03.** Ainda existe exceção de reabertura administrativa sem DP próprio. A porta registra conversa e auditoria. Erro funcional, dia, hora [nao verificado]. **B:** `LogAuditoria.objects.filter(acao='reabrir_disputa_admin',modelo='DisputaSupervisao')`, ligar `objeto_id` à disputa, contar colaborador e dia local de `criado_em`. É data do ato. Saída administrativa existente. app/chamados/models.py:2661-2694, app/chamados/services/acoes_disputa.py:353-397, app/core/models.py:349-370.

5. **2641 — A06.** Identidade/duplicata ainda admite carimbo sem DP próprio. A canônica preserva o fato. Nenhum erro individual provado [nao verificado]. **B:** `P.filter(via_resolucao='duplicata')`, e, para identidade inteira, `P.filter(via_resolucao__in=PerguntaDisputa.VIAS_DE_IDENTIDADE)`. app/chamados/services/fio.py:2204-2220, app/chamados/models.py:3129-3148,3975-4008.

6. **2642 — A17.** Pendência técnica continua na coluna e já aparece ao admin. Dano e caso horário [nao verificado]. **B:** `P.exclude(pendencia_admin='')`. Conta pendências atuais. app/chamados/models.py:3191, app/chamados/services/materializacao.py:1599-1604, app/templates/chamados/partials/modal_fio.html:232-236.

7. **2643 — A18.** Recusa técnica ainda grava motivo e nota no fio. Dano [nao verificado]. **B:** `P.exclude(recusa_motivo='').filter(materializada_em__isnull=True)` para candidatos. `FollowupChamado.objects.filter(conteudo__startswith='Ponto NAO gravado no espelho [')` para conferir a origem. O vínculo histórico exato da nota à pergunta [nao verificado]. app/chamados/services/materializacao.py:1959-2006, app/chamados/models.py:1892-1910.

8. **2644 — A20.** Defeito latente. Exemplo hipotético de 12/12 às 08h: conferência do par 11/12 × 12/12. Alterado o segundo dia para 13/12, o carimbo continua aceito, quando LU-08 exige nova conferência [nao verificado em produção]. **B:** `P.filter(data_conferida_em__isnull=False)`, comparar o par de `data_do_fato_de(p)` ao último `LogAuditoria.objects.filter(acao='conferir_data',modelo='PerguntaDisputa',objeto_id=p.pk)`. Separar trilha ausente. Medir antes da fatia, como manda a linha. app/chamados/services/materializacao.py:189-193,2220, app/chamados/services/validacao.py:1180-1196, app/docs/CORTES.md:906.

**Corte comum A03–A20:** registro de 09/11 até E4d, pousada em 29/11. A exceção continua até fato próprio. Texto nominal do E4-EXPAND-CONTRACT em CORTES.md [nao verificado]. Registro em app/docs/PROMPTS.md:2034, app/docs/BACKLOG.md:850,2638-2643. Teto independente zero. A20 cruza materialização da RAIZ-DA-DISPUTA. Novo fato com migration exige `!`.

### Backfill e raiz da disputa

9. **2646 — E4B, itens 18–19.** Pousou em 12/11 às 08:46. Sombra histórica, novembro 253→1 e outubro 132→0. Hoje restam DIFF e apply das exportadas, ao fim do programa. **B:** `censo_alcance(competencia=(m,a),agora=agora,limite=10**9)['alcance_dias']`, selecionar `x[4]=='sem_porta'`, contar `(x[1],x[2])`, incluir `_complemento_classe_e` e separar entregue pelo juiz `competencia_do_dia_entregue`. O DRY com competência executa e desfaz, portanto não serve nesta leitura. Teto proposto, uma volta para DIFF e uma para apply autorizado. app/chamados/services/vigia_fio.py:526-637, app/chamados/management/commands/backfill_fio_morto_e4b.py:241-286,354-365, app/docs/CORTES.md:869.

10. **2648 — FILA OPUS C14.** Em 19/12, outubro 1 pessoa/1 dia. (1–2) Pauta ancorada na competência de p, mesmo com q exportada ou limbo sem exportação. Cabe esclarecer na lista. (3) Complemento ainda usa `data_evento` cru. (4) Selo AST já compara o chamado correto. (5) Comentário antigo permanece. **B:** avaliar `reabrir_credor_de_pergunta_viva(p,hoje=hoje,executar=False)` em P, separar `recusa:credor_toca_exportada`, `recusa:credor_carrega_limbo` e conversas. Para selo e comentário, exposição de produção zero por natureza. Dia/hora real [nao verificado]. app/chamados/services/disputa_emissao.py:2141-2174,2330-2333, app/chamados/management/commands/backfill_fio_morto_e4b.py:241-286, app/chamados/tests/test_selo_reconciliar_le_o_retorno.py:92-100,146-155, app/chamados/tests/test_e4b_c12_uma_entrada.py:9.

11. **2651 — DISPUTA SEM PERGUNTA.** Ainda há caminhos de emissão sem pergunta. O atomic e o rollback das identidades recusadas já existem. I7 ainda verifica outro defeito. Em 10/11, 15h1x, sete disputas. Exemplo real com hora do toque [nao verificado]. **B:** `DisputaSupervisao.objects.filter(fechada_em__isnull=True).prefetch_related('perguntas')`, selecionar as sem `any(pergunta_viva(p) for p in d.perguntas.all())`, contar pessoa e dia da abertura. Dia do fato, quando disponível, pela batida em `contexto['ultima_batida']`. Corte de 14/11 estacionou após 25 voltas. **ESPERA PALAVRA:** Ronald autoriza a F1 da RAIZ após conferir a matriz e o RED da disputa sem pergunta viva? app/chamados/services/disputa_emissao.py:359-373,719-779, app/chamados/models.py:1990-2009, app/chamados/management/commands/auditar_invariantes_chamados.py:814, app/docs/CORTES.md:921-923.

12. **2656 — PAR FROTA.** Obra principal fechada em 30/11. A validação conjunta já é atômica. Caso de teste col960, 25/09, E18:30, S01:00, E02:00, S06:30, forma dois períodos completos. Medida 10/11 às 15h0x, 77 pessoa-dias, 48 pessoas, 18 na comp11. **B:** em `P.filter(motivo__in=('intervalo_saida','intervalo_volta'))`, contar pares irmãos pelo juiz `sao_metades_irmas_do_intervalo` em que uma metade está validada por `DecisaoPergunta.composta` e a outra viva. Passivo exportado exige `!`. app/chamados/services/materializacao.py:140-265, app/chamados/services/validacao.py:663-709, app/docs/BACKLOG.md:2823, app/docs/CORTES.md:929,939,1232.

13. **2659 — EM DISPUTA.** Três derivações ainda presentes. A ocorrência de 15/11 às 23h2x no Android 3.9.3 mostrou “Nenhuma pendência”. A regra pede confirmação do toque e navegação conforme pergunta pendente. Horário e quantidade de toques [nao verificado]. **B:** disputas abertas com `contexto__has_key='ultima_batida'`, recuperar a Batida pelo ID registrado, `origem='app'`, contar os dias pelo `dia_do_turno_da_batida` quando `consulta_do_app(colaborador)['pendentes']` estiver vazia, separar `canal`. É sonda do estado atual, JSON histórico emitido [nao verificado]. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`, também livro em `app/api/views_core.py`. Registro de 15/11 sem construtor, corte nominal em CORTES [nao verificado]. **ESPERA PALAVRA:** autoriza incluir os dois casos na RAIZ, preservando o próximo build normal do Android? app/api/views.py:768-830,1362,2570, app/api/views_core.py:751-814, app/chamados/services/pergunta_no_app.py:76-89, app/docs/PROMPTS.md:2378-2381.

14. **2664 — DECLARADO × GRAVADO.** Com célula, já conserva hora declarada válida e recusa marco oposto. Sem célula, ainda pode usar S139. Teste legado de 01/06/2026 declara E02:00 e grava E03:00. Pela lei para frente, deve conservar E02:00 se corresponde ao mesmo marco. Em 12/11 às 13:17, 152 com batida, 62 diferentes, 31 acima de 30 minutos, 52 pessoas. **B:** `Batida.objects.filter(origem='disputa_s84_retro',pergunta_origem__in=P.filter(motivo__in=('intervalo_saida','intervalo_volta'),tipo_resposta='hora'),retratada_em__isnull=True)`. Recuperar resposta por `DecisaoPergunta.composta(p,agora=b.criado_em)` e comparar pelo juiz `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)`. Separar sem célula, delta e exportadas. Passivo comp11 fechado. Nova medida antes de eventual fatia, teto zero agora. app/chamados/services/materializacao.py:759-830, app/chamados/tests/test_s139.py:31-66, app/ponto/models.py:34-47,90-93, app/docs/CORTES.md:1012.

### Folha e telas

15. **2671 — ESTRATIFICA.** Encerrada em 18/12. Medida do anexo, 165 nas comps10/12, causas 133 cauda, oito feriado, onze L-097. Dezessete resíduos ao DP, treze da 10 e quatro da 12. Caso individual com horário [nao verificado]. **B:** comparar `FechamentoMensal.objects.filter(mes=m,ano=a)` com `recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,retornar_objeto=True,agora=agora)` pelos `CAMPOS` declarados. Contar pessoas divergentes e minutos por rubrica. Dias financeiros históricos exatos [nao verificado]. Corte de 18/12 veda instrumento novo de recuperação. app/ponto/services/fechamento.py:654-679, app/ponto/management/commands/aplicar_09_corte_b.py:71-78, app/docs/CORTES.md:1045.

16. **2684 — TEXTO TÉCNICO.** Ainda existe na tela antiga. Exemplo hipotético, 01/01 às 08h, um recorte sem foto imprime o comando de terminal. Caberia orientação ao admin [nao verificado em produção]. Nova Folha apresenta “Sem retrato”. Em 17/12, zero de oito recortes. **B:** empresas sem `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()`, contar C da respectiva janela como exposição. Corte de 30/12 exclui esse texto da RETRATO-POR-EVENTO. app/templates/folha/_retrato_lista.html:17-20, app/templates/folha/_gestao_colunas.html:19, app/docs/CORTES.md:4329.

17. **2685 — DIFF SOMBRA.** Instrumento ainda omite `acao`. C19 publica a chave e C17 não a possui. Dano de produto e horário [nao verificado]. **B:** para cada pessoa e dia da competência, `v=porta_da_tarefa(tarefa_do_dia(c,d,agora))`, contar os pares com `v and v.get('acao')`, sob `somente_leitura` e `tranca_em_lote` do comando. Mede campos omitidos. app/chamados/management/commands/diff_e3_sombra.py:30,46-68,101-123, app/chamados/services/tarefa_do_dia.py:1238-1259.

18. **2686 — RETRATOS ÓRFÃO.** Ainda existe, zero chamador de produção, portanto nenhuma pessoa ou dia atingido pela função. L-111 manda apagá-la com os testes pertinentes. Já tem dona, ESMERIL-7-ACHADOS. **B:** censo de chamadores por código, consulta de pessoas/dias inaplicável. Teto proposto uma volta, sem migration. app/folha/retrato_folha.py:1747-1755, app/folha/tests/test_frescor_do_retrato.py:124-156, app/docs/LEIS.md:139, app/docs/BACKLOG.md:1943.

19. **2689 — TODAS USA PRIMEIRA EMPRESA.** Ainda erra potencialmente. Exemplo hipotético, 21/12/2026 às 08h, empresa corte 21 está na comp01 e empresa corte 25 na comp12, tela usa comp01 nas duas [nao verificado em produção]. Em 17/12, quatro empresas, zero diferença em 365 dias. **B:** `V=list(empresas_visiveis())`, selecionar em C dias `d` com `janela_atual(d,e)!=janela_atual(d,V[0])`. app/folha/views_retrato.py:189-192, app/ponto/janelas.py:22-76.

20. **2690 — FRESCOR SOME.** Ainda potencialmente errado. Exemplo hipotético, 01/01 às 08h, uma de duas empresas sem foto, aviso exibe zero quando deveria indicar uma falta [nao verificado em produção]. Em 17/12, zero empresas sem retrato. **B:** empresas sem `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()`, contar pares em C. app/folha/views_retrato.py:225-228, app/folha/retrato_folha.py:1688-1727, app/folha/models.py:389-474.

21. **2691 — EMPRESA OCULTA.** O recorte aceita a empresa e grava preferência fora do conjunto visível. Exemplo hipotético, 01/01 às 08h, uma empresa oculta selecionada, correto seria zero elegíveis [nao verificado em produção]. Em 17/12, três empresas ocultas, zero preferências e retratos. **B:** `E=Empresa.objects.exclude(pk__in=empresas_visiveis().values('pk'))`, `PreferenciaUI.objects.filter(dados__retrato_folha_empresa__in=[str(e.pk) for e in E])`, `RetratoFolha.objects.filter(empresa__in=E,mes=m,ano=a)`. Contar `colab` e `datas` das `linhas_do_retrato`. app/folha/views_retrato.py:162-177, app/colaboradores/queries.py:83-92, app/colaboradores/models.py:198-216.

**Telas:** as três últimas compartilham `app/folha/views_retrato.py` e são consumidas por `app/folha/views_gestao.py:259-264,323-342`. Alcance medido zero no anexo. POS-REDEFINICAO de 15/11 consta em app/docs/PROMPTS.md:2362. Texto nominal em CORTES [nao verificado]. Teto zero.

22. **2696 — L2-BACKFILL.** Retirado em 15/11 às 19:3x até corte JUIZ-RESPONDIDA. A lei já existe. O comando atual não contém a fatia específica. A testemunha de obsoleta ainda é lida da auditoria. Medida antiga 52/39/13, unidades [nao verificado]. **B:** `P.filter(materializada_em__isnull=False,pk__in=LogAuditoria.objects.filter(acao='retratar_pergunta_obsoleta',modelo='PerguntaDisputa').values('objeto_id')).exclude(decisoes__ato='retratacao')`. Candidatos ao DIFF, correspondência histórica individual [nao verificado]. Teto zero até aval do apply. app/chamados/juizes.py:321-332, app/chamados/management/commands/backfill_decisoes_pergunta.py:459-518, app/docs/CORTES.md:927, app/docs/LEIS.md:153, app/docs/BACKLOG.md:2695.

## Fecho

| Linha anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2628 | Cadastro | LISTA AO DP | Cadastro e decisão do admin têm porta | app/docs/LEIS.md:124 |
| 2630 | C6 × lâmpada | FECHAR | Divergência atual sem dano provado | app/chamados/reconciliador.py:1372 |
| 2635 | Escritores | JA FAZ | Porta canônica implantada, exceções discriminadas | app/docs/BACKLOG.md:850 |
| 2639 | A03 | FECHAR | Reabertura possui trilha | app/chamados/models.py:2661 |
| 2641 | A06 | FECHAR | Identidade preserva canônica | app/chamados/services/fio.py:2204 |
| 2642 | A17 | FECHAR | Pendência já chega ao admin | app/templates/chamados/partials/modal_fio.html:232 |
| 2643 | A18 | FECHAR | Recusa possui motivo e registro | app/chamados/services/materializacao.py:2001 |
| 2644 | A20 | FECHAR | Falta medir par alterado na classe | app/docs/BACKLOG.md:2643 |
| 2646 | 18, DIFF | FATIA DE E4B | DIFF reservado ao fim do programa | app/docs/BACKLOG.md:2645 |
| 2646 | 19, apply | ESPERA ! | Competências exportadas exigem autorização | app/docs/BACKLOG.md:2645 |
| 2648 | 1–2, pautas | LISTA AO DP | Uma pessoa, cabe encaminhamento administrativo | app/docs/BACKLOG.md:2647 |
| 2648 | 3, data crua | FECHAR | Dano por conversa não demonstrado | app/chamados/management/commands/backfill_fio_morto_e4b.py:241 |
| 2648 | 4, selo | JA FAZ | Checa o mesmo chamado | app/chamados/tests/test_selo_reconciliar_le_o_retorno.py:92 |
| 2648 | 5, comentário | FECHAR | Referência antiga sem efeito funcional | app/chamados/tests/test_e4b_c12_uma_entrada.py:9 |
| 2651 | Disputa sem pergunta | ESPERA PALAVRA | Matriz guardada, aval próprio obrigatório | app/docs/CORTES.md:923 |
| 2656 | Par frota | JA FAZ | Validação conjunta já implantada | app/chamados/services/validacao.py:663 |
| 2659 | EM DISPUTA | ESPERA PALAVRA | Complemento da RAIZ, cruza arquivos guardados | app/docs/BACKLOG.md:2658 |
| 2664 | Declarado × gravado | LISTA AO DP | Passivo separado, falta medir plantio novo | app/docs/BACKLOG.md:2663 |
| 2671 | Estratificação | FECHAR | Encerrada pelas donas, resíduos encaminhados | app/docs/BACKLOG.md:2670 |
| 2684 | Texto técnico | FECHAR | Zero recortes afetados | app/docs/BACKLOG.md:2683 |
| 2685 | DIFF sombra | FECHAR | Instrumento sem dano de produto provado | app/docs/BACKLOG.md:2684 |
| 2686 | Órfão | FATIA DE ESMERIL-7-ACHADOS | Remoção obrigatória pela L-111 | app/docs/BACKLOG.md:1943 |
| 2689 | Todas | FECHAR | Zero divergência medida | app/docs/BACKLOG.md:2688 |
| 2690 | Frescor | FECHAR | Zero empresas sem retrato | app/docs/BACKLOG.md:2689 |
| 2691 | Oculta | FECHAR | Zero preferências e retratos afetados | app/docs/BACKLOG.md:2690 |
| 2696 | L2-backfill | ESPERA ! | Apply precisa de autorização após DIFF | app/docs/BACKLOG.md:2695 |

**Nenhuma obra independente abre.** A remoção do órfão pertence à ESMERIL-7-ACHADOS. A20 e DECLARADO-X-GRAVADO merecem as sondas antes de nova entrada. As três telas ficam fechadas pelo alcance medido. CLAUDE.md:264-283, app/docs/BACKLOG.md:1943,2643,2663,2688-2690.

## 01/01 20:40 · sessao 261a498640a0 · QUARENTENA-VENCIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/colaboradores/views.py:570

Troca aplicada. Nenhuma discordância com o anexo. Os cinco hashes resultantes do diff coincidem com os apresentados, inclusive o da fixture com CPF raspado (`app/pautas/tests/test_pauta_do_dia.py:51`).

- **Q-1:** ficha recebe `pautas_do_colab(colaborador)` (`app/colaboradores/views.py:32,570`).
- **Q-2:** três entradas retiradas da quarentena, preservando o cabeçalho (`app/core/testes_em_quarentena.txt:1-5`).
- **Q-3:** relógio congelado em 20/09/2026 12:00 (`app/ponto/tests/test_esmeril_espelho.py:20`).
- **Q-4:** teste exige que a pauta da outra pessoa fique fora da ficha (`app/pautas/tests/test_pauta_do_dia.py:51-57`).
- **Q-5:** retirada a entrada do esmeril da lista de testes sem relógio (`app/core/tests/testes_sem_relogio.txt:349`, BASE).

**Teto (`git diff --numstat HEAD`)**

- Produto: **2/3** linhas.
- Testes: **5/15** linhas. [nao verificado]
- Listas: 4 exclusões.

**Leitores:** usuários autenticados com `ver_cadastro` passam a ver até 20 pautas vinculadas ao colaborador ou aos dias dele (`app/colaboradores/views.py:559-570`, `app/pautas/services.py:492-496`, `app/templates/colaboradores/detalhe.html:78-84`).

**RED e mutantes previstos:**

- Remover a atribuição do contexto deve derrubar a asserção de presença da pauta (`app/pautas/tests/test_pauta_do_dia.py:56`).
- Retirar o filtro por colaborador deve derrubar a asserção de isolamento (`app/pautas/tests/test_pauta_do_dia.py:57`).
- Remover o congelamento e seu import deve tornar vermelho o selo de relógio (`app/core/tests/test_selo_teste_sem_relogio.py:67-70`).

`git diff --check HEAD` passou. Diff entregue na cópia, sem commit. RED, mutantes e suíte aguardam execução pela sessão [nao verificado]. [nao verificado]

## 01/01 20:39 · sessao 8b9650abb8b1 · O280 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir a composição das extras e a contagem dos repousos | onde: app/ponto/calculador/ajustes_semanais.py:141

## Bloqueios

1. **D-5 — Espera subestimada.** Semana antiga de 6x1, cinco dias previstos de 528 min e sábado de 60, limite 2.640. Segunda com 120 extras pendentes, sexta com decisão negativa e sábado pendente. Excedente semanal 180. Os últimos 60 esperam e os 120 anteriores são recusados. O motor responde `max(120,60)/6 = 20`. Autorizando as pendências, entram 120 diários mais 60 semanais, dando **30**. A sexta cumpriu exatamente o previsto. `ajustes_semanais.py:94-105,144,156`.
2. **D-5 — Espera noturna superestimada.** Cinco dias de 504 min, sexta prevista até 22h, saída às 23h pendente. A diária espera 60 min de relógio, a semanal espera 68,571 min legais. Reflexo pendente publicado de 11,429. Autorizando, a cota diária vale 60 e elimina todo o excedente semanal. Reflexo efetivo **10**. `he_diaria.py:120-152`, `noturno.py:77`, `ajustes_semanais.py:28-39,144`. [nao verificado]
3. **D-5 — Folga pendente apaga extra comum autorizada.** Cinco dias de 528 min, sábado de folga trabalhada com 120 pendentes. Excedente 240, sendo 120 autorizados na sexta e 120 pendentes no sábado. O motor publica base zero e espera 20. Deveria publicar base 120, reflexo 20 e espera zero. `ajustes_semanais.py:118-144`.
4. **D-4 — Folga mensal coincidente com feriado desaparece.** 6x1, domingo registrado em `FolgaDia`, feriado nesse domingo, seis dias trabalhados e base 120. Esperado 120/6 = **20**. O template sem folga semanal fixa responde `True`; o multiplicador fica zero. `ajustes_semanais.py:153-156`, `escala/models.py:1094-1108,1524-1536,1598-1606`.
5. **D-4 — Repouso anterior à admissão entra na conta.** Vínculo desde segunda, admissão quarta, folgas segunda e domingo, quatro dias trabalhados e base 120. Esperado 120/4 = **30**; publicado 120×2/4 = **60**. O comando filtra a admissão na lavratura, mas entrega o cadastro inteiro ao descanso. `diff_calculador.py:95,106,116`, `ajustes_semanais.py:153`, `escala/alimentacao.py:221-234`, `colaboradores/services/vinculo.py:75-98`.

## Contrato, decisão por decisão

- **D-1 — Cumpre.** Nove campos, uma resposta por semana, competência herdada. Teste repete a chamada com mapas invertidos. `ajustes_semanais.py:16,129,162-163`, `test_v3_ajustes_semanais.py:54-59`. [nao verificado]
- **D-2 — Cumpre.** Cadastro do domingo determina a fórmula. Sem cadastro, resultado nulo. Teste com `repousos=None`. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:216`. [nao verificado]
- **D-3 — Cumpre.** Caso de origem, terça com 120 extras, 120/6 = 20. `ajustes_semanais.py:149,156`, `test_v3_ajustes_semanais.py:203-204`.
- **D-4 — Bloqueios 4 e 5.** Gabaritos existentes corretos: 120×2/5 = 48; abono integral, 120×2/4 = 60. `test_v3_ajustes_semanais.py:205,211-212`.
- **D-5 — Bloqueios 1 a 3.** Gabarito simples correto: 60 diários + 120 semanais = 180; reflexo 30. `test_v3_ajustes_semanais.py:222`.
- **D-6 — Cumpre.** Falta na quinta, suspensão ou duas faltas: uma perda, base 120, reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-147`, `test_v3_ajustes_semanais.py:206-210`.
- **D-7 — Cumpre nos casos cobertos.** Sumiço e turno aberto conservam a base conhecida de 120, descanso e reflexo nulos. Falta decidida prevalece. `ajustes_semanais.py:145-148`, `test_v3_ajustes_semanais.py:210,214-216`.
- **D-8 — Cumpre para SDF e ciclo puro.** Ambos devolvem todos os valores nulos. Ciclo misto mantém a causa própria. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:146,229-230`.
- **D-9 — Cumpre nos gabaritos.** Horista: 2.400/6 = 400; (2.700−180)/6 = 420. Um repouso ou vínculo misto deixa o horista nulo. `ajustes_semanais.py:157-161`, `test_v3_ajustes_semanais.py:231-235`.
- **D-10 — Cumpre no caso vazio testado.** Trabalho zero, base zero, reflexo zero e descanso conservado. `ajustes_semanais.py:145-156`, `test_v3_ajustes_semanais.py:213`.
- **D-11 — Cumpre.** Uma linha nova de descanso por semana. Porta incluída no selo. `diff_calculador.py:114-117`, `test_s5b_porta_unica.py:68-91`.
- **D-12 — Parcial.** Comparações diretas em `if espera` e `max(0,...)` escapam de `sobra`. FAMILIA abaixo. `ajustes_semanais.py:119,141,144,156`.

## Demais conferências

- **Origem pela conta antiga:** 120/5×2 = 48. Com falta na quinta, zero em ambas as fórmulas. `motor_calculo_v2.py:3964-3989`, `ajustes_semanais.py:146-156`.
- **Espera isolada:** 120 diários pendentes, com todos os dias sem decisão, dão 20. Apenas 120 semanais pendentes também dão 20. Folga pendente isolada dá zero. `ajustes_semanais.py:104-105,118-144`, `test_v3_ajustes_semanais.py:223-226`.
- **Posição e combinação:** com todas as decisões pendentes, cinco dias de 528, extra comum 60, folga 120 e feriado 120, o resultado de papel é (420−240)/6 = 30, independentemente da posição. Com decisões diferentes, a posição altera indevidamente a composição, como nos bloqueios 1 e 3. `ajustes_semanais.py:98-105,138-144`.
- **Feriado pendente:** o silêncio com escala certa permite a dobra. Falha da consulta permite pendência. Escala incerta pode deixar a semana inteira em dúvida. `he_diaria.py:88-102`, `pausa_janela.py:59-67`, `intrajornada.py:76-91`.
- **Base:** cotas autorizadas de folga e feriado ficam fora. A indenização é retirada dos trechos disponíveis à extra semanal. Caso existente: 2.580 trabalhados, 60 indenizados, excedente semanal autorizado zero. `ajustes_semanais.py:31-39,118`, `test_v3_ajustes_semanais.py:131-134`.
- **Divisão antiga:** dia trabalhado e folga trabalhada entram no divisor. Feriado trabalhado: 150×2/5 = 60; feriado parado em dia previsto: 150×2/4 = 75. Domingo feriado que já era repouso permanece no multiplicador, salvo bloqueio 4. `ajustes_semanais.py:151-156`, `test_v3_ajustes_semanais.py:205,219-221`.
- **Virada:** mesma seleção e ordem das linhas diárias por leitura estática. Cadastros, faltas, abonos e justificativas já são carregados desde `lo`; teste de duas faltas anteriores à competência. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:209`. [nao verificado]
- **Troca da causa:** equivalente à versão anterior fornecida no patch. Ciclo puro, ciclo misto e SDF mantêm a precedência. `ajustes_semanais.py:19-24,59-62`.
- **Consulta e uso em produto:** tipo de escala já carregado, feriados passados em conjunto; teste exige zero consultas. Único chamador de produto localizado é o comando. `cadastro.py:21-22,82`, `escala/models.py:1690-1694`, `test_v3_lavratura_dia.py:30`, `diff_calculador.py:116`.
- **Teto:** anexo informa produto 64+8 = **72/75**, teste 64+2 = **66/66**. `x_7_construtor.md:9-14` (anexo). Numstat independente [nao verificado], pois a cópia está sem metadados Git. [nao verificado]

## FILA — 7

1. D-2: testar segunda com um repouso e domingo com dois. `test_v3_ajustes_semanais.py:47`.
2. D-1: testar várias semanas, ordem e competência devolvida. `test_v3_ajustes_semanais.py:59,199`.
3. D-11: o captador recompõe a lavratura. Entregar `{}` pelo comando escaparia dessa asserção. `test_v3_ajustes_semanais.py:52-55`.
4. Selo: chamada direta, importação com apelido e apelido de apelido são detectados. Atribuição anotada (`AnnAssign`) escapa da análise de aliases. `test_s5b_porta_unica.py:98-100,685-706`.
5. D-8: semana parcialmente SDF fica nula, mas recebe causa de parcela fixa sem identificar a mistura. `ajustes_semanais.py:24,132-134`.
6. D-10: acrescentar férias integrais, afastamento e semana inteiramente anterior à admissão. O teste atual usa apenas folgas. `test_v3_ajustes_semanais.py:44,213`. [nao verificado]

**FAMILIA**
7. Restos inferiores a um segundo nas comparações de espera e base. `ajustes_semanais.py:119,141,144`; `pontualidade.py:73`.

O placar fornecido registra os 22 mutantes derrubados. `x_5_placar.txt:4-25` (anexo). Execução independente dos testes e reprodução dos contracasos [nao verificado]. [nao verificado]

## 01/01 20:38 · sessao 160653022a69 · - · - · origem=Ronald (tmux)

**FIO e E4B** — anexo deslocado em uma linha na cópia (`app/docs/BACKLOG.md:2634-2647`).

- **2635 — JA FAZ parcialmente.** E4a preserva projeção e grava decisões atomicamente. E4d consta no ar em 29/11, porém a leitura ainda sintetiza legado. `app/chamados/models.py:5058-5093,5330-5369`, `app/docs/BACKLOG.md:850`. Sonda de divergência real em `models.py:5123-5154`.
- **2639 — FECHAR entrada.** A03 sem DP próprio permanece exceção, mas reabertura gera nova conversa, nota e auditoria. `models.py:2661-2694`, `acoes_disputa.py:353-397`.
- **2641 — FECHAR entrada.** A06 ainda carimba identidade sem decisão obrigatória, preservando a canônica. `fio.py:2204-2220`, `models.py:3975-4008`.
- **2642 — FECHAR entrada.** A17 pendência técnica tem escritor e aviso ao admin. `materializacao.py:1599-1604`, `templates/chamados/partials/modal_fio.html:232-236`.
- **2643 — FECHAR entrada.** A18 recusa técnica guarda motivo e ocorrência no fio. `materializacao.py:1959-2006`.
- **2644 — FECHAR entrada, medir prioritariamente.** A20 pode conservar conferência de par antigo. O carimbo não nulo libera plantio, inclusive se o par mudar. `materializacao.py:189-193,2220`, `validacao.py:1180-1196`. LU-08 exige conferência do par específico (`CORTES.md:906`). Caso de produção atual [nao verificado].
- **2646 — ESPERA !.** E4B 18–19 aguardam DIFF e apply no fim do programa (`BACKLOG.md:2645`, `CORTES.md:869`, `LEIS.md:147`). Sombra novembro 253→1, outubro 132→0. Pouso 12/11 08:46. `backfill_fio_morto_e4b.py:426-462`. [nao verificado]
- **2648 — LISTA AO DP/admin.** Comp10 1 pessoa/1 dia em 19/12 (`BACKLOG.md:2647`). Pauta ancorada em p, exportação de qualquer q ou limbo acionam coleta (`disputa_emissao.py:2141-2174,2330-2333`, `fecho_runtime.py:119-141`). Complemento ainda lê data civil crua (`backfill_fio_morto_e4b.py:241-286`). Selo AST já corrigido, inclusive mutante de chamado diferente (`test_selo_reconciliar_le_o_retorno.py:92-100,146-155`). Comentário antigo permanece (`test_e4b_c12_uma_entrada.py:9`), chamador atual `cartorio.py:1147`.

Cortes: E4-EXPAND-CONTRACT de 09/11 consta em `PROMPTS.md:2034`, não localizado nominalmente em CORTES. Espera E4d, que pousou. Exceções persistem até fato próprio, sem exigência textual de nova palavra. `CORTES.md:877,1094`, `CLAUDE.md:255-283` sustentam a saída simples na ausência de dano medido. [nao verificado]

Sondas exatas e campos conferidos foram encaminhados ao agente principal. Nenhuma medida nova de produção foi executada.

## 01/01 20:37 · sessao 1df34139fc02 · - · - · origem=Ronald (tmux)

- 2698 JA FAZ. Arquivada em 18/12. A porta lê o dia publicado pelo juiz tanto na comparação com DiaPago quanto na classificação de HE. Medida de pessoas e dias [nao medido]. app/docs/BACKLOG.md:2697, app/folha/porta_export.py:101-125,321-356.
- 2703 ESPERA PALAVRA. A grade possui portão, dependência e destrava, mas falta a coluna específica. Registro de 15/11 diz sem construir. Autoriza construir a classificação cruza espinha? app/docs/BACKLOG.md:2702, bin/placar_grade.py:33-48,443-457.
- 2706 D04 ainda erra. Contadores de equipe leem a projeção e contam uma pergunta validada duas vezes como uma atividade. Sem ocorrência medida, FECHAR entrada até sonda. app/chamados/services/painel.py:289-314, app/chamados/services/verbos.py:252-283.
- 2706 D05 parcialmente pousado. Fases e aguarda_admin conservados. Campo aditivo explicitamente identificável de exigibilidade ausente. Cruza ESMERIL-V2 em app/api/views.py:2522-2537. app/chamados/services/tarefa_do_dia.py:513-540.
- 2707 JA FAZ para sinais registrados e decisões humanas. A recusa pré-registro permanece e já tem dona DIA-CHAO-S148-APP. ESPERA PALAVRA pelo corte AEJ que proíbe tocar a batida e exige aval novo de construção. app/ponto/registro_batida.py:220-229, app/config/crons.py:682, app/docs/BACKLOG.md:1961, app/docs/CORTES.md:4961-4969.

## 01/01 20:37 · sessao 6ffbe074d571 · - · - · origem=Ronald (tmux)

- **2722 PROGRAMA — FECHAR.** Absorvido em 18/12. Fases P0–P4 registradas, retomada mediante palavra expressa. Pergunta: “Autoriza lançar PROGRAMA-ATESTADOS-O30?” app/docs/BACKLOG.md:2721, app/docs/PROMPTS.md:2890, app/docs/RELATO-ARQUIVO.md:61014.
- **2723 F3 — aberta, parcialmente pousada.** LOTE-MINIMA já tem CSV, ZIP, prévia, empresa, competência e documentos faltantes. PDF, busca universal, colaborador e tipo seguem ausentes. Campos `atestado_*` inexistem no modelo atual. Tela aguarda AUSENCIAS-UI, dados novos exigem `!`. app/docs/BACKLOG.md:2479,2722, app/relatorios/views.py:350, app/ponto/models.py:670, app/docs/CORTES.md:4180.
- **Borda comprovada — LISTA AO DP.** Afastamento iniciado 20/12 às 08h, sem fim, aparece zero vezes na competência 01/2027, deveria aparecer uma vez. Na comp11, lavra 26/11, 11 registros e um documento ficaram fora do lote. Pessoas e dias [nao medido]. app/ponto/services/atestados_lote.py:57, app/ponto/turnos.py:3027, app/docs/RELATO-ARQUIVO.md:56092.
- **HEIC — parcialmente resolvido.** Detecta conteúdo e permite abrir/baixar, conversão não comprovada. Quatro casos até 13/11. app/ponto/services/ausencia.py:893, app/templates/ponto/partials/painel_ausencia.html:112, app/docs/BACKLOG.md:3555.
- **D — ESPERA PALAVRA.** Anexo órfão após rollback externo. Registro de 01/01 08:27 manda esperar. “Autoriza acrescentar o produtor de órfãos ao retencao_disco?” app/docs/BACKLOG.md:2723, app/docs/PROMPTS.md:3103.
- **Alcance — FATIA DE ESCOPO-POR-BASE.** Cruzamento de `app/ponto/views.py`, direito e alcance, já contemplado em corte de ESMERIL. app/docs/CORTES.md:3796,3799,3982.
- **2725 LOST-UPDATE — JA FAZ.** Pousou 14/12 23:17. Releitura sob trava, campos explícitos e rejeição prevalecente. Descrição de cancelamento/rejeição composta depois da trava. app/docs/BACKLOG.md:2724, app/ponto/services/ausencia.py:131,796,1159,1263,2033. Testes com dois retratos, 120/960 minutos e preservação de anexo em app/ponto/tests/test_lost_update_ausencia.py:140–211.

## 01/01 20:37 · sessao 3cef769b035b · - · - · origem=Ronald (tmux)

### Folha e telas

As referências do anexo estão deslocadas em uma linha frente ao BACKLOG desta cópia.

| Anexo | Saída | Motivo | Referência atual |
|---|---|---|---|
| 2671 | FECHAR | Encerrada pelas donas, resíduos encaminhados ao DP | BACKLOG.md:2670 |
| 2684 | FECHAR | Texto técnico persiste, zero recortes afetados | BACKLOG.md:2683 |
| 2685 | FECHAR | Omissão no instrumento, sem dano de produto provado | BACKLOG.md:2684 |
| 2686 | FATIA DE ESMERIL-7-ACHADOS | Órfão confirmado, limpeza obrigatória pela L-111 | BACKLOG.md:1943 |
| 2689 | FECHAR | Erro latente, zero divergência de janela medida | BACKLOG.md:2688 |
| 2690 | FECHAR | Erro latente, zero empresa sem foto medida | BACKLOG.md:2689 |
| 2691 | FECHAR | Erro latente, zero pessoas e preferências afetadas | BACKLOG.md:3595 |

**2671.** Encerrada em 18/12, 17 resíduos enviados ao DP (13 da 10 e 4 da 12), causas anteriores cauda 133, feriado 8 e L-097 11. Corte CORTES.md:1045 veda reabrir FOLHA-ONLINE ou tocar gravado exportado. RELATO.md:16676-16679 fecha pelos anexos, sem instrumento histórico novo. Sonda atual compara `FechamentoMensal.objects.filter(mes=m,ano=a)` com `recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,retornar_objeto=True,agora=agora)` por `colaborador_id` e `CAMPOS` em ponto/management/commands/aplicar_09_corte_b.py:71-78. Dias financeiros exatos da diferença mensal [nao verificado]. A porta de leitura está em ponto/services/fechamento.py:654-704 e 1390-1396. Os modelos estão em ponto/models.py:286-493. Teto zero. Toque futuro em exportada exige `!`.

**2684.** Texto ainda em templates/folha/_retrato_lista.html:17-20. Exemplo hipotético, 01/01 às 08h, um recorte sem retrato exibe comando de terminal quando deveria orientar o admin [nao verificado]. Nova Folha mostra “Sem retrato” (templates/folha/_gestao_colunas.html:19). Em 17/12, 0/8 recortes. CORTES.md:4329 exclui esta tela antiga da RETRATO-POR-EVENTO. Teto zero.

**2685.** `projecoes()` omite `acao` (chamados/management/commands/diff_e3_sombra.py:46-68). C17 sequer possui essa chave (chamados/juizes.py:1983-1986), C19 a publica (chamados/services/tarefa_do_dia.py:1238-1259). Sonda sob o `somente_leitura` e `tranca_em_lote` do próprio comando, linhas 101-123, conta pares `(c.pk,d)` para os quais `porta_da_tarefa(tarefa_do_dia(c,d,agora))` possui `acao`; a omissão no instrumento não comprova erro no produto. [nao medido]. Teto zero.

**2686.** Ainda existe em folha/retrato_folha.py:1747-1755. Chamadores somente em folha/tests/test_frescor_do_retrato.py:124-156 e referências de selo em chamados/tests/test_e3_r3_c15_sem_banco.py:112,205. Zero chamador de produção, nenhum dia/pessoa atingido pelo código. L-111 (LEIS.md:139) determina remoção da função e dos testes pertinentes, no marco da família, que já tem dona (BACKLOG.md:1943). Teto sugerido uma volta, sem `!`, sem sobreposição comprovada com os arquivos guardados indicados.

**2689–2691.** Mesmo recorte usado pelo Fechamento antigo e pela nova Folha (folha/views_gestao.py:259-264,323-342). Os exemplos são hipotéticos [nao verificado]:

- 21/12/2026 08h, corte 21 e corte 25: primeira empresa está em 01/2027, segunda em 12/2026. Tela escolhe 01/2027 para ambas (folha/views_retrato.py:189-192, ponto/janelas.py:22-76, LEIS.md:125). 4 empresas, zero diferença em 365 dias em 17/12.
- 01/01/2027 08h, uma entre duas empresas sem foto: aviso zero quando deveria avisar uma falta. A autoridade fornece `nunca lavrado`, mas o recorte filtra somente retratos existentes (folha/retrato_folha.py:1688-1727, folha/views_retrato.py:225-228). Zero empresa sem foto em 17/12.
- 01/01/2027 08h, uma empresa fora do seletor acessada pela PK: aceita uma empresa e grava preferência, quando o seletor permitiria zero (folha/views_retrato.py:162-177, colaboradores/queries.py:83-92). Em 17/12 foram três empresas ocultas, zero preferências e retratos. BACKLOG.md:3595 registra 31/12 12:43 zero pessoas e preferências, sem obra.

Sondas das quatro telas, por `(m,a)` em `((12,2026),(1,2027))`, usam `V=list(empresas_visiveis())`, `J=janela_fechamento(m,a,e)` e `U=universo_da_competencia(m,a,e.pk)`. Contagem de pessoas/pares pelos campos reais:

- `CelulaDia.objects.filter(colaborador__in=U,data__in=ds).values_list('colaborador_id','data').distinct()`, sendo `ds` a janela inteira para empresa sem `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()` ou apenas `d` onde `janela_atual(d,e)!=janela_atual(d,V[0])`.
- Empresa oculta: `E=Empresa.objects.exclude(pk__in=empresas_visiveis().values('pk'))`, `PreferenciaUI.objects.filter(dados__retrato_folha_empresa__in=[str(e.pk) for e in E])`, `RetratoFolha.objects.filter(empresa__in=E,mes=m,ano=a)`. Contar pessoas e pares pelas chaves `colab` e `datas` de `linhas_do_retrato(r)`; datas ausentes ficam desconhecidas.

Modelos verificados: colaboradores/models.py:40-47,198-216, escala/models.py:1978-1982, folha/models.py:389-474. As sondas medem universo potencial afetado, cliques históricos [nao verificado]. Nenhuma construção proposta para as telas, teto zero. Corte POS-REDEFINICAO registrado em RELATO-ARQUIVO.md:45654, texto nominal em CORTES.md [nao verificado].

## 01/01 20:37 · sessao a3ccd3f63ac9 · - · - · origem=Ronald (tmux)

- **2708 — JA FAZ.** Guarda somente pai de disputa persistido, pela origem e destino, quando existe resposta sem veredito. A regularização depende da disputa aberta, não do pai. `app/chamados/models.py:696-773`, `app/ponto/supra_juiz.py:754-789`, `app/chamados/services/regularizacao_ext.py:118-125`, `app/docs/CORTES.md:879-880`.
- **2709 — FECHAR.** Face SQL reproduz o trim do juiz, inclusive brancos Unicode. `app/chamados/juizes.py:1754-1826`, `app/chamados/models.py:4289-4296`, `app/chamados/tests/test_e3_forma_sql_do_juiz.py:89-148`.
- **2710 — FECHAR.** L-129 prevalece. O fio publicado pela tarefa prioriza resposta devida pelo colaborador. R2 registrada fechada em 24/12. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:848-872`, `app/folha/fora_da_folha.py:75-95`, `app/docs/BACKLOG.md:780`.
- **2711 — FECHAR.** A1–A3 absorvidos e medidos historicamente, R3 pousada em 16/11. B corrigido, C concluído como censo, novas obras dependem de corte. `app/docs/RELATO-ARQUIVO.md:46338`, `app/docs/BACKLOG.md:789`, `app/docs/BACKLOG.md:2912-2913`.

Sondas exatas e medidas históricas já encaminhadas ao agente principal. Quantidades de dezembro e janeiro [nao medido]. Teto zero voltas para os quatro registros.

## 01/01 20:36 · sessao 4c6a50207b32 · - · - · origem=Ronald (tmux)

- **2651 → BACKLOG:2650 — ESPERA PALAVRA.** Disputa sem pergunta ainda pode nascer, embora a emissão agora seja atômica. A invariante I7 cobre apenas pai ausente ou cancelado. O corte de 14/11 estacionou a obra após 25 voltas, incorporando-a à Raiz F1/F2. Autoriza a F1 após conferir a matriz e o RED? `app/chamados/services/disputa_emissao.py:719-779`, `app/chamados/juizes.py:2915`, `app/chamados/management/commands/auditar_invariantes_chamados.py:814`, `app/docs/CORTES.md:921-923,978-979,983`.

- **2656 → BACKLOG:2655 — JA FAZ.** A obra principal fechou em 30/11. Validação das duas metades ocorre atomicamente, com teste do caso col960 em 25/09, E18:30, pausa S01:00/E02:00, S06:30. Estoque exportado segue lista e cortes próprios. `app/docs/BACKLOG.md:2823`, `app/chamados/services/materializacao.py:140-265`, `app/chamados/services/validacao.py:663-709`, `app/chamados/tests/test_bug_par_projetado.py:251-281`, `app/docs/CORTES.md:929,939,1232`.

- **2659 → BACKLOG:2658 — FATIA DE RAIZ-DA-DISPUTA.** Três derivadores permanecem. A confirmação da batida deve aparecer inclusive com perguntas pendentes. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py:768-830,1362,1693,2570`; `app/api/views_core.py:751-814`; juiz da apresentação `app/chamados/services/pergunta_no_app.py:119`. Registro sem construtor em 15/11, `app/docs/PROMPTS.md:2378-2381`. Histórico exato do JSON emitido [nao verificado].

- **2664 → BACKLOG:2663 — MEDIR antes de obra; LISTA AO DP para passivo.** Com célula, o plantio já preserva a resposta e recusa marco oposto. Sem célula, ainda troca pela hora do marco. Teste legado de 01/06/2026 declara E02:00 e grava E03:00. Lei prospectiva determina conservar a declaração válida. `app/chamados/services/materializacao.py:759-772`, `app/chamados/tests/test_s139.py:31-66`, `app/docs/PROMPTS.md:2175`. Passivo comp.11 fechado em `app/docs/BACKLOG.md:2664`, corte `app/docs/CORTES.md:1012`. Dezembro/janeiro [nao medido]. Sondas, campos dos modelos e recortes por competência encaminhados ao coordenador.

## 01/01 20:36 · sessao 25e8d9cae501 · ENTRADA-LOTE63B-0101 · leitura · origem=Code

RESUMO: achado | proximo: [nao verificado] | onde: [nao verificado]

Análise inconclusiva. Não consegui abrir os arquivos da cópia. Sem a leitura das funções reais, os modelos e os cortes vigentes, não há base para determinar as saídas nem formular consultas exatas de produção.

## 01/01 20:34 · sessao ea61116e4bb2 · ENTRADA-LOTE63-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:2741

A análise de entrada permanece pendente. O anexo registra PERGUNTA-DUPLICATA-1110 como fechada em 12/12 e F4-PAR-PELA-CELULA como absorvida em 18/12. [BACKLOG.md:2741, BACKLOG.md:2734]

A vigência desses registros no código, as consultas de produção e os cruzamentos com obras vivas estão [nao verificado].

## 01/01 20:32 · sessao 04611691756d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os RED e os mutantes adicionais | onde: app/ponto/calculador/ajustes_semanais.py:119

**O280 — troca x_4 aplicada integralmente.** Os quatro hashes resultantes coincidem com os destinos do anexo. BASE confirmada em `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`.

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `app/ponto/calculador/ajustes_semanais.py` | 64 |
| `app/ponto/management/commands/diff_calculador.py` | 8 |
| `app/ponto/tests/test_v3_ajustes_semanais.py` | 64 |
| `app/ponto/tests/test_s5b_porta_unica.py` | 2 |

**Produto 72/75. Teste 66/66.** Contagem por `git diff --numstat HEAD`. Os quatro arquivos passaram pela análise sintática e pelo `git diff --check HEAD`. [nao verificado]

### Conferência das decisões

| Decisão | Resultado da leitura | Fonte |
|---|---|---|
| D-1 | Resposta por semana, na ordem recebida, com os nove campos e competência herdada. | `ajustes_semanais.py:16,124,129,162` |
| D-2 | Regime extraído do cadastro do domingo, sem data fixa. | `ajustes_semanais.py:137,140` |
| D-3 | Um sexto. Caso de origem 120/6 = 20. | `ajustes_semanais.py:149,156` |
| D-4 | Divisor por dias trabalhados, multiplicador por repousos. Há ressalva sobre feriado e grade. | `ajustes_semanais.py:151-156` |
| D-5 | HE50 e HE100 das cotas, exclusão da dobra e folga, composição semanal e pendência separada. Há ressalva sobre a dedução por totais. | `ajustes_semanais.py:116-144` |
| D-6 | Uma perda semanal, inclusive diante de outra falta ou dúvida. Reflexo zero. | `ajustes_semanais.py:135-148` |
| D-7 | Dúvida preservada com causa e base conhecida. A falta decidida tem precedência. | `ajustes_semanais.py:135-147` |
| D-8 | SDF e ciclos excluídos. Ciclo misto identificado, com ressalva sobre SDF misto. | `ajustes_semanais.py:19-24,132-134` |
| D-9 | Horista identificado pela autoridade existente. Conta de um sexto e causa para regime antigo ou vínculo misto. | `ajustes_semanais.py:157-161` |
| D-10 | Semana vazia conservada, reflexo zero, nos casos cobertos pelo ensaio. | `test_v3_ajustes_semanais.py:213` |
| D-11 | Lavratura ampliada, publicação diária restrita à competência e publicação semanal acrescentada. Selo atualizado. | `diff_calculador.py:102-117`, `test_s5b_porta_unica.py:68,98` |
| D-12 | Cumprimento parcial. Há comparações de minutos com zero sem `sobra`. | `ajustes_semanais.py:119,141,144,151,156` |

### Ressalvas à troca ensaiada

- **D-12.** `if espera` e os dois `max(0, ...)` passam ao largo de `sobra`. A regra expressa exige sua aplicação nessas comparações. `app/ponto/calculador/ajustes_semanais.py:119,141,144`.
- **D-4.** A identificação do feriado em dia obrigatório consulta o desenho do template. Uma folga mensal de 6x1 coincidente com feriado pode ser excluída indevidamente dos repousos, pois o template sem folga semanal cadastrada responde `True`. `app/ponto/calculador/ajustes_semanais.py:153`, `app/escala/models.py:1096-1108`.
- **D-5.** A dedução da pendência e da rubrica própria ocorre por totais. Falta provar a combinação de HE diária pendente e HE semanal autorizada em trechos distintos. `app/ponto/calculador/ajustes_semanais.py:141-144`.
- **D-8.** Semana parcialmente SDF recebe a causa `SDF: parcela fixa`. A mistura deveria ser identificada expressamente. `app/ponto/calculador/ajustes_semanais.py:24`.

Mantive essas linhas conforme o anexo, por determinação de reproduzir exatamente x_4.

### RED-CERTO

Os três testes novos têm, respectivamente, 16, 10 e 9 linhas. Na BASE, o comando não chama a porta nova. O motivo esperado do vermelho é a asserção `o comando não responde o descanso da semana`, em `app/ponto/tests/test_v3_ajustes_semanais.py:59`. Execução local [nao verificado].

| RED | Mutante proposto |
|---|---|
| `test_RED_descanso_falta_e_abono`, linha 201 | Substituir a atribuição de `descanso` na linha 146 do motor por `descanso = None if duvida else 'conservado'`. A falta e a suspensão deixam de produzir perda. |
| `test_RED_reflexo_base_e_pendencia`, linha 217 | Trocar `q.origem not in ('folga','feriado')` por `q.origem != 'folga'`, na linha 118 do motor. F12 passa de base 150 para 450 e de reflexo 60 para 180. |
| `test_RED_fora_da_semana_e_horista`, linha 227 | Trocar `/6` por `/5` na linha 159 do motor. O horista de 2.400 minutos recebe 480 em lugar de 400. |

O selo da porta também cobra a chamada nova dentro de `_dia_e_pares_v3`. `app/ponto/tests/test_s5b_porta_unica.py:68-85`.

O ensaio fornecido em x_5 registra 14, 49 e 224 testes verdes e 22 mutantes derrubados. A correspondência individual dos mutantes k1–k22 com suas alterações está [nao verificado]. [nao verificado]

### Lacunas de cobertura e defeitos a plantar

| Lacuna | Trecho literal → troca |
|---|---|
| Cadastro variável dentro da semana | `cs[-1].parametros` → `cs[0].parametros`. Todos os dias do teste recebem o mesmo número de repousos. `ajustes_semanais.py:137`, `test_v3_ajustes_semanais.py:47`. | [nao verificado]
| Transmissão da lavratura real | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe o terceiro mapa dentro do captador. `diff_calculador.py:116`, `test_v3_ajustes_semanais.py:52-54`. | [nao verificado]
| Competência devolvida | `Descanso(*s[:3],descanso` → `Descanso(*s[:2],(12,1999),descanso`. A asserção verifica somente os campos posteriores à competência. `ajustes_semanais.py:162`, `test_v3_ajustes_semanais.py:199`. |
| Ordem de várias semanas | `return tuple(resposta)` → `return tuple(reversed(resposta))`, na função nova. O captador exige exatamente uma semana. `ajustes_semanais.py:163`, `test_v3_ajustes_semanais.py:59`. |
| Restos inferiores a um segundo | `if sobra(v) else 0` → `if v else 0`. Falta caso fracionário específico do reflexo. `ajustes_semanais.py:156`. |

Sobrevivência desses mutantes [nao verificado].

### Fechamento

- `except` novos = **0**.
- Fallback de fonte cadastral ou consulta novo = **0**. Existe a ressalva aritmética `len(trabalhados) or 1` e normalizações `or 0`. `app/ponto/calculador/ajustes_semanais.py:118,141,144,155`.
- Repetição, inversão da ordem dos mapas e ausência de consultas são cobradas em `app/ponto/tests/test_v3_ajustes_semanais.py:54-58` e `app/ponto/tests/test_v3_lavratura_dia.py:30`.
- As duas pendências reservadas à fatia 11 permanecem na base. `app/ponto/calculador/ajustes_semanais.py:89-108`, `app/ponto/calculador/lavratura_dia.py:88`.

Diff entregue na cópia, sem commit. Suíte, banco e aprovação final [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 20:28 · sessao 24896e332c8d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir cor e retorno do foco | onde: app/templates/core/_drawer_generico.html:108

**Bloqueios**

1. O Espelho de Ponto ainda mostra o crachá da falta em laranja fixo, embora o juiz entregue `cor_dia`. A regra continua descumprida nessa tela. `app/templates/ponto/espelho.html:206`, `app/ponto/services/espelho.py:336`.
2. A grade também muda a cor de atrasos e saídas antecipadas quando classificados como desconto integral. A regra exigia preservar as demais ausências. `app/colaboradores/services/calendario.py:939`, `app/ponto/catalogo/ausencias.py:90`, `app/folha/export.py:144`.
3. Fechar diretamente a gaveta do posto pelo X, após usar um controle interno, perde o foco. O fechamento só devolve foco quando encontra painel de colaborador ou ausência. `app/templates/core/_drawer_generico.html:108`, `:218`.
   - Na Gestão de campo, gravar e abrir a ficha também pode perder a origem: a atualização substitui os elementos da lista enquanto a ficha está aberta. `app/templates/core/partials/_supervisores_script.html:279`, `:730`.

**Conferências**

- O chip da grade aparece no calendário, na ficha, no diagnóstico e no relatório de furos. Todos recebem `cor_dia`. `app/colaboradores/services/calendario.py:997`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/templates/colaboradores/partials/painel_colaborador.html:177`.
- A borda hexadecimal com `66` é válida para toda cor da tabela do juiz. Para cor vazia, há fallback laranja. O teste cria falta aguardando, mas só confere a descontada e o atestado. `app/ponto/services/dia_decidido.py:46`, `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:224`.
- Abrir pelo nome ou cidade, abrir a ficha e fechar por Esc, inclusive após gravação, está provado. `app/colaboradores/tests/test_gaveta_da_ficha.py:91`, `:94`, `:98`, `x_5_placar.txt:1`.
- Trocar de posto passando a linha atualiza a origem com `preventScroll`. Rolagem efetiva e fechamento pelo fundo no navegador [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31`.
- `refazerTabela` preserva o botão, atualiza o nome e substitui o selo. Células sem botão seguem pela atualização comum. `app/templates/colaboradores/partials/_gaveta_posto_script.html:269`, `:275`.
- As dez correções de apóstrofo conferem. A mensagem chega como texto legível ao diálogo. Nenhum outro nome, razão social ou título cru foi encontrado na varredura. Cobertura universal [nao verificado]. `app/templates/core/_dialogo.html:190`, `app/colaboradores/tests/test_gaveta_da_ficha.py:114`.
- As conferências antigas foram preservadas no patch. Nenhuma alteração de consulta ou gravação encontrada no produto. Medição em produção [nao verificado]. `x_1_peca.patch:1`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:165`.
- **Prova:** 1.420 testes verdes e os 11 defeitos plantados detectados. `x_5_placar.txt:1-18`. [nao verificado]
- **Teto:** produto 23/25, teste 35/100, conforme numstat informado pelo construtor. Reexecução independente do numstat [nao verificado]. `x_7_construtor.md:29-32`. [nao verificado]

**Fila**

1. Contraste sobre branco: vermelho 4,83:1, laranja aberto 3,56:1, cinza 2,56:1. Conferir legibilidade das cores mais claras. `app/ponto/services/dia_decidido.py:46`.
2. Nome visível atualizado, mas atributos usados na busca e ordenação podem conservar o nome antigo. Limitação anterior à cura. `app/static/js/hasner-table.js:194`, `:238`.
3. Linha de 247 caracteres, ressalva do construtor fora do teto de linhas solicitado. `app/templates/colaboradores/editar.html:263`.

## 01/01 20:26 · sessao 25635dd98c26 · O280 · verificador · origem=Code

RESUMO: verde | familia 2 | fila 6 | proximo: registrar a família e abrir 9b e 11a | onde: app/ponto/calculador/lavratura_dia.py:99

**Os oito pontos da triagem**

1. Fechou. 6,999999 ÷ 7 = 0,999999857 s, abaixo de 1 s. Com 7 s, resulta 1 s. `pontualidade.py:73; test_v3_ajustes_semanais.py:65–68`.
2. Fechou. As duas pontas de 0,6 s somam 1,2 s e são conservadas. O resíduo é zero exato. `lavratura_dia.py:90–103; test_v3_lavratura_dia.py:146–149`.
3. Fechou. Duas noites de 0,6 s somam 1,2 s, acionando PR000573 e deixando a semana indeterminada. `ajustes_semanais.py:60–62,84–86; test_v3_ajustes_semanais.py:63–64`.
4. Fechou. Crédito de 0,5 s com trabalho indeterminado resulta em abono zero. `lavratura_dia.py:87; test_v3_lavratura_dia.py:160–161`.
5. Fechou. O excedente de 9/7 s é distribuído em 8/7 + 1/7 s. `ajustes_semanais.py:92–96; test_v3_ajustes_semanais.py:69–74`.
6. Fechou pela conta. Tolerado de 0,6 s e resto de 0,6 s permanecem escritos. `lavratura_dia.py:92–99; test_v3_lavratura_dia.py:156–159`.
7. Fechou. Trabalho de 0,6 s fica abaixo do limiar de conflito, mantendo a falta de 60 min. `lavratura_dia.py:72; test_v3_lavratura_dia.py:162–164`.
8. Fechou. Trabalho de 0,6 s resulta em extra zero. `lavratura_dia.py:88; test_v3_lavratura_dia.py:165`.

**Origem, precisão e partes**

- Origem de 13/01. Trabalho = 479,97999999999996 min. Subtraindo as duas pontas de 0,01 min, sobra 3,8653e-14 min, agora convertido em zero. Furo falso, nenhuma frase de identidade. O teste cobra zero exato. `lavratura_dia.py:90–104; test_v3_lavratura_dia.py:145–149`.
- O mínimo de um milionésimo resolve a origem. A hora reduzida pode produzir informação de 1/7 de microssegundo legal. Existência de resíduo diário verdadeiro abaixo do mínimo ou poeira acima dele em produção [nao verificado]. `noturno.py:77; lavratura_dia.py:90`.
- O primeiro teste alterado está certo. A jornada de 08:00:00,6 até 17:00:00,9, com pausa de uma hora, entrega 480,005 min. O teto do atraso é zero. `pontualidade.py:198–205; test_v3_lavratura_dia.py:152–153`. [nao verificado]
- O segundo reproduz a conta de 1,2 s, mas usa carga artificial de 480,01 min. O cadastro verdadeiro calcula previsto em minutos inteiros. A grade original com segundos ainda merece teste pela porta real. `escala/utils.py:2473–2516; cadastro.py:74–81; test_v3_lavratura_dia.py:156–159`.
- A limpeza conjunta apaga menos de um segundo em valor absoluto. Pode conservar poeira em outra parcela, conforme a família 2 abaixo. `lavratura_dia.py:96–100`.

**FAMILIA**

- **1. Trecho fisicamente vazio.** Semana 04–10/01/2027, CLT, carga 2.520 min, janela desativada. Segunda a quarta, batidas 08:00, 12:00, 13:00, 17:24. Quinta e sexta, grade 12:36–22:00, pausa 16–17. `x_6_leitura_anterior.md:19–24`.
- Quinta, HE recusada: 12:35:59.000001, 16:06, 17:06, 22:00:00.000001. Sexta, autorizada: 12:36:01, 16:06, 17:06, 22:00:01. Após distribuir 8/7 s, sobram 1/7 de microssegundo. O motor escreve trecho de duração física zero. A regra exige conservar o total sem trecho vazio. `ajustes_semanais.py:92–96`.
- **2. Abono com poeira.** 13/01/2027, CLT, grade 08–17, pausa 12–13, janela desativada, HE recusada. Batidas 08:01:00.600000, 12:07, 13:06, 16:59:59.400000. Declaração aprovada de 08:00 a 08:01, crédito de 1 min.
- Pela aritmética conferida, trabalho = 479,97999999999996 min, atraso líquido e antecipada de 0,6 s cada. O disponível resulta em 3,8644e-14 min de abono, preservado pela soma das parcelas. A regra pede abono zero. `pontualidade.py:190–205; lavratura_dia.py:86–99`. Execução integral do caso [nao verificado].
- A sonda chama as funções originais pelo comando de comparação e verifica tanto trechos positivos de duração zero quanto abono positivo abaixo de 1 s. `x_9_script_da_sonda.txt:79–112,180–240; diff_calculador.py:102–119`.
- Foram examinados 51.433 dias, 13.364 semanas e 194 trechos, com 1.028 pessoas completas por competência e zero ocorrências ou erros. As duas famílias podem seguir para a fila pelo critério do aval. `x_8_sonda_da_familia.txt:1–3; x_4_aval.txt:6–7`.

**Demais conferências**

- Laço finito. Com trechos válidos e fator positivo, cada consumo é positivo e limitado pela falta restante. A duração física pode zerar, conforme família 1. `ajustes_semanais.py:23–30,91–96`.
- Sete casas conferidas também sobre 12.480 min. Para ±0,999999 s e ±1 s, a comparação produz respectivamente 0, 0, +1 e −1. `pontualidade.py:73; test_v3_lavratura_dia.py:130–131`.
- Comparei todas as trocas de produto do x_2. Nenhuma mudança numérica fora da família identificada. Comparação integral em execução [nao verificado]. `lavratura_dia.py:72–104; ajustes_semanais.py:60,87–96`.
- Causa completa do turno aberto restaurada. Nenhuma conferência antiga retirada no x_2. `test_v3_ajustes_semanais.py:171–172; x_2_so_a_volta.patch`.

**Defeitos e teto**

- As duas curas passaram, com 18 e 273 testes. Os 25 defeitos plantados falharam. `x_5_placar.txt:1–27`. [nao verificado]
- x1/x2/x4/x5/x12 atingem os testes de fronteira e precisão. x7 atinge o saldo com poeira; x10, a pendência de 0,5 s; x13/x14, as dúvidas de extra e almoço. `x_5_placar.txt:3–12; test_v3_lavratura_dia.py:63–65,82–94; test_v3_ajustes_semanais.py:143`. [nao verificado]
- y1–y12 e z1–z3 têm testemunhas compatíveis com as respectivas alterações. Código dos mutantes e asserções individuais que falharam [nao verificado]. `x_5_placar.txt:13–27`.
- x3 agora cai pelo teste certo. 4 × 504 + 505 + 1/7 − 2.520 = 8/7 min, em um único trecho. `test_v3_ajustes_semanais.py:75–77`. [nao verificado]
- y8 agora cai pelo teste certo. 479,99 − 480,01 = −1,2 s, composto por tolerado de −0,6 s e resto de −0,6 s. Sem frase de identidade. `test_v3_lavratura_dia.py:154–155; lavratura_dia.py:101`. [nao verificado]
- Teto conferido por contagem das adições do x_2, 16/20 de produto e 43/45 de teste. Os cinco hashes dos arquivos coincidem. Nenhuma alteração proibida identificada no patch. `x_7_construtor.md:24–29; x_4_aval.txt:14–15`. [nao verificado]
- Fila total de seis pontos, os quatro anteriores mais as duas famílias. Hash do commit completo, igualdade do dinheiro e leitura final [nao verificado]. `x_6_leitura_anterior.md; x_4_aval.txt:7,16`. [nao verificado]

_3155 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
