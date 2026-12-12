# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 15:49** · publicado em **12/12/2026 15:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 15:49 · sessao 8cb06545ec6d · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os mutantes | onde: app/chamados/tests/test_a27_recusa_com_dono.py:284

## O que saiu e o que ficou por arquivo

- `app/chamados/tests/test_a27_recusa_com_dono.py` — A fixture agora registra as batidas pela porta real, deriva o DNA do vínculo e monta a ata com o produtor de lâmpadas. A emissão explícita parte de um fato ainda sem pergunta. O lote usa a classe A real, o comando observa um fechamento concorrente pela porta real e o Regularizar recebe o callback disparado pelo próprio carimbo. As quatro asserções do teste de `f02977b26` foram preservadas. `app/chamados/tests/test_a27_recusa_com_dono.py:72,173,181,236,376,436,466`
- `app/chamados/services/materializacao.py` — A recusa comum do S148 passou a conservar no motivo o PK da oposta que o registrador já entrega em `batida_id`. Antes, a conversão para texto descartava esse dado e a asserção `#<pk>` falharia assim que a fixture chegasse à colisão. O recibo continua lendo a via gravada. `app/ponto/registro_batida.py:161` · `app/chamados/services/materializacao.py:977,1746` · `app/chamados/tests/test_a27_recusa_com_dono.py:316`
- `app/chamados/models.py`, `app/chamados/juizes.py`, `app/chamados/services/validacao.py` e `app/chamados/signals.py` — Ficaram as regras da c29 para data civil no texto, lampada `is True`, correção do terminal falso, releitura da data sob trava e proteção da irmã pronta. App e Fio leem o texto gravado. `app/chamados/models.py:3550,3704` · `app/chamados/juizes.py:1980` · `app/chamados/services/validacao.py:766` · `app/chamados/signals.py:247` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163`

### Causa dos 11 vermelhos da c29

| Vermelhos | Causa rastreada |
|---|---|
| **1 — emissão de 28/10** | A batida e o nascimento do chamado podiam acionar o cartório com a célula já montada. O cartório chama a fábrica, que abre ou atualiza a disputa do colaborador. A emissão explícita consultava o dedup da sua própria disputa, mas `PerguntaDisputa.abrir` podia devolver a pergunta canônica de outra disputa. O emissor descartava esse retorno e devolvia `True`, compatível com o `get()` vazio do anexo. A fixture agora afirma a ausência da pergunta canônica antes de chamar o emissor. `app/ponto/signals.py:158` · `app/chamados/signals.py:222` · `app/ponto/services/cartorio.py:1169` · `app/chamados/services/fabrica_da_celula.py:160` · `app/chamados/services/disputa_emissao.py:841,1460` · `app/chamados/models.py:3441,3541` · `app/chamados/tests/test_a27_recusa_com_dono.py:251` |
| **7 — S148 com `False`, `None` e `True`, ocorrência atômica, desligamento, Regularizar e D3** | Todos pararam no mesmo `_noturna` da c29. `criada=False` sai do ramo de reuso da linha canônica. A c29 criava a célula e disparava os signals antes de tentar abrir a pergunta. Além disso, se a fixture original chegasse ao S148 com a declaração de `06:46` sobre o marco cadastrado de `06:46`, a salvaguarda do marco próprio descartaria a colisão. Na fixture de colisão, o marco é `06:15`, a declaração segue em `06:46` e a oposta está a 90 segundos. No caso `True`, a saída das `06:15` ilumina o marco e fica fora dos 20 minutos de reuso. `app/chamados/models.py:3441,3529,3541` · `app/ponto/registro_batida.py:65,153` · `app/chamados/juizes.py:246` · `app/chamados/tests/test_a27_recusa_com_dono.py:236,299,337,410,466,518` |
| **2 — 17h, lote e passivo** | O chamado da c29 só informava o dia e a fixture carecia da régua. Sem marco no contexto ou na grade, o derivador gravava a pendência `Marco nao identificavel`. Sem escala, o S148 usava 60 segundos e deixava de fora a oposta a 90 segundos. Os dois caminhos agora recebem o mesmo turno cadastrado, a mesma célula e a mesma distância. `app/chamados/services/materializacao.py:574,581,610,749,1571` · `app/ponto/registro_batida.py:53,150` · `app/chamados/tests/test_a27_recusa_com_dono.py:357` |
| **1 — terminal preexistente de `f02977b26`** | O anexo mostra que o S148 já recusava a batida. O passo seguinte relia a célula e exigia a lâmpada lavrada do próprio marco. A c29 montava uma lâmpada acesa para E, embora seu espelho só tivesse S, e gravava a S depois da célula, disparando nova lavra. A fixture atual registra a E testemunha antes da célula e verifica `True` pelo leitor real antes de repetir as quatro asserções da base. `app/ponto/signals.py:158` · `app/ponto/services/cartorio.py:1604` · `app/chamados/services/materializacao.py:1933` · `app/chamados/juizes.py:1068` · `app/chamados/models.py:3704` · `app/chamados/tests/test_a27_recusa_com_dono.py:72` |

## Testes retirados [nao verificado]

Nenhum teste foi retirado nesta volta. Saíram a classe A forçada, a lâmpada e o retorno de `fechar` simulados no comando, e a invocação manual do receiver no teste do Regularizar. A projeção histórica do D3 entra depois de uma recusa real, para reproduzir o estado de entrada anterior ao D2. `app/chamados/tests/test_a27_recusa_com_dono.py:376,436,466,518`

## REDs e mutantes

| RED | Caminho conferido e asserção que deve falhar |
|---|---|
| **1 — texto e plantio** | O emissor chega ao nascimento sem linha para reutilizar. A asserção do texto distingue `29/10` de `28/10`; o plantio confere o instante, o argumento `data_turno` e a atribuição da batida pelo T1. `app/chamados/models.py:3547` · `app/chamados/services/materializacao.py:1702` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **2 — colisão noturna** | A recusa do S148 chega ao escritor. Remover a condição `is True` derruba os casos `False` e `None`. Apagar o PK derruba a asserção da oposta. No reenvio, o espião exige zero chamadas à ocorrência, inclusive quando a própria nota deduplicaria uma chamada indevida. A falha após gravar a ocorrência verifica o rollback. `app/chamados/tests/test_a27_recusa_com_dono.py:299,337` · `app/chamados/services/materializacao.py:1746,1931,1944` |
| **3 — lote e passivo** | Ambos chegam a `COLISAO` antes de consultar a sequência. Inserir a devolução no ramo de recusa grava `DEVOLUCAO` e limpa o autor da validação. `app/chamados/services/validacao.py:294,315` · `app/chamados/tests/test_a27_recusa_com_dono.py:357` |
| **4 — Classe A** | A consulta injetada fica depois do `atomic` interno de `validar_pergunta`. Antes de lançar, o teste exige que o segundo item já tenha ato, projeção e batida. Tirar a ação do `atomic` por item deixa esses três efeitos gravados. `app/chamados/services/validacao.py:818,850,871,1194` · `app/chamados/tests/test_a27_recusa_com_dono.py:376` |
| **5 — desligamento e contador** | O desligamento recebe uma resposta terminal gravada pelo S148 e uma muda. O comando seleciona duas candidatas e a segunda chamada de `fechar` relê uma disputa já fechada entre a seleção e a trava, retornando `False`. `app/colaboradores/services/desligamento.py:202` · `app/chamados/models.py:2261,2289` · `app/chamados/tests/test_a27_recusa_com_dono.py:410,436` |
| **6 — irmã distante** | O lote adia a irmã, confirma que C7 permite fechar e confirma que ela segue pronta. A asserção dentro da captura prende a cauda do lote. A consulta após executar os callbacks prende o beco. O POST exige a batida da irmã. `app/chamados/tests/test_a27_recusa_com_dono.py:466` · `app/chamados/services/materializacao.py:2304` · `app/chamados/signals.py:247` · `app/chamados/services/fio.py:941` |
| **7 — data antes da trava** | `validar_pergunta` reaproveita `perg`. O teste aquece o memo nessa instância e altera o chamado antes da trava real. Remover o descarte deixa a data antiga chegar ao caminho de escrita. `app/chamados/services/fio.py:75,94` · `app/chamados/services/validacao.py:766,794,818` · `app/chamados/tests/test_a27_recusa_com_dono.py:500` |
| **8 — D3** | A pergunta validada e materializada sai pelo degrau da validação do C6. A exceção de D3 é o que a inclui para correção. O POST relê a seleção, limpa as projeções e grava a foto da resposta e da validação. `app/chamados/juizes.py:1617,1712,1985` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1730,1749` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` |

Patches independentes por sítio. Os complementos D2 correspondem também aos testes de frescor, autoria, ocorrência, relógio, porta de identidade e falha de lavra. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107,116,132,150,158,173,187,193,203` · `app/chamados/tests/test_selo_a8_autor.py:96`

```diff
# app/chamados/models.py · RED 1, _nascer:3558
-                        p.pergunta = p.pergunta.replace(dia_no_texto, datas.pop(), 1)
+                        pass

# app/chamados/models.py · RED 2, carimbar:3704
-            if fato_do_marco_no_espelho(self) is not True:
+            if False:

# app/chamados/models.py · D2 relógio, antes da lavra:3778
+                if colisao:
+                    corte['agora'] = _tz.now()
                 _vl.lavrar(self, salvar=False, **corte)

# app/chamados/models.py · D2 porta de identidade:3819
-        if via == self.VIA_FATO_OCUPADO or via not in self.vias_de_identidade():
+        if via not in self.vias_de_identidade():

# app/chamados/services/materializacao.py · D2 PK da oposta:1746
-            oposta_id = getattr(_conflito, 'batida_id', None)
-            if oposta_id is not None:
-                _conflito = f'{_conflito} vs batida #{oposta_id}'

# app/chamados/services/materializacao.py · D2 rollback:1931
-            recusa.enter_context(transaction.atomic())

# app/chamados/services/materializacao.py · D2 frescor:1934
-        if codigo == 'COLISAO':
-            campos.append('celula')

# app/chamados/services/materializacao.py · D2 autoria:1939
-                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, request_user,
+                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, None,

# app/chamados/services/materializacao.py · D2 motivo com terminal:1941
-        if _muda_motivo:
+        if _muda_motivo and carimbou is not True:

# app/chamados/services/materializacao.py · D2 ocorrência só com terminal novo:1944
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if _muda_motivo and p.chamado_destino_id:

# app/chamados/services/materializacao.py · D2 reenvio:1944
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if (codigo == 'COLISAO' or _muda_motivo) and p.chamado_destino_id:

# app/chamados/veredito_lavrado.py · D2 falha do juiz:277
-        if estrito:
-            raise

# app/chamados/services/materializacao.py · RED 3, lote:2508
                 if _materializar_uma(disputa, p, request_user, erros, reusos):
                     n_mat += 1
+                elif erros and 'colisao tipo-oposto' in erros[-1]:
+                    from chamados.services.validacao import devolver_validacao_recusada
+                    devolver_validacao_recusada(p, request_user, reabrir=False)

# app/chamados/services/passivo_validado.py · RED 3, passivo:624
                 else:
+                    if erros and traduzir_recusa(erros[-1])[0] == 'COLISAO':
+                        from chamados.services.validacao import devolver_validacao_recusada
+                        devolver_validacao_recusada(p, user, reabrir=False)
                     _mais(tmp['recusada'], _balde_da_recusa(p, erros, antes_via))

# app/chamados/services/validacao.py · RED 4, validar_lote_classe_a:1206
-            acao_validar_pergunta(request, perg.disputa, _resp)
+        acao_validar_pergunta(request, perg.disputa, _resp)

# app/chamados/models.py · RED 5, fechar, imediatamente antes de carimbar as mudas:2288
+            if motivo == self.FECHOU_DESLIGAMENTO and self.perguntas.filter(
+                    via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO).exists():
+                return False

# app/chamados/management/commands/encerrar_perguntas_com_fato.py · RED 5, contagem:92
-                fechadas += int(bool(fechou))
+                fechadas += 1

# app/chamados/services/materializacao.py · RED 6, cauda:2307
-        if (disputa.perguntas.filter(via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO,
-                                    materializada_em__isnull=False).exists()
-                and perguntas_prontas_da_disputa(disputa).exists()):
-            return pendentes, False

# app/chamados/signals.py · RED 6, callback:250
-            if instance.via_resolucao == instance.VIA_FATO_OCUPADO:
-                from chamados.services.materializacao import perguntas_prontas_da_disputa
-                if perguntas_prontas_da_disputa(instance.disputa).exists():
-                    return

# app/chamados/services/validacao.py · RED 7, validar_pergunta:768
-        perg.__dict__.pop('_dfd_memo', None)

# app/chamados/juizes.py · RED 8, perguntas_corrigiveis:1985
-    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p) or (
-        p.via_resolucao == PerguntaDisputa.VIA_FATO_OCUPADO
-        and not dia_da_pergunta_trancado(p)
-        and fato_do_marco_no_espelho(p) is not True
-    )]
+    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p)]
```

## O que não foi provado

- A compilação em memória dos dois arquivos alterados, o `git diff --check` e a comparação das quatro asserções da base passaram. Execução da suíte, dos REDs e dos mutantes, assim como os desfechos em produção, ficam **[nao verificado]**. `app/chamados/services/materializacao.py:1746` · `app/chamados/tests/test_a27_recusa_com_dono.py:72`
- O RED de D3 cobre a porta do questionário aberto. A recuperação automática do legado fica **[nao verificado]**. Relavra e Vigia ainda partem do filtro que exclui vias de identidade, e o Vigia exige vitalidade pelo C6. A prova da irmã cobre o lote, seu callback e o POST do Regularizar. O efeito de uma execução independente do comando de becos fica **[nao verificado]**. `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819` · `app/chamados/juizes.py:1617` · `app/chamados/management/commands/fechar_becos_disputa.py:39` · `app/chamados/tests/test_a27_recusa_com_dono.py:466,518`

```text
Faz os REDs da saída noturna atravessarem as portas reais

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/docs/PROMPTS.md:2161, testemunha=app/chamados/juizes.py:1039 e app/ponto/registro_batida.py:161, RED=app/chamados/tests/test_a27_recusa_com_dono.py:284 e app/chamados/tests/test_a27_recusa_com_dono.py:299, quem-mais-le=app/api/views.py:1138 e app/templates/chamados/partials/modal_fio.html:163, juizes novos=0, padrao=Single Writer Principle
```

## 12/12 15:46 · sessao 4cfd69415f05 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a sonda e o lançador, provar a trava da fila e fechar o censo antes do DIFF | onde: bin/sombra.sh:621

## 1. Os dois itens do laudo c88

- **Default da 0079 — respondido.** A migração e o model declaram `default=False, db_default=False`. Com a 0079 corrigida aplicada, o `INSERT` do código velho que omite a coluna recebe `FALSE` entre o migrate e o HUP e depois de um `git revert` que conserva a coluna. Se a 0079 sem default já estiver registrada, editar o mesmo arquivo não reaplica a migração. Estado dos tenants em produção [nao verificado]. `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:9`, `app/ponto/models.py:469`, `app/ponto/services/fechamento.py:1218`, `bin/deploy.sh:298`, `bin/deploy.sh:341`.
- **Outras criações.** O `bulk_create` de mensais localizado no teste de rescisão usa instâncias com o mesmo `default=False` do Python. O script de restauração localizado só atualiza ou apaga mensais e faz `bulk_create` de `DiaPago`. Outra criação de mensal por SQL ou bulk em produção que mude de valor [nao verificado]. `app/folha/tests/test_rescisao.py:150`, `app/ponto/models.py:470`, `bin/restore_relavratura_10_2026.py:72`.
- **DIFF de impacto — respondido em parte.** Há seis atos reais, saídas por colaborador e rubrica e comparação GRAVADO/HOJE/NOVO. A sonda ainda admite medição vazia e o lançador não garante a reversão da execução inteira nem a identidade de NOVO. O DIFF executado e o recibo da bateria L-114 vinculado à c89 estão [nao verificado]. `x_laudo_c88.md:16`, `app/docs/PROMPTS.md:3630`, `app/docs/LEIS.md:154`, `app/ponto/tests/folha_c89_sonda.py:325`, `app/ponto/tests/folha_c89_juntar_diff.py:30`.

## 2. Sonda — bloqueio 1, pode publicar verde sem medir o exigido [nao verificado]

- **Ato e fila.** Nenhum pedido mensal derruba o ato. A sonda também acusa alvo esperado faltante, evento morto, fila sem progresso, falha do consumidor e pedido sem baixa. A brecha é que a expectativa de feriado e cadastro usa os mesmos seletores da emissão e pode encolher junto com ela. A sonda aceita pedidos extras, sem provar que vieram do ato. E o consumidor pode preencher `recalculado_em` quando `aplicar` ficou falso. O relatório usa a conta online de NOVO, então baixa e número online podem coexistir sem lavra efetiva. `app/ponto/tests/folha_c89_sonda.py:173`, `app/ponto/tests/folha_c89_sonda.py:232`, `app/ponto/tests/folha_c89_sonda.py:319`, `app/ponto/services/fechamento.py:2422`, `app/ponto/services/fechamento.py:2569`, `app/chamados/reconciliador.py:2024`, `app/chamados/reconciliador.py:2087`, `app/ponto/tests/folha_c89_juntar_diff.py:40`.
- **11/2026 e colaboradores.** As três chaves são obrigatórias. Um grupo vazio ou com zero pares comparáveis passa. Uma exceção propagada ou um colaborador calculável que some do retorno derruba a rodada. Já uma falha interna na montagem da grade pode virar rubricas ausentes com a PK ainda presente. A junção contabiliza `sem_par` e publica mesmo assim. `app/ponto/tests/folha_c89_sonda.py:62`, `app/ponto/tests/folha_c89_juntar_diff.py:56`, `app/ponto/tests/folha_c89_juntar_diff.py:79`, `app/ponto/services/fechamento.py:1392`, `app/ponto/services/fechamento.py:1578`.
- **09/2026.** Usa `hash_do_gravado` por colaborador e acusa pedido financeiro para a guardada. Cada rodada confere seus próprios hashes. NOVO mede depois da migração temporária, durante cada ato e após desfazer o ato. Após o rollback externo de NOVO, a prova é o retrato SQL do mensal, diário e fila. HOJE tem também o hash canônico pós-rollback. A junção aceita mapa vazio. O hash bruto entre as árvores pode diferir porque o helper inclui dinamicamente a coluna nova quando o model a conhece. `app/ponto/tests/folha_c89_sonda.py:48`, `app/ponto/tests/folha_c89_sonda.py:184`, `app/ponto/tests/folha_c89_sonda.py:255`, `app/ponto/tests/folha_c89_sonda.py:447`, `app/ponto/tests/folha_c89_juntar_diff.py:84`, `app/ponto/portas/regen_exportada.py:37`, `app/ponto/portas/regen_exportada.py:56`.
- **Instante e cadastro.** A conta online recebe o mesmo `agora`, mas as rodadas abrem snapshots separados. O consumidor lê `timezone.now()` e chama a lavra sem passar o `agora` comum. NOVO ainda drena a fila inicial antes da sua base, enquanto HOJE lê a base anterior à drenagem. Assim, o efeito HOJE→NOVO pode incluir o efeito da fila. A igualdade do cadastro e das células entre os snapshots [nao verificado]. `app/scripts/folha_c21_sessao.sh:79`, `app/ponto/tests/folha_c89_sonda.py:391`, `app/ponto/tests/folha_c89_sonda.py:414`, `app/ponto/tests/folha_c89_sonda.py:452`, `app/chamados/reconciliador.py:1706`, `app/chamados/reconciliador.py:2051`.
- **Callbacks e dado pessoal.** A sonda roda manualmente `run_on_commit` antes de inspecionar a fila. Isso exercita o callback de regeneração dentro de um `atomic`, com semântica diferente do commit real. O lançador imprime diagnóstico sanitizado ou tipo da exceção. Os JSONs contêm PKs e rubricas individuais, dados vinculáveis, com cópia final em `0600`. Vazamento por saída de inicialização ou caminho fora desse tratamento [nao verificado]. `app/ponto/tests/folha_c89_sonda.py:153`, `app/ponto/tests/folha_c89_sonda.py:193`, `app/ponto/tests/folha_c89_sonda.py:71`, `app/ponto/portas/celula.py:669`, `app/scripts/folha_c21_sessao.sh:98`, `app/scripts/folha_c21_sessao.sh:115`, `app/ponto/tests/folha_c89_juntar_diff.py:37`.

## 3. `folha_c21_sessao.sh` — bloqueios 2 e 3

- **2 — escrita fora do rollback.** Cada `--rodar` lê a lavra em produção pelo host, sobrescreve `lavra_prod.json` e `repor_lavra.py` e faz dois `update_or_create` de `MetricaSnapshot` em outro processo da sombra, antes de iniciar a sonda. Essas escritas sobrevivem ao rollback e ficam fora do recibo. Dentro da sonda, NOVO protege as sequências de `juliani` com `ALTER SEQUENCE ... RESTART` na transação externa, e o `atomic(durable=True)` do consumidor roda com autocommit desligado. Conferência pós-rollback de sequências, cache ou outros efeitos externos [nao verificado]. `bin/sombra.sh:136`, `bin/sombra.sh:151`, `bin/sombra.sh:619`, `app/ponto/tests/folha_c89_sonda.py:124`, `app/ponto/tests/folha_c89_sonda.py:425`, `app/ponto/tests/folha_c89_sonda.py:450`, `app/chamados/reconciliador.py:1993`.
- **3 — identidade de NOVO.** HOJE vem de `git archive` e tem SHA no recibo. NOVO vem dos arquivos rastreados **com alterações locais**. A sonda é copiada à parte e o agregador roda da cópia de trabalho. O `89` no JSON identifica a versão declarada, sem vincular a execução ao commit `334dd54a…`. `app/scripts/folha_c21_sessao.sh:9`, `app/scripts/folha_c21_sessao.sh:18`, `app/scripts/folha_c21_sessao.sh:54`, `app/scripts/folha_c21_sessao.sh:72`, `app/ponto/tests/folha_c89_sonda.py:507`.
- **Trava, conferência e retorno.** O `flock` é herdado e cobre as duas rodadas e o `EXIT`. O antes/depois exige carimbo do dia `OK`, `diverge=0` registrado e catálogo igual. A comparação do catálogo não mede o conteúdo da sombra. O `echo` final de `--rodar` pode mascarar falha do pipeline, e a importação da lavra também passa por um pipeline sem teste explícito de retorno. O `.rc` próprio e o JSON exigido recuperam falhas da sonda. Se NOVO falha, `set -e` pula HOJE, o trap confere o depois se houver catálogo inicial e não agrega. A pasta `mktemp` e os lançadores ficam para diagnóstico. `bin/sombra_trava.sh:21`, `bin/sombra.sh:542`, `bin/sombra.sh:619`, `app/scripts/folha_c21_sessao.sh:3`, `app/scripts/folha_c21_sessao.sh:12`, `app/scripts/folha_c21_sessao.sh:20`, `app/scripts/folha_c21_sessao.sh:38`, `app/scripts/folha_c21_sessao.sh:98`, `app/scripts/folha_c21_sessao.sh:125`.

## 4. Quem escreve e quem lê `projecao_lavrada`

- **Escreve:** `ponto/services/fechamento.py` põe `True` na lavra mensal, na restauração quando havia carimbo e na invalidação que tira `derivado_em`. A c89 dá ao banco o `False` para inserts que omitem o campo. `app/ponto/services/fechamento.py:1417`, `app/ponto/services/fechamento.py:1805`, `app/ponto/services/fechamento.py:2131`, `app/ponto/models.py:470`.
- **Lê:** a comparação da lavra inclui o flag. O juiz de prontidão usa o flag para reconhecer projeção vencida fora da guarda. Export e cartão consultam esse juiz, e o hash canônico inclui o campo pela lista dinâmica. O valor que a c89 garante na entrada de uma linha criada pelo código velho é `False`. `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:630`, `app/folha/export.py:1223`, `app/relatorios/cartao_pela_celula.py:70`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13`.

## 5. Fila do laudo anterior

| Item | Veredito e lei |
|---|---|
| Evento legado sem `politica_lavra` | **Fila operacional.** Os carimbos posteriores ao evento fazem o vínculo falhar, consomem tentativas e podem chegar ao alarme de mortos. Se a sonda encontrar esse caso, a prova da fila falha. Quantidade em produção [nao verificado]. `CLAUDE.md:159`, `CLAUDE.md:180`, `app/chamados/reconciliador.py:1890`, `app/chamados/reconciliador.py:1908`, `app/chamados/management/commands/reconciliar_chamados.py:130`. |
| Drenar antes de reverter | **Fila operacional para o pouso e trava para executar o revert.** A rede da 7b exige drenar pela candidata antes de voltar o consumidor velho. A fila nova admite pedidos com célula nula. Drenagem real [nao verificado]. `CLAUDE.md:159`, `app/escala/migrations/0046_eventocelula_sem_celula.py:8`, `app/ponto/portas/celula.py:1307`, `x_laudo_c88.md:55`. |
| Mutante que tira só `select_for_update()` de `eventos_pendentes` | **Bloqueio 4.** A 7b exige mutante em concorrência. O teste com duas conexões também passa pela catraca do colaborador, que pode serializar os dois consumidores mesmo sem a trava da linha do evento. Morte desse mutante específico [nao verificado]. `CLAUDE.md:164`, `app/chamados/reconciliador.py:1585`, `app/chamados/reconciliador.py:1796`, `app/ponto/tests/test_folha_online_defasagem_c66.py:36`, `app/ponto/tests/test_folha_online_defasagem_c66.py:62`. |
| Asserts removidos sem triagem | **Fila de auditoria.** O laudo registra a remoção. Quais invariantes perderam cobertura [nao verificado]. Se a triagem mostrar perda de RED de dinheiro ou concorrência, a prova do pouso fica bloqueada pela LEI-AKITA e pela 7b. `x_laudo_c88.md:57`, `CLAUDE.md:22`, `CLAUDE.md:159`. | [nao verificado]
| Funções sem chamador de produção | **Bloqueio 5 pela L-111 e pelo ESMERIL-DO-MARCO.** `medir_ato` e `guardar_medicao_ato` ficaram no serviço. `prever_regeneracao_template` ganhou uso indireto pela sonda e continua no serviço de cadastro. A rotina da obra exige fechar o censo e retirar do serviço os órfãos deixados pelo marco. `app/docs/LEIS.md:137`, `app/docs/PROMPTS.md:1091`, `app/ponto/services/diff_frota.py:110`, `app/ponto/services/diff_frota.py:120`, `app/escala/services/cadastro_tipo.py:339`, `app/ponto/tests/folha_c20_custo_e_diff.py:275`, `app/ponto/tests/folha_c89_sonda.py:347`. |

## 6. Os testes mordem? [nao verificado]

**Sim, para o default.** O anexo registra 705 testes verdes e dois mutantes mortos. Sem o default na 0079, o `INSERT` dá `NOT NULL` e o catálogo perde `false`. Sem o `db_default` no model, cai a asserção do metadado. Um mutante que troca **só o `default` Python para `True`** sobreviveria aos dois testes novos. A linha de origem é criada com `True` explícito e as asserções restantes exercitam o default SQL e `field.db_default`. Prova equivalente para a sonda, o lançador e a trava específica da fila [nao verificado]. `x_red.txt:1`, `x_red.txt:4`, `x_red.txt:11`, `app/ponto/tests/test_projecao_lavrada_db_default.py:14`, `app/ponto/tests/test_projecao_lavrada_db_default.py:24`, `app/ponto/tests/test_projecao_lavrada_db_default.py:28`.

## 12/12 15:43 · sessao b94fb50ab8f8 · HOOK-9G-RETOMA-1212-1540 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: devolver ao chat para corrigir o aval literal e reconferir a v8 | onde: x_vivo.md:50

### 1. As quatro divergências

| Premissa do aval literal | O que consta no vivo |
|---|---|
| **V4 sem passo depois dos verdes** | A v4 `bcb93dbcd` foi entregue em 11/12 às 14:05. A pré-verificação apontou **4 bloqueios**, o laço escolheu C e houve novas conferências e voltas de construção. O extrato registra verde e RSS em ensaio sintético da v4. O horário exato de 14:01 e os arquivos `verde_*` ficam [nao verificado]. `x_vivo.md:23–35`, `x_vivo.md:68`, `x_vivo.md:72–92`. |
| **PROXIMO parado em 10/12** | O extrato tem entradas de 11 e 12/12. A última entrada fornecida, às 11:23 de 12/12, registra a v8 e a inteira pendente. `x_vivo.md:21–50`. |
| **Corte PRIMEIRO-1112-1235 vigente** | O corte existiu. Foi substituído expressamente pelos avais das 17:00 e 17:01 de 11/12. Em 12/12, o 1032 colocou a obra na posição 3. `x_vivo.md:57–60`, `x_vivo.md:65`, `x_vivo.md:70`. |
| **Próximo passo é commit da v4** | A v4 já tem commit e está fora da main. A candidata registrada é a **v8 `1aba05296`**, filha de `1c8c894bb`, em `/home/ronald/wt-pouso-hook-9g-112325`. O verde da `inteira_v7` é de `361441b81`, árvore registrada como superada. `x_vivo.md:49–50`, `x_vivo.md:72`, `x_vivo.md:94–98`, `x_vivo.md:110–112`. |

### 2–3. Ordem, versão e leis vigentes

- **Ordem do pouso.** Sim, o 1540 dá uma ordem nova e expressa de pousar a HOOK antes das demais. Nesse ponto, prevalece sobre a posição 3 do 1032 por força do próprio 1540. Sua execução, inclusive a reescrita do PROXIMO e a atualização da ordem viva, fica suspensa pela cláusula que manda devolver qualquer divergência ao chat. `hook_9g_retoma_1212_1540.txt:1`, `x_vivo.md:65–70`, `app/docs/LEIS.md:62` (L-004).
- **Versão que pousa.** O literal nomeia o **commit da v4** como próximo passo. Executar o rito com a v8 trocaria a candidata indicada numa autorização condicionada à conferência. A correção precisa constar do literal. `hook_9g_retoma_1212_1540.txt:1`, `x_vivo.md:50`, `x_vivo.md:72`, `app/docs/LEIS.md:62`.
- **Demais condições.** O 1032 exige inteira de pouso e prova integral dos três selos no SHA do pouso, nos termos da opção B do TETO-HOST. O PETREA-CODEX-JA mantém a HOOK no rito antigo. A prioridade nova é compatível com pouso próprio de instrumento, depois das provas e do opus final. O extrato mostra na main a SELO-SO e a **prorrogação da marca** da CRON até 14/12 às 23:59. O pouso da cura CRON-NAO-CABE e eventual dependência técnica dela ficam [nao verificado]. As cercas `prlimit 4G`, `cerca_hook.sh` e `MemoryMax` seguem protegidas pelo literal. `x_vivo.md:44–50`, `x_vivo.md:61–70`, `x_vivo.md:102–109`, `app/core/tests/marca_cron15.py:30`, `app/docs/LEIS.md:131`, `app/docs/LEIS.md:147`, `hook_9g_retoma_1212_1540.txt:1`.

### 4. O que a v8 corrige e o que ainda lê sem teto

- **Os dois leitores do contrato mínimo estão cobertos pelo diff.** Na cópia, `agentes_sem_entrega` faz `read()` integral e `_ler_transcript` acumula todos os registros para `piso_do_ciclo`. Os blobs locais coincidem com os dois blobs de origem do diff. A v8 usa a janela existente de **4 MiB**, com `read(tam - ini)`. Para agentes, prefixo omitido dá `None` com trilha, omite o recado `TaskStop` e deixa de barrar o `/clear` **por esse motivo**. Para piso, `compact` exige o último marco e o primeiro turno útil na janela, e `clear` recortado deixa o piso pendente. A semeadura pela CLI continua integral. `x_vivo.md:126–242`, `bin/disjuntor.py:494–501`, `bin/orcamento_contexto.py:64–65`, `bin/orcamento_contexto.py:265–275`, `bin/orcamento_contexto.py:303–332`, `bin/hook_stop_fila1.py:1275–1285`, `bin/hook_stop_fila1.py:1419–1425`, `bin/hook_stop_fila1.py:1715–1719`.
- **Há outros leitores sem teto no caminho do Stop.** No transcript principal, `avaliar` chama `inicio_do_transcript` quando falta marco. A busca termina no primeiro timestamp e pode chegar ao EOF. Nos transcripts de subagentes, `julga_b3` chega ao leitor incremental, que percorre o restante sem teto e pode começar do byte zero, ou à leitura integral por `_linhas`. `medir_contexto` e `ultima_fala` já fazem seek para a cauda, mas usam `read()` até o EOF, sem impor o tamanho observado se houver acréscimo concorrente. Esses caminhos ficam fora do diff da v8. `bin/hook_stop_fila1.py:1427`, `bin/hook_stop_fila1.py:1701–1705`, `bin/orcamento_contexto.py:119–124`, `bin/orcamento_contexto.py:161–174`, `bin/orcamento_contexto.py:352–359`, `bin/disjuntor.py:470–478`, `bin/disjuntor.py:725`, `bin/disjuntor.py:892–912`, `bin/disjuntor.py:923–926`, `bin/disjuntor.py:1343–1353`, `bin/disjuntor.py:1752–1760`, `bin/disjuntor.py:2035`, `bin/disjuntor.py:2748–2751`, `x_vivo.md:126–248`.
- **Outros caminhos da main.** `gerar_sessao.py` varre em fluxo desde o começo, pelo `relato.sh`. `_cache_do_dia` varre JSONLs para o ESTADO. `medir_b1` carrega o transcript do agente no PreToolUse. No Stop, o recado B1 lê os disparos já gravados e cruza com os agentes sem entrega. Assim, a v8 cobre estaticamente o **recorte dos dois leitores**. O censo `quem-mais-le` é incompleto para o Stop, e o verde da v8 no SHA do pouso fica [nao verificado]. `bin/gerar_sessao.py:45–76`, `bin/relato.sh:57`, `bin/disjuntor.py:541–550`, `bin/disjuntor.py:608`, `bin/disjuntor.py:617–618`, `bin/disjuntor.py:4234`, `bin/disjuntor.py:4368–4399`, `bin/disjuntor.py:4480`, `bin/hook_stop_fila1.py:1715–1719`, `x_vivo.md:115–121`, `x_vivo.md:49–50`, `x_vivo.md:60–61`.

### 5. Passos que faltam

1. **Voltar ao chat e reconferir o literal corrigido**, com a candidata real, o próximo passo e a prioridade. Reescrever o PROXIMO e registrar a ordem viva quando a condição fechar. **L-004** e **L-106** para alterações em `app/docs/` no marco. `hook_9g_retoma_1212_1540.txt:1`, `x_vivo.md:50`, `x_vivo.md:66`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:132`.
2. **Fixar em cópia a árvore exata do pouso sobre a main do ato**, conferir o diff e completar o `quem-mais-le` da linha LEI-AKITA. O `merge-tree` anexado fornece uma árvore, e as provas continuam devidas. O PROXIMO destina `ff1828c78` à SELO-SO e exclui o restante de `c39b68025`. **L-005 e L-123**. `x_vivo.md:45`, `x_vivo.md:49–50`, `x_vivo.md:111–121`, `x_vivo.md:397–398`, `CLAUDE.md:22–23`, `CLAUDE.md:58–62`, `app/docs/LEIS.md:63`, `app/docs/LEIS.md:144`.
3. **Colher inteira de pouso, selo de transcript grande e selos de host**, com prova integral de `b3_solta`, `codex_n_vagas` e `censo_antes_da_vaga` no mesmo SHA. A opção B distingue estouro de teto na inteira de falha real e mantém a exigência da prova integral. **L-074**, 1032 e TETO-HOST. `x_vivo.md:38–45`, `x_vivo.md:61`, `x_vivo.md:70`, `app/docs/LEIS.md:101`, `bin/volta_intermediaria.sh:2–10`, `bin/suite.sh:811–824`.
4. **Colher opus final com `APROVA-DIFF` do diff guardado que vai pousar** e passar pela porta de merge. O laudo c6 transcrito aprova `adf2ef725`, da SELO-SO. O recibo da v8 fica [nao verificado]. **L-126**, no rito preservado pelo aval 0950. `x_vivo.md:64`, `x_vivo.md:70`, `x_vivo.md:400–407`, `app/docs/LEIS.md:147`, `bin/commit_msg.sh:30–39`, `bin/disjuntor.py:2532–2558`.
5. **Pousar como instrumento**, com merge `--no-ff` e `bin/deploy.sh --sem-migrate` no mesmo ato, cercas preservadas. **Pronto vigente:** HOOK no ar, selos e prova integral verdes, `time_stop.log` de **Stop real abaixo de 100 MB** e medida no RELATO. A medição sintética da v4 está documentada. A medição real da candidata e seu estado no ar ficam [nao verificado]. **L-003, L-083, L-105 e L-107**. `x_vivo.md:61`, `x_vivo.md:70`, `x_vivo.md:75–92`, `hook_9g_retoma_1212_1540.txt:1`, `app/docs/LEIS.md:61`, `app/docs/LEIS.md:110`, `app/docs/LEIS.md:131`, `app/docs/LEIS.md:133`.

## 12/12 15:42 · sessao 89bd1cc0f8e6 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar o complemento de status sem classificação e retirar a passada redundante da grade | onde: app/ponto/services/cartorio.py:1722

Os 41 blobs conferidos coincidem com os identificadores do diff fornecido. A cópia veio sem `.git`, portanto o vínculo independente com o commit e a base fica [nao verificado]. `x_diff_obra.patch:1` [nao verificado]

## 1. Bloqueios da a14

| Bloqueio | Veredito no hash |
|---|---|
| **1. Cartório e pré-adoção** | **Parcial.** O marcador da impressão passou a sair dos códigos do supra-juiz. A parcial totalmente dispensada conserva a impressão, e a parcial com marco faltante relavra quando o piso cruza o dia. O modo `completar_status` ganhou uma regressão, reproduzida abaixo. `app/ponto/services/cartorio.py:1723` `app/ponto/tests/test_dia_da_batida_resto35a8.py:525` |
| **2. TSV do P13 sem vínculo** | **Fechado.** O rastreador descarta o filtro que contém somente o teto, e o renderizador aceita a ausência de janela vinculada. O RED local percorreu uma saída viva sem origem e conferiu a janela 05:40–06:20. `app/chamados/management/commands/medir_ramo_slot_celula.py:86` `app/chamados/management/commands/medir_ramo_slot_celula.py:158` `app/ponto/tests/test_dia_da_batida_resto35a8.py:658` |
| **3. Duas fotos da grade intermitente** | **Fechado para as batidas.** A âncora recorta o histórico que o comando já leu. A fixture oferece uma retroativa apenas numa segunda leitura e exige uma consulta de batidas, com os marcos 02:00 e 08:00 preservados. Ainda há uma passada redundante do juiz, detalhada abaixo. `app/escala/utils.py:1637` `app/ponto/turnos.py:3385` `app/ponto/tests/test_dia_da_batida_resto35a8.py:287` |
| **4. Alimentação redundante** | **Parcial.** O C6 deixou de alargar a consulta por D/D+1, o DIFF retirou a consulta avulsa de batidas e a entrada do Cartório parou de importar e repassar `Batida`. Sobrou o parâmetro sem leitor no corpo. A nova entrada do reconciliador também aciona um julgamento em lote cujo retorno é descartado. `app/chamados/services/carga_pergunta_viva.py:110` `app/ponto/management/commands/diff_calculador.py:194` `app/ponto/services/cartorio.py:1101` `app/ponto/services/cartorio.py:1275` `app/ponto/turnos.py:3378` |

**BLOQUEIO 1 — o complemento de status consulta o supra-juiz em dia nominal.** Usei a fixture da a22, fiz a primeira lavra e repeti com `completar_status=True`. A segunda passada chamou o classificador uma vez antes de completar o status, embora o contador `julgadas` tenha ficado em zero. O contrato do comando é ler a impressão e completar apenas o status. O teste que exige zero classificações fixa adesão nula e passa pelo ramo separado de quem nunca bateu. `app/ponto/management/commands/lavrar_status_competencia.py:6` `app/ponto/services/cartorio.py:1473` `app/ponto/services/cartorio.py:1661` `app/ponto/services/cartorio.py:1722` `app/ponto/services/cartorio.py:1751` `app/ponto/tests/test_e3_nb_impressao_memoria.py:160` `app/ponto/tests/test_e3_nb_impressao_memoria.py:253`

**BLOQUEIO 2 — a montagem da grade julga um lote sem consumir a resposta.** No RED intermitente, observei **quatro** chamadas ao carregador de dias. Uma seleciona o universo e o piso, duas consomem as atas fornecidas pela montagem e a restante passa por `_turnos_e_dias`, com retorno descartado. Retirei só essa chamada em memória. O RED passou com **três** chamadas e a mesma leitura única das batidas. O caminho do cron passa pelo comando alterado. Custo em SQL e latência de produção [nao verificado]. `app/ponto/management/commands/reconciliar_grade.py:90` `app/ponto/management/commands/reconciliar_grade.py:136` `app/ponto/turnos.py:3350` `app/ponto/turnos.py:3378` `app/escala/utils.py:1601` `app/escala/utils.py:2048` `app/config/crons.py:462`

## 2. Pulo antecipado do Cartório

**Pela árvore, todo dia admitido pelo pulo nominal também seria pulado pela decisão posterior.** A entrada exige impressão igual, carimbo válido, batida no dia, previsto positivo e ausência do carimbo legado de pré-adoção. Com batida no dia, o supra não produz `FURO_PRE_ADOCAO`. Com previsto positivo, também fica fora a outra condição que acrescenta marcador à impressão. A condição nominal implica a primeira alternativa de `pular_lavra`. `app/ponto/services/cartorio.py:1657` `app/ponto/services/cartorio.py:1727` `app/ponto/services/cartorio.py:1737` `app/ponto/supra_juiz.py:368` `app/ponto/supra_juiz.py:505`

| Contraexemplo procurado | Resultado |
|---|---|
| **Pré-adoção, previsto zero ou dia sem batida** | O carimbo legado, o previsto zero e `n_bat == 0` barram a entrada antecipada. Marco dispensado fica fora de `n_bat`. A grade ausente tem saída própria, e quem nunca aderiu passa pelo ramo anterior. `app/ponto/services/cartorio.py:1414` `app/ponto/services/cartorio.py:1624` `app/ponto/services/cartorio.py:1636` `app/ponto/services/cartorio.py:1658` |
| **Batida sem par** | Ata anterior com o marco especial, ou ponta candidata na versão que inclui razões, escapa do pulo antecipado. A decisão posterior compara o marco da ata nesses casos. `app/ponto/services/cartorio.py:1640` `app/ponto/services/cartorio.py:1662` `app/ponto/services/cartorio.py:1737` |
| **Teto de hora** | Sem marco vencido, sai em `cedo`. O teto entra na impressão. O recorte só retira colunas faltantes ainda pendentes, preserva as marcas contadas e o previsto, e é aplicado antes do pulo. `app/ponto/services/cartorio.py:519` `app/ponto/services/cartorio.py:962` `app/ponto/services/cartorio.py:1596` `app/ponto/services/cartorio.py:1655` |
| **Competência entregue** | A guarda da ponta executa antes do pulo nominal, inclusive com `forcar=True`. A entrega e o modo de completar status têm caminhos próprios. `app/ponto/services/cartorio.py:1403` `app/ponto/services/cartorio.py:1647` |

## 3. Escritores e leitores

| Dado | Escritor, leitor e significado |
|---|---|
| **`saida_sem_entrada.data`, `hora_tentativa` e `data_evento`** | As duas APIs escrevem o dia julgado da tentativa e o confirmam após gravar a batida. `hora_tentativa` continua sendo a hora local da recepção. A emissão persiste `data_evento` pela abertura da pergunta. O plantio e o P13 leem o dia da pergunta, com a data do contexto como fonte legada. Em `data_hora`, o slot lê o instante declarado. `app/api/views.py:503` `app/api/views.py:628` `app/api/views.py:738` `app/api/views_core.py:617` `app/api/views_core.py:727` `app/chamados/services/disputa_emissao.py:455` `app/chamados/services/materializacao.py:634` `app/chamados/juizes.py:269` `app/chamados/juizes.py:413` |
| **`Batida.timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id`** | A porta grava instante e tipo, a retratação retira a marca do universo apurável e a materialização anota a origem. C6 usa a FK para carregar vínculos e instante/tipo para a janela avulsa. O P13 de hora confirma o dia por PK. O desvio mede minutos locais a partir da meia-noite do **dia julgado**. O fuso padrão da cópia é `America/Sao_Paulo`, com `USE_TZ`. `app/ponto/registro_batida.py:224` `app/ponto/registro_batida.py:336` `app/chamados/services/materializacao.py:1760` `app/chamados/services/carga_pergunta_viva.py:110` `app/chamados/juizes.py:246` `app/chamados/juizes.py:299` `app/chamados/services/desvio_escala.py:59` `app/config/settings/base.py:94` |
| **Dia da batida e piso de adesão** | `turnos.py` produz `Turno.data_turno` e o mapa por PK em ordem de colaborador, instante e PK. O sinal passa o mapa do save ao Cartório. O callback pós-commit relê sem carregar o mapa antigo. Adesão lê o primeiro dia do histórico vivo. Propositor, reconciliador da grade, autópsia, retroativo, supra e abandono consomem o mapa ou o turno conforme a pergunta. `app/ponto/turnos.py:3114` `app/ponto/turnos.py:3169` `app/ponto/signals.py:28` `app/ponto/signals.py:166` `app/ponto/services/cartorio.py:2433` `app/ponto/services/adesao.py:28` `app/ponto/propositor.py:363` `app/ponto/management/commands/reconciliar_grade.py:94` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/management/commands/emitir_furo_retroativo.py:70` `app/ponto/management/commands/supra_juiz.py:118` `app/ponto/management/commands/marcar_abandono_provisorio.py:56` |
| **Grade, ata e impressão** | A grade fornece previsto, colunas, órfãs e cobertura parcial. O Cartório lê também DNA, estado dos chamados e fio vivo. A data civil local limita as marcas vizinhas do hash. O dia julgado define `n_bat`. A porta grava `veredito`, `veredito_via`, `protestos` e `ata`, e carimba `julgada_em` e `impressao`. O Cartório relê esses campos e a folha lê veredito e protestos para retenção. `app/escala/utils.py:1352` `app/ponto/services/cartorio.py:1587` `app/ponto/services/cartorio.py:1623` `app/ponto/services/cartorio.py:1636` `app/ponto/services/cartorio.py:2188` `app/ponto/portas/celula.py:1286` `app/ponto/portas/celula.py:1374` `app/folha/export.py:1430` |
| **Períodos, rubricas e mensal** | O motor publica `dia_da_jornada[id(periodo)]` para os próprios objetos do resultado. A projeção de folga e o DIFF consomem essa identidade. `regras.do_dia` publica no detalhe `previsto_min`, `dia_de_trabalho` e os pares recebidos. O DIFF lê esse detalhe. O fechamento escreve o mensal que o DIFF guardado e a folha leem. `app/ponto/motor_calculo_v2.py:2744` `app/ponto/motor_calculo_v2.py:3011` `app/ponto/calculador/alimentacao.py:377` `app/ponto/calculador/regras.py:767` `app/ponto/management/commands/diff_calculador.py:158` `app/ponto/management/commands/diff_calculador.py:218` `app/ponto/services/fechamento.py:1369` `app/folha/export.py:819` |

## 4. Juízes restantes e motor

**FILA da base.** O inventário ainda tem **35 sítios `J`** e a célula estrutural segue vermelha. Entre eles estão a chave civil de férias no TXT, a herança do motor e a chave civil de `DiaPago` quando falta mapa. Também já existiam a projeção civil para a batida sem turno reclamante e a segunda opinião posicional sobre completude. O diff fornecido deixa `motor_calculo_v2.py` intocado. `app/ponto/tests/test_contract_no_batida_date.py:255` `app/ponto/tests/test_contract_no_batida_date.py:306` `app/ponto/tests/test_contract_no_batida_date.py:329` `app/ponto/tests/test_contract_no_batida_date.py:413` `app/core/contratos_estruturais.py:225` `app/ponto/turnos.py:3114` `app/ponto/propositor.py:277` `x_diff_obra.patch:1`

O P13 usa D/D+1 para carregar candidatas e o juiz por PK para decidir. O `except` existente cobre a obtenção do filtro de origem, e a avaliação do slot fica fora dele. O DIFF exige a chave por identidade, e o núcleo levanta `ValueError` para par com entrada e sem dia. A passada redundante da grade usa o mesmo juiz. `app/chamados/juizes.py:282` `app/chamados/juizes.py:834` `app/ponto/management/commands/diff_calculador.py:173` `app/ponto/calculador/nucleo.py:124` `app/ponto/turnos.py:3378`

## 5. Testes e mutantes [nao verificado]

- **A22 prova o pulo nominal.** A primeira passada classifica e carimba. A segunda exige `(pulados, julgadas) == (1, 0)` e zero chamadas ao classificador, com as mesmas marcas e o mesmo instante. Removi o pulo em memória. A segunda passada ainda pulou a lavra, mas o teste falhou em `assert_not_called()`. A grade e o ORM são dublados nessa fixture. O teste ORM anterior cobre também a troca do instante e a ata com marco especial. `app/ponto/tests/test_dia_da_batida_resto35a8.py:720` `app/ponto/tests/test_dia_da_batida_resto35a8.py:744` `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:82`
- **Os testes dirigidos distinguem comportamento de custo.** O P13 fixa o instante, põe a candidata antes do corte e uma segunda marca depois, e exige a PK certa com e sem carga. Os testes da parcial exigem efeitos distintos na lavra. O propositor mede chamadas dos carregadores em memória. O teste de adiamento prova que o callback descarta o mapa antigo e que `{}` chega intacto no ato imediato, com `julgar_colab` dublado. A projeção de **233 → 224 consultas SQL** fica [nao verificado]. `app/ponto/tests/test_dia_da_batida_resto35a8.py:525` `app/ponto/tests/test_dia_da_batida_resto35a8.py:639` `app/ponto/tests/test_dia_da_batida_resto35a8.py:754` `app/ponto/tests/test_dia_da_batida_resto35a3.py:192` `x_a19_r.md:3`
- **Lacunas.** Retirar só `not pre_adocao_legada` do pulo passou nos recortes nominal e de migração legada. Falta combinar a ata legada de pré-adoção com batida agora atribuída ao dia e impressão nominal igual. A fixture de entrega verifica preservação da ata em memória. Seu contrato de igualdade da impressão usa a impressão aberta pela passada anterior. A a22 também usa a própria primeira impressão, o que prova idempotência e ordem, enquanto os testes da parcial enfrentam a mudança real de classificação. `app/ponto/services/cartorio.py:1658` `app/ponto/tests/test_dia_da_batida_resto35a8.py:200` `app/ponto/tests/test_dia_da_batida_resto35a8.py:525` `app/ponto/tests/test_dia_da_batida_resto35a8.py:709`
- **Execução.** Dos 79 testes do recorte local, 78 passaram diretamente. O teste estrutural restante passou isolado com `SimpleTestCase` adaptado, pois `django.test` falta na cópia. O anexo registra **399** testes Django verdes, os três mutantes mortos e **19.991** testes verdes na volta. Execução Django independente [nao verificado]. `app/core/tests/test_tripwire_contagem_de_pendencia.py:40` `app/ponto/tests/test_dia_da_batida_resto35a8.py:336` `x_red_a22.txt:1` `x_volta_a22.txt:1`

## 6. Folha, TXT e competência

- **O caminho que pode mudar o TXT é a retenção.** Uma relavra de `FURO_PRE_ADOCAO` para `FURO_SEM_COBRANCA` mantém o veredito `furo`, mas perde a dispensa de retenção. A classificação do export usa esse resultado para decidir quem entra. Se a relavra mudar veredito ou ata, a porta também pode agendar recálculo mensal. Em `--apply`, abandono provisório pode abrir falta em outro dia por passar a contar a partir do dia do turno. O efeito na folha depende da aprovação da ausência. `app/ponto/supra_juiz.py:49` `app/ponto/supra_juiz.py:385` `app/folha/export.py:1373` `app/folha/export.py:1084` `app/ponto/portas/celula.py:1073` `app/ponto/portas/celula.py:1124` `app/ponto/management/commands/marcar_abandono_provisorio.py:56` `app/ponto/management/commands/marcar_abandono_provisorio.py:77` `app/ponto/turnos.py:2614`
- **O DIFF e a autópsia mudam números de diagnóstico.** A projeção compartilhada de folga também roda na lavra `oraculo`. Uma chave faltante pode derrubar essa projeção, isolada no savepoint da sombra. O export lê a versão `motor`. A escolha A9 de **360/360**, com a E das 17:00 aberta, está no aval dado e no teste da autópsia. `app/ponto/management/commands/diff_calculador.py:157` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/services/fechamento.py:1473` `app/ponto/services/fechamento.py:1505` `app/folha/porta_export.py:290` `app/ponto/tests/test_dia_da_batida_resto35a3.py:109` `x_lei_a9.txt:1`
- **09/2026 guardada.** O DIFF lê só o mensal gravado e o fechamento mantém a guarda de escrita para a competência guardada. O dado fornecido traz recibos de testes, sem comparação de valores, TXT ou linhas de produção. Valor efetivo de folha, alteração de TXT histórico e efeito sobre competência exportada [nao verificado]. `app/ponto/management/commands/diff_calculador.py:93` `app/ponto/services/fechamento.py:40` `app/ponto/services/fechamento.py:1085` `x_volta_a22.txt:1`

## 12/12 15:41 · sessao 46e7b6ba94de · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED-CERTO e opus verifica a c3 | onde: bin/tests/test_retencao_copias.sh:394

**Execução local.** Os 21 casos passaram na c3 e falharam por asserção contra `f6b306adc`. Os 19 mutantes abaixo também falharam por asserção, cada um em execução isolada. As seções F, G e R do selo de disco passaram. Bateria completa e produção [nao verificado]. `bin/tests/test_retencao_copias.sh:394`, `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`.

| Bloqueio | Cura | Caso do selo |
|---|---|---|
| 1. Limpeza e ponta | Só passam arquivos regulares `.pyc` dentro de `__pycache__`. O Git lista também os ignorados vazios. HEAD e limpeza são reconferidos após o rescaldo, imediatamente antes da baixa. `bin/retencao_disco.py:585`, `bin/retencao_disco.py:873` | `limpeza`, `ponta`. `bin/tests/test_retencao_copias.sh:159`, `bin/tests/test_retencao_copias.sh:320` |
| 2. ORDEM VIVA e vagas | `defeito_raias()` decide o veto da passada. Para `wt-codex-*`, a última abertura da cópia precisa de um `fim` pareado com `0/OK` em `vagas.log`. `bin/retencao_disco.py:538`, `bin/retencao_disco.py:551`, `bin/retencao_disco.py:819` | `raias`, `vagas`. `bin/tests/test_retencao_copias.sh:174`, `bin/tests/test_retencao_copias.sh:184` |
| 3. Uso vivo | Normaliza os argumentos e compara dispositivo e inode. Origem de montagem inconclusiva ou por alias veta a passada antes da primeira baixa. `bin/retencao_disco.py:623`, `bin/retencao_disco.py:642`, `bin/retencao_disco.py:839`, `bin/retencao_disco.py:852` | `argv`, `argv_sem_uso`, `inode`, `montagem`, `origem`. `bin/tests/test_retencao_copias.sh:204`, `bin/tests/test_retencao_copias.sh:215` |
| 4. Plano | Linha repetida ou fora do formato recusa o bloco inteiro. O tamanho publicado é em MiB inteiro. O selo chama o leitor de raspagem indicado pelo publicador. `bin/retencao_disco.py:729`, `bin/retencao_disco.py:860`, `bin/tests/test_retencao_copias.sh:129` | `duplicado`, `formato`, `mascara`. `bin/tests/test_retencao_copias.sh:232`, `bin/tests/test_retencao_copias.sh:270` |
| 5. Trilha | Cada baixa grava na hora os cinco campos que `resumo()` lê. Falha na escrita sobe após a remoção. `bin/retencao_disco.py:878`, `bin/retencao_disco.py:1013`, `bin/retencao_disco.py:1023` | `parcial`, com dois valores de `df` e interrupção antes da segunda baixa, e `escrita`. `bin/tests/test_retencao_copias.sh:283` |
| 6. Teto e data | O saldo é conferido nas leituras e por cópia. A entrada de `wt` registra `adiada pelo teto` mesmo quando recebe saldo zero. A data do bloco é `AAAA-MM-DD`. `bin/retencao_disco.py:507`, `bin/retencao_disco.py:529`, `bin/retencao_disco.py:704`, `bin/retencao_disco.py:846`, `bin/retencao_disco.py:1009` | `teto`, `teto_subprocesso`, `duplicado`. `bin/tests/test_retencao_copias.sh:334`, `bin/tests/test_retencao_copias.sh:345`, `bin/tests/test_retencao_copias.sh:232` |
| 7. Mutantes sobreviventes | A ref de rescaldo existe antes do comando de baixa. O produtor limita a publicação a 60 itens. `bin/retencao_disco.py:847`, `bin/retencao_disco.py:869` | `rescaldo` inspeciona a ref na chamada de remoção. `limite` cria 61 candidatas. `bin/tests/test_retencao_copias.sh:283`, `bin/tests/test_retencao_copias.sh:387` |

O escritor desta cópia grava `abriu` e `fechou` em cinco campos. `wt-codex-*` com essa trilha legada fica conservada. O caso positivo do selo usa uma abertura com caminho absoluto e um `fim` com rc e motivo. `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:749`, `bin/retencao_disco.py:551`, `bin/tests/test_retencao_copias.sh:184`.

O produtor ficou com **447 linhas novas** ante `f6b306adc`, 10 a menos que a c2. O alvo era 300. O diff ficou restrito aos dois arquivos da entrega. `bin/retencao_disco.py:490`, `bin/tests/test_retencao_copias.sh:1`.

### Mutantes isolados

Cada bloco parte da cura entregue e tem caminhos relativos à raiz. O caso indicado caiu com `AssertionError` e rc 1. `bin/tests/test_retencao_copias.sh:394`.

**1. Aceitar qualquer arquivo regular no cache** · `limpeza`, `bin/tests/test_retencao_copias.sh:159`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -591,3 +591,3 @@
         return bool(filhos) and all(_wt_pyc(f, restante) for f in filhos)
-    return stat.S_ISREG(modo) and p.suffix == '.pyc'
+    return stat.S_ISREG(modo)
 
```

**1. Omitir ignorados vazios** · `limpeza`, `bin/tests/test_retencao_copias.sh:159`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -596,3 +596,3 @@
     cmd = lambda *a, **kw: git('-C', str(p), *a, **kw)
-    status = cmd('status', '--porcelain', '-z', '--ignored=matching', '--untracked-files=all',
+    status = cmd('status', '--porcelain', '-z', '--ignored=traditional', '--untracked-files=all',
                  '--ignore-submodules=none').stdout
```

**1. Suprimir a reconferência do HEAD antes da baixa** · `ponta`, `bin/tests/test_retencao_copias.sh:320`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -872,3 +872,2 @@
                         raise WtConserva('diretorio da copia trocado sob flock')
-                    _wt_git(p, sha, branch, git, restante, comum)
                     git('worktree', 'remove', '--', str(p))
```

**2. Ignorar o defeito de raias** · `raias`, `bin/tests/test_retencao_copias.sh:174`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -545,3 +545,3 @@
     defeito = _wt_cmd(restante, cmd, entrada=backlog).stdout.strip()
-    if defeito:
+    if False:
         raise WtConserva(defeito)
```

**2. Aceitar qualquer fecho pareado** · `vagas`, `bin/tests/test_retencao_copias.sh:184`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -575,4 +575,3 @@
                 identidade = abertas.pop(chave)
-                if dados == ['0', 'OK']:
-                    normais.add(identidade)
+                normais.add(identidade)
             elif evento == 'abriu' and not dados:
```

**2. Usar a primeira abertura da cópia** · `vagas`, `bin/tests/test_retencao_copias.sh:184`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -572,3 +572,3 @@
                 abertas[chave] = identidade
-                ultimas[dados[0]] = identidade, datetime.datetime.fromisoformat(hora).timestamp(), obra
+                ultimas.setdefault(dados[0], (identidade, datetime.datetime.fromisoformat(hora).timestamp(), obra))
             elif evento == 'fim' and len(dados) == 2 and chave in abertas:
```

**3. Comparar o argumento sem normalizar** · `argv_sem_uso`, `bin/tests/test_retencao_copias.sh:204`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -642,3 +642,3 @@
     def marca(cam, motivo):
-        normal = os.path.normpath(cam)
+        normal = cam
         usos.setdefault(normal, motivo)
```

**3. Remover a comparação por dispositivo e inode** · `inode`, `bin/tests/test_retencao_copias.sh:204`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -851,3 +851,3 @@
                 ino = os.fstat(fd)
-                motivo = inodes.get((ino.st_dev, ino.st_ino)) or next(
+                motivo = next(
                     (m for cam, m in usos.items() if _wt_sub(cam, str(p))
```

**3. Aceitar alias de montagem** · `montagem`, `bin/tests/test_retencao_copias.sh:215`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -626,3 +626,3 @@
         raise WtConserva(f'montagem sem origem conhecida no host: {dev} {raiz}')
-    if len(locais) != 1 or locais[0][0] != '/':
+    if locais[0][0] != '/':
         raise WtConserva(f'montagem por alias no host: {dev} {raiz}')
```

**3. Tratar origem desconhecida como caminho inofensivo** · `origem`, `bin/tests/test_retencao_copias.sh:215`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -625,3 +625,3 @@
     if not locais:
-        raise WtConserva(f'montagem sem origem conhecida no host: {dev} {raiz}')
+        return '/origem-desconhecida'
     if len(locais) != 1 or locais[0][0] != '/':
```

**4. Aceitar item duplicado em bloco com ID recalculado** · `duplicado`, `bin/tests/test_retencao_copias.sh:232`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -739,3 +739,3 @@
     itens = [(m[1], int(m[2]), m[3]) for m in dados]
-    if (len(itens) > WT_MAX_PLANO or len({x[0] for x in itens}) != len(itens)
+    if (len(itens) > WT_MAX_PLANO
             or datetime.date.fromisoformat(dia).isoformat() != dia or fonte[0] != _wt_bloco(itens, dia)):
```

**4. Descartar linha inválida durante a validação** · `formato`, `bin/tests/test_retencao_copias.sh:232`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -733,3 +733,5 @@
         raise WtConserva('plano seco ausente ou duplicado no RELATO fonte')
-    linhas = fonte[0].splitlines()
+    bloco = ''.join(ln for ln in fonte[0].splitlines(keepends=True)
+                    if not ln.startswith('- ') or WT_ITEM.fullmatch(ln.rstrip('\n')))
+    linhas = bloco.splitlines()
     dia = linhas[2].rsplit(' | ', 1)[-1]
@@ -740,3 +742,3 @@
     if (len(itens) > WT_MAX_PLANO or len({x[0] for x in itens}) != len(itens)
-            or datetime.date.fromisoformat(dia).isoformat() != dia or fonte[0] != _wt_bloco(itens, dia)):
+            or datetime.date.fromisoformat(dia).isoformat() != dia or bloco != _wt_bloco(itens, dia)):
         raise WtConserva('plano seco divergente ou repetido')
```

**4. Voltar a publicar o tamanho em bytes** · `mascara`, `bin/tests/test_retencao_copias.sh:270`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -859,4 +859,4 @@
                 tam = int(_wt_cmd(restante, ['du', '-sxB1', '--', str(p)]).stdout.split()[0])
-                mib = tam // 2**20
-                if mib >= 10**10:
+                mib = tam
+                if mib >= 10**11:
                     raise WtConserva('tamanho fora do formato do plano')
```

**5. Gravar a baixa no formato de sete campos** · `parcial`, `bin/tests/test_retencao_copias.sh:283`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -878,3 +878,3 @@
             if aplicar and registrar_item:
-                registrar_item(('wt', 'remove', 1, tam))
+                registrar_item(('wt', 'remove-item', 1, tam, p.name, sha))
             n, bytes_totais = n + 1, bytes_totais + tam
```

**5. Converter falha de escrita em `FICA`** · `escrita`, `bin/tests/test_retencao_copias.sh:283`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -878,3 +878,7 @@
             if aplicar and registrar_item:
-                registrar_item(('wt', 'remove', 1, tam))
+                try:
+                    registrar_item(('wt', 'remove', 1, tam))
+                except OSError as e:
+                    fica(e, p)
+                    continue
             n, bytes_totais = n + 1, bytes_totais + tam
```

**6. Pular `wt` quando a passada já esgotou o saldo** · `teto`, `bin/tests/test_retencao_copias.sh:334`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -1008,3 +1008,4 @@
         tot.append(('volumes_orfaos', 'medido', n_vol, 0))
-        tot.append(wt())
+        if relogio() < t0 + TETO_PASSADA_S:
+            tot.append(wt())
     finally:
```

**6. Dar ao subprocesso mais tempo que o saldo** · `teto_subprocesso`, `bin/tests/test_retencao_copias.sh:345`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -514,3 +514,3 @@
 def _wt_cmd(restante, args, aceitos=(0,), entrada=None):
-    saldo = _wt_prazo(restante)
+    saldo = max(10, _wt_prazo(restante))
     try:
```

**7. Gravar o rescaldo depois da baixa** · `rescaldo`, `bin/tests/test_retencao_copias.sh:308`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -868,3 +868,2 @@
                         raise WtConserva('item divergente do plano publicado') [nao verificado]
-                    _wt_rescaldo(git, p, sha, dia)
                     _wt_prazo(restante)
@@ -874,2 +873,3 @@
                     git('worktree', 'remove', '--', str(p))
+                    _wt_rescaldo(git, p, sha, dia)
             except erros as e:
```

**7. Retirar o limite de 60 do produtor** · `limite`, `bin/tests/test_retencao_copias.sh:387`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -846,4 +846,2 @@
                 _wt_prazo(restante)
-                if publicar and len(itens) >= WT_MAX_PLANO:
-                    raise WtConserva('adiada pelo limite de 60 copias do plano')
                 if p.name in itens or any(_wt_sub(m, str(p)) for m in montagens):
```

## 12/12 15:41 · sessao 2476ac2d97fa · HE-12X36-1212-1530 · verificador · origem=Code

RESUMO: verde | proximo: escrever os REDs do adendo e ligar a versão de HE ao seletor existente | onde: app/ponto/services/cartorio.py:284

## 1. O bloqueio anterior

**Responde por inteiro.** O 1530 fixa a vigência normal em `2026-11` por `versao_para`, mantém a versão de cada competência anterior quando houver fato novo e manda calcular o devido da 09 em memória com a regra nova. A seleção normal usa a data inicial julgada e o calendário da empresa. O devido excepcional da 09 precisa selecionar explicitamente a regra nova de HE, porque hoje `calcular_devido=True` abre a apuração em memória e a função ainda carece de seleção de versão da HE. [he_12x36_1212_1530.txt:1] [x_conferencia_1505.md:1] [app/ponto/services/cartorio.py:284–303] [app/ponto/janelas.py:22–74] [app/ponto/services/fechamento.py:638–662,777–790,946–978]

A linha **145** citada no aval é a da cópia. No recorte vivo, a **L-124 está na linha 147**, com o mesmo texto pertinente ao horizonte, ao fato novo e ao backfill único. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:145 (p37)] [app/docs/LEIS.md:147 (vivo, x_vivo.md)]

## 2. Versões, impressão e cron

A **RAZAO-DA-SOBRA já é a v5 em `2026-11`**. A lista já admite várias versões no mesmo horizonte, como v2, v3 e v4 em `2026-10`. A validação de importação confere o formato de cada entrada e `versao_para` devolve o maior inteiro aplicável. Acrescentar v6 com o mesmo horizonte e deixar os leitores como estão produz `None` até 08, v1 na 09, v4 na 10 e v6 da 11 em diante. Os predicados `>= 5` da RAZAO e `>= 4` da isenção continuam verdadeiros onde já eram. [app/ponto/services/cartorio.py:161–166,269–303,571–577,1229–1241,1609–1611]

O **bump global** troca `regra:5` por `regra:6` na impressão esperada tanto do ramo `nunca_bateu` quanto do ramo normal. A declaração muda o hash calculado. Na visita seguinte, o hash diferente tira as células elegíveis do pulo por impressão, e a porta existente rejulga e carimba sob as guardas do cartório. O mensal continua com a conta antiga se a única alteração for a declaração. Um carimbo que também mude ata ou veredito pode acionar o mensal pela porta existente. [app/ponto/services/cartorio.py:522–529,1478–1481,1545–1546,1635–1672,2186,2215–2218] [app/ponto/portas/celula.py:1073,1114–1134,1374–1395] [app/ponto/services/fechamento.py:946–978]

- **Custo do bump global.** Uma rodada ordinária do `processar_cartorio --apply` por empresa encontra as impressões vencidas. A rodada seguinte, com os mesmos insumos e após os carimbos, tem zero rejulgamentos atribuíveis ao bump. Se v5 e v6 globais entrarem em duas rodadas distintas, são duas invalidações do estoque. Se ambas estiverem presentes antes da primeira rodada, o máximo já é v6 e há uma invalidação. Dentro de cada rodada já existem a segunda passada condicional sobre reconciliadas e a releitura após emissão. Quantidade real de células, passadas condicionais e duração em produção [nao verificado]. [app/config/crons.py:610–616] [app/ponto/management/commands/processar_cartorio.py:1–14,46–70] [app/ponto/services/cartorio.py:297–303,1117,1148–1155,1204–1216]
- **Limite de lei.** O horizonte 11, por si, é compatível com a L-124. O ADR registra o custo do bump global e reserva o repasse do passado ao **BACKFILL-UNICO**. Um cron novo de varredura para julgar HE contraria a L-060. O bump global também expõe atas alheias ao adendo a um novo julgamento, portanto o seu eventual impacto teria de entrar no DIFF e nas travas da PAR. [app/docs/LEIS.md:94,145 (p37)] [app/docs/LEIS.md:147,159–161 (vivo, x_vivo.md)] [app/docs/PLANO-PADROES.md:70–76] [app/docs/PROMPTS.md:3755 (vivo, x_vivo.md)] [he_12x36_1212_1530.txt:1]

**Desenho para o brief.** Declarar a v6 de HE em `REGRA_VERSOES`, com `2026-11` escrito uma vez, e identificar nessa declaração seu efeito na apuração. Fazer o mesmo `versao_para` selecionar as entradas que interessam a cada leitor. Os leitores de ata pedem a versão do cartório, que segue v5 na 11 em diante. O motor pede a versão aplicável à HE e recebe a v6 a partir da 11. A Pauta e o DIFF podem pedir as duas variantes **só da HE** pelo mesmo caminho em memória. Assim o calendário e a seleção continuam na mesma função, a impressão conserva o significado que já tem, e a HE custa **zero passadas adicionais de cartório**. A Pauta é o ato manual existente. O selo que compara a declaração inteira precisa refletir a nova entrada e provar a seleção pelos dois leitores. [he_12x36_1212_1530.txt:1] [app/ponto/services/cartorio.py:161–166,273–303,1229–1241,1397–1400,1609–1611] [app/docs/PLANO-PADROES.md:70–76] [app/config/crons.py:855–860] [app/ponto/tests/test_o219_versao_da_regra.py:69–96]

## 3. Pauta da 09 e compatibilidade

**Dá para atribuir a diferença pela mesma conta.** Para cada colaborador e rubrica, ler `G` do gravado e calcular `A` e `N` em memória, com os mesmos fatos e instante e variando só a regra de HE. Publicar `G`, `A`, `N`, **cura = `N − A`**, **outras origens = `A − G`** e **diferença total = `N − G`**. Conferir a soma das duas parcelas e incluir rubricas com componentes que se anulam no total. Exemplo de fixture: `G=3 h`, `A=4 h`, `N=6 h` dá `+2 h` da cura, `+1 h` residual e `+3 h` total. O residual mede a diferença já presente com a HE antiga. A causa individual desse residual fica [nao verificado]. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:127,138,159 (vivo, x_vivo.md)] [app/ponto/portas/regen_exportada.py:56–84] [app/ponto/services/fechamento.py:638–662,1366–1380]

O leitor a mudar é **`_medir`** de `pauta_pago_x_devido_exportada`. Hoje ele lê `pago` do mensal gravado, pede só `somente_leitura=True` e compara dois valores. Deve pedir `calcular_devido=True` nas duas leituras de apuração, com `lavrar_dias_pagos=False`, e entregar as duas diferenças por rubrica ao formatador, aos baldes, ao dry e à conferência das pautas existentes. Preservar a lista nominal fechada, a checagem do TXT vigente por empresa e o escritor de cabeça e filhas. DSR é campo do mensal, e os desdobramentos de HE noturna são subconjuntos para conferência. O TXT tem a projeção própria dessas rubricas. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:74–139,151–227] [app/pautas/services.py:113–126] [app/ponto/services/fechamento.py:731,758–790,1359] [app/folha/export.py:388–397,440–469,661–695]

**Sem divergência material no 1530.** A L-124 dá a vigência e a L-113 permite recalcular pelos fatos com a versão aplicável. Na 09, a linha da `GUARDA_COMPETENCIA` somada a um TXT vigente para a empresa protege o mensal e a lavra diária. A leitura excepcional da Pauta produz o devido da L-092 em memória. O adendo conserva o V6, a virada de vínculo da L-132, a janela L-097 e os casos **7, 10 e 14**, com os nove casos **1–6, 8, 9 e 11** como trava. A indenização e sua distribuição continuam sob L-031, L-032 e L-131. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:80–82,117,127,147,154–155,160–161 (vivo, x_vivo.md)] [app/docs/PROMPTS.md:2852,3755 (vivo, x_vivo.md)] [app/ponto/services/fechamento.py:39–53,758–790,1877–1889]

**Verde para construir, com o pouso ainda condicionado.** A sonda registra exposição de **11 colaboradores e 25 dias-colaborador na 09** e **9 colaboradores e 12 dias-colaborador na 11**. A 08 e a 10 vieram “sem linha”. Cobertura integral, valor por rubrica, TXT vigente por empresa no instante do aval e ausência de impacto em outras competências [nao verificado]. Publicar no RELATO o impacto da função real por colaborador e rubrica antes do pouso. Se a medição mostrar efeito além de 09 e 11, o aval manda voltar ao chat. A certificação segue pela matriz e pela bateria. [app/docs/RELATO.md:3550,3564,3647 (vivo, x_vivo.md)] [app/docs/LEIS.md:138,159 (vivo, x_vivo.md)] [app/docs/PROMPTS.md:3755 (vivo, x_vivo.md)] [he_12x36_1212_1530.txt:1] [nao verificado]

## 4. CENSO FECHADO — sítios estáticos do adendo na p37

| Caminho | Leitores e escritores |
|---|---|
| **Vigência e célula** | Declaração `cartorio.py:161–164`, validação `:273–281`, seleção `:284–303`. Duas chamadas de produção a `versao_para` no módulo, contador da RAZAO em `:1232` e cache em `:1397–1400`. O cache alimenta `nunca_bateu` em `:1478–1481`, a razão da ata em `:1609–1611` e a impressão normal em `:1635–1646`. O comando entra em `app/ponto/management/commands/processar_cartorio.py:68–70` e a porta de evento entra em `app/ponto/services/cartorio.py:2400,2485`. Escrita em `app/ponto/services/cartorio.py:1520,1545,2186,2215` pela porta `app/ponto/portas/celula.py:1374–1395`. |
| **Motor e mensal** | Fábrica CCT em `app/core/regua_cct.py:439`, despacho em `app/ponto/motor_calculo_v2.py:4034–4146`. Mensal monta em `app/ponto/services/fechamento.py:946–978` e chama o motor na fatia em `:410–419`. Recalcular por evento entra em `:2155,2188–2206`, com origens em `app/ponto/registro_batida.py:261,431`, `app/ponto/portas/he.py:250,549` e `app/ponto/portas/celula.py:1134`. O mensal copia HE e DSR em `app/ponto/services/fechamento.py:1198–1204,1359`, salva em `:1372–1384` e chama a lavra de `DiaPago` em `:1427–1473`. `app/ponto/services/dia_pago.py:204,374–402` consome os períodos e grava. A versão `oraculo` tem a conta diária própria e a lavra existente em `app/ponto/calculador/regras.py:877–927` e `app/ponto/services/fechamento.py:1489–1517`. |
| **Espelho e demais entradas do mensal do motor** | `autoridade_do_periodo` monta em `app/ponto/services/espelho.py:1139–1155`, usa a apuração por fatia em `:1203–1209` e tem chamada direta no ramo sem vigência em `:1222–1224`. A tela e o PDF chegam por `app/ponto/services/espelho.py:1283`, `app/ponto/views.py:162`, `app/api/views.py:1305` e `app/relatorios/pdf_espelho.py:238–241`. Os totais de folha leem `fechamento_lido` em `app/relatorios/cartao_pela_celula.py:56–65` e `app/ponto/services/fechamento.py:2114–2122`. Outros sítios diretos a conferir são o mensal órfão em `app/ponto/services/fechamento.py:1040–1052` e os diagnósticos em `app/ponto/services/esmeril_espelho.py:172–176`, `app/ponto/management/commands/diff_espelho_alimentacao.py:49–58`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58` e `app/relatorios/management/commands/diff_extrato_parcial.py:68`. |
| **Pauta e TXT** | `_medir` lê a entrega, os valores e o hash em `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139`. `_escrever` formata, trava, deduplica e grava a Pauta em `:143–227`, por `app/pautas/services.py:113–126,176`. O TXT vigente é lido em `app/folha/export.py:661–695` e registrado pela porta de exportação em `app/folha/views.py:264–269` e `app/folha/models.py:174`. |

O censo cobre referências estáticas das portas acima. Chamadas por despacho dinâmico [nao verificado].

### Sítios no motor

| Ramo | Encaixe |
|---|---|
| **HE comum** | Em `MotorBase.calcular_mes`, consumir a jornada decidida no percurso `:2770–2876`, com a associação já julgada do par, da cauda e da virada. Acumular por jornada dentro da fatia, em ordem de entrada, e concluir antes do DSR. Trocar o desconto por par de `Motor12x36.calcular_periodo` em `:3274–3293` somente para ciclo cadastrado `12x36` e classe efetiva `Motor12x36` ou `Motor12x36ComEscala`. A data publicada sozinha é insuficiente como identidade quando o V6 reconhece jornadas distintas. [app/ponto/motor_calculo_v2.py:2709–2718,2738–2841,2871–2876,2990–3000,3274–3293,3951–4022,4034–4099] [app/docs/PROMPTS.md:2852] | [nao verificado]
| **Janela, C9, feriado e folga** | Usar a base líquida elegível que sai de `_janela_do_par` e `_gravar_base_da_he`. Preservar as decisões de HE, os minutos pendentes, a base de saída, o trabalhado e os ramos de C9, dobra e folga. [app/ponto/motor_calculo_v2.py:1619–1710,1984–2046,2877–2916,3179–3225,3249–3267] [app/ponto/janela_he.py:107,150] [app/docs/LEIS.md:117 (vivo, x_vivo.md)] |
| **Pausa suprimida e tolerância** | Aplicar à jornada o limite de `_limite_com_suprimido`, com devolução limitada ao intervalo já abatido no previsto. Aplicar a régua de tolerância vigente uma vez sobre o excesso total e publicar o excesso integral quando passar do limiar. Manter a publicação da indenização pelo caminho da pausa. [app/ponto/motor_calculo_v2.py:2072–2093,2128,2297–2306,3205–3222,3274–3289] [app/ponto/calculador/regras.py:877–882] [app/docs/LEIS.md:80–82,154 (vivo, x_vivo.md)] |
| **Noturno e DSR** | O adicional continua vindo de `_escrever_noturnas`. O subconjunto noturno de HE lê as extras já distribuídas por período e o fim elegível da base via `_aplicar_he_noturna`. O DSR recebe HE50 + HE100 menos a dobra de feriado, conta dias julgados distintos e aplica o divisor existente. [app/ponto/motor_calculo_v2.py:455–498,1164–1198,3050–3074,3227–3230] [app/docs/LEIS.md:83 (p37),119 (vivo, x_vivo.md)] [app/docs/RELATO-ARQUIVO.md:48142] |

## 5. REDs pela regra

Gabaritos de fixtures propostas. `B` é a base líquida elegível para HE e `P` é o previsto líquido. Os controles de igualdade devem passar pela mesma porta real dos casos que mudam. Execução dos REDs e resultados de produção [nao verificado]. [app/docs/LEIS.md:138,159 (vivo, x_vivo.md)] [he_12x36_1212_1505.txt:1]

| Caso | Conta e asserção |
|---|---|
| **Dois pares na mesma jornada** | `B=240+240`, `P=120`. Consumir os 120 no primeiro par. HE por par **120 + 240 = 360 min**, contra **240 min** na p37. Pela faixa diária, **120 HE50 + 240 HE100 comum**. Com direito ao DSR, um dia trabalhado e um repouso no recorte, **6 h** de reflexo, contra **4 h** na p37. [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:119 (vivo, x_vivo.md)] [app/ponto/motor_calculo_v2.py:3050–3074,3274–3293] [app/ponto/calculador/regras.py:911–927] |
| **Cauda após meia-noite e janela** | Jornada julgada em D, pares `19h–23h` e `00h–04h`, com saída elegível para HE até `03h30`, `P=120` e sem ajuste de pausa. **480 min trabalhados**, **300 min noturnos de relógio**, base **240+210** e **330 min de HE**. Os 30 min de ponta seguem a decisão da janela. Atribuir tudo a D e conferir o subconjunto noturno de HE por período. [app/docs/LEIS.md:117,119 (vivo, x_vivo.md)] [app/ponto/motor_calculo_v2.py:1164–1198,2833–2841,3179–3230] |
| **Folga em D+1** | `P(D)=120`, `P(D+1)=0`, `B=240+240` e cauda julgada parte de D. **360 min de HE em D**, um dia trabalhado e **zero crédito em D+1**. Morde tanto a segunda cobrança de `P(D)` quanto a consulta ao previsto do dia civil da cauda. [app/docs/LEIS.md:119 (vivo, x_vivo.md)] [app/ponto/motor_calculo_v2.py:2833–2876,3057–3066,3274–3279] |
| **Um par só** | `B=240`, `P=120`. **120 min HE50**, com igualdade entre versões no mensal e no espelho. [app/docs/RELATO-ARQUIVO.md:48142] [app/ponto/motor_calculo_v2.py:3274–3293] [app/ponto/services/espelho.py:1203–1209] |
| **Jornadas distintas pelo V6** | Dois pares de **240 min**, `P=120` para cada jornada, com separação reconhecida pelo V6. **120 + 120 = 240 min de HE**. Asserir as duas identidades julgadas. Na variante de troca de vínculo da L-132, preservar os **240 min em D e 300 min em D+1** e o alerta de **4 h** de descanso pelo caminho existente. [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo, x_vivo.md)] [app/ponto/motor_calculo_v2.py:2770–2841] |
| **Primeiro par menor que o previsto** | `B=60+240`, `P=120`. Restam 60 min de previsto após o primeiro par. HE **0 + 180 min**, sendo **120 HE50 + 60 HE100 comum**. [app/docs/RELATO-ARQUIVO.md:48142] [app/ponto/calculador/regras.py:877–882,911–927] |
| **Pausa suprimida e tolerância** | Com `B=800`, `P=660`, suprimido publicado de 40 e 30 já abatidos no previsto, limite **690** e **110 min de HE**. Para régua de 10 min e `P=120`, `B=60+70` dá **0**, e `B=60+71` dá **11 min**. Preservar o selo da L-131 de **0/0/30 min** de indenização. [app/ponto/motor_calculo_v2.py:2072–2093,2297–2306] [app/ponto/calculador/regras.py:877–882] [app/docs/LEIS.md:154 (vivo, x_vivo.md)] | [nao verificado]
| **Plantão** | Pela fábrica e pelo mensal, com previsto cadastrado de 480 e dois pares de 300 no ramo comum, conservar **0 + 0 min de HE**. Aplicar por engano a conta da cura daria 120. Manter também o selo do plantão de 24 h com **120 HE50 + 840 HE100**. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3274–3293,3951–3980,4034–4039] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32] |
| **Intermitente** | Pela fábrica e pelo mensal, dois pares `18h–22h` e `23h–03h`, sem previsto. **480 min trabalhados**, **240 min noturnos de relógio**, **0 HE de excesso** e **0 dobra automática** na variante de feriado. Asserir que o caminho novo fica inativo mesmo com a versão 11 vigente. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:2723–2727,4007–4022,4088–4091] [app/ponto/tests/test_intermitente.py:34–38,54–68] |
| **Competências 10 e 11, calendário por empresa** | Repetir `240+240`, `P=120`, em 10 e 11: **240 → 360 min** pela seleção normal. Um fato novo na 10 continua dando **240 min** com a versão dela. Em **20/10**, a empresa com corte **21** ainda está na 10, enquanto a de corte **16** já está na 11. Repetir com cauda após a meia-noite e conferir a seleção pela data inicial julgada. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:147 (vivo, x_vivo.md)] [app/ponto/janelas.py:22–74] [app/ponto/services/cartorio.py:284–303] |
| **Pauta da 09 com TXT vigente** | Na fixture `G=3 h`, `A=4 h`, `N=6 h`, a leitura comum retorna **3 h**, a Pauta mostra **3 h e 6 h**, com **+2 h da cura** e **+1 h de outra origem**. Conferir hash do mensal, linhas de `DiaPago` e TXT idênticos antes e depois. Cobrir dry, deduplicação, convergência e cancelamento entre componentes. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:127,161 (vivo, x_vivo.md)] [app/ponto/services/fechamento.py:758–790,1877–1889] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–227] |

Usei a identificação da p37 fornecida no anexo. A confirmação independente do hash pelo Git está [nao verificado]. A conferência foi estática, sem alterações de arquivo, execução de testes ou acesso a banco. [nao verificado]

## 12/12 15:40 · sessao 96fc04a6a723 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

As duas curas estão na cópia. O relatório reúne o censo de chamadores, os RED e a mensagem de commit. [app/r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-144829/app/r.md:1) [nao verificado]

- **Sombra.** `--bloco` devolve `1` depois de gravar `FALHOU`. Com `OK`, devolve `0` e publica a captura depois do carimbo. [bin/sombra.sh](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-144829/bin/sombra.sh:526)
- **Placar.** O consumidor global exige todas as empresas declaradas. O consumidor por empresa exige a sua. Dependências globais são consultadas em `-`, inclusive os elos encadeados sem horário próprio. Corrida ausente ou com erro quebra a dependência. `rc=2` passa. [pipeline_placar.py](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-144829/app/core/management/commands/pipeline_placar.py:112)

O selo de host e os quatro testes isolados do placar passaram com a cura. Os sete mutantes falharam por asserção ao devolver `0` após `FALHOU`, consultar só `-` para o consumidor global, exigir todas as empresas de um consumidor por empresa, ignorar corrida ausente, aceitar erro, rejeitar `rc=2` ou consultar uma dependência global pela empresa. O relatório identifica o teste que rejeitou cada mutante. [RED e mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-144829/app/r.md:16) [nao verificado]

A prova do placar usou uma base Django dublada. Suíte Django, certificações do Code e do opus, execução no host e efeitos em produção [nao verificado]. [Limites da prova](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-144829/app/r.md:32) [nao verificado]

## 12/12 15:39 · sessao 48c0c4507095 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho 1 | proximo: Code rodar a suíte completa e os REDs, depois opus verificar | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

A p38 está gravada na cópia. Passaram **117 testes dos leitores**, **51 testes de motor e pareamento em memória** e **54 testes das catracas e do contrato de atribuição**. Na bateria de eventos, passaram **46 de 47**. O caso restante parou no import de `django.db`. A suíte com banco, as lavras de integração e o DIFF em sombra ficam **[nao verificado]**. `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/tests/test_par_pelo_turno_p36.py:39` · `app/ponto/tests/test_contract_no_batida_date.py:468` · `app/ponto/tests/test_juiz_unico_eventos.py:480`

O vermelho reservado do DSR continua com a asserção de **2 h**. O anexo registra **4 h** na p37 e **6 h** pela conta que consome o previsto uma vez por jornada. Comparei com a base e confirmei que o teste e o corpo de `Motor12x36.calcular_periodo` são idênticos. `app/ponto/tests/test_ramo2_heranca_vao.py:501` · `app/ponto/tests/test_ramo2_heranca_vao.py:515` · `app/ponto/motor_calculo_v2.py:3194`

### 1. Importação de folgas

**Regra.** Pela L-085, a madrugada pode pertencer à jornada da véspera. Na ausência de célula, a previsão vem do vínculo e a consulta de folgas cobre o mês inteiro. **Sítio e cura.** A produção chama a porta que existe. O apoio comum e os dublês de OS6 e Razão substituíam o módulo sem expor essa porta. Completei os três e ajustei a assinatura do predicado de trabalho no dublê do detector C4, erro que apareceu depois do import. As asserções dos leitores passaram, inclusive os dois casos S144 em memória. A mesma carga serve a consulta singular, o lote e o julgamento de eventos. `app/docs/LEIS.md:117` · `app/escala/alimentacao.py:83` · `app/ponto/tests/dia_batida_c1_apoio.py:140` · `app/chamados/tests/test_os6_relogio_memoria.py:603` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:174` · `app/ponto/tests/test_dia_batida_leitores_c4.py:79` · `app/ponto/turnos.py:3211` · `app/ponto/turnos.py:3474`

### 2. Minutos e rubricas

**Regra.** O art. 58 §1 dá a tolerância de **5 min por marcação e 10 min no dia**. Pelo art. 71, pelas L-031 e L-032 e pelo aval do comboio, a duração padrão de **60 min** também é cadastro. Com a flag desligada e sem batida de pausa, essa duração sai do trabalhado. A indenização depende da flag. A L-093 limita a pontualidade ao previsto menos o trabalhado real, e a L-097 rege as pontas e a classificação da cauda. `app/ponto/tests/test_o280_bateria_da_lei.py:456` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:111` · `app/docs/LEIS.md:115` · `app/docs/PROMPTS.md:3651`

As trincas são **trabalhado / desconto de pausa / indenização**, em minutos. A coluna p35 reconstrói a conta anterior. A p37 usa os valores do anexo e a conta do publicador nos ramos em que a primeira falha interrompeu o teste. A execução integral dos casos de integração em ambas as versões fica **[nao verificado]**. `app/ponto/juiz_batida.py:152` · `app/ponto/motor_calculo_v2.py:2150`

| Caso | Dia e pausa no cadastro original | p35 | Regra e p37 |
|---|---|---:|---:|
| Ramo2b R1/R2/R5/R6 | Comum, duração 60, sem batida de pausa, flag desligada. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:81` | 710/0/0 | 650/60/0 |
| Ramo2b R3/R4 com recorte, R4 autorizado | Comum, mesma configuração. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:90` | 720/0/0 e 750/0/0 | 660/60/0 e 690/60/0 |
| Ramo2b R7, par principal, fragmento e marco noturno | Comum, duração 60, flag desligada. O fragmento de 295 min fica fora da régua de pausa do par principal. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113` | 746/0/0, 295/0/0 e 750/0/0 | 686/60/0, 295/0/0 e 690/60/0 |
| Ramo2b R8, Comercial e Partido | Comum, flag desligada. R8 e Comercial têm duração 60 e nenhuma pausa batida. O Partido tem janela e vão batido, com 270 no P2 e o vão já entre os blocos. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:127` | 800/0/0, 570/0/0 e 270/0/0 | 740/60/0, 510/60/0 e 270/0/0 |
| Noturno V4, atraso após meia-noite, noite comum e par principal da madrugada | Comum, duração 60, sem batida de pausa, flag desligada. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:73` | 469/0/0, 720/0/0 e 746/0/0 | 409/60/0, 660/60/0 e 686/60/0 |
| Janela HE, padrão/recusa/outro dia, autorizado e duas pontas autorizadas | Comum, duração 60, sem batida de pausa, flag desligada. `app/ponto/tests/test_janela_he_saida.py:256` | 720/0/0, 740/0/0 e 735/0/0 | 660/60/0, 680/60/0 e 675/60/0 |
| Relógio riscado, diurno e virada | Comum, duração 60, sem batida de pausa, flag desligada. `app/colaboradores/tests/test_relogio_riscado_calendario.py:130` | 720/0/0 e 726/0/0 | 660/60/0 e 666/60/0 |
| S6 intermitente | Comum e feriado, duração 60, sem batida de pausa, flag desligada. `app/ponto/tests/test_s6_intermitente_feriado.py:116` | 720/0/0 | 660/60/0 |
| S6 12x36 em dobra | Feriado, duração 60, sem batida de pausa. `app/ponto/tests/test_s6_intermitente_feriado.py:169` | Ligada 720/0/60, desligada 720/0/0 | Ligada 720/0/60, desligada 660/60/0 |
| Abono parcial, controle 06:00–15:00 | Comum, duração padrão 60, sem batida de pausa, flag desligada. `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:183` | 480/0/0 | 420/60/0 |
| Feriado sem limite, V1 com flag desligada | Feriado, duração 60, sem batida de pausa. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:382` | 540/0/0 | 480/60/0 |
| Espelho app, fonte dos totais | Comum, duração 60, sem batida de pausa, flag desligada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:91` | 721/0/0 | 661/60/0 |

**Sítio e cura.** Os gabaritos de Noturno V4, Janela HE, Relógio Riscado, S6 e V1 passaram a cobrar o líquido. No Ramo2b, declarei **duração zero** para preservar os controles de HE autorizada de um cadastro sem pausa. No Abono, a mesma declaração preserva o teste que distingue **240 min de ponta** do **teto de 180 min** pela L-093: `720 − (480 + 60) = 180`. No Espelho, a foto gravada ficou em **10,0 h** para continuar divergindo das **11,0 h** que a célula exibe. A releitura, a lavra e o cartão leem essas publicações. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:188` · `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:55` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:96` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/dia_pago.py:167` · `app/relatorios/cartao_pela_celula.py:42`

### 3. Vigência e escritor do C10

**Regra.** Só um vínculo que cobre o dia pode declarar sua previsão. **Sítio e cura.** Os dois `_Vinculo` de teste declaravam trabalho sem vigência. Completei `data_inicio`, `data_fim` e `ativa`. No C10, o `kwargs` de `None` era secundário ao import de folgas. Com a alimentação corrigida, a asserção original passou e o escritor recebeu o dia do turno e o instante da saída. Os dublês de vigência também são usados pelos controles de DNA e de pontualidade da Zona 5. `app/escala/alimentacao.py:213` · `app/ponto/tests/test_motor_pareia_pelo_dna.py:46` · `app/ponto/tests/test_turno_partido_zona5_marcos_do_vinculo.py:22` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/services/triagem_batida.py:257`

### 4. Catracas

**Regra.** O pareador julga o dia da jornada. As datas civis já carregadas delimitam a consulta de previsão. **Sítio e cura.** A p37 repetia a projeção no histórico e no motor. Agora o histórico reaproveita as datas já carregadas por PK. A porta mensal do motor consulta a previsão quando o pareador pede as bordas de um dia, e a porta direta reaproveita as datas de seu recorte. A catraca passou com **53 derivações** e o registro por sítio passou sem edição. Registrei `folgas_do_periodo` na composição, pois a p37 já havia acrescentado essa chamada. Os leitores são o mensal, o vigia, o histórico singular e o lote. `app/docs/LEIS.md:117` · `app/ponto/turnos.py:3306` · `app/ponto/turnos.py:3353` · `app/ponto/motor_calculo_v2.py:541` · `app/ponto/motor_calculo_v2.py:1005` · `app/ponto/management/commands/vigiar_motor_autoridade.py:65` · `app/core/tests/test_medida_turno_do_par.py:135` · `app/ponto/tests/test_contract_no_batida_date.py:468`

### 5. C9 e atribuição no card

**Regra.** Pela L-020 e pela L-085, o DNA vale no seu dia e o teto usa as bordas do dia julgado. **Sítio e cura.** No P3, completei o vínculo para declarar o dia do par. O DNA do dia seguinte continua na fixture e o teste passou com **540 min contra teto de 480**. No card, declarei por célula o trabalho de **31/08** que a fixture esperava. Reproduzi em memória a atribuição das três PKs: a entrada de **06:57** ficou em **31/08** e as duas marcas do par fechado ficaram em **01/09**. A execução do payload com Django e banco fica **[nao verificado]**. A tela do espelho e o app leem o mapa publicado. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:117` · `app/ponto/tests/test_par_pelo_turno_p3.py:12` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:291` · `app/ponto/services/espelho.py:519` · `app/api/views.py:1418`

### Mutantes da produção

Os dois patches passaram em `git apply --check` na raiz. Executei as mutações em memória. O primeiro apaga a consulta da previsão no mensal e o P3 falha com **C9 ausente**. O segundo apaga a alimentação dos candidatos no histórico e o P36 perde o C9 no diurno e atribui a madrugada a **21/11 em vez de 20/11**. `app/ponto/tests/test_par_pelo_turno_p3.py:30` · `app/ponto/tests/test_par_pelo_turno_p36.py:65`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1034,5 +1034,5 @@
         else:
             # O pareador já tem o dia para consultar as bordas, inclusive as da véspera.
-            return _MarcosComPrevisao(marcos, prever)
+            return marcos
         for dia in candidatos - marcos.keys():
             bordas = prever(dia)
```

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3353,5 +3353,5 @@
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
                                       escalas_ata, batidas[-1].timestamp, lambda dna=dna: dna,
-                                      dias_das_marcas=set(dias_civis.values()), folgas=folgas)
+                                      dias_das_marcas=set(), folgas=folgas)
         dias = _dia_das_batidas_puro(turnos, dias_civis)
         if pad is not None:
```

## 12/12 15:33 · sessao 94179281347a · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar o RED-CERTO e a sessão operadora rodar o DIFF c89 | onde: app/ponto/tests/test_projecao_lavrada_db_default.py:8, app/scripts/folha_c21_sessao.sh:125

**A. DEFAULT no banco.** O model e a própria 0079 declaram `db_default=False`. As declarações do campo coincidem na comparação por AST. `makemigrations --check --dry-run` parou no import de `django.core`. O INSERT, o catálogo PostgreSQL e a morte dos mutantes ficam [nao verificado]. `app/ponto/models.py:469`, `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13`, `app/manage.py:11`.

`padrao=Parallel Change / Expand-Contract (EXPAND)`. `app/docs/GLOSSARIO.md:19`.

**B. Sonda c89.** O relatório inclui 11/2026 para as empresas 2, 3 e 4 e acrescenta as competências alcançadas pelos eventos. Traz GRAVADO, HOJE e NOVO por empresa, PK de colaborador e rubrica, com contagem de colaboradores que mudam e total em horas. Evento morto, fila sem progresso, pedido previsto ausente ou falha de colaborador encerram a sonda com RC diferente de zero. `app/ponto/tests/folha_c89_sonda.py:173`, `app/ponto/tests/folha_c89_sonda.py:232`, `app/ponto/tests/folha_c89_juntar_diff.py:30`, `app/scripts/folha_c21_sessao.sh:97`.

| Ato | Função efetivamente chamada |
|---|---|
| Municipal e nacional | `Feriado.objects.create`, a mesma chamada da tela. `app/core/views_config.py:83`, `app/ponto/tests/folha_c89_sonda.py:334` |
| Template | `salvar_tipo`. `app/escala/views_wizard.py:109`, `app/escala/services/cadastro_tipo.py:141`, `app/ponto/tests/folha_c89_sonda.py:350` |
| Regime | `atualizar_empresa`. `app/colaboradores/views.py:547`, `app/colaboradores/services/estrutura.py:19`, `app/ponto/tests/folha_c89_sonda.py:364` |
| Régua sindical | `_salvar_sindicato_e_enfileirar`. `app/core/views_config.py:260`, `app/core/views_config.py:339`, `app/ponto/tests/folha_c89_sonda.py:369` |
| Convenção | `desativar`. `app/core/views_config.py:433`, `app/core/services/aplicacao_convencao.py:146`, `app/ponto/tests/folha_c89_sonda.py:376` |

A migração temporária cobre **ponto 0079 e escala 0046**. A sonda chama `consumir_eventos_celula` até esvaziar a fila, usa `hash_do_gravado` por colaborador na 09/2026 e confere a reversão de cada ato e o catálogo após o rollback externo. O DIFF, os hashes e a reversão na sombra ficam [nao verificado]. `app/ponto/tests/folha_c89_sonda.py:32`, `app/ponto/tests/folha_c89_sonda.py:48`, `app/ponto/tests/folha_c89_sonda.py:100`, `app/ponto/tests/folha_c89_sonda.py:214`, `app/ponto/tests/folha_c89_sonda.py:442`.

**Arquivos entregues**

- `app/ponto/models.py:469` e `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13` — DEFAULT persistente.
- `app/ponto/tests/test_projecao_lavrada_db_default.py:8` — INSERT e catálogo.
- `app/scripts/folha_c21_sessao.sh:9` — SHA de HOJE por argumento e saída `diff_frota_c89`.
- `app/ponto/tests/folha_c89_sonda.py:173` e `app/ponto/tests/folha_c89_juntar_diff.py:117` — execução e relatórios.
- `app/ponto/tests/folha_c20_custo_e_diff.py:492` — permite importar a previsão do template sem disparar a sonda anterior.

**Labels de `manage.py test`**

- `ponto.tests.test_projecao_lavrada_db_default.ProjecaoLavradaDbDefaultTest.test_insert_da_main_sem_a_coluna_grava_false` — `app/ponto/tests/test_projecao_lavrada_db_default.py:9`.
- `ponto.tests.test_projecao_lavrada_db_default.ProjecaoLavradaDbDefaultTest.test_o_default_mora_no_catalogo_do_banco` — `app/ponto/tests/test_projecao_lavrada_db_default.py:28`.

Os labels `ponto.tests.test_folha_online_defasagem_c13`, `ponto.tests.test_folha_online_defasagem_c21`, `ponto.tests.test_folha_online_defasagem_c26`, `ponto.tests.test_folha_online_defasagem_c27_sonda` e `ponto.tests.test_folha_online_defasagem_c28` somaram **41 testes locais OK** por `unittest`. Também conferi a montagem do DIFF com dados sintéticos e o dreno com dublês. `app/ponto/tests/test_folha_online_defasagem_c21.py:12`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:20`, `app/ponto/tests/folha_c89_juntar_diff.py:71`, `app/ponto/tests/folha_c89_sonda.py:173`.

**Mutantes de A**

Os dois blocos passaram em `git apply --check` na raiz. O mutante da **0079** apaga o DEFAULT do banco. O RED esperado é a violação de `NOT NULL` no INSERT que omite a coluna, após criar a linha de origem com valor explícito. O teste do catálogo também deve falhar. `app/ponto/tests/test_projecao_lavrada_db_default.py:14`, `app/ponto/tests/test_projecao_lavrada_db_default.py:24`, `app/ponto/tests/test_projecao_lavrada_db_default.py:32`.

```diff
diff --git a/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py b/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
--- a/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
+++ b/app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py
@@ -12,3 +12,3 @@
             name='projecao_lavrada',
-            field=models.BooleanField(default=False, db_default=False, editable=False),
+            field=models.BooleanField(default=False, editable=False),
         ),
```

O mutante do **model** apaga o `db_default` declarado no campo. A asserção de paridade com o catálogo deve falhar em `app/ponto/tests/test_projecao_lavrada_db_default.py:34`.

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -469,3 +469,3 @@
     # db_default: o codigo velho (entre o migrate e o reload da cadeia, ou depois de um desfazer) insere sem a coluna.
-    projecao_lavrada = models.BooleanField(default=False, db_default=False, editable=False)
+    projecao_lavrada = models.BooleanField(default=False, editable=False)
     semanas_dsr_ok = models.IntegerField(default=0, verbose_name="Semanas DSR OK")
```

**Comando exato para a sessão operadora** (`app/scripts/folha_c21_sessao.sh:7`)

```bash
bash /home/ronald/wt-codex-folha-online-defasagem-do-gravado-151858/app/scripts/folha_c21_sessao.sh /home/ronald/saas-hasner /home/ronald/wt-codex-folha-online-defasagem-do-gravado-151858 f6b306adc647f089622df62eaee818a5cba07670
```

## 12/12 15:33 · sessao 2c02297d7445 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: construir os REDs e ligar a versao da HE ao mensal, ao espelho e a Pauta | onde: app/ponto/services/cartorio.py:162

### 1. Bloqueio do 1505

**O 1530 responde por inteiro.** A vigência normal começa na competência **11/2026 de cada empresa**, resolvida por `versao_para` com o dia inicial julgado da jornada. Abaixo de 11, fato novo segue pela porta normal e usa a regra anterior da HE. Na 09 com TXT vigente, a Pauta pede explicitamente a versão nova em memória com `calcular_devido=True`, enquanto a leitura comum devolve o gravado e a guarda veta a escrita. O argumento `calcular_devido` já abre a leitura em memória. A seleção explícita da versão é a ligação que falta construir. [he_12x36_1212_1530.txt:1] [app/ponto/services/cartorio.py:284–303] [app/ponto/janelas.py:36–75] [app/ponto/services/fechamento.py:638–662,758–790,1877–1889,2188–2206]

A referência `LEIS.md:145` identifica a L-124 **na p37**. No recorte vivo anexado, ela está em **`app/docs/LEIS.md:147`**. O texto pertinente conserva o horizonte para frente, a foto anterior até fato novo e o backfill único. [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:145 (p37)] [app/docs/LEIS.md:147 (vivo, x_vivo.md)]

### 2. Versões, impressão e cron

**A versão 5 da RAZAO-DA-SOBRA já tem horizonte `2026-11`.** A lista também tem três versões com o mesmo horizonte `2026-10`. O validador confere cada par no import e `versao_para` escolhe o maior número elegível. Com uma entrada simples `(6, '2026-11')`, o retorno em 11+ passaria de 5 para 6. A razão da sobra continuaria habilitada pelo `>= 5`, inclusive no contador de atas com sobra. [app/ponto/services/cartorio.py:161–166,269–303,1229–1240,1608–1612]

**Com essa entrada simples, mudariam o hash e a fila de rejulgamento.** A versão entra como `regra:<n>` nas impressões do ramo comum e do ramo sem adesão. A impressão diferente derruba o atalho que pula a ata em dia. No próximo julgamento, as células passadas elegíveis de 11 em diante com carimbo antigo seriam rejulgadas e recarimbadas, inclusive as alheias à HE. As guardas da própria lavra continuam valendo. A declaração por si só deixa a conta mensal da HE como está, pois o motor ainda recebe o dia julgado sem receber a versão da HE. [app/ponto/services/cartorio.py:522–529,1478–1493,1635–1672,2186–2217] [app/ponto/portas/celula.py:1374–1395] [app/ponto/services/fechamento.py:946–978] [app/ponto/motor_calculo_v2.py:2871–2876,3274–3293]

**Custo do bump simples.** Uma rodada normal de `processar_cartorio --apply` cobre a fila de células passadas, com **três execuções configuradas**, uma por empresa, às **06h27, 06h29 e 06h31**. A primeira passagem que alcançar cada célula com carimbo antigo absorve o rejulgamento. Dentro da execução, a segunda passada B5.3b continua condicionada às células reconciliadas, e a releitura O222 tem seu próprio gatilho. A vigia de hora também pode alcançar candidatas de hoje e ontem pela mesma porta. Quantidade efetiva de células, repasses e duração em produção [nao verificado]. A L-124 permite o alcance em 11+, mas o ADR descarta o bump global como desenho para uma mudança que dispensa relavrar a frota. [app/config/crons.py:17,29–33,367,614–616,1936–1945] [app/ponto/management/commands/processar_cartorio.py:45–70] [app/ponto/services/cartorio.py:1117–1158,1181–1217] [app/ponto/services/vigia_de_hora.py:158–183] [app/docs/LEIS.md:147 (vivo)] [app/docs/PLANO-PADROES.md:70–76]

**Desenho para construir.** Declarar a v6 da HE com `2026-11` em `REGRA_VERSOES` e dar a `versao_para` uma seleção por finalidade, sobre a mesma declaração e o mesmo `janela_atual`. Os leitores de ata, impressão e contador continuam recebendo a versão aplicável à célula, hoje v5 em 11+. O motor passa a ler a versão da HE pelo início já julgado e pela empresa do cálculo. A Pauta informa explicitamente a versão em modo de leitura. São **zero passadas extras de cron e zero rejulgamentos de ata provocados pela versão da HE** nesse desenho. O mesmo seletor serve os dois usos, com um único horizonte declarado para a HE. [he_12x36_1212_1530.txt:1] [app/ponto/services/cartorio.py:161–166,284–303,1229–1240,1397–1400,1478–1480,1608–1612,1635–1641] [app/ponto/services/fechamento.py:410–419,638–662] [app/ponto/services/espelho.py:1203–1224]

### 3. Pauta e impacto por rubrica

**Dá para medir pela mesma conta.** Por colaborador e rubrica, colher `G` do gravado, `A` do devido com a regra anterior e `N` do devido com a nova. Na 09 com TXT vigente, **as duas** chamadas de devido precisam de `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`, com a mesma alimentação e o mesmo instante de referência. `N − A` é a cura, `A − G` é a diferença de outra origem e `N − G` é a diferença total. Essa decomposição já existe em `diff_frota.somar`. O `diff_frota.medir` atual ainda chama a leitura comum nos dois lados, portanto na 09 guardada precisa receber a leitura explícita do devido para servir a este ato. [app/ponto/services/diff_frota.py:7–22,84–88,101–126] [app/ponto/portas/regen_exportada.py:77–84] [app/ponto/services/fechamento.py:638–662,731,777–790,1366–1372]

O leitor a mudar é **`Command._medir`**. A seleção de campos deve considerar os dois deltas, inclusive quando se anulam. Por exemplo, `G=5 h`, `A=4 h`, `N=5 h` tem **−1 h de outra origem e +1 h da cura**, com total zero. O formato atual, que seleciona só `pago × devido`, esconderia a rubrica. `_escrever` deve levar a atribuição às filhas e à reversão pelo fluxo existente, que confere o hash do mensal, trava a linha e deduplica a Pauta. O hash do comando cobre `FechamentoMensal`. O RED deve conferir também `DiaPago` e o TXT vigente. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–167,178–220,229–245] [app/pautas/services.py:113–126] [app/ponto/portas/regen_exportada.py:56–74] [app/ponto/services/fechamento.py:1427–1436] [app/folha/export.py:661–679]

### 4. Conferência com a lei e o contrato

**Zero divergências impeditivas no texto do 1530.** A L-124 governa a versão e a L-113 governa o recálculo por fato novo fora da guarda. Com linha na guarda e TXT vigente, vale o veto da 09, e a Pauta leva pago e devido ao DP. O adendo conserva os casos **7, 10 e 14** e as nove travas **1–6, 8, 9 e 11**. O consumo único usa a jornada do V6, preservando o separador por classe, o C9 e o fecho em 26 h. A troca de vínculo separa as jornadas pela L-132. A pausa indenizada segue L-031/L-032/L-131 e a elegibilidade de HE segue L-097. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1530.txt:1] [app/docs/PROMPTS.md:2852,3755 (3755 no vivo)] [app/docs/LEIS.md:117,119,127,147,154–155,160–161 (vivo)] [app/docs/LEIS.md:79–80 (p37)]

O dado raspado prova **exposição** de **11 colaboradores e 25 dias-colaborador na 09**, e **9 colaboradores e 12 dias-colaborador na 11**. Na 08 e 10 o registro diz “sem linha”. Cobertura integral, zero explícito, cortes reais das empresas, valores por rubrica e efeito nas demais competências [nao verificado]. O pouso exige publicar no RELATO o DIFF da função real por colaborador e rubrica na 09 e na 11. Movimento além delas volta ao chat antes do pouso. A matriz e a bateria certificam a conta pela regra. [app/docs/RELATO.md:3550,3564 (vivo)] [he_12x36_1212_1505.txt:1] [he_12x36_1212_1530.txt:1] [app/docs/LEIS.md:138,159 (vivo)] [nao verificado]

### 5. Brief para o construtor

**Censo fechado das referências estáticas diretas no caminho da fatia.** Despacho dinâmico e execução em produção [nao verificado].

| Dado | Leitores e escritores |
|---|---|
| Vigência e ata | `REGRA_VERSOES` tem uma declaração, um validador de import e um seletor. As duas chamadas diretas de `versao_para` no caminho de produção são o contador de sobras e `_regra_do_dia`. Este alimenta as duas impressões e a inclusão da razão na ata. `carimbar` persiste a impressão junto da lavra. [app/ponto/services/cartorio.py:161–166,273–303,1229–1240,1397–1400,1478–1480,1520,1609–1612,1635–1641,2186–2217] [app/ponto/portas/celula.py:1374–1395] |
| Jornada e motor | O pareamento fornece o `Turno` às pontas. `MotorBase.calcular_mes` resolve o dia e a virada, passa o par à conta e publica `dia_da_jornada`. Os dois chamadores de `apurar_por_fatia` são mensal e espelho. O mensal tem releitura de órfãs sem escala, e o espelho tem caminho sem fatia. Os outros chamadores diretos do mensal do motor são o esmeril e os comandos de diagnóstico indicados. [app/ponto/services/fechamento.py:414–419,976–978,1040–1052] [app/ponto/services/espelho.py:1203–1224] [app/ponto/motor_calculo_v2.py:2673–2689,2759–2819,2871–2876,3138–3143] [app/ponto/services/esmeril_espelho.py:172–176] [app/relatorios/management/commands/diff_extrato_parcial.py:68] [app/ponto/management/commands/diff_espelho_alimentacao.py:58] [app/ponto/management/commands/vigiar_motor_autoridade.py:58] |
| Mensal, DiaPago e TXT | Batida e decisão de HE chamam o recálculo por evento. O fechamento deriva os campos, salva o mensal e chama `DiaPago.lavrar` com os mesmos períodos e o reflexo. DiaPago agrega pelo dia publicado e grava no escritor existente. Cartão e tela leem pela porta do fechamento, PDF e app delegam ao espelho, e o TXT lê os campos do fechamento pela montagem de exportação. [app/ponto/registro_batida.py:256–262] [app/ponto/portas/he.py:249–250] [app/ponto/services/fechamento.py:1198–1204,1357–1380,1427–1452,2114–2122,2199–2206] [app/ponto/services/dia_pago.py:204–218,390–402] [app/relatorios/cartao_pela_celula.py:56–65] [app/ponto/services/espelho.py:1283,1344–1351] [app/relatorios/pdf_espelho.py:238–241] [app/api/views.py:1305] [app/folha/export.py:823–843] [app/folha/views.py:234–266] | [nao verificado]
| Pauta | `_medir` lê entrega, gravado e devido. `_escrever` usa o escritor de Pautas para cabeça e filhas. O Plano de Folgas usa `calcular_devido` por outra porta, sem a seleção explícita desta cura. O comando da Pauta é um ato manual por competência e lista fechada. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:90–139,151–220] [app/escala/folgas.py:835–853] [app/config/crons.py:855–860] |

**Sítios exatos no motor.**

- **HE comum e agrupamento.** A subtração repetida está em `Motor12x36.calcular_periodo`. Na versão nova, fechar a conta da jornada antes do bloco de DSR de `MotorBase.calcular_mes`. Usar os pares, a continuidade e o dia que o julgamento já resolveu. A chave precisa distinguir duas jornadas que compartilham uma data e conservar a cauda que o juízo ligou à primeira. Restringir a cura ao ciclo cadastrado `12x36` pelas classes efetivas `Motor12x36` e `Motor12x36ComEscala`. Plantão chama o método diretamente e Intermitente o herda. [app/ponto/motor_calculo_v2.py:2673–2689,2759–2819,2871–2876,2914–2916,2987–2994,3269–3293,3977–4022,4081–4099,4122–4135] [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)]
- **Janela e pausa suprimida.** Ler a base líquida já apurada pela janela e pelo recorte da pausa. Consumir um limite `previsto + min(suprimido elegível, pausa já descontada do previsto)`. C9, folga trabalhada, falta de previsto e dobra continuam nas portas próprias. A cauda pendente permanece no trabalhado e no noturno, e sua elegibilidade para HE continua na L-097. [app/ponto/motor_calculo_v2.py:1619–1665,1675–1699,1984–2046,2072–2092,3181–3225,3249–3279] [app/docs/LEIS.md:80 (p37),117,154 (vivo)]
- **Tolerância, noturno e DSR.** Aplicar a tolerância cadastrada sobre o excedente da jornada uma vez. Distribuir o excedente nos períodos em ordem cronológica, conservando a classificação HE50/HE100 e o escritor de HE noturna. `_escrever_noturnas` continua dono do adicional do tempo trabalhado. `_aplicar_he_noturna` recebe a HE definitiva na base elegível. O DSR soma as HE da semana pelo dia julgado, exclui a dobra e conta os dias trabalhados distintos. [app/ponto/motor_calculo_v2.py:455–497,1164–1197,2297–2306,3050–3074,3278–3293] [app/docs/PROMPTS.md:3635] [app/docs/RELATO-ARQUIVO.md:48142]

**Casos RED propostos.** Os números abaixo são gabaritos de fixture. `P` é o previsto líquido e as bases já passaram pela janela e pelas pausas da fixture. [app/docs/LEIS.md:138,159 (vivo)] [app/ponto/motor_calculo_v2.py:3181–3225]

| Caso | Conta e asserção |
|---|---|
| Dois pares da mesma jornada | `P=120`, bases `240+240` → HE `120+240=360 min`. Na p37, a subtração por par dá `120+120=240`. Com um dia trabalhado, um repouso e direito ao reflexo, **4 h → 6 h** de DSR. Conferir a HE por período usando o degrau atual. [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:119 (vivo)] [app/ponto/motor_calculo_v2.py:3050–3074,3274–3293] |
| Cauda após a meia-noite e folga no dia seguinte | `20h–00h` e `01h–05h`, ambos julgados em D, `P(D)=120`, `P(D+1)=0`. Com bases integrais, **360 min de HE** em D, **360 min noturnos de relógio** no total e zero crédito em D+1. Com 60 min pendentes na ponta final, bases `240+180` → **300 min de HE**, 60 pendentes, mesmos trabalhado e noturno. Ao autorizar a ponta, volta a **360 min de HE**. [app/docs/LEIS.md:117,119 (vivo)] [app/ponto/motor_calculo_v2.py:1984–2027,3181–3230] [app/ponto/tests/test_ramo2_heranca_vao.py:501–515] |
| Um par e primeiro par menor que o previsto | Um par `240`, `P=120` → **120**, nas duas versões. Bases `60+180`, `P=120` → **0+120** na nova: sobram 60 de previsto após o primeiro. A p37 dá **0+60**. [app/docs/RELATO-ARQUIVO.md:48142] [app/ponto/motor_calculo_v2.py:3274–3293] |
| Pausa suprimida e tolerância | `P=420`, bases `390+150`, supressão publicada de 60 e pausa de 60 já descontada do previsto → limite **480**, HE **60**, indenização preservada. Para tolerância cadastrada de 10, `P=120`, bases `126+4` → **0** e `126+5` → **11**. [app/docs/LEIS.md:80 (p37),154 (vivo)] [app/ponto/motor_calculo_v2.py:2072–2092,2297–2306,3277–3284] | [nao verificado]
| Jornadas distintas pelo V6 e troca de vínculo | Dois pares de 240 em turnos distintos, cada qual com `P=120` → **120+120=240**. Incluir dois turnos julgados no mesmo dia para morder agrupamento só pela data. Na fixture da L-132, conferir os **240 min em D**, os **300 min em D+1** e o alerta existente pelo descanso de 4 h. [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)] [app/ponto/motor_calculo_v2.py:2673–2689,2770–2819] |
| Plantão e Intermitente | Pela fábrica e pela porta mensal, Plantão com dois blocos elegíveis de 300 e `P=480` conserva **0+0** de HE comum nas duas versões. Manter também o selo de 24 h, **120 HE50 + 840 HE100**. Intermitente com `240+240` conserva **480 trabalhados**, o noturno da fixture e **zero HE por excedente ou dobra automática**. Afirmar que o seletor da cura fica fora desse cálculo, inclusive quando a igualdade numérica sozinha passaria. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3977–4022] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32] [app/ponto/tests/test_intermitente.py:34–68] |
| Competências 10 e 11 e cortes de empresa | Repetir `P=120`, bases `240+240`, pelo mensal e pelo espelho. **10 → 240**, inclusive após fato novo. **11 → 360**. Para a mesma data inicial, **21/10**, corte 21 dá competência 11 e corte 25 dá competência 10. Incluir início em 20/10 com cauda em 21/10 para provar que a ponta civil da cauda conserva a versão do início. Conferir também a impressão da ata e a razão da sobra. [app/ponto/janelas.py:22–75] [app/ponto/services/cartorio.py:284–303,1608–1612,1635–1641] [app/ponto/services/fechamento.py:2199–2206] [app/docs/LEIS.md:119,147 (vivo)] |
| Pauta 09 com TXT vigente | Pela porta do comando, fazer a leitura comum devolver `G` e a leitura explícita devolver `A` e `N` distintos. Exemplo de HE comum `G=180`, `A=240`, `N=360 min` → **+60 de outra origem, +120 da cura, +180 total**. Morder também o cancelamento entre deltas. Conferir o dry, a escrita idempotente das filhas, o hash do mensal e a identidade de DiaPago e TXT. [app/docs/LEIS.md:127,161 (vivo)] [app/ponto/services/fechamento.py:731,758–790] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–220] [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:166–196,244–259,316–343] |

A identificação da árvore como p37 vem do anexo. Confirmação independente do hash pelo Git, execução dos REDs e medição em banco [nao verificado]. Uma leitura do serviço de DIFF usou uma faixa de 140 linhas antes do filtro de saída. [logs/PAR-PELO-TURNO/PROXIMO.md:292 (anexo)] [app/ponto/services/diff_frota.py:1–140]

## 12/12 15:31 · sessao c2de81b8c35f · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: construir o adendo com os REDs pela regra e medir 09 e 11 antes do pouso | onde: he_12x36_1212_1525.txt:1 [nao verificado]

### 1. Bloqueio anterior

**Responde por inteiro.** A versão nova da HE vale da competência **11/2026 em diante**, pelo calendário de cada empresa, via `cartorio.versao_para`. Até a 10 vale a versão anterior, inclusive quando um fato novo dispara rejulgamento. A Pauta da 09 pede explicitamente a **versão nova em memória**, com `calcular_devido=True`, e compara o resultado com o gravado preservado. O aval também manda voltar ao chat antes do pouso se o impacto medido alcançar outra competência. [he_12x36_1212_1525.txt:1] [x_conferencia_1505.md:1] [app/ponto/services/cartorio.py:284–303] [app/docs/LEIS.md:147 (vivo)] [nao verificado]

### 2. Versão de HE e carimbo da ata

**Um aumento na sequência global de `REGRA_VERSOES` faria as duas coisas.** O novo inteiro entraria em `regra:<versão>` na impressão, faria a célula sair da condição de carimbo em dia e provocaria rejulgamento quando o cartório a processasse. O ramo sem adesão também usa essa impressão. Isso, por si só, deixaria a fórmula de HE como está, pois a apuração chama o motor sem selecionar uma versão de HE. [app/ponto/services/cartorio.py:162–170] [app/ponto/services/cartorio.py:522–529] [app/ponto/services/cartorio.py:1478–1488] [app/ponto/services/cartorio.py:1635–1660] [app/ponto/services/fechamento.py:410–419] [app/ponto/motor_calculo_v2.py:3274–3293]

**Desenho para o brief.** Dar à declaração de `REGRA_VERSOES` uma entrada identificada para **HE 12×36** e fazer `versao_para` selecionar por regra, com a sequência atual do cartório como padrão. A declaração da HE contém o único corte `2026-11`. O seletor continua usando `janela_atual(dia, empresa)`. A apuração fornece a empresa cadastrada e consulta pelo **dia inicial publicado para a jornada**, depois da resolução da virada. A escolha acompanha cada jornada, inclusive num espelho que atravessa competências. O carimbo das atas continua consumindo a seleção padrão. [he_12x36_1212_1525.txt:1] [app/ponto/services/cartorio.py:162–166] [app/ponto/services/cartorio.py:284–303] [app/ponto/services/cartorio.py:1397–1400] [app/ponto/janelas.py:36–75] [app/ponto/services/fechamento.py:335–343] [app/ponto/services/espelho.py:1203–1208] [app/ponto/motor_calculo_v2.py:2770–2816] [nao verificado]

O fechamento propaga a seleção normal pela apuração por fatia. A Pauta e a medição podem pedir, **só na leitura em memória**, uma das duas versões já declaradas. `calcular_devido=True` abre a leitura da guardada. A versão explícita escolhe a fórmula. A porta de evento continua escolhendo a competência do fato e chegando ao mesmo fechamento com vigência normal. A autorização excepcional da 09 fica no ato da Pauta e da medição, sem `if` por mês no motor, sem segundo juiz e sem outra declaração de horizonte. [he_12x36_1212_1525.txt:1] [app/ponto/services/fechamento.py:638–662] [app/ponto/services/fechamento.py:731–790] [app/ponto/services/fechamento.py:976–978] [app/ponto/services/fechamento.py:1930–1938] [app/ponto/services/fechamento.py:2188–2206] [app/docs/PLANO-PADROES.md:70–76]

### 3. Pauta da 09 por rubrica

**Dá para atribuir a diferença pela mesma função.** Por colaborador e rubrica, colher `G` do gravado e calcular `A` e `N` pelo `recalcular_fechamento_mes`, em memória, com os mesmos insumos e instante. Nas duas leituras usar `somente_leitura=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. Variar apenas a versão da HE. **Cura = `N − A`**, **outras origens em conjunto = `A − G`**, **diferença total = `N − G`**. Exemplo de gabarito em horas para uma rubrica com `G=3`, `A=4` e `N=6` → `+2` da cura, `+1` do restante, `+3` no total. A decomposição também precisa aparecer quando os componentes se compensam. O restante é residual agregado. A causa individual dentro dele está [nao verificado]. [he_12x36_1212_1525.txt:1] [app/ponto/portas/regen_exportada.py:77–84] [app/ponto/services/fechamento.py:638–662] [app/ponto/services/fechamento.py:1366–1373] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–139]

O leitor que muda é **`Command._medir`**, na chamada da linha 126. Hoje, em estado estável, o comando lê o gravado como pago e recebe o gravado de novo como devido na 09 guardada. O plano passa a carregar os três valores e os dois deltas. A cabeça, as filhas, o dry e a comparação com Pauta existente precisam refletir a atribuição. A cabeça atual declara expressamente que o ato não atribui causa. O comando já tem lista fechada, reversão, trava e conferência de hash do mensal. Para códigos de rubrica do TXT, usar a projeção existente da folha. DSR e os recortes de HE noturna continuam identificados nos campos de apuração, pois o exportador trata DSR como reflexo e HE noturna como subconjunto. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–58] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–94] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–139] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–220] [app/ponto/services/fechamento.py:777–790] [app/folha/export.py:388–397] [app/folha/export.py:438–474] [app/folha/export.py:1100–1107]

### 4. Compatibilidade com lei e contrato

- **L-124 e L-113.** O 1525 fixa a vigência da cura, preserva o rejulgamento por fato novo na versão da competência e deixa a 10 recalculável pela porta existente. Para a 09, a linha da guarda e o TXT vigente da empresa mantêm o veto à escrita. A execução em memória para a Pauta é compatível com L-092 e com a precedência da guarda na lei viva. [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:127,147,160–161 (vivo)] [app/ponto/services/fechamento.py:39–53] [app/ponto/services/fechamento.py:758–790] [app/ponto/services/fechamento.py:1877–1889]
- **Contrato da PAR.** O `!` herdado acrescenta HE-12X36-DOIS-PARES aos casos **7, 10 e 14**. Os nove casos **1–6, 8, 9 e 11** continuam como trava. O V6 continua decidindo a geometria, inclusive pelo separador da classe e pela pausa da ata. A L-132 separa a troca de vínculo. O corte V3-HE-ÂNCORA de **31/10** e a L-085 regem o consumo cronológico do previsto dentro da jornada já julgada. L-097 governa a base elegível. L-031, L-032 e L-131 continuam governando a pausa e sua indenização. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1525.txt:1] [app/docs/PROMPTS.md:2852,3755 (3755 vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] [app/docs/LEIS.md:80–82,117,119,154–155 (vivo)]
- **Pouso.** Publicar no RELATO o impacto da função real por colaborador e rubrica na 09 e na 11. A certificação segue pela matriz e pela bateria L-114, sem `SKIP`. O recorte registra **11 colaboradores e 25 dias-colaborador na 09** e **9 colaboradores e 12 dias-colaborador na 11**. Em 08 e 10 consta “sem linha”. Valor, lista por rubrica, cobertura que prove zero em 08 ou 10 e pagamento efetivo estão [nao verificado]. [he_12x36_1212_1505.txt:1] [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:138,159 (vivo)] [app/docs/RELATO.md:3550,3564 (vivo)] [nao verificado]

### 5. CENSO FECHADO da fatia

| Superfície | Leitores e escritores na p37 |
|---|---|
| **Vigência, ata e geometria** | `versao_para` lê `REGRA_VERSOES` e `janela_atual`. O cartório consulta a versão para as razões e para a impressão, nos ramos sem adesão e comum. `carimbar` persiste a impressão e os campos lavrados. O motor lê os `Turno` julgados, associa cada par e publica `dia_da_jornada` no resultado. [app/ponto/services/cartorio.py:162–166,284–303,1232,1397–1400,1478–1488,1545,1609,1635–1646,2215] [app/ponto/portas/celula.py:1374–1395] [app/ponto/motor_calculo_v2.py:2673–2711,2871–2877,3139–3143] |
| **Apuração e folha** | Entradas da apuração por fatia: `recalcular_fechamento_mes` e `autoridade_do_periodo`. A porta de fatia monta o motor CCT e chama `calcular_mes`. As passadas de órfãos do mensal e sem vigência do espelho também chamam o motor e devem respeitar a exigência de ciclo cadastrado. A leitura normal de folha passa por `fechamento_lido`. A escrita canônica grava `FechamentoMensal` e alimenta `DiaPago.lavrar` pelo mesmo resultado. A lavratura diária soma HE por dia julgado e registra o reflexo separadamente. [app/core/regua_cct.py:439–470] [app/ponto/services/fechamento.py:335–343,410–419,946–978,1040–1052,1366–1427,1435–1449,2114–2122] [app/ponto/services/dia_pago.py:204–215,390–402] [app/ponto/services/espelho.py:1139–1155,1203–1227] |
| **Espelho e demais portas de leitura** | Autoridade do espelho em `espelho.py:395` e `:1283`, com totais de folha em `:1346–1353`. Entradas de tela, app, PDF, relatório e ficha em `app/ponto/views.py:162`, `app/api/views.py:1305`, `app/relatorios/pdf_espelho.py:238–243`, `app/relatorios/views.py:568` e `app/colaboradores/services/ficha.py:201`. Gestão de HE e confronto com a folha também consomem a autoridade. O esmeril tem chamada direta ao motor e lê `minutos_extra` para A6. As chamadas diretas de diagnóstico passam pelo mesmo cálculo mensal e devem usar a seleção normal quando tiverem empresa e ciclo. [app/ponto/services/espelho.py:395,1283,1346–1353] [app/ponto/services/autorizacao_he_periodo.py:94–96] [app/folha/porta_export.py:71–77,539] [app/ponto/services/esmeril_espelho.py:172–191] [app/ponto/management/commands/diff_espelho_alimentacao.py:49–58] [app/ponto/management/commands/vigiar_motor_autoridade.py:57–58] [app/relatorios/management/commands/diff_extrato_parcial.py:68] |
| **Pauta, evento e TXT** | `_medir` lê vigência, gravado e devido. `_escrever` usa a porta existente de Pauta para cabeça e filhas e atualiza o arquivo de reversão. Fora da guarda, o mensal tem a porta de aviso ao DP quando a escrita altera uma exportada. A decisão de HE dispara a porta de evento. A montagem do TXT consome eventos do fechamento e o registro da exportação persiste conteúdo e hash. O retrato avulso de `DiaPago` também consulta a guarda. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–220] [app/ponto/services/fechamento.py:624–635,1532–1537] [app/ponto/portas/he.py:250] [app/ponto/services/dia_pago.py:488–500] [app/folha/export.py:661–693,825–836] [app/folha/views.py:265–266] [app/folha/models.py:174–187] |

#### Sítios exatos da conta

| Ramo | Encaixe |
|---|---|
| **HE comum** | O desconto repetido está em `calcular_periodo`, **3274–3293**. No caminho novo, resolver a HE comum dos pares fechados no mensal, entre a publicação/classificação dos períodos e a leitura do DSR. Reusar o `Turno` que já liga os blocos e a resolução de virada existente. Data sozinha é insuficiente como chave de jornada. A guarda da cura exige ciclo cadastrado `12x36` e classe efetiva `Motor12x36` ou `Motor12x36ComEscala`. Plantão delega ao mesmo método e Intermitente o herda. [app/ponto/motor_calculo_v2.py:2673–2711,2770–2816,2871–2916,2987–3000,3274–3293,3977–3995,4007–4022,4067–4135] |
| **Janela, C9 e folga** | Colher a base elegível em **3181–3225**, pela janela existente e pelos campos de base. Usar as pendências e os ramos especiais em **1984–2027** e **2879–2916**. Preservar a retenção/autorização C9 em **1619–1665** e os caminhos de dobra e FT. A base comum exclui a ponta pendente mesmo quando ela continua no trabalhado e no noturno. [app/ponto/motor_calculo_v2.py:306,1619–1665,1984–2046,2879–2916,3181–3225,3249–3268] [app/docs/LEIS.md:117 (vivo)] |
| **Pausa suprimida e tolerância** | A pausa entra pela publicação existente em **3203–3219**. Calcular o limite da jornada uma vez com `_limite_com_suprimido`, que devolve ao previsto líquido só o que o cadastro já descontou. Consumir esse limite nos minutos elegíveis em ordem cronológica. Aplicar a régua diária existente ao excedente da jornada e distribuir as faixas de HE sobre os trechos resultantes. [app/ponto/motor_calculo_v2.py:2072–2092,2297,3203–3219,3274–3291] [app/docs/LEIS.md:82 (vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] |
| **Noturno e DSR** | O adicional noturno segue no escritor **1164–1175**. Os subconjuntos de HE noturna seguem no escritor **1177–1197**, com os minutos de HE já atribuídos ao período e o fim da base de HE respeitado. Fechar a HE comum antes de **2987–3077**. O DSR já soma HE50/100, deduz a dobra de feriado e conta dias julgados distintos. O mensal e a lavra consomem esses resultados. [app/ponto/motor_calculo_v2.py:455–498,1164–1197,2987–3077,3230] [app/ponto/services/fechamento.py:1198–1204,1357–1359,1435–1449] |

#### REDs pela regra

`B` indica minutos elegíveis após janela e pausa. `P` é o previsto líquido da GRADE. Os números abaixo são gabaritos de teste, com tolerância de 10 min onde indicada. Conferir a identidade dos pares, o dia publicado e os valores por período antes de conferir os totais. [app/docs/LEIS.md:75,136] [app/ponto/motor_calculo_v2.py:1425–1459,2871–2877,3181–3225,3281–3293] [nao verificado]

| Caso | Conta e asserção |
|---|---|
| **Dois pares da mesma jornada** | `B=240+240`, `P=120`. A p37 desconta `120` em cada par e dá `120+120=240` min. Gabarito: `120+240=360` min, com `120` HE50 e `240` HE100 no total. Com direito ao DSR, um dia trabalhado e um repouso, `360/60 ÷ 1 × 1 = 6 h`. [app/ponto/motor_calculo_v2.py:3050–3074,3274–3293] [app/folha/export.py:453–457] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] |
| **Cauda após meia-noite** | `20h–00h / 01h–05h`, um turno julgado, `P=120`. Com base integral, `480` trabalhados, `360` noturnos de relógio e `360` de HE, todos esses minutos de HE em faixa noturna. Na variante com saída de HE às `04h` e `60` min de ponta pendente, `B=240+180`, HE `=300`, trabalhado `=480` e noturno de relógio `=360`. Fixar um único dia da jornada e um único crédito da cauda. [app/docs/LEIS.md:117,119 (vivo)] [app/ponto/motor_calculo_v2.py:1153–1197,1984–2027,3181–3230] [app/ponto/tests/test_ramo2_heranca_vao.py:501–515] |
| **Folga no dia seguinte** | Na cauda anterior, declarar `P(D)=120` e folga em `D+1`, com `P(D+1)=0`. Com base integral, a jornada de `D` conserva `360` min de HE. A saída e o segundo bloco conservam o dia publicado de `D`, sem crédito de folga trabalhada ou presença em `D+1`. [app/docs/LEIS.md:119 (vivo)] [app/ponto/motor_calculo_v2.py:2780–2816,2832–2867,2890–2916,3057–3074] | [nao verificado]
| **Um par só** | `B=690`, `P=660`, suprimido `0`. A HE50 fica em `30` min nas duas versões. Conferir também as bordas `B=670 → 0` e `B=671 → 11` com tolerância de `10`. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3274–3293] |
| **Pares de jornadas distintas pelo V6** | Com dois turnos separados pelo juiz, `B=240` e `P=120` em cada um, o total é `120+120=240` min. Cobrir duas jornadas no mesmo dia civil para morder agrupamento só por data. Na virada L-132 com bases `240/300` e previsto `120` em cada vínculo, as HE são `120/180`, total `300`, um limite por jornada. [app/docs/PROMPTS.md:2852] [app/docs/LEIS.md:155 (vivo)] [app/ponto/motor_calculo_v2.py:2684–2711,2780–2816,3274–3293] |
| **Primeiro par menor que o previsto** | `B=300+480`, `P=660`. Depois do primeiro par restam `360` de previsto. O segundo gera `120` min de HE50 e o primeiro gera `0`. Com as mesmas bases e `30` min de supressão de intervalo já deduzido do previsto, limite `=690`, HE `=90`; a indenização continua na sua rubrica. Para morder tolerância por par, incluir `P=660`, `B=330+341` → `11` min de HE. [app/docs/LEIS.md:80–82,154 (vivo)] [app/docs/RELATO-ARQUIVO.md:48142 (vivo)] [app/ponto/motor_calculo_v2.py:2072–2092,3274–3293] |
| **Plantão** | Pela fábrica e pelo mensal, usar dois pares comuns com `B=540+660`, limite legado `480` por par e supressão `0`. Preservar `60+180=240` min de HE, distribuídos em `180` HE50 e `60` HE100. Manter também o selo existente de um par de 24 h, `120` HE50 e `840` HE100. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:3274–3293,3951–3980,4034–4039] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32] |
| **Intermitente** | Pela fábrica e pelo mensal, com os pares `20h–00h / 01h–05h` e sem previsto, preservar `480` min trabalhados, `360` min noturnos de relógio, HE por excedente `0` e dobra automática de feriado `0`, conforme a régua atual do intermitente. [he_12x36_1212_1505.txt:1] [app/ponto/motor_calculo_v2.py:1153–1175,4007–4022,4088–4091] [app/ponto/tests/test_intermitente.py:34–38,54–68] |
| **10 anterior e 11 nova** | Empresa com corte `21`, mesma fixture `B=240+240`, `P=120`. Jornada começada em **20/10** → competência 10, `240` min de HE mesmo com cauda em 21/10. Jornada começada em **21/10** → competência 11, `360` min. Passar também pelo evento na 10 e conferir que reapura na versão anterior. Conferir a impressão da célula byte a byte ao mudar apenas a declaração de HE. [he_12x36_1212_1525.txt:1] [app/ponto/janelas.py:22–45] [app/ponto/services/cartorio.py:284–303,522–529] [app/ponto/services/fechamento.py:2199–2206] |
| **Calendários de empresa diferentes** | Na mesma data, **18/10**, corte `21` resolve competência 10 e `240` min. Corte `16` resolve competência 11 e `360` min. Conferir mensal e espelho pela mesma seleção. [he_12x36_1212_1525.txt:1] [app/ponto/janelas.py:36–75] [app/ponto/services/cartorio.py:299–303] [app/ponto/services/fechamento.py:976–978] [app/ponto/services/espelho.py:1203–1208] |
| **Pauta da 09 com TXT vigente** | Pela porta real do comando e uma lista fechada, usar uma rubrica com `G=3 h`, `A=4 h`, `N=6 h`. A leitura normal devolve `3 h`. A Pauta exibe `3 → 6 h`, com `+2 h` da cura e `+1 h` de outras origens. Acrescentar rubrica com `A=N≠G` e rubrica com componentes de sinais opostos. Conferir dry, repetição/deduplicação, reversão, `FechamentoMensal`, `DiaPago` e conteúdo/hash do TXT vigente. [he_12x36_1212_1525.txt:1] [app/docs/LEIS.md:127,161 (vivo)] [app/ponto/services/fechamento.py:731–790] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–94,121–139,151–220] [app/folha/models.py:174–187] |

O verde é da conferência do aval. A identificação da cópia como p37 vem do anexo. A confirmação independente do hash pelo Git, a execução dos REDs e o DIFF monetário estão [nao verificado]. [logs/PAR-PELO-TURNO/PROXIMO.md:292 (anexo)] [he_12x36_1212_1525.txt:1]

## 12/12 15:30 · sessao afb5647afebf · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: verde | proximo: registrar a conferencia do 1525 e despachar as curas em copia | onde: cron_pousa_1212_1525.txt:1 [nao verificado]

### 1. Os dois bloqueios do 1510

| Bloqueio anterior | Conferência do 1525 |
|---|---|
| Alcance dos avais antigos | **Responde.** O aval de 05/12 decidiu a medição do cartório por nome e empresa e manteve então os 900 s. O de 06/12 trocou esse teto pela conta da grade do cartório. O **corte de 12/12** estende o prazo absoluto a todos os elos, inclusive folha e export. `x_conferencia_1510.md:17`, `app/docs/PROMPTS.md:3527,3560` (vivo), `cron_pousa_1212_1525.txt:1`. |
| Fórmula do prazo | **Responde.** Na c22, o cartório dispara às 06:27, 07:10 e 07:22 para as empresas 2, 3 e 4. A primeira conta é **06:27 + 55 min + 87 s + 5 min = 07:28:27**. A função emite o prazo de `apurar_furos_diarios` e soma os **81 s** desse elo para obter **07:29:48** para `disparar_perguntas_competencia`. `app/config/crons.py:17,669–672,1646–1659`, `app/config/crons_duracao.json:10,67`, `app/config/orcamento_cron.py:8,40–50`. |

**O aval continua valendo se a nova amostra mudar o prazo derivado.** O 1525 identifica 07:28:27 como o resultado **na c22** e herda a autorização para a remontagem certificada. O medidor continua calculando p95 da janela de sete dias × 1,5, arredondado, com piso de 30 s. Sem amostra elegível para uma chave, conserva a medida anterior. A remontagem precisa passar pela grade e pelos selos com os números que efetivamente usar. Se a nova medida exigir horário fora da grade autorizada ou a grade deixar de caber, aplica-se a parada da L-004. Amostras e números após as curas [nao verificado]. `cron_pousa_1212_1525.txt:1`, `cron_pousa_1212_1510.txt:1`, `bin/crons_duracao.py:29–36,69–101,115–124`, `app/config/crons.py:269–299`, `app/chamados/tests/test_contract_crons.py:324–352`, `app/docs/LEIS.md:62` (vivo).

### 2. Compatibilidade e condição de pouso [nao verificado]

As duas mudanças do 1525 fecham os pontos da recusa. O restante do 1510 segue compatível com o PROXIMO fornecido e com a lei viva. A palavra de Ronald cobre os horários nomeados e o `--dias 2 --apply` no cron. O dry único do rito é a leitura pré-instalação, sem `--apply`, com a contagem no RELATO. O retroativo de 27/11 a 10/12 fica no BACKLOG. `cron_pousa_1212_1525.txt:1`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:27–35` (vivo), `app/config/crons.py:657,757`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`, `app/ponto/services/par_relampago_na_lista.py:220–254`, `app/docs/LEIS.md:112,133,135` (vivo).

**Nenhum bloqueio adicional ao aval ficou demonstrado.** Há um detalhe operacional que a conferência anterior deixou passar. `install` pode devolver `0` mesmo se `crontab -` falhar. O `check` verde exigido pelo aval é a confirmação de que o host ficou igual ao render. As duas entradas que motivaram a recusa da c16 aparecem na grade da c22. O diff atual do host e a execução do `check` [nao verificado]. `bin/crons.sh:18–30`, `app/config/crons.py:342–348`, `app/docs/RELATO.md:3359` (vivo), `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:62` (vivo).

A inteira verde registrada é da c22. Para o pouso valem os RED e mutantes das curas, nova inteira verde, integral dos três selos e opus final com EFEITO e `APROVA-DIFF` da árvore que pousa. Na vez da obra, em pouso próprio, a sessão guarda `crontab -l` na pasta da obra, faz **merge → commit → deploy** no mesmo ato, registra o smoke da L-083 e segue **`install --seco` → dry único com contagem no RELATO → `install` → `check` verde**. O recibo `confere.rc` do 1525, a vez na fila e as provas desta remontagem [nao verificado]. `CLAUDE.md:22–25`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:27–30` (vivo), `app/docs/RELATO.md:3503,3563,3581,3648` (vivo), `app/docs/LEIS.md:112,133,135,149` (vivo), `bin/disjuntor.py:3371–3408,3564–3574`.

### 3. Brief das curas

| Cura e arquivo-alvo | Censo fechado da mudança | RED e resposta da regra |
|---|---|---|
| **Ensaio FALHOU** · `bin/sombra.sh:526–539` | `bloco` grava o estado por `carimbar`. O cron chama `--refazer && --bloco`, e o envelope grava `exit` no JSONL e emite o carimbo de fim para `0` e `2`. Medidor, A5 e vigia de cron quebrado leem o JSONL. `--conferir` lê o carimbo para deploy, trava, placar do Code e as duas rotinas de simulação/diff. O selo de captura lê a ordem de publicação. `bin/sombra.sh:89–97,526–565`, `app/config/crons.py:386–388`, `bin/cron_run.sh:11–38`, `bin/crons_duracao.py:92–100`, `app/core/management/commands/pipeline_placar.py:63–83`, `app/core/services/crons_quebrados.py:20–47`, `bin/deploy.sh:132–149`, `bin/trava.sh:40–53`, `bin/placar_code.sh:155–160`, `bin/simular_folha.sh:68`, `bin/diff_janela_he_total.sh:19`, `bin/tests/test_sombra_captura_teste.sh:46–50`. | Forçar erro de comando ou divergência no bloco. Deve gravar `FALHOU`, devolver **1**, chegar ao A5 como `ERRO` e ficar fora da amostra e do carimbo de fim. O `2` conta como alarme de negócio e, por isso, não serve para esta cura. Com `OK`, o bloco continua devolvendo `0` e publicando a captura após o carimbo. `cron_pousa_1212_1510.txt:1`, `bin/sombra.sh:526–539`, `bin/cron_run.sh:19–33`, `bin/crons_duracao.py:31–36,92–100`, `app/core/management/commands/pipeline_placar.py:78–83,119–134`. |
| **Dia semanal do medidor** · `app/config/crons.py:2448–2480` | A grade declara o dia. `bin/crons.sh` instala o render. O medidor lê os cinco campos do crontab instalado e chama `corrida_no_horario` sobre essa grade. `cron_run.sh` escreve o início local e `crons_duracao.py` é o escritor do JSON de duração. A configuração carrega o JSON, e o orçamento o consome. Já há um leitor do campo semanal no cálculo de sobreposições. `app/config/crons.py:154–169,644,2012–2029,2092–2093`, `bin/crons.sh:14–30`, `bin/cron_run.sh:7–13`, `bin/crons_duracao.py:43–64,98–124`, `app/config/orcamento_cron.py:17–24,84–105`. | `vigiar_motor_autoridade` às 08:35 no **domingo** é elegível, se a saída também for elegível. À mesma hora na **segunda**, fica fora. Cobrir o crontab instalado e preservar a tolerância de zero a dois minutos no disparo correto. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:644,2448–2480`, `bin/crons_duracao.py:43–64,92–100`, `app/core/tests/test_contract_crons_duracao_horario.py:31–40,134–150`. |
| **Cartório por empresa no A5** · `app/core/management/commands/pipeline_placar.py:112–139` | A grade declara empresas e dependências. O envelope escreve `(nome, emp)` no JSONL. `esperados` e `medidos` montam as chaves, `placar` julga a dependência e `handle --alarme` publica o resultado. A espera operacional por carimbo tem seu próprio leitor em `encadeado.sh`. `app/config/crons.py:17,534,661–672,1994–2001`, `bin/cron_run.sh:5–25`, `app/core/management/commands/pipeline_placar.py:13–14,40–83,112–165`, `bin/encadeado.sh:88–100`. | Consumidor global com cartório **2, 3 e 4** concluídos fica `OK` quanto a essa dependência. Retirar uma empresa ou pôr erro nela deve dar `DEPENDENCIA_QUEBRADA`. Consumidor por empresa consulta a sua chave quando o produtor é por empresa. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:30` (vivo), `app/config/crons.py:17,534,661–672`, `app/core/management/commands/pipeline_placar.py:40–53,73–83,128–134`. |
| **L-083 e consulta às 04:16** · `app/docs/LEIS.md:110` na cópia, `:112` no vivo, e `app/docs/CRONS.md:39` | A sessão registra na L-083 o ajuste autorizado. A grade já escreve **04:16** no render e a consulta já publica a hora. O teste de documentação coteja consulta e render. O selo de índice lê `LEIS.md` e `CORTES.json`. O deploy lê o modo agendado, e o selo de reciclagem verifica a presença do comando no host. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:356–361,2012–2019`, `app/docs/CRONS.md:7–11,39`, `app/core/tests/test_crons_na_documentacao.py:40–51,64–85`, `bin/tests/test_leis_indice.sh:4–8,17–18`, `bin/deploy.sh:132–149`, `bin/selo_reciclagem.sh:70–75`. | Lei ou consulta dizendo **03:30** deve reprovar. As duas devem publicar **04:16**, com a grade como fonte da hora. O escopo é a rede de segurança agendada da L-083, que também exige smoke após o deploy. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:112` (vivo), `app/config/crons.py:356–361`, `app/docs/CRONS.md:39`. |
| **`vigiar_retido_calado` em série** · `app/docs/CRONS.md:61–62` | A grade declara os dois elos com o mesmo gatilho, e `corrente` os emite em ordem de declaração. O orçamento soma a duração de cada elo. `crons corrente` imprime a sequência e o wrapper espera a chamada de cada elo terminar antes de chamar o próximo. A consulta é a edição do patch. `app/config/crons.py:1794–1803,1857–1859,1982–2002`, `app/config/orcamento_cron.py:47–50`, `app/core/management/commands/crons.py:41–48`, `bin/encadeado.sh:54–68`, `app/docs/CRONS.md:7–11,61–62`. | A descrição «em paralelo» deve reprovar. A ordem publicada é `vigiar_pausa_export`, `vigiar_retido_calado`, `vigiar_fio_morto`. Os dois últimos conservam o mesmo gatilho e os **30 s** do retido entram no prazo do fio morto. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:1794–1803,1857–1859,1982–2002`, `app/config/crons_duracao.json:123`, `app/config/orcamento_cron.py:47–50`, `bin/encadeado.sh:54–68`. |

Dos arquivos-alvo das curas, **`app/config/crons.py` é vedado ao construtor Codex** e vai ao opus. `bin/sombra.sh` é `bin/` comum. O patch do placar e a consulta cabem ao Codex em cópia, e a sessão registra o ajuste do texto da L-083. Para esta obra, a vedação também cobre os 12 arquivos da lista fechada e os selos que os nomeiam, `CLAUDE.md` e `.claude/`. `bin/deploy.sh` está na lista fechada e entra no rito de pouso. `CLAUDE.md:267–275,285–297`, `bin/codex_pergunta.sh:273–302,355–357`, `.claude/skills/codex-e-agentes/SKILL.md:24–39`, `cron_pousa_1212_1510.txt:1`.

## 12/12 15:26 · sessao feee2c2841eb · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os mutantes | onde: app/chamados/tests/test_a27_recusa_com_dono.py:212

## O que saiu e o que ficou

| Arquivo | Resultado |
|---|---|
| `app/chamados/services/becos.py`, `app/chamados/services/fio.py`, `app/chamados/services/passivo_validado.py`, `app/ponto/registro_batida.py` | Voltaram byte a byte a `f02977b26`. Saíram o veto no beco, a seleção repetida no Fio, a devolução genérica no passivo e a extração usada para antecipar o S148. `app/chamados/services/becos.py:35` · `app/chamados/services/fio.py:866` · `app/chamados/services/passivo_validado.py:617` · `app/ponto/registro_batida.py:171` |
| `app/chamados/models.py` | Saiu o veto geral no fecho. D1 formata o texto no nascimento pelo instante civil do marco quando a leitura fornece uma data única. D2 reserva `fato_ocupado` ao escritor que exige a lâmpada `is True`. `app/chamados/models.py:2077` · `app/chamados/models.py:3550` · `app/chamados/models.py:3704` · `app/chamados/models.py:3784` |
| `app/chamados/services/materializacao.py` | Saíram a antecipação por PK, o commit separado, as opções de contagem, a devolução genérica e a política ampla de exceções. Na recusa do S148, a célula é relida e carimbo, motivo e ocorrência compõem o mesmo ato. Na cauda automática, uma irmã ainda pronta conserva a entrada pelo Regularizar após `fato_ocupado`. `app/chamados/services/materializacao.py:1901` · `app/chamados/services/materializacao.py:2265` · `app/chamados/services/materializacao.py:2303` · `app/chamados/services/materializacao.py:2455` |
| `app/chamados/services/validacao.py` | Voltaram o `atomic` da ação inteira por item e a reconferência da classe sob trava. A validação ainda reutiliza uma instância, então descarta o memo após a releitura e exige `DATA_EM_DISPUTA` antes do carimbo. `app/chamados/services/validacao.py:765` · `app/chamados/services/validacao.py:794` · `app/chamados/services/validacao.py:1196` |
| `app/chamados/signals.py` | O callback disparado pelo carimbo `fato_ocupado` consulta o inventário de prontas antes de chamar o beco. `app/chamados/signals.py:247` |
| `app/chamados/juizes.py` | D3 admite na correção do questionário aberto a resposta com `fato_ocupado` sem lâmpada `True`, respeitando a tranca. O POST existente chama `reabrir_para_correcao`, que registra a foto da resposta e da validação antes de limpar a projeção. `app/chamados/juizes.py:1980` · `app/chamados/views.py:1433` · `app/chamados/services/disputa_emissao.py:1730` |
| `app/chamados/veredito_lavrado.py`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py` | A falha de lavra sobe no carimbo D2. O comando e o recibo da materialização usam o retorno efetivo de `fechar`. `app/chamados/veredito_lavrado.py:263` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/materializacao.py:2321` |

O plantio continua entregando ao registrador o instante da batida e o dia do turno em campos distintos. App e Fio exibem o texto gravado. `app/chamados/services/materializacao.py:785` · `app/chamados/services/materializacao.py:1706` · `app/ponto/registro_batida.py:221` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163`

**`git diff --stat f02977b26` de produção**, com o recorte de caminhos. A candidata tinha 8 arquivos e `+455/-189`.

```text
 app/chamados/juizes.py                             |  9 ++-
 .../commands/encerrar_perguntas_com_fato.py        |  4 +-
 app/chamados/models.py                             | 33 +++++++--
 app/chamados/services/materializacao.py            | 78 ++++++++++++++--------
 app/chamados/services/validacao.py                 |  9 ++-
 app/chamados/signals.py                            |  4 ++
 app/chamados/veredito_lavrado.py                   |  5 +-
 7 files changed, 102 insertions(+), 40 deletions(-)
```

**`git diff --stat f02977b26` de testes**

```text
 app/chamados/tests/test_a27_recusa_com_dono.py     | 347 ++++++++++++++++++++-
 app/chamados/tests/test_bug_par_projetado.py       |  10 +-
 .../tests/test_carimbo_colisao_d2_sem_banco.py     | 218 +++++++++++++
 .../tests/test_contract_leitores_vitalidade.py     |   2 +
 app/chamados/tests/test_o261e_f2_porta_carimbo.py  |   7 +-
 app/chamados/tests/test_selo_a8_autor.py           |  47 ++-
 6 files changed, 619 insertions(+), 12 deletions(-)
```

## Testes retirados e preservados [nao verificado]

As referências `c27` identificam os testes na revisão anterior ao recorte. [nao verificado]

| Testes retirados ou reformulados | Motivo | [nao verificado]
|---|---|
| A27, `colisao_tipo_oposto_sem_lampada`, os dois `s148_na_saida_da_manha` e `regularizar_hora_com_lampada_apagada` | A prova de D2 passou ao caso parametrizado `False`/`None`/`True` e ao contrato das 17h. Saíram as expectativas de devolução genérica. A asserção de terminal que já existia na base ganhou uma lâmpada acesa na fixture. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:58,79,82,229` · `app/chamados/tests/test_a27_recusa_com_dono.py:68,241,299` |
| A27, `regularizacao_e_callback`, `regularizar_ancora_sem_marco`, `o317_devolve` e `post_de_validacao_da_ancora_devolve` | Exercitavam a política de devolução retirada dos caminhos granular, passivo e `data_hora`. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:261,308,318,334` |
| A27, `falha_ao_gravar_recusa_da_irma_sem_destino` e as seis falhas da irmã no BUG-PAR | Exigiam propagar a exceção por todo o plantio ou pelo par. Ficam as provas da falha dentro da recusa, incluindo a ocorrência já escrita e a lavra já escrita. As asserções anteriores do BUG-PAR sobre o recibo de terminal foram preservadas com a testemunha na fixture. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:150` · `c27:app/chamados/tests/test_bug_par_projetado.py:982,985,988,991,994,997` · `app/chamados/tests/test_bug_par_projetado.py:959` · `app/chamados/tests/test_a27_recusa_com_dono.py:278` · `app/chamados/tests/test_selo_a8_autor.py:96` |
| A27, os dois `validacao_direta_*`, `hora_pronta_anterior`, `lote_real_deixa_aberta` e as duas falhas que exigiam preservar o commit anterior | Exercitavam a contagem especial, a ordem de antecipação ou a sobrevivência da saída ao rollback da âncora. O caso da irmã distante foi refeito pelo lote, callback e Regularizar. `c27:app/chamados/tests/test_a27_recusa_com_dono.py:396,442,478,499,562,565,617` · `app/chamados/tests/test_a27_recusa_com_dono.py:391` |
| Sem banco, falhas da irmã em `219,222,225,228,231,234,489,599,1218` e devoluções em `463,466,469,472,475,486` | Saíram as expectativas de propagação ampla e de devolução genérica. Ficam a exceção da lavra D2 e o rollback do ato da recusa. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:219,463,489,599,1218` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:193,203` |
| Sem banco, antecipação em `492,495,498,501,504,551,625,628,1141,1144,1215,1299` | Saíram os contratos de commit antecipado, releitura em ciclos, classificação após commit e soma de tentativas. Os contratos de rollback por item e mudança de data foram reescritos para o fluxo restaurado. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:492,551,625,1141,1215,1299` · `app/chamados/tests/test_a27_recusa_com_dono.py:316,423` |
| Sem banco, quitação e proteção em `1147,1150,1153,1156,1159,1162,1166,1170,1228` | Saíram o veto geral, o classificador de véspera usado na antecipação e as variantes de quitação que dependiam deles. Ficam a colisão real no noturno e a mesma distância no diurno, além da irmã acessível pelo Regularizar. `c27:app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1147,1162,1170,1228` · `app/chamados/tests/test_a27_recusa_com_dono.py:241,299,391` |
| `test_dedup_retratada_c2.py`, `test_resolver_f1a.py` e ajustes de selos e dublês de c27 | Saiu o teste da extração `batida_reutilizavel` e saíram os dois testes de quitação específicos do Resolver. Voltaram à base os dublês de mensal, C7, backfill, F5 e guarda de classe. Os selos que mudaram com D2 conservam a checagem da porta de identidade e registram o acesso ao inventário da cauda. `c27:app/ponto/tests/test_dedup_retratada_c2.py:190` · `c27:app/ponto/tests/test_resolver_f1a.py:295,308` · `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:901` · `app/chamados/tests/test_contract_leitores_vitalidade.py:115` |

## REDs e mutantes

| RED | Falha esperada com o mutante |
|---|---|
| 1 | O emissor grava `28/10/2026` no texto da saída de 29/10. A prova também confere `data_evento` e a batida pelo registrador real. `app/chamados/tests/test_a27_recusa_com_dono.py:212` |
| 2 | `False`, `None` e `1` passam a carimbar. As variações de frescor, autoria, lavra, relógio, ocorrência e rollback estão no bloco D2 abaixo. `app/chamados/tests/test_a27_recusa_com_dono.py:241,278` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107` |
| 3 | A colisão das 17h grava `DEVOLUCAO` no lote ou no passivo. `app/chamados/tests/test_a27_recusa_com_dono.py:299` |
| 4 | A exceção do segundo item escapa com a validação, a projeção ou a batida daquele item ainda gravada. `app/chamados/tests/test_a27_recusa_com_dono.py:316` |
| 5 | O veto impede carimbar a muda no desligamento, ou o comando declara duas fechadas quando só uma fechou. `app/chamados/tests/test_a27_recusa_com_dono.py:346,372` |
| 6 | O fecho automático tira a disputa aberta do Fio antes que o Regularizar alcance a irmã adiada. `app/chamados/tests/test_a27_recusa_com_dono.py:391` |
| 7 | A leitura reaproveita o dia antigo. O espião detecta `_carimbar_validacao` quando deveria sair `DATA_EM_DISPUTA`. `app/chamados/tests/test_a27_recusa_com_dono.py:423` |
| 8 | A resposta validada com terminal falso fica fora da correção e a reabertura perde a trilha esperada. `app/chamados/tests/test_a27_recusa_com_dono.py:441` |

Patches propostos, independentes entre si.

```diff
# RED 1 — app/chamados/models.py, _nascer
-                        p.pergunta = p.pergunta.replace(dia_no_texto, datas.pop(), 1)
+                        pass

# RED 2 — app/chamados/models.py, carimbar
-            if fato_do_marco_no_espelho(self) is not True:
+            if False:

# RED 3a — app/chamados/services/materializacao.py, lote granular, após _materializar_uma
+                elif erros and 'colisao tipo-oposto' in erros[-1]:
+                    from chamados.services.validacao import devolver_validacao_recusada
+                    devolver_validacao_recusada(p, request_user, reabrir=False)

# RED 3b — app/chamados/services/passivo_validado.py, _plantar_o_dia, ramo da recusa
+                    if erros and traduzir_recusa(erros[-1])[0] == 'COLISAO':
+                        from chamados.services.validacao import devolver_validacao_recusada
+                        devolver_validacao_recusada(p, user, reabrir=False)

# RED 4 — app/chamados/services/validacao.py, validar_lote_classe_a
-            acao_validar_pergunta(request, perg.disputa, _resp)
+        acao_validar_pergunta(request, perg.disputa, _resp)

# RED 5a — app/chamados/models.py, DisputaSupervisao.fechar, antes de carimbar as mudas
+            if motivo == self.FECHOU_DESLIGAMENTO and self.perguntas.filter(
+                    via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO).exists():
+                return False

# RED 5b — app/chamados/management/commands/encerrar_perguntas_com_fato.py
-                fechadas += int(bool(fechou))
+                fechadas += 1

# RED 6a — app/chamados/services/materializacao.py, _fechar_disputa_se_quitada
-        if (disputa.perguntas.filter(via_resolucao=PerguntaDisputa.VIA_FATO_OCUPADO,
-                                    materializada_em__isnull=False).exists()
-                and perguntas_prontas_da_disputa(disputa).exists()):
-            return pendentes, False

# RED 6b — app/chamados/signals.py, _becos_post_save_pergunta
-                if perguntas_prontas_da_disputa(instance.disputa).exists():
-                    return

# RED 7 — app/chamados/services/validacao.py, validar_pergunta
-        perg.__dict__.pop('_dfd_memo', None)

# RED 8 — app/chamados/juizes.py, perguntas_corrigiveis
-    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p) or (
-        p.via_resolucao == PerguntaDisputa.VIA_FATO_OCUPADO
-        and not dia_da_pergunta_trancado(p)
-        and fato_do_marco_no_espelho(p) is not True
-    )]
+    ids = [p.pk for p in perguntas if pergunta_sem_lastro_ou_viva(p)]
```

As provas complementares de D2 prendem, respectivamente, a releitura da célula, o motivo, a autoria, a ocorrência quando só o carimbo mudou, o mesmo instante na lavra, o veto à porta de identidade, a propagação da falha do julgador e o rollback da escrita. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116,132,150,158,173,187,193,203` · `app/chamados/tests/test_selo_a8_autor.py:96` · `app/chamados/tests/test_a27_recusa_com_dono.py:278`

```diff
# D2 frescor — app/chamados/services/materializacao.py, _carimbar_recusa
-        if codigo == 'COLISAO':
-            campos.append('celula')

# D2 motivo com terminal — mesmo arquivo e função
-        if _muda_motivo:
+        if _muda_motivo and carimbou is not True:

# D2 autoria — mesmo arquivo e função
-                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, request_user,
+                    and p.carimbar(PerguntaDisputa.VIA_FATO_OCUPADO, None,

# D2 ocorrência quando chega o terminal — mesmo arquivo e função
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if _muda_motivo and p.chamado_destino_id:

# D2 ocorrência quando o escritor recusa e o motivo é o mesmo — mesmo arquivo e função
-        if (carimbou is True or _muda_motivo) and p.chamado_destino_id:
+        if (codigo == 'COLISAO' or _muda_motivo) and p.chamado_destino_id:

# D2 relógio — app/chamados/models.py, carimbar
+                if colisao:
+                    corte['agora'] = _tz.now()
                 _vl.lavrar(self, salvar=False, **corte)

# D2 porta de identidade — app/chamados/models.py, carimbar_identidade
-        if via == self.VIA_FATO_OCUPADO or via not in self.vias_de_identidade():
+        if via not in self.vias_de_identidade():

# D2 falha do julgador — app/chamados/veredito_lavrado.py, lavrar
-        if estrito:
-            raise

# D2 falha após escrita da ocorrência ou da lavra — app/chamados/services/materializacao.py, _carimbar_recusa
-            recusa.enter_context(transaction.atomic())
```

## O que ficou sem prova

- Conferi sintaxe em memória, `git diff --check` e a igualdade byte a byte dos quatro arquivos restaurados. Execução da suíte, dos REDs e dos mutantes, contador do Vigia e desfecho de col999 e #56641 em produção ficam [nao verificado]. [nao verificado]
- D3 foi ligado à correção do questionário **aberto**. Para recuperar automaticamente o legado ainda validado seriam necessários três sítios: admitir a via no seletor da Relavra, encaminhar o terminal inválido ao escritor que também retira a validação e medir essa mesma elegibilidade no Vigia. Hoje a Relavra preserva a validação, e o C6 encerra a leitura por ela. A rota automática ficou fora do recorte. `app/chamados/services/relavra_via.py:171,217,244` · `app/chamados/juizes.py:1617` · `app/chamados/services/vigia_fio.py:821,830`
- A prova da irmã cobre a cauda do lote e o callback do carimbo. O comando independente de becos segue pelo classificador da base. O alcance após uma execução desse comando fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:391` · `app/chamados/management/commands/fechar_becos_disputa.py:39`
- D1 usa os instantes que o leitor devolve. Emissão sem instante legível ou com pontas cobradas em datas civis diferentes ficou sem comprovação. `app/chamados/models.py:3554` · `app/chamados/juizes.py:1071,1099`

```text
Recorta a saída noturna ao marco cobrado e à recusa do S148

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/docs/PROMPTS.md:2161, testemunha=app/chamados/juizes.py:1039, RED=app/chamados/tests/test_a27_recusa_com_dono.py:212, quem-mais-le=app/api/views.py:1138 e app/templates/chamados/partials/modal_fio.html:163, juizes novos=0, padrao=Single Writer Principle
```

## 12/12 15:13 · sessao 26a096fa9d86 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fixar o horizonte da HE e a selecao da versao para o devido da 09 antes de construir | onde: app/ponto/services/cartorio.py:284

### 1. Os três pontos da conferência de 14:40

| Ponto | Resposta do aval de 15:05 |
|---|---|
| **Lei citada** | **Responde.** O V3-HE-ANCORA de 31/10 põe a HE depois de cumprido o previsto. A L-085 atribui o previsto ao dia de início. O V6 decide se os pares pertencem à mesma jornada pelo separador da classe e pela pausa da ata. O consumo do previsto segue a ordem cronológica, sobre a base elegível pela L-097. [he_12x36_1212_1505.txt:1] [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:75,115,117] [app/docs/PROMPTS.md:2852] |
| **Alcance por competência** | **Responde em parte.** O aval substitui “só aberta, 11 em diante” pela L-124 e pela guarda existente. Ainda falta fechar qual versão o mensal vai usar em cada competência e como o devido da 09 vai rodar com a cura quando a vigência normal começar depois da 09. A troca de `calcular_devido` resolve a leitura do gravado, mas hoje não seleciona versão. [he_12x36_1212_1505.txt:1] [app/docs/LEIS.md:145,156] [app/ponto/services/cartorio.py:284–303] [app/ponto/services/fechamento.py:658–662,777–790,946–977] |
| **Matriz fechada** | **Responde.** O `!` nomeia o motor e põe HE-12X36-DOIS-PARES como adendo da PAR. Os casos 7, 10 e 14 continuam no contrato e os nove casos 1–6, 8, 9 e 11 continuam como trava de regressão. O despacho vivo confirma o adendo e condiciona a construção à conferência verde. [he_12x36_1212_1505.txt:1] [app/docs/PROMPTS.md:3755,3836 (vivo)] [app/docs/RELATO.md:3647 (vivo)] | [nao verificado]

### 2. Alcance pelo mecanismo existente

**É viável sem `if` por mês. Na p37, `versao_para` ainda não chega à conta mensal de HE.** Ele resolve a competência pelo calendário da empresa e devolve a maior versão vigente. O cartório usa essa resposta na impressão da célula. Já o mensal monta o motor por `get_motor_cct`, passa pela apuração por fatia e entrega ao cálculo o dia julgado, sem alimentar uma versão da regra de HE. Um aumento global em `REGRA_VERSOES`, sozinho, altera a impressão das células no horizonte e deixa a conta mensal como está. [app/ponto/services/cartorio.py:162–166,284–303,522–529,1397–1400,1635–1646] [app/ponto/services/fechamento.py:343–349,410–415,946–978] [app/ponto/motor_calculo_v2.py:2871–2876,3274–3293]

O desenho é declarar a vigência da **regra de HE** no seletor existente, preservando a versão que carimba as atas, e fazer a apuração consumir essa resposta pelo **dia inicial julgado e pela empresa**. A seleção precisa valer também no espelho, que tem caminho próprio até o motor. Antes do horizonte, fato novo continua pela porta de evento e é apurado pela versão daquela competência. Para a 09 guardada, a medição e a Pauta da lista fechada selecionam explicitamente a versão da cura em memória, pela mesma conta. `calcular_devido=True` abre essa leitura, enquanto a `GUARDA_COMPETENCIA` segue decidindo a escrita. [app/docs/PLANO-PADROES.md:70–76] [app/ponto/services/cartorio.py:284–303,522–529] [app/ponto/services/fechamento.py:658–662,839–844,2188–2206] [app/ponto/services/espelho.py:1203–1224] [he_12x36_1212_1505.txt:1]

**Com horizonte normal em 11/2026**, o desenho fica assim. É o resultado do default “corrente + anterior” se a corrente do calendário for 12, como no precedente registrado no cartório. Se a corrente tomada para o corte for 11, o mesmo default começa em 10. O calendário é por empresa, e o estado de entrega por TXT é uma pergunta separada. O horizonte efetivo desta fatia e os cortes das empresas do recorte estão [nao verificado]. [app/docs/PROMPTS.md:1082] [app/ponto/janelas.py:22–45,48–84] [app/ponto/services/cartorio.py:269–271,284–303] [app/folha/export.py:661–679]

| Competência | Efeito com horizonte em 11 |
|---|---|
| **08** | A cura fica fora da vigência normal. A 08 está fora da guarda, então a entrega por si só não barra recálculo. Fato novo usa a versão da 08. [app/ponto/services/fechamento.py:39–53,1877–1889,2199–2206] [app/docs/PLANO-PADROES.md:70–76] |
| **09** | Com TXT vigente para a empresa, a leitura normal devolve o gravado e a guarda barra a escrita mensal e a lavra diária. A medição e a Pauta leem o devido com a versão da cura em memória. Uma empresa sem TXT vigente nessa competência segue a vigência normal. [app/ponto/services/fechamento.py:758–790,839–844,1877–1889] [app/ponto/services/dia_pago.py:488–500] [he_12x36_1212_1505.txt:1] |
| **10** | A 10 fica na versão anterior nesse desenho e segue recalculável pela L-113. Se o horizonte adotado for 10, a cura pode aparecer na leitura online e chegar ao mensal e ao `DiaPago`. O TXT vigente da 10 no momento do aval está [nao verificado]. [app/ponto/services/fechamento.py:46–52,1372–1384,1427–1452,2114–2122] [app/docs/BACKLOG.md:2147 (vivo)] |
| **11** | A cura entra nos caminhos normais de leitura e recálculo. O pouso exige impacto pela função real, por colaborador e rubrica, na 11 e na 09, publicado no RELATO. [app/ponto/services/fechamento.py:976–978,1198–1204,1357–1359,1372–1384,1427–1452] [he_12x36_1212_1505.txt:1] | [nao verificado]
| **Competência entregue depois** | Continua na versão vigente pelo horizonte. A entrega, sozinha, não cria linha na `GUARDA_COMPETENCIA`. Fora da guarda, o caminho genérico pode recalcular e publica Pauta DP quando o gravado da exportada muda. Se houver linha de guarda e TXT vigente, prevalece o veto existente. [app/ponto/services/cartorio.py:284–303] [app/ponto/services/fechamento.py:624–635,1532–1537,1877–1889] [app/docs/LEIS.md:155–156] |

### 3. O que a sonda demonstra

O recorte registra **11 colaboradores e 25 dias-colaborador na 09**: empresa 2 com 9/21, empresa 3 com 2/4 e empresa 4 com zero. Na **11**, registra **9 colaboradores e 12 dias-colaborador**. A sonda conta pares fechados distintos por colaborador e dia julgado, em fatias de ciclo 12x36 com previsto positivo. Isso mede exposição. O antes × depois após janela, pausa e tolerância, a lista nominal por rubrica e o pagamento efetivo estão [nao verificado]. [app/docs/RELATO.md:3550,3564 (vivo)] [app/docs/BACKLOG.md:2424 (vivo)] [x_entrada_dsr.md, seção 3] [app/docs/LEIS.md:136,154]

Para **08 e 10**, o registro diz **“sem linha”**. Universo consultado, cobertura por empresa e zero explícito para essas competências estão [nao verificado]. Se aparecer um caso, a regra de HE e o `!` do adendo continuam escritos. O efeito daquele caso depende da vigência. Abaixo do horizonte, ele não entra na aplicação normal da cura. Dentro do horizonte, precisa entrar no DIFF antes do pouso. Se o DIFF mostrar movimento além do alcance confirmado no aval, a divergência volta ao chat antes de executar a fatia nesse alcance. [app/docs/RELATO.md:3564,3647 (vivo)] [app/docs/LEIS.md:136,145] [he_12x36_1212_1505.txt:1] [nao verificado]

### 4. Plantão e Intermitente

- **Plantão** vem de `tipo_base='plantao'` para `MotorPlantao`, que chama `Motor12x36.calcular_periodo(self, ...)` diretamente. O selo existente do plantão de 24 h espera **120 min de HE50 + 840 min de HE100**. A contraprova da fatia precisa passar pela fábrica e pelo mensal com dois pares, conferindo que o Plantão continua no cálculo atual. [app/ponto/motor_calculo_v2.py:3951–3980,4034–4039,4132–4146] [app/ponto/tests/test_plantao_he_distribuicao.py:23–32]
- **Intermitente** é escolhido pelo ciclo ou pela base `intermitente` e herda `calcular_periodo`. O selo existente exige zero HE por estouro do previsto e zero dobra automática no feriado. A contraprova mensal precisa cobrir dois pares e preservar trabalhado, noturno e HE. `isinstance(self, Motor12x36)` inclui o Intermitente. A fábrica também usa a geometria 12x36 para alguns outros ciclos e para o caso sem escala. Por isso, a seleção única da cura deve exigir **ciclo cadastrado `12x36` e caminho efetivo `Motor12x36` ou `Motor12x36ComEscala`**, aplicada à jornada que o juiz publicou. [app/ponto/motor_calculo_v2.py:3274–3283,3985–3995,4007–4022,4050–4056,4067–4099,4122–4133] [app/ponto/tests/test_intermitente.py:34–38,54–68] [nao verificado]

### 5. Pauta DP da guardada

**Sim, o comportamento está na lei viva.** A L-092 manda levar ao DP o gravado e o devido do motor. Na guardada, o ajuste literal para `calcular_devido=True` vem do aval de 15:05. O Plano de Folgas já usa essa opção junto de `somente_leitura=True`. Na p37, o comando genérico ainda usa apenas `somente_leitura=True` e, em estado estável, compara o gravado com ele mesmo na guardada. [app/docs/LEIS.md:127,161 (vivo)] [he_12x36_1212_1505.txt:1] [app/escala/folgas.py:835–849] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–132] [app/ponto/services/fechamento.py:777–790]

O leitor a alterar é `_medir`. O novo resultado alimenta os baldes de diferença, a saída do dry, as filhas por campo e a detecção de pauta existente divergente ou que ficou velha. O comando compara **todos os campos numéricos** do gravado com o devido inteiro. Por isso, a lista fechada de pessoas ainda precisa ser conferida contra o antes × depois da cura por rubrica. A diferença integral da Pauta pode incluir valores de outra origem. O cadastro em `crons.py` descreve um ato manual por competência. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98–139,151–176,192–227] [app/config/crons.py:855–860] [app/docs/RELATO-ARQUIVO.md:47433] [he_12x36_1212_1505.txt:1]

Os testes do comando usam **08**, fora da guarda. Os casos a revalidar são dois números pela autoridade, igualdade, dry, hash, deduplicação e convergência. Falta um RED pela porta do comando em **09 com TXT vigente**, que faça a leitura comum devolver o pago e a Pauta trazer o devido distinto, com o gravado intacto. O teste do Plano de Folgas cobre outra porta. [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:57–91,99–118,130–133,166–196,316–343] [app/escala/tests/test_folga_alcanca_o_dia.py:267–293] [nao verificado]

**O comando não escreve o gravado da folha.** A chamada lê em memória, sem lavra de `DiaPago`. Com `--escrever`, o comando trava e confere o `FechamentoMensal`, grava o arquivo de reversão e escreve a cabeça e as filhas da Pauta. O hash do comando cobre `FechamentoMensal`. A preservação de `DiaPago` e TXT no RED decorre também de passar pelas portas e conferir esses estados. [app/ponto/services/fechamento.py:658–662,731,1366–1380,1427–1436] [app/ponto/portas/regen_exportada.py:56–84] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–157,178–220] [app/pautas/tests/test_pauta_pago_x_devido_exportada.py:185–196]

### 6. Demais limites do contrato

Não encontrei outra contradição no texto. O adendo autoriza consumir o previsto uma vez dentro da jornada julgada. Aplicá-lo a dois pares que o V6 ou a L-132 separam, inclusive na troca de vínculo, violaria o contrato. A L-097 continua classificando a cauda para HE e preservando trabalhado e noturno nos ramos previstos. A indenização de pausa e sua distribuição continuam sob L-031, L-032 e L-131. O aval preserva as proibições de mexer nas batidas, duplicar a noite, mudar o separador, tocar o gravado guardado ou introduzir `SKIP`. A exigência específica de DIFF para o pouso é compatível com L-110 e L-114 e com a certificação pela matriz. [app/docs/PROMPTS.md:2852,3755 (vivo para 3755)] [app/docs/LEIS.md:79–80,115,136,154 (p37)] [app/docs/LEIS.md:80–81,154–156 (vivo)] [he_12x36_1212_1505.txt:1] [nao verificado]

### 7. Brief

O censo fechado, o mapa de sítios para alteração e a bateria completa de REDs ficam condicionados à conferência verde. O ponto a resolver é **qual versão vale para a HE nas competências normais e como essa mesma cura é selecionada, em memória, para a Pauta da 09**. A PAR segue na certificação da p37 conforme o despacho anexado. [he_12x36_1212_1505.txt:1] [app/docs/RELATO.md:3647 (vivo)] [logs/PAR-PELO-TURNO/PROXIMO.md:297–298 (anexo)]

## 12/12 15:13 · sessao 5cdf626e6d67 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: corrigir os vetos, a porta e a trilha, depois rodar os selos de disco | onde: bin/retencao_disco.py:550

A cópia montada tem os trechos da c2 que conferi. A confirmação de `HEAD=1a2d56c20bd7f59483d8f4015a7ebdffa2a22179` e da base `f6b306adc` fica [nao verificado]. A cópia veio sem `.git`.

## BLOQUEIO

1. **Limpeza e ponta do Git.** A inspeção aceita um diretório chamado `__pycache__` ou `.pytest_cache` sem conferir o conteúdo. Uma `wt-alvo` antiga, registrada e na `main`, com um `app/__pycache__/dump.sql` ignorado, pode entrar no plano e chegar ao `worktree remove` sem `--force`. O veto `PROIBIDO` examina o caminho da cópia, e a exceção de cache deixa passar o `dump.sql` dentro dela. A execução desse contraexemplo fica [nao verificado]. Há também uma janela para a ponta mudar: depois da checagem, um checkout limpo de outro SHA pode manter inode e tamanho e chegar à baixa com o SHA anterior na ref de rescaldo. O selo só muda a ponta **antes** do apply. `bin/retencao_disco.py:84`, `bin/retencao_disco.py:644`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:844`, `bin/retencao_disco.py:867`, `bin/retencao_disco.py:879`, `bin/tests/test_retencao_copias.sh:279`.

2. **ORDEM VIVA, `.recusa` e `LEASE_PERDIDA`.** Se o `BACKLOG` do HEAD põe `ALVO` numa raia viva e a cópia de trabalho troca só essa raia para `OUTRA`, com o mesmo carimbo válido, `wt-alvo` pode sair. A c2 reimplementa parte do juízo de `defeito_raias()` e omite a comparação com o HEAD. Para `.recusa`, a c2 procura `<wt>/.recusa`, mas o wrapper grava `<resposta>.recusa`. Para `LEASE_PERDIDA`, a c2 veta o marcador local ou a projeção associada com esse motivo, inclusive fecho inconclusivo, mas descarta o `fim` da trilha, cujo décimo campo pode registrar `LEASE_PERDIDA`. Exemplo legado: uma cópia tem um `ini` e uma projeção fechada que casa obra, PID, hash e hora, porém a recusa ou a perda da lease só ficou no sidecar ou no `fim`. Esse sinal fica fora da decisão. O selo usa o marcador dentro da cópia e uma projeção já marcada, respectivamente. `bin/retencao_disco.py:550`, `bin/retencao_disco.py:556`, `bin/retencao_disco.py:592`, `bin/retencao_disco.py:612`, `bin/retencao_disco.py:857`, `bin/rc_sem_colher.py:828`, `bin/rc_sem_colher.py:862`, `bin/codex_pergunta.sh:796`, `bin/codex_pergunta.sh:813`, `bin/codex_pergunta.sh:1115`, `bin/codex_limite_estado.py:49`, `bin/tests/test_retencao_copias.sh:141`.

3. **Uso vivo já existente.** Um processo de outro UID com argumento `/work/sub/../wt-alvo/app` passa pelo teste textual se `/work/wt-alvo/app` é a origem conhecida e o processo não monta a cópia. O nome `wt-alvo` também não casa depois de `/`. No fallback do Docker, um bind da cópia via outro bind do host pode escapar: `inspect` devolve `/alias/wt-alvo/app`, `realpath` conserva o alias de montagem, e o código compara só com `/work/wt-alvo`. O selo cobre argumento canônico e `mountinfo` legível com origem direta, inclusive uma subpasta. Esses contraexemplos usam processos que já existiam quando a inspeção começou. `bin/retencao_disco.py:681`, `bin/retencao_disco.py:688`, `bin/retencao_disco.py:703`, `bin/retencao_disco.py:717`, `bin/retencao_disco.py:731`, `bin/tests/test_retencao_copias.sh:163`.

4. **Porta do plano.** Ausente, bloco duplicado, edição só na fonte, ID incompatível, `origin/main` sem confirmação ou commit anunciado indisponível localmente dão zero baixas `wt`. Com outra ponta já presente na hora da reconferência, o SHA muda a prova e só o item divergente fica. Um plano velho ainda vale se fonte, remoto e item conferirem. O contrato anexado não fixa validade. Já uma edição manual com ID e GiB recalculados, publicada igual dos dois lados, é aceita. O leitor também aceita linha de item repetida em bloco recalculado e só a deduplica depois de somar o tamanho. O ID verifica conteúdo, sem provar que a CLI produziu o seco. Há ainda uma divergência na publicação normal: um tamanho decimal de 11 dígitos pode casar a máscara de CPF e virar `[cpf]`, fazendo o apply recusar o plano publicado pelo próprio timer. O selo copia `RELATO.md` diretamente para o repositório bare de teste. Ocorrência dessa máscara em produção [nao verificado]. `bin/retencao_disco.py:758`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:825`, `bin/retencao_disco.py:870`, `bin/relato.sh:228`, `bin/raspar_publico.py:29`, `bin/nome_no_texto.py:41`, `bin/nome_no_texto.py:118`, `bin/tests/test_retencao_copias.sh:255`.

5. **Trilha de baixa parcial.** Se a primeira baixa termina, a CLI grava `remove-item` imediatamente. Se a segunda levanta uma exceção que sai do produtor, o `finally` ainda grava `df antes` e `df depois`, desde que o segundo `df` e a escrita concluam. O agregado de `wt` não chega a `tot` nessa falha, e `resumo()` ignora a linha individual de sete campos. Assim, a baixa fica no TSV bruto e some do ESTADO. Se a escrita de `remove-item` falhar com `OSError` após o Git remover a cópia, o `except` ainda emite `FICA` e pode seguir. O selo novo verifica três substrings numa passada concluída, com `df=lambda: None`. O R vigente injeta a falha em `codex_ws`, antes de qualquer baixa `wt`. Falta a prova de uma baixa concluída, exceção antes da segunda, linha individual e dois valores distintos de `df`. É bloqueio da c2 porque o caminho de baixa e a perda de visibilidade são novos. `bin/retencao_disco.py:880`, `bin/retencao_disco.py:901`, `bin/retencao_disco.py:916`, `bin/retencao_disco.py:1022`, `bin/retencao_disco.py:1045`, `bin/retencao_disco.py:1094`, `bin/disco_estado.py:268`, `bin/tests/test_retencao_copias.sh:244`, `bin/tests/test_retencao_copias.sh:285`, `bin/tests/test_disco_estado.sh:594`.

6. **Teto e alcance das falhas.** `wt` ordena os registros, faz as guardas de caminho e marcadores primeiro e limita cada subprocesso pelo saldo, com tolerância de `0,1 s` no `subprocess.run`. A titularidade dos 120/300 s fica incompleta: a leitura integral das trilhas, a enumeração das projeções e o escritor do RELATO podem consumir o saldo sem checagem interna. Se o saldo global acaba antes de `wt`, a passada pula o produtor sem `adiada pelo teto`. Uma falha por PID com origem de montagem desconhecida também vira `FICA` para cada candidata que chega à mesma inspeção. O `except FileNotFoundError` novo em `historico` cala tanto ausência inicial quanto caminho quebrado ou sumido durante a prova. Ausência do marcador e FD de processo que fechou são casos distintos e esperados. Há ainda um desencontro de unidade na trilha: `sem_fechamento_lista` devolve `DD/MM HH:MM`, e a associação compara com `AAAA-MM-DD HH:MM` da projeção. Uma vaga aberta já atribuída a outra cópia pode assim conservar a vizinha da mesma obra. `bin/retencao_disco.py:514`, `bin/retencao_disco.py:539`, `bin/retencao_disco.py:569`, `bin/retencao_disco.py:621`, `bin/retencao_disco.py:688`, `bin/retencao_disco.py:771`, `bin/retencao_disco.py:1022`, `bin/codex_vagas_estado.py:49`, `bin/codex_pergunta.sh:396`, `app/core/esteira_vigia.py:850`.

7. **Entrega dos selos e mutantes.** O RED anexado cai em `WT_PROC` ausente na base, antes da asserção de regra. O relatório anexo traz o agrupamento dos mutantes e seus retornos, sem a prova pedida de um mutante isolado por caso. Um mutante que **sobrevive por inspeção** é mover `_wt_rescaldo()` para depois de `worktree remove`: o selo confere a ref só após o apply. Outro é retirar o teto de 60 nos dois lados: os cenários publicam até duas candidatas. A execução desses mutantes fica [nao verificado]. `bin/tests/test_retencao_copias.sh:96`, `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:281`, `bin/retencao_disco.py:790`, `bin/retencao_disco.py:848`, `bin/retencao_disco.py:879`.

## Guardas que fecham e leitores

- **Registro, idade, caminhos e 6b.** Diretório solto fica fora da enumeração. A cópia registrada ainda precisa resolver o mesmo topo, repositório comum, HEAD e branch. Nascimento ausente, zero ou com idade de até 72 h conserva a cópia. A raiz da execução, a árvore principal, o checkout da branch `main`, `wt-vigia-tmux-132928`, o caminho barrado pelo regex, o alias por symlink e a worktree que contém outra registrada têm guardas diretas. O caminho normal usa `worktree remove` sem `--force` e tenta `branch -d`. As três decisões de 6b estão em três linhas de comentário. A brecha de trilha legada está no bloqueio 2. `bin/retencao_disco.py:529`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:812`, `bin/retencao_disco.py:836`, `bin/retencao_disco.py:844`, `bin/retencao_disco.py:860`, `bin/retencao_disco.py:880`, `bin/retencao_disco.py:890`.

- **Topo e faixa do RELATO.** O `## Plano de retencao wt` fica no fim e é separador de seção para o hook. As linhas de plano ficam fora da janela e da faixa. `esteira_vigia` insere pelo índice do painel, `rc_sem_colher` consulta o recorte do hook e suas marcas exigem `- HH:MM`, e `disco_estado` insere pelo mesmo gerador. O cabeçalho também passa pelo filtro textual de afirmação de ato. Em `relato.sh`, a incompatibilidade é com a raspagem antes do push, descrita no bloqueio 4. `bin/retencao_disco.py:775`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:564`, `app/core/esteira_vigia.py:869`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:766`, `bin/disco_estado.py:413`, `bin/relato_afirma_com_prova.py:36`, `bin/relato.sh:228`.

- **Campos e unidades.** `_wt_bloco` escreve ID SHA-256 do corpo, soma em GiB com três casas, aviso sobre `/proc` e linhas com basename, bytes alocados de `du -sxB1` e SHA-256 da prova. `_wt_publicado` reconstrói o bloco e `produtor_wt` compara a tupla em bytes. A CLI escreve `epoch em segundos`, `wt`, `remove-item`, `1`, `bytes`, `basename`, `HEAD` no TSV. O selo lê a presença da linha. `resumo()` só consome cinco campos e entrega ao `disco_estado` o agregado em bytes. No `df`, o campo de contagem carrega o percentual e o outro carrega bytes usados. `_wt_rescaldo` escreve e relê `refs/rescaldo/<data local>/<basename>` com o SHA do HEAD. O selo consulta as refs depois da baixa. Consumidor operacional adicional da ref [nao verificado]. `bin/retencao_disco.py:758`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:869`, `bin/retencao_disco.py:884`, `bin/retencao_disco.py:942`, `bin/retencao_disco.py:1045`, `bin/retencao_disco.py:1094`, `bin/disco_estado.py:284`, `bin/disco_estado.py:381`, `bin/tests/test_retencao_copias.sh:283`.

- **Selo vigente, timer e carimbo.** F ainda mede os tetos dos produtores antigos com o relógio injetado e esgota a passada antes de `wt`. O produtor novo também recebe o saldo de `relogio`, e a idade continua usando `agora`. G ainda mede a trava da CLI e do alarme. R mantém as provas antigas e deixa a lacuna do bloqueio 5. O caminho normal mantém a ordem dos antigos, inclusive o cache Docker, e roda `wt` depois dos medidos se houver saldo. O timer de cinco minutos chama `relato.sh`, que aplica **antes** de publicar. Sem plano, a novidade é a consulta à fonte e o diagnóstico de `wt` no primeiro ciclo elegível, sem baixa `wt`. Essa passada ainda grava o carimbo de uma hora. Um plano empurrado depois pode esperar o restante da hora. O comando explícito de publicação ignora o carimbo e roda só `wt`. O selo novo fixa `CARIMBO_S=0`, então não prova essa espera. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`, `bin/retencao_disco.py:950`, `bin/retencao_disco.py:973`, `bin/retencao_disco.py:1007`, `bin/retencao_disco.py:1077`, `bin/tests/test_retencao_copias.sh:245`, `bin/hasner-relato.timer:5`, `bin/hasner-relato.service:15`, `bin/relato.sh:48`, `bin/relato.sh:262`.

## FILA

- **Diferença para o aval inteiro.** A c2 entrega a fatia de registradas, limpas e contidas na `main`. Cópias soltas, sujas, fora da `main` ou elegíveis só pela via de inatividade, e patches de arquivos sujos, ficam fora dessa fatia. `codex_ws` mantém a regra antiga e fotografa as worktrees antes das baixas, então uma cópia liberada por `wt` só pode entrar numa passada seguinte. Sessões e `/tmp/claude-*` continuam medidos, sem entrega da limpeza de sete dias nem da conferência dos quatro leitores. Docker mantém o prune de cache acima de 168 h e só conta volumes órfãos, sem lista por volume, tamanho ou baixa. Por esse caminho nenhum volume de prod, `sombra_db` ou `juliani_db_test` é apagado. O dry-run e o `df` do aval inteiro em produção, bem como o ganho efetivo, ficam [nao verificado]. `bin/retencao_disco.py:73`, `bin/retencao_disco.py:529`, `bin/retencao_disco.py:655`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:924`, `bin/retencao_disco.py:971`, `bin/retencao_disco.py:1007`.

- **Teto antigo.** A medição final mantém a consulta Docker com até 60 s próprios e o `df` tem até 30 s próprios. O teto global anterior já podia ser ultrapassado nessa cauda. A c2 acrescenta as lacunas de prazo do produtor e da publicação descritas no bloqueio 6. `bin/retencao_disco.py:924`, `bin/retencao_disco.py:1019`, `bin/retencao_disco.py:1024`, `bin/disco_estado.py:82`.

**Tamanho.** Os anexos registram 457 linhas novas no produtor e 312 no selo, excedentes de 107 e 62. Montagens efetivas e reconferência por cópia têm função. Saem sem perder veto a leitura integral de `chamadas.log` só para descartá-la antes de chamar seu leitor, desde que se preserve a validação do arquivo no mesmo caminho de leitura, e a checagem local de carimbo substituída pelo juiz `defeito_raias`, sob o saldo do produtor. O excedente por si só não bloqueia a entrega. `bin/retencao_disco.py:539`, `bin/retencao_disco.py:550`, `bin/retencao_disco.py:681`, `bin/rc_sem_colher.py:862`, `bin/tests/test_retencao_copias.sh:312`.

**Estado da volta.** O relato fornecido informa `ruff 0`, os casos a–d e as seções F/G/R em rodadas separadas. A bateria geral parou no `crontab -l` de `test_alarme_vigia_a_sessao.sh`. Segundo o estado fornecido, o mesmo selo falha na main dentro da jaula e passa no host. O verde da bateria completa no hash pedido, a execução dos selos seguintes naquela rodada e a certificação em produção ficam [nao verificado]. `bin/tests/test_retencao_copias.sh:308`, `bin/tests/test_disco_estado.sh:36`, `bin/tests/test_alarme_vigia_a_sessao.sh:31`.

## 12/12 15:13 · sessao dbbe3c8f0235 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: devolver ao chat a atribuição aos avais anteriores e a redação da fórmula dos prazos | onde: app/config/orcamento_cron.py:48

### 1. Os três pontos anteriores e os dois descompassos

| Ponto | Resposta do aval de 15:10 |
|---|---|
| Espera da corrente | **Responde em parte.** Autoriza expressamente o prazo absoluto em todos os elos, inclusive folha e export. A atribuição aos avais anteriores e a expressão «duração orçada dele» precisam de correção. `cron_pousa_1212_1510.txt:1`, `app/docs/PROMPTS.md:3527,3560` (vivo), `app/config/orcamento_cron.py:40–50`. |
| Medidor | **Responde.** Exige antes do pouso as duas curas, saída de falha do ensaio e conferência do dia da semana. Na c22, o `echo` final ainda pode devolver `0` após gravar `FALHOU`, e o filtro ainda compara só hora e minuto. `cron_pousa_1212_1510.txt:1`, `bin/sombra.sh:526–539`, `app/config/crons.py:2448–2480`. |
| Placar | **Responde.** Manda curar a consulta por empresa nesta obra, como já encaminhado no PROXIMO. A c22 ainda procura `processar_cartorio/-` para o consumidor global, embora espere `2`, `3` e `4`. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:30,35` (vivo), `app/config/crons.py:17,534,672`, `app/core/management/commands/pipeline_placar.py:40–53,128–132`. |
| L-083 | **Responde.** Manda alinhar a lei a **04:16**. A L-083 viva ainda diz **03:30**, a grade e a consulta já dizem **04:16**, e o reload agendado conserva a isenção do portão da sombra. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:112` (vivo), `app/config/crons.py:356–361`, `app/docs/CRONS.md:39`, `bin/deploy.sh:132–149`. |
| `vigiar_retido_calado` | **Responde.** Manda documentá-lo em série. A consulta ainda diz «em paralelo pelo mesmo gatilho». O wrapper executa um elo por vez, e os 30 s desse vigia entram no prazo do elo seguinte. `cron_pousa_1212_1510.txt:1`, `app/docs/CRONS.md:61–62`, `app/config/crons.py:1801–1803,1857–1859`, `bin/encadeado.sh:54–68`, `app/config/orcamento_cron.py:47–50`, `app/config/crons_duracao.json:123`. |

### 2. Os dois bloqueios do literal

1. **Os avais anteriores não dão o alcance que a frase lhes atribui.** `POUSA-E-RESPONDE` item 4 diz «medidor orca por nome+empresa, teto 900 do selo 0627 fica». `CRON-TETO-DA-GRADE` (b) depois troca esse teto pela conta «disparo do gatilho + maior passo […] + duracao orcada da ultima empresa […] + folga». A extensão a **todos** os elos está expressa no aval de **15:10**. `app/docs/PROMPTS.md:3527,3560` (vivo), `cron_pousa_1212_1510.txt:1`.
2. **O prazo seguinte na c22 soma a duração do elo anterior.** A função emite o prazo do elo corrente e só depois soma a duração dele. O primeiro prazo é **07:28:27**. O segundo é **07:29:48**, somando os **81 s** de `apurar_furos_diarios`. Somar os **108 s** do próprio segundo elo daria **07:30:15**. Escrever «prazo anterior + duração orçada **do elo anterior**» fecha o literal com a c22 e com o contrato escrito. `cron_pousa_1212_1510.txt:1`, `app/config/crons.py:672`, `app/config/orcamento_cron.py:40–50`, `app/config/crons_duracao.json:10,24,67`, `app/chamados/tests/test_contract_crons.py:340–352`.

### 3. Fórmula e crons de dinheiro

**As curas cabem com a fórmula intacta.** A saída do ensaio e o dia da semana determinam quais amostras chegam ao cálculo. A conta continua sendo p95 da janela de sete dias × 1,5, arredondado, com piso de 30 s. O conserto do placar atua na consulta de dependência do A5. Uma mudança nas amostras pode mudar o orçamento e, por consequência, os prazos derivados. `bin/crons_duracao.py:31–36,69–101,115–124`, `app/config/crons.py:2448–2480`, `app/config/orcamento_cron.py:17–29,40–50`, `app/core/management/commands/pipeline_placar.py:112–139`.

Pela tabela antes/depois fornecida, os comandos de dinheiro conservam os argumentos de negócio, `--apply` onde já existia e os nomes dos carimbos esperados. A c22 muda horários e espaçamentos e troca o **quarto argumento do wrapper** por `prazo_epoch`; tecnicamente, muda quando a falta do mesmo carimbo impede a corrida. O detector na c22 é `--dias 2 --apply`. As curas pedidas cabem nesses limites. A base do diff e o crontab efetivamente instalado ficam [nao verificado]. `app/config/crons.py:448,649–657,672,757,1770–1772,1929–1931,1973–2001,2020–2040`, `app/core/management/commands/crons.py:41–48`, `bin/encadeado.sh:70–107`.

### 4. Quem recebe o código de saída da sombra

| Leitor | Efeito de devolver `1` quando o bloco grava `FALHOU` |
|---|---|
| Cron e envelope | A linha roda `--refazer && --bloco`. O `cron_run.sh` registra e propaga `1`, deixa de gravar o carimbo de conclusão dessa corrida e pode abrir pauta de TI. `2` é tratado como alarme de negócio e ainda carimbaria. `app/config/crons.py:386–388,2012–2019`, `bin/cron_run.sh:5–38`. |
| Deploy e portão da raia | Chamam `--conferir`, que já exige carimbo de hoje com `OK` e resposta do banco lateral. Um `FALHOU` já fecha esses portões. O reload agendado mantém seu ramo isento. `bin/sombra.sh:542–565`, `bin/deploy.sh:125–149`, `bin/trava.sh:40–53`. |
| Carimbo e selo | `.sombra_stamp` já recebe `FALHOU`, e a captura só é publicada com `OK`. O selo de captura lê o shell e cobra essa ordem. O carimbo de conclusão em `logs/fim` é o que deixa de ser emitido para essa corrida. `bin/sombra.sh:526–539`, `bin/tests/test_sombra_captura_teste.sh:46–50`, `bin/cron_run.sh:19–25`. |
| Medidor e A5 | O medidor rejeita o `1` e preserva a medida anterior se faltar outra amostra elegível. O A5 lê o mesmo JSONL, classifica a corrida como `ERRO` e sinaliza com `--alarme`. Registros históricos já gravados com `0` seguem com esse valor no JSONL. `bin/crons_duracao.py:35–36,92–124`, `bin/cron_run.sh:11–13`, `app/core/management/commands/pipeline_placar.py:63–83,112–134,149–165`. |

### 5. Rito e recertificação

A ordem cabe no PROXIMO e na L-107. O Code guarda o `crontab -l` antes do merge, faz **merge → commit → deploy** no mesmo ato e depois faz **`install --seco` → um dry do detector sem `--apply`, com a contagem no RELATO → `install` → `check` verde**. A L-083 também exige o smoke em produção registrado no RELATO. O detector retroativo de 27/11 a 10/12 fica só no BACKLOG. O pouso é próprio, depois de SELO-SO, DIETA e PETREA. Chegada da vez, contagem do dry e estado do host [nao verificado]. `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:19,27,35` (vivo), `app/docs/LEIS.md:112,133,135,149` (vivo), `bin/crons.sh:18–30`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`.

A inteira verde registrada é da **c22**. A remontagem exige RED e mutantes das curas, **nova inteira verde, integral dos três selos e novo opus final com EFEITO e `APROVA-DIFF`** para o diff da árvore que pousa. O registro vivo também confirma que o prazo da marca CRON-15 foi prorrogado para **14/12 às 23:59**, com retirada no pouso da cura. `CLAUDE.md:22–25`, `cron_pousa_1212_1510.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:21,27,29–30` (vivo), `app/docs/RELATO.md:3563,3581,3648` (vivo), `.claude/skills/codex-e-agentes/SKILL.md:28–34`.

### 6. Quem escreve a documentação

**L-083 é edição do texto da lei.** A sessão do Code registra em cópia o ajuste a 04:16 autorizado por Ronald. O selo de índice lê `LEIS.md` e `CORTES.json`; o gerador ali citado escreve `CORTES.md`. **`CRONS.md` é a consulta que o responsável pelo patch atualiza a partir da grade e da corrente.** O render escreve a representação do crontab, e o teste lê a consulta para cotejá-la com a grade. Gerador de `CRONS.md` e titular exclusivo da edição desse arquivo [nao verificado]. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:1–6,112,149` (L-083 e L-126 no vivo), `bin/tests/test_leis_indice.sh:4–8,17–18`, `app/docs/CRONS.md:7–9`, `bin/crons.sh:18–30`, `app/core/tests/test_crons_na_documentacao.py:64–85`.

### 7–8. Fecho

Além dos dois bloqueios do literal, nenhuma outra divergência apareceu no recorte pertinente entre o aval, o PROXIMO e a lei viva. A condição para entregar o brief fechado fica pendente: o aval manda devolver a divergência ao chat antes de executar. `cron_pousa_1212_1510.txt:1`, `app/docs/LEIS.md:62,112,133,135,149` (vivo), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:35` (vivo).

## 12/12 15:11 · sessao cf691c11258a · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda em juliani | onde: bin/sonda_leitura.sh:239

```python
import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context


class TetoDaSonda(BaseException):
    pass


def interromper(_sinal, _quadro):
    raise TetoDaSonda()


FALHOU = object()
cobertura = Counter(dict.fromkeys((
    "grupos_com_recorte_abertas_lido",
    "membros_em_abertas",
    "grupos_com_ao_menos_duas_abertas",
    "excedentes_em_abertas",
    "grupos_batida_carregados",
    "grupos_mistos_com_dia_e_ponte_processados",
    "sem_com_ponte_lida",
    "colabs_com_consulta_app",
), 0))
triagem = Counter()
excecoes = defaultdict(Counter)
excecoes_internas = defaultdict(Counter)
sem = {}
grupos_d8 = set()
grupos_com_par_aberto = set()
saida = {
    "status": "concluida",
    "etapa": "transacao",
    "teto_segundos": 900,
    "universo": {
        "horizonte_data_evento": None,
        "grupos": None,
        "membros": None,
        "excedentes": None,
        "grupos_batida": None,
    },
    "horizontes_empresariais_divergentes": None,
}


def contar_excecao_interna(_logger, _operacao, exc, **_contexto):
    tipo = type(exc).__name__ if exc is not None else "sem_tipo"
    excecoes_internas[saida["etapa"]][tipo] += 1


def ler(etapa, funcao, *args, **kwargs):
    saida["etapa"] = etapa
    try:
        with transaction.atomic():
            try:
                return funcao(*args, **kwargs)
            except TetoDaSonda:
                connection.close()
                raise
    except Exception as exc:
        excecoes[etapa][type(exc).__name__] += 1
        return FALHOU


def medir():
    from chamados.catalogo.motivos import FAMILIA_BATIDA
    from chamados.management.commands.backfill_decisoes_pergunta import (
        _grupos_fora,
        horizonte_por_empresa,
    )
    from chamados.models import PerguntaDisputa
    from chamados.services import fio
    from chamados.services.pergunta_no_app import consulta_do_app
    from chamados.services.vigia_fio import competencia_do_dia_entregue
    from ponto.janelas import janela_atual

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    universo = saida["universo"]
    universo["horizonte_data_evento"] = PerguntaDisputa.HORIZONTE_DO_FATO.isoformat()
    grupos = ler("grupos_de_colisao", fio.grupos_de_colisao)
    if grupos is FALHOU:
        return
    saida["etapa"] = "denominador"
    universo["grupos"] = len(grupos)
    universo["membros"] = sum(len(pks) for _, _, pks in grupos)
    universo["excedentes"] = sum(len(pks) - 1 for _, _, pks in grupos)
    universo["grupos_batida"] = sum(fam == FAMILIA_BATIDA for fam, _, _ in grupos)

    grupos_por_pk = defaultdict(set)
    for indice, (_, _, pks) in enumerate(grupos):
        for pk in pks:
            grupos_por_pk[pk].add(indice)

    def carregar(pks, batida):
        qs = PerguntaDisputa.objects.select_related("disputa")
        if batida:
            qs = qs.select_related("disputa__colaborador__empresa").prefetch_related("decisoes")
        por_pk = qs.in_bulk(pks)
        return [por_pk[pk] for pk in pks]

    por_colab = defaultdict(dict)
    for indice, (familia, _, pks) in enumerate(grupos):
        batida = familia == FAMILIA_BATIDA
        membros = ler("membros", carregar, pks, batida)
        if membros is FALHOU:
            continue
        abertas = sum(p.disputa.fechada_em is None for p in membros)
        cobertura["grupos_com_recorte_abertas_lido"] += 1
        cobertura["membros_em_abertas"] += abertas
        cobertura["grupos_com_ao_menos_duas_abertas"] += abertas > 1
        cobertura["excedentes_em_abertas"] += max(0, abertas - 1)
        if not batida:
            continue
        cobertura["grupos_batida_carregados"] += 1
        com = [p for p in membros if p.batida_origem_id is not None]
        candidatas = [p for p in membros if p.batida_origem_id is None]
        if not com or not candidatas:
            triagem["grupo_sem_par_com_sem"] += 1
            continue
        if len({p.batida_origem_id for p in com}) != 1:
            triagem["grupo_com_episodios_distintos"] += 1
            continue
        referencia = com[0]
        colab = referencia.disputa.colaborador
        if any(p.colaborador_id != colab.pk or p.disputa.colaborador_id != colab.pk for p in membros):
            triagem["grupo_com_dono_divergente"] += 1
            continue
        memo = {}
        dia = ler("dia_da_com", fio.dia_do_turno_da_linha, referencia, memo=memo)
        if dia is FALHOU or dia is None:
            triagem["grupo_sem_dia_confirmado"] += 1
            continue

        com_aberta = any(p.disputa.fechada_em is None for p in com)
        for p in candidatas:
            alcance = ler("ponte_da_sem", fio._dias_alcancados_sem_dia, [p], _viz=memo)
            if alcance is FALHOU:
                continue
            cobertura["sem_com_ponte_lida"] += 1
            if alcance != {dia}:
                chave = "sem_ponte_ambigua" if len(alcance) > 1 else "sem_ponte_positiva_para_o_turno"
                triagem[chave] += 1
                continue
            aberta = p.disputa.fechada_em is None
            grupos_d8.add(indice)
            if com_aberta and aberta:
                grupos_com_par_aberto.add(indice)
            if p.pk in sem:
                continue
            registro = {
                "pk": p.pk,
                "dia": dia,
                "colab": colab,
                "aberta": aberta,
                "dias_desde_turno": (hoje - dia).days,
                "dias_desde_abertura_disputa": (agora - p.disputa.aberta_em).days,
                "data_evento": p.data_evento,
            }
            sem[p.pk] = registro
            por_colab[colab.pk][p.pk] = registro
            merito = ler("merito_da_sem", fio.merito_perdedor, [p], referencia)
            if merito is not FALHOU:
                registro["merito"] = p.pk in merito
        cobertura["grupos_mistos_com_dia_e_ponte_processados"] += 1

    def pks_pendentes(colab):
        return {p.pk for p in consulta_do_app(colab, agora=agora)["pendentes"]}

    memo_exportacao = {}
    for registros in por_colab.values():
        colab = next(iter(registros.values()))["colab"]
        pendentes = ler("consulta_do_app", pks_pendentes, colab)
        if pendentes is not FALHOU:
            cobertura["colabs_com_consulta_app"] += 1
            for pk, r in registros.items():
                r["pendente"] = pk in pendentes
        for r in registros.values():
            janela = ler("janela_do_turno", janela_atual, r["dia"], colab.empresa)
            if janela is not FALHOU:
                r["competencia"] = janela[1].isoformat()[:7]
            for campo, dia_comp in (
                ("exportada_turno", r["dia"]),
                ("exportada_data_evento", r["data_evento"]),
            ):
                exportada = ler(
                    campo, competencia_do_dia_entregue, dia_comp, colab.empresa,
                    memo=memo_exportacao,
                )
                if exportada is not FALHOU:
                    r[campo] = exportada

    horizontes = ler("horizonte_por_empresa", horizonte_por_empresa)
    if horizontes is not FALHOU:
        saida["horizontes_empresariais_divergentes"] = sum(diverge for _, _, _, diverge in horizontes)

    def no_horizonte(pks):
        return set(PerguntaDisputa.objects.filter(pk__in=pks).filter(fio.q_do_horizonte())
                   .values_list("pk", flat=True))

    def vetos(pks, empresa):
        falta = list(pks)
        vistos = set(pks)
        indices = set()
        while falta:
            for indice in grupos_por_pk[falta.pop()] - indices:
                indices.add(indice)
                novos = set(grupos[indice][2]) - vistos
                vistos.update(novos)
                falta.extend(novos)
        return _grupos_fora(
            [set(grupos[i][2]) for i in sorted(indices)],
            lambda dias: fio.veto_de_competencia(empresa, dias or [None], memo_exportacao),
        )

    for registros in por_colab.values():
        empresa = next(iter(registros.values()))["colab"].empresa
        horizonte = ler("horizonte_das_sem", no_horizonte, list(registros))
        if horizonte is not FALHOU:
            for pk, r in registros.items():
                r["no_horizonte"] = pk in horizonte
        veto = ler("veto_dos_grupos", vetos, registros, empresa)
        if veto is not FALHOU:
            exportados, _, sem_competencia = veto
            sem_competencia = set(sem_competencia)
            for pk, r in registros.items():
                r["veto_grupo"] = (
                    "exportado" if pk in exportados else
                    "indeterminado" if pk in sem_competencia else "livre"
                )
    saida["etapa"] = "fim"


def perfil(registros):
    numeros = {
        "sem": len(registros),
        "colabs": len({r["colab"].pk for r in registros}),
        "dias_turno": len({r["dia"] for r in registros}),
        "pares_colab_dia": len({(r["colab"].pk, r["dia"]) for r in registros}),
        "no_horizonte_e_grupo_livre": sum(
            r.get("no_horizonte") is True and r.get("veto_grupo") == "livre" for r in registros
        ),
    }
    for campo in ("pendente", "merito", "exportada_turno", "exportada_data_evento", "no_horizonte"):
        numeros[campo] = sum(r.get(campo) is True for r in registros)
        numeros[campo + "_indeterminado"] = sum(r.get(campo) is None for r in registros)
    numeros["veto_grupo"] = Counter(r.get("veto_grupo", "nao_medido") for r in registros)
    return numeros


def distribuir(registros, chave):
    grupos = defaultdict(list)
    for registro in registros:
        grupos[chave(registro)].append(registro)
    return {rotulo: perfil(linhas) for rotulo, linhas in grupos.items()}


inicio = monotonic()
sinal_anterior = signal.signal(signal.SIGALRM, interromper)
nivel_anterior = logging.root.manager.disable
signal.setitimer(signal.ITIMER_REAL, 885)
try:
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        from core import observ

        with patch.object(observ, "registrar_engolido", contar_excecao_interna):
            with schema_context("juliani"), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '890s'")
                medir()
except TetoDaSonda:
    saida["status"] = "teto"
    excecoes[saida["etapa"]]["TetoDaSonda"] += 1
except Exception as exc:
    saida["status"] = "falha"
    excecoes[saida["etapa"]][type(exc).__name__] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)
    logging.disable(nivel_anterior)

if saida["status"] == "concluida" and (excecoes or excecoes_internas or triagem["grupo_com_dono_divergente"]):
    saida["status"] = "concluida_com_falhas"

registros = list(sem.values())
saida["cobertura"] = dict(cobertura)
saida["triagem"] = dict(triagem)
saida["excecoes"] = dict(excecoes)
saida["excecoes_internas"] = dict(excecoes_internas)
saida["d8"] = {
    "grupos_provados": len(grupos_d8),
    "grupos_com_par_aberto": len(grupos_com_par_aberto),
    "total": perfil(registros),
    "sem_em_disputa_aberta": perfil([r for r in registros if r["aberta"]]),
    "por_empresa": distribuir(registros, lambda r: str(r["colab"].empresa_id)),
    "por_competencia": distribuir(registros, lambda r: r.get("competencia", "indeterminada")),
    "dias_desde_turno": Counter(str(r["dias_desde_turno"]) for r in registros),
    "dias_desde_abertura_disputa": Counter(str(r["dias_desde_abertura_disputa"]) for r in registros),
    "exemplos": [{"pk": pk, "dia": sem[pk]["dia"].isoformat()} for pk in sorted(sem)[:15]],
}
saida["segundos"] = round(monotonic() - inicio, 2)
print(json.dumps(saida, ensure_ascii=False, sort_keys=True), flush=True)
```

- `universo` é o denominador do agrupador, com membros e Σ(n−1). `cobertura` repete a conta entre membros de disputas abertas após o fecho. `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:1931`
- `d8` conta grupos com uma origem distinta e SEM com ponte positiva para o turno da COM. Os perfis contam PKs SEM, colabs, dias e pares colab-dia distintos. `grupos_com_par_aberto` exige COM e SEM abertas. `app/chamados/services/fio.py:2156`, `app/chamados/services/fio.py:2205`, `app/chamados/models.py:1931`
- `pendente` cruza as SEM com a lista que alimenta o badge. `merito` conta as SEM que o juiz sinaliza diante da COM. O delta após a cura e o efeito do mérito após retratação ficam [nao verificado]. `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:134`, `app/chamados/services/fio.py:1567`
- `por_competencia` usa a janela da empresa pelo dia do turno. `exportada_turno` e `exportada_data_evento` contam SEM com exportação vigente pelas respectivas datas. Valor errado exportado fica [nao verificado]. `app/ponto/janelas.py:72`, `app/chamados/services/vigia_fio.py:839`, `app/folha/export.py:693`
- `no_horizonte_e_grupo_livre` estima o recorte de horizonte e competência para os grupos de colisão. O resultado da porta de escrita fica [nao verificado]. `app/chamados/services/fio.py:1914`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:389`
- As idades partem do turno e da abertura da disputa. A idade da pergunta fica [nao verificado]. `app/chamados/services/fio.py:2131`, `app/chamados/models.py:1930`, `app/docs/BACKLOG.md:1846`
- `status`, `etapa`, `cobertura` e os indeterminados delimitam a parte medida. Se o agrupador for interrompido antes de devolver a lista, o denominador sai `null`. Falhas internas registradas entram por tipo, com a resposta alternativa do app preservada. `app/chamados/services/fio.py:2517`, `app/chamados/juizes.py:1693`, `app/chamados/juizes.py:1706`, `app/core/observ.py:73`
- O caminho do app lê C6, e `em_lote=True` só alimenta a leitura da tranca. O launcher prepara a role e grava sua própria trilha fora da sonda. `app/chamados/services/pergunta_no_app.py:65`, `app/chamados/juizes.py:1144`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:249`
- Sintaxe e agregação conferidas em memória com retornos simulados. Execução, duração e contagens em produção [nao verificado].

## 12/12 15:10 · sessao e2b881d423fe · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda no shell da sombra | onde: bin/sombra.sh:621

```python
import io
import json
import logging
import signal
import sys
from collections import Counter, defaultdict, namedtuple
from contextlib import redirect_stderr, redirect_stdout
from copy import deepcopy
from functools import cache
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.db.models import Count
from django.utils import timezone
from django_tenants.utils import schema_context


EMPRESAS = (2, 3, 4)  # app/config/crons.py:17
PISO = "2026-11"  # app/docs/BACKLOG.md:2868
TETO = 900
inicio = monotonic()
prazo = inicio + TETO - 5  # Reserva para fechar a transação e emitir o JSON.
Linha = namedtuple("Linha", "empresa colab dia competencia exportada")

grupos = {chave: [] for chave in (
    "universo", "lote_ordinario_concluido", "ordinaria_alcanca",
    "ordinaria_alcanca_com_d1_no_horizonte", "pulo_por_igualdade_no_horizonte",
    "pulo_por_igualdade_com_d1", "excluidos_com_fato_novo",
    "denominador_da_comparacao", "comparacao_concluida",
    "residuo", "residuo_ata", "residuo_ata_e_veredito",
    "residuo_so_veredito", "delta_d1_fora_de_aberta",
    "d1_barrado_pela_guarda_de_entrega",
)}
falhas = defaultdict(Counter)
pares_sem_conclusao = defaultdict(Counter)
exemplos = []
saida = {
    "empresas": EMPRESAS,
    "piso_competencia": PISO,
    "teto_segundos": TETO,
    "denominador_universo": None,
    "censo_concluido": False,
    "teto_atingido": False,
    "interrompida": False,
}


class TetoAtingido(BaseException):
    pass


class ForaDaSombra(Exception):
    pass


class ObservacaoInconsistente(Exception):
    pass


def parar_no_teto(*_):
    raise TetoAtingido()


def conferir_prazo():
    if monotonic() >= prazo:
        parar_no_teto()


def limitar_sql(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE SAVEPOINT ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    conferir_prazo()
    ms = max(1, int((prazo - monotonic()) * 1000))
    execute(f"SET LOCAL statement_timeout = {ms}", None, False, context)
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        causa = exc.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        if estado == "57014" and monotonic() >= prazo - 0.05:
            parar_no_teto()
        raise


def falhou(etapa, exc, pares):
    tipo = type(exc).__name__
    falhas[etapa][tipo] += 1
    pares_sem_conclusao[etapa][tipo] += pares


def perfil(linhas):
    def contar(registros):
        exportados = [r for r in registros if r.exportada is True]
        return {
            "colabs": len({r.colab for r in registros}),
            "pares": len(registros),
            "colabs_exportados": len({r.colab for r in exportados}),
            "pares_exportados": len(exportados),
            "pares_exportacao_indeterminada": sum(r.exportada is None for r in registros),
        }

    por_empresa = defaultdict(list)
    por_competencia = defaultdict(list)
    for r in linhas:
        por_empresa[str(r.empresa)].append(r)
        por_competencia[r.competencia].append(r)
    return {
        "total": contar(linhas),
        "por_empresa": {k: contar(v) for k, v in por_empresa.items()},
        "por_competencia": {k: contar(v) for k, v in por_competencia.items()},
    }


def medir(agora):
    from colaboradores.models import Colaborador, Empresa
    from escala import utils as eu
    from escala.models import CelulaDia
    from folha.export import competencia_entregue, competencia_fechada_para_celula
    from ponto import turnos
    from ponto.janelas import janela_atual
    from ponto.services import cartorio

    hoje = agora.date()
    corpo = cartorio._julgar_colab_corpo.__code__
    casamento_real = eu._match_marcos
    protecao_real = eu._protegida_da_guarda
    grade_real = eu.montar_grade_prevista_periodo
    papel = eu._alinhar_por_papel.__code__
    construtores = {
        eu.montar_grade_prevista.__code__: 818,
        eu.montar_grade_prevista_periodo_por_turno.__code__: 1849,
    }
    afastado_real = turnos.afastado_hoje

    def afastado_no_relogio(colab, dia=None, *, para):
        return afastado_real(colab, dia=hoje if dia is None else dia, para=para)

    def passada(colab, cels, *, forcar=False, suspender=None):
        suspender = suspender or {}
        protegidos, suspensos = defaultdict(set), defaultdict(set)
        igualdades, guarda_entrega, propostas = {}, set(), {}
        contexto = []
        grade_do_ato = False

        def grade(colab, batidas, dias=10, ref=None, tol_min=90, *, agora, carga=None):
            nonlocal grade_do_ato
            anterior = grade_do_ato
            origem = sys._getframe(1)
            grade_do_ato = origem.f_code is corpo and origem.f_lineno == 1370
            try:
                return grade_real(colab, batidas, dias=dias, ref=ref, tol_min=tol_min,
                                  agora=agora, carga=carga)
            finally:
                grade_do_ato = anterior

        def casar(abs_marcos, locs, consumed, tol_min, turno=None, derivar=True, tipos_orfas=None):
            origem = sys._getframe(1)
            args = (abs_marcos, locs, consumed, tol_min, turno, derivar, tipos_orfas)
            if not grade_do_ato or construtores.get(origem.f_code) != origem.f_lineno:
                return casamento_real(*args)
            dia = origem.f_locals["d"]
            eventos = set()
            contexto.append((dia, eventos))
            try:
                celulas, orfas = casamento_real(*args)
            finally:
                contexto.pop()
            for evento in eventos:
                indice, batida, _, _ = evento
                ocupante = orfas.ocupantes.get(indice)
                if ocupante is not None and ocupante[0] == batida:
                    protegidos[dia].add(evento)
            return celulas, orfas

        def proteger(batida, marco, dona):
            resposta = protecao_real(batida, marco, dona)
            if not resposta or not contexto:
                return resposta
            origem = sys._getframe(1)
            if origem.f_code is papel:
                indice = origem.f_locals["_im"]
            elif origem.f_code is casamento_real.__code__:
                indice = origem.f_locals["_ii"]
            else:
                return resposta
            dia, eventos = contexto[-1]
            evento = (indice, batida, marco, dona)
            if evento in suspender.get(dia, ()):
                suspensos[dia].add(evento)
                return False
            eventos.add(evento)
            return resposta

        def observar_linha(frame, evento, _):
            if evento != "line":
                return observar_linha
            linha = frame.f_lineno
            if linha in (1654, 1658, 1750, 1789):
                estado = frame.f_locals
                dia = estado["data"]
                if linha == 1654:
                    guarda_entrega.add(dia)
                elif linha in (1658, 1750):
                    if estado["imp"] != estado["cel"].impressao:
                        raise ObservacaoInconsistente()
                    igualdades[dia] = estado["imp"]
                else:
                    propostas[dia] = (
                        deepcopy(cartorio.ata_deste_julgamento(colab.pk, dia)),
                        estado["_par_da_lavra"], estado["imp"],
                    )
            return observar_linha

        def observar_chamada(frame, evento, _):
            if evento == "call" and frame.f_code is corpo:
                return observar_linha
            return None

        out = cartorio.contadores()
        trace_anterior = sys.gettrace()
        with patch.object(eu, "_match_marcos", casar), \
                patch.object(eu, "_protegida_da_guarda", proteger), \
                patch.object(eu, "montar_grade_prevista_periodo", grade), \
                patch.object(turnos, "afastado_hoje", afastado_no_relogio):
            sys.settrace(observar_chamada)
            try:
                # A emissão e a lavra ficam sob apply_: cartorio.py:1489,2094,2149,2177.
                cartorio.julgar_colab(
                    colab, cels, hoje=hoje, agora=agora, apply_=False,
                    emissor=None, out=out, forcar=forcar, reler_lote=True,
                )
            finally:
                sys.settrace(trace_anterior)

        if set(propostas) != set(out.get("cods") or {}) or propostas.keys() & igualdades.keys():
            raise ObservacaoInconsistente()
        return propostas, igualdades, protegidos, suspensos, guarda_entrega

    def ata_json(ata):
        return json.loads(json.dumps(ata or {}))

    def delta_d1(gravada, atual, controle):
        # Compara a mesma chave nas três atas do ato. Chaves só da ata
        # persistida podem pertencer a outra operação (portas/celula.py:1233).
        ausente = object()
        return any(
            atual.get(k, ausente) != gravada.get(k, ausente)
            and atual.get(k, ausente) != controle.get(k, ausente)
            for k in atual.keys() | controle.keys()
        )

    universo = CelulaDia.objects.filter(colaborador__empresa_id__in=EMPRESAS, data__lt=hoje)
    saida["denominador_universo"] = universo.aggregate(
        pares=Count("pk"), colabs=Count("colaborador_id", distinct=True),
    )
    empresas = Empresa.objects.in_bulk(EMPRESAS)

    @cache
    def competencia(empresa, dia):
        return janela_atual(dia, empresas[empresa])[1]

    @cache
    def exportada(empresa, mes, ano):
        try:
            with transaction.atomic():
                return competencia_entregue(empresa, mes, ano), None
        except Exception as exc:
            falhou("consulta_exportacao", exc, 0)
            return None, type(exc).__name__

    lotes = defaultdict(dict)
    for empresa, cid, dia in universo.order_by(
            "colaborador__empresa_id", "colaborador_id", "data").values_list(
                "colaborador__empresa_id", "colaborador_id", "data"):
        conferir_prazo()
        fim = competencia(empresa, dia)
        entregue, erro = exportada(empresa, fim.month, fim.year)
        if erro is not None:
            pares_sem_conclusao["consulta_exportacao"][erro] += 1
        r = Linha(empresa, cid, dia, fim.strftime("%Y-%m"), entregue)
        grupos["universo"].append(r)
        lotes[cid][dia] = r
    saida["censo_concluido"] = True

    for cid, registros in lotes.items():
        conferir_prazo()
        try:
            with transaction.atomic():
                colab = Colaborador.objects.select_related("empresa").get(pk=cid)
                cels = list(CelulaDia.objects.filter(
                    colaborador=colab, data__lt=hoje).order_by("data"))
                if {cel.data for cel in cels} != registros.keys():
                    raise ObservacaoInconsistente()
                ordinaria, iguais, d1, _, guarda = passada(colab, cels)
        except Exception as exc:
            falhou("ordinaria", exc, len(registros))
            continue
        grupos["lote_ordinario_concluido"].extend(registros.values())
        candidatos = {}
        fechadas = {}

        for cel in cels:
            conferir_prazo()
            dia = cel.data
            r = registros[dia]
            no_horizonte = r.competencia >= PISO
            if dia in ordinaria:
                grupos["ordinaria_alcanca"].append(r)
                if no_horizonte and d1.get(dia):
                    grupos["ordinaria_alcanca_com_d1_no_horizonte"].append(r)
            if not no_horizonte:
                continue
            if dia in guarda and d1.get(dia):
                grupos["d1_barrado_pela_guarda_de_entrega"].append(r)
            if dia not in iguais:
                continue
            grupos["pulo_por_igualdade_no_horizonte"].append(r)
            if not d1.get(dia) or not cel.julgada_em or cel.veredito == "nunca_bateu":
                continue
            grupos["pulo_por_igualdade_com_d1"].append(r)
            try:
                with transaction.atomic():
                    if cartorio.houve_fato_novo(cid, dia, cel.julgada_em, ate=agora):
                        grupos["excluidos_com_fato_novo"].append(r)
                        continue
                    if r.exportada is None:
                        continue  # Já contabilizado em consulta_exportacao.
                    fim = competencia(r.empresa, dia)
                    chave = (fim.month, fim.year)
                    if chave not in fechadas:
                        fechada = r.exportada or competencia_fechada_para_celula(
                            r.empresa, *chave, colaborador_id=cid)
                        fechadas[chave] = fechada
            except Exception as exc:
                falhou("elegibilidade", exc, 1)
                continue
            candidatos[dia] = (cel, r, fechadas[chave])
            grupos["denominador_da_comparacao"].append(r)

        if not candidatos:
            continue
        try:
            with transaction.atomic():
                atuais, _, _, _, _ = passada(colab, cels, forcar=True)
        except Exception as exc:
            falhou("proposta_forcada", exc, len(candidatos))
            continue

        diferencas = {}
        for dia, (cel, r, fechada) in candidatos.items():
            conferir_prazo()
            try:
                ata, par, impressao = atuais[dia]
                if impressao != iguais[dia] or ata is None:
                    raise ObservacaoInconsistente()
                atual = ata_json(ata)
                gravada = cel.ata or {}
                if not delta_d1(gravada, atual, gravada) and par[0] == cel.veredito:
                    grupos["comparacao_concluida"].append(r)
                    continue
                diferencas[dia] = (cel, r, fechada, gravada, atual, par[0])
            except Exception as exc:
                falhou("comparacao_com_gravado", exc, 1)

        if not diferencas:
            continue
        try:
            with transaction.atomic():
                controles, _, _, suspensos, _ = passada(
                    colab, cels, forcar=True,
                    suspender={dia: d1[dia] for dia in diferencas},
                )
        except Exception as exc:
            falhou("controle_d1", exc, len(diferencas))
            continue

        for dia, (cel, r, fechada, gravada, atual, veredito) in diferencas.items():
            conferir_prazo()
            try:
                ata_sem, par_sem, _ = controles[dia]
                if not suspensos.get(dia) or ata_sem is None:
                    raise ObservacaoInconsistente()
                mudou_ata = delta_d1(gravada, atual, ata_json(ata_sem))
                mudou_veredito = veredito != cel.veredito and veredito != par_sem[0]
            except Exception as exc:
                falhou("comparacao_com_controle", exc, 1)
                continue
            grupos["comparacao_concluida"].append(r)
            if not (mudou_ata or mudou_veredito):
                continue
            if fechada:
                grupos["delta_d1_fora_de_aberta"].append(r)
                continue
            grupos["residuo"].append(r)
            if mudou_ata:
                grupos["residuo_ata"].append(r)
                if mudou_veredito:
                    grupos["residuo_ata_e_veredito"].append(r)
            else:
                grupos["residuo_so_veredito"].append(r)
            if len(exemplos) < 15:
                exemplos.append({"pk": cel.pk, "dia": dia.isoformat()})


log_anterior = logging.root.manager.disable
alarme_anterior = signal.signal(signal.SIGALRM, parar_no_teto)
try:
    signal.setitimer(signal.ITIMER_REAL, max(0.001, prazo - monotonic()))
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        if (settings.SETTINGS_MODULE != "config.settings.sombra"
                or connection.settings_dict["NAME"] != "sombra"
                or connection.settings_dict["HOST"] != "sombra_db"):
            raise ForaDaSombra()
        instante = timezone.now()
        agora = timezone.localtime(instante)
        saida["agora"] = agora.isoformat()
        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            with connection.execute_wrapper(limitar_sql), patch.object(timezone, "now", lambda: instante):
                with connection.cursor() as cursor:
                    cursor.execute("SELECT current_database(), current_schema()")
                    if cursor.fetchone() != ("sombra", "juliani"):
                        raise ForaDaSombra()
                medir(agora)
except TetoAtingido:
    saida["teto_atingido"] = True
    saida["interrompida"] = True
except Exception as exc:
    falhou("sonda", exc, 0)
    saida["interrompida"] = True
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, alarme_anterior)
    logging.disable(log_anterior)

saida["segundos"] = round(monotonic() - inicio, 3)
saida["grupos"] = {nome: perfil(linhas) for nome, linhas in grupos.items()}
saida["excecoes_por_tipo"] = dict(falhas)
saida["pares_sem_conclusao_por_tipo"] = dict(pares_sem_conclusao)
saida["exemplos"] = exemplos
print(json.dumps(saida, ensure_ascii=False, sort_keys=True))
```

- `denominador_universo` cobre todas as células passadas das empresas 2, 3 e 4. `lote_ordinario_concluido` e `comparacao_concluida` mostram a cobertura de cada etapa, inclusive com teto ou falhas. Cada grupo conta colaboradores distintos e pares por empresa e competência. [app/config/crons.py:17] [app/ponto/management/commands/processar_cartorio.py:46] [app/escala/models.py:1847] [app/ponto/janelas.py:72]
- `ordinaria_alcanca` conta os dias que chegam à proposta no ramo normal. `pulo_por_igualdade_com_d1` exige um dos dois pulos por igualdade e um par preservado no casamento efetivo, observado no dia do turno. [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:1743] [app/ponto/services/cartorio.py:1788] [app/escala/utils.py:818] [app/escala/utils.py:1798] [app/escala/utils.py:1849]
- `residuo` exige competência aberta, ausência de fato novo e diferença na mesma chave da ata ou no veredito, tanto diante do gravado quanto diante do controle em memória com aquele D1 suspenso. `residuo_ata_e_veredito` é a interseção. `residuo_so_veredito` completa o total com `residuo_ata`. [app/ponto/services/cartorio.py:383] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:1788] [app/escala/utils.py:603] [app/escala/utils.py:686]
- `pares_exportados` usa a exportação vigente. `delta_d1_fora_de_aberta` conta diferenças observáveis em competências excluídas do resíduo, inclusive por holerite publicado. A guarda de entrega também pode barrar a proposta. Impacto no TXT ou no dinheiro exportado [nao verificado]. [app/folha/export.py:693] [app/folha/export.py:702] [app/ponto/services/cartorio.py:1651] [app/folha/export.py:736] [nao verificado]
- `apply_=False` mantém emissão, carimbo e lavra atrás das guardas do serviço. A ata comparada é a proposta em memória. A lavra pode acrescentar metadados depois, e o veredito usado vem da própria porta. [app/ponto/services/cartorio.py:1489] [app/ponto/services/cartorio.py:2094] [app/ponto/services/cartorio.py:2149] [app/ponto/services/cartorio.py:2177] [app/ponto/portas/celula.py:1139] [app/ponto/portas/celula.py:1233]
- Use o shell com `config.settings.sombra`. Nesta cópia, `--rodar` lê uma métrica em produção e grava logs antes ou durante a execução da sonda. Execução, contagens e vínculo da cópia com o hash informado [nao verificado]. [app/config/settings/sombra.py:4

[truncado em 20000 de 20042 caracteres]

## 12/12 15:09 · sessao 7c69721fb3ed · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda via bin/sonda_leitura.sh | onde: app/chamados/services/disputa_emissao.py:1175–1196

```python
import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, timedelta
from time import monotonic
from unittest.mock import patch

from django.core.exceptions import ObjectDoesNotExist
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.modulos import data_do_chamado
from chamados.catalogo.motor import VIVOS
from chamados.data_evento import data_evento_do_contexto
from chamados.juizes import celula_do_dia_agora, dia_sem_trabalho, resolvedora_valida
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.services import disputa_emissao as repasse
from chamados.services.declaracao_texto import _MOTIVO_POR_MARCO, instancia_do_motivo
from chamados.services.fabrica_da_celula import (
    dia_nunca_bateu_sem_adesao,
    limbo_vai_a_pauta,
    motivos_a_perguntar,
    motivos_sem_pauta_do_limbo,
    vencidos_no_instante,
)
from chamados.services.fio import universo_do_fato
from chamados.services.materializacao import _achar_batida_origem, _coberto_por_ausencia
from chamados.services.vigia_fio import competencia_do_dia_entregue
from escala.servico_jornada import classificar_falta
from ponto.janelas import janela_atual
from ponto.marcos import marco_sem_par_do_chamado
from ponto.turnos import dia_do_turno_da_batida, dia_do_turno_da_celula


class Teto(BaseException):
    pass


def interromper(_sinal, _frame):
    raise Teto()


def tipo_excecao(exc):
    return type(exc.__cause__ or exc).__name__


def alvos(ch, marcas, falhas):
    colab = ch.colaborador
    ctx = ch.contexto_json or {}
    por_ata = repasse.cobra_marcos_da_ata(ch)

    # Passagem de complemento anterior ao filtro. disputa_emissao.py:1085–1126
    if not por_ata:
        viva = (PerguntaDisputa.objects
                .filter(chamado_destino=ch, materializada_em__isnull=True)
                .select_related("disputa").first())
        if viva is not None:
            dia = data_evento_do_contexto(ctx)
            if dia is None and not viva.conversa:
                dia = viva.data_evento
            yield dia, viva.disputa, "complemento", None
            return

    disputa = repasse.colaborador_em_disputa(colab)
    # Entradas de cada ramo. disputa_emissao.py:1173–1298
    if ch.categoria == "intervalo_ausente":
        encontrou_dia = False
        for marco in ctx.get("marcos_faltantes") or ():
            if not isinstance(marco, dict):
                continue
            try:
                dia = date.fromisoformat(marco.get("data"))
            except (TypeError, ValueError) as exc:
                falhas.add(tipo_excecao(exc))
                marcas.add("sem_dia")
                continue
            encontrou_dia = True
            chave = ("int_ida", "S") if marco.get("tipo") == "S" else ("int_volta", "E")
            yield dia, disputa, "intervalo", _MOTIVO_POR_MARCO[chave]
        if not encontrou_dia:
            marcas.add("sem_dia")
    elif por_ata:
        bruto = data_do_chamado(ch.modulo_origem, ctx)
        dia = date.fromisoformat(str(bruto)[:10])
        yield dia, disputa, "ata", None
    else:
        batida = _achar_batida_origem(ch)
        if batida is not None:
            yield dia_do_turno_da_batida(colab, batida), disputa, "batida_origem", None
        else:
            yield data_evento_do_contexto(ctx), disputa, "fallback", None


def avaliar(ch, inicio, hoje, agora, memo, marcas, falhas):
    colab = ch.colaborador
    if marco_sem_par_do_chamado(ch):
        marcas.add("batida_sem_par")
        return {}
    if not repasse.chamado_orfao_e_regularizavel(ch):
        marcas.add("fora_do_repasse")
        return {}
    if repasse.dia_na_lista_do_admin(colab, ch):
        marcas.add("lista_admin")
        return {}

    resultado = {}
    for dia, disputa, ramo, motivo_direto in alvos(ch, marcas, falhas):
        if dia is None:
            marcas.add("sem_dia")
            continue
        if not inicio <= dia <= hoje:
            marcas.add("dia_fora_da_janela")
            continue
        marcas.add("na_janela")
        cel = celula_do_dia_agora(colab, dia)
        if cel is None:
            marcas.add("sem_celula")
        try:
            empresa = colab.empresa if colab.empresa_id is not None else None
        except ObjectDoesNotExist as exc:
            falhas.add(tipo_excecao(exc))
            empresa = None
        if empresa is None:
            marcas.add("sem_empresa")
        if cel is None or empresa is None:
            continue

        cel.colaborador = colab  # Reusa a instância já lida, em memória.
        if dia_nunca_bateu_sem_adesao(cel):
            marcas.add("sem_adesao")
            continue
        if _coberto_por_ausencia(colab, dia):
            marcas.add("coberto_por_ausencia")
            continue

        # Destino CADASTRO e motivos devidos. fabrica_da_celula.py:92–157,199–207
        vencidos = vencidos_no_instante(colab, cel, hoje, agora)
        if (vencidos is None and dia < hoje and colab.situacao == "ativo"
                and not dia_sem_trabalho(cel)):
            marcas.add("cadastro")
            continue
        devidos = set(motivos_a_perguntar(cel, hoje, agora, vencidos=vencidos))
        if not devidos:
            marcas.add("sem_motivo_devido")
            continue

        if ramo in ("batida_origem", "fallback"):
            if ramo == "fallback" and not repasse._tem_base(colab, dia):
                marcas.add("sem_base")
                continue
            _, motivo_direto, _ = classificar_falta(colab, dia, agora=agora)
            if motivo_direto is None:
                marcas.add("classificador_sem_motivo")
                continue

        motivos = {motivo_direto} if motivo_direto is not None else set()
        if ramo != "intervalo":
            pode, faltantes = repasse._ata_do_dia(colab, dia)
            if not pode:
                marcas.add("sem_ata")
                continue
            motivos.update(
                _MOTIVO_POR_MARCO.get((posicao, tipo))
                for dia_marco, posicao, tipo, _hora in (faltantes or ())
                if dia_marco == dia
            )

        # Os quatro motivos nominais são da família MARCO.
        # catalogo/motivos.py:34–49, services/fio.py:2156–2165
        dia_turno = dia_do_turno_da_celula(dia)
        dono_id = disputa.colaborador_id if disputa is not None else colab.pk
        for motivo in sorted(motivos & devidos):
            if disputa is not None and repasse._ja_perguntou(disputa, motivo, dia_turno):
                marcas.add("ja_perguntou")
                continue
            linha = PerguntaDisputa(
                colaborador_id=dono_id, conversa=False, motivo=motivo,
                instancia_marco=instancia_do_motivo(motivo),
            )
            valida, _ = resolvedora_valida(ch, linha, dia_do_fato=dia_turno)
            if not valida:
                marcas.add("destino_recusado")
                continue
            if universo_do_fato(dono_id, motivo, dia_turno):
                marcas.add("fato_ja_tem_pergunta")
                continue

            _, fim = janela_atual(dia, empresa)
            exportada = competencia_do_dia_entregue(dia, empresa, memo=memo)
            pauta = None
            if limbo_vai_a_pauta(cel, [motivo], memo=memo):
                pauta = ("pauta_faltante" if motivos_sem_pauta_do_limbo(cel, [motivo])
                         else "pauta_registrada")
            resultado[(colab.pk, dia, motivo)] = (
                empresa.pk, fim.strftime("%Y-%m"), exportada, pauta, ch.pk,
            )
    return resultado


GRUPOS = ("elegiveis", "exportadas", "pauta_faltante", "pauta_registrada")


def quadro():
    return {grupo: [set(), set(), 0] for grupo in GRUPOS}


def resumir(triplas):
    total = quadro()
    empresas = defaultdict(quadro)
    competencias = defaultdict(quadro)
    exemplos = {}
    for (colab, dia, _motivo), dados in triplas.items():
        empresa, competencia, exportada, pauta, pk = dados
        grupos = ["elegiveis"]
        if exportada:
            grupos.append("exportadas")
        if pauta is not None:
            grupos.append(pauta)
            if len(exemplos) < 15:
                exemplos[(pk, dia)] = {"pk": pk, "dia": dia.isoformat()}
        for recorte in (total, empresas[empresa], competencias[competencia]):
            for grupo in grupos:
                recorte[grupo][0].add(colab)
                recorte[grupo][1].add((colab, dia))
                recorte[grupo][2] += 1

    def contagens(recorte):
        return {
            grupo: {"colabs": len(colabs), "pares_colab_dia": len(pares), "triplas": n}
            for grupo, (colabs, pares, n) in recorte.items()
        }

    return {
        "total": contagens(total),
        "por_empresa_pk": {pk: contagens(q) for pk, q in empresas.items()},
        "por_competencia": {mes: contagens(q) for mes, q in competencias.items()},
        "exemplos": list(exemplos.values()),
    }


inicio_relogio = monotonic()
agora = timezone.now()
hoje = timezone.localdate(agora)
inicio = hoje - timedelta(days=29)
universo = None
registros = []
erros_globais = Counter()
memo = {}
completo = teto_atingido = False
falhas_ativas = set()


def recolher_log(_logger, registro):
    # core/observ.py:73–82 registra exceções engolidas com exc_info.
    if registro.exc_info and registro.exc_info[1] is not None:
        falhas_ativas.add(tipo_excecao(registro.exc_info[1]))


sinal_anterior = signal.signal(signal.SIGALRM, interromper)
try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()), \
            patch.object(logging.Logger, "callHandlers", recolher_log):
        # 25 s de margem para cancelar SQL, encerrar a transação e emitir o JSON.
        signal.setitimer(signal.ITIMER_REAL, max(0.001, 875 - (monotonic() - inicio_relogio)))
        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '10s'")
            qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
            universo = qs.count()
            ultimo_pk = 0
            while True:
                lote = list(qs.filter(pk__gt=ultimo_pk).select_related(
                    "colaborador", "celula"
                ).order_by("pk")[:100])
                if not lote:
                    completo = True
                    break
                for ch in lote:
                    marcas, falhas_ativas = set(), set()
                    itens = {}
                    try:
                        with transaction.atomic():  # savepoint por chamado
                            itens = avaliar(ch, inicio, hoje, agora, memo, marcas, falhas_ativas)
                            if falhas_ativas:
                                transaction.set_rollback(True)
                    except Exception as exc:
                        falhas_ativas.add(tipo_excecao(exc))
                    registros.append((ch.pk, marcas, falhas_ativas, {} if falhas_ativas else itens))
                    ultimo_pk = ch.pk
                    falhas_ativas = set()
        if falhas_ativas:
            erros_globais.update(falhas_ativas)
except Teto:
    teto_atingido = True
    erros_globais.update(falhas_ativas)
except Exception as exc:
    falhas_ativas.add(tipo_excecao(exc))
    erros_globais.update(falhas_ativas)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)

marcas_total = Counter()
erros_por_tipo = Counter()
triplas = {}
chamados_com_erro = 0
for _, marcas, erros, itens in registros:
    marcas_total.update(marcas)
    erros_por_tipo.update(erros)
    chamados_com_erro += bool(erros)
    triplas.update(itens)

saida = resumir(triplas)
saida["cobertura"] = {
    "schema": "juliani",
    "dia_inicial": inicio.isoformat(),
    "dia_final": hoje.isoformat(),
    "universo_chamados_vivos": universo,
    "chamados_com_tentativa_encerrada": len(registros),
    "chamados_com_erro": chamados_com_erro,
    "chamados_sem_tentativa_encerrada": None if universo is None else universo - len(registros),
    "ultimo_pk_concluido": registros[-1][0] if registros else None,
    "varredura_completa": completo and not teto_atingido and not erros_globais,
    "teto_atingido": teto_atingido,
    "segundos": round(monotonic() - inicio_relogio, 2),
}
saida["marcas_por_chamado"] = dict(marcas_total)
saida["erros_por_tipo"] = dict(erros_por_tipo)
saida["erros_globais_por_tipo"] = dict(erros_globais)
print(json.dumps(saida, ensure_ascii=False, sort_keys=True))
```

- `cobertura` usa todos os chamados `VIVOS` como denominador e aplica 30 datas inclusivas ao dia do ramo. `na_janela` conta chamados com pelo menos um dia recuperado nesse recorte. `app/chamados/catalogo/motor.py:24–29` · `app/chamados/services/disputa_emissao.py:1090–1097,1181–1192,1217–1224,1247–1264,1276–1295`
- `elegiveis` conta colabs, pares e triplas distintos que passaram pelas guardas do repasse nominal e pelo juiz de motivos devidos. `app/chamados/services/disputa_emissao.py:841–855,1430–1467` · `app/chamados/services/fabrica_da_celula.py:92–157` · `app/chamados/services/fio.py:2307–2358`
- `exportadas` usa o corte da empresa e o TXT vigente no retrato. As distribuições usam o PK da empresa e o mês de fechamento da competência. `app/ponto/janelas.py:72–75` · `app/chamados/services/vigia_fio.py:839–861` · `app/folha/export.py:661–699`
- `pauta_faltante` e `pauta_registrada` repartem as triplas que `limbo_vai_a_pauta` encaminha ao DP. A guarda reconhece Pauta viva, feita ou cancelada. Os dois leitores retornam decisão e dedup por `SELECT`. `app/chamados/services/fabrica_da_celula.py:223–231,251–265`
- `marcas_por_chamado` admite sobreposição e expõe `sem_dia`, `sem_celula` e `sem_empresa`. `erros_por_tipo` conta cada tipo uma vez por chamado, inclusive exceções registradas com `exc_info`. Com teto ou erro global, `cobertura` identifica a parte encerrada. `app/chamados/juizes.py:469–474` · `app/chamados/services/vigia_fio.py:850–861` · `app/core/observ.py:73–82`
- A leitura é por chamado. O efeito da ordem do lote, da trava e da chamada final a `perguntar_entradas_pendentes` fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1070–1084,1241–1246,1309–1315`
- A execução em produção, o limbo no instante dos 32 nascimentos históricos e qualquer efeito financeiro ficam [nao verificado]. `bin/sonda_leitura.sh:236–240` · `app/docs/RELATO.md:500,542`

## 12/12 15:07 · sessao 588d7adb4a82 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO ao carimbo D2 na origem da recusa | onde: app/chamados/services/materializacao.py:1901

**DECIDIDO PELA LEI L-001, L-004 e L-061: REDUZIR ESCOPO | contestavel.** O LAÇO disparou com 4 → 4 bloqueios no mesmo arquivo. A lâmpada do próprio marco já decide o D2. O corte MENOS-E-MAIS reforça a cura na origem e exige corte com custo escrito para mecanismo novo de casuísmo. O anexo registra 22 arquivos, 2.707 inserções e 228 remoções. `x_verif_c24_r.md:1` · `x_verif_c28_r.md:1` · `CLAUDE.md:193–200` · `app/docs/LEIS.md:59,62,95` · `x_aval_menos_e_mais.txt:1` · `x_diffstat.txt:23`

A verificação é estática. A comparação com `f02977b26` usa os laudos e os contratos preservados na cópia. A árvore Git dos dois hashes, a execução dos REDs, o contador e o desfecho em produção ficam [nao verificado].

## 1. Os quatro bloqueios da c28

| Bloqueio | Veredito e origem |
|---|---|
| **1. Data antiga sob a trava** | **Procede.** O seletor consulta `_data_em_disputa`, que chama `data_do_fato_de`. A função devolve `_dfd_memo` antes de consultar o chamado. O plantador faz `refresh_from_db()` na **mesma** âncora e chama o seletor de novo. A validação também reutiliza a instância na próxima iteração. O memo já existia. A brecha específica entre seleção, soltura e retomada da trava nasceu com a antecipação. `app/chamados/services/materializacao.py:176–184,2406,2588–2591` · `app/chamados/services/fio.py:68–94` · `app/chamados/services/validacao.py:770–775,842–853` · `x_verif_c28_r.md:5` |
| **2. C7 veta fechos inteiros e os chamadores seguem** | **Procede.** `fechar()` devolve `False` por colisão antes do carimbo das mudas, inclusive na porta de desligamento. O desligamento segue para os chamados. O comando incrementa `fechadas` e `remover_motivo` devolve `estado='fechada'`. A cauda já usa o booleano real. O veto geral nasceu na obra. A porta já tinha retornos `False` para situações específicas, e o laudo identifica o descompasso com chamadores que conservaram o fluxo anterior. `app/chamados/models.py:2077–2091,2177,2278–2296,2514–2515` · `app/colaboradores/services/desligamento.py:202–220` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:87–94` · `app/chamados/services/materializacao.py:2318` |
| **3. Item comum perdeu rollback** | **Procede no lote web e no chat.** A ação roda sem `atomic` externo por item. A validação grava e sai do `atomic` interno antes de chamar o lote. Uma falha técnica ao consultar as prontas deixa a validação gravada. A regressão nasceu na obra, conforme a comparação do laudo. A CLI ainda envolve a chamada em `atomic` por item. `app/chamados/services/validacao.py:859,909–921,1245–1252` · `app/chamados/services/materializacao.py:2634–2638` · `app/chamados/views_cobrar.py:279,405` · `app/core/views_ia.py:181` · `app/chamados/management/commands/validar_classe_a.py:117–132` · `x_verif_c28_r.md:9` |
| **4. Devolução fora do D2** | **Procede.** Lote granular e passivo devolvem qualquer `COLISAO` sem terminal, inclusive a das 17h exigida pelo teste. A porta limpa autor e instante, grava `DEVOLUCAO` e conserva a resposta. `reabrir=False` conserva o estado da disputa. A devolução unitária O261 já existia. As chamadas genéricas do lote e do passivo, e a extensão a `data_hora`, são da obra. O falso terminal por `fato_ocupado` é o defeito anterior que motivou o D2. `app/chamados/services/materializacao.py:2596–2600` · `app/chamados/services/passivo_validado.py:625–630` · `app/chamados/services/validacao.py:294–333,876–903` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–77` · `app/docs/BACKLOG.md:2581` |

## 2. O aval literal e o que pode sair

> PerguntaDisputa de marco do dia seguinte ao turno (saida que cruza meia-noite): censo Codex ja; matriz D1 texto / D2 fato_ocupado so com fato_do_marco_no_espelho / D3 reabertura da recusada; construtor depois do pouso E3 (juizes.py em comum); contador vigia esperado 0; RED col999 28/10 + #56641 [nao verificado]

O registro posterior muda a ordem, manda abrir a obra em cópia do main com pouso próprio e põe o rebase da E3 depois. Os três efeitos pedidos estão na matriz acima. `app/docs/PROMPTS.md:2161,2167`

Podem sair do recorte D2 o seletor e a antecipação de saídas pelo PK, o commit separado, a abertura da transação no Fio e no lote classe A, os parâmetros de contagem do lote, o veto de colisão em C7 e no beco, a devolução genérica em lote/passivo e a mudança da política de exceção para todos os plantios. O RED que exige a sobrevivência da saída após falha da âncora testa uma garantia acrescentada pela candidata. O D1 de texto e o D3 de reabertura continuam na matriz da obra. `app/chamados/services/materializacao.py:2263–2280,2463–2511,2596–2605,2635–2638` · `app/chamados/services/validacao.py:829–853,917–929,1247–1252` · `app/chamados/services/fio.py:882–894` · `app/chamados/models.py:2281–2282` · `app/chamados/services/becos.py:55–57` · `app/chamados/services/passivo_validado.py:627–630` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:837–859` · `app/docs/PROMPTS.md:2161`

## 3. Menor diff por efeito pedido

- **D1, data no texto.** Na emissão, formatar a data civil do **instante do marco cobrado**, já derivável pelo leitor dos marcos, e gravar o texto pela porta de nascimento. Hoje há emissão que formata diretamente o dia do turno. Para o caso nominal, o texto pede a saída de **29/10** e `data_evento` identifica o turno de **28/10**. Os leitores no app e no Fio já exibem o texto gravado. A rota exata que emitiu #51467 fica [nao verificado]. `app/chamados/services/disputa_emissao.py:354–355,454–461,855–864,892–901,1253–1261` · `app/ponto/juiz_batida.py:109–133` · `app/chamados/models.py:3312–3322` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` · `app/docs/BACKLOG.md:2581`
- **Plantio da saída.** A combinação já existe na cópia. `_ts_tipo_do_plantio` usa o ajuste overnight para o instante em D+1, e o registrador recebe o dia do turno separadamente. `_slot_esperado` lê o mesmo derivador. O menor recorte preserva essa cadeia e prova sua passagem pelo escritor real com o RED nominal. Para uma batida real já no espelho, a pertença vem do T1. `app/chamados/services/materializacao.py:777–795,1700–1710` · `app/chamados/juizes.py:313–355,420–424` · `app/ponto/registro_batida.py:191–201,221–232` · `app/ponto/turnos.py:3079–3105`
- **D2, destino da colisão.** Depois da recusa real do S148, manter o motivo e a ocorrência e condicionar o terminal à leitura fresca de `fato_do_marco_no_espelho(p) is True`. O ponto de entrada é `_carimbar_recusa`. O escritor é `PerguntaDisputa.carimbar`, com `DecisaoPergunta.registrar` e a lavra no ato. A recusa sem terminal usa a devolução unitária O261 onde ela já integra a validação. Isso importa porque o C6 também tira de circulação uma pergunta só por ela continuar validada. Leitores do resultado são C6 e o recibo de aplicação. `app/ponto/registro_batida.py:221–228` · `app/chamados/services/materializacao.py:1930–1946,979–985` · `app/chamados/models.py:3699–3704,3773–3781` · `app/chamados/services/validacao.py:876–903` · `app/chamados/juizes.py:1039–1074,1617–1620`
- **D3, reabertura da recusada.** A reabertura tem escritor próprio. Para o terminal legado, há trabalho separado de elegibilidade: `fato_ocupado` ainda integra as vias de identidade, e o filtro de carimbos desfazíveis o exclui tanto da Relavra quanto do Vigia. A devolução nova do lote também pula quem já está terminal. O recorte D2 impede a repetição do falso terminal. O RED de D3 precisa provar a recuperação da recusada pela porta existente, com trilha. `app/chamados/services/disputa_emissao.py:1663–1698` · `app/chamados/models.py:3038` · `app/chamados/services/relavra_via.py:171–184,236–261` · `app/chamados/services/vigia_fio.py:819–835` · `app/chamados/services/passivo_validado.py:627–630`

## 4. Destino de cada bloqueio e RED

| Bloqueio | Destino e prova |
|---|---|
| **1** | **Sai com a antecipação.** Se a guarda do caminho que ficou ainda receber instância reaproveitada, curar na entrada de `_data_em_disputa` sob a trava, com pergunta e chamado frescos para o juiz existente. **RED:** aquecer o memo com dia 28, mudar o dia do chamado para 29 antes da tomada da trava e exigir `DATA_EM_DISPUTA` antes de qualquer escrita. `app/chamados/services/materializacao.py:176–184,2158–2181,2571–2591` · `app/chamados/services/fio.py:75–94` |
| **2** | **Sai com o veto geral.** Restaurar o contrato do fecho na porta e retirar a consulta especial do beco. **REDs:** desligamento com muda e resposta já julgada; comando conta só disputa efetivamente fechada; no D2, uma irmã distante já pronta continua alcançável pelo Regularizar. Se a irmã ainda se perder no fluxo nominal, a cura fica no ato automático que a retirou da fila, com o inventário existente de prontas e o RED pela porta real. O cenário de teste do laudo já fornece o ponto de partida. `app/chamados/models.py:2281–2307,2514–2515` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89–95` · `app/chamados/services/materializacao.py:2388–2396` · `app/chamados/services/fio.py:121–134,948–959` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162–1168` |
| **3** | **Sai ao restaurar o `atomic` por item.** A fronteira fica em `validar_lote_classe_a`, envolvendo a ação inteira e a reconferência de classe sob trava. **RED:** dois itens comuns, primeiro concluído, segundo com exceção na consulta do lote após `_carimbar_validacao`. Exigir a mesma exceção, primeiro item persistido e segundo sem ato de validação, projeção ou batida. `app/chamados/services/validacao.py:790–805,859,921,1245–1252` · `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752–770` |
| **4** | **Sai a devolução genérica. Fica a cura do falso terminal na origem.** **REDs:** colisão diurna de 17h no lote e no passivo sem novo `DEVOLUCAO` em relação à base. Colisão do marco noturno com lâmpada `False` ou `None` conserva batida alheia e motivo, sem terminal. Com `True`, carimba com autor e lavra, sem duplicar ocorrência no reenvio. O D3 tem RED próprio sobre a recusada. `app/chamados/services/materializacao.py:1930–1946,2596–2600` · `app/chamados/services/passivo_validado.py:625–630` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–86` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123–148` · `app/docs/PROMPTS.md:2161` |

## 5. Fronteira do `atomic`

**O D2 dispensa o commit próprio da saída.** Seu aceite é sobre a evidência do marco no momento do carimbo. A antecipação existe para plantar uma irmã antes da âncora e fazê-la sobreviver a uma falha posterior da âncora. Com a fronteira da base, o item comum volta inteiro quando uma exceção escapa da ação. Itens anteriores concluídos continuam gravados. Se houver uma saída plantada dentro do mesmo item que falhou, ela volta com esse item. `app/docs/PROMPTS.md:2161` · `app/chamados/models.py:3699–3704` · `app/chamados/services/validacao.py:842–853,859,921` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:837–859` · `x_verif_c28_r.md:9`

## 6. Pergunta de lei

**nenhuma.** L-085 resolve a pertença ao dia de início. L-061 e 4a resolvem a prova do próprio marco. L-001, L-002 e L-007 e os contratos de turno, chamado e batida apontam os juízes e escritores existentes. L-130 e a matriz D1–D3 resolvem a distinção entre devolver validação e reabrir a pergunta. L-004, o corte MENOS-E-MAIS e o item (c) dão o limite do recorte. Frescor sob trava, fronteira da transação e recibo do fecho são encaixe técnico da PARADA 5. Os pontos ainda sem prova são de execução e de acervo. `app/docs/LEIS.md:59–65,95,117,151` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15` · `app/core/contratos_estruturais.py:91–100,224–231,265–275,501–506` · `app/docs/PROMPTS.md:2161,2813` · `app/docs/CORTES.md:628` · `x_aval_menos_e_mais.txt:1` · `CLAUDE.md:175–200` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## Brief fechado da próxima volta

- **Sai** antecipação, commit separado, opções de contagem do lote e seleção repetida no Fio. `app/chamados/services/validacao.py:829–853,917–929` · `app/chamados/services/fio.py:882–894`
- **Sai** veto geral de colisão no fecho e no beco. Volta o `atomic` por item da classe A, com reconferência sob trava. `app/chamados/models.py:2281–2282` · `app/chamados/services/becos.py:55–57` · `app/chamados/services/validacao.py:790–805,1245–1252`
- **Sai** `DEVOLUCAO` genérica do lote/passivo e a mudança geral de exceções. `app/chamados/services/materializacao.py:2263–2280,2596–2600` · `app/chamados/services/passivo_validado.py:627–630`
- **Fica** D2 no ato da recusa S148, com motivo, ocorrência, célula relida e `fato_ocupado` somente com lâmpada `True`. `app/chamados/services/materializacao.py:1930–1946` · `app/chamados/models.py:3699–3704,3773–3781`
- **REDs** col999 28/10 e #56641, S civil em D+1 ligada a D, lâmpada `False`/`None`/`True`, diurna à mesma distância do S148, reenvio e falha técnica após escritura da ocorrência. `app/docs/PROMPTS.md:2161` · `app/chamados/tests/test_a27_recusa_com_dono.py:79–119` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123–148,1170–1213`
- **REDs de contrato** rollback do segundo item comum, fecho com recibo verdadeiro, irmã alcançável e data trocada sob trava se a instância ainda for reutilizada. `app/chamados/services/validacao.py:859,921,1247–1252` · `app/chamados/services/materializacao.py:2318,2588–2591` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162–1168`
- **D1 e D3** permanecem na matriz, com RED do texto no emissor e RED da reabertura da recusada pela porta com trilha. Vigia esperado 0 é critério a medir. `app/docs/PROMPTS.md:2161` · `app/chamados/services/disputa_emissao.py:892–901,1663–1698` · `app/chamados/services/vigia_fio.py:819–835`
- **leitores:** slot e C6, lâmpada do marco, recibo de aplicação, app/Fio e Relavra/Vigia no D3. `app/chamados/juizes.py:372,1039,1613` · `app/chamados/services/materializacao.py:979` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` · `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819`
- **escritores:** `PerguntaDisputa.abrir` para o texto, `registrar_batida` para a batida, `_carimbar_recusa` → `carimbar` → `DecisaoPergunta.registrar` para o D2 e `reabrir_para_correcao` para o D3. `app/chamados/models.py:3312,3662,3781` · `app/ponto/registro_batida.py:191` · `app/chamados/services/materializacao.py:1901` · `app/chamados/services/disputa_emissao.py:1663`

_2436 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
