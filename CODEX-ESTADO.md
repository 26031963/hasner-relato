# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 15:41** · publicado em **01/01/2027 15:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 15:41 · sessao 9d6810c0d0e6 · ENTRADA-LOTE37-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/services/cartorio.py:1654

**ENTRADA-LOTE37-0101 — 01/01/2027**

O194 ainda apresenta defeito de código. A O280 absorve parte das dívidas de cálculo e a DIA está congelada desde 29/12, esperando palavra do Ronald. Nenhum item reúne condições para abrir obra independente. `app/docs/BACKLOG.md:1785,1951`; `app/docs/CORTES.md:3691-3701,3750`.

O arquivo físico `x_1_linhas.md` e os metadados Git estão indisponíveis. Usei a raspagem fornecida e os arquivos da cópia. Hash efetivo e incidência atual em produção [nao verificado].

**Régua comum das sondas, todas somente leitura**

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, percorrer `universo_da_competencia(m,a)`. Para cada colaborador `c`, usar `i,f=janela_fechamento(m,a,c.empresa)`. Separar as empresas por `marcos_da_competencia(c.empresa_id,m,a)`, identificando exportação, tranca e pagamento. `app/ponto/services/fechamento.py:511-573,1910-1940`; `app/ponto/janelas.py:66`.
- `C={x.data:x for x in CelulaDia.objects.filter(colaborador=c,data__range=(i,f))}`. `L={x.data:x for x in DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor')}`. Campos conferidos em `app/escala/models.py:1978-2000,2069-2077`; `app/ponto/models.py:320-357`.
- `T=turnos_do_colab(c,i,f,ate=agora)`. `R=autoridade_do_periodo(c,i,f,competencia=(a,m)).resultado`. `P=R.periodos+R.periodos_ft`. `D(p)=R.dia_da_jornada.get(id(p))`. `app/ponto/turnos.py:1993`; `app/ponto/services/espelho.py:1057,1258`; `app/ponto/motor_calculo_v2.py:306-325`.
- Cada predicado abaixo produz um conjunto `S={(c.pk,d)}` restrito à janela e aos dias até hoje. Contagem de pessoas `len({pk for pk,d in S})`, contagem de dias-pessoa `len(S)`. Dia indeterminado fica em contador próprio. L-003, L-025, L-026, `app/docs/LEIS.md:61,76-77`.
- Valores atuais dessas sondas nas duas competências [nao medido]. Os exemplos históricos abaixo vêm da raspagem, dos registros ou dos selos identificados.

**Leitura dos itens**

- **O62 — 1563.** Curada em 23/11. RED de 30/08, 10:01–18:19, cadastro de 70 min sem marcos, antes 0, correto 70. Col87 tinha 17/20 dias em 26/09. Sonda: para `x` em `C.values()` com DNA `intervalo_livre=True`, comparar `periodos_do_dia(x,x.escala_geradora.tipo_escala)['intervalo']['minutos']` com `intervalo_cadastrado(x.escala_geradora.tipo_escala,dia=x.data)[0]`, excluindo fonte `batido`. Resíduo do DNA sem modo no v3 pertence à O280. Teto próprio 0. `app/ponto/juiz_batida.py:408-426`; `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:59-89`; `app/docs/BACKLOG.md:3597`.
- **O63(a,b) — 1564.** Curadas. Em 26/09, 8 pessoas, até 134,71 h, col203 84,65→0 h. O ensaio ainda tem tmpfs, porém a decisão financeira hoje pergunta pela escala e pelas assinaturas da competência. Sonda para ambos: `S={(x.colaborador_id,x.data) for x in L.values() if x.horas_folga_trabalhada>0 and not escala_certa_no_dia(x.colaborador_id,x.data,cache)}`. Mede o dano financeiro, não a antiga falha de infraestrutura. Horários individuais [nao verificado]. O280 cruza `calculador/regras.py`, teto 0. `bin/simular_folha.sh:54`; `app/escala/services/escala_certa.py:20-49`; `app/ponto/services/fechamento.py:1240-1266`.
- **O65 — 1566.** Fechada. Col736, 11/09, 08:47–16:23, antes dois abertos, correto turno fechado de 420 min. Sonda: dias com `periodos_do_dia` apresentando entrada, saída e algum `papeis[*]['tipo_divergente']`, mas `T` apresenta somente turnos abertos nesse dia. Conferir recusa da ata. Saldo geral da L-087 pertence à DIA/O280. Teto 0. `app/ponto/turnos.py:1356-1362,2039-2040`; `app/docs/LEIS.md:184`.
- **O69 — 1575.** Dinheiro e espelho curados. Col277 257h04→149h45, aplicação registrada de 654,74 h em setembro. Sonda: comparar `C[d].escala_geradora_id` com `escala_vigente(c,d).pk` nos dias com célula geradora. Conferir períodos pagos pela data `D(p)`. Horários dos nove casos [nao verificado]. O280 recebe cadastro por dia. Teto 0. `app/escala/alimentacao.py:248-308`; `app/ponto/services/fechamento.py:233-335`; `app/ponto/services/espelho.py:284`; `app/relatorios/pdf_espelho.py:249`.
- **O69 A1.** Crédito duplicado entre fatias. Em 17/12, zero casos nas 303 sobreposições com célula. Sonda: agrupar períodos fechados de `P` por `(D(p),p.entrada,p.saida)` e selecionar contagem maior que 1, verificando vigências sobrepostas com `vinculo_cobre_a_data`. Corte registra sem construtor até caso medido. Teto 0. `app/docs/CORTES.md:1037`; `app/ponto/services/fechamento.py:167-185`; `app/escala/alimentacao.py:221-247`.
- **O71(a,c) — 1577.** Contador e DIFF já existem. Setembro mediu 158 dias/56 pessoas, dois ingressos no TXT, nenhuma saída. O ensaio integral usa escrita revertida. Consulta parcial permitida: `julgar_colab(c,list(C.values()),hoje=hoje,agora=agora,apply_=False,emissor=Command(),out=contadores(),forcar=True)` capturando em memória o retorno de `veredito_que_a_lavra_escreve` e contando quando retorna veredito diferente de `x.veredito`. Para export, comparar a foto de `classificar_export(c.empresa,m,a)`. DIFF integral dos dois estados em produção somente leitura [nao verificado]. `app/docs/TICKETS.md:599`; `app/ponto/management/commands/celula_veredito_velho.py:41-69,157-194`; `app/ponto/services/cartorio.py:1513-1540,1808-1815`.
- **O71(b,d).** A condição original de aplicação parou: −6,33 h fora dos alvos. A 09 está guardada e o comando atual recusa aplicá-la. Dia e horário dos deltas [nao verificado]. Saída pela pauta DP e eventual ato excepcional com `!`. Cruzamento cartório/export/DIA. Teto 0 até decisão. Ronald autoriza excepcionalmente rejulgar a 09, com DIFF e trilha? `app/docs/PENDENTES_RONALD.json:445-453`; `app/ponto/management/commands/celula_veredito_velho.py:63-69`; `CLAUDE.md:191-195`.
- **O72 — 1578.** Curada. Col704, marco 23:00, saída 00:10, antes 1.370 min de antecipação, correto zero de antecipação e saída 70 min depois do marco. Data exata [nao verificado]. Sonda: períodos fechados com `hi,hf,*_=escala_vigente(c,D(p)).marcos_do_dia(D(p))`, `not turno_cruza_meia_noite(hi,hf)`, `localizar(p.saida).date()>D(p)` e `p.minutos_saida_antecipada>0`. Teto 0, família absorvida pela O280. `app/ponto/motor_calculo_v2.py:2614-2639`.
- **O73 — 1579.** Curada no v2 e contemplada na fatia 5 da O280, no ar em 31/12. RED 01/09: 15:56–17:24, 18:27–23:55, antes 147 min de atraso e 396 de antecipação indevidos nas pontas internas, correto zero nessas pontas. Em setembro 3/9 pessoas afetadas, 44,42/0,98/0,19 h, dano gravado zero. Sonda: agrupar `P` por `D(p)` em dias com `hii=hfi=None`, dois ou mais blocos ordenados; contar atraso nos blocos posteriores ao primeiro ou antecipação nos anteriores ao último. R1 do intervalo também registrava 126 dias/500,7 h em outubro, baldes P e A com curas próprias. Teto 0. `app/ponto/motor_calculo_v2.py:3154-3183`; `app/ponto/calculador/pontualidade.py:47-50`; `app/docs/BACKLOG.md:1579,1785`.
- **O76 — 1582.** Curada na origem histórica. Col382, plantão de 20/09 às 23:50, entrou 21/09 às 00:00, antes falta e DSR perdido, correto dia 20 com 389 min. Sonda: `t` fechado de `T` com `data_local(t.entrada.timestamp)>t.data_turno`; erro quando período correspondente em `P` tem `D(p)!=t.data_turno`. Contar falta de período separadamente. Migração integral do motor é O280. Teto 0. `app/ponto/motor_calculo_v2.py:2772-2774,2835`; `app/docs/RELATO-ARQUIVO.md:6997`; `app/docs/CORTES.md:3750`.
- **O77 — 1583.** Selo existe. RED 10/09, 14:53–22:59 contra horário distante, correto zero de desconto e acusação CXR. Controle de 12:10 contra 08:00, com pausa declarada, cobra 250 min. Medida histórica L-084: 46 pessoas/110 dias. Sonda: selecionar registros de `R.dias_cadastro_x_realidade` com ambos `abs(delta_entrada_min)>180` e `abs(delta_saida_min)>180`, conferir atraso/antecipação positiva no par correspondente em `P`. Teto 0, O280 pontualidade. `app/ponto/tests/test_s5b_regra_pontualidade.py:74-136`; `app/docs/LEIS.md:118`.
- **O78 — 1584.** Selo existe, mas a formulação original da regra foi alterada. Col491, 07/09 22:50–06:50 e 08/09 22:51–06:50, 7,01 e 6,98 h de dobra são cabíveis quando o ciclo prevê dobra. Sonda: `cadastro_dos_dias([c],i,f)`, cruzar feriado e `cct.feriado_em_dobra=False` com `p.minutos_extra_100_feriado>0` em `D(p)`. Controle de dobra positiva quando devida. Teto 0, O280 HE. `app/ponto/calculador/regras.py:333-383`; `app/docs/LEIS.md:120`; `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:47-94`.
- **O87 — 1588.** Guarda já existe. Col206, turno 07:30–11:00, pausa 12:00–13:00, antes par impossível 14:00→10:58 e 64,55 h afetadas. Hoje cadastro recusa. Em 27/09 eram 7/338 templates, dez vínculos, um ativo. Sonda de passivo: para cada `x` de `C`, ler `x.dna['marcos']`, converter horas em minutos relativos a `hi` módulo 1440 e selecionar `not 0<rel(hii)<rel(hfi)<=(rel(hf) or 1440)`. Conferir template atual com `_validar_intervalo_dentro_do_turno()`. Validação teto 0, correção dos dados exige `!`. `app/escala/models.py:684-728`; `app/docs/LEIS.md:67`.
- **O88 — 1587.** Absorvida por ATA-X-TURNO e ESCALA-NAO-DESCREVE. Col599, setembro, 11:26–18:02 e 19:05–23:32, antes aberto, fato de dois pares somando 663 min antes das regras financeiras. O problema de cadastro segue ao DP. Sonda: `x.ata['n_orfas']>0 and x.ata['n_missing']>0` e turno aberto em `T` no dia. Conferir pares pelas marcas apuráveis e `dia_das_batidas`. Universo histórico 476 dias/118 pessoas com órfã e apagado. Teto 0. `app/ponto/turnos.py:1802-1833,3126,3170`; `app/docs/BACKLOG.md:1919,2932`; `app/docs/CORTES.md:3696-3698`.
- **O89 — 1597.** Curada com aval. Col375, 22/08 07:00–11:00, antes 4 h na primeira passada e zero na segunda, correto 4 h nas duas. Em 27/09, zero mutações em 77 objetos e DIFF zero em 607 pessoas. Sonda: instrumentar em memória `calcular_mes` durante `autoridade_do_periodo`, comparar atributos de cada `Batida` antes/depois, excluindo `_state`. Chave do dia por `dia_das_batidas`. O280 também trabalha com cópias. Teto 0. `app/ponto/motor_calculo_v2.py:2660-2693`; `app/ponto/tests/test_o89_motor_nao_escreve_na_batida.py:84-131`; `app/ponto/calculador/dia_e_pares.py:17-39`.
- **O93 — 1593.** Curada com aval posterior. Col616, 14/09 05:53–18:00, antes 11,13 h normais em folga, correto classificá-las como folga trabalhada, observado o juiz da escala certa. Em 27/09 o resultado mensal de FT passou de 14,67 h para 81,59 h. Sonda: comparar par fechado em `T`, `C[t.data_turno].trabalha=False`, com período normal correspondente em `R.periodos` atribuído a outro dia. Separar cauda cujo período anterior real terminou até seis horas antes. O280 recebe a regra pelo juiz do vão. Teto 0. `app/ponto/motor_calculo_v2.py:2833-2879`; `app/ponto/turnos.py:393-404`; `app/docs/RELATO-ARQUIVO.md:6261-6276`.
- **O94 — 1592.** Arquivada sem prova. Setembro: 14 pessoas perderiam 283,01 h na comparação antiga. A regra atual paga os pares completos mesmo com pendência. Caso posterior col349, 07/10, 07:02–12:59 e retorno 13:53, antes zero, correto 357 min do par fechado. Sonda: dias com turno aberto em `T`, `realizado_do_dia(c,d).minutos>0` e `pago_do_dia(L.get(d))` ausente ou inferior ao valor devido pelos períodos do motor. Separar HE não autorizada. Teto 0. `app/ponto/motor_calculo_v2.py:2952-3032`; `app/ponto/services/dia_pago.py:964`; `app/docs/CORTES.md:1094`.
- **O83(A) — 1600.** Cadastro/DP. Em 27/09, quatro pessoas, 217,7 h, fechamento zero e ausência de vínculo/célula. Sonda: selecionar `colaborador_id` de `classificar_export(c.empresa,m,a)` com `motivo=='cadastro_zero'` e contar os respectivos dias de `dia_das_batidas(c,i,f).values()`. Teto 0. Correção cadastral exige `!`. `app/folha/export.py:1139-1173`; `app/ponto/services/fechamento.py:1038-1048`.
- **O83(B).** Classe curada pelo pareamento. Em 27/09, 27 pessoas/733,7 h, col788 com 63 abertos. Sonda: pessoas com `sum(t.aberto for t in T)>=5`, dias dos turnos abertos e confronto com valor efetivamente devido dos pares completos. Hora individual do RED [nao verificado]. Teto 0. `app/ponto/turnos.py:2041-2044`; `app/ponto/motor_calculo_v2.py:2952-3032`.
- **O83(C,D).** C, 32 pessoas/376,4 h, já compartilha a apuração por fatia da folha. D, 21 pessoas/274,3 h, selos col904 22/08 18:50–07:00, 730 min brutos, e col85 21/08 18:56–07:02, 726 min. Sonda: `ep=espelho_do_colab(c,hoje,i,f,agora=agora)` e `o=InsumosDoDono(c,i,f,hoje,espelho=ep,agora=agora)`. Por dia comparar `o.oraculo.minutos.get(str(d),0)`, `minutos_do_espelho(de)[0]` e `pago_do_dia(L.get(d))`. C é diferença folha/espelho, D é diferença fato/espelho. Classificar por `o.dono(d)` e excluir janela de HE declarada. Dias sem lavra separados. Teto 0, dívida civil restante da O280/DIA. `app/ponto/services/espelho.py:1140-1180`; `app/ponto/management/commands/e6_oraculo.py:118-197,260-289,380-407`; `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105-120,349-374`.
- **O81 — 1352.** Curada em 28/09, 96/205 pessoas no builder→0, dinheiro zero movido. Sonda: `espelho_do_colab(c,hoje,i,f,agora=agora)['resumo'].get('grade_pelo_builder')` e células da janela com `ata__n_celulas__gt=0,ata__lampadas=[]`, para localizar dias candidatos. Horários do caso de agosto [nao verificado]. Teto 0. `app/ponto/services/espelho.py:518,549-611`; `app/folha/porta_export.py:570`.
- **O194 — 1668. Ainda erra no caminho de código.** Exemplo deduzido em 01/01: folga com template 07:00–15:00, par 08:00–12:00. Às 12:00 pode gravar `concorde`; depois, se a impressão permanecer igual, pula o julgamento. Pela regra do fato encerrado, deve reconhecer `fato_sem_previsao`, 240 min. Em 04/10 eram 13 dias-pessoa/6.146 min. Sonda: `C` com `trabalha=False,veredito='concorde',veredito_via='cartorio'` e `timezone.localdate(x.julgada_em)==x.data`. Rodar `julgar_colab` em leitura como na O71 e selecionar `'FATO_SEM_PREVISAO' in out.get('cods',{}).get(x.data,[])`. Cruza DIA/cartório e juiz de encerramento da PIRAMIDE. Teto proposto 1 volta, sem motor ou migration. Ronald autoriza descongelar especificamente a lavra temporal de folga, após medir a incidência atual? `app/ponto/services/cartorio.py:1654-1685,2477-2484`; `app/ponto/turnos.py:2208-2225`; `app/ponto/supra_juiz.py:330-335,463-501`; `app/docs/CORTES.md:3694,3700`.
- **O195 — 1669.** Curada a guarda original. Col382, 01/10 01:01:26–07:50:17, turno de 30/09 às 23:50, antes dia 01/10, correto 30/09. Em 05/10, 58/12.362 turnos reconsiderados, zero na direção errada. Sonda como O76, incluindo caudas que o envelope de `turnos_do_colab` atribui à véspera e confronto com `DiaPago.data`. R25, 364 min em 30/09, permanece na família da chave civil E6, guardada pela DIA. Teto 0. Ronald autoriza retomar esse saldo do E6? `app/ponto/turnos.py:255-332`; `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:52-107`; `app/docs/CORTES.md:3750`.
- **O209(a,b,c) — 1682.** Ato fechado em 05/10, relavrados 564, 92/92 conferidos, +61.457 min. Nasceram ch14, dp7, pg59. O `!` foi para outubro. A ata nova lê o realizado do juiz, mas o mecanismo ainda admite deriva após mudança de regra. Sonda: `C` com `veredito='fato_sem_previsao',ata__minutos_realizados=0` e `realizado_do_dia(c,d).minutos>0`. Para emissão potencial, `julgar_colab(...,apply_=False,forcar=True)` e contador `emitidos`. Horários históricos [nao verificado]. Teto 0, novo caso passa pela DIA e entrada de obra. `app/escala/utils.py:2230-2249`; `app/ponto/services/cartorio.py:1663-1685,770-792`; `app/docs/BACKLOG.md:1682`.
- **O210 — 1683.** Absorvida pela FOLHA-ESTRATIFICA, encerrada em 18/12. Outubro histórico 174/572 fechamentos, +55.507 min realizados, +20.200 abonados. O corte de 17/12 registrou quatro pessoas na competência 12, depois enviadas às donas. Sonda: `r=recalcular_fechamento_mes(m,a,empresa_id=c.empresa_id,somente_leitura=True,calcular_devido=True)` e comparar campos retornados com `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador=c)`. Para dias, `A,V,R=por_dia_da_grade(grade_do_fechamento(fech))`, comparar os três mapas com `L[d].minutos_abonados`, `minutos_previstos`, `minutos_realizados`. Demais rubricas diárias de uma nova lavra integral em leitura [nao verificado]. Teto 0, causa do motor vai à O280 e cadastro ao DP. `app/ponto/services/fechamento.py:654-680,1301-1341`; `app/ponto/services/dia_pago.py:386-422`; `app/docs/CORTES.md:1045`; `app/docs/BACKLOG.md:2670`.

**Cruzes e travas comuns**

A O280 já tem as fatias 2–7 no ar. Recebe 14 locais do motor antigo e três do fechamento. A troca financeira segue esperando `!`. Os seis locais restantes da DIA esperam palavra, com contrato 19/20. `app/docs/BACKLOG.md:1785,1951`; `app/docs/CORTES.md:3750,3926-3943`.
Os cruzamentos encontrados são principalmente `turnos.py`, `motor_calculo_v2.py`, `services/fechamento.py`, `services/cartorio.py`, `calculador/` e as autoridades registradas em `core/juizes.py:217,234,1226`. Cruzamentos adicionais com livro dos toques, AEJ, PILULA, aparência, HAIKU ou ESMERIL-V2 que exijam edição nesta entrada [nao verificado]. A AEJ espera os juízes e palavra própria. `app/docs/BACKLOG.md:2940`.
Tocar motor v2, dado de escala/vínculo ou gravado exportado exige `!`. Nenhum item abaixo demonstrou necessidade de migration. `CLAUDE.md:191-195`; `app/docs/LEIS.md:67`; necessidade adicional de migration [nao verificado].

**Fecho**

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1563 | O62 | JA FAZ | Duração sem marco reconhecida | `app/ponto/juiz_batida.py:408` |
| 1563 | O62 saldo v3 | FATIA DE O280 | DNA sem modo já registrado | `app/docs/BACKLOG.md:3597` |
| 1564 | O63a | JA FAZ | Sombra dispensa arquivo antigo | `app/escala/services/escala_certa.py:36` |
| 1564 | O63b | JA FAZ | Dinheiro usa juiz determinístico | `app/ponto/services/fechamento.py:1240` |
| 1566 | O65 | JA FAZ | Geometria consulta papel da ata | `app/ponto/turnos.py:2039` |
| 1575 | O69 | JA FAZ | Vínculo soberano pela célula | `app/escala/alimentacao.py:248` |
| 1575 | O69 A1 | FECHAR | Zero casos, reabertura só medida | `app/docs/CORTES.md:1037` |
| 1577 | O71a | JA FAZ | Contador existente, leitura parcial | `app/ponto/management/commands/celula_veredito_velho.py:41` |
| 1577 | O71b | ESPERA ! | Setembro guardado | `CLAUDE.md:191` |
| 1577 | O71c | JA FAZ | DIFF disponível no ensaio | `app/ponto/management/commands/celula_veredito_velho.py:157` |
| 1577 | O71d | ESPERA ! | Condição original falhou | `app/docs/PENDENTES_RONALD.json:449` |
| 1578 | O72 | JA FAZ | Marco pela data de início | `app/ponto/motor_calculo_v2.py:2614` |
| 1579 | O73 | JA FAZ | Pontas internas não são pontualidade | `app/ponto/motor_calculo_v2.py:3154` |
| 1582 | O76 | JA FAZ | Plantão preserva dia do juiz | `app/ponto/motor_calculo_v2.py:2835` |
| 1582 | O76 saldo | FATIA DE O280 | Unificação na troca do motor | `app/docs/CORTES.md:3750` |
| 1583 | O77 | JA FAZ | Selo tem controle positivo | `app/ponto/tests/test_s5b_regra_pontualidade.py:111` |
| 1584 | O78 | JA FAZ | Dobra conforme regra vigente | `app/docs/LEIS.md:120` |
| 1588 | O87 guarda | JA FAZ | Cadastro rejeita intervalo impossível | `app/escala/models.py:684` |
| 1588 | O87 passivo | ESPERA ! | Corrigir escala existente exige aval | `app/docs/LEIS.md:67` |
| 1587 | O88 | LISTA AO DP | Cadastro divergente, pareamento já tratado | `app/docs/CORTES.md:3696` |
| 1597 | O89 | JA FAZ | Motor copia objetos | `app/ponto/motor_calculo_v2.py:2693` |
| 1593 | O93 | JA FAZ | Herança exige período real | `app/ponto/motor_calculo_v2.py:2879` |
| 1592 | O94 | FECHAR | Arquivada sem prova atual | `app/docs/CORTES.md:1094` |
| 1600 | O83 A | LISTA AO DP | Cadastro zero | `app/folha/export.py:1139` |
| 1600 | O83 B | JA FAZ | Crédito dos pares fechados | `app/ponto/motor_calculo_v2.py:2952` |
| 1600 | O83 C | JA FAZ | Folha e espelho compartilham fatias | `app/ponto/services/espelho.py:1140` |
| 1600 | O83 D | JA FAZ | Pareamento curado com selos | `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:349` |
| 1352 | O81 | JA FAZ | Builder fora da competência | `app/ponto/services/espelho.py:549` |
| 1668 |

[truncado em 20000 de 20710 caracteres]

## 01/01 15:40 · sessao e06afb7a8d8b · ENTRADA-LOTE38-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente, aguardam palavra ou medida | onde: app/docs/CORTES.md:3698

**Entrada:** 21 linhas examinadas. O anexo não existia como arquivo, foi usada a transcrição fornecida. Hash Git e estado atual de produção [nao verificado].
**Regra comum:** abaixo de 10 pessoas, sem dinheiro exportado errado, cabe cadastro ou DP. Teto de abertura exigido. Motor, escala, vínculo, migration e competência exportada exigem `!`. CLAUDE.md:255-283,123; app/docs/LEIS.md:67,111.

### Julgamento

- **F1:** absorvida pela O30 F3. Prévia, CSV e ZIP existem, faltam PDF com fotos e seleção individual. Dano [nao medido]. Aparência compartilha `templates/relatorios/atestados_lote.html`. Corte de 30/12 registra AUSENCIAS-UI até outra palavra. Autoriza abrir essa tela com o saldo da F3? app/relatorios/views.py:350-400; app/docs/BACKLOG.md:2722; app/docs/CORTES.md:4180.
- **O27, O33, O156:** decisão conjunta cumprida. Col37, setembro: coluna 153h58, badge 153h56. O156 manda preservar badge e somar o exibido no rodapé, incluindo folga trabalhada. Em 18/12, 48 cartões conferidos, sete com folga, zero divergência. Antes, 325/520, 1.757,97h. O cartão corrente termina ontem. app/relatorios/pdf_espelho.py:314-323,617-621,694-706; app/docs/BACKLOG.md:1628.
- **O28:** catálogo padrão já DESCONTA e porta recusa SUPRIME parcial. Corte posterior, no ar em 30/12 às 22:35: saída antecipada de 04/12 às 15h, jornada 08h–17h, pausa 1h, resulta em 2h na 8069 e zero na 8792. Medidos em 30/12 cinco colabs, 887min nas competências 10–12, zero na 01. Outros SUPRIME são revisão cadastral. Alterar efeito financeiro exige `!`. app/ponto/catalogo/ausencias.py:91; app/ponto/services/ausencia.py:77-90; app/folha/export.py:130-174; app/docs/CORTES.md:4210-4222.
- **O38:** (a) pousou 21/12 03:55. Col504, 25/09 10:45:54, pergunta 25092, toast de gravação sem batida. Hoje a porta distingue recusa e ausência de marcação. (b) Fio mostra marco e validação pendente. PK literal visível ainda falta. (c) Agrupamento dos nove toasts encerrado pelo corte de 21/12, uma volta, fatia 2 proibida. Medida de 19/12: 64 escolhas, 13 pessoas. Cruzamento livro pela materialização. app/chamados/services/validacao.py:933-968; app/templates/chamados/partials/_pergunta_card.html:24-54; app/chamados/services/materializacao.py:1816-1821; app/docs/CORTES.md:1209.
- **O45:** arquivada 18/12. Cartão e tela leem `espelho_do_colab`, cartão restringe abertos às datas impressas. Histórico: 1.411 dias alegados, outra medida 239 dias/110 pessoas e 1.775=1.775 após cura. Erro atual [nao verificado]. app/relatorios/pdf_espelho.py:239-255,289-299; app/docs/BACKLOG.md:1525.
- **O47:** middleware já fornece request ao escritor da trilha, inclusive aos serviços que omitem o argumento. Ato automático recebe ator próprio. Histórico 25/09: 272/693 sem IP. Resíduo confirmado pertence à O43, RASTRO-ADMIN. app/core/middleware.py:85-110; app/core/observ.py:94-152; app/docs/BACKLOG.md:1527.
- **O48:** (1) juiz da competência existe, relatórios ainda adotam mês civil por default. Exemplo lógico, corte 21, 21/12 às 00h: seletor 12/2026, correto 01/2027. (2) leitura pura existe. (3) quatro leitores migrados, ficha 360 e fio ainda gravados. (4) `--lido` existe, wrapper usa `--recalcular`. (5) TXT principal lê online. (6) universo e projeção existentes, status encerrado ausente, exigiria migration. Medida 25/11: 0/607 divergentes após relavra. Congelada pelo corte de 29/12, sem prazo. Autoriza retomar os leitores restantes da O48? app/ponto/janelas.py:35-78; app/ponto/services/fechamento.py:511,2282; app/relatorios/views.py:72; app/colaboradores/services/detalhe.py:114; app/inteligencia/resumo.py:35; bin/simular_folha.sh:73; app/folha/views.py:262; app/ponto/models.py:403-409; app/docs/CORTES.md:3691-3707.
- **O50:** (a) vínculo futuro ainda pode escapar ao desligamento. Caso histórico col373, 31/10, 20 dias e seis cobranças. Em 23/12, corte encerrou 214 células/4 pessoas em lista ao DP, sem construção. (b) censo de 13/11: 260 sítios crus, migração integral [nao verificado]. (c) constraint e selo existem. (d) cascata de desligamento pousada, 24/12 zero novos vivos em 409 controles, passivo na DESLIGADO-PORTA-DO-CHAMADO 2/2. app/colaboradores/services/vinculo.py:963-973; app/ponto/portas/celula.py:1680-1699; app/core/tests/test_selo_leitores_de_desligamento.py:186; app/colaboradores/services/desligamento.py:245-297; app/docs/BACKLOG.md:749,1534,2400; app/docs/CORTES.md:1615.
- **O51b:** ambas as colunas existem e leem rubricas de dia. Col39, 24/08, exemplo de 300min = 5h. Diferença visual de formatação entre tela e PDF existe. Dano atual [nao medido]. app/templates/ponto/espelho.html:310-314; app/relatorios/pdf_espelho.py:548-559,629-632; app/ponto/services/dia_pago.py:994-1019.
- **O53:** F0 medida em setembro, 10.311 células. F1 juiz existe. F2 motor ainda possui caminhos de pareamento alternativo. F3 leitores migraram parcialmente. F4 absorvida pela O48. F5 passado ao DP/`!`. Em 29/12, col1102, dia 20/12, marcas 18:57, 01:01, 02:01, 06:51: registro aponta 60min de pausa pagos indevidamente, regra 655min trabalhados e zero de pausa paga. Estado de hoje [nao verificado]. Quatorze sítios do motor e três do fechamento pertencem à O280. app/ponto/juiz_batida.py:225; app/ponto/motor_calculo_v2.py:513-555,638-681; app/docs/CORTES.md:3745-3757.
- **O54:** E0 situação Git/produção [nao verificado]. E1 cadastro e vínculos parcialmente resolvidos. E2 isenção de furo exclusivamente de pausa existe. E3 saldo da O280. E4 colunas e cartão resolvidos. E5 O48. E6 oráculo deixou de ser critério de certificação. Setembro: 832 furos, 293 somente pausa, 49 pessoas então bloqueadas exclusivamente por ela. Em 29/12, 40/46 dias fecharam corrigindo cadastro/marca. Corte das 01:45 congela ESPELHO-VERDADE até palavra nova, sem data. Autoriza retomar os saldos do O53/O54 fora da O280? app/folha/export.py:1414-1468; app/core/espelho_verdade.py:35-199; app/docs/BACKLOG.md:1538,2981; app/docs/CORTES.md:3691-3707,3750.
- **TXT-RESCISAO-DOMINIO:** prévia, emissão e recusa motivada no ar em 29/12, 173 desligados, 72 recusas. Casos 4/5 ficam na lista. O veredito consulta competência da saída e marca paga daquela competência. A exigência de marcar dezembro pago previamente em todas as empresas [nao verificado]. app/folha/views_rescisao.py:290-321; app/folha/services/rescisao_veredito.py:112-221; app/docs/BACKLOG.md:1560; app/docs/CORTES.md:3306.
- **O149:** constraint impede novo vínculo impossível, lista C1 expõe passivo. Três históricos, ec1187/1296/1194. Correções individuais [nao verificado]. app/escala/models.py:1308-1313; app/escala/services/cadastro_realidade.py:330-348.
- **O154:** já busca texto canônico e faz fallback numérico. Medida histórica em 310 modelos: 6x1 73→130, 12x36 42→125, noturno 3→48. `47` coberto por fixture. app/escala/views.py:601-645.
- **O155:** ainda existe diferença conceitual. Uma célula de trabalho com SUPRIME pode contribuir zero dias ao mensal, embora a regra O155 conte um. Em 17/12, 507/1.712 mensais divergentes. A opção b esperava remover células posteriores à demissão, agora remetidas ao DP. Texto literal do aval O155-B no CORTES [nao verificado]. Autoriza trocar somente o contador, mantendo passivo no DP e setembro guardado? app/ponto/services/dia_pago.py:386-418; app/ponto/services/fechamento.py:1339-1365; app/docs/BACKLOG.md:1627; app/docs/CORTES.md:707,1615.
- **O159:** H06 curou novos lançamentos de dia inteiro. Passivo `720` positivo continua preservado. Exemplo lógico: jornada 08h–16h com pausa de 1h, falta integral deveria ser 420min, registro antigo pode representar 720min. Histórico 90/1.826, 53 pessoas, 25 descontando. `!` original dado, passivo ao DP. app/ponto/models.py:896-908; app/chamados/services/materializacao.py:1170-1178; app/docs/BACKLOG.md:1631,2124.
- **O162:** dois defeitos ainda reproduzíveis. `12x36` + descrição `12x36` imprime duplicado. Fim nulo imprime “dia único ou em aberto”, embora a regra saiba pelo tipo. Mede-se exposição, uso real [nao medido]. Cruza PILULA-UMA-MEDIDA no próprio `painel_ausencia.html`. Corte 31/12 15:46, uma volta de 55 linhas, proíbe texto novo e código de ponto. Autoriza acrescentar os dois rótulos à fatia da gaveta? app/colaboradores/views.py:1103-1114; app/templates/ponto/partials/painel_ausencia.html:159; app/ponto/turnos.py:3056-3071; app/docs/CORTES.md:4847-4871.
- **O167:** os quatro admins já usam `SoLeitura`, sem inclusão, edição ou exclusão. Selo existente. app/core/admin.py:67-87; app/ponto/admin.py:38; app/escala/admin.py:32; app/colaboradores/admin.py:58,73; app/core/tests/test_admin_so_leitura.py:73-132.
- **O181:** trilha INFO configurada. Registro de 13/12: 2.857 linhas nominais. Eventos continuam em código. Dias individuais irrecuperáveis pelo logger quando só registra quantidade. app/config/settings/saas.py:160-181; app/ponto/services/fechamento.py:1100,1273; app/docs/BACKLOG.md:1655.

### Sondas exatas propostas, nenhuma executada

Para cada `(m,y)` em `[(12,2026),(1,2027)]`, `J(c)=janela_fechamento(m,y,c.empresa)`, `F=FechamentoMensal.objects.filter(mes=m,ano=y).select_related('colaborador__empresa')`, `C=universo_da_competencia(m,y)`. Para conjunto `S` de pares `(id,data)`, contar `len({id for id,d in S}),len(S)`. Resultado atual [nao medido]. app/ponto/janelas.py:66; app/ponto/models.py:410-451; app/ponto/services/fechamento.py:511.
- **F1:** por pessoa, `atestados_lote.linhas([c],*J(c),tipos=sorted(TIPOS_MEDICOS),status=['aprovada'])`. Para linhas com documento, expandir `dias_da_ausencia(a.tipo,a.data,a.data_fim,*J(c))`. Conta exposição à falta do PDF. app/ponto/services/atestados_lote.py:45-67; app/ponto/models.py:751-792.
- **O27/33/156:** por `f in F`, `p=_coletar_dados_espelho_mes(f.colaborador,m,y,agora=t)` e `_build_story(f.colaborador,m,y,p)` em memória. Extrair tabela/badge pelo mesmo método do teste. Comparar datas impressas com `J(c)` limitada a ontem, soma dos minutos impressos com Total Trabalhado, badge com `_minutos_inteiros(f.horas_trabalhadas)`. app/relatorios/tests/test_janela_exata.py:48-59; app/relatorios/pdf_espelho.py:314-327.
- **O45/O51b:** comparar `p['resumo']['datas_em_aberto']` com `espelho_do_colab(c,hoje,*J(c),agora=t,ano=y,modo_gestor=True)['resumo']['datas_em_aberto']` nas datas impressas. Para atraso/antecipada, `DiaPago.objects.filter(mes=m,ano=y,tipo='dia',versao='motor').filter(Q(horas_atraso__gt=0)|Q(horas_saida_antecipada__gt=0))`, comparar `rubricas_do_dia(linha)` com `dia['rubricas']` dos dois leitores. app/ponto/models.py:320-341; app/ponto/services/dia_pago.py:994-1019.
- **O28/O159:** `Ausencia.objects.filter(status='aprovada').select_related('colaborador__empresa')`. O28 selecionar `efeito_vigente(a.tipo)==SUPRIME`, exceto INSS/feriado, e expandir `dias_da_ausencia`. Conferir `TipoAusencia.objects.filter(codigo='saida_antecipada').values('efeito','parcial','ativo')`. O159 selecionar `tipo='falta',minutos=720`, dia único, e comparar `minutos_previstos_do_dia(c,d)` com minutos descontados em `_parcelas_de_falta(c,*J(c),registros=(a,))`. app/ponto/models.py:581-600,751-774; app/folha/export.py:149-174.
- **O38:** `Q=PerguntaDisputa.objects.filter(data_evento__range=J(c),colaborador=c)`. (a) `Q.filter(validada_em__isnull=False,materializada_em__isnull=True)` e `Q.filter(tipo_resposta='escolha',validada_em__isnull=False,batidas_plantadas__isnull=True)`. (b) respondidas sem validação, passando por `pergunta_viva(p)`. (c) histórico de toasts [nao verificado]. app/chamados/models.py:3030-3077,4329-4349; app/chamados/juizes.py:963.
- **O47/O167/O181:** `LogAuditoria.objects.filter(criado_em__year=y,criado_em__month=m,acao__in=('materializar_batida','criar','pos_vinculo','regenerar_celulas_vinculo','veredito_celula','estado_chamado'),ip__isnull=True,ator__isnull=True)`. Contar atos e usuários/dias distintos com `TruncDate('criado_em')`. O167 filtrar quatro modelos e ações criar/editar/deletar. Canal Django admin não identificável com certeza. O181 exige `ponto.log`, sem consulta ORM equivalente. app/core/models.py:349-379; app/config/settings/saas.py:160-181.
- **O48:** comparar `fechamento_lido(f.colaborador,m,y)` com `f`, pelos campos `CAMPOS`. Dias de divergência de dinheiro por `dias_fora_do_dia_pago(c,m,y,*J(c))`. Defaults civis: contar células onde `janela_atual(data,c.empresa)[1]` tem mês/ano diferente da data. Exposição, não acessos reais. app/ponto/management/commands/aplicar_09_corte_b.py:71-81; app/ponto/services/fechamento.py:2282; app/folha/porta_export.py:26-124.
- **O53/O54:** `CelulaDia.objects.filter(colaborador=c,data__range=J(c),trabalha=True).select_related('escala_geradora__tipo_escala')`. Aplicar `periodos_do_dia(cel,cel.escala_geradora.tipo_escala)` quando houver geradora, contar `desalinhado`, `em_aberto`, `orfas` por classe. E1 conferir `vinculo_do_dia_carregado(c,d)`. E2 executar apenas `vigia_pausa.censo(competencias=[(m,y)])`. E4 `folha.porta_export.medir(e,m,y)`, observar divergências e motivos não medidos. app/escala/models.py:1979-1992; app/ponto/juiz_batida.py:225-318; app/folha/services/vigia_pausa.py:100-143; app/folha/porta_export.py:378.
- **Delta TXT O54:** para cada empresa, `R=recalcular_fechamento_mes(m,y,empresa_id=e.pk,somente_leitura=True,retornar_objeto=True)`. `I=classificar_export(e,m,y,fechamentos=list(R.values()))`, `T=montar_linhas_export(e,m,y,itens=I,fechamentos=list(R.values()))[0]`. Comparar por `diff_de_linhas(x.conteudo,T,I)` para `ExportacaoDominio` vigente. `diff_calculador --mes m --ano y` fornece divergência v2/v3, cuja correção exige julgamento pela regra. app/folha/models.py:106-132; app/folha/services/vigia_txt.py:120-180; app/folha/export.py:871-906; app/ponto/management/commands/diff_calculador.py:32-60.
- **O50:** contar `CelulaDia.objects.filter(trabalha=True,data__gt=F('colaborador__data_demissao')).filter(esta_desligado(filtro=True,relacao='colaborador'))` na janela. Vínculos futuros por `EscalaColaborador.objects.filter(ativa=True,data_inicio__gt=F('colaborador__data_demissao'))` com mesmo juiz. Perguntas de desligados por `PerguntaDisputa` e `pergunta_viva`, usando `data_evento`. app/escala/models.py:1130-1136,1979-1992; app/colaboradores/services/desligamento.py:29-48; app/chamados/models.py:3030-3061.
- **TXT rescisão:** para desligados com `data_demissao` na competência de `periodo_da_rescisao(c)[2]`, chamar `veredito_rescisao(c,data_inicio=c.empresa.data_inicio_rescisao,agora=t)`. Contar `motivos` e dias nas recusas de `montagem`, quando disponíveis. app/colaboradores/models.py:47; app/folha/services/rescisao_veredito.py:112-221.
- **O149/O154:** `vigencias_impossiveis()` retorna vínculos, pessoas e datas-limite impossíveis. Dias válidos inexistem. Para busca, `TipoEscala.objects.filter(is_template=True)` e `nome_canonico_dropdown()` pelos quatro termos. Uso por `CelulaDia.escala_geradora.tipo_escala`, na janela. Histórico de buscas [nao verificado]. app/colaboradores/services/vinculo.py:590-610; app/escala/models.py:600-629.
- **O155:** para cada `f`, `D=set(CelulaDia.objects.filter(colaborador=f.colaborador,data__range=J(f.colaborador),trabalha=True).values_list('data',flat=True))`. Comparar `len(D)` com `f.dias_previstos`. Dias da diferença de regra: `D ^ set(por_dia_da_grade(grade_do_fechamento(f))[1])`. app/ponto/models.py:451; app/ponto/services/dia_pago.py:386-418; app/folha/export.py:390-399.
- **O162:** `Ausencia.objects.filter(colaborador=c,data__range=J(c)).filter(Q(data_fim__isnull=True)|Q(data_fim=F('data')))`. Para duplicidade, vincular aos `EscalaColaborador` ativos com `tipo_escala__descricao=F('tipo_escala__tipo_ciclo')`. Contam-se pessoas/dias expostos ao rótulo. app/ponto/models.py:751-774; app/escala/models.py:1130-1136.

### Fecho

Nenhuma obra independente passou pela entrada. Teto novo zero. Os saldos de cálculo cruzam O280 em `motor_calculo_v2.py`, `calculador/` e `fechamento.py`. Saldos de autoridade cruzam PIRAMIDE e AEJ pelo juiz. Construtor depende dos cortes citados. app/docs/CORTES.md:3750,4965; CLAUDE.md:268-283.

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1502 | F1 | FECHAR | Absorvida O30 F3 | app/docs/BACKLOG.md:1502 |
| 1507 | O27 | JA FAZ | Janela e corte c resolvidos | app/relatorios/pdf_espelho.py:314 |
| 1508 | O28 saída | JA FAZ | Parcial descontado pela pontualidade | app/docs/CORTES.md:4210 |
| 1508 | O28 SUPRIME | LISTA AO DP | Conferir cadastro vigente antes de alterar efeito | app/ponto/catalogo/ausencias.py:89 |
| 1513 | O33 | JA FAZ | Rodapé soma minutos exibidos | app/relatorios/pdf_espelho.py:694 |
| 1518 | O38(a) | JA FAZ | Recusa e gravação distinguíveis | app/chamados/services/validacao.py:964 |
| 1518 | O38(b) | FECHAR | Aviso existente, mudança literal fora do corte | app/docs/CORTES.md:1209 |
| 1518 | O38(c) | FECHAR | Agrupamento de avisos expressamente encerrado | app/docs/CORTES.md:1209 |
| 1525 | O45 | JA FAZ | Mesma fonte, recorte declarado | app/relatorios/pdf_espelho.py:289 |
| 1527 | O47 | JA FAZ | Contexto de auditoria entregue ao escritor | app/core/observ.py:94 |
| 1528 | O48(1) | ESPERA PALAVRA | Defaults civis restantes | app/relatorios/views.py:72 |
| 1528 | O48(2) | JA FAZ | Leitura pura disponível | app/ponto/services/fechamento.py:2282 |
| 1528 | O48(3) | ESPERA PALAVRA | Dois leitores ainda gravados | app/docs/CORTES.md:3701 |
| 1528 | O48(4) | ESPERA PALAVRA | Wrapper antigo persiste | bin/simular_folha.sh:73 |
| 1528 | O48(5) | ESPERA PALAVRA | TXT principal migrado, saldo congelado | app/docs/CORTES.md:3701 |
| 1528 | O48(6) | ESPERA PALAVRA | Status encerrado exige migration | app/ponto/models.py:403 |
| 1531 | O50(a) | LISTA AO DP | Corte fecha passivo de quatro pessoas | app/docs/CORTES.md:1615 |
| 1531 | O50(b) | FATIA DE PIRAMIDE-DOS-JUIZES | Censo feito, cobertura integral sem prova | app/docs/BACKLOG.md:1531 |
| 1531 | O50(c) | JA FAZ | Constraint e selo presentes | app/escala/models.py:1308 |
| 1531 | O50(d) | FATIA DE DESLIGADO-PORTA-DO-CHAMADO | Cascata pousada, passivo na segunda fatia | app/docs/BACKLOG.md:2400 |
| 1574 | O51b | JA FAZ | Colunas leem rubricas lavradas | app/relatorios/pdf_espelho.py:548 |
| 1537 | O53 F0 | FECHAR | Censo histórico realizado | app/docs/BACKLOG.md:1537 |
| 1537 | O53 F1 | JA FAZ | Juiz dos períodos existe | app/ponto/juiz_batida.py:225 |
| 1537 | O53 F2 | FATIA DE O280 | Motor e fechamento com destinos expressos | app/docs/CORTES.md:3750 |
| 1537 | O53 F3 | FATIA DE O280 | Resíduo de autoridade comum | app/docs/CORTES.md:3750 |
| 1537 | O53 F4 | ESPERA PALAVRA | Absorvida O48 congelada | app/docs/CORTES.md:3701 |
| 1537 | O53 F5 | LISTA AO DP | Competências históricas, setembro guardado | app/docs/BACKLOG.md:1537 |
| 1538 | O54 E0 | ESPERA PALAVRA | Programa congelado | app/docs/CORTES.md:3701 |
| 1538 | O54 E1 | LISTA AO DP | Previsão e vínculo têm porta cadastral | app/docs/CORTES.md:3698 |
| 1538 | O54 E2 | JA FAZ | Pausa isolada possui isenção e vigia | app/folha/services/vigia_pausa.py:100 |
| 1538 | O54 E3 | FATIA DE O280 | Saldo do motor novo | app/docs/CORTES.md:3750 |
| 1538 | O54 E4 | JA FAZ | Colunas e soma do cartão pousadas | app/docs/BACKLOG.md:1628 |
| 1538 | O54 E5 | ESPERA PALAVRA | Saldo O48 congelado | app/docs/CORTES.md:3701 |
| 1538 | O54 E6 | FECHAR | Oráculo superado como critério de certificação | app/docs/BACKLOG.md:2980 |
| 1560 | TXT rescisão | JA FAZ | Prévia e recusa motivada | app/folha/views_rescisao.py:290 |
| 1622 | O149 | LISTA AO DP | Passivo nominal, constraint já existente | app/escala/services/cadastro_realidade.py:330 |
| 1626 | O154 | JA FAZ | Busca canônica com fallback | app/escala/views.py:601 |
| 1627 | O155 | ESPERA PALAVRA | Condição do aval b pendente | app/docs/BACKLOG.md:1627 |
| 1628 | O156 | JA FAZ | Pousada, smoke sem divergência | app/docs/BACKLOG.md:1628 |
| 1631 | O159 | JA FAZ | Novos lançamentos derivam previsto, passivo ao DP | app/ponto/models.py:896 |
| 1635 | O162(1) | ESPERA PALAVRA | Ró

[truncado em 20000 de 20330 caracteres]

## 01/01 15:37 · sessao 5200a8941f7d · - · - · origem=Ronald (tmux)

- O94 **FECHAR**. Turno realmente aberto sem par fechado vale zero. Pares fechados são creditados, mantendo a pendência. Caso posterior col349, 07/10, 07:02–12:59, retorno às 13:53, 357 minutos. `app/ponto/motor_calculo_v2.py:2952-3032`, `app/docs/LEIS.md:122`, `app/docs/CORTES.md:1094`.
- O83A **LISTA AO DP**. Cadastro inexistente, 4 pessoas e 217,7 h em 27/09. `app/folha/export.py:1139-1173`. O83B/C/D **JA FAZ**, com resíduos da atribuição civil em `app/ponto/services/fechamento.py:1049-1096` pertencentes à DIA/O280. A tela usa o mesmo fatiamento da folha em `app/ponto/services/espelho.py:1140-1180`. D tem selos de col904 e col85 em `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105-120,349-374`.
- O81 **JA FAZ**. Queda de 96 para zero entre 205 em 28/09, sem alteração numérica. `app/ponto/services/espelho.py:518,549-611`, `app/folha/porta_export.py:570`.
- O194 **ESPERA PALAVRA**. A cura do encerramento não abrange a impressão do dia corrente antes de fechar a janela prevista. `app/ponto/services/cartorio.py:1654-1664,1680-1685,2477-2484`, `app/ponto/turnos.py:2208-2225`. Sonda pelo cartório em leitura, verificando `FATO_SEM_PREVISAO` nos códigos reais do julgamento. Teto sugerido de uma volta, condicionado à dona do juiz e ao impacto atual [nao medido].
- O195 **JA FAZ** pela forma histórica. Envelope de jornada e selos em `app/ponto/turnos.py:255-332,1256-1307`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:52-107`. R25 é resíduo absorvido pela DIA, com O280 no leitor.
- O209 **FECHAR** o ato aplicado em outubro. A ata nova nasce pelo realizado do juiz, mas a impressão ainda pode manter projeções antigas após mudança de código. `app/escala/utils.py:2230-2249`, `app/ponto/services/cartorio.py:504-545,1663-1685`. Incidência atual [nao verificado].
- O210 **FATIA DE FOLHA-ESTRATIFICA**, já absorvida e arquivada. `app/docs/CORTES.md:1045`. Mensal em leitura comparável pelo escritor real `app/ponto/services/fechamento.py:654-680,1390-1396`. Trio diário comparável pelo mesmo mapa em `app/ponto/services/dia_pago.py:386-422`.

Sondas e referências detalhadas encaminhadas ao agente principal. Nenhuma escrita ou execução de suíte. [nao verificado]

## 01/01 15:37 · sessao cad0c8000269 · - · - · origem=Ronald (tmux)

- O62 já curada no juiz em 23/11 (RELATO.md:18623, juiz_batida.py:408-426). O resíduo no v3, DNA sem modo, está na fila da O280 (BACKLOG.md:3597). Exemplo RED 30/08 10:01–18:19, 0→70 min (test_o62_pausa_sem_marco_no_dia.py:59-89).
- O63(a,b) já curadas. A fonte do dinheiro hoje é a competência do dia, pelo juiz da escala certa (escala/services/escala_certa.py:20-46, calculador/regras.py:418-451, fechamento.py:1240-1266). A lavra do Esmeril já lê snapshot do banco (esmeril_espelho.py:405-423).
- O65 original já curada, caso col736 (11/09 08:47–16:23), 2 abertos→par fechado, 420 min. Turnos consultam ata (turnos.py:2039-2040,1356-1362). Resíduo geral L087 pertence à DIA congelada/O280 (LEIS.md:184).
- O69 original curada, testemunhas leem o vínculo da célula (alimentacao.py:248-308, fechamento.py:233-335, espelho.py:284, pdf_espelho.py:249). A1 é latente sem construtor, 0 casos nas 303 sobreposições (CORTES.md:1037).
- O71(a,c) ferramentas existentes; 158 dias, 56 colabs, 2 entradas, 0 saídas (TICKETS.md:599). O71(b,d) parou por dinheiro −6,33h fora dos alvos (PENDENTES_RONALD.json:445-453). Competência 09 guardada impede apply, diferenças vão à Pauta DP (LEIS.md:127, celula_veredito_velho.py:63-69). Sonda parcial somente leitura usa `julgar_colab(apply_=False,forcar=True)` e captura `veredito_que_a_lavra_escreve` (cartorio.py:1808-1815,1234-1243, portas/celula.py:1808). Não alcança ramo nunca_bateu e efeitos das outras passadas, respectivamente cartorio.py:1513-1540,1140-1166.
- O72 curada no v2 (motor_calculo_v2.py:2614-2639), 1.370 min antecipados→0; saída col704 00:10 contra 23:00, 70 min depois. Sobra geral do dia vai O280.
- O73 curada v2 (motor_calculo_v2.py:3154-3183); v3 fatia 5 no ar 31/12 (BACKLOG.md:1785, calculador/pontualidade.py:47-50). Caso RED 01/09, 15:56/17:24/18:27/23:55, 147/396 min nas pontas internas→0, controle em 03/09 (test_o73_volta_do_intervalo.py:29-30,62-118). Complementos R1 e números estão em BACKLOG.md:1579.

Sondas por competência e detalhes encaminhados ao agente principal. Ocorrência em produção 12/2026 e 01/2027 [nao verificado].

## 01/01 15:36 · sessao 2a6e6754695f · - · - · origem=Ronald (tmux)

- **O76 — JA FAZ.** Col382, 20/09, entrada 00:00 contra 23:50: hoje juiz preserva o dia anterior, 389 min sem furo. Dívida de unificação absorvida pela O280. `motor_calculo_v2.py:2835`, `RELATO-ARQUIVO.md:6997`, `CORTES.md:3750`.
- **O77 — JA FAZ.** Selo prova as duas pontas distantes com desconto zero e acusação CXR. Uma ponta distante, com intervalo declarado, desconta 250 min. `test_s5b_regra_pontualidade.py:74-136`.
- **O78 — JA FAZ.** Regra do feriado foi corrigida. Col491, 07/09 22:50–06:50, 7,01 h e 08/09 22:51–06:50, 6,98 h de HE100 noturna são legítimas quando o ciclo prevê dobra. `LEIS.md:120`, `RELATO-ARQUIVO.md:8087-8104`.
- **O87 — JA FAZ; passivo ESPERA !.** Guarda recusa geometria impossível desde 27/09. Sete templates congelados, 64,55 h históricas do col206. `escala/models.py:684-728`, `RELATO-ARQUIVO.md:7059-7072`.
- **O88 — LISTA AO DP.** Absorvida pelas obras ATA-X-TURNO e ESCALA-NAO-DESCREVE. A atribuição indevida de papéis pela ata incompleta é recusada. Col599, dois pares, 663 min líquidos pelo fato. Resultado atual [nao verificado]. `turnos.py:1802-1833`, `BACKLOG.md:1919,2932`, `CORTES.md:3691-3707`.
- **O89 — JA FAZ.** Motor protege objetos com cópia rasa. Em 27/09, três passadas iguais, zero objetos alterados de 77, nenhuma mudança em 607 fechamentos. `motor_calculo_v2.py:2660-2693`, `RELATO-ARQUIVO.md:6706-6743`.
- **O93 — JA FAZ.** Duas origens curadas. Col616 14/09, 11,13 h reconhecidas como folga trabalhada, total mensal de 14,67 para 81,59 h. Juiz de vão já absorvido pela O280. `motor_calculo_v2.py:2879`, `turnos.py:255-311,393-404`, `RELATO-ARQUIVO.md:6261-6276`.

Sondas específicas, universo por competência, campos verificados, referências e ressalvas foram enviados ao coordenador. Medidas de 12/2026 e 01/2027 [nao medido]. Nenhuma dessas sete entradas abre obra independente.

## 01/01 15:35 · sessao 0ddaeba682c8 · - · - · origem=Ronald (tmux)

- **O28 — JA FAZ / LISTA AO DP.** A validação está na porta `app/ponto/services/ausencia.py:77` e `:2051`. A regra vigente de 30/12 exclui saída antecipada e atraso da falta integral, mantendo a rubrica 8069. Foram medidos 5 colaboradores, 887 minutos, em outubro a dezembro e zero em janeiro. O caso de 04/12, saída às 15h de jornada 08–17h, deve gerar 2h na 8069 e zero na 8792. Suspensão ainda usa SUPRIME no catálogo congelado, cabendo revisão cadastral. `app/docs/CORTES.md:4210`, `app/folha/export.py:130`, `app/ponto/catalogo/ausencias.py:89`.
- **O50(a) — LISTA AO DP.** Ainda há caminho latente de geração após desligamento mediante vínculo futuro ativo. `app/colaboradores/services/vinculo.py:963`, `app/ponto/portas/celula.py:1680`. Corte de 23/12 encerrou com 214 células de 4 colaboradores ao DP, sem construção. `app/docs/CORTES.md:1615`.
- **O50(b)(c) — JA FAZ parcialmente.** Juiz `esta_desligado`, selo AST e constraint de vigência presentes. Cobertura integral dos 260 leitores crus censados em 13/11 [nao verificado]. `app/colaboradores/services/desligamento.py:29`, `app/core/tests/test_selo_leitores_de_desligamento.py:186`, `app/escala/models.py:1308`.
- **O50(d) — JA FAZ.** Cascata encerra perguntas, disputas e chamados. Em 24/12, zero vivos novos em 409 controles. Passivo pertence à DESLIGADO-PORTA-DO-CHAMADO 2/2. `app/colaboradores/services/desligamento.py:245`, `app/docs/BACKLOG.md:749`.
- **TXT-RESCISAO-DOMINIO — JA FAZ.** Prévia, recusa motivada e emissão presentes. Registro de 29/12 aponta 173 desligados, 72 recusas. Exigência operacional da marca paga da 12 na empresa [nao verificado]. O veredito usa a competência da própria saída e a data inicial cadastrada. `app/docs/BACKLOG.md:1560`, `app/folha/views_rescisao.py:290`, `app/folha/services/rescisao_veredito.py:112`, `:191`.
- **O149 — JA FAZ / LISTA AO DP.** Restrição de vigência e lista nominal C1, com identificação do vínculo. Três casos históricos, resolução individual [nao verificado]. `app/escala/models.py:1308`, `app/escala/services/cadastro_realidade.py:330`.
- **O154 — JA FAZ.** Pesquisa pelo rótulo canônico e fallback numérico. Medição de 03/10, 310 modelos, `6x1` 73→130, `12x36` 42→125, `noturno` 3→48. `47` provado em fixture. `app/escala/views.py:601`.
- **O159 — JA FAZ / LISTA AO DP.** H06 removeu 720 fixo do nascimento. Falta nova sem minutos deriva da jornada. Positivos históricos continuam preservados e rateados. Medição antiga 90/1826 registros, 53 pessoas, 25 com desconto. `app/chamados/services/materializacao.py:1170`, `app/ponto/models.py:896`, `app/folha/export.py:99`, `app/docs/BACKLOG.md:1631`.
- **O167 — JA FAZ.** Os quatro registros usam `SoLeitura`, que veda inclusão, alteração, exclusão e deriva campos somente leitura do modelo. Selo existente. `app/core/admin.py:67`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`, `app/colaboradores/admin.py:58`, `:73`, `app/core/tests/test_admin_so_leitura.py:73`.

Sondas exatas, referências adicionais e ressalvas de competência foram transmitidas ao agente principal. Nenhuma execução de produção ou escrita foi realizada.

## 01/01 15:35 · sessao bd32837c8977 · - · - · origem=Ronald (tmux)

- **F1 — FECHAR, absorvida pela O30 F3.** Prévia, CSV e ZIP existem. PDF com imagens, seleção individual e filtro por posto continuam ausentes. O30-F3-CONSTRUIR permanece aberta. `app/docs/BACKLOG.md:1502,2722`; `app/relatorios/views.py:350-400`.
- **O27/O33/O156 — JA FAZ.** O156 preserva o badge da folha e imprime rodapé somando os minutos exibidos, incluindo a parcela de folga. Smoke de 18/12: 48 cartões, sete com folga, zero divergência. `app/docs/BACKLOG.md:1628`; `app/relatorios/pdf_espelho.py:448,618-620,698-706`. Janeiro em andamento termina ontem. `app/relatorios/cartao_pela_celula.py:41-43`.
- **O45 — JA FAZ.** Ambos leem `espelho_do_colab`; o cartão restringe as datas abertas às linhas impressas. `app/ponto/services/espelho.py:1401-1422`; `app/relatorios/pdf_espelho.py:239-255,289-299`.
- **O51b — JA FAZ.** Colunas de atraso e antecipada leem `DiaPago`, com arredondamento visual diferente entre PDF e tela. Divergência atual de produção [nao verificado]. `app/ponto/services/dia_pago.py:994-1019`; `app/templates/ponto/espelho.html:310-314`; `app/relatorios/pdf_espelho.py:548-559,629-632`.
- **O155 — ESPERA PALAVRA.** Contagem atual usa a grade e pode divergir de `CelulaDia.trabalha`. O aval de 17/12 condicionava a troca à limpeza das células posteriores à demissão, mas o corte de 23/12 remeteu 214 células de quatro pessoas ao DP. Autoriza retomar somente o contador, mantendo o passivo no DP? `app/ponto/services/dia_pago.py:386-418`; `app/ponto/services/fechamento.py:1339-1365`; `app/docs/BACKLOG.md:1627`; `app/docs/CORTES.md:707,1615`.
- **O162 — ESPERA PALAVRA.** Ambos os rótulos ainda têm o defeito: `12x36 12x36` e `dia unico ou em aberto`. A fatia da gaveta em 31/12 proíbe texto novo e código de `app/ponto`. Autoriza acrescentar os dois rótulos à fatia da gaveta? `app/colaboradores/views.py:1103-1114`; `app/templates/ponto/partials/painel_ausencia.html:159`; `app/docs/CORTES.md:4847-4871`.

Sondas individuais comunicadas ao agente principal. Produção em dezembro e janeiro [nao verificado].

## 01/01 15:35 · sessao ee206ebb39bf · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 3 | fila 11 | proximo: segunda volta do construtor | onde: app/ponto/views.py:274

**Bloqueios**

- **B1 — A confirmação ainda pode virar duas linhas.** A marca vence cinco minutos depois do início da confirmação. A janela da batida começa no horário colhido posteriormente pela triagem. Entre esses dois vencimentos, o mesmo pedido abre outra linha e pode receber `ja_registrada`. `app/ponto/views.py:275`, `app/ponto/services/triagem_batida.py:645,686`.
- A primeira confirmação, mesmo depois de cinco minutos, conserva o toque enquanto houver pendência. Duas abas simultâneas da mesma sessão com pendência também conservam. Depois do vencimento, a mesma página abre outra linha, comportamento expressamente confirmado pelo teste. `app/ponto/views.py:274-277`, `app/ponto/tests/test_livro_da_marcacao.py:188-190`.
- Sair e entrar novamente perde a marca da sessão. Reenviar a confirmação com CSRF válido abre outra linha para o pedido original. Reprodução completa [nao verificado]. `app/core/views.py:90`, `app/ponto/views.py:276`, `app/templates/ponto/triagem/turno_confirmar.html:8-13`.

- **B2 — A hora da batida mudou.** Colher `agora` antes do livro resolveu a demora artificial testada, mas antecipou também a hora em relação à leitura do corpo e às verificações anteriores da BASE. Um relógio de aparelho situado entre a captura nova e a antiga passa de hora válida para hora futura, mudando o timestamp efetivo. `app/api/views_core.py:401,519`, `app/api/views.py:423,540`, `app/api/hora_do_aparelho.py:141-153`.
- Isso pode mudar minuto, janela de repetição e timestamp devolvido. No navegador, a espera pelo INSERT continua anterior à captura de `agora`, podendo deslocar a batida e sua triagem. `app/api/views_core.py:540,816`, `app/ponto/views.py:277,289`, `app/ponto/services/triagem_batida.py:645`. Reprodução temporal [nao verificado].

- **B3 — Mesmo timestamp em duas chaves.** O valor JSON numérico `0` vira `hora_aparelho='0'` com `hora_lida=None`. Reenviado como texto `"0"`, vira epoch de 1970. As restrições são distintas e admitem as duas linhas. A janela de 48 horas não limita o livro. `app/api/hora_do_aparelho.py:75-80,107-121`, `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:132-136`. Reprodução no banco [nao verificado].

**O que fechou na volta**

- TRUNCATE recusado fora do banco de ensaio. UPDATE e DELETE continuam recusados pelo ORM e SQL. `bulk_update` passa pelo mesmo gatilho. `app/ponto/migrations/0084_livro_da_marcacao.py:5-8,40-46`, `app/ponto/tests/test_livro_da_marcacao.py:213-241`.
- Confirmação sucessiva imediata e captura da hora antes do livro passaram nos casos executados. Restam B1 e B2. `app/ponto/tests/test_livro_da_marcacao.py:130-143,172-190`.
- Férias, desligado, situação inválida, repetido, oposto colado, ISO/epoch e duas chegadas sem hora passaram. A chave única protege também entre processos. Teste simultâneo específico [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:79-128`, `app/ponto/models.py:132-136`.
- As constantes preservam as portas e a paridade das funções. `app/api/views.py:25,424`, `app/api/views_core.py:16,402`.
- Placar fornecido: 716 testes nas cinco curas, um pulado. Os 28 defeitos plantados foram apanhados, incluindo o de paridade. `x_5_placar.txt:1-33` (anexo). [nao verificado]

**Fila**

- **F1 — Portas anteriores à função.** Além dos portões já destinados à parte 3, a credencial JWT revogada pode recusar um usuário já localizado. O limitador interno poupa as rotas críticas. A fila PWA reenvia a hora original pela API. A porta aposentada devolve 410. Uso residual e limites externos [nao verificado]. `app/api/credencial.py:190-202`, `app/core/service_class.py:16,70`, `app/static/pwa.js:153-187`, `app/ponto/views.py:439-449`.
- **F2 — Dois toques reunidos.** Relógio parado, mesma precisão temporal e horas ilegíveis com os mesmos primeiros 64 caracteres colidem pela chave aprovada. `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:132-136`.
- **F3 — Corpo e foto.** JSON malfeito preservou 400 e 403 na prova. JSON não dicionário continua alcançando o `.get` original. Corpo cortado, multipart, igualdade integral da foto e limites de tamanho [nao verificado]. `app/ponto/livro_marcacao.py:40-46`, `app/api/views_core.py:430-436`, `app/ponto/tests/test_livro_da_marcacao.py:152-162`.
- **F4 — Transação externa.** O atomic interno isola erros do INSERT, mas uma reversão externa também desfaz o toque. Ocorrência em produção [nao verificado]. `app/ponto/livro_marcacao.py:36-37`.
- **F5 — Exclusões e restauração.** IDs inteiros evitam cascata pelo livro. A reversão da migration remove a tabela. Ensaio de restauração com o gatilho e rotinas reais de mesclagem [nao verificado]. `app/ponto/models.py:121-122`, `app/ponto/migrations/0084_livro_da_marcacao.py:14,49-54`, `bin/sombra.sh:350-359`.
- **F6 — Falha e custo.** INSERT quebrado preservou a batida nas três portas e registrou ERROR. Três consultas comprovadas. O INSERT pode esperar pela transação concorrente. Tabela ausente, duração da trava e limite de 20 ms [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:192-211,243-255`, `app/ponto/livro_marcacao.py:36-37`.
- **F7 — Contagens.** Um toque pode explicar várias batidas, ocultando faltas. Uma confirmação após 14 horas pode gerar falta aparente. Motivos usam o cadastro atual. São consultas em conjunto, mas o recorte diário não tem índice próprio de chegada. Custo com 30 mil batidas [nao verificado]. `app/ponto/livro_marcacao.py:62-87`, `app/ponto/models.py:138`.
- **F8 — Dado pessoal.** A linha possui IDs internos e canal. O campo de hora aceita texto arbitrário. A exceção inteira vai ao log com o ID do colaborador. Conteúdo pessoal efetivamente registrado [nao verificado]. `app/ponto/livro_marcacao.py:26-34`, `app/core/observ.py:73-91`.
- **F9 — Subida e volta.** A migration precede o HUP. Processos velhos ainda podem receber toques sem registrá-los durante a transição. Reverter apenas o código conserva a tabela. Ensaio efetivo de subida e volta [nao verificado]. `bin/deploy.sh:295,338`, `app/ponto/migrations/0084_livro_da_marcacao.py:14`.
- **F10 — Vigia.** Primeira meia-noite local após a migration comprovada na pista. Nesta peça as contagens ainda não chegam ao carimbo. Quando chegarem, o ESTADO comparará o censo com o esperado. Primeiro dia inteiro e aviso de sete dias [nao verificado]. `app/ponto/livro_marcacao.py:56-58`, `app/ponto/tests/test_livro_da_marcacao.py:298-305`, `app/chamados/management/commands/vigiar_fio_morto.py:288-314`, `bin/fio_estado.py:125-126`.
- **F11 — Teto e proibidos.** Pelo diff fornecido, 195 linhas de produto e 306 de teste. Dentro de 200/320. Nenhuma alteração nos arquivos proibidos aparece na peça anexada. Numstat contra o pai [nao verificado], pois a cópia não contém metadados Git. `x_1_peca.patch:1` (anexo), `x_2_construtor.md` (anexo). [nao verificado]

Produção, banco e logs [nao verificado].

## 01/01 15:35 · sessao 5e8250d8d083 · DESCARTADAS-SEM-LEITOR · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir publicação no ESTADO | onde: bin/fio_estado.py:191

1. **Número:** relógio adiantado, 47 horas, 48 horas exatas, retratada e competência entregue ficam fora. Três dias de atraso em competência aberta contam. Provado pelo placar e pelo teste em app/chamados/tests/test_batida_atrasada_no_vigia.py:18.
   - Sem hora do aparelho, a comparação SQL exclui a linha. app/chamados/services/vigia_fio.py:868.
   - Entrega revogada volta a contar. app/folha/export.py:766.
   - Empresa sem corte informado usa 21. app/ponto/janelas.py:62.
   - Na virada da competência e na saída da madrugada, prevalece o dia do turno reconhecido pelo juiz. app/ponto/turnos.py:3248, app/chamados/services/vigia_fio.py:871.

2. **None:** nenhuma batida apurável do recorte deve recebê-lo em uma leitura estável. O mapa começa com o dia civil de cada batida e recebe o dia do turno quando reclamado. Se vier None, `not None` inclui a batida. app/ponto/turnos.py:3250, app/chamados/services/vigia_fio.py:853,871.

3. **Custo:** uma consulta seleciona o recorte no banco, mais 3–4 consultas por batida candidata, 1–2 por competência distinta e até uma contagem final. Para 12 candidatas, até 74 consultas pela cadeia examinada. app/ponto/turnos.py:3301,3345,3358, app/escala/alimentacao.py:162, app/folha/models.py:305.
   - **Fila 1:** o histórico completo da pessoa é recarregado por candidata. O custo cresce com o recorte e com os históricos. Tempo real e plano SQL [nao verificado]. app/ponto/turnos.py:3301.

4. **ESTADO:** número positivo aparece em FORA DO ESPERADO. Zero fica registrado no carimbo e implícito no ESTADO. Cumpre a publicação pela convenção atual. **Fila 2:** tornar o zero explícito. bin/fio_estado.py:125,191.
   - Sem alarme novo, sem mudança no código de saída e sem identificação pessoal na nova saída ou no carimbo. app/chamados/management/commands/vigiar_fio_morto.py:88,256,304,325.

5. **Imports:** direção A16 respeitada. Os dois nomes de `ponto.turnos` existem na cópia. O módulo `hora_do_aparelho` carrega somente dependências padrão e Django no topo, sem ciclo novo identificado. app/chamados/services/vigia_fio.py:139,867, app/api/hora_do_aparelho.py:56, app/ponto/turnos.py:3126,3213. Versão efetivamente no ar [nao verificado].

6. **Dublês:** ambos executam o `handle` verdadeiro com o nome novo dublado. app/chamados/tests/test_e4a2_c5_memoria.py:132,139, app/core/tests/test_fio_mudo_placar.py:132,138,150.
   - Quatro pistas verdes e nove defeitos plantados pegos. Nenhum escape no placar. x_5_placar.txt:1–13.
   - **Fila 3:** d8 caiu pela catraca. Prova numérica específica do contador na virada e na revogação [nao verificado]. x_5_placar.txt:12.

7. **Teto:** anexo soma 15/15 linhas de produto e 25/25 de teste. Nenhuma alteração proibida aparece no patch fornecido. **Fila 4:** a cópia não possui metadados Git, portanto o numstat contra o pai e o teto de colunas independente ficam [nao verificado]. [nao verificado]

Número real das competências ainda abertas e publicação efetiva em produção [nao verificado].

## 01/01 15:34 · sessao 8bafffb319b1 · - · - · origem=Ronald (tmux)

- **O38 (a) JA FAZ.** Pouso de 21/12 às 03:55. A recusa apresenta o motivo e escolhas sem batida informam que nenhuma marcação foi criada. `app/docs/BACKLOG.md:1518`, `app/chamados/services/validacao.py:933–968`, `app/chamados/services/acoes_disputa.py:59–77`. Teste comprova ausência de Batida e mensagem correta em `app/chamados/tests/test_validar_diz_o_seu.py:107–123`.
- **O38 (b) JA FAZ o aviso de validação pendente.** O marco aparece, o PK consta no identificador HTML e o motivo do bloqueio é mostrado. Exibição literal do PK ao usuário [nao verificado]. `app/templates/chamados/partials/_pergunta_card.html:24–54`.
- **O38 (c) FECHAR.** O corte MOTOR-14-VOLTA, registrado 21/12 às 01:50, autorizou uma única volta para frase e teste e proibiu abrir fatia 2. `app/docs/CORTES.md:1209`.
- **O47 JA FAZ para requisição autenticada.** O middleware entrega IP e usuário ao escritor único mesmo quando serviços não recebem `request`. A sonda histórica de 272/693 precisa ser repetida, classificando o ator do sistema separadamente. Resíduo confirmado vai à O43. `app/core/middleware.py:85–110`, `app/core/observ.py:94–152`, `app/core/tests/test_trilha_com_contexto.py:57–60`, `app/docs/BACKLOG.md:1527`.
- **O181 JA FAZ.** Fechada 13/12 às 18:03, 2.857 linhas nominais registradas. INFO de `ponto` aponta para `ponto.log`, com ambos os eventos ainda emitidos. A contagem de dias históricos únicos é [nao verificado], pois o logger guarda quantidades de dias/períodos, sem suas datas. `app/docs/BACKLOG.md:1655`, `app/config/settings/saas.py:160–181`, `app/ponto/services/fechamento.py:1100`, `app/ponto/services/fechamento.py:1273`.

Nenhum desses três itens abre obra independente. Contagens de dezembro e janeiro [nao medido].

## 01/01 15:31 · sessao d56e9313a45f · ENTRADA-LOTE36-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1468

O128 já tem consumidor. O lote seletivo de HE continua faltando. A procedência das marcações perdeu apresentação no espelho. Restam 23 derivações de dia declaradas. Nenhuma justifica abrir obra independente agora. `app/templates/escala/_tipos_resultado.html:3`, `app/templates/ponto/gestao_he.html:213`, `app/templates/ponto/espelho.html:248`, `app/ponto/tests/test_contract_no_batida_date.py:173-339`.

O anexo físico `x_1_linhas.md` estava ausente. Conferi as 19 linhas fornecidas contra `app/docs/BACKLOG.md`. A confirmação Git do hash ficou [nao verificado]. Produção atual [nao medido].

### Conferência das 19 linhas

- **1410 O128.** Já faz. A view entrega `quadros_barra` e o template inclui `_tipos_resultado`, que instala a barra. A volta está registrada em `app/docs/RELATO-ARQUIVO.md:50640`. Smoke atual [nao verificado]. `app/escala/views.py:490`, `app/templates/escala/tipos_lista.html:10`, `app/templates/escala/_tipos_resultado.html:3`.
- **1412 O126.** Fechada. Os três leitores recebem três valores. Em 03/10, cron das 07:12 cairia com erro de desempacotamento; tela teve zero requisições afetadas. O problema de aridade acabou. `app/ponto/services/flip_auto.py:211,225,300`, `app/docs/BACKLOG.md:1412`.
- **1414 O130.** No ar desde 04/10 10:02. Exemplo do compositor: em vez de “Em aberto”, “Em aberto (falta saída 19:00)”. Quando o marco é desconhecido, mantém a frase curta. Medidos 621 dias inicialmente e 2.405/16.161 após o ato. `app/ponto/services/dia_decidido.py:89,242`, `app/ponto/services/espelho.py:335`, `app/docs/BACKLOG.md:1414`.
- **1437 O113 A/B/C.** Fechada. Em 02/10 08:45, 130/390/2.150 consultas passaram a 13/13/12; turno 139 contra 37 passou a 144 contra 144; justificativas 31 repetidas passaram a 31 na soma. O lote lê o juiz, recorta adesão e justificativas, pagina IDs. `app/colaboradores/services/situacional.py:170,180,210,258`, `app/colaboradores/views.py:3148`, `app/core/management/commands/lavrar_placar_situacional.py:71-78`.
- **1448 O102.** Fechada em 30/09 22:3x. Ícone de 16px sobre texto de 9px passou a 10px. Espelho e calendário leem o partial; PDF imprime texto. Arquivo comum à aparência: CSS. `app/static/css/hasner-ponto.css:661-663`, `app/templates/core/_relogio_riscado.html:15`.
- **1453 O1.** (1) PDF lê o dia do espelho; caso histórico col788, 21/09 14:53, pertencia a 20/09. (2) Cartão/TXT mediu zero nas duas competências antigas. (3) Hoje existem **23 sítios J**, 14 no motor v2 destinados à O280 e nove restantes. (4) A porta exige carimbo zero e recusa medida divergente. A tentativa de emendar essa regra em 22/12 foi revogada no mesmo dia. `app/relatorios/pdf_espelho.py:245-259`, `app/docs/CORTES.md:692,1522`, `app/ponto/tests/test_contract_no_batida_date.py:173-339`, `app/folha/porta_export.py:1377-1414`.
- **1454 O2.** Fechada. Exemplo pela regra e código em 01/01/2027: final 31/12 aceito, final 01/01 recusado. Avulso e lote consultam a mesma função. `_F6` encerrado conforme registro. `app/relatorios/services.py:15-45`, `app/relatorios/views.py:1153,1254`, `app/docs/BACKLOG.md:1454`.
- **1458 O6.** Já faz. Col712, 07/09 06:56, batida 93752, retratada 23/09 10:58. Porta exige motivo cadastrado e permissão nos dois atos; desfazer em sete dias. Três retratações humanas e um desfazer registrados historicamente. Hoje é ato do admin. Cruza o livro dos toques em `app/ponto/views.py:3545`. `app/ponto/services/retratar_humano.py:140-218`, `app/docs/BACKLOG.md:1458`.
- **1459 O7.** (1) Medição fechada: col857 tinha 22 E/24 S, contra 57 E/9 S do col923. Remedição encontrou três pessoas. (2) Sete marcas antigas tinham pergunta de origem. **Saldo de apresentação:** o serviço fornece procedência, porém o espelho `ponto/espelho.html` imprime horário sem ela; o PDF ainda corta observações em 120 caracteres. Horários individuais das sete [nao verificado]. Caso de dado vai ao DP; apresentação cruza AEJ e calendário. `app/docs/RELATO-ARQUIVO.md:31295-31299`, `app/ponto/services/espelho.py:789-792`, `app/templates/ponto/espelho.html:248-272`, `app/relatorios/pdf_espelho.py:673-681`.
- **1461 O9.** Absorvida em grande parte. PDF usa `espelho_do_colab`, inclusive rubricas e palavra do dia. Lote agora é job; antes, 14 minutos na requisição. Ainda consulta `turnos_do_colab` separadamente e o comparador existente testa minutos e abertura, sem cobrir toda a igualdade pedida. Histórico: zero em seis combinações, 341 pessoas. A dívida de espelho cruza AEJ e O280. `app/relatorios/pdf_espelho.py:245-259,628-641`, `app/relatorios/views.py:1284-1312`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:73-109`, `app/docs/BACKLOG.md:1461`.
- **1492 O14.** No ar desde 01/10 15:03. API usa o dia do juiz para cada PK e lê status lavrado. Saíram 1.349 avisos falsos em 126/368 pessoas, entraram 21 corretos. Smoke do celular [nao verificado]. Cruza ESMERIL-V2 e livro em `app/api/views.py:1460-1509`. `app/docs/BACKLOG.md:1492`.
- **1493 O15.** Já faz, lista ao DP. Em 24/09, 292 dias de 23 pessoas; pautas 678/679/680. Classificação, pessoas, dias e orientação saem do passivo real. `app/ponto/services/dias_em_aberto.py:77-134`, `app/pautas/management/commands/pauta_dia_em_aberto.py:46-98`.
- **1497 O19.** Servidor corrigido; log antes do parse, recusa explicada e corpo incompleto identificado. App superado pelo smoke de 16/11 14:59:45, HTTP 200, 2,3 MB, um aparelho. Falha anterior do col878 em 24/09 10:2x. Outros aparelhos [nao verificado]. Cruza ESMERIL-V2 em `app/api/views.py:1701-1780` e `app/api/corpo_recebido.py`. `app/docs/BACKLOG.md:1497`.
- **1500 O22.** Já faz. Reverter rejeição exige motivo e usa escritor único. Com documento retorna a `aguardando_decisao`; sem documento, `aguardando_documento`. Medidos 55 rejeitadas tocando competência 10 e zero cobrindo dia. Cruza gaveta da ausência e livro em `app/templates/ponto/partials/painel_ausencia.html:328` e `app/ponto/views.py:2781`. `app/ponto/services/ausencia.py:1543-1608`, `app/docs/RELATO-ARQUIVO.md:31316`.
- **1482 UI-RESPOSTA.** Fechada com smoke 09/10. Col267, chamado 8954, cinco respostas apagadas 50 minutos depois em 28/09. Col290, 30/09, resposta 19:07 contra marco 19:00: sete minutos, dentro da tolerância de dez. Hoje ambas as cascas leem a frase e o Reabrir anuncia quantidade. Cruza regra de pontualidade da O280 através de `app/chamados/juizes.py:2218`. `app/chamados/rotulos.py:114-155`, `app/templates/chamados/partials/modal_fio.html:288,412`, `app/templates/chamados/partials/_pergunta_card.html:106`, `app/docs/BACKLOG.md:1482`.
- **1467 GESTÃO-HE-FATIA-1.** Já faz calendário e autorização individual. Col616 comp 09 tinha 13 decisões. Seleção múltipla continua faltando; autorização por período existe com prévia. `app/templates/ponto/gestao_he.html:200-216,261-295`, `app/ponto/services/autorizacao_he_periodo.py:256-277`.
- **1468 GESTÃO-HE-FATIA-2.** (1) Barra seletiva ausente. (2) Selos continuam pulados. (3) Limite já existe, default 15, recusa automática com trilha. (a) `?dono=` funciona, controle visual ausente. (b) Cadastro tem gesto no Django Admin, via `EmpresaAdminForm` e `atualizar_empresa`. (c) Quatro leituras do limite em `ponto/views.py`, juiz da comparação único. Exemplo pela regra: duas pontas de oito minutos somam 16, acima de 15, pertencem ao admin. Quantas pessoas ainda precisam marcar dias [nao medido]. `app/ponto/views.py:603,673,819,958-968`, `app/templates/ponto/gestao_he.html:213`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:102,174`, `app/colaboradores/admin.py:9-44`, `app/ponto/portas/he.py:306-326`.
- **1489 COL369.** Medição fechada, cura de dado pendente. 26/09 e 27/09, pausas de 73 e 64 minutos, geraram 60 minutos de intra indevida cada. A inversão explicou 2,29h trabalhadas das 5,07h. Horários desses dois dias [nao verificado]. A lei posterior destina tipo trocado à lista do DP; O280 recebe casos de cálculo. `app/docs/BACKLOG.md:1489`, `app/docs/CORTES.md:3691-3702`, `app/ponto/motor_calculo_v2.py:595-634`.
- **1386 REABERTURA-RECUSADA-DEDUP.** Cancelada em 01/11 19:35 e arquivada 18/12. Veto do dia já deduplica. Outros ramos ainda gravam a cada recusa. Dano a pessoa ou dinheiro [nao verificado]. `app/chamados/models.py:1273-1294,1504-1534`, `app/docs/RELATO-ARQUIVO.md:48103`, `app/docs/CORTES.md:1094`.

### Sondas de produção, somente leitura, propostas e não executadas

Usar `(mes,ano)=(12,2026),(1,2027)`, por empresa, `ini,fim=janela_fechamento(mes,ano,empresa)`. Para cartão, `fim_apurado=min(fim,hoje-1 dia)`. Contagem `N(pares)=(len({p for p,d in pares}),len(set(pares)))`, pessoas e pessoa-dias. `app/ponto/janelas.py:66`, `app/relatorios/services.py:35-45`.

Em cada empresa, `Colaborador.objects.filter(empresa=empresa)`; para universo TXT, `classificar_export(empresa,mes,ano)` com `status=='entra'`, incluindo retenção HE quando o contador correspondente a inclui. `esp=espelho_do_colab(c,hoje,ini,fim,agora=agora,periodo_exato=True)`; `pdf=_coletar_dados_espelho(c,ini,fim,agora=agora,hoje=hoje)`. Todos os resultados 12/01 abaixo [nao medido]. `app/colaboradores/models.py:285-313`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:44-68`.

| Item | Consulta ou sonda mínima |
|---|---|
| O128 | `N(CelulaDia.objects.filter(colaborador__empresa=empresa,data__range=(ini,fim_apurado),escala_geradora__isnull=False).values_list('colaborador_id','data'))` mede universo. Defeito visual exige render da rota. `app/escala/models.py:1980-1997` |
| O126 | `avaliar_fila(dias=(agora.date()-ini).days+1,agora=agora)`; `N((i['cid'],i['dia']) for i in itens if ini<=i['dia']<=fim_apurado)`. Conta fila atual; simulação em memória. `app/ponto/services/flip_auto.py:258-331`, `app/ponto/services/simular_dia.py:27` |
| O130 | `N((c.pk,d['data']) for d in esp['dias'] if d['veredito_dia']=='em_aberto' and frase_do_que_falta(d['falta_marcos']) and d['palavra_dia']=='Em aberto')`. `app/ponto/services/espelho.py:304-336,892` |
| O113 A/B | Para cada dia já ocorrido, 08:45 local, comparar `turnos_abertos_de(colabs,t)` e `turno_aberto_de(c,t)`; `N` da diferença simétrica. Medir consultas com `montar_situacional` em páginas 30/100. Placar guardado tem uma linha por empresa; histórico de consultas [nao verificado]. `app/ponto/turnos.py:2461-2503`, `app/core/models.py:450-486` |
| O113 C | `N(Justificativa.objects.filter(colaborador__empresa=empresa,status='pendente',data_turno__range=(ini,fim_apurado)).values_list('colaborador_id','data_turno'))`; comparar somas de `justif_pend` por recorte. `app/ponto/models.py:141-168`, `app/colaboradores/services/situacional.py:180,258` |
| O102 | `N((c.pk,d['data']) for d in esp['dias'] if d['he_fora_da_janela'])` mede exposição; comprimento do ícone exige render. `app/ponto/services/espelho.py:845`, `app/static/css/hasner-ponto.css:662` |
| O1(1), O9, O14 | `mapa=dia_das_batidas(c,ini,fim_apurado)`. Comparar conjuntos `(b.pk,b.tipo,d['data'])` de PDF/espelho e mapa de PK/dia usado no aplicativo. Contar diferenças por `N`; comparar também `palavra_dia`, `rubricas`, `realizado_aberto` dos dois dicts, incluindo datas ausentes. `app/ponto/turnos.py:3170`, `app/api/views.py:1470-1485`, `app/ponto/services/espelho.py:880,958` |
| O1(2),(4) | `cartao_x_txt_divergentes --mes M --ano A --ids`; `pdf_x_espelho_divergentes --mes M --ano A --ids`; consultar `estado_da_porta(empresa,M,A)`. O TXT mensal não identifica sozinho o dia divergente. `N` diário pela comparação acima. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:63-76`, `app/folha/porta_export.py:1377` |
| O1(3) | Censo estático `J` de `REGISTRO`, contando os ordinais: 23. Para impacto, comparação por pessoa-dia das autoridades acima; os 23 sítios não equivalem a 23 pessoas. `app/ponto/tests/test_contract_no_batida_date.py:392-409` |
| O2 | `RegistroPDFAuditavel.objects.filter(tipo='espelho_livre',filtros_json__origem='avulso',data_fim__range=(ini,fim))`; contar pares `(r.colaborador_id,r.data_fim)` quando `recusa_por_data_final(r.data_fim,localtime(r.gerado_em).date())` não for vazia. Lote: `LoteEspelho.objects.filter(mes=M,ano=A)` e mesma guarda para `data_fim` declarada, usando `criado_em`. Tentativas recusadas [nao verificado]. `app/relatorios/models.py:48-57,116-140`, `app/relatorios/services.py:101-115` |
| O6 | `Batida.objects.filter(pk__in=dia_das_batidas(c,ini,fim_apurado),retratada_em__isnull=False)`; cruzar `LogAuditoria.objects.filter(modelo='Batida',acao__in=['retratar_batida_admin','desfazer_retratacao_batida'])` por `objeto_id`, contar dias das marcas pelo juiz. Necessidade de retratar demanda decisão humana. `app/ponto/models.py:27-59`, `app/core/models.py:349-370`, `app/ponto/services/retratar_humano.py:26-28` |
| O7 | `bs=Batida.objects.filter(pk__in=dia_das_batidas(c,ini,fim_apurado)).exclude(origem='app')`; `procedencia(bs)`; `N((c.pk,mapa[b.pk]) for b in bs)` e estratos por `pergunta_origem_id`, carimbo e autor devolvidos. Censo E/S com a mesma janela, mínimo dez marcas, razão ≥3. `app/ponto/services/procedencia_batida.py:34-90` |
| O15 | `passivo_da_competencia(empresa,M,A,limite=10)` devolve `colabs`, `dias`, `por_classe`, `top`. `app/ponto/services/dias_em_aberto.py:77-134` |
| O19 | `LogAuditoria.objects.filter(acao='ausencia_recusa_avisada',modelo='Colaborador')`, pares de `objeto_id` e `valor_depois['data']` na competência. Cobre recusas avisadas de sobreposição. Para falha de câmera sem POST, contagem impossível pelo banco [nao verificado]. `app/api/views.py:1858,1914-1955` |
| O22 | `Ausencia.objects.filter(colaborador=c,status='rejeitada',data__lte=fim_apurado)`; expandir com `dias_da_ausencia(a.tipo,a.data,a.data_fim,ini,fim_apurado)`, contar `N` das rejeitadas e das indevidamente devolvidas por `cobertura_ausencia_periodo(c,ini,fim_apurado,para='folha'/'cobranca')`. `app/ponto/models.py:753-819`, `app/ponto/turnos.py:3001,3056` |
| UI-RESPOSTA | `PerguntaDisputa.objects.filter(colaborador__empresa=empresa,data_evento__range=(ini,fim_apurado),tipo_resposta__in=['hora','data_hora'])`; classificar respostas vigentes com `leitura_da_resposta(p)` e contar `N((p.colaborador_id,p.data_evento))` por direção/consequência. Quantidade corrigível: `perguntas_corrigiveis(p.disputa).count()`. `app/chamados/models.py:3051-3081`, `app/chamados/juizes.py:1989`, `app/chamados/templatetags/chamados_tags.py:171` |
| HE 1467/1468 | `retrato,_=he_pendente_lavrado.ler(empresa,M,A)`; `vis=enriquecer(retrato,limite=empresa.limite_decisao_he_min,dono='admin',estado='sem_decisao')`; `N((c['colab'],d['data']) for c in vis['colabs'] for d in c['dias'] if ini.isoformat()<=d['data']<=fim_apurado.isoformat())`. Repetir `dono='sistema'`; conferir `DecisaoHE.objects.filter(colaborador__empresa=empresa,data__range=(ini,fim_apurado),revogada_em__isnull=True)` por origem. Cadastro: `Empresa.objects.values('pk','limite_decisao_he_min','janela_he_piso_min','janela_he_teto_min','janela_he_saida_teto_min')`. `app/ponto/services/he_pendente_lavrado.py:313`, `app/ponto/services/gestao_he.py:234,250-328`, `app/ponto/models.py:1357-1398`, `app/colaboradores/models.py:70-108` |
| COL369 | Para cada dia do `mapa` do juiz, ordenar marcas apuráveis por `timestamp`, selecionar sequência `ESSE` e intervalo entre a segunda e terceira maior que o declarado no DNA de `CelulaDia`. Usar `_marcos_do_dia(c,d)[2]` para a pausa. Contar `N` dos candidatos e confrontar `DiaPago.objects.filter(colaborador=c,data=d,versao='motor')` com a regra e ata (`periodos_do_dia`). Valor errado confirmado exige leitura do caso. `app/ponto/models.py:27-59,320-344`, `app/ponto/services/veredito_celula.py:29-55`, `app/ponto/juiz_batida.py:225-263` |
| DEDUP | `LogAuditoria.objects.filter(acao='reabertura_recusada',modelo='ChamadoColaborador').values('objeto_id','descricao','criado_em__date').annotate(n=Count('pk')).filter(n__gt=1)`; associar `ChamadoColaborador.pk`, `colaborador_id`, `celula.data`. Datas sem célula [nao verificado]. `app/core/models.py:349-370`, `app/chamados/models.py:52-66` |

### Cortes, cruzamentos e tetos

- **HE:** ordem de 01/10 20:5x segura barra e limite até a troca S5b; texto original separado no CORTES [nao verificado]. O motor novo ainda depende da fatia 12 para pagar. Barra e filtro cruzam `app/ponto/views.py` com o livro. **Ronald, libera agora a seleção de dias e filtro de dono, usando a prévia por rubrica da O214?** `app/docs/BACKLOG.md:1468,1785`, `app/docs/CORTES.md:3927-3938`.
- **Dia da batida:** corte DIA-FECHA-PELO-CADASTRO de 29/12 01:45 congela sobra estrutural, manda escala e tipo à lista e guarda casos para O280. **Ronald, libera os nove sítios restantes do juiz do dia?** `app/docs/CORTES.md:3691-3708`.
- **AEJ:** corte 31/12 18:49 autoriza dossiê e dois textos, construção só com outra palavra. **Ronald, inclui a procedência completa e a coerência do espelho na próxima fatia AEJ?** `app/docs/CORTES.md:4950-4970`.
- Teto novo **zero voltas** para fechados, cadastro, listas e esperas. Fatias da dona só dentro do aval dela. Tocar v2, competência exportada, dado de escala/vínculo, migration ou retipagem em lote exige `!`. `CLAUDE.md:123-139,279-283`, `app/docs/LEIS.md:67,127`, `app/docs/CORTES.md:3705`.

### Fecho

| Linha | Item | Saída | Motivo | Prova |
|---:|---|---|---|---|
| 1410 | O128 | JA FAZ | Barra tem consumidor | `app/templates/escala/_tipos_resultado.html:3` |
| 1412 | O126 | JA FAZ | Aridade corrigida | `app/ponto/services/flip_auto.py:300` |
| 1414 | O130 | JA FAZ | Palavra composta na fonte | `app/ponto/services/dia_decidido.py:242` |
| 1437 | A | JA FAZ | Lote e paginação corrigidos | `app/colaboradores/services/situacional.py:210` |
| 1437 | B | JA FAZ | Soma pelo juiz | `app/core/management/commands/lavrar_placar_situacional.py:71` |
| 1437 | C | JA FAZ | Justificativas por recorte | `app/colaboradores/services/situacional.py:259` |
| 1448 | O102 | JA FAZ | Ícone próprio de 10px | `app/static/css/hasner-ponto.css:662` |
| 1453 | 1, 2 | JA FAZ | Espelho comum e contador existente | `app/relatorios/pdf_espelho.py:245` |
| 1453 | 3, motor | FATIA DE O280 | Quatorze sítios destinados à troca | `app/docs/BACKLOG.md:1951` |
| 1453 | 3, saldo | ESPERA PALAVRA | Nove sítios congelados | `app/docs/CORTES.md:3700` |
| 1453 | 4 | JA FAZ | Porta recusa carimbo divergente | `app/folha/porta_export.py:1410` |
| 1454 | O2 | JA FAZ | Guarda compartilhada | `app/relatorios/services.py:15` |
| 1458 | O6 | JA FAZ | Porta humana existente | `app/ponto/services/retratar_humano.py:159` |
| 1459 | 1, 2 dados | LISTA AO DP | Conferir marcas e lastro | `app/docs/CORTES.md:3697` |
| 1459 | Procedência | ESPERA PALAVRA | Saldo do espelho cruza AEJ | `app/templates/ponto/espelho.html:248` |
| 1461 | Fonte e lote | JA FAZ | Espelho comum e job | `app/relatorios/views.py:1292` |
| 1461 | Selos e resíduo | ESPERA PALAVRA | Coerência integral ainda sem prova | `app/docs/CORTES.md:4965-4968` |
| 1492 | O14 | JA FAZ | API lê dia julgado | `app/api/views.py:1461` |
| 1493 | O15 | LISTA AO DP | Pauta existente | `app/ponto/services/dias_em_aberto.py:77` |
| 1497 | Servidor | JA FAZ | Recusas explicadas | `app/api/views.py:1914` |
| 1497 | App | FECHAR | Smoke superou erro relatado | `app/docs/BACKLOG.md:1497` |
| 1500 | O22 | JA FAZ | Rejeição reversível com trilha | `app/ponto/services/ausencia.py:1543` |
| 1482 | UI-RESPOSTA | JA FAZ | Frase e confirmação comuns | `app/templates/chamados/partials/modal_fio.html:412` |
| 1467 | Fatia 1 | JA FAZ | Calendário decide dia individual | `app/templates/ponto/gestao_he.html:261` |
| 1468 | 1, 2, a | ESPERA PALAVRA | Seleção e filtro aguardam troca | `app/docs/BACKLOG.md:1468` |
| 1468 | 3, b | JA FAZ | Limite e cadastro disponíveis | `app/colaboradores/admin.py:9-44` |
| 1468 | c | FECHAR | Comparação centralizada, dano não demonstrado | `app/ponto/portas/he.py:306` |
| 1489 | Medição | FECHAR | Escopo de medição cumprido | `app/docs/BACKLOG.md:1489` |
| 1489 | Correção | LISTA AO DP | Marca invertida recebe tratamento cadastral | `

[truncado em 20000 de 20384 caracteres]

## 01/01 15:29 · sessao ded8a271772c · ENTRADA-LOTE35-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/turnos.py:2069

**ENTRADA-LOTE35-0101 — 01/01/2027**

O anexo foi lido do texto fornecido. `x_1_linhas.md` não existe na cópia. O hash Git não pôde ser conferido [nao verificado].

A O280 ainda é diagnóstico. Quem paga é o motor atual. Dos 23 pontos restantes da DIA-DA-BATIDA-JUIZ-UNICO, 17 pertencem à troca pela O280 e seis aguardam Ronald. `app/docs/CORTES.md:3746-3753`.

Aplicam-se a estratificação, o limite de dez colaboradores e a exigência de teto por obra. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1045`, `app/docs/CORTES.md:1208`. Todas as medidas atuais da 12/2026 e 01/2027 estão **[nao medido]**.

### Consultas comuns, exclusivamente de leitura

- Para cada `(m,a) in [(12,2026),(1,2027)]`, usar `U=universo_da_competencia(m,a)` e, por colaborador `c`, `i,f=janela_fechamento(m,a,c.empresa)`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`.
- `D(v)={(x.colaborador_id,x.data):x for x in DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao=v)}`. Para qualquer conjunto de chaves `S`, contar pessoas `len({c for c,d in S})` e dias `len(S)`. `app/ponto/models.py:320-348`.
- `A=autoridade_do_periodo(c,i,f,competencia=(a,m))`, `R=A.resultado`, `P=R.periodos+R.periodos_ft`. Agrupar períodos por `R.dia_da_jornada[id(p)]`, respeitando a janela e o encerramento do dia. Mapa ausente fica separado. `app/ponto/services/espelho.py:997-1057`, `app/ponto/motor_calculo_v2.py:301-326`.
- `DIFF(r)` compara `D('motor')` com `D('oraculo')` por chave e rubrica `r`, contando diferenças de minutos, chaves ausentes e `r in detalhe.get('calculador_nao_decide',[])` separadamente. É medida de impacto. Certificação exige a lei aplicada ao caso. `app/ponto/services/dia_pago.py:350-352`, `app/docs/LEIS.md:138`.

### Respostas por linha

**1401 — O227.** Fechada. A recusa antiga caiu pela L-113. Em 08/10, pedir a leitura da 09 devolvia recusa. Hoje existe leitura do gravado e do devido. Horário, pessoas e dias históricos [nao verificado]. Sonda `R=recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True)`; contar `U` ausente de `R` e respectivas chaves de `D('motor')`, investigando o motivo. Teto zero. `app/ponto/services/fechamento.py:654-773`, `app/docs/LEIS.md:160`.

**1408 — O211.** Fechada em 08/10. Dos 70 da emp2, 67 tiveram redução de 1.190,80 h noturnas. Os sete itens têm implementação e testes. Sonda por dia de `D('motor')` com `regua_para(x.colaborador,x.data)['fonte']`, agrupando regime, vínculo, nível da aplicação, vigência e empate. O cadastro tem `sindicato`, `empresa`, `praca`, `ativo`. `app/docs/BACKLOG.md:1408`, `app/core/models.py:147-160`, `app/core/regua_cct.py:243-294`, `app/core/regua_cct.py:357-447`.
- (1)-(3) Mesma empresa CCT, plantão 19:00–07:00, recebe sua convenção nas duas praças, inclusive sem escala ativa. CLT recebe piso legal. (4)-(5) Regime vazio ou CCT ausente/vencida recebe piso com causa. (6)-(7) Em 20/10, caso de teste, praça específica recebe 30%, demais 20%; duas aplicações empatadas recebem piso legal. `app/core/tests/test_regua_pela_empresa.py:119-277`.
- Saldo da O280 já registrado: quando `regua_cct_ativa` está desligado, fábrica e carregador novo divergem. Ocorrência atual [nao verificado]. Cadastro vai ao admin. Alteração da régua que paga exige `!`. `app/core/regua_cct.py:532-540`, `app/docs/BACKLOG.md:3597`.

**1415 — O140.** Lavratura pousada. `furo_apurado` existe, admite NULL e recebe o resultado composto com teto temporal. Caso de teste 10/09, plantão 19:00–07:00, às 02:00 ainda não pode acusar furo, às 08:00 pode. `app/ponto/models.py:374`, `app/ponto/services/dia_pago.py:365`, `app/ponto/services/fechamento.py:119-124`, `app/ponto/tests/test_o140_furo_lavrado.py:372-404`.
- Saldo vivo: calendário e espelho ainda perguntam ao motor. Medida original de aproximadamente 750 colaboradores por request. Sonda `F={}; recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,coletar_furos=F)`; contar chaves de `D('motor')` com `furo_apurado is None` ou discordância de `data in F[cid]`, separando dias em curso e pessoas sem resposta. O fechamento cruza O280. Leitores dependentes da DIA aguardam palavra. `app/ponto/services/espelho.py:374-409`, `app/colaboradores/services/calendario.py:827-838`, `app/docs/CORTES.md:3695-3701`. **Libera medir e retirar as consultas redundantes dos leitores?** Teto sugerido de uma volta. Migration, exportada e motor exigem `!`.

**1434 — O116.** Pousada. Col820, 29/09 às 19:13, antes lavrava dia 29; mapa manda dia 28 e hoje `_dia_de` devolve 28. Em 02/10, 11 períodos de seis colaboradores entre 3.204, além de 3.177 sem mapa. Sonda em `P`, contar mapa ausente e mapa diferente de `timezone.localtime(p.entrada).date()` separadamente. A segunda contagem representa alcance da cura. `app/docs/BACKLOG.md:1434`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:52-63`, `app/ponto/services/dia_pago.py:108-119`. Restantes juízos do motor e fechamento pertencem à O280. `app/docs/CORTES.md:3750`.

**1435 — O115.** As três rubricas já existem. Caso de teste 08/09, 18:00–23:30, 90 min HE50 e 30 min HE100: antes splits zerados, hoje 67,5 e 22,5 min noturnos. Feriado 07/09, 08:00–17:00, toda a HE100 de dobra recebe classificação feriado. Medido em 02/10: 09 com 6,29 + 674,95 + 132,51 h; 10 com 5,30 h em três pessoas. Sonda `DIFF` para `horas_extras_50_noturna`, `horas_extras_100_feriado`, `horas_extras_100_noturna`. `app/ponto/calculador/regras.py:528-565`, `app/ponto/motor_calculo_v2.py:442-487`, `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:207-233`, `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:292-318`. Teto zero; novas cotas são da O280.

**1436 — O114.** Célula e grade curadas. Col221, 30/09, 06:58 09:18 10:40 14:17 15:40 19:00: antes quatro marcos, hoje seis. Medida de 02/10: um modelo entre 341, dinheiro 9,19 h. A O119 curou também o desconto das duas pausas. `app/docs/BACKLOG.md:1436`, `app/docs/BACKLOG.md:1417`, `app/escala/models.py:1949-1977`, `app/escala/utils.py:28-81`.
- (6) **Contornos vivos.** Leitores ainda consultam template por cima da célula. Exemplo condicional: segunda pausa congelada 14:15–15:40, template alterado para 14:30–15:40, leitor pode deslocar o marco em 15 min. Caso atual [nao verificado]. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),trabalha=True).select_related('escala_geradora__tipo_escala')`, comparar seis marcos e lâmpadas do DNA, `tipo_escala.pausas_do_dia(data)` e `p.intra_descontada` contra pausas efetivamente julgadas. `app/ponto/turnos.py:2069-2094`, `app/ponto/services/triagem_batida.py:151-169`, `app/ponto/motor_calculo_v2.py:752-783`. Motor vai à O280; demais contornos aguardam pela DIA. **Libera retirar os contornos de segundo intervalo após a troca?** Teto sugerido de uma volta. `app/docs/CORTES.md:3695-3701`, `app/docs/CORTES.md:3750`.

**1444 — O106.** Fechada. Em 30/09, 252 células de 26 pessoas eram candidatas pela data; 75 foram para rejulgamento, 180 foram puladas pela impressão, quatro diferenças ficaram com dono. Sonda mínima `CelulaDia.objects.filter(data__range=(i,f),veredito_em__lt=F('regenerada_em'))`; confrontar `julgar_colab(...,apply_=False)` normal e `forcar=True`, comparando vereditos e protestos previstos com os gravados. Contar somente diferenças que o normal deixou passar. Horários dos quatro [nao verificado]. `app/ponto/services/cartorio.py:504-520`, `app/ponto/services/cartorio.py:1657-1692`, `app/docs/BACKLOG.md:1444`. Teto zero.

**1445 — O105.** O caminho citado continua vivo: falta do TXT ainda vem de `datas_falta`. Col881, 02/09, um dia virou meio em regeneração de 30/09, com mensal intacto. Hoje o clique lê a apuração inteira; a ocorrência histórica permanece aguardando `!`. Sonda `minutos_de_falta_por_dia(c,i,f,empresa=c.empresa)` versus `60*D('motor')[(c.pk,d)].horas_falta`, confrontando também as datas de `datas_falta(c,c.empresa,m,a)` e preservando multiplicidade. Havendo TXT vigente, usar `diff_de_linhas` e contar datas por matrícula em `datas_por_chave`. Sem TXT, comparação com entregue é inaplicável. `app/folha/export.py:196-245`, `app/folha/export.py:929-936`, `app/folha/services/vigia_txt.py:120-195`, `app/docs/BACKLOG.md:1445`. **Autoriza autopsiar `datas_falta` antes de decidir sobre o TXT da 09?** Teto zero até decisão.

**1446 — O104.** Fechada. Col900, dias 03, 06 e 11/09, tinha zero perguntas e perdeu 9,13 h. Existe emissor retroativo e cartório que emite batida sem par. Sonda `python manage.py emitir_turno_aberto_retroativo --empresa E --ini I --fim F`, uma empresa por janela, sem `--apply`; contar pares distintos pessoa/dia nas linhas `[EMITE]`. Horário original [nao verificado]. A saída existente é o recurso pela pergunta. `app/docs/BACKLOG.md:1446`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:59-174`, `app/ponto/services/cartorio.py:2159-2186`. Teto zero.

**1447 — O103.** Porta pousada. Antes, regenerar horizonte estragou oito dias de col438, 300 min. Hoje `regenerar_celulas_dia` limita a operação ao dia. Col900 teve aval para 16 dias; col438 e col309 seguem cadastro. Sonda `python manage.py censo_col900 --mes M --ano A --empresas E`, uma empresa por execução, sem `--json`. Contar `regera` e `cadastro_x_realidade`, conferir separadamente `overnight`. O censo informa candidatos, e a correção continua pela porta existente. `app/docs/BACKLOG.md:1447`, `app/ponto/portas/celula.py:1489-1519`, `app/ponto/management/commands/censo_col900.py:105-179`. Alterar escala ou vínculo exige `!`.

**1471 — L-084-VENCE-O-T8 / 1472 — DOIS-JUIZES.** Cura pousada com recorte. RED de 29/09, 14:32–19:00 contra 07:00–19:00 com intervalo: antigo zero, correto 452 min brutos. Col142, 14:32–14:38, hoje tem guarda de par relâmpago de até 360 segundos; o cálculo histórico de 6,75 h + 1,82 h ficou superado. Medida inicial de 01/10: 12 colaboradores, +10,73 h de atraso. Sonda em `P`, agrupar `p.suspeita_escala=='HORARIO_DESLOCADO'`, alertas e `R.dias_cadastro_x_realidade`, contando minutos de `p.minutos_atraso` e `p.minutos_saida_antecipada`. Separar dia sem intervalo, duas pontas longe e par relâmpago. `app/ponto/tests/test_l084_vence_o_t8.py:69-78`, `app/ponto/motor_calculo_v2.py:1323-1336`, `app/ponto/motor_calculo_v2.py:2545-2573`, `app/docs/LEIS.md:118`. Teto zero.

**1480 — L-093.** Pousada. Col890, 22/09: teto de 639,6 passou a 493,8 min, 10,66 → 8,23 h na cura original. Atualmente turno aberto tem desconto zero. Medido 01/10: 572 fechamentos, 45 campos diminuíram 30,68 h. Sonda por dia de `P`: `teto=max(0,A.motor._previsto_do_dia(d)-(ps[0].pausa_duracao_teto_min or 0)-sum(p.minutos_trabalhados+p.minutos_fora_janela for p in ps))`; contar desconto superior ao teto e desconto positivo em dia aberto ou relâmpago. Previsto `None` separado. `app/ponto/tests/test_l093_trabalhado_real.py:52-71`, `app/ponto/motor_calculo_v2.py:1323-1336`, `app/ponto/motor_calculo_v2.py:1400-1429`, `app/docs/LEIS.md:113`. Teto zero.

**1481 — FOLGA-TRABALHADA-TRES-NUMEROS.** Arquivada sem prova. Em 01/10, motor 595,23 h, gravado 217,64 h, calculador 1.253,31 h. Col882 tinha seis plantões com célula de folga. Hoje existe partição única. Sonda `particionar_ft(c,R,A.contexto_por_periodo_ft,{},competencia=(a,m))`; somar períodos de folga certa por mapa da jornada e comparar com `DiaPago.horas_folga_trabalhada`, depois com mensal. Cadastro errado vai ao admin. Reabertura somente com caso real. `app/docs/BACKLOG.md:1481`, `app/ponto/calculador/regras.py:418-472`, `app/ponto/services/fechamento.py:1241-1271`, `app/docs/CORTES.md:1094`. Teto zero.

**1484 — FECHAMENTO-ZERO-COM-BATIDA.** Arquivada. Em 01/10, sete ativos, 107 batidas. Quatro sem vínculo, três com pares incompletos. Hoje o fechamento recupera buracos parciais de vínculo. Sonda `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__situacao='ativo',horas_trabalhadas=0,horas_folga_trabalhada=0)`; para cada pessoa, `turnos_do_colab(c,i,f)`, agrupar `t.data_turno` e estratificar falta de vínculo, turno aberto e par fechado sem valor em `D('motor')`. Sonda distingue cadastro de perda efetiva de hora. `app/docs/BACKLOG.md:1484`, `app/ponto/services/fechamento.py:1022-1102`, `app/escala/services/cadastro_realidade.py:818-824`. Lista ao DP pelo caminho existente.

**1486 — S5b-TROCA-NAO-CRIA-DESCONTO / 1465 — PONTUALIDADE-SO-NO-12X36.** Absorvidas pela O271. Comercial passou ao juiz comum. Col406, 27/08, 08:17 contra 07:00: antes zero, correto 77 min. A classe 12x36 sem escala e a intermitente seguem isentas. Em 01/10 eram 223/571, com impacto candidato de +272,67 h atraso e +184,32 h antecipada. Sonda por dia `e=vinculo_do_dia(c.pk,d,A.escalas,A.celulas)` e `motivo_nao_julga_pontualidade(get_motor_cct(c,d,tipo_escala=e.tipo_escala if e else None))`; contar por classe e rubricas de `D('motor')`. Na hipótese de duplicidade da folga, contar pares idênticos de entrada/saída presentes simultaneamente em `R.periodos` e `R.periodos_ft` do mesmo dia. `app/docs/BACKLOG.md:1776`, `app/ponto/motor_calculo_v2.py:3784`, `app/ponto/motor_calculo_v2.py:4049`, `app/ponto/calculador/regras.py:615-645`. Teto zero.

**1487 — S5b-4-REGRAS.** Cinco itens já respondidos no calculador lateral. A substituição do motor continua sendo O280. `app/docs/BACKLOG.md:1487`, `app/docs/CORTES.md:3926-3940`.

- (1) Noturno: col898 01/10, 0,14 h; col331 21/09, 9,82 h. Sonda `DIFF('horas_noturnas')`. `app/ponto/calculador/regras.py:64-89`.
- (2) Pontualidade: col331 21/09, 0,15 e 0,08 h; col81 25/09, 2,61 h. Sonda `DIFF` das duas rubricas. `app/ponto/calculador/regras.py:185-301`.
- (3) HE100: dobra pelo dia da jornada e ciclo. Medida inicial de 28/09, −50,27 h em 12 dias. Sonda `DIFF` de HE100 e HE100 feriado. `app/ponto/calculador/regras.py:344-383`, `app/ponto/calculador/regras.py:557-560`.
- (4) Folga: col898 01/10, 0,12 h; intermitente zero. Medida inicial de 28/09, +257,40 h em 27 dias. Sonda `DIFF` de folga e trabalhadas, conferindo a partição. `app/ponto/calculador/regras.py:386-524`.
- (5) Falta, DSR, banco são ligações declaradas. Falta vem da ausência decidida; DSR e banco ficam em `DiaPago.objects.filter(mes=m,ano=a,tipo='ajuste',data__isnull=True)`, portanto contam pessoas, sem atribuição diária. Sonda de falta como O105. Horários dos exemplos e erro atual [nao verificado]. `app/ponto/calculador/regras.py:554-564`, `app/ponto/services/dia_pago.py:368-377`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1401 | O227 | JA FAZ | Leitura sem recusa da escrita | `app/ponto/services/fechamento.py:654` |
| 1408 | O211 (1–3) | JA FAZ | Empresa governa a régua | `app/core/regua_cct.py:408` |
| 1408 | O211 (4–5) | LISTA AO DP | Lacunas identificadas pelo juiz | `app/core/regua_cct.py:426` |
| 1408 | O211 (6–7) | JA FAZ | Especificidade e empate tratados | `app/core/regua_cct.py:280` |
| 1415 | O140 lavratura | JA FAZ | Furo gravado com teto | `app/ponto/services/dia_pago.py:365` |
| 1415 | O140 leitores | ESPERA PALAVRA | Dependência da DIA congelada | `app/docs/CORTES.md:3701` |
| 1434 | O116 | JA FAZ | Lavra lê mapa do motor | `app/ponto/services/dia_pago.py:113` |
| 1435 | O115 três splits | JA FAZ | Rubricas implementadas | `app/ponto/calculador/regras.py:528` |
| 1436 | O114 célula | JA FAZ | Seis marcos disponíveis | `app/escala/models.py:1949` |
| 1436 | O114 (6) motor | FATIA DE O280 | Contorno pertence à troca | `app/docs/CORTES.md:3750` |
| 1436 | O114 (6) demais | ESPERA PALAVRA | Contornos restantes guardados | `app/docs/CORTES.md:3695` |
| 1444 | O106 | FECHAR | Cartório rejulga pela impressão | `app/ponto/services/cartorio.py:1657` |
| 1445 | O105 | ESPERA ! | TXT histórico ainda depende de decisão | `app/docs/BACKLOG.md:1445` |
| 1446 | O104 | JA FAZ | Emissor retroativo existe | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152` |
| 1447 | O103 | JA FAZ | Porta limitada a um dia | `app/ponto/portas/celula.py:1489` |
| 1471 | L-084/T8 | JA FAZ | Recorte legal implantado | `app/ponto/motor_calculo_v2.py:2545` |
| 1472 | Dois juízes | JA FAZ | Pontualidade compartilha régua | `app/ponto/motor_calculo_v2.py:3784` |
| 1480 | L-093 | JA FAZ | Teto inclui trabalhado real | `app/ponto/motor_calculo_v2.py:1415` |
| 1481 | Três números | FECHAR | Arquivada sem prova atual | `app/docs/CORTES.md:1094` |
| 1484 | Fechamento zero | LISTA AO DP | Vínculo e batida exigem acerto humano | `app/ponto/services/fechamento.py:1022` |
| 1486 | S5b troca | JA FAZ | O271 absorveu | `app/docs/BACKLOG.md:1776` |
| 1487 | (1) Noturno | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:64` |
| 1487 | (2) Pontualidade | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:185` |
| 1487 | (3) HE100 | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:344` |
| 1487 | (4) Folga | JA FAZ | Partição compartilhada | `app/ponto/calculador/regras.py:418` |
| 1487 | (5) Ligação | JA FAZ | Ausência e ajuste mensal têm fonte | `app/ponto/calculador/regras.py:554` |
| 1465 | Pontualidade por classe | JA FAZ | Comercial alcançado pela O271 | `app/docs/BACKLOG.md:1776` |

**Nenhuma obra independente abre.** Arquivos em comum comprovados com O280/DIA são `app/ponto/motor_calculo_v2.py`, `app/ponto/services/fechamento.py`, `app/ponto/turnos.py` e `app/ponto/calculador/regras.py`. Cruzamento adicional com as demais obras guardadas [nao verificado]. O corte vigente libera voltas específicas da O280 e reserva as fatias 11 e 12 para leitura. `app/docs/CORTES.md:3750`, `app/docs/CORTES.md:5093-5105`.

## 01/01 15:27 · sessao e490be865551 · - · - · origem=Ronald (tmux)

- **O114** — seis marcos e ambas as pausas corrigidos. A grade lê `pausas_dna_periodo` (`app/escala/utils.py:28-81`). Os contornos pelo template continuam vivos (`app/ponto/turnos.py:2069-2094`, `app/ponto/services/triagem_batida.py:151-169`, `app/ponto/motor_calculo_v2.py:982-996`). Saldo congelado pela DIA, com motor destinado à O280 (`app/docs/CORTES.md:3695-3701,3750`). Impacto atual [nao medido].
- **O106** — fechada. Impressão inclui DNA e o cartório compara insumos (`app/ponto/services/cartorio.py:504-520,1657-1692`). Os 252 candidatos históricos tinham quatro divergências com dono (`app/docs/RELATO-ARQUIVO.md:31261`). A sonda correta é `julgar_colab` em DRY normal e forçado, comparando protestos e vereditos efetivamente produzidos.
- **O104** — já faz. O comando retroativo seleciona turnos abertos há 24 horas e utiliza a porta normal (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:59-174`). Em 03, 06 e 11/09 o col900 passou de zero para três chamados (`app/docs/RELATO-ARQUIVO.md:31265`). DIAG atual pelo comando sem `--apply`, contando pessoas e dias distintos em `[EMITE]`.
- **O103** — já faz. A porta delega um dia com extensão de horizonte desligada (`app/ponto/portas/celula.py:1489-1519`). Para 12/2026 e 01/2027, `censo_col900 --mes M --ano A --empresas E`, uma empresa por execução, sem `--json`, retorna candidatos por pessoa e dia; sua própria regra declara a limitação de casos overnight (`app/ponto/management/commands/censo_col900.py:105-179`).
- **Folga três números** — fechada sem prova, só reabre com caso real (`app/docs/CORTES.md:1094`). Escala certa determinística e partição compartilhada do fechamento e calculador (`app/escala/services/escala_certa.py:23-51`, `app/ponto/calculador/regras.py:418-472`, `app/ponto/services/fechamento.py:1241-1271`). Col882 apresenta classe de cadastro. Compare a partição diária por `dia_da_jornada` com `DiaPago.horas_folga_trabalhada` e a soma com `FechamentoMensal`.
- **Fechamento zero com batida** — fechada, saldo de cadastro ao DP. Horas do buraco parcial são recuperadas, enquanto ausência total de vínculo exige atuação humana (`app/ponto/services/fechamento.py:1022-1102`). A O85 também consta fechada em 01/01 (`app/docs/BACKLOG.md:1598`). Consultar `FechamentoMensal` ativo de total zero e distinguir por `turnos_do_colab`, `escala_vigente` e existência de `DiaPago` na competência.

Todas as consultas foram propostas em leitura, sem execução. Medidas de 12/2026 e 01/2027 [nao medido].

## 01/01 15:27 · sessao 37e49a16df00 · - · - · origem=Ronald (tmux)

**1465 / 1471 / 1472 / 1486 — JA FAZ.** O271 ligou o comercial ao mesmo juiz usado pelo 12x36 com escala. Continuam isentos o 12x36 cru sem marco e o intermitente. Referências `app/docs/BACKLOG.md:1776`, `app/ponto/motor_calculo_v2.py:3784`, `:4049`, `app/ponto/calculador/regras.py:615-645`.

- Col406, 27/08, entrada 08:17 contra 07:00, antes 0, correto 77 minutos. T8 com intervalo, entrada 14:32 e saída 19:00, hoje 452 minutos brutos. Sem intervalo, sobrevive a proteção autorizada. `motor_calculo_v2.py:2545-2596`, `test_l084_vence_o_t8.py:70-91`.
- Col142, 29/09, 14:32–14:38, hoje a guarda de par relâmpago de duração até 360 segundos zera o desconto. O antigo cálculo 6,75 + 1,82 h não é gabarito atual. `motor_calculo_v2.py:1323-1336`, `BACKLOG.md:1465`.
- Medida em 01/10, 223/571 colaboradores com zero atraso, +272,67 h atraso e +184,32 h antecipada na troca antiga. `regras.py:584-598`. Hoje [nao medido].

**1480 — JA FAZ.** Teto sobre trabalhado real, com minutos antes da janela recuperados, zerando desconto em turno aberto. Col890, 22/09, 07:34E 10:20S 11:20E, 10,66 → 8,23 h na cura original, hoje 0 pela guarda de turno aberto. Histórico 572 fechamentos, 45 campos com −30,68 h. `motor_calculo_v2.py:1290-1336`, `:1415-1417`, `BACKLOG.md:1480`. Hoje [nao medido].

**1487 — JA FAZ** (itens 1–5). Adicional noturno importado `regras.py:64-89`; pontualidade `:185-301`; feriado `:344-383`; folga e intermitente `:386-447`, `:491-524`; falta e ajustes de competência são ligação declarada `:554-564`, `dia_pago.py:368-377`. Casos históricos e medidas `BACKLOG.md:1487`, `regras.py:557-560`. A O280 tem a troca e os 17 lugares do motor/fechamento, enquanto a DIA aguarda palavra para os seis restantes. `CORTES.md:3746-3753`, `:5087-5105`. Teto zero para reabertura independente.

Medições só leitura e consultas por dia, rubrica e classe já transmitidas ao agente principal, com modelos e autoridades conferidos. Nenhuma medida atual executada.

## 01/01 15:26 · sessao 1cffe65f4d70 · - · - · origem=Ronald (tmux)

- **O227 — JA FAZ.** Leitura pura disponível, inclusive para apuração devida da competência guardada. A antiga recusa caiu pela L-113. `app/ponto/services/fechamento.py:654-773`, `app/docs/LEIS.md:160`.
- **O211 — JA FAZ.** Régua da empresa, praça declarada, empate e ausência de cadastro tratados pelo juiz único. Lacunas vão ao cadastro. `app/core/regua_cct.py:243-294`, `app/core/regua_cct.py:357-447`.
- **O140 — FATIA DE O280.** Coluna e escritor existem, mas calendário e espelho ainda consultam o motor para saber o furo. `app/ponto/models.py:374`, `app/ponto/services/dia_pago.py:365`, `app/ponto/services/espelho.py:393-409`.
- **O116 — JA FAZ.** Lavratura lê o dia publicado pelo motor e recusa mapa incompleto. O restante da unificação pertence à O280. `app/ponto/services/dia_pago.py:108-119`, `app/docs/CORTES.md:3749`.
- **O115 — JA FAZ.** Três rubricas presentes e calculadas, com suas entradas declaradas. O280 também incorpora as cotas na fatia 8, ainda sem substituir quem paga. `app/ponto/calculador/regras.py:528-565`, `app/ponto/calculador/regras.py:914-972`, `app/docs/CORTES.md:4985`.
- **O105 — ESPERA !.** O TXT ainda consulta faltas vivas, mas a geração comum passou a ler a apuração inteira. A ocorrência histórica da competência guardada exige decisão própria. `app/folha/export.py:929-936`, `app/folha/views.py:262-267`, `app/docs/BACKLOG.md:1445`.

Medidas contemporâneas e consultas específicas encaminhadas ao agente principal. Produção de 12/2026 e 01/2027 [nao verificado].

## 01/01 15:23 · sessao 9a8bf0b1df34 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificador Codex e leitura final opus | onde: bin/tests/test_prova.sh:78

**R-1 aplicada** [nao verificado]

```diff
- rm -r "$P/$item"
+ rm -r "${P:?}/${item:?}"
```

**Teto observado:** `1 inserção, 1 remoção, 1 arquivo`. Diff na cópia, sem commit (`bin/tests/test_prova.sh:78`).

| Selo | Antes | Depois |
|---|---|---|
| `test_rm_com_guarda.sh:67` | rc 1, uma ocorrência | rc 0, zero ocorrências |
| `test_prova.sh:90` | rc 0, 18/18 | rc 0, 18/18 |

**Defeito para plantar:** restaurar `rm -r "$P/$item"` na linha 78. A execução da BASE demonstrou a queda do selo `bin/tests/test_rm_com_guarda.sh:432` pelo motivo esperado.

Certificação final pendente.

## 01/01 15:22 · sessao 8b8cf6a12e55 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutantes e suíte | onde: app/chamados/management/commands/vigiar_fio_morto.py:215

Troca aplicada integralmente. Os quatro hashes resultantes coincidem com os do anexo x_1. Nenhuma discordância com a troca. [nao verificado]

**Decisões**

- D-1 — Importação local e chamada da autoridade existente. `vigiar_fio_morto.py:215-216`.
- D-2 — `batida_sem_toque` com esperado 0 e bloco informativo `livro_da_marcacao`. `vigiar_fio_morto.py:113`, `:300`, `:314`.
- D-3 — Ambas as contagens sem alarme. `vigiar_fio_morto.py:87-88`, `:217-223`.

**Teto da peça**

| Arquivo | Linhas adicionadas |
|---|---:|
| vigiar_fio_morto.py:113 | 8 |
| test_e4a2_c5_memoria.py:145 | 1 |
| test_o261_vigia_fio.py:953 | 5 |
| test_fio_mudo_placar.py:157 | 9 |

Produto **8/9**, testes **15/16**. Maior linha adicionada: 148 colunas. [nao verificado]

Como HEAD ainda é BASE, `git diff --numstat HEAD~1` inclui a fatia anterior e soma 203 linhas de produto e 321 de teste. A peça isolada foi medida por `git diff --numstat HEAD`. [nao verificado]

**RED e mutantes propostos**

- Apagar `batida_sem_toque` do censo deve derrubar `test_fio_mudo_placar.py:157` e `test_o261_vigia_fio.py:953`.
- Apagar o esperado ou o bloco informativo deve derrubar as conferências em `test_o261_vigia_fio.py:998-999`.
- Apagar as impressões deve derrubar `test_fio_mudo_placar.py:161-162`.

Execução do RED, mutantes e suíte [nao verificado], reservada à sessão. [nao verificado]

**Quem mais lê:** `bin/fio_estado.py:125-126` compara censo e esperado, e `:191-194` publica as divergências no ESTADO.

Sintaxe dos quatro arquivos conferida. Diff entregue na cópia, sem commit. [nao verificado]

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

_2989 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
