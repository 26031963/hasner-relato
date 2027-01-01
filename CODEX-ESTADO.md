# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 19:31** · publicado em **01/01/2027 19:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 01/01 19:04 · sessao ee94f1ca1074 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | entram 3 | proximo: medir e fechar o contrato | onde: app/templates/core/_drawer_generico.html:110

Três entradas propostas, itens 2, 4 e 5. A construção depende da medição da sessão. A regra dos 10 colaboradores continua valendo (CLAUDE.md:255-285). Os tetos abaixo são propostas.

**1. Ciência de HE — número de pessoas errado**

- Existe. A pessoa A tem 2 dias pendentes e B tem todos decididos. O botão anuncia 2 dias de 2 colaboradores, embora o ato alcance somente A (app/ponto/services/gestao_he.py:400-404,461-463).
- Autoridade: `itens_sem_decisao`, que consome os dias julgados por `enriquecer`. Botão e confirmação leem o total de pessoas listadas (app/templates/ponto/gestao_he.html:83,347).
- Há outro cuidado: praça, posto, estado e dono recortam a tela, enquanto o POST global leva empresa, competência e busca (app/ponto/views.py:602-604,967-968). A conta certa precisa corresponder ao ato.
- Impacto atual [nao verificado]. Consulta, para cada `empresas_visiveis()` e competência atual e anterior (`ponto/janelas.py:72-85`):
  - `r,_ = he_pendente_lavrado.ler(e,mes,ano)`
  - `v = gestao_he.enriquecer(r,limite=e.limite_decisao_he_min or 0)`
  - `itens = gestao_he.itens_sem_decisao(e,mes,ano,limite=e.limite_decisao_he_min or 0,so_acima=False)`
  - Comparar `v['totais']['colabs']` com `len({i.split(':')[0] for i in itens})`. Contar dias e somar os minutos dos itens. Repetir com os filtros da tela e a busca do POST (app/ponto/services/gestao_he.py:440-463).
- Vizinhos: cabeçalho da lista, PDF e selos cobram o total de pessoas listadas. Preservar esse campo (app/templates/ponto/gestao_he.html:57; app/ponto/views.py:863; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:245,288).
- Entrada (1–6): ato correto no exemplo, testemunha errada, impacto pendente, aviso insuficiente, dependência viva [nao verificado], teto separado de 20 produto/45 teste, uma volta. **Espera medição e peça própria**, pelo caminho `app/ponto/` (CLAUDE.md:163-178,255-285). [nao verificado]

**2. Chip da falta — cor errada**

- Existe. Uma falta aprovada que desconta 720 minutos pode ganhar ícone laranja `#c2410c` e borda `#fdba74`. O juiz entrega `#dc2626`, vermelho (app/templates/colaboradores/partials/_calendario_grade.html:110; app/ponto/services/dia_decidido.py:46-49).
- Autoridade: `dia_decidido.do_dia`. O calendário já entrega `cor_dia`, mas o chip escolhe sua própria cor pelo booleano `ausencia.falta` (app/colaboradores/services/calendario.py:939,982-1002).
- Alcança três apresentações: perfil, Espelho da ficha e diagnóstico em fita (app/templates/colaboradores/detalhe.html:185; partials/painel_colaborador.html:177; partials/_drawer_diagnostico.html:37).
- Pessoas e dias atuais [nao verificado]. Consulta sobre todos os `Colaborador`, incluindo desligados com histórico, nas duas competências da empresa:
  - `ctx = contexto_calendario(c,{'modo':'competencia','mes':mes,'ano':ano})`
  - Contar pessoas e dias com `d['ausencia'] and d['ausencia']['falta'] and d['veredito_dia']==DESCONTADO` em `ctx['dias']` (app/colaboradores/services/calendario.py:404-424,939-1002).
- Vizinhos: o aplicativo já recebe `cor_dia`; o PDF lê a palavra. Existe HTML antigo congelado em teste, inclusive com laranja (app/api/views.py:1544; app/relatorios/pdf_espelho.py:640-643; app/colaboradores/tests/test_calendario_na_gaveta.py:18,45-58).
- Entrada (1–6): juiz já certo, tela erra, impacto pendente, lista insuficiente, juiz vivo concorrente [nao verificado], teto comum abaixo. **Entra condicionada à medida** (CLAUDE.md:255-285).

**3. Apóstrofo — confirmação perdida**

- Existe em cinco pontos. Um nome fictício como D'Ávila interrompe a string JavaScript da confirmação. O envio pode prosseguir sem diálogo; deveria mostrar o nome inteiro e aguardar o Sim (app/templates/colaboradores/editar.html:234,256,263,288; partials/painel_colaborador.html:25).
- Autoridade: nome do cadastro e situação julgada por `esta_desligado`. A função de confirmação já existe (app/colaboradores/services/desligamento.py:29-49; app/templates/core/_dialogo.html:237-255).
- Dado fornecido: 1 ativo com apóstrofo e 0 entre 453 desligados. Outras situações e uso efetivo dos botões [nao verificado]. Três confirmações de edição alcançam o ativo, conforme a permissão (app/templates/colaboradores/editar.html:230-268).
- Consulta: `q=Colaborador.objects.filter(nome__contains="'")`. Contar `q.filter(esta_desligado(filtro=True))` e agrupar `q.exclude(esta_desligado(filtro=True))` por situação (app/colaboradores/services/desligamento.py:29-49).
- Vizinhos: o selo da ficha confere a presença de `hxConfirmSubmit`, sem conferir o diálogo desse nome (app/colaboradores/tests/test_gaveta_da_ficha.py:51). Outros consumidores do texto exato [nao verificado].
- Entrada (1–6): defeito do sistema, 1 ativo conhecido, registrar no DP sem alterar a grafia legítima, dependência viva [nao verificado], eventual teto de 5 produto/35 teste, uma volta. **Vai à lista pela medida disponível**. Cura futura: `escapejs` nos cinco pontos (CLAUDE.md:267-285). [nao verificado]

**4. Foco perdido ao abrir pela célula comum de Postos**

- Existe. Clicar na cidade, abrir a ficha de alguém da equipe e fechar com Esc pode devolver o foco ao corpo da página. Deveria devolvê-lo ao botão do nome do posto (app/templates/colaboradores/partials/_postos_tabela.html:14-23; painel_posto.html:61).
- A origem é `document.activeElement`. A linha clicada não recebe foco antes da abertura (app/templates/core/_drawer_generico.html:18,107-113; app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32).
- Uma tela. Quantidade de pessoas e operadores [nao verificado]. Consulta: contar postos e pessoas retornadas por `gaveta_posto.equipe_com_escala(p)` para cada `Posto.objects.all()`. Contar contas autorizadas com `tem_acao(u,'ver_postos')` e `tem_acao(u,'ver_cadastro')` (app/colaboradores/views.py:713-729,883-913).
- Vizinhos: o teste atual abre pelo botão do nome. O script também serve Gestão de campo e a gaveta é comum às duas cascas (app/colaboradores/tests/test_gaveta_da_ficha.py:83-87; app/templates/core/painel_campo.html:23; app/templates/base.html:406; base_app.html:154).
- Entrada (1–6): defeito, alcance pendente, aviso insuficiente, nenhum juiz envolvido, teto comum. **Entra condicionada à medida** (CLAUDE.md:255-285).

**5. Foco perdido após regravar o posto — x_1 F7 e x_2 fila 7**

- Existe, com outro passo de origem. Mesmo abrindo pelo botão correto, gravar uma alteração, abrir a ficha e aguardar a atualização da tabela pode destruir aquele botão. Ao fechar, sua referência está desconectada (app/templates/colaboradores/partials/_gaveta_posto_script.html:153-174,251-279).
- A origem certa continua sendo o botão do mesmo posto. `refazerTabela` substitui o conteúdo de todas as células, inclusive a que contém esse botão (app/templates/colaboradores/partials/_gaveta_posto_script.html:260-265).
- Uma tela. Pessoas atingidas [nao verificado]. Repetir a consulta do item 4, entre operadores que também possuem `editar_postos` ou `editar_gestao_de_campo` (app/colaboradores/views.py:724-729).
- Vizinhos: o teste de foco atual cobre o caminho sem regravação (app/colaboradores/tests/test_gaveta_da_ficha.py:83-87). A guarda compartilhada também serve Ausências (app/templates/core/_drawer_generico.html:107-113).
- Entrada (1–6): defeito de retorno ao teclado, alcance pendente, aviso insuficiente, nenhum juiz envolvido, teto comum. **Entra junto com o 4, condicionado à medida** (CLAUDE.md:255-285).

**CONTRATO proposto — uma peça, itens 2, 4 e 5**

| Arquivo | Troca | Caso vermelho e defeito a plantar |
|---|---|---|
| app/templates/colaboradores/partials/_calendario_grade.html:110 | Ler `dia.cor_dia` no chip da falta descontada. | Falta descontada vermelha nas três apresentações. Replantar o laranja. |
| app/templates/colaboradores/partials/_gaveta_posto_script.html:26 | Focalizar o botão do nome antes de abrir pela célula comum. | Clicar pela cidade, abrir ficha, fechar e conferir foco. Retirar a chamada de foco. |
| app/templates/colaboradores/partials/_gaveta_posto_script.html:260 | Preservar o botão de origem durante a atualização das células. | Regravar, abrir ficha, aguardar atualização e fechar. Replantar a substituição do botão. |

Testes: `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py` e `test_gaveta_da_ficha.py`. Conferir nome real do posto, X, fundo, Esc e próximo Tab, nas duas cascas. Usar os casos existentes como base (test_gaveta_da_ficha.py:83-87,120; .claude/skills/front-ui/SKILL.md:16-17).

Teto proposto **25 linhas de produto, 100 de teste, uma volta**. RED, mutantes, verificador e suíte antes do pouso (CLAUDE.md:177-178,278-285). Execução [nao verificado]. [nao verificado]

**Separado — HE:** `app/ponto/services/gestao_he.py:395-406` e `app/templates/ponto/gestao_he.html:83,347`. Entregar a conta do gesto, incluindo os filtros efetivamente recebidos pelo POST, preservando os totais da listagem. Plantar novamente a contagem de todas as pessoas. Mão única, com opus final (CLAUDE.md:163-178).

PERGUNTAS DE LEI: 0

_3127 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
