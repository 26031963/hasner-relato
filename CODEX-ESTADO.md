# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 14:27** · publicado em **01/01/2027 14:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 14:27 · sessao 9998ecd1b7ae · ENTRADA-LOTE32-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1045

O anexo transcrito contém as 14 linhas, mas nenhuma medição de produção das competências solicitadas. Os arquivos de logs e os metadados Git também não estavam disponíveis nesta cópia. [nao verificado]

## Regra comum e medição

- A dona dos achados D3 é **O261-E-CELULA-20-UM-DONO**, BACKLOG:1045. Dentro deste lote, 1158 concentra a cura da impressão. A 1095 já foi destinada à E2 em 01/01. `app/docs/ADR/0002-celula-e-o-dia.md:16-19`.
- A entrada exige impacto medido pela função real. Menos de dez pessoas, sem dinheiro exportado errado, resulta em lista ou aviso. `CLAUDE.md:264-278`.
- O horizonte é para frente, com backfill único no fim. Pauta DP para diferença exportada. Alterações de escala, vínculo, motor v2, gravado exportado ou migration exigem `!`. `app/docs/CORTES.md:869`, `app/docs/LEIS.md:127,147`, `CLAUDE.md:193-195`.
- **Base das sondas**, não executadas. Para cada empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`, `i,f=janela_fechamento(m,a,e)`. `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=timezone.localdate())`. `J=C.filter(julgada_em__isnull=False).exclude(veredito_via='admin')`. `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`. Contar pares distintos `(colaborador_id,data)` ou `(colaborador_id,data_evento)` e seus colaboradores distintos. `app/ponto/janelas.py:66`, `app/escala/models.py:1978-2085,2133`, `app/chamados/models.py:3038-3079`.
- Para provar dano e custo D3, comparar julgamento normal e forçado, ambos `apply_=False`, pela função `julgar_celula`, contando `julgadas`, `pulados` e divergência entre `cods` e `protestos`. A comparação de atas completas exige ensaio em sombra. `app/ponto/services/cartorio.py:1778-1782,2423-2542`.

## Impressão digital

**1158 — Trabalha e portas do DNA.** Ainda vivo parcialmente. Regeneração e reversão já acordam o juiz. `recalculo=False` continua sem julgamento imediato genérico. Caso de teste 20/10, 08h–18h, três batidas, trabalho convertido em folga: impressão igual, deveria mudar. Em 23/10 a classe de ordem da regeneração afetou 235 dias, 77 pessoas e 147 lavras antecipadas. Sonda `J.filter(regenerada_em__gt=F('julgada_em'))`, seguida da comparação real acima. Alcance atual [nao medido]. `app/ponto/portas/celula.py:402-407,560-580,1590-1621`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:172-178`, `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:4-24,108-116`.

**1159 — Vínculo.** Perder cobertura já muda o veto. Trocar escala mantendo cobertura ainda deixa a impressão igual. Fixture de 20/10, troca de 08h–18h para 14h–22h. O DNA passado continua soberano pela L-020. O lote 14 já fechou a lacuna de vigência sem dano medido. Sonda, para `x in J`, comparar `(x.dna or {}).get('tipo_escala_id')` com `vinculo_do_dia_carregado(x.colaborador_id,x.data).tipo_escala_id`, considerando apenas vínculo existente e verificando a trilha da alteração. A restauração sem geradora cruza O280 em `app/colaboradores/services/vinculo.py:1147-1160`. [nao medido]. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:180-196`, `app/escala/alimentacao.py:309`, `app/docs/BACKLOG.md:1729,3597`.

**1160 — Feriado.** Continua fora da impressão. Inclusão e exclusão já regeneram futuras, mas o passado permanece descoberto. Fixture 20/10, inclusão de um feriado às 15h do relógio de teste de 23/10, hash igual quando deveria mudar. Sonda `J.filter(trabalha=True)` e, por dia, `x.data in feriados_do_colab(x.colaborador,x.data,x.data)` com a geradora vigente julgando `feriado_vira_folga(x.data)`. Conferir exclusões pela trilha de `Feriado`. [nao medido]. O corte FERIADOS-2027 de 31/12 autorizou apenas os nove nacionais, com os demais em lista. `app/core/signals.py:19-48`, `app/ponto/services/cadastro_futuro.py:70-91`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:206-214,344-350`, `app/docs/CORTES.md:4797`.

**1161 — CCT.** A dona específica é CADASTRO-DE-CCT-SEM-CARTORIO, BACKLOG:1854. Em 19/10, quatro convenções novas, três desativadas, empresa 2 com 396 colaboradores sob uma régua e 28 sob outra. A trilha de cadastro já existe no código atual. A invalidacão continua pendente. Fixture troca tolerância de 5 para 10 minutos e mantém o hash. Sonda `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor').exclude(versao_motor='')`, comparar `versao_motor` com `apurar_por_fatia(...).regua_por_dia[data]` pela alimentação real do fechamento. O carimbo cobre quatro atributos e não mede a tolerância. Cruza O280 em `app/ponto/calculador/pontualidade.py:148`. **Ronald, a troca de CCT em competência aberta deve invalidar a lavra anterior?** O corte decisório completo em CORTES [nao verificado]. `app/core/services/aplicacao_convencao.py:88-157`, `app/core/regua_cct.py:463-485`, `app/ponto/services/fechamento.py:1007-1019`, `app/docs/CORTES.md:4640`.

**1162 — Isenção.** Hash já corrigido pelo ISENTO-H10. Evento ainda vermelho. Fixture 20/10, flag alterada em 23/10 às 15h: zero chamadas imediatas, esperado pelo menos uma. Sonda `J.filter(Exists(LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',objeto_id=OuterRef('colaborador_id'),valor_depois__has_key='isento_ponto',criado_em__gt=OuterRef('julgada_em'))))`. Conferir a ata atual e eventual dano. [nao medido]. `app/ponto/services/cartorio.py:581-582`, `app/chamados/signals.py:305-316`, `app/core/models.py:349-379`, `app/docs/ADR/0002-celula-e-o-dia.md:60-64`.

**1163 — Justificativa.** Evento existe, porém hash igual pode pular o dia. Fixture 20/10, marco das 13h: um marco faltante deveria passar a dispensado após aprovação. A porta avulsa em entregue já força julgamento. Sonda `J.filter(trabalha=True,ata__n_missing__gt=0).filter(Exists(Justificativa.objects.filter(colaborador_id=OuterRef('colaborador_id'),data_turno=OuterRef('data'),status='aprovada',batida_gerada__isnull=True,aprovada_em__gt=OuterRef('julgada_em'))))`. Conferir as demais consequências da aprovação antes de atribuir causa. [nao medido]. `app/ponto/models.py:140-184`, `app/ponto/services/cartorio.py:883-892,1668-1689`, `app/ponto/services/justificativa.py:344-355`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:248-256`.

**1164 — Batida da véspera.** RED ainda declarado. Em 19/10 às 23h, esperava-se uma chamada para 20/10. Hoje o juiz de pareamento já acrescenta dias atingidos, mas sobra a hipótese de D não estar nessa seleção. Sonda, para `x in J`, `Batida.objects.filter(colaborador_id=x.colaborador_id,timestamp__date=x.data-timedelta(days=1)).filter(Q(criado_em__gt=x.julgada_em)|Q(retratada_em__gt=x.julgada_em)).exists()`. Validar pelo juiz real. [nao medido]. `app/ponto/models.py:27-84`, `app/ponto/signals.py:129-139`, `app/ponto/turnos.py:3389-3437`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:309-316`.

**1165 — Edição humana.** Já faz desde O10-B, 06/11 às 13h20. Porta grava autor, motivo e DNA, e força lavra. Teste 03/11 19h–04/11 07h exige HE100=0 e folga trabalhada=0 após correção. Sonda de uso `C.filter(origem='editada',editada_em__isnull=False,editada_por__isnull=False)`. [nao medido]. Cruza livro dos toques em `app/ponto/views.py:3744-3781`. `app/ponto/portas/celula.py:695-726,799-835`, `app/escala/tests/test_d3_guarda_da_linha_celula.py:75,197`, `app/ponto/tests/test_o10b_editar_dia_troca.py:173-207`.

**Teto D3 proposto:** duas voltas para impressão e eventos, dentro da E2, condicionadas à medida. Zero voltas agora. CCT espera decisão. Nenhuma alteração de motor, cadastro, migration ou passado autorizado pela entrada. `CLAUDE.md:264-280`, `app/docs/BACKLOG.md:1045,1854`.

## Sobras das leituras finais

- **1074.** Os 37 sítios duvidosos eram parâmetros de origem incerta, nenhum com texto provado. Em 17/11 havia 78 datas garantidas e um caminho textual comprovado, já curado com `date.fromisoformat`. Não há consulta de banco que reconstrua esses argumentos Python. Sonda mínima é o censo estático dos 37, cujas listas estão indisponíveis. [nao medido]. Teto zero. `app/docs/RELATO-ARQUIVO.md:45070,45083`, `app/ponto/management/commands/censo_fase_12x36.py:413-420`.
- **1075.** Já faz e o selo já explica a juíza. Teste de 17/11 às 15h, plantões 07h–19h, vínculo inativo devolvido para a virada: um `NO_OP`, zero novos vínculos. Sonda `C.filter(escala_geradora__ativa=False,escala_geradora__data_inicio=F('data'))`, com `Exists(EscalaColaborador.objects.filter(colaborador_id=OuterRef('colaborador_id'),ativa=True))` e confirmação da proposta pelo censo sem `--curar`. [nao medido]. Teto zero. O corte autoriza somente Ronald a executar a cura da 11/2026. `app/escala/tests/test_cura_de_fase_virada_data.py:259-283`, `app/escala/alimentacao.py:295-305`, `app/docs/CORTES.md:965`.
- **1092.** Produto já correto, falta o caso sem célula. Em 19/10, marco 19h, o esperado para dia indefinido sem célula é zero retratações por essa causa. O dia indefinido entra na fila de âncora. Sonda `ChamadoColaborador.objects.filter(colaborador__empresa=e,modulo_origem__in=FURO_MODULES,status_local__in=OPEN)`, selecionar datas por `_cham_dts(ch)`, cruzar grade real `sem_ancora` com `not CelulaDia.objects.filter(colaborador_id=ch.colaborador_id,data=d).exists()`. [nao medido]. Corte ESMERIL de 29/12 soltou a leitura e reservou construção para nova palavra. **Ronald, acrescenta-se este caso ao ESMERIL em uma volta?** `app/ponto/management/commands/reconciliar_grade.py:138-148,281-282,360-388`, `app/ponto/tests/test_f1c4_3_reconciliar_grade_pergunta_ao_juiz.py:46-75`, `app/docs/CORTES.md:3751`.
- **1108.** Absorvida pela saída existente PAUTA-09-TERCEIRO-LADO, pousada em 18/12. Ensaio 01/11: oito dias da 09 passaram de folga a trabalho sob força, gravado intacto. Em 17/12, a sonda geral da Pauta encontrou 435 colaboradores com diferença e 29 com diferença de HE, −39,40h. São universos distintos. Para 12/01, consultar `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e)`, comparar `valores_do_gravado(c,m,a)` com `recalcular_fechamento_mes(m,a,colaborador_ids=[c.pk],somente_leitura=True,calcular_devido=True).get(c.pk)`. Contar dias da classe GRADE por `C.filter(ata__tipo_dia='folga')` cruzado com grade atual `tipo_dia='trabalho'` e folga de calendário de vínculo diferente do vigente. [nao medido]. Teto zero. `app/ponto/services/cartorio.py:231-251`, `app/ponto/precedencia.py:254-272`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-145`, `app/docs/RELATO.md:15920,16525`.

## O261-E-F2

Pousos registrados em 01/11 e 05/11. Medida histórica de 01/11: 373 perguntas vivas carimbadas em 34.449, 461 autores sem carimbo e zero meio-estado no universo B de 444. São números da família, não dos defeitos restantes. `app/docs/RELATO-ARQUIVO.md:48112-48120,47875,55054`.

- **1384(2).** Curado. Uma irmã C6 viva, zero carimbo e uma recusa registrada no teste de 15/09. Sonda `P.filter(pk__in=LogAuditoria.objects.filter(modelo='PerguntaDisputa',acao='irma_viva_na_ausencia',valor_depois__motivo='c6').values('objeto_id'))`. [nao medido]. `app/chamados/services/materializacao.py:1277-1300`, `app/chamados/tests/test_o261e_f2_fila.py:241-258`.
- **1384(3).** Memória restaurada, PEP-REENTRADA pousada. Sobra a porta órfã sem trava explícita. MAPA-TRAVAS encerrou a entrada em 20/12, com DIFF 0/0 para f2,f3,f5,f6. Sonda de candidatos `P.filter(via_resolucao='sem_turno_aberto')`. Corrida histórica não é recuperável desse campo. [nao medido]. `app/chamados/models.py:3958-3973,5356`, `app/chamados/reconciliador.py:1979-2001,2089`, `app/docs/BACKLOG.md:2108,2242`.
- **1384(4).** Vivo. Exemplo sintético, corte injetado 31/12 23h59, gravação em 01/01 00h01: pode carimbar o segundo instante. Sonda `P.filter(via_resolucao__in=['fantasma','sem_turno_aberto'])` e `P.filter(via_resolucao__in=PerguntaDisputa.VIAS_DE_IDENTIDADE)`. O relógio original não está persistido. [nao medido]. Uma volta proposta na RELOGIO-INJETADO, BACKLOG:1229. A referência CORTES:369 hoje aponta outra obra, corte integral [nao verificado]. `app/chamados/models.py:3879,4002,4162`, `app/chamados/reconciliador.py:1470-1480`, `app/docs/PROMPTS.md:1624`.
- **1384(5),(8),(9).** Identidades já têm uma fonte. C6 antes e depois do carimbo avalia estados distintos, eliminá-lo perde o caso discriminante. Sonda de candidatos ao custo `P.filter(via_resolucao='sem_turno_aberto')`, sem medida de duplicação temporal. Comentário curado. Sem impacto demonstrado nem arquivo comum que exija alterar `app/core/juizes.py`. Teto zero. `app/chamados/models.py:3144,3809,3927`, `app/chamados/services/relavra_via.py:167`, `app/chamados/reconciliador.py:403-410`, `app/docs/RELATO-ARQUIVO.md:47888`.
- **1385(1),(2),(b),(c),(d).** Em 15/10 às 07h55, fixture com `respondida_em=None`. A prosa ainda chama de resposta por validar. I20 agora cobra PK fora da cicatriz, alcance cobre a causa e, restauração e autor têm selos. Sondas `P.filter(respondida_em__isnull=True).exclude(resposta_colab='').exclude(pk__in=_I20_CICATRIZ)` e `P.filter(materializada_em__isnull=True,materializada_por__isnull=False)`. Para alcance, `censo_alcance(agora=instante,competencia=(m,a))`, pares `(r[1],r[2])` de `alcance_dias` com `r[5]=='e'`. [nao medido]. Teto zero. `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:143-157,196-198,266-293`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:347-389,545-556`, `app/chamados/services/vigia_fio.py:524,629-635,707`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1158 | Trabalha/DNA | FATIA DE O261-E | Impressão incompleta, medir antes | cartorio.py:504-518 |
| 1159 | Vínculo | FATIA DE 1158 | Mesmo hash, preservar DNA congelado | test_d3_impressao_cobre_insumos.py:188 |
| 1160 | Feriado | FATIA DE 1158 | Futuro corrigido, passado descoberto | cadastro_futuro.py:70 |
| 1161 | CCT | ESPERA PALAVRA | Ronald decide invalidar ou avisar | app/docs/BACKLOG.md:1854 |
| 1162 | Hash | JA FAZ | ISENTO-H10 pousado | cartorio.py:581 |
| 1162 | Evento | FATIA DE 1158 | Falta acordar juiz | ponto/tests/test_d3_impressao_cobre_insumos.py:385 |
| 1163 | Justificativa | FATIA DE 1158 | Evento acorda, impressão pode pular | cartorio.py:1668 |
| 1164 | Véspera | FATIA DE 1158 | Seleção de dias pode omitir D | ponto/signals.py:129 |
| 1165 | Edição | JA FAZ | Porta O10-B disponível | ponto/portas/celula.py:695 |
| 1074 | F1 | FECHAR | Nenhum texto errado comprovado nos 37 | RELATO-ARQUIVO.md:45083 |
| 1075 | F2/R5 | JA FAZ | Selo explica autoridade da juíza | test_cura_de_fase_virada_data.py:259 |
| 1092 | F5 | ESPERA PALAVRA | Teste destinado ao ESMERIL | CORTES.md:3751 | [nao verificado]
| 1108 | Pauta | LISTA AO DP | Saída pago versus devido já disponível | pauta_pago_x_devido_exportada.py:97 |
| 1384 | 2 | JA FAZ | Recusa registrada | materializacao.py:1277 |
| 1384 | 3 memória | JA FAZ | Restauração após erro | chamados/models.py:3958 |
| 1384 | 3 trava | FECHAR | Sobra sem dano medido, mapa encerrado | BACKLOG.md:2242 |
| 1384 | 4 | FATIA DE RELOGIO-INJETADO | Instante não repassado | reconciliador.py:1480 |
| 1384 | 5 | JA FAZ | Lista de identidade unificada | chamados/models.py:3144 |
| 1384 | 8 | FECHAR | Passagens julgam estados distintos | reconciliador.py:403 |
| 1384 | 9 | JA FAZ | Comentário curado | RELATO-ARQUIVO.md:47888 |
| 1384 | 1, 6 DOSSIES, 7 | JA FAZ | Volta 4 entregue | RELATO-ARQUIVO.md:55052 |
| 1384 | 6 bin/ | FECHAR | Pouso específico [nao verificado] | BACKLOG.md:1384 | [nao verificado]
| 1385 | 1 | FECHAR | Rótulo impreciso de teste | test_o261e_f2_ramo_e_i20.py:12 | [nao verificado]
| 1385 | 2 | JA FAZ | PK fora da cicatriz testado | test_o261e_f2_ramo_e_i20.py:266 |
| 1385 | b | JA FAZ | Alcance da causa e selado | test_o261e_f2_ramo_e_i20.py:196 |
| 1385 | c | JA FAZ | Restauração selada | test_o261e_f2_porta_carimbo.py:545 |
| 1385 | d | JA FAZ | Autor protegido pelo selo AST | test_o261e_f2_porta_carimbo.py:377 |

**Nenhuma obra independente abre.** As fatias D3 ficam condicionadas à medição, a CCT e o teste do ESMERIL esperam palavra. Não cabe pedido de construtor agora. `CLAUDE.md:264-283`, `app/docs/BACKLOG.md:1045,1854`, `app/docs/CORTES.md:3751`.

## 01/01 14:24 · sessao 4ca3f7c675c0 · - · - · origem=Ronald (tmux)

1158–1161 continuam registradas em `app/docs/BACKLOG.md:1158-1161`, com RED declarado em `app/ponto/tests/test_d3_impressao_cobre_insumos.py:172-228`. A dona comum é 1158, pela impressão incompleta. O programa original encerrou em 11/12, mas os quatro RED permanecem (`app/docs/BACKLOG.md:972`).

- **1158:** corrigidos os caminhos de regeneração ordinária e reversão. `recalculo=False` continua sem julgamento imediato genérico, com exceção de folga cobrada. Medida histórica de 23/10: 235 dias, 77 pessoas, 147 lavras anteriores ao julgamento. `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:4-24,90-116`; `app/ponto/portas/celula.py:402-407,560-580,1590-1621`.
- **1159:** troca de escala ainda não integra diretamente o hash. As portas já regeneram futuras. O caso de restauração sem geradora tem dona O280 (`app/colaboradores/services/vinculo.py:1147-1160`; `app/docs/BACKLOG.md:3597`). Passado congelado segue L-020.
- **1160:** `post_save` e `post_delete` já existem, trabalhando nas futuras. Passado permanece com a lacuna (`app/core/signals.py:19-48`; `app/ponto/services/cadastro_futuro.py:70-91`).
- **1161:** CCT segue fora do hash do cartório. O dinheiro tem carimbo separado, limitado a quatro atributos, e a tolerância é matéria da O280 (`app/core/regua_cct.py:463-485`; `app/ponto/calculador/pontualidade.py:148`; `app/docs/CORTES.md:4640`).

Sondas exatas, referências e limites foram enviados ao agente principal. Impacto em 12/2026 e 01/2027 [nao medido]. Sem caso produtivo fornecido, nenhuma construção independente demonstrou satisfazer `CLAUDE.md:255-283`.

## 01/01 14:23 · sessao 3fdc3987315e · - · - · origem=Ronald (tmux)

- **1162 — Impressão já faz, evento continua vivo.** ISENTO-H10 pousou em 02/11 (`app/docs/BACKLOG.md:1112`). A impressão inclui a flag desde a competência 10 (`app/ponto/services/cartorio.py:581-582`). O salvamento somente silencia chamados (`app/chamados/signals.py:305-316`). O dia espera nova visita do cartório, conforme `app/docs/ADR/0002-celula-e-o-dia.md:60-64`. FATIA DA E2 para o evento.
- **1163 — FATIA DA E2.** Justificativa aprovada dispensa marcos (`app/escala/utils.py:1387-1392`), porém a impressão não lê esse insumo e pode pular a célula (`app/ponto/services/cartorio.py:504-596,1668-1689`). RED declarado em `app/ponto/tests/test_d3_impressao_cobre_insumos.py:248-256`. Na fixture de 20/10, 13h, espera-se dispensar um marco faltante. A aprovação avulsa em competência entregue já força a lavra (`app/ponto/services/justificativa.py:344-355`).
- **1164 — FATIA DA E2.** A impressão lê D±1 (`app/ponto/services/cartorio.py:1613-1614`), enquanto o evento acrescenta somente a véspera dos dias devolvidos pelo juiz (`app/ponto/signals.py:129-139`). O juiz atual pode incluir outros dias por mudanças de pareamento (`app/ponto/turnos.py:3389-3421`). RED declarado com batida em 19/10 às 23h, esperada uma chamada para 20/10 (`app/ponto/tests/test_d3_impressao_cobre_insumos.py:309-316`).
- **1165 — JA FAZ.** O10-B pousou em 06/11 às 13h20 (`app/docs/RELATO-ARQUIVO.md:47646`). Porta única registra edição, motivo e trilha, rejulga e recalcula (`app/ponto/portas/celula.py:695-726,799-835,576`). Catraca de campos sem escritor esvaziada (`app/escala/tests/test_d3_guarda_da_linha_celula.py:72-78`). Teste de 03/11, 19h até 04/11, 07h, espera HE100=0 e 360/52,5 horas noturnas após a troca (`app/ponto/tests/test_o10b_editar_dia_troca.py:173-207`).

Alcance de dezembro/janeiro [nao medido]. Sondas ORM verificadas nos modelos e encaminhadas ao agente principal. A lei L-124 mantém horizonte para frente e L-113 exige DIFF antes de ato de frota (`app/docs/LEIS.md:147,160-161`, `app/docs/CORTES.md:869`). Teto proposto de duas voltas, condicionado à medida pela entrada de obra (`CLAUDE.md:264-283`). Nenhum teste executado.

## 01/01 14:23 · sessao 20d71c7084c8 · - · - · origem=Ronald (tmux)

**1384 — O261-E-F2-FILA:** pouso 05/11, `31681388` (RELATO-ARQUIVO.md:47875,47888).

- (2) **JA FAZ**. Recusa contabilizada e registrada em `irma_viva_na_ausencia` (materializacao.py:1240,1277,1300).
- (3) **JA FAZ/FECHAR**. Memória restaurada integralmente (models.py:3958-3973, veredito_lavrado.py:297). PEP-REENTRADA pousou 06/11 (BACKLOG.md:2108), guarda global existente (models.py:3264,5356). Caminho órfão ainda sem trava explícita (reconciliador.py:1979,2089,410), dano [nao medido]. MAPA-TRAVAS encerrou entrada 20/12 (BACKLOG.md:2242). [nao verificado]
- (4) **FATIA DE RELOGIO-INJETADO**. Fantasma julgado com `agora`, mas carimbado com relógio posterior (reconciliador.py:1470,1480, models.py:4162,3879). Exemplo sintético, corte 31/12 23:59, execução 01/01 00:01, grava 00:01. Corte citado está deslocado, CORTES.md:369 contém outra obra. Registro literal em BACKLOG.md:1229, PROMPTS.md:1624.
- (5) **JA FAZ**, lista única (models.py:3144,3809; juizes.py:807; relavra_via.py:167).
- (8) **FECHAR**, C6 julga antes e com o carimbo aplicado, consultas distintas (reconciliador.py:403-410, models.py:3927). Custo [nao medido]. [nao verificado]
- (9) **FECHAR**, cura registrada (RELATO-ARQUIVO.md:47888).
- Itens 1, 6 DOSSIES, 7 cumpridos na volta 4 (RELATO-ARQUIVO.md:55052-55054, DOSSIES.md:46, test_o261e_f2_porta_carimbo.py:535). Instrumento 6 bin/ [nao verificado].

**1385 — O261-E-F2-FILA-V2**

- (1) **FECHAR**. Prosa do teste diz resposta por validar, porém fixture é meio-estado (test_o261e_f2_ramo_e_i20.py:12,143-157). Sem erro produtivo demonstrado. [nao verificado]
- (2) **JA FAZ**, assert PK fora da cicatriz e mutante que o injeta (mesmo teste:266,275-293). [nao verificado]
- (b) **JA FAZ**, selo soma causas e detalhe (mesmo teste:196-198). [nao verificado]
- (c) **JA FAZ**, selo dos chamadores de `_desfazer_em_memoria` (test_o261e_f2_porta_carimbo.py:545-556,658,763).
- (d) **JA FAZ**, selo AST também cobre autor e `_id` (mesmo teste:35,347-354,377-389; core/tests/test_contract_escritores_estado.py:121).

Consulta comum por competência e empresa, `ini,fim=janela_fechamento(m,a,e)`, `q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim))`; contagem de pares distintos `colaborador_id,data_evento`, pessoas por primeiro componente (ponto/janelas.py:66; chamados/models.py:3038-3079). I20 `q.filter(respondida_em__isnull=True).exclude(resposta_colab='').exclude(pk__in=_I20_CICATRIZ)` (auditar_invariantes_chamados.py:1114-1120). Trilhas e demais sondas comunicadas ao agente principal. Nenhuma medição atual de produção disponível.

## 01/01 14:16 · sessao 72b469a6b0c2 · ENTRADA-LOTE31-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255-283

O anexo físico `x_1_linhas.md` não estava disponível. Usei sua transcrição, conferida com `app/docs/BACKLOG.md:1155-1271`. Nenhuma medida nova de produção foi executada.

**Critério comum às 14 entradas**

- Abaixo de 10 pessoas, sem dinheiro errado exportado, cabe lista ao DP. Dependência de juiz em obra impede abertura independente. CLAUDE.md:264-281.
- As sondas abaixo são propostas de leitura, sem execução. Para cada empresa e competência (12, 2026) e (1, 2027), usar `ini,fim=janela_fechamento(mes,ano,empresa)` e contar pares distintos `(colaborador_id,data)` e pessoas distintas desses pares. app/ponto/janelas.py:66.
- Modelos conferidos: `ChamadoColaborador`, `PerguntaDisputa`, `LogAuditoria`, `CelulaDia`, `Batida`, `FechamentoMensal`, `EscalaColaborador`, `MetricaSnapshot`. Respectivamente app/chamados/models.py:41,3030; app/core/models.py:349; app/escala/models.py:1932,1130; app/ponto/models.py:12,403; app/inteligencia/models.py:81.
- Todos os impactos atuais e minutos por competência estão [nao medido]. Exemplos abaixo identificados como hipotéticos demonstram o predicado do código.

### 1. BACKLOG:1178 — VETO-TRILHA-CICLO
- **(0–1) Já faz.** A trilha busca a última recusa da chave e permite nova linha após passagem pela porta. O teste exige duas linhas após dois ciclos. app/chamados/models.py:1261-1294; app/chamados/tests/test_o261_veto_na_porta.py:430-446.
- **(2–3/A)** Hipótese 15/12, 08h recusa, 09h nascimento, 10h nova recusa: resultado esperado e implementado são duas linhas. Ocorrência real [nao verificado].
- **(B)** `LogAuditoria.objects.filter(acao__in=['nascimento_recusado','reabertura_recusada'],valor_depois__has_key='veto')`; agrupar pelo colaborador, dia, módulo, veto, via e objeto. Conferir nascimento/atualização posterior à primeira recusa. Tentativa omitida não é recuperável pelo banco. app/chamados/models.py:1278-1289.
- **(4–6)** Nenhuma obra nova, teto zero. Sem cruzamento direto identificado ou `!`. app/docs/BACKLOG.md:1195.

### 2. BACKLOG:1185 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA
- **(0–1/A)** Parcial. O ato humano passa, mas falta registrar o veto ultrapassado. Hipótese 15/12 às 09h, uma reabertura vetada autorizada, deveria apresentar um motivo e uma trilha específica. app/chamados/models.py:1447-1450,1497-1503,1552; app/docs/CORTES.md:864.
- **(2–3)** Em 20/12, quatro reaberturas humanas em 90 dias, zero em dia vetado. Seis chamados vivos de duas pessoas. Cabe lista ao DP pelo vigia existente. app/docs/BACKLOG.md:1185.
- **(B)** `chamados_vivos_em_dia_vetado()['achados']`, contando `colaborador,data`. Complementar com `LogAuditoria.objects.filter(acao='estado_chamado',valor_depois__has_key='reabertura_assinada')`, juntando `objeto_id` ao chamado e perguntando `_veto_da_regua`. Veto histórico à hora do ato [nao verificado]. app/ponto/services/furos_vetados.py:88-125; app/chamados/models.py:329-334.
- **(4–6)** Teto zero. O corte de 30/10 autoriza a regra do ato humano, com aviso e motivo. Nenhum `!` necessário para a trilha isolada. app/docs/CORTES.md:864.

### 3. BACKLOG:1188 — VETO-TRILHA-FRASE-DO-REABRIR
- **(0–1/A)** Vivo no código. Hipótese 15/12 às 09h, uma reabertura automática recusada grava «nascimento recusado (reabrir)». Deveria dizer «reabertura recusada». A ação estruturada está correta. app/chamados/models.py:1273-1294.
- **(2–3/B)** [nao medido]. `LogAuditoria.objects.filter(acao='reabertura_recusada',valor_depois__via='reabrir',descricao__startswith='nascimento recusado')`. Contar `valor_depois.colaborador` e `valor_depois.dia`. Cabe acerto simples de texto quando houver caso comprovado. app/core/models.py:349-369.
- **(4–6)** Teto zero, sem cruzamento direto identificado, sem `!` ou corte de espera identificado. app/docs/BACKLOG.md:1188.

### 4. BACKLOG:1189 — VETO-NA-PORTA-POR-ELIMINACAO
- **(0–1/A)** O achado original não alcança esses dois emissores. Ambos usam `batida_ausente`, fora de `MODULOS_DE_TURNO`, universo da absolvição dentro de `abrir`. app/ponto/management/commands/detectar_ausencias.py:29,749; app/ponto/management/commands/reconciliar_grade.py:53,526; app/chamados/models.py:1209-1225; app/chamados/reconciliador.py:339.
- **(2–3/B)** Há outra possibilidade atual, recusa por desligamento confundida com veto. Hipótese 15/12 às 09h, uma tentativa recusada por desligamento recebe `VETO_NA_PORTA`. `LogAuditoria.objects.filter(acao='nascimento_desligado_recusado',valor_depois__modulo_origem='batida_ausente')`. Conta pessoas pelo `objeto_id`. Dias do fato não registrados nessa trilha, [nao verificado]. app/chamados/models.py:1004; app/chamados/services/trilha_reabertura.py:18-25.
- **(4–6)** Teto zero, sem caso comprovado. Fechar a classe originalmente descrita. app/docs/BACKLOG.md:1189.

### 5. BACKLOG:1155 — F5-RELOGIO-DO-EXPORT
- **(0–1/A)** Vivo e declarado como resíduo. Hipótese 31/12 23h59 até 01/01 00h01, um dia 31/12 sem decisão passa de zero para uma retenção enquanto o vigia ainda pergunta com 31/12. app/folha/fora_da_folha.py:120-175; app/folha/export.py:1509,1561-1568.
- **(2–3/B)** [nao medido]. Para cada `FechamentoMensal.objects.filter(mes=mes,ano=ano,colaborador__empresa=empresa)`, calcular `motivos_retencao_celula(f.colaborador,ini,fim,hoje=D,com_dias=True)[1]` para D e D+1 dentro das competências. Contar a diferença dos pares e confrontar o motivo publicado por `classificar_export`. Isso mede sensibilidade à virada, não ocorrências históricas. [nao verificado]
- **(4–6)** Cruza RELOGIO-INJETADO e o juiz registrado em `app/core/juizes.py:340`. A guarda PIRAMIDE usa esse registro. `app/core/tests/test_piramide_dos_juizes.py:56-63`. Teto zero sem medida. Alteração que alcance gravado exportado exige `!`. CLAUDE.md:193.

### 6. BACKLOG:1229 — RELOGIO-INJETADO
- **(0–1/A)** Parcial. `medir`, `passivo_da_competencia` e `apurar` ainda capturam instante internamente. `veredito_celula` captura após a trava. Já há selo AST de repasse do instante. app/folha/porta_export.py:378-405; app/ponto/services/dias_em_aberto.py:77-107; app/ponto/services/he_pendente_lavrado.py:125-150; app/ponto/services/veredito_celula.py:529; app/escala/tests/test_selo_grade_pede_o_instante.py:137-179.
- **(2–3/B)** [nao medido]. Hipótese 31/12 23h59, um dia sem decisão, mesma entrada deveria ter mesma resposta durante o ato. Aplicar a sonda do item 5. Para os demais, comparar respostas dos leitores nos dois instantes fixos, por `CelulaDia.objects.filter(data__range=(ini,fim),colaborador__empresa=empresa)`. Ocorrência histórica irrecuperável sem instante da rodada.
- **(4–6)** Teto zero. A mãe JUIZ-DO-PAR-DUAS-ENTRADAS foi fechada em 11/12. L-128 autoriza o padrão, sem determinar selo novo. app/docs/GRADE-MESTRA.json:625; app/docs/BACKLOG.md:926; app/docs/PLANO-PADROES.md:97-98.

### 7. BACKLOG:1200 — CAL-PREDICADO-D-MENOR-HOJE-2-COPIAS
- **(0–1/A)** Absorvido no D4 quanto à palavra do dia. A data menor que hoje permanece na oferta de Resolver dia, que tem regra própria de elegibilidade. app/colaboradores/services/calendario.py:101-112,859-865.
- **(2–3/B)** [nao medido]. Hipótese 01/01 às 08h, um dia corrente não oferece Resolver. Correto pela regra vigente. Consultar `resolver_dia_oferecido_nas_datas(c,datas,agora=A)` e `motivos_retencao_celula(c,ini,fim,hoje=A.date(),com_dias=True)`. Contar dias retidos sem oferta, examinando cada causa e elegibilidade. app/colaboradores/services/calendario.py:332-376.
- **(4–6)** Teto zero. Dependência do D4 já pousado. A obra de retenção no calendário também foi fechada. app/docs/BACKLOG.md:972,1007.

### 8. BACKLOG:1169 — DONO-NAO-VE-FASE-DESLOCADA
- **(0–1/A)** Dono de fase já corrigido. Zero batidas com fase deslocada lavrada responde CADASTRO. BATIDA precede fase se houver conta ímpar ou batida fora de turno. A2 continua como assinatura própria, com três folgas trabalhadas, e não como autoridade da fase. app/ponto/management/commands/e6_oraculo.py:92-115; app/ponto/services/esmeril_espelho.py:81-93.
- **(2–3)** Em 30/10, col451, dias 21, 25 e 27/10 classificados ESTRUTURA. Horário [nao verificado]. A lista Cadastro x Realidade já oferece C10. app/docs/BACKLOG.md:1169; app/escala/services/cadastro_realidade.py:473-489.
- **(B)** Para cada colaborador da empresa, `dias_de_fase_as_of(c.pk,empresa.pk,ini,fim,ate=hoje)`. Sobre esses dias, ler `InsumosDoDono(c,ini,fim,hoje,agora=A,sem_motor=True,cxr=cxr_lavrado()(c.pk,ini)).dono(d)`. Contar por dono. app/escala/services/fase_12x36.py:117-149; app/ponto/services/cxr_na_lista.py:165-185.
- **(4–6)** Teto zero. A2 depende da geometria consumida pela O280. Nenhuma alteração de vínculo autorizada por esta entrada. app/ponto/calculador/dia_e_pares.py:12; CLAUDE.md:193.

### 9. BACKLOG:1253 — JUIZ-DE-DONO-DO-DIA
- **(0–1/A)** Parcial. Já existem juiz e chamadores de produção, inclusive C11 e retenção da folha. Falta comprovar cobertura de todas as perguntas do dia. app/escala/services/cadastro_realidade.py:519-535; app/folha/portas_retencao.py:381-383.
- **(2–3)** Medida antiga de 787 perguntas vivas em 394 dias-colab, 27/10. Pessoas distintas e horários [nao verificado]. Hipótese de uma pergunta exclusivamente cadastral: deve ir à lista administrativa. app/docs/BACKLOG.md:1253; app/docs/CORTES.md:980.
- **(B)** `PerguntaDisputa.objects.filter(data_evento__range=(ini,fim),colaborador__empresa=empresa,via_resolucao__in=['adesao','cadastro_folga'])`; manter `pergunta_viva(p,agora=A)` e perguntar `InsumosDoDono(...).dono(p.data_evento)` como no item 8. Contar por dono, incluindo `None`. app/chamados/models.py:3051-3061,3120,3196; app/chamados/juizes.py:963.
- **(4–6)** ESPERA PALAVRA, teto zero. O oráculo está entre as dívidas guardadas. Corte de 20/11 registrado até aval próprio de construção, atrás de F5, CADEIA e FERIADO. app/docs/CORTES.md:980,3750. **Ronald, autoriza construir o encaminhamento geral pelo juiz de dono que já existe?**

### 10. BACKLOG:1271 — UNIVERSO-DE-PERGUNTA-DO-DIA-SAO-DOIS
- **(0–1/A)** Vivo. Vigia lê FK direta; cartório ainda usa perguntas resolvedoras de chamados vivos. Hipótese 15/12 às 09h, uma pergunta sem chamado resolvedor: vigia conta uma, conjunto do cartório zero. Pela autoridade escolhida, deve pertencer ao dia. app/chamados/services/vigia_fio.py:374-382; app/ponto/services/cartorio.py:1648.
- **(2–3)** Em 18/10, 210 dias, 559 perguntas pela FK, 542 pelo fio, 20 exclusivas da FK e três exclusivas do fio. As 20 entram no universo do dia; as três exigem conferir e corrigir o escritor da FK. app/docs/BACKLOG.md:1271.
- **(B)** Para cada célula `x` da janela, `A=set(PerguntaDisputa.objects.filter(celula=x).values_list('pk',flat=True))`; `B={p.pk for ch in chamados_que_falam_de_batida(x.colaborador,somente_vivos=True).get(str(x.data),[]) for p in ch.perguntas_que_resolvem.all()}`. Contar `A-B` e `B-A` por pessoa-dia, com segundo recorte de `pergunta_viva` no mesmo instante. app/ponto/services/cartorio.py:133-157; app/chamados/models.py:4337-4342.
- **(4–6)** ESPERA PALAVRA. O243 inclui expressamente esta família e segue parada pelo corte de 29/12. Teto zero até remedição. O escritor `_nascer` já atribui FK quando encontra célula. app/docs/BACKLOG.md:1693; app/docs/CORTES.md:3751; app/chamados/models.py:3580,3699. **Autoriza liberar essa fatia da O243 após remedir os dois universos?**

### 11. BACKLOG:1238 — CHAVE-DE-ENTRADA-INCOMPLETA
- **(0–1/A)** Muitas entradas já absorvidas: veto, teto, regra, encerramento, fio, cobertura parcial, isenção, adesão, classe de vínculo e efeito da ausência. A lista original T12 não foi localizada [nao verificado]. app/ponto/services/cartorio.py:504-595.
- **(2–3/B)** [nao medido]. Sem exemplo atual provado de célula velha. Para cada `CelulaDia.objects.filter(data__range=(ini,fim),colaborador__empresa=empresa,julgada_em__isnull=False)`, comparar `julgar_celula(c,d,agora=A,apply_=False,forcar=False)` com `forcar=True`. Contar casos pulados normalmente cujo protesto forçado difere do persistido; conferir horizonte antes de atribuir ao hash. app/ponto/services/cartorio.py:1668-1693,1781,2423.
- **(4–6)** Teto zero. A mãe PROGRAMA-CELULA-E-O-DIA pousou. O próprio registro condiciona subida a caso medido. app/docs/BACKLOG.md:972,1238.

### 12. BACKLOG:1244 — GRUPO-1-LISTA-CODEX-T11
- **(0–1/A)** Quatro situações: (a) `decidir_tipo_estrito` ainda usa distância civil; (b) `tipo_por_marcos` idem, nas duas APIs; (c) `proximo_tipo_de` ainda busca vínculo ativo; (d) a vizinha de até 3h foi substituída pela simulação validada na grade. app/ponto/turnos.py:2619-2720; app/api/views.py:608-625; app/api/views_core.py:586-603; app/ponto/services/veredito_celula.py:390-490.
- **(2–3/B)** [nao medido]. Exemplo hipotético: marca às 00h02 de 16/12, marco às 23h58 de 15/12, diferença real quatro minutos. Os decisores civis podem ler 1.436 minutos. Consultar `batidas_apuraveis(c)` na janela, atribuir dia por `dia_do_turno_da_batida(c,b)`, obter `_,mk,pausas=_marcos_do_dia(c,d)` e confrontar os dois decisores com `_match_marcos` usando marcos encadeados. Para (c), comparar `proximo_tipo_de(c,b.timestamp)` com o papel da jornada. Para (d), ler `simular_trabalhou(c,d,mk,pausas,agora=A)`. Tipo originalmente enviado pela API [nao verificado]. app/escala/utils.py:617; app/ponto/services/veredito_celula.py:29-58.
- **(4–6)** (a–c) cruzam geometria da O280 em `app/ponto/turnos.py`, e (b) cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`, `app/api/views_core.py`. Helpers do motor exigem `!`. Teto zero até medida. A dívida guardada espera palavra de Ronald pelo corte de 29/12. app/docs/BACKLOG.md:1244; app/docs/CORTES.md:3750.

### 13. BACKLOG:1234 — GRUPO-1-DATA-SAIDA-ESPERADA
- **(0–1/A)** Já corrigido por remoção da função em 06/11. O caso documentado de turno 21/10, 19h–07h, gerava saída em 23/10, quando correta era 22/10. Agora a pergunta recebe o dia do turno, 21/10. app/escala/utils.py:1001-1005; app/escala/servico_jornada.py:495-510.
- **(2–3/B)** Caso col949 e pergunta #51310 citados em 29/10; extensão [nao medido]. `PerguntaDisputa.objects.filter(data_evento__range=(ini,fim),motivo__in=['orfao_14h','saida_sem_entrada'],batida_origem__isnull=False)`; contar divergências entre `p.data_evento` e `resolver_data_evento(p.colaborador,p.motivo,batida_origem=p.batida_origem)`. app/chamados/models.py:3051-3069; app/docs/BACKLOG.md:1234.
- **(4–6)** Teto zero. Venda de alteração do juiz T1 cruzaria O280. A cura pedida já ocorreu. app/ponto/turnos.py:3213-3241.

### 14. BACKLOG:1167 — O261-V-FASE-NA-LISTA
- **(0–1/A)** Já faz. C10 lê dias lavrados, dono e vínculo do próprio dia, com destino à correção de cadastro. O antigo `fora_de_fase` foi removido. app/escala/services/fase_12x36.py:68-76; app/escala/services/cadastro_realidade.py:473-489,1100,1176-1185.
- **(2–3)** Em 30/10, 11 vínculos; col451 com seis plantões sem batida e seis folgas com turno, incluindo 23/10 06h52–24/10 07h00. Hoje o caminho correto é C10. app/docs/BACKLOG.md:1167.
- **(B)** `_fase_deslocada(empresas=[empresa],hoje=hoje)` fornece dias e colaboradores. Filtrar `codigo='C10'` e `data` dentro da janela; confrontar com a lavra do item 8. app/escala/services/cadastro_realidade.py:473-489.
- **(4–6)** Teto zero. Aplicar correção de vínculo exigiria `!`; a tela e a porta do admin já existem. app/escala/services/cadastro_realidade.py:1176-1185; CLAUDE.md:193.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1178 | Ciclo | JA FAZ | Nova recusa após passagem pela porta | app/chamados/models.py:1282 |
| 1185 | Ato humano | LISTA AO DP | Duas pessoas, zero reaberturas vetadas medidas | app/docs/BACKLOG.md:1185 |
| 1188 | Frase | FECHAR | Dano atual sem medida | app/chamados/models.py:1292 |
| 1189 | Veto por eliminação | FECHAR | Absolvição exclui os dois módulos examinados | app/chamados/reconciliador.py:339 |
| 1155 | Relógio export | FECHAR | Resíduo conhecido, impacto sem medida | app/folha/fora_da_folha.py:144 |
| 1229 | Relógio injetado | FECHAR | Selo parcial, impacto sem medida | app/escala/tests/test_selo_grade_pede_o_instante.py:137 |
| 1200 | Calendário | JA FAZ | D4 fornece palavra do dia | app/colaboradores/services/calendario.py:859 |
| 1169 | Dono fase | JA FAZ | Juiz lê fase lavrada | app/ponto/management/commands/e6_oraculo.py:113 |
| 1253 | Dono geral | ESPERA PALAVRA | Corte exige aval próprio | app/docs/CORTES.md:980 |
| 1271 | Dois universos | ESPERA PALAVRA | Família O243 parada, remedição pendente | app/docs/CORTES.md:3751 |
| 1238 | Impressão | FECHAR | Nenhuma célula velha comprovada | app/docs/BACKLOG.md:1238 |
| 1244a | Flip | FATIA DE O280 | Geometria compartilhada, medida pendente | app/ponto/turnos.py:2619 |
| 1244b | Tipo retroativo | FATIA DE ESMERIL-V2 | Duas APIs em comum | app/api/views.py:608 |
| 1244c | Próximo tipo | FATIA DE O280 | Geometria compartilhada, medida pendente | app/ponto/turnos.py:2672 |
| 1244d | Vizinha | JA FAZ | Simulação validada pela grade | app/ponto/services/veredito_celula.py:470 |
| 1234 | Saída esperada | JA FAZ | Função antiga apagada | app/escala/utils.py:1001 |
| 1167 | Lista de fase | JA FAZ | C10 lê lavra e vínculo | app/escala/services/cadastro_realidade.py:1176 |

**Nenhuma obra independente abre.** As fatias aguardam medida e autorização da dona. Não há pedido de construtor habilitado pela entrada. CLAUDE.md:255-283.

## 01/01 14:14 · sessao c4be7bfd12fc · DESCARTADAS-SEM-LEITOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED-CERTO e tratar a catraca de dia | onde: app/core/tests/test_medida_turno_do_par.py:140

**Diff entregue na cópia, sem commit.** O censo estático revelou uma incompatibilidade. A chamada exigida em D-2 elevou as ocorrências de derivação de dia de 45 para 46. A catraca cobra 45 e permanece intacta. (`app/chamados/services/vigia_fio.py:871`, `app/core/tests/test_medida_turno_do_par.py:510`)

### Decisões

- **D-1:** função composta pelas autoridades existentes, com memo único e contagem por `descartadas`. `app/chamados/services/vigia_fio.py:867`
- **D-2:** atraso estritamente superior a 48 horas, competência pelo dia local gravado e recorte por empresa. `app/chamados/services/vigia_fio.py:868`
- **D-3:** imports no topo, sem ciclo identificado. `app/chamados/services/vigia_fio.py:136`, `app/ponto/turnos.py:36`, `app/api/hora_do_aparelho.py:56`
- **D-4:** contagem na saída e no carimbo, esperado zero, fora das listas de alarme. `app/chamados/management/commands/vigiar_fio_morto.py:88`, `:112`, `:256`, `:304`
- **D-5:** alterações junto de `cadastro_sem_turno` no comando e nos testes. `app/chamados/tests/test_o261_vigia_fio.py:971`, `app/chamados/tests/test_e4a2_c5_memoria.py:132`, `app/core/tests/test_fio_mudo_placar.py:132`

### Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `vigia_fio.py:867` | 10 |
| `vigiar_fio_morto.py:208` | 5 |
| `test_o261_vigia_fio.py:971` | 2 |
| `test_e4a2_c5_memoria.py:132` | 1 |
| `test_fio_mudo_placar.py:132` | 1 |
| `test_batida_atrasada_no_vigia.py:1` | 21 |
| **Produto** | **15/15** |
| **Testes** | **25/25** | [nao verificado]

Contagem por `git diff --numstat HEAD`, acrescida das 21 linhas do arquivo novo ainda não rastreado. Maior linha adicionada com 193 colunas.

### Cinco defeitos para plantar

Todos em `app/chamados/services/vigia_fio.py`. Teste que deve cair em cada mutante: `test_RED_batidas_atrasadas_abertas`, em `app/chamados/tests/test_batida_atrasada_no_vigia.py:12`.

| Defeito | Trecho literal único → troca | Caso que deve cair |
|---|---|---|
| Aceitar relógio adiantado | `timestamp_dispositivo__lt=F('timestamp') - datetime.timedelta(hours=JANELA_ATRASO_H)` → `timestamp_dispositivo__isnull=False` | −72 h |
| Abaixar janela | `hours=JANELA_ATRASO_H` → `hours=46` | 47 h |
| Contar retratada | `batidas_apuraveis(None)` → `batidas_apuraveis(None).model.objects.all()` | Retratada |
| Contar competência entregue | Remover `if not competencia_do_dia_entregue(timezone.localdate(b.timestamp), b.colaborador.empresa, memo)` | Entregue |
| Ignorar empresa | `q = q.filter(colaborador__empresa__in=list(empresas)) if empresas is not None else q` → `q = q` | Outra empresa |

O RED inclui também o limite exato de 48 horas. Na base, a função importada pelo teste ainda inexiste. (`app/chamados/tests/test_batida_atrasada_no_vigia.py:13`, `:18`)

Sintaxe conferida estaticamente. RED executado, mutantes, suíte e publicação no ESTADO: **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/chamados/services/vigia_fio.py:867, testemunha=app/api/hora_do_aparelho.py:156, RED=app/chamados/tests/test_batida_atrasada_no_vigia.py:12, quem-mais-le=bin/fio_estado.py:125, juizes novos=0, padrao=n/a (medida).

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

_2960 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
