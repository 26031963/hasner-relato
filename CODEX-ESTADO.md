# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 19:33** · publicado em **01/01/2027 19:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 19:33 · sessao 2da5c63c7c6a · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: nenhuma obra independente; medir os resíduos pelas donas existentes | onde: app/docs/BACKLOG.md:2627-2695

**Conferência:** as 22 entradas correspondem às linhas do anexo menos um na cópia. `x_1_linhas.md` estava ausente, portanto usei o anexo incorporado à mensagem. A identidade do commit por Git ficou [nao verificado]. [nao verificado]

**Regra comum:** menos de 10 pessoas sem dinheiro exportado errado leva à saída existente. Dependência de juiz leva à dona. Teto desta entrada: zero voltas de construção independente. Motor, exportadas, escala, vínculo e migrations exigem autorização própria. CLAUDE.md:193-195,255-283.

### Sondas de leitura para 12/2026 e 01/2027

Todas as sondas abaixo são propostas, sem execução. Resultado atual [nao medido]. Convenções:

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, usar `janela_fechamento(m,a,empresa)`, limitando os fatos ao dia da leitura. Janeiro está incompleto. app/ponto/janelas.py:66-78.
- `N(S) = (len({c for c,d in S}), len(set(S)))`, contando pessoas e dias-pessoa. `P` = `PerguntaDisputa`. `Pm` = perguntas com `conversa=False` e `data_evento` dentro da competência da empresa do colaborador. app/chamados/models.py:3037-3077.
- Nas sondas sobre `Pm`, contar `N({(p.colaborador_id,p.data_evento) ...})`. Separar registros sem dia ou sem testemunha. app/chamados/juizes.py:373-378.

### Leitura das 22 entradas

**2628 — E3-CADASTRO-ADMIN.** Lista viva. Em 11/11, P=8, X3=16, além dos três cadastros citados. A parcial sem período já vai à lista, o desligado não retém e a vigência impossível tem validador próprio. Erro estrutural atual [nao verificado]. L-099. app/ponto/services/cartorio.py:428-459, app/folha/export.py:1427-1464, app/colaboradores/services/vinculo.py:656-674.

- Sonda P: para cada colaborador, `cobertura_ausencia_periodo(c,ini,fim,para='folha').items()`, filtrar `cobre_parte_do_dia(a) and periodo_da_parcial_no_dia(a,[])=='sem_periodo'`. X3: dias retidos de `dias_que_seguram`, tarefa `fio=='nada'` e `InsumosDoDono.dono(d)=='CADASTRO'`. Desligados: `informativo_rescisao`. Vigências: `vigencias_impossiveis()` e células cuja `escala_geradora_id` consta na resposta. TESTE12X36: `escala_geradora__tipo_escala__codigo='TESTE12X36'`, literal do código [nao verificado]. app/ponto/turnos.py:2807,2838,3001, app/chamados/services/tarefa_do_dia.py:1317, app/ponto/management/commands/e6_oraculo.py:195, app/escala/models.py:1130,1979.

**2630 — E3-COL962-C6-X-LAMPADA.** Registro vivo. Em 25/10, uma pergunta de intervalo permanecia viva com quatro marcos acesos, classificada depois como BATIDA. Horário [nao verificado]. Hoje C6 ainda pode manter pergunta sem materialização quando o dia acusa. Medir pelo juiz, sem mudar a lâmpada. app/docs/RELATO-ARQUIVO.md:46947-46953, app/chamados/juizes.py:1668-1689. Sonda `p in Pm` com `pergunta_viva(p)` e `fato_do_marco_no_espelho(p) is True`, estratificando respondidas e mudas pela L-130. Cruza a família C6 registrada em app/core/juizes.py:302.

**2635 — E4-ESCRITORES.** E4a pousou em 09/11 e E4d em 29/11. A porta de registro e a comparação ato/coluna existem. Os 16 escritores históricos não demonstram 16 erros atuais. app/docs/BACKLOG.md:2634,850, app/chamados/models.py:5123-5153,5330. Sonda `Pm` com `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())`, separar `novo is True` de indeterminado. Vigia existente, também arquivo do livro dos toques, `app/chamados/management/commands/vigiar_fio_morto.py:239-253`.

**2639 — A03.** Reabrir administrativamente ainda altera a disputa sem fato próprio da reabertura. A exceção declarada continua. app/chamados/models.py:2645-2696. Sonda `Pm.filter(disputa__reaberturas_admin__gt=0)` mede exposição, não a data exata da reabertura. Caso danoso [nao verificado]. app/chamados/models.py:2013.

**2641 — A06.** Duplicata continua pela porta de identidade com projeção. app/chamados/services/fio.py:2204-2222, app/chamados/models.py:3975-4008. Sonda `Pm.filter(via_resolucao__in=P.VIAS_DE_IDENTIDADE)`. Caso danoso e momento histórico [nao verificado].

**2642 — A17.** Pendência técnica ainda usa `pendencia_admin` e `recusa_motivo`. app/chamados/services/materializacao.py:1599-1605. Sonda `Pm.exclude(pendencia_admin='')`. Impacto e divergência em produção [nao verificado].

**2643 — A18.** Recusa técnica ainda tem carimbo e nota, sem fato específico. app/chamados/services/materializacao.py:1959-2006. Sonda `Pm.exclude(recusa_motivo='')`, discriminando as recusas técnicas pela porta. Histórico sobrescrito e alcance exato [nao verificado].

**2644 — A20.** Achado de código: conferência antiga pode liberar um par que mudou. A regra exige validade apenas para o par conferido, LU-08. app/docs/CORTES.md:906, app/chamados/services/validacao.py:1180-1199, app/chamados/services/materializacao.py:2214-2220. Sonda: para `Pm.filter(data_conferida_em__isnull=False)`, comparar o par de `fio.data_do_fato_de(p)` com o último `LogAuditoria.objects.filter(acao='conferir_data',modelo='PerguntaDisputa',objeto_id=p.pk)` pelos campos `valor_antes['data_turno']` e `valor_depois['data_evento']`. Sem trilha, indeterminado. app/core/models.py:349-370. Caso atual [nao medido].

- **Corte comum A03/A06/A17/A18/A20:** E4-EXPAND-CONTRACT de 09/11 mandava esperar E4d, que pousou em 29/11. Literal em CORTES [nao verificado], resumo em app/docs/PROMPTS.md:2034. Condição temporal cumprida. Eventual cura comprovada pertence à E4D, ainda com fatia em 01/01. app/docs/BACKLOG.md:850,1368. A alteração das ligações de registro também cruza a Pirâmide. app/core/juizes.py:2384-2385,2515-2518.

**2646 — E4B.** Pousou em 12/11. Restam itens 18–19, DIFF e ação nas exportadas no fim do programa. A sombra histórica deu 253→1 na comp 11 e 132→0 na comp 10. app/docs/BACKLOG.md:2645. Sonda existente: `censo_alcance(agora=agora)` mais `_complemento_classe_e(None,hoje)`, filtrar `x[3]` pela competência, `x[4]=='sem_porta'` e contar `N({(x[1],x[2])})`. A lista não cobre necessariamente todas as exportadas. DIFF integral [nao verificado]. app/chamados/services/vigia_fio.py:524-595, app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284,408-446. APPLY espera `!`.

**2648 — FILA OPUS C14.** Credor pode recusar por outra pergunta guardada e limbo pode encaminhar ao DP sem exportada. Isso permanece implementado e testado, sem erro de lei comprovado. app/chamados/services/disputa_emissao.py:2113-2186, app/chamados/services/fecho_runtime.py:95-145, app/chamados/tests/test_e4b_c6_orm.py:110-145. Medida 19/12, comp 10: 1 pessoa/1 dia. Sonda `Pm` com `reabrir_credor_de_pergunta_viva(p,executar=False,pela_guarda=True)` retornando `recusa:credor_...`.

- Classe E ainda usa `data_evento` cru, inclusive possibilidade de conversa. Sonda complementar `P.objects.filter(conversa=True,data_evento__isnull=False)` submetida ao mesmo leitor, sem atribuir dia do fato. Selo AST continua sem conferir a identidade do chamado no argumento `ato`. Comentário C8 envelheceu de 987 para 1011. Dano funcional desses três achados [nao verificado]. app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284, app/chamados/tests/e4b_c12_ast.py:249-258, app/ponto/services/cartorio.py:1011.

**2651 — BO-DISPUTA-SEM-PERGUNTA.** O atomic já engloba a emissão, mas permanece caminho que devolve disputa sem nenhuma pergunta. X: disputa aberta vazia. Y: recusa ou encerramento pelo agregado. Sete casos em 10/11 15h0x, horas individuais [nao verificado]. app/chamados/services/disputa_emissao.py:719-783, app/chamados/juizes.py:2915-2932. Sonda `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__isnull=True,aberta_em__date__range=(ini,fim))`, filtrando `batida_fora_escala_grave in d.motivos`. Contar colaborador e dia local de abertura. Dia do fato nem sempre recuperável. app/chamados/models.py:1990-2009.

- Corte 14/11: c25 guardada, matriz e aval antes de nova volta. Soltura condicionada à RAIZ e dependências. **Autoriza a construção da F1 da RAIZ após conferir a matriz e cumprir F5, CADEIA e FERIADO?** app/docs/CORTES.md:921,923,978-983.

**2656 — BUG-PAR-FROTA.** Mãe fechada e par conjunto já implementado. Teste: turno 25/09, S01h e E02h de 26/09, grava ambas juntas. Passivo medido em 10/11 15h0x: 77 dias, 48 pessoas, 18 na comp 11. app/chamados/tests/test_bug_par_projetado.py:265-290, app/docs/BACKLOG.md:2655,2823. Sonda `Pm` de motivos `intervalo_saida/intervalo_volta`, pares por `sao_metades_irmas_do_intervalo(p,q)` com `DecisaoPergunta.composta(p).validada_em` preenchido e `pergunta_viva(q)` sem validação. app/chamados/services/materializacao.py:140-179. Fatia RAIZ F3/F4. Exportadas esperam `!`. app/docs/CORTES.md:929,939,1232.

**2659 — EM-DISPUTA.** Três derivações permanecem. X: disputa existe, resposta manda à lista vazia. Y: abrir perguntas quando a partição contém pendências. Ocorrências do APK 3.9.3 registradas em 15/11, número e horário individuais [nao verificado]. app/api/views_core.py:751-763, app/api/views.py:768-780,1360-1362,2570. Sonda `Batida.objects.filter(canal__in=('apk','pwa'),timestamp__date__range=(ini,fim))`, comparar `colaborador_em_disputa(b.colaborador)` com `bool(consulta_do_app(b.colaborador,agora=agora)['pendentes'])`, contar pessoa e `dia_do_turno_da_batida`. Mede desacordo atual, não a resposta histórica. app/ponto/models.py:26-54, app/chamados/services/pergunta_no_app.py:76-131. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`. Corte sem construtor autônomo registrado em BACKLOG:2658, literal CORTES [nao verificado].

**2664 — DECLARADO-X-GRAVADO.** Cura parcial. Teste de 01/06/2026 declara E02:00 e espera uma E03:00. Hoje o ramo sem célula ainda substitui a hora declarada pela nominal. Regra para frente: respeitar declaração ou recusar marco oposto. app/chamados/tests/test_s139.py:37-66, app/chamados/services/materializacao.py:758-768, app/docs/PROMPTS.md:2175. Em 12/11 13:17: 152 com batida, 62 horas diferentes, 31 acima de 30 minutos, 52 pessoas. Passivo 11 encerrado. app/docs/BACKLOG.md:2663-2664.
- Sonda: `Batida.objects.filter(pergunta_origem__motivo__in=('intervalo_saida','intervalo_volta'),retratada_em__isnull=True)` com pergunta em `Pm` e `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)` não vazio. Para novos plantios, `_ts_tipo_do_plantio(p.disputa,p,[],pendencia=[])` e o mesmo comparador. Separar sem célula, recusas e delta no dia do turno. app/chamados/services/materializacao.py:689-790,820-843. FATIA RAIA-INTERVALO, arquivo comum `materializacao.py` com RAIZ/BUG-PAR. app/docs/BACKLOG.md:2946,2984.

**2671 — FOLHA-ESTRATIFICA.** Encerrada 18/12 08h0x. 165 pessoas: 161 comp 10, quatro comp 12. Causas: 133 caudas, oito dobras, 11 L-097 e 17 resíduos encaminhados conforme registro. app/docs/BACKLOG.md:2670, app/docs/CORTES.md:1045. Sonda atual: para `universo_da_competencia(m,a,e.pk)`, ler `dias_fora_do_dia_pago(c,m,a,*janela_fechamento(m,a,e))`, contar `(x['colab'],x['dia'])` e somar `60*(x['espelho_h']-x['dia_pago_h'])`. Separar motivos sem medição. app/folha/porta_export.py:26-129. Reconstruir os 17 históricos está proibido.

**2684 — TEXTO TÉCNICO RETRATO.** Ainda existe. Se faltar uma foto, X: instrução `manage.py` ao administrador. Y: aviso administrativo. Em 17/12, zero de oito recortes sem foto. app/templates/folha/_retrato_lista.html:17-20, app/docs/BACKLOG.md:2683. Caso atual [nao verificado]. Sonda Qfoto abaixo. Corte de retrato trata o texto antigo separadamente. app/docs/CORTES.md:4329.

**2685 — DIFF SOMBRA SEM AÇÃO.** Instrumento ainda omite `acao`; produto possui leitura da ação. Dano [nao verificado]. app/chamados/management/commands/diff_e3_sombra.py:46-69, app/chamados/services/tarefa_do_dia.py:1238-1262. Sonda: células na competência, contar as que têm `porta_da_tarefa(tarefa_do_dia(c.colaborador,c.data,agora)).get('acao')` preenchida. Mede omissão do instrumento, sem exigir mudança de juiz.

**2686 — RETRATOS ORFÃOS.** Função ainda existe, com zero chamador de produção no censo estático. A L-111 manda retirar função e testes. Já consta em ESMERIL-7-ACHADOS. app/folha/retrato_folha.py:1747-1753, app/folha/tests/test_frescor_do_retrato.py:125-156, app/docs/LEIS.md:139, app/docs/BACKLOG.md:1943. Sonda é censo de chamadores, inaplicável a pessoas/dias. Execução em produção [nao medido].

**2689 — TODAS USA JANELA DA PRIMEIRA.** Ainda possível. Exemplo condicional: 10/12 às 09h, cortes 21 e 2, a primeira empresa indica 12 e a segunda 01. X: tela usa 12 nas duas. Y: janela de cada empresa. app/folha/views_retrato.py:155-208, app/docs/LEIS.md:125. Medida 17/12: quatro empresas, zero dias divergentes em 365. Sonda: para cada empresa visível e dia da sua competência, `janela_atual(d,e)[1]!=janela_atual(d,E[0])[1]`, contar pares de `CelulaDia.objects.filter(colaborador__empresa=e,data=d)`. Caso real atual [nao verificado].

**2690 — FRESCOR SOME.** Ainda possível. Se houver três fotos frescas em quatro empresas, X: atualizado. Y: nomear a falta da quarta. app/folha/views_retrato.py:224-229, app/templates/folha/_retrato_barra.html:23. Medida 17/12: zero empresa sem retrato. Sonda Qfoto, alcance efetivo da tela [nao verificado].

- **Qfoto:** `E=list(empresas_visiveis())`, `falta=[e for e in E if not RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()]`. Para essas empresas contar `N` dos pares de `CelulaDia.objects.filter(colaborador__empresa=e,data__range=janela_fechamento(m,a,e)).values_list('colaborador_id','data')`. Exposição potencial, não visitas à página. app/folha/models.py:450-466, app/escala/models.py:1979-1985.

**2691 — EMPRESA OCULTA.** Divergência de escopo permanece no código. A autorização e o universo do seletor devem concordar. Acesso indevido efetivo [nao verificado]. Em 17/12, três empresas excluídas, zero preferências e retratos. Nova medida registrada em 31/12: zero pessoas/preferências. app/folha/views_retrato.py:155-177,304-315, app/colaboradores/queries.py:83-92, app/docs/BACKLOG.md:3595. Sonda defensiva: agregar pessoas e datas gravadas nas linhas de `RetratoFolha` das empresas fora de `empresas_visiveis()`, por `mes,ano`, e contar preferências correspondentes em `PreferenciaUI.dados`. app/folha/models.py:404-466, app/colaboradores/models.py:198-203.

**2696 — L2-BACKFILL.** Retirado em 15/11 19h3x até o corte JUIZ-RESPONDIDA, já ocorrido pela L-130. Backfill específico continua ausente e juiz ainda lê trilha auditada. app/docs/BACKLOG.md:2695, app/docs/CORTES.md:927, app/docs/LEIS.md:153, app/chamados/juizes.py:321,771-774. Sonda `Pm.filter(pk__in=LogAuditoria.objects.filter(acao='retratar_pergunta_obsoleta',modelo='PerguntaDisputa').values('objeto_id'),materializada_em__isnull=False).exclude(decisoes__ato=DecisaoPergunta.RETRATACAO)`. Os atos de outro motivo ficam indeterminados. [nao medido]. APPLY espera `!`.

### Fecho

| Linha anexo | Item | Saída | Motivo | Fonte |
|---:|---|---|---|---|
| 2628 | Cadastro | LISTA AO DP | Cadastro e vigência têm portas próprias | LEIS.md:124 |
| 2630 | C6/lâmpada | LISTA AO DP | Um caso classificado como BATIDA | RELATO-ARQUIVO.md:46953 |
| 2635 | Escritores | JA FAZ | Registro e vigia de divergência existentes | chamados/models.py:5123 |
| 2639 | A03 | FECHAR | Exceção declarada sem dano medido | chamados/models.py:2661 |
| 2641 | A06 | FECHAR | Exceção de identidade sem dano medido | chamados/models.py:3975 |
| 2642 | A17 | FECHAR | Pendência técnica sem alcance medido | materializacao.py:1599 |
| 2643 | A18 | FECHAR | Recusa técnica sem alcance medido | materializacao.py:1959 |
| 2644 | A20 | FECHAR | Defeito potencial, medir antes de fatia E4D | CORTES.md:906 |
| 2646 | E4B 18–19 | ESPERA ! | Exportadas reservadas ao fim do programa | BACKLOG.md:2645 |
| 2648 | Credor/limbo | LISTA AO DP | Porta existente e alcance medido pequeno | fecho_runtime.py:95 |
| 2648 | Classe E, AST, comentário | FECHAR | Limitações instrumentais sem dano comprovado | backfill_fio_morto_e4b.py:241 |
| 2651 | Disputa vazia | ESPERA PALAVRA | Matriz e aval da RAIZ pendentes | CORTES.md:921 |
| 2656 | Frota | FATIA DE RAIZ-DA-DISPUTA | Par já atômico, passivo na dona | BACKLOG.md:2655 |
| 2659 | Em disputa | FATIA DE RAIZ-DA-DISPUTA | Três derivações, arquivo comum com ESMERIL | BACKLOG.md:2658 |
| 2664 | Declarado/gravado | FATIA DE RAIA-INTERVALO | Medir ramo residual sem célula | materializacao.py:758 |
| 2671 | Estratificação | LISTA AO DP | Encerrada com 17 resíduos históricos | BACKLOG.md:2670 |
| 2684 | Texto técnico | FECHAR | Zero recorte atingido | BACKLOG.md:2683 |
| 2685 | DIFF | FECHAR | Omissão instrumental sem dano provado | diff_e3_sombra.py:57 |
| 2686 | Órfão | FATIA DE ESMERIL-7-ACHADOS | Remoção já atribuída pela L-111 | BACKLOG.md:1943 |
| 2689 | Janela | FECHAR | Zero divergência medida | BACKLOG.md:2688 |
| 2690 | Frescor | FECHAR | Zero empresa sem foto | BACKLOG.md:2689 |
| 2691 | Escopo | FECHAR | Registro posterior sem alcance real | BACKLOG.md:3595 |
| 2696 | L2 | FECHAR | Corte cumprido, dano atual sem prova | BACKLOG.md:2695 |

**Nenhuma obra independente abre.** As três telas de empresa ficam fechadas pela medida disponível. As fatias seguem nas respectivas donas, sem teto novo concedido nesta leitura. CLAUDE.md:265-283. Nenhum pedido de construtor emitido.

## 01/01 19:31 · sessao 7e7e9ee1df3b · ENTRADA-LOTE60-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2563

**Convenções.** As referências abaixo partem de `app/`, exceto CLAUDE.md. Numeração da tabela conforme o anexo. Na cópia, todas as 20 linhas estão uma posição antes. O anexo não existe como arquivo separado. Hash Git [nao verificado].
**Régua:** CLAUDE.md:193-195,255-283; docs/CORTES.md:1208. Teto independente de zero voltas para JA FAZ, FECHAR, LISTA AO DP e saldos de obras existentes. Motor v2, gravado exportado, dados de escala ou vínculo e migration exigem autorização. Exemplos hipotéticos abaixo são contraprovas de código, sem atribuí-los à produção.

**Consultas B, somente leitura, propostas para 12/2026 e 01/2027.** Para cada competência `(m,a)`, `C(S)=(len({c for c,d in S}),len(set(S)))` conta pessoas e dias-pessoa distintos. Usar janela `J=janela_competencia(empresa,m,a)`, conforme folha/export.py:51-55. Nenhuma consulta executada. Onde faltar histórico, a sonda mede exposição.
- **B1 — Foto:** `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa',valor=0)`. Para cada `s`, exigir pedido correspondente concluído, mesma tentativa, empresa e `data_ref`, e `not _carimbo_contou_he(s)`. Aplicar `C` à união de `DiaPago.objects.filter(colaborador__empresa_id=s.escopo_id,mes=m,ano=a,tipo='dia',versao='motor',lavrado_em__gt=s.calculado_em,lavrado_em__date=s.data_ref).values_list('colaborador_id','data')`. Mede última lavra posterior, não alteração de valor. Fotos sobrescritas são irrecuperáveis. inteligencia/models.py:81-106; ponto/models.py:320-328,393; folha/porta_export.py:793-830,1377-1417.
- **B2 — Empresa:** para cada empresa ativa, `classificar_export(e,m,a)`; para cada item `status='entra'` ou `motivo='he_sem_decisao'`, obter `Colaborador` pelo `colaborador_id`, chamar `divergencia(c,m,a,_coletar_dados_espelho_mes(c,m,a,agora=instante)['resumo'])`. Contar distintos por empresa e comparar com total global. Dias de divergência de rubrica mensal [nao verificado]. relatorios/management/commands/cartao_x_txt_divergentes.py:51-76; relatorios/cartao_pela_celula.py:213-277.
- **B3 — Pedidos:** `S=MetricaSnapshot.objects.filter(escopo='empresa',chave=chave_do_pedido(m,a))`. Aplicar os filtros da tabela e contar distintos `(escopo_id,data_ref)`. O registro não possui pessoa nem dia trabalhado. inteligencia/models.py:87-106; folha/porta_export.py:1115-1125.
- **B4 — Intermitente:** em `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',horas_trabalhadas__gt=0)`, selecionar `p` quando `ec=vinculo_do_dia_carregado(p.colaborador_id,p.data)` existe, `intermitente_do_tipo(ec.tipo_escala)` e `p.data in feriados_do_colab(p.colaborador,p.data,p.data)`. Aplicar `C` aos pares, subdividindo por `horas_extras_100>0` ou `horas_extras_100_feriado>0`. Repetir para `versao='oraculo'`. Cobertura ausente à parte. ponto/models.py:319-336; escala/alimentacao.py:309-338; core/feriados.py:135; ponto/calculador/regras.py:386.
- **B5 — Justificativa:** em `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')` selecionar dias com `Justificativa.objects.filter(colaborador_id=p.colaborador_id,data_turno=p.data,status='aprovada',tipo='esqueci_saida',saida_informada__isnull=True).exists()`, `0<p.minutos_realizados<p.minutos_previstos` e `p.minutos_abonados<p.minutos_previstos-p.minutos_realizados`. Aplicar `C` e somar diferença. Sonda candidata, verificar cobertura pelo juiz e ausências sobrepostas. ponto/models.py:120-169,319-363; docs/CORTES.md:922.
- **B6 — Férias:** `LogAuditoria.objects.filter(modelo='AgendamentoFerias',valor_depois__status='cancelado')`; obter pessoa por `AgendamentoFerias.objects.get(pk=x.objeto_id).periodo_aquisitivo.colaborador_id`. Contar datas de `valor_antes['data_inicio']` a `['data_fim']` dentro de J; para trilha errada selecionar diferença `valor_antes['dias_concedidos_periodo']-valor_depois['dias_concedidos_periodo'] != valor_antes['dias']`. Corridas sem trilha não são mensuráveis. core/models.py:349-371; ferias/models.py:121-134,311-331; ferias/views.py:393-418.
- **B7 — Motor/oráculo:** `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia')`; construir `M` e `O` por `(colaborador_id,data)` com `versao='motor'` e `'oraculo'`. Aplicar `C` à interseção com `abs(M[k].horas_extras_100_noturna-O[k].horas_extras_100_noturna)>0.02`; cobertura em `M.keys()-O.keys()`. ponto/models.py:319-363.
- **B8 — Geometria:** para cada `c` de `universo_da_competencia(m,a)`, obter `R=autoridade_do_periodo(c,*J,competencia=(a,m)).resultado`. Por período `p`, usar `_dia_de(p,R.dia_da_jornada)` e contar pares distintos pelos predicados da tabela. Testemunhas reais `dias_fora_do_dia_pago` e `he_acima_do_teto_por_dia`. ponto/services/fechamento.py:511; ponto/services/espelho.py:1057; folha/porta_export.py:26,321-374.
- **B9 — Fio/repasse:** `q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=J)`. Aplicar `C` a `q.filter(pk__in=perguntas_com_destino_de_outro_colaborador()['pks']).values_list('colaborador_id','data_evento')` e às divergências com dono da disputa ou chamado pai (`F('disputa__colaborador_id')`, `F('disputa__chamado__colaborador_id')`). Deadlock revertido não deixa trilha garantida. Sonda de custo por pessoa com `fecho_do_repasse(c,orfaos_para_perguntar(c))`, contando SELECT e tempo. chamados/models.py:3037-3061; chamados/services/fio.py:914,1871-1892; chamados/services/disputa_emissao.py:1059-1105.
- **B10 — Leitores:** `diff_e3_sombra --colab PK --inicio INI --fim FIM --agora 2027-01-01T12:00:00-03:00`, por pessoa do universo de cada empresa, J. Somar `todos.diferentes` e contar pessoas com resultado positivo. Comando já protege leitura. chamados/management/commands/diff_e3_sombra.py:30-42,95-167.
- **B11 — Cadastro:** `ids=set(Empresa.objects.filter(em_rollout=True).values_list('pk',flat=True)) ^ set(EMPRESAS)`; aplicar `C` a `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa_id__in=ids).values_list('colaborador_id','data')`. Exposição à divergência cadastral. colaboradores/models.py:45,323; ponto/models.py:320-328; config/crons.py:17.

| BACKLOG | Item | Saída | Motivo | Leitura, exemplo A, medida B e arquivo:linha |
|---|---|---|---|---|
| 2564 | Foto | ESPERA PALAVRA | Foto continua válida depois de mudança. | Vivo. Exemplo hipotético 19/12 06h foto zero, 10h muda um dia, 11h PRONTA; deveria conferir novamente. B1; sombra 19/12, 8/609 pessoas, 185 dias, valor [nao medido]. Teto proposto 1. CORTES:952,954 exige aval próprio; BACKLOG:2563,2565 manda apenas leitura. **Autoriza invalidar a foto após mudança posterior?** folha/porta_export.py:1377-1417. |
| 2566 | 1/2 tela | JA FAZ | Retorno preserva empresa e competência. | Pousada 21/12; folha/views.py:184-205. Impacto individual [nao medido]; B3. BACKLOG:2565. |
| 2566 | 2/2 cron | JA FAZ | Mede também competência anterior. | Cron considera anterior sem TXT vigente; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:79-95; ponto/services/he_pendente_lavrado.py:330-346. Teto original 2, docs/CORTES.md:1303-1311. B2. |
| 2566 | HE | JA FAZ | Retém pessoa conforme decisão humana. | Porta e geração individual por HE, folha/porta_export.py:1411-1455; folha/views.py:306-332; L-097, docs/LEIS.md:117. B2. |
| 2566 | Regravação | JA FAZ | Pouso cumprido, clique conservado. | 22/12 19h43, 12 portas prontas, um divergente col171; seis pessoas regravadas na 11 às 17h32. B2. docs/BACKLOG.md:2565; docs/CORTES.md:1522-1530. |
| 2566 | OITO / divergência real | ESPERA PALAVRA | Corte devolveu a retenção individual ao chat. | Oito pessoas na 01 antes; uma após regravação. F4 encerrou sem construir. B2, dias [nao medido]. docs/CORTES.md:1394-1401,1522-1530. **Autoriza reter apenas a pessoa por divergência real nas competências abertas?** |
| 2566 | Polling, swap, retidos | FATIA DE PORTA | Saldo já tem dona. | Fora do p8r; [nao medido], B3. Apetite original 2, consumidas 7; nova volta só por teto autorizado. docs/BACKLOG.md:2565; docs/CORTES.md:1208. |
| 2566 | Corrida do estado | FATIA DE DIA | Saldo expressamente atribuído à DIA. | Leitura de pedido e carimbo em consultas distintas; ocorrência [nao verificado], B3. Arquivo comum folha/porta_export.py:1391-1417; docs/BACKLOG.md:2565. |
| 2566 | F1 redirect | FATIA DE ESMERIL | Saldo já registrado para ESMERIL. | Duplicação de mensagem sem produtor HTMX no caso original; impacto [nao medido], B3 não mede toast. docs/BACKLOG.md:2565. Arquivo comum atual [nao verificado]. |
| 2566 | Empresa emitente | ESPERA PALAVRA | Contador global acusa pendência de outra empresa. | Ainda erra: 29/12 06h50, comp10 emp1/4 recebem 54 da emp2/3, deveriam receber zero destas. B2. Corte 29/12 mantém 10, paga à mão; registra sem vez. **Autoriza restringir o contador à empresa emitente nas abertas?** folha/porta_export.py:698-704; docs/CORTES.md:3768. |
| 2570 | Feriado intermitente | JA FAZ | Caminho mensal injeta calendário vazio. | Teste 21/04/26 07–19h: 12h normais, HE100/dobra zero; caminho mensal v3 idem. Avulso com calendário injetado ainda dobra, relevante à O280. Produção [nao medido], B4. ponto/tests/test_s6_intermitente_feriado.py:54-56,123-137; ponto/calculador/alimentacao.py:652-656; ponto/calculador/regras.py:903-917. |
| 2571 | Parâmetro dobra | FECHAR | Parâmetro entregue, efeito neutralizado. | `get_motor` entrega flag, intermitente esvazia feriados. Não há dinheiro errado demonstrado; B4. Tocar v2 exigiria !. ponto/motor_calculo_v2.py:4074-4077,4188-4199. |
| 2572 | (1) Prosa motor | FECHAR | Exceção documental sem efeito financeiro provado. | Docstring não explicita vazio deliberado. Cálculo correto no teste S6; B4. Motor intocado sem !. ponto/motor_calculo_v2.py:1087-1098; docs/BACKLOG.md:2571. |
| 2572 | (2) Prosa contrato | JA FAZ | Contrato já descreve intermitente. | Menção antiga a S6 pendente desapareceu. B4; dano inexistente no dado fornecido. core/contrato_feriado.py:31-39. |
| 2575 | v6 (3) Suporte | FECHAR | Repetição de aviso sem dano provado. | Hipótese 02/01 09h, uma divergência, duas frases de suporte em vez de uma. B3 `detalhe__resultado='divergente'`; pessoas/dias [nao medido]. folha/porta_export.py:879-880,938-943. |
| 2575 | v6 (4) Parse | FECHAR | Entrada normal grava ISO válido. | Hipótese 01/01 09h, pedido corrompido, ValueError em vez de FALHOU. B3, testar parse de `detalhe['pedido_em']`; ocorrência [nao verificado]. relatorios/management/commands/selo_leitores_no_mesmo_numero.py:208-225; folha/porta_export.py:1115-1121. |
| 2575 | v6 (5) Prazo | JA FAZ | Prazo agora tem constante comum. | 09h00 + 300s permitido; 09h05min01s vencido. B3. folha/porta_export.py:931,1333-1337; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:208-210. |
| 2575 | v6 (6) | FECHAR | Enunciado original não consta do dado. | Trecho atual verificável em folha/porta_export.py:1368-1375. Erro, horário e número [nao verificado]; B3. |
| 2575 | v6 (7) | FECHAR | Não há dano demonstrado para o achado. | Trechos atuais folha/porta_export.py:1229-1235,1423-1427. Enunciado original [nao verificado]; B3. Corrida nomeada segue DIA. |
| 2575 | v6 (8) Botão | JA FAZ | Texto e botão dizem Gerar TXT. | Caminho atual folha/porta_export.py:940; templates/folha/index.html:132-135. B3; impacto [nao medido]. |
| 2575 | v7 2(a)-(c) Rótulos | JA FAZ | SEM VEREDITO já tem rótulo próprio. | relatorios/management/commands/selo_leitores_no_mesmo_numero.py:195-205,400-408. Correspondência individual das letras [nao verificado]. B3. |
| 2575 | v7 RC | FECHAR | RC zero não certifica resultado verde. | Dois resultados textuais com RC zero. Consumidor errado [nao verificado]; B3. docs/CORTES.md:952; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:400-408. |
| 2575 | v7 c3 | FECHAR | Falta de log sem ocorrência comprovada. | CAS perdido pode resultar sem registro. B3; contagem histórica por tentativa [nao verificado]. folha/porta_export.py:1083-1094; relatorios/management/commands/selo_leitores_no_mesmo_numero.py:220-225. |
| 2576 | Vigia | FECHAR | Linha envenenada registrada como inalcançável. | Hipótese 01/01 08h, dois pedidos, primeiro com PID inválido impede vigiar segundo. B3 selecionar estados pedido/em_curso e aplicar `tentativa_morta` com captura de exceção por linha. [nao medido]. folha/porta_export.py:1028,1323-1363; docs/BACKLOG.md:2575. |
| 2577 | Dois criadores | FECHAR | Unicidade e trava protegem linha concorrente. | Dois criadores atuais; hipótese 01/01 08h, dois pedidos, uma linha como esperado. B3 agrupar chave, escopo_id, data_ref e contar duplicatas; constraint impede. inteligencia/models.py:103-105; folha/porta_export.py:1117-1125,1167-1204. |
| 2578 | Relógio | FECHAR | Borda residual sem caso de produção. | Hipótese 31/12 23h59min59s, conflito resolve 01/01 e relê outro dia; deveria preservar o anterior. B3 comparar data local de `pedido_em` com `data_ref`. [nao medido]. L-073, docs/LEIS.md:102; folha/porta_export.py:1077-1078,1113-1124. |
| 2586 | Justificativa | LISTA AO DP | Entrada já fechada pelo impacto. | Ainda falta abono parcial. Hipótese 25/12 07–12h, previsto 660min, justificativa aprovada: abono zero em vez de 360min. Lei docs/CORTES.md:922. 23/12: 17 pessoas comp10, três comp11; col428 sem aprovação não prova defeito. B5, DIFF antes de qualquer cura, ! para motor. docs/CORTES.md:837; ponto/motor_calculo_v2.py:3072-3087; docs/BACKLOG.md:2585. |
| 2587 | (2) Recusa | FECHAR | Escritor julga status sob trava. | Regra repetida; sem erro comprovado. B6. ferias/models.py:309-350; ferias/services.py:636-708. |
| 2587 | (3) Concorrência | FECHAR | Trava e teste sequencial presentes. | Teste simultâneo em duas conexões [nao verificado]. B6; zero trilhas em 17/12, docs/BACKLOG.md:2586. ferias/test_cancelar_2x.py:104-127. |
| 2587 | (4) Foto | FECHAR | Trilha antiga possível, sem caso medido. | Hipótese 25/12 10h, janela muda de 10 para 12 dias antes da trava; saldo devolve 12, log diz 10. B6. ferias/views.py:393-418; docs/BACKLOG.md:2586. |
| 2587 | (5) Relógio | JA FAZ | Troca recebe relógio da borda. | ferias/services.py:711-751; ferias/views.py:542,744. B6, dano [nao medido]. |
| 2588 | Testemunha civil | JA FAZ | Usa dia julgado pela autoridade. | B8, predicado `localtime(p.entrada).date()!=d` mede exposição. folha/porta_export.py:97-108; L-085, docs/LEIS.md:119. |
| 2588 | Par >26h | FECHAR | Zero casos medidos na sombra. | Hipótese par 25/12 07h a 26/12 10h, 27h, proteção retorna zero noturno. B8 `p.saida-p.entrada>timedelta(hours=26)`. Medida 19/12 zero. ponto/motor_calculo_v2.py:89-95; docs/BACKLOG.md:2587. |
| 2588 | HE acima do teto | JA FAZ | Testemunha usa mapa do dia. | B8 pela função real; 19/12 zero. folha/porta_export.py:321-374,591-598. |
| 2588 | Janela/dobra, banco, DSR | JA FAZ | Agrupamento comercial passou ao dia julgado. | B8. ponto/motor_calculo_v2.py:3803-3809,3924-3935,3952-3982; dano residual [nao medido]. |
| 2588 | Espelho/PDF | JA FAZ | Resumo agrega pelo dia da jornada. | B8. ponto/services/espelho.py:84-87; docs/LEIS.md:119. |
| 2588 | Dobra 12x36 | LISTA AO DP | Regra variável pertence ao cadastro. | B4 adaptada ao vínculo 12x36 e feriado, conferir regra real da CCT. [nao medido]. core/regua_cct.py:507; ponto/motor_calculo_v2.py:4118,4188-4199; L-006. |
| 2588 | (1) Split efetivo | FATIA DE O280 | Pontas distintas ainda alimentam mesmo juiz. | Hipótese 25/12 20–23h brutas, efetivas até 22h, HE100=60min: fórmula bruta dá 60min noturnos, efetiva zero. Lei da ponta exige confirmação. 19/12 sombra 2/7/1 dias. B7/B8, comparar pontas efetivas/base. Arquivo comum ponto/calculador/alimentacao.py:111-133; v2:1146-1156 exige !. docs/CORTES.md:3934. |
| 2588 | (2) Períodos/dia | JA FAZ | Esmeril usa conjuntos de dias. | Dois pares de um dia contam um dia. B8 por `assinaturas_do_colab`; ponto/services/esmeril_espelho.py:200-223. |
| 2588 | (3) Dobra duplicada | JA FAZ | Método único chamado pelos motores. | ponto/motor_calculo_v2.py:2102-2125,3302,3567,3750,3836. B8. |
| 2588 | (4) Predicado período | JA FAZ | Calculador soma dobra já julgada. | ponto/calculador/periodo.py:817-819,881-892. Arquivo comum O280. B7. |
| 2588 | (5) Data UTC | JA FAZ | Usa o dia do mapa. | Exemplo entrada 25/12 22h local, UTC 26/12, atribuição ao dia julgado. B8. folha/porta_export.py:347-356; L-085. |
| 2588 | (6) Lavratura sem dono | FATIA DE O280 | Cobertura parcial continua sendo saldo lateral. | 184 erros/92 pessoas no dado antigo; 19/12 167/120/35 erros por competência 10/11/12. B7 mede falta de cobertura; causa por dia [nao verificado]. ponto/services/dia_pago.py:332-340; ponto/services/fechamento.py:1522-1569; docs/CORTES.md:3934. |
| 2588 | (7) HE100 noturna | FATIA DE O280 | Mesma causa do item 1. | 19/12, 6/9/1 dias; col865 12/10, 5,16h × 3,10h; col469 1h × 1,10h. Hora das batidas [nao verificado]. B7. **A ponta deve ser a efetiva/base?** ponto/calculador/alimentacao.py:111-133; ponto/motor_calculo_v2.py:1146-1156; L-110. |
| 2609 | A1 | JA FAZ | Derivação protegida pelos testes AST. | chamados/tests/test_e1_fila.py:74-139; chamados/models.py:3061. Acervo zero 08/11; B9. |
| 2609 | A2 | JA FAZ | Migração obtém conjunto antes da escrita. | chamados/services/fio.py:2922-2930,2969-2989. B9; acervo zero 08/11. |
| 2609 | A3 | JA FAZ | Repasse adquiriu fecho transitivo. | chamados/services/disputa_emissao.py:1059-1138,1182-1192. B9. |
| 2609 | f1/f2/f3 | FECHAR | Saldos de ordem sem ocorrência medida. | Fecho entra no repasse e declaração; extensão a outras portas segue 2617. B9. chamados/services/declaracao_texto.py:306-310; docs/BACKLOG.md:2608. |
| 2609 | f4 | FECHAR | Encaminhado ao rebase E2. | Resultado individual [nao verificado]; E2 pousada. B9/B10. docs/BACKLOG.md:2608,2620. |
| 2609 | f5 | JA FAZ | Relógio usa dia local compartilhado. | Hipótese 22/12 21h01 local, 23/12 00h01 UTC; dia local 22 correto. chamados/veredito_lavrado.py:95-134,286. B9. |
| 2609 | f7 | JA FAZ | Prosa atual descreve escritores reais. | chamados/services/fio.py:1464-1488. B9; efeito [nao medido]. |
| 2609 | P3/P6/P7(c) | JA FAZ | Casos e mutantes presentes na cópia. | chamados/tests/test_e1_fila.py:304-339,377-386; testes não executados. B9. |
| 2616 | Trava repasse | JA FAZ | Fecho inclui terminais e recusa crescimento. | Pousada 09/11, acervo residual zero. Fecho antes da primeira escrita, inclui pais e donos, limite 128. chamados/services/disputa_emissao.py:1059-1138,1190; docs/BACKLOG.md:2615. B9. |
| 2617 | Declaração | JA FAZ | Usa fecho do ato. | chamados/services/declaracao_texto.py:306-310,366,715. B9. |
| 2617 | Validar pergunta | FECHAR | Trava local e reconferência, sem dano provado. | chamados/services/validacao.py:760-765; chamados/services/materializacao.py:2402-2441. B9. |
| 2617 | Reabrir órfãs | JA FAZ | Porta antiga retirada do cron. | config/crons.py:953-956; L-111, docs/LEIS.md:139. B9. |
| 2617 | Disputa/S143 | FECHAR | Escopo local ainda existe, acervo zero. | chamados/models.py:2331-2365; chamados/signals.py:99-131. B9; deadlock real [nao verificado]. |
| 2617 | Fio | FECHAR | Fecho parcial e recusa de outro dono. | chamados/services/fio.py:1052,1321-1323,1523-1535,2452-2469. B9. |
| 2617 | Data evento | FECHAR | Trava própria sem ocorrência demonstrada. | chamados/services/fio.py:1693-1695. B9. |
| 2617 | `_gravar_estado` | FECHAR | Risco teórico, acervo zero. | Hipótese 22/12 10h, C1 travado antes de alcançar C2; pode recusar ou disputar ordem. B9. chamados/models.py:326-337,3276-3282. Corte estrutural docs/CORTES.md:877,1192; medida 09/11 zero, docs/BACKLOG.md:2616. |
| 2618 | B4 retorno/prosa | FECHAR | Retorno None pode acompanhar escrita. | Hipótese 22/12 10h, um órfão já ligado e um marco complementar gravado; retorna None. Dano [nao medido]. B9. chamados/services/disputa_emissao.py:1162,1222-1226,1248-1252. |
| 2618 | Custo | FECHAR | Volume máximo conhecido, lentidão não medida. | 09/11 máximo 1147 Ch/440 P. B9 com tempo e contagem de SELECT. docs/BACKLOG.md:2617; chamados/services/disputa_emissao.py:1059-1105. |
| 2618 | Docstri

[truncado em 20000 de 22304 caracteres]

## 01/01 19:31 · sessao 6d8b667b535e · - · - · origem=Ronald (tmux)

Conferidas as nove linhas do lote. Nenhum arquivo alterado.

- **2635 — JA FAZ**, ressalvados os fatos excepcionados. E4a pousada, E4d no ar em 29/11. Divergência entre ato e coluna tem juiz e vigia. `app/docs/BACKLOG.md:2634,850`, `app/chamados/models.py:5123`, `app/chamados/services/vigia_ato_x_coluna.py:13`.
- **2639, 2641–2644 — FECHAR entrada independente sem dano provado**. As exceções ainda existem; a espera pela E4d foi satisfeita. Falta medir os fatos próprios para justificar obra. `app/docs/PROMPTS.md:2034`, `app/docs/BACKLOG.md:850`, `app/chamados/models.py:2661,3975`, `app/chamados/services/materializacao.py:1603,1998`, `app/chamados/services/validacao.py:1180`.
- **2644 — A20**. O carimbo anterior pode liberar par novo. LU-08 exige conferir o par efetivo. A sonda compara o par atual de `fio.data_do_fato_de` com o registrado em `LogAuditoria.valor_antes['data_turno']` e `valor_depois['data_evento']`. `app/docs/CORTES.md:906`, `app/chamados/services/validacao.py:1192`, `app/chamados/services/materializacao.py:2220`, `app/core/models.py:349`. [nao medido] na produção.
- **2646 — ESPERA !**. Restam DIFF e autorização das exportadas no fim do programa. `app/docs/BACKLOG.md:2645`, `app/docs/LEIS.md:127`, `CLAUDE.md:193`.
- **2648 — LISTA AO DP** para credor/limbo; demais achados FECHAR sem dano demonstrado. Pauta está implementada e testada; citação 987 envelheceu, função está em 1011. `app/chamados/services/fecho_runtime.py:95`, `app/chamados/tests/test_e4b_c6_orm.py:130`, `app/ponto/services/cartorio.py:1011`. Comp10, 1 pessoa/dia, em 19/12. `app/docs/BACKLOG.md:2647`.
- **2696 — FECHAR entrada independente; APPLY ESPERA !**. A condição do corte L-130 já ocorreu. O backfill específico de RETRACAO obsoleta segue ausente, e o juiz ainda lê a trilha auditada. `app/docs/BACKLOG.md:2695`, `app/docs/CORTES.md:927`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:456`, `app/chamados/juizes.py:321`. Não há caso atual demonstrado.

As consultas detalhadas e referências dos modelos foram enviadas ao agente principal. Não identifiquei abertura independente respaldada por impacto atual.

## 01/01 19:30 · sessao 0b9d4b9044b2 · - · - · origem=Ronald (tmux)

- **2651 — ESPERA PALAVRA.** A criação já é atômica, mas retorna disputa vazia quando a geração omite perguntas e não registra identidade recusada (disputa_emissao.py:719–783). A S127 continua travando o chamado sem perguntas (juizes.py:2915–2932). O corte de 14/11 mantém c25 estacionada, incorpora a matriz na RAIZ e exige aval próprio (CORTES.md:921,923,978–979,983). Medida histórica de sete disputas em 10/11, 15h0x (BACKLOG.md:2650).
- **2656 — FATIA DA RAIZ F3/F4.** A gravação conjunta já funciona, inclusive rollback integral (validacao.py:663–710, materializacao.py:1638–1659,1780–1798). O teste de 25–26/09 grava S01:00 e E02:00 conjuntamente (test_bug_par_projetado.py:31–39,265–290). Frota de 77 dias/48 pessoas medida em 10/11. O passivo exportado depende de autorização; listas congeladas continuam preservadas (CORTES.md:929,939,1232). A mãe pousou e a frota foi absorvida (GRADE-MESTRA.md:792–794). [nao verificado]
- **2659 — FATIA DA RAIZ.** Os três critérios continuam distintos (api/views_core.py:751–763, api/views.py:768–780,1360–1362,2570). O juiz da lista é a partição das perguntas vivas (pergunta_no_app.py:76–88,119–131). Sonda histórica por canal e comportamento do APK [nao verificado]. Arquivo comum com ESMERIL e livro dos toques.
- **2664 — FATIA DA RAIA-INTERVALO, medir.** A declaração é respeitada quando há célula e não há marco oposto; sem célula, a hora nominal prevalece (materializacao.py:758–768). Teste de 01/06 declara E02:00 e espera uma E03:00 (test_s139.py:37,57,64–66). Regra para frente exige declaração ou recusa de marco oposto (PROMPTS.md:2175). Medição de novembro não prova alcance remanescente. Grade registra dependência e colisão em materializacao.py (GRADE-MESTRA.md:170–171); passivo de novembro separado e encerrado (BACKLOG.md:2664). Nenhuma obra independente liberada com a evidência disponível. [nao verificado]

## 01/01 19:30 · sessao 1e2346eab16b · - · - · origem=Ronald (tmux)

- 2671 — **LISTA AO DP / FECHAR entrada independente**. Corte encerrado em 18/12, 17 resíduos históricos. Proibido reconstruir histórico. `BACKLOG.md:2670`, `CORTES.md:1045`, `PROMPTS.md:3985`.
- 2684 — **FECHAR**. Texto técnico ainda existe. Zero de oito recortes atingidos em 17/12. `templates/folha/_retrato_lista.html:17-20`.
- 2685 — **FECHAR**. Limitação do instrumento confirmado, dano funcional [nao verificado]. `diff_e3_sombra.py:46-69`.
- 2686 — **FATIA DE ESMERIL-7-ACHADOS**. Função órfã e testes permanecem. Remoção pela L-111. `retrato_folha.py:1747-1753`, `BACKLOG.md:1943`, `LEIS.md:139`. [nao verificado]
- 2689 — **FECHAR**. Divergência possível entre cortes empresariais, zero dias medidos em 17/12. `views_retrato.py:155-192`.
- 2690 — **FECHAR**. Aviso omite recorte inexistente. Zero ocorrência medida em 17/12. `views_retrato.py:224-229`.
- 2691 — **FECHAR entrada independente**. Seleção mais ampla que conjunto visível. Nenhuma preferência ou retrato nas empresas excluídas segundo a medida de 17/12. `views_retrato.py:155-177`, `BACKLOG.md:3595`.

Sondas, limites e referências detalhadas enviados ao agente principal. Nenhuma obra independente demonstrada neste lote.

## 01/01 19:29 · sessao 0a7bdbaedcd9 · - · - · origem=Ronald (tmux)

- **2609** JA FAZ A1/A2/A3/f1/f3/f5/f7 e mutantes P3/P6/P7c. `models.py:3061`, `fio.py:2969-2989`, `disputa_emissao.py:1190`, `declaracao_texto.py:306-310`, `veredito_lavrado.py:95-134`, `fio.py:1464-1488`, `test_e1_fila.py:113-139,304-339`. Saldos f2/f4 e outros não provados, FECHAR, acervo 0 08/11 (`app/docs/BACKLOG.md:2608`). Exemplo hipotético 22/12 às 21:01 BRT, a expiração usa dia 22 corretamente embora UTC seja 23.
- **2616** JA FAZ. Fecho inclui terminais, donos cruzados, pais, perguntas antigas; trava e reconfere antes da escrita (`disputa_emissao.py:1059-1138,1190`; `models.py:3264-3368`). Pousou 09/11 (`BACKLOG.md:2615`). [nao verificado]
- **2617** Declaração e início/reabertura pelo fio já consomem fecho (`declaracao_texto.py:306-310`, `fio.py:1052,1321`). Reabrir órfãs enterradas saiu em 17/11 (`config/crons.py:953-956`, LEIS:139). Validar usa inventário específico (`validacao.py:760-765`, `materializacao.py:2402-2441`). Disputa/S143, fim do fio, data_evento e `_gravar_estado` ainda travam escopos locais (`models.py:2331-2365,326-337`, `disputa_emissao.py:2204-2208`, `fio.py:1323,1693-1695`). Novo destino de outro colaborador proibido (`fio.py:2452-2469`). Histórico N=0 em 09/11. FECHAR por ausência de dano. MAPA-TRAVAS analisou lotes de atendimento e saiu aviso DIFF 0/0 (`CORTES.md:1192`, `BACKLOG.md:2242`). Sem teto novo.
- **2618** FECHAR. Docstring `None (nada a converter)` não afirma literalmente sem escrita no código atual (`disputa_emissao.py:1162`), mas pode gravar complemento e retornar None (`:1222-1226,1248-1252`). Exemplo hipotético 22/12 10h, 1 pergunta irmã gravada e nenhum órfão novo convertido. Custo Ch máx.1147/P máx.440 em 09/11, SQL [nao medido]. Docstring de teste :8 histórica sem efeito funcional. [nao verificado]
- **2621** JA FAZ (`juizes.py:1119-1158`, `tarefa_do_dia.py:1301-1330`, CORTES:870-871, LEIS:94). Pousou 09/11, teto original 2, 4 voltas anotadas (`BACKLOG.md:2620`). [nao verificado]
- **2622** Absorvida 90f3fa66b (`BACKLOG.md:2621`). Itens 11 e 12 JA FAZ. Explicador sempre recebe agora e carga da disputa inteira (`fio.py:666-668,446-465,738-748`); todas_respondidas usa C6 e par carimbo/texto (`fio.py:252-277,762-764`). C17 só DIFF (`diff_e3_sombra.py:144`), demais funções continuam para fins distintos. C6 expressamente conservado CORTES:957; L129 LEIS:151 e L130:153. Cruza API e vigia (arquivo `api/views.py:2500`, serviço `vigia_fio.py:644`), livro toques/ESMERIL e PIRAMIDE se mexer inscrição `core/juizes.py:315`. Sem obra autônoma.
- **2624** Crédito ainda escolhe destino vivo, senão pai (`raiox.py:72-93,179-189`); âncora do fio sempre prefere destino (`fio.py:100-117`). Exemplo hipotético dia 22/12 09h, pergunta aponta Ch2 terminal, pai Ch1 vivo: crédito Ch1 e fio Ch2. Sem dano demonstrado, são funções de finalidade explicitamente distinta. FECHAR, reabrir se medição provar dano.

**Sondas** (instruções ao pai já enviadas, execução nenhuma). Pela competência `janela_competencia(empresa,m,a)` (`folha/export.py:51-55`), usar `PerguntaDisputa` com `colaborador__empresa`, `data_evento__range` e `conversa=False` (`models.py:3051-3063`), contar conjunto `(colaborador_id,data_evento)` e colaboradores distintos.

- E1: `perguntas_com_destino_de_outro_colaborador()['pks']` (`fio.py:1871-1892`), recortar na consulta; complementar desigualdades de dono P/D e P/pai com `F`, `Q`. `reabrir_credor_de_pergunta_viva(p,executar=False)` mede possibilidade de terminal ressuscitável, sem escrever (`disputa_emissao.py:2113-2177`).
- Repasse recusado: `LogAuditoria.objects.filter(acao='repasse_recusado',modelo='Colaborador',valor_depois__motivo='universo_mudou_sob_trava',criado_em__date__range=(ini,fim),objeto_id__in=ids).values_list('objeto_id','criado_em')` (`core/models.py:359-371`, `disputa_emissao.py:1476-1480`). Dia do ato, não do trabalho; deadlock real [nao verificado].
- Custo: `fecho_do_repasse(c,orfaos_para_perguntar(c))` mede C/D/Ch/P com contador SQL SELECT e tempo, por colaborador e dias das perguntas alcançadas (`disputa_emissao.py:1059-1105`, `fio.py:914-925`).
- E3: comando existente `diff_e3_sombra --colab pk --inicio ini --fim fim --agora 2027-01-01T12:00:00-03:00` por colaborador e competência. Soma de `todos.diferentes` e pessoas com >0, por consumidor (o campo `colabs` do comando inclui todos, inclusive iguais). Proteção SELECT (`diff_e3_sombra.py:30-42,95-167`). Universo 232 de 11/11 não é impacto.
- Raios X: para cada pergunta do recorte, `a,b=creditos_perguntas(qs_vivos(f_colab=p.colaborador_id),conferir_vitalidade=True,perguntas_ids=[p.pk])`; agregar colab-dia quando `(a|b)-{chamado_que_lista(p)}` não vazio. `raiox.py:72-85,153-189`, `painel.py:139-160`, `fio.py:100-117`.

Corte estrutural geral CORTES:877 mantém POS-20 até palavra, salvo quebra de contrato/fio morto medida; não achei corte específico E1 no CORTES. Nenhuma abertura independente justificada nesses sete itens.

## 01/01 19:28 · sessao 581815d7902a · - · - · origem=Ronald (tmux)

Leitura concluída e referências enviadas ao agente principal. Nenhuma obra independente demonstrada nos itens examinados. Os saldos de divergência de cálculo pertencem à O280 ou exigem autorização sobre o motor (`app/docs/CORTES.md:3934-3943`). Nenhuma consulta executada em produção.

## 01/01 19:27 · sessao ce3a08560faf · - · - · origem=Ronald (tmux)

As seis linhas da PORTA não justificam obra independente agora.

- **2564 — ESPERA PALAVRA.** Foto continua válida após alteração no mesmo dia. O dado de 19/12 demonstra 8 colaboradores e 185 dias tocados, sem medir dinheiro. Autoriza invalidar a foto após alteração posterior? `app/folha/porta_export.py:1377-1417`, `app/docs/CORTES.md:954`.
- **2566 — JA FAZ** para competência anterior, retorno da tela e retenção individual por HE. **ESPERA PALAVRA** para restringir a conferência à empresa emitente e reter divergência real por pessoa. `app/docs/CORTES.md:1305-1308,1526-1529,3768`.
- **2575 — FECHAR** duplicação textual, tratamento residual de exceções e rótulos sem dano medido. **JA FAZ** prazo compartilhado e botão correspondente. Corrida existente permanece **FATIA DE DIA**. `app/folha/porta_export.py:879-880,931,940-943,1391-1417`.
- **2576 — FECHAR.** Falta isolamento por registro, mas o anexo registra caso inalcançável. `app/folha/porta_export.py:1351-1363`.
- **2577 — FECHAR.** Dois criadores ainda existem, protegidos por unicidade e releitura da linha concorrente. `app/folha/porta_export.py:1117-1125,1167-1204`, `app/inteligencia/models.py:103-106`.
- **2578 — FECHAR.** Relógio ainda repetido em partes do pedido. A identidade da tentativa preserva o dia nas transições principais. Dano em produção não demonstrado. `app/folha/porta_export.py:1077-1078,1113-1125,1285`. 

Sondas, exemplos e referências detalhadas enviados ao agente principal. Nenhum arquivo gravado.

## 01/01 19:25 · sessao 59972ceb248f · ENTRADA-LOTE59-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2522,2534,2547,2557

**Entrada de obra — 01/01/2027.** As 20 linhas existem na cópia, com numeração deslocada em −1. A tabela conserva os números do anexo. Confirmação independente do hash e acesso aos logs originais [nao verificado].

**Regra aplicada.** Menos de 10 colaboradores e nenhum dinheiro exportado errado leva à saída simples. Dependência de juiz em obra vira fatia da dona. Sem impacto comprovado e teto definido, a obra não abre. CLAUDE.md:255-283, app/docs/LEIS.md:124,138,160, app/docs/CORTES.md:1045,1208.

**Sondas abaixo, somente leitura.** Para cada empresa, executar separadamente nas competências 12/2026 e 01/2027, usando `i,f=janela_fechamento(mes,ano,empresa)`. `N(pares)` conta colaboradores distintos e pares distintos de colaborador/dia. Nenhuma sonda foi executada. app/ponto/janelas.py:66-78.

### Conferência dos itens

- **2512 — F5-H4.** O código já veta o POST sob absorção vigente, inclusive após a correção administrativa. O teste preserva a absorção ao corrigir o texto de 19:02 para 19:03. Falta a sequência integral pela tela [nao verificado]. Sonda: `PerguntaDisputa.objects.filter(data_evento__range=(i,f),decisoes__ato=DecisaoPergunta.ABSORCAO).distinct()`, selecionar absorção vigente com auditoria `acao='corrigir_resposta_admin', objeto_id=p.pk`, contar `N((p.colaborador_id,p.data_evento))`. Cruzamento possível com livro e ESMERIL em `app/api/views.py:2627`. app/chamados/services/disputa_emissao.py:1688-1700, app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-591, app/core/models.py:359-371.
- **2514 — CRON15.** Pousada 21/11 às 03:39, 17.031 testes verdes. O teste atual congela 21/10 às 12h e comprova uma folga transferida. A marca teve prazos posteriores, inclusive 14/12. Consulta de pessoas/dias inaplicável ao instrumento. app/docs/BACKLOG.md:2483-2484,2513, app/escala/tests/test_folga_segue_a_pessoa.py:27-75.
- **2519 — Comentários F5.** Ainda existem dois comentários desatualizados. O C6 já lê o ato composto. Efeito operacional do comentário inexistente. Acerto textual no próximo toque do arquivo. Sem cruzamento direto identificado. app/chamados/juizes.py:1606,1625,1780, app/docs/BACKLOG.md:2518.
- **2520 — Mutantes BUG-PAR.** O teste ainda omite `exportadas=1`. A porta real trata competência entregue e pergunta sem dia. Mutantes sobreviventes registrados em 21/11, comportamento atual [nao verificado]. Sonda: `PerguntaDisputa.objects.filter(pk__in=_carregar_universo_bug_par().U103,data_evento__range=(i,f))`, classificar pela `competencia_do_fato` e contar `N`. Pergunta sem dia fica em contagem separada. app/chamados/tests/test_bug_par_103.py:64-76,101-119, app/chamados/services/validacao.py:375-379.
- **2521 — T43.** Em 21/11, 10:4x, MAIN respondeu 29 consultas contra 28 esperadas; F5, 28 contra 27. O teste ainda compara cargas sem aquecimento equivalente. Reincidência atual [nao verificado]. Sonda: `L=carga_da_tarefa(cs,i,f,agora)`, `N((c.pk,d) for c in cs for d in dias if L.tarefa(c,d)!=tarefa_do_dia(c,d,agora))`. Medir consultas separadamente com `CaptureQueriesContext`. app/chamados/tests/test_e2_tarefa_do_dia.py:925-952, app/chamados/services/tarefa_do_dia.py:1301-1328.
- **2523 — Motivo do sucesso.** Ainda pode dizer “Pergunta validada” em “Ficaram de fora” após concorrência. Em 19/12, zero ocorrências em 1.922 validações. Dia/hora de caso real [nao verificado]. Sonda: `LogAuditoria.objects.filter(acao='validou_lote_tela',modelo='PerguntaDisputa').values_list('valor_depois',flat=True)`, extrair `recusados` cujo `motivo.startswith('Pergunta validada')` e consultar `PerguntaDisputa.objects.filter(pk__in=refs,data_evento__range=(i,f))` para `N`. Cura na origem seria `validacao.py`; HAIKU consome o serviço. app/chamados/services/validacao.py:1395-1417, app/chamados/views_cobrar.py:476-500, app/core/models.py:359-371, app/core/views_ia.py:188-200.
- **2525 — Previsto exportado.** Absorvida pela PREVISTO-ZERADO-SEM-GUARDA, no ar 19/12 às 02:32. Antes, seis mensais de 10/2026 perderam carimbo, sem mudança de valor. Em 19/12, fora da guarda: 0/684, 0/625, 0/610. Hoje o invalidante protege competência guardada, trancada ou com holerite. Sonda: `FechamentoMensal.objects.filter(mes=m,ano=a,previsto_em__isnull=False)`, selecionar exportadas por `marcos_da_competencia`, excluir protegidas por `empresas_com_competencia_guardada` e `motivo_que_barra_ato_humano`. Contar pessoas; dias efetivamente atingidos [nao verificado]. app/ponto/models.py:403-458, app/ponto/services/fechamento.py:2118-2135, app/docs/BACKLOG.md:1555,2524.
- **2529 — B2b-F0.** Pousada 24/11, 05:4x, efeito inicial zero. Coletor e retenção já têm consumidores reais. Sonda: `LogAuditoria.objects.filter(acao='pergunta_retida_competencia_entregue')`, extrair `valor_depois['perguntas_retidas']` e consultar perguntas desses PKs por `data_evento__range=(i,f)`, contando `N`. Mede retenções, dano [nao medido]. app/chamados/reconciliador.py:516-533,1772-1786, app/chamados/fio.py:2120-2177.
- **2530 — E4C-F8.** Pousada 30/11 às 03:30. Flip antigo/novo igual por PK. A leitura vigente usa o ato. Sonda: comparar leitura dos atos de `PerguntaDisputa.objects.filter(data_evento__range=(i,f),conversa=False)` pelo juiz real com os leitores de procedência e flip. Os nove sítios originais completos [nao verificado]. app/docs/BACKLOG.md:2529, app/chamados/models.py:4199-4237, app/ponto/services/procedencia_batida.py:45-70.
- **2531.1 — Dois horizontes.** Curado. No teste, retratação posterior às 13h: às 12:59:59 dá veto temporal; às 13h, slot E, tanto avulso quanto lote. Sonda: para cada pergunta da competência, comparar `pergunta_viva(p,agora=t)` com a leitura carregada por `carga_da_vida(carga_da_tarefa([c],i,f,t),perguntas)`, contar divergências por pessoa/dia. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:71-122, app/chamados/juizes.py:394-418,1622-1627.
- **2531.2 — Três cortadores.** Curados. Teste de 20/10: resposta 07:11 às 11h, resposta 07:13 às 13h, consulta às 12h retorna 07:11. Sonda: comparar `pergunta_respondida(DecisaoPergunta.composta(p,agora=t))` com `_fatos_das_perguntas(perguntas,t)['leituras'][p.pk].respondida` e a projeção temporal, por pessoa/dia. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:125-141, app/colaboradores/services/calendario.py:734-750, app/escala/services/cadastro_realidade.py:575-584, app/chamados/services/tarefa_do_dia.py:406-455.
- **2531.4 — Relógios próprios.** Ainda há dupla leitura de relógio na ficha. Exemplo hipotético: chamada iniciada 31/12 às 23:59:59 e terminada 01/01 às 00:00:00 pode combinar competências diferentes. Caso real [nao medido]. Sonda mínima: relógio congelado atravessando meia-noite nas duas funções. Não existe consulta histórica exata pelos modelos [nao verificado]. app/colaboradores/services/ficha.py:117-119,282.
- **2531.5 — Teto e UTC.** O flip ainda admite validação futura quando omite `agora`. Entrada semelhante fechada hoje às 08:15 por ausência de caso real. A procedência ainda formata UTC diretamente: exemplo hipotético, 31/12 às 22h30 local pode mostrar 01/01. Sonda: `PerguntaDisputa.objects.filter(data_evento__range=(i,f)).filter(P.q_validada_pelo_ato(desde=t-timedelta(days=30)),~P.q_validada_pelo_ato(desde=t-timedelta(days=30),agora=t),via_resolucao=P.VIA_PARIDADE_RECUSADA)`; procedência, comparar data UTC com local nas `Batida` ligadas por `pergunta_origem`. Impacto [nao medido]. app/ponto/services/flip_auto.py:130-149, app/ponto/services/procedencia_batida.py:78, app/docs/BACKLOG.md:1365.
- **2531.6 — RED em memória.** Superado por teste ORM com perguntas e atos reais. Pouso registrado em 05/12, 12:24, com complemento em 06/12, 17:20. Sem população própria para contar. app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:14-141, app/docs/BACKLOG.md:2530, app/docs/RELATO.md:7419.
- **2532 — DST C6.** No ar 19/11, 11:4x. Retenção usa a mesma função D3 para ponteiro e origem; teste preserva J3. Sonda: `LogAuditoria.objects.filter(modelo='ChamadoColaborador',acao='retratacao_retida_justificativa_alheia')`, extrair IDs em `valor_depois['justificativa_pendente']` e `['em_aprovacao']`, consultar `Justificativa.objects.filter(pk__in=ids,data_turno__range=(i,f))` e contar `N`. app/chamados/reconciliador.py:442-468,503-513, app/ponto/services/justificativa.py:501-531, app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:32-50.
- **2533 — DST C7.** Pousada 19/11. O sistema relê ponteiro e retenção dentro da trava. J3 indevidamente rejeitada caiu de 3/12 para 0/12 na prova. Mesma sonda do C6; ocorrências históricas da corrida [nao medido]. app/chamados/reconciliador.py:570-595, app/ponto/tests/test_dst_l2_jz1_c7_retencao_sob_trava.py:116-131,230-264.
- **2535 — Leitores C11.** O card ainda lê `dia.folga`; chip e ícone leem a classe decidida. Em 19/11 foram medidos 56.362 dias na troca de rótulo, sem medir o card. Sonda: para cada colaborador, `dias=espelho_do_colab(c,hoje,i,f,agora=t,periodo_exato=True)['dias']`, chamar `montar_semanas(dias,hoje,colaborador=c,agora=t)` e contar classe presente sem card, além de card existente só por `folga`. São candidatos, dano [nao medido]. Os 13 leitores originais e seus cruzamentos completos [nao verificado]. app/ponto/services/espelho.py:158-205,347,715, app/templates/ponto/espelho.html:181-210, app/docs/BACKLOG.md:2535.
- **2537 — Selo C11 inalcançável.** Ainda injeta combinação de folga/feriado com pendência. Caso real pela A2 e obrigação de mostrar ambos os rótulos [nao verificado]. Sonda anterior, contando dias com `folga`, `_pendente_do_dia is not None`, `_cobertura_folha is None` e `classe_dia is None`. Nenhuma medida específica apresentada. app/ponto/tests/test_espelho_decidiu_icone.py:232-251, app/ponto/precedencia.py:289-304,448-501.
- **2543 — Escritor fora da porta.** Fechada em 20/12: zero dos 78 chamados divergentes passam nas guardas, zero em exportadas. Os escritores ainda existem. Sonda de candidatos: `ChamadoColaborador.objects.filter(modulo_origem__in=['batida_ausente','turno_aberto'],justificativa_relacionada__status='pendente',justificativa_relacionada__data_turno__range=(i,f)).exclude(justificativa_relacionada__chamado_origem_id=F('pk'))`, contar pessoa/data_turno. app/ponto/services/entrada_sincronizada.py:28-47, app/ponto/services/triagem_batida.py:594-632, app/chamados/models.py:52-88.
- **2545.1 — Gestor titular.** Ainda pode apagar o rótulo de espera do próprio chamado. Dia/hora e número reais [nao medido]. Sonda: para colaboradores com usuário e `_is_gestor(c.usuario)`, obter `chamados_visiveis_colab(c,hoje=t)` e `carga_dos_cartoes_do_fio`, contar perguntas vivas que `espera_o_texto_do_colaborador(p)` confirma, pelo dia de turno na competência. app/chamados/views.py:247-264,614, app/chamados/models.py:3037-3077.
- **2545.2 — Ticket externo.** Curado: ticket externo prevalece sobre PK local. Em 23/12 havia zero tickets externos entre 45.705 chamados. Sonda de colisões: `ChamadoColaborador.objects.filter(ticket_id_glpi__isnull=False,criado_em__date__range=(i,f)).filter(Exists(ChamadoColaborador.objects.filter(pk=OuterRef('ticket_id_glpi'),ticket_id_glpi__isnull=True).exclude(pk=OuterRef('pk'))))`, agrupar colaborador/data de criação. app/chamados/views.py:275-288, app/chamados/models.py:52-83.
- **2545.3 — GET v2.** Absorvida pela RF2 em 21/12, 09:40. Consulta e julgamento compartilham carga. Antigo: até 28 consultas com cinco perguntas. Nova medida de execução [nao verificado]. Sonda mínima: carga real com uma versus cinco perguntas mortas datadas, agrupadas por colaborador/data_evento, medindo consultas. Cruzava livro e ESMERIL em `app/api/views.py`. app/api/views.py:1016-1042,1118-1148, app/api/tests/test_rotulo_da_espera_no_app.py:261-320, app/docs/RELATO.md:4587.
- **2547 — Lote DP.** No ar 14/12, 23:17. As portas lote e avulsa travam, releem e gravam somente a decisão. Sonda de candidatos: `Justificativa.objects.filter(data_turno__range=(i,f),status='rejeitada').values_list('colaborador_id','data_turno').distinct()`. Sobrescritas históricas [nao medido]. Arquivo comum com livro: app/ponto/views.py:1897-1962, app/ponto/services/justificativa.py:539-572.
- **2547.F1 — POST do app.** Absorvido em 19/12. Teste intercalado às 08h de 25/11: um registro preservado e HTTP 409 quando a decisão já mudou. Leitura de candidatos igual à anterior. Cruzamento com livro e ESMERIL em `app/api/views.py:1979-1987`. app/ponto/services/justificativa.py:128-166, app/ponto/tests/test_envio_justificativa_unico.py:803-829. F2–F7, conteúdo do laudo [nao verificado].
- **2548 — Regularização.** A ordem inversa permanece documentada; a transação aborta inteira. MAPA-TRAVAS mediu zero pessoas/dias em 20/12, 18:08. Saída simples, aviso. Sonda: `LogAuditoria.objects.filter(acao='regul_retorno',modelo='Justificativa',criado_em__date__range=(i,f))`, consultar justificativas pelos `objeto_id` e contar `N`. Deadlock abortado não se mede por essa trilha. app/ponto/services/regularizacao.py:86-104,142-152, app/ponto/services/justificativa.py:291-296, app/docs/RELATO.md:1791.
- **2558 — Login público.** Ainda herda autenticação de sessão. O defeito de contrato permanece. Entre 12 e 19/12, 201 respostas e oito HTTP 403; causa individual [nao verificado]. A entrada já foi encerrada em 19/12 às 17:33. Contagem exata de pessoas/dias recusados exige telemetria de requisição indisponível. Cruzamento com livro e ESMERIL: app/api/views.py:219-221, app/api/views_core.py:197-199, app/config/settings/base.py:33-44, app/docs/RELATO.md:6986.
- **2559 — Próxima batida.** O servidor entrega os dois campos e grava pelo juiz do tipo. Entre 04 e 16/12, 89–167 batidas/dia com campos discordantes, zero tipo gravado errado. Sonda: `Batida.objects.filter(origem='app',canal='apk',retratada_em__isnull=True,timestamp__date__range=(i,f))`, comparar `('S' if turno_aberto_de(c,t) else 'E')` com `proximo_tipo_de(c,t)`, usando `t=b.timestamp-timedelta(microseconds=1)` e agrupar pelo dia de turno. Botão efetivamente visto e estado histórico completo [nao verificado]. app/api/views.py:326-329,591-603, app/ponto/turnos.py:2672-2703, app/ponto/models.py:27-72.
- **2559 — PingGeo.** Em 17/12: 17 pings, dez pessoas, zero sem precisão. Sonda: `PingGeo.objects.filter(timestamp__date__range=(i,f),accuracy__isnull=True).annotate(dia=TruncDate('timestamp')).values_list('colaborador_id','dia','provider').distinct()`. `provider` existe no modelo; origem do cliente [nao verificado]. app/ponto/models.py:1046-1066, app/docs/BACKLOG.md:2558.

**Cortes e tetos.** Teto zero para novas obras independentes deste lote. PREVISTO exige `!` para gravado exportado, conforme PREVISTO-DOIS-INVALIDADORES-1812-2316; o saldo espera caso real medido. MAPA-TRAVAS-ABRE-V2-2012-1515 autorizou leitura, concluída com aviso para regularização. REGISTROS-E-O10D-1611 destinou o app à próxima versão Android/iOS, sem build exclusivo. Nenhuma alteração de motor, escala, vínculo ou migration está proposta. Os cortes literais de 20/11 e 21/11 citados nas linhas [nao verificado]. app/docs/CORTES.md:937,1097,1192-1197, CLAUDE.md:193-196.

**ESPERA PALAVRA.** Se os resíduos 2531.4 e 2531.5 forem mantidos no ESMERIL-V2 como novas fatias, o corte de 29/12, 03:30, exige outra palavra de Ronald. Pergunta: **autoriza abrir a fatia dos relógios e da data da procedência após medir o alcance real?** Por ausência de caso comprovado, a saída desta entrada é fechar. app/docs/CORTES.md:3751, app/docs/BACKLOG.md:2530, CLAUDE.md:264-269.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2512 | H4 | JA FAZ | Absorção protegida sob trava | app/chamados/services/disputa_emissao.py:1688 |
| 2514 | CRON15 | FECHAR | Pousada e prazo superado | app/docs/BACKLOG.md:2513 |
| 2519 | Comentários | FECHAR | Acabamento no próximo toque | app/chamados/juizes.py:1606 |
| 2520 | Mutantes | FECHAR | Lacuna de teste sem dano provado | app/chamados/tests/test_bug_par_103.py:64 |
| 2521 | T43 | FECHAR | Aquecimento de uma consulta | app/chamados/tests/test_e2_tarefa_do_dia.py:925 |
| 2523 | Motivo | FECHAR | Zero em 1.922 validações | app/docs/BACKLOG.md:2522 |
| 2525 | Previsto | JA FAZ | Proteção absorvida por outra obra | app/docs/BACKLOG.md:1555 |
| 2529 | F0 | JA FAZ | Instrumentos possuem consumidores | app/chamados/reconciliador.py:1772 |
| 2530 | F8 | JA FAZ | Migração pousada | app/docs/BACKLOG.md:2529 |
| 2531 | 1 | JA FAZ | Horizonte compartilhado | app/chamados/juizes.py:1622 |
| 2531 | 2 | JA FAZ | Leitura temporal unificada | app/chamados/services/tarefa_do_dia.py:406 |
| 2531 | 4 | FECHAR | Relógio duplicado sem ocorrência medida | app/colaboradores/services/ficha.py:282 |
| 2531 | 5 | FECHAR | Sem caso de validação futura | app/docs/BACKLOG.md:1365 |
| 2531 | 6 | JA FAZ | Prova ORM existente | app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:14 |
| 2532 | C6 | JA FAZ | Retenção pela mesma autoridade | app/chamados/reconciliador.py:442 |
| 2533 | C7 | JA FAZ | Retenção relida sob trava | app/chamados/reconciliador.py:570 |
| 2535 | Card | FECHAR | Divergência potencial sem dano medido | app/ponto/services/espelho.py:158 |
| 2537 | Selo | FECHAR | Falta caso real com prejuízo | app/ponto/tests/test_espelho_decidiu_icone.py:232 |
| 2543 | Escritores | FECHAR | Zero de 78 passam nas guardas | app/docs/BACKLOG.md:2542 |
| 2545 | 1 | FECHAR | Rótulo incorreto sem alcance medido | app/chamados/views.py:247 |
| 2545 | 2 | JA FAZ | Ticket externo tem prioridade | app/chamados/views.py:275 |
| 2545 | 3 | JA FAZ | RF2 unificou a consulta | app/api/views.py:1118 |
| 2547 | Lote | JA FAZ | Releitura e decisão sob trava | app/ponto/services/justificativa.py:539 |
| 2547 | F1 | JA FAZ | POST preserva decisão concorrente | app/ponto/services/justificativa.py:128 |
| 2547 | F2–F7 | FECHAR | Entrada sem prova disponível | app/docs/BACKLOG.md:2546 |
| 2548 | Travas | FECHAR | MAPA-TRAVAS mediu zero afetados | app/docs/RELATO.md:1791 |
| 2558 | Login | FECHAR | Entrada encerrada, oito recusas possíveis | app/docs/RELATO.md:6986 |
| 2559 | App | FATIA DE Android/iOS | Contrato da próxima versão | app/docs/CORTES.md:937 |
| 2559 | PingGeo | FECHAR | Zero pings sem precisão | app/docs/BACKLOG.md:2558 |

**Nenhum pedido de construtor abre.** As sobras não demonstraram impacto suficiente para obra independente pela ENTRADA-DE-OBRA. CLAUDE.md:255-283.

## 01/01 19:25 · sessao 6d46eebc04fa · ENTRADA-LOTE61-0101 · leitura · origem=Code

RESUMO: achado | proximo: [nao verificado] | onde: BACKLOG.md:2628

O anexo contém 22 registros. A conferência do código, dos modelos e dos cortes permanece [nao verificado]. Não há conclusão segura sobre qual obra pode abrir.

## 01/01 19:23 · sessao ec8ff9755b7a · - · - · origem=Ronald (tmux)

- 2529 F0 — JA FAZ. Coletor já ligado no consumidor do outbox. `app/chamados/reconciliador.py:1772-1786`. Retenções históricas consultáveis pela trilha em `:516-533`.
- 2530 F8 — JA FAZ, pousada 30/11. `app/docs/BACKLOG.md:2529`, `app/chamados/models.py:4199-4237`.
- 2531(1,2,6) — JA FAZ. Teste ORM prova corte temporal, duas respostas e validação posterior. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:14-141`.
- 2531(4,5) — FECHAR pela ausência de dano demonstrado ou ESPERA PALAVRA caso sejam mantidos como fatia do ESMERIL. Relógio duplicado na ficha e data UTC na procedência persistem. `app/colaboradores/services/ficha.py:117,282`, `app/ponto/services/procedencia_batida.py:78`, `app/ponto/services/flip_auto.py:136`, `app/docs/CORTES.md:3751`.
- 2532, 2533 — JA FAZ. A mesma autoridade D3 lê ponteiro e origem, sob trava na retratação. `app/ponto/services/justificativa.py:501-531`, `app/chamados/reconciliador.py:442-468,562-595`.
- 2535 — FECHAR. Card ainda usa grade independente do chip, porém dano específico [nao medido]. `app/ponto/services/espelho.py:158,190,347,715`, `app/templates/ponto/espelho.html:181-187`. Identificação dos 13 leitores originais [nao verificado].
- 2537 — FECHAR. Teste permanece inatingível pela A2 real para atestado pendente sobre folga. Falta legislação visual exigindo ambas as classes e medida de dano. `app/ponto/tests/test_espelho_decidiu_icone.py:185-194,232-251`, `app/ponto/precedencia.py:289-304,448-501`, `app/ponto/services/dia_decidido.py:406-412,475-481`.

Consultas, exemplos com datas e cortes enviados ao agente principal.

## 01/01 19:23 · sessao d4d81bb8669f · - · - · origem=Ronald (tmux)

| BACKLOG anexo | Item | Saída | Motivo | Evidência |
|---|---|---|---|---|
| 2543 | Escritores | FECHAR | Zero divergências passam pelas guardas. | BACKLOG.md:2542 |
| 2545 | 1 | FECHAR | Defeito de apresentação vigente, alcance desconhecido. | chamados/views.py:247-264 |
| 2545 | 2 | JA FAZ | Ticket externo prevalece sobre PK local. | chamados/views.py:275-288 |
| 2545 | 3 | JA FAZ | RF2 unificou instâncias e consulta em 21/12. | RELATO.md:4587 |
| 2547 | Lote/F1 | JA FAZ | Trava, releitura e decisão preservada nas duas portas. | ponto/services/justificativa.py:128-166,539-572 |
| 2548 | Regularização | FECHAR | MAPA-TRAVAS mediu zero pessoas e dias. | RELATO.md:1791 |
| 2558 | Login | FECHAR | Oito recusas possíveis, causa desconhecida. | RELATO.md:6986 |
| 2559 | App | JA FAZ | Servidor entrega próxima batida e grava tipo correto. | api/views.py:326-329,591-603 |
| 2559 | PingGeo | FECHAR | Zero sem accuracy de 17 pings em 17/12. | BACKLOG.md:2558 |

Detalhamento e sondas enviados ao agente principal. Nenhum construtor independente indicado.

## 01/01 19:22 · sessao 895574f919c0 · - · - · origem=Ronald (tmux)

Nenhum dos sete itens abre obra independente.

- 2512 — **JA FAZ**. Veto sob trava da absorção vigente, com correção administrativa preservada. Falta reproduzir sequência integral pela tela. `app/chamados/services/disputa_emissao.py:1688-1700`, `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-591`.
- 2514 — **FECHAR**. Pousada em 21/11, prazo superado por outros avais, teste congelado em 21/10 às 12h. `app/docs/BACKLOG.md:2513,2483-2484`, `app/escala/tests/test_folga_segue_a_pessoa.py:27-29`.
- 2519 — **FECHAR**. Comentários antigos persistem, corrigíveis no próximo toque do arquivo. `app/chamados/juizes.py:1606,1780`.
- 2520 — **FECHAR**. Cobertura incompleta de mutantes, porta existente guarda competência entregue e ausência de dia. `app/chamados/tests/test_bug_par_103.py:64-76`, `app/chamados/services/validacao.py:375-379`.
- 2521 — **FECHAR**. Uma consulta de aquecimento historicamente medida. Reincidência atual [nao verificado]. `app/chamados/tests/test_e2_tarefa_do_dia.py:925-952`.
- 2523 — **FECHAR**. Mensagem incorreta ainda possível, zero casos em 1.922 validações medidas em 19/12. `app/chamados/services/validacao.py:1395-1417`, `app/docs/BACKLOG.md:2522`.
- 2525 — **JA FAZ**. Absorvida pela PREVISTO-ZERADO-SEM-GUARDA, proteção das competências guardadas, trancadas e com holerite conforme regra. `app/ponto/services/fechamento.py:2118-2135`, `app/docs/BACKLOG.md:1555`, `app/docs/CORTES.md:1097`.

Consultas e demais evidências encaminhadas ao agente principal. Todos os itens permanecem com teto zero para obra independente, conforme `CLAUDE.md:255-283`.

## 01/01 19:20 · sessao cf42f5503e4a · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/ponto/livro_marcacao.py:43

Troca aplicada integralmente. Os três hashes dos arquivos resultantes coincidem com os do anexo `x_1_troca.patch`. Concordo com a troca. [nao verificado]

### Decisões

- **L-1.** Cada confirmação grava uma linha `nav_conf`. O pedido grava `navegador`. `app/ponto/livro_marcacao.py:43-48`.
- **L-2.** A confirmação grava a hora do aparelho vazia. `app/ponto/livro_marcacao.py:33-47`.
- **L-3.** Passe, relógio monotônico e reconhecimento do pedido removidos. As três chaves necessárias à batida foram preservadas. `app/ponto/views.py:343-352`.
- **L-4.** Duração medida após sair da transação e descontada nas três portas. `app/ponto/livro_marcacao.py:38-40`, `app/ponto/services/triagem_batida.py:645`, `app/api/views.py:530`, `app/api/views_core.py:508`.
- **L-5.** Janela de 14 horas removida. Confirmação sem batida ganha motivo próprio. `app/ponto/livro_marcacao.py:71-86`.
- **L-6.** Prova das três portas inclui um segundo durante a gravação e outro ao terminar. `app/ponto/tests/test_livro_da_marcacao.py:225-250`.

### Teto

Medido por `git diff --numstat HEAD~1`, incluindo a migration.

| Categoria | Total | Teto |
|---|---:|---:|
| Produto | 199 | 240 |
| Teste | 370 | 370 | [nao verificado]

### RED e mutantes

Em `app/ponto/tests/test_livro_da_marcacao.py`:

| Teste | RED esperado na BASE e mutante | [nao verificado]
|---|---|
| `test_RED_toda_confirmacao_ganha_linha`:206 | A BASE deixa a chave do passe e suprime a primeira linha de confirmação. Mutante que retorna antes de registrar uma confirmação. |
| `test_RED_navegador_confirmacao_e_saida_com_pendencia`:194 | A BASE deixa de registrar uma das confirmações. Mutante que suprime a gravação de confirmação de entrada. |
| `test_RED_contagem_hora_anterior_e_confirmacao_tardia`:328 | A BASE absorve o pedido pela janela de 14 horas e não classifica `confirmacao`. Mutantes que restauram essa janela ou retiram o motivo próprio. |
| `test_RED_com_e_sem_o_livro`:242 | Mutante que mede a duração antes de sair da transação. A hora da batida deve divergir. |

Execução e certificação dos RED e mutantes [nao verificado].

### Passe e caminhos sem linha

- Nenhum resto do passe encontrado no código. A verificação das sessões está prevista em `app/ponto/tests/test_livro_da_marcacao.py:222`. Sessões persistidas [nao verificado].
- Nenhum desvio adicional encontrado no fluxo normal do formulário após o primeiro acesso. O livro é chamado antes da triagem. `app/ponto/views.py:265-284`.
- **Ressalva herdada:** um POST comum com hora do aparelho idêntica a outra já gravada pode ter a inserção ignorada pela unicidade. `app/ponto/livro_marcacao.py:39`, `app/ponto/models.py:132-136`. Os formulários conferidos não produzem esse campo. `app/templates/ponto/triagem/apto.html:86-91`, `app/templates/ponto/triagem/turno_confirmar.html:8-13`. Ocorrência real [nao verificado].

Diff restrito aos três arquivos autorizados, sintaxe Python conferida e `git diff --check` limpo. Entregue na cópia, sem commit. Suíte, banco e certificação aguardam a sessão. [nao verificado]

## 01/01 19:20 · sessao 40e98b006dd3 · GESTAO-HE-FORMA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutante e suíte | onde: app/ponto/services/gestao_he.py:400

Troca aplicada integralmente. Os quatro hashes dos arquivos coincidem com o anexo. Concordo com todas as linhas propostas. [nao verificado]

- **C-1:** conta somente colaboradores com dias sem decisão. Botão e confirmação usam essa conta. (`app/ponto/services/gestao_he.py:400`, `app/templates/ponto/gestao_he.html:83,347`)
- **C-2:** praça, posto, dono e colaborador individual ocultam o botão global. Busca e estado sem decisão preservam o gesto. (`app/ponto/services/gestao_he.py:400`, `app/templates/ponto/gestao_he.html:61`)
- **C-3:** ambos os caminhos devolvem `ciencia_alcanca`. (`app/ponto/services/gestao_he.py:279,400`)
- **C-4:** preservados os totais da listagem e do PDF. (`app/ponto/services/gestao_he.py:401`, `app/ponto/views.py:863`)

**Recortes:** nenhum produz divergência no botão global, considerando o mesmo retrato e decisões. A conta deriva da lista percorrida pelo gesto. (`app/ponto/services/gestao_he.py:371–400,462–465`)

**RED-CERTO:** na base, falta a chave `ciencia_alcanca`. O mutante que substitui a soma por `len(saida)` deve produzir `(2, 2)` diante do esperado `(2, 1)`. (`app/ponto/tests/test_tela_gestao_he_forma_b.py:187`)

**Teto conferido pelo diff**

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 8 | 20 |
| Teste | 20 | 45 | [nao verificado]

Maior linha acrescentada com 143 colunas. `git diff --check` limpo.

Execução do RED, mutante e suíte [nao verificado]. Entrega na cópia, sem commit. [nao verificado]

## 01/01 19:14 · sessao 96b5fd1b864b · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar brief e abrir RED | onde: CLAUDE.md:213 [nao verificado]

**a) Conferência por item**

- (1) Verde. Gravar antes do julgamento respeita o propósito original do livro. `app/docs/CORTES.md:4961`.
- (2) Verde. Retirar o passe e seus testes atende à L-111. `app/docs/LEIS.md:139`.
- (3) Verde. A decisão da numeração fica para a parte 2 e o vigia permanece informativo. `app/docs/CORTES.md:4954`, `.claude/skills/crons-e-tabuleiro/SKILL.md:14`.
- (4) Verde. A hora vazia na confirmação é compatível com o formulário existente. `app/templates/ponto/triagem/turno_confirmar.html:8`.
- (5) Verde. Preserva a hora gravada pela porta única da batida. `app/ponto/registro_batida.py:230`.
- (6) Verde. O desvio anterior à porta está expressamente reservado à parte 3. Anexo `x_4_tres_destravas.txt:9`. [nao verificado]
- (7) Verde. A nova volta e seu teto foram expressamente autorizados. Anexo `x_1_aval.txt:12`, `CLAUDE.md:214`. [nao verificado]

**b) Caso de origem**

- 18:50 — apresenta a confirmação e nenhuma batida nasce. `app/ponto/views.py:337-351`.
- 18:51 — grava uma entrada e devolve a tela de sucesso. `app/ponto/services/triagem_batida.py:721-732`, `app/ponto/services/triagem_batida.py:776-785`.
- 18:53 — devolve `ja_registrada` com o ID da entrada das 18:51. Nenhuma nova batida, pela janela de cinco minutos. `app/ponto/services/triagem_batida.py:685-689`.
- Observação 1. O caso precisa de turno aberto inferior a 14 horas, sem colisão ou outra entrada recente. `app/ponto/views.py:297-337`, `app/ponto/registro_batida.py:190-227`.

**c) Outros caminhos sem linha**

- Não identifiquei outro caminho normal de E/S, desde que o livro grave logo após identificar a pessoa e o tipo, antes da triagem. `app/ponto/views.py:267-294`.
- Tipo ausente ou estranho fica fora do ramo E/S. Desligado com sessão válida passa pela triagem. `app/ponto/views.py:367`, `app/ponto/services/triagem_batida.py:35-126`.
- Comunicado desvia apenas GET. A pergunta de confirmação e as respostas antecipadas ficam depois da gravação proposta. `app/ponto/views.py:274-278`, `app/ponto/views.py:350`, `app/ponto/services/triagem_batida.py:689`.
- Observação 2. Existe também `confirmacao_foto_nome`, usada na recuperação original da foto. Preservar esse comportamento na prova. `app/ponto/views.py:349`, `app/ponto/services/triagem_batida.py:524`.
- Observação 3. Pedido comum reenviado com hora preenchida idêntica merece conferência da unicidade herdada. Produtor desse caso no formulário [nao verificado]. `app/templates/ponto/triagem/apto.html:86-91`.

**d) Hora da batida**

- A prova abrange as três portas. Navegador lê `agora` em `app/ponto/services/triagem_batida.py:645`. APIs leem em `app/api/views_core.py:501` e `app/api/views.py:523`.
- A duração completa da gravação precisa chegar à compensação em cada porta. A brecha do DELETE apontada no anexo era específica do navegador. Anexo `x_2_ultima_volta.txt:7`, `app/ponto/livro_marcacao.py:65-68` [nao verificado na cópia].

**e) Vez, teto e rito**

- Corretos. Vaga fora do motor, comboio posterior ao c76, vigia na subida seguinte. 240/370 no total com migration, uma volta e um acerto. Anexo `x_1_aval.txt:14-16`.
- Seguram somente as classes expressamente enumeradas no TETO, além dos portões obrigatórios do rito. Anexo `x_1_aval.txt:16`, `CLAUDE.md:175-178`.
- Rito compatível com mão única, suite certificada, APROVA-DIFF e merge/deploy no mesmo ato. `CLAUDE.md:163-178`, `app/docs/LEIS.md:135`.
- Observação 4. A cópia não contém o livro guardado nem os arquivos físicos dos anexos. A ref, o tamanho 227/370, as medidas de produção e as provas executadas permanecem [nao verificado].

## 01/01 19:12 · sessao f1fa63621734 · ENTRADA-LOTE58-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/motor_calculo_v2.py:3325

A numeração do BACKLOG da cópia está deslocada uma linha em relação ao anexo. Uso a numeração do anexo nos itens e a da cópia nas referências. O hash Git, os logs externos e a produção atual estão [nao verificado].

A regra de entrada exige medida pela função real, estratificação, dono e teto. Obras absorvidas não ganham construtor independente. CLAUDE.md:255-283; app/docs/CORTES.md:1094,1208.

## E4D — Projeção e absorção

- **2463 — ATO-DE-CONCLUSAO.** Arquivada em 18/12, absorvida pela E4D. A lista de atos ainda não contém CONCLUSAO, e o materializador pode carimbar sem esse ato. Dano [nao medido]. Sonda Q1. Migration e backfill em exportada exigem `!`. app/docs/BACKLOG.md:2462,850; app/chamados/models.py:4867-4879; app/chamados/services/materializacao.py:2310-2322.
- **2464 — PROJECAO-UM-ESCRITOR, itens 3–5 e complementos.** D3 respondida, construção condicionada à sequência registrada. `resposta_display` lê o ato, mas a composta e o raio-X ainda consomem a coluna. Exemplo sintético, 12/12 às 09h, ato com resposta 08h30 e coluna 09h: duas respostas, quando deveria haver uma. Medida de 20/11: 16 literais, zero comparáveis. D3 tem dois elegíveis e 109 entregues. Sonda Q2. app/docs/BACKLOG.md:2463; app/chamados/models.py:4511-4516,5184-5197; app/chamados/services/raiox.py:162-176.
- **2464 — RAIZ, F0/F1 e pergunta 29.** O desenho pertence à RAIZ-DA-DISPUTA. O corte de 20/11 exige censo fechado e aval próprio após F5, CADEIA e FERIADO. B2b ainda consta condicionada. **ESPERA PALAVRA.** Autoriza retomar a F1 com censo fechado? app/docs/CORTES.md:978-979,983; app/docs/BACKLOG.md:848,2656.
- **2465 — ENSAIO-PARA-O-CONTRATO.** Absorvida. `_resolver` já passa pelo carimbo com validação. A ausência registra ABSORCAO adicional, L-130 devolve por REABERTURA, o limite de reabertura permanece dois e as FKs permanecem SET_NULL. Ensaio registrado: 6.393 eventos, dois consumidores movidos, 5.389 legadas sem absorção e aproximadamente 47 puladas. Resultado atual [nao verificado]. Sonda Q3. app/docs/BACKLOG.md:2464; app/chamados/models.py:2661-2698,3900-3926,4889-4894; app/chamados/services/materializacao.py:1240-1268; app/chamados/services/validacao.py:476-499.
- **2466 — ATO-FUTURO.** Fecha pela peneira de 19/12, zero nas competências 10–12 e na sombra de 22/11. Exemplo sintético, 12/12 às 10h, ato às 10h10: a compensação toma 10h10, a tarefa às 10h ignora e o modal integral lê. A regra sobre nascimento futuro ainda está [nao verificado]. Sonda Q4. app/docs/BACKLOG.md:2465; app/chamados/models.py:4989-4992,5264-5296; app/chamados/services/tarefa_do_dia.py:419-422.
- **2467 — PUREZA-CONSTANTE.** Parcialmente feita. Constante de módulo existe, classe reexporta e juiz ainda lê a classe. Nove harnesses, dano [nao medido]. Sonda mínima é a leitura dos consumidores e a Q2 para divergência. Só registro de 20/11, texto literal do corte em CORTES [nao verificado]. app/chamados/models.py:3017,3148; app/chamados/juizes.py:1617; app/chamados/tests/test_e4c_f5_selo_chamada.py:298-300; app/docs/BACKLOG.md:2466.
- **2507 — CORRIDAS.** Absorvida. Recusa entre irmãs, automático em empate e elegibilidade em validar/recusar/corrigir já relidos sob trava. Exemplo sintético, 12/12 às 09h, resposta humana gravada primeiro: automático retorna False e preserva uma resposta, como deve. Grupo por coluna permanece na dona. Sonda Q2, dano [nao medido]. app/chamados/services/materializacao.py:1210-1268,1337-1347; app/chamados/services/disputa_emissao.py:1908-1953; app/chamados/services/validacao.py:769-792,1062-1085; app/chamados/services/acoes_disputa.py:473-504.
- **2508 — ANCORA-FORA-CONTADA.** Absorvida. O teste cobre duas recusadas, dependente pendente, zero cobranças e uma trilha `sem_grupo_recuperavel`. O chamador descarta a lista devolvida. Sonda Q5, dano [nao medido]. app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:241-273; app/chamados/services/materializacao.py:1255-1297; app/chamados/services/disputa_emissao.py:1782.
- **2509 — H4.** Fantasma já relido sob trava. `encerrar_por_fato_no_espelho` e descarimbo ainda têm o resíduo descrito. Estado-alvo registrado zero. O complemento do comando manual foi fechado em 01/01 às 08h27. Sonda Q6. app/chamados/reconciliador.py:1454-1480; app/chamados/models.py:4021-4031,4143-4153,5227-5250; app/docs/BACKLOG.md:2508,3466.

Lei aplicável à família E4D é L-007 e L-130. O contador A/B cruza o livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:202-216`. Teto de novas voltas independentes: zero. Teto restante da dona [nao verificado]. app/docs/LEIS.md:65,153; app/docs/CORTES.md:1094.

## DST e E4C

- **2470 — DST-L2-JZ1.** C6/C7 pousadas em 19/11. J3 caiu a zero na matriz de 12 células. Cartório e reconciliador chamam o escritor único, incluindo retenção relida sob trava. Dois escritores de ponteiro persistem, mas o complemento foi fechado pela entrada posterior. Sonda Q7. app/docs/BACKLOG.md:2531-2532,2542; app/ponto/services/justificativa.py:501-637; app/chamados/reconciliador.py:650-665; app/ponto/services/entrada_sincronizada.py:42-48; app/ponto/services/triagem_batida.py:623-632.
- **2471 — F5-CONSTROI, 1.1/1.2/3.3.** Arquivada feita. Slot consulta resposta vigente, irmã é eleita pela composta e a absolvição relê o universo sob trava. Exemplo de 1.2: conjunto antigo de uma pergunta, correto de duas, hoje relido. Medida de 20/11: 15/16 mutantes mortos, impacto de frota [nao medido]. Sondas Q8–Q10. app/docs/BACKLOG.md:2470; app/chamados/juizes.py:394-460; app/chamados/services/materializacao.py:154-175,2400-2441; app/chamados/reconciliador.py:716-760.
- **2471 — 4c.1.** O teste de 15/10 às 12h UTC, ato às 12h10 e relógio voltando às 12h, cobre a ressuscitação: antes zero, correto um, hoje um. app/chamados/models.py:1588-1798; app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:327-342.
- **2474 — F5-INSTANTE.** Pousada 28/11 às 17h55. Exemplo de teste, ato às 10h e coluna às 11h, acusa A=1/B=0. NOVO=0 no registro do laudo. `update_fields` conferido dentro do atomic e estoque tem saída de leitura, com entregues sujeitos a `!`. Sonda Q2. Cruza o vigia do livro dos toques. app/docs/BACKLOG.md:2473; app/chamados/models.py:5123-5155,5321-5368; app/chamados/management/commands/estoque_ato_x_coluna.py:18-82; app/chamados/management/commands/vigiar_fio_morto.py:198-248.
- **2475 — RAJADA.** Arquivada absorvida pela INSTANTE. Existe registro de 19 chamados de uma pessoa, 27/11 entre 16h59 e 17h01. Dano e quantidade de dias atuais [nao verificado]. Sonda Q11. app/docs/BACKLOG.md:2474; app/docs/RELATO-ARQUIVO.md:56771; app/escala/services/regeneracao.py:37-67,108-159; app/ponto/services/cartorio.py:1922-2037.
- **2506 — DUBLE.** Arquivada feita. Helper único com composta e selo de conformidade presentes. Os 114 vermelhos eram testes. Consulta de pessoas/dias não se aplica ao dublê. app/docs/BACKLOG.md:2505; app/chamados/tests/duble_pergunta.py:17-51; app/chamados/tests/test_e4c_f5_duble_conforme.py:51-95.

Teto zero para reabertura independente dessas linhas. DST cruza o livro do toque em `app/api/views.py:801-803`, `app/api/views_core.py:784-786` e `app/ponto/views.py:368-370`. Os cortes literais FOCO-COMP11 e F5 citados não foram localizados em CORTES [nao verificado]. app/docs/CORTES.md:1094.

## Atestados, relógio e HE

- **2480 — O30-LOTE-MINIMA.** No ar em 26/11 às 22h14. Tela usa o serviço existente, prévia, CSV e ZIP. O ZIP abre documentos para leitura; o escritor da ausência fica fora dessa porta. O mutante citado não está na cópia [nao verificado]. Dano atual [nao medido]. Sonda Q12. Arquivos da tela são `app/templates/relatorios/atestados_lote.html` e `app/relatorios/views.py`, sem cruzamento direto com a gaveta de ausência guardada. app/docs/BACKLOG.md:2479; app/relatorios/views.py:350-397; app/ponto/services/atestados_lote.py:46-84,135-173.
- **2482 — CRON-15.** Absorvida pela CRON-NAO-CABE-SOMBRA-87-MIN. Em 27/11 terminou às 05h44, invadindo 05h26 e 05h30. Em 12/12 havia 31 invasões na candidata. A grade atual inicia às 00h13, vizinho às 04h25, orçamento versionado de 11.986 segundos. A recorrência pertence à CRON-NAO-CABE-SOMBRA-155-MIN, liberada em 30/12 com duas voltas. Sonda Q13. app/docs/BACKLOG.md:890,894,2481; app/config/crons.py:230-249,292-312; app/config/crons_duracao.json:91,127; app/docs/CORTES.md:4069-4070.
- **2483 — RETRATO-CAI-NO-LINK.** Pousada 12/12 às 15h18, oito retratos gravados. Antes a resolução de URL derrubava a lavra. Hoje grava endereço simbólico e resolve na apresentação. Sonda Q14. Continuidade atual [nao verificado]. app/docs/BACKLOG.md:2482; app/chamados/services/tarefa_do_dia.py:924-962,1198-1226; app/folha/tests/test_retrato_destinos_no_core.py:66-92.
- **2485 — CRON-15-PRAZO-1412.** Fechada em 12/12 às 14h07. Vencia 14/12 às 23h59. Marca removida e render recusa agenda incompatível. Sonda Q13. Zero nova volta. app/docs/BACKLOG.md:2484,891; app/config/crons.py:257-263,302-312.
- **2489 — HE-12X36-DOIS-PARES. Ainda erra no código.** Exemplo sintético de 10/12, pares já julgados da mesma jornada 06h–13h e 17h–23h, base de 780 min, previsto líquido de 660 e suprimido indenizado de 60. Motor desconta o limite em cada par, HE=0. Pela regra, limite único de 720, HE=60 min. Em semana válida com três dias trabalhados e quatro repousos, reflexo correspondente de 80 min, hoje zero nesse exemplo. app/ponto/motor_calculo_v2.py:2126-2164,2914-2916,3096-3117,3322-3343; app/ponto/calculador/periodo.py:390-421; app/docs/LEIS.md:119.
- **2489 — impacto e corte.** Medido na sombra em 12/12: 09 exportada, 11 colabs/25 dias; 11 aberta, 9 colabs/12 dias. Valor [nao medido]. O `!` de 12/12 foi sucedido pelo encerramento da PAR em 17/12. Cruza motor novo, `app/ponto/calculador/periodo.py`, `app/ponto/management/commands/diff_calculador.py` e bateria O280. Teto de construção agora zero. app/docs/BACKLOG.md:2488,2205; app/docs/CORTES.md:1033.
- **ESPERA PALAVRA — HE.** O corte de 17/12 manda medir antes e voltar ao chat se houver diferença. Se a medida confirmar diferença, autoriza o apurador isolado por jornada? A 09 segue para Pauta DP. app/docs/CORTES.md:1033; CLAUDE.md:193-196.

## Consultas propostas de leitura para dezembro e janeiro

Totais atuais de todas as consultas [nao medido]. Usar `C=[(12,2026),(1,2027)]`. Para perguntas, `P=PerguntaDisputa.objects.exclude(data_evento=None).select_related('colaborador__empresa').prefetch_related('decisoes')`, recortando `ps` pelo `data_evento` dentro de `janela_fechamento(mes,ano,p.colaborador.empresa)`. `D=DecisaoPergunta`. `N(S)=(len({c for c,d in S}),len(S))`, onde `S={(p.colaborador_id,p.data_evento) ...}`. app/chamados/models.py:3048-3077,4886-4888; app/ponto/janelas.py:66-69.

- **Q1:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.materializada_em and not p.decisoes.all()})`. Mede materializadas sem qualquer ato. A conclusão específica ainda não é tipo consultável. app/chamados/models.py:4345,4868-4879.
- **Q2:** `N({(p.colaborador_id,p.data_evento) for p in ps if D.leitura(p).resposta_colab!=(p.resposta_colab or '') or any(n is True for _,_,n in D.divergencia_ato_x_coluna(p,D.marco_do_estoque()))})`. Contar também A/B e indeterminados separadamente. app/chamados/services/vigia_texto_resposta.py:11-24; app/chamados/models.py:5123-5155.
- **Q3:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.validada_em and not any(d.ato==D.VALIDACAO for d in p.decisoes.all())})`. Separar `via_resolucao` nas classes `VIA_AUSENCIA_DIA` e `VIA_DECLARACAO` e presença de `D.ABSORCAO`. app/chamados/models.py:3077,3196,4868-4878; app/chamados/services/materializacao.py:1337-1347.
- **Q4:** `N({(p.colaborador_id,p.data_evento) for p in ps if any(d.ato_em>timezone.now() for d in p.decisoes.all())})`. app/chamados/models.py:4883-4889.
- **Q5:** `N({(p.colaborador_id,p.data_evento) for p in ps if LogAuditoria.objects.filter(modelo='PerguntaDisputa',objeto_id=p.pk,acao='irma_viva_na_ausencia',valor_depois__motivo='sem_grupo_recuperavel').exists()})`. Conta tentativas. app/core/models.py:359-371.
- **Q6:** `N({(p.colaborador_id,p.data_evento) for p in ps if (ds:=[d for d in p.decisoes.all() if d.ato in (D.ABSORCAO,D.REABERTURA,D.RECUSA)]) and max(ds,key=lambda d:d.pk).ato==D.ABSORCAO and not D.absorcao_vigente(p)})`. app/chamados/models.py:5227-5250.
- **Q7:** Justificativas pendentes no intervalo mensal, com `chamado_origem` ou `chamados_relacionados` resolvidos pelo sistema e `criado_em>F('chamado_origem__resolvido_em')` ou `F('chamados_relacionados__resolvido_em')`. Unir os dois conjuntos de `values_list('colaborador_id','data_turno')`, aplicar N. Mede exposição D4. app/ponto/models.py:141-185; app/chamados/models.py:41-89.
- **Q8:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.tipo_resposta in ('hora','data_hora') and p.resposta_colab.strip() and not pergunta_respondida(D.composta(p))})`. app/chamados/models.py:3048-3077; app/chamados/juizes.py:394-460.
- **Q9:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.tipo_resposta=='hora' and p.materializada_em is None and (q:=metade_irma_do_intervalo(p.disputa,p)) is not None and q.respondida_em is None})`. Exposição da projeção, não reprodução de corrida. app/chamados/services/materializacao.py:154-175.
- **Q10:** `N({(p.colaborador_id,p.data_evento) for c in Colaborador.objects.all() for p in perguntas_absolvidas_pela_celula(c) if p in ps})`. app/chamados/reconciliador.py:829-874.
- **Q11:** Para cada `(ts,desde,ate)` de `janelas_de_regeneracao(c.pk)`, consultar `ChamadoColaborador.objects.filter(colaborador_id=c.pk,criado_em__range=(ts-timedelta(minutes=2),ts+timedelta(minutes=2)),resolvido_em__isnull=False)`. Nas janelas com dois ou mais chamados, contar N por `dia_do_fato(ch,fortes=True)` dentro da janela e do mês. Mede correlação. app/escala/services/regeneracao.py:37-67; app/chamados/models.py:41-85; app/chamados/juizes.py:92.
- **Q12:** Para cada empresa e competência, `LOTE.linhas(Colaborador.objects.filter(empresa=e),*LOTE.janela(mes=m,ano=a,empresa=e),tipos=sorted(CAT.TIPOS_MEDICOS),status=['aprovada'])`. Selecionar linhas com `documento` verdadeiro cujo `ausencia.documento.storage.exists(ausencia.documento.name)` seja falso. N dos colaborador-dias cobertos dentro da janela. app/ponto/models.py:758-819; app/ponto/services/atestados_lote.py:31-67.
- **Q13:** Infraestrutura sem unidade colaborador-dia. Medir dias distintos de `ini` em `app/logs/placar.jsonl`, `nome='sombra.sh'`, campos `dur` e `exit`, confrontando duração e grade da data. Não há consulta ORM que atribua essa falha a pessoas. bin/cron_run.sh:3-15; bin/crons_duracao.py:30-36,72-105.
- **Q14:** `N({(l['colab'],r['data']) for ls in RetratoFolha.objects.filter(mes=m,ano=a).values_list('linhas',flat=True) for l in ls for r in l.get('tarefas_retencao',[]) if r.get('data') and any(e.get('rota','').startswith('chamados:') for e in r.get('enderecos',[]))})`. Mede exposição à rota antiga, sem recuperar fotos anteriores. app/folha/models.py:448-472.
- **Q15 — HE:** Para cada `c` de `universo_da_competencia(m,a)`, obter `aut=autoridade_do_periodo(c,*janela_fechamento(m,a,c.empresa),competencia=(a,m))`. Agrupar `aut.resultado.periodos` por `resultado.dia_da_jornada[id(p)]`. Selecionar dias não feriados, dois ou mais pares fechados e vínculo do dia com ciclo/base `12x36` por `vinculo_do_dia_carregado(c.pk,d)`. Comparar `excesso_do_dia(sum(_trabalhado_da_base_da_he(p) for p in ps),sum(p.minutos_intrajornada_indenizada for p in ps),regua_do_dia(c,d,v.tipo_escala)).extra_min` com `sum(p.minutos_extra_50+p.minutos_extra_100 for p in ps)`. Aplicar N aos pares colab-dia divergentes e somar diferenças em minutos. DSR pela semana correspondente. Validação de falsos positivos e negativos [nao verificado]. app/ponto/services/fechamento.py:511-574; app/ponto/services/espelho.py:1057-1288; app/escala/alimentacao.py:309-339; app/ponto/calculador/periodo.py:390-421,515-525.

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2463 | Ato de conclusão | FECHAR | Absorvida pela dona | app/docs/BACKLOG.md:2462 |
| 2464 | Projeção, texto e D3 | FATIA DE E4D | Escritor único ainda tem resíduo | app/chamados/models.py:5184 |
| 2464 | RAIZ F1 | ESPERA PALAVRA | Exige aval próprio | app/docs/CORTES.md:978 |
| 2465 | Ensaio | FECHAR | Absorvido pelo contrato | app/docs/BACKLOG.md:2464 |
| 2466 | Ato futuro | FECHAR | Peneira com zero | app/docs/BACKLOG.md:2465 |
| 2467 | Constante | FECHAR | Registro técnico sem dano medido | app/docs/BACKLOG.md:2466 |
| 2470 | C6/C7 | JA FAZ | Escritor único e retenção sob trava | app/ponto/services/justificativa.py:575 |
| 2470 | Segundo escritor | FECHAR | Complemento encerrado | app/docs/BACKLOG.md:2542 |
| 2471 | 1.1/1.2/3.3/4c.1 | JA FAZ | Portas relidas sob trava | app/chamados/models.py:1698 |
| 2474 | Instante | JA FAZ | Comparador e vigia presentes | app/chamados/models.py:5123 |
| 2475 | Rajada | FECHAR | Absorvida pela INSTANTE | app/docs/BACKLOG.md:2474 |
| 2480 | Atestados em lote | JA FAZ | Tela pousada lê serviço existente | app/relatorios/views.py:350 |
| 2482 | Sombra | FECHAR | Grade substituída, recorrência tem dona | app/docs/BACKLOG.md:890 |
| 2483 | Retrato | JA FAZ | Endereço simbólico na lavra | app/chamados/services/tarefa_do_dia.py:942 |
| 2485 | Prazo | FECHAR | Marca retirada | app/config/crons.py:302 |
| 2489 | HE atual | ESPERA PALAVRA | Corte posterior exige medida e decisão | app/docs/CORTES.md:1033 |
| 2489 | Passivo 09 | LISTA AO DP | Competência exportada | app/docs/BACKLOG.md:2488 |
| 2506 | Dublê | JA FAZ | Helper e selos presentes | app/chamados/tests/duble_pergunta.py:17 |
| 2507 | Corridas | FECHAR | Absorvidas pela E4D | app/docs/BACKLOG.md:2506 |
| 2508 | Âncora | FECHAR | Absorvida, trilha existente | app/docs/BACKLOG.md:2507 |
| 2509 | H4 | FECHAR | Absorvida, complemento manual encerrado | app/docs/BACKLOG.md:3466 |

**Nenhuma obra independente abre.** O achado financeiro da HE permanece condicionado à medida e à palavra de Ronald. app/docs/CORTES.md:1033; CLAUDE.md:255-283.

## 01/01 19:09 · sessao cad6aef3f372 · - · - · origem=Ronald (tmux)

- **2470 DST-L2-JZ1** — JA FAZ: C6 e C7 pousadas em 19/11, matriz 3/12→0/12 (BACKLOG.md:2531-2532). A rejeição dos fechos passa pelo escritor único, com vínculo relido e retenção sob trava (app/ponto/services/justificativa.py:501-637; app/chamados/reconciliador.py:562-665). Materialização retroativa também respeita a retenção (justificativa.py:736-804). Dois escritores externos persistem, mas a entrada de 20/12 mediu zero casos afetados entre 78 divergentes (BACKLOG.md:2542).
- **2471 E4C-F5-CONSTROI** — JA FAZ: 1.1 elimina resposta residual como autoridade do slot (chamados/juizes.py:394-460), 1.2 relê irmã e elegibilidade sob trava (chamados/services/materializacao.py:154-175,2400-2441), 3.3 relê universo de absolvição sob trava (chamados/reconciliador.py:716-760), 4c.1 usa instante coerente para ressuscitar (chamados/models.py:1588-1798). Medidas históricas de testes, nenhuma de frota Dez/Jan.
- **2474 E4C-F5-INSTANTE** — JA FAZ: pouso de 28/11 17:55 (RELATO-ARQUIVO.md:57516), comparador temporal e contador NOVO/INDETERMINADO (chamados/models.py:5123-5155; chamados/services/vigia_ato_x_coluna.py:13-35). Projeção salva no atomic (models.py:5321-5368), estoque tem saída DRY com lista entregue sujeita a `!` (chamados/management/commands/estoque_ato_x_coluna.py:18-82). Cruza vigiar_fio_morto.py:198-248.
- **2475 E4C-RAJADA-DA-REGENERACAO** — FECHAR, absorvida. Em 27/11, 19 chamados de uma pessoa entre 16:59 e 17:01 (RELATO-ARQUIVO.md:56771,60472). Dano atual [nao verificado]. Código tem juiz e fila de órfãs da regeneração (escala/services/regeneracao.py:108-185) e porta única de ressuscitar (ponto/services/cartorio.py:1922-2037).
- **2506 E4C-F5-DUBLE** — JA FAZ: helper presente (chamados/tests/duble_pergunta.py:17-51), importado por test_pergunta_viva.py:5-12 e selado por test_e4c_f5_duble_conforme.py:51-95. Os 114 vermelhos eram testes, sem unidade de produção (BACKLOG.md:2505).

Consultas e exemplos específicos foram encaminhados ao agente principal. Nenhum arquivo foi gravado ou teste executado. [nao verificado]

## 01/01 19:09 · sessao a91c008c9166 · - · - · origem=Ronald (tmux)

- **2463 — FECHAR, absorvida** em E4D-PROJECAO-UM-ESCRITOR/E4D-CONTRATO-ROTA-B (app/docs/BACKLOG.md:2462,850). O código ainda não possui ato de conclusão (app/chamados/models.py:4867-4879); o carimbo do materializador pode ficar sem ato (app/chamados/services/materializacao.py:2310-2322; app/chamados/models.py:5330-5346). A incidência de dano é [nao medido]. Sonda de exposição, não de erro: perguntas materializadas sem ato de conclusão, cujo tipo nem existe hoje. Migration e exportada exigem `!`.

- **2464 — FATIA E4D / ESPERA PALAVRA para RAIZ F1.** `resposta_display` já usa ato; texto da composta permanece da coluna; raio-X usa projeção (app/chamados/models.py:4511-4516,5184-5197; app/chamados/services/raiox.py:162-176). Sintético 12/12 09:00, ato texto 08:30, coluna 09:00: display 08:30, composta 09:00; a fonte deve ser única. Medida 20/11, 16 literais, 0 comparáveis; 2 elegíveis e 109 entregues (app/docs/BACKLOG.md:2463). L-130, L-007 (app/docs/LEIS.md:153,65). RAIZ F1 depende de aval próprio e censo após F5/CADEIA/FERIADO (app/docs/CORTES.md:978-979,983). Autoriza retomar a F1 com censo fechado?

- **2465 — FECHAR, absorvida** (app/docs/BACKLOG.md:2464). Ensaio 22/11, 52.881 perguntas com digest igual, 31.948→0, 47 absorvidas puladas, 6.393 eventos moveram 2 perguntas e reversão não desfez consumidor (app/docs/RELATO.md:18629). `_resolver` chama carimbo que já grava validação quando cria o instante (app/chamados/services/disputa_emissao.py:2369, app/chamados/models.py:3900-3926); mesma porta para absorção, com ABSORCAO adicional (materializacao.py:1240-1268). L130 devolve por REABERTURA, não SANEAMENTO (validacao.py:476-499). Reaberturas admin/colab ainda têm contador e teto 2 (models.py:2661-2698,2756-2810). FK autor SET_NULL permanece (models.py:4889,4894). Dano atual e decisão final desses subcasos [nao verificado]. Corte do ensaio só sombra, sem abrir E4D (app/docs/PROMPTS.md:2805-2806); registro encerrado pelo corte geral CORTES.md:1094.

- **2466 — FECHAR por zero.** Peneira 19/12, out–dez zero; sombra 22/11 zero (app/docs/BACKLOG.md:2465). Exemplo sintético 12/12 10:00, resposta com ato 10:10, compensação toma 10:10; leitura da tarefa às 10:00 não vê o futuro, modal integral vê. O max é deliberado; lei de ato de fato futuro [nao verificado]. (models.py:5264-5296,4989-4992,4513; tarefa_do_dia.py:419-422; teste test_e4c_f5_4c1_instante_unico.py:327-338). Sonda `n(P.filter(decisoes__ato_em__gt=timezone.now()))`. I23 específico de compensações/SILENCIO > agora+1min em `auditar_invariantes_chamados.py:1125-1139`.

- **2467 — FECHAR como independente, registro técnico E4D.** Módulo já declara constante (models.py:3017), classe reexporta (3148), juiz permanece lendo classe (juizes.py:1617), isenção test_e4c_f5_selo_chamada.py:16,298-300. Zero query; 9 harnesses; dano [nao medido]. Aval registrado opção A na F5 e B na fila E4D (app/docs/RELATO.md:19700); literal específico em CORTES [nao verificado]. Sem consulta de dano a pessoas para refatoração de constante.

- **2507 — FECHAR absorvida; corrida já guardada, grupo segue na dona.** Absorção relê irmãs e escape sob trava (materializacao.py:1210-1268); automático relê texto e disputa sob trava (disputa_emissao.py:1908-1953); validar (validacao.py:769-792), recusar (1062-1085), corrigir (acoes_disputa.py:473-504). Exemplo sintético 12/12 09:00, colaborador gravou texto antes do automático no mesmo instante: automático devolve False e conserva a resposta. Grupo ainda pela coluna (materializacao.py:1337-1347). Dano [nao medido]. Sonda `n([p for p in ps if D.divergencia_ato_x_coluna(p,D.marco_do_estoque())])` com classe A/B e `novo is True` separados. Vigia lê essa função (vigia_ato_x_coluna.py:19-34), arquivo em comum com livro, `vigiar_fio_morto.py:202-216`.

- **2508 — FECHAR absorvida.** Controle de âncora fora: FALTA_DIA às 09:00 de 12/12, âncora responde 19:02 às 09:00:01, duas recusadas da passagem, dependente pendente, zero cobranças, uma trilha `sem_grupo_recuperavel`. Esse é o resultado esperado do controle (test_e4c_f5_a1c_passagem_da_ausencia.py:241-273). Caminho real materializacao.py:1255-1285,1297, chamador descarta lista disputa_emissao.py:1782. Sonda `n([p for p in ps if LogAuditoria.objects.filter(modelo='PerguntaDisputa',objeto_id=p.pk,acao='irma_viva_na_ausencia',valor_depois__motivo='sem_grupo_recuperavel').exists()])`; mede tentativas, não danos (app/core/models.py:359-371). Medida [nao medido].

- **2509 — FECHAR absorvida com fechamento recente confirmado.** Fantasma atualmente sob trava e relido (reconciliador.py:1454-1480); carimbo por espelho ainda fora da trava (models.py:4143-4153; comando manual encerrar_perguntas_com_fato.py:67-70). Dívida exatamente desse comando fechada 01/01 às 08:27 por falta de dano (app/docs/BACKLOG.md:3466). Descarimbo ainda sem ato (models.py:4021-4031), H4 coteja carimbo e último ato por inserção, API veta sob trava (models.py:5227-5250; disputa_emissao.py:1691-1694). Exemplo sintético absorção 12/12 09:00, novo carimbo 09:01, resposta 09:02 aceita pelo H4, conforme teste test_e4c_f5_h4_resposta_apos_absorcao.py:425-440. Estado-alvo zero, registro de 20/11 (BACKLOG:2508). Sonda `n([p for p in ps if (ds:=[d for d in p.decisoes.all() if d.ato in (D.ABSORCAO,D.REABERTURA,D.RECUSA)]) and max(ds,key=lambda d:d.pk).ato==D.ABSORCAO and not D.absorcao_vigente(p)])`; estado de exposição, corrida [nao verificado].

Consultas usam `D=DecisaoPergunta`, `P=PerguntaDisputa.objects...`, `ps` da competência real por `janela_competencia(p.colaborador.empresa,mes,ano)`, incluindo a data do evento entre os limites. `n(ps)=(len({p.colaborador_id for p in ps}),len({(p.colaborador_id,p.data_evento) for p in ps}))`. Campos confirmados em models.py:3048-3060, colaboradores/models.py:323, folha/export.py:51-55. Para 2464, `n([p for p in ps if D.leitura(p).resposta_colab != p.resposta_colab])`, vigia real em vigia_texto_resposta.py:18-24. Executar para `(12,2026)` e `(1,2027)` somente em ambiente autorizado. Valores atuais [nao verificado].

Nenhum destes itens abre obra independente. Corte geral app/docs/CORTES.md:1094 e CLAUDE.md:255-283.

## 01/01 19:07 · sessao 2520cc3f4576 · - · - · origem=Ronald (tmux)

- **2482 CRON-15-SOMBRA-CABE — FECHAR.** Pousada pela dona CRON-NAO-CABE-SOMBRA-87-MIN em 12/12, 17:53. A cópia agenda 00:13, com vizinho 04:25 e duração versionada de 11.986 s. Recorrência pertence à CRON-NAO-CABE-SOMBRA-155-MIN, com duas voltas autorizadas em 30/12. `app/docs/BACKLOG.md:890,894,2481`, `app/config/crons.py:230-249,292-312`, `app/config/crons_duracao.json:91,127`, `app/docs/CORTES.md:4069-4070`. Produção atual [nao verificado].
- **2483 RETRATO-CAI-NO-LINK — JA FAZ.** O código grava o endereço simbólico e resolve a URL na apresentação. O teste existente cobre a lavra no core. O registro de 12/12 confirma oito retratos gravados e nove carimbos da corrente. `app/chamados/services/tarefa_do_dia.py:928,942-962,1198-1226`, `app/folha/tests/test_retrato_destinos_no_core.py:66-92`, `app/docs/RELATO.md:11623`. Produção atual [nao verificado].
- **2485 CRON-15-PRAZO-1412 — FECHAR.** Prazo pousado em 12/12, 14:07, com vencimento em 14/12, 23:59. A marca foi removida da cópia, e o render voltou a recusar agendas incompatíveis. `app/docs/BACKLOG.md:2484,891`, `app/config/crons.py:257-263,302-312`.

A sonda dos crons usa `nome`, `ini`, `dur`, `exit` do placar, campos definidos em `bin/cron_run.sh:3-15`. O modelo de pauta guarda alertas por cron, sem atribuição a colaborador (`app/core/services/crons_quebrados.py:49-81`, `app/pautas/models.py:75-107`). A sonda do retrato pode contar pessoas e dias expostos à condição antiga por `RetratoFolha.linhas`, usando `tarefas_retencao[].enderecos[].rota` iniciado por `chamados:`. A foto é única por empresa e competência, portanto não recupera o incidente histórico (`app/folha/models.py:448-472`, `app/folha/tests/test_retrato_destinos_no_core.py:91-94`).

_3128 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
