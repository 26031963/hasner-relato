# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 03:57** · publicado em **19/12/2026 03:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 03:57 · sessao cb8bdfb6d924 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs ORM, mutantes M1–M13, suíte e DIFF das competências 10–12 | onde: app/ponto/turnos.py:1942

## 1. Construção entregue

- A guarda após O68b e O95 publica os fechos certificados que atravessam segmentos. O fecho local e a composição usam o mesmo escritor. `app/ponto/turnos.py:1178-1182,1537-1568`.
- Cada segmento executa uma chamada ao pareador. A composição exige concordância dos proprietários, identidade das peças, dias julgados, fatos do aviso e multiplicidade unitária das PKs envolvidas. `app/ponto/turnos.py:1942-1990,2067-2075`.
- R4 literal passa ao gabarito fechado em D, 780/732. O adversarial conserva a separação. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,478-495`.
- As consultas estreitas conferem também os dias esvaziados, as PKs e o C9. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`.

## 2. RED-CERTO

Conferi as funções da BASE e da saída em memória, executando as asserções dos 18 métodos de virada com alimentação substituída por objetos em memória. Col129 e misto foram reproduzidos com as marcas e vigências das fixtures, sem ata.

Os vermelhos ORM fornecidos constam do anexo x_2, recibo `2d5fb1d2`, nas linhas 557 e 801 de `test_teto_vira_aviso.py`. A execução ORM da BASE `0e04c567`, a suíte da saída e a lavra efetiva estão [nao verificado].

Referências da tabela:

- T = `app/ponto/turnos.py`
- O = `app/ponto/tests/test_o142_turno_invariante_na_janela.py`
- C = `app/ponto/tests/test_teto_vira_aviso.py`

| RED ou controle | BASE | Saída observada em memória |
|---|---|---|
| Col129 25/10 (`C:557`) | Separado 780/732. `BASE T:1547-1558` | Fechado em D, PKs únicas. `T:1972-1990` |
| Misto (`C:794-820`) | Dois separados. `BASE T:1547-1558` | 23/10 separado, 25/10 fechado, quatro PKs presentes. `T:1980-1990` |
| R4 literal (`O:386`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1972-1990` |
| Templates diferentes (`O:395`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1965-1989` |
| Três vínculos sem concorrência (`O:469`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1973-1989` |
| Duas órfãs (`O:438`) | Vermelho, 3 != 2. `BASE T:1547-1558` | E–S1 fechado, S2 órfã. PKs únicas. `T:1965-1989` |
| Dissenso com peças vivas (`O:404`) | Aberto e órfã, sem C9. `BASE T:1368-1374,1547-1558` | Mesmo resultado. Só A certifica. `T:1973-1981` |
| Dissenso de PK interna (`O:423`) | Separado 870/732. `BASE T:1375-1393,1514-1517` | Separado. A certifica `[E]`, B certifica `[E,S1]`. `T:1947-1949,1965-1976` |
| Dia sem dono (`O:415`) | Separado 780/732. `BASE T:1967-1982` | Separado 780/732. `T:2070-2073` |
| Três vínculos com concorrência (`O:452`) | E reivindicada duas vezes. `BASE T:1297-1300,2001-2013` | Fecho recusado, multiconjunto herdado conservado. `T:1951-1970` |
| R1 (`O:352`) | Separado 1530/1560, 1561 sem C9. `BASE T:1991-1994,1547-1558` | Mesmo resultado. `T:2050-2054,1973-1981` |
| R2 (`O:367`) | Aberto e órfã, PKs únicas, sem C9. `BASE T:1368-1374` | Mesmo resultado. `T:1378-1384,2070-2073` |
| R3 (`O:377`) | E aberta, S2 órfã, saldo herdado de S1. `BASE T:459-477,2008-2013` | Mesmo resultado. `T:460-477,2070-2073` |
| R4 adversarial (`O:478`) | Separado 1320/732. `BASE T:1547-1558` | Separado. `T:1962-1964,2050-2054` |
| Dia divergente com dois pendentes (`O:487`) | Separado 1050/732. `BASE T:1547-1558` | Separado, ambos propõem fecho D+1. `T:1962-1964` |
| R5 (`O:497`) | Fecho local 780/732. `BASE T:1547-1554` | Mesmo fecho. `T:1557-1561,1178-1182` |
| R6 (`O:540`) | Fecho 1380, saldo herdado de S2. `BASE T:1444-1485,2008-2013` | Mesmo resultado. `T:1453-1494,2070-2073` |
| Foto diária (`O:318-330`) | D+1 contém S no R4 literal. `BASE T:2008-2013` | D+1 vazio, D fechado nas duas consultas. `T:2073,3336-3344` |

Os controles de duração, fecho anterior e par degenerado passaram pelas asserções executadas em memória na BASE e na saída. `O:507-538,558-570`.

## 3. D4

**A main 1cce2d11c também perde S** no dissenso sem peça proprietária da seção 2 de x_1.

A separa E/S pelo teto. B absorve S pela pausa. O95 conserva o aberto. O filtro descarta a órfã de A e o aberto de B que contém S. A leitura da main e a execução isolada confirmam a perda herdada. `1cce2d11c:app/ponto/turnos.py:1365-1383,1453-1463,1949-1963`.

A saída conserva esse resultado. A ocorrência na frota está [nao verificado]. `app/ponto/turnos.py:1965-1970,2070-2073`.

O controle de três vínculos com reivindicação concorrente conserva o multiconjunto já duplicado para provar que a guarda impede materializar aquele fecho. `O:452-467`.

## 4. Mutantes

Os 13 diffs passaram `git apply --check` e produziram falha de asserção com a alimentação em memória. Aplicar cada bloco independentemente sobre a saída. Certificação ORM das mortes [nao verificado].

### M1 — Manter somente a guarda local

Matam R4 literal, col129 e misto. `O:386-393`, `C:557,807`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2070,7 +2070,6 @@
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
-    out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
 
```

### M2 — Exigir igualdade do template

Mata `test_MORDE_templates_diferentes_com_mesmo_fecho_certificado`, pela permanência das duas peças. `O:395-402,310`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2044,6 +2044,7 @@
     # por segmento (DNA v1 em 4-tupla perderia o 2o intervalo), e quem tem intervalo2 passa `None`.
     out = []
     adiados = []
+    primeiro_template = None
     for seg_ini, seg_fim, _dono_id, esc in segmentos:
         # filtro GROSSO por datetime aware (contract no_batida_date: date-keying
         # fino e' do parear_turnos; aqui so recorte de segmento com pad)
@@ -2068,8 +2069,11 @@
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
-        if esc is not None:
-            adiados.extend(julgados.fechos_adiados)
+        if esc is not None and julgados.fechos_adiados:
+            if primeiro_template is None:
+                primeiro_template = esc.tipo_escala
+            if esc.tipo_escala == primeiro_template:
+                adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
```

### M3 — Aceitar somente o certificado de A (condição 2)

Mata `test_controle_dissenso_com_as_duas_pecas_proprietarias`, pelo fecho indevido. `O:404-413,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1977,7 +1977,7 @@
 
     retirados = set()
     for (i, j, dia, _bordas, teto_s, vao_s), lados in votos.items():
-        if len(lados) != 2:
+        if 'aberto' not in lados:
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
```

### M4 — Aceitar somente o certificado de B

Mata R1, pelo fecho indevido com S em D+2. `O:352-365,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1977,7 +1977,7 @@
 
     retirados = set()
     for (i, j, dia, _bordas, teto_s, vao_s), lados in votos.items():
-        if len(lados) != 2:
+        if 'orfa' not in lados:
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
@@ -1985,7 +1985,7 @@
         saida = _copy.copy(orfa.saida)
         saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
-        turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
+        turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['orfa'], teto_s, vao_s)
         retirados.add(j)
     return [t for j, t in enumerate(turnos) if j not in retirados]
 
```

### M5 — Retirar a igualdade do dia do aberto e do fecho (condição 1)

Mata `test_controle_dia_do_fecho_diverge_nos_dois_pendentes`. O novo controle garante ambas as testemunhas do fecho indevido em D+1. `O:487-495,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1959,8 +1959,7 @@
 
     votos = {}
     for aberto, orfa, dia, marcos, teto_s, vao_s in adiados:
-        if (dia != aberto.data_turno
-                or orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1)):
+        if orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1):
             continue
         chave_aberto, chave_orfa = assinatura(aberto), assinatura(orfa)
         i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
```

### M6 — Retirar multiplicidade global (condição 3)

Mata `test_controle_tres_vinculos_com_reivindicacao_concorrente`, pelo fecho apesar da reivindicação concorrente. `O:452-467,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1966,7 +1966,7 @@
         i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
         pe, ps = chave_aberto[-1], chave_orfa[-1]
         if (i is None or j is None or aberto.entrada.pk not in pe or orfa.saida.pk not in ps
-                or any(pk is None or usos[pk] != 1 for pk in pe + ps)):
+                or any(pk is None for pk in pe + ps)):
             continue
         # Os índices identificam as peças completas (dias, pontas e PKs ordenadas).
         chave = (i, j, dia, tuple(marcos[:2]), teto_s, vao_s)
```

### M7 — Admitir segmento sem dono

Mata `test_controle_dia_sem_dono_nao_certifica_fecho_entre_vinculos`, pelo fecho indevido. `O:415-421,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2068,8 +2068,7 @@
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
-        if esc is not None:
-            adiados.extend(julgados.fechos_adiados)
+        adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
```

### M8 — Escolher órfã por ordem

Mata `test_MORDE_duas_orfas_fecha_apenas_a_ponta_certificada`, pela escolha de S2. `O:438-450,314`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1981,6 +1981,8 @@
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
+        j = max(k for k, t in enumerate(turnos)
+                if t.entrada is None and t.data_turno == turnos[j].data_turno)
         orfa = turnos[j]
         saida = _copy.copy(orfa.saida)
         saida.__dict__.pop('_excesso_do_teto', None)
```

### M9 — Reutilizar carimbo C9 separado

Mata R4 literal, pela ausência do aviso no turno fechado. `O:386-393,346`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1983,7 +1983,6 @@
         # o carimbo do fecho concordante em cópia própria.
         orfa = turnos[j]
         saida = _copy.copy(orfa.saida)
-        saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
         turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
         retirados.add(j)
```

### M10 — Compor depois do recorte

Mata R4 literal pela diferença entre a foto estrita e a ampla. `O:318-330,386-393`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2070,9 +2070,8 @@
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
-    out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
-    return out
+    return _TurnosComAta(out, (), bs, adiados)
 
 
 def turno_aberto_vivo(turnos, agora, tipo_escala=None, margem_horas=4):
@@ -3335,12 +3334,14 @@
         dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
                                       escalas_ata, batidas[-1].timestamp, lambda dna=dna: dna or None)
+        adiados = turnos.fechos_adiados
         dias = _dia_das_batidas_puro(turnos, dias_civis)
         if pad is not None:
             turnos = [t for t in turnos if ini <= t.data_turno <= fim]
             apresentadas = {pk for pk, d in dias_civis.items() if pad[0] <= d <= pad[1]}
             apresentadas.update(b.pk for t in turnos for b in t.batidas)
             dias = {pk: d for pk, d in dias.items() if pk in apresentadas}
+        turnos = _compor_fechos_adiados(turnos, adiados)
         out[(cid, anterior) if evento is not None else cid] = (turnos, dias)
     return out
 
```

### M11 — Ignorar PKs ordenadas da peça

Mata `test_controle_pendentes_com_pk_interna_divergente`, pelo fecho com certificados divergentes sobre a composição do aberto. `O:423-436,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1952,7 +1952,7 @@
     usos = Counter()
     for i, t in enumerate(turnos):
         chave = assinatura(t)
-        pecas[chave] = i
+        pecas[chave[:-1]] = i
         pks = chave[-1]
         usos.update(pks)
         usos.update(_pks_do_turno(t) - set(pks))
@@ -1963,7 +1963,7 @@
                 or orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1)):
             continue
         chave_aberto, chave_orfa = assinatura(aberto), assinatura(orfa)
-        i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
+        i, j = pecas.get(chave_aberto[:-1]), pecas.get(chave_orfa[:-1])
         pe, ps = chave_aberto[-1], chave_orfa[-1]
         if (i is None or j is None or aberto.entrada.pk not in pe or orfa.saida.pk not in ps
                 or any(pk is None or usos[pk] != 1 for pk in pe + ps)):
```

### M12 — Materializar e conservar a órfã (condição 4)

Mata R4 literal, pelo `assertCountEqual` da saída duplicada. `O:318-320,386-393`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1986,7 +1986,6 @@
         saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
         turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
-        retirados.add(j)
     return [t for j, t in enumerate(turnos) if j not in retirados]
 
 
```

### M13 — Reintroduzir a segunda passada

Matam R1 e R3, pela duplicação de S e pela reivindicação indevida de S1, respectivamente. `O:352-365,377-384,320`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2067,7 +2067,26 @@
         julgados = parear_turnos(seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
-        out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
+        seg_turnos = [t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
+        abertos = [i for i, t in enumerate(seg_turnos) if t.aberto and t.entrada is not None]
+        if abertos:
+            b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
+                seg_fim + datetime.timedelta(days=1), datetime.time.min)) + datetime.timedelta(
+                    seconds=ENVELOPE_FECHO_SEGUNDOS)
+            extras = [b for b in bs if b_hi_dt <= b.timestamp <= b_hi_fecho]
+            if extras:
+                novos = parear_turnos([_copy.copy(b) for b in bs if b_lo_dt <= b.timestamp <= b_hi_fecho],
+                                       papel_por_minuto=_papel, marcos_intervalo=mi, marcos_borda=mb,
+                                       marcos_por_dia=_mpd_seg, ultima_batida=ultima_bat)
+                for i in abertos:
+                    fechado = next((t for t in novos if not t.aberto and t.entrada is not None
+                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk
+                                    and seg_ini <= t.data_turno <= seg_fim), None)
+                    if fechado is not None and not any(
+                            _pks_do_turno(fechado) & _pks_do_turno(t)
+                            for j, t in enumerate(seg_turnos) if j != i):
+                        seg_turnos[i] = fechado
+        out.extend(seg_turnos)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
```

## 5. Fechamento

Conferência AST e `git diff --check` passaram nos três arquivos autorizados. Relato completo disponível em [r.md](/tmp/tmp.9qWgFAgKQF/r.md).

**Certificação ORM, suíte integral, DIFF financeiro e APROVA-DIFF** [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/turnos.py:1553-1562, testemunha=fechos certificados e peças dos segmentos donos, RED=col129 25/10 e misto pela porta turnos_do_colab, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico

Perguntas de lei: 0.

## 19/12 03:55 · sessao 9849f09880f2 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 10 | proximo: impedir renascimento decidido por leitura anterior à trava e selar a corrida residual | onde: app/chamados/reconciliador.py:1031

## 1. BLOQUEIA 1 — A costura pode virar renascimento

**O contraexemplo original de x_5 foi fechado pela c8 e continua fechado na c9.** Entretanto, permanece uma brecha no cumprimento da D1 quando o estado do chamado muda entre a escolha da costura e a aquisição da trava. `app/chamados/reconciliador.py:1031-1033,1105-1137`.

### Reprodução estática do contraexemplo de x_5

| Passo | j2 | c8 e c9 |
|---|---|---|
| Alertador grava `turno_aberto` sem confirmar | C2 consulta e ainda não enxerga | C2 espera a trava |
| Alertador confirma | C2 prossegue com a decisão anterior | C2 consulta a cobrança confirmada |
| Nascimento | Pode nascer `batida_ausente` | C2 retorna `False` |

A trava e a consulta passam a pertencer ao mesmo atomic do nascimento. O teste R1 verifica precisamente esse intercalamento. `app/chamados/reconciliador.py:1105-1137`, `app/chamados/tests/test_emissao_reemite_c2.py:402-428`.

### Contraexemplo residual

1. Considere um dia de competência aberta, furado, com `batida_ausente` B e `turno_aberto` T, este mais novo. Existe pergunta órfã de intervalo, sem desempate pelo turno. O derivador pode devolver `(None, None)`, levando ao C2. `app/chamados/services/disputa_emissao.py:138-167,230-248`, `app/chamados/reconciliador.py:1938-2004`.
2. C2 lê B ainda vivo e fixa `_costura_no_vivo=True`. `app/chamados/reconciliador.py:1031-1032`.
3. Outra transação encerra B por deduplicação, conservando T vivo. Existe produtor desse fechamento no cartório, inclusive para chamado cujo fio esteja todo carimbado como duplicata. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:841-854`.
4. C2 prossegue pela decisão antiga, pula o veto de cobrança viva e chama `abrir`. A releitura sob trava encontra B encerrado e solicita seu renascimento. `app/chamados/reconciliador.py:1105-1125`, `app/chamados/models.py:1001-1024`.
5. Se B foi emitido pelo próprio C2, seu contexto pode conter marcos faltantes sem `entrada_timestamp`. O juiz de irmão vivo retorna `None` nesse caso. Com a premissa ainda furada, as demais guardas satisfeitas e T vivo, a porta pode gravar o renascimento de B. `app/chamados/reconciliador.py:880-898`, `app/chamados/juizes.py:2550-2552`, `app/chamados/models.py:1105-1126,1452-1464,1544-1547`.

A escrita do renascimento passa pelo escritor de estado e deixa trilha. Eventual novo fechamento pelos receivers [nao verificado]. `app/chamados/models.py:330-337`.

**Classificação:** BLOQUEIA por cumprimento incompleto da D1, que também abrange renascimento. A decisão antecipada de `_costura_no_vivo` já existia na j2 e também ficou fora da trava na c8. A c9 recuperou o custo anterior daquele ramo. `app/chamados/reconciliador.py:976,1031-1033,1105-1125`, anexos x_1, x_2 e x_10.

Execução desse segundo intercalamento em PostgreSQL e ocorrência em produção [nao verificado].

## 2. TRAVA — Ordem dos chamadores

| Chamador | Resultado da leitura | Fonte |
|---|---|---|
| Batida | A retratação anterior toma Colaborador antes das demais linhas, quando há trabalho. | `app/chamados/reconciliador.py:726-747,1784-1785` |
| Reate | O laço consulta as órfãs e chama o C2. | `app/chamados/reconciliador.py:1903-1911,2001-2004` |
| Cron `reconciliar_chamados` | Atualmente mede as órfãs como vigia. | `app/chamados/management/commands/reconciliar_chamados.py:113-114,132-133` |
| Encerramento do filho | O reate é executado em callback após commit. | `app/chamados/signals.py:397-403` |
| Emissão | Colaborador precede Disputas e Chamados. O reate tem savepoint próprio. | `app/chamados/services/disputa_emissao.py:704-720,490-504,769-771` |
| Aprovação de justificativa | Adquire os donos do atendimento antes da linha de J e da eventual batida. | `app/ponto/services/justificativa.py:283-302,314-318,362` |

### A leitura entre a trava e `abrir`

C8, a busca complementar, `motivos_atendidos` e `dia_do_fato(fortes=True)` executam leituras simples. A trava antecipada utiliza a catraca existente, com `FOR NO KEY UPDATE`. `app/chamados/reconciliador.py:1107-1124`, `app/chamados/juizes.py:90-133,2481-2492,2505-2521`, `app/chamados/models.py:3230-3236,3301-3306`.

### A ressalva de `_ctx_c2`

A preparação do contexto pode chamar uma **lavra**, com efeitos de escrita, antes de `abrir`. A c8 antecipou a trava de Colaborador para antes dessa operação, e a c9 conserva essa antecipação no ramo de emissão. `app/chamados/reconciliador.py:882-903,1107-1135`.

O cartório contempla essa entrada:

- Detecta Colaborador travado sem Empresa travada. `app/ponto/services/cartorio.py:2421-2426`.
- Adia determinadas lavras para depois do commit. `app/ponto/services/cartorio.py:2428-2447`.
- Se durante o julgamento descobrir que precisa da precedência de Empresa, desfaz o savepoint e agenda nova lavra. `app/ponto/services/cartorio.py:1055-1068,1735-1738,2476-2499`.
- O recálculo mensal decorrente da lavra também segue por callback após commit. `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2291-2296`.

**Resultado:** não encontrei ciclo novo demonstrado de Empresa ↔ Colaborador nesses caminhos. A execução concorrente de `_ctx_c2` sem lâmpadas, incluindo as lavras adiadas, permanece [nao verificado].

## 3. BATIDA

**Pode esperar pela trava.** O receiver chama o reconciliador sincronamente após o salvamento da batida. Uma emissão que alcance o novo bloco pode aguardar o Colaborador retido pelo alertador. `app/ponto/registro_batida.py:223-230`, `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1105-1107`.

O atomic acrescentado na emissão proporciona isolamento para erro na aquisição da trava, na consulta ou em `abrir`. Quando existe transação envolvente, a exceção que sai desse bloco desfaz seu savepoint antes de chegar ao tratador do reate. `app/chamados/reconciliador.py:1105-1137,1906-1911`.

Na emissão de perguntas existe ainda o savepoint do reate inteiro. `app/chamados/services/disputa_emissao.py:497-504`.

### FILA 10 — Isolamento anterior e posterior ao atomic

Contraexemplo: uma batida dentro de transação externa consegue abrir o chamado, mas a aquisição de trava durante `reapontar_resolvedora` suscita erro SQL. Essa porta usa `atomic(savepoint=False)`. O laço do reate captura a exceção, podendo deixar a transação externa marcada para rollback. Esse desenho já existia na j2. `app/chamados/reconciliador.py:1169,1906-1911`, `app/chamados/services/fio.py:1177-1186`.

O novo atomic cobre o nascimento. A costura posterior conserva sua fronteira anterior. Perda efetiva de batida e ocorrência desse erro em produção [nao verificado].

## 4. R3 — Duas cobranças de módulos diferentes

**Regra de nascimento preexistente.**

O alertador utiliza a chave `colaborador + modulo_origem='turno_aberto' + data_turno`. O C2 utiliza `batida_ausente`. O gate `abrir` deduplica pela chave recebida. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/reconciliador.py:1028`, `app/chamados/models.py:998-1024`.

A lei de sobrevivência posterior é outra operação. O fechamento por dedup consulta C8, e o selo anterior exige a sobrevivência do mais novo nas duas ordens de nascimento. `app/docs/CORTES.md:528`, `app/chamados/models.py:841-854`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-108,119-139`.

R3 caracteriza corretamente a regra do alertador. A composição dos 126 colab-dias informada em x_6 confirma a coexistência intermodular. A ordem efetiva de nascimento desses pares [nao verificado].

## 5. Testes, RED e custo [nao verificado]

### Os testes mordem pela regra? [nao verificado]

| Selo | O que exige | Fonte |
|---|---|---|
| R1 | Espera observada no PostgreSQL, consulta sob trava, zero `batida_ausente`, destino e materialização preservados. | `app/chamados/tests/test_emissao_reemite_c2.py:327-384,402-428` |
| R2 | Cobrança de outro dia permite emissão. | `app/chamados/tests/test_emissao_reemite_c2.py:430-434` |
| R3 | C2 primeiro, alertador depois, sem impasse no intercalamento. | `app/chamados/tests/test_emissao_reemite_c2.py:436-440` |
| Custo | Mede `registrar_batida` real e conserva o teto 224. | `app/ponto/tests/test_selo_chokepoint_escrita.py:291,519-534` |

O placar fornecido registra 32 testes verdes no controle c9 e falhas nos quatro mutantes e no RED de desempenho. `x_8_placares.txt:2-8`. [nao verificado]

A c8 acrescentou três operações na costura medida, conforme x_12. A c9 retira esse atomic externo e a trava redundante exatamente nesse ramo. `app/chamados/reconciliador.py:1105-1107`, `app/chamados/models.py:998-1005`.

**A reprovação da c8 pelo teto foi superada no recorte fornecido.** O total exato de consultas da c9 e a suite integral [nao verificado]. [nao verificado]

### Asserções anteriores

- As voltas c8 e c9 preservam as asserções anteriores do R1-R3 e do selo de memória. Anexos x_10 e x_2, `app/chamados/tests/test_e4b_c4v11_memoria.py:118-121`.
- O diff inteiro modifica expectativas antigas no C14, C15 e no teste da API, para admitir envelope e eleição da cobrança. Essas mudanças correspondem às examinadas em x_5, segundo o aval registrado e a leitura de lei fornecida. `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173`.

### Limites dos dublês

O selo de memória simula a trava, o atomic, os juízes de cobrança, `_ctx_c2` e `abrir`. Ele continua exercitando a passagem pelos vetos e a costura. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.

Os testes concorrentes usam `abrir` real, mas neutralizam `cartorio.julgar_celula` e fornecem a ata já lavrada. Portanto, não certificam o caminho cuja ordem de aquisição mudou em `_ctx_c2`. `app/chamados/tests/test_emissao_reemite_c2.py:261-289,298-325`.

Essa limitação e a ausência de selo para a mudança de estado após `_costura_no_vivo` integram a FILA 7 e o BLOQUEIA 1, respectivamente.

## 6. Restante do diff inteiro

Conferi os hashes dos 16 arquivos enumerados em x_1. Todos coincidem com os blobs finais declarados, inclusive os quatro arquivos tocados pelas últimas voltas. Referência das partes principais em `app/ponto/services/justificativa.py:16-181` e `app/chamados/reconciliador.py:1105-1137`. Identidade do commit Git completo [nao verificado].

| Entrega | Veredito da leitura |
|---|---|
| Escritor único | App e web delegam a mesma função. `app/api/views.py:1937-1945`, `app/ponto/views.py:1639-1648`. |
| Dia da jornada | Entrada selecionada utiliza `turno.data_turno`. Cobrança utiliza `dia_do_fato`. `app/ponto/services/justificativa.py:22-40,75-103`. |
| Envelope | O dia integra o lookup e o contexto. `app/ponto/services/justificativa.py:105-121`. |
| Concorrência da justificativa | Releitura da pendente sob trava de J, campos restritos e rollback por conflito. `app/ponto/services/justificativa.py:127-180`. |
| Telas | Os dois ícones levam ao formulário, que oferece os dias das cobranças vivas. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/ponto/views.py:1585-1614`. |
| Dinheiro | O envio grava pendente. O cálculo de justificativas continua selecionando aprovadas. `app/ponto/services/justificativa.py:163-172`, `app/ponto/services/fechamento.py:897-901`. |
| Exportada | A cerca dos intervalos continua consultando competência entregue e trancada. A proteção financeira vigente permanece definida pela L-113 e sua emenda. `app/chamados/reconciliador.py:906-948,1101-1102`, `app/docs/LEIS.md:160-161`. |

Igualdade financeira de minutos, gravado e TXT antes/depois [nao verificado].

## 7. Filas herdadas e classes de revisão

As seguintes nove filas de x_5 permanecem, com a FILA 9 parcialmente corrigida.

| Fila | Contraexemplo concreto | Fonte |
|---|---|---|
| **1 — Escritores laterais** | J rejeitada, sem saída informada, volta a pendente pela regularização de retorno. | `app/ponto/services/regularizacao.py:89-104`, `app/ponto/services/triagem_batida.py:261-271` |
| **2 — Dia declarado** | Jornada começa 30/11 e a pessoa declara 01/12 sem entrada identificada. Pode nascer envelope de 01/12. | `app/ponto/services/justificativa.py:75-121` |
| **3 — Identidade da cobrança** | Pendente da perdedora não recebe complemento. Entrada das 06h pode ficar ligada à cobrança das 19h pela eleição diária. | `app/ponto/services/justificativa.py:137-139`, `app/ponto/tests/test_envio_justificativa_unico.py:227-245,332-346` |
| **4 — Escrita indireta na perdedora** | `batida_ausente` perdedor com marcos desatualizados pode receber espelhamento provocado pelo save de J. | `app/ponto/signals.py:197-205`, `app/ponto/services/cartorio.py:2157-2168` |
| **5 — Órfã persistente** | Cobrança do dia já possui pergunta pendente do motivo. Derivador recusa destino, C2 veta e a órfã permanece. | `app/chamados/services/disputa_emissao.py:230-248`, `app/chamados/reconciliador.py:1121-1124`, `app/chamados/tests/test_emissao_reemite_c2.py:212-223` |
| **6 — Percurso sem seleção** | Pendente sem cobrança viva nem entrada recente chega ao formulário sem opção de dia. O app mantém lista baseada em entradas abertas de 30 dias. | `app/templates/ponto/justificativa_form.html:17-22`, `app/api/views.py:1947-1966` |
| **7 — Limites dos selos** | R1 cria a ata e simula o cartório. O intercalamento com lavra necessária permanece descoberto. | `app/chamados/tests/test_emissao_reemite_c2.py:261-289` |
| **8 — Custo por elemento** | Cobranças sem dia forte podem provocar consultas individuais de batida ou disputa no GET. Emissão do C2 conserva a busca complementar. | `app/ponto/services/justificativa.py:22-44`, `app/chamados/juizes.py:134-143`, `app/chamados/reconciliador.py:1113-1124` |
| **9 — Comentário falso residual** | Os dois comentários solicitados foram corrigidos. Porém, o C2 ainda afirma que roda no `*/15`, cujo comando já é vigia. | `app/ponto/management/commands/processar_alertas_turno.py:412-414`, `app/chamados/reconciliador.py:994-996,1920-1922` |

A FILA 10 é a fronteira transacional da costura descrita no item 3.

### Classes

- **Segundo juiz:** a eleição delega ao C8. A consulta complementar reutiliza os juízes existentes de dia e motivo. `app/ponto/services/justificativa.py:29-40`, `app/chamados/reconciliador.py:1111-1124`.
- **Segundo escritor:** resolvido nas duas portas autorizadas. FILA 1 nos caminhos laterais. `app/ponto/services/justificativa.py:47-181`.
- **Relógio fora da borda:** nenhuma nova leitura explícita de relógio nas voltas c8/c9. Permanece a possibilidade anterior de o GET atravessar meia-noite entre `now()` e `localdate()`. `app/ponto/views.py:1601-1602`.
- **Derivação paralela do dia:** permanece o caso da data declarada e dos degraus fracos, FILA 2. `app/ponto/services/justificativa.py:22-26,85-103`, `app/chamados/juizes.py:146-174`.
- **Órfão deixado pela volta:** FILA 5 e BLOQUEIA 1.
- **Comentário falso:** FILA 9.

## Conclusão

Eu manteria a obra bloqueada até a decisão de costurar ser compatível com o estado efetivamente relido em `abrir`. O RED adicional deve intercalar um fechamento de `batida_ausente` entre `_costura_no_vivo=True` e a trava do nascimento, com outra cobrança viva do mesmo dia, exigindo zero renascimento. `app/chamados/reconciliador.py:1031-1032,1105-1125`, `app/chamados/models.py:1005-1024`.

**Registro:** verificação somente por leitura e pelo material fornecido. Nenhum teste executado. Houve uma janela de 131 linhas sem aviso prévio e sobreposições pontuais nas leituras com saída truncada. `app/chamados/models.py:1419-1549`, `app/chamados/tests/test_e4b_c4v11_memoria.py:79-125`.

## 19/12 03:55 · sessao be33bfa7ecd7 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir os cinco bloqueios e repetir os REDs antes do DIFF | onde: app/ponto/motor_calculo_v2.py:3311

**Parecer da f8: vermelho.** A publicação da L-084 está encaminhada, mas há regressões financeiras na integração do contrato e uma quebra do MotorPlantao. (`app/ponto/motor_calculo_v2.py:1871,3040,3311,3969`)

## BLOQUEIO

### B1 — MotorPlantao quebra no cálculo de HE

`MotorPlantao` herda de `MotorBase` e reutiliza `Motor12x36.calcular_periodo`. A obra extraiu o cálculo do excedente para `_escrever_excedente_12x36`, método definido exclusivamente em `Motor12x36`. (`app/ponto/motor_calculo_v2.py:3311,3314,3943,3969`)

O chamado por `self` produz `AttributeError` no plantão comum. A main executava a conta diretamente no método reutilizado. (`x_1_producao.patch`, trecho correspondente a `motor_calculo_v2.py:3311`)

Há dois REDs antigos disponíveis para esse caso. (`app/ponto/tests/test_plantao_he_8a_hora.py:19`, `app/ponto/tests/test_plantao_he_distribuicao.py:23`)

### B2 — R1 introduz HE por jornada no 12x36

A recomposição zera as HE das parcelas e calcula novamente o excedente pela soma das bases do dia. O crédito anteriormente transportava trabalhado, fora da janela e base HE. (`app/ponto/motor_calculo_v2.py:3019-3048`, `x_1_producao.patch`)

Contraexemplo pela testemunha de jornada aberta utilizada no RED:

- Escala 07h–19h, previsto 660 minutos, pausa fixa 60 minutos, janela desligada. (`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:40-57`)
- Parte fechada 07h–20h30 e entrada aberta às 21h30. A recomposição produz 750 minutos líquidos e pode escrever 90 minutos de HE50 sem `DecisaoHE`. (`app/ponto/juiz_batida.py:943-1013`, `app/ponto/motor_calculo_v2.py:3042-3048,3314-3337`)
- A main deixava a HE do período temporário fora do crédito transportado. (`x_1_producao.patch`, trecho correspondente a `motor_calculo_v2.py:2973-3037`)

O recorte autorizado exclui HE por jornada. A dobra de feriado tem autorização própria. (`app/docs/CORTES.md:713,732`)

### B3 — R2 entrega abatimento noturno que o split da HE ignora

O juiz calcula corretamente os escalares da pausa por duração. Entretanto, a classificação da HE noturna continua recebendo somente os segmentos, que são vazios nessa modalidade. (`app/ponto/juiz_batida.py:256-272`, `app/ponto/motor_calculo_v2.py:1184-1194`, `app/ponto/calculador/regras.py:939-955`)

Contraexemplo aritmético, com prorrogação afastada e saída autorizada:

| Medida | Minutos |
|---|---:|
| Presença 22h–05h30 | 450 |
| Noturno bruto | 420 |
| Pausa por duração | 60 |
| Desconto diurno | 30 |
| Desconto noturno | 30 |
| Trabalhado líquido | 390 |
| Noturno líquido | 390 |

Esses valores decorrem da fórmula do juiz. (`app/ponto/juiz_batida.py:262-272`)

Com previsto de 360 minutos, há 30 minutos de HE. Todo o trabalhado líquido foi classificado como noturno, mas `he_noturna` ancora os 30 minutos entre 05h e 05h30 e devolve zero de HE noturna. (`app/ponto/motor_calculo_v2.py:432-477,3314-3337`)

### B4 — Pendência de crédito pode virar trabalhado zero no oráculo

O juiz devolve `pendencia_credito=True` quando a composição permanece indeterminada. O motor conserva o crédito histórico. (`app/ponto/juiz_batida.py:1072-1075`, `app/ponto/motor_calculo_v2.py:3027-3037`)

O calculador acrescenta esse dia à lista de rubricas com zero minutos, embora o portador aberto possa conter crédito positivo. A recomposição financeira só é lida quando `composicao_aberta=True`. (`app/ponto/calculador/alimentacao.py:128-140,581-625`)

Contraexemplo estático:

- Parte fechada de 420 minutos e perfil de intervalo divergente do nominal. O juiz conserva a valoração histórica. (`app/ponto/juiz_batida.py:742-754,775-776`)
- Motor transporta os 420 minutos ao período aberto.
- O oráculo pode afirmar zero trabalhado, que a lavratura usa para substituir a rubrica existente. (`app/ponto/calculador/regras.py:846`, `app/ponto/services/dia_pago.py:355-362`)

A ocorrência desse caso nos 27 dias pendentes está [nao verificado].

### B5 — Nova indenização sem par de pausa apurável

O estado `UMA_PONTA` entrega `pecas=()`. `_valorar_pausa` calcula o déficit para qualquer estado diferente de B1, independentemente da flag. (`app/ponto/juiz_batida.py:294-302,437-473`)

Exemplo de 12x36 com presença de 355 minutos, pausa cadastrada de 30, uma única ponta e flag False. O código novo permite indenizar 30 minutos. A main permanecia em zero porque sua indenização exigia base superior a 360 minutos. (`app/ponto/juiz_batida.py:295-302,742-751`)

O complemento da L-031 autoriza o déficit exato da pausa **batida**. A ativação financeira da flag histórica permanece adiada. Portanto, essa ampliação do pagamento sem par exige fundamento próprio. (`app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:3703,3717`)

## FILA

| Nº | Resíduo anterior à obra | Origem |
|---|---|---|
| F1 | Partido conserva cálculo próprio do déficit entre períodos. Plantão e intermitente ficam fora da nova decisão financeira. | `app/ponto/motor_calculo_v2.py:3430-3467`, `app/ponto/juiz_batida.py:847` |
| F2 | Valoração legada do oráculo conserva mínimo e tolerância próprios. Permanecem também os fallbacks históricos por data civil. | `app/ponto/calculador/regras.py:871-876`, `app/ponto/motor_calculo_v2.py:1059,2774` |
| F3 | Espelho conserva a regra factual de realizado, inclusive pausa livre sem desconto e recorte da pausa fixa. | `app/ponto/services/espelho.py:284-289`, `app/ponto/turnos.py:690-755` |
| F4 | A pontualidade pode publicar repetidamente L-084. A composição entre fatias concatena as listas. O leitor CxR já contabiliza essas repetições. | `app/ponto/motor_calculo_v2.py:2348-2363`, `app/ponto/services/fechamento.py:423-430`, `app/ponto/services/cxr_na_lista.py:100-107` |

## 1. Escopo das alterações do motor

| Trecho | Parecer |
|---|---|
| Portador da decisão, testemunhas da ata, contexto por dia | Explicado pelo contrato. `app/ponto/motor_calculo_v2.py:263,609,741,2862-2879` |
| Mínimo legado e consumo financeiro | Explicado pela migração ao juiz. `app/ponto/motor_calculo_v2.py:2140-2190` |
| Escrita noturna com abatimento decidido | Explicada pela pausa. `app/ponto/motor_calculo_v2.py:1130-1142` |
| Recomposição dos créditos e parcelas anteriormente pagas | Autorizada pela R1. `app/ponto/motor_calculo_v2.py:2988-3037` |
| Redistribuição de HE, novo ancoramento do split e excedente por jornada | Excede a migração da pausa demonstrada e produz B2 e B3. `app/ponto/motor_calculo_v2.py:1144-1179,3040-3048` |
| Publicadores L-084 | Explicados pela f8. `app/ponto/motor_calculo_v2.py:1803,1843,1871-1899,3210,3652` |

## 2. Quatro invariantes

| Invariante | Veredicto | Fundamentação |
|---|---|---|
| (a) Nenhum juiz novo | **Cumpre quanto à porta declarada.** | A resposta financeira nasce em `periodos_do_dia`. A redistribuição de HE permanece como decisão adicional no motor. `app/ponto/juiz_batida.py:1060-1089`, `app/ponto/motor_calculo_v2.py:1154-1174` |
| (b) Sem default fora do juiz ou data civil substituta | **Cumpre parcialmente.** | A nova decisão recusa dia ausente ou divergente. Os defaults históricos permanecem. A emissão de zero em crédito pendente constitui B4. `app/ponto/juiz_batida.py:840-845`, `app/ponto/calculador/alimentacao.py:585-606` |
| (c) L-031, L-032 e CLT 58 §1 | **Não cumpre integralmente.** | Déficit batido exato e tolerância de HE preservada. B2, B3 e B5 impedem aprovação. `app/ponto/juiz_batida.py:294-306`, `app/ponto/motor_calculo_v2.py:3327,3844` |
| (d) DIFF sombra e opus final | **Pendente.** | O corte exige ambos antes do pouso. `app/docs/CORTES.md:767`. Execuções finais [nao verificado]. |

## 3. Um juiz para os quatro motores

R1 mora em `_compor_intervalo_aberto`. R2 mora em `_valorar_duracao_b1`. (`app/ponto/juiz_batida.py:262,943`)

O alcance é parcial:

- **12x36 e Comercial** recebem as duas respostas. (`app/ponto/motor_calculo_v2.py:2982-3009,3256,3686`)
- **Partido** conserva julgamento próprio. (`app/ponto/motor_calculo_v2.py:3430-3467`)
- **Plantão e Intermitente** são classificados fora do núcleo novo. (`app/ponto/motor_calculo_v2.py:2161-2163`, `app/ponto/juiz_batida.py:847`)
- **Calculador e oráculo** leem a decisão determinada, mas recalculam classes conservadas e o split da HE. (`app/ponto/calculador/periodo.py:352-357,766-774`, `app/ponto/calculador/regras.py:866-876,939-955`)
- **DIFF** recebe as rubricas calculadas pela porta de produção quando executado com `--pares-da-autoridade`. (`app/ponto/management/commands/diff_calculador.py:298-337,428-437`)
- **Espelho** soma as rubricas do motor, com uma regra independente para o realizado factual. (`app/ponto/services/espelho.py:84-106,284-289`)

## 4. Conservação dos minutos

Para uma decisão determinada, o juiz verifica os limites dos descontos integral, da base e do noturno. Na composição aberta, também verifica a igualdade entre as parcelas e o envelope. (`app/ponto/juiz_batida.py:310-330,1045-1055`)

| Caso | Resultado da leitura |
|---|---|
| Dois pares fechados no dia | Conservação histórica quando inexiste destinatário único. `app/ponto/juiz_batida.py:862-865` |
| Cauda de madrugada | A parcela após a base permanece no trabalhado. R2 abate primeiro a base. `app/ponto/motor_calculo_v2.py:2007-2010`, `app/ponto/juiz_batida.py:271` |
| Jornada aberta determinada | Desconto distribuído uma vez pelas parcelas, com verificação da soma. B2 compromete a classificação posterior em HE. `app/ponto/juiz_batida.py:1026-1055`, `app/ponto/motor_calculo_v2.py:3040-3048` |
| Jornada aberta pendente | Contraexemplo B4 no oráculo. `app/ponto/calculador/alimentacao.py:581-625` |
| Par herdado da véspera | Guarda impede usar a nova decisão de outra jornada. `app/ponto/juiz_batida.py:840-845` |
| Dia autorizado | A janela admite as pontas. Falta certificação da classificação noturna após R2, conforme B3. `app/ponto/motor_calculo_v2.py:1943,1995` |
| Dia L-084 | Retorna à valoração histórica. `app/ponto/juiz_batida.py:860-861,1082-1083` |

A igualdade aritmética `trabalhado = base líquida + cauda líquida` está protegida para a decisão determinada. A decomposição adicional em normal, HE pendente e HE paga permanece comprometida por B2 e B3. (`app/ponto/juiz_batida.py:320-327`, `app/ponto/motor_calculo_v2.py:3040-3048`)

## 5. HE sem decisão e prioridade diurna

**Há caminho de aumento de HE sobre a main**, demonstrado em B2. (`app/ponto/motor_calculo_v2.py:3040-3048`)

Na rubrica de noturno integral, a expressão `max(0, nominal - (bruto - n_bruto))` somente retira minutos noturnos depois de esgotar os diurnos. O problema remanescente está na classificação da HE noturna, demonstrado em B3. (`app/ponto/juiz_batida.py:272`, `app/ponto/motor_calculo_v2.py:1184-1194`)

## 6. F8 isolada

| Requisito | Veredicto |
|---|---|
| Uma linha da janela por dia | Cumpre. `app/ponto/motor_calculo_v2.py:1875-1879` |
| Pontualidade prevalece | Cumpre. `app/ponto/motor_calculo_v2.py:1891-1896` |
| Ordem relativa das demais linhas | Preservada pelas inserções na posição registrada. `app/ponto/motor_calculo_v2.py:1880,1897` |
| Dia do juiz | Cumpre nos novos publicadores, inclusive ausência de mapa. `app/ponto/motor_calculo_v2.py:1803,1843,1873` |
| Isolamento entre cálculos mensais | Listas reiniciadas. `app/ponto/motor_calculo_v2.py:2643,2767` |
| Unicidade global entre fatias | Resíduo F4. `app/ponto/services/fechamento.py:423-430` |
| Minutos | Os novos publicadores alteram listas. A identidade financeira integral contra a main está [nao verificado]. `app/ponto/motor_calculo_v2.py:1871-1899` |

**Leitores da linha nova**

- `cxr_na_lista` aceita os campos e filtra a competência. (`app/ponto/services/cxr_na_lista.py:79-99`)
- Espelho entrega a lista publicada ao leitor da janela. (`app/ponto/services/espelho.py:754-761`)
- `janela_he` exige a expressão `janela de HE` na causa. `l084_do_dia` fica fora desse predicado. (`app/ponto/janela_he.py:343-349`)
- `e6_oraculo` aceita o dia e pode mudar o dono de ESTRUTURA para CADASTRO. (`app/ponto/management/commands/e6_oraculo.py:111,170`)

A f8 tem cobertura específica para precedência, duplicação da janela, madrugada, chamador avulso e ausência de nova pendência HE. (`app/ponto/tests/test_l084_acusa_com_dia.py:65,85,112,137`)

## 7. Testes e asserções antigas [nao verificado]

As alterações antigas examinadas têm estes fundamentos:

- `test_intra_tolerancia` passou de indenização zero para um minuto. A inversão é sustentada pelo complemento da L-031 para pausa batida. A troca da fixture também retirou o exercício anterior sem vínculo, cuja conservação merece um selo. (`app/ponto/tests/test_intra_tolerancia.py:10-26`, `app/docs/LEIS.md:80`)
- O selo E3 acompanha a transferência do mínimo para o juiz, mantendo a exigência de leitura do piso legal. (`app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:198-213`)
- O selo noturno acompanha o argumento adicional do desconto decidido. (`app/ponto/tests/test_noturno_sitio_unico.py:151-159`)
- A f8 fortalece a asserção de col1023 para exigir precisamente uma linha. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-268`)

Há uma limitação relevante na prova de conservação. A referência de vários testes roda a própria candidata e depois remove `decisao_intervalo`. Um erro compartilhado pela nova valoração legada e pela candidata pode passar nessa comparação. (`app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:140-177`)

O placar fornecido informa controle com 98 testes verdes, uma falha esperada, RED com 30 falhas e mutantes derrubados. (`x_10_placares.txt`, execução independente [nao verificado]) [nao verificado]

A regressão do Plantão e os contraexemplos financeiros acima permanecem fora da certificação demonstrada por esse recorte. (`app/ponto/tests/test_plantao_he_8a_hora.py:19`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:30`)

## 8. Exportada, GUARDA, batida e banco

O patch de produção entregue concentra alterações no juiz, motor, calculador e DIFF. A consulta à validação da pausa é uma leitura por `PerguntaDisputa.objects.filter`. (`app/ponto/juiz_batida.py:458-466`)

Todavia, os valores alterados chegam aos escritores existentes de fechamento e DiaPago. (`app/ponto/services/fechamento.py:1461-1478,1512-1543`)

A guarda depende da combinação entre competência registrada em `GUARDA_COMPETENCIA` e entrega vigente. Competências entregues fora dessa guarda podem seguir pelo recálculo existente. (`app/ponto/services/fechamento.py:39-49,746-764,1940-1944`)

Assim, a identidade das competências exportadas exige prova no DIFF. Alteração efetiva de banco, batidas ou gravado em produção [nao verificado].

## 9. DIFF obrigatório — competências 10, 11 e 12

O DIFF precisa comparar main e candidata com os mesmos insumos, além da concordância interna motor/oráculo. O comando atual publica R1/R2 e pendências, mediante as opções `--pares-da-autoridade --intervalos-f5`. (`app/ponto/management/commands/diff_calculador.py:57-59,298-337,516-532`)

Separar:

| Estrato | Evidência exigida |
|---|---|
| R1 determinada | Crédito original, parcelas já pagas, recomposição e delta por rubrica. `app/ponto/motor_calculo_v2.py:2988-3048` |
| R1 pendente | Classe, dono, crédito conservado e ausência de perda no oráculo. `app/ponto/juiz_batida.py:1072-1075` |
| R2 | Mista, totalmente noturna, diurno insuficiente, base insuficiente, com cauda e autorizada. `app/ponto/juiz_batida.py:262-272` |
| Pausa fixa e batida | B1 integral, parcial, fora da presença, uma ponta, abaixo do piso, duas pausas, segundos reais. `app/ponto/juiz_batida.py:285-330,432-484` |
| HE | HE50/100, feriado e subconjuntos noturnos, com decisão administrativa, sem decisão e com dobra devida pelo ciclo. `app/docs/CORTES.md:732`, `app/ponto/motor_calculo_v2.py:2056-2078` |
| L-084/f8 | Dias já publicados, novos, duplicados, mudança de dono, dias fora da competência e novas pendências HE. `app/ponto/motor_calculo_v2.py:1871-1899`, `app/ponto/services/cxr_na_lista.py:87-107` |
| Classes conservadas | Identidade com a main, inclusive Partido, Plantão, Intermitente, herança e falta de autoridade. `app/ponto/juiz_batida.py:729-754,840-865` |
| Proteção | Entregue/guardada, zeros de movimento indevido e diferença entre devido e gravado. `app/ponto/services/fechamento.py:1932-1944` |

Publicar por competência, empresa, colaborador, dia, dono L-099, rubrica, antes/depois, delta líquido e absoluto. Incluir DSR, banco, atraso, saída antecipada e eventos do exportador. (`app/docs/CORTES.md:767`, `app/ponto/management/commands/diff_calculador.py:267-275`)

**Ordem de saída:** B1–B5 corrigidos → REDs específicos → DIFF sombra 10/11/12 → inteira → opus final. A condição de pronto permanece aberta. (`app/docs/CORTES.md:767`)

Leitura somente, sem criação, edição ou exclusão de arquivos. A cópia disponível não contém metadados Git para confirmação independente do hash. Execução dos contraexemplos, incidência em produção e certificação final [nao verificado].

## 19/12 03:54 · sessao 08338bfdc1d6 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: achado 2 | proximo: Code conferir RED-CERTO e suite | onde: app/ponto/tests/test_a6_vigia_familia_ausencia.py:141

## Entrega

Alterados os dois arquivos autorizados.

- `app/ponto/tests/test_a6_vigia_familia_ausencia.py:133–144`
- `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–95`

Validação sintática por AST, `git diff --check` e `git apply --check` dos três mutantes concluída.

Todos os resultados de execução abaixo são previsões por leitura estática. Django e morte efetiva dos mutantes estão [nao verificado].

## D1 — Acervo limpo

**Teste:** `OsContadoresTest.test_acervo_limpo_nao_acende_nada`. [nao verificado]

- **BASE:** vermelho previsto. Esperava oito contadores, embora a publicação já contenha nove. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:141` · `app/ponto/services/vigia_ausencia.py:217–243`
- **SAÍDA:** verde previsto. Exige nove contadores, existência de `tipos_ativos_sem_faixa`, valor zero e `total_aceso == 0`. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:136–144`

**Mutante:** retira a publicação do nono contador. O teste deve morrer na linha 141, com oito linhas recebidas. [nao verificado]

```diff
diff --git a/app/ponto/services/vigia_ausencia.py b/app/ponto/services/vigia_ausencia.py
--- a/app/ponto/services/vigia_ausencia.py
+++ b/app/ponto/services/vigia_ausencia.py
@@ -214,11 +214,6 @@
          'frase_longa': ('%d ausencia(s) viva(s) com tipo que o catalogo nao '
                          'reconhece: %s.' % (len(fora), ', '.join(tipos_fora) or '-')),
          'url': _url('tipo=' + (tipos_fora[0] if tipos_fora else ''))},
-        {'chave': 'tipos_ativos_sem_faixa', 'n': len(tipos_sem_faixa),
-         'frase': '%d tipos ativos sem faixa' % len(tipos_sem_faixa),
-         'frase_longa': '%d tipos ativos sem faixa A2: %s.' % (
-             len(tipos_sem_faixa), ', '.join(tipos_sem_faixa) or '-'),
-         'url': '/admin/ponto/tipoausencia/'},
         {'chave': 'decisao_mais_de_90d', 'n': velhas.count(),
          'frase': ('%d sem decisao ha +%dd%s'
                    % (velhas.count(), DIAS_DECISAO,
```

## D2 — Nome vigente do cadastro

**Teste:** `RotuloAusenciaTest.test_05_tipo_mapeado_le_o_nome_atual_do_cadastro`. [nao verificado]

- **BASE:** vermelho previsto. O teste original esperava `RD` para `licenca_rd`, cujo diagnóstico passou a ser `Tipo sem faixa: licenca_rd`. BASE `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–64` · `app/ponto/precedencia.py:96–109`
- **SAÍDA:** verde previsto. Usa `reciclagem`, pertencente à faixa `atestado`, verifica o nome inicial, renomeia o cadastro e exige `Curso RD (abonado)`. `app/ponto/precedencia.py:68` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–68`

**Mutante:** substitui a leitura do nome vigente pela apresentação derivada do código. A primeira asserção continua satisfeita e a linha 68 deve falhar ao receber `Reciclagem (abonado)`.

```diff
diff --git a/app/ponto/catalogo/ausencias.py b/app/ponto/catalogo/ausencias.py
--- a/app/ponto/catalogo/ausencias.py
+++ b/app/ponto/catalogo/ausencias.py
@@ -172,7 +172,7 @@
     # 'licenca_rd' em vez de 'Licenca RD'. As duas respondem a mesma pergunta ("como se chama este
     # tipo?") e davam respostas diferentes; a que lia o congelado estava errada. LEI-AKITA 12: regra
     # que varia por cadastro tem leitor, e o leitor le o cadastro.
-    return _ROTULO_CURTO.get(tipo) or (rotulo_vigente(tipo) or tipo).split(' - ')[0][:TETO_ROTULO_CURTO]
+    return _ROTULO_CURTO.get(tipo) or tipo.replace('_', ' ').capitalize()[:TETO_ROTULO_CURTO]
 
 
 def icone(tipo):
```

## D2 — Legado sem faixa

**Teste:** `RotuloAusenciaTest.test_07_tipo_sem_faixa_legado_recusa_so_o_dia_afetado`. [nao verificado]

- **BASE:** teste ausente. A implementação já prevê a recusa localizada. `app/ponto/precedencia.py:456–464`
- **SAÍDA:** verde previsto. Insere o legado por `bulk_create`, exige a mensagem literal no dia afetado e compara a janela inteira com seus rótulos anteriores. `app/relatorios/tests/test_rotulo_ausencia_pdf.py:74–95`

**Mutante:** restaura o default `atestado` para códigos desconhecidos. O teste deve morrer na linha 93, pela ausência do diagnóstico exigido. [nao verificado]

```diff
diff --git a/app/ponto/precedencia.py b/app/ponto/precedencia.py
--- a/app/ponto/precedencia.py
+++ b/app/ponto/precedencia.py
@@ -106,7 +106,7 @@
     try:
         return _FAIXA_DE_TIPO[tipo]
     except KeyError:
-        raise TipoSemFaixa(tipo) from None
+        return 'atestado'
 
 
 def _nome_do_tipo(a):
```

## LEI-AKITA

Origem `app/ponto/precedencia.py:104`. Testemunha `_FAIXA_DE_TIPO`, `app/ponto/precedencia.py:50`. RED de referência `app/ponto/tests/test_faixa_sem_default.py:24–45`.

Padrão Single Source of Truth. Juízes novos = 0. D3 preservada pelo escopo dos dois arquivos de teste. Certificação do RED-CERTO pendente pelo Code e pelo opus verificador [nao verificado]. [nao verificado]

## 19/12 03:48 · sessao da696655bfa0 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: bloqueia 10 | proximo: autorizar bordas D7 e conferir RED-CERTO pelo Code | onde: app/api/views.py:1558

Construção entregue nos 12 arquivos autorizados, com 18 testes novos e 27 mutantes descritos. [nao verificado]

**Relatório integral:** [r.md](/tmp/tmp.ShthHWiKnU/r.md). Contém os resultados esperados na BASE e na saída, referências por linha e os 27 blocos diff independentes, cuja aplicabilidade foi conferida com `git apply --check`.

## Validação

- A execução isolada de `faixa_de` confirmou quatro divergências na BASE e as 30 classificações esperadas na saída (`app/ponto/precedencia.py:50–109`).
- O código desconhecido passou de `atestado` para `TipoSemFaixa`, com a mensagem exigida (`app/ponto/precedencia.py:96–109`).
- AST dos 12 arquivos e `git diff --check` passaram.
- Suite Django, RED de integração e morte dos mutantes [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]

## Bloqueios encontrados pelo D7

| Borda | Local |
|---|---|
| Diagnóstico do dia futuro no app | `app/api/views.py:1558–1585` |
| Lote de chamados espúrios | `app/chamados/services/feriado_reavaliar.py:24–41` |
| Emissão de chamados | `app/ponto/management/commands/detectar_ausencias.py:623–625` |
| Abriu e não bateu | `app/ponto/services/abriu_nao_bateu.py:123` |
| Faltas de hoje | `app/ponto/services/faltas_de_hoje.py:61` |
| Deslogados | `app/ponto/services/deslogados.py:166` |
| Placar sem furo | `app/folha/services/sem_furo.py:28` |
| Diagnóstico da semana na API | `app/api/views_mensageria.py:2136–2152` |
| Selo antigo exige oito contadores | `app/ponto/tests/test_a6_vigia_familia_ausencia.py:141` |
| Selo antigo exige rótulo de tipo inédito | `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–64` |

A execução dessas bordas está [nao verificado]. Os casos e as alterações necessárias estão registrados no relatório, conforme D7.

LEI-AKITA: origem=app/ponto/precedencia.py::faixa_de, testemunha=mapa _FAIXA_DE_TIPO, RED=ponto/tests/test_faixa_sem_default.py, quem-mais-le=censo do brief, juizes novos=0, padrao=Single Source of Truth.

## 19/12 03:41 · sessao 9d61609dbdf8 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: selar a concordancia entre segmentos e decidir o caso sem peça sobrevivente | onde: app/ponto/turnos.py:1543-1558

## 1. O col129 de 25/10 é exigência do aval?

**Sim.** O corte HJ026 identifica col129 e col155, inclui 25/10 entre os domingos medidos e determina que a entrada antecipada pertence à mesma jornada. O corte seguinte determina:

> antecipacao e prorrogacao sao a mesma jornada; o teto previsto+4h deixa de cortar o par e vira aviso

`app/docs/CORTES.md:707,710`.

O aval x_3 também explicita que os onze pares são o PRONTO da obra. O x_4 decide especificamente o tratamento do col879. `x_3_aval_1320.txt:2`, `x_4_aval_2320.txt:1` (anexos fornecidos).

A medida identifica o col129 em 25/10, com entrada 17:30, saída 06:30, vão de 780 minutos e teto de 732. Ela registra o par separado. A identidade e a vigência dos dois vínculos reais estão [nao verificado]. `x_5_medida_19_pares.txt:11-16` (anexo fornecido).

A troca entre vínculos do mesmo template está explicitamente construída na fixture, tanto para col129 quanto para o misto. O teste exige o turno fechado e o C9 `fechado_com_aviso`. `app/ponto/tests/test_teto_vira_aviso.py:500-513,544-568,801-807`.

## 2. O julgamento anterior ao filtro

Considere `e` e `s` as PKs de E em D às 17:30 e S em D+1 às 06:30. A termina em D e B começa em D+1. Ambas as cargas recebem as duas marcas, pelo pad existente. `app/ponto/turnos.py:1988-2004`.

### Mesmo template, marcos 21:30–05:42

| Segmento | Peça antes do filtro | Dia julgado | PKs |
|---|---|---|---|
| A | Aberto | D | `e` |
| A | Órfã | D+1 | `s` |
| B | Aberto | D | `e` |
| B | Órfã | D+1 | `s` |

O vão excede 732 minutos. Os dois julgamentos podem produzir o pendente de fecho com aviso em D. Durante o laço, o aberto ocupa D, razão pela qual a órfã recebe D+1. A guarda da n1o impede materializar o pendente em ambos. O filtro conserva o aberto de A e a órfã de B. `app/ponto/turnos.py:73-89,1293-1300,1444-1485,1531-1558,2008-2013`.

### Template diferente

**Há uma inconsistência no R4 referido.** O R4 escrito em x_1, assim como o R4 da n1o, utiliza o mesmo template. A fixture admite um segundo template diferente, mas o R4 não fornece esse argumento. Portanto, o seu gabarito de separação conflita diretamente com o contrato do col129. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:253-290,366-373`.

Horários diferentes também podem produzir julgamentos concordantes. Por exemplo, A livre 21:30–05:42 e B 20:00–07:00, com pausa 00:30–01:30 e DNA dos dois dias conforme os respectivos vínculos. Com somente E e S, os dois segmentos produzem as mesmas peças da tabela anterior. O teto do fecho consulta o DNA do dia D em ambos. Dedução por leitura, execução [nao verificado]. `app/ponto/turnos.py:1217-1256,1444-1485,2001-2005`.

Há também dissenso efetivo possível. Considere A livre 21:30–05:42, B 21:00–09:00 com pausa 06:00–07:00, D+1 sem marcos no DNA e nenhuma ata. A usa os seus marcos para julgar S. B encontra a pausa da sua escala e absorve S.

| Segmento | Peça antes do filtro | Dia julgado | PKs |
|---|---|---|---|
| A | Aberto | D | `e` |
| A | Órfã | D+1 | `s` |
| B | Aberto com S interna | D | `e,s` |

B não fecha pela O95, pois o vão ultrapassa os 732 minutos da jornada D. O filtro da n1o conserva somente `e`. Este contraexemplo é deduzido por leitura, reprodução ORM [nao verificado]. `app/escala/utils.py:85-110`, `app/ponto/turnos.py:1223-1246,1373-1393,1160-1175,2008-2013`.

## 3. Regra mínima

**Concordância dos julgamentos dos segmentos proprietários das duas peças, seguida de uma única materialização.**

A unidade de concordância deve ser o pendente já certificado após O68b e O95, incluindo:

- Identidade das duas pontas e PKs ordenadas de cada peça.
- Dias julgados do aberto, da órfã e do fecho.
- Fatos efetivos do aviso, incluindo marcos de borda, teto e vão.

Esses fatos já existem no pareador quando ele chega à guarda de segmento. `app/ponto/turnos.py:1471-1477,1527-1558`.

Para o fecho entre vínculos:

1. O dia do fecho coincide com o dia do aberto, e o dia julgado da órfã é o seguinte.
2. O segmento dono do aberto e o segmento dono da órfã apresentam o mesmo pendente certificado.
3. As duas peças proprietárias sobrevivem ao filtro, com todas as suas PKs presentes exatamente uma vez no agregado.
4. A composição substitui essas duas peças pelo fecho previamente julgado.

Proposta deduzida de `app/ponto/turnos.py:1531-1558,1973-2013`.

A conservação decorre da própria substituição. Antes, o agregado contém as PKs das duas peças. Depois, contém a concatenação das mesmas PKs, uma única vez. Nenhum outro turno participa da operação. `app/ponto/turnos.py:1534-1554`.

### Comparação das alternativas

| Alternativa | Resultado |
|---|---|
| Conferir a concordância após todos os pareamentos | Permite verificar as peças efetivamente sobreviventes e a multiplicidade global das PKs. Conserva a decisão do pareador. `app/ponto/turnos.py:1531-1558,2008-2013` |
| Comparar templates ou marcos antecipadamente | A igualdade dos marcos é insuficiente. A carga, os papéis da ata, o modo de absorção e as batidas posteriores podem mudar o julgamento. Templates diferentes também podem produzir o mesmo resultado pelo DNA compartilhado. `app/ponto/turnos.py:1210-1256,449-477,1362-1393` |
| Conferir somente o dia do fecho | Permite conservar o fecho em A e a órfã em B quando B discorda. `app/ponto/turnos.py:1543-1554,2008-2013` |

A composição consulta os dias e pendentes produzidos pelo próprio juiz. Cada segmento continua executando uma chamada a `parear_turnos`. O69/O142 continua escolhendo o proprietário dos dias e `_data_do_turno` continua atribuindo os dias às peças. `app/escala/alimentacao.py:240-298`, `app/ponto/turnos.py:255-332,1973-2013`.

### A lei responde?

A obrigação de fechar o col129 está respondida pelos cortes. A escolha em caso de dissenso efetivo entre segmentos tem uma lacuna.

| Lei candidata | O que resolve |
|---|---|
| L-085 | Jornada pertence ao dia em que começou, uma vez identificada a jornada. `app/docs/LEIS.md:119` |
| L-020, L-021 e O142 | Autoridade do DNA, vigência e proprietário do dia. Falta a precedência quando os segmentos atribuem papéis diferentes à mesma PK. `app/docs/LEIS.md:71-72`, `app/escala/alimentacao.py:281-298` |
| L-087 e L-061 | Papel julgado pela ata e consumo do julgamento existente. `app/docs/LEIS.md:97,121` |
| L-088 | Conservação do furo em aberto. `app/docs/LEIS.md:122` |
| L-081 | Cura mais restritiva entre candidatas de bug provado. `app/docs/LEIS.md:110` |
| L-099 | Coerência, determinismo, idempotência e destino do dado defeituoso. `app/docs/LEIS.md:124` |
| TETO-VIRA-AVISO | Fecha a classe autorizada, com aviso e controle de dinheiro. `app/docs/CORTES.md:710` |

**Lei que falta:** quando os segmentos discordam e nenhuma peça proprietária conserva determinada PK, pode a composição conservar a órfã já julgada pelo outro segmento, apesar do julgamento divergente do proprietário daquele dia?

A segunda tabela da seção 2 demonstra a necessidade dessa decisão. Nenhuma composição limitada à substituição de peças sobreviventes consegue recuperar essa S. A resposta universal de conservação de PKs depende dessa lei. `CLAUDE.md:193-203`, `app/docs/LEIS.md:138,140`, `app/ponto/turnos.py:2008-2013`.

## 4. Adversariais

Gabaritos propostos por leitura. Execução ORM [nao verificado].

| Caso | Resposta esperada |
|---|---|
| Três vínculos consecutivos A, B, C | A e B podem concordar sobre `e,s`. O eventual julgamento de C fora dos seus dias é descartado normalmente. Se C conservar uma reivindicação de qualquer dessas PKs, a guarda de multiplicidade impede a união. `app/ponto/turnos.py:1973-2013` |
| D+1 sem dono entre A e B | O segmento `None` conserva seus turnos. A composição exige os dois proprietários reais e dias adjacentes. `app/ponto/turnos.py:1967-1982` |
| S em D+2 | A não recebe S. Falta o pendente certificado de A. R1 permanece separado. `app/ponto/turnos.py:1991-1994`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:332-345` |
| Pausa declarada somente em B | Deve-se conferir o julgamento resultante. Quando B absorve S e a peça proprietária desaparece, incide a lacuna da seção 3. `app/ponto/turnos.py:1223-1237,1362-1393,2008-2013` |
| Duas órfãs, 06:30 e 07:00 de D+1 | Com marcos 21:30–05:42, a concordância sobre E e S1 fecha somente essas pontas. S2 permanece órfã, com PK própria. `app/ponto/turnos.py:449-477,1475-1485,1514-1558` |
| Aberto em D e fecho proposto em D+1 | Continua separado, mesmo que ambas as peças sobrevivam. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:375-382` |
| Foto de um dia contra consulta ampla | A composição ocorre no histórico antes do recorte de apresentação. Comparar todos os dias afetados, inclusive D+1 quando fica vazio. `app/ponto/turnos.py:3244-3248,3284-3297` |

A comparação deve incluir `assertCountEqual` das PKs e C9 na janela que contém as duas pontas. A `_foto` atual compara somente dia e horários. A `_consulta_virada` deve passar também pelos dias esvaziados pelo fecho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:155-159,301-330`.

A invariância com células fornecidas diferentes ou instante `ate` diferente está [nao verificado]. `app/ponto/turnos.py:3217-3230,3269-3273`.

## 5. Diff de produção proposto

O menor diff que considero defensável para a **concordância comprovada** conserva a guarda local da n1o, expõe os pendentes certificados que ela recusou e permite a composição exclusivamente sobre peças proprietárias existentes. A cura integral do dissenso sem peça continua dependendo da decisão acima.

Hunks propostos, aplicação e execução [nao verificado]. Origem em `app/ponto/turnos.py:46-50,1531-1559,1988-2013`.

```diff
@@ class _TurnosComAta(list):
-    def __init__(self, turnos, recusadas, batidas):
+    def __init__(self, turnos, recusadas, batidas, fechos_adiados=()):
         super().__init__(turnos)
         self.atas_recusadas = recusadas
         self.batidas = batidas
+        self.fechos_adiados = fechos_adiados

@@ antes de parear_turnos
+def _materializar_fecho_com_aviso(aberto, orfa, dia, marcos, teto_s, vao_s):
+    _declara_excesso_do_teto(
+        aberto.entrada, orfa.saida, marcos, teto_s, vao_s,
+        PAR_FECHADO_COM_AVISO)
+    return aberto._replace(
+        data_turno=dia, saida=orfa.saida, aberto=False,
+        batidas=aberto.batidas + orfa.batidas,
+        cross_meianoite=data_local(orfa.saida.timestamp) != dia)

@@ parear_turnos, depois de O68b e O95
+    adiados = []
     for entrada, saida, dia, marcos, teto_s, vao_s, separado in pendentes:
         ...
             if (aberto.aberto and aberto.entrada is not None and aberto.saida is None
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
-                turnos[i] = aberto._replace(...)
-                del turnos[j]
-                _declara_excesso_do_teto(...)
-                continue
+                    and _identidade_batida(orfa.saida) == chave_s):
+                if segmento is None or all(
+                        segmento[0] <= d <= segmento[1]
+                        for d in (aberto.data_turno, orfa.data_turno, dia)):
+                    turnos[i] = _materializar_fecho_com_aviso(
+                        aberto, orfa, dia, marcos, teto_s, vao_s)
+                    del turnos[j]
+                    continue
+                adiados.append((aberto, orfa, dia, marcos, teto_s, vao_s))
         if separado is not None:
             ...
-    return _TurnosComAta(turnos, recusadas, batidas)
+    return _TurnosComAta(turnos, recusadas, batidas, adiados)

@@ antes de _turnos_do_colab_puro
+def _compor_fechos_adiados(turnos, adiados):
+    if not adiados:
+        return turnos
+
+    usos = {}
+    for i, turno in enumerate(turnos):
+        for b in turno.batidas:
+            usos.setdefault(b.pk, []).append(i)
+
+    votos = {}
+    for aberto, orfa, dia, marcos, teto_s, vao_s in adiados:
+        if (dia != aberto.data_turno or
+                orfa.data_turno != dia + datetime.timedelta(days=1)):
+            continue
+        pe = tuple(b.pk for b in aberto.batidas)
+        ps = tuple(b.pk for b in orfa.batidas)
+        e, s = aberto.entrada.pk, orfa.saida.pk
+        if (e not in pe or s not in ps or None in pe + ps or
+                any(len(usos.get(pk, ())) != 1 for pk in pe + ps)):
+            continue
+        i, j = usos[e][0], usos[s][0]
+        if (i == j or any(usos[pk] != [i] for pk in pe)
+                or any(usos[pk] != [j] for pk in ps)):
+            continue
+
+        chave = (i, j, dia, pe, ps, tuple(marcos[:2]), teto_s, vao_s)
+        if turnos[i] is aberto:
+            votos.setdefault(chave, {})['aberto'] = marcos
+        if turnos[j] is orfa:
+            votos.setdefault(chave, {})['orfa'] = marcos
+
+    retirados = set()
+    for (i, j, dia, pe, ps, bordas, teto_s, vao_s), lados in votos.items():
+        if len(lados) != 2:
+            continue
+        orfa = turnos[j]
+        saida = _copy.copy(orfa.saida)
+        saida.__dict__.pop('_excesso_do_teto', None)
+        orfa = orfa._replace(
+            saida=saida,
+            batidas=tuple(saida if b.pk == saida.pk else b
+                          for b in orfa.batidas))
+        turnos[i] = _materializar_fecho_com_aviso(
+            turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
+        retirados.add(j)
+    return [t for j, t in enumerate(turnos) if j not in retirados]

@@ _turnos_do_colab_puro
     out = []
+    adiados = []
     for seg_ini, seg_fim, _dono_id, esc in segmentos:
         ...
-        out.extend(t for t in parear_turnos(seg_bs, ...)
-                   if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
+        julgados = parear_turnos(
+            seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
+            marcos_borda=mb, marcos_por_dia=_mpd_seg,
+            ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
+        out.extend(t for t in julgados
+                   if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
+        if esc is not None:
+            adiados.extend(julgados.fechos_adiados)
+    out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
```

A cópia da saída aceita é necessária porque o escritor do C9 conserva o primeiro carimbo. A composição precisa declarar o fecho na saída resultante, e o leitor existente reconhecerá as duas pontas pela PK. `app/ponto/turnos.py:176-221`.

A exclusividade entre acordos decorre do pendente consumir a entrada corrente e zerar `cur` no laço. Com PK única na carga histórica, o segmento proprietário apresenta uma única proposta para aquela entrada. `app/ponto/turnos.py:1471-1485,3217-3230`. Certificação de interações entre múltiplos pendentes [nao verificado].

### R1 a R6 de x_1

| RED | Resposta |
|---|---|
| R1, S em D+2 | Permanece separado. `test_o142_turno_invariante_na_janela.py:332-345` |
| R2, pausa em B e folga D+2 | Permanece separado, sem C9. `test_o142_turno_invariante_na_janela.py:347-355` |
| R3, S posterior | Permanece separado. A perda herdada de S1 continua explicitada no teste. `test_o142_turno_invariante_na_janela.py:357-364` | [nao verificado]
| **R4 literal, mesmo template** | **Muda para fechado em D, 780/732, cada PK uma vez.** `test_o142_turno_invariante_na_janela.py:366-373`, `test_teto_vira_aviso.py:544-568` |
| R4 adversarial, dia do fecho diferente do aberto | Permanece separado. `test_o142_turno_invariante_na_janela.py:375-382` |
| R5, tudo em A | Permanece fechado com aviso. `test_o142_turno_invariante_na_janela.py:384-392` |
| R6, D2 | Preserva o fecho de 1.380 minutos em S1 e o saldo declarado de S2. `test_o142_turno_invariante_na_janela.py:428-443` |

Os resultados da tabela são os gabaritos da proposta, execução [nao verificado].

### REDs adicionais e mutantes

| RED | Mutante que deve matar |
|---|---|
| Col129 25/10 e misto C9. Fechado em D, PKs únicas. `test_teto_vira_aviso.py:557-568,801-807` | Manter apenas a guarda n1o |
| Templates diferentes, julgamentos iguais | Exigir igualdade de template. `app/ponto/turnos.py:1223-1256` |
| Dissenso com aberto e órfã proprietários sobreviventes | Aceitar somente o pendente de A. `app/ponto/turnos.py:1531-1558` |
| R1 e R3 | Reintroduzir segunda passada ou aceitar pendente de B sozinho. `test_o142_turno_invariante_na_janela.py:332-364` |
| R4 adversarial | Retirar igualdade entre dia do aberto e dia do fecho. `test_o142_turno_invariante_na_janela.py:375-382` |
| Três segmentos com reivindicação concorrente | Retirar conferência global de multiplicidade. `app/ponto/turnos.py:2008-2013` |
| Dia sem dono | Permitir composição com segmento `None`. `app/ponto/turnos.py:1967-1982` |
| Duas órfãs | Escolher S por ordem ou proximidade, em vez da identidade certificada. `app/ponto/turnos.py:1534-1546` |
| C9 fechado e consulta estreita/ampla | Reutilizar o carimbo separado ou executar composição depois do recorte. `app/ponto/turnos.py:176-221,3284-3297` |

Morte dos mutantes [nao verificado].

**Portão:** os dois vermelhos fornecidos são compatíveis com a guarda n1o, conforme mostram as asserções das linhas 557 e 801 de `app/ponto/tests/test_teto_vira_aviso.py`. A cura proposta precisa dos REDs ORM e de medida de impacto por competência. `CLAUDE.md:162-174`, `app/docs/CORTES.md:706,710`.

`LEI-AKITA: origem=app/ponto/turnos.py:1531-1558,2008-2013, testemunha=pendentes e peças proprietárias, RED=R4+concordância+dissenso, quem-mais-le=pares_separados_pelo_teto e projeção histórica, juizes novos=0 para a concordância, padrao=juiz unico`

`CLAUDE.md:58-66`, `app/docs/GLOSSARIO.md:12`.

**1 pergunta de lei restante.** O destino de uma PK quando o dissenso elimina a sua peça proprietária. `CLAUDE.md:193-203`.

Leitura concluída. Diff apresentado em texto, sem aplicação. Suíte, mutantes e medida financeira [nao verificado]. [nao verificado]

## 19/12 03:29 · sessao 579714009f0c · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs ORM, mutantes M1–M5 e suíte | onde: app/ponto/turnos.py:1547

## 1. Construção entregue

- Retirada a segunda passada e restaurada a cópia rasa das batidas por segmento. `app/ponto/turnos.py:1999-2012`
- O fecho com aviso exige que os dias do aberto, da órfã e do fecho pertençam ao mesmo segmento. A separação conserva o carimbo C9 existente. `app/ponto/turnos.py:1543-1558`
- `_pks_do_turno` permanece disponível para seus demais consumidores. `app/ponto/turnos.py:2210,2224,2246,3312`
- Implementados R1–R6, o adversarial de R4 e os controles da n1m. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:301-457`

## 2. RED-CERTO

Conferi BASE e saída executando as funções puras extraídas do código, com os vínculos, marcos e batidas dos casos fornecidos em memória. A reprodução pela porta ORM, a suíte e a morte efetiva dos mutantes estão **[nao verificado]**. [nao verificado]

Os testes escritos consultam `turnos_do_colab`, comparam a fotografia diária com o recorte da consulta ampla e conferem a multiplicidade das PKs por `assertCountEqual`. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:301-309`

| Caso | BASE — resultado observado no corpo puro | Saída — resultado observado no corpo puro |
|---|---|---|
| R1 | Fecho de 1.530 e 1.560 min. Vermelho pela mudança de contrato. `BASE:2005-2024` | Aberto e órfã, C9 separado, cada PK uma vez. `turnos.py:1547-1558` |
| R2 | PK da saída duplicada. `BASE:2017-2024` | Aberto e órfã, cada PK uma vez. `turnos.py:2008-2012` |
| R3 | Fecho indevido E–S1 de 1.530 min. `BASE:2014-2023` | E aberta e S2 órfã. S1 permanece saldo. `turnos.py:459-477,2008-2012` |
| R4 | Fecho de 780 min entre segmentos. `BASE:1539-1547` | Aberto e órfã, C9 separado de 780/732 min. `turnos.py:1547-1558` |
| R4 adversarial | PK da entrada duplicada. `BASE:1539-1547,2024` | Aberto em D, órfã em D+1, C9 separado de 1.320/732 min. `turnos.py:1547-1558` |
| R5 | Fecho autorizado de 780 min. Controle positivo. `BASE:1539-1547` | Mesmo fecho, C9 `fechado_com_aviso`. `turnos.py:1550-1554` |
| R6 | Fecho de 1.380 min com S1, nos dois subcasos. `BASE:2003-2024` | Mesmo fecho com S1. Perda herdada de S2 permanece saldo. `turnos.py:459-477,2008-2012` |

### Controles da n1m

- L3b conserva 1.560 contra 1.561 minutos dentro do segmento A. O teto de 27 h também passou para esse segmento. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:394-414`
- Fecho anterior de 492 minutos preservado. As pontas seguintes permanecem separadas. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:416-425`
- Preservados D2 e o controle do par degenerado. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:427-457`
- Os controles de teto, col879 e dinheiro em `test_teto_vira_aviso.py` continuam com as asserções originais. `app/ponto/tests/test_teto_vira_aviso.py:105-129,643-707,762-788`

## 3. Mutantes

Cada diff deve ser aplicado independentemente sobre a saída. Os cinco passaram em `git apply --check`. A morte pela execução ORM fica **[nao verificado]**. [nao verificado]

### M1 — Retirar a guarda

Teste que deve matar: R1, `test_MORDE_virada_de_vinculo_com_saida_em_d_mais_2`. A saída desaparece no recorte de B. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:303,332-345`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1543,10 +1543,7 @@
             if (aberto.aberto and aberto.entrada is not None and aberto.saida is None
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
+                    and _identidade_batida(orfa.saida) == chave_s):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

### M2 — Conferir somente o dia do fecho

Testes que devem matar: R4 e seu adversarial. O primeiro expõe a duplicação da saída e o segundo expõe a duplicação da entrada. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:366-382`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1544,9 +1544,7 @@
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
+                    and _identidade_batida(orfa.saida) == chave_s
+                    and (segmento is None or segmento[0] <= dia <= segmento[1])):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

### M3 — Desligar a materialização no histórico

Teste que deve matar: R5, `test_controle_fecho_com_aviso_dentro_do_mesmo_segmento`. O fecho autorizado passa a duas peças separadas. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:384-392`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1544,9 +1544,7 @@
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
+                    and _identidade_batida(orfa.saida) == chave_s
+                    and segmento is None):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

### M4 — Retirar a alimentação do segmento

Teste que deve matar: R1, pela perda da saída. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:303,332-345`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2007,7 +2007,7 @@
         # meia-correcao, e o colab com troca de escala no mes e' justamente quem mais tem dia torto.
         out.extend(t for t in parear_turnos(seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
                                             marcos_borda=mb, marcos_por_dia=_mpd_seg,
-                                            ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
+                                            ultima_batida=ultima_bat)
                    if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
     out.sort(key=lambda t: t.data_turno)
     return out
```

### M5 — Reintroduzir a segunda passada da BASE

Mantém a alimentação da guarda na primeira passada e restaura a segunda carga original, com julgamento ampliado e substituição pela mesma PK de entrada. R2 deve morrer pela duplicação de S e R3 pelo fechamento indevido com S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:347-364`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1996,7 +1996,7 @@
         # batida (aviso em turnos.py ~898-900), e a mesma instancia aparecia em mais de um segmento --
         # o carimbo de um vazava para o julgamento do outro. Copia rasa: mesmo pk, mesmos campos,
         # carimbo por segmento.
-        seg_bs = [_copy.copy(b) for b in bs if b_lo_dt <= b.timestamp < b_hi_dt]
+        seg_bs = [b for b in bs if b_lo_dt <= b.timestamp < b_hi_dt]
         mi, mb = _marcos_de(esc)
         _te_s = getattr(esc, 'tipo_escala', None)
         _mpd_seg = None
@@ -2005,10 +2005,30 @@
             _mpd_seg = mpd_do_periodo()
         # o segmento recebe a mesma alimentacao do caminho de antes: papel meio-alimentado seria
         # meia-correcao, e o colab com troca de escala no mes e' justamente quem mais tem dia torto.
-        out.extend(t for t in parear_turnos(seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
-                                            marcos_borda=mb, marcos_por_dia=_mpd_seg,
-                                            ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
-                   if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
+        insumos = dict(papel_por_minuto=_papel, marcos_intervalo=mi, marcos_borda=mb,
+                       marcos_por_dia=_mpd_seg, ultima_batida=ultima_bat)
+        seg_turnos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs], segmento=(seg_ini, seg_fim), **insumos)
+                      if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
+        abertos = [i for i, t in enumerate(seg_turnos)
+                   if t.aberto and t.entrada is not None and t.entrada.pk is not None]
+        if abertos:
+            # Busca a saída faltante até o envelope contado da meia-noite seguinte ao segmento.
+            # O novo julgamento usa cópias próprias: os turnos já fechados mantêm seus carimbos.
+            b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
+                seg_fim + datetime.timedelta(days=1), datetime.time.min)) + datetime.timedelta(
+                    seconds=ENVELOPE_FECHO_SEGUNDOS)
+            extras = [b for b in bs if b_hi_dt <= b.timestamp <= b_hi_fecho]
+            if extras:
+                novos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs + extras], **insumos)
+                         if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
+                for i in abertos:
+                    fechado = next((t for t in novos if not t.aberto and t.entrada is not None
+                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk), None)
+                    if fechado is not None and not any(
+                            _pks_do_turno(fechado) & _pks_do_turno(t)
+                            for j, t in enumerate(seg_turnos) if j != i):
+                        seg_turnos[i] = fechado
+        out.extend(seg_turnos)
     out.sort(key=lambda t: t.data_turno)
     return out
 
```

## 4. Fechamento da construção

A conferência sintática por AST e `git diff --check` passaram nos arquivos editados. O histórico contém uma única chamada ao pareador por segmento. `app/ponto/turnos.py:2008`

Os comentários da materialização e dos controles foram atualizados. A ocorrência externa localizada sobre segunda passada trata do reaproveitamento de instâncias pelo motor, assunto distinto desta retirada. `app/ponto/turnos.py:1472,1530`, `app/docs/TICKETS.md:311`

Django, suíte, medida financeira das competências 10–12 e certificação final: **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/turnos.py:1543-1558, testemunha=data_turno e limites do segmento, RED=R1-R5 pela porta turnos_do_colab, quem-mais-le=pares_separados_pelo_teto e julgamento histórico, juizes novos=0, padrao=juiz unico

Perguntas de lei: 0.

## 19/12 03:26 · sessao 7ce1ace56201 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, R1-R3, mutantes e suite | onde: app/chamados/reconciliador.py:1105

## Diagnóstico

O caminho medido passa por `abrir`, no ramo `_costura_no_vivo` (`app/chamados/reconciliador.py:1032,1106,1125`).

O anexo x_4 demonstra as três operações acrescentadas pela c8:

- Consulta 162 — SAVEPOINT externo.
- Consulta 163 — aquisição redundante da trava do colaborador.
- Consulta 169 — RELEASE SAVEPOINT externo.

As consultas 165–168 correspondem ao atomic, à trava e ao dedup próprios de `ChamadoColaborador.abrir` (`app/chamados/models.py:998-1005`).

## Cura entregue

O atomic externo e a aquisição antecipada da trava passam a ocorrer somente no ramo de emissão. A costura no chamado vivo utiliza a proteção existente em `abrir` (`app/chamados/reconciliador.py:1103-1125`).

A consulta de cobrança viva permanece sob a trava, abrangida pelo mesmo atomic que envolve o nascimento (`app/chamados/reconciliador.py:1105-1137`).

### Conta esperada

Considerando `Q` como o custo da consulta de cobrança viva e `A` como o custo de preparar o contexto e executar `abrir`:

| Caminho | j2 | c8 | Cura |
|---|---:|---:|---:|
| Veto | Q | Q + 3 | Q + 3 |
| Nascimento | Q + A | Q + A + 3 | Q + A + 3 |
| Costura no vivo | A | A + 3 | A |
| Batida do selo | 223 | 226 | **223** |

Fonte: x_4, consultas 158–169, e `app/chamados/reconciliador.py:1105-1137`. Total após a cura [nao verificado].

O teto continua em 224 (`app/ponto/tests/test_selo_chokepoint_escrita.py:291`).

## RED e controles

- R1–R3 preservados integralmente (`app/chamados/tests/test_emissao_reemite_c2.py:402-441`).
- O RED de desempenho já existe em `app/ponto/tests/test_selo_chokepoint_escrita.py:531`.
- R4 é dispensável nesta solução, pois o veto continua no ramo existente, sob a trava (`app/chamados/reconciliador.py:1106-1124`).
- Selo de memória executado com dois testes OK. Os dublês existentes atendem à cura (`app/chamados/tests/test_e4b_c4v11_memoria.py:85-119`).

Certificação ORM, RED dos mutantes e suite [nao verificado]. [nao verificado]

## Mutantes

Os quatro diffs foram conferidos com `git apply --check` e compilação em memória.

### M1 — Remove a trava antecipada

RED esperado em R1 pela duplicação da cobrança (`app/chamados/tests/test_emissao_reemite_c2.py:419`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1104,7 +1104,6 @@
     # Na costura no vivo, abrir ja tem seu atomic e trava para o dedup.
     with nullcontext() if _costura_no_vivo else transaction.atomic():
         if not _costura_no_vivo:
-            PerguntaDisputa.trava_do_colaborador(colab)
             from itertools import chain
 
             from chamados.catalogo.modulos import MOTIVOS
```

### M2 — Remove a consulta sob a trava

O caminho escolhido possui uma única execução do predicado. Sua remoção permite o nascimento indevido, que R1 detecta (`app/chamados/tests/test_emissao_reemite_c2.py:419`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1105,23 +1105,6 @@
     with nullcontext() if _costura_no_vivo else transaction.atomic():
         if not _costura_no_vivo:
             PerguntaDisputa.trava_do_colaborador(colab)
-            from itertools import chain
-
-            from chamados.catalogo.modulos import MOTIVOS
-            from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
-
-            _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
-            # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
-            # a do acervo sem FK e com a chave de dia declarada no catalogo.
-            _outros = ChamadoColaborador.objects.filter(
-                colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
-            ).select_related('celula')
-            if _vivo is not None:
-                _outros = _outros.exclude(pk=_vivo.pk)
-            if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
-                   and dia_do_fato(ch, fortes=True) == _d_hz
-                   for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
-                return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M3 — Consulta fora do atomic

RED esperado em R1 pela consulta anterior à confirmação concorrente (`app/chamados/tests/test_emissao_reemite_c2.py:419-428`).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1102,26 +1102,27 @@
         return False
     # A consulta de cobranca e abrir ficam juntos sob a trava na emissao.
     # Na costura no vivo, abrir ja tem seu atomic e trava para o dedup.
+    if not _costura_no_vivo:
+        from itertools import chain
+
+        from chamados.catalogo.modulos import MOTIVOS
+        from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
+
+        _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
+        # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
+        # a do acervo sem FK e com a chave de dia declarada no catalogo.
+        _outros = ChamadoColaborador.objects.filter(
+            colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
+        ).select_related('celula')
+        if _vivo is not None:
+            _outros = _outros.exclude(pk=_vivo.pk)
+        if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
+               and dia_do_fato(ch, fortes=True) == _d_hz
+               for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
+            return False
     with nullcontext() if _costura_no_vivo else transaction.atomic():
         if not _costura_no_vivo:
             PerguntaDisputa.trava_do_colaborador(colab)
-            from itertools import chain
-
-            from chamados.catalogo.modulos import MOTIVOS
-            from chamados.juizes import cobranca_viva_do_dia, dia_do_fato, motivos_atendidos
-
-            _vivo = cobranca_viva_do_dia(colab, MOTIVOS, _d_hz)
-            # C8 elege a mais nova. Outra cobranca pode responder ao motivo, inclusive
-            # a do acervo sem FK e com a chave de dia declarada no catalogo.
-            _outros = ChamadoColaborador.objects.filter(
-                colaborador=colab, modulo_origem__in=MOTIVOS, status_local__in=VIVOS,
-            ).select_related('celula')
-            if _vivo is not None:
-                _outros = _outros.exclude(pk=_vivo.pk)
-            if any(p.motivo in motivos_atendidos(ch.categoria, ch.subcategoria)
-                   and dia_do_fato(ch, fortes=True) == _d_hz
-                   for ch in chain((_vivo,) if _vivo is not None else (), _outros)):
-                return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M4 — Restaura o custo redundante da c8

Adaptação do mutante de desempenho ao ramo efetivamente percorrido. Restaura o atomic e a trava externos incondicionais. RED esperado de 226 contra 224 (`app/ponto/tests/test_selo_chokepoint_escrita.py:291,531`, x_1).

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1102,9 +1102,9 @@
         return False
     # A consulta de cobranca e abrir ficam juntos sob a trava na emissao.
     # Na costura no vivo, abrir ja tem seu atomic e trava para o dedup.
-    with nullcontext() if _costura_no_vivo else transaction.atomic():
+    with transaction.atomic():
+        PerguntaDisputa.trava_do_colaborador(colab)
         if not _costura_no_vivo:
-            PerguntaDisputa.trava_do_colaborador(colab)
             from itertools import chain
 
             from chamados.catalogo.modulos import MOTIVOS
```

## LEI-AKITA

origem=app/chamados/reconciliador.py:951, testemunha=cobranca_viva_do_dia sob trava_do_colaborador (:1107-1124), RED=test_registrar_batida_com_3_furos_vivos_que_ficam, quem-mais-le=app/chamados/reconciliador.py:1908,2003; app/ponto/signals.py:245-257; app/chamados/juizes.py:90,2481,2505; app/chamados/services/disputa_emissao.py:498; escritor=app/chamados/models.py:929, juizes novos=0, padrao=Single Writer Principle.

## 19/12 03:16 · sessao 5cdb43c2015d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: retirar a segunda passada, preservar os pedacos na virada e selar pela porta ORM | onde: app/ponto/turnos.py:2003-2024

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestavel.** Escolho a saída (i), com uma guarda na materialização do fecho com aviso. Retirar somente a segunda passada deixaria viva a regressão original de desaparecimento da saída. `CLAUDE.md:162-179`, `app/ponto/turnos.py:1527-1551,1984-2024`.

## 1. A sonda x_6 conta para mais?

**Não há garantia de que seis seja o limite superior.** A sonda contém filtros que superestimam a incidência e outros que podem subestimá-la. `x_6_sonda.py:27-39`, `app/ponto/turnos.py:2003-2024`.

| Condição | Conferência |
|---|---|
| Existência de batida na faixa adicional | A sonda aceita qualquer batida. A candidata também aceita qualquer batida para disparar a segunda passada. |
| Entrada aberta | A sonda consulta a MAIN. A candidata consulta o resultado do seu próprio primeiro pareamento. |
| Dia do aberto | A sonda consulta somente D−1 e D. A candidata considera todos os abertos pertencentes ao segmento. |
| Substituição efetiva | A sonda dispensa a comprovação do fecho pela mesma PK e da ausência de colisão. Ambas são exigidas pela candidata. |

`x_6_sonda.py:27-39`, `app/ponto/turnos.py:2003-2024`.

### Falsos negativos e limites da medida

**A. Aberto exclusivo da candidata.** Se a primeira passada da candidata devolver um aberto ausente do resultado da MAIN, x_6 poderá deixar de contar o segmento. O materializador das linhas 1527-1547, isoladamente, apenas transforma aberto e órfã em fechado. Um aberto exclusivo dependeria de diferença anterior de geometria, alimentação ou atribuição de dia. A equivalência integral das duas árvores está [nao verificado]. `app/ponto/turnos.py:1244-1302,1441-1480,1527-1547`.

**B. Aberto anterior ao fim do segmento.** D−1 está contemplado. D−2 e qualquer dia anterior do mesmo segmento ficam fora da consulta de x_6. Esses abertos podem disparar a segunda passada. Além disso, a candidata exige a mesma PK de entrada, mas permite que a saída do substituto já estivesse na primeira carga. A geometria anterior pode mudar por causa das batidas adicionais examinadas pelo pareador. `x_6_sonda.py:36-39`, `app/ponto/turnos.py:449-477,2003-2024`.

**C. Borda das 02:00.** A sonda inclui 02:00:00 exatamente, como a candidata. Também inclui 02:00:00 com microssegundos positivos, que ultrapassam a borda da candidata. Esse último caso conta para mais. Sob o mesmo relógio e fuso, a condição das 02:00 não demonstra falso negativo. `x_6_sonda.py:27`, `app/ponto/turnos.py:2010-2013`.

**D. Células de borda.** As cargas diferem.

| Insumo | x_6 | Candidata |
|---|---|---|
| Células | `ini` até `fim+1` | `ini-2` até `fim+1` |
| Vínculos | `ini` até `fim+1`, mais geradoras | `ini-2` até `fim`, mais geradoras |

`x_6_sonda.py:22-25`, `app/ponto/turnos.py:1904,3244-3288`.

Na consulta individual com as mesmas células gravadas, os dias D e D+1 já estão na carga da sonda. A simples ampliação pela esquerda não demonstra mudança de dono dentro do histórico. A geradora e a vigência continuam governando a resposta. Empates de precedência, células fornecidas pelo chamador, carga em lote e reapresentação exigem conferência própria. `app/escala/alimentacao.py:150-162,281-298`, `app/ponto/turnos.py:3232-3288`.

A existência desses falsos negativos na frota está [nao verificado].

### Quanto pode pesar

| Medida | Número |
|---|---:|
| Colaboradores com batida | 727 |
| Colaboradores com virada | 498 |
| Viradas | 839 |
| Viradas com batida na faixa | 66 |
| Colaboradores distintos nessas 66 viradas | 48 |
| Colaboradores com aberto encontrado pela sonda | 6 |
| Abertos encontrados | 11 |

`x_5_medida_da_virada.txt:3-73`.

Portanto, sob equivalência da segmentação e da faixa, existem **42 colaboradores adicionais** nas linhas em que x_6 encontrou zero abertos. Confirmados os seis primeiros, bastariam outros quatro para atingir o limite de dez colaboradores. A quantidade efetiva de substituições pode inclusive ser zero. `x_5_medida_da_virada.txt:8-73`, `app/ponto/turnos.py:2017-2024`, `CLAUDE.md:233-238`.

A medida que falta deve observar:

- O primeiro pareamento real da candidata, com todos os abertos de cada segmento.
- O número de segundas passadas efetivamente disparadas e de substituições efetivadas.
- A diferença de multiplicidade das PKs em todo o histórico.
- Colaboradores, dias e minutos afetados por competência, inclusive no caminho financeiro.

`app/ponto/turnos.py:1970-2027,3284-3296`, `app/docs/CORTES.md:706`, `app/ponto/motor_calculo_v2.py:2665-2707`.

## 2. QUANTO AFETA — obra ou saldo?

**O número disponível favorece saldo para a cura ampliada da virada.** Os seis colaboradores representam 0,83% dos 727 colaboradores com batida. A classificação definitiva abaixo do limite de dez ainda depende da correção da medida. `x_5_medida_da_virada.txt:3-73`.

A lei aplicável é literal:

- ENTRADA-DE-OBRA — “abaixo de 10 colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra”. `CLAUDE.md:233-238`.
- LACO-MEDE-IMPACTO — “QUANTO AFETA, medido pela funcao real, em colabs e minutos por comp”. `app/docs/CORTES.md:706`.
- MENOS-E-MAIS — “TRAVA NA ORIGEM [...] e aviso simples, nunca com mecanismo novo no motor”. `CLAUDE.md:175-179`.

O corte de 17/12 declara que nenhuma folha do sistema das competências 10, 11 e 12 foi usada pelo DP. O histórico medido por x_5 alcança meses anteriores. Dinheiro efetivamente exportado errado nessa classe inteira e minutos afetados por competência estão [nao verificado]. `app/docs/CORTES.md:714`, `x_5_medida_da_virada.txt:8-73`.

**Distinção necessária para a decisão:** a recuperação ampliada dos pares na virada fica como saldo a medir. A eliminação das regressões criadas pela obra permanece obrigatória nesta fatia, qualquer que seja sua incidência. `CLAUDE.md:162-170,233-238`.

## 3. Escolha entre as duas saídas

### (i) Retirar a segunda passada

Retirar as linhas 2005-2023 elimina a origem direta dos dois bloqueios de x_1. Ainda resta uma regressão na primeira passada. `app/ponto/turnos.py:2003-2024`.

**Reconferência do contraexemplo de x_2, seção 2.**

Vínculo A até D, vínculo B a partir de D+1, marcos 21:30–05:42, E em D às 23:00 e S em D+2 às 00:30.

| Julgamento | MAIN, conforme lado anterior fornecido | Candidata sem segunda passada |
|---|---|---|
| A | E aberta em D | E aberta em D |
| B | E aberta em D, S órfã em D+1 | Fecho de 1.530 min atribuído a D |
| Agregado | E e S aparecem | S desaparece |

`app/ponto/turnos.py:300-319,1441-1478,1527-1551,1984-2004`. Identidade integral da MAIN [nao verificado].

A primeira carga de A acaba exclusivamente à meia-noite de D+2. B recebe as duas batidas, materializa o fecho com aviso e descarta esse resultado porque D está fora do seu segmento. **O desaparecimento é uma regressão da obra mesmo sem a segunda passada.** `app/ponto/turnos.py:1543-1547,1984-2004`.

### Forma menor de preservar a MAIN nesse ponto

Fornecer ao pareador os limites do segmento existente. Na materialização do pendente, exigir que os três dias já julgados pertençam ao segmento:

- Dia do aberto.
- Dia da órfã.
- Dia do fecho proposto.

A guarda usa exclusivamente `data_turno` e os limites já produzidos por `_turnos_do_colab_puro`. Quando a condição falha, as duas peças permanecem e o carimbo de separado segue pelo ramo existente. `app/ponto/turnos.py:1536-1551,1970-2004`.

Essa condição também protege a saída recebida pela carga original de A. Verificar somente se o dia do fecho pertence ao segmento permitiria fechar em A e conservar uma órfã em B, duplicando a saída. A condição sobre os três dias evita essa composição. `app/ponto/turnos.py:1539-1547,2003-2004`.

A prova localizada é por construção. Quando o fecho entra no resultado, substitui dois turnos que já entrariam no mesmo segmento. A concatenação das batidas conserva a multiplicidade das PKs. Quando alguma peça pertence a outro segmento, conserva-se o resultado separado anterior à materialização. `app/ponto/turnos.py:1543-1547`.

### (ii) Corrigir a segunda passada na origem

Para conservar a busca ampliada seria necessário responder conjuntamente pela saída reivindicada em outro segmento e pela batida posterior que muda a interpretação de uma saída já encontrada. Uma guarda adicional de colisão resolveria somente a primeira dessas condições. `app/ponto/turnos.py:1994-2024,449-477`.

O segundo contraexemplo de x_1 demonstra que a própria alimentação truncada pode produzir um fecho inadmissível quando o pareador recebe a sequência completa. `app/ponto/turnos.py:449-477,1443-1478,2010-2016`.

### Decisão pela lei viva

Escolho **(i), com a guarda na materialização**.

- PRINCÍPIO — “Bloqueiam a regressao criada pela volta” e “Duvida bloqueia”. A perda original e os dois bloqueios atuais precisam desaparecer. `CLAUDE.md:162-167`.
- LEI-AKITA 1 — “Cura vai no sitio que e' a FONTE.” O sítio é a união das duas peças em um turno, nas linhas 1539-1547. `CLAUDE.md:11-13`.
- LEI-AKITA 6 — “Achou bug provado no meio da fatia: cura na hora”. A confirmação exigida é pela porta ORM. `CLAUDE.md:25-26,165`.
- LEI-AKITA 9 — “ESCOPO DO AVAL E' LITERAL.” O corte de teto autoriza a classe do fecho com aviso e proíbe tocar o motor ou abrir porta nova. `CLAUDE.md:31-32`, `app/docs/CORTES.md:710`.
- MENOS-E-MAIS, ENTRADA-DE-OBRA e LACO-MEDE-IMPACTO sustentam retirar a ampliação cuja necessidade na frota ainda não foi demonstrada. `CLAUDE.md:175-179,233-238`, `app/docs/CORTES.md:706`.

O contrato x_4 deverá perder sua exigência de fechar o par de 1.530 minutos entre segmentos. Ela passa a ser saldo explícito da virada, conservando ambas as batidas e o aviso existente. `app/ponto/turnos.py:195-221,1539-1551`.

## 4. Diff proposto

O diff de produção abaixo restaura uma passada por segmento e contém uma única guarda adicional no escritor existente. A aplicação e execução estão [nao verificado].

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1177,6 +1177,6 @@
 def parear_turnos(batidas, marcos_intervalo=None, marcos_borda=None, marcos_por_dia=None,
                   intra_max_s=TETO_PAUSA_SEGUNDOS, cont_max_s=14 * 3600, papel_por_minuto=None,
-                  ultima_batida=None):
+                  ultima_batida=None, segmento=None):
     """Pareia batidas cruas (objs com .timestamp aware e .tipo E/S) em turnos.
     E abre turno; S fecha o aberto (cross-meia-noite OK). marcos_intervalo =
     (hii, hfi) da escala: batida que casa esses marcos NAO forma borda de turno
@@ -1536,10 +1536,14 @@
         if len(usos_e) == 1 and len(usos_s) == 1:
             i, j = usos_e[0], usos_s[0]
             aberto, orfa = turnos[i], turnos[j]
+            # O fecho conserva as pontas que pertencem ao segmento.
             if (aberto.aberto and aberto.entrada is not None and aberto.saida is None
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s):
+                    and _identidade_batida(orfa.saida) == chave_s
+                    and (segmento is None or all(
+                        segmento[0] <= d <= segmento[1]
+                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
@@ -1989,39 +1993,19 @@
         # batida (aviso em turnos.py ~898-900), e a mesma instancia aparecia em mais de um segmento --
         # o carimbo de um vazava para o julgamento do outro. Copia rasa: mesmo pk, mesmos campos,
         # carimbo por segmento.
-        seg_bs = [b for b in bs if b_lo_dt <= b.timestamp < b_hi_dt]
+        seg_bs = [_copy.copy(b) for b in bs if b_lo_dt <= b.timestamp < b_hi_dt]
         mi, mb = _marcos_de(esc)
         _te_s = getattr(esc, 'tipo_escala', None)
         _mpd_seg = None
         if _te_s is None or not (getattr(_te_s, 'hora_inicio_intervalo2', None)
                                  and getattr(_te_s, 'hora_fim_intervalo2', None)):
             _mpd_seg = mpd_do_periodo()
         # o segmento recebe a mesma alimentacao do caminho de antes: papel meio-alimentado seria
         # meia-correcao, e o colab com troca de escala no mes e' justamente quem mais tem dia torto.
-        insumos = dict(papel_por_minuto=_papel, marcos_intervalo=mi, marcos_borda=mb,
-                       marcos_por_dia=_mpd_seg, ultima_batida=ultima_bat)
-        seg_turnos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs], **insumos)
-                      if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
-        abertos = [i for i, t in enumerate(seg_turnos)
-                   if t.aberto and t.entrada is not None and t.entrada.pk is not None]
-        if abertos:
-            # Busca a saída faltante até o envelope contado da meia-noite seguinte ao segmento.
-            # O novo julgamento usa cópias próprias: os turnos já fechados mantêm seus carimbos.
-            b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
-                seg_fim + datetime.timedelta(days=1), datetime.time.min)) + datetime.timedelta(
-                    seconds=ENVELOPE_FECHO_SEGUNDOS)
-            extras = [b for b in bs if b_hi_dt <= b.timestamp <= b_hi_fecho]
-            if extras:
-                novos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs + extras], **insumos)
-                         if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
-                for i in abertos:
-                    fechado = next((t for t in novos if not t.aberto and t.entrada is not None
-                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk), None)
-                    if fechado is not None and not any(
-                            _pks_do_turno(fechado) & _pks_do_turno(t)
-                            for j, t in enumerate(seg_turnos) if j != i):
-                        seg_turnos[i] = fechado
-        out.extend(seg_turnos)
+        out.extend(t for t in parear_turnos(seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
+                                            marcos_borda=mb, marcos_por_dia=_mpd_seg,
+                                            ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
+                   if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
     out.sort(key=lambda t: t.data_turno)
     return out
```

`_pks_do_turno` permanece necessário pelos demais consumidores das linhas 2237, 2259 e 3325. O argumento opcional preserva o comportamento dos chamadores que fornecem diretamente as batidas ao pareador. `app/ponto/turnos.py:1177-1179,1567-1587,2223-2259,3325`.

### REDs pela porta ORM

Usar os vínculos, células, DNA e batidas gravados pela fixture `_virada`, generalizando-a para permitir dois templates e a folga sem marcos do primeiro contraexemplo. Julgar por `turnos_do_colab`. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:253-279`, `app/ponto/turnos.py:1907-1922`.

| Caso | Resultado exigido |
|---|---|
| **R1 — x_2 original.** E D 23:00, S D+2 00:30, template 21:30–05:42. | Aberto em D e órfã em D+1, cada PK exatamente uma vez. C9 separado de 1.530/732 min. |
| **R2 — x_1 BLOQUEIA 1.** Template A livre 21:30–05:42, B 20:00–07:00 com pausa 00:30–01:30, D+2 folga. Mesmas duas batidas. | Aberto em D e órfã em D+1, uma ocorrência de cada PK. |
| **R3 — x_1 BLOQUEIA 2.** E D 23:00, S1 D+2 00:30, S2 D+2 05:42. | E aberta em D, S2 órfã, nenhum fecho E–S1 de 1.530 minutos. A perda herdada de S1 permanece saldo. |
| **R4 — Saída dentro da carga original.** E D 17:30, S D+1 06:30, template 21:30–05:42. | Aberto e órfã, C9 separado de 780/732 min, cada PK uma vez. Sela a restauração nas peças de segmentos diferentes mesmo quando A recebeu S. |
| **R5 — Fecho autorizado dentro de A.** E D−2 17:30, S D−1 06:30, mesmo template. | Um fecho de 780 min em D−2, C9 `fechado_com_aviso`, cada PK uma vez. |
| **R6 — Controle D2.** E D 23:00, S1 D+1 22:00, S2 D+2 00:30, template 01:00–00:00. | O fecho original permanece em S1, 1.380 min, com e sem aberto anterior. |

`app/ponto/turnos.py:300-319,449-477,1441-1551,1984-2024`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:288-350`.

Acrescentaria um adversarial ao R4. E às 05:00 de D+1 e S às 03:00 de D+2, com marcos 21:30–05:42. A classificação do aberto pode indicar D enquanto o fecho indica D+1, pois a saída extrapola o envelope da véspera. Esperado na saída escolhida é conservar E aberta em D e S órfã, ambas uma vez. O caso sela a necessidade de conferir também o dia original do aberto. `app/ponto/turnos.py:307-316,1244-1253,1453-1478,1543-1547`. Reprodução [nao verificado].

Em todos os casos, comparar a fotografia de `[D,D]` com o recorte correspondente da consulta ampla. Contar PKs com `assertCountEqual`, inclusive as ocorrências repetidas, e conferir C9 pela consulta que contém ambas as pontas. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:155,292-318`, `app/ponto/turnos.py:195-221,3287-3296`.

### Mutantes

Aplicar independentemente sobre a saída proposta. A morte de cada um está [nao verificado].

**M1 — Retirar a guarda.** R1 perde S mesmo depois de retirada a segunda passada.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1540,10 +1540,7 @@
             if (aberto.aberto and aberto.entrada is not None and aberto.saida is None
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
+                    and _identidade_batida(orfa.saida) == chave_s):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

**M2 — Conferir apenas o dia do fecho.** R4 expõe a composição indevida entre A e B.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1541,9 +1541,7 @@
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
                     and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
+                    and (segmento is None or segmento[0] <= dia <= segmento[1])):
                 turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                            batidas=aberto.batidas + orfa.batidas,
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

**M3 — Desligar todos os fechos com aviso no caminho histórico.** R5 morre.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1541,9 +1541,7 @@
                     and _identidade_batida(aberto.entrada) == chave_e
                     and orfa.entrada is None and orfa.saida is not None
                     and _identidade_batida(orfa.saida) == chave_s
-                    and (segmento is None or all(
-                        segmento[0] <= d <= segmento[1]
-                        for d in (aberto.data_turno, orfa.data_turno, dia

[truncado em 20000 de 25676 caracteres]

## 19/12 03:15 · sessao 54ae6f7ef882 · - · - · origem=Ronald (tmux)

**Escolho (i), com cura localizada na materialização do fecho com aviso.** Retirar apenas a segunda passada reproduz a perda de S demonstrada em x_2. A recebe E aberta, B recebe ambas as batidas, materializa o fecho em D e o descarta pelo filtro de pertença. `app/ponto/turnos.py:1441-1478,1527-1551,1984-2004`.

A solução menor é materializar somente quando os dois pedaços originais e o resultado pertencem ao segmento que será devolvido:

```diff
-                  ultima_batida=None):
+                  ultima_batida=None, segmento=None):
```

```diff
-                    and _identidade_batida(orfa.saida) == chave_s):
+                    and _identidade_batida(orfa.saida) == chave_s
+                    and (segmento is None or all(
+                        segmento[0] <= d <= segmento[1]
+                        for d in (aberto.data_turno, orfa.data_turno, dia)))):
```

`app/ponto/turnos.py:1179,1542`.

Restaurar o pareamento único anterior a x_3 em `app/ponto/turnos.py:1992-2024`, acrescentando apenas `segmento=(seg_ini, seg_fim)` à chamada. A declaração da situação separada permanece no ramo existente das linhas 1550-1551.

A guarda conserva a multiplicidade das PKs na composição: os dois pedaços substituídos seriam ambos devolvidos pelo filtro, e o resultado concatenado também será devolvido. Os fechos anteriores à materialização continuam iguais. `app/ponto/turnos.py:1524-1551,2003-2004`.

A guarda somente sobre o dia materializado seria insuficiente, pois permitiria que A fundisse os pedaços enquanto B retivesse a órfã. O mesmo defeito pode ocorrer com S dentro da carga original. A restituição da separação precisa alcançar ambas as pontas. `app/ponto/turnos.py:1467-1478,1543-1547,2003-2004`.

**REDs pela porta ORM:**

- x_2, 1.530 e 1.560 min, espera E aberta e S órfã, C9 separado, cada PK uma vez. 1.561 min permanece sem aviso.
- x_1 B1, com templates diferentes, espera E aberta e S órfã, cada PK uma vez.
- x_1 B2, com S1 e S2, espera E aberta, S2 órfã e ausência do falso fecho de 1.530 min. A perda de S1 permanece saldo herdado.
- E D 23:00, S D+1 23:59:59, virada após D, espera preservação dos pedaços mesmo com S dentro da carga.
- E D+1 05:00, S D+2 03:00, virada após D, espera E aberta em D e S órfã em D+1. A materialização sem guarda pode duplicar E, pois o dia do fecho retorna ao dia civil da entrada.
- Controle de 750 minutos em segmento único, marcos 21:30–05:42, espera fecho com aviso de 750/732 min.

`app/ponto/turnos.py:300-316,449-477,1244-1253,1441-1478,1527-1551,1984-2004`. Fixtures e testes efetivamente executados [nao verificado].

Mutantes: retirar a guarda, suprimir a conferência da entrada, suprimir a conferência da órfã, retirar o filtro de pertença, reintroduzir a segunda passada, impedir toda materialização. Os REDs acima distinguem esses comportamentos. A guarda do dia materializado, isoladamente, tende a ser redundante quando ambos os pedaços têm pertença conferida, pois o dia fechado está entre os dias dos pedaços. `app/ponto/turnos.py:300-316,1290-1294,1540-1547,2003-2024`.

Nos testes n1m, reescrever 292-318 e 327-335 para os pedaços preservados, retirar 320-325 que certifica a faixa abolida, manter 337-350 como controle D2, retirar ou rebatizar 352-364 como caso de degeneração, sem proteção específica da segunda passada. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:292-364`.

A medida x_5 não abrange os casos em que a materialização da carga original atravessaria segmentos. O alcance financeiro dessa redução e a quantidade real de colaboradores envolvidos estão [nao verificado]. A decisão do laço deve explicitar essa condição e preservar o aval da classe aplicável dentro do segmento. `app/docs/CORTES.md:706,710`, `CLAUDE.md:162-179,233-238`. Nenhum arquivo alterado.

## 19/12 03:12 · sessao 1c417d650845 · - · - · origem=Ronald (tmux)

### 1. A sonda não estabelece um teto seguro

A candidata dispara a segunda passada quando existe qualquer entrada aberta pertencente ao segmento inteiro e qualquer batida na faixa adicional. A substituição exige também a mesma PK de entrada, turno fechado e ausência de colisão interna. `app/ponto/turnos.py:2003-2023`.

A sonda x_6 apresenta estes desvios:

- Conta abertos da MAIN, enquanto a candidata usa os seus próprios resultados. O materializador novo apenas fecha abertos existentes, portanto um aberto exclusivo da candidata dependeria de diferenças anteriores de geometria ou alimentação. A equivalência integral com a MAIN está [nao verificado]. `app/ponto/turnos.py:1527-1547`.
- Consulta somente os dias D−1 e D. Um aberto de D−2 ou anterior, pertencente ao mesmo segmento, basta para disparar a segunda passada. O código permite inclusive selecionar uma saída já presente na primeira carga. `app/ponto/turnos.py:2004-2023`.
- A sonda inclui exatamente 02:00:00 e também os microssegundos restantes desse segundo. A inclusão da borda está correta e o excedente constitui falso positivo. `app/ponto/turnos.py:2010-2013`.
- Carrega células desde `ini`, enquanto a candidata carrega desde `ini−2`. Também usa limites diferentes para carregar vínculos. Sob os mesmos dados gravados, os vínculos adicionais da borda, por si sós, não demonstram uma virada adicional. A vigência e a geradora do dia governam a escolha. A equivalência precisa ser conferida nos caminhos de lote, células fornecidas e reapresentação. `app/ponto/turnos.py:1904,3232-3288`, `app/escala/alimentacao.py:150-162,281-298`.

### 2. Quanto afeta

O raspado x_5 contém 839 viradas em 498 colaboradores, entre 727 com batidas. São 66 viradas qualificadas pela faixa em 48 colaboradores distintos. Seis colaboradores têm 11 abertos somados. Incidência efetiva da substituição [nao verificado].

Condicionada à equivalência dos limites e da segmentação, a contagem grosseira admite até 48 colaboradores elegíveis. Há 42 colaboradores adicionais às seis ocorrências observadas. Confirmadas as seis, bastariam quatro outros distintos para atingir o limiar da ENTRADA-DE-OBRA.

A lei exige medir colaboradores e minutos por competência antes de escolher a saída. Abaixo de dez colaboradores e sem dinheiro errado exportado, manda reduzir a lista ao DP ou aviso. `app/docs/CORTES.md:706`, `CLAUDE.md:233-238`.

Os seis observados favorecem reduzir o escopo da virada a saldo, mas ainda não certificam o limite. Faltam os gatilhos reais na primeira passada candidata em todo o segmento, a comparação de multiplicidade das PKs e o impacto financeiro por competência. [nao verificado].

A remoção da segunda passada continua exigindo preservar os fragmentos que a MAIN mostrava. Uma guarda genérica contra materializações fora do segmento atual pode criar duplicação quando a saída está dentro da carga original do segmento dono. A restrição deve atingir o fecho novo cuja saída não está disponível naquela carga, preservando o separado originalmente produzido. `app/ponto/turnos.py:1527-1551,1981-2004`.

## 19/12 03:11 · sessao bd8d4171b6be · - · - · origem=Ronald (tmux)

A fila tem seis destinos de saldo estrutural e um caso misto de parâmetros herdados com consequência nova. `CLAUDE.md:162-170,233-238`; `app/docs/LEIS.md:124`.

| Fila | Origem e destino |
|---|---|
| 1 | Criada pela obra. Limpeza retroativa do carimbo em memória. Saldo C9, pois a porta produtiva lê imediatamente o resultado e cada segmento usa cópias independentes. `app/ponto/turnos.py:176-180,1301-1302,2003`; `app/ponto/services/teto_na_lista.py:40,61`. |
| 2 | Herdada. Lavra parcial seguida de erro. Saldo estrutural na lavra C9. `app/ponto/services/teto_na_lista.py:81-108`; `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3 | Herdada. Dia da véspera com teto civil. Saldo C9, pela L-085. `app/ponto/turnos.py:208-220,300-317,1441-1475`; `app/docs/LEIS.md:119`. |
| 4 | Herdada. Excesso inferior a um minuto invisível no arredondamento. Saldo C9. `app/ponto/turnos.py:219,1443-1446`. |
| 5 | Herdada. Contadores de universos diferentes. Saldo C9. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138`. |
| 6 | Parâmetros herdados, divergência do aviso criada. Bateria v3. `app/ponto/turnos.py:1178,1458-1466`; `app/ponto/motor_calculo_v2.py:551-553,3810`; `app/docs/BACKLOG.md:1763`. Incidência real [nao verificado]. |
| 7 | Herdada. S2 pode desaparecer pelo tratamento de duração e filtro do segmento. Saldo estrutural da virada. `app/ponto/turnos.py:459-477,2003-2004`; `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350`. |

Os novos destinos são propostas. Seu registro efetivo no BACKLOG e a incidência na frota estão [nao verificado].

**Cura mínima complementar à retirada da segunda passada:** fornecer ao `parear_turnos` o intervalo do segmento existente e permitir a materialização do pendente somente quando o dia do aberto, o da órfã e o do fecho pertencem todos ao intervalo. A separação e o respectivo carimbo permanecem pelo caminho existente. Isso conserva as reivindicações originalmente distribuídas pelos segmentos, inclusive quando ambos carregam as batidas. `app/ponto/turnos.py:1527-1551,1970-2004`.

O corte `LACO-MEDE-IMPACTO` exige medida em colaboradores e minutos por competência antes da decisão. A retirada do mecanismo resolve as regressões introduzidas pela passada, preservando o tratamento autorizado pelo corte de teto nos pares internos ao segmento. `app/docs/CORTES.md:706,710`; `CLAUDE.md:162-179`.

## 19/12 03:07 · sessao 09e0645f499d · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: conferir medida do B1 e suíte integral | onde: app/escala/services/cadastro_realidade.py:1222

## Veredicto da f4n

**O B1 de x_10 está curado.** A supressão da A11 agregada passou a depender exclusivamente da identidade efetivamente medida e do mês civil medido, conforme decidiu x_13. A consulta ao vínculo atualmente responsável pelo fim da medição saiu. `app/escala/services/cadastro_realidade.py:1134-1138,1222-1226`

## 11. ESTA VOLTA

### (a) Reprodução do B1

Rastreamento estático pelas portas de produção.

1. Em 18/12, o Esmeril mede até 17/12. Registra A em `ecs_a11`. `app/ponto/services/esmeril_espelho.py:75-78,115-119,250-260`
2. O Retrato conserva o aviso de 16/12 pertencente a A. `app/folha/portas_retencao.py:369-385`
3. A criação retroativa de B em 17/12 encerra A em 16/12 e regenera o trecho afetado. `app/colaboradores/services/vinculo.py:245-252,316-361`
4. A lista resolve A para 16/12. Seu defeito mensal continua vigente. `app/escala/services/cadastro_realidade.py:675-693`
5. A igualdade entre EC medido, EC datado e mês medido é suficiente para suprimir a agregada. **Resultado: somente a A11 datada de A, com seu endereço.** `app/escala/services/cadastro_realidade.py:872-883,1222-1226`

No encerramento sem sucessor, a porta encerra A e o juiz devolve ausência de vínculo para 17/12. A identidade lavrada permanece A, portanto a datada de 16/12 continua representando a agregada. `app/colaboradores/services/vinculo.py:854-881`, `app/escala/alimentacao.py:286-299`, `app/escala/services/cadastro_realidade.py:1222-1226`

Os dois casos estão nos testes novos, inclusive endereço e contador de ocorrências no primeiro. `app/folha/tests/test_dono_cadastral_do_dia.py:579-635`

### (b) Tabela completa da supressão

Considerando A11 agregada medida para A em dezembro.

| EC datado | Mês datado | Resultado |
|---|---|---|
| A | Dezembro | Somente datada |
| B | Dezembro | Ambas |
| A | Novembro | Ambas |
| Desconhecido | Dezembro | Ambas |
| A, com EC medido desconhecido | Dezembro | Ambas |
| A, com mês medido desconhecido | Dezembro | Ambas |

Todos os resultados decorrem de `app/escala/services/cadastro_realidade.py:1222-1234`.

Cada colaborador possui uma única assinatura agregada A11 na medição. A supressão acontece depois da inclusão das datadas. Assim, outras datadas permanecem presentes. `app/ponto/services/esmeril_espelho.py:116-119,264-265`, `app/escala/services/cadastro_realidade.py:1160-1226`

### (c) Lavra antiga

Sem `ecs_a11`, ou sem `medido_ate`, permanecem ambas. É precisamente o comportamento conservador decidido em x_13 para identidade desconhecida. `app/escala/services/cadastro_realidade.py:1136-1138,1222-1226`

A duração prevista é até a próxima lavra bem-sucedida, programada diariamente às 08:52. Uma falha da rodada pode prolongar esse prazo. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:348-407`

Duração efetiva em produção [nao verificado].

### (d) Asserção invertida

**Correção pela regra.** Retirar `ecs_a11` da fixture elimina a evidência de identidade medida. O teste passa a exigir ambas exatamente nessa condição, preservando a supressão quando os dois campos existem. `app/folha/tests/test_dono_cadastral_do_dia.py:520-535`

### (e) Órfãos

Os três elementos nomeados em x_13 saíram. `dia_da_lavra` permanece utilizado na derivação de `mes_da_lavra`. O comentário da supressão corresponde à condição executada. `app/escala/services/cadastro_realidade.py:1027,1134-1138,1222-1226`

**FILA F1 — Campo residual `ec_id` em `_vinculos`.** A fatia inteira acrescentou o identificador do vínculo vigente ao dicionário. Os leitores da A11 utilizam `ec_do_dia` e `ecs_a11`; o consumidor de proposta utiliza os demais dados de `_vinculos`. Nenhum leitor desse novo `ec_id` foi encontrado. No caso A/B do B1, a linha transporta o identificador de B inutilmente. Sem efeito funcional demonstrado. `app/escala/services/cadastro_realidade.py:908-930,1133,1222-1226`, `app/escala/views.py:728-741`

## Bloqueios de x_10, um a um

| Bloqueio | Veredicto |
|---|---|
| Resumo atribui falta de permissão à oferta desaparecida | **Curado.** Recebe os estados calculados pelo detalhe. `app/colaboradores/views.py:1088-1092`, `app/folha/retrato_folha.py:1197-1202` |
| Terceira competência aberta conserva A11 falsa | **Curado.** Consulta o defeito mensal vigente. `app/escala/services/cadastro_realidade.py:675-687` |
| Atual entregue esconde anterior aberta | **Curado.** A caminhada continua pela anterior. `app/escala/services/cadastro_realidade.py:665-671` |
| Troca retroativa conserva defeito e endereço do vínculo antigo | **Curado.** Lista e oferta vigente consultam o carregador oficial. `app/escala/services/cadastro_realidade.py:675-693`, `app/folha/portas_retencao.py:306-317` |
| B1: duplicação da mesma pendência após troca retroativa | **Curado.** Supressão pela identidade medida. `app/escala/services/cadastro_realidade.py:1222-1226` |

## 1. UM DONO

Para os dois dias fornecidos em `x_4_medida.txt:4`, o resultado previsto pelo código é o seguinte.

| Dia | Resumo e detalhe | Lista administrativa |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 datada · CADASTRO |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 datada · CADASTRO |

`app/folha/portas_retencao.py:369-411`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`

- A publicação conserva fio, dono e ação provenientes do C19 e acrescenta o aviso. `app/folha/portas_retencao.py:387-411`
- PDF e Raio-X do Retrato utilizam `desenho_do_led`, incluindo a distribuição dos donos gravados. `app/folha/views_retrato.py:444-454,535-542`
- A retenção individual conserva fio, verbo e destinos autorizados, acrescidos do aviso. `app/folha/fora_da_folha.py:353-365`
- O vigia dá precedência à porta publicada pelo C19. `app/chamados/services/vigia_fio.py:644-667`
- A permissão do Plano exige leitura e edição da escala. A ausência de oferta resulta em `sem_destino`, enquanto a oferta recusada pelo portão resulta em `sem_portao`. `app/colaboradores/views.py:1003-1006`, `app/escala/views_plano_folgas.py:25-32`, `app/chamados/services/tarefa_do_dia.py:1008-1021`

Resultado efetivo nas telas de produção [nao verificado].

## 2. SEMÂNTICA

| Campo | Escritor e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, gravado por `montar_linhas` e lido por `fio_da_linha`. `app/folha/retrato_folha.py:478-491,1351-1354` |
| `fio`, `dono` do dia | Projeção do C19, consumida pela agregação e pelos rótulos diários. `app/folha/portas_retencao.py:387-407`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência, turno e alvo aplicáveis. O leitor utiliza o verbo gravado para consultar a oferta vigente. `app/folha/portas_retencao.py:149-154,245-305` |
| `enderecos` | Ofertas estruturadas, enriquecidas com EC e posto quando aplicáveis. `app/folha/portas_retencao.py:390-407` |
| `destinos` | Referências resumidas de tela e identificador. Seguem atendendo à leitura histórica. `app/folha/portas_retencao.py:394-407`, `app/chamados/services/tarefa_do_dia.py:1103-1131` |
| `aviso_cadastral` | Divergência cadastral do dia, com EC, posto e texto. Lido pela lista, gaveta e retenção individual. `app/folha/portas_retencao.py:369-421`, `app/escala/services/cadastro_realidade.py:673-693` |
| `avisos_cadastrais` | Projeção plural dos avisos publicados. Permite ler as fotos anteriores. `app/folha/retrato_folha.py:1271-1275,1365-1366`, `app/folha/portas_retencao.py:415-421` |
| `tarefas_retencao` | Acervo diário e demais bloqueios publicados pelo retentor. `app/folha/retrato_folha.py:1332-1354` |

A data do aviso é a data civil da célula retida. O mês empregado é o mês civil dessa data. O `dia_do_turno` é transportado separadamente para localizar a ação no Fio. `app/folha/export.py:1460-1467`, `app/folha/portas_retencao.py:149-154,369-385`, `app/chamados/services/tarefa_do_dia.py:997-1012`

## 3. FOTO

| Situação | Resultado |
|---|---|
| Foto anterior com aviso plural | Recupera o aviso e resolve vínculo e endereço atuais pela data. `app/folha/portas_retencao.py:415-421`, `app/escala/services/cadastro_realidade.py:675-693` |
| Foto anterior aos avisos | Conserva o fio agregado e a leitura legada disponível. `app/folha/retrato_folha.py:478-491,1141-1143` |
| Linha mista | Exibe datas e contagens por dono publicado. `app/folha/retrato_folha.py:603-629` |
| União de linhas | Concatena publicações e agrega os fios lavrados. `app/folha/retrato_folha.py:1037-1048` |
| Usuário sem edição da escala | Indica indisponibilidade da ação e omite o botão. `app/folha/retrato_folha.py:1103-1110,1133-1137` |
| Usuário sem acesso ao Retrato | Queryset vazio. `app/colaboradores/views.py:981-991` |
| Vínculo apagado depois da foto | A lista conserva o aviso, com EC, posto e URL vazios. `app/escala/services/cadastro_realidade.py:681-693,877-883` |
| Foto inexistente | A datada fica ausente. As demais assinaturas continuam pelo caminho normal. `app/escala/services/cadastro_realidade.py:661-671,1127-1134` |

O formato antigo válido, inclusive sem endereço, é aceito. Um aviso malformado sem data ou texto obrigatório poderia interromper a leitura, mas produtor desse formato em produção [nao verificado]. `app/folha/portas_retencao.py:375-385,415-421`, `app/escala/services/cadastro_realidade.py:673-693`

## 4. LISTA

- **C15:** retirada do produtor, do registro de assinaturas e da apresentação. A classe `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:36,689-693,1283`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`
- **Cobertura:** caminhada pelas competências consecutivas abertas, limitada ao acervo, com exclusão da atual entregue e parada na primeira anterior entregue. `app/escala/services/cadastro_realidade.py:654-674`, `app/ponto/services/esmeril_espelho.py:38-55`
- **Desempate:** F6 consulta o juiz atual em discordância ou reaproveita a resposta atual da C11. A C14 emprega a data da própria iteração. `app/escala/services/cadastro_realidade.py:1313-1351`
- **Apresentação:** HTML e PDF exibem a data, com endereço do EC, posto e mês civil pertinentes. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:872-883,1439-1451`

### Consumidores de `dias_na_lista`

| Consumidor | Efeito |
|---|---|
| Reatamento | Conserva o produtor específico C11 e a exigência de pai LIMBO vivo na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72` |
| Alarme | Reconhece os novos dias CADASTRO, retirando do fio morto dias sem porta que chegaram à lista administrativa. `app/chamados/services/vigia_fio.py:196-208,273-279` |
| Disputas | O backfill pode receber menos candidatos por selecionar a categoria `sem_porta`. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82` |

A medida fornecida contém 500 dias com aviso, dos quais 401 pertencem a pessoas já presentes pela agregada. Coincidência de EC/mês, número de colaboradores atingidos pelo B1 e cobertura efetiva posterior ao pouso [nao verificado]. `x_4_medida.txt:1-4` [nao verificado]

## 5. DINHEIRO

**Nenhuma alteração monetária identificada pelo caminho estático.**

1. A geração do TXT obtém a apuração em somente leitura e consulta `classificar_export`. `app/folha/views.py:182-188`
2. A classificação utiliza a autoridade de retenção das células julgadas. `app/folha/export.py:1096-1103,1356-1392`
3. Os avisos nascem posteriormente, na publicação dos dias retidos. `app/folha/fora_da_folha.py:147-169,218-258`
4. As rubricas continuam saindo dos fechamentos e do conjunto selecionado pelo export. `app/folha/export.py:826-850`
5. O juiz monetário de escala certa consulta diretamente `assinaturas_do_colab`; a coleta dos metadados é opcional. `app/escala/services/escala_certa.py:26-47`, `app/ponto/services/esmeril_espelho.py:115-119`
6. A relavra automática abrange as competências anterior e atual e grava exclusivamente `RetratoFolha.linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/retrato_folha.py:1486-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

Existe selo para a relavra de uma entregue, comparando conteúdo e hash do TXT e valores do fechamento. `app/folha/tests/test_dono_cadastral_do_dia.py:1044-1059`

Igualdade de minutos e hashes na frota [nao verificado].

## 6. LEIS

- A L-129 permanece vigente e preservada pela precedência da pergunta exigível e alcançável pelo colaborador. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:565-567`, `app/chamados/services/tarefa_do_dia.py:814-847`
- A L-099 atribui a divergência de folga indefinida ao cadastro, inclusive com batidas ímpares. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`
- O corte de 20/11 mantém a classificação cadastral da divergência. `app/docs/CORTES.md:648`
- A C11 conserva seu próprio predicado de célula indefinida, pergunta viva, ausência de porta, defeito mensal e terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`

A lei que dá o fio ao colaborador continua viva e atendida. O aviso da L-099 é publicado em campo próprio. `app/folha/portas_retencao.py:369-411`

## 7. SELO

O recibo fornecido registra **67 testes verdes**, RED com três falhas e os quatro mutantes mortos. `x_9_placares.txt:3-8` [nao verificado]

| Mutante | Falhas registradas |
|---|---:|
| M1 — Exigir vínculo atual no fim medido | 2 |
| M2 — Ignorar EC medido | 3 |
| M3 — Ignorar mês medido | 2 |
| M4 — Inferir EC medido ausente | 1 |

`x_9_placares.txt:4-7`

Os testes novos mordem pela quantidade de assinaturas, identidade, endereço e contador. `app/folha/tests/test_dono_cadastral_do_dia.py:579-635,738-765`

A fixture utiliza a medição real do Esmeril e as portas de criação retroativa e encerramento do vínculo. Força a lâmpada e a classe LIMBO para estabelecer o estado inicial. Há produtores reais de retenção indefinida e LIMBO. `app/folha/tests/test_dono_cadastral_do_dia.py:193-204,579-635,653-673`, `app/ponto/supra_juiz.py:261-262`, `app/folha/export.py:1482-1486`, `app/escala/regua_defesa.py:139-148,761-765`

A reprodução integral pelos produtores do estado inicial e o resultado da suíte integral [nao verificado]. [nao verificado]

## 9. LAVRA DO ESMERIL

Os dois campos são necessários à supressão segura decidida em x_13.

- `medido_ate` identifica o fim efetivamente medido, inclusive quando o carimbo pertence a outro mês.
- `ecs_a11` identifica o vínculo que originou a assinatura, inclusive quando inexistem células.

Ambos são produzidos durante a própria medição e gravados pelo escritor existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283,348-382`

| Leitor de `ler_lavra` | Com lavra anterior |
|---|---|
| Cadastro x Realidade | Conserva ambas se faltar identidade medida. `app/escala/services/cadastro_realidade.py:1136-1138,1222-1226` |
| Aplicação da proposta | Lê `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Lê `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Lê `por_colab` e vínculo vigente. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Leem as assinaturas existentes. `app/ponto/services/pautas_do_esmeril.py:27-35,57-61` |
| Pauta semanal | Lê `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API mensageria | Seleciona os quatro campos anteriores. `app/api/views_mensageria.py:1810-1814` |

A lavra vazia permite apresentar as datadas, reunidas antes de `ler_lavra`. `app/escala/services/cadastro_realidade.py:1107-1108,1127-1134`

**`janela` é equivalente à versão anterior pelo rastreamento estático.** Começa na atual, examina as anteriores até a primeira entregue ou sem célula e termina ontem. Sem empresa utiliza o corte padrão e dispensa K6. A atual entregue continua sendo incluída como ponto de partida da medição. `app/ponto/services/esmeril_espelho.py:38-78`, `app/ponto/janelas.py:48-84`

## 10. CAMPO NOVO

`sem_acesso` nasce na publicação individual, condicionado ao usuário, ao estado de permissão e à existência de oferta. As duas entradas da fotografia removem esse campo antes da gravação. `app/folha/portas_retencao.py:358-363`, `app/folha/fora_da_folha.py:269,309-313`

A lavra do Esmeril possui seu próprio produtor e o app continua consultando seu universo de perguntas. `app/ponto/services/esmeril_espelho.py:236-283`, `app/chamados/services/pergunta_no_app.py:70-79`

Sem os novos metadados, conservar as duas A11 até a próxima lavra bem-sucedida é o comportamento decidido em x_13. `app/escala/services/cadastro_realidade.py:1222-1226`, `app/config/crons.py:694`

## 8. CLASSES DE REPROVAÇÃO

| Classe | Resultado |
|---|---|
| Segundo juiz | C19, L-099 e juiz do vínculo preservados. `app/folha/portas_retencao.py:301-317,369-407` |
| Segundo escritor | Metadados passam pelo escritor existente. `app/ponto/services/esmeril_espelho.py:348-382` |
| Relógio fora da borda | A f4n utiliza os metadados da medição. `app/escala/services/cadastro_realidade.py:1134-1138` |
| Derivação paralela | Resolução pelo carregador oficial. `app/escala/alimentacao.py:346-370` |
| Consulta por linha | A f4n elimina a consulta adicional ao vínculo do fim medido. `app/escala/services/cadastro_realidade.py:1133-1138,1222-1226` |
| Selo sem mordida | Quatro mutantes mortos pelo recibo. `x_9_placares.txt:4-7` |
| Campo com dois significados | Identidade medida e identidade vigente da datada têm campos próprios. `app/ponto/services/esmeril_espelho.py:260`, `app/escala/services/cadastro_realidade.py:689-693,1222-1226` |
| Comentário órfão da cura | Comentário da supressão atualizado conforme a execução. `app/escala/services/cadastro_realidade.py:1134-1138` |

**Conclusão:** zero bloqueios demonstrados na f4n. Uma fila residual, F1. O despacho do pouso ainda depende da medida específica do B1 exigida pelo corte de 17/12 e da certificação integral. `app/docs/CORTES.md:706`, `CLAUDE.md:163-174`

Verificação por leitura. Nenhum arquivo alterado, nenhum subagente aberto e nenhum Django executado. Identidade Git da cópia, completude contra a base e resultado efetivo em produção [nao verificado].

## 19/12 03:07 · sessao b81f554850d1 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir a composição entre segmentos e selar a saída disputada | onde: app/ponto/turnos.py:2013-2025

## 1. Bloqueios da n1k

| Achado de x_5 | Situação atual |
|---|---|
| B1 — Herança financeira de seis horas | Remetido por x_6 à bateria v3 e à medida financeira na sombra. O mecanismo permanece alcançável. `app/ponto/motor_calculo_v2.py:2665-2707` |
| B2 — Perda do par entre segmentos | Resolvido para o contraexemplo original. A cura introduz dois outros contraexemplos, detalhados abaixo. `app/ponto/turnos.py:2003-2025` |
| B3 — HE nova sem decisão | Remetido por x_6 à medida financeira anterior ao opus final. `app/ponto/motor_calculo_v2.py:1562-1567,3147-3162` |

A absorção indevida do par seguinte, apontada em volta anterior, permanece corrigida pela precedência da separação civil e pela materialização posterior aos pós-passes. `app/ponto/turnos.py:1467-1480,1524-1551`

A identidade Git da cópia e da MAIN implantada está [nao verificado]. As comparações abaixo usam o lado anterior de x_1 e x_2.

## 2. Segundo pareamento

**A proteção dos turnos já fechados dentro do próprio segmento funciona.** A substituição percorre somente os índices originalmente abertos, exige a mesma PK de entrada e rejeita interseção com as PKs dos demais turnos daquele segmento. `app/ponto/turnos.py:2003-2024,2223-2224`

### BLOQUEIA 1 — A mesma saída sobrevive em dois segmentos

Contraexemplo pela regra, deduzido do código.

- Vínculo A termina em D, com marcos 21:30–05:42, intervalo livre.
- Vínculo B começa em D+1, com marcos 20:00–07:00, pausa 00:30–01:30.
- D+2 é folga, sem marcos no DNA.
- E em D às 23:00 e S em D+2 às 00:30. Sem ata interveniente.

A configuração é representável pelos modelos e pela porta que encerra o vínculo anterior. `app/escala/models.py:48-55,1007-1014,1938`, `app/colaboradores/services/vinculo.py:227-248`

| Julgamento | Resultado deduzido |
|---|---|
| A, primeira carga | E aberta em D, pois S ultrapassa a borda original. |
| A, segunda carga | E–S fechado em D, com aviso de 1.530/732 min. |
| B, primeira carga | A pausa do template B alcança S. A guarda de absorção de 14 h encerra o aberto e S fica órfã, atribuída a D+1. |

`app/ponto/turnos.py:1220-1228,1362-1368,300-310,1441-1466,1984-2024`

O resultado agregado contém a PK de S duas vezes. A guarda da linha 2021 examina somente `seg_turnos`. A extensão de `out` e sua ordenação conservam as duas reivindicações. A projeção por PK acaba atribuindo S a D+1, embora o turno fechado a reivindique para D. `app/ponto/turnos.py:2021-2027,3168-3175`

**MAIN:** A conservava E aberta e B conservava S órfã. Neste contraexemplo, cada PK aparecia uma vez. A duplicação é introduzida pelo segundo pareamento. `app/ponto/turnos.py:1984-2004`, lado anterior de x_2.

**Produtor:** `turnos_do_colab` pela carga ORM histórica, consumida também pelo espelho e pelo julgamento do evento de batida. `app/ponto/turnos.py:1919-1922,3287-3296,3317-3325`, `app/ponto/services/espelho.py:630-635`

Ocorrência na frota e reprodução executada [nao verificado].

### BLOQUEIA 2 — A borda adicional permite fechar com a saída errada

Mesmo template nos dois vínculos, 21:30–05:42, intervalo livre, sem ata interveniente.

| Batida | Instante |
|---|---|
| E | D, 23:00 |
| S1 | D+2, 00:30 |
| S2 | D+2, 05:42 |

A segunda carga de A termina às 02:00 de D+2. Recebe S1, fecha 1.530 minutos com aviso e ignora S2. `app/ponto/turnos.py:2010-2024,1464-1472,1536-1547`

Com a carga completa, `_marca_intra_duracao` reconhece S1 como interna: ela está longe das bordas e S2, cinco horas e doze minutos depois, coincide com o marco de saída. O vão E–S2 é de 1.842 minutos, superior às 26 horas. O68b e O95 também recusam o fechamento. `app/ponto/turnos.py:449-477,1443-1480,1071-1080,1162-1175`

Assim, a candidata produz um turno fechado que o próprio pareador, alimentado com as três batidas, deixaria aberto. A existência de uma PK de entrada idêntica é insuficiente para certificar a saída escolhida. `app/ponto/turnos.py:2017-2024`

**MAIN:** permanecia aberta em D e conservava a órfã S2. A perda da interna S1 já podia acontecer pelo filtro de pertença. O fechamento de 1.530 minutos é novo. `app/ponto/turnos.py:1984-2004`, lado anterior de x_1.

O erro alcança o realizado do dia exibido pelo espelho. `app/ponto/turnos.py:690-742`, `app/ponto/services/espelho.py:696-697`

Ocorrência na frota e reprodução executada [nao verificado].

### Demais situações de captura

- Com duas entradas abertas no mesmo segmento, a exigência da PK e a guarda de colisão protegem a entrada do outro turno. `app/ponto/turnos.py:2005-2024`
- Se a entrada da jornada seguinte foi esquecida, uma S isolada dentro de 26 h pode fechar o turno anterior pela classe autorizada. A pertença real dessa S depende dos fatos da jornada [nao verificado]. `app/ponto/turnos.py:1441-1472`
- O controle D2 mantém S1 às 22:00 de D+1, pagando a geometria de 1.380 minutos. S2 das 00:30 pode desaparecer também na MAIN, pois o segmento seguinte absorve S1 e descarta o turno atribuído a D. É saldo, registrado na fila 7. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350`, `app/ponto/turnos.py:459-477,2003-2004`

## 3. Invariância e insumos

**A janela de apresentação é aplicada depois do julgamento histórico.** O único chamador de produção de `_turnos_do_colab_puro` carrega todo o histórico disponível, calcula seus limites pelas marcas e somente depois recorta os turnos para `[ini,fim]`. Com os mesmos insumos e instante de corte, dia, competência e mês civil recebem o mesmo turno daquele dia. `app/ponto/turnos.py:3217-3248,3283-3296`

A carga alcança a nova borda, inclusive nos caminhos de evento, lote e reapresentação. O corte explícito `ate` continua limitando as batidas. `app/ponto/turnos.py:3210-3239,3317-3319,3408-3434`

Há uma ressalva, pois `celulas_fornecidas` substitui a alimentação gravada na janela solicitada. A invariância entre consultas com atas diferentes está [nao verificado]. `app/ponto/turnos.py:3269-3273`

| Insumo | Conferência |
|---|---|
| DNA | Carregado para o histórico completo. `app/ponto/turnos.py:3284-3288` |
| Template | Permanece o do segmento, inclusive para extras do vínculo seguinte. É a origem da divergência do BLOQUEIA 1. `app/ponto/turnos.py:1994-2002` |
| Papel da ata | Mesmo mapa histórico nos dois julgamentos. `app/ponto/turnos.py:1947,2001-2002` |
| Última batida | Mesmo instante histórico, respeitado por O95. `app/ponto/turnos.py:3288,1143-1149` |

O carimbo tem escritor único e as cópias independentes evitam sobrescrever os avisos do primeiro pareamento. O leitor deduplica pela identidade das duas pontas. Essa deduplicação de C9 não elimina a dupla reivindicação demonstrada no BLOQUEIA 1. `app/ponto/turnos.py:176-221,2003-2016`

## 4. Dinheiro e exportação

O fechamento geométrico introduz minutos onde antes havia período aberto. O motor chama o mesmo `parear_turnos`, porém possui alimentação e recorte próprios. A segunda passagem de `_turnos_do_colab_puro` não é consumida diretamente pelo motor. Isso importa particularmente para S em D+2, pois a fatia financeira recebe até D+1. `app/ponto/motor_calculo_v2.py:501-579,3043-3049`, `app/ponto/services/fechamento.py:280-295,395-397`

### Exemplo financeiro da fixture

Para E 17:30, S 06:30, cadastro 21:30–05:42, previsto líquido de 432 minutos, janela integral, piso zero e ausência de autorização:

| Parcela | Minutos |
|---|---:|
| Vão realizado bruto | 780 |
| Antecipação sujeita à decisão | 240 |
| Cauda após o marco de saída | 48 |
| Trabalhado após o recorte da entrada, incluindo a cauda | 540 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE50 e HE100 comum | 0 |
| Pendência de decisão | 288 |

`app/ponto/motor_calculo_v2.py:1873-1896,1928-1948,3053-3162`, `app/ponto/tests/test_teto_vira_aviso.py:762-778`

Em feriado devido pelo ciclo, a fixture exige ainda 432 minutos de HE100 de feriado. A autorização individual é dispensada para essa dobra pelo aval x_7. `app/ponto/tests/test_teto_vira_aviso.py:781-788`, `app/docs/LEIS.md:117`

### Caminho até o TXT

| Etapa | Origem conferida |
|---|---|
| Períodos do motor | `app/ponto/adaptador_motor.py:35-86` |
| Dia financeiro e herança | `app/ponto/motor_calculo_v2.py:2660-2707` |
| Decisão da janela | `app/ponto/motor_calculo_v2.py:1825-1837` |
| Espelho e pendência | `app/ponto/services/espelho.py:740-768,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-119` |
| Rubricas e gravação diária | `app/ponto/services/dia_pago.py:197-210,394-395` |
| Gravação mensal | `app/ponto/services/fechamento.py:1216-1223,1417-1427,1462-1475` |
| Retenção do colaborador | `app/folha/export.py:1109-1147` |

A retenção exige configuração ativa, pendência lavrada acima do limite e ausência de decisão viva. Matrículas já entregues são preservadas pela classificação. A recusa libera o portão como decisão registrada. `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229`

**Exportada pode ter o gravado recalculado**, inclusive por evento, pela L-113. A proteção específica da 09 permanece no código. A autorização das competências 10 e 11 consta do corte posterior. `app/ponto/services/fechamento.py:39-54,745-775,1417-1427,2266-2267`, `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:714`

Movimento efetivo do gravado, identidade do TXT e entrega ao DP [nao verificado].

### Medida obrigatória na sombra, fora da contagem deste laudo

- Comparar 10–12 por colaborador, dia financeiro e rubrica, incluindo todos os períodos afetados indiretamente pela herança de seis horas. `app/ponto/motor_calculo_v2.py:2665-2707`
- Cobrir janela desligada, sem vigência, saída desligada, piso, extra declarada e L-084 ancorada. `app/ponto/motor_calculo_v2.py:1544-1592,1746-1790,1928-1948`
- Exigir zero delta positivo de HE residual sem autorização, descontando uma única vez a dobra de feriado devida. `app/ponto/motor_calculo_v2.py:1994-2016,3147-3162`
- Comparar multiplicidade de cada PK, além de suas perdas. A comparação apenas por conjunto deixaria escapar o BLOQUEIA 1. `app/ponto/turnos.py:2021-2027`
- Conferir especificamente a saída D+2 no caminho financeiro de cada fatia. `app/ponto/services/fechamento.py:280-295,395-397`

O DIFF mensal existente agrega por colaborador e pode compensar aumentos entre dias. `app/ponto/services/diff_frota.py:61-88`

## 5. Os 19 pares reais

| Grupo | Pares | Leitura do predicado atual |
|---|---:|---|
| col129/col155 | 14 | Entradas fora do envelope anterior de 09:42 |
| col174 | 1 | Entrada após o envelope anterior |
| col450/col451 | 3 | Vésperas sem marcos |
| col879 | 1 | Entrada às 08:00 dentro do envelope anterior de 09:00 |

`x_9_medida_19_pares.txt:5-107`, `app/ponto/turnos.py:1456-1466`

Os 18 primeiros são elegíveis ao fecho pela geometria ras­pada. O col879 permanece separado pela guarda, com predecessor fechado e vão de 180 minutos. A fixture exige 480 trabalhados em 16/10, zero em 17/10 e HE zero nos dois dias. `app/ponto/tests/test_teto_vira_aviso.py:643-707`

A situação financeira real dos 19, a vigência das janelas, as decisões e as rubricas gravadas estão [nao verificado].

## 6. Custo

Para um histórico com \(N\) segmentos, o custo passa de \(N\) para \(N+Q\) pareamentos, sendo \(Q\) a quantidade de segmentos que possuem aberto elegível e batida na faixa adicional. Há no máximo uma passagem adicional por segmento, independentemente do número de abertos. O último segmento não tem batidas posteriores à própria carga, portanto \(Q \le N-1\). `app/ponto/turnos.py:1970-2027,3244-3248`

Leitores alcançados:

- Lavra C9. `app/ponto/services/teto_na_lista.py:61`
- Oráculo E6. `app/ponto/management/commands/e6_oraculo.py:159`
- Censo de fase 12x36. `app/ponto/management/commands/censo_fase_12x36.py:180`
- Lotes de status, furos e painel operacional. `app/ponto/status_dia.py:270`, `app/escala/services/furos_diarios.py:265`, `app/core/services/painel_op.py:299`
- Julgamento de eventos, potencialmente nas duas versões do histórico. `app/ponto/turnos.py:3317-3319`

Tempo adicional e quantidade efetiva de segmentos qualificados na frota [nao verificado].

## 7. Selo

O placar fornecido registra controle de 63 testes verdes, RED com quatro falhas e morte de L1, L2, L3, L3b e L4. `x_10_placares.txt:3,10-14,19` [nao verificado]

| Mordida | Asserção conferida |
|---|---|
| L1 — Retirar a busca | Identidade das PKs e fechamento de 1.530 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:292-318` |
| L2 — Retirar mesma PK | Controle do turno fechado anterior. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:327-335` |
| L3 — Borda de carga exclusiva | S exatamente em D+2 às 02:00. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:320-325` |
| L3b — Duração exclusiva | 1.560 fecha, 1.561 separa no teto de 732. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:292-318` |
| L4 — Substituição integral | Fecho anterior permanece em S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350` |

A prova de unicidade entre segmentos usa o mesmo template e apenas duas batidas. O selo da colisão interna verifica somente a janela estreita. Faltam os dois contraexemplos deste laudo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:292-318,352-364`

O teste de 1.620 minutos é coerente com o envelope declarado de 27 horas já existente no pareador da MAIN. Ele certifica a inclusão da borda **da carga**, distinta do limite de duração do aviso. `app/ponto/turnos.py:73-89,1443-1452`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:320-325`

Desde n1k, x_2 acrescenta as asserções da virada. No diff integral sobre MAIN, existem asserções alteradas deliberadamente para o novo comportamento: COL129, lista mista C9 e col879 com véspera aberta. Também muda o censo da composição. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`, `app/ponto/tests/test_col129_teto_vira_lista.py:73-86`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`, `app/core/tests/test_medida_turno_do_par.py:159,189`

**Possibilidade da fixture:** vínculos consecutivos, intervalo livre e ata nula são representáveis. O piso de 60 minutos do intervalo livre é cadastro, mesmo sem marcos de pausa. O subcaso de batidas opostas a 30 segundos exige atenção à porta de colisão, que admite criação com revisão por autoridade humana. `app/escala/models.py:109,899-934,1938`, `app/ponto/registro_batida.py:171-227`

As fixtures financeiras são representativas. Os domingos da competência 10 usam horários aproximados, enquanto x_9 apresenta durações de 782 e 783 minutos em dois deles. A reprodução exata dos segundos em produção está [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:33-38`, `x_9_medida_19_pares.txt:5-107`

## 8. Fila consolidada

| Fila | Contraexemplo e origem |
|---|---|
| 1. Limpeza retroativa do carimbo | Reparear as mesmas instâncias com cadastro corrigido apaga o aviso de um resultado anterior ainda retido. Criada pela obra. Produtor dessa reutilização em produção [nao verificado]. `app/ponto/turnos.py:176-180,1301-1302` |
| 2. Lavra parcial | Falha de um colaborador retira seus itens e o command grava o retrato antes de devolver erro. Herdada da MAIN. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| 3. Dia com marcos civis | Véspera 23:00–01:30, civil 04:00–06:00, E 00:00/S 08:00. C9 usa dia da véspera com teto civil de 360 minutos. Herdada. `app/ponto/turnos.py:208-219,307-317,1441-1475` |
| 4. Fração invisível | E 17:30:00/S 05:42:01 produz excesso, mas mostra 732/732 minutos. Arredondamento herdado. `app/ponto/turnos.py:219,1443-1446` |
| 5. Contadores | Retrato com duas empresas e lista filtrada por uma delas apresenta total distinto. Herdada. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |
| 6. Plantão | Véspera 08:00–08:00 e entrada seguinte às 09:00 podem receber envelopes distintos do juiz e do MotorPlantao. Parâmetros herdados, divergência do aviso criada pela obra. Incidência [nao verificado]. `app/ponto/turnos.py:85-89,1178,1458-1466`, `app/ponto/motor_calculo_v2.py:551-553,3810` |
| 7. S2 desaparecida no controle D2 | E 23:00, S1 22:00 de D+1, S2 00:30 de D+2, marcos 01:00–00:00. Perda de S2 herdada da MAIN. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350`, `app/ponto/turnos.py:459-477,2003-2004` |

B1 e B3 conservam os destinos determinados por x_6, incluindo a bateria v3 e VAO-DA-JORNADA-JUIZ. `app/docs/BACKLOG.md:1763,2397`

## 9. Classes de reprovação

- **Segundo juiz:** reutiliza `parear_turnos`, mas combina resultados incompatíveis entre segmentos, conforme os dois bloqueios. `app/ponto/turnos.py:2003-2027`
- **Segundo escritor:** carimbo em memória e escritor histórico do snapshot identificados. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108`
- **Relógio fora da borda:** a busca deriva da constante existente e respeita o instante de corte do carregador. `app/ponto/turnos.py:2010-2013,3217-3230`
- **Derivação paralela de dia:** permanece a herança financeira remetida à v3. A projeção que sobrescreve a PK duplicada constitui o BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:2665-2707`, `app/ponto/turnos.py:3168-3175`
- **Comentários falsos:** corrigidos os pontos exigidos de `app/escala/services/cadastro_realidade.py:78,107,120,428`, `app/config/crons.py:556-558` e `app/ponto/turnos.py:1522-1526`. Retiro essa fila.
- **Órfão deixado pela volta:** o pendente sobrevivente recupera o carimbo de separado. O símbolo antigo foi substituído pelos leitores e escritores atuais. `app/ponto/turnos.py:176-221,1550-1551`

**Decisão:** retornar B2 à construção localizada, com RED pela porta ORM para a dupla reivindicação entre vínculos e a saída alterada pela truncagem da segunda carga. Ambos são regressões determináveis pelo caminho de produção e enquadram-se no PRINCÍPIO. `CLAUDE.md:162-170`

A conferência foi somente por leitura. Execução adicional dos testes, suíte integral e medida financeira na sombra [nao verificado]. Nenhum arquivo criado, editado ou apagado. [nao verificado]

## 19/12 02:57 · sessao 5a58308d8021 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: verde | proximo: abrir REDs e construtor da fatia 2 em copia | onde: app/docs/RELATO.md:1048

**A. Aval confere com o recorte vivo fornecido.**

- PETREA: `416c4bc7e`, árvore `11116fb482adfb5b9cb2ef6e12255d45f7b3fe71`, ACHADO na p1, cura na p6 e w14 APROVADO. Pousou em `4ea9994d6`. `x_2_recorte_vivo.md:14`, `logs/PETREA-CODEX-1212-0945/final/laudo_w14.md:2`
- ABONO: `4ec74be05`, árvore `bc4daef0bc939d4aa9ac1b6e1c40693c84320ab4`, ACHADO na j10, cura e aprovação na c11. Junção refeita, p4 APROVADO e pouso `f66bbb392`. `x_2_recorte_vivo.md:23`, `logs/AVISO-ABONO-EM-DIA-TRABALHADO/final/laudo_p4.md:1`
- Ambos os B3 rearmados às 20:06:46. `app/docs/RELATO.md:14-15`

PROMPTS resume fielmente a autorização e sua condição, omitindo detalhes dos achados. O estado de espera pelo rearme foi superado. `app/docs/PROMPTS.md:4027`, `app/docs/RELATO.md:14-15`

**B. Indiferente à abertura da fatia 2.** x_1 limita a soltura do B3 às árvores identificadas e às junções condicionadas. A autorização de origem cobre a ampliação informativa pretendida. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:3418,3927`, `app/docs/BACKLOG.md:2906`

- Juiz e texto existentes confirmados. O lote efetivamente descarta os avisos dos sucessos. `app/ponto/services/ausencia.py:251-276`, `app/ponto/views.py:3657-3686`
- Aprovação atingiu 23/9 colaboradores e edição 19/8 nas competências 11/12. Commands atingiram 2/0. Nenhuma empresa atingida com TXT entregue. A atribuição isolada a Lançar ausência ou API permanece [nao verificado]. Cabe o aviso simples autorizado, conforme a ENTRADA-DE-OBRA. `app/docs/RELATO.md:1048`, `CLAUDE.md:233-238`

**C. Nenhuma oposição encontrada.** A lei permite a liberação do B3 nos limites autorizados, mantém o juiz único, exige aviso informativo conforme B-B21 e preserva o rito de mão única. `CLAUDE.md:159-178,189-192`, `.claude/skills/paradas-e-avais/SKILL.md:20-31`, `app/docs/LEIS.md:59-60,160`, `app/docs/CORTES.md:464`

**D. PRONTO verificável pelas árvores, rearme, inteira, laudo final e pouso.** Abono cumpriu a condição com 20.751 testes verdes, p4 APROVADO e pouso rc=0. `app/docs/RELATO.md:881,1020`

Inteira final da PETREA sobre a w14, horário exato da reprovação j10 e conferência Git independente [nao verificado]. Essas lacunas limitam a certificação retrospectiva dos pousos, sem alterar a autorização da fatia 2. `CLAUDE.md:189-192`, `app/docs/BACKLOG.md:2906`

perguntas de lei: 0

## 19/12 02:56 · sessao c89bd55a213d · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 4 | proximo: Ronald aprovar o BACKLOG como fonte das obras | onde: bin/gerar_backlog.py:119

**Recomendo o BACKLOG como fonte única da identidade, do dono e do estado de cada obra.** A GRADE passa a derivar essa situação pelo ID da obra. PENDENTES conserva a declaração técnica de cada sítio, vinculada à obra responsável. Esse desenho aproveita a fila existente e o rito de baixa por impressão. `bin/hook_stop_fila1.py:242–310`, `bin/gerar_inventario.py:376–403`, `app/core/registro_baixa.py:44–104`.

## 1. Quatro achados

| Achado | Evidência |
|---|---|
| GRADE desatualizada | O BACKLOG registra a redução de 469 para 236 obras em 11/12. A GRADE desta cópia ainda conta 469. `app/docs/BACKLOG.md:2366`, `app/docs/GRADE-MESTRA.md:23`. |
| BACKLOG desatualizado | A tabela publicada contém 278 sítios, contra 242 em PENDENTES. Diferença de 36, conforme o anexo x_1. `app/docs/BACKLOG.md:2970`, `app/core/juizes.py:387`. |
| **Regeneração perigosa** | `gerar_backlog.py` preserva somente a janela até `OBRAS:FIM`. As 166 linhas posteriores à tabela de sítios seriam perdidas. Duas obras da raia vigente estão exclusivamente nessa região. `bin/gerar_backlog.py:102–140`, `app/docs/BACKLOG.md:3297–3462,3346,3355`. |
| Contador paralelo incompleto | `sitios_por_pergunta.py` lê a declaração inicial de PENDENTES, mas ignora as atribuições posteriores por família. Pode apresentar zero com sítios registrados. `bin/sitios_por_pergunta.py:59–98`, `app/core/juizes.py:387–407,494,770,1073`. |

O próprio BACKLOG já registrou uma ocorrência anterior de obras fora da janela preservada pelo gerador. `app/docs/BACKLOG.md:1255`.

## 2. Censo de escritores e leitores

Censo das referências executáveis encontradas na cópia, incluindo consumidores indiretos. Instalação efetiva de serviços, crontab e execução em produção [nao verificado].

### GRADE-MESTRA

| Papel | Sítio |
|---|---|
| Escritor da fonte JSON | Sessão, no commit do marco. `app/docs/GRADE-MESTRA.md:2–9`. |
| Gerador de Markdown e placar | `bin/placar_grade.py:243–313,520–549,722–767`. |
| Publicador | Leitura da emissão privada, raspagem e publicação. `bin/relato.sh:93–143,246,260–261`. |
| INVENTARIO-GERADOR | Lê GRADE, BACKLOG, RELATO, bateria e FILA. Emite seis documentos e manifesto. `bin/gerar_inventario.py:71–79,376–403,433–491,698–732`. |
| Publicação do inventário | `bin/relato.sh:169–209`. |
| Agendamento | RELATO a cada cinco minutos pelo timer declarado. `bin/hasner-relato.timer:5–7`, `bin/hasner-relato.service:12–15`. |
| Selos | `bin/tests/test_placar_grade.sh:6–21`, `bin/tests/test_grade_fonte_em_dados.py:88,732`, `bin/tests/test_inventario_gerador.sh:6–9`, `bin/tests/test_grade_publicada.py:454,646,853,923,932,1172`. |
| Hook ou tela de produto diretamente consumidora | [nao verificado]. |

### BACKLOG

| Papel | Sítio |
|---|---|
| Escritor das obras e ordem viva | Sessão, a partir dos prompts e cortes. `CLAUDE.md:272`, `app/docs/BACKLOG.md:1360–1364`. |
| Escritor da célula de estado | `bin/backlog_estado.py:25–70`. Pesquisa o ID e escreve a primeira linha encontrada. |
| Escritor da tabela de sítios | `bin/gerar_backlog.py:63–140`. Lê PENDENTES e regenera o documento. |
| Gerador do topo | `bin/gerar_backlog_topo.py:11–42`. Resume os IDs numéricos O seguida de número. |
| Publicador e timer | `bin/relato.sh:39,239–261`, `bin/hasner-relato.service:15`, `bin/hasner-relato.timer:6`. |
| Hook Stop | `.claude/settings.json:3–9`, `bin/hook_stop_fila1.py:203–235,247–310,381–435`. |
| Hook de passagem de contexto | `.claude/settings.json:14–20`, `bin/handoff_sessao.sh:53–85,300–327`. |
| Disjuntor, raias e colheita | `bin/disjuntor.py:3280–3291,3895,3954–3956,4035–4037`, `bin/rc_sem_colher.py:679–725,828–870,894`, `bin/rito.py:16,87`, `bin/colher_rc.py:16`. |
| Obras interrompidas e ESTADO | `bin/interrompidas_estado.py:85–135`, `bin/gerar_estado.py:214–218`. |
| Inventário | `bin/gerar_inventario.py:376–403,451–481`. |
| Fabricante residual | `bin/fabricante_alvo.py:238–284,310–320`. Desligamento previsto em `app/docs/CORTES.md:707`. |
| Raspagem/publicação | `bin/nome_no_texto.py:29–37`. |
| Tela | Documentos publicados pelo RELATO. Tela Django consumidora direta [nao verificado]. | [nao verificado]

Selos consumidores do BACKLOG, em `bin/tests/`:

- `test_prompt_virou_item.sh:14–18`, `test_hook_le_o_marcador.sh:5,49`, `test_hook_nao_cobra_congelado.sh:117`, `test_hook_stop_borda.sh:13,19`, `test_hook_estado_e_a_coluna.sh:80–81`.
- `test_handoff_sessao.sh:211–216`, `test_raias_viva.sh:2,15,63`, `test_interrompidas_estado.sh:14`.
- `test_fabricante_backlog.sh:8–11,53–54`, `test_fabricante_le_a_ordem.sh:4–12`, `test_publicacao_sem_nome.sh:19`, `test_grade_fonte_em_dados.py:735`.

A régua chama os selos de host. Há também leitura específica de obra pelo verificador E4B. `bin/regua.sh:138–145`, `app/chamados/tests/e4b_c4_verificar.py:208–215`.

### PENDENTES

| Papel | Sítio |
|---|---|
| Declaração dos sítios e contadores | `app/core/juizes.py:382–387,1396–1405,1511–1517`. |
| Escritor de baixa diferida | `app/core/registro_baixa.py:10–19,44–104`. |
| Integração da baixa antes da suíte e reversão | `app/core/integrador_lote.py:324–340,410–480`. |
| Agendamento declarado do integrador | `bin/integrador.sh:3,24,52`, `bin/hasner-integrador.timer:1–7`. |
| Geradores e censo | `bin/gerar_backlog.py:63–100`, `bin/censo_registro.py:34–71`, `bin/sitios_por_pergunta.py:42–98`. |
| Fabricante residual | `bin/fabricante_alvo.py:287–322`, ainda utilizado parcialmente pelo `bin/censo_registro.py:27,43`. |
| Mapa e arquitetura | `bin/gerar_mapa_juizes.py:15–24,54–69`, `app/core/management/commands/gerar_diagrama.py:341–347,627–650,751–775`. |
| Placar | `bin/placar_code.sh:336,362–363,394,447,502–504`, `app/core/placar_registro.py:17`. |
| Matriz estrutural | `app/core/contratos_estruturais.py:167,227,252,268,360,382,451`. |
| Copiloto | `app/api/urls.py:32`, `app/api/views_mensageria.py:1451–1475`, `mensageria/nucleo/core_client.py:211–213`, `mensageria/nucleo/ferramentas.py:412,1695–1726`. |
| Hook e suíte indiretos | `bin/regua.sh:134–138,168`, `app/core/hooks/pre-push.sh:80–87`, `bin/molde_autocura/cadeia.sh:40–42`, `bin/molde_fatia/cadeia.sh:41–42`. |
| Tela administrativa direta | [nao verificado]. |

**Selos que dependem do registro técnico:**

- `app/core/tests/test_contract_juiz_tela.py:36–90`, `test_contract_portas.py:17–27`, `test_selo_contratos_estruturais.py:24–25,85–93`, `test_selo_estrutural.py:28–31`.
- Em `app/ponto/tests/`, `test_contract_juiz_ausencia.py:106–128`, `test_contract_juiz_fechamento.py:142–166`, `test_contract_juiz_celula.py:97–110`, `test_contract_juiz_feriado.py:90–100`, `test_contract_juiz_batida.py:474–480`, `test_contract_juiz_turno.py:80–82`.
- `app/chamados/tests/test_contract_juiz_chamado.py:79–94`, `app/escala/tests/test_contract_juiz_escala.py:321–331`.
- `app/core/tests/test_placar_registro_ausencia.py:10–13`, `test_selo_diagrama_do_codigo.py:172–185`, `test_selo_baixa_diferida.py:100–129,202`, `bin/tests/test_baixa_diferida_host.sh:56–66`.
- Há consumidores específicos de regressão, como `app/core/tests/test_badge_navbar_consome_particao.py:61`, `app/ponto/tests/test_realizado_do_dia_autoridade.py:154` e `app/escala/tests/test_dia_batida_c1.py:75`.
- Os 24 selos de smoke consumidores das portas abrangem os cadastros, comunicados, feriados, pautas, regularização e escala. Exemplos de dependências diretas: `app/core/tests/test_smoke_clique_console_sininho.py:143`, `app/pautas/tests/test_smoke_clique_pauta_escrever.py:198`, `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:137`, `app/escala/tests/test_smoke_clique_wizard_preview.py:236`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:171`.

O mapa de juízes e o fabricante estão abrangidos pelo corte de limpeza. Seus consumidores residuais precisam ser considerados antes da retirada. `app/docs/CORTES.md:707`, `app/docs/BACKLOG.md:3324`.

## 3. O que cada registro responde

| Registro | Informação própria | Chave proposta |
|---|---|---|
| BACKLOG | Qual obra existe, seu mandato, dono, andamento, ordem, dependência e prova de fechamento. `app/docs/BACKLOG.md:722,1364,1489`. | ID literal da obra. |
| GRADE | Balde, nove etapas de execução, complementos, dependências, portão e quantidade de BOs que a obra resolve. `bin/placar_grade.py:31–51`, `app/docs/GRADE-MESTRA.md:9–10`. | Mesmo ID da obra e ID da obra-mãe. |
| PENDENTES | Qual sítio ainda responde por conta própria, qual pergunta, impressão, zona e motivo. `app/core/juizes.py:382–383`. | Família + arquivo + impressão, com referência ao ID da obra dona. |

A baixa atual recebe a família, mas a busca efetiva casa arquivo e impressão. A associação deve exigir unicidade da chave completa. `app/core/registro_baixa.py:44–104`.

### Correspondência medida

| Comparação literal | Resultado |
|---|---:|
| Registros na GRADE JSON | 1.164 |
| Obras principais | 469 |
| Complementos | 554 |
| Obsoletas | 141 |
| IDs da GRADE encontrados no bloco OBRAS | 1.152 |
| IDs da GRADE sem correspondência literal | **12** |
| Correspondências ambíguas | 3 |
| IDs distintos do BACKLOG, contando a cauda | 2.373 |
| IDs literais do BACKLOG ausentes da GRADE | **1.221** |

Base da contagem por primeira célula literal e ID JSON, `app/docs/GRADE-MESTRA.json:3–1166`, `app/docs/BACKLOG.md:722–2968,3297–3462`. A equivalência semântica dos IDs sujeitos a raspagem, aliases, complementos e renomeações permanece [nao verificado]. Esses totais têm universo diferente dos 592 itens do laudo.

**271 IDs ainda aparecem como obra na GRADE**, embora o BACKLOG tenha marca de saída para 83 e marca de morte para outros 188. `app/docs/BACKLOG.md:722–2968`, `app/docs/GRADE-MESTRA.json:3–1166`.

Exemplo concreto: PERGUNTA-SEM-SELO está `REGISTRADA` na GRADE, mas recebeu a marca de saída em 11/12 no BACKLOG. `app/docs/GRADE-MESTRA.json:3`, `app/docs/BACKLOG.md:817`.

### PENDENTES × obras

- Dos 278 sítios históricos, 36 desapareceram do registro, permanecendo 242. O anexo x_1 estabelece a correspondência por arquivo e impressão. `app/docs/BACKLOG.md:2970–3296`, `app/core/juizes.py:494–515,770–1200`.
- Os 231 sítios restantes de tela e portas têm origem histórica na O31. Os 11 de feriado/prazo têm origem histórica em S6. A titularidade atual dos 11 precisa de conferência. `app/docs/BACKLOG.md:1489`, `app/docs/TICKETS.md:970`.
- Os **242 carecem de vínculo explícito com um ID de obra** no formato atual. `app/core/juizes.py:382–383`.

O ID ordinal `TELA-01`, `PORT-01` etc. muda a cada baixa. O número de linha também envelhece. O INVENTARIO-GERADOR já procura a obra pelo ID literal quando a referência à linha deixa de servir. `bin/gerar_backlog.py:84–92`, `bin/gerar_inventario.py:376–403`.

## 4. Opções

### A — Recomendada. BACKLOG como fonte das obras

- **Fonte.** O bloco OBRAS governa identidade, dono, estado, arquivamento e prova. A ordem viva conserva seu escritor atual. `app/docs/LEIS.md:142`, `.claude/skills/fila-e-dossie/SKILL.md:26–29`.
- **Derivação.** GRADE JSON mantém seus campos próprios e recebe o estado e o destino da obra pelo ID do BACKLOG, reaproveitando a resolução de referências do INVENTARIO-GERADOR. O `placar_grade.py` continua gerando Markdown e placar. `bin/gerar_inventario.py:376–403`, `bin/placar_grade.py:520–549`.
- **PENDENTES.** Acrescentar o ID da obra dona à declaração existente. O rito de baixa continua baixando o sítio pela impressão. `gerar_backlog.py` publica o saldo técnico junto à referência da dona. O fechamento da obra exige seu próprio critério de conclusão. `app/core/juizes.py:382–383`, `app/core/registro_baixa.py:84–104`, `bin/gerar_backlog.py:63–100`.
- **O que se apaga.** A manutenção manual duplicada do estado na GRADE, a tabela antiga dos 278 quando regenerada e as entradas efetivamente baixadas pelo rito. As obras arquivadas conservam ID, destino e prova, conforme x_2. `bin/gerar_backlog.py:63–140`, `app/docs/LEIS.md:141`.
- **O que se quebra se mal migrado.** A perda da cauda elimina 166 linhas, incluindo duas obras da raia vigente. IDs duplicados podem fazer o escritor escolher a obra errada. Estados incompatíveis podem alterar a decisão do Stop. `app/docs/BACKLOG.md:9,3297–3462`, `bin/backlog_estado.py:35–59`, `bin/hook_stop_fila1.py:157–188`.

**Custo estimado de 10 a 12 arquivos existentes**, abrangendo:

- BACKLOG, GRADE JSON e MD.
- `bin/gerar_backlog.py`, `bin/gerar_inventario.py`, `bin/relato.sh`.
- `app/core/juizes.py`, `app/core/registro_baixa.py`.
- Dois selos existentes para a preservação das obras e a baixa.
- Eventualmente `bin/placar_grade.py` e `bin/gerar_backlog_topo.py`, se o formato dos estados exigir adaptação.

Estimativa fundada nos escritores e consumidores de `bin/gerar_backlog.py:102–140`, `bin/gerar_inventario.py:376–403`, `bin/relato.sh:169–261` e `app/core/registro_baixa.py:44–104`. O diff e o custo definitivo estão [nao verificado].

### B — GRADE JSON como fonte integral das obras

- **Fonte.** GRADE JSON recebe todas as obras do BACKLOG, seu estado, mandato, histórico e destino, usando o ID literal. `bin/placar_grade.py:31–51`.
- **Derivação.** BACKLOG passa a apresentar essas obras e continua publicando os sítios de PENDENTES. PENDENTES aponta para o ID da GRADE. `bin/gerar_backlog.py:63–140`, `app/core/juizes.py:382–383`.
- **O que se apaga.** A escrita direta nas células de estado do BACKLOG, substituída pela atualização da fonte JSON. `bin/backlog_estado.py:25–70`.
- **O que se quebra se mal migrado.** A fila, o Stop, o handoff, o disjuntor e o retorno das interrompidas dependem do formato e da ordem do BACKLOG. Há ainda a L-119, que manda registrar a interrupção no BACKLOG. `bin/hook_stop_fila1.py:242–310`, `bin/rc_sem_colher.py:679–725`, `app/docs/LEIS.md:142`.
- **Custo estimado de 12 a 16 arquivos**, somando ao perímetro da opção A a adaptação de `backlog_estado.py`, `hook_stop_fila1.py`, `rc_sem_colher.py` e consumidores da ordem viva conforme a compatibilidade da projeção. Diff definitivo [nao verificado].

A opção A exige menor alteração do caminho que já governa a execução da fila. `.claude/skills/fila-e-dossie/SKILL.md:26–36`.

## 5. CONTRATO — opção A

1. **Quem chama** — A sessão, no marco de alteração de obra ou baixa, pelos geradores existentes. RELATO publica a emissão conferida. `bin/gerar_backlog.py:140–148`, `bin/relato.sh:169–209`.
2. **Quem espera** — A publicação dos documentos administrativos espera a conciliação. A fila de produto segue seu rito vigente. `app/docs/LEIS.md:133`, `bin/relato.sh:169–209`.
3. **Falha ou limite** — ID ambíguo, dona ausente, perda de linha ou divergência entre fonte e projeção retêm a publicação afetada. Preservar a emissão anterior. `bin/gerar_backlog.py:125–140`, `bin/gerar_inventario.py:531–563`.
4. **Medida** — Zero obras perdidas, zero vínculos órfãos no universo conciliado, saldo de sítios idêntico ao PENDENTES e zero estados publicados divergentes da fonte. `bin/placar_grade.py:542–549`, `bin/gerar_backlog.py:63–100`.
5. **Quem desliga** — A sessão, por determinação de Ronald, retém a geração pelo caminho existente e restaura a última emissão conferida. `bin/hasner-relato.service:7–15`, `bin/gerar_inventario.py:650–697`.

## 6. Leis e cortes limitadores

| Regra | Consequência |
|---|---|
| LEI-AKITA 1, 2, 7 e 8 | Cura na origem, leitores consultam a autoridade, escritor único e medida na fonte. `CLAUDE.md:11–29`. |
| L-105 e L-106 | Alteração de instrumento em pouso próprio. Documentação no commit do marco. `app/docs/LEIS.md:133–134`. |
| L-111 | Sítio órfão de produção sai com lápide, testes associados e baixa correspondente. `app/docs/LEIS.md:139`. |
| L-117 e L-118 | Moratória de lei até 20/20. Baixa por condição escrita exige universo real, número literal, contador no mesmo commit e reversão no RELATO. `app/docs/LEIS.md:140–141`, `app/docs/CORTES.md:448`. |
| L-119 | Preservar o registro das interrompidas e sua volta à ordem viva. `app/docs/LEIS.md:142`. |
| L-120 | Confiabilidade cotidiana do admin continua critério de faturamento. Limpar registros, isoladamente, não satisfaz esse critério. `app/docs/LEIS.md:143`. |
| L-123 | Padrões aplicáveis são escritor único e projeção reconstruível. `app/docs/LEIS.md:146`, `app/docs/CORTES.md:498`. |
| CONCILIA-FECHA-1112-1700 | Pousadas, absorvidas e renomeadas saem da grade ativa com destino. Mortas envolvendo dinheiro ou segurança exigem comprovação adicional. `app/docs/PROMPTS.md:3768`. |
| Moratória de instrumento | FIM-DAS-FERRAMENTAS mantém INVENTARIO-GERADOR como exceção nomeada. Instrumento novo somente por bug provado travando a fila. `app/docs/PROMPTS.md:3502`. |
| ENTRADA-DE-OBRA e LACO-MEDE-IMPACTO | Medir impacto real. Menos de dez colaboradores e nenhuma exportada errada levam a lista ao DP ou aviso. `CLAUDE.md:233–239`, `app/docs/CORTES.md:717`. |

As 111 pendências inconclusivas do aval x_2 continuam sujeitas à leitura prevista no pedaço 3. A fonte única é uma mudança de registro e publicação, independente da prova de cura desses sítios. `app/docs/LEIS.md:141,559`, anexo x_2.

## 7. Decisão de Ronald

**Aprova o BACKLOG como fonte única do estado das obras, com GRADE derivada pelo ID e PENDENTES apontando para a obra dona, conforme a opção A?**

A proposta está entregue em leitura somente. Nenhum arquivo criado, editado ou apagado. Hash Git e situação efetiva em produção [nao verificado].

## 19/12 02:54 · sessao adc088037d66 · - · - · origem=Ronald (tmux)

**GRADE/INVENTARIO-GERADOR — achado.**

- JSON contém 1.164 registros, todos com ID distinto, sendo 469 obras, 554 complementos e 141 obsoletas. Cabeçalho derivado registra 446 obras faltantes. `app/docs/GRADE-MESTRA.json:3–1166`, `app/docs/GRADE-MESTRA.md:23`.
- BACKLOG declara conciliação de 469 para 236 obras em 11/12. Na cópia, permanecem 469. Há 188 IDs marcados MORTA e outros 83 IDs marcados SAIU DA GRADE ainda classificados como obra no JSON. `app/docs/BACKLOG.md:817,913,2062,2366,2579`.
- Correspondência literal entre IDs encontra 1.152 dos 1.164 registros. Os 12 restantes têm identificadores sujeitos à raspagem. Identidade semântica [nao verificado]. Existem três correspondências ambíguas. `app/docs/GRADE-MESTRA.json:3–1166`, `app/docs/BACKLOG.md:722–2968`.
- Das 1.164 linhas, 1.155 têm referência BACKLOG por número. Nenhuma referência numérica coincide com a primeira célula literal do ID atual. Exemplo, `app/docs/GRADE-MESTRA.json:3` aponta para `app/docs/BACKLOG.md:751`, enquanto o ID está em `app/docs/BACKLOG.md:817`.
- A cauda contém 166 linhas, 161 IDs distintos, todos ausentes da GRADE por comparação literal. PAR-PELO-TURNO ocupa seis linhas da cauda e uma no bloco principal. `app/docs/BACKLOG.md:2165,3297–3462,3340–3345`.

**Escritores e leitores**

- Sessão mantém JSON no marco. `app/docs/GRADE-MESTRA.md:6`.
- `placar_grade.py` lê JSON, valida tipos e IDs, gera MD e PLACAR, sela a tomada e confere igualdade byte a byte. `bin/placar_grade.py:31–51,104–134,243–313,520–549,722–767`.
- RELATO copia a fonte, gera o placar, raspa e publica. `bin/relato.sh:93–143,246,260–261`.
- INVENTARIO-GERADOR consome a mesma emissão, lê também BACKLOG, RELATO, testes e FILA, gera seis saídas e manifesto. `bin/gerar_inventario.py:3–40,71–79,376–401,433–491,698–732`.
- Publicação do inventário pelo RELATO. `bin/relato.sh:169–209`.
- Timer de cinco minutos, serviço executa RELATO. `bin/hasner-relato.timer:5–7`, `bin/hasner-relato.service:12–15`.
- Selos existentes: `bin/tests/test_placar_grade.sh:6–21`, `bin/tests/test_inventario_gerador.sh:6–9`, `bin/tests/test_grade_publicada.py:454,646,853,923,932,1172`.
- Hook, tela de produto ou cron Django consumidor direto da GRADE [nao verificado].

A fonte de gestão indicada é o BACKLOG por ID, incorporando os campos exclusivos da GRADE sob a obra correspondente. O INVENTARIO-GERADOR já recupera ID único quando a linha citada muda, em `bin/gerar_inventario.py:376–401`. A derivação tem de preservar os campos de rito, balde, obra-mãe, resolução, portão e BO de `bin/placar_grade.py:31–51`, além da cauda integral do BACKLOG. Nenhum arquivo alterado.

## 19/12 02:54 · sessao 59a581492536 · - · - · origem=Ronald (tmux)

**Achado bloqueador:** `gerar_backlog.py` apagaria 166 linhas existentes depois da tabela de sítios. Dessas, 162 têm formato aceito pelo hook, abrangendo 157 IDs distintos, 156 exclusivos daquela região. Duas das 15 obras da raia vigente só aparecem fora do bloco: RECALCULO-APAGA-APROVACAO e PUBLICADOR-NUMA-PASSADA. `app/docs/BACKLOG.md:9,2968,3297–3462,3346,3355`; `bin/gerar_backlog.py:119–140`; `bin/hook_stop_fila1.py:128–141,288–310`.

A recomendação é conservar BACKLOG como autoridade de identidade, dono e andamento de obra, com PENDENTES apontando para a dona pelo ID inteiro e GRADE derivando situação e referência de obra. A identidade técnica do sítio continua `família + arquivo + impressão`; o ordinal da tabela é descartável. `app/docs/BACKLOG.md:722,736,1360`; `bin/gerar_backlog.py:76–92`; `app/core/registro_baixa.py:17`.

Antes de regenerar, reunir e preservar as linhas externas e resolver IDs duplicados. A alteração de fonte exigiria aproximadamente oito arquivos existentes, conforme o desenho enviado ao agente principal. O custo final depende da escolha entre projeção e referência.

Censo completo de escritores, leitores e selos transmitido ao agente principal. Nenhum arquivo alterado.

## 19/12 02:54 · sessao 1d349e472eea · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 1 | proximo: instruir baixa pela L-118 | onde: app/core/juizes.py:1182

## 1. Contagem atual

| Família | Pendentes | Fonte |
|---|---:|---|
| Célula/precedência | 0 | app/core/juizes.py:387 |
| Turno/marcos | 0 | app/core/juizes.py:417 |
| Ausência/férias | 0 | app/core/juizes.py:460 |
| Chamado | 0 | app/core/juizes.py:491 |
| Feriado/prazo | 11 | app/core/juizes.py:494–515 |
| Fechamento | 0 | app/core/juizes.py:517 |
| Tela | 108 | app/core/juizes.py:770–1062 |
| Portas | 123 | app/core/juizes.py:1073–1197 |
| Batida | 0 | app/core/juizes.py:1301 |
| Escala | 0 | app/core/juizes.py:1383 |
| **Total** | **242** | app/core/juizes.py:1513–1517 |

A distribuição do laudo fornecido fecha aritmeticamente sobre o registro atual.

| Família | Válidos | Superados ou cobertos | Sem conclusão |
|---|---:|---:|---:|
| Tela | 84 | 22 | 2 |
| Portas | 12 | 2 | 109 |
| Feriado/prazo | 9 | 2 | 0 |
| **Total** | **105** | **26** | **111** |

Fonte da distribuição: laudo x_1 fornecido. Contagem do registro conferida em `app/core/juizes.py:494,770,1073`.

**Minha metade compreende 62 portas**, ordinais atuais 62–123, adotando 61 entradas para a primeira metade. Dessas, 56 estavam sem conclusão e seis pertenciam à amostra anterior. `app/core/juizes.py:1135–1196`.

## 2. Segunda metade das portas

A pergunta comum, indicada por **Q** na tabela, é «a porta de escrita tem uso humano e smoke de clique?». Seu juiz declarado é `core/portas_da_tela.py::censo`. `app/core/juizes.py:1065–1073`.

Os ordinais são os **atuais**, posteriores à retirada da antiga PORT-69. Asterisco identifica a amostra anteriormente examinada pelo laudo.

Em todas as linhas VALIDO, a conclusão refere-se à existência da porta e à falta de cobertura específica demonstrada na leitura. Uso humano atual, execução dos smokes e resultado em produção [nao verificado].

| familia | pergunta | arquivo:linha lido | conclusao | prova |
|---|---|---|---|---|
| portas 62 | Q — confirmar_ciencia | app/holerite/views.py:1508 | VALIDO | Grava ciência na linha 1528. Formulário em app/templates/holerite/meus.html:30–32. |
| portas 63 | Q — ver_holerite_erro | app/holerite/views.py:1361 | VALIDO | Recebe beacon e grava auditoria, linhas 1361–1385. Disparo automático em app/templates/holerite/ver.html:86–108. |
| portas 64 | Q — drawer_celula | app/holerite/views.py:414 | VALIDO | Consome POST `modo` para renderizar, linhas 432–545. Permanece no critério sintático do censo, app/core/portas_da_tela.py:55–62. |
| portas 65 | Q — validar_e_enviar | app/holerite/views.py:604 | VALIDO | Escrita nas linhas 604–616. Botão em app/templates/holerite/_celula_lista.html:29. |
| portas 66 | Q — reenviar_filtro | app/holerite/views.py:733 | VALIDO | Reenvio nas linhas 733–746. Botão em app/templates/holerite/_celula_lista.html:37. |
| portas 67 | Q — upload_lote_v2 | app/holerite/views.py:1673 | VALIDO | Importação nas linhas 1714–1734. Formulário em app/templates/holerite/_drawer_modo_lote.html:13–15. |
| portas 68 | Q — avisar_lote | app/holerite/views.py:1743 | VALIDO | Envio nas linhas 1743–1753. POST em app/templates/holerite/historico_lotes.html:57. |
| portas 69 | Q — upload_holerite | app/holerite/views.py:1144 | VALIDO | Upload nas linhas 1144–1178. Formulário em app/templates/holerite/_drawer_modo_avulso.html:11. |
| portas 70* | Q — aprovar_colaborador | app/ponto/views.py:1484 | VALIDO | Aprovação na linha 1538. Formulário em app/templates/ponto/partials/painel_fechamento.html:86. |
| portas 71 | Q — aprovar_fechamento | app/ponto/views.py:1280 | VALIDO | Aprovação nas linhas 1385–1390. Formulário em app/templates/ponto/fechamento.html:224. |
| portas 72 | Q — reabrir_colaborador | app/ponto/views.py:1457 | VALIDO | Reabertura nas linhas 1457–1475. Botão em app/templates/ponto/_fech_linha.html:59. |
| portas 73 | Q — reabrir_periodo | app/ponto/views.py:1543 | VALIDO | Reabertura nas linhas 1543–1566. Formulário em app/templates/ponto/fechamento.html:238. |
| portas 74 | Q — reavaliar_vazios | app/ponto/views.py:1406 | VALIDO | Reavaliação na linha 1446. Formulário em app/templates/ponto/fechamento.html:91. |
| portas 75* | Q — recalcular_fechamento | app/ponto/views.py:1249 | VALIDO | POST nas linhas 1249–1251. Formulário em app/templates/ponto/fechamento.html:102,204. |
| portas 76 | Q — espelho_pdf_avulso | app/relatorios/views.py:1105 | VALIDO | Processa pedido nas linhas 1105–1155. Formulário em app/templates/relatorios/espelho_pdf_avulso.html:18. |
| portas 77 | Q — anexar_espelho_chamado | app/relatorios/views.py:1026 | VALIDO | Anexação nas linhas 1026–1060. Formulário em app/templates/chamados/detalhe_local.html:347. |
| portas 78* | Q — login_view | app/core/views.py:42 | VALIDO | POST na linha 53. Smoke genérico usa `force_login`, app/core/tests/test_smoke_chromium.py:152. |
| portas 79 | Q — admitir_colaborador | app/colaboradores/views.py:1210 | VALIDO | Admissão nas linhas 1210–1252. Formulário em app/templates/colaboradores/admitir.html:21. |
| portas 80 | Q — editar_colaborador | app/colaboradores/views.py:1352 | VALIDO | Edição nas linhas 1352–1412. Formulário em app/templates/colaboradores/editar.html:25. |
| portas 81 | Q — resetar_senha | app/colaboradores/views.py:1620 | VALIDO | Redefinição nas linhas 1620–1632. Formulário em app/templates/colaboradores/editar.html:231. |
| portas 82 | Q — form_posto | app/colaboradores/views.py:781 | VALIDO | Criação/edição nas linhas 781–835. Rotas em app/colaboradores/urls.py:38–39. |
| portas 83 | Q — colab_regularizar | app/colaboradores/views.py:3115 | VALIDO | Cria regularização na linha 3150. Formulário em app/templates/colaboradores/partials/_form_regularizar.html:2,25. |
| portas 84 | Q — desligar_colaborador | app/colaboradores/views.py:1566 | VALIDO | Desliga na linha 1573. Rota em app/colaboradores/urls.py:52. |
| portas 85 | Q — reativar_colaborador | app/colaboradores/views.py:1545 | VALIDO | Reativa na linha 1556. Rota em app/colaboradores/urls.py:53. |
| portas 86 | Q — trocar_senha | app/core/views.py:272 | VALIDO | Troca senha na linha 292. Rota em app/core/urls.py:25. |
| portas 87 | Q — conta_bancaria | app/colaboradores/views.py:1747 | VALIDO | Salva conta na linha 1774. Rota em app/colaboradores/urls.py:65. |
| portas 88 | Q — definir_senha_manual | app/colaboradores/views.py:1702 | VALIDO | Define senha temporária na linha 1722. Rota em app/colaboradores/urls.py:62. |
| portas 89 | Q — disparar_onboarding | app/colaboradores/views.py:1660 | VALIDO | Grava onboarding pendente na linha 1669. Rota em app/colaboradores/urls.py:60. |
| portas 90 | Q — linhas_transporte | app/colaboradores/views.py:2268 | VALIDO | Cria linha na linha 2281. Rota em app/colaboradores/urls.py:78. |
| portas 91 | Q — alterar_perfil | app/colaboradores/views.py:1603 | VALIDO | Altera perfil na linha 1613. Rota em app/colaboradores/urls.py:57. |
| portas 92 | Q — resetar_onboarding | app/colaboradores/views.py:1637 | VALIDO | Redefine onboarding na linha 1649. Rota em app/colaboradores/urls.py:59. |
| portas 93 | Q — toggle_acesso | app/colaboradores/views.py:1729 | VALIDO | Alterna acesso na linha 1737. Rota em app/colaboradores/urls.py:63. |
| portas 94 | Q — transferir_posto | app/colaboradores/views.py:1490 | VALIDO | Salva posto na linha 1516. Rota em app/colaboradores/urls.py:51. |
| portas 95 | Q — cancelar_beneficio | app/colaboradores/views.py:2021 | VALIDO | Cancela na linha 2028. Rota em app/colaboradores/urls.py:71. Chamador de tela [nao verificado]. |
| portas 96 | Q — lancar_beneficio_lote | app/colaboradores/views.py:1964 | VALIDO | Cria benefícios na linha 1993. Rota em app/colaboradores/urls.py:70. |
| portas 97 | Q — lancar_beneficio | app/colaboradores/views.py:1913 | VALIDO | Cria benefício na linha 1940. Rota em app/colaboradores/urls.py:69. |
| portas 98 | Q — avaliar_solicitacao_beneficio | app/colaboradores/views.py:2205 | VALIDO | Conclui solicitação na linha 2246. Rota em app/colaboradores/urls.py:76. |
| portas 99 | Q — solicitar_beneficio | app/colaboradores/views.py:2119 | VALIDO | Registra solicitação na linha 2148. Rota em app/colaboradores/urls.py:74. |
| portas 100 | Q — configuracao_va | app/colaboradores/views.py:2309 | VALIDO | Salva configuração na linha 2325. Rota em app/colaboradores/urls.py:80. |
| portas 101 | Q — disparar_onboarding_massa | app/colaboradores/views.py:1680 | VALIDO | Grava onboarding na linha 1691. Rota em app/colaboradores/urls.py:61. Chamador de tela [nao verificado]. |
| portas 102* | Q — form_empresa | app/colaboradores/views.py:540 | VALIDO | Cria/atualiza empresa nas linhas 576,587. Rotas em app/colaboradores/urls.py:28–29. |
| portas 103 | Q — passe_livre | app/colaboradores/views.py:153 | VALIDO | Grava isenção na linha 184. Formulário em app/templates/colaboradores/passe_livre.html:13,26. |
| portas 104 | Q — posto_add_colab | app/colaboradores/views.py:693 | VALIDO | Vincula posto na linha 710. Rota em app/colaboradores/urls.py:43. |
| portas 105 | Q — posto_remove_colab | app/colaboradores/views.py:723 | VALIDO | Remove posto na linha 737. Rota em app/colaboradores/urls.py:44. |
| portas 106 | Q — toggle_posto | app/colaboradores/views.py:943 | VALIDO | Altera estado ativo na linha 960. Formulário em app/templates/colaboradores/partials/painel_posto.html:67. |
| portas 107 | Q — form_praca | app/colaboradores/views.py:613 | VALIDO | Cria/edita praça nas linhas 635–638. Rotas em app/colaboradores/urls.py:33–34. |
| portas 108 | Q — importar_feriados_nacionais | app/core/views_config.py:156 | VALIDO | Importa na linha 167. O smoke de formulário exclui outras portas em app/core/tests/test_smoke_clique_feriado_form.py:157–169. |
| **portas 109** | **Q — parametros_sistema** | **app/core/views_config.py:483** | **SUPERADO** | POST recusado nas linhas 489–495. Formulário exclusivamente GET em app/templates/core/config/parametros.html:8,23. A porta de escrita morreu pela O124. |
| portas 110* | Q — form_sindicato | app/core/views_config.py:261 | VALIDO | Cobertura parcial. Edição tem clique em app/core/tests/test_smoke_clique_sindicato_p5h.py:139–169. Cadastro novo usa `client.post` nas linhas 173–181. Duas rotas em app/core/urls.py:47–48. |
| portas 111 | Q — marcar_alerta_lido | app/inteligencia/views.py:419 | VALIDO | Atualiza alerta na linha 424. Botão em app/templates/inteligencia/index.html:334. |
| portas 112 | Q — marcar_todos_lidos | app/inteligencia/views.py:432 | VALIDO | Atualiza todos na linha 437. Botão em app/templates/inteligencia/index.html:343. |
| portas 113 | Q — onboarding_aceitar_termos | app/core/views.py:1088 | VALIDO | Grava aceite na linha 1096. Disparo em app/templates/core/onboarding.html:312. |
| portas 114 | Q — concluir_onboarding | app/core/views.py:468 | VALIDO | Grava conclusão na linha 484. Disparo em app/templates/core/onboarding.html:318. |
| portas 115 | Q — onboarding_confirmar_contato | app/core/views.py:1105 | VALIDO | Salva contato na linha 1126. Disparo em app/templates/core/onboarding.html:288. |
| portas 116 | Q — onboarding_permissoes | app/core/views.py:1059 | VALIDO | Salva permissões na linha 1080. Disparos em app/templates/core/onboarding.html:227,251,269. |
| portas 117 | Q — onboarding_salvar_selfie | app/core/views.py:1028 | VALIDO | Salva selfie nas linhas 1049–1051. Disparo em app/templates/core/onboarding.html:220. |
| portas 118 | Q — bater_ponto | app/ponto/views.py:261 | VALIDO | Registra batida na linha 368. Teste de navegador intercepta API distinta em app/ponto/tests/test_camera_alternativa_previa.py:59–64,112–127. |
| portas 119 | Q — criar_cobertura | app/ponto/views.py:3300 | VALIDO | Designa cobertura na linha 3311. Botão em app/templates/core/painel_operacional.html:410. |
| portas 120 | Q — salvar_foto_batida | app/ponto/views.py:3157 | VALIDO | Anexa foto na linha 3165. Rota em app/ponto/urls.py:14. Chamador atual de tela [nao verificado]. |
| portas 121 | Q — batidas_offline_pendentes | app/ponto/views.py:444 | VALIDO | Aprova/apaga batida nas linhas 482–490. Formulário em app/templates/ponto/batidas_offline_pendentes.html:105–115. |
| portas 122 | Q — notificacao_negada | app/ponto/views.py:2026 | VALIDO | Grava negativa na linha 2050. Disparo em app/static/pwa.js:262. |
| portas 123* | Q — regularizar_retorno | app/ponto/views.py:3416 | VALIDO | Regulariza turno na linha 3478. Formulário em app/templates/ponto/regularizar_retorno.html:23,54. |

### Ressalvas ao censo

- **63 e 64** continuam válidas pelo critério formal de reconhecimento de POST. Uma é beacon automático e a outra renderiza conteúdo. A adequação dessas duas ao universo de portas de escrita oferecidas ao humano merece decisão. `app/holerite/views.py:1361–1385,414–545`, `app/core/portas_da_tela.py:55–62`.
- **110** possui cobertura de edição demonstrada. Reclassifico a impressão inteira como VALIDO porque ela também registra `novo_sindicato`, cujo teste usa POST direto. `app/core/juizes.py:1183`, `app/core/tests/test_smoke_clique_sindicato_p5h.py:139–181`.
- O censo reconhece smoke por nome ou prefixo textual da rota. A correspondência pode inflar a cobertura de cliques. `app/core/portas_da_tela.py:101–106,151`.

## 3. Baixa dos superados pela L-118 e O141

**Nenhuma das 27 candidatas examinadas tem baixa sem pergunta integralmente demonstrada.**

A L-118 exige condição escrita em corte do Ronald e quatro provas cumulativas:

1. Medição na frota inteira pela função real, com universo não vazio.
2. Resultado correspondente à condição literal.
3. Contador no código no mesmo commit, com valor esperado e caso que morde. [nao verificado]
4. Linha no RELATO com números e frase de reversão do pendente.

Fundamento em `app/docs/LEIS.md:141`, `app/docs/PROMPTS.md:1194`, `app/docs/CORTES.md:448`.

Na tabela seguinte mantenho os IDs **originais do laudo** para facilitar a conciliação. Para todas as linhas, a medição atual da frota e o cumprimento do valor literal estão [nao verificado]. Os números históricos encontrados nos documentos são expressamente identificados como históricos.

| Item | Condição escrita em corte | Função real e universo da medida | Contador no mesmo commit | RELATO com números e reversão | [nao verificado]
|---|---|---|---|---|
| TELA-01 | Proposta de baixa em app/docs/RELATO-ARQUIVO.md:16338. Resposta específica [nao verificado]. | `turno_aberto_de`, app/colaboradores/painel_cell.py:68–70. | Casos do LED em app/colaboradores/tests/test_led_pelo_juiz.py:69,96. Contador específico [nao verificado]. | Registro histórico da proposta, app/docs/RELATO-ARQUIVO.md:16338. Reversão [nao verificado]. |
| TELA-05 | BALAO-DO-ADMIN, corte 16/09 registrado em app/docs/TICKETS.md:1194. | Fila, app/core/context_processors.py:131–155. | Selo funcional em app/chamados/tests/test_balao_do_admin.py:80,94. Contador específico [nao verificado]. | Medição histórica 836/738 em app/docs/TICKETS.md:1194. Linha de baixa com reversão [nao verificado]. |
| TELA-16 | Condição geral O31, app/docs/BACKLOG.md:1489. Corte específico [nao verificado]. | Janela e partição, app/chamados/services/fila_por_causa.py:349–379. | [nao verificado] | [nao verificado] |
| TELA-23 | Proposta de retirar a casca PDF, app/docs/RELATO-ARQUIVO.md:16340. Resposta [nao verificado]. | Ranking recebido, app/relatorios/views.py:1740–1749. | [nao verificado] | Proposta histórica na linha 16340. Reversão [nao verificado]. |
| TELA-36 | FECH-ENCERRADA, app/docs/TICKETS.md:1082. Proposta de retirar a linha órfã, app/docs/RELATO-ARQUIVO.md:16341. | `janela_anterior`, app/inteligencia/calculadores.py:181–210. | Selo de competência, app/holerite/test_fech_encerrada_pelo_juiz.py:41–56. Contador específico [nao verificado]. | app/docs/RELATO-ARQUIVO.md:16341. Reversão [nao verificado]. |
| TELA-37 | Corte específico de baixa [nao verificado]. | Janela e juiz, app/ponto/views.py:1017–1027. | [nao verificado] | [nao verificado] |
| TELA-52 | Corte específico de baixa [nao verificado]. | Resultado do espelho, app/api/views.py:1411–1415. Confronto integral com `realizado_do_dia` [nao verificado]. | [nao verificado] | [nao verificado] |
| TELA-53 | E4-CALENDARIO, app/docs/PROMPTS.md:1775. | `status_dos_dias_lavrados`, app/core/juizes.py:885–889. | Catraca AST em app/core/tests/test_medida_leitor_do_dia.py:39–55. Contador específico na frota [nao verificado]. | app/docs/RELATO-ARQUIVO.md:48021 registra catraca 5→3 e medidas históricas da obra. Reversão do pendente [nao verificado]. |
| TELA-55 | Corte específico [nao verificado]. O próprio registro declara que a tela segue classe C, app/core/juizes.py:898–901. | `contexto_calendario`, app/colaboradores/services/drawer.py:116–127. | [nao verificado] | [nao verificado] |
| TELA-59 | NOITE-0411, app/docs/PROMPTS.md:1839. | `status_dos_dias_lavrados`, app/core/juizes.py:907–911. | Catraca AST, app/core/tests/test_medida_leitor_do_dia.py:39–55. | Catraca histórica 2→1, app/docs/RELATO-ARQUIVO.md:47971. Reversão do pendente [nao verificado]. |
| TELA-63 | ESPELHO-TELA-LE-A-FOLHA, app/docs/TICKETS.md:1254. | Resumo e totais da folha, app/relatorios/pdf_espelho.py:240–248,292. | Selo funcional citado em app/docs/TICKETS.md:1254. Contador específico [nao verificado]. | Medição histórica de 40 colaboradores em app/docs/TICKETS.md:1254. Linha de baixa com reversão [nao verificado]. |
| TELA-82 | Corte específico [nao verificado]. | Janela por empresa, app/inteligencia/views.py:113–124. | [nao verificado] | [nao verificado] |
| TELA-85 | BALAO-DO-ADMIN, app/docs/TICKETS.md:1194. | Placar lavrado, app/core/management/commands/lavrar_badge_navbar.py:80–83. | Selo funcional em app/chamados/tests/test_balao_do_admin.py:94. Contador específico [nao verificado]. | app/docs/RELATO-ARQUIVO.md:17546. Reversão [nao verificado]. |
| TELA-87 | Condição específica de baixa [nao verificado]. | Grade e contagem comum, app/inteligencia/calculadores.py:126–153. | [nao verificado] | [nao verificado] |
| TELA-91 | A própria fila exige O141/L-118, app/docs/BACKLOG.md:1972. Condição específica [nao verificado]. | Lavra de fase, app/escala/services/fase_12x36.py:67–75. | [nao verificado] | Medida histórica da obra V-FASE em app/docs/RELATO-ARQUIVO.md:48365. Reversão do pendente [nao verificado]. |
| TELA-93 | Corte específico [nao verificado]. | Impressão em docstring, app/api/views_mensageria.py:2159–2176. Função julgadora correspondente [nao verificado]. | [nao verificado] | [nao verificado] |
| TELA-94 | Corte específico [nao verificado]. | Histórico e VIVOS, app/chamados/services/historico.py:143,180–182. | [nao verificado] | [nao verificado] |
| TELA-95 | Corte específico [nao verificado]. | Juiz de validação, app/chamados/juizes.py:2282–2300. | [nao verificado] | [nao verificado] |
| TELA-104 | Condição de retirada específica [nao verificado]. | Redirecionamento, app/escala/views.py:663–672. Universo de usos [nao verificado]. | [nao verificado] | Alvo aposentado registrado em app/docs/RELATO-ARQUIVO.md:16365. Reversão [nao verificado]. |
| TELA-105 | FECH-ENCERRADA, app/docs/TICKETS.md:1082. | `janela_anterior`, app/holerite/matriz.py:24–49. Universo multiempresa atual [nao verificado]. | Selo funcional em app/holerite/test_fech_encerrada_pelo_juiz.py:41–56. Contador específico [nao verificado]. | Linha de baixa com reversão [nao verificado]. |
| TELA-109 | Condição específica de baixa [nao verificado]. | `status_de_periodo`, app/relatorios/views.py:425–427. | [nao verificado] | [nao verificado] |
| TELA-114 | Corte A-AFASTADO-JUIZ registrado em app/docs/TICKETS.md:1076. | `afastamentos_no_dia`, app/relatorios/views.py:462–478. | Selo funcional em app/ponto/tests/test_afastado_hoje.py:190. Contador específico [nao verificado]. | Medida histórica 12→11 em app/docs/TICKETS.md:1076. Linha de baixa com reversão [nao verificado]. |
| FERI-04 | Corte 27/09 reproduzido em app/ponto/motor_calculo_v2.py:1017–1037. | `_feriado_dobra_no_dia`, app/ponto/motor_calculo_v2.py:3383–3400. | Selo AST com mutantes, app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:3

[truncado em 20000 de 24084 caracteres]

## 19/12 02:54 · sessao 71b896f3b6ca · AVISO-ABONO-EM-DIA-TRABALHADO · leitura · origem=Code

RESUMO: achado | proximo: medir por porta e escrever os REDs da fatia 2 | onde: app/ponto/views.py:3679

# DOSSIE — AVISO-ABONO-EM-DIA-TRABALHADO, fatia 2/2

O juiz da fatia 1 está presente na cópia. O primeiro achado é que **o lote do Resolver já consulta o juiz, mas descarta o aviso na resposta final**. As demais portas administrativas precisam consumir a mesma resposta. `app/ponto/services/veredito_celula.py:538`, `app/ponto/views.py:3657`, `app/ponto/views.py:3679`

O BACKLOG da cópia ainda apresenta o estado anterior ao pouso. Adoto o estado de 19/12 fornecido em x_3. `app/docs/BACKLOG.md:2901`, `x_3_backlog.txt:2906`

## 1. Já faz?

| Porta | Situação encontrada | Veredito |
|---|---|---|
| Resolver avulso | Consulta o juiz e devolve o aviso nas ações. `app/ponto/services/veredito_celula.py:535` | Sai da ampliação. |
| Haiku | Consulta o juiz e acrescenta o texto à resposta. `app/core/views_ia.py:1009` | Sai da ampliação. |
| Vigia | Consulta o juiz e publica ocorrências da semana anterior. `app/ponto/services/vigia_ausencia.py:50` | Já faz. Examinar janela e custo pela fila. |
| Resolver lote | Consulta uma vez por dia, descarta o texto dos sucessos na montagem do resumo. `app/ponto/views.py:3653`, `app/ponto/views.py:3679` | Entra somente a entrega do aviso. |
| Lançar ausência | Possui retorno de sucesso e avisos de INSS e atestados acumulados. `app/ponto/views.py:2637`, `app/ponto/views.py:2689` | Falta consumir o juiz. |
| Aprovação individual | Aprova também os irmãos do documento. `app/ponto/views.py:2863`, `app/ponto/views.py:2876` | Falta consumir o juiz. |
| Aprovação em lote | Decide por ID e retorna contadores e mensagem JSON. `app/ponto/views.py:2448`, `app/ponto/views.py:2484` | Falta consumir o juiz. |
| Edição de tipo/faixa | Grava o registro e retorna sucesso. `app/ponto/views.py:3053`, `app/ponto/views.py:3075` | Falta consumir o juiz. |
| Edição de período parcial | Usa a porta de decisão da ausência já aprovada. `app/ponto/views.py:2909`, `app/ponto/views.py:2920` | Falta consumir o juiz. |
| API de envio | Cria em estado aberto. O reenvio pode devolver registro existente. `app/api/views.py:1793`, `app/api/views.py:1826`, `app/ponto/services/ausencia.py:1072` | Aplicar o contrato do juiz ao estado devolvido. |
| Commands de correção | Alteram faixa ou rederivam registros existentes. `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171` | Falta consumir o juiz quando o ato produz uma ausência aprovada abonadora. |

## 2. Censo fechado da cópia

### 2.1 Escritores

O selo da criação tem allowlist vazia. O selo dos escritores da família concentra as operações no serviço de ausência. A criação, a edição e a decisão possuem funções distintas. `app/ponto/tests/test_contract_porta_ausencia.py:40`, `app/ponto/tests/test_contract_porta_ausencia.py:68`, `app/ponto/tests/test_chokepoint_ausencia_gate.py:52`

| Família | Porta e função de gravação |
|---|---|
| Nascimento pelo DP | `lancar_ausencia` → `criar_ausencia`. `app/ponto/views.py:2637` |
| Nascimento pelo Resolver | `veredito_celula` → `criar_ausencia`. `app/ponto/services/veredito_celula.py:505` |
| Nascimento pelo Haiku | `_aplicar_ausencia` → `lancar_ausencia_porta` → `criar_ausencia`. `app/core/views_ia.py:1000`, `app/ponto/services/checar_ausencia.py:46` |
| Nascimento pelo PWA | `submeter_ausencia` → `criar_ausencia`. `app/ponto/views.py:2772` |
| Nascimento pela API | `api_ausencias` → `criar_ausencia`. `app/api/views.py:1793` |
| Disputa | `_declarar_ausencia_de_pergunta` e `_materializar_ausencia_de_resposta` → `criar_ausencia`. Atestado nasce aberto. `app/chamados/services/materializacao.py:1107`, `app/chamados/services/materializacao.py:1146` |
| Aprovação individual e lote | `_a4_decidir` → `decidir` → `_decidir_no_ato` → `mudar_estado`. `app/ponto/views.py:86`, `app/ponto/views.py:2470`, `app/ponto/views.py:2876`, `app/ponto/services/ausencia.py:1223`, `app/ponto/services/ausencia.py:1291` |
| Edição de tipo e faixa | `editar_ausencia_registro` → `Ausencia.save`. `app/ponto/services/ausencia.py:755`, `app/ponto/services/ausencia.py:804` |
| Edição do período parcial | `decidir` → `_decidir_no_ato` → `Ausencia.save`. `app/ponto/services/ausencia.py:1291`, `app/ponto/services/ausencia.py:1294` |
| Reabertura | `_reabrir` → `mudar_estado`. Reutiliza a identidade do registro e volta a estado aberto. `app/ponto/services/ausencia.py:1512`, `app/ponto/services/ausencia.py:1535` |
| Anexação | `anexar_documento` → `mudar_estado`, de aguardando documento para aguardando decisão. `app/ponto/services/ausencia.py:1177`, `app/ponto/services/ausencia.py:1199` |
| Rejeição e cancelamento | Individual e lote → `_a4_decidir` → estado rejeitada. `app/ponto/views.py:2506`, `app/ponto/views.py:2543`, `app/ponto/views.py:2952`, `app/ponto/views.py:2992` |
| Cura de faixa | `curar_ausencia_sem_fim` → `rederivar_fim`. `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/services/ausencia.py:1957` |
| Correção H06 | `rederivar_minutos_h06_comp11`, inclusive reversão → `editar_ausencia_registro`. `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171` |
| Férias | `espelhar_ferias` cria as diárias derivadas do agendamento. `rejeitar_ausencias_de_ferias` trata o cancelamento. `app/ponto/services/ausencia.py:1552`, `app/ponto/services/ausencia.py:1602`, `app/ponto/services/ausencia.py:1709` |

**Portas adicionais ao pedido**

- Regularização web e APIs, abandono provisório e declaração de falta usam os escritores da família para registrar faltas. `app/ponto/services/regularizacao.py:116`, `app/api/views.py:2878`, `app/api/views_core.py:1164`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/declarar_dia.py:215`
- `rejulgar_status_por_tipo` e `escalonar_documentos_ausencia` alteram estados abertos. `app/ponto/management/commands/rejulgar_status_por_tipo.py:30`, `app/ponto/services/ausencia.py:815`, `app/ponto/services/ausencia.py:1403`
- O cadastro de tipos pode mudar o efeito vigente e tornar abonadora uma ausência existente. Sua porta é `gravar_tipo_ausencia`. Cabe lista pelo mesmo juiz quando necessário. `app/ponto/views_tipos_ausencia.py:94`, `app/ponto/services/ausencia.py:1974`
- O relatório de atestados em lote exporta documentos. O Django Admin de `Ausencia` é somente leitura. `app/ponto/services/atestados_lote.py:46`, `app/ponto/admin.py:37`
- Command genérico de lançamento de abono e escritores manuais externos à cópia [nao verificado].

### 2.2 Todos os leitores encontrados do aviso

| Leitor | Caminho |
|---|---|
| Resolver | `datas_de_abono_com_batidas` → `texto_aviso_abono_com_batidas` → ações → envelope web. `app/ponto/services/veredito_celula.py:538`, `app/ponto/views.py:3674` |
| Haiku | Mesmo juiz e formatador → JSON `resposta` → bolha do copiloto. `app/core/views_ia.py:1009`, `app/templates/core/_copiloto.html:187` |
| Vigia | `_contador_abonos_em_dias_trabalhados` → `contadores` → `revisao_semanal` → pauta DP. `app/ponto/services/vigia_ausencia.py:50`, `app/ponto/services/vigia_ausencia.py:234`, `app/ponto/services/vigia_ausencia.py:256` |
| Command semanal | Imprime chave e quantidade. É executado segunda-feira às 08:42. `app/ponto/management/commands/vigiar_familia_ausencia.py:24`, `app/config/crons.py:790` |
| API semanal DP | Consome `contadores`. `app/api/views_mensageria.py:1435` |
| API semanal geral | Consome `revisao_semanal`. `app/api/views_mensageria.py:2232` |
| Cliente mensageria DP | `revisao_semanal_dp`. `mensageria/nucleo/core_client.py:206` |
| Cliente mensageria geral | `revisao_semanal`. `mensageria/nucleo/core_client.py:287` |
| Ferramenta DP | `revisao_semanal_dp`. `mensageria/nucleo/ferramentas.py:1675` |
| Ferramenta geral | `revisao_da_pergunta`. `mensageria/nucleo/ferramentas.py:929` |
| Exibição compartilhada web/PWA | Django messages e `showToast`, nas duas cascas. `app/core/respostas.py:169`, `app/templates/core/_dialogo.html:26`, `app/templates/base.html:338`, `app/templates/base_app.html:92` |

O consumo pelo aplicativo nativo de um eventual campo de aviso da API de ausências permanece [nao verificado].

## 3. Quanto se usa

### Dado disponível

- **14 colaboradores, 14 dias, 21 lançamentos**, conforme a sonda do primeiro dossiê registrada no relato. `app/docs/RELATO.md:4252`
- O aval inicial relata 16 de 18 abonos de um mesmo administrador em dia com batida apurável, 21 dias e um colaborador com sete dias. `app/docs/PROMPTS.md:3418`
- A distribuição dos números entre competências 11 e 12, portas, autores, estados históricos e dinheiro exportado errado permanece [nao verificado].

Pela ENTRADA-DE-OBRA-1112-1620, **cada porta com menos de 10 colaboradores e sem dinheiro errado já exportado deve receber lista ao DP ou aviso simples na origem**. O total de 14 colaboradores da sonda não prova escala suficiente em cada porta. `CLAUDE.md:233-238`

### Como medir

Medir por competência da empresa, usando `janela_fechamento`, `ausencias_vigentes` e `datas_de_abono_com_batidas`. Para mês civil, fornecer explicitamente os limites de novembro e dezembro. Contar três unidades distintas: lançamentos, colaboradores únicos e pares colaborador/dia do turno. `app/ponto/janelas.py:66`, `app/ponto/turnos.py:3474`, `app/ponto/services/ausencia.py:251`

Há uma limitação de atribuição histórica.

| Porta | Evidência disponível no banco |
|---|---|
| Haiku | Ação `ia_lancou_ausencia`. `app/core/views_ia.py:1007` |
| Resolver | Trilha `veredito_celula` com ID da ausência nas ações. Avulso e lote compartilham a trilha. `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:532` |
| Edição DP | Ação `editar_ausencia`. `app/ponto/views.py:3067` |
| Aprovação | Transição genérica para aprovada. A ação específica `aprovar` identifica a aprovação individual com confirmação do desconto. `app/ponto/services/ausencia.py:1167`, `app/ponto/views.py:2882` |
| Commands | Auditoria pode identificar ator de sistema pelo prefixo `sistema:`. `app/core/observ.py:22` |
| PWA/API | Autoria pelo próprio colaborador e logs de upload. A atribuição inequívoca de cada ausência à porta está [nao verificado]. `app/ponto/views.py:2740`, `app/api/views.py:1754` |
| Lançar ausência | Trilha genérica do produtor, sem campo de rota. `app/ponto/services/ausencia.py:720`, `app/core/models.py:285` |

**Sonda proposta, apenas para execução futura**, no shell do tenant com conexão leitora. Usa transação PostgreSQL somente leitura, conforme o padrão da casa. A saída contém exclusivamente contagens agregadas. `bin/sonda_leitura.sh:4`, `app/chamados/tests/cef_c3_sonda.py:22`

```python
from collections import defaultdict
from datetime import date
import re

from django.db import connection, transaction

from colaboradores.models import Empresa
from core.models import LogAuditoria
from folha.export import competencia_entregue, txt_vigente_x_gravado
from ponto.janelas import janela_fechamento
from ponto.services.ausencia import datas_de_abono_com_batidas
from ponto.turnos import ausencias_vigentes


def medir(civil=False):
    if connection.in_atomic_block:
        raise RuntimeError("A sonda exige transacao externa propria")

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        resolver = set()
        trilhas = LogAuditoria.objects.filter(
            modelo="CelulaDia",
            acao="veredito_celula",
            valor_depois__veredito="justificado",
        ).values_list("valor_depois__acoes", flat=True)

        for acoes in trilhas.iterator():
            for acao in acoes or []:
                marca = re.fullmatch(r"ausencia #(\d+) \S+", acao)
                if marca:
                    resolver.add(int(marca[1]))

        for mes in (11, 12):
            grupos = defaultdict(set)
            entregues = divergentes = 0

            for empresa in Empresa.objects.all().iterator():
                if civil:
                    inicio = date(2026, mes, 1)
                    fim = date(2026, mes, 30 if mes == 11 else 31)
                else:
                    inicio, fim = janela_fechamento(mes, 2026, empresa)

                ausencias = (
                    ausencias_vigentes(inicio, fim)
                    .filter(
                        status="aprovada",
                        colaborador__empresa_id=empresa.pk,
                    )
                    .select_related("colaborador")
                    .only(
                        "tipo", "data", "data_fim", "status",
                        "colaborador_id", "registrado_por_id",
                        "chamado_origem_id", "colaborador__usuario_id",
                    )
                )

                tocou = False
                for ausencia in ausencias.iterator():
                    dias = datas_de_abono_com_batidas(
                        ausencia, inicio=inicio, fim=fim
                    )
                    if not dias:
                        continue

                    tocou = True
                    grupos_da_linha = {"total"}

                    logs = LogAuditoria.objects.filter(
                        modelo="Ausencia", objeto_id=ausencia.pk
                    )
                    acoes = set(logs.values_list("acao", flat=True))

                    if "ia_lancou_ausencia" in acoes:
                        grupos_da_linha.add("Haiku")
                    if ausencia.pk in resolver:
                        grupos_da_linha.add("Resolver_avulso_ou_lote")
                    if ausencia.chamado_origem_id:
                        grupos_da_linha.add("vinculo_chamado")
                    if (
                        ausencia.registrado_por_id
                        and ausencia.registrado_por_id
                        == ausencia.colaborador.usuario_id
                    ):
                        grupos_da_linha.add("autoria_colab_PWA_API")
                    if "editar_ausencia" in acoes:
                        grupos_da_linha.add("edicao_DP")
                    if logs.filter(
                        acao="editar",
                        valor_depois__status="aprovada",
                    ).exists():
                        grupos_da_linha.add("aprovacao_individual_ou_lote")
                    if "aprovar" in acoes:
                        grupos_da_linha.add("aprovacao_individual_confirmada")
                    if logs.filter(ator__startswith="sistema:").exists():
                        grupos_da_linha.add("trilha_command")
                    if not (
                        "Haiku" in grupos_da_linha
                        or "Resolver_avulso_ou_lote" in grupos_da_linha
                    ):
                        grupos_da_linha.add("sem_marcador_Haiku_Resolver")

                    for grupo in grupos_da_linha:
                        grupos[grupo].update(
                            (ausencia.pk, ausencia.colaborador_id, dia)
                            for dia in dias
                        )

                if (
                    not civil and tocou
                    and competencia_entregue(empresa.pk, mes, 2026)
                ):
                    entregues += 1
                    divergentes += int(
                        txt_vigente_x_gravado(
                            empresa, mes, 2026
                        )["divergente"]
                    )

            grupos.setdefault("total", set())
            for grupo, linhas in sorted(grupos.items()):
                print(
                    mes, grupo,
                    "lancamentos", len({a for a, c, d in linhas}),
                    "colabs", len({c for a, c, d in linhas}),
                    "dias_colab", len({(c, d) for a, c, d in linhas}),
                )

            if not civil:
                print(
                    mes,
                    "empresas_com_ocorrencia_e_TXT", entregues,
                    "TXT_divergente_do_gravado", divergentes,
                )


medir()

# Para meses civis, executar medir(civil=True).
```

A consulta mede o estado presente das ausências e das marcas, com grupos de evidências sobrepostos. A quantidade de eventos históricos efetivos por porta permanece [nao verificado]. Para recuperar esse eixo, seria necessário correlacionar as trilhas dos atos com os registros e suas fotografias na época. `app/ponto/models.py:825`, `app/ponto/services/ausencia.py:720`, `app/core/models.py:307`

`competencia_entregue` identifica o TXT vigente, e `txt_vigente_x_gravado` identifica divergência frente ao gravado atual. A causalidade financeira de um abono específico permanece [nao verificado]. `app/folha/export.py:668`, `app/folha/export.py:743`, `app/folha/export.py:802`

Script apresentado sem execução em produção ou validação runtime nesta leitura.

## 4. Cabe na origem?

**Sim, quanto ao juiz.** A autoridade já mora em `datas_de_abono_com_batidas`, e o texto em `texto_aviso_abono_com_batidas`. `app/ponto/services/ausencia.py:251`, `app/ponto/services/ausencia.py:270`

A família tem vários atos de escrita dentro de um mesmo serviço.

- `criar_ausencia` para nascimento.
- `decidir` para aprovação e período parcial.
- `editar_ausencia_registro` para tipo e faixa.
- `rederivar_fim` para cura da faixa.

Todos devolvem a ausência resultante do ato. `app/ponto/services/ausencia.py:348`, `app/ponto/services/ausencia.py:755`, `app/ponto/services/ausencia.py:1223`, `app/ponto/services/ausencia.py:1957`

O desenho mínimo é consumir essa ausência pelo juiz existente, nos atos pertinentes, e entregar a resposta pelo canal de cada porta.

| Consumidor | Entrega proposta |
|---|---|
| DP web | Acrescentar o texto ao retorno de sucesso existente. `app/core/respostas.py:153` |
| Resolver lote | Aproveitar as datas que o serviço já julgou e agregar os sucessos. `app/ponto/views.py:3657` |
| Aprovação lote | Agregar as ocorrências em `msg`, preservando `ok` e os contadores. `app/ponto/views.py:2484` |
| API | Campo informativo opcional `aviso` quando o registro devolvido satisfizer o juiz. Preservar `status`, ID e idempotência. `app/api/views.py:1826`, `app/api/views.py:1830` |
| Commands | Imprimir o mesmo texto no stdout após ato efetivo já confirmado. `app/ponto/management/commands/curar_ausencia_sem_fim.py:58`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:277` |

A API de envio normalmente devolve ausência pendente, portanto o juiz produz lista vazia. Em reenvio de ausência já aprovada, pode devolver a informação correspondente ao mesmo registro. O DP recebe o aviso na aprovação. `app/ponto/services/ausencia.py:253`, `app/ponto/services/ausencia.py:1072`, `app/api/views.py:1826`

A entrega web em lote precisa de atenção específica. O JavaScript dispara o toast e recarrega a página após 900 ms. A edição individual já usa `history.state` para reapresentar o toast depois da recarga. Reusar esse comportamento local. `app/templates/ponto/ausencias.html:203`, `app/templates/ponto/ausencias.html:272`, `app/templates/ponto/ausencias.html:316`

## 5. Contrato da fatia 2

| Aspecto | Regra |
|---|---|
| Universo | Ausências aprovadas, efeito vigente `ABONA`, com exclusão das férias derivadas. `app/ponto/services/ausencia.py:251` |
| Unidade | Colaborador e data do turno. Ao menos uma batida apurável acende a data. `app/ponto/turnos.py:3416` |
| Batida pendente | Entra no universo apurável. `app/ponto/turnos.py:2992` |
| Retratação | Marca retratada fica fora. `app/ponto/turnos.py:3017` |
| Madrugada | A saída do turno iniciado no dia D pertence a D. `app/ponto/turnos.py:3436`, `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:35` |
| Faixa | Ler `dias_da_ausencia`. Fim nulo significa dia único para tipo fechado e faixa até o limite consultado para tipo aberto. `app/ponto/turnos.py:2922` |
| Parcial | O mesmo aviso responde à 

[truncado em 20000 de 33341 caracteres]

_4778 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
