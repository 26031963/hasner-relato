# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 04:19** · publicado em **14/12/2026 04:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 04:19 · sessao 2706bfa7a0dc · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75

- **Virada.** O limite de 26 h cortava a saída das 04h. A carga e a seleção da fatia agora usam a mesma função, com margem para três pares fechados e os dois vãos de herança. Na sonda sem banco, novembro/dezembro passaram de **1.440/0 para 1.680/0**, com **240 min noturnos** no segundo par. O controle de 6 h exatas deu **1.440/240** na base e na cura. Com três pares, a cura deu **3.180/0**. O teste compara os dois POSTs com a apuração inteira e exige uma ocorrência de cada par. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:487` · `app/ponto/services/fechamento.py:971` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`
- **Troca.** A base reutilizava o juízo anterior na célula regenerada. Com a célula editada e a geradora encerrada, perdia a confirmação da troca. A cura lê a vigência pelo juiz existente, preserva a edição e entrega à admissão o dia e o vínculo de cada par da borda. Na sonda, a célula editada no feriado passou de **780/240 para 540/240**. O controle regenerado em dia comum já dava **540/240**. O teste usa a tela de troca, os POSTs de recálculo e a comparação com o período inteiro. `app/ponto/services/fechamento.py:173` · `app/ponto/services/fechamento.py:333` · `app/ponto/services/fechamento.py:457` · `app/ponto/motor_calculo_v2.py:2966` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:100`
- **HE no feriado.** Com `sim` da Gestão, janela vigente e feriado sem dobra, a HE passa pelo escritor da jornada. Na sonda, **T 1.020, HE 0/0 e pendência 0** passaram a **T 1.020, HE 120/180 e pendência 0**. Sem decisão, o controle deu **300 min de pendência e HE 0/0**. Com dobra, a base e a cura deram **HE 0/960**. `app/ponto/motor_calculo_v2.py:3177` · `app/ponto/motor_calculo_v2.py:3482` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:173` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:184`

**Linhas alteradas no motor**

| Linhas na cópia | Tabela 2 de `x_4` |
|---|---|
| `app/ponto/motor_calculo_v2.py:2872–2873`, `2907–2910`, `2966–2967` e `2970` | **52**, consumo do dia e do vínculo e admissão pela fatia dona |
| `app/ponto/motor_calculo_v2.py:3177–3182` | **56**, HE por jornada antes do DSR |
| `app/ponto/motor_calculo_v2.py:3482–3488` | **51 e 56**, saída do cálculo por par quando a jornada escreve a HE autorizada |

Os quatro arquivos passaram na checagem de sintaxe e no `git diff --check`. Os seis mutantes abaixo falharam na sonda em memória com entradas sintéticas, nos pontos indicados. A execução dos testes Django, o RED-CERTO formal, diferenças numéricas em testes existentes, a paridade de 08–10 e dos demais motores e os efeitos em produção ficam **[nao verificado]**. As expectativas existentes de herança, troca e dobra seguem nos testes das voltas anteriores. O veto de entrega ou pagamento segue na entrada do fechamento. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:108` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:463` · `app/ponto/services/fechamento.py:955`

**Mutantes**

Carga em 26 h e recorte da fatia em 26 h. Cada mutante perdeu os **240 min** de novembro. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`

```diff
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -21,7 +21,7 @@
         # O envelope do juiz continua sendo o teto de cada fecho individual.
         contexto = datetime.timedelta(seconds=3 * ENVELOPE_FECHO_SEGUNDOS, hours=12)
         inicio = datetime.datetime.combine(ini, datetime.time.min) - contexto
-        saida = datetime.datetime.combine(fim, datetime.time.max) + contexto
+        saida = datetime.datetime.combine(fim, datetime.time.max) + datetime.timedelta(hours=26)
     else:
         saida = datetime.datetime.combine(fim + MARGEM_BATIDAS_APURACAO, datetime.time(23, 59, 59))
     return timezone.make_aware(inicio), timezone.make_aware(saida)
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -486,6 +486,8 @@
             if elegivel:
                 inicio_fatia_he, fim_fatia_he = limites_das_batidas_da_apuracao(
                     fatia_ini, fatia_fim, he_por_jornada=True)
+                fim_fatia_he = datetime.datetime.combine(fatia_fim, datetime.time.max, fim_fatia_he.tzinfo)
+                fim_fatia_he += datetime.timedelta(hours=26)
                 batidas_fatia = [b for b, dia in batidas_com_dia
                                  if inicio_fatia_he <= b.timestamp <= fim_fatia_he
                                  and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
```

O juízo anterior respondeu pelos dois vínculos no primeiro mutante. O segundo publicou o par de **240 min** nas duas fatias. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:100`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -454,8 +454,7 @@
                                 continue
                             turnos_anteriores = juiz_anterior._turnos_do_juiz(
                                 marcacoes, vespera, dia, anterior.tipo_escala, anterior, colab.id)
-                            turnos_seguintes = juiz_seguinte._turnos_do_juiz(
-                                marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
+                            turnos_seguintes = turnos_anteriores
                             juizos = (turnos_anteriores, turnos_seguintes)
                             if passagem_elegivel:
                                 turnos_das_bordas[dia] = (), _pares_julgados_na_troca(
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2904,7 +2904,7 @@
             identidade = identidade_fechada(veredito) if veredito is not None else None
             jornada = identidade if identidade is not None else _par
             _na_virada = False
-            dono_na_troca = pares_na_troca.get(_par)
+            dono_na_troca = pares_na_troca.get(_par) if not self.he_por_jornada else None
             if dono_na_troca is not None:
                 data_jornada, vinculo_dono = dono_na_troca
             elif _prev_fim is not None and _prev_dj is not None:
```

Pular o feriado deu **HE 0/0**. Contar a ponta duas vezes deu **HE 120/480**. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:173`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3175,11 +3175,7 @@
                             if p.minutos_extra_100_feriado:
                                 self._escrever_dobra_do_dia([p], janelas=janelas)
                 # O sim com janela vigente leva o feriado simples ao escritor da jornada.
-                if not self.eh_feriado(dia) or (
-                    not self._feriado_dobra_no_dia(dia)
-                    and pares[0].estado_decisao_he == 'autorizado'
-                    and self._empresa_da_janela_do_dia(dia) is not None
-                ):
+                if not self.eh_feriado(dia):
                     self._apurar_he_por_jornada(dia, pares, janelas=janelas)
             for p in resultado.periodos + resultado.periodos_ft:
                 if p.particao_do_par is not None:
@@ -2187,7 +2187,7 @@
             saldo = max(0, saldo - base)
             if p.he_retida_c9:
                 continue
-            extra += _medir_trechos(p.particao_do_par['autorizadas'])
+            extra += 2 * _medir_trechos(p.particao_do_par['autorizadas'])
             p.minutos_extra = extra
             p.minutos_extra_50 = min(extra, saldo_50)
             saldo_50 -= p.minutos_extra_50
```

## 14/12 04:15 · sessao 30b25e8fee19 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executa suíte, REDs e mutantes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102

1. **POST de Gerar TXT.** A apuração omitia quem ficava sem resposta, e a comparação via só quem sobrava. O POST agora consulta o classificador pelos omitidos e, se alguém puder entrar, recusa o lote antes da aprovação, com a quantidade de pessoas e a orientação para conferir com o DP e recalcular. O RED exige zero emissão com a foto de HE indisponível e confere `0150=50` por matrícula após a recuperação. O controle com a pessoa sem código emite só a matrícula `43`. `app/ponto/services/fechamento.py:1047` · `app/folha/views.py:195` · `app/folha/porta_export.py:1528` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102`

2. **Conferência do gravado.** O regerador lia o mensal de 8 h de HE100 enquanto a relavra estava pendente. POST e `--aplicar` agora usam a mesma comparação de rubricas por matrícula, com a trava de Empresa antes da de Colaborador. O RED exige zero registro e zero `NOVO` antes da relavra e emissão com `0025` e sem `0200` depois. O controle confere `0150=50` nas matrículas `42` e `43` quando gravado e apuração concordam. `app/folha/porta_export.py:1553` · `app/folha/views.py:193` · `app/folha/views.py:253` · `app/folha/management/commands/regerar_txt_dominio.py:101` · `app/folha/management/commands/regerar_txt_dominio.py:162` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:143`

3. **Consulta indisponível no comando.** `--aplicar` agora recolhe os avisos da apuração em leitura e recusa o lote se um mensal que entraria no TXT ficou sem resposta. O RED injeta previsto indisponível em uma das duas matrículas e exige zero registro e zero `NOVO`. `app/folha/management/commands/regerar_txt_dominio.py:112` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:126`

4. **Retry.** A recuperação do `NOVO` do regerador dependia do conteúdo idêntico ou da guarda de entrega. Agora ocorre sob a trava de Empresa, antes de guardar o `ANTERIOR` ou substituir o vigente. Os REDs exigem os arquivos de `50` e `100` com os hashes de seus registros e exigem que uma falha na recuperação preserve o registro vigente. O teste existente do retry idêntico serve de controle. `app/folha/management/commands/regerar_txt_dominio.py:43` · `app/folha/management/commands/regerar_txt_dominio.py:58` · `app/folha/management/commands/regerar_txt_dominio.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327`

5. **Aviso ao DP.** O motivo completo consumia o teto do texto comum. A abertura ficou curta e a paginação recebe motivo, datas, escala e batidas. O RED exige uma discussão com 31 datas, uma escala e duas batidas, preserva as 8 h de HE100, confere o próximo mensal e repete o aviso sem criar páginas. O controle reutiliza uma Pauta aberta no formato antigo com o mesmo conteúdo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:235` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:283`

6. **Escopo legado.** O comando aplica a conferência de HE por jornada ao conjunto de vínculos elegíveis. A seleção por versão e a montagem legada sustentam o comportamento de 08–10 e das empresas sem 12x36 elegível. A execução dessa matriz fica [nao verificado]. `app/ponto/services/fechamento.py:2023` · `app/folha/management/commands/regerar_txt_dominio.py:105` · `app/folha/management/commands/regerar_txt_dominio.py:139` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367`

**Testes existentes.** As expectativas foram preservadas. O POST continua testando a divergência antes da relavra, o retry idêntico continua exigindo o mesmo registro e arquivo, e o aviso curto continua cabendo em uma página. A decisão de implementação para o POST sem mensal foi consultar o classificador com o objeto em memória já existente, com as horas trabalhadas ausentes. O comando conserva o universo do gravado. `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:126` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327` · `app/folha/porta_export.py:1539` · `app/folha/management/commands/regerar_txt_dominio.py:118`

**Verificação.** Sintaxe conferida nos cinco arquivos. Passaram os dois testes existentes da porta sem banco e a checagem em memória da paginação e da deduplicação. Django com banco, falha na base, execução dos mutantes e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:78`

### Mutantes para o Code

**Cruzar os avisos com quem sobrou na apuração.** Deve derrubar os REDs do POST e do comando. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:126`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -196,6 +196,8 @@
         _fechs_lido = list(_recalc(mes, ano, empresa_id=empresa.pk,
                                    somente_leitura=True, retornar_objeto=True,
                                    avisos_consulta=avisos_consulta).values())
+        sobreviventes = {f.colaborador_id for f in _fechs_lido}
+        avisos_consulta = {pk: aviso for pk, aviso in avisos_consulta.items() if pk in sobreviventes}
         if avisos_consulta:
             from folha.porta_export import recusa_por_consultas_do_txt
 
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -115,6 +115,7 @@
                         MES, ANO, empresa_id=eid, colaborador_ids=elegiveis, somente_leitura=True,
                         retornar_objeto=True, avisos_consulta=avisos_consulta,
                     )
+                    avisos_consulta = {pk: aviso for pk, aviso in avisos_consulta.items() if pk in apurados}
                     recusa = recusa_por_consultas_do_txt(
                         e, MES, ANO, avisos_consulta, incluir_sem_mensal=False,
                     ) if avisos_consulta else ''
```

**Pular a conferência no comando.** Deve derrubar o RED das 8 h de HE100 com relavra pendente. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:152`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -159,7 +159,7 @@
                     ).select_related('colaborador'))
                     linhas_apuradas, _ = montar_linhas_export(e, MES, ANO, itens=itens,
                                                             fechamentos=list(apurados.values()))
-                    recusa = conferir_gravado_com_apuracao(gravados, linhas, linhas_apuradas)
+                    recusa = ''
                     if recusa:
                         self.stdout.write('emp%s: %s' % (eid, recusa))
                         continue
```

**Recuperar o `NOVO` só com conteúdo idêntico.** Deve derrubar os dois REDs do retry de outubro. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:223`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -103,7 +103,6 @@
                 velho = competencia_entregue(eid, MES, ANO, registro=True)
                 elegiveis = set()
                 if o['aplicar']:
-                    self.recuperar_novo(velho)
                     elegiveis = set(colaboradores_com_fatia_he_por_jornada(e, MES, ANO))
                 if elegiveis and competencia_entregue_ou_paga(eid, MES, ANO):
                     self.stdout.write('emp%s: A competência já foi entregue ou paga.' % eid)
@@ -180,6 +179,8 @@
                     raise CommandError('emp%s: o comando e o juiz escolheram TXT vigente diferente (%s x %s)'
                                        % (eid, velho.pk if velho else None, _d['export_id']))
                 if _d['tem_export'] and not _d['divergente']:
+                    if o['aplicar']:
+                        self.recuperar_novo(velho)
                     self.stdout.write('emp%s: o TXT novo e IDENTICO ao anterior -- nada a substituir' % eid)
                     continue
                 if not o['aplicar']:
```

**Voltar com o motivo completo no texto comum.** Deve derrubar o RED das 31 datas. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:235`

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -75,7 +75,7 @@
     itens.extend(f'Batida {b.pk} {b.tipo} {timezone.localtime(b.timestamp).isoformat()}'
                  for b in sorted(batidas, key=lambda b: (b.timestamp, b.pk)))
     fecho = 'Mensal e DiaPago preservados. Conferir no DP.'
-    texto = f'{chave}. {fecho}'
+    texto = f'{chave}. Motivo: {motivo}. {fecho}'
     datas = re.search(r'(previsto sem resposta) \((\d{4}-\d{2}-\d{2}(?:, \d{4}-\d{2}-\d{2})*)\)$', motivo)
     motivo_curto = motivo[:datas.end(1)] if datas else motivo
     detalhes = [f'Motivo: {motivo_curto}']
```

## 14/12 04:08 · sessao aa1d9faa2a9b · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs com aprovação, lavra e leitor | onde: app/folha/causas.py:149

Alterei [folha/causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-035402/app/folha/causas.py:28) e [folha/tests/test_causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-035402/app/folha/tests/test_causas.py:545). A janela com parcial elegível tem uma tabela de primeira condição satisfeita e uma evidência única com todas as contagens, inclusive os zeros. Saíram desse ramo as frases de ausência de batida, falta, zero realizado, trabalho em folga e os complementos de régua, casadas, dispensas e pendências. A ata de 240 minutos continua sendo conferida no teste noturno. `app/folha/causas.py:115–178` · `app/folha/tests/test_causas.py:731–751`

**Validação local.** Passaram 47 testes num harness em memória com dependências externas isoladas. Fiz 54.300 comparações de JSON com um oráculo transcrito da main fornecida. Os seis mutantes abaixo alteraram a saída esperada em cenários alimentados pelo leitor no harness. A execução dos testes de integração com Django/PostgreSQL e a recuperação dos 23 dias em produção ficam [nao verificado]. `app/folha/causas.py:28–112` · `app/folha/tests/test_causas.py:49–430` · `app/folha/tests/test_causas.py:545–711`

**Limites do leitor.** Um dia `sem_celula` entra em A e chega sem previsão e sem órfã. Uma célula sem ata entra em A e também em AP quando o leitor a projeta como `trabalho`. Para FP, contei apenas as parciais furadas com carimbo de período. Uma ata parcial que omite esse carimbo pode contribuir para P e F. C e CA exigem `sem_periodo` lavrado. `app/escala/services/leitor_celula.py:519–559` · `app/escala/services/leitor_celula.py:564–567` · `app/folha/causas.py:118–131`

### Tabela e REDs

Os testes abaixo conferem causa, `dias_previstos`, `dias_furo` e evidência inteira. `app/folha/tests/test_causas.py:33–42` · `app/folha/tests/test_causas.py:545–711`

| Linha | Condição e resultado | RED pela grade |
|---|---|---|
| Legado | Grade ausente, isenção ou nenhuma parcial elegível. `app/folha/causas.py:32–54` | Parcial aprovada em folga gerada pelo template, com cinco dias comuns furados. Exige `adesao_zero`, 5 previstos, 5 furos e o JSON legado. `app/folha/tests/test_causas.py:545–566` |
| (i) | P vazio ou sem duração e marcos com AP zero. `sem_previsao_escala` com órfã, `sem_escala` sem órfã. `app/folha/causas.py:142–150` | Célula antiga sem DNA preservada após o encerramento da escala. A ausência aprovada é lavrada sem marcos. Com a guarda removida, a régua toma a precedência. `app/folha/tests/test_causas.py:568–591` |
| (ii) | Classe reconhecida em `DA_REGUA`. `app/folha/causas.py:151` | Parcial com fase lavrada. Sem a linha da régua, sai `escala_fase_nao_declarada`. `app/folha/tests/test_causas.py:593–607` |
| (iii) | Todos os previstos furados e sem sinais, O zero e ausência de fase parcial. `app/folha/causas.py:133–154` | A parcial furada sozinha dá `adesao_zero`, 1 previsto e 1 furo. Sem essa linha, sai `falta_real`. `app/folha/tests/test_causas.py:669–682` |
| (iv) | Fase lavrada em previsto e furo ou fase na parcial. `app/folha/causas.py:145–156` | Escala 12×36 gerada sem âncora. Sem a linha de fase, sai `falta_real`. `app/folha/tests/test_causas.py:593–607` |
| (v) | F zero com CA ou AP positivo. `app/folha/causas.py:157–158` | Dispensada, CADASTRO apagado, trabalho sem ata e duas órfãs na mesma folga dão `3/0`, `indeterminado`, `AP=1`, `O=1`, `C=1`, `CA=1`. A janela ampliada soma o dia sem célula em A. `app/folha/tests/test_causas.py:609–650` |
| (vi) | F zero e O entre 1 e 2. `app/folha/causas.py:159–160` | Parcial dispensada, órfã em folga e falta aprovada dão `orfa_isolada`, 1 previsto e 0 furos. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:652–667` |
| (vii) | F e O zero com realizado positivo em P. `app/folha/causas.py:161–164` | Parcial dispensada e dia comum batido e lavrado dão `sem_furo`. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:697–711` |
| (viii) | Furo em dia sem sinais e ausência de órfã em folga. `app/folha/causas.py:165–166` | Parcial furada com outra dispensada dá `falta_real`, assim como furo só do dia comum com a parcial dispensada. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:669–682` · `app/folha/tests/test_causas.py:697–704` |
| (ix) | Demais casos, inclusive furo com órfã em folga. `app/folha/causas.py:167–168` | Furo só da parcial com órfã em folga dá `indeterminado`, 1 previsto e 1 furo. O mutante devolve `dias_trocados`. `app/folha/tests/test_causas.py:684–695` |

### Testes antigos ajustados [nao verificado]

Cada referência aponta para um teste. As linhas indicam a causa que justifica a nova expectativa de evidência. `app/folha/causas.py:149–178`

| Linha | Testes antigos | [nao verificado]
|---|---|
| (i), (v) | Sem marcos nem duração, com e sem apuração. `app/folha/tests/test_causas.py:219` |
| (ii), (iv) | Régua e fase na parcial. `app/folha/tests/test_causas.py:155` |
| (iii) | Marcador de isenção sem casada. `app/folha/tests/test_causas.py:151` |
| (iv) | Trabalho indeterminado com fase. `app/folha/tests/test_causas.py:190`, `:876` |
| (v) | Trabalho sem ata, precedência sobre órfã e CADASTRO apagado. `app/folha/tests/test_causas.py:199`, `:204`, `:255`, `:908` |
| (vi) | Órfã na parcial e órfã em folga com parcial dispensada. `app/folha/tests/test_causas.py:162`, `:194` |
| (ii), (iv), (vii) | Fase lavrada com realizado e sem furo. `app/folha/tests/test_causas.py:412` |
| (viii), (ix) | Furo com CADASTRO, apuração ausente, órfã, sinais coexistentes ou realizado noturno. `app/folha/tests/test_causas.py:134`, `:146`, `:233`, `:334`, `:355`, `:360`, `:713`, `:796` |
| (ix) | Casada com furo, dispensa e pendência, lâmpada antiga, furo em dia comum com sinais e órfã em folga. `app/folha/tests/test_causas.py:130`, `:244`, `:290`, `:306`, `:397`, `:820`, `:848`, `:882` |
| (ii), (iii), (ix) | Pendência com furo e sua precedência sob a régua ou no teto. `app/folha/tests/test_causas.py:320`, `:753` |
| (ii), (ix) | Casada e furo coexistentes sob a régua. `app/folha/tests/test_causas.py:865` |

A exceção de montagem pedida no brief foi o selo de folga. Ele passou a usar o gerador de células do template e preservou a expectativa do JSON legado. Para produzir a dispensa de todos os marcos nas janelas mistas, usei um turno de três horas e uma declaração de 180 minutos. `app/folha/tests/test_causas.py:480–485` · `app/folha/tests/test_causas.py:534–566` · `app/folha/tests/test_causas.py:609–616`

### Mutantes independentes

**Retirar o juiz da seleção.** No cenário em memória, a folga entrou em P e a saída passou de `5/5 adesao_zero` para `6/5 falta_real`. `app/folha/causas.py:47` · `app/folha/tests/test_causas.py:545`

```diff
@@ -44,7 +44,7 @@
         # O leitor entrega uma linha por data. Grades sem data usam a posicao da linha.
         dias = {d.get('data') or i: d for i, d in enumerate(uteis)}
         parciais = {data for data, d in dias.items()
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)}
+                    if ausencia_parcial_cobra_o_resto(d)}
         if parciais:
             return _classificar_com_parcial(dias, parciais, regua)

```

**Omitir O quando CA for positivo.** A evidência perdeu `Com batida sem marco: 1.` no cruzamento com CADASTRO. `app/folha/causas.py:174` · `app/folha/tests/test_causas.py:639`

```diff
@@ -171,7 +171,7 @@
         f'Previstos: {len(previstos)}. Com furo de batida: {len(furos)} '
         f'(parciais com periodo: {len(furos_parciais)}). '
         f'Sem apuracao: {len(sem_apuracao)} (previstos: {len(sem_apuracao_previstos)}). '
-        f'Com batida sem marco: {len(orfas)}. '
+        f'{"" if cadastro_apagado else f"Com batida sem marco: {len(orfas)}. "}'
         f'CADASTRO: {len(cadastro)} parcial(is) sem periodo, {len(cadastro_apagado)} com marco apagado.'
     )
     return {'dias_furo': len(furos), 'dias_previstos': len(previstos),
```

**Contar presença em A.** A janela ampliada caiu de A=2 para A=1. `app/folha/causas.py:173` · `app/folha/tests/test_causas.py:643`

```diff
@@ -170,7 +170,7 @@
     evidencia = (
         f'Previstos: {len(previstos)}. Com furo de batida: {len(furos)} '
         f'(parciais com periodo: {len(furos_parciais)}). '
-        f'Sem apuracao: {len(sem_apuracao)} (previstos: {len(sem_apuracao_previstos)}). '
+        f'Sem apuracao: {int(bool(sem_apuracao))} (previstos: {len(sem_apuracao_previstos)}). '
         f'Com batida sem marco: {len(orfas)}. '
         f'CADASTRO: {len(cadastro)} parcial(is) sem periodo, {len(cadastro_apagado)} com marco apagado.'
     )
```

**Colocar (vi) antes de (v).** A causa passou a `orfa_isolada` no cruzamento com apuração ausente e CADASTRO apagado. `app/folha/causas.py:157` · `app/folha/tests/test_causas.py:639`

```diff
@@ -154,10 +154,10 @@
         causa = 'adesao_zero'  # (iii)
     elif fases and (furos or fase_parcial):
         causa = 'escala_fase_nao_declarada'  # (iv)
+    elif not furos and 1 <= len(orfas) <= 2:
+        causa = 'orfa_isolada'  # (vi)
     elif not furos and (cadastro_apagado or sem_apuracao_previstos):
         causa = 'indeterminado'  # (v)
-    elif not furos and 1 <= len(orfas) <= 2:
-        causa = 'orfa_isolada'  # (vi)
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
```

**Devolver `dias_trocados`.** O caso de furo só da parcial com órfã na folga passou a publicar essa causa. `app/folha/causas.py:165` · `app/folha/tests/test_causas.py:684`

```diff
@@ -164,6 +164,8 @@
         causa = 'sem_furo'  # (vii)
     elif furos_sem_sinais and not orfa_em_folga:
         causa = 'falta_real'  # (viii)
+    elif furos_sem_sinais and orfa_em_folga:
+        causa = 'dias_trocados'
     else:
         causa = 'indeterminado'  # (ix)

```

**Incluir CADASTRO em F.** O cruzamento passou de 0 para 1 furo. `app/folha/causas.py:124` · `app/folha/tests/test_causas.py:639`

```diff
@@ -121,7 +121,7 @@
     cadastro = {data for data in parciais if dias[data].get('periodo_parcial') == 'sem_periodo'}
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: previstos com marco apagado fora do CADASTRO, e as parciais com periodo lavrado.
-    furos = {data for data in previstos - cadastro if _miss(dias[data])}
+    furos = {data for data in previstos if _miss(dias[data])}
     furos_parciais = {data for data in furos & parciais if dias[data].get('periodo_parcial')}
     # A e AP: dias do vinculo sem celula ou ata, e o recorte previsto.
     sem_apuracao = {data for data, d in dias.items()
```

## 14/12 04:04 · sessao 96b031dc9817 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar os REDs e os mutantes | onde: app/ponto/admin.py:19

- `JustificativaAdmin` passou a herdar `SoLeitura` antes de `ModelAdmin`. Lista, filtros e busca foram preservados. [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [nao verificado]
- Justificativa entrou na lista do selo e passou pelos mesmos predicados de registro, campos e permissões. A entrada identifica a obra c1 e o texto preserva a citação ao corte de 04/10. [app/core/tests/test_admin_so_leitura.py:1](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:1) [app/core/tests/test_admin_so_leitura.py:43](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:43) [nao verificado]
- O docstring do selo de aprovação agora registra que o admin é somente leitura. [app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12)

**Ação em massa.** `SoLeitura.has_delete_permission` retorna `False`, e `JustificativaAdmin` declara apenas lista, filtros e busca. O caminho esperado no Django é `ModelAdmin.get_actions` → `_filter_actions_by_permissions` → `has_delete_permission`, exigida pela ação `delete_selected`. O código-fonte do Django ficou [nao verificado] porque `django.contrib` está indisponível nesta cópia. O teste de exclusão também exige que a lista venha sem formulário de ações. [app/core/admin.py:65](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/admin.py:65) [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [app/core/tests/test_admin_so_leitura.py:224](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:224) [nao verificado]

**RED-CERTO**

- Selo estrutural [nao verificado]. A falha esperada na base é `status` entre os campos editáveis. A remoção e a inversão do mixin devem provocar a mesma falha. [app/core/tests/test_admin_so_leitura.py:83](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:83)
- Alteração [nao verificado]. A ficha deve abrir em leitura com `200`. O POST tenta gravar `aprovada`, que é a gravação esperada na base. [app/core/tests/test_admin_so_leitura.py:194](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:194)
- Criação e exclusão [nao verificado]. Os três POSTs autenticam uma pessoa superusuária e exigem `403` e igualdade de todas as linhas antes e depois, incluindo o status `pendente` da ficha. Ambos os mutantes devem derrubar os três casos. [app/core/tests/test_admin_so_leitura.py:167](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:167) [app/core/tests/test_admin_so_leitura.py:185](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:185) [app/core/tests/test_admin_so_leitura.py:209](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:209) [app/core/tests/test_admin_so_leitura.py:219](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:219)

Validei a sintaxe dos três arquivos em memória. A suíte, os REDs e os mutantes ficam para certificação pelo Code e pelo opus [nao verificado]. [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [app/core/tests/test_admin_so_leitura.py:167](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:167) [app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12) [nao verificado]

**Mutante 1 — remover `SoLeitura` de `JustificativaAdmin`.**

```diff
--- a/app/ponto/admin.py
+++ b/app/ponto/admin.py
@@ -16,7 +16,7 @@
 
 
 @admin.register(Justificativa)
-class JustificativaAdmin(SoLeitura, admin.ModelAdmin):
+class JustificativaAdmin(admin.ModelAdmin):
     list_display = ["colaborador", "tipo", "data_turno", "status", "criado_em"]
     list_filter = ["tipo", "status"]
     search_fields = ["colaborador__nome"]
```

**Mutante 2 — inverter a ordem da herança.**

```diff
--- a/app/ponto/admin.py
+++ b/app/ponto/admin.py
@@ -16,7 +16,7 @@
 
 
 @admin.register(Justificativa)
-class JustificativaAdmin(SoLeitura, admin.ModelAdmin):
+class JustificativaAdmin(admin.ModelAdmin, SoLeitura):
     list_display = ["colaborador", "tipo", "data_turno", "status", "criado_em"]
     list_filter = ["tipo", "status"]
     search_fields = ["colaborador__nome"]
```

## 14/12 04:03 · sessao da59b52024db · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 9 | fila 1 | proximo: redesenhar a admissão do par antes do recorte | onde: app/ponto/services/fechamento.py:451

Julguei os dez itens pelo 7b. A cópia permite verificar os ramos da candidata. A execução da main, os REDs em Django, as corridas e a incidência em produção ficam [nao verificado]. `CLAUDE.md:158–170` · `x_triagem_v6_12a.md:3` · `x_laco_v6_12b.md:3`

1. **BLOQUEIA se o juiz fechar os dois pares da sonda.** Mesmo vínculo, feriado em 20/11 e vão de 5 h dão **1.440 + 240 = 1.680 min em 11 e 0 em 12**. O POST corta a carga de novembro antes da saída das 04h. Dezembro vê o segundo par e o devolve ao dia que já ficou fora da sua janela. A geometria é cadastrável e a sonda é sintética. O ensaio teve **0 A1 em 390 controles de borda** em 11, com 12 incompleta. Na main, se o teto diário separar o primeiro par e dezembro fechar o segundo, são **0/240 nos fechados**. Se ambos fecharem, a herança legada também pode perder o segundo. Origem do erro numérico exato [nao verificado]. **Cura/RED:** fechar o dono antes do recorte, cobrar **1.680/0**, os **240 min noturnos** do segundo par e cada par uma vez. A 6 h exatas, **1.440/240**. Mutante restaura a carga de 26 h. Motor só para consumir o dono, tabela 2 **linha 52**. `app/docs/CORTES.md:666` · `app/ponto/urls.py:31` · `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:451,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca real produzir os dois fechados.** Pela L-132, **540/240 min** também com feriado em D. A tela encerra o vínculo antigo e conserva a célula editada. A geradora vencida deixa a borda sem dono, e a composição admite o segundo par nas duas fatias. Na célula regenerada, o código usa o juízo anterior duas vezes. O ensaio tem **6 trocas candidatas em 11**, sem distinguir célula editada, feriado ou os quatro papéis. Na main, com troca confirmada, **540/240**. Sem confirmação, a herança pode dar **780/0**. A origem dos **780/240** da sonda [nao verificado]. **Cura/RED:** alimentar os dois juízos com os vínculos válidos, conservar a edição e atribuir um dono por par. Tela de troca e POST devem gravar **9 h + 4 h = 13 h**, comum e feriado. Mutante reutiliza o primeiro juízo ou admite o segundo par duas vezes. Motor só para consumir o dono, tabela 2 **linha 52**. `app/docs/LEIS.md:155` · `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:339–350` · `app/escala/alimentacao.py:285–298` · `app/ponto/services/fechamento.py:395–435,498–511` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

3. **BLOQUEIA no 12x36 elegível, sem dobra, com janela vigente e `sim` da Gestão.** O efeito escrito é **“sim muda recorte em cauda”**. Comum e feriado sem dobra devem publicar a mesma partição neste vetor, **720 min de base e 300 de cauda autorizada**, com zero pendência. Pela L-097 e pelo adendo de HE, a extensão autorizada dá **120/180**. Uma leitura ampla de “o a6 fica como a main” conservaria também o **0/0** do ramo de feriado. Adoto a leitura que preserva a herança e a régua do feriado e aplica o `sim` à ponta. O contrato v6 integral [nao verificado]. A Gestão grava pela API e agenda a relavra. O vetor é sintético e `a3=0` exclui autorizados. Na main, com marcos `19–07`, **1.020 > 960** separa o par. A perda do efeito financeiro do `sim` no novo C9 nasce na candidata. **Cura/RED:** enviar o feriado sem dobra ao escritor elegível sem duplicar HE. Cobrar **T 1.020, HE 120/180 e pendência 0** depois do `sim`, com controle pendente de **300** e controle de dobra pela CCT. Mutante volta a pular todo feriado. **Motor sim**, tabela 2 **linhas 51 e 56**. `app/docs/RELATO.md:3835,3883,3906` · `app/docs/LEIS.md:117` · `x_aval.txt:2` · `x_leis.txt:12` · `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/motor_calculo_v2.py:2158–2196,3170–3171,3457–3513` · `x_contagens.txt:1` · `x_gabarito_e_limites_do_motor.md:51,56`

4. **FILA — ESMERIL, HE e reflexo do trecho fechado em turno aberto.** O texto disponível manda publicar o trecho creditado, levar seu noturno e expor a ponta medida. A promessa de liquidar HE e DSR enquanto o turno segue aberto [nao verificado]. Pela leitura ampliada, **360 − 240 = 120 min de HE50**, com **120 de reflexo** se houver um dia trabalhado e um repouso devido. Pela leitura estrita, o trecho dá **360 trabalhados e 180 noturnos de relógio**, e o turno segue aberto. A porta de batida e o POST são reais. O teste tem a mesma geometria com **P660**. O ensaio não contou a variante P240. O ramo legado já descartava a HE do trecho, e a candidata melhora o noturno. `app/ponto/registro_batida.py:171` · `app/ponto/urls.py:11,31` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:198–208` · `app/ponto/motor_calculo_v2.py:3107–3151,3242–3265` · `app/docs/PROMPTS.md:2836` · `app/docs/RELATO.md:4535` · `x_gabarito_e_limites_do_motor.md:55–56` · `x_contagens.txt:1`

5. **BLOQUEIA o pouso enquanto faltar prova de zero escritas no acervo.** O aval diz literalmente **“Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”**. No pouso, a unidade é **empresa × competência**. No ato próprio por fato novo, 08 entregue e 10 paga sem TXT seguem a L-113 e a versão histórica. A guarda da 09 exige TXT vigente. Essas portas já escreviam na main. O POST alcança mensal e DiaPago. O backfill alcança diária e ajuste, o cartório alcança ata e `lavrar_retrato_folha --apply` alcança retrato. O ensaio 11/12 tem acervo zero. O anexo histórico mostra 08 entregue e 10 paga sem TXT. **Cura/RED:** veto no ato do pouso sob a trava de Empresa, antes do primeiro escritor. Cobrar **0 operações de escrita** nos quatro gravados em 08–12, inclusive mensal **123 h/9 h** intacto, com controle aberto que grava. Mutantes exigem versão nova ou trocam `ou` por `e`. Sem motor, tabela 2 **linha 63**. `x_aval.txt:3` · `app/docs/RELATO.md:4719` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–52,1187–1216,1482,1539` · `app/ponto/management/commands/lavrar_dias_pagos.py:106–125` · `app/ponto/services/cartorio.py:1316,2260` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367–420` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:63,90`

6. **BLOQUEIA se faltar resposta de qualquer elegível que possa integrar o TXT.** Em **Gerar TXT**, uma falha após o selo omite A. A comparação vê B e o registro aceita o selo anterior. A falha foi injetada, com **zero previstos sem resposta** no ensaio e sem medição da corrida. O descarte nesse ramo é novo. **Cura/RED:** consumir `avisos_consulta` antes de classificar e aprovar. A e B têm **30 min cada**, `0150=50` por matrícula. Com falha só em A, **0 TXT, aprovações e registros**. Controle com as duas matrículas. Mutante cruza avisos só com os sobreviventes. Sem motor, nenhuma linha da tabela 2 cobre o preflight. `app/folha/urls.py:21` · `app/folha/views.py:194–247` · `app/ponto/services/fechamento.py:1047–1072` · `app/folha/porta_export.py:1528–1556` · `x_02_laudo_v6_14b.md:5` · `x_contagens.txt:2–9`

7. **BLOQUEIA se o regerador puder emitir entre decisão e relavra.** A Gestão grava a decisão e agenda a relavra. `regerar_txt_dominio --aplicar` ainda lê **8 h HE100 gravadas**. A main já lia o gravado. O veto novo agrava o defeito ao impedir a relavra depois da entrega. O vetor é sintético e a corrida está fora do censo. **Cura/RED:** compartilhar a checagem do POST sob trava de Empresa e Colaborador. Com **8 − 8 = 0 h**, zero registro e `NOVO` antes da relavra. Após ela, emitir sem `0200`, com outra rubrica no TXT. Mutante pula a comparação no comando. Sem motor, nenhuma linha da tabela 2 cobre a emissão. `app/ponto/portas/he.py:231–255` · `app/ponto/services/fechamento.py:1214,2396` · `app/folha/views.py:235–247` · `app/folha/export.py:826–850` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218–252` · `x_contagens.txt:1`

8. **BLOQUEIA no fato novo fora do pouso.** Em 11 paga sem TXT, o dia Comercial deve ir de **0 a 4 h** pela regra antiga, com a fatia elegível preservada. Aplicar o veto empresarial também ao ato próprio é a leitura ampla do aval. Ela conflita com a L-113 e com o retorno dos outros motores aos números da main. Hoje **Recalcular** veta pela pessoa inteira, embora a revogação da Gestão já pergunte pelo dia. A main permitia o recálculo fora da guarda. O ensaio tem **16 mistos/221 dias fora em 11** e **6/88 em 12**, todos sem entrega ou pagamento. **Cura/RED:** compor por dia na lavra existente, preservar a diária elegível e recompor mensal e ajuste a partir das parcelas protegidas. Cobrar **4 h no Comercial, +4 h no mensal e zero escrita na diária elegível**. Mutante veta pelo `bool` da pessoa ou substitui toda a versão diária. Sem motor, tabela 2 **linha 63**. `x_aval.txt:2–3` · `app/docs/LEIS.md:160–161` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1043–1046,1187–1216` · `app/ponto/services/dia_pago.py:419–420` · `app/ponto/portas/he.py:547–556` · `x_contagens.txt:12–19` · `x_gabarito_e_limites_do_motor.md:63`

9. **BLOQUEIA quando a falha elegível impedir o aviso ao DP.** **Recalcular** e o comando manual chegam à mesma Pauta. Com foto indisponível e **31 datas** sem previsto, o prefixo passa de **500 caracteres** antes da escala. A retentativa repete o texto. Falha injetada, zero no ensaio para previsto sem resposta. A entrega desse aviso é nova. **Cura/RED:** prefixo curto no escritor da Pauta, com motivo, datas, escala e batidas entre os itens paginados. Cobrar **1 raiz, 31 datas, 1 escala, 2 batidas, 8 h HE100 preservadas e 0 avisos novos no retry idêntico**, com o próximo colaborador processado. Mutante volta a repetir o motivo completo no prefixo. Sem motor, nenhuma âncora de motor. `x_leis.txt:1` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/services/fechamento.py:1047–1072` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–103` · `app/pautas/services.py:145–166` · `x_contagens.txt:2–9`

10. **BLOQUEIA se o arquivo falhar depois do commit.** Em 10 legada, `--aplicar` confirma **0150=50**. Se o gravado virar **100**, o retry divergente substitui o vigente antes de recuperar o `NOVO` de 50. A main escrevia o arquivo antes do registro. O delta cria a falha pós-commit também no legado. O ensaio não mediu disco ou retentativas. **Cura/RED:** recuperar o `NOVO` confirmado pelo hash, sob trava, antes de qualquer saída ou substituição. Após o retry válido, **um arquivo de 50 e um de 100**, cada um com o hash do seu registro. Se falhar a recuperação de 50, **zero novos registros**. Mutante recupera só se o conteúdo for idêntico ou a competência estiver protegida. Sem motor, nenhuma linha da tabela 2 cobre a publicação do arquivo. `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:58–70,96–174` · `x_02_laudo_v6_14b.md:9` · `x_contagens.txt:1`

**Virada.** Ampliar só a fatia deixa a saída das 04h fora da consulta externa. Ampliar as duas cargas cura o vetor de dois pares, mas a herança pode encadear pares e as fatias ainda podem admitir o mesmo par. O desenho precisa carregar o contexto até o juiz decidir e publicar **um dono por identidade antes do recorte**. O RED de classe compara o lote conjunto com as duas competências separadas, incluindo troca e 6 h exatas. O limite também é lido pelo espelho e, por ele, pelo cartão PDF, pela Gestão e pela testemunha do TXT. `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:451,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `app/ponto/services/espelho.py:1070,1297` · `app/relatorios/pdf_espelho.py:238` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/folha/porta_export.py:584,610`

**Laço.** As últimas colheitas informadas caíram de **6 para 5** nas duas partes. Repetição de vermelho na inteira [nao verificado]. Continuar com remendos preserva a entrega e deixa o dono dependente do recorte. Reduzir além do aval B retiraria uma obrigação vigente do 12x36 atual. **Escolho redesenho localizado da admissão**, dentro do recorte já reduzido, e curas nas portas de acervo, TXT e aviso. O Code confere e registra a decisão antes de novo construtor. `CLAUDE.md:208–223` · `x_triagem_v6_12a.md:1` · `x_laco_v6_12b.md:1` · `x_aval_b_2005.txt:1` · `x_leis.txt:1`

**Origem dos nove bloqueios:** **5 criados** (3, 6, 8, 9, 10), **2 preexistentes** (5 e 7, com 7 agravado) e **2 com origem exata [nao verificado]** (1 e 2). A fila do resumo conta os dez itens solicitados. `x_triagem_v6_12a.md:3–16` · `x_laco_v6_12b.md:5–11` · `x_02_laudo_v6_14b.md:5–9`

**Contagem que pode reabrir a fila 10→11.** Contar o mesmo par creditado nas duas apurações, com novembro elegível. O dado traz **zero vãos de até 6 h na virada observada**, com controles positivos. Um positivo no script dá os pares para conciliação. O `DiaPago` guarda o total diário, e o crédito efetivamente pago por PK fica [nao verificado]. O universo abaixo é o fechamento das empresas **1–4**, em **10 e 11/2026**, com os controles de pessoas, pares em ambos os meses e chaves ausentes. A medida de impacto de 11/12 continua devida pelo aval. Script executado [nao verificado]. `x_medida_da_virada.txt:3–25` · `app/ponto/models.py:110,306–342` · `app/ponto/services/fechamento.py:583,709–739,1043` · `x_aval.txt:4`

```python
from unittest.mock import patch

from django.db import connection, transaction
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.services import fechamento

ANO = 2026
apurar = fechamento.apurar_por_fatia


def ler(empresa, mes):
    universo = fechamento.universo_da_competencia(mes, ANO, empresa).count()
    pares, sem_pk = {}, {}

    def observar(colab, ini, fim, batidas, *args, **kwargs):
        ap = apurar(colab, ini, fim, batidas, *args, **kwargs)
        por_instante = {b.timestamp: b.pk for b in batidas}
        periodos = ap.periodos_he if mes == 11 else periodos_do_resultado(ap.resultado)
        chaves, faltantes = set(), 0
        for p in periodos:
            if p.saida is None or p.minutos_trabalhados <= 0:
                continue
            identidade = p.identidade_par
            if identidade and all(ponta and ponta[0] == "pk" for ponta in identidade):
                chaves.add(tuple(ponta[1] for ponta in identidade))
            else:
                chave = (por_instante.get(p.entrada), por_instante.get(p.saida))
                if all(chave):
                    chaves.add(chave)
                else:
                    faltantes += 1
        pares[colab.pk], sem_pk[colab.pk] = chaves, faltantes
        return ap

    with patch.object(fechamento, "apurar_por_fatia", observar):
        lidos = fechamento.recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, somente_leitura=True,
            lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
        )
    return universo, {pk: pares[pk] for pk in lidos.keys() & pares.keys()}, sum(sem_pk.values())


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    for empresa in (1, 2, 3, 4):
        n10, p10, s10 = ler(empresa, 10)
        n11, p11, s11 = ler(empresa, 11)
        comuns = p10.keys() & p11.keys()
        print(dict(
            empresa=empresa, universo_10=n10, universo_11=n11,
            pessoas_com_pares_nos_dois=sum(bool(p10[k] and p11[k]) for k in comuns),
            pares_10=sum(map(len, p10.values())), pares_elegiveis_11=sum(map(len, p11.values())),
            sem_pk_10=s10, sem_pk_11=s11,
            pares_creditados_nos_dois=sum(len(p10[k] & p11[k]) for k in comuns),
        ))
```

```text
CENSO FECHADO
leitores:
- app/ponto/services/fechamento.py:395
- app/ponto/services/fechamento.py:451
- app/ponto/services/fechamento.py:917
- app/ponto/services/fechamento.py:1047
- app/ponto/services/fechamento.py:1975
- app/ponto/services/espelho.py:1070
- app/ponto/portas/he.py:547
- app/folha/views.py:194
- app/folha/porta_export.py:1528
- app/folha/management/commands/regerar_txt_dominio.py:58
- app/pautas/services.py:145
escritores:
- app/ponto/motor_calculo_v2.py:2179
- app/ponto/motor_calculo_v2.py:2937
- app/ponto/services/fechamento.py:1482
- app/ponto/services/dia_pago.py:419
- app/ponto/services/cartorio.py:2260
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/ponto/portas/he.py:231
- app/folha/models.py:192
- app/folha/views.py:292
- app/folha/management/commands/regerar_txt_dominio.py:171
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100

DECISOES
1. Achados 1–2. Fechar o dono antes de recortar. RED 1.680/0 e 540/240,
   com cada par uma vez. app/ponto/services/fechamento.py:451
2. Achado 3. Publicar a HE da ponta autorizada no feriado sem dobra.
   RED 120/180 e pendência 0. app/ponto/motor_calculo_v2.py:3170
3. Achados 5 e 8. Vetar escrita empresarial no pouso. No ato próprio, [nao verificado]
   preservar o dia elegível e gravar 4 h no Comercial. app/ponto/services/fechamento.py:1187
4. Achados 6, 7 e 10. Unificar a checagem da emissão e recuperar NOVO
   antes de substituir. app/folha/views.py:194
5. Achado 9. Paginar motivo, escala e batidas no aviso existente.
   app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61

ARQUIVOS
- Cópia A, decisões 1–3: janelas.py, fechamento.py, motor_calculo_v2.py,
  dia_pago.py, cartorio.py, lavrar_retrato_folha.py e testes de cálculo/acervo. [nao verificado]
- Cópia B, decisão 4: folha/views.py, folha/porta_export.py,
  regerar_txt_dominio.py e test_par_pelo_turno_v6_volta12_portas.py.
- Cópia C, decisão 5: pauta_pago_x_devido_exportada.py e seu teste em app/pautas/tests/. [nao verificado]
- A, B e C podem avançar sem arquivo editado em comum. B usa a saída
  avisos_consulta já existente. C muda o escritor da Pauta.
  app/ponto/services/fechamento.py:1056
```

## 14/12 04:02 · sessao dc0bc518fac1 · - · - · origem=Ronald (tmux)

1. **BLOQUEIA se o juiz fecha os dois pares.** Novembro perde a saída do segundo par na carga SQL e dezembro rejeita o dia herdado. Devido **1.680/0 min**, com 240 noturnos no segundo par. A main dá **0/240 nos fechados** se o teto diário separar o primeiro, ou **1.440/240** se fechar ambos sob sua carga legada. A execução exata fica [nao verificado]. O censo não encontrou a1, com 390 controles de borda em novembro e dezembro incompleto. Corrigir carga e atribuição por identidade antes do recorte. RED pelo POST e espelho **1.680/0**, cada par uma vez, e **1.440/240** com vão de 6 h. Mutante restaura `+26 h` na carga. A linha 52 da tabela 2 cobre o motor consumir o dono resolvido. Leitores diretos do limite são as duas cargas do fechamento, o espelho e o teste de razão. `app/docs/CORTES.md:666` · `app/ponto/janelas.py:12–25` · `app/ponto/turnos.py:434,1500–1525` · `app/ponto/services/fechamento.py:449–458,917–920` · `app/ponto/motor_calculo_v2.py:2934–2967` · `app/ponto/services/espelho.py:1070` · `app/ponto/tests/test_razao_sobra_fechamento.py:104` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca pela tela conserva a célula editada e os dois pares fecham.** L-132 dá **540/240**. O regenerador mantém a editada, a autoridade devolve `None` para a geradora vencida, a confirmação salta a borda e a soma admite duplicação. No controle regenerado, o candidato a segundo juízo pode ser a primeira resposta repetida. A main pode confirmar ou herdar, com número exato [nao verificado]. Seis trocas com marcas dos dois dias em novembro no censo, sem indicador de edição/feriado. Cura no fechamento, proprietário comum ao confirmar pela vigência válida e pelos dois juízos, com tabela 2 linha 52 se precisar transportar o dia ao motor. RED tela + POST com a editada preservada, **9 h/4 h** comum e feriado, quatro pontas identificadas. Mutante ignora o dono na admissão ou recicla o primeiro juízo. `app/docs/LEIS.md:155` · `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:339–350` · `app/escala/alimentacao.py:285–298` · `app/ponto/services/fechamento.py:395–430,498–511` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52,62`

3. **BLOQUEIA o efeito do `sim` no C9 elegível, sem dobra.** O precedente contratual diz “sim muda recorte em cauda”. Com dobra, o par inteiro paga pelo ciclo, descontado o indenizado. Sem dobra, a leitura conjunta preserva **base 720, cauda autorizada 300, pendência 0, HE 120/180** como em dia comum. Uma leitura ampla de “a6 como main” manteria **0/0** no feriado, mas ela deixa sem efeito monetário essa autorização e trata a exceção de herança como regra de rubrica. Texto integral do v6 [nao verificado]. A Gestão grava e relavra pelo evento. `a3=0` exclui autorizados e exige extra declarada positiva, logo o censo não mede este vetor. Main normalmente separa **1.020 > 960**, sem o mesmo C9 fechado. A obra expõe a perda do efeito financeiro da autorização. Cura no escritor da HE elegível antes do DSR, guardando dobra e sem somar de novo a HE eventualmente calculada na base. RED decisão pela Gestão, feriado e comum **120/180** após `sim`, pendência **0**, controle pendente **300** e **0/0**. Mutante pula o feriado. Motor tabela 2 linhas 51, 53 e 56. `app/docs/RELATO.md:3868,3883,3906` · `app/docs/LEIS.md:117,120` · `x_leis.txt:12` · `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/motor_calculo_v2.py:2158–2196,3170–3171,3459–3513` · `x_contagens.txt:1–9`

4. **FILA ESMERIL para HE/reflexo antes do encerramento, salvo cláusula expressa do v6 [nao verificado].** O texto disponível exige trabalhado e noturno do trecho fechado e publicação da ponta fora da janela. L-115 exige uma batida a mais depois da pausa para fechar posicionalmente. A tabela autoriza publicar a partição do trecho creditado. Constituir **120/0 de HE e 120 de DSR** antes do fim é leitura ampliada do adendo, condicionada a DNA de previsto 240 e ao repouso devido. O recálculo descarta a partição desse ramo. A main já descartava HE nessa passagem, e a candidata leva **180** noturnos além dos **360** trabalhados, por leitura do ramo. Produtores reais são Bater e Recalcular, existe fixture pelo fechamento para P660 e o censo não mede P240 com turno aberto. Se o contrato exigir o crédito imediato, a fonte é a publicação do próprio trecho antes do DSR, tabela 2 linhas 55/56. RED **360/180/120/0/reflexo120** com controle de E isolada a zero. Mutante descarta a partição ou fecha a volta da pausa como saída. `app/docs/PROMPTS.md:2836–2838` · `app/docs/RELATO.md:4535` · `app/docs/LEIS.md:158` · `app/ponto/urls.py:11,31` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:198–208` · `app/escala/utils.py:2391–2395,2429–2435` · `app/ponto/motor_calculo_v2.py:3056–3071,3112–3151,3242–3265` · `x_gabarito_e_limites_do_motor.md:55–56`

Para 1 e 2, recomendo redesenho restrito da admissão pelo juiz existente e dono único antes do recorte. Ampliar só a fatia mantém o corte SQL, e ampliar os limites pode fazer uma testemunha enxergar par diferente sem regra comum. A prova de classe é a igualdade do multiconjunto de identidades, dias e competências entre janela conjunta e as janelas separadas, com multiplicidade um. A tabela 2 cobre transportar e consumir o dia, e outro juiz está fora do aval. `app/ponto/services/fechamento.py:395–458,498–511,917–920` · `app/ponto/motor_calculo_v2.py:2934–2967` · `x_gabarito_e_limites_do_motor.md:52,63`

## 14/12 04:00 · sessao ea8621f20a40 · - · - · origem=Ronald (tmux)

**6. BLOQUEIA, criado.** O POST real **Gerar TXT** chega a um `continue` que omite A após falha na consulta. O fechamento oferece `avisos_consulta`, o POST descarta essa informação e compara apenas as matrículas restantes. O selo anterior ainda passa. O caso elegível requer 12x36 atual, competência aberta desde 11 e selo verde anterior à falha. A sonda injeta a falha e o censo não mediu emissão nessa condição. Main sem esse descarte específico conforme o laudo, reexecução [nao verificado]. **RED:** A e B de 30 min cada, `0150=50` por matrícula. Falhar só A depois do selo produz zero TXT, aprovações e registros. Mutante ignora `avisos_consulta` ou o cruza apenas com as matrículas sobreviventes. Cura no preflight antes da classificação, sem exigir mensal persistido para reconhecer A. `CLAUDE.md:162–166` · `app/folha/urls.py:21` · `app/folha/views.py:194–247` · `app/ponto/services/fechamento.py:1047–1072` · `app/folha/export.py:941` · `app/folha/porta_export.py:1528–1556` · `x_contagens.txt:2–9`

**7. BLOQUEIA, agravado.** Gestão grava a decisão e agenda relavra após commit. Em competência elegível aberta, o comando manual `regerar_txt_dominio --aplicar` usa o mensal de 8 h e o selo anterior. A main também montava pelo gravado segundo o laudo. A candidata agrava ao impedir relavra após entrega. O vetor é sintético, mas o teste põe em uso a porta do POST, e o comando tem entrada real. Corrida e ocorrência em produção [nao verificado]. **RED:** `8−8=0 h HE100` em decisão vigente. Antes da relavra, zero registros/NOVO. Depois, TXT sem 0200, com outra rubrica para provar que emitiu. Usar o preflight elegível do POST no comando sob as travas de Empresa e Colaborador, com o veto do 6. Mutante pula a comparação no comando. `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/services/fechamento.py:1214,2396–2401` · `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/folha/views.py:235–247` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218–252`

**9. BLOQUEIA, criado.** POST **Recalcular** e comando manual chegam à Pauta quando falha o previsto ou a foto elegível. Na falha dupla, 31 datas geram prefixo de ~525 caracteres antes dos itens. O limite é 500 e a retentativa repete o mesmo texto. Células podem tornar os 31 dias obrigatórios, mas a falha foi induzida, com zero previstos indisponíveis no ensaio e sem censo da dupla falha. A main não tinha essa entrega específica segundo o laudo, execução [nao verificado]. **RED:** 1 raiz, 31 datas, 1 escala e 2 batidas no fio, 8 h HE100 intactas e 0 Pautas novas no retry idêntico. Prefixo curto e itens paginados no escritor da Pauta. Mutante repõe o motivo inteiro no prefixo. `x_leis.txt:1` · `x_contagens.txt:2–9` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1018,1047–1072` · `app/escala/models.py:1208–1232` · `app/ponto/motor_calculo_v2.py:3204–3235` · `app/pautas/models.py:89` · `app/pautas/services.py:145–166` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70–103`

**10. BLOQUEIA, criado.** No comando manual em 10 legada, OSError após commit deixa registro sem `NOVO`. Se o gravado mudar, o retry só recupera quando protegido ou idêntico. Gravar `ANTERIOR` disponibiliza bytes, enquanto o `NOVO` esperado continua faltante. A main escrevia arquivo antes do registro segundo o laudo. O vetor injeta disco e alteração posterior, ambos fora do censo. **RED:** após falha com `0150=50`, retry com gravado `100` recupera primeiro `NOVO` de `50` pelo hash e, se a substituição for válida, produz um `NOVO` de `100` e o segundo registro. Se a recuperação de `50` falhar, zero novos registros. Mutante recupera só se idêntico/protegido. Cura sob trava antes de decidir a saída ou substituir. `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:58–70,96–174` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327–355`

Nenhum dos quatro requer alteração no motor ou âncora da tabela 2. TXT 6/7/10 compartilha preflight e comando. Pauta 9 pode ir em cópia independente, mudando apenas o escritor e teste próprio. `x_gabarito_e_limites_do_motor.md:63` · `app/folha/views.py:194` · `app/folha/management/commands/regerar_txt_dominio.py:119` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61`

## 14/12 04:00 · sessao 1b49bae593ae · - · - · origem=Ronald (tmux)

**5. BLOQUEIA o pouso se houver relavra, por requisito ainda sem prova.** O aval diz “Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”. A unidade é empresa e competência no ato de pouso. Em ato próprio, 08 entregue e 10 paga sem TXT seguem a L-113 e sua regra histórica. Em 09 vale a guarda quando há TXT vigente. O próprio código transcreve o corte que permite o recálculo da 10 pela L-113. `x_aval.txt:3` · `app/docs/RELATO.md:4719` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–52,2051–2063`

As portas reais já permitiam a escrita fora da guarda na main. O POST **Recalcular** alcança mensal e DiaPago. O backfill da 10 sem TXT alcança diária e ajuste com mensal em memória. Em 08 exportada, o comando próprio roteia para `retratar_exportada`, que alcança grade, linhas faltantes e ajuste do gravado. Cartório e `lavrar_retrato_folha --apply` alcançam ata e retrato. Os vetos da candidata ainda filtram pela elegibilidade, com exceção localizada do cartório para fato novo. Incidência de DML no pouso [nao verificado]. `app/ponto/views.py:1276` · `app/ponto/management/commands/lavrar_dias_pagos.py:106–125` · `app/ponto/services/fechamento.py:1187–1216,1482,1498,1539` · `app/ponto/services/dia_pago.py:511–538,594–607` · `app/ponto/services/cartorio.py:1316–1345,2260` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88`

Cura no ato da PAR, sob trava de Empresa antes de gravar. RED pelas portas com **zero DML nos quatro gravados** de 08–12, incluindo mensal **123 h / 9 h** preservado e controle aberto que escreve. Mutantes exigem versão 6 ou trocam `ou` por `e`. A matriz atual cobra a escrita legada e, onde marca L, cobra **0 h / 0 h** no mensal. Motor dispensável, tabela 2 trata acervo na linha 63. `app/folha/export.py:599–618` · `app/ponto/tests/test_par_pelo_turno_acervo.py:69–91,367–420` · `x_gabarito_e_limites_do_motor.md:63`

**8. BLOQUEIA a regressão no ato próprio misto.** Fora do pouso, o fato novo do dia Comercial deve passar pela regra antiga. A fatia elegível permanece protegida. **Recalcular** e o evento de batida chegam ao mesmo fechamento. A candidata abandona mensal, diária e ajuste porque uma fatia torna `passagem_he` verdadeira para a pessoa inteira. A main já deixava a paga sem TXT ser recalculada fora de guarda. Há **16 mistos/221 dias fora em 11** e **6/88 em 12** no ensaio, todos nos registros sem entrega e sem pagamento. Interseção do vetor em produção [nao verificado]. `x_laco_v6_12b.md:7` · `x_contagens.txt:12–19` · `app/ponto/views.py:1276` · `app/ponto/registro_batida.py:261` · `app/ponto/services/fechamento.py:1043–1046,1193–1216,2381–2382` · `app/docs/LEIS.md:160–161`

Cura na composição e na lavra existentes, com dono por dia e recomposição de mensal e ajuste usando os valores protegidos. A substituição de DiaPago por versão também precisa respeitar as linhas preservadas. A revogação da Gestão já consulta o vínculo pelo dia. RED da 11 paga sem TXT, dia Comercial **0→4 h**, mensal **+4 h**, diária elegível e suas rubricas preservadas. Mutantes voltam ao `continue` por colaborador ou apagam toda a versão diária. Motor dispensável, sem âncora de motor na tabela 2. `app/ponto/services/fechamento.py:1187–1216,1539` · `app/ponto/services/dia_pago.py:188–195,419–420` · `app/ponto/portas/he.py:547–556` · `x_gabarito_e_limites_do_motor.md:63`

As correções financeiras de 5 e 8 compartilham `fechamento.py` e `dia_pago.py`. Cartório e RetratoFolha têm arquivos próprios e podem avançar em cópia separada com o contrato da guarda comum fixado. `app/ponto/services/fechamento.py:1187` · `app/ponto/services/dia_pago.py:164` · `app/ponto/services/cartorio.py:1316` · `app/folha/management/commands/lavrar_retrato_folha.py:80`

## 14/12 03:56 · sessao 7a9008121933 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os casos isolados e o mutante | onde: bin/rc_sem_colher.py:752

A correção está só em `bin/rc_sem_colher.py`. Com o gatilho ausente, `OBRA PARADA` imprime o motivo de `Acorda.decisoes`. O `_passo` fornece `aguarda_gatilho` dentro do prazo e `prazo_publicacao` após o teto. Na fase C, um `SHA_PLANO` da mesma publicação prova que o gatilho existiu e permite devolver por `laudo_invalido` na primeira passagem. Um `DEVOLVIDO laudo_invalido` já registrado mantém a publicação fora dos pendentes mesmo se o recibo voltar. [bin/acorda.py:434](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/acorda.py:434), [bin/rc_sem_colher.py:406](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:406), [bin/rc_sem_colher.py:447](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:447), [bin/rc_sem_colher.py:752](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:752).

**Antes e depois, em memória.** As quatro reproduções falharam na base e passaram com a correção. Usei fixtures em memória porque os selos gravam em `logs/` e criam commits. As execuções originais dos quatro casos e dos casos 41 a 47 ficam [nao verificado]. A reprodução com recibo restaurado retornou `OBRA PARADA OBRA-SELO travada=ver/r.rc` e manteve a publicação fora dos pendentes. `bin/tests/test_acorda.sh:50,76,1537,1548,1611` e `bin/tests/test_rc_sem_colher.sh:88,102`.

| Caso | Antes | Depois |
|---|---|---|
| `caso_31` · `bin/tests/test_acorda.sh:1281` | rc 0, vazio | rc 3<br>`OBRA PARADA OBRA-SELO travada=prazo_publicacao:logs/OBRA-SELO/red/r.rc` |
| `caso_plano_parado` · `bin/tests/test_rc_sem_colher.sh:1130` | rc 3<br>`OBRA PARADA OBRA-TORTA travada=plano_invalido:ordem ou tipo fora das fases da ACORDA` | rc 3<br>`OBRA PARADA OBRA-TORTA travada=plano_invalido:ordem ou tipo fora das fases da ACORDA`<br>`OBRA PARADA OBRA-VENCEU travada=prazo_publicacao:logs/OBRA-VENCEU/red/r.rc` |
| `caso_parada_com_vivo` · `bin/tests/test_rc_sem_colher.sh:1193` | rc 3<br>`OBRA PARADA OBRA-MORTA travada=sem_executor:logs/OBRA-MORTA/inteira/lanca.sh` | rc 3<br>`OBRA PARADA OBRA-JOB travada=prazo_publicacao:logs/OBRA-JOB/red/r.rc`<br>`OBRA PARADA OBRA-LEASE travada=prazo_publicacao:logs/OBRA-LEASE/red/r.rc`<br>`OBRA PARADA OBRA-MORTA travada=sem_executor:logs/OBRA-MORTA/inteira/lanca.sh` |
| `caso_colhe_lanca` · `bin/tests/test_rc_sem_colher.sh:1258` | rc 3<br>`RC SEM COLHER OBRA-CTL v1/r.rc 07:55 rc=1` | rc 3<br>`RC SEM COLHER OBRA-CTL v1/r.rc 07:55 rc=1`<br>`OBRA PARADA OBRA-LX travada=prazo_publicacao:logs/OBRA-LX/red/r.rc` |

A ACORDA lê a decisão para registrar a devolução e os pendentes para lançar. `colher_rc.py` lê a decisão ao validar a transição. O disjuntor usa o código de saída do juiz para acordar a sessão. `bin/acorda.py:666,684`, `bin/colher_rc.py:234` e `bin/disjuntor.py:3929`.

**Mutante.** Volta a tratar toda ausência como `laudo_invalido` e retira esse motivo da lista de paradas. A reprodução de `caso_31` o derruba com rc 0 e saída vazia em vez de rc 3 com `prazo_publicacao`. As outras três reproduções também falham. `bin/rc_sem_colher.py:444,754` e `bin/tests/test_acorda.sh:1281`.

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -444,9 +444,8 @@
             pasta = rc.parent.parent
             if cadeia[0] == ('inteira', decisao.lanca) and str(lanca.relative_to(raiz)) not in trilha.lancas:
                 retorno = trilha.devolvidos.get((pasta.name, publicado_em)) [nao verificado]
-                devolvida = retorno is not None and retorno.motivo == 'laudo_invalido'
-                sem_gatilho = decisao.motivo in ('aguarda_gatilho', 'prazo_publicacao') and not decisao.prova
-                if devolvida or (sem_gatilho and self._gatilho_vinculado(rc, lanca, publicado_em)): [nao verificado]
+                if (retorno is not None and retorno.motivo == 'laudo_invalido'
+                        or not os.path.lexists(rc)):
                     decisao = AC.Decisao(rc, lanca, 'laudo_invalido', {})
             self.decisoes[pasta] = decisao
             if pausada or decisao.motivo != 'pendente':
@@ -754,9 +753,7 @@
     if pasta in ac.recusados:
         return 'plano_invalido:' + ac.recusados[pasta]
     decisao = ac.decisoes.get(pasta)
-    if decisao and (
-            decisao.motivo == 'prazo_publicacao' and not os.path.lexists(decisao.rc)
-            or decisao.motivo == 'laudo_invalido' and not os.path.lexists(decisao.rc)):
+    if decisao and decisao.motivo == 'prazo_publicacao' and not os.path.lexists(decisao.rc):
         return f'{decisao.motivo}:{decisao.rc.relative_to(ac.raiz)}'
     return None
 
```

## 14/12 03:55 · sessao b373a10953c6 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: impedir perda e duplicação de pares antes da lavra | onde: app/ponto/services/fechamento.py:454

### BLOQUEIA

| Achado | Entrada, porta, devido → apurado |
|---|---|
| **1. Virada 11→12 perde 240 min** | Feriado em 20/11, `20/11 19h–21/11 19h` e `22/11 00h–04h`, mesmo vínculo, vão de 5 h. Pelo carregador do POST e `apurar_por_fatia`, **1.680/0 → 1.440/0 min**, com **240 noturnos de relógio perdidos**. Novembro corta a carga às 01h59 de 22/11. Dezembro fecha o segundo par e o devolve ao feriado de novembro. `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:454,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `app/docs/CORTES.md:666` |
| **2. Troca com célula editada duplica 240 min** | A tela troca 12x36 por Comercial em D+1 e conserva a célula editada com a geradora encerrada. Feriado em D, `20h–05h` e `09h–13h`. No fechamento em memória, **540/240 → 780/240 min**. A célula sem dono derruba a confirmação da borda, e o segundo par entra nas duas fatias. Com célula regenerada, saiu **540/240**, com e sem feriado, mas a confirmação usa duas vezes o juízo anterior. `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:345` · `app/escala/alimentacao.py:290–298` · `app/ponto/services/fechamento.py:395–430,497–510` · `app/docs/LEIS.md:155` |
| **3. `Sim` encerra a pendência no feriado e perde a HE** | 12x36 elegível sem dobra, P720, janela ativa, `19h–12h`, C9 e `sim` pela Gestão. A ponta de **300 min** sai da pendência e entra em `autorizadas`. HE50/100 devida **120/180 → 0/0**. Em dia comum, a mesma entrada deu **120/180**. O feriado pula o escritor da jornada e a conta por par lê só a base de 720. `app/ponto/portas/he.py:183` · `app/ponto/motor_calculo_v2.py:2158–2177,3170–3171,3485–3513` · `app/docs/LEIS.md:117` · `x_leis.txt:12` |
| **4. Trecho fechado de turno aberto perde HE e reflexo** | P240, pausa cadastrada `01h–02h`, marcas `E19h S01h E02h`, com repouso em D+1. O fechamento credita **360 trabalhados e 180 noturnos de relógio**, mas perde a partição do trecho. HE50/100 **120/0 → 0/0**, reflexo **120 → 0 min** na janela de dois dias ensaiada. `app/ponto/registro_batida.py:171` · `app/ponto/motor_calculo_v2.py:3107–3151,3242–3265` · `x_gabarito_e_limites_do_motor.md:55–56` |
| **5. O veto do acervo ainda depende da versão** | **08 entregue fora da guarda** e **10 paga sem TXT**. Devido no pouso **zero escritas**. O POST e o backfill ainda alcançam mensal, diária e ajuste. Cartório e `lavrar_retrato_folha --apply` também têm caminho de escrita. A matriz da candidata cobra essa escrita legada e espera **123/9 h → 0/0 h** no mensal sintético. Escritas efetivas em produção [nao verificado]. `x_aval.txt:3` · `app/ponto/services/fechamento.py:1187–1216,1476–1508` · `app/ponto/services/cartorio.py:1316–1344` · `app/folha/management/commands/lavrar_retrato_folha.py:80–87` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367–420` |

### Confronto do motor

| Função ou trecho | Linhas da main | Veredito pela tabela 2 |
|---|---|---|
| `__init__`, `get_motor` | 841, 3928, 3997–4007 | Liberado. `x_gabarito_e_limites_do_motor.md:47` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, preparo de `calcular_mes` | 557–579, 970–985, 2599–2609 | Liberado. `x_gabarito_e_limites_do_motor.md:48–50` |
| `_foto_decisoes_he`, `_carregar_decisoes_he`, início de `calcular_mes` | 1569–1592, 2521–2533 | Liberado. `x_gabarito_e_limites_do_motor.md:49` |
| `PeriodoCalculo`, `_publicar_particao`, `Motor12x36.calcular_periodo` | 208–266, 1976–1992, 2742–2745, 3053–3063, 3081–3101, 3121–3124 | Liberado. A publicação continua com os defeitos 3 e 4. `x_gabarito_e_limites_do_motor.md:51,56` |
| `calcular_mes`, identidade, herança e admissão | 2630–2636, 2660–2667, 2678–2691, 2707 | Liberado para consumir o dia resolvido. `x_gabarito_e_limites_do_motor.md:52` |
| `_saida_efetiva`, união noturna, `calcular_noturnas`, `_escrever_noturnas`, `_aplicar_he_noturna` | 82–121, 1089–1147, 1927–1948 | Liberado. `x_gabarito_e_limites_do_motor.md:53–54` |
| `calcular_mes` no turno aberto e antes do DSR, `_apurar_he_por_jornada`, `_escrever_dobra_do_dia` | 2783–2857, inserção antes de 2859, 1994–2016 | Liberado. Nenhum hunk fora das âncoras no diff fornecido. `x_gabarito_e_limites_do_motor.md:55–63` |

### Controles e fila

- **Triagem.** Em memória, o A1 original deu **1.740/0** a 5 h e **1.500/240** a 6 h. A2 passou com célula regenerada e falhou com editada. A3 deu **240 desde 08h** com janela e **300 desde 07h** sem ela. A4 lê a decisão vigente no espelho. A5 deu **60 min de HE50** no legado e sinalizou o `None` injetado na fatia elegível. A6 segue aberto no acervo. POST, lavra e revogação em Django [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:49,109,153,179` · `app/ponto/services/espelho.py:943–950` · `app/ponto/services/fechamento.py:479–484,1045–1067`
- **Dia e faixa.** Na matriz em memória, o segundo par foi para **D** só com feriado em D e vão de 5 h, inclusive com os dois dias feriados. Nos demais casos foi para **D+1**, inclusive a 6 h exatas e no controle com folga. Um par deu HE **120/120**. Dois e três pares disjuntos no mesmo dia deram **240/0** e **360/0**, com uma faixa por jornada. No turno `19h–07h`, pausa de 30 min deu **T690/N390/HE120+90**. Abaixo do piso, 10 min deram **T720/N420/HE120+120**. A 26 h o par fechou com C9 e HE zero. A 26 h + 1 s separou. Duas passagens da mesma sonda deram resultado igual. `app/ponto/turnos.py:434,526,572–575,1510–1525` · `app/ponto/motor_calculo_v2.py:2179–2196,2937–2967,3142–3171`
- **Campos e leitores.** Cartório e fábrica dão a versão pela competência empresarial. O juiz dá PKs, dia, pausa e C9. O motor leva instantes locais à partição, converte trechos em minutos e publica pontas em segundos. Calculador e `DiaPago` leem dia financeiro e rubricas e convertem para horas. Espelho e Gestão leem ponta arredondada e decisão vigente. O relógio da ata e o realizado civil do espelho têm outra fonte. A contribuição por par tem prova em teste. DSR e saldo mensal vão pelo ajuste. Igualdade das lavras, impacto completo 11/12 e paridade 08–10 e demais motores contra a main [nao verificado]. `app/core/regua_cct.py:428–445` · `app/ponto/turnos.py:43–83` · `app/ponto/motor_calculo_v2.py:2142–2177,3172–3178` · `app/ponto/calculador/alimentacao.py:561–578` · `app/ponto/services/dia_pago.py:225–233,399–419` · `app/ponto/services/espelho.py:620,684,802,949` · `app/ponto/services/he_pendente_lavrado.py:69–110`
- **FILA 1 · 10→11.** Reproduzi **480/240** para `19h–23h / 03h–07h` quando outubro admite os dois pares. Crédito único daria **480/0** nesse lote. A sessão dispensou mecanismo. A sonda cobre a geometria observada nas empresas 1–4, com zero vãos de até 6 h no corte observado. Conciliação dos quatro PKs com o pago, cortes fora da amostra, par legado separado pelo teto e dezembro completo [nao verificado]. `x_medida_da_virada.txt:3–25` · `x_decisao_da_lei.md:25–34` · `app/ponto/motor_calculo_v2.py:2937–2967`

## 14/12 03:54 · sessao 45ed98bd09e2 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: vetar o TXT parcial e provar a emissão pelas duas portas | onde: app/folha/views.py:194

**BLOQUEIA**

1. **O POST pode entregar um TXT parcial.** Depois de um selo verde, falha a consulta de HE ou de previsto do colaborador A. **Gerar TXT** deveria recusar a emissão inteira. O recálculo omite A, a comparação alcança só quem sobrou e o registro aceita o selo anterior. Na sonda em memória, o montador e o conferidor aceitaram só a matrícula B. A omissão silenciosa nesse ramo é nova. `app/ponto/services/fechamento.py:1049–1072` · `app/folha/views.py:194–247` · `app/folha/porta_export.py:1536–1556` · `x_diff_producao.txt:1`
2. **O regerador pode congelar 8 h de HE100 já revistas para 0 h.** A Gestão grava a decisão antes da relavra. O POST barra essa divergência, mas `regerar_txt_dominio --aplicar` monta pelo mensal ainda em 8 h e aceita o selo anterior. Deveria aguardar a relavra e emitir 0 h. A main já montava pelo gravado. O veto novo impede a relavra elegível depois da entrega. `app/ponto/portas/he.py:231–255` · `app/folha/views.py:235–247` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/folha/export.py:826–850` · `app/ponto/services/fechamento.py:1214`
3. **O veto do misto alcança o dia legado.** Em 11 paga sem TXT, um fato novo acrescenta 4 h num dia Comercial de quem também teve dias no 12x36 atual. **Recalcular** deveria gravar as 4 h do Comercial e preservar a fatia elegível. O veto por colaborador mantém o dia em 0 h e bloqueia mensal, diária e ajuste inteiros. A revogação da Gestão já consulta o vínculo do dia. O veto integral é novo. `x_decisao_da_lei.md:7` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1046–1047,1187–1216` · `app/ponto/portas/he.py:547–556`
4. **O DP pode ficar sem aviso.** No recálculo de 11, falha a foto de HE e o previsto fica indisponível nos 31 dias. A regra pede preservar a lavra e publicar motivo, batidas e escala. A sonda em memória reproduziu `ValueError` antes da primeira Pauta, porque o prefixo repetido deixa até o item de escala sem espaço. A retentativa recebe o mesmo texto. O lote segue e o DP recebe zero avisos nesse caso novo. `app/ponto/services/fechamento.py:1047–1072` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70–80` · `app/pautas/services.py:145–166`
5. **O retry ainda pode deixar registro sem `NOVO`.** Em 10 legada, `--aplicar` confirma o TXT com `0150=50` e falha no arquivo. Se o gravado mudar para `100` antes do retry, o comando deveria recuperar o primeiro `NOVO` pelo hash. Na sonda em memória, ficaram dois registros e só o `NOVO` de `100`. A recuperação cobre entregue elegível e conteúdo idêntico. A main escrevia o arquivo antes do registro. `app/folha/management/commands/regerar_txt_dominio.py:100–105,119–174` · `x_diff_producao.txt:1`

**Matriz, travas e prova.** Em 08–10, o recálculo comum segue L, com G na 09 que tem TXT vigente. Em 11+, V alcança mensal, diária e ajuste do elegível, com o excesso do misto acima. Ata segue a porta própria e admite fato novo. `RetratoFolha`, foto da Gestão e TXT aplicam o veto pela empresa. Aprovação e reabertura alteram carimbos. A restauração comum conserva a guarda histórica. O avulso protege a última prova empresarial do pagamento, e o publicador trava Empresa antes de Colaborador e lote. O POST mantém Empresa até registrar e desfaz aprovação e trilhas na recusa final. O recálculo comum lê antes da trava de escrita. `app/ponto/services/fechamento.py:39,1187–1223,1715–1837` · `app/ponto/services/cartorio.py:1316–1335` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88` · `app/ponto/services/he_pendente_lavrado.py:229–248` · `app/holerite/views.py:1172–1209` · `app/holerite/management/commands/processar_lote_holerite.py:137–156` · `app/folha/views.py:104,137,290–301`

O motor publica dia, base, estado e resposta de HE. Espelho, Gestão e ponta pequena consomem a publicação. A foto vazia `{}` vale como resposta. O selo mede dias, versão e ausência de medida, e o teto elegível recalculado fica como diagnóstico. Os REDs novos usam relógio congelado e constantes de regra, como `300−240=60 min` e `30+30=60 min`. O esperado alterado no diff é a contagem B1 de 109 para 110 ocorrências. Os testes cobrem o segundo dia ausente, a divergência simples no POST, o último holerite, o Comercial puro, a Pauta curta e o retry idêntico. Django/PostgreSQL, corridas reais e impacto em produção de 11/12 [nao verificado]. `app/ponto/motor_calculo_v2.py:1688–1728,2162–2175` · `app/ponto/services/espelho.py:729,799–804` · `app/ponto/services/he_pendente_lavrado.py:90–109` · `app/folha/porta_export.py:376–402,673–688,1538–1556` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:69,172,218,255,281,327` · `app/core/tests/test_medida_turno_do_par.py:30`

**FILA 3.** O140 ainda veta em bloco e omite falhas na colheita manual. O registrador aceita competência e valor arbitrários com layout válido, reproduzido em memória, com produtor real desses bytes [nao verificado]. A aprovação anterior à saída por TXT vazio segue legada. `app/ponto/services/dia_pago.py:737–743` · `app/ponto/management/commands/apurar_furo_da_exportada.py:109–113` · `app/folha/porta_export.py:1550–1556` · `app/folha/views.py:253–269` · `x_triagem_da_volta_anterior.md:5`

## 14/12 03:53 · sessao b699e57d64e2 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado REDESENHAR | proximo: fechar uma evidência factual e uma precedência para a janela com parcial | onde: app/folha/causas.py:92

O disparo por `onde:` não ocorreu: c6d aponta `fechamento.py` e c7 aponta `causas.py`. A decisão responde à consulta expressa. Repetição das mesmas falhas na suíte inteira [nao verificado]. `CLAUDE.md:212–219` · `x_2_laudo_c6d.md:1` · `x_1_laudo_c7.md:1` [nao verificado]

| c7 | Main na mesma janela, produtor e decisão |
|---|---|
| **1. CADASTRO encobre órfã** | **Bloqueia.** A main excluía as duas parciais e publicava a órfã. A obra cria o retorno que a omite. Aprovação do DP produz a parcial com ou sem período, a geração produz trabalho sem ata e o cartório lavra a sobra. A correção preserva `3/0`, `indeterminado` e muda dica/hash. `x_5_causas_na_main.txt:39–43,60–82` · `app/ponto/views.py:2857–2875` · `app/ponto/portas/celula.py:1038–1044` · `app/ponto/services/cartorio.py:773–806` · `app/folha/causas.py:92–106,149–155` |
| **2. Zero lavrado na janela** | **Bloqueia.** Na combinação descrita, a main ficava sem previstos. A obra publica zero para a janela, embora a guarda só conte previstos. O leitor produz `sem_celula` e projeta zero na folga cuja célula ainda está sem ata. A correção muda dica/hash. `x_5_causas_na_main.txt:39–42,58–66,84–90` · `app/escala/services/leitor_celula.py:517–528,549–559` · `app/folha/causas.py:149–172` |
| **3. “Nenhuma falta” e “nenhuma célula missing”** | **Bloqueia no misto.** Os literais vêm da main. Na janela de parcial dispensada, órfã e falta aprovada, a main ficava em `sem_previsao_escala`. A aprovação produz `falta`, que fica fora dos previstos. Na variante agregada, a main já podia dizer “nenhuma célula missing” com `missing` fora dos previstos. A correção muda dica/hash. `x_5_causas_na_main.txt:39–43,60–90` · `app/escala/utils.py:1329–1340` · `app/folha/causas.py:156–172` · `app/folha/tests/test_causas.py:890–904` |
| **4. “1 de 2 sem batida”** | **Bloqueia.** As duas parciais ficavam fora na main. A aprovação e a lavra produzem uma parcial furada e outra dispensada, ambas sem batida. A obra reutiliza a frase com um numerador que conta apenas dias **com furo** e sem sinais. Vale também para `dias_trocados`. Corrigir o recorte muda dica/hash. `x_5_causas_na_main.txt:39–43,100–108` · `app/escala/utils.py:1352–1378` · `app/folha/causas.py:64–85,175–184` |
| **5. Órfã vira trabalho em folga** | **Bloqueia quando a parcial abre o ramo. Fila no legado sem parcial.** A batida avulsa tem produtor e pode ter zero realizado lavrado. Com furo comum e sem precedência superior, a main já publica a mesma acusação. Com furo só da parcial, a obra abre esse caminho. A inferência é estrutural, do leitor mensal. A sobra é dado de BATIDA. Corrigir a causa também muda pílula e tipo no Retrato. `app/ponto/registro_batida.py:221–229` · `app/escala/utils.py:1961–1983,2198–2218` · `x_5_causas_na_main.txt:93–108` · `app/folha/causas.py:175–184` · `app/folha/retrato_folha.py:267–291,416–427` · `app/docs/LEIS.md:124` |

O POST de recálculo chega à grade mensal, ao classificador e ao JSON gravado. Lista e lote leem causa e dica. O Retrato lê a causa para tipar linhas já retidas. Minutos, valores, retenção e TXT têm entradas próprias. O pior efeito comum é mudar o **hash do gravado**, inclusive em exportada fora da guarda. A Pauta DP compara campos que excluem esse JSON. Ocorrência em produção [nao verificado]. `app/ponto/views.py:1250–1276` · `app/ponto/services/fechamento.py:39–53,613–624,1259–1260,1292–1331,1413` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:416–427` · `app/folha/export.py:838–855,1093–1098` · `app/ponto/portas/regen_exportada.py:56–90` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

Pelo PRINCÍPIO, fica em **fila** a ata montada sem `minutos_realizados`: o escritor atual sempre preenche o campo e produtor histórico dessa forma [nao verificado]. Retirar o insumo do juiz em memória também fica em fila, pois o leitor o entrega em todo dia que entra em previstos. A folga de template tem produtor. A lacuna é o RED que injeta `trabalha=False`. `CLAUDE.md:162–170` · `app/ponto/services/cartorio.py:773–775` · `app/escala/services/leitor_celula.py:527–567` · `app/ponto/portas/celula.py:1038–1044` · `app/folha/tests/test_causas.py:607–638`

**Entrega.** A cópia já conta uma vez cada dia elegível de parcial com furo lavrado, separa CADASTRO e exclui folga pelo juiz. O alvo registrado é **23 dias omitidos entre 52 previstos, 11–22 colaboradores**. A sonda anterior registrou **8 dias com troca de palavra**. O trecho de `x_8` termina antes do resultado mensal e a recuperação dos 23 pela c7 em produção [nao verificado]. A c7 relata **9.520** comparações sem parcial com JSON idêntico e **34** testes em memória. `x_7_linha_backlog.md:1` · `x_4_lei.md:21–23` · `x_8_medida.txt:40` · `x_1_laudo_c7.md:15–20` · `app/folha/causas.py:41–54`

| Opção | Diff estimado e efeito |
|---|---|
| **a. Frase a frase** | Pequeno e espalhado. Preserva a dica detalhada. Fecha 1–4 e a frase do 5, com a pílula `dias trocados` ainda sem lastro. Mantém os cruzamentos de precedência da c6d. `app/folha/causas.py:92–184` |
| **b. Contagens e precedência única** | Médio, concentrado no classificador. Fecha 1–5 no misto. Troca os selos de redação e as pílulas inferidas de `falta`/`dias trocados`. A dica perde a prosa da régua, casadas, dispensas, pendências e a explicação dos 240 minutos. Os 240 continuam como prova pela ata. Atende ao MENOS-E-MAIS ao reaproveitar os fatos lavrados e retirar conclusões por ramo. `CLAUDE.md:175–179` · `app/folha/causas.py:55–184` · `app/folha/tests/test_causas.py:640–686` |
| **c. Só contagem e frase fixa** | Menor, com ajuste de tela se o subtotal precisar aparecer sob `sem_furo`. Elimina as frases de 2–5, deixa a inferência da pílula do 5 se conservar a causa e mantém 1 aberto. Reabre a perda de órfã e sem ata da c6d e a incoerência de `sem_furo` se reaproveitar a causa legada com contador positivo. `x_2_laudo_c6d.md:6–7` · `x_4_lei.md:21–23` · `app/templates/ponto/_fech_linha.html:29–32` |

**DECISÕES da próxima volta**

1. **Universo e compatibilidade.** `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Selecionar pelo juiz e conservar a saída da main byte a byte sem parcial elegível. **RED:** pela geração do template, aprovar parcial em folga junto de cinco comuns furados e exigir JSON legado `5/5`, `adesao_zero`. **Mutante:** retirar o juiz da seleção. `app/folha/causas.py:41–54` · `app/folha/tests/test_causas.py:607–638`
2. **Uma evidência no misto.** Mesmos arquivos. Texto único **E**: `Previstos P | Previstos com furo de batida F (parciais com período FP) | Dias do vínculo sem apuração A (previstos AP) | Dias do vínculo com órfã O | CADASTRO C parciais sem período (CA com marco apagado)`. Contar dias sem célula ou ata em **A**, com o subconjunto previsto em **AP**. **RED:** pela lavra e pelo leitor, cruzar parcial dispensada, CADASTRO apagado, trabalho sem ata e órfã em folga. Exigir `3/0`, `indeterminado`, `AP=1`, `O=1`, `C=CA=1`. **Mutante:** omitir `O` quando `CA>0`. `app/escala/services/leitor_celula.py:517–567` · `app/folha/causas.py:81–106,149–155`
3. **Limite do pouso.** `app/ponto/services/fechamento.py` e `app/folha/tests/test_causas.py`. Restringir a nova projeção gravada às competências abertas, usando a detecção de exportadas existente. **RED:** recálculo de exportada fora da guarda com parcial elegível e demais entradas fixas conserva JSON e hash. **Mutante:** gravar a projeção nova também nessa exportada. `CLAUDE.md:189–192` · `app/ponto/services/fechamento.py:728–749,1323–1328,1413` · `app/ponto/portas/regen_exportada.py:56–74`

A tabela da decisão 2 é de **primeira condição satisfeita**. A régua usa os seis mapeamentos existentes. `app/folha/causas.py:13–20,122–184`

| Causa | Condição | Texto |
|---|---|---|
| Legada | Grade ausente, isenção ou janela sem parcial elegível | Main byte a byte |
| `sem_previsao_escala` / `sem_escala` | Previstos sem duração nem marcos e `AP=0`, com / sem órfã | E |
| `DA_REGUA[classe]` | Classe reconhecida no vínculo de referência | E |
| `adesao_zero` | Todos os previstos com furo, sem casada, órfã, pendência ou realizado positivo nesses dias, sem órfã na janela e sem fase parcial | E |
| `escala_fase_nao_declarada` | Fase lavrada em previsto e há furo ou fase na parcial | E |
| `indeterminado` | `F=0` e `CA>0` ou `AP>0` | E |
| `orfa_isolada` | `F=0` e uma ou duas datas com órfã | E |
| `sem_furo` | `F=O=0` e realizado positivo lavrado | E no JSON, traço na lista |
| `indeterminado` | Demais casos, inclusive furo com órfã em folga | E |

**DECIDIDO PELA LEI 7b e L-061/L-088/L-099 — REDESENHAR a montagem mensal da janela com parcial | contestável.** `CLAUDE.md:162–179,218–221` · `app/docs/LEIS.md:97,122–124`

## 14/12 03:52 · sessao fdcd9092ade4 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o RED-CERTO no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:288

As quatro corridas conferem o estado persistido e a resposta antes de validar a ordem da trava. A espera continua sendo comprovada pelo `pg_blocking_pids`. A entrega altera apenas o teste e o patch 07. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:90) · [Patch 07](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:5) [nao verificado]

**Primeira queda prevista com a main `034d5cce2`** [nao verificado]

- `test_aprovacao_ganha_do_lote` cai na comparação da decisão persistida. O lote sobrescreve a aprovação e seu autor com a rejeição do DP. [Teste:252](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:252) [nao verificado]
- `test_lote_ganha_da_aprovacao_antes_de_gravar` cai na consulta da batida de saída. A aprovação cria a batida enquanto o lote está pausado, e a gravação do lote deixa a batida órfã. [Teste:271](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271) [nao verificado]
- `test_dst_ganha_do_lote_com_descricao_relida` cai na comparação da descrição. O lote grava a descrição que leu antes de o DST acrescentar o motivo da rejeição automática. [Teste:288](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:288) [nao verificado]
- `test_lote_recusa_troca_de_dono_entre_leitura_e_trava` cai na comparação da linha inteira. A gravação do lote repõe o dono antigo. [Teste:312](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:312) [nao verificado]
- `test_avisos_so_saem_no_commit_real` ainda cai no `assert_not_called` do push. A main envia o aviso antes do commit externo. [Teste:378](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:378) [nao verificado]

**Mutante 07.** O patch grava todos os campos concretos exceto a PK apenas na rejeição do DP. `motivo_rejeicao` continua em `update_fields`, preservando a condição do savepoint no sinal. Em `test_avisos_so_saem_no_commit_real`, um savepoint libera a trava da leitura para a segunda conexão editar `saida_informada` antes da gravação. A comparação após o commit derruba o mutante se ele repuser a saída antiga. [Patch:9](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:9) · [Sinal:202](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/signals.py:202) · [Teste:366](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:366) · [Asserção:380](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:380) [nao verificado]

A sintaxe Python, o `git diff --check` e a aplicabilidade do patch passaram nas checagens locais. Execução da suíte, quedas na main e morte do mutante em PostgreSQL [nao verificado]. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1) · [Patch](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:1) [nao verificado]

## 14/12 03:47 · sessao 98fea2989b8b · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir a evidência mensal e repetir os REDs pelo leitor | onde: app/folha/causas.py:149

**BLOQUEIA**

1. **CADASTRO ainda encobre a órfã.** Parcial dispensada, parcial sem período com marco apagado, trabalho sem ata e órfã em folga dão **3 previstos, 0 furos, `indeterminado`**. A frase informa a ata ausente e o CADASTRO, mas perde a órfã. Dá para preservar a precedência do CADASTRO e publicar os dois fatos exigidos. `app/folha/causas.py:92–106,149–155`
2. **O zero extrapola a apuração.** Parcial dispensada, data `sem_celula` e folga sem ata ainda dão “Zero minuto realizado lavrado na janela”. A guarda olha `prev`, enquanto a soma usa `uteis`, onde o leitor preenche zero nessas datas. `app/escala/services/leitor_celula.py:517–527,549–559` · `app/folha/causas.py:41–50,92,152–167`
3. **“Nenhuma falta” contradiz falta aprovada.** Parcial dispensada, órfã em folga e dia lavrado como `falta` dão `orfa_isolada` com essa afirmação. O produtor distingue falta decidida de furo, e o classificador exclui `falta` de `prev`. “Nenhuma célula missing” também omite o recorte dos previstos, como mostra a variante com ausência agregada e marco apagado. `app/escala/utils.py:1329–1340` · `app/folha/causas.py:41–54,156–172` · `app/folha/tests/test_causas.py:890`
4. **O numerador de “sem batida” omite o recorte do furo.** Com uma parcial furada e outra totalmente dispensada, ambas sem batida, sai “1 de 2 dia(s) previsto(s) sem batida”. O **1** conta o dia **com furo e sem batida**. O mesmo recorte falta em `dias_trocados`. `app/folha/causas.py:64–85,177–184`
5. **Órfã em folga vira trabalho sem prova.** Uma batida avulsa em folga, com zero realizado lavrado, já produz “1 dia trabalhado em folga”. A condição e o comentário afirmam mais do que a ata demonstra. `app/escala/utils.py:1961–1983,2198–2218` · `app/folha/causas.py:177–182`

**Conferência**

- O item 2 da c6d passou com uma ponta pendente e duas órfãs, salvo a variante 1 acima. O item 3 passou também sob a régua e com duas parciais em CADASTRO, só uma apagada. A nova frase de `sem_escala` e `sem_previsao_escala` descreve os previstos da grade. Todo dia de `prev` traz o insumo pelo produtor mensal. Retirá-lo em memória deu `KeyError`, que o fechamento converteria em `None`. `app/folha/causas.py:92–106,122–155` · `app/escala/services/leitor_celula.py:517–567` · `app/ponto/services/fechamento.py:1323–1328`
- Da c6 à c7, `orfa_isolada` passa a `indeterminado` no cruzamento com dia sem ata. Sem marcos nem duração, `sem_escala` e `sem_previsao_escala` também podem ceder a `indeterminado` ou ao veredito da régua/fase. Lista e lote mudam a pílula, o Retrato muda o tipo de linhas já retidas por `furo_espelho`, e o hash lê o JSON inteiro. `app/folha/causas.py:122–161` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:267–291,416–427,1171–1174,1254` · `app/ponto/portas/regen_exportada.py:56–74`
- Sem parcial elegível, **9.520** comparações em memória deram JSON idêntico à main reconstruída do diff. Minutos, valores, retenção e TXT seguem por entradas próprias. `app/folha/causas.py:41–184` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:802–850,1093–1098`

**FILA**

- Seguem o JSON de exportada com trilha, a ata antiga sem `minutos_realizados` e a geração da folga pelo template fora do RED. `app/ponto/services/fechamento.py:1326,1413` · `app/ponto/portas/regen_exportada.py:284–313` · `app/escala/services/leitor_celula.py:554` · `app/folha/tests/test_causas.py:493–574`
- Nos **34 testes em memória**, os quatro reescritos morreram pelo alvo: `c3h_r` retirou o subtotal, `c6_10_r` retirou a guarda, `m07_r` retirou a prioridade do CADASTRO e `m08_r` restaurou `realizado_zero` com ponta pendente. Sobreviveram dois mutantes adicionais: contar presença em vez de quantidade de dias sem ata e omitir esse fato só na saída da régua. Os patches antigos, a suíte Django/PostgreSQL e a incidência em produção ficam [nao verificado]. `app/folha/causas.py:92–106,134–170` · `app/folha/tests/test_causas.py:143–153,220–306`

## 14/12 03:46 · sessao c8ff49a9dfdb · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a inversão de travas do lote e fazer o RED medir a perda da descrição | onde: app/ponto/services/regularizacao.py:104

### BLOQUEIO

- **B1 — Ciclo novo com o lote, em porta de produção.** O lote segura **Colaborador → Disputas → Chamados** e espera a **Justificativa**. A regularização de retorno grava a mesma **Justificativa** dentro de um `atomic` e, pelo receiver, pode pedir **Empresa → Colaborador**. Há ciclo em dia com célula apta a julgamento. Na main, o `UPDATE` do lote em autocommit liberava a linha antes do receiver, e o lote não chegava ao `UPDATE` segurando o colaborador. O efeito demonstrável é o aborto do item ou do julgamento que perder o deadlock. Ocorrência em produção, dinheiro errado, exportada alterada e corrupção silenciosa por esse ciclo [nao verificado]. `app/docs/BACKLOG.md:2488` · `app/ponto/services/justificativa.py:348` · `app/ponto/views.py:3464` · `app/ponto/services/regularizacao.py:87` · `app/ponto/services/regularizacao.py:104` · `app/ponto/signals.py:203` · `app/ponto/services/cartorio.py:1064` · `app/ponto/services/cartorio.py:1090`
- **B2 — O RED exigido pelo corte falha antes de medir a descrição.** Em `test_dst_ganha_do_lote_com_descricao_relida`, a main pode esperar no `UPDATE` da justificativa. O helper exige que a espera seja no `FOR NO KEY UPDATE` do colaborador e falha antes da comparação da descrição, do carimbo e do autor. O mutante 02 chega à asserção de estado porque conserva a trava do colaborador. É lacuna do selo, sem escrita em produção. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:213` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271` · `x_red.txt:3` · `x_red.txt:5`

### FILA

- **F1 — Escritores legados ainda podem desfazer decisões.** O POST do app lê `pendente` e faz `save()` integral, podendo repor silenciosamente a versão que leu antes da decisão. Admin edita a linha, retorno e triagem podem repor `pendente`, materialização pode aprovar uma terminal, e batida web/sincronizada ainda têm rejeições próprias com leitura anterior ao `save`. São portas de produção preexistentes. Dinheiro errado e alteração de exportada por essas corridas [nao verificado]. `app/api/views.py:1950` · `app/ponto/admin.py:18` · `app/ponto/services/regularizacao.py:100` · `app/ponto/services/triagem_batida.py:263` · `app/ponto/services/triagem_batida.py:602` · `app/ponto/services/entrada_sincronizada.py:42` · `app/ponto/services/justificativa.py:525` · `app/ponto/services/justificativa.py:561`
- **F2 — Efeito novo na rejeição avulsa.** A avulsa passou a recusar troca de dono e a preservar a decisão quando o julgamento falha dentro do savepoint. O compartilhamento do escritor atende K2. Esse efeito adicional alcança uma porta real, com dano financeiro, de exportada ou de integridade [nao verificado]. `app/ponto/urls.py:43` · `app/ponto/services/justificativa.py:357` · `app/ponto/services/justificativa.py:461` · `app/ponto/signals.py:202`
- **F3 — Selos de forma.** O 01 morre pela presença do `FOR UPDATE`. O 07 exige os cinco `update_fields`, mas o patch também muda a automática e desativa a condição do savepoint no DP. As quedas do 07, portanto, medem mais de um efeito. O 10 mede persistência no mutante, enquanto o RED da main exige `in_atomic_block`. São limitações de teste, sem produtor de dano em produção. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:424` · `app/ponto/signals.py:202` · `x_mutantes.txt:66` · `x_red.txt:10`

### Respostas 1–9

1. **Decisão e edição.** O lote respeita aprovação e auto-rejeição DST já gravadas. Relê `pendente` sob trava, preserva a descrição editada e recusa a troca de dono detectada na releitura. Uma edição do mesmo dono pode mudar o conteúdo que o DP tinha visto, pois a porta confere dono e estado, sem conferir versão. O caminho que ainda pisa na decisão é o escritor legado de F1. `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:348` · `app/api/views.py:1950`

2. **Campos e leitores.**

   | Campos | Quem escreve e quem lê |
   |---|---|
   | `status` | Criação web/app/cron põe pendente. DP aprova, materializa ou rejeita. DST e batida rejeitam. Admin, retorno e triagem também escrevem. Fila, histórico e portas de decisão leem o estado. Folha e grade usam especificamente `aprovada` como abono. `app/ponto/views.py:1715` · `app/api/views.py:1960` · `app/ponto/management/commands/processar_alertas_turno.py:394` · `app/ponto/views.py:1788` · `app/api/views.py:2045` · `app/ponto/services/fechamento.py:871` · `app/escala/utils.py:1319` |
   | `aprovada_por`, `aprovada_em`, `motivo_rejeicao` | Aprovações e materialização carimbam autor/hora. Rejeições do DP também carimbam e escrevem motivo. O painel lê autor/hora como **decisão**. Cartório lê a hora como fato novo, e histórico e follow-up leem o motivo. Na automática, o motivo entra na descrição e os carimbos ficam como estavam. `app/ponto/views.py:1875` · `app/ponto/services/justificativa.py:232` · `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:561` · `app/templates/ponto/partials/painel_justificativa.html:29` · `app/ponto/services/cartorio.py:413` · `app/chamados/utils.py:13` |
   | `descricao`, `atualizado_em` | Web, app, cron, retorno, triagem e admin escrevem descrição. DST e batida anexam o motivo automático. Painel e API exibem o texto. `auto_now` acompanha os saves integrais e os parciais que incluem o campo. A fila usa o horário no contador de decididas hoje, enquanto o cartório o lê como fato novo. A auto-rejeição DST continua fora desse contador por si só. `app/ponto/views.py:1705` · `app/api/views.py:1955` · `app/ponto/services/justificativa.py:371` · `app/ponto/models.py:184` · `app/ponto/views.py:1817` · `app/ponto/services/cartorio.py:413` |
   | `data_turno`, `colaborador` | Web/app/cron/retorno/triagem preenchem na criação e o admin pode editar. Fila, API, cartório e folha leem dono/dia. A trava lê também `chamado_origem`; o aviso usa o colaborador da linha decidida. `app/ponto/views.py:1715` · `app/api/views.py:1960` · `app/ponto/admin.py:18` · `app/ponto/services/justificativa.py:136` · `app/ponto/signals.py:203` · `app/ponto/services/fechamento.py:871` |

   O save integral anterior regravava descrição, dono, data, tipo, saída informada, batidas e origem. São campos com leitores, mas a rejeição do DP não lhes atribuía valores novos. A escrita parcial conserva os cinco campos da decisão, inclusive `atualizado_em`. `app/ponto/models.py:140` · `app/ponto/models.py:171` · `app/ponto/services/justificativa.py:336` · `app/ponto/services/justificativa.py:535`

3. **Ordem e duração.** Aprovações, lote e DST canônico seguem Colaborador → Disputas → Chamados → Justificativa. O POST web de justificativa pega o dono primeiro. O risco `Justificativa → cartório → Colaborador` vale para retorno e para edição do admin quando o save mantém a linha travada. No POST de justificativas do app, o save integral é o risco demonstrado. Cron de alerta cria ou reutiliza a linha e vincula depois. Outro ciclo específico com cron ou batida [nao verificado]. O lote segura travas por item até o commit externo, incluindo o julgamento síncrono. Os avisos do lote ficam depois da liberação. Duração em produção [nao verificado]. `app/chamados/models.py:3201` · `app/ponto/services/justificativa.py:167` · `app/ponto/services/justificativa.py:377` · `app/ponto/views.py:1637` · `app/api/views.py:1958` · `app/ponto/management/commands/processar_alertas_turno.py:394` · `app/ponto/views.py:1983`

4. **Savepoint.** Entra no `post_save` da rejeição parcial do DP, lote e avulsa, se já houver transação e o cartório não estiver julgando. Aprovação, automática, save integral do admin/API, Batida e Ausência seguem sem esse savepoint. A proteção é necessária para o SQL do lote. O cartório já tem `atomic` próprios, mas a primeira leitura de `CelulaDia` vem antes deles. Também pode adiar a lavra em `on_commit` e agendar recálculo mensal pela célula. Rollback do savepoint descarta callbacks registrados nele. O lote ganhou leituras de trava e comandos de savepoint. Os ramos de Batida/Ausência seguem sem SQL adicional introduzido pelo receiver. Teto medido [nao verificado]. `app/ponto/signals.py:97` · `app/ponto/signals.py:167` · `app/ponto/signals.py:198` · `app/ponto/services/cartorio.py:2418` · `app/ponto/services/cartorio.py:2435` · `app/ponto/services/cartorio.py:2492` · `app/ponto/services/fechamento.py:2211` · `app/chamados/services/trava_do_colaborador.py:19`

5. **Falha e avisos.** Exceção que sai do `atomic` desfaz o item, preserva os anteriores e deixa o lote seguir. O DP vê contagem e último erro, com `aviso` se houve sucesso parcial e `erro` se nenhum item foi rejeitado. SQL engolido no savepoint desfaz o julgamento e mantém a rejeição, com erro registrado e sucesso para o DP. Cada PK aceito agenda uma tentativa de Web Push e FCM depois do commit, com o mesmo título, corpo e tipo da main. Agora uma exceção no Web Push permite tentar FCM. Entrega ao aparelho [nao verificado]. `app/ponto/services/justificativa.py:348` · `app/ponto/signals.py:102` · `app/core/observ.py:86` · `app/ponto/views.py:1937` · `app/ponto/views.py:1975`

6. **Testes e mutantes.** Além de B2 e F3, na main os REDs de aprovação também passam primeiro pelo selo de ordem. Troca de dono, repetido, decidida/inexistente/inválida, commit, falha por canal e erro no segundo item têm asserções de efeito. Os mutantes **02** ferem estado/descrição, **03** ordem, **04** a linha após troca de dono, **05** o primeiro commit antes do segundo item, **06** o aviso antes do commit, **08** a deduplicação, **09** a classificação e **10** a persistência após SQL. O anexo informa 500 testes verdes na candidata, nove falhas esperadas e os dez mutantes vermelhos. Tracebacks e cobertura da suíte inteira do repositório [nao verificado]. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:213` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:285` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:307` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:339` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:370` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:429` · `x_red.txt:2`

7. **Escritor e nomes.** Há um escritor para as três portas do recorte e o mesmo juiz do dia. O `exists()` só separa inexistente de decidida. A função pública preserva o retorno de PKs usado por chamadores e por teste. A privada entrega também o dono ao lote. A lápide continua verdadeira para o fecho DST, e seria falsa se lida como exclusividade sobre toda rejeição automática, dadas as duas portas legadas de batida. `app/ponto/services/justificativa.py:112` · `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:353` · `app/ponto/tests/test_justificativa_encerra_origem.py:530` · `app/chamados/reconciliador.py:657` · `app/ponto/services/triagem_batida.py:602` · `app/ponto/services/entrada_sincronizada.py:42`

8. **Corte.** O diff fornecido limita produção a três arquivos. Admin, API, cron, repasse e FCM do repasse ficaram fora. Os concorrentes mantidos no teste são a aprovação avulsa e o escritor DST, com duas conexões e cartório simulado nas corridas. A extensão à avulsa está em F2 e o RED semântico que falta está em B2. Identidade Git da cópia, diff independente contra a base e aplicação dos arquivos em `logs/` [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:48` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:124` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271`

9. **Folha e exportada.** A rejeição `pendente → rejeitada` mantém o conjunto de abonos, que lê `aprovada`. A célula pode mudar pelo cartório e agendar recálculo. O lote agora entra com o dono travado e pode adiar lavras que exigem Empresa, inclusive a ata sem par. O TXT lê a célula para retenção, então o instante da lavra importa. A guarda de competência entregue continua no recálculo. Alteração de rubrica, previsto ou competência já exportada causada pela obra [nao verificado]. `app/ponto/services/fechamento.py:871` · `app/ponto/portas/celula.py:1133` · `app/ponto/services/cartorio.py:2426` · `app/ponto/services/cartorio.py:1735` · `app/folha/export.py:1311` · `app/ponto/services/fechamento.py:1079`

## 14/12 03:39 · sessao 18628fc94f63 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os 11 REDs e os mutantes em Django/Postgres, com revisão do opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109

A única alteração de produção recria a pasta do `NOVO` no momento da publicação. Passei os 43 testes da CATRACA em memória e os dois testes do carimbo sem banco. A sonda isolada do TXT confirmou os bytes e o hash com a pasta ausente. Os 11 REDs em Django/Postgres e a morte dos mutantes do x_A nessas portas ficam [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/core/tests/test_medida_turno_do_par.py:566` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68`

| Queda | Causa e correção |
|---|---|
| **Troca 12x36 → Comercial · montagem** | A célula editada de D+1 ainda nomeava o vínculo encerrado. O juiz devolvia dia sem dono e a borda ficava sem o vínculo Comercial. A troca pela tela regenera células de origem `gerada`; o teste agora passa por esse caminho e confere geradora, DNA e os **480 min previstos** antes de cobrar **9 h + 4 h = 13 h**, com e sem feriado. A sonda isolada confirmou as duas respostas do juiz de vínculo. Uma célula editada real também é preservada pela porta. `app/escala/alimentacao.py:287` · `app/ponto/portas/celula.py:345` · `app/ponto/services/fechamento.py:398` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:86` |
| **Gestão do Comercial pago · montagem** | O 12x36 elegível fornecia a ponta pela publicação da HE. No Comercial, a grade precisava da ata com a saída de **12h30**, e o lote de batidas por `bulk_create` deixava essa ata ausente. O teste agora lavra a ata pelo cartório em competência aberta, confere os **30 min** e então paga e baixa o limite para 20. O controle do 12x36 pago fica em uma transação revertida antes de montar o Comercial. `app/ponto/services/espelho.py:729` · `app/escala/services/leitor_celula.py:541` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:281` |
| **Pauta com respostas a mais · montagem** | A troca do lote apagava batidas depois de recriar as células. A exclusão aciona o cartório, e a lavra da ata pode disparar um recálculo com insumos intermediários. O teste agora acrescenta o novo par de uma vez e cobra zero respostas antes do POST, uma após a mudança e a mesma resposta após repetir. O número exato de recálculos intermediários no x_9 fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:49` · `app/ponto/signals.py:165` · `app/ponto/portas/celula.py:1124` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:153` |
| **`regerar_txt` · produção e montagem** | O helper de teste restaurava `PASTA` antes do commit externo. O callback então podia encontrar o diretório ausente. A publicação agora cria o diretório antes do temporário e mantém a substituição atômica. O teste mantém `PASTA` até o commit, remove o diretório antes do callback e confere um `NOVO` com o hash do registro. O teste B6 continua cobrando recuperação no retry e zero registros, arquivos, aprovações e trilhas na recusa final. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/folha/management/commands/regerar_txt_dominio.py:103` · `app/folha/tests/test_porta_do_export.py:1078` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327` |
| **CATRACA · registro** | `apurar_por_fatia` passou de **2 para 3 ocorrências B1**. A terceira extrai o dia inicial do envelope de carga elegível. O total permanece em **55 funções de derivação**, com **110 ocorrências**. Voltar o registro a 2 em memória fez a asserção falhar. `app/ponto/services/fechamento.py:451` · `app/core/tests/test_medida_turno_do_par.py:30` · `app/core/tests/test_medida_turno_do_par.py:314` |

Na revisão das duas classes novas, corrigi os pontos compartilhados pelas quedas seguintes. O espelho recebe `agora` do relógio congelado e recorta a janela pedida. O controle Comercial grava **18h–22h** antes de salvar a mudança de tipo. B1 e B6 reaproveitam a empresa já criada, e B1 atualiza as células que a extensão da vigência pode ter gerado. O dublê sem banco fornece o parser real `partes_da_linha` e declara o conjunto vazio de elegíveis, cobrindo também a leitura que viria logo após o import. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:43` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:139` · `app/folha/tests/test_porta_do_export.py:905` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:182` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:38`

**RED-CERTO.** Os hunks do x_A continuam aplicáveis. A1 retira o dia extra do envelope. A2 volta a pedir ao juiz Comercial o fecho da véspera. A3 restaura o marco bruto do C9. A4 volta a ler o estado financeiro no rótulo. A5 amplia o veto ao `None` legado. `app/ponto/janelas.py:21` · `app/ponto/services/fechamento.py:425` · `app/ponto/motor_calculo_v2.py:2146` · `app/ponto/services/espelho.py:949` · `app/ponto/services/fechamento.py:481`

B1 só detecta falta de publicação quando a coleção está vazia. B2 pula a comparação das rubricas. B3 permite apagar a última prova do lote. B4 veta foto ou revogação legada só pelo marco. B5 deduplica só pela chave. B6 sai por entrega antes de recuperar o arquivo. `app/folha/porta_export.py:389` · `app/folha/views.py:236` · `app/holerite/views.py:1198` · `app/ponto/services/he_pendente_lavrado.py:234` · `app/ponto/portas/he.py:551` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:85` · `app/folha/management/commands/regerar_txt_dominio.py:103`

O mutante complementar de B6 retira a criação da pasta. Na sonda isolada, ele reproduziu `FileNotFoundError` e deixou zero arquivos. O RED pela transação Django fica [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/folha/tests/test_porta_do_export.py:1084`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -19,4 +19,3 @@
 def _publicar_novo(caminho, conteudo):
-    caminho.parent.mkdir(parents=True, exist_ok=True)
     temporario = None
     try:
```

## 14/12 03:36 · sessao 6e0ee52285e6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code rodar os dois selos e mutantes na pista | onde: app/ponto/tests/test_s3_leitor_nao_chama_motor.py:139, app/ponto/tests/test_revisar_par_relampago.py:311

**S3.** O censo acusava a chamada nova a `autoridade_do_periodo`. O serviço extrai apenas `p.c9`, com o estado e a geometria do par. O comando mede e grava o retrato. No request, a lista lê `ultimo_lavrado`. Cadastrei o serviço em `FORA_PORQUE_NAO_LEEM_DINHEIRO` como escritor de retrato C9. O selo continua cobrando que a chamada exista e que a exceção cite a linha que a justifica. `app/ponto/services/teto_na_lista.py:92`, `app/ponto/management/commands/lavrar_teto_do_dia.py:28`, `app/ponto/management/commands/lavrar_teto_do_dia.py:34`, `app/escala/services/cadastro_realidade.py:434`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:139`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:278`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:343`.

Os quatro casos S3 passaram em um ensaio com `unittest.TestCase` no lugar da classe-base Django. Remover a entrada em memória reproduziu o RED do anexo, com `['ponto/services/teto_na_lista.py']` na lista de chamadas novas. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:245`.

```diff
--- a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
+++ b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
@@ -139,3 +139 @@
-    'ponto/services/teto_na_lista.py':
-        'ponto/services/teto_na_lista.py:92 -- extrai apenas p.c9, com estado e geometria do par, sem rubrica',
 }
```

**C13.** `ExportacaoDominio.registrar` passou a adquirir a trava da empresa. O SQL dessa trava reentrava no interceptador enquanto `entregas` ainda estava vazia. A marcação agora ocorre antes de chamar o registrador real, no mesmo ponto, antes de executar a trava da revisão. As asserções continuam exigindo uma única entrega, a recusa por competência entregue e nenhuma trilha. Nos outros interceptadores, os dois capturadores só registram SQL, e os que disparam ações já marcam a execução antes da chamada. `app/folha/models.py:186`, `app/folha/porta_export.py:1535`, `app/ponto/tests/test_revisar_par_relampago.py:320`, `app/ponto/tests/test_revisar_par_relampago.py:328`, `app/ponto/tests/test_revisar_par_relampago.py:340`, `app/ponto/tests/test_revisar_par_relampago.py:448`, `app/ponto/tests/test_revisar_par_relampago.py:473`, `app/ponto/tests/test_revisar_par_relampago.py:859`.

O mutante abaixo remove a trava que dispara a entrega no teste. Na simulação em memória, ele derrubou a asserção `Competência entregue`. Apagar a marcação antecipada também reproduziu a recursão na simulação. `app/ponto/services/par_relampago_na_lista.py:183`, `app/ponto/tests/test_revisar_par_relampago.py:322`, `app/ponto/tests/test_revisar_par_relampago.py:328`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -182,5 +182,3 @@
     with transaction.atomic(savepoint=False):
-        for empresa_id in sorted(empresa_ids):
-            travar_entrega(empresa_id)
         PerguntaDisputa.trava_na_ordem(colab_id)
         return list(Batida.objects.select_for_update().filter(
```

Execução dos selos e dos mutantes na suíte Django/PostgreSQL **[nao verificado]**. [nao verificado]

## 14/12 03:32 · sessao fd8608fd115f · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os selos e conferir os três mutantes, seguido da leitura do Opus | onde: bin/colher_rc.py:147

### Cura

- Removi o rearme de C após B devolvida sem entrega, incluindo a lista de motivos, a caminhada de elos, a hora do `DEVOLVIDO` e a adaptação do motivo na preparação. `colher_rc.py` caiu 58 linhas. C após B verde, C pelo laudo chamado pela sessão desde A e o rearme j14 da própria fase vencida passaram nos controles isolados. `bin/colher_rc.py:147` `bin/colher_rc.py:235` `bin/rc_sem_colher.py:353`
- A colheita grava em `SHA_PLANO` uma identidade que cobre os bytes e a versão de `r.md`, `r.md.id` e `r.rc`. A ACORDA toma o `flock` de `r.md.lock`, confere a identidade antes da reserva e repete a conferência imediatamente antes do GO. Uma divergência, ausência ou trava ocupada devolve a etapa à sessão por `laudo_invalido`. `bin/colher_rc.py:270` `bin/acorda.py:320` `bin/acorda.py:339` `bin/acorda.py:601` `bin/acorda.py:695` `bin/rc_sem_colher.py:428` `bin/codex_pergunta.sh:989`
- O leitor de `SHA_PLANO` aceita a linha legada. A espera e a colheita continuam usando o elo de origem para a devolução por prazo. A ACORDA exige a identidade para o GO de C. `bin/rc_sem_colher.py:310` `bin/rc_sem_colher.py:356` `bin/colher_rc.py:210` `bin/colher_rc.py:245` `bin/acorda.py:700`

### Casos existentes que passam a recusar

- `fase_c_apos_b_sem_entrega`, nas seis variantes, e `fase_c_na_pasta_de_b_vencida`. `bin/tests/test_colher_rc.sh:982` `bin/tests/test_colher_rc.sh:995`
- O controle de aceite de `recusa_prova_da_sessao_apos_b` e os controles de aceite de `recusa_c_sem_a_cadeia_de_b` passam a recusar. As asserções de motivo desses casos precisam acompanhar a retirada do caminho de recuperação. `bin/tests/test_colher_rc.sh:1009` `bin/tests/test_colher_rc.sh:1044`
- O controle B verde de `fase_c_pelo_veredito` precisa de um sidecar válido na fixture. O wrapper grava esse sidecar na entrega verde. `bin/tests/test_colher_rc.sh:865` `bin/codex_pergunta.sh:1186`

### Casos RED

- B devolvida em `75/LIMITE`, laudo verde posterior, direto e via TRAVA → `rc=2`, com PROXIMO, RELATO e trilha preservados. `bin/colher_rc.py:147` `bin/tests/test_colher_rc.sh:921`
- B devolvida em `rc_1`, laudo verde posterior, direto e via TRAVA → `rc=2`, com os três registros preservados. `bin/colher_rc.py:147` `bin/tests/test_colher_rc.sh:921`
- B devolvida por prazo sem GO, laudo verde posterior, direto e via TRAVA, incluindo entrega na pasta de B → `rc=2`, com os três registros preservados. `bin/colher_rc.py:157` `bin/colher_rc.py:245` `bin/tests/test_colher_rc.sh:995`
- B devolvida em `124`, laudo verde posterior, direto e via TRAVA → `rc=2`, com os três registros preservados. A base já recusou essa variante na sonda isolada. `bin/colher_rc.py:167` `bin/acorda.py:270`
- C armada com `r.rc=0`, laudo substituído por outro verde → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:339` `bin/acorda.py:703`
- C armada com `r.rc=0`, só o sidecar substituído → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:339` `bin/acorda.py:703`
- C armada com `r.rc=0`, recibo reescrito com `rc=0` e o mesmo mtime → `DEVOLVIDO laudo_invalido`, sem GO. Vale também quando a troca ocorre após a reserva. `bin/acorda.py:339` `bin/acorda.py:609` `bin/acorda.py:703`
- C armada com os três arquivos intactos, trava da resposta em poder de outro titular → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:320` `bin/acorda.py:695`
- C com linha antiga de `SHA_PLANO` → o leitor recupera o elo de origem e a passagem devolve `laudo_invalido`, sem GO. `bin/rc_sem_colher.py:356` `bin/acorda.py:700`

As sondas isoladas compararam a base, a cura e os três mutantes, com GO simulado. M1 reabriu `LIMITE` direto e via TRAVA, M2 deixou passar as trocas e a contenção, e M3 perdeu o elo legado. Os três patches passaram em `git apply --check`. Preservação dos três registros pela CLI nos novos casos, selos completos, certificação Code/Opus e cadeia real [nao verificado]. `bin/colher_rc.py:147` `bin/acorda.py:695` `bin/rc_sem_colher.py:356`

### Mutantes

**M1 — restaura o aceite após `LIMITE`.** `bin/colher_rc.py:151`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -151,6 +151,11 @@
         return
     if retorno is None:
         raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
+    if tipo == 'inteira' and retorno.motivo == 'LIMITE':
+        for (_, lanca, _), (prova, origem, _) in trilha.publicacoes.items():
+            if lanca == retorno.lanca and prova[:2] == (sha, retorno.publicacao):
+                retorno = trilha.devolvidos.get((pasta.name, origem), retorno)
+                break
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
         visitadas.add(retorno.publicacao)
```

**M2 — omite a trava e a comparação com a identidade gravada.** `bin/acorda.py:693`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -693,7 +693,7 @@
                     if plano is None or plano[2] != passo.sha or info.st_mtime != passo.publicado_em: [nao verificado]
                         continue
                     inteira = plano[3][0] == ('inteira', lanca)
-                    with (_trava_laudo(plano[0]) if inteira else nullcontext(True)) as travado:
+                    with nullcontext(True) as travado:
                         decisao = _passo(raiz, plano, ac.trilha.pares_lancados, passo.publicado_em) [nao verificado]
                         antes_go = None
                         if inteira:
@@ -701,8 +701,7 @@
                             elo = ac.trilha.publicacoes.get(chave)
 
                             def confere_laudo():
-                                if (travado and elo and elo[2] and _le_prova(decisao.prova) == elo[0]
-                                        and _identidade_laudo(plano[0]) == elo[2]):
+                                if elo and elo[2]:
                                     return True
                                 devolve(proximo.parent, Devolucao(rc_rel, passo.lanca, 'laudo_invalido', passo.publicado_em)) [nao verificado]
                                 return False
```

**M3 — torna a identidade obrigatória na leitura e perde a linha legada.** `bin/rc_sem_colher.py:358`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -358,7 +358,7 @@
                 prova, separador, origem = detalhe.partition(' origem=')
                 if separador:
                     identidade = AC._le_prova(prova)
-                    elo = re.fullmatch(r'([0-9]+(?:\.[0-9]+)?) trava=([a-f0-9]{64})(?: laudo=([a-f0-9]{64}))?', origem)
+                    elo = re.fullmatch(r'([0-9]+(?:\.[0-9]+)?) trava=([a-f0-9]{64}) laudo=([a-f0-9]{64})', origem)
                     if identidade is not None and elo is not None:
                         trilha.publicacoes[rc, lanca, elo[2]] = identidade, float(elo[1]), elo[3]
             elif evento == 'RESERVADO':
```

## 14/12 03:20 · sessao 84c067d687e2 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (REDUZIR ESCOPO) | proximo: retirar o rearme de C após B sem entrega e conferir o laudo até o GO | onde: bin/colher_rc.py:232

**Os três achados**

1. **Laudo de outra publicação — bloqueia.** A j16 reabriu o caminho que aceitava a recuperação na j11 e recusava na j13/j14. O defeito é da obra, na reabertura da j16. A verde → B devolvida → wrapper termina uma chamada de verificador da mesma obra e SHA, feita para outra publicação → sessão apresenta `r.rc=0` na colheita → C pode armar. O sidecar identifica a chamada, mas omite a publicação. O pior efeito é rodar C com a triagem de outra volta. O aceite com `fim` anterior e mtimes posteriores saiu em memória. Reprodução da sequência completa pela porta em produção [nao verificado]. `x_2_laudo_j14.md:2`, `x_1_laudo_j16.md:5`, `bin/codex_pergunta.sh:1192`, `bin/colher_rc.py:230`
2. **Troca entre colheita e GO — bloqueia.** A falha é da transição v2 da obra. A base já disparava por rc verde. Após a sessão armar C, outra chamada do wrapper no mesmo destino pode substituir `r.md` e `.id`, deixando `r.rc` intacto. No cron seguinte, a releitura do plano e do rc ainda permite o GO. O pior efeito é uma inteira verde seguida do verificador final armado sobre uma triagem invalidada. A troca foi reproduzida em memória. Corrida pela porta em produção [nao verificado]. `bin/acorda.py:81` (lado base de `x_7_diff_todo.txt`), `bin/codex_pergunta.sh:824`, `bin/codex_pergunta.sh:1110`, `bin/acorda.py:638`, `x_1_laudo_j16.md:6`
3. **B com timeout — fila para o rearme automático.** O `124` do wrapper é herdado. A lacuna é da lista de recuperação da j16. B recebe GO → wrapper vence → executor grava `124` → ACORDA devolve → laudo verde da sessão ainda recebe recusa, direta ou via TRAVA, nos casos em memória. O pior efeito é exigir que a sessão abra a inteira. A recusa fechada só bloqueia o pouso quando impede entrega obrigatória ou o PRONTO. `bin/codex_pergunta.sh:1099`, `bin/acorda.py:542`, `bin/colher_rc.py:24`, `x_1_laudo_j16.md:7`, `CLAUDE.md:162`, `app/docs/BACKLOG.md:2539`

A sonda traz **14 `LANCADO`**, o último em **05/12 às 21:32**, e **1 `124` de construtor em 196 marcadores**. `CODEX_RESULTADO` é emitido pelo construtor. Frequência de B, dos rearmes e das trocas [nao verificado]. `x_8_medidas.txt:2`, `x_8_medidas.txt:6`, `bin/codex_pergunta.sh:482`

**Até ir ao ar.** C roda bateria de host e inteira `pre-opus` sem recorte, com final Codex opcional em dupla elegível. Um C indevido pode gastar pista e produzir um verde intermediário. O rito ainda exige a leitura final aplicável, a inteira de pouso certificada na árvore final e B3 no merge. Para esta obra pétrea, exige Opus final completo e `APROVA-DIFF` antes de merge e deploy. Pelo rito, portanto, há outra leitura. `bin/acorda.py:197`, `bin/suite.sh:266`, `app/docs/BACKLOG.md:2539`, `CLAUDE.md:301`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `bin/disjuntor.py:2374`

**Menor mecanismo.** **(a)** Curar o ramo mantém os seis aceites de B1, mas exige ligar a nova chamada à publicação, fixar o laudo até o GO e tratar `124`. **(b)** Cortar o ramo faz os seis casos de B1 voltarem a recusar por decisão. A sessão confere o novo laudo, faz a triagem e abre a `pre-opus` por fora. Preserva a promessa do v2, inclusive C após B verde e a via em que a sessão é a pré-verificadora desde A. O rearme após **B já devolvida sem entrega** cresceu nas voltas. **(c)** Armar B nova com pasta própria também preserva o v2, mas gasta outra chamada e precisa provar o rearme quando o gatilho de A já foi consumido. Em (b) e (c), B2 e as recusas de recibo órfão, gatilho trocado e TRAVA antiga seguem exigíveis. `x_2_laudo_j14.md:2`, `x_4_contrato.md:2`, `app/docs/PROMPTS.md:3883`, `bin/colher_rc.py:223`, `bin/rc_sem_colher.py:436`, `bin/tests/test_colher_rc.sh:1212`

**Recorte.** A classificação de infra da volta pode pousar separada e já distinguir montagem ou base inválida de teste vermelho. O formato da cadeia, o juiz, a porta limpa e a colheita/espera precisam pousar juntos. Saem por inteiro o rearme excepcional e os quatro encurtamentos j6–j9 já cortados no laço anterior. A colheita aparece em cinco marcos, j3/j11/j13/j14/j16. Custo exato por parte, retirada integral dos deltas de teste, árvore de pouso e aceite em 2 h [nao verificado]. `bin/volta_intermediaria.sh:47`, `bin/suite_impacto.py:298`, `x_5_interface.md:2`, `x_3_laco_j11.md:3`, `x_3_laco_j11.md:23`, `x_6_recorte.txt:34`, `app/docs/BACKLOG.md:2539`

**DECIDIDO PELA LEI — REDUZIR ESCOPO, retirando o rearme após B sem entrega.** `CLAUDE.md:162`, `CLAUDE.md:175`, `CLAUDE.md:212`

- **Fechar a saída de B.** Codex em `bin/colher_rc.py`. Opus em `bin/tests/test_colher_rc.sh`. **RED:** `75/LIMITE`, `1`, prazo sem GO e `124` recusam C mesmo com laudo verde posterior, direto ou via TRAVA, preservando PROXIMO, RELATO e trilha. **Mutante:** restaurar o aceite após LIMITE. `bin/colher_rc.py:147`, `bin/colher_rc.py:298`, `bin/tests/test_colher_rc.sh:982`, `CLAUDE.md:274`, `CLAUDE.md:297`
- **Fixar a prova de C.** Codex em `bin/colher_rc.py`, `bin/rc_sem_colher.py` e `bin/acorda.py`. Opus em `bin/tests/test_colher_rc.sh` e `bin/tests/test_acorda.sh`. Gravar a identidade do laudo aceito na publicação existente e reconferir laudo, sidecar e recibo sob a trava de resposta até o GO. **RED:** trocar a resposta após armar C, mantendo `r.rc=0`, impede GO. **Mutante:** omitir a comparação com a identidade gravada. `bin/colher_rc.py:349`, `bin/acorda.py:638`, `bin/disjuntor.py:1586`, `app/docs/RELATO.md:5013`, `CLAUDE.md:297`
- **Separar a cura de infra para pouso próprio.** Codex em `bin/suite.sh`, `bin/suite_impacto.py`, `bin/volta_intermediaria.sh` e `bin/tests/test_volta_intermediaria_rc.sh`. **RED:** base inexistente pela porta da volta devolve `71`. **Mutante:** voltar a devolver `1` para essa base. `CLAUDE.md:279`, `bin/volta_intermediaria.sh:49`, `bin/tests/test_volta_intermediaria_rc.sh:78`

## 14/12 03:20 · sessao 3625731585f2 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os 11 REDs e mutantes, com revisão do opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45

As curas e os 11 testes estão na cópia. As sondas em memória reproduziram os dois desvios de cálculo e o do C9. Com as curas, a virada deu **1.740/0 min** e **1.500/240 min** com vão de 6 h. A troca deu **540/240 min**, com e sem feriado. O C9 publicou **240 min desde 08h**, com T **1.020**, N **420** e HE **0/0**. [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:100] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:141] [nao verificado]

Onze testes existentes de Gestão, revogação e ordem de travas passaram em memória com um dublê de `django.db`. Os 13 arquivos compilaram em memória. Os hunks abaixo conferem com a árvore entregue e compilam após a mutação. A extração automática dos diffs leu os arquivos inteiros. A execução Django dos novos REDs, dos mutantes e da matriz de acervo fica **[nao verificado]**. [app/ponto/tests/test_feriado_l097_c11.py:103] [app/ponto/tests/test_feriado_l097_c11.py:345] [app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15] [nao verificado]

| Decisão | Causa, cura e RED | Leitores |
|---|---|---|
| **A1** | A carga direita perdia a entrada do par anterior. A carga e o recorte elegíveis agora alcançam o par inteiro. O teste cobra **1.740/0**, **1.500/240** no vão de 6 h e cada par uma vez. [app/ponto/janelas.py:12] [app/ponto/services/fechamento.py:451] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45] | Folha e espelho. [app/ponto/services/fechamento.py:917] [app/ponto/services/espelho.py:1070] | [nao verificado]
| **A2** | O juízo Comercial da borda perdia o fecho anterior. Na saída do 12x36 elegível, os dois lados recebem o juízo da véspera. O teste pela tela cobra **540/240** em dia comum e feriado, **240** no Comercial sozinho e **240/240** nos controles da troca inversa e entre dois 12x36. [app/ponto/services/fechamento.py:425] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:100] | Folha e espelho consomem a composição por fatia. [app/ponto/services/fechamento.py:1049] [app/ponto/services/espelho.py:1218] | [nao verificado]
| **A3** | O marco bruto do C9 sobrescrevia o limite efetivo da base. O publicador conserva **08h**, base **780** e cauda **240** com janela de saída. O controle com a saída desativada cobra **300 desde 07h**. [app/ponto/motor_calculo_v2.py:2142] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:141] | A pendência publicada chega ao espelho e à Gestão. [app/ponto/services/espelho.py:729] [app/ponto/services/he_pendente_lavrado.py:99] | [nao verificado]
| **A4** | O estado financeiro da medida publicada podia aparecer como rótulo. O espelho agora consulta o leitor vigente também nesses dias. O teste cobra **30 min e `sem_decisao`** nas duas saídas após revogar. [app/ponto/services/espelho.py:946] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:167] | Espelho e Gestão leem a vigência da decisão. [app/ponto/services/gestao_he.py:69] [app/ponto/services/he_pendente_lavrado.py:99] | [nao verificado]
| **A5/B5** | O veto acumulava `None` do legado e a Pauta descartava conteúdo novo pela chave. O veto agora considera os dias da fatia elegível. A discussão recebe uma atualização quando mudam motivo, batidas ou escala. Os testes cobram **60 min de HE50** no legado, **8 h de HE100 preservadas** no elegível, o próximo colaborador gravado e nenhuma mensagem na repetição idêntica. [app/ponto/services/fechamento.py:482] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:68] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:125] | O POST e o comando da Pauta convergem na composição do fechamento. [app/ponto/views.py:1276] [app/ponto/services/fechamento.py:1050] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159] | [nao verificado]
| **A6** | A matriz existente cobre o recálculo legado da **08 entregue** e da **10 paga sem TXT**, a guarda da **09 entregue** e os vetos isolados por entrega ou pagamento em **11 e 12**. [app/ponto/tests/test_par_pelo_turno_acervo.py:145] [app/ponto/tests/test_par_pelo_turno_acervo.py:367] [app/ponto/tests/test_par_pelo_turno_acervo.py:423] [app/ponto/tests/test_par_pelo_turno_acervo.py:463] | Execução da matriz **[nao verificado]**. |
| **B1** | O selo só conferia dias faltantes quando a publicação inteira estava vazia. O teste cobra **`0150=100`** com as duas pontas autorizadas e **zero exportações** ao retirar a segunda publicação. [app/folha/porta_export.py:376] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:165] | O POST e o regerador consomem o carimbo. [app/folha/porta_export.py:589] [app/folha/porta_export.py:1528] | [nao verificado]
| **B2** | O TXT já podia ler **0 h de HE100** enquanto o mensal ainda guardava **8 h**. Sob Empresa e Colaborador, o POST confronta as rubricas elegíveis do TXT em mãos com as do gravado. O teste cobra **zero aprovações e registros** antes da relavra e **0 h** no mensal, no diário e no TXT depois. [app/folha/views.py:193] [app/folha/views.py:235] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:212] | O carimbo e o registro do TXT recebem o resultado da mesma conferência. [app/folha/views.py:255] [app/folha/views.py:288] | [nao verificado]
| **B3** | O avulso podia remover o último comprovante de lote publicado. Sob Empresa, a porta usa a mesma consulta do marco pago e recusa a substituição. O teste cobra **zero TXT**, `paga=True` e **8 h de HE100 preservadas** antes da ciência. [app/holerite/views.py:1198] [app/ponto/services/fechamento.py:1966] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:249] | O fechamento lê o marco pago pelo mesmo conjunto de holerites. [app/ponto/services/fechamento.py:1994] | [nao verificado]
| **B4** | O marco sozinho vetava a Gestão legada. A revisão usa o vínculo do dia e a foto usa a elegibilidade da empresa. O teste cobra **30 min** na foto do Comercial pago e **zero revogações elegíveis**, com a foto do 12x36 paga preservada. [app/ponto/portas/he.py:551] [app/ponto/services/he_pendente_lavrado.py:229] [app/ponto/services/he_pendente_lavrado.py:300] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:275] | O lavrador publica o retrato que a Gestão lê. [app/ponto/services/he_pendente_lavrado.py:331] [app/ponto/services/gestao_he.py:397] | [nao verificado]
| **B6** | Uma falha de arquivo após o commit deixava o registro confirmado sem `NOVO`. O retry recupera os bytes pelo hash antes da saída por entrega ou por conteúdo idêntico. O teste cobra **um registro e um arquivo do mesmo hash** após `OSError`, além de **zero registros, arquivos, aprovações e trilhas** na recusa final. [app/folha/management/commands/regerar_txt_dominio.py:57] [app/folha/management/commands/regerar_txt_dominio.py:102] [app/folha/management/commands/regerar_txt_dominio.py:151] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:307] | O regerador lê o TXT vigente e sua trilha de geração. [app/folha/management/commands/regerar_txt_dominio.py:62] [app/folha/management/commands/regerar_txt_dominio.py:99] | [nao verificado]

### Mutantes para o Code

Cada bloco identificado é um mutante independente. O B4 reúne os dois hunks da mesma regra. Os caminhos partem da raiz da cópia.

```diff
# A1 — a carga direita volta a perder a entrada de 19/11.
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -20,3 +20,2 @@
         # O par que cede o dia de feriado pode começar antes da véspera do corte.
-        inicio -= MARGEM_BATIDAS_APURACAO
         saida = datetime.datetime.combine(fim, datetime.time.max)

# A2 — o juízo Comercial volta a impedir a confirmação compartilhada da troca.
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -424,7 +424,4 @@
                                 marcacoes, vespera, dia, anterior.tipo_escala, anterior, colab.id)
-                            if juiz_anterior.he_por_jornada and not juiz_seguinte.he_por_jornada:
-                                turnos_seguintes = turnos_anteriores
-                            else:
-                                turnos_seguintes = juiz_seguinte._turnos_do_juiz(
-                                    marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
+                            turnos_seguintes = juiz_seguinte._turnos_do_juiz(
+                                marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
                             juizos = (turnos_anteriores, turnos_seguintes)

# A3 — o marco bruto volta a publicar 300 min desde 07h com janela de saída.
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2145,11 +2145,8 @@
         if periodo.he_retida_c9 and not autorizado:
-            if s_base == s_crua:
-                janela = self._janela_do_dia(e_crua, s_crua)
-                if not janela or not janela['saida_ativa'] or janela['marco_saida'] is None:
-                    from ponto.janela_he import marco_de_saida
-
-                    c9 = periodo.c9
-                    marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-                    if marco is not None:
-                        marco_da_ponta = max(e_base, min(marco, s_crua))
+            from ponto.janela_he import marco_de_saida
+
+            c9 = periodo.c9
+            marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
+            if marco is not None:
+                marco_da_ponta = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))

# A4 — a medida publicada volta a ditar o rótulo do espelho. [nao verificado]
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -948,3 +948,5 @@
             if _d['he_fora_da_janela']:
-                _d['he_estado'] = _estado_do_dia_he(_vivo_he, colaborador.pk, _d['data'])
+                medida = _publicadas_he.get(_d['data'])
+                _d['he_estado'] = (medida['estado'] if medida is not None
+                                   else _estado_do_dia_he(_vivo_he, colaborador.pk, _d['data']))
                 _d['he_decisao_rotulo'] = _rotulo_he[_d['he_estado']]

# A5 — o None legado volta a vetar a reserva de 60 min.
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -480,4 +480,3 @@
                         motor, batidas_fatia, fatia_ini, fatia_fim, esc, colab.id)
-                    if elegivel:
-                        dias_previsto_sem_resposta.update(dias_sem_previsto & _dias_da_fatia)
+                    dias_previsto_sem_resposta.update(dias_sem_previsto & _dias_da_fatia)
                     if r_fatia is None:

# B1 — a publicação parcial volta a obter carimbo.
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -388,3 +388,3 @@
     dias_a_conferir = (set(dias_com_trabalho) - dias_legados) | dias_elegiveis
-    if dias_a_conferir - dias_publicados:
+    if not autoridade.periodos_he and dias_a_conferir - dias_publicados:
         return 'jornada trabalhada sem publicação da HE'

# B2 — a linha de 8 h volta a poder ser carimbada com TXT de 0 h.
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -235,14 +235,2 @@
         recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
-        if not recusa and elegiveis:
-            gravados = list(fechamentos.filter(colaborador_id__in=elegiveis.intersection(_entra_ids)))
-            if gravados:
-                matriculas = {(f.colaborador.codigo_dominio or '').strip().zfill(10) for f in gravados}
-                linhas_gravadas, _ = montar_linhas_export(empresa, mes, ano, itens=_itens, fechamentos=gravados)
-
-                def rubricas_do_carimbo(registros):
-                    return sorted(linha for linha in registros if (partes := partes_da_linha(linha))
-                                  and partes.get('matricula') in matriculas)
-
-                if rubricas_do_carimbo(linhas) != rubricas_do_carimbo(linhas_gravadas):
-                    recusa = 'As rubricas do TXT divergem do fechamento gravado. Recalcule a competência e tente de novo.'
         if recusa:

# B3 — o avulso volta a apagar o último comprovante.
--- a/app/holerite/views.py
+++ b/app/holerite/views.py
@@ -1197,14 +1197,2 @@
                              'apagaria a prova do que ela assinou.' % (colab.nome, mes, ano)))
-                ids_antigos = [h.pk for h in _antigos]
-                for empresa in Empresa.objects.filter(pk__in=donos):
-                    provas = holerites_que_comprovam_pagamento(empresa.pk, mes, ano)
-                    if (provas.filter(pk__in=ids_antigos).exists()
-                            and not provas.exclude(pk__in=ids_antigos).exists()
-                            and tem_fatia_com_he_por_jornada(empresa, mes, ano)):
-                        from core.respostas import resposta_render
-
-                        return resposta_render(
-                            request, 'holerite/upload.html', {'colaboradores': colaboradores},
-                            ok=False, msg='Este é o último holerite do lote publicado da competência. ' [nao verificado]
-                                          'O documento foi preservado. Confira o lote antes de substituir.')
                 for _h in _antigos:

# B4 — o marco volta a vetar a revisão e a foto do Comercial.
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -234,6 +234,3 @@
     if competencia_entregue_ou_paga(empresa.pk, mes, ano):
-        from ponto.services.fechamento import tem_fatia_com_he_por_jornada
-
-        if tem_fatia_com_he_por_jornada(empresa, mes, ano):
-            return None, None
+        return None, None
     travar_retrato(empresa, mes, ano)
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -551,5 +551,3 @@
         mes, ano = competencia_do_fato(colaborador, data)
-        if (competencia_entregue_ou_paga(colaborador.empresa_id, mes, ano)
-                and tem_fatia_com_he_por_jornada(
-                    colaborador.empresa, mes, ano, colaborador_id=colaborador.pk, dia=data)):
+        if competencia_entregue_ou_paga(colaborador.empresa_id, mes, ano):
             return {'revogada': False, 'por_que_nao': 'competência entregue ou paga',

# B5 — a chave sozinha volta a descartar conteúdo novo.
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -85,11 +85,3 @@
         if pai is not None:
-            respostas = pai.respostas.nao_canceladas().filter(texto__startswith=chave,
-                                                              destinatario_departamento='dp')
-            inicio = respostas.exclude(texto__contains=fecho + ' (cont.) ').order_by('-pk').first()
-            anteriores = list(respostas.filter(pk__gte=(inicio or pai).pk)
-                              .order_by('pk').values_list('texto', flat=True))
-            if inicio is None:
-                anteriores.insert(0, pai.texto)
-            if anteriores == partes:
-                return
+            return
         campos = dict(autor_user=services.autor_sistema(informado='ti'), destinatario_departamento='dp',

# B6 — o retry volta a sair por entregue com o NOVO ausente.
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -101,3 +101,2 @@
                         and competencia_entregue_ou_paga(eid, MES, ANO)):
-                    self.recuperar_novo(velho)
                     self.stdout.write('emp%s: A competência já foi entregue ou paga.' % eid)
```

_3300 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
