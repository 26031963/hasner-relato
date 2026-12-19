# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 01:17** · publicado em **19/12/2026 01:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 01:17 · sessao 2f2b5c4cea08 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir REDs, mutantes, suite e DIFF na sombra | onde: app/ponto/juiz_batida.py:943

## 1. Entrega f5

Base conferida pelo Git como `4fb871ad3927357bac597cc821fef95ed27984bc`.

As duas respostas do aval foram implementadas na cópia.

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:262` | Distribuição escalar da duração, privilegiando base HE e diurno, com desconto residual. |
| `app/ponto/juiz_batida.py:943` | Recomposição financeira das parcelas fechadas, incluindo aquelas anteriormente pagas, com guarda de composição insegura. |
| `app/ponto/motor_calculo_v2.py:2129` | Consumo da decisão recomposta pelo escritor existente. |
| `app/ponto/motor_calculo_v2.py:2963` | Transporte e aplicação das contribuições creditadas. |
| `app/ponto/calculador/alimentacao.py:604` | Consumo da composição pelo oráculo, incluindo a régua noturna. |
| `app/ponto/calculador/periodo.py:627` | Preservação da composição definitiva na releitura. |
| `app/ponto/management/commands/diff_calculador.py:57` | Publicação raspada das projeções R1/R2 e pendências administrativas por dono, mediante `--intervalos-f5`. |
| `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:57` | 17 testes novos, com relógio congelado. |
| `app/ponto/tests/test_intervalo_nucleo_f2.py:198` e `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:269` | Expectativas atualizadas conforme as duas respostas do aval. |

**Conferência estática:** AST dos oito arquivos Python aprovado. `git diff --check` sem ocorrências.

Execução Django, motivo efetivo dos REDs, morte dos mutantes e identidade financeira integral [nao verificado].

## 2. Origem e mapa

LEI-AKITA: origem=ponto/juiz_batida.py::periodos_do_dia, testemunha=vínculo e DNA do dia, pares fechados julgados e janela vigente, RED=test_intervalo_duas_lacunas_f5.py, quem-mais-le=censo financeiro abaixo, juizes novos=0, padrao=juiz unico.

| Decisão | Base f4 | Candidata f5 |
|---|---|---|
| Duração escalar mista | Conservação em `juiz_batida.py:262` | Distribuição em `juiz_batida.py:262` |
| Crédito da jornada aberta | `motor_calculo_v2.py:2909` | `juiz_batida.py:943` |
| Desconto e déficit | `motor_calculo_v2.py:2093` | Consumidor comum em `motor_calculo_v2.py:2129` |
| Noturno creditado | Descartado em `motor_calculo_v2.py:2910-2929` | Escritor em `motor_calculo_v2.py:1121` |
| HE da parte fechada | Contribuição incompleta | Aplicação da régua existente em `motor_calculo_v2.py:3295` |
| Oráculo | Geometria do período aberto sem contribuição integral | `calculador/alimentacao.py:604` |

Os dois julgamentos financeiros migrados permanecem no juiz declarado. A distribuição escalar conserva os segmentos vazios. (`app/core/juizes.py:1220`; `app/ponto/juiz_batida.py:255-273,943-1089`)

O excedente do 12x36 utiliza a aritmética anterior, extraída para permitir a aplicação à composição fechada. Essa alteração constitui o transporte necessário da resposta R1. (`app/ponto/motor_calculo_v2.py:3023-3031,3295`)

### Quem mais lê

- Pareamento e geometria factual — `app/ponto/turnos.py:592-605,690-752,1645`.
- Chamados e Cadastro × Realidade — `app/chamados/juizes.py:1107`, `app/escala/services/cadastro_realidade.py:301`.
- DiaPago e fechamento — `app/ponto/services/dia_pago.py:198-210,344-365`, `app/ponto/services/fechamento.py:1517-1542`.
- Exportador — `app/folha/export.py:461-462,1330`.
- Espelho, aplicativo, PDF e cartão — `app/ponto/services/espelho.py:839-858`, `app/api/views.py:1480-1508`, `app/relatorios/pdf_espelho.py:538-550`, `app/relatorios/cartao_pela_celula.py:347-371`.

Conferência integral do comportamento dos consumidores [nao verificado].

## 3. REDs e guardas

Arquivo `app/ponto/tests/test_intervalo_duas_lacunas_f5.py`.

| Caso | Linha | Resposta esperada |
|---|---:|---|
| Nominal da parte fechada | 57 | T360, B360, I0 |
| Parte anteriormente paga | 62 | T360, crédito adicional zero |
| Déficit recomposto | 69 | T460, I40 uma vez |
| Entrada isolada | 75 | T0, uma abertura |
| Crédito noturno e oráculo | 81 | T360, N180, identidade financeira |
| col749 e lista admin | 105 | T351, crédito adicional zero, conflito |
| Diurno primeiro | 126 | T660, N420 |
| Base primeiro | 129 | T720, B660, C60 |
| Diurno insuficiente | 144 | T390, N390 |
| Todo noturno | 151 | T360, N360 |
| Base insuficiente | 158 | T240, B0, C240 |

Os demais testes exercitam pausa localizada, gozo batido, turno curto, ausência de autoridade, ausência de vínculo, véspera e régua CLT/CCT. (`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:168-246`)

Os sete casos c71 foram preservados em `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:292,305,318,326,333,344,362`.

Os REDs principais precederam a implementação. Os reforços adversariais e de identidade foram completados durante a conferência. A mordida efetiva da bateria está [nao verificado].

**Ponto específico de conferência do Code:** a expectativa histórica do gêmeo noturno em `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:183` merece confronto com a recomposição agora autorizada. Seu resultado na candidata está [nao verificado].

## 4. Mutantes independentes f5

Cada um dos 17 blocos passou individualmente por `git apply --check` sobre a árvore candidata. A falha financeira indicada é a esperada pela regra. A execução permanece [nao verificado]. [nao verificado]

### M01 — Perder o desconto nominal da parte fechada

`test_r1_nominal_parte_fechada` e `test_r1_recompoe_par_anteriormente_pago`, linhas 57 e 62. T360 deve cair para o valor anterior T420.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -824,6 +824,8 @@
     devido = _devido_intervalo(te, bruto_cad, nominal, len(julgadas))
     for pausa in julgadas:
         pecas = (pausa['janela'],) if pausa['estado'] == 'B1' else pausa['gozo']
+        if contexto.get('evidencia_composicao') is not None and pausa['estado'] == 'B1':
+            pecas = ()
         motivo = _valorar_pausa(pausa, pecas, devido, len(julgadas), contexto)
         if motivo:
             return _conservar_intervalo(motivo, julgadas)
```

### M02 — Descartar o déficit recomposto

`test_r1_deficit_recomposto`, linha 69. I40 vira I0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2157,7 +2157,7 @@
                 return 0.0, 0.0, ()
             creditadas = [p['decisao'] for p in decisao['parcelas'] if p['creditada']]
             valoracao = dict(desconto=sum(p['desconto'] for p in creditadas),
-                             deficit=sum(p['deficit'] for p in creditadas))
+                             deficit=0.0)
         periodo.intra_descontada = float(valoracao['desconto'])
         periodo.minutos_intrajornada_indenizada = valoracao['deficit']
         if valoracao['deficit'] > 0:
```

### M03 — Descartar o noturno creditado

`test_r1_credito_noturno_e_oraculo`, linha 81. N180 vira N0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1130,7 +1130,7 @@
         decisao = getattr(periodo, 'decisao_intervalo', None)
         valoracao = decisao.get('valoracao', decisao) if decisao is not None else None
         if decisao is not None and decisao.get('composicao_aberta'):
-            not_rel = sum(p['decisao']['noturno_liquido'] for p in decisao['parcelas'] if p['creditada'])
+            not_rel = 0.0
             not_leg = not_rel * self.fator_hora_noturna
         elif valoracao is not None and 'noturno_liquido' in valoracao:
             not_rel = valoracao['noturno_liquido']
```

### M04 — Presumir saída

`test_r1_uma_entrada`, linha 75. Deve falhar T0.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2949,6 +2949,8 @@
                     for _t in _do_dia_a:
                         _f = _fim_fechado(_t) if _t.saida is None else None
                         if _f is None:
+                            _pares_a.append((_t.entrada.timestamp,
+                                             _t.entrada.timestamp + datetime.timedelta(hours=7), ()))
                             continue
                         _pares_a.append((_t.entrada.timestamp, _f.timestamp,
                                          tuple((_i, _z) for _i, _z in intervalos_do_turno(_t)
```

### M05 — Creditar novamente o par conflitante

`test_r1_par_pago_col749_e_admin`, linha 105. T351 e crédito adicional zero devem falhar.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2945,6 +2945,7 @@
                     else:
                         self._dia_aberto_pausa_no_par_pago += 1
                         _conflito = True
+                        _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
                 else:
                     for _t in _do_dia_a:
                         _f = _fim_fechado(_t) if _t.saida is None else None
```

### M06 — Ocultar a composição insegura

`test_r1_par_pago_col749_e_admin`, linha 105. Deve falhar a presença de `pendencias_credito`. T351 é o controle financeiro de conservação.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -1071,7 +1071,7 @@
             decisao['regua_noturna'] = (contexto_intervalo['prorrogacao_pos5h'],
                                        contexto_intervalo['hora_reduzida_afastada'])
         if decisao['conservar_main'] and decisao['classe'] != 'JORNADA_ABERTA_SEM_PAR_FECHADO':
-            decisao['pendencia_credito'] = True
+            decisao['pendencia_credito'] = False
             decisao['parcelas_referencia'] = tuple(contexto_intervalo['parcelas_fechadas'])
         return {'decisao_intervalo': decisao}
     if com_intervalo and contexto_intervalo is not None and 'valoracao_main' in contexto_intervalo:
```

### M07 — Descontar primeiro da cauda

`test_r2_base_primeiro`, linha 129. B660/C60 viram B720/C0.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -267,7 +267,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
-    pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
+    pausa.update(desconto=float(nominal), desconto_base=max(0.0, nominal - (bruto - base)),
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
     return None
 
```

### M08 — Descontar primeiro do noturno

`test_r2_diurno_primeiro`, linha 126. N420 vira N360.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=min(nominal, n_bruto))
     return None
 
 
```

### M09 — Perder o residual noturno

`test_r2_diurno_insuficiente`, linha 144. T390/N390 devem falhar pela perda do residual.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
     return None
 
 
```

### M10 — Perder a saturação da base

`test_r2_base_insuficiente`, linha 158. B0/C240 viram B20/C220.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -267,7 +267,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
-    pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
+    pausa.update(desconto=float(nominal), desconto_base=nominal if base >= nominal else 0.0,
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
     return None
 
```

### M11 — Perder abatimento inteiramente noturno

`test_r2_todo_noturno`, linha 151. T360/N360 devem falhar.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -268,7 +268,7 @@
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
-                 desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+                 desconto_noturno=0.0 if n_bruto == bruto else max(0.0, nominal - (bruto - n_bruto)))
     return None
 
 
```

### M12 — Fabricar segmento para duração

`test_r2_todo_noturno` e `test_r2_diurno_insuficiente`, linhas 151 e 144. Deve falhar a asserção de segmentos vazios. T/N constituem os controles financeiros.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -269,6 +269,8 @@
     pausa['distribuicao_duracao'] = base < bruto or 0 < n_bruto < bruto
     pausa.update(desconto=float(nominal), desconto_base=min(nominal, base),
                  desconto_noturno=max(0.0, nominal - (bruto - n_bruto)))
+    inicio = _medidas_intervalo(contexto)[0]
+    pausa['segmentos'] = ((inicio, inicio + datetime.timedelta(minutes=nominal)),)
     return None
 
 
```

### M13 — Aplicar duração escalar a pausa real ou fixa

`test_r2_pausa_batida_e_localizada`, linha 168. Pausa fixa N360, pausa batida T662/I2/N182.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -286,6 +286,9 @@
     from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
+    pausa.update(segmentos=(), deficit=0.0, desconto=0.0, desconto_base=0.0, desconto_noturno=0.0)
+    _valorar_duracao_b1(pausa, contexto)
+    return None
     recorte = MotorBase._intervalos_na_janela(e, s, pecas)
     recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
     desconto = MotorBase._intra_real(recorte)
```

### M14 — Descontar duração até quatro horas

`test_r2_turno_curto`, linha 178. T240 vira T180.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -261,7 +261,7 @@
 
 def _valorar_duracao_b1(pausa, contexto):
     _, _, _, bruto, base, n_bruto = _medidas_intervalo(contexto)
-    if bruto <= 240:
+    if bruto <= 0:
         return None
     nominal = pausa['nominal']
     if nominal > bruto:
```

### M15 — Herdar resposta da véspera

`test_r2_vespera`. O contexto da folga recebe indevidamente desconto de 60 minutos da véspera.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -351,8 +351,8 @@
         return _conservar_intervalo('CONTEXTO_INTERVALO_INCOMPLETO')
     if vinculo is None:
         return _conservar_intervalo('SEM_VINCULO')
-    if (contexto['dia'], contexto['colaborador_id'], contexto['vinculo_id']) != (
-            celula.data, celula.colaborador_id, vinculo.pk):
+    if (contexto['colaborador_id'], contexto['vinculo_id']) != (
+            celula.colaborador_id, vinculo.pk):
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['jornada_aberta'] is True:
         return _conservar_intervalo('CREDITO_FATIA_4')
```

### M16 — Aplicar cadastro sem autoridade do dia

`test_r2_sem_autoridade`. Os valores conservados T720/I60 passam indevidamente a T660/I0.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -839,7 +839,8 @@
     dia = contexto.get('dia')
     vinculo = contexto.get('vinculo')
     if dia is None:
-        return _conservar_intervalo('SEM_DIA_JULGADO')
+        dia = contexto['dia_pago']
+        contexto = dict(contexto, dia=dia)
     if dia != contexto['dia_pago']:
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['saida'] is None or contexto.get('jornada_aberta'):
```

### M17 — Oráculo descarta a composição

`test_r1_credito_noturno_e_oraculo`, linha 81. T360/I0/N180 e identidade das rubricas devem falhar.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -601,8 +601,7 @@
         intervalos = tuple(_intervalos_dia.get(k, ()))
         periodos_intervalo = _periodos_intervalo.get(k, ())
         decisao = None
-        composicao = next((p.decisao_intervalo for p in periodos_intervalo
-                           if p.decisao_intervalo.get('composicao_aberta')), None)
+        composicao = None
         if composicao is not None:
             decisao = composicao
             e, s, s_he = (decisao[k] for k in ('efetivo_entrada', 'efetivo_saida', 'saida_base_he'))
```

## 5. Reancoragem da f4

Os 15 mutantes M28–M42 foram reancorados e passaram individualmente por `git apply --check`. Também foram reconferidos os mutantes x₇ M18 e M21.

[Blocos diff reancorados da f4](/tmp/tmp.R2mCgdw5dX/mutantes_f4.md).

| Mutante | Sítio atual |
|---|---|
| M28 | `app/ponto/calculador/alimentacao.py:107` |
| M29 | `app/ponto/calculador/alimentacao.py:37` |
| M30 | `app/ponto/calculador/alimentacao.py:157` |
| M31 | `app/ponto/calculador/alimentacao.py:181` |
| M32 | `app/ponto/calculador/periodo.py:354` |
| M33 | `app/ponto/calculador/regras.py:869` |
| M34 | `app/ponto/calculador/alimentacao.py:625` |
| M35 | `app/ponto/calculador/regras.py:92` |
| M36 | `app/ponto/calculador/alimentacao.py:627` |
| M37 | `app/ponto/calculador/periodo.py:774` |
| M38 | `app/ponto/calculador/periodo.py:779` |
| M39 | `app/ponto/calculador/periodo.py:802` |
| M40 | `app/ponto/calculador/alimentacao.py:701` |
| M41 | `app/ponto/calculador/regras.py:868` |
| M42 | `app/ponto/calculador/alimentacao.py:694` |

O antigo M10 de x₇ perde sua função pela decisão R2. O antigo M14 de x₇ passa a ter como sucessor o M06 de f5, que exercita a publicação da composição efetivamente insegura. (`app/ponto/juiz_batida.py:262-273,1073-1075`)

A aplicabilidade dos demais mutantes históricos de x₇ está [nao verificado].

## 6. DIFF e listas

Referência da sonda fornecida, transcrita em x₈, seção 5.1.

| Competência | R1 expostos | R1 comparáveis | R1 pendentes | R2 expostos |
|---|---:|---:|---:|---:|
| 10 | 86 | 76 | 10 | 971 |
| 11 | 103 | 92 | 11 | 1.026 |
| 12 | 176 | 170 | 6 | 856 |
| **Total** | **365** | **338** | **27** | **2.853** |

A candidata publica `ADMIN_INTERVALO` e `PROJECAO_INTERVALO`, contendo competência, empresa, colNN, dia, resposta, dono e rubricas. (`app/ponto/management/commands/diff_calculador.py:515-531`)

As 27 ocorrências individuais, a confirmação da cobertura de 338 dias e a lista de alterações efetivas para a Pauta DP estão [nao verificado].

Os dados fornecidos indicam zero exposição em competências entregues ou guardadas. A prova de identidade dos gravados na sombra permanece [nao verificado]. (`x_5_custo_e_escopo.md`, seção 4)

## 7. Saldo para certificação

- Sintaxe AST dos oito arquivos e aplicabilidade individual dos 34 mutantes conferidas.
- Suíte, sete casos c71, motivo dos REDs e morte dos mutantes [nao verificado]. [nao verificado]
- DIFF segregado das competências 10, 11 e 12, listas completas, exportada intocada por prova de hash e identidade financeira integral [nao verificado].
- Inteira e opus final com APROVA-DIFF [nao verificado].

A candidata está entregue na cópia para o rito RED-CERTO do Code.

## 19/12 01:17 · sessao 84ebbf3bb358 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/escala/services/cadastro_realidade.py:675

## 1. Diff por função

- `_folgas_retidas_publicadas` carrega todos os pares colaborador/data em lote. O vínculo do dia decide o defeito mensal, o EC e o posto. Na ausência de vínculo, conserva a A11 com os dois identificadores vazios. `app/escala/services/cadastro_realidade.py:675-693`
- `destinos_vigentes` aplica o EC e o posto resolvidos pelo mesmo carregador às ofertas vigentes do Plano de Folgas. `app/folha/portas_retencao.py:306-317`

LEI-AKITA satisfeita por composição com o juiz existente `vinculo_do_dia`. Juízes novos = 0. `app/escala/alimentacao.py:346-370`

## 2. Selos e motivos esperados do RED

Os casos de troca utilizam `julgar_vinculo` e `executar_vinculo`, incluindo a conferência da nova geradora da célula. `app/folha/tests/test_dono_cadastral_do_dia.py:614-632`

| Caso | Teste em `test_dono_cadastral_do_dia.py` | Motivo esperado do RED na base | [nao verificado]
|---|---|---|
| 1 | `test_a11_da_foto_segue_novo_vinculo_ainda_sem_folga` :634 | A folga cadastrada em A elimina indevidamente a A11 de B. |
| 2 | `test_a11_da_foto_sai_quando_novo_vinculo_tem_folga` :660 | A ausência de folga em A conserva indevidamente a A11. |
| 3 | `test_a11_da_foto_sem_vinculo_conserva_aviso_sem_endereco` :679 | A lista conserva o EC apagado e oferece seu endereço. |
| 4 | `test_gaveta_abre_plano_do_novo_vinculo_do_dia` :712 | O botão conserva EC e posto de A. |
| 6 | `test_leitores_carregam_todos_os_dias_em_lote_com_custo_constante` :737 | Na lista, o carregador recebe pares vazios. Na gaveta, falta a chamada ao carregador. |

O caso 4 utiliza a fixture da lâmpada indefinida após a troca real. O caso 3 também injeta uma oferta do C19 para exercitar a composição do endereço quando inexiste vínculo. `app/folha/tests/test_dono_cadastral_do_dia.py:700-730`

Os controles existentes foram preservados, inclusive as asserções de `self.antigo`. `app/folha/tests/test_dono_cadastral_do_dia.py:457-498`, `app/folha/tests/test_bo_deise_destrava.py:145-195`

RED, morte dos mutantes e controles verdes em execução [nao verificado].

## 3. Mutantes

Os três patches abaixo passaram individualmente em `git apply --check` contra a cópia construída. A morte de cada mutante em execução [nao verificado].

### D1 — Reintroduzir a autoridade do EC publicado [nao verificado]

Testes que devem cair nos casos 1 e 2. `app/folha/tests/test_dono_cadastral_do_dia.py:634,660`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -647,6 +647,7 @@
 
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
+    from escala.models import EscalaColaborador
     from folha.export import competencia_entregue
     from folha.models import RetratoFolha
     from folha.portas_retencao import avisos_cadastrais_da_linha
@@ -675,10 +676,12 @@
     # A foto testemunha o aviso; o vínculo que responde hoje por cada dia
     # decide o defeito mensal e o endereço cadastral.
     vinculos = vinculos_dos_dias(por_dia)
+    publicados = EscalaColaborador.objects.select_related('tipo_escala').in_bulk( [nao verificado]
+        {aviso['ec_do_dia'] for aviso in por_dia.values() if aviso.get('ec_do_dia')})
     defeitos = {}
     out = {}
     for (cid, dia), aviso in sorted(por_dia.items()):
-        ec = vinculos.get((cid, dia))
+        ec = publicados.get(aviso.get('ec_do_dia'), vinculos.get((cid, dia))) [nao verificado]
         if ec is not None:
             chave = (ec.pk, dia.year, dia.month)
             if chave not in defeitos:
```

### D2 — Recuperar o endereço apagado da fotografia

Teste que deve cair no caso 3, pela asserção dos identificadores e da URL vazios. `app/folha/tests/test_dono_cadastral_do_dia.py:679-697`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -687,8 +687,8 @@
                 continue
         out.setdefault(cid, []).append({
             'codigo': 'A11', 'data': dia.isoformat(), 'dono_do_dia': aviso['dono'],
-            'ec_do_dia': ec.pk if ec else None,
-            'posto_do_dia': ec.posto_id if ec else None,
+            'ec_do_dia': ec.pk if ec else aviso.get('ec_do_dia'),
+            'posto_do_dia': ec.posto_id if ec else aviso.get('posto_do_dia'),
             'detalhe': aviso['texto'],
         })
     return out
```

### D3 — Reaplicar à oferta vigente o endereço gravado

Testes que devem cair nos casos 3, 4 e 6. `app/folha/tests/test_dono_cadastral_do_dia.py:679,712,737`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -282,7 +282,6 @@
     """Lê os endereços de HE lavrados e consulta o C19 para os demais verbos."""
     from datetime import date
     from chamados.services.tarefa_do_dia import carga_da_tarefa, destinos_das_datas, porta_da_tarefa
-    from escala.alimentacao import vinculos_dos_dias
 
     gravados = {}
     for registro in linha.get('tarefas_retencao') or ():
@@ -303,17 +302,14 @@
                for campo in ('motivos_por_dia', 'tarefas_retencao') for r in linha.get(campo) or () if r.get('data')}
     resultados = destinos_das_datas(colab, portas, datas, turnos_por_data=turnos, agora=agora, usuario=usuario,
                                     pode_abrir=pode_abrir, retidos=retidos)
-    # O endereço da oferta vigente segue o vínculo que responde pelo dia.
-    vinculos = vinculos_dos_dias(
-        (colab.pk, dia) for dia, (destinos, _, _) in resultados.items()
-        if any(d['tela'] == 'plano_folgas' for d in destinos))
+    # O Plano de Folgas que o C19 oferece conserva o endereço histórico da lavra.
+    planos = {r['data']: d['consulta'] for r in linha.get('tarefas_retencao') or ()
+              for d in r.get('enderecos') or () if d['tela'] == 'plano_folgas'}
     for dia, (destinos, _, _) in resultados.items():
-        ec = vinculos.get((colab.pk, dia))
-        if ec is None:
-            continue
         for destino in destinos:
-            if destino['tela'] == 'plano_folgas':
-                destino['consulta'].update(ec=ec.pk, posto=ec.posto_id)
+            if destino['tela'] == 'plano_folgas' and dia.isoformat() in planos:
+                consulta = planos[dia.isoformat()]
+                destino['consulta'].update({k: consulta[k] for k in ('ec', 'posto') if k in consulta})
     return {**gravados, **{dia.isoformat(): resultado for dia, resultado in resultados.items()}}
 
 
```

## 4. Quem mais lê

| Consumidor | Efeito |
|---|---|
| Lista admin | Recebe a A11 e seu endereço cadastral vigente. `app/escala/services/cadastro_realidade.py:1107,1190` |
| PDF da lista | Recebe as mesmas assinaturas e URLs da lista. `app/escala/views.py:747-766`, `app/escala/services/cadastro_realidade.py:1453-1454` |
| `dias_na_lista` e vigia | Recebem as datas classificadas pela lista. `app/escala/services/cadastro_realidade.py:1372-1393`, `app/chamados/services/vigia_fio.py:197` |
| Gaveta e resumo | Consomem destinos e estados da oferta vigente. `app/folha/retrato_folha.py:1103-1137`, `app/colaboradores/views.py:1088-1092` |

## 5. Censo residual

A busca por `ec_do_dia` em `app/folha` e `app/escala` encontrou estes outros usos da identidade gravada em lavras distintas, registrados para avaliação posterior.

- C10 transporta o EC da lavra de fase e o utiliza na URL de folga. `app/escala/services/cadastro_realidade.py:482-487,1180-1183`
- O propositor utiliza o EC gravado no censo de fase para identificar pares colaborador/vínculo invertidos. `app/escala/services/propositor.py:492`
- A supressão da A11 agregada compara a identidade da medição com a datada. `app/escala/services/cadastro_realidade.py:1225-1232`

A formatação histórica dos endereços do acervo também permanece disponível. `app/folha/retrato_folha.py:1079-1083,1141-1143`

## 6. Conferência da entrega

- AST válido nos três arquivos autorizados.
- Comparação AST confirmou que as únicas funções de produção alteradas são os dois leitores designados e que todas as funções de teste preexistentes foram preservadas. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Cinco testes novos, com relógio congelado pela classe. `app/folha/tests/test_dono_cadastral_do_dia.py:52,634-803`

A certificação do RED-CERTO, dos mutantes e da suite cabe ao Code e ao opus verificador. Resultado de execução e efeito em produção [nao verificado]. [nao verificado]

## 19/12 01:08 · sessao 0909d12fd46b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED e mutante, Opus verificar diff | onde: app/core/tests/test_medida_turno_do_par.py:131

## Diff por arquivo

| Arquivo | Alterações | Diff |
|---|---|---:|
| `app/ponto/tests/test_e4b_c5_sem_banco.py:118` | Testemunhas carregadas da fonte real, preservando batidas, filtros temporais e `Exists` correlacionado. | +36 −6 |
| `app/ponto/tests/test_os6_lastro_sem_banco.py:101` | Reutilização dos dublês corrigidos, preservando a batida PK 17 e isolando o leitor de célula. | +11 −8 |
| `app/core/tests/test_medida_turno_do_par.py:131` | Derivações 49 → 47. B1 46 → 44. | +2 −2 |

A comparação por AST confirmou os mesmos métodos de teste e as mesmas 373 asserções. O diff contém exclusivamente os três arquivos autorizados. [nao verificado]

## Medida da catraca

Medida pela função real `app/core/medida_turno_do_par.py:447`.

| Indicador | Antes de F7 (`b5fbbeb1e`) | Base recebida | Após a cura |
|---|---:|---:|---:|
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 49 | 47 | 47 |
| A1 | 6 | 6 | 6 |
| A2 | 15 | 15 | 15 |
| B1 | 46 | 44 | 44 |
| B2 | 167 | 165 | 165 |

As duas derivações retiradas por F7 foram:

- `_dia_do_contexto_fraco` — hunk `@@ -138,42 +137,41 @@` de x_2. O carimbo passa pelo juiz do turno. `app/chamados/juizes.py:174`.
- `_plantio_na_hora_do_slot` — hunk `@@ -276,15 +265,21 @@` de x_2. A âncora passa a ser o dia declarado. `app/chamados/juizes.py:269`.

Zero identidades novas ou renomeadas nessa baixa. A composição medida contém 54 funções. Os registros de identidades, ocorrências e classificação já correspondiam à medida. `app/core/tests/test_medida_turno_do_par.py:133`, `:191`, `:249`, `:306`.

## Ensaios locais

**172 testes passaram**, em Python sem Django, com bytecode desabilitado. [nao verificado]

- 43 testes da catraca. `app/core/tests/test_medida_turno_do_par.py:473`.
- 65 testes dos dois módulos corrigidos e do selo consumidor. `app/ponto/tests/test_e4b_c5_sem_banco.py:153`, `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.
- 64 testes adicionais identificados na varredura abaixo. [nao verificado]

O RED fornecido em x_1 foi reproduzido retirando `batidas_apuraveis` dos dublês em memória. Três testes representativos voltaram a produzir o `ImportError`. Restaurar o registro 49 também reproduziu a falha `47 not greater than or equal to 49`. `app/ponto/management/commands/supra_juiz.py:73`, `app/core/tests/test_medida_turno_do_par.py:485`.

## Demais testes encontrados [nao verificado]

Todos estes já dispunham da autoridade necessária. Os 64 ensaios adicionais passaram.

- `app/ponto/tests/test_dia_batida_leitores_c10.py:251`.
- `app/api/tests/test_dia_batida_c1.py:121`.
- `app/ponto/tests/test_dedup_retratada_c1.py:130`.
- `app/ponto/tests/test_dedup_retratada_c2.py:73`.
- `app/ponto/tests/test_dedup_retratada_c3.py:64`.
- `app/ponto/tests/test_dedup_retratada_c4.py:42`.
- `app/ponto/tests/test_dia_batida_leitores_c4.py:65`.
- `app/chamados/tests/test_cef_c2_sem_banco.py:65`.

## Mutante de produção

Consulta crua nos dois pontos de leitura do `supra_juiz`. Patch conferido com `git apply --check` e exercitado exclusivamente em memória.

```diff
diff --git a/app/ponto/management/commands/supra_juiz.py b/app/ponto/management/commands/supra_juiz.py
--- a/app/ponto/management/commands/supra_juiz.py
+++ b/app/ponto/management/commands/supra_juiz.py
@@ -67,10 +67,11 @@
     def handle(self, *args, **o):
         from django.db.models import Exists, OuterRef
         from colaboradores.models import Colaborador
+        from ponto.models import Batida
         from chamados.models import ChamadoColaborador
         from chamados.juizes import dia_do_fato, fio_vivo
         from escala.services.leitor_celula import grade_da_celula
-        from ponto.turnos import ausencia_cobre, batidas_apuraveis, dia_das_batidas, janela_com_pad
+        from ponto.turnos import ausencia_cobre, dia_das_batidas, janela_com_pad
         from ponto.supra_juiz import COBRANCA_ORFA_REGENERACAO as motivo_cobranca_orfa
         from ponto.supra_juiz import classificar_dia
         from django.utils import timezone as _tz
@@ -104,7 +105,7 @@
         fim_pad = _tz.make_aware(dt.datetime.combine(pad_fim + dt.timedelta(days=1), dt.time.min))
         # A janela do mapa anterior exigia ao menos uma marca física no pad.
         # Conserva esse universo antes de pedir o mapa histórico completo.
-        marcas_na_janela = batidas_apuraveis(None).filter(
+        marcas_na_janela = Batida.objects.filter(
             colaborador_id=OuterRef('pk'), timestamp__gte=inicio_pad, timestamp__lt=fim_pad)
         for c in Colaborador.objects.filter(empresa_id=o['empresa'], situacao='ativo').filter(Exists(marcas_na_janela)):
             dias_por_batida = dia_das_batidas(c, None, None)
@@ -124,7 +125,7 @@
             g = grade_da_celula(c, ini, fim)
             # adesao = 1a batida do colab no sistema (fato, nao cadastro):
             # antes disso o furo e gate por construcao (cutover/admissao).
-            _p = batidas_apuraveis(c).order_by('timestamp', 'pk').first()
+            _p = Batida.objects.filter(colaborador=c).order_by('timestamp', 'pk').first()
             adesao = dias_por_batida.get(_p.pk) if _p else None
             # T6.1: o leitor nao tem regua-uniao do periodo; os marcos sao do
             # DIA (dna da celula). Passar a uniao aqui era o que fabricava
```

**Morte do mutante [nao verificado].** Os 13 ensaios sem banco exercitados sobreviveram. O teste candidato é `test_RED_R4_supra_primeira_retratada`, que exige o piso da primeira batida viva. `app/ponto/tests/test_pisos_adesao_f5.py:155`. Sua execução depende de Django e banco.

**LEI-AKITA** — origem `app/ponto/turnos.py:2992`, testemunha `app/ponto/tests/test_e4b_c5_sem_banco.py:118`, juízes novos = 0, padrão juiz único.

Certificação pendente pelo Code e pelo Opus verificador.

## 19/12 01:02 · sessao faefeb81014a · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: devolver ao construtor na mesma obra | onde: app/escala/services/cadastro_realidade.py:685

## Bloqueios da volta anterior — x_10

| Bloqueio | Veredicto |
|---|---|
| B1 — Resumo acusa falta de permissão quando a oferta desapareceu | **Curado.** O resumo recebe os estados calculados pelo detalhe. `app/colaboradores/views.py:1088-1092`, `app/folha/retrato_folha.py:1200` |
| B2 — Terceira competência aberta conserva A11 falsa | **Curado parcialmente.** A correção no mesmo vínculo e mês elimina a A11 datada. Uma troca retroativa de vínculo produz o bloqueio abaixo. `app/escala/services/cadastro_realidade.py:678-691` |
| B3 — Atual entregue esconde anterior aberta | **Curado.** A caminhada inclui inicialmente a atual, exclui sua fotografia quando entregue e termina na primeira anterior entregue. `app/escala/services/cadastro_realidade.py:665-668`, `app/ponto/services/esmeril_espelho.py:47-54` |

## BLOQUEIA

### B1 — O filtro mensal julga o vínculo da fotografia, mesmo depois de ele perder autoridade sobre o dia

Contraexemplo concreto, construído pelas portas existentes.

1. Uma fotografia publica aviso de 08/12 para o vínculo A, 6x1 sem folga definida. `app/folha/portas_retencao.py:346-381`
2. O administrador troca retroativamente a escala a partir de 07/12, criando o vínculo B, também 6x1 sem folga definida. A porta encerra A e regenera as células do trecho, passando B a ser a geradora do dia. `app/colaboradores/views.py:465-478`, `app/colaboradores/services/vinculo.py:245-252,316-330,350-361`, `app/ponto/portas/celula.py:349-356`
3. O administrador cadastra uma folga em 03/12 no vínculo A, dentro da sua vigência. O defeito mensal de A passa a falso. B continua com o defeito verdadeiro. `app/escala/views_plano_folgas.py:145-176`, `app/escala/models.py:1388-1397`
4. A lista consulta A pelo identificador gravado na fotografia, elimina a A11 de 08/12 e ignora B. O juiz vigente do vínculo responderia B. `app/escala/services/cadastro_realidade.py:678-691`, `app/escala/alimentacao.py:286-299`

A A11 datada desaparece apesar de o defeito daquele dia continuar vigente. Uma A11 agregada eventualmente existente não recompõe a data. `app/escala/services/cadastro_realidade.py:1230-1243,1395-1397`

O contraexemplo inverso também existe. Caso B tenha folga definida e A continue sem folga, a fotografia pode conservar uma A11 indevida. Quando A é apagado, o leitor conserva seu identificador e pode oferecer um endereço que já não existe. Há produtor dessa exclusão na recusa do aceite de escala. `app/colaboradores/services/vinculo.py:1055-1073`, `app/chamados/services/acoes_chamado.py:143-151`, `app/escala/services/cadastro_realidade.py:683-696,881-884`

**BLOQUEIA por regressão da volta e descumprimento da L-099.** O identificador histórico é testemunha da publicação. A vigência do defeito exige consultar o vínculo que atualmente responde pelo dia, conforme a composição já estabelecida em `app/ponto/supra_juiz.py:162-187,216-224`.

Ocorrência desses contraexemplos na frota fornecida [nao verificado].

## FILA NOVA

**F1 — Consulta mensal por vínculo no request da lista.** Para 100 colaboradores com um vínculo 6x1 defeituoso cada, em dois meses civis, o caminho pode acrescentar 200 consultas de existência de `FolgaDia`, além da carga em lote dos vínculos. O cache limita a consulta por vínculo/mês. O custo e a latência efetivos em produção estão [nao verificado]. `app/escala/services/cadastro_realidade.py:678-691`, `app/escala/models.py:1393-1397`

Os nove itens de fila de x_10 não foram recontados.

## 1. UM DONO

Para os dias da medida fornecida, a apresentação esperada pela cópia é:

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

Fundamento em `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`. Resultado efetivo em produção [nao verificado].

- **Escritor:** conserva fio, dono operacional e verbo vindos do C19. O aviso cadastral ocupa campo próprio. `app/folha/portas_retencao.py:369-407`
- **Resumo e detalhe:** compartilham `_rotulos_dos_dias_publicados`. `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`
- **PDF e Raio-X da Folha:** consomem o mesmo LED e a distribuição dos donos. As ações individuais por data ficam na gaveta. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** conserva o fio, verbo, destinos autorizados e aviso. `app/folha/fora_da_folha.py:351-365`
- **Vigia:** dá precedência à porta do C19. Consulta a classificação cadastral quando inexiste porta operacional. `app/chamados/services/vigia_fio.py:644-667`

A indisponibilidade do Plano agora resulta em `sem_destino`. A negativa de permissão resulta em `sem_portao`, que o resumo e o detalhe utilizam. O contraexemplo anterior foi eliminado. `app/chamados/services/tarefa_do_dia.py:1008-1020`, `app/folha/retrato_folha.py:1103-1110,1196-1202`

Permanece a questão do endereço histórico quando o vínculo muda. A leitura da gaveta consulta a oferta vigente e reaplica nela o EC e posto da fotografia. `app/folha/portas_retencao.py:297-312`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, gravado por `montar_linhas`. Lido por `fio_da_linha`, baldes e LED. `app/folha/retrato_folha.py:478-491,1331-1354` |
| `fio`, `dono` da tarefa | Fio do C19 e balde correspondente. Lidos pela agregação, gaveta e retenção individual. `app/folha/portas_retencao.py:383-403`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência, turno e alvo quando aplicáveis. Usado para consultar a oferta vigente. `app/folha/portas_retencao.py:149-153,247-267,397-403` |
| `enderecos` | Ofertas estruturadas do C19, com EC e posto acrescentados ao Plano. `app/chamados/services/tarefa_do_dia.py:925-950`, `app/folha/portas_retencao.py:390-403` |
| `destinos` | Referências resumidas de tela/id, utilizadas também pelo leitor do acervo. `app/folha/portas_retencao.py:394-403` |
| `aviso_cadastral` | Classificação L-099, data, vínculo, posto e texto. Lido pela gaveta, retenção individual e lista A11. `app/folha/portas_retencao.py:369-381,411-417`, `app/escala/services/cadastro_realidade.py:673-696` |
| `avisos_cadastrais` | Projeção plural dos avisos diários, incluindo a representação antiga. `app/folha/retrato_folha.py:1271-1275,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1354` |

A data do aviso é a data da célula retida. O defeito mensal usa o mês civil dessa data. `dia_do_turno` é transportado separadamente para localizar a operação no Fio. `app/folha/export.py:1373-1374`, `app/folha/portas_retencao.py:149-153,369-378`, `app/chamados/services/tarefa_do_dia.py:997-1009`

Os significados dos campos estão preservados. O bloqueio novo está no emprego da identidade histórica como autoridade cadastral vigente. `app/escala/services/cadastro_realidade.py:678-691`

## 3. FOTO

| Caso | Comportamento |
|---|---|
| Foto antiga com aviso plural | Recupera o aviso e, se faltar EC gravado, resolve o vínculo do dia em lote. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:678-696` |
| Foto anterior aos avisos | Conserva o fio agregado e os mecanismos legados. `app/folha/retrato_folha.py:478-491,1098-1099,1141-1143` |
| Linha mista | Exibe contagens de datas por dono. `app/folha/retrato_folha.py:603-629` |
| União | Concatena publicações e agrega os fios das partes. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | Exibe a indicação de indisponibilidade e omite o link. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1103-1110,1133-1137` |
| Usuário sem permissão de Retrato | Recebe queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | A publicação deixa de criar o aviso de folga indefinida. O C19 pode oferecer a correção do vínculo. `app/folha/portas_retencao.py:14-20,346-352`, `app/chamados/services/tarefa_do_dia.py:778-784` |

Sem fotografia ou aviso conhecido, a A11 datada fica ausente. Sem endereço operacional, a lista ainda consegue consumir o aviso. Sem EC recuperável, apresenta a indicação de falta de vínculo publicado. O leitor está fora da guarda de exceções usada para outros produtores da lista. `app/escala/services/cadastro_realidade.py:661-681,881-887,1105-1114`

## 4. LISTA

A C15 desta funcionalidade saiu do produtor, do registro de assinaturas e da apresentação. A ocorrência `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:692-696,1197-1199,1294`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`

A medida contém 500 dias publicados, dos quais 401 pertenciam a pessoas já presentes pela A11 agregada. A identidade do respectivo vínculo/mês e a cobertura efetiva após o pouso estão [nao verificado]. `x_4_medida.txt:1-4` [nao verificado]

- A supressão da agregada exige EC medido, EC atualmente resolvido e mês civil da medição coincidentes com a datada. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1237`
- A cobertura da datada falha no bloqueio novo, quando muda a autoridade sobre a data. `app/escala/services/cadastro_realidade.py:685-691`
- O desempate em discordância consulta o juiz atual ou reaproveita a resposta vigente da C11. A remoção da C14 utiliza a data da própria iteração. `app/escala/services/cadastro_realidade.py:1325-1359`
- A data e o link aparecem no HTML e no PDF da lista. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1451-1459`

**Consumidores de `dias_na_lista`**

- Reatamento conserva o produtor próprio C11 e exige pai LIMBO vivo na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- Alarme passa a reconhecer a A11 datada como CADASTRO e pode retirar o dia sem porta do fio morto. A supressão indevida do bloqueio novo pode retirar essa proteção. `app/chamados/services/vigia_fio.py:196-208,268-279`
- Backfill de disputas pode receber outro conjunto de candidatos, pois seleciona os dias classificados como `sem_porta`. Sua execução permanece sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82`, `app/config/crons.py:888-889`

## 5. DINHEIRO

**Nenhuma alteração direta de minuto, fechamento ou TXT encontrada no caminho estático.**

1. A geração do TXT obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor das células julgadas. `app/folha/export.py:1096-1101,1356-1392`
3. A publicação do aviso acontece depois da classificação e da obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas continuam saindo dos fechamentos e da seleção de entrada. `app/folha/export.py:826-850`
5. O cron automático chama o lavrador do Retrato, que grava `linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

O juiz monetário de escala certa consulta `assinaturas_do_colab` diretamente. Os novos metadados somente são registrados quando existe dicionário `medida`. `app/escala/services/escala_certa.py:26-47`, `app/ponto/services/esmeril_espelho.py:115-119`

A alteração dos candidatos a uma futura execução do backfill pode ter efeitos indiretos nos atos executados. Esses efeitos e a igualdade monetária e de hashes da frota estão [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:536-552`

## 6. LEIS

- **L-129 vigente.** A pergunta exigível e alcançável pelo colaborador dá precedência ao fio colab. Essa decisão permanece dentro do C19. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`
- **L-099 vigente.** Folga indefinida é CADASTRO, inclusive na batida ímpar. O novo bloqueio viola a coerência do vínculo do dia. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`
- **C11 preservada.** Mantém célula indefinida, pergunta viva, ausência de porta, defeito mensal e terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`
- **F6 preservada no desempate.** A seleção anterior ao desempate ainda pode fornecer o insumo errado, conforme o bloqueio. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:685-691,1325-1359`

A L-129 continua dando ao colaborador o dono operacional do dia em que ele deve responder. A decisão cadastral da L-099 responde à divergência, conforme os cortes vigentes. `app/docs/CORTES.md:567,648`

## 7. SELO

O recibo fornecido registra **266 testes verdes, quatro mutantes mortos e quatro falhas no RED**. `x_9_red_mutantes.txt:1-6` [nao verificado]

Os novos testes mordem estados, cardinalidade, destino, vigência mensal e preservação da fotografia, além do texto apresentado. `app/folha/tests/test_dono_cadastral_do_dia.py:302-333,592-662,664-717`

Limites da certificação:

- O selo de correção mensal lança uma folga pela porta existente, porém mantém a identidade do EC. Escapa a troca de geradora do bloqueio novo. `app/folha/tests/test_dono_cadastral_do_dia.py:592-625`
- A fixture das três competências cria fotografias diretamente. As datas 19/10 e 23/11 ficam fora do intervalo das células criadas pela fixture, que vai de 21/10 a 20/11. O formato é possível em produção com células indefinidas correspondentes. A geração integral dessas fotografias pelo lavrador está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:37,76-81,175-188,575-582`
- A fixture da resposta aguardando validação inclui o chamado-container, mas força o veredito e os protestos da célula. Reprodução integral pelos escritores naturais [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:87-116`
- O selo de C11 conserva os candidatos mediante supressão artificial de uma oferta DP. Equivalência sem mock [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:782-804`

## 9. LAVRA DO ESMERIL

Os novos campos são justificáveis para identificar a pendência efetivamente medida.

- `medido_ate` indica o fim da janela da medição.
- `ecs_a11` identifica o vínculo que produziu a A11, inclusive sem célula.

A identidade sai da própria medição, e os dois campos são gravados pelo escritor existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283,348-382`

### Leitores de `ler_lavra`

| Leitor | Lavra antiga |
|---|---|
| Cadastro x Realidade | Conserva agregada e datada quando falta identidade da medição. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1243` |
| Aplicação da proposta | Consome `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Consome `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Consome `por_colab` e vínculo vigente. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores. `app/ponto/services/pautas_do_esmeril.py:27-33,57-61` |
| Pauta semanal | Consome `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona os quatro campos anteriores. `app/api/views_mensageria.py:1810-1814` |

A lavra vazia conserva a inclusão das A11 datadas, sujeitas ao filtro mensal. A lista reúne o cadastro antes de verificar se existe conteúdo no Esmeril. `app/escala/services/cadastro_realidade.py:1111-1112,1131-1137`

**`janela` conserva o resultado anterior**, inclusive sem empresa e quando a atual está entregue. Começa na atual, examina cada anterior pelo K6 e pela existência de célula, e termina ontem. Sem empresa, usa o corte padrão e dispensa a consulta K6. `app/ponto/services/esmeril_espelho.py:38-78`, `app/ponto/janelas.py:48-84`

## 10. CAMPO NOVO

`sem_acesso` exige usuário identificado, consulta fora da lavra, estado de permissão negada e existência de destino. `app/folha/portas_retencao.py:353-358`

O campo é removido nas duas entradas da fotografia e consumido pela retenção individual. O app continua lendo sua própria consulta de perguntas pendentes. `app/folha/fora_da_folha.py:269,309-313,359-365`, `app/chamados/services/pergunta_no_app.py:70-79`

Sem `medido_ate`, conservar as duas A11 é coerente com a identidade desconhecida da medição. Suprimir a agregada poderia apagar a pendência de outro vínculo/mês. `app/escala/services/cadastro_realidade.py:1141-1148,1230-1237`

A duplicação temporária termina na primeira lavra nova bem-sucedida. O cron está agendado diariamente às **08:52**. Duração efetiva e eventuais atrasos em produção [nao verificado]. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:355-382`

## 8. CLASSES DE REPROVAÇÃO

| Classe | Veredicto |
|---|---|
| Segundo juiz | C19 preservado. O filtro cadastral usa vínculo histórico sem confirmar a autoridade vigente, conforme o bloqueio novo. `app/folha/portas_retencao.py:383-407`, `app/escala/services/cadastro_realidade.py:685-691` |
| Segundo escritor | Campos novos passam pelo escritor existente. `app/ponto/services/esmeril_espelho.py:348-382` |
| Relógio fora da borda | A derivação pelo carimbo saiu. Permanece o resíduo anteriormente declarado do retentor financeiro. `app/escala/services/cadastro_realidade.py:1141-1148`, `app/folha/fora_da_folha.py:141-144` |
| Derivação paralela | A composição do vínculo e defeito mensal diverge da autoridade de cadastro do dia. `app/ponto/supra_juiz.py:162-187,216-224` |
| Consulta por linha | Nova F1 desta volta. `app/escala/services/cadastro_realidade.py:686-691` |
| Selo sem mordida | Mutantes relatados mortos. Escapa o caso de troca de vínculo após a fotografia. `x_9_red_mutantes.txt:1-6`, `app/folha/tests/test_dono_cadastral_do_dia.py:592-625` |
| Campo com dois significados | Fio operacional e classificação cadastral separados. `app/folha/portas_retencao.py:374-407` |
| Comentário falso | A descrição de aviso cujo defeito mensal ainda vigora é mais forte que a garantia oferecida pelo leitor, conforme o bloqueio. `app/escala/services/cadastro_realidade.py:645,685-691` |

## 11. ESTA VOLTA

**(a) Filtro e inversão do teste.** Sim, a troca de vínculo pode esconder um aviso ainda válido. EC apagado conserva o aviso, mas pode deixar endereço inválido. A competência atravessando meses está tratada corretamente pelo uso de `dia.year` e `dia.month`. `app/escala/services/cadastro_realidade.py:678-696`

A inversão do teste com juiz retornando `None` é correta **quando o defeito mensal foi efetivamente corrigido no vínculo que responde pelo dia**. A consulta mensal fornece essa resposta independentemente da disponibilidade do desempate F6. O teste direto do desempate ainda conserva o aviso com resposta `None`. `app/folha/tests/test_dono_cadastral_do_dia.py:675-690,713-717`

**(b) Consultas adicionais.** Uma consulta por chave distinta de EC/ano/mês cujo template seja 6x1 sem folga semanal, além da carga `in_bulk` e de uma consulta K6 para a competência atual por empresa com fotografia. Para a mesma chave mensal, o custo permanece constante ao aumentar o número de dias. `app/escala/services/cadastro_realidade.py:665-691`, `app/escala/models.py:1393-1397`

**(c) Caminhada.** Correta. Atual entregue e anterior aberta visita a anterior. Atual entregue e anterior entregue encerra a caminhada antes de alcançar a terceira. O selo cobre ambas as situações. `app/ponto/services/esmeril_espelho.py:47-54`, `app/folha/tests/test_dono_cadastral_do_dia.py:628-648`

**(d) Chamadores sem `dias_visiveis`.** O censo localizou como único chamador de produção de `o_que_fazer` o painel do colaborador, que agora fornece esse argumento. Os chamadores de teste podem continuar omitindo-o para formatar a foto. `app/colaboradores/views.py:1091-1092`, `app/folha/retrato_folha.py:1146,1200`, `app/folha/tests/

[truncado em 20000 de 20456 caracteres]

## 19/12 00:57 · sessao 5992728da6f1 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: suite inteira da fatia 2 | onde: app/chamados/services/disputa_emissao.py:499

## 0. Delta sobre x_6

**O bloqueio anterior fechou.** A releitura voltou a ocorrer exclusivamente no retorno verdadeiro, como na base. A escrita da trilha complementar ocorre depois da saída do atomic do reate. (`app/chamados/services/disputa_emissao.py:496-520`, `x_7_delta_f3_f4.patch`)

O contraexemplo de x_6 agora está selado. O reconciliador real sofre o veto da competência entregue, preserva a retenção e retorna `False`. O teste arma uma falha na releitura posterior, exige que ela jamais seja chamada e confere a retenção persistida. (`app/chamados/reconciliador.py:2010-2017`, `app/chamados/tests/test_emissao_reata_orfa.py:172-228`)

### Os três itens de fila anteriores

| Classificação | Contraexemplo e fundamento |
|---|---|
| **FILA 1** — Seletor de auditoria | O operador abre a auditoria e encontra a ação nova na listagem, mas precisa usar o GET explícito para filtrá-la. O seletor possui um conjunto fechado de ações. (`app/core/models.py:285-293`, `app/core/views.py:705-706`, `app/templates/core/log_auditoria.html:23-27`) |
| **FILA 2** — Autoria antes do savepoint | A resolução preguiçosa de `request.user` pode falhar no banco antes da proteção transacional da auditoria. A exposição já existia no escritor comum. A ocorrência especificamente na ação nova em produtor real está [nao verificado]. (`app/core/observ.py:110-139`) |
| **FILA 3** — Concorrência sem atomic externo | Uma segunda transação pode costurar a pergunta entre o nascimento confirmado e a tentativa de reate. A foto de exceção fixa o destino em `None`, ainda que a segunda escrita tenha sobrevivido. Os principais produtores identificados seguram a transação do colaborador. Um produtor real que alcance essa janela está [nao verificado]. (`app/chamados/models.py:3468`, `app/chamados/services/disputa_emissao.py:490-510`, `:720-736`, `app/chamados/reconciliador.py:1604-1609`) |

Nenhum dos três satisfaz, pela evidência disponível, a condição de bloqueio estabelecida nesta verificação. Ocorrências em produção [nao verificado].

## 1. Contrato

As portas `abrir` e `abrir_conversa` convergem em `_sob_contrato` e `_nascer`. O INSERT precede a trilha de nascimento. O reapontamento e o reuso retornam antes dela. (`app/chamados/models.py:3438-3469`, `:3666-3700`)

Os produtores diretos de declaração, despacho administrativo e emissão também passam por essas portas. (`app/chamados/services/declaracao_texto.py:403`, `:709`, `app/chamados/services/acoes_disputa.py:278`, `app/chamados/services/disputa_emissao.py:466`, `:471`, `:938`, `:1547`)

A matriz da trilha fica assim.

| Caso | Nascimento | Retorno | Falhou | Destino após reate | Carimbo após reate |
|---|---|---|---|---|---|
| Destino derivado | ID | — | — | — | — |
| Porta direta órfã | null | — | — | — | — |
| C2 costura | null | true | false | ID | false |
| C1 encerra | null | true | false | null | true |
| Histórico carimba | null | true | false | ID | true |
| Veto | null | false | false | null | false |
| Exceção com rollback | null | null | true | null | false |

Fundamento da matriz: `app/chamados/models.py:3693-3696`, `app/chamados/services/disputa_emissao.py:490-520`, `app/chamados/tests/test_emissao_reata_orfa.py:79-90`, `:123-169`, `:213-254`, `:310-340`, `app/chamados/tests/test_porta_pergunta_identidade.py:178-197`.

A releitura no verdadeiro é necessária porque o S128 carrega outra instância da pergunta e nela grava o carimbo. O falso com veto histórico já relê a pergunta dentro do reconciliador, depois do rollback da cerca. (`app/chamados/services/disputa_emissao.py:2213-2219`, `:2279-2280`, `:2358-2361`, `app/chamados/reconciliador.py:2002-2017`)

O nascimento e o reate imediato têm cobertura nas portas identificadas, ressalvadas as falhas best-effort e a fila 3. (`app/chamados/models.py:3685-3700`, `app/chamados/services/disputa_emissao.py:490-520`, `app/core/observ.py:110-153`)

O contrato geral da obra de estancar as órfãs permanece pendente. O teste da pré-adoção exige expressamente a sobrevivência da pergunta sem destino. A presente fatia instrumenta esse nascimento. (`x_3_aval.txt:3`, `app/chamados/tests/test_emissao_reata_orfa.py:137-148`)

O texto integral dos requisitos específicos D1–D6 da fatia está [nao verificado].

## 2. Quem escreve e quem lê

### Escritores e leitores específicos

| Campo ou ação | Escritor | Leitor específico |
|---|---|---|
| `destino_no_nascimento` | `models.py:3696` | `test_emissao_reata_orfa.py:62-63`, `test_porta_pergunta_identidade.py:191-192` |
| `retorno` | `disputa_emissao.py:509`, `:517` | `test_emissao_reata_orfa.py:72` |
| `falhou` | `disputa_emissao.py:509`, `:517` | `test_emissao_reata_orfa.py:72` |
| `destino_apos_reate` | `disputa_emissao.py:509`, `:518` | `test_emissao_reata_orfa.py:73` |
| `materializada_apos_reate` | `disputa_emissao.py:510`, `:519` | `test_emissao_reata_orfa.py:74` |
| `pergunta_reate_na_emissao` | `disputa_emissao.py:507`, `:515` | `test_emissao_reata_orfa.py:55`, `:69`, `test_porta_pergunta_identidade.py:188` |

Arquivos da tabela situados em `app/chamados/`, `app/chamados/services/` e `app/chamados/tests/`, respectivamente.

A escrita física converge no escritor comum `core.observ.evento`, inclusive pelo adaptador `registrar_log`. O selo existente cobra a exclusividade desse INSERT. (`app/core/auditoria.py:17`, `app/core/observ.py:152`, `app/core/tests/test_contract_trilha.py:57-59`)

### Leitores abrangentes com efeito

| Consumidor | Efeito |
|---|---|
| Tela de auditoria | Uma linha adicional no total e na janela limitada a 500 registros. A ação recebe o estilo genérico da tabela. (`app/core/views.py:701-734`, `app/templates/core/log_auditoria.html:54-74`) |
| Contador `escritas_por_cron` | Soma uma linha por tentativa auditada quando o ator integra os crons consultados. A lista de juízes por varredura está vazia na cópia. (`app/chamados/services/vigia_loop.py:71-95`, `app/config/crons.py:2174-2239`, `:2501-2510`) |
| Foto E4B | Inclui a linha nova e o JSON acrescido na comparação de campos. A cerca verifica o alcance associado à pergunta. (`app/chamados/services/foto_e4b.py:124-166`, `:258`, `:322-334`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:551-565`) |
| Raspagem da sombra | Percorre o JSON recursivamente. Conserva os IDs destas chaves, booleanos e nulos. (`bin/sombra_regras_pessoais.py:36-45`, `:148`) |

No E4B, a pergunta recém-criada já participa da mesma foto e da mesma verificação de alcance. Uma nova recusa provocada exclusivamente pela linha complementar está [nao verificado]. (`app/chamados/services/foto_e4b.py:258`, `:322-334`)

### Leitores cujos filtros excluem a ação nova

- Vitalidade, retratação e tranca do dia. `app/chamados/juizes.py:308`, `:1491`, `:1513`, `:1532`, `app/chamados/services/carga_pergunta_viva.py:106`.
- Recusas e retenções. `app/chamados/models.py:455`, `:1273`, `:1300`, `:3648`, `app/chamados/reconciliador.py:509`, `:529`, `app/chamados/services/materializacao.py:2573`.
- Histórico, canal, abertura do atendimento, transições e reabertura. `app/chamados/services/historico.py:86`, `app/chamados/canal.py:19-35`, `app/chamados/views.py:619-624`, `app/chamados/services/verbos.py:304`, `app/chamados/services/vigia_loop.py:28`, `:114`, `app/chamados/services/trilha_reabertura.py:57-67`.
- Cadastro, vínculos, regeneração, folgas e férias. `app/colaboradores/views.py:320`, `app/escala/services/vigencia_sem_trilha.py:57`, `app/escala/services/regeneracao.py:58`, `app/escala/folgas.py:550`, `app/ferias/services.py:215`.
- Batidas, veredito e competência. `app/ponto/services/retratar_humano.py:34`, `:59`, `:234`, `app/ponto/services/flip_batida.py:87`, `app/ponto/services/par_relampago_na_lista.py:30`, `:42`, `:55`, `app/ponto/services/veredito_celula.py:116`, `app/ponto/services/fechamento.py:73`, `app/ponto/portas/celula.py:1198`, `:1215`.
- Comandos e notificações. `app/chamados/management/commands/medir_ramo_slot_celula.py:172`, `:207`, `app/chamados/management/commands/auditar_invariantes_chamados.py:125`, `app/ponto/management/commands/alertar_disputas_pendentes.py:94`, `app/ponto/management/commands/batidas_retratadas_por_humano.py:40`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:159`, `app/api/views.py:1902`, `app/core/intake_conversa.py:116`.
- O censo das portas de tela restringe suas ações às assinaturas `registrar_log(request, ...)` extraídas das views. (`app/core/portas_da_tela.py:150`, `:179`)

### Selos que contam trilhas

O selo de identidade continua contando especificamente `pergunta_emitida`. Os selos C7 que esperam uma única linha por pergunta sem filtro de ação inserem o estoque diretamente na fixture. (`app/chamados/tests/test_porta_pergunta_identidade.py:164`, `app/chamados/tests/test_c7_red_minimos.py:110-118`, `:231`, `:276`)

Os contadores abrangentes de idempotência e vigia comparam a quantidade anterior com a posterior ao ato examinado. (`app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:117-120`, `:196-204`, `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:130-137`, `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:349-354`)

Resultado dos demais selos na suíte inteira e leitores externos à cópia [nao verificado]. [nao verificado]

## 3. Transação

| Ocorrência | Efeito persistido |
|---|---|
| Nascimento bem-sucedido | Pergunta e trilha pertencem ao atomic da porta. |
| INSERT da trilha de nascimento falha | O savepoint da auditoria desfaz seu INSERT. O nascimento pode prosseguir. |
| Reate verdadeiro e releitura bem-sucedida | Conserva os efeitos do reate e tenta gravar a trilha complementar. |
| Retorno falso com retenção | Conserva a retenção. A emissão dispensa releitura adicional. |
| Exceção dentro do reate | Desfaz seus efeitos e tenta registrar a falha após o rollback. |
| Falha na releitura do retorno verdadeiro | Desfaz o reate, conforme a conduta anterior da base. |
| INSERT da trilha complementar falha | Desfaz a escrita de auditoria em seu próprio savepoint. |
| Atomic externo posteriormente desfeito | Desfaz todas as gravações subordinadas a ele. |

Fundamento: `app/chamados/models.py:3468-3473`, `:3685-3700`, `app/chamados/services/disputa_emissao.py:496-520`, `app/core/observ.py:128-153`, `x_1_diff.patch`.

Dentro de atomic externo, a falha do INSERT de auditoria fica isolada pelo savepoint. Fora dele, o escritor abre sua própria transação. Em ambos os casos permanece a ressalva da preparação da autoria antes do savepoint, fila 2. (`app/core/observ.py:110-152`)

Os testes provocam violação real da coluna `acao` obrigatória e verificam a sobrevivência do destino e do chamado. (`app/core/models.py:294`, `app/chamados/tests/test_emissao_reata_orfa.py:272-308`)

## 4. Regra

O encadeamento de negócio continua pelas portas existentes.

- Emissão e derivação de destino — `criar_ou_atualizar_disputa` → `gerar_perguntas_disputa` → `PerguntaDisputa.abrir`. (`app/chamados/services/disputa_emissao.py:769`, `:433`, `:471`)
- Costura e encerramento — `reatar_pergunta_orfa` utiliza as portas de derivação, histórico, C1 e C2, com a cerca e os juízes existentes. (`app/chamados/reconciliador.py:1913-2018`, `app/chamados/services/fio.py:1224-1262`)
- Fechamento da disputa pelo C7 — permanece na efetiva resolução da pergunta. (`app/chamados/reconciliador.py:415-421`)
- Envio — permanece condicionado à disputa nascida ou aos motivos novos, com o silenciamento da fábrica. (`app/chamados/services/disputa_emissao.py:778-782`, `:2054-2064`, `app/chamados/services/fabrica_da_celula.py:220-221`)

O diff fornecido acrescenta a instrumentação a essas chamadas e conserva a condição de releitura da base. Mudança de decisão de negócio demonstrada nesta volta: nenhuma. (`x_1_diff.patch`, `app/chamados/services/disputa_emissao.py:490-520`)

O I8 continua contando perguntas vivas de motivos atendíveis com destino nulo. A instrumentação, por si, conserva esse universo. (`app/chamados/management/commands/auditar_invariantes_chamados.py:833-870`)

## 5. Custo

Delta estático perante a main, com auditoria bem-sucedida.

| Caminho | Queries adicionais de dados | SQL incluindo bordas transacionais |
|---|---:|---:|
| Nascimento com destino ou porta direta | 0 | 0 |
| Reate verdadeiro | 1 INSERT | 3 |
| Reate falso | 1 INSERT | 3 |
| Reate com exceção | 1 INSERT | 3 |
| Reuso | 0 | 0 |

O SELECT do retorno verdadeiro já existia na base. A releitura adicional no falso, introduzida na f2, foi retirada. A linha complementar paga seu INSERT e a borda transacional própria. (`x_1_diff.patch`, `x_7_delta_f3_f4.patch`, `app/core/observ.py:139-152`)

Há lote no `processar_cartorio`, que percorre colaboradores e células julgadas, e no consumidor de eventos de célula. O custo adicional é proporcional às perguntas recém-emitidas que tentam o reate. (`app/ponto/management/commands/processar_cartorio.py:60-70`, `app/ponto/services/cartorio.py:1159-1174`, `app/chamados/reconciliador.py:1604-1609`, `app/chamados/services/fabrica_da_celula.py:301-304`)

Tempo real, volume adicional de auditoria e resultado do selo de teto de queries [nao verificado]. O teto é cobrado em `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`.

## 6. Dinheiro e dado pessoal

- O diff fornecido contém somente instrumentação do nascimento e do resultado do reate. A validação e o plantio permanecem nas portas existentes. (`x_1_diff.patch`, `app/chamados/services/validacao.py:705`, `:841`, `:862`)
- Alteração efetiva de minutos pagos, células, competência entregue ou TXT em produção [nao verificado].
- A trilha acrescenta uma relação identificável entre pergunta e chamado por meio dos IDs de destino. A linha complementar também registra a autoria e o IP pelo mecanismo comum. (`app/chamados/models.py:3696`, `app/chamados/services/disputa_emissao.py:507-519`, `app/core/observ.py:112-152`)
- O JSON novo contém exclusivamente IDs, booleanos e nulos. A descrição é fixa. (`app/chamados/services/disputa_emissao.py:507-519`)

## 7. Selo

Os testes mordem principalmente pelo estado persistido e pela fidelidade do JSON. Também verificam quantidade, ordem das linhas e descrição literal. (`app/chamados/tests/test_emissao_reata_orfa.py:57-77`, `app/chamados/tests/test_porta_pergunta_identidade.py:188-197`)

A mordida da f3 exige a sobrevivência da retenção real e impede a releitura adicional. Uma alteração textual seria insuficiente para satisfazer a asserção. (`app/chamados/tests/test_emissao_reata_orfa.py:212-228`)

A mordida da f4 é consistente com o código. A costura escreve na instância original, o S128 carimba outra instância e o teste compara a trilha com a pergunta relida do banco. Sem a releitura do retorno verdadeiro, o carimbo registrado pela trilha diverge. (`app/chamados/services/fio.py:1257-1261`, `app/chamados/services/disputa_emissao.py:2280`, `:2358-2361`, `:498-500`, `app/chamados/tests/test_emissao_reata_orfa.py:326-340`)

O anexo x_4 informa:

- Controle, 27 testes, OK. [nao verificado]
- `f3_nunca_rele`, 27 testes, uma falha no caso histórico. [nao verificado]

Referência: `x_4_red_mutantes.txt:1-2`. Execução independente e resultado dos demais mutantes nesta volta [nao verificado].

As fixtures representam estados admitidos pelo código. A fábrica admite pergunta de dia trabalhado em competência entregue. O reconciliador possui expressamente o ramo de estoque histórico encerrado. (`app/chamados/services/fabrica_da_celula.py:214-234`, `app/chamados/reconciliador.py:1938-1967`)

Para o caso histórico de célula concorde, existe possibilidade estrutural pelo emissor da API, que calcula motivos, registra a batida e depois entrega os motivos à emissão. A ocorrência exata dessa combinação em produção, inclusive o estoque semeado por `bulk_create`, está [nao verificado]. (`app/api/views.py:645-661`, `:759`, `app/chamados/tests/test_emissao_reata_orfa.py:310-324`)

## 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A emissão lê o resultado da autoridade existente. (`app/chamados/services/disputa_emissao.py:498`) |
| Segundo escritor | A trilha converge em `evento`. (`app/core/observ.py:152`) |
| Relógio fora da borda | A linha recebe o carimbo automático normal da auditoria. (`app/core/models.py:307`) |
| Derivação paralela | A foto lê o destino e o carimbo da pergunta. (`app/chamados/services/disputa_emissao.py:518-519`) |
| Selo sem mordida | O mutante da ausência de releitura foi morto segundo x_4. (`x_4_red_mutantes.txt:2`) |
| Ordem de trava | A nova ação acrescenta o atomic de auditoria. A ressalva concorrente permanece na fila 3. (`app/chamados/services/disputa_emissao.py:497-520`, `app/core/observ.py:139`) |
| Campo com dois significados | `materializada_apos_reate` expressa presença do carimbo. `retorno=None` expressa a tentativa desfeita por exceção, inclusive na releitura já existente. (`app/chamados/services/disputa_emissao.py:498-519`) |
| Comentário falso | O comentário do retorno falso corresponde ao ramo de retenção real. A ressalva da foto de rollback sem atomic externo permanece na fila 3. (`app/chamados/services/disputa_emissao.py:505-515`, `app/chamados/reconciliador.py:2014-2017`) |

**Limites do laudo.** A base Git e o hash da cópia estão [nao verificado], pois o diretório disponibilizado carece de metadados Git acessíveis. A suíte inteira, o efeito financeiro e o comportamento em produção estão [nao verificado]. [nao verificado]

A conferência foi somente leitura, sem subagentes e sem alteração de arquivos. Houve sobreposição parcial de algumas janelas de leitura, em desacordo com a dieta solicitada.

## 19/12 00:53 · sessao f96ba21ea6d1 · B3-SOLTA-INSTAVEL · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e verificacao pelo opus | onde: bin/suite_impacto_host.sh:220

## Diff por função

- `isolamento()` remove as duas variáveis herdadas na fronteira do bwrap, conforme D1. (`bin/suite_impacto_host.sh:218-220`)
- O dublê do bwrap aplica `unset` efetivamente. (`bin/tests/test_suite_impacto_host_mundo.sh:212`)
- O caso `ambiente_volta` exporta ambas as variáveis e exige que o selo fictício receba ambas ausentes. (`bin/tests/test_suite_impacto_host_mundo.sh:408-426`)

## RED-CERTO

Executei `bash -n` nos dois arquivos e `bash bin/tests/test_suite_impacto_host_mundo.sh` nos quatro cenários.

| Cenário | RC | Resultado observado |
|---|---:|---|
| Antes da cura | 1 | `RED: selo herdou VOLTA_PORQUE` |
| Com a cura | 0 | `test_suite_impacto_host_mundo: OK` |
| Mutante VOLTA_PORQUE | 1 | `RED: selo herdou VOLTA_PORQUE` |
| Mutante SUITE_IMPACTO_VOLTA | 1 | `RED: selo herdou SUITE_IMPACTO_VOLTA` |

As falhas ocorreram na asserção nova, em `bin/tests/test_suite_impacto_host_mundo.sh:408-414`.

A execução utilizou os dublês existentes e uma prova Git sintética entregue pelo modo de leitura de `SELOS_MUNDO_DIR` (`bin/tests/test_suite_impacto_host_mundo.sh:537-542`). Montagem real e suite inteira [nao verificado].

## Quem mais lê

- `VOLTA_PORQUE` — `bin/suite.sh:260,275,276`.
- `SUITE_IMPACTO_VOLTA` — `bin/vizinhos_da_volta.py:27`.
- Ambiente próprio do teste — `bin/tests/test_suite_impacto.py:91-93,698,1053`.
- Escritores de origem — `bin/volta_intermediaria.sh:70` e `bin/suite.sh:272`.

D3 atendida pelo dado fornecido. Os seis selos de x_2 e os onze de x_3 apresentaram rc=0 (`x_2_resto_suite.txt:1-8`, `x_3_resto_demais.txt:1-13`).

## Mutantes

Ambos conferidos com `git apply --check` em cópia descartável.

**M1 — retirar a remoção de VOLTA_PORQUE.**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -217,7 +217,7 @@
   fi
   "${limite_cmd[@]}" bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
     "${montagem_worktrees[@]}" "${montagem[@]}" "${git_mount[@]}" --chdir "$copia" --setenv TMPDIR /tmp \
-    --unsetenv VOLTA_PORQUE --unsetenv SUITE_IMPACTO_VOLTA "$@" </dev/null
+    --unsetenv SUITE_IMPACTO_VOLTA "$@" </dev/null
 )
 
 # A saída de --montagem é texto da candidata. Só a montagem estática RO é
```

**M2 — retirar a remoção de SUITE_IMPACTO_VOLTA.**

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -217,7 +217,7 @@
   fi
   "${limite_cmd[@]}" bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
     "${montagem_worktrees[@]}" "${montagem[@]}" "${git_mount[@]}" --chdir "$copia" --setenv TMPDIR /tmp \
-    --unsetenv VOLTA_PORQUE --unsetenv SUITE_IMPACTO_VOLTA "$@" </dev/null
+    --unsetenv VOLTA_PORQUE "$@" </dev/null
 )
 
 # A saída de --montagem é texto da candidata. Só a montagem estática RO é
```

LEI-AKITA: origem=bin/suite_impacto_host.sh::isolamento, testemunha=ambiente do selo, RED=bin/tests/test_suite_impacto_host_mundo.sh:408-426, quem-mais-le=censo acima, juizes novos=0, padrao=n/a (instrumento).

Certificação pendente do Code e do opus.

## 19/12 00:52 · sessao f9d8570efd44 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: verde | proximo: construtor_p9 pelo rito normal | onde: CLAUDE.md:149 [nao verificado]

1. **Verde.** A dispensa literal é permitida e o aval preserva o rito de pouso. (CLAUDE.md:223-225, CLAUDE.md:171-174, x_1_aval.txt:3-4). [nao verificado]
2. **Verde.** O brief cura o vazamento na fronteira do isolamento e acrescenta RED comportamental, preservando tetos e asserções existentes. (bin/suite_impacto_host.sh:218-219, bin/tests/test_suite_impacto_host_mundo.sh:212, x_2_brief_p9.md:18-21).
3. **Verde.** O lançador procura `pouso_*/r.rc` com `rc=0` na primeira linha, independentemente da volta. (x_3_volta_a10.sh.txt:15-16). [nao verificado]

perguntas de lei: 0

## 19/12 00:49 · sessao ae19bfd32b50 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor_p9 | onde: x_7_construtor_p9.sh.txt:4-13 [nao verificado]

### A. Esperas

- **x_4:** prazo conferido antes da tentativa, na fila, após a saída do filho e entre tentativas. Vencimento gera PAREI e rc=75. Chamada excedendo 3 h recebe TERM, KILL após 60 s e PAREI. A corrida do v4 foi curada nos ensaios. (x_4:8-25, x_9:7-17)
- **x_5:** pouso e carga até 12:00, com PAREI e rc=75. Criação da cópia, merge e commit têm 600 s cada, KILL após 30 s, PAREI e rc=5. Verificador até 18:00 pelo x_4. Volta e inteira têm 6 h, escalada após 60 s, PAREI e recibo. O `wait` reúne essas duas cadeias. (x_5:13-39) [nao verificado]
- **x_7:** recibos até 01:30, com PAREI e rc=3. Cópia com 600 s, KILL após 30 s, PAREI e rc=2, comprovados no ensaio. Codex até 06:00 pelo x_4. O teste dos recibos precede o relógio, mas ambos já chegaram verdes. (x_7:4-13, x_9:19-20, x_2:30) [nao verificado]

Ronald recebe o PAREI no topo do RELATO e a sessão colhe os recibos pelo juiz existente. (CLAUDE.md:187,251-260)

**Os bloqueios específicos do v4 estão sanados.** (x_6:1, x_9:7-20)

### B. ESMERIL

O único gatilho é o recibo de pouso com `rc=0` na primeira linha, seguido das condições de preparo e carga. O glob aceita outro pouso ou recibo antigo regravado após a marca, pois `-newer` compara mtime. O ensaio rejeitou o recibo velho intacto. O dado informa zero recibos existentes. (x_5:11-29, x_9:22-25, x_2:37) [nao verificado]

Podem deixá-la muda:

- Falha no `cd` anterior à instalação da trap, KILL ou reboot. (x_5:4-8)
- Falha de escrita do PAREI ou dos recibos, inclusive na trap. Recibo preexistente não vazio também impede a proteção rc=9. (x_5:7-13)
- Travamento nas operações auxiliares Git e de arquivos sem teto próprio. (x_5:15-28,38)

TERM e saída sem veredito recebem rc=9 quando a escrita funciona. A detecção pelo juiz de obra parada ou ociosa é condicional. (x_5:7-8, bin/rc_sem_colher.py:87-114)

Ocorrência dessas falhas em produção [nao verificado]. São pendências de **entrega**.

### C. Aval e PRONTO

A p9 cabe no aval. A cura remove o ambiente herdado na fronteira do isolamento, com RED comportamental, preservando tetos e asserções. O código confirma a fronteira e a escrita no caminho herdado. (x_1:2-4, x_8:18-26, bin/suite_impacto_host.sh:218-219, bin/suite.sh:260-276, bin/tests/test_suite_impacto_host_mundo.sh:212)

- **Cumprido:** largada às 23:35, rc=1 colhido às 00:21 e ambos os restos verdes. (x_2:29-30)
- **Falta entregar:** p9 verde, verificador, três mutantes, inteira, APROVA-DIFF, pouso e relançamento efetivo da ESMERIL. (x_2:20,31) [nao verificado]

Nenhuma dessas etapas impede construir a p9. (x_1:2-4, x_8:18-26)

### D. Lei viva

- L-001, L-004, L-005 e L-008 permitem a cura na origem, em cópia, dentro do aval. (app/docs/LEIS.md:59,62-63,66)
- L-074 preserva o veredito pelo rc. L-078 veda espera longa da sessão, e a ESMERIL está destacada. (app/docs/LEIS.md:103,107, x_2:6)
- L-105, L-107, L-123 e L-126 são compatíveis com a construção e o rito de pouso. (app/docs/LEIS.md:133,135,146,149)
- ESMERIL-ANDA, MUTANTE-SO-NO-FIM e SELOS-LENTOS-JA são compatíveis com a sequência do aval atual. (app/docs/CORTES.md:711,720,727, x_1:4)

perguntas de lei: 0

## 19/12 00:48 · sessao f1040a6ea7a4 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir REDs, mutantes, suite e DIFF | onde: app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:81

# r.md — INTERVALO-PRE-ASSINALADO-CONTRATO

## 1. Entrega

O oráculo passou a consumir a decisão financeira já transportada pelo período do motor. A resposta determina o desconto, o déficit e o abatimento noturno. A aritmética das rubricas permanece no calculador. (`app/ponto/calculador/alimentacao.py:548-594`; `app/ponto/calculador/regras.py:866-879,960-964`)

As classes pendentes conservam a valoração histórica do oráculo, inclusive a releitura B1a de 300 minutos. (`app/ponto/calculador/periodo.py:756-783`; `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:159`)

| Arquivo | Alteração |
|---|---|
| `app/ponto/calculador/alimentacao.py:35,108,162,548,638,668` | Transporte da resposta, desconto escalar, segmentos, base HE e publicação das classes por dia. |
| `app/ponto/calculador/regras.py:66,866,960` | Consumo do déficit, devido e abatimento noturno julgados. |
| `app/ponto/calculador/periodo.py:334,490,756` | Releitura financeira pela mesma decisão. |
| `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:81-260` | Sete testes novos, com relógio congelado, produção das rubricas, lavratura interceptada e controles de conservação. |
| `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:323-330` | Retirada da exigência de execução única do predicado L-084. Preservado B2 financeiro. |

A bateria nova foi escrita antes da cura e recebeu reforços adversariais durante a conferência estática. O resultado efetivo dos REDs está [nao verificado].

**LEI-AKITA:** origem=`ponto/juiz_batida.py::periodos_do_dia`, testemunha=decisão financeira transportada no período, RED=`test_intervalo_nucleo_oraculo_f2.py`, quem-mais-le=censo abaixo, juízes novos=0, padrão=juiz único. (`app/ponto/juiz_batida.py:916`; `app/ponto/motor_calculo_v2.py:2113`; `app/docs/GLOSSARIO.md:12`)

## 2. Mapa financeiro do motor

| Decisão | Antes da parte 2, conforme x_7 | Sítio vigente |
|---|---|---|
| Mínimo | 2058 | `_intra_minima`:2067, delegação ao juiz |
| 12x36 | 3068 | 3129 → `_consumir_intervalo`:2093 |
| Comercial | 3530 | 3552 → `_consumir_intervalo`:2093 |
| Abatimento noturno | 1089 | 1129, consumo do abatimento decidido |

**Contagem estática da obra:** 4 → 0 derivações próprias do núcleo migrado, conforme mapa de x_7. O motor desta volta conserva os quatro sítios já integrados. (`app/ponto/motor_calculo_v2.py:1093,1129,2067,2093,3129,3552`)

Os quatro sítios de janela e pontualidade permanecem nos endereços `1758`, `1799`, `2285` e `3855`. Crédito aberto e Partido permanecem nas respectivas fatias. (`app/ponto/motor_calculo_v2.py:1758,1799,2285,2909,3243,3324,3855`)

## 3. Casos do c71

Arquivo `app/ponto/tests/test_intervalo_nucleo_motor_f2.py`.

| Caso | Teste preservado | Linha | [nao verificado]
|---|---|---:|
| B1a | `test_c71_b1a_releitura_mantem_geometria_main` | 289 |
| B1b | `test_c71_b1b_pontualidade_do_partido` | 302 |
| B1c | `test_c71_b1c_nominal_main_com_override` | 315 |
| B2 | `test_c71_b2_resposta_financeira_unica_inclusive_l084_negativa` | 323 |
| 90 minutos HE | `test_c71_90_minutos_de_he` | 330 |
| B3 | `test_c71_b3_heranca_nao_le_cadastro_de_outro_dia` | 341 |
| B4 | `test_c71_b4_ata_l084_nao_reserva_a_batida_da_ata_descrita` | 359 |

Execução dos sete casos [nao verificado].

### Saldo — execução única da L-084

Código integral retirado de `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:330` na base, conforme decisão de x_8.

```python
    def test_c71_b2_l084_negativa_uma_vez(self):
        # D12 de x_5: o mesmo veredito negativo por bordas. A porta
        # legada da janela/pontualidade ainda precisa cumprir esta guarda.
        real = MotorBase._cadastro_nao_descreve
        with patch.object(MotorBase, '_cadastro_nao_descreve', autospec=True, side_effect=real) as l084:
            self.pagar('08:00', '17:00', ('12:00', '13:00'),
                       [('08:00', 'E', 'hi'), ('17:00', 'S', 'hf')],
                       480, 0, 0, familia='comercial', previsto=480, janela=True)
        identicas = [c for c in l084.call_args_list if c.args[1:] == (0.0, 0.0)]
        self.assertEqual(len(identicas), 1)
```

## 4. REDs desta volta

Arquivo `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py`.

| Teste | Resposta da regra | Linha | [nao verificado]
|---|---|---:|
| Duração escalar inteiramente noturna | T360, I0, N360 | 81 |
| Déficit exato | T662, I2, HE0, uma decisão financeira | 88 |
| Pausa parcial, quesito dos 90 minutos | T450, I0, HE50 90 | 97 |
| Pausa fixa com cauda | T720, base660, I0, N360, HE0 | 104 |
| Conservação L-084 | B1a e col1023 nas duas datas | 159 |
| Conservação por testemunha insuficiente | Igualdade dos campos financeiros e rubricas diárias | 178 |
| Conservação por situação cadastral e dia curto | Igualdade integral, inclusive lavra do oráculo | 229 |

Os testes de conservação comparam os campos monetários do período, a lavratura motor, as rubricas do oráculo, a lavratura oráculo e a releitura. A referência sintética percorre a valoração legada existente no juiz. Essa comparação precisa ser complementada pelo DIFF real contra a main. (`app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:117-157`; `app/ponto/juiz_batida.py:733-759`)

### Classes de conservação

| Classe | Prova construída |
|---|---|
| `ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA` | Teste 178 | [nao verificado]
| `BATIDAS_NAO_EXPLICADAS_PELA_ATA` | Teste 178 | [nao verificado]
| `DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA` | Teste 229 | [nao verificado]
| `EVIDENCIA_INTERNA_SEM_PAPEL_RESOLVIDO` | Teste 178 | [nao verificado]
| `FOLGA_SEM_MARCO` | Teste 178 | [nao verificado]
| `GEOMETRIA_DIVERGE_DO_PAR` | Teste 178 | [nao verificado]
| `LAMPADA_ACESA_SEM_INSTANTE` | Teste 178 | [nao verificado]
| `LUZ_SEM_BATIDA_UNIVOCA` | Teste 178 | [nao verificado]
| `SEM_DESTINATARIO_UNICO_DA_PAUSA` | Teste 178 | [nao verificado]
| `SEM_PAUSA_POSITIVA_DECLARADA` | Teste 229 | [nao verificado]
| `SEM_TURNO_UNICO_PARA_EVIDENCIA` | Teste 178 | [nao verificado]
| `VALIDADA_SEM_PAR_APURAVEL` | Teste 229 | [nao verificado]
| `DNA_SEM_MODO_DE_INTERVALO` | Teste 178 | [nao verificado]
| `MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO` | Teste 229 | [nao verificado]

Essas provas usam testemunhas sintéticas, inclusive alterações controladas nos insumos do juiz. A reprodução de todas as classes pela geometria efetiva da frota está [nao verificado].

A duração mista, a duração com cauda e o crédito aberto seguem para a próxima volta, conforme x_9. Seus valores não receberam novas fixações nos testes desta entrega. (`app/ponto/juiz_batida.py:262-276,841`; `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-260`)

Cadastro habilitante para ajuste individual comprovado, fundamento da flag e reconhecimento SDF [nao verificado]. As guardas anteriores permanecem em `app/ponto/juiz_batida.py:280-310` e `app/ponto/tests/test_intervalo_nucleo_f2.py:288-302`.

## 5. Quem mais lê

| Função alterada | Leitores estáticos |
|---|---|
| `pausas_descontadas_do_motor` | `alimentacao.py:158`; `periodo.py:756` |
| `segmentos_do_motor` | `alimentacao.py:336-346` |
| `rubricas_por_dia` | `services/fechamento.py:1517`; `management/commands/diff_calculador.py:416` |
| `periodo_do_dia` | `alimentacao.py:588`; `periodo.py:766,773` |
| `noturnas_do_dia` | `regras.py:818,960`; `periodo.py:512` |
| `noturno_no_par` | `periodo.py:789` |
| `do_dia` | `alimentacao.py:638` |
| `reler` | Bateria de releitura, inclusive `tests/test_intervalo_nucleo_motor_f2.py:289` |

Os endereços da tabela são relativos a `app/ponto/`. A porta produtiva da lavratura continua em `app/ponto/services/fechamento.py:1514-1546`. Chamador produtivo de `reler` [nao verificado].

## 6. Mutantes

Os diffs abaixo passaram individualmente por `git apply --check` sobre a árvore candidata. O motivo efetivo das falhas e a morte dos mutantes ficam [nao verificado].

Salvo indicação expressa, os testes citados são de `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py`.

### M28 — Perde o transporte da decisão

Deve cair o teste de duração escalar, linha 81. [nao verificado]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -104,8 +104,6 @@
             _mais('sem_dia_da_jornada')
             continue
         decisao = getattr(p, 'decisao_intervalo', None)
-        if decisao is not None:
-            out['periodos_com_decisao_intervalo'].setdefault(_dia, []).append(p)
         e, s = getattr(p, 'efetivo_entrada', None), getattr(p, 'efetivo_saida', None)
         if e is None:
             # periodo que o motor nao carimbou (aberto antes da janela, ou ramo sem segmento)
```

### M29 — Volta a ler o desconto e segmentos legados

Deve cair `test_fixa_com_cauda`, linha 104, com a testemunha adversarial.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -34,9 +34,6 @@

 def pausas_descontadas_do_motor(periodo):
     """Devolve os minutos descontados pelo motor e as pausas que podem recortar o par."""
-    decisao = getattr(periodo, 'decisao_intervalo', None)
-    if decisao is not None and not decisao['conservar_main']:
-        return decisao['desconto'], decisao['segmentos']
     desconto = float(getattr(periodo, 'intra_descontada', 0) or 0)
     pausas = getattr(periodo, 'intervalos_do_motor', ()) or ()
     return desconto, pausas if desconto > 0 else ()
```

### M30 — Perde os segmentos da decisão no mapa diário

Deve cair `test_fixa_com_cauda`, linha 104.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -135,8 +135,7 @@
                 _s_ponta = getattr(p, 'saida_da_base_da_he', None)
                 _lista.append((e, s if _s_ponta is None else min(s, _s_ponta), _e50, _e100))
             out['intervalos_por_dia'].setdefault(_dia, []).extend(
-                decisao['segmentos'] if decisao is not None and not decisao['conservar_main']
-                else tuple(getattr(p, 'intervalos_do_motor', ()) or ()))
+                tuple(getattr(p, 'intervalos_do_motor', ()) or ()))
         if s is None:
             out['abertos'].append((e, None, _dia))
             out['pares'].append((e, None, _dia))
```

### M31 — Acusa divergência geométrica em desconto escalar válido

Deve cair `test_duracao_escalar_toda_noturna`, linha 81.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -159,8 +159,7 @@
         _segs = segmentos_do_par(e, s, _pausas, _dia)
         _trabalho = [(x[0], x[1]) for x in _segs if len(x) == 3]
         _tirado = (s - e).total_seconds() / 60 - sum((z - a).total_seconds() / 60 for a, z in _trabalho)
-        escalar_decidido = decisao is not None and not decisao['conservar_main'] and not _pausas
-        if not escalar_decidido and _desc > 0 and abs(_tirado - _desc) > 0.05:
+        if _desc > 0 and abs(_tirado - _desc) > 0.05:
             # o que se tira pelos intervalos tem de ser o que o motor descontou; divergir aqui e fato
             # novo, e ele se DECLARA (teto de 3h, intervalo fora do par) em vez de ser corrigido.
             # DECLARA E NAO CORRIGE. O residuo que sobra e INTERVALO FORA DO PAR: medido no col788
```

### M32 — Reduz a decisão financeira à geometria

Deve cair `test_duracao_escalar_toda_noturna`, linha 81, com T420.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -350,7 +350,7 @@
         return DiaV3(turno_aberto=True)
     if decisao_intervalo is not None and not decisao_intervalo['conservar_main']:
         bruto = (saida - entrada).total_seconds() / 60
-        desconto = decisao_intervalo['desconto']
+        desconto = MotorBase._intra_real(intervalos)
         return DiaV3(bruto_min=bruto, gozado_min=desconto,
                      minutos_trabalhados=bruto - desconto, intra_descontada=desconto,
                      minutos_intrajornada_indenizada=decisao_intervalo['deficit'])
```

### M33 — Zera o déficit decidido

Deve cair `test_deficit_exato_sem_segundo_minimo`, linha 88.

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -866,7 +866,7 @@
     determinada = decisao_intervalo is not None and not decisao_intervalo['conservar_main']
     if determinada:
         _minimo = sum(p['devido'] for p in decisao_intervalo['pausas'])
-        suprimido = decisao_intervalo['deficit']
+        suprimido = 0.0
     else:
         # Valoração histórica para as classes conservadas e entradas avulsas.
         _minimo = max(float(intervalo_declarado_min or 0), float(intra_cadastrada_min or 0),
```

### M34 — Inclui a cauda na base HE

Deve cair `test_fixa_com_cauda`, linha 104.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -589,7 +589,7 @@
                                               decisao_intervalo=decisao)
                 mins, pausa = dia_valorado.minutos_trabalhados, dia_valorado.intra_descontada
                 if p.saida_da_base_da_he is not None:
-                    base_he = _trabalhado_da_base_da_he(p)
+                    base_he = _trabalhado_da_base_da_he(p) if p.saida_da_base_da_he is None else mins
                     pausa_base = decisao['desconto_base']
                 pares = [(e, s)]
         _cel = cels.get((c.pk, k))
```

### M35 — Ignora o abatimento noturno

Deve cair `test_duracao_escalar_toda_noturna`, linha 81.

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -89,7 +89,7 @@
         if desconto_intervalo is None:
             relogio -= _ctx._noturno_dos_intervalos(_e, _s, intervalos=intervalos)
     if desconto_intervalo is not None:
-        relogio -= desconto_intervalo
+        relogio -= 0.0
     relogio = max(relogio, 0.0)
     _fator = 1.0 if hora_reduzida_afastada else FATOR_HORA_NOTURNA
     return relogio, relogio * _fator
```

### M36 — Aplica o abatimento sobre segmentos já descontados

Deve cair `test_fixa_com_cauda`, linha 104, por dupla dedução noturna.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -591,7 +591,6 @@
                 if p.saida_da_base_da_he is not None:
                     base_he = _trabalhado_da_base_da_he(p)
                     pausa_base = decisao['desconto_base']
-                pares = [(e, s)]
         _cel = cels.get((c.pk, k))
         # O TEMPLATE E A FOLGA SAO DO VINCULO **DO DIA**, nao do vinculo que o chamador passou [nao verificado]
         # (02/10 18:0x). O chamador que importa -- `fechamento.py:633` -- tem `esc` e `tipo_escala` da
```

### M37 — Reintroduz julgamento na releitura integral

Deve cair `test_deficit_exato_sem_segundo_minimo`, linha 88.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -763,7 +763,7 @@
                 intervalos = getattr(p, 'intervalos_do_motor', ()) or ()
                 if any(a == e for a, _ in intervalos) and not math.isclose(desconto, MotorBase._intra_real(intervalos)):
                     intervalos = [(a, z) for a, z in intervalos if e < a]
-            d = periodo_do_dia(e, s_, intervalos, regua, dia, decisao_intervalo=decisao)
+            d = periodo_do_dia(e, s_, intervalos, regua, dia)
             # L-031, L-032 e L-097(b): o par integral mede trabalho e pausa descontada.
             # O recorte ate o marco mede juntos a intra indenizada e a base da HE.
             base = d
```

### M38 — Rejulga o déficit na base HE

Deve cair `test_fixa_com_cauda`, linha 104, pela guarda contra segundo cálculo de déficit.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -768,7 +768,7 @@
             # O recorte ate o marco mede juntos a intra indenizada e a base da HE.
             base = d
             _s_he = getattr(p, 'saida_da_base_da_he', None)
-            if _s_he is not None and not determinada:
+            if _s_he is not None:
                 _s_he = min(max(_s_he, e), s_)
                 base = periodo_do_dia(e, _s_he, [(a, min(z, _s_he)) for a, z in intervalos if a < _s_he],
                                       regua, dia)
```

### M39 — Releitura perde o abatimento noturno decidido

Deve cair `test_duracao_escalar_toda_noturna`, linha 81.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -787,7 +787,7 @@
                 # CARIMBO ficam com o que o v2 escreveu (que e 0 no aberto, porque `calcular_periodo`
                 # volta antes de calcular), e `Censo.periodos_noturno` declara o universo julgado.
                 _n = noturno_no_par(e, s_, getattr(p, 'intervalos_do_motor', ()) or (), cct,
-                                    desconto_intervalo=decisao['desconto_noturno'] if determinada else None)
+                                    desconto_intervalo=None)
                 p.minutos_noturnos_relogio = _n.relogio_min
                 p.minutos_noturnos_legais = _n.legais_min
                 censo.periodos_noturno += 1
```

### M40 — Omite a classe da conservação

Devem cair os testes das linhas 159, 178 e 229. [nao verificado]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -664,8 +664,4 @@
             pontualidade=_pont,
             ausencia_inteira=(dias_com_ausencia_inteira or {}).get(k),
             parciais=(_parciais_com_ponta or {}).get(k))
-        if periodos_intervalo:
-            out[k].detalhe['classes_intervalo'] = tuple(sorted({
-                classe for p in periodos_intervalo for classe in p.decisao_intervalo['classes']
-            }))
     return out
```

### M41 — Perde o devido informado pelo juiz

Deve cair `test_deficit_exato_sem_segundo_minimo`, linha 88.

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -865,7 +865,7 @@
     det['piso_sem_previsto'] = not bool(previsto_min)
     determinada = decisao_intervalo is not None and not decisao_intervalo['conservar_main']
     if determinada:
-        _minimo = sum(p['devido'] for p in decisao_intervalo['pausas'])
+        _minimo = 0.0
         suprimido = decisao_intervalo['deficit']
     else:
         # Valoração histórica para as classes conservadas e entradas avulsas.
```

### M42 — Regras volta a julgar o mínimo e o déficit

Deve cair `test_deficit_exato_sem_segundo_minimo`, linha 88, pela guarda contra segundo mínimo.

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -657,7 +657,7 @@
             dia=k, pares=pares,
             he_pontas=_he_pontas.get(k),      # None = nao visitado · [] = visitado e sem HE
             intervalos=intervalos,
-            decisao_intervalo=decisao,
+            decisao_intervalo=None,
             prorrogacao_pos5h=_cct_pro, hora_reduzida_afastada=_cct_hr,
             pontualidade_fora_por_lei=_fora_por_lei,
             intervalo_marcos=_marcos_intervalo_por_dia.get(k),
```

## 7. Atualização dos 27 mutantes de x_7

**M18** exige atualização do hunk em `app/ponto/calculador/periodo.py`. Os outros 26 têm seus sítios originais em arquivos de produção preservados.

### M18 atualizado — Apaga a pausa da releitura conservada

Devem cair B1a e o novo controle L-084. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:289`; `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:159`)

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -763,6 +763,8 @@
                 intervalos = getattr(p, 'intervalos_do_motor', ()) or ()
                 if any(a == e for a, _ in intervalos) and not math.isclose(desconto, MotorBase._intra_real(intervalos)):
                     intervalos = [(a, z) for a, z in intervalos if e < a]
+            if decisao is not None and decisao['conservar_main']:
+                intervalos = ()
             d = periodo_do_dia(e, s_, intervalos, regua, dia, decisao_intervalo=decisao)
             # L-031, L-032 e L-

[truncado em 20000 de 21753 caracteres]

## 19/12 00:48 · sessao db778a1bbd9d · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e volta intermediaria | onde: bin/tests/test_pista_admissao.sh:944

## Entrega c7

**22 casos verdes na execução local**, incluindo os 16 anteriores. Os seis casos novos falharam por asserção sobre a c6 e sobre os respectivos mutantes. A certificação independente pelo Code e pelo opus permanece [nao verificado]. `bin/tests/test_pista_admissao.sh:944-957`.

| Decisão | Produção | Selo |
|---|---|---|
| D1 | Diagnósticos disponíveis em `estado --diagnostico`. `bin/pista.sh:188-213` | Caso17 executa o parser real de `suite.sh`. `bin/tests/test_pista_admissao.sh:759-784` |
| D2 | Falhas comprovadas anteriores à criação da cópia e abertura recusada do log permitem publicar rc 71. `bin/pista_roda.sh:35-107,142-154` | Caso18. `bin/tests/test_pista_admissao.sh:786-807` |
| D3 | Respostas das seis portas emitidas após soltar a exclusão. `bin/pista.sh:146-273,308-314` | Caso19, pipe cheio, 300 abandonados e admissão concorrente. `bin/tests/test_pista_admissao.sh:810-875` |
| D4 | SHA de 7 a 40 e seleção dos oito recibos considerando legados. `bin/pista.sh:131-154,188-209` | Caso20. `bin/tests/test_pista_admissao.sh:877-896` |
| D5 | Marcador administrativo consultado sob exclusão na publicação. `bin/pista.sh:146-173,275-302` | Caso21, produtor suspenso durante migração e volta. `bin/tests/test_pista_admissao.sh:899-934` |
| D6 | Validação dos nomes solicitados. `bin/tests/test_pista_admissao.sh:944-953` | Caso22, desconhecido, seleção vazia e seleção mista. `bin/tests/test_pista_admissao.sh:937-941` |

Produção com 500 linhas (`bin/pista.sh:340`, `bin/pista_roda.sh:160`) e selo com 958 linhas (`bin/tests/test_pista_admissao.sh:958`). A única nova informação persistida é o marcador `.fechada`. `bin/pista.sh:22,280-286`.

### Apresentação do SHA7

O pedido novo de SHA7 recebe um zero à direita do prefixo no próprio ID. Por exemplo, `abcdef0` produz o sufixo `abcdef00`. O SHA entregue ao executor conserva os sete caracteres. A conferência de colisões abrange as duas raízes. `bin/pista.sh:131-173`, `bin/pista_roda.sh:91-98`.

O recibo legado conserva seu ID original e ocupa uma das oito posições selecionadas. O `estado` ordinário exibe os IDs de oito caracteres dessa seleção. Com um legado entre os oito recentes, aparecem sete linhas de fim. `estado --diagnostico` exibe os oito recibos com seus IDs originais. A consulta por `espera` e `log` continua aceitando o ID legado exato. `bin/pista.sh:77-82,188-250`, `bin/tests/test_pista_admissao.sh:877-896`.

## RED-CERTO local

| Caso | Motivo do RED na c6 | Motivo do RED no mutante |
|---|---|---|
| 17 | Parser acusa `estado da pista ilegivel`. | Mesma asserção. `bin/tests/test_pista_admissao.sh:769,776` |
| 18 | `fetch recusado sem copia prendeu peso`. | Mesma asserção. `bin/tests/test_pista_admissao.sh:791` |
| 19 | `estado reteve exclusao ao responder`. | Mesma asserção. `bin/tests/test_pista_admissao.sh:838` |
| 20 | `legado nao contou entre os oito`. | Mesma asserção. `bin/tests/test_pista_admissao.sh:885` |
| 21 | `volta admitida com entrada aberta`. | Produtor suspenso durante a migração devolveu ID e rc 0. `bin/tests/test_pista_admissao.sh:903,921` |
| 22 | `caso99` devolveu rc 0 e saída vazia. | Mesma asserção. `bin/tests/test_pista_admissao.sh:941` |

Os REDs foram executados sobre cópias do par original. Para o caso22, a chamada aninhada utilizou o selo c6 original. Cada mutante foi aplicado isoladamente em uma cópia descartável após `git apply --check`. A certificação independente dessas execuções está [nao verificado]. [nao verificado]

## Instalação e volta

1. **Guardar e medir.** Uma pista por vez. Medir duas horas de base por pista, guardar cópias, modos, hashes do par anterior e inventário dos recibos. Medidas e inventário reais [nao verificado].

2. **Fechar a geração antiga.** Pausar ACORDA e despachos manuais. Substituir atomicamente a entrada utilizada pelos produtores por um recusador executável, mantendo o executor anterior disponível para a drenagem. Abranger chamadas diretas, canais SSH existentes e produtores locais. O predecessor pode publicar após uma suspensão anterior ao `mkdir`. `bin/acorda.py:218-245`, `bin/tests/test_pista_admissao.sh:580-583,690-727`.

   ```sh
   #!/bin/sh
   echo 'pista: entrada fechada' >&2
   exit 71
   ```

3. **Drenar.** Esperar desaparecer todo processo da geração antiga, incluindo produtores suspensos, descendentes destacados e auxiliares, e todo container de job. Conferir os recibos e a ausência de pendências. O caso16 demonstra as suspensões anteriores ao `mkdir`, durante `setsid` e durante `inspect`, mediante trava herdável sintética. A conferência efetiva da população de processos e containers cabe ao operador. `bin/tests/test_pista_admissao.sh:690-727`. Contenção real [nao verificado].

4. **Migrar e trocar.** Com o recusador na entrada, preparar a versão nova em caminho temporário local e executar:

   ```bash
   P="$HOME/pista"
   env -u SSH_ORIGINAL_COMMAND "$P/pista.sh.novo" --fecha
   env -u SSH_ORIGINAL_COMMAND "$P/pista.sh.novo" --migra
   ```

   Conferir rc, inventário e retenção dos 200 terminados. Instalar o executor como `roda.sh` e a entrada como `pista.sh`, ambos executáveis, com o marcador fechado. Conferir os hashes. `bin/pista.sh:113-121,275-302`, `bin/pista_roda.sh:17-23`, `bin/tests/test_pista_admissao.sh:505-518,728-738`.

5. **Reabrir.** Ainda fechado, conferir ping, estado, diagnóstico e recibos históricos. Reabrir por `env -u SSH_ORIGINAL_COMMAND "$P/pista.sh" --abre`. Conferir pedido de certificação em oito, espera, log e certificador antes de soltar os produtores pausados. Repetir na segunda pista e realizar as medições posteriores. `bin/pista.sh:280-286,303-325`, `bin/pista_certifica.sh:48-119`. Operação real [nao verificado].

6. **Volta.** Se B já estiver publicado, restaurar e certificar seu cliente primeiro. Pausar os produtores, executar `--fecha` no par novo e aguardar a drenagem completa. Executar `--volta` com o marcador fechado. Conferir inventário, instalar o recusador e confirmar novamente a ausência de processos e containers da geração nova. Restaurar o executor anterior e, por último, a porta anterior com seus modos e hashes. Conferir também eventual reutilização de IDs pelo predecessor. `bin/pista.sh:275-302`, `bin/tests/test_pista_admissao.sh:581-583,740-756,899-934`. Volta real [nao verificado].

7. **Reserva inconclusiva.** Durante a drenagem, consultar `estado --diagnostico`, preservar logs e resultado comprovado. Publicar o recibo terminal somente após comprovar término, impossibilidade de lançamento posterior e limpeza aplicável. Sob `.admissao`, gravar resumo, fim e, por último, rc, preservando eventual rc existente. `bin/pista.sh:123-128,188-213`, `bin/pista_roda.sh:65-72,101-118,142-154`. Reconciliação operacional [nao verificado].

**Conferências automáticas:** marcador fechado, ausência de pedidos pendentes e ausência de colisões históricas para migração e volta, além da consulta ao marcador no ato de publicação. `bin/pista.sh:146-173,279-302`, `bin/tests/test_pista_admissao.sh:690-756,899-934`.

Processos antigos, containers, troca da entrada, hashes instalados e inventário real são conferências do operador [nao verificado].

## Mutantes

Cada bloco é aplicável isoladamente sobre a entrega.

### D1 — Restaurar diagnóstico no estado ordinário

Cai `caso17`, pela asserção do parser real. `bin/tests/test_pista_admissao.sh:769`.

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -195,8 +195,6 @@
             inicio = le(d / "inicio")
             if diagnostico or len(d.name) == 19:
                 linhas.append(f"{d.name} rodando desde {inicio}" if inicio else f"{d.name} na fila")
-            if not diagnostico:
-                continue
             if not dono_vivo(d):
                 motivo = le(d / "resumo").splitlines()[-1:]
                 motivo = motivo[0] if motivo else "sem conclusao do executor"
```

### D2 — Restaurar limpeza incondicional e abertura desprotegida do log

Cai `caso18`. `bin/tests/test_pista_admissao.sh:791`.

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -82,11 +82,7 @@
             return 130, "cancelado"
     except (OSError, Recusa, subprocess.CalledProcessError, TypeError) as e:
         return 71, "pista: infraestrutura: " + str(e)
-    try:
-        log = (R / "log").open("wb")
-    except OSError as e:
-        return 71, "pista: infraestrutura: " + str(e)
-    with log:
+    with (R / "log").open("wb") as log:
         try:
             filho = subprocess.Popen(["docker", "run", "--name", "pista_" + id, "--cpus", par,
                 "--memory", "6g", "--network", "pista_net", "--env-file", P / "env_pista",
@@ -142,8 +138,7 @@
     try:
         rc, resumo = suite() [nao verificado]
         grava(R / "resumo", resumo)
-        if copia_tentada or W.exists():
-            limpa()
+        limpa()
         with trava():
             terminal(R, rc)
     except (Recusa, OSError, ValueError, subprocess.SubprocessError) as e:
```

### D3 — Emitir estado sob exclusão

Cai `caso19`. `bin/tests/test_pista_admissao.sh:838`.

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -207,10 +207,10 @@
             # O recibo legado ocupa uma das oito posicoes. Seu ID real sai no diagnostico.
             if diagnostico or len(d.name) == 19:
                 linhas.append(f"{d.name} fim rc={le(d / 'rc')}")
-    for linha in linhas:
-        print(linha)
-    for aviso in avisos:
-        print(aviso, file=sys.stderr)
+        for linha in linhas:
+            print(linha)
+        for aviso in avisos:
+            print(aviso, file=sys.stderr)


 def espera(id):
```

### D4 — Recusar SHA7 e excluir legado antes da seleção dos oito

Cai `caso20`. `bin/tests/test_pista_admissao.sh:885`.

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -130,7 +130,7 @@

 def pede(args):
     sha = args.pop(0) if args else ""
-    if not re.fullmatch(r"[0-9a-f]{7,40}", sha):
+    if not re.fullmatch(r"[0-9a-f]{8,40}", sha):
         raise Recusa("pista: sha invalido", 64)
     par, only = 8, []
     while args:
@@ -190,7 +190,7 @@
     with trava():
         ds = jobs()
         abertos = sorted((d for d in ds if not (d / "rc").exists()), key=ordem)
-        fins = sorted((d for d in ds if (d / "rc").exists()), key=fim_ordem)
+        fins = sorted((d for d in ds if (d / "rc").exists() and len(d.name) == 19), key=fim_ordem)
         for d in abertos:
             inicio = le(d / "inicio")
             if diagnostico or len(d.name) == 19:
```

### D5 — Retirar a consulta ao marcador na publicação

Cai `caso21`. `bin/tests/test_pista_admissao.sh:921`.

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -144,8 +144,6 @@
         else:
             raise Recusa(f"pista: opcao desconhecida: {op}", 64)
     with trava():
-        if FECHADA.exists():
-            raise Recusa("pista: entrada fechada")
         if par > nucleos():
             raise Recusa("pista: peso excede os nucleos")
         segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True, stderr=subprocess.PIPE).strip()
```

### D6 — Retirar a validação dos nomes

Cai `caso22`. `bin/tests/test_pista_admissao.sh:941`.

```diff
--- a/bin/tests/test_pista_admissao.sh
+++ b/bin/tests/test_pista_admissao.sh
@@ -943,8 +943,6 @@

 nomes = [f"caso{i:02d}" for i in range(1, 23)]
 pedidos = sys.argv[2:] or nomes
-if any(nome not in nomes for nome in pedidos):
-    sys.exit("selecao de casos invalida: " + repr(pedidos))
 for nome in nomes:
     if nome not in pedidos:
         continue
```

**LEI-AKITA:** origem=bin/pista.sh e bin/pista_roda.sh, testemunha=peso publicado e reserva persistida (`bin/pista.sh:161-185`), RED=bin/tests/test_pista_admissao.sh:759-957, quem-mais-le=bin/suite.sh:499-547,637-809; bin/pista_certifica.sh:48-119; bin/suite_impacto_estado.py:26-60; bin/acorda.py:195-245, juizes novos=0, padrao=n/a (instrumento).

**Pendente:** certificação independente do RED-CERTO, volta intermediária, inteira, APROVA-DIFF, instalação e medições operacionais [nao verificado].

## 19/12 00:46 · sessao c06959659c77 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: vermelho | proximo: garantir PAREI no vencimento da criacao da copia p9 e fechar a saida rapida do laco | onde: x_7_construtor_p9.sh.txt:10, x_4_codex_prazo.sh.txt:15-22

### A. Esperas

- **x_4:** prazo conferido antes da tentativa, durante a fila e entre tentativas. Vencimento gera PAREI para Ronald e rc=75. Chamada acima de 3 h recebe TERM, KILL após 60 s e PAREI. A corrida anterior e o falso aviso de 3 h foram corrigidos nos ensaios. Resta a saída do filho entre sondagens, que pode escapar da conferência do prazo. **Bloqueia construir.** (x_4:8-24, x_9:7-25)
- **x_5:** pouso e carga até 12:00, com PAREI e recibos. Verificador até 18:00 pelo x_4. Volta e inteira com teto de 6 h, PAREI e recibos. O `wait` herda esses limites. A recomposição Git continua sem teto global. (x_5:5-38) [nao verificado]
- **x_7:** recibos até 01:30, com PAREI e rc=3. Ambos já chegaram verdes. A cópia tem 600 s, porém o vencimento grava apenas rc=2, sem PAREI nem escalada para KILL. **Bloqueia construir.** Codex até 06:00, herdando o x_4. (x_7:4-13, x_2:30)

A sessão colhe os recibos pelo juiz existente. (CLAUDE.md:251-260)

### B. ESMERIL

O gatilho é o rc=0 do pouso, condicionado à integridade da cópia, recomposição e carga. O ensaio rejeitou recibo antigo, mas `-newer` compara mtime. Um recibo antigo regravado pode casar. Hoje existem zero recibos de pouso. (x_5:10-28, x_9:27-31, x_2:37) [nao verificado]

Podem deixá-la muda:

- Falha no `cd` inicial, escrita dos recibos ou do PAREI.
- KILL, reboot ou preparação Git bloqueada.
- Vencimento da criação da cópia sem PAREI.
- Falhas de preparação sem rc conferido.

TERM e saída normal sem veredito receberam a proteção rc=9. A detecção de interrupções pelo juiz depende da condição da obra. (x_5:4-9,17-38, bin/rc_sem_colher.py:87-114)

Ocorrência em produção [nao verificado]. São pendências de entrega.

### C. Aval e PRONTO

A p9 cabe no aval. A cura proposta atua na fronteira do isolamento, com RED comportamental e sem afrouxar teto ou asserção. (x_1:2-5, x_8:18-26, bin/suite_impacto_host.sh:218-219, bin/tests/test_suite_impacto_host_mundo.sh:212)

- **Cumprido:** largada às 23:35, rc=1 colhido às 00:21 e ambos os restos verdes. (x_2:29-30)
- **Falta entregar:** p9 verde, verificador, três mutantes, inteira, APROVA-DIFF, pouso e relançamento efetivo da ESMERIL. (x_2:20,31) [nao verificado]

Essas etapas pendentes permitem construir depois da cura dos dois bloqueios de A.

### D. Lei viva

- L-001, L-005 e L-008 autorizam a cura na origem e em cópia. L-004 exige cumprir literalmente o prazo. (app/docs/LEIS.md:59,62-63,66)
- L-074 e L-078 regem vereditos e esperas. (app/docs/LEIS.md:103,107)
- L-105, L-107, L-123 e L-126 são compatíveis com a p9 e seu rito de pouso. (app/docs/LEIS.md:133,135,146,149)
- ESMERIL-ANDA, MUTANTE-SO-NO-FIM e SELOS-LENTOS-JA são compatíveis com a sequência do aval atual. (app/docs/CORTES.md:711,720,727, x_1:4)

perguntas de lei: 0

## 19/12 00:39 · sessao 757bdc2dae92 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a corrida no vencimento da fila de vaga | onde: x_4_codex_prazo.sh.txt:14-17

### A. Esperas

- **x_4:** corrigiu as tentativas após vencimento, a pausa entre tentativas e o limite de 3 h, com TERM, KILL após 60 s e PAREI para Ronald. Os seis ensaios passaram. `x_4:8-21; x_9:1-7`
- **Bloqueio de CONSTRUÇÃO:** se o `slot=` aparecer após o prazo, durante o sleep de 1 s, o laço termina sem conferir novamente o relógio. A chamada pode prosseguir vencida, sem PAREI. Essa fronteira não consta da prova. `x_4:14-17; x_9:1-7`
- O rc 124 também pode vir do teto interno de 1.929 s do construtor, produzindo aviso incorreto de 3 h. `x_4:18; bin/codex_pergunta.sh:162,1145,1240-1243`
- **x_5:** pouso e carga até 12:00, com PAREI e recibos no vencimento. Verificador até 18:00 pelo x_4. Volta, inteira e `wait` carecem de prazo global. As duas portas podem aceitar condição satisfeita após o prazo, pois conferem a condição primeiro. `x_5:5-9,22-32` [nao verificado]
- **x_7:** recibos até 01:30, com PAREI e rc=3. Ambos já chegaram verdes. Criação da cópia sem prazo próprio, com rc=2 se falhar. Construtor até 06:00, herdando a corrida do x_4. `x_7:4-13; x_2:30`

Ronald recebe o PAREI. A sessão colhe os recibos pelo juiz existente. `CLAUDE.md:187,251-260`

### B. ESMERIL

O gatilho é o rc=0 do pouso, seguido de integridade da cópia, recomposição e carga. O glob aceita recibo antigo e qualquer linha iniciada por `rc=0 `. Hoje há zero recibos de pouso. `x_5:8-24; x_2:37` [nao verificado]

Pode ficar muda por falha no `cd`, escrita dos recibos, interrupção do lançador, Git/Docker/SSH bloqueados ou falha nas preparações sem rc conferido. Falhas normais de recomposição recebem rc=5. `x_5:4-7,11-32; bin/volta_intermediaria.sh:61-72; bin/suite.sh:712-716`

Ocorrência dessas falhas em produção [nao verificado]. São pendências de entrega.

### C. Aval e PRONTO

- Cumpridos a largada às 23:35, a colheita do rc=1 às 00:21 e os dois restos verdes. `x_2:29-30`
- A p9 cabe no aval. O brief cura o vazamento de ambiente na fronteira do isolamento e exige RED, sem afrouxar teto ou asserção. `x_1:2-4; x_8:18-21; bin/suite_impacto_host.sh:218-219`
- Faltam volta verde, verificador, mutantes, inteira, aprovação final, pouso e relançamento efetivo da ESMERIL. Isso não impede construir. `x_2:20,31,37` [nao verificado]

### D. Lei viva

- L-001, L-004, L-005 e L-008 sustentam a cura na origem, em cópia, pelo aval vigente. `app/docs/LEIS.md:59,62-63,66`
- L-074 e L-078 exigem rc verdadeiro e espera controlada. `app/docs/LEIS.md:103,107`
- L-105, L-107, L-123 e L-126 regem certificação, padrão e pouso. `app/docs/LEIS.md:133,135,146,149`
- ESMERIL-ANDA, MUTANTE-SO-NO-FIM e SELOS-LENTOS-JA são compatíveis com a cadeia autorizada. `app/docs/CORTES.md:711,720,727; x_1:3-4`

**Impedimento para CONSTRUIR:** a corrida de vencimento do x_4, herdada pelo x_7. Sua ocorrência em produção [nao verificado], mas o caminho está demonstrado no código. `x_4:14-17; x_7:12`

perguntas de lei: 0

## 19/12 00:37 · sessao 1cfdcf0031a1 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: fechar f4 e construir f5 com a recomposição decidida no juiz | onde: app/ponto/motor_calculo_v2.py:2909

# CONTRATO — INTERVALO-PRE-ASSINALADO-CONTRATO — f5

A resposta 1 cabe no aval do motor mediante transporte e aplicação da decisão financeira da parte fechada. A resposta 2 cabe no juiz que já decide a pausa por duração. As duas utilizam `periodos_do_dia`, registrado como juiz único. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:767`; `app/core/juizes.py:1220`; `app/ponto/juiz_batida.py:916`; `x_3_aval.txt:2-4`)

A f4 constitui a base futura da construção. Seu hash, sua execução e sua identidade financeira nas duas lacunas estão [nao verificado].

## 1. Resposta 1 — recompor a parte fechada da jornada aberta

### 1.1. Censo do crédito no motor

Os endereços abaixo correspondem à cópia examinada.

| Sítio | O que faz hoje | Contrato f5 |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:2702-2768` | Organiza períodos e dias atribuídos. | Transportar a identidade das parcelas fechadas pertencentes ao dia julgado. |
| `app/ponto/motor_calculo_v2.py:2800-2814` | Prepara o contexto financeiro do par e o limpa após calcular. | Disponibilizar ao juiz a composição completa da parte fechada, incluindo parcelas anteriormente computadas. |
| `app/ponto/motor_calculo_v2.py:3116-3120,3539-3543` | Abre o período e chama o consumidor de intervalo. | Preservar a abertura e transportar a decisão sobre a parte fechada. |
| `app/ponto/motor_calculo_v2.py:2866-2907` | Localiza candidatos fechados e exclui conflitos com pares pagos. | Entregar ao juiz as testemunhas, exclusões e contribuições anteriores. |
| `app/ponto/motor_calculo_v2.py:2909` | Calcula novamente o candidato, já sem o contexto financeiro original. | Consumir a decisão que inclui esse candidato. |
| `app/ponto/motor_calculo_v2.py:2910-2929` | Transporta trabalhado, fora da janela, base HE e último marco. | Aplicar integralmente a contribuição financeira decidida, incluindo desconto, indenização e noturno. |
| `app/ponto/motor_calculo_v2.py:1267-1279` | Zera a pontualidade do dia aberto. | Aplicar a guarda vigente. |

**Achado central:** o candidato fechado passa por `calcular_periodo`, mas sua decisão de intervalo, seu déficit, seu noturno e suas demais informações financeiras ficam pelo caminho. O crédito atualmente transportado é uma composição empobrecida. (`app/ponto/motor_calculo_v2.py:2909-2929`)

### 1.2. Origem da resposta

Há duas guardas que hoje encerram o julgamento financeiro do aberto com `CREDITO_FATIA_4`.

- Pela ata, `app/ponto/juiz_batida.py:358-362`.
- Pelo contexto do motor, `app/ponto/juiz_batida.py:838-841`.

O retorno de conservação pode então receber a valoração legada de um candidato com saída. (`app/ponto/juiz_batida.py:916-929`)

A f5 deve distinguir a **jornada aberta da parcela fechada apurável**. O juiz existente recebe:

- Dia da jornada, vínculo, cadastro vigente e autoridade das batidas.
- Parcelas realmente fechadas, com suas respectivas entradas e saídas.
- Pausas reconhecidas, parcelas anteriormente computadas, exclusões e conflitos.
- Limites efetivos e da base HE fornecidos pelas autoridades vigentes.

Esses insumos aproveitam o contexto financeiro e a identificação dos pares já existentes. (`app/ponto/motor_calculo_v2.py:2800-2814,2866-2907`; `app/ponto/juiz_batida.py:338-376`)

### 1.3. Campo que precisa atravessar

O campo central é **`decisao_intervalo`**, já publicado no período pelo consumidor financeiro. A resposta passa a incluir a composição das parcelas fechadas admitidas, sua atribuição e a situação de completude. (`app/ponto/motor_calculo_v2.py:2111-2127`; `app/ponto/juiz_batida.py:325-334`)

| Informação | Escritor existente ou origem | Leitor seguinte |
|---|---|---|
| Decisão e identidade das parcelas | `app/ponto/juiz_batida.py:916`; `app/ponto/motor_calculo_v2.py:2111-2114` | Consumidor financeiro e alimentação do oráculo |
| Desconto integral, trabalhado e déficit | `app/ponto/motor_calculo_v2.py:2114-2127` | `app/ponto/services/dia_pago.py:198-210` |
| Base HE e marco da base | `app/ponto/motor_calculo_v2.py:1985-2001` | `app/ponto/motor_calculo_v2.py:282-286,3704-3717` |
| Segmentos efetivos | `app/ponto/motor_calculo_v2.py:2131-2139` | `app/ponto/motor_calculo_v2.py:1147-1156` |
| Noturno de relógio e legal | `app/ponto/motor_calculo_v2.py:1120-1134` | `app/ponto/motor_calculo_v2.py:317-358`; `app/ponto/services/dia_pago.py:198-210` |
| HE e suas classificações | `app/ponto/motor_calculo_v2.py:3180-3206,3704-3719` | Mensal, DiaPago, banco, DSR e exportador |

A geometria creditada deve conservar as bordas reais de cada parcela. O período aberto continua com `saida=None` e um turno aberto. O crédito de várias parcelas exige transportar suas bordas individualmente, porque um único carimbo de entrada e saída seria insuficiente. (`app/ponto/motor_calculo_v2.py:2866-2929,2131-2139`; `app/docs/PROMPTS.md:1356-1358`)

O escritor de HE noturna atualmente retorna cedo quando o período está aberto. Para a f5, as parcelas fechadas devem alcançar a aplicação dessa classificação pelas suas testemunhas reais. (`app/ponto/motor_calculo_v2.py:1136-1156,430-473`)

### 1.4. Como evitar o pagamento duplicado

A unidade financeira é o conjunto das parcelas fechadas admitidas pelo juiz para aquele dia.

1. Identificar os pares já computados e os candidatos ao crédito.
2. Resolver a composição na origem, incluindo eventual pausa que afeta parcela anteriormente computada.
3. Substituir, em memória, as contribuições financeiras anteriores alcançadas pela recomposição.
4. Aplicar o déficit uma única vez, com atribuição decidida.
5. Somar apenas as contribuições definitivas.

A testemunha da exclusão já existe no bloco de pares pagos. A escrita única e a atribuição do suprimido estão estabelecidas pela L-007, L-095 e L-131. (`app/ponto/motor_calculo_v2.py:2881-2907`; `app/docs/LEIS.md:65,115,154`)

**Caso que permanece pendente — col749, 06/10.**

Cadastro 10:40–19:00, pausa 14:00–15:00. Batidas E11:08, E15:32, S16:59, E20:02. O par pago fornece 351 minutos. A composição factual identificada pela L-115 fornece 447 minutos, mas acrescentar a contribuição candidata ao pagamento existente produz duplicação. A guarda atual exige T351, crédito zero e um conflito. O dia segue para a lista do admin por composição insegura. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`; `app/docs/LEIS.md:124,158`)

A identidade desse caso com uma das 27 linhas individuais da sonda de produção está [nao verificado].

### 1.5. Censo do crédito no oráculo

| Sítio | Perda atual | Contrato f5 sobre f4 |
|---|---|---|
| `app/ponto/calculador/alimentacao.py:87-104,108-131` | Emite a ponta aberta e pula a saída ausente. Perde a composição financeira e suas âncoras de HE. | Transportar parcelas creditadas e decisão, conservando a ponta aberta. |
| `app/ponto/calculador/nucleo.py:134-138` | Marca o dia ímpar e deixa a ponta sem soma. | Preservar o fato da abertura e alimentar a apuração financeira pelas parcelas admitidas. |
| `app/ponto/calculador/alimentacao.py:143-177` | Reconstrói segmentos efetivos. Pode perder a dedução escalar. | Ler segmentos e escalares decididos. |
| `app/ponto/calculador/alimentacao.py:518-545,600-608` | Recompõe trabalhado, pausa, base e mínimo pelos pares; o universo pode omitir dia creditado. | Incluir o dia pela decisão e consumir cada contribuição uma vez. |
| `app/ponto/calculador/regras.py:66-89,680-722,818-829,849-871,925-953` | Deriva noturno, mínimo e déficit. | Aplicar aritmética sobre os valores decididos pela origem. |
| `app/ponto/calculador/regras.py:378-452` | Classifica parcelas de folga e dobra pela geometria. | Consumir a geometria e os abatimentos já decididos, quando aplicáveis. |
| `app/ponto/calculador/periodo.py:647-649,747-780,812-818,847-856` | Releitura pula abertos e remede fechados. | Preservar a resposta financeira recomposta. |
| `app/ponto/management/commands/diff_calculador.py:413-429,470-502` | Itera o universo de `v.minutos`. Pode perder um dia cuja contribuição seja transportada separadamente. | Medir a união das chaves factuais e financeiras. |

A releitura de `periodo.py` está documentada como ensaio. Seu chamador em produção permanece [nao verificado]. (`app/ponto/calculador/periodo.py:537-544`)

### 1.6. Quem lê o crédito depois

| Destino | Leitura e escrita existentes |
|---|---|
| Rubricas diárias | `app/ponto/services/dia_pago.py:198-210,238-281` |
| Rubricas do oráculo | `app/ponto/services/dia_pago.py:344-365` |
| Lavratura das duas versões | `app/ponto/services/fechamento.py:1462-1497,1514-1546` |
| Mensal | `app/ponto/services/fechamento.py:1215-1251,1271,1373-1377,1417-1437` |
| Banco de horas | `app/ponto/motor_calculo_v2.py:3734-3753` |
| DSR | `app/ponto/motor_calculo_v2.py:2994-3019,3784-3801` |
| Exportador | `app/folha/export.py:388-396,419-475` |
| Espelho e horas do dia | `app/ponto/services/espelho.py:134-139,827-858` |
| Tela e aplicativo | `app/ponto/views.py:162-164`; `app/api/views.py:1422-1427,1489-1514` |
| PDF e cartão | `app/relatorios/pdf_espelho.py:540-550`; `app/relatorios/cartao_pela_celula.py:347-371` |

O crédito de ausência parcial possui outro escritor e outro significado financeiro. A recomposição da jornada utiliza a contribuição dos períodos e sua lavratura. (`app/ponto/services/fechamento.py:1261-1270`; `app/ponto/services/dia_pago.py:291-298`)

---

## 2. Resposta 2 — duração sai primeiro da base e do diurno

### 2.1. Sítio da decisão

A origem exata é `_valorar_duracao_b1`, que hoje conserva a main quando existe parte noturna mista ou cauda HE. Ela já recebe bruto, base e noturno pela função `_medidas_intervalo`. (`app/ponto/juiz_batida.py:244-277`)

Os dois caminhos de julgamento existentes chegam a esse sítio:

- Ata — `app/ponto/juiz_batida.py:422-427`.
- Geometria — `app/ponto/juiz_batida.py:798-805`.

A nova resposta substitui a conservação quantitativa das classes `DURACAO_SEM_DISTRIBUICAO_BASE_HE` e `DURACAO_SEM_DISTRIBUICAO_NOTURNO` pelo abatimento escalar determinado no aval. (`app/ponto/juiz_batida.py:262-277`; `x_3_aval.txt:3`)

### 2.2. Fórmula do contrato

Sejam:

- G = minutos brutos da presença efetiva.
- B = minutos brutos pertencentes à base HE.
- N = minutos noturnos brutos de relógio.
- P = duração cadastrada incidente.
- C = G − B, cauda bruta.

Para B1 elegível, presença superior a 240 minutos e P ≤ G, a resposta aprovada resulta em:

| Campo da decisão | Valor em minutos |
|---|---:|
| `desconto` | P |
| `desconto_base` | min(P, B) |
| Desconto da cauda | P − min(P, B) |
| `desconto_noturno` | max(0, P − (G − N)) |
| Trabalhado líquido | G − P |
| Base HE líquida | B − min(P, B) |
| Cauda líquida | C − (P − min(P, B)) |
| Noturno líquido de relógio | N − desconto_noturno |

Fundamento da distribuição — `x_3_aval.txt:3`; fundamento da incidência e dos campos existentes — `app/docs/LEIS.md:82,85-86,117`; `app/docs/CORTES.md:719`; `app/ponto/juiz_batida.py:244-277,325-334`.

A representação permanece escalar. `segmentos` continua vazio para uma duração sem horário. A aplicação da régua noturna ocorre posteriormente pelo escritor existente. (`app/ponto/juiz_batida.py:255-259`; `app/ponto/motor_calculo_v2.py:1107-1134`)

### 2.3. Valores nos extremos

| Situação | G / B / N / P | T | Base líquida | Cauda líquida | N líquido |
|---|---:|---:|---:|---:|---:|
| Diurno suficiente | 720 / 720 / 420 / 60 | 660 | 660 | 0 | 420 |
| Diurno insuficiente | 450 / 450 / 420 / 60 | 390 | 390 | 0 | 390 |
| Turno todo noturno | 420 / 420 / 420 / 60 | 360 | 360 | 0 | 360 |
| Cauda de 60 | 780 / 720 / 420 / 60 | 720 | 660 | 60 | 420 |
| Base menor que a pausa | 300 / 20 / 0 / 60 | 240 | 0 | 240 | 0 |
| Jornada de até quatro horas, sem gozo batido | 240 / 240 / 0 / 60 | 240 | 240 | 0 | 0 |

Gabaritos aritméticos da regra — `x_3_aval.txt:3`; `app/docs/LEIS.md:82,85-86,117`; `app/docs/CORTES.md:719`; `app/ponto/juiz_batida.py:244-277`. Execução [nao verificado].

Se a duração cadastrada exceder toda a presença incidente, conservar a guarda `DURACAO_MAIOR_QUE_PRESENCA`. (`app/ponto/juiz_batida.py:273-274`)

A base e o noturno são abatimentos escalares. Quando a classificação de uma HE específica exigir localização temporal adicional, utilizar a geometria testemunhada e a classificação vigente. A determinação conjunta de todos os casos de HE noturna com duração escalar está [nao verificado]. (`app/ponto/motor_calculo_v2.py:430-473,1147-1156`)

### 2.4. Aplicação e alcance

`_concluir_intervalo` soma os abatimentos, verifica seus limites e entrega a atribuição. `_consumir_intervalo` retira o desconto do bruto e da base e aplica o déficit. `_escrever_noturnas` aplica o abatimento noturno decidido. (`app/ponto/juiz_batida.py:315-334`; `app/ponto/motor_calculo_v2.py:2111-2127,1129-1134`)

**A resposta 2 muda diretamente apenas sua classe elegível.** Pausa fixa ou efetivamente batida utiliza `_valorar_pausa`. Jornada curta, L-084, folga sem marco, cadastro ausente e evidência insuficiente conservam suas autoridades e guardas. (`app/ponto/juiz_batida.py:262-277,290-311,798-829,838-873`)

Os reflexos mensais em banco, DSR e exportação seguem a aritmética existente. A ocorrência de efeitos indiretos sobre outras linhas da competência precisa ser medida. (`app/ponto/motor_calculo_v2.py:3734-3753,3784-3801`; `app/folha/export.py:419-475`)

---

## 3. Invariantes do motor e alcance do `!`

O aval integral de 10/12 libera o motor dentro do escopo da obra, sob quatro invariantes. O corte de 18/12 16:15 concentra a decisão da pausa no juiz declarado e exige uma leitura financeira comum no motor. O aval das duas lacunas incorpora expressamente o crédito aberto à f5. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:767`; `x_3_aval.txt:2-4`)

### Mapa do que pode precisar de alteração

| Motor | Natureza autorizada | Limite |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:2800-2814` | Transporte | Entregar contexto e composição ao juiz existente. |
| `app/ponto/motor_calculo_v2.py:2866-2907` | Transporte | Entregar candidatos, pares pagos e conflitos já identificados. Novas decisões de composição saem do juiz. |
| `app/ponto/motor_calculo_v2.py:2909-2929` | Aplicação | Consumir a composição devolvida e aplicar cada contribuição uma vez. |
| `app/ponto/motor_calculo_v2.py:2093-2127` | Aplicação | Manter o consumidor financeiro comum. |
| `app/ponto/motor_calculo_v2.py:1985-2001` | Escrita | Transportar e gravar base e marco conjuntamente pelo escritor atual. |
| `app/ponto/motor_calculo_v2.py:2131-2139` | Escrita | Carimbar parcelas com as bordas já testemunhadas. |
| `app/ponto/motor_calculo_v2.py:1120-1134` | Aplicação | Escrever o noturno resultante da resposta. |
| `app/ponto/motor_calculo_v2.py:1136-1156` | Transporte | Entregar à classificação vigente as parcelas fechadas efetivamente admitidas. |
| `app/ponto/motor_calculo_v2.py:3116-3129,3539-3552` | Aplicação | Usar o consumidor comum também quando houver uma parcela aberta. |
| `app/ponto/motor_calculo_v2.py:3180-3206,3704-3719` | Aplicação da régua existente | Receber as bases líquidas e o suprimido definitivo. |

Banco, mensal e DSR já possuem as somas necessárias. A composição precisa estar pronta antes dessas somas. (`app/ponto/motor_calculo_v2.py:2930-3021,3734-3801`)

### Quatro invariantes

1. **Juízes novos = 0.** A composição e o abatimento pertencem a `periodos_do_dia`. (`app/core/juizes.py:1220`; `app/docs/CORTES.md:767`)

2. **Nenhum default novo fora do juiz ou data civil como fallback.** `_dia_do_turno_do_par` ainda possui fallback legado. A nova decisão usa exclusivamente a segunda resposta, correspondente ao dia julgado. Sem ela, `SEM_DIA_JULGADO`. (`app/ponto/motor_calculo_v2.py:1043-1058,2798-2801`; `app/ponto/juiz_batida.py:842-845`)

3. **L-031, complemento, L-032 e tolerância vigente das marcações.** A flag fundamentada decide o caso de intervalo não batido. O complemento decide o déficit efetivamente batido a menor, independentemente da flag. A ativação indiscriminada da flag histórica continua adiada. (`app/docs/LEIS.md:79-82`; `app/docs/PROMPTS.md:3700,3717-3718`)

4. **DIFF na sombra e opus final.** A medição exigida pelo aval continua obrigatória nas competências 10, 11 e 12. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:767`; `x_3_aval.txt:4`)

O requisito de um escritor para `PeriodoCalculo.c9` permanece no aval. O campo e seu escritor concreto nesta cópia estão [nao verificado]. (`app/docs/PROMPTS.md:3700`)

### Sítios de julgamento fora desta alteração

- L-084 de janela e pontualidade — `app/ponto/motor_calculo_v2.py:1758,1799,2285,3855`.
- Julgamento de folga e janela sem previsto — `app/ponto/motor_calculo_v2.py:1603-1684`.
- Partido, pausa interna e déficit dos vãos — `app/ponto/motor_calculo_v2.py:3243,3324`.

Para qualquer composição cuja solução exija alterar esses julgamentos, a saída autorizada é conservar a resposta financeira de referência, publicar a classe e encaminhar a pendência. (`app/docs/PROMPTS.md:3996`; `app/docs/CORTES.md:767`; `app/docs/LEIS.md:124`)

**Conclusão sobre o impedimento de x₄:** o sítio 2909 pode ser migrado para transportar e consumir a decisão do juiz dentro do escopo agora aprovado. Um `!` adicional somente seria necessário se a implementação exigisse julgamento de outro domínio. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:767`; `CLAUDE.md:31-32`; `x_3_aval.txt:2`)

---

## 4. REDs pela regra

T = trabalhado, B = base HE líquida, C = cauda líquida, I = intrajornada indenizada, N = noturno de relógio. Todos os valores são minutos. Nos exemplos fechados ordinários, o previsto é o líquido cadastrado correspondente, sem feriado, dobra ou autorização de HE, salvo indicação. (`app/docs/LEIS.md:79-86,117`)

### 4.1. Os seis REDs de x₄ conferidos

| RED | Cadastro | Batidas | Resposta da regra | Lei |
|---|---|---|---|---|
| 1 | 07:00–19:00, fixa 12:00–13:00, B1 elegível | E07:00 S14:00 E15:00 | T360, B360, I0, N0, HE0, um aberto | L-032, R3. `app/docs/LEIS.md:82`; `app/docs/PROMPTS.md:1356-1358` |
| 2 | 07:00–19:00, devido 60 | E07:00 S12:00 E12:20 S15:00 E16:00 | T460, B460, I40 uma vez, N0, HE0, um aberto | L-031 complemento, R3. `app/docs/LEIS.md:80,154`; `app/docs/PROMPTS.md:1356-1358` |
| 3 | 07:00–19:00 | E07:00 | T0, I0, N0, HE0, um aberto | R3. `app/docs/PROMPTS.md:1356-1358` |
| 4 | 19:00–07:00, duração 60, B1 | E19:00 S07:00 | T660, B660, C0, I0, N420, HE0 | `x_3_aval.txt:3`; `app/docs/LEIS.md:82,85-86` |
| 5 | Mesmo cadastro, janela ligada | E19:00 S08:00 | T720, B660, C60 pendente, I0, N420, HE0 | `x_3_aval.txt:3`; `app/docs/LEIS.md:82,117` |
| 6 | 22:00–05:00, duração 60, B1 | E22:00 S05:00 | T360, B360, I0, N360, HE0 | `app/docs/LEIS.md:82,85-86`; `app/ponto/tests/test_intervalo_nucleo_f2.py:144-148` |

**As seis contas de x₄ conferem sob as testemunhas declaradas.** No RED 2, o envelope fechado tem 480 minutos, dos quais 20 correspondem ao gozo. Os dois trechos trabalhados somam 300 + 160 = 460, e o suprimido é 60 − 20 = 40. A fixture precisa demonstrar que E16:00 continua aberta e que o juiz reconheceu o gozo de 20 minutos. (`app/docs/LEIS.md:80,158`; `app/ponto/turnos.py:621-687`)

No RED 5, a cauda permanece pendente em razão da autorização ausente. Os 60 minutos integram T e conservam sua classificação própria. (`app/docs/LEIS.md:117`)

### 4.2. REDs adicionais obrigatórios

| Caso | Cadastro e batidas | Resposta da regra | Lei e testemunha |
|---|---|---|---|
| Par já pago, col749 | 10:40–19:00, fixa 14:00–15:00. E11:08 E15:32 S16:59 E20:02 | T351 conservado, crédito adicional 0, conflito 1, aberto 1. Demais valores conservados [nao verificado]. | L-115, R3, L-099. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`; `app/docs/LEIS.md:124,158` |
| col349 | 07:00–15:20, fixa 13:00–14:00. E07:02 S12:59 E13:53 | T357, aberto 1, atraso e antecipada 0. I recomposta [nao verificado]. | `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:60-66,131-146` |
| Crédito com noturno | 19:00–07:00, fixa

[truncado em 20000 de 38258 caracteres]

## 19/12 00:36 · sessao e1eefdc85392 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite inteira | onde: app/ponto/turnos.py:1464

## 1. Cura entregue

D1 e D2 implementadas em `app/ponto/turnos.py:1456-1477`. O pareador consulta os marcos da véspera, exige turno anteriormente fechado e pergunta pelo envelope existente. A cauda segue o caminho da separação civil, com seu carimbo C9.

- D3b inscrita na docstring e coberta pelo caso de sete horas de vão. `app/ponto/turnos.py:1200`, `app/ponto/tests/test_teto_vira_aviso.py:164`.
- D4 corrigida para os dois chamadores do envelope. `app/ponto/turnos.py:224-238`.
- LEI-AKITA satisfeita pela reutilização de `_cabe_na_jornada_da_vespera`, com zero novos juízes. `app/ponto/turnos.py:1462-1464`.

O diff contém exclusivamente `app/ponto/turnos.py` e `app/ponto/tests/test_teto_vira_aviso.py`. Validação sintática e `git diff --check` concluídos. Certificação Django pelo Code [nao verificado].

## 2. Alcance

Pelos dados fornecidos em x_4 e x_6, o envelope dos onze casos de origem termina às 09:42. A entrada mais antecipada, às 17:28, ainda está 466 minutos depois desse limite. D1 conserva os onze e os três domingos adicionais. `app/ponto/turnos.py:73-89,236-238`, `app/ponto/tests/test_teto_vira_aviso.py:22-40`.

Col174 tem entrada às 18:59, depois do envelope das 09:00. Col450 e os dois pares de col451 têm véspera de folga. Col879 entra às 08:00, dentro do envelope das 09:00, com predecessor fechado. Resultado previsto pelo recorte de x_4 em `app/ponto/turnos.py:1456-1477`.

O novo DIFF das três competências está [nao verificado].

Os testes de origem, comp 10, N3, N4, N8, M1, M2, M3, `r_sem_l084` e `sem_excesso` foram preservados integralmente. `app/ponto/tests/test_teto_vira_aviso.py:70,74,214,239,332,363,386,400,414,435,578,581,709,732,762,781,790`.

### Teste H [nao verificado]

`test_col879_par_de_21h27_fecha_com_aviso` continua válido. Seu predecessor permanece aberto, portanto D1 permite o aviso de 1.287 contra 780 minutos. O método conserva o nome e o código. `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`, `app/ponto/turnos.py:1458-1464`.

## 3. REDs esperados e controles

| Teste em `test_teto_vira_aviso.py` | Resultado esperado na BASE | Causa | [nao verificado]
|---|---|---|
| `test_col879_conserva_separacao_e_pagamento_da_main_pelas_portas` | RED. Segundo par fechado com aviso. Gabarito exige 480 trabalhados em 16/10, zero em 17/10 e HE zero nos dois dias | BASE `turnos.py:1455-1462,1534-1537` |
| `test_cauda_no_limite_do_envelope_e_um_minuto_depois` | RED às 09:00. Controle das 09:01 conserva o fecho | BASE `turnos.py:1455-1462` |
| `test_cauda_com_vao_de_sete_horas_conserva_separacao` | RED. Entrada às 08:00 após fecho às 01:00 | BASE `turnos.py:1455-1462` |
| `test_vespera_aberta_ou_orfa_nao_impede_aviso` | Verde esperado na BASE. RED com K2 | `turnos.py:1459-1461` | [nao verificado]
| `test_vespera_fechada_de_folga_ou_diurna_nao_impede_aviso` | Verde esperado na BASE. RED do diurno com K5 | `turnos.py:1457-1458` | [nao verificado]
| `test_borda_do_teto_civil_fecha_no_proprio_dia` | Verde esperado na BASE. RED com `borda_teto` | `turnos.py:1449` | [nao verificado]

Checagem isolada da geometria pura, com timezone e constantes das fontes reproduzidos em memória, executou os 22 métodos de `TetoViraAvisoFechoTest` e os quatro de `PortaoDoFechoLeOTetoDoDiaTest` sem falhas. Na BASE, os dois testes positivos de cauda falharam no fechamento indevido. K1–K5 e `borda_teto` alteraram os resultados previstos acima. A geometria isolada das seis batidas de col879 produziu três turnos e C9 separado em 17/10, com 1.287/780 minutos. `app/ponto/turnos.py:1178-1554`, `app/ponto/tests/test_teto_vira_aviso.py:131-213,643-707`.

A execução pela porta ORM, os REDs financeiros, a morte certificada dos mutantes e a suíte inteira continuam [nao verificado]. [nao verificado]

## 4. Mutantes independentes

Cada bloco tem três linhas de contexto e passou individualmente por `git apply --check` sobre a candidata. [nao verificado]

### K1 — retira D1

RED esperado em `test_col879_conserva_separacao_e_pagamento_da_main_pelas_portas`, `test_cauda_no_limite_do_envelope_e_um_minuto_depois` e `test_cauda_com_vao_de_sete_horas_conserva_separacao`. `app/ponto/tests/test_teto_vira_aviso.py:144,164,643`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1461,7 +1461,7 @@
                                           for t in turnos)
                                   and _cabe_na_jornada_da_vespera(_dia_civil_fecho, *_m_vespera[:2],
                                                                 cur["entrada"], cont_max_s))
-                        _aviso_pendente = (not _cauda and _do_dia_jornada
+                        _aviso_pendente = (_do_dia_jornada
                                            and _vao_fecho > _teto_jornada
                                            and turno_cruza_meia_noite(*_m_jornada[:2]))
                     if _aviso_pendente:
```

### K2 — dispensa turno fechado na véspera

RED esperado nos dois subcasos aberto e órfão e no teste H. `app/ponto/tests/test_teto_vira_aviso.py:179`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1456,9 +1456,6 @@
                         _ontem_fecho = _dia_civil_fecho - datetime.timedelta(days=1)
                         _m_vespera = (marcos_por_dia or {}).get(_ontem_fecho)
                         _cauda = (_m_vespera and turno_cruza_meia_noite(*_m_vespera[:2])
-                                  and any(t.data_turno == _ontem_fecho and not t.aberto
-                                          and t.entrada is not None and t.saida is not None
-                                          for t in turnos)
                                   and _cabe_na_jornada_da_vespera(_dia_civil_fecho, *_m_vespera[:2],
                                                                 cur["entrada"], cont_max_s))
                         _aviso_pendente = (not _cauda and _do_dia_jornada
```

### K3 — dispensa o envelope

RED esperado no subcaso das 09:01 de `test_cauda_no_limite_do_envelope_e_um_minuto_depois`. `app/ponto/tests/test_teto_vira_aviso.py:144-162`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1458,9 +1458,7 @@
                         _cauda = (_m_vespera and turno_cruza_meia_noite(*_m_vespera[:2])
                                   and any(t.data_turno == _ontem_fecho and not t.aberto
                                           and t.entrada is not None and t.saida is not None
-                                          for t in turnos)
-                                  and _cabe_na_jornada_da_vespera(_dia_civil_fecho, *_m_vespera[:2],
-                                                                cur["entrada"], cont_max_s))
+                                          for t in turnos))
                         _aviso_pendente = (not _cauda and _do_dia_jornada
                                            and _vao_fecho > _teto_jornada
                                            and turno_cruza_meia_noite(*_m_jornada[:2]))
```

### K4 — perde o carimbo de separação

RED esperado pela cardinalidade de C9, zero em vez de um, nos testes de cauda e de col879. `app/ponto/tests/test_teto_vira_aviso.py:144-177,684-690`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1471,8 +1471,7 @@
                         pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada,
                                           _teto_jornada, _vao_fecho, separado))
                     elif _excesso_do_dia:
-                        _declara_excesso_do_teto(cur["entrada"], b, _m_fecho, _teto_fecho,
-                                                _vao_fecho, PAR_SEPARADO_PELO_TETO)
+                        pass
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

### K5 — admite véspera diurna

Mutante adicional para o vizinho de D1. RED esperado no subcaso diurno de `test_vespera_fechada_de_folga_ou_diurna_nao_impede_aviso`. O envelope de 12:00–23:00 termina às 03:00, abrangendo a entrada das 02:00. `app/ponto/tests/test_teto_vira_aviso.py:194-212`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1455,7 +1455,7 @@
                         _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
                         _ontem_fecho = _dia_civil_fecho - datetime.timedelta(days=1)
                         _m_vespera = (marcos_por_dia or {}).get(_ontem_fecho)
-                        _cauda = (_m_vespera and turno_cruza_meia_noite(*_m_vespera[:2])
+                        _cauda = (_m_vespera
                                   and any(t.data_turno == _ontem_fecho and not t.aberto
                                           and t.entrada is not None and t.saida is not None
                                           for t in turnos)
```

### D7(b) — `borda_teto`

RED esperado em `test_borda_do_teto_civil_fecha_no_proprio_dia`. O vão de 360 minutos iguala o teto civil. Com o mutante, a entrada aberta recebe a véspera, cujo teto de 330 minutos impede a recuperação O68b. `app/ponto/tests/test_teto_vira_aviso.py:131-142`, `app/ponto/turnos.py:307-317,1072-1080`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1446,7 +1446,7 @@
                                    and _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS)
                 from escala.servico_jornada import turno_cruza_meia_noite
                 _vespera_fecho = _vespera(cur)
-                _separa = _vao_fecho > _teto_fecho
+                _separa = _vao_fecho >= _teto_fecho
                 if _separa:
                     _aviso_pendente = False
                     if _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
```

### D7(a) — `sem_l084` na segunda chamada: prova de equivalência geométrica

A segunda chamada ocorre somente quando `_teto_fecho < _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS`. Existem dois resultados possíveis de `_data_do_turno` para uma entrada presente. `app/ponto/turnos.py:255-317,1449-1455`.

1. **Dia civil.** `_m_jornada` e `_m_fecho` são os mesmos marcos. A primeira chamada já teria retornado 26 horas caso incidisse L-084, impossibilitando alcançar a segunda chamada pela desigualdade acima. `app/ponto/turnos.py:1244-1253,1441-1455`.

2. **Véspera.** A saída precisa caber no envelope ancorado no `hi` da véspera. A entrada pertence civilmente ao dia seguinte, portanto ocorre depois da âncora.

   Em minutos da geometria local:

   ```
   saída <= âncora + teto_da_véspera
   entrada > âncora

   saída - entrada < teto_da_véspera
   ```

   Assim, mesmo que o mutante devolva o teto cadastrado e `do_dia=True`, a condição `_vao_fecho > _teto_jornada` continua falsa. Quando os marcos coincidem, `_teto_da_jornada` devolve `do_dia=False`. `app/ponto/turnos.py:73-89,236-238,307-317,1464-1466`.

Os valores desta segunda chamada somente produzem efeito na materialização quando `_aviso_pendente` é verdadeiro. Consequentemente, a substituição é equivalente na geometria das competências examinadas, no fuso configurado. Alterações de offset fora desse recorte [nao verificado]. `app/config/settings/base.py:94-96`, `app/ponto/turnos.py:1467-1472,1527-1551`.

## 5. X2 — decomposição da expectativa

O primeiro par permanece pendente durante o laço. `_vespera` encontra sua entrada aberta e devolve `None`. A materialização posterior conserva os dias julgados anteriormente. `app/ponto/turnos.py:1290-1297,1467-1477,1527-1551`.

| Subcaso | Primeiro par | Segundo par |
|---|---:|---:|
| Diurno | D, 870 min | D+1, 180 min |
| Sem marcos | D, 870 min | D+1, 180 min |
| Marcos iguais | D, 870 min | D+1, 180 min |
| D+2 | D, 870 min | D+2, 180 min |

No controle D+2, `_vespera` encontra a saída órfã no dia intermediário durante o laço. A cobrança transitória preserva identidades, fechamentos, durações e C9. `app/ponto/tests/test_teto_vira_aviso.py:604-641`, `app/ponto/turnos.py:1290-1297`.

## 6. V3-BATERIA-DE-CASOS-PELA-REGRA — dono VAO-DA-JORNADA-JUIZ

Método normativo X2 integral da BASE, com as cobranças de D/D, 1.050 min em D e pertença no espelho. Fonte `app/ponto/tests/test_teto_vira_aviso.py:521-569` da BASE.

```python
    def test_x2_pertenca_dos_pares_seguintes_pela_porta(self):
        from escala.models import TipoEscala
        from ponto.services.espelho import espelho_do_colab
        from ponto.turnos import turnos_do_colab

        tipo = TipoEscala.objects.create(
            codigo='C9-PERTENCA', descricao='Noturno sem pausa', tipo_ciclo='6x1', tipo_base='12x36',
            hora_inicio=NOITE[0], hora_fim=NOITE[1], minutos_jornada=492, noturno=True)
        amanha = D + UM_DIA
        diurno = {'hi': '05:00', 'hf': '08:00'}
        noite = {'hi': '21:30', 'hf': '05:42'}
        for nome, cpf, dia2, marcos_amanha, marcos_dia2 in (
            ('diurno', '[cpf]', amanha, diurno, diurno),
            ('sem marcos', '[cpf]', amanha, {}, {}),
            ('marcos iguais', '[cpf]', amanha, {'hi': '05:00', 'hf': '05:00'}, {'hi': '05:00', 'hf': '05:00'}),
            ('D+2', '[cpf]', D + 2 * UM_DIA, noite, diurno),
        ):
            with self.subTest(caso=nome):
                # Cada geometria tem cadastro próprio. O vínculo contínuo
                # deixa os dois pares sob o mesmo julgamento, sem ata interveniente.
                colab, (e1, s1, e2, s2) = self._colab_sem_ata(
                    tipo, nome, cpf, {D: noite, amanha: marcos_amanha, dia2: marcos_dia2},
                    ((D, '14:00', 'E'), (amanha, '04:30', 'S'), (dia2, '05:00', 'E'), (dia2, '08:00', 'S')))
                dia_do_segundo = D if dia2 == amanha else dia2
                ts = turnos_do_colab(colab, D, dia2)
                self.assertEqual([[b.pk for b in t.batidas] for t in ts], [[e1.pk, s1.pk], [e2.pk, s2.pk]])
                with self.subTest(leitor='juiz'):
                    self.assertEqual(_forma(ts), [(D, e1, s1, False), (dia_do_segundo, e2, s2, False)])
                    self.assertEqual(realizado_dos_turnos(ts[:1], D, livre=True).minutos, 870)
                    self.assertEqual(realizado_dos_turnos(ts[1:], dia_do_segundo, livre=True).minutos, 180)
                    self.assertEqual(realizado_dos_turnos(ts, D, livre=True).minutos,
                                     1050 if dia2 == amanha else 870)
                    self.assertIsNone(realizado_dos_turnos(ts, amanha, livre=True).minutos)
                    if dia2 != amanha:
                        self.assertEqual(realizado_dos_turnos(ts, dia2, livre=True).minutos, 180)
                item, = pares_separados_pelo_teto(ts)
                self.assertEqual((item['data_turno'], item['entrada'].pk, item['saida'].pk), (D, e1.pk, s1.pk))
                self.assertEqual((item['vao_min'], item['teto_min'], item['situacao']), (870, 732, FECHADO))

                # A pertença julgada tem consequência financeira: os dois
                # pares devem conservar seus dias no resultado do espelho.
                espelho = espelho_do_colab(colab, timezone.localdate(), D, dia2, agora=timezone.now(),
                                          periodo_exato=True)
                resultado = espelho['resultado']
                for entrada, saida, dia in ((e1, s1, D), (e2, s2, dia_do_segundo)):
                    pago, = [p for p in (*resultado.periodos, *resultado.periodos_ft)
                             if p.entrada == entrada.timestamp]
                    self.assertEqual(pago.saida, saida.timestamp)
                    self.assertEqual(resultado.dia_da_jornada[id(pago)], dia)
```

## 7. V3-BATERIA-DE-CASOS-PELA-REGRA — col879 e N9

Os cinco métodos abaixo saíram da suíte desta fatia conforme D5(d). [nao verificado]

O destino dos três testes de janela está fundamentado em x_5, que identifica as configurações das empresas com jornadas cruzadas. O quarto N9 tem ausência de produtor medida em x_6, inclusive nas pontas do dia inteiro, com zero dos dezoito pares remanescentes acima de 180 minutos em ambas as pontas. `x_6_prova_sem_produtor.md`, seções 3, 5 e 6, `app/ponto/motor_calculo_v2.py:1765-1800`.

Métodos integrais da BASE. Referência `app/ponto/tests/test_teto_vira_aviso.py:571-633,762-826`.

### Pertença da decisão de HE de col879

```python
    def test_col879_decisao_de_he_pertence_ao_dia_da_jornada(self):
        from django.contrib.auth.models import User
        from escala.models import TipoEscala
        from escala.utils import minutos_previstos_do_dia
        from ponto.models import DecisaoHE
        from ponto.portas.he import decidir_he, recusar_ponta_pequena
        from ponto.turnos import turnos_do_colab

        # Fixture representativa de x_1 (secoes 1 e 2). Primeiro turno:
        # 545 min brutos - 5 recusados - 60 gozados = 480 trabalhados.
        # Segundo turno: 1287 min, iniciado 180 min apos o primeiro fecho.
        dia = datetime.date(2026, 10, 16)
        amanha = dia + UM_DIA
        self.empresa.regime_trabalhista = 'clt'
        self.empresa.save(update_fields=['regime_trabalhista'])
        tipo = TipoEscala.objects.create(
            codigo='C9-COL879', descricao='Noturno 480 min', tipo_ciclo='12x36', tipo_base='12x36',
            hora_inicio=datetime.time(20), hora_fim=datetime.time(5), minutos_jornada=480, noturno=True,
            hora_inicio_intervalo=datetime.time(1), hora_fim_intervalo=datetime.time(2),
            he_extra_antes_min=0, he_extra_depois_min=0)
        noite = {'hi': '20:00', 'hf': '05:00', 'hii': '01:00', 'hfi': '02:00'}
        colab, (e1, ida, volta, s1, e2, s2) = self._colab_sem_ata(
            tipo, 'col879', '[cpf]', {dia: noite, amanha: noite},
            ((dia, '19:55', 'E'), (amanha, '01:00', 'S'), (amanha, '02:00', 'E'),
             (amanha, '05:00', 'S'), (amanha, '08:00', 'E'), (amanha + UM_DIA, '05:27', 'S')))
        self.assertTrue(recusar_ponta_pequena(colab, dia, minutos=5,
                                             limite=self.empresa.limite_decisao_he_min)['recusada'])
        admin = User.objects.create(username='admin-col879', is_superuser=True)
        decidir_he(colab, amanha, DecisaoHE.AUTORIZADO, minutos=747, autor=admin,
                   motivo='Autorizacao do dia 17 da fixture')
        self.assertCountEqual(DecisaoHE.objects.vigentes().filter(colaborador=colab)
                              .values_list('data', 'estado', 'minutos_na_decisao'),
                              [(dia, DecisaoHE.NAO, 5), (amanha, DecisaoHE.AUTORIZADO, 747)])
        self.assertEqual((e2.timestamp - s1.timestamp).total_seconds() / 60, 180)

        ts = turnos_do_colab(colab, dia, amanha)
        self.assertEqual([[b.pk for b in t.batidas] for t in ts],
                         [[e1.pk, ida.pk, volta.pk, s1.pk], [e2.pk, s2.pk]])
        with self.subTest(leitor='juiz'):
            self.assertEqual(_forma(ts), [(dia, e1, s1, False), (dia, e2, s2, False)])
            self.assertEqual(realizado_dos_turnos(ts[1:], dia, livre=True).minutos, 1287)
            self.assertIsNone(realizado_dos_turnos(ts, amanha, livre=True).minutos)
        item, = pares_separados_pelo_teto(ts)
        self.assertEqual((item['entrada'].pk, item['saida'].pk, item['vao_min'], item['situacao']),
                         (e2.pk, s2.pk, 1287, FECHADO))

        espelho, _ = self._espelho(colab, dia)
        resultado = espelho['resultado']
        pares = sorted((*resultado.periodos, *resultado.periodos_ft), key=lambda p: p.entrada)
        self.assertEqual([(p.entrad

[truncado em 20000 de 25418 caracteres]

## 19/12 00:35 · sessao 3bd90fcf0614 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o vencimento do laco usado pela p9 | onde: x_4_codex_prazo.sh.txt:5-10

**A. Esperas**

- **x_4 — bloqueio de construção.** O prazo só é conferido depois da chamada e se o `grep` casar. Após dormir 60 s, pode iniciar outra tentativa já vencida e sair sem PAREI. O `timeout 10800` também pode continuar esperando após TERM, sem escalada nem aviso independente. `x_4_codex_prazo.sh.txt:5-10`
- Quando retorna 124, escreve PAREI para Ronald. Quando reconhece falta de vaga ou cota após o prazo, escreve PAREI e retorna 75. `x_4_codex_prazo.sh.txt:7-9`
- **x_5.** Espera pelo pouso e pela carga até 12:00, com PAREI e recibos no vencimento. Verificador até 18:00 pelo x_4, herdando sua falha. Volta, inteira e `wait` carecem de prazo global próprio. `x_5_volta_a10.sh.txt:5-9,22-32` [nao verificado]
- **x_7.** Espera pelos dois recibos até 01:30, com PAREI e rc=3. A criação da cópia carece de prazo. O construtor até 06:00 herda diretamente o defeito de x_4. `x_7_construtor_p9.sh.txt:4-13`
- O RELATO avisa Ronald. Os recibos acordam a sessão pelo juiz de colheita. `CLAUDE.md:187,251-260`

**B. ESMERIL — pendências de entrega**

- O gatilho inicial é o rc=0 do pouso, seguido das condições de integridade, recomposição e carga. O glob aceita recibo antigo e qualquer linha começada por `rc=0 `. Também rejeita `0` isolado, aceito pelo juiz existente. `x_5_volta_a10.sh.txt:8-22`, `bin/acorda.py:81-82`
- Falhas que podem deixá-la muda incluem `cd` inicial, Git/Docker/SSH bloqueados, falha de escrita do RELATO ou recibos e interrupção do lançador. Falhas de recomposição que retornam normalmente recebem rc=5. `x_5_volta_a10.sh.txt:4-7,11-32`, `bin/volta_intermediaria.sh:61-72`, `bin/suite.sh:712-716`
- Existência de recibo antigo e ocorrência efetiva dessas falhas [nao verificado]. Não impedem construir p9.

**C. Aval e PRONTO**

- Cumpridos conforme registro, largada às 23:35, colheita do rc=1 às 00:21 e ambos os restos verdes. `x_2_registros.md:4,29-30`
- Construir p9 cabe no aval para curar a volta vermelha. Faltam volta verde, verificador, três mutantes, inteira, aprovação final, pouso e relançamento efetivo da ESMERIL. `x_1_aval.txt:2-4`, `x_2_registros.md:20,31` [nao verificado]
- O conteúdo integral do brief da p9 [nao verificado]. Sua ausência não constitui bloqueio adicional. O impedimento demonstrado é a espera do próprio construtor.

**D. Lei viva**

- L-004, L-008 e L-078 sustentam o escopo autorizado e a cura da espera. L-074 exige preservar o rc real. `app/docs/LEIS.md:62,66,103,107`
- L-105, L-107 e L-126 regem a certificação e o pouso. A construção da petrea cabe ao Codex pelo rito vigente. `app/docs/LEIS.md:133,135,149`, `CLAUDE.md:297-307`
- ESMERIL-ANDA, MUTANTE-SO-NO-FIM e SELOS-LENTOS-JA são compatíveis com a dependência específica e a cadeia final autorizadas. `app/docs/CORTES.md:711,720,727`, `x_1_aval.txt:4`

perguntas de lei: 0

## 19/12 00:32 · sessao 775af37e89f5 · - · - · origem=Ronald (tmux)

A resposta 2 cabe integralmente em `app/ponto/juiz_batida.py:262–277`, utilizando as medidas já fornecidas por `:244–252`.

Para duração nominal \(P\), bruto \(R\), base bruta \(B\) e noturno bruto de relógio \(N\):

- Desconto total = \(P\).
- Desconto da base = \(\min(P,B)\).
- Desconto da cauda = \(P-\min(P,B)\).
- Desconto noturno = \(\max(0,P-(R-N))\).
- Preservar segmentos vazios, desconto zero até 240 minutos e conservação quando \(P>R\). (`app/ponto/juiz_batida.py:255–277,318–334`; `app/docs/CORTES.md:719`)

O motor já consome os três abatimentos em `app/ponto/motor_calculo_v2.py:2111–2128,1129–1134`. O caminho da ata e o da geometria compartilham essa valoração (`app/ponto/juiz_batida.py:422–427,798–805`). A resposta 2 mantém a valoração das pausas localizadas e batidas (`:290–311,822–829`), das guardas L-084, folga e ausência cadastral (`:838–873`).

### REDs

Minutos, com HE zero quando previsto correspondente, jornada ordinária e sem autorização excedente. N de relógio, conversão legal conforme regime declarado.

| Caso | Cadastro e batidas | Resposta | Fundamento |
|---|---|---|---|
| 1 | 07:00–19:00, fixa 12:00–13:00; E07:00 S14:00 E15:00 | T360, I0, N0; aberto | L032, R3 |
| 2 | 07:00–19:00, devido60; E07:00 S12:00 E12:20 S15:00 E16:00 | T460, I40, N0; aberto | L031 complemento, R3 |
| 3 | 07:00–19:00; E07:00 | T0, I0, N0; aberto | R3 |
| 4 | 19:00–07:00, duração60; E19:00 S07:00+1 | T660, B660, N420, I0 | L032, aval x3 |
| 5 | Idem; E19:00 S08:00+1, cauda pendente | T720, B660, cauda60, N420, I0 | L032/L097, aval x3 |
| 6 | 22:00–05:00, duração60; E22:00 S05:00+1 | T360, B360, N360, I0 | L032/L035 |
| 7 | 21:30–05:00, duração60; E21:30 S05:00+1 | T390, B390, N390, I0 | Aval x3, diurno30 insuficiente |
| 8 | Bruto300, base20, duração60, diurno integral | T240, B0, cauda240, I0, N0 | Aval x3, teste unitário do juiz | [nao verificado]
| 9 | D 19:00–07:00, duração60; E19:00 D S07:00 D+1; D+1 folga | D T660 B660 N420 I0, D+1 zero | L085 |
| 10 | 12x36 CLT 19:00–07:00, duração60 | T660 N relógio420 N legal480; CCT com afastamento N legal420 | L035/L036 |
| 11 | col749, cadastro10:40–19:00, fixa14:00–15:00; E11:08 E15:32 S16:59 E20:02 | T351, crédito0, contador conflito1; demais rubricas conservar | R3 |
| 12 | Folga comum, E07:00 S11:00, janela ligada, HE pendente | T0, folga trabalhada0, HE100 feriado0, N0; autorizado folga trabalhada240 | L097 |
| 13 | Sem cadastro, E08:00 S12:00, parte fechada sem segmentos, dia ordinário julgado | T240 I0 N0, pontualidade0; conservar classe/valoração | L099, piso fático vigente |

Fundamentos lidos `app/docs/LEIS.md:79–86,117–124,158`; `app/docs/PROMPTS.md:1356–1358`; `app/ponto/juiz_batida.py:733–758`; `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131–146,221–232`; `app/ponto/tests/test_feriado_um_juiz_porta.py:622–634`; `app/ponto/tests/test_bateria_lavratura.py:545–555`; `app/ponto/tests/test_o271_pontualidade_no_comercial.py:115–120`; `app/escala/models.py:6–20`.

Os seis REDs mínimos conferem aritmeticamente, condicionados à geometria julgada. O segundo precisa de evidência de pausa marcada e jornada realmente aberta, porque L-115 fecha posicionalmente a última batida em sua classe específica (`app/ponto/turnos.py:621–687`). A regra L-115 rejeita a hipótese quando já há pausa marcada (`:662–663`).

O conflito col749 é demonstrável: candidato L-115 de 447 minutos para par já pago de 351. Acrescentar 121 produziria 472, pagamento excessivo de 25 minutos (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221–232`). Encaminhar lista admin com conservação.

O split noturno da HE permanece regido pelo sítio existente e sua aproximação expressa sobre a ponta da base (`app/ponto/motor_calculo_v2.py:431–473,1147–1156`). Medir seus subconjuntos. O efeito de uma distribuição conjunta de minutos entre as duas dimensões em casos extremos permanece [nao verificado].

Para mutantes, pedir ao construtor diffs individuais sobre a árvore candidata f5, com três linhas de contexto, teste que cai e `git apply --check`. O antigo M10 perde sua finalidade porque a retirada da conservação mista/cauda passa a ser a cura. Os REDs que hoje fixam conservação estão em `app/ponto/tests/test_intervalo_nucleo_f2.py:198–220,316–321`. A árvore f4 e a aplicabilidade dos futuros mutantes estão [nao verificado].

## 19/12 00:32 · sessao f0890355650f · - · - · origem=Ronald (tmux)

## Crédito aberto

- `app/ponto/motor_calculo_v2.py:2800-2814` entrega contexto de dia, vínculo, batidas, folga, ata e turnos ao consumidor, depois o limpa. `:2909` recalcula o candidato a crédito sem esse contexto.
- `app/ponto/juiz_batida.py:360-362,840-841,916-929` conserva `CREDITO_FATIA_4` e entrega valoração legada quando existe saída.
- `app/ponto/motor_calculo_v2.py:2866-2907` identifica as parcelas fechadas pelas autoridades existentes e exclui conflitos e entradas já pagas. Em `:2909-2929`, transporta somente trabalhado, fora da janela e base HE. Descarta déficit, noturno, carimbo e demais rubricas do candidato.
- Recompor a parte fechada exige uma resposta única do juiz, com parcelas identificadas, inclusão/exclusão, abatimentos, déficit e atribuição. Substituir a contribuição anteriormente publicada de cada parcela alcançada, evitando somá-la novamente ao crédito. [nao verificado]
- Preservar `saida=None`, `turno_aberto=True` e pontualidade zerada (`motor_calculo_v2.py:1267-1279`). Transportar a geometria das parcelas fechadas sem atribuir uma saída fictícia ao período aberto.
- Reutilizar os escritores de base HE (`:1985-2001`), intervalo (`:2093-2127`), carimbo (`:2131-2139`) e noturno (`:1120-1134`). A classificação noturna da HE retorna antecipadamente em período aberto (`:1136-1155`), logo precisa consumir as geometrias fechadas testemunhadas.
- Comercial recalcula HE e banco sobre a base diária (`:3623-3640,3705-3753`) e depois DSR (`:3755-3800`). O 12x36 calcula o excedente por período (`:3180-3206`), e o DSR lê extras publicadas (`:2930-3021`). DiaPago lê as rubricas em `app/ponto/services/dia_pago.py:198-210`.
- Caso col749 de 06/10 permanece pendente. T351 previamente pago, T447 factual no juiz, crédito zero, conflito contado uma vez (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`).
- Caso col349 tem cadastro 07:00–15:20, pausa 13:00–14:00, batidas E07:02 S12:59 E13:53, T357 e um período aberto. A pausa fixa está fora da parcela fechada (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:60-66,131-146`). Indenização após recomposição [nao verificado].

## Escopo

O aval por obra de `app/docs/PROMPTS.md:3700`, combinado com a resposta expressa de x₃, abrange o transporte e aplicação da decisão recomposta. O corte `app/docs/CORTES.md:767` mantém o julgamento no juiz existente.

O fallback civil legado de `motor_calculo_v2.py:1043-1058,2711` não pode fundamentar a nova decisão. Usar o dia testemunhado por `:2798-2801`, preservando a pendência quando ausente.

Se a composição exigir novo julgamento de janela, pontualidade, folga ou classificação de HE, conservar a projeção anterior e encaminhar a pendência. Esses julgamentos estão fora da alteração financeira autorizada.

A existência de `PeriodoCalculo.c9` nesta cópia [nao verificado]. O requisito de um escritor permanece no aval (`app/docs/PROMPTS.md:3700`).

## 19/12 00:31 · sessao bc5845c7d579 · - · - · origem=Ronald (tmux)

**Censo do oráculo e escritores financeiros**

- `app/ponto/calculador/alimentacao.py:87-131` perde o crédito aberto ao emitir somente uma ponta com saída `None`. `app/ponto/calculador/nucleo.py:134-138` marca o dia ímpar e não soma minutos dessa ponta.
- `app/ponto/calculador/alimentacao.py:143-177,518-545,600-608` recompõe trabalhado, pausa e base HE mediante segmentos. O transporte precisa incluir a resposta escalar e os pares fechados admitidos, inclusive quando o dia não aparece em `v.minutos`.
- `app/ponto/calculador/regras.py:66-89,680-722,818-829,849-871,925-953` contém as derivações de noturno e indenização que a decisão deve alimentar. `:378-452` contém o split da dobra de folga-feriado, que também precisa respeitar a resposta escalar.
- `app/ponto/calculador/periodo.py:647-649,747-780,812-818,847-856` a releitura de ensaio ignora o crédito aberto na base, déficit e HE, e remede as pausas dos fechados. A natureza experimental está documentada em `:537-544`.
- `app/ponto/calculador/alimentacao.py:240-320` preserva a saída ausente na pontualidade. O crédito deve permanecer como parcela financeira fechada identificada, preservando a condição de aberto.
- `app/ponto/management/commands/diff_calculador.py:309-324,413-429,470-502` usa a mesma porta da produção, mas itera o universo de `v.minutos`. Incluir a união de dias da resposta financeira para evitar exclusão silenciosa de dias creditados.

**Leitores e escritores seguintes**

- `app/ponto/motor_calculo_v2.py:282-286,317-358,385-392` lê base, trabalhado, noturno, HE e indenização. Banco usa a base HE e desconta extras pagos em `:3629-3637,3734-3753`. DSR soma HE excluindo dobra-feriado em `:2994-3019,3784-3801`.
- `app/ponto/services/dia_pago.py:198-210,238-281,344-365,369-396` soma períodos, substitui rubricas declaradas pelo oráculo e escreve atomicamente dia e ajuste mensal. `:50-75` estabelece procedência por rubrica.
- `app/ponto/services/fechamento.py:1215-1251,1271,1373-1377,1417-1437` escreve mensal. `:1462-1497,1514-1546` lavra ambas versões, com os mesmos banco e DSR.
- `app/folha/export.py:388-396,419-475` lê mensal para eventos do TXT. Os subconjuntos noturnos de HE não são eventos adicionais. DSR permanece ajuste mensal.
- `app/ponto/services/dia_pago.py:949-983`, `app/ponto/services/espelho.py:134-139,463-466,827-858`, `app/ponto/views.py:162-164`, `app/api/views.py:1422-1427,1489-1514`, `app/relatorios/pdf_espelho.py:540-550`, `app/relatorios/cartao_pela_celula.py:347-371` são leitores de valores já apurados.

O crédito de ausências parciais é outro mecanismo, com abatimento próprio em `app/ponto/services/fechamento.py:1261-1270` e `app/ponto/services/dia_pago.py:291-298`.

**Destino administrativo e financeiro**

`app/ponto/management/commands/e6_oraculo.py:53-111` já atribui o dono L-099. Os 27 dias pendentes devem conservar integralmente a referência f4 e aparecer com competência, colNN, dia, classe, causa e dono. Identificação individual dos 27 [nao verificado].

`app/docs/CORTES.md:699` determina lista de alterações ao DP sem TXT substituto. `app/pautas/services.py:113-125` formata o antes/depois. A porta `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:108-140` atende especificamente competência entregue. Emissão específica da lista de alterações desta obra [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 19/12 00:29 · sessao 5795be962327 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: corrigir os seis bloqueios e repetir os REDs | onde: bin/pista.sh:193

O pouso reduzido eliminou o ciclo `create/start`, retomou a execução anexada do predecessor e tornou indivisível a admissão ponderada. A principal regressão está na comunicação entre o servidor novo e o cliente que continuará rodando até B. `bin/pista_roda.sh:72-145`, `bin/suite.sh:505-511`.

## BLOQUEIO — 6

### B1. O diagnóstico de um abandono torna a pista inelegível

Intercalamento pela porta real:

1. Um executor morre conservando sua reserva.
2. `estado` informa o job em stdout e o diagnóstico em stderr.
3. `suite.sh` reúne os dois canais com `2>&1`. [nao verificado]
4. O parser encontra o diagnóstico fora da gramática e elimina a pista, mesmo que exista capacidade restante.

O mesmo acontece durante um cancelamento pendente. O caso13 verifica o rc de `estado`, mas deixa de exercitar o parser real do cliente. `bin/pista.sh:190-198`, `bin/suite.sh:505-511`, `bin/tests/test_pista_admissao.sh:480-486`.

**Correção mínima:** conservar a resposta ordinária de `estado` estritamente compatível e disponibilizar os motivos mediante `estado --diagnostico`. Exercitar a saída combinada pelo parser atual.

### B2. Falha comprovadamente anterior ao lançamento ainda pode prender peso

Um `pede` é aceito quando `$HOME/pista/repo` está indisponível. O `fetch` falha, `suite()` devolve corretamente 71, mas `limpa()` executa `git worktree prune` nesse mesmo repositório indisponível. A segunda falha impede publicar o rc. O peso fica reservado indefinidamente, embora nenhum container da suíte tenha sido lançado. O predecessor concluía 71 diretamente nesse caminho. `bin/pista_roda.sh:53-55,62-81,135-145`, `x_5_roda_atual.sh:49-50`.

Outra ocorrência é a abertura de `log` falhar antes do `Popen`. Essa abertura está fora do tratamento específico de falhas anteriores ao lançamento. `bin/pista_roda.sh:82-93,141-145`.

**Correção mínima:** distinguir preparação que chegou a tentar criar o worktree de preparação interrompida antes dessa etapa. Concluir infraestrutura quando houver prova de ausência de lançamento e de trabalho de limpeza pendente. Exercitar falhas simultâneas de `fetch` e `prune`, além da abertura do log.

### B3. A resposta de `estado` pode bloquear a admissão inteira

`estado` escreve diretamente nos canais de saída enquanto conserva `.admissao`. Com muitos pedidos abertos e um canal de saída congestionado, o `print` pode bloquear mantendo a exclusão. `ping`, `pede` e os executores passam a esperar atrás dessa consulta. `bin/pista.sh:33-36,185-200,283-290`, `bin/pista_roda.sh:121-134`.

O intercalamento é reproduzível em fixture com muitos abandonados e um leitor que deixa de drenar a saída. Os limites do cliente são 30 segundos para consultas e 60 segundos para pedidos. `bin/suite.sh:429,501-505`.

**Correção mínima:** recolher os dados necessários sob exclusão e emitir a resposta depois de soltá-la.

### B4. Regressão na porta de SHA e ID legados

O servidor anterior aceita SHA de sete a quarenta caracteres. O novo exige oito a quarenta. Uma chamada direta com sete caracteres passa de aceite para rc 64. O cliente ordinário fornece SHA completo, portanto sua expressão regular dispensa essa retirada da compatibilidade anterior. `x_4_servidor_atual.sh:12-27`, `bin/pista.sh:130-133`, `bin/suite.sh:665-672`.

Além disso, `estado` exclui todos os terminados com ID de sete caracteres, mesmo quando deveriam integrar os oito recibos mais recentes. `bin/pista.sh:189-200`.

**Correção mínima:** preservar a porta direta legada e estabelecer explicitamente a apresentação desses IDs em `estado`, considerando a gramática de oito caracteres do cliente. Uso efetivo de SHA7 nas pistas [nao verificado].

### B5. A prova da barreira de instalação e volta permanece incompleta

O caso16 demonstra que **um produtor antigo portando o descritor herdável** conserva a barreira antes de `mkdir`, durante `setsid` e durante `inspect`. Essa parte melhorou perante a c5. `bin/tests/test_pista_admissao.sh:697-725`.

Contudo, o descritor é introduzido diretamente pelo selo. A porta administrativa real verifica somente pedidos já publicados. Um produtor suspenso antes da publicação permanece invisível a essa verificação. `bin/tests/test_pista_admissao.sh:700-702`, `bin/pista.sh:259-278`.

Na volta, o selo não suspende um produtor novo antes da publicação. Inclusive, o pedido novo do caso16 é executado enquanto a trava simulada permanece exclusiva. `bin/tests/test_pista_admissao.sh:703-749`.

**Correção mínima:** identificar a contenção administrativa efetivamente disponível, provar que abrange todos os produtores e exercitar a volta com produtor novo ainda capaz de publicar. A alternativa de reinicialização descrita em `x_8_entrega_c6.md` exige comprovação operacional [nao verificado].

### B6. O selo pode sair verde sem executar caso algum [nao verificado]

Uma seleção inexistente, como `caso99`, faz todas as iterações executarem `continue`. O programa chega ao fim com sucesso sem executar nenhuma asserção. `bin/tests/test_pista_admissao.sh:752-762`.

Isso importa porque a entrega prevê execução individual dos casos para os mutantes.

**Correção mínima:** validar os nomes solicitados e recusar uma seleção vazia de casos.

## 1. Os sete bloqueios da c5

| Bloqueio de x_6 | Julgamento | Evidência |
|---|---|---|
| B1 — ordenação concorrente | **Fechado** | Identificação da cabeça, conferência de peso e reserva acontecem sob a mesma exclusão. `bin/pista.sh:174-182`, `bin/pista_roda.sh:121-134`. |
| B2 — recusa definitiva de criação | **Aberto na obrigação remanescente** | O mecanismo `rpc=create` saiu autorizado por x_2, seções 3 e 5. Persistem falhas comprovadamente anteriores ao lançamento que prendem reserva, conforme B2 deste laudo. `bin/pista_roda.sh:62-93,135-145`. |
| B3 — infraestrutura convertida em cancelamento | **Fechado** | Falha de `nproc` após aceite publica 71. `bin/pista_roda.sh:125-131`. |
| B4 — perda do log cancelado | **Fechado** | Captura direta antes e durante o run, preservada após remoção do container. `bin/pista_roda.sh:82-112`. |
| B5 — prune omitido na retomada | **Saiu com o escopo** | Recuperação automática retirada por x_2, seção 5. A limpeza ordinária executa e confere prune mesmo com a cópia ausente. `bin/pista_roda.sh:62-69`. |
| B6 — barreira de instalação | **Aberto** | Prova condicionada à contenção simulada, conforme B5 deste laudo. `bin/tests/test_pista_admissao.sh:697-749`. |
| B7 — cobertura perdida | **Fechado na parte remanescente** | Caso13 reúne três donos mortos, Docker lento e consultas concorrentes. A prova específica de `start` saiu autorizada por x_2, seção 3. `bin/tests/test_pista_admissao.sh:463-487`. |

## 2. Decisões da seção 6 de x_2

| Decisão | Julgamento | Evidência |
|---|---|---|
| D1 — preservar execução do predecessor | **Cumprida** | Imagem, argumentos, credenciais, montagens e log direto preservados. `bin/pista_roda.sh:34-112`. |
| D2 — publicação indivisível e ID exclusivo | **Cumprida** | Pasta temporária, dono, peso, ordem e publicação por rename, com colisões verificadas nas duas raízes. `bin/pista.sh:145-171`. |
| D3 — peso, FIFO e exclusão curta | **Parcial** | Admissão correta. A exclusão pode permanecer tomada durante a emissão de respostas. `bin/pista.sh:174-200`. |
| D4 — Docker, Git e limpeza fora da exclusão | **Parcial** | Operações externas corretamente situadas, mas prazo das consultas prejudicado por B3. `bin/pista_roda.sh:34-112,135-145`. |
| D5 — liberação somente comprovada | **Parcial** | Conservação diante de término incerto correta. Falhas definitivas anteriores ao lançamento ainda prendem reserva. `bin/pista_roda.sh:72-112,135-145`. |
| D6 — cancela coordenado com admissão | **Cumprida no escopo A** | Retirada da fila sob exclusão e conservação do peso em voo. `bin/pista.sh:240-256`. |
| D7 — histórico limitado e consultável | **Parcial** | Retenção e consulta histórica implementadas. Oito terminados exibidos excluem IDs legados. `bin/pista.sh:76-81,112-127,185-200`. |
| D8 — gramática do cliente | **Parcial** | Ping compatível. Diagnóstico de `estado` quebra o parser. `bin/pista.sh:193-198,283-288`, `bin/suite.sh:501-511`. |
| D9 — capacidade variável e falha de nproc | **Cumprida** | Consulta dentro da exclusão, recusa de peso impossível e conclusão 71 após aceite. `bin/pista.sh:84-91,145-147`, `bin/pista_roda.sh:125-132`. |
| D10 — instalação e volta | **Parcial** | Procedimento entregue e prova condicionada, conforme B5. `bin/tests/test_pista_admissao.sh:686-749`. |

**Decisões adicionais do brief x_7:**

- **D11 cumprida.** O ping conserva as posições antigas e a data final. `bin/pista.sh:283-288`.
- **D12 parcial.** Estados persistidos correspondem ao desenho, incluindo o contador `.ordem` explicado na entrega. O diagnóstico existe, mas compromete D8. `bin/pista.sh:157-170,193-198`.
- **D13 meta excedida e justificada.** Produção 464 linhas, selo 762 linhas. `bin/pista.sh:312`, `bin/pista_roda.sh:152`, `bin/tests/test_pista_admissao.sh:762`, `x_8_entrega_c6.md`.
- **D14 cumprida estruturalmente.** Consultas percorrem `runs`, e consultas por ID usam caminhos exatos em ambas as raízes. `bin/pista.sh:68-81,185-200`.

### O que pode emagrecer?

O desenho já eliminou o principal excesso, que era administrar separadamente `create`, `start` e recuperação automática. A publicação indivisível, a identificação do dono, a reserva persistida e a abertura dos recibos sob exclusão atendem diretamente ao contrato. `bin/pista.sh:50-65,145-182,203-237`.

Há três simplificações possíveis:

- Usar o relógio do próprio Python no lugar do subprocesso `date` sob exclusão. `bin/pista.sh:148-156`.
- Encerrar a varredura do prefixo de erros do log assim que encontrar os sessenta previstos. `bin/pista.sh:230-237`.
- Reavaliar se o contador global `.ordem` precisa sobreviver a todos os pedidos concluídos. A FIFO exige ordem relativa entre pedidos pendentes. A economia de substituir o contador por uma varredura adicional é [nao verificado]. `bin/pista.sh:103-104,157-158,174-182`.

A meta de linhas, por si, não constitui bloqueio segundo o brief x_7, D13.

## 3. Segurança da reserva e FIFO

**Capacidade constante:** não encontrei intercalamento de excesso de peso entre os produtores novos. A soma e a criação de `inicio` são indivisíveis. Dono morto continua contado e cancelamento em voo conserva a reserva. `bin/pista.sh:72-74,94-100,174-182,240-256`.

**Capacidade variável:** uma redução dos núcleos durante uma execução pode deixar o peso já reservado acima da capacidade nova. A admissão seguinte respeita a capacidade consultada. `bin/pista_roda.sh:125-132`.

**FIFO:** nenhum pedido publicado posteriormente pode entrar antes da cabeça. A ordem é a da publicação, inclusive na virada do ano. A chegada pela rede antes da publicação pode ter ordem diferente. `bin/pista.sh:145-182`.

**Pode parar indefinidamente? Sim.**

| Condição | Consequência |
|---|---|
| Dono morto na cabeça da fila | Bloqueia pedidos posteriores, mesmo leves. `bin/pista.sh:174-178`. |
| Dono morto em voo | Conserva peso. `bin/pista.sh:72-74,98-100`. |
| Run/inspect inconclusivo | Conserva peso e diagnóstico. `bin/pista_roda.sh:94-99,141-145`. |
| Limpeza recusada | Conserva a reserva. `bin/pista_roda.sh:62-69,135-145`. |
| Preparação ou comando externo bloqueado | O executor pode continuar vivo indefinidamente. `bin/pista_roda.sh:30-55,94-97`. |

O operador recebe o diagnóstico ao consultar `estado`. `espera` continua bloqueada e inexiste aviso ativo nesse caminho. Um executor vivo preso numa chamada externa aparece simplesmente como rodando. `bin/pista.sh:190-220`.

A conservação administrativa de reservas inconclusivas foi autorizada em x_2, seções 3 e 5. A intervenção real continua [nao verificado].

## 4. Exclusão e prazo

Nenhuma chamada de Docker, Git ou limpeza de worktree acontece sob `.admissao` no fluxo ordinário. A preparação e o prune usam `.prepara`. O kill é executado depois de soltar a admissão. `bin/pista_roda.sh:34-112,135-145`, `bin/pista.sh:240-256`.

Ainda existem fontes de demora sob a exclusão:

- Cada executor na fila consulta `nproc`, mesmo antes de descobrir se é a cabeça. Cada consulta pode consumir dois segundos. `bin/pista_roda.sh:121-134`, `bin/pista.sh:84-91`.
- `pede` chama `date` sem timeout e procura IDs disponíveis sucessivamente. `bin/pista.sh:145-156`.
- `estado` lê diagnósticos e emite respostas sob exclusão, conforme B3. `bin/pista.sh:185-200`.

O caso14 migra 5.566 recibos sintéticos e verifica nove pedidos, retenção e oito terminados. As latências reais com os 1,7 GB informados no aval, sob carga, estão [nao verificado]. `bin/tests/test_pista_admissao.sh:490-516`, `x_3_avais.txt:2`.

## 5. Resultado recebido pelos consumidores atuais

| Resultado do servidor | Tratamento atual |
|---|---|
| Verde, recibo completo e log coerente | Pode retornar 0. No pouso, depende do certificador. `bin/suite.sh:779-797`. |
| Vermelho, `FAILED`, testes executados e SHA comprovado | Retorna 1. `bin/suite.sh:799-802`. |
| Cancelado, rc 130 e texto `cancelado` | Acaba em infraestrutura 71 por falta do recibo esperado. `bin/pista.sh:249`, `bin/pista_roda.sh:108-109`, `bin/suite.sh:725-748,410`. |
| Infraestrutura conhecida, rc 71 | Interrompe a coleta e retorna infraestrutura. `bin/suite.sh:732-748,410`. |
| Reserva inconclusiva | A espera permanece aberta. `bin/pista.sh:203-220`. |

Existe também um término natural 137 sem OOM que pode virar 130 se `cancela` for chamado depois da saída do container e antes da leitura do marcador pelo executor. O marcador antecede a confirmação do kill. `bin/pista.sh:247-256`, `bin/pista_roda.sh:96-109`.

Essa ambiguidade causal pertence ao saldo do contrato integral do `cancela`, autorizado por x_2, seção 5.

Não encontrei caminho novo para certificar como verde um cancelamento concluído. O certificador exige identidade, SHA, rc zero, `oom=0`, camadas e prova da inteira. `bin/pista_certifica.sh:48-111`.

O leitor de impacto continua aceitando exclusivamente 0 e 1 no TSV. A publicação efetiva desses registros e a interpretação dos painéis estão [nao verificado]. `bin/suite_impacto_estado.py:45-57`.

## 6. Comparação com o par que roda hoje

| Aspecto | Comparação |
|---|---|
| CPU e memória | Mantidos `--cpus "$par"` e `--memory 6g`. `x_5_roda_atual.sh:58`, `bin/pista_roda.sh:84-85`. |
| Rede e credenciais | Mantidos `pista_net` e `env_pista` no host. `x_5_roda_atual.sh:58-59`, `bin/pista_roda.sh:85-86`. |
| Variáveis | Preservadas `REGUA_DB`, `PYTHONDONTWRITEBYTECODE` e as cinco variáveis `HASNER_*`. `x_5_roda_atual.sh:59-60`, `bin/pista_roda.sh:86-88`. |
| Montagens | App e staticfiles somente leitura preservados. `x_5_roda_atual.sh:61`, `bin/pista_roda.sh:89`. |
| Shm e ulimits | Ambos usam os padrões do Docker. `x_5_roda_atual.sh:58-63`, `bin/pista_roda.sh:84-91`. |
| Imagem | Novo executor usa o ID da imagem conferida. `bin/pista_roda.sh:39-51,90`. |
| Vagas | Saem `PISTA_VAGAS`, `.trava`, `.trava.N` e `vaga`. Mudança solicitada. `x_5_roda_atual.sh:25-35`, `bin/pista.sh:174-182`. |
| Processo destacado | `setsid nohup` passa a `start_new_session=True`. A imunidade explícita de `nohup` a SIGHUP desaparece. `x_4_servidor_atual.sh:26`, `bin/pista.sh:163-165`. |
| PID | O marcador `pid` é substituído por `dono` com PID, boot e instante inicial. `x_5_roda_atual.sh:9`, `bin/pista.sh:56-65,166-169`. |
| Log | Captura direta preservada. A pesquisa dos sessenta erros passa a percorrer o arquivo inteiro. `x_4_servidor_atual.sh:45-46`, `bin/pista.sh:230-237`. |
| Mensagens | Desaparece `imagem camadas local=... vm=...`. Falhas de preparação passam a diagnóstico de infraestrutura. `x_5_roda_atual.sh:38-54`, `bin/pista_roda.sh:34-81`. |
| Ping | Prefixo anterior preservado, pesos acrescentados e data repetida ao final. `bin/pista.sh:283-288`. |
| ID | Colisões evitadas, segundos incrementados quando necessário e SHA7 novo recusado. `bin/pista.sh:130-156`. |
| Cancela | Fila termina em 130 sob exclusão. Em voo, kill é tentativa e o executor conserva autoridade sobre a reserva. `bin/pista.sh:240-256`. |

O default remoto permanece oito, inclusive quando o cliente omite `--parallel`. `bin/pista.sh:134-139`, `bin/suite.sh:665`.

## 7. Instalação, arquivamento e volta

A pausa do ACORDA é efetiva para os produtores que consultam sua geração e trava. Ela não abrange automaticamente chamadas SSH diretas e produtores locais. `bin/pausar.sh:34-41,74-91`, `bin/acorda.py:218-245`, `bin/suite.sh:417-429`.

A inteira noturna do mapa executa `manage.py test` diretamente. Sua concorrência real com os pedidos ponderados está [nao verificado]. `bin/suite_impacto_mapa.py:476-482`.

**Arquivamento:** sob a exclusão e com produtores drenados, os movimentos não sobrescrevem destinos existentes. `espera` e `log` abrem o arquivo antes de soltar a exclusão, preservando a leitura após rename. `bin/pista.sh:112-127,203-237,263-274`.

**Volta:** a conferência prévia de colisões protege os movimentos. Uma interrupção durante a volta pode deixar o histórico dividido entre as duas raízes. Com a entrada fechada, é possível repetir a operação. `bin/pista.sh:263-274`.

O predecessor restaurado volta a usar IDs calculados pelo segundo e `mkdir -p`. Ele pode reutilizar um ID já existente, inclusive um segundo antecipado pelo servidor novo para evitar colisão. Nesse cenário pode truncar `roda.out` e substituir `pid` de um recibo restaurado. `x_4_servidor_atual.sh:24-27`, `x_5_roda_atual.sh:6-9`, `bin/pista.sh:148-156`.

## 8. Selo

A inspeção encontrou as seguintes lacunas adicionais:

- **Caso10:** exercita fetch recusado com prune bem-sucedido. Falha anterior ao lançamento combinada com limpeza indisponível permanece descoberta. `bin/tests/test_pista_admissao.sh:424-434`.
- **Caso11:** os dublês não fornecem as provas `AMBIENTE` nem exercitam o certificador real. O caso verifica a forma básica do recibo e a disponibilidade do log. `bin/tests/test_pista_admissao.sh:89-105,437-449`.
- **Caso13:** prova que as três consultas terminam perante inspect pausado, mas não que o cliente aceita seus resultados. B1 demonstra a diferença. `bin/tests/test_pista_admissao.sh:463-487`.
- **Caso16:** prova a exclusão herdável para o produtor antigo selecionado. Falta a prova de fechamento integral para a volta. `bin/tests/test_pista_admissao.sh:697-749`.

Os prazos de 15 segundos e a consulta de capacidade limitada a dois segundos podem causar oscilações numa máquina carregada. `ate()` também converte ausência de evento por prazo em `AssertionError`, portanto a classe da exceção sozinha é insuficiente para provar que um mutante caiu pela propriedade pretendida. `bin/tests/test_pista_admissao.sh:120-124,188-196`, `bin/pista.sh:84-91`.

A rotina `mata` usa pidfd e confere boot e instante inicial. A rotina `encerra` sinaliza qualquer processo cujo ambiente contenha o HOME temporário. Esse critério é seguro enquanto o HOME for exclusivo do fixture, condição cuja violação permitiria alcançar um processo externo. Ocorrência real [nao verificado]. `bin/tests/test_pista_admissao.sh:245-277`.

## 9. Compatibilidade SSH, Bash e Python

O cabeçalho permite execução pelo shell e carregamento por `runpy`. As chamadas remotas continuam interpretadas por `SSH_ORIGINAL_COMMAND`. O executor carrega o servidor instalado em `$HOME/pista/pista.sh`, o que exige troca consistente do par. `bin/pista.sh:1-6,20,259-301`, `bin/pista_roda.sh:1-6,17-23`.

As APIs de produção utilizadas exigem pelo menos Python 3.7, em particular `time.time_ns()` e `subprocess` com `text=True`. O selo usa adicionalmente `os.pidfd_open` e `signal.pidfd_send_signal`, disponíveis em Python 3.9 com suporte correspondente do kernel. `bin/pista.sh:86,157`, `bin/tests/test_pista_admissao.sh:247-251`.

A questão anterior de parsing de timestamp Docker deixou de existir nesse desenho, que consulta somente status, ExitCode e OOMKilled. `bin/pista_roda.sh:96-101`.

Comando forç

[truncado em 20000 de 22298 caracteres]

## 19/12 00:29 · sessao 23108f572166 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: liberar f4 e preparar contrato e REDs da f5 | onde: app/docs/PROMPTS.md:3700

### A. Conferência

- **365 dias:** 86+103+176, sendo 338 comparáveis e 27 pendentes. Confere. (`x_1_custo.txt:28-29,80-81,132-133`, conforme x_3).
- **2.853 dias:** 971+1.026+856. Diferença entre distribuições de 103.041,6 minutos de adicional noturno exportável. Confere. (`x_1_custo.txt:241,411,572`, conforme x_3).
- ESPELHO-ONLINE está na linha 699 da cópia e na 709 do vivo fornecido. O conteúdo coincide. A divergência de endereço é inócua. O corte autoriza o recálculo e seu encaminhamento ao DP. A escolha B está expressamente autorizada pelo novo aval. (`app/docs/CORTES.md:699`, `x_2_registros.md:2-3`, `x_1_aval.txt:2`).
- As linhas 3–4 do RELATO da cópia divergem das citadas. RELATO vivo, laudo original, hash efetivo, dados brutos e exportada intocada [nao verificado]. Isso impede certificar a entrega, sem impedir a construção autorizada.

### B. Execução

Cabe concluir o oráculo na f4, conservar as classes pendentes e implementar ambas as respostas na f5, com REDs próprios. A ordem respeita a autonomia da esteira. (`CLAUDE.md:193-203`, `x_2_registros.md:6,14`, `x_4_brief_do_construtor.md:6-17`).

Cabe retirar o contador adicional de execução da L-084, preservando a prova da decisão financeira única. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:323-339`, `app/docs/CORTES.md:767`).

### C. Lei e autorização

**A correção de x_2 resolve o impedimento da v1.** O `!` integral de 10/12 autoriza o motor dentro do escopo da obra, sem lista de linhas. A resposta 1 inclui expressamente a recomposição do crédito. O escritor em `:2909-2929` pode transportar déficit e noturno da decisão do juiz na f5. (`x_5_comboio_literal.txt:1`, `x_1_aval.txt:2`, `x_2_registros.md:10-13`, `app/ponto/motor_calculo_v2.py:2909-2929`).

As duas respostas são compatíveis com as leis lidas:

- **R3:** crédito exclusivamente dos pares fechados, rotulado, sem saída presumida ou pagamento duplicado. (`app/docs/PROMPTS.md:1356-1358`).
- **L-031/L-032:** desconto cadastral incidente. A expressão «só pela flag» aplica-se ao intervalo não batido. O complemento posterior exige indenizar o déficit batido a menor independentemente da flag. (`app/docs/LEIS.md:79-82`).
- **L-097:** preservar trabalhado e noturno da cauda e classificar a HE conforme autorização. (`app/docs/LEIS.md:117`).
- **L-099:** pendências sem composição segura vão ao admin, com dono e motivo. (`app/docs/LEIS.md:124`).

A autorização técnica fecha. A execução continua condicionada a zero derivação própria da pausa no motor. (`app/docs/CORTES.md:767`).

### D. REDs mínimos da f5

Valores em minutos. Cadastro com B1 elegível quando indicado, sem prorrogação noturna. Nos casos abertos, a geometria deve estar confirmada pelo juiz.

| Resposta | Cadastro e batidas | Esperado |
|---|---|---|
| 1 | 07–19, pausa 12–13, E07 S14 E15, B1 | T360, I0, aberto |
| 1 | 07–19, devido 60, E07 S12 E12:20 S15 E16, gozo reconhecido de 20 | T460, I40 uma vez |
| 1 | 07–19, somente E07 | T0, aberto |
| 1 | 19–07, pausa 23–00, E19 S02 E03, B1 | T360, I0, noturno de relógio180, aberto |
| 2 | 19–07, duração 60, E19 S07 | T660, base660, noturno420, I0 |
| 2 | Mesmo cadastro, E19 S08, janela ligada, HE sem autorização | T720, base660, cauda60 pendente, noturno420, I0 |
| 2 | 22–05, duração 60, E22 S05 | T360, noturno360, I0 |

Fundamento dos valores (`app/docs/LEIS.md:79-86,117,154`, `app/docs/PROMPTS.md:1356-1358`, `x_1_aval.txt:2-3`).

Guarda adicional obrigatória para col749, cadastro 10:40–19, pausa 14–15, E11:08 E15:32 S16:59 E20:02. Enquanto pendente, T351, crédito zero e conflito contado uma vez. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`).

**Pronto verificável** pela bateria L-114, sete casos c71, mapa com zero derivações próprias, identidade da decisão motor/oráculo, DIFF 10/11/12 por rubrica e dono, inteira e opus final. Execução dessas provas [nao verificado]. (`app/docs/LEIS.md:159`, `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`).

**perguntas de lei: 0** (`x_1_aval.txt:2-3`, `x_5_comboio_literal.txt:1`).

_4654 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
