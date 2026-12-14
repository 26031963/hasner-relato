# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 21:03** · publicado em **13/12/2026 21:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 21:03 · sessao 917ed10e4913 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: Code rodar a suíte Django nas duas árvores e conferir C38 e os vetos do acervo | onde: app/ponto/tests/test_par_pelo_turno_fronteira.py:473 e app/ponto/tests/test_par_pelo_turno_acervo.py:123

A cópia está em `9dc391ff329f2d0ae228e97cea00acc407095b78`. A entrega altera apenas [test_par_pelo_turno_fronteira.py](/home/ronald/wt-codex-par-pelo-turno-204508/app/ponto/tests/test_par_pelo_turno_fronteira.py:1) e [test_par_pelo_turno_acervo.py](/home/ronald/wt-codex-par-pelo-turno-204508/app/ponto/tests/test_par_pelo_turno_acervo.py:1). A raia foi lida da pasta indicada no brief. Seu SHA Git está [nao verificado].

A execução isolada usou os corpos reais da fábrica, do juiz, da apuração e dos leitores exercitados, com substitutos em memória para a infraestrutura Django. **Main: 22 passaram. Raia: 15 métodos falharam em 17 asserções de caso, 7 passaram, zero erros.** Os dois arquivos compilaram. A suíte Django, os seis testes de acervo com ORM e a candidata ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_fronteira.py:64` · `app/ponto/tests/test_par_pelo_turno_acervo.py:36` · `app/requirements.txt:13,43`

### Fronteira

Os números estão em minutos, salvo saldo em horas. As referências na coluna da raia apontam para os arquivos da raia.

| Caso | Caminho | Etiqueta | Raia, execução isolada | Main, execução isolada |
|---|---|---|---|---|
| DNA 540/480 | Simples | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Entrada aberta, saída órfã, T0. `fronteira.py:179` |
| Dois pares 08, 10, 11 | Simples | `compatibilidade_temporaria` | Controle 08 e 10. **RED 11**, faixas somadas 120/240. `motor_calculo_v2.py:3331` · `services/cartorio.py:306` | T480, HE240/0 nas três. `fronteira.py:188` |
| Partido contínuo | Com escala, 6x1 | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:210` |
| Teto em outubro | Com escala, 12x36 histórico | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:221` |
| Autorização de outubro | Com escala, 12x36 histórico | `compatibilidade_temporaria` | **RED**. T240, HE30/0 pelo piso da ponta. `motor_calculo_v2.py:3297,3306` | T240, HE0/0. `fronteira.py:231` |
| Envelope 825 | Partido | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 825/780, T0. `fronteira.py:248` |
| Quatro marcas | Partido | `compatibilidade_temporaria` | **RED**. Fecha 1–4, T645 com HE0/0. `turnos.py:1613` · `motor_calculo_v2.py:1663` | Apuração publica 1–2 e 3–4, T645, HE120/45. `fronteira.py:257` |
| Última entrada | Partido | `compatibilidade_temporaria` | **RED**. Fecha 3–4 pelo fecho posicional. `turnos.py:1551,1567` | Preserva as entradas 3 e 4 abertas e publica T480. `fronteira.py:274` |
| Blocos legítimos | Partido | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3348` | T180 + T180, HE0/0. `fronteira.py:289` |
| Envelope 840 | Partido Noturno | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 840/780, T0. `fronteira.py:306` |
| Noturno por bloco | Partido Noturno | `regra_vigente` | Controle. `motor_calculo_v2.py:3971` | N0 + N180, com redução de 8/7. `fronteira.py:315` |
| Envelope 540 | Comercial | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:331` |
| T540/T30 | Comercial | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3832,3865` | HE0/30 por par, saldo −3,57 h. `fronteira.py:341` |
| Semana T610 | Comercial | `compatibilidade_temporaria` | Controles com consulta respondida. **RED** com falha na consulta, HE0/0. `motor_calculo_v2.py:1651,3832,3871` | HE120/10, saldo −36 h e DSR de pé nas três variantes. `fronteira.py:359` |
| 26 h com prorrogação | Plantão | `compatibilidade_temporaria` | **RED**. N1500 pela união. `motor_calculo_v2.py:105,134` | N1560 pela soma legada. `fronteira.py:381` |
| 24 h | Plantão | `regra_vigente` | Controle. `motor_calculo_v2.py:3922,3946` | T1440, HE120/840. `fronteira.py:391` |
| Envelope 975 | Intermitente | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 975/960, T0. `fronteira.py:404` |
| Par aceito | Intermitente | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3980` | T720, recorte 30, HE0/0. `fronteira.py:413` |
| C04/a6 com troca | Virada 11/12 | `regra_vigente` | Controle. `motor_calculo_v2.py:2799,2808` | Os dois juízos confirmam D e D+1, T240 em cada. `fronteira.py:426` |
| C04/a6 mesmo vínculo | Herança no feriado | `regra_vigente` | **RED nas rubricas**. Mantém T480 em D e publica HE120/120. `motor_calculo_v2.py:2811,3331` | T480 em D, HE0/0. `fronteira.py:447` |
| C05 | Par único na troca | `regra_vigente` | Controle. `motor_calculo_v2.py:2783` | T240 em D. `fronteira.py:461` |
| C38 | Vão de seis horas | `compatibilidade_temporaria` | **RED nas rubricas** em `359:59` e `360:00` no dia comum e em `359:59` no feriado. Controles em `360:01`. `motor_calculo_v2.py:2787,2811,3331` | Dia comum herda até `360:00`. Feriado cobre `359:59` e `360:01`. `fronteira.py:473` |

### Acervo

Todos os casos abaixo têm etiqueta `compatibilidade_temporaria`. Os resultados com ORM são expectativas pela leitura e ficam [nao verificado].

| Caso | Caminho | Esperado na raia | Esperado na main |
|---|---|---|---|
| Matriz 08–12 | Leitura padrão e devido, aberta, exportada, paga com ou sem exportação | Controle. `services/fechamento.py:784,1415` | Quatro gravados iguais antes e depois. A leitura padrão da 09 exportada devolve a sentinela. `acervo.py:123` |
| Setembro guardado | Escrita mensal, lavra avulsa e retrato de dias | Controle. `services/fechamento.py:842,1112` | Veto `competencia_entregue`, quatro gravados intactos. `acervo.py:142` |
| Ata e retrato | Portas próprias em leitura | Controle. `services/cartorio.py:2405` · `lavrar_retrato_folha.py:72` | Julgamento recebe `apply_=False`. Retrato informa zero gravados. `acervo.py:157` |
| Outubro exportada | Retrato de `DiaPago` fora da guarda | Controle do comportamento legado. `services/dia_pago.py:551,580` | Conserva T123 h e HE50 de 9 h no dia, copia o ajuste do mensal. `acervo.py:174` |
| Fato novo de outubro | Fechamento aberto, mensal e `DiaPago` | **RED esperado**. HE50 de 30 pelo piso da ponta. `motor_calculo_v2.py:3306` | T4 h, HE0/0 no mensal e no dia. `acervo.py:190` |
| O85 | Motor sem escala pelo fechamento | Controle esperado. `services/fechamento.py:1060,1261` | T4 h uma vez no mensal e no dia, HE0/0. `acervo.py:218` |

### Mutantes

Cada par de cabeçalhos `---` e `+++` abaixo é um patch independente, para `git apply --unidiff-zero` na raiz. Todos passaram no `git apply --check`. Os mutantes da fronteira foram executados separadamente em memória. Os mutantes que dependem do ORM ficam [nao verificado]. Os caminhos e as linhas estão nos próprios hunks.

O primeiro mutante retira o teto diário nos sete caminhos que separam envelopes e no Partido de quatro marcas. Os seguintes retiram a publicação da lista, o desconto do previsto, a emissão da entrada aberta, os blocos do Partido, a HE Comercial, a soma noturna legada do Plantão, o recorte do Intermitente, a precedência da troca, a herança, a data de entrada e a inclusão da borda de seis horas. Os cinco últimos exercitam a guarda, o modo de leitura do retrato, a cópia do ajuste, o crédito órfão e o modo de leitura da ata.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1453 +1453 @@
-                if (b.timestamp - cur["entrada"].timestamp).total_seconds() > _teto_fecho:
+                if (b.timestamp - cur["entrada"].timestamp).total_seconds() > ENVELOPE_FECHO_SEGUNDOS:
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -68 +68 @@
-                for p in pares_separados_pelo_teto(turnos_do_colab(c, ini, fim)):
+                for p in ():
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3151,2 +3151 @@
-            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
-                               if _prev_dia else duracao)
+            extra = duracao if _prev_dia else 0
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1424,2 +1423,0 @@
-            if cur is not None:
-                turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3173 +3173 @@
-    AUT_MARCOS_INTERVALO = False # marcos de intervalo do template = divisao dos blocos
+    AUT_MARCOS_INTERVALO = True
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3701 +3701 @@
-            extra_dia = trab_dia - self._limite_com_suprimido(_lim_dia, periodos_dia, dia)
+            extra_dia = 0
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -113 +113 @@
-            inter_ini = max(inicio, seg_ini)
+            inter_ini = max(inicio, seg_ini, s1_fim_efetivo) if seg_ini == s2_ini else max(inicio, seg_ini)
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3877 +3877 @@
-    CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO = False
+    CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO = True
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2689 +2689 @@
-                        data_jornada = dia_da_virada
+                        data_jornada = _prev_dj
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2691 +2691 @@
-                        data_jornada = _prev_dj
+                        data_jornada = entrada_local.date()
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2663 +2663 @@
-            data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
+            data_jornada = localizar(saida or entrada).date()
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2667 +2667 @@
-                if 0 <= _gap_h <= 6:
+                if 0 <= _gap_h < 6:
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1875 +1875 @@
-    if (mes, ano) not in GUARDA_COMPETENCIA:
+    if (mes, ano) in GUARDA_COMPETENCIA:
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -72,2 +71,0 @@
-                if not o.get('apply'):
-                    continue
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -553 +552,0 @@
-        _aj.horas_reflexo_dsr, _aj.saldo_banco_horas = _dsr, _bco
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1050 +1050 @@
-            for _p_orf in (list(_r_orfa.periodos) + list(_r_orfa.periodos_ft)):
+            for _p_orf in ():
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2483 +2483 @@
-                         apply_=apply_, emissor=_Emissor(), out=out, write=_linhas.append if write else None,
+                         apply_=True, emissor=_Emissor(), out=out, write=_linhas.append if write else None,
```

### O que ficou de fora

1. **Execução Django e selo integral.** A execução disponível cobre a apuração isolada. Os seis testes de ORM, o mensal Comercial na falha de consulta, os mutantes de acervo e a suíte inteira ficam [nao verificado]. `app/requirements.txt:13,43` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`
2. **Borda e entrada da versão.** No feriado com vão de `360:00`, a main publicou os dois pares em D na execução isolada. O § 4c pede o segundo em D+1. O teste sela a borda exata em dia comum. A ativação da versão antes dos dois juízos fica [nao verificado], pois a fábrica da main ainda não entrega esse valor. Para A1 usei quatro marcas sintéticas. Para A2 observei mudança de papéis na raia, com `StopIteration` [nao verificado]. `app/ponto/motor_calculo_v2.py:2667,2688` · `app/core/regua_cct.py:428,453` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:257,274,473`
3. **Veto de escrita no acervo inteiro.** A main limita a guarda genérica à 09 exportada. O marco `paga` é lido, mas o recálculo usa a guarda por exportação. A porta do retrato com `--apply` grava fora desse veto, e o cartório tem guardas próprias. Por D4, a matriz cobra o que essas portas já oferecem. Preservação das escritas em exportada fora da guarda, paga sem exportação e sob avisos com ou sem dia fica [nao verificado]. `app/ponto/services/fechamento.py:39,747,1363,1827,1875` · `app/ponto/services/cartorio.py:1287,1611` · `app/folha/management/commands/lavrar_retrato_folha.py:72,77`

## 13/12 21:03 · sessao 6df44a37001f · O143 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir as regressões e resolver a exceção à D11 | onde: app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:27

### BLOQUEIA

1. **D11 — criado pela obra.** A c1 acrescentou a lavra à lista de chamadores do escritor e editou o selo que o brief mandava preservar. O selo ainda exige trava → juiz → escrita e rejeita chamadores fora da lista ampliada. Só o prefixo antigo é vigiado. O corte O143 autoriza a pauta com prazo. O aval que libera editar o selo fica [nao verificado]. `x_brief.md:35` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:16` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:265` · `app/docs/PROMPTS.md:600`
2. **Lavra C3 interrompida — criado pela obra.** Uma exceção na medida nova sai de `medir()` antes da gravação e deixa o snapshot anterior desatualizado. Reproduzi a ordem com dublê. A exceção na criação da pauta, por sua vez, sobe depois da gravação. `app/escala/services/previsto_cego.py:190` · `app/escala/management/commands/lavrar_previsto_cego.py:38` · `app/escala/management/commands/lavrar_previsto_cego.py:44`
3. **Dono desatualizado — criado pela obra.** Reproduzi em memória uma C14 antiga sobrescrevendo `BATIDA` de uma assinatura existente com `CADASTRO`. O ramo pula o desempate pelo juiz atual e pode trocar a ação oferecida pela C9. `app/docs/PROMPTS.md:1858` · `app/escala/services/cadastro_realidade.py:1227` · `app/escala/services/cadastro_realidade.py:1095`
4. **Pauta manual passa a calar o escritor antigo — criado para o prefixo novo.** Uma pauta manual ao DP com âncora de colaborador e início `Batida sem vínculo.` passa a valer como entrega, mesmo sem ser a pauta da O143. Em viva, pode suprimir também a pauta antiga. A colisão equivalente do prefixo antigo já estava na fila. `app/pautas/views.py:76` · `app/chamados/services/fabrica_da_celula.py:315` · `app/chamados/services/fabrica_da_celula.py:331` · `app/docs/BACKLOG.md:2752`

### D1–D12

- **D1 — sim.** Uma marca apurável basta. O mapa usa o dia do turno ou, sem turno que reclame a marca, o dia civil local. Se o vínculo termina na véspera civil da saída, a saída reclamada pelo turno coberto segue na véspera. O fim da vigência é inclusivo. `app/ponto/turnos.py:3114` · `app/ponto/turnos.py:3394` · `app/escala/alimentacao.py:294` · `app/escala/services/previsto_cego.py:148`
- **D2 — sim.** Três competências com limites inclusivos, tranca e entrega por competência do dia, e exclusões pelo estado na lavra. A consulta em lote equivale aos dois ramos atuais de afastamento. `app/escala/services/previsto_cego.py:126` · `app/escala/services/previsto_cego.py:185` · `app/ponto/services/afastado_avisa.py:38`
- **D3 — parcial.** `medir` produz os totais e a lista inteira, e o comando grava no mesmo snapshot. Em dados estáveis, trocar `situacao='ativo'` do SQL pelo filtro Python e passar a empresa em vez do PK preserva ativos, universo, total, causas e amostra. Permanecem a falha nova acima e o custo legado abaixo. `app/ponto/janelas.py:48` · `app/escala/services/previsto_cego.py:185` · `app/escala/services/previsto_cego.py:209` · `app/escala/services/previsto_cego.py:237`
- **D4 — sim.** A mensageria lê sem argumento e recebe o payload legado, inclusive os nomes que já constavam da amostra C3. A lista pede o nominal explicitamente. `app/api/views_mensageria.py:646` · `app/escala/services/previsto_cego.py:240` · `app/escala/services/previsto_cego.py:272` · `app/escala/services/cadastro_realidade.py:719`
- **D5 — parcial.** C14 publica `data` do turno e `dono_do_dia` para HTML, PDF e `dias_na_lista`, com recorte de empresa e sem supressão por pauta viva. A ausência do snapshot segue sinalizada. O conflito de dono acima altera assinaturas existentes. `app/escala/services/cadastro_realidade.py:720` · `app/escala/services/cadastro_realidade.py:736` · `app/escala/services/cadastro_realidade.py:1285` · `app/escala/views.py:539`
- **D6 — parcial.** O dry estima sem gravar. Duas lavras e `perguntar_pela_celula` usam a mesma trava de colaborador antes de deduplicar. Pauta viva antiga cala a nova. Fecho civil no dia do fato ou depois cala aquele dia. Dia posterior pode abrir a primeira elegível, em ordem. Vale a ressalva da pauta manual. `app/escala/management/commands/lavrar_previsto_cego.py:40` · `app/escala/management/commands/lavrar_previsto_cego.py:69` · `app/chamados/services/fabrica_da_celula.py:204` · `app/chamados/services/fabrica_da_celula.py:331` · `app/chamados/services/fabrica_da_celula.py:372`
- **D7 — sim.** A fábrica escreve ambos os prefixos e o seletor lê ambos, inclusive no histórico. `escrever` persiste o texto e o prazo, e a aba DP serializa os dois. `app/chamados/services/fabrica_da_celula.py:309` · `app/chamados/services/fabrica_da_celula.py:376` · `app/pautas/services.py:203` · `app/pautas/views.py:37`
- **D8 — sim com corte estável.** Fim inclusivo da competência + constante importada, com piso na data civil da lavra. O vencimento também é inclusivo, pois o contador usa `prazo < hoje`. `app/escala/management/commands/lavrar_previsto_cego.py:62` · `app/escala/management/commands/lavrar_previsto_cego.py:75` · `app/folha/management/commands/pre_fechamento.py:30` · `app/pautas/services.py:395`
- **D9 — sim.** O contador e o vigia contam a família viva por colaborador. O vigia também lê a C14 como dia na mesa do admin. Placar e espelho mantêm suas referências históricas ao C3. `app/chamados/services/fabrica_da_celula.py:343` · `app/chamados/management/commands/vigiar_fio_morto.py:251` · `app/chamados/services/vigia_fio.py:273` · `app/core/placar_estrutural.py:362` · `app/core/espelho_verdade.py:61`
- **D10 — sim para falha da pauta.** O snapshot é gravado primeiro. A criação usa a porta existente e a exceção sobe. `app/escala/management/commands/lavrar_previsto_cego.py:44` · `app/chamados/services/fabrica_da_celula.py:371`
- **D11 — não.** A lista de chamadores do selo foi editada. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25`
- **D12 — matriz presente.** O teste da API usa amostra C3 vazia e prova ausência do nome do caso novo. O teste das oito horas verifica o pareamento. Rubricas e valores da folha [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:36` · `app/escala/tests/test_o143_batida_sem_vinculo.py:98` · `app/escala/tests/test_o143_batida_sem_vinculo.py:255` · `app/escala/tests/test_o143_batida_sem_vinculo.py:320`

### FILA

1. **Consultas.** A obra acrescenta até três verificações de tranca e três de entrega por empresa, mais a carga em lote. Essa carga lê o histórico de batidas. A expedição consulta e trava por candidato. O N+1 do C3 com par e vínculo já existia, e o teste dá só uma marca aos cobertos. Total em frota [nao verificado]. `app/escala/services/previsto_cego.py:129` · `app/ponto/turnos.py:3167` · `app/escala/management/commands/lavrar_previsto_cego.py:69` · `app/escala/utils.py:2419` · `app/escala/tests/test_o143_batida_sem_vinculo.py:334`
2. **Mudança de corte — risco criado na expedição.** Cada lavra reclassifica pelo corte atual. Uma edição entre medir e enviar pode trocar a competência usada para o prazo, porque a empresa é relida. Pauta já criada guarda a data original. Corrida em banco [nao verificado]. `app/escala/services/previsto_cego.py:186` · `app/escala/management/commands/lavrar_previsto_cego.py:65` · `app/escala/management/commands/lavrar_previsto_cego.py:75`
3. **Tipos de `empresas` — limitação criada no leitor C14.** Lista, conjunto e queryset plano de PKs funcionam. Queryset de objetos `Empresa` exclui todas as C14. O C3 continua bruto nesse helper. Os chamadores HTML/PDF e vigia passam conjuntos de PKs. `app/escala/services/cadastro_realidade.py:723` · `app/escala/services/cadastro_realidade.py:737` · `app/escala/views.py:539` · `app/chamados/services/vigia_fio.py:193`
4. **C2 — cobertura do dublê.** A c2 só alterou testes. O E4 preserva as asserções de ordem e deduplicação, mas ignora o `Q`: confirmei que trocar `OR` por `AND` passa nele. O44 libera a leitura por arquivo. Na produção, a tranca só recorta C14 e suas pautas. As duas entradas de `CLASSIFICAR` usam a data civil da lavra. O pareamento continua na carga. `x_diff_c2.txt:1` · `app/chamados/tests/test_e4_c20.py:56` · `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:392` · `app/escala/services/previsto_cego.py:129` · `app/core/tests/test_medida_turno_do_par.py:381` · `app/ponto/turnos.py:3233`
5. **RED — lacuna de evidência da entrega.** O recorte c1 mostra `previsto` vivo, `noturno` e `retratada` tombando primeiro por contagem de consultas e `lista` com `KeyError`. Na c2, `volta rc=0` e o recorte do mutante mostra seis falhas, sem identificar a asserção-alvo. Confirmei com dublês que o patch por PK perde só o colaborador com previsto. A execução de cada mutante pelo motivo próprio fica [nao verificado]. `x_red_c1.txt:20` · `x_red_c1.txt:27` · `x_red.txt:1` · `app/escala/tests/test_o143_batida_sem_vinculo.py:160`

**Verificação.** Rodei 6 testes E4, 15 do Resolver e 60 checagens estruturais com classe-base de teste substituída. A sonda anterior registra 46 dias-colaborador, 45 fora da lista. O estado após a obra, a suíte com banco e o hash Git da cópia ficam [nao verificado]. `app/chamados/tests/test_e4_c20.py:52` · `app/ponto/tests/test_resolver_passa_na_frente.py:542` · `app/core/tests/test_medida_turno_do_par.py:632` · `x_dossie.md:19`

## 13/12 21:00 · sessao 08ab277f22ff · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: vermelho | proximo: definir se pista fora conta como ocupada e se a trava da fila livre pega o topo | onde: bin/suite.sh:501

**Texto minimo, pela tabela ONDE MORA**

1. **Entrada.** Em `CLAUDE.md:237`, troque `Passou nas tres = obra` por `(4) PECA PADRAO? Obra de bin/, .claude/, hook, wrapper, pista ou rito de pouso pergunta se ja existe peca padrao de mercado. Se existe, a obra e adota-la. Passou nas perguntas que cabem = obra`. Depois de `e fecha.` acrescente `Apos o pouso da PAR-PELO-TURNO, uma leitura do Codex lista bin/ no BACKLOG em tres baldes (troca por padrao, necessario, morto), com o custo em horas de cada um.` MENOS-E-MAIS e PADRAO-NA-CURA ja pedem simplicidade e padrao nomeado. O CONTRATO-DE-INSTRUMENTO continua exigivel para regra de pista nova, com cinco linhas no RELATO e uma conferencia Codex. `CLAUDE.md:109` `CLAUDE.md:61` `CLAUDE.md:175` `.claude/skills/fila-e-dossie/SKILL.md:36` `app/docs/PISTA.md:174`

2. **Pre-opus.** Em `.claude/skills/suite-e-pistas/SKILL.md:23`, depois do paragrafo `INTEIRA SO COM MOTIVO`, acrescente `Com pista3 e pista 2 sem vaga imediata por ocupacao, so despache a inteira de pre-opus depois do recorte e do verificador Codex verdes da mesma volta.` A VOLTA DO MEIO ja poe o recorte primeiro. O PRE-VERIFICADOR e Codex, e o opus final vem depois da inteira. A trava de conduta vale antes do despacho, inclusive se a rota acabaria na VM. A inteira de POUSO conserva a regra propria, so na pista. O registro antigo que ainda marca pouso na VM como vigente precisa alinhar o status ao corte posterior. `CLAUDE.md:101` `CLAUDE.md:146` `.claude/skills/cura-e-selos/SKILL.md:38` `.claude/skills/cura-e-selos/SKILL.md:50` `.claude/skills/suite-e-pistas/SKILL.md:16` `app/docs/CORTES.md:583` `app/docs/PROMPTS.md:3453`

3. **Fila livre.** Em `.claude/skills/fila-e-dossie/SKILL.md:29`, depois de `PAREI so em lei ou !`, acrescente `Com pista3 e pista 2 sem vaga imediata por ocupacao, na fila livre depois do topo da ORDEM VIVA, siga com entrada e dossie no Codex e adie construtor e suite de obra nova.` Essa frase entra como ressalva ao `puxa NA HORA` e ao `enche as livres` de VAGA-NUNCA-OCIOSA e CODEX-ASSUME. `Obra nova` ja delimita a trava. A protecao da obra em voo ja esta escrita. `CLAUDE.md:110` `.claude/skills/fila-e-dossie/SKILL.md:16` `.claude/skills/fila-e-dossie/SKILL.md:22` `.claude/skills/fila-e-dossie/SKILL.md:25` `.claude/skills/fila-e-dossie/SKILL.md:35`

4. **Volta superada.** Em `.claude/skills/paradas-e-avais/SKILL.md:53`, no item (a), apos `cancelar job na fila ou rodando de VOLTA SUPERADA da mesma obra`, acrescente `. Declarou a volta superada, cancele no ato a suite dela ainda rodando, pelo cancela no host do aceite`. O (a) ja autoriza cancelar job em fila ou rodando. O aval torna imediato o cancelamento da suite ainda rodando. O caso LOST consta na copia, e a rota registra host e job do aceite. `CLAUDE.md:110` `app/docs/PROMPTS.md:3892` `app/docs/RELATO.md:5150` `bin/suite.sh:678`

**Vagas e perguntas de lei**

- Sao **duas vagas por host**, em `pista3` e `pista` (pista 2). Vaga imediata significa `rodando + na fila < 2`. Com ambas cheias, o codigo tenta a menor estimativa dentro do limite de 30 min, ou menos se `--espera` baixar o limite. A leitura mais literal do aval exige **as duas pistas cheias**. `bin/suite.sh:506` `bin/suite.sh:514` `bin/suite.sh:553` `bin/suite.sh:589` `app/docs/PROMPTS.md:3426`
- **Uma pista fora e a outra cheia dispara as regras 2 e 3?** A) So com ocupacao confirmada nas duas, como na minuta. B) Sim, sempre que nenhuma pista tiver vaga imediata. O codigo distingue host fora de fila cheia. `bin/suite.sh:501` `bin/suite.sh:514` `bin/suite.sh:606`
- **A regra 3 segura tambem obra nova do topo da ORDEM VIVA?** A) So a fila depois do topo, como na minuta. B) Toda obra nova, inclusive a do topo. A escolha muda qual construtor pode sair com as pistas cheias. `.claude/skills/fila-e-dossie/SKILL.md:16` `.claude/skills/fila-e-dossie/SKILL.md:25` `x_aval.txt:1`

**Quem escreve e o que roda no pouso** [nao verificado]

- O texto espera o pouso da mudanca do wrapper e do disjuntor. A clausula ja atribui a construcao ao Codex para obra nova, com opus final completo e `APROVA-DIFF`. O wrapper da copia ainda grava so em `app/` e `bin/` e recusa `CLAUDE.md` e `.claude/` no inventario. `CLAUDE.md:297` `CLAUDE.md:302` `CLAUDE.md:304` `bin/codex_pergunta.sh:285` `bin/codex_pergunta.sh:1075` `bin/codex_pergunta.sh:1132`
- O selo que le as quatro mudancas e `test_claude_md_regras_preservadas.sh`, com `claude_md_linhas.ref` atualizado no mesmo commit. A bateria de host inclui `test_teto_construtores_fonte_unica.sh` para PARADA 6(c), `test_suite_sh.sh` para o comando canonico e os selos existentes de motivo, rota e pouso. No registro do corte como ato, entram `test_cortes_registrados.sh` e `test_leis_indice.sh`. `bin/tests/test_claude_md_regras_preservadas.sh:116` `bin/tests/test_teto_construtores_fonte_unica.sh:45` `bin/tests/test_suite_sh.sh:20` `bin/suite.sh:393` `bin/volta_intermediaria.sh:49` `bin/suite_impacto_host.sh:7` `bin/tests/test_suite_motivo.sh:2` `bin/tests/test_cortes_registrados.sh:16` `bin/tests/test_leis_indice.sh:5`

O anexo da a `inteira_j1` como superada as 20:42 e rodando as 20:49. O PRONTO pede commit e primeira aplicacao das quatro regras no RELATO. Estado atual da `inteira_j1`, host/job dela, hash Git da copia e resultados dos selos [nao verificado]. `x_aval.txt:1` [nao verificado]

## 13/12 20:57 · sessao 5a97aba564b4 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: alinhar a gravação do admin à ordem de travas e adiar o Web Push/FCM do repasse | onde: app/ponto/admin.py:18

### BLOQUEIO

1. **O POST fecha o ciclo do laudo c6a com lote e cron, mas cria um ciclo com o admin.** Lote, cron e POST agora pegam Colaborador antes de Disputa → Chamado → Justificativa. Já a edição do admin grava a Justificativa dentro da transação do formulário e o sinal tenta Empresa → Colaborador. Com célula existente e dia elegível, o POST pode segurar Colaborador esperando a Justificativa que o admin segura. Se o POST for a vítima, a exceção escapa da API. A porta administrativa é herdada e o par de concorrência com o POST é novo. Ocorrência, dinheiro errado, alteração de exportada e corrupção silenciosa [nao verificado]. `app/ponto/admin.py:18` · `app/config/urls.py:24` · `app/ponto/signals.py:204` · `app/ponto/services/cartorio.py:1081` · `app/api/views.py:1927` · `app/api/views.py:1952` · `app/ponto/services/justificativa.py:338` · `app/ponto/management/commands/processar_alertas_turno.py:397`
2. **O aviso à supervisão do laudo c6b foi corrigido. O aviso ao colaborador ainda pode escapar do rollback.** A lavra chama o emissor, que repassa a cobrança e pode enviar Web Push/FCM antes do commit. O envio é herdado. A obra ampliou a janela com o `atomic` do item e a c7 também pôs o sinal do POST dentro da transação da justificativa e do vínculo. Uma falha posterior pode deixar o colaborador com aviso de revisão sem a disputa correspondente. O teste registra só o aviso à supervisão e troca os dois envios ao colaborador por mocks. Dinheiro errado, alteração de exportada e ocorrência real [nao verificado]. `app/ponto/services/cartorio.py:2110` · `app/ponto/management/commands/detectar_ausencias.py:815` · `app/chamados/services/disputa_emissao.py:1334` · `app/chamados/services/disputa_emissao.py:1933` · `app/ponto/tests/test_dp_lote_api_e_push.py:90`

### FILA

1. **Vínculos e cron.** O POST pode devolver `ok` com uma pendente nova apontando para o chamado, enquanto o ponteiro inverso continua na terminal anterior. A guarda do apontamento ainda lê a instância antes da trava. O cron confirma a criação antes de anunciar e apontar, mas `pos_20` já registrado impede nova tentativa após falha. São caminhos herdados, com vínculo inconsistente silencioso possível. Efeito em dinheiro ou exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315` · `app/ponto/management/commands/processar_alertas_turno.py:410`
2. **Decisão terminal.** Retorno e saída informada ainda podem repor `pendente`. A materialização pode aprovar uma terminal e gerar batida. São escritores de produção herdados. A mudança de estado é demonstrável no código. Efeito financeiro ou em exportada [nao verificado]. `app/ponto/services/regularizacao.py:93` · `app/ponto/services/triagem_batida.py:264` · `app/ponto/services/justificativa.py:505` · `app/ponto/services/justificativa.py:543`
3. **Sinal de Batida.** Ausência e Justificativa preservam lavras anteriores com um savepoint por dia. Batida sob transação externa segue sem esse isolamento. A exposição é herdada. Resposta do chamador, escrita parcial efetiva, dinheiro errado e alteração de exportada [nao verificado]. `app/ponto/signals.py:104` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184`

### Demais verificações

- **Campos e significados.** App, web, cron, retorno e triagem escrevem `colaborador`, `data_turno`, `tipo` e `descricao` na criação ou atualização. A auto-rejeição também escreve `descricao`. O histórico do app e o painel DP exibem esses dados. DP e automações escrevem `status`. Só a decisão humana preenche os carimbos de autor e hora e, na rejeição, `motivo_rejeicao`. O modelo carimba criação e atualização. Cartório lê atualização como fato novo, enquanto o card DP a usa como data da decisão em linhas terminais. Folha lê o dia da aprovada. `app/api/views.py:1952` · `app/api/views.py:2039` · `app/ponto/views.py:1687` · `app/ponto/views.py:1815` · `app/ponto/services/justificativa.py:317` · `app/ponto/models.py:162` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:871`
- **Dia, texto e origem.** API, web e cron escrevem `chamado_origem`. O apontador grava `justificativa_relacionada` e `atualizado_em` no Chamado. DST lê os dois vínculos como união, a aprovação parte da origem e o fecho testa o ponteiro inverso. A busca lê módulo, estado vivo e dia pelo juiz existente, com prioridade à célula. O chamado de justificativa recebe texto e dia na abertura. A edição da justificativa atualiza o texto da própria linha. `app/ponto/services/justificativa.py:16` · `app/chamados/juizes.py:103` · `app/api/views.py:1935` · `app/ponto/views.py:1705` · `app/ponto/management/commands/processar_alertas_turno.py:399` · `app/chamados/services/vinculos.py:65` · `app/ponto/services/justificativa.py:54` · `app/ponto/services/justificativa.py:301` · `app/chamados/models.py:1333`
- **Ordem e 400.** Aprovações, rejeições, materialização, DST, sync, triagem e retorno serializam pelo Colaborador. O formulário web também começa por ele. Ausência ordinária pega Empresa → Colaborador → Ausência. Edição de Célula pega Colaborador → Célula. A lavra do POST adia o trecho que precisaria pedir Empresa depois de Colaborador. O 400 ambíguo sai antes de escrita e libera as travas ao fechar a transação externa. O topo acrescenta três `SELECT`s de trava. Censo de outros ciclos e custo total [nao verificado]. `app/api/views.py:1927` · `app/chamados/models.py:3201` · `app/ponto/views.py:1636` · `app/ponto/views.py:1871` · `app/ponto/services/justificativa.py:150` · `app/ponto/services/justificativa.py:363` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:701` · `app/ponto/services/cartorio.py:2426`
- **Exceção no POST.** Se escapar antes do commit, voltam a justificativa, o vínculo, o chamado criado no ato e as escritas da lavra na transação. O sucesso de 200 fica depois do `atomic`. Na base, uma falha no apontamento podia deixar chamado e justificativa já gravados. Erro absorvido pelo sinal desfaz a lavra daquele dia e permite confirmar a justificativa. Se a linha já foi decidida, o POST cria outra pendente com `batida_entrada=NULL`, permitida pelas duas chaves. Tela exibida pelo app em falha [nao verificado]. `app/api/views.py:1927` · `app/api/views.py:1952` · `app/ponto/models.py:190` · `app/ponto/signals.py:104`
- **Push da supervisão.** Uma chamada por passagem elegível do emissor, após o commit externo ou na hora em autocommit. Empresa, título, corpo e URL são os mesmos. Grupos e usuários são consultados na hora do envio, então a lista efetiva pode variar entre registro e commit. Exceção do envio registra `colab` no stderr. Falhas de Web Push tratadas internamente seguem a regra anterior. Entrega efetiva e envio único por chamado [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:787` · `app/chamados/push_utils.py:49` · `app/chamados/push_utils.py:89`
- **REDs e selos.** As duas corridas caem na base e no mutante 01 pela espera no Colaborador. O 02 cai pelos `update_fields`; o teste mede as colunas escritas. Na base, a corrida isolada permite sobrescrever os quatro campos da decisão. No 03, preserva os campos mas devolve o ID antigo. Base e 04 permitem o aviso antes do rollback. O selo sem banco conserva dia da célula, dia declarado e ambiguidade, com dublês novos para o `atomic` e a releitura. Na base, a asserção nova de chamada à trava falha antes das antigas. O C10 conserva a virada e perdeu a checagem simulada da ordem, hoje coberta em SQL. O recorte relata 150 verdes e os quatro mutantes mortos. Primeira asserção executada, suíte completa e identidade Git da cópia [nao verificado]. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:68` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:291` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:442` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:464` · `app/ponto/tests/test_dp_lote_api_e_push.py:106` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:138` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1193` · `x_red.txt:2`
- **Escopo.** A c7 reutiliza juiz e apontador e mantém a autenticação, o texto HTTP e a permissão do DP. O log do push ganha o ID solicitado. Na obra inteira, a contagem passa a deduplicar PK e distinguir já decididas, inexistentes e inválidas. Nova dispensa no selo sem banco [nao verificado]. `app/api/views.py:1898` · `app/api/views.py:1925` · `app/api/views.py:1972` · `app/ponto/views.py:1963` · `app/ponto/views.py:1974` · `app/ponto/management/commands/detectar_ausencias.py:800` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:143`

## 13/12 20:51 · sessao 25bd5e9b72e4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: bin/sombra.sh:618

```python
import json
import logging
import re
import sys
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core import feriados, regua_cct
from escala import alimentacao
from escala.models import EscalaColaborador
from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
from ponto import turnos
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import Motor12x36ComEscala, MotorBase
from ponto.services.dia_pago import CAMPOS
from ponto.services.fechamento import (
    MARCOS,
    apurar_por_fatia,
    marcos_da_competencia,
    recalcular_fechamento_mes,
)

# x_motor_casos_he.py.txt:12 e x_casos_medidos.txt:2
ALVO = (
    (278, 2, 8, "2026-07-24"),
    (442, 2, 8, "2026-08-19"),
    (570, 2, 9, "2026-08-22"),
    (820, 2, 9, "2026-09-03"),
    (876, 3, 9, "2026-09-13"),
    (599, 2, 10, "2026-10-16"),
    (788, 2, 10, "2026-09-30"),
    (992, 2, 10, "2026-10-16"),
)
ANO = 2026
UM = timedelta(days=1)
PAD = 3 * UM
EC820 = {949, 1380}
TIPOS = {"E", "S"}
PAPEIS_ATA = {"E", "S", "Ei", "Si", "X", "Xi"}
DECISOES = {"autorizado", "nao", "desconhecida"}
CARIMBO = re.compile(r"(?:relogio|legais|semanal_44|\?)"
                     r"\|p5h=[01?]\|hr=[01?]\|fd=[01?]")


def codigo(valor, permitidos):
    return valor if valor in permitidos else None


def valor_json(valor):
    if isinstance(valor, datetime):
        return (timezone.localtime(valor) if timezone.is_aware(valor) else valor).isoformat()
    if isinstance(valor, (date, time)):
        return valor.isoformat()
    if isinstance(valor, Decimal):
        return float(valor)
    raise TypeError(type(valor).__name__)


def marca(batida):
    if batida is None:
        return None
    return {"id": turnos.identidade_da_batida(batida), "instante": batida.timestamp}


def dias(de, ate):
    return (de + i * UM for i in range((ate - de).days + 1))


def lote_do_caso(colab, dia):
    # app/ponto/turnos.py:3188
    de = timezone.make_aware(datetime.combine(dia - UM, time.min))
    ate = timezone.make_aware(datetime.combine(dia + UM, time.max))
    return list(turnos.batidas_apuraveis(colab, de, ate).order_by("timestamp", "pk"))


def batidas_publicadas(lote):
    return [
        dict(marca(b), pk=b.pk, tipo=codigo(b.tipo, TIPOS), intervalo=b.is_intervalo)
        for b in lote
    ]


def cadastro(colab, de, ate, incluir=()):
    celulas = alimentacao.celulas_do_periodo([colab.pk], de, ate)
    ids = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
    escalas = alimentacao.escalas_do_periodo(colab.pk, de, ate, mais=ids.union(incluir))
    return celulas, sorted(escalas, key=lambda ec: ec.data_inicio)


def dna_do_dia(colab, dia, celulas, escalas, folgas=None):
    # app/escala/models.py:1109 e app/escala/utils.py:2370
    cel = celulas.get((colab.pk, dia))
    dna = (cel.dna or {}) if cel else {}
    dono = alimentacao.vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
    marcos = dna.get("marcos") or {}
    return dict(
        dia=dia, celula=cel.pk if cel else None, trabalha=cel.trabalha if cel else None,
        geradora=cel.escala_geradora_id if cel else None, vinculo=dono.pk if dono else None,
        dna_versao=dna.get("dna_versao"), dna_intervalo_livre=dna.get("intervalo_livre"),
        dna_marcos={k: marcos.get(k) for _, k in CelulaDia.chaves_do_turno()},
        previsto=minutos_previstos_do_dia(colab, dia, celulas=celulas, folgas=folgas, escalas=escalas),
        intervalo_declarado=intervalo_declarado_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas),
        cadastros=[
            dict(vinculo=ec.pk, tipo_escala=ec.tipo_escala_id, ciclo=ec.tipo_escala.tipo_ciclo,
                 vigencia=[ec.data_inicio, ec.data_fim],
                 cobre=alimentacao.vinculo_cobre_a_data(ec, dia),
                 marcos_hi_hf_hii_hfi=ec.marcos_do_dia(dia, celulas=celulas))
            for ec in escalas
            if ec.pk in (EC820 if colab.pk == 820 else ())
            or alimentacao.vinculo_cobre_a_data(ec, dia)
        ],
    )


def linha_financeira(obj, extras=()):
    if obj is None:
        return None
    return {k: getattr(obj, k) for k in ("pk", *CAMPOS, *extras) if hasattr(obj, k)}


def gravado(colab, mes, dia):
    # app/ponto/models.py:315,401 e app/ponto/services/dia_pago.py:399
    consulta = DiaPago.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO)
    consulta = consulta.filter(Q(data=dia, tipo=DiaPago.TIPO_DIA) | Q(tipo=DiaPago.TIPO_AJUSTE))
    linhas = []
    for linha in consulta.order_by("tipo", "versao", "pk"):
        linhas.append(dict(
            linha_financeira(linha, ("data", "lavrado_em", "furo_apurado")),
            tipo=codigo(linha.tipo, {DiaPago.TIPO_DIA, DiaPago.TIPO_AJUSTE}),
            versao=codigo(linha.versao, {"motor", "oraculo"}),
            versao_motor=linha.versao_motor if CARIMBO.fullmatch(linha.versao_motor or "") else None,
        ))
    mensal = FechamentoMensal.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO).first()
    valor = linha_financeira(mensal, ("horas_extras", "turnos_abertos", "semanas_dsr_ok",
                                     "semanas_dsr_perdido", "derivado_em", "atualizado_em"))
    if valor is not None:
        valor["status"] = codigo(mensal.status, {"aberto", "aprovado", "exportado"})
    marcos = marcos_da_competencia(colab.empresa_id, mes, ANO)
    return dict(dia_pago=linhas, mensal=valor, marcos_competencia={k: marcos[k] for k in MARCOS})


def decisoes_vigentes(colab, de, ate):
    # app/ponto/models.py:1282 e app/ponto/motor_calculo_v2.py:1643
    qs = DecisaoHE.objects.vigentes().filter(colaborador_id=colab.pk, data__range=(de, ate))
    return [
        dict(pk=d.pk, dia=d.data, estado=codigo(d.estado, DECISOES),
             origem=codigo(d.origem, {"admin", "sistema"}), minutos=d.minutos_na_decisao,
             decidida_em=d.decidida_em, atualizada_em=d.atualizada_em)
        for d in qs.order_by("data", "pk")
    ]


class Observacao:
    # x_motor_casos_he.py.txt:19 e app/ponto/services/fechamento.py:369,418,456
    def __init__(self):
        self.juizos = []
        self.fatias = []
        self.reguas = {}
        self.convencoes = {}
        self.apuracao = None

    def perfil(self, frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        codigo_frame = frame.f_code
        locais = frame.f_locals
        pai = frame.f_back

        if codigo_frame is regua_cct.regua_para.__code__ and pai is not None:
            if pai.f_code is regua_cct.get_motor_cct.__code__:
                sindicato = locais.get("sind")
                self.convencoes[id(pai)] = sindicato.pk if sindicato else None
        elif codigo_frame is regua_cct.get_motor_cct.__code__:
            self.reguas[retorno] = (
                locais["competencia"], bool(locais["ativa"]), self.convencoes.pop(id(frame), None),
            )
        elif codigo_frame is MotorBase._turnos_do_juiz.__code__:
            vinculo = locais["escala_colaborador"]
            self.juizos.append((
                locais["self"], vinculo, locais["data_ini"], locais["data_fim"], retorno,
                1 if pai and pai.f_code is apurar_por_fatia.__code__ else 0,
            ))
        elif codigo_frame is MotorBase.calcular_mes.__code__ and pai is not None:
            if pai.f_code is apurar_por_fatia.__code__:
                self.fatias.append((
                    locais["self"], locais["escala_colaborador"], locais["data_ini"],
                    locais["data_fim"], retorno, tuple(locais["jornadas_he"]),
                ))
        elif codigo_frame is apurar_por_fatia.__code__:
            self.apuracao = retorno

    @contextmanager
    def ativo(self):
        anterior = sys.getprofile()
        try:
            sys.setprofile(self.perfil)
            yield
        finally:
            sys.setprofile(anterior)


def teto(c9):
    return None if c9 is None else c9._asdict()


def par_no_recorte(identidade, ids):
    return bool(identidade and any(ponta in ids for ponta in identidade))


def juizo_publicado(turno, vinculo):
    # app/ponto/turnos.py:43,515,1324,1613
    pausas = turnos.intervalos_do_turno(turno, com_batidas=True)
    return dict(
        dia=turno.data_turno, vinculo=vinculo, par=turno.identidade,
        entrada=marca(turno.entrada), saida=marca(turno.saida),
        aberto=turno.aberto, cruza_meia_noite=turno.cross_meianoite,
        fecho_posicional=turno.fecho_posicional, saida_posicional=turno.saida_posicional,
        c9=teto(turno.c9), pausas=[(marca(a), marca(z)) for a, z in pausas],
        marcas=[
            dict(marca(b), entrada=b is turno.entrada, saida=b is turno.saida,
                 papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                 interna_pelo_juiz=bool(getattr(b, "_intra_dur", False)))
            for b in turno.batidas
        ],
    )


def pontas_publicadas(periodo):
    return [
        dict(par=m.ponta.identidade, batida=m.ponta.batida, marco=m.ponta.marco,
             sentido=codigo(m.ponta.sentido, {"antes", "depois", "entrada", "saida", "E", "S"}),
             decisao=codigo(m.ponta.decisao, DECISOES), medida=m.medida, pendente=m.pendente)
        for m in periodo.medidas_das_pontas
    ]


def par_publicado(motor, esc, resultado, periodo):
    # app/ponto/motor_calculo_v2.py:220,1153,2059,2109,3175,3344
    dia = resultado.dia_da_jornada.get(id(periodo))
    identidade = periodo.identidade_par
    julgado = motor._turnos_por_par_calc.get(identidade)
    trechos = periodo.particao_do_par
    grupo = periodo.grupo_he
    return dict(
        dia=dia, vinculo=esc.pk, par=identidade, entrada=periodo.entrada, saida=periodo.saida,
        aberto=periodo.turno_aberto, folga=periodo.folga_trabalhada, c9=teto(periodo.c9),
        estado=periodo.estado_par,
        dia_juiz=julgado.data_turno if julgado else None,
        par_juiz=julgado.identidade if julgado else None,
        saida_juiz=marca(julgado.saida) if julgado else None,
        envelope=identidade == julgado.identidade if julgado else None,
        grupo_he=dict(entrada=grupo[0], par=grupo[1]) if grupo else None,
        previsto=motor._jornada_do_dia(dia) if dia else None,
        intervalo_declarado=motor._intervalo_descontado_no_dia(dia) if dia else None,
        decisao_aplicada=codigo(motor._decisao_he_no_dia(dia), DECISOES) if dia else None,
        pausa_julgada=periodo.pausa_julgada, pausa_descontada=periodo.intra_descontada,
        intra_devida=periodo.intra_devida, intra_indenizada=periodo.minutos_intrajornada_indenizada,
        trabalhado=periodo.minutos_trabalhados, base=periodo.minutos_base_da_he,
        fim_base=periodo.saida_da_base_da_he, fora_janela=periodo.minutos_fora_janela,
        noturno_relogio=periodo.minutos_noturnos_relogio,
        noturno_legal=periodo.minutos_noturnos_legais,
        he50=periodo.minutos_extra_50, he100=periodo.minutos_extra_100,
        he100_feriado=periodo.minutos_extra_100_feriado,
        he50_noturna=periodo.minutos_extra_50_noturna, he100_noturna=periodo.minutos_extra_100_noturna,
        cauda_autorizada=periodo.minutos_cauda_autorizada,
        cauda_autorizada_noturna=periodo.minutos_noturnos_da_cauda_autorizada,
        retirada_dobra=periodo.minutos_retirados_da_dobra, banco=periodo.contribuicao_ao_banco,
        pontas=pontas_publicadas(periodo),
        particao=[
            dict(inicio=t.inicio, fim=t.fim, papel=t.papel, par=t.par[2],
                 creditado=t.papel in ("base", "cauda"),
                 pausa_julgada=t.pausa_julgada, pausa_descontada=t.pausa_descontada,
                 vao_sem_gozo=t.vao_sem_gozo)
            for t in trechos
        ],
    )


def publicar(obs, colab, dia, lote, emitir):
    if obs.apuracao is None or not obs.fatias:
        raise LookupError
    ids = {turnos.identidade_da_batida(b) for b in lote}
    def perto(turno):
        return turno.data_turno == dia or any(turnos.identidade_da_batida(b) in ids for b in turno.batidas)

    dias_decisao = {dia - UM, dia, dia + UM}
    for motor, esc, de, ate, julgados, modo in obs.juizos:
        selecionados = [t for t in julgados if perto(t)]
        if not selecionados and not (colab.pk == 820 and esc and esc.pk in EC820 and modo == 2):
            continue
        usadas = {turnos.identidade_da_batida(b) for t in selecionados for b in t.batidas}
        emitir("JUIZ", modo=modo, fatia=[de, ate], vinculo=esc.pk if esc else None,
               motor=type(motor).__name__, envelope_max_s=turnos.ENVELOPE_FECHO_SEGUNDOS,
               atas_recusadas=sorted(d for d in julgados.atas_recusadas if dia - UM <= d <= dia + UM),
               turnos=[juizo_publicado(t, esc.pk if esc else None) for t in selecionados],
               marcas_sem_turno=[
                   dict(marca(b), papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                        eco=bool(getattr(b, "_eco_flush", False)))
                   for b in julgados.batidas
                   if turnos.identidade_da_batida(b) in ids - usadas
               ])

    elegiveis = 0
    fechados = set()
    for motor, esc, de, ate, resultado, grupos in obs.fatias:
        pares = [p for p in periodos_do_resultado(resultado)
                 if resultado.dia_da_jornada.get(id(p)) == dia or par_no_recorte(p.identidade_par, ids)]
        if not pares and not de <= dia <= ate:
            continue
        data_regua, ativa, convencao = obs.reguas[motor]
        versao = motor._versao_he_para(dia)
        elegiveis += int(type(motor) is Motor12x36ComEscala
                         and esc.tipo_escala.tipo_ciclo == "12x36" and versao == 6)
        emitir("REGUA", fatia=[de, ate], data_regua=data_regua, vinculo=esc.pk,
               motor=type(motor).__name__, ciclo=esc.tipo_escala.tipo_ciclo, versao_he=versao,
               regime=codigo(colab.empresa.regime_trabalhista, {"clt", "cct"}),
               cct_ativa=ativa, convencao_id=convencao, prorrogacao=motor.prorrogacao_noturna_pos5h,
               fator=motor.fator_hora_noturna, feriado=motor.eh_feriado(dia),
               dobra=motor._feriado_dobra_no_dia(dia), dobra_cadastrada=motor.feriado_em_dobra)
        for p in pares:
            linha = par_publicado(motor, esc, resultado, p)
            if linha["dia"] is not None:
                dias_decisao.add(linha["dia"])
            if linha["dia"] == dia and p.saida is not None and not p.turno_aberto:
                fechados.add(p.identidade_par)
            emitir("PAR", fatia=de, **linha)
        for d, grupo in grupos:
            if d == dia or any(par_no_recorte(p.identidade_par, ids) for p, _ in grupo):
                emitir("GRUPO", fatia=de, dia=d, vinculo=esc.pk,
                       membros=[{"par": p.identidade_par, "base": base} for p, base in grupo])

    r = obs.apuracao.resultado
    emitir("APURACAO", fechados_no_dia=len(fechados), fatias_elegiveis=elegiveis,
           saldo_banco_motor_h=r.saldo_banco_horas, reflexo_dsr_motor_h=r.horas_reflexo_dsr,
           anomalias=len(r.anomalias))
    emitir("DECISAO", linhas=decisoes_vigentes(colab, min(dias_decisao), max(dias_decisao)))
    return elegiveis


def perguntar_820(obs, colab, dia, lote, celulas, escalas, montar):
    if colab.pk != 820:
        return
    por_id = {ec.pk: ec for ec in escalas}
    for pk in sorted(EC820):
        ec = por_id[pk]
        de, ate = dia - UM, dia + UM
        motor = montar(ec, de, ate)
        julgamento = motor._turnos_do_juiz(lote, de, ate, ec.tipo_escala, ec, colab.pk)
        obs.juizos.append((motor, ec, de, ate, julgamento, 2))


def fabricar(colab, ini, fim, celulas, escalas, folgas, calendario, vinculo_em_memoria=False):
    # Interfaces de alimentação em app/ponto/services/fechamento.py:947 e
    # app/ponto/services/espelho.py:1077. A fábrica continua dona dos parâmetros.
    def montar(esc, de, ate):
        previstos = {d for d in dias(de, ate)
                     if esc.eh_dia_trabalho(d, celulas=celulas, folgas=folgas)}
        motor = regua_cct.get_motor_cct(
            colab, de, tipo_escala=esc.tipo_escala, feriados=calendario,
            datas_previstas_trabalho=previstos,
        )
        motor.celulas_alimentadas = celulas
        motor.folgas_alimentadas = folgas
        if vinculo_em_memoria:
            for d in dias(ini - PAD, fim + PAD):
                motor._previsto_min[d] = minutos_previstos_do_dia(
                    colab, d, celulas=celulas, folgas=folgas, escalas=escalas)
                motor._intervalo_desc_min[d] = intervalo_declarado_do_dia(
                    colab, d, celulas=celulas, folgas=folgas, escalas=escalas)
        return motor

    return montar


def historico(colab, mes, dia, emitir):
    lote = lote_do_caso(colab, dia)
    emitir("BATIDA", linhas=batidas_publicadas(lote))
    emitir("GRAVADO", **gravado(colab, mes, dia))
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)
    celulas, escalas = cadastro(colab, ini - PAD, fim + PAD, EC820 if colab.pk == 820 else ())
    for d in dias(dia - UM, dia + UM):
        emitir("DNA", **dna_do_dia(colab, d, celulas, escalas))

    obs = Observacao()
    with obs.ativo():
        devido = recalcular_fechamento_mes(
            mes, ANO, empresa_id=colab.empresa_id, colaborador_ids=[colab.pk],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            retornar_objeto=True, propagar_falha=True, agora=timezone.now(),
        )
        if colab.pk == 820:
            calendario = feriados.feriados_do_colab(colab, ini - PAD, fim + PAD,
                                                    vinculos=escalas, celulas=celulas)
            montar = fabricar(colab, ini, fim, celulas, escalas, None, calendario)
            perguntar_820(obs, colab, dia, lote, celulas, escalas, montar)
    publicar(obs, colab, dia, lote, emitir)
    emitir("DEVIDO", mensal=linha_financeira(devido.get(colab.pk)))


def deslocar_instante(instante, salto):
    local = timezone.localtime(instante)
    return timezone.make_aware(local.replace(tzinfo=None) + salto, timezone.get_current_timezone())


def deslocar_blob(obj, salto):
    # Datas das lâmpadas em app/ponto/management/commands/gerar_celulas.py:69.
    # A ata também pode carregar instante_batida, app/escala/utils.py:335.
    if isinstance(obj, list):
        return [deslocar_blob(v, salto) for v in obj]
    if isinstance(obj, dict):
        novo = {}
        for k, v in obj.items():
            if k in {"instante", "instante_batida"} and isinstance(v, str):
                instante = datetime.fromisoformat(v)
                novo[k] = (deslocar_instante(instante, salto) if timezone.is_aware(instante)
                           else instante + salto).isoformat()
            else:
                novo[k] = deslocar_blob(v, salto)
        return novo
    return obj


def transposto(colab, mes, origem, emitir):
    # x_casos_e_itens.md:26. A semana inteira preserva o dia da semana.
    alvo = 11 if mes in (8, 9) else 12
    ini, fim = janela_fechamento(alvo, ANO, colab.empresa)
    ini_origem, _ = janela_fechamento(mes, ANO, colab.empresa)
    salto = timedelta(weeks=round((ini - ini_origem).days / 7))
    dia = origem + salto
    if janela_atual(dia, colab.empresa) != (ini, fim):
        raise ValueError
    emitir("DESTINO", origem=origem, dia=dia, competencia=alvo, janela=[ini, fim], salto_dias=salto.days)

 

[truncado em 20000 de 26649 caracteres]

## 13/12 20:46 · sessao 0c4742bc56c3 · DIA-ERRO-ENTRADA-DA-SAIDA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: rodar a sonda e medir a exposicao no TXT entregue | onde: app/ponto/services/justificativa.py:173

O envelope aceita um arquivo do chamador e a opção `--sombra`. Recusa argumentos extras, caminho iniciado por `-`, arquivo inexistente ou que não consegue abrir, dono divergente e árvore sem `manage.py`. Executa no schema `juliani` com a role `leitor` e devolve stdout e stderr combinados, com filtro de avisos. O wrapper do Codex raspa essa saída antes de anexá-la. O envelope mantém arquivo de credencial e trilha próprios. [bin/sonda_leitura.sh:65](/home/ronald/codex_ws/9dc391ff329f2d0ae228e97cea00acc407095b78/bin/sonda_leitura.sh:65) · `bin/sonda_leitura.sh:84` · `bin/sonda_leitura.sh:134` · `bin/sonda_leitura.sh:233` · `bin/sonda_leitura.sh:249` · `bin/codex_pergunta.sh:872`

**Universo.** A lê todas as pendentes com saída informada e vínculo de batida gerada nulo. B usa `aprovada_em` desde 01/10/2026, inclusive, no fuso do projeto. Aprovadas com saída e sem carimbo ficam num contador à parte. A empresa é a do cadastro atual. A sonda carrega o histórico apurável inteiro dos colaboradores de A e dos de B com vínculo gerado, em lotes de 32. `app/ponto/models.py:140` · `app/ponto/models.py:168` · `app/colaboradores/models.py:321` · `app/config/settings/base.py:94` · `app/ponto/turnos.py:3001` · `app/ponto/turnos.py:3149`

**Leitura do JSON.** `empresa_id: null` é o total, e os pares distintos usam o `data_turno` gravado. B separa a saída informada em dia posterior ao gravado. C também mostra a virada do par canônico quando ele existe e a entrega K6 das competências gravada, canônica e civil. A competência sai como `[AAAAMM, entregue]`. Nas amostras de B, cada linha traz o ID do colaborador, a virada do par canônico e essas três competências, nessa ordem. `app/ponto/models.py:148` · `app/ponto/turnos.py:319` · `app/ponto/turnos.py:3233` · `app/ponto/janelas.py:69` · `app/folha/export.py:668`

A aprovação pode ficar sem vínculo de saída, e o campo também é limpo se a batida vinculada for apagada. A justificativa guarda o carimbo da aprovação, e o serviço tenta enviar o aviso. O recebimento do aviso, o estado na data da aprovação e o impacto financeiro estão **[nao verificado]**. Conferi a sintaxe e a agregação com dados simulados. A execução no Django e os números de produção estão **[nao verificado]**. `app/ponto/models.py:168` · `app/ponto/services/justificativa.py:173` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:259`

```python
import json
import logging
from collections import defaultdict
from datetime import datetime
from heapq import merge
from itertools import chain, islice, zip_longest
from operator import attrgetter
from types import SimpleNamespace

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.janelas import janela_atual
from ponto.models import Justificativa
from ponto.turnos import (
    _carregar_dias_das_batidas,
    _versao_reapresentada,
    batidas_apuraveis,
    data_local,
)

LIMITE = 30
LOTE = 32
A_GRUPOS = (
    'A_universo', 'A_entrada_apuravel', 'A_vinculo_ausente',
    'A_vinculo_retratado', 'A_vinculo_outro_colaborador', 'A_vinculo_tipo_invalido',
    'A_vinculo_inapuravel', 'A_saida_sem_par', 'A_dia_divergente',
    'A_sem_par_ou_dia_divergente', 'A_afetadas',
)
B_GRUPOS = (
    'B_universo', 'B_sem_batida_gerada', 'B_gerada_vinculo_invalido',
    'B_gerada_retratada', 'B_dia_canonico_indisponivel',
    'B_dia_divergente', 'B_dia_confere',
)
VIRADAS = ('com_virada_informada', 'sem_virada_informada')


class Contagem:
    def __init__(self):
        self.n = 0
        self.pares = set()
        self.casos = []

    def incluir(self, j, caso=None):
        self.n += 1
        self.pares.add((j.colaborador_id, j.data_turno))
        if caso is not None and len(self.casos) < LIMITE:
            self.casos.append(caso)

    def resultado(self):
        saida = dict(
            justificativas=self.n,
            colaboradores=len({c for c, _ in self.pares}),
            pares_colaborador_dia_gravado=len(self.pares),
        )
        if self.casos:
            saida.update(casos=self.casos, casos_omitidos=self.n - len(self.casos))
        return saida


def problemas_entrada(j):
    entrada = j.batida_entrada
    if entrada is None:
        return ['A_vinculo_ausente']
    return [grupo for grupo, problema in (
        ('A_vinculo_retratado', not batidas_apuraveis(None, batidas=[entrada])),
        ('A_vinculo_outro_colaborador', entrada.colaborador_id != j.colaborador_id),
        ('A_vinculo_tipo_invalido', entrada.tipo != 'E'),
    ) if problema]


def competencias(j, empresa, canonico, civil):
    chaves = []
    for dia in (j.data_turno, canonico, civil):
        if dia is None:
            chaves.append(None)
        else:
            _, fim = janela_atual(dia, empresa)
            chaves.append((empresa.pk, fim.month, fim.year))
    return tuple(chaves)


def entregas_em_lote(chaves):
    if not chaves:
        return {}
    empresas, meses, anos = map(set, zip(*chaves))
    registros = ExportacaoDominio.objects.filter(
        empresa_id__in=empresas, mes__in=meses, ano__in=anos,
    ).only('empresa', 'mes', 'ano', 'gerado_em', 'invalidada_em').order_by()
    por_chave = defaultdict(list)
    registros = [r for r in registros if (r.empresa_id, r.mes, r.ano) in chaves]
    for r in anotar_vigencia(registros):
        por_chave[r.empresa_id, r.mes, r.ano].append(r)
    return {k: competencia_entregue(*k, exportacoes=por_chave[k]) for k in chaves}


def medir():
    empresas = Empresa.objects.only('dia_inicio_competencia').in_bulk()
    corte = timezone.make_aware(datetime(2026, 10, 1))
    pendente = Q(status='pendente', batida_gerada__isnull=True)
    aprovada = Q(status='aprovada') & (
        Q(aprovada_em__gte=corte) | Q(aprovada_em__isnull=True)
    )
    qs = (
        Justificativa.objects.filter(pendente | aprovada, saida_informada__isnull=False)
        .select_related('colaborador', 'batida_entrada', 'batida_gerada')
        .only(
            'status', 'aprovada_em', 'data_turno', 'saida_informada',
            'colaborador__empresa', 'batida_entrada__colaborador',
            'batida_entrada__tipo', 'batida_entrada__retratada_em',
            'batida_gerada__colaborador', 'batida_gerada__tipo',
            'batida_gerada__retratada_em', 'batida_gerada__timestamp',
        )
        .order_by('pk')
    )
    por_colab = defaultdict(list)
    for j in qs.iterator(chunk_size=1000):
        por_colab[j.colaborador_id].append(j)

    grupos = defaultdict(lambda: defaultdict(Contagem))
    por_competencia = defaultdict(lambda: defaultdict(Contagem))

    def marcar(j, grupo, caso=None):
        for escopo in (None, j.colaborador.empresa_id):
            grupos[escopo][grupo].incluir(j, caso)

    achados_b = []
    universo_historico = dict(colaboradores=0, batidas_apuraveis=0, tentativas_distintas=0)
    colaboradores = iter(sorted(por_colab))
    while ids := list(islice(colaboradores, LOTE)):
        tentativas = defaultdict(lambda: defaultdict(list))
        aprovadas = []
        for cid in ids:
            for j in por_colab.pop(cid):
                if j.status == 'pendente':
                    tentativas[cid][j.saida_informada].append(j)
                elif j.aprovada_em is not None:
                    aprovadas.append(j)
                else:
                    marcar(j, 'B_fora_do_recorte_sem_aprovada_em')

        ids_b = {j.colaborador_id for j in aprovadas if j.batida_gerada_id is not None}
        ids_historico = ids_b | tentativas.keys()
        historico = defaultdict(list)
        if ids_historico:
            bats = (
                batidas_apuraveis(None).filter(colaborador_id__in=ids_historico)
                .order_by('colaborador_id', 'timestamp', 'pk')
            )
            for b in bats.iterator(chunk_size=2000):
                historico[b.colaborador_id].append(b)
            universo_historico['colaboradores'] += len(ids_historico)
            universo_historico['batidas_apuraveis'] += sum(map(len, historico.values()))

        mapas = _carregar_dias_das_batidas(ids_b, batidas_lidas={None: historico}) if ids_b else {}
        viradas_no_par = {
            (cid, t.saida.pk, t.data_turno): t.cross_meianoite
            for cid, (turnos, _) in mapas.items()
            for t in turnos if t.entrada is not None and t.saida is not None
        }
        for j in aprovadas:
            virada = VIRADAS[0] if data_local(j.saida_informada) > j.data_turno else VIRADAS[1]
            marcar(j, 'B_universo')
            marcar(j, ('B_universo', virada))
            b = j.batida_gerada
            dia = None
            virada_canonica = None
            civil = data_local(j.saida_informada)
            if b is None:
                grupo = 'B_sem_batida_gerada'
            elif b.tipo != 'S' or b.colaborador_id != j.colaborador_id:
                grupo = 'B_gerada_vinculo_invalido'
            else:
                civil = data_local(b.timestamp)
                _, dias = mapas.get(j.colaborador_id, ((), {}))
                dia = dias.get(b.pk)
                virada_canonica = viradas_no_par.get((j.colaborador_id, b.pk, dia))
                if not batidas_apuraveis(None, batidas=[b]):
                    grupo = 'B_gerada_retratada'
                elif dia is None:
                    grupo = 'B_dia_canonico_indisponivel'
                elif dia != j.data_turno:
                    grupo = 'B_dia_divergente'
                else:
                    marcar(j, 'B_dia_confere')
                    marcar(j, ('B_dia_confere', virada))
                    continue
            marcar(j, 'afetadas_A_ou_B')
            chaves = competencias(j, empresas[j.colaborador.empresa_id], dia, civil)
            achados_b.append((j, grupo, virada, virada_canonica, chaves))

        # Uma tentativa T1 por colaborador por rodada, depois das gravadas no empate.
        rodadas = zip_longest(*(por_instante.items() for por_instante in tentativas.values()))
        for rodada in rodadas:
            ativas = {cid: item for cid, item in zip(tentativas, rodada) if item is not None}
            universo_historico['tentativas_distintas'] += len(ativas)
            versoes = []
            for cid, (instante, _) in ativas.items():
                tentativa = _versao_reapresentada(
                    SimpleNamespace(pk=None, colaborador_id=cid, timestamp=instante, tipo='S')
                )
                versoes.append(merge(historico[cid], (tentativa,), key=attrgetter('timestamp')))
            simuladas = _carregar_dias_das_batidas(
                ativas, batidas_exibicao=chain.from_iterable(versoes),
            )
            for cid, (_, justificativas) in ativas.items():
                turnos, dias = simuladas[cid]
                com_par = any(
                    t.entrada is not None and t.saida is not None and t.saida.pk is None
                    for t in turnos
                )
                for j in justificativas:
                    marcar(j, 'A_universo')
                    problemas = problemas_entrada(j)
                    if problemas:
                        marcar(j, 'A_vinculo_inapuravel')
                    for grupo in problemas or ['A_entrada_apuravel']:
                        marcar(j, grupo)
                    dia_diverge = dias[None] != j.data_turno
                    if not com_par:
                        marcar(j, 'A_saida_sem_par')
                    if dia_diverge:
                        marcar(j, 'A_dia_divergente')
                    if not com_par or dia_diverge:
                        marcar(j, 'A_sem_par_ou_dia_divergente')
                    if problemas or not com_par or dia_diverge:
                        marcar(j, 'A_afetadas', j.colaborador_id)
                        marcar(j, 'afetadas_A_ou_B')

    entregas = entregas_em_lote({k for *_, chaves in achados_b for k in chaves if k is not None})
    for j, grupo, virada, virada_canonica, chaves in achados_b:
        comps = tuple(
            (k[2] * 100 + k[1], entregas[k]) if k is not None else (None, None)
            for k in chaves
        )
        marcar(j, grupo)
        marcar(j, (grupo, virada), (j.colaborador_id, virada_canonica, *comps))
        for escopo in (None, j.colaborador.empresa_id):
            por_competencia[escopo][grupo, virada, virada_canonica, comps].incluir(j)
        if any(entregue is True for _, entregue in comps):
            marcar(j, 'C_alguma_competencia_entregue')

    saida = [dict(universo_historico=universo_historico)]
    for escopo in (None, *sorted(empresas)):
        g = grupos[escopo]
        saida.append(dict(
            empresa_id=escopo,
            A={nome: g[nome].resultado() for nome in A_GRUPOS},
            B={
                nome: dict(total=g[nome].resultado(),
                           **{v: g[nome, v].resultado() for v in VIRADAS})
                for nome in B_GRUPOS
            },
            B_fora_do_recorte_sem_aprovada_em=g['B_fora_do_recorte_sem_aprovada_em'].resultado(),
            C=[
                dict(grupo=nome, virada=v, virada_no_par_canonico=vc,
                     gravada=c[0], canonica=c[1], civil=c[2], **contagem.resultado())
                for (nome, v, vc, c), contagem in por_competencia[escopo].items()
            ],
            C_alguma_competencia_entregue=g['C_alguma_competencia_entregue'].resultado(),
            afetadas_A_ou_B=g['afetadas_A_ou_B'].resultado(),
        ))
    return saida


logging.disable(logging.CRITICAL)
try:
    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
        resultado = medir()
    for linha in resultado:
        print(json.dumps(linha, separators=(',', ':')))
except Exception:
    print('{"erro":"falha_na_sonda"}')
    raise SystemExit(1) from None
```

Use `afetadas_A_ou_B.colaboradores` na linha total. Abaixo de 10 colaboradores e com ausência de dinheiro errado já exportado confirmada, vira lista ao DP. `CLAUDE.md:233`  
Use `C_alguma_competencia_entregue` para localizar a exposição ao TXT vigente. O valor errado já exportado permanece **[nao verificado]** até a conferência financeira. `app/folha/export.py:668` · `app/folha/services/vigia_txt.py:260`

## 13/12 20:42 · sessao e908ccc738cc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: qual é o SHA da main viva e qual é o diff integral desde 07659dc8a? | onde: Perguntas abertas

# Contrato v6 da PAR-PELO-TURNO

**Raia `78d23fccc412f804f782baa2f6c72ff38ca0381e`, base indicada `07659dc8a`.** Este contrato substitui integralmente o v5.2. Vale o PAR-REDUZ-1312-1945 com a precedência do PAR-REDUZ-B-1312-2005. A candidata é comparada com a main viva inteira. O SHA, o diff integral da main viva e a paridade executada ficam [nao verificado]. `x_v6_rascunho.md:5` · `x_aval.txt:1–5` · `x_aval_b_2005.txt:1`

## 0. Objetivo e alcance

- **HE do 12x36 por jornada.** No 12x36 atual, desde a competência 2026-11, descontar o previsto uma vez por jornada e consumir a faixa HE50 uma vez. Até 2026-10 vale a regra da competência, por par. A versão fica em `REGRA_VERSOES`, com horizonte 2026-11. A Pauta da 09 mede em memória a diferença dessa cura por rubrica, contra o gravado preservado. `x_aval.txt:2–3` · `x_leis.txt:12` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/motor_calculo_v2.py:3315–3345`
- **Lei de 23/11 no mesmo recorte.** Antecipação e prorrogação pertencem à jornada julgada. Mantém-se o separador pausa × jornada da classe, inclusive a pausa da ata sem teto. O teto declarado de duração, previsto de relógio + 4 h, sinaliza C9 no par fechado. O envelope de 26 h continua separando. Motor e calculador leem o mesmo C9 do juiz do turno. A cauda do turno que vira entra integralmente no trabalhado e no noturno aplicável, com zero HE automática na cauda e pendência na Gestão, inclusive em dia de dobra. Em dia sem C9, a base do banco semanal conserva seu significado. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/docs/PROMPTS.md:2852,3667,3674` · `app/docs/LEIS.md:85–86,117,119` · `app/ponto/turnos.py:105–120,1462–1468,1613–1622`
- **Entradas e autoridade.** Usar batidas apuráveis, vínculo, escala, célula e DNA do previsto, papéis e pausa da ata, calendário, CCT e decisões de HE. A identidade do par é a das duas marcas. O juiz publica dia, par, pausa e C9. A apuração publica trechos e rubricas pelos escritores existentes. A seleção de envelope e fragmento fora do recorte é a da main. `x_aval.txt:2–3` · `app/docs/LEIS.md:115,119,158` · `app/ponto/turnos.py:43–74,3188` · `app/ponto/motor_calculo_v2.py:1032–1056,2697–2716`
- **Acervo.** O pouso preserva mensal, `DiaPago` diário e ajuste, ata e retrato de toda competência exportada **ou** paga, inclusive desde 2026-11 e fora da `GUARDA_COMPETENCIA`. Ler os dois marcos por `marcos_da_competencia`. A guarda genérica pode deixar passar exportada fora da sua lista. Para este pouso vale o veto específico do aval, comprovado nos quatro gravados. Fato novo fora do pouso segue a regra da competência e a guarda aplicável. `x_aval.txt:3` · `x_leis.txt:12` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:759–795,1879–1903`

### Fila e linha de pouso [nao verificado]

| Fatia | Entrega |
|---|---|
| **1/5** | Núcleo das duas leis no 12x36 atual. `x_fila_da_obra.txt:1` |
| **2/5** | **PAR-PELO-TURNO — lei de 23/11 e C9 do Partido e do Comercial.** Registrar a linha no BACKLOG e iniciar depois do pouso da 1. Até lá, valem pareamento, períodos, números e lista C9 legados da main nesses motores. `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3–5` · `x_fila_da_obra.txt:2` | [nao verificado]
| **3/5** | TXT pela lavra, com C18/C26. Caso sem medição segue vetado. `x_fila_da_obra.txt:3` |
| **4/5** | Grade, ata e espelho pela lavra e por identidade, incluindo calendário C22, projeção 60/245 do C27 e riscado C35. `x_fila_da_obra.txt:4` |
| **5/5** | Retrato e PDF pela lavra, incluindo motivo e contagem de dias do C30. `x_fila_da_obra.txt:5` |

A linha do RELATO passa a dizer **“DESENHO PAR-PELO-TURNO: lei=juiz unico; C9 do juiz do turno (`_turnos_do_juiz`) nos leitores do 12x36 atual desde 2026-11; merge so da arvore que o opus final NOVO aprovar.”** O aval B prevalece sobre “todos os leitores” do RELATO. Na cópia, a definição de `_turnos_do_juiz` está na linha 1032. `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3,9` · `app/docs/RELATO.md:133` · `app/ponto/motor_calculo_v2.py:1032`

## 1. Porta única das duas leis

Decidir a habilitação **uma vez, antes de qualquer pareamento**, pelo contexto já conhecido da apuração do vínculo e da competência empresarial. A porta exige a classe exata `Motor12x36ComEscala`, `tipo_escala.tipo_ciclo == '12x36'` e a versão da HE cujo horizonte começa em 2026-11. A montagem usa `get_motor_cct` → `get_motor`, a competência da janela da empresa e `versao_para(..., assunto='he')`. A mesma decisão acompanha o juiz, a adaptação, a partição, o excedente e os leitores. Marcas de contexto na véspera ou após a meia-noite conservam a decisão da apuração. A versão da HE fica fora da impressão e da ata. `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `app/core/regua_cct.py:428–484` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/janelas.py:72–75` · `app/ponto/services/fechamento.py:947–980`

Na virada de vínculo, `apurar_por_fatia` já chama `_turnos_do_juiz` para os dois vínculos antes de `calcular_mes`. A habilitação aplicável a cada vínculo tem de chegar pronta a esses juízos. A foto das decisões de HE da passagem elegível também antecede o primeiro juiz e serve às fatias elegíveis. Na cópia, o juiz e a montagem precedem o teste amplo de classe, a partição e a retenção já ocorreram quando `_apurar_excedente_da_jornada` consulta a versão, e `Motor12x36` simples passa no teste de classe. Portanto antecipar apenas a consulta do excedente, ou fazê-la apenas dentro de `calcular_mes`, deixa a porta incompleta. `app/ponto/services/fechamento.py:352–381,399–418` · `app/ponto/motor_calculo_v2.py:2656–2663,2697–2716,2766–2769,2881–2905,3331–3345` · `x_casos_e_itens.md:54`

| Caminho | Resultado contratado |
|---|---|
| `Motor12x36ComEscala`, ciclo `12x36`, desde 2026-11 | As duas leis. Cobrir a base explícita com escala e a base `12x36` que a fábrica encaminha ao motor com escala. `app/ponto/motor_calculo_v2.py:3956–3968,4006–4018,4067–4072` |
| Mesma classe e ciclo, até 2026-10 | Main viva, com HE da competência por par. Os oito medidos são aviso ao DP. `x_aval.txt:2–3` · `app/ponto/services/cartorio.py:286–307` |
| `Motor12x36ComEscala`, ciclo diferente | Main viva, inclusive o Partido contínuo que cruza meia-noite e recebe essa classe por geometria. `app/ponto/motor_calculo_v2.py:4071–4105` |
| `Motor12x36` simples, inclusive motor sem escala do O85 | Main viva, mesmo com versão 6 disponível. `app/ponto/motor_calculo_v2.py:2766–2769,3193,4053–4058` · `app/ponto/services/fechamento.py:1050–1077` |
| `MotorTurnoPartido`, `MotorTurnoPartidoNoturno`, `MotorComercial`, `MotorPlantao` e `MotorIntermitente` | Main viva em cada versão. Isso inclui rubricas diárias e semanais, DSR, pausa, cauda e lista de separação pelo teto. A herança de classe do Intermitente não abre a porta. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:3348,3641,3922–3995` · `app/ponto/services/teto_na_lista.py:68` |

### 1a. Destino das funções e dos leitores

As duas tabelas abaixo consolidam os inventários fornecidos. **Fica** significa conservar a parcela indicada sob a porta única e usar a main viva fora dela. **Sai** significa retirar o acréscimo da raia e conservar a resposta legada que ele substituiu. Onde o inventário dizia que a lei de 23/11 inteira saía, prevalecem o objetivo expresso do primeiro aval e o adiamento específico do segundo. `x_funcoes_motor.md:3–11` · `x_funcoes_outros.md:3–9` · `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3–5`

**Motor.** `M` indica `app/ponto/motor_calculo_v2.py`. `T` indica `app/ponto/turnos.py`. As referências apontam o corpo da cópia, salvo indicação expressa de anexo ou lei. `x_funcoes_motor.md:9`

| Funções, tipos e dependências | Destino e fundamento |
|---|---|
| `get_motor`, `MotorBase.__init__`, `VERSAO_HE_POR_JORNADA` | **Fica** a alimentação da versão na fábrica e no motor. Consumir a decisão antes do primeiro juiz. Seleção de classe, feriado e demais estados do construtor conservam a main, exceto os estados locais necessários às publicações abaixo. A lei manda “VERSAO NOVA declarada em REGRA_VERSOES” com horizonte 2026-11. `M:848,866–917,4040–4119` · `x_leis.txt:12` |
| `MotorBase.calcular_mes`, `montar_periodos`, `calcular_periodo`, `_apurar_excedente_da_jornada` da base | **Ficam** o transporte do juiz, o grupo da jornada, a partição e a publicação das faixas antes do DSR no caminho elegível. **Saem** a interface ampliada para os outros motores, o filtro geral novo no mensal, a seleção paralela e as supressões gerais de falta, abono e DSR. O tratamento já existente dos trechos fechados de um turno aberto segue a L-115 e usa a publicação elegível quando alcançado. A lei diz “antecipacao/prorrogacao = mesma jornada” e “nenhuma porta nova”. `M:2610–2669,2697–2716,2766–2828,2881–2950,2964–3012,3037–3072,3183–3192` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:158` |
| `calcular_mes.dias_dos_pares`, `pares_fechados`, `par_da_fatia`, `_dia_do_turno`, `_dia_do_turno_do_par` | **Fica** a associação interna por identidade indispensável para acompanhar o dia, a pausa e o C9 que o juiz deu ao par. Preservar a confirmação da troca pelos dois juízos e a saída julgada para medir o vão. **Saem** a seleção nova de par/pausa específica do Partido e as mudanças gerais de herança e degradação de data. “C9 pelo juiz do turno” e “jornada nao atravessa troca de vinculo”. `M:1057,1111,2735–2828` · `app/docs/PROMPTS.md:3667` · `app/docs/LEIS.md:119,155` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, `Motor12x36.montar_periodos`, `Motor12x36.calcular_periodo`, `Motor12x36ComEscala.calcular_periodo` | **Ficam** o mesmo par, dia, pausa, C9 e a base elegível entregues à HE e aos leitores. Se o par foi julgado antes do adaptador, reutilizar esse veredito. Montagem, conta avulsa e pontualidade fora desse efeito ficam na main. “C9 vem do juiz do turno” em qualquer leitor do recorte. `M:608–615,1032–1056,3202–3294,3956–3968` · `app/docs/PROMPTS.md:3667,3674` · `x_aval_b_2005.txt:1` |
| `turnos_via_autoridade`, `_periodos_pelo_marco`, `_instante_real`, `batida_da_luz` e imports locais de `ParDoTurno`, identidade, DNA e `logging` | **Fica** em `_periodos_pelo_marco` somente a preservação da identidade e do C9 recebidos quando a ata participa do caso elegível. A forma da célula/ata e a recuperação legada do instante voltam à main. **Saem** a escolha nova por sobreposição e o algoritmo geral de seleção de luz por minuto. `turnos_via_autoridade` fica como receita legada e referência do vigia. “C9 vem do juiz do turno” e a segunda linha bruta da cauda deve cair. `M:550–615,617–790` · `app/docs/PROMPTS.md:3667,3674` |
| `_MarcosComPrevisao` e seus métodos, `_marcos_do_pareamento`, `prever`, `_alimentacao_dos_marcos`, imports de `marcos_dna_do_pareamento` e `vinculo_cobre_a_data` | **Saem** a suplementação geral de bordas por previsão e a injeção nova de células para pontualidade. A leitura dos marcos declarados do dia para C9 **fica** no juiz. A lei pede “teto previsto+4h” e “separador pausa x jornada como esta por classe”. `M:536–547,994–1056,1789–1793` · `T:105–120,1252–1253,1588–1622` · `app/docs/PROMPTS.md:2852` |
| `remover_duplicatas`, `_copia_de_trabalho`, imports de `copy`, identidade e `copiar_batida_para_parear`, `MARGEM_BATIDAS_APURACAO` e `batidas_apuraveis` no mensal | **Fica** a preservação da identidade interna na cópia elegível, inclusive a origem de uma marca sem PK quando atravessa uma cópia. **Saem** a troca geral da política de deduplicação e a antecipação geral do filtro no mensal. O juiz continua lendo as marcas apuráveis. A lei preserva os papéis e proíbe “mudar batida”. `M:1059–1086,2581–2622,2656–2663` · `T:56–71,3188` · `app/docs/PROMPTS.md:2852` · `x_casos_e_itens.md:74` |
| `PeriodoCalculo`, `__post_init__`, `trechos_da_rubrica`, `minutos_da_rubrica`, `_PontaDoPar`, `_MedidaDaPonta`, `TrechoDoPar`, `bruto`, `liberavel` | **Ficam** os campos e métodos que representam identidade, C9, base, cauda, recorte, pausa, medidas e estado de rubrica da publicação elegível. Conservar a escrita coerente de minutos e instante da base. **Saem** a marca `grupo_he` como motivo de falta de medição, os campos exclusivos de seleção paralela e a validação mais permissiva como mudança geral. “Cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao”. `M:181–310,2054–2171,3341–3345` · `app/docs/PROMPTS.md:3667` · `app/folha/porta_export.py:398–424` |
| `_JanelaHE`, `_janela_do_dia`, `_entrada_efetiva`, `_saida_efetiva`, `_janela_do_par`, `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`, `replace` e imports de marcos | **Ficam** o dia e o marco julgados, a classificação da virada e da ponta, e as dependências usadas para publicar essa janela no caminho elegível. **Saem** os deltas gerais de L-084, pontualidade, tratamento de célula sem `hi` e extensão da cauda ao Partido. `minutos_ate_o_marco` e `_borda_posicional` conservam o uso legado onde existia. A cauda “CONTA no trabalhado e no noturno” e a janela classifica sua HE. `M:81,858,1795–1893,1913–2045` · `app/docs/LEIS.md:117–119` · `app/docs/PROMPTS.md:3667` |
| `_escrever_base_da_he`, `_validar_base_da_he`, `_gravar_base_da_he`, `_trabalhado_da_base_da_he`, `_montar_particao`, `_publicar_particao` | **Ficam** montagem e publicação únicas de base, cauda, recorte e pausa, com a medida liberável de cada ponta e o fim da base. A escrita conjunta e o tratamento de base ausente da main valem no legado. **Sai** a validação geral isolada que relaxa esse contrato. “Trabalhado integral” exige distinguir cauda creditada de recorte, e “pendencia na Gestao” exige uma medida com lastro no par. `M:2054–2171` · `app/docs/LEIS.md:115,117` · `app/docs/PROMPTS.md:3667,3674` |
| `_uniao_de_trechos`, `_janelas_noturnas`, `minutos_noturnos`, `minutos_noturnos_dos_intervalos`, `MAX_TURNO_MIN` | **Fica** a interseção dos trechos creditados com a união das janelas noturnas, sob a régua da empresa/CCT. Fora da porta ficam as funções e a constante legadas. O juiz continua dono do teto de 26 h. A lei proíbe “pagar 2x a noite creditada no dia seguinte”. `M:105–145` · `T:1462–1468` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:85–86` |
| `calcular_noturnas`, `_noturno_dos_trechos`, `_escrever_noturnas`, `_noturno_das_pontas_autorizadas`, `_aplicar_he_noturna`, `he_noturna` e import de `minutos_inteiros` | **Ficam** a medida sobre trechos creditados, o fator da régua e o split de HE que lê a base e a ponta autorizada uma vez. **Sai** o argumento novo `trechos_extra` sem uso necessário nesse encadeamento. O cálculo noturno legado continua disponível aos demais chamadores. A cauda “CONTA no trabalhado e no noturno” e a mesma noite entra uma vez. `M:464–502,1145–1203` · `app/docs/LEIS.md:85–86,117` · `app/docs/PROMPTS.md:2852` |
| `_reter_he_do_c9`, `_escrever_dobra_do_dia`, `_feriado_dobra_no_dia`, `_dia_sem_previsto_fora_da_janela` | **Ficam** a retenção do par C9, a pendência da cauda e a guarda para que o escritor de dobra não recomponha HE automática retida. A regra de feriado, o rateio legado e o a6 são os da main. **Saem** a reclassificação geral de feriado autorizado e a reescrita geral de folga sem previsto. O C9 não pode perder o trabalhado integral por passar por esses leitores no caminho elegível. “0 HE automatica, pendencia na Gestao tambem em dia de dobra”. `M:1089,1663–1787,2173–2196,2900–2905` · `app/docs/PROMPTS.md:3667` · `x_aval.txt:2` |
| `_limite_com_suprimido`, `_intra_minima`, `_publicar_intervalo`, `_intra_real`, `_carimbar_segmento` e `_intervalo_descontado_no_dia` | **Fica** o consumo do limite existente pela jornada e a leitura da pausa julgada e do desconto aplicável. Fórmula, leitor de intervalo e demais publicações de intra seguem a main. **Sai** a mudança geral do contrato de intra, incluindo deslocamentos de imports e de tratamento de exceção sem efeito exigido pela PAR. “O intervalo CADASTRADO sempre sai da jornada”. `M:1557–1578,2198–2250,2295,3232–3243` · `app/docs/LEIS.md:79–82` · `x_leis.txt:12` |
| `Motor12x36._faixas_do_excedente_do_par`, `_faixas_do_excedente_da_jornada`, `_publicar_excedente`, `_apurar_excedente_da_jornada` | **Ficam** saldo previsto e tolerância por jornada, consumo único da faixa de 120 min e publicação por par das faixas e do subconjunto noturno. A ponta liberada usa a medida da decisão existente. **Saem** o piso automático de cauda na conta por par, a consulta tardia da versão, a exceção por divergência sem callback e a publicação de `grupo_he` para dispensar medição. No histórico, o corpo legado desconta por par. “Previsto descontado uma vez por jornada”. `M:3290–3345` · `x_leis.txt:12` · `app/docs/PROMPTS.md:3667` |
| `_publicar_contribuicoes_ao_banco`, `_finalizar_rubricas_do_mes`, `ResultadoMes` | **Fica** a prova da contribuição da apuração elegível e da preservação da base de banco em dia sem C9. **Saem** o finalizador compartilhado da raia e o uso novo da contribuição no acumulador do Comercial. Na cópia, só o Comercial consome esse campo de produção e calcula `saldo_banco_horas`. O fechamento e a lavra repassam o saldo que receberam. O observável dos §§ 4a–4b não cria um acumulador mensal 12x36. Preservar a forma legada de `ResultadoMes`, inclusive `dias_sem_previsto_fora_da_janela` onde a main o usa. “Banco semanal (trab_por_dia) igual a base em dia sem C9”. `M:325–336,3164–3181,3838–3865` · `app/ponto/services/fechamento.py:1401–1402` · `app/ponto/services/dia_pago.py:399–409` · `app/docs/PROMPTS.md:3667` |
| `_previsto_do_dia`, `_jornada_do_dia`, `_empresa_da_janela_do_dia`, `_extra_declarada`, `_carregar_decisoes_he`, `_consultar_decisoes_he`, `_decisao_he_no_dia`, `_savepoint_da_leitura` e imports locais correspondentes | **Ficam** a foto elegível antes dos juízos, a resposta reutilizada e a contenção de falha necessária à lista existente. Consulta vazia respondida continua sendo resposta. **Saem** os estados paralelos de falha, as mudanças gerais de fallback de previsto, extra e empresa, e auxiliares sem chamador após o recorte. Os imports de cadastro, decisão, `logging` e transação seguem os corpos que ficarem. O aval manda “lista unica ao DP que ja existe” e veda mecanismo novo. `M:174–177,1454–1528,1581–1661,2656–2663` · `x_leis.txt:1` · `x_aval.txt:3` |
| `VereditoAusente`, `PREFIXO`, `__new__`, `__getnewargs__`, import de `nullcontext`, import global de `logging`, `Tuple`, `TYPE_CHECKING`, `C9`, `PeriodosDoMotor` | **Saem** o tipo novo de aviso e o prefixo serializado, com `nullcontext` se perder o chamador. Restaurar imports legados onde usados. **Ficam** os imports de tipo e `C9` necessários ao transporte elegível e a anotação do adaptador onde efetivamente usada. “Sem mecanismo novo” e “C9 pelo juiz do turno”. `M:16–25,148–177,272,608,3183` · `app/docs/PROMPTS.md:3667` · `x_aval.txt:3` |
| `_acusa_cadastro_x_realidade`, `_aplicar_teto_pontualidade`, `aplicar_tolerancia`, `_julgar_pontualidade` e seus imports de marcos | **Saem** as alterações gerais de diagnóstico e pontualidade. A leitura de um cadastro que governa o dia continua necessária ao C9, com a L-084 preservada. A lei de 23/11 pede o sinal de duração sobre a jornada declarada e mantém o separador. `M:1223,1895,2335–2561,3968` · `T:1588–1622` · `app/docs/LEIS.md:118` · `app/docs/PROMPTS.md:2852` |
| `_escrever_he_diaria`, `MotorTurnoPartido` e `MotorComercial` (`montar_periodos`, `calcular_periodo`, `calcular_mes`, `_finalizar_rubricas_do_mes`), `_ganho_noturno_na_base`, imports de identidade/intervalos no Partido | **Saem** os deltas de partição, cauda, HE diária ou semanal, dobra, banco e DSR próprios desses motores. Repor os overrides e leitores da main, inclusive para a classe Partido Noturno por herança. O B adia a lei e o C9 do Partido e do Comercial para a fatia 2. `M:1205–1221,3360–3640,3653–3921,3971–3978` · `x_aval_b_2005.txt:1` |
| `MotorPlantao.montar_periodos`, `MotorPlantao.

[truncado em 20000 de 86931 caracteres]

## 13/12 20:41 · sessao 90a79eb0aa76 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte Django e os mutantes, opus verificar | onde: app/folha/causas.py:99

- **G1.** O leitor transporta `pendente=True` quando a lâmpada traz o carimbo. O classificador conta esse campo. O teste passa a mesma ata lavrada pelo cartório ao leitor e ao juiz real `marcos_pendentes`. Ambos dão **1 pendente**. (`app/ponto/services/cartorio.py:980`, `app/ponto/services/lastro.py:150`, `app/escala/services/leitor_celula.py:203`, `app/folha/causas.py:110`, `app/folha/tests/test_causas.py:232`)
- **G2.** A lâmpada antiga tem hora de batida e `acesa_lavrada=None`. O juiz retorna zero e a evidência registra **0 pendentes**. (`app/folha/tests/test_causas.py:212`)
- **G3.** O teste compara a célula inteira, os marcos e as contagens lavradas. A única diferença esperada é a chave `pendente`. No `rg`, as comparações de chaves encontradas para essa projeção são testes de contrato. Espelho, propositor e tarefa do dia consultam campos nomeados. A nova chave tem leitura explícita no classificador. (`app/escala/tests/test_t41_leitor_celula.py:173`, `app/escala/tests/test_t41_leitor_celula.py:279`, `app/escala/services/leitor_celula.py:543`, `app/ponto/services/espelho.py:343`, `app/ponto/propositor.py:38`, `app/chamados/services/tarefa_do_dia.py:116`, `app/folha/causas.py:110`)
- **G4.** Após lavra e leitura reais da ata, a parcial com `sem_ancora` e realizado positivo sai `escala_fase_nao_declarada`, com **1 previsto e 0 furos**. A régua do vínculo tem precedência. A guarda D7 passou na base e na candidata com o resultado inteiro do dia normal, `sem_furo`, **1/0** e a evidência legada. (`app/folha/causas.py:91`, `app/folha/causas.py:99`, `app/folha/tests/test_causas.py:188`, `app/folha/tests/test_causas.py:250`)
- **G5.** A edição ficou nos quatro arquivos do brief. A FILA sobre adesão no dia normal e a FILA sobre `fechamentos_mexidos` seguem fora desta volta. (`app/folha/causas.py:59`, `app/folha/causas.py:97`, `app/ponto/management/commands/recalcular_fechamento.py:163`)

**RED primeiro.** No ensaio em memória, a base teve quatro falhas de asserção. A lâmpada antiga deu `1` em vez de `0`, a lâmpada do cartório chegou sem o carimbo, a comparação da projeção acusou a chave ausente e a parcial sem furo saiu `sem_furo`. A candidata passou **42 testes** no mesmo ensaio, com substitutos apenas para carregar a infraestrutura indisponível e com as funções reais de lavra, leitura, lastro e classificação. O runner Django parou no import de `django.test`. Suíte Django, integração com banco e produção **[nao verificado]**. (`app/folha/tests/test_causas.py:226`, `app/folha/tests/test_causas.py:248`, `app/folha/tests/test_causas.py:265`, `app/escala/tests/test_t41_leitor_celula.py:287`)

**Mutantes.** Cada patch abaixo passou em `git apply --check` na raiz, individualmente sobre a candidata. Cada mutação derrubou o teste indicado por asserção no ensaio em memória. Dos 15 patches do anexo c1, apenas o nº 13 perdeu o contexto de aplicação. A versão refeita está ao fim. (`app/escala/tests/test_t41_leitor_celula.py:287`, `app/folha/tests/test_causas.py:109`, `app/folha/tests/test_causas.py:139`, `app/folha/tests/test_causas.py:226`, `app/folha/tests/test_causas.py:242`, `app/folha/tests/test_causas.py:265`)

**G1. Retira o transporte do carimbo.** Falham a comparação da projeção e a igualdade com o juiz. (`app/escala/tests/test_t41_leitor_celula.py:287`, `app/folha/tests/test_causas.py:242`)

```diff
--- a/app/escala/services/leitor_celula.py
+++ b/app/escala/services/leitor_celula.py
@@ -200,8 +200,6 @@
                 _c['isencao'] = True
             if l_.get('dispensada'):    # COBERTURA-PARCIAL-UM-JUIZ: o marcador da ata volta a celula
                 _c['dispensada'] = l_['dispensada']
-            if l_.get('pendente'):
-                _c['pendente'] = True
             out.append(_c)
         marcos = [{'tipo': l_.get('tipo'), 'hora': l_.get('hora')} for l_ in lamp]
         return out, marcos
```

**G2. Volta a deduzir pendência de `acesa_lavrada=None`.** A lâmpada antiga volta a somar `1`. (`app/folha/tests/test_causas.py:226`)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,7 +107,7 @@
         evidencia = '%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais))
         celulas = [c for d in parciais for c in (d.get('celulas') or []) if isinstance(c, dict)]
         dispensadas = sum(bool(c.get('dispensada')) for c in celulas)
-        pendentes = sum(bool(c.get('pendente')) for c in celulas)
+        pendentes = sum(1 for c in celulas if c.get('hora_prevista') and c.get('acesa_lavrada', False) is None)
         if dispensadas or pendentes:
             evidencia += ' Nas parciais, %d ponta(s) dispensada(s) e %d pendente(s).' % (dispensadas, pendentes)
         return resultado(causa='indeterminado', evidencia=evidencia)
```

**G4. Exige furo para consultar a fase.** A parcial volta a sair `sem_furo`. (`app/folha/tests/test_causas.py:265`)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -96,7 +96,7 @@
     fase_parcial = any(d.get('sem_ancora') for d in parciais)
     if n_furo == n_prev and not com_orfa and not com_batida_casada and not fase_parcial:
         return resultado(causa='adesao_zero', evidencia='nenhuma batida em %d dia(s) previsto(s)' % n_prev)
-    if n_furo or fase_parcial:
+    if n_furo:
         n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
         if n_sem_ancora:
             return resultado(causa='escala_fase_nao_declarada',
```

**Todos os furos com batida casada.** Retira a saída `indeterminado` e derruba a asserção do resultado `1/1` com batida casada. (`app/folha/tests/test_causas.py:109`)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -132,10 +132,6 @@
 
     # 4. furo real, sem veredito de escala
     furos_para_causa = n_furo - com_batida_casada
-    if not furos_para_causa:
-        return resultado(causa='indeterminado',
-                         evidencia='%d de %d dia(s) previsto(s) com marco apagado. %d dia(s) com batida casada.'
-                         % (n_furo, n_prev, com_batida_casada))
     evidencia_casada = ''
     if com_batida_casada:
         evidencia_casada = '. %d dia(s) com marco apagado e batida casada.' % com_batida_casada
```

**Evidência de pendência.** Zera a contagem com o carimbo presente. A evidência diverge do juiz real. (`app/folha/tests/test_causas.py:240`)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,7 +107,7 @@
         evidencia = '%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais))
         celulas = [c for d in parciais for c in (d.get('celulas') or []) if isinstance(c, dict)]
         dispensadas = sum(bool(c.get('dispensada')) for c in celulas)
-        pendentes = sum(bool(c.get('pendente')) for c in celulas)
+        pendentes = 0
         if dispensadas or pendentes:
             evidencia += ' Nas parciais, %d ponta(s) dispensada(s) e %d pendente(s).' % (dispensadas, pendentes)
         return resultado(causa='indeterminado', evidencia=evidencia)
```

**C1 nº 13 refeito.** Restringe a contagem de `sem_ancora` a `trabalho`. Caem os testes de fase da parcial com e sem furo. (`app/folha/causas.py:99`, `app/folha/tests/test_causas.py:139`, `app/folha/tests/test_causas.py:265`)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -97,7 +97,7 @@
     if n_furo == n_prev and not com_orfa and not com_batida_casada and not fase_parcial:
         return resultado(causa='adesao_zero', evidencia='nenhuma batida em %d dia(s) previsto(s)' % n_prev)
     if n_furo or fase_parcial:
-        n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
+        n_sem_ancora = sum(1 for d in trabalho if d.get('sem_ancora'))
         if n_sem_ancora:
             return resultado(causa='escala_fase_nao_declarada',
                              evidencia='%d dia(s) sem fase declarada no vinculo' % n_sem_ancora)
```

## 13/12 20:39 · sessao f61526db8286 · DIA-ERRO-ENTRADA-DA-SAIDA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: medir pendentes e impacto no exportado | onde: app/ponto/views.py:1887

**1. Já faz? Parcialmente.** `erro_entrada_da_saida` ficou no histórico, com zero chamadores na cópia. O item 6 aplicou a L-004, retirou a guarda da origem e abriu a linha própria. O RELATO registra o deploy do merge `1bed50241`. `app/docs/PROMPTS.md:3648` · `app/docs/LEIS.md:62` · `app/docs/BACKLOG.md:1926` · `app/docs/RELATO.md:1374` · `app/docs/RELATO.md:2847`

| Porta real | Dia usado e efeito visível |
|---|---|
| Envio web | Com PK, usa o dia do turno da entrada selecionada. Sem PK, simula a saída e exige uma única entrada no dia da cobrança. Se falhar, pede ao colaborador que selecione a entrada. `app/ponto/views.py:1640` · `app/ponto/views.py:1668` |
| DP individual | Compara os instantes completos quando há entrada vinculada. Sem vínculo, pode aprovar sem gerar a saída. O DP vê “Justificativa … aprovada” e o código tenta enviar ao colaborador “Sua saída foi registrada”. Uma saída anterior ou igual à entrada dá erro explícito. `app/ponto/views.py:1990` · `app/ponto/services/justificativa.py:173` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:259` |
| DP em lote | Usa o instante informado e tenta gravar a saída mesmo sem entrada vinculada. Invalida pelo `j.data_turno` gravado. Se a porta da batida recusar, desfaz o item e mostra o total de erros e o último motivo. `app/ponto/views.py:1871` · `app/ponto/views.py:1884` · `app/ponto/views.py:1901` · `app/ponto/views.py:1928` |
| Resolver horário e retroativa | O Resolver exige a entrada vinculada apurável e mostra “entrada indisponível” se faltar. Para materializar, ajusta a hora pelos marcos do turno. A retroativa direta usa a data e hora digitadas e só compara com a entrada se houver vínculo. `app/ponto/services/veredito_celula.py:322` · `app/chamados/juizes.py:339` · `app/ponto/views.py:3377` · `app/ponto/services/justificativa.py:499` |

Na virada, o juiz atribui a saída ao dia de início do turno que a reclama. Sem turno reclamante, devolve o dia civil local. Na escrita manual, a guarda de competência recebe o instante sem `data_turno` e consulta o dia civil, enquanto a aprovação invalida pelo dia gravado na justificativa. `app/docs/LEIS.md:119` · `app/docs/CORTES.md:673` · `app/ponto/turnos.py:3079` · `app/ponto/registro_batida.py:205` · `app/ponto/janelas.py:96` · `app/ponto/services/justificativa.py:235`

**2. Quanto afeta?** Justificativas, colaboradores, dias e dinheiro errado já exportado **[nao verificado]**. A entrada exige medir colaboradores e dias. Abaixo de 10 colaboradores, sem dinheiro errado exportado, o corte manda lista ao DP ou correção de cadastro. `CLAUDE.md:233`

> **Sonda de leitura proposta.** Em `ponto_justificativa`, ler toda a frota: `status='pendente'`, `saida_informada IS NOT NULL`, `batida_gerada_id IS NULL`, sem limite de antiguidade. Em `ponto_batida`, usar o histórico apurável de cada colaborador e simular a saída com `_T1`. Contar justificativas, colaboradores distintos e pares `(colaborador,data_turno)` por vínculo ausente, retratado ou divergente, saída sem par e dia canônico divergente. Destacar a virada. Para o histórico, ler também as aprovadas com saída informada e `aprovada_em` de 14/11 a 13/12/2026, janela proposta. Cruzar a competência pelo corte da empresa e comparar o exportado com o cálculo em memória. Sem o estado da época da aprovação, marcar a causa histórica como **[nao verificado]**. `app/ponto/models.py:140` · `app/ponto/models.py:163` · `app/ponto/turnos.py:3023` · `app/ponto/turnos.py:3087` · `app/ponto/janelas.py:96` · `app/docs/LEIS.md:127`

**3. Cabe na origem?** O formulário web já valida a saída sem PK. Cadastro e aviso podem tratar casos pontuais. As decisões divergentes do DP permanecem na aprovação. Se a sonda passar o corte, é obra própria. `app/ponto/views.py:1668` · `app/ponto/services/justificativa.py:173` · `app/ponto/views.py:1887` · `app/docs/LEIS.md:124` · `CLAUDE.md:233`

- **Mapa e mão.** Web, triagem e retorno escrevem o pedido. As portas do DP decidem e chamam `registrar_batida`, escritor da marca. Chamado e fechamento leem a aprovação. Candidatos a tocar: `app/ponto/services/justificativa.py` e `app/ponto/views.py`. O classificador retornou **mão única**. `app/ponto/views.py:1705` · `app/ponto/services/triagem_batida.py:263` · `app/ponto/services/regularizacao.py:89` · `app/ponto/registro_batida.py:221` · `app/chamados/models.py:1333` · `app/ponto/services/fechamento.py:871` · `bin/mao_unica.py:205`
- **RED propostos.** Noturno válido na véspera, entrada retratada após o envio, saída que pertence a outro turno do mesmo dia, saída anterior ou igual à entrada e lote misto com recusa sem gravação parcial do item. `app/ponto/turnos.py:3079` · `app/ponto/tests/test_justificativa_entrada_c13.py:218` · `app/ponto/tests/test_justificativa_sem_pk_c15.py:111` · `app/ponto/services/justificativa.py:180` · `app/ponto/views.py:1901`
- **1 pergunta de lei, se a sonda justificar a obra.** Sem entrada apurável, o DP deve manter a justificativa pendente para correção ou pode aprovar o pedido sem materializar a saída, com aviso explícito? L-025, L-085 e o corte `LEIS-AGRUPA-87` decidem universo e dia. L-020, L-061 e o corte da lâmpada decidem a leitura do furo. L-030 decide quem grava. L-004 e o item 6 decidem o escopo. A escolha do estado da justificativa segue aberta. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:78` · `app/docs/LEIS.md:97` · `app/docs/LEIS.md:119` · `app/docs/CORTES.md:658` · `app/docs/CORTES.md:673` · `app/docs/RELATO.md:187`

## 13/12 20:39 · sessao dca8d9b3ddd2 · API-CHAMADOS-V2-SERVE-PERGUNTA-SEM-A-LEI · leitura · origem=Code

RESUMO: verde | proximo: baixar o achado de 18/10 na copia | onde: app/api/views.py:986-1013

1. **Já faz? Sim.** O GET `/api/chamados/v2/` chama `consulta_do_app`, que aplica `pergunta_viva` antes de separar pendentes e histórico. A v2 agrega apenas perguntas de disputas abertas, no chamado de destino ou no chamado pai, e serializa essa lista. Uma pergunta validada morre no juiz, mesmo sem plantio. A rota irmã usa a mesma consulta e também registra encerramentos pelo supervisor no histórico. `app/api/views.py:986-1013,1126-1146,2484-2490,2523-2558` · `app/chamados/services/pergunta_no_app.py:45-79` · `app/chamados/services/fio.py:98-118` · `app/chamados/juizes.py:1630-1641`

   **Quem lê e quem responde.** O servidor documenta a tela nativa de chamados como consumidora, e a cópia identifica `ChamadosActivity` no Android. O PWA “Meu atendimento” monta o fio no servidor e só oferece o formulário sob `p.viva`. Versões em uso, tráfego e outros consumidores externos [nao verificado]. O POST da v2 grava mensagem livre. O POST `/api/disputa/responder/<pk>/` recusa pergunta já morta com **404** (“Pergunta nao encontrada ou ja regularizada.”), e o PWA devolve aviso de recusa. Se ela morrer entre a checagem e a trava, o núcleo também recusa antes de gravar a resposta, com **400** na API. `app/api/views.py:965-984,1018-1020,2589-2612` · `app/docs/APP-ATESTADO.md:157-164` · `app/chamados/views.py:567-570,1238-1247,1279-1283` · `app/templates/chamados/partials/_card_atendimento.html:76-78` · `app/chamados/services/disputa_emissao.py:1520-1553,1595-1602`

2. **Quanto afeta?** Perguntas, colaboradores e colab-dias expostos em produção [nao verificado]. **Sonda de leitura:** em um retrato por empresa, para cada colaborador com usuário vinculado, leia `ChamadoColaborador` por `chamados_visiveis_colab`: competência corrente inclusiva pela data de criação, mais destinos admitidos por `q_vivas`, excluídos silenciados e módulos internos. Em `PerguntaDisputa` ligada à `DisputaSupervisao` aberta do colaborador, retenha as perguntas cujo `chamado_que_lista` esteja nesse conjunto. Cruze os IDs efetivamente selecionados por `consulta_do_app` com `pergunta_viva=False`. Conte perguntas, colaboradores distintos e pares `(colaborador, data_evento)` distintos, com conversas sem data à parte. Use as funções de leitura diretamente, pois o GET marca notas como lidas. `app/colaboradores/models.py:351` · `app/chamados/services/janela_colab.py:40-74` · `app/chamados/services/pergunta_no_app.py:45-79` · `app/api/views.py:1005-1016`

3. **Cabe na origem?** A seleção já aplica a autoridade na origem. Cadastro e aviso dispensáveis para este achado. Pela Entrada de Obra, **sem obra de código na cópia e 0 perguntas de lei**. A L-002 manda o leitor usar a mesma autoridade, e o corte da tranca mantém essa decisão no C6. `CLAUDE.md:233-238` · `app/docs/LEIS.md:60` · `app/docs/CORTES.md:523` · `app/chamados/services/pergunta_no_app.py:64-79`

## 13/12 20:34 · sessao b1e25c628047 · - · - · origem=Ronald (tmux)

A lei de 23/11 exige, pela porta única, o C9 do juiz sem corte no teto diário, o teto de 26 h, a cauda trabalhada e noturna sem HE automática e a pendência na Gestão mesmo com dobra. A partição, a união noturna e os leitores elegíveis ficam pelas dependências identificadas. A dobra geral e o a6 seguem a main. A autorização da dobra no 12x36 pode vir da CCT cadastrada. `app/docs/PROMPTS.md:2852,3667,3674` · `app/docs/LEIS.md:85–86,117` · `app/ponto/motor_calculo_v2.py:105–145,1149–1203,1663–1701,2059–2196` · `app/core/regua_cct.py:478–484`

No Plantão de 26 h, a geometria dá 1.560 minutos pela soma de janelas e 1.500 pela união, com 60 minutos sobrepostos. A publicação na main viva e o fecho mensal ficam [nao verificado]. Em C28, o gabarito é 1.500 de relógio com prorrogação concedida, ou 480 sem ela. A fixture aberta usa `Motor12x36` simples e precisa ser transposta à porta vigente. `app/ponto/motor_calculo_v2.py:105–145,3922–3952` · `x_funcoes_motor.md`, seção 2 · `app/ponto/tests/test_par_pelo_turno_he_c23.py:180–190`

A prova de banco de 244 minutos preserva o número-base da main. Na fixture, são 244 trabalhados, 235 de base HE, 9 pendentes e HE zero. Ela usa Comercial 6x1. A cópia publica a contribuição diagnóstica por par, porém só o Comercial a consome para calcular saldo semanal. Saldo efetivo do 12x36 e paridade da candidata ficam [nao verificado]. `app/docs/PROMPTS.md:3634,3667` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:61–75` · `app/ponto/motor_calculo_v2.py:336,3175–3181,3842–3865`

O controle `04:55–13:00` já tem duas réguas na fixture Comercial. O relógio dá 485 com prorrogação e 5 sem ela. Tratar como compatibilidade e medir pela main viva. A regra de testemunha mantém transporte e veto por ausência real de dia, base ou estado. `grupo_he`, C9, hora reduzida ou dobra, por si, nascem classificados como falta na cópia e esse critério sai. `app/ponto/tests/test_par_pelo_turno_he_c29.py:288–303` · `app/folha/porta_export.py:398–424,669–693,789–798,1495–1507`

## 13/12 20:33 · sessao 15cea4e938e0 · O143 · construtor · origem=Code

RESUMO: verde 4 | proximo: Code rodar a suíte com banco e conferir o RED-CERTO | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:160

- **F1.** O teste passou a carregar as constantes da própria fábrica com `AmbienteDaFonte`. O dublê aceita a condição `Q` posicional. Retirar a constante nova do ambiente reproduziu o `NameError` em memória. [test_e4_c20.py](/home/ronald/wt-codex-o143-203100/app/chamados/tests/test_e4_c20.py:89) · [e4_apoio.py](/home/ronald/wt-codex-o143-203100/app/chamados/tests/e4_apoio.py:52) [nao verificado]
- **F2.** Registrei apenas `competencia_trancada` como escopo da lavra. A chamada recorta as competências que entram na lista. O comando usa a lista para o snapshot e as pautas, sem barrar batida, célula ou resposta. Retirar o registro fez o selo falhar em memória. O teste do Resolver passou sem edição. [test_o44_tranca_nao_barra_o_toque.py](/home/ronald/wt-codex-o143-203100/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:392) · [previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/services/previsto_cego.py:129) · [lavrar_previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/management/commands/lavrar_previsto_cego.py:38) · [test_resolver_passa_na_frente.py](/home/ronald/wt-codex-o143-203100/app/ponto/tests/test_resolver_passa_na_frente.py:548) [nao verificado]
- **F3.** `B2_menos_B1` passou de 120 para 122 entradas, no formato `arquivo::função`. `Command.handle` obtém a data civil da lavra e chama `medir`. `medir` usa a data civil para delimitar a competência e recebe da `CargaDaJanela` o dia de cada batida. Nenhuma das duas funções forma pares. Retirar qualquer uma das entradas fez o teste falhar em memória. [test_medida_turno_do_par.py](/home/ronald/wt-codex-o143-203100/app/core/tests/test_medida_turno_do_par.py:381) · [lavrar_previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/management/commands/lavrar_previsto_cego.py:35) · [previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/services/previsto_cego.py:148) · [previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/services/previsto_cego.py:170) [nao verificado]
- **F4.** A fixture agora grava uma célula de trabalho em 06/10 e exige previsto maior que zero antes da lavra. O dia está dentro da competência de 21/09 a 20/10. O mutante original passava `colab` a `vinculos_de`, cujo índice usa o PK. Isso fornecia uma lista vazia ao cálculo e produzia zero minuto. No ensaio isolado, a condição da fixture registrou 480 minutos, a fonte atual manteve os dois colaboradores na lista e o mutante corrigido deixou só o segundo. O RED ocorreu na igualdade da lista. [test_o143_batida_sem_vinculo.py](/home/ronald/wt-codex-o143-203100/app/escala/tests/test_o143_batida_sem_vinculo.py:160) · [janelas.py](/home/ronald/wt-codex-o143-203100/app/ponto/janelas.py:24) · [turnos.py](/home/ronald/wt-codex-o143-203100/app/ponto/turnos.py:3332) · [turnos.py](/home/ronald/wt-codex-o143-203100/app/ponto/turnos.py:3346) · [utils.py](/home/ronald/wt-codex-o143-203100/app/escala/utils.py:2417)
- **F5.** O diff contém apenas os quatro testes autorizados. A regra, os números e os textos da c1 ficaram intactos, assim como as asserções das contas do C3. [test_o143_batida_sem_vinculo.py](/home/ronald/wt-codex-o143-203100/app/escala/tests/test_o143_batida_sem_vinculo.py:169) · [previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/services/previsto_cego.py:243) · [fabrica_da_celula.py](/home/ronald/wt-codex-o143-203100/app/chamados/services/fabrica_da_celula.py:380) [nao verificado]

**Mutante F4 para o Code.** Dentro de `for colab in aptos`, antes de `por_dia = {}`, percorra todos os dias de `corrente` e chame `minutos_previstos_do_dia(colab, dia, escalas=carga.vinculos_de(colab.pk))`. Execute `continue` se algum dia devolver mais de zero. O RED esperado é a ausência de `com_previsto` na lista de 07/10, depois de passar a asserção de minutos positivos em 06/10. [previsto_cego.py](/home/ronald/wt-codex-o143-203100/app/escala/services/previsto_cego.py:146) · [test_o143_batida_sem_vinculo.py](/home/ronald/wt-codex-o143-203100/app/escala/tests/test_o143_batida_sem_vinculo.py:164)

**Verificação sem banco.** Passaram 21 testes do E4 e do Resolver, três do selo O44 e 43 da medida com `unittest.TestCase` como classe-base. Os quatro arquivos compilaram em memória e `git diff --check` passou. A execução integral da F4 com banco, a suíte inteira e a certificação pelo Code e pelo Opus ficam [nao verificado]. [test_e4_c20.py](/home/ronald/wt-codex-o143-203100/app/chamados/tests/test_e4_c20.py:52) · [test_resolver_passa_na_frente.py](/home/ronald/wt-codex-o143-203100/app/ponto/tests/test_resolver_passa_na_frente.py:542) · [test_o44_tranca_nao_barra_o_toque.py](/home/ronald/wt-codex-o143-203100/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433) · [test_medida_turno_do_par.py](/home/ronald/wt-codex-o143-203100/app/core/tests/test_medida_turno_do_par.py:632) [nao verificado]

## 13/12 20:33 · sessao 2ece72e6fe36 · - · - · origem=Ronald (tmux)

- A decisão única precede o primeiro juiz, inclusive os dois juízos de virada em `apurar_por_fatia`. O fechamento já passa a competência empresarial, e o cartório resolve a versão HE pela janela da empresa, separada da impressão da ata. A cópia pareia antes, admite as duas classes de 12x36 e consulta a versão somente no excedente. A foto HE deve anteceder o primeiro juízo elegível e servir a todas as fatias do ato. `app/ponto/services/fechamento.py:167–223,333–418,947–980` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/motor_calculo_v2.py:2656–2663,2697–2714,2766–2767,2881–2903,3331–3345`
- No § 4d, usar também uma jornada regular de dois pares com v6 em `Motor12x36` simples. O RED de C9 sozinho não prova que a HE agrupada voltou à main. C37 e o C9 atuais instanciam esse motor simples e precisam de variante pela fábrica do 12x36 atual. O Intermitente T720/N540/R30 está em teste por período, e HE0 é asserção adicional. O resultado da figura 975 > 960 pela porta inteira fica [nao verificado]. Plantão 24 h usa um teste avulso que verifica HE = trabalhado − 480, com tolerância de um minuto. `app/ponto/tests/test_par_pelo_turno_he_c23.py:220–236` · `app/ponto/tests/test_par_pelo_turno_p1.py:138–162` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:32–38` · `app/ponto/tests/test_plantao_he_8a_hora.py:19–47`
- No TXT, preservar transporte de dia/base/estado e veto de ausência real, inclusive sem dia e com outro colaborador apto. A cópia usa competência isolada e trata agrupamento, C9, hora reduzida e dobra como falta de medida; ambos os atalhos saem. `concluir` é infraestrutura já existente, e as três entradas devem usar a mesma prova de tentativa vigente, medida e ausência de pendência. `app/folha/porta_export.py:388–424,585–603,669–693,789–798,1372–1389,1493–1507` · `app/folha/views.py:133–146` · `app/folha/models.py:174–187` · `app/folha/management/commands/regerar_txt_dominio.py:70–86,119–157`
- O veto vale para qualquer exportada **ou** paga neste pouso. `marcos_da_competencia` lê ambos, e a `GUARDA_COMPETENCIA` cobre um conjunto menor. O hash da Pauta é só do mensal e exclui `previsto_em`, portanto verificar mensal, DiaPago e ajuste, ata e retrato individualmente. O comando da Pauta na cópia usa leitura comum e omite a linha se o devido não vier, embora o aval da 09 exija comparação em memória com `calcular_devido=True`. O dia sem resposta vai à lista existente com motivo, batidas e escala. `x_aval.txt:3` · `x_leis.txt:1,12` · `app/ponto/services/fechamento.py:759–795,1392–1415,1879–1903` · `app/ponto/portas/regen_exportada.py:62–85` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–131,184–205`
- A figura 04:55–13:00 já tem os dois controles de Comercial, 485/5 de relógio e 3880/7 e 40/7 legais com hora reduzida. A régua cadastrada escolhe a variante efetiva. O único acumulador de saldo mensal declarado na cópia pertence ao Comercial, separado da contribuição por par dos gabaritos do 12x36. Preserve a publicação mínima dessa contribuição no recorte e a meta semanal onde há leitor, sem importar 44 h do Comercial para o 12x36. `app/ponto/tests/test_par_pelo_turno_he_c29.py:289–302` · `app/docs/LEIS.md:85–86` · `app/docs/PROMPTS.md:3667` · `app/ponto/motor_calculo_v2.py:336,3175–3181,3842–3865`
- A lista de teto hoje projeta pares C9 efetivamente fechados mas conserva o rótulo de aberto + órfã. Dentro da porta, conferir estado e identidade do C9 já vindo do juiz. Fora da porta, conservar a resposta legada. A sombra deve ter falha registrada e isolada pelo savepoint. `app/ponto/turnos.py:204–211` · `app/ponto/services/teto_na_lista.py:68–85,103–110` · `app/ponto/services/fechamento.py:1522–1548,1568–1584` · `x_leis.txt:1`
- O RELATO registra zero delta da **HE pura** nos dias medidos em 11/12 e os deltas históricos exibidos em uma casa. Impacto combinado por rubrica, saldo mensal, gabarito de produção com papéis e trechos, SHA/hunks da main viva e a paridade rodada ficam [nao verificado]. `app/docs/RELATO.md:3683,3830` · `x_aval.txt:4` · [nao verificado]

## 13/12 20:33 · sessao 41b24c9a1430 · - · - · origem=Ronald (tmux)

- A porta exige que o juiz feche o par elegível acima do teto diário e publique C9, mantendo o teto de 26 h, o separador da classe e a pausa reconhecida pela ata. O ramo principal já fecha até 26 h, mas os fechos auxiliares ainda barram pelo teto diário. Conservar sob a porta apenas os deltas necessários ao fecho, ao sinal e ao transporte de identidade, dia e pausa. A seleção adicional de envelopes e fragmentos do Partido, as mudanças gerais de deduplicação e a suplementação ampla do DNA saem. `app/docs/PROMPTS.md:2852,3667,3674` · `app/ponto/turnos.py:43–74,105–120,1088–1096,1175–1189,1462–1468,1613–1624` · `app/ponto/adaptador_motor.py:113–194`
- O sinal vem de `_turnos_do_juiz`. O leitor da ata não pode substituir esse C9 por outra geometria. A célula e a lâmpada conservam a forma pública da main. Na lista, a cópia transforma o C9 em projeção de par fechado, mas tanto o snapshot quanto a tela ainda o chamam de par separado. Provar o par e o estado nas duas pontas do fluxo. `app/docs/RELATO.md:133` · `app/docs/PROMPTS.md:3674` · `app/ponto/motor_calculo_v2.py:608–615,675–770,1032–1056` · `app/ponto/turnos.py:204–209` · `app/ponto/services/teto_na_lista.py:68–85,101–116` · `app/escala/services/cadastro_realidade.py:430–443`
- A foto de HE e a porta precisam preceder também o juízo feito na virada por `apurar_por_fatia`, que chama o juiz para os dois vínculos antes de `calcular_mes`. O controle da L-115 exige preservar a saída posicional após pausa fechada. A necessidade da extensão dos dois abertos no 12x36 elegível depende de reproduzir a figura pela porta real. `app/ponto/services/fechamento.py:349–418` · `app/docs/LEIS.md:155,158` · `app/ponto/turnos.py:610–697,1547–1555`
- Os testes C9 abertos usam classe simples ou ciclo 6x1. O C37 injeta a geometria do juiz. São material para as provas, com o gabarito positivo condicionado à classe exata, ao ciclo e à competência. A figura de banco de 244 min existente é Comercial. A cópia calcula contribuição por par separadamente do saldo mensal, cujo cálculo semanal está no Comercial. `app/ponto/tests/test_par_pelo_turno_p1.py:138–219,508–527` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:32–45,220–236` · `app/ponto/motor_calculo_v2.py:336,3175–3181,3837–3865,3956–3968`

## 13/12 20:33 · sessao 9b6ee9361895 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: ler pendência lavrada e cobrir fase sem furo | onde: app/folha/causas.py:99

**BLOQUEIA**

1. **D4 e L-061 — a evidência inventa pendência.** `hora_prevista` com `acesa_lavrada=None` também ocorre quando o estado é desconhecido. Reproduzi `1/0`, `indeterminado`, com “1 pendente” para uma lâmpada antiga que tinha batida e cujo juiz devolveu zero pendentes. O cartório grava `pendente=True` no teto, o juiz lê esse carimbo e o classificador deriva outra resposta. `app/folha/causas.py:110` · `app/ponto/marcos.py:20` · `app/ponto/services/cartorio.py:980` · `app/ponto/services/lastro.py:150`
2. **D6 — fase lavrada fica invisível sem furo.** Uma parcial prevista com `sem_ancora=True`, realizado positivo e `1/0` devolve `sem_furo`. A fase só é lida com `n_furo > 0`. O teste integrado injeta o carimbo antes da lavra e cobre apenas a parcial furada. `x_brief.md:25` · `app/folha/causas.py:96` · `app/folha/causas.py:131` · `app/folha/tests/test_causas.py:252` · `app/folha/tests/test_causas.py:336`

**FILA**

1. Na base, um dia normal com batida casada e outra ponta apagada já podia sair `adesao_zero`. `x_diff.txt:109` · `app/folha/causas.py:59` · `app/folha/causas.py:97`
2. Uma mudança só no JSON já podia passar fora de `fechamentos_mexidos`, embora alterasse o hash do gravado. `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/ponto/management/commands/recalcular_fechamento.py:159` · `app/ponto/portas/regen_exportada.py:56`

**Conferência**

- **D1–D5.** Previsto é `trabalho` ou parcial reconhecida pelo juiz existente, após a isenção. Cada dia com `missing` soma um furo, exceto `sem_periodo`, que conta como previsto e vai à evidência de CADASTRO. Dispensa e pendência somam zero. A batida casada conserva o furo e impede usá-lo como dia sem batida. A régua vem antes das heurísticas. O cartório ainda decide a emissão pelo fato novo. `app/folha/causas.py:32` · `app/folha/causas.py:43` · `app/folha/causas.py:91` · `app/folha/causas.py:134` · `app/ponto/services/cartorio.py:424`
- **Escrita e legado.** A grade escreve período e dispensa pelos juízes de turno e fornece `sem_ancora`. O cartório lavra esses sinais e o leitor projeta `celulas`, `hora_prevista` e `acesa_lavrada`. Ata agregada sem carimbo conserva o `missing` anônimo e fica fora dos previstos. Os imports novos reutilizam os juízes de parcial e batida, sem ciclo novo identificado. `app/escala/utils.py:1353` · `app/escala/utils.py:1951` · `app/ponto/services/cartorio.py:763` · `app/escala/services/leitor_celula.py:170` · `app/escala/services/leitor_celula.py:546` · `app/folha/causas.py:39`
- **D7.** Sem parcial, conferi os retornos de grade ausente/isenta, sem previsão, régua, órfãs, zero realizado, sem furo e os quatro diagnósticos com furo. `adesao_zero` e fase subiram, mas continuam após previsão e régua e são inalcançáveis no caminho sem furo. Comparei palavra, números e evidência em 226.466 entradas sintéticas. `app/folha/causas.py:32` · `app/folha/causas.py:83` · `app/folha/causas.py:117` · `app/folha/causas.py:134`
- **D8 e leitores.** O fechamento grava o JSON inteiro, a lista repassa e mostra palavra/evidência, e o Retrato lê só a palavra para o tipo das linhas `furo_espelho`. Os dois contadores do JSON viajam no hash. Minutos, coluna mensal, ranking, retenção, status e linhas do TXT têm fontes próprias. O merge com `a73c61dd4` e o efeito em produção ficam **[nao verificado]**. `app/ponto/services/fechamento.py:1323` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29` · `app/folha/retrato_folha.py:1173` · `app/folha/retrato_folha.py:1254` · `app/ponto/portas/regen_exportada.py:56` · `app/escala/services/furos_diarios.py:178` · `app/folha/export.py:828`
- **RED e mutantes.** Em memória, 23 testes verdes na candidata, oito falhas de asserção na base e 15 mutantes mortos pelos efeitos esperados, de filtro e contagem a precedência e legado. Faltam mutantes dedicados à saída “todos os furos com batida casada” e à evidência de pendência. O anexo registra 149 testes verdes e 14 falhas no RED. A matriz Django com banco ficou **[nao verificado]** nesta revisão. `x_red.txt:1` · `x_mutantes.txt:1` · `app/folha/causas.py:110` · `app/folha/causas.py:135`

## 13/12 20:27 · sessao c4a724dcbd0a · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: qual é o impacto em HE, noturno e banco nas competências 11 e 12 com o recorte B? | onde: app/folha/porta_export.py:420

A cópia põe `grupo_he` nos períodos da apuração por jornada e a folha trata a presença desse campo como **HE não medida**. A condição da folha olha só mês e ano. No motor, o agrupamento admite `Motor12x36` e `Motor12x36ComEscala` antes de consultar a versão. O aval B limita a mudança de número a `Motor12x36ComEscala`, ciclo `12x36`, da competência `2026-11` em diante. A lei de 23/11 e o C9 do Partido e do Comercial vão para a fatia 2. `app/ponto/motor_calculo_v2.py:2766,3331–3345` · `app/folha/porta_export.py:388–424,669–693,789–798` · `x_aval_b_2005.txt:1`

### Destino dos itens do diff

**Fica** indica o delta necessário ao recorte. **Volta à main** restaura o comportamento anterior mostrado no lado `-` do anexo. **Sai** retira um acréscimo da raia ou o deslocamento que só o acompanha. Nas linhas que ficam, a porta é a decisão da HE por jornada no motor, com **classe exata + ciclo + versão da competência**. A cópia já tem a consulta da versão e o horizonte, mas ainda não reúne os três critérios no caminho de cálculo. As referências a linhas antigas identificam trechos removidos pelo diff. `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:2766,2889–2896,3331–3345` · `app/ponto/services/cartorio.py:163–166,286–307`

| Arquivo e item | Mudança da raia | Destino e obrigação, quando fica | Chamadores ou leitores verificados |
|---|---|---|---|
| `app/core/medida_turno_do_par.py:261` `_gap` | Troca a propagação por nome por dependências entre escritas para detectar herança de `_prev_dj`. | Volta à main. | `app/core/medida_turno_do_par.py:431` |
| `app/core/medida_turno_do_par.py:292` na main, `_gap.source` | Remove o leitor legado de aliases. | Volta à main com `_gap`. | `_gap`, lado `-` do hunk em `app/core/medida_turno_do_par.py:287` na main. |
| `app/core/medida_turno_do_par.py:302` `_gap.position` | Introduz ordenação de escritas por linha e coluna. | Sai. | `app/core/medida_turno_do_par.py:312` |
| `app/core/medida_turno_do_par.py:305` `_gap.reads` | Resolve origens pela escrita anterior, com leitura conservadora quando ela falta. | Sai. | `app/core/medida_turno_do_par.py:319` |
| `app/core/regua_cct.py:428` `get_motor_cct` | Captura a empresa e injeta o leitor da versão de HE com a CCT ligada ou desligada. | Fica a alimentação da versão da competência para a HE por jornada, consumida na porta do motor. A seleção de classe e a regra da CCT seguem a main. `app/core/regua_cct.py:457–484` · `app/ponto/motor_calculo_v2.py:2766,3331–3345,4040–4119` | Mensal `app/ponto/services/fechamento.py:959,1051`, espelho `app/ponto/services/espelho.py:1088`, calculador `app/ponto/calculador/alimentacao.py:459`, chamados `app/chamados/juizes.py:2250`. |
| `app/core/regua_cct.py:437` `get_motor_cct.versao_he_para` | Fecha sobre a empresa e resolve por dia a versão de apuração. | Fica para usar a competência da empresa no mesmo caminho da HE por jornada. `app/ponto/services/cartorio.py:302–307` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:463,484` · `app/ponto/motor_calculo_v2.py:917,3333` |
| `app/core/regua_cct.py:438` import de `versao_para` | Liga a fábrica ao leitor de versão do cartório. | Fica como dependência da versão usada na porta da HE. `app/core/regua_cct.py:439` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:439` |
| `app/escala/utils.py:315` `_celula_do_marco` | Recebe a ocorrência inteira e publica identidade da batida e, opcionalmente, instante ISO. | Volta à main. | `app/escala/utils.py:663,709,2209` · `app/ponto/services/cartorio.py:751,764` |
| `app/escala/utils.py:332` import de `identidade_da_batida` | Liga a célula ao identificador interno da batida. | Sai. | `app/escala/utils.py:334` |
| `app/escala/utils.py:625` `_match_marcos` | Usa `Ellipsis` para distinguir o modo legado do modo que publica instante e recebe o veredito de cadastro. | Volta à main. | `app/escala/utils.py:448,830,1810,1861` · `app/chamados/detector_anomalias.py:200` · `app/ponto/motor_calculo_v2.py:3506` |
| `app/escala/utils.py:1417` `montar_grade_prevista_periodo_por_turno` | Passa a batida inteira ao reassentar uma órfã na célula. | Volta à main. | Sítio alterado `app/escala/utils.py:2209`; demais chamadores [nao verificado]. |
| `app/folha/export.py:1439` `avisos_de_apuracao` | Decodifica o prefixo e a data do aviso mensal em registros para a medição. | Sai. | `app/folha/porta_export.py:593,676` |
| `app/folha/export.py:1441` import de `datetime` | Alimenta o parser da data do aviso. | Sai. | `app/folha/export.py:1453` |
| `app/folha/export.py:1443` import de `VereditoAusente` | Fornece ao parser o prefixo do aviso. | Sai. | `app/folha/export.py:1445` |
| `app/folha/export.py:1460` `motivos_retencao_espelho` | Acrescenta aos motivos da célula os avisos de apuração do mensal. | Volta à main. | `app/folha/export.py:1084–1089` |
| `app/folha/export.py:1467` import de `VereditoAusente` | Fornece o prefixo que passa a participar da retenção. | Sai. | `app/folha/export.py:1469–1471` |
| `app/folha/management/commands/regerar_txt_dominio.py:32` `_publicar_novo` | Extrai a escrita do arquivo `NOVO` e da mensagem de saída. | Sai. | `app/folha/management/commands/regerar_txt_dominio.py:124,157` |
| `app/folha/management/commands/regerar_txt_dominio.py:49` `Command.handle` | Confere emissões, adquire travas por lote e adia os arquivos `NOVO` nas competências sujeitas à medição. | Volta à main. | Entrada do comando `app/folha/management/commands/regerar_txt_dominio.py:38,49` · `app/config/crons.py:1106`. |
| `app/folha/management/commands/regerar_txt_dominio.py:56` import de `folha.porta_export` | Traz a exceção, a conferência e o corte por competência. | Sai. | `app/folha/management/commands/regerar_txt_dominio.py:70,84–86,140–151` |
| `app/folha/models.py:174` `ExportacaoDominio.registrar` | Confere a porta antes de calcular o hash e registrar o TXT. | Volta à main. | `app/folha/views.py:276` · `app/folha/management/commands/regerar_txt_dominio.py:138` |
| `app/folha/models.py:177` import de `conferir_nova_emissao` | Liga o registrador ao novo bloqueio. | Sai. | `app/folha/models.py:179` |
| `app/folha/porta_export.py:319` `he_acima_do_teto_por_dia` | Exige base publicada e pula o dia inteiro se faltar base em um dos períodos. | Volta à main. | `app/folha/porta_export.py:687` |
| `app/folha/porta_export.py:342` import de `ponto.motor_calculo_v2` | Retira `_trabalhado_da_base_da_he` e mantém `dobra_sem_o_suprimido`. | Volta à main com o leitor legado da base. | `app/folha/porta_export.py:352–373` · lado `-` do hunk em `app/folha/porta_export.py:338` na main. |
| `app/folha/porta_export.py:381` `MEDICAO_PAR_VIGENTE` | Introduz o selo `PAR-PELO-TURNO-v5.1`. | Sai. | `app/folha/porta_export.py:797,1000,1503` |
| `app/folha/porta_export.py:384` `EmissaoTxtRecusada` | Cria a exceção específica da nova conferência de emissão. | Sai. | `app/folha/porta_export.py:395` · `app/folha/views.py:154` · `app/folha/management/commands/regerar_txt_dominio.py:85,140,150` |
| `app/folha/porta_export.py:388` `exige_medicao_par` | Exige a nova medição pela competência, sem consultar o motor. | Sai. | `app/folha/porta_export.py:394,470,890,1502` · `app/folha/management/commands/regerar_txt_dominio.py:70` |
| `app/folha/porta_export.py:392` `conferir_nova_emissao` | Aplica a conferência da porta a entradas diretas de emissão. | Sai. | `app/folha/models.py:179` · `app/folha/management/commands/regerar_txt_dominio.py:84,149` |
| `app/folha/porta_export.py:398` `_teto_he_sem_medicao` | Marca como não medidos, entre outros, feriado, C9, HE agrupada, noturno reduzido e dobra. | Sai. | `app/folha/porta_export.py:675` |
| `app/folha/porta_export.py:400` import de `ponto.calculador.nucleo` em `_teto_he_sem_medicao` | Lê trabalho e folga e captura resultado sem períodos. | Sai. | `app/folha/porta_export.py:409–411` |
| `app/folha/porta_export.py:401` import de `VereditoAusente` | Inclui os dias da anomalia na lista de não medidos. | Sai. | `app/folha/porta_export.py:405` |
| `app/folha/porta_export.py:427` `medir` | Cruza avisos de retirados e períodos publicados, filtra dias da testemunha e soma os não medidos a `falhas`. | Volta à main. | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` |
| `app/folha/porta_export.py:439` import de `CelulaDia` | Troca o alias `_CelulaInv` pelo nome direto na testemunha movida. | Volta à main. | `app/folha/porta_export.py:685` |
| `app/folha/porta_export.py:440` import de `escala.utils` | Consolida os imports de previsto e intervalo e retira os aliases da testemunha anterior. | Volta à main. | `app/folha/porta_export.py:689–690` |
| `app/folha/porta_export.py:441` import de `folha.export` | Acrescenta o parser de avisos à classificação já usada. | Volta à main. | `app/folha/porta_export.py:585,593,676` |
| `app/folha/porta_export.py:442` import de `ponto.calculador.nucleo` em `medir` | Passa a ler os períodos da testemunha pelo leitor comum e a tratar ausência do resultado. | Sai desse sítio. | `app/folha/porta_export.py:679–681` |
| `app/folha/porta_export.py:872` `lavrar` | Grava no carimbo o selo da PAR e a lista de não medidos. | Volta à main. | `app/folha/porta_export.py:1385` |
| `app/folha/porta_export.py:917` `conferir` | Exibe a quantidade de casos sem HE medida e até oito ocorrências. | Volta à main. | `app/folha/porta_export.py:394,1547` |
| `app/folha/porta_export.py:985` `lavrar_verde_para_teste` | Acrescenta ao carimbo de teste o selo e uma lista vazia. | Volta à main. | O helper chama `concluir` em `app/folha/porta_export.py:998`; chamadores de teste [nao verificado]. |
| `app/folha/porta_export.py:1466` `estado_da_porta` | Recusa carimbo de valor zero se faltar o selo ou a lista vazia. | Volta à main. | `app/folha/porta_export.py:926,1525,1542` |
| `app/folha/views.py:105` `gerar_dominio_txt` | Extrai o corpo transacional e captura a recusa do registrador. | Volta à main. | `app/folha/urls.py:21` |
| `app/folha/views.py:133` import de `folha.porta_export` | Acrescenta `EmissaoTxtRecusada` ao import da porta já usada pela tela. | Volta à main. | `app/folha/views.py:136,154` |
| `app/folha/views.py:155` import de `resposta_acao` | Alimenta a resposta do novo `except`. | Sai desse sítio. | `app/folha/views.py:157` |
| `app/folha/views.py:156` import de `reverse` | Resolve a rota de volta no novo `except`. | Sai desse sítio. | `app/folha/views.py:157` |
| `app/folha/views.py:160` `_gerar_txt_conferido` | Move montagem, aprovações, auditoria, registro e resposta para dentro do helper. | Sai, com o corpo legado de volta em `gerar_dominio_txt`. | `app/folha/views.py:153` |
| `app/ponto/adaptador_motor.py:1` docstring | Substitui a descrição do trio legado pela descrição curta de transporte. | Volta à main. | Contrato consumido em `app/ponto/motor_calculo_v2.py:608–615`. |
| `app/ponto/adaptador_motor.py:3` import de `ponto.turnos` | Traz identidade, blocos e pausas ao módulo e antecipa o import de `intervalos_do_turno`. | Volta à main. | `app/ponto/adaptador_motor.py:29,61,109,130,145,153` |
| `app/ponto/adaptador_motor.py:22` `ParDoTurno` | Introduz uma tupla de pontas com identidade e origem. | Sai do recorte inventariado. Dependência dessa classe para calcular HE sobre os pares legados [nao verificado]. | `app/ponto/adaptador_motor.py:62–64,129,154,191` |
| `app/ponto/adaptador_motor.py:27` `ParDoTurno.__new__` | Guarda as duas horas, as identidades das marcas e a origem. | Sai com a classe. | `app/ponto/adaptador_motor.py:62–64,129,154,191` |
| `app/ponto/adaptador_motor.py:35` `_PeriodosComAta.__init__` | Troca `entradas_recusadas` por mapas de pares, vãos, fragmentos e fechos. | Volta à main. | `app/ponto/adaptador_motor.py:81` |
| `app/ponto/adaptador_motor.py:46` `_PeriodosComAta.descartar` | Exclui o candidato dos períodos, fechos, mapas e pausas pela identidade. | Sai. | `app/ponto/motor_calculo_v2.py:782,2714` |
| `app/ponto/adaptador_motor.py:56` `PeriodosDoMotor` | Nomeia o tipo do novo trio. | Sai com o contrato novo. | `app/ponto/adaptador_motor.py:74` · `app/ponto/motor_calculo_v2.py:608,3202,3943` |
| `app/ponto/adaptador_motor.py:59` `_blocos_julgados` | Abre um bloco em cada pausa marcada. | Sai. | `app/ponto/adaptador_motor.py:121,135,178` |
| `app/ponto/adaptador_motor.py:67` `_fragmento_contido` | Confere contenção e identidade nas pontas coincidentes. | Sai. | `app/ponto/adaptador_motor.py:181` |
| `app/ponto/adaptador_motor.py:74` `periodos_de_turnos` | Troca o trio por listas e mapas por identidade, com uma segunda receita, C9 e seleção de blocos. | Volta à main. | `app/ponto/motor_calculo_v2.py:613` |
| `app/ponto/adaptador_motor.py:76` import de `timezone` | Troca o alias `_tz` usado pelas mensagens. | Volta à main. | `app/ponto/adaptador_motor.py:114` |
| `app/ponto/adaptador_motor.py:90` `periodos_de_turnos.registrar` | Liga o par ao turno e à pausa pela identidade. | Sai. | `app/ponto/adaptador_motor.py:134,152,155,188` |
| `app/ponto/adaptador_motor.py:94` `periodos_de_turnos.acrescentar` | Deduplica os candidatos pela identidade. | Sai. | `app/ponto/adaptador_motor.py:146,160,166,168,189,192` |
| `app/ponto/adaptador_motor.py:99` `periodos_de_turnos.pergunta` | Deduplica avisos de abertura ou orfandade pela identidade da marca. | Sai. | `app/ponto/adaptador_motor.py:127,163,174` |
| `app/ponto/calculador/alimentacao.py:35` `pausas_descontadas_do_motor` | Prefere as pausas marcadas como descontadas na partição. | Volta à main. | `app/ponto/calculador/alimentacao.py:141` · `app/ponto/calculador/periodo.py:753` |
| `app/ponto/calculador/alimentacao.py:44` `segmentos_do_motor` | Troca o reconhecimento do bloqueio e trata base que termina na saída ou depois dela como integral. | Volta à main. | `app/ponto/calculador/alimentacao.py:327` |
| `app/ponto/calculador/alimentacao.py:412` `_HE_DO_MOTOR` | Mapeia rubricas da sombra aos campos de HE para C9 autorizado ou retido. | Sai. | `app/ponto/calculador/alimentacao.py:628,663` |
| `app/ponto/calculador/alimentacao.py:421` `rubricas_por_dia` | Troca a visita aos bloqueados, suprime pontualidade no L-084 e reaproveita HE e intra de C9. | Volta à main. | `app/ponto/services/fechamento.py:1535` · `app/ponto/management/commands/diff_calculador.py:416` |
| `app/ponto/calculador/alimentacao.py:449` import de `ponto.calculador.nucleo` | Acrescenta `periodos_do_resultado` para indexar estados e trabalho por dia. | Volta à main. | `app/ponto/calculador/alimentacao.py:546,569` |
| `app/ponto/calculador/periodo.py:159` import de `ponto.motor_calculo_v2` | Troca `MotorBase` e o leitor legado da base por `localizar` e helpers locais. | Volta à main. | `app/ponto/calculador/periodo.py:295,760,846` · lado `-` do hunk em `app/ponto/calculador/periodo.py:156` na main. |
| `app/ponto/calculador/periodo.py:287` `_trabalhado_da_base_da_he` | Passa a ler localmente a base publicada ou o trabalhado. | Sai desse módulo com a volta do import legado. | `app/ponto/calculador/periodo.py:846` |
| `app/ponto/calculador/periodo.py:294` `_intra_real` | Recalcula localmente a duração das pausas. | Sai. | `app/ponto/calculador/periodo.py:760` |
| `app/ponto/calculador/periodo.py:550` `reler` | Conserva publicações de partição e dobra e limita a redistribuição de HE aos períodos normais. | Volta à main. | Chamador de produção [nao verificado]. |
| `app/ponto/calculador/regras.py:391` `_noturna_da_dobra_cheia` | Usa noturno de relógio e trabalhado já publicados quando há partição. | Volta à main. | `app/ponto/calculador/regras.py:419,437,449,451` |
| `app/ponto/calculador/regras.py:400` `particionar_ft` | Dá precedência à partição ao separar a noturna da dobra de feriado. | Volta à main, inclusive no a6. | `app/ponto/services/fechamento.py:1233` · `app/ponto/management/commands/diff_calculador.py:160` · `x_aval.txt:2` |
| `app/ponto/calculador/regras.py:684` `do_dia` | Aceita intra e HE publicadas e, quando vem HE de C9, pula a recomposição da faixa e do split noturno. | Volta à main. | `app/ponto/calculador/alimentacao.py:629` |
| `app/ponto/calculador/regras.py:950` import de `he_noturna` | Move o import para o ramo que ainda calcula o split. | Volta ao ramo legado com `do_dia`. | `app/ponto/calculador/regras.py:960` |
| `app/ponto/janela_he.py:20` `marco_no_dia` | Altera a docstring sobre a origem do dia. | Volta o texto da main. | `app/ponto/janela_he.py:56,66,121,177` · `app/ponto/motor_calculo_v2.py:1866,1993,2036,2475` |
| `app/ponto/janela_he.py:72` `dentro_da_janela` | Atualiza na docstring a lista de leitores do limiar. | Volta o texto da main. | `app/ponto/janela_he.py:127,183,306` |
| `app/ponto/janela_he.py:82` `minutos_fora_da_extra` | Retira da docstring a referência ao montador legado. | Volta o texto da main. | `app/ponto/janela_he.py:126,182,305` |
| `app/ponto/janela_he.py:144` `saida_efetiva` | Recebe `entrada` e permite classificar após meia-noite o par que começou no marco efetivo ou depois dele. | Volta à main. | `app/ponto/motor_calculo_v2.py:1990–1998` |
| `app/ponto/janela_he.py:192` `minutos_inteiros` | Introduz arredondamento para as novas medidas de ponta e recorte. | Sai. | `app/ponto/motor_calculo_v2.py:1183,2150,2156` |
| `app/ponto/janela_he.py:197` `pendencias_dos_pares_por_dia` | Lê avisos ou pendências publicados no par, pelo dia julgado. | Sai. | `app/ponto/services/espelho.py:419` |
| `app/ponto/janela_he.py:199` import de `periodos_do_resultado` | Alimenta a leitura das pendências por par. | Sai desse sítio. | `app/ponto/janela_he.py:202` |
| `app/ponto/janela_he.py:210` `recortes_da_janela_por_dia` | Troca a diferença entre pontas pela publicação do motor e acrescenta chave por identidade e instante. | Volta à main. | `app/ponto/services/espelho.py:394,420` |
| `app/ponto/janela_he.py:235` `ponta_recortada` | Acrescenta casamento pela identidade do par e pelo instante. | Volta à main. | `app/ponto/janela_he.py:317` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:34` `Command.handle` | Alimenta a versão de HE na chamada direta à fábrica. | Fica a alimentação do vigia para medir o 12x36 atual com a versão da competência, sob a mesma decisão do motor. `app/ponto/management/commands/vigiar_motor_autoridade.py:58–61` · `app/ponto/motor_calculo_v2.py:2766,3333` · `x_aval.txt:4` | `app/config/crons.py:644` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:39` import de `versao_para` | Dá ao vigia a mesma fonte da versão de HE. | Fica com a alimentação do vigia e a mesma porta de HE. `app/ponto/management/commands/vigiar_motor_autoridade.py:59` · `app/ponto/motor_calculo_v2.py:3333` | `app/ponto/management/commands/vigiar_motor_autoridade.py:59` |
| `app/ponto/services/cartorio.py:32` import de `VERSAO_HE_POR_JORNADA` | Traz o identificador da regra de HE à declaração de horizontes. | Fica para declarar a versão que a porta da HE consulta. `app/ponto/services/cartorio.py:163–166,306` · `app/ponto/motor_calculo_v2.py:3334` | `app/ponto/services/cartorio.py:165,306` |
| `app/ponto/services/cartorio.py:163` `REGRA_VERSOES` | Acrescenta a versão de HE com horizonte `2026-11` ao lado da versão da razão da sobra. | Fica para o corte por competência da HE por jornada. `app/docs/PROMPTS.md:3840` · `app/ponto/motor_calculo_v2.py:3333–3341` | `app/ponto/services/cartorio.py:281,300–307` |
| `app/ponto/services/cartorio.py:286` `versao_para` | Separa a versão de apuração da versão da ata pelo argumento `assunto`. | Fica para resolver a competência pela janela da empresa e alimentar a porta da HE. O assunto padrão exclui a versão nova. `app/ponto/services/cartorio.py:302–307` · `app/ponto/janelas.py:72–75` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:439` · `app/ponto/management/commands/vigiar_motor_autoridade.py:59` · leitores da ata `app/ponto/services/cartorio.py:1236,1403`. |
| `app/ponto/services/car

[truncado em 20000 de 50548 caracteres]

## 13/12 20:26 · sessao f15127ea297d · PAR-PELO-TURNO · leitura · origem=Code



## 13/12 20:26 · sessao f15127ea297d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: a comparação por motor e competência confirma zero fora do 12x36 atual desde 2026-11? | onde: app/ponto/motor_calculo_v2.py:2766

A porta atual deixa passar `Motor12x36` além de `Motor12x36ComEscala`. Ela testa o ciclo no mensal e só consulta a versão ao calcular o excedente, depois de o pareamento, a janela, a partição e o C9 já terem afetado o resultado. Mesmo na versão anterior, o ramo por par já usa a base e a regra de ponta autorizada da raia. `app/ponto/motor_calculo_v2.py:2701` · `app/ponto/motor_calculo_v2.py:2766` · `app/ponto/motor_calculo_v2.py:2881` · `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331`

O destino abaixo aplica o aval B. A HE por jornada desconta o previsto uma vez e publica as faixas e o reflexo no DSR para `Motor12x36ComEscala`, ciclo `12x36`, desde a competência `2026-11`. O mesmo C9 do juiz chega aos leitores desse recorte conforme o DESENHO. A lei de 23/11 e o C9 do Partido e do Comercial ficam na fatia 2. A6 segue a main. Os oito casos das competências 08–10 seguem a regra antiga e vão como aviso ao DP. O aval veda regravar mensal, DiaPago, ata ou retrato de competência exportada ou paga. `x_aval_b_2005.txt:1` · `x_aval.txt:2` · `x_aval.txt:3` · `app/docs/BACKLOG.md:2426` · `app/docs/RELATO.md:133`

## Inventário

**M** = `app/ponto/motor_calculo_v2.py`. **H** numera os cabeçalhos `@@` do anexo em ordem. Para símbolos removidos, a linha em M aponta a vizinhança na cópia e o hunk contém o corpo antigo. Nas linhas **fica**, **porta HE** indica o recorte único de classe exata, ciclo e versão da competência. As duas partes dessa decisão estão hoje separadas entre o mensal e o excedente. A versão vem de `get_motor_cct` e da competência empresarial do dia julgado em `versao_para`. `x_diff_raia_motor.txt:1` · `M:2766` · `M:3331` · `app/core/regua_cct.py:437` · `app/ponto/services/cartorio.py:301`

| H | Arquivo e símbolo | Mudança da raia | Destino | Chamadores ou leitores |
|---|---|---|---|---|
| 1 | `M:16` `import logging` | Sobe o logging usado na apuração. | **Sai** do topo com a volta dos imports locais da main. | `M:1502`, `M:1659` |
| 1 | `M:17` `from contextlib import nullcontext` | Dá contexto vazio à leitura sem transação. | **Sai**. | `M:177` |
| 1 | `M:20` import de `dataclasses` | Acrescenta `replace` para reclassificar janela e trechos. | **Volta à main**. | `M:1741`, `M:1771`, `M:2026` |
| 1 | `M:21` import de `typing` | Troca `Tuple` por `TYPE_CHECKING`, conservando `List` e `Optional`. | **Fica** `TYPE_CHECKING` para a anotação do C9 recebido do juiz sob a porta HE. Volta `Tuple` nas assinaturas legadas. | `M:23`, `M:272` |
| 1 | `M:24` import de `PeriodosDoMotor` | Anota o retorno do adaptador novo. | **Volta à main** no contrato compartilhado. | `M:608`, `M:3183`, `M:3202`, `M:3360`, `M:3653`, `M:3944` |
| 1 | `M:25` import de `C9` | Anota o veredito no período. | **Fica** para tipar o transporte do mesmo C9 do juiz aos leitores sob a porta HE. | `M:272`, `M:2900` |
| 2 | `M:81` `_JanelaHE` | Substitui o dicionário da janela por um registro tipado com decisão. | **Sai** com o contrato novo da janela. | `M:1795`, `M:1884` |
| 3 | `M:105` `_uniao_de_trechos` | Une intervalos sobrepostos e contíguos. | **Sai** desta fatia. | `M:131`, `M:143` |
| 3 | `M:117` `_janelas_noturnas` | Gera e une janelas de relógio com prorrogação e limite de 26 h. | **Sai** desta fatia. | `M:136`, `M:142` |
| 3 | `M:134` `minutos_noturnos` | Mede a união das janelas onde a main somava os segmentos. | **Volta à main**. | `M:494`, `app/ponto/calculador/regras.py:85` |
| 3 | `M:140` `minutos_noturnos_dos_intervalos` | Troca a medida legada por interseção com a união dos trechos. | **Volta à main**. | `M:495`, `M:1162`, `M:2312`, `app/ponto/calculador/regras.py:442` |
| 3 | `M:145` `MAX_TURNO_MIN` | Remove a constante de 26 h do módulo. | **Volta à main**. | Chamador de execução [nao verificado]. O juiz tem teto próprio em `app/ponto/turnos.py:379`. |
| 3 | `M:148` `VereditoAusente` | Acrescenta anomalia estruturada para par, previsto ou decisão sem resposta. | **Sai**. Aplica-se a lista única ao DP do aval. | `M:2777`, `M:3171`, `app/ponto/services/fechamento.py:432`, `app/ponto/services/fechamento.py:983`, `app/folha/porta_export.py:405` |
| 3 | `M:151` `VereditoAusente.PREFIXO` | Padroniza o prefixo do novo aviso. | **Sai**. | `M:166`, `app/ponto/services/fechamento.py:1198`, `app/folha/export.py:1445`, `app/folha/export.py:1470` |
| 3 | `M:159` `VereditoAusente.__new__` | Anexa causa, dia, marcas e rótulo ao texto. | **Sai**. | `M:2777`, `M:3171` |
| 3 | `M:170` `VereditoAusente.__getnewargs__` | Expõe os argumentos de reconstrução do aviso. | **Sai**. | Chamador explícito [nao verificado]. |
| 3 | `M:174` `_savepoint_da_leitura` | Abre savepoint para a foto das decisões e a consulta ao previsto. | **Sai** com esse tratamento de leitura. | `M:1494`, `M:1636` |
| 3 | `M:175` import de `django.db.connection, transaction` | Alimenta o savepoint condicional. | **Sai**. | `M:177` |
| 3 | `M:181` `_PontaDoPar` | Registra batida, marco, lado, decisão e identidade da ponta. | **Sai** com a partição. | `M:1737`, `M:2036`, `M:2039` |
| 3 | `M:190` `_MedidaDaPonta` | Registra minutos medidos e pendentes por ponta. | **Sai** com a partição. | `M:285`, `M:2152` |
| 3 | `M:197` `TrechoDoPar` | Modela base, cauda, recorte e pausa por par. | **Sai** desta fatia. | `M:284`, `M:2099`, `app/ponto/calculador/alimentacao.py:38` |
| 3 | `M:211` `TrechoDoPar.bruto` | Mede a duração do trecho em segundos. | **Sai**. | `M:2103`, `M:2124` |
| 3 | `M:215` `TrechoDoPar.liberavel` | Zera a medida liberável de pausa julgada ou vão sem gozo. | **Sai**. | `M:1178`, `M:2133` |
| 4–6 | `M:220` `PeriodoCalculo` | Acrescenta identidade, C9, grupo de HE e campos de partição, intra, rubricas, pendência e banco. | **Fica** o transporte de identidade e do mesmo C9 para os leitores sob a porta HE. A base volta ao contrato da main. Saem os campos exclusivos da partição e o `grupo_he` usado para excluir medição na folha. | `M:2881`, `M:2900`, `M:3344`, `app/ponto/calculador/periodo.py:754`, `app/ponto/janela_he.py:204`, `app/folha/porta_export.py:415` |
| 6 | `M:295` `PeriodoCalculo.__post_init__` | Troca escrita e validação conjuntas por validação isolada mais permissiva. | **Volta à main**. | Construtores em `M:3215`, `M:3367`, `M:3658` |
| 6 | `M:299` `PeriodoCalculo.trechos_da_rubrica` | Projeta base e cauda autorizada da partição. | **Sai**. | `M:1178`, `M:1191`, `M:2185`, `M:3387` |
| 6 | `M:304` `PeriodoCalculo.minutos_da_rubrica` | Soma base e cauda autorizada e exige base publicada. | **Sai**. | `M:2179`, `M:3241`, `M:3534`, `M:3679`, `M:3750` | [nao verificado]
| 7 | `M:320` `_trabalhado_da_base_da_he` | Remove o leitor que usava o trabalhado quando a base era `None`. | **Volta à main**. | Corpos antigos de dobra e banco em H43 e H83. O homônimo de `app/ponto/calculador/periodo.py:287` é separado. |
| 8 | `M:325` `ResultadoMes` | Remove `dias_sem_previsto_fora_da_janela`. | **Volta à main**. | Escritor antigo do mensal em H66, `M:3164`. Demais leitores [nao verificado]. |
| 9–10 | `M:464` `he_noturna` | Acrescenta `trechos_extra` à medição do split de HE noturna. | **Volta à main**. O split recebe as novas faixas elegíveis pela chamada já existente. | `M:1196`, `app/ponto/calculador/regras.py:394`, `app/ponto/calculador/regras.py:950`. Chamador do argumento novo [nao verificado]. |
| 11 | `M:536` `_MarcosComPrevisao` | Acrescenta um mapa que consulta previsão sob demanda. | **Sai**. | `M:1025` |
| 11 | `M:539` `_MarcosComPrevisao.__init__` | Guarda o mapa e a função de previsão. | **Sai**. | `M:1025` |
| 11 | `M:543` `_MarcosComPrevisao.get` | Preenche a borda faltante ao primeiro acesso. | **Sai**. | `app/ponto/turnos.py:997`, `app/ponto/turnos.py:1253`, `app/ponto/turnos.py:1306` |
| 12 | `M:550` `turnos_via_autoridade` | Troca DNA direto por marcos suplementados e muda a projeção do Partido. | **Volta à main**. | `M:612`, `app/ponto/management/commands/aplicar_09_corte_b.py:143`, `app/ponto/management/commands/vigiar_motor_autoridade.py:67` |
| 12 | `M:563` import de `escala.utils.marcos_dna_periodo` em `turnos_via_autoridade` | Remove a leitura direta do DNA. | **Volta à main**. | Corpo antigo em H12. |
| 13 | `M:608` `_periodos_via_autoridade` | Passa a reaproveitar turnos julgados e a pedir adaptação especial ao Partido. | **Fica** o repasse do mesmo veredito C9 e do par do juiz sob a porta HE. A adaptação geral e a seleção do Partido voltam à main. | `M:3211`, `M:3364`, `M:3655`, `M:3946`, `app/ponto/adaptador_motor.py:74` |
| 14–18 | `M:617` `_periodos_pelo_marco` | Troca substituição por dia por escolha de identidade e sobreposição, exige veredito e muda o tratamento de falha da ata. | **Volta à main**. O transporte do veredito elegível vem pela chamada de H13. | `M:614` |
| 15 | `M:679` import de `ParDoTurno` | Passa a construir um par identificado no ramo da ata. | **Sai** desse ramo. | `M:725` |
| 15 | `M:680` import de `identidade_da_batida` no ramo da ata | Permite distinguir luzes e batidas por identidade. | **Sai** desse ramo. | `M:695`, `M:744`, `M:756` |
| 15–16, 18 | `M:687` `_periodos_pelo_marco._instante_real` | Remove a recuperação legada do instante cru das pontas e pausas. | **Volta à main**. | Corpos antigos em H16 e H18. |
| 15–17 | `M:687` `_periodos_pelo_marco.batida_da_luz` | Resolve a luz por minuto e tenta eliminar a batida vizinha da ponta oposta. | **Sai**. | `M:721`, `M:745` |
| 15 | `M:699` import local de `logging` no ramo da ata | Remove o log local junto com a captura da falha de `periodos_do_dia`. | **Volta à main**. | Corpo antigo em H15. |
| 19 | `M:848` `VERSAO_HE_POR_JORNADA` | Declara a versão 6 para a HE por jornada. | **Fica** como corte de competência da porta HE. | `M:3334`, `M:3341`, `app/ponto/services/cartorio.py:32`, `app/ponto/services/cartorio.py:165`, `app/ponto/services/cartorio.py:306` |
| 19 | `M:858` `MotorBase.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` | Muda o comentário para incluir o Partido, com o literal ainda `True`. | **Volta à main** no comentário. O efeito do Partido está nos chamadores. | `M:1991`, `M:3373` |
| 20–23 | `M:866` `MotorBase.__init__` | Recebe o callback de versão e inicializa estados de falha, decisão, janela e cobertura da ata. | **Fica** o callback para a obrigação de HE por competência, lido na porta HE. Os demais estados novos saem com seus ramos. | `M:3333`, `M:4110`, `M:3939` |
| 24 | `M:994` `MotorBase._marcos_do_pareamento` | Combina DNA, marcos do dia, previsão e consulta à véspera. | **Sai**. | `M:570`, `M:1045` |
| 24 | `M:996` import de `marcos_dna_do_pareamento` | Alimenta o mapa novo de bordas. | **Sai** deste caminho. | `M:1002` |
| 24 | `M:1009` import de `vinculo_cobre_a_data` | Condiciona a previsão complementar à vigência. | **Sai** deste caminho. | `M:1012` |
| 24 | `M:1011` `_marcos_do_pareamento.prever` | Consulta a previsão e devolve a borda de um dia coberto. | **Sai**. | `M:1025`, `M:1027` |
| 24 | `M:1032` `MotorBase._turnos_do_juiz` | Muda a alimentação do juiz com novas bordas previstas e papéis da ata. | **Volta à main** na receita. O veredito do juiz continua sendo a fonte para o transporte elegível. | `M:2700`, `app/ponto/services/fechamento.py:373` |
| 24 | `M:1037` import de `ponto.turnos` em `_turnos_do_juiz` | Acrescenta `papel_por_minuto_da_ata`. | **Volta à main**. | `M:1054` |
| 24 | `M:1042` import de `marcos_dna_periodo` em `_turnos_do_juiz` | Remove a leitura de DNA da receita legada. | **Volta à main**. | Corpo antigo em H24. |
| 24 | `M:1057` `MotorBase._dia_do_turno` | Remove o mapa de dia do juiz por instante de entrada. | **Volta à main**. | Mensal antigo, H57 em `M:2697`. Demais chamadas legadas [nao verificado]. |
| 24 | `M:1059` `MotorBase.remover_duplicatas` | Ordena por instante e identidade e exige marca oposta retida estritamente entre instantes. | **Volta à main**. | `M:1049`, `M:2702` |
| 24 | `M:1067` import de `identidade_da_batida` na deduplicação | Alimenta o desempate e a ordem do filtro novo. | **Sai** desse caminho. | `M:1069` |
| 25 | `M:1089` `MotorBase._feriado_dobra_no_dia` | Acrescenta a guarda de dia não nulo. | **Volta à main**, inclusive no a6. | `M:1677`, `M:2042`, `app/ponto/calculador/regras.py:363`, `app/ponto/calculador/regras.py:428` |
| 25 | `M:1111` `MotorBase._dia_do_turno_do_par` | Troca a resposta por instante com degradação civil por consulta de identidade que pode devolver `None`. | **Volta à main**. | `M:1834`, `M:2064`, `M:2430`, `M:3235`, `M:3673` |
| 26 | `M:1145` `MotorBase.calcular_noturnas` | Remove a função que calculava relógio, descontava pausa e aplicava o fator legal. | **Volta à main**. | Escritor antigo em H26. |
| 26 | `M:1153` `MotorBase._noturno_dos_trechos` | Mede noturno dos trechos selecionados na partição do par. | **Sai**. | `M:1170`, `M:1182`, `M:2186`, `M:3387` |
| 26 | `M:1167` `MotorBase._escrever_noturnas` | Publica noturno pela partição e passa a gravar o noturno da cauda autorizada. | **Volta à main**. | `M:1780`, `M:2999`, `M:3242`, `M:3382`, `M:3680` |
| 26 | `M:1175` `MotorBase._noturno_das_pontas_autorizadas` | Mede e arredonda o noturno por ponta autorizada. | **Sai**. | `M:1173` |
| 26 | `M:1176` import de `minutos_inteiros` em `_noturno_das_pontas_autorizadas` | Alimenta o arredondamento por ponta. | **Sai**. | `M:1183` |
| 26 | `M:1186` `MotorBase._aplicar_he_noturna` | Separa HE de duração e cauda autorizada e reparte o noturno pelo total das faixas. | **Volta à main** na fórmula de split. | `M:1701`, `M:1221`, `M:3313`, `M:3576`, `M:3715` |
| 26 | `M:1205` `MotorBase._escrever_he_diaria` | Distribui ponta autorizada no par correspondente e duração no último par. | **Sai** desta fatia. | Partido `M:3600`, Comercial `M:3832` |
| 27 | `M:1223` `MotorBase._aplicar_teto_pontualidade` | Zera atraso e antecipação em dia com falha do previsto. | **Volta à main**. | `M:3165`, `M:3637`, `M:3920`, `app/ponto/calculador/regras.py:281` |
| 28–31 | `M:1454` `MotorBase._previsto_do_dia` | Marca falha ou colaborador ausente em estado próprio e consulta sob savepoint. | **Volta à main**. | `M:1392`, `M:1523`, `M:1734`, `M:2224`, `M:2877`, `M:3042` |
| 31 | `M:1495` import de `Colaborador` em `_previsto_do_dia` | Move a importação para dentro do savepoint. | **Volta à main**. | `M:1498` |
| 31 | `M:1496` import de `minutos_previstos_do_dia` | Move a importação para o savepoint e tira o alias. | **Volta à main**. | `M:1499` |
| 31 | `M:1501` import local de `logging` em `_previsto_do_dia` | Remove o import local na exceção. | **Volta à main**. | Corpo antigo em H31. |
| 32 | `M:1512` `MotorBase._jornada_do_dia` | Deixa de usar o template quando o `None` veio de falha registrada. | **Volta à main** na resposta ao previsto ausente. | `M:3291`, `M:3332`, `M:3581` |
| 33 | `M:1557` `MotorBase._intervalo_descontado_no_dia` | Remove a captura de erro e o padrão `or 0` da leitura de intervalo. | **Volta à main**. | `M:2218` |
| 33 | `M:1570` import de `Colaborador` em `_intervalo_descontado_no_dia` | Move a importação para fora da antiga captura. | **Volta à main**. | `M:1573` |
| 33 | `M:1571` import de `intervalo_declarado_do_dia` | Tira o alias e move a importação para fora da antiga captura. | **Volta à main**. | `M:1577` |
| 33 | `M:1577` import local de `logging` em `_intervalo_descontado_no_dia` | Remove a importação com a captura antiga. | **Volta à main**. | Corpo antigo em H33. |
| 34 | `M:1581` `MotorBase._extra_declarada` | Troca o padrão `(0, 0)` por `None` sem função e deixa erro de leitura propagar. | **Volta à main**. | `M:1879` |
| 34 | `M:1600` import local de `logging` em `_extra_declarada` | Remove a importação com o tratamento de erro antigo. | **Volta à main**. | Corpo antigo em H34. |
| 35 | `M:1608` `MotorBase._empresa_da_janela_do_dia` | Remove captura de erro e lê `empresa` por acesso direto. | **Volta à main**. | `M:1671`, `M:1732`, `M:1837`, `M:2662` |
| 35 | `M:1618` import de `Colaborador as _Col` | Move a importação para fora da captura antiga. | **Volta à main**. | `M:1619` |
| 36 | `M:1630` `MotorBase._carregar_decisoes_he` | Troca o carregamento sob demanda por foto inicial sob savepoint. | **Volta à main**. | `M:2663`. Chamadas antigas em H36, H37 e H40. |
| 36 | `M:1643` `MotorBase._consultar_decisoes_he` | Extrai a consulta às vigentes e recusas do sistema. | **Sai** como auxiliar. A consulta volta ao carregador da main. | `M:1637` |
| 36 | `M:1644` import de `DecisaoHE` | Move o import da consulta extraída e retira o alias. | **Volta à main** no carregador. | `M:1646` |
| 36 | `M:1651` `MotorBase._decisao_he_no_dia` | Passa a publicar `desconhecida` e a registrar dia afetado. | **Sai**. | `M:1676`, `M:1736`, `M:1875` |
| 36 | `M:1663` `MotorBase._reter_he_do_c9` | Zera rubricas e decide sua liberação, inclusive em folga-feriado. | **Sai** desta fatia. O transporte do C9 elegível fica em `PeriodoCalculo` e no mensal. | `M:2903` |
| 36–38 | `M:1703` `MotorBase._dia_sem_previsto_fora_da_janela` | Troca o bloqueio legado pela republicação da partição e reclassifica o feriado autorizado. | **Volta à main**. | `M:2901` |
| 38 | `M:1789` `MotorBase._alimentacao_dos_marcos` | Injeta células na leitura de marcos do vínculo. | **Sai** com os deltas de janela e pontualidade. | `M:1848`, `M:2438` |
| 38–40 | `M:1795` `MotorBase._janela_do_dia` | Usa dia e identidade julgados, nova L-084, regra de célula sem `hi` e `_JanelaHE`. | **Volta à main**. | `M:1928`, `M:1981`, `M:2019` |
| 40 | `M:1857` import de `marco_no_dia` em `_janela_do_dia` | Troca o alias e passa a usar diretamente o marco do dia julgado. | **Volta à main**. | `M:1867`. Uso antigo em H40. |
| 40 | `M:1857` import de `minutos_ate_o_marco` em `_janela_do_dia` | Remove a régua de distância que a janela usava. | **Volta à main**. | Corpo antigo em H40. |
| 40 | `M:1862` import de `_borda_posicional` em `_janela_do_dia` | Remove a consulta à borda do último turno na L-084 do dia. | **Volta à main**. | Corpo antigo em H40. |
| 41 | `M:1895` `MotorBase._acusa_cadastro_x_realidade` | Acrescenta o instante da batida ao relato. | **Volta à main**. | `M:1947`, `M:2006` |
| 41–42 | `M:1913` `MotorBase._entrada_efetiva` | Permite suprimir diagnóstico e limita a entrada à saída do par. | **Volta à main**. | `M:2028`. Chamada avulsa antiga do 12x36 com escala em H93. |
| 42–43 | `M:1954` `MotorBase._saida_efetiva` | Classifica virada real, limita o recorte ao par e preserva certos pares inteiros após o marco. | **Volta à main**. | `M:2029` |
| 43 | `M:1989` import de `marco_no_dia` em `_saida_efetiva` | Calcula a meia-noite após o dia julgado. | **Sai** desse ramo. | `M:1993` |
| 43 | `M:2015` `MotorBase._janela_do_par` | Reavalia pontas de autorizados, registra trechos e altera a entrada que conta na dobra. | **Volta à main**. | `M:1684`, `M:3221`, `M:3373`, `M:3664` |
| 43 | `M:2032` import de `marco_no_dia` em `_janela_do_par` | Resolve o marco da ponta antecipada registrada. | **Sai** desse ramo. | `M:2036` |
| 43 | `M:2054` `MotorBase._escrever_base_da_he` | Remove o escritor conjunto dos minutos e do instante. | **Volta à main**. | Construtor antigo em H6 e escritores antigos em H43, H63 e H38. |
| 43 | `M:2054` `MotorBase._validar_base_da_he` | Introduz validação isolada que admite base zero sem instante. | **Sai** em favor do escritor da main. | `M:296` |
| 43 | `M:2059` `MotorBase._gravar_base_da_he` | Remove a gravação que usava `None` nos pares sem cauda. | **Volta à main**. | Corpos antigos em H68 e H79. |
| 43 | `M:2059` `MotorBase._montar_particao` | Corta o par pelas bordas efetivas, pausas, vãos e pontas. | **Sai** desta fatia. | `M:1687`, `M:3232`, `M:3378`, `M:3670` |
| 43 | `M:2109` `MotorBase._publicar_particao` | Passa a escrever trabalho, base, fora de janela, intra, medidas e pendências a partir dos trechos. | **Sai** desta fatia. | `M:1743`, `M:1774`, `M:2105`, `M:2998` |
| 43 | `M:2112` import de `min

[truncado em 20000 de 41006 caracteres]

## 13/12 20:25 · sessao 59bd2557819b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: quais trechos, decisões de HE e réguas a apuração em leitura devolve para fechar noturno, banco e C9 dos oito casos? | onde: 4a e 4b

### 4a. Oito históricos na competência de origem

Os oito grupos medidos usaram `Motor12x36ComEscala`, com cadastro de base e ciclo `12x36`, `feriado=False` e `dobra=False`. Em col820 há também um cadastro Partido 6x1, mas o grupo publicado na sonda é do 12x36. A versão indicada é a de HE, selecionada pela competência da empresa. As setas indicam entrada e saída **do par mostrado pela sonda**. O PK, o tipo gravado e o papel atribuído a cada marca ficam [nao verificado]. Os números de HE são da sonda por par. Continuam na regra antiga e seguem como aviso ao DP, com o gravado preservado. `x_motor_dos_casos.txt:2–23` · `x_aval.txt:2–3` · `x_leis.txt:12` · `app/ponto/services/cartorio.py:163–166,286–307`

A HE está em minutos, na ordem **HE50 / HE100**. Na comparação antiga, o limite é descontado em cada par. A faixa HE50 vai até 120 min por par, e o excedente segue em HE100. A tolerância de HE automática do 12x36 na cópia é de 10 min. O limite recebe de volta a menor medida entre a intra indenizada e a pausa já descontada do previsto. A regra da pausa vem da L-031/L-032. `app/ponto/motor_calculo_v2.py:58,2198–2218,3297–3306` · `app/docs/LEIS.md:79–82` · `x_leis.txt:12`

Na tabela, **N** é o noturno de relógio obtido dos horários exibidos, antes de localizar eventuais minutos de pausa ou recorte. As duas cifras, quando diferentes, são sem/com prorrogação pela geometria dos pares exibidos. Com hora reduzida, o noturno legal é `N × 8/7`; com hora normal concedida pela CCT, é `N`. **BH** é a contribuição em minutos dos pares mostrados se o trabalhado creditado for igual à soma das bases da sonda, pela conta `trabalhado − HE50 − HE100 − retirada da dobra`. A coluna BH usa retirada zero porque a sonda marca todos os grupos sem dobra. O saldo mensal e as rubricas efetivamente pagas ficam [nao verificado]. `app/docs/LEIS.md:85–86,115` · `app/ponto/motor_calculo_v2.py:117–145,1149–1173,2136–2140,3175–3181,3838–3865` · `app/ponto/services/dia_pago.py:399–409` · `x_motor_dos_casos.txt:2–13`

| Comp. · empresa · colaborador | Fatia, cadastro e versão HE | Batidas locais dos pares exibidos, em UTC−03 | HE antiga por faixa | Noturno e banco na geometria exibida |
|---|---|---|---|---|
| 08 · 2 · **col278**, 24/07 | Fatia 21/07; ec243, te230, `08:00–16:00`; previsto 420; versão `None`. | `14:59:08.083 → 17:11:49.743`; `18:11:25.148 → 23:12:16.152`. | **0/0**. Bases `132,694333 + 300,850067`; cada par fica abaixo de 420. | N **72,2692**, de `22:00` até a última saída; **82,5934** legais com redução. BH `433,5444 − 0 = 433,5444`. `x_motor_dos_casos.txt:2,15` |
| 08 · 2 · **col442**, 19/08 | Fatia 21/07; ec380, te434, `17:30–05:30`; previsto 720; versão `None`. | `15:15:29.978 → 17:25:49.061`; `17:26:12.653 → 20/08 05:25:28.752`. | **0/0**. Bases `130,318050 + 659,268317`; cada par fica abaixo de 720. | N bruto **420 / 445,4792**. O segundo par tem `719,268317` de relógio e `659,268317` de base. Onde recaem os **60 min** entre os dois? [nao verificado]. BH `789,5864 − 0 = 789,5864`. `x_motor_dos_casos.txt:3,16` |
| 09 · 2 · **col570**, 22/08 | Fatia 21/08; ec920, te179, `19:00–07:00`; previsto 720; versão `1`. | `07:03:08.735286 → 18:55:32.287585`; `18:55:49.731029 → 23/08 06:58:08.748742`. | **0/0**. Bases `712,392538 + 718,145812`; cada par fica abaixo de 720. | N bruto **420 / 538,1458**. Em que trecho estão os `722,316962 − 718,145812 = 4,171150` min que faltam na base do segundo par? [nao verificado]. BH `1.430,5384 − 0 = 1.430,5384`. `x_motor_dos_casos.txt:6,17` |
| 09 · 2 · **col820**, 03/09 | Fatia 21/08; ec949, te233, `19:00–07:00`; previsto 660; versão `1`. Cadastro adicional ec1380, te552, Partido 6x1, `16:00–00:00`. | `14:02:32.448820 → 16:33:58.923103`; `17:35:14.399083 → 04/09 07:03:18.062000`; `04/09 11:51:53.196893 → 13:00:53.867774`. | **0/0** nos três pares. Bases `151,441238 + 660 + 0`. | N bruto **420 / 543,3010**, todo no segundo par. A partição precisa explicar os `808,061049 − 660 = 148,061049` min desse par e os `69,011181` min brutos do terceiro com base zero. BH `811,4412 − 0 = 811,4412`. `x_motor_dos_casos.txt:7,20–21` |
| 09 · 3 · **col876**, 13/09 | Fatia 21/08; ec1159, te180, `19:00–07:00`; previsto 660; versão `1`. | `12:15:22.275 → 23:55:46.156`; `14/09 03:00:00 → 07:00:00`. | **0/0**. O primeiro par excede o previsto em, no máximo, `668,351383 − 660 = 8,351383`, dentro da tolerância. O segundo tem 240. | N bruto **235,7693 / 355,7693**, de `115,7693 + 120/240`. Onde estão os `700,398017 − 668,351383 = 32,046633` min que faltam na base do primeiro par? [nao verificado]. BH `908,3514 − 0 = 908,3514`. `x_motor_dos_casos.txt:9,22` · `app/ponto/motor_calculo_v2.py:58,3297–3306` |
| 10 · 2 · **col599**, 16/10 | Fatia 21/09; ec932, te353, `19:00–07:00`; previsto 660; versão `4`. | `11:28:42.318540 → 17:04:25.902348`; `18:04:33.384561 → 23:42:16.755918`. | **0/0**. Primeira base `335,726397`. A segunda está raspada no anexo de motores. As batidas dão `337,722856`, compatível com `337,7` na sonda e com a soma inferida da HE por jornada em 4b. | N **102,2793**, de `22:00` até a última saída; **116,8906** legais com redução. BH `673,4493 − 0 = 673,4493`, usando a segunda base reconstruída. `x_motor_dos_casos.txt:11,18` · `x_casos_medidos.txt:7` |
| 10 · 2 · **col788**, jornada de 30/09 | Fatia 21/09; ec1301, te241, `14:00–22:00`; previsto 420; versão `4`. A sonda conta três fechados e exibe dois neste grupo. | Ambos em 01/10: `03:48:50.654 → 04:46:16.201`; `06:00:17.574 → 22:58:18.207`. | **120/418,010550** no segundo par. `1.018,010550 − (420 + 60) = 538,010550`. A própria HE identifica o limite de **480**; a diferença de **60** aparece antes da divisão em faixas. | N **115,7292** nos pares separados, de `57,4258` na madrugada mais `58,3035` depois das 22h; **132,2620** legais com redução. BH `1.075,4363 − 538,0106 = 537,4258`. Qual é o terceiro fechado e a que dia/vínculo pertence? [nao verificado]. `x_motor_dos_casos.txt:12,19` · `x_casos_medidos.txt:8` · `app/ponto/motor_calculo_v2.py:2198–2218` |
| 10 · 2 · **col992**, 16/10 | Fatia 15/10; ec1428, te353, `19:00–07:00`; previsto 660; versão `4`. | `10:52:47.202 → 18:57:56.560`; `18:59:11.078 → 17/10 06:56:29.861`. | **0/0**. Bases `485,155967 + 656,342617`; ambas abaixo de 660 mesmo antes de devolver pausa ao limite. | N bruto **420 / 536,4977**. Onde recaem os `717,313050 − 656,342617 = 60,970433` min que faltam na base do segundo par? [nao verificado]. BH `1.141,4986 − 0 = 1.141,4986`. `x_motor_dos_casos.txt:13,23` |

**Consultas que fecham as perguntas.** Para localizar pausa, recorte, cauda, terceiro par e base zero, obter em leitura as `Batida` apuráveis, com PK, instante e tipo gravado, e a resposta do juiz por identidade, com dia, vínculo, papéis, pausa e C9. Da mesma apuração, obter `particao_do_par`, com os instantes dos trechos, e as decisões vigentes de HE. Para confirmar a devolução ao limite, obter o DNA da célula e os quatro marcos de `EscalaColaborador.marcos_do_dia`, `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` e `minutos_intrajornada_indenizada` por par. Qual régua foi efetivamente aplicada? A consulta é `get_motor_cct` com a data da fatia, informando regime, convenção vigente, prorrogação e fator. Quais foram o pago e o saldo mensal? A leitura é de `DiaPago` por dia e versão, da linha de ajuste e do `FechamentoMensal` da competência. Essas respostas de produção ficam [nao verificado]. `app/ponto/turnos.py:3188` · `app/ponto/motor_calculo_v2.py:1032,1557–1578,1658–1661,2109–2168,2233–2238` · `app/ponto/models.py:284,401,1289` · `app/escala/models.py:1109–1136` · `app/escala/utils.py:2370–2410` · `app/core/regua_cct.py:297–343,428–475` · `app/ponto/services/dia_pago.py:399–409`

### 4b. Oito transpostos, em competência elegível

Usar a comp. 11 para os casos de 08/09 e a 12 para os de 10, conforme a distribuição de fixtures do rascunho. Reusar em cada linha os horários, a ordem, as viradas, o cadastro e a situação de feriado/dobra do § 4a. A fixture confirma `Motor12x36ComEscala`, ciclo `12x36`, versão HE `6` e competência pela janela da empresa. Para col820, alimentar também o segundo cadastro para que os dois juízos possam confirmar ou afastar uma troca. Os dias civis de destino e o resultado dessa montagem ficam [nao verificado]. `x_aval_b_2005.txt:1` · `x_motor_dos_casos.txt:2–23` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/janelas.py:72–75` · `app/ponto/motor_calculo_v2.py:848,2799–2815`

A tabela fixa o **contrafactual de HE pura da sonda**, com as bases originais. Pela HE-12X36-1212-1530, o limite é consumido uma vez por jornada e a faixa de 120 min é consumida uma vez; a L-085 governa o dia da jornada e a L-132 governa a troca. As bases seguem a mesma ordem do § 4a, e toda HE da sonda cai no segundo par. O **BH condicional** usa a mesma hipótese do § 4a. O **N condicional** repete o cruzamento das janelas com a geometria exibida; os minutos legais saem do fator da régua. A segunda lei exige reapurar o pareamento e a partição: o teto do dia é sinal C9, o teto de 26 h ainda separa e o C9 pendente mantém o trabalhado creditado com HE automática zero, inclusive em dia de dobra. `x_leis.txt:8,12` · `app/docs/LEIS.md:82,85–86,119,155` · `app/docs/PROMPTS.md:2852,3667` · `app/ponto/turnos.py:105–120,1462–1468,1613–1622` · `app/ponto/motor_calculo_v2.py:1663–1701,3175–3181,3315–3345`

| Comp. alvo · caso do § 4a | Conta por jornada, em min | N e BH se a geometria e o crédito da sonda se conservarem | Pergunta para o gabarito combinado |
|---|---|---|---|
| **11 · col278** | `132,694333 + 300,850067 − 420 = 13,544400` → **13,5444/0**, exibidos **13,5/0**. A diferença de **0,1** vem de arredondar as parcelas primeiro: `132,7 + 300,9 − 420 = 13,6`. | N **72,2692**; legal **82,5934** com redução. BH `433,5444 − 13,5444 = 420`. | O juiz conserva os dois pares e atribui os dois ao mesmo grupo? O fator legal vem da régua efetiva. [nao verificado]. `x_motor_dos_casos.txt:2,15` · `x_casos_medidos.txt:2` |
| **11 · col442** | `130,318050 + 659,268317 − 720 = 69,586367` → **69,5864/0**. | N bruto **420 / 445,4792**; BH `789,5864 − 69,5864 = 720`. | Quais 60 min deixam a segunda base e quais deles atingem o noturno, se o juiz conservar os pares com apenas `0,3932` min entre eles? Consultar a partição e a régua. [nao verificado]. `x_motor_dos_casos.txt:3,16` |
| **11 · col570** | `712,392538 + 718,145812 − 720 = 710,538351` → **120/590,5384**. | N bruto **420 / 538,1458**; BH `1.430,5384 − 710,5384 = 720`. | O vão de `0,2907` min conserva dois pares ou há envelope único? Pelos marcos informados, um envelope único de `1.435,0002` min supera o teto diário `720 + 240 = 960`. Confirmar C9, papéis, decisão de HE e partição no juiz. [nao verificado]. `x_motor_dos_casos.txt:6,17` · `app/ponto/turnos.py:105–120,1613–1622` |
| **11 · col820** | `151,441238 + 660 + 0 − 660 = 151,441238` → **120/31,4412**. | N bruto **420 / 543,3010**; BH `811,4412 − 151,4412 = 660`. | Qual dos dois vínculos governa cada par, inclusive o terceiro de base zero, e qual é a saída julgada para medir o vão? Confirmar a troca pelos dois juízos e a partição dos três pares. [nao verificado]. `x_motor_dos_casos.txt:7,20–21` · `app/ponto/motor_calculo_v2.py:2785–2815` |
| **11 · col876** | `668,351383 + 240 − (660 + 27,953367) = 220,398017` → **120/100,3980**. O ajuste exato fecha **27,953367**, exibidos **28,0**. A conta que reproduz a sonda é `60 − (700,398017 − 668,351383) = 27,953367`: o cadastro externo `19–07` dá 720 brutos frente a 660 previstos, e as pontas do primeiro par mostram 32,046633 a mais que a base. A atribuição desses 32,046633 a pausa julgada deve ser confirmada na partição e os 60 no leitor do desconto do previsto. [nao verificado]. | N bruto **235,7693 / 355,7693**; BH `908,3514 − 220,3980 = 687,9534`. | Com vão de `184,2307` min, acima do separador de 3 h da classe, o juiz reconhece pausa pela ata, dois pares da mesma jornada financeira ou duas jornadas? Consultar a ata, o dia e o grupo de HE publicados. [nao verificado]. `x_motor_dos_casos.txt:9,22` · `x_leis.txt:8` · `app/ponto/motor_calculo_v2.py:2198–2218,2785–2815` |
| **12 · col599** | A segunda duração pelas marcas é `337,722856`. `335,726397 + 337,722856 − 660 = 13,449253` → **13,4493/0**, exibidos **13,4/0**. | N **102,2793**; legal **116,8906** com redução. BH `673,4493 − 13,4493 = 660`. | A partição confirma as duas bases e a mesma jornada? O fator vem da régua efetiva, e o número integral da base raspada vem da coluna de base da apuração. [nao verificado]. `x_motor_dos_casos.txt:11,18` · `x_casos_medidos.txt:7` |
| **12 · col788** | `57,425783 + 1.018,010550 − (420 + 60) = 595,436333` → **120/475,4363**. O limite de 480 é o mesmo deduzido da coluna antiga. `14–22` dá 480 brutos contra 420 previstos, e a base do par longo coincide com sua duração bruta. Sob L-032 isso é compatível com devolver 60 de intra indenizada, limitado pelos 60 que saíram do previsto. A pausa cadastrada e a indenização desse par se confirmam no DNA e nas rubricas. [nao verificado]. | Sem mudar o pareamento, N **115,7292** e BH `1.075,4363 − 595,4363 = 480` no contrafactual puro. Se o par longo for C9 pendente e os dois trabalhados exibidos forem creditados integralmente, a variante dá **0/0** de HE automática e BH **1.075,4363**. | O par longo de `1.018,0106` min supera o teto de relógio `480 + 240 = 720` e cabe em 26 h. O juiz confirma o C9 com os marcos do dia, e qual é a decisão e a geometria do terceiro fechado? Consultar juiz, partição e Gestão de HE. [nao verificado]. `x_motor_dos_casos.txt:12,19` · `x_casos_medidos.txt:8` · `app/ponto/turnos.py:105–120,1613–1622` · `app/ponto/motor_calculo_v2.py:1663–1701,2198–2218` |
| **12 · col992** | `485,155967 + 656,342617 − (660 + 60) = 421,498583` → **120/301,4986**. O limite inferido é **720**, coerente com os marcos `19–07`. Os **60 min devolvidos ao limite** se distinguem dos **60,970433 min** de diferença entre o relógio e a base do segundo par. A sonda só fecha a primeira conta; a partição, a intra indenizada e o desconto do previsto confirmam a origem de cada parcela. [nao verificado]. | N bruto **420 / 536,4977**; BH `1.141,4986 − 421,4986 = 720`. | O juiz conserva os dois pares ou fecha um envelope de `1.203,7110` min, acima do teto de `960`? Confirmar C9 e localizar pausa, recorte ou cauda antes de publicar N e BH. [nao verificado]. `x_motor_dos_casos.txt:13,23` · `x_casos_medidos.txt:9` · `app/ponto/turnos.py:105–120,1613–1622` · `app/ponto/motor_calculo_v2.py:2198–2218` |

Para cada transposição, a resposta final sai das consultas do § 4a pela porta do fechamento em leitura. Conferir o grupo e as faixas por identidade, o noturno de relógio e legal sobre os trechos creditados, a parcela noturna de cada faixa de HE e a contribuição ao banco por par. A parcela noturna da HE depende do fim da base e da localização da ponta autorizada; o saldo mensal sai da apuração da janela inteira e da linha de ajuste. Esses números combinados ficam [nao verificado]. `app/ponto/services/fechamento.py:947–980,1402–1415` · `app/ponto/motor_calculo_v2.py:1149–1203,3175–3181,3331–3345` · `app/ponto/services/dia_pago.py:399–409`

# Os 19 itens um a um

A numeração é a da triagem. O destino aplica o recorte do aval B. Os retornos à main são exigências de paridade dos §§ 4d e 5; a execução comparativa fica [nao verificado]. `x_triagem.md:5–29` · `x_aval.txt:2–4` · `x_aval_b_2005.txt:1`

| Nº | Laudo de origem | Achado | Destino | Motivo e prova |
|---:|---|---|---|---|
| 1 | A1 | Envelope e fragmento do Partido podem creditar o mesmo trecho e a mesma ponta. | **cai pela redução** | Sai a segunda seleção da PAR nesse motor. Comparar o lote de quatro marcas e o controle de blocos legítimos com a main. A cura da c43c foi sondada na raia. `x_triagem.md:11` · `x_entrega_c43c.md:9` · `x_aval.txt:2–3` |
| 2 | A2 | O fecho posicional pode levantar `StopIteration` quando a última marca já está no próprio turno. | **cai pela redução** | Volta à main a passagem compartilhada que produz o erro na figura Partido. Preservar a L-115 e provar o fecho no caminho elegível; alcance do mesmo defeito em 12x36 atual [nao verificado]. `x_triagem.md:12` · `x_entrega_c43c.md:10` · `app/docs/LEIS.md:158` |
| 3 | A3 | O Intermitente ganha a saída bruta pelo C9 e amplia o crédito. | **cai pela redução** | Restaurar juiz e corte da main. O controle com par aceito é T720/R30; no vetor 975 > 960, provar primeiro o estado do par pela porta inteira. `x_triagem.md:13` · `x_entrega_c43c.md:11` |
| 4 | A4 | O ramo antigo do 12x36 passa a usar a cauda autorizada como piso de HE. | **cai pela redução** | O RED de outubro cobra HE **0/0** em par, mensal e DiaPago para T240, previsto 480 e autorização de 30. `x_triagem.md:14` · `x_entrega_c43c.md:12` · `x_aval.txt:2–3` |
| 5 | A5 | Comercial e Partido diário atribuem ao último par HE que ultrapassa o trabalhado daquele par e desequilibram a contribuição ao banco. | **cai pela redução** | Retirar a publicação nova fora do 12x36 elegível. No vetor T540/T30, conferir a main por par e nos totais; HE60/30 e BH480/0 são o gabarito da cura proposta, cuja paridade com a main fica [nao verificado]. `x_triagem.md:15` · `x_entrega_c43c.md:13` |
| 6 | A7 | A foto de HE nasce depois do primeiro juiz e pode mudar entre fatias da mesma apuração. | **cura no 12x36 atual** | Uma foto antes do primeiro juiz elegível, reutilizada pelas fatias elegíveis. O RED grava o `sim` após o início e cobra T240/HE0/G30 na primeira passagem e T270/HE30/G0 na seguinte. O Comercial serve de controle da main. `x_triagem.md:16` · `x_entrega_c43c.md:14` |
| 7 | A8 | A segunda passada de DSR do Comercial dá veredito para semana com decisão de HE desconhecida. | **cai pela redução** | Restaurar o DSR Comercial da main. Comparar uma semana com falha e uma sadia, incluindo o resultado do motor e o mensal. `x_triagem.md:17` · `x_entrega_c43c.md:15` |
| 8 | A9 | O fechamento descarta o aviso do segundo motor do O85 e pode somar um parcial silencioso. | **cai pela redução** | O produtor do RED é o motor órfão com `tipo_escala=None`, fora da porta elegível. Restaurar a passada legada e provar que ela não absorve marcas sem veredito do caminho elegível. A c43c comprovou a agregação em sonda; a preservação pelo escritor ficou [nao verificado]. `x_triagem.md:18` · `x_entrega_c43c.md:16` · `app/ponto/services/fechamento.py:1050–1077` |
| 9 | A10 | A busca de empresa pode abortar antes da fronteira protegida da leitura de HE. | **lista ao DP** | Pela porta existente, preservar linha e lavra e encaminhar a falha da consulta elegível com motivo, marcas e escala. Cobrir o vínculo sem cache pelo espelho e pelo fechamento; no Comercial, conferir a resposta da main. `x_triagem.md:19` · `x_entrega_c43c.md:17` · `x_leis.txt:1` |
| 10 | A11/B1/B2 | A PAR alcança caminhos que podem regravar mensal, DiaPago, ata ou retrato de competência entregue. | **cura no 12x36 atual** | Excluir o acervo exportado ou pago da escrita da candidata desde a entrada. Provar os quatro gravados, inclusive a exportada fora da guarda, os avisos com e sem data e as portas próprias de ata/retrato. A c43c retirou a chave nova da ata; a paridade das outras escritas fica [nao verificado]. `x_triagem.md:20` · `x_entrega_c43c.md:38` · `x_aval.txt:3` |
| 11 | B3/C3 | A testemunha do TXT pode perder dia, base e estado e carimbar lista limpa sem evidência. | **cura no 12x36 atual** | Manter o transporte e o veto do § 6. Cobrir zero publicado, ausência em `cadastro_zero`, aviso sem dia com outro colaborador apto e a lista não vazia isolada nas três entradas. A cobertura matemática semanal e Comercial fica na fatia do TXT. `x_triagem.md:21` · `app/folha/porta_export.py:797,889,1495–1507` · `x_fila_da_obra.txt:3` |
| 12 | B4 | A testemunha compara HE com ponta autorizada a um teto cuja base exclui

[truncado em 20000 de 31838 caracteres]

## 13/12 20:23 · sessao 027ea198e4ab · - · - · origem=Ronald (tmux)

A versão 6 recorta a HE por competência em `app/ponto/services/cartorio.py:286`, mas o agrupador admite `Motor12x36` e `Motor12x36ComEscala` em `app/ponto/motor_calculo_v2.py:2766`. A comparação com a versão vem após pareamento, janela e partição. Esses caminhos já podem alterar outros motores e períodos anteriores. `app/ponto/motor_calculo_v2.py:2703` · `app/ponto/motor_calculo_v2.py:2894` · `app/ponto/motor_calculo_v2.py:3334`

Os 54 primeiros hunks e os chamadores foram enviados ao agente principal. A contagem reconciliada é de 95 hunks no anexo. `x_diff_raia_motor.txt:1`

A união das janelas noturnas, a nova classificação de caudas, a troca de identidade da ata, a retenção C9 e o caminho de falha de previsto ou decisão têm efeito antes da comparação de versão. Para o recorte dos avais, os auxiliares exclusivos desses deltas saem e os corpos compartilhados voltam à main. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:117` · `app/ponto/motor_calculo_v2.py:687` · `app/ponto/motor_calculo_v2.py:1494` · `app/ponto/motor_calculo_v2.py:1663` · `app/ponto/motor_calculo_v2.py:1991`

O único consumidor externo localizado de `grupo_he` é a medição da folha. A raia preenche o campo até no caminho legado por par, inclusive abaixo do horizonte, e isso pode incluir o dia entre os sem medição. `app/ponto/motor_calculo_v2.py:3342` · `app/folha/porta_export.py:420` · `app/folha/porta_export.py:675`

_3159 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
