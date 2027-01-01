# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 15:22** · publicado em **01/01/2027 15:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 15:22 · sessao e59cd626d8fa · ENTRADA-LOTE33-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1785

**A O280 absorve a retomada da V3, as diferenças estruturais das rubricas, o intervalo ainda incorreto e a conclusão da troca das fontes do motor.** As fatias 2 a 7 pousaram. A 8 e a 10 estão guardadas, a 9 depende da 8, e as 11 e 12 aguardam autorização para construir. O motor v2 continua pagando. `app/docs/BACKLOG.md:1785` `app/docs/CORTES.md:3937,5093-5099`

**Critério de entrada.** Menos de dez pessoas sem dinheiro errado exportado vai à saída simples. Alteração de motor, competência exportada, escala, vínculo ou migration exige `!`. Entradas fechadas, listas e esperas têm teto de zero voltas de construção. `CLAUDE.md:255-283` `app/docs/LEIS.md:67` `app/docs/CORTES.md:1208`

**Sondas abaixo.** Executar separadamente para `(m,a)=(12,2026)` e `(1,2027)`. `N(S)=(len({c for c,d in S}),len(set(S)))` conta pessoas e dias-pessoa. `J(e)=janela_fechamento(m,a,e)`. `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')`. `F=FechamentoMensal.objects.filter(mes=m,ano=a)`. Campos conferidos em `app/ponto/models.py:320-383,410-484` `app/ponto/janelas.py:22-69`. Resultados atuais [nao medido].

## Entrada das 15 linhas

**1133 — V3-RETOMA.** Absorção expressa pela O280. Em 31/10, HE100 feriado +682/+453 h e folga trabalhada −1.918/−722 h nas comps 09/10. Às 15:48, transbordo reverso decidido, −8,14 h em três dias da 09 para Pauta DP. Pela L-086, plantão previsto em feriado não recebe dobra. A diferença atual [nao verificado]. Arquivos comuns `calculador/he_diaria.py:72-102`, `calculador/regras.py:390-399`. Tetos da O280 mantidos, troca com `!`. `app/docs/BACKLOG.md:1133,1785` `app/docs/CORTES.md:3947` `app/docs/LEIS.md:120`
- Sonda de impacto `python manage.py diff_calculador --mes M --ano A --contra-gravado`. Conta por rubrica pessoas e dias divergentes. A porta nova tem diagnóstico separado `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:33-97,627-674`

**1152 — E6-POR-DONO.** Já faz a separação ESTRUTURA/CADASTRO/BATIDA. Em 11/12 o E6 deixou de ser critério e a retirada física ficou aguardando palavra. Sem novo caso de cálculo ou medida [nao medido]. Arquivo comum com motor novo, `e6_oraculo.py`, cujo destino está na dívida da DIA. Pergunta: autoriza retirar o E6 junto da dívida guardada? `app/ponto/management/commands/e6_oraculo.py:54-115` `app/docs/PROMPTS.md:3766` `app/docs/CORTES.md:3750`
- Sonda histórica `python manage.py e6_oraculo --mes M --ano A`, sem `--csv`. Conta dias e pessoas por dono. Serve como diagnóstico. `app/ponto/management/commands/e6_oraculo.py:294-318,395-459`

**1197 — COL309.** Espera admin. Em 30/10 às 14:2x, recálculo daria 181,93→178,06 h trabalhadas, previsto 13.020→12.180 min, DSR perdido 0→5 e saldo 0→−29,57 h. Zero linhas no TXT. Decisões dos quatro dias hoje [nao verificado]. Já houve `!` condicionado à lavra. Cruza `services/fechamento.py`, no pacote da O280. `app/docs/RELATO-ARQUIVO.md:48814-48815` `app/docs/BACKLOG.md:1197,1785`
- Condição original `CelulaDia.objects.filter(colaborador_id=309,data__in=[date(2026,8,23),date(2026,9,4),date(2026,9,6),date(2026,9,11)],veredito_via='admin').values('data','veredito','veredito_em')`. Exigir quatro dias. Sonda mensal de pendências `N(CelulaDia.objects.filter(colaborador__empresa=e,data__range=J(e),veredito__in=CelulaDia.VEREDITOS_ACUSAM).exclude(veredito_via='admin').values_list('colaborador_id','data'))`. A mesma origem do col309 [nao verificado]. `app/escala/models.py:1978-1982,2067-2077`

**1254 — O210.** Absorvida pela FOLHA-ESTRATIFICA em 18/12. Col417, 27/10 às 17:2x, 13.200→3.960 min previstos e 30→9 dias. Col931, 14.400→4.800 min, 30→10 dias, saldo −159,41→−39,98 h. Era defasagem do gravado. Em 17/12, quatro pessoas na comp 12 ficaram na lista residual ao DP. A comp 10 ficou fora da regravação de dezembro. Cruza `services/fechamento.py` com O280. `app/docs/BACKLOG.md:1254,1683,2670` `app/docs/CORTES.md:1522-1529`
- Sonda mensal `recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,retornar_objeto=True)` contra `F` nos campos `minutos_previstos,dias_previstos,semanas_dsr_perdido,saldo_banco_horas`. Diária: comparar `por_dia_da_grade(grade_do_fechamento(f))` com `D` nos minutos abonados, previstos e realizados. Contar chaves divergentes com `N`. DSR e saldo são ajustes mensais. `app/ponto/services/fechamento.py:654-679` `app/folha/export.py:390-400` `app/ponto/services/dia_pago.py:386-422`

**1255 — GATE10.** Em 22/10, 40 pares pessoa-rubrica, 34 pessoas, ESTRUTURA em 109 dias/26 pessoas. BATIDA em 13 dias/10 pessoas vai ao DP. Sete totais sem dia identificado continuam inconclusivos. L-099 e L-110 mandam julgar pela regra. `app/docs/BACKLOG.md:1255` `app/docs/LEIS.md:124,138`
- 243, 20 divergências de intervalo, absorvida pelas fatias 3/6. 200b, dez de HE/folga, pela 8. an2f, uma, pela 7 quanto ao noturno. 150 teve zero. A resolução individual atual [nao verificado]. `app/docs/BACKLOG.md:1255,1785` `app/docs/CORTES.md:4635-4653,4985-5005`
- 8069 ainda tem resíduo. Col79 em 29/09, entrada 254 min após marco, saída um minuto antes, 465/720 min. Sistema desconta zero, regra 255 min. Hora absoluta [nao verificado]. O antigo gate de `motor_calculo_v2.py:1881` mudou de lugar. Persiste em `:2547-2572`, e a V3 declara T8 indeterminado em `calculador/pontualidade.py:149-157`. Pergunta: autoriza resolver o predicado da entrada efetivamente atrasada na O280? `app/docs/RELATO-ARQUIVO.md:51438-51463`
- Sonda por rubrica: montar `M` e `O` com `DiaPago` das versões motor e oraculo, indexados por `(colaborador_id,data)`. `N({k for k in M.keys() & O.keys() if getattr(M[k],campo)!=getattr(O[k],campo)})`. Campos `horas_extras_100_feriado`, `horas_folga_trabalhada`, `horas_intra_indenizada`, `horas_noturnas`, `horas_atraso`, `horas_saida_antecipada`. Separar ausências de versão. Impacto, não certificação. `app/ponto/models.py:323-348`

**1245 — CONTRATO-20-E2.** (i) Dos 22 originais, 12 voltavam pela porta e dez da 09 iam ao DP. Em 17/12 ainda havia 16 cobranças espúrias, dez pessoas, zero entregue. A classe específica de folga tinha oito dias/quatro pessoas. Detector consulta feriado, faltando cobertura integral da classe. Data/hora individual [nao verificado]. Saída DP. `app/docs/BACKLOG.md:1237,1245` `app/ponto/management/commands/detectar_ausencias.py:617-641`
- (ii) Eventos de regeneração, município e vínculo presentes. Cron rebaixado a VIGIA desde 04/11. A causa histórica por ato permanece [nao verificado]. Juiz compartilhado com a Pirâmide, `app/core/juizes.py:302`. Alterar escala/vínculo exige `!`. `app/ponto/portas/celula.py:628-660` `app/colaboradores/services/vinculo.py:977-1075` `app/config/crons.py:2234-2236`
- Sonda `N({(ch.colaborador_id,d) for ch,d in espurios(universo()) if J(ch.colaborador.empresa)[0]<=d<=J(ch.colaborador.empresa)[1]})`, funções de `app/chamados/services/feriado_reavaliar.py:16-41`. O estado atual permite contar o estoque. O ato causador exige trilha histórica em `app/core/models.py:359-369`.

**1397 — O239.** Diagnóstico fechado. Col49, 30/09 às 22:27, após TXT das 20:07. Col221, 03/10 às 00:55, após TXT de 01/10 às 22:44. Duas escritas sem origem identificada. A regra atual permite recálculo fora da guarda pela L-113. A 09 segue protegida. Valor pago versus devido [nao verificado]. Pauta DP se houver diferença. Cruza `services/fechamento.py` com O280. `app/docs/BACKLOG.md:1397` `app/docs/LEIS.md:160-161` `app/ponto/services/fechamento.py:39-53,1956-1967`
- Sonda: `x=competencia_entregue(e.pk,m,a,registro=True)`. Se existir, `N(D.filter(colaborador__empresa=e,lavrado_em__gt=x.gerado_em).values_list('colaborador_id','data'))`. Acrescentar `F.filter(colaborador__empresa=e,atualizado_em__gt=x.gerado_em)`. São candidatos a escrita posterior, origem indevida [nao verificado]. `app/folha/export.py:731-770` `app/ponto/models.py:380-383,483-484`

**1404 — O222.** A releitura após a fábrica e o descarte da sobra continuam presentes. Caso de teste 23/09, jornada 08–17, lavra em 07/10 às 18:45, `furo`→`cobrado`, zero minutos. Em 17/10, 381 dias mudaram, 516 emissões nos dois lados, zero pessoas mudaram de retenção. Descarte indevido, zero na frota. Os 31/9.008 dias passaram a convergir em uma passada. Juiz comum com Pirâmide. `app/ponto/services/cartorio.py:1167-1171,1190-1232,1265-1270` `app/ponto/tests/test_bateria_lavratura.py:1181-1211,1251-1278` `app/docs/BACKLOG.md:1404`
- Sonda de estoque: células `veredito='furo',veredito_via='cartorio'`, por `J(e)`, com cobrança viva segundo `cobranca_viva_do_dia`. Contar pares célula/pessoa. A primeira passada e a sobra descartada não são reconstruíveis exatamente pelo estado persistido. `app/escala/models.py:1978-2077` `app/chamados/juizes.py:2494`

**1387 — O232.** Pousos A/B em 09/10 e complemento da ata em 26/10. Col1006, 03/10 18:55 E, 22:00 S, 23:00 E, 04/10 08:59 S. A saída pertence ao turno de 03/10, 784 min antes das decisões de HE, sem a órfã seguinte. Em 27/10, 18 células/13 pessoas rejulgadas, zero dinheiro. Código atual inclui a borda e o montador da ata. O280 fatia 2 consome essa autoridade. `app/ponto/turnos.py:635-722,942-1093` `app/escala/utils.py:2143-2229` `app/docs/BACKLOG.md:1387,1919,1946` `app/docs/LEIS.md:158`
- Sonda: `turnos_do_colab(c,*J(e))`. Selecionar turno fechado cruzando meia-noite cuja última lâmpada em `CelulaDia.ata` esteja apagada no dia do turno e cuja saída conste das órfãs na célula seguinte. Contar `(c.pk,t.data_turno)` com `N`. `app/ponto/turnos.py:43,1993` `app/ponto/services/cartorio.py:770-796` `app/escala/models.py:2077`

**1529 — O49.** A afirmação antiga de que o motor ignora a flag caiu. O campo está em `escala/models.py:164` e o leitor em `motor_calculo_v2.py:2194-2255`. Em 13/08 06:56/13:15/15:57 e 18/08 06:52/13:30/15:50, pausa fixa, 440 min trabalhados, zero HE e intra. Em 22/12, nove pessoas/56 dias, 2.267→813 min. A espera de setembro foi revogada. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:232-251` `app/docs/CORTES.md:368,1104` `app/docs/BACKLOG.md:2978`
- **Ainda erra por duração.** Caso de teste 13/08, 07–19, pausa cadastrada de 60 sem batida, flag False: sistema 720 trabalhados e 60 intra, regra 660 e zero. Absorvido nas fatias 3/6 da O280, troca com `!`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:29,260-274` `app/docs/LEIS.md:79-82`
- Pausa batida e paga também foi medida em 29/12. Col1102, 20/12, 18:57/01:01/02:01/06:51, deve ter 655 min e zero pausa paga, sistema pagava 60. O botão do admin encerrou sem pouso em 31/12 às 23:58, com 12 pessoas/17 dias para DP. `app/docs/CORTES.md:3749-3752` `app/docs/BACKLOG.md:2956`
- Sonda: cruzar `D.filter(horas_intra_indenizada__gt=0)` com `CelulaDia.objects.filter(trabalha=True,escala_geradora__tipo_escala__intervalo_modo='duracao',escala_geradora__tipo_escala__intervalo_indenizavel=False)` por `(colaborador_id,data)`. Confirmar ausência de pausa com `intervalos_do_turno` e contar por `N`. `app/escala/models.py:159-168,1133,1978-1992` `app/ponto/turnos.py:499-543`

**1561 — O60.** Fontes corrigidas. Motor lê períodos pelo marco, previsto pelo dia e piso de intervalo. Col369, 23/09 07:01/13:00/13:59/14:59, caso registrado de zero→419 min. Col840, 13–19, previsto 720→345 min. Certificação integral dos 26 campos [nao verificado]. Saldo na O280 fatias 2–6. A antiga proibição da flag foi superada pela L-031; 07/08 canceladas, 09 continua esperando `!` de critério. `app/ponto/motor_calculo_v2.py:638-778,1461-1520,2166-2255,3083-3086` `app/ponto/tests/test_e3_completa_o_marco_manda.py:6-16,125-143` `app/docs/BACKLOG.md:1561`
- Sonda `N({(d.colaborador_id,d.data) for d in D.select_related('colaborador') if d.minutos_previstos!=minutos_previstos_do_dia(d.colaborador,d.data)})`. Separar isentos, retratações e diferenças de cadastro antes de declarar erro estrutural. `app/escala/utils.py:2428-2478` `app/docs/LEIS.md:124`

**1519 — O39 (1).** Botão Reabrir existe. A porta exige `editar_folha`, muda aprovado→aberto e registra autor e descrição. Falta motivo obrigatório e antes/depois. O antigo `views.py:872` já é outro trecho. O corte FOLHA-IGUAL-A-ANTIGA de 27/12 deixou essa ampliação registrada, aguardando palavra. Arquivo comum com livro dos toques, `app/ponto/views.py:1483-1507`. Col504, 09/2026, estado atual [nao verificado]. Autoriza completar exclusivamente motivo e trilha da reabertura? `app/docs/CORTES.md:3084` `app/docs/BACKLOG.md:1504`
- Sonda `LogAuditoria.objects.filter(acao='reabrir_fech_colab',modelo='FechamentoMensal',objeto_id__in=F.values('pk'),valor_antes__isnull=True,valor_depois__isnull=True)`. Cruzar objeto com colaborador do FM. Dia de jornada não existe nesse ato mensal. `app/core/models.py:360-371`

**1519 — O39 (2).** K6 recusa antes da materialização, informa competência entregue e conserva a pergunta para DP. Reabrir a linha não derruba a guarda de entrega. Pergunta 25092, col504, hora e resultado atual [nao verificado]. O aviso já existe. Juiz comum com Pirâmide, K6. `app/chamados/services/validacao.py:821-828` `app/chamados/services/materializacao.py:915-917` `app/ponto/services/fechamento.py:2048-2099`
- Sonda `N(PerguntaDisputa.objects.filter(pk__in=LogAuditoria.objects.filter(acao='veto_competencia_do_fato',modelo='PerguntaDisputa').values('objeto_id'),colaborador__empresa=e,data_evento__range=J(e)).values_list('colaborador_id','data_evento'))`. `app/chamados/models.py:3051-3061` `app/core/models.py:360-371`

**1542 — O58.** Registro livre já pousado. Avulso, lote e rescisão guardam autor, período e PDF, com hash nulo por decisão. Em 26/09, 71/75 lotes livres e 1.709/1.720 espelhos sem hash. Hora individual [nao verificado]. Hash espera parecer jurídico. O antigo `folha/services.py:174` não existe mais nesse caminho. Pergunta: o advogado autorizou carimbar hash no período livre? `app/relatorios/services.py:101-116,279-283` `app/relatorios/views.py:1160-1163` `app/folha/views_rescisao.py:366-368` `app/docs/BACKLOG.md:1542,1545`
- Sonda `RegistroPDFAuditavel.objects.filter(tipo='espelho_livre',hash_sha256__isnull=True,data_inicio__lte=fim,data_fim__gte=ini,colaborador_id__in=Colaborador.objects.filter(empresa=e).values('pk')).values_list('colaborador_id','data_inicio','data_fim')`. Expandir cada interseção com `J(e)` em dias e aplicar `N`. PDFs antigos sem registro permanecem [nao verificado]. `app/relatorios/models.py:23-59`

**1544 — K6-SITIOS.** Inventário de 26/11: 64 sítios, 61 fora do cartório. Nenhum dia-pessoa com dano foi provado [nao medido]. RAZAO-DA-SOBRA pousou em 03/12, portanto a espera de dependência terminou. O corte literal RAZAO-LEIS-1-6-2611 em CORTES [nao verificado]. Cruza Pirâmide no registro do K6. Sonda mínima: recensear os 61 chamadores atuais, cruzar `LogAuditoria.ator,modelo,objeto_id,criado_em,valor_antes,valor_depois` com a competência do fato. Não há campo que identifique exatamente o sítio executor. `app/docs/BACKLOG.md:1544` `app/docs/CORTES.md:1020` `app/core/juizes.py:346-354` `app/core/models.py:359-369`

**1157 — PERGUNTA-VIVA-LOGA.** O defeito de log permanece. Exemplo registrado em 05/10, perguntas 36573/38273, resposta 12:00, tipo cobrado S e ata E. O retorno S está correto e o código emite ERROR para situação prevista. Em 17/11, 729 erros/24h, 125 perguntas, zero HTTP 500. Já existe resumo diagnóstico. Cruza juiz C6 da Pirâmide. Saída simples, aviso. `app/chamados/services/materializacao.py:540-605` `app/docs/BACKLOG.md:1157,1684` `app/chamados/management/commands/reconstruir_lista_resolver.py:14-47`
- Sonda: `PerguntaDisputa.objects.filter(tipo_resposta='hora',colaborador__empresa=e,data_evento__range=J(e))`. Para cada `p`, chamar `pergunta_viva(p)` sob `_observar_chamadas()` e incluir `(p.colaborador_id,p.data_evento)` quando `r.get('tipo_pelo_marco',(None,False))[1]`. Aplicar `N`. `app/chamados/management/commands/medir_ramo_slot_celula.py:52-103` `app/chamados/models.py:3051-3075`

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1133 | Retoma | FATIA DE O280 | Absorção expressa, troca ainda protegida | `app/docs/CORTES.md:3947` |
| 1152 | Medida | FECHAR | E6 aposentado como critério | `app/docs/PROMPTS.md:3766` |
| 1197 | Recálculo | LISTA AO DP | Quatro decisões do admin antes do ato autorizado | `app/docs/BACKLOG.md:1197` |
| 1254 | Deriva | FECHAR | Absorvida pela estratificação | `app/docs/BACKLOG.md:1683` |
| 1255 | 243/200b/an2f | FATIA DE O280 | Rubricas cobertas pelo desenho novo | `app/docs/CORTES.md:4635,4985` |
| 1255 | 8069 | ESPERA PALAVRA | Predicado T8 continua sem resposta | `app/ponto/calculador/pontualidade.py:149` |
| 1255 | BATIDA | LISTA AO DP | Dono já medido | `app/docs/BACKLOG.md:1255` |
| 1245 | (i) Emissores | LISTA AO DP | Classe residual pequena sem competência entregue | `app/docs/BACKLOG.md:1237,1245` |
| 1245 | (ii) Eventos | JA FAZ | Eventos presentes e cron vigia | `app/config/crons.py:2234` |
| 1397 | Escritas antigas | FECHAR | Diagnóstico fechado, escritor desconhecido | `app/docs/BACKLOG.md:1397` |
| 1404 | A e B | JA FAZ | Releitura e descarte na origem | `app/ponto/services/cartorio.py:1230,1268` |
| 1387 | Borda e ata | JA FAZ | Pousos e complemento presentes | `app/docs/BACKLOG.md:1919` |
| 1529 | Pausa fixa | JA FAZ | Cadastro lido pelo motor | `app/ponto/motor_calculo_v2.py:2216` |
| 1529 | Duração | FATIA DE O280 | Resíduo do cálculo na pausa | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:260` |
| 1529 | Pausa batida | LISTA AO DP | Última volta encerrou sem pouso | `app/docs/BACKLOG.md:2956` |
| 1561 | Fontes e saldo | FATIA DE O280 | Fontes migradas, troca pendente | `app/docs/BACKLOG.md:1785` |
| 1561 | Apply 09 | ESPERA ! | Competência protegida | `app/docs/BACKLOG.md:1561` |
| 1519 | (1) Motivo | ESPERA PALAVRA | Corte explícito de só registrar | `app/docs/CORTES.md:3084` |
| 1519 | (2) Recusa | LISTA AO DP | Recusa informada pela porta K6 | `app/chamados/services/materializacao.py:915` |
| 1542 | Registro | JA FAZ | PDF livre recuperável | `app/relatorios/services.py:101` |
| 1542 | Hash | ESPERA PALAVRA | Parecer jurídico pendente | `app/docs/BACKLOG.md:1542` |
| 1544 | 61 sítios | FECHAR | Inventário sem dano demonstrado | `app/docs/BACKLOG.md:1544` |
| 1157 | Log | FECHAR | Aviso simples já contado | `app/docs/BACKLOG.md:1157` |

**Nenhuma obra independente abre.** As fatias de dinheiro ficam na O280, nos tetos autorizados. As demais têm saída existente, cura pousada ou autorização pendente. `CLAUDE.md:264-283` `app/docs/CORTES.md:5093-5099`

Limites da leitura [nao verificado]: o anexo não existia como arquivo, usei o texto fornecido e as linhas do BACKLOG. A cópia não tinha metadados Git para conferir o hash. Uma janela de cartório do explorador excedeu a dieta, com 169 linhas. Nenhuma sonda foi executada em produção, nenhuma suíte foi rodada e nenhum arquivo foi alterado. [nao verificado]

## 01/01 15:21 · sessao 2475d02eb729 · ENTRADA-LOTE34-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: bin/disjuntor.py:2507

**Conferência de 01/01/2027**

As 17 linhas estão em `app/docs/BACKLOG.md`, nas posições indicadas. O anexo avulso e a identificação Git do commit estão [nao verificado]. A leitura foi feita sobre a cópia fornecida.

A entrada exige impacto medido, solução existente, dependências e teto. Alterações no motor v2, competência exportada, escala, vínculo e migrations exigem autorização própria. `CLAUDE.md:193,255-283`.

**Moratória:** FOCO-PRODUTO-V2-1312-0225 registra ferramentas até os três pousos previstos. Em 01/01, Ronald abriu exceção exclusivamente para a receita de provas da ESMERIL. O corte original no CORTES está [nao verificado]; seu literal consta em `app/docs/PROMPTS.md:3870` e a emenda vigente em `app/docs/CORTES.md:5156-5157`.

**ESMERIL-DA-FABRICA:** já cobre registro de tentativas, prova por entrada e controle da bateria. O selo da O112 integra seu inventário. Os 149 selos continuam rodando. As curas antigas O11, O20, O56 e O57 antecedem essa obra. Absorção específica das demais linhas [nao verificado]. `app/docs/BACKLOG.md:3062`, `bin/selos_pouso.json:497-505`, `app/docs/CORTES.md:4756`.

### Respostas por linha

- **1048 — O261-E-F5C.** Já faz. O predicado do clique morto distingue carimbo de materialização efetiva; o fio o consome. Em 02/09, 815 de 2.069 materializadas tinham lastro e 1.254 precisavam permanecer visíveis. Erro atual [nao verificado]. Registrar juiz cruzaria PIRAMIDE em `app/core/juizes.py` e exigiria corte L-011. Teto zero. `app/chamados/services/raiox.py:191-227`, `app/chamados/services/fio.py:714-717`, `app/docs/LEIS.md:69`.
- **1120 — TELA-PREFIXO-SEM-GUARDA.** A falha do selo permanece. Compara includes sem prefixos. As duas rotas atuais coincidem. Se `colaboradores/` mudar, três caminhos do diagnóstico ficam órfãos sem vermelho. Ocorrência real [nao verificado]. Sonda mínima: comparar AST dos pares prefixo/include e referências JS. Sem dano provado, fechar. Teto zero. `app/core/tests/test_rota_pede_sessao.py:150-163,307-316`, `app/config/urls.py:28`, `app/ponto/services/diagnostico_escala.py:41-45`.
- **1210 — B3.** Vivo. Em 14/12 às 03:08, opus aprovou com zero bloqueios e 20.277 testes, mas o B3 permaneceu fechado pela reprovação de outra sessão. Ronald liberou às 23:20. O recibo APROVA-DIFF já é permanente, porém o segundo portão continua dependendo do estado B3. Teto proposto: uma volta. **Autoriza corrigir a leitura entre sessões?** `app/docs/RELATO.md:1299`, `bin/disjuntor.py:1450-1468,2493-2516,2636-2694`.
- **1350 — O98.** Parcial. Glossário existente e CLAUDE já aponta para ele. Faltam completar os 21 termos, conferir âncoras, PRIMER e geração do card. Em 10/10, 20 insumos conferidos. Dano atual [nao medido]. Sonda: censo dos 21 termos e comparação do card com sua fonte. Teto proposto: uma volta documental. **Autoriza completar a O98 na vaga de instrumento?** `app/docs/GLOSSARIO.md:3-34`, `mensageria/nucleo/repertorio.py:106-108`, `app/docs/CORTES.md:797`.
- **1391 — O224.** Fechada integralmente. Em 10/10 às 11:0x, Ronald redefiniu o pronto para o número alcançado. Redução de 11.829 caracteres, aproximadamente 5,9 mil tokens conforme registro, 66 selos verdes. Teto zero. `app/docs/RELATO-ARQUIVO.md:39789-39815`, `app/docs/LEIS.md:137`.
- **1407 — O220.** Fechada em 07/10. Redução da carga viva de 275.549 bytes, 21,1%, com 62 selos e delta zero. L-109 continua mandando mover a história e preservar a regra. Sonda: tamanhos e ponteiros atuais. Teto zero. `app/docs/BACKLOG.md:1407`, `app/docs/LEIS.md:33-40,137`.
- **1428 — O122.** Etapa 1 restaurada, etapas seguintes avançaram. Wizard em Atalhos. Em 31/12, 426 escalas, 204 utilizadas e 577 pessoas. Falta clique final registrado. Cruza PILULA-UMA-MEDIDA em `app/escala/tests/test_o122_etapa1_barra_em_tipos.py`; teto zero para a entrada antiga. `app/escala/views.py:475-520`, `app/docs/BACKLOG.md:3040`, `app/docs/CORTES.md:4206,4395`.
- **1438 — O112.** Derivado atualizado depois do push. Foram seis recusas em 02/10, cerca de dez minutos por recusa. A medida da sombra também passou a conservar o último valor e recusar duração ausente. Resta a falha de índice da O57. Teto zero para a cura original. `bin/pos_push.sh:4-37`, `bin/crons_duracao.py:108-118`, `app/config/crons.py:283-309`.
- **1443 — O107.** Fechada. Em 01/10, início às 04:08 mais 1.947 segundos terminava às 04:40:27, invadindo 27 segundos do vizinho. Hoje o início deriva da duração, e a impossibilidade levanta erro. A saturação mais recente pertence à CRON-NAO-CABE-SOMBRA-155-MIN, autorizada em duas voltas. `app/config/crons.py:173-176,276-313,403-405`, `app/docs/CORTES.md:4069`.
- **1456 — O4 (1).** Já faz a guarda contra morte em lote. P0 de 20/09 à meia-noite: 304 ativos sem acesso, 201 previstos no dia seguinte. Censo de 01/10 registrou zero escritores capazes de matar várias credenciais. `app/core/models.py:301-327`, `app/core/tests/test_acesso_nunca_em_lote.py:40-124`.
- **1456 — O4 (2).** A migração por estado existe. O legado aceito ganha carimbo de última observação. Publicação de `tokens_sem_carimbo` no placar [nao verificado]. Cabe consulta ou aviso simples. `app/api/credencial.py:106-168`, `app/core/models.py:329-339`.
- **1456 — O4 (3). ACHADO.** A regra registrada diz acima de 30%; o cron usa 40% e piso de 15 aparelhos. Exemplo sintético, 01/01 às 10h, seis de quinze falhando: código responde OK, regra antiga manda alarmar. Ocorrência real [nao verificado]. Autorização da mudança de limite [nao verificado]. A lista de auth também cita `views_auth.py`, enquanto o login está em `api/views.py`, arquivo do livro e ESMERIL-V2. Teto proposto: uma volta. **Ronald confirma 40% e piso de 15 aparelhos?** `app/docs/BACKLOG.md:1456`, `bin/vigia_logins.sh:28,43,52-60`, `app/config/crons.py:348`, `app/api/views.py:221`.
- **1456 — O4 (4).** Replay equivalente autorizado. Em 01/10 às 01:4x, 55 credenciais comparadas, zero mudanças. A janela horária foi retirada em 06/12; smoke específico de login e batida é a fatia 2 registrada. **Autoriza abrir essa fatia do smoke?** `app/docs/CORTES.md:691,888`, `app/docs/PROMPTS.md:3564`, `bin/deploy.sh:127-130`, `app/docs/BACKLOG.md:776`.
- **1456 — O4 (5).** Já faz. Sete casos de regressão guardam a passagem do relógio e revogação por senha. `app/api/tests/test_regressao_p0_relogio.py:51-95`, `app/docs/RELATO-ARQUIVO.md:31289`.
- **1456 — O4 (6).** Já faz lista e pauta de deslogados. Em 30/09, sete de nove pautas manuais estavam erradas; a origem foi corrigida. Último login antigo, isoladamente, não prova deslogamento. `app/ponto/services/deslogados.py:74-197`, `app/ponto/services/pautas_dos_deslogados.py:8-22,51-84`.
- **1463 — O11.** Fechada em 01/10 às 12:3x. Cinco de oito fatias caíram em 24/09 às 21:5x por contador cravado. Hoje o contador deriva de `len(pend)`. Cruzamento histórico com PIRAMIDE em `app/core/juizes.py`. Sonda: censo dos asserts numéricos. Teto zero. `app/core/registro_baixa.py:141-161`, `app/ponto/tests/test_contract_juiz_feriado.py:96-110`.
- **1464 — O12.** Fechada em 01/10 às 12:4x. Em 24/09, 19 de 196 turnos mudavam de classificação sem consumidor. As três chaves mortas desapareceram; PDF lê feriado do espelho e folga gravada. Horários individuais [nao verificado]. Teto zero. `app/relatorios/pdf_espelho.py:256-259,455-459,575-576`, `app/relatorios/cartao_pela_celula.py:113`.
- **1498 — O20.** Fechada. Dois falsos vermelhos em 24/09. Em 01/10, 36 contratos migrados, 16 imunes por AST, 19 sem leitura e 11 exceções declaradas. Sonda: censo de leitores de fonte. Exceções documentadas permanecem; erro novo [nao verificado]. Teto zero. `app/core/censo_fonte.py:37-67`, `app/core/tests/test_o20_contrato_julga_codigo.py:122-161,179-208`.
- **1501 — O23.** Fechada. Em 24/09, contador deu 1,0 contra 1,5. Hoje filtra usuário e ações e desempata por instante e PK. Cruza HAIKU-OPERADOR-FAZ em `app/core/intake_conversa.py`. Sonda separa empates e universos. Teto zero. `app/core/intake_conversa.py:90-139`, `app/core/tests/test_haiku_contador_ordem.py:26-47`.
- **1515 — O35 F1.** Feita. Exceções derivadas da declaração. A meta de 22 foi substituída por 20 pela L-100. O selo recusa verde com exceção cheia. `app/core/configuracao_efeito.py:297-320`, `app/core/contratos_estruturais.py:1048-1065`, `app/docs/CORTES.md:741`.
- **1515 — O35 F2.** Quatro células declaradas e verdes: batida, escala, fechamento e escritor de chamado. Em 25/09, havia 122 escritas fora de porta em 49 arquivos; em 22/10 o censo do escritor zerou. `app/core/contratos_estruturais.py:360-388,451-457,503-527`.
- **1515 — O35 F3.** A12 e A6 curados em 25/09. A12 corrigiu 81 dias futuros em dez pessoas; A6 tinha zero pessoas em produção. A14 resolvido por corte de 03/10: escrita pela porta, leitura condicionada ao vigia. Medição 11/11, zero nos dois sentidos. Cruza PIRAMIDE em `app/core/juizes.py` e livro em `app/ponto/views.py:2624`. `app/core/juizes.py:465-494`, `app/relatorios/views.py:284-301`.
- **1515 — O35 F4 e proximidade.** Fallback próprio substituído pelo zero declarado da L-103. `_perto` passou a perguntar à autoridade. O saldo real de turno/marcos pertence à DIA-DA-BATIDA-JUIZ-UNICO. Cruza motor v2, que exigiria `!` para nova alteração. Teto zero nesta entrada. `app/escala/utils.py:2234-2248`, `app/ponto/motor_calculo_v2.py:2501-2515`, `app/core/contratos_estruturais.py:227-232`.
- **1540 — O56.** Fechada. Desde a cura, a suíte recebe o commit por `git archive`. A árvore suja não aproveita carimbo de outro commit. Sonda: comparar SHA do push e árvore montada. Impacto atual [nao medido]. `bin/pre-push.sh:27-43,65-74,144`, `bin/arvore_do_push.sh:2-14`.
- **1541 — O57. ACHADO.** Cura original pousou em 26/09, `a8fa5dcf`. Dois selos tinham sido apagados indevidamente. Há tripwire e commit por caminhos, mas `pos_push` ainda commita o índice inteiro. Uma alteração alheia staged pode entrar junto do TICKETS. Ocorrência atual [nao verificado]. Teto proposto: uma volta. **Autoriza corrigir o escritor remanescente da O57?** `app/docs/TICKETS.md:590`, `bin/commit_so_o_declarado.sh:30-54`, `bin/pos_push.sh:28-31`.

### Sondas exatas propostas, sem execução

Para cada mês, `a,b` são respectivamente `2026-12-01,2027-01-01` e `2027-01-01,2027-02-01`. `dias` contém as datas desse intervalo. Para cada conjunto `P` de pares pessoa-dia, a contagem é `len({c for c,d in P}), len(P)`. Resultados atuais de todas as consultas [nao medido].

- **1048:** `P={(p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(data_evento__gte=a,data_evento__lt=b,materializada_em__isnull=False) if pergunta_sem_acao_possivel(p)}`. Conta exclusões pela regra atual; divergência histórica [nao verificado]. `app/chamados/models.py:3051-3061,4345`, `app/chamados/services/raiox.py:191-227`.
- **1428:** `P={k for k,v in vinculos_dos_dias((c,d) for c in Colaborador.objects.values_list('pk',flat=True) for d in dias).items() if v is not None}`. Mede utilização, inclusive previsão futura. `app/escala/alimentacao.py:340-362`, `app/escala/models.py:1130-1136`.
- **1456(2):** `P=set(CredencialUsuario.objects.filter(usuario__colaborador__isnull=False,legado_visto_em__date__gte=a,legado_visto_em__date__lt=b).annotate(d=TruncDate('legado_visto_em')).values_list('usuario__colaborador__pk','d'))`. Somente última observação disponível. `app/core/models.py:329-339`, `app/colaboradores/models.py:353`.
- **1456(6):** `R=MetricaSnapshot.objects.filter(chave='app_deslogados',escopo='frota',escopo_id__isnull=True,data_ref__gte=a,data_ref__lt=b).values_list('data_ref','detalhe')`; `P={(i['colaborador_id'],d) for d,x in R for i in x.get('itens',[]) if i['sessao']!='entrou depois'}`. Conta dias fotografados. `app/inteligencia/models.py:81-105`, `app/ponto/services/deslogados.py:169-197`.
- **1464:** Para cada `(mes,ano)`, percorrer `universo_da_competencia(mes,ano)`; obter `ini,fim=janela_competencia(c.empresa,mes,ano)`; para cada turno fechado de `turnos_do_colab(c,ini,fim)`, definir `d=t.data_turno`, `e=t.entrada.timestamp.date()`, `h=feriados_do_colab(c,min(d,e),max(d,e))`; incluir `(c.pk,d)` quando `(d in h)!=(e in h)`. Mede exposição à classificação antiga. `app/ponto/turnos.py:1993-2013`, `app/core/feriados.py:135-168`, `app/folha/export.py:51-55`.
- **1501:** `LogAuditoria.objects.filter(acao='ia_acao_turno',criado_em__date__gte=a,criado_em__date__lt=b).values_list('usuario_id','objeto_id','criado_em','pk','descricao')`. Agrupar pelo primeiro segmento de `descricao`, contar pares objeto-dia positivos com empate de instante entre pergunta e preview. Mede exposição ao flake antigo. `app/core/models.py:349-366`, `app/core/intake_conversa.py:80-85,116-139`.
- **1515 F3:** `P={(x.colaborador_id,d) for x in Ausencia.objects.filter(status='aprovada',data__lt=b) for d in dias_da_ausencia(x.tipo,x.data,x.data_fim,a,b-timedelta(days=1))}`. Mede cobertura. Para A14, `divergencia_situacao_afastado()` mede o cadastro atual; estado cadastral histórico [nao verificado]. `app/ponto/models.py:753-771,819`, `app/ponto/services/afastado_avisa.py:147-173`.
- **1515 F4:** `P={(x.colaborador_id,x.data) for x in CelulaDia.objects.filter(data__gte=a,data__lt=b).select_related('colaborador') if realizado_do_dia(x.colaborador,x.data).sem_turno}`. Mede dias sem par, cujo zero é devido pela regra. `app/escala/models.py:1978-1987`, `app/ponto/turnos.py:771-794`.
- Nas demais linhas de fábrica e documentação, não existe população pessoa-dia correspondente. O4(1,3,4,5) também carece de histórico de tokens emitidos e rejeições 401. Contagem exata por pessoa [nao verificado]. `app/core/models.py:325-327`, `bin/vigia_logins.sh:9-11`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1048 | Clique morto | JA FAZ | Predicado existente | `app/chamados/services/raiox.py:191` |
| 1120 | Prefixos | FECHAR | Risco hipotético sem dano provado | `app/core/tests/test_rota_pede_sessao.py:150` |
| 1210 | B3 | ESPERA PALAVRA | Portão permanece dependente da sessão | `bin/disjuntor.py:2507` |
| 1350 | O98 | ESPERA PALAVRA | Documento incompleto e ferramenta congelada | `app/docs/CORTES.md:797,5157` |
| 1391 | O224 | FECHAR | Pronto redefinido e cumprido | `app/docs/RELATO-ARQUIVO.md:39789` |
| 1407 | O220 | FECHAR | Dieta realizada | `app/docs/BACKLOG.md:1407` |
| 1428 | O122 | JA FAZ | Barra e wizard já restaurados | `app/escala/views.py:513` |
| 1438 | O112 | JA FAZ | Derivado escrito após push | `bin/pos_push.sh:19` |
| 1443 | O107 | JA FAZ | Horário derivado da medida | `app/config/crons.py:283` |
| 1456 | O4.1 | JA FAZ | Guarda contra revogação em lote | `app/core/tests/test_acesso_nunca_em_lote.py:116` |
| 1456 | O4.2 | JA FAZ | Credencial por estado | `app/api/credencial.py:157` |
| 1456 | O4.3 | ESPERA PALAVRA | Limite diverge do registrado | `bin/vigia_logins.sh:28` |
| 1456 | O4.4 | JA FAZ | Replay autorizado | `app/docs/CORTES.md:691` |
| 1456 | O4.4 smoke | ESPERA PALAVRA | Fatia posterior registrada | `app/docs/BACKLOG.md:776` |
| 1456 | O4.5 | JA FAZ | Regressão do relógio coberta | `app/api/tests/test_regressao_p0_relogio.py:51` |
| 1456 | O4.6 | JA FAZ | Lista e pauta existentes | `app/ponto/services/deslogados.py:169` |
| 1463 | O11 | FECHAR | Contador derivado | `app/core/registro_baixa.py:141` |
| 1464 | O12 | FECHAR | Chaves mortas removidas | `app/relatorios/pdf_espelho.py:256` |
| 1498 | O20 | FECHAR | Contratos originais curados | `app/core/censo_fonte.py:37` |
| 1501 | O23 | FECHAR | Universo e ordem corrigidos | `app/core/intake_conversa.py:116` |
| 1515 | O35 F1 | JA FAZ | Exceções derivadas e teto 20 | `app/core/configuracao_efeito.py:297` |
| 1515 | O35 F2 | JA FAZ | Quatro células existentes | `app/core/contratos_estruturais.py:360` |
| 1515 | O35 F3 | JA FAZ | A12, A6 e A14 curados | `app/core/juizes.py:465` |
| 1515 | O35 F4 | JA FAZ | Zero declarado pela lei | `app/escala/utils.py:2247` |
| 1515 | Saldo turno | FATIA DE DIA-DA-BATIDA-JUIZ-UNICO | Dívida já possui dona | `app/core/contratos_estruturais.py:227` |
| 1540 | O56 | FECHAR | Suíte monta commit correto | `bin/pre-push.sh:41` |
| 1541 | O57 | ESPERA PALAVRA | Pos-push ainda carrega índice | `bin/pos_push.sh:31` |

**Nenhuma obra independente abre.** Os achados remanescentes de instrumento esperam a palavra do Ronald. `app/docs/CORTES.md:5156-5157`.

## 01/01 15:20 · sessao 0517d4c62b03 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar a suíte | onde: app/api/views_core.py:402

Diff idêntico ao anexo, aplicado na cópia, sem commit. Nenhuma discordância com a troca. [nao verificado]

- **D-1.** Constantes com os valores originais em `app/api/views.py:25` e `app/api/views_core.py:16`.
- **D-2.** Chamada idêntica em `app/api/views.py:424` e `app/api/views_core.py:402`.
- **D-3.** Gravação, resposta, hora e ordem preservadas conforme `app/ponto/livro_marcacao.py:25-46`.

**Teto conferido** por `git diff --numstat HEAD~1`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 195 | 200 |
| Testes | 306 | 320 | [nao verificado]

Maior linha adicionada com 190 colunas (`app/ponto/tests/test_livro_da_marcacao.py:109`).

**RED existente:** `app/api/tests/test_contract_paridade_kernels.py:26`. Mutante descrito: restaurar os literais distintos dentro das duas funções, recriando a divergência. Execução pela sessão [nao verificado].

**Quem mais lê:** teste do livro (`app/ponto/tests/test_livro_da_marcacao.py:79-89`) e contagens destinadas ao vigia da manhã (`app/ponto/livro_marcacao.py:53-93`). Ligação ao vigia ainda [nao verificado].

LEI-AKITA: origem=app/api/views_core.py:402, testemunha=o pedido como chegou, RED=app/api/tests/test_contract_paridade_kernels.py:26, quem-mais-le=o vigia da manhã, juizes novos=0, padrao=Immutable event log + compensating event.

## 01/01 15:20 · sessao 9dcfabe47b24 · - · - · origem=Ronald (tmux)

- **V3-RETOMA — FATIA DE O280.** Absorção expressa em `app/docs/CORTES.md:3947`. Fatias 2–7 no ar, exclusivamente diagnósticas (`app/docs/BACKLOG.md:1785`). Fatias 8–10 em construção/guardadas, 11–12 aguardam palavra e troca exige `!` (`CORTES.md:5093-5099`). A HE reversa foi decidida em 31/10 às 15:48, 3 dias e −8,14 h na 09, destinados à Pauta DP (`RELATO-ARQUIVO.md:48142`).
- **E6-POR-DONO — FECHAR.** A medição por dono existe em `app/ponto/management/commands/e6_oraculo.py:395-459`, mas deixou de ser critério em 11/12 (`PROMPTS.md:3766`). A retirada física espera palavra (`CORTES.md:3750`). Consulta diagnóstica `manage.py e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem `--csv`.
- **GATE10 — FATIA DE O280 / ESPERA PALAVRA para 8069.** Col79, 29/09, entrou 254 min depois do marco e saiu um minuto antes. Sistema 0, regra 255 min de desconto (`RELATO-ARQUIVO.md:51444-51456`). V2 mantém o gate (`motor_calculo_v2.py:2547-2572`) e V3 ainda declara T8 indeterminado (`calculador/pontualidade.py:74,149-157`). A 8069 desconta, então menos horas nessa rubrica significam maior pagamento (`RELATO-ARQUIVO.md:51548-51557`). As 4,25h são o achado estrutural confirmado de outubro. Produção atual [nao verificado].
- **O232 — JA FAZ.** Pouso 09/10 e complemento da ata 26/10 (`BACKLOG.md:1387,1919`). Caso 03/10 E18:55 S22 E23 S08:59 em 04/10, turno 784 min, saída sem furo nem órfã, HE conforme decisão do admin (`app/escala/tests/test_saida_valida_cross_meia_noite.py:5-13,72-90`). Rejulgamento de 18 células/13 pessoas em 27/10, zero dinheiro (`BACKLOG.md:1946`). Atualmente `cartorio.py:1393-1396` chama `escala/utils.py:2082-2104,2143-2229`.
- **O49 — JA FAZ pausa fixa; FATIA DE O280 duração residual.** O campo está em `escala/models.py:164`, lido por `motor_calculo_v2.py:2194-2255`. Em 13/08 E06:56 S13:15 S15:57, e 18/08 E06:52 S13:30 S15:50, trabalha 440 min, pausa 90, HE e intra zero (`test_intervalo_pre_assinalado_contrato.py:232-251`). Por duração não marcada, teste vigente caracteriza 07–19, 720 trabalhados e 60 intra, regra 660 e zero (`:293-300`, `LEIS.md:79,82`). B1 no ar em 21/12, 22/12 9 pessoas/56 dias, 2.267→813 min, 2 dias DP, restante do antigo calculador encaminhado à bateria V3 (`BACKLOG.md:2978`).
- **O60 — JA FAZ fontes; FATIA DE O280 saldo da troca.** Motor usa autoridade dos marcos `motor_calculo_v2.py:638-778`, previsto `:1461-1520`, piso `:2166-2192`, falta/abono `:3083-3086`. Col369 23/09 E07:01 S13 S13:59 E14:59, 419 min contra 0. Col840 13–19, 345 contra 720 (`test_e3_completa_o_marco_manda.py:6-16,125-143`). O flag mudou pelo aval de 21/12 (`CORTES.md:368,1104`, `PROMPTS.md:4175`). As pautas 07/08 canceladas e 09 com `!` de critério permanecem registradas (`BACKLOG.md:1561`, `LEIS.md:111`).

**Sondas por competência.** Comparar as duas versões de `DiaPago` por `(colaborador_id,data)` com filtro `ano=a,mes=m,tipo='dia',versao__in=['motor','oraculo']` e campos de horas reais (`app/ponto/models.py:323-348`), contar pares e IDs distintos. Só impacto, pela L-110. Sonda O60: comparar `minutos_previstos` da linha motor com `minutos_previstos_do_dia(d.colaborador,d.data)` (`escala/utils.py:2428-2478`). Sonda O49 duração: cruzar `horas_intra_indenizada__gt=0` com `CelulaDia.trabalha=True`, vínculo gerador com `intervalo_modo='duracao'`, `intervalo_indenizavel=False`, confirmar pelo juiz de turnos ausência de pausa batida. Sonda O232: turno fechado atravessando a meia-noite, última lâmpada apagada em `CelulaDia.ata` no dia do turno e hora da saída na lista `orfas` da célula seguinte (`escala/models.py:2077`, `cartorio.py:770-796`). O comando `diff_calculador --mes M --ano A --dia-e-pares-v3` expõe pela função real as causas da nova pontualidade e da pausa. Para 8069, agrupar causa T8 e confirmar cada caso pela L-084. Evitar `--periodos-do-fechamento` porque chama `lavrar_dias_pagos=True` (`diff_calculador.py:182`, `fechamento.py:755,1600-1616`). Todos os números de dezembro/janeiro dessas sondas [nao medido].

## 01/01 15:19 · sessao 6424a3ec79a2 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: construtor da junção e da receita | onde: CLAUDE.md:29 [nao verificado]

**a) Conferência do aval**

- (1) Verde. O corte autoriza a cura pela classe, a volta conjunta e o novo teto, preservando o motor que paga. As emendas são expressas. `x_1_aval.txt:5-7,11; app/docs/CORTES.md:5005,5095`.
- (2) Verde. Pode abrir descanso e reflexo sobre a árvore aprovada, com teto de 75 linhas de produto, 66 de teste e três voltas. Construção da 11 e da 12 continua fechada. `app/docs/CORTES.md:5005,5097; x_1_aval.txt:8`.
- (3) Verde pelo corte apresentado. Aval anterior do livro e contagem de recusas em produção [nao verificado]. `x_1_aval.txt:9,11`. [nao verificado]
- (4) Verde. A guarda proposta atende literalmente ao selo existente. A exceção para outra volta foi concedida. `bin/tests/test_rm_com_guarda.sh:64-72; app/docs/CORTES.md:5161; x_1_aval.txt:10-11`.

**b) Observação 1 — rito**

- Correto, incluindo os destinos independentes e a liberação dos comboios. Acrescentar a volta intermediária antes do verificador, LEI-AKITA no commit e a suíte verde da árvore que efetivamente pousará. `CLAUDE.md:63-69,150-155,175-178`. [nao verificado]
- A prova do dinheiro abrange 10/2026 a 01/2027, com mesmo banco, mesma hora e comparação campo a campo. Permanece a medida de desempenho. `app/docs/CORTES.md:3933`.
- Se B3 estiver armado, permanece sua porta própria de liberação. `.claude/skills/paradas-e-avais/SKILL.md:19-31`.

**c) Observação 2 — teto**

- **Sim.** As quatro linhas de produto e duas de teste da junção têm texto diferente dos dois pais. Consomem 4/14 e 2/30, deixando 10 e 28. O aval determina contagem desde as guardadas. `x_1_aval.txt:6; x_6_juncao.md:5-17; CLAUDE.md:29-30`. [nao verificado]
- A casa concede expressamente exceções para junção ou deslocamento de linhas quando deseja dispensá-los. `app/docs/CORTES.md:4741,4888,5054`. A regra geral da primeira coluna do `numstat` nesta cópia [nao verificado].

**d) Observação 3 — inventário**

Nas linhas abaixo, P = `app/ponto/calculador/pontualidade.py`, L = `lavratura_dia.py`, S = `ajustes_semanais.py`, N = `noturno.py`, H = `he_diaria.py`, no mesmo diretório. P, L, S e N seguem a numeração do anexo x_7.

Fatia 5:

- P:182, soma das magnitudes. Poeira e excesso de 0,5 s podem derrubar a tolerância. Passar pela conta.
- P:182, máximo por marca. Ambos podem ultrapassar o limite individual. Preservar a comparação individual, pois o aval mantém a distinção entre marca e total diário.
- P:169,195,202, teto. Ambas as sobras positivas aparecem como teto residual. Passar pela conta.
- P:189,196-199, pontas, total e rateio. Ambas podem deixar desconto residual. Limpar o total e preservar a proporção e o teto estrito da L-093. `app/docs/LEIS.md:113`.
- P:203-204, crédito. Ambas podem sobreviver na diferença final depois do abatimento. Conferir a sobra conjunta após o crédito.
- P:173,193, previsto e duração cadastrados. Valores de cadastro em minutos, sem soma flutuante das batidas. Dispensar.
- P:88,103-105,137,143, medidas de uma marca, par ou intervalo. Preservar as fronteiras temporais próprias.

Fatias 7 e 8, lugares próprios para a fila:

- N:85, indenizado diferente de zero. Ambas as sobras podem tornar a dobra mista indeterminada.
- N:35 e H:28, restante da pausa. Ambas podem prolongar o consumo de trechos.
- H:38,45,50,55, cotas. Poeira pode criar cota ou prolongar consumo. 0,5 s também pode provocar incompatibilidade e cota residual.
- H:107,110, previsto cadastral e envelope da grade. Dispensar a limpeza do previsto cadastral.
- H:130, diferença da ponta legal. Poeira abaixo de `1e-7` já some. 0,5 s acende dúvida.
- H:132, total contra tolerância. Ambas podem impedir o retorno sem HE.
- H:134-135, fora, devido e devolução. Ambas podem acender dúvida na intrajornada.
- H:127,129,137,143,145,152, excedente, pendência e degrau. Ambas podem produzir cota, divisão residual ou causa de decisão pendente.
- N:73,107 e H:104,132 acompanham diretamente a tolerância limpa da fatia 5, conforme o aval.
- N:24,111 e H:20,30,47, interseções e instantes. Preservar os limites físicos dos trechos.

Fatia 9:

- S:24, divisor do fator noturno. Dispensar. Precisa conservar a proporção matemática de qualquer trecho mensurado.
- S:61, presença de noturno na semana. Ambas podem acender dúvida PR000573. Passar pela conta do total pertinente.
- S:88-90, excedente. Poeira já some. 0,5 s ainda produz excedente. Passar pela conta.
- S:91,95-99, desconto do já pago e tolerado, consumo dos trechos. Poeira pequena já interrompe o consumo. 0,5 s pode gerar trecho residual. Passar pela conta, testando também a distribuição entre trechos.
- S:102,104, pendente e existência de trechos. Ambas podem acender causas se sobreviverem à alocação. Limpar o total pendente e impedir trechos residuais na origem.

Fatia 10:

- L:21-22, cobertura para atribuição. Ambas representam interseção positiva. Preservar a atribuição física do período.
- L:57,82, previsto e devido igual a zero. Dispensar, por serem valores da régua cadastral.
- L:60-61,84,103, saldo. Poeira já some. 0,5 s pode manter pendência administrativa ou descoberto indeterminado. Passar pela conta na origem.
- L:73, trabalho diferente de zero. Ambas podem gerar conflito e apagar falta decidida. Passar pela conta preservando `None`.
- L:87-89, disponível e abono. Poeira com crédito ainda escapa. 0,5 s pode publicar abono residual. Passar pela conta, inclusive na guarda de crédito zero.
- L:90-91, trabalho e extra. Poeira da extra já some. 0,5 s ainda pode aparecer como extra. Passar pela conta.
- L:94,97, sinal do resíduo e limite do tolerado. Ambas podem trocar o ramo. Passar pela conta na comparação do resíduo.
- L:94, pontas iguais a zero. Com `p.tolerada` verdadeira, já chegam zeradas pela P:183-189. Dispensar nova limpeza.
- L:98,107, tolerado. Poeira já some. 0,5 s pode publicar tolerado e sua causa. Passar pela conta.
- L:99-106, resto, descoberto e furo. Ambas já são protegidas pelo corte de um segundo. Substituir pela conta única.
- L:106,112, previsto e falta. Valores cadastrais e administrativos. Dispensar.
- `app/ponto/calculador/dia_e_pares.py:107-131` compara datas, instantes e classificações. `app/escala/services/escala_certa.py:32-51` e `app/ponto/services/esmeril_espelho.py:81-90` comparam cadastro e contagens inteiras.
- `app/ponto/calculador/cadastro.py:74-81` usa previsto cadastral em minutos. As versões alteradas pela 10 de `cadastro.py` e `escala_certa.py` [nao verificado].

**e) Observação 4 — menor encaminhamento**

Conta em P, com três linhas de produto. O arredondamento abaixo atua exclusivamente na comparação, preservando a diferença devolvida, como no critério de L:101.

```python
def sobra(total, limite=0):
    diferenca = total - limite
    return 0 if round(abs(diferenca)*60, 9) < 1 else diferenca
```

- P:182, aplicar à soma diária. P:169,195,202, aplicar ao teto. P:196-199, limpar o total preservando o rateio. P:203-204, limpar o saldo após crédito.
- S:7, importar. S:61, aplicar ao noturno pertinente. S:88, limpar excedente. S:95, limpar a sobra da alocação. S:102, limpar a condição de pendência. Retirar o corte antigo de S:14-15,89-90.
- L:8, importar. L:60-61, limpar saldo. L:73, limpar comparação do trabalho. L:88, limpar disponível. L:89, limpar condição do crédito. L:90-91, limpar trabalho e extra.
- L:94,97, comparar resíduo limpo. L:98, limpar tolerado na publicação. L:99-102, limpar resto calculado com a diferença original, evitando apagar duas frações antes da soma final.
- **Não cabe em 14.** Mesmo o subconjunto formado pela função (3), importações (2), tolerância (1), excedente e consumo semanal (2), saldo, disponível, extra, tolerado e resto (5) exige 13 linhas além das quatro da junção, totalizando pelo menos 17 nessa proposta. O mínimo de uma implementação alternativa [nao verificado]. Se não couber, guardar com AVISO conforme `x_1_aval.txt:7`.

**f) Observação 5 — turno aberto**

**Sim, pelo caminho da carga.** Às 05:30 a saída das 06:00 fica excluída, inclusive da última batida conhecida. `app/ponto/turnos.py:3154-3156; app/ponto/calculador/dia_e_pares.py:82-91`.

O turno aberto produz rubricas noturnas indeterminadas, que a semana exclui do subtotal conhecido. `noturno.py:51-72; ajustes_semanais.py:66-83`. A execução do teste específico [nao verificado]. [nao verificado]

Vale o corte temporal da 10, preservado na junção e coerente com o último aval. O teste que exigia marcas posteriores a `agora` precisa acompanhar essa decisão. `x_6_juncao.md:19; x_1_aval.txt:5`. [nao verificado]

## 01/01 15:18 · sessao 8cc4cf531d5b · - · - · origem=Ronald (tmux)

- **COL309-09 — LISTA AO DP/admin.** Espera quatro decisões lavradas. Em 30/10 às 14h, o cálculo mudaria 181,93→178,06 horas trabalhadas, DSR perdido 0→5 e saldo 0→−29,57, com zero linhas no TXT. Há guarda específica da competência 09. Estado das decisões hoje [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48814`, `app/docs/PROMPTS.md:1679`, `app/ponto/services/fechamento.py:40`.
- **O210 — FECHAR entrada independente.** Absorvida pelo FOLHA-ESTRATIFICA em 18/12. Os registros de col417/931 divergiam em ambas as árvores em 27/10 às 17h. A competência 10 ficou expressamente fora da regravação de dezembro, paga manualmente. A saída é estratificação e lista ao DP conforme causa, sem construção própria. `app/docs/BACKLOG.md:1683`, `app/docs/RELATO-ARQUIVO.md:49391`, `app/docs/CORTES.md:1045`, `app/docs/CORTES.md:1528`.
- **O239 — FECHAR diagnóstico; LISTA AO DP se houver diferença.** Duas escritas históricas comprovadas, origem desconhecida. A guarda atual protege a 09. L-113 prevalece fora da guarda. Qualquer intervenção na 09 exige `!`. `app/docs/BACKLOG.md:1397`, `app/docs/LEIS.md:161`, `app/ponto/services/fechamento.py:1956`.
- **O39 (1) — ESPERA PALAVRA.** Botão e trilha básica existem, sem motivo obrigatório ou fotografias antes/depois. O corte de 27/12 os deixou expressamente registrados. Autoriza completar a porta de reabertura com motivo e trilha antes/depois? `app/templates/folha/_gestao_pessoa.html:59`, `app/ponto/views.py:1483`, `app/docs/CORTES.md:3084`, `app/docs/BACKLOG.md:1504`.
- **O39 (2) — JA FAZ aviso; LISTA AO DP.** K6 recusa antes do carimbo, apresenta motivo no cartão e preserva pergunta para DP. Reabrir uma linha não derruba guarda de competência, holerite ou tranca. `app/chamados/services/validacao.py:821`, `app/chamados/services/materializacao.py:915`, `app/templates/chamados/partials/_pergunta_card.html:49`, `app/ponto/services/fechamento.py:2080`.
- **O58 registro — JA FAZ. Hash — ESPERA PALAVRA após parecer jurídico.** Avulso, lote e rescisão gravam registro com período, autor e PDF recuperável; hash deliberadamente nulo. Histórico de 26/09: 1.709/1.720 PDFs sem hash. `app/relatorios/services.py:101`, `app/relatorios/views.py:1160`, `app/folha/views_rescisao.py:366`, `app/docs/PROMPTS.md:152`.

Sondas e referências completas encaminhadas ao agente principal.

## 01/01 15:18 · sessao 0795ac2177b9 · - · - · origem=Ronald (tmux)

- **1245 (i)** — LISTA AO DP. Em 17/12, a classe residual de folgas contabilizava 8 faltas em 4 pessoas. O emissor ainda consulta somente a faixa feriado. `app/docs/BACKLOG.md:1237`, `app/ponto/management/commands/detectar_ausencias.py:623-625`.
- **1245 (ii)** — JA FAZ quanto aos eventos e ao rebaixamento. Cron vigia desde 04/11, inclusive regeneração de frota, município, vínculo e reversão. O resíduo de 17/12 permanece sem classificação causal individual [nao verificado]. `app/ponto/portas/celula.py:628-660`, `app/config/crons.py:2234-2236`, `app/docs/BACKLOG.md:1245`.
- **1404 A/B** — JA FAZ. A releitura após emissão e o descarte contado da sobra continuam presentes. O teste de 23/09, julgado em 07/10 às 18:45, exige `cobrado` e descarte, respectivamente. `app/ponto/services/cartorio.py:1167-1171,1190-1232,1265-1270`, `app/ponto/tests/test_bateria_lavratura.py:1181-1211,1251-1278`.
- **1544** — FECHAR entrada sem prova de dano. Há 61 sítios históricos e nenhum censo de pessoas/dias [nao verificado]. O gatilho RAZAO-DA-SOBRA já pousou em 03/12. Juiz K6 cruza `app/core/juizes.py:346-354`. `app/docs/RELATO.md:18197,18966`, `app/docs/CORTES.md:1020`.
- **1157** — FECHAR como aviso já contado. O código ainda registra uma divergência prevista como ERROR, mas prevalece o marco cobrado. Em 17/11, 729 mensagens, 125 perguntas e zero HTTP 500. Classe duplicada fechada em 01/01. `app/chamados/services/materializacao.py:597-605`, `app/core/observ.py:73-83`, `app/docs/BACKLOG.md:1157,1029,1684,3437`.

Sondas, referências detalhadas e limitações encaminhadas ao agente principal. Uma leitura do cartório excedeu a janela pedida (169 linhas). Nenhum arquivo foi alterado.

## 01/01 15:18 · sessao c94f06cab251 · - · - · origem=Ronald (tmux)

- **O122:** JA FAZ. Barra, wizard, filtros, gaveta e PDF implementados. Etapas 3 e 4 no ar em 31/12, com 426 escalas, 204 utilizadas e 577 pessoas. Falta clique final. `app/escala/views.py:475-520`, `app/docs/BACKLOG.md:3040`.
- **O112:** JA FAZ. Atualiza os derivados após push. A vulnerabilidade do índice permanece, pertencente à O57. `bin/push.sh:8`, `bin/pos_push.sh:19-31`.
- **O107:** JA FAZ. Deriva horário e recusa saturação ou medida ausente. Saturação recente pertence à CRON-NAO-CABE-SOMBRA-155-MIN. `app/config/crons.py:276-313`, `app/docs/BACKLOG.md:894`.
- **O4:** itens 1, 5 e 6 implementados. Item 2 observa legado, mas publicação do contador no placar não localizada. Item 3 diverge do limite original de 30%, usando 40% e piso de 15 aparelhos. Item 4 tem replay, com janela de horário retirada em 06/12 e smoke específico registrado. `app/core/tests/test_acesso_nunca_em_lote.py:116-124`, `app/api/credencial.py:157-168`, `bin/vigia_logins.sh:28-60`, `bin/deploy.sh:127-130`, `app/api/tests/test_regressao_p0_relogio.py:51-95`, `app/ponto/services/deslogados.py:118-197`.

Consultas de população, medidas históricas e ressalvas enviadas ao agente principal. Impacto atual em produção [nao verificado].

## 01/01 15:17 · sessao 7254e16f9213 · - · - · origem=Ronald (tmux)

- **1048 — JA FAZ.** Predicado e leitores conferidos em `app/chamados/services/raiox.py:191–227`, `fio.py:714–717`. Autoridade distinta da porta do dia em `app/chamados/juizes.py:1940–1987`.
- **1120 — FECHAR.** Falta guarda de prefixo, porém as rotas atuais coincidem. Dano atual [nao verificado]. `app/core/tests/test_rota_pede_sessao.py:150–163,307–316`.
- **1210 — ESPERA PALAVRA.** B3 ainda limita a leitura à sessão atual. Recibo permanente protege outro portão. Caso medido em 14/12, `app/docs/RELATO.md:1299`. Código `bin/disjuntor.py:1450–1468,2493–2516`. Moratória `app/docs/CORTES.md:5157`.
- **1350 — ESPERA PALAVRA.** Glossário incompleto e card independente. Corte exige completar o arquivo existente na ordem original. `app/docs/CORTES.md:797`, `mensageria/nucleo/repertorio.py:106–108`.
- **1391 — FECHAR.** Ronald redefiniu expressamente o PRONTO, atingido em 10/10. `app/docs/RELATO-ARQUIVO.md:39789–39815`.
- **1407 — FECHAR.** Dieta realizada em 07/10, redução de 275.549 bytes e 62 selos verdes. `app/docs/BACKLOG.md:1407`, `app/docs/LEIS.md:33–40,137`.

Nenhuma dessas seis linhas recebeu a marca de destino ESMERIL. `app/docs/BACKLOG.md:1048,1120,1210,1350,1391,1407`. Cobertura adicional da obra [nao verificado].

## 01/01 15:17 · sessao 3185bb08977b · - · - · origem=Ronald (tmux)

- **O11 (1463) — JA FAZ.** Contadores derivados e tetos substituíram o ajuste manual. Cinco de oito fatias falharam em 24/09, 21:5x. Cruzamento com PIRAMIDE em `core/juizes.py`. `app/core/registro_baixa.py:141-161`, `app/ponto/tests/test_contract_juiz_feriado.py:96-110`. 
- **O12 (1464) — JA FAZ.** PDF lê feriado do espelho e mostra estrela. Folga trabalhada vem do fechamento, com leitor na tela. As chaves mortas desapareceram. Em 24/09, 19 de 196 turnos mudariam de classificação. `app/relatorios/pdf_espelho.py:256-259,455-459,575-576`, `app/relatorios/cartao_pela_celula.py:113`, `app/templates/ponto/espelho.html:51`.
- **O20 (1498) — JA FAZ.** Os dois contratos originais usam o filtro compartilhado. Ainda existem exceções declaradas de varreduras mistas. Dois falsos vermelhos em 24/09. `app/core/censo_fonte.py:37-67,110-148`, `app/core/tests/test_o20_contrato_julga_codigo.py:122-161,179-208`.
- **O23 (1501) — JA FAZ.** Filtros por usuário e ação, ordenação por instante e PK. O teste de outubro demonstrou que a causa real do flake era empate de instante. Histórico 24/09, 1,0 versus 1,5 turnos. Cruzamento com HAIKU em `app/core/intake_conversa.py:90-139`, `app/core/tests/test_haiku_contador_ordem.py:1-47`.

Impacto atual em produção [nao verificado]. As sondas de leitura e referências foram entregues ao coordenador. Nenhuma dessas quatro linhas exige construção ou nova autorização.

## 01/01 15:16 · sessao f4afe14ef037 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão roda o selo e confere o teto de colunas | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:71

Apliquei exatamente o anexo, sem divergências e sem commit. [nao verificado]

- **D-1.** Marca no painel, em `app/templates/colaboradores/partials/painel_colaborador.html:2`.
- **D-2.** Seleção pelas duas marcas, em `app/templates/core/_drawer_generico.html:39`.
- **D-3.** Título da ausência condicionado à marca, na linha 41. Título Colaborador definido pela URL na linha 21.

**Teto** (`git diff --numstat HEAD~1`)

| Categoria | Entradas | Limite |
|---|---:|---:|
| Produto | 120 | 120 |
| Testes | 130 | 130 | [nao verificado]

A troca tem máximo de 124 colunas. A peça inteira contém 19 linhas acima de 200 colunas, já presentes na BASE. A maior tem 239, em `app/colaboradores/tests/test_gaveta_da_ficha.py:71`.

**Leitores da marca**

- Moldura — `app/static/css/hasner-ponto.css:413`.
- Devolução do foco — `app/templates/core/_drawer_generico.html:107`.
- Teste da ficha — `app/colaboradores/tests/test_gaveta_da_ficha.py:23`.
- Teste da ausência — `app/ponto/tests/test_smoke_gaveta_ausencia.py:22`.

**RED e mutante:** restaurar `corpo.firstElementChild` na linha 39 deve provocar a reprovação do selo em `app/core/tests/test_selo_js_por_posicao.py:21`.

Execução dos testes pela sessão pendente [nao verificado]. Nenhum teste novo. [nao verificado]

## 01/01 15:15 · sessao 5fe32ed7f9dd · DESCARTADAS-SEM-LEITOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar o contrato A16 | onde: app/chamados/services/vigia_fio.py:867

**Troca aplicada, idêntica ao anexo.** Nenhuma divergência. [nao verificado]

- D-1. Import movido para a primeira linha da função. `app/chamados/services/vigia_fio.py:867`.
- D-2. Contagem preservada integralmente. `app/chamados/services/vigia_fio.py:868-871`.

**Teto conferido** pelo `git diff --numstat HEAD~1`

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 15 | 15 |
| Testes | 25 | 25 | [nao verificado]

Maior linha adicionada com 193 colunas. Diff sem commit. [nao verificado]

**Leitores**

- Contrato de direção — `app/core/tests/test_contract_direcao_a16.py:112`.
- Vigia — `app/chamados/management/commands/vigiar_fio_morto.py:208`.
- Carimbo — `bin/fio_estado.py:125`.
- Teste existente do atraso de 72 horas — `app/chamados/tests/test_batida_atrasada_no_vigia.py:18`.

**RED:** o mutante recoloca o import no topo, violando o contrato A16. Nenhum teste novo. Resultado da suíte [nao verificado]. [nao verificado]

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

_2972 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
