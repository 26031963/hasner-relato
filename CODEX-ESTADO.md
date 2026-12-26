# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 01:06** · publicado em **26/12/2026 01:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 01:06 · sessao 57a80a4d0056 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir o candidato na sombra e decidir o alcance da cura | onde: app/ponto/turnos.py:1474

# DIA-DA-BATIDA-JUIZ-UNICO — Contrato da cura do juiz

## 1. Pessoas e limite de impacto

São **17 pessoas distintas nos 27 casos**, pela união dos identificadores de `x_2_item2.md` e `x_3_compara2.md`. A conferência independente em produção está [nao verificado].

| Pessoa | Dia da jornada em 2026 | Casos |
|---|---|---|
| col174 | 14/11 | 86 |
| col220 | 10/11, 19/12 | 96, 98 |
| col382 | 17 a 20/12 | 162–165 |
| col474 | 17 a 21/12 | 203–207 |
| col922 | 18 e 20/12 | 325, 326 |
| col087 | 25/10 | 359 |
| col202 | 26/11 | 384 |
| col217 | 29/09 | 385 |
| col263 | 02/12 | 394 |
| col297 | 24/10 | 397 |
| col502 | 01/10 | 418 |
| col532 | 26/09 | 421 |
| col788 | 12/10, 09/11 | 444, 446 |
| col849 | 13/12 | 455 |
| col868 | 16/11 | 461 |
| col924 | 08/10 | 476 |
| col988 | 25/10 | 502 |

Fonte da tabela: anexos fornecidos x_2, x_3 e x_5, por número de caso. [nao verificado] em banco.

Considerando as competências dos casos, inclusive as explicitadas em x_6:

| Competência | Pessoas distintas dos 27 |
|---|---:|
| 09/2026 | 0 |
| 10/2026 | 5 |
| 11/2026 | 7 |
| 12/2026 | 7 |
| 01/2027 | 1 |

Há **cinco pessoas com erro do juiz demonstrado batida a batida**. As demais ainda precisam da separação entre erro de geometria e erro de cálculo. [nao verificado] para a classe estrutural completa dos 13.

A contagem de 17, sozinha, não satisfaz a ENTRADA-DE-OBRA. É necessário medir os afetados pela causa, por competência, pela função real. Abaixo de dez pessoas, sem dinheiro errado exportado, cabe lista ao DP. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

### O que falta medir no dinheiro exportado

Quatro respostas por pessoa e competência:

- Gravado em `FechamentoMensal`. `app/ponto/models.py:403-435,479-480`.
- Recálculo com o juiz atual.
- Recálculo com o juiz candidato. Ambos pela porta real `app/ponto/services/fechamento.py:654-693`.
- Rubricas e valores do TXT efetivamente entregue. `app/folha/models.py:105-116`, `app/folha/export.py:310-320`.

O juiz da exportada é **`folha.export.competencia_entregue(empresa_id, mes, ano, registro=True)`**. Ele devolve a exportação vigente. `app/folha/export.py:670-710`, `app/core/juizes.py:345-353`.

Medir as cinco competências, de setembro a janeiro, para cada empresa de 1 a 4. O estado atual de exportação de cada uma e os valores efetivamente exportados estão [nao verificado].

---

## 2. Causa dos 14 casos

Os endereços principais do anexo continuam nos mesmos números de linha na cópia disponível. A identificação Git do HEAD em si está [nao verificado], pois a cópia não contém `.git`.

| Causa | Casos | Condição atual |
|---|---|---|
| C1 — ida da pausa próxima da borda | 86, 162, 163, 164, 165, 203, 204, 205, 206, 207, 326 | `_ds_pd > 90`, `app/ponto/turnos.py:1474` |
| C2 — volta da pausa próxima da borda | 325 | `_dn > 90`, `app/ponto/turnos.py:1480` |
| C3 — saída posterior absorvível pelo marco da pausa | 163, 164, especificamente a jornada de 19/12 | `not _absorvivel(_nx2)`, `app/ponto/turnos.py:1234-1239,1482` |
| C4 — volta gravada S, saída gravada E, ata abstida | 96, 98 | Retorno ao tipo gravado, `app/ponto/turnos.py:1389,1697` |

C1 e C3 aparecem nos mesmos números de caso porque alguns casos contêm duas jornadas. A competência de janeiro repete parte dos casos de dezembro. Fonte dos agrupamentos: x_4, P1 e P2. [nao verificado] em banco.

Depois de conhecida a causa da separação, a atribuição errada dos fragmentos decorre de três condições:

- Entrada do fragmento após o fim previsto. `app/ponto/turnos.py:308`.
- Véspera já ocupada por outro fragmento. `app/ponto/turnos.py:1283-1286`.
- Véspera de folga sem marcos no DNA. `app/ponto/turnos.py:1287-1289`.

**A cura deve acontecer antes dessas três condições**, reunindo as marcas que pertencem à mesma jornada. O gabarito do dia é L-085, `app/docs/LEIS.md:119`.

As proteções do dia da véspera têm finalidade própria e continuam necessárias. `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:33,42`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65,149,160`.

---

## 3. Os 13 dias, um a um

Os anexos x_3 e x_5 oferecem os valores e o gabarito, mas omitem, para esses 13 dias, o conjunto completo de turnos efetivamente devolvidos pelo juiz. Isso impede atribuir todas as causas com certeza.

| Caso | Pessoa e dia | Gabarito em minutos | Classificação e causa provável |
|---|---|---|---|
| 359 | col087 25/10 | Atraso 23, antecipada 0 | **Conta.** Investigar tolerância e teto da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 384 | col202 26/11 | Trabalho 529, pausa 12 | **Valoração.** Piso de 15 minutos elimina a pausa da conta. `turnos.py:480-529`. |
| 385 | col217 29/09 | Trabalho 475, pausa 7 | **Valoração.** Mesmo piso, conferir também que a madrugada de 29/09 pertence a 28/09. `turnos.py:485-529,308`. |
| 394 | col263 02/12 | Trabalho 605, pausa 7 | **Valoração.** Mesmo piso. `turnos.py:485-529`. |
| 397 | col297 24/10 | Trabalho 421 | **Dia ou papel, a confirmar.** Investigar atribuição da madrugada anterior e fechamento da jornada com entrada do supervisor. `turnos.py:308,1389,1697`. |
| 418 | col502 01/10 | Atraso 5, antecipada 0 | **Conta.** Teto da pontualidade. `motor_calculo_v2.py:1205`. |
| 421 | col532 26/09 | Trabalho 285 | **Papel, a confirmar.** Saída registrada E, possivelmente dentro do raio da ata. `turnos.py:1389,1562`. |
| 444 | col788 12/10 | Trabalho 282, atraso 138 | **Dia, a confirmar.** Excesso compatível com cauda da jornada de 11/10 atribuída ao dia 12. `turnos.py:308,1283-1289`. |
| 446 | col788 09/11 | Trabalho 347, antecipada 61 | **Dia, a confirmar.** Investigar inclusão da madrugada pertencente a 08/11. `turnos.py:308,1283-1289`. |
| 455 | col849 13/12 | Trabalho 263, antecipada 157 | **Papel ou conta, a confirmar.** Investigar ausência da saída posicional e corte da conta. `turnos.py:1389,928`, `motor_calculo_v2.py:1205`. |
| 461 | col868 16/11 | Trabalho 637, atraso 23, antecipada 0 | **Conta.** O trabalhado do juiz coincide com a lei. Investigar distribuição da pontualidade. `motor_calculo_v2.py:1205,2400`. |
| 476 | col924 08/10 | Trabalho 559, atraso 0, antecipada 0 | **Papel, a confirmar.** Os 60,44 minutos do juiz correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |
| 502 | col988 25/10 | Trabalho 531 | **Papel, a confirmar.** Mesma suspeita: 61,92 minutos correspondem aproximadamente ao vão da pausa. `turnos.py:1389,1480-1487,781-865`. |

Todos os arquivos abreviados nessa tabela estão em `app/ponto/`. A passagem efetiva de cada caso pelos ramos indicados está [nao verificado].

Há uma distinção importante nos casos 384, 385 e 394. O próprio código declara que a pausa curta conserva a geometria e perde efeito na valoração. Alterar o pareamento para resolver esses minutos misturaria duas perguntas. `app/ponto/turnos.py:480-529`, `app/docs/LEIS.md:80`.

O caso 421 exige cuidado adicional. L-115 mantém expressamente a última E solta sem pausa fechada. L-087 pode decidir o papel pela ata. É preciso ver a resposta efetiva da ata nesse dia. `app/docs/LEIS.md:121,158`.

**Contrato de inclusão:** entram na cura os casos cuja sonda mostrar dia errado ou papel errado. Os seis dias classificados como conta ou valoração só entram se essa hipótese for derrubada pela leitura do turno real.

---

## 4. Menor mudança candidata

O candidato atua em duas funções de `app/ponto/turnos.py`:

| Função | Alteração |
|---|---|
| `parear_turnos`, linha 1177 | Reconhecer quatro marcas consecutivas de uma jornada contínua antes da absorção e da separação por proximidade de borda. |
| `_pares_marcados`, linha 781 | Reconhecer o par de pausa carimbado pela posição quando a volta foi registrada com tipo invertido. |

Para C1 e C2, a continuidade exige pausa dentro do limite existente e jornada inteira dentro do envelope existente. `app/ponto/turnos.py:65-92,1474-1487`.

Para C3, a saída posterior absorvível só ganha a exceção experimental quando a jornada cruza a meia-noite. Isso preserva a situação diurna de col301. `app/ponto/tests/test_pausa_deslocada.py:59-66`.

Para C4, a hipótese exige a figura E–S–S–E, ata abstida, começo de pausa reconhecível e saída próxima do fim previsto. O tipo gravado permanece como testemunho. O papel efetivo passa pela borda do turno. `app/ponto/turnos.py:43,873-895`, `app/docs/LEIS.md:121,158`.

O candidato abaixo passou por `git apply --check` na cópia. Aplicação efetiva, testes e resultado na frota estão [nao verificado]. [nao verificado]

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -862,4 +862,6 @@
         _par_misto = _marcado_nx and _ata_abriu_saindo
+        _par_posicional = (getattr(b, '_intra_posicional', False)
+                           and getattr(nx, '_intra_posicional', False))
         if (marcado and id(b) not in _bordas and id(nx) not in _bordas
-                and (_par_da_ata or _par_misto or (_tb == 'S' and _tnx == 'E'))
+                and (_par_da_ata or _par_misto or _par_posicional or (_tb == 'S' and _tnx == 'E'))
                 and nx.timestamp >= b.timestamp):
@@ -1291,3 +1293,4 @@
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
     papeis = [_papel_da_ata(b, papel_por_minuto) for b in bs]
+    saidas_continuas = set()
     for _i, b in enumerate(bs):
@@ -1331,4 +1334,41 @@
                 b._intra_dur = True
                 volta._intra_dur = True
-        _iv = getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False)
+        # Pausa de uma jornada continua, com as quatro marcas presentes.
+        if (len(_ivm) == 2 and intra_max_s > 0 and cur is not None
+                and len(cur["batidas"]) == 1 and _i + 2 < len(bs)
+                and not borda_ata and not papeis[_i + 1][1]):
+            volta, fim = bs[_i + 1], bs[_i + 2]
+            ent = cur["entrada"]
+            bm = _bm_de(ent)
+            tipos = tuple((getattr(x, "tipo", "") or "").upper()[:1]
+                          for x in (b, volta, fim))
+            m = (marcos_por_dia or {}).get(data_local(ent.timestamp)) or bm
+            teto = min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])
+            gap = (volta.timestamp - b.timestamp).total_seconds()
+            total = (fim.timestamp - ent.timestamp).total_seconds()
+            if (len(bm) == 2 and ent.timestamp < b.timestamp < volta.timestamp < fim.timestamp
+                    and not _par_degenerado((b.timestamp - ent.timestamp).total_seconds())
+                    and not _par_degenerado((fim.timestamp - volta.timestamp).total_seconds())
+                    and 0 < gap <= intra_max_s and total <= teto
+                    and papeis[_i + 2] in ((None, False), ("S", True))
+                    and not _carimbada_como_miolo(fim)
+                    and not any(getattr(x, "_eco_flush", False) for x in (b, volta, fim))):
+                hi, hf = bm
+                noite = hi > hf and data_local(ent.timestamp) != data_local(fim.timestamp)
+                inversa = (noite and tipos == ("S", "S", "E")
+                           and _pa_b is None and papeis[_i + 1][0] is None
+                           and papeis[_i + 2][0] is None and _absorvivel(b)
+                           and gap >= PISO_INTERVALO_SEGUNDOS
+                           and _dist_marco(fim.timestamp, [hf]) <= 90
+                           and _dist_marco(fim.timestamp, [hf]) < _dist_marco(fim.timestamp, [hi]))
+                if ((tipos == ("S", "E", "S") and _pa_b in (None, "S", "X", "Xi")
+                     and papeis[_i + 1][0] in (None, "E", "X", "Xi")
+                     and (not _absorvivel(fim) or noite))
+                        or inversa):
+                    b._intra_dur = volta._intra_dur = True
+                    if inversa:
+                        b._intra_posicional = volta._intra_posicional = True
+                    saidas_continuas.add(_i + 2)
+        saida_continua = _i in saidas_continuas
+        _iv = not saida_continua and (getattr(b, "is_intervalo", False) or getattr(b, "_intra_dur", False))
         _ivm_b = _ivm_de(b)
@@ -1362,3 +1402,3 @@
                 _ult_iv_s = None
-        if not _iv and _ivm_b and cur is not None:
+        if not saida_continua and not _iv and _ivm_b and cur is not None:
             _di = _dist_marco(b.timestamp, _ivm_b)
@@ -1388,3 +1428,4 @@
         # `Xi` nem chega aqui -- o carimbo acima ja poe `_intra_dur` e o `_iv` a consome.)
-        t = ('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]
+        t = ('S' if saida_continua else
+             (('X' if _pa_b == 'Xi' else _pa_b) or (getattr(b, "tipo", "") or "").upper()[:1]))
         if t == "X":
@@ -1473,3 +1514,3 @@
                 _ds_pd = _dist_marco(b.timestamp, _bm_pd) if _bm_pd else None
-                if _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
+                if not saida_continua and _ivm and _i + 2 < len(bs) and (_ds_pd is None or _ds_pd > 90):
                     _nx, _nx2 = bs[_i + 1], bs[_i + 2]
```

### Proteções

| Teste | Resposta esperada com o candidato | [nao verificado]
|---|---|
| `test_pausa_deslocada.py:46-52` | Continuam dois turnos. Os vãos são de 12h e 5h30, superiores ao teto de pausa. |
| `test_pausa_deslocada.py:54-57` | Continua exigindo saída posterior como prova de continuidade. |
| `test_pausa_deslocada.py:59-66` | Continua preservando o primeiro trecho fechado de col301. |
| `test_o280_bateria_da_lei.py:3858-3877` | A caracterização de dois turnos deve mudar. |
| `test_o280_bateria_da_lei.py:3879-3904` | O pino pela lei deve passar. |

Os resultados acima são previstos pela leitura do candidato. Execução dos testes [nao verificado]. [nao verificado]

---

## 5. Contraexemplo fora dos 27

Considere escala de 08:00 a 17:00, pausa declarada de 12:00 a 13:00, com marcas:

| Entrada | Saída | Entrada | Saída |
|---|---|---|---|
| 08:00 | 16:00 | 16:40 | 19:00 |

Se os dois períodos forem jornadas realmente distintas, o candidato poderá uni-los. A figura temporal satisfaz as condições de continuidade propostas. `app/ponto/turnos.py:65-92,1474-1487`.

Essa é uma limitação estrutural da informação disponível. Uma jornada com pausa e duas jornadas com descanso curto podem apresentar as mesmas quatro marcas. A existência de duas jornadas verdadeiras nesse exemplo é hipotética. [nao verificado].

A frota contém ainda um caso concreto adicional informado em x_4, col220, jornada de 12/11, com retorno S e saída E às 06:00 de 13/11. [nao verificado] em banco.

A medida deve listar todos os dias em que dois turnos passam a um, inclusive os dias sem mudança de minutos. Para cada um, conferir se há continuidade real ou duas jornadas. L-085, L-132 e L-099, `app/docs/LEIS.md:119,155,124`.

**Este é o primeiro bloqueio do contrato de construção.** O candidato é adequado para medir a classe. A preservação universal das duas jornadas ainda depende dessa classificação.

---

## 6. Testes RED [nao verificado]

| RED a escrever | Resposta da regra |
|---|---|
| 86, 325, 326 | Um turno fechado no dia de início, pausa reconhecida mesmo próxima da borda. L-085, `LEIS.md:119`. |
| 162–165 | Uma jornada por noite, inclusive a iniciada em folga e a de 19/12 cuja saída coincide com a região da pausa declarada. L-085, `LEIS.md:119`. |
| 203–207 | Cinco jornadas, cada madrugada pertencendo ao início correspondente, inclusive na virada de competência. L-085, `LEIS.md:119`. |
| 96 e 98 | E–S–S–E, pausa fechada e última E fazendo papel de saída. L-087 e L-115, `LEIS.md:121,158`. |
| 397, 421, 444, 446, 455, 476, 502 | RED individual após capturar o papel e o dia que o juiz efetivamente devolveu. [nao verificado]. |
| Contraexemplo de duas jornadas reais | Conservar os dois turnos quando a fonte permite distinguir a separação. L-132, `LEIS.md:155`, na hipótese de troca de vínculo. |

Os REDs dos casos reais devem usar a sequência completa de marcas, DNA e resposta da ata coletados pela sonda. Os anexos não contêm todos esses insumos. [nao verificado].

### Testes que já fixam comportamento errado [nao verificado]

- `app/ponto/tests/test_o280_bateria_da_lei.py:3853-3877` fixa o gêmeo F7e com dois pares, 630 minutos trabalhados, zero de pausa descontada, 60 de intrajornada indenizada e 90 de extra.
- `app/ponto/tests/test_o280_bateria_da_lei.py:3879-3904` contém o gabarito como `expectedFailure`. Um turno, 630 trabalhados, 30 de pausa descontada, 30 indenizados, 120 de extra.
- `app/ponto/tests/test_bug100_intra_da_autoridade.py:87-103` fixa o piso monetário da pausa curta. Esse comportamento pertence à discussão dos casos 384, 385 e 394, fora da alteração de geometria. L-031 complemento, `app/docs/LEIS.md:80`.

Proteções adicionais obrigatórias:

- Última E solta sem pausa fechada, ata dizendo E, saída fora do envelope e nenhuma batida perdida. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:260-324`.
- Pares declarados pela ata e veto ao desconto de trecho de trabalho. `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:116,191,214,292,309,354`.

---

## 7. Censo dos leitores

Censo textual das chamadas diretas em código de produto e comandos de administração, excluindo testes. [nao verificado]

### `turnos_do_colab`

47 pontos de chamada encontrados, com seis internos e 41 externos.

| Leitor | Resposta que poderá mudar |
|---|---|
| `app/chamados/juizes.py:459,2420` | Turno com saída e turno que cruza meia-noite. |
| `app/chamados/models.py:1413` | Premissa de falta ou turno aberto. |
| `app/chamados/services/disputa_emissao.py:803` | Órfão resolvido. |
| `app/chamados/materializacao.py:416,515` | Origem e total de abertos e órfãos. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:146` | Dia do fato. |
| `app/escala/servico_jornada.py:249,403` | Jornada completa e universo para falta. |
| `app/escala/regua_defesa.py:353` | Suspeita de deslocamento. |
| `app/escala/utils.py:1141,1608,1611` | Sobras, grade e ata. |
| `app/escala/detector_proposta.py:65` | Padrão de turnos completos. |
| `app/escala/services/impacto_troca.py:18` | Dias trabalhados. |
| `app/escala/services/escala_auto.py:87` | Mediana e pausa observadas. |
| `app/ponto/views.py:1610,3410` | Justificativa e regularização. |
| `app/ponto/nucleo.py:48` | Turno materializado, dia e bordas. |
| `app/ponto/turno_leitura.py:89,95` | Invariância de janela. |
| `app/relatorios/pdf_espelho.py:252` | Total de turnos. |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:124` | Divergências por vínculo. |
| `app/colaboradores/services/drawer.py:50` | Presença recente. |
| `app/colaboradores/services/feriado_do_posto.py:474` | Jornada completa em feriado. |
| `app/ponto/services/passivo_s84.py:82` | Classe do dia. |
| `app/ponto/services/esmeril_espelho.py:125` | Assinatura dia/par. |
| `app/ponto/services/vigia_pareador_celula.py:99` | Divergência de bordas. |
| `app/ponto/services/teto_na_lista.py:68` | Pares separados pelo teto. |
| `app/ponto/services/bordas_realizado.py:66` | Realizado e aberto. |
| `app/ponto/services/justificativa.py:81` | Turno aberto a justificar. |
| `app/ponto/services/espelho.py:634` | Abertos publicados. |
| `app/ponto/management/commands/censo_fase_12x36.py:180` | Fase do ciclo. |
| `app/ponto/management/commands/e6_oraculo.py:172` | Insumos do oráculo. |
| `app/ponto/management/commands/verificar_nucleo.py:29` | Comparação vivo/gravado. |
| `app/ponto/management/commands/vigia_plantio_overnight.py:38` | Turnos materializados em folga. |
| `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88` | Emissão de cobrança. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:54` | Abandono. |
| `app/ponto/management/commands/dna_x_batida_real.py:69` | Comparação de marcos. |
| `app/ponto/management/commands/detectar_par_re

[truncado em 20000 de 51852 caracteres]

## 26/12 01:04 · sessao 956748604ef2 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 01:02 · sessao e69cee8303a9 · PERGUNTA-CHEGOU-E-VIU · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite inteira | onde: app/chamados/services/pergunta_no_aparelho.py:38

**Construção concluída.** Certificação dos testes pendente. [nao verificado] [nao verificado]

### Alterações

| Arquivo | Cura |
|---|---|
| `app/chamados/services/pergunta_no_aparelho.py:38` | Retirada a trava. Preservadas a leitura única, a inserção em lote e a primeira hora. |
| `app/chamados/models.py:5607` | `db_constraint=False`, mantendo `OneToOneField` e `CASCADE`. |
| `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` | Mesma alteração na migration existente. |
| `app/api/views.py:2544` | Registro e retorno direto dentro de `transaction.atomic()`. Retorno conferido literalmente contra `0da974207`, descontada a indentação. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:341` | Provas de concorrência, exclusão por queryset e ausência de FK física. |

### RED esperado

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_a_pergunta_presa_pelo_admin_nao_segura_o_aparelho:418` | Hora ausente durante a trava do admin. Exercita os dois kernels e Avisos, com `lock_timeout` de 1 segundo. |
| `test_a_pergunta_nao_tem_chave_estrangeira_no_banco:348` | FK física encontrada no catálogo. |
| `test_dois_aparelhos_dao_uma_linha_e_nenhum_erro:399` | Erro concorrente, duplicidade ou perda da primeira hora. Reforçado para exigir as duas horas imediatamente. |
| `test_apagar_a_pergunta_leva_a_linha_junto:341` | Linha órfã se retirado o `CASCADE`. |
| `test_resposta_que_nao_saiu_nao_conta:269` | Hora persistida após falha de montagem da resposta. Mantido integralmente nas cinco portas. |
| `test_quem_so_aponta_para_a_pergunta_nao_atrasa_a_hora:440` | Atraso causado por trava de chave. Mantido. |

Todos os testes desta tabela pertencem a `app/chamados/tests/test_pergunta_chegou_e_viu.py`. Seus resultados são [nao verificado].

### Mutantes para o Code

| Trecho curado | Mutante | Prova que deve morrer |
|---|---|---|
| `.order_by('pk').values_list(...)` | Reintroduzir `.select_for_update(skip_locked=True, no_key=True)` | Admin segurando a pergunta e catraca E1. `app/chamados/services/pergunta_no_aparelho.py:48` |
| `db_constraint=False` | `db_constraint=True`, isoladamente no modelo e na migration | Catálogo e definição do campo. `app/chamados/models.py:5607`, `app/chamados/migrations/0062_pergunta_no_aparelho.py:17` |
| `on_delete=models.CASCADE` | `on_delete=models.DO_NOTHING` | Exclusão por queryset. `app/chamados/models.py:5607` |
| `ignore_conflicts=True` | `ignore_conflicts=False` | Concorrência e corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:51` |
| `viu_em__isnull=True` | Retirar o filtro | Perda da primeira hora na corrida determinística. `app/chamados/services/pergunta_no_aparelho.py:54` |
| `with transaction.atomic():` | Retirar o bloco, conservando registro e retorno | Resposta interrompida deixa hora persistida. `app/api/views.py:2544` |
| `return Response({...})` | Atribuir a resposta a `resposta` e retornar a variável | Contratos do retorno direto. `app/api/views.py:2546` |

### Conferência

Sintaxe dos cinco arquivos e `git diff --check` conferidos. A inscrição da coluna na sombra já consta em `bin/sombra_regras_pessoais.py:236`.

RED, mutantes, suíte inteira e leitura final pelo opus permanecem [nao verificado]. A certificação deve usar um esquema de teste criado com a migration 0062 corrigida. [nao verificado]

## 26/12 01:01 · sessao b0a7564132ce · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: construir os quatro casos em uma volta, só testes | onde: app/docs/BACKLOG.md:1781

**Nenhum dos quatro itens sai.** A cobertura de S2, a contraprova sem aprovação, a publicação do calculador no col1023 e a condição de turno efetivamente fechado continuam pendentes. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:152`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`, `app/ponto/tests/test_v3_pausa_l084.py:124`

## 1. S2 — intra no dia misto, competência 11

**Caso pela regra.** Fixture sintética de 06/11/2026, corte 21, escala comercial 6x1, jornada 07–14, pausa fixa 11–12, previsto 360 minutos. A folga trabalhada, já classificada, vai das 15 às 22, sem pausa. A lei manda conservar a intra indenizada da FT e somá-la à intra normal. `app/ponto/janelas.py:22`, `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:80`

| Batidas do período normal | Intra normal | Intra FT | Total pela regra |
|---|---:|---:|---:|
| E07 S14, pré-assinalada de 60 | 0 | 60 | **60** |
| E07 S11 E11:20 S14 | 40 | 60 | **100** |

Gabaritos derivados de `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80` e `app/docs/PROMPTS.md:299`.

**Porta e montagem.** Usar `criar_vinculo` e `criar_celula` do lote 2. Montar `ResultadoMes` com `periodos=[normal]`, `periodos_ft=[ft]` e ambos identificados em `dia_da_jornada`. Passar `particao_ft=([ft], [], [])` e `feriado_classificado=True` a `insumos_do_calculador` → `rubricas_por_dia`. Esta é a fronteira posterior à classificação consumida pelo fechamento da competência 11. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/motor_calculo_v2.py:297`, `app/ponto/services/fechamento.py:1524`, `app/folha/export.py:385`

Os vizinhos são S1, pela alimentação do calculador, e o teste de lavra de normal mais FT no mesmo dia. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:211`, `app/ponto/tests/test_dia_pago_soma.py:271`

**Hoje.** Previsão pela leitura de **0/0 minutos de intra**. A partição FT transporta trabalhadas e HE, a pausa agregada incorpora o vão de 14–15 e a atualização final das rubricas FT deixa a intra de fora. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:127`, `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/regras.py:1006`

- Dois `expectedFailure`, com 60 e 100 minutos, dono **ESTRUTURA · V3/O280**. `app/docs/LEIS.md:124`
- Gêmeos pela mesma montagem, cobrando intra atual de 0/0, trabalho normal de 360/400 e FT de 420 minutos. A medição dos novos gêmeos está [nao verificado].
- Mutantes-alvo: perder a intra FT, sobrescrever a intra normal pela FT e considerar o vão entre jornadas como pausa intrajornada. `app/ponto/calculador/nucleo.py:135`, `app/ponto/calculador/regras.py:885`

**Sonda.** Pessoa e data originais [nao verificado]. Uma vez identificadas, colher `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala` em D, `Batida` de D−1 a D+1 e `DiaPago` motor/oráculo em D. A fixture sintética basta para certificar a composição após classificação. `app/escala/models.py:1793`, `app/escala/models.py:1007`, `app/escala/models.py:23`, `app/ponto/models.py:12`, `app/ponto/models.py:286`

## 2. col428 — 25/09/2026, justificativa sem aprovação

**Caso pela regra.** Competência 10, escala 12x36 de 07–19, pausa fixa 12–13, previsto 660. Conservar as quatro batidas nominais do lote 2. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

- E08:11:55.869586
- S12:00:24.361984
- E13:00:27.219919
- S19:00:00

`app/ponto/tests/test_v3_justificativa_ate_previsto.py:89`

A grade realiza 589 minutos e deixa déficit de 71. Com justificativa aprovada, o abono pela regra é 71. Com justificativa pendente ou rejeitada, é **zero**. A aprovação é condição expressa do corte, e o modelo distingue os três estados. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/models.py:135`

**Porta e montagem.** Reutilizar os auxiliares do lote 2 e reproduzir `_col428`, variando o status persistido de `Justificativa`, com `saida_informada=None`. Chamar `julgar_celula` → `grade_da_celula` → `recalcular_fechamento_mes` → releitura de `DiaPago` e `FechamentoMensal`. Conservar as asserções dos 660 previstos, 589 realizados, quatro marcos e turno fechado. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:30`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84`

O vizinho direto é `test_lei_col428_abona_71_e_completa_o_previsto`, com seu gêmeo já existente. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114`

**Hoje.** Verde esperado, abono diário e mensal zero. O fechamento carrega exclusivamente justificativas aprovadas e o mapa financeiro atual credita ausência elegível. `app/ponto/services/fechamento.py:913`, `app/ponto/services/dia_pago.py:400`, `app/ponto/services/fechamento.py:1338`

A contraprova entra como teste verde, cobrando o estado sem aprovação e os valores `(0, 0, 0)` de abono diário, soma dos dias e mensal. Execução [nao verificado]. [nao verificado]

**Mutante-alvo.** Uma implementação que credita `max(0, previsto − realizado)` independentemente da aprovação, ou que aceita qualquer justificativa cadastrada, pagaria indevidamente 71 minutos. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`

**Sonda.** A contraprova é uma variante sintética da foto aprovada já reproduzida no lote 2. Eventual testemunha real sem aprovação exigiria `Justificativa`, `Batida`, `CelulaDia`, `EscalaColaborador`, `TipoEscala` e `DiaPago`, col428, 25/09/2026, com as bordas de 24–26/09. Existência dessa testemunha real [nao verificado]. A variante sintética basta, pois isola exclusivamente a condição de aprovação exigida pela lei. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:34`, `app/docs/BACKLOG.md:2575`

## 3. col1023 — 06/11/2026, partição e calculador

**Caso pela regra.** Competência 11, 6x1 comercial, escala 14:40–23:00, pausa fixa 18–19, previsto 440. Batidas E10:00:07.385 e S18:20:57.797. As duas pontas distam aproximadamente 280 minutos dos marcos. `app/ponto/tests/test_v3_pausa_l084.py:77`, `app/ponto/tests/test_v3_pausa_l084.py:90`

- Trabalho do par **500,8402 minutos**.
- Desconto cadastral **zero**.
- Atraso e saída antecipada **zero**.
- Dia encaminhado a Cadastro x Realidade.

O corte nominal de 18/12 decide expressamente col1023. A L-084 antecede a janela de HE. O R3 garante o crédito dos pares fechados mesmo quando o turno permanece aberto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:1356`

**Porta e montagem.** Reproduzir `_apurar` do lote 2, incluindo as batidas da véspera. Conservar o `ResultadoMes`, os insumos, as rubricas e o período correspondente a 06/11. Exercitar janela ligada e desligada. `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/tests/test_v3_pausa_l084.py:103`

Acrescentar duas provas.

### A. Partição da releitura

Chamar `periodo.reler`, com `regua_do_dia`, `marcos_por_dia`, `motivo_nao_julga_pontualidade` e `parciais_com_ponta_por_dia`, como na bateria O280. `app/ponto/tests/test_o280_bateria_da_lei.py:4033`

Cobrar:

- Um período no dia, identificado pelo mapa de jornada.
- `abertos=1`, `relidos=0`, demais contadores de recusa zero.
- Soma de `relidos + abertos + sem_carimbo + sem_dia + efetivo_invertido + par_duplicado` igual ao universo de períodos.
- Conservação dos 500,8402 minutos creditados.

`app/ponto/calculador/periodo.py:224`, `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/ponto/tests/test_o280_bateria_da_lei.py:5456`

**Hoje.** Verde esperado para a partição. O motor credita o par fechado no período que continua aberto, e a releitura conta esse período em `abertos`. Medição da montagem [nao verificado]. `app/ponto/motor_calculo_v2.py:2914`, `app/ponto/calculador/periodo.py:661`

### B. Calculador

Chamar `insumos_do_calculador` → `rubricas_por_dia`. Cobrar a presença do dia 06/11 e **500,8402 minutos trabalhados**, com o par creditado conservado, desconto cadastral zero e publicação de CxR conforme o corte nominal. `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/docs/PROMPTS.md:3996`

**Hoje.** A leitura indica que o calculador pode perder o dia inteiro:

1. A saída das 18:20 é absorvida como marca intermediária e o fechamento da pausa sem volta depende de batida posterior. `app/ponto/turnos.py:1348`, `app/ponto/turnos.py:1172`
2. O motor credita os trabalhados, mantendo `turno_aberto`. `app/ponto/motor_calculo_v2.py:2973`, `app/ponto/motor_calculo_v2.py:2982`
3. A alimentação recebe o período sem saída efetiva, o núcleo deixa de somá-lo e o dia fica fora do universo de rubricas. `app/ponto/calculador/alimentacao.py:96`, `app/ponto/calculador/nucleo.py:118`, `app/ponto/calculador/alimentacao.py:558`

**Pino:** `expectedFailure` para a publicação do dia e seus trabalhados, dono **ESTRUTURA · V3/O280**, pela perda do crédito R3. Gêmeo pela mesma montagem, cobrando 500,8402 no período e no `DiaPago` e ausência de D nas rubricas, se confirmada pela execução. O deslocamento cadastral em si tem dono CADASTRO. `app/docs/LEIS.md:124`, `app/ponto/tests/test_o280_bateria_da_lei.py:50` Medição do gêmeo [nao verificado].

**Mutantes-alvo.** Perder o contador de abertos, apagar o crédito de um par fechado, recortar a pausa cadastral em dia L-084 ou aplicar a janela antes da L-084. `app/ponto/calculador/periodo.py:661`, `app/ponto/motor_calculo_v2.py:2982`, `app/docs/PROMPTS.md:250`, `app/docs/PROMPTS.md:3996`

**Sonda.** A foto fornecida informa 440 previstos/realizados financeiros, 500,8402 trabalhados e 60 de intra. HE, CxR e condição de fechamento físico do turno na foto [nao verificado].

Colher exatamente:

- `Batida`, col1023, 07/11 até a primeira marca apurável posterior à saída de 06/11, com tipo, instante, aprovação e dia da jornada.
- `CelulaDia`, `EscalaColaborador`, `TipoEscala`, `Justificativa` e `DecisaoHE`, col1023, 05–07/11.
- `DiaPago`, motor/oráculo, col1023, 06/11, incluindo todas as rubricas HE, e `he_pendente_lavrado.apurar` na competência 11.

`app/ponto/turnos.py:1172`, `app/ponto/models.py:12`, `app/ponto/models.py:120`, `app/ponto/models.py:286`, `app/ponto/models.py:1322`, `app/ponto/services/he_pendente_lavrado.py:125`

A montagem do lote 2 basta para o caso do crédito de um par em dia aberto. A batida posterior é necessária para afirmar a reprodução integral do estado real na foto. `app/ponto/tests/test_v3_pausa_l084.py:97`, `app/ponto/turnos.py:1172`

## 4. L-084 — turno efetivamente fechado

**Caso pela regra.** Sintético de 06/11/2026, 12x36 diurno, marcos 07–19, pausa fixa 12–13, intervalo não indenizável, previsto 660. Batidas E10:30 S15:30. Ambas as pontas distam 210 minutos dos marcos e o par tem duração de 300 minutos, dentro do teto de fechamento. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`

| Campo | Regra |
|---|---:|
| Trabalhado | **300 min** |
| Desconto cadastral de pausa | **0 min** |
| Atraso e antecipada | **0 min** |
| HE e intra indenizada | **0 min** |
| Cadastro x Realidade | **Publicado** | [nao verificado]

`app/docs/LEIS.md:79`, `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`

**Porta e montagem.** Auxiliares do lote 2, `turnos_do_colab` → `calcular_mes` → partição/releitura → calculador → lavra. Cobrar expressamente a saída real 15:30, `turno.aberto=False`, `periodo.turno_aberto=False`, limites efetivos do par e CxR identificado pelo dia e horários. `app/ponto/tests/test_v3_pausa_l084.py:29`, `app/ponto/tests/test_v3_pausa_l084.py:90`, `app/ponto/motor_calculo_v2.py:2376`

O vizinho F9c já contém a geometria e os valores financeiros. A extensão nova é provar o fechamento físico e a publicação explicitamente. `app/ponto/tests/test_o280_bateria_da_lei.py:3435`, `app/ponto/tests/test_o280_bateria_da_lei.py:4107`

**Hoje.** Verde financeiro previsto por leitura. A saída está a 150 minutos do marco intermediário mais próximo, fora da absorção de 90, e o juiz fecha o par. O motor deixa de descontar a pausa e a pontualidade dispara a L-084. `app/ponto/turnos.py:1363`, `app/ponto/turnos.py:1493`, `app/ponto/motor_calculo_v2.py:2189`, `app/ponto/motor_calculo_v2.py:2376`

Contudo, `realizado_do_dia` aplica a interseção da pausa fixa, com resultado estático de **240 minutos**. Cobrar também nessa porta os 300 pela regra. Se confirmada a divergência, pino com dono **ESTRUTURA · juiz da pausa L-084**, e gêmeo de 240 pela mesma montagem fechada. `app/ponto/turnos.py:739`, `app/ponto/turnos.py:757`, `app/docs/LEIS.md:124` Execução [nao verificado].

**Controles e mutantes.**

- E07 S19, com pausa pré-assinalada: 660 trabalhados, desconto de 60.
- E07 S12 E13 S15:30: 450 trabalhados, 210 de antecipada, atraso zero e CxR vazio.

O caso principal distingue a retirada da L-084 e a subtração indevida da pausa. O segundo controle distingue a troca de `and` por `or` no predicado das duas pontas. `app/docs/LEIS.md:113`, `app/docs/LEIS.md:118`, `app/ponto/tests/test_v3_pausa_l084.py:136`

**Sonda.** Identidade e data de caso fechado real [nao verificado]. Quando houver colNNN e D, colher `Batida` em D−1 a D+1, `CelulaDia` com DNA e ata, `EscalaColaborador`, `TipoEscala`, `Empresa`, `DecisaoHE` e `DiaPago` em D. O sintético basta para demonstrar o predicado das duas pontas com turno fechado. `app/docs/PROMPTS.md:1238`, `app/docs/PROMPTS.md:1265`

## Pedido ao construtor

**ARQUIVOS**

Quatro arquivos novos, conforme o contrato da bateria. `app/docs/BACKLOG.md:1781`

- `app/ponto/tests/test_v3_intra_dia_misto.py`
- `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py`
- `app/ponto/tests/test_v3_col1023_particao_calculador.py`
- `app/ponto/tests/test_v3_l084_turno_fechado.py`

**DECISÕES**

Uma volta. Gabarito da regra no docstring antes da montagem. Todo vermelho confirmado recebe pino, dono e gêmeo verde medido pela mesma porta. O sucesso inesperado deve cobrar a retirada do pino. `app/docs/LEIS.md:138`, `app/ponto/tests/test_o280_bateria_da_lei.py:50`

**LEITORES**

`turnos_do_colab`, `realizado_do_dia`, `periodo.reler`, `insumos_do_calculador`, `rubricas_por_dia`, `grade_da_celula`, `DiaPago` e `FechamentoMensal`. `app/ponto/turnos.py:757`, `app/ponto/calculador/periodo.py:541`, `app/ponto/tests/test_v3_pausa_l084.py:115`, `app/ponto/tests/test_v3_justificativa_ate_previsto.py:48`

**ESCRITORES**

Os quatro arquivos novos de teste. No banco isolado, as fixtures e as portas existentes `julgar_celula`, `recalcular_fechamento_mes` e `lavrar`. Escopo autorizado exclusivamente de testes. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:44`, `app/ponto/tests/test_v3_pausa_l084.py:120`, `app/docs/BACKLOG.md:1781`

**PERGUNTAS DE LEI**

Zero bloqueantes para os quatro casos. Uma questão residual se a certificação do col1023 incluir intra e HE:

- O aval nominal conserva a pausa sem desconto e manda valer o resultado da main. `app/docs/PROMPTS.md:3996`
- A L-031 e os avais posteriores determinam intra zero na pré-assinalada e desconto apenas do trecho alcançado. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`
- A L-097 disciplina a ausência de autorização de HE, enquanto a L-084 retira o dia da janela. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:250`

**Pergunta residual:** para o col1023, prevalecem os 60 minutos de intra da foto ou intra zero? Nesta segunda hipótese, qual a classificação dos 60,8402 minutos acima do previsto? A resposta específica dessas rubricas está [nao verificado]. Os 500,8402 trabalhados, desconto cadastral zero, partição e CxR têm gabarito definido. `app/docs/PROMPTS.md:3996`

O teto L-093 de S3 segue fora do S2 por decisão expressa. `app/docs/PROMPTS.md:4215`

**CASO-DE-ORIGEM**

- S2 sintético, comp. 11 → intra **60/100**. `app/docs/PROMPTS.md:299`
- col428, 25/09 → abono sem aprovação **0**. `app/docs/BACKLOG.md:2575`
- col1023, 06/11 → **500,8402** trabalhados e desconto cadastral **0**. `app/docs/PROMPTS.md:3996`
- L-084 fechado, sintético → **300** trabalhados, descontos **0**, CxR. `app/docs/LEIS.md:118`

**TETO:** uma volta, com testes focados, gêmeos, mutantes, suíte e selo do inventário. Os arquivos novos ficam fora do padrão `test_inventario_*.py`, cujo gerador exige etiqueta. `app/ponto/tests/test_o280_bateria_da_lei.py:50`, `bin/gerar_inventario.py:235`

Execução dos testes, medição dos novos gêmeos, mutantes e sondas adicionais [nao verificado]. Trabalho concluído em leitura, sem escrita no repositório. [nao verificado]

## 26/12 01:00 · sessao 943bdc7b442c · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: colher a conferencia do Haiku e, confirmada a volta do Codex, despachar PISTA-PESO | onde: app/docs/BACKLOG.md:2949

## DIVERGENCIA

Nenhuma divergência comprovada contra regra viva. Os nove pontos abaixo seguem dentro dos limites indicados.

## OBSERVACAO

**1. Item (1) — Prova primeiro.** Conforme. A regra vigente em caso de LIMITE manda aguardar o Codex, preservando os trabalhos independentes. A antecipação da chamada é autorizada pelo próprio corte. `app/docs/CORTES.md:1701-1704`.

**2. Item (2) — Dispensas.** Conforme. O PAINEL estabelece literalmente: “O que a fatia certificou dentro do prazo vale no pouso dela, mesmo depois; volta aberta depois disso e do Codex”. O novo aval amplia expressamente essa condição para as exceções nomeadas. Os tetos de voltas continuam aplicáveis. `app/docs/CORTES.md:1761-1763,1959,1980,1998`.

Continuam vigentes as demais restrições do LEITURA-VOLTA-AO-CODEX e do ESCALADA-OPUS-SUSPENSA até 30/12 18:00. `app/docs/CORTES.md:1652-1667`.

**3. Item (3) — Ordem.** Conforme, sem trocar o marcador. A DIA já integra o TEMPO3. A execução deve respeitar os três tempos e a precedência da fábrica. `app/docs/BACKLOG.md:8-10`.

- INTERVALO, SELOS-LENTOS, ESMERIL e LIMPEZA-3 estão encerradas. `app/docs/BACKLOG.md:2961,1545,3024,3028`.
- **PISTA-PESO tem passo de Codex antes da DIA:** pouso B, incluindo G1, e painéis. `app/docs/BACKLOG.md:2949`.
- REGISTRO-LIMPO também tem saldo para o Codex no TEMPO2. `app/docs/BACKLOG.md:2948`.
- CUSTO-DE-COORDENACAO espera o primeiro efeito real. O121 está encerrada. `app/docs/BACKLOG.md:3016,1414`.
- O dial registrado é de duas vagas. `bin/codex_vagas.conf:1`.

O saldo da V3 segue como conjunto de casos pela regra, em testes, sem alteração do motor. `app/docs/BACKLOG.md:1781`.

**4. Item (4) — Contrato da DIA.** Conforme. O corte anterior já autorizava medir em memória e reservava a construção e o `!` do motor à decisão do Ronald. `app/docs/CORTES.md:1611-1615`.

A cópia descartável atende à LEI-AKITA 10. A medição deve chamar a função real, preservando o juiz único. Nenhuma autoridade nova pode nascer sem o corte correspondente. `CLAUDE.md:29-34,74-76`.

Conferência dos números:

| Número do aval | Resultado |
|---|---|
| 14 de 346 casos | Confere. São 5 pessoas. `app/docs/RELATO.md:2215` |
| 13 de 162 dias | Confere nos registros complementares. `app/docs/RELATO.md:2217,2222` |
| 4 motor, 5 nenhum, 4 misto | [nao verificado] |

O BACKLOG:1945 registra os 14 erros do juiz, mas não detalha os denominadores nem a divisão dos 13 dias.

A decisão entre contrato e lista ao DP exige medir pessoas distintas e minutos por competência, estratificados pela causa. O limite de dez pessoas e a condição de dinheiro exportado seguem literais. `CLAUDE.md:250-269`, `app/docs/CORTES.md:851`.

Os saldos F e H permanecem estacionados pelo escopo deste corte. `app/docs/CORTES.md:1526`.

**5. Item (5) — Medida da PILHA.** Conforme como ensaio de desempenho em banco lateral. O commit real é necessário para medir o comportamento dos callbacks `on_commit`. A fila existente tem consumidor próprio. `app/ponto/services/fechamento.py:2428-2430`, `app/chamados/reconciliador.py:1654,1748-1767`.

Cuidados obrigatórios no roteiro:

- Banco `juliani_ref_*`, dentro do `sombra_db`, com identificação explícita do banco e contagem antes/depois. `CLAUDE.md:158-159`.
- Configuração da sombra, com execução e PostgreSQL confinados aos vCPU 4–7. `.claude/skills/infra-operacional/SKILL.md:14-17`, `bin/recursos.sh:40-41`.
- Se houver smoke por porta HTTP, permanece a exigência de `atomic()` com `raise`. Para executar esse smoke com commit persistente, seria necessária dispensa literal da L-077. `app/docs/LEIS.md:106`.

**6. Item (6) — Prioridade da sombra.** Conforme. A prova de disponibilidade é adquirir o `flock` em `logs/sombra.lock`. `bin/sombra_trava.sh:4-14`.

A sessão deve conferir os pousos pendentes pelo RELATO e pelos respectivos lançadores, além do portão `bin/sombra.sh --conferir`, que exige carimbo do dia, status OK e banco existente. `app/docs/RELATO.md:1114,1336`, `bin/sombra.sh:546-569`, `bin/deploy.sh:144-147`.

A disponibilidade da trava, isoladamente, não prova ausência de pouso esperando o ensaio. [nao verificado]

**7. IMPACTO.** Os números conferem integralmente com a fonte citada.

| Competência | Pessoas com minuto mudado |
|---|---:|
| 10 | 31 |
| 11 | 46 |
| 12 | 59 |

Fonte: `app/docs/BACKLOG.md:1945`, corroborada por `app/docs/RELATO.md:2222`.

O impacto de produção autorizado pelo novo aval é zero, condicionado à execução exclusivamente de leitura e medida isolada. A efetiva execução permanece [nao verificado].

**8. Proibido.** Conforme. Preserva a zona inviolável do motor, a competência exportada e a autorização prévia para construção. `CLAUDE.md:123,193-196`, `app/docs/LEIS.md:127`.

O encerramento da PILHA após duas voltas também permanece respeitado. O novo corte autoriza medida, sem reabrir construção. `app/docs/BACKLOG.md:826`.

**9. Pronto.** Conforme, com aplicação condicional do item (4). Se a medida ficar abaixo do limite, o entregável da DIA será a lista ao DP, conforme o LACO-MEDE-IMPACTO. `CLAUDE.md:250-253`.

Para o Haiku, a autorização de dossiê deve ser conferida contra o corte de 26/12. O registro anterior determina “sem vez antes do 20/20”. `app/docs/CORTES.md:904`.

## NAO VERIFICADO

- Literal do HAIKU-OPERADOR-PERGUNTA-2612-0020, SUPERVISORES-UMA-LINHA-2612-0020 e aval específico da CENTRAL-DE-ACAO-GAVETA, ausentes da cópia consultada.
- RC da primeira chamada, agendamento das 19:00 e estado efetivo das provas das quatro obras em 26/12.
- Disponibilidade atual da sombra e existência de pouso esperando o ensaio. [nao verificado]
- Divisão dos 13 dias em 4 motor, 5 nenhum e 4 misto, e dinheiro errado já exportado no universo da nova medida.

**Destino:** nenhuma divergência segura os itens do aval. Permanecem devidos a prova do item (1) e os portões expressos dos itens (4) a (6).

## 26/12 01:00 · sessao e5e692942a27 · PISTA-PESO · leitura · origem=Code

RESUMO: achado | proximo: reduzir o pouso B e fechar G1, paineis e medida | onde: bin/suite.sh:514

## 1. Pedidos e espera

| Data | Pedidos | Com resumo |
|---|---:|---:|
| 24/12 | 18 | 15 |
| 25/12 | 31 | 20 |
| 26/12 | 5 | 1 |
| **Total** | **54** | **36** |

Fonte: `x_1_pedidos.tsv:2-55`.

- **pista3:** 49 pedidos, 36 com resumo.
- **pista:** 5 pedidos, nenhum com resumo.
- Sem resumo: 54 − 36 = 18 pedidos. `x_1_pedidos.tsv:2-55`

**Custo fixo observado:** 28,551 segundos, medido no pedido `1224195025`: 986 − 957,449 = 28,551 s. `x_1_pedidos.tsv:14`

Apliquei a fórmula solicitada aos pedidos com resumo. Estes ultrapassaram dois minutos. [nao verificado]

| Pedido | Conta da espera em segundos | Minutos | Ocupante provável da pista3 | Outra pista |
|---|---|---:|---|---|
| `1224112844_d1c30c49` | 1857 − 895,803 − 28,551 | **15,54** | `1224112844_79d36a24` | Sem pedido registrado |
| `1224195710_0d7452e2` | 1561 − 951,123 − 28,551 | **9,69** | `1224195025_0ce237c4` | Sem intervalo de ocupação conhecido |
| `1225023407_64b12993` | 1087 − 924,620 − 28,551 | **2,23** | Identidade [nao verificado] | Ocupada segundo ROTA |
| `1225212804_98331bb5` | 1237 − 998,406 − 28,551 | **3,50** | Possivelmente `1225212309_e0d97740` | Ocupada segundo ROTA |

Fontes, respectivamente: `x_1_pedidos.tsv:2-3`, `x_1_pedidos.tsv:14-15`, `x_1_pedidos.tsv:20`, `x_1_pedidos.tsv:40-43`.

Os dois primeiros casos têm forte evidência de serialização: a espera calculada coincide aproximadamente com o fechamento do pedido anterior. A disponibilidade real da outra pista permanece [nao verificado]. `x_1_pedidos.tsv:2-3,14-15`

## 2. Perda evitável estimada

| Medida | Conta | Resultado |
|---|---|---:|
| Espera dos casos acima de dois minutos | 15,54 + 9,69 + 2,23 + 3,50 | 30,96 min |
| Potencialmente evitável pela ocupação visível | 15,54 + 9,69 | **25,23 min** |
| Média por data observada | 25,23 ÷ 3 | **8,41 min/dia** |
| Maior caso | 932,646 ÷ 60 | **15,54 min** |

Fonte: `x_1_pedidos.tsv:2-3,14-15,20,43`.

A média inclui o dia 26 parcial. Normalizando pelo intervalo observado de 37h27min34s, obtém-se 25,23 ÷ (37,4594 ÷ 24) = **16,17 minutos por 24 horas**. `x_1_pedidos.tsv:2,55`

O total efetivamente evitável em produção permanece [nao verificado].

## 3. O que falta na tabela

- **Mutantes e recortes por outros caminhos:** podem acrescentar esperas omitidas, fazendo a estimativa total ficar para menos. Também podem ocupar a pista aparentemente vazia, fazendo a estimativa evitável ficar para mais. [nao verificado]
- **Pedidos sem resumo:** são 54 − 36 = 18. Podem esconder esperas, cancelamentos e trocas de pista. O efeito líquido é [nao verificado]. `x_1_pedidos.tsv:2-55`
- **Custo fixo variável:** usar o menor custo observado atribui ao tempo de espera eventuais atrasos adicionais de preparação e coleta, podendo superestimá-lo. `bin/pista_roda.sh:49-62`, `bin/suite.sh:758-766`.

## 4. ENTRADA-DE-OBRA — reduzir

| Pergunta | Veredito | Fundamento |
|---|---|---|
| 1. Já faz? | Servidor já admite por peso. Cliente ainda conta pedidos. | `bin/pista.sh:178-186`, `bin/suite.sh:514-517` |
| 2. Quanto afeta? | Potencial de 25,23 minutos na amostra. | `x_1_pedidos.tsv:2-3,14-15` |
| 3. Cabe em saída existente? | Existe a porta manual de pedido por host. | `bin/suite.sh:374-376,417-429` |
| 5. Apetite | O ganho observado é pequeno diante do teto proposto. | `CLAUDE.md:277-283` |

Como referência, duas das suites observadas consumiram somente em testes: [nao verificado]

(900,682 + 957,449) ÷ 60 = **30,97 minutos**, antes de selos, construção e leitura final. `x_1_pedidos.tsv:2,14`

**Recomendo reduzir o pouso B.** A perda observada ainda não sustenta economicamente duas voltas completas. O prazo de retorno futuro é [nao verificado]. `CLAUDE.md:270-283` [nao verificado]

### Menor saída existente

O `bin/suite.sh` tem a ordem `hosts=(pista3 pista)` fixa, sem opção ou variável para escolher o host. `bin/suite.sh:191-214,553,595-605`

A porta manual já permite direcionar o pedido grande à pista 2:

```bash
ssh pista pede "$sha" --parallel 8
```

Exige a referência `refs/pista/$sha` publicada e conferência prévia da capacidade pelo `ping`. `bin/pista_roda.sh:55-61`, `bin/pista.sh:310-317`

Para certificação oficial de pouso, permanece exigida a passagem pelo `bin/suite.sh` da própria cópia. O uso manual como substituto desse rito é [nao verificado]. `bin/suite.sh:817-825`

## 5. Saldo da obra

| Item | O que ainda exige |
|---|---|
| G1 | Tratar `ProcessLookupError`, RED, controle e mutante; reinstalar `pista.sh` nas pistas por Ronald. `bin/pista.sh:44-66`, `bin/tests/test_pista_admissao.sh:1079-1108`, `app/docs/RELATO.md:2237` |
| Painéis | Conferir NOC e vercodex, consultas paralelas, prazos independentes e exibição de `sem resposta`. `app/docs/BACKLOG.md:2949` |
| Medida de duas horas | Repetir sob carga representativa nas duas pistas e registrar suites/hora, duração, estado, carga, memória e OOM. `app/docs/RELATO.md:2249,2281` |
| SEM-TRANSBORDO-VM | Conferir a incorporação da fatia. A cópia ainda contém o transbordo. `app/docs/PROMPTS.md:4070`, `bin/suite.sh:606` |

A recomendação é fechar a entrada da ampliação do cliente por peso e cumprir o saldo expresso do contrato. `CLAUDE.md:282-283`, `app/docs/BACKLOG.md:2949`

## 26/12 01:00 · sessao f4e9a2430bd3 · - · - · origem=Ronald (tmux)

Conferi os pontos do anexo em `app/ponto/turnos.py:1389`, `1474`, `1480`, `1482` e `1697`. Enviei o candidato de alteração, com `git apply --check` aprovado em leitura. Sua eficácia na frota permanece [nao verificado].

Os controles essenciais são:

- `test_pausa_deslocada.py:46-52` — preserva duas jornadas separadas por 12h ou 5h30.
- `test_pausa_deslocada.py:54-57` — exige uma saída posterior.
- `test_pausa_deslocada.py:59-66` — preserva o primeiro trecho fechado do col301.
- `test_o280_bateria_da_lei.py:3858-3877` — fixa o comportamento errado atual.
- `test_o280_bateria_da_lei.py:3879-3904` — contém a resposta correta já escrita como `expectedFailure`.

A inversão S-S seguida de E exige carimbar a pausa pela posição sem atribuir falsamente esse julgamento à ata, porque `_pares_marcados` rejeita normalmente o par de tipos iguais (`app/ponto/turnos.py:858-865`).

A preservação universal de duas jornadas genuínas com intervalo inferior a três horas depende de distinguir sua figura de uma jornada contínua. Essa distinção permanece [nao verificado].

## 26/12 00:59 · sessao 7e1a24c1623f · - · - · origem=Ronald (tmux)

**Item 3 permanece no saldo.** O lote 2 prova o desconto zero e os 500 minutos inteiros na lavra do motor. As rubricas do calculador são descartadas na asserção nominal. `app/ponto/tests/test_v3_pausa_l084.py:112-133`

- **Regra:** previsto 440, E10:00:07.385 e S18:20:57.797, trabalho de **500,8402 min**, desconto cadastral zero, pontualidade zero e Cadastro x Realidade. O par fechado contribui mesmo em turno aberto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:2920`
- **Porta:** aproveitar a montagem do lote 2, chamar `insumos_do_calculador`, `rubricas_por_dia` e `periodo.reler`. A partição do censo deve somar `relidos + abertos + sem_carimbo + sem_dia + efetivo_invertido + par_duplicado` e corresponder ao universo de períodos. Vizinho `app/ponto/tests/test_o280_bateria_da_lei.py:5453-5459`.
- **Defeito identificado por leitura:** sem batida posterior, a saída próxima da pausa mantém o turno aberto. O motor credita os pares fechados, mas o calculador recebe entrada sem saída efetiva, exclui o par da soma e não publica a rubrica do dia. Pino esperado para 500,8402 min no calculador, dono ESTRUTURA/V3-O280, com gêmeo verificando ausência da chave do dia e 500,8402 min lavrados pelo motor na mesma montagem. Execução e gêmeo [nao verificado]. `app/ponto/turnos.py:1172`, `app/ponto/motor_calculo_v2.py:2982`, `app/ponto/calculador/alimentacao.py:96`, `app/ponto/calculador/nucleo.py:118`, `app/ponto/calculador/alimentacao.py:569`
- **Partição:** `reler` pula o período aberto, registra `abertos=1, relidos=0, dias=0` e conserva seu trabalho previamente creditado. Cobrar a partição e o valor conservado. Mutantes que omitem o contador de abertos, perdem o crédito dos pares fechados ou aplicam a pausa cadastral indevidamente. `app/ponto/calculador/periodo.py:660`, `app/ponto/calculador/periodo.py:865`
- **Pergunta de lei:** a exceção nominal mantém 60 minutos de intra e limite de HE de 500, ou prevalece o corte geral de intra zero, deixando 60,8402 minutos excedentes contra o previsto de 440? Nesta segunda hipótese, a classificação do excedente como pendência também precisa de resposta, pois o cadastro não descreve o dia. `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:4175`, `app/docs/PROMPTS.md:4201`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:117`
- **Sonda:** col1023, `Batida` de 07/11 até a primeira marca posterior à saída de 06/11, com aprovação e dia da jornada. Essa informação decide se incide o fechamento da pausa sem volta. A fotografia nominal fornecida apresenta intra de 60 minutos, enquanto o ramo de crédito do período aberto transporta somente trabalhadas e fora da janela. O estado do pareador na fotografia está [nao verificado]. `app/ponto/turnos.py:1172`, `app/ponto/motor_calculo_v2.py:2928`

## 26/12 00:59 · sessao bbd3881e9094 · - · - · origem=Ronald (tmux)

**Item 4 — L-084 com turno efetivamente fechado.**

- **Regra:** caso sintético em 06/11/2026, 12x36 diurno, previsto 660, marcos 07–19, pausa fixa 12–13, não indenizável. E10:30/S15:30, ambas as pontas a 210 minutos dos marcos. São **300 minutos trabalhados, desconto cadastral zero, atraso zero, antecipada zero, HE zero, intra zero**, com Cadastro x Realidade publicado. L-084, L-031 e aval de 18/12. `app/docs/LEIS.md:79`, `:118`, `app/docs/PROMPTS.md:3996`, `:4175`, `:4201`.
- **Porta/montagem:** aproveitar os auxiliares de `test_v3_pausa_l084.py:29-68` e a cadeia de apuração de `:90-122`. Cobrar `turnos_do_colab` com saída real e `aberto=False`, `calcular_mes` com um período fechado, seguidos de partição, calculador e lavra. Conferir CxR com dia, horários reais e cadastrados. `app/ponto/turnos.py:1864`, `app/ponto/motor_calculo_v2.py:2376`, `:3148`.
- **Hoje:** a saída está a 150 minutos do marco intermediário mais próximo, fora da absorção de 90. O pareador fecha a S normal. O motor rejeita a pausa pré-assinalada quando a ata carece de bordas e calcula 300 minutos pela geometria. A pontualidade conserva ambos os marcos, acusa CxR e zera descontos. A intra não indeniza porque a duração não supera 360 minutos. `app/ponto/turnos.py:1363-1383`, `:1493-1500`, `app/ponto/motor_calculo_v2.py:2189-2198`, `:2376-2393`, `:2536-2565`, `:3196-3234`, `:3995-4006`. Resposta financeira prevista verde por leitura, execução [nao verificado].
- **Gêmeos:** E07/S19, desconto 60 e 660 trabalhados. Controle unilateral E07/S12/E13/S15:30, 450 trabalhados, 210 antecipados, atraso zero, CxR vazia. Mata a troca de `and` por `or`. O caso principal mata a retirada da L-084, que deixaria o teto da L-093 cobrar 360 minutos, além do desconto indevido de 60. `app/docs/LEIS.md:113`, `:118`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448-3452`.
- **Cobertura adicional:** F9c antigo cobra os 300 minutos e demais valores, mas não a condição `abertos=0`. Seu correspondente V3 cobra a quantidade de ocorrências no censo, sem provar fechamento físico. Lote 2 permite crédito de par em turno aberto explicitamente. `app/ponto/tests/test_o280_bateria_da_lei.py:3461-3466`, `:4107-4115`, `app/ponto/tests/test_v3_pausa_l084.py:125-128`. Item permanece.
- **Ressalva:** o juiz de realizado pode descontar a interseção fixa e devolver 240, pela leitura de `app/ponto/turnos.py:739-754`, `:764-778`. Se incluída essa asserção, documentar a divergência e medir o gêmeo antes do pino. Dono ESTRUTURA, juiz da pausa em dia L-084. `app/docs/LEIS.md:124`. Medição [nao verificado].
- **Sonda:** não há caso nominal fechado no dado fornecido [nao verificado]. O sintético basta para a cláusula. Caso nominal exigiria pessoa colNNN e `Batida`, `CelulaDia` com DNA/ata, `EscalaColaborador`, `TipoEscala`, `Empresa`, `DiaPago` e `DecisaoHE` em D±1 [nao verificado].

## 26/12 00:59 · sessao 3f8d51f4c9f8 · - · - · origem=Ronald (tmux)

Fila e diff enviados ao coordenador, com estas conclusões:

- A fila já recebe pedido financeiro durável, identificado por `pedido_recalculo`. O emissor exige célula existente para o dia representante da competência. `app/escala/models.py:2006-2028`, `app/ponto/portas/celula.py:1748-1768`.
- O consumidor toma trava exclusiva por schema, tenta até cinco vezes e roda por minuto. `app/chamados/reconciliador.py:1542-1588`, `app/config/crons.py:429`.
- O diff preserva a trava Empresa → Colaborador do cálculo original. Parte da contenção pode passar ao consumidor. `app/ponto/services/fechamento.py:2457-2476`.
- A medição distingue lavra completa, veto definitivo e lavra incompleta. O atraso deve ser contado após confirmação do commit. [nao verificado]
- Aplicação e execução do diff [nao verificado]. Nenhum arquivo foi alterado.

## 26/12 00:58 · sessao 620957885f3f · - · - · origem=Ronald (tmux)

Conferência concluída, somente leitura.

- **47 chamadas diretas** a `turnos_do_colab`, incluindo seis internas.
- **14 chamadas diretas** a `parear_turnos`, incluindo três internas.
- **4 chamadas diretas** a `papel_por_minuto_da_ata`, incluindo duas internas.

Censo detalhado encaminhado ao agente principal. Nenhuma chamada direta fora de `app/` encontrada no `rg` dos arquivos Python.

O juiz da competência exportada é `competencia_entregue`, em `app/folha/export.py:670-710`, declarado em `app/core/juizes.py:353`.

A medida precisa comparar o gravado, os dois recálculos e o TXT vigente. `app/folha/models.py:116`, `app/ponto/services/fechamento.py:654-705`, `app/folha/services/vigia_txt.py:120-188`. A situação real das exportações permanece [nao verificado].

## 26/12 00:58 · sessao c0e7174c7af2 · - · - · origem=Ronald (tmux)

### Sonda da medida

- A porta real é `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True, retornar_objeto=True, coletar_furos=furos, propagar_falha=True, agora=agora)`. Retorna `{colaborador_id: FechamentoMensal}`. `calcular_devido=True` garante a derivação mesmo em competências guardadas. `app/ponto/services/fechamento.py:654-693,755-825,1389-1395,1631`.
- O universo é `universo_da_competencia(mes, ano, empresa_id)`, `app/ponto/services/fechamento.py:511-573`.
- O exportado se verifica por `competencia_entregue(empresa_id, mes, ano, registro=True)`, que devolve o TXT vigente. `app/folha/export.py:670-704`.
- Comparar o fechamento gravado, os dois recálculos e o TXT efetivamente entregue. `agregar_export_dominio(ed.conteudo.splitlines())` agrega matrícula e código de rubrica. `app/folha/export.py:310-320`, `app/folha/models.py:105-116`.
- As rubricas de horas saem de `eventos_do_fechamento_da_competencia(fech)` e `_rubricas_map(empresa)`. `app/folha/export.py:388-477,1156-1164`. No TXT, cada unidade de hora centesimal representa 0,6 minuto. As rubricas de dias permanecem contagens. `app/folha/export.py:34-46`.
- Capturar a resposta diária interceptando `apurar_por_fatia`, cujo resultado contém `periodos`, `periodos_ft` e `dia_da_jornada[id(periodo)]`. `app/ponto/services/fechamento.py:419-448,1007-1011`, `app/ponto/motor_calculo_v2.py:208-274,297-320`. A conta mensal também incorpora órfãos e créditos após a fatia. `app/ponto/services/fechamento.py:1266-1289`.
- Fazer a comparação em uma transação PostgreSQL `REPEATABLE READ, READ ONLY`, verificando papel `leitor` e esquema `juliani`, e garantindo rollback no `finally`. A cópia descartável pode conter `ponto/turnos_antes.py` com o original e `ponto/turnos.py` com o candidato. Trocar temporariamente os atributos `__code__`, `__defaults__` e `__kwdefaults__` das funções alteradas preserva as referências importadas. Teste em execução [nao verificado].
- `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>` monta o código somente leitura e chama o shell Django. `bin/sonda_leitura.sh:227-241`. O wrapper registra a trilha operacional em arquivo e administra a role de leitura. `bin/sonda_leitura.sh:28-29,160,246-250`.

O workspace disponível carece de `.git`. A identificação Git do HEAD permanece [nao verificado]. Nenhuma escrita ou consulta ao banco foi feita nesta leitura.

## 26/12 00:57 · sessao d507cacd2bef · - · - · origem=Ronald (tmux)

O banco lateral pode ser clonado de `sombra` com `createdb -T`, dentro de `sombra_db`. Use uma base imutável com nome `juliani_ref_*` e um clone novo para cada rodada, mantendo a trava real de `logs/sombra.lock`. (`bin/sombra_db.sh:39-49`, `bin/sombra_trava.sh:15-39`).

O tamanho histórico da sombra é 1,2 GB. Base e rodada simultâneas exigiriam aproximadamente 2,4 GB adicionais, além de WAL e margem operacional. Tamanho e tempo atuais [nao verificado]. (`bin/recursos.sh:71-79`).

O isolamento literal do runner com `--network none` pode usar somente o socket Unix de `sombra_db`, montado como somente leitura. A montagem pelo `/proc` precisa ser provada previamente pela sessão [nao verificado]. A identificação do banco e do cluster deve ser conferida em cada conexão.

A receita exata, as guardas, os comandos de criação/remoção e os critérios de saneamento foram encaminhados ao agente principal. Nenhum arquivo foi criado ou alterado.

## 26/12 00:57 · sessao 227731e25be5 · - · - · origem=Ronald (tmux)

S2 permanece no lote 3. A cobertura anterior comprova a publicação dos intervalos dos períodos e a soma de outras rubricas, mas falta a intra indenizada mista pela porta do calculador. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:152`, `app/ponto/tests/test_dia_pago_soma.py:271`.

- **Regra:** caso sintético de 06/11/2026, normal 07–14 com pausa de 60 ou 20 minutos, mais FT 15–22 sem pausa. Gabaritos de **60 e 100 minutos**, respectivamente. `app/docs/PROMPTS.md:299`, `app/docs/LEIS.md:80`
- **Porta:** `insumos_do_calculador` → `rubricas_por_dia`, com a partição FT explicitada após classificação, vigente na competência 11. `app/folha/export.py:385`, `app/ponto/services/fechamento.py:1524`
- **Resposta atual prevista pela leitura:** 0/0 de intra. A partição não transporta essa rubrica e o núcleo contabiliza o vão entre períodos na pausa agregada. Medição dos gêmeos [nao verificado]. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:135`, `app/ponto/calculador/regras.py:885`
- **Pinos:** dois `expectedFailure`, dono ESTRUTURA — V3/O280. Gêmeos na mesma montagem, cobrando também trabalho normal de 360/400 minutos e FT de 420 minutos. `app/docs/LEIS.md:124`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230`
- **Arquivo novo:** `app/ponto/tests/test_v3_intra_dia_misto.py`, com os moldes e campos encaminhados ao agente principal.
- **Mutantes:** perder a intra FT, sobrescrever a intra normal pela FT e tratar o vão entre jornadas como descanso intrajornada. `app/ponto/calculador/regras.py:885`, `app/ponto/calculador/nucleo.py:135`
- **Sonda:** identidade e data reais de S2 [nao verificado]. A montagem sintética basta para comprovar a composição pós-classificação, conforme o registro dos casos pendentes. `app/docs/BACKLOG.md:1781`

Nenhuma pergunta de lei nova para S2. A questão do teto L-093 no dia misto permanece fora deste caso. `app/docs/PROMPTS.md:4215`.

## 26/12 00:57 · sessao f956b663c059 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal.

**Risco confirmado:** a defasagem alcança decisões e gravações. A aprovação em lote e o carimbo automático da exportação consultam o fechamento gravado. A conferência da exportação também grava resultados derivados de `FechamentoMensal` e `DiaPago`. `app/ponto/views.py:1298,1324,1390` · `app/folha/views.py:207,237` · `app/folha/porta_export.py:804,817-831`

O holerite publicado e o PDF do TXT já gravado têm fontes próprias. `app/holerite/views.py:1226,1396` · `app/folha/pdf_export.py:54-82`

A cobertura de comandos manuais e usos dinâmicos permanece [nao verificado].

## 26/12 00:57 · sessao 0de444a05614 · PERGUNTA-CHEGOU-E-VIU · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: confirmar estado da 0062 e abrir o RED dos dois pontos | onde: app/docs/CORTES.md:1996

## DIVERGENCIA

Nenhuma incompatibilidade incontornável entre o novo aval e as regras vivas encontradas. O item (2) precisa preservar a garantia de que uma resposta cuja montagem falhou não conta como exibida. (`app/docs/CORTES.md:1994-1996`)

## OBSERVACAO

**1. Item (1) — `db_constraint=False` é admissível.**

A catraca exige que a aquisição das travas das quatro entidades passe por `trava_na_ordem`. Retirar a aquisição da trava satisfaz essa regra sem abrir exceção. (`app/chamados/tests/test_e1_v7_catracas.py:5-7`)

- Não encontrei precedente de `db_constraint=False` no código pesquisado. [nao verificado]
- Existe exigência expressa de chaves estrangeiras físicas na migration da competência paga, restrita aos três campos daquele modelo. (`app/folha/migrations/0014_competenciapagaforadosistema.py:40-45`)
- O leitor de esquema da sombra compara colunas, tipos, migrations e completude. Ele não compara restrições referenciais. (`bin/sombra.sh:411-425`)
- As rotinas de dump e restauração utilizam `pg_dump` e `pg_restore` sem exigir uma FK específica. (`scripts/backup_tenant.sh:10-12`, `scripts/restore_tenant.sh:8`)

**2. A sombra exige uma inscrição adicional.**

A coluna `chamados_perguntanoaparelho.pergunta_id` casa com o padrão `pergunta`. O selo recusa qualquer coluna correspondente que esteja fora do inventário, inclusive quando a tabela está vazia. (`bin/sombra_regras_pessoais.py:163-167`, `bin/sombra_selo_pessoal.py:30-36`)

A saída é inscrevê-la em `ISENTOS`, como referência à pergunta. Há precedente para `chamados_decisaopergunta.pergunta_id`. (`bin/sombra_regras_pessoais.py:235`)

O BACKLOG já registra que a linha de `bin/` ficou a cargo da sessão por decisão do Ronald. Portanto, essa obrigação está contemplada no registro da obra. (`app/docs/BACKLOG.md:3054`)

**3. Censo do apagar junto.**

| Caminho | Resultado |
|---|---|
| Exclusão pelo ORM, inclusive `QuerySet.delete()` | `on_delete=CASCADE` permanece aplicável com `db_constraint=False`. A execução precisa ser certificada no novo modelo. (`anexo x_4`, campo `pergunta`) |
| Remoção de motivo em produção | A pergunta é retratada, preservando a linha. (`app/chamados/models.py:2546`) |
| Pergunta com decisão | A decisão protege a pergunta contra exclusão. (`app/chamados/models.py:4824`, `:4852`) |
| Exclusão pelo Django Admin do colaborador | O cadastro utiliza `SoLeitura`, que recusa exclusão. (`app/colaboradores/admin.py:48`, `app/core/admin.py:65`) |
| `_raw_delete` ou SQL cru dirigido à pergunta | Nenhum produtor encontrado na pesquisa da cópia. [nao verificado] |
| Restauração integral | O ensaio trunca todas as tabelas do schema e restaura o dump. (`scripts/drill_restore.sh:40-48`, `:65-66`) |
| Sombra incremental | Não inclui chamados nem perguntas. (`bin/sombra_incremental.sh:4-6`, `:34-39`) |

Há exclusões por queryset nas suítes existentes. Exemplos em `app/chamados/tests/test_avisos.py:164`, `app/chamados/tests/test_e1_v15d.py:138` e `app/ponto/tests/test_bateria_lavratura.py:1159`.

O RED deve incluir também a exclusão por queryset. Sem FK física, uma futura exclusão concorrente com a inserção poderia deixar uma linha órfã. A presença desse caminho concorrente em produção é [nao verificado].

**4. Espera na pergunta e concorrência.**

Retirados o `select_for_update` e a FK física, a leitura ordinária da pergunta e a escrita na tabela nova deixam de solicitar a trava de linha da pergunta pelo mecanismo identificado no serviço. (`anexo x_3`, `_gravar_a_primeira_vez`, `anexo x_4`, campo `pergunta`)

A unicidade da `OneToOneField` permanece. Dois aparelhos disputando a mesma chave podem esperar pela gravação na tabela nova. O `ignore_conflicts=True` e a atualização condicionada por `viu_em__isnull=True` preservam a linha vencedora e a primeira hora. (`anexo x_3`, `_gravar_a_primeira_vez`)

A ausência de deadlock e a gravação imediata pelas duas rotas ainda precisam do RED concorrente com conexões reais. [nao verificado]

**5. Catracas — a cura proposta cabe sem allowlist.**

| Regra | Conferência estática |
|---|---|
| A — trava única | Retirada a aquisição, desaparece a ocorrência. (`test_e1_v7_catracas.py:119-134`) |
| B — seleção canônica | O serviço não seleciona canônica de fato. (`test_e1_v7_catracas.py:208-252`) |
| C — escrita do backfill | A catraca examina dois arquivos determinados. (`test_e1_v7_catracas.py:254-261`) |
| D — retratação | O serviço não carimba duplicata nem retrata perguntas. (`test_e1_v7_catracas.py:309-339`) |
| A2 — escrita anterior à trava | Examina métodos de `DisputaSupervisao`. (`test_e1_v7_catracas.py:357-383`) |

Todas as referências da tabela pertencem a `app/chamados/tests/`. O verde efetivo dos testes permanece [nao verificado]. [nao verificado]

**6. Item (2) — retorno direto.**

Os dois contratos exigem literalmente um `return Response({...})`, contendo a chave `perguntas` derivada da seleção única. (`app/chamados/tests/test_contract_pergunta_viva.py:66-76`, `app/chamados/tests/test_pergunta_no_app.py:69-79`)

O terceiro arquivo executa esses mesmos contratos e seus mutantes. (`app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:117-143`)

A gravação seguida de um retorno direto desprotegido faria falhar o teste `test_resposta_que_nao_saiu_nao_conta`, fornecido no anexo x_6. A própria montagem do dicionário pode falhar ao executar `_item`. (`app/api/views.py:2540-2550`)

O menor arranjo compatível com a prova existente é conservar a gravação e o `return Response({...})` dentro de uma fronteira de rollback comum, somente quando houver perguntas, preservando o savepoint próprio do serviço. Uma exceção na montagem da resposta precisa desfazer a hora gravada.

Também é necessário demonstrar que falhas da nova fronteira transacional permanecem isoladas da resposta, conforme a obrigação original. (`app/docs/CORTES.md:1996`)

**7. QUEM, teto, pouso, Proibido e Pronto.** [nao verificado]

- **QUEM:** a dispensa da sessão é expressa e termina em 26/12 às 18:58. (`app/docs/CORTES.md:1761-1762`, `:1998`)
- **Teto:** o novo corte fixa um limite adicional explícito. A regra da casa exige apetite escrito. (`CLAUDE.md:277-281`)
- **Pouso:** a antecipação está autorizada pelo próprio corte. Seguem exigíveis a árvore certificada e o merge com deploy no mesmo ato. (`.claude/skills/raias-e-pouso/SKILL.md:41-48`)
- **Proibido:** preservar os selos é coerente com a catraca de zero exceções. (`app/chamados/tests/test_e1_v7_catracas.py:1-7`)
- **Pronto:** permanecem a volta intermediária, a inteira, os mutantes, a leitura final independente e o `APROVA-DIFF` da migration. (`CLAUDE.md:150-154`, `:176-178`, `.claude/skills/codex-e-agentes/SKILL.md:29-34`)

A dispensa do recibo de conferência do aval original não dispensa o `APROVA-DIFF` do pouso. (`app/docs/CORTES.md:2002`, `.claude/skills/codex-e-agentes/SKILL.md:29-34`)

**8. PROCUREI e OMITI.**

Convém complementar a lista com:

- `FIO-E1-CLASSE-NA-CATRACA`, pela regra de aquisição das travas. (`app/chamados/tests/test_e1_v7_catracas.py:1-7`)
- `SOMBRA-MASCARA-2`, pelo inventário obrigatório da coluna nova. (`bin/sombra.sh:394-401`)
- `CENTRAL-DE-ACAO-MAPA-DA-TROCA-2512-2325`, cuja etapa 3 depende expressamente desta obra no ar. (`app/docs/CORTES.md:2014`)

Nenhum desses três impede a cura proposta. A etapa posterior da Central continua registrada. (`app/docs/CORTES.md:2017-2018`)

**9. Obrigação anterior ainda visível no diff.**

O aval original determina: “A rota importa o servico dentro da funcao”. (`app/docs/CORTES.md:1996`)

O anexo x_6 mostra imports no topo de `app/api/views.py`, `app/api/views_core.py`, `app/core/views.py` e `app/chamados/views.py`. É uma desconformidade da implementação anterior que merece conferência na volta. O texto do novo aval não manda infringir essa obrigação.

## NAO VERIFICADO

- Aplicação da migration 0062 em produção ou na sombra. A cópia termina na 0061, o que não certifica o estado dos bancos. (`app/chamados/migrations/0061_via_desligamento.py:5`)
- Resultado da medição exigida para decidir se `/api/disputa/perguntas/` grava chegou ou viu. (`app/docs/CORTES.md:1994`)
- Causa das 28 falhas e dos 1327 erros. [nao verificado]
- Inclusão efetiva da coluna no inventário da sombra na cópia candidata. [nao verificado]
- Resultado dos testes concorrentes, inteira e leitura final. [nao verificado] [nao verificado]

**Conclusão:** o aval pode seguir para a volta. O verde desta conferência é do desenho autorizado, condicionado à preservação das provas e dos portões vigentes. (`CLAUDE.md:167-178`) [nao verificado]

## 26/12 00:55 · sessao c5f0141195a8 · PISTA-PESO · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: medir a espera evitavel antes de abrir o pouso B | onde: bin/suite.sh:514

## 1. Escolha da pista hoje

O cliente `_rp_estima` funciona assim:

- Consulta `ping` e `estado`, cada um com prazo de 30 segundos. `bin/suite.sh:496-505`
- Conta pedidos rodando e na fila. Se a soma for menor que dois, declara vaga imediata. `bin/suite.sh:506-517`
- Caso contrário, calcula a espera pela fórmula `(restante em voo + fila × duração máxima) / 2`. Usa até cinco recibos terminados. `bin/suite.sh:519-547`
- Prefere `pista3`, depois `pista`. Sem vaga imediata, escolhe a menor estimativa admissível. `bin/suite.sh:551-606`

**O erro do F3 é procedente.** O servidor novo admite por peso, enquanto o cliente continua contando dois pedidos como capacidade. `bin/pista.sh:178-186`, `bin/suite.sh:514-517`, `x_1_laudo_pouso.md:41`

Exemplo deduzido da regra:

| Pista | Núcleos | Peso em voo | Novo pedido | Cabe? |
|---|---:|---:|---:|---|
| pista3 | 10 | 8 | 8 | Não |
| pista 2 | 16 | 0 | 8 | Sim |

Hoje o cliente pode escolher a pista3 e esperar pela inteira anterior. O servidor impede que o peso ultrapasse dez núcleos. `bin/suite.sh:514-517,595-599`, `bin/pista.sh:178-186`

## 2. Menor mudança no cliente e G1

### Cliente

O servidor já publica os campos necessários no `ping`. `bin/pista.sh:310-315`

```text
nucleos=N peso_voo=V peso_fila=F
```

Proposta de mudança em `_rp_estima`:

- Peso do pedido = `${PARALELO_DADO:-8}`. O default remoto é oito, embora o default local seja quatro. `bin/suite.sh:191,204,665`, `bin/pista.sh:135-141`
- Pista elegível quando `peso <= nucleos`. `bin/pista.sh:149-150`
- Vaga imediata quando `peso_fila == 0` e `peso_voo + peso <= nucleos`. A fila tem precedência pela ordem de chegada. `bin/pista.sh:178-186`
- Campos ausentes, inválidos ou duplicados exigem diagnóstico de leitura inconclusiva. Proposta baseada no formato de `bin/pista.sh:313-314`.
- Aplicar a mesma conta na primeira escolha e na tentativa da outra pista. `bin/suite.sh:596,641`

Para duas pistas ocupadas, proponho conservar o histórico de duração e estimar:

\[
T=\frac{V\times R+F\times D}{N}
\]

`R` seria o maior tempo restante estimado dos pedidos em voo e `D` a duração máxima histórica já calculada. É uma aproximação para ordenar pistas. O `estado` não informa o peso individual dos pedidos, portanto uma previsão exata da admissão FIFO exigiria informação adicional. `bin/suite.sh:519-547`, `bin/pista.sh:189-216`

### Dependência encontrada

O BACKLOG determina que B nasça sobre a fatia SEM-TRANSBORDO-VM. Entretanto, nesta cópia, a ausência de estimativa admissível ainda encaminha pedidos à VM. `app/docs/BACKLOG.md:2949`, `bin/suite.sh:547,606`

O corte dessa fatia determina que recortes e pre-opus esperem na pista viva, inclusive com fila cheia ou sem medida. `app/docs/PROMPTS.md:4070`, `app/docs/RELATO.md:940-945`

A incorporação da fatia deve ser conferida antes da construção de B. Sua situação fora desta cópia é [nao verificado].

### G1

Em `le()`, tratar também `ProcessLookupError` resolve o caso descrito pelo laudo d717. Uma leitura de `/proc/<pid>/stat` pode perder o processo durante a leitura. `bin/pista.sh:44-48,57-66`

Hoje a exceção pode derrubar o diagnóstico inteiro com rc 71. `bin/pista.sh:201-204,336-338`

A resposta correta é dono ausente, mantendo a reserva contabilizada.

**O cliente por peso pode pousar sem ação do Ronald. O G1 em produção exige nova instalação de `pista.sh` nas duas pistas.** Essa necessidade já está registrada na decisão de 24/12. `app/docs/RELATO.md:2237`

O fecho integral da obra depende dessa instalação. `app/docs/BACKLOG.md:2949`

## 3. Painéis

O contrato dos dois painéis exige:

- Consultar `pista3` e `pista` simultaneamente.
- Aplicar prazo independente à consulta de cada pista.
- Mostrar `sem resposta` para timeout, falha ou leitura inconclusiva.
- Mostrar zero somente quando a própria pista responder com zero.
- Se exibirem ocupação, usar peso em voo, capacidade e peso da fila. `app/docs/BACKLOG.md:2949`, `bin/pista.sh:310-315`

A construção pertence ao Code da sessão, com cópia da versão anterior de cada painel. `x_3_medida.txt:16483`

O `vercodex.py` já recebeu uma versão com consultas simultâneas e prazo de 35 segundos em 18/12. `x_3_medida.txt:16516`

Estado atual dos dois arquivos, implementação do NOC e permanência dessa cura no vercodex: [nao verificado].

## 4. Fecho de arquivos e pétrea

A classificação é literal pelo `JUIZ-FECHADA`, inclusive para selos que mencionem algum dos doze arquivos da lista. `bin/codex_pergunta.sh:338-359`

| Arquivo | Pétrea | Construtor |
|---|---|---|
| `bin/suite.sh` | Não | Codex |
| `bin/pista.sh` | Não | Codex |
| `bin/tests/test_pista_admissao.sh` | Não | Codex |
| `bin/tests/test_suite_rota_pista.sh` | Sim | Codex |
| `bin/tests/test_acorda.sh` | Sim | Codex |
| `bin/tests/test_suite_pouso_na_pista.sh` | Não | Codex |
| `bin/tests/test_suite_pista_c16.sh` | Não | Codex |
| `bin/pista_certifica.sh` | Sim | Codex, se necessário |
| `.claude/skills/suite-e-pistas/SKILL.md` | Sim | Codex |
| `bin/tests/claude_md_linhas.ref` | Não | Codex |

Fundamento: `CLAUDE.md:344-358`, `bin/codex_pergunta.sh:345-358`, `bin/tests/test_suite_rota_pista.sh:44`, `bin/tests/test_acorda.sh:60-61`, `bin/tests/test_suite_pouso_na_pista.sh:111`, `bin/tests/test_suite_pista_c16.sh:16`.

O certificador já é independente do host e recebe o log e o recibo colhidos pelo cliente. Pode ficar fora do diff. `bin/pista_certifica.sh:2-25`, `bin/suite.sh:792`

### Selos atingidos

| Selo | Ponto atingido |
|---|---|
| `test_suite_rota_pista.sh` | Dois pings antigos e cenários de duas vagas. Linhas 59, 477-488, 655-663. |
| `test_suite_pouso_na_pista.sh` | Ping antigo e cálculo de fila. Linhas 229-244, 710-733. |
| `test_suite_pista_c16.sh` | Ping antigo, amostras históricas e fronteira de tempo. Linhas 89-107, 213-231. |
| `test_acorda.sh` | Ping simulado antigo. Linha 386. |
| `test_pista_admissao.sh` | Chamada direta de `_rp_estima` e casos 17 e 24. Linhas 845-869, 1079-1108. |
| `test_claude_md_regras_preservadas.sh` | Alteração da documentação operativa, caso incorporada a SEM-TRANSBORDO-VM. Linhas 118-138. |

Os quatro primeiros simulam pings sem os campos de peso. Precisam representar estados fisicamente coerentes com o servidor novo.

O diff que tocar a pétrea exige MÃO ÚNICA e opus final com `APROVA-DIFF`. `CLAUDE.md:352-358`

Execução e resultado efetivo dos selos: [nao verificado].

## 5. RED e mutantes propostos

Casos a escrever antes da cura, derivados da regra de admissão de `bin/pista.sh:178-186` e da escolha de `bin/suite.sh:496-606`.

| RED | Resposta certa | Mutante |
|---|---|---|
| Pista3 com 8/10, pedido 8, pista 2 vazia | Escolhe pista 2 | Restaurar contagem de dois pedidos |
| Pista3 com 8/10, pedido 2 | Escolhe pista3 | Usar sempre peso 8 |
| Pista3 com 3 pedidos de peso 2, novo peso 2 | Há vaga | Contar quantidade de pedidos |
| Peso em voo mais pedido igual à capacidade | Há vaga, sem fila anterior | Trocar `<=` por `<` |
| Pedido anterior na fila | Respeitar a fila | Ignorar `peso_fila` |
| Peso pedido superior à capacidade | Pista inelegível | Omitir a comparação de capacidade |
| Ping sem peso, inválido ou duplicado | Leitura inconclusiva | Converter peso ausente em zero |
| Duas pistas ocupadas | Menor estimativa ponderada | Restaurar divisor fixo 2 |
| Pedido sem `--parallel` | Estimar peso 8 | Usar default local 4 |
| Primeira pista recusa pedido sem id | Reavaliar outra pista por peso | Restaurar estimativa antiga na segunda tentativa |

Controles de regressão obrigatórios:

- Pouso certificado e vermelho real sem repetição. `bin/suite.sh:791-805`
- Recibo ambíguo descartado na estimação. `bin/suite.sh:522-539`
- Recusa de rota do pouso continua rc 71. `bin/suite.sh:401-409`
- Quando incorporada a SEM-TRANSBORDO-VM, recorte com pista viva e fila cheia espera na pista. `app/docs/PROMPTS.md:4070`

**G1 RED.** Injetar `ProcessLookupError` somente na leitura do `stat` de um executor. O diagnóstico deve retornar dono ausente, sem publicar rc nem liberar peso. Controle com executor vivo deve reconhecê-lo como vivo. Mutante remove o tratamento de `ProcessLookupError`. `bin/pista.sh:44-66,99-101,201-206`, modelo de injeção em `bin/tests/test_pista_admissao.sh:1079-1108`.

**Painéis RED.** Uma pista responde e a outra excede o prazo. A primeira aparece com seus números e a segunda como `sem resposta`. Mutantes serializam as consultas, compartilham o prazo ou substituem a falha por zero. `app/docs/BACKLOG.md:2949`

## 6. ENTRADA-DE-OBRA

Pelo rito de `CLAUDE.md:255-283`:

1. **Já faz?** A admissão por peso já existe. A seleção do cliente ainda usa a regra antiga. `bin/pista.sh:178-186`, `bin/suite.sh:514-517`
2. **Quanto afeta?** É perda de tempo de fábrica. Quantidade de pedidos mal direcionados e minutos perdidos em produção: [nao verificado].
3. **Cabe em saída existente?** Sim. Se a perda for pequena, registrar no RELATO e fechar a entrada de B como construção adicional. `CLAUDE.md:270-272,282-283`
4. **Depende de juiz em obra?** O B depende da fatia SEM-TRANSBORDO-VM, da própria PISTA-PESO. `app/docs/BACKLOG.md:2949`
5. **Apetite.** Proponho uma volta de construção e uma volta de cura, teto de **duas voltas**. A proposta segue o mecanismo de teto de `CLAUDE.md:277-283`.

### Medir a perda antes de construir

Para cada pedido após 24/12, recuperar:

- Peso e ordem gravados na pasta do pedido. `bin/pista.sh:160-165`
- Hora do início da reserva. `bin/pista.sh:186`
- Hora de publicação do término e rc. `bin/pista.sh:123-129`
- Host escolhido, id e sha da linha `ROTA PISTA`. `bin/suite.sh:678`

Calcular a espera entre chegada e início. Cruzar a chegada com os intervalos de ocupação da outra pista e verificar se ela tinha capacidade e fila compatíveis com o pedido.

O id pode avançar segundos em caso de colisão. A ordem usa `time_ns`, com incremento para manter monotonicidade. Logo, a hora codificada no id isoladamente é uma aproximação. `bin/pista.sh:151-165`

Registrar número de escolhas erradas, espera evitável total, média e máximo em minutos. O histórico está distribuído entre `runs` e `runs_antigos`. `bin/pista.sh:20-21,78-82,113-120`

**Perda atual medida: [nao verificado].** Os anexos não fornecem os registros individuais necessários.

Como critério técnico proposto, se a amostra carregada mostrar perda desprezível diante do custo de outra volta, registrar e fechar o escopo adicional do cliente. Os itens expressos do corte ficam sujeitos ao seu PRONTO. `CLAUDE.md:270-283`, `app/docs/BACKLOG.md:2949`

## 7. Medida de duas horas

O registro de 24/12 aponta:

- 120 pings e 39 sondas por pista.
- Zero falhas e zero OOM.
- Pistas vazias de 12:00 a 13:14.

`app/docs/RELATO.md:2281`

A medida iniciou às 11:19:46, com ping por minuto e carga e memória a cada dez minutos. `app/docs/RELATO.md:2249`

A repetição deve utilizar o coletor original de `logs/PISTA-PESO/medida_2h_2412`, em nova janela de duas horas com demanda nas duas pistas. O comando literal daquele coletor está [nao verificado]. O texto fornecido e a cópia registram sua execução, mas não trazem a linha de lançamento. `app/docs/RELATO.md:2249,2281`

Cabe à sessão recuperar o comando original e repetir a coleta, preservando os resultados anteriores.

A janela começa a valer quando as duas pistas estiverem efetivamente sob carga representativa. A hora concreta é [nao verificado].

O fecho deve comparar, por pista, suites/hora, duração média, tempo de `estado`, carga, memória e OOM. `app/docs/BACKLOG.md:2949`, `app/docs/RELATO.md:2281`

---

## Pedido ao construtor

**ARQUIVOS**

`bin/suite.sh`, `bin/pista.sh`, `bin/tests/test_pista_admissao.sh`, `bin/tests/test_suite_rota_pista.sh`, `bin/tests/test_suite_pouso_na_pista.sh`, `bin/tests/test_suite_pista_c16.sh`, `bin/tests/test_acorda.sh`. Se incorporada a SEM-TRANSBORDO-VM, incluir a skill `suite-e-pistas` e sua referência de linhas. Fundamento em `bin/suite.sh:496-606,641`, `bin/pista.sh:44-48`, `app/docs/BACKLOG.md:2949`.

**DECISOES**

- Usar os pesos publicados pelo servidor. [nao verificado]
- Conservar a admissão FIFO como autoridade.
- Conferir a dependência SEM-TRANSBORDO-VM.
- Curar G1 no servidor versionado e entregar o bloco de instalação ao Ronald.
- Teto proposto de duas voltas.

`bin/pista.sh:178-186,310-315`, `app/docs/PROMPTS.md:4070`, `app/docs/RELATO.md:2237`, `CLAUDE.md:277-283`

**LEITORES**

`_rp_estima`, `_rota_pista`, `_rp_executa`, `pista_certifica.sh`, selos de rota, ACORDA e os dois painéis. `bin/suite.sh:496,551,660,792`, `bin/tests/test_acorda.sh:386`, `app/docs/BACKLOG.md:2949`

**ESCRITORES**

- `pista.sh` grava peso, ordem e início e publica a medida. `bin/pista.sh:160-165,178-186,310-315`
- `pista_roda.sh` publica resumo e término pelo escritor compartilhado. `bin/pista_roda.sh:135-140`
- Codex constrói os arquivos autorizados da cópia. Code mantém os painéis. Ronald instala a porta corrigida. `CLAUDE.md:329-358`, `x_3_medida.txt:16483`, `app/docs/RELATO.md:2237`

**PERGUNTAS DE LEI**

Nenhuma lacuna de lei identificada. A fórmula de estimativa e o teto proposto são decisões técnicas registráveis pela PARADA 5. `CLAUDE.md:203-205,235-239`

**CASO-DE-ORIGEM**

`pista3, F3 do laudo de 23/12, inteira de peso 8 em voo sobre 10 núcleos, novo pedido de peso 8 e pista 2 livre -> cliente escolhe pista 2.` `x_1_laudo_pouso.md:41`, `bin/pista.sh:178-186`, `bin/suite.sh:514-517`

Nenhum arquivo foi alterado. Nenhum selo, suite, SSH ou sonda foi executado. [nao verificado]

## 26/12 00:55 · sessao 5a0fedf1cc60 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: colher Haiku e respeitar precedencia da PISTA-PESO | onde: app/docs/BACKLOG.md:2949

## DIVERGENCIA

Nenhuma confirmada. O aval contém cortes expressos de conduta e limita DIA e PILHA à investigação, preservando a decisão posterior sobre construção. (`CLAUDE.md:209-214`, `app/docs/CORTES.md:1614-1615`).

## OBSERVACAO

**1. Itens (1) e (2) — retorno do Codex.**

Compatíveis com as dispensas encontradas.

- O CODEX-NO-FIM-V2-2412-0205 determina no item (5) que, com o Codex de volta, leitura e verificação retornam a ele no mesmo turno, preservando os laudos entregues pelo opus. (`app/docs/CORTES.md:1707`)
- O PAINEL-GESTAO-DE-CAMPO permite aproveitar no pouso o que foi certificado dentro do prazo. O novo aval amplia expressamente essa condição para as provas em curso das três obras nomeadas. (`app/docs/CORTES.md:1761-1762`)
- FOLHA-GESTAO, SUPERVISORES e CHEGOU-E-VIU realmente herdaram essas dispensas. (`app/docs/CORTES.md:1959`, `:1980`, `:1998`)
- Registrar também a linha do retorno bem-sucedido no RELATO, exigida pelo aval anterior. (`app/docs/CORTES.md:1709`)

**2. Item (3) — ordem e vagas.**

Cabe na ordem vigente. O marcador continua sendo ORDEM-VIVA-1912-1012, com os três tempos registrados em `app/docs/BACKLOG.md:8-9`.

A **PISTA-PESO tem precedência sobre a DIA**. Sua linha registra trabalho restante no pouso B, no G1 e nos painéis, esperando o retorno do Codex. (`app/docs/BACKLOG.md:2949`)

A precedência também consta do corte original, que manda essas obras pegarem a primeira vaga com passo andável. (`app/docs/CORTES.md:937`)

A disposição do aval deve ser executada depois das prioridades vigentes, preservando as vagas das obras em voo e a exclusividade da VM durante baterias de host. A dispensa dessa exclusividade caducou. (`app/docs/CORTES.md:1453`, `app/docs/PROMPTS.md:4193`, `.claude/skills/fila-e-dossie/SKILL.md:35`)

O dial da cópia registra **2 vagas construtoras**. (`bin/codex_vagas.conf:1`)

**3. Item (4) — contrato da DIA.**

Cabe nas regras, sob o escopo literal da medida.

- A origem da cura deve ser o juiz existente. O DIA-TABELA já autorizava calcular minutos em memória, sem gravação, em cópia descartável. (`app/docs/CORTES.md:1606-1607`)
- A porta de sonda admite código de uma cópia com banco e permissões de leitura preservados. (`bin/sonda_leitura.sh:225-237`)
- Continuam valendo a restrição do motor e a proibição de juiz novo. (`CLAUDE.md:74-76`, `:123`, `app/docs/CORTES.md:1614`)
- O contrato deve responder também à estratificação por causa, com falsos positivos e negativos zerados, conforme FOLHA-ESTRATIFICA. Essa regra permanece viva. (`CLAUDE.md:264-269`, `app/docs/CORTES.md:858`)
- Os 14 casos de juiz errado correspondem a **5 pessoas**, segundo o RELATO. A aplicação do limite de 10 exige medir também os demais casos pertinentes e verificar se houve dinheiro errado exportado. (`app/docs/RELATO.md:2215-2222`, `app/docs/CORTES.md:851`)

**4. Item (5) — medida da PILHA.**

O commit real no banco lateral é compatível com uma medida isolada da função real. O cálculo mensal atualmente usa `on_commit`, justamente o comportamento que precisa ser medido. (`app/ponto/services/fechamento.py:2428-2430`, `app/docs/BACKLOG.md:826`)

Cuidados obrigatórios:

- Banco descartável `juliani_ref_*`, dentro de `sombra_db`, separado do banco do ensaio diário.
- Contagem antes e depois, começando por um caso.
- Settings de sombra, isolamento de rede e vCPU de teste 4–7. [nao verificado]

(`CLAUDE.md:158-159`, `.claude/skills/infra-operacional/SKILL.md:14-16`)

A medida pode chamar a função real diretamente. Caso utilize smoke HTTP, permanece a exigência de `atomic()` com `raise`. Para realizar commits reais especificamente nesse smoke, é necessária dispensa expressa dessa condição. (`app/docs/LEIS.md:106`)

**5. Item (6) — disponibilidade da sombra.**

A fonte da disponibilidade é o `flock` de `logs/sombra.lock`, pela função `trancar_sombra`. (`bin/sombra_trava.sh:4-37`)

O carimbo verde do ensaio diário é conferido por `bin/sombra.sh --conferir`. (`bin/sombra.sh:12`, `bin/deploy.sh:224-237`)

São duas condições distintas. A sessão deve conferir também os pousos armados e seus respectivos portões antes de liberar a medida. Há precedente registrado de pouso armado esperando o carimbo. (`app/docs/RELATO.md:1336`)

**6. IMPACTO.**

Os três números citados conferem literalmente:

| Competência | Pessoas com minuto alterado |
|---|---:|
| 10 | 31 |
| 11 | 46 |
| 12 | 59 |

Fonte: `app/docs/BACKLOG.md:1945`, corroborada por `app/docs/RELATO.md:2222`.

Os 0 colaboradores e 0 minutos são coerentes com o escopo autorizado de leitura e ensaio isolado. O resultado efetivo ainda depende da execução. (`CLAUDE.md:158-159`)

**7. Proibido, Pronto e cortes adicionais.**

O escopo é compatível com as restrições da DIA e com o teto da PILHA. (`app/docs/CORTES.md:1614-1615`, `app/docs/BACKLOG.md:826`)

Permanecem aplicáveis os cortes que o aval não cita:

- **LEITURA-VOLTA-AO-CODEX-2312-2335** e **ESCALADA-OPUS-SUSPENSA-2412-0009**, vigentes até 30/12 às 18:00. (`app/docs/CORTES.md:1652-1667`)
- **DIA-POR-CAUSA-V3-2212-1300**, preservando os limites do motor e os donos dos três lugares retirados da DIA. (`app/docs/CORTES.md:1261-1278`)
- **CENTRAL-DE-ACAO-MAPA-DA-TROCA-2512-2325**, que exige aval próprio antes da construção da etapa 2 e validação dos botões antes da etapa 3. A elaboração do dossiê cabe nessa condição. (`app/docs/CORTES.md:2017-2020`)
- **V3-BATERIA-DE-CASOS-PELA-REGRA**, cujo saldo espera o Codex e segue certificado pela regra. (`app/docs/BACKLOG.md:1781`, `app/docs/LEIS.md:138`)

A omissão de RECONCILIAR-SEM-GATILHO está justificada. A obra consta encerrada sem obra nova em 24/12. (`app/docs/BACKLOG.md:943`)

## NAO VERIFICADO

| Dado | Conferência |
|---|---|
| 14 de 346 casos | Confirmado em `app/docs/RELATO.md:2215`. O BACKLOG registra somente os 14 casos. |
| 13 de 162 dias | Total de 162 e saldo de 13 confirmados em `app/docs/RELATO.md:2217` e `:2222`. |
| 4 motor, 5 nenhum, 4 misto | [nao verificado] |
| Retorno efetivo do Codex e agendamento do Haiku | [nao verificado] |
| SUPERVISORES-UMA-LINHA-2612-0020 e CENTRAL-DE-ACAO-GAVETA | [nao verificado] |
| Provas em curso das telas em 26/12 | [nao verificado] |
| Sombra atualmente livre e existência de pousos esperando ensaio | [nao verificado] |

Os fatos ainda não verificados não constituem divergência com regra viva. Os itens independentes seguem após a condição do item (1).

## 26/12 00:51 · sessao e9847df9f9c0 · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: vermelho | divergencias 6 | observacoes 11 | proximo: devolver o aval ao chat para emenda | onde: CLAUDE.md:268

## DIVERGENCIA

### D1 — ENTRADA-DE-OBRA sem dispensa do item (2)

**Aval:** “IMPACTO: 0 colabs, 0 min, comp nenhuma”.

**Regra viva:** “Abaixo de 10 colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra.” — `CLAUDE.md:268-269`.

Existe precedente de dispensa expressa para produto novo, na GESTAO-DE-CAMPO-ESQUELETO-2212-1930 — `app/docs/CORTES.md:1349`.

**Saída:** declarar a mesma exceção para a HAIKU-OPERADOR, com o custo e o teto já escolhido.

### D2 — O universo de Ausências é diferente do universo prometido

**Aval, itens (2), (3), (9) e Pronto:** uso de `ausencias_do_dp`, universo igual ao da tela e rejeitadas excluídas.

**Regra viva:** “O numero exibido sai do MESMO queryset que produz a lista e a acao.” — `app/docs/LEIS-UI.md:12-15`.

O próprio leitor documenta a divergência. `ausencias_do_dp` exclui férias e rejeitadas. A tela usa `ausencias_vigentes` e dispõe de filtro específico para rejeitadas. Além disso, o histórico distingue um lançamento de suas linhas filhas. — `app/ponto/turnos.py:3473-3497`, `app/ponto/views.py:2219-2261`, `app/ponto/services/dia_decidido.py:625-651`.

**Saída:** declarar explicitamente o universo do catálogo como a mesa do DP, com os recortes previstos no aval, e definir a unidade de contagem de lançamentos conforme a autoridade existente.

### D3 — Lista fixa de tipos de atestado

**Aval, item (2):** “Atestado e o tipo atestado e o atestado do INSS; declaracao so entra se pedirem”.

**Corte vivo:** PARAMETROS-SEM-EFEITO-16-CAMPOS, O124 — “o alerta e o relatorio de atestados LEEM o campo e a lista fixa `TIPOS_ATESTADO` morre”. — `app/docs/BACKLOG.md:1425`, `app/docs/PROMPTS.md:358`.

O Gerador de atestados consulta `TIPOS_MEDICOS`, derivado do cadastro. A regra contempla tipos médicos cadastrados pelo administrador. — `app/relatorios/views.py:287-291`, `app/ponto/catalogo/ausencias.py:371-392`.

**Saídas:** consumir o catálogo médico vigente ou declarar expressamente a exceção de universo para esta consulta, preservando o significado dos relatórios existentes.

### D4 — Dependência do juiz do turno ainda em obra

**Aval, itens (2), (7) e QUANDO:** oferece diagnóstico e conselho de escala antes do 20/20.

**Regra viva:** se a obra consome juiz ou entrada de juiz que outra obra viva está unificando, “nao abre: vira fatia k/N da dona”. — `CLAUDE.md:273-276`.

`diagnostico_escala` consome `parear_turnos`. O propositor consome `turnos_de_batidas`. A DIA-DA-BATIDA-JUIZ-UNICO está justamente investigando divergências entre os pareamentos e o dia do juiz. — `app/ponto/services/diagnostico_escala.py:127-145`, `app/escala/services/propositor.py:106-117`, `app/docs/CORTES.md:1606-1615`, `app/docs/BACKLOG.md:1945`.

**Saídas:** condicionar o conselho de escala à autoridade estabilizada ou dispensar expressamente a ENTRADA-DE-OBRA (4) para este consumo.

### D5 — Precedência das perguntas de procedimento

**Aval, item (4):** o catálogo atende quando a frase traz pessoa, período ou pedido de lista em um dos quatro assuntos.

**Corte vivo registrado no código:** “quando o assunto esta nomeado, o procedimento vem PRIMEIRO”. — `mensageria/nucleo/ferramentas.py:2164-2180`.

O golden `proc_vincular_escala` contém exatamente uma pergunta sobre escala de pessoa cujo destino obrigatório é o procedimento. — `eval/golden.py:72-74`.

**Saída:** explicitar a precedência dos procedimentos existentes e das intenções de ação, mantendo a precedência especial do catálogo para pedidos genuínos de relatório.

### D6 — Rito de construção fora das raízes permitidas

**Aval, itens (10), (11) e Pronto:** alteração do diário e do golden pelo rito normal com o Codex.

**Regra viva:** a escrita do construtor fica restrita a `app/`, `bin/`, `.claude/` e `CLAUDE.md`. O inventário recusa os demais caminhos. — `.claude/skills/codex-e-agentes/SKILL.md:38-44`, `bin/codex_pergunta.sh:335`.

O diário reside em `mensageria/nucleo/diario.py:128` e a definição dos casos em `eval/golden.py:5`.

**Saída:** declarar quem constrói os arquivos externos à guarda do wrapper, mantendo o verificador independente.

## OBSERVACAO

### O1 — A emenda da vez é válida

A espera específica vinha do HAIKU-OPERADOR-1812-1735, registrado literalmente nos dois formatos e no BACKLOG. — `app/docs/CORTES.md:904`, `app/docs/CORTES.json:2843`, `app/docs/BACKLOG.md:2947`.

O Ronald pode emendar essa ordem por corte literal. A moratória L-117 regula o nascimento de leis novas e a prioridade estrutural nas vagas continua exigida. — `CLAUDE.md:212-215`, `app/docs/LEIS.md:140`, `.claude/skills/paradas-e-avais/SKILL.md:54-56`.

### O2 — Existência e alcance dos leitores

| Assunto | Leitor existente | Alcance efetivo |
|---|---|---|
| Ausência | `ausencias_do_dp` | Janela e uma pessoa opcional. Devolve queryset filtrável. `app/ponto/turnos.py:3473-3522` |
| Férias | `ferias_na_janela` | Janela e múltiplos IDs. Exclui canceladas. `app/ferias/services.py:49-56` |
| Saldo de férias | `situacao_de_ferias` | Uma pessoa e data de referência. O saldo é o atual. `app/ferias/situacao.py:138-171`, `:299-305` |
| Escala | `diagnostico_escala` | Uma pessoa, início e fim opcionais, janela padrão de 28 dias. `app/ponto/services/diagnostico_escala.py:115-145` |
| Vínculo | `vinculo_do_dia` | Autoridade de vínculo por pessoa e dia. `app/escala/alimentacao.py:240` |
| Cadastro | `_COLS_COLAB` | Gerador com filtros de empresa, praça e múltiplos postos. Cadastro atual, sem histórico temporal. `app/relatorios/views.py:1392-1403`, `:1492-1520` |

Os leitores existem, mas a afirmação de que são todos os mesmos das telas precisa de ajuste. A tela de férias tem lentes e filtros próprios. O drawer de diagnóstico chama `contexto_drawer`, enquanto a API do Haiku chama `diagnostico_escala`. — `app/ferias/views.py:24-103`, `app/colaboradores/views.py:3220-3228`, `app/api/views_mensageria.py:2021-2025`.

### O3 — Permissões

`core/ia_acoes.py` é o sítio único da declaração ferramenta → ação. A autoridade que julga a permissão é `tem_acao`. — `app/core/ia_acoes.py:1-19`, `app/colaboradores/mixins.py:322-332`.

| Assunto | Ação existente |
|---|---|
| Ausência | `ver_ausencias` — `app/ponto/views.py:2075` |
| Férias | `ver_ferias` — `app/ferias/views.py:25` |
| Escala | `ver_escalas` no mapa atual — `app/core/ia_acoes.py:34-37` |
| Cadastro | `ver_cadastro` no mapa atual — `app/core/ia_acoes.py:47-50` |
| Gerador | `ver_relatorios` — `app/relatorios/views.py:21-24` |
| Atestados Lote | `ver_relatorios`, `ver_folha` **e** `ver_ausencias` — `app/relatorios/views.py:349-354` |

A equivalência com as telas requer escolher a porta correspondente a cada consulta. `tem_acao` com argumentos múltiplos significa **OU**. O lote exige três permissões cumulativas. O recorte por usuário também precisa passar pela autoridade de visibilidade de pessoas. — `app/colaboradores/mixins.py:238-266`, `:322-332`.

Há ainda a ação singular `ver_escala` usada em Cadastro x Realidade, cuja correspondência com o catálogo precisa ser conferida antes de adotá-la. — `app/escala/views.py:23`, `:758`.

Nenhuma ação nova é evidentemente necessária para os quatro assuntos. A ação ausente exige nomeação do Ronald, conforme `app/core/ia_acoes.py:11-17`.

### O4 — Dados pessoais, saúde e auditoria

| Exposição atual | Evidência |
|---|---|
| CPF e telefone no Gerador | `app/relatorios/views.py:1395`, `:1402` |
| Descrição livre e objeto completo da ausência | `app/ponto/services/dia_decidido.py:678-685` |
| Documento original nos downloads | `app/ponto/services/atestados_lote.py:135-167` |
| Minutos no CSV de atestados | `app/ponto/services/atestados_lote.py:119-129` |
| Documento no registro principal | `app/templates/ponto/ausencias.html:171-174` |

A inclusão futura de médico, CRM e CID está registrada no ATESTADO-DADOS-NO-FORM. — `app/docs/BACKLOG.md:1505`, `:2712`, `app/docs/PROMPTS.md:2180`.

O catálogo precisa projetar somente as colunas autorizadas antes da serialização. O Gerador atual, quando recebe seleção vazia ou inválida, volta a todas as colunas. — `app/relatorios/views.py:1497-1500`.

A auditoria tem escritor único, `core.observ.evento`, e campos suficientes para usuário, ação, descrição e instante. A opção `estrito=True` permite exigir a gravação. — `app/core/observ.py:94-152`, `app/core/models.py:285-309`.

### O5 — Perguntas antigas ameaçadas pelo roteamento do item (4)

| Golden atual | Destino a preservar ou conferir |
|---|---|
| `proc_vincular_escala` | Procedimento — `eval/golden.py:72-74` |
| `ficha_escala_posto` | Ficha da pessoa — `eval/golden.py:176-178` |
| `copiloto_homonimo` | Escolha de pessoa — `eval/golden.py:309-310` |
| `argumenta_troca_de_ritmo` | Diagnóstico — `eval/golden.py:318-319` |
| `argumenta_sem_folga` | Diagnóstico e Plano de Folgas — `eval/golden.py:322-325` |
| `argumenta_turno_diferente` | Dia individual — `eval/golden.py:320-321` |
| `ferias_pode_dia_20` | Avisos, com decisão humana — `eval/golden.py:208-211` |
| `he_12x36` | HE, mesmo contendo a palavra escala — `eval/golden.py:285-287` |

O contexto atual combina blocos gerais com blocos escolhidos por palavras. Ponto, folga, batida, HE e pausa também disparam diagnóstico de escala. — `mensageria/nucleo/ferramentas.py:372-434`, `:1014-1083`.

Os chamadores são as duas portas do chat, o harness e o investigador. — `mensageria/nucleo/views.py:100-102`, `:145-147`, `eval/harness.py:35-38`, `eval/investigador.py:32-35`.

### O6 — Pessoa, período e estado da conversa

Há lugar existente para o pedido em andamento sem migration no core. A sessão Django usa banco e já guarda `intake_ia` e `proposta_ia`. — `app/config/settings/base.py:143`, `app/core/views_ia.py:93`, `:225-233`.

A busca existente resolve nome parcial e CPF, mas admite também matrícula e possui apenas empresa como filtro opcional. O recorte autorizado precisa preceder a escolha de candidatos. — `app/core/busca.py:116-149`, `CLAUDE.md:126`.

O próximo dia para férias já tem autoridade em `proximo_dia`. A faixa retrospectiva sem mês precisa do recorte declarado no aval. — `app/core/intake.py:280-325`.

### O7 — Arquivos

O Gerador existente produz CSV e PDF como attachment. O título e o nome do PDF estão fixados em colaboradores. Cabe parametrizá-los reutilizando o mesmo gerador. — `app/relatorios/views.py:1428`, `:1474-1488`, `:1535-1561`.

O PRONTO deve comparar o mesmo recorte, unidade e conjunto de linhas entre conversa e arquivo. — `app/docs/LEIS-UI.md:12-15`.

A regra do botão PDF e a conferência da permissão também permanecem aplicáveis. — `app/docs/LEIS-UI.md:39-47`, `:95-115`.

### O8 — Conselhos de escala e férias

**Escala:** o propositor já devolve `casa_hoje`, `casaria`, `dias_batidos`, vínculo e motivo. Aceita uma pessoa ou várias. A recusa cala a mesma assinatura durante 30 dias. — `app/escala/services/propositor.py:308-377`, `:382-441`, `:539-590`, `:653`.

A proposta pode permanecer representada pela assinatura na sessão. O preview e o sim já recalculam a proposta viva, cumprindo a L-042. — `app/core/views_ia.py:579-601`, `:637-654`, `app/docs/LEIS.md:92`.

**Férias:**

- Saldo — `PeriodoAquisitivo.dias_saldo`, `app/ferias/models.py:219-220`.
- Aviso prévio — `DIAS_AVISO_PREVIO`, `app/ferias/situacao.py:56`.
- Limite de concessão — `data_limite_concessao`, `app/ferias/models.py:124`.
- Padrões da ação atual — período mais antigo com saldo e até 30 dias, `app/core/views_ia.py:502-521`.
- Avisos por data — `avisos_de_agendamento`, `app/ferias/situacao.py:309-355`.

A ordenação por colegas fora é agregação nova expressamente pedida. Precisa contar pessoas distintas lendo férias e ausências pelas autoridades existentes. A viabilidade da confirmação continua sendo julgada pelo dry-run da porta de férias. — `app/ferias/services.py:337-357`, `app/ferias/views.py:246-277`.

### O9 — Diário e madrugada

O diário tem escritor único em `diario.gravar`, chamado por `copiloto.responder`. Grava ferramentas, pergunta mascarada e texto da resposta. — `mensageria/nucleo/diario.py:128-149`, `mensageria/nucleo/copiloto.py:637-639`.

Registrar o assunto elimina a classificação de falta de ferramenta. Permanecem os demais critérios legítimos de falha. — `mensageria/nucleo/diario.py:105-125`.

O cron roda `eval/noturno.py`, que chama o harness. O harness atualmente consulta oráculo, endpoint e contexto real. Portanto, os quatro casos de interpretação precisarão de um percurso específico que termine no pedido estruturado. — `app/config/crons.py:640`, `eval/noturno.py:36`, `eval/harness.py:64-86`.

### O10 — MEDIDA, PROCUREI e OMITI

| Registro | Conferência |
|---|---|
| HAIKU-OPERADOR | Confere — `app/docs/CORTES.md:904` |
| IA-DOMINIO-POR-FERRAMENTA | Continua pós-20/20 — `app/docs/CORTES.md:615`, `app/docs/BACKLOG.md:832` |
| HAIKU-INSUMO-WKGOV-V2 | Registro localizado — `app/docs/PROMPTS.md:4069` |
| ESMERIL-V2 | Registrada para o 20/20 — `app/docs/BACKLOG.md:1961` |
| O-HAIKU-INVESTIGA | Encerrada em 11/12 — `app/docs/BACKLOG.md:1298` |
| BUILDER-POR-POSTO | Fechada — `app/docs/BACKLOG.md:1909` |
| POSICAO-FERIAS-ATE-A-DATA | Fechada, e trata de outra pergunta — `app/docs/BACKLOG.md:1218` |

A IA-DOMINIO pode continuar esperando se o catálogo novo tiver a decisão de permissão no core e a migração das ferramentas antigas ficar no escopo daquela obra. O mapa compartilhado exige coordenação. — `app/core/ia_acoes.py:9-19`, `app/docs/BACKLOG.md:832`.

O corte O124 e a obra CONTADOR-ELEGIVEIS-DA-11 deveriam constar da conferência de antecedentes. — `app/docs/BACKLOG.md:1425`, `:2451`.

### O11 — Cruzamento de ARQUIVO

Além das quatro esperas declaradas, há dois cruzamentos identificáveis pelo registro:

- **CONTADOR-ELEGIVEIS-DA-11**, aberta, com alteração explícita em `eval/golden.py`. — `app/docs/BACKLOG.md:2451`.
- **IA-DOMINIO-POR-FERRAMENTA**, viva, cujo problema e mapa ficam em `core/ia_acoes.py`. — `app/docs/BACKLOG.md:832`.

A O30-F3-CONSTRUIR também consta aberta e trabalha sobre o relatório de atestados. Deve entrar no censo de arquivos antes de alterar `relatorios/views.py`. — `app/docs/BACKLOG.md:2712`, `app/relatorios/views.py:349-403`.

A regra de raias exige conferir arquivo em comum antes de construir em paralelo. — `.claude/skills/raias-e-pouso/SKILL.md:36-40`.

## CONFERENCIA ITEM POR ITEM

| Item | Veredito | Fundamento |
|---|---|---|
| (1) Catálogo | Conforme, condicionado à D4 | Fonte única e juiz antes do sítio. `CLAUDE.md:14-16`, `.claude/skills/paradas-e-avais/SKILL.md:61-63` |
| (2) Assuntos | Diverge | D2, D3 e D4. |
| (3) Quem faz o quê | Diverge quanto ao universo | D2. Permissões conforme O3. |
| (4) Quem responde | Diverge | D5. |
| (5) Pessoa e período | Conforme, com observação | O6. `app/core/views_ia.py:313-346` |
| (6) Resposta e arquivo | Conforme, com observação | O7. `app/docs/LEIS-UI.md:12-15` |
| (7) Escala | Diverge quanto à dependência | D4. |
| (8) Férias | Conforme como sugestão | O8. `app/ferias/situacao.py:309-315` |
| (9) Saúde | Conforme na restrição de dados | D2 para o universo. O4 para a auditoria. |
| (10) Diário | Condicionado ao rito | D6 e O9. |
| (11) Quem e como | Diverge quanto à construção externa | D6. RED e revisão independente conformes a `CLAUDE.md:22-23`, `:175-178`. |
| QUANDO | Emenda válida, com dependência pendente | O1 e D4. |
| Proibido | Conforme | Escritor único, escopo literal e dado de colaborador como dado. `CLAUDE.md:26-32`, `app/docs/CORTES.md:904`. |
| Pronto | Condicionado às divergências | Suite verde, mesmas fontes e preservação dos casos existentes. `CLAUDE.md:166-178`, `app/docs/LEIS-UI.md:12-15`. |

Se houver alteração do copiloto nas cascas, o smoke de front exigido pela casa também integra o rito. — `.claude/skills/front-ui/SKILL.md:15-17`.

## ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| (1) Já faz ou é produção? | Produto novo sobre leitores existentes. O catálogo combinável e a resposta determinística pedida não fazem parte do fluxo atual. `mensageria/nucleo/ferramentas.py:372-434` |
| (2) Quanto afeta? | A alteração proposta é de leitura, sem mudança de cálculo solicitada. Impacto real em produção [nao verificado]. **Falta a dispensa expressa indicada na D1.** `CLAUDE.md:263-269` |
| (3) Cabe em saída existente? | Parcialmente. Existem Gerador, propositor, histórico de ausências e ações do chat. A composição conversacional é entrega nova. `app/relatorios/views.py:1492`, `app/core/views_ia.py:579-654`, `app/ponto/services/dia_decidido.py:625` |
| (4) Depende de juiz em obra? | Sim, para o conselho de escala. D4. `app/docs/CORTES.md:1606-1615` |
| (5) Apetite | Duas voltas depois da primeira leitura, conforme o anexo. Atende à exigência de teto escrito. `CLAUDE.md:277-281` |

O encerramento ao atingir o teto está expressamente definido no aval. A dispensa do LAÇO está limitada à HAIKU-OPERADOR e consta do item (11).

## NAO VERIFICADO

- As 1.256 conversas, as 117 perguntas automáticas e as três humanas. [nao verificado]
- Impacto de zero colaboradores e zero minutos em produção. [nao verificado]
- O registro do CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355, citado no anexo, e seu estado atual. [nao verificado]
- O conteúdo do pacote Haiku_WK_GOV_v1_2. [nao verificado]
- Presença ou quantidade de CID e texto médico nos documentos reais. [nao verificado]
- Estado das cópias em voo e lista definitiva de arquivos que cada obra escreverá. [nao verificado]

**Destino:** devolver ao Ronald as seis divergências antes da abertura do construtor, conforme a condição expressa de conferência do aval e a ENTRADA-DE-OBRA em `CLAUDE.md:255-283`.

## 24/12 06:58 -- HISTORICO (mais de 24 h) · sessao 8af9bc09728d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 86 de 86 | proximo: confrontar as respostas pela regra com os resultados dos sistemas | onde: app/docs/LEIS.md:119

**Critérios da leitura**

- A jornada pertence ao dia de início, inclusive quando atravessa a meia-noite ou alcança feriado. L-085 — LEIS.md:119.
- O dia e os marcos da célula são dados declarados. O papel da batida decorre dos marcos e do instante. L-020 e L-087 — LEIS.md:71,121.
- Folga trabalhada é reconhecida pela lei. A inversão recorrente dos plantões constitui divergência de cadastro a esclarecer. CORTES.md:807; LEIS.md:124.
- A falta exclusiva de intervalo permite reconhecer a jornada com entrada e saída batidas. L-033 — LEIS.md:83.
- As horas abaixo reproduzem os minutos da ficha fornecida, identificada pelo número de cada caso. A confirmação independente dos dados de produção está [nao verificado].

As referências abreviadas a LEIS.md e CORTES.md correspondem aos arquivos em `app/docs/`. Quando aparecem duas datas alternativas na coluna jornada, a atribuição das batidas permanece [nao verificado].

| n | batidas que decidem (DD/MM HH:MM) | jornada: DIA → batidas dela | dia certo entre as datas em questão | lei (L-NNN ou corte, arquivo:linha) | balde | o que falta |
|---:|---|---|---|---|---|---|
| 1 | 03/10 18:55, 03/10 22:00, 03/10 23:00, 04/10 08:59 | 03/10: 18:55 22:00 23:00 08:59 | 03/10 | L-085, L-097 (LEIS.md:119,117) | DECIDIDO | — |
| 2 | 06/10 02:00 S, 06/10 03:00 E, 06/10 07:01 S | 05/10 ou 06/10: 02:00 03:00 07:01 | 05/10 ou 06/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 3 | 10/10 02:00 S, 10/10 03:00 E, 10/10 07:01 S | 09/10 ou 10/10: 02:00 03:00 07:01 | 09/10 ou 10/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 4 | 15/11 02:00 S, 15/11 03:00 E, 15/11 07:01 S | 14/11 ou 15/11: 02:00 03:00 07:01 | 14/11 ou 15/11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 5 | 15/12 02:00 S, 15/12 03:00 E, 15/12 07:01 S | 14/12 ou 15/12: 02:00 03:00 07:01 | 14/12 ou 15/12 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 6 | 21/09 07:00 S retroativa | 20/09 ou 21/09: 07:00 | 20/09 ou 21/09 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada e marcas intermediárias |
| 7 | 03/10 18:55, 04/10 08:39 | 03/10: 18:55 08:39 | 03/10 | L-085, L-097 (LEIS.md:119,117) | DECIDIDO | — |
| 8 | 11/11 15:58, 11/11 18:36, 11/11 19:37, 12/11 00:00 S, 12/11 00:05 E, 12/11 16:05 S, 12/11 18:45 E, 12/11 19:46 S, 13/11 00:00 E | 11/11: 15:58 18:36 19:37 00:00; 12/11: sequência 00:05 16:05 18:45 19:46 00:00 com atribuição pendente | 11/11 ou 12/11 para a sequência anômala | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Identificar a extra de 00:05 e os papéis das demais marcas |
| 9 | 05/12 15:57, 05/12 18:39, 05/12 19:43, 06/12 00:02; 06/12 15:58, 06/12 18:45, 06/12 19:46, 07/12 00:00 | 05/12: 15:57 18:39 19:43 00:02; 06/12: 15:58 18:45 19:46 00:00 | 05/12 para a folga trabalhada; 06/12 para a jornada seguinte | L-085 (LEIS.md:119); NOTURNO-FOLGA-E-ENTRADA (CORTES.md:807) | DECIDIDO | — |
| 10 | 12/12 15:55, 12/12 18:34, 12/12 19:35, 13/12 00:04; 13/12 15:56, 13/12 18:35, 13/12 19:37, 14/12 00:01 | 12/12: 15:55 18:34 19:35 00:04; 13/12: 15:56 18:35 19:37 00:01 | 12/12 e 13/12, respectivos inícios | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 11 | 19/12 15:55, 19/12 18:34, 19/12 19:35, 20/12 00:01 | 19/12: 15:55 18:34 19:35 00:01 | 19/12 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 12 | 10/12 06:00 E retratada, 10/12 06:00 S apurável | 09/12 ou 10/12: 06:00 S | 09/12 ou 10/12 | L-025, L-085, L-099 (LEIS.md:76,119,124) | BATIDA | Entrada inicial apurável |
| 13 | 28/10 18:54 E, 28/10 19:01 S, 29/10 07:00 S | 28/10: 18:54 19:01 07:00 com uma marca excedente ou saída órfã | 28/10 para o possível plantão; 29/10 se a saída for avulsa | L-087, L-085 (LEIS.md:121,119); CORTES.md:463 | BATIDA | Identificar a marca indevida e confirmar a saída efetiva |
| 14 | 10/10 18:59, 11/10 01:00, 11/10 02:00, 11/10 06:55; 11/10 18:55, 12/10 01:00, 12/10 02:00, 12/10 06:55 | 10/10: 18:59 01:00 02:00 06:55; 11/10: 18:55 01:00 02:00 06:55 | 10/10 e 11/10, respectivos plantões | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 15 | 22/10 17:56, 23/10 05:58 | 22/10: 17:56 05:58 | 22/10 | L-020, L-085, L-099 (LEIS.md:71,119,124) | CADASTRO | Paridade do vínculo regenerado |
| 16 | 03/11 18:07 E, 04/11 00:35 S, 04/11 06:09 E | 03/11: 18:07 00:35; 06:09 com atribuição pendente | 03/11 ou 04/11 para a última marca | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Papel e pertencimento de 06:09 |
| 17 | 10/11 18:55, 10/11 23:01, 11/11 00:07, 11/11 06:52 | 10/11: 18:55 23:01 00:07 06:52 | 10/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase declarada do 12x36 |
| 18 | 12/11 18:56, 13/11 06:52; 13/11 19:02, 13/11 23:00, 14/11 00:03 | 12/11: 18:56 06:52; 13/11: 19:02 23:00 00:03, aberta | 12/11 para o par fechado; 13/11 para a aberta | L-085, L-033, L-099 (LEIS.md:119,83,124) | BATIDA | Saída final da jornada de 13/11; fase da escala também divergente |
| 19 | 14/11 18:54, 14/11 23:00, 15/11 00:01, 15/11 06:55 | 14/11: 18:54 23:00 00:01 06:55 | 14/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 20 | 16/11 18:56, 17/11 06:55 | 16/11: 18:56 06:55 | 16/11 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Fase do 12x36 |
| 21 | 18/11 18:56, 18/11 23:00, 19/11 00:01, 19/11 06:53 | 18/11: 18:56 23:00 00:01 06:53 | 18/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 22 | 20/11 19:01, 20/11 23:02, 21/11 00:01, 21/11 06:51 | 20/11: 19:01 23:02 00:01 06:51 | 20/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 23 | 20/11 19:01, 20/11 23:02, 21/11 00:01, 21/11 06:51 | 20/11: 19:01 23:02 00:01 06:51 | 20/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 24 | 22/11 18:55, 22/11 23:00, 23/11 00:00, 23/11 06:48 | 22/11: 18:55 23:00 00:00 06:48 | 22/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 25 | 24/11 18:54, 24/11 23:04, 25/11 00:10, 25/11 06:51 | 24/11: 18:54 23:04 00:10 06:51 | 24/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Fase do 12x36 |
| 26 | 28/11 18:57, 29/11 07:10; 29/11 18:58, 30/11 01:10, 30/11 02:01, 30/11 07:03 | 28/11: 18:57 07:10; 29/11: 18:58 01:10 02:01 07:03 | 28/11 e 29/11, respectivos inícios | L-085, L-033 (LEIS.md:119,83); CORTES.md:807 | DECIDIDO | — |
| 27 | 21/11 21:00, 22/11 02:02, 22/11 03:01, 22/11 05:00; 22/11 21:00, 23/11 02:00, 23/11 03:00, 23/11 05:00 | 21/11: 21:00 02:02 03:01 05:00; 22/11: 21:00 02:00 03:00 05:00 | 21/11 e 22/11, respectivos inícios | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Ciclo e horário efetivos |
| 28 | 23/11 20:59, 24/11 02:00, 24/11 03:00, 24/11 05:00; 24/11 21:00, 25/11 02:00, 25/11 03:00, 25/11 05:00 | 23/11: 20:59 02:00 03:00 05:00; 24/11: 21:00 02:00 03:00 05:00 | 23/11 e 24/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 29 | 25/11 21:00, 26/11 02:02, 26/11 03:03, 26/11 05:00 | 25/11: 21:00 02:02 03:03 05:00 | 25/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 30 | 27/11 21:00, 28/11 03:00 E, 28/11 05:03 S; 28/11 21:00, 29/11 02:00, 29/11 03:08, 29/11 05:00 | 27/11: 21:00 03:00 05:03, furo de pausa; 28/11: 21:00 02:00 03:08 05:00 | 27/11 e 28/11 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Ciclo e horário efetivos |
| 31 | 01/12 21:00, 02/12 02:00, 02/12 03:00, 02/12 05:00; 02/12 21:00, 03/12 02:00, 03/12 03:00, 03/12 05:00 | 01/12: 21:00 02:00 03:00 05:00; 02/12: 21:00 02:00 03:00 05:00 | 01/12 e 02/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Ciclo e horário efetivos |
| 32 | 05/12 21:14, 06/12 02:00, 06/12 03:00, 06/12 05:00; 06/12 21:00, 07/12 02:04, 07/12 05:01 | 05/12: 21:14 02:00 03:00 05:00; 06/12: 21:00 02:04 05:01, furo de pausa | 05/12 e 06/12 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Ciclo e horário efetivos |
| 33 | 09/12 21:00, 10/12 02:01, 10/12 03:00, 10/12 05:00, 10/12 06:11 E | 09/12: 21:00 02:01 03:00 05:00; 06:11 sem par confirmado | 09/12 para a fechada; 09/12 ou 10/12 para 06:11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída correspondente ou validade da entrada 06:11 |
| 34 | 12/12 19:13, 13/12 01:00, 13/12 02:00, 13/12 07:00, 13/12 11:00 E | 12/12: 19:13 01:00 02:00 07:00; 11:00 sem par confirmado | 12/12 para a fechada; 12/12 ou 13/12 para 11:00 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída correspondente ou validade de 11:00 |
| 35 | 23/11 18:49, 24/11 06:55, 24/11 18:50 E retroativa | 23/11: 18:49 06:55; 24/11: 18:50, aberta | 23/11 para a fechada; 24/11 para a aberta | L-085, L-099 (LEIS.md:119,124) | BATIDA | Saída do dia 24 e confirmação da entrada retroativa |
| 36 | 24/11 18:50 E retroativa, 25/11 18:52 E, 26/11 07:01 S | 25/11: 18:52 07:01; 24/11: 18:50 sem fechamento | 25/11 para o par; 24/11 permanece aberto | L-085, L-099 (LEIS.md:119,124); CORTES.md:1506 | BATIDA | Saída da entrada retroativa ou sua validade |
| 37 | 27/11 18:48, 28/11 07:01 | 27/11: 18:48 07:01 | 27/11 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Paridade do 12x36 |
| 38 | 29/11 18:56, 30/11 06:55 | 29/11: 18:56 06:55 | 29/11 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 39 | 01/12 18:53, 02/12 06:58 | 01/12: 18:53 06:58 | 01/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 40 | 03/12 19:00, 04/12 07:00 | 03/12: 19:00 07:00 | 03/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 41 | 05/12 18:53, 06/12 07:00 | 05/12: 18:53 07:00 | 05/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 42 | 07/12 18:53, 08/12 07:02 | 07/12: 18:53 07:02 | 07/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 43 | 09/12 18:55, 10/12 07:02 | 09/12: 18:55 07:02 | 09/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 44 | 13/12 18:55, 14/12 07:02 | 13/12: 18:55 07:02 | 13/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 45 | 15/12 18:56, 16/12 06:59 | 15/12: 18:56 06:59 | 15/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 46 | 17/12 18:57, 18/12 06:57 | 17/12: 18:57 06:57 | 17/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 47 | 19/12 18:51, 20/12 06:59 | 19/12: 18:51 06:59 | 19/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do 12x36 |
| 48 | 08/12 18:04, 08/12 23:54, 09/12 01:05, 09/12 05:58 | 08/12: 18:04 23:54 01:05 05:58 | 08/12 | L-084, L-085 (LEIS.md:118,119) | CADASTRO | Horário declarado das duas pontas |
| 49 | 20/12 20:29, 20/12 21:29, 20/12 22:30, 21/12 02:01 | 20/12: 20:29 21:29 22:30 02:01 | 20/12 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Confirmar plantão excepcional na folga ou alteração da escala de 21/12 |
| 50 | 17/12 18:57, 18/12 03:01, 18/12 04:01, 18/12 07:00 | 17/12: 18:57 03:01 04:01 07:00 | 17/12 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Fase do 12x36 |
| 51 | 19/12 18:57, 20/12 02:15, 20/12 07:13 | 19/12: 18:57 02:15 07:13, furo de pausa | 19/12 | L-085, L-033, L-099 (LEIS.md:119,83,124) | CADASTRO | Fase do 12x36 |
| 52 | 13/11 01:59 S retratada, 13/11 02:55 E retratada, 13/11 07:00 S apurável | 12/11 ou 13/11: 07:00 S | 12/11 ou 13/11 | L-025, L-085, L-099 (LEIS.md:76,119,124) | BATIDA | Entrada inicial apurável |
| 53 | 18/12 10:35, 18/12 10:41; 18/12 18:56, 19/12 00:00, 19/12 01:00, 19/12 06:55 | 18/12: par 10:35 10:41; sequência noturna 18:56 00:00 01:00 06:55 | 18/12 | L-084, L-085 (LEIS.md:118,119) | CADASTRO | Horário real do plantão e natureza do par curto |
| 54 | 18/12 10:40 E, 18/12 18:55 S, 18/12 23:05 E, 19/12 00:05 E, 19/12 06:54 S | 18/12: 10:40 18:55; sequência 23:05 00:05 06:54 com atribuição pendente | 18/12 ou 19/12 para a sequência noturna | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Determinar entrada e pausa efetivas |
| 55 | 20/12 18:54, 20/12 23:21, 21/12 00:22, 21/12 06:55 | 20/12: 18:54 23:21 00:22 06:55 | 20/12 | L-085 (LEIS.md:119) | DECIDIDO | — |
| 56 | 17/12 17:50, 18/12 02:00, 18/12 02:35, 18/12 02:59 S, 18/12 05:59 S, 18/12 17:57 E | 17/12: 17:50 02:00 02:35 02:59/05:59; 18/12: 17:57, aberta | 17/12 para o plantão iniciado; 18/12 para a entrada seguinte | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Identificar saída final, marca excedente e saída da jornada de 18/12 |
| 57 | 17/12 19:02, 18/12 06:59 | 17/12: 19:02 06:59 | 17/12 | L-085, L-112, L-099 (LEIS.md:119,162,124) | CADASTRO | Admissão/vigência anterior ao início batido |
| 58 | 18/12 10:40 E, 18/12 19:16 S, 19/12 00:55 E, 19/12 01:58 S, 19/12 07:08 S | 18/12: 10:40 19:16; 18/12 ou 19/12: 00:55 01:58 07:08 | 18/12 ou 19/12 para o trecho da madrugada | L-085, L-087, L-099 (LEIS.md:119,121,124); CORTES.md:810 | BATIDA | Saída/retorno efetivos; confirmar trabalho anterior à admissão |
| 59 | 20/12 19:15 E, 21/12 00:18 E, 21/12 01:18 S, 21/12 06:53 S | 20/12: 19:15 00:18 01:18 06:53, papéis pendentes | 20/12 ou 21/12 para o trecho contestado | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Confirmar marcas invertidas; célula de início sem marcos por folga |
| 60 | 31/10 02:00 S, 31/10 03:00 E, 31/10 07:02 S, todas retroativas | 30/10 ou 31/10: 02:00 03:00 07:02 | 30/10 ou 31/10 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 61 | 02/11 02:01 S, 02/11 03:00 E, 02/11 07:01 S, todas retroativas | 01/11 ou 02/11: 02:01 03:00 07:01 | 01/11 ou 02/11 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 62 | 06/10 18:50, 07/10 10:03 | 06/10: 18:50 10:03 | 06/10 | L-084, L-085, L-097 (LEIS.md:118,119,117) | DECIDIDO | — |
| 63 | 31/10 21:34, 01/11 06:34; 01/11 17:30, 02/11 06:30 | 31/10: 21:34 06:34; 01/11: 17:30 06:30 se separada; alternativa de reunião em 31/10 | 31/10 ou 01/11 para o segundo par | L-085, L-132 (LEIS.md:119,155); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 64 | 04/12 21:34, 05/12 06:34; 05/12 21:31, 06/12 06:31 | 04/12: 21:34 06:34; 05/12: 21:31 06:31 | 04/12 e 05/12 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 65 | 06/12 17:34, 07/12 06:34; 07/12 21:32, 08/12 06:32 | 06/12: 17:34 06:34; 07/12: 21:32 06:32 | 06/12 e 07/12 | L-085 (LEIS.md:119); CORTES.md:807,810 | DECIDIDO | — |
| 66 | 12/12 21:33, 13/12 06:33; 13/12 17:30, 14/12 06:32; 14/12 21:33, 15/12 06:33 | 13/12: 17:30 06:32 se separada; alternativa de reunião em 12/12; 14/12: 21:33 06:33 | 13/12 ou 12/12 para o primeiro trecho, sendo 12/12 fora das datas propostas; 14/12 para o seguinte | L-085 (LEIS.md:119); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 67 | 29/10 18:56 E, 30/10 00:33 E, 30/10 01:31 S, 30/10 07:06 E | 29/10: 18:56; 00:33 01:31 07:06 com papéis pendentes | 29/10 ou 30/10 para as marcas da madrugada | L-032, L-087, L-115 (LEIS.md:82,121,158) | BATIDA | Identificar a pausa e a saída com tipos invertidos e marcas afastadas |
| 68 | 12/12 21:26, 13/12 08:02; 13/12 18:26, 14/12 06:26 | 12/12: 21:26 08:02; 13/12: 18:26 06:26 se separada; alternativa de reunião em 12/12 | 12/12 ou 13/12 para o segundo par | L-085 (LEIS.md:119); CORTES.md:810,813 | LEI NAO RESPONDE | Alcance do corte de 11 h diante de dois plantões completos e do teto de 26 h |
| 69 | 05/12 18:45 E, 08/12 06:56 E | 07/12 ou 08/12: 06:56 com papel pendente | 07/12 ou 08/12 | L-087, L-085, L-099 (LEIS.md:121,119,124) | BATIDA | Entrada e saída efetivas do plantão de 07/12 |
| 70 | 17/10 18:53, 18/10 03:36, 18/10 04:35, 18/10 06:55; 18/10 18:53, 19/10 03:37, 19/10 04:37, 19/10 06:55 | 17/10: 18:53 03:36 04:35 06:55; 18/10: 18:53 03:37 04:37 06:55 | 17/10 e 18/10 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 71 | 29/09 18:58, 30/09 02:02, 30/09 02:59, 30/09 07:06 | 29/09: 18:58 02:02 02:59 07:06 | 29/09 | L-085, L-020, L-099 (LEIS.md:119,71,124) | CADASTRO | Paridade do vínculo iniciado em 28/09 |
| 72 | 01/10 18:58, 02/10 01:09, 02/10 02:02, 02/10 07:05 | 01/10: 18:58 01:09 02:02 07:05 | 01/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 73 | 03/10 18:56, 04/10 01:14, 04/10 02:03, 04/10 07:11 | 03/10: 18:56 01:14 02:03 07:11 | 03/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 74 | 05/10 19:05, 06/10 01:01, 06/10 01:50, 06/10 07:04 | 05/10: 19:05 01:01 01:50 07:04 | 05/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 75 | 07/10 18:58, 08/10 02:01, 08/10 03:00, 08/10 07:02 | 07/10: 18:58 02:01 03:00 07:02 | 07/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 76 | 09/10 18:58, 10/10 01:56, 10/10 02:55, 10/10 07:01 | 09/10: 18:58 01:56 02:55 07:01 | 09/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 77 | 11/10 18:57, 12/10 02:09, 12/10 03:05, 12/10 07:05 | 11/10: 18:57 02:09 03:05 07:05 | 11/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 78 | 13/10 18:47, 14/10 02:06, 14/10 03:04, 14/10 06:58 | 13/10: 18:47 02:06 03:04 06:58 | 13/10 | L-085, L-099 (LEIS.md:119,124) | CADASTRO | Paridade do vínculo |
| 79 | 03/10 19:26, 04/10 07:30; 04/10 19:24, 05/10 07:32 | 03/10: 19:26 07:30; 04/10: 19:24 07:32 | 03/10 e 04/10 | L-085 (LEIS.md:119); CORTES.md:807 | DECIDIDO | — |
| 80 | 26/09 06:02 S retroativa | 25/09 ou 26/09: 06:02 | 25/09 ou 26/09 | L-085, L-099 (LEIS.md:119,124) | BATIDA | Entrada inicial |
| 81 | 24/09 02:32 E, 24/09 03:24 S, 24/09 05:00 S | 23/09 ou 24/09: 02:32 03:24 05:00 | 23/09 ou 24/09 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial e papel das três marcas |
| 82 | 24/10 03:00 S, 24/10 04:00 S, 24/10 05:12 E; 25/10 02:32 E, 25/10 03:31 S, 25/10 04:57 S | 23/10: início 21:12, cauda pendente; 24/10 ou 25/10: 02:32 03:31 04:57 | 24/10 ou 25/10 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial e marcas invertidas das duas sequências |
| 83 | 25/10 02:32 E, 25/10 03:31 S, 25/10 04:57 S, 26/10 02:27 E | 25/10 ou 26/10: 02:27 isolada; sequência de 25/10 com abertura pendente | 25/10 ou 26/10 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Aberturas, saída e papéis das marcas |
| 84 | 26/10 02:27 E, 27/10 02:39 E, 27/10 03:40 S, 27/10 05:01 S; 27/10 21:08, 28/10 02:40, 28/10 03:43, 28/10 05:00 | 26/10 ou 27/10: 02:39 03:40 05:01; 27/10: 21:08 02:40 03:43 05:00 | 26/10 ou 27/10 para a madrugada; 27/10 para a noite | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial da primeira sequência e destino de 02:27 |
| 85 | 31/10 20:58 E, 31/10 21:00 E, 01/11 02:59 S, 01/11 04:01 S, 01/11 05:08 E; 02/11 02:47 E, 02/11 03:47 S, 02/11 05:09 S | 31/10: abertura duplicada e cauda de papéis pendentes; 01/11 ou 02/11: 02:47 03:47 05:09; 02/11: nova entrada às 21:15 | 01/11 ou 02/11 para a madrugada de 02/11 | L-085, L-087, L-099 (LEIS.md:119,121,124) | BATIDA | Entrada inicial de 01/11 e identificação das duplicadas/invertidas |
| 86 | 14/11 18:31, 15/11 04:30, 15/11 05:30, 15/11 06:33 | 14/11: 18:31 04:30 05:30 06:33 | 14/11 | L-085, L-084 (LEIS.md:119,118); CORTES.md:813 | DECIDIDO | — |

### Contagem por balde

| Balde | Casos |
|---|---:|
| DECIDIDO | 14 |
| BATIDA | 29 |
| CADASTRO | 40 |
| LEI NAO RESPONDE | 3 |
| **Total** | **86** |

Contagem da tabela, incluindo as ocorrências repetidas em competências diferentes.

### Perguntas de lei distintas

1. Quando dois plantões noturnos completos estão separados por descanso inferior a 11 horas, e sua reunião ultrapassaria 26 horas desde o primeiro início, prevalece o corte de separação pelo descanso ou o teto de duração? A L-085 depende da identificação da jornada. O corte de 26 horas está escrito, mas seu alcance nessa reunião de dois plantões permanece [nao verificado]. **Casos 63, 66 e 68 — 2 pessoas.** LEIS.md:119; CORTES.md:810,813.

**Nota de execução.** Uma janela de 165 linhas em LEIS.md ultrapassou o limite de leitura solicitado. A resposta utili

[truncado em 20000 de 20093 caracteres]

_7000 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
