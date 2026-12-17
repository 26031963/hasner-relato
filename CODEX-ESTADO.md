# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 17:32** · publicado em **17/12/2026 17:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 17:32 · sessao dc7cbd342717 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/ponto/motor_calculo_v2.py:2122

O diff está pronto nos três arquivos do brief. `_intervalos_da_jornada` soma em segundos as pontas efetivas dos pares do dia da jornada, incluindo o trecho R3. Até 240 min, a duração cadastrada sem pausa batida gera desconto e indenização zero. Acima do limite, o cadastro abastece um único saldo diário, rateado pelos minutos disponíveis em cada par. [app/ponto/motor_calculo_v2.py:2120] [app/ponto/motor_calculo_v2.py:2128] [app/ponto/motor_calculo_v2.py:2148] [app/ponto/motor_calculo_v2.py:2905]

**LEI-AKITA padrao=Single Writer Principle**. A decisão fica no escritor das medidas diárias de intervalo. [app/ponto/motor_calculo_v2.py:2106]

### Valores que mudaram

T = trabalho, D = desconto, I = indenização. Valores em minutos.

| Caso | Base c55 T/D/I | Entrega T/D/I |
|---|---:|---:|
| 240 min, flag `False` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 180/60/0 | 240/0/0 | [nao verificado]
| 240 min, flag `True` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 240/0/60 | 240/0/0 | [nao verificado]
| B-I27c, 60 declarados, execução isolada do motor [teste:4279](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_o280_bateria_da_lei.py:4279) | 90/60/0 | 150/0/0 | [nao verificado]
| Dois pares de 120 min [teste:104](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:104) | 180/60/0 | 240/0/0 | [nao verificado]
| 260 min brutos, 240 efetivos [teste:120](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:120) | 180/60/0 | 240/0/0 | [nao verificado]
| Controle c55 de 210 min, par fechado e trecho R3 [teste:133](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:133) | 150/60/0 | 210/0/0 | [nao verificado]

No controle R3 de 210 min, o par passa de 0 para 30 min trabalhados e a cauda de 150 para 180. Acrescentei um dia de 280 min para manter a prova do rateio de 30/30 min. Os controles de 241 min, 240 min e 1 segundo, dois pares somando 241 min e janela posicionada em 240 min passaram nos dois lados. [app/ponto/tests/test_intervalo_pre_assinalado.py:54] [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

**Verificação local.** `git diff --check` e compilação em memória dos três arquivos passaram. Com substitutos em memória para Django e ORM, os 19 testes tiveram cinco falhas de asserção na base e passaram na entrega. A execução isolada do B-I27c mediu 90/60/0 e 150/0/0. O runner oficial parou no import de `django.core`. A suíte oficial e o B-I27c integrado ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [app/ponto/tests/test_o280_bateria_da_lei.py:4279] [nao verificado]

### Mutantes

Cada bloco passou separadamente em `git apply --check` a partir da raiz da cópia. As falhas abaixo foram observadas na execução isolada. [app/ponto/motor_calculo_v2.py:2106] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [nao verificado]

**C56 — limite exclusivo.** Em 240 min, volta a descontar 60 com flag `False` e a indenizar 60 com flag `True`. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) < 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — limite por par.** No dia de 120 + 121 min, o trabalho sobe de 181 para 241 e o desconto cai a zero. [app/ponto/tests/test_intervalo_pre_assinalado.py:104]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and max(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — batidas brutas.** Usa 260 min no limiar e derruba o trabalho de 240 para 180 min. [app/ponto/tests/test_intervalo_pre_assinalado.py:120]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,4 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        segundos_brutos = sum(max(0, (s - e).total_seconds()) for e, s, _, _ in pares)
+        dia_curto_sem_batida = not tem_batida and por_duracao and segundos_brutos <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — regra estendida ao intervalo com horário.** No par 09:00–13:00, apaga o desconto de 60 e eleva o trabalho de 180 para 240. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and sum(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — segundos truncados.** Em 240 min e 1 segundo, apaga o desconto de 60. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) // 60 <= 240
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — corte removido.** Reproduz as cinco falhas da base e devolve 90/60/0 ao motor isolado no B-I27c. [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:120] [app/ponto/tests/test_intervalo_pre_assinalado.py:133] [app/ponto/tests/test_o280_bateria_da_lei.py:4279]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = False
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C55 — saldo novo no R3.** No dia de 280 min, muda o rateio de 30/30 para 30/60. No dia de 210 min, o leitor passa de uma para duas chamadas. [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2966,3 +2966,3 @@
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[_d_a])
+                next(medidas_por_dia[_d_a])
                 try:
```

**C55 — pausa posicional ignorada.** O primeiro par cai de 120 para 60 min trabalhados e a cauda perde 10 min de indenização. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2887,4 +2887,2 @@
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[_d_a] = {pausa[1]: (pausa,)}
                     else:
```

**C55 — flag forçada.** A jornada de 720 min troca T/D/I de 660/60/0 para 720/0/60. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2110,2 +2110,3 @@
                     for _, _, janela, intervalos in pares]
+        indenizavel = True
         pausas_posicionais = pausas_posicionais or {}
```

**C55 — tolerância no déficit.** Zera a indenização de 10 min na cauda. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,2 +2151,4 @@
         )
+        if tem_batida and 0 < suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = indenizado = 0
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
```

**C55 — indenização no primeiro vão.** Muda a distribuição de 0/0/30 para 0/30/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:262]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2153,3 +2153,3 @@
         # Sem vão reconhecido, o maior par fechado carrega a rubrica, como nos controles de dobra.
-        portador = max((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
+        portador = min((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
                        default=max(range(len(pares)), key=lambda i: pares[i][2][1] - pares[i][2][0]))
```

**C55 — pausa batida apagada no par curto.** Troca T/D de 270/60 para 330/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:228]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2141,2 +2141,4 @@
             desconto_base = self._intra_real(pausas_na_base) + sem_horario_na_base
+            if dentro and segundos <= 360 * 60:
+                desconto = desconto_base = 0
             sem_batida = desconto if descontar_cadastro else 0
```

**C55 — duração declarada ignorada.** Troca T/D de 660/60 para 720/0 com flag `False`. [app/ponto/tests/test_intervalo_pre_assinalado.py:70]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2123,3 +2123,3 @@
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
-        saldo_sem_horario = cadastrado if descontar_cadastro and por_duracao else 0
+        saldo_sem_horario = 0
         medidas = []
```

**C55 — janela posicionada ignorada.** Troca T/D de 660/60 para 720/0 no par de 12 h. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2132,3 +2132,3 @@
             bruto += bruto_base
-            pausas = self._intervalos_na_janela(e, s, janelas) if descontar_cadastro else dentro
+            pausas = () if descontar_cadastro else dentro
             pausas_na_base = pausas if fim_base == s else self._intervalos_na_janela(e, fim_base, pausas)
```

## 17/12 17:31 · sessao 885d96cd7c87 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs, os oito mutantes e a suite | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:263

- **B1.** A REGEN publica a chave quando o escritor processou o mensal e o gravado contém previstos, abonados e realizados. R7 induz a falha na primeira leitura e cobra os três campos após o commit. `app/ponto/portas/regen_exportada.py:291` · `app/chamados/tests/test_o317_b1_lavra_unica.py:263`
- **B2.** Mantive o evento e o JSON do pedido durável com a chave já lavrada. A etapa financeira dá a chave coincidente por atendida e segue para a lavra quando a empresa ou a competência muda. A reconciliação do evento segue em ambos os casos. R5 mede quando a vizinha lavra e quando seu pedido recebe baixa. R8 cobra a pergunta com uma só lavra e, em outro caso, a lavra na competência relida após a mudança de corte. `app/ponto/portas/celula.py:1516` · `app/ponto/services/fechamento.py:717` · `app/chamados/reconciliador.py:1591` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`
- **B3.** Os testes distinguem pré-condições com `fixture:` e identificam o defeito pelo número do RED. R9 passa à porta da batida a mesma instância que saiu do par. `app/chamados/tests/test_o317_b1_lavra_unica.py:83` · `app/chamados/tests/test_o317_b1_lavra_unica.py:352`

O passivo chama a REGEN. Os sinais de escala e o cadastro futuro também entram pela porta de célula. O consumidor de célula é o chamador localizado que passa `pedido_regen` ao escritor mensal. O POST de recálculo chama o mesmo escritor com os parâmetros usuais. `app/chamados/services/passivo_validado.py:543` · `app/escala/signals.py:73` · `app/ponto/services/cadastro_futuro.py:65` · `app/chamados/reconciliador.py:1650` · `app/ponto/views.py:1276`

Conferi sintaxe, mensagens das asserções, trechos isolados da regra e `git apply --check` dos oito blocos. Execução em PostgreSQL, motivo observado do RED na B2, morte dos mutantes, suíte e efeito em produção [nao verificado]. [nao verificado]

LEI-AKITA padrao=Single Writer Principle · origem=`app/chamados/services/passivo_validado.py:515` · testemunha=`app/ponto/portas/regen_exportada.py:291` · RED=`app/chamados/tests/test_o317_b1_lavra_unica.py:128`

### Mutantes independentes

**a — R1, R2 e R3.** A batida volta a pedir a lavra coberta, podendo repetir as escritas, apagar o retrato ou abrir outra Pauta. `app/chamados/tests/test_o317_b1_lavra_unica.py:128` · `app/chamados/tests/test_o317_b1_lavra_unica.py:136` · `app/chamados/tests/test_o317_b1_lavra_unica.py:144`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -271,10 +271,8 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
-        opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
-                              dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
+                              dias_da_jornada=tuple(sorted(dias)), serializar=True)
 
 
 # ------------------------------------------------------------------ E3 PORTA (E3-BATIDA-PORTA)
```

**b — R5 direto e R8.** A célula perde a chave do par e volta a pedir o mensal coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -267,7 +267,7 @@
     with transaction.atomic():
         _n = 0
         pedidos_duraveis = []
-        despacho = ({'lavras_regen': lavras_regen, 'pedidos_duraveis': pedidos_duraveis}
+        despacho = ({'lavras_regen': set(), 'pedidos_duraveis': pedidos_duraveis}
                     if lavras_regen is not None else {})
         for _ec, _de, _ate in _plano:
             # O HORIZONTE (estender a regeneracao ate o fim da competencia atual) e do vinculo ATIVO, como era:
```

**c — R4.** O hash igual impede publicar a chave e deixa a lavra repetir. `app/chamados/tests/test_o317_b1_lavra_unica.py:161`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,7 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
+        if (lavras_regen is not None and lavrados and _h_antes != _h_depois and _depois
                 and all(_depois[campo] is not None for campo in (
                     'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
                 ))):
```

**d — R5 direto e durável.** Filtrar só por empresa e colaborador cala a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1531,7 +1531,8 @@
         chave = chaves_por_dia[cel.data]
         # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+                                                  if any(k[:2] == chave[:2] for k in lavras_regen or ())
+                                                  else pedido))
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2202,7 +2202,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if any(k[:2] == (atual.empresa_id, colaborador_id) for k in lavras_regen or ()):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
```

**e — R6.** O conjunto global sobrevive ao rollback e cala a batida seguinte, mesmo em outra instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:256`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,13 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_regen_vazadas = set()
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    lavras_regen = _lavras_regen_vazadas
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -271,7 +275,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_regen_vazadas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**f — R7.** O contador publica a chave com a grade ausente e impede a recuperação no commit. `app/chamados/tests/test_o317_b1_lavra_unica.py:293`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,10 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
-                and all(_depois[campo] is not None for campo in (
-                    'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
-                ))):
+        if lavras_regen is not None and lavrados:
             chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano)
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
```

**g — R8.** Sumir com o evento coberto tira a pergunta do dia e o pedido após a mudança de corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:334` · `app/chamados/tests/test_o317_b1_lavra_unica.py:350`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1529,9 +1529,9 @@
                      for (mes, ano), dia in representante.items()}
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
-        # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
-        emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+        if lavras_regen and chave in lavras_regen:
+            continue
+        emitir_evento_celula(cel, pedido_recalculo=pedido)
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

**h — R9.** O atributo fica na instância marcada e cala a próxima batida dessa instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:368`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -258,8 +258,6 @@
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
                 restaurar.callback(setattr, colab, '_lavras_regen_do_plantio', colab._lavras_regen_do_plantio)
-            else:
-                restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
 
```

## 17/12 17:30 · sessao d5aacae40baf · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:1136

1. **Os dois `test_I23_*`** falhavam porque o recorte da k5 suprimia a linha `I23`. Ambos exigem exatamente uma linha antes de conferir a contagem. Restaurei da base o bloco que começa em `I4b`, incluindo `I23`. Mantive `I5f` como violação, `I5g` como informativo e fiz `I5a` contar o recorte de cobrança de `I5f`. A cronologia desconhecida fica no dry. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306` `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/chamados/management/commands/auditar_invariantes_chamados.py:718` `app/chamados/management/commands/auditar_invariantes_chamados.py:1136`
2. **`test_MORDE_sem_catch_recusa_crua_nas_tres_portas`** falhava na busca da âncora. Atualizei o mutante para remover somente `UniversoMudouSobATrava` do `except` de três tipos. A asserção continua exigindo a exceção crua nas três portas. Reproduzi a falha da âncora antiga e recompilei a atual com o helper do selo. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:298` `app/chamados/services/disputa_emissao.py:1423`
3. **`test_MORDE_abrir` e `test_abrir_assegura_toda_saida_com_o_dia_do_ponto`** falhavam porque o juiz AST reconhecia a recusa do dono desligado, mas ainda exigia dia da recusa da canônica encerrada pelo desligamento. O selo agora admite a tupla sem linha sob essas duas guardas explícitas. Uma saída com linha continua exigindo o dia do juiz. Rodei os dois métodos isolados do Django. Ambos reproduziram o RED na k5, passaram na cópia e falharam com os dois mutantes de contrato abaixo. `app/chamados/models.py:3503` `app/chamados/models.py:3581` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`
4. **`test_RED_repasse_recusa_so_as_identidades_encerradas`** tinha erro de fixture. A abertura dispara a relavra. Sem adesão anterior, o cartório pode carimbar `nunca_bateu`, e a tela exclui a célula antes de chamar o agrupador. A fixture agora grava um par fechado antes dos dois dias testados, mantém a relavra real e reserva a emissão para o repasse da tela. O teste também exige a trilha com motivo `identidades_recusadas`. `app/chamados/signals.py:233` `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1515` `app/chamados/services/disputa_emissao.py:825` `app/chamados/services/acoes_disputa.py:226` `app/chamados/tests/test_desligado_porta_do_chamado.py:294` `app/chamados/tests/test_desligado_porta_do_chamado.py:365`

Conferi o `git diff --numstat 35ae89c42` arquivo a arquivo. São 105 caminhos, com alteração nesta volta em quatro. O auditor ficou em `+14/-4` contra a base, e o bloco restaurado coincide com ela linha a linha. O `git diff --check` da volta passou. Contra a base da obra, ele ainda aponta uma linha vazia no fim de arquivo que já vinha da k5. `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/colaboradores/tests/test_desligar_guards.py:68`

Os quatro casos com banco e a suíte integral ficam **[nao verificado]**. Os blocos abaixo passaram individualmente em `git apply --check` na raiz da cópia. A certificação da suíte e dos REDs fica com o Code e o opus verificador. [nao verificado]

### Mutantes da k5 refeitos

**Retirar a captura da mudança de universo.** Caem os três `test_RED_recusa_*` do agrupador e das telas de iniciar e cobrar quando a exceção escapa. Execução integrada **[nao verificado]**. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:289`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1421,5 +1421,5 @@
             return disputa
 
-    except (UniversoMudouSobATrava, RepasseDeDesligado, RepasseSemPerguntas) as exc:
+    except (RepasseDeDesligado, RepasseSemPerguntas) as exc:
         # Fora do atomic: o savepoint do repasse ja foi desfeito; o ato externo do chamador pode seguir.
         from core.observ import evento
```

**Devolver a linha antes do contrato.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por retorno anterior à validação. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3469,4 +3469,5 @@
             if linha is None and not criada and dia is None:
                 return None, False, None
+            return linha, criada, dia
             contrato_de_saida(linha, dia)
         return linha, criada, dia
```

### Mutantes adicionais

**Cura 1. Retirar a publicação de `I23`.** Caem `test_I23_nao_conta_a_REABERTURA_dentro_do_minuto` e `test_I23_conta_a_REABERTURA_adiantada` pela ausência da linha. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306`

```diff
diff --git a/app/chamados/management/commands/auditar_invariantes_chamados.py b/app/chamados/management/commands/auditar_invariantes_chamados.py
--- a/app/chamados/management/commands/auditar_invariantes_chamados.py
+++ b/app/chamados/management/commands/auditar_invariantes_chamados.py
@@ -1134,6 +1134,4 @@
                    & ~Exists(_ato_posterior_i23))))
         )
-        add('I23', 'Compensacao/SILENCIO (ato ou carimbo) > agora + 1 min',
-            PD.objects.filter(pk__in=_atos_i23.values('pergunta_id')).order_by('pk'))
         add('I19', 'pendencia_admin aberta e SEM recusa_motivo (sem dono)',
             PD.objects.exclude(pendencia_admin='').filter(recusa_motivo=''))
```

**Cura 3. Trocar a guarda do desligamento por materialização genérica.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por saída sem linha fora da recusa declarada. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3579,5 +3579,5 @@
                 ex = _canonica(_linhas_do_fato) if _linhas_do_fato else None
                 if ex is not None:
-                    if ex.encerrada_no_desligamento():
+                    if ex.materializada_em is not None:
                         return None, False, None
                     # Volta 15b (aval E1-RETRATADA-NAO-E-FATO): a canonica que o fecho de X elegeu e sobre episodio
```

**Cura 4. Retirar a recusa que desfaz o repasse vazio.** Cai `test_RED_repasse_recusa_so_as_identidades_encerradas` na exigência de aviso quando todas as identidades foram recusadas. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_desligado_porta_do_chamado.py:361` `app/chamados/services/disputa_emissao.py:1399`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1397,6 +1397,4 @@
             pendentes = perguntar_entradas_pendentes(
                 disputa, motivos_atualizados, identidades_recusadas=identidades_recusadas)
-            if (tentativas or identidades_recusadas) and not (any(tentativas) or pendentes):
-                raise RepasseSemPerguntas(MENSAGEM_RECUSA_REPASSE)
             # HX-ATA-NAO-SABE no AUTO-FECHO (30/08, corte Ronald): a resolucao abaixo
             # AFIRMA 'o juiz da jornada nao aponta marco faltante'. Quando o silencio
```

## 17/12 17:28 · sessao e7d5aea01e38 · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: revisão final do Opus para a B8 | onde: CLAUDE.md:173

## BLOQUEIO

**O bloqueio de `x_10` está encerrado.** `x_11` registra o teste da B8 executado sobre a B7 pela porta real. O helper chama `call_command`, e o diff de produção entre B7 e B8 acrescenta apenas a guarda de `minutos_previstos`. A rodada executou 30 testes e registrou as quatro falhas esperadas. `x_11_red_na_base_b7.txt:1` · `x_11_red_na_base_b7.txt:60` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:79` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`

- **A, falha da grade.** Cai no `assertIn` da linha 164, que exige a mensagem nominal para `col2`. A saída da B7 confirma o defeito de `x_7`: duas Pautas escritas, `sem_devido=0` e a filha de `col2` com `pago 60 -> devido None`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:164` · `x_11_red_na_base_b7.txt:24`
- **B, grade sem células.** Os três `subTest`, com pago `60`, `None` e `0`, chegam ao mesmo `assertIn` da linha 191 e falham pela ausência da mensagem nominal. Com `60`, a B7 escreve a Pauta parcial. Com `None` e `0`, ainda aponta diferença em `inconsistencias` e reencontra a Pauta criada na primeira iteração. Os três pagamentos estão cobertos e cada rodada exige `sem_devido=1` e nenhuma Pauta. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:185` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:191` · `x_11_red_na_base_b7.txt:33` · `x_11_red_na_base_b7.txt:42` · `x_11_red_na_base_b7.txt:51`
- **C, previsto zero válido.** O controle passa na B7 e cai com o mutante que troca `is None` por teste de falsidade. A asserção exige a filha `pago 60 -> devido 0`. A candidata registra 179 testes verdes. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:209` · `x_11_red_na_base_b7.txt:60` · `x_9_red.txt:1` · `x_9_red.txt:13`

A guarda da B8 exclui a pessoa antes de montar o plano, tanto em dry quanto em escrita. O ramo de falha da grade põe os cinco campos em `None` juntos. Os outros campos comparados recebem valores da apuração. A antiga recusa integral por ausência constava do comando e do teste. Nos cortes e avais pertinentes, a exigência é proteger o gravado, respeitar a lista fechada e levar ao DP os dois números apuráveis. Ordem de recusar o lote inteiro por ausência de apuração [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1346` · `x_1_diff.patch:1` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:188` · `app/docs/PROMPTS.md:1896` · `app/docs/CORTES.md:694`

Os blobs locais do comando e do teste batem com os índices dos diffs fornecidos. A identidade Git integral da cópia e a cronologia da primeira execução do RED [nao verificado]. `x_1_diff.patch:1` · `x_11_red_na_base_b7.txt:3` [nao verificado]

## FILA

**5 itens**, conforme `x_10_laudo_b8.md:1`.

## 17/12 17:24 · sessao 08b6d8a11005 · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: verde | proximo: registrar a regra no contrato e marcar a linha lei como RESPONDIDA | onde: x_aval_corrigido.txt:5 [nao verificado]

1. **C2.** A precisão resolve a divergência sem ampliar o literal. O aval preserva os minutos trabalhados que o motor apura. O C2 calcula uma média diagnóstica dos dias fechados e alinhados, usando a entrada e a saída reconhecidas pelo juiz menos o intervalo devolvido por ele. Um dia elegível de 240 min com 60 min cadastrados contribui com 180 min para essa média. `x_aval.txt:1` · `x_aval_corrigido.txt:3` · `app/escala/services/cadastro_realidade.py:301` · `app/ponto/juiz_batida.py:407`

   **Dinheiro e folha.** Nos leitores conferidos, o C2 gera um aviso de revisão do cadastro. O `DiaPago` recebe os períodos do motor, a exportação lê os fechamentos e a contagem de dias trabalhados para DSR usa o dia da jornada dos períodos apurados. `app/escala/services/cadastro_realidade.py:752` · `app/ponto/services/fechamento.py:1428` · `app/ponto/services/dia_pago.py:202` · `app/folha/export.py:898` · `app/ponto/motor_calculo_v2.py:2872`

   **Contagem operacional.** Sim, por causa no vigia. A assinatura C2 vem sem data e fica fora de `dias_na_lista`, mas pode pôr o colaborador na lista geral. Para um dia elegível com célula, sem porta e sem pergunta viva, isso pode trocar a causa `e` pela `d`. O contador da causa muda. O total `fio_morto_alcance` soma o dia nos dois casos. `app/escala/services/cadastro_realidade.py:316` · `app/escala/services/cadastro_realidade.py:1297` · `app/chamados/services/vigia_fio.py:198` · `app/chamados/services/vigia_fio.py:686` · `app/chamados/services/vigia_fio.py:704`

2. **Limiar.** Está claro. Somam-se os pares pelas pontas efetivas antes do desconto. Com 240 min, contam 240. Com 241 min e 60 min cadastrados, contam 181, com um só desconto no dia. Como nota para o contrato, explicitar que “mesmo dia” é o **dia da jornada** e escrever um caso de borda em que as batidas brutas passam de 240, mas as pontas efetivas dão 240. Vale fixar nesse caso que a comparação usa a duração sem truncar os segundos, como faz o motor. `x_aval_corrigido.txt:2` · `app/docs/LEIS.md:119` · `app/ponto/motor_calculo_v2.py:2742` · `app/ponto/motor_calculo_v2.py:3514` · `app/ponto/motor_calculo_v2.py:3530`

3. **Regras vivas.** Não encontrei contradição no material conferido. O corte específico qualifica o “sempre” da L-032 para duração sem horário até 4 h sem pausa batida. A pausa com horário e a indenização seguem a L-032 e a L-031. O registro da obra documenta o `!` do motor no seu escopo, e a L-110 pede os casos pela regra antes do código. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:138` · `app/docs/BACKLOG.md:2900` · `CLAUDE.md:31` · `CLAUDE.md:119` · `.claude/skills/paradas-e-avais/SKILL.md:40`

Produção, equivalência com a `main` e efetivação dos registros no contrato, na linha `lei:` e no BACKLOG [nao verificado].

## 17/12 17:21 · sessao a926f6c5009e · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: comprovar o RED pela porta real na base B7 e registrar o controle de zero | onde: app/docs/PROMPTS.md:3225

## BLOQUEIO

**Falta a prova do RED na base pela porta real.** O corte exige a falha na asserção esperada no HEAD e a morte do mutante. O aval da obra também exige RED pela porta real antes da cura. `x_9` registra 179 testes verdes na candidata e falhas com mutantes. `x_3` registra A e B vermelhos em `_medir` isolado. A execução de A e B via `call_command` na base B7, a ordem RED antes da cura e a correspondência Git entre esta cópia e o diff contra a `main` ficam [nao verificado]. A cópia veio sem metadados Git. O bloqueio é de aceite da prova. `app/docs/PROMPTS.md:3224` · `app/docs/PROMPTS.md:3225` · `app/docs/CORTES.md:694` · `x_3_entrega.md:7` · `x_9_red.txt:1`

## Verificação do código

- **0. O bloqueio de `x_7` está curado na emissão.** Qualquer exceção que caia no `except` da grade, inclusive `_GradeSemCelula` quando todos os dias dentro do vínculo estão sem célula, põe os cinco campos em `None` juntos. A guarda de `minutos_previstos` roda antes da comparação e tira essa pessoa do plano em dry e em `--escrever`, com pago `60`, `None` ou `0`. Quando a grade responde, os cinco campos recebem somas ou contagens numéricas. Os demais campos comparados são preenchidos pela apuração. `causa_espelho` pode ficar `None` e está fora de `CAMPOS`. `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1241` · `app/ponto/services/fechamento.py:1289` · `app/ponto/services/fechamento.py:1306` · `app/ponto/services/fechamento.py:1323` · `app/ponto/services/fechamento.py:1346` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`
- **1 e 2. A chamada do devido usa o motor em memória.** `calcular_devido=True` pula o retorno direto do mensal guardado. A instância destacada recebe as cifras apuradas antes do recorte, portanto os 24 campos candidatos comparam gravado e apurado. `_NAO_NUMERO` exclui só `mes` e `ano`. Com `somente_leitura=True` e `lavrar_dias_pagos=False`, a chamada pula a escrita do mensal, a lavra de `DiaPago`, a Pauta automática e a trilha da guarda escritora. A emissão explícita vem depois e grava o JSON, a Pauta, sua trilha e o contador. Log, cache e alcance do hash estão na fila abaixo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:40` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:120` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159` · `app/ponto/services/fechamento.py:629` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1139` · `app/ponto/services/fechamento.py:1356` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/fechamento.py:1539` · `app/pautas/services.py:203`
- **3. A recusa integral por ausência era contrato do comando e do teste.** Os registros pertinentes exigem lista fechada, proteção do gravado e dois números quando houver diferença apurável. A ordem de parar fora da faixa em `LEI-H12H06-B-A` trata da faixa medida daquele ato. Ordem de recusar o lote por ausência de apuração [nao verificado]. O brief B8 manda identificar e contar `sem_devido` e seguir. PK inexistente ainda interrompe a medição. `x_1_diff.patch:1` · `x_2_brief.md:17` · `app/docs/CORTES.md:694` · `app/docs/PROMPTS.md:1896` · `app/docs/PROMPTS.md:3913` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:161` · `app/docs/LEIS.md:188` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`
- **4. `propagar_falha=True` sobe a exceção que chega ao `except` externo como `RuntimeError`, com PK, competência e causa original.** Erro que escape antes do `try`, por exemplo em `apurar_por_fatia`, sobe no tipo original. Os dois interrompem `_medir` antes do JSON e da primeira Pauta, mesmo com uma pessoa anterior já medida. A falha capturada no bloco da grade chega como `sem_devido`. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1073` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`
- **5. A cifra muda o diagnóstico e o plano do JSON.** A identidade continua sendo cabeça não cancelada, inclusive feita pelo DP, na âncora empresa/competência com marca e `col<pk> AAAA-MM`. Se as filhas renderizadas diferem, dry e escrita avisam e somam `ja_divergente`, sem duplicar. Se houve convergência ao pago, a cabeça antiga também é avisada. Em `sem_devido` sai só o motivo da ausência. `--reverter` valida marca e schema, usa os PKs do JSON, pula as feitas e cancela pela porta da Pauta. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:175` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:195` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:234` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:253` · `app/pautas/services.py:311`
- **6. O texto explica ao DP a origem das duas cifras.** A cabeça identifica o gravado conferido naquele ato, chama o devido de cálculo de hoje e pede conferência no Domínio. As filhas mostram os valores por rubrica. A fórmula e a causa do delta ficam fora do texto. A sonda contou **435 diferenças em 761 pessoas** e **28 fora do universo**. Volume de Pautas emitidas e contagem de `sem_devido` após a guarda B8 [nao verificado]. O comando exige `--colabs`, faz dry por padrão e só emite com `--escrever` e arquivo novo de `--reversao`. Está em `FORA_DE_PIPELINE`. Chamador por cron ou UI [nao verificado]. `x_6_medida_da_09.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:53` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:64` · `app/pautas/services.py:113` · `app/config/crons.py:825` · `app/config/crons.py:913`
- **7. Motivos esperados dos REDs pela leitura do diff.** Contra a `main` fornecida, `123 → 0` cai no autoespelho `123 → 123`, a ausência cai na antiga recusa integral e o `ValueError` de `_forma_da_leitura` cai na recusa por falta de resposta, perdendo a causa. Contra B7, A cai porque a grade que lança ainda deixa o devido parcial entrar no plano. B cai porque falta a classificação nominal para pago `60`, `None` e `0`. C é controle verde em B7 e cai com a guarda por falsidade. O teste substituído perdeu a garantia de lote inteiro sem JSON nem Pautas para ausência legítima, conforme o novo contrato. O teste de exceção repõe essa garantia para falha técnica externa com uma pessoa. `x_1_diff.patch:1` · `x_3_entrega.md:7` · `x_9_red.txt:1` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:110` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:138` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:177` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:258` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271`

## FILA

1. **Log e cache herdados da apuração B7.** Mesmo em dry, os ramos de batida sem vínculo e folga sem escala podem escrever `INFO` em `/app/logs/ponto.log`. O catálogo pode preencher `_CACHE` no processo e a partição de folgas usa cache local. Emissão efetiva de log ou escrita em cache persistente na rodada real [nao verificado]. `app/ponto/services/fechamento.py:1057` · `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1225` · `app/ponto/catalogo/ausencias.py:267` · `app/config/settings/saas.py:160` · `app/config/settings/saas.py:181`
2. **Alcance da prova do gravado.** O hash usa 12 caracteres de MD5 do mensal, exclui identidade e carimbos e deixa `DiaPago` fora. As fixtures comparam todas as colunas ORM das duas tabelas. Igualdade byte a byte do gravado da 09 real [nao verificado]. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:62` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:148`
3. **Comparador herdado.** `_diferente` converte `Decimal` e `float` para `float` e exige delta absoluto estritamente maior que `0.015` na unidade do campo, com representação binária na fronteira. Ausente, `None`, vazio e zero podem se igualar. Se a conversão falha com `TypeError` ou `ValueError`, usa `(a or None) != (b or None)`. `NaN` convertido dá falso no teste de diferença. O aviso de Pauta antiga compara texto, com até quatro casas para `float` e `Decimal`. `app/ponto/portas/regen_exportada.py:342` · `app/pautas/services.py:105` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:244`
4. **Escrita parcial do lote, herdada.** O `atomic` é por pessoa. Se cair uma escrita posterior ou a conferência final de hash, as Pautas já confirmadas podem ficar com a reversão correspondente. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:182` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:221`
5. **Mordidas que faltam.** O dry de A inverte os argumentos, mas o comando ordena os PKs, então a ordem efetiva é a mesma. O mutante de leitura que falta é manter `somente_leitura=True` e ligar `lavrar_dias_pagos=True`, com controle que alcance a lavra fora da guarda. Retirar `somente_leitura` também troca o retorno para inteiro e derruba o `.get(pk)`. Faltou ainda provar, com um primeiro apurável e erro externo no segundo, que nenhuma Pauta nem reversão saiu. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:157` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1575` · `x_9_red.txt:1`

## 17/12 17:16 · sessao e85b64957a75 · O317 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir o aceite da lavra e preservar o evento de célula, depois comprovar o RED | onde: app/ponto/portas/regen_exportada.py:291

A b2 cumpre parte do redesenho. A coordenação começa em `_trabalhar_o_par`, a chave tem empresa, colaborador, mês e ano, `mudou` continua decidindo a Pauta, e a REGEN conserva a escolha entre despacho direto e pedido durável. A árvore examinada está no diretório do hash informado. A identidade Git da árvore, a comparação com a ref `main` e o efeito em produção ficam [nao verificado]. `app/chamados/services/passivo_validado.py:528` · `app/chamados/services/passivo_validado.py:547` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/portas/celula.py:406`

## BLOQUEIO

1. **O contador aceita uma lavra com a grade incompleta e a b2 suprime a recuperação.** Se `grade_do_fechamento` falhar só na primeira leitura, o escritor grava `None` em previstos, abonados e realizados. Com a diária gravada, ele ainda soma um em `processados`. O retrato consulta a grade de novo e pode preencher o `DiaPago`, enquanto o mensal fica com `None`. A b2 publica a chave e pula o evento que, na base, podia recompor o mensal após a falha transitória. A Pauta própria também fotografa esse mensal incompleto. R3 injeta a falha no evento de batida, justamente depois dessa primeira leitura. `app/ponto/services/fechamento.py:1259` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:494` · `app/ponto/portas/regen_exportada.py:289` · `app/ponto/portas/regen_exportada.py:296` · `app/ponto/services/fechamento.py:2196` · `app/chamados/tests/test_o317_b1_lavra_unica.py:135`

2. **O filtro durável suprime o evento inteiro.** A base emitia um `EventoCelula` com pedido financeiro. O consumidor também usa essa linha para rejuntar, retratar e, pelas datas do lote, fabricar perguntas e decidir HE. A b2 pula o `INSERT` da chave coberta. A criação de uma célula de trabalho tem caminho que só grava a célula e inclui o dia em `_tocadas`. Se esse dia era o representante e nenhum outro emissor o publicou, os efeitos do consumidor para esse dia se perdem. Há ainda uma diferença na troca de CNPJ ou de corte. O consumidor relê a empresa e deriva a competência na hora de consumir. Um pedido eliminado antes do commit perde essa releitura, mesmo se o dia cair em outra chave quando a fila rodar. A ocorrência desses casos em produção está [nao verificado]. `app/ponto/portas/celula.py:343` · `app/ponto/portas/celula.py:381` · `app/ponto/portas/celula.py:1516` · `app/chamados/reconciliador.py:1608` · `app/chamados/reconciliador.py:1648` · `app/chamados/reconciliador.py:1671` · `app/chamados/services/fabrica_da_celula.py:297` · `app/ponto/services/ponta_pequena.py:110` · `app/colaboradores/views.py:1501`

3. **O RED exigido pelo aval tem resultado, mas o motivo de cada falha segue [nao verificado].** O anexo registra 1.085 testes verdes na candidata, sete falhas ao retirar a cura e falhas nos cinco mutantes. A saída raspada traz os nomes dos testes, sem a asserção atingida, os valores observados ou a identificação da base executada. O teste exige primeiro um plantio e uma batida ligada à pergunta. Uma falha nessas pré-condições também sairia como `FAIL`. O aval exige o RED pela porta real e a decisão do laço exige que ele morda a segunda escrita ou a perda do retrato. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:10` · `x_9_red.txt:25` · `app/chamados/tests/test_o317_b1_lavra_unica.py:71` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/docs/CORTES.md:690` · `app/docs/BACKLOG.md:1808`

## Conferência do laço

**1. Chamadores e efeito fora do lote.** O único chamador de produção localizado de `regenerar_em_exportada` é o passivo. Para uma chamada sem o atributo, a REGEN usa o despacho padrão. As entradas de `recalcular_por_evento` ficam assim. `app/chamados/services/passivo_validado.py:543` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/services/fechamento.py:2145`

| Caminho | Prova na cópia |
|---|---|
| Batida de chão, registro humano e regularização | Usam `registrar_batida`. O evento continua serializado. A mudança só alcança a criação que recebe uma instância marcada pelo passivo. `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:274` |
| HE e validação de chamado | Decisão de HE, revogação, folga aceita e resposta validada chamam sem o conjunto. A revogação conserva o recálculo no próprio `atomic`. O consumidor de célula pode perder seu disparo de HE, conforme o bloqueio 2. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` · `app/ponto/services/fechamento.py:2164` |
| Escala, feriado e lavra avulsa de célula | Escala e feriado chegam pelas portas existentes com os valores padrão. A lavra avulsa chama o mensal sem o conjunto. A reavaliação de falta espúria de feriado conserva seu gancho. `app/escala/signals.py:73` · `app/core/signals.py:35` · `app/ponto/services/cadastro_futuro.py:95` · `app/ponto/portas/celula.py:142` · `app/ponto/portas/celula.py:1563` · `app/chamados/signals.py:348` |
| Retratação, exclusão e restauração de batida | Retratação entra por `anotar`, com `criada=False`. Exclusão agenda diretamente. Restauração usa a porta de revisão síncrona. `app/ponto/registro_batida.py:267` · `app/ponto/registro_batida.py:387` · `app/ponto/registro_batida.py:398` · `app/ponto/registro_batida.py:419` · `app/ponto/registro_batida.py:446` |

**2–3. Escritas depois da REGEN e despacho da célula.** Entre a lavra e o commit do par, o caminho mostrado grava retrato, pedidos remanescentes, auditoria, Pauta e contador da Pauta. Outro escritor de Batida, Célula, Pergunta, Chamado ou HE nessa faixa, no `--apply` ordinário, fica [nao verificado]. A cauda da disputa roda fora do `atomic` do par. Com `atomic` externo ela pode rodar antes do commit externo e fechar o chamado-pai, cujo sinal pode rejulgar a célula. O cartório também pode adiar a escrita da ata para depois do commit. Esse é o insumo que a REGEN pode deixar de ver. Quando a nova ata muda e `salvar_e_emitir` agenda sua lavra, o mensal é atualizado por esse outro disparo, que pode apagar o retrato. Mensal permanentemente velho por calar o evento nesse caminho específico fica [nao verificado]. `app/ponto/portas/regen_exportada.py:280` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:478` · `app/chamados/services/passivo_validado.py:547` · `app/pautas/services.py:203` · `app/pautas/services.py:382` · `app/chamados/signals.py:44` · `app/chamados/signals.py:222` · `app/ponto/services/cartorio.py:2428` · `app/ponto/portas/celula.py:1543` · `app/ponto/services/dia_pago.py:393`

Na b2, `apos_julgar` segue `None` na REGEN. Antes, a célula já agendava o mensal pelos dias tocados ou inseria o pedido durável quando havia cobrança viva. Agora o direto recebe o conjunto e o durável adia o mesmo emissor até haver o retorno do escritor, dentro do mesmo `atomic`. As aquisições explícitas mantêm a ordem do diff. O `INSERT` durável passou para depois da lavra. Rejuntar e reavaliar falta espúria continuam no gancho pós-commit. `x_1_diff.patch:1` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:294` · `app/ponto/portas/celula.py:270` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:577` · `app/ponto/portas/celula.py:608` · `app/ponto/services/fechamento.py:2258`

**4–5. Chave, instâncias e rollback.** O direto relê empresa e competência sob trava. Empresa diferente ou competência vizinha escapam do filtro quando o despacho chega ao callback. Dois vínculos em trechos distintos recebem o mesmo conjunto e precedem uma única chamada ao escritor; dias com dois donos são contados como ambíguos. O lote separa colaboradores e competências por par. A rota durável tem a ressalva do bloqueio 2. `app/ponto/services/fechamento.py:2187` · `app/ponto/services/fechamento.py:2254` · `app/ponto/portas/regen_exportada.py:243` · `app/ponto/portas/regen_exportada.py:272` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:534`

O atributo vale por identidade Python. O lote marca as instâncias relidas e os titulares que passa à unidade. Os ramos `hora` e `data_hora` usam `disputa.colaborador`; a irmã reconsultada recebe a mesma `disputa` do chamador. Uma instância nova do mesmo PK fica sem o atributo. Uma recarga que conserva a própria instância conserva o canal. O callback guarda a referência ao conjunto mesmo após o `ExitStack` remover o atributo. Em escopos marcados aninhados, a saída restaura o atributo anterior; cada par recebe seu conjunto. Exceção e recusa desfazem o `atomic` do par, e callbacks de savepoints revertidos caem com eles. A repetição usa outro conjunto e o classificador pula o que já tem registro. R6 cobre transação externa revertida e reaplicação, com a batida seguinte em `self.colab`, uma instância diferente da marcada pelo lote. Prova dinâmica com a **mesma** instância reutilizada ou com dois atos bem-sucedidos aninhados [nao verificado]. `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:433` · `app/chamados/services/passivo_validado.py:449` · `app/chamados/services/passivo_validado.py:533` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1827` · `app/chamados/services/materializacao.py:1989` · `app/ponto/registro_batida.py:255` · `app/ponto/services/fechamento.py:2180` · `app/ponto/services/fechamento.py:2220` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

**6. Sem lavra e dependentes.** Na 09 entregue, a GUARDA veta o escritor e o retrato. Com zero processados, inclusive falha da diária que reverte sua escrita, a chave fica vazia e os pedidos que já existiam seguem suas rotas. Se a exceção sobe pela REGEN, o par volta. Mensal aprovado ou exportado barra o plantio novo pela F6. Um evento independente ainda pode recalcular cifras preservando o carimbo. O `continue` do filtro pula o escritor, a coleta de `pautas_dp` e `apos_lavra`. A revogação de HE usa `apos_lavra` no ramo síncrono, antes desse filtro. A reversão de célula do `aplicar_col900` usa `pautas_dp` e chega sem o conjunto. O efeito que a b2 remove na chave é a possível Pauta financeira do evento. A Pauta própria do passivo continua no par. `app/ponto/services/fechamento.py:1084` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1463` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:485` · `app/ponto/janelas.py:101` · `app/ponto/registro_batida.py:205` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/services/fechamento.py:2164` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/he.py:549` · `app/ponto/management/commands/aplicar_col900.py:187` · `app/chamados/services/passivo_validado.py:547`

**7. O que cada RED deve acusar.** R1 conta escritas no mensal e na diária até depois do consumidor. R2 cobra o rótulo `retrato` e minutos previstos. R3 cobra a única Pauta após induzir a falha de grade na segunda passagem. R4 conta escritas antes de conferir a chave, com hashes iguais. R5 distingue a lavra vizinha no commit da lavra pelo consumidor e verifica a baixa do pedido durável. R6 cobra rollback, próxima batida e reaplicação, em três etapas. O anexo confirma quais testes ficaram vermelhos, com a asserção exata de cada falha [nao verificado]. Faltaram sobretudo a falha transitória **na primeira** leitura da grade e um mutante que preserve a contagem financeira mas elimine a entrega não financeira do evento. Também falta um mutante que vaze o atributo apenas na instância marcada. O mutante global de R6 alcança até a instância da fixture. `app/chamados/tests/test_o317_b1_lavra_unica.py:84` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208` · `x_9_red.txt:2` · `x_9_red.txt:18`

## FILA

1. **Despachos preexistentes fora do filtro.** A limpeza de julgamento de célula futura pode passar por `salvar_e_emitir` e agendar sem o conjunto. Se o dia pertencer à mesma janela, ainda há caminho para relavrar depois da REGEN. Também há relavra independente pelo cartório adiado e retomada de regularização após fechar disputa. Esses caminhos já existiam. Frequência e efeito no recorte fornecido [nao verificado]. `app/ponto/portas/celula.py:357` · `app/ponto/portas/celula.py:1553` · `app/ponto/portas/celula.py:1789` · `app/ponto/services/cartorio.py:2428` · `app/chamados/signals.py:138`
2. **Travas e relógio preexistentes.** O passivo toma Colaborador no topo. O ramo de cobrança viva pode pedir Empresa depois. O evento serializado e o TXT tomam Empresa primeiro. O `hoje` da regeneração vem do comando, enquanto cartório e escritor mensal ainda têm leituras próprias de tempo. O diff mantém esses pontos. Reprodução de espera circular e virada do dia com efeito no gravado [nao verificado]. `app/chamados/services/passivo_validado.py:432` · `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:270` · `app/ponto/services/fechamento.py:2258` · `app/folha/views.py:135` · `app/chamados/management/commands/materializar_passivo_validado.py:86` · `app/ponto/services/cartorio.py:2405` · `app/ponto/services/fechamento.py:824`
3. **Agrupamento preexistente.** A seleção agrupa por colaborador e competência. Sob trava ela reconfirma a janela e a condição de entrega, mas a foto comparada prescinde do ID da empresa. Uma transferência que preserve essas duas respostas pode passar pela reconferência. Na competência livre, cada batida nova segue com o próprio callback. São limites anteriores ao redesenho. `app/chamados/services/passivo_validado.py:393` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:437` · `app/chamados/services/passivo_validado.py:490` · `app/chamados/services/passivo_validado.py:537` · `app/ponto/registro_batida.py:228`

O diff reaproveita o juiz da janela e o escritor financeiro existentes. O `Single Writer Principle` fica comprovado apenas para os despachos cobertos no caminho feliz. A fatia B1 segue pré-requisito do apply, que também depende de aval. `app/ponto/services/fechamento.py:1918` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/regen_exportada.py:280` · `app/docs/BACKLOG.md:2009`

## 17/12 17:14 · sessao 825f9962dc8a · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a afirmação de que o C2 não conta dia | onde: app/chamados/services/vigia_fio.py:686

1. **O recorte do cálculo cabe no literal.** A preservação dos minutos trabalhados até 240 min e a manutenção do C2 fora da obra são compatíveis com o aval. O C2 desconta a duração cadastrada na média que compara com a jornada declarada. Em um dia elegível de 240 min com 60 min cadastrados, entram 180 min nessa média. Os caminhos conferidos de pagamento, exportação e dias trabalhados usam, respectivamente, os minutos do motor, a classificação da folha e os períodos apurados. `x_aval.txt:1` · `x_aval_corrigido.txt:3` · `app/ponto/juiz_batida.py:407` · `app/escala/services/cadastro_realidade.py:304` · `app/ponto/services/dia_pago.py:202` · `app/folha/fora_da_folha.py:151` · `app/ponto/motor_calculo_v2.py:2872`

   **A divergência está na contagem operacional.** O C2 gera uma assinatura sem data. Ela fica fora de `dias_na_lista`, mas pode ser a única razão de o colaborador aparecer na lista geral. Para um dia elegível sem porta e sem pergunta viva, essa presença pode trocar a causa `e` pela `d` no censo. O total `fio_morto_alcance` soma o dia nos dois casos. A precisão é dizer que o C2 fica fora da apuração de horas e da folha e pode influenciar a contagem de dias por causa no vigia. `x_aval_corrigido.txt:3` · `app/escala/services/cadastro_realidade.py:316` · `app/escala/services/cadastro_realidade.py:1297` · `app/chamados/services/vigia_fio.py:198` · `app/chamados/services/vigia_fio.py:686` · `app/chamados/services/vigia_fio.py:705`

2. **O limiar está claro. A base de medição precisa ser explícita.** Sem pausa batida, 240 min antes do desconto contam como 240. Com 241 min e 60 min cadastrados, contam 181. Falta dizer que o limiar usa o tempo que o motor reconhece pelas pontas efetivas antes do desconto, inclusive quando as batidas brutas e as pontas efetivas ficam em lados diferentes dos 240 min. Vale explicitar a soma dos pares do mesmo dia e um único desconto da duração cadastrada. É nota de implementação. `x_aval_corrigido.txt:2` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:1950` · `app/ponto/motor_calculo_v2.py:2742` · `app/ponto/motor_calculo_v2.py:3514` · `app/ponto/motor_calculo_v2.py:3530`

3. **Além da frase sobre o C2, não encontrei outra contradição normativa no material conferido.** O corte específico qualifica o “sempre” da L-032 para duração sem horário em jornada de até 4 h sem pausa batida. O intervalo com horário segue a L-032, e a indenização segue a L-031. Explicitar a exceção no contrato dá ao construtor o caso esperado antes do código e preserva o escopo literal. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `x_aval_corrigido.txt:4` · `CLAUDE.md:31` · `CLAUDE.md:39` · `.claude/skills/paradas-e-avais/SKILL.md:40`

Ocorrências em produção, equivalência da cópia com a `main`, registro no contrato e marcação `RESPONDIDA` [nao verificado].

## 17/12 17:13 · sessao f0336cbccaca · HJ026-DOMINGO-1712-1705 · verificador · origem=Code

RESUMO: vermelho | proximo: seguir com os dez REDs e localizar o corte; pedir ao Ronald aval literal para a cura | onde: app/docs/CORTES.md:691

1. **A V6 corrige o gabarito dos REDs.** A antecipação integra a mesma jornada e vai à Gestão de HE para decisão. O teto diário de previsto + 4 h vira sinal C9, o limite de 26 h segue cortando e o separador entre pausa e jornada segue a classe. A ampliação está em `x_aval_corrigido.txt:5`, que declara liberada a espera até o pouso. O literal manda fazer os REDs e localizar o corte. `x_aval.txt:1` · `x_aval_corrigido.txt:1–5` · `app/docs/PROMPTS.md:2829` · `app/docs/PROMPTS.md:2852` · `CLAUDE.md:31`

2. **Falta o Ronald liberar a troca para esta fatia.** A opção (c) mantém o teto e lista os pares separados. Na cópia, `parear_turnos` deixa a entrada aberta e a saída órfã, e o leitor atual do C9 exige essa separação. A V6 define o resultado esperado. O encerramento posterior deixou a PAR sem pouso, e o RELATO registra lista ao DP e bateria v3 para as jornadas acima do teto. Frase que falta, se Ronald quiser liberar a cura. `app/docs/PROMPTS.md:1599` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:1453` · `app/ponto/turnos.py:193` · `app/docs/CORTES.md:691` · `app/docs/RELATO.md:15`

   > Para os dez casos da HJ026-DOMINGO, autorizo nesta fatia substituir o corte do teto diário por sinal C9 com o par fechado, mantendo o corte de 26 h e o separador da classe. Vale a opção (c) para os demais casos. A cura fica fora de `ponto/motor_calculo_v2.py` e preserva o gravado da comp 11, inclusive por evento.

3. **Sobra uma segunda divergência, na proteção da comp 11.** O literal proíbe tocar a competência. O corrigido põe DIFF e rito como condições para mexer no gravado. A proibição deve valer também por evento. Na cópia, `recalcular_por_evento` chama o fechamento e a guarda lista só a comp 09. A medição cabe em sombra, em leitura. Exportação da 11, regravação efetiva e envio dos três casos à lista do admin ficam [nao verificado]. `x_aval.txt:1` · `x_aval_corrigido.txt:6–7` · `CLAUDE.md:189` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:124` · `app/docs/CORTES.md:691` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:2195`

## 17/12 17:12 · sessao 25f6fc99513e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: validar os REDs no pareador e no espelho e medir a frota antes de qualquer pouso | onde: app/ponto/turnos.py:1453

## 1. Onde o par se corta

**Confirmado.** Os marcos `21:30 → 05:42` dão **492 min previstos + 240 = 732 min**. O ramo `HX-TETO-ENVELOPE` compara esse teto com a distância **da entrada à saída do mesmo par**. Acima de 732, ele carimba o motivo, deixa a entrada aberta e emite a saída órfã. A exceção L-084 exige as duas pontas a mais de 3 h dos marcos. Aqui a saída está a menos de 1 h do marco. A sonda fechou os dez domingos e o caso de 02/11 ao substituir o teto do dia pelo envelope do chamador. `app/ponto/turnos.py:85`, `app/ponto/turnos.py:1440`, `app/ponto/turnos.py:1453`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`, `x_4_sonda.py:15`.

| Leitor | Efeito nos pares da sonda | Dentro do motor? |
|---|---|---|
| `_fechar_aberto_com_saida_seguinte` | Encontra a saída órfã seguinte e volta a recusá-la acima de 732 min. Também aplica a guarda quando a candidata vem pela posição da L-115. `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1077` | Fora |
| `_fechar_aberto_na_pausa_sem_volta` | Também recusa acima de 732 min, quando a candidata é a última `S` interna do turno e existe fato posterior. A `S` órfã destes casos já saiu em outro turno. `app/ponto/turnos.py:1151`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1168` | Fora |
| Absorção de pausa | Tem guarda própria por `cont_max_s`, de 14 h no pareador padrão. Pode abrir o turno antes do ramo `S` se uma candidata a pausa estourar esse limite. Os 778–782 min cabem nas 14 h. `app/ponto/turnos.py:1177`, `app/ponto/turnos.py:1356`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13` | Fora |
| `_data_do_turno` | Usa o teto a partir do **marco de início da véspera** para atribuir uma `S` órfã ou uma entrada de madrugada. Nestes casos, a `S` às 06h28–06h32 cabe antes de 09h42, quando a véspera tem aqueles marcos. Com o par fechado e entrada à tarde, o dia é o da entrada. `app/ponto/turnos.py:236`, `app/ponto/turnos.py:298`, `app/ponto/turnos.py:305`, `app/ponto/turnos.py:309` | Fora |
| Pareamento do motor | `turnos_via_autoridade` chama o mesmo `parear_turnos`; `_turnos_do_juiz` também chega a ele por `turnos_de_batidas`. O adaptador traduz `S` órfã em anomalia. A ata só substitui o resultado quando consegue provar o período. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/motor_calculo_v2.py:578`, `app/ponto/motor_calculo_v2.py:678`, `app/ponto/motor_calculo_v2.py:985`, `app/ponto/turnos.py:1544`, `app/ponto/adaptador_motor.py:62` | Chamadores dentro, corte fora |
| Espelho e HE | O espelho lê o turno do juiz. A grade tem regra própria de atribuição de marco e pode deixar a entrada em `missing`. A janela de HE recorta a **ponta efetiva para cálculo** após receber o par. `app/ponto/services/espelho.py:630`, `app/escala/utils.py:2050`, `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/services/espelho.py:746` | Espelho e grade fora, aplicação da janela dentro |

## 2. Menor cura e consequência para os casos antigos

Para esta fatia, a menor mudança demonstrável é **fechar o `E→S` válido no juiz que já o recebeu e publicar o excesso como sinal C9**. A sonda demonstra essa mudança para os onze pares. A promoção da mesma regra para todos os caminhos exige conferir também os dois pós-passes, a absorção e a atribuição da véspera. A distância de **11 h é de uma saída ao início da jornada seguinte**, nunca da entrada à saída do próprio par. Uma `E` de novo plantão conserva seu papel de entrada. `app/docs/CORTES.md:698`, `app/docs/PROMPTS.md:2829`, `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:1356`, `app/ponto/turnos.py:1453`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

Há uma divergência de alcance para devolver ao chat. O aval da fatia cita a **V3**, que retira o corte por duração. A **V6** manda o teto do dia virar C9 e preserva as **26 h** e os separadores de pausa por classe. A candidata encerrou sem pouso. Para os onze pares, as duas redações dão o mesmo resultado no fecho principal. Para retirar **todo** limite de duração, é preciso resolver a precedência. No motor há ainda a guarda de 26 h que zera o noturno e a atribuição de períodos com herança de até 6 h. Se a construção exigir mudança nessas linhas, **PAREI !**, com o efeito de cada uma no cálculo. `app/docs/PROMPTS.md:2829`, `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:692`, `app/docs/CORTES.md:698`, `app/ponto/motor_calculo_v2.py:94`, `app/ponto/motor_calculo_v2.py:2665`.

- **879, 17/10.** O RED antigo traz `6x1 20:00–05:00`, pausa `00:00–01:00`, `E 16/10 19:55`, `E 17/10 08:00` identificada como botão errado e `S 18/10 05:27`. A regra antiga deixa os turnos abertos. Tirar só o corte permite aceitar um `E→S` de **1.287 min brutos** feito com a entrada errada. O próprio RED registra **1.227 min** na apuração anterior. A V3 resolve a duração de um **par válido**. A decisão sobre qual papel dar à marca das 08:00 nesse caso segue [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`, `app/docs/PROMPTS.md:2829`.
- **451, 23/10.** A retirada do teto fecha `23/10 06:52 → 24/10 07:00`, **1.447 min na medida da sonda**, com marcos `19:00–07:00`, e preserva o par seguinte. O aval manda este caso à lista do admin pela L-099. A sonda prova o fecho geométrico e o encaminhamento está escrito. Se a primeira entrada descreve trabalho efetivo ou é batida errada fica [nao verificado]. `x_3_sonda.txt:23`, `x_3_sonda.txt:24`, `app/docs/CORTES.md:698`, `app/docs/LEIS.md:124`.
- **Cadastro x Realidade, COL129 (c).** O aval de 28/10 registrou 30. A resposta de 29/10 fixou **33**, dono pelo juiz existente, e **155 como CADASTRO**. Hoje C9 exige carimbo, entrada ainda aberta e saída ainda órfã. Ao fechar o par, ele desaparece dessa leitura. Para cumprir a V6, o próprio juiz precisa publicar **o excesso sobre o teto do dia em par fechado**, e C9 precisa ler esse fato e exibir o estado real do par. Os 33 ficam como referência histórica do aval. O total da nova leitura fica [nao verificado]. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:1609`, `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:190`, `app/ponto/services/teto_na_lista.py:68`, `app/escala/services/cadastro_realidade.py:431`.

Para **879 e 451**, falta um critério vigente que distinga, com aquelas marcas, jornada real longa de borda errada ou faltante. **Opção A:** aceitar o papel disponível quando a geometria fecha e levar o excesso e a divergência à lista do admin. Custo: um erro de botão pode virar trabalhado e afetar rubricas antes da conferência, como documentado no 879. **Opção B:** quando houver evidência de papéis incompatíveis ou duas leituras plausíveis, manter o dia aberto para confirmação do supervisor. Custo: trabalho real fica pendente até a resposta, e o contrato precisa dizer que evidência dispara essa revisão. A V4 descreveu esse tratamento, e a V6 substituiu o texto anterior. A L-099 já dá o destino administrativo do problema de dado. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/docs/PROMPTS.md:2839`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:124`.

## 3. Da entrada antecipada à Gestão de HE

**Sim, na apuração, se a janela estiver vigente, a ponta ainda estiver sem decisão e os minutos excederem o piso após descontar a extra declarada.** Antes de autorização, a entrada efetiva do cálculo vai para o marco ou para o limite deslocado pela extra declarada. A antecipação continua visível como fato do par. Os dez domingos somam **2.404 min brutos antes do marco**. O raspado deixa [nao verificado] o cadastro efetivo de HE e a decisão vigente de cada dia. `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1830`, `app/ponto/motor_calculo_v2.py:1879`, `app/ponto/janela_he.py:127`, `app/docs/LEIS.md:117`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

1. **Com a entrada atribuída na grade**, `marcar_pontas_fora` mede a antecipação pelo `delta` e publica a ponta. O riscado lê o recorte efetivo do motor. O builder já pode recolocar a borda do par fechado na célula vazia, sujeito às guardas de identidade, proximidade e L-084. `app/ponto/janela_he.py:203`, `app/ponto/janela_he.py:276`, `app/ponto/janela_he.py:304`, `app/escala/utils.py:2097`, `app/escala/utils.py:2137`, `app/escala/utils.py:2197`.
2. **Se a entrada continuar `missing`**, o caminho O145 exige a **linha já existente do motor** `chegada fora da janela de HE`, publicada quando a ponta passa do teto de HE. `pontas_do_relato` confere dia e marco e converte essa linha em pendência. A correção do fecho pode alimentar esse caminho sem edição do motor. O aviso de HE e o sumiço da falsa falta são duas asserções do RED, porque o aviso pode nascer mesmo com a célula `missing`. `app/ponto/motor_calculo_v2.py:1852`, `app/ponto/motor_calculo_v2.py:1895`, `app/ponto/janela_he.py:357`, `app/ponto/janela_he.py:391`, `app/ponto/services/espelho.py:760`, `app/ponto/services/espelho.py:868`.
3. **Publicação.** O espelho expõe `he_fora_da_janela` e o estado do dia. A lavra lê essas pontas, usa `sem_decisao` quando não há decisão vigente e publica o retrato que a tela Gestão de HE consulta. O cron da Gestão deixa de relavrar a competência anterior quando entregue. Assim, um RED pode provar a pendência calculada da comp 11 sem alterar o retrato exportado. A aparição na tela de produção após a cura fica [nao verificado]. `app/ponto/services/espelho.py:810`, `app/ponto/services/espelho.py:948`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/he_pendente_lavrado.py:311`, `app/ponto/services/he_pendente_lavrado.py:328`, `app/ponto/views.py:944`, `app/templates/ponto/espelho.html:204`.

## 4. Mensal da comp 11 exportada

O escritor automático é o **Fechamento Online por evento**. O registro da batida entrega os dias julgados a `recalcular_por_evento`, que agenda no `on_commit`, resolve a competência e chama `recalcular_fechamento_mes`. É esse serviço que atualiza `FechamentoMensal`; a trilha da exportada preserva a versão do TXT e publica o movimento para o DP. `app/ponto/registro_batida.py:255`, `app/ponto/services/fechamento.py:2190`, `app/ponto/services/fechamento.py:2212`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1522`.

A **`GUARDA_COMPETENCIA` contém apenas 09/2026** e barra a escrita nas empresas que a entregaram. A comp 11 está fora desse mapa. A guarda `HX-REGEN-NAO-TOCA-EXPORTADO` na regeneração de célula tem escopo próprio, assim como o veto de entregue na porta E4B. Nenhuma dessas duas guardas cobre o recálculo genérico por batida da 11. **O aval de proteger a 11 precisa ser satisfeito antes de expor a cura ao escritor automático.** Se algum evento já regravou essas linhas em produção, [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:747`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:2232`, `app/ponto/portas/celula.py:244`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:698`.

## 5. Casos RED para o contrato

**Montagem dos casos noturnos.** Usar marcos `21:30 → 05:42` em D/D+1, sem pausa na fixture, janela vigente, piso 0, zero extra declarada, saída ativa e sem decisão. Nos dois controles de dezembro, esses marcos são **escolha da fixture**. Os marcos reais desses dois dias ficam [nao verificado]. A coluna de minutos é o **realizado de relógio esperado na fixture**. O líquido real depende da pausa, e o pago vem de `DiaPago`. Há valores de `vao_min` na sonda um minuto abaixo da subtração dos horários exibidos, pois o leitor usa segundos e trunca, enquanto o realizado abaixo usa as marcas ao minuto. `x_3_sonda.txt:3`, `x_3_sonda.txt:13`, `x_3_sonda.txt:21`, `x_3_sonda.txt:22`, `app/ponto/turnos.py:216`, `app/ponto/turnos.py:722`, `app/ponto/services/espelho.py:835`, `app/ponto/janela_he.py:272`.

| Colab | Dia da jornada | Batidas e par esperado | Realizado min | Gestão de HE pendente, antes + depois | Fonte |
|---:|---|---|---:|---:|---|
| 129 | 25/10 | 25/10 17:30 → 26/10 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:4` |
| 129 | 01/11 | 01/11 17:30 → 02/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:5` |
| 129 | 08/11 | 08/11 17:30 → 09/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:6` |
| 129 | 15/11 | 15/11 17:30 → 16/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:7` |
| 129 | 29/11 | 29/11 17:32 → 30/11 06:32 | 780 | 238 + 50 | `x_3_sonda.txt:9` |
| 155 | 25/10 | 25/10 17:28 → 26/10 06:29 | 781 | 242 + 47 | `x_3_sonda.txt:14` |
| 155 | 01/11 | 01/11 17:29 → 02/11 06:31 | 782 | 241 + 49 | `x_3_sonda.txt:15` |
| 155 | 15/11 | 15/11 17:29 → 16/11 06:32 | 783 | 241 + 50 | `x_3_sonda.txt:17` |
| 155 | 22/11 | 22/11 17:30 → 23/11 06:28 | 778 | 240 + 46 | `x_3_sonda.txt:18` |
| 155 | 29/11 | 29/11 17:28 → 30/11 06:29 | 781 | 242 + 47 | `x_3_sonda.txt:19` |
| 129 | 02/11 | 02/11 17:31 → 03/11 06:30 | 779 | 239 + 48 | `x_3_sonda.txt:3`, `x_3_sonda.txt:5` |
| 155 | 10/12 | 10/12 18:29 → 11/12 06:28 | 719 | 181 + 46 | `x_3_sonda.txt:21` |
| 155 | 13/12 | 13/12 18:29 → 14/12 06:29 | 720 | 181 + 47 | `x_3_sonda.txt:22` |

**Espelho esperado em cada linha:** duas batidas reais no dia de início, par fechado, realizado da tabela e aviso **“HE fora da janela … sem decisão”**, com **zero HE automática pelas pontas**. Ausência do aviso `EM ABERTO — falta entrada 21:30`. Em **129, 01–02/11**, afirmar também dois pares distintos: `02/11 06:30 → 17:31` dá **661 min de descanso**. Em **155, 10 e 13/12**, o fecho é controle verde da sonda, e os valores de HE são expectativas da fixture. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:2829`, `app/templates/ponto/espelho.html:202`, `app/templates/ponto/espelho.html:204`, `x_3_sonda.txt:5`, `x_3_sonda.txt:21`, `x_3_sonda.txt:22`.

| Controle sintético | Cadastro e batidas | Dia, par e minutos | Gestão de HE e espelho |
|---|---|---|---|
| **155**, dois plantões com exatamente 11 h de descanso | 14/12 `07:00–19:00`, 15/12 `06:00–18:00`. Bater `E 07:00 S 19:00` e `E 06:00 S 18:00`, sem pausa na fixture. | Um par em 14/12 e outro em 15/12, **720 min em cada dia**. | **0 pendência**. Dois dias fechados com suas próprias pontas. `app/docs/PROMPTS.md:2829`, `app/docs/LEIS.md:119`, `app/ponto/janela_he.py:282` |
| **155**, saída esquecida | 14 e 15/12 `08:00–17:00`. Bater apenas `E 14/12 08:00`, depois `E 15/12 08:00`, `S 15/12 17:00`, sem pausa na fixture. | 14/12 aberto, **0 min provados por par fechado**. 15/12 fecha `08:00–17:00`, **540 min**. | **0 pendência de HE**. Em 14/12, `EM ABERTO — falta saída 17:00`, para regularização de batida. Em 15/12, par fechado. `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:719`, `app/docs/LEIS.md:124`, `app/templates/ponto/espelho.html:202` |

**Linha para o RELATO.** `HJ026-DOMINGO: 10 domingos + 129 em 02/11 separados pelo teto de 732 min no fecho E→S; a pós-passagem recusa a mesma saída; falta RED pela porta real e medida de frota 10/11/12.` `app/ponto/turnos.py:1453`, `app/ponto/turnos.py:1077`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

## 6. Quanto afeta e sonda pronta

Falta o **censo da frota de batidas apuráveis por competência**, com pares ainda separados pelo teto do dia, colaboradores atingidos e cobertura da leitura. A medida fornecida traz **13 jornadas em 7 colaboradores na comp 11** no recorte daquela sonda. O total comparável da frota em 10, 11 e 12 fica [nao verificado]. `pares_separados_pelo_teto` conta o corte do **teto do dia** que sobreviveu às pós-passagens. Absorção e envelope de 26 h têm outros ramos. `x_5_medida_comp11.md:32`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:1356`, `app/ponto/turnos.py:1457`.

O script usa a janela de cada empresa, inclui colaboradores com batidas apuráveis independentemente da situação atual e agrega pelo **dia do turno**. Usa a vizinhança do juiz para conservar saídas na borda, deduplica por PK das duas batidas e imprime somente agregados. Uma competência com `erros > 0` tem contagem parcial. A execução com banco fica [nao verificado]. `x_4_sonda.py:1`, `app/ponto/janelas.py:66`, `app/ponto/turnos.py:1848`, `app/ponto/turnos.py:2992`, `app/ponto/turnos.py:3227`.

```python
import datetime as dt
from collections import Counter

from django.utils import timezone

from colaboradores.models import Empresa
from ponto import turnos as T
from ponto.janelas import janela_fechamento

ANO = 2026
MESES = (10, 11, 12)
agora = timezone.now()

batidas = Counter()
universo = {mes: set() for mes in MESES}
atingidos = {mes: set() for mes in MESES}
pares = {mes: set() for mes in MESES}
erros = Counter()


def meia_noite(dia):
    return timezone.make_aware(dt.datetime.combine(dia, dt.time.min))


for empresa in Empresa.objects.only("pk", "dia_inicio_competencia").order_by("pk"):
    janelas = {mes: janela_fechamento(mes, ANO, empresa) for mes in MESES}
    inicio = min(ini for ini, _ in janelas.values())
    fim = max(fim for _, fim in janelas.values())
    pad_ini, pad_fim = T.janela_com_pad(inicio, fim)
    candidatos = {}

    for mes, (ini, fim) in janelas.items():
        qs = T.batidas_apuraveis(None, meia_noite(ini), agora).filter(
            colaborador__empresa_id=empresa.pk,
            timestamp__lt=meia_noite(fim + dt.timedelta(days=1)),
        )
        batidas[mes] += qs.count()
        ids = set(qs.order_by().values_list("colaborador_id", flat=True).distinct())
        universo[mes].update(ids)
        for cid in ids:
            candidatos.setdefault(cid, set()).add(mes)

    for cid, meses_do_colab in sorted(candidatos.items()):
        try:
            turnos = T.turnos_do_colab(cid, pad_ini, pad_fim, ate=agora)
            separados = T.pares_separados_pelo_teto(turnos)
        except Exception:
            erros.update(meses_do_colab)
            continue

        for par in separados:
            dia = par["data_turno"]
            for mes, (ini, fim) in janelas.items():
                if ini <= dia <= fim:
                    pares[mes].add((par["entrada"].pk, par["saida"].pk))
                    atingidos[mes].add(cid)
                    break

print("apurado_ate", timezone.localtime(agora).isoformat())
for mes in MESES:
    print(
        f"{mes:02d}/{ANO} batidas_apuraveis={batidas[mes]} "
        f"colabs_com_batida={len(universo[mes])} "
        f"pares_separados_pelo_teto={len(pares[mes])} "
        f"colabs_atingidos={len(atingidos[mes])} erros={erros[mes]}"
    )
```

## 17/12 17:12 · sessao 5c7e14209555 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/deploy.sh:149

**DECIDIDO PELA LEI 7b, PRINCÍPIO e PARADA 3(c): reduzir | contestável.** Manter os três `--viva` no deploy como medição com aviso, depois do reload ou restart e das provas existentes. Retirar a decisão pelo assunto do HEAD. A 7b exige curar a regressão da volta e preserva `bin/deploy.sh` + `git revert` como rede de recuperação. A L-083 manda publicar a cura com a suíte verde e mantém as guardas de publicação. A decisão registrada sobre os selos distingue a prova na raiz viva da prova na jaula. Nessas regras, o veto dos três `--viva` ao reload [nao verificado]. O ponto de encaixe é decisão técnica. `CLAUDE.md:162–172`, `CLAUDE.md:211–220`, `app/docs/LEIS.md:112`, `app/docs/RELATO.md:8456`, `.claude/skills/paradas-e-avais/SKILL.md:40`.

## Quanto afeta

| Bloqueio da n7 | Quem chama, frequência provável, dano e classificação pela 7b |
|---|---|
| **1. Reversão pelo assunto** | A esteira tenta `auto_revert` sob condições de incidente, com limite de um por hora. O vigia de logins está agendado a cada 10 min, mas só tenta desfazer após alarme e com commit elegível de menos de 2 h. Ambos usam `revert --no-edit`, sem `-m`. O pouso documenta o revert manual de merge com `-m 1`, por incidente. Com assunto fora do prefixo, um selo vermelho pode deixar o revert no disco e o código ruim nos workers. A esteira pode anunciar sucesso pelos testes mesmo com deploy recusado. Com o prefixo, até o commit vazio do teste pula as três medidas, e o deploy pode carimbar sucesso se as outras guardas passarem. **Regressão da volta.** Outro produtor real desses títulos, disparos efetivos e publicação de código ruim por esse atalho [nao verificado]. `app/core/esteira_vigia.py:1310–1313`, `app/core/esteira_vigia.py:1331–1359`, `app/config/crons.py:330`, `bin/vigia_logins.sh:76–92`, `app/docs/MODO-CHAT-CODEX.md:70`, `bin/deploy.sh:156–164`, `bin/deploy.sh:434–442`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:120–122`. |
| **2. Cópia e restauração** | A cadeia do molde padrão dá HUP antes do commit. Se abortar depois e o selo ficar vermelho, o `trap` restaura o disco, o portão pode impedir o segundo HUP e a cadeia ainda diz `DESFEITA e recarregada`. O molde de **autocura** tem caminho equivalente e um produtor no vigia, acionado por vermelho elegível. Na esteira padrão, o chamador atual de `--reload-copia` é o **integrador**, por lote elegível, com timer de 5 min. Ele ignora o rc desse reload inicial e segue para a suíte. O deploy final, após o push, confere o rc e pode deixar o lote na fila. **Regressão da volta.** O falso anúncio da cadeia já decorre do rc ignorado. Restaurações efetivamente barradas e frequência real [nao verificado]. `bin/molde_fatia/cadeia.sh:25–35`, `bin/molde_fatia/cadeia.sh:48–55`, `bin/molde_autocura/esteira.sh:23`, `bin/molde_autocura/cadeia.sh:24–45`, `app/core/esteira_vigia.py:1482–1501`, `bin/hasner-integrador.timer:1–7`, `app/core/integrador_lote.py:638–645`, `app/core/integrador_lote.py:739–762`. |
| **3. Inventário sem argumento mede de verdade** | A régua chama os selos sem argumento a cada rodada sem atalho verde, inclusive no `--force` do integrador. A volta da jaula chama do mesmo jeito. Com Docker respondendo, o inventário cai no checador real e seu rc pode derrubar a régua antes da suíte. Sem Docker, a n7 usa o resultado da prova com dublê. **Bug provado no caminho da entrega.** O acoplamento com o checador real já vinha da base e a separação ficou incompleta. Falhas efetivas na régua de produção [nao verificado]. `bin/regua.sh:84–94`, `bin/regua.sh:138–144`, `app/core/integrador_lote.py:375–381`, `bin/suite_impacto_host.sh:24–25`, `bin/suite_impacto_host.sh:68–75`, `bin/tests/test_inventario_pessoal_no_commit.sh:125–147`. |
| **4. Inventário imprime antes do rc e vaza sob rastreio** | Alcançável pelo deploy elegível quando chega ao terceiro selo, e pela régua quando o Docker responde. O anexo n7 reproduz `INVENTARIO_MODELOS: OK` com rc interno 137 e rc final 1. Isso dá **prova enganosa** e pode travar deploy bom. O mesmo anexo reproduz **vazamento de caminho com nome sintético** nas duas formas de rastreio. **Bug provado na porta real exercitada com dublê.** Nome real vazado, rastreio ativo em produção e frequência [nao verificado]. `bin/deploy.sh:160–162`, `bin/regua.sh:138–143`, `bin/tests/test_inventario_pessoal_no_commit.sh:77–88`, `bin/tests/test_inventario_pessoal_no_commit.sh:136–146`. |

**`bin/molde_fatia/cadeia.sh` é legado no fluxo padrão versionado.** O gerador ainda copia o arquivo, mas a `esteira.sh` do próprio molde chama `entregar.sh` e encerra como `PRONTA` para o integrador. Há uma cadeia diferente chamada pela autocura. Uso direto do molde padrão, cópias antigas ainda executadas e assunto ou rc dos `lanca.sh` [nao verificado]. `bin/molde_fatia/gerar.py:29–35`, `bin/molde_fatia/esteira.sh:24–32`, `bin/molde_autocura/esteira.sh:23`.

## Os três desenhos

As faixas estimam linhas adicionadas ou removidas em relação à n7. Contagens do patch pronto [nao verificado]. As áreas de mudança estão em `bin/deploy.sh:149–164`, `bin/deploy.sh:424–442`, `bin/regua.sh:138–145`, `bin/tests/test_inventario_pessoal_no_commit.sh:61–180` e `bin/tests/test_deploy_portoes_antes_do_migrate.sh:262–301`.

| Desenho | O que se perde, quais bloqueios caem e custo |
|---|---|
| **(a) Continuar** | Preserva a capacidade de impedir publicação normal com selo vermelho ou ausente. A recuperação precisa de intenção explícita dos chamadores existentes, incluindo a restauração que usa o mesmo `--reload-copia` da ida. Nessas recuperações perde-se o veto ou, se houver dispensa completa, a medida daquela rodada. **1 e 2** exigem corrigir as entradas e provar cada recuperação. **3 e 4** exigem corrigir o inventário. Estimativa de **45–80 linhas de implementação + 30–55 de prova**. Regra que exige esse veto para os três selos [nao verificado]. `bin/deploy.sh:156–164`, `bin/molde_fatia/cadeia.sh:32`, `bin/molde_fatia/cadeia.sh:48`, `app/docs/LEIS.md:112`. |
| **(b) Reduzir** | Perde o veto desses três sinais antes da publicação. Preserva a medida por deploy elegível e registra o resultado depois das provas de publicação. **1 e 2** caem ao tirar o veto e a leitura do assunto. **3 e 4** ainda exigem as duas curas do inventário. Estimativa de **45–70 linhas de implementação + 35–55 de prova**, incluindo a retirada das 16 linhas do portão n7. A regra de suíte verde para o pouso e as guardas do deploy continuam valendo. `bin/deploy.sh:149–164`, `bin/deploy.sh:194–238`, `bin/deploy.sh:410–442`, `CLAUDE.md:162–172`, `app/docs/LEIS.md:112`. |
| **(c) Redesenhar** | Retira as 16 linhas do deploy e põe `--viva` numa passagem explícita da régua no host, fora do atalho de carimbo. Perde a medida vinculada ao deploy, inclusive em reversões manuais e automáticas que chamam o deploy direto. O `pre-push` da cópia consulta o carimbo e lê as `LABELS` da régua, com execução própria da suíte. **1 e 2** caem. **3** ainda precisa da separação dos modos e **4** acompanha o inventário ao outro leitor. Estimativa de **45–65 linhas de implementação + 30–50 de prova**. A regra encontrada exige prova na raiz viva para a medida viva. Obrigação de fazê-la no `pre-push` [nao verificado]. Este desenho deixa de cumprir o objetivo de medir no deploy. `bin/deploy.sh:149–164`, `bin/regua.sh:84–94`, `bin/pre-push.sh:65–72`, `bin/pre-push.sh:184–199`, `app/core/esteira_vigia.py:1335–1343`, `app/docs/RELATO.md:8456`. |

## Contrato da próxima volta

1. **Deploy mede e avisa depois de publicar.** Em `bin/deploy.sh:149–164`, retirar o `case` do assunto e o veto. Junto ao fim da trilha, antes do `deploy: OK`, tentar os três `--viva` de forma independente e com tempo limitado por selo. Emitir e gravar na trilha já escrita em `logs/deploy_sem_sombra.log` somente data, selo, estado e rc. Usar aviso de saída se a gravação falhar. O histórico `hora head rc` continua descrevendo o deploy provado. `--conferir` e `--reload-agendado` mantêm a isenção. **RED** no teste existente: com as outras guardas verdes, um selo vermelho, ausente ou que estoura o teto hoje impede o HUP, ou um HEAD com prefixo pula tudo. Cobrar um HUP ou restart conforme o modo, três tentativas após a publicação mesmo se a primeira falhar, aviso persistido e rc final 0. Incluir commit comum com prefixo, revert real com assunto próprio, ida e restauração por `--reload-copia`, além de uma guarda de sombra recusando como controle. `bin/deploy.sh:133–164`, `bin/deploy.sh:235–238`, `bin/deploy.sh:424–442`, `bin/suite_impacto_host.sh:24–29`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:262–301`.
2. **Inventário sem argumento só prova com dublê.** Em `bin/tests/test_inventario_pessoal_no_commit.sh:61–134`, terminar o modo sem argumento após a prova sintética, com mensagem explícita de medida viva pendente. Reservar `docker info` e o checador real à porta `--viva`. **RED** com Docker ambiente falso que responde ao `info` e registra qualquer chamada fora da fixture. A n7 chega ao `docker run` desse ambiente. A próxima volta deve registrar zero chamadas ao Docker ambiente sem argumento, manter o caso que morde com dublê e devolver falha quando a própria prova sintética falhar. Na jaula, cobrar verde com Docker ambiente indisponível. `bin/tests/test_inventario_pessoal_no_commit.sh:61–72`, `bin/tests/test_inventario_pessoal_no_commit.sh:96–138`, `bin/regua.sh:138–144`, `bin/suite_impacto_host.sh:24–25`.
3. **Inventário vivo valida o rc antes de imprimir.** Em `bin/tests/test_inventario_pessoal_no_commit.sh:21–58` e `:136–180`, desligar `xtrace` antes de carregar recursos ou capturar dados, como já faz o selo de publicação. Validar rc e formato das duas respostas antes de emitir o `OK` final. Usar diagnóstico fixo para achado ou medida indisponível e manter a saída bruta fora de stdout e stderr. **RED** com dublê que imprime contagem e `OK` e sai 137, e com dublê que põe um nome sintético no erro de montagem ou traceback. Cobrar rc 1, ausência de `OK` no caso 137 e ausência do nome em stdout e stderr, em execução normal, `bash -x` e `SHELLOPTS=xtrace`. O limpo com mordida confirmada deve continuar rc 0 nas três formas. `bin/tests/test_inventario_pessoal_no_commit.sh:77–91`, `bin/tests/test_inventario_pessoal_no_commit.sh:136–180`, `bin/tests/test_publicacao_sem_nome.sh:2`, `bin/tests/test_publicacao_sem_nome.sh:102–117`.

**Pronto da volta** quando o verificador tiver os três REDs contra n7 e os verdes da candidata, os três selos sem argumento verdes na jaula, e a prova pelo deploy de que o aviso é independente do rc da publicação. O verde da candidata prova os dublês e as verificações locais. O verde vivo exige a execução na raiz viva. Ficam na fila o reload agendado isento, a leitura da cópia local do repositório público, a borda `_` do predicado, a saída literal do ensaio quando chamado direto e o rc ignorado pelo `auto_revert`. Ocorrência desses saldos em produção [nao verificado]. `CLAUDE.md:22–25`, `CLAUDE.md:162–172`, `bin/deploy.sh:133`, `bin/tests/test_publicacao_sem_nome.sh:195–209`, `bin/nome_no_texto.py:56–58`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:125–132`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:150–159`, `app/core/esteira_vigia.py:1335–1343`.

Hash Git da cópia, teor literal de `LACO-MEDE-IMPACTO-1712-1530`, resultado no host e suítes completas [nao verificado]. Uma leitura do inventário excedeu a janela pedida. `bin/tests/test_inventario_pessoal_no_commit.sh:17–181`.

## 17/12 17:11 · sessao 1dc98899b218 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django e os mutantes | onde: app/manage.py:11

A opção selecionada exibe **“A fase marcada é a mesma da escala atual.”** quando as duas âncoras produzem os mesmos plantões no ciclo 12x36. O aviso de mês anterior tem prioridade e agora diz **“Este mês é anterior ao início da apuração.”** `app/escala/services/fase_na_tela.py:215`, `app/colaboradores/views_fase.py:115`

| Decisão | Alteração e leitores | Teste que cobra | [nao verificado]
|---|---|---|
| 1 | Removi a contagem de dias, seus metadados e a consulta de possíveis vínculos reaproveitados. `plantoes_do_vinculo_no_mes` devolve um `set` para a grade, carregado pela view e lido pelo calendário. `app/escala/services/fase_na_tela.py:168`, `app/escala/services/fase_na_tela.py:222`, `app/colaboradores/views_fase.py:99` | Reaproveitamento sem a consulta adicional e grade com precedência da célula sobre o feriado. `app/colaboradores/tests/test_fase_12x36_tela.py:722`, `app/colaboradores/tests/test_fase_12x36_tela.py:768` |
| 2 | Comparei as duas âncoras nos mesmos dias com `_previsto_do_template`. O resultado é `None` sem vínculo ativo, âncora gravada ou dois ciclos 12x36. A view lê o resultado da opção selecionada e o parcial lê o resultado de Mudança. `app/escala/services/fase_na_tela.py:215`, `app/escala/services/propositor.py:211`, `app/colaboradores/views_fase.py:118`, `app/templates/colaboradores/partials/_fase_12x36.html:36` | Paridade nas três opções, outro template 12x36, guardas de ciclo, vínculo e âncora, e independência de furos e células. `app/colaboradores/tests/test_fase_12x36_tela.py:621`, `app/colaboradores/tests/test_fase_12x36_tela.py:628`, `app/colaboradores/tests/test_fase_12x36_tela.py:650`, `app/colaboradores/tests/test_fase_12x36_tela.py:738` |
| 3 | O parcial mostra o aviso da opção selecionada uma vez. A linha de Mudança conserva sua frase quando outro rádio está selecionado e a própria proposta de Mudança tem a mesma fase. `app/colaboradores/views_fase.py:102`, `app/colaboradores/views_fase.py:115`, `app/templates/colaboradores/partials/_fase_12x36.html:36`, `app/templates/colaboradores/partials/_fase_12x36.html:52` | Contagem e posição da frase nos três rádios, mais prioridade do mês anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:628`, `app/colaboradores/tests/test_fase_12x36_tela.py:822` |
| 4 | Retirei a promessa de zero da prévia. O teste do laudo c8 exige o aviso de fase no GET e, após o POST, relê o plantão de 16/10 com o vínculo ativo como gerador e a célula de 11/10 com `trabalha=False`. `app/colaboradores/views_fase.py:115`, `app/colaboradores/tests/test_fase_12x36_tela.py:163`, `app/colaboradores/tests/test_fase_12x36_tela.py:207` | Teste de fonte na view e no parcial. Cenários de fim preenchido, início no vínculo anterior, foto, cópia de calendário e reaproveitamento cobram a frase nova. `app/colaboradores/tests/test_fase_12x36_tela.py:123`, `app/colaboradores/tests/test_fase_12x36_tela.py:605`, `app/colaboradores/tests/test_fase_12x36_tela.py:683`, `app/colaboradores/tests/test_fase_12x36_tela.py:690`, `app/colaboradores/tests/test_fase_12x36_tela.py:703`, `app/colaboradores/tests/test_fase_12x36_tela.py:722` |

**RED observado.** O teste de fonte falhou na base e com M2 pela presença de “não muda nenhum dia”, e passou na cópia. Em memória, com dependências simuladas, sete verificações do serviço e da view falharam na base, passaram na cópia e voltaram a falhar com os respectivos mutantes. Os sete patches passaram em `git apply --check`. A suíte Django parou na importação de `django.core`. Renderização Django, GET → POST → releitura e execução dos mutantes pela suíte **[nao verificado]**. `app/colaboradores/tests/test_fase_12x36_tela.py:683`, `app/escala/services/fase_na_tela.py:215`, `app/colaboradores/views_fase.py:115`, `app/manage.py:11`

**M1 — Usa a âncora proposta nos dois lados.** A inversão passa a exibir a frase. `app/colaboradores/tests/test_fase_12x36_tela.py:628`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -217,5 +217,5 @@
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
-        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
+        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ancora)
 
     if te.tipo_ciclo == '12x36':
```

**M2 — Restaura o texto antigo.** A promessa reaparece na prévia com a geradora vencida e na verificação de fonte. `app/colaboradores/tests/test_fase_12x36_tela.py:192`, `app/colaboradores/tests/test_fase_12x36_tela.py:683`

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -117,5 +117,5 @@
             aviso_mes = 'Este mês é anterior ao início da apuração.'
         elif cal['mesma_fase']:
-            aviso_mes = 'A fase marcada é a mesma da escala atual.'
+            aviso_mes = 'Esta opção não muda nenhum dia de plantão ou folga neste mês.'
         ctx.update(mostrar_alcance=True, recusas=recusas, recusa_piso=recusa,
                    resumo_inicio=resumo_inicio, aviso_mes=aviso_mes)
```

**M3 — Aceita vínculo gravado de outro ciclo.** O cenário com vínculo 24x48 passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:650`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -216,5 +216,5 @@
     mesma_fase = None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
-            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+            and ec_atual.data_ancora_colaborador is not None):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
 
```

**M4 — Aceita proposta de outro ciclo.** A proposta 24x48 passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:657`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -215,5 +215,5 @@
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
     mesma_fase = None
-    if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
+    if (ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
```

**M5 — Assume fase igual sem vínculo ativo.** Vínculo ausente ou inativo passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:663`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -214,5 +214,5 @@
     dias_mes = [primeiro + datetime.timedelta(days=k) for k in range(ndias)]
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
-    mesma_fase = None
+    mesma_fase = True if ec_atual is None or not ec_atual.ativa else None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
```

**M6 — Remove a guarda da âncora gravada.** O resultado desconhecido vira `False`, capturado pela asserção de `None`. `app/colaboradores/tests/test_fase_12x36_tela.py:648`, `app/colaboradores/tests/test_fase_12x36_tela.py:675`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -216,5 +216,5 @@
     mesma_fase = None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
-            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+            and ec_atual.tipo_escala.tipo_ciclo == '12x36'):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
 
```

**M7 — Dá prioridade à fase igual.** O mês inteiro anterior perde seu aviso. `app/colaboradores/tests/test_fase_12x36_tela.py:822`

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -114,8 +114,8 @@
                              f'os dias antes de {data} seguem na escala que já os cobre.')
         aviso_mes = None
-        if cal['mes_anterior_ao_inicio']:
+        if cal['mesma_fase']:
+            aviso_mes = 'A fase marcada é a mesma da escala atual.'
+        elif cal['mes_anterior_ao_inicio']:
             aviso_mes = 'Este mês é anterior ao início da apuração.'
-        elif cal['mesma_fase']:
-            aviso_mes = 'A fase marcada é a mesma da escala atual.'
         ctx.update(mostrar_alcance=True, recusas=recusas, recusa_piso=recusa,
                    resumo_inicio=resumo_inicio, aviso_mes=aviso_mes)
```

## 17/12 17:09 · sessao b55a8fb81bfa · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência do Cadastro × Realidade (C2) | onde: app/escala/services/cadastro_realidade.py:304

1. **Regra viva.** Feita a precisão da L-032, não encontrei outro conflito normativo no aval. A divergência é concreta: “como o sistema já faz hoje” e “proibido mudar o que o sistema já conta” dão resultados incompatíveis no C2. Para um dia elegível de 4 h, com 60 min cadastrados por duração e sem pausa batida, o aval manda contar 240 min e o C2 usa 180 min na média. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:82` · `CLAUDE.md:31` · `app/escala/services/cadastro_realidade.py:301` · `app/escala/services/cadastro_realidade.py:304`

2. **Leitores na cópia.** A equivalência com a `main` e os valores gravados em produção ficam [nao verificado].

   | Leitor | O que faz até 4 h, sem horário de pausa e sem pausa batida |
   |---|---|
   | Motor | Não desconta a duração cadastrada dos minutos trabalhados. `app/ponto/motor_calculo_v2.py:3068` · `app/ponto/motor_calculo_v2.py:3093` · `app/ponto/motor_calculo_v2.py:3205` · `app/ponto/motor_calculo_v2.py:3530` · `app/ponto/motor_calculo_v2.py:3550` |
   | Célula | O juiz devolve a duração cadastrada sem janela de pausa. O **C2** usa esse valor e já o desconta, sem guarda de 4 h. A grade do realizado conserva o tempo. `app/ponto/juiz_batida.py:407` · `app/ponto/juiz_batida.py:433` · `app/escala/services/cadastro_realidade.py:301` · `app/escala/services/cadastro_realidade.py:304` · `app/escala/utils.py:2202` · `app/ponto/turnos.py:743` |
   | Espelho | O realizado conserva o tempo no modo duração. O campo pago lê `DiaPago`, cuja rubrica de trabalhadas recebe os minutos do motor. `app/ponto/services/espelho.py:285` · `app/ponto/turnos.py:743` · `app/ponto/services/espelho.py:842` · `app/ponto/services/dia_pago.py:202` |
   | Banco de horas | O comercial usa a base de HE do motor, sem desconto adicional pela duração cadastrada. O saldo semanal ainda deduz as extras pagas e a jornada proporcional. `app/ponto/motor_calculo_v2.py:281` · `app/ponto/motor_calculo_v2.py:3624` · `app/ponto/motor_calculo_v2.py:3734` · `app/ponto/motor_calculo_v2.py:3747` |

3. **Fronteira.** O aval fala do dia efetivamente cumprido, medido antes do desconto da pausa. Com **4 h exatas**, conta inteiro, mesmo se o previsto for maior. Com **4 h 01 min** que já ultrapassaram o limiar e **60 min** cadastrados, a leitura conjunta do aval e da L-032 manda descontar **os 60 min**, restando **3 h 01 min**. Os 15 min são o piso da faixa, e a regra escrita não limita o desconto ao minuto excedente. O aval não especifica como tratar uma marcação de borda que faça a batida bruta e a jornada efetiva ficarem em lados opostos do limiar. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:117` · `app/escala/models.py:16`

4. **Intervalo com horário.** O corte se limita ao cadastro **sem horário**. Para pausa fixa sem batida, a L-032 mantém a dedução do intervalo cadastrado na janela declarada do dia. No realizado, sai somente a parte dessa janela que cai dentro da presença. A L-031 rege a indenização da pausa não batida. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `app/docs/PROMPTS.md:3629` · `app/ponto/turnos.py:743`

## 17/12 17:09 · sessao 2d4ab3af30c9 · HJ026-DOMINGO-1712-1705 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a regra no aval e seguir com os REDs e a localização do corte | onde: app/docs/PROMPTS.md:2852

1. **A divergência é a regra de pareamento.** O aval diz que só um vão de 11 h ou mais separa jornada. A V3 realmente dizia isso, mas foi substituída pela V4, e a sequência chegou à V6. Na V6, o teto diário vira sinal C9, o limite de 26 h continua cortando e a separação entre pausa e jornada segue a classe. Para o par antecipado abaixo de 26 h, o resultado esperado continua sendo uma jornada, com a antecipação na Gestão de HE para decisão. O RED primeiro, o `!` para tocar no motor e o destino administrativo dos casos de cadastro ou batida estão de acordo com as regras. A classificação individual dos outros três casos fica [nao verificado]. `x_aval.txt:1` (anexo), `app/docs/PROMPTS.md:2829`, `app/docs/PROMPTS.md:2839`, `app/docs/PROMPTS.md:2844`, `app/docs/PROMPTS.md:2852`, `CLAUDE.md:22`, `CLAUDE.md:189`, `app/docs/LEIS.md:124`.

2. **Na cópia, o teto do dia ainda separa o par.** O aval de 26/10 pôs previsto + 4 h no fecho, com a exceção da L-084 quando as duas pontas distam mais de 3 h dos marcos. O corte de 28/10, opção (c), manteve esse teto e mandou os pares separados à lista Cadastro x Realidade. O ramo está em `parear_turnos`, que deixa a entrada aberta e a saída órfã. O relato histórico registra esse mecanismo para os dois colaboradores, com pares de 779–784 min contra teto de 732 min. O aval novo libera os REDs e a localização do corte para esta fatia. A aplicação da regra no cálculo vivo continua sujeita ao encerramento da PAR, cujo encaminhamento registrado para os cortes de teto foi lista ao DP e bateria do motor v3. `app/docs/PROMPTS.md:1484`, `app/docs/PROMPTS.md:1486`, `app/docs/PROMPTS.md:1599`, `app/ponto/turnos.py:89`, `app/ponto/turnos.py:1453`, `app/docs/RELATO.md:10208`, `app/docs/CORTES.md:691`, `app/docs/RELATO.md:15`, `x_aval.txt:1` (anexo).

3. **Nota de contagem.** São seis datas distintas, quatro na comp 11 e duas na 12. Se ambos os colaboradores tivessem ocorrência em todas, seriam 12 dias-colaborador. Os 2.404 min são um agregado, e o corpus registra outro recorte histórico de 11 casos, seis de um colaborador e cinco do outro. A lista dos dez dias-colaborador deste aval fica [nao verificado]. `x_aval.txt:1` (anexo), `app/docs/RELATO.md:10208`.

4. **A exportação da comp 11 fica [nao verificado].** O aval a chama de exportada, o corte das 15:03 diz que o TXT “sai pelo caminho de hoje” e os registros anteriores dizem que a 11 ainda não estava entregue. A proibição do aval vale para a obra. Uma cura no juiz pode alcançar o gravado no próximo evento da comp 11, mesmo sem recálculo manual. Alteração de batida ou decisão de HE chama `recalcular_por_evento`, que resolve a competência do fato e chama `recalcular_fechamento_mes`, escritor do `FechamentoMensal`. A guarda da cópia só lista 09/2026. Se a 11 estiver exportada e houver diferença, o escritor prevê aviso no log e Pauta DP com antes e depois. O disparo efetivo e qualquer regravação ficam [nao verificado]. `x_aval.txt:1` (anexo), `app/docs/CORTES.md:694`, `app/docs/RELATO.md:8289`, `app/docs/RELATO.md:8732`, `app/ponto/registro_batida.py:254`, `app/ponto/portas/he.py:245`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:733`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1522`, `app/ponto/services/fechamento.py:2189`.

5. **Nota de referências.** `BACKLOG:2533` aponta para JUSTIFICATIVA-PAGA-O-PERIODO. A linha de MOTOR-LE-O-TURNO é `app/docs/BACKLOG.md:2537`. `app/docs/PROMPTS.md:2829` aponta corretamente para a V3 histórica. A divergência é tratá-la como regra vigente, conforme a substituição em `app/docs/PROMPTS.md:2852`.

## 17/12 17:08 · sessao 51c5818c58f6 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir os REDs, opus verificar, Ronald cortar B-I27c | onde: app/ponto/motor_calculo_v2.py:2904

O laço mensal e o trecho R3 agora recebem medidas do mesmo rateio diário. Na execução isolada, com cadastro de 60 min, o par e a cauda consumiram **60/0** quando o primeiro par tinha 120 min e **30/30** quando tinha 30 min. Na base, a cauda consumiu outros 60 min nos dois casos. A pausa posicional de 50 min suprimiu o desconto pré-assinalado e deixou **10 min de indenização na cauda**, pela L-031/L-131. [app/ponto/motor_calculo_v2.py:2106] [app/ponto/tests/test_intervalo_pre_assinalado.py:81] [app/ponto/tests/test_intervalo_pre_assinalado.py:117]

**Verificação.** Compilei em memória os oito arquivos do diff, rodei `git diff --check` e executei os 16 testes de `IntervaloPreAssinaladoTest` com substitutos em memória para as dependências de Django e ORM. Os dois testes novos deram RED na base. Os oito patches abaixo passaram em `git apply --check` e as alterações correspondentes produziram os REDs indicados na execução isolada. O runner oficial parou no import de `django.core`. A suíte, o GET/POST integrado, a competência 11 e a medição `540/0/540` ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [nao verificado]

**LEI-AKITA padrao=Single Writer Principle**. [app/ponto/motor_calculo_v2.py:2106] [app/docs/LEIS.md:154]

### Motor e decisões de fixture

| Sítio | Alteração |
|---|---|
| `app/ponto/motor_calculo_v2.py:2106` | A pausa posicional entregue pelo pareador entra no mesmo cálculo de gozo, desconto e devido. |
| `app/ponto/motor_calculo_v2.py:2851` | A coleta R3 acontece antes do rateio. A guarda da entrada já paga e do trecho invertido continua aplicada em `:2897`. |
| `app/ponto/motor_calculo_v2.py:2904` | Uma chamada por jornada prepara as medidas dos pares fechados e dos trechos R3 elegíveis. |
| `app/ponto/motor_calculo_v2.py:2958` | O trecho R3 usa a medida preparada e leva seus valores de pausa ao período aberto. O leitor de insumos do calculador passa pelo ramo de aberto antes de recolher esses campos. A paridade desse leitor para R3 fica [nao verificado]. [app/ponto/calculador/alimentacao.py:98] |

- **Par relâmpago.** Com a janela 02–03, o pareador deixou `00:02 S` e `01:00 E` em turnos distintos na checagem isolada. `par_completo` exige as duas marcas no mesmo turno encerrado. A lista recebe dia `None` e retira o verbo do sinal vizinho. A janela 01–02, aplicada só ao teste dos dois sinais, reuniu as três marcas no mesmo turno na checagem isolada e ficou fora do par de quatro minutos. [app/ponto/turnos.py:1365] [app/ponto/turnos.py:2177] [app/ponto/services/par_relampago_na_lista.py:328] [app/ponto/tests/test_revisar_par_relampago.py:226] [nao verificado]
- **B6, PL, D12F e N12S.** O validador do modelo exige pausa nas jornadas cadastradas dessas fixtures. B6 tem piso de 15 min e as outras três têm piso de 60 min. Declarei 60 min por duração nas quatro e acrescentei quatro controles, de **300, 1.380, 620 e 645 min** trabalhados, com **D=60 e I=0**. Também preservei a fronteira de HE de 10/11 min em D12F com saídas às 20:10 e 20:11. Os controles de fixture pelo runner Django ficam [nao verificado]. [app/escala/models.py:6] [app/escala/models.py:594] [app/escala/models.py:828] [app/ponto/tests/test_o280_bateria_da_lei.py:3680] [app/ponto/tests/test_o280_bateria_da_lei.py:5726]
- **Bob.** O caso 2 passa de 378 para **438 min** e D sem batida de 60 para **0**. O caso 4b passa de 86 para **146 min** e conserva 130 min fora da janela. O caso 8 continua com **291 min** e guarda `(0, 1)` para a pausa que cai dentro do par já pago. Os três números foram reproduzidos com o motor e o pareador na execução isolada. [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:157] [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:202] [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:220]

**PENDENTE DE CORTE — B-I27c.** O asserto original continua em **150 min**. Com o cadastro válido de 60 min por duração, o anexo x₂ registra **90 min** na base. O caso continua pendente para a jornada efetiva de até 240 min, com o mesmo asserto e sem asserto adicional para essa faixa. [app/ponto/tests/test_o280_bateria_da_lei.py:4280] [app/ponto/motor_calculo_v2.py:2120]

### Os 41 vermelhos do anexo x₂

**T** trabalho, **D** desconto, **I** indenização, **N** noturno de relógio/legal e **HE** horas extras. Valores em minutos. A coluna **Entrega** registra os gabaritos da cópia. Execução oficial [nao verificado].

| # | Teste | Antigo | Entrega | Regra | [nao verificado]
|---:|---|---|---|---|
| 1 | F2 Família 1 — `test_o280_bateria_da_lei.py:3666` | T360, I0 | T300, I0 | L-031/L-032, duração |
| 2 | A6 Família 2 — `test_o280_bateria_da_lei.py:3954` | T1020, I60, HE300 | T960, D60, I0, HE300 | L-031/L-032 |
| 3 | A6b Família 2 — `test_o280_bateria_da_lei.py:3960` | T840, I60, HE300 | T780, D60, I0, HE300 | L-031/L-032 |
| 4 | F7e — `test_o280_bateria_da_lei.py:3872` | T630, D0, I60, HE90 | T570, D60, I0, HE90 | L-031/L-032 |
| 5 | A10 — `test_o280_bateria_da_lei.py:3963` | T720, HE0 | T660, HE0 | L-032, previsto zero |
| 6 | F2 Família 4 — `test_o280_bateria_da_lei.py:4402` | T360, N300/342,86 | T300, N300/342,86 | L-032, duração sem posição |
| 7 | F7f — `test_o280_bateria_da_lei.py:4474` | T660, N390/445,71 | T600, N330/377,14 | L-032, janela 01–02 |
| 8 | B-I27c — `test_o280_bateria_da_lei.py:4280` | T150 esperado, T90 no x₂ | T150 esperado, pendente de corte | Decisão 6, T8 |
| 9 | B-I27f 07:00 — `test_o280_bateria_da_lei.py:4322` | T1440, atraso 0 | T1380, atraso 0 | L-032, plantão que cruza |
| 10 | B-I27f 07:30 — `test_o280_bateria_da_lei.py:4322` | T1410, atraso 30 | T1350, atraso 30 | L-032/L-093 |
| 11 | F9c — `test_o280_bateria_da_lei.py:4103` | T300, D0, I0 | T240, D60, I0 | L-084/L-031/L-032 |
| 12 | A9 — `test_o280_bateria_da_lei.py:4874` | T900, CxR0 | T840, CxR0 | L-032 |
| 13 | A6 Absurdo — `test_o280_bateria_da_lei.py:4764` | T1020, I60, HE300 | T960, D60, I0, HE300 | L-031/L-032 |
| 14 | A6b Absurdo — `test_o280_bateria_da_lei.py:4767` | T840, I60, HE300 | T780, D60, I0, HE300 | L-031/L-032 |
| 15 | A7 — `test_o280_bateria_da_lei.py:4770` | T1560 | T1500 | L-032 |
| 16 | A15 — `test_o280_bateria_da_lei.py:4790` | T1439 | T1379 | L-032 |
| 17 | F10e — `test_o280_bateria_da_lei.py:4585` | T660, HE100 feriado 0 | T600, HE100 feriado 0 | L-032/L-085 |
| 18 | I26-A1 — `test_o280_bateria_da_lei.py:5671` | T680, atraso 40 | T620, atraso 40 | L-032/L-093 |
| 19 | I26-A3 — `test_o280_bateria_da_lei.py:5685` | T300, atraso 0 | T240, atraso 0 | L-032, T8 |
| 20 | I26-A4 — `test_o280_bateria_da_lei.py:5707` | T600, antecipada 120 | T540, antecipada 120 | L-032/L-093 |
| 21 | I26-A6 — `test_o280_bateria_da_lei.py:5726` | T730, HE0 | T670, HE0 | L-032, duração |
| 22 | I26-A7 — `test_o280_bateria_da_lei.py:5726` | T731, HE11 | T671, HE0 | L-032, duração |
| 23 | I26-D1 — `test_o280_bateria_da_lei.py:5811` | T426, atraso 234 | T366, atraso 294 | L-032/L-093 |
| 24 | I26-E2 — `test_o280_bateria_da_lei.py:5867` | T630, atraso 30 | T570, atraso 90 | L-032/L-093 |
| 25 | I26-E5 — `test_o280_bateria_da_lei.py:5881` | T540, atraso 120 | T480, atraso 180 | L-032/L-093 |
| 26 | I26-F1 — `test_o280_bateria_da_lei.py:5902` | T705, atraso 15 | T645, atraso 15 | L-032/L-093 |
| 27 | I26-F2 — `test_o280_bateria_da_lei.py:5909` | T690, antecipada 30 | T630, antecipada 30 | L-032/L-093 |
| 28 | I26-F3 — `test_o280_bateria_da_lei.py:5916` | T696, atraso/antecipada 12/12 | T636, atraso/antecipada 12/12 | L-032/L-093 |
| 29 | B-B27 — `test_o280_bateria_da_lei.py:5300` | T540 em 14 ordens, T600 em 4, T300 em 6 | T540 em 18 ordens, T300 em 6 | L-032, janela do par sobrevivente |
| 30 | B-I28 — `test_o280_bateria_da_lei.py:5250` | T735, I60, HE11 | T675, I0, HE0 | L-031/L-032, base HE de 671 |
| 31 | B-P4b — `test_o280_bateria_da_lei.py:5381` | T720, D0, I60 | T660, D60, I0 | L-031/L-032, cópia zerada |
| 32 | B17 jornada — `test_o287_leg2_absurdos_do_esmeril.py:263` | T720, I60 | T660, I0 | L-031/L-032/L-085 |
| 33 | B17 soma das competências — `test_o287_leg2_absurdos_do_esmeril.py:268` | 720 | 660 | L-090, jornada inteira na comp. 10 |
| 34 | B21 jornada — `test_o287_leg2_absurdos_do_esmeril.py:301` | T720, I60, abono 0 | T660, I0, abono 0 | L-031/L-032/L-089 |
| 35 | B21 soma com abono — `test_o287_leg2_absurdos_do_esmeril.py:309` | 720 | 660 | L-089, cancelamento do abono |
| 36 | B19 — `test_o287_leg2_absurdos_do_esmeril.py:202` | T720, I60 | T660, I0 | L-084/L-031/L-032 |
| 37 | B22 — `test_o287_leg2_absurdos_do_esmeril.py:211` | T720, I60, um aberto | T660, I0, um aberto | R3/L-031/L-032 |
| 38 | B32 — `test_o287_leg2_absurdos_do_esmeril.py:223` | FT720 | FT660 | L-086/L-032 |
| 39 | Manter as duas — `test_revisar_par_relampago.py:226` | 2 no primeiro GET, 1 observado no x₂ | 2 antes do POST e 1 depois, fixture 01–02 | Turno comum |
| 40 | Furo só de intervalo — `test_furo_so_intervalo_nao_retem.py:184` | Campos `intervalo` diferentes | Campos iguais, cadastro 60 por janela | DNA e L-033 |
| 41 | Ata legada — `test_ata_legada_sem_acesa.py:23` | `(0, sem cadastro)` | `(60, janela declarada)` | DNA, pontas ausentes e pausas batidas vazias |

O pino de B-I28 agora também cobra que os 11 min da cauda saiam do trabalho. Com os efetivos do caso injetados na execução isolada, a pausa por duração já zerou a HE enquanto a cauda continuou paga. A asserção adicional mantém a mordida na geometria da L-097. [app/ponto/tests/test_o280_bateria_da_lei.py:5257]

### Mutantes

Cada bloco se aplica separadamente a partir da raiz da cópia.

**Saldo novo no R3.** Faz a cauda voltar a consumir 60 min. O controle integral passa de 60/0 para 60/60 e o parcial de 30/30 para 30/60. [app/ponto/tests/test_intervalo_pre_assinalado.py:81]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2961,5 +2961,5 @@
             _saida_base_a = None
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[_d_a])
+                next(medidas_por_dia[_d_a])
                 try:
                     _pc = self.calcular_periodo(_e_a, _s_a, _itv_a)
```

**Pausa posicional ignorada.** Com o vão de 50 min, o primeiro par volta de T120 para T60 e a cauda perde I10. [app/ponto/tests/test_intervalo_pre_assinalado.py:117]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2882,6 +2882,4 @@
                     if _f0_a is not None and _ia.timestamp == _f0_a.timestamp:
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[_d_a] = {pausa[1]: (pausa,)}
                     else:
                         self._dia_aberto_pausa_no_par_pago += 1
```

**Decisão 2 da c54, flag do cadastro.** Força `True` e troca T/D/I de `660/60/0` para `720/0/60`. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2109,4 +2109,5 @@
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
+        indenizavel = True
         pausas_posicionais = pausas_posicionais or {}
         vaos = [pausas_posicionais.get(localizar(entrada), ()) for entrada, _, _, _ in pares]
```

**Decisão 3 da c54, déficit sem tolerância.** Reintroduz dez minutos de tolerância e zera I10 na cauda. [app/ponto/tests/test_intervalo_pre_assinalado.py:117]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2146,4 +2146,6 @@
             devido, sum(m.gozado for m in medidas), desconto_sem_batida, indenizavel or tem_batida,
         )
+        if tem_batida and 0 < suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = indenizado = 0
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
         # Sem vão reconhecido, o maior par fechado carrega a rubrica, como nos controles de dobra.
```

**Decisão 4 da c54, portador da L-131.** Leva I30 ao sucessor do primeiro vão e muda a distribuição `0/0/30` para `0/30/0`. [app/ponto/tests/test_intervalo_pre_assinalado.py:207]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2148,5 +2148,5 @@
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
         # Sem vão reconhecido, o maior par fechado carrega a rubrica, como nos controles de dobra.
-        portador = max((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
+        portador = min((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
                        default=max(range(len(pares)), key=lambda i: pares[i][2][1] - pares[i][2][0]))
         medidas[portador].devido = devido
```

**Decisão 5 da c54, pausa reconhecida no par curto.** Apaga o desconto e troca T/D de `270/60` para `330/0`. [app/ponto/tests/test_intervalo_pre_assinalado.py:173]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2136,4 +2136,6 @@
             desconto = self._intra_real(pausas) + sem_horario
             desconto_base = self._intra_real(pausas_na_base) + sem_horario_na_base
+            if dentro and (s - e).total_seconds() <= 360 * 60:
+                desconto = desconto_base = 0
             sem_batida = desconto if descontar_cadastro else 0
             desconto_sem_batida += sem_batida
```

**Duração declarada ignorada.** Troca T/D de `660/60` para `720/0` com flag `False`. O mesmo desconto é cobrado pelos quatro controles de cadastro. [app/ponto/tests/test_intervalo_pre_assinalado.py:66] [app/ponto/tests/test_o280_bateria_da_lei.py:3680]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2118,5 +2118,5 @@
         tem_batida = any(intervalos for _, _, _, intervalos in pares) or any(vaos)
         descontar_cadastro = not tem_batida and not indenizavel
-        saldo_sem_horario = cadastrado if descontar_cadastro and fonte == 'duracao declarada' else 0
+        saldo_sem_horario = 0
         medidas = []
         bruto = 0
```

**Janela posicionada ignorada.** Apaga a interseção e troca T/D de `660/60` para `720/0`. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2127,5 +2127,5 @@
             bruto_base = max(0, (fim_base - e).total_seconds() / 60)
             bruto += bruto_base
-            pausas = self._intervalos_na_janela(e, s, janelas) if descontar_cadastro else dentro
+            pausas = () if descontar_cadastro else dentro
             pausas_na_base = pausas if fim_base == s else self._intervalos_na_janela(e, fim_base, pausas)
             # L-097(b): a pausa da cauda reduz o trabalho. Só o gozo dentro da base abate o mínimo.
```

## 17/12 17:07 · sessao f5612c077015 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/chamados/signals.py:133

O recorte está na cópia, sem commit. A cascata voltou a agendar a retomada da regularização confirmada após o commit. A costura para destino nulo e o rechaveamento relêem a via sob C antes de escrever. O painel aberto pelo push exibe dia, pergunta e resposta integrais a partir do evento ligado ao histórico. [Retomada](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/signals.py:133) · [Costura](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/services/fio.py:1184) · [Rechaveamento](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/services/fio.py:1343) · [Painel](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/templates/colaboradores/partials/painel_vinculo.html:66) [nao verificado]

O N5 recusa sob C antes da busca direta. A emissão examina os outros dias do mesmo motivo e o repasse desfaz o agregado provisório quando as recusas o deixam sem perguntas. Os dois POSTs gravam a mensagem antes da transição. O passivo usa o universo da cascata em dry por padrão e recusa `--apply` antes de consultar. [N5](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/ponto/management/commands/processar_alertas_avancados.py:100) · [Emissão](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/services/disputa_emissao.py:738) · [Repasse](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/services/disputa_emissao.py:1396) · [POST combinado](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/tests/test_desligado_porta_do_chamado.py:373) · [Passivo](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/chamados/management/commands/reparar_passivo_desligamento.py:23)

### Mutantes e REDs

Os nove diffs unificados passaram em `git apply --check`. Cada arquivo contém um mutante independente.

| Diff | O que devolve e qual teste deve cair | [nao verificado]
|---|---|
| [01 — Portas](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/01_portas.patch:1) | Retira as guardas de `abrir`, `criar`, reuso direto, emissão, pergunta e repasse. Devolve também a canônica encerrada, cujo dia divergente falhou por `sem_dia_na_saida` na k4 e no mutante. `app/chamados/tests/test_desligado_porta_do_chamado.py:51`, `:92`, `:157`, `:245`, `:269` · `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:103`, `:185` · `app/chamados/tests/test_raiz_disputa_costura.py:164` · `app/ponto/tests/test_desligado_recusa_sinalizacao.py:42` |
| [02 — Reabertura](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/02_reabertura.patch:1) | Permite reabrir chamado sem assinatura e disputa com pai assinado. `app/chamados/tests/test_desligado_porta_do_chamado.py:124`, `:157` |
| [03 — Liquidação](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/03_liquidacao.patch:1) | Retira do corte a respondida sem veredito. O teste em memória caiu porque a pergunta continuou viva. O teste ORM compara também o gravado da exportada. `app/chamados/tests/test_os6_relogio_memoria.py:197` · `app/chamados/tests/test_e4b_c12_orm.py:213` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:251` |
| [05 — Retomada](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/05_retomada.patch:1) | Suprime o callback quando a cascata fecha a última disputa. A prova local do receiver observou a perda do agendamento. `app/chamados/signals.py:133` · `app/chamados/tests/test_reg_externa_disputa_beco.py:172` |
| [06 — Costura e rechaveamento](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/06_costura_e_rechaveamento.patch:1) | Retira os vetos pela via relida. As duas portas devolveram sucesso na k4 e no mutante, onde os testes exigem recusa. `app/chamados/tests/test_raiz_disputa_costura.py:178`, `:191` |
| [07 — Informativo](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/07_informativo.patch:1) | Retira do evento o PK do histórico. O teste exige que o painel aberto pelo push mostre a resposta longa e a última pergunta com sua resposta. `app/colaboradores/tests/test_desligamento_liquida_fio.py:280` |
| [Bloqueio 4 — Supressão por motivo](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/bloqueio_4_supressao_por_motivo.patch:1) | Volta a suprimir outros dias do mesmo motivo e deixa passar o repasse vazio. A prova em memória perdeu o segundo dia na k4 e no mutante. `app/chamados/tests/test_cef_c1_sem_banco.py:226` · `app/chamados/tests/test_desligado_porta_do_chamado.py:282` |
| [Bloqueio 5 — Ordem do POST](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/bloqueio_5_ordem_do_post.patch:1) | Tenta mudar o estado antes de gravar a mensagem. O teste cobra a mensagem gravada no detalhe e no fio mesmo quando a transição recusa. `app/chamados/tests/test_desligado_porta_do_chamado.py:373` |
| [04 — Passivo](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/docs/mutantes_desligado_porta_do_chamado/04_passivo.patch:1) | Troca a recusa de `--apply` por retorno silencioso e perde a distinção entre as classificações no dry. `app/chamados/tests/test_reparar_passivo_desligamento.py:20`, `:69` |

Saíram do diff da obra, com conteúdo idêntico a `35ae89c42`, [app/core/tests/testes_sem_relogio.txt:1](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/core/tests/testes_sem_relogio.txt:1) e [app/ponto/tests/test_cadastro_futuro_sem_banco.py:1](/home/ronald/wt-codex-desligado-porta-do-chamado-164842/app/ponto/tests/test_cadastro_futuro_sem_banco.py:1).

**Verificação local.** Passaram 129 testes sem banco. A execução ORM ficou bloqueada porque o Python disponível não importa `django.core`. A materialização da batida após a cascata, a renderização do painel, o SQL do N5 e do dry, as corridas e a comparação do gravado da exportada ficam [nao verificado]. A certificação fica com o Code e o opus. `app/manage.py:11` · `app/chamados/tests/test_e4b_c12_orm.py:204`

## 17/12 17:05 · sessao 6e35ca5703f6 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir a exceção de reversão e separar a medição viva da régua | onde: bin/deploy.sh:156

**BLOQUEIA**

1. **Revert curado só pelo prefixo.** Um commit comum com título `Revert "..."` ou `Reapply "..."` pula os selos. O próprio teste faz isso com `commit --allow-empty`. Revert com título próprio ou integrado por merge cujo HEAD diga `Merge ...` ainda trava se um selo estiver vermelho. Outro produtor real desses títulos [nao verificado]. `bin/deploy.sh:156` `bin/tests/test_deploy_portoes_antes_do_migrate.sh:119`
2. **Regressão nova na volta da cópia.** A cadeia publica a fatia antes do commit. Se a régua falhar e, nesse intervalo, a publicação ficar vermelha, o `trap` restaura os arquivos, mas o novo portão barra o HUP da restauração. Os workers podem ficar com a fatia desfeita, e a cadeia ainda imprime `DESFEITA e recarregada`. A main não tinha esse portão. `bin/molde_fatia/cadeia.sh:25` `bin/molde_fatia/cadeia.sh:48` `bin/deploy.sh:160` `x_1_diff.txt:5`
3. **Inventário ainda derruba a régua.** A régua chama sem argumento. Com `docker info` verde, o inventário roda o checador real e qualquer falha dele ainda derruba a régua. Na jaula, a volta chama sem argumento e tem a saída por dublê quando o Docker não responde. `bin/regua.sh:138` `bin/tests/test_inventario_pessoal_no_commit.sh:125` `bin/tests/test_inventario_pessoal_no_commit.sh:136` `bin/suite_impacto_host.sh:25` `bin/suite_impacto_host.sh:68`
4. **Inventário ainda imprime saída antes de validar.** Com dublê retornando 137, `--viva` imprimiu `INVENTARIO_MODELOS: OK` e terminou 1. Sem rastreio, a mensagem bruta do erro simulado sumiu. Com `bash -x` ou `SHELLOPTS=xtrace`, o caminho com nome sintético apareceu. `bin/tests/test_inventario_pessoal_no_commit.sh:55` `bin/tests/test_inventario_pessoal_no_commit.sh:136`

**Aviso, rc e medição.** O aviso diz `NAO foram medidos`. Se as outras guardas passam, o revert sai 0 e ainda grava o mesmo `0` no histórico e imprime `deploy: OK`. Selo vermelho ou ausente faz o deploy sair 1. Esteira e vigia de logins usam `revert --no-edit` sem `-m`, portanto não revertem merges por essa chamada. A esteira ignora o rc do deploy. O vigia acusa falha e termina 2 pelo alarme. O roteiro de pouso documenta `revert -m 1`. O assunto efetivo e o rc dos `lanca.sh` [nao verificado]. `bin/deploy.sh:92` `bin/deploy.sh:156` `bin/deploy.sh:434` `app/core/esteira_vigia.py:1331` `bin/vigia_logins.sh:87` `app/docs/MODO-CHAT-CODEX.md:70`

A publicação passou com medição e sem expor o nome sintético nas duas formas de rastreio. Ensaio e publicação condicionam o `OK` de `--viva` à leitura do catálogo e à varredura local, respectivamente. `bin/tests/test_publicacao_sem_nome.sh:2` `bin/tests/test_publicacao_sem_nome.sh:194` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:114`

**FILA (5).** `_` no juiz, com ocorrência nos 37 caminhos [nao verificado]. Reload agendado isento. Publicação mede a cópia local. Ensaio imprime nome de banco e linha ofensiva, com nome de pessoa em produção [nao verificado]. `auto_revert` ignora o rc. `bin/nome_no_texto.py:56` `bin/deploy.sh:133` `bin/tests/test_publicacao_sem_nome.sh:195` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:130` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:159` `app/core/esteira_vigia.py:1335`

Hash da cópia, produção e suítes completas [nao verificado].

## 17/12 17:04 · sessao 60cb9b1153fa · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: defasagem comprovada na 11 histórica, impacto atual [nao verificado] | proximo: partes | onde: app/docs/RELATO.md:9345

## 1. Promessa ao DP

Quando um fato muda o cálculo de uma competência aberta, o mensal e o diário gravados se atualizam automaticamente, sem o DP precisar apertar Recalcular. O defeito é de entrega: mudanças de feriado, template, regime ou CCT podiam deixar o gravado velho enquanto a leitura online já dava outro número. A c95 liga essas origens ao escritor. O defeito de apuração de feriado com célula prévia tem destino próprio pelo corte FOLHA-SEM-MOTOR. [app/docs/CORTES.md:671] [app/docs/RELATO.md:9345] [app/core/signals.py:33] [app/escala/services/cadastro_tipo.py:339] [app/colaboradores/services/estrutura.py:19] [app/core/services/aplicacao_convencao.py:101] [app/docs/PROMPTS.md:3736]

A base já tinha o escritor mensal e diário, o botão, a leitura online usada no TXT, o outbox de célula e a releitura de ausências sob trava. A relavra de novembro já usou o escritor real. A comparação direta com a main e com os pais da junção fica [nao verificado]. [app/docs/RELATO.md:9340] [app/ponto/services/fechamento.py:1446] [app/ponto/views.py:1276] [app/folha/views.py:183] [app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8] [app/docs/BACKLOG.md:2667]

## 2. Quanto afeta

Em **24/11/2026**, competência **11**, a relavra de controle sem troca de motor mudou mensal ou diário em **417/602** na sombra, dos quais **133** mudaram só texto ou inconsistência. O ensaio posterior e o apply em produção registraram **349/610**. O hash `d11ce906` identifica a reversão do apply. O hash do código da medida de 417, os minutos agregados e a atribuição a cada falha da fila ficam [nao verificado]. O `69f2c2380` do x_6 é a base c42 da obra. [app/docs/RELATO.md:9339] [app/docs/RELATO.md:9340] [app/docs/RELATO.md:9341] [app/docs/RELATO.md:9345] [x_6_medidas.md:24] [x_6_medidas.md:29]

**Hoje, 09, 10 e 11, colabs e minutos [nao verificado].** O script abaixo mede os campos numéricos do mensal em todas as empresas do tenant da sombra. Conta cada colab uma vez e soma deltas absolutos por rubrica em minutos, sem compensar aumentos com reduções. As rubricas podem se sobrepor. Linha ausente e campo nulo ficam explícitos. Diferenças exclusivas de `DiaPago` ficam fora desse total mensal. Use no shell Django da sombra, schema `juliani`, com o schema compatível com a árvore. O `--rodar` atual importa a lavra e escreve antes de chamar a sonda. Execução [nao verificado]. [app/ponto/services/fechamento.py:674] [app/ponto/services/fechamento.py:814] [app/ponto/services/fechamento.py:1431] [app/ponto/services/fechamento.py:1442] [app/ponto/management/commands/aplicar_09_corte_b.py:71] [app/config/settings/sombra.py:29] [bin/sombra.sh:255] [bin/sombra.sh:624]

```python
import logging
from decimal import Decimal

from django.db import connection, transaction
from django.utils import timezone

from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.models import FechamentoMensal
from ponto.services.fechamento import (
    recalcular_fechamento_mes,
    universo_da_competencia,
)

campos = tuple(campo for campo in CAMPOS if campo not in ("mes", "ano"))
fatores = {
    campo: 1 if campo.startswith("minutos_") else 60
    for campo in campos
    if campo.startswith(("minutos_", "horas_")) or campo == "saldo_banco_horas"
}


def medir(mes, agora):
    gravado = {
        linha["colaborador_id"]: linha
        for linha in FechamentoMensal.objects.filter(mes=mes, ano=2026)
        .values("colaborador_id", *campos)
    }
    universo = set(universo_da_competencia(mes, 2026).values_list("pk", flat=True))
    calculado = recalcular_fechamento_mes(
        mes, 2026, somente_leitura=True, calcular_devido=True,
        propagar_falha=True, agora=agora,
    )
    if calculado.keys() != universo:
        raise RuntimeError("Apuração incompleta")

    so_gravado = gravado.keys() - calculado.keys()
    so_calculo = calculado.keys() - gravado.keys()
    divergentes = so_gravado | so_calculo
    minutos = Decimal(0)
    sem_minuto_comparavel = 0
    for cid in gravado.keys() & calculado.keys():
        for campo in campos:
            antes, depois = gravado[cid][campo], calculado[cid][campo]
            if antes is not None and depois is not None:
                antes, depois = Decimal(str(antes)), Decimal(str(depois))
            if antes == depois:
                continue
            divergentes.add(cid)
            if campo in fatores:
                if antes is None or depois is None:
                    sem_minuto_comparavel += 1
                else:
                    minutos += abs(depois - antes) * fatores[campo]

    return (
        f"{mes:02d}/2026 colabs_diferentes={len(divergentes)} "
        f"minutos_abs_por_rubrica={minutos:.4f} "
        f"so_gravado={len(so_gravado)} so_calculo={len(so_calculo)} "
        f"rubricas_sem_minuto_comparavel={sem_minuto_comparavel}"
    )


logging.disable(logging.CRITICAL)
try:
    banco = connection.settings_dict
    if (banco["NAME"], banco["HOST"]) != ("sombra", "sombra_db"):
        raise RuntimeError("Banco fora da sombra")
    if not connection.get_autocommit() or connection.in_atomic_block:
        raise RuntimeError("A medição exige uma transação própria")
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("Banco ou schema inesperado")
        agora = timezone.now()
        totais = [medir(mes, agora) for mes in (9, 10, 11)]
except Exception:
    raise SystemExit("Medição abortada. Nenhum total publicado.") from None [nao verificado]

print(*totais, sep="\n")
```

## 3. Partes que podem pousar separadamente

| Parte | Cura e arquivos centrais | Migration, dependência e segurança |
|---|---|---|
| **A. Entrega durável** | Identidade da lavra, admissão, retry e baixa pelo outbox existente. `app/ponto/portas/celula.py:1176`, `app/chamados/reconciliador.py:1794`, `app/ponto/services/lastro.py:425`, `app/chamados/veredito_lavrado.py:273`, `app/ponto/services/fechamento.py:1216`. | **Sim**, escala `0046` sobre `0045`. Pode vir primeiro, com o consumidor compatível com os eventos antigos. Segurança da fatia exige prova de concorrência, guarda e volta. [app/escala/migrations/0046_eventocelula_sem_celula.py:5] [app/chamados/reconciliador.py:1816] |
| **B. Fatos que acordam o mensal** | Feriado, template, regime e CCT passam a pedir a relavra. Ausências, férias e justificativas passam a entregar seus efeitos. `app/core/signals.py:33`, `app/escala/services/cadastro_tipo.py:339`, `app/colaboradores/services/estrutura.py:19`, `app/core/services/aplicacao_convencao.py:101`, `app/ponto/services/ausencia.py:1278`, `app/ponto/services/justificativa.py:238`. | **Sem migration própria**. Os pedidos sem célula dependem de A. Segura após preservar a atomicidade do espelho de férias e fechar a ordem de travas. [app/ponto/portas/celula.py:1289] [app/ponto/services/ausencia.py:80] [app/ponto/services/ausencia.py:1568] |
| **C. Prontidão e carimbos** | Distingue projeção vencida de linha legada e muda as condições de aprovar e reabrir. `app/ponto/models.py:471`, `app/ponto/services/fechamento.py:630`, `app/ponto/services/fechamento.py:1638`, `app/folha/export.py:1232`, `app/relatorios/cartao_pela_celula.py:71`. | **Sim**, ponto `0081`. Sem dependência funcional de A. Pouso próprio condicionado ao contrato de negócio e à preservação da comparação dos hashes. [app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:9] [app/ponto/portas/regen_exportada.py:56] |
| **D. Estoque, passivo e operação** | Reconstrução com evidência, backfill e publicação das provas do recálculo manual. `app/ponto/services/fechamento.py:2523`, `app/chamados/management/commands/consumir_eventos_celula.py:33`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:459`, `app/ponto/management/commands/recalcular_fechamento.py:438`. | **Sem migration própria**. A reconstrução usa A. Pode pousar separadamente com prova de volta e apply segregado. A aplicação do passivo espera O317 B1 pelo aval fornecido. [app/ponto/services/fechamento.py:2557] [x_3_backlog.txt:8] |
| **E. Medição** | Ensaio HOJE/NOVO, junção e prova de reversão. `app/scripts/folha_c21_sessao.sh:75`, `app/ponto/tests/folha_c89_sonda.py:517`, `app/ponto/tests/folha_c89_juntar_diff.py:158`. | **Sem migration de produção**. Usa a árvore que certifica. Pouso independente após corrigir a comparação e isolar a importação da lavra. [app/ponto/tests/folha_c89_sonda.py:543] [bin/sombra.sh:624] |

**Menor núcleo da promessa inteira: A + B**, com a proteção da competência exportada e os selos das portas que entram no recorte. A entrega futura e a reconstrução do estoque acumulado têm entradas distintas. A separação dos trechos compartilhados de `fechamento.py` ainda precisa ser certificada na árvore reduzida. [app/docs/LEIS.md:59] [app/docs/LEIS.md:65] [app/ponto/portas/celula.py:1289] [app/ponto/services/fechamento.py:2523] [CLAUDE.md:162]

## 4. Os cinco itens históricos do x_1

| Item | Julgamento pela 7b, main e porta |
|---|---|
| **1. Medição incompleta** | **Bloqueia a prova exigida, E.** Com a coluna temporária removida, a sonda ainda a seleciona; a junção também compara hashes calculados com campos diferentes e pode esvaziar todos os grupos de um ato por uma guarda. A falha pós-rollback é da sonda. O hash compartilhado também serve à porta de regeneração em exportada, portanto a compatibilidade interessa a C. Mesmo defeito na main [nao verificado]. [app/ponto/tests/folha_c89_sonda.py:543] [app/ponto/tests/folha_c89_juntar_diff.py:158] [app/ponto/tests/folha_c89_juntar_diff.py:180] [app/ponto/portas/regen_exportada.py:56] [app/ponto/portas/regen_exportada.py:211] |
| **2. Escrita fora do rollback** | **Bloqueia E como prova de isolamento.** O wrapper preexistente lê produção e escreve arquivos e snapshots **na sombra**, antes da transação da sonda. O lançador novo herda esse efeito. Nenhuma escrita em produção aparece por esse caminho. Igualdade do wrapper com a main [nao verificado]. [app/scripts/folha_c21_sessao.sh:107] [bin/sombra.sh:136] [bin/sombra.sh:157] [bin/sombra.sh:624] |
| **3. Identidade de NOVO** | **Fechado no código, E.** O lançador fixa os dois SHAs e extrai as árvores correspondentes. Sem porta de produção. Defeito equivalente na main e recibo da execução c95 [nao verificado]. [app/scripts/folha_c21_sessao.sh:9] [app/scripts/folha_c21_sessao.sh:19] [app/scripts/folha_c21_sessao.sh:75] |
| **4. Trava da fila** | **Bloqueia a certificação de A.** A trava de linha existe no produto e o cron chega ao consumidor. O teste mantém a trava real do colaborador antes de reler a fila, então uma única execução do efeito não demonstra que retirar a trava da fila faria o teste falhar. Defeito em produção, mutante e equivalência na main [nao verificado]. [app/chamados/reconciliador.py:1588] [app/chamados/reconciliador.py:1816] [app/ponto/tests/test_folha_online_defasagem_c66.py:36] [app/ponto/tests/test_folha_online_defasagem_c66.py:62] [app/config/crons.py:429] | [nao verificado]
| **5. Sonda dentro do serviço** | **Fechado na c95, E.** A previsão de teste é importada pela sonda. O serviço de cadastro executa a regeneração. A rotina de medição citada fica sem porta produtiva na cópia. Mesmo defeito na main [nao verificado]. [app/ponto/tests/folha_c89_sonda.py:386] [app/ponto/tests/folha_c20_custo_e_diff.py:275] [app/escala/services/cadastro_tipo.py:339] | [nao verificado]

Os dois bloqueios de **produto** que completam a contagem atual do x_1 ficam em **B**. A invalidação pode tentar Empresa depois de Colaborador, e `_abrir_ato` confere o colaborador sem conferir se a empresa relida é a travada. No espelho real de férias, os INSERTs podem comitar em autocommit antes da leitura em lote. O teste chamado de espelho chama `criar_ausencia` diretamente e deixa `_acorda` no padrão. As duas rotas existem em produção. Ocorrência real e equivalência na main [nao verificado]. [app/ponto/services/ausencia.py:80] [app/ponto/services/ausencia.py:95] [app/ponto/services/fechamento.py:2120] [app/ponto/services/ausencia.py:1568] [app/ponto/services/ausencia.py:1583] [app/ponto/tests/test_lost_update_ausencia_c10.py:134] [app/ferias/models.py:444] [app/ponto/views.py:2476] [nao verificado]

## 5. Decisão

**DECIDIDO PELA LEI, 7b e PARADA 3: partes, como recomendação condicionada à medida | contestavel.** Pelo corte informado, a escolha definitiva espera os colabs e minutos das três competências. Ordem proposta após a medida: **E** para a prova, **A → B** para a cura, **C** em aceite separado e **D** por último, com O317 B1 antes do apply do passivo. L-096 pede troca inteira do contrato estrutural escolhido. A 7b permite registrar o saldo fora dele e exige fechar os bloqueios e o PRONTO de cada fatia. Para A, a volta do schema exige tratar todas as linhas com `celula_id=NULL`, inclusive as baixadas. [CLAUDE.md:162] [CLAUDE.md:168] [CLAUDE.md:212] [CLAUDE.md:233] [app/docs/LEIS.md:116] [app/docs/LEIS.md:159] [app/escala/migrations/0046_eventocelula_sem_celula.py:8] [app/chamados/reconciliador.py:1905] [x_3_backlog.txt:8]

**Mudanças de regra a apartar em C.** A c95 recusa aprovação e reabertura sob guarda e muda a prontidão para tratar projeção vencida como cega. São mudanças no que o DP pode fazer ou vê. Corte literal específico para essas mudanças [nao verificado]. O comando também conserva um caminho de escrita em exportada fora da guarda, com motivo e operador. Esse caminho precisa ficar fora do apply desta obra pelo corte fornecido. [app/ponto/services/fechamento.py:1651] [app/ponto/services/fechamento.py:1666] [app/folha/export.py:1232] [app/ponto/management/commands/recalcular_fechamento.py:456] [CLAUDE.md:189] [x_3_backlog.txt:6]

## 17/12 17:01 · sessao cb03a4df6a91 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: provar o zero pela cobertura do dia e pela célula antes e depois do Salvar | onde: app/escala/services/fase_na_tela.py:249

## BLOQUEIO

1. **Ainda há zero falso com vínculo ativo sem fim.** Reaproveite o cenário do teste da c8 em 20/10: ativo 12x36 iniciado em 10/10, sem fim, âncora em 12/10, sem foto, sem calendário padrão e proposta declarada `D = âncora = 10/10`. Acrescente um vínculo anterior encerrado em 09/10 e uma célula **gerada** de 16/10, `trabalha=True`, ainda carimbada pelo anterior. O lote conta 16/10 como plantão pela célula, e a proposta conta o mesmo dia pela paridade. O vínculo anterior começa antes do ativo e fica fora de `outros_inicios`. Todas as guardas passam e o GET afirma zero. Para o juiz do dia, porém, a geradora está fora da vigência e 16/10 está sem dono. O POST escolhe `atualizar` porque a âncora mudou. Em competência aberta, a regeneração troca a geradora da célula para o ativo mesmo com `trabalha=True` dos dois lados. A releitura passa a reconhecer o plantão coberto. A grade simplificada já existia na base. A afirmação categórica de zero é nova. `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/escala/models.py:1233`, `app/escala/services/fase_na_tela.py:193`, `app/escala/services/fase_na_tela.py:249`, `app/colaboradores/views_fase.py:118`, `app/escala/alimentacao.py:281`, `app/colaboradores/services/vinculo.py:136`, `app/colaboradores/services/vinculo.py:344`, `app/ponto/portas/celula.py:337`

   O mesmo cálculo perde uma segunda distinção. Nesse cenário, uma célula gerada de 11/10 com `trabalha=None` fica fora do conjunto de plantões, assim como a folga proposta. O POST pode gravar `False` nesse dia. A prévia chama ambos de folga, embora o campo distinga indeterminação de folga. Falta um selo **GET → POST → releitura** com geradora vencida e outro com `None → False`. Ocorrência em produção [nao verificado]. `app/escala/models.py:1836`, `app/escala/services/fase_na_tela.py:202`, `app/templates/colaboradores/partials/_calendario_fase.html:7`, `app/ponto/portas/celula.py:345`

## FILA

1. **Exportada, célula editada e folga — c6 item 1.** Nos três rádios, a partir de D, a grade e os furos projetam o ciclo do template com a âncora da opção. O cadastro pode mudar em competência exportada, enquanto a porta pula dias com TXT vigente ou holerite publicado e informa os barrados depois do clique. Em dias abertos, conserva a célula editada e usa a foto de folgas quando recalcula. O selo O207 demonstra o caso exportado com DNA preservado e aviso depois do POST. A c8 pode calar o zero por causa da foto, mas a grade e os furos continuam aritméticos a partir de D. `app/colaboradores/views_fase.py:93`, `app/escala/services/fase_na_tela.py:235`, `app/escala/services/fase_na_tela.py:244`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `app/escala/models.py:1438`, `app/colaboradores/services/vinculo.py:356`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`

2. **Outras recusas e histórico — c6 item 2.** Para a proposta 12x36, a tela antecipa o piso. Permissão de edição, posto, desligamento e âncora continuam julgados no POST. Sem ativo, escolher um template 12x36 permite propor criação, cala o zero e deixa a grade anterior a D sem plantões, mesmo se havia um encerrado. Com ativo, o calendário anterior a D e a janela de furos ainda podem consultar o vínculo errado. `app/colaboradores/views_fase.py:38`, `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:98`, `app/colaboradores/views.py:424`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:146`, `app/escala/services/fase_na_tela.py:185`, `app/escala/services/fase_na_tela.py:236`, `app/escala/services/fase_na_tela.py:248`

3. **POST do drawer preso à linha da lista — c6 item 3.** O formulário continua mirando `#row-<cid>`. Onde essa linha faltar, o HTMX emite `htmx:targetError` antes do envio. O swap da fase e do botão tem alvos próprios. O defeito herdado é no submit de escala, depois desse swap. O smoke existente exercita a caixa de folgas nas duas cascas e na lista. Swap seguido de submit de escala no navegador [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/templates/colaboradores/partials/vinculo_row.html:2`, `app/templates/colaboradores/partials/_fase_12x36.html:3`, `app/templates/colaboradores/partials/_fase_12x36.html:60`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:411`

4. **Tipo proposto fora de 12x36 — c6 item 4.** O 24x48 continua com três rádios e projeção `% 2`, enquanto o vínculo calcula `% 3`. Resumo, piso antecipado, zero e legenda nova só saem para proposta 12x36. Ciclo sem fase devolve Salvar e reabre D para edição, com piso no POST. Se apenas o vínculo atual for de outro tipo, a proposta 12x36 usa o previsto dele antes de D e cala o zero pela diferença de tipo. `app/escala/services/fase_na_tela.py:20`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1431`, `app/colaboradores/views_fase.py:52`, `app/colaboradores/views_fase.py:98`, `app/escala/services/fase_na_tela.py:249`, `app/templates/colaboradores/partials/_fase_12x36.html:55`

5. **Relógios independentes dentro do ato — c6 item 5.** Piso, validação da âncora, impacto, executor, cópia da foto e reconciliação ainda leem `localdate()` em pontos distintos. Em Salvar folgas, a sincronização do calendário pode ler antes do `hoje` usado pelo histórico e pelos dois meses. Um ato que cruza a meia-noite local pode usar dois dias civis. Sobrou relógio do processo no editor de tipo, onde a view escolhe o mês pela data local e a grade marca hoje com `date.today()`. A porta separada de reparo de vigência impossível também usa `date.today()` no histórico e data local no suplemento. Os parciais do vínculo recebem as datas da view. `app/colaboradores/services/vinculo.py:88`, `app/escala/models.py:1104`, `app/escala/services/impacto_troca.py:28`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/services/vinculo.py:213`, `app/colaboradores/services/vinculo.py:480`, `app/colaboradores/services/vinculo.py:755`, `app/colaboradores/services/vinculo.py:767`, `app/colaboradores/services/pos_vinculo.py:62`, `app/colaboradores/views.py:246`, `app/colaboradores/views_fase.py:146`, `app/escala/services/fase_na_tela.py:290`, `app/templates/colaboradores/partials/_calendario_fase.html:12`

## Campos, opções e porta

| Opção | `data_inicio` enviado | `data_ancora` enviada |
|---|---|---|
| Mudança | Vigência inferida das batidas, limitada a hoje. | Marcação ou sugestão da fase. `app/colaboradores/views_fase.py:58`, `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:93` |
| Vínculo | Início da vigência que cobre o plantão contraditório. Sem cobertura, tenta o menor início cadastrado e por fim usa D da mudança. | A mesma âncora da opção Mudança. `app/colaboradores/views_fase.py:75`, `app/colaboradores/views_fase.py:93`, `app/escala/services/fase_na_tela.py:157` |
| Declarada | Data informada, com D da mudança como valor inicial. | A própria data declarada. `app/colaboradores/views_fase.py:83`, `app/colaboradores/views_fase.py:90` |

- **Quem escreve e lê.** O painel inicial lê o cadastro para preencher os campos. O GET lê a data recebida para limitar a marcação e monta as três propostas. O parcial escreve D no campo do formulário e renderiza a âncora oculta. A view do POST entrega ambos a `julgar_vinculo`. O executor grava `data_inicio` na criação e `data_ancora_colaborador` na criação ou atualização. O início governa a cobertura, e a âncora governa a fase. O chat, a régua de defesa e o comando de censo também chamam a porta. `app/templates/colaboradores/partials/painel_vinculo.html:157`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/colaboradores/views_fase.py:56`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:54`, `app/colaboradores/views.py:453`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:299`, `app/colaboradores/services/vinculo.py:306`, `app/escala/alimentacao.py:222`, `app/escala/models.py:1431`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/escala/regua_defesa.py:311`, `app/ponto/management/commands/censo_fase_12x36.py:427`
- **Piso e recusa.** GET e POST usam o início da janela anterior pelo corte da empresa e o mesmo formatador. A comparação continua estrita, `D < piso`, e a igualdade passa. A ordem segue parse, piso, posto, desligamento, escolha entre `no_op`/atualizar/criar e validação da âncora. A mensagem do piso é a mesma. A mudança de `date.today()` para `localdate()` pode mudar a decisão perto da virada. `hoje=None` é uma recusa do auxiliar, cujo argumento é obrigatório. `app/ponto/janelas.py:62`, `app/ponto/janelas.py:78`, `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:136`, `app/colaboradores/services/vinculo.py:151`, `app/colaboradores/views_fase.py:105`, `x_1_diff.patch:1`
- **`dias_que_mudam`.** `calendario_de_fase` produz a diferença simétrica dos conjuntos quando passam as guardas de ativo, mesmo tipo, cobertura de D, fim nulo, ausência de foto, dispensa de cópia e ausência de outro vínculo que a porta possa reaproveitar em D. A view lê o resultado da opção selecionada e dá prioridade ao aviso de mês inteiro anterior a D. Uma recusa pelo piso conserva D, grade e furos hipotéticos. Com as guardas conservadoras, a tela também pode calar o zero em um `no_op` efetivo, por exemplo, na repetição exata de um vínculo com foto. `app/escala/services/fase_na_tela.py:245`, `app/escala/services/fase_na_tela.py:275`, `app/colaboradores/views_fase.py:104`, `app/colaboradores/services/vinculo.py:136`

## Lote, relógio e Salvar

- **Lote contra dia a dia.** Para a mesma instância e com o mesmo estado dos dados, `plantoes_do_vinculo_no_mes` recolhe os dias em que `eh_dia_trabalho` devolve `True`. Célula gravada `True`, `False` ou `None` tem precedência; o conjunto retém só `True`. Sem célula, num 5x2 que trabalharia na data, o feriado do município do vínculo vira folga com `trabalha_em_feriado=False`; com `True`, vale o ciclo. Feriado, por essa regra, só afeta 5x2, 6x1 e semanal. O lote e o diário consultam o mesmo predicado e o mesmo lugar. `app/escala/services/fase_na_tela.py:187`, `app/escala/services/fase_na_tela.py:198`, `app/escala/models.py:31`, `app/escala/models.py:1226`, `app/escala/models.py:1511`, `app/escala/models.py:1540`, `app/core/feriados.py:101`, `app/core/feriados.py:124`
- **Folgas de um mês para outro.** As células são carregadas só no mês visível. As folgas cobrem o mês com margem de 31 dias em cada ponta, arredondada a meses inteiros. Com foto própria, uma referência do mês está a no máximo 30 dias. A folga vizinha pode vencer, inclusive 30/09 para 01/10, 01/11 para 31/10 e nos saltos janeiro–março. Uma referência a 31 dias já perde, e o empate escolhe a mais antiga. Sem folga própria no mês, a vizinha sozinha não ativa a foto e vale a âncora válida. O contraexemplo ao **previsto real do dia** é 03/10 sem célula: o vínculo encerrado de 01 a 09/10, ancorado em 01/10, dá plantão. O lote do ativo iniciado em 10/10, ancorado nos pares, dá folga. `app/escala/services/fase_na_tela.py:187`, `app/escala/alimentacao.py:83`, `app/escala/alimentacao.py:297`, `app/escala/models.py:1422`, `app/escala/models.py:1493`, `app/colaboradores/tests/test_fase_12x36_tela.py:538`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`
- **Os dois bloqueios da c6.** O caso específico do ativo com fim em 15/10 foi fechado. O GET cala o zero, e o teste mostra que o POST limpa o fim e materializa o plantão de 16/10. Os meses da foto também foram alinhados: às 22h locais de 31/12, com o processo em 01/01 UTC, o painel, Salvar folgas e a cópia do padrão usam dezembro e janeiro. Para o piso do corte 15, às 22h locais de 14/10, GET e POST usam 14/10 e piso 15/08. À 1h local de 15/10, usam piso 15/09. A configuração fixa `America/Sao_Paulo` e `USE_TZ=True`. A linha interna do Django que ajusta o fuso do processo e o fuso efetivo em produção [nao verificado]. `app/escala/services/fase_na_tela.py:249`, `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:249`, `app/colaboradores/views.py:248`, `app/colaboradores/views.py:287`, `app/colaboradores/services/vinculo.py:181`, `app/config/settings/base.py:94`
- **Um botão por painel montado.** A lista e o drawer processam o mesmo painel. Retrato, Retenção e Tarefa do Dia apontam para a rota do vínculo, e as duas cascas web incluem o drawer. O HTML inicial tem um Salvar de escala. O OOB substitui o alvo por um `div` vazio na recusa e repõe um botão com o `onclick` de trilha no aceite ou no ciclo sem fase. Após aplicar o alvo vazio, o formulário fica sem submit de escala e tem mais de um campo que bloqueia o Enter implícito. Se um POST com D recusado chegar, o juiz rejeita mesmo sem `modo`, cujo default é `direto`. Enter no navegador e comportamento do cliente nativo [nao verificado]. `app/templates/colaboradores/vincular.html:145`, `app/templates/core/_drawer_generico.html:26`, `app/folha/retrato_folha.py:1003`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:941`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/colaboradores/partials/painel_vinculo.html:142`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_fase_12x36.html:46`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/colaboradores/services/vinculo.py:86`, `app/api/views.py:888`

## Selos, leis e censo

- **O que a prova da c8 registra.** O anexo relata 1.821 testes verdes e um teste falho em cada um dos quatro mutantes. `m01` atinge o selo que primeiro exige zero sem fim e, depois, exige a supressão do zero diante do plantão materializado. `m02` e `m03` atingem a comparação dos dias renderizados com as duas fotos gravadas, com relógio do processo deslocado. `m04` atinge o cenário de D dentro do vínculo anterior. Os nomes batem com as asserções. O trecho do log não traz o traceback nem o patch executável dos mutantes [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:4`, `x_9_red.txt:6`, `x_9_red.txt:8`, `app/colaboradores/tests/test_fase_12x36_tela.py:119`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`
- **O que os outros selos cobrem.** Há asserções específicas para `hoje` obrigatório e não nulo, relógio único do GET, véspera e igualdade no piso, GET/POST na virada, cópia dezembro–janeiro, D e âncora por rádio, quatro bordas de folga, tipo/paridade, foto, cópia, reaproveitamento, conjuntos com mesmos totais, feriado e precedência de célula, mês anterior, legenda e fragmento do botão. O controle que exige zero para paridade igual protege a presença do aviso. Vermelho isolado de cada asserção além dos quatro mutantes anexados [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:395`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_fase_12x36_tela.py:472`, `app/colaboradores/tests/test_fase_12x36_tela.py:487`, `app/colaboradores/tests/test_fase_12x36_tela.py:538`, `app/colaboradores/tests/test_fase_12x36_tela.py:572`, `app/colaboradores/tests/test_fase_12x36_tela.py:586`, `app/colaboradores/tests/test_fase_12x36_tela.py:618`, `app/colaboradores/tests/test_fase_12x36_tela.py:634`, `app/colaboradores/tests/test_fase_12x36_tela.py:657`, `app/colaboradores/tests/test_fase_12x36_tela.py:711`, `app/colaboradores/tests/test_fase_12x36_tela.py:726`
- **Limites dos falsos e mutantes faltantes.** O histórico anterior é entregue isoladamente ao juiz, o teste de virada do piso substitui o executor, a foto isolada observa chamadas e o feriado usa posto sem município. O selo do botão lê HTML. Além dos mutantes do bloqueio, faltam trocar o município do vínculo pelo do cadastro com os dois diferentes, retirar o OOB e verificar **recusa → aceite → submit** no DOM de cada carregador, e trocar só a data do histórico de Salvar folgas. O teste dos meses compara dias da foto, e o selo geral de relógio aceita um `freeze_time` em qualquer ponto do arquivo. `app/colaboradores/tests/test_fase_12x36_tela.py:331`, `app/colaboradores/tests/test_fase_12x36_tela.py:432`, `app/colaboradores/tests/test_fase_12x36_tela.py:472`, `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `app/colaboradores/tests/test_fase_12x36_tela.py:657`, `app/colaboradores/tests/test_fase_12x36_tela.py:726`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`, `app/colaboradores/views.py:248`, `app/core/tests/test_selo_teste_sem_relogio.py:28`
- **Dependências e classes de reprovação.** O selo antigo de um botão continua aplicável. O teste de “Rejulga todos os dias” passou a selecionar Vínculo aceito. O editor de tipo compartilha a grade e segue sem a nova legenda. Piso e feriado têm juiz comum. A escrita de escala segue na porta, e D e âncora mantêm funções distintas. A derivação paralela restante é usar o conjunto binário da prévia para afirmar o efeito da regeneração, que julga cobertura, origem da célula e trabalho indeterminado. Isso atinge L1 e L2 no bloqueio. L4 funciona para o piso após o OOB, com as limitações herdadas da fila. Os novos textos de estado saem da view e a legenda do componente, conforme L7. A confirmação segue inline, conforme L8. Latência para avaliar L5 [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:184`, `app/colaboradores/tests/test_fase_12x36_tela.py:264`, `app/colaboradores/views_fase.py:110`, `app/colaboradores/views_fase.py:150`, `app/colaboradores/views.py:465`, `app/escala/services/fase_na_tela.py:249`, `app/ponto/portas/celula.py:337`, `app/templates/colaboradores/partials/_calendario_fase.html:24`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/docs/LEIS-UI.md:12`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:56`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`
- **Pergunta 10.** `_dispensa_copia_do_calendario_padrao` responde outra pergunta: a data bate com a chave que a porta usa para reaproveitar o cadastro e esse cadastro já tem calendário próprio, ou o tipo carece de padrão? A igualdade identifica a linha reaproveitável. A cobertura de D vai à juíza `vinculo_cobre_a_data`. A guarda `data_fim is None` trata a possibilidade de o POST limpar o fim, inclusive quando o vínculo já cobre D. O censo agrupa comparações pelo nome do objeto na função. A leitura estática em memória retornou zero achados nesse arquivo na c8 e voltou a apontar `calendario_de_fase` tanto ao recolocar a igualdade de cópia na função quanto ao restaurar a comparação direta de início. A extração evita um falso positivo de cobertura. O auxiliar ainda espelha parte do contrato de reaproveitamento e cópia do escritor, e por isso serve de guarda conservadora do zero. `app/core/censo_pergunta2.py:86`, `app/escala/services/fase_na_tela.py:206`, `app/escala/services/fase_na_tela.py:249`, `app/escala/alimentacao.py:213`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:175`, `app/colaboradores/services/vinculo.py:296`

O laudo anexado cita 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente e 63 abaixo do piso. Para as 20 restantes, aceite efetivo, dias regeneráveis e impacto em valores [nao verificado]. A conferência foi estática, em série e só de leitura. Identidade do hash por Git, execução local da suíte e navegad

[truncado em 20000 de 20096 caracteres]

## 17/12 17:00 · sessao 4a6655513e79 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e o mutante | onde: bin/tests/test_publicacao_sem_nome.sh:2

O diff está na cópia. O selo executa `set +x` logo após o shebang. O caso novo compara o `rc` de `--viva` com e sem rastreio e procura o nome sintético na saída combinada. Esse nome também está no caminho público da fixture. [Cura](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:2) · [Fixture](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:59) · [Caso](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-165757/bin/tests/test_publicacao_sem_nome.sh:100)

**BASE com o caso novo — rc 1** (`bin/tests/test_publicacao_sem_nome.sh:109`)

```text
RED portas da publicacao (bash -x): o rastreio mostrou o nome sintetico (rc=0, sem rastreio=0)
RED portas da publicacao (SHELLOPTS=xtrace): o rastreio mostrou o nome sintetico (rc=0, sem rastreio=0)
  RED: portas da publicacao
medicao viva: execute com --viva na raiz viva.
test_publicacao_sem_nome: RED (1)
```

**Entrega — rc 0** (`bin/tests/test_publicacao_sem_nome.sh:265`)

```text
medicao viva: execute com --viva na raiz viva.
test_publicacao_sem_nome: OK -- candidata: sinteticos e conferencia da mascara
```

O caso também saiu com `rc=1` nas duas formas de rastreio ao mover provisoriamente `set +x` para logo após a atribuição de `DEST`. Nesse ensaio, o caminho público apareceu no rastreio antes da coleta. `bin/tests/test_publicacao_sem_nome.sh:109` `bin/tests/test_publicacao_sem_nome.sh:142`

**Mutante aplicável com `git apply`**

O mutante remove `set +x`. Aplicado sobre a entrega, produziu as mesmas duas mensagens RED da BASE e saiu com `rc=1`. A cura foi restaurada e o selo voltou a sair com `rc=0`. `bin/tests/test_publicacao_sem_nome.sh:2` `bin/tests/test_publicacao_sem_nome.sh:109` `bin/tests/test_publicacao_sem_nome.sh:265`

```diff
diff --git a/bin/tests/test_publicacao_sem_nome.sh b/bin/tests/test_publicacao_sem_nome.sh
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -1,5 +1,4 @@
 #!/usr/bin/env bash
-set +x
 # SELO DE HOST: publicacao com nome de colaborador (completo OU primeiro) = VERMELHO.
 #
 # VAZAMENTO-RELATO (corte Ronald 26/09): o RELATO no repo publico ficou com nomes de
```

Produção e suíte completa [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_publicacao_sem_nome.sh:2, testemunha=bin/tests/test_publicacao_sem_nome.sh:100, RED=_prova_portas_publicacao em bin/tests/test_publicacao_sem_nome.sh:109, quem-mais-le=pipe do juiz em bin/tests/test_publicacao_sem_nome.sh:171, juizes novos=0, padrao=n/a (instrumento)

_3894 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
