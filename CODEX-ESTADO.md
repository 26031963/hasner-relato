# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 12:34** · publicado em **17/12/2026 12:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 12:34 · sessao 6417172869c5 · - · - · origem=Ronald (tmux)

**Entrada da obra.** O achado persiste na cópia: `montar_dna` produz a mesma representação de marcos para `None` e `False`, e a reversão grava `False` quando `marcos` é nulo ou ausente. A distinção é operacional: o juiz de cobrança considera `False` folga, enquanto `None` permanece indeterminado. A cura cabe na porta existente. A contagem de pessoas, dias e efeito exportado permanece [nao verificado], portanto a entrada quantitativa segue pendente. [app/ponto/management/commands/gerar_celulas.py:73] [app/ponto/portas/celula.py:923] [app/chamados/juizes.py:507] [CLAUDE.md:233]

**Regra e padrão.** DECIDIDO PELA LEI L-020 e L-081: repor o triestado provado e recusar estado anterior indeterminado pela evidência, preservando a célula e a foto para exame. L-022 e o aval literal do juiz sustentam a distinção entre limbo e folga. LEI-AKITA exige origem, escritor único, auditoria com antes/depois e motivo, RED pela regra e medição real. `padrao=celula soberana / fonte unica`, com a distinção tipada entre desconhecido e fato vazio já descrita no Glossário. Zero perguntas de lei para essa fatia. [app/docs/LEIS.md:71] [app/docs/LEIS.md:73] [app/docs/LEIS.md:110] [CLAUDE.md:11] [CLAUDE.md:22] [CLAUDE.md:26] [CLAUDE.md:193] [app/docs/GLOSSARIO.md:11] [app/docs/GLOSSARIO.md:34] [app/docs/CORTES.md:470]

**Sonda.** Por tenant, enumerar células geradas com foto anterior utilizável pelos mesmos limites da porta e obter o vínculo pelo `vinculo_do_dia` do comando real. Aplicar a guarda real `_competencias_exportadas(_empresa_do_colab(...), colaborador_id=...)`. Em fixtures/cópia, invocar `reverter_regeneracao_dia` interceptando o primeiro `UPDATE` antes de escrita e contar pessoas distintas e pares pessoa/data cujo `trabalha` seria `False` com anterior sem triestado provado. Publicar separadamente verdade histórica comprovada, se existir, e teto de estoque ambíguo. O DRY do comando imprime o `hi` ou `FOLGA` e passa adiante, sem consultar a porta. [CLAUDE.md:29] [app/ponto/management/commands/aplicar_col900.py:173] [app/ponto/portas/celula.py:916] [app/ponto/portas/celula.py:939] [app/ponto/management/commands/gerar_celulas.py:135]

**Forma da cura e cruzamentos.** A porta deve capturar DNA e triestado do mesmo ato e consumir ambos atomicamente na reversão. Ausência de captura precisa ser distinguível do `None` capturado. Revisar os dois ramos da regeneração, inclusive a reescrita passada/hoje sem cobrança que hoje pode deixar o `dna_anterior` do ato anterior. Se o modelo ganhar campo, o catálogo do selo deve reconhecer sua autoria. A porta cruza quatro obras no x_2, FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O10-D-PERMUTA-RECIPROCA, PAR-PELO-TURNO e PREVISTO-ZERADO-SEM-GUARDA. Se necessário, `app/escala/models.py` cruza FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, O122-ETAPA-2 e WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA. A regra de coordenação é por arquivo. [app/ponto/portas/celula.py:309] [app/ponto/portas/celula.py:345] [app/ponto/portas/celula.py:939] [app/escala/tests/test_d3_guarda_da_linha_celula.py:38] [.claude/skills/raias-e-pouso/SKILL.md:35] [app/docs/CORTES.md:661] [x_2_arquivos_em_voo.md, anexo fornecido]

## 17/12 12:34 · sessao c814b7e24de0 · - · - · origem=Ronald (tmux)

Único chamador executável identificado na cópia é `aplicar_col900 --reverter` com `--aplicar`. O CLI exige `--colab`, datas ISO e motivo com pelo menos 20 caracteres. Resolve um vínculo por dia, pula dias sem vínculo e usa `timezone.localdate()` uma vez. A configuração registra o comando fora do pipeline, por ato manual. Não apareceu chamada em tela ou cron. Uso efetivo em produção [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:129–195`, `app/config/crons.py:825`, `app/config/crons.py:999–1008`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:31–63`.

A porta exige `hoje` e levanta `ValueError` para `None`. Recebe uma pessoa via `ec`, busca um dia, exige origem gerada e DNA anterior não vazio. Aberta e apenas aprovada seguem as mesmas condições. Para a célula, a lavra decorre de TXT vigente ou lote de holerite publicado daquela pessoa. Sem `apesar_da_lavra` a porta retorna `False` em janela lavrada. Com a flag a célula pode voltar, sujeita às outras guardas. A guarda financeira continua independente e o recálculo de apenas aprovada preserva o carimbo de aprovação. `app/ponto/portas/celula.py:878`, `app/ponto/portas/celula.py:911–944`, `app/folha/export.py:692–740`, `app/ponto/management/commands/gerar_celulas.py:170–188`, `app/ponto/services/fechamento.py:694–697`, `app/ponto/services/fechamento.py:1867–1879`, `app/docs/LEIS.md:160–161`.

O CLI manual com flag exige a foto prévia em janela lavrada. A foto contém DNA atual e valores/hash do gravado, e o fechamento registra resultado, hashes posteriores e pautas. O snapshot da ida copia o DNA, a trilha da ida guarda período/contagens e a trilha da volta guarda dois DNAs. O evento leva pessoa/dia e a trilha de edição humana, que grava `trabalha`, é de outra operação e marca origem editada. `app/ponto/management/commands/aplicar_col900.py:56–116`, `app/ponto/management/commands/aplicar_col900.py:169–203`, `app/ponto/portas/celula.py:303–352`, `app/ponto/portas/celula.py:427–445`, `app/ponto/portas/celula.py:633–640`, `app/ponto/portas/celula.py:725–734`, `app/ponto/portas/celula.py:954–961`, `app/ponto/portas/celula.py:1076–1087`.

`marcos` nulo/ausente é ambíguo. O produtor serializa `None` e `False` igualmente e sempre põe um objeto `marcos` para `True` com vínculo, mesmo se os horários dentro dele forem nulos. A volta atual toma qualquer objeto não nulo como `True` e todo ausente/nulo como `False`. A matriz deve distinguir objeto ausente de horários ausentes dentro de objeto. `app/ponto/management/commands/gerar_celulas.py:73–113`, `app/ponto/portas/celula.py:923–925`.

Selos existentes cobrem `True` com marcos, repetição sem segundo efeito, mão humana e ausência de snapshot, lavra com e sem flag, e preservação financeira em competência guardada. O update condicional reforça essas guardas contra edição, regeneração ou reversão concorrente. `app/ponto/tests/test_porta_celula_dia.py:181–252`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:249–288`, `app/ponto/portas/celula.py:931–944`.

Na sonda que reproduzir alcance do CLI, carregar o mesmo mapa por data que o comando entrega ao juiz. O juiz pede chave `(colaborador_id, data)`, portanto hoje a chamada do CLI usa o fallback de vigência. A incidência desse detalhe em produção está [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:161–179`, `app/escala/alimentacao.py:252–259`, `app/escala/alimentacao.py:281–298`.

## 17/12 12:32 · sessao c3733189bc48 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir os rótulos genéricos da legenda | onde: app/relatorios/furos_pdf.py:101

## BLOQUEIO

**1. A legenda faz afirmações incorretas para três estados que o calendário pode produzir.** O corte preserva o início dos rótulos oficiais, mas o PDF usa esse início para todos os dias da mesma cor. [app/relatorios/furos_pdf.py:99]

| Estado | O que a legenda imprime | Caso que a frase descreve incorretamente |
|---|---|---|
| `ok` | Marco cumprido com batida | A lavra retorna `ok` para isento sem batida. `app/ponto/status_dia.py:31`, `app/ponto/status_dia.py:147` |
| `aberto` | Turno comecou e nao teve saida registrada | O D4 também retorna `aberto` quando as batidas já têm saída e o dia segue em andamento. `app/ponto/status_dia.py:40`, `app/ponto/status_dia.py:53`, `app/ponto/status_dia.py:283` |
| `previsto` | Dia futuro, ainda sem batida | O D4 também retorna `previsto` para o próprio dia antes do encerramento. `app/ponto/status_dia.py:41`, `app/ponto/status_dia.py:57`, `app/ponto/status_dia.py:314` |

Nos outros oito estados, o corte produz os seguintes textos, todos distintos: `irregular` → “Batida faltando, fora do horario previsto ou em ordem inesperada”, `folga_trabalhada` → “Trabalhou em dia sem jornada prevista”, `falta` → “Dia previsto de trabalho sem nenhuma batida”, `escala_suspeita` → “Sem batida, mas a ESCALA esta em duvida no cadastro”, `folga` → “Folga”, `ausencia` → “Ausencia registrada”, `sem_certidao` → “Situacao do dia nao certificada” e `sem_dados` → “Sem dados”. `app/ponto/status_dia.py:30`, `app/relatorios/furos_pdf.py:101`

## FILA

1. **Faltou o mutante que deixa a legenda monocromática.** Remover a cor e o fundo dos `<span>` preserva o texto que os testes da legenda cobram. O teste de cores mede o fundo e o número das células. Também ficaram sem caso dedicado o PDF vazio e a legenda com os 11 estados. `app/relatorios/furos_pdf.py:103`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:43`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65`
2. **O calendário tem pendências anteriores à c1.** Na célula da tela, `sem_certidao` e `sem_dados` caem no mesmo fundo. O rodapé já distingue e conta os dois. O serviço também conta `ausencias` e `previstos`, que seguem sem card nesse rodapé. O brief c1 delimitou a entrega ao PDF e ao teste, com o contador de `sem_certidao` dado como pronto. `app/templates/colaboradores/partials/_calendario_grade.html:79`, `app/templates/colaboradores/partials/_calendario_grade.html:173`, `app/templates/colaboradores/partials/_calendario_grade.html:208`, `app/colaboradores/services/calendario.py:913`, `x_2_brief.md:5`, `x_2_brief.md:7`, `x_2_brief.md:24`

## Conferência da c1

**Produção e leitura.** A porta de lavra grava o estado calculado pelo núcleo. O D4 lê essa coluna ou responde pelos ramos de relógio e natureza do dia. `contexto_calendario` publica o resultado em `card['cal']['dias']`. A view extrai data e estado, e `semanas_calendario` monta `(data, estado, domingo)`. A tela lê `dia.status`; no PDF, `_card_flow` lê a tupla para pintar, e o gerador reúne os estados para a legenda. As duas paletas cobrem exatamente as 11 chaves de `ROTULO_STATUS` e do modelo. Lacunas de preenchimento da semana são `None`. Valores gravados fora do vocabulário em produção [nao verificado]. `app/ponto/portas/celula.py:1179`, `app/ponto/portas/celula.py:1195`, `app/ponto/status_dia.py:280`, `app/ponto/status_dia.py:308`, `app/colaboradores/services/calendario.py:719`, `app/colaboradores/services/calendario.py:841`, `app/relatorios/views.py:1613`, `app/relatorios/furos.py:194`, `app/templates/colaboradores/partials/_calendario_grade.html:70`, `app/relatorios/furos_pdf.py:53`, `app/relatorios/furos_pdf.py:90`, `app/relatorios/furos_pdf.py:15`, `app/ponto/status_dia.py:30`, `app/escala/models.py:1954`

**Cores novas.** O número do dia na tela usa `#0f172a`. O PDF aplica ao número as cores de estado do chip, do ícone ou do resumo, conforme a referência abaixo. `app/templates/colaboradores/partials/_calendario_grade.html:83`, `app/relatorios/furos_pdf.py:62`

| Estado | Fundo / texto no PDF | Referência na tela |
|---|---|---|
| `ausencia` | `#f3e8ff` / `#6d28d9` | Fundo da célula e texto do chip de abono. `app/templates/colaboradores/partials/_calendario_grade.html:77`, `app/templates/colaboradores/partials/_calendario_grade.html:104` |
| `escala_suspeita` | `#f5f3ff` / `#6d28d9` | Fundo da célula e cor do `?`. `app/templates/colaboradores/partials/_calendario_grade.html:74`, `app/templates/colaboradores/partials/_calendario_grade.html:110` |
| `sem_certidao` | `#f1f5f9` / `#475569` | Fundo e número do card do rodapé. `app/templates/colaboradores/partials/_calendario_grade.html:208`, `app/templates/colaboradores/partials/_calendario_grade.html:209` |

**PDF vazio e paginação.** Com empresa e zero cartões, a rota chama o gerador e o código monta o documento só com título e espaçador. Com cartões, a legenda entra antes da grade como um `Paragraph` que pode ocupar mais de uma linha, sem quebra de página explícita. A renderização de zero cartões e dos 11 estados, inclusive o efeito sobre a paginação, ficou [nao verificado]. `app/relatorios/views.py:1623`, `app/relatorios/furos_pdf.py:85`, `app/relatorios/furos_pdf.py:98`, `app/relatorios/furos_pdf.py:118`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65`

**Consumidores e selos.** Na busca na cópia, o único chamador de produção do gerador foi a exportação da Auditoria de espelhos. As paletas são lidas pela grade e pela legenda do próprio PDF, além do teste novo. O índice e o atalho “Quem cobrar” levam à tela. Os selos encontrados cobram a rota, o D4, os furos e a legenda HTML. Dependência da forma ou do texto antigo deste PDF fora da árvore [nao verificado]. `app/relatorios/views.py:1623`, `app/templates/relatorios/furos.html:16`, `app/relatorios/furos_pdf.py:62`, `app/relatorios/furos_pdf.py:102`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:38`, `app/relatorios/tests/test_index_enxuto.py:156`, `app/relatorios/tests/test_index_enxuto.py:161`, `app/relatorios/tests/test_e4_8_furos_le_a_lavra.py:148`, `app/colaboradores/tests/test_e4cal_l1_r8_rodape_le_o_nucleo.py:70`

**RED e mutantes.** O anexo registra 256 testes verdes na candidata. As falhas dos mutantes batem com as asserções esperadas. `x_9_red.txt:1` [nao verificado]

| Mutante | Motivo da falha |
|---|---|
| `m02` | Retira `ausencia` de `_C`. Falham a igualdade de chaves e o fundo da célula, que cai no branco. `x_9_red.txt:2`, `app/relatorios/furos_pdf.py:62`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:38`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:60` |
| `m03` | Iguala `sem_certidao` a `sem_dados`. A asserção de fundo falha antes da asserção da cor do número. `x_9_red.txt:5`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:60` |
| `m04` | Acrescenta `ok` ausente dos cartões. A comparação dos itens da legenda acusa a sobra. `x_9_red.txt:7`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:65` |
| `m05` | Fixa o texto de `ausencia`. A sentinela do rótulo oficial deixa de aparecer. `x_9_red.txt:9`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:75` |

O RED executado contra a base inteira [nao verificado]. Pelo diff, a base tinha três chaves a menos e a sobra `sem_marcos`. `ausencia` e `sem_certidao` usavam fundo branco, `sem_dados` já usava `#f8fafc`, e os três usavam texto `#94a3b8`. `x_3_entrega.md:5`, `app/relatorios/tests/test_furos_pdf_vocabulario.py:41`

**Escopo entregue.** A c1 acrescentou as três cores, a legenda dos estados presentes e quatro testes. O diff ficou nos dois arquivos do brief e preservou a seleção e a ordem dos cartões, os números dos dias e a lista de furos. A c1 não incluía mudança no rodapé. A identificação independente do hash Git da cópia [nao verificado]. `x_1_diff.patch:1`, `x_2_brief.md:5`, `x_2_brief.md:18`, `x_2_brief.md:24`, `app/relatorios/furos.py:164`, `app/relatorios/furos_pdf.py:59`, `app/relatorios/furos_pdf.py:72`

## 17/12 12:22 · sessao 4429f50c3442 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a regra de feriado local no vínculo único, medir SQL no Code e passar ao opus | onde: app/ponto/services/esmeril_espelho.py:200

A1 e A6 agora leem os períodos compostos por `apurar_por_fatia`. Cada motor recebe o tipo do vínculo e a data inicial da fatia. Os limiares de 180 minutos em três datas para A1 e de 10 minutos em três ocorrências para A6 são aplicados à janela inteira. O mesmo `except` mantém A1 e A6 ausentes se a apuração falhar. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/esmeril_espelho.py:205`, `app/ponto/services/esmeril_espelho.py:215`

**Conflito entre os itens 2 e 6.** Com um único vínculo 6x1 e um feriado municipal em 11/11, a sonda em memória deu HE de **30, 30 e 30 min** na base, com A6. A cópia, alimentada com o feriado do vínculo, deu **30, 510 e 30 min**, sem A6. Mantive a alimentação por vínculo do item 2. A igualdade exigida pelo item 6 falha nesse cenário. `app/ponto/motor_calculo_v2.py:30`, `app/ponto/motor_calculo_v2.py:3652`, `app/ponto/services/esmeril_espelho.py:200`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`

Usei a porta diretamente porque `autoridade_do_periodo` também injeta previstos e justificativas, o que pode alterar os sinais. O Esmeril conserva a cobertura de ausência inteira e reaproveita as cargas de células, vínculos, folgas e feriados. `app/ponto/services/espelho.py:1162`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:203`

### REDs pela entrada `assinaturas_do_colab`

Rodada em memória com o motor e a porta reais e cargas simuladas. A base teve seis falhas de asserção e passou no controle de vínculo único. A cópia passou nos sete casos. `app/ponto/tests/test_esmeril_regua_por_dia.py:64`

| Caso | Resposta da regra | Base | Cópia |
|---|---|---|---|
| Tipos diferentes | A6 em 09, 11 e 13/11, com o tipo de cada fatia. | A6 nas mesmas datas, mas os três dias foram julgados pelo comercial final. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:135` |
| Mesmo tipo, fases diferentes | A fase antiga classifica 09/11 como trabalho. A1 reúne 09, 11 e 12/11. | A1 ausente. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:147` |
| CCT no corte | A CCT semanal vigora a partir de 12/11. A6 ausente. | A CCT inicial gerou A6 em 12, 13 e 14/11. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:159` |
| Virada na volta da pausa | 660 min na jornada de 09/11, uma vez, pelo vínculo antigo. | 570 + 90 min em dois períodos pelo vínculo novo. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:170` |
| Buraco entre vínculos | O par de 120 min fica fora da apuração dos sinais. | O par entrou pelo vínculo final. A1 e A6 ficaram ausentes. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:180` |
| Vínculo único sem feriado local | 480 min no turno com pausa e A6 em 10, 11 e 12/11. | Passou. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:189` |
| Fatia intermitente | `MotorIntermitente`, três jornadas de 340 min, sem A1, A6 ou folga trabalhada. | Usou `Motor12x36ComEscala` na fatia antiga. | Passou. `app/ponto/tests/test_esmeril_regua_por_dia.py:200` |

**Consultas.** Na sonda por pessoa, as chamadas simuladas de células caíram de **11 para 2** com um ou dois vínculos. As de feriados caíram de **6 para 1** com um vínculo e de **15 para 1** com dois. A montagem CCT ficou em **1 para 1** e **1 para 2**, respectivamente. `so_escala` teve as mesmas chamadas de células, vínculos e turnos nos dois lados. Teto de SQL antes e depois, suíte Django e certificação [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:64`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`

### Mutantes

Os cinco diffs passaram em `git apply --check` separadamente. Cada variante foi executada em memória e falhou nas assertivas indicadas. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`

**1. Vínculo do fim em cada fatia.** Falharam tipos diferentes, fases diferentes, virada e intermitente. `app/ponto/services/esmeril_espelho.py:205`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -204,4 +204,5 @@
 
             def montar_motor(esc, fatia_ini, _fatia_fim):
+                esc = vinculo_do_dia_carregado(c.pk, fim) or esc
                 motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
                 exige_memos(motor)
@@ -209,4 +210,11 @@
                 motor.folgas_alimentadas = folgas
                 motor.dias_com_ausencia_inteira = ausencias_inteiras
+                calcular = motor.calcular_mes
+
+                def calcular_com_vinculo_final(batidas, inicio, fim, **kwargs):
+                    kwargs.update(tipo_escala=esc.tipo_escala, escala_colaborador=esc)
+                    return calcular(batidas, inicio, fim, **kwargs)
+
+                motor.calcular_mes = calcular_com_vinculo_final
                 return motor
 
```

**2. CCT na data inicial da janela.** Reapareceu A6 no caso da virada de CCT. `app/ponto/tests/test_esmeril_regua_por_dia.py:159`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -204,5 +204,5 @@
 
             def montar_motor(esc, fatia_ini, _fatia_fim):
-                motor = get_motor_cct(c, fatia_ini, tipo_escala=esc.tipo_escala, feriados=feriados)
+                motor = get_motor_cct(c, ini, tipo_escala=esc.tipo_escala, feriados=feriados)
                 exige_memos(motor)
                 motor.celulas_alimentadas = celulas_da_geometria
```

**3. Limiar por fatia.** Sumiram A6 no caso de tipos diferentes e A1 no caso de fases diferentes. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`, `app/ponto/tests/test_esmeril_regua_por_dia.py:147`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -211,10 +211,13 @@
                 return motor
 
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                        celulas_da_geometria=celulas_da_geometria)
+            r = apuracao.resultado
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
             r = None
         if r is not None:
-            sig.update(_sinais_do_motor(r.periodos))
+            for inicio, fim_fatia, _, _ in apuracao.regua_por_fatia:
+                periodos = [p for p in r.periodos if inicio <= r.dia_da_jornada[id(p)] <= fim_fatia]
+                sig.update(_sinais_do_motor(periodos))
     rep10 = collections.defaultdict(set)
     for ch in ChamadoColaborador.objects.filter(colaborador=c, status_local__in=VIVOS):
```

**4. Dia do buraco contado.** Os 120 min entraram pelo vínculo anterior, cuja vigência o mutante estendeu. `app/ponto/tests/test_esmeril_regua_por_dia.py:180`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -189,4 +189,8 @@
         c.pk, pad_ini, pad_fim, mais={cel.escala_geradora_id for cel in celulas_da_geometria.values()}),
         key=lambda esc: esc.data_inicio)
+    for anterior, seguinte in zip(escalas, escalas[1:]):
+        vespera = seguinte.data_inicio - datetime.timedelta(days=1)
+        if anterior.data_fim is not None and anterior.data_fim < vespera:
+            anterior.data_fim = vespera
     if escalas:
         primeiro_dia_batidas = ini - datetime.timedelta(days=1)
```

**5. Motor da última fatia para a janela.** Falharam tipos diferentes, fases diferentes, virada, buraco e intermitente. Na virada, o recálculo pelo último motor devolveu dois períodos de 570 e 90 min. `app/ponto/tests/test_esmeril_regua_por_dia.py:170`

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -211,6 +211,9 @@
                 return motor
 
-            r = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
-                                celulas_da_geometria=celulas_da_geometria).resultado
+            apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
+                                        celulas_da_geometria=celulas_da_geometria)
+            r = apuracao.motor.calcular_mes(
+                bs, ini, fim, tipo_escala=apuracao.esc.tipo_escala,
+                escala_colaborador=apuracao.esc, colaborador_id=c.id)
         except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
             r = None
```

## 17/12 12:16 · sessao 26d3436c0f3d · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir o RED e rodar as pendências com Django e Node.js | onde: app/folha/retrato_folha.py:1061

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A reabertura das portas importava `DESTRAVA` ao entrar na função e dava `ImportError` com o dublê do caso. `app/chamados/tests/e3_portas_apoio.py:18` | O import passou para `if folgas`, junto do único uso nessa função. `app/folha/retrato_folha.py:1061` | `test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:944` | O painel e a sonda chamam a função. A gaveta também lê o mapa `DESTRAVA`. `app/colaboradores/views.py:1076`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1112` |

A mudança ficou em `app/folha/retrato_folha.py:1061`. Na revisão dos demais acessos da obra, `folgas_do_mes_gravadas` calcula a condição do ramo e `datas_de_resposta_gravadas` já é chamada dentro de `if folgas` nos dois leitores. `app/folha/retrato_folha.py:1041`, `:1063`, `:1118`, `:1121`

**RED.** O caso do anexo deu `ImportError` na base, passou na cópia e voltou a dar o mesmo `ImportError` com o mutante em memória. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:973`, `app/folha/retrato_folha.py:1029` na base

**Rodada sem banco**

- **Folha:** 8 módulos, 114 testes contabilizados, zero erros ou falhas. Os 4 registros de pulo por falta de Node.js ou do renderizador Django ficam [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c6.py:263`, `:346`
- **E3:** 20 módulos, 291 testes contabilizados, 288 passaram. Os 3 erros por falta de `django.db` se repetiram com a fonte da base. Esses casos ficam [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:287`, `app/chamados/tests/test_e3_r3_c7_sem_banco.py:222`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:215`
- Os módulos `test_e3_mutantes_alvo` e `test_e3_porta_A_escritor_do_par` e as classes sem banco selecionadas de `test_e3_diff_sombra` e `test_e3_portas_tarefa` pararam no import de Django. Esses casos e a suíte completa ficam [nao verificado]. `app/chamados/tests/test_e3_mutantes_alvo.py:9`, `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:28`, `app/chamados/tests/test_e3_diff_sombra.py:7`, `app/chamados/tests/test_e3_portas_tarefa.py:21`

**Mutante.** Este patch devolve o import ao topo da função e restaura o `ImportError` do caso do anexo. `app/folha/retrato_folha.py:1061`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:973`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1026,6 +1026,7 @@
                             somente_com_destino=False, somente_estados=False):
     """Situação de cada data com ação e, quando pedidos, links da gaveta."""
     from chamados.services.tarefa_do_dia import chave_do_endereco, dono_e_acao_do_fio, link_do_endereco
+    from folha.fora_da_folha import DESTRAVA
     from folha.portas_retencao import (SEM_VERBO_POR_DATA, _destinos_publicados, acoes_por_data_gravadas,
                                       datas_de_resposta_gravadas, destinos_vigentes, dias_sem_acao_exigivel_na_foto,
                                       estado_da_data, folgas_do_mes_gravadas, portas_da_retencao)
@@ -1058,8 +1059,6 @@
             else:
                 dias[data] = estado_da_data(data, 'sem_portao', rotulo=f'{DEFINIR_FOLGA_DO_MES}. {ENCAMINHAR_FOLGA}')
         if folgas:
-            from folha.fora_da_folha import DESTRAVA
-
             for data in sorted(datas_de_resposta_gravadas(linha, folgas)):
                 dias[data] = estado_da_data(data, 'sem_acao_exigivel', rotulo=DESTRAVA['colab'])
         if somente_estados:
```

## 17/12 12:16 · sessao eac246320699 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o caso com e sem i_14 | onde: app/chamados/tests/test_desligado_porta_do_chamado.py:282

A pergunta nova, pelo caminho do código, é **`orfao_14h`**, do turno de **19/10/2026**, com `origem_marco='nominal'` e `via_resolucao=''`. O anexo `x_1_falha.txt` confirma a presença de uma pergunta na disputa nova. Os valores da linha gravada estão [nao verificado]. (`app/chamados/services/disputa_emissao.py:895`, `app/chamados/services/disputa_emissao.py:948`, `app/chamados/models.py:3171`)

1. Na fixture original, `saida_sem_entrada` correspondia à entrada das 08h. A abertura do chamado disparava o cartório, que remontava a grade a partir das batidas apuráveis. Sem batidas, a nova ata gravava também a saída das 17h como apagada. (`app/chamados/services/declaracao_texto.py:43`, `app/chamados/signals.py:243`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1516`)
2. O repasse lia a ata relavrada e mapeava `('fim', 'S')` para `orfao_14h`. A busca de `PerguntaDisputa.abrir` inclui o motivo na identidade. A entrada encerrada era devolvida intacta, enquanto a saída tinha outra identidade e ganhava uma linha na disputa nova. (`app/chamados/services/disputa_emissao.py:1292`, `app/chamados/services/declaracao_texto.py:45`, `app/chamados/models.py:3401`, `app/chamados/models.py:3582`, `app/chamados/models.py:3685`)

| Causa | Arquivo:linha | O que mudou | Assert que mata o mutante |
|---|---|---|---|
| A saída acesa na fixture não tinha batida. O rejulgamento expunha um segundo marco faltante, sem pergunta antiga encerrada. | `app/chamados/tests/test_desligado_porta_do_chamado.py:291`, `app/chamados/tests/test_desligado_porta_do_chamado.py:300` | A ata começa com as duas pontas apagadas. O teste lê os marcos pelo leitor de produção, tira cada motivo do mesmo mapa e confirma o carimbo `desligamento` em cada pergunta antiga. As datas e os asserts originais foram preservados. | `self.assertEqual(chamado.status_local, 'aberto')`, em `app/chamados/tests/test_desligado_porta_do_chamado.py:349`. |

O i_14 do anexo `x_2` se aplica em `app/chamados/services/disputa_emissao.py:922`. Ele troca `return motivos, not pergunta_gravada.encerrada_no_desligamento()` por `return motivos, True`. A porta ainda devolve a pergunta antiga intacta, então o assert de disputa sem perguntas passa. O `True` chega ao repasse, que chama `ch.analisar()` e grava `em_analise`. A comparação final com `aberto` é o RED esperado. (`app/chamados/models.py:3582`, `app/chamados/services/disputa_emissao.py:957`, `app/chamados/services/disputa_emissao.py:1297`, `app/chamados/catalogo/motor.py:112`, `app/chamados/tests/test_desligado_porta_do_chamado.py:347`)

Sintaxe Python e `git diff --check` conferidos no único arquivo alterado. Execução Django com e sem i_14 [nao verificado]. (`app/chamados/tests/test_desligado_porta_do_chamado.py:282`)

## 17/12 12:15 · sessao b33e840a4740 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: liberar a entrega | onde: app/folha/tests/test_retrato_folha_quadros.py:259

### 1. O que a varredura colhe

Colhe as **16 causas distintas** produzidas hoje. O diff altera apenas o arquivo de teste. `x_1_diff.txt:1`, `app/folha/causas.py:13–19`, `app/folha/causas.py:33–36`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–183`, `app/folha/retrato_folha.py:267–291`.

| Forma | Sítios e valores |
|---|---|
| Chave literal `'causa'` | `app/folha/causas.py:33` `indeterminado`, `app/folha/causas.py:36` `sem_furo`. |
| Keyword `causa=` com literal | `app/folha/causas.py:70` `sem_previsao_escala`, `:73` `sem_escala`, `:85` `orfa_isolada`, `:89` `indeterminado`, `:95` `realizado_zero`, `:98` `sem_furo`, `:102` `adesao_zero`, `:105` `escala_fase_nao_declarada`, `:112` `dias_trocados`, `:115` `falta_real`. |
| Valores do mapa literal `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`, `:15` `escala_fase_deslocada`, `:16` `escala_horario_errado`, `:17` `escala_ciclo_errado`, `:18` `escala_intervalo_errado`, `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`, `:154` `indeterminado`, `:156` `orfa_isolada`, `:160` `sem_furo`, `:162` `indeterminado`. |
| Repasses | Keyword em `app/folha/causas.py:79`, atribuição em `:150` e valor da chave `'causa'` em `:183`. O despacho também repassa os retornos do parcial em `:53` e do legado em `:55`. |

Ficam fora da coleta a docstring, os textos de evidência, a comparação com `indeterminado` e a condição `orfas` do ternário. A atribuição anotada aparece no teste sintético. `app/folha/causas.py:29–37`, `app/folha/causas.py:148`, `app/folha/causas.py:164–183`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`.

### 2. As duas isenções

Nenhuma esconde causa na cópia. O nome `causa` devolvido em `:183` recebe valor em todos os ramos de `:148–162`. Os dois acessos a `DA_REGUA[cls]` têm guarda de pertinência e repassam os seis valores colhidos no mapa literal. `app/folha/causas.py:13–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:147–162`, `app/folha/causas.py:183`.

### 3. Outras portas

- **Atributo e persistência.** O fechamento atribui `fechamento.causa_espelho` com o retorno do classificador ou `None` em caso de exceção, e persiste por `save()` ou `update()`. A lista repassa o JSON na chave `'causa'` e o template lê `r.causa.causa`. O selo cobra os valores na fonte do classificador. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`.
- **Tupla e chave atribuída.** O retrato desempacota `(_cid, _ce)`, lê `_ce.get('causa')`, grava em `_out[_cid]` e entrega o valor a `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. Previsto cego, faltas do dia e o chamado de régua degenerada carregam diagnósticos próprios, fora desse selo. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/escala/regua_defesa.py:72–76`.
- **Fila 1.** Uma futura escrita de causa no classificador por atributo, desempacotamento ou chave, inclusive mutação de `DA_REGUA`, pode escapar ao filtro de alvos `ast.Name`. O contrato s2 deixa essas formas fora da entrega. `app/folha/tests/test_retrato_folha_quadros.py:259–269`, `x_3_brief_s2.txt:19–20`.

### 4. O que os testes demonstram [nao verificado]

O teste com **texto solto na condição** passa mesmo com a visita indevida à condição. A varredura geral já ignora um literal solto. Seu vermelho em `m6` vem da perda da atribuição simples. O teste com **dicionário e keyword** derruba `m5`, exige as três pontas dos ternários aninhados e exige a coleta das duas formas na condição de um ternário fora de valor de causa. `app/folha/tests/test_retrato_folha_quadros.py:251–269`, `app/folha/tests/test_retrato_folha_quadros.py:335–351`, `x_9_red.txt:16–25`.

A igualdade entre fonte e mapa também passa se a coleta da atribuição local sumir, porque os valores atuais do parcial já aparecem no legado ou em `DA_REGUA`. O teste de `nova_simples` e o mutante que acrescenta uma causa exclusiva do parcial cobrem essa lacuna. Os vermelhos adicionais de `m1` e `m6` acompanham as regras removidas, como detalhado abaixo. `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/tests/test_retrato_folha_quadros.py:324–325`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`, `x_9_red.txt:2–5`, `x_9_red.txt:14–15`, `x_9_red.txt:19–25`.

### 5. Laudo anterior e ordem de visita

Os dois bloqueios de `x_4` estão corrigidos. O `continue` poda a subárvore da condição de um ternário que dá valor a causa, e `x_5` entrega os patches. Fora dessas subárvores, a fila visita os filhos em largura na ordem de `ast.iter_child_nodes`, até eventual erro de valor desconhecido previsto no contrato. `_colher` roda no nó que dispara a coleta e marca as condições antes de a fila chegar aos descendentes, inclusive nas duas pontas de ternários aninhados. Assim, a ordem de visita não deixa uma condição escapar antes da marcação. `x_4_laudo_anterior.txt:3–4`, `x_2_brief.txt:18–19`, `x_3_brief_s2.txt:16`, `app/folha/tests/test_retrato_folha_quadros.py:230–269`, `x_5_patches_red.txt:1–71`.

### 6. Patches do RED

Os seis patches têm três linhas de contexto de cada lado e passaram em `git apply --check` contra a cópia. O cabeçalho de `m2` aponta para `:248` e o contexto aplica em `:256`, com deslocamento de oito linhas. Cada alteração explica os vermelhos registrados. `x_5_patches_red.txt:1–71`, `app/folha/tests/test_retrato_folha_quadros.py:256`, `x_9_red.txt:2–25`.

| Mutante | Regra quebrada e teste que cobra | [nao verificado]
|---|---|
| `m1_perde_a_2a_ponta` | Retira a coleta de `orelse`. Falham o teste da segunda ponta e os dois subcasos do ternário aninhado. `x_5_patches_red.txt:4–11`, `app/folha/tests/test_retrato_folha_quadros.py:331–351`, `x_9_red.txt:2–5`. |
| `m2_perde_a_anotada` | Retira `AnnAssign`. Falham a coleta de `nova_anotada` e a exigência de erro para valor anotado desconhecido. `x_5_patches_red.txt:15–23`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:6–8`. |
| `m3_cala_o_desconhecido` | Retira o `AssertionError`. Falham os quatro subcasos que exigem `linha 2: Call`. `x_5_patches_red.txt:27–35`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:9–13`. |
| `m4_causa_nova_na_producao` | Introduz `causa_nova_parcial` só no parcial. O selo fonte → mapa acusa a chave sem tipo. `x_5_patches_red.txt:39–47`, `app/folha/causas.py:160`, `app/folha/tests/test_retrato_folha_quadros.py:369–374`, `x_9_red.txt:14–15`. |
| `m5_le_a_condicao` | Retira a poda e deixa `so_condicao` entrar nos dois subcasos, por dicionário e por keyword. `x_5_patches_red.txt:51–59`, `app/folha/tests/test_retrato_folha_quadros.py:339–351`, `x_9_red.txt:16–18`. |
| `m6_sem_atribuicao_simples` | Restringe a coleta de `causa` à anotada. Falham a coleta simples, quatro casos de ternário dependentes dela e o subcaso de atribuição simples com valor desconhecido. `x_5_patches_red.txt:63–71`, `app/folha/tests/test_retrato_folha_quadros.py:324–358`, `x_9_red.txt:19–25`. |

O bloqueio de entrega de `x_6` está fechado. O recorte registra 118 testes com `rc=0` na candidata. Reexecução local da suíte, identidade Git da cópia pelo hash e comportamento em produção ficam [nao verificado]. `x_6_laudo_s3.txt:1–3`, `x_2_brief.txt:26–32`, `x_3_brief_s2.txt:22–26`, `x_5_patches_red.txt:1–71`, `x_9_red.txt:1`. [nao verificado]

## 17/12 12:05 · sessao 600e5cb5d629 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | sondas 4 | proximo: medir na sombra antes de abrir vaga | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

A cópia está no diretório do hash informado. A identidade do commit, a execução das sondas na sombra e a existência de dinheiro errado já exportado ficam [nao verificado]. A entrada pede colaboradores e dias afetados. Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. O BACKLOG já registra o mapa de furos como obra, com `~750` consultas adicionais ainda por medir. `CLAUDE.md:233–238` · `app/docs/BACKLOG.md:1186`

### 1. BACKFILL-ATO-DO-DIA-REABRIR

**Confirmado.** `ato_do_dia` lê a tarefa no `agora` da rodada, mas chama a porta de reabertura só com `hoje`. Põe toda resposta diferente de `None` em `reabrir_credor`, inclusive recusa, e monta esse plano sem consultar a oferta de Responder da mesma pergunta. O executor também omite `agora`. A porta usa esse argumento na leitura composta e no juízo de vitalidade. As 911 ofertas de Responder e as 716 recusas registradas no BACKLOG ainda não dão o total de pessoas nem de dias-pessoa [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–117,213–226` · `app/chamados/services/disputa_emissao.py:1961–1988,2021–2023` · `app/chamados/services/tarefa_do_dia.py:808–835` · `app/docs/BACKLOG.md:786`

**Em voo.** O x_2 lista o comando em **API-RETIDOS-ROTULO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. Também lista a tarefa na primeira e a porta de reabertura em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e **DESLIGADO-PORTA-DO-CHAMADO**. O BACKLOG registra API-RETIDOS-ROTULO como fechada, com a parte do backfill sem pouso. A reserva efetiva desse arquivo pela API fica [nao verificado]. `x_2_em_voo.md:17–19,46–60,101–109` · `app/docs/BACKLOG.md:809`

**Universo da sonda.** Alvos do plano de `--aplicar` na competência corrente de cada empresa visível, usando a guarda, o censo e o complemento do comando. Conta dias-pessoa com pelo menos uma pergunta que seria reaberta e que tem Responder no app, recusas do plano e divergências ao passar o instante da rodada. `bloqueados_no_plano` conta dias barrados antes do executor. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,241–285,386–399,407–448` · `app/chamados/services/tarefa_do_dia.py:672–684,814–815`

BACKFILL-ATO-DO-DIA-REABRIR
```python
import logging
import signal
from collections import Counter, defaultdict
from datetime import date
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.management.commands import backfill_fio_morto_e4b as B
from chamados.services import disputa_emissao as D, tarefa_do_dia as T
from chamados.services.vigia_fio import PAPEL_LISTA_SEM_RESPOSTA
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from ponto.janelas import janela_atual
from ponto.services.fechamento import empresas_com_competencia_guardada

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
pares = defaultdict(set)

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir_dia(colab, dia, papel, agora, hoje):
    julgar_porta = T._portas_da_tarefa
    reabrir = D.reabrir_credor_de_pergunta_viva
    tarefas, respostas = {}, {}

    def ler_porta(saida, alimentacao, *args, **kw):
        julgar_porta(saida, alimentacao, *args, **kw)
        tarefas[saida["colaborador_id"], saida["dia_do_turno"]] = (
            saida, kw["pendentes_app"]
        )

    def ler_reabertura(pergunta, **kw):
        resposta = reabrir(pergunta, **kw)
        respostas[pergunta.pk] = resposta, reabrir(pergunta, **dict(kw, agora=agora))
        return resposta

    with patch.object(T, "_portas_da_tarefa", ler_porta), \
         patch.object(D, "reabrir_credor_de_pergunta_viva", ler_reabertura):
        _, pids, _ = B.ato_do_dia(colab, dia, agora, hoje=hoje, pela_guarda=True)

    tarefa, pendentes = tarefas[colab.pk, dia]
    porta = T.porta_da_tarefa(tarefa) or {}
    planejadas = set(pids.get("reabrir_credor", ()))
    com_responder = {
        i["pergunta_id"] for i in tarefa["instancias"]
        if i["pergunta_id"] in pendentes
        and any(a["acao"] == T.RESPONDER and a["de"] == T.COLABORADOR for a in i["acoes"])
    } if porta.get("rota") == "porta_app" else set()
    bloqueado = bool(pids.get("limbo") or pids.get("bang")
                     or papel == PAPEL_LISTA_SEM_RESPOSTA)
    recusas = sum((respostas[p][0] or "").startswith("recusa:") for p in planejadas)
    reabriria = any(respostas[p][0] == "reabriria" for p in planejadas & com_responder)
    return recusas, {
        "medidos": True,
        "tarefa_nao_sei": tarefa["nao_sei"],
        "bloqueados_no_plano": bloqueado,
        "recusa_no_plano": recusas > 0,
        "reabriria_com_responder": reabriria and not bloqueado,
        "diverge_com_agora": any(a != b for a, b in respostas.values()),
    }

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.localtime()
    hoje = agora.date()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '30s'")
        with connection.execute_wrapper(contar):
            for empresa in empresas_visiveis():
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        _, fim = janela_atual(hoje, empresa)
                        comp = (fim.month, fim.year)
                        if empresas_com_competencia_guardada(*comp, empresa_id=empresa.pk):
                            n["empresas_guardadas"] += 1
                            continue
                        rel, linhas = B._alcance([empresa.pk], hoje, agora, competencia=comp)
                        no_censo = {tuple(x[1:3]) for x in rel["alcance_dias"]}
                        complemento = B._complemento_classe_e([empresa.pk], hoje, competencia=comp)
                        linhas += [x for x in complemento if tuple(x[1:3]) not in no_censo]
                        alvos = {(x[1], date.fromisoformat(x[2])): x[7] for x in linhas}
                        colabs = Colaborador.objects.in_bulk({cid for cid, _ in alvos})
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_universo"] += 1
                    continue
                for (cid, dia), papel in sorted(alvos.items()):
                    pares["universo"].add((cid, dia))
                    falhas = n["erros_sql"]
                    try:
                        with transaction.atomic():
                            recusas, resultado = medir_dia(colabs[cid], dia, papel, agora, hoje)
                            if n["erros_sql"] != falhas:
                                raise RuntimeError()
                    except Exception:
                        n["erros_caso"] += 1
                        continue
                    n["perguntas_recusadas"] += recusas
                    for chave, vale in resultado.items():
                        if vale:
                            pares[chave].add((cid, dia))
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

for chave in ("universo", "medidos", "tarefa_nao_sei", "bloqueados_no_plano",
              "recusa_no_plano", "reabriria_com_responder", "diverge_com_agora"):
    n[chave + "_colaboradores"] = len({cid for cid, _ in pares[chave]})
    n[chave + "_dias"] = len(pares[chave])
print(dict(n))
```

### 2. ANEXO-ORFAO-REABRIR-SOB-ATOMIC / LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT

**Confirmado o defeito transacional.** A reabertura salva dentro de `_ato_com_anexo`, a decisão roda sob `atomic` e a rejeição de ausências de férias também salva dentro de `atomic`. Os três caminhos chegam ao `post_save` que chama `_julgar_dias` sem `usando_savepoint`. Assim, uma falha SQL antes do isolamento interno do cartório pode abortar a transação do ato e ser capturada por `engolir`. O nome “anexo órfão” exige prova adicional. `_ato_com_anexo` já tenta apagar o arquivo recém-gravado se uma exceção escapar, e a existência de órfão real fica [nao verificado]. `app/ponto/services/ausencia.py:301–317,1132,1194–1198,1266,1484–1512,1669–1683` · `app/ponto/signals.py:97–114,179–183` · `app/ponto/services/cartorio.py:2397–2416` · `app/core/observ.py:86–91`

**Em voo.** O receiver em `app/ponto/signals.py` está livre na lista fornecida. As portas chamadoras em `app/ponto/services/ausencia.py` cruzam **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, que também lista o cartório. `x_2_em_voo.md:1–250`, especialmente `x_2_em_voo.md:20–25,149–153`

**Menor prova.** Leitura de linhas atuais não recupera o erro SQL de um ato desfeito. Em teste descartável com PostgreSQL, injetar um `SELECT 1/0` antes do primeiro isolamento do julgamento, fazer um ato por cada uma das três portas reais e conferir o estado persistido após sair do `atomic`. Na reabertura, usar um anexo novo e conferir também o storage. A incidência histórica exigiria o registro da falha correlacionado ao ato e aos respectivos dias-pessoa [nao verificado]. `app/ponto/signals.py:102–114,151–164,179–183` · `app/ponto/services/ausencia.py:286–317,1484–1512` · `app/core/observ.py:73–91`

### 3. LOTE7-RELOGIO-LINHA-SEM-FIM

**Confirmado o custo.** `_acordar_projecao` lê o relógio e pergunta pelo último fechamento derivado quando encontra insumo alterado com `data_fim=None`. Só depois chama `dias_da_ausencia`, que devolve um único dia para tipos sem alcance em aberto. O conjunto de dias sai certo nesse caso. `app/ponto/services/ausencia.py:180–189,215–233` · `app/ponto/turnos.py:2922–2935`

**Em voo.** `ausencia.py` cruza **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. O juiz de alcance em `turnos.py` cruza **ACORDA-NA-PORTA-USO**. `x_2_em_voo.md:4–5,20–25,149–153`

**Universo da sonda.** Ausências sem fim explícito iniciadas nos últimos 45 dias, incluindo hoje, em empresas visíveis. A sonda usa o insumo real da folha, testa o alcance pelo juiz real e simula a retirada de uma linha por vez. Executa `_acordar_projecao` e o teto real. Intercepta só a escrita final, registrando o intervalo que receberia a invalidação. As consultas do teto são as dispensáveis nessa simulação de uma linha, e a frequência de atos reais fica [nao verificado]. `app/ponto/services/ausencia.py:164–189,215–233,1283–1286,1693–1695`

LOTE7-RELOGIO-LINHA-SEM-FIM
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.queries import empresas_visiveis
from ponto.models import Ausencia
from ponto.services import ausencia as A, fechamento as F
from ponto.turnos import dias_da_ausencia

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, consultas_teto=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, afetados = set(), set()
teto_real = A._teto_da_linha_aberta
em_teto = False

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    n["consultas_teto"] += int(em_teto)
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def teto(*args, **kw):
    global em_teto
    em_teto = True
    try:
        return teto_real(*args, **kw)
    finally:
        em_teto = False

def medir(a):
    insumo = A._insumo_da_folha([a.pk])
    if a.pk not in insumo:
        return False, False
    tipo, dia, fim, *_ = insumo[a.pk]
    if dias_da_ausencia(tipo, dia, fim, dia, dia + timedelta(days=1)) != [dia]:
        return True, False
    trechos = []

    def observar(_colab, inicio, *, ate, motivo):
        trechos.append((inicio, ate))
        return 0

    antes = n["consultas_teto"]
    with patch.object(A, "_teto_da_linha_aberta", teto), \
         patch.object(F, "invalidar_fechamento", observar):
        A._acordar_projecao(a.colaborador, insumo, {}, motivo="sonda")
    if trechos != [(dia, dia)]:
        raise RuntimeError()
    return True, n["consultas_teto"] > antes

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    hoje = timezone.localdate()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = Ausencia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(), data_fim__isnull=True,
                data__range=(hoje - timedelta(days=44), hoje),
            ).select_related("colaborador__empresa").order_by("pk")
            for a in qs.iterator(chunk_size=200):
                n["linhas_visitadas"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        entra_na_folha, custo = medir(a)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (a.colaborador_id, a.data)
                if entra_na_folha:
                    medidos.add(par)
                if custo:
                    afetados.add(par)
                    n["linhas_afetadas"] += 1
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

n.update(colaboradores_medidos=len({c for c, _ in medidos}), dias_medidos=len(medidos),
         colaboradores_afetados=len({c for c, _ in afetados}), dias_afetados=len(afetados))
print(dict(n))
```

### 4. VETO-IMPRESSAO-NUNCA-BATEU

**Confirmada a omissão no hash.** No ramo sem adesão, a impressão é montada sem veto e a igualdade com a impressão gravada bloqueia a lavra. O ramo normal passa o motivo do veto. Uma mudança só nesse insumo passa despercebida pela guarda do primeiro ramo. Mudança efetiva de veredito, cobrança ou valor exportado fica [nao verificado]. `app/ponto/services/cartorio.py:500–518,1417–1429,1474–1488,1498–1521,1549–1557,1631–1637`

**Em voo.** `cartorio.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. A régua consultada pelo juiz de veto está em **DESLIGADO-PORTA-DO-CHAMADO**. `x_2_em_voo.md:46–78,149–153` · `app/ponto/services/furos_vetados.py:30–47`

**Universo da sonda.** Células dos 30 dias anteriores a hoje, em empresas visíveis, com carimbo e veredito gravado `nunca_bateu`, na competência que o juiz de entrega declara não entregue. Mede a exposição atual: a rodada comum pula, o controle forçado entra no ramo e acrescentar o veto atual aos mesmos argumentos muda o hash real. A menor prova histórica é um par de fotos do mesmo dia com mudança isolada de veto e os demais insumos preservados. Se a questão for o efeito no veredito, comparar também duas lavras reais em teste descartável, com competência aberta. `app/chamados/services/vigia_fio.py:839–860` · `app/ponto/services/cartorio.py:1474–1495,1513–1521,2397–2403,2488–2501`

VETO-IMPRESSAO-NUNCA-BATEU
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from ponto.services import cartorio as C
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, expostos = set(), set()
imprimir = C.impressao_insumos
entregues = {}

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir(cel, agora):
    colab, dia = cel.colaborador, cel.data
    if competencia_do_dia_entregue(dia, colab.empresa, memo=entregues) is not False:
        return False, False
    chamadas = []

    def observar(*args, **kw):
        imp = imprimir(*args, **kw)
        chamadas.append((args, kw, imp))
        return imp

    with patch.object(C, "impressao_insumos", observar):
        normal = C.julgar_celula(colab, dia, agora=agora, apply_=False)
    if normal is None:
        raise RuntimeError()
    if not normal["pulados"] or normal["nunca_bateu"]:
        return True, False
    motivo = motivo_do_veto(colab, vinculo_do_emissor(colab, dia), dia)
    if not motivo:
        return True, False
    controle = C.julgar_celula(colab, dia, agora=agora, apply_=False, forcar=True)
    if controle is None:
        raise RuntimeError()
    if not controle["nunca_bateu"]:
        return True, False
    (args, kw, imp), = chamadas
    return True, imprimir(*args, **dict(kw, veto=motivo)) != imp

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = CelulaDia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(),
                data__gte=hoje - timedelta(days=30), data__lt=hoje,
                julgada_em__isnull=False, veredito="nunca_bateu",
            ).select_related("colaborador__empresa").order_by("pk")
            for cel in qs.iterator(chunk_size=200):
                n["dias_visitados"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        medido, exposto = medir(cel, agora)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (cel.colaborador_id, cel.data)
                if medido:
                    medidos.add(par)
                if exposto:
                    expostos.add(par)
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    

[truncado em 20000 de 27434 caracteres]

## 17/12 12:03 · sessao d7d76912e3e4 · REGUA-DO-PERIODO · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir os REDs do Esmeril e preparar o pouso próprio do vigia | onde: app/docs/BACKLOG.md:1809

## 1. Mapa

- **Esmeril. Defeito confirmado.** `assinaturas_do_colab` resolve o vínculo em `fim`, fabrica o motor CCT na data `ini` com o tipo desse vínculo e entrega o mesmo vínculo à janela inteira. A1 sinaliza atraso ou saída antecipada acima de 180 minutos em pelo menos três datas distintas. A6 pega o maior grupo de períodos com HE de pelo menos 10 minutos, agrupados por `round(minutos_extra / 10)`, e exige três ocorrências. A6 pode repetir uma data. Ambos usam a data civil local da entrada para listar a ocorrência. Uma exceção do motor deixa A1 e A6 ausentes do retrato. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:172`, `app/ponto/services/esmeril_espelho.py:178`.
- **Quem lê A1 e A6.** O copiloto com pessoa calcula na hora. Para a frota, lê o agregado da lavra. O cron diário das 08:52, depois do cartório, roda `esmeril_espelho --apply` e grava os sinais no `MetricaSnapshot`, com cópia JSON para inspeção. A tela e o PDF **Cadastro x Realidade** leem a lavra, apresentam as assinaturas e suas contagens. A prévia de validação do DP mostra os códigos no bloco **sem marco**, quando há vínculo e a linha chega a esse ramo. O placar de operação lê o agregado pelo comando do Esmeril. `mensageria/nucleo/ferramentas.py:1043`, `app/api/views_mensageria.py:1808`, `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:323`, `app/ponto/services/esmeril_espelho.py:344`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1141`, `app/chamados/views_cobrar.py:386`, `app/chamados/services/validacao.py:1356`, `bin/placar_code.sh:381`.
- **Efeitos do Esmeril.** A1 e A6 são sinais de `juiz`, guardados na foto. As duas rotas de pauta da supervisão selecionam assinaturas de cadastro. O cron das 09:05 está em DRY. No caminho de dinheiro da folga trabalhada, `so_escala=True` retorna A2/A8 antes do motor de A1/A6. Há um efeito indireto de tela: qualquer assinatura pode colocar a pessoa na foto e disparar o cálculo de uma proposta de escala. Aplicar a proposta exige um POST de gestor pela porta do vínculo. `app/ponto/services/esmeril_espelho.py:14`, `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:241`, `app/ponto/services/esmeril_espelho.py:383`, `app/ponto/services/pautas_do_esmeril.py:14`, `app/config/crons.py:695`, `app/escala/services/escala_certa.py:27`, `app/escala/views.py:495`, `app/escala/regua_defesa.py:283`.
- **Vigia. Defeito confirmado nos dois lados da comparação.** Resolve o vínculo em `hoje`, usa `get_motor` com o tipo dele para toda a janela e reaproveita esse motor para parametrizar `turnos_via_autoridade`. Compara a soma dos minutos trabalhados em `periodos` e `periodos_ft` com a união da cobertura dos turnos fechados, descontados os intervalos reconhecidos. O cron de domingo às 08:35, após `reconciliar_vinculo`, encaminha o total e os 15 piores para `vigia_motor.log`. Acima do teto, o comando escreve o alerta e sai com **RC 2**, apesar da docstring antiga dizer 1. O placar lê o RC do envelope e marca `ALARME`. Esse RC não abre pauta de cron quebrado. O corpo do vigia só emite saída e código de retorno. Leitor do **total numérico** em tela, copiloto, lista DP ou no “cron de alertas” citado pela docstring [nao verificado]. `app/ponto/management/commands/vigiar_motor_autoridade.py:1`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/management/commands/vigiar_motor_autoridade.py:98`, `app/config/crons.py:643`, `bin/cron_run.sh:11`, `bin/cron_run.sh:27`, `app/core/management/commands/pipeline_placar.py:78`, `app/core/management/commands/pipeline_placar.py:132`.

## 2. A porta existente

**`apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *, competencia=None, celulas_da_geometria=None, batidas_da_geometria=None, carregar_bordas_da_geometria=False)`**. É a extração do escritor que os dois leitores podem consumir em memória. A porta resolve os dias por vínculo, chama `montar_motor(esc, fatia_ini, fatia_fim)` e compõe o resultado. Entrega `dias_cobertos`, `regua_por_dia`, `regua_por_fatia`, `dia_da_jornada` no resultado e contexto por período FT. O `motor` devolvido é o da última fatia executada. `app/ponto/services/fechamento.py:85`, `app/ponto/services/fechamento.py:167`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:440`.

- **Alimentação e custo.** Batidas, células e vínculos chegam carregados. A carga ordinária custa uma consulta de batidas, uma de células e uma de vínculos, com uma segunda se faltar geradora pedida em `mais=`. O mapa de células evita a consulta por dia dentro da fatia. Com `carregar_bordas_da_geometria=True`, a porta pode consultar as duas pontas externas sob demanda e memoriza o dono encontrado. Feriados, ausências e memos pertencem à montagem do chamador. `dias_falta` é **saída somada** e `datas_falta` é **saída concatenada**. Faltas por dia previsto exigem alimentar previsto e justificativas. O total de SQL e a duração dos dois leitores após a troca [nao verificado]. `app/ponto/turnos.py:3014`, `app/escala/alimentacao.py:54`, `app/escala/alimentacao.py:150`, `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:335`, `app/ponto/motor_calculo_v2.py:2886`.
- **Montagem pronta para espelho.** `autoridade_do_periodo(colaborador, ini, fim, *, competencia=None)` já chama a porta e carrega feriados pelo vínculo de cada dia, inclusive no dia de margem de cada lado, folgas, previstos, justificativas, ausências que suprimem previsto e abonos de dia inteiro. Alimenta `_previsto_min` e `_intervalo_desc_min` para a janela toda, com uma consulta de folgas e uma carga adicional de todos os vínculos por pessoa, fora do laço. Feriados e ausências têm cargas próprias, e `get_motor_cct` consulta o switch a cada montagem. O ramo do espelho sem nenhuma vigência também tem comportamento próprio. `app/ponto/services/espelho.py:1021`, `app/ponto/services/espelho.py:1070`, `app/ponto/services/espelho.py:1115`, `app/ponto/services/espelho.py:1140`, `app/ponto/services/espelho.py:1179`, `app/ponto/services/espelho.py:1212`, `app/ponto/services/efeito_ausencia.py:28`, `app/escala/alimentacao.py:83`, `app/core/regua_cct.py:442`.
- **Encaixe proposto.** Os dois chamam `apurar_por_fatia` com a alimentação do próprio leitor. No Esmeril, a data da CCT passa a ser `fatia_ini`, com o vínculo da fatia e a cobertura de ausência inteira já usada pelo sinal. No vigia, fica `get_motor`, e a comparação usa os mesmos vínculos e a mesma geometria de cada lado, com consolidação por colaborador. Passar o motor final devolvido pela porta à janela inteira repetiria o defeito no lado da autoridade do vigia. `app/ponto/services/esmeril_espelho.py:167`, `app/ponto/services/espelho.py:1150`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:208`, `app/ponto/management/commands/vigiar_motor_autoridade.py:57`, `app/ponto/motor_calculo_v2.py:501`, `app/docs/BACKLOG.md:1809`.

## 3. Censo fechado das chamadas na cópia

| Classe | Resultado do censo |
|---|---|
| Escritor | `recalcular_fechamento_mes` chama a porta por vigência, com vínculo por fatia. O segundo `calcular_mes` do escritor é o ramo O85 sem vínculo, cuja soma fica restrita aos dias órfãos. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1039`. |
| Leitor de rotina | Os dois alvos são os chamadores que passam um vínculo para uma janela que pode ter mais de um. O espelho já fatia quando há vigência e só chama direto no ramo sem vigência. O PDF lê o espelho. O `folha/export.py` ainda escolhe um ciclo pelo fim da competência para eventos do TXT e está fora do recorte. Esse sítio lê o ciclo diretamente, sem chamada a `calcular_mes`. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/management/commands/vigiar_motor_autoridade.py:51`, `app/ponto/services/espelho.py:1212`, `app/relatorios/pdf_espelho.py:240`, `app/folha/export.py:341`, `app/folha/export.py:388`. |
| Comando de obra | `diff_espelho_alimentacao` tem braços A/B com um vínculo, como controle do DIFF. Seu braço C amplia a lista usada na alimentação, mas `_motor` ainda faz uma chamada única com `esc`/`te`. `diff_extrato_parcial` reproduz o lado histórico, com a escala ativa, para comparar com `DiaPago`. São comandos por ato. `diff_reclassificar_partido`, `plano_b_no_dinheiro`, `folga_que_sumiu` e `desvio_o68b` instrumentam as chamadas do escritor. `app/ponto/management/commands/diff_espelho_alimentacao.py:41`, `app/ponto/management/commands/diff_espelho_alimentacao.py:107`, `app/relatorios/management/commands/diff_extrato_parcial.py:68`, `app/config/crons.py:1009`, `app/config/crons.py:1110`, `app/ponto/management/commands/diff_reclassificar_partido.py:139`, `app/ponto/management/commands/plano_b_no_dinheiro.py:80`, `app/ponto/management/commands/folga_que_sumiu.py:55`, `app/ponto/management/commands/desvio_o68b.py:79`. |
| Teste | Há chamadas diretas com vínculo único em fixtures de motor, como a de virada e a de intermitente. O selo atual do Esmeril tem assertivas para A4/A8, e a bateria de herança já tem casos por fatia e de vínculo único. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:213`, `app/ponto/tests/test_intermitente.py:44`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |

## 4. Contrato de entrada

| | Esmeril | Vigia |
|---|---|---|
| Fonte, janela e unidade | Células e turnos do colaborador. Para A1/A6, batidas apuráveis com um dia de margem de cada lado e motor CCT. Janela da competência mais antiga ainda aberta com lastro de célula até ontem. Saída por **colaborador × assinatura**, em ocorrências e datas. `app/ponto/services/esmeril_espelho.py:38`, `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`. | Batidas apuráveis de `hoje - --dias` até hoje, datas inclusivas. O padrão `31` alcança 32 datas civis. Motor de classe escolhida pelo vínculo, sem injeção CCT. Unidade do DIF é **minuto líquido por colaborador**, com classificação por classe do motor e um colaborador por entrada do total. `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`. |
| Universo e exclusões atuais | Na frota, ativos em empresa ativa e em rollout, com login no formato exigido e vigência hoje, excluídos os isentos. A consulta individual passa direto ao serviço e não reaplica esse filtro de frota. A1/A6 exigem célula na janela e vínculo com tipo no fim. Não há filtro de intermitente. Um buraco interno não tem guarda de vínculo por dia no cálculo antigo. Quem já está desligado fica fora da varredura de frota. `app/colaboradores/queries.py:24`, `app/colaboradores/queries.py:50`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:231`, `app/api/views_mensageria.py:1815`. | `situacao='ativo'` e `isento_ponto=False`, sem o filtro de rollout do Esmeril. Pula se no fim falta vínculo ou tipo, se o `tipo_ciclo` final é intermitente ou se faltam batidas. Quem já está desligado fica fora, mesmo se trabalhou no começo da janela. Buracos internos e intermitência histórica ficam sujeitos à escala final no cálculo atual. `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58`. |
| Escala da sonda | **538 medidos**, **122 colaboradores / 4.581 dias** com outro vínculo, **84 / 3.278** com outro tipo. `x_medida.txt:3`. | **497 medidos**, **41 colaboradores / 610 dias** com outro vínculo, **26 / 385** com outro tipo. `x_medida.txt:3`. |

A fonte de batidas apuráveis exclui as retratadas e inclui as pendentes de DP. A sonda conta exposição à escolha de vínculo ou tipo. Delta real de A1/A6, novo total DIF e efeito monetário da troca [nao verificado]. `app/ponto/turnos.py:2992`, `x_medida.txt:3`.

## 5. Matriz de REDs

São casos para o construtor escrever pela regra antes da mudança, exercitando a entrada dos dois leitores. Execução e resultado dos novos REDs [nao verificado]. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:52`.

| Caso | Resposta da regra e assertiva do RED |
|---|---|
| **Troca no meio, tipos diferentes** | Cada jornada usa vínculo, tipo e marcos vigentes no seu dia. No Esmeril, apurar as duas fatias e só depois aplicar os limiares de recorrência à janela. No vigia, somar os minutos dos dois lados por colaborador após comparar a mesma cobertura por fatia. O RED precisa pegar o tipo final emprestado aos primeiros dias, inclusive se o contador agregado coincidir. `app/docs/BACKLOG.md:1809`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/esmeril_espelho.py:181`, `app/ponto/management/commands/vigiar_motor_autoridade.py:60`. |
| **Troca no meio, mesmo tipo** | Dois vínculos com o mesmo tipo e fases diferentes continuam respondendo por seus próprios dias. Monte um dia que é trabalho na fase antiga e folga na nova. O RED confere o vínculo por identidade e preserva a classificação desse dia pela fase antiga, mesmo com a mesma classe de motor. `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:358`, `app/ponto/motor_calculo_v2.py:2613`. |
| **Turno cruza meia-noite na troca** | Pela L-085, `19:00–04:30` e `05:30–07:00`, com uma hora de pausa, dão **660 min na jornada iniciada na véspera**, uma vez. A volta da pausa fica nessa jornada mesmo se coincidir com o início do vínculo novo. O RED confere o dia publicado, a cobertura líquida do vigia e a ausência de duplicação nos períodos que alimentam A1/A6. `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:350`, `app/ponto/tests/test_ramo2_heranca_vao.py:559`. |
| **Buraco entre vínculos** | Um par isolado de duas horas dentro do buraco fica fora de A1/A6 e de ambos os lados da comparação do vigia. O dia fica fora de `dias_cobertos` e sem falta prevista criada pelos leitores. As **120 min** continuam no tratamento O85 do escritor, em `horas_trabalhadas`. O RED inclui batida no buraco para distinguir a regra de uma janela simplesmente vazia. `app/ponto/services/fechamento.py:213`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:979`. |
| **Vínculo único** | Com vigência cobrindo a janela e a mesma alimentação, a composição de uma única fatia conserva A1/A6, minutos, DIF e RC. Um turno `08:00–17:00` com pausa `12:00–13:00` dá **480 min** em ambos os lados do vigia e **DIF 0**. Este é o controle de invariância da matriz. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:421`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |
| **Uma fatia intermitente** | No Esmeril, a fatia usa `MotorIntermitente`. Trabalho realizado continua apurável sem virar folga trabalhada pela ausência de previsão. Para o vigia, a decisão técnica proposta preserva o filtro de entrada pelo vínculo final. Se ele for regular, a fatia intermitente anterior fica fora **dos dois lados** da comparação e a regular permanece. Se o vínculo final for intermitente, a pessoa segue fora da rodada. O RED cobre os dois sentidos. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/motor_calculo_v2.py:2613`, `app/ponto/motor_calculo_v2.py:3949`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `.claude/skills/paradas-e-avais/SKILL.md:40`. |

## 6. Leis herdadas, pouso e teto [nao verificado]

- **Forma da cura.** L-001/L-002 e LEI-AKITA mandam consumir a autoridade existente. L-099 põe a divergência estrutural no Code e o cadastro faltante na lista do admin. L-085/O85 respondem às bordas. L-095 protege a lavra de dinheiro e L-110/L-114 separam RED pela regra da medida de exposição. A obra é mão única pelo caminho `ponto/`, com motor em zona inviolável e `!` para tocar o gravado de exportada. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:115`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/CORTES.md:646`, `CLAUDE.md:118`, `CLAUDE.md:158`, `CLAUDE.md:189`.
- **Vigia tem pouso próprio.** A linha da obra o classifica expressamente como instrumento. L-105 e o corte `RAIA-VERDE-POUSA` põem o produto primeiro e o instrumento em outro pouso. L-107 rege merge e deploy no mesmo ato. `app/docs/BACKLOG.md:1809`, `app/docs/LEIS.md:133`, `app/docs/LEIS.md:135`, `app/docs/CORTES.md:50`.
- **Teto 20.** A cura abre com `--limiar-min=15` e `--max-dif=20`. O limite é **mais de 20 colaboradores** com **`abs(DIF) > 15 min`**. Os 41 da sonda contam vínculos divergentes e não respondem a esse alarme. Manter o limiar e o teto é a decisão técnica proposta. Se a medição pela função real trouxer motivo para recalibrar o instrumento, o Code decide o ajuste técnico com a medida registrada. Regra nova exige corte literal do Ronald. `app/ponto/management/commands/vigiar_motor_autoridade.py:28`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`, `x_medida.txt:3`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/LEIS.md:140`.

## 7. Arquivos e obras em voo

**Duas fatias, dois pousos.** A primeira toca `app/ponto/services/esmeril_espelho.py` e os REDs de A1/A6, aproveitando `app/ponto/tests/test_esmeril_espelho.py`. A segunda toca `app/ponto/management/commands/vigiar_motor_autoridade.py` e os REDs do comando. Os dois alvos diretos estão livres no mapa fornecido. A porta de fechamento é dependência de leitura e consta em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, **PAR-PELO-TURNO** e **PREVISTO-ZERADO-SEM-GUARDA**. O adaptador do espelho está em **HJ-071**. `folha/export.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e sua pergunta de lei pertence ao recorte do TXT. A decisão de desenho deste dossiê é concentrar o diff nos consumidores e seus REDs. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/docs/BACKLOG.md:1809`, `x_arquivos_em_voo.md:1`, `x_arquivos_em_voo.md:137`, `x_arquivos_em_voo.md:157`, `x_arquivos_em_voo.md:164`, `x_arquivos_em_voo.md:206`, `x_arquivos_em_voo.md:224`.

## 8. Perguntas de lei

**0. Abre.** A autoridade da fatia, a jornada na virada, o buraco e o pouso têm resposta escrita. O encaixe do vigia e a manutenção do teto são decisões técnicas no recorte atual. A pergunta do TXT fica na linha que já a registra. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:979`, `app/docs/LEIS.md:133`, `CLAUDE.md:199`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/BACKLOG.md:1809`.

## 9. Padrão

`padrao=single source of truth / um juiz por pergunta`. O mesmo laço de vigências que serve ao escritor responde pela régua do período para os dois consumidores. Cada leitor mantém a finalidade da sua saída. **Zero juízes novos.** `app/docs/PLANO-PADROES.md:53`, `app/docs/LEIS.md:146`, `app/ponto/services/fechamento.py:182`, `app/ponto/services/fechamento.py:201`.

O dossiê é de leitura estática. Hash Git da cópia, execução dos REDs e resultados pós-cura [nao verificado].

## 17/12 12:01 · sessao 163fb964ac0f · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: anexar os patches RED com três linhas de contexto | onde: x_3_brief_s2.txt:22

**O bloqueio de código foi corrigido.** `m5` e `m6` registram os vermelhos pedidos em s2. O bloqueio de entrega continua: o recorte traz as saídas dos testes, e os patches unificados exigidos em s1 e s2 ficam [nao verificado]. `x_4_laudo_anterior.txt:3–4`, `x_2_brief.txt:26–32`, `x_3_brief_s2.txt:22–26`, `x_9_red.txt:16–25`. [nao verificado]

### 1. O que a varredura colhe hoje

Colhe as **16 causas distintas** do classificador. As constantes produzidas no parcial também aparecem no legado, então a igualdade com `TIPO_POR_CAUSA`, sozinha, passa mesmo se a coleta das atribuições locais for retirada. `app/folha/causas.py:13–19`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`.

| Forma | Sítios |
|---|---|
| Dicionário literal | `app/folha/causas.py:33` `indeterminado`, `app/folha/causas.py:36` `sem_furo`. |
| Keyword com literal | `app/folha/causas.py:70` `sem_previsao_escala`, `:73` `sem_escala`, `:85` `orfa_isolada`, `:89` `indeterminado`, `:95` `realizado_zero`, `:98` `sem_furo`, `:102` `adesao_zero`, `:105` `escala_fase_nao_declarada`, `:112` `dias_trocados`, `:115` `falta_real`. |
| Valores de `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`, `:15` `escala_fase_deslocada`, `:16` `escala_horario_errado`, `:17` `escala_ciclo_errado`, `:18` `escala_intervalo_errado`, `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`, `:154` `indeterminado`, `:156` `orfa_isolada`, `:160` `sem_furo`, `:162` `indeterminado`. |
| Repasses | `app/folha/causas.py:79` keyword com `DA_REGUA[cls]`, `:150` atribuição com `DA_REGUA[cls]`, `:183` dicionário com o nome `causa`. |

Ficam fora da coleta a docstring, os textos de evidência, a comparação de `causa` e a condição `orfas` do ternário. A atribuição anotada é coberta com fonte sintética. `app/folha/causas.py:29–37`, `app/folha/causas.py:148`, `app/folha/causas.py:164–183`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`.

### 2. Isenções e outras portas

- **As duas isenções são seguras na cópia.** O nome `causa` devolvido no dicionário vem dos ramos locais já colhidos. Os dois acessos a `DA_REGUA[cls]` têm guarda de pertinência e repassam os seis valores do literal. `app/folha/causas.py:13–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:147–162`, `app/folha/causas.py:183`.
- **O fechamento persiste e a lista exibe.** O fechamento atribui ao atributo `causa_espelho` o retorno do classificador ou `None` em caso de exceção, com persistência por `save()` ou `update()`. A lista repassa o JSON na chave `'causa'`, e o template lê `r.causa.causa`. O selo deve cobrar os valores no classificador. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`.
- **O retrato lê por tupla e escreve por chave.** Desempacota `(colaborador_id, causa_espelho)`, lê `.get('causa')`, grava por colaborador em `_out[_cid]` e usa o valor em `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. As tuplas de previsto cego e faltas do dia e a chave `'causa'` do chamado de régua degenerada pertencem a outros diagnósticos, fora desse selo. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/escala/regua_defesa.py:72–76`.
- **Fila 1.** Se o classificador passar a criar valores por atributo, desempacotamento ou escrita em chave, inclusive mutação de `DA_REGUA`, o filtro de alvos `ast.Name` pode deixar essa escrita passar. São formas fora do escopo de s2. `app/folha/tests/test_retrato_folha_quadros.py:259–269`, `x_3_brief_s2.txt:19–20`.

### 3. Testes, ordem de visita e RED [nao verificado]

| Teste ou regra | O que o recorte e o código demonstram | [nao verificado]
|---|---|
| Atribuição simples e anotada | `m6` derruba o teste de `nova_simples`. `m2` derruba o de `nova_anotada` e o caso anotado de valor desconhecido. `app/folha/tests/test_retrato_folha_quadros.py:324–329`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:6–8`, `x_9_red.txt:19–25`. |
| Duas pontas e exclusão da condição | `m1` derruba a coleta da segunda ponta e as duas variantes do teste aninhado, que exige as três pontas. `m5` derruba as variantes de dict e keyword. O mesmo teste exige dict e keyword colhidos em ternário fora de valor de causa. `app/folha/tests/test_retrato_folha_quadros.py:331–350`, `x_9_red.txt:2–5`, `x_9_red.txt:16–18`. |
| Texto solto na condição | Esse teste isolado passa com a visita indevida à condição, pois a visita geral já ignora um literal solto. Seu vermelho em `m6` vem da perda da atribuição. O teste com dict e keyword é o que demonstra a correção de s2. `app/folha/tests/test_retrato_folha_quadros.py:253–269`, `app/folha/tests/test_retrato_folha_quadros.py:335–350`, `x_9_red.txt:16–25`. |
| Erro com linha e selo fonte → mapa | `m3` derruba os quatro casos que exigem `linha 2: Call`. `m4` derruba o selo que exige mapear a causa nova do parcial. O recorte registra 118 testes e `rc=0` na candidata. `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `app/folha/tests/test_retrato_folha_quadros.py:369–374`, `x_9_red.txt:1`, `x_9_red.txt:9–15`. |

**A ordem preserva a visita fora das condições excluídas.** A fila começa na raiz e acrescenta todos os filhos na ordem de `ast.iter_child_nodes`. Ao processar a atribuição, o dict ou a keyword, `_colher` marca a raiz da condição e percorre recursivamente as duas pontas antes de a fila avançar. A condição, inclusive a de ternário aninhado, é descendente do nó que dispara a coleta e fica marcada antes de sair da fila. O `continue` impede enfileirar seus filhos. Fora dessas subárvores, a visita segue em largura como antes, até eventual erro de valor desconhecido previsto pelo contrato. `app/folha/tests/test_retrato_folha_quadros.py:230–269`, `x_2_brief.txt:18–19`, `x_3_brief_s2.txt:16`.

Reexecução local, identidade da cópia pelo hash e comportamento em produção [nao verificado].

## 17/12 11:55 · sessao f2faa538bc5f · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suíte e conferir os mutantes | onde: app/chamados/tests/test_rotulo_do_estado_um_nome.py:213

O render simulado agora repassa `request` ao `render_to_string`, como fazem as duas views. As asserções seguem cobrando “Falta a sua resposta” para o titular e “Com o DP” para o gestor, com o `title` do estado, nas duas views. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:213`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:219`, `app/chamados/views.py:273`, `app/chamados/views.py:566`

Segui os dois templates, o `base.html`, os includes e os context processors. Para os GETs do teste, as mensagens são opcionais, a leitura da sessão tem fallback e a navbar consulta o schema da conexão. Simulei o cache do processor de IA como indisponível para evitar que uma falta no cache dispare a consulta HTTP. `app/templates/chamados/detalhe.html:10`, `app/templates/chamados/detalhe_local.html:12`, `app/templates/base.html:334`, `app/config/settings/base.py:77`, `app/core/utils.py:52`, `app/core/context_processors.py:16`, `app/core/context_processors_ia.py:22`, `app/core/views_ia.py:32`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:216`

O ensaio isolado com dublês reproduziu os dois `AttributeError` na tag real ao retirar `request=req`. Com o repasse, verificou as quatro combinações de view e usuário. A suíte Django e as falhas comportamentais dos seis mutantes ficam **[nao verificado]**. Nenhum dos 15 mutantes da c3 mudou de contexto no patch. Os dois mutantes de detalhe seguem mirando a asserção do titular. `app/core/templatetags/url_perfil.py:15`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:213`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:223`, `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/detalhe.html:38`

A busca nas três telas e nos testes localizou `get_status_local_display` em duas expectativas de desfecho. Fora dos testes, a ocorrência encontrada é a anotação do backlog. Nenhuma asserção encontrada cobra o texto cru como rótulo nessas três telas. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:95`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:148`, `app/chamados/tests/test_ui_fatia2_taxonomia.py:60`, `app/docs/BACKLOG.md:2709`

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Cartão | `app/templates/chamados/partials/_card_atendimento.html:24` | `test_cartao_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` | As duas abas de Meu Atendimento em `app/templates/chamados/meu_atendimento.html:127` e `:144` |
| Painel da justificativa | `app/templates/ponto/partials/painel_justificativa.html:80` | `test_painel_da_justificativa_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72` | View da justificativa em `app/ponto/views.py:1764` |
| Linha do histórico | `app/templates/relatorios/historico_chamados.html:123` | `test_linha_do_historico_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:79` | View do histórico em `app/relatorios/views.py:820` |
| Filtro do histórico | `app/templates/relatorios/historico_chamados.html:57` | `test_filtro_do_historico_usa_rotulo_da_linha`, `test_filtro_do_historico_distingue_os_encerrados_pelo_title` e `test_filtro_recebe_palavra_da_fonte` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:113`, `:120` e `:129` | A busca lê os mesmos valores em `app/relatorios/views.py:767` e `:800` |
| Pauta tardia | `app/chamados/services/resposta_tardia.py:64` | `test_pauta_tardia_diz_o_desfecho_do_chamado` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:140` | A resposta pelo fio chama o serviço em `app/chamados/views.py:1069` |
| Detalhes local e GLPI | `app/templates/chamados/detalhe_local.html:45` e `app/templates/chamados/detalhe.html:38` | `test_detalhes_mostram_a_pendencia_so_para_o_titular` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Ambas usam o filtro `espera` de `app/chamados/templatetags/chamados_tags.py:72` |

### Patches RED

Os seis patches passaram individualmente em `git apply --check`. Na ordem abaixo, eles restauram o rótulo cru no cartão, na justificativa e na linha do histórico, escrevem as opções do filtro à mão, igualam os textos de `resolvido` e `fechado` e restauram o rótulo cru na pauta. `app/templates/chamados/partials/_card_atendimento.html:24`, `app/templates/ponto/partials/painel_justificativa.html:80`, `app/templates/relatorios/historico_chamados.html:123`, `app/templates/relatorios/historico_chamados.html:57`, `app/chamados/services/verbos.py:181`, `app/chamados/services/resposta_tardia.py:64`

```diff
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
```

```diff
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;font-size:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|estado_no_registro %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
```

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|estado_no_registro %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
```

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
```

```diff
--- a/app/chamados/services/verbos.py
+++ b/app/chamados/services/verbos.py
@@ -178,8 +178,6 @@
     """No registro, o desfecho terminal também aparece no texto visível."""
     st = (status_local or '').strip()
     texto, title = rotulo_para_pessoa(st)
-    if st in TERMINAIS:
-        texto = f'{texto} · {title.split(maxsplit=1)[0]}'
     return texto, title
 
 
```

```diff
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_de_registro
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_de_registro(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         rotulo = rotulo[:1].lower() + rotulo[1:]
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
```

## 17/12 11:55 · sessao 123e806140cb · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: medir dias-colab no Esmeril do espelho e no vigia do motor | onde: app/docs/BACKLOG.md:1809

Percorri da **O298 até TRAVA-FILA1-STRING-E-TRUTHY**, linhas **1779–1821 do anexo** e **1778–1820 do BACKLOG da cópia**. Usei a ordem e as baixas mais novas do anexo e completei os trechos cortados pelo BACKLOG. Identidade Git da cópia com o hash informado [nao verificado]. `x_lista_1712ab.md:3` · `x_backlog_vivo.md:1779–1821` · `app/docs/BACKLOG.md:1778–1820`

A moratória geral de instrumento caiu. O placar **19/20** mantém as condições POS-20, e o B3 incide por obra no **merge de mão única**. Estado individual de B3 para as linhas abaixo [nao verificado]. `app/docs/RELATO.md:4469` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/LEIS.md:140` · `bin/disjuntor.py:2374–2382,2400–2418`

| Linha | Julgamento |
|---|---|
| **O298–O305** | **O298/O299/O301/O302/O303** têm baixa. **O300** espera o passo 5 da O280 e a troca do v2. A medida é de **28 dias de cálculo**; total de colaboradores [nao verificado]. **O304** espera o `!` da reâncora. O único par duplicado relatado é de **1 colaborador** e já cai pela guarda do invertido; alcance após a reâncora [nao verificado]. **O305** espera o próximo toque em `periodo.py` para corrigir a referência, que ainda aponta para o offset antigo. `app/docs/BACKLOG.md:1778–1785` · `app/ponto/calculador/periodo.py:663` |
| **O306–O310** | **O306/O307/O309/O310** têm baixa. A **O308** também já faz o que foi aprovado: a tela mostra início e âncora do vínculo gravado e rotula a edição como proposta. O smoke registrou **15 vínculos iguais ao gravado, 0 erro**; dias [nao verificado]. O saldo do Raio-X está na linha própria. `app/docs/BACKLOG.md:1786–1790,1799` · `app/docs/RELATO.md:4321` · `app/templates/colaboradores/partials/_fase_12x36.html:8–18` |
| **O311** | A recobrança já renova prazo, registra trilha e chama o FCM. O código marca `enviou=True` mesmo quando o FCM devolve `ok=False` sem lançar exceção. A sombra tinha o canal mascarado; recebimento no aparelho, colaboradores e dias [nao verificado]. A recobrança cruza `disputa_emissao.py` de **DESLIGADO** e **FOLHA-ONLINE**. `app/docs/BACKLOG.md:1791` · `app/docs/RELATO.md:8390` · `app/chamados/services/disputa_emissao.py:1866–1893` · `app/chamados/fcm_utils.py:49–56,85–87` · `x_arquivos_em_voo.md:60,109` |
| **O312–O314** | **O312** é o insumo sintético do smoke da O214. **O313** já pousou. **O314** fechou sem fatia: **122 dias em 46 colaboradores** no recorte da sombra, com um único desconto no emissor do TXT. `app/docs/BACKLOG.md:1792–1794` · `app/folha/export.py:215–221,842–855` |
| **O315** | Cruza `dia_decidido.py` de **A4-HISTORICO-UMA-ESPERA** e **HJ-071**. O recorte da mudança são **7 casos de par quebrado** dos 34 medidos; colaboradores e dias distintos [nao verificado]. `app/docs/BACKLOG.md:1795` · `app/ponto/services/dia_decidido.py:217–246` · `x_arquivos_em_voo.md:3,163` |
| **O316** | **I14/B21** têm baixa, **I16b** tem veto expresso e **I17** espera a troca por causa da zona inviolável. **B13/B14** já está no pareador da cópia. O `!` posterior autorizou a 09 pela porta de regeneração, com DIFF e reversão. A execução desse apply [nao verificado]. A medida nomeia **6 dias-colab na 10** e **1 dia com +925 min na 09**. `app/docs/BACKLOG.md:1796` · `app/docs/PENDENTES_RONALD.json:2854–2857,2864–2865` · `app/ponto/turnos.py:1488` |
| **O140-FURO-COMPOSTO** | A composição já inclui `datas_falta`, com teste de dois dias em fatias distintas. Os **289 colaboradores e 1.574 dias** são a medida do defeito antigo. O saldo do gravado está em linha própria e `fechamento.py` segue reservado. `app/docs/BACKLOG.md:1797,1819` · `app/ponto/services/fechamento.py:120–124` · `app/ponto/tests/test_composicao_de_fatias_e_total.py:76–90` · `x_arquivos_em_voo.md:157,206,224` |
| **CARIMBO-POR-ORIGEM** | A reabertura ainda salva só os três campos listados. O BACKLOG mede **23 modelos e 105 sítios** e exige censo fechado no brief, atrás de ESPELHO-VERDADE. A lista anterior já julgou ESPELHO-VERDADE. Colaboradores e dias afetados [nao verificado]. Os caminhos nomeados cruzam `chamados/models.py` e `fechamento.py` em voo. `app/docs/BACKLOG.md:1798` · `app/ponto/services/fechamento.py:1616–1622` · `x_lista_1712ab.md:35` · `x_arquivos_em_voo.md:54,107,157,206` |
| **O310-RAIOX · L7-AJUDA · EMPATES-SEM-VIGENCIA** | **RAIOX** foi absorvida e pousou; a história segue para corte. **L7** ainda tem ajuda no template; a própria tela registra que o texto explica a regra e que falta mover a origem da ajuda. Colaboradores e dias afetados [nao verificado]. **EMPATES** tem divergência confirmada: a tela conta linhas ativas e o juiz filtra vigência. Cabe o aviso simples já indicado, com competência de referência a decidir. Colaboradores e dias [nao verificado]. `views_config.py` e `aplicacao_convencao.py` estão em **FOLHA-ONLINE**. `app/docs/BACKLOG.md:1799–1801` · `app/templates/core/config/aplicacoes.html:27–39` · `app/core/views_config.py:373–385` · `app/core/services/aplicacao_convencao.py:51–64` · `app/core/regua_cct.py:253–274` · `x_arquivos_em_voo.md:125,127` |
| **CITACAO-POR-LINHA · EXPIRA-EM · NOME-EM-COMENTARIO · FIO-MORTO-DIA-21** | **CITACAO**, **EXPIRA** e **FIO-MORTO** têm baixa. **NOME-EM-COMENTARIO** mede **1 sítio** e cabe em edição pontual na origem, com `chamados/juizes.py` em **DESLIGADO**. Identidade e censo atual [nao verificado]. `app/docs/BACKLOG.md:1802–1805` · `x_arquivos_em_voo.md:50` |
| **O317 · O318 · O318-DIA-MISTO** | **O317** segue pela porta existente, com **381 plantáveis e 638 recusas** no ensaio. O apply autorizado recorta **4 pares exportados** e a 09 segue no O269. `materializacao.py` está em voo. **O318** pousou. A cópia já tem a projeção da **O318-DIA-MISTO** no fio, no card e na API v2. O exemplo mede **1 colaborador, 1 dia e 4 marcos**, dos quais 3 aceitos. `app/docs/BACKLOG.md:1806–1808` · `app/docs/PENDENTES_RONALD.json:2910` · `app/chamados/services/declaracao_texto.py:489–507` · `app/chamados/services/fio.py:633–636` · `app/templates/chamados/partials/_card_atendimento.html:288–298` · `app/api/views.py:1147–1149` · `x_arquivos_em_voo.md:64,114` |
| **REGUA-DO-PERIODO** | **Export** ainda escolhe o vínculo pelo fim da janela e cruza `folha/export.py` de **FOLHA-ONLINE**, além da pergunta de lei registrada na linha. **Esmeril** e **vigia** também passam um vínculo à janela inteira. O censo histórico de data fixa registra **84 colaboradores na 09 e 38 na 10** para export/Esmeril. O vigia tem recorte próprio de **500 medidos, 74 com dia de outro vínculo e 62 com outro tipo**. Total de dias-colab [nao verificado]. Cadastro ou aviso simples deixam a janela inteira sob a mesma entrada; a porta por fatias já existe. O vigia tem pouso próprio pela L-105. `app/docs/BACKLOG.md:1809` · `app/folha/export.py:357–359` · `app/ponto/services/esmeril_espelho.py:164–177` · `app/ponto/management/commands/vigiar_motor_autoridade.py:46–59` · `app/ponto/services/fechamento.py:167–175` · `app/docs/LEIS.md:133` · `x_arquivos_em_voo.md:137` |
| **TELA-MENOR-QUE-O-GRAVADO** | No recorte de competência inteira o espelho já chama `folha_manda`, que aplica as horas do fechamento gravado. O achado histórico é **269,57 h em 9 colaboradores**; dias e divergência atual [nao verificado]. O corte de 27/09 continua expresso na linha, e `espelho.py` e `fechamento.py` estão em voo. `app/docs/BACKLOG.md:1810` · `app/ponto/services/espelho.py:1353–1362` · `app/relatorios/cartao_pela_celula.py:105,349–351,376–384` · `x_arquivos_em_voo.md:157,164,206` |
| **CARIMBO-QUE-A-CELULA-DESMENTE** | **86 perguntas em 41 colaboradores** no achado; dias distintos e dono [nao verificado]. Hoje o seletor exclui veredito nulo e vazio, e o escritor passa pela porta de carimbo. A ordem dos timestamps ajuda a separar os casos, mas o veredito na hora do carimbo [nao verificado]. A L-099 condiciona a cura ao dono, e `reconciliador.py` e `passivo_validado.py` estão reservados. `app/docs/BACKLOG.md:1811` · `app/docs/LEIS.md:124` · `app/chamados/reconciliador.py:749–753,798–821` · `x_arquivos_em_voo.md:108,115` |
| **O319 · A2 · CARD-SEM-DIA · API-V2 · I28 · O320 · O322** | **O319** é smoke de persistência e fila do supervisor, após o passivo da O317. O contador já existe; **1.479 perguntas** é a medida histórica, colaboradores e dias [nao verificado]. **A2**, **CARD-SEM-DIA**, **API-V2**, **O320** e **O322** têm baixa. **I28-NO-V2** foi revogada e o pino fica até a troca. `app/docs/BACKLOG.md:1812–1818` · `app/chamados/services/vigia_carimbo.py:130–140` |
| **FURO-APURADO-FALSO · TRAVA-FILA1** | **FURO-APURADO** mede **0 dias** de `False → True` na 10 e **14 dias em 3 colaboradores** na 09 exportada. O saldo é recarimbo pela porta existente, com `!` no escopo da 09. **TRAVA-FILA1** tem baixa; o exemplo documentado já está respondido. `app/docs/BACKLOG.md:1819–1820` · `app/ponto/management/commands/apurar_furo_da_exportada.py:1–14` · `app/docs/PENDENTES_RONALD.json:2859–2861` |

### Sonda única de leitura

A contagem pendente é de **dias-colab com vínculo ou tipo diferente do escolhido para a janela inteira**. A sonda usa a janela de cada leitor e o juiz diário da escala. Mudança nas assinaturas A1/A6, no alarme ou em rubrica [nao verificado]. Execução da sonda [nao verificado]. `app/docs/BACKLOG.md:1809` · `app/escala/alimentacao.py:54–79,165–176,240–259,301–306` · `app/ponto/services/esmeril_espelho.py:38–63,164–191,231–237` · `app/ponto/management/commands/vigiar_motor_autoridade.py:34–59`

```python
from collections import Counter
from datetime import datetime, time, timedelta
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia, vinculo_do_dia_carregado,
)
from ponto.services.esmeril_espelho import janela
from ponto.turnos import batidas_apuraveis

def contar(t, c, ini, fim, vigia=False):
    fixo = vinculo_do_dia_carregado(c, fim)
    if not fixo or not fixo.tipo_escala:
        return
    celulas = celulas_do_periodo([c.pk], ini, fim)
    if vigia:
        if fixo.tipo_escala.tipo_ciclo == 'intermitente':
            return
        de, ate = (timezone.make_aware(datetime.combine(d, h))
                    for d, h in ((ini, time.min), (fim, time.max)))
        if not batidas_apuraveis(c, de, ate).exists():
            return
    elif not celulas:
        return
    escalas = escalas_do_periodo(c.pk, ini, fim, mais={
        x.escala_geradora_id for x in celulas.values() if x.escala_geradora_id
    })
    dias = tipos = 0
    t['medidos'] += 1
    for n in range((fim - ini).days + 1):
        ec = vinculo_do_dia(c.pk, ini + timedelta(days=n), escalas, celulas=celulas)
        if ec:
            dias += ec.pk != fixo.pk
            tipos += ec.tipo_escala_id != fixo.tipo_escala_id
    t.update(colabs=bool(dias), dias_colab=dias,
             colabs_tipo=bool(tipos), dias_colab_tipo=tipos)

hoje = timezone.localdate()
esmeril, vigia = Counter(), Counter()
with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION READ ONLY")
    for c in colaboradores_em_operacao().select_related('empresa').iterator():
        if not isento_ponto(c):
            contar(esmeril, c, *janela(c, hoje))
    for c in Colaborador.objects.filter(situacao='ativo', isento_ponto=False).iterator():
        contar(vigia, c, hoje - timedelta(days=31), hoje, vigia=True)
print({'esmeril_espelho': dict(esmeril), 'vigiar_motor_autoridade': dict(vigia)})
```

## 17/12 11:53 · sessao f355e66364fd · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL, os REDs e os 12 mutantes | onde: app/ponto/tests/test_par_escritor_unico.py:147

**A leitura correta é a (1).** As duas declarações reutilizam a disputa aberta. A fixture legada apaga `data_evento` e grava a data em `disputa.contexto[motivo]['data']`, então a segunda montagem sobrescreve a data usada para derivar o slot da primeira. No x_1, o slot de 07/07 às 08:03 ficou com a âncora de 08/07, e a guarda recusou a divergência. O teste agora declara um dia por pergunta, em D e D−2, como no teste das PARTES. As asserções continuam exigindo dois plantios, uma lavra da competência-alvo e uma da vizinha. [disputa_emissao.py:545](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/disputa_emissao.py:545) · [fixture legada:156](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_o317_passivo_pela_porta.py:156) · [materializacao.py:634](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/materializacao.py:634) · [materializacao.py:666](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/materializacao.py:666) · [PARTES:308](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_o317_passivo_pela_porta.py:308) · [asserções:119](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:119) [nao verificado]

| Defeito da f9 | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A montagem dos dois plantios provocava `DATA_EM_DISPUTA` | Datas próprias e dias não vizinhos. [test_par_escritor_unico.py:49](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:49) | Dois plantios e uma lavra por competência. [test_par_escritor_unico.py:147](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:147) | Selo do TXT e calendário leem a diária. [porta_export.py:624](/home/ronald/wt-codex-par-pelo-turno-114743/app/folha/porta_export.py:624) · [calendario.py:395](/home/ronald/wt-codex-par-pelo-turno-114743/app/colaboradores/services/calendario.py:395) |
| A chamada direta do passivo aberto elevava o censo a 13 | O passivo aberto entra pela porta já censada em `regen_exportada.py`. A porta exige exatamente uma lavra no `atomic` do plantio, antes de consumir o efeito. O veto sai do `atomic` e desfaz o par. A REGEN entrega o resultado da lavra que já fez à mesma guarda. [passivo_validado.py:427](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:427) · [passivo_validado.py:545](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:545) · [regen_exportada.py:286](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:286) · [regen_exportada.py:326](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:326) | Passivo aberto, veto e teto de 12. Removi do censo a entrada do passivo pedida no item b. [test_par_escritor_unico.py:150](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:150) · [test_s4_ninguem_recalcula_para_ler.py:43](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:43) · [teto:143](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:143) | Leitura do mensal por `fechamento_lido`. [fechamento.py:2129](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:2129) |

**Verificação.** Passaram 25 testes sem banco. Em memória, com `unittest.TestCase` no lugar da base Django, passaram os três testes do censo. A base reproduziu o RED de 13 para o teto de 12, e recolocar a chamada direta fez o selo acusar o passivo. `git diff --check` passou. O recorte PostgreSQL, os REDs transacionais e a morte dos mutantes ficam **[nao verificado]**. [test_cadastro_futuro_c5e.py:135](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_cadastro_futuro_c5e.py:135) · [test_dia_batida_c1.py:33](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_dia_batida_c1.py:33) · [test_s4_ninguem_recalcula_para_ler.py:106](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:106) [nao verificado]

Uma lavra futura admitida pode alterar as cifras de `FechamentoMensal` aberto ou aprovado, as rubricas e os minutos das linhas diárias de `DiaPago`, e o reflexo de DSR e saldo de banco de horas da linha de ajuste, quando o plantio traz fato novo ou o par era admitido em duas fatias. A incidência em produção fica **[nao verificado]**. [passivo_validado.py:537](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:537) · [fechamento.py:432](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:432) · [fechamento.py:1432](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:1432) · [dia_pago.py:382](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/dia_pago.py:382)

### Mutantes

Os mutantes **1, 2, 5, 6, 7, 8, 9, 10, 11 e 12** do anexo x_3 seguem aplicando sem alteração. `git apply --check` também passou para os dois patches reancorados abaixo. [regen_exportada.py:286](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:286) · [regen_exportada.py:336](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:336) [nao verificado]

**3. Aceita zero lavras.** O RED de veto exige a recusa e a reversão do par. [test_par_escritor_unico.py:153](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:153)

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -333,7 +333,7 @@
             motivo_exportada=motivo, propagar_falha=True, retornar_barrados=True,
         )
     lavrados, barrados = resultado
-    if lavrados != 1:
+    if lavrados > 1:
         raise RegenRecusada('Sem lavra de col%s em %02d/%s: %s' %
                             (colaborador.pk, mes, ano, barrados.get(colaborador.pk, 'sem resultado')))
 
```

**4. Consome o efeito antes da lavra.** O RED de veto exige que o escritor ainda encontre o pedido do plantio. [test_par_escritor_unico.py:159](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:159)

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -283,13 +283,13 @@
             _n += regenerar_celulas_vinculo(_ec, _de, _ate, autor=autor, motivo=motivo, hoje=hoje,
                                             apesar_da_lavra=motivo, estender_horizonte=bool(_ec.ativa),
                                             apos_julgar=entregar_dias, competencias_no_outbox=no_outbox)
+        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         lavrados, barrados = recalcular_fechamento_mes(
             mes, ano, empresa_id=colaborador.empresa_id, colaborador_ids=[colaborador.pk],
             motivo_exportada=motivo, pauta_dp_propria=pauta_dp_propria,
             propagar_falha=True, retornar_barrados=True,
         )
         exigir_lavra_do_ato(colaborador, mes, ano, motivo=motivo, resultado=(lavrados, barrados))
-        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         _regua_depois = regua_das_linhas(colaborador, mes, ano)
```

## 17/12 11:47 · sessao 745ab30b58b0 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, suite e mutantes | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:7

A cura está nos dois arquivos da cópia. As paletas passaram a cobrir os 11 estados do dono, com as cores da grade para `ausencia` e `escala_suspeita` e as do resumo da tela para `sem_certidao`. A legenda usa o trecho inicial dos rótulos oficiais, uma vez por estado presente nos cartões. Ela pode quebrar linha conforme a largura disponível. [Paletas](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/furos_pdf.py:14) · [Legenda](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/furos_pdf.py:98) · [Vocabulário](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/ponto/status_dia.py:30)

A comparação estática confirmou as três chaves ausentes e a sobra `sem_marcos` nas duas paletas da base. Na base, `ausencia` e `sem_certidao` caem no fundo branco `#ffffff`, enquanto `sem_dados` tem fundo `#f8fafc`. Os três usam texto `#94a3b8`. `73f009e:app/relatorios/furos_pdf.py:10`, `:21`, `:56`.

A tentativa com `unittest` parou na importação de `pypdf` tanto na base quanto na cura. Os dois arquivos compilaram e os quatro patches de mutação passaram em `git apply --check`. PDF renderizado, RED por asserção, resultado dos mutantes e suite [nao verificado]. [Importação](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:7) [nao verificado]

### Diff da cura sobre `73f009e`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -1,5 +1,7 @@
 """PDF do mapa de furos — 4 mini-calendarios por A4 (grid 2x2)."""
 from io import BytesIO
+from xml.sax.saxutils import escape
+
 from reportlab.lib.pagesizes import A4
 from reportlab.lib.units import mm
 from reportlab.lib import colors
@@ -7,17 +9,21 @@
                                 Paragraph, Spacer)
 from reportlab.lib.styles import ParagraphStyle
 
-# Espelha a legenda de _calendario_legenda.html (fonte unica de vocabulario).
+from ponto.status_dia import ROTULO_STATUS
+
+# Cores da grade e do resumo em _calendario_grade.html.
 _C = {'ok': colors.HexColor('#f0fdf4'), 'irregular': colors.HexColor('#fffbeb'),
       'folga_trabalhada': colors.HexColor('#fff7ed'), 'falta': colors.HexColor('#fef2f2'),
       'aberto': colors.HexColor('#fefce8'), 'previsto': colors.HexColor('#eff6ff'),
-      'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc'),
-      'sem_marcos': colors.HexColor('#f8fafc')}
+      'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
+      'sem_certidao': colors.HexColor('#f1f5f9'),
+      'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc')}
 _T = {'ok': colors.HexColor('#16a34a'), 'irregular': colors.HexColor('#d97706'),
       'folga_trabalhada': colors.HexColor('#ea580c'), 'falta': colors.HexColor('#c2410c'),
       'aberto': colors.HexColor('#ca8a04'), 'previsto': colors.HexColor('#2563eb'),
-      'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8'),
-      'sem_marcos': colors.HexColor('#94a3b8')}
+      'ausencia': colors.HexColor('#6d28d9'), 'escala_suspeita': colors.HexColor('#6d28d9'),
+      'sem_certidao': colors.HexColor('#475569'),
+      'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8')}
 _FB_BG, _FB_TX = colors.HexColor('#ffffff'), colors.HexColor('#94a3b8')
 _DOM = colors.HexColor('#7c3aed')
 
@@ -77,10 +83,11 @@
                             title='Auditoria de espelhos - %s' % empresa.razao_social)
     st_h = ParagraphStyle('h', fontName='Helvetica-Bold', fontSize=11, leading=13)
     flow = [Paragraph('Auditoria de espelhos - %s - %s a %s' % (
-        empresa.razao_social, data_ini.strftime('%d/%m/%Y'), data_fim.strftime('%d/%m/%Y')), st_h),
-        Spacer(1, 6)]
+        empresa.razao_social, data_ini.strftime('%d/%m/%Y'), data_fim.strftime('%d/%m/%Y')), st_h)]
+    estados = set()
     celulas, linha = [], []
     for card in cards:
+        estados.update(cel[1] for semana in card['semanas'] for cel in semana if cel and cel[0])
         linha.append(_card_flow(card, data_ini, data_fim))
         if len(linha) == 2:
             celulas.append(linha)
@@ -88,6 +95,16 @@
     if linha:
         linha.append('')
         celulas.append(linha)
+    legenda = []
+    for estado, rotulo in ROTULO_STATUS.items():
+        if estado in estados:
+            curto = rotulo.partition(' — ')[0].partition(': ')[0]
+            fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
+            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(curto)}</span>')
+    if legenda:
+        st_legenda = ParagraphStyle('legenda', fontSize=7, leading=9)
+        flow.append(Paragraph('<b>Legenda</b> · ' + ' · '.join(legenda), st_legenda))
+    flow.append(Spacer(1, 6))
     if celulas:
         grade = Table(celulas, colWidths=[91 * mm, 91 * mm])
         grade.setStyle(TableStyle([
diff --git a/app/relatorios/tests/test_furos_pdf_vocabulario.py b/app/relatorios/tests/test_furos_pdf_vocabulario.py
new file mode 100644
--- /dev/null
+++ b/app/relatorios/tests/test_furos_pdf_vocabulario.py
@@ -0,0 +1,78 @@
+from datetime import date, timedelta
+from io import BytesIO
+from types import SimpleNamespace
+from unittest import TestCase
+from unittest.mock import patch
+
+from pypdf import PdfReader
+from reportlab.lib.units import mm
+
+from ponto.status_dia import ROTULO_STATUS, STATUS_DO_DIA
+from relatorios.furos_pdf import _C, _T, gerar_pdf_furos_bytes
+
+
+_INICIO = date(2026, 9, 7)
+_FIM = _INICIO + timedelta(days=6)
+
+
+def _pagina(*cartoes):
+    cards = [
+        {
+            'colab': SimpleNamespace(nome=f'col{indice:02}', matricula_hasner=None, posto_id=None),
+            'telefone': None,
+            'semanas': [[
+                (_INICIO + timedelta(days=dia), estado, dia == 6)
+                for dia, estado in enumerate(estados)
+            ] + [None] * (7 - len(estados))],
+            'nfuro': 0,
+            'furos': [],
+        }
+        for indice, estados in enumerate(cartoes, start=1)
+    ]
+    empresa = SimpleNamespace(razao_social='Empresa teste') [nao verificado]
+    pdf = gerar_pdf_furos_bytes(cards, empresa, _INICIO, _FIM)
+    return PdfReader(BytesIO(pdf)).pages[0]
+
+
+class FurosPdfVocabularioTest(TestCase):
+    def test_paletas_cobrem_o_vocabulario_do_dono(self):
+        for nome, paleta in [('fundo', _C), ('texto', _T)]:
+            with self.subTest(paleta=nome):
+                self.assertSetEqual(set(STATUS_DO_DIA), set(paleta))
+
+    def test_pdf_pinta_fundo_e_numero_dos_dias_com_as_cores_da_grade(self):
+        pagina = _pagina(('ausencia', 'sem_certidao', 'sem_dados', 'escala_suspeita', 'previsto'))
+        # No PDF, rg define a cor de preenchimento usada pelo retângulo (re) e pelo texto (Tj).
+        fundos, numeros = [], {}
+        cores = ['000000']
+        for valores, operador in pagina.get_contents().operations:
+            if operador == b'q':
+                cores.append(cores[-1])
+            elif operador == b'Q':
+                cores.pop()
+            elif operador == b'rg':
+                cores[-1] = ''.join(f'{round(float(canal) * 255):02x}' for canal in valores)
+            elif operador == b're' and abs(float(valores[2]) - 11.5 * mm) < 0.001:
+                fundos.append(cores[-1])
+            elif operador == b'Tj' and str(valores[0]) in {'7', '8', '9', '10', '11'}:
+                numeros[str(valores[0])] = cores[-1]
+
+        self.assertEqual(fundos, ['f3e8ff', 'f1f5f9', 'f8fafc', 'f5f3ff', 'eff6ff'])
+        self.assertEqual(numeros, {
+            '7': '6d28d9', '8': '475569', '9': '94a3b8', '10': '6d28d9', '11': '2563eb',
+        })
+
+    def test_legenda_reune_so_os_estados_presentes_no_topo(self):
+        pagina = _pagina(('ausencia', 'ausencia', 'sem_dados', None), ('sem_certidao',))
+        topo, primeiro_cartao, _ = ' '.join(pagina.extract_text().split()).partition('col01')
+        self.assertTrue(primeiro_cartao)
+        _, legenda, itens = topo.partition('Legenda ·')
+        self.assertTrue(legenda)
+        self.assertCountEqual([item.strip() for item in itens.split('·')], [
+            'Ausencia registrada', 'Situacao do dia nao certificada', 'Sem dados',
+        ])
+
+    def test_legenda_le_a_versao_atual_do_rotulo_do_dono(self):
+        with patch.dict(ROTULO_STATUS, {'ausencia': 'Rótulo de teste & revisão — explicação'}): [nao verificado]
+            texto = _pagina(('ausencia',)).extract_text()
+        self.assertIn('Rótulo de teste & revisão', texto) [nao verificado]
```

### Mutantes independentes sobre a cura

**1. Remove `ausencia` da paleta de fundo.** Na base, a comparação encontra três chaves ausentes e uma excedente em cada paleta. No mutante, ela deve acusar `ausencia` no fundo. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:38) · [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -17,3 +17,3 @@
       'aberto': colors.HexColor('#fefce8'), 'previsto': colors.HexColor('#eff6ff'),
-      'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
+      'escala_suspeita': colors.HexColor('#f5f3ff'),
       'sem_certidao': colors.HexColor('#f1f5f9'),
```

**2. Usa as cores de `sem_dados` em `sem_certidao`.** Na base, o teste de pintura deve encontrar os fundos brancos do fallback. No mutante, deve encontrar `#f8fafc` no dia 8, onde espera `#f1f5f9`. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:60) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -18,3 +18,3 @@
       'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
-      'sem_certidao': colors.HexColor('#f1f5f9'),
+      'sem_certidao': colors.HexColor('#f8fafc'),
       'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc')}
@@ -24,3 +24,3 @@
       'ausencia': colors.HexColor('#6d28d9'), 'escala_suspeita': colors.HexColor('#6d28d9'),
-      'sem_certidao': colors.HexColor('#475569'),
+      'sem_certidao': colors.HexColor('#94a3b8'),
       'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8')}
```

**3. Inclui `ok` na legenda com o estado ausente dos cartões.** Na base, o teste deve acusar a falta da legenda. No mutante, deve acusar o quarto rótulo. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:65) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -99,3 +99,3 @@
     for estado, rotulo in ROTULO_STATUS.items():
-        if estado in estados:
+        if estado in estados or estado == 'ok':
             curto = rotulo.partition(' — ')[0].partition(': ')[0]
```

**4. Fixa à mão o rótulo de `ausencia`.** Na base e no mutante, o teste deve falhar pela ausência de `Rótulo de teste & revisão` no PDF. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:75) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -101,2 +101,4 @@
             curto = rotulo.partition(' — ')[0].partition(': ')[0]
+            if estado == 'ausencia':
+                curto = 'Ausencia registrada'
             fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
```

## 17/12 11:45 · sessao 9741e5b0f51b · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar a suíte e os REDs | onde: app/chamados/tests/test_rotulo_do_estado_um_nome.py:177

O cartão e os dois detalhes mostram **Falta a sua resposta** ao titular quando o juiz da fila atribui a pendência à pilha `colab`. O cartão reutiliza o lote de créditos que o fio já carregava. Os detalhes consultam os chamados vivos do titular em lote para preservar a atribuição entre o chamado pai e o destino da pergunta. `app/chamados/services/verbos.py:162` `app/chamados/services/fio.py:649` `app/chamados/views.py:212`

Histórico, filtro, painel da justificativa e pauta tardia leem o desfecho da mesma função. A linha do histórico mostra **Encerrado em:** para a data gravada nos quatro estados terminais. O filtro conserva os quatro `value`s e a comparação por `status_local`. `app/chamados/services/verbos.py:177` `app/chamados/templatetags/chamados_tags.py:89` `app/templates/relatorios/historico_chamados.html:130` `app/chamados/models.py:258` `app/relatorios/views.py:800`

| Item | Arquivo | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Cartão e créditos em lote | `app/templates/chamados/partials/_card_atendimento.html:18` `app/chamados/services/fio.py:649` | Rótulo e botão antes e depois da resposta, contagem de consultas com 1 e 5 chamados. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` `:50` `:177` | Titular nas abas Pendências e Solicitações. A fila também usa `creditos_perguntas`. `app/templates/chamados/meu_atendimento.html:127` `:144` `app/chamados/services/verbos.py:35` |
| Detalhe local | `app/templates/chamados/detalhe_local.html:45` | Compara o titular e o gestor com a mesma pergunta pendente. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Titular e gestão, conforme a verificação de acesso da view. `app/chamados/views.py:370` |
| Detalhe GLPI | `app/templates/chamados/detalhe.html:38` | Compara o titular e o gestor com GLPI simulado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Titular e gestão, conforme a verificação de acesso da view. `app/chamados/views.py:225` |
| Fio do colaborador | `app/templates/chamados/fio_colaborador.html:192` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | A view exige perfil gestor. O texto atual permanece nessa tela. `app/chamados/views.py:675` |
| Modal do fio | `app/templates/chamados/partials/modal_fio.html:103` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | O GET exige perfil gestor e o contexto do fragmento é administrativo. A resposta de recusa da reabertura também pode renderizar esse fragmento. Alcance desse ramo em produção [nao verificado]. `app/chamados/views.py:885` `:1421` `:1428` `app/chamados/services/fio.py:731` |
| Painel de turno | `app/templates/chamados/partials/painel_chamado_turno.html:19` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | A view exige perfil gestor. O texto atual permanece nessa tela. `app/chamados/views.py:358` |
| Linha e data do histórico | `app/templates/relatorios/historico_chamados.html:122` `:130` | Rótulo e `title` em todos os estados, com desfecho e data nos quatro terminais. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:79` `:87` | Público com `ver_relatorios`. `app/relatorios/views.py:750` |
| Opções do histórico | `app/templates/relatorios/historico_chamados.html:57` `app/chamados/templatetags/chamados_tags.py:89` | Valores, seleção, distinção dos encerrados e delegação à fonte. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `:113` `:120` `:129` | A busca HTTP lê o código escolhido. `app/relatorios/views.py:800` |
| Painel da justificativa | `app/templates/ponto/partials/painel_justificativa.html:79` | Texto e `title` em todos os estados. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72` | Público com `ver_justificativas`. `app/ponto/views.py:1741` |
| Pauta tardia | `app/chamados/services/resposta_tardia.py:64` | Frase entregue à escrita da pauta em cada terminal. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:140` | DP, destinatário explícito da pauta. `app/chamados/services/resposta_tardia.py:66` |

O `rg` retornou zero usos de `get_status_local_display` fora dos testes. Entre os selos anteriores, a cobrança encontrada de `Fechado` pertence ao seletor de movimento, e a cobertura de `Com o DP` testa o filtro sem indicação de pendência. `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_o137_esmeril_chamado.py:122` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:95`

Conferi a base `978660ecebc649498aaaa3fa44f8573644f6ea6d`, a sintaxe dos seis arquivos Python, `git diff --check` e a aplicabilidade individual dos 15 patches. O contrato de status passou isolado e acusou M12 na linha esperada. O Python local retornou `ModuleNotFoundError: No module named 'django.test'`. Renderização Django, igualdade da contagem de consultas e demais REDs [nao verificado]. A certificação cabe ao Code e ao opus. `app/requirements.txt:13` `app/chamados/tests/test_contract_status_literal.py:50` `app/chamados/templatetags/chamados_tags.py:94`

### Mutantes independentes sobre a candidata

- **M1–M3** repõem o rótulo cru no cartão, no painel e na linha do histórico. O RED esperado é a divergência no texto do `span`, com o `title` preservado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` `:72` `:79`
- **M4–M7** repõem as opções antigas, apagam o sufixo dos terminais, repõem o texto cru da pauta e retiram `fechado`. Os REDs esperados são texto de opção divergente, terminais indistintos, frase sem desfecho e lista incompleta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `:113` `:120` `:140`
- **M8–M10** ignoram a pendência no cartão, escondem o desfecho da linha e repõem `Resolvido:`. Os REDs esperados são o rótulo divergente junto de **Enviar resposta**, a ausência do sufixo e a ausência de **Encerrado em:**. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:50` `:87`
- **M11–M12** copiam as opções corretas e repõem a tupla literal. O primeiro perde a resposta simulada da fonte. O segundo foi detectado pelo contrato isolado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:129` `app/chamados/tests/test_contract_status_literal.py:50`
- **M13–M15** consultam os créditos por cartão e ignoram a pendência em cada detalhe. Os REDs esperados são a diferença na contagem de consultas e o texto divergente para o titular em cada rota. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:177` `:201`

```diff
# M1
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
# M2
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;font-size:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|estado_no_registro %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
# M3
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|estado_no_registro %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
# M4
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
# M5
--- a/app/chamados/services/verbos.py
+++ b/app/chamados/services/verbos.py
@@ -178,8 +178,6 @@
     """No registro, o desfecho terminal também aparece no texto visível."""
     st = (status_local or '').strip()
     texto, title = rotulo_para_pessoa(st)
-    if st in TERMINAIS:
-        texto = f'{texto} · {title.split(maxsplit=1)[0]}'
     return texto, title
 
 
# M6
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_de_registro
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_de_registro(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         rotulo = rotulo[:1].lower() + rotulo[1:]
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
# M7
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -91,7 +91,7 @@
     from chamados.catalogo.motor import COBRANCA, ENCERRADOS
     from chamados.services.verbos import rotulo_de_registro
 
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS[:-1]]
 
 
 @register.simple_tag
# M8
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -15,7 +15,7 @@
     {% if chamado.disputa_obj %}background:{% cor_disputa chamado.disputa_obj.pk cor_disputas_map 'fundo' chamado.disputa_obj.aberta %};{% endif %}">
     <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;">
       <span style="font-size:10px;font-weight:700;color:#64748b;text-transform:uppercase;letter-spacing:.03em;margin-right:4px;">{{ chamado|rotulo }}</span><span style="font-size:12px;font-weight:600;color:#0f172a;">{{ chamado.assunto|default:chamado.titulo|truncatechars:60 }}</span>
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       <span title="{{ esp.1 }}" style="font-size:10px;padding:2px 8px;border-radius:999px;font-weight:600;
         {% if chamado.status_local == 'aberto' %}background:#dcfce7;color:#166534;
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
# M9
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -119,7 +119,7 @@
             <div style="font-size:13px;font-weight:700;color:#0f172a;">#{{ c.pk }} — {{ c.assunto|default:c.titulo|default:"(sem assunto)" }}</div>
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
-              {% with esp=c.status_local|estado_no_registro %}
+              {% with esp=c.status_local|espera %}
               <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
# M10
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -127,7 +127,7 @@
           </div>
           <div style="font-size:11px;color:#64748b;text-align:right;">
             Criado: {{ c.criado_em|date:"d/m/Y H:i" }}<br>
-            {% if c.resolvido_em %}Encerrado em: {{ c.resolvido_em|date:"d/m/Y H:i" }}{% endif %}
+            {% if c.resolvido_em %}Resolvido: {{ c.resolvido_em|date:"d/m/Y H:i" }}{% endif %}
           </div>
         </div>
 
# M11
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -88,10 +88,12 @@
 @register.simple_tag
 def opcoes_status_historico():
     """Lista os filtros do histórico com os rótulos da própria listagem."""
-    from chamados.catalogo.motor import COBRANCA, ENCERRADOS
-    from chamados.services.verbos import rotulo_de_registro
-
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [
+        ('aberto', 'Com o DP'),
+        ('em_analise', 'Em apuracao'),
+        ('resolvido', 'Encerrado · Resolvido'),
+        ('fechado', 'Encerrado · Fechado'),
+    ]
 
 
 @register.simple_tag
# M12
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -91,7 +91,7 @@
     from chamados.catalogo.motor import COBRANCA, ENCERRADOS
     from chamados.services.verbos import rotulo_de_registro
 
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [(status, rotulo_de_registro(status)[0]) for status in ('aberto', 'em_analise', 'resolvido', 'fechado')]
 
 
 @register.simple_tag
# M13
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -649,7 +649,7 @@
         _resp, _viva = _cred(_vivos)
         if so_janela:
             for ch in chamados:
-                ch.bola_com_a_pessoa = bola_com_a_pessoa(ch, _resp, _viva)
+                ch.bola_com_a_pessoa = bola_com_a_pessoa(ch, *_cred(_vivos.filter(pk=ch.pk)))
         # HX-PAI-MUDO: mapa pai-de-disputa -> filhos VIVOS que estao na lista.
         from chamados.models import PerguntaDisputa as _PD
         _vivo_ids = {c.id for c in _vivos}
# M14
--- a/app/templates/chamados/detalhe_local.html
+++ b/app/templates/chamados/detalhe_local.html
@@ -42,7 +42,7 @@
       {% endif %}
     </div>
     <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex-shrink:0;">
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       {% if chamado.status_local == "aberto" %}
         <span title="{{ esp.1 }}" class="hx-badge" style="background:#dcfce7;color:#166534;">{{ esp.0 }}</span>
       {% elif chamado.status_local == "em_analise" %}
# M15
--- a/app/templates/chamados/detalhe.html
+++ b/app/templates/chamados/detalhe.html
@@ -35,7 +35,7 @@
       {% endif %}
     </div>
     <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex-shrink:0;">
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       {% if chamado.status_local == "aberto" %}
         <span title="{{ esp.1 }}" class="hx-badge" style="background:#dcfce7;color:#166534;">{{ esp.0 }}</span>
       {% elif chamado.status_local == "em_analise" %}
```

## 17/12 11:45 · sessao 36cd5626fe23 · A4-HISTORICO-UMA-ESPERA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: encaminhar c1 para revisão | onde: app/ponto/services/dia_decidido.py:675

## BLOQUEIO

Nenhum no recorte verificado. A mudança de produção do diff troca a montagem do rótulo apenas para lançamentos abertos. Os quatro arquivos da cópia conferem com os blobs do diff anexado. O hash do commit inteiro fica [nao verificado], pois a cópia é entregue por `git archive`. `app/ponto/services/dia_decidido.py:671`, `bin/codex_pergunta.sh:34`

**Quem escreve e quem lê.** `do_dia` passa `ESPERA[status]` ao compositor. `linha_do_tempo` passa a mesma espera, com `get_status_display()` como fallback. `palavra_do_dia` lê `espera` só no ramo `PENDENTE` e junta o nome do tipo à frase recebida. A chamada direta sem `espera` continua coberta pelo teste da frase padrão. O significado da espera é o mesmo nos dois caminhos. O veredito do dia continua descrevendo o dia, inclusive `TRABALHOU` com pedido pendente. O veredito da linha do tempo descreve o lançamento. `app/ponto/services/dia_decidido.py:259`, `app/ponto/services/dia_decidido.py:476`, `app/ponto/services/dia_decidido.py:500`, `app/ponto/services/dia_decidido.py:675`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:146`

| Saída | Como lê |
|---|---|
| Histórico do drawer e lightbox | A view passa as linhas prontas. O template imprime `h.rotulo` na linha e acrescenta a data no título. O JS atribui o título a `textContent`. `app/ponto/views.py:2104`, `app/templates/ponto/partials/painel_ausencia.html:198`, `app/templates/ponto/partials/painel_ausencia.html:228`, `app/templates/core/_drawer_generico.html:65` |
| Prévia, “Documentos faltando” e CSV | Os três imprimem o rótulo pronto. `status` viaja em coluna própria. Os abertos aparecem com `status=todos`. `app/templates/relatorios/atestados_lote.html:79`, `app/templates/relatorios/atestados_lote.html:94`, `app/ponto/services/atestados_lote.py:128`, `app/relatorios/views.py:380` |
| Espelho, cartão PDF e API do app | Leem `palavra_dia` produzida pelo caminho de `do_dia`. O lote oferece CSV e ZIP. O botão PDF do drawer leva ao histórico anual descrito na fila. `app/ponto/services/espelho.py:327`, `app/relatorios/pdf_espelho.py:625`, `app/api/views.py:1374`, `app/relatorios/views.py:385`, `app/ponto/views.py:2125` |

A busca local examina as linhas da lista de ausências, que têm tipo, efeito e status próprios. O lote filtra por datas, tipo e status. A cor vem do veredito, a exclusão de filhas usa `documento_referencia` e a resolução de nomes duplicados no ZIP usa o nome do arquivo. Nesses leitores, nenhum filtro, regex, cor ou dedupe depende do parêntese antigo. As duas asserções exatas do texto anterior eram os selos históricos invertidos pelo diff. Leitor de e-mail e consumidor externo do CSV [nao verificado]. `app/templates/ponto/ausencias.html:97`, `app/templates/ponto/ausencias.html:160`, `app/static/js/hasner-filter.js:37`, `app/ponto/services/atestados_lote.py:57`, `app/ponto/services/atestados_lote.py:150`, `app/ponto/services/dia_decidido.py:654`, `app/ponto/services/dia_decidido.py:674`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`

**Matriz e fechados.** Os 17 tipos da semente têm os 136 casos cobertos, dois estados × com ou sem anexo × 0 ou 90 minutos. A frase segue o estado gravado e preserva minutos e anexo como campos. `Exame (tr.)` chega inteiro como rótulo curto. O fallback está coberto removendo `ESPERA` no teste, pois hoje as duas entradas de `ABERTAS` estão no mapa. `do_dia` mantém acesso estrito ao mapa. Aprovadas e rejeitadas passam pelo cartão da base porque os dois vereditos coincidem e a troca de rótulo fica fora desse caminho. R5 fixa `Atestado (abonado)` e `Atestado rejeitado, sem anexo`, com suas cores. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:106`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:127`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:140`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:148`, `app/ponto/services/ausencia.py:1030`, `app/ponto/services/dia_decidido.py:146`, `app/ponto/services/dia_decidido.py:481`, `app/ponto/services/dia_decidido.py:508`, `app/ponto/services/dia_decidido.py:671`

**RED e selos.** O anexo registra 124 testes verdes e os cinco mutantes mortos. As falhas listadas batem com as asserções na árvore. Tracebacks integrais e execução independente [nao verificado]. `x_9_red.txt:1`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:112`

| Mutante | O que faz o teste falhar | [nao verificado]
|---|---|
| M1 | Volta a frase dupla. Caem as duas matrizes, a linha e o título no drawer e as duas saídas da prévia mais o CSV. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:146`, `app/relatorios/tests/test_atestados_lote_tela.py:184` |
| M2 | O mapa copiado ignora as duas sentinelas e continua respondendo quando o mapa real é esvaziado. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:131`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:142` |
| M3 | A espera pelo documento vira espera pelo DP. A matriz, o drawer e o lote cobram a diferença. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:141`, `app/relatorios/tests/test_atestados_lote_tela.py:157` |
| M4 | O corte volta a reduzir `Exame (tr.)` a `Exame`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:137` |
| M5 | O rejeitado perde `rejeitado, sem anexo`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:159` |

O dublê entrega o queryset já ordenado e filtrado, fixa `tipo_real` e usa a semente como catálogo. O drawer passa pela rota com ORM real, duas raízes e uma filha, usando storage em memória e um cabeçalho PNG. Isso cobre o HTML entregue, inclusive as URLs e os títulos. Serviço real de arquivos, renderização da imagem e catálogo de produção [nao verificado]. A antiga asserção direta de `PENDENTE` sobre `aguardando_documento` persistido perdeu a equivalente no ORM. A matriz ainda cobra o valor diretamente, o drawer cobra as duas linhas amarelas e o selo de ORM para `aguardando_decisao` continua. A cardinalidade da asserção antiga segue coberta pelo desempacotamento unitário e pela contagem no drawer. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:86` (base, diff anexado), `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:84`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:100`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:111`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:120`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:136`, `app/ponto/tests/test_linha_do_tempo.py:86`

## FILA

1. **Nome completo do cadastro.** A composição preserva o nome que recebe do catálogo. O catálogo ainda encurta nomes cadastrados a 12 caracteres e usa `Licença` tanto para maternidade quanto para paternidade. O parêntese além do limite continua sujeito a corte. `app/ponto/catalogo/ausencias.py:132`, `app/ponto/catalogo/ausencias.py:175`, `app/ponto/services/dia_decidido.py:249`
2. **PDF do rodapé.** O componente L9 está correto, mas o destino é uma tela HTML com consulta anual própria, só de aprovadas. O selo cobra a URL e a classe `hx-btn`. O formato prometido fica fora da asserção. `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:3100`, `app/ponto/views.py:3145`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:137`
3. **L7 no bloco de decisão.** O drawer ainda escreve “Aguardando o documento” diretamente no template. A ação de aprovar é condicionada por `a.pode_aprovar`. `app/docs/LEIS-UI.md:77`, `app/templates/ponto/partials/painel_ausencia.html:322`, `app/templates/ponto/partials/painel_ausencia.html:341`, `app/ponto/models.py:745`
4. **Push ao DP.** O aviso ainda escreve “Aguarda validacao do DP.” fixo, inclusive quando o lançamento recém-criado aguarda documento. A API chama o aviso após a criação, e o corpo ignora o estado que a criação atribuiu. `app/api/views.py:1792`, `app/api/views.py:1827`, `app/ponto/services/ausencia.py:591`, `app/ponto/services/ausencia.py:945`, `app/ponto/services/ausencia.py:1060`
5. **L10 no histórico anual.** O alerta da tela vinculada pelo botão PDF ainda imprime `🚨`. `app/docs/LEIS-UI.md:120`, `app/templates/ponto/historico_atestados.html:12`

No recorte alterado, L1 segue contando as mesmas linhas e L2 segue com um compositor. `rotulo`/`situacao` serve à exibição, `status` guarda o estado e `veredito` fornece a classe da linha. A troca preserva essa divisão. A contagem de 21 lançamentos de 12 pessoas fica [nao verificado] com o material recebido. `app/ponto/services/dia_decidido.py:675`, `app/ponto/services/dia_decidido.py:691`, `app/ponto/services/atestados_lote.py:76`, `app/ponto/services/atestados_lote.py:128`

## 17/12 11:42 · sessao 2739b720599c · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code validar suíte, REDs e mutantes | onde: app/ponto/tests/test_folha_online_defasagem.py:1029, app/chamados/tests/test_e4c_f5_duble_conforme.py:40

- A segunda aprovação agora exige `EstadoDaAusenciaMudou`. O teste compara a foto gravada da competência 10 e relê o atestado para conferir o status `aprovada` e os mesmos carimbos. [test_folha_online_defasagem.py:1024](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_folha_online_defasagem.py:1024) [nao verificado]
- O AST confirmou a conta **122 da `main` + 1 do S128 + 4 da c93 = 127**, com todos os asserts da `main` preservados. Os quatro do DRY conferem o `atomic` interno, a saída `-> resolvido`, o rollback e o estado final `fechado`. [S128:409](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4b_classe_e_memoria.py:409) · [DRY:780](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4b_classe_e_memoria.py:780)
- Na busca por repetições, o Lote 7 já cobra a recusa da segunda aprovação simples e aceita repetir a edição de período, que tem regra própria. Nenhuma outra expectativa incompatível apareceu no recorte revisado. [Lote 7:389](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:389) · [Lote 7:405](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:405) · [ausencia.py:1202](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/services/ausencia.py:1202)

Na checagem isolada, o teste antigo recebeu a exceção do anexo. Admitir `aprovada` entre as origens da aprovação simples fez o novo `assertRaises` falhar. O selo passou com 127, reproduziu `127 != 123` com o valor antigo e falhou com `126 != 127` ao apagar, um por vez, cada um dos quatro asserts. As checagens rodaram em memória. Suíte com banco [nao verificado]. [ausencia.py:1215](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/services/ausencia.py:1215) · [test_e4c_f5_duble_conforme.py:93](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4c_f5_duble_conforme.py:93) [nao verificado]

## 17/12 11:41 · sessao 6b2dd25ea99e · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o RED | onde: app/chamados/tests/test_desligado_porta_do_chamado.py:282

Após a readmissão, o repasse de um chamado pelo mesmo marco do mesmo dia passa pelas guardas porque o dia está sem ausência de cobertura e a disputa nova ainda está sem perguntas. `PerguntaDisputa.abrir` busca o fato em todas as disputas do colaborador e devolve a pergunta antiga encerrada pelo desligamento. [Reativação](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/colaboradores/services/desligamento.py:308), [guarda de ausência](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/materializacao.py:83), [dedup da disputa](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:1542), [busca pelo fato](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/models.py:3394), [retorno da pergunta antiga](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/models.py:3580).

O teste usa desligamento, reativação e repasse reais, com datas fixas. Cobra que a disputa nova fique sem perguntas e que o chamado continue `aberto`. [Teste](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/tests/test_desligado_porta_do_chamado.py:282). [nao verificado]

O mutante `x_i14` troca o retorno por `return motivos, True`. Com isso, o repasse chama `analisar()` e a asserção final recebe `em_analise` onde espera `aberto`. [Mutação](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:922), [repasse por ata](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:1295), [asserção](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/tests/test_desligado_porta_do_chamado.py:336).

Sintaxe validada. Execução do teste com banco, RED e ocorrência em produção [nao verificado]. [nao verificado]

## 17/12 11:40 · sessao 273e8dd846bf · AVAIS-1712 · leitura · origem=Code

RESUMO: achado | proximo: BACKFILL-ATO-DO-DIA-REABRIR, PILHA-DA-BATIDA-RECALCULO-INLINE, ANEXO-ORFAO-REABRIR-SOB-ATOMIC (provisórios) | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94, app/ponto/registro_batida.py:228, app/ponto/signals.py:183

**Vagas liberadas [nao verificado].** O x_2 recebido termina no meio de um caminho e o x_3 não consta do dado recebido. A ordem abaixo é a das linhas vivas do x_1 entre as candidatas analisadas. A ausência de colisões, a ordem definitiva das dez e as travas que dependem dos anexos faltantes ficam [nao verificado].

### Dez candidatas para triagem

A PARADA 3 pede colaboradores e dias afetados. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. As estimativas e os REDs abaixo são propostas. A mão considera os arquivos de mudança propostos e precisa ser confirmada no diff. `CLAUDE.md:159–160,233–238` · `bin/mao_unica.py:220–237` · [nao verificado]

| Linha viva e defeito | Origem, leitores e padrão | RED pela regra, tamanho e falta |
|---|---|---|
| **786 · BACKFILL-ATO-DO-DIA-REABRIR.** O comando pode planejar uma reabertura apesar de a tarefa oferecer Responder, e calcula a reabertura sem o instante da rodada. O x_1 registra 911 com Responder e 716 recusas, sem total de pessoas distintas. `x_1_obras_sem_palavra_de_fecho.txt:786` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100,213–226` · `app/chamados/services/tarefa_do_dia.py:790–815` | Origem em `ato_do_dia` e `_rodar`, no comando manual. Leitores são o plano e o executor. Dá para reaproveitar a tarefa e passar o mesmo instante no comando. Relógio da borda, mão dupla se a mudança ficar no comando e no teste. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100,213–226` · `app/docs/GLOSSARIO.md:20` | RED com Responder acessível e recusa registrada como diagnóstico, sem entrar nos atos de reabertura. Pequena. **Sonda `reabrir_com_responder`** — contar pessoas, dias e recusas em `ato_do_dia`, cruzando com `tarefa_do_dia` no mesmo instante. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–106` · [nao verificado] |
| **818 · PILHA-DA-BATIDA-RECALCULO-INLINE.** A batida registra um `on_commit` que ainda executa o recálculo no processo da requisição. O x_1 registra 234–258 consultas e cerca de 250–320 ms por batida na medida anterior. `x_1_obras_sem_palavra_de_fecho.txt:818` · `app/ponto/registro_batida.py:221–229,254–262` · `app/ponto/services/fechamento.py:2178–2216` | Origem na fronteira `registrar_batida` → `recalcular_por_evento`. O app chama a primeira e o callback chama `recalcular_fechamento_mes`. Transactional Outbox, mão única. `app/api/views.py:660` · `app/ponto/services/fechamento.py:2195–2196` · `app/docs/PLANO-PADROES.md:10` | RED em que o commit confirma a batida, o recálculo fica a cargo do consumidor e uma reentrega não duplica o efeito. Média. **Dossiê** — medir latência, consultas e pessoas por `registrar_batida` e pelo `_rodar` real de `recalcular_por_evento`, e conferir a fronteira com FOLHA-ONLINE. `app/docs/BACKLOG.md:2613` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301–305` · [nao verificado] |
| **901 e 906 · ANEXO-ORFAO-REABRIR-SOB-ATOMIC / LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT.** O mesmo receiver pode capturar erro SQL sem isolar a transação da reabertura, da decisão ou do cancelamento de férias. `app/ponto/signals.py:97–114,151–164,179–183` · `app/ponto/services/ausencia.py:301–317,1194–1198,1484–1509,1669–1683` | Uma fatia na origem, `_cartorio_post_save_ausencia`, que já dispõe do isolamento opcional em `_julgar_dias`. Leitores do efeito são o cartório e as portas de ausência e férias. Invariante no escritor, mão única. `app/ponto/signals.py:97–114,179–183` · `app/ponto/views.py:86–89` · `app/ferias/services.py:700` · `app/docs/PLANO-PADROES.md:49` | RED de falha SQL no receiver para cada uma das três portas, com o ato principal consistente após a falha. Pequena. **Dossiê** — contar atos, colaboradores e dias que chegam a `_cartorio_post_save_ausencia`, e apurar falhas atribuíveis a `_julgar_dias`. A incidência não consta do dado. `app/ponto/signals.py:97–114,179–183` · [nao verificado] |
| **907 · LOTE7-RELOGIO-LINHA-SEM-FIM.** Uma ausência de dia único com `data_fim=None` pode consultar relógio e fechamento, embora o juiz devolva apenas aquele dia. `app/ponto/services/ausencia.py:180–189,221–233` · `app/ponto/turnos.py:2922–2933` | Origem em `_acordar_projecao`. A decisão de ausência e o cancelamento de férias passam por ela. Juiz único e relógio da borda, mão única. `app/ponto/services/ausencia.py:1283–1286,1693–1695` · `app/docs/GLOSSARIO.md:12,20` | RED com o mesmo dia invalidado e zero consultas ao teto no caso de dia único, mantendo a cobertura da ausência realmente aberta. Pequena. **Sonda `teto_sem_alcance`** — contar pessoas, dias e consultas dispensáveis pelo insumo de `_insumo_da_folha` e pela resposta de `dias_da_ausencia`. `app/ponto/services/ausencia.py:164,221–233` · `app/ponto/turnos.py:2922–2933` · [nao verificado] |
| **1057 · BUGPAR103-PAUTA-RELE-A-LINHA.** Após a recusa da porta, a Pauta DP calcula a competência com a instância lida antes do ato. `app/chamados/management/commands/bug_par_103.py:54,110–128` | Origem na emissão da Pauta do próprio comando. O leitor é o DP, e a fonte continua sendo `competencia_do_fato` sobre a linha relida. Fonte única, mão dupla se restrita à saída do comando e ao teste. `app/chamados/management/commands/bug_par_103.py:118–128` · `app/docs/GLOSSARIO.md:11` | RED com mudança de competência entre a seleção e a recusa, exigindo da Pauta o valor relido. Pequena. **Sonda `pauta_k6_foto_x_releitura`** — contar divergências, pessoas e dias comparando `competencia_do_fato` na foto e na releitura, pelo caminho de diagnóstico, sem `--apply`. `app/chamados/management/commands/bug_par_103.py:54–58,87–95,118–128` · [nao verificado] |
| **1129 · REVERTER-REGEN-TRIESTADO.** A reversão transforma DNA sem marcos em `trabalha=False`, perdendo a distinção quando o valor anterior era `None`. `app/ponto/portas/celula.py:923–925,939–945` | Origem em `reverter_regeneracao_dia`. Leitores são a célula restaurada e os consumidores do evento. Célula soberana e estado explícito, mão única. `app/ponto/portas/celula.py:939–948` · `app/docs/GLOSSARIO.md:11,34` | RED de reversão que restaura `None` e preserva `False` no controle de folga. Média. **Dossiê** — verificar quantos valores anteriores são recuperáveis e se a fatia cabe na célula de competência aberta sem mudança de dado de escala ou vínculo. A guarda e sua exceção estão na porta. `app/ponto/portas/celula.py:914–928` · [nao verificado] |
| **1162 · VETO-IMPRESSAO-NUNCA-BATEU.** O ramo sem batida pula a lavra com hash igual mesmo quando só muda o veto, que ficou fora da impressão. `app/ponto/services/cartorio.py:1417–1429,1474–1486,1631–1637` | Origem na impressão do ramo `nunca_bateu`. O leitor é o portão de idempotência do cartório. Cabe testar com o juiz já usado no ramo normal. Fonte única, mão única. `app/ponto/services/cartorio.py:1549–1557` · `app/ponto/services/furos_vetados.py:21,30` · `app/docs/GLOSSARIO.md:11` | RED com dois julgamentos em competência aberta, insumos iguais e veto diferente. Pequena. **Sonda `veto_nb_sem_relavra`** — contar pessoas e dias em que `motivo_do_veto` varia e `impressao_insumos` do ramo permanece igual, distinguindo mudança de veredito de mudança só de hash. `app/ponto/services/cartorio.py:500,1474–1486` · `app/ponto/services/furos_vetados.py:30` · [nao verificado] |
| **1186 · CAL-CUSTO-NO-MAPA-DE-FUROS.** O mapa carrega a frota uma vez para o status e volta a montar uma carga por cartão. O `~750` do x_1 é estimativa. `x_1_obras_sem_palavra_de_fecho.txt:1186` · `app/relatorios/furos.py:144–149,184–188` · `app/colaboradores/services/calendario.py:350–355` | Origem em `dataset_furos`, na alimentação de `contexto_calendario`. Leitores são tela e PDF. Projeção pela mesma fonte, mão única se a mudança alcançar `CargaDaJanela`; mão dupla se ficar no relatório e no serviço de calendário. `app/relatorios/views.py:1603–1625` · `app/docs/PLANO-PADROES.md:55–57` · `bin/mao_unica.py:22–28` | RED com vários cartões, mesmos estados e teto de consultas que morda a carga repetida. Média. **Sonda `carga_por_cartao`** — contar pessoas, cartões e consultas de `dataset_furos` nos modos padrão e Todos. `app/relatorios/furos.py:122,144–188` · [nao verificado] |
| **1189 · CAL-RODAPE-E-PDF-SEM-CERTIDAO.** O rodapé já conta `sem_certidao`; o PDF ainda desenha o estado com a aparência genérica. `app/colaboradores/services/calendario.py:914–918` · `app/templates/colaboradores/partials/_calendario_grade.html:208–210` · `app/relatorios/furos_pdf.py:10–21,53–57` | Saldo em `_card_flow`; o PDF já recebe o status do mesmo calendário. Fonte única para a apresentação, mão dupla. `app/relatorios/views.py:1611–1625` · `app/relatorios/furos_pdf.py:25–57` · `app/docs/GLOSSARIO.md:11` | RED com `sem_certidao` distinguível de `sem_dados` no PDF, sem alterar as contagens. Pequena. **Sonda `pdf_sem_certidao`** — contar pessoas e dias desse estado nos cartões de `dataset_furos` que a rota entrega ao PDF. `app/relatorios/furos.py:146–165` · `app/relatorios/views.py:1611–1625` · [nao verificado] |
| **1341 · BO-PILULA-DISSONANTE-FALLBACK.** Se a leitura do placar e o cálculo ao vivo falham, a navbar rotula o total da fila como “pra decidir”. `app/core/context_processors.py:78–93` · `app/chamados/services/painel.py:158–175` · `app/templates/base.html:173` | Origem em `navbar_context` → `_badge_staff`. A navbar é a leitora e `exige_o_admin(particionar_verbos(...))` já dá o significado esperado. Fonte única, mão dupla. `app/core/context_processors.py:59,87–93,154–156` · `app/chamados/services/verbos.py:25–30` · `app/docs/GLOSSARIO.md:11` | RED com falha nas duas fontes e totais diferentes, em que o badge não usa a fila como número de decisões. Pequena. **Sonda `badge_fallback_diverge`** — contar ocorrências do ramo e pessoas e dias nos conjuntos divergentes, comparando `qs_na_fila` com `particionar_verbos` e `exige_o_admin`. O dado não traz a frequência desse ramo. `app/core/context_processors.py:85–93` · `x_1_obras_sem_palavra_de_fecho.txt:1341` · [nao verificado] |

Na frente dessas candidatas, a **746** já cruza `fora_da_folha.py` com o primeiro bloco do x_2, e a **781** espera lei. A **795** traz chaves residuais e prosa em comentário, sem efeito demonstrado. Nas **862–864**, há texto fixo, lacuna de teste e docstring divergente, sem defeito de execução demonstrado para ocupar vaga. `app/docs/BACKLOG.md:746,781,795,862–864` · `x_2_em_voo.txt:1–6` · `app/colaboradores/services/calendario.py:854–856` · `app/templates/colaboradores/partials/_calendario_grade.html:125–126` · `app/templates/core/_dialogo.html:159` · `app/escala/tests/test_editor_calendario_tres_grades.py:17` · [nao verificado]

### Fechar a linha

| Linha viva | Prova na cópia |
|---|---|
| **770 · RC1-3-FRACAO-14** | O texto já diz “ao menos uma com 14 dias ou mais”. `app/templates/ferias/agendar.html:10` |
| **810 · LANCAR-AUSENCIA-AFASTA-DESLIGADO** | O POST procura o colaborador na mesma lista da tela e recusa antes de lançar. `app/ponto/views.py:2605–2610` |
| **826 · TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA** | A grade inclui domingo e é exibida no 6x1. O POST passa os horários por dia à porta, que os grava no tipo. `app/templates/escala/wizard_tipo_escala.html:229–234,274–285` · `app/escala/views_wizard.py:53–59,98–109` · `app/escala/services/cadastro_tipo.py:267–269` |
| **860 · BUG-PAR-F6-EXPORTADO** | A guarda da escrita cobre `aprovado` e `exportado` no mesmo ramo. Baixa da cura funcional, com a lacuna de selo específico já anotada. `app/ponto/registro_batida.py:205–210` · `app/ponto/janelas.py:96–104` · `app/docs/BACKLOG.md:860` |
| **948 · TRAVA-COLAB-X-DISPUTA** | A retratação pega a ordem antes do ato. A porta trava Colaborador, Disputa, Chamado e Pergunta nessa sequência. `app/chamados/reconciliador.py:570–580` · `app/chamados/models.py:3201–3229` |
| **1013 · E4CAL-P3-ULTIMO-RECURSO-ENGOLE** | A exceção marca a oferta como desconhecida, o campo publicado fica `None` e a grade só oferece a ação quando ele é verdadeiro. `app/colaboradores/services/calendario.py:612–614,889–896` · `app/templates/colaboradores/partials/_calendario_grade.html:149` |
| **1014 · E4CAL-P3-CENSO-HOJE-PORTA-CURTA** | O censo exige que `hoje` corresponda a `agora` e usa esse instante na carga que alimenta `porta_da_tarefa`. `app/chamados/services/vigia_fio.py:296–315,385–391` |
| **1048 · LENVIVOS-CHAVE-DO-DIA** | Emissor, cartório e comando supra já chaveiam por `dia_do_fato(..., fortes=True)`. `app/ponto/management/commands/emitir_furo_retroativo.py:75–82` · `app/ponto/services/cartorio.py:155` · `app/ponto/management/commands/supra_juiz.py:167` |
| **1096 · CODS-DO-ATO** | O cartório tira `cods` do lote na entrada do ato e só agrega os códigos do ato na saída. Há selo de regressão para dois colaboradores. `app/ponto/services/cartorio.py:1052,1255–1262` · `app/ponto/tests/test_cods_do_ato.py:5,105` |
| **1172 · DIAS-ENCERRADOS-CHAVE-DO-CARTORIO** | O mapa com chave composta fica no encerramento. `turnos_do_colab` recebe a janela sem esse mapa, e o selo compara as duas portas com células fornecidas. `app/ponto/turnos.py:2094–2124` · `app/ponto/tests/test_c1_dias_encerrados.py:53–77` |
| **1187 · CAL-DOIS-RELOGIOS** | `contexto_calendario` resolve `agora` uma vez e deriva `hoje` do mesmo instante. `app/colaboradores/services/calendario.py:286–297` |
| **1308 · DASHBOARD-V2-ROTULO-A-MAO** | A view lê `projecao_do_app` e o cartão usa seu rótulo, cor e contagem. O selo injeta valores distintos da projeção. `app/core/views.py:248–251` · `app/templates/core/dashboard_colaborador_v2.html:79–80` · `app/core/tests/test_dashboard_badge.py:116–122` |
| **1616 · O168** | O cartório consulta `pode_executar_csf` antes de retratar pelo evento. `app/ponto/services/cartorio.py:1335–1345` |
| **1618 · O169** | O seletor dos chamados vivos de cluster consulta a premissa na célula e só seleciona para fechar quando a premissa morreu. `app/ponto/services/cluster_espurio.py:60–80` |
| **1684 · O260** | Com `com_dias=True`, a saída vazia é `([], [])` e a saída normal também devolve uma dupla. `app/folha/export.py:1339–1347` |

## 17/12 11:38 · sessao fc72ca3c6913 · O10-D-PERMUTA-RECIPROCA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

_3751 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
