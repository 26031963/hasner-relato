# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 00:49** · publicado em **19/12/2026 00:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 19/12 00:25 · sessao 6453215faff9 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite reduzida e mutante, seguido da verificacao Opus | onde: app/ponto/management/commands/reconciliar_fantasmas.py:69

## 1. Diff por função

| Sítio | Alteração |
|---|---|
| `_completude` | Restaurada exatamente a alimentação executável de x_2, com os quatro marcos de `ec.marcos_do_dia(d0)` e o pareamento do histórico apurável. Descrição atualizada e saldo B3 declarado. `app/ponto/management/commands/reconciliar_fantasmas.py:69-95` |
| `_completude._abre` | F3 preservada, passando `t.data_turno` a `_eh_abertura`. `app/ponto/management/commands/reconciliar_fantasmas.py:97-107` |
| `Command.handle` | Corpo preservado, incluindo os predicados de encerramento e as escritas. `app/ponto/management/commands/reconciliar_fantasmas.py:191-300` |
| `ParidadeMorfologiaTest.test_RED_diagnostico_usa_marcos_historicos_de_cada_turno` | Retirado para integrar o saldo B3 deste relatório. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base. |

**Imports órfãos deixados pela volta: zero.** Removidos `StringIO`, `freeze_time` e o import local substituído de `turnos_do_colab`. A conferência AST encontrou zero imports sem uso nos dois arquivos alterados. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:1-9`, `app/ponto/management/commands/reconciliar_fantasmas.py:76`.

B1 e B2 conservam a deduplicação por conjunto e o tratamento da entrada retratada. B4 e B4b conservam a consulta de competência entregue e a aquisição antecipada e ordenada das travas. `app/ponto/services/esmeril_espelho.py:185-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:73-101`.

`git diff --check` passou. Somente os dois arquivos solicitados apresentam alterações. [nao verificado]

## 2. Quem mais lê

| Leitor | Consumo |
|---|---|
| `Command.handle` | Transforma a resposta de `_completude` em detalhe legível. `app/ponto/management/commands/reconciliar_fantasmas.py:191-192` |
| `chamados/reconciliador.py` | Encaminha o conteúdo da ocorrência de retratação. `app/chamados/reconciliador.py:666-669` |
| `chamados/services/nota.py` | Persiste o conteúdo em `FollowupChamado`. `app/chamados/services/nota.py:75-108` |

O detalhe também integra o motivo, a ocorrência alternativa e a auditoria. A decisão de encerramento continua subordinada ao núcleo e à premissa do catálogo. `app/ponto/management/commands/reconciliar_fantasmas.py:229-244,260-300`.

Os leitores diretos em testes permanecem em `app/ponto/tests/test_completude_marcos_do_dia.py:50-99` e `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:123-136`.

## 3. Catracas — B isolada

Conferência executada pelos detectores AST existentes, sem importar Django, sobre 804 arquivos do universo de produção.

| Medida | Esperado em x_1 | Medido |
|---|---:|---:|
| J | 39 | 39 |
| P | 85 | 85 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações de dia | 51 | 51 |
| B1 | 48 | 48 |
| B2 menos B1 | 121 | 121 |

Referências: `app/ponto/tests/test_contract_no_batida_date.py:410-456`, `app/core/medida_turno_do_par.py:335-453`, `app/core/tests/test_medida_turno_do_par.py:131-132,481-558,624-630`.

Zero sítios novos, zero registros obsoletos. Identidades, composição, critérios, ocorrências e `CLASSIFICAR` conferem com os registros existentes. `app/core/tests/test_medida_turno_do_par.py:133-412`.

## 4. LEI-AKITA e RED-CERTO

- Origem: `app/ponto/management/commands/reconciliar_fantasmas.py:69`.
- Testemunha: `ec.marcos_do_dia(d0)`, com autoridade em `app/escala/models.py:1245-1280`.
- RED: `test_sabado_reduzido_completo_pela_fonte_unica`. `app/ponto/tests/test_completude_marcos_do_dia.py:50-57`.
- Quem mais lê: censo da seção 2.
- Juízes novos: **0**. Reutilizado `parear_turnos`. `app/ponto/management/commands/reconciliar_fantasmas.py:76-95`.
- Padrão: juiz único, com saldo de alimentação histórica B3 registrado. `app/ponto/management/commands/reconciliar_fantasmas.py:74`.

O sábado do teste declara 08h–12h sem intervalo. A alimentação histórica recupera os marcos crus do template na ausência do mapa daquele dia, reintroduzindo a pausa de 12h–13h. `app/ponto/tests/test_completude_marcos_do_dia.py:25-42,50-57`, `app/ponto/turnos.py:1217-1224,1513-1523,1898-1899,1950-1961`.

O dado fornecido registra a falha desse RED no controle f17 e sua recuperação com `f17_b3`, cuja única falha passa a ser o caso histórico destinado ao saldo. `x_3_recorte_f17.txt:1,4`.

Execução da suíte final da f18 e certificação do mutante pelo Code [nao verificado]. [nao verificado]

### Mutante — reaplicar B3 da f17

O mutante elimina a alimentação pelos quatro marcos de `d0` e restaura a chamada histórica. Aplicabilidade conferida com `git apply --check` na raiz da cópia.

```diff
diff --git b/app/ponto/management/commands/reconciliar_fantasmas.py a/app/ponto/management/commands/reconciliar_fantasmas.py
index c2c83084d..829367799 100644
--- b/app/ponto/management/commands/reconciliar_fantasmas.py
+++ a/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -67,32 +67,28 @@ def _parse_pendentes(s):
 
 
 def _completude(colab_id, ec, te, tem_int, d0):
-    """Recompute turno-aware via parear_turnos com marcos fixos de d0
-    (L1, ancorado na ENTRADA real) + guarda de morfologia (L2, escala).
+    """Recompute turno-aware via turnos_do_colab (L1, ancorado na ENTRADA real;
+    imune a chave-por-calendario) + guarda de morfologia (L2, escala).
     Janela = da abertura ate a proxima abertura; intervalo-volta e orfas-S do
     mesmo turno entram (preserva a contagem all-S do desenho inline anterior).
-    Saldo da obra (B3): historico por marcos de cada dia, dono MOTOR-LE-O-TURNO.
     Retorna (completo, marcos_str, esperado_s, n_saidas, motivo)."""
-    from ponto.turnos import batidas_apuraveis, parear_turnos
+    from ponto.turnos import turnos_do_colab
     # CLASSE D (censo-autoridades 27/07): esperado do DIA vem da FONTE UNICA
     # TipoEscala.marcos_do_dia (override sabado-reduzido etc.), nao do horario
     # cru — o cru exigia 2 saidas e fim padrao num dia de override sem
     # intervalo, e o fantasma nunca era reconhecido. `tem_int` do caller vira
     # fallback ignorado (mantido na assinatura pelos 2 call-sites).
     # F4-CELULA-3A: DNA congelado da celula; fallback template
-    _hi_d0, _hf_d0, _hii_d0, _hfi_d0 = ec.marcos_do_dia(d0)
+    _, _hf_d0, _, _ = ec.marcos_do_dia(d0)
     # F2-OPCAO-A (21/08): a autoridade agora consome o intervalo como batida
-    # INTERNA do turno (marcos de d0) — saida de TURNO esperada
+    # INTERNA do turno (marcos do historico) — saida de TURNO esperada
     # e' sempre 1; contar a S do intervalo como saida era morfologia do
     # pareamento cego. Falta da volta/saida final segue deixando o turno
     # ABERTO (0 saidas) = incompleto, nao toca.
     esp = 1
-    # O247 (L-025): o historico apuravel inteiro, inclusive a proxima abertura,
-    # pareado com os marcos fixos de d0.
-    bats = batidas_apuraveis(colab_id)
-    _mi_d0 = tuple(x for x in (_hii_d0, _hfi_d0) if x) or None
-    _mb_d0 = tuple(x for x in (_hi_d0, _hf_d0) if x) or None
-    turnos = parear_turnos(bats, marcos_intervalo=_mi_d0, marcos_borda=_mb_d0)
+    # O247 (L-025): o historico inteiro, inclusive a proxima abertura, pela
+    # porta que alimenta o juiz com DNA por dia, papel da ata e vinculos.
+    turnos = turnos_do_colab(colab_id, None, None)
 
     def _abre(t):
         if t.entrada is None:
```

## 5. Saldo B3 — caso de aceitação integral

**Dono:** MOTOR-LE-O-TURNO. Um sítio de alimentação e um RED pendente, retirados do escopo de aceitação desta fatia. `app/ponto/management/commands/reconciliar_fantasmas.py:69-95`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base.

Para reintegrar o caso, os imports exclusivos do teste são: [nao verificado]

```python
from io import StringIO
from freezegun import freeze_time
```

Método integral de `ParidadeMorfologiaTest`, incluindo o decorador, conforme `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base.

```python
    @freeze_time('2026-10-22 15:00:00')
    def test_RED_diagnostico_usa_marcos_historicos_de_cada_turno(self):
        from escala.models import CelulaDia
        from ponto.turnos import turnos_do_colab

        seg = datetime.date(2026, 10, 19)
        ter = seg + datetime.timedelta(days=1)
        qua = ter + datetime.timedelta(days=1)
        te = TipoEscala.objects.create(
            codigo='FANT_MARCOS_DIA', descricao='Marcos variaveis no historico',
            tipo_ciclo='6x1', hora_inicio=datetime.time(23), hora_fim=datetime.time(7),
            hora_inicio_intervalo=datetime.time(3), hora_fim_intervalo=datetime.time(4),
            minutos_jornada=420, folga_dia_semana='6',
        )
        c = self._colab('[cpf]', te, seg)
        ec = EscalaColaborador.objects.get(colaborador=c)
        for dia, hi, hf, hii, hfi in (
            (seg, '23:00', '07:00', '03:00', '04:00'),
            (ter, '13:00', '22:00', '17:00', '18:00'),
            (qua, '04:00', '10:30', '07:00', '08:00'),
        ):
            CelulaDia.objects.create(
                colaborador=c, data=dia, trabalha=True, origem='gerada', escala_geradora=ec,
                dna={'dna_versao': 1, 'marcos': {'hi': hi, 'hf': hf, 'hii': hii, 'hfi': hfi}},
            )
        e_seg, s_ter, e_qua, s_qua = Batida.objects.bulk_create([
            Batida(colaborador=c, tipo=tipo,
                   timestamp=timezone.make_aware(datetime.datetime.combine(dia, hora)))
            for dia, hora, tipo in (
                (seg, datetime.time(23), 'E'), (ter, datetime.time(7), 'S'),
                (qua, datetime.time(0, 50), 'E'), (qua, datetime.time(10, 30), 'S'),
            )
        ])
        # A entrada de quarta e de uma nova jornada: a terca nao cruza a
        # meia-noite. O pareamento com os marcos fixos de segunda a atribuia a terca.
        turnos = turnos_do_colab(c, seg, qua)
        self.assertEqual([(t.data_turno, t.entrada.pk, t.saida.pk) for t in turnos],
                         [(seg, e_seg.pk, s_ter.pk), (qua, e_qua.pk, s_qua.pk)])
        self._chamado(c, seg)
        out = StringIO()
        call_command('reconciliar_fantasmas', '--colab', c.pk, stdout=out)
        self.assertIn('2026-10-19 [E23:00 S07:00](ok)', out.getvalue())
```

O mutante de aceitação futura desse saldo é precisamente a restauração do pareamento por marcos fixos de `d0`, cuja falha está registrada em `x_3_recorte_f17.txt:4`.

Medição da terceira classe, minutos e impacto financeiro em produção [nao verificado].

Nenhum commit ou execução Django foi realizado. Perguntas de lei novas: zero. [nao verificado]

## 19/12 00:24 · sessao 90de17e8d866 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: liberar construtor n1k | onde: app/ponto/turnos.py:1458

**A. Aval**

- Conferem o dia 16/10, o vão de 180 min, a herança de 6 h, as L-085 e L-097 e os seis trechos do motor indicados no laudo. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`)
- x_2 corrige a divergência factual: a main medida tem HE zero nos dois dias. A candidata acrescenta 120 + 627 = 747 min indevidos. A correção sustenta a decisão de conservar o resultado e encaminhar ao DP. (`x_4_desenho.md:7-30`)
- Os 747 min são a decisão gravada. A nova pendência efetiva depende de reapuração [nao verificado]. A porta administrativa existente permite redecidir. (`app/ponto/portas/he.py:178-250`)
- x_8 informa o hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ. A confirmação independente permanece [nao verificado], pois os registros da cópia são anteriores. Isso não altera a autorização de construção. (`x_8_prova_sem_produtor.md:11`, `app/docs/HANDOFF-SESSAO.md:3-7`)

**B. Cada ponto de x_9**

1. **N9 — respondido.** x_7 demonstra ausência das três configurações de janela entre os 248 colaboradores que cruzam. x_8 cobre 92.365/92.365 dias pelo pareador e demonstra ausência do quarto produtor, inclusive pelas pontas do dia inteiro. O diff informado entre n1h e n1i altera somente testes. Cabe transferir integralmente os quatro N9 para a bateria V3 pelo PRINCÍPIO 7b. (`x_7_janela_por_empresa.txt:3-10`, `x_8_prova_sem_produtor.md:2-10`, `app/ponto/motor_calculo_v2.py:1743-1795`, `CLAUDE.md:164-170`)

2. **Largura de D1 — respondida.** O envelope alcança potencialmente vãos superiores a 6 h. D3b declara essa redução restritiva e exige teste de 7 h. Dos 19 pares medidos, somente col879 é alcançado. Devem ser respeitadas as precondições de jornada cruzada e turno anterior efetivamente fechado. (`x_5_brief_do_construtor.md:19-24`, `x_8_prova_sem_produtor.md:7`, `app/ponto/turnos.py:224-240`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

3. **test_x2 — respondido.** D5(c) agora determina a decomposição correta. Nos três subcasos, o pareador atribui o segundo par a D+1, pois o primeiro permanece pendente durante o laço. O controle D+2 permanece. O gabarito normativo D/D, 1.050 min e pertença financeira segue integralmente para a V3. (`app/ponto/turnos.py:1289-1294,1458-1469,1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:521-569`, `x_5_brief_do_construtor.md:24`)

**C. Leis**

Nenhuma oposição identificada. A redução pela classe, o motor intocado, a lista ao DP e o destino dos casos respeitam o aval e a autoridade única. Os demais portões continuam exigíveis. (`app/docs/LEIS.md:124,146`, `app/docs/PROMPTS.md:3497`, `CLAUDE.md:162-174,189-192`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, vizinhos de D1, `test_x2`, N3/N4/N8, mutantes, suíte inteira e DIFF das competências 10–12, incluindo HE recusada e dobra devida. (`x_5_brief_do_construtor.md:24-29`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714`, `app/docs/LEIS.md:159`)

Execução, entrega efetiva ao DP e certificação financeira integral dos 10.019 dias sem leitura do motor [nao verificado]. São pendências anteriores ao pouso, sem impedir o construtor. (`x_8_prova_sem_produtor.md:2`, `CLAUDE.md:162-174`) [nao verificado]

perguntas de lei: 0

## 19/12 00:24 · sessao c61598e1008b · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: conferir o ! do escritor do credito na proxima fatia; liberar o nucleo atual | onde: app/ponto/motor_calculo_v2.py:2909

### A. Conferência do aval

- **365 dias:** 86+103+176. Projeção completa em 338; pendentes 27. Confere. (`x_1_custo.txt:28-29,80-81,132-133`, conforme x_3).
- **2.853 dias:** 971+1.026+856. Confere. A diferença entre distribuições soma 103.041,6 minutos de adicional noturno exportável. (`x_1_custo.txt:241,411,572`, conforme x_3).
- ESPELHO-ONLINE-0312-1810 está na linha 699 da cópia e na 709 do vivo fornecido. O literal coincide. A divergência de endereço não muda a decisão. (`app/docs/CORTES.md:699`; `x_2_registros.md:2-3`).
- O corte determina o efeito do recálculo e seu encaminhamento ao DP. A escolha B vem do próprio x_1. (`app/docs/CORTES.md:699`; `x_1_aval.txt:2`).
- RELATO:3-4 vivo, laudo original no caminho citado, hash efetivo, dados brutos e exportada intocada [nao verificado]. A ausência dessas provas não invalida as escolhas, mas impede certificar a entrega.

### B. Ordem de execução

Cabe concluir o oráculo agora e aplicar as duas respostas na volta seguinte. A esteira pode avançar pelos itens independentes. (`CLAUDE.md:193-203`; `x_2_registros.md:6`; `x_4_brief_do_construtor.md:6-19`).

Retirar o teste de execução única da L-084, preservando o teste de decisão financeira única, respeita o escopo demonstrado. (`CLAUDE.md:31-32`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:323-339`).

### C. Lei e impedimento

- **R3:** somente pares fechados, crédito rotulado, nenhuma saída presumida nem duplicação de pagamento. (`app/docs/PROMPTS.md:1356-1358`).
- **L-031/L-032:** desconto cadastral incidente; déficit batido a menor indenizado exatamente, independentemente da flag; flag fundamentada para não batido. (`app/docs/LEIS.md:79-82`).
- **L-097:** cauda integra trabalhado e noturno, preservada a classificação da HE. (`app/docs/LEIS.md:117`).
- **L-099:** os 27 pendentes precisam de dono e destino administrativo. (`app/docs/LEIS.md:124`).

**Impedimento da resposta 1:** o contexto financeiro é limpo após calcular o par (`app/ponto/motor_calculo_v2.py:2800-2814`). O crédito posterior chama `calcular_periodo` novamente e aproveita trabalhado, fora da janela e base HE, descartando déficit e noturno daquele cálculo (`app/ponto/motor_calculo_v2.py:2909-2929`). Alterar somente o juiz não basta.

A autorização desse trecho adicional para recompor as rubricas do crédito precisa ser demonstrada na próxima fatia. O corte vigente delimita a decisão da pausa e o brief atual exclui crédito aberto. (`app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3700`; `x_4_brief_do_construtor.md:10-11`). Isso muda o resultado da conferência integral, sem impedir o núcleo atual.

### D. Pronto e REDs mínimos

REDs sintéticos pela regra, em minutos, com B1 elegível quando indicado. Execução [nao verificado].

| Resposta | Cadastro e batidas | Esperado |
|---|---|---|
| 1 | 07–19, pausa fixa 12–13; E07 S14 E15; juiz confirma parcela fechada 07–14, B1 | T360, I0, aberto preservado. L-032, R3. |
| 1 | 07–19, devido 60; E07 S12 E12:20 S15 E16; juiz confirma parte fechada e gozo de 20 | T460, I40 uma única vez. L-031, R3. |
| 1 | 07–19; somente E07 | T0, aberto. R3. |
| 2 | 19–07, duração 60; E19 S07 | T660, base660, noturno de relógio420, I0. |
| 2 | Mesmo cadastro; E19 S08, janela ligada, HE sem autorização | T720, base660, cauda60 pendente, noturno de relógio420, I0. |
| 2 | 22–05, duração 60; E22 S05 | T360, noturno de relógio360, I0. |

Fundamento dos valores: `app/docs/LEIS.md:79-86,117`; `app/docs/PROMPTS.md:1356-1358`; `x_1_aval.txt:2-3`. Noturno sem prorrogação.

Acrescentar a guarda do conflito col749, sem crédito duplo; composição segura desse caso [nao verificado]. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`).

O pronto é verificável pela bateria L-114, sete casos c71, mapa com zero derivações próprias da pausa, identidade motor/oráculo, DIFF 10/11/12 por rubrica e dono, inteira e opus final. (`app/docs/LEIS.md:159`; `app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3700`). Resultado dessas provas [nao verificado].

**perguntas de lei: 0** — as escolhas financeiras foram respondidas. Resta delimitar a autorização técnica do escritor do crédito. (`x_1_aval.txt:2-3`; `CLAUDE.md:31-32,199-203`).

## 19/12 00:24 · sessao 0d86a7b55a8e · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: vermelho | proximo: devolver divergencias ao chat | onde: x_4_porta_nova.sh.txt:22

**A. Conferência do aval**

- Porta antiga e horários 21:32 e 17:08 conferem. Eram seis leituras consecutivas, separadas por 10 s. A espera antiga tinha prazo de quatro horas, com vencimento sem PAREI. `x_2_registros.md:2,21,25`, `x_3_porta_velha.txt:4-8`
- Carga 27/17/14, CADEIAS=6, duração exata da sombra e retorno efetivo do `rc_sem_colher` às 23:30 [nao verificado]. Isso não muda a decisão.
- `rc_sem_colher=0` significa ausência de pendências detectadas pelo juiz. `bin/rc_sem_colher.py:918-927`

**B. Escopo e PROIBIDO**

- Largada às 23:35 cumpre 00:30, segundo o registro. Teto e asserções preservados segundo o relato. Nenhum sinal de morte foi relatado. Substituir a espera da própria p8b preserva o objetivo autorizado. `x_2_registros.md:3-7`
- Conteúdo efetivamente substituído e ausência de largada duplicada [nao verificado]. Não altera o vermelho.
- **Bloqueio:** ambos os laços Codex admitem 360 tentativas, seis horas só de sleeps, e terminam sem PAREI. O verificador ainda pode bloquear indefinidamente no gate ou rodízio de slots, antes do timeout de execução. `x_4_porta_nova.sh.txt:22-23`, `x_5_volta_a10.sh.txt:25-26`, `bin/codex_pergunta.sh:1007-1037`
- O PRONTO permanece [nao verificado]. O lançamento foi registrado, mas a colheita e o pouso ainda precisam acontecer. `x_2_registros.md:6,20` [nao verificado]

**C. ESMERIL**

- O gatilho é o `rc=0` do pouso. A execução depende também da integridade da cópia, junção e carga. `x_5_volta_a10.sh.txt:8-21` [nao verificado]
- O glob aceita qualquer `pouso_*`, inclusive recibo antigo. Recibo ausente, ilegível ou escrito como `0` isolado impede o disparo. O formato real do futuro recibo [nao verificado]. `x_5_volta_a10.sh.txt:8-9`, `bin/acorda.py:81-82`
- Junção recusada registra rc 5. Falha no `cd`, travamento do Git ou Docker, morte da máquina ou falha de escrita do recibo podem deixar a cadeia muda. `x_5_volta_a10.sh.txt:4-7,14-19`

**D. Lei viva**

- L-004 exige cumprimento literal. L-078 condena espera longa presa à sessão. L-074 preserva o veredito pelo rc do processo. `app/docs/LEIS.md:62,103,107`
- A espera única rege a sessão. O processo destacado com recibo atende ao rito posterior. `CLAUDE.md:251-266`, `.claude/skills/raias-e-pouso/SKILL.md:58-65`
- MUTANTE-SO-NO-FIM admite os três mutantes na cadeia final anunciada. ESMERIL-ANDA deve ser lida junto da dependência posterior expressa no aval atual. `app/docs/CORTES.md:720,711`, `x_1_aval.txt:4`

perguntas de lei: 0

## 19/12 00:05 · sessao 368020ce5fba · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D5(c) e completar a prova dos N9 | onde: app/ponto/turnos.py:1289

**A. Aval**

- Conferem o dia 16/10, o vão de 180 min, a herança de 6 h, as L-085 e L-097 e os seis trechos do motor citados no laudo. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`)
- x_2 corrige a divergência factual. A main medida tem HE zero nos dois dias. A candidata acrescenta 120 + 627 = 747 min indevidos. A correção sustenta a decisão do aval. (`x_4_desenho.md:7-30`)
- Os 747 min são a quantidade gravada na decisão. A nova pendência efetiva depende da reapuração administrativa e está [nao verificado]. A porta existente comporta a redecisão. (`app/ponto/portas/he.py:178-250`)
- O hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. Isso impede certificar a versão implantada, sem alterar o destino do caso medido.

**B. Respostas aos três pontos de x_9**

1. **N9 — parcialmente respondido.** x_7 demonstra ausência das três configurações de janela entre os 248 colaboradores que cruzam. x_8 demonstra zero dos 19 pares com ambas as pontas afastadas pela L-084. Entretanto, o motor também julga as pontas extremas do **dia inteiro**, e o censo pertence à n1h. A ausência desse produtor na n1i permanece [nao verificado]. Os testes usam banco de teste e portas reais. Sua retirada ainda exige essa prova. (`x_7_janela_por_empresa.txt:3-10`, `x_8_prova_sem_produtor.md:2-8`, `app/ponto/motor_calculo_v2.py:1743-1795`, `app/ponto/tests/test_teto_vira_aviso.py:762-826`)

2. **Largura de D1 — respondida.** D3b declara a redução restritiva, inclusive no vão de sete horas. Somente col879 é alcançado nos 19 pares medidos. Cabe na PARADA 5 como redução da fatia, preservada a obrigação de registrar o saldo. D1 deve respeitar as precondições do envelope da véspera. (`x_5_brief_do_construtor.md:19-24`, `x_8_prova_sem_produtor.md:7-8`, `app/ponto/turnos.py:224-240`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

3. **test_x2 — não respondido.** O primeiro par de 870 min excede 732 e permanece aberto até a materialização final. `_vespera` encontra esse aberto e devolve `None`. O segundo par de 180 min recebe D+1. D1 conserva precisamente esse caminho, enquanto o teste exige D/D e 1.050 min em D. D5(c) mantém a divergência. É necessário aplicar a decomposição prevista em x_4, preservando o caso normativo na V3. (`app/ponto/turnos.py:1289-1294,1450-1469,1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:539-569`)

**C. Leis**

O motor intocado e a lista ao DP cabem no aval. O PRINCÍPIO 7b bloqueia regressões comprovadas, exige demonstrar ausência de produtor e cumprir o PRONTO. A retirada dos N9 permanece condicionada a essa demonstração. A lei escrita resolve a questão. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:124,146`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, `test_x2`, controles, mutantes K1–K4, suíte inteira e DIFF das competências 10–12, incluindo HE recusada e dobra devida. O DIFF mede impacto. A bateria certifica pela regra. (`x_5_brief_do_construtor.md:24-29`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714`, `app/docs/LEIS.md:159`)

Execução e certificação final [nao verificado].

perguntas de lei: 0

## 19/12 00:03 · sessao 706cba5e19e4 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir o escopo da f18, medir a terceira classe e conferir os portões do pouso | onde: app/ponto/turnos.py:1218

**DECIDIDO PELA LEI — PRINCÍPIO e PARADA 3: opção B como recorte de código da f18, com registro explícito do saldo B3.** A liberação do pouso depende da medida ainda faltante e da certificação do escopo reduzido. A eventual cura compartilhada do juiz pertence à MOTOR-LE-O-TURNO. `CLAUDE.md:162-178,214-238`, `app/docs/CORTES.md:706`, `app/docs/BACKLOG.md:2538`.

## 1. Alcance da opção A sobre a folha

| Caminho | Alimentação e consumo |
|---|---|
| Motor — `turnos_via_autoridade` | Consulta `marcos_dna_periodo`, chama `parear_turnos` e transforma a resposta em períodos calculáveis. `app/ponto/motor_calculo_v2.py:515-554,578-579` |
| Motor — `_turnos_do_juiz` | Consulta `marcos_dna_periodo` e chama `turnos_de_batidas`, que chama `parear_turnos`. `app/ponto/motor_calculo_v2.py:970-998`, `app/ponto/turnos.py:1526-1544` |
| Juiz histórico | `_carregar_dias_das_batidas` alimenta `_turnos_do_colab_puro`, que chama o mesmo pareador. `app/ponto/turnos.py:3222-3226,1950-1961` |
| Fechamento | Calcula pelas fatias dos vínculos e consulta o juiz histórico. Grava horas, rubricas e turnos abertos. `app/ponto/services/fechamento.py:350-418,603-610,1215-1278,1417-1437` |
| Export | Lê o fechamento gravado e considera turnos abertos nas retenções. `app/folha/export.py:830-849,945-951,1096-1101` |

**Sim, A pode modificar dinheiro sem editar uma linha do motor.** A terceira classe demonstra precisamente esse alcance. `app/escala/utils.py:36-39,104-109`, `app/ponto/turnos.py:1217-1224`.

Contraexemplo pela regra:

- DNA congelado declara 08h–12h, sem pausa.
- Template declara 09h–18h, com pausa 12h–13h.
- Batidas E08h e S12h01, sem papel da ata que determine suas bordas.

O mapa histórico já contém `(08h, 12h, None, None)`. `_ivm_de` recupera indevidamente a pausa do template. A S12h01 pode ser absorvida como interna pelo empate entre distâncias. A cura pode convertê-la em saída externa, produzindo um turno fechado onde antes havia um aberto. `app/escala/utils.py:104-109`, `app/ponto/turnos.py:1217-1224,1363-1383`.

O adaptador entrega períodos diferentes ao motor, que retorna antecipadamente quando falta a saída. `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3094`.

| Classe | Alcance potencial da cura |
|---|---|
| Sem célula | Alimentação pelos marcos do vínculo dono. |
| Célula com marcos nulos | Distinção entre previsão do template e ausência de pausa declarada. |
| Célula com marcos, sem pausa declarada | Mudança direta no consumo do mapa que o motor já recebe. |

As três autoridades estão em `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355` e `app/ponto/turnos.py:1217-1224`.

Valor financeiro efetivamente afetado nas três competências [nao verificado].

## 2. O que a opção B realmente devolve

O mutante `f17_b3` do anexo x_4 restaura três elementos da alimentação anterior:

- Importação de `batidas_apuraveis` e `parear_turnos`.
- Leitura dos quatro marcos de `ec.marcos_do_dia(d0)`.
- Pareamento do histórico inteiro com bordas e pausa fixas de `d0`.

Sítio da reversão: `app/ponto/management/commands/reconciliar_fantasmas.py:69-91`.

O resultado raspado já demonstra a consequência:

| Recorte | Resultado |
|---|---|
| Controle f17 | 100/101 verdes. Falha o sábado reduzido. |
| Mutante f17_b3 | 100/101 verdes. Sábado recuperado. Falha o RED do diagnóstico histórico. |

`x_5_recorte_f17.txt:1,4` (anexo), `app/ponto/tests/test_completude_marcos_do_dia.py:50-57`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

### Identidade com a main

A reversão isolada de B3 recupera a alimentação da f16. **Identidade integral com a main [nao verificado].**

Há uma alteração anterior, pertencente à F3, que sobrevive à reversão: `_abre` passa `t.data_turno` obrigatoriamente a `_eh_abertura`. Essa alteração é exercitada pelo R4 da madrugada. `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`, `app/escala/utils.py:174-205`, `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

Para retirar também esse sítio da F3, seria necessário recuperar o texto anterior destes arquivos:

- `app/escala/utils.py:174-205`.
- `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`.
- `app/escala/tests/test_abertura_dna.py:48`.
- `app/escala/tests/test_ancora_retroativa.py:128`.
- `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

O texto exato anterior à F3 [nao verificado].

### Catracas e baixas

A reversão isolada da f17 preserva a interface de `_eh_abertura` da F3. A chamada restaurada ao pareador está fora dos arquivos enumerados pela segunda catraca. `app/core/medida_turno_do_par.py:68-76,403-413`, `app/ponto/tests/test_contract_no_batida_date.py:292-293,410-456`.

| Medida | F17 | B isolada | Se retirar também o sítio 12 da F3 |
|---|---:|---:|---:|
| J | 39 | 39 | 40 |
| P | 85 | 85 | 85 |
| E | 55 | 55 | 55 |
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 51 | 51 | 51 |
| B1 | 48 | 48 | 48 |
| B2 menos B1 | 121 | 121 | 122 |

A última coluna é a recomposição das baixas descritas no anexo x_3. A conferência executada dessa variante está [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:410-456`, `app/core/tests/test_medida_turno_do_par.py:131-132,314-412,624-630`.

B1, B2, B4 e B4b possuem suas autoridades e correções independentes da alimentação de `_completude`. `app/ponto/services/esmeril_espelho.py:185-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-121`.

## 3. Destino do bloqueio B3

**B3 permanece como divergência de autoridade.** A reversão elimina a regressão do sábado e recupera o contraexemplo histórico identificado na f16. `x_5_recorte_f17.txt:1,4`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

Para pousar parcialmente, é preciso retirar expressamente B3 do PRONTO desta fatia e registrá-lo como saldo estrutural. A obra continua devedora do contrato de juiz único. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1925`, `app/core/contratos_estruturais.py:225-231`.

### A completude participa de escrita?

Sim, **do conteúdo persistido do diagnóstico**.

- O comando obtém a completude e monta o detalhe. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188`.
- A decisão de encerrar depende do núcleo e da premissa de nascimento. `app/ponto/management/commands/reconciliar_fantasmas.py:224-239`.
- O detalhe compõe o motivo da retratação, a ocorrência e a descrição da auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:256-296`.
- A ocorrência chega à gravação de `FollowupChamado`. `app/chamados/reconciliador.py:650-669`, `app/chamados/services/nota.py:75-108`.

Portanto, a divergência pode alterar o texto gravado na trilha. A decisão de encerramento possui predicados próprios. `app/ponto/management/commands/reconciliar_fantasmas.py:224-296`.

Quantidade de diagnósticos divergentes efetivamente persistidos em produção [nao verificado].

## 4. ENTRADA-DE-OBRA e decisão de escopo

**1. JÁ FAZ?** Parcialmente. Existem o vínculo dono, a autoridade dos marcos do dia e a resposta explícita das pausas declaradas. O juiz histórico perde parte dessas respostas na alimentação e no consumo. `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355`, `app/ponto/turnos.py:1898,1217-1224`.

**2. QUANTO AFETA?** O resultado fornecido é:

| Competência | Sem célula | Marcos nulos | Mudam pela variante literal | Mudam pela variante soberana |
|---|---:|---:|---:|---:|
| 10/2026 | 0 | 2 | 1 | 1 |
| 11/2026 | 0 | 5 | 2 | 1 |
| 12/2026 | 0 | 1 | 0 | 0 |
| Total de dias-colab | 0 | 8 | 3 | 2 |

São seis colaboradores distintos na classe de marcos nulos. `x_1_alcance.txt:3-26` (anexo).

Há uma limitação adicional: a sonda apresentada em x_2 filtra por `override_diferente` antes de classificar os dias. A identidade entre essa sonda e a execução de x_1 está [nao verificado]. O alcance sobre o universo inteiro, a terceira classe, os minutos e o dinheiro errado já exportado permanecem [nao verificado].

A ENTRADA-DE-OBRA exige menos de dez colaboradores **e** ausência de dinheiro errado exportado para a saída simples. O corte LACO-MEDE-IMPACTO exige também a medida em colaboradores e minutos antes da decisão definitiva do laço. `CLAUDE.md:233-238`, `app/docs/CORTES.md:706`.

**3. CABE NA ORIGEM?** Sim. A alimentação e o consumo devem ser corrigidos no juiz existente. A previsão conserva seu contrato com o template e a pausa declarada respeita a soberania da célula. `CLAUDE.md:11-16,126-132`, `app/docs/LEIS.md:59-60,71`, `app/escala/models.py:1282-1355`.

### Despacho pela lei

- **B é o recorte mínimo de código demonstrado para retirar a regressão criada pela f17.** O PRINCÍPIO obriga a resolver essa regressão e permite pouso parcial com saldo elegível registrado. `CLAUDE.md:163-170`. [nao verificado]
- A cura A amplia o alcance para leitores financeiros compartilhados. Seu destino técnico é a MOTOR-LE-O-TURNO, que já possui a fatia do dia do par. `app/docs/BACKLOG.md:2132,2538`, `CLAUDE.md:24-32`.
- A aprovação definitiva do pouso reduzido ainda depende da medição exigida pelo corte e da suíte verde. `app/docs/CORTES.md:706`, `CLAUDE.md:167-174`.
- A referência dos casos futuros é L-020 e L-085, conforme a LEI-AKITA 13. `app/docs/LEIS.md:71,119,138`, `CLAUDE.md:39-42`.

## 5. Fatos para o brief do construtor_f18

### ARQUIVOS e escopo

| Arquivo | Ato |
|---|---|
| `app/ponto/management/commands/reconciliar_fantasmas.py:69-91` | Restaurar o bloco de alimentação anterior, conforme mutante B3, incluindo a descrição correspondente. |
| `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159` | Retirar da entrega corrente o RED exclusivo de B3 e conservá-lo integralmente como caso de aceitação do saldo. |
| `app/docs/BACKLOG.md:1925` | Registrar a entrega parcial e o contrato remanescente. |
| `app/ponto/turnos.py:1217-1224,1950-1961` | Sítios da eventual cura pela obra dona. |

O saldo deve ter identificação explícita, por exemplo **B3 — alimentação histórica de `_completude`, 1 sítio, 1 RED pendente**. Seu volume em produção [nao verificado]. Os números de x_1 medem classes do juiz. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `CLAUDE.md:168-170`.

**Leitores e escritores**

O leitor direto de `_completude` é `Command.handle`. A autoridade de fechamento é o núcleo. A escrita passa pela retratação do chamado, ocorrência e auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188,224-296`, `app/chamados/reconciliador.py:650-669`.

### Testes e mutantes [nao verificado]

Os caminhos abaixo são os controles da entrega reduzida. A execução final da f18 está [nao verificado].

| Teste ou grupo | Mutante que deve cair | [nao verificado]
|---|---|
| `test_sabado_reduzido_completo_pela_fonte_unica` | Reaplicar a troca B3 da f17 com a alimentação histórica atual. `app/ponto/tests/test_completude_marcos_do_dia.py:50-57` |
| `test_dia_normal_intervalo_ainda_exigido` | Aceitar a S do almoço como saída final. `app/ponto/tests/test_completude_marcos_do_dia.py:59-68` |
| R4 da abertura na madrugada | Voltar a consultar os marcos da data civil em `_eh_abertura`. `app/ponto/tests/test_completude_marcos_do_dia.py:70-99` |
| A6 com dois dias e três períodos, A6 com três dias e quatro períodos | Restaurar `defaultdict(list)` e `append`. `app/ponto/tests/test_esmeril_espelho.py:184-204` |
| B2, retratação intercalada | Restaurar o acesso obrigatório `dia_por_pk[pk_por_instante[p.entrada]]`. `app/ponto/tests/test_esmeril_espelho.py:206-245` |
| F2, saídas noturnas, diurnas, offline e retratada | Remover a atribuição final do dia pelo juiz ou a retirada do motivo sem resposta. `app/api/tests/test_dia_da_batida_f2.py:99-158` |
| F3, desvio R1/R2 | Restaurar o agrupamento civil e os minutos restritos ao relógio do dia físico. `app/chamados/tests/test_desvio_escala.py:94-125` |
| B4, competências entregues | Retirar a consulta K6 do alcance adicional. `app/ponto/tests/test_abandono_nucleo.py:117-153` |
| B4b, consulta sob trava | Retirar a aquisição antecipada e ordenada das travas. `app/ponto/tests/test_abandono_nucleo.py:128-153` |
| F4, R1–R5 | Recuperar data civil na lacuna, sobrescrever o dia publicado pelo motor, reagrupar a autópsia por data civil ou ocultar período sem dia. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-179` |

Conferir também paridade, universo das retratadas e concorrência do abandono. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:71-117`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:119-137`, `app/ponto/tests/test_lost_update_ausencia_c5.py:136-183,379-411`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72-93`.

**RED que acompanha o saldo:** `test_RED_diagnostico_usa_marcos_historicos_de_cada_turno`. Seu mutante é o pareamento fixo de `d0`. O anexo x_5 comprova sua falha nessa variante. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `x_5_recorte_f17.txt:4`.

## 6. Sonda somente leitura da terceira classe

O predicado usa a pausa crua do template que realmente alimenta o pareador, os marcos congelados da célula e a autoridade `pausas_do_dia`. Abrange também células cujos templates sofreram alterações após a geração. `app/ponto/turnos.py:1513-1523`, `app/escala/models.py:1336-1355`.

A intervenção em memória mede a sensibilidade à resposta explícita de pausa vazia, observando a guarda atual do mapa. A comparação inclui composição, bordas, situação aberta, intervalos e atribuição das batidas. `app/ponto/turnos.py:1217-1224,1952-1961,43,485-529,3105-3114`.

Executar em sessão Django com o envelope de leitura existente. Execução e resultados [nao verificado].

```python
import inspect
from collections import Counter, defaultdict
from datetime import timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto import turnos as juiz
from ponto.janelas import janela_fechamento

ANO = 2026
MESES = (10, 11, 12)

# app/ponto/turnos.py:1217-1224
# Variante exclusivamente em memoria.
fonte = inspect.getsource(juiz.parear_turnos)
alvo = "    def _ivm_de(b):\n"
assert fonte.count(alvo) == 1

codigo = compile(
    fonte.replace(
        alvo,
        alvo
        + "        dia = timezone.localdate(b.timestamp)\n"
        + "        if marcos_por_dia and dia in marcos_por_dia"
          " and dia in _sonda_dias:\n"
        + "            return []\n",
    ),
    "<sonda-classe-c>",
    "exec",
)


def variante(dias):
    contexto = dict(vars(juiz))
    contexto["_sonda_dias"] = frozenset(dias)
    exec(codigo, contexto)
    return contexto["parear_turnos"]


def ler(cid):
    # app/ponto/turnos.py:3140-3233
    return juiz._carregar_dias_das_batidas(
        [cid], None, None
    ).get(cid, ([], {}))


def assinatura(resposta):
    turnos, mapa = resposta
    por_dia = defaultdict(Counter)

    for pk, dia in mapa.items():
        por_dia[dia][("batida", pk)] += 1

    for t in turnos:
        por_dia[t.data_turno][(
            "turno",
            getattr(t.entrada, "pk", None),
            getattr(t.saida, "pk", None),
            tuple(
                (b.pk, bool(getattr(b, "_intra_dur", False)))
                for b in t.batidas
            ),
            t.aberto,
            t.cross_meianoite,
            tuple(juiz.intervalos_do_turno(t)),
        )] += 1

    return por_dia


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = Colaborador.objects.filter(
        pk__in=ids
    ).values_list("pk", "empresa_id")

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = ler(cid)

        dias_com_batida = set(base[1].values())
        alvos = {
            dia: mes
            for dia in dias_com_batida
            for mes, (ini, fim) in janelas(empresa_id).items()
            if ini <= dia <= fim
        }

        if not alvos:
            continue

        # Mesma extensao historica do carregador real.
        # app/ponto/turnos.py:3187-3217
        civis = [
            juiz.data_local(ts)
            for ts in juiz.batidas_apuraveis(cid)
            .values_list("timestamp", flat=True)
        ]

        inicio = min(civis) - timedelta(days=1)
        ultimo = max(civis)
        carga_ini, carga_fim = juiz.janela_com_pad(inicio, ultimo)

        celulas = celulas_do_periodo([cid], carga_ini, carga_fim)
        escalas = escalas_do_periodo_por_colab(
            [cid], carga_ini, ultimo,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = set()

        for (_, dia), celula in celulas.items():
            if not (celula.dna or {}).get("marcos"):
                continue

            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )
            if ec is None:
                continue

            mi, _ = juiz.marcos_do_template(ec.tipo_escala)

            if mi and not ec.pausas_do_dia(dia, celulas=celulas):
                candidatos.add(dia)

        medidos = candidatos.intersection(alvos)

        if not medidos:
            continue

        antes = assinatura(base)

        with patch.object(
            juiz, "parear_turnos", variante(candidatos)
        ):
            depois = assinatura(ler(cid))

        for dia in medidos:
            mes = alvos[dia]
            contagem[mes, "total"].add((cid, dia))

            if antes[dia] != depois[dia]:
                contagem[mes, "mudam_turno"].add((cid, dia))

for mes in MESES:
    print(f"COMP={mes:02d}/{ANO}")

    for medida in ("total", "mudam_turno"):
        casos = contagem[mes, medida]
        print(
            f"  {medida}"
            f" dias_colab={len(casos)}"
            f" colabs={len({cid for cid, _ in casos})}"
        )

print("FIM")
```

A sonda mantém a ancoragem civil e a guarda de segundo intervalo atuais. Mede a retirada do fallback de pausa nos dias classificados pela autoridade histórica antes da intervenção. O efeito da cura completa, os minutos e o DIFF financeiro estão [nao verificado]. `app/ponto/turnos.py:1217-1229,1952-1961`, `app/docs/CORTES.md:706`.

**Perguntas de lei novas: zero.** O encaminhamento é técnico, sob leis existentes. `CLAUDE.md:19-21,218-228`.

Nenhum arquivo foi criado, editado ou apagado.

## 19/12 00:03 · sessao 3789949511f5 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: concluir o núcleo determinável sem ampliar o ! e submeter as duas lacunas financeiras ao Ronald | onde: app/docs/CORTES.md:767

## 1. Lacuna A — crédito em jornada aberta

**Pergunta:** quando parte da jornada já foi paga, como acertar o intervalo da parcela fechada que recebe crédito posteriormente? (`x_2_contrato_f2.md:131-136`)

- **A:** conservar o crédito financeiro atual e encaminhar os conflitos ao DP.
- **B:** recompor a porção fechada conhecida, acertando uma única vez a pausa e o suprimido. (`x_3_brief_f2.md:57-60`)

### Custo medido em x_1

| Competência | Colabs/dias expostos | Colabs/dias comparáveis | Colabs/dias sem projeção completa | Fonte |
|---|---:|---:|---:|---|
| 10 | 55/86 | 49/76 | 8/10 | `x_1_custo.txt:12,24,28,29` |
| 11 | 72/103 | 66/92 | 8/11 | `x_1_custo.txt:64,76,80,81` |
| 12 | 112/176 | 109/170 | 5/6 | `x_1_custo.txt:116,128,132,133` |

A opção A tem delta financeiro zero. A opção B tem projeção completa em 338 dias dos 365 expostos. Os outros 27 dias permanecem pendentes de composição ou julgamento. (`x_1_custo.txt:12,24,28,29,64,76,80,81,116,128,132,133`)

| Competência | Crédito admitido, colabs/dias | Trabalhado creditado, min | Déficit candidato, min | Conflito com par pago, colabs/dias | Fonte |
|---|---:|---:|---:|---:|---|
| 10 | 54/74 | 21.576,5378 | 840 | 2/12 | `x_1_custo.txt:31,35` |
| 11 | 70/100 | 25.416,4186 | 790 | 3/3 | `x_1_custo.txt:83,87` |
| 12 | 112/175 | 45.890,571 | 1.320 | 1/1 | `x_1_custo.txt:135,139` |

### Opção B — minutos líquidos de diferença contra A

Os valores entre parênteses representam o volume absoluto quando este difere do delta líquido. (`x_1_custo.txt:23,25,26,75,77,78,127,129,130`)

| Competência | Colabs/dias com delta de rubrica | Rubricas diárias, minutos | Fonte |
|---|---:|---|---|
| 10 | 16/28 | HE50 −14,1508; intra +600; noturno +1.342,9592 (1.458,672); trabalhado +129,2299 (637,2757) | `x_1_custo.txt:23` |
| 11 | 18/20 | Intra +600 (720); noturno +2.201,6623; trabalhado +70,8252 (440,1786) | `x_1_custo.txt:75` |
| 12 | 34/39 | HE100 −116,5612; HE50 −360; intra +1.260 (1.380); noturno +2.515,5949; trabalhado −850,9768 | `x_1_custo.txt:127` |

| Competência | Rubricas mensais, minutos | Fonte |
|---|---|---|
| 10 | HE total −14,4, inteiramente HE50; intra +600; noturno +1.342,2 (1.457,4); DSR −2,358; trabalhado +128,4 (564); banco +201 (491,4) | `x_1_custo.txt:26` |
| 11 | Intra +600 (720); noturno +2.202; trabalhado +71,4 (441); banco −145,8 (223,8) | `x_1_custo.txt:78` |
| 12 | HE total −476,4, sendo HE100 −116,4 e HE50 −360; intra +1.260 (1.380); noturno +2.515,2; DSR −127,842; trabalhado −850,8; banco −373,8 | `x_1_custo.txt:130` |

### Exportador — valor A → valor B, em minutos

| Competência | Eventos alterados | Fonte |
|---|---|---|
| 10 | Adicional noturno 41.808,6 → 42.935,4; HE50 132 → 117,6; intrajornada 4.797 → 5.337 | `x_1_custo.txt:13,25` |
| 11 | Adicional noturno 51.886,8 → 54.088,8; intrajornada 6.214,8 → 6.814,8 | `x_1_custo.txt:65,77` |
| 12 | Adicional noturno 74.984,4 → 77.499,6; HE100 normal 116,4 → 0; HE50 505,8 → 145,8; intrajornada 10.374 → 11.634 | `x_1_custo.txt:117,129` |

Os demais eventos têm delta zero. A quantidade de linhas individuais alteradas no TXT e o custo em reais estão [nao verificado].

A recomposição ainda deixa pendências L-084 ou marco indeterminado de 7, 10 e 3 dias e pendências de vãos sem composição de 3, 1 e 3 dias, respectivamente. (`x_1_custo.txt:18-19,70-71,122-123`)

### Lei

**Lacuna aberta.** As candidatas respondem partes distintas da pergunta:

| Candidata | Limite da resposta |
|---|---|
| L-031 e complemento | Determinam o suprimido, sem estabelecer sua composição com parcela anteriormente paga. `app/docs/LEIS.md:79-81` |
| L-032 | Determina a dedução da pausa, sem indicar qual parcela do crédito a absorve. `app/docs/LEIS.md:82` |
| L-033 | Autoriza valorar dia com entrada e saída e furo de pausa, sem resolver a composição aberta. `app/docs/LEIS.md:83` |
| L-007 e L-095 | Estabelecem escrita e lavratura únicas, sem fórmula financeira de recomposição. `app/docs/LEIS.md:65,115` |
| L-115 | Resolve a saída posicional. `app/docs/LEIS.md:158` |
| L-131 | Resolve o destinatário após o último vão reconhecido, sem resolver a parcela anteriormente paga. `app/docs/LEIS.md:154` |
| R3 | Admite crédito de pares fechados, sem presumir saída. `app/docs/PROMPTS.md:1356-1358`; `app/docs/BACKLOG.md:1698` |
| Corte de validação | Decide o efeito da resposta validada ou recusada. A composição financeira permanece em aberto. `app/docs/CORTES.md:460` |

O volume supera o limiar do MENOS-E-MAIS nas três competências. A pergunta financeira deve subir ao Ronald. (`CLAUDE.md:175-180,233-239`; `x_1_custo.txt:28,80,132`)

## 2. Lacuna B — distribuição de pausa sem horário

**Pergunta:** quando existe somente a duração da pausa, de quais minutos da jornada deve sair o desconto? (`x_2_contrato_f2.md:138-143`)

- **A:** descontar primeiro da base HE, privilegiando o trecho diurno.
- **B:** distribuir proporcionalmente pelos trechos trabalhados, inclusive cauda e noturno. (`x_3_brief_f2.md:105-110`)

### Custo medido em x_1

| Competência | Colabs/dias das duas opções | Base HE sem distribuição, colabs/dias | Noturno sem distribuição, colabs/dias | Fonte |
|---|---:|---:|---:|---|
| 10 | 77/971 | 61/460 | 77/971 | `x_1_custo.txt:170,175-176,247` |
| 11 | 84/1.026 | 63/457 | 84/1.026 | `x_1_custo.txt:340,345-346,417` |
| 12 | 86/856 | 66/429 | 86/856 | `x_1_custo.txt:510,515-516,578` |

São 2.853 dias comparáveis, dos quais 1.346 apresentam também a questão da base HE. (`x_1_custo.txt:175-176,345-346,515-516`)

A sonda usa a hipótese B1 de indenização zero nas duas alternativas. A exposição com flag histórica True é de 921, 977 e 818 dias. A existência de fundamento cadastral que autorize sua ativação financeira está [nao verificado]. (`x_1_custo.txt:179,349,518`; `x_3_brief_f2.md:136`)

### Delta diário de cada opção contra a main

Valores em minutos.

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,5529 / −36.603,2326 | −1.488,2224 / −38.490,6719 | −1.534,293 / −32.255,2338 |
| Atraso | +632,52 / +632,52 | +233,13 / +233,13 | +1.065,59 / +1.065,59 |
| Saída antecipada | +476,79 / +476,79 | +407,37 / +407,37 | +172,5 / +172,5 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,1433 |

Fontes das opções A/B por coluna: `x_1_custo.txt:169,246` (10); `x_1_custo.txt:339,416` (11); `x_1_custo.txt:509,577` (12).

### Delta mensal de cada opção contra a main

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Atraso | +633 / +633 | +234 / +234 | +1.066,2 / +1.066,2 |
| Saída antecipada | +476,4 / +476,4 | +406,8 / +406,8 | +172,8 / +172,8 |
| Banco de horas | −240 / −240 | 0 / 0 | 0 / 0 |
| HE total | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,6 |

Fontes das opções A/B por coluna: `x_1_custo.txt:172,249` (10); `x_1_custo.txt:342,419` (11); `x_1_custo.txt:512,580` (12).

### Eventos do exportador — delta contra a main

| Evento | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Adicional noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Intrajornada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Atraso diurno | +1.109,4 / +1.109,4 | +640,8 / +640,8 | +1.239 / +1.239 |
| HE feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |

Fontes das opções A/B por coluna: `x_1_custo.txt:171,248` (10); `x_1_custo.txt:341,418` (11); `x_1_custo.txt:511,579` (12).

### Quanto custa exclusivamente escolher B em vez de A?

| Competência | Base HE, min de relógio | Noturno diário legal, min | Adicional noturno exportável, min | Fonte |
|---|---:|---:|---:|---|
| 10 | +387,8824 | −35.321,6797 | −35.319 | `x_1_custo.txt:238-241` |
| 11 | +372,6913 | −37.002,4495 | −37.000,8 | `x_1_custo.txt:408-411` |
| 12 | +397,1418 | −30.720,9408 | −30.721,8 | `x_1_custo.txt:569-572` |

Em dezembro, B também altera HE100 em +5,1484 minutos diários e sua classificação noturna em −48,1433 minutos. O evento de feriado aumenta 5,4 minutos. (`x_1_custo.txt:570,572`)

A diferença entre as distribuições é de **103.041,6 minutos de adicional noturno exportável** nas três competências. (`x_1_custo.txt:241,411,572`)

HE total, HE100, sua parcela de feriado e sua parcela noturna são apresentadas individualmente, sem somá-las. O exportador trata as noturnas como subconjuntos e emite o adicional correspondente. (`app/folha/export.py:437-462`)

### Lei

**Lacuna aberta para duração escalar mista.**

| Candidata | Limite da resposta |
|---|---|
| L-032 | Determina o desconto total, sem localização da duração. `app/docs/LEIS.md:82` |
| L-097 | Classifica a cauda e a base HE, sem distribuir a pausa escalar. `app/docs/LEIS.md:117` |
| L-035 e L-036 | Determinam janela, prorrogação e conversão noturna, sem quantificar a parte escalar a retirar. `app/docs/LEIS.md:85-86` |
| L-093 | Determina proporção entre atraso e saída antecipada. `app/docs/LEIS.md:113` |
| RAMO2-B-C2 | Resolve a pausa de localização conhecida na cauda. `app/docs/PROMPTS.md:3071` |
| INTERVALO-TURNO-CURTO | Determina a incidência da duração acima de quatro horas. `app/docs/CORTES.md:719` |
| «Noturno como na base» | Remissão sem fórmula quantitativa localizada. `app/docs/PROMPTS.md:3718` |

**DECIDIDO PELA LEI L-032, L-035 e L-036:** em jornada inteiramente noturna, sem cauda, todo o desconto incide no noturno de relógio. Exemplo 22h–05h, pausa de 60: trabalhado 360, noturno de relógio 360. (`app/docs/LEIS.md:82,85-86`)

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710:** a pausa fixa desconta somente a interseção alcançada. A duração sem horário incide acima de quatro horas. (`app/docs/BACKLOG.md:1754`; `app/docs/PROMPTS.md:3990`; `app/docs/CORTES.md:719`)

Nos casos mistos, as duas opções superam o limiar do MENOS-E-MAIS. (`CLAUDE.md:233-239`; `x_1_custo.txt:176,346,516`)

## 3. Lacuna C — último gozo dentro de período fundido

**Pergunta:** onde registrar o suprimido quando o último intervalo está dentro de um único período fundido?

- **A:** registrar todo o déficit uma vez naquele período.
- **B:** exigir resolução administrativa da geometria antes da atribuição. (`x_2_contrato_f2.md:145-150`)

| Competência | Colabs/dias | Minutos por rubrica e eventos |
|---|---|---|
| 10 | [nao verificado em x_1] | [nao verificado] |
| 11 | [nao verificado em x_1] | [nao verificado] |
| 12 | [nao verificado em x_1] | [nao verificado] |

O x_3 informa zero ocorrências no censo integral, citando `x_4_censo.txt:1,38`. O censo original está [nao verificado]. (`x_3_brief_f2.md:120`)

Candidatas:

- L-131 resolve os vãos entre períodos distintos, inclusive o exemplo 0/0/30. (`app/docs/LEIS.md:154`)
- L-031 define o montante devido. (`app/docs/LEIS.md:80`)
- L-007 exige escrita única. (`app/docs/LEIS.md:65`)

O destinatário dentro da fusão continua indeterminado pelas três leis.

**DECIDIDO PELA LEI MENOS-E-MAIS:** manter a lacuna latente e adiar sua construção, diante do zero informado pelo x_3. (`CLAUDE.md:175-180,233-239`; `app/docs/CORTES.md:716`; `x_3_brief_f2.md:120-124`)

## 4. Alguma parcela do custo já foi entregue?

| Competência | Lacuna A entregue/guardada | Lacuna B entregue/guardada |
|---|---:|---:|
| 10 | 0/0 | 0/0 |
| 11 | 0/0 | 0/0 |
| 12 | 0/0 | 0/0 |

Os totais de exposição coincidem integralmente com o estrato `(False, False)`. Fontes A: `x_1_custo.txt:28,54,80,106,132,158`. Fontes B: `x_1_custo.txt:251,336,421,506,582,658`.

O juiz de entrega considera a existência de TXT vigente por empresa e competência. A guarda é consultada separadamente. (`app/folha/export.py:668-686`; `app/ponto/services/fechamento.py:1867-1889,1932-1944`)

Há registro de pagamento externo da competência 10 pelas empresas 2, 3 e 4 e de competência 11 exportada em outro contexto. A correspondência dessas empresas com a população do custo está [nao verificado]. (`app/docs/CORTES.md:617,718`; `app/docs/PROMPTS.md:2967`)

## 5. Bloqueio da F3 — alcance literal do `!`

**Os quatro sítios adicionais estão fora do aval demonstrado.**

O `!` de 10/12 diz:

> ! motor LIVRE no escopo de cada obra sob 4 invariantes (a) sem juiz novo (b) sem default fora do juiz nem data civil (sem dia = nao sei) (c) L-031/L-032/CLT 58 par.1, indenizacao SO pela flag (d) DIFF sombra + opus final.

`app/docs/PROMPTS.md:3700`. O complemento posterior da L-031 decide o batido a menor independentemente da flag (`app/docs/LEIS.md:80`).

O corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 delimita o objeto:

> todo sitio do motor que decide quanto do intervalo nao batido ou pre-assinalado sai do dia, e quem decide hoje

E estabelece a condição de pronto:

> motor com zero derivacao propria da pausa (contagem do mapa antes e depois)

`app/docs/CORTES.md:767`.

A LEI-AKITA 9 determina:

> ESCOPO DO AVAL E' LITERAL. Aval condicional que nao fecha na condicao = PAROU com o numero.

`CLAUDE.md:31-32`.

### Correspondência entre a entrega x_4 e a main

| Sítio referido em x_4 | Sítio na main | Decisão exercida |
|---:|---:|---|
| 1758 | `motor_calculo_v2.py:1749` | L-084 pelas pontas do par cru |
| 1799 | `motor_calculo_v2.py:1790` | L-084 pelas bordas do dia |
| 2285 | `motor_calculo_v2.py:2241` | L-084 na pontualidade |
| 3855 | `motor_calculo_v2.py:3851-3856` | Releitura da janela para pontualidade no 12x36 com escala |

A autoridade `_cadastro_nao_descreve` já existe em `app/ponto/motor_calculo_v2.py:2186-2202`. Os quatro sítios exercem julgamento de janela e pontualidade. A decisão financeira da pausa ocorre posteriormente, nos sítios objeto da refatoração. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`)

O corte específico da L-084 manda perguntar ao juiz único, conservar o resultado da main e encaminhar o dia a Cadastro × Realidade. (`app/docs/PROMPTS.md:3996`)

## 6. É possível cumprir o contrato sem tocar esses sítios?

**Sim, quanto ao núcleo determinável da fatia 2.** A janela estabelece os limites que os cálculos financeiros da pausa recebem. A migração desses cálculos pode consumir a decisão do juiz preservando as chamadas vigentes da janela e da pontualidade. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`; `app/docs/CORTES.md:767`)

O que se perde é a garantia adicional de executar uma única vez o predicado L-084. Suas chamadas atuais recebem contextos distintos, inclusive o par cru e as bordas do dia. A equivalência financeira de uma eventual unificação dessas chamadas está [nao verificado]. (`app/ponto/motor_calculo_v2.py:1749,1790,2226-2241`)

### De onde nasceu o RED?

O c71 já apontava «julgamento do dia repetido». (`app/docs/RELATO.md:10333,10340`)

O contrato x_2 exige uma decisão por pausa. O despacho x_5 especifica quatro derivações financeiras a retirar e limita expressamente os sítios do motor. (`x_2_contrato_f2.md:269-275`; `x_5_brief_f3.md:7-13,17`)

A entrega x_4 distingue dois testes: [nao verificado]

- B2, decisão financeira única, linha 323.
- B2, julgamento L-084 único, inclusive negativo, linha 330. (`x_4_entrega_f3.md:61-62`)

**O contador específico de avaliação única da L-084 é uma exigência adicional da volta.** A preocupação com julgamento repetido preexistia. O conteúdo integral da fixture B2 original do c71 está [nao verificado].

Os testes funcionais do c71, a decisão financeira única da pausa e a conservação integral da L-084 continuam exigidos. (`app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3996`)

## 7. Ordem única do próximo passo

1. **Construir já:** fechar a leitura única da pausa nos quatro sítios financeiros autorizados, preservar os valores da main nas classes pendentes e concluir o consumo pelo oráculo. A integração entregue e a identidade financeira ainda estão [nao verificado]. (`x_5_brief_f3.md:7-13`; `x_4_entrega_f3.md:5-9`)

2. **Ronald, pergunta A:** nos 365 dias expostos de jornada aberta, conservar os créditos atuais e encaminhar conflitos ao DP ou recompor a parte fechada? A recomposição medida cobre 338 dias e deixa 27 sem projeção completa. (`x_1_custo.txt:28-29,80-81,132-133`)

3. **Ronald, pergunta B:** nos 2.853 dias com duração sem horário, descontar primeiro da base HE e do diurno ou ratear? O rateio reduz adicionalmente 103.041,6 minutos de adicional noturno exportável frente à primeira opção. (`x_1_custo.txt:239-241,409-411,570-572`)

4. **Deixar registrada a lacuna C**, conforme o MENOS-E-MAIS e o zero informado no x_3. (`CLAUDE.md:233-239`; `x_3_brief_f2.md:120-124`)

5. **Conferir antes do pouso:** REDs, sete casos do c71, identidade L-084, consumo pelo oráculo e DIFF por rubrica e dono nas competências 10, 11 e 12. Caso permaneça como objetivo a execução única da L-084, pedir `!` específico para os quatro sítios adicionais. (`app/docs/CORTES.md:767`; `CLAUDE.md:189-192`)

**Resultado:** duas perguntas financeiras abertas. O núcleo determinável pode prosseguir dentro do aval vigente. A certificação da entrega permanece [nao verificado].

_4647 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
