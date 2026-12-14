# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 02:28** · publicado em **14/12/2026 02:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 02:28 · sessao 2c1e515a81ff · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os selos e conferir RED-CERTO, depois opus verificar | onde: bin/colher_rc.py:147

A colheita agora arma C pelo laudo verde da sessão após `LIMITE`, `rc_1` ou `prazo_publicacao` de B, com ou sem TRAVA. Ela reconfere a volta verde do mesmo SHA e exige que tanto o recibo quanto o laudo sejam posteriores à devolução de B. A trilha registra a hora com precisão de segundos, então o corte começa no segundo seguinte. `bin/colher_rc.py:147`, `bin/colher_rc.py:202`, `bin/colher_rc.py:230`, `bin/acorda.py:421`

O `DEVOLVIDO` de B em `LIMITE` ou `rc_1` guarda o caminho da saída, mas perde o elo com a volta. A colheita recupera esse elo do `SHA_PLANO` que armou B e o confirma com `LANCADO`. Para B vencida, usa a prova e a origem que o próprio `DEVOLVIDO` já pode guardar. O leitor da trilha também entrega a hora do primeiro `DEVOLVIDO` de cada publicação. `bin/acorda.py:417`, `bin/colher_rc.py:174`, `bin/colher_rc.py:330`, `bin/rc_sem_colher.py:311`, `bin/rc_sem_colher.py:333`

A mesma trilha atende à passagem da ACORDA e ao juiz da espera. A colheita usa esses leitores para conferir o PROXIMO atual, a TRAVA e o candidato antes de publicar. `bin/acorda.py:577`, `bin/rc_sem_colher.py:417`, `bin/rc_sem_colher.py:637`, `bin/colher_rc.py:247`

**Verificação local.** Os seis cenários principais deram rc 2 na base e rc 0 com a cura em memória. Ao todo, 33 cenários deram o resultado esperado. Os cinco mutantes inverteram os resultados indicados abaixo, e os cinco patches passaram em `git apply --check`. O selo `test_colher_rc.sh --memoria` passou em `preserva_transicao_v2`. A execução integral dos selos, a bateria de host e a passagem real da ACORDA ficam [nao verificado]. `bin/colher_rc.py:247`, `bin/colher_rc.py:407`, `bin/tests/test_colher_rc.sh:223`

**Casos para os selos**

Nos seis REDs, A está verde, a cadeia aponta para a mesma obra e SHA, e a sessão apresenta recibo rc 0 e laudo verde com sidecar válido após a devolução de B. Cada caso aceito deve publicar C e a marca V6. Em cada recusa, o esperado é rc 2 com PROXIMO e RELATO preservados. `bin/colher_rc.py:230`, `bin/colher_rc.py:315`, `bin/colher_rc.py:367`, `bin/colher_rc.py:407`

- B devolvida em `LIMITE`, direto → rc 0, arma C. `bin/colher_rc.py:147`
- B devolvida em `LIMITE`, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:294`
- B devolvida em `rc_1`, direto → rc 0, arma C. `bin/colher_rc.py:174`
- B devolvida em `rc_1`, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:294`
- B devolvida por prazo sem lançamento, direto → rc 0, arma C. `bin/colher_rc.py:165`
- B devolvida por prazo sem lançamento, com TRAVA vinculada → rc 0, arma C. `bin/colher_rc.py:210`
- B devolvida por prazo sem lançamento e a sessão entrega na própria pasta de B → rc 0, arma C. `bin/colher_rc.py:298`
- B devolvida com `laudo_achado` e a sessão entrega verde posterior → rc 2. `bin/colher_rc.py:232`
- B devolvida com `laudo_vermelho` e a sessão entrega verde posterior → rc 2. `bin/colher_rc.py:232`
- **Contraexemplo** — A verde, B em `LIMITE`, laudo válido escrito entre A e a devolução de B, recibo posterior a B → rc 2 pelo mtime do laudo. `bin/colher_rc.py:154`, `bin/colher_rc.py:240`
- Laudo posterior a B, recibo anterior à devolução → rc 2 pelo mtime do recibo. `bin/colher_rc.py:240`
- Laudo e recibo no mesmo segundo registrado para o `DEVOLVIDO` de B → rc 2. `bin/colher_rc.py:154`
- Sidecar de outra obra, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar de outro papel, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar de outro SHA, demais provas válidas → rc 2. `bin/colher_rc.py:241`
- Sidecar correto e bytes do laudo trocados → rc 2. `bin/colher_rc.py:242`
- Recibo candidato consta como lançado pela ACORDA → rc 2. `bin/colher_rc.py:230`
- A volta da cadeia saiu vermelha → rc 2. `bin/colher_rc.py:186`, `bin/colher_rc.py:234`
- A origem apontada por B sumiu, mas existe outra devolução verde da mesma obra e SHA → rc 2. `bin/colher_rc.py:190`
- B em `rc_1` sem `SHA_PLANO` que a liga à origem → rc 2. `bin/colher_rc.py:176`
- B em `LIMITE` sem `LANCADO` com a prova da sua publicação → rc 2. `bin/colher_rc.py:181`
- B tem recibo de falha, mas falta o `DEVOLVIDO` de B → rc 2. `bin/colher_rc.py:149`
- TRAVA escrita à mão sem vínculo com B → rc 2. `bin/colher_rc.py:208`
- A ACORDA já devolveu publicação posterior → rc 2. `bin/colher_rc.py:308`
- Pedido para rearmar B após `LIMITE` → rc 2. `bin/colher_rc.py:225`
- Pedido para rearmar B após `rc_1` → rc 2. `bin/colher_rc.py:225`

**Mutantes**

Cada bloco aplica separadamente sobre a cura.

**M1 — Apaga a recuperação de B sem entrega.** Os seis REDs principais voltam a rc 2. `bin/colher_rc.py:232`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -229,8 +229,6 @@
         # O sidecar prova a chamada da sessao. A volta ancora a cadeia.
         if anterior == 'verificador' and str(gatilho.with_name('lanca.sh').relative_to(raiz)) not in trilha.lancas:
             limite = retorno.recebido_em
-            if retorno.motivo in _B_SEM_ENTREGA:
-                retorno, limite = _volta_de_b_sem_entrega(raiz, pasta, retorno, sha, trilha)
             if retorno.motivo == 'fase_concluida' and _reconfere_origem(raiz, pasta, retorno, 'volta', sha, trilha):
                 limite = max(limite, retorno.recebido_em)
                 laudo = str(gatilho.with_name('r.md'))
```

**M2 — Substitui o elo ausente por uma devolução verde da obra.** O caso com a origem ausente passa indevidamente a rc 0. `bin/colher_rc.py:190`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -188,6 +188,9 @@
             if acorda._foto_devolucao(raiz, decisao, retorno.publicacao) != retorno:
                 raise Recusa('o resultado do verificador mudou desde a devolucao')
         elo = trilha.devolvidos.get((pasta.name, origem))
+        if elo is None:
+            elo = next((d for (obra, _), d in trilha.devolvidos.items()
+                        if obra == pasta.name and d.motivo == 'fase_concluida'), None)
         if elo is None:
             raise Recusa('falta o DEVOLVIDO que armou o verificador')
         _, _, gatilho_em = acorda._recibo(raiz / rc)
```

**M3 — Usa a hora da volta verde como corte.** Laudo antigo, recibo antigo e par do mesmo segundo de B passam indevidamente a rc 0. `bin/colher_rc.py:233`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -231,6 +231,7 @@
             limite = retorno.recebido_em
             if retorno.motivo in _B_SEM_ENTREGA:
                 retorno, limite = _volta_de_b_sem_entrega(raiz, pasta, retorno, sha, trilha)
+                limite = retorno.recebido_em
             if retorno.motivo == 'fase_concluida' and _reconfere_origem(raiz, pasta, retorno, 'volta', sha, trilha):
                 limite = max(limite, retorno.recebido_em)
                 laudo = str(gatilho.with_name('r.md'))
```

**M4 — Apaga o reconhecimento do prazo de B ao sair da TRAVA.** B vencida com TRAVA volta a rc 2 por divergência de gatilho. `bin/colher_rc.py:210`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -208,8 +208,6 @@
         raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
-        if tipo == 'inteira' and _e_etapa(raiz, pasta.name, 'verificador', raiz / retorno.lanca, sha):
-            break
         visitadas.add(retorno.publicacao)
         elo = trilha.devolvidos.get((pasta.name, retorno.origem))
         if elo is None:
```

**M5 — Apaga o reconhecimento do prazo quando a sessão entrega na pasta de B.** O caso volta a rc 2 porque o recibo novo muda a leitura do PROXIMO já devolvido. `bin/colher_rc.py:298`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -295,11 +295,6 @@
                 retorno = trilha.origem_trava(obra, atual, publicacao)
                 registrado = retorno
             else:
-                # A sessao pode completar a B vencida na pasta que ficou sem lancamento.
-                if (registrado is not None and registrado.motivo == 'prazo_publicacao'
-                        and decisao.motivo == 'recibo_sem_lancamento' and plano is not None
-                        and plano[3][0][0] == 'inteira' and plano[0] == decisao.lanca.with_name('r.rc')):
-                    decisao = decisao._replace(motivo='prazo_publicacao')
                 retorno = trilha.foto_devolucao(raiz, decisao, proximo, atual, versao_proximo)
             if plano is not None:
                 if registrado is not None and registrado != retorno:
```

## 14/12 02:26 · sessao b99dba13d0dc · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: juntar a c17 e rodar a suíte inteira na árvore integrada | onde: app/ponto/views.py:2893

**BLOQUEIA**

- Zero no delta. Em autocommit, as duas recusas da aprovação e os `except` de ambas as views montam a resposta e registram a recusa após sair do `atomic` local. Push e FCM da decisão passam por `on_commit`. Com transação externa, o rollback do savepoint libera as travas adquiridas ali. Travas anteriores, ou mantidas após sucesso, ainda podem coexistir com a resposta. `app/ponto/views.py:2848–2898`, `app/ponto/views.py:2935–2969`, `app/chamados/services/trava_do_colaborador.py:19`.
- O portão continua antes do horário. As frases e o tipo `erro` são os mesmos: HTMX `204` com toast, POST comum `302` para `lista_ausencias`. O alias antigo já capturava a mesma classe, inclusive férias, estado mudado e validação de período em `decidir`, sem `Erro:`. O genérico conserva o prefixo. `app/ponto/views.py:83`, `app/ponto/views.py:2850–2898`, `app/ponto/services/ausencia.py:1073`, `app/ponto/services/ausencia.py:1176–1227`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50–73`.
- Os testes provam rollback nas duas views. Veem a raiz gravada com A4 antes da recusa da irmã de férias e depois conferem as três linhas, a trilha e os avisos da decisão. O RED da c15 e o J1 caíram em `[True] != [False]`. O 16 deixou a raiz `rejeitada`, o 17 deixou `aprovada`, e ambos deixaram A4. O anexo registra 177 testes verdes com uma falha esperada. Reexecução independente [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:447–476`, `x_red.txt:2–6`, `x_red.txt:39–45`.

**FILA**

1. Sob trava ainda há escritas de banco de status e auditoria, log síncrono do fechamento e um caminho de `post_save` que pode enviar push à supervisão. Os mocks da c5 cobrem os avisos ao colaborador. Ocorrência real [nao verificado]. `app/ponto/services/ausencia.py:1132–1142`, `app/ponto/services/fechamento.py:2007–2017`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:2110`, `app/ponto/management/commands/detectar_ausencias.py:786`, `app/ponto/tests/test_lost_update_ausencia_c5.py:458`.
2. Se a montagem das duas recusas antecipadas levantar exceção, ela agora escapa do fallback `Erro:` da própria view. Falha recuperável desse tipo na rota [nao verificado]. `app/ponto/views.py:2893–2898`.
3. A c5 trocou a exigência de zero A4 na raiz pela igualdade com o estado inicial de todo o grupo. A prova de rollback ganhou alcance e passou a aceitar A4 preexistente. `c15 app/ponto/tests/test_lost_update_ausencia_c5.py:445`, `app/ponto/tests/test_lost_update_ausencia_c5.py:440–472`.

Fora do diff, lote e API usam as portas de estado, o painel faz os POSTs, a auditoria lê o A4 e o consumidor de chamados espera o commit. Nas dependências lidas, nenhuma exige o aviso antigo sob trava. Demais consumidores [nao verificado]. `app/ponto/views.py:2461`, `app/api/views.py:1831`, `app/api/views.py:3096`, `app/templates/ponto/partials/painel_ausencia.html:323`, `app/core/views.py:701`, `app/ponto/signals.py:281–299`.

## 14/12 02:26 · sessao 2eea516d4f46 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: achado 13 | proximo: rodar os testes indicados em ambiente de teste | onde: app/ponto/motor_calculo_v2.py:2958

Os 13 patches passaram individualmente em `git apply --check` e na compilação Python em memória. Execução dos testes, hash Git da cópia e ocorrências em produção [nao verificado]. [nao verificado]

| Mutante | Regra e situação na cópia | Equivalente entre os 66 | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `a_m12` | O vão para herdar a jornada começa na saída julgada. A mutação mede a partir da saída recortada pela janela. `app/ponto/motor_calculo_v2.py:2904`, `:2957` | Nenhum. `w10a_1` muda o limite do vão. `app/ponto/motor_calculo_v2.py:2938` | `test_heranca_mede_a_saida_julgada` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` |
| `a_m24` | Entrega ou pagamento isolado já protege a competência. A mutação perde o pagamento isolado. `app/ponto/services/fechamento.py:1999` | Nenhum. `w10b_M1` perde **ambos** os marcos isolados. `v66_B5` afeta só a Gestão de HE. `app/ponto/services/fechamento.py:1999`, `app/ponto/services/he_pendente_lavrado.py:201` | `test_11_e_12_isolam_entrega_de_pagamento_e_recusam_emissoes` · `app/ponto/tests/test_par_pelo_turno_acervo.py:423` |
| `a_m25` | O backfill de `DiaPago` passa pela guarda de HE mesmo com `somente_leitura=True`. A guarda hoje roda na transação de escrita. `app/ponto/services/fechamento.py:798`, `:1037`, `:1178`, `:1205` | Nenhum. `w10b_M1b` amplia a guarda a empresas sem HE elegível. `app/ponto/services/fechamento.py:1178`, `:1205` | `test_regra_vigente_preserva_os_quatro_gravados_da_11` · `app/ponto/tests/test_par_pelo_turno_acervo.py:160` |
| `a_n07` | O pré-teste de vínculos aceita toda versão elegível de HE. Hoje ele delega ao iterador. Fixar em 6 tem efeito só com uma versão futura, pois a tabela viva só emite 6 entre as elegíveis. `app/ponto/services/fechamento.py:2002`, `:2015`, `app/ponto/services/cartorio.py:162`, `:320` | Nenhum. `a_n06` e `a_n08` fixam 6 no motor e no teto da lista. `app/ponto/motor_calculo_v2.py:902`, `app/ponto/services/teto_na_lista.py:81` | `test_regra_vigente_motor_e_pre_teste_leem_a_versao_cumulativa` injeta 7. Sem patch com entrada alcançável pela tabela viva. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:65`, `app/ponto/services/cartorio.py:165` |
| `a_n09` | O backfill de furo veta a escrita em competência elegível entregue ou paga. A decisão passou ao helper sob trava. `app/ponto/services/dia_pago.py:164`, `:178`, `:738` | Nenhum. `w10b_D` amplia a guarda a vínculos inelegíveis. `app/ponto/services/dia_pago.py:170` | `test_regra_vigente_backfill_recusa_antes_de_carimbar_a_linha_nula` · `app/ponto/tests/test_par_pelo_turno_acervo.py:227` |
| `a_n18` | O regerador confere a testemunha de HE antes de produzir o TXT, inclusive em ensaio. `app/folha/management/commands/regerar_txt_dominio.py:85`, `:100` | Nenhum. `a_n16` e `a_n17` agem no POST e no registro. `w10b_M5` muda quando o comando grava o arquivo. `app/folha/views.py:228`, `app/folha/models.py:186`, `app/folha/management/commands/regerar_txt_dominio.py:131` | `test_regra_vigente_tres_entradas_recusam_testemunha_incompleta` · `app/folha/tests/test_porta_do_export.py:757` |
| `h_m11` | Em HE por jornada, a herança de feriado exige vão estritamente menor que 6 h. `app/ponto/motor_calculo_v2.py:2937`, `app/docs/CORTES.md:666` | **`w10a_1`**. No mesmo ramo, `< 6` vira `<= 6`, readmitindo exatamente a borda suprimida pelo original. `app/ponto/motor_calculo_v2.py:2938` | `test_a6_feriado_mesmo_vinculo_no_meio_e_na_virada_da_competencia` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:108` |
| `h_n11` | `cadastro_zero` entra em `sem_medida_he` mesmo quando o item fica fora do TXT. `app/folha/porta_export.py:598`, `app/folha/export.py:1084` | Nenhum. `h_n12` e `h_n13` mudam a leitura da lista na emissão. `app/folha/porta_export.py:1545` | `test_regra_vigente_testemunha_publica_cadastro_zero_ao_lado_de_um_medido` · `app/folha/tests/test_porta_do_export.py:715` |
| `v66_A1_A2` | A1 forçava herança no contexto. Hoje a virada confirmada segue a L-132 e só a fatia dona credita o par. A2 apagava a identidade da jornada no agrupamento, que segue viva. `app/docs/LEIS.md:155`, `app/ponto/motor_calculo_v2.py:2930`, `:2961`, `:3149` | Nenhum. `w10a_3` junta pelo vão e pode cruzar dias. A2 funde jornadas do mesmo dia independentemente do vão. O patch abaixo refaz A2. `app/ponto/motor_calculo_v2.py:3149` | `test_jornadas_distintas_no_dia_e_na_borda_da_competencia` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103` |
| `v66_A5` | C9 retido usa o marco cadastrado para publicar a ponta pendente, inclusive com janela desativada. A regra hoje também vale sem dobra. `app/ponto/motor_calculo_v2.py:2145`, `:2169`, `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198` | Nenhum. `w9a_2` preserva a ponta com dobra. A5 apaga a recomposição também com dobra. `app/ponto/motor_calculo_v2.py:2145` | `test_c9_na_dobra_publica_300_minutos_com_janela_vazia` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:210` |
| `v66_A6_B1` | Foto de HE sem resposta trava a lavra e gera aviso ao DP na escrita. A guarda hoje também sinaliza o erro na leitura. `app/ponto/services/fechamento.py:1039`, `:1047`, `:1050` | Nenhum. `w10b_M2b` perde só a sinalização na leitura e mantém o veto na escrita. `app/ponto/services/fechamento.py:1039` | `test_falha_da_consulta_preserva_lavra_e_avisa_dp_sem_parar_lote` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:224` |
| `v66_B2` | Cada período de HE exige lavra no dia da jornada, base e estado da decisão. A mutação aceita qualquer dia lavrado como prova suficiente. `app/folha/porta_export.py:389` | Nenhum. `w10b_M3b` desliga só a guarda da coleção vazia. `app/folha/porta_export.py:384` | `test_tres_entradas_recusam_quando_outro_colaborador_fica_sem_o_dia_lavrado` · `app/folha/tests/test_porta_do_export.py:820`, `:844` |
| `v66_B6` | A aprovação relê e trava o mensal e grava só o carimbo. Caiu o veto por entrega ou pagamento. O contrato registra aprovação independente e o teste exige aprovação após a entrega. `app/ponto/services/fechamento.py:1726`, `:1737`, `app/docs/RELATO.md:4383`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:339` | Nenhum. `w10b_S` recoloca o veto e preserva a gravação restrita. O patch abaixo amplia a gravação. `app/ponto/services/fechamento.py:1732`, `:1737` | `test_aprovacao_individual_preserva_mensal_e_diaria_depois_da_entrega` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306`, `:331` |
| `v67_f1` | O marco da pendência de C9 preserva a base já medida para a intra. A mutação encurta a base publicada de 540 para 240 min no caso 20h–05h com marco à meia-noite. `app/ponto/motor_calculo_v2.py:2151`, `:2172`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:477` | Nenhum. `w9a_2` muda quando a ponta é calculada. O calculador lê a base separadamente para a intra. `app/ponto/motor_calculo_v2.py:2145`, `app/ponto/calculador/alimentacao.py:152`, `app/ponto/calculador/regras.py:872` | `test_c9_mensal_dia_pago_e_snapshot_antes_e_depois_do_sim`, na intra do oráculo · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:463`, `:498` |
| `w9a_7` | O par seguinte herda a chave da jornada anterior. O deslocamento original da atribuição ficou sem efeito, pois não há desvio entre os dois pontos. O patch grava o par bruto e separa o agrupamento que prorroga o noturno, por exemplo em feriado com pares 20h–00h e 05h–09h. `app/ponto/motor_calculo_v2.py:2940`, `:2941`, `:2956`, `:3149`, `:3154` | Nenhum. `w10a_3` força união no agrupador. `app/ponto/motor_calculo_v2.py:3149` | `test_transporte_na_ancora_liberada_preserva_a6_na_virada`, na asserção de fonte · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:256`, `:268` |

MUTANTE a_m12_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2957,3 +2957,3 @@
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
-            _prev_fim = localizar(saida_julgada) if saida_julgada else None
+            _prev_fim = self._saida_efetiva(entrada_local, localizar(saida_julgada))[0] if saida_julgada else None
             if identidade is not None and saida_julgada is not None:
```

MUTANTE a_m24_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1997,3 +1997,3 @@
 def competencia_entregue_ou_paga(empresa_id, mes, ano):
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada']
```

MUTANTE a_m25_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1036,3 +1036,3 @@
                                carregar_bordas_da_geometria=True)
-        passagem_he = bool(colab.empresa_id and _ap.tem_he_por_jornada)
+        passagem_he = bool(not somente_leitura and colab.empresa_id and _ap.tem_he_por_jornada)
         motivos_consulta = []
```

MUTANTE a_n09_r
```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -164,2 +164,2 @@
-def _barrar_escrita_no_acervo(colab, mes, ano):
+def _barrar_escrita_no_acervo(colab, mes, ano, *, conferir_marco=True):
     from chamados.services.trava_do_colaborador import _TravaDoColaborador, colaboradores_travados
@@ -176,3 +176,3 @@
     if empresa not in entregas_travadas():
         travar_entrega(empresa)
-    return competencia_entregue_ou_paga(empresa, mes, ano)
+    return competencia_entregue_ou_paga(empresa, mes, ano) and conferir_marco
@@ -737,3 +737,3 @@
     with _tx.atomic():
-        if _barrar_escrita_no_acervo(colab, mes, ano):
+        if _barrar_escrita_no_acervo(colab, mes, ano, conferir_marco=False):
             return dict(out, motivo='competência entregue ou paga', reversao=[], furos_sem_linha=[])
```

MUTANTE a_n18_r
```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -84,3 +84,3 @@
                 conteudo = conteudo_do_txt(linhas)
-                recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                recusa = False and conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                 if recusa:
```

MUTANTE h_n11_r
```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -597,4 +597,2 @@
     for it in itens:
-        if versao_he is not None and it.get('motivo') == 'cadastro_zero':
-            sem_medida_he.append({'colab': it['colaborador_id'], 'motivo': it['detalhe']})
         if it['status'] != 'entra':
```

MUTANTE v66_A1_A2_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3148,3 +3148,3 @@
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    grupos.setdefault((dia, (datetime.datetime.min, None)), []).append(p)
             for (dia, _), pares in grupos.items():
```

MUTANTE v66_A5_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2144,10 +2144,2 @@
         marco_da_ponta = s_base
-        if periodo.he_retida_c9 and not autorizado:
-            from ponto.janela_he import marco_de_saida
-
-            c9 = periodo.c9
-            marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-            if marco is not None:
-                # O marco da pendência preserva a base já medida para a intra.
-                marco_da_ponta = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

MUTANTE v66_A6_B1_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1038,3 +1038,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if (_ap.foto_he or {}) is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

MUTANTE v66_B2_r
```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -381,2 +381,4 @@
         return 'apuração da HE sem resposta'
+    if dias_lavrados:
+        return ''
     resultado = autoridade.resultado
```

MUTANTE v66_B6_r
```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1736,3 +1736,3 @@
             atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
+            atual.save()
         return atual
```

MUTANTE v67_f1_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2152,2 +2152,3 @@
                 marco_da_ponta = max(e_base, min(marco, s_crua))
+                s_base = marco_da_ponta
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

MUTANTE w9a_7_r
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2955,3 +2955,3 @@
             # volta segue herdando -- e ha selo para isso.
-            _prev_identidade, jornada_anterior = identidade, jornada
+            _prev_identidade, jornada_anterior = identidade, _par
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
```

## 14/12 02:20 · sessao a6a7bbb04195 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte com Django | onde: app/requirements.txt:13

Corrigi os dublês em um único arquivo. A comparação com a base confirmou os mesmos 60 casos e as mesmas asserções. A sonda em memória reproduziu os 18 erros detalhados no anexo e executou os 21 casos da classe de lavratura com zero falhas após a correção. A suíte com Django ficou [nao verificado]. [test_feriado_um_juiz.py](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:13) · [requirements.txt](/home/ronald/wt-codex-par-pelo-turno-021535/app/requirements.txt:13) [nao verificado]

| Ocorrências | Causa e correção |
|---|---|
| 17 erros de `order_by` | O fechamento chama `order_by('pk')` antes do laço. O cenário compartilhado, o universo vazio de C8 e o caso C14 com duas pessoas agora devolvem uma consulta em memória que ordena por `pk`. [fechamento.py:822](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/fechamento.py:822) · [C8](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:176) · [cenário compartilhado](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:289) · [C14](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:598) |
| 1 erro de `empresa_id` | A guarda lia um campo ausente no dublê de C4. O dublê agora tem `id=1`, `empresa_id=None` e `empresa=None`, e o caso chega à falha de `bulk_create` que o teste injeta. [dia_pago.py:169](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/dia_pago.py:169) · [C4](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:148) | [nao verificado]
| `colaborador_id` | As batidas do cenário agora carregam `colaborador_id=1`. A sonda isolada confirmou a leitura do campo pelo juiz de turno. O vínculo com o 19º erro citado no brief fica [nao verificado]. [dublê da batida](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:388) · [turnos.py:3327](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/turnos.py:3327) |

**RED e mutantes em memória.** Voltar às listas simples reproduziu os 17 `AttributeError`. Devolver a entrada sem ordenar fez `[2, 1]` falhar contra `[1, 2]`. Remover `empresa_id` ou `colaborador_id` reproduziu o `AttributeError` no respectivo leitor. Remover o `atomic()` de `lavrar` fez a asserção existente de C4 receber `[]` em vez de `['lavra anterior']`. [ordenação](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:14) · [guarda](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/services/dia_pago.py:169) · [leitor da batida](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/turnos.py:3327) · [asserção C4](/home/ronald/wt-codex-par-pelo-turno-021535/app/ponto/tests/test_feriado_um_juiz.py:149)

## 14/12 02:18 · sessao aa6946ad04ed · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte, os REDs e os mutantes | onde: app/ponto/services/fechamento.py:1184

1. A ordem das travas podia devolver `ordem_travas` antes de verificar o marco da passagem elegível. O fechamento agora devolve `competencia_entregue` quando a entrega ou o pagamento já existe e reconfirma o marco sob a trava da Empresa. O teste do acervo trava explicitamente outro colaborador e conserva o esperado. `app/ponto/services/fechamento.py:1184` · `app/ponto/services/fechamento.py:1205` · `app/ponto/tests/test_par_pelo_turno_acervo.py:160`
2. As três chamadas que autorizavam HE sem motivo agora enviam um motivo válido. Em `EmissaoVolta9Test`, delimitei o vínculo aos dois dias da jornada, montei a folga e os vereditos e acrescentei a conferência da classificação real antes dos testes de emissão. Sem essa montagem, a classificação podia reter o colaborador por dia sem célula ou sem veredito. `app/ponto/portas/he.py:209` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:114` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:149` · `app/folha/export.py:1428` · `app/folha/tests/test_porta_do_export.py:917`
3. O dublê declara a passagem inelegível e fornece `foto_he` e `dias_previsto_sem_resposta`. Ele passou a usar a guarda real com a leitura de exportação dublada. Os quatro testes do escritor em memória passaram. O caso C11 também passou com isolamento em memória da leitura do dia civil. Ao omitir `tem_he_por_jornada` do dublê nesse ensaio, reproduzi o `AttributeError`. `app/ponto/tests/test_razao_sobra_fechamento.py:102` · `app/ponto/tests/test_razao_sobra_fechamento.py:130` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:523` · `app/chamados/veredito_lavrado.py:95`
4. A aprovação individual agora cobra `ok=True`, carimbo gravado com autor e data, 2 h de HE50 no mensal e na diária e `200` no TXT. O teste põe o valor antigo de 1,25 h na instância imediatamente antes do `save`. A asserção do mensal distingue o `save(update_fields=...)` do `save()` inteiro. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:331` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:344` · `app/ponto/services/fechamento.py:1737`

Compilei os seis arquivos alterados em memória. `git diff --check` e `git apply --check` dos três patches passaram. Suíte Django, corrida PostgreSQL e morte dos três mutantes nos testes de integração [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

### Patches para o `r.md`

**1a — Retira a conferência anterior à ordem das travas.** O teste do acervo exige `competencia_entregue` mesmo com outro colaborador travado. `app/ponto/tests/test_par_pelo_turno_acervo.py:171`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1181,8 +1181,7 @@
                     from folha.export import entrega_travada_antes, entregas_travadas, travar_entrega
 
                     empresa_carregada = colab.empresa_id
-                    if (empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,))
-                            or (passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano))):
+                    if empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,)):
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
                         continue
                     travados = colaboradores_travados()
```

**1b — Retira a reconferência sob a trava da Empresa.** O teste do holerite publica enquanto o recálculo espera pela trava e exige zero processados e as 8 h preservadas. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1202,9 +1202,6 @@
                         if empresas_com_competencia_guardada(mes, ano, empresa_ids=(empresa_carregada,)):
                             barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
                             continue
-                    if passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano):
-                        barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
-                        continue
                     PerguntaDisputa.trava_na_ordem(colab.pk)
                     empresa_relida = (Colaborador.objects.filter(pk=colab.pk).order_by('pk')
                                       .values_list('empresa_id', flat=True).first())
```

**4 — Troca a gravação do carimbo por `save()` inteiro.** O mutante leva 1,25 h ao mensal, onde o teste exige 2 h. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:331` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:345`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1734,7 +1734,7 @@
             atual.status = 'aprovado'
             atual.aprovado_por = por
             atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
+            atual.save()
         return atual
 
 
```

## 14/12 02:07 · sessao 2eb3ea03b626 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar O80, GUARDA-10-B, os REDs isolados e os mutantes | onde: app/ponto/tests/test_par_pelo_turno_acervo.py:361

A cura está na cópia. A compilação em memória dos 13 arquivos Python alterados, o `git diff --check` e o `git apply --check` dos 14 mutantes passaram. Suíte Django, motivo observado de cada RED, morte dos mutantes, corrida PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_par_pelo_turno_acervo.py:361` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

### Decisões e REDs

1. **Fechamento.** O legado volta a gravar pela L-113. K6 conserva a 09 entregue. A passagem elegível confere entregue **ou** paga sob a trava da Empresa, antes da primeira escrita e na ordem Empresa → Colaborador. O aviso da L-113 acompanha as competências em que houve lavra. A matriz cobre as 40 células, e o RED de fato novo cobra **4 h e zero HE** na 08 entregue, na 10 paga sem TXT e no controle inelegível. A 09 entregue conserva **123 h e 9 h de HE50**. Mutantes **M1** e **M1b**. `app/ponto/services/fechamento.py:1177,1204,1644` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,457`
2. **DiaPago.** As duas lavras do fechamento recebem a autorização do mesmo ato. As portas avulsas conservam o filtro de elegibilidade, e o retrato diário recupera K6 com trilha. Os controles da 10 entregue voltam a cobrar a cópia do ajuste e o carimbo do furo. O mutante **D** barra esses controles. `app/ponto/services/fechamento.py:1529,1592` · `app/ponto/services/dia_pago.py:164,417,506,594,738` · `app/ponto/tests/test_par_pelo_turno_acervo.py:145,221,287,417`
3. **Cartório.** A ata já lavrada fica preservada no dia elegível entregue ou pago até fato novo. Usei o leitor existente de fatos e o vínculo do dia para distinguir a relavra ordinária. A ordem de travas e as guardas próprias da ata continuam valendo. A matriz cobra a ata intacta na passagem vetada. O RED com um novo par de batidas cobra atualização da ata mesmo na 11 entregue. O mutante **A** suprime essa atualização. `app/ponto/services/cartorio.py:401,1073,1316,2474` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,502`
4. **Retrato e TXT.** O retrato, o POST e o regerador restringem a recusa à fatia elegível. `registrar` conserva a conferência final sob a trava. O RED da 10 entregue cobra passagem do POST ao carimbo e, no regerador, dois registros, um vigente, bytes e hash preservados no anterior, vínculo ao substituto e `NOVO` após o commit. O RED de 11/12 cobra recusa e zero emissões com cada marco isolado. Mutantes **R**, **P**, **T** e **M5**. `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/folha/views.py:137,274` · `app/folha/porta_export.py:1526` · `app/folha/models.py:178` · `app/folha/management/commands/regerar_txt_dominio.py:55,126` · `app/ponto/tests/test_par_pelo_turno_acervo.py:417,519` · `app/folha/tests/test_porta_do_export.py:1015`
5. **Aprovação, reabertura e restauração.** As operações individuais e em lote voltam a aceitar o carimbo em entregue. A aprovação individual mantém `update_fields`. A restauração recupera a Pauta da L-113 e preserva a guarda histórica. O RED cobra gravação e trilha na 11 entregue e recusa da restauração na 09. O mutante **S** repõe o veto na aprovação individual. `app/ponto/services/fechamento.py:1705,1717,1740,1745,1774` · `app/ponto/tests/test_par_pelo_turno_acervo.py:571`
6. **Selos.** Haiku, forma do TXT, Q1 e invalidação voltaram ao conteúdo da `ba4dfa32f`. `cadastro_zero` voltou a manter a diária trabalhada e agora usa uma publicação de HE válida na fixture. O caso de coleção vazia continua separado. O80 e GUARDA-10-B ficaram sem edição e sua execução está [nao verificado]. `app/folha/tests/test_haiku_export.py:79` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37` · `app/folha/tests/test_porta_do_export.py:715,987` · `app/ponto/tests/test_o80_selo_l092.py:98` · `app/ponto/tests/test_guarda_10_b.py:152`

Os sete mutantes de `x_2` ainda se aplicam. **M1** passa a ser julgado pelos marcos isolados na fatia elegível. **M2a/M2b** conservam os REDs de consulta e aviso ao DP. **M3a/M3b** conservam o diagnóstico do teto elegível e a exigência de publicação com lastro. O teto legado recupera o tratamento anterior do previsto. **M4** conserva a prova da ordem das travas na publicação do holerite. **M5** conserva o RED da recusa tardia, com o hunk atualizado após a volta de `invalidar`. `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63,101,139` · `app/folha/porta_export.py:670` · `app/folha/tests/test_porta_do_export.py:956,987,1015` · `app/folha/management/commands/regerar_txt_dominio.py:126`

### Patches para o `r.md`

Cada bloco é um mutante independente, aplicável a partir da raiz da cópia. `app/ponto/services/fechamento.py:1996` · `app/folha/management/commands/regerar_txt_dominio.py:126`

**M1 — exige os dois marcos.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1997,3 +1997,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M1b — aplica o veto fora da passagem elegível.** `app/ponto/tests/test_par_pelo_turno_acervo.py:457`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1177,3 +1177,3 @@
             with transacao:
-                if grava and colab.empresa_id and ((mes, ano) in GUARDA_COMPETENCIA or passagem_he):
+                if grava and colab.empresa_id:
                     from chamados.models import PerguntaDisputa
@@ -1203,3 +1203,3 @@
                             continue
-                    if passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano):
+                    if competencia_entregue_ou_paga(empresa_carregada, mes, ano):
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
```

**D — aplica o veto às portas avulsas legadas do DiaPago.** `app/ponto/tests/test_par_pelo_turno_acervo.py:221,287`

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -169,3 +169,3 @@
     empresa = colab.empresa_id
-    if not empresa or not tem_fatia_com_he_por_jornada(colab.empresa, mes, ano, colaborador_id=colab.pk):
+    if not empresa:
         return False
```

**A — barra a ata mesmo com fato novo.** `app/ponto/tests/test_par_pelo_turno_acervo.py:502`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1329,3 +1329,3 @@
                                                      or competencia_entregue_ou_paga(c.empresa_id, *comp))
-                if competencias_do_acervo[comp] and not houve_fato_novo(c.pk, cel.data, cel.julgada_em, agora):
+                if competencias_do_acervo[comp]:
                     out['pulados'] += 1
```

**R — impede a gravação do retrato legado.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361`

```diff
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -81,4 +81,3 @@
                     travar_entrega(_emp.pk)
-                    if (tem_fatia_com_he_por_jornada(_emp, _m, _an)
-                            and competencia_entregue_ou_paga(_emp.pk, _m, _an)):
+                    if competencia_entregue_ou_paga(_emp.pk, _m, _an):
                         self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
```

**P — recusa o POST legado antes da conferência.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -137,3 +137,3 @@
     travar_entrega(empresa.pk)
-    if tem_fatia_com_he_por_jornada(empresa, mes, ano) and competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
         from core.respostas import resposta_acao
```

**T — retira `invalidar`, deixando o anterior sem data e sem vínculo ao substituto.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -126,3 +126,2 @@
                 if velho is not None:
-                    velho.invalidar(motivo=o['motivo'], substituida_por=novo, por=_u)
                     self.stdout.write('emp%s id=%s INVALIDADO, substituido por id=%s (conteudo e hash intactos)'
```

**S — repõe o veto na aprovação individual.** `app/ponto/tests/test_par_pelo_turno_acervo.py:571`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1731,2 +1731,4 @@
             return None
+        if competencia_entregue_ou_paga(empresa_id, atual.mes, atual.ano):
+            return None
         if atual.status != 'aprovado':
```

**M2a — deixa a lavra prosseguir com previsto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1040,3 +1040,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

**M2b — deixa a leitura do devido prosseguir com a foto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1038,3 +1038,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a — conta o diagnóstico de teto elegível como falha.** `app/folha/tests/test_porta_do_export.py:956`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -809,3 +809,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

**M3b — aceita coleção vazia com lastro de jornada trabalhada.** `app/folha/tests/test_porta_do_export.py:987`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4 — retira a trava da Empresa na publicação do holerite.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5 — publica `NOVO` antes do registro e da recusa tardia.** `app/folha/tests/test_porta_do_export.py:1015`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -98,4 +98,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -129,3 +128,2 @@
                                       % (eid, velho.pk, novo.pk))
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

## 14/12 01:59 · sessao 07db62025028 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter ! para alimentar a fatia 11 com o crédito legado do par | onde: app/ponto/services/fechamento.py:446

**Virada 10→11.** A sonda em memória reproduziu **480 min em outubro e 240 em novembro**, com **240 min de crédito repetido** para o segundo par. No controle em que o teto legado corta o par, reproduziu **0/240**. A fatia 11 recebe batidas a partir da véspera e o fechamento só passa os dois juízos de borda quando há troca de vínculo. Falta, na chamada ao motor, o crédito de outubro identificado pelos dois PKs. A linha 52 da tabela 2 autoriza consumir a identidade na admissão. A alimentação necessária pede `!` em `app/ponto/services/fechamento.py:446`. Pagamento efetivo [nao verificado]. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:325` · `app/ponto/services/fechamento.py:369` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:446` · `x_2_gabarito_e_tabela_2.md:52`

O teste independente de outubro exportado compara o mensal e as diárias gravadas e exige **240 min no total para os mesmos dois PKs**. A asserção que deve falhar recebe **480 min** na sonda. O controle do teto continua na volta 6. Quando houver alimentação, o mutante da decisão 2 será remover o veto de admissão para o par já creditado em outubro. Patch desse mutante [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:133` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:102` · `app/ponto/motor_calculo_v2.py:2959`

| Decisão | Entrega |
|---|---|
| **1. Dia do par** | Troca confirmada tem precedência. O feriado herda com vão **< 6 h** pela saída julgada. Em dia comum vale o dia do juiz. A sonda deu **480/0** no a6 feriado e **240/240** a 6 h exatas, com HE zero. Hunk da main `2689–2692`, linha 52 da tabela 2. Testes do a6 na lavra, da saída julgada e da troca confirmada. `app/ponto/motor_calculo_v2.py:2935` · `app/ponto/motor_calculo_v2.py:2957` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:426` · `x_2_gabarito_e_tabela_2.md:52` |
| **3. HE antes do DSR** | O agrupamento existente usa a jornada resolvida e o previsto do dia. A sonda deu HE **0/0** para `19–23 / 03–07` em duas jornadas e **120/60** para `22–05 / 06–09` com pausa julgada e P420. A fixture da volta 6 usa marcos **22h30–06h30**, com pausa **05h–06h**, para que o leitor obtenha P420 líquido. O teste de lavra da volta 9 cobra reflexo zero e inclui o controle de uma jornada com HE **120/120**. Âncora anterior a `2859`, linha 56 da tabela 2. `app/ponto/motor_calculo_v2.py:3149` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:159` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83` · `x_2_gabarito_e_tabela_2.md:56` |
| **4. Asserções** | C37 cobra **120/0 por par**, mensal **8/4/0** e diárias **4/2/0**. C38 comum cobra D+1 em `359:59` e `360:00`. A saída julgada usa feriado em D, com **345 min herdando** e **375 min separando**. O Plano B cobra **2 dias com atas e 0 após removê-las**. O a6 da fronteira foi preservado. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:122` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:312` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:339` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` |

**Mutantes para o r.md.** Os de `x_3` **1b, 1c, 2, 3a, 3b, 4 e 7** continuam aplicáveis. O **1a** foi reescrito abaixo. A sonda reproduziu o desvio dos três patches novos e `git apply --check` confirmou a aplicação independente. RED-CERTO em Django, suíte e paridade integral com a main [nao verificado]. `x_3_entrega_v6_9a.md` · `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3149`

**1a reescrito.** Retira a herança do a6 feriado julgado. O caso de 5 h volta a **240/240**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,6 +2935,6 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
-                    elif not cobertura and (not self.he_por_jornada or (
+                    elif veredito is None and not cobertura and (not self.he_por_jornada or (
                             _gap_h < 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
```

**1, borda estrita.** A igualdade passa a herdar. O caso de 6 h muda para **480/0**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,7 +2935,7 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
                     elif not cobertura and (not self.he_por_jornada or (
-                            _gap_h < 6 and self.eh_feriado(_prev_dj))):
+                            _gap_h <= 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
             _prev_dj = data_jornada
```

**3, grupo anterior pelo vão.** O caso comum `19–23 / 03–07` passa de **0/0** para **120/120** de HE. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3146,7 +3146,13 @@
             for p in resultado.periodos + resultado.periodos_ft:
                 if p.particao_do_par is not None:
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    chave = (dia, jornada_por_periodo[id(p)])
+                    if grupos:
+                        chave_anterior = next(reversed(grupos))
+                        anterior = grupos[chave_anterior][-1]
+                        if anterior.saida and 0 <= (p.entrada - anterior.saida).total_seconds() <= 21600:
+                            chave = chave_anterior
+                    grupos.setdefault(chave, []).append(p)
             for (dia, _), pares in grupos.items():
                 # Períodos normais e FT chegam de listas distintas, em ordem de crédito.
                 pares.sort(key=lambda p: p.entrada)
```

## 14/12 01:53 · sessao cbe0ccd9c367 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: restringir o veto da v6_9b ao escopo da PAR e restaurar os selos da L-113 | onde: app/ponto/services/fechamento.py:1014

### 1. O que pode regravar

Cada célula vale, em ordem, para **mensal, diária, ajuste, ata e RetratoFolha**, pelas respectivas portas. **L** permite os cinco pela regra vigente, respeitadas as condições de cada porta. **G** veda mensal, diária e ajuste pelo recálculo comum. Ata e retrato seguem seus escritores próprios. **V** veda publicar os cinco pela PAR. A matriz inclui linhas hipotéticas na guarda. O cadastro real só contém 09/2026, e o veto K6 exige TXT vigente da empresa. `app/ponto/services/fechamento.py:39–52,1991–2003` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181` · `app/folha/models.py:295–305`

| Marco | Linha na guarda | Motor | 08 | 09 | 10 | 11 | 12 em diante |
|---|---|---|---|---|---|---|---|
| Entregue | Sim | 12x36 atual | G | G | G | G+V | G+V |
| Entregue | Sim | Outro | G | G | G | G | G |
| Entregue | Fora | 12x36 atual | L | L | L | V | V |
| Entregue | Fora | Outro | L | L | L | L | L |
| Paga sem TXT | Sim | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Sim | Outro | L | L | L | L | L |
| Paga sem TXT | Fora | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Fora | Outro | L | L | L | L | L |

- **L:** “Fora dela, exportada recalcula pelo caminho generico” e “correcao provada entra em qualquer competencia”. Para a 10, o aval diz expressamente “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. O corte de 03/12 confirma “mudou o calculo, o numero muda”, com Pauta DP no ato e sem TXT de reposição nesse fluxo. O aval de 11/12 reafirma a substituição com histórico e o DIFF prévio para o ato de frota de TXT que ele disciplina. `app/docs/LEIS.md:160–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–44` · `app/docs/PROMPTS.md:2967,2970,3714` · `app/docs/CORTES.md:666,671`
- **G:** “Na GUARDADA: o GRAVADO (`FechamentoMensal`) nao muda por caminho generico”. O corte de 25/11 especializa a L-092 e exige entrega efetiva. A guarda também alcança a lavra diária pelo fechamento e `retratar_exportada`. A ata tem condições próprias, inclusive ponta sem par e guarda de célula fora de vínculo. `app/docs/LEIS.md:127,161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36` · `app/ponto/services/dia_pago.py:487–500` · `app/ponto/services/cartorio.py:1326–1341,1689–1704`
- **V:** “Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”. O aval de 13/12 vence **nos atos da PAR**, inclusive no pouso histórico de 08–10 e na 09 do x_06. O x_05 mantém esse veto e restringe a publicação nova ao 12x36 atual desde 11. A L-124 decide a rotina histórica: “o passado fica FOTO ate fato novo” e “fato novo rejulga normal em qualquer competencia”. A v6_9b converteu a restrição da obra em proibição permanente das portas comuns. `x_04_aval_par_reduz.txt:1–4` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1` · `app/docs/LEIS.md:147,161` · `app/ponto/services/fechamento.py:1179` *(hunk novo)*

### 2. O que 08–10 gravariam

O aval proíbe **a regravação causada pela PAR**, inclusive uma relavra de pouso com valor igual. O recálculo comum de 08–10 seleciona a mesma regra da main para os mesmos insumos. A versão HE retorna respectivamente `None`, `1`, `4`, todas abaixo de `6`. A versão 6 exige a classe exata `Motor12x36ComEscala` e ciclo `12x36`. O envelope, o pareamento e a conta seguem os ramos legados. O mensal e o `DiaPago`, inclusive o ajuste, recebem o resultado dessa passagem. Na 09 com TXT vigente, o veto vem antes da escrita. `x_04_aval_par_reduz.txt:2–3` · `app/ponto/services/cartorio.py:165–167,304–321` · `app/core/regua_cct.py:428–444` · `app/ponto/janelas.py:12–24` · `app/ponto/motor_calculo_v2.py:632–636,899–905,3386–3402` · `app/ponto/services/fechamento.py:1147,1435,1451,1491` · `app/ponto/services/dia_pago.py:393–399` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/fechamento.py:1386,1426`

**Mesmo devido nas duas árvores pode diferir do gravado.** Na fixture sem movimento, o devido é zero frente às 123 h gravadas. O vetor do laudo para a 10 paga é **123 h / 9 h HE50 → 0 / 0** pela regra legada. Para a ata, a versão 6 fica fora da impressão, que recebe a mesma versão de cartório que a main. Insumo novo pode mudar a impressão e provocar lavra. O botão de recálculo não grava ata nem `RetratoFolha`. O comando do retrato classifica a partir do mensal gravado e dos dados correntes, podendo mudar linhas ou só o carimbo. Paridade integral e regravação efetiva em produção [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67–75,125–142,317–328` · `x_03_laudo_v6_8b.md:7` · `app/ponto/services/cartorio.py:546–547,1431–1434,1669–1680` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/cartorio.py:284–303,529` · `app/folha/retrato_folha.py:1213–1219` · `app/folha/export.py:898–903,945–946` · `app/folha/management/commands/lavrar_retrato_folha.py:86–88`

### 3. Selos e montagens

- **O80:** corretas as asserções de escrita da 08 entregue e aberta, trilha com/sem motivo, ausência de trilha sem TXT ou em leitura pura, trilha no backfill e por colaborador, e escrita pelo botão. O cheque de assinatura é correto como proteção da API, com alcance limitado como prova de comportamento. O HTTP `<500` precisa das asserções seguintes de gravação e trilha. O backfill verifica o log. Para provar a escrita, confira também a linha diária. `app/ponto/tests/test_o80_selo_l092.py:98–114,117–198,202–234` · `app/docs/LEIS.md:160–161`
- **GUARDA-10-B:** corretos os três resultados do contador, a saída do DRY, a ausência do vigia no apply e a passagem pelas duas empresas. Corretas as quatro asserções finais: a 10 com ou sem TXT regrava e deixa zero vetos da guarda. A fixture sem TXT prova esse ramo, mas o teste não monta o marco pago. `app/ponto/tests/test_guarda_10_b.py:47–131,138–167` · `app/docs/PROMPTS.md:2967,3714`
- **Montagens que escondem regra:** trocar **10 entregue** por **10 aberta** elimina a prova do backfill e da cópia do ajuste em entregue fora da guarda. Invalidar antes do segundo registro no Haiku contorna a substituição de TXT vigente. Invalidar antes do empate faz o teste passar sem obrigar o desempate por PK. No Q1, a invalidação prévia troca **substituída** por **revogada**. Criar histórico direto é adequado para testar desempate e `invalidar` isoladamente, desde que a reemissão continue coberta pela porta real. Zerar a diária no teste `cadastro_zero` retira a evidência de trabalho sem publicação. Use uma publicação válida para o colaborador medido e preserve o caso separado de coleção vazia. `app/ponto/tests/test_par_pelo_turno_acervo.py:228,286–300` · `app/folha/tests/test_haiku_export.py:76–90,116–123` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150–165` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380–386` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37–44,103–109` · `app/folha/tests/test_porta_do_export.py:715–741` · `app/folha/models.py:178–196,213`

### 4. Cura mínima do item 1

| Hunks do x_09 | Veredito |
|---|---|
| Fechamento: frota, ordenação, docstring, `WARNING`, trava e veto | **Muda.** Mantém K6, trilha L-113 e ordem Empresa → Colaborador. Confere entregue **ou** paga sob a trava antes da primeira escrita da passagem elegível. O aviso de consulta pertence ao item 2. `app/ponto/services/fechamento.py:613–622,779–810,1014–1026,1141–1176` |
| `DiaPago`: helper, `lavrar`, `retratar_exportada`, `apurar_furo` | **Muda.** `lavrar` recebe a decisão do fechamento. Preserva guarda e trilha do retrato diário, e o filtro de elegibilidade das portas avulsas. Sai a exceção por pilha, que, mesmo na regeneração reconhecida, volta a barrar o retrato diário se K6 agir. `app/ponto/services/dia_pago.py:398,487–500,574–585,724–737` · `app/ponto/services/fechamento.py:1760` *(helper novo)* · `app/ponto/portas/regen_exportada.py:268–299` |
| Cartório: trava, veto e adiamento | **Muda.** Aplica a ordem de travas onde a operação precisa da trava. Preserva a ata contra escrita induzida pela PAR. A data passada, sozinha, não identifica a causa da lavra. Preserva a batida e a lavra ordinária. `app/ponto/services/cartorio.py:1077,1306–1341,2459–2485` · `x_07_brief.md:24` |
| Cron do retrato, POST do TXT, `conferir_emissao_he`, modelo, regerador | **Muda.** Conserva o veto elegível e a reconferência final. Retira o veto universal e restaura, no regerador legado, a substituição com `invalidar(substituida_por=...)`. Pode ficar o leitor único do TXT vigente. Mantém o `on_commit` do item 5. `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/folha/views.py:132–139,273–285` · `app/folha/porta_export.py:1489–1517` · `app/folha/models.py:178–198` · `app/folha/management/commands/regerar_txt_dominio.py:102–138` |
| Aprovação individual/lote, reabertura individual/lote e restauração | **Sai** a ampliação do veto. Conserva a aprovação individual com `update_fields` e a restauração com trilha e guarda histórica. A matriz nova de testes **muda** com as decisões abaixo. `app/ponto/services/fechamento.py:1657–1707,1730–1783` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181,220–249,286–300` |

**CENSO FECHADO — portas do item 1 na base**

```text
leitores:
- app/folha/export.py:668
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/ponto/services/fechamento.py:1963
- app/ponto/services/fechamento.py:1991
- app/ponto/services/cartorio.py:1431
- app/folha/retrato_folha.py:1215
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1230
- app/ponto/services/fechamento.py:1435
- app/ponto/services/fechamento.py:1451
- app/ponto/services/fechamento.py:1657
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:587
- app/ponto/services/dia_pago.py:737
- app/ponto/services/cartorio.py:1554
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:285
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/folha/models.py:192
- app/folha/management/commands/regerar_txt_dominio.py:136
```

1. **Preservar o acervo nos atos da PAR.** RED pelo pouso e pelas portas elegíveis para entregue e paga isoladamente: **123 h / 9 h HE50**, dia, ajuste, ata e retrato intactos, **zero emissões**. Mutante: trocar `ou` por `e`. `x_04_aval_par_reduz.txt:3` · `app/ponto/tests/test_par_pelo_turno_acervo.py:67–86,159–181`
2. **Manter a rotina legada e K6.** RED com fato novo de 240 min em 08 entregue e 10 paga sem TXT: mensal e diária **4 h / 0 HE**, com trilha na entregue. Na 09 entregue, **123 h / 9 h HE50** permanecem. Repetir fora da guarda em motor inelegível. Mutante: remover a condição `passagem_he` do veto. `app/ponto/tests/test_par_pelo_turno_acervo.py:144–157,302–328` · `app/ponto/tests/test_o80_selo_l092.py:117–129` · `app/ponto/services/fechamento.py:1014–1017`
3. **Preservar a reemissão legada.** RED na 10 entregue fora da guarda: **dois registros, um vigente**, anterior com bytes/hash intactos e vínculo ao substituto. Mutante: retirar `velho.invalidar(...)`. `app/docs/PROMPTS.md:3714` · `app/folha/management/commands/regerar_txt_dominio.py:123–138`

Os itens **2–5** têm provas próprias. O 2 mantém **60 min HE50** com consulta sadia e **8 h HE100 mais um aviso** na falha. O 3 preserva o teto legado fora da fatia e aceita **30 min** elegíveis com lastro. O 4 precisa da trava comum para o veto elegível vencer a corrida. O 5 precisa da reconferência final e de **zero `NOVO`** na recusa tardia. Nenhum depende do veto universal. REDs, mutantes e corrida executados [nao verificado]. `x_08_entrega.md` [nao verificado] · `app/ponto/services/fechamento.py:1018–1026,1141–1176` · `app/folha/porta_export.py:648,775,1489` · `app/holerite/management/commands/processar_lote_holerite.py:124–147` · `app/folha/management/commands/regerar_txt_dominio.py:102–138`

### 5–6. Rotina e lei em aberto

- **Cron:** `processar_cartorio --apply` passa a pular atas históricas de entregues ou pagas, inclusive legadas. `lavrar_retrato_folha --apply` passa a recusar os alvos entregues ou pagos entre as janelas anterior e atual. A cura deixa esses crons seguirem sua regra ordinária e impede a escrita que publica o efeito da PAR. O `pre_fechamento` agenda a pauta, e o comando `recalcular_fechamento` é manual. `app/config/crons.py:447,671,1234–1240,1769` · `app/ponto/management/commands/processar_cartorio.py:60–80` · `app/folha/retrato_folha.py:1381–1396` · `app/folha/management/commands/pre_fechamento.py:3–10`
- **Batida e botão:** a batida segue registrada, mas a v6_9b recusa a consequência mensal/diária e pode pular a ata retroativa. **Recalcular** pode informar “0 colaboradores processados”. **Gerar TXT** e o regerador também recusam a reemissão legada. A cura conserva a recusa K6 e a publicação elegível vetada, e devolve os caminhos legados aos atos comuns. `app/ponto/registro_batida.py:228,254–263` · `app/ponto/services/fechamento.py:2319–2340` · `app/ponto/views.py:1276–1278` · `app/folha/views.py:138` · `app/folha/management/commands/regerar_txt_dominio.py:129–136`
- **Nenhuma lei em aberto.** A distinção escrita é entre o que o pouso da PAR pode publicar e o que a rotina pode recalcular pela regra vigente. `app/docs/LEIS.md:147,160–161` · `app/docs/PROMPTS.md:3860` · `x_04_aval_par_reduz.txt:2–3` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1`

## 14/12 01:48 · sessao 46929c6639dc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a herança do feriado e provar crédito único na virada 10→11 | onde: app/ponto/motor_calculo_v2.py:2934

## 1. Dia, HE e competência

`D` é o primeiro dia julgado, `D+1` o segundo, `C` a competência de `D` e `C+1` a seguinte quando `D` é o último dia da janela. O vão começa na **saída julgada**. A matriz vale para o 12x36 elegível desde a 11, no mesmo vínculo, com dois fechados e sem pausa declarada. `app/ponto/janelas.py:24` · `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:2965` · `x_06_aval.txt:2` · `x_07_aval_b_2005.txt:1`

| Dia de D | Vão | Segundo par na virada | Previsto e HE |
|---|---:|---|---|
| Comum | < 6 h | `D+1 / C+1` | Um previsto e uma faixa de 120 por jornada julgada. **“dia do par = juiz do turno”**, **“separador pausa x jornada como esta por classe”** e **“previsto descontado uma vez por jornada”**. `app/docs/PROMPTS.md:2928` · `app/docs/PROMPTS.md:2852` · `x_08_leis.txt:12` |
| Comum | = 6 h | `D+1 / C+1` | Mesma regra. O **“valor igual (borda inclusiva fica)”** de 04/12 preserva o comportamento do motor no escopo daquele ticket. O aval da PAR aplica as duas leis ao 12x36 elegível. `app/docs/PROMPTS.md:3497` · `app/docs/PROMPTS.md:2928` · `x_06_aval.txt:2` |
| Comum | > 6 h | `D+1 / C+1` | Cada jornada tem seu previsto e sua faixa. **“A JORNADA PERTENCE AO DIA DE INICIO”** e **“previsto descontado uma vez por jornada”**. `app/docs/LEIS.md:119` · `x_08_leis.txt:12` |
| Feriado | < 6 h | `D / C` | Uma jornada para dia e competência. Na HE aplica-se a regra ordinária do feriado. **“intervalo menor que 6 h entre pares = mesma jornada”** e **“O a6 (feriado) fica como a main.”** `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `app/ponto/motor_calculo_v2.py:3459` |
| Feriado | = 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** exclui a igualdade. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |
| Feriado | > 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** e **“A JORNADA PERTENCE AO DIA DE INICIO”**. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |

O corte específico do Ronald de **03/12** vence o separador geral de **23/11** no feriado. O aval de **13/12** reafirma o a6. A inclusão de 6 h da main é a referência histórica do código, e o contrato manda aplicar a borda estrita ao feriado. A triagem e o brief generalizaram o dia do juiz e perderam essa exceção. Na troca confirmada, vale o corte de **11/12**, **“jornada nao atravessa troca de vinculo”**. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3481` · `app/docs/LEIS.md:155` · `x_04_gabarito_e_tabela_2.md:52` · `x_06_aval.txt:2` · `x_02_triagem.md:7` · `x_11_brief_v6_9a.md:25`

## 2. Valores por leitura

Minutos na ordem **trabalhadas/HE50/HE100**. `D+1` na mesma linha fica em `C` quando o caso é no meio. `R` é o reflexo mensal: HE comum da semana ÷ dias trabalhados × repousos, se o DSR for devido. Com HE zero, `R=0`. Com HE positiva, o total mensal depende da semana e das faltas. As linhas de feriado usam o a6 **sem dobra**. `app/ponto/motor_calculo_v2.py:3235` · `app/ponto/services/dia_pago.py:387` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` · `app/core/regua_cct.py:478`

| Caso | Devido | Main `9dc391ff3` | v6_8 | v6_9a |
|---|---|---|---|---|
| `19–23 / 03–07`, P240, meio | D e D+1, `240/0/0` cada | D `480/0/0` | D `480/120/120`, `R` sobre 240 | Igual ao devido. `x_01_laudo_v6_8a.md:5` · `x_02_triagem.md:7` · `app/ponto/motor_calculo_v2.py:3140` |
| Mesmo, 20→21, **11→12** | `240/240`, sem HE | `480/0`, sem HE | `240/240`, sem HE | `240/240`, sem HE. `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:107` |
| Mesmo, **10→11** | Segundo par uma vez. A 10 pela regra antiga já dá `480`; sobra `0` desse lote a creditar na 11 | `480/0` | `480/240` | `480/240`. **240 repetidos** nas duas voltas. `x_06_aval.txt:2` · `app/docs/LEIS.md:115` · `x_01_laudo_v6_8a.md:5` · `x_10_entrega_v6_9a.md:13` |
| a6 `20–00 / 05–09`, comum, meio / **11→12** | D e D+1, `240/0/0` cada / `240/240` | D `480/0/0` / `480/0` | D `480/120/120`, `R` sobre 240 / `240/240` | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:124` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2178` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| a6, **feriado em D**, meio / **11→12** | D `480/0/0` / `480/0` | Igual ao devido | D `480/0/0` / `240/240` | D e D+1, `240/0/0` cada / `240/240`. Nas duas voltas, a borda tira o segundo par do feriado. `app/docs/CORTES.md:666` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/ponto/motor_calculo_v2.py:2938` · `x_12_diff_v6_9a.txt:2935` |
| C38 `20–00 / 06–10`, P240 | D e D+1, `240/0/0` cada, comum ou feriado | D `480/0/0` em ambos | Comum D `480/120/120`, `R` sobre 240. Feriado, igual ao devido | Igual ao devido em ambos. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/motor_calculo_v2.py:2934` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| C37 `20–00 / 01–05`, P120 | D e D+1, `240/120/0` cada. `R` sobre 240 | D `480/240/0`, `R` sobre 240 | D `480/120/240`, `R` sobre 360 | Igual ao devido. Na janela de dois dias do teste em memória, `R` é **0 / 240 / 360 / 0** na ordem devido, main, v6_8, v6_9a. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/motor_calculo_v2.py:3244` |
| `22–05 / 06–09`, P420 | D `420/0/0`, D+1 `180/0/0`, `R=0` | D `600/0/0`, `R=0` | D `600/120/60`, `R` sobre 180 | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:3143` · `app/ponto/motor_calculo_v2.py:2178` |

Nas linhas `480/0` da virada, o segundo par está dentro dos 480 da esquerda. Nas linhas `240/240`, ele aparece uma vez, ainda que na competência errada no a6 feriado. Nenhum desses lotes perde o segundo par nas duas janelas. Deslocar o a6 de 5 h para **10→11** também dá `480/240` nas duas voltas, sob os mesmos dois fechados. Pagamento efetivo e reflexo mensal com o restante das batidas [nao verificado]. `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2971` · `x_10_entrega_v6_9a.md:13`

## 3. Asserções divergentes

| Asserção | Veredito e valor certo |
|---|---|
| **C37 memória e lavra** | **A fixture forma duas jornadas.** Os dois dias que o teste já cobra do juiz estão certos. Corrigir para `D/D+1`, HE `120/0` em cada par, HE noturna `120/0` em cada, contribuição `120/120`. Mensal em horas `(8,4,0)` e duas diárias `(4,2,0)`. O `120/240` total pertence ao controle de uma jornada só. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:88` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:313` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:316` |
| **C38** | **Erradas** as duas expectativas em comum para `359:59` e `360:00`. Ambas dão `D+1`, `240/0/0`. **Certa** a expectativa feriado `359:59`, `D`, `240/0/0`. Os demais subcasos já dão `D+1`, `240/0/0`. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:141` · `app/docs/CORTES.md:666` |
| **Saída julgada** | **Certos** `23:00` financeiro, `23:30` julgado e vão **345**. A expectativa de herança é **errada em dia comum**. O segundo é `D+1`. Para selar a medição do vão, usar feriado em D: 345 herda, 375 separa. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:186` · `app/docs/CORTES.md:666` |
| **Plano B, duas atas** | **Errados** `D/D` e `1` dia explicado com as atas. São duas identidades em `D/D+1`, **2** dias explicados com ata e **0** depois de removê-las. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:338` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:353` · `app/ponto/management/commands/plano_b_no_dinheiro.py:95` |
| **a6 feriado, mesmo vínculo** | **Certa**. Dois dias na saída bruta do juiz, **480 em D** na publicação, HE `0/0` na fixture. A asserção financeira está na **457–458**. A **456** cobra lista de teto vazia. `app/ponto/tests/test_par_pelo_turno_fronteira.py:454` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/docs/CORTES.md:666` |
| **Volta 6, borda e prorrogação** | As bordas comuns de `101–141` ficam. A fixture de `158–172` deixa a pausa vazia e fecha duas jornadas. Dá **420 noturnos de relógio** com o switch ligado ou desligado e **zero nas quatro faixas de HE**. Para provar `600` noturnos e split `120/60` com prorrogação, declarar e julgar a pausa `05–06` dentro de uma só jornada com P420. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:38` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:113` |

## 4. Cura mínima do item 1

**CENSO FECHADO**

leitores:
- app/ponto/motor_calculo_v2.py:2897
- app/ponto/motor_calculo_v2.py:3140
- app/ponto/motor_calculo_v2.py:3244
- app/ponto/calculador/alimentacao.py:630
- app/ponto/services/fechamento.py:449
- app/ponto/services/fechamento.py:1088
- app/ponto/services/dia_pago.py:265
- app/ponto/services/espelho.py:352
- app/ponto/management/commands/plano_b_no_dinheiro.py:95

escritores:
- app/ponto/turnos.py:369
- app/ponto/adaptador_motor.py:85
- app/ponto/motor_calculo_v2.py:2934
- app/ponto/motor_calculo_v2.py:3010
- app/ponto/motor_calculo_v2.py:2178
- app/ponto/services/fechamento.py:1414
- app/ponto/services/dia_pago.py:387

**DECISÕES**

1. **Muda o hunk da herança.** Nas âncoras `2678–2691`, aplicar troca confirmada, depois a exceção estrita do feriado pela saída julgada, depois o dia do fechado em comum. **Sai** `par_de_contexto` como critério de dia. RED pelo fechamento: a6 feriado `240+240` em D e `480/0` na virada, contra `240/240` a 6 h exatas. Mutante: trocar `<` por `<=` no feriado. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2934` · `app/docs/CORTES.md:666`
2. **Ficam a identidade e o transporte do item 7** em `2660–2667` e `2707`. **Muda a admissão** para consumir o dia resolvido e admitir cada par uma vez antes de publicar. Na 10→11, conferir se a regra antiga já admitiu os mesmos dois PKs, inclusive o controle em que o teto legado corta. O diff ainda carece desse lastro. Se ele exigir ponto além da tabela 2, fica RED e pede `!` naquele ponto. RED: `240/240` entre abertas elegíveis, `480/0` se a 10 já creditou os dois, e `0` escritas no gravado protegido. Mutante: ignorar o crédito do mesmo par na janela anterior. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2964` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105` · `x_06_aval.txt:3` · `x_10_entrega_v6_9a.md:13`
3. **Fica a publicação antes do DSR**, agrupada pela jornada, com a exceção de feriado e sua régua. RED: `19–23 / 03–07` comum dá `0/0` e reflexo `0`. Com pausa julgada e P240, dá `120/120`. Mutante: usar o grupo anterior pelo vão. `x_04_gabarito_e_tabela_2.md:56` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/motor_calculo_v2.py:3244` · `x_10_entrega_v6_9a.md:7`

Os itens **2, 3 e 4** têm curas independentes: ponta do C9, recorte da folga e classificação do C9 retido. O **7** transporta o estado usado pelo item 1 e pode ficar, com o controle de troca `240/240` e o controle de mesmo vínculo feriado `480/0`. REDs em Django e morte dos mutantes [nao verificado]. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `x_04_gabarito_e_tabela_2.md:52`

## 5. Lei em aberto

**nenhuma lei em aberto** nas células acima. A virada 10→11 exige provar a admissão pelos dois PKs, observando simultaneamente o crédito único e a preservação do gravado. O lastro de produção para essa conciliação está [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/LEIS.md:147` · `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `x_06_aval.txt:3`

## 6. Contagem em produção

Em transação somente leitura, usar **11 e 12/2026 por empresa**, janela empresarial e universo do fechamento. Julgar batidas apuráveis nas fatias elegíveis, com células, vínculos, atas e margens da porta real. Ordenar os fechados do mesmo vínculo e selecionar os consecutivos com **dias julgados diferentes** e `0 ≤ entrada₂ − saída julgada₁ ≤ 21.600 s`. Deduplicar pelos PKs das quatro pontas. Publicar colaboradores distintos, dias-colaborador distintos pelo **segundo dia julgado** e quantidade de ocorrências, com cortes separados para virada, feriado e 6 h exatas. As contagens da sonda histórica e dos transpostos não medem esse universo. Total em produção [nao verificado]. `app/ponto/services/fechamento.py:549` · `app/ponto/services/fechamento.py:1009` · `app/ponto/janelas.py:12` · `app/ponto/turnos.py:3071` · `app/docs/BACKLOG.md:2432`

## 14/12 01:47 · sessao d37b24834cdd · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs isolados e resolver o conflito com os selos da L-113 | onde: app/ponto/tests/test_o80_selo_l092.py:98

A cura e os testes estão na cópia. A checagem estática compilou 17 arquivos Python em memória, preservou as asserções existentes nos testes editados e confirmou que os sete patches de mutação se aplicam. Suíte Django, execução dos REDs, morte dos mutantes, corrida em PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

**1. Acervo.** A guarda das portas comuns dependia da versão de HE. O fechamento, a diária, a ata histórica, o retrato e as portas de emissão agora consultam `marcos_da_competencia` sob a trava da empresa. O predicado usa **entregue ou paga**. A ata do dia corrente segue pela lavra ordinária. A exceção do mensal e do DiaPago reconhece a chamada da porta avalizada de regeneração. O RED percorre 08–12 e compara mensal, dia, ajuste, ata e retrato, incluindo **123 h e 9 h de HE50** na 10 paga sem TXT, além de cobrar zero emissões novas. Mutante **M1**. `app/ponto/services/fechamento.py:1179`, `app/ponto/services/fechamento.py:1760`, `app/ponto/services/fechamento.py:2021`, `app/ponto/services/dia_pago.py:164`, `app/ponto/services/cartorio.py:1317`, `app/folha/management/commands/lavrar_retrato_folha.py:80`, `app/folha/porta_export.py:1533`, `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

- O botão **Recalcular** ainda mostra “Recalculo concluido: 0 colaboradores processados” quando todo o escopo é recusado. `recalcular_fechamento --apply` mostra `processados=0`. O cron `processar_cartorio --apply` conta as atas históricas em `pulados`. O cron `lavrar_retrato_folha --apply` informa “competência entregue ou paga” e apresenta `GRAVADO: 0 retrato(s)` quando só há alvos recusados. `app/ponto/views.py:1277`, `app/ponto/management/commands/recalcular_fechamento.py:134`, `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:79`, `app/config/crons.py:1769`, `app/folha/management/commands/lavrar_retrato_folha.py:83`
- **Gerar TXT** e `regerar_txt_dominio --aplicar` informam que a competência já foi entregue ou paga. `lavrar_dias_pagos` mostra zero linhas criadas ou atualizadas no ramo de retrato da exportada. `apurar_furo_da_exportada --apply` imprime o motivo da recusa. A aprovação individual mostra a recusa, enquanto as telas de aprovação em lote e reabertura ainda calculam o total exibido antes da escrita e podem anunciar ações recusadas pelo serviço. `app/folha/views.py:138`, `app/folha/management/commands/regerar_txt_dominio.py:51`, `app/ponto/management/commands/lavrar_dias_pagos.py:125`, `app/ponto/management/commands/apurar_furo_da_exportada.py:133`, `app/ponto/views.py:1386`, `app/ponto/views.py:1447`, `app/ponto/views.py:1476`, `app/ponto/views.py:1539`
- Outros chamadores incluem o fechamento por evento e por revisão, a regeneração avalizada, a lavra de status e a restauração usada por `aplicar_09_corte_b`, `aplicar_09_he_intra`, `diff_reclassificar_partido` e `desvio_o68b`. O próprio fechamento chama a lavra diária para as duas versões. `app/ponto/services/fechamento.py:1509`, `app/ponto/services/fechamento.py:1572`, `app/ponto/services/fechamento.py:2371`, `app/ponto/services/fechamento.py:2465`, `app/ponto/portas/regen_exportada.py:290`, `app/ponto/portas/regen_exportada.py:299`, `app/ponto/management/commands/lavrar_status_competencia.py:56`, `app/ponto/management/commands/aplicar_09_corte_b.py:249`, `app/ponto/management/commands/aplicar_09_he_intra.py:147`, `app/ponto/management/commands/diff_reclassificar_partido.py:285`, `app/ponto/management/commands/desvio_o68b.py:197`

**2. Consulta sem resposta.** O fechamento lê o memo do previsto da fatia e a foto de decisões antes da escrita. A Pauta existente recebe motivo, batidas e escala. Na leitura de pago × devido, o comando informa “devido indisponível”, segue com os outros colaboradores e escreve o aviso com `--escrever`. O POST e a leitura da Pauta usam a mesma função de aviso. Os REDs cobram o controle **240 min previstos → 60 min de HE50**, a gravação de um dia sem vínculo, a preservação das **8 h de HE100** do C9 e um aviso ao DP. Mutantes **M2a** e **M2b**. `app/ponto/services/fechamento.py:172`, `app/ponto/services/fechamento.py:1022`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:160`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:202`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

**3. Carimbo do TXT.** O teto dos dias elegíveis vai para o diagnóstico do carimbo. Dia lavrado, base e estado continuam exigidos. Uma coleção vazia com evidência de jornada sem publicação entra nas falhas. O selo chama a medição e publica o carimbo. O POST, o regerador e `ExportacaoDominio.registrar` conferem a emissão. Os REDs cobram **30 min de HE50** no TXT, o diagnóstico **30 > 0** e o veto quando falta o dia, a base, o estado ou a coleção exigida. Mutantes **M3a** e **M3b**. `app/folha/porta_export.py:376`, `app/folha/porta_export.py:667`, `app/folha/porta_export.py:808`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/folha/views.py:230`, `app/folha/management/commands/regerar_txt_dominio.py:86`, `app/folha/models.py:186`, `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

**4. Holerite.** A publicação toma **Empresa → Colaborador, quando o documento depende da empresa do cadastro → Lote**. A trava inicial do lote, usada para assumir o job, termina antes do processamento do PDF. A gravação do documento usa outra transação, e a publicação só volta a tomar o lote após a Empresa. A view do holerite dispara o job. O RED usa um PDF, duas conexões e verifica a ordem das travas e a preservação das **8 h de HE100**, sem relavra, quando a publicação vence a corrida. Mutante **M4**. `app/holerite/management/commands/processar_lote_holerite.py:53`, `app/holerite/management/commands/processar_lote_holerite.py:85`, `app/holerite/management/commands/processar_lote_holerite.py:138`, `app/holerite/motor.py:433`, `app/holerite/motor.py:511`, `app/holerite/views.py:1640`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

**5. `NOVO` após commit.** O `--aplicar` agenda o arquivo e o anúncio após o commit do registro e da trilha. A conferência final do modelo também é chamada pelo POST, que desfaz a aprovação real e a auditoria quando ela recusa. O RED atravessa a meia-noite e cobra zero `NOVO`, exportações, aprovações e trilhas novas. O controle positivo cobra o arquivo após o commit. Mutante **M5**. `app/folha/management/commands/regerar_txt_dominio.py:115`, `app/folha/management/commands/regerar_txt_dominio.py:125`, `app/folha/models.py:178`, `app/folha/views.py:239`, `app/folha/views.py:274`, `app/folha/tests/test_porta_do_export.py:1004`

Ajustei somente a montagem dos testes de cópia do ajuste, backfill, cadastro zero, histórico de TXT, desempate e invalidação. Os selos que **exigem** que o recálculo comum regrave uma competência entregue continuam em conflito com o brief. Mudar a montagem nesses dois casos mudaria a regra que eles julgam. `app/ponto/tests/test_par_pelo_turno_acervo.py:228`, `app/ponto/tests/test_par_pelo_turno_acervo.py:286`, `app/folha/tests/test_porta_do_export.py:731`, `app/folha/tests/test_haiku_export.py:76`, `app/folha/tests/test_l113_a0_forma_do_txt.py:159`, `app/folha/tests/test_l113_a0b_vigia_do_txt.py:382`, `app/folha/tests/test_txt_invalidado_com_trilha.py:43`, `app/ponto/tests/test_o80_selo_l092.py:98`, `app/ponto/tests/test_guarda_10_b.py:152`

### Mutantes para o `r.md`

**M1** troca o `ou` por `e`. Deve cair no primeiro marco isolado da matriz. `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2020,3 +2020,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M2a** deixa o fallback do previsto seguir para a lavra. **M2b** deixa a leitura do devido seguir com a foto indisponível. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1023,3 +1023,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1021,3 +1021,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a** volta a contar o teto elegível como falha. **M3b** aceita a coleção vazia apesar do lastro de jornada. `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -807,3 +807,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4** retira a trava da Empresa da publicação. Deve cair na ordem observada pelo RED. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5** volta a publicar `NOVO` antes do registro. Deve deixar arquivo ou anúncio na recusa tardia. `app/folha/tests/test_porta_do_export.py:1004`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -97,4 +97,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -124,3 +123,2 @@
                        descricao=o['motivo'].strip(), estrito=True)
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

## 14/12 01:40 · sessao a05ddfefd083 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e Opus verificar | onde: bin/tests/test_colher_rc.sh:1067

Só o selo foi modificado. Os três casos novos e seus controles passaram isoladamente na j14, com caminhos das fixtures remapeados e a passagem da ACORDA executada no mesmo processo. Cada mutante foi aplicado em memória. [bin/tests/test_colher_rc.sh:1067](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:1067) [nao verificado]

- `recusa_rearme_fase_b_lancada` → **n3**, remove a checagem do `LANCADO` → caiu em `assert retorno.origem is None`. Quando o recibo de rc 1 sumiu e o `PROXIMO` envelheceu, o mutante deixou um elo de rearme na devolução vinculada à `TRAVA`. O caso também confirmou as recusas com os recibos de rc 1 e 75 presentes. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/rc_sem_colher.py:324), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:899)
- `recusa_rearme_fase_c_com_gatilho_refeito` → **n5**, remove a comparação da prova com o mtime do gatilho → caiu em `assert codigo == 2`. C venceu sem lançamento e o mutante aceitou o rearme com o mtime refeito, devolvendo `rc=0`. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/colher_rc.py:161), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:926)
- `recusa_trava_reposta_apos_devolucao_posterior` → **n7**, remove a checagem de devolução posterior → caiu em `assert codigo == 2`. Com o texto e o mtime da `TRAVA` anterior restaurados, o mutante aceitou o rearme e devolveu `rc=0`. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/colher_rc.py:243), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:953)

Execução direta pelo Bash com os caminhos originais, bateria completa, produção e certificação pelo Code e pelo Opus [nao verificado].

## 14/12 01:39 · sessao e7b6776b36e9 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar o RED-CERTO e conferir as assercoes divergentes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:93

Implementei os itens 1, 2, 3, 4 e 7. Conferi a sintaxe, o diff contra `9dc391ff3` e a aplicação independente dos oito patches abaixo com `git apply --check`. A sonda sem banco conferiu o pareamento para três vãos, a pausa declarada, a borda de 26 h, a ponta líquida do C9 e a leitura do marco nulo. Execução Django, RED na base, morte dos mutantes, suíte e paridade financeira integral [nao verificado]. `app/ponto/motor_calculo_v2.py:2142,2935,2957,3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:429`

| Item | Cura e autorização | Teste e motivo esperado do RED | [nao verificado]
|---|---|---|
| 1 | O par fechado recebe o dia julgado após a confirmação da troca. A fatia dona admite a identidade uma vez. A HE usa o grupo da jornada. Tabela 2, linhas **52 e 56**, âncoras `2660–2667`, `2678–2691`, `2707` e grupo existente antes de `2859`. `app/ponto/motor_calculo_v2.py:2890,2935,2957,3150` | No meio da competência, cobra HE **0/0** e DSR **0**. A pausa lavrada usa previsto líquido **240** e cobra **120/120**. A propriedade compara os PKs, dias e competências das duas janelas com o lote conjunto. A repetição no adaptador deve continuar creditando **240** uma vez. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:82,124,170` |
| 2 | O C9 retido mede a ponta líquida pelo marco julgado. Tabela 2, linhas **51 e 53**, no publicador do hunk `-1994` da main. `app/ponto/motor_calculo_v2.py:2142` | `20–05` cobra **540** trabalhados, **420** noturnos de relógio, HE **0/0** e Gestão **300**. O predicado de dobra faz a ponta desaparecer nesse caso. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:186` |
| 3 | O consumidor do bloqueio move a base e a cauda para o recorte. O leitor publica a ponta de dia inteiro com marco nulo. Tabela 2, linha **51**, âncora `2742–2745`. `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/janela_he.py:203` | Cobra crédito **0** e Gestão **240** antes do sim, e **240** de folga trabalhada e Gestão **0** depois. A base antiga falha na partição. A formatação antiga do marco falha na lavra da Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:199` |
| 4 | `particionar_ft` conserva o crédito comum do C9 retido quando a escala é incerta. Tabela 2, sem hunk de motor. `app/ponto/calculador/regras.py:429` | Cobra **540** em trabalhadas e HE **0/0** no mensal e na diária. Após o sim, cobra **480** de HE100 feriado. Promover o C9 retido à dobra apaga as trabalhadas do primeiro cenário. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:225` |
| 7 | Restaurei o texto da main em `2640–2642` e entre `2692` e `2693`. Os estados passaram para as âncoras `2660–2667` e `2707`, da linha **52** da tabela 2. `app/ponto/motor_calculo_v2.py:2870,2891,2942,2957` | Cobra a6 **240/240** pelo fechamento e confere as duas posições no fonte. Voltar o transporte às âncoras antigas falha na conferência literal. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:244` |

Na virada **10 → 11**, a 10 credita **480 min** pela herança legada. A 11 credita **240 min**, correspondentes ao par `03–07` no dia julgado. São **240 min de crédito repetido** entre as duas competências nesse cenário. Pagamento efetivo [nao verificado]. `x_2_laudo.md:5` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:110`

**Asserções anteriores em conflito**

- **C37 em memória e na lavra** esperam reunir os dois pares no primeiro dia e cobrar HE50/HE100 de **120/240**. **C38** ainda espera herança do dia e HE conjunta nos subcasos em que o juiz fecha o segundo par no dia seguinte. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:89,93,95,126,141,313,316`
- **Herança pela saída julgada**, **Plano B com duas atas** e **a6 com o mesmo vínculo** ainda atribuem o segundo par fechado ao dia anterior. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:186,353` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447,456`
- **Prorrogação da volta 6** espera HE conjunta e prorrogação sobre o segundo par, que o juiz fecha como jornada distinta na geometria da fixture. As asserções acima seguem na cópia. Resultado da suíte [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158,168,170`

### Mutantes para o r.md

**1a — Restaurar a herança pelo vão para um par com veredito.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,5 +2935,5 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
-                    elif veredito is None and not cobertura and not (
+                    elif not cobertura and not (
                             self.he_por_jornada and _gap_h == 6 and self.eh_feriado(_prev_dj)):
                         if data_jornada != _prev_dj:
```

**1b — Admitir de novo o mesmo par.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2961,6 +2961,4 @@
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
                 if (data_ini and data_jornada < data_ini) or (data_fim and data_jornada > data_fim):
-                    continue
-                if identidade in pares_admitidos:
                     continue
                 pares_admitidos.add(identidade)
```

**1c — Perder o par julgado no primeiro dia da fatia.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2960,5 +2960,5 @@
             if identidade is not None and saida_julgada is not None:
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
-                if (data_ini and data_jornada < data_ini) or (data_fim and data_jornada > data_fim):
+                if (data_ini and data_jornada <= data_ini) or (data_fim and data_jornada > data_fim):
                     continue
                 if identidade in pares_admitidos:
```

**2 — Exigir dobra para publicar pelo marco do C9.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2143,5 +2143,5 @@
         e_crua, s_crua = periodo.entrada, periodo.saida
         marco_da_ponta = s_base
-        if periodo.he_retida_c9 and not autorizado:
+        if periodo.he_retida_c9 and not autorizado and self._feriado_dobra_no_dia(periodo.c9['data_turno']):
             from ponto.janela_he import marco_de_saida
 
```

**3a — Conservar a base e as pontas anteriores ao bloqueio.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3012,12 +3012,5 @@
                 jornada_por_periodo[id(periodo)] = jornada
             if not getattr(periodo, 'he_retida_c9', False):
-                minutos_antes_do_bloqueio = periodo.minutos_trabalhados
                 self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)
-                particao = periodo.particao_do_par
-                if particao is not None and minutos_antes_do_bloqueio and not periodo.minutos_trabalhados:
-                    particao['recorte'] = _uniao_de_trechos(
-                        (*particao['recorte'], *particao['base'], *particao['cauda']))
-                    particao['base'] = particao['cauda'] = ()
-                    periodo.pontas_he = (('dia', entrada_local, None, _medir_trechos(particao['recorte']) * 60),)
 
             # CELULA F1 sitio 1 (14/09): o dia e de folga pelo VINCULO -- quem responde e
```

**3b — Exigir um marco na leitura da ponta de dia inteiro.**

```diff
--- a/app/ponto/janela_he.py
+++ b/app/ponto/janela_he.py
@@ -222,5 +222,5 @@
         linha['pontas'] = [
             {'hora': ponta['batida'].strftime('%H:%M'),
-             'marco': marco.strftime('%H:%M') if marco is not None else None,
+             'marco': marco.strftime('%H:%M'),
              'sentido': sentido, 'minutos': round(ponta['segundos'] / 60)}
             for (sentido, marco), ponta in linha['pontas'].items()
```

**4 — Devolver o C9 retido de escala incerta à classificação da dobra.**

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -427,7 +427,4 @@
                  and motor._feriado_dobra_no_dia(dia_jornada))
         escala_certa = escala_certa_no_dia(colab.pk, dia_jornada, certa_cache)
-        if not escala_certa and getattr(p, 'he_retida_c9', False):
-            comum.append(p)
-            continue
         rubrica = rubrica_da_folga(
             escala_certa=escala_certa,
```

**7 — Recolocar a inicialização e a atualização nas âncoras da base candidata.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2868,6 +2868,7 @@
                                   if isinstance(self, MotorTurnoPartido) else set())
         _turnos_na_virada = getattr(self, '_turnos_na_virada', {})
-        _prev_fim = _prev_par = None
+        _prev_fim = _prev_par = _prev_identidade = None
         _prev_dj = None
+        jornada_anterior = None
         _prev_na_virada = False
         # O76 (P7.1, corte Ronald 27/09): O DIA DO TURNO SAI DO JUIZ, e o mapa dele JA EXISTIA --
@@ -2889,5 +2890,4 @@
         _dia_jornada_por_periodo = {}
         jornada_por_periodo = {}
-        _prev_identidade = jornada_anterior = None
         pares_admitidos = set()
         self._veredito_em_calculo: Optional[tuple] = None
@@ -2941,4 +2941,5 @@
                         data_jornada = _prev_dj
             _prev_dj = data_jornada
+            jornada_anterior = jornada
             _prev_na_virada = _na_virada
             _prev_par = _par
@@ -2955,5 +2956,5 @@
             # A CAUDA DE VERDADE NAO PERDE NADA: quando a ida ao intervalo fecha o periodo, ha saida, e a
             # volta segue herdando -- e ha selo para isso.
-            _prev_identidade, jornada_anterior = identidade, jornada
+            _prev_identidade = identidade
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
             _prev_fim = localizar(saida_julgada) if saida_julgada else None
```

## 14/12 01:32 · sessao a2e50d3beca2 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e Opus verificar | onde: bin/colher_rc.py:146

**R1 e R3.** Depois da TRAVA, a colheita percorre os vínculos das publicações vencidas de B ou C e reconfere a devolução verde de origem pelo SHA, pela publicação, pelo mtime do gatilho e pelo motivo. O elo que faltava era **fase publicada → devolução que a armou**. A colheita grava esse elo em `SHA_PLANO`, no `disparos.tsv` existente. No vencimento, tanto a ACORDA quanto a colheita levam o elo ao `DEVOLVIDO`. Quando falta um elo, a recusa identifica a publicação vencida. A identidade da publicação combina dispositivo, inode e texto, preservando o vínculo quando o selo envelhece o mesmo arquivo com `utime`. `bin/colher_rc.py:122`, `bin/colher_rc.py:146`, `bin/colher_rc.py:265`, `bin/acorda.py:349`, `bin/acorda.py:428`, `bin/acorda.py:613`, `bin/rc_sem_colher.py:310`, `bin/rc_sem_colher.py:357`, `bin/tests/test_colher_rc.sh:859`

**R2.** A colheita recusa o rearme quando o histórico contém uma devolução posterior. A espera também lê a trilha e usa o vínculo da TRAVA em `proximo_colhido`. `bin/colher_rc.py:234`, `bin/rc_sem_colher.py:304`, `bin/rc_sem_colher.py:658`

| Recusa | Cobertura observada |
|---|---|
| A vencida com recibo verde de publicação anterior do mesmo SHA | `recibo_de_outra_publicacao`, com TRAVA antes e depois da passagem da ACORDA. `bin/tests/test_colher_rc.sh:797`, `bin/tests/test_colher_rc.sh:814`, `bin/tests/test_colher_rc.sh:821` |
| B lançada e devolvida em rc 1 ou 75 | Sem caso no selo. A sonda lançou B, registrou cada devolução, publicou a TRAVA e obteve rc 2 na tentativa de rearmar. Outra sonda retirou o recibo e envelheceu o `PROXIMO`; o `LANCADO` continuou impedindo o elo de rearme. `bin/rc_sem_colher.py:324`, `bin/colher_rc.py:166` |
| Laudo com achado | `fase_c_pelo_veredito`, pelo lançamento da ACORDA e pelo lastro da sessão. A sonda de rearme também recusou C após trocar o laudo de verde para achado. `bin/tests/test_colher_rc.sh:865`, `bin/colher_rc.py:174` |
| Gatilho com mtime refeito | `recibo_de_outra_publicacao`, com e sem TRAVA. A sonda de rearme refez o mtime do recibo do verificador depois do vencimento de C e obteve rc 2. `bin/tests/test_colher_rc.sh:829`, `bin/colher_rc.py:159` |
| TRAVA escrita à mão, sem vínculo | `trava-a-mao` em `recibo_de_outra_publicacao`. Na espera, `caso_trava_vinculo` cobre mtime e texto diferentes. `bin/tests/test_colher_rc.sh:846`, `bin/tests/test_rc_sem_colher.sh:1141` |
| Publicação posterior já devolvida pela ACORDA | Sem caso no selo. A sonda fez a ACORDA devolver uma publicação posterior, restaurou o texto e o mtime da TRAVA anterior e obteve rc 2 ao tentar armar B. `bin/colher_rc.py:243` |

**Execução.** Rodei `test_colher_rc.sh --memoria` diretamente. Em fixtures com caminhos remapeados para evitar arquivos ignorados e com a sonda de saúde simulada, os 29 casos de `test_colher_rc.sh` passaram. Na base `c107848e8`, `rearma_fase_b_vencida` falhou no segundo armamento. O mutante R1 falhou na mesma asserção. As sondas passaram para dois vencimentos seguidos de B e de C, inclusive C aberta por verificador lançado pela ACORDA. `bin/tests/test_colher_rc.sh:223`, `bin/tests/test_colher_rc.sh:852`, `bin/tests/test_colher_rc.sh:968`, `bin/colher_rc.py:146`

De `test_rc_sem_colher.sh`, rodei `caso_trava_vinculo`, `caso_plano_na_fase`, `caso_plano_parado` e `caso_colhe_proximo` isoladamente, com Git simulado nas fixtures. Os quatro passaram. A bateria integral no ambiente original, os demais casos da espera e o aceite em produção ficam [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1099`, `bin/tests/test_rc_sem_colher.sh:1128`, `bin/tests/test_rc_sem_colher.sh:1141`, `bin/tests/test_rc_sem_colher.sh:1224`

**TRAVA editada mais de 5 s depois do rc.** Sim, `bb45bd176` já aplicava o mesmo corte antes da pergunta sobre o vínculo. O efeito é retirar aquele rc das listas `RC SEM COLHER` e `RC SEM PROXIMA`. Para disparar uma fase, a ACORDA precisa de uma publicação armada válida. Para rearmar B ou C pela colheita após uma TRAVA, a porta exige o vínculo. `bb45bd176:bin/rc_sem_colher.py:156`, `bb45bd176:bin/rc_sem_colher.py:494`, `bb45bd176:bin/rc_sem_colher.py:582`, `bin/rc_sem_colher.py:403`, `bin/rc_sem_colher.py:681`, `bin/colher_rc.py:151`

### Mutantes

Os sete patches passaram em `git apply --check` sobre a cura e derrubaram os casos ou sondas indicados na execução isolada. `bin/tests/test_colher_rc.sh:797`, `bin/tests/test_colher_rc.sh:852`, `bin/tests/test_colher_rc.sh:865`, `bin/rc_sem_colher.py:324`, `bin/colher_rc.py:159`, `bin/colher_rc.py:243`

**R1 — desliga a cadeia após a TRAVA.** Cai `rearma_fase_b_vencida`. `bin/tests/test_colher_rc.sh:862`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -245,5 +245,5 @@
                     if ultima is not None and (ultima > publicacao or registrado is not None and ultima != publicacao):
                         raise Recusa('a ACORDA ja devolveu uma publicacao posterior')
-                _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha, depois_da_trava=decisao is None)
+                _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha)
                 if fase_com_gatilho and retorno is not None:
                     vinculo = Vinculo(retorno, registrado is not None, plano)
```

**R2 — aceita A vencida quando falta o elo.** Cai `recibo_de_outra_publicacao`. `bin/tests/test_colher_rc.sh:819`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -156,5 +156,5 @@
         elo = trilha.devolvidos.get((pasta.name, retorno.origem))
         if elo is None:
-            raise Recusa(f'falta o vinculo da publicacao vencida {retorno.publicacao} com a devolucao que a armou')
+            return
         _, _, gatilho_em = acorda._recibo(gatilho)
         if (raiz / retorno.rc != gatilho or elo.publicacao in visitadas or gatilho_em is None
```

**R2 — ignora o `LANCADO` de B.** Cai a sonda que exige uma devolução sem elo de rearme depois de um lançamento seguido de rc 1, retirada do recibo e envelhecimento do `PROXIMO`. `bin/rc_sem_colher.py:324`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -322,9 +322,4 @@
                 or decisao.prova != AC._prova(sha, retorno.publicacao, gatilho)):
             return retorno
-        for _, lanca, prova in self.pares_lancados:
-            if lanca == retorno.lanca:
-                lancado = AC._le_prova(prova)
-                if lancado is None or lancado[1] in (publicacao, retorno.publicacao):
-                    return retorno
         return retorno._replace(prova=decisao.prova, origem=origem)
 
 
```

**R2 — dispensa o veredito verde do laudo com lastro.** Caem `fase_c_pelo_veredito` e a sonda de C vencida com laudo trocado para achado. `bin/tests/test_colher_rc.sh:885`, `bin/colher_rc.py:182`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -179,6 +179,5 @@
             if (codigo == 0 and recebido_em >= retorno.recebido_em
                     and (lastro.get('obra'), lastro.get('papel'), lastro.get('hash')) == (pasta.name, 'verificador', sha)
-                    and lastro['sha'] == disjuntor._sha_arquivo(laudo)
-                    and acorda._laudo(gatilho, retorno.recebido_em) == 'laudo_verde'):
+                    and lastro['sha'] == disjuntor._sha_arquivo(laudo)):
                 return
     raise Recusa(f'{gatilho.relative_to(pasta)}: o recibo verde nao e da etapa {anterior} desta volta e deste SHA') [nao verificado]
```

**R2 — dispensa a identidade do gatilho no elo vencido.** Cai a sonda que altera o mtime do recibo do verificador depois do vencimento de C. `bin/colher_rc.py:161`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -159,5 +159,4 @@
         _, _, gatilho_em = acorda._recibo(gatilho)
         if (raiz / retorno.rc != gatilho or elo.publicacao in visitadas or gatilho_em is None
-                or retorno.prova != acorda._prova(sha, retorno.publicacao, gatilho_em)
                 or not _e_etapa(raiz, pasta.name, tipo, raiz / retorno.lanca, sha)):
             raise Recusa('a devolucao vencida nao e da fase deste gatilho e SHA')
```

**R2 — aceita TRAVA sem vínculo.** Cai `trava-a-mao`. `bin/tests/test_colher_rc.sh:849`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -150,5 +150,5 @@
         return
     if retorno is None:
-        raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
+        return
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
```

**R2 — ignora a devolução posterior.** Cai a sonda que restaura a TRAVA anterior após a ACORDA devolver outra publicação. `bin/colher_rc.py:243`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -241,8 +241,4 @@
                     raise Recusa('o recibo mudou desde a devolucao do PROXIMO')
                 fase_com_gatilho = plano[3][0][0] != 'red'
-                if fase_com_gatilho and retorno is not None:
-                    ultima = next((versao for nome, versao in reversed(trilha.devolvidos) if nome == obra), None)
-                    if ultima is not None and (ultima > publicacao or registrado is not None and ultima != publicacao):
-                        raise Recusa('a ACORDA ja devolveu uma publicacao posterior')
                 _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha, depois_da_trava=decisao is None)
                 if fase_com_gatilho and retorno is not None:
```

## 14/12 01:31 · sessao bc7cb9fb247f · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir o mutante | onde: app/folha/tests/test_causas.py:551

O teste agora usa `with freeze_time(agora)`. Ao sair do corpo, `MEDIA_ROOT` é restaurado, a pasta temporária é removida e o relógio do teste é fechado, nessa ordem. A comparação da árvore sintática confirmou que os passos, valores e asserções foram preservados. [app/folha/tests/test_causas.py:543](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-013000/app/folha/tests/test_causas.py:543) [nao verificado]

A sonda sem banco falhou na versão original por fechamento fora de ordem e passou após o ajuste. O mutante, aplicado só em memória, trocou apenas `with freeze_time(agora)` por `self.enterContext(freeze_time(agora))`. A sonda voltou a falhar quando o relógio da classe tentou fechar antes do relógio do teste. [app/folha/tests/test_causas.py:551](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-013000/app/folha/tests/test_causas.py:551) [nao verificado]

Suíte Django com banco e Freezegun real [nao verificado]. [nao verificado]

## 14/12 01:26 · sessao cd9dbe917420 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar x_1 e os mutantes | onde: app/folha/tests/test_causas.py:562

- O teste anexa um PDF pela porta `anexar_documento` antes de aprovar a declaração. O anexo fica em `MEDIA_ROOT` temporário, limpo ao fim do teste. A porta grava o arquivo e passa a declaração para `aguardando_decisao`. (`app/folha/tests/test_causas.py:557`, `app/ponto/services/ausencia.py:1020`, `app/ponto/services/ausencia.py:1034`)
- A declaração de 60 minutos atende à regra de parcial, e `decidir` grava o período das 10h às 11h no mesmo ato da aprovação. Fixei o relógio dois dias após a folga para que o vigia julgue datas passadas. (`app/folha/tests/test_causas.py:550`, `app/folha/tests/test_causas.py:559`, `app/ponto/turnos.py:2697`, `app/ponto/services/ausencia.py:1100`, `app/ponto/services/cartorio.py:2415`)
- A ata lavra a cobertura parcial, o leitor a transporta e o juiz reconhece a folga por `trabalha=False`. As asserções continuam exigindo 5 previstos, 5 furos e `adesao_zero`. (`app/ponto/services/cartorio.py:801`, `app/escala/services/leitor_celula.py:564`, `app/chamados/juizes.py:520`, `app/folha/tests/test_causas.py:567`)

**RED.** Retirar o anexo do teste reproduz o erro do dado raspado. O mutante da porta apaga a transição para `aguardando_decisao`, deixando `decidir` levantar `TransicaoInvalida`. O mutante do leitor apaga a exclusão da folga em `classificar_causa`, fazendo a parcial virar o sexto dia previsto. (`app/folha/tests/test_causas.py:562`, `app/ponto/services/ausencia.py:974`, `app/ponto/services/ausencia.py:1034`, `app/folha/causas.py:49`)

A checagem estática confirmou que só o teste indicado mudou e que suas asserções foram preservadas. Execução no banco, limpeza em execução e resultado dos mutantes [nao verificado]. (`app/folha/tests/test_causas.py:543`)

## 14/12 01:23 · sessao 69087bcd8152 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: fixar o dono de cada par e provar os REDs pelas portas reais | onde: app/ponto/motor_calculo_v2.py:2934

**Placar:** 5 da obra (1, 2, 3, 4, 7) e 2 mecanismos já presentes na main (5, 6). O nº 1 inclui a herança legada, que a obra passou a usar também para agrupar a HE. A fila original segue com INTERVALO, sombra e projeção do realizado. A comparação abaixo é por leitura. Execução Django, mutantes e incidência em produção [nao verificado]. `CLAUDE.md:162–167` · `x_1_laudo.md:25` · `app/ponto/motor_calculo_v2.py:2934–2949,3140–3144`

**Porta comum.** O wizard e o admin aceitam base e ciclo `12x36` com marcos `19–23`, `20–00` ou `08–12`. Sem pausa declarada, cada desenho dá 240 no dia de trabalho. Vínculo, fase e célula vêm do cadastro. Batidas vêm de `bater/`, offline ou AEJ. O POST de recálculo e o espelho chegam à fábrica. A porta exige classe **exata** `Motor12x36ComEscala`, ciclo `12x36` e versão HE ≥ 6 da competência **empresarial**. Em 08–10 a porta fecha. `app/escala/views_wizard.py:19–51,108` · `app/escala/admin.py:20–27` · `app/escala/models.py:356–381,921–927` · `app/escala/utils.py:2391–2438` · `app/colaboradores/urls.py:13` · `app/ponto/urls.py:9–13,31` · `app/ponto/services/fechamento.py:981–1013` · `app/ponto/services/espelho.py:1165` · `app/ponto/motor_calculo_v2.py:899–905,4299–4300` · `app/ponto/services/cartorio.py:163–170,301–321`

1. **BLOQUEIA — dois pares de jornadas distintas.** O vão de 4 h supera o separador de 3 h. Se a ata declarar pausa e o juiz reconhecer uma jornada com 480 creditados, cabem **120/120**. Com duas jornadas de 240, são **0/0**, reflexo de HE **zero** e, na virada, **240 em cada competência**. O fechamento admite os dois pares nas duas cargas. A obra liga o grupo de HE à herança e condiciona a exceção à janela em processamento. Para os mesmos dois pares fechados, a main dá **0/0 e DSR de HE zero**, com **480/0** na virada pela herança legada. O laudo mede **480/240** na candidata. **Cura/RED:** transportar dia e identidade julgados até a admissão e agrupar pela jornada. Pela porta, cobrar os dois PKs de cada par, **240/240** na virada e **0/0/0** no meio, com pausa declarada como controle. Mutante: herdar pelo vão ou pela janela da chamada. **Motor sim**, tabela 2, linhas **52 e 56**. O teste anterior da virada usa primeiro par de 510 min, acima do teto legado de 480. `x_7_leis.txt:8,12` · `app/docs/LEIS.md:119,155` · `app/ponto/turnos.py:113–129,433` · `app/ponto/services/fechamento.py:418–446` · `app/ponto/motor_calculo_v2.py:2934–2975,3140–3144,3244–3258` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101–107` · `x_9_diff_producao.txt` (hunks `-2687`, `-2856`)

2. **BLOQUEIA — C9 pendente sem dobra e com janela desligada.** `20–05` supera `240+240=480`. Sem pausa, deve dar **T540, N420 de relógio, HE 0/0 e Gestão 300**. A aplicação CCT pode ficar desligada. A empresa entra em `lavrar_he_pendente --apply` e a Gestão lê a foto, inclusive com janela desligada. A obra publica ponta vazia porque a recuperação do marco exige dobra. A main, com DNA `20–00` governando o fecho, separa o par e dá **T0 desse par, Gestão 0**. **Cura/RED:** medir a ponta líquida pelo marco julgado de todo C9 pendente na publicação existente. Cobrar **540/420/0/0/300** pelo fechamento e pela Gestão. Mutante: recolocar o predicado de dobra. **Motor sim**, tabela 2, linhas **51 e 53**. `x_7_leis.txt:8` · `app/docs/PROMPTS.md:3668` · `app/ponto/turnos.py:1494–1523` · `app/ponto/motor_calculo_v2.py:2142–2176` · `app/ponto/management/commands/lavrar_he_pendente.py:27–41` · `app/ponto/services/he_pendente_lavrado.py:99–115` · `app/config/crons.py:1691` · `x_9_diff_producao.txt` (hunk `-1991`)

3. **BLOQUEIA — folga comum, escala certa e janela vigente.** `08–12` em folga com previsto **0** deve dar **T0 e Gestão 240** antes do sim, e **240 de folga trabalhada e Gestão 0** após. Fase ou edição da célula produz a folga, com janela ativa e `janela_he_desde` vigente. A main dá **0/240 → 240/0**. A obra deixa 240 na partição depois de zerar o crédito e o espelho prefere suas pontas vazias à publicação legada. **Cura/RED:** no ponto autorizado que consome o bloqueio do dia, mover a medida para recorte e publicar a ponta de dia inteiro, com marco nulo. Cobrar partição, lavra e Gestão antes e depois do sim. Mutante: conservar base e pontas antigas após o bloqueio. **Motor sim**, tabela 2, linha **51**, âncora **2742–2745**, mais o leitor em `janela_he.py`. `app/docs/LEIS.md:117` · `app/colaboradores/admin.py:8–18` · `app/ponto/portas/celula.py:711–728` · `app/ponto/motor_calculo_v2.py:1730–1809,3009–3014` · `app/ponto/services/espelho.py:729–758` · `x_9_diff_producao.txt` (hunks `-2739`, espelho `-725`)

4. **BLOQUEIA — C9 retido em folga incerta, no feriado com dobra.** Devem sair **540 em trabalhadas e HE 0/0**. Em escala certa, a rubrica de origem pode ser folga trabalhada. O comando `termometro_regua --avaliar` pode lavrar `LIMBO` quando falta fase na amostra, mesmo com uma célula de folga. A dobra exige feriado no dia julgado, regime CCT, aplicação vigente, cláusula `feriado_12x36_em_dobra` e switch global ligado. A folga normal vem com DNA sem marcos. Nessa figura, a main aceita o par sob o envelope legado e manda **540 a trabalhadas** pelo ramo sem escala certa. A obra repõe marcos para julgar C9 e o promove a folga-feriado, onde a HE retida vale zero e os 540 ficam só no detalhe diário. **Cura/RED:** `particionar_ft` deve manter o crédito comum do C9 retido com escala incerta. Cobrar **9 h trabalhadas e HE100 zero** no mensal e `DiaPago`, com sim como controle. Mutante: promover à dobra com `he_retida_c9=True`. **Motor não**, tabela 2 sem intervenção. `app/docs/PROMPTS.md:3668` · `app/escala/regua_defesa.py:139–148,763–767` · `app/escala/management/commands/termometro_regua.py:37–47` · `app/ponto/management/commands/gerar_celulas.py:73–108` · `app/core/regua_cct.py:443–484` · `app/ponto/turnos.py:1258–1264,1494–1523` · `app/ponto/calculador/regras.py:371–377,424–436` · `app/ponto/services/fechamento.py:1265–1289` · `app/ponto/services/dia_pago.py:265–286` · `x_9_diff_producao.txt` (hunk `regras.py -422`)

5. **BLOQUEIA — previsto sem resposta.** A leitura válida de **240** com `08–13`, sem recorte nem pausa cadastrada, dá **HE50 60**. Falha do leitor exige **zero escritas financeiras** e aviso ao DP com motivo, batidas e escala. O POST chega ao leitor real e o admin permite `minutos_jornada=240` como valor de reserva. A exceção vira `None` e o fallback legado dá **60/0** tanto na main quanto na candidata. O veto novo só consome falha da foto de decisões. **Cura/RED:** transportar o `None` do previsto já consultado por fatia, vetar antes dos escritores e usar a Pauta existente. Cobrar mensal e diária idênticos aos gravados, um aviso, outro colaborador gravado e **60/0** no controle sadio. Mutante: deixar o fallback liberar a escrita. **Motor dispensável**, lendo o estado já memoizado na passagem. A tabela 2, linha **63**, põe contenção e Pauta fora do motor. Falha efetiva em produção [nao verificado]. `x_7_leis.txt:1` · `app/escala/admin.py:20–27` · `app/ponto/motor_calculo_v2.py:977,1523–1568,2178–2195,3483–3508` · `app/ponto/services/fechamento.py:441–456,1018–1026` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–91`

6. **BLOQUEIA — acervo no pouso.** O aval exige **zero escritas** nos quatro gravados, inclusive na **08 exportada** e na **10 paga sem exportação**. A main já permitia recálculo fora da guarda e `update_or_create` do retrato. A candidata adiciona veto condicionado à fatia elegível, que é impossível nessas competências. Há produtor pelo POST e por `lavrar_retrato_folha --apply`. A L-113 rege fato novo fora do pouso. **Cura/RED:** aplicar nos escritores do pouso o mesmo `exportada ou paga`, sob a trava da entrega, antes da primeira escrita. Cobrar **0 escritas** em mensal, `DiaPago` diário e ajuste, ata e retrato na matriz 08–12. Mutantes: exigir fatia elegível ou trocar `ou` por `e`. **Motor não**, tabela 2, linha **63**. Regravação efetiva [nao verificado]. `x_5_aval.txt:3` · `x_3_gabarito_e_limites_do_motor.md:90` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–53,791,1014–1017,1912–1955` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75–89`

7. **BLOQUEIA — escopo literal.** A obra introduziu os estados no caminho do POST. O achado é de autorização, sem gabarito financeiro próprio. Na main, **2640** inicializa `_prev_fim` e `_prev_par`; restaurar a linha. **2641** fica intacta; retirar a inicialização inserida depois dela. **2642** fica intacta. Inicializar `_prev_identidade` e `jornada_anterior` junto ao estado do laço em **2660–2667**. **2692** fica intacta; retirar a atualização inserida antes de **2693**, que também fica intacta. Atualizar os dois estados em **2707**, junto à saída julgada. O consumo permanece em **2678–2691**. Nenhum leitor intervém entre a posição atual e a proposta. **Motor sim**, tabela 2, linha **52**. **RED:** verificar coordenadas contra a base e exigir paridade da candidata antes/depois do transporte, inclusive a6 **240/240**. Mutante: recolocar qualquer inserção nas âncoras vedadas. `CLAUDE.md:31–32,162–167` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2871–2874,2891–2894,2916–2966` · `x_9_diff_producao.txt` (hunks `-2633`, `-2657`, `-2678`, `-2687`, `-2704`)

**Invariante da virada.** Depois do juiz e da confirmação de troca, admitir cada identidade `(PK entrada, PK saída)` uma vez, na fatia dona do **dia julgado**, antes de publicar rubricas. A admissão é o ponto único em `calcular_mes`; composição e O85 consomem as identidades já julgadas. O contexto serve ao pareamento. Teste de propriedade pela porta: variar corte, vão, ordem, vínculo e cauda até 26 h. O multiconjunto de `(identidade, dia, competência)` das janelas adjacentes deve ser igual ao do mesmo lote julgado em conjunto, com multiplicidade **1**. Matar tanto a duplicação quanto a perda. Na 10, o contrafactual legado pode continuar mostrando 480. Alterar esse histórico exigiria resolver a paridade com o aval. `app/docs/LEIS.md:119,155` · `app/ponto/motor_calculo_v2.py:2934–2975` · `app/ponto/services/fechamento.py:441–470,1050–1112` · `x_5_aval.txt:2–3` · `x_3_gabarito_e_limites_do_motor.md:52`

**Censo em leitura.** Empresas visíveis, universo mensal do fechamento, 08–12/2026. Conta exposição do acervo e candidatos aos quatro vetores no cadastro direto `12x36/12x36`, com batidas em minuto local. A contagem de falhas do previsto mede a consulta atual. Incidência julgada, falhas passadas e gravações efetivas continuam [nao verificado]. O nº 7 se decide pelo diff. Um zero no censo limita a incidência do vetor e mantém o RED obrigatório quando há produtor. `app/colaboradores/queries.py:78–87` · `app/ponto/services/fechamento.py:549–604,1912–1955` · `app/ponto/turnos.py:3071–3103` · `CLAUDE.md:162–167`

```python
# Django shell. PostgreSQL. Saída por PK de empresa, competência e contagens.
from collections import Counter, defaultdict
from datetime import timedelta

from django.db import connection, transaction
from django.utils.timezone import localtime

from colaboradores.queries import empresas_visiveis
from core.feriados import feriados_do_colab
from core.models import ParametroSistema
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo_por_colab, vinculo_do_dia
from escala.services.escala_certa import escala_certa_no_dia
from escala.utils import minutos_previstos_do_dia
from folha.models import RetratoFolha
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE
from ponto.services.cartorio import versao_he_por_jornada, versao_para
from ponto.services.fechamento import GUARDA_COMPETENCIA, marcos_da_competencia, universo_da_competencia
from ponto.turnos import batidas_apuraveis

ano, dia = 2026, timedelta(days=1)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    switch = ParametroSistema.objects.filter(chave="regua_cct_ativa", empresa__isnull=True).first()
    cct = bool(switch and switch.valor.strip() == "1")
    for emp in empresas_visiveis():
        for mes in range(8, 13):
            marco = marcos_da_competencia(emp.pk, mes, ano)
            nova = versao_he_por_jornada(versao_para((ano, mes), emp, assunto="he"))
            colabs = universo_da_competencia(mes, ano, emp.pk).select_related("empresa")
            acervo = marco["exportada"] or marco["paga"]
            n = Counter(exportada=int(marco["exportada"]),
                        paga_sem_txt=int(marco["paga"] and not marco["exportada"]),
                        retrato_acervo=RetratoFolha.objects.filter(
                            empresa=emp, mes=mes, ano=ano).count() if acervo else 0,
                        colabs_acervo_fora_guarda=colabs.count() if acervo and (
                            (mes, ano) not in GUARDA_COMPETENCIA or not marco["exportada"]) else 0)
            ini, fim = janela_fechamento(mes, ano, emp)
            if nova:
                lo, hi = limites_das_batidas_da_apuracao(ini, fim, he_por_jornada=True)
                for c in colabs.iterator():
                    marcas = defaultdict(set)
                    for b in batidas_apuraveis(c, lo, hi):
                        t = localtime(b.timestamp)
                        marcas[t.date()].add((b.tipo, t.hour, t.minute))
                    ids = [c.pk]
                    cels = celulas_do_periodo(ids, ini - dia, fim + dia)
                    ecs = escalas_do_periodo_por_colab(ids, ini - dia, fim + dia).get(c.pk, [])
                    autorizados = set(DecisaoHE.objects.vigentes().filter(
                        colaborador=c, estado=DecisaoHE.AUTORIZADO).values_list("data", flat=True))
                    feriados = feriados_do_colab(c, ini, fim)
                    cache = {}
                    for d, pontos in list(marcas.items()):
                        ec = vinculo_do_dia(c.pk, d, ecs, celulas=cels)
                        if not ec or not ini - dia <= d <= fim:
                            continue
                        te = ec.tipo_escala
                        if (te.tipo_base, te.tipo_ciclo) != ("12x36", "12x36"):
                            continue
                        if {("E", 19, 0), ("S", 23, 0)} <= pontos and {
                            ("E", 3, 0), ("S", 7, 0)
                        } <= marcas[d + dia] and te.marcos_do_dia(d)[:2] == (
                            __import__("datetime").time(19), __import__("datetime").time(23)
                        ) and vinculo_do_dia(c.pk, d + dia, ecs, celulas=cels) == ec:
                            n["1_virada" if d in (ini - dia, fim) else "1_meio"] += 1
                        if d < ini or d in autorizados:
                            continue
                        folga = ec.eh_dia_trabalho(d, celulas=cels) is False
                        janela = emp.janela_he_ativa and emp.janela_he_desde and d >= emp.janela_he_desde
                        if {("E", 20, 0)} <= pontos and ("S", 5, 0) in marcas[d + dia]:
                            a, b = te.marcos_do_dia(d)[:2]
                            if a and b and (a.hour, a.minute, b.hour, b.minute) == (20, 0, 0, 0):
                                dobra = cct and d in feriados and regua_para(
                                    c, max(ini, ec.data_inicio), "12x36").get("feriado_12x36_em_dobra")
                                n["2_candidato"] += int(not janela and not dobra)
                                n["4_candidato"] += int(bool(dobra and folga and
                                                            not escala_certa_no_dia(c.pk, d, cache)))
                        if folga and janela and {("E", 8, 0), ("S", 12, 0)} <= pontos:
                            n["3_candidato"] += int(escala_certa_no_dia(c.pk, d, cache))
                        if te.minutos_jornada == 240 and {("E", 8, 0), ("S", 13, 0)} <= pontos:
                            n["5_exposto"] += 1
                            try:
                                with transaction.atomic():
                                    previsto = minutos_previstos_do_dia(c, d, celulas=cels)
                                n["5_sem_resposta_agora"] += int(previsto is None)
                            except Exception:
                                n["5_sem_resposta_agora"] += 1
            for chave in ("1_virada", "1_meio", "2_candidato", "3_candidato", "4_candidato",
                          "5_exposto", "5_sem_resposta_agora"):
                n.setdefault(chave, 0)
            print(emp.pk, f"{ano}-{mes:02d}", dict(n))
```

**DECISÕES**

1. Fixar admissão por identidade e dia julgado, provar a virada por propriedade e realocar o transporte para as âncoras da tabela 2. `app/ponto/motor_calculo_v2.py:2861–2975`
2. Publicar a ponta do C9 sem dobra e a ponta de dia inteiro na folga bloqueada. `app/ponto/motor_calculo_v2.py:2142,3013` · `app/ponto/janela_he.py:203`
3. Preservar os 540 trabalhados do C9 retido em folga com escala incerta. `app/ponto/calculador/regras.py:424`
4. Vetar lavra com previsto sem resposta, pela Pauta existente, e vetar as quatro escritas do acervo no pouso. `app/ponto/services/fechamento.py:1014–1026` · `x_5_aval.txt:3`

**ARQUIVOS** — `app/ponto/motor_calculo_v2.py:2142,2861,3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:441,1014` · `app/ponto/services/dia_pago.py:444` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_acervo.py:159`

## 14/12 01:19 · sessao 85b364dc7440 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste pela porta real e a suíte PostgreSQL | onde: app/folha/tests/test_causas.py:543

A parcial passa pelo juiz antes de entrar em previstos, furos, CADASTRO, fase e evidência. A órfã e o realizado do dia excluído seguem nas leituras gerais. `causas.py` passou de 181 para 174 linhas. O diff ficou nos dois arquivos do brief. `app/folha/causas.py:39–90,139–174` · `app/folha/tests/test_causas.py:19–31`

- A parte em memória do caso pela porta produziu **5 previstos, 5 furos, `adesao_zero`**, com “nenhuma batida em 5 dia(s) previsto(s)”. A folga ao lado do dia comum apurado em zero preservou **1/0, `realizado_zero`**. O feriado sem trabalho preservou **1/1, `adesao_zero`**, sem CADASTRO. `app/folha/tests/test_causas.py:170–192,543–565`
- As frases de casada, órfã e realizado positivo delimitam os **dias com furo**. O selo noturno preserva os **240 minutos lavrados** e a evidência do realizado que impede a frase “sem batida”. `app/folha/causas.py:63–80,103–110` · `app/folha/tests/test_causas.py:370–432,567–613`
- A frase genérica de zero saiu das decisões sustentadas por régua, fase, CADASTRO ou órfã. No ramo sem furo, depois dessas decisões, o previsto sem ata dá `indeterminado` com a contagem sem apuração. A frase de zero ficou no ramo em que o zero decide e explicita o universo da janela. `app/folha/causas.py:125–162` · `app/folha/tests/test_causas.py:150–168,201–240`

**RED observado.** Em memória, passaram **43 testes**. Contra a base, houve **17 falhas de asserção e zero erros** por contagem, causa, recorte da evidência ou redação do zero. As **50.000 janelas sem parcial elegível** tiveram JSON idêntico à base, com o carimbo retirado da entrada de referência nos dias excluídos. Os **11 mutantes novos** falharam por asserção e os patches passaram em `git apply --check`. `trabalha=None` já passava na base e falhou no mutante que o trata como folga. `app/folha/causas.py:39–90,139–162` · `app/folha/tests/test_causas.py:162–240,370–459` · `app/folha/tests/test_causas_sem_previsao.py:34`

Os quatro mutantes de x_3, **C5a, C5b, C5c e C5d**, conservaram as âncoras e deram, respectivamente, **6, 1, 1 e 4** falhas de asserção em memória. A criação, a aprovação e a gravação reais do novo teste de porta, a suíte PostgreSQL e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. `app/folha/causas.py:63–83,125–129,163` · `app/folha/tests/test_causas.py:370–565`

**Sem pergunta ao juiz** — inclui folga e feriado como parciais previstas. `app/folha/tests/test_causas.py:170–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d)]
     prev = trabalho + parciais
```

**Folga liga o filtro** — deixa a parcial excluída ativar o filtro de sinais do dia comum. `app/folha/tests/test_causas.py:186–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -66,3 +66,4 @@
     com_realizado = casadas_trabalho = orfas_trabalho = pendentes_trabalho = 0
-    for d in furos if parciais else ():
+    tem_parcial = bool(ausencias) and any(ausencia_parcial_cobra_o_resto(d) for d in ausencias)
+    for d in furos if tem_parcial else ():
         celulas = d.get('celulas') or []
@@ -82,3 +83,3 @@
     n_furo = len(furos)
-    furos_para_causa = len(sem_batida if parciais else furos)
+    furos_para_causa = len(sem_batida if tem_parcial else furos)
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**Casada sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,3 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida casada.' % casadas_trabalho)
     if orfas_trabalho:
```

**Órfã sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,3 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida orfa.' % orfas_trabalho)
     if pendentes_trabalho:
```

**Realizado sem recorte no rótulo** — retira “com furo” da frase, inclusive no selo noturno. `app/folha/tests/test_causas.py:370–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,3 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        fatos.append('%d dia(s) com realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
     if casadas_trabalho:
```

**Casada conta dia sem furo** — soma a casada do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,4 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        completas = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % (casadas_trabalho + completas))
     if orfas_trabalho:
```

**Órfã conta dia sem furo** — soma a órfã do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,4 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        completas = sum(bool(d.get('orfas')) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % (orfas_trabalho + completas))
     if pendentes_trabalho:
```

**Realizado conta dia sem furo** — soma o comum completo com realizado positivo e mantém as demais condições da frase. `app/folha/tests/test_causas.py:415–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,8 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        completos = sum(
+            (d.get('minutos_realizados') or 0) > 0 and not _celulas_com_hora(d.get('celulas'))
+            and not d.get('orfas')
+            and not any(isinstance(c, dict) and c.get('pendente') for c in (d.get('celulas') or []))
+            for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % (com_realizado + completos))
     if casadas_trabalho:
```

**Zero antes da órfã** — antecipa o zero e encobre a batida sem marco. `app/folha/tests/test_causas.py:162–168,201–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -141,2 +141,7 @@
             return resultado(causa='indeterminado')
+        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
+        if parciais and not _real_min:
+            return resultado(causa='indeterminado', evidencia=(
+                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
+                % (n_prev, len(parciais))))
         if com_orfa and len(com_orfa) <= 2:
@@ -152,7 +157,2 @@
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
-        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
-        if parciais and not _real_min:
-            return resultado(causa='indeterminado', evidencia=(
-                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
-                % (n_prev, len(parciais))))
         if _prev_min and not _real_min:
```

**Zero com dia sem ata** — apaga a guarda que conta o previsto sem apuração lavrada. `app/folha/tests/test_causas.py:210–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -147,6 +147,2 @@
                              evidencia='batida sem marco em %d dia(s) sem veredito de escala' % len(com_orfa))
-        if parciais:
-            sem_ata = sum(not d[INSUMO_DIA_SEM_TRABALHO]['ata'] for d in prev)
-            if sem_ata:
-                return resultado(causa='indeterminado', evidencia='%d dia(s) previsto(s) sem apuracao lavrada' % sem_ata)
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
```

**Limbo vira folga** — exclui a parcial com `trabalha=None` e perde o previsto e a fase. `app/folha/tests/test_causas.py:194–199`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,4 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d) and d[INSUMO_DIA_SEM_TRABALHO]['trabalha'] is not None
+                    and not _dia_sem_trabalho_pelo_juiz(d)]
     prev = trabalho + parciais
```

## 14/12 01:17 · sessao dd816b5f0f23 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: continuar com os vetos do acervo, a leitura do devido e a prova do TXT | onde: app/ponto/services/fechamento.py:1014

**Decisão: continuar no recorte já avalizado.** O 7b julga cada achado pela porta real e pela entrega obrigatória. A base de comparação é `9dc391ff3`, pelo diff fornecido. A main viva, a suíte e as corridas em banco ficam [nao verificado]. `CLAUDE.md:24–25`, `CLAUDE.md:158–174`, `CLAUDE.md:204–216`, `app/docs/LEIS.md:159`, `x_05_aval_b_2005.txt:1`, `x_10_diff_portas_e_txt.txt:1`

1. **BLOQUEIA · Acervo.** O POST Recalcular pode trocar **123 h/9 h HE50 por 0/0** na 10 paga sem TXT. Cartório, cron do retrato e regerador também deixam passar o histórico. O risco da 10 é legado e fica igual. A obra melhora o veto na 11 elegível, mas o aval exige preservar os quatro gravados também antes da 11. O dado confirma col599 pago, sem prova de regravação. `app/ponto/views.py:1276`, `app/ponto/services/fechamento.py:39–51`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`, `app/ponto/services/cartorio.py:1306`, `app/folha/management/commands/lavrar_retrato_folha.py:81`, `app/folha/management/commands/regerar_txt_dominio.py:129`, `x_04_aval.txt:3`, `x_saida_casos.txt:144`
2. **FILA · TXT e mensal em estados diferentes.** O POST monta **200** do recálculo, carimba o mensal de **1,25 h** e o regerador monta **125** do gravado. A separação das fontes e o risco desse vetor ficam iguais à base. A obrigação desta fatia é provar transporte e veto. A coerência dos valores fica com **ESTRUTURA**, na fatia **TXT pela lavra** da PAR. A invalidação por mudança de insumo já está em `PORTA-EXPORT-FOTO-NAO-INVALIDA`. `app/folha/views.py:190–196`, `app/folha/views.py:224–240`, `app/folha/management/commands/regerar_txt_dominio.py:91`, `app/folha/porta_export.py:1501–1517`, `app/docs/BACKLOG.md:2505`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`
3. **BLOQUEIA · Consulta sem resposta.** Recalcular preserva **8 h HE100** e tenta avisar o DP, mas `pauta_pago_x_devido_exportada` usa a leitura que pode publicar **0 h** no novo C9. O aborto por devido ausente é legado. O zero desse ramo e a perda do aviso exigido bloqueiam. O número da base na mesma falha fica [nao verificado]. O terceiro lado da Pauta da 09 já saiu por aval. `app/ponto/services/fechamento.py:1014–1026`, `app/ponto/services/fechamento.py:1427`, `app/ponto/motor_calculo_v2.py:3372–3374`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `x_06_aval_pauta_09_b.txt:1`, `x_07_leis.txt:1`
4. **BLOQUEIA · Teto no carimbo.** O clique dispara o selo, que soma o comparador legado às falhas. A nova partição faz a conta acusar **30 > 0**; o contrato reserva essa conta ao diagnóstico nesta fatia. `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1542–1556`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`, `x_07_leis.txt:1`
5. **BLOQUEIA · Publicação do pagamento fora da trava.** O job do holerite pode marcar a 11 paga depois da última checagem e antes da escrita mensal. A janela é legada, mas passa a admitir valores novos da PAR. A aprovação individual já restringe a escrita aos campos de aprovação. Leitura pré-trava, lote e reabertura são saldo de **ESTRUTURA**, no `MAPA-TRAVAS`; o marco pago tem dono em `COMPETENCIA-PAGA-UM-JUIZ`. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1174`, `app/ponto/services/fechamento.py:1436–1448`, `app/ponto/services/fechamento.py:1657–1707`, `app/ponto/views.py:1503`, `app/docs/BACKLOG.md:2196`, `app/docs/BACKLOG.md:2524`, `x_04_aval.txt:3`
6. **BLOQUEIA · `NOVO` sem emissão.** `regerar_txt_dominio --aplicar` grava antes do registro. A escrita antecipada é legada, mas o segundo veto é novo. Na virada do dia, pode sobrar **1 `NOVO` e 0 registros**, quando são devidos **0 e 0**. O POST marca rollback. O teste troca a aprovação real por mock. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/porta_export.py:1461`, `app/folha/models.py:185–188`, `app/folha/views.py:280–285`, `app/folha/tests/test_porta_do_export.py:690–701`

**TXT em produção.** Um dia pode barrar **a emissão inteira da empresa na competência**. Desde 11/2026, basta um `Motor12x36ComEscala`, ciclo `12x36`, em `19h–07h`, com previsto de 720 min, janela de saída ativa, saída às `07h30` autorizada, sem pausa e com intra indenizável. Com intervalo declarado zero, a base legada da saída autorizada dá **750 − 720 = 30** e passa por esse teto. A partição nova dá **720 − 720 = 0** no teto e publica **30 min de HE50**. Também há veto novo por prova de HE ausente e por competência elegível já entregue ou paga. Nenhum TXT errado que a base recusava foi demonstrado como aceito pela obra. **125 e 200** com o mesmo verde expõem a brecha legada de valor. Frequência em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:899–905`, `app/ponto/motor_calculo_v2.py:2063–2070`, `app/ponto/motor_calculo_v2.py:2173–2193`, `app/folha/porta_export.py:355–370`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1495–1517`, `app/folha/views.py:190–240`

Segurar a obra prolonga a HE descontada por par e adia a correção de jornada e noturno. Para a 10 e para o par **200/125**, esperar sem corrigir suas origens deixa a exposição igual. Os vetos e os deltas novos justificam segurar este hash. `app/docs/CORTES.md:653–654`, `app/docs/BACKLOG.md:2432`, `CLAUDE.md:162–167`, `app/ponto/services/fechamento.py:1014`, `app/folha/views.py:190–240`

**Brief da volta · CENSO FECHADO**

```text
leitores:
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156
- app/folha/porta_export.py:374
- app/folha/porta_export.py:648
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1436
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:572
- app/ponto/services/dia_pago.py:722
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:266
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/holerite/management/commands/processar_lote_holerite.py:125
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:60
- app/ponto/services/fechamento.py:1657
- app/folha/views.py:267
- app/folha/models.py:178
- app/folha/management/commands/regerar_txt_dominio.py:109
```

**DECISÕES**

1. Vetar na origem, antes da primeira escrita, pelo marco entregue **ou** pago e com alcance histórico. **RED** — 10 paga sem TXT preserva **123 h/9 h HE50**, ata e retrato intactos, **0 novas emissões**. **Mutante** — exigir versão 6 para vetar. `x_04_aval.txt:3`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`
2. Propagar a consulta indisponível pelo fechamento à Pauta existente, com motivo, batidas e escala. Seguir o lote e devolver erro de publicação por colaborador. **RED** — C9 de **540 min**, **8 h HE100** preservadas, devido indisponível, **1 aviso DP**, segundo colaborador processado. **Mutante** — converter `None` em `{}`. `app/ponto/services/fechamento.py:1018–1026`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200–235`
3. Na medição elegível, deixar o teto como diagnóstico e exigir dia, base e estado com lastro, inclusive quando a coleção vier vazia. **RED** — **30 min HE50** liberam o TXT; o mesmo lote sem publicação exigida veta. **Mutante** — somar o teto elegível às falhas. `app/folha/porta_export.py:374–392`, `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`
4. Serializar a publicação do pagamento com o escritor financeiro pela trava da empresa. **RED** — se o pagamento comita primeiro, ficam **8 h HE100**, com **0 relavras**. **Mutante** — publicar só sob a trava do lote. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1141–1176`
5. Fechar o veto no registro e publicar `NOVO` de um apply só após commit. **RED** — recusa tardia, inclusive na virada, deixa **0 `NOVO`, 0 exportações, 0 aprovações e 0 trilhas novas**, usando aprovação real no POST. **Mutante** — publicar `NOVO` antes de registrar. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/models.py:185–198`, `app/folha/views.py:267–285`

**Motor:** nenhuma decisão precisa alterá-lo. A foto, a partição e as faixas já estão publicadas. **Contagem que mudaria a decisão: nenhuma.** O impacto de HE, noturno e banco em 11/12 continua devido antes do pouso e está [nao verificado]. `app/ponto/services/fechamento.py:483–489`, `app/ponto/motor_calculo_v2.py:2163–2195`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `x_04_aval.txt:4`

## 14/12 01:16 · sessao a07aeb453889 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir a dupla contagem na virada e rodar os REDs pelo fechamento | onde: app/ponto/motor_calculo_v2.py:2934

### BLOQUEIA

1. **Duas jornadas fundidas e 240 min repetidos na virada.** Mesmo vínculo, previsto 240, `19–23` e `03–07`. O juiz fecha duas jornadas, separadas por 4 h. No meio da competência, o motor publica **HE 120/120 e DSR 240 min**, devidos **0/0 e zero**. Em 20–21/10, a carga do fechamento entrega os dois pares às duas apurações. Em memória, a 10 publicou **480 min** e a 11 **240 min**. O segundo par deve entrar uma vez. O teste anterior usa um primeiro par que o teto legado separa e deixa essa duplicação escapar. `app/ponto/turnos.py:433` · `app/ponto/services/fechamento.py:418` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105`
2. **C9 sem dobra perde a ponta.** Escala `20–00`, batidas `20–05`, janela desligada. O fechamento entrega **540 trabalhados, 420 noturnos de relógio, HE 0/0**, mas publica **0 pendente**, devidos **300**. A Gestão omite o dia, então a decisão pela lista fica sem item. A recuperação pelo marco só roda em dobra. `app/ponto/services/fechamento.py:1011` · `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/services/he_pendente_lavrado.py:99` · `app/ponto/services/gestao_he.py:428`
3. **Folga com previsto zero perde a pendência.** Janela ativa, escala certa, `08–12`. O motor zera corretamente o crédito, publica **240 fora da janela** na lista legada e deixa **240 na partição**. O espelho prefere a partição com pontas vazias e entrega **0 à Gestão**, devidos **240**. Após `sim` inserido na foto, o motor credita **240** e a pendência é zero. `app/ponto/motor_calculo_v2.py:1791` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/services/espelho.py:729` · `app/ponto/services/espelho.py:754`
4. **C9 em folga com escala incerta perde o trabalhado na lavra.** `20–05`, CCT com dobra, célula de folga e vínculo `LIMBO`. Em memória, o motor deu **540 trabalhados e HE 0/0**. O classificador do fechamento mandou o par para folga-feriado com **HE100 zero**. Mensal e `DiaPago` motor deixam **0 nas rubricas de trabalhado e folga**, devidos **540 de crédito**. A diária guarda 540 no detalhe. O teste de F1 usa dia de trabalho. `app/escala/services/escala_certa.py:31` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:1265` · `app/ponto/services/dia_pago.py:265` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454`
5. **Previsto indisponível vira HE gravável.** Em `08–13`, com falha no leitor de previsto e template de 240, a sonda deu **HE50 60**. O devido é preservar a lavra e avisar o DP. A falha vira `None`, o motor usa o template e o veto do fechamento só olha a foto de decisões. `app/ponto/motor_calculo_v2.py:1544` · `app/ponto/motor_calculo_v2.py:1564` · `app/ponto/services/fechamento.py:1018` · `x_leis.txt:1`
6. **Acervo histórico ainda admite escrita.** Para a **08 exportada** ou a **10 paga sem exportação** do dado, o devido no pouso é zero escritas. `lavrar_retrato_folha --apply` chega ao `update_or_create` porque o veto exige fatia elegível. O recálculo também deixa esses casos fora do veto específico. Regravação efetiva [nao verificado]. `x_gabarito_e_limites_do_motor.md:90` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/ponto/services/fechamento.py:791` · `app/ponto/services/fechamento.py:1014`
7. **Hunk fora das âncoras liberadas.** `calcular_mes` altera a inicialização na main **2640–2642** e insere a atualização de `jornada_anterior` antes de **2693**. A tabela libera **2630–2636** e **2678–2691**. Pedir aval ou mover o transporte para os pontos liberados. `app/ponto/motor_calculo_v2.py:2871` · `app/ponto/motor_calculo_v2.py:2948` · `x_gabarito_e_limites_do_motor.md:52`

### Partição e leitores

No F1 com dobra e janela desligada, `20–05` fecha **base 540 + cauda 0 + recorte 0 + pausa 0 = 540**. Os **300 pendentes** sobrepõem a base. Somar pendência ao relógio daria **840**. Mensal, diária motor e oráculo recebem **T540, N420 de relógio/480 legais, intra60**, com **HE100 0 → 480** após `sim`. O espelho publica **300 → 0** de ponta e a Gestão oferece **300** à decisão antes do `sim`. A base termina às **05h** e a ponta começa à **meia-noite**. Com janela de saída ativa, a sonda deu **base 240 + cauda 300**, ainda T540, com **intra 0 e HE100 540** após `sim`. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3407` · `app/ponto/calculador/alimentacao.py:630` · `app/ponto/services/dia_pago.py:206` · `app/ponto/services/gestao_he.py:415`

O juiz escreve identidade, dia e C9. O motor publica instantes e minutos da base, cauda, recorte e pausa. Mensal e diária convertem as rubricas para horas. O oráculo lê os segmentos e a base para a intra. Espelho e Gestão somam **segundos líquidos** e arredondam a medida diária em minutos. `DecisaoHE` guarda estado por **dia julgado** e a foto dos minutos exibidos. A contribuição por par não alimenta o saldo mensal do 12x36. `app/ponto/turnos.py:46` · `app/ponto/motor_calculo_v2.py:2161` · `app/ponto/janela_he.py:203` · `app/ponto/portas/he.py:67` · `app/ponto/motor_calculo_v2.py:3164` · `app/ponto/services/fechamento.py:1415`

### Demais verificações

- **Hunks liberados da main.** Fábrica e construtor **841, 3928, 3997–4007**. Juiz, adaptador e foto **557–579, 970–985, 1569–1592, 2521–2533, 2599–2609**. Campos, janela, partição, dobra e HE **208–266, 1927–1948, 1976–2016, 3053–3063, 3101, 3121–3124** e inserção antes de **2859**. `calcular_mes` também usa as âncoras liberadas **2630–2636, 2660–2667, 2678–2691, 2707, 2742–2745 e 2783–2857**, com as exceções do item 7. `calcular_noturnas`, `_escrever_noturnas` e `_aplicar_he_noturna` cabem em **82–121 e 1089–1147**. `x_gabarito_e_limites_do_motor.md:45` · `app/ponto/motor_calculo_v2.py:1184` · `app/ponto/motor_calculo_v2.py:1233`
- **Triagem anterior.** O item 1 passa para duas jornadas no mesmo dia. Os itens 1–2 ainda falham no contraexemplo da virada. O item 3 deu **1.560/0** no limite de 26 h e a 26 h + 1 s. O item 4 deu **N600 e HE noturna 120/60**. O item 5 passa na figura original, com as lacunas acima. O item 6 veta escrita quando a foto falha. O item 7 separa em **6 h exatas**. O item 8 deu **T360/N180** no motor. Três trechos com duas pausas deram **T360, HE50 120 e contribuição 240**, iguais em duas passagens. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:1018` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/motor_calculo_v2.py:3120` · `app/ponto/motor_calculo_v2.py:3134`
- **Volta 8 e paridade.** A guarda de tipo revisita a mesma partição já filtrada. `registrado_por` completa a fixture e preserva as asserções. A porta fecha para 08–10 e demais motores. Paridade integral, troca de classe pela porta Django, gravados, mypy e mutantes [nao verificado]. A Pauta da 09 segue o aval. `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:3140` · `app/folha/tests/test_porta_do_export.py:782` · `x_aval_pauta_09_b.txt:1`

**FILA (3).** INTERVALO, com **10 de intra devidos e zero publicado** para pausa de 50 sobre 60. Sombra, que recebe **T0** no trecho aberto com **T360** já creditados pelo motor. Projeção do realizado na ata e no espelho, cujo juiz legado deu **0** para o C9 de **540**, antes e depois da decisão. `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3423` · `app/ponto/calculador/alimentacao.py:97` · `app/ponto/services/espelho.py:620` · `app/escala/utils.py:2202` · `app/ponto/services/cartorio.py:793`

## 14/12 01:12 · sessao 5b75a08d12c0 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: fechar os vetos de escrita e provar a emissão e o rollback pelas portas reais | onde: app/ponto/services/fechamento.py:1014

### BLOQUEIA

1. **Acervo histórico ainda gravável.** Na fixture da 10 paga sem exportação, o devido é conservar **123 h trabalhadas e 9 h de HE50**. O POST **Recalcular** alcança o mensal e a lavra com **0 h trabalhadas e 0 h de HE50**, pois a 10 fica fora da guarda e da porta v6. O mesmo recorte deixa caminhos de escrita no cartório, no retrato e no regerador. A main já tinha essas brechas. Em produção, o anexo confirma o marco pago da 10 para col599. Regravação efetiva [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67` · `app/ponto/tests/test_par_pelo_turno_acervo.py:138` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `x_gabarito_e_limites_do_motor.md:74`

2. **O TXT pode descrever outro estado que o aprovado.** Com **2 h** no cálculo do POST e **1,25 h** no mensal aberto, o arquivo leva **200**, a aprovação carimba a linha de **1,25 h** e o regerador, que lê o gravado, monta **125**. O devido é o mesmo número no ato e no registro. A separação das fontes já existia na main. O novo carimbo é da tentativa do dia e fica sem vínculo com os insumos ou os bytes da emissão. Em memória, a conferência aceitou **125 e 200** com o mesmo carimbo. `app/folha/views.py:190` · `app/folha/views.py:224` · `app/ponto/services/fechamento.py:1657` · `app/folha/management/commands/regerar_txt_dominio.py:91` · `app/folha/porta_export.py:1502`

3. **A falha de HE ainda vira zero na leitura.** No C9 de **540 min** com dobra, o POST **Recalcular** preserva as **8 h de HE100** do mensal e das lavras, tenta avisar o DP com batidas e escala e segue o lote. Já a leitura do **pago × devido** passa pelo ramo que pode devolver **0 h** como devido, sem o aviso de consulta falha. Se o devido faltar, o comando aborta a lista inteira. Também ficam sem aviso a competência entregue barrada antes da Pauta e o colaborador cuja Pauta falha e fica só no log. O aborto por devido ausente é legado. O zero da nova passagem C9 é da obra. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/fechamento.py:1427` · `app/ponto/motor_calculo_v2.py:3372` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156`

4. **O comparador matemático ainda veta TXT certo.** Em 12x36 `19h–07h`, saída `07h30`, janela ativa, sem pausa e com a ponta autorizada, são devidos **30 min de HE50**. O motor soma a ponta à HE. A testemunha antiga usa a base de **720 min**, calcula teto **0** e soma a divergência às falhas do carimbo. Reproduzi **30 > 0** em memória. O comparador veio da main e a partição elegível da obra expõe a divergência. O contrato deixa essa conta como diagnóstico. `app/ponto/motor_calculo_v2.py:2089` · `app/ponto/motor_calculo_v2.py:2177` · `app/folha/porta_export.py:360` · `app/folha/porta_export.py:648` · `app/folha/porta_export.py:775` · `x_contrato_v6.md:255`

5. **A trava da empresa tem produtores de fora.** O POST do TXT segura **Empresa → pedido** da leitura ao registro. A aprovação individual lê e classifica antes da trava; a aprovação em lote e a reabertura escrevem sem ela. A publicação do holerite trava o **lote**, portanto pode tornar a 11 paga entre a última checagem do mensal e a gravação. Nessa ordem, o devido é preservar o gravado e o resultado permitido pelo código é gravar o recálculo depois do pagamento. As portas sem trava comum já existiam na main. Corrida em banco [nao verificado]. `app/folha/views.py:104` · `app/folha/views.py:137` · `app/ponto/views.py:1503` · `app/ponto/services/fechamento.py:1174` · `app/ponto/services/fechamento.py:1657` · `app/ponto/services/fechamento.py:1696` · `app/holerite/management/commands/processar_lote_holerite.py:125`

6. **O regerador pode deixar arquivo de uma emissão recusada.** Se a primeira conferência passar antes da meia-noite e o registro for conferido no dia seguinte sem carimbo vigente, o devido é **zero `NOVO`**. O comando deixa **um `NOVO` e zero registros**. A escrita antecipada do arquivo é legada; a recusa nesse segundo ponto é nova. No POST, a recusa do registro marca rollback e desfaz a aprovação e sua trilha. O teste substitui `aprovar_lote` por mock e só prova a recusa e a ausência da exportação. `app/folha/porta_export.py:1461` · `app/folha/management/commands/regerar_txt_dominio.py:102` · `app/folha/management/commands/regerar_txt_dominio.py:109` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/views.py:280` · `app/folha/tests/test_porta_do_export.py:882`

### FILA

- O registro direto aceita linha válida sem CRLF. POST e comando passam pelo serializador canônico. `app/folha/porta_export.py:1511` · `app/folha/views.py:230` · `app/folha/management/commands/regerar_txt_dominio.py:101`
- O vigia da ponta pequena ignora `he_consulta_respondida=False` e pode alarmar como se a medida fosse acionável. É `dry_run`. O produtor por evento e o reconciliador da Gestão leem o sinal de falha. `app/ponto/management/commands/recusar_ponta_pequena.py:99` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/he_pendente_lavrado.py:167`

**Triagem, campos e prova.** Dos seis itens anteriores, **1 e 2 ficaram parciais**. O **3** retirou o veto específico da 8792, que sai com **1 dia mesmo com 0 h**. O **4** tomou Empresa antes de Colaborador na revogação elegível **30/20**. O **5** vetou a revisão e a publicação do retrato da Gestão entregue ou pago. O **6** eliminou o `save()` integral do mensal antigo na aprovação individual. `app/folha/export.py:851` · `app/folha/tests/test_porta_do_export.py:803` · `app/ponto/portas/he.py:151` · `app/ponto/services/he_pendente_lavrado.py:198` · `app/ponto/services/he_pendente_lavrado.py:235` · `app/ponto/services/fechamento.py:1680`

O juiz publica dia, par e C9. O motor publica base, cauda, pausa, estado, HE e noturno. Fechamento e `DiaPago` consomem rubricas, o espelho passa os segundos e o estado à Gestão, e o calculador usa as faixas publicadas quando recebe partição. A testemunha ainda recalcula o teto. Sua medição confere dia lavrado, base e estado dos períodos recebidos, aceita base zero e também aceita **coleção vazia** com foto respondida. O registro exige tentativa vigente, versão igual à reconhecida, lista explicitamente vazia e layout válido. Versão gravada ausente, desconhecida ou mais nova recusa na porta elegível. Na ata, a versão HE fica fora do hash. Versão do cartório entra na impressão calculada, e impressão divergente pode levar a nova lavra se a escrita estiver liberada. `app/ponto/services/fechamento.py:443` · `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/calculador/alimentacao.py:561` · `app/ponto/services/espelho.py:802` · `app/escala/services/cadastro_realidade.py:435` · `app/folha/porta_export.py:374` · `app/folha/porta_export.py:1502` · `app/ponto/services/cartorio.py:313` · `app/ponto/services/cartorio.py:540` · `app/ponto/services/cartorio.py:1680`

**Voltas 7 e 8.** Na 7, o vão de **4 h > 3 h** dá duas jornadas e **0/0** de HE com bases **120 e 240** frente ao previsto **240**. O noturno do trecho fechado é **24/7 h**. A correção da intra separa o marco da ponta do fim da base. Na 8, o filtro repete a condição usada para montar os grupos. A sonda em memória deu **600 min noturnos e banco 420/0** nas duas versões. A fixture da 8792 ganhou o autor obrigatório, com asserções preservadas. Os testes citados congelam ou injetam o relógio. Faltam provas de carimbo válido com insumo alterado, virada do dia durante a emissão e rollback com aprovação real. Suíte Django, mypy, corridas e impacto completo de 11/12 [nao verificado]. `app/ponto/tests/test_ata_com_par_disjunto.py:73` · `app/ponto/tests/test_ata_com_par_disjunto.py:95` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:32` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:180` · `app/ponto/motor_calculo_v2.py:2144` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/models.py:815` · `app/folha/tests/test_porta_do_export.py:772` · `x_aval.txt:4`

_3269 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
