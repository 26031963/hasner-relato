# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 05:01** · publicado em **02/01/2027 05:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 02/01 04:56 · sessao 09b7bb69a03b · - · - · origem=Ronald (tmux)

- **753 — JA FAZ.** O escritor exige lâmpada acesa para absolver por paridade. O passivo U103 entra pela porta administrativa com trilha, respeitando competência entregue. Pouso registrado em 16/11. (`app/chamados/services/materializacao.py:1684`, `app/chamados/services/validacao.py:347`, `app/docs/BACKLOG.md:2698`)
- **761 — FECHAR.** Guarda de validação ausente, mas a resposta automática preserva a validação anterior. Censo de 13/12 encontrou zero casos alcançáveis. (`app/chamados/services/disputa_emissao.py:1908`, `:1949`, `app/docs/BACKLOG.md:761`)
- **762 — LISTA AO DP.** Obra original substituída, PAR encerrada sem pouso. Corte posterior inclui expressamente os casos da MOTOR na lista ao DP e congela as fatias. (`app/docs/CORTES.md:1033`, `:1039`, `:3698`)
- **790 — ESPERA PALAVRA.** A regra vigente mantém o colaborador como dono quando há ação alcançável, mesmo vencida. Ronald precisa decidir se o administrador pode resolver o motivo sem resposta após o C9. (`app/docs/CORTES.md:898`, `app/chamados/services/tarefa_do_dia.py:848`)
- **796 — FECHAR.** Corte substituído pela justificativa que completa o previsto, com excesso na lista administrativa. A tolerância cadastrada segue sem consumidor. A cura financeira depende de autorização do motor. (`app/docs/CORTES.md:922`, `app/core/regua_cct.py:72`, `app/docs/BACKLOG.md:2585`)

Consultas detalhadas, exemplos, medidas e ressalvas encaminhados ao agente principal. Nenhuma consulta de produção ou escrita realizada.

## 02/01 04:56 · sessao 1e268c468e5b · - · - · origem=Ronald (tmux)

- 3508 → BACKLOG:3506, **FECHAR**. Triagem entregue 11/11 08:3x, 13/13. As identidades dos 13 casos e os dias não constam do raspado. Somente triagem pelo corte PROMPTS:2089.
- 3525 → BACKLOG:3523, **ESPERA PALAVRA**. Nascimento ainda não consulta C20 (chamados/models.py:3501-3720). A vida da pergunta respeita a tranca (chamados/juizes.py:1622-1635). Medidos 58 casos de três pessoas em 12/11. Registro sem construção PROMPTS:2170; juiz único CORTES:871. Atravessa PIRAMIDE.
- 3526 → BACKLOG:3524, **ESPERA PALAVRA**. Oito perguntas, acervo trancado. A reativação não reativa a escala (colaboradores/services/desligamento.py:340-365). Regra geral permanece por decidir; PROMPTS:2170.
- 3535 → BACKLOG:3533, **ESPERA PALAVRA**. 37 conflitos em 16/11 14:0x. C5 existe, porém possui outro universo e conta sem deduplicação (auditar_invariantes_chamados.py:1543-1583). Contrato apenas, PROMPTS:2406.
- 3553 → BACKLOG:3551, **FATIA DA CENTRAL-DE-ACAO-DEPOIS**, sujeita à palavra pelo registro CORTES:2129. F0 refeito BACKLOG:3544. Censo 17/12 concluído. O filtro por supervisor não modifica permissões (CORTES:4805-4815); continua o veto de área legítimo (chamados/utils.py:40-80, resolver_caso.py:486-493).
- 3555 → BACKLOG:3553, **JA FAZ** no caso col1032, 13/11 08:52. Print ainda pendente. Defeito lateral de seleção de EC permanece (api/views.py:915-972), já abaixo da régua, seis pessoas e 46 dias em 17/12 (BACKLOG:3554). Corte de registro PROMPTS:2212.

Sondas e detalhes das fontes encaminhados à raiz.

## 02/01 04:56 · sessao 6179812ac67e · - · - · origem=Ronald (tmux)

- **3580 (atual 3578), FECHAR a entrada independente.** O rótulo ainda mente, pois nenhuma idade é filtrada. O achado de texto cruza AEJ-GERADOR pelo arquivo do vigia, guardado até nova palavra. A D3 foi fechada com lista ao DP/admin. Teto de construção atual zero. `app/chamados/management/commands/vigiar_fio_morto.py:239-240`, `app/chamados/services/vigia_fio.py:881-902`, `app/docs/BACKLOG.md:2660,2940`, `app/docs/CORTES.md:4967-4970`.

- **3584 (atual 3582), JA FAZ ambos.** Push lê a espera real do lançamento e lote anuncia apenas CSV/ZIP. Pouso registrado às 03:15, f14753762. Medida anterior de 17/12, 25 chamados/12 pessoas em 90 dias, um chamado em 30 dias. Cliques no PDF [nao medido]. `app/docs/RELATO.md:4914`, `app/ponto/services/ausencia.py:1012-1014`, `app/ponto/services/dia_decidido.py:147-149`, `app/templates/relatorios/atestados_lote.html:46-47`.

- **3597 (atual 3595), FECHAR os seis itens como entrada de obra**, incorporando os achados medidos ao aviso de 03/01 da obra pousada. O horário pós-consumo, a trava longa, a perda de hora por remoção, a empresa oculta e o refazimento sem mudança persistem no código. A condição de pedido em aberto é equivalente nos dois leitores. O raspado mede 21/571 rodadas puladas, até 19 linhas refeitas, 1/8 competências atrasada, uma pessoa esperando conta, zero pessoas/preferências ocultas. `app/chamados/management/commands/consumir_eventos_celula.py:19-42`, `app/folha/management/commands/lavrar_retrato_folha.py:58,91-103,126-131,177-190`, `app/folha/views_retrato.py:163-177,216-218`, `app/chamados/reconciliador.py:1700`, `app/docs/BACKLOG.md:2848,3595`.

- **3613 (atual 3609), FECHAR os dois itens duplicados**, já incluídos acima. Teto original 160/260, duas voltas; terceira autorização 10/20 exclusivamente para espera da conta, já consumida. A próxima saída contratada é aviso de três dias, sem alteração de motor ou juiz. `app/docs/CORTES.md:4321-4327,4360,4560`, `app/docs/BACKLOG.md:2848,3609`.

Sondas por competência e empresa, modelos conferidos, foram encaminhadas ao agente principal. Histórico de execução pulada, trava e linha removida exige registro que os modelos atuais não conservam. `app/chamados/management/commands/consumir_eventos_celula.py:19-42`, `app/folha/models.py:447-464`.

## 02/01 04:55 · sessao 6e0d80165680 · - · - · origem=Ronald (tmux)

- **3426 — FECHAR.** Linha atual `app/docs/BACKLOG.md:3424`, absorvida pela fechada em `:1972`. A lavra inclui todo furo (`app/ponto/services/dia_pago.py:297-301,364-365`). Em 20/10 09:4x, 28 dias/24 pessoas. Em 26/10 21:4x, a sombra confirmou 16/16 vínculos encerrados na data correta e nenhum defeito estrutural (`app/docs/RELATO-ARQUIVO.md:49940-49943`). Corte de 26/10 preserva setembro (`app/docs/PROMPTS.md:1489`). Teto zero.
- **3436 — ESPERA !.** Linha atual `app/docs/BACKLOG.md:3434`. Quatro arquivos órfãos de 509.496 bytes em 18/10 07:06. Recusas novas limpam o arquivo recém-gravado (`app/ponto/services/ausencia.py:349-369,718-751`). O corte de 20/10 mantém os quatro nomeados e aguarda autorização após exportação de 21/10 (`app/docs/PROMPTS.md:1298,1300`). Localização do corte em CORTES.md [nao verificado]. Pessoas e dias dos órfãos não recuperáveis pelo vínculo `Ausencia.documento` (`app/ponto/models.py:808-812`). Teto zero até `!`.
- **3438 — FECHAR.** Linha atual `app/docs/BACKLOG.md:3436`. A causa da corrente vazia foi isolada (`app/config/crons.py:62-100`), e o dano passou a ter leitor independente de frescor (`app/folha/retrato_folha.py:1627-1644,1747-1754`, `app/folha/views_retrato.py:222-227`). Contador específico de corrente vazia permanece ausente [nao verificado]. Novas ocorrências [nao medido]. Corte de dezembro conserva o alarme (`app/docs/CORTES.md:2553-2564`). Teto zero.
- **3440 — FECHAR.** Linha atual `app/docs/BACKLOG.md:3438`, absorvida em `:1888`, pouso a391c6e4 em 25/10 10:19, 11 pessoas, 671 células, 330 dias ausentes → zero. Ambos escritores consultam a vigência (`app/ponto/portas/celula.py:307,1648-1664,1686-1690`), cujo juiz é `app/escala/alimentacao.py:221-243`, formalizado em `app/docs/CORTES.md:794`. Teto zero.

Sondas somente leitura e referências dos modelos encaminhadas ao agente principal. Dezembro/janeiro [nao medido].

## 02/01 04:54 · sessao 593efa43a0a4 · - · - · origem=Ronald (tmux)

- **754 — JÁ FAZ.** Matriz usa datas publicadas pelo retentor (`app/folha/views.py:710,728`). Preview conta dias (`app/folha/views.py:524`). Caso de teste com falta da saída às 17h de 05/10 e discordância em 07/10, dois dias publicados (`app/folha/tests/test_raiox_dias_deriva.py:124`). Pouso registrado em 13/12 (`app/docs/BACKLOG.md:754`).
- **756 — JÁ FAZ.** Juiz centralizado inclusive em lote (`app/colaboradores/services/desligamento.py:29`), leitores efetivos nas portas da API (`app/api/views_core.py:183,411`) e resumo (`app/inteligencia/resumo.py:63`). Pouso em 03/12. Quantidade de casos em produção [nao verificado] (`app/docs/BACKLOG.md:756`).
- **757 — FECHAR.** Zero desligados retidos em 13/12 (`app/docs/BACKLOG.md:757`). Contador ainda restrito a furo de espelho (`app/folha/fora_da_folha.py:162–187`). A lei manda encaminhar dias sem decisão como informativo ao DP (`app/folha/export.py:1447–1477`).
- **758 — FECHAR.** Zero mudanças na virada em 13/12 (`app/docs/BACKLOG.md:758`). Resíduo confirmado de dois relógios (`app/folha/fora_da_folha.py:143–145,341–357`). A correção remanescente já pertence à RC1-6-EXPORT-FILTRO-NO-JUIZ (`app/docs/BACKLOG.md:755`).

Consultas propostas e respectivas referências aos modelos já enviadas ao agente principal. Nenhuma consulta executada.

## 02/01 04:54 · sessao a2e125d2c92b · - · - · origem=Ronald (tmux)

- 751 — LISTA AO DP. Retirada e devolução de dia com rejeição legada ainda pode recriar aprovação. 18 candidatos, nenhuma sequência provada em 13/12. Preservação exige palavra do Ronald. `app/ponto/services/ausencia.py:1666–1678,1735–1748`, `app/docs/BACKLOG.md:751`.
- 777 — JA FAZ. Pedido válido sem comprovante entra em `aguardando_documento`; texto do PWA ainda diz obrigatório. `app/ponto/services/ausencia.py:649–663,1112–1130`, `app/templates/ponto/submeter_ausencia.html:50–52`.
- 778 — FECHAR. Mensageria ainda usa lista com status gravado, gestão usa juiz correto. 0 vencidos entre 28 períodos em 12/12. Reabre com 10 pessoas. `app/api/views_mensageria.py:921`, `app/ferias/services.py:256–268`, `app/ferias/views.py:37–39`, `app/docs/BACKLOG.md:778`.
- 779 — JA FAZ para texto e uma fração ≥14. ESPERA PALAVRA para mínimo de 5 nas demais, cura guardada, 0 irregularidades em 40 pessoas medidas em 13/12. `app/ferias/models.py:265–275,364–385`, `app/templates/ferias/agendar.html:10`, `app/docs/CORTES.md:892`, `app/docs/BACKLOG.md:806–807`.

Sondas e exemplos hipotéticos detalhados foram enviados à consolidação. Toda medida nova em 12/2026 e 01/2027 permanece [nao verificado].

## 02/01 04:54 · sessao 0aaa690ef8e6 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: resolver o começo da conta na virada da meia-noite | onde: app/ponto/livro_marcacao.py:66

**1. Decisões do pedido**

V-1, V-3, V-4 e V-5 foram cumpridas. V-2 tem uma falha na garantia de que a primeira chave representa o primeiro toque cronologicamente. Não há alteração nos gravadores no diff fornecido. `app/chamados/management/commands/vigiar_fio_morto.py:218`, `:304`, `:319`, `app/ponto/livro_marcacao.py:66`, `:76`, `app/ponto/tests/test_livro_da_marcacao.py:329`.

**2. BLOQUEIO — um dia inteiro pode ficar sem conferência**

O gravador captura `chegada` antes de construir a linha e entrar na transação de inserção. Duas requisições concorrentes podem ganhar chaves em ordem diferente da chegada. `app/ponto/livro_marcacao.py:24`, `:32`, `:38`.

Contraexemplo por leitura:

- A chega às 23h59 do dia 1 e demora a inserir.
- B chega às 00h01 do dia 2 e recebe a primeira chave.
- A recebe a segunda chave.
- O começo calculado será dia 3, embora exista toque recebido no dia 1.
- Uma batida sem toque no dia 2 será excluída da conta.

A inversão pode produzir falso zero quando atravessa a meia-noite. Dentro do mesmo dia, ela não altera o começo. Pelo critério cronológico de chegada, escolher a primeira chave só pode manter ou adiar esse começo. `app/ponto/livro_marcacao.py:59`, `:66-76`.

O próprio teste cria chegadas fora da ordem das chaves e confirma a escolha pela chave. Falta resolver a divergência entre essa escolha expressa em V-4 e a garantia cronológica de V-2. `app/ponto/tests/test_livro_da_marcacao.py:295-308`.

Ocorrência em produção [nao verificado].

**3. Livro vazio na primeira manhã**

Se ontem houve cinco batidas com canal, por exemplo, o vigia imprime `VFM|BATIDA_SEM_TOQUE=5 (esperado 0); nao alarma`. Isso inclui eventuais batidas anteriores à subida. `app/ponto/livro_marcacao.py:66-76`, `app/chamados/management/commands/vigiar_fio_morto.py:220`.

O ESTADO publica:

> **FORA DO ESPERADO** (carimbo inteiro): `batida_sem_toque` mediu 5 e o carimbo espera 0

O caminho é `bin/fio_estado.py:125`, `:192` → `bin/gerar_estado.py:242`, `:382` → `bin/relato.sh:53`.

É o comportamento deliberado de V-3. O valor efetivo da primeira manhã está [nao verificado].

**4. Alarme e falha da consulta**

Nenhum alarme de negócio novo. O placar também continua comparando somente suas duas chaves específicas. `app/chamados/management/commands/vigiar_fio_morto.py:88-89`, `:225-226`, `app/core/management/commands/pipeline_placar.py:148-149`.

Se a consulta levantar exceção, o vigia abortará antes do carimbo. O elo seguinte poderá ficar esperando o arquivo de fim e atingir seu prazo. Esse tratamento de falha já existia nas demais contas, inclusive na D4, imediatamente anterior à nova. `app/chamados/management/commands/vigiar_fio_morto.py:198-222`, `:293`, `bin/cron_run.sh:20-33`, `app/config/crons.py:1921`, `bin/encadeado.sh:92-97`.

**5. FILA 1 — custo crescente**

Em 365 dias, serão **401.500 toques**.

- A primeira chegada é buscada pela chave primária, com uma linha de resultado. `app/ponto/livro_marcacao.py:66`, `app/ponto/migrations/0084_livro_da_marcacao.py:17`.
- A contagem inteira executa cinco consultas. As duas que selecionam toques do dia podem percorrer a tabela inteira, totalizando até 803 mil linhas examinadas nessas duas passagens, pois o índice disponível começa por `colaborador_id`. `app/ponto/livro_marcacao.py:66`, `:77-98`, `app/ponto/models.py:137`.
- Plano efetivo, duração e impacto no prazo do vigia [nao verificado].

**6. Enxugamento dos testes** [nao verificado]

| Teste retirado | Conferência preservada | [nao verificado]
|---|---|
| Férias nas duas APIs | `app/ponto/tests/test_livro_da_marcacao.py:95-114` |
| Desligado e situação inválida | `app/ponto/tests/test_livro_da_marcacao.py:99-116` |
| Tipo inválido | `app/ponto/tests/test_livro_da_marcacao.py:101-118` |
| Corpo malfeito, ativo e férias | `app/ponto/tests/test_livro_da_marcacao.py:102-118` |
| Contagem normal, tipo trocado, canal nulo e vazio | `app/ponto/tests/test_livro_da_marcacao.py:339-348` |

As retiradas de `_modelo()` também preservam sua conferência pelo caminho de `_toques()`. `app/ponto/tests/test_livro_da_marcacao.py:62-70`, `:250`, `:289`.

A retirada da simulação da migration está correta. A BASE consultava `applied`, independentemente da existência de toques. Com migration registrada, o subcaso de livro vazio exige `comeco=None` e falha. Sem migration registrada, o subcaso seguinte exige um começo definido e falha. O RED permanece por construção. `app/ponto/tests/test_livro_da_marcacao.py:90`, `:329-338`. Execução efetiva na BASE após a retirada [nao verificado].

**FILA 2.** A prova x_5 registra a morte do mutante que escolhe o último toque, enquanto x_4 propunha ordenar por `chegada`. O teste distingue também essa segunda troca, mas sua execução específica está [nao verificado]. Os mutantes de alarme e importação no topo produziram erros, sem a demonstração da asserção específica que os derrubou. `app/ponto/tests/test_livro_da_marcacao.py:295-308`, `app/core/tests/test_fio_mudo_placar.py:165-175`.

**7. Dados pessoais**

Nas saídas novas, somente datas, totais e motivos agregados. Nenhum nome, CPF ou identificador de colaborador. `app/ponto/livro_marcacao.py:89-98`, `app/chamados/management/commands/vigiar_fio_morto.py:220-222`, `:319`.

O carimbo anterior já contém identificadores de colaboradores e datas no bloco `alcance`. Isso precede a peça. `app/chamados/services/vigia_fio.py:635`, `app/chamados/management/commands/vigiar_fio_morto.py:322`.

**8. FILA 3 — mensagem do commit** [nao verificado]

A frase «as contas vão para o estado da casa» é imprecisa. A segunda conta fica no stdout e no bloco informativo do carimbo. O ESTADO publica somente a primeira quando diverge de zero. `app/chamados/management/commands/vigiar_fio_morto.py:221`, `:319`, `bin/fio_estado.py:125`, `:192`.

O aviso de sete dias previsto no aval permanece uma obrigação posterior à subida [nao verificado].

**9. Tetos**

A contagem da sessão é compatível com o diff fornecido.

| Categoria | Conta | Total |
|---|---:|---:|
| Produto | 199 − 2 + 8 | **205/240** |
| Teste | 370 − 20 + 19 | **369/370** | [nao verificado]

Fontes das mudanças: `app/ponto/livro_marcacao.py:66`, `app/chamados/management/commands/vigiar_fio_morto.py:218`, `app/ponto/tests/test_livro_da_marcacao.py:348`, `app/chamados/tests/test_e4a2_c5_memoria.py:146`, `app/chamados/tests/test_o261_vigia_fio.py:1000`, `app/core/tests/test_fio_mudo_placar.py:165`.

A cópia não contém o histórico Git acessível. A recontagem independente contra o estado anterior ao livro está [nao verificado].

Uma janela de leitura do vigia excedeu o limite da dieta, abrangendo as linhas 75 a 233. Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 02/01 04:53 · sessao d4bf24bad630 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: sessão registrar o corte e conferir a trava | onde: bin/tests/test_juiz_novo_tem_corte.sh:81

1. **Decisões do x_1.** L-1 a L-6 cumpridas. L-7 está pendente. O corte foi autorizado no x_2 e consta no código, mas a busca literal no CORTES.md e no CORTES.json não o encontrou. A trava exige esse registro para permitir o pouso. Cabe à sessão completar a documentação. `app/core/juizes.py:361`, `bin/tests/test_juiz_novo_tem_corte.sh:47`, `bin/tests/test_juiz_novo_tem_corte.sh:81`.

2. **As cinco retiradas.** Três participam de decisões operacionais relevantes.

   - `abono_oferecido_no_dia` condiciona a autorização de gravar uma ausência aprovada. `app/ponto/services/veredito_celula.py:552`, `app/ponto/services/veredito_celula.py:654`.
   - `lembrete_fim_turno` condiciona a abertura de chamado e justificativa no marco crítico. `app/ponto/management/commands/processar_alertas_turno.py:118`, `app/ponto/management/commands/processar_alertas_turno.py:316`.
   - `turno_aberto_ha` alimenta a decisão de escalada e nascimento de chamado. `app/ponto/management/commands/processar_alertas_avancados.py:63`, `app/ponto/management/commands/processar_alertas_avancados.py:129`.

   As retiradas foram expressamente autorizadas. Pelo diff do x_3, os leitores operacionais permanecem intactos. Os consumidores da lista geral encontrados são estruturais. A classificação de mão única depende das famílias de fechamento, célula, exportação e holerite, e nenhum dos cinco pertencia a elas. `bin/mao_unica.py:27`, `bin/mao_unica.py:145`, `app/core/mapa/contrato.py:158`.

3. **Veto humano.** Corpo preservado pelo diff do x_3. As cinco ligações existem.

   | Ligação | Prova |
   |---|---|
   | K9 | `app/ponto/services/fechamento.py:2078` |
   | K10 | `app/ponto/services/fechamento.py:2094`, `app/ponto/services/fechamento.py:1905`, `app/ponto/services/fechamento.py:1925` |
   | F6 | `app/ponto/services/fechamento.py:2111` |
   | Janela da competência | `app/ponto/services/fechamento.py:2021`, `app/ponto/services/dia_pago.py:800` |
   | Tranca | `app/ponto/services/fechamento.py:2085` |

   Nenhuma ligação faltante identificada. O selo confere declarações contra as arestas efetivas. `app/core/juizes.py:2072`, `app/core/tests/test_piramide_dos_juizes.py:77`.

4. **Tranca.** Resposta equivalente em todos os estados examinados.

   | Estado | Resposta | Consultas por função |
   |---|---|---:|
   | Sem empresa | Aberta | 0 |
   | Trancada | Trancada | 1 |
   | Reaberta | Aberta | 1 |
   | Trancada novamente | Trancada | 1 |

   A nova tranca limpa `reaberto_em`, exatamente o campo consultado pela autoridade comum. `app/ponto/services/fechamento.py:1797`, `app/ponto/services/fechamento.py:1825`, `app/ponto/services/fechamento.py:1849`. Execução específica da segunda tranca no x_5 [nao verificado].

5. **Limites.** Nenhum ampliado. O limite de F6 caiu de 22 para 11 sítios, de 27 para 14 chamadas. O texto novo corresponde ao ramo que consulta F6 diretamente. Os demais caminhos atravessam o veto agora declarado. `app/core/juizes.py:1911`, `app/core/juizes.py:2078`, `app/core/juizes.py:2178`, `app/chamados/services/materializacao.py:960`. O censo fornecido no x_4 registra 221 → 216 composições, 33 → 32 limites, 254 → 248 arestas e zero ciclos.

6. **Datas.** As perguntas estão corretas. A data declarada vem da chave do catálogo. O dia do fato prioriza a célula e admite outros degraus. Nenhum leitor foi alterado no diff fornecido. `app/core/juizes.py:111`, `app/chamados/catalogo/modulos.py:241`, `app/chamados/juizes.py:92`.

7. **Testes.** O x_5 comprova quedas pelos motivos esperados para consulta duplicada, carimbo errado, camada, retorno dos dois juízes plantados, composição e perguntas antigas. Os controles de `cobranca_orfa` e divisão de auxiliar estão preservados. `app/ponto/tests/test_marco_da_competencia.py:54`, `app/core/tests/test_piramide_dos_juizes.py:52`, `app/core/tests/test_piramide_dos_juizes.py:90`, `app/core/tests/test_piramide_dos_juizes.py:347`. RED efetivamente executado contra a BASE [nao verificado].

8. **Fila 1 — mensagem do commit.** É falsa a generalização de que as cinco funções respondem apenas para uma tela ou aviso. Particularmente, a oferta de abono condiciona a gravação no servidor. Corrigir a descrição, preservando a retirada autorizada. `app/ponto/services/veredito_celula.py:548`.

9. **Tetos.** Pelo numstat do x_3, produto **31/60**, teste **60/60**, excluídos os mapas gerados. Conferência independente do numstat [nao verificado]. [nao verificado]

Impacto efetivo em produção [nao verificado].

## 02/01 04:03 · sessao 9a0f0bbd438f · ENTRADA-LOTE76-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255

Usei o anexo transcrito no pedido. O arquivo `x_1_linhas.md` não estava presente. Hash Git da cópia [nao verificado]. A numeração do BACKLOG está deslocada uma linha após o item 2153.

**Sondas propostas, nenhuma executada.** Para cada competência `(m,a)` em `[(12,2026),(1,2027)]`, usar `universo_da_competencia(m,a)` e, para cada colaborador `c`, `i,f=janela_fechamento(m,a,c.empresa)`. `D` são os dias dessa janela até 02/01/2027. Acumular o conjunto `P` de pares `(colaborador_id,dia)` e retornar `len({p[0] for p in P}),len(P)`. Fonte: `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`. Exemplos hipotéticos abaixo servem para conferir a regra, sem afirmar ocorrência em produção.

## Entrada de obra

- **2153 — LASTRO-FOLGA.** A premissa caiu. Em 17/12, 83 de 89 registros estavam catalogados. Hoje, uma folga em 12/12 às 07h recebe faixa folga. O catálogo vivo suplanta as choices antigas. A LASTRO-FAIXA absorveu a precedência. Teto zero. `app/ponto/models.py:588`, `app/ponto/catalogo/ausencias.py:269`, `app/ponto/precedencia.py:76`, `app/docs/BACKLOG.md:2301`.
  Sonda: `P.update((c.pk,d) for u in _ausencias_da_janela([c.pk],i,f).filter(tipo='folga') for d in D if _cobre_dia(u,d))`. Separar `u.tipo not in vigente(fresco=True)` e `faixa_de(u.tipo)!='folga'`. Janeiro [nao medido]. `app/ponto/precedencia.py:104`, `app/ponto/precedencia.py:291`, `app/ponto/models.py:776`.

- **2282 — REGENERA-TOMA-CELULA.** Ainda erra pelo código. Exemplo em 12/12, vínculo 101 prevê 07h–19h, vínculo 102 prevê 19h–07h. Ambos cobrem o dia. Regenerar pelo 102 pode substituir a célula do 101, embora a juíza privilegie a geradora. Peneira 19/12: novembro 2/54, dezembro 3/31. Lista ao DP. Cruza PIRAMIDE e dado de vínculo. Cura exigiria !. `app/ponto/portas/celula.py:359`, `app/escala/alimentacao.py:248`, `app/docs/BACKLOG.md:2281`, `CLAUDE.md:131`.
  Sonda: para `x in CelulaDia.objects.filter(colaborador=c,data__in=D,origem='gerada')`, obter `E=list(EscalaColaborador.objects.filter(colaborador=c).filter(q_vinculo_cobre_a_data(x.data)))` e `j=vinculo_do_dia(c.pk,x.data,E,{(c.pk,x.data):x})`. Contar quando `j` existe, outro vínculo de `E` difere de `j` e a competência permite regeneração. `regeneracoes__gt=0` e `dna_anterior` permitem examinar regravações. Intenção histórica [nao verificado]. `app/escala/models.py:1130`, `app/escala/models.py:1982`, `app/escala/alimentacao.py:235`, `app/folha/export.py:772`.

- **2283 — FERIADO-PREVISTO-EM.** O trecho antigo mudou. O signal chama `invalidar_previsto`, que protege competências guardadas. Exemplo: marca alterada em 15/12 às 07h, mensal entregue com carimbo de 14/12 às 18h, permanece com esse carimbo. Concorrência com entrega ainda é saldo. Corte PREVISTO-DOIS-INVALIDADORES de 18/12 libera dois invalidadores e manda esperar caso real medido para o restante. Cruza PIRAMIDE, `fechamento.py`; novo toque em competência exportada exige !. `app/escala/signals.py:138`, `app/ponto/services/fechamento.py:2118`, `app/docs/CORTES.md:1097`.
  Sonda: `FechamentoMensal.objects.filter(mes=m,ano=a,previsto_em__isnull=True).select_related('colaborador__empresa')`, separar pelo juiz `competencia_entregue(o.colaborador.empresa_id,m,a)`. Conta pessoas e mensais suspeitas. O campo não identifica os dias nem a causa histórica da invalidação. Dezembro/janeiro [nao medido]. `app/ponto/models.py:479`, `app/folha/export.py:731`.

- **2291 — RAZAO-DA-SOBRA, itens 2–4.** Pousada em `c45e9d33a`. A sobra individual recebe instante e razão. Exemplo: uma marca às 08:05 de 12/12, em folga, recebe `TRABALHO_EM_DIA_SEM_TRABALHO`. Os dois juízes foram autorizados em 03/12. O corte ESPELHO-ONLINE liberou rejulgar competências 11–12, com lista ao DP e sem TXT de reposição. Teto zero. `app/escala/orfa_classe.py:78`, `app/docs/CORTES.md:1016`, `app/docs/CORTES.md:1020`.
  Sonda: `P.update((c.pk,x.data) for x in CelulaDia.objects.filter(colaborador=c,data__in=D) if medir_razoes_sobras([x])['sobras_sem_razao']>0)`. Dezembro/janeiro [nao medido]. `app/ponto/services/cartorio.py:822`, `app/escala/models.py:2081`.

- **2291 — PONTA-PEQUENA, itens 1–3.** Item 1 aplicado em 24/11, +136/+38/+7 decisões, competência 11 com diferença zero no mensal. Itens 2–3 têm K6 e vigia. Exemplo: saída prevista 18h, real 18:09, limite 15 minutos. Após encerramento do turno, a recusa registra 9 minutos. Cruza fechamento e PIRAMIDE. Teto zero. `app/docs/BACKLOG.md:2290`, `app/ponto/portas/he.py:326`, `app/ponto/services/vigia_de_hora.py:88`.
  Sondas: item 1, `DecisaoHE.objects.vigentes().filter(colaborador=c,data__in=D,origem='sistema',estado='nao')`. Itens 2–3, contar `d in D` quando `motivo_de_nao_decidir(c,d,agora) is None` e `0<minutos_do_dia(c,d,agora)<=c.empresa.limite_decisao_he_min`. Isso exclui decisão vigente e turno ainda aberto. Dezembro/janeiro [nao medido]. `app/ponto/models.py:1348`, `app/ponto/services/ponta_pequena.py:39`.

- **2291 — FT, item 3.** Já inclui `periodos_ft` no juiz de turno aberto. Exemplo: FT com entrada 07h de 12/12 e saída ausente, um turno aberto descontada a eventual sobra. A lista nominal exigida em 04/12 [nao verificado]. `app/ponto/services/fechamento.py:1291`, `app/docs/BACKLOG.md:2290`. Sonda: obter `r=autoridade_do_periodo(c,i,f).resultado`, selecionar `p in r.periodos_ft` com `p.turno_aberto`, contar `(c.pk,r.dia_da_jornada[id(p)])`; confrontar com `dia_aberto_descontada_a_sobra` e `FechamentoMensal.turnos_abertos`. `app/ponto/services/espelho.py:1057`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/models.py:455`.

- **2317 — ESPURIA-TELA.** Classe, palavra, ícone de quem decidiu e porta da HE já leem o juiz. Restam identificação completa da origem da ausência e card de feriado. Exemplo hipotético em 25/12, 07h, feriado sem batida, previsto ou ausência: classe feriado, mas card pode faltar. Medida antiga 72 ESTRUTURA_DINHEIRO, 200 dias/303 lâmpadas, data exata [nao verificado]. Cruza PIRAMIDE e PILULA, `espelho.py` e `calendario.py`. Saída simples; saldo sem dano atual medido fecha a entrada. `app/ponto/services/espelho.py:304`, `app/templates/ponto/espelho.html:181`, `app/docs/BACKLOG.md:2316`, `app/docs/BACKLOG.md:2533`.
  Sonda: `ds=espelho_do_colab(c,hoje,i,f,agora=agora,modo_gestor=True,periodo_exato=True)['dias']`; chamar `montar_semanas(ds,hoje,colaborador=c,agora=agora)`. Contar dias com `classe_dia` e `not tem_card`, e separadamente `he_estado=='sem_decisao'` com algum `h['sentido']=='dia'` em `he_fora_da_janela`. Para origem, conferir `Ausencia` pelo `ausencia_decidida_id`, `registrado_por_id` e `chamado_origem_id`. Classificação completa da origem [nao verificado]. `app/ponto/services/espelho.py:167`, `app/ponto/services/espelho.py:979`, `app/ponto/models.py:814`.

- **2343 — ESMERIL-SEM-POLITICA.** Ainda diverge. Chamado hipotético silenciado até 14/12 às 12h, às 12:01 entra na fila mas recebe HISTORICO e pode desaparecer da lista padrão. A regra temporária manda retornar à fila. Sem caso real medido, fecha entrada; eventual cura pertence à PIRAMIDE/CENTRAL, sem motor ou migration. `app/chamados/services/painel.py:193`, `app/chamados/services/verbos.py:48`, `app/chamados/models.py:102`, `app/docs/BACKLOG.md:2342`.
  Sonda: `q=qs_na_fila(agora=agora); v=particionar_verbos(q,agora=agora)['mapa']`; contar `(ch.colaborador_id,dia_do_fato(ch))` quando `v[ch.pk]==HISTORICO` e o dia pertence a `D`. Parâmetros `data_ini,data_fim` de `chamados_sem_dia_do_fato` continuam sem consumo; `chamados_sem_dia_do_fato()` conta o universo sem data, portanto dias por competência [nao verificado]. L-111. `app/chamados/services/juizes_do_dia.py:75`, `app/docs/LEIS.md:139`.

- **2363 — ABONO-X-SAIDA-ANTECIPADA.** Principal curado. Teste escrito com saída 15h em 10/10, abono 17h–19h, produz 120 minutos de antecipação devida. Medida de 26/11: novembro 5/9/22,23h; dezembro 2/2/3,74h. Em 03/12, 9 pares adicionais, +1442min; adjudicação final [nao verificado]. Corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO, `app/docs/CORTES.md:922`. O aval ampliado consta em `app/docs/PROMPTS.md:3442`. `app/ponto/motor_calculo_v2.py:1346`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:137`, `app/docs/BACKLOG.md:2362`.
  Sonda da cura: comparar duas leituras de `autoridade_do_periodo(c,i,f).resultado`, a segunda com `patch.object(MotorBase,'_parciais_do_dia',return_value=[])` apenas em memória. Somar `minutos_saida_antecipada` por `dia_da_jornada[id(p)]`, contar diferenças e minutos. Conferir `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor',data=d)`. Janeiro [nao medido]. `app/ponto/motor_calculo_v2.py:1442`, `app/ponto/models.py:341`.
  Saldo D+1: jornada 19h–07h, saída 01h, abono 01h–03h lançado no dia seguinte. V2 dá 360, devido 240 minutos. Já triado como BO fechado, reabre com caso. Sonda mínima: `Ausencia.objects.filter(colaborador=c,status='aprovada',data__range=(i,f+timedelta(days=1)),hora_ini__isnull=False,hora_fim__isnull=False)`, confrontar as saídas D+1 dos períodos reais com `_minutos_da_ponta_cobertos`. Exatidão da atribuição ao turno [nao verificado]. Destino O280; V2 exigiria !. `app/ponto/credito_parcial.py:29`, `app/ponto/motor_calculo_v2.py:1456`, `app/docs/BACKLOG.md:1358`, `app/ponto/calculador/periodo.py:473`.

- **2441 — CERCA-DO-DEV.** O registro existe nas duas fontes, incluindo CPUs 4–7 e reversão 0–7. Saldo é medição, liberada em 07/12 às 14:33. P95 e recusas [nao medido]. Não há modelo de pessoa/dia para isso. Sonda mínima nos dois intervalos de 24h em torno de 06/12 14:33: série `GET /health/ -> 200`, excluir `ua=hasner-portao-codex`, ordenar latências, colher `n`, elemento `ceil(0.95*n)` e contar recusas `health_lento`. Corte literal no CORTES [nao verificado]. Teto zero, proibição de alterar cerca e containers. `app/docs/INFRA.md:14`, `.claude/skills/infra-operacional/SKILL.md:14`, `bin/codex_pergunta.sh:787`, `app/docs/BACKLOG.md:2440`.

- **2682 — TELA-DIZ, itens i–ii.** Fechada e arquivada em 18/12. Teste escrito: 13/12 às 08:03, toque E, servidor S; tela mostra “Saída registrada às 08:03”. Duplicidade e intervalo mostram o motivo retornado. Teto zero. Cruza AEJ se alterar registro de toque. `app/templates/ponto/bater_ponto_v2.html:167`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:92`, `app/api/views_core.py:802`, `app/docs/BACKLOG.md:2681`.
  Sonda de candidatos em janeiro: `ToqueMarcacao.objects.filter(colaborador_id=c.pk,canal='pwa',hora_lida__isnull=False).filter(Exists(Batida.objects.filter(colaborador_id=OuterRef('colaborador_id'),timestamp_dispositivo=OuterRef('hora_lida')).exclude(tipo=OuterRef('tipo'))))`, contar pela data local de `chegada`. Texto efetivamente exibido e dezembro [nao verificado]. `app/ponto/models.py:120`, `app/ponto/livro_marcacao.py:67`.

- **2688 — RELOGIO-FORA-DA-BORDA.** Há defaults de relógio, mas os chamadores examinados injetam a data. Teste escrito em 10/01/2026 julga 05/01 dentro da janela e 05/06/2025 fora. Erro atual [nao verificado]. Sonda mínima AST e repetição da mesma chamada atravessando meia-noite com instante fixado. Modelo que guarde o relógio usado pela função [nao verificado]. Cruza PIRAMIDE, `chamados/juizes.py:676` e `ponto/turnos.py:2195`. Corte de 29/12 mantém 19/20 e libera auditoria; nova fatia somente com palavra. Teto não concedido. **Ronald autoriza agora a catraca de relógio como instrumento pós-20?** `app/docs/LEIS.md:152`, `app/chamados/tests/test_e4a_relogio_injetado.py:1`, `app/docs/CORTES.md:3746`.

- **2702 — GRADE-MESTRA e PLACAR.** Feita pelo aval GRADE-FONTE-EM-DADOS. A fonte é o JSON e o Markdown deriva dele. Em 13/11, 1.143 linhas = 456 obras + 548 complementos + 139 obsoletas. Correção de 31/12 já materializada para AEJ-GERADOR. Sonda `python3 bin/placar_grade.py --conferir app/docs/GRADE-MESTRA.json`. Pessoas/dias inaplicáveis. Teto zero. `app/docs/PROMPTS.md:3495`, `app/docs/GRADE-MESTRA.md:2`, `app/docs/GRADE-MESTRA.json:471`, `bin/placar_grade.py:520`, `app/docs/CORTES.md:4982`.

- **2746 — MSG-1.** MSG-0 unificou justificativas; abertura web e API ainda têm caminhos distintos. Exemplo hipotético em 16/12 às 09h, uma cobrança viva e novo pedido sobre o mesmo dia: pode nascer outro chamado; regra pede “E sobre isto?”. Sonda `ChamadoColaborador.objects.filter(colaborador=c)` e contar `d=dia_do_fato(ch,fortes=True)` em `D` quando `eh_solicitacao(ch)` e `cobranca_viva_do_dia(c,COBRANCAS_DO_TURNO,d,excluir=ch)`. Intenção da mensagem no instante do envio [nao verificado]. Cruza PIRAMIDE e CENTRAL/Resolver. Corte 25/12 conserva registro, sem abrir construção. **Autoriza MSG-1 após E4C D05 e RAIZ F1, junto à dona?** `app/chamados/views.py:212`, `app/api/views.py:2062`, `app/chamados/juizes.py:2494`, `app/docs/CORTES.md:2056`.

- **2746 — MSG-2.** Pousada em 25/12 na forma Avisos e Chamados. Uma pergunta pendente às 09h gera Avisos 1, com formulário na página. Sonda `consulta_do_app(c)['pendentes']`, contar os dias pelo `_dia_de_turno_da_pergunta`. Histórico de exibição [nao verificado]. Duas voltas autorizadas, teto atual zero. `app/templates/core/dashboard_colaborador_v2.html:70`, `app/chamados/services/pergunta_no_app.py:76`, `app/docs/CORTES.md:2046`.

- **2746 — MSG-3.** Servidor pronto para Android 35, com a mesma conta de Avisos. Android 34 e iPhone foram preservados por corte de 25/12. Exemplo: uma pergunta às 09h, contador servidor 1; apresentação nativa [nao verificado]. Sonda de volume `PerguntaDisputa.objects.filter(colaborador=c,respondida_em__date__in=D).values_list('colaborador_id','respondida_em')`, contar dia local. Uso por versão e dano [nao verificado]. **Autoriza ampliar a fase nativa após confirmar o app 35?** `app/api/painel_do_app.py:40`, `app/chamados/models.py:3062`, `app/docs/CORTES.md:2052`.

- **2746 — MSG-4.** Continua ideia registrada. Transcrição de foto/áudio com confirmação ainda exige decisão de produto. Caso real, horário, número e impacto [nao medido]. Sonda de volume `FollowupChamado.objects.filter(chamado__colaborador=c,autor_tipo='colaborador',criado_em__date__in=D)`; intenção de enviar mídia não registrada. Cruza porta de chamados. **Autoriza iniciar MSG-4 depois de medir os pedidos de mídia?** `app/docs/PROMPTS.md:2105`, `app/chamados/models.py:1892`, `app/docs/BACKLOG.md:2745`.

- **2762 — DATA-EVENTO-CRU.** As duas chaves JSON continuam lendo a data crua. Conversa criada em 12/12 às 09h pode informar 12/12 como fato, enquanto o juiz responde `None`. Medida de 19/12: novembro 1/1, dezembro zero; janeiro [nao medido]. Peneira manda lista ao admin. Cruza PIRAMIDE, `chamados/juizes.py`; teto zero. Registro sem construir de 11/11 no PROMPTS; literal no CORTES [nao verificado]. `app/api/views.py:1175`, `app/api/views_mensageria.py:584`, `app/chamados/juizes.py:373`, `app/docs/PROMPTS.md:2115`, `app/docs/BACKLOG.md:2761`.
  Sonda: `P.update((c.pk,p.data_evento) for p in PerguntaDisputa.objects.filter(colaborador=c,conversa=True,data_evento__in=D) if p.data_evento!=_dia_de_turno_da_pergunta(p))`. Conta candidatos à troca de sentido; consumo efetivo pelos leitores [nao verificado]. `app/chamados/models.py:3030`.

- **2861 — F3-BECO-2.** Item 1 anterior pousado em 05/11. O juiz continua sabendo distinguir cobrança morta e emitir pela porta existente, sujeito aos vetos. Nos colabs 346 e 610, dias 03–04/11, a cobrança virou furo; horário e número total de pares [nao verificado]. Lista ao DP. Cruza cartório e chamados, PIRAMIDE. Nenhuma volta nova. `app/docs/BACKLOG.md:2859`, `app/docs/BACKLOG.md:2860`, `app/ponto/supra_juiz.py:442`, `app/ponto/services/cartorio.py:2085`, `app/docs/PROMPTS.md:1866`.
  Sonda: para `x in CelulaDia.objects.filter(colaborador=c,data__in=D)`, verificar `'FURO_COM_COBRANCA_MORTA' in (julgar_celula(c,x.data,agora=agora,apply_=False,forcar=True) or {}).get('cods',{}).get(x.data,[])`. Separar o veredito guardado com `protestos__contains=['FURO_COM_COBRANCA_MORTA']`. Dezembro/janeiro [nao medido]. `app/ponto/services/cartorio.py:2423`, `app/escala/models.py:2073`.

- **2958 — DATA-DIGITADA.** Pousada em 29/12. O caso de 28/12, oito números digitados e um aceito, recebe o componente comum que espera data válida e saída do campo/Enter. O Salvar espera a projeção. Histórico, Atividades e De/Até da Resolver usam o componente. Teto 60 linhas de produto, 120 de teste e uma volta, consumido. `app/templates/core/_data_digitada.html:1`, `app/templates/colaboradores/partials/_fase_12x36.html:91`, `app/templates/chamados/resolver.html:43`, `app/docs/CORTES.md:3361`, `app/docs/RELATO.md:29658`.
  **Parte 2:** o Dia a dia foi absorvido pela peça 4 da CENTRAL-F5, pousada em 01/01. O campo já chama o componente comum. **Saldo Enter/seta:** em 28/12, digitar 15/12/2026, Enter e seta do mês podia restaurar a data anterior. Reprodução atual [nao verificado]. Corte MANHA-SEIS-RESPOSTAS, item 2, mandou subir sem outra volta e deixar o saldo sem vez. **Autoriza outra volta apenas para o Enter seguido da seta?** `app/templates/core/partials/_painel_campo_dia.html:9`, `app/docs/CORTES.md:3767`, `app/docs/CORTES.md:4873`, `app/docs/RELATO.md:32580`. Sonda de volume: `EscalaColaborador.objects.filter(colaborador=c,data_inicio__in=D).values_list('colaborador_id','data_inicio','data_ancora')`. Teclas e data pretendida não registradas, dano efetivo [nao medido]. `app/escala/models.py:1130`.

- **3123 — HE-DECIDE-SO-DA-EMPRESA.** Falta a conferência de alcance da conta. Em cenário de teste em 12/12 às 18h, uma decisão fora do alcance deveria gerar zero gravações. A porta verifica a ação, mas não confere a empresa. A lista de HE também usa `empresas_visiveis()` sem argumento da conta. Medida 27/12: zero em 1.274 decisões de 90 dias; 26 contas, cinco recortadas. O corte remete à ENTRADA e a decisão cabe ao Ronald. Toca o escritor de HE, que relavra fechamento. `app/ponto/views.py:512`, `app/ponto/views.py:934`, `app/ponto/portas/he.py:206`, `app/docs/CORTES.md:2703`, `app/docs/BACKLOG.md:3122`.
  Sonda do alcance atual: `P.update((c.pk,d.data) for d in DecisaoHE.objects.filter(colaborador=c,data__in=D,origem='admin',decidida_por__isnull=False) if not get_colaboradores_visiveis(d.decidida_por).filter(empresa_id=c.empresa_id).exists())`. A decisão guarda o último autor; o acesso histórico exato [nao verificado]. `app/ponto/models.py:1380`, `app/colaboradores/mixins.py:243`. **Autoriza fechar a porta de decisão pelo alcance da conta?**

## Fecho

| Linha anexo | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 2153 | Folga e faixa | JA FAZ | Faixa correta e catálogo vivo | app/ponto/precedencia.py:76 |
| 2282 | Célula | LISTA AO DP | Três pessoas em dezembro | app/docs/BACKLOG.md:2281 |
| 2283 | Feriado | JA FAZ | Invalidador protege competência guardada | app/ponto/services/fechamento.py:2118 |
| 2283 | Concorrência | FECHAR | Corte exige ocorrência real medida | app/docs/CORTES.md:1097 |
| 2291 | Razão e instante | JA FAZ | Juiz individual pousado | app/docs/CORTES.md:1020 |
| 2291 | Ponta 1 | JA FAZ | Decisões aplicadas | app/docs/BACKLOG.md:2290 |
| 2291 | Ponta 2 | JA FAZ | Recusa pela porta | app/ponto/portas/he.py:326 |
| 2291 | Ponta 3 e FT | JA FAZ | Vigia e juiz de abertos | app/ponto/services/fechamento.py:1291 |
| 2317 | Classe e ícone | JA FAZ | Espelho lê a fonte | app/ponto/services/espelho.py:304 |
| 2317 | Saldos de tela | FECHAR | Dano atual sem medida | app/docs/BACKLOG.md:2316 |
| 2343 | Silenciamento | FECHAR | Sem caso medido, dona identificada | app/chamados/services/verbos.py:48 |
| 2343 | Parâmetros mortos | FECHAR | Dívida sem dano demonstrado | app/docs/LEIS.md:139 |
| 2363 | Abono no dia | JA FAZ | Ponta desconta cobertura aprovada | app/ponto/motor_calculo_v2.py:1346 |
| 2363 | Madrugada D+1 | FECHAR | Triagem anterior encerrou o BO | app/docs/BACKLOG.md:1358 |
| 2441 | Registro e medida | FECHAR | Registro feito, resta leitura | app/docs/INFRA.md:14 |
| 2682 | Tipo, horário e motivo | JA FAZ | Confirmação usa resposta do servidor | app/templates/ponto/bater_ponto_v2.html:167 

[truncado em 20000 de 21384 caracteres]

## 02/01 04:01 · sessao bc953a7f405b · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os RED na BASE, plantar os seis mutantes e rodar a suíte | onde: app/ponto/livro_marcacao.py:66

Diff entregue na cópia, sem commit. Os seis arquivos passaram pela análise sintática estática e pelo `git diff --check`. RED, mutantes e suíte [nao verificado]. [nao verificado]

## Decisões aplicadas [nao verificado]

- **V-1.** As duas linhas são impressas pelo vigia. O carimbo recebe `batida_sem_toque` com esperado zero e o resultado inteiro em `livro_da_marcacao`. O leitor continua sendo `bin/fio_estado.py:125`. (`app/chamados/management/commands/vigiar_fio_morto.py:115`, `:218`, `:304`, `:319`)
- **V-2.** O começo passa a ser a primeira meia-noite local posterior ao primeiro toque. (`app/ponto/livro_marcacao.py:66`)
- **V-3.** Livro vazio produz `comeco=None` e mede o dia inteiro. (`app/ponto/livro_marcacao.py:67`, `:76`)
- **V-4.** A consulta pede somente a primeira chegada por chave primária. (`app/ponto/livro_marcacao.py:66`)
- **V-5.** Os testes exercitam o livro vazio, a batida das 2h, o primeiro toque das 4h10 e o dia seguinte com uma batida sem toque. (`app/ponto/tests/test_livro_da_marcacao.py:331`)

## Teto

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `ponto/livro_marcacao.py:66` | 2 | 4 | −2 |
| `chamados/management/commands/vigiar_fio_morto.py:218` | 8 | 1 | +7 |
| `ponto/tests/test_livro_da_marcacao.py:94` | 58 | 74 | −16 |
| `chamados/tests/test_e4a2_c5_memoria.py:146` | 1 | 0 | +1 |
| `chamados/tests/test_o261_vigia_fio.py:953` | 5 | 1 | +4 |
| `core/tests/test_fio_mudo_placar.py:165` | 13 | 2 | +11 |

Com os saldos anteriores fornecidos no brief, o livro inteiro fica em **204/240 linhas de produto e 370/370 de teste**. [nao verificado]

## Conferências preservadas

| Casos | Onde continuam provados |
|---|---|
| Férias, desligado, situação inválida, tipo inválido e corpo malfeito nas duas APIs | `app/ponto/tests/test_livro_da_marcacao.py:94` |
| Repetido, oposto colado, reenvio e chegadas sem hora | `app/ponto/tests/test_livro_da_marcacao.py:121`, `:133`, `:148` |
| Hora da batida e comparação com e sem livro | `app/ponto/tests/test_livro_da_marcacao.py:154`, `:225` |
| Navegador, pendências e todas as confirmações | `app/ponto/tests/test_livro_da_marcacao.py:169`, `:177`, `:189` |
| Falha de gravação, imutabilidade e teto de consultas | `app/ponto/tests/test_livro_da_marcacao.py:235`, `:253`, `:265`, `:283` |
| Hora anterior, confirmação tardia e motivos | `app/ponto/tests/test_livro_da_marcacao.py:296`, `:318` |
| Contagem normal, tipo trocado, canal nulo e vazio | `app/ponto/tests/test_livro_da_marcacao.py:342` |

O enxugamento reuniu quatro testes de recusas em subcasos e incorporou o teste de contagem normal ao caso de origem. Foram retiradas também preparações redundantes da consulta. Os seletores dos testes consolidados passam a ser os indicados acima. [nao verificado]

## RED-CERTO

- **Caso de origem.** A consulta simulada na BASE informa uma migration anterior ao primeiro toque. A regra antiga acusaria a batida das 2h. O teste exige zero naquele dia. (`app/ponto/tests/test_livro_da_marcacao.py:332`, `:339`)
- **Carimbo.** Na BASE falta a chave `batida_sem_toque`. O subcaso exige o par medido/esperado `(2, 0)`, o livro completo e ausência de alarme. (`app/core/tests/test_fio_mudo_placar.py:168`)

Execução dos RED [nao verificado].

## Seis defeitos a plantar

| Trecho literal | Troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| `+ timedelta(days=1)` (`ponto/livro_marcacao.py:67`) | Retirar o acréscimo | Primeiro dia acusa a batida das 2h (`ponto/tests/test_livro_da_marcacao.py:339`) |
| `order_by('pk')` (`ponto/livro_marcacao.py:66`) | `order_by('chegada')` | Chegada anterior gravada com chave posterior altera o começo (`ponto/tests/test_livro_da_marcacao.py:296`) |
| `if primeira_chegada else None` (`ponto/livro_marcacao.py:67`) | `if primeira_chegada else fim` | Livro vazio deixa de contar a batida (`ponto/tests/test_livro_da_marcacao.py:335`) |
| `batida_sem_toque=livro['batida_sem_toque'],` (`chamados/management/commands/vigiar_fio_morto.py:304`) | `batida_sem_toque=0,` | Número medido incorreto (`core/tests/test_fio_mudo_placar.py:169`) |
| `batida_sem_toque=0` (`chamados/management/commands/vigiar_fio_morto.py:115`) | `batida_sem_toque=1` | Esperado incorreto (`core/tests/test_fio_mudo_placar.py:169`) |
| `gritou = [k for k in grita if d[k]]` (`chamados/management/commands/vigiar_fio_morto.py:225`) | `gritou = [k for k in grita if d[k]] + (['batida_sem_toque'] if livro['batida_sem_toque'] else [])` | Alarme indevido (`core/tests/test_fio_mudo_placar.py:165`) |

Morte dos seis mutantes [nao verificado]. A certificação cabe ao Code e ao opus verificador.

**Perguntas de lei** 0.

LEI-AKITA: origem=app/ponto/livro_marcacao.py:63, testemunha=primeiro toque por chave, RED=app/ponto/tests/test_livro_da_marcacao.py:331 e app/core/tests/test_fio_mudo_placar.py:168, quem-mais-le=bin/fio_estado.py:125, juizes novos=0, padrao=n/a (medida).

## 02/01 03:59 · sessao 632d21af775c · - · - · origem=Ronald (tmux)

- **2682 — JA FAZ.** A prova escrita fixa 13/12/2026 às 08:03, toque E, servidor S. A tela confirma «Saída registrada às 08:03». Duplicidade e intervalo mostram o motivo retornado. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:92-166`, `app/templates/ponto/bater_ponto_v2.html:167-185`. A tela nativa e o impacto atual estão [nao verificado]. Teto zero.
- **2688 — ESPERA PALAVRA.** O contrato permanece 19/20, com autorização apenas para auditoria. Pergunta ao Ronald: autoriza a catraca de relógio fora da borda como instrumento pós-20? `app/docs/CORTES.md:3746-3757`. Cruza `app/chamados/juizes.py:676` e `app/ponto/turnos.py:2195`. Falha atual [nao verificado], teto indefinido.
- **2702 — JA FAZ.** A grade e o placar derivam do JSON. O conserto de 31/12 consta em `app/docs/GRADE-MESTRA.json:471`, `app/docs/GRADE-MESTRA.md:266`, `app/docs/CORTES.md:4973-4982`. Consulta somente leitura `python3 bin/placar_grade.py --conferir app/docs/GRADE-MESTRA.json`. Sem impacto de pessoas ou dias.
- **2746 MSG-1 — ESPERA PALAVRA.** As portas web e API ainda abrem por caminhos distintos. A cobrança associada ao dia permanece registrada como fase futura. `app/chamados/views.py:212-231`, `app/api/views.py:2062-2127`, `app/docs/CORTES.md:2056`. Teto zero. Autoriza abrir MSG-1 após E4C D05 e RAIZ F1?
- **2746 MSG-2 — JA FAZ.** Avisos e Chamados substituem o desenho original. `app/templates/core/dashboard_colaborador_v2.html:70-87`, `app/chamados/views.py:665-705`, `app/docs/CORTES.md:2046-2061`.
- **2746 MSG-3 — JA FAZ no servidor Android 35; ESPERA PALAVRA no saldo nativo/iOS.** `app/api/painel_do_app.py:40-55`, `app/docs/CORTES.md:1958-1971`. Autoriza ampliar a fase nativa após confirmar o app 35?
- **2746 MSG-4 — ESPERA PALAVRA.** Registro funcional sem caso ou dano medido, sem intenção de mídia persistida no modelo. `app/docs/PROMPTS.md:2105`, `app/chamados/models.py:1892-1918`. Autoriza abrir MSG-4 após medir os pedidos de mídia?

Consultas ORM e limites de mensuração encaminhados ao agente principal. Nenhuma alteração ou execução de suíte. [nao verificado]

## 02/01 03:59 · sessao ae61689ad238 · - · - · origem=Ronald (tmux)

- **2317 — JA FAZ**, classe do dia, ícone de quem decidiu e porta da HE. Saldos de identificação da origem da ausência e card de feriado ficam registrados, sem medida atual. `app/ponto/services/espelho.py:304`, `app/templates/ponto/espelho.html:181`, `app/docs/BACKLOG.md:2317`.
- **2343 — FATIA DE CENTRAL-DE-ACAO-LISTA-F5/PIRAMIDE-DOS-JUIZES**. Silêncio vencido ainda diverge entre fila, verbo e consulta do colaborador. Parâmetros sem consumo são dívida L-111, sem caso demonstrado. `app/chamados/services/verbos.py:48`, `app/chamados/services/painel.py:193`, `app/chamados/services/janela_colab.py:76`.
- **2363 — JA FAZ** para abono de ponta na data da jornada. Saldo D+1 fica na bateria da O280, já fechado pela triagem mais recente. Pouso c1d registrado, c23 sem pouso confirmado. `app/ponto/motor_calculo_v2.py:1346`, `app/docs/RELATO.md:18012`, `app/docs/BACKLOG.md:1358`.
- **2441 — FECHAR** como entrada independente. Registro da cerca presente nas duas fontes, medição antes/depois [nao verificado]. `.claude/skills/infra-operacional/SKILL.md:14`, `app/docs/INFRA.md:14`, `bin/codex_pergunta.sh:787`.

Sondas, exemplos, medidas históricas e ressalvas encaminhados ao agente principal. Nenhuma obra independente abre dentre os quatro itens.

## 02/01 03:58 · sessao ecc7ea5c33e0 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: conferir RED-CERTO, registrar o corte no CORTES, regenerar mapas e rodar suite | onde: bin/tests/test_juiz_novo_tem_corte.sh:81

Diff entregue na cópia indicada, sobre a BASE `a20a3662fe02237d7083bebb14428b6603d19d7e`.

**As sete decisões foram atendidas no código. O censo estático terminou sem divergências.**

## Decisões

- **L-1.** Retiradas as cinco autoridades do registro, das camadas e das ligações pertinentes. Os dois prazos continuam no cadastro próprio. `app/core/juizes.py:191,748,1333,1517`; `app/config/crons.py:2186`.
- **L-2.** Registrado `motivo_que_barra_ato_humano`, camada 2, com o comentário do corte e cinco composições efetivas. Corpo preservado. `app/core/juizes.py:361,1605,2072`; `app/ponto/services/fechamento.py:2047`.
- **L-3.** `competencia_trancada` passou a devolver `tranca_viva(empresa_id, mes, ano).exists()`. `app/ponto/services/fechamento.py:1862`.
- **L-4.** As duas perguntas estão explícitas. `dia_do_fato` permanece fora do registro. `app/core/juizes.py:111`; `app/chamados/juizes.py:92`.
- **L-5.** Reconciliação concluída pelo censo estático. Nenhum limite novo ou ampliado. `app/core/juizes.py:2108,2180`.
- **L-6.** Acertados os dois selos que repetiam a lista e retirada a linha histórica de `resumo_atestados`. O selo dos prazos permanece, pois consulta o cadastro próprio para decidir. `app/core/tests/test_piramide_dos_juizes.py:152`; `app/escala/tests/test_contract_juiz_escala.py:164`; `bin/tests/juizes_antes_da_trava.txt:43`; `bin/tests/test_papel_prazo_nao_deriva.sh:260`.
- **L-7. Achado.** A busca pelo literal `corte Ronald: juiz motivo_que_barra_ato_humano nasce` não encontrou correspondência no `CORTES.md` nem no `CORTES.json` da BASE. A sessão precisa conferir esse registro e regenerar os mapas. `bin/tests/test_juiz_novo_tem_corte.sh:81`; `bin/tests/test_mapa_juizes.sh:53`; `app/core/tests/test_selo_diagrama_do_codigo.py:44`.

## Censo estático

| Medida | BASE | Diff |
|---|---:|---:|
| Perguntas | 108 | 104 |
| Autoridades distintas | 95 | 91 |
| Composições | 221 | 216 |
| Limites | 33 | 32 |
| Arestas efetivas | 254 | 248 |
| Ciclos | 0 | 0 |
| Pendentes | 236 | 236 |

Fonte da medição em memória: `app/core/management/commands/gerar_diagrama.py:836,1004,1048,1089`; `app/core/juizes.py:1510`.

Saíram 12 arestas e entraram seis. O limite sobrevivente de `tarefa_do_dia → competencia_fechada` diminuiu de 22 para 11 sítios, com multiplicidade de 27 para 14 chamadas. Nenhuma declaração órfã, limite morto ou incerteza nova. `app/core/juizes.py:2180`; `app/core/management/commands/gerar_diagrama.py:1048`.

## Teto

| Linhas que entram | Medido | Teto |
|---|---:|---:|
| Produto | 31 | 60 |
| Teste | 60 | 60 | [nao verificado]

Medição por `git diff --numstat HEAD`. `git diff --check HEAD` sem apontamentos.

## Oito defeitos a plantar

| Nº | Trecho literal e mutação | Teste que deve pegar | [nao verificado]
|---:|---|---|
| 1 | Trocar `return tranca_viva(empresa_id, mes, ano).exists()` pela consulta direta anterior a `PeriodoFechado.objects.filter(...).exists()`. | `app/ponto/tests/test_marco_da_competencia.py:54` |
| 2 | Trocar `reaberto_em__isnull=True` por `ativo=True`. Variantes independentes: retirar o retorno antecipado sem empresa ou executar `.exists()` duas vezes. | `app/ponto/tests/test_marco_da_competencia.py:64,78` |
| 3 | Trocar `if entrega_no_ato:` por `if 'exportacao' in f:`. | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460` |
| 4 | Apagar a declaração de `um ato humano pode mexer neste dia?`, mudar sua camada de `2` para `1`, restaurar individualmente cada um dos cinco juízes retirados ou apagar uma composição do veto. | `app/core/tests/test_piramide_dos_juizes.py:52,58,77` |
| 5 | Inserir outra chamada `data_turno_do_chamado(chamado)` em `cobranca_orfa` ou duplicar `r = periodos_do_dia(cel, None, com_intervalo=False, vinculos_por_id=vinculos_por_id)`. | `app/core/tests/test_piramide_dos_juizes.py:90,347` |
| 6 | Inserir `classificar_export(None, mes, ano)` em K9 e `competencia_fechada_para_celula(None, mes, ano)` em `classificar_export`. | `app/core/tests/test_piramide_dos_juizes.py:182,417` |
| 7 | Condicionar a prioridade da célula à ausência de `data_turno` no contexto. Variante documental: restaurar o texto anterior de `dia_do_fato`. | `app/chamados/tests/test_c5_regeneracao.py:32`; `app/core/tests/test_piramide_dos_juizes.py:70` |
| 8 | Trocar `.get(m['chave_data'])` por `.get('data_hora')`. Variante documental: restaurar `_C5 = 'qual o dia do chamado?'`. | `app/chamados/tests/test_f4_catalogo.py:51`; `app/core/tests/test_piramide_dos_juizes.py:66` |

RED, mutantes e suíte aguardam certificação pela sessão e pelo verificador **[nao verificado]**. [nao verificado]

**AVISO AO RONALD:** impacto esperado de zero colaboradores, zero minutos e nenhuma competência com valor alterado. `app/ponto/services/fechamento.py:1849,1868,2047`. Impacto efetivo em produção [nao verificado].

## 02/01 03:58 · sessao 3a3bae82e9f6 · - · - · origem=Ronald (tmux)

- **2153 — JA FAZ.** `folga` já pertence à faixa folga e tipo desconhecido gera recusa nomeada (`app/ponto/precedencia.py:76-109`). Medida de 17/12, 83/89 catalogados (`app/docs/BACKLOG.md:2153`). Teto zero.
- **2282 — LISTA AO DP.** Ainda pode tomar célula por outro vínculo (`app/ponto/portas/celula.py:359-381`), embora a juíza privilegie a geradora (`app/escala/alimentacao.py:248-306`). Peneira 19/12, novembro 2/54 e dezembro 3/31 (`app/docs/BACKLOG.md:2281`). Alteração exigiria ! e cruzaria o juiz registrado em `app/core/juizes.py:1343`.
- **2283 — JA FAZ / saldo FECHAR.** O sinal já usa invalidador que exclui competências guardadas (`app/escala/signals.py:138-154`, `app/ponto/services/fechamento.py:2118-2134`). Concorrência residual declarada, ocorrência [nao verificado]. Corte `app/docs/CORTES.md:1097`.
- **2291 — JA FAZ.** Razão individual e identidade da sobra em `app/escala/orfa_classe.py:78-122`, juiz dos abertos incluindo FT em `app/ponto/services/fechamento.py:1291-1297`, K6 e recusa automática em `app/ponto/portas/he.py:326-420`, vigia em `app/ponto/services/vigia_de_hora.py:23-123`. Pouso c45e9d33a documentado em `app/docs/CORTES.md:1020`. Contagens posteriores de dezembro e janeiro [nao medido]. Teto zero.

As consultas de leitura e exemplos foram encaminhados ao agente principal. Nenhuma alteração ou execução de teste. [nao verificado]

## 02/01 03:57 · sessao 234b86774d2d · ENTRADA-LOTE74-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/colaboradores/services/vinculo.py:146

**ENTRADA-LOTE74-0201.** Usei as 16 linhas do anexo raspado e a cópia disponível. O anexo físico e a confirmação do hash por Git ficaram [nao verificado]. Nenhuma suíte executada, nenhuma escrita. [nao verificado]

**Decisão comum:** menos de 10 pessoas afetadas, sem dinheiro errado exportado, leva à saída simples. Dependência de juiz em obra leva à dona. Teto de construção desta entrada = **0 voltas**. Alteração de escala, vínculo, migration, motor ou exportada exige `!`. CLAUDE.md:255-283; app/docs/LEIS.md:67,124,161.

**Cortes que seguram construção**
- 934 — QUARENTENA, interrompida, depende de desenho e DIFF. Corte de 28/10 define entidade, janela, exceção diária e isentos. app/docs/CORTES.md:855-859; app/docs/BACKLOG.md:934.
- 1322 — AUSENCIAS-UI, registrada em 30/12, libera construção só com outra palavra. **Autoriza abrir a AUSENCIAS-UI?** Conversão HEIC permanece dependente do rebuild e da O30-F3. app/docs/CORTES.md:713,4180; app/docs/BACKLOG.md:1322,2722.
- 1326 — mesmo corte de 30/12, item 5 do QUADRO-DAS-TELAS. **Autoriza abrir a UI-REGULARIZAR-FALA-A-LINGUA-DO-ADMIN?** Teto proposto quando liberada: duas voltas de tela. app/docs/CORTES.md:3075,4180.
- 1342 — seis leitores da DIA-DA-BATIDA guardados pelo corte ESMERIL-V2-DISPARO de 29/12. **Libera os seis leitores guardados depois da troca do motor?** app/docs/CORTES.md:3746-3758.
- O59 — hash por período livre depende do parecer jurídico. **O parecer autoriza gravar o hash desse espelho?** app/docs/BACKLOG.md:1542-1543.

**Medidas B — consultas propostas, somente leitura.** Resultados de ambas as competências **[nao medido]**. Para cada empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`, usar `i,f=janela_fechamento(m,a,e)`. Contagem `N(S)=(len({c for c,d in S}),len(S))` de pares distintos pessoa/dia. Janeiro tem observação parcial até 02/01. app/ponto/janelas.py:22-36,66-72.

- **B835:** `LogAuditoria.objects.filter(modelo='User',acao__in=['login','logout'],criado_em__date__range=(i,f)).exclude(ip=None).order_by('ip','criado_em').values_list('ip','acao','usuario_id','criado_em')`. Contar trocas entre usuários distintos no mesmo IP. Identificação do navegador e consumo do aviso inexistentes nessa trilha. Contagem exata da ocorrência [nao verificado]. app/core/models.py:349-373.
- **B934:** `S={(ch.colaborador_id,dia_do_chamado(ch)) for ch in qs_na_fila(agora=agora) if ch.colaborador.empresa_id==e.pk and ch.colaborador.isento_ponto and dia_do_chamado(ch) and i<=dia_do_chamado(ch)<=f}`. Estratificar por `modulo_origem`. Repetir para `PerguntaDisputa.objects.filter(colaborador__empresa=e,colaborador__isento_ponto=True,data_evento__range=(i,f))`, usando `p.viva`. app/chamados/models.py:51-115,3047-3056; app/chamados/services/painel.py:192.
- **B934 retorno:** `ChamadoColaborador.objects.filter(status_local__in=COBRANCA,silenciado_ate__lte=agora,colaborador__isento_ponto=False,colaborador__empresa=e)` comparado ao mapa de `particionar_verbos(qs,agora=agora)`. Para flag histórica, consultar `LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',valor_depois__has_key='isento_ponto').order_by('objeto_id','criado_em','pk')`. Janelas manuais de quarentena [nao verificado]. app/chamados/services/verbos.py:43-51; app/colaboradores/views.py:200-224.
- **B1257:** `N({(p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f)).exclude(recusa_motivo='') if traduzir_recusa(p.recusa_motivo)[0]=='ABRE_TURNO'})`. Conta recusas gravadas. O contrafactual do plantio exige geometria depois de plantar e reverter, portanto não é mensurável exatamente nesta leitura. app/chamados/models.py:3195; app/chamados/services/passivo_validado.py:412-422,584-669.
- **B1259:** `N({(a.colaborador_id,d) for a in Ausencia.objects.filter(colaborador__empresa=e,status='aguardando_documento',data__lte=f) if not (a.documento_referencia or a).documento for d in dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)})`. Anexos concluídos: `LogAuditoria.objects.filter(modelo='Ausencia',acao='documento_anexado',criado_em__date__range=(i,f))`, ligar `objeto_id` à ausência. Tentativas HTTP falhas e origem APK [nao verificado]. app/ponto/models.py:777-840; app/ponto/services/ausencia.py:1231-1237.
- **B1300:** `N({(cid,d) for cid,_,ecs in vigencias_sobrepostas([e.pk]) for d in (i+timedelta(days=k) for k in range((f-i).days+1)) if sum(di<=d and (df is None or d<=df) for _,di,df in ecs)>1})`. app/colaboradores/services/vinculo.py:613-653; app/escala/models.py:1130-1136.
- **B1301:** `tenant_command censo_fase_12x36 --schema=<schema> --mes 12 --ano 2026 --min-plantoes 6`, repetir `--mes 1 --ano 2027`, sem opções de cura. Dias pelo juiz: `N({(c.pk,d) for c in Colaborador.objects.filter(empresa=e,escalas__tipo_escala__tipo_ciclo='12x36').distinct() for d in dias_de_fase_as_of(c.pk,e.pk,i,f,ate=date(2027,1,2))})`. Conferir cobertura da lavra antes de interpretar zero. app/ponto/management/commands/censo_fase_12x36.py:34-51,255-269; app/escala/services/fase_12x36.py:117-148,197-214.
- **B1306:** `q=ChamadoColaborador.objects.filter(status_local__in=VIVOS,colaborador__empresa=e)`; `mp=particionar_verbos(q,agora=agora)['mapa']`. Para `mp[ch.pk]=='cobrar'`, agrupar pares com `dia_do_chamado(ch)` na janela e pela resposta de `muda_a_folha(ch,cache=cache,excluidos=E)`. Sem data fica em grupo separado por `modulo_origem`. app/chamados/services/cobranca_folha.py:25-76; app/chamados/models.py:51-67.
- **B1309:** `r=fora_da_folha(e,m,a,agora=agora,com_motivos_por_dia=True); u=dias_que_seguram(e,m,a,hoje=timezone.localdate(agora))`. Por grupo `g`, `N({(l['colab'],d) for l in r['colabs'] if l['grupo']==g and l['colab'] in set(u['furo']) for d in l['datas']})`. app/folha/fora_da_folha.py:121-190,200-316.
- **B1322:** `N({(a.colaborador_id,d) for a in Ausencia.objects.filter(colaborador__empresa=e,data__lte=f,documento_referencia__isnull=True).exclude(documento='') if a.tipo_real=='heic' for d in dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)})`. Para a guia Dados, trocar o predicado por `a.tipo_real not in ('pdf',None) and '.pdf' in a.documento.name.lower()`. app/ponto/models.py:886-895.
- **B1326(1):** `N({(c.pk,t.data_turno) for c in Colaborador.objects.filter(empresa=e) for t in turnos_do_colab(c,i,f) if t.aberto and t.entrada and not t.saida})`. Estoque de turnos elegíveis para a ação. app/ponto/turnos.py:43,1993.
- **B1326(2–5):** `q=RegularizacaoItemBatida.objects.filter(regularizacao__colaborador__empresa=e,data__range=(i,f))`. Separar (2) `acao__in=['corrigir','remover']`; (3) `acao='adicionar',intervalo=False,hora_saida__lt=F('hora_entrada')`; (4) `Exists(DisputaSupervisao.objects.filter(colaborador_id=OuterRef('regularizacao__colaborador_id'),aberta_em__lte=OuterRef('regularizacao__criada_em')).filter(Q(fechada_em__isnull=True)|Q(fechada_em__gt=OuterRef('regularizacao__criada_em'))))`; (5) `regularizacao__status='aguardando'`. `N(set(q_filtrado.values_list('regularizacao__colaborador_id','data')))`. São candidatos de exposição, não prova de clique perdido. app/chamados/models.py:1987-2007,5499-5589.
- **B1342:** Percorrer `EscalaColaborador.objects.filter(colaborador__empresa=e,ativa=True,tipo_escala__isnull=False)`, `g=grade_da_celula(ec.colaborador,i,f)` e `ts=turnos_do_colab(ec.colaborador,i-timedelta(days=1),f)`. Para `x` em `g['dias']` de trabalho encerrado com `_teve_batida_na_ata(x,bool(g.get('isento_ponto')))`, contar pessoa/dia quando `realizado_do_dia(ec.colaborador,x['data'],livre=ec.tipo_escala._intervalo_livre(),previsto_min=int(x.get('minutos_previstos') or 0),turnos=ts,intervalo=ec.intervalo_do_dia(x['data'])).sem_turno`. Conferir totais em `bordas_do_realizado(e,i,f)`. app/ponto/services/bordas_realizado.py:23-89.
- **BO59:** `N({(c.pk,c.data_demissao) for c in Colaborador.objects.filter(empresa=e,data_demissao__range=(i,f)) if not RegistroPDFAuditavel.objects.filter(colaborador_id=c.pk,tipo=RegistroPDFAuditavel.ESPELHO_LIVRE,data_inicio=periodo_da_rescisao(c)[0],data_fim=c.data_demissao,arquivo_pdf__isnull=False,filtros_json__origem='rescisao').exists()})`. Hash ausente: mesmo universo com `hash_sha256__isnull=True`. app/colaboradores/models.py:327; app/relatorios/models.py:24-55.
- **B1512/1514/1516/1596:** instrumentos de desenvolvimento, sem população pessoa/dia nos modelos. Sonda mínima seria leitura dos estados de fabricação, `cadeia.done`, fila e história Git nas duas datas. Esses dados [nao verificado]. app/core/esteira_vigia.py:212,1137; bin/refabricar.sh:19; bin/tickets_placar.sh:26.

**Consolidação — A, situação atual e saída por item.** Exemplos sintéticos identificados como tais. Dia, horário ou ocorrência real ausentes do anexo ficam [nao verificado]. A coluna Linha refere-se a `app/docs/BACKLOG.md`.

| Linha | Item | Código, caso e medida histórica | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|---|
| 835 | Aviso | Risco de cookie sobreviver à troca. 27/12 12:03, não reproduzido. Número e horário do vazamento [nao verificado]. B835. | FECHAR | Sem ocorrência comprovada | app/core/views.py:82-91; app/core/respostas.py:184 |
| 934 | 1 Entidade | Viva, interrompida. Falta janela própria e escritor. migration exige `!`. | ESPERA ! | Desenho e DIFF pendentes | app/docs/CORTES.md:855 |
| 934 | 2 Juiz | Ainda usa véu individual. DIFF histórico de 29/10: oito itens sairiam. Cruza PIRAMIDE, CENTRAL e GESTAO-DE-CAMPO. | FATIA DE QUARENTENA | Unificar cobrança por pessoa e dia | app/chamados/services/painel.py:192-194; app/core/views_gestao_campo.py:186 |
| 934 | 3 Desarquivar | Levanta chamado individual. Escopo diário completo [nao verificado]. | FATIA DE QUARENTENA | Falta exceção diária com trilha | app/chamados/services/arquivo.py:140-215 |
| 934 | 4 Tela | Arquivamento por idade existe. Janela e lista de vigentes faltam. Cruza CENTRAL/supervisor. | FATIA DE QUARENTENA | Mesma porta do admin | app/chamados/views_arquivar.py:113-169 |
| 934 | 5 Isento | Sintético 02/01 10h, véu vencido dia 01 às 09h: badge 1, regra quarentena aberta = 0. B934. | ESPERA ! | Flag histórica e migração da janela | app/chamados/services/silencio_isentos.py:20-58 |
| 934 | 6 Desligamento | Filtro de isentos ainda pode incluir `desligamento_revisao`. | FATIA DE QUARENTENA | Exclusão já ordenada | app/chamados/services/silencio_isentos.py:20; app/docs/CORTES.md:855 |
| 934 | 7 Retorno | Sintético, mesmas datas, não isento: badge 1 e lista 0 após vencimento. Regra = ambos 1. Quatro históricos [nao verificado] hoje. | FATIA DE CENTRAL-DE-ACAO-LISTA-F5 | Lista e badge divergem | app/chamados/services/verbos.py:43-51; app/chamados/services/painel.py:355-362 |
| 1257 | Plantio | Fechada 22/10. Seis pessoas, 11 dias. Plantios 61→14, abono perdido 11→0. Fixture de 08/07 08:03: E solto recusado, S às 17:02 fecha. B1257. | JA FAZ | Reversão do ato inteiro pelo pareador | app/chamados/services/passivo_validado.py:584-669; app/chamados/services/materializacao.py:488-516 |
| 1259 | Anexar | Fechada 25/10. Porta existe. Em 18/10, quatro POSTs falharam para uma submissão. B1259. | JA FAZ | POST próprio de anexo | app/api/urls.py:83; app/api/views.py:3052-3110 |
| 1259 | i PWA | Exceção genérica ainda pode responder HTTP 200. Caso e dano atual [nao verificado]. | FECHAR | Sem recorrência medida | app/ponto/views.py:2773-2774; app/core/respostas.py:204-207 |
| 1259 | ii Recusas | Código de recusa possui trilha parcial. Contagem por tipo [nao verificado]. | FECHAR | Falta caso atual de anexo perdido | app/api/views.py:1891-1908 |
| 1300 | Escritor | Fecha anterior em D−1 e absorve posteriores. Linha 53 antiga agora é foto da trilha. | JA FAZ | Escritor de linha do tempo existe | app/colaboradores/services/vinculo.py:53,249-303,656-685 |
| 1300 | Repetição | Sintético 02/01 10h, ECs abertas de 22/12 e 29/12: tela responde já configurada, ficam 2; regra = 1. B1300. | FATIA DE ESMERIL-V2 | No-op pode impedir absorção | app/colaboradores/services/vinculo.py:146-171; app/colaboradores/views.py:520-528 |
| 1300 | Censo e constraint | Aguardando. Passivo zero em 30/09; 19 selos quebrados. EXCLUDE `NOT VALID` inviável. | ESPERA ! | Migration e censo de leitores | app/escala/models.py:1293-1317; app/colaboradores/services/vinculo.py:613-653 |
| 1300 | Adendo a | Wizard agora oferece vínculo que cobre dia errado. EC934, 21/07, em vez de 21/09. | JA FAZ | Leitor usa vigência do dia | app/escala/services/fase_na_tela.py:122-162 |
| 1300 | Adendo b–c | Aplicação histórica consta no BACKLOG. Hash e Pauta DP efetivos [nao verificado]. Setembro segue guardado. | ESPERA ! | Novo ato retroativo exige aval | app/docs/BACKLOG.md:1300; app/docs/LEIS.md:161 |
| 1301 | 1 Censo | Cinco passos históricos concluídos em 30/09. Censo existente por vínculo do dia. B1301. | JA FAZ | Paridade pela autoridade real | app/ponto/management/commands/censo_fase_12x36.py:123-244 |
| 1301 | 2 Cura | Risco residual: seis plantões 21–31/12, 06–18h, proposta oposta 100%, EC 5x2 posterior. Cura pode escolher tipo posterior. Regra manda proposta. Sintético. | ESPERA ! | Cura muda dado de escala | app/ponto/management/commands/censo_fase_12x36.py:403-428 |
| 1301 | 3 Propostas | Abaixo de critério vai à lista. Propostas de 30/09 aguardam aval. | LISTA AO DP | Decisão cadastral pendente | app/ponto/management/commands/censo_fase_12x36.py:255-269 |
| 1301 | 4 Setembro | Porta staff, uma pessoa, hash e trilha. | JA FAZ | Porta especial existente | app/ponto/portas/regen_exportada.py:93-106,186-218 |
| 1301 | 5 DIFF | Publicação histórica declarada. Números atuais [nao medido]. Cruza O280 pelo vínculo do dia. | ESPERA ! | Aplicação futura depende do DIFF | app/docs/BACKLOG.md:1301; app/ponto/calculador/cadastro.py:40 |
| 1306 | Cobrança | Fechada 28/09 17:2x. 1.116→322 chamados, 261→136 pessoas. Prévia e envio excluem sem data e competência paga. B1306. | JA FAZ | Mesmo juiz na prévia e envio | app/chamados/views_cobrar.py:173-237 |
| 1309 | Fora da folha | Fechada 30/09 17:3x. 314 históricos: A6/B176/C54/D78. Hoje também existe grupo E. B1309. | JA FAZ | Ferramenta lê juiz da retenção | app/folha/fora_da_folha.py:100-119,200-316 |
| 1309 | O que segura | Col900, 04/09, chamado 22785. Hora [nao verificado]. Ferramenta retorna dia, veredito, fio e ação. | JA FAZ | Lista ao DP já disponível | app/folha/fora_da_folha.py:327-390 |
| 1322 | 1 Histórico/lista | 30/09: 440 anexos, três HEIC, dois nomeados JPG. Histórico e lista corrigidos. B1322. | JA FAZ | Histórico lê conteúdo; lista abre arquivo | app/templates/ponto/partials/painel_ausencia.html:249-267; app/templates/ponto/ausencias.html:142-145 |
| 1322 | 1 Sobra guia Dados | HEIC nomeado `.pdf` pode ir a iframe. Regra = aviso e abrir/baixar. Cruza PILULA gaveta. | ESPERA PALAVRA | AUSENCIAS-UI somente registrada | app/templates/ponto/partials/painel_ausencia.html:110; app/docs/CORTES.md:4180 |
| 1322 | 2 Conversão | Entrada ainda renomeia HEIC sem converter. Bloqueio de decodificador medido em 30/09 13:1x; imagem atual [nao verificado]. | FATIA DE O30-F3 | Aguarda rebuild e liberação da fase | app/ponto/services/ausencia.py:893-927; app/docs/CORTES.md:713 |
| 1326 | 1 Ação | Painel cria lote vazio. Falta ação preenchida pelo turno sem saída. Col999, dia/hora [nao verificado]. B1326. | ESPERA PALAVRA | Tela registrada, cruza Resolver | app/chamados/services/resolver_caso.py:378-379; app/docs/CORTES.md:4180 |
| 1326 | 2 Linguagem | Ainda pede ID numérico de batida. Seleção pela lista do dia falta. | ESPERA PALAVRA | Mesma tela de regularização | app/templates/chamados/regularizacao_editar.html:43-63 |
| 1326 | 3 Meia-noite | Sintético 22/12 18h→23/12 06h: mesma linha grava S dia 22; regra = 23 às 06h. L085. | ESPERA PALAVRA | Corrigir data civil na entrada | app/chamados/services/regularizacao_ext.py:61-64,184-189 |
| 1326 | 4 Disputa | Aviso ocorre na materialização confirmada. Tela não antecipa aviso. | ESPERA PALAVRA | Avisar antes de confirmar lote | app/chamados/services/regularizacao_ext.py:117-126; app/chamados/views_regularizacao.py:64-73 |
| 1326 | 5 Estado | Já exibe aguardando confirmação do colaborador. Falta indicação literal no app. | ESPERA PALAVRA | Complemento da mesma tela | app/chamados/models.py:5501; app/docs/CORTES.md:4180 |
| 1342 | 1 Medida | 03/10: 122 dias, classes 30/61/31. Contador atual existe. B1342. | JA FAZ | Medição pela geometria | app/ponto/services/bordas_realizado.py:54-89 |
| 1342 | 2 Origem | Cura histórica fechada em 08/10. Novo dia com par e rótulo sem turno [nao verificado]. | JA FAZ | Realizado lê pareador | app/escala/utils.py:2234-2250 |
| 1342 | 3 Contador | Conta ata sem turno com predicado próprio de testemunha. | JA FAZ | Independente da soma removida | app/ponto/services/bordas_realizado.py:23-89 |
| 1342 | 4 Leitores | DIFF histórico publicado segundo BACKLOG. Censo de dezembro/janeiro [nao medido]. | FATIA DE O280 | Leitores atuais do motor | app/docs/BACKLOG.md:1342; app/docs/CORTES.md:3746-3758 |
| 1342 | 5 Soma | L102 manda palavra sem número na tela, L103 declara zero no fechamento. Implementado. | JA FAZ | Soma própria retirada | app/ponto/services/dia_decidido.py:231-241; app/docs/LEIS.md:130-131 |
| 1342 | 6 Placar | Verde 15/20 em 08/10. Hoje célula verde, turno vermelho por DIA-DA-BATIDA. Cruza PIRAMIDE/O280. | ESPERA PALAVRA | Seis leitores guardados por corte | app/core/contratos_estruturais.py:165-169,225-232; app/docs/CORTES.md:3746-3758 |
| 1512 | 1 Quarentena | Arquivada FEITA 18/12. Vermelho de 58min em 24/09. Hoje limiar 15min, dono, 48h e revigia. | JA FAZ | Guarda e prazo existem | app/core/esteira_vigia.py:1137-1178,1214-1243 |
| 1512 | 2 Relance | Segunda queda igual retorna 2 e registra causa. Inserção automática no BACKLOG [nao verificado]. | FECHAR | Instrumento arquivado | bin/refabricar.sh:39-46; app/docs/BACKLOG.md:1512 |
| 1512 | 3 Contador | Mede última cadeia rc=0, prevê push aos 60min. Execução atual [nao verificado]. | FECHAR | Instrumento arquivado | bin/alarme_sem_fatia.sh:70-105 |
| 1512 | 4 Fabricante | Seleção lê itens livres e ordem. Fabricante consta desligado desde 26/09. | FECHAR | Sem uso atual comprovado | bin/fabricante_alvo.py:304-325; app/docs/BACKLOG.md:2277 |
| 1514 | O34 a–c | Arquivada MORTA em 18/12. 24/09 23:5x, 11/14 caídas por âncora. | FECHAR | Escolhas de mecanismo superadas pelo arquivo | app/docs/BACKLOG.md:1514; app/docs/CORTES.md:1094 |
| 1516 | 1 Pronta | 25/09 07h, sete rc=1 de oito prontas falsas. Juiz hoje recusa rc=1. | JA FAZ | Juiz lê resultado da cadeia | app/core/esteira_vigia.py:244-261 |
| 1516 | 2 Enfileirar | Pacote verde aguardava 36h. Varredura chama juiz e verifica portão. | JA FAZ | Reentrada automática na fila | app/core/integrador_lote.py:513-557 |
| 1516 | 3 Trava A | Histórico 8→0. `fabricante.sh` ausente da cópia. | FECHAR | Fabricante desligado | app/docs/BACKLOG.md:1516,2277 |
| 1516 | 4 Push | Em 24/09 21h, rejeição marcava no ar. Hoje rc diferente de zero preserva a fila. | JA FAZ | Confere retorno do push | app/core/integrador_lote.py:728-748 |
| 1516 | 5 Alarme | Vigia gera alarme. Script antigo chama `ev.alarme`, definido internamente em `decidir`. Uso atual [nao verificado]. | FECHAR | Sem caso atual no instrumento | bin/esteira.sh:81; app/core/esteira_vigia.py:406,465 |
| 1516 | 6 Placar | Contador consulta juiz único. | JA FAZ | Contagem por pronta real | app/core/placar_tickets.py:56-88,218-224 |
| 1516 | 7 Selo | Comentário de `trava_teste.sh:11` deixa de acusar. | JA FAZ | Censo exclui comentário puro | bin/selo_espera_por_processo.sh:35-47 |
| 1516 | Filho fabricante seco | Seleção escalonada existe. Execução atual [nao verificado]. | FECHAR | Fabricante desligado | bin/fabricante_alvo.py:312-325; app/docs/BACKLOG.md:2277 |
| 1543 | O59 Emissão | Absorvida pela UI-RESCISAO, pousada. Fixture de 07/10 00h guarda PDF encerrado em 06/10. BO59. | JA FAZ | Emite e recupera documento gravado | app/folha/views_rescisao.py:359-383; app/folha/

[truncado em 20000 de 20711 caracteres]

## 02/01 03:57 · sessao 083489b3753e · ENTRADA-LOTE73-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/chamados/services/fila_por_causa.py:228

## Resultado da entrada

As onze linhas continuam no BACKLOG da cópia, em `app/docs/BACKLOG.md:3403-3413`, duas linhas antes da numeração do anexo.

O dado raspado não contém contagens de produção. Impacto em 12/2026 e 01/2027 permanece [nao medido]. Os exemplos abaixo são casos hipotéticos derivados do código.

**Corte vigente:** PIRAMIDE-VOLTA-3112-0750 autoriza leitura e mantém a P4 fechada. Consertos esperam nova palavra do Ronald. PIRAMIDE-SEM-DATA-3112-1520 retirou somente a espera de 05/01 para a P3. `app/docs/CORTES.md:4693-4714,4828-4832`.

## Os onze lugares

**FERI-01 — LISTA AO DP.** Regra própria viva. Em 25/12/2026, plantão previsto 08h–20h, sem batidas, com os dois plantões vizinhos cumpridos, o sistema manda 1 dia para `feriado_nao_lido`. O juiz mantém trabalho previsto e a gaveta correta é `dia_sem_declaracao`. `app/chamados/services/fila_por_causa.py:97-103,228-248`, `app/ponto/precedencia.py:443-471`, `app/core/juizes.py:323`.
- A família já recebeu saída de lista ao DP em 01/01 às 09h14. Cruza PIRÂMIDE pela precedência. Teto de construção 0 até autorização. Autoriza corrigir a gaveta pela resposta do juiz se a medida confirmar impacto? `app/docs/BACKLOG.md:1143`, `app/docs/CORTES.md:4703`.

**FERI-02 — JA FAZ.** O trecho permanece como aviso. A dobra pergunta `_feriado_dobra_no_dia`. Em 25/12, 08h–12h, ciclo 12x36 sem cláusula concedente, sistema e juiz dão 0 minutos de dobra. A antiga condição isolada daria 240. `app/ponto/motor_calculo_v2.py:1028-1048,3561-3578,3830-3858`.
- Medida antiga de 14/09: zero vínculos 12x36 nessas bases. Cruza O280. Teto 0, qualquer alteração no V2 exige `!`. `app/core/juizes.py:511`, `CLAUDE.md:193-195`.

**FERI-03 — JA FAZ.** O comentário antigo sobre a Súmula 146 continua, mas o cálculo consulta o juiz. Em 25/12, 08h–12h, 6x1, ambos dão 240 minutos de dobra. No 12x36 sem cláusula, ambos dão 0. `app/ponto/motor_calculo_v2.py:3741-3755`, `app/docs/LEIS.md:120` (L-086 emendada).
- Cruza O280 no V2. Teto 0. Mudança exige `!`. `CLAUDE.md:193-195`.

**FERI-04 — JA FAZ.** Absorvido na emissão que lê a rubrica classificada no mensal desde a competência 11/2026. O ramo histórico ainda compara literalmente `12x36`, equivalente ao conjunto do juiz. Em 25/12, 08h–12h, 12x36 sem cláusula: 0 horas de dobra em ambos. `app/folha/export.py:444-458,500,1267-1273`, `app/ponto/motor_calculo_v2.py:4118`.
- Medida de 19/10, competência 10: 609 fechamentos, 41 ciclos corrigidos, zero TXT alterado. Teto 0. Exportação entregue exige `!` para alterar gravado. `app/folha/export.py:412-416`, `CLAUDE.md:193-195`.

**FERI-05 — JA FAZ.** Ainda compara o literal `12x36`. A resposta coincide com `CICLOS_FERIADO_SIMPLES`. Em 25/12, 08h–12h, ambos concedem 240 minutos de dobra quando a cláusula CCT concede, zero quando não concede. `app/core/regua_cct.py:510-512,545-547`, `app/ponto/motor_calculo_v2.py:4118-4189`.
- Cruza diretamente o motor novo, que lê a mesma régua. Teto 0. Eventual unificação pertence à O280. `app/ponto/calculador/cadastro.py:85-87`, `app/ponto/calculador/regras.py:333-341`.

**FERI-06 — ESPERA PALAVRA.** A caixa grava `Ausencia.hora_extra_100`, campo sem leitor de cálculo. Em 01/01, 06h–18h, 12x36 sem cláusula concedente, caixa marcada grava `True`, juiz responde `False` para dobra. O pagamento errado [nao verificado]. `app/ponto/views.py:2562,2614`, `app/ponto/models.py:803`, `app/core/juizes.py:515`.
- Em 22/09 ficaram três opções para Ronald, inclusive retirar a caixa. Resposta posterior [nao verificado]. Cruza PILULA pela gaveta de ausência no mesmo arquivo. Teto 0 até palavra. Autoriza retirar a caixa sem efeito, preservando a coluna? `app/docs/RELATO-ARQUIVO.md:16295`, `app/ponto/views.py:2108`, `app/docs/CORTES.md:4848`.

**FERI-07 — JA FAZ.** A função isolada repete a aritmética sem clamp. Em 28/12, 09h, corte bruto 31, daria 12/2026, contra 01/2027 do juiz. Os três chamadores reais recebem corte normalizado 28 e dão 01/2027. `app/chamados/management/commands/arquivar_competencia_encerrada.py:75-78,178-187,234,255,283`, `app/ponto/janelas.py:48-75`.
- Cruza PIRÂMIDE pelo juiz da competência. Nenhuma cura necessária na porta examinada. Teto 0. `app/core/juizes.py:325,516`.

**FERI-08 — FECHAR.** Com empresa, consulta o juiz. Sem empresa, usa corte comum ou mês civil explicitamente rotulado. Em 02/01, 09h, ausência de 27/12 numa empresa de corte 21: agregado civil conta 0, competência da empresa conta 1. A distinção está prevista na lei viva. `app/api/views_mensageria.py:728-770,892-946`, `app/docs/LEIS.md:186`.
- Existe borda adicional: corte bruto 0 produz corte 2 no agregado e 21 pelo juiz. Caso real [nao verificado]. A consulta por empresa já existe. Cruza PIRÂMIDE em `app/ponto/turnos.py:3602` e `app/ferias/services.py:243`. Teto 0. `app/ponto/janelas.py:36-63`.

**FERI-09 — FECHAR.** Cópia viva no cadastro. Em 02/01, 10h, POST com corte 0 grava 2; juiz devolveria 21. O dia 02/01 passaria de competência 01/2027 para 02/2027. O formulário aceita 1–28 e a porta protege competências entregues. `app/colaboradores/views.py:602-606`, `app/ponto/janelas.py:48-75`, `app/templates/colaboradores/empresa_form.html:53-55`, `app/colaboradores/services/estrutura.py:30-61`.
- Cura descrita em 24/09, dano em produção [nao verificado]. Cruza PILULA no mesmo arquivo de Editar colaborador. Teto 0. `app/docs/RELATO-ARQUIVO.md:16280`, `app/colaboradores/views.py:1513`.

**FERI-10 — JA FAZ.** O SLA da tela e o cron consultam `prazo_estourou`. A linha censada conta o cartão Backlog +7d. Em 02/01, 10h, justificativa `esqueci_entrada` pendente desde 31/12 às 10h: SLA estourado 1, backlog 0, ambos corretos. `app/ponto/views.py:1748-1768`, `app/ponto/catalogo/justificativas.py:21-41`, `app/templates/ponto/fila_justificativas.html:52-55`.
- A cura de 23/09 deixou deliberadamente o indicador separado. Cruza o arquivo da PILULA. Teto 0. `app/docs/RELATO-ARQUIVO.md:16362`, `app/ponto/views.py:2108`.

**FERI-11 — ESPERA PALAVRA.** Regra própria ainda viva, inclusive com hora UTC. Em 25/12/2026 às 10h local, disputa com 240 minutos de atraso, N4 responde 1 e deveria responder 0 se feriado nacional cadastrado. Em 28/12 às 16h local, dia útil, responde 0 e deveria responder 1. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-33,166-180`, `app/config/settings/base.py:95-97`.
- Confirmei a cura descrita em 24/09: hora local e `eh_feriado` nacional. A cópia pronta do lote 3 [nao verificado]. F9 permanece SEM_JUIZ. Teto 0 até palavra. Autoriza integrar essa cura à PIRÂMIDE? `app/docs/RELATO-ARQUIVO.md:16279`, `app/core/juizes.py:378,520`, `app/docs/CORTES.md:4703`.

## Sondas de leitura

Todas abaixo são consultas propostas, sem execução. Para cada competência `(12,2026)` e `(1,2027)`, contar `len({cid for cid,dia in P})` pessoas e `len(P)` pares distintos pessoa-dia. A competência do dia sai do fim retornado por `janela_atual(dia,colaborador.empresa)`. `app/ponto/janelas.py:66-75`.

- **01.** `p=particionar()`; selecionar `c` em `p['gavetas']['feriado_nao_lido']`, `d=p['dias'][c.pk]`, com `fatos_do_dia(c.colaborador,d)['fatos']['feriado_so_no_pagamento']`. Projetar `(c.colaborador_id,d)`. `app/chamados/models.py:52-66`, `app/chamados/services/fila_por_causa.py:139-203`, `app/ponto/precedencia.py:492-496`.
- **02–05.** Universo comum `Q=DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',horas_trabalhadas__gt=0).select_related('colaborador')`. Por linha `r`, obter `ec=vinculo_do_dia_carregado(r.colaborador_id,r.data)`, sua `tipo_escala` e motor mediante `get_motor_cct` com `feriados_do_colab`. `app/ponto/models.py:341-360`, `app/escala/alimentacao.py:309`, `app/core/regua_cct.py:515-547`.
- **02.** Em `Q`, restringir a `MotorTurnoPartido` e `MotorComercial`; comparar `_feriado_dobra_no_dia(r.data)` com `M.eh_feriado(r.data) and M.feriado_em_dobra`. Contar diferenças. `app/ponto/motor_calculo_v2.py:1048,3561,3830`.
- **03.** Mesma consulta de 02, somente `MotorComercial`. `app/ponto/motor_calculo_v2.py:3748`.
- **04.** Em `Q`, selecionar `horas_extras_100_feriado__gt=0` e `_feriado_no_mensal(m,a,r.colaborador.empresa_id)==False`. Comparar o resultado de `_ciclo_do_colab(r.colaborador,m,a)=='12x36'` com pertinência a `CICLOS_FERIADO_SIMPLES`. `app/folha/export.py:402-458,1267-1273`.
- **05.** Em `Q`, comparar `ciclo=='12x36'` com `ciclo in CICLOS_FERIADO_SIMPLES`, mantendo a cláusula `regua_para(r.colaborador,r.data,tipo_ciclo=ciclo)['feriado_12x36_em_dobra']` igual nos dois lados. `app/core/regua_cct.py:361,510-512`.
- **06.** `Ausencia.objects.filter(hora_extra_100=True,colaborador__empresa=e)`; expandir `tipo,data,data_fim` com `dias_da_ausencia` dentro de `janela_fechamento(m,a,e)`. Conta exposição à caixa sem efeito. `app/ponto/models.py:774-805`, `app/ponto/turnos.py:3056-3073`.
- **07.** `v=list(qs_vivos().filter(silenciado_ate__isnull=True))`; `ds=dias_do_fato(v)`. Para cada chamado, usar `ds[c.pk]` se `Command._regra_de_corte(c)=='dia'`, senão `timezone.localdate(c.criado_em)`. Comparar `Command._competencia(d,_corte_da_empresa(c.colaborador.empresa))` ao mês/ano do juiz. `app/chamados/models.py:52,82,105`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:99-126,178-187`.
- **08.** `cs=set(Empresa.objects.filter(ativa=True).exclude(dia_inicio_competencia__isnull=True).values_list('dia_inicio_competencia',flat=True))`. Comparar `janela_fechamento(m,a,e)` com `periodo_apuracao(m,a,next(iter(cs)))` se corte único, senão mês civil. Fazer diferença simétrica dos pares retornados por `ausencias_do_dp` e `comecam_entre`, filtrados por empresa. Expandir ausências por `dias_da_ausencia`. `app/colaboradores/models.py:40-46`, `app/ponto/turnos.py:3602-3653`, `app/ferias/services.py:243-253`.
- **09.** Triagem `CelulaDia.objects.filter(colaborador__empresa__dia_inicio_competencia__in=(0,2))`, recortada por competência, com `(colaborador_id,data)`. O POST 0 original foi perdido na normalização; contagem exata dos afetados históricos [nao verificado]. `app/escala/models.py:1982-1993`, `app/colaboradores/services/estrutura.py:102-104`.
- **10.** `Justificativa.objects.filter(status='pendente').select_related('colaborador__empresa')`. Comparar `timezone.localdate(j.criado_em)<=hoje-timedelta(days=7)` e `prazo_estourou(j,hoje)`. Projetar `(j.colaborador_id,j.data_turno)`. Mede diferença entre indicadores. `app/ponto/models.py:162-205`.
- **11.** `ChamadoColaborador.objects.filter(area='supervisao',modulo_origem='disputa_supervisao',contexto_json__has_key='escalado_n4_comercial')`. Converter o carimbo para hora local, selecionar dia fora de `seg-sex, 08h–18h, sem feriado nacional`, agrupar pessoa e dia. Push atrasado sem carimbo histórico [nao verificado]. `app/chamados/models.py:52-83`, `app/core/feriados.py:101-105`.

## Fecho

| BACKLOG (anexo) | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3405 | FERI-01 | LISTA AO DP | Gaveta errada; família já encaminhada ao DP | `app/docs/BACKLOG.md:1143` |
| 3406 | FERI-02 | JA FAZ | Dobra consulta o juiz | `app/ponto/motor_calculo_v2.py:3561` |
| 3407 | FERI-03 | JA FAZ | Comentário antigo, cálculo unificado | `app/ponto/motor_calculo_v2.py:3748` |
| 3408 | FERI-04 | JA FAZ | Emissão lê rubrica mensal | `app/folha/export.py:455` |
| 3409 | FERI-05 | JA FAZ | Predicado equivalente ao juiz | `app/core/regua_cct.py:510` |
| 3410 | FERI-06 | ESPERA PALAVRA | Decisão pendente sobre caixa sem efeito | `app/docs/RELATO-ARQUIVO.md:16295` |
| 3411 | FERI-07 | JA FAZ | Chamadores normalizam o corte | `app/chamados/management/commands/arquivar_competencia_encerrada.py:75` |
| 3412 | FERI-08 | FECHAR | Recorte disponível; dano não comprovado | `app/docs/LEIS.md:186` |
| 3413 | FERI-09 | FECHAR | Divergência restrita a POST inválido | `app/docs/RELATO-ARQUIVO.md:16280` |
| 3414 | FERI-10 | JA FAZ | SLA já unificado | `app/ponto/views.py:1748` |
| 3415 | FERI-11 | ESPERA PALAVRA | Cura descrita; P4 fechada | `app/docs/CORTES.md:4693-4703` |

**Nenhuma obra independente abre.** Não há pedido de construtor a emitir pela ENTRADA-DE-OBRA. `CLAUDE.md:255-283`.

_3411 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
