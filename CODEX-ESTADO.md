# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 15:27** · publicado em **19/12/2026 15:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 15:27 · sessao 4f25b7fe1906 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suíte, depois opus APROVA-DIFF | onde: app/ponto/tests/test_intervalo_regressoes_f20.py:108

## 1. Entrega

Alterações realizadas nos 18 arquivos autorizados, incluindo o novo [test_intervalo_regressoes_f20.py](ponto/tests/test_intervalo_regressoes_f20.py).

- Sintaxe dos 18 arquivos validada por AST.
- `git diff --check` passou. [nao verificado]
- **D10 permanece na fila**, conforme a condição expressa do contrato. A preservação das asserções existentes exige conservar a geometria histórica da releitura. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348`.
- Execução dos REDs, mutantes, suíte Django, DIFF financeiro na sombra e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 2. Diff por decisão

| Decisão | Alteração |
|---|---|
| D1 | O oráculo recebe as decisões por período e soma os déficits publicados. A releitura consome o déficit da valoração conservada. `app/ponto/calculador/alimentacao.py:715`, `app/ponto/calculador/regras.py:891`, `app/ponto/calculador/periodo.py:363`. |
| D2 | A mesma aritmética das pausas fixas serve ao previsto e ao declarado. O limite comercial consome o desconto integral. `app/escala/utils.py:2361`, `:2408`, `:2495`, `app/ponto/juiz_batida.py:920`. |
| D3 | `base_he_comercial` publica a referência financeira pelo juiz existente. A geometria da virada continua sendo perguntada à autoridade registrada. Motor, oráculo e releitura recebem essa referência. `app/ponto/juiz_batida.py:920`, `app/ponto/motor_calculo_v2.py:3791`, `:3881`, `app/ponto/calculador/regras.py:904`, `app/ponto/calculador/periodo.py:882`. |
| D4 | A dobra comercial é valorada nas parcelas fechadas antes da publicação no portador aberto. A reapuração mensal conserva as contribuições publicadas. `app/ponto/motor_calculo_v2.py:3153`, `:3821`, `:3856`. |
| D5 | `marcos_apagados` inclui as faltas escalares da ata. Relatório, inteligência e worklist tratam a identidade quando a hora é `None`. A prova positiva é publicada pelo cartório e lida pelo lastro. `app/ponto/services/lastro.py:120`, `:184`, `:191`, `app/relatorios/furos.py:53`, `:60`, `app/inteligencia/calculadores.py:69`, `app/ponto/worklist.py:26`. |
| D6 | A testemunha positiva exige gozo reconhecido unívoco, turno fechado e correspondência com as batidas apuráveis. `app/ponto/juiz_batida.py:298`. |
| D7 | Versão 6 declarada com horizonte `2026-11`. As duas guardas da passagem ordinária consideram a identidade escalar. `app/ponto/services/cartorio.py:162`, `:1685`, `:1801`. |
| D8 | Guarda compartilhada de competência entregue nos ramos normal e sem adesão. A lavratura unitária reconhece a ata escalar na verificação da ordem das travas. `app/ponto/services/cartorio.py:1435`, `:1512`, `:1681`, `:2515`. |
| D9 | A apuração por fatia resolve as vigências da janela do esmeril. `app/ponto/services/esmeril_espelho.py:209`. |
| D10 | Fora desta volta. A releitura das classes conservadas mantém a geometria histórica exigida pelo selo existente. `app/ponto/calculador/periodo.py:781`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348`. |
| D11 | Mantida a cobrança estrutural da autoridade da virada no motor. `app/ponto/tests/test_turno_meia_noite_comercial.py:19`, `app/ponto/motor_calculo_v2.py:3799`. Preservação de todas as asserções na execução [nao verificado]. |
| D12 | Os dois leitores de chamados consultam a testemunha escalar pela identidade cobrada. Conservada a régua de concordância. `app/chamados/juizes.py:1069`, `:1560`. |
| D13 | Constante `VERSAO_INTERVALO_ESCALAR = 6`, horizonte literal e ensaio pendente de medida na sombra. Ajustados os selos O219 e C7. `app/ponto/services/cartorio.py:162`, `:275`, `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:164`. |
| D14 | O teste cobra a base 720 na chamada feita pelo juiz e ausência de chamada a `Regua.minimo_de_intervalo` na releitura. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `:193`. |
| D15 | Entregues as alterações independentes. A pendência explícita é D10, descrita abaixo com as asserções envolvidas. |

## 3. Contas dos REDs e controles

Valores esperados pela regra. Execução [nao verificado].

| RED | Conta e motivo esperado do vermelho na base |
|---|---|
| D1 12x36 | T = 600 + 50 = 650. O primeiro período tem I60, o segundo I0. P660, referência720, HE0. A conta agregada pelo vão70 produz indevidamente I0. O RED realiza também a lavratura pelo fechamento. `app/ponto/tests/test_intervalo_regressoes_f20.py:98`, `:108`. |
| D1 comercial | T = 330 + 230 = 560. Ambos os períodos abaixo do gatilho, I0. Referência540, HE20. A conta agregada pelo vão30 produz I30. `app/ponto/tests/test_intervalo_regressoes_f20.py:117`. |
| D2 12x36 | P = 720 − 170 = 550. Gozo40, T680, I = 65 + 65 = 130. Limite680, HE0. Com declarado85, a recomposição daria limite635 e HE45. `app/ponto/tests/test_intervalo_regressoes_f20.py:126`, `:140`. |
| D2 comercial | Mesma conta P550, declarado170, T680, I130, limite680, HE0. `app/ponto/tests/test_intervalo_regressoes_f20.py:144`. |
| D2 controles de excesso | Presença750 − gozo40 = T710. I130, limite680, HE30 nas duas famílias. `app/ponto/tests/test_intervalo_regressoes_f20.py:148`, `:152`. |
| D3 | T = 250 + 360 = 610. P660, I0, referência financeira480. HE130 = HE50 de 120 + HE100 de 10. `app/ponto/tests/test_intervalo_regressoes_f20.py:156`. |
| D4 | Pago300, crédito90, gozo15, I45. Dobra390 − 45 = 345. Diurna255, noturna90. O RED usa feriado ORM e pareador real, com o destinatário do crédito identificado pela composição publicada. `app/ponto/tests/test_intervalo_regressoes_f20.py:169`. |
| D5 | E07/S16, duração60. P480, dois marcos externos acesos e duas faltas escalares. Quatro previstos, dois furados, duas linhas sem proposta de hora e duas identidades na reemissão. `app/ponto/tests/test_intervalo_regressoes_f20.py:210`. |
| D12 concordância | S12/E13 produzem gozo60. Respostas 12:00/13:00, deltas0. Fatos positivos e perguntas resolvidas. `app/ponto/tests/test_intervalo_regressoes_f20.py:253`. |
| D12 divergência | S12:40/E13:40 mantêm gozo60, mas as respostas diferem 40 minutos das luzes. Perguntas permanecem vivas. `app/ponto/tests/test_intervalo_regressoes_f20.py:266`. |
| D12 sem batida | Duas faltas permanecem lavradas. Fato `False`, concordância `None`, perguntas vivas. `app/ponto/tests/test_intervalo_regressoes_f20.py:277`. |
| D6 | Dois gozos reconhecidos, de 20 e 60 minutos. Sem identidade unívoca para escolher a pausa da pergunta, concordância `None`. `app/ponto/tests/test_intervalo_regressoes_f20.py:284`. |
| D7 estoque | Impressão da versão5, zero faltas e zero perguntas. Passagem ordinária da versão6 publica duas faltas e duas perguntas. Segunda passagem preserva a fotografia e os PKs das perguntas. `app/ponto/tests/test_intervalo_regressoes_f20.py:323`. |
| D7 guardas | Mesmo hash, ata incompleta com uma identidade. A passagem ordinária precisa repor a segunda identidade. O caso prende separadamente as duas guardas. `app/ponto/tests/test_intervalo_regressoes_f20.py:336`. |
| D7 controles | A foto entregue e a foto da competência anterior ao horizonte conservam a impressão e a ata. `app/ponto/tests/test_intervalo_regressoes_f20.py:349`, `:356`. |
| D8 | Duas marcas apuráveis passam a zero após retratação pela porta humana. O RED verifica a chamada adiada após commit e compara ata, veredito, protestos, impressão e instante de lavra. A competência aberta constitui o controle. `app/ponto/tests/test_intervalo_regressoes_f20.py:363`, `:385`, `:394`. |
| D9 | Três dias com P240/T300/HE60. Vínculo encerrado no terceiro dia, janela até o quinto. A6 deve conter os três dias. `app/ponto/tests/test_esmeril_espelho.py:199`. |
| D14 | P660/T650/A30/I60. O juiz recebe base720 para o mínimo e a releitura realiza zero chamadas a `Regua.minimo_de_intervalo`. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `:193`. |

Os casos que conservam um estado anterior constituem controles do respectivo RED causal. Placar, pilhas de falha e morte dos mutantes [nao verificado].

## 4. Contraexemplos adicionais

Contas por leitura do código. Execução [nao verificado].

| Decisão | Contraprova |
|---|---|
| D1 | Comercial E04:30/S10/E13:10/S17. T560, vão190, I0, referência540, HE20. A cura mantém esse caso vizinho. `app/ponto/tests/test_intervalo_regressoes_f17.py:207`. |
| D2 | Uma pausa85, gozo20, presença720. P635, T700, I65, limite700. A restituição integral continua correta quando existe somente uma pausa. `app/escala/utils.py:2361`, `:2408`. |
| D3 | Comercial diurno 07–17, pausa72. P528 e T558 resultam em HE30. A passagem diurna conserva a referência pelos marcos. `app/ponto/tests/test_comercial_he_marcos.py:41`. |
| D4 | Pago300, dois créditos45 e 30, I30. Dobra345, dos quais 75 noturnos. `app/ponto/tests/test_intervalo_regressoes_f15.py:44`. |
| D5 | E07 sem saída externa conserva a cobrança pela ponta externa e sua retenção. `app/ponto/tests/test_intervalo_regressoes_f17.py:249`. |
| D6 | Duas marcas separadas por 10 minutos ficam abaixo do piso de reconhecimento da pausa. A publicação positiva depende de gozo reconhecido. `app/ponto/turnos.py:482`, `app/ponto/juiz_batida.py:298`. |
| D7 | Com corte21, 20/10 pertence à competência10 e 21/10 à competência11. Somente a segunda alcança a versão6. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:42`. |
| D8 | Nova batida em dia com ata escalar entregue alcança a guarda compartilhada antes da relavratura. `app/ponto/services/cartorio.py:1681`. |
| D9 | Períodos repetidos em apenas dois dias distintos continuam insuficientes para A6. `app/ponto/tests/test_esmeril_espelho.py:243`. |
| D10 | L-084 com E08/S10:30/E11/S13:30. Motor T330 e releitura histórica T300. O selo existente cobra T300. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:338`, `:348`. |
| D11 | A retirada da consulta geométrica à travessia da meia-noite faria falhar a asserção estrutural existente. A consulta permanece como alimentação do juiz financeiro. `app/ponto/tests/test_turno_meia_noite_comercial.py:19`, `app/ponto/motor_calculo_v2.py:3799`. |
| D12 | Uma luz a quatro minutos da resposta pode resolver pela classe A se o veredito permitir. A tolerância existente é aplicada sobre a luz publicada. `app/chamados/juizes.py:1520`, `:1579`. |
| D13 | Competência08 permanece sem versão, 09 na versão1 e 10 na versão4. `app/ponto/tests/test_o219_versao_da_regra.py:94`. |
| D14 | No comercial com períodos330 e230, ambos ficam abaixo do gatilho, logo o déficit publicado é zero por período. `app/ponto/juiz_batida.py:946`. |
| D15 | O conflito do L-084 acima impede ampliar a cura da geometria conservada sem alterar as asserções de `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348` e `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:197`. A D1 financeira prossegue e D10 permanece na fila. |

## 5. Quem mais lê os campos modificados

Os seguintes sítios incluem os leitores enumerados no censo. As referências dos arquivos preservados correspondem à base fornecida.

**Valoração financeira, déficit e referência de HE**

- Consumo pelo motor e recomposição do limite. `app/ponto/motor_calculo_v2.py:2267`, `:2092`, `:3881`.
- Projeção financeira e decisão diária. `app/ponto/calculador/alimentacao.py:106`, `:620`, `:715`, `app/ponto/calculador/regras.py:891`, `:904`.
- Releitura e limite do dia. `app/ponto/calculador/periodo.py:363`, `:882`.
- Lavratura do oráculo e coluna de intra. `app/ponto/services/fechamento.py:1510`, `app/ponto/services/dia_pago.py:354`.

**Intervalo declarado integral**

- Previsto e declarado compartilham a conta. `app/escala/utils.py:2361`, `:2375`, `:2495`.
- Memo do motor e referência conservada. `app/ponto/motor_calculo_v2.py:1516`, `app/ponto/juiz_batida.py:912`.
- Espelho, oráculo, régua da releitura e guarda da exportação. `app/ponto/services/espelho.py:1204`, `app/ponto/calculador/alimentacao.py:694`, `app/ponto/calculador/periodo.py:520`, `app/folha/porta_export.py:387`.

**Parcelas da dobra e HE100 noturna**

- Escritor único da dobra e seu portador. `app/ponto/motor_calculo_v2.py:2048`, `:3153`.
- Projeção das parcelas e releitura da composição aberta. `app/ponto/calculador/alimentacao.py:110`, `:734`, `app/ponto/calculador/periodo.py:627`.
- Fechamento e lavratura diária. `app/ponto/services/fechamento.py:1221`, `app/ponto/services/dia_pago.py:208`.

**Identidades escalares apagadas**

- Relatórios, contagem de marcos e worklist. `app/relatorios/furos.py:46`, `:60`, `:219`, `app/inteligencia/calculadores.py:69`, `:154`, `app/ponto/worklist.py:26`.
- Prévia e colaboradores sem furo. `app/folha/previa.py:85`, `app/folha/services/sem_furo.py:23`.
- Reemissão C2 e classificação da ponta. `app/chamados/reconciliador.py:895`, `app/ponto/supra_juiz.py:347`, `app/ponto/services/cartorio.py:2367`.
- Leitores adicionais da base. `app/relatorios/dia_da_frota.py:24`, `app/chamados/management/commands/nomear_marco_por_lampada.py:61`, `app/ponto/management/commands/curar_residuo_bug115.py:84`.

**Testemunha escalar positiva**

- Origem, publicação e leitura. `app/ponto/juiz_batida.py:298`, `app/ponto/services/cartorio.py:1731`, `app/ponto/services/lastro.py:184`.
- Fato do marco e concordância da resposta. `app/chamados/juizes.py:1004`, `:1520`.
- Consumidores do fato publicado e do lastro. `app/chamados/models.py:1389`, `:1632`, `:3850`, `app/chamados/services/materializacao.py:279`, `app/chamados/services/vigia_fio.py:887`, `app/chamados/services/rejuncao.py:147`, `app/chamados/reconciliador.py:1289`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:44`, `app/ponto/signals.py:231`, `app/ponto/management/commands/detectar_ausencias.py:406`.

**Versão e impressão do cartório**

- Versão declarada, leitura da competência e guardas. `app/ponto/services/cartorio.py:162`, `:284`, `:1685`, `:1801`.
- Passagem ordinária e lavratura unitária. `app/ponto/management/commands/processar_cartorio.py:70`, `app/ponto/services/cartorio.py:2439`.

**Assinaturas do esmeril**

- Apuração por fatia, retrato individual, lavra da frota e validação. `app/ponto/services/esmeril_espelho.py:209`, `:257`, `:383`, `app/api/views_mensageria.py:1825`, `app/escala/services/cadastro_realidade.py:1127`, `app/chamados/services/validacao.py:1364`.

## 6. Mutantes para o Code

Mutantes descritos abaixo para aplicação isolada. Execução e certificação [nao verificado].

### M1 — intra pelo agregado do dia

`app/ponto/calculador/regras.py:891`

```diff
-        if valoracoes and all(v['deficit'] is not None for v in valoracoes):
-            suprimido = sum(v['deficit'] for v in valoracoes)
-        else:
-            suprimido = max(0.0, _minimo - _pausa_he) if _trab_he > 360 else 0.0
-            if suprimido <= TOLERANCIA_INTRA_MIN:
-                suprimido = 0.0
+        suprimido = max(0.0, _minimo - _pausa_he) if _trab_he > 360 else 0.0
+        if suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = 0.0
```

Morte esperada pelos REDs D1, respectivamente I0 em lugar de I60 e I30 em lugar de I0. `app/ponto/tests/test_intervalo_regressoes_f20.py:108`, `:117`.

### M1b — retirar a valoração também da releitura

`app/ponto/calculador/periodo.py:363`

```diff
-    deficit = (valoracao['deficit'] if valoracao is not None
-               else intra_indenizada_do_dia(bruto, gozado, regua, trab))
+    deficit = intra_indenizada_do_dia(bruto, gozado, regua, trab)
```

Morte esperada pela chamada indevida a `Regua.minimo_de_intervalo` na D14. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`.

### M2 — somente a primeira pausa no declarado

`app/escala/utils.py:2408`

```diff
-        return _desconto_das_pausas(span, pausas or ((hii, hfi),))
+        return _desconto_das_pausas(span, (pausas or ((hii, hfi),))[:1])
```

Morte esperada pelo declarado85 em lugar de170. `app/ponto/tests/test_intervalo_regressoes_f20.py:137`.

### M3 — limite comercial pela primeira pausa

`app/ponto/juiz_batida.py:939`

```diff
-                limite -= _desconto_das_pausas(limite, pausas or ((hii, hfi),))
+                limite -= _desconto_das_pausas(limite, ((hii, hfi),))
```

Morte esperada no controle comercial T710. Limite mutante635 + 130 = 765 e HE0, diante de limite680 e HE30. `app/ponto/tests/test_intervalo_regressoes_f20.py:148`.

### M4 — retirar a referência histórica480

`app/ponto/juiz_batida.py:930`

```diff
         hi, hf, hii, hfi, cruza = marcos_da_referencia(dia)
+        if hi and hf and cruza:
+            limite = contexto['ler_previsto'](dia)
         if hi and hf and not cruza:
```

Morte esperada por referência660 e HE0 em lugar de130. `app/ponto/tests/test_intervalo_regressoes_f20.py:156`.

### M5 — reapurar a dobra sobre o portador aberto

`app/ponto/motor_calculo_v2.py:3821`

```diff
-        dobras_compostas = {dia_da_jornada[id(p)] for p in resultado.periodos
-                            if (p.decisao_intervalo or {}).get('composicao_aberta')
-                            and self._feriado_dobra_no_dia(dia_da_jornada[id(p)])}
+        dobras_compostas = set()
```

O reset mensal elimina a publicação das parcelas da composição. Morte esperada pela perda do split255/90 e da HE100 noturna90. `app/ponto/tests/test_intervalo_regressoes_f20.py:169`.

### M6 — escalares fora de `marcos_apagados`

`app/ponto/services/lastro.py:139`

```diff
-    fora.extend(ata.get('marcos_intervalo_faltantes') or ())
```

Morte esperada pelas faltas omitidas e pela contagem2/0 em lugar de4/2. `app/ponto/tests/test_intervalo_regressoes_f20.py:210`.

### M7 — testemunha positiva fora da ata

`app/ponto/services/cartorio.py:1730`

```diff
-                if acesos:
-                    ata['marcos_intervalo_acesos'] = acesos
```

Morte esperada pela falta da testemunha das luzes e pela ausência de resolução da resposta concordante. `app/ponto/tests/test_intervalo_regressoes_f20.py:253`.

### M8 — versão nova fora da impressão

`app/ponto/services/cartorio.py:165`

```diff
-    (VERSAO_INTERVALO_ESCALAR, '2026-11'),
```

Morte esperada no processamento ordinário do estoque da regra5 e no selo da declaração O219. `app/ponto/tests/test_intervalo_regressoes_f20.py:323`, `app/ponto/tests/test_o219_versao_da_regra.py:79`.

### M8a — primeira guarda sem identidade escalar

`app/ponto/services/cartorio.py:1685`

```diff
         if (_em_dia and not forcar and not ata_anterior.get('batida_sem_par')
-                and not ata_anterior.get('marcos_intervalo_faltantes')
                 and not (ponta_sem_par and incluir_razoes)):
```

### M8b — segunda guarda sem identidade escalar

`app/ponto/services/cartorio.py:1801`

```diff
         if (_em_dia and not forcar
-                and all(ata_anterior.get(chave) == _ata_agora.ata.get(chave)
-                        for chave in ('batida_sem_par', 'marcos_intervalo_faltantes', 'marcos_intervalo_acesos'))):
+                and ata_anterior.get('batida_sem_par') == _ata_agora.ata.get('batida_sem_par')):
```

Morte esperada dos dois mutantes, isoladamente, pela ata com apenas uma identidade e impressão igual. `app/ponto/tests/test_intervalo_regressoes_f20.py:336`.

### M9 — guarda sem adesão sem identidade escalar

`app/ponto/services/cartorio.py:1512`

```diff
-            if _proteger_ata_entregue(cel):
+            if (getattr(cel, 'ata', None) or {}).get('batida_sem_par') and _proteger_ata_entregue(cel):
```

Morte esperada após o commit da retratação das duas batidas em competência entregue, pela alteração da fotografia protegida. `app/ponto/tests/test_intervalo_regressoes_f20.py:385`.

### M10 — exigir vínculo no último dia

`app/ponto/services/esmeril_espelho.py:209`

```diff
-        r = apurar_por_fatia(c, ini, fim, bs, _escalas, _celulas, montar_motor).resultado
+        ec = vinculo_do_dia_carregado(c.pk, fim)
+        r = (apurar_por_fatia(c, ini, fim, bs, _escalas, _celulas, montar_motor).resultado
+             if ec and ec.tipo_escala else None)
```

Morte esperada pela ausência

[truncado em 20000 de 21913 caracteres]

## 19/12 15:11 · sessao ddc911a74447 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: compatibilizar o cadastro inicial e completar a certificacao dos mutantes | onde: app/ponto/migrations/0052_seed_tipoausencia.py:12

## 7. Recusas dos atos do DP

**BLOQUEIA 1 — Cadastro inicial incompatível com a nova admissão.**

Contraexemplo determinístico em tenant recém-criado: lançar saída antecipada de 60 minutos. A migration semeia o tipo como SUPRIME parcial, a tela oferece o lançamento e a nova validação recusa essa combinação, inclusive com zero minutos. O bootstrap do tenant conserva esse cadastro. Na MAIN, a combinação era admitida. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`, `app/templates/ponto/lancar_ausencia.html:68`, `app/ponto/services/ausencia.py:75-103`, `app/tenants/bootstrap.py:19-43`, x_1.

A situação atual desses dois tipos em produção está [nao verificado].

**FILA 1 — Mensagens de recusa parcialmente acionáveis.**

- Inativação e retirada da parcialidade indicam expressamente a correção das ausências vinculadas. `app/ponto/services/ausencia.py:2030-2034`.
- Minutos em tipo integral indicam qual opção do cadastro corrigir. `app/ponto/services/ausencia.py:85-89`.
- SUPRIME parcial informa a incompatibilidade, mas o lançamento recusado não orienta o DP a corrigir o cadastro. Efeito inválido devolve mensagem igualmente genérica. Essas recusas são novas em relação à MAIN. `app/ponto/services/ausencia.py:79-83`, `app/ponto/views.py:2667-2668`, x_1.

**Alcance das recusas**

- Resolver dia em lote trata a recusa individualmente e continua processando as datas. Se todas solicitarem o mesmo tipo inválido, todas serão recusadas. `app/ponto/services/veredito_celula.py:500-513`, `app/ponto/views.py:3651-3685`.
- O abandono provisório possui transação abrangendo todo o comando. Uma recusa de `falta` pode desfazer o lote inteiro. A materialização de respostas de chamados também depende da admissão de `falta` e `atestado`. A existência de cadastro inválido desses tipos em produção está [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22,73-112`, `app/chamados/services/materializacao.py:1126,1265-1268`.
- A API devolve as novas recusas como HTTP 400. O aviso por push permanece reservado ao 409, comportamento herdado da MAIN. A apresentação efetiva no aplicativo está [nao verificado]. `app/api/views.py:1800-1819`.

## 8. Dinheiro e TXT

Nenhuma alteração direta de fórmula das rubricas foi identificada. O TXT continua lendo os campos financeiros do fechamento e as datas de falta. A mudança dos três mapas de grade materializa o previsto, realizado limitado e abono exigidos pelo contrato. `app/folha/export.py:453-466,843-855`, `app/ponto/services/fechamento.py:1320-1346`, `app/ponto/services/dia_pago.py:419-434`.

**FILA 2 — Rubrica 8792 na futura correção cadastral.**

Contraexemplo: uma saída antecipada aprovada de 60 minutos cadastrada como DESCONTA entra na seleção de datas de falta. O exportador conta a data inteira na rubrica 8792, sem distinguir a parcialidade. A MAIN já possui esse comportamento. A alteração cadastral da O28 exige conferir essa consequência na sombra. `app/folha/export.py:71-93,146-181,215-221,851-855`, `app/docs/CORTES.md:408`.

O impacto efetivo no TXT da frota está [nao verificado]. A medição reservada à sombra fica fora dos bloqueios deste laudo.

## 9. RED, mutantes, semente e concorrência

O controle apresentado executou 274 testes com sucesso. REDe e REDobra morreram. `x_6_placar.txt:1-3`. [nao verificado]

| Mutante | Avaliação |
|---|---|
| M1, M2, M4 | Falhas coerentes com as guardas cadastrais e de admissão. `app/ponto/tests/test_abono_le_catalogo.py:125-184`, `x_6_placar.txt:4-6`. |
| M5, M6 | Falhas coerentes com leitura fresca, cache e propagação de erro. `app/ponto/tests/test_abono_le_catalogo.py:186-210`, `x_6_placar.txt:7-8`. |
| M7, M8 | Falhas coerentes com a prova positiva do previsto zero. `app/relatorios/tests/test_lavratura_parcial.py:198-272`, `x_6_placar.txt:9-10`. |
| M9 | Falhas coerentes com horizonte e impressão sensível ao efeito. `app/ponto/tests/test_abono_le_catalogo.py:214-267`, `x_6_placar.txt:11`. |
| M10 | Morrem os três cenários adicionais de concorrência e os dois que exigem SHARE. O SQLSTATE 40P01 está [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:433,513-592`, `x_6_placar.txt:12`. |
| M11 | Morrem os controles de espera e serialização esperados. `app/ponto/tests/test_abono_a4_portas.py:431-452,560-592`, `x_6_placar.txt:13`. |
| M12 | Morrem precisamente os dois testes que exigem FOR SHARE quando o cadastro ganha. `app/ponto/tests/test_abono_a4_portas.py:433,457-465`, `x_6_placar.txt:14`. |
| M13 | Morre exclusivamente a recomposição do catálogo, coerente com a retirada da invalidação do cache. `app/ponto/tests/test_abono_a4_portas.py:360-373`, `x_6_placar.txt:15`. |

### Semente e asserções antigas

A semente reproduz os valores das migrations 0052, 0062 e 0063, inclusive a combinação inválida de atraso e saída antecipada. Preserva registros existentes e invalida o cache após `bulk_create`. A recomposição das fixtures transacionais é legítima. `app/ponto/tests/semente_tipos_ausencia.py:8-22`, `app/ponto/migrations/0052_seed_tipoausencia.py:9-37`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:25-55`, `app/ponto/migrations/0063_atestado_aceita_horas.py:19-20`.

As quatro fixtures que alteram os tipos para DESCONTA parcial permitem testar os comportamentos antigos, mas retiram desses cenários a regressão do cadastro original. Essa lacuna integra o **BLOQUEIA 1**. `app/ponto/tests/test_ausencia_doc_na_tela.py:22`, `app/ponto/tests/test_ausencia_tipo_rejulga.py:24`, `app/ponto/tests/test_lost_update_ausencia_c12.py:19`, `app/ponto/tests/test_lost_update_ausencia_c13.py:19`.

Não identifiquei afrouxamento das asserções antigas no diff fornecido. Os ajustes de versão, insumos da impressão e chamadas sem `checar_parcial` preservam as verificações anteriores. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:176-177`, `app/ponto/tests/test_x1_folga_sem_adesao.py:135-151`, x_1, x_2.

### Observador da corrida

**A prova permanece válida por leitura.** A limpeza da fotografia precede cada consulta. O teste exige simultaneamente o PID bloqueador, a tabela do cadastro e o modo de trava esperado, além de conferir o resultado persistido após o commit. `app/ponto/tests/test_abono_a4_portas.py:423-452`.

**FILA 3 — Certificação incompleta dos motivos das mortes.**

O placar contém nomes dos testes falhos, sem tracebacks ou SQLSTATE. M14 apresenta falhas compatíveis com ausência da semente, mas nenhuma dos quatro testes de `_corrida`. A morte específica do mutante que retira `pg_stat_clear_snapshot()` está [nao verificado]. M3 também não consta do placar. `x_6_placar.txt:1-16`, `app/ponto/tests/test_abono_a4_portas.py:423-465`.

A deficiência está na evidência apresentada para certificação da obra. A MAIN não possuía essas provas de concorrência. x_1, x_2.

## 19/12 15:10 · sessao 1440795d8f93 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/services/justificativa.py:189

**Construção entregue nos quatro arquivos autorizados.** Sintaxe conferida e `git diff --check` aprovado. RED, suíte e eficácia dos mutantes [nao verificado]. [nao verificado]

### Cura

- Cada retratação bem-sucedida soma uma unidade ao retorno inteiro. O laço alcança as cobranças elegíveis de qualquer origem. `app/ponto/services/justificativa.py:224`
- A materialização soma esse resultado à cascata e utiliza o total na auditoria, descrição e mensagem. `app/ponto/services/justificativa.py:754`
- Dublê do Resolver adequado ao contrato inteiro. `app/ponto/tests/test_resolver_f1a.py:80`

### RED-CERTO

| Caso | RED esperado no HEAD | Testemunha |
|---|---|---|
| R1 | Auditoria informa 1 em vez de 2 | `app/ponto/tests/test_materializar_saida_caracterizacao.py:314` |
| R2 | Retorno booleano viola o contrato inteiro | `app/ponto/tests/test_materializar_saida_caracterizacao.py:326` |
| R3 | Retorno booleano, com retenção preservada | `app/ponto/tests/test_materializar_saida_caracterizacao.py:363` |
| R4 | Retorno booleano, mesmo quando a soma da cascata é correta | `app/ponto/tests/test_materializar_saida_caracterizacao.py:382` |
| R5 | Mensagem do Resolver anuncia 1 | `app/ponto/tests/test_materializar_saida_caracterizacao.py:416` |
| R6 | Nova cobrança permanece viva | `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:27` |
| R7 | Cobrança ligada à origem de outro módulo permanece viva | `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:78` |

Todos os REDs acima dependem de execução pelo Code [nao verificado].

R1 usa relógio congelado às 12h, entrada às 8h, saída às 10h e escala vigente. O observador registra os estados à entrada do fecho e executa a função real. `app/ponto/tests/test_materializar_saida_caracterizacao.py:174`, `app/ponto/tests/test_materializar_saida_caracterizacao.py:249`. Montagem integral [nao verificado].

**D6:** o teste R6 inclui o envelope posterior ligado à J de origem histórica encerrada e exige que permaneça vivo, sem retratação. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:27`

### Mutantes

Os oito diffs foram conferidos individualmente com `git apply --check` sobre a cura.

**M1 — Reduzir o retorno a booleano.** R1 e R2 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -207,7 +207,7 @@
     elegiveis vivas. Chamado RETIDO (`retencao_da_retratacao`) soma zero com 1 linha de trilha da retencao enquanto
     ela nao muda (`retratacao_retida_irma_orfa` / `retratacao_retida_justificativa_alheia`), sem escrita de estado."""
     if j.status != 'aprovada' or not j.chamado_origem_id:
-        return 0
+        return False
     from chamados.catalogo.motor import VIVOS
     from chamados.models import ChamadoColaborador
     from chamados.reconciliador import retratar
@@ -217,7 +217,7 @@
     PerguntaDisputa.trava_na_ordem(j.colaborador_id, chamados=(j.chamado_origem_id,), abertas_do_colaborador=True)
     ch = ChamadoColaborador.objects.filter(pk=j.chamado_origem_id).first()
     if ch is None:
-        return 0
+        return False
     # a retencao (irma respondida, justificativa ALHEIA pendente no ato de aprovar) e da unidade: `retencao_da_retratacao`
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
@@ -229,7 +229,7 @@
         if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
             if retratar(cobranca, conteudo=conteudo):
                 n_fechados += 1
-    return n_fechados
+    return bool(n_fechados)
 
 
 def _cascata_do_turno(colaborador_id, data_turno):
```

**M2 — Somar somente uma unidade no consumidor.** R1 e R5 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -751,7 +751,8 @@
                 n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
-        n_fechados += encerrar_chamado_de_origem(j)
+        if encerrar_chamado_de_origem(j):
+            n_fechados += 1
 
         # Auditoria
         from core.auditoria import registrar_log
```

**M3 — Contabilizar tentativas, inclusive recusadas.** R3 e R7 com retenção devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -222,13 +222,14 @@
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
     n_fechados = 0
-    if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
+    if ch.status_local in VIVOS:
+        retratar(ch, conteudo=conteudo)
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
     for dia, cobranca in _cobrancas_com_dia(j.colaborador):
         if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
-            if retratar(cobranca, conteudo=conteudo):
-                n_fechados += 1
+            retratar(cobranca, conteudo=conteudo)
+            n_fechados += 1
     return n_fechados
 
 
```

**M4 — Retornar antecipadamente diante de envelope terminal.** R2 com cobrança viva deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -216,7 +216,7 @@
     # -- o `retratar`/`encerrar` -> `reconciliar` adquiria a Disputa DEPOIS do Chamado.
     PerguntaDisputa.trava_na_ordem(j.colaborador_id, chamados=(j.chamado_origem_id,), abertas_do_colaborador=True)
     ch = ChamadoColaborador.objects.filter(pk=j.chamado_origem_id).first()
-    if ch is None:
+    if ch is None or (ch.modulo_origem == 'justificativa_colab' and ch.status_local not in VIVOS):
         return 0
     # a retencao (irma respondida, justificativa ALHEIA pendente no ato de aprovar) e da unidade: `retencao_da_retratacao`
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
```

**M5 — Duplicar a contribuição da cobrança encerrada pela cascata.** R4 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -749,6 +749,8 @@
                                                f'Motivo: {motivo}'),
                                      tipo='turno_fechado_retroativo', autor_user=request.user):
                 n_fechados += 1
+                if ch.justificativa_relacionada_id == j.pk:
+                    n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
         n_fechados += encerrar_chamado_de_origem(j)
```

**M6 — Descartar o acumulado da cascata.** R4 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -751,7 +751,7 @@
                 n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
-        n_fechados += encerrar_chamado_de_origem(j)
+        n_fechados = encerrar_chamado_de_origem(j)
 
         # Auditoria
         from core.auditoria import registrar_log
```

**M7 — Restaurar a restrição do laço ao envelope.** R6 e R7 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -225,10 +225,11 @@
     if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
-    for dia, cobranca in _cobrancas_com_dia(j.colaborador):
-        if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
-            if retratar(cobranca, conteudo=conteudo):
-                n_fechados += 1
+    if ch.modulo_origem == 'justificativa_colab':
+        for dia, cobranca in _cobrancas_com_dia(j.colaborador):
+            if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
+                if retratar(cobranca, conteudo=conteudo):
+                    n_fechados += 1
     return n_fechados
 
 
```

**M8 — Excluir a origem viva de outro módulo da retratação.** R7 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -209,6 +209,7 @@
     if j.status != 'aprovada' or not j.chamado_origem_id:
         return 0
     from chamados.catalogo.motor import VIVOS
+    from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
     from chamados.models import ChamadoColaborador
     from chamados.reconciliador import retratar
     from chamados.models import PerguntaDisputa   # FIO-E1-CLASSE-NA-CATRACA (2): a trava e da `trava_na_ordem`
@@ -222,7 +223,9 @@
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
     n_fechados = 0
-    if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
+    if (ch.status_local in VIVOS
+            and (ch.modulo_origem == 'justificativa_colab' or ch.modulo_origem in COBRANCAS_DO_TURNO)
+            and retratar(ch, conteudo=conteudo)):
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
     for dia, cobranca in _cobrancas_com_dia(j.colaborador):
```

**Certificação pelo Code e pelo verificador opus pendente [nao verificado].** Nenhuma suíte com banco executada. [nao verificado]

## 19/12 15:06 · sessao d15a8edb5f85 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: fechar os leitores históricos e a compatibilidade do cadastro | onde: app/ponto/services/dia_decidido.py:527

## 1. Cumprimento do contrato x_3

| Item | Veredito | Evidência |
|---|---|---|
| Cadastro validado sob trava exclusiva | Cumprido | `app/ponto/services/ausencia.py:2008-2036` |
| Admissão e edição sob trava compartilhada | Cumprido | `app/ponto/services/ausencia.py:91-103,501-508,563,791-805` |
| Fotografia fresca após selecionar cobertura | Cumprido para efeito, rótulo e parcialidade | `app/escala/utils.py:1307-1317` |
| Leitura fresca sem fallback | Cumprido | `app/ponto/catalogo/ausencias.py:240-278` |
| Transporte pela ata e impressão v6 | Cumprido nos dois ramos | `app/ponto/services/cartorio.py:1484-1497,1627-1657` |
| Derivação única dos três mapas | Cumprido | `app/ponto/services/dia_pago.py:399-434` |
| Materialização mensal e diária | Cumprido | `app/ponto/services/fechamento.py:1320-1347,1461-1462,1521-1522` |
| Prontidão e causa afastado | Cumprido no cálculo principal | `app/folha/export.py:1244-1283`, `app/folha/causas.py:28-37,80-88,162-164` |
| Prova positiva do zero | Cumprido no caminho de leitura da lavratura diária | `app/ponto/services/dia_pago.py:437-488` |
| R1–R7 | Casos presentes na cópia e controle fornecido verde | `app/ponto/tests/test_abono_le_catalogo.py:125-383`, `app/ponto/tests/test_abono_a4_portas.py:102-347,454-592`, `x_6_placar.txt:1` |
| Catraca 24/1 | Execução individual [nao verificado] | `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146` |
| Condição de acervo para liberação | Pendente | [nao verificado] |

O placar fornecido registra 274 testes verdes, RED da obra e RED da trava exclusiva. Registra também 13 mutantes vermelhos. M3, o mutante específico da limpeza de `pg_stat_activity` e a inteira permanecem sem comprovação individual. `x_6_placar.txt:1-16`. [nao verificado]

### BLOQUEIA 1 — Semente incompatível com a admissão

Uma instalação nova recebe `atraso` e `saida_antecipada` como SUPRIME parcial. Qualquer lançamento desses tipos, inclusive de zero minutos, encontra a recusa da nova guarda. Os ajustes locais dos testes permitem que suas fixtures passem, enquanto a semente histórica conserva a combinação incompatível. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`, `app/ponto/services/ausencia.py:79-89`, `app/ponto/tests/semente_tipos_ausencia.py:9-20`.

**Contraexemplo:** lançamento pelo DP de saída antecipada de 60 minutos em instalação recém-semeada. A nova porta recusa. A MAIN admitia o lançamento pela flag parcial, conforme x_1 e `app/ponto/services/ausencia.py:563`.

A necessidade de compatibilização independe da medida financeira reservada à sombra. Situação atual dos dois tipos em produção [nao verificado].

### BLOQUEIA 2 — Condição obrigatória de acervo sem prova

Uma ausência aprovada cujo tipo desapareceu do cadastro ativo recebe `ausencia_efeito=None`. A ata conserva a chave e o derivador mantém o previsto, com abono zero. Assim, um plantão de 660 minutos anteriormente abonado integralmente pode passar a 660 previstos e zero abonados. `app/escala/utils.py:1315-1317,1338`, `app/ponto/services/cartorio.py:814-815`, `app/ponto/services/dia_pago.py:420-430`.

A MAIN abonava o dia classificado como ausência, conforme x_1. O contraexemplo decorre da leitura estática. Sua existência no acervo alcançado pela v6 permanece [nao verificado].

O contrato condiciona a liberação à sonda desse universo. O material recebido ainda não comprova essa condição.

### FILA 1 — Resíduo sem efeito

`prontidao` conserva o argumento `rows` sem leitura no corpo. A lista de fechamento continua carregando `_esc_rows` para fornecê-lo, embora a resposta venha da fotografia ou da grade. `app/folha/export.py:1201-1283`, `app/ponto/services/fechamento_lista.py:66-69,97`.

**Contraexemplo:** alterar o conteúdo fornecido em `rows` conserva a resposta da função. A MAIN já apresentava esse resíduo, conforme x_1.

O parâmetro `checar_parcial` saiu da assinatura e dos chamadores encontrados. Os mecanismos de recusa tardia nominados em x_3 estão ausentes no diff final. `app/ponto/services/ausencia.py:388-392,1636-1639`, `app/ponto/services/cartorio.py:1280,1484-1505`.

Outro órfão específico da a7 [nao verificado].

## 5. Quem escreve e quem lê

| Campo ou fato | Escritor | Leitor |
|---|---|---|
| Efeito candidato | `escala/utils.py:1310-1338` | `ponto/services/cartorio.py:814-815` |
| Efeito lavrado | `ponto/portas/celula.py:1698,1725` | `escala/services/leitor_celula.py:566-567` |
| Impressão v6 | `ponto/services/cartorio.py:592-593` | `ponto/portas/celula.py:1829-1835` |
| Mapas de abono, previsto e realizado | `ponto/services/dia_pago.py:399-434` | `ponto/services/fechamento.py:1320-1324`, `folha/export.py:1271`, `folha/porta_export.py:145`, `ponto/services/dia_pago.py:548` |
| Mensal, dias previstos e incertos | `ponto/services/fechamento.py:1343-1347,1425-1433` | `folha/export.py:1225-1256`, `relatorios/cartao_pela_celula.py:110-114` |
| DiaPago, três minutos | `ponto/services/dia_pago.py:319-323,393-395,565-567` | `ponto/services/dia_pago.py:634,849`, `relatorios/cartao_pela_celula.py:137-144,338-340` |
| Causa afastado | `folha/causas.py:28-37,80-88,162-164`, materializada em `ponto/services/fechamento.py:1340` | `folha/export.py:1244`, `ponto/services/fechamento_lista.py:134`, `folha/retrato_folha.py:296`, `templates/ponto/_fech_linha.html:6,37` |
| Prova do zero | `ponto/services/dia_pago.py:437-488` | `relatorios/cartao_pela_celula.py:160-165,194-204` |

### BLOQUEIA 3 — Leitores históricos ficaram fora da mão única

O sítio principal é `veredito_do_tipo`, que continua consultando o efeito vigente. Espelho e calendário passam a ausência atual para esse julgador. `app/ponto/services/dia_decidido.py:398-399,485,527-540`, `app/ponto/services/espelho.py:329-334`, `app/colaboradores/services/calendario.py:836`.

**Contraexemplo:** dia lavrado ABONA com previsto/abono de 660/660. O DP altera validamente o tipo para DESCONTA. Antes da relavra, o leitor dos mapas conserva ABONA, mas a palavra do espelho passa a DESCONTADO. A edição do catálogo e o leitor histórico pertencem a caminhos de produção demonstrados. `app/ponto/views_tipos_ausencia.py:80-94`, `app/ponto/services/dia_pago.py:420-430`, `app/ponto/services/dia_decidido.py:527-533`.

O mesmo problema alcança a identificação das faltas decididas no cartão, que consulta `descontam_vigentes()` para datas passadas. `app/folha/export.py:169-181`, `app/relatorios/cartao_pela_celula.py:415-417`.

A MAIN já consultava o catálogo nesses leitores. A obra introduz a testemunha histórica necessária e deixa esses consumidores fora dela. Reprodução dinâmica [nao verificado].

### FILA 2 — Seleção da cobertura ainda depende do cache para ranges abertos

A fotografia fresca ocorre depois de expandir os ranges. A expansão consulta `TIPOS_EM_ABERTO`, alimentado pelo catálogo cacheado. `app/ponto/turnos.py:2894-2918`, `app/ponto/models.py:694`, `app/ponto/catalogo/ausencias.py:435-439,469`.

**Contraexemplo:** processo com cache anterior desconhece um tipo recém-cadastrado como indeterminado. Uma ausência desse tipo iniciada antes do recorte pode ficar fora da seleção, impedindo que chegue à fotografia fresca.

A MAIN já apresentava essa dependência. Ocorrência efetiva [nao verificado].

### FILA 3 — Tooltip coletivo ainda confunde afastamento com falta de vigência

A linha individual exibe corretamente afastado. O filtro coletivo de competências cegas conserva o tooltip de ausência de vigência e inclui os afastados na mesma faixa. `app/templates/ponto/_fech_linha.html:6-7`, `app/templates/ponto/fechamento.html:200`, `app/ponto/services/fechamento_lista.py:125`.

**Contraexemplo:** colaborador com escala válida e jornada integralmente suprimida entra na faixa cujo tooltip informa ausência de vigência. A MAIN já usava essa faixa, mas ainda não possuía a causa afastado.

## 6. Ata antiga, competência exportada e horizonte

- **Ata antiga:** a ausência da chave conserva o abono histórico pelo saldo entre previsto e realizado limitado. `app/ponto/services/dia_pago.py:420-430`.
- **Antes do horizonte:** v6 começa na competência 11/2026. A versão aplicável é determinada pela janela da empresa. O efeito fica fora da ata e da impressão anteriores à v6. `app/ponto/services/cartorio.py:162-165,288-307,592-593,1484-1496,1627-1630`.
- **Dentro do horizonte:** haverá relavra mesmo sem alteração de ausência, pela mudança da versão na impressão. Essa transição é intencional e possui caso de cobrança encerrada. `app/ponto/services/cartorio.py:533-534,1665-1682`, `app/ponto/tests/test_abono_a4_portas.py:184-212`.
- **Persistência:** a ata e a impressão passam pelas portas existentes. A lavra da célula acorda o recálculo mensal, que materializa os mapas no DiaPago. `app/ponto/portas/celula.py:1557-1577,1725,1829-1835`.
- **Setembro guardado:** o fechamento e o retrato consultam a guarda existente. O teste compara integralmente os registros antes e depois. `app/ponto/services/fechamento.py:773-789`, `app/ponto/services/dia_pago.py:535-544`, `app/ponto/tests/test_abono_a4_portas.py:124-141`.
- **Exportada fora da guarda:** pode relavrar pela L-113. A proteção da ata com batida sem par permanece no ramo normal. Isso corresponde ao contrato de preservar aquela ata e permitir a lavra do outro dia. `app/docs/LEIS.md:160-161`, `app/ponto/services/cartorio.py:1673-1678`, `app/ponto/tests/test_abono_a4_portas.py:214-243`.

Nos caminhos examinados, não identifiquei escrita nova fora das portas canônicas. A ausência de movimento indevido em toda a frota permanece [nao verificado].

**Veredito:** a trava a8e, a semente de testes a8f e o observador a8g estão implementados. Os três bloqueios acima permanecem. O impacto financeiro reservado à sombra não integra a contagem. `app/ponto/services/ausencia.py:91-103`, `app/ponto/tests/semente_tipos_ausencia.py:8-22`, `app/ponto/tests/test_abono_a4_portas.py:423-433`.

Laudo entregue em texto, conforme a restrição de somente leitura.

## 19/12 15:00 · sessao 212aeb3c866a · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir ordem das travas na remarcacao de ferias | onde: app/ferias/services.py:742

## 2. TRAVA

### B1 — BLOQUEIA: remarcação de férias × lançamento de ausência

**Regressão contra a MAIN.** A remarcação pode adquirir a trava do fechamento antes da trava da entrega. A nova admissão de férias completa o ciclo. `app/ferias/services.py:723-746`, `app/ponto/services/ausencia.py:499-503,1698-1711`.

Contraexemplo concreto, com férias futuras e fechamento da competência aberta já carimbado:

| Transação A — remarcar férias | Transação B — lançar ausência aprovada |
|---|---|
| Trava agendamento e período aquisitivo. | |
| Apaga as ausências da janela anterior e invalida o fechamento, adquirindo sua trava. | |
| | Trava entrega, colaborador e tipo. |
| | Tenta invalidar o mesmo fechamento, esperando A. |
| Espelha os novos dias de férias e tenta adquirir a entrega, esperando B. | |

`app/ferias/services.py:646-649,742-746`, `app/ponto/services/ausencia.py:1708-1711,1636,499-503,770`, `app/ponto/services/fechamento.py:2063-2069`.

Na MAIN, a criação derivada de férias dispensava a aquisição explícita dos donos. Para dias futuros, o cartório também retorna antes de adquirir essas travas. O ciclo descrito nasce com a alteração da obra. `x_1`, diff de `criar_ausencia`; `app/ponto/services/cartorio.py:2438-2439`.

A reprodução concorrente pelas duas portas reais está [nao verificado].

### Ordem efetiva das portas

| Porta | Ordem encontrada |
|---|---|
| Lançamento DP, PWA, API e copiloto | Entrega, dono, ausência existente quando selecionada, tipo SHARE, escrita, célula, invalidação do fechamento. `app/ponto/services/ausencia.py:115-125,499-503,541-563,730-770` |
| Edição | Entrega, dono, ausência, tipo SHARE, escrita e projeção. `app/ponto/services/ausencia.py:128-140,791-844` |
| Aprovação e rejeição comuns | Entrega, dono, ausência, escrita de estado e projeção. Sem admissão do tipo. `app/ponto/services/ausencia.py:1256-1348` |
| Materialização de disputa | Dono e atendimento previamente travados, ausência e tipo SHARE. A aquisição tardia da entrega é evitada pela porta de ausência. `app/chamados/services/materializacao.py:2347-2354,2472-2491`, `app/ponto/services/ausencia.py:115-125` |
| Resolver dia | Dono, admissão da ausência, fechamento do fio. `app/ponto/services/veredito_celula.py:365-367,505-527` |
| Espelho de férias | Agendamento/período anteriormente travados, seguido da admissão de cada novo dia. `app/ferias/services.py:574-597`, `app/ferias/models.py:444-449`, `app/ponto/services/ausencia.py:1636-1643` |
| Abandono | Todas as entregas candidatas em ordem crescente, depois colaboradores em PK crescente, ausência e tipo SHARE. `app/ponto/management/commands/marcar_abandono_provisorio.py:22,39-44,73-112` |
| Cadastro | Tipo UPDATE, leitura simples das referências, gravação do tipo. `app/ponto/services/ausencia.py:2008-2036` |

**Conversão de SHARE para UPDATE:** nenhum produtor operacional encontrado. Os chamadores de `gravar_tipo_ausencia` são as duas alternativas do POST de cadastro. A consulta de referências e o signal do cadastro não adquirem donos, ausências, células ou fechamentos. `app/ponto/views_tipos_ausencia.py:84,92`, `app/ponto/services/ausencia.py:2023-2035`, `app/ponto/models.py:1281-1284`.

O placar informado confirma os controles da trava compartilhada. Entretanto, os três testes adicionais de concorrência usam `_lancar` com `cartorio.calado()`. A corrida com o caminho completo de julgamento e fechamento permanece [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:473-475,513,539,560`, `x_6_placar.txt:1-2,12-14`.

### F1 — FILA: cancelamento de férias × cartório

O cancelamento pode apagar uma ausência e adquirir a trava da célula pelo `SET_NULL`. O signal de exclusão posteriormente tenta adquirir a entrega. O cartório concorrente pode possuir a entrega e esperar a mesma célula. `app/ponto/services/ausencia.py:1621`, `app/escala/models.py:1956-1958`, `app/ponto/signals.py:187-188`, `app/ponto/services/cartorio.py:1093-1100`, `app/ponto/portas/celula.py:1557-1564`.

**MAIN:** já possui essa ordem. Reprodução efetiva [nao verificado].

### F2 — FILA: regularização de retorno × aprovação de justificativa

A regularização pode atualizar uma justificativa existente antes de adquirir o dono. A aprovação do DP adquire o dono antes de travar a justificativa. Cada transação pode esperar a linha mantida pela outra. O próprio código registra essa possibilidade. `app/ponto/services/regularizacao.py:87-116`, `app/ponto/services/justificativa.py:118-169`.

**MAIN:** mesma ordem. Reprodução efetiva [nao verificado].

## 3. Fronteiras transacionais

**Nenhum chamador estático encontrado chega à admissão em autocommit.**

- `criar_ausencia` abre seu próprio `atomic`, inclusive no espelho de férias. `app/ponto/services/ausencia.py:499-509,563`.
- `editar_ausencia_registro` possui `@transaction.atomic`. `app/ponto/services/ausencia.py:791-805`.
- Abandono possui transação externa abrangendo o comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:22-23,104`.
- Regularização possui transação externa. `app/ponto/services/regularizacao.py:87,116`.
- O comando de rederivação abre uma transação por registro antes de editar. `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136-172`.

Ocorrência de `TransactionManagementError` em produção [nao verificado].

## 4. Leitura após a espera

**Sim, para os campos da validação da admissão.** A consulta bloqueante seleciona a linha pelo código e valida `ativo`, `efeito` e `parcial`. O `SELECT *` contém todos os campos concretos do modelo, incluindo a chave primária. `app/ponto/services/ausencia.py:75-103`, `app/ponto/models.py:567-614`.

Os quatro controles de corrida verificam a espera e o resultado da inativação nos dois sentidos, tanto na criação quanto na edição. `app/ponto/tests/test_abono_a4_portas.py:423-464`. O isolamento efetivo do banco de produção está [nao verificado].

### F3 — FILA: restante do lançamento pode consumir cadastro antigo

A linha recém-lida é descartada após a validação. A derivação do fim ocorre antes da admissão na criação, e o estado inicial continua consultando o catálogo com TTL de 60 segundos. `app/ponto/services/ausencia.py:103,462,645,1106-1124`, `app/ponto/catalogo/ausencias.py:260-287,428-433`.

Contraexemplo: outro processo altera `exige_documento` de falso para verdadeiro. Após esperar, o lançamento admite o tipo ativo, mas pode registrar pedido sem documento como `aguardando_decisao`, usando a fotografia anterior.

**MAIN:** já consumia esse cache. A fotografia fresca integral foi contratada para a grade, conforme `x_3`, seção 1. Ocorrência em produção [nao verificado].

**Conclusão:** a troca para `FOR SHARE` resolve a concorrência entre admissões demonstrada no placar. A aquisição tardia da entrega na remarcação de férias permanece como regressão bloqueante, deduzida pela ordem das travas no código. `app/ponto/services/ausencia.py:97-103,499-503`, `app/ferias/services.py:742-746`.

## 19/12 14:58 · sessao d2d61a36d9f0 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferencia e abrir a fatia da contagem e do alcance | onde: app/ponto/services/justificativa.py:222-229

## DIVERGENCIA

**Nenhuma divergência remanescente após aplicar x_6.** A correção é fiel à lei escrita e ao comportamento atual do encerramento direto da origem. (`app/docs/BACKLOG.md:1235`; `app/docs/RELATO-ARQUIVO.md:49131`; `app/ponto/services/justificativa.py:222`).

## NOTA

### 1. Conferência dos fundamentos do aval

| Afirmação | Conferência |
|---|---|
| Aval anterior das 13:50 | Confere com o identificador registrado em `logs/sessao/disjuntor.log:20809`. |
| Reprovação anterior | Confere com `x_2_conferencia_do_v1.md:1`. |
| Rearme às 13:55 | Confere, precisamente às 13:55:04. `logs/sessao/disjuntor.log:20813`. |
| Pouso `e3b107e69` às 14:12 | Confere com `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:2`. |
| Inteira verde | 20.944 testes, rc=0, commit `3224681004ab93a37febd31ca337c57fca838702`. `logs/APP-MENSAGENS-MSG-0/inteira_c22/r.rc:1`; `logs/APP-MENSAGENS-MSG-0/inteira_c22/suite.log:9675-9677`. |
| Opus final aprovado | Zero bloqueios, árvore `0a9fab79beef16ac929359534f32ba719674860f`. `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:1-6`. |
| Fila da contagem e docstring | Confere. `logs/APP-MENSAGENS-MSG-0/verif_c22/r.md:103-111`. |
| `justificativa.py:222` | Confere com a submissão da origem viva à retratação. |
| Lei do escritor único | Confere. `CLAUDE.md:26-28`; `bin/disjuntor.py:155`. |

A identidade criptográfica do HEAD e sua correspondência com a árvore certificada estão [nao verificado], pois a cópia carece de metadados Git. O horário de registro da V2 às 14:30 está [nao verificado].

### 2. DESENHO corrigido frente ao código vivo

**As duas portas de envio já utilizam o mesmo serviço.** App, web por dia e web por entrada delegam a `enviar_justificativa_colaborador`. (`app/api/views.py:1938-1940`; `app/ponto/views.py:1639-1642`; `app/ponto/services/justificativa.py:47`).

| Situação | Hoje | Fatia seguinte |
|---|---|---|
| Cobrança ligada com origem viva do turno | A própria origem é submetida à retratação. Uma cobrança viva diferente provoca recusa no reenvio. | Alcançar também eventuais cobranças elegíveis adicionais já vinculadas à mesma justificativa. |
| Cobrança ligada com origem viva `justificativa_colab` | Origem e cobrança já são submetidas à retratação. | Conservar o comportamento e acertar a contagem. |
| Cobrança ligada com origem encerrada | A origem fica intacta no encerramento direto. A cobrança ligada já é alcançada se a origem histórica for `justificativa_colab`. Nos demais módulos, o laço atual não a alcança. | Estender o alcance aos demais módulos de origem encerrada. |
| Cobrança ligada com origem de outro módulo vivo, diferente do envelope | A própria origem é submetida à retratação, mas o laço não alcança a cobrança ligada. | Submeter também a cobrança ligada à retratação. |

Fontes da matriz (`app/ponto/services/justificativa.py:139-144,163-183,207-229`).

**A própria origem viva de outro módulo já vai à retratação qualquer que seja seu módulo.** O fechamento efetivo depende das guardas existentes. (`app/ponto/services/justificativa.py:222`; `app/chamados/reconciliador.py:591-606`; `app/chamados/models.py:737-747`).

O universo da extensão já possui seus critérios canônicos:

- Módulos `turno_aberto` e `batida_ausente`. (`app/chamados/catalogo/modulos.py:83`).
- Estados `VIVOS`. (`app/chamados/catalogo/motor.py:24`).
- Mesmo colaborador, dia canônico e ponteiro para a mesma justificativa. (`app/ponto/services/justificativa.py:16-26,225-227`).

### 3. Compatibilidade com os avais anteriores

**DECIDIDO PELA LEI**, conforme `CLAUDE.md:196-198,221-225`.

- **JUSTIFICATIVA-ENCERRA-ORIGEM** determina que a aprovação é o fato que encerra a origem pela porta do chamado, dentro do mesmo atomic. (`app/docs/BACKLOG.md:1235`).
- **RESPOSTAS-2910-1230, item 2** confirma expressamente esse desenho. (`app/docs/RELATO-ARQUIVO.md:49131`; `app/docs/PROMPTS.md:1616`).

A divergência da frase original, que preservava indiscriminadamente a origem de outro módulo, está sanada em x_6. A frase corrigida conserva a submissão da origem viva à retratação e respeita ambas as decisões. (`app/ponto/services/justificativa.py:222`).

### 4. A fatia seguinte cabe na mesma obra

**Sim.** O saldo foi classificado como ESTRUTURA, categoria admitida como nova fatia da mesma obra. (`logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:42,54-59`; `CLAUDE.md:168-170`).

O escopo autorizado compreende:

- Ampliar o alcance do laço existente, conservando a unidade `retratar` e suas retenções. (`app/ponto/services/justificativa.py:223-229`; `app/chamados/reconciliador.py:442-468,591-606`).
- Contar cada encerramento efetivo e acertar o consumidor da contagem retroativa. Hoje dois encerramentos podem produzir um único `True`. (`app/ponto/services/justificativa.py:222-229,752-762`).
- Corrigir a docstring sobre origem encerrada. (`app/ponto/services/justificativa.py:204-206`).
- Registrar como saldo o envelope novo com origem histórica encerrada, conforme x_6. O envelope fica fora do conjunto `COBRANCAS_DO_TURNO`. (`app/ponto/services/justificativa.py:106-122,163-179`; `app/chamados/catalogo/modulos.py:83`).

A incidência efetiva dos casos residuais em produção permanece [nao verificado].

A abertura do construtor segue o rito do AVAL-CONFERIDO, incluindo o recibo válido da reconferência. (`CLAUDE.md:223-225`).

## 19/12 14:56 · sessao 2f90c47720c7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar adequação do selo de versão à D7 | onde: app/ponto/tests/test_o219_versao_da_regra.py:79

**PAREI pela D11.** A D7 exige uma versão própria, mas o selo existente exige igualdade literal com as cinco versões atuais.

- Esperado pelo selo: `(1, 2, 3, 4, 5)`. `app/ponto/tests/test_o219_versao_da_regra.py:79`
- Com a D7: `(1, 2, 3, 4, 5, 6)`. A nova entrada altera necessariamente a igualdade. `app/ponto/services/cartorio.py:162`

O arquivo que precisa entrar na lista ARQUIVOS é **`app/ponto/tests/test_o219_versao_da_regra.py`**.

Há também uma incompatibilidade a resolver na D1. O F17 exige chamada a `Regua.minimo_de_intervalo` durante a releitura, justamente a derivação que a valoração publicada pelo juiz deve substituir. `app/ponto/tests/test_intervalo_regressoes_f17.py:173,196`, `app/ponto/calculador/periodo.py:331`.

Parei antes de qualquer edição. Cura, REDs, mutantes e suite [nao verificado]. [nao verificado]

## 19/12 14:55 · sessao 9404a76309b1 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o DESENHO, reconferir o aval e seguir a fatia | onde: app/ponto/services/justificativa.py:222

## DIVERGENCIA — 1 ponto

**A expressão “deixando intacta a origem [...] de outro modulo” contraria o código vivo e o aval anterior.**

- **Código vivo.** A linha 222 chama `retratar` para qualquer origem viva, independentemente do módulo. A restrição da linha 223 governa exclusivamente a busca das cobranças adicionais. (`app/ponto/services/justificativa.py:222-229`).
- **Lei JUSTIFICATIVA-ENCERRA-ORIGEM.** A aprovação é o fato que encerra o chamado de origem pela porta canônica, dentro do mesmo atomic. (`app/docs/BACKLOG.md:1235`).
- **Aval RESPOSTAS-2910-1230, item 2.** A decisão registrada confirma expressamente o encerramento do chamado de origem pela sua porta. (`app/docs/RELATO-ARQUIVO.md:49131`; `app/docs/PROMPTS.md:1616`; `app/ponto/services/justificativa.py:190-200`).

Há inclusive um teste que exige o encerramento do envelope vivo, cujo módulo é `justificativa_colab`, juntamente com a cobrança ligada. (`app/ponto/tests/test_envio_justificativa_unico.py:607-613`).

**DECIDIDO PELA LEI** JUSTIFICATIVA-ENCERRA-ORIGEM e RESPOSTAS-2910-1230 item 2. Preservar a retratação da própria origem viva, sujeita às guardas existentes, independentemente do módulo.

**Correção proposta do DESENHO:**

> As duas portas de envio escrevem pelo mesmo serviço. A aprovação submete a origem viva à retratação e, na fatia seguinte, passa a alcançar também as cobranças vivas do turno, do mesmo colaborador e dia canônico, vinculadas à justificativa, independentemente do módulo ou estado da origem, respeitando as retenções existentes e preservando a origem histórica já encerrada no encerramento direto.

Fundamento da correção em `app/ponto/services/justificativa.py:16-26,189-229` e `app/docs/BACKLOG.md:1235`.

## NOTA

### 1. Conferência dos fundamentos do aval

| Referência | Conferência |
|---|---|
| V1 `LIBERA-B3-APP-MSG0-1912-1350` | Confere com o identificador do rearme. `logs/sessao/disjuntor.log:20813`. |
| V1 vermelho em um ponto | Confere com o laudo fornecido. `x_2_conferencia_do_v1.md:1-5`. |
| Rearme às 13:55 | Confere, registrado às 13:55:04. `logs/sessao/disjuntor.log:20813`. |
| Pouso `e3b107e69`, 14:12 | Confere com o registro do deploy. `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:2`. |
| Commit da c22 `322468100` | Confere com `app/docs/RELATO.md:1563` e `logs/APP-MENSAGENS-MSG-0/inteira_c22/r.rc:1`. |
| Árvore `0a9fab79beef16ac929359534f32ba719674860f` | Confere com a declaração do opus. `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:1-4`. |
| Inteira verde, 20.944 testes | Confere. `logs/APP-MENSAGENS-MSG-0/inteira_c22/r.rc:1`; `logs/APP-MENSAGENS-MSG-0/inteira_c22/suite.log:9675-9677`. |
| Verificador sem bloqueios, uma fila | Confere. `logs/APP-MENSAGENS-MSG-0/verif_c22/r.md:1`. |
| Opus APROVADO, zero bloqueios | Confere. `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:1-6`. |
| `justificativa.py:222` | Referência correta à retratação da origem viva. `app/ponto/services/justificativa.py:222`. |
| Lei escritor único | Existe e é reconhecida pelo B3. `CLAUDE.md:26-28`; `bin/disjuntor.py:155`. |
| PAREI só em lei ou `!` | Confere. `CLAUDE.md:189-203,232`. |

A identidade criptográfica entre o commit da c22, sua árvore e o HEAD completo da cópia permanece [nao verificado]. O registro externo do V2 às 14:30 também permanece [nao verificado], pois os recibos foram coletados às 14:20. [nao verificado]

### 2. DESENHO frente ao código vivo

**Escritor único do envio — já cumprido.**

- App chama `enviar_justificativa_colaborador`. (`app/api/views.py:1936-1940`).
- Web por dia e por entrada chama o mesmo serviço. (`app/ponto/views.py:1589,1618-1642`).
- O serviço grava a justificativa e delega o vínculo à porta `apontar_justificativa`. (`app/ponto/services/justificativa.py:154-183`; `app/chamados/services/vinculos.py:81-90`).

**Encerramento — situação por origem.**

| Situação | Hoje | Fatia seguinte |
|---|---|---|
| Origem viva é a própria cobrança | Tenta retratá-la diretamente. | Preservar. |
| Origem viva é o envelope | Tenta retratar o envelope e as cobranças elegíveis ligadas. | Preservar. |
| Origem viva é outra cobrança de turno | O envio recusa a origem divergente. | Preservar a recusa contratada. |
| Origem encerrada é envelope | Pula a retratação direta, mas examina as cobranças ligadas. | Preservar. |
| Origem encerrada é cobrança ou outro módulo | Pula a origem e também o laço das cobranças ligadas. | Estender o alcance às cobranças elegíveis. |
| Origem viva é de outro módulo, distinto do envelope | Tenta retratar a própria origem, mas não percorre as cobranças ligadas. | Preservar a tentativa sobre a origem e estender o alcance às cobranças elegíveis. |

Fontes da matriz: `app/ponto/services/justificativa.py:139-144,163-183,215-229`.

As cobranças adicionais devem conservar os filtros existentes de colaborador, dia canônico, ponteiro para a mesma justificativa, `VIVOS` e `COBRANCAS_DO_TURNO`, cujo catálogo contém `turno_aberto` e `batida_ausente`. (`app/ponto/services/justificativa.py:16-26,225-227`; `app/chamados/catalogo/modulos.py:83`; `app/chamados/catalogo/motor.py:24`).

A retratação pode ser recusada pelas guardas da premissa, das perguntas, da justificativa alheia e da competência entregue. (`app/chamados/models.py:737-745`; `app/chamados/reconciliador.py:442-468,591-606`).

A preservação da origem encerrada deve ser entendida no encerramento direto. A materialização retroativa possui cascata própria, que pode promover um chamado `resolvido` para `fechado`. (`app/ponto/services/justificativa.py:232-244,737-751`; `app/chamados/models.py:1830-1846`).

### 3. Fatia seguinte — cabe na obra

**DECIDIDO PELA LEI** do escritor único e do saldo de ESTRUTURA. A fatia pode seguir após corrigir o DESENHO. (`CLAUDE.md:26-30,168-170`).

- Estender o laço de cobranças ligadas aos casos residuais autorizados, pela mesma unidade `retratar`.
- Devolver a quantidade efetiva de encerramentos e somá-la ao contador da materialização. Hoje, dois encerramentos podem produzir um único `True` e incrementar apenas uma unidade. (`app/ponto/services/justificativa.py:222-229,752-762`).
- Corrigir a docstring, pois uma origem encerrada pode coexistir com cobranças que ainda serão encerradas. (`app/ponto/services/justificativa.py:190-206,222-229`).
- Preservar as travas, retenções e provas pelas portas reais. (`app/ponto/services/justificativa.py:215,328-329,405`; `app/chamados/models.py:3301-3333`; `CLAUDE.md:22-23,165`).

O opus também registra o caso de um **envelope novo** ligado a uma justificativa cuja origem histórica está encerrada. Uma extensão restrita a `COBRANCAS_DO_TURNO` ainda deixaria esse envelope fora do laço. Deve constar expressamente na delimitação da fatia. (`logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:56-57`; `app/ponto/tests/test_envio_justificativa_unico.py:434-475`).

A medida de 171 pendentes expostas em 57 colaboradores consta dos anexos. A incidência efetiva do defeito de contagem e a quantidade de origens vivas de outros módulos permanecem [nao verificado]. (`logs/APP-MENSAGENS-MSG-0/PROXIMO.md:17`; `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:56-57`).

**Conclusão:** corrigir a única divergência do DESENHO pela lei escrita, reconferir o aval e continuar a obra. A correção dispensa nova pergunta de lei, conforme `CLAUDE.md:196-203,221-225`.

## 19/12 14:53 · sessao d65b0055ab36 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar app/chamados/juizes.py | onde: app/chamados/juizes.py:1545

**PAREI pela D11.** A execução conjunta de D5 e D6 exige alterar um arquivo fora da lista ARQUIVOS.

Mesmo após publicar a testemunha positiva na ata, a pergunta respondida permanece viva:

- O intervalo escalar não possui horário nominal. `app/chamados/juizes.py:2103`
- `fato_do_marco_no_espelho` devolve `None` quando faltam os marcos nominais. `app/chamados/juizes.py:1063`
- A concordância da resposta depende desse fato e da luz correspondente. `app/chamados/juizes.py:1545-1552`
- O reconciliador respeita o julgamento da pergunta viva. `app/chamados/reconciliador.py:849`

O RED E07/S12/E13/S16 continuaria vermelho mesmo com a cura isolada de `lastro.marcos_acesos`.

A autorização necessária abrange os leitores existentes em `app/chamados/juizes.py:1004` e `app/chamados/juizes.py:1513`, preservando a decisão unívoca e a régua de concordância.

**Estado da entrega**

- Cópia intacta, com `git status --short` vazio.
- D1–D11 sem alterações.
- REDs, suíte e mutantes [nao verificado]. [nao verificado]
- Nenhuma execução Django.

## 19/12 14:39 · sessao 0c26b5b12503 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED-CERTO e mutantes | onde: app/folha/tests/test_competencia_ja_paga.py:55

### Entrega

- Cadastro com unicidade da marca ativa e preservação do histórico. `app/folha/models.py:77`
- K10 individual e em lote, composto com K6. `app/folha/services/competencia_paga.py:12`
- Marcação e desfazimento pelo admin, com responsável, motivo, trava da Empresa e trilha. `app/folha/admin.py:49`, `app/folha/services/competencia_paga.py:83`
- Carga histórica até 08/2026, planejamento, aplicação e reversão por lote. `app/folha/management/commands/carregar_competencias_pagas.py:19`
- Migração reversível preservando o cadastro físico. `app/folha/migrations/0014_competenciapagaforadosistema.py:7`
- Entidade registrada no censo, com reconhecimento de escrita direta pelo admin. `app/core/portas.py:512`, `app/core/censo_escritas.py:609`

**LEI-AKITA:** origem=`app/folha/services/competencia_paga.py:25`, testemunha=K6 + marca ativa, RED=`app/folha/tests/test_competencia_ja_paga.py:55`, quem-mais-le=`app/core/portas.py:78`, juízes novos=K10 autorizado em `app/docs/PROMPTS.md:2328`, padrão=juiz único.

### RED-CERTO

| Prova | Teste | [nao verificado]
|---|---|
| Admin, K10 e trilha | `app/folha/tests/test_competencia_ja_paga.py:55` |
| TXT vigente, revogado e marca desfeita | `app/folha/tests/test_competencia_ja_paga.py:99` |
| Lote e custo de consultas | `app/folha/tests/test_competencia_ja_paga.py:123` |
| Janela da Empresa | `app/folha/tests/test_competencia_ja_paga.py:158` |
| Holerite individual | `app/folha/tests/test_competencia_ja_paga.py:165` |
| Unicidade e idempotência | `app/folha/tests/test_competencia_ja_paga.py:177` |
| Motivo e responsável | `app/folha/tests/test_competencia_ja_paga.py:195` |
| Trava, trilha e rollback | `app/folha/tests/test_competencia_ja_paga.py:212`, `:244` |
| Carga, reversão e setembro integral | `app/folha/tests/test_competencia_ja_paga.py:257`, `:338` |
| Migração 0014 | `app/folha/tests/test_competencia_ja_paga.py:375` |
| Escrita direta pelo admin e carga | `app/folha/tests/test_chokepoint_folha_gate.py:89`, `:99`, `:122` |

A tentativa de duplicata física exige escrita direta na fixture porque `marcar` devolve a marca ativa existente. `app/folha/services/competencia_paga.py:93`, `app/folha/tests/test_competencia_ja_paga.py:177`

Conferência estática realizada nos nove arquivos. O censo identificou os dois sítios de escrita da entidade no serviço. `app/folha/services/competencia_paga.py:96`, `:122`

**Suite, motivo do RED em execução, morte dos mutantes e preservação física na migração** [nao verificado]. Certificação reservada ao Code e ao opus verificador. [nao verificado]

### Mutantes

Blocos independentes, com aplicabilidade conferida na cópia. As mortes indicadas são esperadas [nao verificado].

**M1 — Ignorar marca externa.** RED em `app/folha/tests/test_competencia_ja_paga.py:55`, `:99`, `:123`, `:165`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -47,6 +47,4 @@
         if competencia_entregue(*tripla, exportacoes=exportacoes[tripla]):
             fonte = 'exportacao'
-        elif tripla in marcas:
-            fonte = 'paga_fora_do_sistema'
         resultado[tripla] = fonte if fontes else fonte is not None
     return resultado
```

**M2 — Aceitar TXT revogado.** RED em `app/folha/tests/test_competencia_ja_paga.py:99`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -45,5 +45,5 @@
     for tripla in chaves:
         fonte = None
-        if competencia_entregue(*tripla, exportacoes=exportacoes[tripla]):
+        if exportacoes[tripla]:
             fonte = 'exportacao'
         elif tripla in marcas:
```

**M3 — Aceitar marca desfeita.** RED em `app/folha/tests/test_competencia_ja_paga.py:99`, `:123`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -33,5 +33,5 @@
         'ano__in': {ano for _, _, ano in chaves},
     }
-    marcas = set(CompetenciaPagaForaDoSistema.objects.filter(**filtro, ativo=True)
+    marcas = set(CompetenciaPagaForaDoSistema.objects.filter(**filtro)
                  .values_list('empresa_id', 'mes', 'ano'))
     exportacoes = defaultdict(list)
```

**M4 — Consultar K6 por tripla sem reaproveitar o lote.** RED em `app/folha/tests/test_competencia_ja_paga.py:123`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -45,5 +45,5 @@
     for tripla in chaves:
         fonte = None
-        if competencia_entregue(*tripla, exportacoes=exportacoes[tripla]):
+        if competencia_entregue(*tripla):
             fonte = 'exportacao'
         elif tripla in marcas:
```

**M5 — Usar mês civil.** RED em `app/folha/tests/test_competencia_ja_paga.py:158`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -20,5 +20,5 @@
 
     _, fim = janela_atual(dia, empresa)
-    return _tripla(empresa, fim.month, fim.year)
+    return _tripla(empresa, dia.month, dia.year)
 
 
```

**M6 — Gravar diretamente pelo admin.** RED em `app/folha/tests/test_chokepoint_folha_gate.py:60`.

```diff
--- a/app/folha/admin.py
+++ b/app/folha/admin.py
@@ -55,2 +55,3 @@
             obj.pk = registro.pk
         obj.refresh_from_db()
+        super().save_model(request, obj, form, change)
```

**M7 — Gravar diretamente pela carga.** RED em `app/folha/tests/test_chokepoint_folha_gate.py:60` e `app/folha/tests/test_competencia_ja_paga.py:257`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -95,5 +95,6 @@
         self.stdout.write(f'Reversão: {arquivo}')
         for empresa_id, mes, ano in triplas:
-            marcar(empresa_id, mes, ano, ator=ator, motivo=MOTIVO, carga_id=carga_id)
+            CompetenciaPagaForaDoSistema.objects.create(empresa_id=empresa_id, mes=mes, ano=ano,
+                                                          marcado_por=ator, motivo_marcacao=MOTIVO, carga_id=carga_id)
 
     def _reverter(self, pasta, arquivo, ator):
@@ -124,3 +125,3 @@
         if ator is not None:
             for pk in registros:
-                desfazer(pk, ator=ator, motivo=f'Reversão da carga histórica ({arquivo.name}).')
+                CompetenciaPagaForaDoSistema.objects.filter(pk=pk).update(ativo=False)
```

**M8 — Cegar o censo para o admin.** RED em `app/folha/tests/test_chokepoint_folha_gate.py:99`, `:122`.

```diff
--- a/app/core/censo_escritas.py
+++ b/app/core/censo_escritas.py
@@ -590,7 +590,6 @@
                 else:
                     self._anotar(no, None, op, '%s.%s()' % (_texto(f.value), op))
-            elif op in ('save', 'save_model'):
-                if not self._escrita_do_admin(no, f, op) and op == 'save':
-                    self._variavel(no, f, op)
+            elif op == 'save':
+                self._variavel(no, f, op)
             # a porta da projecao pode morar ABAIXO do chamador no mesmo models.py (a classe ainda nao foi visitada)
             dono = self._modelo_de(f.value) or (f.value.id if isinstance(f.value, ast.Name)
```

**M9 — Retirar entidade da família.** RED em `app/folha/tests/test_chokepoint_folha_gate.py:68`, `:89`.

```diff
--- a/app/core/portas.py
+++ b/app/core/portas.py
@@ -76,5 +76,4 @@
     'EmpresaIntegracao': 'folha/export', 'CatalogoDominio': 'folha/export',
     'RubricaCatalogo': 'folha/export', 'PerfilApuracao': 'folha/export',
-    'CompetenciaPagaForaDoSistema': 'folha/export',
     # pauta
     'Pauta': 'pauta', 'ContadorPauta': 'pauta',
```

**M10 — Dispensar motivo.** RED em `app/folha/tests/test_competencia_ja_paga.py:195`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -60,6 +60,4 @@
 def _motivo_obrigatorio(motivo):
     motivo = (motivo or '').strip()
-    if not motivo:
-        raise ValueError('Informe o motivo da alteração.')
     return motivo
 
```

**M11 — Dispensar responsável.** RED em `app/folha/tests/test_competencia_ja_paga.py:195`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -87,6 +87,4 @@
     date(ano, mes, 1)
     motivo = _motivo_obrigatorio(motivo)
-    if getattr(ator, 'pk', None) is None:
-        raise ValueError('Informe o responsável pela marcação.')
     travar_entrega(empresa_id)
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
@@ -108,6 +106,4 @@
     """Inativa a marca indicada, preservando atos posteriores da mesma tripla."""
     motivo = _motivo_obrigatorio(motivo)
-    if getattr(ator, 'pk', None) is None:
-        raise ValueError('Informe o responsável pelo desfazimento.')
     empresa_id = CompetenciaPagaForaDoSistema.objects.values_list('empresa_id', flat=True).get(pk=registro_id)
     travar_entrega(empresa_id)
```

**M12 — Dispensar propagação da falha na trilha.** RED em `app/folha/tests/test_competencia_ja_paga.py:244`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -99,5 +99,5 @@
     observ.evento(
         'marcar_competencia_paga', type(registro).__name__, registro.pk, descricao=motivo,
-        antes={**chave, 'ativo': False}, depois=_foto(registro), ator=ator, estrito=True,
+        antes={**chave, 'ativo': False}, depois=_foto(registro), ator=ator, estrito=False,
     )
     return registro
@@ -123,5 +123,5 @@
     observ.evento(
         'desfazer_competencia_paga', type(registro).__name__, registro.pk, descricao=motivo,
-        antes=antes, depois=_foto(registro), ator=ator, estrito=True,
+        antes=antes, depois=_foto(registro), ator=ator, estrito=False,
     )
     return registro
```

**M13 — Retirar trava da Empresa.** RED em `app/folha/tests/test_competencia_ja_paga.py:212`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -89,5 +89,4 @@
     if getattr(ator, 'pk', None) is None:
         raise ValueError('Informe o responsável pela marcação.')
-    travar_entrega(empresa_id)
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
     registro = CompetenciaPagaForaDoSistema.objects.filter(**chave, ativo=True).first()
@@ -111,5 +110,4 @@
         raise ValueError('Informe o responsável pelo desfazimento.')
     empresa_id = CompetenciaPagaForaDoSistema.objects.values_list('empresa_id', flat=True).get(pk=registro_id)
-    travar_entrega(empresa_id)
     registro = CompetenciaPagaForaDoSistema.objects.get(pk=registro_id)
     if not registro.ativo:
```

**M14 — Suprimir idempotência.** RED em `app/folha/tests/test_competencia_ja_paga.py:177`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -92,6 +92,4 @@
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
     registro = CompetenciaPagaForaDoSistema.objects.filter(**chave, ativo=True).first()
-    if registro is not None:
-        return registro
     registro = CompetenciaPagaForaDoSistema.objects.create(
         **chave, marcado_por=ator, motivo_marcacao=motivo, carga_id=carga_id,
@@ -113,6 +111,4 @@
     travar_entrega(empresa_id)
     registro = CompetenciaPagaForaDoSistema.objects.get(pk=registro_id)
-    if not registro.ativo:
-        return registro
     antes = _foto(registro)
     registro.ativo = False
```

**M15 — Permitir duplicata ativa física.** RED em `app/folha/tests/test_competencia_ja_paga.py:177`.

```diff
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -95,5 +95,5 @@
         constraints = [
             models.UniqueConstraint(
-                fields=('empresa', 'mes', 'ano'), condition=models.Q(ativo=True),
+                fields=('empresa', 'mes', 'ano', 'id'), condition=models.Q(ativo=True),
                 name='folha_competencia_paga_ativa_unica',
             ),
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -57,5 +57,5 @@
                 'constraints': [
                     models.UniqueConstraint(
-                        fields=('empresa', 'mes', 'ano'), condition=models.Q(ativo=True),
+                        fields=('empresa', 'mes', 'ano', 'id'), condition=models.Q(ativo=True),
                         name='folha_competencia_paga_ativa_unica',
                     ),
```

**M16 — Incluir setembro na carga histórica.** RED em `app/folha/tests/test_competencia_ja_paga.py:257`, `:338`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -17,5 +17,5 @@
 
 
-LIMITE = date(2026, 9, 1)
+LIMITE = date(2026, 10, 1)
 MOTIVO = 'Carga histórica de pagamento externo (complemento R4-E1PORTA de 16/11).'
 
```

**M17 — Reverter marcas alheias ao lote.** RED em `app/folha/tests/test_competencia_ja_paga.py:257`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -110,5 +110,5 @@
         if any(competencia >= LIMITE for competencia in competencias):
             raise CommandError('A reversão histórica aceita competências anteriores a 09/2026.')
-        ativas = CompetenciaPagaForaDoSistema.objects.filter(carga_id=carga_id, ativo=True)
+        ativas = CompetenciaPagaForaDoSistema.objects.filter(ativo=True)
         if ator is not None:
             empresas = ativas.order_by('empresa_id').values_list('empresa_id', flat=True).distinct()
```

**M18 — Reverter triplas ausentes do manifesto.** RED em `app/folha/tests/test_competencia_ja_paga.py:257`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -118,5 +118,4 @@
             pk for pk, empresa_id, mes, ano in
             ativas.order_by('empresa_id', 'ano', 'mes').values_list('pk', 'empresa_id', 'mes', 'ano')
-            if (empresa_id, mes, ano) in triplas
         ]
         modo = 'APPLY' if ator is not None else 'DRY'
```

**M19 — Permitir carga parcial na falha.** RED em `app/folha/tests/test_competencia_ja_paga.py:338`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -59,5 +59,4 @@
         parser.add_argument('--reverter', metavar='JSON', help='Arquivo da carga em logs/ para planejar a reversão.')
 
-    @transaction.atomic
     def handle(self, *args, desde, apply, ator_id, reverter, **options):
         if bool(desde) == bool(reverter):
```

**M20 — Destruir histórico na volta da migração.** RED em `app/folha/tests/test_competencia_ja_paga.py:375`.

```diff
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -15,5 +15,5 @@
     def database_backwards(self, app_label, schema_editor, from_state, to_state):
         # A volta retira o modelo do estado. Marcas e inativações continuam na tabela.
-        pass
+        super().database_backwards(app_label, schema_editor, from_state, to_state)
 
 
```

**M21 — Recriar tabela preservada na reaplicação.** RED em `app/folha/tests/test_competencia_ja_paga.py:375`.

```diff
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -10,6 +10,5 @@
     def database_forwards(self, app_label, schema_editor, from_state, to_state):
         modelo = to_state.apps.get_model(app_label, self.name)
-        if modelo._meta.db_table not in schema_editor.connection.introspection.table_names():
-            super().database_forwards(app_label, schema_editor, from_state, to_state)
+        super().database_forwards(app_label, schema_editor, from_state, to_state)
 
     def database_backwards(self, app_label, schema_editor, from_state, to_state):
```

**M22 — Permitir exclusão física pelo admin.** RED em `app/folha/tests/test_competencia_ja_paga.py:55`.

```diff
--- a/app/folha/admin.py
+++ b/app/folha/admin.py
@@ -36,5 +36,5 @@
 
     def has_delete_permission(self, request, obj=None):
-        return False
+        return super().has_delete_permission(request, obj)
 
     def render_change_form(self, request, context, add=False, change=False, form_url='', obj=None):
```

**M23 — Suprimir trilha.** RED em `app/folha/tests/test_competencia_ja_paga.py:55`, `:212`, `:244`.

```diff
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -97,8 +97,4 @@
         **chave, marcado_por=ator, motivo_marcacao=motivo, carga_id=carga_id,
     )
-    observ.evento(
-        'marcar_competencia_paga', type(registro).__name__, registro.pk, descricao=motivo,
-        antes={**chave, 'ativo': False}, depois=_foto(registro), ator=ator, estrito=True,
-    )
     return registro
 
@@ -121,7 +117,3 @@
     registro.motivo_desfazimento = motivo
     registro.save(update_fields=['ativo', 'desfeito_por', 'desfeito_em', 'motivo_desfazimento'])
-    observ.evento(
-        'desfazer_competencia_paga', type(registro).__name__, registro.pk, descricao=motivo,
-        antes=antes, depois=_foto(registro), ator=ator, estrito=True,
-    )
     return registro
```

**M24 — Retirar serialização prévia do lote.** RED em `app/folha/tests/test_competencia_ja_paga.py:257`.

```diff
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -84,7 +84,4 @@
             raise CommandError('A primeira competência precisa ser anterior a 09/2026.')
         empresas = list(Empresa.objects.order_by('pk').values_list('pk', flat=True))
-        if apply:
-            for empresa_id in empresas:
-                travar_entrega(empresa_id)
         triplas = _planejar(empresas, inicio)
         self.stdout.write(f'{"APPLY" if apply else "DRY"}: {len(triplas)} marcas de {desde} a 2026-08.')
@@ -111,8 +108,4 @@
             raise CommandError('A reversão histórica aceita competências anteriores a 09/2026.')
         ativas = CompetenciaPagaForaDoSistema.objects.filter(carga_id=carga_id, ativo=True)
-        if ator is not None:
-            empresas = ativas.order_by('empresa_id').values_list('empresa_id', flat=True).distinct()
-            for empresa_id in list(empresas):
-                travar_entrega(empresa_id)
         registros = [
             pk for pk, empresa_id, mes, ano in
```

O pouso continua condicionado à migração integral dos consumidores determinada pelo corte. `app/docs/PROMPTS.md:2328`

## 19/12 14:37 · sessao 972d75219635 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code ajustar lista do relógio e certificar RED-CERTO no PostgreSQL | onde: app/core/tests/testes_sem_relogio.txt:342

### Entrega

- Matrículas explícitas na fixture. `app/ponto/tests/test_contract_competencia_lavrada.py:39`
- Sem motivo, o teste exige retorno zero, célula, eventos e auditoria preservados. `app/ponto/tests/test_contract_competencia_lavrada.py:145`
- Com motivo, exige retorno um, DNA regenerado, DNA anterior preservado e motivo integral na auditoria. `app/ponto/tests/test_contract_competencia_lavrada.py:169`

**Bloqueio de escopo.** O congelamento do relógio faz o detector retornar zero, mas o arquivo permanece na lista de exceções. O selo exige retirar essa entrada. A retirada depende de autorização para alterar o segundo arquivo. `app/core/tests/test_selo_teste_sem_relogio.py:72` · `app/core/tests/testes_sem_relogio.txt:342`

Sintaxe, `git diff --check` e aplicabilidade dos três mutantes conferidas. PostgreSQL, RED e morte dos mutantes [nao verificado].

### Mutantes

Aplicar individualmente a partir da raiz.

**M01 — retirar o veto.** RED esperado na asserção de retorno zero. `app/ponto/tests/test_contract_competencia_lavrada.py:164` [nao verificado].

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -245,7 +245,7 @@
     # String vazia (o default) mantem tudo como estava. O motivo vai para a
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra:
+    if True:
         _exp = []
     else:
         _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
```

**M02 — forçar veto apesar do motivo.** RED esperado na asserção de retorno um. `app/ponto/tests/test_contract_competencia_lavrada.py:184` [nao verificado].

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -245,7 +245,7 @@
     # String vazia (o default) mantem tudo como estava. O motivo vai para a
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra:
+    if False:
         _exp = []
     else:
         _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
```

**M03 — retirar o motivo da trilha.** RED esperado na asserção do motivo integral. `app/ponto/tests/test_contract_competencia_lavrada.py:193` [nao verificado].

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -446,7 +446,7 @@
                         desde, ate, rotulo, motivo or 'porta', n,
                         '; %d dia(s) NAO regenerados: competencia LAVRADA por %s'
                         % (_barr, _fonte_barr) if _barr else '',
-                        '; GUARDA DE COMPETENCIA LAVRADA ABERTA POR ATO: %s' % apesar_da_lavra
+                        '; GUARDA DE COMPETENCIA LAVRADA ABERTA POR ATO'
                         if apesar_da_lavra else '')),
                     valor_depois={'desde': desde.isoformat(), 'ate': ate.isoformat(), 'alteradas': n,
                                   # ate 26/09 esta chave se chamava `barrados_exportado`, e o
@@ -454,7 +454,7 @@
                                   'barrados_dias': _barr,
                                   'barrados_lavra': _fonte_barr if _barr else None,
-                                  'apesar_da_lavra': apesar_da_lavra or None,
+                                  'apesar_da_lavra': None,
                                   'cobrancas_orfas_marcadas': _marcadas})
             except Exception:  # trilha nao pode derrubar a correcao; loud no log
                 import logging; logging.getLogger('ponto').exception('regenerar_celulas_vinculo: trilha falhou ec=%s', ec.pk)
```

LEI-AKITA: origem=app/ponto/portas/celula.py:248, testemunha=CelulaDia e LogAuditoria, RED=veto/regeneração/trilha [nao verificado], quem-mais-le=contrato da lavra, juizes novos=0, padrao=fitness function.

## 19/12 14:29 · sessao fc4488bd591b · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_aviso_abono_portas_f2.py:115.

## Entrega

- Lançamento, aprovação individual e edição consultam o juiz sobre a ausência devolvida pelo ato, dentro da transação. `app/ponto/views.py:2580`, `:2811`, `:2862`, `:3019`.
- Aprovação em lote agrega datas por colaborador e preserva os contadores. `app/ponto/views.py:2388`.
- Resolver lote recebe as datas já julgadas e monta um aviso consolidado. `app/ponto/services/veredito_celula.py:540`, `app/ponto/views.py:3640`.
- A tela recupera e consome o toast após a recarga. `app/templates/ponto/ausencias.html:212`, `:314`.
- 17 testes RED escritos, com relógio congelado, incluindo atomicidade, madrugada, retratação, estados, contadores e recarga. `app/ponto/tests/test_aviso_abono_portas_f2.py:47`, `:115`.

Verificações locais realizadas incluem sintaxe Python e JavaScript, simulação isolada da recuperação do toast e aplicabilidade dos nove diffs de mutação abaixo. Os arquivos envolvidos estão identificados nos respectivos blocos.

Execução dos REDs, GREEN, mortes dos mutantes, smoke Chromium e suite pelo Code [nao verificado]. [nao verificado]

## Mutantes

Cada bloco é independente e aplicável sobre a cura entregue. A mordida indicada é a esperada [nao verificado].

**M1 — Lançamento sem aviso.** `app/ponto/tests/test_aviso_abono_portas_f2.py:115`, `:181`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2541,3 +2541,3 @@
             from ponto.services.ausencia import (
-                criar_ausencia, AusenciaInvalida, datas_de_abono_com_batidas, texto_aviso_abono_com_batidas,
+                criar_ausencia, AusenciaInvalida,
             )
@@ -2579,3 +2579,3 @@
                             _gravar_colab(colab, 'situacao', {'situacao': 'afastado'})
-                        aviso_abono = texto_aviso_abono_com_batidas(datas_de_abono_com_batidas(ausencia))
+                        aviso_abono = ''
                 except Exception:                                   # noqa: BLE001 -- limpa e SOBE inteira
```

**M2 — Aprovação individual sem aviso dos irmãos.** `app/ponto/tests/test_aviso_abono_portas_f2.py:204`, `:224`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2770,3 +2770,3 @@
         AusenciaInvalida, abrir_decisao_individual, gate_aprovacao_ausencia,
-        datas_de_abono_com_batidas, texto_aviso_abono_com_batidas,
+        texto_aviso_abono_com_batidas,
     )
@@ -2810,3 +2810,3 @@
                                       confirmado=_irmao.pk != a.pk or confirmado)
-                datas_aviso.update(datas_de_abono_com_batidas(decidido))
+                datas_aviso.update(())
                 if _irmao.pk == a.pk:
```

**M3 — Aprovação em lote sem datas julgadas.** `app/ponto/tests/test_aviso_abono_portas_f2.py:246`, `:296`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2367,3 +2367,3 @@
     from ponto.services.ausencia import (
-        AusenciaInvalida, datas_de_abono_com_batidas, texto_aviso_abono_com_batidas,
+        AusenciaInvalida, texto_aviso_abono_com_batidas,
     )
@@ -2387,3 +2387,3 @@
                                decisor=request.user)
-                datas_aviso = datas_de_abono_com_batidas(a)
+                datas_aviso = []
                 if datas_aviso:
```

**M4 — Edição de tipo e faixa sem aviso.** `app/ponto/tests/test_aviso_abono_portas_f2.py:323`, `:339`, `:349`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2962,3 +2962,3 @@
     from .services.ausencia import (
-        AusenciaInvalida, editar_ausencia_registro, datas_de_abono_com_batidas, texto_aviso_abono_com_batidas,
+        AusenciaInvalida, editar_ausencia_registro,
     )
@@ -3018,3 +3018,3 @@
                                                 'minutos': a.minutos})
-                    aviso_abono = texto_aviso_abono_com_batidas(datas_de_abono_com_batidas(a))
+                    aviso_abono = ''
             except AusenciaInvalida as e:
```

**M5 — Edição de período parcial sem aviso.** `app/ponto/tests/test_aviso_abono_portas_f2.py:374`, `:384`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2851,5 +2851,3 @@
     from django.db import transaction
-    from ponto.services.ausencia import (
-        AusenciaInvalida, datas_de_abono_com_batidas, texto_aviso_abono_com_batidas,
-    )
+    from ponto.services.ausencia import AusenciaInvalida
     volta = reverse('ponto:lista_ausencias')
@@ -2861,3 +2859,3 @@
             a = _a4_decidir(a, 'aprovada', por=request.user, request=request, hora_ini=ini, hora_fim=fim)
-            aviso_abono = texto_aviso_abono_com_batidas(datas_de_abono_com_batidas(a))
+            aviso_abono = ''
     except (AusenciaInvalida, ValueError, Ausencia.DoesNotExist) as e:
```

**M6 — Resolver lote volta a descartar as datas.** `app/ponto/tests/test_aviso_abono_portas_f2.py:415`, `:428`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3611,3 +3611,2 @@
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
-            datas_aviso.update(r['datas_aviso_abono'])
         else:
```

**M7 — Dia civil substitui o dia do turno.** A saída às 07h passa a acender D+1. `app/ponto/tests/test_aviso_abono_portas_f2.py:148`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -267,3 +267,3 @@
     from ponto.catalogo.ausencias import ABONA
-    from ponto.turnos import batidas_do_dia_turno, dias_da_ausencia
+    from ponto.turnos import batidas_apuraveis, dias_da_ausencia
 
@@ -275,3 +275,7 @@
                            inicio or ausencia.data, fim)
-    return [dia for dia in dias if batidas_do_dia_turno(ausencia.colaborador_id, dia)]
+    return [dia for dia in dias if batidas_apuraveis(
+        ausencia.colaborador_id,
+        timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min)),
+        timezone.make_aware(datetime.datetime.combine(dia, datetime.time.max)),
+    ).exists()]
 
```

**M8 — Aviso informativo entra na recusa crítica.** `app/ponto/tests/test_aviso_abono_portas_f2.py:115`, `:137`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2620,3 +2620,3 @@
                 _msg_aus += ' | ' + ' | '.join(_avisos)
-            return resposta_acao(request, tipo='aviso' if _avisos and not aviso_abono else 'sucesso', msg=_msg_aus, redirect_url=reverse('ponto:lancar_ausencia'))
+            return resposta_acao(request, tipo='aviso' if _avisos else 'sucesso', msg=_msg_aus, redirect_url=reverse('ponto:lancar_ausencia'))
         except Exception as e:
```

**M9 — Toast perdido na recarga.** `app/ponto/tests/test_aviso_abono_portas_f2.py:449`.

```diff
--- a/app/templates/ponto/ausencias.html
+++ b/app/templates/ponto/ausencias.html
@@ -315,3 +315,2 @@
   hxToast(d.msg, !d.ok);
-  history.replaceState({...history.state, ausenciaLote: {msg: d.msg, tipo: d.ok ? 'sucesso' : 'erro'}}, '');
   setTimeout(function(){ location.reload(); }, 900);
```

**LEI-AKITA:** origem=app/ponto/services/ausencia.py:260, testemunha=datas_de_abono_com_batidas, RED=test_aviso_abono_portas_f2, juizes novos=0, padrao=Single Source of Truth.

## 19/12 14:25 · sessao cd501a2ba54a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, medir frota e submeter ao opus | onde: app/ponto/propositor.py:358.

**Construção entregue nos dois arquivos autorizados.**

- Leitura dos marcos congelados pela autoridade `ec.marcos_do_dia(dia, celulas=celulas)`. [app/ponto/propositor.py:358](app/ponto/propositor.py#L358)
- REDs simétricos usando os produtores reais, com conferência do DNA preservado e das PKs atribuídas ao dia. [app/ponto/tests/test_propositor_dia_do_juiz.py:95](app/ponto/tests/test_propositor_dia_do_juiz.py#L95)
- Controles de igualdade, DNA sem marcos e célula ausente. [app/ponto/tests/test_propositor_dia_do_juiz.py:122](app/ponto/tests/test_propositor_dia_do_juiz.py#L122) e [app/ponto/tests/test_propositor_dia_do_juiz.py:183](app/ponto/tests/test_propositor_dia_do_juiz.py#L183)

**Mutante M1 — retorno ao template vivo**

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -358,1 +358,1 @@
-    hi, hf, hii, hfi = ec.marcos_do_dia(dia, celulas=celulas)
+    hi, hf, hii, hfi = ec.tipo_escala.marcos_do_dia(dia)
```

Mortes esperadas nos dois REDs históricos, linhas 149 e 153. [nao verificado]

**Mutante M2 — retirada da alimentação**

```diff
--- a/app/ponto/propositor.py
+++ b/app/ponto/propositor.py
@@ -358,1 +358,1 @@
-    hi, hf, hii, hfi = ec.marcos_do_dia(dia, celulas=celulas)
+    hi, hf, hii, hfi = ec.marcos_do_dia(dia)
```

Morte esperada pelo SELECT adicional de célula, violando o teto de consultas em `app/ponto/tests/test_propositor_dia_do_juiz.py:161`. [nao verificado]

**Verificações realizadas**

- Sintaxe dos dois arquivos e `git diff --check` aprovados.
- Régua posicional pura executada com 09h e 13h. Quatro marcos produziram furo `S`, dois marcos produziram completude. [app/ponto/propositor.py:277]
- REDs ORM, mortes dos mutantes, suite e medida de impacto na frota pendentes do Code. [nao verificado] [nao verificado]

LEI-AKITA: origem=L-020, testemunha=EscalaColaborador.marcos_do_dia, RED=app/ponto/tests/test_propositor_dia_do_juiz.py:149, quem-mais-le=chamados/reconciliador.py:113,142,171 + chamados/services/disputa_emissao.py:140 + ponto/management/commands/processar_alertas_turno.py:204, juizes novos=0, padrao=Single Source of Truth.

## 19/12 14:25 · sessao 704f95a92ae3 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 1 | proximo: executar a sonda no tenant | onde: app/chamados/models.py:1367

O coletor `premissa_regularizada()` devolve `True` imediatamente quando o chamado aponta para uma J aprovada. Para medir também a situação efetiva do dia, a sonda consulta `_celula_furada(para='folha')`, distinguindo dia sem furo, furado e indeterminado. `app/chamados/models.py:1367-1368`, `app/chamados/juizes.py:520-585`.

A cronologia da origem usa o carimbo `resolvido_em`. O instante exato do reenvio e da vinculação permanece [nao verificado]. `app/chamados/models.py:274-277`, `app/chamados/services/vinculos.py:81-90`.

```python
import logging
from collections import defaultdict
from datetime import timedelta

from django.core.management import get_commands
from django.db import connection, transaction
from django.db.models import F, Q
from django.utils import timezone

from chamados.catalogo.motor import VIVOS, TERMINAIS, VIAS_ENCERRAMENTO
from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
from chamados.juizes import _celula_furada, dia_do_fato
from chamados.models import ChamadoColaborador as CH
from core.models import LogAuditoria
from ponto.janelas import janela_atual
from ponto.models import Justificativa as J

# VIVOS e TERMINAIS: app/chamados/catalogo/motor.py:24-31
# COBRANCAS_DO_TURNO: app/chamados/catalogo/modulos.py:83
# Envelope: app/ponto/services/justificativa.py:107-111
ENVELOPE = "justificativa_colab"
MODULOS = (*COBRANCAS_DO_TURNO, ENVELOPE)
TODOS = ("*",) * 5


def sonda():
    if (
        connection.vendor != "postgresql"
        or getattr(connection, "schema_name", None) in (None, "public")
        or not connection.get_autocommit()
    ):
        raise RuntimeError("tenant/transacao")

    dados = defaultdict(lambda: (set(), set(), set()))
    dias = {}

    def contar(medida, dimensoes=(), j=None, ch=None):
        js, chamados, colabs = dados[(medida, *dimensoes)]
        if j is not None:
            js.add(j.pk)
            colabs.add(j.colaborador_id)
        if ch is not None:
            chamados.add(ch.pk)

    def cronologia(j):
        origem = j.chamado_origem.resolvido_em
        if not origem or not j.aprovada_em:
            return "sem_carimbo"
        if origem < j.aprovada_em:
            return "origem_antes"
        if origem > j.aprovada_em:
            return "origem_depois"
        return "mesmo_instante"

    def dimensoes(j, ch):
        # Competencia pelo corte da empresa.
        # app/ponto/janelas.py:23-76
        mes = (
            timezone.localtime(j.aprovada_em).strftime("%Y-%m")
            if j.aprovada_em else "sem_carimbo"
        )
        competencia = janela_atual(
            j.data_turno, j.colaborador.empresa
        )[1].strftime("%Y-%m")
        origem = j.chamado_origem.modulo_origem
        alvo = ch.modulo_origem
        tempo = cronologia(j)

        return {
            TODOS,
            (tempo, "*", "*", "*", "*"),
            ("*", origem, "*", "*", "*"),
            ("*", "*", alvo, "*", "*"),
            ("*", "*", "*", mes, "*"),
            ("*", "*", "*", "*", competencia),
            ("*", origem, alvo, mes, competencia),
            (tempo, origem, alvo, mes, competencia),
        }

    medidas = (
        "Q1_VIVAS",
        "Q2_APROVACAO_MAIS24H",
        "Q2_VIDA_OBSERVADA_MAIS24H",
        "Q2_SEM_DATA_APROVACAO",
        "Q2_PREMISSA_REGULARIZADA",
        "Q2_DIA_SEM_FURO",
        "Q2_DIA_FURADO",
        "Q2_DIA_INDETERMINADO",
        "Q2_MAIS24H_E_DIA_SEM_FURO",
        "Q2_DIA_ALVO_DIVERGENTE",
        "Q2_DIA_ALVO_DESCONHECIDO",
    )

    for medida in medidas:
        contar(medida, TODOS)

    for medida in (
        "Q0_APROVADAS_ORIGEM_TERMINAL",
        "Q3_PENDENTES_ORIGEM_TERMINAL",
        "Q3_ENVELOPE_QUALQUER_ESTADO",
        "Q3_ENVELOPE_VIVO",
        "Q3_COBRANCA_VIVA",
        "Q3_UNIAO_VIVA",
        "Q4_APROVADAS_30D_ORIGEM_TERMINAL",
        "Q4_LIGADO_ENCERRADO_DEPOIS",
        "Q4_OUTRO_LIGADO_ENCERRADO_DEPOIS",
        "Q4_LIGADO_TERMINAL_SEM_CARIMBO",
    ):
        contar(medida)

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()
        limite24 = agora - timedelta(hours=24)
        limite30 = agora - timedelta(days=30)

        # Origem historica e ponteiro atual:
        # app/ponto/models.py:169-181
        # app/chamados/models.py:83-87
        base = J.objects.filter(
            status__in=("aprovada", "pendente"),
            chamado_origem__modulo_origem__in=COBRANCAS_DO_TURNO,
            chamado_origem__status_local__in=TERMINAIS,
        )

        for j in base.select_related("chamado_origem").iterator(1000):
            if j.status == "aprovada":
                contar("Q0_APROVADAS_ORIGEM_TERMINAL", (), j)
                contar(
                    "Q0_APROVADAS_ORIGEM_TERMINAL",
                    (cronologia(j),), j,
                )
                if j.aprovada_em and limite30 <= j.aprovada_em <= agora:
                    contar("Q4_APROVADAS_30D_ORIGEM_TERMINAL", (), j)
            else:
                contar("Q3_PENDENTES_ORIGEM_TERMINAL", (), j)

        alvos = CH.objects.filter(
            justificativa_relacionada_id__in=base.order_by().values("pk"),
            modulo_origem__in=MODULOS,
        ).filter(
            Q(status_local__in=VIVOS)
            | Q(
                modulo_origem=ENVELOPE,
                justificativa_relacionada__status="pendente",
            )
            | Q(
                status_local__in=TERMINAIS,
                justificativa_relacionada__status="aprovada",
                justificativa_relacionada__aprovada_em__gte=limite30,
                justificativa_relacionada__aprovada_em__lte=agora,
            )
        ).select_related(
            "justificativa_relacionada__chamado_origem",
            "justificativa_relacionada__colaborador__empresa",
            "colaborador", "celula",
        ).order_by("pk")

        comandos = {"sistema:" + c for c in get_commands()}

        for ch in alvos.iterator(500):
            j = ch.justificativa_relacionada
            vivo = ch.status_local in VIVOS

            if j.status == "pendente":
                if ch.modulo_origem == ENVELOPE:
                    contar("Q3_ENVELOPE_QUALQUER_ESTADO", (), j, ch)
                    if vivo:
                        contar("Q3_ENVELOPE_VIVO", (), j, ch)
                elif vivo:
                    contar("Q3_COBRANCA_VIVA", (), j, ch)
                    contar("Q3_COBRANCA_VIVA", (ch.modulo_origem,), j, ch)
                if vivo:
                    contar("Q3_UNIAO_VIVA", (), j, ch)
                continue

            # Trilha canonica de transicao:
            # app/chamados/models.py:324-333
            # app/core/models.py:295-307
            trilha = LogAuditoria.objects.filter(
                modelo="ChamadoColaborador",
                objeto_id=ch.pk,
                acao="estado_chamado",
                criado_em__lte=agora,
            ).order_by("-criado_em", "-pk")

            if vivo:
                chave = (j.colaborador_id, j.data_turno)

                if chave not in dias:
                    # Juiz do dia usado pelo coletor da premissa.
                    # app/chamados/juizes.py:520-585
                    # app/chamados/models.py:1406-1408
                    dias[chave] = _celula_furada(
                        j.colaborador, j.data_turno.isoformat(),
                        para="folha",
                    )

                furo = dias[chave]

                # Coletor real do gate de fechamento.
                # app/chamados/models.py:810-834,1353-1368
                regularizada = ch.premissa_regularizada(para="folha")

                # Ultimo renascimento observado na trilha.
                # app/chamados/models.py:281-283,324-333
                reabertura = trilha.filter(
                    valor_antes__status_local__in=TERMINAIS,
                    valor_depois__status_local__in=VIVOS,
                ).values_list("criado_em", flat=True).first()

                mais24 = bool(
                    j.aprovada_em and j.aprovada_em < limite24
                )
                vida24 = mais24 and max(
                    ch.criado_em,
                    reabertura or ch.criado_em,
                    j.aprovada_em,
                ) < limite24

                # Dia canonico do alvo, inclusive divergencia da J.
                # app/chamados/juizes.py:90-131
                dia_alvo = dia_do_fato(ch, fortes=True)

                testes = ( [nao verificado]
                    True,
                    mais24,
                    vida24,
                    j.aprovada_em is None,
                    regularizada is True,
                    furo is False,
                    furo is True,
                    furo is None,
                    mais24 and furo is False,
                    dia_alvo is not None and dia_alvo != j.data_turno,
                    dia_alvo is None,
                )

                for grupo in dimensoes(j, ch):
                    for medida, resultado in zip(medidas, testes): [nao verificado]
                        contar(medida, grupo)
                        if resultado:
                            contar(medida, grupo, j, ch)
                continue

            # Q4: encerramento posterior pelo carimbo canonico.
            # app/chamados/models.py:266-279
            if not ch.resolvido_em:
                contar("Q4_LIGADO_TERMINAL_SEM_CARIMBO", (), j, ch)
                continue

            if not j.aprovada_em < ch.resolvido_em <= agora:
                continue

            contar("Q4_LIGADO_ENCERRADO_DEPOIS", (), j, ch)

            papel = "origem" if ch.pk == j.chamado_origem_id else "outro"
            if papel == "outro":
                contar("Q4_OUTRO_LIGADO_ENCERRADO_DEPOIS", (), j, ch)

            fecho = trilha.filter(
                criado_em__gte=ch.resolvido_em,
                valor_antes__status_local__in=VIVOS,
                valor_depois__status_local__in=TERMINAIS,
            ).values(
                "usuario_id", "ator", "valor_depois__via",
            ).first() or {}

            # Autoria declarada e via canonica.
            # app/core/observ.py:22-32,113-127
            # app/chamados/catalogo/motor.py:88-96
            usuario = fecho.get("usuario_id")
            ator = fecho.get("ator")
            via = fecho.get("valor_depois__via")
            if via not in VIAS_ENCERRAMENTO:
                via = ch.via_encerramento

            contar(
                "Q4_POR_ATOR_VIA",
                (
                    cronologia(j),
                    papel,
                    j.chamado_origem.modulo_origem,
                    ch.modulo_origem,
                    str(usuario) if usuario is not None else "-",
                    ator if ator in comandos else "-",
                    via if via in VIAS_ENCERRAMENTO else "-",
                    "trilha" if fecho else "sem_trilha",
                ),
                j, ch,
            )

    print("INSTANTE", agora.isoformat())
    print("MEDIDAS: dimensoes | justificativas chamados colabs")
    print("Q1/Q2: cronologia modulo_origem modulo_alvo mes competencia")
    print("Q4_POR_ATOR_VIA: cronologia papel origem alvo uid comando via trilha")

    for chave, conjuntos in sorted(dados.items()):
        print(*chave, "|", *(len(s) for s in conjuntos))


# Evita que mensagens internas exponham contexto pessoal.
nivel_anterior = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    sonda()
except Exception:
    print("ERRO", 1)
finally:
    logging.disable(nivel_anterior)

print("FIM")
```

- `Q2_APROVACAO_MAIS24H` mede a exposição atual após 24 horas da aprovação. `Q2_VIDA_OBSERVADA_MAIS24H` considera também a criação e o último renascimento registrado. A continuidade histórica do ponteiro está [nao verificado]. `app/chamados/models.py:81-87,281-283,332-333`.
- `Q2_DIA_SEM_FURO` inclui as coberturas reconhecidas pelo juiz da folha. `app/chamados/juizes.py:520-585`.
- `Q4_POR_ATOR_VIA` identifica a autoria pela trilha de transição e conserva a via canônica quando falta autoria. `app/chamados/models.py:266-277,332-333`.

Execução da sonda e incidência na frota [nao verificado].

## 19/12 14:25 · sessao 03b2a3331e6b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 8 | proximo: corrigir a publicação da decisão financeira, completar a autoridade da ata e repetir os REDs pelas portas reais | onde: app/ponto/juiz_batida.py:1270, app/ponto/services/lastro.py:120, app/ponto/services/cartorio.py:1640

## Resultado da triagem

| Item | Fato do laudo | Classificação | Destino |
|---|---|---|---|
| B1 | Contraexemplo literal incorreto. Divergência financeira comprovada em outro caso | PREEXISTENTE | BLOQUEIA |
| B2 | Verdadeiro, inclusive no motor 12x36 | PREEXISTENTE | BLOQUEIA |
| B3 | Verdadeiro | REGRESSÃO | BLOQUEIA |
| B4 | Verdadeiro | REGRESSÃO | BLOQUEIA |
| B5 | Verdadeiro | REGRESSÃO | BLOQUEIA |
| Fila 1 | Verdadeiro | PREEXISTENTE | FILA |
| Fila 3 | Verdadeiro | PREEXISTENTE | BLOQUEIA |
| Fila 4 | Verdadeiro na recomposição comercial | ENTREGA | BLOQUEIA |
| Fila 6 | Verdadeiro | PREEXISTENTE | BLOQUEIA |

Fundamentação nas seções abaixo. A classificação da main usa os trechos anteriores à alteração fornecidos em x_2. A cópia examinada não possui metadados Git para conferência independente de 5140f952b. Os anexos x_3 e x_4 também não estão disponíveis integralmente no material fornecido. [nao verificado]

A obrigação de decisão no juiz existente e competência exportada intocada está disponível no aval `INTERVALO-REFATORA-NO-JUIZ-1812-1615`. `app/docs/CORTES.md:767`.

Nenhum arquivo foi criado ou alterado. Um dos exploradores excedeu a janela de 120 linhas em duas leituras, respectivamente de 185 e 131 linhas. Execução de testes, mutantes e coleta de produção [nao verificado]. [nao verificado]

## B1 — Divergência de intra nas classes conservadas

**PREEXISTENTE — BLOQUEIA.**

### 1. Fato e conta

O contraexemplo específico do laudo está incorreto.

As batidas do RED comercial são E04:30/S10:00 e E13:10/S17:00. `app/ponto/tests/test_intervalo_regressoes_f17.py:198-209`.

| Grandeza | Conta | Minutos |
|---|---|---:|
| Primeiro período | 10:00 − 04:30 | 330 |
| Segundo período | 17:00 − 13:10 | 230 |
| Trabalhado | 330 + 230 | 560 |
| Vão | 13:10 − 10:00 | 190 |
| Referência financeira | 480 + 60 | 540 |
| Intra do motor | Ambos os períodos abaixo de 360 | 0 |
| Intra do oráculo | max(0, 60 − 190) | 0 |
| HE | 560 − 540 | 20 |

O núcleo do oráculo soma os vãos entre pares do mesmo dia como pausa. Portanto, a hipótese de pausa zero do laudo é falsa. `app/ponto/calculador/nucleo.py:147-158`, `app/ponto/calculador/regras.py:868-898`.

**Entretanto, o RED vizinho demonstra a divergência inversa.**

E07:30/S17:30 e E18:40/S19:30, em 12x36. `app/ponto/tests/test_intervalo_regressoes_f17.py:185-196`.

- T = 600 + 50 = 650.
- Vão = 70.
- Referência financeira histórica = 720.
- Motor I = 60 + 0 = 60.
- Oráculo I = max(0, 60 − 70) = 0.
- HE = 0 em ambos.

`app/ponto/juiz_batida.py:886-915`, `app/ponto/calculador/nucleo.py:147-158`, `app/ponto/calculador/regras.py:887-898`.

Há ainda um contraexemplo no sentido original do laudo. Comercial 07–16, duração60, janela desligada, E10:30/S16:00/E16:30/S20:20. Dois períodos de 330 e 230, separados por 30 minutos. Motor I0; oráculo I30; HE20. Execução dessa montagem específica [nao verificado].

### 2. Main

A main já aplicava o gatilho de indenização por período no motor e sobre o agregado no oráculo. O problema é preexistente pelos hunks anteriores de `calcular_periodo` e `do_dia` em x_2. `app/ponto/juiz_batida.py:886-915`, `app/ponto/calculador/regras.py:887-891`.

### 3. Produtor

O RED 12x36 existente usa cadastro e batidas ORM. O pareador fecha o primeiro período e abre o segundo. A montagem comercial alternativa também passa pela regra que impede considerar pausa uma saída coincidente com a borda final do turno. `app/ponto/tests/test_intervalo_regressoes_f17.py:29-74,185-196`, `app/ponto/turnos.py:419-440,1409-1453,1497-1508`, `app/ponto/adaptador_motor.py:61-81`.

### 4. Escritor

A divergência chega à coluna `horas_intra_indenizada` de `DiaPago`, versão `oraculo`. `app/ponto/services/fechamento.py:1510-1544`, `app/ponto/services/dia_pago.py:354-362,393-395`.

Dinheiro efetivamente pago com essa diferença [nao verificado].

### 5. Cura, RED e mutante

Origem em `periodos_do_dia`, cuja resposta conservada já contém `valoracao` por período. A projeção financeira precisa transportar integralmente essa resposta, incluindo o déficit julgado, sem reconstruí-lo pelos vãos agregados. `app/ponto/juiz_batida.py:913-915,1270-1273`.

Leitores e chamadores atingidos:

- Motor e sua base financeira. `app/ponto/motor_calculo_v2.py:2267-2311`.
- Projeção dos períodos e rubricas. `app/ponto/calculador/alimentacao.py:106-108,620-641,690-718`.
- Oráculo. `app/ponto/calculador/regras.py:868-898`.
- Releitura. `app/ponto/calculador/periodo.py:627-641,772-797,882-885`.
- Lavratura. `app/ponto/services/fechamento.py:1456-1544`.

RED: fortalecer o caso ORM 12x36 existente para exigir I60 nos três leitores e na lavratura do oráculo. Acrescentar o comercial com vão30 e exigir I0. Mutante: voltar a calcular a intra sobre o agregado diário. Execução [nao verificado].

**A mesma cura de origem atende à fila 1.**

## B2 — Reposição incompleta de duas pausas

**PREEXISTENTE — BLOQUEIA.**

### 1. Fato e conta

O cadastro de duas pausas de 85 minutos existe em teste ORM. Para a geometria E07/S09:45/E10:05/S14:45/E15:05/S19, as duas pausas de 20 minutos ultrapassam o piso do pareador. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-65`, `app/ponto/turnos.py:482`.

| Grandeza | Conta | Minutos |
|---|---|---:|
| Presença | 19h − 7h | 720 |
| Pausas cadastradas | 85 + 85 | 170 |
| P | 720 − 170 | 550 |
| Gozo | 20 + 20 | 40 |
| T | 720 − 40 | 680 |
| I | (85 − 20) × 2 | 130 |
| Limite pela recomposição integral | 550 + 130 | 680 |
| Limite do oráculo e da releitura | 550 + min(130, 85) | 635 |
| HE correspondente | 680 − 635 | **45** |
| Limite mensal comercial | 720 − 85 + 85 | 720 |
| HE comercial | max(0, 680 − 720) | 0 |

`app/escala/utils.py:2384-2403,2482-2496`, `app/ponto/juiz_batida.py:372-390,410-425`, `app/ponto/calculador/regras.py:893-899`, `app/ponto/motor_calculo_v2.py:3852-3884`.

O problema é mais grave no 12x36. Seu motor usa P550 diretamente e repõe somente 85, produzindo também HE45. `app/ponto/motor_calculo_v2.py:2195-2210`.

### 2. Main

As contas das pausas fixas e do limite comercial já eram essas. A alteração de `intervalo_declarado_do_dia` acrescentou o tratamento da duração, conservando o primeiro intervalo fixo. x_2, hunk de `escala/utils.py` a partir da antiga linha 2355.

### 3. Produtor

Existe montagem ORM de seis batidas e duas pausas na ata. O motor recupera o par externo com suas pausas pela autoridade. `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:63-97`, `app/ponto/motor_calculo_v2.py:697-777`.

A ocorrência exata das duas pausas de 20 minutos na frota [nao verificado].

### 4. Escritor

No 12x36, as HE45 podem chegar ao fechamento mensal, ao `DiaPago motor` e à exportação. A própria guarda de excesso da exportação usa o declarado85, permitindo a HE45 passar pelo teto defeituoso. `app/ponto/services/fechamento.py:1217,1271,1397`, `app/ponto/services/dia_pago.py:202-210,393-395`, `app/folha/porta_export.py:344-370,590`, `app/folha/export.py:437-455`.

### 5. Cura, RED e mutantes

A origem cadastral é `intervalo_declarado_do_dia`, que deve responder quanto o previsto efetivamente retirou. O limite comercial deve consumir a mesma referência financeira, respeitando os cortes históricos aplicáveis à virada. `app/escala/utils.py:2361-2403,2482-2496`, `app/ponto/motor_calculo_v2.py:3852-3880`.

Chamadores e leitores:

- Motor, memos e recomposição. `app/ponto/motor_calculo_v2.py:1516-1544,2199-2201,3635,3751,3880`.
- Juiz. `app/ponto/juiz_batida.py:878-882`.
- Espelho. `app/ponto/services/espelho.py:1204-1217`.
- Oráculo e releitura. `app/ponto/calculador/alimentacao.py:694-696`, `app/ponto/calculador/periodo.py:520-526`.
- Guarda da exportação. `app/folha/porta_export.py:387,590`.

RED ORM com seis marcas, P550, declarado170, I130, limite680 e HE0. Segundo controle com T710 e mesma I130, em jornada sem bloqueio de janela, exigindo HE30. Esse controle impede que o limite comercial incorreto passe por coincidência de HE0.

Mutantes:

- Restituir apenas a primeira pausa.
- Voltar a construir o limite comercial pelo primeiro intervalo.

Execução [nao verificado].

## B3 — Marcos escalares ausentes nos leitores da ata

**REGRESSÃO — BLOQUEIA.**

### 1. Fato e conta

No cenário ORM E07/S16, duração60:

- P = T = 540 − 60 = 480.
- Duas pontas externas acesas.
- Duas faltas escalares lavradas, com hora `None`.
- Duas perguntas vivas.
- `marcos_apagados` retorna lista vazia.

`app/ponto/tests/test_intervalo_regressoes_f17.py:218-243`, `app/ponto/services/cartorio.py:1690-1712`, `app/ponto/services/lastro.py:120-147`.

A contagem correta dos marcos exigidos é 4 previstos e 2 furados. A contagem atual resulta em 2 previstos e 0 furados. `app/relatorios/furos.py:46-59`.

Na direção positiva, após o gozo reconhecido, a remoção da falta escalar deixa `marcos_acesos` respondendo `None`. A pergunta já respondida pode permanecer viva mesmo quando resposta e batida concordam. `app/ponto/services/lastro.py:200-205`, `app/chamados/juizes.py:1027-1075,1545-1546,1624-1634`.

### 2. Main

A main não produzia essa identidade escalar. O hunk anterior de `juiz_batida.py`, antiga linha 410, declarava que a pausa por duração não gerava perguntas. A incoerência passa a existir com a nova publicação. x_2.

A obrigação de perguntar pela batida faltante consta da L-031 e da exceção financeira L-033. `app/docs/LEIS.md:79,83`.

### 3. Produtor

Cartório, emissão de furo parcial e repasse à disputa. `app/ponto/services/cartorio.py:1690-1712,2163-2189,2254-2258,2347-2352`.

O RED ORM já exige as duas perguntas. `app/ponto/tests/test_intervalo_regressoes_f17.py:228-240`.

### 4. Escritor

A omissão pode persistir no `contexto_json` da cobrança C2 reemitida. `app/chamados/reconciliador.py:895-899,1110`.

A falta exclusivamente de intervalo está corretamente isentada da retenção financeira pela L-033. Dinheiro errado por este caso [nao verificado]. `app/folha/export.py:1328-1335`.

### 5. Cura, RED e mutante

Origem da leitura negativa em `lastro.marcos_apagados`. Origem da prova positiva no juiz existente, com publicação na ata da testemunha real das marcas reconhecidas. `app/ponto/services/lastro.py:120-147,197-205`, `app/ponto/juiz_batida.py:798-839`.

Chamadores da leitura negativa:

- `app/relatorios/furos.py:46-59,159,231-235`.
- `app/inteligencia/calculadores.py:59-75,154-164`.
- `app/folha/services/sem_furo.py:15-32`.
- `app/folha/previa.py:85-95`.
- `app/chamados/reconciliador.py:895-899`.
- `app/relatorios/dia_da_frota.py:24-25`.
- `app/ponto/worklist.py:26-27`.
- `app/ponto/supra_juiz.py:347`.
- `app/ponto/services/cartorio.py:2338`.
- `app/chamados/management/commands/nomear_marco_por_lampada.py:61-95`.
- `app/ponto/management/commands/curar_residuo_bug115.py:84-98`.

A adaptação precisa tratar `hora=None` nos formatos de saída e nas contagens. O `worklist` atualmente fatia a hora, e contagens que testam apenas a presença da chave `hora` precisam reconhecer a identidade escalar. `app/ponto/worklist.py:26-27`, `app/inteligencia/calculadores.py:68-70`, `app/relatorios/furos.py:235`.

Leitores da prova positiva:

- `app/chamados/juizes.py:822,1091,1538,1545,1650,1667`.
- `app/chamados/models.py:1389,1632,3850`.
- `app/chamados/services/materializacao.py:279`.
- `app/chamados/services/vigia_fio.py:887`.
- `app/chamados/services/rejuncao.py:147`.
- `app/chamados/reconciliador.py:1289`.
- `app/chamados/management/commands/encerrar_perguntas_com_fato.py:44`.
- `app/ponto/services/lastro.py:221-230,530`.
- `app/ponto/services/cartorio.py:1133,1745`.
- `app/ponto/signals.py:231`.
- `app/ponto/management/commands/detectar_ausencias.py:406`.

RED: lavrar E07/S16 pela porta real, exigir 4/2, duas linhas de falta e reemissão contendo as duas identidades. Responder as perguntas, registrar S12/E13 e exigir resolução quando as horas concordarem pela régua existente.

Mutantes: omitir as escalares de `marcos_apagados` e omitir a testemunha positiva da ata. Execução [nao verificado].

**LEI FALTA:** para fechar automaticamente uma pergunta escalar quando existem várias pausas reconhecidas e nenhuma identidade unívoca. L-031/L-033 determinam a cobrança e a possibilidade de pagamento, mas não escolhem a batida correspondente. O aval de 25/10 exige concordância comprovada e reserva ao administrador as respostas sem hora comparável. `app/docs/LEIS.md:79,83`, `app/docs/PROMPTS.md:1442,1445`. O RED com uma pausa unívoca possui lei suficiente.

## B4 — Estoque pulado pela impressão antiga

**REGRESSÃO — BLOQUEIA.**

### 1. Fato e conta

No dia E07/S16, duração60, uma ata anterior possui duas pontas acesas e impressão atual.

1. Calcula-se `imp` com os insumos existentes.
2. `cel.impressao == imp` torna `_em_dia` verdadeiro.
3. Sem `forcar` e sem `batida_sem_par`, o cartório executa `continue`.
4. A consulta escalar posterior fica inacessível.
5. A ata continua com zero das duas faltas.

`app/ponto/services/cartorio.py:1640-1667,1690-1712`.

A segunda guarda de idempotência também considera exclusivamente `batida_sem_par`. `app/ponto/services/cartorio.py:1775-1783`.

### 2. Main

A guarda existia, mas a obrigação de publicar a falta escalar nasceu nesta obra. A tabela de versões da regra permanece sem versão específica para essa nova decisão. `app/ponto/services/cartorio.py:162-164,284-302`, x_2.

### 3. Produtor

O cron regular chama a lavratura sem `--forcar`. O comando seleciona todas as células passadas do colaborador e chama `julgar_colab`. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:29,47-70`.

Os testes novos de emissão escalar exercitam a passagem forçada. `app/ponto/tests/test_intervalo_regressoes_f17.py:56-63`.

### 4. Escritor

O defeito conserva incorretamente a ata anterior e impede a emissão das perguntas. Dano financeiro efetivo por esse estoque [nao verificado]. `app/ponto/services/cartorio.py:1665-1667,2248-2258`.

### 5. Cura, RED e mutante

Origem na versão da regra e na impressão dos insumos do cartório. Usar o mecanismo existente para alcançar as atas no horizonte autorizado, completando as duas guardas. `app/ponto/services/cartorio.py:162-164,284-302,500-531,1651-1667,1775-1783`.

Chamadores afetados:

- Cron e comando de lote. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:70`.
- Lavratura unitária. `app/ponto/services/cartorio.py:2439-2558`.
- Emissão e leitores de B3. `app/ponto/services/cartorio.py:2163-2258`.

RED: montar ata anterior pela regra antiga, conservar impressão e batidas, executar `processar_cartorio` sem forçar e exigir publicação e duas perguntas. Segunda rodada deve ser idempotente. Controles para competência entregue e fora do horizonte.

Mutante: retirar a nova versão da impressão ou restaurar a guarda incompleta. Execução [nao verificado].

A reconstrução das projeções e o alcance temporal já são previstos pelas L-121 e L-124. `app/docs/LEIS.md:144,147`.

## B5 — Perda da ata escalar entregue no ramo sem adesão

**REGRESSÃO — BLOQUEIA.**

### 1. Fato e conta

- Colaborador possui apenas E07/S16.
- Cartório publica duas faltas escalares.
- Competência é entregue.
- Ambas as batidas são retratadas.
- A consulta de adesão retorna `None`.
- A guarda do ramo sem adesão procura somente `batida_sem_par`.
- `_ata_nb` substitui a ata anterior, perdendo as duas faltas.

`app/ponto/services/cartorio.py:1426-1434,1475-1494,1527-1533,1550-1556`.

A consulta de adesão desse ramo verifica batidas com `retratada_em__isnull=True`. Essa é a condição que precisa ser reproduzida na medida. `app/ponto/services/cartorio.py:1426-1434`.

### 2. Main

A main não possuía a nova identidade escalar. A obra protege essa identidade no ramo principal e deixa o ramo sem adesão descoberto. `app/ponto/services/cartorio.py:1490,1659-1664`, x_2.

A obrigação de exportada intocada desta obra é expressa. `app/docs/CORTES.md:767`.

### 3. Produtor

A porta humana é suficiente para produzir o estado, inclusive sem depender da regularização externa:

- `app/ponto/views.py:3537-3546`.
- `app/ponto/services/retratar_humano.py:140-199`.
- `app/ponto/registro_batida.py:330-401`.
- `app/ponto/signals.py:97-114,170-176`.

A regularização externa confirmada também remove marcas, respeitadas suas condições de entrada. `app/chamados/services/regularizacao_ext.py:106-145`, `app/ponto/registro_batida.py:424-449`.

### 4. Escritor

`lavrar_veredito` e `carimbar` substituem a ata e persistem o estado do ramo sem adesão. `app/ponto/services/cartorio.py:1527-1556`, `app/ponto/portas/celula.py:1671-1698,1724-1732,1817-1837`.

Há perda da ata de competência entregue. A ocorrência efetiva na frota [nao verificado].

### 5. Cura, RED e mutante

Origem na guarda da lavratura, compartilhada pelos ramos normal e sem adesão. A guarda antecipada da lavratura unitária também deve reconhecer a identidade escalar e respeitar a ordem das travas. `app/ponto/services/cartorio.py:1490,1659-1664,2482-2488`.

Chamadores afetados incluem lote, signals da batida, retratação humana, regularização externa e os leitores de ata enumerados em B3. `app/ponto/management/commands/processar_cartorio.py:70`, `app/ponto/signals.py:97-114`, `app/ponto/services/retratar_humano.py:159-199`, `app/chamados/services/regularizacao_ext.py:106-145`.

RED: criar ata escalar pela porta real, entregar a competência, retratar as duas únicas marcas pela porta humana e aguardar os callbacks do commit. Conferir identidade da ata, veredito, protestos e impressão. Controle com competência aberta. [nao verificado]

Mutante: remover `marcos_intervalo_faltantes` da guarda do ramo sem adesão. Execução [nao verificado].

A L-113 permite recalcular em determinadas competências após fato novo. A proteção examinada aqui decorre também do corte específico da obra e da proteção que ela própria introduziu para a ata entregue. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:767`.

## Fila 1 — F7c e releitura

**PREEXISTENTE — FILA.**

1. E21/S22:31/E23:31/S03. Presença360, gozo60. O motor conserva desconto0 e T360. A releitura recupera o segmento histórico e devolve 360 − 60 = 300. `app/ponto/tests/test_intervalo_regressoes_f17.py:119-132`, `app/ponto/calculador/periodo.py:772-797`.

2. A recuperação histórica do segmento na releitura já existia na main, pelo hunk anterior de x_2, antiga linha 745 de `periodo.py`.

3. A geometria possui produtor ORM. A chamada de produção de `reler` é que não foi encontrada pela verificação:

   `rg -n '\breler\b|calculador\.periodo' app --glob '*.py' --glob '!**/tests/**'`

   Aparecem a definição, comentários e imports de outras funções de `periodo.py`. `app/ponto/calculador/periodo.py:547`, `app/ponto/calculador/alimentacao.py:63,480`.

4. Escritor monetário alimentado por essa releitura [nao verificado].

5. A cura comum com B1 consiste em preservar as quantidades da valoração conservada, distinguindo segmento testemunhado de desconto efetivo. `app/ponto/juiz_batida.py:913-915,1270-1273`. RED acrescentando a releitura ao F7c e exigindo T360. Mutante recorta 60 minutos apesar de desconto0. Execução [nao verificado].

## Fila 3 — Comercial que cruza meia-noite

**PREEXISTENTE — BLOQUEIA.**

1. E19:50/S00:00/E01:00/S07:00. T = 250 + 360 = 610. P = 720 − 60 = 660. I0. Motor HE = 610 − 480 = 130, repartida em 120/10. Oráculo HE = max(0, 610 − 660) = 0. `app/ponto/tests/test_ramo2b_motor_reds.py:82-113`, `app/ponto/motor_calculo_v2.py:3852-3887`, `app/ponto/calculador/regras.py:893-900,929-933`.

2. A main já conservava limite480 na virada. O aval mantém essa referência histórica para RAMO2-B e reserva a migração à grade para E1C. `app/docs/PROMPTS.md:3148,3160`, x_2.

3. Existe produtor cadastral. Embora o comercial escalar noturno seja recusado, o HPD permite template comercial com DNA noturno. `app/escala/models.py:3

[truncado em 20000 de 45357 caracteres]

## 19/12 14:24 · sessao fce2fac74b15 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a resposta literal do DESENHO e reconferir o aval | onde: app/ponto/services/justificativa.py:222-229

## DIVERGENCIA

1. **A aprovação nem sempre encerra a cobrança ligada.** O envio permite conservar uma origem histórica encerrada ou de outro módulo e vincular uma cobrança nova. Na aprovação, o laço que alcança essa cobrança executa somente quando a origem é `justificativa_colab`. O próprio opus final reconhece esses dois casos como saldo de fila. (`app/ponto/services/justificativa.py:139-183,222-229`; `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:56-57`).

   **DECIDIDO PELA LEI** do escritor único (`CLAUDE.md:26-28`; `app/docs/BACKLOG.md:1235`).

   Correção do DESENHO. As duas portas delegam o envio ao mesmo serviço. A aprovação delega o encerramento à unidade `retratar`, alcançando a origem viva e, quando a origem é o envelope, as cobranças elegíveis vinculadas à justificativa, respeitando as retenções existentes. (`app/ponto/services/justificativa.py:189-229`).

   A divergência está na abrangência da resposta literal do aval. Os casos residuais já estão identificados no laudo aprovado. (`logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:54-59`).

## NOTA

### 1. Conferência dos fundamentos

| Afirmação do aval | Conferência |
|---|---|
| Parada às 13:46 | Confere. `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:3` |
| Inteira verde, 20.944 testes | Confere. `logs/APP-MENSAGENS-MSG-0/inteira_c22/r.rc:1`; `logs/APP-MENSAGENS-MSG-0/inteira_c22/suite.log:9675-9677` |
| Verificador, 0 bloqueios | Confere, com um item de fila. `logs/APP-MENSAGENS-MSG-0/verif_c22/r.md:1` |
| Opus final APROVADO, 0 bloqueios | Confere. `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:1-6` |
| Árvore `0a9fab79beef16ac929359534f32ba719674860f` | Confere com a árvore declarada da c22 no laudo. `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:1-4` |
| `justificativa.py:47` | Confere com a definição de `enviar_justificativa_colaborador`. `app/ponto/services/justificativa.py:47` |
| Lei escritor único | Confere. `CLAUDE.md:26-28`; `bin/disjuntor.py:155` |

A inteira identifica o commit `3224681004ab93a37febd31ca337c57fca838702`, compatível com o commit abreviado do laudo. A identidade criptográfica entre commit, árvore e HEAD da cópia permanece [nao verificado], pois a cópia não contém metadados Git.

### 2. Motivo da recusa do B3

Confere com o motivo registrado. A reprovação anterior da c19 permaneceu armada, e a recusa da c22 foi atribuída à reprovação de outra sessão. (`logs/sessao/disjuntor.log:20706-20707`; `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:3`).

O código exige acesso à ocorrência anterior para a liberação automática. (`bin/disjuntor.py:2068-2086`). A execução exata desse predicado às 13:46 está [nao verificado].

O rearme por Ronald ocorreu às 13:55:04, e o deploy está registrado como concluído às 14:12. (`logs/sessao/disjuntor.log:20813`; `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:2`).

### 3. Portas de envio

| Porta | Chamada |
|---|---|
| App, POST `justificativas/` | `api_justificativas` → `enviar_justificativa_colaborador`, com `porta='justificativa_app'`. `app/api/urls.py:84`; `app/api/views.py:1938-1940` |
| Web por dia | `abrir_justificativa` → `_abrir_justificativa_fluxo` → mesmo serviço, com `porta='justificativa_web'`. `app/ponto/views.py:1575-1592,1618-1641` |
| Web por entrada | Mesmo fluxo web, passando `entrada_pk` ao serviço. `app/ponto/views.py:1618-1641` |

A criação, atualização e vinculação estão centralizadas no serviço. (`app/ponto/services/justificativa.py:150-183`). A aprovação individual, em lote e a materialização retroativa usam `encerrar_chamado_de_origem`. (`app/ponto/services/justificativa.py:405,752`; `app/ponto/views.py:1826`).

### 4. Fatia seguinte e rito de pouso [nao verificado]

- **Junção refeita.** Compatível com a lei da suite por árvore, desde que a inteira e o novo opus certifiquem a junção correspondente. O rearme manual permite nova árvore. (`.claude/skills/raias-e-pouso/SKILL.md:41-45`; `bin/disjuntor.py:2291`).
- **F1 da contagem e docstring.** Cabe como fatia da mesma obra, conforme a classificação de saldo ESTRUTURA confirmada pelo opus. O contrato deve devolver a quantidade efetiva de encerramentos, acertar o leitor do contador e corrigir a docstring, com RED pela porta real. (`app/ponto/services/justificativa.py:204-206,222-229,752-762`; `logs/APP-MENSAGENS-MSG-0/final/laudo_c22.md:42`; `CLAUDE.md:21-23,162-170`). A ocorrência em produção permanece [nao verificado].
- O BACKLOG vivo ainda apresenta a obra como “registrado, nada construído”, embora o pouso e a fatia seguinte estejam registrados no PROXIMO. É pendência de registro. (`app/docs/BACKLOG.md:2708`; `logs/APP-MENSAGENS-MSG-0/PROXIMO.md:1-2`).

A correção do DESENHO deve passar por reconferência conforme o rito do aval conferido. (`CLAUDE.md:221-225`).

## 19/12 14:24 · sessao e0b97eafa803 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado 2 | proximo: medir por sitio e fechar o escopo das portas | onde: app/chamados/juizes.py:2101

OBRA: VINCULO-DE-HOJE-FORA-DO-CENSO  
BASE informada: `e3b107e69bf13fb63ffcf5fb36df95c6291a3f70`. Identidade Git da cópia [nao verificado].

## 1. A lei existente e o censo

Há duas classes de defeito demonstráveis pelo código: seleção temporal do vínculo e autorização de acesso ao colaborador. `app/escala/alimentacao.py:240-298`, `app/colaboradores/mixins.py:238-265`.

As autoridades existentes são:

| Pergunta | Autoridade |
|---|---|
| Qual vínculo responde pelo dia? | `app/escala/alimentacao.py:240-298` |
| O vínculo declarado cobre a data? | `app/escala/alimentacao.py:213-237` |
| Qual vínculo representa a janela do fechamento? | `app/ponto/services/fechamento.py:133-152` |
| Quais eram os marcos do dia? | `app/escala/models.py:1245-1276` |
| Quais colaboradores o solicitante pode acessar? | `app/colaboradores/mixins.py:238-265` |
| O solicitante pode praticar a ação? | `app/colaboradores/mixins.py:322-331` |

**O censo já tem uma lista nominal da dívida.** O `ABERTO` do selo de 27/10 está em `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:203-252`. Seus limites de detecção estão declarados em `:8-28`.

Uma precisão sobre o anexo x_1: o censo dos tomadores da geradora está em `app/escala/tests/test_contract_juiz_escala.py:102-126`. O censo da pergunta 2 procura cópias do predicado de vigência, envolvendo início e fim, em `app/core/censo_pergunta2.py:10-20,70-117`. Consultas secas por `ativa=True` podem escapar dessas duas contagens.

### Sítios com `.first()` e pergunta temporal

**Entrada** abaixo corresponde ao terceiro item da ENTRADA-DE-OBRA, isto é, a possibilidade de corrigir na origem. O segundo item, quantidade de colaboradores, dias e dinheiro exportado errado, permanece [nao verificado] para todos os sítios. `CLAUDE.md:233-238`.

| ID | Sítio | Dia perguntado e efeito demonstrável | Já faz? / Entrada |
|---:|---|---|---|
| 1 | `app/ponto/services/espelho.py:45-51` — `piso_visual` | O drawer pede duas competências e eleva o início à data do vínculo ativo. Pode suprimir dias válidos do vínculo anterior. `app/colaboradores/services/drawer.py:108-135`. | Parcial. Espelho e cartão já protegem a janela pedida em `app/ponto/services/espelho.py:1295-1302`. Cabe no recorte do drawer pela L-037, `app/docs/LEIS.md:87`. |
| 2 | `app/chamados/juizes.py:2090-2117` — `_marco_esperado_da_grade` | `perg.data_evento`. Lê o template ativo diretamente, inclusive ignorando o DNA daquele dia. Pode classificar uma resposta correta como implausível e impedir validação ou materialização. `app/chamados/services/validacao.py:794-820`, `app/chamados/services/materializacao.py:219-223`. | Não. Cabe na origem, perguntando ao vínculo do dia e aos marcos congelados. |
| 3 | `app/colaboradores/views.py:2346-2416` — `agenda_modal_view` | Semana histórica solicitada. Sem ativo, pode exibir “sem escala” apesar de existir vínculo histórico. Com ativo, os métodos já consultam a célula. `app/escala/models.py:1216-1276`, `app/templates/colaboradores/partials/agenda_modal.html:118-133`. | Parcial. Cabe no leitor da semana. |
| 4 | `app/colaboradores/services/calendario.py:382,634-648` — `contexto_calendario` | Janela solicitada. Verifica cobertura das duas pontas, mas pode restringir a foto de folgas ao ativo. A precedência completa as geradoras faltantes sem necessariamente completar a foto. `app/ponto/precedencia.py:380-434`. Quando `trabalha=None`, isso pode alterar a resposta. `app/escala/models.py:1430-1431,1844-1847`. | Parcial. Cabe na alimentação já existente. |
| 5 | `app/escala/services/furos_diarios.py:18-51` — `apurar_colab` | `[ini, min(fim, ontem)]`. A régua suspeita do ativo pode calar toda a janela, inclusive dias de outro vínculo confiável. O escritor pode apagar os `FuroDiario` omitidos. `app/ponto/portas/celula.py:1877-1905`. | Não. Cabe na origem, preservando o predicado da régua de `app/escala/regua_defesa.py:618-631`, com o vínculo do dia. |
| 6 | `app/escala/services/furos_diarios.py:289-321` — `universo_empresa` | Competência da referência solicitada, até o dia anterior. Classifica quem não tem apuração como sem escala, limbo ou suspeita pelo ativo. Há navegação histórica real em `app/relatorios/views.py:1677-1705`. | Parcial. A consulta diária já lê célula. Cabe na origem da classificação. O pendente específico de `sem_dia` está declarado em `:319-321`. |
| 7 | `app/chamados/services/desvio_escala.py:45-99` — `medir_desvio` | Marcos dos últimos 14 dias contra batidas de 84 dias. Pode omitir quem ficou sem ativo ou confrontar amostras de regimes diferentes. O resultado chega ao explicador. `app/chamados/services/explicador.py:200-201`. | Parcial. Marcos já leem DNA. Cabe na escolha da referência e na atribuição da amostra. |
| 8 | `app/escala/services/impacto_troca.py:22-48` | Trecho histórico da troca, limitado a 60 dias. Pode alterar o conjunto de furos anteriores à troca quando falta célula ou ativo. O aviso é consumido em `app/colaboradores/services/vinculo.py:167-177`. | Parcial. A célula existente já prevalece em `app/escala/models.py:1216-1243`. Cabe na origem da comparação. |
| 9 | `app/ponto/management/commands/reconciliar_fantasmas.py:168-194` | Dia do fato do chamado vivo. A escala ativa alimenta diagnóstico textual de completude. A decisão já consulta o núcleo em `:229-240`. | Decisão já faz. O diagnóstico pode divergir. Cabe no leitor; dinheiro errado [nao verificado]. |
| 10 | `app/ponto/management/commands/detectar_intervalo_ausente.py:116-144` | Dias de chamados vivos de intervalo. A ausência de ativo pode impedir a leitura da premissa histórica. `furos_intervalo` já lê a ata em `:29-87`. | Parcial. Cabe no gate de entrada. O cron usa alarme, `app/config/crons.py:533`. |
| 11 | `app/inteligencia/calculadores.py:300-345` — `_calc_escalas_desvio` | Últimos 30 dias até ontem. O filtro por intermitente, a exclusão por ausência de ativo e o rótulo vêm de hoje. | Parcial. A grade e `template_suspeito` já respondem pela célula em `:329-330`. Cabe no gate e no rótulo. |

### Seleções em lote com o mesmo defeito

Esses sítios fazem a seleção equivalente por dicionário ou relacionamento. O `Meta.ordering` do vínculo é `-data_inicio`. Uma compreensão que sobrescreve a chave do colaborador pode acabar conservando o ativo mais antigo quando há múltiplos ativos. `app/escala/models.py:1150`.

| ID | Sítio | Efeito e pergunta | Já faz? / Entrada |
|---:|---|---|---|
| 12 | `app/escala/services/furos_diarios.py:116-157` | `ranking(eixo='template')`: atribui os furos do período aos templates ativos de hoje. Pode multiplicar a contribuição com múltiplos ativos. | Não. Cabe na origem do agrupamento. Chamador real [nao verificado]. |
| 13 | `app/ponto/services/fechamento_lista.py:67-85,135` | Competência selecionada. Coluna escala e indicador sem escala podem refletir hoje. | Prontidão e classificação do TXT já utilizam as autoridades existentes, `:80-98`. Cabe na coluna ou na indicação de sua referência temporal. |
| 14 | `app/escala/management/commands/celulas_contra_o_template.py:25-40` | Células geradas de dias passados contra template ativo. Pode acusar trabalho onde o template atual declara folga. | Não. Cabe na origem do diagnóstico. |
| 15 | `app/escala/services/cadastro_realidade.py:270-327` | C2 compara jornada declarada atual com dias fechados da janela examinada. Pode atribuir o defeito ao template errado. | Parcial. `periodos_do_dia` consulta a geradora, mas ainda consome o template recebido para intervalo. `app/ponto/juiz_batida.py:249-259,375,417,438`. |
| 16 | `app/escala/services/meio_periodo.py:120-219` | Fins de semana dos últimos 60 dias. Atribui a observação ao template e posto atuais. Pode dirigir a correção à escala errada. | Não. Cabe no agrupamento da observação pelo vínculo do dia. |
| 17 | `app/ponto/management/commands/fechar_chamados_meio_periodo.py:44-113` | Dia passado do chamado. Usa override e duração do template ativo para decidir os candidatos a fechamento. | Não. Cabe na seleção do template do fato. Execução manual em produção [nao verificado]. |
| 18 | `app/folha/services/ranking_he.py:130-164` | Competência solicitada. O filtro de ciclo atual pode alterar os colaboradores e a soma de HE exibida. | Não quanto ao filtro. A HE individual permanece lida do fechamento gravado. Cabe na referência da competência. |
| 19 | `app/ponto/services/bordas_realizado.py:54-89` | Dias da janela do vigia. Usa modalidade de intervalo livre do ativo para o realizado histórico. | Parcial. Já existe composição pelo vínculo diário em `app/ponto/services/espelho.py:262-281`. |
| 20 | `app/ponto/services/piso_intervalo.py:18-71` | Janela solicitada. Seleciona modalidade de intervalo e marcos de borda pelo ativo. Pode alterar os pares apontados pelo diagnóstico. | Parcial. O pareamento e o piso já são autoridades existentes. Cabe na alimentação temporal. |

O caso de maior consequência persistida desta família, demonstrável por leitura, é o ID 5. Há dois caminhos até o escritor de furos: a apuração periódica e a reconciliação posterior à alteração de vínculo. `app/escala/services/furos_diarios.py:89-102`, `app/colaboradores/services/pos_vinculo.py:86-93`, `app/ponto/portas/celula.py:1890-1905`. Sua incidência atual e sua posição por quantidade afetada [nao verificado].

### Sítios do inventário antigo que precisam de outro veredito

| Sítio | Veredito pela cópia |
|---|---|
| `app/ponto/portas/regen_exportada.py:225-280` | **Já faz.** Usa `vinculo_cobre_a_data` e monta trechos por vínculo. A pergunta desta porta é sobre o cadastro que regenerará a célula. |
| `app/ponto/services/faltas_de_hoje.py:28-42` | Pergunta explicitamente o dia corrente do vigia. |
| `app/ponto/services/abriu_nao_bateu.py:104-140,182-203` | O chamador utiliza hoje. |
| `app/ponto/services/espelho.py:204-244` | Cabeçalho lê hoje, inclusive ao navegar em competência antiga. `app/ponto/views.py:201-222`. Necessidade de representar outro dia nesse cabeçalho [nao verificado]. |
| `app/folha/views_retrato.py:19-27,89-125` | Junta explicitamente cadastro na hora da exibição. Necessidade de filtro histórico [nao verificado]. |
| `app/holerite/views.py:279-313,552-584` | Leitura de cadastro atual usada nas ações de entrega da competência. Necessidade de filtro histórico [nao verificado]. |
| `app/api/views.py:887-950` | Hoje e próximos 14 dias. |
| `app/colaboradores/views.py:2982-3030` | Disponibilidade de hoje aos próximos sete dias. |
| `app/relatorios/pendencias.py:68-105` | Diagnóstico do regime atual contra o observado, finalidade expressa em `app/escala/regua_defesa.py:118-170`. |
| `app/ponto/worklist.py:54-75` | Posto é rótulo atual. O gap vem da ata, `:11-35`. |
| `app/ponto/management/commands/censo_fase_12x36.py:404-428` | O ramo manual de cura utiliza o ativo ao montar o POST da virada histórica. O cron usa `--lavrar`, `app/config/crons.py:692-693`. Uso do ramo de cura em produção [nao verificado]. |
| `app/relatorios/management/commands/diff_extrato_parcial.py:102-131` | Baseline deliberada de comparação. |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:87-111` | Baseline deliberada de comparação. |

## 2. Porta ENTRADA-DE-OBRA

A regra exige obrigação estrutural, incidência medida e solução na origem. Abaixo de dez colaboradores, sem dinheiro errado já exportado, determina saída simples. `CLAUDE.md:233-238`.

- **Já faz:** há correções completas e parciais identificadas nas tabelas. O caso mais evidente de dívida encerrada é `regen_exportada`. `app/ponto/portas/regen_exportada.py:225-280`.
- **Quanto afeta:** o anexo x_1, reproduzido em `app/docs/BACKLOG.md:1953`, não fornece a incidência dos sítios por colaborador e dia. Colaboradores afetados, dias e dinheiro errado exportado [nao verificado].
- **Cabe na origem:** os leitores diários têm autoridade existente em `app/escala/alimentacao.py:240-298`. A referência do fechamento existe em `app/ponto/services/fechamento.py:133-152`. Nos rótulos, deve-se observar a pergunta efetivamente contratada por cada tela.

**Nenhum novo construtor temporal tem a entrada quantitativa demonstrada.** `CLAUDE.md:233-238`.

As leis L-002, L-020, L-037 e L-099 respondem respectivamente pela autoridade única, pelo DNA congelado, pela janela pedida e pela distinção entre defeito estrutural e dado. `app/docs/LEIS.md:60,71,87,124`. As correções temporais demonstradas dispensam pergunta de lei nova.

## 3. Itens 4 e 5 — acesso entre empresas

**Sim, existem portas reais com quebra de escopo demonstrável pelo código.** O alcance demonstrado é entre empresas do mesmo tenant. A ocorrência de acesso indevido efetivo em produção [nao verificado]. `app/colaboradores/mixins.py:238-265`, `app/config/settings/saas.py:67-78`.

### Item 4 — pendências de disputa

Caminho do pedido até a resposta:

1. A URL chega a `pendencias_disputa`, protegida somente por autenticação. `app/colaboradores/urls.py:85`, `app/colaboradores/views.py:3167-3171`.
2. `coletar()` consulta disputas abertas globalmente. `app/chamados/relatorios_disputa.py:47-52`.
3. A coleta devolve IDs, identificação do colaborador, idade e motivos. `app/chamados/relatorios_disputa.py:55-60`.
4. O template expõe essas informações e o link da gaveta. `app/colaboradores/views.py:3178-3184`, `app/templates/colaboradores/partials/pendencias_disputa.html:4-12`.
5. Ao abrir o link, a gaveta exige a ação e a visibilidade do colaborador. `app/colaboradores/views.py:3105-3114`.

Portanto, **o resumo já contém divulgação fora do escopo, enquanto a gaveta de destino barra o acesso**. A correção cabe na consulta que alimenta o resumo. `app/chamados/relatorios_disputa.py:47-60`.

### Item 5 — portas irmãs

| Porta real | Caminho até a resposta ou escrita |
|---|---|
| Calendário | `app/colaboradores/urls.py:24` → ação e consulta global por PK em `app/colaboradores/views.py:2081-2117` → turnos e retratações em `app/colaboradores/services/calendario.py:357-364` → dados exibidos em `app/templates/colaboradores/partials/_calendario_grade.html:69,141,145`. |
| Regularização | `app/colaboradores/urls.py:87` → permissão de ação e PK global em `app/colaboradores/views.py:3118-3164` → criação de chamado, regularização e itens em `app/chamados/regularizacao_ext.py:234-262`. |
| Fila humana do flip | `app/ponto/urls.py:65` → `app/ponto/views.py:3498-3508` → coleta global de batidas e perguntas em `app/ponto/services/flip_auto.py:31-47,122-158` → nomes, IDs, dias e contadores em `app/templates/ponto/flip_fila.html:6-17`. |
| Resolver dia | `app/ponto/urls.py:58` → consulta global do colaborador em `app/ponto/views.py:3512-3525` → despacho F1A ou veredito em `:3542-3576` → escritores de batida ou ausência em `app/ponto/services/veredito_celula.py:484-507`. |
| Feriado vira trabalho | `app/ponto/urls.py:59` → ação e consulta global por PK em `app/ponto/views.py:3612-3631` → calendário e escritor em `:3641-3654` → persistência e trilha em `app/ponto/portas/celula.py:748-761`. |

Há irmãs imediatamente anteriores ao trecho citado no anexo:

- Detalhe geográfico por batida, com leitura de coordenadas. `app/ponto/views.py:3419-3430`, `app/ponto/presenca.py:108-130`.
- Flip, retratação e desfazer retratação, com consulta global por PK. `app/ponto/views.py:3434-3468`.
- A decisão de par relâmpago já verifica visibilidade na porta. `app/ponto/services/par_relampago_na_lista.py:385-415`.

A autorização de ação, isoladamente, permite que uma supervisão habilitada para regularizar ou editar escalas alcance essas consultas globais. `app/colaboradores/mixins.py:322-331,355-362`.

**A lei de acesso existe.** O precedente explícito da gaveta exige `ver_cadastro` e `get_colaboradores_visiveis`. `app/docs/RELATO.md:1197`, `app/colaboradores/views.py:3105-3114`.

Também existem `get_postos_visiveis`, que responde pelo recorte de postos, e `empresas_visiveis`, que responde pelo universo de empresas dos filtros de UI. `app/colaboradores/mixins.py:200-235`, `app/colaboradores/queries.py:78-87`. Para as portas examinadas, a autoridade diretamente aplicável ao objeto solicitado é `get_colaboradores_visiveis`.

## 4. Sonda de leitura

A sonda abaixo usa as janelas das empresas e a autoridade diária real. Nos sítios de cálculo agregado, conta divergências nas entradas que alimentam os diagnósticos. Nos sítios em que é possível comparar diretamente a resposta, estreita a contagem ao efeito observado pela função real. `app/ponto/janelas.py:66-75`, `app/escala/alimentacao.py:346-370`, `CLAUDE.md:29-30`.

Saída por linha: `ID_SITIO COMP N_COLABS N_DIA_COLABS IDS...`.

O ID `90` acrescenta a população potencialmente exposta pelo resumo de disputas, usando os dias dos fatos associados às disputas fora do escopo. Acessos efetivamente realizados dependem de logs [nao verificado].

Executar no shell Django do tenant pretendido. A transação é explicitamente de leitura. Execução da sonda e resultados [nao verificado].

```python
import datetime as dt
import logging
from collections import defaultdict

from django.db import connection, transaction
from django.utils import timezone
from django.contrib.auth import get_user_model

from colaboradores.models import Colaborador
from colaboradores.mixins import get_colaboradores_visiveis
from colaboradores.queries import colaboradores_em_operacao
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.catalogo.motor import VIVOS
from chamados.juizes import (
    dia_do_fato, _marco_faltante, _marco_esperado_da_grade,
    ausencia_parcial_cobra_o_resto,
)
from chamados.relatorios_disputa import coletar
from chamados.services.desvio_escala import (
    medir_desvio, _batidas_do_periodo, _marcos_min,
)
from core.constants import isento_ponto
from core.feriados import feriados_do_colab
from escala.models import EscalaColaborador, AgendaDia, FuroDiario
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, folgas_do_periodo,
    vinculos_dos_dias, vinculo_cobre_a_data,
)
from escala.regua_defesa import rotulo_regua_para_espelho
from escala.services.leitor_celula import grade_da_celula
from escala.services.furos_diarios import apurar_colab, _furos_do_dia
from escala.services.impacto_troca import _trabalhados, JANELA
from escala.services.meio_periodo import _jornada_min, CICLOS_SEM_DIA_DA_SEMANA
from ponto.janelas import janela_fechamento, janela_atual, janela_anterior
from ponto.services.espelho import piso_visual
from ponto.services.fechamento import (
    universo_da_competencia, vinculo_de_referencia,
)
from ponto.precedencia import fatos_do_periodo
from ponto.models import FechamentoMensal
from ponto.juiz_batida import periodos_do_dia
from ponto.propositor import template_suspeito
from ponto.turnos import dias_das_batidas_identificadas, turnos_do_colab
from ponto.management.commands.reconciliar_fantasmas import (
    MODULOS_ALVO, _completude,
)
from ponto.management.commands.detectar_intervalo_ausente import (
    MODULO_ORIGEM, furos_intervalo, premissa_morta, FATO_FURO_INTERVALO,
)
from ponto.management.commands.fechar_chamados_meio_periodo import MODULOS
from ponto.supra_juiz import perguntas_que_seguram_csf

logging.disable(logging.CRITICAL)
hoje = timezone.localdate()
um = dt.timedelta(days=1)


def dias(ini, fim):
    return (ini + i * um for i in range(max(0, (fim - ini).days + 1)))


def pk(ec):
    return getattr(ec, 'pk', None)


def tipo(ec):
    return ec.tipo_escala if ec else None


def ciclo(ec):
    return getattr(tipo(ec), 'tipo_ciclo', None)


def marcos(ec, d):
    return ec.marcos_do_dia(d) if ec else (None,) * 4


def agenda_prevista(ec, d):
    trabalho = ec.eh_dia_trabalho(d) if ec else None
    return trabalho, marcos(ec, d)[:2] if trabalho else (None, None)


def marco_para_comparacao(p, ec, d, t):
    hi, hf, hii, hfi = marcos(ec, d)
    if p.motivo == 'intervalo_saida':
        alvo = hii or hf
    elif p.motivo == 'intervalo_volta':
        alvo = hfi or hi
    else:
 

[truncado em 20000 de 39364 caracteres]

## 19/12 14:21 · sessao 202a095ae2a7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: reduzir a f23 aos bloqueios vivos e conferir x_4/x_5 | onde: app/ponto/services/fechamento.py:2073

**BASE:** e3b107e69bf13fb63ffcf5fb36df95c6291a3f70, conforme informado. Hash Git [nao verificado].

O dado recebido termina durante o hunk de `test_cartorio_adiamento.py`. O restante de x_3 e as listas x_4/x_5 estão [nao verificado]. Portanto, a classificação cobre os 52 arquivos visíveis, com briefs condicionados à conferência das interseções.

## 1. Os sete bloqueios

| Bloqueio da f23 | Situação na main atual | Evidência |
|---|---|---|
| 1. Invalidação da 09 guardada | **Respondido.** | `invalidar_fechamento` consulta a guarda antes de executar o UPDATE. `app/ponto/services/fechamento.py:2073` |
| 2. Fixture dos 12 erros de trava | **Aberto.** | A fixture continua criando colaboradores com matrícula automática, que adquire a trava de Colaborador. `app/ponto/tests/test_contract_competencia_lavrada.py:31`, `app/colaboradores/models.py:427` |
| 3. Abertura da lavra por motivo, M01–03 | **Aberto no selo.** | A guarda e a trilha existem, mas o teste ainda inspeciona o fonte. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:444`, `app/ponto/tests/test_contract_competencia_lavrada.py:118` |
| 4. FURO4, foto e aviso, M04 | **Aberto.** | A montagem usa faltas atuais, o leitor fixa 8792 e falta o aviso nas duas portas da ausência. `app/folha/export.py:851`, `app/folha/services/vigia_txt.py:91`, `app/ponto/services/ausencia.py:744`, `app/ponto/services/ausencia.py:1326` |
| 5. Callback robusto, M05 | **Aberto no Cartório.** | O BACKLOG registra encerramento, mas a chamada continua com `robust=True`. `app/docs/BACKLOG.md:2547`, `app/ponto/services/cartorio.py:2444` |
| 6. Precedência depois do veto, M06 | **Respondido em código.** | A publicação depende da ausência de veto da lavra. Há teste comportamental correspondente. `app/ponto/services/cartorio.py:2496`, `app/ponto/tests/test_cartorio_c13_sem_banco.py:76` |
| 7. Certificação integral | **Aberto.** | PostgreSQL, concorrência, migração, RED-CERTO, mutantes, sombra e opus sobre esta base [nao verificado]. |

### Decisões sobre os bloqueios

**DECIDIDO PELA LEI L-113 × DINHEIRO 2 e PREVISTO-DOIS-INVALIDADORES-1812-2316:** a cura da invalidação já pertence à porta central de fechamento e está implementada. A causa dos 14 FAILs relatados na f22 foi removida para a competência previamente guardada. Reexecução dos 14 casos [nao verificado]. `app/docs/LEIS.md:161`, `app/docs/CORTES.md:795`, `app/ponto/services/fechamento.py:2073`

O teste atual da PREVISTO compara a linha completa do mensal e cobre a competência guardada, outra empresa sem TXT e outubro. Esta prova deve servir ao novo teste integrado do FURO4, pois o hash individual exclui os carimbos de frescor. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:122`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145`, `app/ponto/portas/regen_exportada.py:35`

A corrida da primeira entrega e da transferência de empresa tem destino expresso no saldo da PREVISTO, condicionado a caso real medido. `app/docs/CORTES.md:795`, `app/docs/BACKLOG.md:1537`

**Resultado:** dois bloqueios respondidos em código, três pendências de construção da própria obra, uma pendência do Cartório e uma de certificação. `app/ponto/services/fechamento.py:2073`, `app/ponto/services/cartorio.py:2444`, `app/ponto/services/cartorio.py:2496`, `app/docs/BACKLOG.md:2546` — certificação [nao verificado].

## 2. Rebase dos arquivos de x_3

Legenda:

- **A** — alteração ainda cabe no corpo atual.
- **R** — hunk precisa ser refeito sobre a main.
- **J** — comportamento já presente.
- **N** — arquivo novo no diff.

Classificação por leitura dos corpos. Aplicação literal do patch [nao verificado].

### API, Chamados e Colaboradores

| Arquivo | Situação e fundamento |
|---|---|
| `app/api/views.py` | **A.** Ainda calcula `ja_respondida` antes do escritor e traduz recusas em 400. `app/api/views.py:2577`, `app/api/views.py:2583` |
| `app/chamados/fcm_utils.py` | **A.** Parâmetro de propagação de erros ausente. `app/chamados/fcm_utils.py:49`, `app/chamados/fcm_utils.py:89` |
| `app/chamados/models.py` | **A/R.** Migração da guarda K6 para K10 cabe. Refazer `_nascer`, preservando releitura dos donos e veto por desligamento incorporados. `app/chamados/models.py:405`, `app/chamados/models.py:3497` |
| `app/chamados/services/cobranca.py` | **A/R.** Notas de envio e leitura consistente no atomic ainda cabem. Refazer `_calados`, considerando também o contador sem canal. `app/chamados/services/cobranca.py:83`, `app/chamados/services/cobranca.py:164`, `app/chamados/services/cobranca.py:247` |
| `app/chamados/services/cobranca_folha.py` | **A.** Continua consultando exportação. `app/chamados/services/cobranca_folha.py:46`, `app/chamados/services/cobranca_folha.py:68` |
| `app/chamados/services/declaracao_texto.py` | **R.** A trava do ato mudou e as entradas ganharam guardas de desligamento. `app/chamados/services/declaracao_texto.py:294`, `app/chamados/services/declaracao_texto.py:376`, `app/chamados/services/declaracao_texto.py:696` |
| `app/chamados/services/disputa_emissao.py` | **R.** Incorporar K10 e o veto de destino à ordem e à releitura atuais. `app/chamados/services/disputa_emissao.py:575`, `app/chamados/services/disputa_emissao.py:1098`, `app/chamados/services/disputa_emissao.py:1636` |
| `app/chamados/services/fio.py` | **A/R.** Lista DP e veto de reúso por pagamento ainda cabem. Refazer a costura sobre a nova releitura do dono. `app/chamados/services/fio.py:298`, `app/chamados/services/fio.py:1047`, `app/chamados/services/fio.py:1403`, `app/chamados/services/fio.py:1645` |
| `app/chamados/services/painel.py` | **A.** Continua usando o prefixo amplo de cobrança. `app/chamados/services/painel.py:355` |
| `app/chamados/services/pergunta_no_app.py` | **A.** Partição ainda desconhece o destino das ressuscitadas. `app/chamados/services/pergunta_no_app.py:79`, `app/chamados/services/pergunta_no_app.py:106` |
| `app/chamados/services/relavra_via.py` | **R.** Descarimbo passou a trabalhar com foto, trava dos dois donos e releitura de pertencimento. `app/chamados/services/relavra_via.py:210`, `app/chamados/services/relavra_via.py:259` |
| `app/chamados/services/tarefa_do_dia.py` | **A/R/J.** Destinos e K10 ausentes. Refazer integração com a carga atual. Suporte ao fragmento já existe, com endereço estruturado e URL produzida na leitura. `app/chamados/services/tarefa_do_dia.py:150`, `app/chamados/services/tarefa_do_dia.py:608`, `app/chamados/services/tarefa_do_dia.py:673`, `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1176` |
| `app/chamados/services/verbos.py` | **A.** Filtro amplo de notas permanece. `app/chamados/services/verbos.py:287` |
| `app/chamados/services/vigia_fio.py` | **A.** Classificação dos carimbos ainda usa K6. `app/chamados/services/vigia_fio.py:805`, `app/chamados/services/vigia_fio.py:835` |
| `app/chamados/views.py` | **A.** Resposta HTML ainda calcula o estado anterior antes do escritor. `app/chamados/views.py:1313` |
| `app/colaboradores/views.py` | **A/R.** Permissão para a rota administrativa cabe. Adaptar à autoridade atual do endereço do retrato. `app/colaboradores/views.py:994`, `app/chamados/services/tarefa_do_dia.py:1150` |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py` | **A.** Caso da marca externa e referência ao juiz ainda cabem. `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:84`, `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157` |
| `app/chamados/tests/test_competencia_paga_cartorio.py` | **N/R.** Reaproveitar casos, adaptando à nova ordem de travas e ao Cartório atual. `app/ponto/services/cartorio.py:2435`, `app/chamados/services/relavra_via.py:210` |
| `app/chamados/tests/test_competencia_paga_f7_fila.py` | **N/R.** Adaptar as provas ao contrato estruturado de endereço e às portas atuais de cobrança. `app/chamados/services/tarefa_do_dia.py:1164`, `app/chamados/views_cobrar.py:24` |
| `app/chamados/tests/test_declaracao_texto.py` | **A/R.** Casos novos válidos, com adaptação à trava atual. `app/chamados/tests/test_declaracao_texto.py:117`, `app/chamados/services/declaracao_texto.py:294` |
| `app/chamados/tests/test_e1_v15d.py` | **A.** Substituir mock de K6 pela entrega real e acrescentar marca e concorrência. `app/chamados/tests/test_e1_v15d.py:122` |
| `app/chamados/tests/test_e3_c8b_sem_banco.py` | **A.** Atualizar carga e prova de custo do lote. `app/chamados/tests/test_e3_c8b_sem_banco.py:478` |
| `app/chamados/tests/test_e4c_f5_voltaB_sitios.py` | **A/R.** Prova comportamental e rollback ainda cabem, adaptando fixtures às novas travas. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:83`, `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:204` |
| `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py` | **A.** Inserir casos de destino DP e silêncio administrativo. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:58` |
| `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py` | **R.** Reconciliar a foto esperada com o contrato atual de endereço. `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:154`, `app/chamados/services/tarefa_do_dia.py:908` |
| `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py` | **A/R.** Matrículas e casos de K10 reaproveitáveis. Refazer provas de ordem e custo considerando os dois donos. `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:39`, `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:207`, `app/chamados/services/relavra_via.py:210` |
| `app/chamados/tests/test_o261e_f1_porta_encerramento.py` | **A.** Entrega real e separação dos atos da fixture ainda cabem. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:113`, `app/chamados/tests/test_o261e_f1_porta_encerramento.py:377` |

### Core, Comunicados e Folha

| Arquivo | Situação e fundamento |
|---|---|
| `app/comunicados/services.py` | **A.** Tratamento legado de exceções permanece. `app/comunicados/services.py:85` |
| `app/core/censo_escritas.py` | **A.** Inferência específica de escrita por ModelAdmin ausente. `app/core/censo_escritas.py:501`, `app/core/censo_escritas.py:560`, `app/core/censo_escritas.py:614` |
| `app/core/contratos_estruturais.py` | **A.** Matriz ainda descreve K9 como K6 mais holerite. `app/core/contratos_estruturais.py:365` |
| `app/core/juizes.py` | **A.** K10 autorizado e ainda ausente do registro. `app/core/juizes.py:188`, `app/core/juizes.py:362`, `app/docs/PROMPTS.md:2328` |
| `app/core/portas.py` | **A.** Falta entidade e porta da marca. `app/core/portas.py:74`, `app/core/portas.py:510` |
| `app/folha/admin.py` | **A.** Arquivo ainda vazio de registros de admin. `app/folha/admin.py:1` |
| `app/folha/models.py` | **A.** Cadastro da marca ausente entre RubricaDominio e ExportacaoDominio. `app/folha/models.py:46`, `app/folha/models.py:75` |
| `app/folha/migrations/0014_competenciapagaforadosistema.py` | **N.** Dependência 0013 disponível. Migração executada [nao verificado]. `app/folha/migrations/0013_retrato_lavrado_em_help_text_e3r3.py:6` |
| `app/folha/services/competencia_paga.py` | **N.** K6 e trava de Empresa existentes para a composição autorizada. `app/folha/export.py:599`, `app/folha/export.py:668` |
| `app/folha/management/commands/carregar_competencias_pagas.py` | **N.** Corte histórico vigente. `app/docs/PROMPTS.md:2416` |
| `app/folha/export.py` | **A/R.** Parser, prova da foto e K9 ainda precisam da alteração. Reencaixar montagem e classificação preservando os crivos atuais. `app/folha/export.py:215`, `app/folha/export.py:709`, `app/folha/export.py:743`, `app/folha/export.py:851`, `app/folha/export.py:879`, `app/folha/export.py:1148` |
| `app/folha/services/vigia_txt.py` | **A.** Parser fixa 8792, Q1 relê a exportação e Q2 confere apenas hash. `app/folha/services/vigia_txt.py:53`, `app/folha/services/vigia_txt.py:91`, `app/folha/services/vigia_txt.py:228`, `app/folha/services/vigia_txt.py:312` |
| `app/folha/tests/test_chokepoint_folha_gate.py` | **A.** Inserir entidade e respectivos mutantes do escritor. `app/folha/tests/test_chokepoint_folha_gate.py:28`, `app/folha/tests/test_chokepoint_folha_gate.py:56` |
| `app/folha/tests/test_competencia_ja_paga.py` | **N/R.** Separar provas do cadastro e FURO4 das provas integradas que exigem rebase das portas. `app/ponto/services/ausencia.py:706`, `app/ponto/portas/celula.py:872`, `app/ponto/services/cartorio.py:2435` |
| `app/folha/tests/test_competencia_paga_f22_txt_sem_banco.py` | **N.** Apoio de leitura do fonte disponível. `app/chamados/tests/e4_apoio.py:52` |
| `app/folha/tests/test_k6_competencia_entregue.py` | **A.** Acrescentar controles de K9 e marca isolada. `app/folha/tests/test_k6_competencia_entregue.py:58` |
| `app/folha/tests/test_l113_a0b_vigia_do_txt.py` | **A.** Novos casos de Q1 e Q2 cabem. `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380`, `app/folha/tests/test_l113_a0b_vigia_do_txt.py:413` |

### Ponto

| Arquivo | Situação e fundamento |
|---|---|
| `app/ponto/management/commands/celula_veredito_velho.py` | **A.** Lote ainda ordena colaboradores sem adquirir antes as Empresas. `app/ponto/management/commands/celula_veredito_velho.py:159` |
| `app/ponto/management/commands/gerar_celulas.py` | **A.** Universo e frase da lavra ainda contemplam TXT e holerite. `app/ponto/management/commands/gerar_celulas.py:135`, `app/ponto/management/commands/gerar_celulas.py:192` |
| `app/ponto/portas/celula.py` | **R.** A troca e a permuta já adquirem Colaborador antes das edições. Inserir a trava de Empresa conforme a f23 criaria inversão. Preservar também o outbox atual. `app/ponto/portas/celula.py:410`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:1160` |
| `app/ponto/services/ausencia.py` | **R.** Inserir aviso nos atos atuais, preservando o insumo lido dentro do atomic. A invalidação já está protegida na origem. `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1326`, `app/ponto/services/fechamento.py:2073` |
| `app/ponto/services/cartorio.py` | **R/J.** Ordem e adiamento precisam de rebase pelo dono. Precedência após veto já respondida. `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:2444`, `app/ponto/services/cartorio.py:2496` |
| `app/ponto/services/fechamento.py` | **A.** Hunk do marco `paga` cabe. Preservar a guarda atual dos invalidadores. `app/ponto/services/fechamento.py:1914`, `app/ponto/services/fechamento.py:2073` |
| `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py` | **A.** Selo adicional de retorno do veto e preservação do gravado cabe. `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:203`, `app/ponto/services/fechamento.py:1619` |
| `app/ponto/tests/test_cartorio_adiamento.py` | **R.** Apenas início do hunk recebido. O teste atual recebe `robust` e descarta a informação. `app/ponto/tests/test_cartorio_adiamento.py:42`. Restante [nao verificado]. |

### Dois cuidados indispensáveis no rebase

1. **Ordem da lavra.** A aquisição indiscriminada da Empresa para toda regeneração prevista pela f23 conflita com a restrição posterior de escala. A solução deve respeitar a porta e o outbox atuais. `app/docs/PROMPTS.md:3574`, `app/ponto/portas/celula.py:410`

2. **Destino das ressuscitadas.** A lei distingue paga → lista DP, silêncio decidido em aberta → admin e sem ato → colaborador. O hunk de `_calados` ainda permite contar uma pessoa retirada da fila no indicador sem canal. A prova precisa cobrir esse consumidor e o controle com outra pergunta efetivamente pendente. `app/docs/CORTES.md:653`, `app/docs/PROMPTS.md:2472`, `app/chamados/services/cobranca.py:247`, `app/chamados/services/cobranca.py:276`

## 3. Fatias independentes

A ausência de interseção com x_4/x_5 está [nao verificado]. Há três recortes com independência funcional identificável.

| Fatia | Fundamento |
|---|---|
| Fixture e selo da lavra | A porta de produção já implementa o veto e a trilha. A alteração pode concentrar-se no teste existente. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:444` |
| Cadastro e K10 | A construção lateral de cadastro, juiz e RED está expressamente registrada. A migração completa dos consumidores é condição do pouso. `app/docs/BACKLOG.md:2546`, `app/docs/CORTES.md:636` |
| FURO4 | Foto, emissão, vigia e aviso dependem de K6, da guarda e das portas existentes. Constituem uma entrega funcional independente do cadastro de pagamento externo. `app/docs/PROMPTS.md:3341`, `app/folha/export.py:668`, `app/ponto/services/fechamento.py:1932` |

A **fatia FURO4** é a candidata de produto mais autocontida após a PREVISTO responder à invalidação. `app/ponto/services/fechamento.py:2073`, `app/docs/PROMPTS.md:3341`

### Brief 1 — FURO4

```markdown
OBRA: COMPETENCIA-PAGA-UM-JUIZ — fatia FURO4
BASE: e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
Condição de despacho: interseção com x_4/x_5 [nao verificado].

ARQUIVOS:
- app/folha/export.py
- app/folha/services/vigia_txt.py
- app/ponto/services/ausencia.py
- app/folha/tests/test_competencia_ja_paga.py
- app/folha/tests/test_competencia_paga_f22_txt_sem_banco.py
- app/folha/tests/test_l113_a0b_vigia_do_txt.py

A REGRA
Em competência guardada, o TXT lê as faltas congeladas. Uma ausência
criada ou aprovada em competência entregue persiste e avisa ao DP
com as faltas entregues e as apuradas.
app/docs/PROMPTS.md:3341
app/docs/LEIS.md:161

O QUE MUDA
- Ler registros 10/11 da foto vigente, incluindo rubrica de falta
  configurada diferente de 8792.
- Montagem e homologação consultam a mesma fonte de faltas congeladas.
- Q1 trabalha sobre a mesma foto, Q2 confere conteúdo/hash/contagem.
- Nas portas atuais de criação e aprovação, emitir o aviso pela
  escrita de Pauta existente.
- Quando a foto é inconferível, informar indeterminação no aviso e
  recusar a emissão guardada que dependeria dessa foto.
app/folha/export.py:215
app/folha/export.py:851
app/folha/export.py:1181
app/folha/services/vigia_txt.py:91
app/ponto/services/ausencia.py:706
app/ponto/services/ausencia.py:1326
app/pautas/services.py:176

FORA
K10, cadastro externo, fila de ressuscitadas, Cartório e edição
da guarda. Aviso na tela Decidir o dia pertence à RESOLVER.
app/docs/PROMPTS.md:3341
app/docs/CORTES.md:795

TESTES [nao verificado]
- RED por montar_linhas_export e classificar_export: foto contém
  uma falta, apuração atual contém duas. Em guardada, emitir uma.
- RED por criar_ausencia e decidir: ausência persiste e cada ato
  produz exatamente um aviso com suas duas contagens.
- Repetir com 8792/8793, matrícula não numérica, foto legada,
  data impossível, truncamento, hash e contagem divergentes.
- Provar zero UPDATE/INSERT/DELETE sobre FechamentoMensal e
  ExportacaoDominio nos atos guardados. Comparar a linha completa,
  conteúdo e hash.
- RED de Q1 com troca de exportação durante a varredura.
- RED de Q2 com divergência apenas na contagem.
- Mutantes: fixar 8792, consultar faltas atuais, omitir cada aviso,
  ignorar hash ou total de linhas.
app/ponto/tests/test_previsto_zerado_sem_guarda.py:122
app/folha/tests/test_l113_a0b_vigia_do_txt.py:380
app/folha/tests/test_l113_a0b_vigia_do_txt.py:413

leitores: app/folha/export.py:668 app/folha/export.py:802 app/folha/export.py:879 app/folha/export.py:1164 app/folha/services/vigia_txt.py:53 app/folha/services/vigia_txt.py:207 app/folha/services/vigia_txt.py:287
escritores: app/folha/models.py:174 app/ponto/services/ausencia.py:706 app/ponto/services/ausencia.py:1326 app/pautas/services.py:176 app/ponto/services/fechamento.py:2034

perguntas de lei: 0

DECISOES:
- D1. Preservar a guarda já implementada nos invalidadores.
  app/ponto/services/fechamento.py:2073
- D2. K6 fornece a foto e a guarda existente define sua aplicação.
  app/folha/export.py:668 app/ponto/services/fechamento.py:1932
- D3. Aviso simples pela porta de pauta já existente.
  app/docs/PROMPTS.md:3341 app/pautas/services.py:176

LEI-AKITA: origem=folha/export.py, testemunha=TXT vigente e Pauta DP,
RED=montagem/ausência/Q1/Q2, quem-mais

[truncado em 20000 de 26060 caracteres]

## 19/12 14:19 · sessao 73f48a31143f · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | proximo: construir F1 e resolver uma pergunta de lei sobre origem encerrada | onde: app/ponto/services/justificativa.py:752

**Duas fatias.** A F1 é uma correção de contrato e contagem com lei suficiente. A segunda altera o alcance da aprovação e ainda depende de decisão de lei. `app/ponto/services/justificativa.py:222-229,752-760`, `app/docs/LEIS.md:60,65`, `app/docs/BACKLOG.md:1235`.

## 1. F1 — retorno do encerramento

### Censo dos chamadores de produção

| Chamador | O que conta ou mostra hoje | Contrato correto |
|---|---|---|
| Aprovação individual | Ignora o retorno. Exibe a aprovação da J e eventuais avisos. | Continua ignorando a quantidade. `app/ponto/services/justificativa.py:405,444-447` |
| Aprovação em lote | Ignora o retorno. Incrementa `aprovadas` uma vez por J processada. | Continua contando justificativas. `app/ponto/views.py:1826-1845` |
| Materialização retroativa | Acrescenta um ao contador se o retorno for verdadeiro. | Soma a quantidade efetiva de encerramentos devolvida pela função. `app/ponto/services/justificativa.py:752-753` |

A materialização é o **único consumidor direto do valor retornado**. Seu contador alimenta três testemunhas.

- Descrição da auditoria `mat_saida_retro`. `app/ponto/services/justificativa.py:755-759`.
- Campo `valor_depois.chamados_fechados`. `app/ponto/services/justificativa.py:760`.
- Mensagem apresentada tanto pela materialização retroativa quanto pelo Resolver dia. `app/ponto/services/justificativa.py:762`, `app/ponto/views.py:3320-3325`, `app/ponto/services/veredito_celula.py:345-346`, `app/ponto/views.py:3549-3552`.

### Contrato correto

O retorno deve ser um inteiro correspondente à quantidade de retratações efetivamente realizadas pela função.

| Caso | Retorno correto |
|---|---:|
| J não aprovada, origem inexistente ou ausente | 0 |
| Origem viva encerrada, nenhuma cobrança adicional encerrada | 1 |
| Envelope encerrado anteriormente, uma cobrança relacionada encerrada agora | 1 |
| Envelope vivo e duas cobranças relacionadas encerrados agora | 3 |
| Todos os alvos retidos ou anteriormente encerrados | 0 |

Fundamento dos casos: `app/ponto/services/justificativa.py:207-229`, `app/chamados/reconciliador.py:593-606`.

A autoridade para contabilizar cada sucesso continua sendo o retorno de `retratar`. A materialização soma esse número ao contador da cascata existente. `app/chamados/reconciliador.py:673-677`, `app/ponto/services/justificativa.py:737-753`.

O contraexemplo de x_1 é consistente com o código. O dia canônico pode vir da célula enquanto a cascata consulta `contexto_json.data_turno`. Assim, uma cobrança pode escapar da cascata e ser encerrada pelo laço ampliado junto com o envelope. Hoje dois sucessos produzem um único `True`. `app/chamados/juizes.py:90-103`, `app/ponto/services/justificativa.py:222-244,752-753`.

A incidência integral desse caso em produção está [nao verificado].

## 2. Origem em cobrança já encerrada

### O que nasce e por onde

O reenvio conserva a origem histórica preenchida e vincula o chamado selecionado à mesma J pendente. `app/ponto/services/justificativa.py:139-144,154-183`.

| Situação no reenvio | Resultado |
|---|---|
| Nenhuma cobrança viva do dia | Abre ou reutiliza envelope `justificativa_colab`. `app/ponto/services/justificativa.py:89-124` |
| Cobrança viva do dia | Seleciona a cobrança e estabelece o ponteiro para J. `app/ponto/services/justificativa.py:29-40,178-183` |

As três portas de envio chegam ao serviço comum. `app/api/views.py:1938-1944`, `app/ponto/views.py:1617-1648`.

A nova cobrança pode ter sido produzida pelo alertador de turno aberto ou pela emissão de batida ausente, inclusive pelo cartório. `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/chamados/reconciliador.py:1209-1221`, `app/ponto/services/cartorio.py:2119,2163,2227`.

Os R13 já caracterizam essas alternativas nas três portas e nos quatro estados terminais da origem. A prova termina no reenvio. `app/ponto/tests/test_envio_justificativa_unico.py:350-475`.

### O que acontece na aprovação

A função encontra a origem terminal, pula sua retratação e também pula o laço adicional, pois o módulo da origem histórica é uma cobrança. `app/ponto/services/justificativa.py:222-229`.

- **Envelope novo:** permanece vivo pelos caminhos de encerramento examinados. Está fora dos módulos da cascata e do catálogo de premissas do reconciliador reativo. `app/ponto/services/justificativa.py:237,752`, `app/chamados/catalogo/premissa.py:46-68`.
- **Cobrança nova:** pode permanecer viva após aprovação individual ou em lote sem geração de saída. Na ausência de célula, o julgamento disparado pelo save da J também não atua. `app/ponto/services/justificativa.py:393-406`, `app/ponto/views.py:1781-1826`, `app/ponto/signals.py:197-204`, `app/ponto/services/cartorio.py:2427-2429`.
- Com geração de saída, a cobrança pode ser retratada pelo reconciliador acionado pela batida. Na materialização retroativa, pode também ser encerrada pela cascata conforme seu contexto. `app/ponto/signals.py:245-254`, `app/chamados/reconciliador.py:1900-1918`, `app/ponto/services/justificativa.py:232-244,737-748`.

O dado fornecido em x_2 identifica 171 pendentes expostas em 57 colaboradores. Quantas aprovações efetivamente deixaram envelopes ou cobranças vivos está [nao verificado].

### A lei escrita responde?

Leis e cortes candidatos examinados:

| Candidato | Resposta e limite |
|---|---|
| JUSTIFICATIVA-ENCERRA-ORIGEM | A aprovação encerra o chamado de origem pela porta canônica, dentro do atomic. O caso escrito alcança a origem histórica. `app/docs/BACKLOG.md:1235`, `app/ponto/services/justificativa.py:190-201` |
| L-001, L-002, L-007 e L-061 | Determinam autoridade única, leitores da mesma fonte e escritor canônico. O alcance da aprovação permanece indefinido. `app/docs/LEIS.md:59-60,65,97` |
| L-088 e L-125 | Distinguem furo de falta e exigem lastro para encerramento de cluster. O caso envolve novos vínculos de J. `app/docs/LEIS.md:122,148` |
| L-129 e L-130 | Regem responsabilidade e resposta das perguntas. O alcance da aprovação sobre chamados adicionais permanece indefinido. `app/docs/LEIS.md:151,153` |
| SELO-FECHAR3-QUEM-SOBREVIVE | Elege o sobrevivente na deduplicação da cobertura. A decisão posterior da J é outro ato. `app/docs/CORTES.md:547` |
| JUSTIFICATIVA-PAGA-O-PERIODO-B e JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | Definem efeitos da J sobre período e pagamento. `app/docs/CORTES.md:542,621` |
| DESLIGAMENTO-ENCERRA-PERGUNTA-RESPONDIDA | Protege a resposta pendente no desligamento. `app/docs/CORTES.md:548` |
| LU-16 | Exige fato na célula para fechamento, independentemente do silêncio. O alcance por vínculo da J permanece indefinido. `app/docs/CORTES.md:613` |
| CORTE-CADERNO-1330-1-CHAMADO-SEM-PERGUNTA | Determina encerramento pelo evento que resolve o caso, com trilha. Falta determinar quais chamados adicionais têm seu caso resolvido pela aprovação dessa J. `app/docs/CORTES.md:676` |
| CORTE-CADERNO-1330-2-MOTIVO-NOVO-REABRE | Determina reabertura da discussão original quando surge motivo novo. Trata de outro ato. `app/docs/CORTES.md:677` |
| LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306 | Define o ato humano de resolver o dia. `app/docs/CORTES.md:694` |
| ORFAS-VOLTOU-REABRE-1812-1410 | Define destino de perguntas órfãs e encerramento das perguntas sem resposta cujo dia foi resolvido. `app/docs/CORTES.md:764-766` |
| APP-AVISOS-E-CHAMADOS-1912-0955 | Exige vinculação de mensagens e cobranças na entrada das fases MSG-2/3. O encerramento após aprovação segue indefinido. `app/docs/CORTES.md:803-807` |

Há uma distinção importante. O coletor existente já responde que a premissa da cobrança apontando para J aprovada está regularizada. Isso estabelece sua elegibilidade para retratação, enquanto o alcance obrigatório do ato de aprovação permanece em aberto. `app/chamados/models.py:1353-1368`, `app/ponto/services/justificativa.py:222-229`.

**LEI FALTA: quando a origem histórica de uma J já é uma cobrança encerrada, a aprovação deve também encerrar o envelope e/ou a nova cobrança viva vinculada à mesma J, preservando as guardas existentes da retratação?** `app/ponto/services/justificativa.py:163-183,207-229`.

## 3. BRIEF — F1 pronta para construtor

```markdown
OBRA: APP-MENSAGENS-MSG-0 — complemento F1 de x_1

BASE: e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
(hash informado; identidade Git da cópia [nao verificado])

ARQUIVOS
- app/ponto/services/justificativa.py
- app/ponto/tests/test_materializar_saida_caracterizacao.py
- app/ponto/tests/test_resolver_f1a.py

A REGRA
Cada encerramento efetivo acrescenta uma unidade ao retorno.
Contador, mensagem e trilha leem o mesmo resultado.
L-002 e L-007 (app/docs/LEIS.md:60,65).

Caso: envelope vivo e cobrança viva ligada à mesma J,
ambos encerrados no fecho ampliado. O retorno é 2.
(app/ponto/services/justificativa.py:222-229).

O QUE MUDA
- encerrar_chamado_de_origem devolve int, de 0 a N.
  Cada retratar bem-sucedido soma 1.
  (app/ponto/services/justificativa.py:207-229).
- Corrigir a docstring, inclusive o caso de envelope
  anteriormente encerrado com cobrança elegível viva.
  (app/ponto/services/justificativa.py:189-206).
- Materialização soma diretamente o inteiro ao contador
  existente da cascata.
  (app/ponto/services/justificativa.py:739-753).
- Adequar o dublê do Resolver ao contrato inteiro.
  (app/ponto/tests/test_resolver_f1a.py:165-169).

FORA
- Alcance da aprovação para origem em cobrança encerrada
  e origem de outro módulo (app/ponto/services/justificativa.py:223).
- Eleição, envio, cascata, travas, retenção, dinheiro e
  escritores existentes (app/ponto/services/justificativa.py:16-40,
  215-244; app/chamados/reconciliador.py:571-606).

TESTES [nao verificado]
RED pela porta de produção materializar_saida_retroativa
(app/ponto/urls.py:44;
 app/ponto/tests/test_materializar_saida_caracterizacao.py:46-58).

R1. Envelope vivo + batida_ausente viva apontando para J.
Célula de D, contexto da cobrança em D+1.
Provar ambos vivos à entrada do fecho ampliado.
Após o POST, exigir ambos encerrados, duas retratações
gravadas, auditoria chamados_fechados=2, descrição e
mensagem com 2. HEAD informa 1 se ambos chegarem ao fecho.
(app/ponto/services/justificativa.py:222-244,737-762).

Montagem candidata: D=hoje, relógio antes do fim da escala,
saída posterior à entrada e anterior ao relógio.
O teto temporal do cartório permite preservar os alvos.
(app/ponto/services/cartorio.py:2460-2465).
Montagem integral [nao verificado]. Confirmar o RED com
os sinais e escritores reais ativos.

R2. Zero encerramentos, um encerramento e envelope já
encerrado com cobrança viva. Exigir quantidade e estado.
(app/ponto/services/justificativa.py:207-229).

R3. Alvo retido por guarda existente. Contabilizar
somente os sucessos e preservar o estado retido.
(app/chamados/reconciliador.py:593-606).

R4. Cobrança encerrada pela cascata e envelope pelo fecho
ampliado. Exigir soma, sem duplicar o encerramento.
Repetir o POST e comprovar a idempotência.
(app/ponto/services/justificativa.py:690,737-753).

R5. POST pelo Resolver dia e conferência da mensagem
da materialização.
(app/ponto/urls.py:58;
 app/ponto/services/veredito_celula.py:345-346;
 app/ponto/views.py:3549-3552).

MUTANTES
- M1. Retorno reduzido a bool.
- M2. Consumidor volta a somar apenas 1 por retorno verdadeiro.
- M3. Soma por tentativa, inclusive retratação recusada.
- M4. Retorno antecipado quando a origem é envelope terminal.
- M5. Contagem duplicada de cobrança já encerrada pela cascata.
- M6. Descarte da contagem acumulada antes do fecho ampliado.
Sítios: app/ponto/services/justificativa.py:207-229,737-753.

leitores: app/ponto/services/justificativa.py:405, app/ponto/views.py:1826, app/ponto/services/justificativa.py:752, app/ponto/views.py:3320, app/ponto/services/veredito_celula.py:345, app/ponto/views.py:3552

escritores: app/ponto/services/justificativa.py:222, app/ponto/services/justificativa.py:227, app/ponto/services/justificativa.py:739, app/ponto/services/justificativa.py:753, app/chamados/reconciliador.py:673, app/chamados/models.py:233, app/core/observ.py:137

perguntas de lei: 0

DECISOES:
- D1. Retorno inteiro conta sucessos de retratar no ato
  (app/chamados/reconciliador.py:593-606).
- D2. A materialização soma esse retorno à cascata existente
  (app/ponto/services/justificativa.py:737-753).
- D3. Aprovação individual e lote conservam seus indicadores
  de aprovação de J (app/ponto/services/justificativa.py:405,447;
  app/ponto/views.py:1826-1845).
- D4. Preservar o universo de encerramento da c22
  (app/ponto/services/justificativa.py:215-229).

LEI-AKITA: origem=app/ponto/services/justificativa.py:222-229; testemunha=app/chamados/reconciliador.py:593-606; RED=R1 por POST; quem-mais-le=leitores acima; juizes novos=0; padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)
```

Suíte, execução dos REDs, mutantes e identidade Git do HEAD [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 19/12 14:19 · sessao 3bc35538c383 · - · - · origem=Ronald (tmux)

## Censo de ponto e escala

A entrada da obra exige medir colaboradores e dias, com limite de 10 colaboradores salvo dinheiro já exportado errado, e verificar correção pela origem. Nenhum sítio abaixo tem incidência atual demonstrada pelo dado fornecido. CLAUDE.md:233-238.

O juiz de vínculo do dia é `vinculo_do_dia`, com carregadores existentes singular e plural. app/escala/alimentacao.py:240-298,301-327,346-370.

| Sítio de produção | Pergunta e consequência | Entrada de obra |
|---|---|---|
| `piso_visual`, app/ponto/services/espelho.py:45-51 | O drawer pede duas competências e corta pela data inicial da escala ativa. Pode esconder dias do vínculo anterior. O cartão e espelho já protegem o período pedido. app/colaboradores/services/drawer.py:108-135, app/ponto/services/espelho.py:1295-1302, app/docs/LEIS.md:87. | Correção na origem do recorte. Impacto [nao verificado]. |
| `resumo_escala`, app/ponto/services/espelho.py:204-244 | Cabeçalho usa hoje, inclusive em competência antiga, imprime tipo, posto e horários. app/ponto/views.py:201-222, app/templates/ponto/espelho.html:134-145. A autoridade do período responde pelo dia final em app/ponto/services/espelho.py:1125. | Possível aviso indicando referência atual. Impacto [nao verificado]. |
| `apurar_colab`, app/escala/services/furos_diarios.py:18-51 | Régua suspeita atual cala todos os dias pedidos até ontem. O escritor pode apagar FuroDiario de vínculo anterior confiável. app/ponto/portas/celula.py:1877-1905. Juiz da régua app/escala/regua_defesa.py:618-631, composição diária existente app/chamados/juizes.py:575-582. | Correção na origem do leitor. Impacto [nao verificado]. |
| `universo_empresa`, app/escala/services/furos_diarios.py:289-321 | Ativos sem linha de apuração são classificados pela escala de hoje. A porta recebe referência histórica em app/relatorios/views.py:1677-1705. `eh_dia_trabalho` já respeita a célula existente, app/escala/models.py:1216-1243. | Medir mudança da classe; já existe decisão pendente sobre `sem_dia` quando o juiz diz trabalho, app/escala/services/furos_diarios.py:319-321. |
| `impacto_da_troca`, app/escala/services/impacto_troca.py:22-48 | Compara furos desde o início solicitado, limitado a 60 dias, até ontem. O vínculo atual pode alterar a previsão sem célula e a âncora reaproveitada. A célula existente já manda em `eh_dia_trabalho`. app/escala/models.py:1216-1243. Aviso da porta em app/colaboradores/services/vinculo.py:167-177. | Correção na origem da previsão, impacto [nao verificado]. |
| `reconciliar_fantasmas`, app/ponto/management/commands/reconciliar_fantasmas.py:168-194 | Usa escala ativa no diagnóstico textual de dia passado. Decisão de fechar já usa o núcleo, :229-240. Cron somente alarme, app/config/crons.py:427. | Decisão já correta quanto a este sítio. Diagnóstico e incidência [nao verificado]. |
| `detectar_intervalo_ausente`, app/ponto/management/commands/detectar_intervalo_ausente.py:116-144 | Gate por existência de escala ativa pode impedir reconciliação do acervo. `furos_intervalo` já lê DNA/ata, :29-87. Emissão aposentada, :154-167. Cron somente alarme, app/config/crons.py:533. | Medir reconciliações realmente omitidas, [nao verificado]. |
| `censo_fase_12x36 --curar`, app/ponto/management/commands/censo_fase_12x36.py:404-428 | Usa template ativo no POST de correção da virada passada, apesar de consultar vínculo da virada com `escala_vigente`. Cron usa `--lavrar`, app/config/crons.py:692-693; ramo manual :268-269. | Correção na origem do POST. Uso manual e impacto [nao verificado]. |

### Seleções por lote

- `montar_resumos`, app/ponto/services/fechamento_lista.py:67-85,97-98,135: coluna escala e indicador sem escala usam ativos atuais; cálculo da prontidão e juiz do TXT já usam histórico. app/ponto/views.py:1174,1199-1201.
- `ranking`, app/escala/services/furos_diarios.py:116-157: contribuição de cada FuroDiario ao template depende dos vínculos ativos atuais. Chamador de produção [nao verificado].
- `contra_o_template`, app/escala/management/commands/celulas_contra_o_template.py:25-40: vigia de células geradas usa template ativo para dias antigos. Interpretar diferença como diagnóstico, não dinheiro.
- `_jornada_que_mente`, app/escala/services/cadastro_realidade.py:270-327: comparação C2 da jornada declarada atual com dias antigos. O cálculo de períodos valida a geradora, mas continua usando template recebido para o intervalo. app/ponto/juiz_batida.py:249-259,375,417,438.
- `observado_meio_periodo`, app/escala/services/meio_periodo.py:120-219: observa fins de semana passados sob template/posto atual, pode atribuir necessidade de corrigir template errado. Porta app/api/views_mensageria.py:1391-1397.
- `fechar_chamados_meio_periodo`, app/ponto/management/commands/fechar_chamados_meio_periodo.py:44-82,95-113: candidatos ao fechamento são escolhidos pelo template atual, mesmo que fato anterior. Aplicação efetiva [nao verificado].
- `bordas_do_realizado`, app/ponto/services/bordas_realizado.py:54-89: modo livre atual para vigiar dias da competência corrente, inclusive passados. Porta app/ponto/management/commands/bordas_realizado.py:23-25.
- `pares_abaixo_do_piso`, app/ponto/services/piso_intervalo.py:18-71: vigia na janela requerida usa modo de intervalo e marcos do ativo atual. Porta app/api/views_mensageria.py:161.

### Sítios já resolvidos ou de outro efeito

- `regen_exportada`: já seleciona cobertura por cadastro, planeja trechos por vínculo e explicita ambiguidades. app/ponto/portas/regen_exportada.py:225-280.
- `faltas_de_hoje`: pergunta hoje, pela definição e pelo instante recebido. app/ponto/services/faltas_de_hoje.py:28-42.
- `abriu_nao_bateu`: helper recebe data, mas produção usa hoje. app/ponto/services/abriu_nao_bateu.py:104-140,182-203.
- `worklist`: o gap já vem da ata. O posto é rótulo atual, explícito no inventário anterior. app/ponto/worklist.py:11-35,54-75, app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:193-194.
- `diff_espelho_alimentacao`: ativo é baseline deliberada de comparação. app/ponto/management/commands/diff_espelho_alimentacao.py:87-111.

O maior efeito efetivo exige a sonda. A fatia de apuração de furos tem consequência persistida demonstrável por leitura, tanto no cron quanto após alteração de vínculo. app/escala/services/furos_diarios.py:89-102, app/colaboradores/services/pos_vinculo.py:86-93, app/ponto/portas/celula.py:1890-1905. A quantidade atual permanece [nao verificado].

_5063 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
