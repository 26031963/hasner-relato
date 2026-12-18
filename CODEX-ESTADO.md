# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 04:18** · publicado em **18/12/2026 04:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 04:18 · sessao a117fc4941f8 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: curar o resto do B1 e repetir RED e mutantes | onde: app/ponto/motor_calculo_v2.py:2784

## BLOQUEIO

**B1 — A c61 permite que a pausa herde uma data civil de um período anterior sem dia julgado.**

A guarda de `chave_da_pausa` verifica a presença da entrada **atual** no mapa do juiz. Entretanto, o `dia_atribuido` pode ter vindo de `_prev_dj`, originalmente preenchido pela reserva civil.

O contraexemplo, por inspeção estática, é:

1. Primeiro par sem entrada no mapa, em D, recebe `data_jornada = D` pela data civil. `app/ponto/motor_calculo_v2.py:2792`
2. `_prev_dj` guarda esse D. `app/ponto/motor_calculo_v2.py:2821`
3. Segundo par, julgado em D+1, começa cinco horas depois da saída anterior. Sem cobertura ou virada confirmada, herda D. `app/ponto/motor_calculo_v2.py:2794-2820`
4. Como a segunda entrada consta no mapa, `chave_da_pausa` aceita D, que veio da data civil, e consulta seu cadastro. `app/ponto/motor_calculo_v2.py:2784,2875,2936`

O RED C1 cobre o mapa inteiramente vazio. Falta a combinação de par anterior sem julgamento e sucessor julgado. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-106`

**Classificação: resto do B1**, mesma classe de violação do invariante (b). A contagem caiu de quatro para um. A trava LACO do x_2 não dispara. Ocorrência em produção [nao verificado].

## Conferência C1–C4

| Item | Veredito | Evidência |
|---|---|---|
| C1 | **Bloqueia parcialmente.** Entradas ausentes do mapa recebem chaves independentes com dia `None`. A procedência da data herdada permanece vulnerável. | `app/ponto/motor_calculo_v2.py:2781-2786,2792-2821` |
| C2 | Passa para colaboradores identificados. A geradora e o vínculo vigente são selecionados pela juíza. O default `escala` desapareceu desse caminho. | `app/ponto/motor_calculo_v2.py:2065-2104` |
| C3 | Passa. Sem flag e sem apurado, a rubrica entra em `SEM_ENTRADA`. | `app/ponto/calculador/regras.py:630,693,769-770,843-854` |
| C4 | Passa no transporte da pausa do R3. Os cinco campos são recolhidos antes dos descartes. A duração sem horário somente reduz pares fechados válidos. | `app/ponto/calculador/alimentacao.py:98-107,137-146,559-564` |

### C2 — Exceções e contador

- Os dois `raise` denunciados no B3 foram substituídos pelas respostas de cadastro indisponível. `app/ponto/motor_calculo_v2.py:2083-2105` e `app/ponto/juiz_batida.py:187,194,224`
- O contador nasce zerado, é reiniciado por cálculo, incrementado e publicado no `ResultadoMes`. A composição das fatias soma o campo. `app/ponto/motor_calculo_v2.py:317,927,2104,2651,3183` e `app/ponto/services/fechamento.py:123,430-432`
- A apuração do cadastro e o contador operam sem escrita em banco. A exposição efetiva do contador ao DP e o aproveitamento do contador da passada órfã permanecem [nao verificado].
- Persiste o `ValueError` para declaração de pausa indisponível, comportamento anterior expressamente protegido por teste. A apuração da frota continua parcialmente fora do `try` por colaborador. `app/ponto/juiz_batida.py:209-210`, `app/ponto/tests/test_intervalo_pre_assinalado.py:558-570` e `app/ponto/services/fechamento.py:965-967,1039-1041,1073`

Nenhuma nova exceção de negócio foi demonstrada nos dois cenários do B3. Falhas técnicas e dados malformados em produção [nao verificado].

### C3 — Chamador de produção

O único chamador direto de `regras.do_dia` encontrado fornece a flag de `cadastro_intervalo_do_dia` ou a apuração já publicada pelo motor. `_indenizavel` começa em `None`. `app/ponto/calculador/alimentacao.py:553-587`

A reserva anterior `_te_dia = getattr(_ec_dia, 'tipo_escala', None) or te` permanece para a alimentação legada. Seu alcance em produção [nao verificado]. `app/ponto/calculador/alimentacao.py:549-567`

### C4 — Número compartilhado

O teste cobra 10 minutos suprimidos e indenizados tanto no motor quanto na alimentação do calculador. O controle adicional do rateio verifica que a duração transportada pelo aberto não é descontada novamente. `app/ponto/tests/test_intervalo_pre_assinalado.py:222-237,354-360`

Existe uma limitação anterior quando o dia contém exclusivamente períodos abertos. O núcleo não o inclui em `v.minutos`, e o calculador pode deixar o dia sem rubrica. A porta já possui teste que exige a recusa de procedência nesse cenário. Classifico essa limitação como fila F8. `app/ponto/calculador/nucleo.py:143-150`, `app/ponto/calculador/alimentacao.py:509,533-536` e `app/ponto/tests/test_feriado_um_juiz.py:461-470`

## RED e expectativas

| RED, linha atual | Falha esperada na c58, por inspeção | Lastro |
|---|---|---|
| `test_intervalo_pre_assinalado.py:83` | 420 em vez de 480 minutos | Aval (b) e L-032 |
| `test_intervalo_pre_assinalado.py:108` | `ValueError` convertido em `self.fail` | L-020 e resposta de cadastro desconhecido |
| `test_intervalo_pre_assinalado.py:137` | `ValueError` convertido em `self.fail` | Decisão C2 do x_2 |
| `test_intervalo_pre_assinalado.py:150` | 60 em vez de 30 minutos | Vigência julgada e L-031 |
| `test_intervalo_pre_assinalado.py:214` | Indenização presente em `valores` | L-031, exigência da flag |
| `test_intervalo_pre_assinalado.py:222` | Perda dos 10 minutos da cauda | LEI-AKITA 2 e L-031 |

As expectativas têm lastro independente nas regras registradas em `app/docs/LEIS.md:60,71,79-82,119` e na decisão x_2 fornecida. A fronteira de HE continua exigindo zero aos 10 minutos e 11 integrais aos 11. `app/ponto/tests/test_o280_bateria_da_lei.py:5746-5750`

O x_4 relata os seis REDs e sete mutantes mordidos em memória. A certificação individual contra a c58 com Django [nao verificado].

Os `m59_*` fornecidos restauram os comportamentos denunciados nos quatro bloqueios. O `m59_c4_continue_antes` conserva a proteção aritmética nova e retira o recolhimento antecipado, isolando corretamente a regressão B4. `app/ponto/calculador/alimentacao.py:98-107,137-146`

## C60 e c61 — Censo de produção

Conferi sete sítios externos de chamada direta de `calcular_mes`. Todos fornecem `colaborador_id`.

| Chamador | Identidade fornecida |
|---|---|
| `app/ponto/services/fechamento.py:413-417` | `colab.id` |
| `app/ponto/services/fechamento.py:1039-1041` | `colab.id`, inclusive órfão |
| `app/ponto/services/espelho.py:1232-1233` | `colaborador.pk` |
| `app/ponto/services/esmeril_espelho.py:176-177` | `c.id` |
| `app/relatorios/management/commands/diff_extrato_parcial.py:68-69` | `colab.id` |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:58-59` | `c.pk` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:58-59` | `c.pk` |

A instanciação de seleção de período consome somente `montar_periodos`. `app/ponto/selecao_periodo.py:36-40`

Portanto, pelo censo estático, a exceção autorizada pela c60/c61 para cadastro declarado sem identidade não reabre B1b em produção. Existe uma leitura nominal da duração quando simultaneamente faltam dia e identidade, dentro desse contrato de cálculo sem colaborador. `app/ponto/motor_calculo_v2.py:2099-2102` e `app/ponto/juiz_batida.py:219-222`

### Demais curas da c61

- **Dublês pela origem.** Os campos `pk`, `data_inicio`, `data_fim` e `ativa` passaram a integrar os dublês. Correspondem ao contrato do modelo e ao predicado existente da juíza. `app/ponto/tests/test_motor_pareia_pelo_dna.py:48-53`, `app/ponto/tests/test_turno_partido_zona5_marcos_do_vinculo.py:21-27`, `app/ponto/tests/test_feriado_um_juiz.py:396-399`, `app/escala/models.py:1000-1005` e `app/escala/alimentacao.py:213-224`
- **Herança.** Apurar a pausa pelo dia herdado tem lastro na L-085. Permanece o problema de procedência descrito no B1. `app/docs/LEIS.md:119` e `app/ponto/tests/test_ramo2_heranca_vao.py:156-160`
- **Ata legada.** A janela pode ser exibida pelo DNA, enquanto a apuração exige a origem da flag. A distinção preserva L-020, L-031 e o controle da L-033 utilizado pela folha. `app/ponto/juiz_batida.py:191-194,425-426`, `app/ponto/tests/test_intervalo_pre_assinalado.py:166-180` e `app/folha/tests/test_furo_so_intervalo_nao_retem.py:184-197`
- **Composição.** A expectativa de 5 registros decorre da soma das cargas 2 e 3 das duas fatias. `app/ponto/tests/test_composicao_de_fatias_e_total.py:75-98`
- **A10.** Os 720 minutos sem cadastro vigente decorrem das 12 horas registradas. Os 660 com célula decorrem da janela congelada de 60 minutos. O teste conserva previsto zero, HE zero pela convenção documentada e o censo. A alteração tem lastro nas L-020, L-031 e L-032. `app/ponto/tests/test_o280_bateria_da_lei.py:1262,2409-2420,3964-3994` e `app/docs/LEIS.md:71,79-82`

Os seis `c61_*` fornecidos são reversões dirigidas aos respectivos comportamentos anteriores. A execução individual dos mutantes [nao verificado].

O x_9 informa 583 testes verdes na candidata e 11 falhas no RED conjunto. A volta c60 registrou 19 falhas e 29 erros. A volta inteira da c61 e o traceback individual dos REDs [nao verificado]. [nao verificado]

## Mutantes rebaseados

Os quatro mutantes da c58 continuam necessários. Os quatro blocos abaixo passaram em `git apply --check --verbose` sobre os respectivos arquivos da cópia.

### 1. `c58_sem_autoridade_da_celula`

Retirar `para_dna=True` basta para ferir a autoridade histórica da geradora. A restauração do `raise` já é coberta por `m59_c2_raise_motor`. Testemunha em `app/ponto/tests/test_intervalo_pre_assinalado.py:513-520`.

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2086,6 +2086,5 @@
                         EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
                         .select_related('tipo_escala')
                     ),
-                    para_dna=True,
                     celulas={(cid, dia): celula},
                 )
```

### 2. `c58_sem_juiza_na_pausa`

Necessário para proteger a consulta à juíza no ramo da geradora. O mutante `m59_c2_vinculo_passado` cobre outro ramo. `app/ponto/tests/test_intervalo_pre_assinalado.py:509-520`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2079,13 +2079,8 @@
                 # Alimenta a candidata nomeada pela célula, reaproveitando a que já veio na mão.
                 # L-020: a origem da pausa congelada subsiste ao encerramento da vigência.
-                vinculo_julgado = vinculo_do_dia(
-                    cid, dia,
-                    [vinculo] if geradora == getattr(vinculo, 'pk', None) else (
-                        EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
-                        .select_related('tipo_escala')
-                    ),
-                    para_dna=True,
-                    celulas={(cid, dia): celula},
-                )
+                vinculo_julgado = vinculo
+                if geradora != getattr(vinculo, 'pk', None):
+                    vinculo_julgado = (EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
+                                      .select_related('tipo_escala').first())
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
```

### 3. `m07_c55_saldo_novo_no_r3`

Necessário para proteger a medida rateada entregue ao R3. `app/ponto/tests/test_intervalo_pre_assinalado.py:318-360`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2994,3 +2994,3 @@
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[chave_da_pausa(_e_a, _d_a)])
+                next(medidas_por_dia[chave_da_pausa(_e_a, _d_a)])
                 try:
```

### 4. `m08_c55_pausa_posicional_ignorada`

Necessário para proteger o gozo posicional da cauda. `app/ponto/tests/test_intervalo_pre_assinalado.py:362-381`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2913,4 +2913,2 @@
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[chave_da_pausa(pausa[1], _d_a)] = {pausa[1]: (pausa,)}
                     else:
```

### Mutantes adicionais que perderam o sítio na c61

**`m59_c1_civil`** — a proteção está coberta por `c61_dia_sem_juiz`, que retira a guarda e enfrenta o mesmo RED C1. `app/ponto/motor_calculo_v2.py:2784` e `app/ponto/tests/test_intervalo_pre_assinalado.py:91-94`

**`m59_c2_raise_juiz`** — necessário. Rebase conferido com `git apply --check`.

app/ponto/juiz_batida.py

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -184,6 +184,6 @@
 
             tipo_escala = TipoEscala.objects.filter(pk=tipo_id).first()
             if tipo_escala is None:
-                return 0, 'tipo do DNA indisponivel', (), False
+                raise ValueError(f'Tipo de escala indisponível para a pausa em {dia}.')
         marcos = dna.get('marcos') or {}
         hi, hf = _time(marcos.get('hi')), _time(marcos.get('hf'))
```

**`m59_c2_tipo_reserva`** — necessário. Rebase conferido com `git apply --check`.

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2099,5 +2099,5 @@
         if cid is None:
             vinculo_julgado = vinculo
-        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
```

**`m60_escala_com_identidade`** — o bloco original não foi fornecido [nao verificado]. Para a proteção contra escala declarada com identidade conhecida e vínculo ausente, o `m60_tipo_sem_vinculo` documentado no x_7 é adequado. Rebase conferido com `git apply --check`. `app/ponto/tests/test_intervalo_pre_assinalado.py:208-212`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2099,5 +2099,5 @@
         if cid is None:
             vinculo_julgado = vinculo
-        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if vinculo is None else getattr(vinculo_julgado, 'tipo_escala', None)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
```

## FILA

| Item | Situação |
|---|---|
| F1 | DIFF comp 11 e opus final [nao verificado]. |
| F2 | Flag e duração continuam vindo do cadastro atual. `app/ponto/juiz_batida.py:145-147,227` |
| F3 | Passada órfã continua usando data civil e transportando trabalhado. `app/ponto/services/fechamento.py:1050-1055` |
| F4 | Data civil nas demais rubricas. `app/ponto/motor_calculo_v2.py:2792,2950` |
| F5 | Releitura legada de período. `app/ponto/calculador/periodo.py:747-764` |
| F6 | Apurações anteriores ao isolamento por colaborador. `app/ponto/services/fechamento.py:965,1039-1041,1073` |
| F7 | Proteção referencial do tipo nomeado pelo DNA. `app/escala/models.py:1002,1831-1839` |
| F8 | Recusa preexistente do oráculo em dia exclusivamente aberto, já protegida por teste. `app/ponto/tests/test_feriado_um_juiz.py:461-486` |

Pelo delta fornecido, a c59–c61 preservou a `GUARDA_COMPETENCIA` e reutilizou os juízes existentes. A guarda da competência 09 permanece declarada. `app/ponto/services/fechamento.py:39-54`

## Limites da conferência

A cópia contém os sítios examinados, mas `git rev-parse HEAD` devolveu ausência de repositório Git. A identidade independente do hash pedido permanece [nao verificado]. Os sete patches foram conferidos em modo somente leitura. Nenhum arquivo foi criado, editado ou apagado. Houve sobreposição pontual de leituras devido ao truncamento de saídas.

**Invariante (b) ainda impede o aval final**, pelo resto do B1 em `app/ponto/motor_calculo_v2.py:2784`.

## 18/12 04:08 · sessao 2823a07f3a26 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Cura implementada e relato entregue em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-035724/app/r.md), com a causa, as sondas e o mutante M1.

- Montagem corrigida em `bin/suite_impacto_host.sh:265-295`.
- Caso RED acrescentado em `bin/tests/test_suite_impacto_host_mundo.sh:340-405`.
- Testes preexistentes com dublês passaram (`test_suite_impacto_host_mundo.sh:330`). [nao verificado]

**Pendência:** o ambiente bloqueou os namespaces do bwrap. RED, verde e mutante reais estão [nao verificado]. [nao verificado]

A separação em commits cabe ao Code, conforme a proibição de executar `git commit` nesta obra. [nao verificado]

## 18/12 04:05 · sessao 0315b7d2e766 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: conferir os blocos t7_a/t7_d e rodar a bateria final de mutantes | onde: app/ponto/turnos.py:1276

## 1. Cura conforme o laço

**Os quatro pontos da seção 2 de x_1 foram cumpridos.**

| Exigência | Verificação na t9 |
|---|---|
| O68b consulta a ocupação original | `app/ponto/turnos.py:1075` |
| O95 consulta a ocupação original | `app/ponto/turnos.py:1163` |
| Retirada de `turnos_atuais`, exclusão apenas do próprio turno | `app/ponto/turnos.py:1237,1276-1278` |
| Publicação após O95 e carimbo pelo dia definitivo | `app/ponto/turnos.py:1477-1484,177-189` |

A clausura `_vespera` conserva a lista original durante ambas as chamadas. O68b trabalha sobre uma cópia, substituindo e removendo elementos exclusivamente em `out`. Os turnos abertos sobreviventes conservam sua identidade para a exclusão feita pelo O95. `app/ponto/turnos.py:1040,1083-1085,1149-1168,1477-1480`

Nenhuma consulta de ocupação da véspera à lista modificada sobreviveu nos dois pós-passes. `app/ponto/turnos.py:1075,1163,1276-1278`

## 2. REDs e controles

Os quatro selos conferem integralmente o segundo par, seu dia, `cross_meianoite`, teto, carimbo e leitura do C9.

| Figura | Dia t9 | Cross | Teto | C9 (excesso) | Selo |
|---|---|---|---:|---:|---|
| O95 libera véspera | D+1 | False | 270 | +60 min | `app/ponto/tests/test_teto_vira_aviso.py:121-148` |
| A — O68b libera véspera | D+1 | False | 285 | +15 min | `app/ponto/tests/test_teto_vira_aviso.py:150-177` |
| B — O95 ocupa véspera | D | True | 732 | Ausente | `app/ponto/tests/test_teto_vira_aviso.py:179-205` |
| O68b → O95 | D+1 | False | 285 | +15 min | `app/ponto/tests/test_teto_vira_aviso.py:207-236` |

Na figura B, o primeiro par conserva seu próprio C9 de 48 minutos. O selo exige exatamente esse aviso e a ausência do aviso do segundo par. `app/ponto/tests/test_teto_vira_aviso.py:198-205`

**Mordem na t8.** O dado x_9 registra quatro falhas no RED sem a cura e `rc=0` para os 343 testes da candidata. As quatro falhas coincidem com os quatro selos. Execução e identidade Git da base certificadas independentemente [nao verificado]. [nao verificado]

### Controles preservados

| Controle | Selo |
|---|---|
| Ocupação por outro turno aberto | `app/ponto/tests/test_teto_vira_aviso.py:263-271` |
| Ocupação por turno já encerrado | `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:149-158` |
| Envelope absoluto de 26 h, inclusive a fronteira | `app/ponto/tests/test_teto_vira_aviso.py:51-98` |
| Envelope inclusivo da véspera | `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75` |
| Limite subsidiário sem DNA definitivo | `app/ponto/tests/test_teto_vira_aviso.py:273-308` |
| O95 individual, 11h/13h → D+1, 09h30 → D | `app/ponto/tests/test_teto_vira_aviso.py:100-118` |
| O68b individual, mesma expectativa | `app/ponto/tests/test_teto_vira_aviso.py:238-261` |

Nos dois controles individuais, 11h e 13h conservam C9 com teto de 360 minutos. Às 09h30, conservam D e ausência de C9. `app/ponto/tests/test_teto_vira_aviso.py:116-118,258-261`

O GREEN desses controles é sustentado pela execução relatada em x_3 e x_9. Execução independente [nao verificado].

## 3. Mutantes

### Quatro novos — mordem por inspeção

| Mutante | Asserções que o matam |
|---|---|
| `t9_consulta_out_o68b` | Figura A, `app/ponto/tests/test_teto_vira_aviso.py:170` |
| `t9_consulta_out_o95` | Liberação, ocupação e caso misto, `app/ponto/tests/test_teto_vira_aviso.py:141,199,229` |
| `t9_consulta_lista_modificada` | Os quatro casos, `app/ponto/tests/test_teto_vira_aviso.py:141,170,199,229` |
| `t9_publicacao_precoce_o68b` | Caso misto, `app/ponto/tests/test_teto_vira_aviso.py:229` |

O quarto mutante sela especificamente a ordem de publicação, mesmo mantendo a consulta pela clausura. `app/ponto/turnos.py:1477-1480`

Morte efetiva dos quatro na bateria [nao verificado].

### Nove de x_5

O anexo fornece somente os nomes dos patches. A correspondência abaixo é comportamental, inferida dos nomes e dos selos atuais. Equivalência exata dos patches [nao verificado].

| Mutante antigo | Destino |
|---|---|
| `t2_m03_teto_di_rio_volta_a_cortar_no_.patch` | Corte pelo teto diário coberto pela igualdade/+1 min e pausa deslocada. `app/ponto/tests/test_teto_vira_aviso.py:310-316,349-360` |
| `t4_m4_fecho_o95_acima_das_26_h.patch` | Coberto pelo O95 de 26h01. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t4_m6_teto_di_rio_volta_a_cortar.patch` | Corte diário no O95 e O68b coberto. `app/ponto/tests/test_teto_vira_aviso.py:373-382`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249-257` |
| `t5-comercial-corte-do-teto.patch` | Coberto pelo comercial com DNA noturno nas três portas. `app/ponto/tests/test_teto_vira_aviso.py:482-528,536-540` |
| `t5-o95-26h-exclusivas.patch` | Coberto pelo fecho às 26h exatas. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t5-o95-sem-26h.patch` | Coberto pela recusa às 26h01. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t7_a.patch` | Comportamento e bloco para eventual rebase [nao verificado]. |
| `t7_d.patch` | Comportamento e bloco para eventual rebase [nao verificado]. |
| `t8_vespera_nao_liberada_o95.patch` | **Retirar.** A conservação da ocupação original passou a ser o comportamento exigido. `app/ponto/turnos.py:1163,1276-1278` |

Para `t7_a` e `t7_d`, faltam os diffs originais para decidir pela retirada, substituição ou rebase nomeado [nao verificado].

## 4. Regressão e leitores

**Nenhuma regressão identificada no caminho sem O68b/O95.** O delta conserva o fechamento do laço, `_mk`, o juiz do dia, a fórmula do teto e o carimbo final. Os turnos já fechados são descartados pelas guardas dos pós-passes. `app/ponto/turnos.py:73-89,172-189,312-324,1043-1046,1150-1152,1468-1484`

Leitores identificados:

- `_data_do_turno` tem como chamador de produção `_mk`. `app/ponto/turnos.py:318`.
- Pareamento para motor, histórico do colaborador e turno aberto. `app/ponto/turnos.py:1520,1934,2286`, `app/ponto/motor_calculo_v2.py:551,985`.
- Adaptador de períodos e anomalias. `app/ponto/adaptador_motor.py:36-76`.
- C9, cadastro × realidade e espelho. `app/ponto/services/teto_na_lista.py:56-74`, `app/escala/services/cadastro_realidade.py:427-435`, `app/ponto/services/espelho.py:630`.
- Outros chamadores diretos incluem triagem, lastro, piso de intervalo, diagnóstico de escala, fila por causa, semana do posto e meio período. `app/ponto/services/triagem_batida.py:178`, `app/ponto/services/lastro.py:317`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/diagnostico_escala.py:144`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`.

## Fila mantida (5)

As três primeiras pendências vêm de x_2. Sua resolução nesta volta [nao verificado].

1. HE crua. `app/ponto/motor_calculo_v2.py:1748,1877,1927`
2. Substituição de períodos pela ata. `app/ponto/motor_calculo_v2.py:678,736`
3. Comentários antigos. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`
4. Certificação dos mutantes, incluindo identificação dos dois patches t7.
5. Lista ao DP das cascatas, incluindo ambas as direções e fronteira de competência. `app/ponto/services/teto_na_lista.py:56-74`

A incidência na frota, colaboradores afetados, rubricas, impacto financeiro e atendimento ao limite do laço permanecem [nao verificado].

**Conclusão:** cura t9 aprovada por inspeção. A cópia não contém metadados Git acessíveis, portanto a identidade do SHA solicitado permanece [nao verificado]. Nenhum arquivo alterado e nenhuma bateria de mutantes executada.

## 18/12 04:01 · sessao fd90ba8ac994 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Entregue [app/r.md](r.md).

**Causa reproduzida em memória.** O teste de fuso recarrega o módulo do PDF, recriando a classe `Marcacoes`. O leitor do teste conservava a referência antiga e devolvia `[]` (`core/tests/test_contract_fuso_uma_fonte.py:88`, `:94`).

Corrigi a referência à classe e preservei as asserções nas três origens, com e sem recarga (`ponto/tests/test_retratada_um_jeito.py:112`, `:238-249`).

O mutante `marcacoes_classe_capturada_no_import` morreu por `AssertionError` nas três origens na sonda em memória. O diff está no relatório.

Suite Django integral [nao verificado], conforme a restrição de acesso ao banco. [nao verificado]

## 18/12 03:54 · sessao 1ebdf86d2424 · O122-ETAPA-2 · construtor · origem=Code

**c12 entregue** em [app/r.md](/home/ronald/wt-codex-o122-etapa-2-035247/app/r.md).

- Removido `para_busca` da assinatura e do chamado do wizard (`app/core/templatetags/hasner_filters.py:239`, `app/templates/escala/_wizard_preview.html:12`).
- Atualizada a impressão da pendência, preservando a classe C e seu motivo (`app/core/juizes.py:1025-1026`).

**Mutantes propostos**

- Restaurar `*, para_busca=False` na assinatura (`app/core/templatetags/hasner_filters.py:239`).
- Restaurar a impressão antiga no registro (`app/core/juizes.py:1025`).

Conferência pontual concluída (`app/r.md:16`). Suíte, mutantes e certificação [nao verificado]. Regeneração dos diagramas a cargo do Code (`app/r.md:18`).

## 18/12 03:46 · sessao 28c3b97357f5 · O317 · construtor · origem=Code

**O317 b9 entregue** em [app/r.md](/home/ronald/wt-codex-o317-033955/app/r.md:1).

- Fallback eliminado e ausência de `agora` recusada antes do plantio. `app/r.md:5`
- Chamadores adicionais encontrados e ajustados com instantes fixos. `app/r.md:29`
- RED executado antes da cura. **52 testes passaram**, e os quatro mutantes provocaram falhas. `app/r.md:39`

Os quatro mutantes estão descritos com diffs aplicáveis. `app/r.md:53`

A certificação pelo Code e pelo opus, a suíte integral e os efeitos em produção permanecem [nao verificado]. [nao verificado]

## 18/12 03:39 · sessao 527b2047fcac · O317 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: eliminar o fallback e exigir o instante na origem da baixa | onde: app/ponto/portas/celula.py:1544

## 1. Catraca do relógio

**A b7 corrigiu o caminho do comando.** O instante atravessa integralmente a cadeia:

- `materializar_passivo_validado.handle` captura `_agora` e o encaminha nos dois ramos. `app/chamados/management/commands/materializar_passivo_validado.py:87,106,114`
- `reparar` → `_trabalhar_o_par` → `regenerar_em_exportada`. `app/chamados/services/passivo_validado.py:446,548`
- REGEN → emissor → escritor da baixa. `app/ponto/portas/regen_exportada.py:304` · `app/ponto/portas/celula.py:1544`

O emissor deixou de chamar explicitamente o relógio. Entretanto, o fallback aproveita um instante gerado automaticamente durante o INSERT, no interior do ato. `app/escala/models.py:2003`

## 2. Bloqueante — LEI-AKITA 1 e ESMERIL-SEMANTICA

```python
baixar_pedido_recalculo(evento, agora if agora is not None else evento.criado_em)
```

**É fallback.** Introduz duas origens temporais para `recalculado_em`: o instante da borda do ato e o instante da criação do evento. A segunda origem infringe o contrato declarado pela própria REGEN. `app/ponto/portas/celula.py:1544` · `app/ponto/portas/regen_exportada.py:193` · `CLAUDE.md:11`

Censo dos chamadores:

| Chamador | Consequência |
|---|---|
| `celula.py:414` | Emite sem `agora` e sem chave lavrada. O pedido nasce pendente. |
| `celula.py:420` | Prepara a emissão diferida. Recebe `agora` posteriormente em `regen_exportada.py:304`. |
| `passivo_validado.py:546` | Encaminha `agora`, mas aceita que venha `None` desde `passivo_validado.py:317`. |
| `test_regen_em_exportada.py:59` | Chamada direta sem `agora`. Fora do contexto de cobertura do plantio. |
| `test_semselo5_regen_pelo_vinculo_do_dia.py:61` | Mesmo caso da chamada direta anterior. |

**Sobrou caminho pela API do passivo.** O teste real `test_o317_passivo_pela_porta.py:185` chama `reparar` sem `agora` e exercita competências exportadas nas linhas 247, 452, 644 e 708. A ocorrência efetiva do fallback nessas execuções [nao verificado]. [nao verificado]

Também sobraram chamadas à REGEN simulada com `agora=None` em `app/chamados/tests/test_dia_batida_c1.py:181,236`.

**Cura na origem:** exigir o instante injetado nos caminhos capazes de dar baixa, recusar sua ausência antes de plantar e adequar os chamadores. A emissão de pedido pendente pode continuar sem instante de baixa. Eliminar a substituição por `criado_em`. `app/chamados/services/passivo_validado.py:317` · `app/ponto/portas/celula.py:1523,1544`

## 3. Chokepoint

**Correto.** `baixar_pedido_recalculo` pertence à operação que responde pela lavra e pelo evento correspondente. A declaração preserva as quatro operações e centraliza a escrita da baixa financeira. `app/ponto/portas/celula.py:84,1517-1520` · `app/ponto/tests/test_chokepoint_celula_gate.py:65,75`

## 4. Atomic e R13

**Correto para a baixa antecipada pela REGEN.**

- O plantio está no atomic do par. `app/chamados/services/passivo_validado.py:428,444`
- A REGEN confirma a lavra completa e a presença da grade antes de emitir os pedidos cobertos. `app/ponto/portas/regen_exportada.py:268,283,292,297-304`
- A baixa exige igualdade da chave completa e atua sobre o evento recém-criado. `app/ponto/portas/celula.py:1535-1544`
- R13 verifica o instante injetado, a baixa anterior ao commit e a entrega ainda pendente. `app/chamados/tests/test_o317_b1_lavra_unica.py:569-574`

**Fila 1 — inconsistência preexistente no consumidor.** O consumidor aceita `lavrados > 0` como confirmação financeira. Uma `RecusaDeProcedencia` do oráculo permite incrementar `processados`, embora exclua a chave de `lavras_completas`. A recuperação pode, portanto, baixar um pedido que a REGEN consideraria incompleto. `app/ponto/services/fechamento.py:1537-1556` · `app/chamados/reconciliador.py:1651-1656`

## 5. Censo dos carimbos

| Campo | Escritor | Leitores |
|---|---|---|
| `recalculado_em` | `app/ponto/portas/celula.py:1519-1520` | `app/chamados/reconciliador.py:1591,1645` |
| `processado_em` | `app/chamados/reconciliador.py:1623` | `app/chamados/reconciliador.py:1473,1479,1615,1631` |

Ambos nascem anuláveis. A criação do evento preserva essa condição. `app/escala/models.py:2004,2009` · `app/ponto/portas/celula.py:1514`

## 6. Aval

O diff apresentado preserva os arquivos do motor. A alteração financeira concentra-se na confirmação e no despacho das lavras existentes. `app/ponto/services/fechamento.py:1554,2230-2236`

A rota anteriormente existente do consumidor ainda permite recalcular entregue fora da GUARDA, diretamente pelo escritor mensal. Portanto, a exclusividade absoluta da REGEN para toda escrita financeira em exportadas carece de confirmação. `app/chamados/reconciliador.py:1651` · `app/ponto/services/fechamento.py:758-773`

Aplicação do passivo ou alteração efetiva do gravado em produção [nao verificado].

## 7. Adendo b8

As três alterações conferem com `x_8`: cada teste injeta e exige o mesmo instante na chamada simulada. `app/chamados/tests/test_dia_batida_c1.py:110-116,141-148,365-370`

O dado entregue registra 71 testes verdes na candidata e RED sem a cura. `x_9_red.txt:1-2`. Suíte integral [nao verificado]. [nao verificado]

**Parecer: devolver ao construtor pelo fallback.** O verde da catraca não certifica a origem semântica do instante. `app/ponto/portas/celula.py:1544` · `app/docs/PLANO-PADROES.md:103`

Nota de execução: duas janelas de leitura excederam ligeiramente o limite solicitado sem justificativa prévia. `app/chamados/reconciliador.py:1530` · `app/ponto/services/fechamento.py:1329`

## 18/12 03:33 · sessao 036bbff2cc84 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

# c61 — INTERVALO-PRE-ASSINALADO-CONTRATO

**Cura entregue na cópia.** Ensaio em memória com 190 testes, zero falhas e zero erros, abrangendo os casos do x_1. O controle adicional L-031 também passou. `ponto/tests/test_intervalo_pre_assinalado.py:182`, `ponto/tests/test_e3_metade_intervalo_cadastrado.py:152`

A execução oficial dos 13 módulos ficou bloqueada pela ausência de `django.core` no ambiente. Suite oficial e certificação **[nao verificado]**. [nao verificado]

## Decisões aplicadas [nao verificado]

- Dublês com identidade passaram a declarar vigência conforme o modelo real. A seleção continua em `vinculo_do_dia`. `escala/alimentacao.py:303`, `ponto/tests/test_motor_pareia_pelo_dna.py:48`, `ponto/tests/test_feriado_um_juiz.py:396`
- Chamadores sem identidade podem declarar o cadastro mesmo quando fornecem vínculo. `ponto/motor_calculo_v2.py:2099`
- A pausa acompanha o dia atribuído após a herança da jornada. `ponto/motor_calculo_v2.py:2781`
- A ata legada preserva a janela congelada. A apuração financeira exige a origem da flag. `ponto/juiz_batida.py:193`, `ponto/juiz_batida.py:426`
- O contador de intervalos sem cadastro integra a soma das fatias. `ponto/services/fechamento.py:123`
- A10 confere 720 minutos sem cadastro vigente e preserva a asserção de 660 minutos quando existe janela congelada. Ambos exigem previsto zero e o mesmo censo. `ponto/tests/test_o280_bateria_da_lei.py:3982`

## Mutantes c61

Todos os mutantes abaixo falharam por asserção no ensaio em memória.

**c61_tipo_sem_identidade_com_vinculo** — restaura a regressão do vínculo sem identidade. RED em `ponto/tests/test_intervalo_pre_assinalado.py:201`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2097,7 +2097,5 @@
         # L-031: sem identidade de colaborador, o cadastro é o tipo declarado
         # pelo chamador. Com identidade, a juíza escolhe a origem do dia.
-        if cid is None:
-            vinculo_julgado = vinculo
-        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if cid is None and vinculo is None else getattr(vinculo_julgado, 'tipo_escala', None)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
```

**c61_heranca_da_pausa** — reapura a pausa pela data anterior à herança. Gera 285 minutos na cauda em vez de 300. `ponto/tests/test_ramo2_heranca_vao.py:156`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2782,5 +2782,5 @@
             entrada_local = localizar(entrada)
             # A data atribuída no laço já incorporou a herança e a virada.
-            dia = dia_atribuido if entrada_local in _dia_turno_juiz else None
+            dia = _dia_turno_juiz.get(entrada_local)
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
```

**c61_dia_sem_juiz** — perde a guarda C1. Produz 420 minutos trabalhados e 60 descontados. `ponto/tests/test_intervalo_pre_assinalado.py:91`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2782,5 +2782,5 @@
             entrada_local = localizar(entrada)
             # A data atribuída no laço já incorporou a herança e a virada.
-            dia = dia_atribuido if entrada_local in _dia_turno_juiz else None
+            dia = dia_atribuido
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
```

**c61_ata_sem_tipo** — faz desaparecer a janela legada. RED em `ponto/tests/test_intervalo_pre_assinalado.py:178`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -424,4 +424,4 @@
     # INTERVALO: batido quando os DOIS marcos acenderam; senao o CADASTRADO.
     cad_min, cad_fonte, _, indenizavel = cadastro_intervalo_do_dia(
-        tipo_escala, celula.data, celula=celula, exigir_tipo=False,
+        tipo_escala, celula.data, celula=celula,
     )
```

**c61_flag_ausente_desconta** — autoriza desconto sem origem da flag. RED em `ponto/tests/test_intervalo_pre_assinalado.py:179`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -191,5 +191,5 @@
         # A ata legada pode declarar a janela sem identificar o tipo. A apuração
         # exige a origem da flag; a leitura dos papéis pode expor a janela congelada.
-        if tipo_escala is None and (exigir_tipo or not pausas):
+        if tipo_escala is None and not pausas:
             return 0, 'sem cadastro', (), False
         duracao = dna.get('intervalo_livre') is True
```

**c61_composicao_sem_contador** — perde os cinco registros das duas fatias. RED em `ponto/tests/test_composicao_de_fatias_e_total.py:98`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -121,4 +121,4 @@
                     'dias_cadastro_x_realidade', 'dias_sem_previsto_fora_da_janela')
 COMPOR_SOMA = ('semanas_dsr_ok', 'semanas_dsr_perdido', 'horas_reflexo_dsr', 'saldo_banco_horas',
-               'dias_falta', 'horas_falta', 'dias_abono', 'horas_abono', 'intervalos_sem_cadastro')
+               'dias_falta', 'horas_falta', 'dias_abono', 'horas_abono')
 COMPOR_MESCLA = ('dia_da_jornada',)
```

Os três mutantes anteriores fornecidos também morderam, com substituições adaptadas a `ponto/motor_calculo_v2.py:2101`.

- **m59_c2_tipo_reserva** — substituir o default `None` por `escala`. Derruba C2a e A10.
- **m60_cadastro_sem_identidade** — restaurar `tipo = getattr(vinculo_julgado, 'tipo_escala', None)`.
- **m60_tipo_sem_vinculo** — substituir a condição `cid is None` por `vinculo is None`.

## Entrega

Base conferida, 12 arquivos alterados, AST e `git diff --check` verdes. Commit reservado ao procedimento autorizado, conforme a proibição expressa do brief. [nao verificado]

Corpo preparado:

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=vinculo_do_dia e cadastro_intervalo_do_dia,
testemunha=motor e composicao do ResultadoMes,
RED=c61, juizes novos=0,
padrao=juiz unico (Single Source of Truth)
```

**Certificação pendente do Code e do Opus. [nao verificado]**

## 18/12 03:24 · sessao ff313803f631 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

## DESLIGADO-PORTA-DO-CHAMADO — k13

**Decisões 1 e 2 implementadas.** A cura produtiva da k12 foi preservada (`app/chamados/services/disputa_emissao.py:332,1219,1417`).

- O dublê lê `VIA_DESLIGAMENTO` por AST diretamente do modelo real, respeitando Single Source of Truth (`app/chamados/tests/test_cef_c1_sem_banco.py:55,153`).
- O RED do complemento preserva o chamado legado durante a montagem da fixture, evitando a emissão antecipada pelo cartório. Exige a identidade viva, a terminal e a tentativa de abertura da saída recusada (`app/chamados/tests/test_desligado_porta_do_chamado.py:541,555,566`).

## Verificação local

- CEF C1: **11/11 verdes**, após reproduzir os quatro erros (`app/chamados/tests/test_cef_c1_sem_banco.py:188`).
- Total dos cinco módulos sem banco executados: **55 testes verdes**. [nao verificado]
- As 25 labels da obra e o RED integrado permanecem [nao verificado], diante da proibição expressa de banco e Docker.

## Mutantes

O ensaio em memória dos corpos reais devolveu `None` na candidata e `REPASSE_RECUSADO` nas três retiradas independentes (`app/chamados/services/disputa_emissao.py:912,967,1219`).

- `k12_sem_registro_dedup_repasse`
- `k12_sem_vivas_no_complemento`
- `k12_sem_vivas_condicao_retorno_filtrado`

Certificação integrada pelo Code [nao verificado].

## Commit proposto [nao verificado]

O brief proíbe executar `git commit`. Mensagem única para o Code: [nao verificado]

```text
test(chamados): corrigir fixtures da porta do desligado

LEI-AKITA: padrao=Single Source of Truth
OBRA: DESLIGADO-PORTA-DO-CHAMADO
```

## 18/12 03:17 · sessao aab8c9c1f27f · MOTOR-LE-O-TURNO · construtor · origem=Code

## MOTOR-LE-O-TURNO t9

Cura aplicada. O68b e O95 consultam a ocupação original da véspera, mantendo o juiz único e o carimbo pelo dia definitivo. [turnos.py:1274](/home/ronald/wt-codex-motor-le-o-turno-030320/app/ponto/turnos.py:1274) [nao verificado]

- **RED isolado** — quatro falhas por asserção de dia e `cross_meianoite`.
- **GREEN isolado** — 21 testes passaram, incluindo os controles preservados. [Selos](/home/ronald/wt-codex-motor-le-o-turno-030320/app/ponto/tests/test_teto_vira_aviso.py:121) [nao verificado]

Os quatro mutantes estão no [r.md](/home/ronald/wt-codex-motor-le-o-turno-030320/app/r.md:51). Seus patches passaram em `git apply --check`.

O relatório contém também as duas mensagens de commit com LEI-AKITA e a fila ao DP. Os commits ficam com o Code, conforme a restrição do brief. [r.md:27](/home/ronald/wt-codex-motor-le-o-turno-030320/app/r.md:27) [nao verificado]

**Certificação Django, execução dos mutantes e impacto na frota** [nao verificado].

## 18/12 03:14 · sessao e5cbd492389b · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

**OBRA: SELOS-LENTOS-CENSO-300 — bw2 construída.**

### Entrega

- Contrato `SELOS_MUNDO_DIR` documentado, com fotografias, saídas e códigos de retorno entregues somente para leitura. `bin/suite_impacto_host.sh:4-11,291`.
- Aquisição do cpuset, inventário normal e MORDE, e par do prepush implementada no executor. `bin/suite_impacto_host.sh:80-216`.
- Validação dos caminhos canonicalizados e das opções de montagem antes do Docker. `bin/suite_impacto_host.sh:163-209`.
- Tetos preservados, descontando o tempo das medições. `bin/suite_impacto_host.sh:28-32,263-289`.
- Os três selos fechados permanecem intactos. Sua adaptação cabe ao Opus.

### RED observado

| Caso | Resultado local |
|---|---|
| Base sem a cura | rc 1 |
| Contrato novo com a cura | rc 0 |
| 13 mutantes, individualmente | rc 1 |
| Sete testes existentes do executor | 7 passaram | [nao verificado]
| RED manual do cpuset da bw1 | rc 1, pendente do leitor fechado |

Referências: `bin/tests/test_suite_impacto_host_mundo.sh:249-339`, `bin/tests/test_suite_impacto.py:957-1041`.

Adotei configuração de banco sintética no inventário offline e preparação descartável do diretório de logs quando ausente na candidata. `bin/suite_impacto_host.sh:101-125`.

**Docker real, bateria completa e certificação pelo Code e Opus: [nao verificado].**

### Mutantes para o r.md

**m_bw2_mundo_rw**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -290,3 +290,3 @@
     fi
-    montagem+=(--ro-bind "$mundo" /run/selos-mundo --setenv SELOS_MUNDO_DIR /run/selos-mundo)
+    montagem+=(--bind "$mundo" /run/selos-mundo --setenv SELOS_MUNDO_DIR /run/selos-mundo)
 fi
```

**m_bw2_ps_falho**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -87,3 +87,3 @@
   local nomes nome cmd cs
-  nomes=$(docker ps --format '{{.Names}}') || return $?
+  nomes=$(docker ps --format '{{.Names}}') || true
   while IFS= read -r nome; do
```

**m_bw2_inspect_falho**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -92,3 +92,3 @@
     [[ "$nome" =~ ^[a-zA-Z0-9][a-zA-Z0-9_.-]*$ ]] || return 1
-    cmd=$(docker inspect "$nome" --format '{{.Path}} {{range .Args}}{{.}} {{end}}') || return $?
+    cmd=$(docker inspect "$nome" --format '{{.Path}} {{range .Args}}{{.}} {{end}}') || true
     cs=$(docker inspect "$nome" --format '{{.HostConfig.CpusetCpus}}') || return $?
```

**m_bw2_rc_fabricado**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -82,3 +82,3 @@
   timeout --foreground -k 5 "$limite" "$@" >"$arquivo_out" 2>&1 || rc=$?
-  printf '%s\n' "$rc" > "$arquivo_rc"
+  printf '%s\n' 0 > "$arquivo_rc"
 }
```

**m_bw2_morde**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -136,3 +136,3 @@
 assert len(achadas) == 1, 'a ancora do caso que MORDE saiu do inventario: %d' % len(achadas)
-io.open(P, 'w', encoding='utf-8').write(t.replace(achadas[0], ''))
+io.open(P, 'w', encoding='utf-8').write(t)
 PYEOF
```

**m_bw2_montagem_fora**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -172,3 +172,3 @@
         origem=$(realpath -e -- "${argumento%:/app/staticfiles:ro}") || return 1
-        [[ "$origem" == "$copia/"* || "$origem" == "$arvore/"* ]] || return 1
+        :
         [[ -d "$origem" && "$origem" != *:* ]] || return 1
```

**m_bw2_montagem_rw**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -170,4 +170,4 @@
       -v)
-        [[ -z $estatico && "$argumento" == /*:/app/staticfiles:ro ]] || return 1
-        origem=$(realpath -e -- "${argumento%:/app/staticfiles:ro}") || return 1
+        [[ -z $estatico && "$argumento" == /*:/app/staticfiles:* ]] || return 1
+        origem=$(realpath -e -- "${argumento%:/app/staticfiles:*}") || return 1
         [[ "$origem" == "$copia/"* || "$origem" == "$arvore/"* ]] || return 1
```

**m_bw2_socket**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -155,3 +155,3 @@
   fi
-  "${limite_cmd[@]}" bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
+  "${limite_cmd[@]}" bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run --ro-bind /run/docker.sock /run/docker.sock \
     "${montagem[@]}" "${git_mount[@]}" --chdir "$copia" --setenv TMPDIR /tmp "$@" </dev/null
```

**m_bw2_teto**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -29,3 +29,3 @@
       test_publicacao_sem_nome.sh) teto=$((teto - ${SELOS_NOMES_GASTO:-0})) ;;
-      test_cpuset_de_teste.sh) teto=$((teto - ${SELOS_CPUSET_GASTO:-0})) ;;
+      test_cpuset_de_teste.sh) : ;;
       test_inventario_pessoal_no_commit.sh) teto=$((teto - ${SELOS_INVENTARIO_GASTO:-0})) ;;
```

**m_bw2_recursos_candidata**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -269,3 +269,3 @@
       # A fonte de recursos é a mesma do executor confiável, jamais da candidata.
-      source "$porta/recursos.sh" >/dev/null 2>&1 || recursos_ok=0
+      source "$copia/bin/recursos.sh" >/dev/null 2>&1 || recursos_ok=0
     fi
```

**m_bw2_sem_bwrap_sem_viva**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -231,3 +231,3 @@
 command -v bwrap >/dev/null || { echo 'SELOS HOST: bwrap indisponível' >&2; exit 1; }
-[ -d "$viva" ] || viva=$copia
+if ! [ -d "$viva" ]; then selos_host "$copia/bin/tests"; exit $?; fi
 montagem=(--ro-bind "$copia" "$viva")
```

**m_bw2_sem_preparo_app**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -119,3 +119,3 @@
   [[ ! -L "$app_inventario/logs" ]] || return 1
-  if [ ! -d "$app_inventario/logs" ]; then
+  if false; then
     app_inventario="$trabalho/app"
```

**m_bw2_opcao_arbitraria**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -180,3 +180,3 @@
         esac ;;
-      *) return 1 ;;
+      *) : ;;
     esac
```

### Commits reservados ao Code [nao verificado]

O RED foi executado antes da cura. A proibição expressa de `git commit` no brief impediu a criação dos dois commits. [nao verificado]

Corpo do RED:

```text
LEI-AKITA — padrão juiz único: cobrar a fronteira MUNDO pela porta real.

OBRA: SELOS-LENTOS-CENSO-300
```

Corpo da cura:

```text
LEI-AKITA — padrão juiz único: medir no executor confiável e preservar o julgamento pelos selos.

OBRA: SELOS-LENTOS-CENSO-300
```

Arquivos entregues: [executor](../bin/suite_impacto_host.sh) e [RED](../bin/tests/test_suite_impacto_host_mundo.sh).

## 18/12 03:11 · sessao a2eaa70b81ac · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: cura e REDs escritos | execução [nao verificado] | próximo Code e opus | onde `app/chamados/services/disputa_emissao.py:1417`

**k12 — B3 residual**

- Repasse considera as identidades vivas nas duas condições de recusa. `app/chamados/services/disputa_emissao.py:1219,1417`
- Ambos os dedups datados excluem a via de desligamento. `app/chamados/services/disputa_emissao.py:332,423,444`
- Quatro novos REDs cobrem o repasse de dois dias, a disputa reaberta, o complemento filtrado e as entradas pendentes. `app/chamados/tests/test_desligado_porta_do_chamado.py:423,481,518,552`

O [r.md](./r.md) contém oito mutantes independentes em blocos diff nomeados, incluindo a retirada de cada registro de dedup, das condições do repasse e da exclusão da via de desligamento.

**Validação:** sintaxe conferida. Suite, motivo dos REDs e morte dos mutantes [nao verificado]. Commits pendentes conforme a proibição expressa do brief. [nao verificado]

## 18/12 03:10 · sessao 4b4ae02914c7 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: lei | onde: app/ponto/models.py:490

**A fotografia da R4 deixou de ser reproduzível na leitura apresentada.** A existência de uma cópia histórica recuperável na sombra permanece [nao verificado].

| Comp. | Universo R4 → R5 | Afetados R4 → R5 | FN R4 → R5 |
|---|---:|---:|---:|
| 10 | 653 → 653 | 161 → 162 | 13 → 14 |
| 11 | 614 → 614 | 0 → 0 | 0 → 0 |
| 12 | 591 → 594 | 4 → 0 | 4 → 0 |

Fonte: `x_5_le_estrat4.md:8-10` e `x_3_saida_estrat5.txt:3`.

### Como conferir a fotografia

- `ponto_fechamentomensal` — chave única por colaborador, mês e ano. `derivado_em` pode ser apagado por invalidação. `app/ponto/models.py:459-490`, `app/ponto/services/fechamento.py:2038`.
- `inteligencia_metricasnapshot` — campos `chave`, `data_ref` e `detalhe` permitem armazenar fotografias datadas. Registro específico da R4 [nao verificado]. `app/inteligencia/models.py:81-109`.
- A reconstrução completa da sombra substitui o banco anterior. A incremental substitui registros da janela. A identificação da fotografia exige conferir `SOMBRA_DUMP_SHA256`, `SOMBRA_REFEITA` e `SOMBRA_INCREMENTAL_EM` contra os da R4, cujos valores estão [nao verificado]. `bin/sombra.sh:348-349,427-430,214`, `bin/sombra_incremental.sh:61-66`.

A identidade dos 17 FN históricos permanece [nao verificado]. O roteiro R6 fica condicionado à disponibilidade comprovada dessa base, conforme a decisão de `x_1_le_estrat5.md`, seção 2.

**Linha para o RELATO**

lei: FOLHA-ESTRATIFICA-1712-1845 | R4: 17 FN (10=13, 12=4); R5: 14 FN, zero recuperação demonstrada, base histórica não reproduzida. (B) Fechar pelas donas da R4 e encaminhar os 17 resíduos históricos ao DP, aceitando a certificação causal incompleta. (C) Redesenhar a recuperação histórica, com custo adicional e recuperação [nao verificado]. L-099 e L-113 destinam divergências; o aval exige prova causal. `app/docs/LEIS.md:124,160`, `app/docs/CORTES.md:713`, `CLAUDE.md:219-221`.

## 18/12 03:08 · sessao b0cd285e658f · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: rodada 6 restrita à reprodução da base e à conclusão dos 17 FN | onde: app/docs/PROMPTS.md:3982

## 1. Resultado da rodada 5

**Zero FN recuperado e zero FP introduzido pelo atributo testado.** `x_1:3`, `tabela_final.escala_certa_do_dia_alterada_apos_lavra.{colabs:0,fn_r4_recuperados:0,fp:0}` nas três competências.

Contudo, a investigação dos 17 FN históricos ficou inconclusiva.

| Competência | Universo R4 → R5 | Afetados R4 → R5 | FN R4 → R5 |
|---|---:|---:|---:|
| 10 | 653 → 653 | 161 → 162 | 13 → 14 |
| 11 | 614 → 614 | 0 → 0 | 0 → 0 |
| 12 | 591 → 594 | 4 → 0 | 4 → 0 |

Fontes: `x_3_le_estrat_4.md:8-10`, `x_1:3`, chaves `universo_comparavel`, `afetados` e `matriz_r5.FN`.

### Por que a 12 zerou?

O roteiro define novamente os afetados comparando o gravado disponível com o recálculo da passada. O universo consulta o cadastro vigente, e o motor carrega células, batidas e ausências disponíveis nessa execução. Fixar `AGORA` não restaura uma fotografia histórica do banco. `x_2`, função `medir`; `app/ponto/services/fechamento.py:563,723,814-850`.

Na 12, tanto o universo gravado quanto o recalculado cresceram três pessoas. O juiz encontrou zero divergências entre os 594 comparáveis. Consequentemente, `investigacao_fn_r4` ficou vazio e os quatro FN históricos ficaram sem contraprova demonstrada. `x_1.2026-12:{afetados:0,universo_comparavel:594,investigacao_fn_r4:{},r4_reproduzida:false}`; `x_3_le_estrat_4.md:10`.

**Diagnóstico:** há um defeito metodológico no roteiro para reproduzir a população histórica. A causa efetiva da mudança dos números entre as duas execuções permanece [nao verificado].

Na 10, a investigação encontrou estas lacunas sobrepostas.

| Lacuna | FN |
|---|---:|
| Ata monetária anterior sem foto | 13 |
| Régua sem cadeia aplicável | 9 |
| Previsão histórica sem foto | 4 |
| Referência da lavra ausente | 1 |

Fonte: `x_1.2026-10.lacunas_nos_fn`. A impossibilidade definitiva de recuperar essas fontes permanece [nao verificado].

## 2. Decisão pelo LACO (c)

**DECIDIDO PELA LEI app/docs/PROMPTS.md:3982 e app/docs/CORTES.md:706 — opção (a), rodada 6 limitada à conclusão da investigação autorizada | contestavel.**

Fundamentos:

- TRES-LEIS determina o encerramento pelas donas da R4 e a investigação dos 17 FN históricos. A R5 deixou a investigação da 12 inconclusiva. `app/docs/PROMPTS.md:3982`; `x_1.2026-12.investigacao_fn_r4:{}`.
- O resíduo da 10 permanece acima do limite de dez colaboradores. Na R4, três dos 13 FN mudariam a projeção TXT. O dinheiro efetivamente exportado errado permanece [nao verificado]. `app/docs/CORTES.md:706`; `x_3_le_estrat_4.md:45`.
- A L-099 destina divergências de cadastro e batida ao admin. A atribuição dessas causas aos FN residuais permanece [nao verificado]. `app/docs/LEIS.md:124`.

**O que muda na R6:**

1. Conferir a disponibilidade da fotografia utilizada pela R4. Disponibilidade [nao verificado].
2. Validar a reprodução do universo, dos rótulos e das donas antes das contraprovas, utilizando a mesma porta real no universo inteiro.
3. Executar a investigação histórica pendente, discriminando cadeia ausente, cadeia inaplicável, juiz inalterado e juiz alterado sem efeito mensal. `app/escala/services/escala_certa.py:31-51`.

Se a fotografia estiver indisponível, haverá uma lacuna real para dispensar a investigação restante. Nesse caso, caberá o seguinte registro, conforme `CLAUDE.md:219-221`.

> lei: FOLHA-ESTRATIFICA-1712-1845 | R4: 17 FN (10=13, 12=4); R5: 14 FN, zero recuperação demonstrada, base histórica não reproduzida. (B) Fechar pelas donas da R4 e encaminhar os 17 resíduos históricos ao DP, aceitando a certificação causal incompleta. (C) Redesenhar a recuperação histórica, com custo adicional e recuperação [nao verificado]. L-099 e L-113 destinam divergências; o aval exige prova causal. app/docs/LEIS.md:124,160; app/docs/CORTES.md:713.

## 3. Tabela disponível para o RELATO

Minutos absolutos observados por campo. T = trabalhadas, N = noturnas, I = intrajornada indenizada, E = extras, E100 = extras 100%, EF = extras 100% feriado, EN = extras 100% noturnas.

| Comp. | Causa | Colabs | Minutos absolutos |
|---|---|---:|---|
| 10 | Cauda do turno | 133 | T 7.350 · N 2.534,4 · E/E100/EF 11,4 cada · EN 124,2 · atraso 57,6 · previstos 420 · DSR 11,028 |
| 10 | Dobra de feriado | 8 | T 1.268,4 · N 102,6 · I 60 · E/E100/EF 1.296,6 cada · EN 90 |
| 10 | Liberação L-097 | 11 | T 1.639,2 · N 102,6 · I 60 · E/E100/EF 4.375,8 cada · EN 90 |
| 11 | Todas | 0 | 0 |
| 12 | Causas comprovadas | 0 | 0 |

Fonte: `x_1:3`, `tabela_final.*.{colabs,minutos_observados.absolutos}`. A união das donas tem 148 colaboradores, descontadas quatro sobreposições. `x_1.2026-10.matriz_r5.VP:148`; `x_3_le_estrat_4.md:38`.

| Comp. | Resíduo | Colabs | Minutos absolutos |
|---|---|---:|---|
| 10 | Histórico R4 | 13 | T 1.565,4 · abonados 1.014 · BH 610,2 · saída antecipada 570,6 · E/E100/EF 236,4 cada · atraso 60,6 · I 60 · N 0,6 |
| 10 | Observado R5 | 14 | T 2.026,2 · abonados 1.014 · BH 610,2 · saída antecipada 570,6 · E/E100/EF 236,4 cada · atraso 60,6 · I 70,2 · N 0,6 |
| 11 | R4 e R5 | 0 | 0 |
| 12 | Histórico R4 | 4 | T 3.259,2 · I 14,4 |

Fontes: `x_3_le_estrat_4.md:45-47`; soma de `x_1.2026-10.residuo_sem_causa_provada.*.minutos_observados.absolutos`.

**Pronto parcial:** 09 como controle indeterminado por corte expresso, 148 afetados com donas identificadas, FP zero e investigação histórica residual pendente. FOLHA-ONLINE encerrada sem pouso. `app/docs/PROMPTS.md:3982`; `app/docs/RELATO.md:25`; `app/docs/BACKLOG.md:2618`.

## 18/12 03:07 · sessao 5c58c445e33c · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: rodar m9_trava_depois e c7_passada_unica rebaseado | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43

## BLOQUEIO

**B3 curado na c9.** A consulta que autoriza a escrita do retrato está serializada com a entrega do TXT. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42–60`.

### 1. Trava compartilhada

- A entrega abre a transação, trava a Empresa, passa pela porta e registra o TXT. `app/folha/views.py:105,136–141,279–282`.
- A medição usa a mesma função `travar_entrega`, que adquire `select_for_update(no_key=True)` sobre a Empresa. Consulta a entrega sob essa trava e conserva-a durante a gravação do retrato e do carimbo. `app/folha/export.py:599–618`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42–60,255–257`.
- O chamador de produção de `_atualizar_retrato_he` é único. Tanto a criação do retrato quanto a relavra individual passam pela nova guarda. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:49–60,256`.

### 2. Ordem das travas

Censo dos caminhos pertinentes:

| Caminho | Ordem efetiva | Evidência |
|---|---|---|
| POST de entrega | Empresa, leitura simples do retrato | `app/folha/views.py:136,188`, `app/folha/export.py:1127`, `app/ponto/services/he_pendente_lavrado.py:313–319` |
| Comando de medição | Empresa → retrato | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–60` |
| Revogação da recusa automática, competência guardada | Empresa → colaborador → lavra mensal → retrato | `app/ponto/portas/he.py:151–167,549–550`, `app/ponto/services/fechamento.py:2161–2171` |
| Publicação do lote de HE | Retrato | `app/ponto/services/he_pendente_lavrado.py:211–235` |
| Regeração do TXT | Empresa, leitura simples do retrato | `app/folha/management/commands/regerar_txt_dominio.py:65–67,89`, `app/folha/export.py:826–827,1127` |

A ausência de retrato também está protegida por trava consultiva transacional. `app/ponto/services/he_pendente_lavrado.py:268–283`.

Nenhum portador das duas travas identificado adquire retrato antes de Empresa. Deadlock efetivamente reproduzido ou ausência global de deadlocks [nao verificado].

**Ressalva de alcance:** o publicador anterior do cron de HE continua adquirindo somente a trava do retrato, com a seleção das competências realizada antes da publicação. É um caminho independente do comando alterado pela c9. `app/ponto/management/commands/lavrar_he_pendente.py:34–38`, `app/ponto/services/he_pendente_lavrado.py:225–235,330–347`. Ocorrência de corrida desse caminho em produção [nao verificado].

### 3. RED e `m9_trava_depois`

**O RED distingue a ordem das operações.**

A chamada passa pelo comando real, com os escritores reais. A entrega concorrente é simulada mediante `ExportacaoDominio.registrar` dentro da interceptação da consulta. `app/folha/tests/test_he_retem_so_o_colab.py:112–134,411–445`.

- **c9:** a Empresa consta em `entregas_travadas()`. A entrega simulada antecede a consulta real, que retorna verdadeiro e impede a relavra. `app/folha/tests/test_he_retem_so_o_colab.py:426–428`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–45`.
- **c8b e m9:** a consulta retorna falso antes da entrega simulada. A execução prossegue para criar o retrato ou alterar os minutos de 19 para 35. A igualdade exigida na linha 449 deve falhar nos dois subcasos. `app/folha/tests/test_he_retem_so_o_colab.py:429–449`.

O anexo informa 163 testes verdes na candidata e duas falhas do novo teste no RED. `x_9_red.txt:1–4`. A linha exata das falhas, a concorrência entre conexões independentes e a morte executada de m9 estão [nao verificado]. [nao verificado]

## FILA

### 4. `c7_passada_unica`

**Manter o mutante.** A proteção da passada única é independente da ordem das travas. O teste com retrato ausente e o teste de alteração dos minutos devem matar a segunda medição pela asserção `medir.assert_called_once()`. `app/folha/tests/test_he_retem_so_o_colab.py:132,387–409`.

Patch rebaseado, conservando a cura c9 e reintroduzindo exclusivamente o comportamento do mutante x4. O `git apply --check` retornou 0 na cópia fornecida, nos trechos abaixo. A identidade Git do HEAD está [nao verificado].

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -436,6 +436,7 @@
     dif_gravado_x_grade = []
     he_pendente = []
     colabs_he_medidos = []
+    retidos_por_he = set()
     _vistos = set()
 
     def _medir_dia_pago(c, fech, badge=None):
@@ -541,6 +542,8 @@
         if not esta_desligado(c):
             colabs_he_medidos.append(c.pk)
             he_pendente.extend(pendencias_he_da_janela(esp.get('dias'), ini, fim, c.pk))
+        if it['status'] != 'entra':
+            retidos_por_he.add(c.pk)
         universo += 1
         fech_do_colab = _FechM.objects.filter(colaborador=c, mes=mes, ano=ano).first()
         r = esp.get('resumo') or {}
@@ -764,6 +767,7 @@
         # A medição conserva as pontas e os dias. O cadastro controla a retenção individual no juiz do TXT.
         'he_pendente': he_pendente,
         '_colabs_he_medidos': colabs_he_medidos,
+        '_retidos_por_he': sorted(retidos_por_he),
         'he_pendente_trava_dias': _he_trava_dias,
         'he_pendente_trava': bool(getattr(empresa, 'he_pendente_trava_export', False)),
         # A SOMA SE DECOMPOE PORQUE ELA MISTURA DOIS UNIVERSOS (O292, 16/10). Cinco testemunhas sao da
diff --git a/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py b/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
--- a/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
+++ b/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
@@ -39,10 +39,10 @@
 
     if '_colabs_he_medidos' not in medicao or not empresa.janela_he_ativa:
-        return
+        return False
     with transaction.atomic():
         travar_entrega(empresa.pk)
         if competencia_entregue(empresa.pk, mes, ano):
-            return
+            return False
         vivos = {cid: {} for cid in medicao['_colabs_he_medidos']}
         for ponta in medicao['he_pendente']:
             vivos[ponta['colab']][ponta['dia']] = ponta['minutos_do_dia']
@@ -58,6 +58,11 @@
         desatualizados = [cid for cid, dias in vivos.items() if dias != gravados.get(cid, {})]
         for colab in Colaborador.objects.filter(pk__in=desatualizados).select_related('empresa').order_by('pk'):
             relavrar_colaborador(colab, mes, ano)
+    if not medicao['he_pendente_trava']:
+        return False
+    retidos_medidos = set(medicao['_retidos_por_he'])
+    retidos_vivos = {cid for cid, _ in medicao['he_pendente_trava_dias']}
+    return snapshot is None or bool(desatualizados) or retidos_medidos != retidos_vivos
 
 
 class Command(BaseCommand):
@@ -251,10 +256,15 @@
                 # `concluir` e atomico: levantou, nada dele ficou (nem carimbo, nem estado) -- a tentativa
                 # segue EM_CURSO e `encerrar` a da por FALHOU.
                 try:
-                    r = medir(emp, mes, ano)
-                    with transaction.atomic():
-                        _atualizar_retrato_he(emp, mes, ano, r)
-                        res = concluir(emp, mes, ano, linha, r)
+                    for _ in range(2):
+                        r = medir(emp, mes, ano)
+                        with transaction.atomic():
+                            if _atualizar_retrato_he(emp, mes, ano, r):
+                                continue
+                            res = concluir(emp, mes, ano, linha, r)
+                            break
+                    else:
+                        raise RuntimeError('O retrato de HE mudou durante a conferência. Confira novamente.')
                 except Exception as e:                      # noqa: BLE001 -- empresa sem TXT nao derruba
                     if not self._fechar(emp, _pe.encerrar, linha, _pe.FALHOU, motivo='nao pude medir: %s' % e):
                         sem_registro.append(emp.pk)
@@ -274,7 +284,7 @@
                 continue
             for k in sorted(r):
                 v = r[k]
-                if k in ('falhas', '_colabs_he_medidos'):
+                if k in ('falhas', '_colabs_he_medidos', '_retidos_por_he'):
                     continue                                # o veredito; somado abaixo
                 if isinstance(v, bool):                     # ANTES do int: True e int em Python
                     flag[k] = v
```

### 5. Fila anterior

Mantida a contagem de cinco itens de x2. A enumeração individual depende de `x_5_decisao_escalonada.md`, ausente dos anexos fornecidos [nao verificado].

Nos pontos identificáveis do laudo anterior:

- B1 conserva as testemunhas dos retidos por HE e o teste da decisão posterior ao carimbo. `app/folha/porta_export.py:532–627`, `app/folha/tests/test_he_retem_so_o_colab.py:201–219`.
- B8 conserva a documentação e a asserção correspondente. `app/ponto/services/he_pendente_lavrado.py:14–18`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:70`.
- A batida conserva `serializar=True` e o teste de preservação do retrato entregue. `app/ponto/registro_batida.py:254–262`, `app/folha/tests/test_he_retem_so_o_colab.py:452–490`.
- A passada única permanece. A igualdade entre a medição inicial e a apuração posterior ainda depende da estabilidade dos dados. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:254–257`, `app/ponto/services/he_pendente_lavrado.py:299–310`. Incidência em produção [nao verificado].

**Veredito:** liberar a c9 para a cadeia de mutantes. A correção do bloqueio residual está demonstrada na árvore. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42–60`. Resultado da cadeia [nao verificado].

## 18/12 03:02 · sessao 1ae29e7d66cb · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: cascata de ocupação da véspera amplia o escopo | proximo: reduzir | onde: app/ponto/turnos.py:1277

**DECIDIDO PELA LEI MENOS-E-MAIS + LEI-AKITA 9 + L-085: opção (b) | contestável.** `CLAUDE.md:175-180`, `CLAUDE.md:31-32`, `app/docs/LEIS.md:119`.

## 1. Fundamento da decisão

A obra MOTOR-LE-O-TURNO pediu que motor e DiaPago leiam o par e o dia exclusivamente do juiz existente. A fatia atual autorizou transformar o teto previsto mais 4 h em aviso, conservando o corte de 26 h, para toda a classe de jornadas. `app/docs/BACKLOG.md:2537`, `app/docs/CORTES.md:707`.

Os laudos t7 e t8 demonstram que a consulta à lista modificada introduziu uma dependência entre julgamentos de turnos distintos. Um fecho pode liberar ou ocupar a véspera e alterar o dia, o teto e o C9 do próximo turno. `app/ponto/turnos.py:1075-1084`, `app/ponto/turnos.py:1163-1168`, `app/ponto/turnos.py:1277-1281`.

A L-085/O195 determina a pertença pelo envelope da véspera disponível. A L-020 estabelece a soberania dos marcos da célula e a L-087 determina o papel das batidas. A precedência entre ocupações sucessivamente modificadas pelos pós-passes permanece [nao verificado]. `app/docs/LEIS.md:71,119,121`, `app/ponto/turnos.py:298-307`.

- **Continuar:** existem pelo menos duas figuras adicionais demonstradas pela t8, além da composição O68b→O95. A quantidade total de casos restantes e o fechamento dessa lista estão [nao verificado].
- **Redesenhar:** exigiria definir a precedência entre turnos concorrentes pela mesma véspera, preservando a guarda BUG-145/O195. O benefício desse redesenho na frota está [nao verificado]. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:149-158`.
- **Reduzir:** retira a dependência introduzida pela t7 na ocupação e preserva a cura individual decidida em x_3 pelo juiz existente. `app/ponto/turnos.py:319,1075,1163,1277`.

## 2. Mudança proposta em `turnos.py`

| Linhas | Mudança |
|---|---|
| 1237 e 1277-1281 | Retirar `turnos_atuais`. A consulta usa a lista original, mantendo a exclusão do próprio turno. |
| 1075 e 1163 | Chamar `vespera(cur, excluir=t)` e conservar a reconstrução por `_mk` com a saída efetiva. |
| 1478-1481 | Guardar o resultado do O68b em variável intermediária. Atribuir novamente `turnos` somente após o O95 terminar. Assim, ambos consultam a mesma lista original. |
| 1484-1485 | Carimbar o excesso pelo `data_turno` resultante. |

As duas pós-passagens já trabalham sobre cópias da lista. Isso permite congelar a consulta de ocupação sem introduzir outro juiz ou mecanismo de resolução de cascatas. `app/ponto/turnos.py:1040,1149,1277-1281`.

A correção individual de x_3 permanece: saída às 11h ou 13h migra para D+1 quando excede o envelope da véspera; saída às 09h30 permanece em D quando disponível. `app/ponto/tests/test_teto_vira_aviso.py:100-118,148-171`.

## 3. RED da redução

Os seguintes resultados são expectativas derivadas estaticamente dos laudos e do código. Execução [nao verificado].

| Caso | Expectativa para o segundo turno |
|---|---|
| x_2 — O95 libera véspera | D+1, teto 270 min, C9 presente. |
| x_1/A — O68b libera véspera | D+1, teto 285 min, C9 presente. |
| x_1/B — fecho anterior ocupa véspera | D, teto 732 min, C9 ausente. |
| O68b libera véspera antes do O95 | O95 conserva a ocupação original. |

Referências: `app/ponto/turnos.py:73-89,177-189,1075,1163,1277-1281`.

Reformular o selo `test_o95_vespera_liberada_pelo_fecho_anterior` conforme a decisão de escopo, acrescentar as duas figuras da t8 e um caso misto O68b→O95. O mutante que restaura a consulta a `out` deve morrer por asserção de dia, `cross_meianoite`, teto e C9. `app/ponto/tests/test_teto_vira_aviso.py:121-146`.

Conservar os selos da ocupação por turno aberto, do envelope absoluto, do limite subsidiário e da cura individual de x_3. `app/ponto/tests/test_teto_vira_aviso.py:69-118,148-219`.

## 4. Custo e lista ao DP

Impacto **sintético da redução em relação à t8**, exclusivamente sobre os contraexemplos fornecidos.

| Caso | Migração | Vão do par | Teto antes → depois | C9 |
|---|---|---:|---:|---|
| x_2 | D → D+1 | 330 min | 732 → 270 | Ganha 60 min de excesso |
| x_1/A | D → D+1 | 300 min | 732 → 285 | Ganha 15 min de excesso |
| x_1/B | D+1 → D | 570 min | 270 → 732 | Perde 300 min de excesso |

Derivação dos anexos pelo cálculo do teto e carimbo em `app/ponto/turnos.py:73-89,172-189`.

O corte original registra 9 colaboradores, 2.404 minutos nos dez domingos e 31 pares cortados nas competências 10 a 12. Essa medida refere-se à obra do teto. O impacto específico das migrações de ocupação permanece [nao verificado]. `app/docs/CORTES.md:707`.

A lista ao DP deve conter colaborador, batidas do par, dia anterior e proposto, competência, teto, C9, minutos por rubrica e dono. A lavra existente já consulta dia, competência, vínculo e dono. `app/ponto/services/teto_na_lista.py:56-74`, `app/docs/LEIS.md:124`.

As diferenças em competência exportada seguem para Pauta DP, com os dois valores, pela L-092. `app/docs/LEIS.md:127`.

**Condição pendente:** o corte LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência antes da escolha definitiva. A incidência das cascatas, o impacto financeiro e o atendimento ao limite de dez colaboradores estão [nao verificado]. A redução é a direção proposta pelo escopo literal e pela MENOS-E-MAIS. `app/docs/CORTES.md:703`, `CLAUDE.md:233-238`.

Leitura estática concluída. RED, GREEN, mutantes e identidade Git do hash [nao verificado]. Nenhum arquivo alterado.

## 18/12 03:02 · sessao 61445878555b · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar B3 no repasse e provar o dedup de identidade viva | onde: app/chamados/services/disputa_emissao.py:1406

## BLOQUEIO

**B3 — A cura da emissão ficou incompleta no repasse.**

A emissão passou a distinguir perguntas recusadas de identidades deduplicadas. O repasse continua usando apenas `tentativas`, `pendentes` e `identidades_recusadas`. Ainda pode levantar `RepasseSemPerguntas` quando parte das identidades solicitadas já possui pergunta viva. `app/chamados/services/disputa_emissao.py:746` · `app/chamados/services/disputa_emissao.py:1406`

O contraexemplo pode partir da própria fixture de dois dias existente:

- D1 possui identidades encerradas por desligamento.
- D2 já possui as perguntas vivas nascidas no repasse anterior.
- Um novo repasse examina ambos. Para D2, `_ja_perguntou` confirma a existência da pergunta viva, mas `_criar_pergunta_se_couber` retorna antes de registrar a tentativa. Para D1, a porta devolve `None`, registrado em `tentativas`.
- A condição final levanta `RepasseSemPerguntas` e a tela comunica recusa.

`app/chamados/tests/test_desligado_porta_do_chamado.py:314` · `app/chamados/services/disputa_emissao.py:909` · `app/chamados/services/disputa_emissao.py:926` · `app/chamados/services/disputa_emissao.py:1409` · `app/chamados/services/acoes_disputa.py:232`

Há ainda outra insuficiência no mesmo B3. Os dois registros em `identidades_vivas` usam `.exists()` excluindo apenas `VIAS_FORA_DO_FATO`, que contém `duplicata` e `motivo_retratado`. Uma pergunta encerrada por desligamento também satisfaz essa consulta. Uma disputa histórica pode voltar a ser aberta administrativamente após a readmissão, conservando suas perguntas anteriores. Portanto, existe produtor de produção para esse estado. `app/chamados/models.py:2992` · `app/chamados/models.py:2642` · `app/chamados/services/acoes_disputa.py:271` · `app/chamados/services/disputa_emissao.py:420` · `app/chamados/services/disputa_emissao.py:441`

**Classificação:** entrega parcial de B3. Os dois defeitos pertencem à mesma decisão sobre identidade recusada e dedup bem-sucedido. Reprodução integrada e incidência em produção [nao verificado].

## 1. Retorno dos quatro bloqueios da k9

| Item | Veredito | Cura e RED |
|---|---|---|
| B1 — I6 | Curado | `app/chamados/management/commands/auditar_invariantes_chamados.py:51` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:377` |
| B2 — Cascade | Curado funcionalmente | `app/chamados/models.py:1109` · `app/chamados/models.py:1438` · `app/chamados/services/adesao.py:94` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147` |
| B3 — Rollback | Parcial | Emissão curada em `app/chamados/services/disputa_emissao.py:755`. RED em `app/api/tests/test_desligado_recusa_chamado.py:112`. Repasse pendente em `app/chamados/services/disputa_emissao.py:1409`. |
| B4 — Informativo | Curado no painel de vínculo | `app/colaboradores/views.py:318` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:324` |

O anexo x_9 informa 280 testes verdes na candidata e 16 falhas com a retirada das curas, incluindo os quatro REDs acima. A execução independente e a identidade criptográfica da árvore ensaiada ficam [nao verificado]. [nao verificado]

### B1 — Piso do I6

A via `desligamento` entra no piso declarado. O corte de `legado_sem_lastro` continua aplicado e o juiz de materialização continua devolvendo `False` para a pergunta liquidada. A mudança corrige a classificação do auditor sem conceder absolvição factual. `app/chamados/management/commands/auditar_invariantes_chamados.py:51` · `app/chamados/management/commands/auditar_invariantes_chamados.py:477` · `app/chamados/juizes.py:774`

O RED exige simultaneamente que as duas perguntas liquidadas estejam fora das violações e dentro do piso `desligamento`. `app/colaboradores/tests/test_desligamento_liquida_fio.py:376`

## 2. B2 — Retorno ao escopo da base

| Sítio | Estado conferido |
|---|---|
| `recusa_da_reabertura` | Removido o veto de cascade. `app/chamados/models.py:1438` |
| `_renascer_por_premissa_viva` | Veto local restaurado. `app/chamados/models.py:1109` |
| `sincronizar_adesao` | Veto local restaurado. `app/chamados/services/adesao.py:94` |
| Fixture B2d | `VIA_CASCADE` restaurada. `app/chamados/tests/test_b2d_resposta_visivel.py:22` |
| Fixture O261e | `VIA_CASCADE` restaurada. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269` |

O teste invertido cobre a readmissão e existe outro RED específico para o ativo cujo `batida_ausente` foi fechado por cascade. Este último executa `encerrar()` e `reabrir()` reais, controlando a premissa regularizada, e exige `em_analise`. `app/chamados/tests/test_desligado_porta_do_chamado.py:135` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147`

Na busca dos vetos produtivos de `VIA_CASCADE`, encontrei as duas guardas locais acima. Resta a comparação com a recusa `'cascade'` no consumidor de `reabrir()`, atualmente sem produtor correspondente. É sobra de código, incluída na fila de limpeza. `app/chamados/models.py:1494`

O texto congelado anterior também contém a guarda local de adesão. A comparação exata com `35ae89c42` fica [nao verificado], pois esta cópia está sem `.git`. `app/chamados/tests/e4b_c12_base.json:5`

## 3. B3 — Chamadores e rollback

| Chamador | Resultado |
|---|---|
| Dedup datado sem destino | Registra a identidade. `app/chamados/services/disputa_emissao.py:423` |
| Dedup com destino | Registra a identidade. `app/chamados/services/disputa_emissao.py:444` |
| `perguntar_entradas_pendentes` | Repassa os dois acumuladores. `app/chamados/services/disputa_emissao.py:301` |
| Emissão | Consome os dois acumuladores antes do rollback. `app/chamados/services/disputa_emissao.py:755` |
| Repasse | Omite `identidades_vivas` e conserva condição incompleta. **Bloqueio.** `app/chamados/services/disputa_emissao.py:1406` |
| Fábrica da célula | Chamada compatível com os parâmetros opcionais. `app/chamados/services/fabrica_da_celula.py:174` |
| Smoke | Chamada compatível com os parâmetros opcionais. `app/chamados/management/commands/smoke_chamados.py:105` |

Os dedups de motivo não datado e conversa também executam `continue` sem registrar o acumulador. A ocorrência de recusa mista nesses ramos por uma porta produtiva específica permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:345` · `app/chamados/services/disputa_emissao.py:462`

A exceção de repasse continua corretamente capturada fora do atomic, gravando `repasse_recusado` com `estrito=True`. O defeito está na condição que dispara a exceção. `app/chamados/services/disputa_emissao.py:1433`

**Ativo sem histórico de desligamento:** os retornos novos de recusa do nascimento exigem dono desligado ou canônica com a via própria. O novo rollback depende dessas recusas. Por esses caminhos, não identifiquei perda de disputa para um ativo que jamais passou pelo desligamento. `app/chamados/models.py:3504` · `app/chamados/models.py:3582` · `app/chamados/models.py:3831` · `app/chamados/services/disputa_emissao.py:755`

## 4. B4 — Autorização e caminhos alternativos

O painel importa exatamente `chamados.views._is_gestor`, que consulta `is_staff` e os grupos gestores. O histórico continua acessível com `ver_cadastro`, inclusive quando o informativo integral fica indisponível. `app/chamados/views.py:37` · `app/colaboradores/views.py:272` · `app/colaboradores/views.py:314` · `app/colaboradores/views.py:337`

O RED concede apenas `ver_cadastro`, exige a visibilidade do histórico e a ausência de pergunta e resposta. Depois adiciona o grupo gestor e exige os textos integrais. `app/colaboradores/tests/test_desligamento_liquida_fio.py:317`

**Demais leitores examinados:**

- A API de perguntas identifica o colaborador pelo usuário autenticado e entrega seu próprio histórico. `app/api/views.py:2487` · `app/api/views.py:2526`
- A API de mensageria exige token próprio e seleciona perguntas respondidas vivas. `app/api/views_mensageria.py:549` · `app/chamados/juizes.py:2009`
- O log de auditoria exige `ver_saude_sistema`. Seu template renderiza a descrição do evento. `app/core/views.py:684` · `app/templates/core/log_auditoria.html:73`
- O modal direto exige `_is_gestor`. Contudo, existe outro caminho pelo POST de `reabrir_disputa_supervisao`, descrito na fila F6. `app/chamados/views.py:883` · `app/chamados/views.py:1421`

Não encontrei outro leitor do JSON integral associado a `historico_vinculo_id`. A inexistência absoluta de exposição por exportações ou integrações permanece [nao verificado].

## 5. F4 — Predicado e documentação

As três substituições da k10 conservam o valor da comparação, pois `encerrada_no_desligamento()` equivale à igualdade com `VIA_DESLIGAMENTO`. `app/chamados/models.py:3080`

- Juiz de materialização: `app/chamados/juizes.py:774`.
- Declaração por texto: `app/chamados/services/declaracao_texto.py:291`.
- Estado de aplicação: `app/chamados/services/materializacao.py:978`.

A docstring de `abrir` agora declara corretamente `(None, False)` para a canônica encerrada por desligamento, conforme o retorno real da porta. `app/chamados/models.py:3428` · `app/chamados/models.py:3583`

Ainda existe uma comparação direta de instância em `universo_da_liquidacao`. Seu valor é equivalente à negação do método. `app/colaboradores/services/desligamento.py:286`

## 6. FILA

| Item | Veredito |
|---|---|
| F1 — Cronologia desconhecida | Continua no dry. I5a depende dos automáticos classificados. Sem piora identificada. `app/chamados/management/commands/auditar_invariantes_chamados.py:664` · `app/chamados/management/commands/reparar_passivo_desligamento.py:58` |
| F2 — Escritores manuais | Conservam o problema das fotografias antigas. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41` · `app/chamados/management/commands/relavrar_via_i6.py:102` |
| F3 — Ampliação tardia de travas | A releitura ocorre antes das recusas de reabertura. A mudança do veto cascade não introduz nela nova aquisição. Deadlock efetivo [nao verificado]. `app/chamados/models.py:1476` · `app/chamados/models.py:1565` · `app/chamados/services/disputa_emissao.py:2346` |
| F5 — Selos textuais | Conservam as limitações anteriores. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` |
| F4 — Limpeza residual | Comparação direta da via e consumidor órfão da recusa cascade. `app/colaboradores/services/desligamento.py:286` · `app/chamados/models.py:1494` |
| F6 — Modal alternativo | Caminho de autorização a conferir, detalhado abaixo. `app/chamados/views.py:1421` |

**F6:** na recusa de permissão do POST de reabertura, `_responder` pode renderizar o modal completo em HTMX. `contexto_parcial_fio` atribui `is_gestor=True`, carrega o fio e o template renderiza a resposta integral. Perguntas de disputas abertas entram nessa carga. `app/chamados/views.py:1421` · `app/chamados/views.py:1428` · `app/chamados/services/fio.py:331` · `app/chamados/services/fio.py:727` · `app/templates/chamados/partials/modal_fio.html:222`

Esse caminho de renderização é anterior à volta k10, documentado na obra E4D. Classifico em fila por ausência de regressão demonstrada no delta examinado. A comparação exata com a base e um RED integrado dessa exposição ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:57839`

## 7. Mutantes

| Mutante | Mordida conferida por inspeção |
|---|---|
| `k7_m1` | O veto central que retirava desapareceu. Justificativa de retirada coerente. `app/chamados/models.py:1438` |
| `k6_02_reabertura` | Continua existindo a guarda de desligado na reabertura. Patch rebaseado e mordida específica [nao verificado]. `app/chamados/models.py:1440` |
| `k6_bloqueio_4_supressao_por_motivo` | Continua existindo o teste de repasse parcial por identidade. Patch rebaseado e mordida específica [nao verificado]. `app/chamados/tests/test_desligado_porta_do_chamado.py:314` |
| `k10_piso_i6` | A retirada da via do piso contraria diretamente as asserções do I6. `app/colaboradores/tests/test_desligamento_liquida_fio.py:377` |
| `k10_cascade_na_porta` | O veto central impede os dois REDs de reabertura. `app/chamados/tests/test_desligado_porta_do_chamado.py:135` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147` |
| `k10_sem_identidades_vivas` | Restaura o rollback indevido da emissão. O RED cobre emissão e API. `app/api/tests/test_desligado_recusa_chamado.py:112` · `app/api/tests/test_desligado_recusa_chamado.py:116` |
| `k10_sem_guarda_gestor` | A retirada da guarda expõe o texto ao leitor cadastral. `app/colaboradores/tests/test_desligamento_liquida_fio.py:324` |

O mutante B3 apresentado no x_6 prova a necessidade do acumulador da emissão como conjunto. A cobertura independente de cada `continue` e do repasse permanece insuficiente. `app/chamados/services/disputa_emissao.py:423` · `app/chamados/services/disputa_emissao.py:444` · `app/chamados/services/disputa_emissao.py:1406`

A bateria desta volta não foi executada neste laudo.

## 8. Adendo k11 — Selos

**Ajustes procedentes.** Os três sítios de `_gravar_estado` coincidem com as linhas nominais atualizadas. `CORPO` possui nove entradas e `EXCECOES` está vazio. `app/chamados/tests/e4b_c12_ast.py:19` · `app/chamados/models.py:1547` · `app/chamados/models.py:1845` · `app/chamados/models.py:1865`

| Selo | Mordida preservada |
|---|---|
| Escritor único | Sítio fora da porta continua entrando nas violações. Botão direto, `update`, aliases, `save`, `bulk_update` e ato avaliado antecipadamente continuam cobertos. `app/chamados/tests/e4b_c12_ast.py:222` · `app/chamados/tests/test_e4b_c12_selo.py:48` · `app/chamados/tests/test_e4b_c12_selo.py:77` |
| Identidade da base | Continua exigindo RED individual por sítio congelado e zero escritor adicional na árvore atual. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` |
| Lápide legado | `_PD.VIA_DESLIGAMENTO` lê a constante real antes da substituição temporária do modelo. Permanecem as provas do acervo, do carimbo posterior ao corte e da via estranha. `app/chamados/tests/test_selo_lapide_legado.py:71` · `app/chamados/tests/test_selo_lapide_legado.py:83` · `app/chamados/tests/test_selo_lapide_legado.py:94` |

O selo textual da lápide conserva sua abrangência anterior sobre atribuições diretas. O corte do I6 mantém a detecção de carimbo posterior. `app/chamados/tests/test_selo_lapide_legado.py:37` · `app/chamados/tests/test_selo_lapide_legado.py:109`

O adendo x_8 informa 55/55 mutantes nominais mortos. A certificação independente desse resultado fica [nao verificado].

## 9. Classes que já reprovaram a obra

| Classe | Resultado |
|---|---|
| Juiz duplicado | Limpeza residual F4. `app/colaboradores/services/desligamento.py:286` |
| Escritor fora da porta | Selos da k11 preservados. Escritores manuais permanecem em F2. `app/chamados/tests/e4b_c12_ast.py:224` · `app/chamados/models.py:4116` |
| Relógio fora da borda | Juiz conserva o corte recebido em `agora`. `app/chamados/juizes.py:772` |
| Derivação paralela | B3 conserva decisões diferentes de dedup na emissão e no repasse. `app/chamados/services/disputa_emissao.py:420` · `app/chamados/services/disputa_emissao.py:909` |
| Selo sem mordida | Limitação F5 e ausência de RED específico do repasse misto deduplicado. `app/chamados/tests/test_desligado_porta_do_chamado.py:389` |
| Campo com dois significados | `identidades_vivas` pode conter identidade terminal. Parte do bloqueio B3. `app/chamados/services/disputa_emissao.py:423` |
| Ordem de trava invertida | F3 permanece. `app/chamados/models.py:1565` |

## 10. Censo dos campos alcançados pelo delta

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `situacao` | Efetivação e reativação. `app/colaboradores/services/desligamento.py:230` · `app/colaboradores/services/desligamento.py:322` | Guarda do renascimento e juiz do desligamento. `app/chamados/models.py:1106` · `app/colaboradores/services/desligamento.py:27` |
| `status_local`, `via_encerramento`, `resolvido_em` | Núcleo de transição. `app/chamados/models.py:261` · `app/chamados/models.py:278` | Renascimento, adesão e recusa da reabertura. `app/chamados/models.py:1109` · `app/chamados/services/adesao.py:94` · `app/chamados/models.py:1445` |
| `via_resolucao`, `materializada_em`, `materializada_por` | Carimbo e descarimbo. `app/chamados/models.py:3795` · `app/chamados/models.py:4066` | Predicado de desligamento, juiz de fato, auditor, dedup e materialização. `app/chamados/models.py:3080` · `app/chamados/juizes.py:774` · `app/chamados/management/commands/auditar_invariantes_chamados.py:541` · `app/chamados/services/disputa_emissao.py:422` · `app/chamados/services/materializacao.py:978` |
| `recusa_motivo` | Carimbo de identidade. `app/chamados/models.py:3949` | Seleção do I6. `app/chamados/management/commands/auditar_invariantes_chamados.py:539` |
| `disputa`, `motivo`, `data_evento`, `conversa`, `chamado_destino` | Porta de nascimento e escritores do fio. `app/chamados/models.py:3674` · `app/chamados/services/fio.py:1080` · `app/chamados/services/fio.py:1185` | Dedup por identidade e repasse. `app/chamados/services/disputa_emissao.py:421` · `app/chamados/services/disputa_emissao.py:442` · `app/chamados/services/disputa_emissao.py:1565` |
| `DisputaSupervisao.contexto`, `motivos`, `colaborador`, `chamado` | Agregação, nascimento e repasse. `app/chamados/services/disputa_emissao.py:563` · `app/chamados/services/disputa_emissao.py:622` · `app/chamados/services/disputa_emissao.py:1253` | Gerador e leitura das entradas pendentes. `app/chamados/services/disputa_emissao.py:277` · `app/chamados/services/disputa_emissao.py:324` |
| `fechada_em`, `motivo_fechamento` | Fecho e reaberturas da disputa. `app/chamados/models.py:2399` · `app/chamados/models.py:2655` | Auditor e seleção da disputa vigente. `app/chamados/management/commands/auditar_invariantes_chamados.py:539` · `app/chamados/services/disputa_emissao.py:559` |
| `identidades_recusadas`, `identidades_vivas` | Acumuladores transitórios da geração. `app/chamados/services/disputa_emissao.py:424` · `app/chamados/services/disputa_emissao.py:445` · `app/chamados/services/disputa_emissao.py:481` | Decisão de rollback e repasse. `app/chamados/services/disputa_emissao.py:755` · `app/chamados/services/disputa_emissao.py:1409` |
| `Batida.pk`, `colaborador`, `timestamp`, `tipo` | Porta de registro de batida. `app/ponto/registro_batida.py:171` | Detector, contexto da API e dia do turno das entradas pendentes. `app/chamados/detector_anomalias.py:42` · `app/api/views.py:752` · `app/chamados/services/disputa_emissao.py:284` |
| Histórico do vínculo: PK, colaborador, motivo, data, observação, autor, posto | Porta de histórico. `app/colaboradores/services/historico_vinculo.py:20` | Painel e associação do informativo. `app/colaboradores/views.py:314` |
| `LogAuditoria.acao`, `modelo`, `objeto_id`, `valor_depois`, `historico_vinculo_id`, `perguntas` | Executor do desligamento e escritor de auditoria. `app/colaboradores/services/desligamento.py:263` · `app/core/observ.py:140` | Painel sob `_is_gestor`. `app/colaboradores/views.py:321` |
| Texto da pergunta, dia e resposta do informativo | Nascimento, sequência de decisões e fotografia da efetivação. `app/chamados/models.py:3674` · `app/chamados/models.py:5295` · `app/colaboradores/services/desligamento.py:239` | Histórico integral no painel. `app/templates/colaboradores/partials/painel_vinculo.html:73` |
| `is_staff`, grupos e permissões | Administração de usuários e setores. `app/core/views_usuarios.py:204` · `app/core/views_usuarios.py:295` | `_is_gestor` e `tem_acao`. `app/chamados/views.py:37` · `app/colaboradores/mixins.py:322` |
| `perguntas_encerradas` | Atributo transitório das linhas do histórico. `app/colaboradores/views.py:326` | Template do painel. `app/templates/colaboradores/partials/painel_vinculo.html:66` |

## Limites do laudo

A conferência foi realizada em séri

[truncado em 20000 de 20416 caracteres]

## 18/12 02:59 · sessao 0ea4f2509015 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: decidir e selar as demais cascatas de ocupacao da vespera | onde: app/ponto/turnos.py:1278

## BLOQUEIO

### B1 — Alcance adicional da t7

A t8 sela a liberação da véspera entre dois fechos O95. Encontrei outras duas formas de migração decorrentes da consulta à lista modificada.

**A. D+1 → D também pelo O68b.**

Contraexemplo estático, com cadastro D 21:30–05:42 e D+1 08:45–09:30. Todas as batidas em D+1:

- E 00:00, S 00:10 (`Xi`), E 00:30 (`Xi`), E 04:00.
- E 04:30, S 04:40 (`Xi`), E 05:00 (`Xi`), E 09:30.

O primeiro turno recebe provisoriamente D. O segundo recebe D+1 pela ocupação da véspera. As duas pausas satisfazem o piso de 15 minutos e as candidatas posicionais satisfazem a comparação dos marcos. `app/ponto/turnos.py:301`, `:479`, `:894-908`, `:982-1007`, `:1278`, `:1423`.

O O68b fecha o primeiro turno às 04:00, libera D e recolhe a saída posicional do segundo às 09:30. O segundo passa a D porque cabe no envelope até 09:42. `app/ponto/turnos.py:225`, `:1075-1085`.

| Segundo turno | T6 | T8 |
|---|---:|---:|
| Dia | D+1 | D |
| Teto | 285 min | 732 min |
| C9 | Presente | Ausente |
| `cross_meianoite` | False | True |

Derivação pelo código e pelo comportamento anterior descrito em x_4. `app/ponto/turnos.py:73-89`, `:177-189`, `:319-324`, `:1075-1085`. Execução [nao verificado].

A mesma liberação pode beneficiar um turno posteriormente fechado pelo O95, pela ordem das pós-passagens. `app/ponto/turnos.py:1478-1481`.

**B. D → D+1 mesmo com saída dentro do envelope da véspera.**

Cadastro D−1 e D 21:30–05:42. Cadastro D+1 00:00–00:30. Batidas:

- D: E 00:00, S 13:00 (`Xi`).
- D+1: E 00:00, S 09:30 (`Xi`).
- D+2: E 12:00.

O primeiro turno recebe provisoriamente D−1 e o segundo recebe D. No O95, o primeiro migra para D porque sua saída excede o envelope de D−1. Publicado o primeiro fecho, ele passa a ocupar D, pois encerrou no próprio dia D. O segundo perde a véspera, embora sua saída às 09:30 caiba no envelope até 09:42. `app/ponto/turnos.py:302-307`, `:1149-1168`, `:1278-1281`.

| Segundo turno | T6 | T8 |
|---|---:|---:|
| Dia | D | D+1 |
| Teto | 732 min | 270 min |
| C9 | Ausente | Presente |
| `cross_meianoite` | True | False |

Derivação estática. `app/ponto/turnos.py:177-189`, `:312-324`, `:1163-1168`. Execução [nao verificado].

Essa segunda figura amplia o alcance previsto no x_4, cujo controle de 09:30 conserva D quando a véspera está disponível. O RED correspondente cobre um turno isolado. `app/ponto/tests/test_teto_vira_aviso.py:100-118`.

**Bloqueio único de alcance:** falta selar a liberação pelo O68b e a ocupação adquirida por um fecho anterior. Ambas decorrem do mesmo juiz e da atualização da consulta à véspera. `app/ponto/turnos.py:1075`, `:1163`, `:1277-1281`.

## 1. Lei do caso t8

**D, pela L-085/O195.**

A entrada às 04:00 antecede `hf=05:42`, satisfaz a distância do início da véspera e a saída às 09:30 cabe no envelope inclusivo até 09:42. `app/ponto/turnos.py:62`, `:225`, `:298-307`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.

A L-020 estabelece a soberania do DNA da célula. A L-087 decide o papel da batida. Nenhuma delas estabelece precedência para D+1 pela coincidência da entrada com seu marco cadastrado. `app/docs/LEIS.md:71`, `:119`, `:121`.

## 2. RED novo

**Selo estático correto para a figura do x_2.**

- Usa batidas sintéticas e o `parear_turnos` real, com papel `Xi`. `app/ponto/tests/test_teto_vira_aviso.py:33-35`, `:121-133`.
- Exige os dois pares fechados, o dia D e `cross_meianoite=True`. `app/ponto/tests/test_teto_vira_aviso.py:134-142`.
- Consulta o teto pela função real e exige ausência do carimbo e do aviso C9. `app/ponto/tests/test_teto_vira_aviso.py:143-146`.
- Alcança o O95 e o `_data_do_turno` através de `_mk`. `app/ponto/turnos.py:1153-1168`, `:312-324`.

**RED na main integralmente revertida:** o import da linha 9 exige `pares_acima_do_teto`, símbolo introduzido pela obra em substituição ao leitor anterior. A reversão de x_5 torna esse import incompatível. O x_9 registra erro de carregamento do módulo. `app/ponto/tests/test_teto_vira_aviso.py:9`, `app/ponto/turnos.py:192`. Execução do RED-CERTO sobre a main [nao verificado].

## 3. Mutante t8

A substituição proposta em x_3 é localizada. Consultar `turnos` conserva o primeiro turno aberto durante o julgamento do segundo. Este recebe D+1 e `cross_meianoite=False`, derrubando a asserção da linha 142. `app/ponto/turnos.py:1149-1168`, `:1278`, `app/ponto/tests/test_teto_vira_aviso.py:142`.

O mutante reproduz o comportamento anterior nessa figura e também congela outras mudanças de ocupação ocorridas durante o próprio O95. A reconstrução pelo juiz definitivo permanece ativa. `app/ponto/turnos.py:1163`.

O x_3 relata morte por asserção na execução isolada. Certificação independente do mutante e do GREEN Django [nao verificado].

## FILA (5)

1. **HE crua.** Incidência com janela desligada ou afastada pela L-084 [nao verificado]. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`.
2. **Substituição de períodos pela ata.** Alcance integrado [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:736`.
3. **Comentários antigos.** Permanecem pendentes. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`.
4. **RED-CERTO, GREEN oficial e mutantes.** Certificação final [nao verificado].
5. **Lista ao DP.** Ampliar a medição para as cascatas acima, incluindo ganho e perda de C9, em ambas as direções e na fronteira de competência. `app/ponto/services/teto_na_lista.py:56-73`, `app/ponto/janelas.py:36-44`. Incidência e impacto financeiro [nao verificado].

A fila 5 ganhou alcance. Agravamento das demais pendências [nao verificado].

**Nota de verificação:** identidade Git do hash solicitado e execução independente dos testes [nao verificado]. Laudo obtido por leitura estática da cópia e dos anexos. [nao verificado]

## 18/12 02:57 · sessao 3bef51922b69 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: os três selos precisam de medição pelo executor confiável | proximo: preservar os julgamentos dentro do bwrap e executar as chamadas Docker no host | onde: bin/suite_impacto_host.sh:56-113

### 1. Inventário e prepush

**Escolho (c).** Preparação e julgamento dentro do bwrap, com execução dos containers pelo executor confiável. Os resultados de cada execução, incluindo o rc, retornam em arquivos RO. A medição continua incidindo sobre a árvore candidata. (`bin/tests/test_inventario_pessoal_no_commit.sh:23-29`, `bin/tests/test_prepush_testa_o_commit.sh:87-105`)

Já existe precedente para Docker lançado pelo host:

- Prepush materializa o commit e monta `$ARVORE_PUSH/app`. `bin/pre-push.sh:39-42,142-145`.
- Régua executa todos os selos e bloqueia diante de qualquer vermelho. `bin/regua.sh:134-145`.

Executar integralmente os dois scripts candidatos no host daria acesso ao daemon ao shell candidato. O executor deve controlar os comandos, argumentos e montagens. (`bin/suite_impacto_host.sh:56-57,105-113`)

Essa solução preserva os dois selos, seus casos MORDE e o portão obrigatório da bateria. Aplica LEI-AKITA 1, 5, 6 e 8, L-001, L-003 e L-070. (`CLAUDE.md:11-30`, `app/docs/LEIS.md:59-61,99`, `app/docs/CORTES.md:695`)

O literal de CURAS-PELO-OPUS-1812-0120 está [nao verificado] na cópia.

### 2. Cpuset

**Cabe no arquivo RO, como MUNDO.** O host coleta `docker ps` e `docker inspect`, entregando nome, comando e cpuset. O selo conserva a comparação com `TESTE_CPUSET`. (`bin/tests/test_cpuset_de_teste.sh:38-52`)

- `ps` com sucesso e zero containers → lista vazia válida.
- `ps` ou `inspect` falho → vermelho por medição indisponível.

Hoje a falha de `ps` desaparece na substituição de processo da linha 50. O RED fornecido já cobra rc 1. (`bin/tests/test_suite_impacto_host_mundo.sh:157-165`)

### 3. Sítios exatos da mudança proposta

| Arquivo e linhas atuais | Cura |
|---|---|
| `bin/tests/test_inventario_pessoal_no_commit.sh:20-38,41-66` | Separar preparação das regras normais e mutadas da execução Docker. Consumir ambas as saídas com rc, exigindo OK no caso normal e a coluna descoberta no MORDE. |
| `bin/tests/test_prepush_testa_o_commit.sh:82-108` | Materializar HEAD e obter `--montagem` dentro do isolamento. O executor realiza o par com e sem montagem. O selo julga ambos os resultados. Falha do Docker deve impedir verde. |
| `bin/tests/test_cpuset_de_teste.sh:38-52` | Consumir a fotografia RO quando `SELOS_MUNDO_DIR` estiver definido. Na chamada manual, verificar explicitamente o rc das consultas. |
| `bin/suite_impacto_host.sh:18-26,58-65,69,89-104` | Incorporar a aquisição do cpuset e as duas medições de árvore, incluindo preparação isolada, resultados RO e desconto do tempo gasto. |
| `bin/suite_impacto_host.sh:105-117` | Preservar isolamento de rede e `/run`. A execução direta das linhas 116-117 também merece guarda quando houver Docker acessível à candidata. |

**Ponto decisivo do prepush:** `$MNT` vem de código candidato. O executor precisa validar os argumentos e caminhos antes de entregá-los ao daemon. O MORDE deve distinguir staticfiles ausente de falha na execução do container. (`bin/tests/test_prepush_testa_o_commit.sh:91-105`, `bin/arvore_do_push.sh:50-82`)

### 4. Ordem e despacho

A árvore confirma a ordem do glob e o retorno no primeiro vermelho. Cpuset precede ensaio; inventário, prepush e publicação vêm depois. (`bin/suite_impacto_host.sh:8,35-48`)

O RELATO registra cinco voltas sem verde desde b0062d69c naquele censo. A totalidade das execuções históricas permanece [nao verificado]. (`app/docs/RELATO.md:618,7546`)

- **Opus** — os três selos, pela JUIZ-FECHADA e pelas ocorrências em inventário:6, prepush:4,59 e cpuset:23. `bin/codex_pergunta.sh:293-302,347-350`.
- **Codex** — `bin/suite_impacto_host.sh`, fora da lista literal. `bin/codex_pergunta.sh:297-302`, `CLAUDE.md:279-284`.

Pronto da cura exige RED, MORDE, bateria completa e inteira verde, preservando os tetos existentes. (`app/docs/CORTES.md:695`, `.claude/skills/cura-e-selos/SKILL.md:16-17,50-57`, `.claude/skills/suite-e-pistas/SKILL.md:20-24`)

Implementação e certificação da proposta [nao verificado].

## 18/12 02:54 · sessao 32c343f5a4f1 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

**OBRA: SELOS-LENTOS-CENSO-300 — bw1 parcialmente construída, bloqueada pela LISTA FECHADA.**

### Cura entregue

- O executor coleta `pg_database` e a lista de nomes no host, monta os arquivos somente para leitura e preserva o isolamento de `/run` e da rede. `bin/suite_impacto_host.sh:58-105`.
- Os dois selos consomem `SELOS_MUNDO_DIR` e preservam a medição direta quando chamados manualmente. Medição indisponível resulta em vermelho. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38-50`, `bin/tests/test_publicacao_sem_nome.sh:37-59`.
- O tempo da aquisição é descontado do teto do selo. `bin/suite_impacto_host.sh:9-24,58-64`.

### Bloqueio dos três selos restantes

O JUIZ-FECHADA também proíbe selos que nomeiam arquivos protegidos em comentários ou código. `bin/codex_pergunta.sh:293-302`.

| Selo protegido | Ocorrência |
|---|---|
| Inventário pessoal | `bin/tests/test_inventario_pessoal_no_commit.sh:6` |
| Prepush | `bin/tests/test_prepush_testa_o_commit.sh:4,59` |
| Cpuset | `bin/tests/test_cpuset_de_teste.sh:23` |

Esses três arquivos precisam da construção pelo Code.

### RED observado

| Caso | Antes | Depois |
|---|---|---|
| Lista de bancos limpa | Vermelho | Verde | [nao verificado]
| `sombra` ou `juliani_ref_x` | Sem medição | Vermelho pelo banco proibido |
| Leitura falha ou vazia | Sem leitura do host | Vermelho |
| Publicação limpa | Vermelho | Verde | [nao verificado]
| Publicação com nome sintético | Sem medição | Vermelho pelo achado |
| `docker ps` falho | Falso verde | Falso verde, pendente | [nao verificado]

Fonte do ensaio local com dublês: `bin/tests/test_suite_impacto_host_mundo.sh:135-167`.

O novo teste permanece com **rc 1 exclusivamente pelo cpuset protegido**. Os sete testes existentes do executor passaram localmente. `bin/tests/test_suite_impacto.py:957-1041`.

### Mutantes para o verificador

**m_bw_socket_montado** — o dublê de bwrap acusa exposição do socket. `bin/tests/test_suite_impacto_host_mundo.sh:37`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -105 +105 @@
-  bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
+  bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run --ro-bind /run/docker.sock /run/docker.sock \
```

**m_bw_ausente_lista_vazia** — os casos de leitura falha e vazia devem matar o mutante. `bin/tests/test_suite_impacto_host_mundo.sh:138-139`.

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -45,2 +45 @@
-if ! _lista="$(_ler_bancos 2>/dev/null)" \
-   || [ -z "$_lista" ]; then
+if ! _lista="$(_ler_bancos 2>/dev/null || true)"; then
```

**m_bw_docker_direto** — o selo volta a consultar Docker dentro do isolamento. `bin/tests/test_suite_impacto_host_mundo.sh:66,113-114`.

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -39 +39 @@
-  if [[ -v SELOS_MUNDO_DIR ]]; then
+  if false; then
```

**m_bw_publicacao_docker_direto** — mesma regressão no selo de publicação. `bin/tests/test_suite_impacto_host_mundo.sh:148`.

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -38 +38 @@
-if [[ -v SELOS_MUNDO_DIR ]]; then
+if false; then
```

**m_bw_cpuset_ps_falho** — mutante reservado à cura do Code. A forma abaixo é proposta para a futura implementação, ainda [nao verificado]. O RED existente está em `bin/tests/test_suite_impacto_host_mundo.sh:165`.

```diff
-    nomes=$(docker ps --format '{{.Names}}' 2>/dev/null) || exit 1
+    nomes=$(docker ps --format '{{.Names}}' 2>/dev/null || true)
```

### Estado da entrega

Quatro arquivos construídos na cópia. A conclusão dos três selos protegidos, a medição real do host, a suíte inteira e a certificação dos mutantes permanecem pendentes [nao verificado]. [nao verificado]

Commit reservado ao Code, conforme a proibição expressa do brief. Corpo previsto: [nao verificado]

```text
LEI-AKITA 6 e 8 — corrigir a fronteira de medição do MUNDO no executor confiável.

OBRA: SELOS-LENTOS-CENSO-300
```



_4073 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
