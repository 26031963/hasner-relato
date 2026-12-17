# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 16:03** · publicado em **17/12/2026 16:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 16:03 · sessao f5f8badf2d2b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | proximo: exigir as duas medições e impedir carimbo OK após vermelho | onde: bin/regua.sh:88

**BLOQUEIA**

1. **Uma medição pode sumir.** Com carimbo `OK`, retirar só a declaração do selo de publicação deixa o ensaio satisfazer `_n_vivos > 0`. A régua pode sair `JA VERDE` sem medir publicação. O teste de lista vazia retira as duas declarações juntas. `bin/regua.sh:88–128` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:168–174`
2. **O `OK` pode sobreviver ao vermelho.** Se a abertura do carimbo para escrita falhar, a régua sai com `1` e o `OK` anterior pode continuar legível. Em paralelo, uma régua cuja medição passou antes pode terminar a suite depois do vermelho da outra e sobrescrever `FALHOU` com `OK`. O pre-push pode aceitar esse carimbo. `bin/regua.sh:106–135` `bin/regua.sh:227–239` `bin/pre-push.sh:65–70`
3. **Erro no juiz do catálogo pode virar verde.** Com catálogo preenchido e erro no `grep` de `_proibidos` antes de produzir saída, `|| true` engole o erro, a contagem fica zero e `--viva` aprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:40` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–200`
4. **A medição de publicação escreve no container vivo.** A exigência de só ler falha. A coleta copia o script para `saas_core` e grava o JSON de nomes em caminho fixo, agora também nas chamadas que saem `JA VERDE`. `x_2_brief.md:19` `bin/tests/test_publicacao_sem_nome.sh:118–131` `bin/regua.sh:85–128`

**Conferido.** Sem argumento, ambos avisam que a parte viva ficou sem medição e exercitam o próprio juiz com sintéticos locais e dublês. O x_4 registra os dois verdes e os sete mutantes reprovados. `--viva` mantém o catálogo de `saas_db` e a varredura dos rastreados públicos com nomes de Juliani. Falha ou vazio na coleta barra, com a exceção do juiz acima. A ordem é espera → viva → `JA VERDE` → trava → laço. A declaração distingue rc 1 de erro e zero declarações barra. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:59–84,185–202,243–254` `bin/tests/test_publicacao_sem_nome.sh:60–106,124–184,188–220` `bin/regua.sh:70–175` `x_4_red.txt:1–24`

**FILA 1.** Conferir o lançador efetivo do pouso **[nao verificado]**. Qualquer chamada antiga sem argumento na raiz passa a julgar só a candidata. A bateria na jaula já usa esse modo, inclusive no caminho de pouso do wrapper. O pre-push consulta o carimbo e pode rodar Django. O deploy cobra sombra e reciclagem. Esses caminhos não fazem a medição viva dos dois selos. Os moldes de fatia e autocura chamam a régua e consultam o carimbo antes do push. Execução na jaula, contraprovas novas e estado de produção **[nao verificado]**. `bin/suite_impacto_host.sh:24,68` `bin/volta_intermediaria.sh:74–78` `bin/pre-push.sh:52–70,159–186` `bin/deploy.sh:144,284` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69` `app/docs/RELATO.md:8918`

## 17/12 15:59 · sessao 6324ae8e0ea3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:84

A régua agora roda o selo de espera por processo, mede os selos na raiz viva com `--viva` e só então consulta o carimbo. Com carimbo verde, sai em `JA VERDE` antes da trava e do laço. Sem carimbo, pede a trava e roda o laço depois da medição. Se um selo vivo falhar, a régua grava `FALHOU` e barra a execução mesmo com carimbo verde. [bin/regua.sh:70](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:70) [bin/regua.sh:84](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:84) [bin/regua.sh:110](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:110) [bin/regua.sh:118](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:118) [bin/regua.sh:173](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:173) [nao verificado]

Os dois selos imprimem `medicao viva: nao medida aqui; quem mede e a raiz viva, com --viva (regua e pouso)` quando chamados sem argumento. Nos dublês, renomeei `docker.log` para `docker-chamadas` para que o teste escreva em um caminho que o Git não ignora. [ensaio:202](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:202) [publicação:184](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:184) [ensaio:72](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:72) [publicação:90](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:90) [nao verificado]

Com dublês locais, o teste da régua deu rc 1 com a ordem da base e os dois selos deram rc 0 com a cura. Os sete diffs abaixo passaram por `git apply --check`, foram aplicados separadamente sobre a cura e deram rc 1 nos casos indicados. A suíte completa, a medição em produção e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [ensaio:154](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:154) [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93) [nao verificado]

### Mutantes independentes

**1. Ensaio entra na medição viva sem argumento.** Cai o caso da candidata com Docker indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [ensaio:74](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -182,5 +182,5 @@
 
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
-if [ "$modo" = viva ]; then
+if true; then
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
```

**2. Publicação entra na coleta viva sem argumento.** Cai o caso da candidata com coleta indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93)

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -112,5 +112,5 @@
 fi
 
-if [ "$modo" = viva ]; then
+if true; then
   DEST="${DEST_RELATO:-/home/ronald/hasner-relato}"
   TMP=$(mktemp -d) || exit 1
```

**3. Catálogo com `juliani_ref_x` deixa de barrar.** Cai o caso `--viva` que exige rc 1 ao encontrar esse banco. A chamada mutada devolve rc 0. [ensaio:79](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -195,5 +195,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    :
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

**4. O `HOST` literal vira `saas_db`.** Cai o caso 3 da candidata, que exige `HOST=sombra_db`. [ensaio:83](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:83)

```diff
--- a/app/config/settings/sombra.py
+++ b/app/config/settings/sombra.py
@@ -45,5 +45,5 @@
 # bin/recursos.sh), e este e o UNICO sitio onde o host do banco de ensaio mora: os
 # seis `docker run` de ensaio da casa migram por aqui, sem flag nova em nenhum.
-HOST_DO_BANCO = 'sombra_db'
+HOST_DO_BANCO = 'saas_db'
 
 DATABASES['default']['NAME'] = NOME_DO_BANCO  # noqa: F405
```

**5. O juiz perde a detecção de CPF.** Cai o caso sintético `cpf` com `cpf=False(esperado True)`. [publicação:200](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:200)

```diff
--- a/bin/nome_no_texto.py
+++ b/bin/nome_no_texto.py
@@ -220,5 +220,3 @@
             fora.append('%sTOKEN_DE_NOME (%d letras, forma %s)'
                         % (pre, len(token), 'CAIXA ALTA' if alta else 'nao-minuscula'))
-    for m in CPF.finditer(texto):
-        fora.append('%sCPF %s' % (pre, m.group(0)))
     return fora
```

**6. A régua perde a chamada com `--viva`.** Caem os casos com e sem carimbo porque faltam as duas chamadas vivas. Também caem os casos de falha viva com carimbo verde, pois a régua chega ao atalho e devolve rc 0. [ensaio:130](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:130) [ensaio:150](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:150) [ensaio:161](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:161) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -89,5 +89,5 @@
     [ -f "$_selo" ] || continue
     if grep -Fxq '# SELO_HOST_VIVA' "$_selo"; then
-      if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
+      if ! _SAIDA_SELO="$(true)"; then
         echo "REGUA VERMELHA: selo de host $(basename "$_selo") -- medicao viva falhou, suite nem rodou." [nao verificado]
         echo "$_SAIDA_SELO" | sed 's/^/   /'
```

**7. O atalho volta para depois do laço.** Cai o caso com carimbo verde. Depois das duas chamadas vivas, o dublê registra a trava e as duas chamadas da candidata antes de `JA VERDE`. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -116,18 +116,4 @@
 fi
 
-# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
-  . "$STAMP"
-  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
-    AGORA=$(date +%s)
-    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
-    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
-    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
-    echo "  resultado: $REGUA_RESUMO"
-    echo "  (use --force para rodar mesmo assim)"
-    exit 0
-  fi
-fi
-
 exec 9>"$LOCK"
 # LICAO-PGREP: a cadeia que ja segura esta trava (do cp ao deploy) exporta REGUA_TRAVA_HERDADA=1 e a regua dela [nao verificado]
@@ -179,4 +165,18 @@
   fi
 done
+
+# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
+  . "$STAMP"
+  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+    AGORA=$(date +%s)
+    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
+    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
+    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
+    echo "  resultado: $REGUA_RESUMO"
+    echo "  (use --force para rodar mesmo assim)"
+    exit 0
+  fi
+fi
 
 if ! "$(dirname "${BASH_SOURCE[0]}")/node_check.sh"; then
```

## 17/12 15:55 · sessao be8a3c88c7c8 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes no PostgreSQL de teste | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:116

O diff está pronto na cópia. `_trabalhar_o_par` limita a supressão ao ato, e a REGEN registra a chave `(empresa, colaborador, mês, ano)` a partir do retorno do escritor. A batida e a célula omitem apenas essa chave. Quando há cobrança viva, a célula mantém a fila durável e grava os pedidos restantes dentro do mesmo `atomic`. `mudou` continua decidindo a Pauta. `app/chamados/services/passivo_validado.py:527` · `app/ponto/registro_batida.py:255` · `app/ponto/portas/regen_exportada.py:282` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:1524` · `app/chamados/services/passivo_validado.py:547`

**Verificação.** Passaram 120 testes existentes sem banco. Os cinco mutantes passaram em `git apply --check`. A tentativa de rodar o teste pela porta real, antes e depois da cura, parou na importação de `django.core`. O RED na base, o resultado da cura com commit real e a morte dos mutantes seguem [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:54` · `app/chamados/tests/test_dia_batida_c1.py:33` · `app/ponto/tests/test_cadastro_futuro_c5e.py:134` · `app/ponto/tests/test_e4b_c5_sem_banco.py:123` · `app/manage.py:11`

Os sete testes usam data fixa e empresa integrada ao Domínio. R3 induz falha na leitura da grade caso a segunda lavra seja tentada. R4 fixa hashes iguais e observa o escritor real. R5 controla a leitura de cobrança para o despacho direto e cria uma cobrança viva para a rota durável. R6 desfaz o par, registra a próxima batida da mesma chave pela porta oficial e só então reaplica o lote. `app/chamados/tests/test_o317_b1_lavra_unica.py:35` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

### Chamadores na cópia

| Função | Chamadores de produção |
|---|---|
| `_trabalhar_o_par`, `acompanhar_lavra_da_regen`, `regenerar_em_exportada` | `reparar` chama `_trabalhar_o_par`, que chama as outras duas. `app/chamados/services/passivo_validado.py:442` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/passivo_validado.py:543` |
| `_fechamento_por_evento` | `registrar_batida` e `anotar`. `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:387` |
| `regenerar_celulas_vinculo` | REGEN, regeneração de um dia, geração de células, cadastro futuro, correção retroativa, serviços de vínculo, folgas, cadastro de tipo, executor de escala automática e sinais de escala. `app/ponto/portas/regen_exportada.py:275` · `app/ponto/portas/celula.py:1296` · `app/ponto/management/commands/gerar_celulas.py:323` · `app/ponto/services/cadastro_futuro.py:65` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` · `app/colaboradores/services/vinculo.py:330` · `app/colaboradores/services/vinculo.py:913` · `app/colaboradores/services/vinculo.py:962` · `app/escala/folgas.py:308` · `app/escala/folgas.py:408` · `app/escala/folgas.py:414` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/services/escala_auto_executor.py:107` · `app/escala/services/escala_auto_executor.py:147` · `app/escala/signals.py:73` · `app/escala/signals.py:125` |
| `_o_chao_do_dia_mudou` | Regeneração do vínculo, edição do dia, pós-commit de troca e permuta de plantões, e reversão da regeneração. `app/ponto/portas/celula.py:378` · `app/ponto/portas/celula.py:409` · `app/ponto/portas/celula.py:464` · `app/ponto/portas/celula.py:783` · `app/ponto/portas/celula.py:807` · `app/ponto/portas/celula.py:929` · `app/ponto/portas/celula.py:1252` · `app/ponto/portas/celula.py:1392` |
| `agendar_mensal_das_celulas`, `_emitir_pedido_recalculo` | O primeiro atende à reescrita e geração de células e às portas de reversão de snapshot e ajuste de vínculo. O segundo atende à regeneração do vínculo. `app/ponto/portas/celula.py:571` · `app/ponto/portas/celula.py:1492` · `app/colaboradores/services/vinculo.py:1043` · `app/colaboradores/services/vinculo.py:1146` · `app/ponto/portas/celula.py:413` |
| `recalcular_por_evento` | Registro e exclusão de batida, despacho e lavra de célula, decisão e revogação de HE e validação de chamado. `app/ponto/registro_batida.py:276` · `app/ponto/registro_batida.py:446` · `app/ponto/portas/celula.py:1410` · `app/ponto/portas/celula.py:1563` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` |

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:515, testemunha=app/ponto/portas/regen_exportada.py:282, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:116, quem-mais-le=app/ponto/services/fechamento.py:2196 e app/ponto/portas/celula.py:1524, juizes novos=0, padrao=Single Writer Principle

### Mutantes independentes sobre o diff entregue

**(a) Suprime a publicação da chave lavrada.** R1 deve acusar a segunda escrita, R2 a perda do retrato e R3 a Pauta adicional. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:123` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,8 +289,6 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
-            lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
         _depois = valores_do_gravado(colaborador, mes, ano)
```

**(b) Cala por colaborador.** Os dois casos R5 devem acusar a perda da lavra vizinha. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2193,7 +2193,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if lavras_regen and any(cid == colaborador_id for _, cid, _, _ in lavras_regen):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,7 +1521,7 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
+        if lavras_regen and any(cid == colaborador.pk for _, cid, _, _ in lavras_regen):
             continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
```

**(c) Retém a supressão até o commit.** O rollback descarta a limpeza do mutante e R6 deve acusar que a próxima batida ficou sem lavra. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,16 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_retidas = None
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    from django.db import transaction
+
+    global _lavras_retidas
+    _lavras_retidas = lavras_regen
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -262,6 +269,7 @@
                 restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
+    transaction.on_commit(lavras_regen.clear)
 
 
 def _fechamento_por_evento(colaborador, quando, motivo, *, batida, criada=False, data_turno=None, dias_lavrados=()):
@@ -271,7 +279,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_retidas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**(d) Condiciona a supressão a `mudou`.** R4 deve acusar a segunda lavra com hashes iguais. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:148`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,7 +289,7 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
+        if lavras_regen is not None and chave_lavrada is not None and _h_antes != _h_depois:
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
```

**(e) Libera o pedido durável redundante.** R5 durável deve acusar a lavra extra após o consumo. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,8 +1521,6 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
-            continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
     pedido = {'autor_id': getattr(usuario, 'pk', None), 'motivo': motivo,
```

## 17/12 15:53 · sessao 9ddf76b45eea · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:134

Sem argumento, o selo de ensaio roda os casos 2–4 e o de publicação roda os sintéticos e a conferência da máscara. Ambos imprimem a linha pedida sobre a medição viva e retornam rc 2 para argumentos inválidos. Cada porta usa o juiz existente. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:27` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:145` `bin/tests/test_publicacao_sem_nome.sh:31` `bin/tests/test_publicacao_sem_nome.sh:114`

A régua descobre os selos pela declaração `# SELO_HOST_VIVA` e chama os dois com `--viva` na raiz viva, depois do laço. Lista vazia ou falha de qualquer selo barra a régua e grava `FALHOU`. O atalho do carimbo ficou depois desse portão, então a medição também ocorre quando a suíte é reaproveitada. `bin/regua.sh:134` `bin/regua.sh:153` `bin/regua.sh:167`

Na execução local com dublês, os dois selos deram rc 1 na base e rc 0 após a cura no modo sem argumento. O trecho da régua chamou os dois selos depois do laço e barrou a falha simulada. Os seis mutantes abaixo deram rc 1. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:107` `bin/tests/test_publicacao_sem_nome.sh:93` `bin/regua.sh:140`

Medição em produção, bateria completa na jaula e certificação pelo Code e pelo opus **[nao verificado]**.

### Mutantes independentes

1. **Ensaio entra na medição viva sem argumento.** Cai o caso com Docker indisponível. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -143,5 +143,5 @@
 
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
-if [ "$modo" = viva ]; then
+if true; then
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
```

2. **Publicação entra na coleta viva sem argumento.** Cai o caso com Docker indisponível. `bin/tests/test_publicacao_sem_nome.sh:93`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -112,5 +112,5 @@
 fi
 
-if [ "$modo" = viva ]; then
+if true; then
   DEST="${DEST_RELATO:-/home/ronald/hasner-relato}"
   TMP=$(mktemp -d) || exit 1
```

3. **Catálogo com `juliani_ref_x` deixa de barrar.** Cai o caso vivo que exige rc 1. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -156,5 +156,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    :
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

4. **O `HOST` literal vira `saas_db`.** Cai o caso 3 no modo sem argumento. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:194`

```diff
--- a/app/config/settings/sombra.py
+++ b/app/config/settings/sombra.py
@@ -45,5 +45,5 @@
 # bin/recursos.sh), e este e o UNICO sitio onde o host do banco de ensaio mora: os
 # seis `docker run` de ensaio da casa migram por aqui, sem flag nova em nenhum.
-HOST_DO_BANCO = 'sombra_db'
+HOST_DO_BANCO = 'saas_db'
 
 DATABASES['default']['NAME'] = NOME_DO_BANCO  # noqa: F405
```

5. **O juiz perde a detecção de CPF.** Cai o sintético `cpf` no modo sem argumento. `bin/tests/test_publicacao_sem_nome.sh:200`

```diff
--- a/bin/nome_no_texto.py
+++ b/bin/nome_no_texto.py
@@ -220,5 +220,3 @@
             fora.append('%sTOKEN_DE_NOME (%d letras, forma %s)'
                         % (pre, len(token), 'CAIXA ALTA' if alta else 'nao-minuscula'))
-    for m in CPF.finditer(texto):
-        fora.append('%sCPF %s' % (pre, m.group(0)))
     return fora
```

6. **A régua perde a chamada com `--viva`.** Cai o caso que exige as duas chamadas vivas depois das duas chamadas sem argumento. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:107`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -138,5 +138,5 @@
     [ -f "$_selo" ] || continue
     if grep -Fxq '# SELO_HOST_VIVA' "$_selo"; then
-      if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
+      if ! _SAIDA_SELO="$(true)"; then
         echo "REGUA VERMELHA: selo de host $(basename "$_selo") -- medicao viva falhou, suite nem rodou." [nao verificado]
         echo "$_SAIDA_SELO" | sed 's/^/   /'
```

## 17/12 15:50 · sessao 69cbcb6b3873 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e os mutantes | onde: app/escala/views.py:129

A lista e o fragmento carregam os vínculos primeiro e filtram a população uma vez pelos IDs do catálogo, antes do recorte. A busca, o painel, a árvore e o total passam a usar essa população filtrada. Um painel solicitado para o tipo excluído fica vazio. `app/escala/views.py:114` · `app/escala/views.py:129` · `app/escala/views.py:162` · `app/escala/views.py:198` · `app/escala/views.py:223`

Na sonda em memória, a c6 deu `KeyError` em R1 e R2 e total **2** para uma árvore com **1** pessoa em R3. Com a cura, os três testes passaram nas duas rotas, incluindo o controle R4 com total e árvore iguais a **2**. A sonda usou ORM simulado e o fragmento adaptado para Jinja. Suíte Django/PostgreSQL, orçamento de consultas e smoke de clique [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:196` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

Os três mutantes passaram em `git apply --check`. Cada bloco se aplica separadamente sobre a cura, a partir da raiz da cópia. `app/escala/views.py:129`

**(a) Sem o filtro.** Recompõe a view da c6 e derruba R1, R2 e R3. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -125,11 +125,6 @@
             posto = postos[vinculo.posto_id]
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
-
-    # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
-    if tipos is not None:
-        ids_tipos = {tipo.pk for tipo in tipos}
-        populacao = [p for p in populacao if p['escala'].pk in ids_tipos]
 
     recorte = cfiltro.aplicar(populacao, {campo: valor for campo, valor in filtro.items() if campo != 'q'})
     busca = filtro.get('q')
```

**(b) Filtro só na busca.** Derruba R2 com `KeyError` no painel e R3 com total **2** para árvore **1**. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -126,11 +126,6 @@
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
 
-    # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
-    if tipos is not None:
-        ids_tipos = {tipo.pk for tipo in tipos}
-        populacao = [p for p in populacao if p['escala'].pk in ids_tipos]
-
     recorte = cfiltro.aplicar(populacao, {campo: valor for campo, valor in filtro.items() if campo != 'q'})
     busca = filtro.get('q')
     tipos_encontrados = set()
@@ -144,6 +139,9 @@
                 prefetch_related_objects(
                     [t for t in tipos if t.tipo_ciclo == TipoEscala.CICLO_PERSONALIZADO], 'blocos_ciclo',
                 )
+        else:
+            ids_tipos = {tipo.pk for tipo in tipos}
+            recorte = [p for p in recorte if p['escala'].pk in ids_tipos]
         if so_hora:
             tipos_encontrados = {t.pk for t in tipos if _hora_inicio_casa(hora, t.hora_inicio)}
             recorte = [p for p in recorte if p['escala'].pk in tipos_encontrados]
```

**(c) Filtro depois do total.** Derruba R3 porque o total inclui a pessoa do tipo excluído. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:249`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -126,6 +126,7 @@
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
 
+    total = len(populacao)
     # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
     if tipos is not None:
         ids_tipos = {tipo.pk for tipo in tipos}
@@ -159,7 +160,7 @@
     for pessoa in recorte:
         grupos[pessoa['escala'].pk].append(pessoa)
     return grupos, {
-        'postos': postos, 'pracas': pracas, 'total': len(populacao),
+        'postos': postos, 'pracas': pracas, 'total': total,
         'tipos_de_pessoas': tipos_de_pessoas, 'tipos_da_busca': tipos_encontrados,
     }
 
```

## 17/12 15:47 · sessao e257558a86b8 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/folha/tests/test_raiz_disputa_col476.py:128

O diff contém só o teste do col476. O dublê `Carga` agora devolve o resultado de `dias_trancados([(colab, dia)])`. O teste também exige que a lavra grave `folga_do_mes`, de modo que falhe se o juiz indicar que o dia está trancado. [test_raiz_disputa_col476.py:128](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:128) [Assertiva da orientação](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:146) [nao verificado]

**Censo dos dublês**

| Dublê | Alcança `dia_trancado`? |
|---|---|
| `folha/tests/test_raiz_disputa_col476.py:123` | Sim. É o dublê corrigido, entregue pela relavra em `chamados/tests/test_raiz_disputa_acervo.py:122`. |
| `folha/tests/test_bo_deise_destrava.py:153` | Sim. Já responde pelo conjunto de dias trancados. Os cenários de tranca e competência entregue estão em `:302` e `:308`. |
| `folha/tests/test_haiku_fora_da_folha.py:157` | Não. O dublê vai direto a `_fio_do_dia` em `:162`. |
| `_Carga` e `_CargaSentinela` em `folha/tests/test_retrato_porta_pelo_motivo.py:52` e `:360` | Não. A lavra usa cadastro com folga definida em `:139`. |
| `_Carga()` em `folha/tests/test_retrato_por_que_por_dia.py:353` | Não. Os dias da fixture são `sem_celula`, `espelho_furo` ou `espelho_cobrado` em `:67`. |
| `folha/tests/test_os6_botao_do_dia.py:95` | Não. A lavra usa cadastro com folga definida em `:93`. |
| `folha/tests/test_os6_botao_do_dia_c6.py:55` e `:82` | Não. Os dois cenários usam `espelho_furo` em `:40` e `:69`. |
| `folha/tests/test_os6_fio_unico_sem_banco.py:199`, `:399` e `:529` | Não. Os cenários usam cadastro com folga definida em `:110` e `:527`, ou férias com batida em `:389`. |
| `chamados/tests/test_e3_r3_c5_sem_banco.py:40` e `:138` | Não. As chamadas em `:41` e `:139` usam o modo sem motivos por dia. |
| `chamados/tests/test_e3_r3_c6_sem_banco.py:55` | Não. As chamadas com motivos por dia usam `espelho_furo` ou `sem_celula`. `folha/tests/test_os6_botao_do_dia_c5.py:155`, `chamados/tests/test_e3_r3_c11_sem_banco.py:50` e `chamados/tests/test_e3_r3_c14_sem_banco.py:155`. |

**RED e mutante.** O anexo `x_2_vermelho.txt` registra quatro `AttributeError` na chamada de `dia_trancado`. A sonda em memória reproduziu o erro na base e ao remover o método do dublê corrigido. Com o método presente, o dia livre passou pela assertiva e o dia trancado falhou pela ausência de `folga_do_mes`. `git diff --check` passou. [Leitura da tranca](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/fora_da_folha.py:266) [Assertiva da orientação](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:146) [nao verificado]

Django, os quatro casos completos do col476, os testes da c6 e o recorte de 3.085 testes ficaram sem execução nesta volta. Resultado da suíte [nao verificado]. [nao verificado]

## 17/12 15:44 · sessao 294055157415 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 17/12 15:43 · sessao 232e76d68e72 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:149

**1. Já faz?** A main já pode mostrar um contador defasado. Ela conta vínculos `ativa=True` antes de renderizar o catálogo, e o template usa `.get(id, 0)`. O JSON consulta os vínculos diretamente. A candidata c6 introduz a regressão: carrega o vínculo com o tipo em memória e depois consulta o catálogo. Se a última referência sair e o tipo for apagado nesse intervalo, a busca textual lança `KeyError` em `textos[id]`. Com `q` vazio e o painel apontando para o tipo apagado, o erro sai de `por_id[id]`. A base do patch coincide com o blob da cópia. `app/escala/views.py:89` (main) · `app/escala/views.py:138` (main) · `app/core/templatetags/hasner_filters.py:53` · `app/escala/alimentacao.py:150` · `app/escala/views.py:149` (c6) · `app/escala/views.py:199` (c6)

A edição pode trocar o tipo do vínculo, e a recusa de um aceite pode apagar o vínculo, sujeita à guarda de célula editada. Encerrar o vínculo preserva a referência. O `PROTECT` barra a exclusão do tipo enquanto houver qualquer vínculo, inclusive histórico ou futuro. Depois que a última referência sai, a porta aceita excluir uma variante editável sem filhas. Ocorrência na frota [nao verificado]. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:840` · `app/colaboradores/services/vinculo.py:1028` · `app/chamados/services/acoes_chamado.py:143` · `app/escala/models.py:1002` · `app/escala/views.py:174` (main)

**2. Quanto afeta?** O x_4 mediu **5 colabs e 5 tipos com contagem alterada**. O dia da medição, o recorte por competência, quantos desses casos envolvem a corrida e quantos tipos têm referência única hoje ficam [nao verificado]. Pela função real, a c6 conta uma pessoa por vínculo decidido no dia, sob autoridade da geradora válida e, sem geradora, pelo vínculo vigente que vence o desempate. Um tipo com uma única referência, escolhida pelo juiz no dia, expõe **1 colab por tipo** nesse cenário. Um 500 interrompe a carga inteira. `x_4_medida.txt:3` · `app/escala/alimentacao.py:281` · `app/escala/alimentacao.py:332` · `app/escala/views.py:149` (c6)

- **Minutos e gravado.** A corrida no GET tem efeito direto de **0 colabs de folha alterados, 0 minutos por competência e 0 gravações de folha ou exportação**. A exclusão concorrente é uma escrita separada e pode zerar a FK `Batida.escala`; a recusa também pode regenerar células e agendar o mensal. Efeito financeiro desses atos na frota [nao verificado]. `app/escala/views.py:184` (c6) · `app/escala/views.py:230` (c6) · `app/escala/services/cadastro_tipo.py:415` · `app/ponto/models.py:34` · `app/colaboradores/services/vinculo.py:1035`
- **Na tela.** Na carga inteira, a pessoa recebe um 500. No fragmento, fica o resultado anterior e aparece o aviso de erro do servidor. Busca por horário exclui o tipo ausente. Sem `q` nem painel, o colab ainda entra no total da população e some da árvore e dos contadores. Uma nova carga após as escritas terminarem volta a renderizar, com os dados atuais e sem painel para o tipo apagado. Essa recuperação em produção [nao verificado]. `app/escala/views.py:142` (c6) · `app/escala/views.py:157` (c6) · `app/escala/views.py:199` (c6) · `app/escala/views.py:226` (c6) · `app/templates/core/_dialogo.html:56`

**Sonda somente leitura, com saída agregada.** Em um mesmo retrato e dia local, conte na main as linhas `ativa=True` por `(colab_id, tipo_id)`. Na c6, faça a mesma conta com o retorno de `vinculos_do_dia_carregado`, antes dos filtros. Compare os pares e agregue colabs e tipos distintos. No mesmo catálogo, conte as variantes editáveis sem filhas em dois grupos: **zero referências de qualquer data ou estado**, já excluíveis, e **exatamente uma referência de qualquer data ou estado, decidida para hoje**, expostas se essa referência sair. Conte à parte as batidas que ainda apontam para esses tipos. Publique só competência pela janela da empresa, deltas de colabs e tipos, os dois totais de variantes, colabs expostos, batidas referenciadas e `0` minutos de efeito direto do GET. Colabs efetivamente atingidos pela corrida e tempo perdido na tela ficam [nao verificado]. `app/escala/views.py:91` (main) · `app/escala/views.py:179` (main) · `app/escala/alimentacao.py:332` · `app/ponto/models.py:34` · `app/ponto/janelas.py:66`

**3. DECIDIDO PELA LEI 7b: continuar | contestável.** O PRINCÍPIO bloqueia regressão criada pela volta e dúvida no portão. O aval exige medir o achado antes de aplicar o corte de menos de 10 colabs e nada exportado errado. Os cinco do x_4 medem mudança de contagem e deixam a exposição à exclusão em aberto. A decisão é seguir com a correção local e manter a inteira e o smoke de clique no rito de pouso. `CLAUDE.md:162` · `CLAUDE.md:214` · `CLAUDE.md:233` · `x_1_aval.txt:1` · `x_4_medida.txt:3` · `app/docs/BACKLOG.md:1915`

**4. Cura local.** Uma única filtragem resolve o achado sem mecanismo novo. Quando a lista passa `tipos`, filtre `populacao` pelos IDs desse catálogo, obtidos uma vez, logo antes de aplicar o recorte. A mesma filtragem protege o texto, o painel e o total, e mantém a primeira leitura do catálogo depois dos vínculos. `app/escala/views.py:116` (c6) · `app/escala/views.py:129` (c6) · `app/escala/views.py:149` (c6) · `app/escala/views.py:199` (c6)

## 17/12 15:43 · sessao e3c3a4ee5de2 · O317 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar | onde: app/ponto/services/fechamento.py:2195

**1. Já faz?** A cópia repete as cifras se os insumos e a leitura da grade forem iguais. O retrato, porém, pode ser desfeito. A batida agenda o callback dentro do `atomic` do par. Antes do commit, a REGEN grava o mensal e o `DiaPago`, aplica `retratar_exportada`, tira o antes/depois e o lote publica sua Pauta. Depois do commit, o callback que alcançar a mesma competência chama o escritor de novo. Ele sobrescreve o mensal e apaga e recria o conjunto `DiaPago motor`, inclusive o ajuste. Uma linha que a REGEN marcou como `retrato` volta a ter `evento_origem='recalcular_fechamento_mes'`, mesmo com os mesmos minutos. A identidade da cópia com a ref `main` está [nao verificado]. [passivo_validado.py:426](/home/ronald/codex_ws/600a02d1eacc88bd65810e78313eb53989cae6ca/app/chamados/services/passivo_validado.py:426) · `app/ponto/registro_batida.py:261` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1462` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:519`

**Caso de teste que troca o gravado.** Numa competência entregue fora da GUARDA, suponha um dia trabalhado com 480 minutos previstos e 420 realizados, gravados pela REGEN. Se `grade_do_fechamento` levantar uma exceção Python somente na passagem do callback, antes de montar os mapas, o mensal pode persistir os dois campos como `None`. O `DiaPago` recriado para o dia com período trabalhado fica com zero nesses campos. A Pauta do lote descreve o antes/depois da REGEN. A escrita posterior pode abrir outra Pauta com o delta, pois o comparador inclui esses campos. Com cifras iguais, o callback sai antes de publicar. A ocorrência desse caso em produção está [nao verificado]. `app/ponto/services/fechamento.py:1070` · `app/ponto/services/fechamento.py:1259` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1437` · `app/ponto/services/dia_pago.py:191` · `app/ponto/services/dia_pago.py:319` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1522` · `app/ponto/management/commands/aplicar_09_corte_b.py:71`

**2. Quanto afeta?** Ao pé da letra, os 43 contam como **exposição medida se houver apply**. A contagem de colaboradores efetivamente afetados pela segunda lavra está [nao verificado]. A sonda mediu 06/2026 **3 / 0,021021 min**, 07 **13 / 0,113629 min**, 08 **27 / 0,209660 min**. A 09 ficou fora pela GUARDA e 10 a 12 tiveram zero expostos. São **0,34 min de motor em leitura**. A sonda deixa `null` a dupla lavra consumada, o custo com escrita e os minutos de folha exportados errados. Portanto, a condição do aval para reduzir pelo limite, **menos de 10 afetados e nada exportado errado**, segue sem demonstração. `x_3_medida.json:1` · `x_1_aval.txt:1` · `CLAUDE.md:233`

**3. O apply pode seguir?** A **B1 é pré-requisito por ordem expressa**. O PAR-ENCERRA, item 3, põe B1 antes de qualquer aplicação do passivo, e a ORDEM VIVA exige B1 no ar e aval. Para tocar o gravado de competência exportada, vale também o `!` do Ronald da PARADA 2. O apply depende das duas condições. `app/docs/CORTES.md:690` · `app/docs/CORTES.md:691` · `app/docs/BACKLOG.md:2009` · `CLAUDE.md:189`

**4. DECIDIDO PELA LEI-AKITA 1, 5 e 7 e pela PARADA 3(c) — redesenhar | contestável.** O corte começa em `_trabalhar_o_par`. O ato explicita qual chave `(empresa, colaborador, mês, ano)` a REGEN efetivamente lavrou, pelo retorno do escritor. Só essa chave perde os pedidos redundantes do mesmo ato, nas origens `_fechamento_por_evento` e `regenerar_celulas_vinculo`, tanto no despacho direto quanto no pedido durável. A competência vizinha mantém sua rota, inclusive a fila durável quando houver cobrança viva. `regen['mudou']` continua servindo à Pauta. A candidata `x_4` passa `apos_julgar` e, com isso, desvia a rota durável. `CLAUDE.md:11` · `CLAUDE.md:22` · `CLAUDE.md:26` · `CLAUDE.md:214` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:1575` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:405` · `app/ponto/portas/celula.py:565`

**RED pela porta real.** Em banco de teste, usar `materializar_passivo_validado --apply` com empresa integrada, competência entregue fora da GUARDA e batida nova cujo dia julgado caia na chave da REGEN. Contar as escritas efetivas até depois do commit e do consumo de eventual pedido durável. Exigir uma escrita mensal e uma lavra de `DiaPago motor`, o retrato ainda presente no dia de grade, uma Pauta do ato e a lavra da vizinha quando tocada. Incluir o controle em que a REGEN lavra com hash igual. O vermelho relevante é a segunda escrita ou a perda do retrato. A execução desse RED está [nao verificado]. `app/docs/BACKLOG.md:1808` · `app/chamados/management/commands/materializar_passivo_validado.py:285` · `app/chamados/reconciliador.py:1635` · `x_5_vermelhos.txt:19`

## 17/12 15:41 · sessao a104a99a3fb0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**1. Já faz?** Sim, para o escopo repetido pela fatia 3. O wrapper oficial já valida a entrada e os tetos, classifica `LIMITE`, monta o prompt com sonda e anexos em ordem, recusa falhas de envelope ou raspagem com rc 4 e corta o agregado raspado em 300.000 bytes. O ganho demonstrado do runner é para a fábrica: comparar rc, efeitos e bytes entregues ao executor falso. A r3 registrou 40 casos iguais, 7 fora da fatia e 40 mutantes detectados. O placar integral da r5, a quantidade de rc errados em produção e as horas que o runner pouparia ficam [nao verificado]. `bin/codex_pergunta.sh:112–165`, `:873–911`, `:1148–1167`, `app/docs/RELATO.md:9074`, `:9084`, `bin/codex_runner_compara.py:579` (laudo r5 fornecido).

**2. Quanto afeta?** O efeito direto atribuível ao runner em cópia é **0 colabs, 0 minutos por competência e 0 exportações alteradas** pela via examinada. Esse zero vem do escopo da função e da execução isolada descrita no laudo. O total histórico por competência em produção fica [nao verificado]. Na fábrica, decorreram **1h45 de relógio** entre o despacho do runner e a colheita da r4. Horas líquidas gastas ou perdidas ficam [nao verificado]. A referência da 3b é **276 turnos e 1,208 ponto de cota** nas janelas `COLHE-AUTO`, que incluem todo o trabalho da janela. `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8939`, `:9094`, `:5899`, `bin/codex_runner_compara.py:242` (laudo r5 fornecido).

- **Anexo terminado em LF.** A divergência é reproduzível. Na presença de `nota` e `nota\n`, o Bash retira o LF final de `$(realpath …)` e lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em chamada real [nao verificado]. `bin/codex_pergunta.sh:164–165`, `:880`, `bin/codex_runner.py:242`, `:294` (laudo r5 fornecido).
- **Cabeçalho de `--encadeia`.** A flag tem uso real documentado. O cabeçalho atual coincidiu na sonda do laudo. O bloqueio é de cobertura: **2 de 2** casos da matriz saem com rc 2 antes do executor. Uma troca de `msg_` por `mensagem_` passaria pela matriz e poderia deixar a cadeia sem armar mesmo com rc 0. O selo do wrapper já confere `app/msg_e_p.txt` no prompt capturado. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74` (laudo r5 fornecido), `bin/codex_pergunta.sh:621–622`, `:896`, `:1185–1194`, `bin/tests/test_codex_pergunta.sh:1227–1228`, `app/docs/RELATO.md:8947`.
- **Contagem na árvore.** São **75 ocorrências literais** de `--encadeia`: 20 no código da porta e da ACORDA, 25 nos selos e 30 na documentação. Os registros nomeiam **15 voltas distintas em 6 obras**, contando despachos e resultados, com **4 armações documentadas**: RAZAO c32, UI-RESCISAO c1y, E4B c25 e BO-PILULA c1. Total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:95`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_n_vagas.sh:1243`, `bin/tests/test_codex_pergunta.sh:1184`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:1534`, `app/docs/RELATO.md:495`, `:512`, `:517`, `:522`, `:550`, `:560`, `:565`, `:569`, `:586`, `:593`, `:657`, `:8947`.

**3. DECIDIDO PELA LEI, PARADA 3(c) — reduzir | contestável.** A r3 foi de **0 bloqueios** para **2 na r5**, com o mesmo arquivo no `onde:` e sem laudo na r4, conforme o histórico fornecido. Pelo corte `x_1` e pelo MENOS-E-MAIS, guardar a fatia 3 em cópia, deixar os dois achados como aviso à fábrica e voltar às fatias **1 e 3b**. A 3b tem um efeito operacional registrado para atacar: a BO-PILULA armou o RED, mas o arquivo de mensagem solto deixou a cópia suja e o recorte devolveu rc 71. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `:74` (laudos fornecidos), `x_1_aval.txt:1`, `CLAUDE.md:175–179`, `:212–218`, `:233–238`, `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8947`.

- **Continuar** fecharia os dois itens numa r6, ao custo de mais uma volta de construção e verificação para o runner em cópia. `CLAUDE.md:214–218`, `bin/codex_runner_compara.py:74` (laudo r5 fornecido).
- **Reduzir** adia a prova diferencial da cadeia válida e a paridade do anexo com LF final. O caso de borda do anexo segue na porta atual. `bin/codex_runner_compara.py:74`, `:131` (laudo r5 fornecido), `bin/codex_pergunta.sh:165`, `:880`.
- **Redesenhar** custaria refazer a prova de equivalência já acumulada para o novo desenho, inclusive os 40 casos e 40 mutantes registrados na r3. `app/docs/RELATO.md:9074`.

A árvore disponível não resolveu `HEAD` e não continha os dois arquivos do runner. As conclusões sobre a r5 vêm do laudo fornecido. O vínculo ao hash pedido e o pouso da redação do aval `x_1` ficam [nao verificado]. `CLAUDE.md:233–236`, `x_1_aval.txt:1`. [nao verificado]

## 17/12 15:40 · sessao 6929449bbbb1 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:149

**1. A main já quebra?** A versão anterior podia mostrar um contador defasado durante uma alteração concorrente. Ela contava vínculos ativos por ID, usava zero para uma chave ausente e buscava as pessoas do painel em outra requisição. A busca rodava no navegador. O `KeyError` por desencontro entre o catálogo e os vínculos na mesma carga é regressão da candidata. A comparação usa o código anterior da cópia e os laudos da candidata. HEAD e diff da c6 conferidos diretamente [nao verificado]. `app/escala/views.py:85–96` · `app/escala/views.py:134–147` · `app/core/templatetags/hasner_filters.py:53–55` · `app/templates/escala/tipos_lista.html:192–215` · `app/docs/RELATO.md:8777` · `x_2_verif_c6.md:5–9` · `x_3_verif_c5.md:5`

Na **c5**, a criação de um tipo e de seu vínculo entre as duas leituras podia derrubar a busca textual. A **c6** passa a ler os vínculos primeiro. Se a última referência mudar de tipo ou for apagada, a porta de exclusão pode remover o tipo antes da leitura do catálogo. Apagar ou encerrar só o vínculo, com o tipo ainda presente, pode deixar a resposta daquela carga defasada. A chave ausente exige que o tipo também saia do catálogo. Há portas normais para a troca, a recusa e a exclusão. Ocorrência em produção [nao verificado]. `app/escala/alimentacao.py:150–156` · `app/colaboradores/services/vinculo.py:276–285` · `app/colaboradores/services/vinculo.py:1028–1038` · `app/chamados/services/acoes_chamado.py:143–149` · `app/escala/views.py:170–192` · `x_2_verif_c6.md:5–10`

**2. Quanto afeta?** A sombra registrou **5 colabs e 5 tipos com contagem alterada** na troca do contador de vínculos ativos pelo vínculo decidido no dia. A função real é `vinculo_do_dia`, chamada pelo carregador em lote. Esses cinco medem a mudança do contador. Colabs atingidos pela corrida, frequência e minutos de indisponibilidade por competência [nao verificado]. Pelo caminho da tela, o efeito é **0 colabs com gravado alterado e 0 minutos de folha por competência**, sem recálculo ou exportação disparados pela leitura. As ações concorrentes são gravações próprias. A exclusão do tipo pode inclusive zerar a FK `Batida.escala`, quando houver referência. Efeito dessas ações sobre dinheiro real [nao verificado]. `x_4_medida.txt:3` · `app/docs/RELATO.md:8391` · `app/escala/views.py:91–96` · `app/escala/alimentacao.py:332–343` · `app/escala/alimentacao.py:365–370` · `x_2_verif_c6.md:9` · `app/escala/services/cadastro_tipo.py:415–417` · `app/ponto/models.py:34`

Na carga atingida, **texto** pode dar 500. **Horário** pode omitir a pessoa. **Sem `q`**, o painel do tipo apagado pode dar 500 e, sem painel, o total pode ficar maior que a soma da árvore. No fragmento, o tratamento HTMX mantém a tela anterior e mostra o aviso de erro. Recarregar depois de concluídas as gravações tende a voltar com o cadastro atualizado, se a corrida não se repetir. Recarga em navegador [nao verificado]. `x_2_verif_c6.md:9` · `app/escala/views.py:149` (c6, laudo) · `app/templates/core/_dialogo.html:56–74`

**Quantos tipos?** [nao verificado]. A porta só apaga variante editável sem filhas e com **zero** vínculos, inclusive históricos. Uma variante com **um** vínculo total fica exposta à corrida se esse for o vínculo escolhido hoje e a última referência sair. Uma ordem de substituição também pode proteger o tipo. `app/escala/views.py:174–192` · `app/escala/models.py:1002` · `app/ponto/models.py:1143–1149`

**3. Decisão.** **DECIDIDO PELA LEI CLAUDE.md 7b, PRINCÍPIO — continuar | contestável.** Os dois laudos têm um bloqueio no mesmo arquivo, o que dispara o item (c). O 7b barra regressão da volta e manda bloquear na dúvida. O aval permite reduzir abaixo de 10 colabs e sem dinheiro errado exportado. Os cinco da sombra medem outra coisa, então o limite para a corrida segue [nao verificado]. A obra mantém o escopo. O pouso espera a cura da leitura concorrente, a inteira e o smoke de clique. `CLAUDE.md:162–174` · `CLAUDE.md:211–219` · `CLAUDE.md:233–238` · `x_1_aval.txt:1` · `x_2_verif_c6.md:1` · `x_3_verif_c5.md:1` · `app/docs/BACKLOG.md:1915`

**4. Cura de uma linha.** Não há cura completa de uma linha demonstrada. Trocar `textos[...]` por `.get()` pode evitar aquele `KeyError`, mas deixa o acesso por `por_id` e a divergência entre total e árvore. A cura precisa manter filtro, contador, árvore e painel coerentes com os vínculos carregados. `x_2_verif_c6.md:9` · `app/docs/LEIS.md:59–60`

**Sonda para o shell Django existente.** Usa o schema da sombra em `SONDA_SCHEMA`, uma transação PostgreSQL somente leitura e a função real do vínculo do dia. Imprime apenas agregados. `tipos_com_ultimo_vinculo_do_dia` mede a exposição cadastral, e a sonda inteira fica [nao verificado] quanto à execução. `app/config/settings/saas.py:83–95` · `app/escala/views.py:91–96` · `app/escala/views.py:174–192` · `app/escala/alimentacao.py:332–343` · `app/ponto/models.py:1143–1149`

```python
import json
import os
from collections import Counter

from django.db import connection, transaction
from django.db.models import Exists, OuterRef
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado
from escala.models import EscalaColaborador, TipoEscala
from ponto.models import OrdemSubstituicao

with schema_context(os.environ["SONDA_SCHEMA"]), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    hoje = timezone.localdate()
    ids = list(Colaborador.objects.values_list("pk", flat=True))
    decididos = vinculos_do_dia_carregado(ids, hoje)
    pares_hoje = Counter(
        (cid, ec.tipo_escala_id) for cid, ec in decididos.items() if ec is not None
    )

    referencias = Counter()
    pares_main = Counter()
    for cid, tid, ativa in EscalaColaborador.objects.values_list(
        "colaborador_id", "tipo_escala_id", "ativa"
    ).iterator():
        referencias[tid] += 1
        if ativa:
            pares_main[cid, tid] += 1

    variantes = set(
        TipoEscala.objects.filter(editavel=True, template_pai__isnull=False)
        .filter(~Exists(TipoEscala.objects.filter(template_pai_id=OuterRef("pk"))))
        .filter(~Exists(OrdemSubstituicao.objects.filter(
            tipo_escala_efetiva_id=OuterRef("pk")
        )))
        .values_list("pk", flat=True)
    )
    uso_main = Counter()
    uso_hoje = Counter()
    for (_, tid), n in pares_main.items():
        uso_main[tid] += n
    for (_, tid), n in pares_hoje.items():
        uso_hoje[tid] += n

    expostos = {(cid, tid) for cid, tid in pares_hoje
                if tid in variantes and referencias[tid] == 1}
    print(json.dumps({
        "data": hoje.isoformat(),
        "colabs_com_contagem_alterada": len({
            cid for cid, tid in pares_main.keys() | pares_hoje.keys()
            if pares_main[cid, tid] != pares_hoje[cid, tid]
        }),
        "tipos_com_contagem_alterada": sum(
            uso_main[tid] != uso_hoje[tid]
            for tid in uso_main.keys() | uso_hoje.keys()
        ),
        "tipos_excluiveis_agora": sum(referencias[tid] == 0 for tid in variantes),
        "tipos_com_um_vinculo_total": sum(referencias[tid] == 1 for tid in variantes),
        "tipos_com_ultimo_vinculo_do_dia": len({tid for cid, tid in expostos}),
        "colabs_com_ultimo_vinculo_do_dia": len({cid for cid, tid in expostos}),
    }))
```

## 17/12 15:39 · sessao 5bc8de0ed577 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**Já faz?** O Bash é a porta oficial e já monta o prompt, chama o envelope de sonda, raspa os anexos, corta o raspado em 300.000 bytes e trata `LIMITE` e os retornos do construtor. Também já grava o plano e arma a cadeia após o commit. A fatia 3 acrescenta uma implementação Python em cópia e uma matriz que compara os bytes do stdin e verifica se os testes detectam mutações. Ganho funcional em produção, quantidade de RCs errados corrigíveis pelo runner e horas que ele pouparia [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:17`, `bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:1148`, `bin/codex_pergunta.sh:1185`, `bin/codex_runner_compara.py:492`, `app/docs/CORTES.md:689`.

**Quanto afeta?** Pela função da fatia 3, **0 colabs e 0 minutos por competência de efeito direto**, com **0 exportações alteradas pelo runner em cópia**. É uma conclusão de escopo da porta, cuja troca exige aval novo. O impacto indireto em produção por competência [nao verificado]. `bin/codex_pergunta.sh:1073`, `bin/codex_pergunta.sh:1088`, `app/docs/RELATO.md:8951`, `app/docs/CORTES.md:689`.

- **Anexo terminado em quebra de linha.** A sonda do laudo reproduziu a divergência. Com `nota` e `nota\n` lado a lado, o `-f` valida `nota\n`, mas `$(realpath …)` perde o LF final e o Bash lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em uso real [nao verificado]. `bin/codex_pergunta.sh:164`, `bin/codex_pergunta.sh:165`, `bin/codex_pergunta.sh:880`, `bin/codex_runner.py:242`, `bin/codex_runner.py:294`.
- **Cabeçalho de `--encadeia`.** A sonda do laudo encontrou a linha `COMMIT:` igual nos dois lados. O bloqueio é de cobertura. Os **2** casos da matriz saem com `rc 2` antes do executor, deixando passar a troca de `msg_` por `mensagem_`. O selo do Bash já tem um caso positivo que exige `app/msg_e_p.txt` no cabeçalho. A cadeia tem uso real registrado, com armação em UI-RESCISAO c1y e BO-PILULA c1. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74`, `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/tests/test_codex_pergunta.sh:1228`, `app/docs/RELATO.md:550`, `app/docs/RELATO.md:8947`.
- **Censo da árvore.** `rg` encontrou **69 linhas** com `--encadeia` em **8 arquivos**. São **19** no wrapper e na ACORDA, **23** em selos, com **16 pontos explícitos de chamada**, e **27** em documentação, das quais **22** no RELATO. O total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:117`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_pergunta.sh:1204`, `bin/tests/test_codex_n_vagas.sh:1243`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:2545`, `app/docs/RELATO.md:495`.

**Custo da fábrica.** O RELATO registra **276 turnos e 1,208% da cota** na janela de referência da 3b, das 18:09 às 19:48. Registra também dois exemplos de `rc 0` com RED lançado à mão após a cadeia deixar de armar, OS6 c19 e RAZAO c33. O `rc 0` é compatível com o contrato atual da porta. Na BO-PILULA, a porta armou e o recorte devolveu **`rc 71`** pela mensagem de commit deixada na cópia, defeito encaminhado à 3b. Horas perdidas atribuíveis aos dois bloqueios da r5 [nao verificado]. `app/docs/RELATO.md:5889`, `app/docs/RELATO.md:513`, `app/docs/RELATO.md:535`, `app/docs/RELATO.md:8947`, `bin/codex_pergunta.sh:1185`.

**DECIDIDO PELA LEI PARADA 3(c), ENTRADA-DE-OBRA e MENOS-E-MAIS: reduzir | contestavel.** O placar informado passou de **0 para 2** no mesmo `onde:` em r4 e r5. Aplicando o corte de `x_1` ao efeito direto de **0 colabs e 0 minutos por competência**, a saída é um aviso interno com os dois achados, a fatia 3 guardada em cópia e o retorno às fatias 1 e 3b. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `bin/codex_runner_compara.py:74`, `x_1_aval.txt:1`, `CLAUDE.md:175`, `CLAUDE.md:212`, `CLAUDE.md:233`, `app/docs/CORTES.md:689`.

- **Continuar** com r6 compraria o teste de cadeia válida e a paridade no caminho do anexo. Perde-se a próxima volta de construção e verificação que poderia ir para as fatias 1 e 3b. `bin/codex_runner_compara.py:74`, `app/docs/CORTES.md:689`.
- **Reduzir** adia essas duas provas e a migração para o runner único. Guarda-se o trabalho da cópia e prioriza-se a automação sobre a porta que já arma cadeias, incluindo o defeito observado na BO-PILULA. `bin/codex_runner_compara.py:74`, `app/docs/BACKLOG.md:2962`, `app/docs/RELATO.md:8947`.
- **Redesenhar** perde a continuidade com a matriz atual. Teria de demonstrar de novo os contratos de stdin, retorno e armação que o Bash e os selos já exercitam. `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/codex_pergunta.sh:1185`, `bin/tests/test_codex_pergunta.sh:1202`.

A leitura foi só em cópia. A identidade Git da árvore, os dois arquivos Python citados e a execução integral da matriz e do RED da r5 no hash pedido ficaram [nao verificado].

## 17/12 15:39 · sessao 73864ee2ca0a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/motor_calculo_v2.py:3072

## 1. Já faz?

| Caso | O que a main faz |
|---|---|
| **Controles 1–6, 8, 9 e 11** | O aval de 11/12 registra paridade na main. Os valores individuais e a repetição nesta cópia estão [nao verificado]. [app/docs/PROMPTS.md:3756] |
| **Pausa batida em par longo** | Já recorta a pausa reconhecida à janela efetiva, desconta o gozo e consegue indenizar `60/20 → 40` e `60/45 → 15` em 12x36 e Comercial, nas duas flags, quando o par passa pelos gatilhos desses ramos. O noturno também consome a janela reconhecida. [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:3061] [app/ponto/motor_calculo_v2.py:3525] |
| **Caso 12, pré-assinalada com flag `False`** | Erra. O juiz expõe o cadastro e a flag, mas o motor indeniza pelo mínimo e pelo gozo batido. Sem batida, falta o desconto da duração ou da interseção da janela fixa. Há controle da main que espera `I=60` no par de 12 h. A falha chega à lavra e ao mensal. [app/ponto/juiz_batida.py:389] [app/ponto/juiz_batida.py:433] [app/ponto/motor_calculo_v2.py:925] [app/ponto/motor_calculo_v2.py:3072] [app/ponto/tests/test_he_intra_dobrada.py:77] [app/ponto/services/dia_pago.py:210] [app/ponto/services/fechamento.py:1244] |
| **Pausa do dia, par curto e batida a menor** | O vínculo já lê as pausas do DNA. O motor ainda parte do cadastro nominal e o leitor nominal pode cair no template para override unitário ou falha. No 12x36, um par de 330 min pode conservar os 330 mesmo com 60 min de pausa reconhecida. Com ajuste aplicável, `30/20 → 10` pode virar `40`. `60/50 → 10` pode virar `0` pelo corte de 10 min. [app/escala/models.py:1305] [app/ponto/juiz_batida.py:165] [app/ponto/motor_calculo_v2.py:935] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:69] [app/docs/LEIS.md:80] |
| **Caso 14, intervalo** | Erra quando recebe um par efetivo de 540 min, previsto de 240 e cadastro de zero. A main só usa a duração efetiva em lugar do previsto quando o previsto é vazio. O controle cobra **60 min devidos** e **zero indenizado** na hipótese `False` do contrato. A apuração de um período aberto retorna antes da valoração. [app/docs/BACKLOG.md:2900] [app/escala/models.py:6] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3044] |
| **Caso 15, destinatário do déficit** | Erra no Partido quando calcula um déficit por vão e credita cada sucessor. O contrato pede `I=0/0/30` para os blocos `240/105/135`, com 60 devidos e 30 gozados. A atribuição e o total são duas medidas: se sair `0/45/45`, há déficit fora do portador e também 60 min a mais na rubrica. A saída da fixture histórica nesta cópia está [nao verificado]. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:3253] |
| **Noturno, dobra e troca de vínculo** | A main já desconta do noturno a janela batida recebida. O controle sem batida mantém `420` onde o contrato com janela pré-assinalada pede `360`. Uma dobra pode ter HE100 coincidente e ainda carregar I indevida. O calculador já escolhe o vínculo por dia, mas ainda deriva I pela sua própria régua de mínimo e gozo. [app/ponto/tests/test_noturno_desconta_intervalo.py:50] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/alimentacao.py:492] [app/ponto/calculador/regras.py:850] |

O recorte mede a valoração da pausa que chega pela porta atual. Órfã do caso 7, cauda do caso 10, fecho/C9 do caso 14, tolerância do caso 13 e HE por jornada têm encaminhamento próprio. O `540/0/540` é controle separado da virada de vínculo. A candidata c53 foi referência dos cenários. Sua execução está [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/PROMPTS.md:3916] [app/docs/BACKLOG.md:2900] [app/ponto/tests/test_ramo2_heranca_vao.py:437]

## 2. Quanto afeta? Sonda para o shell do tenant

O dado histórico é **B1: 207 jornadas, 74 colabs** e **B2: 93 jornadas, 43 colabs**. A interseção, a união da obra revista, os minutos por competência e o dinheiro errado no TXT vigente estão [nao verificado]. A sonda usa as empresas **2, 3 e 4**, o corte de cada empresa e o universo do fechamento. [app/docs/BACKLOG.md:2900] [app/ponto/services/fechamento.py:505] [app/ponto/services/fechamento.py:832]

| Classe | O que os minutos significam |
|---|---|
| `a_I_false` | I publicada pela main em jornada com declaração de pausa, sem pausa batida reconhecida e com flag `False`. **Rubrica de dinheiro.** [app/docs/LEIS.md:79] [app/folha/export.py:462] | [nao verificado]
| `b_desconto_pre` | Desconto esperado do cadastro menos desconto publicado. Muda trabalhadas e pode mover dinheiro em noturno ou HE/dobra. `d_noturno_com_posicao` quantifica o efeito direto no relógio pela função do motor. Duração sem posição fica sem delta de noturno atribuído. [app/docs/LEIS.md:82] [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:1994] | [nao verificado]
| `c_portador` | I publicada fora do período após o último vão reconhecido. **Exibição por período** quando o total e os consumidores monetários ficam iguais. `c_portador_com_dobra_ou_ft` assinala as jornadas que exigem conferir HE100/noturno. A diferença no total de I aparece em `d_valor_I` ou em `a_I_false`. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/regras.py:398] | [nao verificado]
| `d_*` e `p_*` | `d_valor_I` mede diferença na rubrica. `d_desconto_batido` mede pausa reconhecida dentro do par que a main descontou a menor. `d_piso_par` mede diferença no devido, com efeito monetário quando também muda I. `p_*` indica condição que pede conferência, como ajuste de 30 min, fonte do dia indisponível ou geometria sem valoração. [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:3530] |

O bloco chama o cálculo real em memória e observa os argumentos e os períodos que ele já produziu. Para a resposta do contrato que falta na main, lê as janelas pelo vínculo e pelo DNA, a duração por `intervalo_cadastrado(..., cadastro=True)` e a flag no tipo do vínculo daquele dia. O esperado aplica apenas o contrato da pausa sobre esses dados. O cadastro de 30 min, sozinho, deixa a validade do ajuste [nao verificado]. O DNA lido na cópia congela marcos e modo. A flag e o número da duração vêm do cadastro associado em leitura. [app/ponto/services/fechamento.py:627] [app/ponto/services/fechamento.py:965] [app/escala/alimentacao.py:240] [app/escala/models.py:1305] [app/ponto/juiz_batida.py:136] [app/ponto/management/commands/gerar_celulas.py:89] [app/docs/LEIS.md:80]

O relatório traz `txt_vigente` por empresa e estratifica cada classe por entrega. `I_errada_foto_conciliada` exige que a linha vigente, o mensal gravado e os dias lavrados conciliem com a base recalculada e que o devido medido mude a rubrica. O TXT agrega por matrícula e rubrica, então essa prova é mensal. Divergência sem conciliação e falta de prova para outras rubricas seguem [nao verificado]. [app/folha/export.py:224] [app/folha/export.py:462] [app/folha/export.py:668] [app/folha/export.py:841] [app/ponto/models.py:318]

```python
exec(r"""
import sys
bytecode_anterior = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import os
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import vinculo_do_dia
from escala.models import piso_intervalo_art71
from folha.export import (
    _rubricas_map, competencia_entregue, montar_linha_10, partes_da_linha,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import fechamento as fech
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso

ANO, MESES, EMPRESAS = 2026, (9, 10, 11), (2, 3, 4)
LOTE, EPS = 24, 0.001
RECORTE = MotorBase._intervalos_na_janela
MINUTOS = MotorBase._intra_real
APURAR = fech.apurar_por_fatia
CLASSES = (
    "a_I_false", "b_desconto_pre", "c_portador",
    "c_portador_com_dobra_ou_ft", "d_valor_I", "d_piso_par",
    "d_desconto_batido", "d_noturno_com_posicao",
    "p_ajuste_30", "p_cadastro_nominal_difere", "p_sem_declaracao",
    "p_abaixo_piso_juiz", "p_geometria", "p_sem_vinculo", "p_perfil",
)

class Limite(BaseException):
    pass

def parar(*_):
    raise Limite()

# app/ponto/services/fechamento.py:398,965 e app/ponto/motor_calculo_v2.py:2742
def observador(destino):
    def observar(colab, ini, fim, batidas, escalas, celulas, montar, **kw):
        partes = {}
        with ExitStack() as pilha:
            def montar_observado(*args, **kwargs):
                motor = montar(*args, **kwargs)
                calcular = motor.calcular_periodo

                def observar_par(entrada, saida, intervalos=(), **kwargs):
                    p = calcular(entrada, saida, intervalos, **kwargs)
                    partes[id(p)] = (p, motor, tuple(intervalos or ()))
                    return p

                pilha.enter_context(patch.object(motor, "calcular_periodo", observar_par))
                return motor

            ap = APURAR(colab, ini, fim, batidas, escalas, celulas, montar_observado, **kw)
        destino[colab.pk] = colab, ini, fim, escalas, celulas, ap.resultado, partes
        return ap
    return observar

# app/escala/models.py:1305 e app/ponto/juiz_batida.py:136
def cadastro(ec, dia, celulas):
    tipo = ec.tipo_escala
    cel = celulas.get((ec.colaborador_id, dia))
    pausas = ec.pausas_do_dia(dia, celulas=celulas)
    livre = ((cel.dna or {}).get("intervalo_livre") if cel is not None
             else tipo._intervalo_livre())
    duracao = not pausas and livre is True
    minutos, _ = intervalo_cadastrado(
        tipo, cadastro=True, pausas=None if duracao else pausas,
    )
    janelas = ()
    if pausas:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        marcos = montar_lampadas(dia, hi, hf, pausas=pausas)
        if not marcos:
            raise ValueError("marcos_da_pausa")
        instantes = [localizar(datetime.fromisoformat(m["instante"])) for m in marcos[1:-1]]
        janelas = tuple(zip(instantes[::2], instantes[1::2]))
    return minutos, janelas, duracao, tipo.intervalo_indenizavel

# app/ponto/turnos.py:485,530 e app/ponto/motor_calculo_v2.py:2656
def vaos_do_motor(motor):
    bons, curtos = set(), set()
    for turno in motor._turnos_juiz_calc:
        bons.update((localizar(a), localizar(z)) for a, z in intervalos_do_turno(turno))
        curtos.update((localizar(a), localizar(z)) for a, z in pausas_abaixo_do_piso(turno))
    return bons, curtos

def medir(captura):
    col, ini, fim, escalas, celulas, resultado, partes = captura
    grupos, atuais, devidos, linhas = defaultdict(list), {}, {}, []
    ft = {id(p) for p in resultado.periodos_ft}
    juizes = {}
    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada[id(p)]
        if ini <= dia <= fim:
            grupos[dia].append(p)

    for dia, grupo in sorted(grupos.items()):
        ps = sorted(grupo, key=lambda p: p.entrada)
        i = atuais[dia] = sum(float(p.minutos_intrajornada_indenizada or 0) for p in ps)
        devidos[dia] = None

        def anotar(classe, minutos=None):
            linhas.append((classe, dia, minutos))

        if any(p.saida is None or p.efetivo_entrada is None or p.efetivo_saida is None
               or p.efetivo_saida <= p.efetivo_entrada for p in ps):
            anotar("p_geometria")
            continue
        if any(p.efetivo_saida > q.efetivo_entrada for p, q in zip(ps, ps[1:])):
            anotar("p_geometria")
            continue
        ec = vinculo_do_dia(col.pk, dia, escalas, celulas=celulas)
        if ec is None or ec.tipo_escala is None:
            anotar("p_sem_vinculo")
            continue

        cad, janela, duracao, indenizavel = cadastro(ec, dia, celulas)
        ms = [partes[id(p)][1] for p in ps]
        brutos = internos = gozo = noturno_delta = 0.0
        portadores, bons, curtos = [], set(), set()
        tem_batida = False
        for p, m in zip(ps, ms):
            if m not in juizes:
                juizes[m] = vaos_do_motor(m)
            bons.update(juizes[m][0])
            curtos.update(juizes[m][1])
            e, s = p.efetivo_entrada, p.efetivo_saida
            base = p.saida_da_base_da_he or s
            brutos += (base - e).total_seconds() / 60
            internos += MINUTOS(p.intervalos_do_motor)
            dentro_base = RECORTE(e, base, p.intervalos_do_motor)
            gozo += MINUTOS(dentro_base)
            portadores.extend((z, p) for _, z in dentro_base)
            tem_batida |= bool(partes[id(p)][2])

        gaps = {(p.saida, q.entrada): q for p, q in zip(ps, ps[1:])}
        for vao in gaps.keys() & bons:
            gozo += MINUTOS((vao,))
            portadores.append((vao[1], gaps[vao]))
            tem_batida = True

        cortados = {v for v in curtos if v in gaps or
                     any(p.entrada <= v[0] < v[1] <= p.saida for p in ps)}
        if cortados:
            anotar("p_abaixo_piso_juiz", MINUTOS(cortados))

        desconto = sum(float(p.intra_descontada or 0) for p in ps)
        pre = not indenizavel and cad > 0 and not tem_batida and not cortados
        if pre:
            if i > EPS:
                anotar("a_I_false", i)
            # L-032: duração uma vez no dia, ou interseção das janelas posicionadas.
            d = 0.0
            for p, m in zip(ps, ms):
                e, s = p.efetivo_entrada, p.efetivo_saida
                recorte = RECORTE(e, s, janela)
                d += MINUTOS(recorte)
                if recorte:
                    relogio, _ = m.calcular_noturnas(e, s, recorte)
                    noturno_delta += relogio - p.minutos_noturnos_relogio
            if duracao:
                d = min(cad, sum((p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                                 for p in ps))
            if abs(d - desconto) > EPS:
                anotar("b_desconto_pre", d - desconto)
            if abs(noturno_delta) > EPS:
                anotar("d_noturno_com_posicao", noturno_delta)
        elif internos - desconto > EPS:
            anotar("d_desconto_batido", internos - desconto)

        m = ms[0]
        previsto = m._previsto_do_dia(dia) or 0
        piso = piso_intervalo_art71(max(previsto, brutos))
        nominal = m.intrajornada_cadastrada
        if (tem_batida or pre or indenizavel) and cad != nominal:
            anotar("p_cadastro_nominal_difere", cad - nominal)

        # app/docs/LEIS.md:79,80,154. O piso vem da função dona.
        # O saldo diário abaixo é o gabarito do contrato, em cima do gozo entregue.
        if any(x._intra_do_perfil is not None for x in ms):
            anotar("p_perfil")
        elif pre:
            devidos[dia] = 0.0
        elif cortados or (tem_batida and not portadores):
            pass  # A valoração desta geometria fica indeterminada.
        elif not tem_batida and not indenizavel and piso:
            anotar("p_sem_declaracao")
        elif cad == 30 and piso > 30:
            anotar("p_ajuste_30", max(0.0, cad - gozo) - i)
        else:
            devidos[dia] = max(0.0, max(cad, piso) - gozo)

        if len(ps) == 1 and previsto and cad != 30:
            devido_main = m._intra_minima(ps[0].efetivo_entrada, brutos)
            if piso > max(cad, devido_main):
                anotar("d_piso_par", piso - devido_main)

        esperado = devidos[dia]
        if esperado is not None and abs(esperado - i) > EPS and not (pre and i > EPS):
            anotar("d_valor_I", esperado - i)
        if esperado is not None and esperado > EPS and portadores and len(ps) > 1:
            portador = max(portadores, key=lambda item: item[0])[1]
            fora = sum(p.minutos_intrajornada_indenizada for p in ps if p is not portador)
            if fora > EPS:
                anotar("c_portador", fora)
                if any(id(p) in ft or p.hora_extra_100 or p.minutos_extra_100_feriado
                       for p in ps):
                    anotar("c_portador_com_dobra_ou_ft", fora)
    return linhas, atuais, devidos

def matricula(codigo):
    return (codigo or "").strip().zfill(10)

# app/folha/export.py:224,668,841,1109
def ler_txt(empresa, mes):
    reg = competencia_entregue(empresa.pk, mes, ANO, registro=True)
    rubricas = _rubricas_map(empresa) if reg else {}
    rub = rubricas.get("intrajornada_diurna")
    codigo = str(rub.codigo_fopag).zfill(4) if rub else None
    valido = bool(rub and rub.tipo == "horas" and sum(
        str(r.codigo_fopag).zfill(4) == codigo for r in rubricas.values()
    ) == 1)
    valores, presentes = Counter(), set()
    comp = f"{ANO}{mes:02d}"
    for linha in reg.conteudo.splitlines() if reg else ():
        lida = partes_da_linha(linha)
        if lida is None:
            valido = False
        elif lida["reg"] == "10":
            if lida["competencia"] != comp:
                valido = False
                continue
            chave = lida["matricula"]
            presentes.add(chave)
            if lida["rubrica"] == codigo:
                valores[chave] += lida["valor"]
    return reg, valido, comp, codigo, presentes, valores

def conferir_foto(txt, col, codigos, atual, devido, mensal, gravado, dias):
    reg, valido, comp, rub, presentes, valores = txt
    if not reg:
        return "sem_txt_vigente", None
    mat = matricula(col.codigo_dominio)
    if mat not in presentes:
        return "sem_linha_colab_no_txt", None
    if not valido or codigos[mat] != 1 or None in devido.values():
        return "I_nao_verificada", None

    def em_txt(horas):
        linha = montar_linha_10(mat, comp, rub, "horas", horas, 0)
        return partes_da_linha(linha)["valor"]

    hoje = em_txt(mensal)
    alvo = em_txt(round(sum(devido.values()) / 60, 2))
    foto = valores[mat]
    if foto == alvo:
        return "I_txt_igual_devido_medido", 0.0
    if (gravado is not None and em_txt(gravado) == hoje == foto
            and em_txt(round(sum(atual.values()) / 60, 2)) == hoje
            and set(devido) <= dias.keys()
            and all(em_txt(h) == em_txt(atual.get(d, 0.0) / 60) for d, h in dias.items())):
        return "I_errada_foto_conciliada", (alvo - foto) * 0.6
    return "I_txt_diverge_sem_conciliacao", None

def acumular(baldes, chave, pk, dia, minutos):
    cel = baldes.setdefault(chave, [set(), set(), 0.0, 0.0, 0])
    cel[0].add((pk, dia))
    cel[1].add(pk)
    if minutos is None:
        cel[4] += 1
    else:
        cel[2] += minutos
        cel[3] += abs(minutos)

def rodar_lote(mes, emp, ids, txt, codigos, rel):
    capturas = {}
    try:
        with transaction.atomic(), patch.object(fech, "apurar_por_fatia", observador(capturas)):
            base = fech.recalcular_fechamento_mes(
                mes, ANO, empresa_id=emp, colaborador_ids=ids, somente_leitura=True,
                calcular_devido=True, lavrar_dias_pagos=False, retornar_objeto=True,
                propagar_falha=True,
            )
            gravados = dict(FechamentoMensal.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids
            ).values_list("colaborador_id", "horas_intra_indenizada"))
            dp = defaultdict(dict)
            for pk, dia, horas in DiaPago.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids, versao="motor"
            ).values_list("colaborador_id", "data", "horas_intra_indenizada"):
                dp[pk][dia] = dp[pk].get(dia, 0.0) + horas
    except Exception as erro:
        if len(ids) == 1:
            rel["erros"][ids[0]] = "recalculo_" + type(erro).__name__
        else:
  

[truncado em 20000 de 27699 caracteres]

## 17/12 15:37 · sessao aff9027f3326 · O317 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/portas/regen_exportada.py:274

## 1. Já faz duas lavras?

**Sim, há dois caminhos para lavrar o mesmo par colaborador–competência.** O lote planta pela porta oficial. A batida nova agenda o mensal dos dias julgados no `on_commit`. Se o par é de competência entregue e o lote registra plantio, a REGEN chama o mesmo recalculador dentro da transação. Quando um dia julgado cai na competência da REGEN e ambos os caminhos passam pelas cercas, o callback volta ao mesmo escritor após o commit. Uma célula alterada pela REGEN pode ainda originar outro pedido, inclusive durável. A cadeia está na cópia fornecida. A identidade da ref `main` está [nao verificado]. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:223` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:411`

| Superfície | O que a segunda passagem pode fazer |
|---|---|
| Mensal | Recalcula e **sobrescreve** as cifras, além de atualizar os carimbos. Com os mesmos insumos, repete a conta. O callback pós-commit relê o estado, de modo que igualdade das cifras em todo ato não está provada. Mudança efetiva atribuível à segunda passagem [nao verificado]. `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:2188` |
| `DiaPago motor` | Apaga e recria o conjunto da mesma chave, inclusive a linha de ajuste. Há duas escritas possíveis sobre o mesmo conjunto, sem acúmulo de duas diárias pela lavra. A REGEN também aplica o retrato de grade depois da sua lavra. Igualdade dos valores finais das diárias [nao verificado]. `app/ponto/services/fechamento.py:1425` · `app/ponto/services/dia_pago.py:389` · `app/ponto/services/dia_pago.py:393` · `app/ponto/portas/regen_exportada.py:283` |
| Pauta e aviso ao DP | O lote publica ou reaproveita a própria Pauta, com movimento ou sem movimento. O recálculo por evento pode publicar outra Pauta **se detectar nova diferença nas cifras gravadas**. Sem diferença, sai antes de publicar. A escrita de Pauta atualiza o contador do destinatário. Duplicação efetiva de Pauta ou de notificação [nao verificado]. `app/chamados/services/passivo_validado.py:184` · `app/chamados/services/passivo_validado.py:282` · `app/chamados/services/passivo_validado.py:538` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1522` · `app/pautas/services.py:203` |

**Custo de referência:** o próprio código registra **122 ms no p50 e 243 ms no p95 por colaborador**, em 12 amostras da competência 09. Isso dá aproximadamente **0,0020 e 0,0041 minuto** por recálculo nessa amostra. O custo da segunda lavra da O317, por competência e com escrita, está [nao verificado]. `app/ponto/registro_batida.py:242`

## 2. Quanto afeta e sonda

O recorte histórico tem **121 perguntas em 64 mensais entregues expostos se o passivo for aplicado**. Os **735** em exportadas e os **381 plantios / 638 recusas em 1.019** são medidas de outro recorte. Colaboradores distintos afetados pela B1 hoje, pares com segunda lavra consumada e minutos de folha errados atribuíveis à B1 estão [nao verificado]. `app/docs/RELATO.md:27` · `app/docs/BACKLOG.md:1808` · `app/docs/BACKLOG.md:3337`

Cole o bloco no shell Django do tenant `juliani`, já conectado como `leitor`, com `PYTHONDONTWRITEBYTECODE=1` desde a inicialização do shell. O bloco usa o `classificar` chamado por `reparar`, a admissão de dia do lote e as cercas existentes. Ele exige transação `READ ONLY` e emite JSON com contagens, competências e IDs internos. O comando de gestão grava arquivo até no dry. Execução do bloco no tenant [nao verificado]. `bin/sonda_leitura.sh:228` · `bin/sonda_leitura.sh:235` · `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:371` · `app/chamados/management/commands/materializar_passivo_validado.py:113`

`pauta` é o encaminhamento ao DP das duas classes fora do plantio. `pauta_se_regen_ok` é um subconjunto de `exportada` e conta a rota que pode criar ou reaproveitar Pauta após plantio e REGEN. `recusada` conta os vetos detectáveis na leitura. `dupla_lavra_exposta` conta pares entregues, fora da GUARDA, no universo mensal e com ao menos um slot sem impedimento de nova batida na prévia. A confirmação depende do plantio sob trava, da geometria e do commit. A cronometragem mede uma derivação em leitura por par exposto sobre o retrato atual. O tempo efetivo com escrita vem como `null`. `app/docs/BACKLOG.md:1808` · `app/chamados/services/passivo_validado.py:59` · `app/chamados/services/passivo_validado.py:414` · `app/chamados/services/passivo_validado.py:439` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:626` · `app/ponto/services/fechamento.py:647` · `app/ponto/services/fechamento.py:1875`

```python
import io
import json
import logging
import sys
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache
from time import perf_counter

sys.dont_write_bytecode = True


def sondar():
    from django.db import connection, transaction
    from django.utils import timezone

    from chamados.juizes import _dia_de_turno_da_pergunta, pergunta_respondida
    from chamados.models import DecisaoPergunta
    from chamados.services import materializacao as mat
    from chamados.services import passivo_validado as lote
    from folha.export import competencia_entregue
    from ponto.janelas import competencia_fechada
    from ponto.registro_batida import colisoes_tipo_oposto
    from ponto.services import fechamento as mensal

    destinos = ("aberta", "exportada", "pauta", "recusada")
    por_comp = defaultdict(lambda: defaultdict(set))
    geral = defaultdict(set)
    expostos = defaultdict(set)
    minutos = defaultdict(float)
    medidos = defaultdict(int)
    entrega = lru_cache(None)(competencia_entregue)

    @lru_cache(None)
    def no_mensal(empresa_id, colab_id, mes, ano):
        return mensal.universo_da_competencia(mes, ano, empresa_id).filter(pk=colab_id).exists()

    def contar(comp, destino, p, c):
        item = (p.pk, c.empresa_id, c.pk, comp)
        por_comp[comp][destino].add(item)
        geral[destino].add(item)

    def totais(itens):
        return {
            "perguntas": len({pid for pid, _, _, _ in itens}),
            "colabs": len({cid for _, _, cid, _ in itens}),
            "competencias": len({comp for _, _, _, comp in itens if comp is not None}),
            "pares_com_competencia": len({
                (eid, cid, comp) for _, eid, cid, comp in itens if comp is not None
            }),
        }

    def resumo(baldes):
        out = {d: totais(baldes.get(d, set())) for d in destinos}
        out["pendentes"] = totais(set().union(*(baldes.get(d, set()) for d in destinos)))
        out["pauta_se_regen_ok"] = totais(baldes.get("pauta_se_regen_ok", set()))
        return out

    with transaction.atomic(durable=True):
        with connection.cursor() as cur:
            cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cur.execute(
                "SELECT current_user, current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cur.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                raise RuntimeError("envelope divergente")

        agora = timezone.now()
        for p, classe, slot in lote.classificar(com_slot=True):
            if classe == lote.CLASSE_COM_REGISTRO:
                continue

            c = p.disputa.colaborador
            ts = slot.ts if slot is not None else None
            ancora = mat._dia_do_plantio(p, ts)
            if classe in lote.FORA_DO_ESCOPO:
                comp = lote._competencia(ancora, c.empresa) if ancora else None
                contar(comp, "pauta", p, c)
                continue

            dia, veto = lote._dia_admitido_no_lote(p, ancora, slot)
            if veto or dia is None:
                contar(None, "recusada", p, c)
                continue
            comp = mes, ano = lote._competencia(dia, c.empresa)

            if (mat._k6_que_barra(c, (p,)) or mat._data_em_disputa(p)
                    or not pergunta_respondida(DecisaoPergunta.composta(p))):
                contar(comp, "recusada", p, c)
                continue

            existente, retratada = mat._batidas_na_janela_do_plantio(c, ts, slot.tipo)
            slot_livre = existente is None and not retratada
            dia_turno = _dia_de_turno_da_pergunta(p) if p.tipo_resposta == "hora" else None
            if slot_livre and competencia_fechada(c, ts, data_turno=dia_turno):
                contar(comp, "recusada", p, c)
                continue

            entregue = entrega(c.empresa_id, mes, ano)
            contar(comp, "exportada" if entregue else "aberta", p, c)
            if not entregue:
                continue
            contar(comp, "pauta_se_regen_ok", p, c)
            if not slot_livre or comp in mensal.GUARDA_COMPETENCIA:
                continue
            _, opostas = colisoes_tipo_oposto(c, ts, slot.tipo, com_batidas=True)
            if not opostas and no_mensal(c.empresa_id, c.pk, mes, ano):
                expostos[comp].add((c.empresa_id, c.pk))

        for (mes, ano), pares in sorted(expostos.items()):
            for eid, cid in sorted(pares):
                inicio = perf_counter()
                leitura = mensal.recalcular_fechamento_mes(
                    mes, ano, empresa_id=eid, colaborador_ids=[cid],
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                minutos[mes, ano] += (perf_counter() - inicio) / 60
                medidos[mes, ano] += int(cid in leitura)

    detalhes = {}
    comps = sorted(por_comp, key=lambda comp: (comp is None, comp or (0, 0)))
    for comp in comps:
        chave = f"{comp[1]:04d}-{comp[0]:02d}" if comp else "sem_competencia"
        pares = expostos.get(comp, set())
        detalhes[chave] = {
            **resumo(por_comp[comp]),
            "dupla_lavra_exposta": {
                "pares": len(pares),
                "colabs": len({cid for _, cid in pares}),
                "ids_empresa_colab": sorted(pares),
            },
            "pares_com_motor_lido": medidos.get(comp, 0),
            "minutos_motor_em_leitura": round(minutos.get(comp, 0), 6),
        }

    return {
        "total": resumo(geral),
        "por_competencia": detalhes,
        "pares_expostos": sum(map(len, expostos.values())),
        "colabs_expostos_distintos": len({cid for pares in expostos.values() for _, cid in pares}),
        "pares_dupla_lavra_confirmada": None,
        "minutos_lavra_extra_com_escrita": None,
        "minutos_de_folha_exportados_errados_pela_B1": None,
    }


nivel_anterior = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        resultado = sondar()
except Exception:
    print('{"sonda_incompleta":1}')
    raise SystemExit(1) from None
finally:
    logging.disable(nivel_anterior)

print(json.dumps(resultado, sort_keys=True))
```

## 3. A saída menor existe?

**O menor corte é na origem do despacho, por chave coberta pela REGEN.** Retirar a chamada da REGEN perde o recálculo que fornece o antes/depois à Pauta do ato e deixa de executar o retrato de grade. Retirar a chamada genérica da batida perde o mensal em competência livre e pode perder outra competência julgada. Retirar só o pedido da célula deixa vivo o callback da batida. A forma menor a provar é conservar a REGEN como dona da chave que ela efetivamente lavrou e omitir somente os pedidos redundantes daquela chave neste ato. `apos_julgar` já entrega os dias tocados. O retorno do escritor informa se lavrou, enquanto `regen['mudou']` informa se o hash mudou. `app/chamados/services/passivo_validado.py:526` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/portas/regen_exportada.py:310` · `app/ponto/portas/celula.py:565` · `app/ponto/services/fechamento.py:652`

**Para a B1 medida até aqui, eu descartaria o `ContextVar` e o coordenador de `x_3`.** A candidata estende a deduplicação à competência livre e passa a capturar qualquer pedido do mesmo colaborador registrado dentro do contexto. Ao passar `apos_julgar`, também tira a regeneração da rota de pedido mensal durável quando há cobrança viva e redespacha os dias por callback. Essa troca de entrega merece prova própria, inclusive para a competência vizinha. A documentação da cópia pede a solução na origem e custo explícito para mecanismo novo. `app/ponto/services/fechamento.py:2145` · `app/ponto/services/fechamento.py:2211` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:405` · `CLAUDE.md:175` · `CLAUDE.md:233` · `x_3_diff_b1.patch` [nao verificado quanto à execução]

## 4. Vermelhos de `x_4`

| Casos | Diagnóstico |
|---|---|
| `c32_red_batida_serializa` | **Fixture AST.** Ela extrai `recalcular_por_evento` e injeta os globais à mão. A candidata passou a ler `_LAVRAS_DO_ATO` antes de agendar. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:172` · `x_4_vermelhos.txt:19` |
| `reparar_none` e `_trabalhar_o_par_none` | **Fixture AST e assinatura.** O primeiro tem controle positivo que chega ao `with` novo, mas o loader seleciona funções e classes e não carrega o import do coordenador. `AtoDoPlantioMudou` aparece durante o tratamento da exceção. O segundo chama diretamente a função com a assinatura antiga e o `TypeError` vem antes da guarda de `hoje`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:30` · `app/ponto/tests/test_cadastro_futuro_c5e.py:236` · `app/ponto/tests/test_cadastro_futuro_c5e.py:241` · `x_4_vermelhos.txt:31` |
| Razão sem banco, `agrupa`, `geracao_publica` e `lavra_isolada` | **Fixture AST.** Os três `NameError` batem com o mesmo global ausente no ambiente que extrai a função. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:74` · `x_4_vermelhos.txt:36` |
| Razão sem banco, `anotacao`, `retroativa_exportada`, `retroativa_trancada`, `entrada`, `regeneracao_frota`, `regeneracao_pos_commit` e `saida` | **Compatíveis com a mesma quebra da fixture.** O ambiente extrai a função e as portas capturam falhas de despacho. Isso pode deixar a fila vazia ou o gravado antigo. O nexo de cada assert sem traceback completo está [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` · `app/ponto/registro_batida.py:244` · `app/ponto/portas/celula.py:556` · `x_4_vermelhos.txt:62` |
| Dia da batida, `overnight`, `faixa_anterior`, `primeira_entrada`, `outro_lado_do_corte` e `saida_com_dia_forte` | **Fixture AST.** O ambiente recria o lote e injeta módulos falsos. O import do coordenador fica fora da extração. `RegenRecusadaDoPar` aparece no tratamento em cascata. `app/chamados/tests/test_dia_batida_c1.py:67` · `app/chamados/tests/e4_apoio.py:52` · `x_4_vermelhos.txt:42` |
| C1 entregue, C4 rollback, C5 vizinha e C6 concorrência | **Fixture de integração Domínio.** A empresa de teste é criada sem integração. O comando, depois de `reparar`, tenta montar o TXT parcial dos pares exportados que mudaram e exige a integração. Esses quatro erros deixam as asserções de lavra sem veredito. `app/chamados/tests/test_o317_passivo_pela_porta.py:46` · `app/chamados/management/commands/materializar_passivo_validado.py:140` · `app/chamados/management/commands/materializar_passivo_validado.py:285` · `app/folha/export.py:23` · `x_4_vermelhos.txt:21` |
| C3 GUARDA | **Fixture com dado duplicado.** A preparação da candidata tenta inserir `DiaPago` e bate na unicidade de dia e versão. A origem da linha que já ocupava a chave está [nao verificado]. `app/ponto/models.py:392` · `x_4_vermelhos.txt:23` |
| C2 dois dias livres | **Falha na preparação da declaração.** O helper exige `declarada`; `indeterminado` é a saída da declaração quando falta ata no juízo. Qual dos dois dias falhou e por que faltou ata estão [nao verificado]. `app/chamados/tests/test_o317_passivo_pela_porta.py:129` · `app/chamados/services/declaracao_texto.py:348` · `x_4_vermelhos.txt:60` |
| Memória E4B, `mensal_da_celula_lavrado_sob_cerca` | **Fixture AST também exposta ao global ausente.** Ela extrai `recalcular_por_evento` sem o novo global e usa `Mock` para o escritor. A causa concreta de `1 dia(s) recusado(s)` e do `PicklingError` está [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:197` · `app/chamados/tests/test_e4b_c4v7_memoria.py:206` · `x_4_vermelhos.txt:57` |
| Linhas avulsas `RuntimeError`, `NameError` e `ImportError` | Há falha de recálculo injetada de propósito no E5 e há fixtures que substituem `django.db` por um objeto sem `IntegrityError`. A atribuição das linhas avulsas a testes individuais está [nao verificado]. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:105` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:81` · `x_4_vermelhos.txt:1` |

## 5. Decisão pelo aval

**De 0 a 9 colaboradores distintos afetados, com zero dinheiro errado já exportado, reduzir a lista ao DP ou aviso. Com 10 ou mais, ou dinheiro errado já exportado, seguir o rito do laço.** Os 64 mensais históricos dão a exposição daquele recorte. A contagem atual de colaboradores e a condição de dinheiro exportado continuam [nao verificado]. `x_1_aval.txt:1` · `CLAUDE.md:214` · `CLAUDE.md:233` · `app/docs/RELATO.md:27`

**Recomendação agora: reduzir o trabalho à sonda, sem abrir outra volta da candidata.** Se o resultado satisfizer o limite inferior e confirmar zero dinheiro errado já exportado, a saída é lista ou aviso. Se cruzar o limite, minha recomendação para o laço é **redesenhar na origem**, com prova de uma lavra efetiva após o commit e preservação dos efeitos da competência vizinha. `x_1_aval.txt:1` · `CLAUDE.md:175` · `CLAUDE.md:235` · `app/docs/BACKLOG.md:1808` · `app/ponto/portas/celula.py:1387`

## 17/12 15:35 · sessao 4738a84c392e · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a reducao automatica do item (2) e aguardar o pouso do wrapper para a escrita | onde: CLAUDE.md:162–170,303–305 [nao verificado]

**1. Citações e limite.** A linha 214 está no item (c) e traz o gatilho LACO-SUITE. A decisão entre continuar, reduzir ou redesenhar está nas linhas 215–216. A linha 233 abre a ENTRADA-DE-OBRA. A pergunta 2 está nas linhas 235–236 e pede **colabs e dias medidos**. O aval acrescenta minutos por competência, com medição pela função real. O limiar numérico coincide, mas a condição viva é **abaixo de 10 colabs e sem dinheiro errado já exportado**. A saída escrita na pergunta 2 é correção de cadastro ou lista ao DP. O aviso aparece nas perguntas 1 e 3. (CLAUDE.md:205–218,233–238,29–30; anexo x_1_aval.txt:1) [nao verificado]

**2. O que o limite pode reduzir.**

- **Dinheiro errado em competência ABERTA.** Se o achado prova que a volta grava dinheiro errado, bloqueia o pouso mesmo com um colab. A cura segue DINHEIRO item 1 e, quando couber, ESPELHO-ONLINE. Nesse rito, a lista ao DP registra o efeito da correção. Tocar o gravado de exportada ou praticar outro ato da PARADA 2 exige `!` literal. Medir para decidir o laço preserva o rito do apply. (CLAUDE.md:162–172,189–192; .claude/skills/dinheiro-e-exportacao/SKILL.md:18–39)
- **Regressão criada pela obra.** Bloqueia, assim como bug provado no caminho e entrega obrigatória ou PRONTO pendente. CADASTRO e BATIDA vão à lista do admin pela L-099. Só saldo elegível de ESTRUTURA vira fatia. MENOS-E-MAIS já manda usar trava na origem e aviso simples quando isso resolve. (CLAUDE.md:24–25,162–180; app/docs/LEIS.md:124,159; .claude/skills/cura-e-selos/SKILL.md:42–51)
- **Código já pousado.** A redução pode decidir o saldo da obra. Defeito na `main` segue pelo dono e pela prova na porta real. O encerramento da candidata da PAR deixou os defeitos já pousados com suas donas ou em obra própria. Apagar ou voltar ao HEAD arquivo usado em produção exige `!`. (CLAUDE.md:165–170,189–192; app/docs/CORTES.md:690,694)
- **Medição, LACO-SUITE e B3.** AKITA 8 exige a função real e o universo da medida. AKITA 9 exige `PAROU` com o número quando a condição literal falha. LACO-SUITE mantém o disparo pelos mesmos testes falhando na inteira em duas voltas seguidas. O B3 continua segurando o merge de mão única até uma liberação da PARADA 4. (CLAUDE.md:29–32,211–226; .claude/skills/paradas-e-avais/SKILL.md:19–34)

A lacuna que o aval preenche é **quando medir impacto no laço e quando fazer isso na primeira colheita de uma obra antiga sem ENTRADA**. Dinheiro, regressão e código pousado já têm destino. Como aplicar a régua de colabs e minutos a um laço de instrumento sem esse universo fica **[nao verificado]**. A redução automática, lida como dispensa dos bloqueios, é a divergência a devolver ao chat. (CLAUDE.md:162–180,193–221,233–238; anexo x_1_aval.txt:1)

**3. Obras anteriores a 11/12.** Estas têm registro de abertura anterior e saldo aberto na cópia, sem registro de ENTRADA localizado para a própria obra. O universo completo e a passagem por ENTRADA fora dos registros da cópia ficam **[nao verificado]**.

| Obras | Registro na cópia |
|---|---|
| O317, O10-D-PERMUTA-RECIPROCA | app/docs/BACKLOG.md:1808,2786 |
| NOTURNO-NAO-APURADO, INTERVALO-PRE-ASSINALADO-CONTRATO, DESLIGADO-PORTA-DO-CHAMADO | app/docs/BACKLOG.md:2128,2900,2350 |
| VAO-DA-JORNADA-JUIZ, PREVISTO-ZERADO-SEM-GUARDA, EC141-JORNADA-42H-1012-1110 | app/docs/BACKLOG.md:2396,1532,2010 |
| PIRAMIDE-DOS-JUIZES, CONSTRUTOR-FORA-DA-VPS-1012-0352, HOOK-STOP-9G-1012-1335 | app/docs/BACKLOG.md:2386,2955,2958; app/docs/RELATO.md:304,4119 |

MOTOR-LE-O-TURNO e TOLERANCIA-SEM-LEITOR têm ENTRADA registrada. FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO e COMPETENCIA-PAGA-UM-JUIZ têm despachos que citam ENTRADA no laço. A resposta completa à pergunta 2 nesses dois casos fica **[nao verificado]**. (app/docs/BACKLOG.md:2537,1845; app/docs/RELATO.md:2528–2530,2588–2593)

**4. Rito e selos.** A frase espera o pouso do wrapper. O corte 0950 antecipou a reescrita da própria CLÁUSULA PÉTREA, que já pousou. A ENTRADA original também já pousou. Para esta fatia nova, o wrapper da cópia ainda proíbe `CLAUDE.md` ao Codex. A fatia do wrapper segue depois da ESMERIL fatia 1. Depois da habilitação, vale mão única com opus final completo e `APROVA-DIFF` antes do merge. (app/docs/CORTES.md:687–689; app/docs/BACKLOG.md:2963; app/docs/RELATO.md:2401,9054; CLAUDE.md:297–305; bin/codex_pergunta.sh:283–290)

`test_claude_md_regras_preservadas.sh` lê o trecho pelo composto de regras e pelos hashes das linhas. `test_wrapper2_lista_fechada.sh` cobre a guarda do wrapper e o recibo, e `test_codex_pergunta.sh` tem o caso que recusa escrita em `CLAUDE.md`. Esses dois cobrem o rito de escrita. (bin/tests/test_claude_md_regras_preservadas.sh:66–75,116–128; bin/tests/test_wrapper2_lista_fechada.sh:21–45,122–143; bin/tests/test_codex_pergunta.sh:1003)

**5. Frase proposta.** Inserir no fim do item (c), imediatamente depois de ``PAREI so em lei ou `!`.`` e antes de `ENTRADA-DE-OBRA`. (CLAUDE.md:232–233)

> Antes de decidir o LACO e na proxima colheita de obra aberta antes de 11/12 sem registro de entrada, o Codex responde a pergunta 2 da ENTRADA-DE-OBRA pela funcao real, em colabs e minutos por competencia, e abaixo do limite reduz o escopo a lista ao DP ou aviso, respeitados os bloqueios e portoes vigentes.

A ressalva preserva os bloqueios já escritos. A frase e a linha no RELATO ficam para o pouso autorizado. (CLAUDE.md:162–172,301–305; anexo x_1_aval.txt:1) [nao verificado]

## 17/12 15:33 · sessao 276822ff8ca8 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: cobrir a exclusão concorrente e unificar a leitura do catálogo e dos vínculos | onde: app/escala/views.py:149

## BLOQUEIO

**A c6 fecha o caso de criação da c5 e abre o caso inverso, de exclusão.** A lista e o fragmento agora carregam os vínculos antes da primeira avaliação do catálogo. Um tipo criado antes da leitura dos vínculos entra na árvore, no contador e no painel com `q` textual, horário ou vazio. O teste novo cobre as seis combinações de rota e busca. `app/escala/views.py:114` · `app/escala/views.py:133` · `app/escala/views.py:188` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145`

**O `PROTECT` só segura o tipo enquanto existir uma referência no banco.** Depois que o Plano leu o vínculo, a edição de um vínculo pode trocar seu tipo, e a recusa de um aceite pode apagar o vínculo. Se era a última referência, a porta de exclusão pode apagar uma variante editável sem filhas antes da consulta ao catálogo. A requisição ainda tem a pessoa e o tipo antigo em memória. O caminho é demonstrável na árvore. Ocorrência em produção [nao verificado]. `app/escala/alimentacao.py:150` · `app/escala/models.py:1010` · `app/colaboradores/services/vinculo.py:276` · `app/chamados/services/acoes_chamado.py:143` · `app/colaboradores/services/vinculo.py:1035` · `app/escala/views.py:303` · `app/escala/services/cadastro_tipo.py:415`

- **Texto:** a pessoa que passou por praça e posto acessa um ID ausente em `textos` e lança `KeyError`. **Horário:** o ID ausente fica fora do recorte. **Sem `q`:** `painel=<id>` lança `KeyError` em `por_id`; sem painel, a pessoa fica no total da população e some da árvore e da soma dos contadores. O JSON monta os tipos a partir dos vínculos já carregados e escapa desse desencontro específico. `app/escala/views.py:129` · `app/escala/views.py:136` · `app/escala/views.py:143` · `app/escala/views.py:149` · `app/escala/views.py:157` · `app/escala/views.py:194` · `app/escala/views.py:226` · `app/escala/views.py:270`
- **Encerramento sem apagar:** preserva a referência. Se o fim retroativo passar a excluir o dia, a requisição em curso ainda conta o vínculo que já carregou. Fim no próprio dia é inclusivo nas duas leituras. **Consultas:** com `q`, a primeira iteração ocorre na busca; sem `q`, em `por_id`. A árvore e `uso` reutilizam o cache do mesmo `QuerySet`, com um `SELECT` de catálogo e um *prefetch* de blocos. A c6 acrescenta zero consultas em relação à c5. `app/colaboradores/services/vinculo.py:840` · `app/escala/alimentacao.py:213` · `app/escala/alimentacao.py:294` · `app/escala/views.py:142` · `app/escala/views.py:189` · `app/escala/views.py:218` · `x_6_delta_c6.txt:1`

## Conferência da obra

| Ponto | Veredito |
|---|---|
| **1. Escritores e leitores** | `_pessoas_por_tipo` produz os grupos em memória. A lista deriva `uso` com `len` e entrega os mesmos grupos ao painel. O fragmento usa a mesma view e o JSON conta as linhas que serializa do mesmo agrupador. O template lê `uso` e `grupos_painel`. A lixeira lê `editavel` e dois `Exists` sobre referências e filhas. A exclusão reconsulta e grava via `delete()`. Sobram dois `COUNT`s cadastrais na exclusão, por flag `ativa`, e uma consulta de vigência do quadro DP. São perguntas distintas da contagem diária. A memória de abertura grava no navegador. `app/escala/views.py:153` · `app/escala/views.py:189` · `app/escala/views.py:256` · `app/escala/views.py:270` · `app/escala/views.py:312` · `app/escala/services/cadastro_tipo.py:415` · `app/templates/escala/_tipos_resultado.html:23` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/_tipos_resultado.html:76` · `app/templates/escala/tipos_lista.html:115` |
| **2. Universo** | Uma pessoa por vínculo decidido no dia. Afastado ou desligado entra se ainda tiver vínculo decidido. O desligamento fecha os ativos já começados, conserva o último dia e pode deixar um vínculo futuro cadastrado. Sem vínculo decidido, a pessoa fica fora. Entre dois vínculos vence a geradora válida da célula, mesmo se for de outro **tipo**. Geradora de outra **pessoa**, futura ou encerrada antes do dia deixa a pessoa fora mesmo com concorrente. Sem geradora, vence o maior par `(ativa, data_inicio)` entre os vigentes. A geradora inativa sem fim ainda pode responder pela célula na regra existente. `app/escala/views.py:114` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:213` · `app/escala/alimentacao.py:281` · `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853` |
| **3. Filtro** | Praça **E** posto do vínculo decidido, depois `q`. Posto inválido ou inexistente zera as pessoas e fica com o valor recebido no chip. Posto vazio ou `todos` desliga esse corte. `q` só com espaços é descartado. Texto casa trecho contínuo em maiúsculas, preserva acento e trata aspas literalmente. A querystring é codificada. O `q` textual casa nome, CPF ou texto da escala. Um ou dois dígitos ASCII até 23 ativam só a faixa do início, conforme a regra do JS antigo. A busca antiga dobrava acentos e aceitava termos separados. `app/core/filtro.py:68` · `app/core/filtro.py:181` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/core/filtro.py:232` · `app/escala/views.py:95` · `app/escala/views.py:129` · `app/static/js/hasner-filter.js:4` |
| **4. Partial compartilhado** | O Plano, o drawer do Holerite e o Retrato da Folha incluem `_filtro_campos.html` via `_filtro_universal.html`. Só o Plano fornece as chaves novas. As outras duas telas seguem pelos ramos padrão de faixa, escala, rótulo e placeholder. Comparação de HTML renderizado [nao verificado]. `app/templates/core/_filtro_universal.html:22` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101` · `app/templates/escala/tipos_lista.html:69` · `app/escala/views.py:222` · `app/templates/holerite/_drawer_celula.html:49` · `app/holerite/views.py:457` · `app/templates/folha/retrato_folha.html:50` · `app/folha/views_retrato.py:298` |
| **5. JS e IDs retirados** | A busca na cópia não encontrou outro leitor executável das funções e IDs removidos no wizard, em static, em testes ou em outra casca. Os selos antigos leem `form-raiz-*` e `filho-row-*`, que continuam no HTML. A memória dos grupos mantém a chave antiga. A busca por horário continua no `q` global e perde a dica visível do campo antigo. Saíram a busca dentro do grupo e o clique genérico na linha. `x_1_diff.txt:1` · `x_2_brief.md:13` · `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31` · `app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:225` |
| **6. Gestos** | Com HTMX, o contador abre o painel preservando grupos abertos e fechados. Lápis e `+` no `summary` abrem o wizard e interrompem a propagação. A lixeira fica fora do `summary` e usa o diálogo da casa. Sem JS, `details` funciona nativamente, contador e lápis navegam pelo `href`, `+` fica inerte e a lixeira vai ao GET de exclusão. Na navegação completa do contador, o servidor pode abrir o grupo destacado pelo painel. A sonda anterior ao *settle* cancela a navegação real para medir o estado do grupo. Gestos com JS desligado em navegador [nao verificado]. `app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/tipos_lista.html:108` · `app/escala/views.py:203` · `app/escala/tests/test_o122_etapa2_clique.py:87` |
| **7. Permissão e dados** | Para autenticado sem `ver_escalas`, lista e JSON comuns recusam com 302, e o fragmento recusa com 204 e aviso. O JSON ganha o **posto do vínculo**. O painel HTML entrega ID, nome, matrícula, empresa e posto. O CPF cadastrado serve à busca e fica fora dos campos serializados. Um CPF digitado em `q` pode voltar no input, no chip e nas URLs dos contadores. `app/escala/views.py:181` · `app/escala/views.py:268` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:468` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_campos.html:106` · `app/templates/core/_filtro_ativos.html:14` |
| **8. Custo e ciclo** | Tetos de dados fora da casca: **7** lista ou fragmento, **8** lista DP, **5** JSON e até **1** a mais no JSON textual para blocos. Até o JSON de um tipo carrega todos os colaboradores. A memória cresce com colaboradores, células do dia, vínculos e postos, mais catálogo, blocos e textos conforme a leitura. Pico em bytes e SQL real da frota inteira [nao verificado]. Um ciclo em `template_pai` fica fora da recursão, que parte de pais nulos. O tipo pode sumir da árvore e ainda contribuir para `fu.n`. Ciclo na frota [nao verificado]. `app/escala/views.py:114` · `app/escala/views.py:136` · `app/escala/views.py:162` · `app/escala/views.py:226` · `app/escala/alimentacao.py:362` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440` |

## 9. Selos e mutantes

- **c6:** m16 reintroduz a ordem da c5 e o anexo registra quatro erros e duas falhas. Pelo código, texto e painel sem `q` encontram os dois acessos por chave ausente, e horário perde a filha nova. m17 registra seis falhas de descarte. O teste exige linha, painel, pessoa, contador e total, além do JSON de controle. Tracebacks completos [nao verificado]. **Mutante que falta:** tirar a última referência de uma variante **depois** que o carregador a devolve e apagar o tipo **antes** do catálogo, cobrindo texto, horário e `q` vazio na lista e no fragmento. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145` · `app/escala/views.py:149` · `app/escala/views.py:199` · `x_9_red.txt:67` · `x_9_red.txt:74`
- **REDs apresentados:** m01–m05 exercitam clique, estado aberto ou fechado, recarga, filtro e painel ausente sem clique. m06–m09 exercitam início, faixa, prioridade numérica e nome canônico. m10–m12 exercitam praça cumulativa e virada local nas duas portas. m13–m15 exercitam limites, texto inválido e consultas de blocos. Os asserts correspondem a esses comportamentos e o anexo registra as falhas. `app/escala/tests/test_o122_etapa2_clique.py:194` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:245` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:349` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440` · `x_9_red.txt:2`
- **Demais testes novos:** vigência e geradora, paridade das três leituras, “Só em uso”, painel por pessoa, busca por nome e código, lixeira, orçamento geral, permissão e URL do contador têm asserts específicos. O anexo registra queda do clique combinado sob m05. O anexo não mostra um RED isolado pelo motivo pretendido para cada um dos demais [nao verificado]. `app/escala/tests/test_escala_roster.py:49` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:115` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:187` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:210` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:229` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:371` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:468` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:486` · `x_9_red.txt:10`

## 10. FILA

A leitura nova usa a juíza diária e lê a data local na borda. L1 falha na corrida descrita acima. L6 usa o aplicador da casa e a interpretação horária pedida na c3. L8 usa o diálogo da casa. Ações acima de um segundo para avaliar L5 [nao verificado]. `app/escala/alimentacao.py:362` · `app/escala/views.py:129` · `app/escala/views.py:185` · `app/escala/views.py:272` · `app/templates/core/_dialogo.html:223` · `x_2_brief.md:15`

1. **L2 e L4:** lixeira e porta calculam elegibilidade separadamente. Quem só lê ainda vê controles de escrita, e filha de sistema oferece lápis que recebe 400. `app/escala/views.py:189` · `app/escala/views.py:302` · `app/escala/views_wizard.py:63` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS:** `+` inerte e exclusão direta por GET, herdados da base. `x_1_diff.txt:1` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/escala/views.py:303`
3. **L7 e L10:** legenda embarcada e emojis de lua, cópia e lixeira. `app/docs/LEIS-UI.md:77` · `app/docs/LEIS-UI.md:120` · `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:48` · `app/templates/escala/_tipos_resultado.html:64`
4. **Relógio legado:** a ação de desvínculo ainda usa `datetime.date.today()`. `app/escala/views.py:416`
5. **Dois leitores do CSV:** cadastro e rótulo aceitam vírgula sobrando e até um campo de só vírgulas. `eh_dia_trabalho()` pode lançar `ValueError` nessas entradas. O teste novo cobre cadastro e busca, e o selo legado do DP já exercita a vírgula sobrando. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/models.py:966` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:247`
6. **Derivação paralela do rótulo:** em personalizada sem blocos legados, o rótulo pode exibir `horarios_por_dia` que a busca por `nome_canonico()` omite. O selo de busca exercita o caminho com bloco. `app/escala/models.py:449` · `app/escala/models.py:495` · `app/escala/views.py:95` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:295`

## 11. Portas de `TipoEscala`

- **Passam por `clean()`:** criação e edição pelo wizard, correção de folgas pelo chamado, admin, cópia, derivação automática e reclassificação, inclusive com `update_fields`. Todos chegam ao `save()` com `full_clean()`. O preview só monta um objeto em memória. `app/escala/views_wizard.py:98` · `app/escala/views_wizard.py:226` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/models.py:934`
- **Compatibilidade:** espaços e vírgula final com dias válidos passam. Campo vazio passa em ciclo não semanal. Campo preenchido e válido também passa quando copiado ou preservado de outro ciclo. CSV antigo inválido passa a barrar edição, cópia ou reclassificação, inclusive em ciclo não semanal. O wizard de edição reenvia o CSV em campo oculto. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:264` · `app/escala/services/cadastro_tipo.py:406` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:312`
- **Fora do `save()`:** `update`, `bulk_update`, `bulk_create` e carga bruta podem contornar a validação. A cópia tem teste que usa `bulk_create` para simular hierarquia legada. Nenhuma porta normal localizada grava o CSV por esses caminhos. Fixture ou semente inválida efetivamente carregada, cadastro legítimo atingido e presença de CSV inválido na frota [nao verificado]. Um CSV legado com índice como `7` pode lançar `IndexError` quando formatado, inclusive na busca textual do JSON novo. `app/escala/models.py:433` · `app/escala/models.py:471` · `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:374` · `app/escala/views.py:136`

A sombra informa **5 pessoas e 5 tipos** com contagem alterada. Identidades, direção e causa [nao verificado]. O anexo registra **1.588 testes verdes** na candidata. Fiz a conferência só em leitura. Reexecução da suíte e confirmação independente do HEAD e da junção [nao verificado]. Uma janela de leitura excedeu o tamanho pedido. `x_4_medida.txt:3` · `x_9_red.txt:1` · `app/escala/models.py:399`

## 17/12 15:33 · sessao c3b44de5736f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 17/12 15:32 · sessao ca8a59ed2b08 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Implementei a c6. A pílula do titular usa `aguarda_o_colaborador` sobre as perguntas do próprio cartão. Se uma pergunta continua viva no destino cancelado, a pendência aparece no cartão que oferece o formulário. A fila do DP segue usando seus créditos. `app/chamados/services/fio.py:602` `app/chamados/services/verbos.py:30`

Os detalhes local e GLPI oferecem **Responder em Meu Atendimento** quando o titular tem uma pergunta pendente em um cartão visível. A pílula tem tooltip próprio. `app/chamados/views.py:212` `app/templates/chamados/detalhe_local.html:56` `app/templates/chamados/detalhe.html:49` `app/chamados/services/verbos.py:162`

O [r.md](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-152309/app/r.md:32) descreve nove mutantes independentes. Eles restauram os créditos na pílula, transferem a pergunta ao pai, contam pergunta sem vitalidade, retiram o link de cada detalhe, mostram o link ao gestor, ignoram a visibilidade, restauram o tooltip anterior ou introduzem consulta por cartão. Todos passaram em `git apply --check`.

O RED ORM, a suíte e a falha esperada com cada mutante ficam para o Code. O Python disponível não tem `django.core` e o brief veda acesso ao banco. [nao verificado] [nao verificado]

## 17/12 15:32 · sessao f48ea69aa757 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: cobrir --encadeia válido e corrigir a resolução de anexo | onde: bin/codex_runner_compara.py:74

**BLOQUEIO — 2**

1. **A matriz pode ficar verde com o cabeçalho encadeado divergente.** Os dois casos com `--encadeia` terminam em rc 2, antes do executor. Trocar `msg_` por `mensagem_` só na linha `COMMIT:` do wrapper passaria por toda a matriz, embora mudasse o stdin de um construtor com cadeia válida. A linha atual bateu na sonda em memória. Falta um caso que chegue ao executor e mate essa mutação. `bin/codex_runner_compara.py:74`, `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/codex_runner.py:321`
2. **Um anexo com quebra de linha no fim do nome pode produzir bytes diferentes.** Para dois arquivos vizinhos, `nota` e `nota\n`, com conteúdos distintos, a chamada com `nota\n` passa pelo teste `-f` do wrapper. A substituição `$(realpath …)` remove a quebra final e o `cat` lê `nota`. O runner preserva a quebra no caminho resolvido e lê `nota\n`. Os rótulos do anexo coincidem. Confirmei a remoção da quebra pelo Bash em memória. A matriz só usa `anexo-a` e `anexo-b`. `bin/codex_pergunta.sh:164`, `bin/codex_pergunta.sh:880`, `bin/codex_runner.py:242`, `bin/codex_runner.py:294`, `bin/codex_runner_compara.py:131`

**Brief e paridade do stdin**

| Item | Veredito |
|---|---|
| 1. Montagem e ordem | As molduras conferem na sonda em memória com os cinco papéis, construtor com e sem cadeia, com e sem dado e pergunta sem quebra final. A matriz chega ao stdin em `construtor`, `leitura` e `sonda`, sempre com a mesma pergunta terminada em LF. `prompt_ordem` combina sonda e dois anexos. A resolução de caminho tem a divergência acima. `bin/codex_runner.py:313`, `bin/codex_pergunta.sh:887`, `bin/codex_runner_compara.py:86`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:275` |
| 2. Raspagem e recusas | Usa o raspador existente com `python3 -I` e destino `SESSAO.md`. Falha do envelope ou do raspador retorna rc 4 antes do executor. Há REDs que exigem uma chamada e rc 97 quando a recusa é removida. `bin/codex_runner.py:281`, `bin/codex_runner.py:297`, `bin/codex_runner.py:479`, `bin/codex_pergunta.sh:878`, `bin/codex_runner_compara.py:770`, `bin/codex_runner_compara.py:1164` |
| 3. Corte | Ambos cortam o raspado em 300.000 bytes, sem aviso. Conferi em memória os três insumos do selo. No de 300.001 bytes, `0xc3` fica no prompt, `0xa9` fica fora e o rodapé começa no byte seguinte. `bin/codex_runner.py:308`, `bin/codex_runner.py:337`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:911`, `bin/codex_runner_compara.py:124` |
| 4. Comparação | O replay registra os bytes em hexadecimal. O comparador ajusta só o caminho da worktree no cabeçalho do construtor. Em divergência, informa tamanho, SHA-256 e primeira posição. `bin/codex_runner_compara.py:348`, `bin/codex_runner_compara.py:492`, `bin/codex_runner_compara.py:579` |
| 5. Envelope | A fixture instala o falso, inclusive com saída em stderr e falha injetável. O wrapper recebe esse caminho pelo ambiente e o runner usa o executável da fixture. `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:269`, `bin/codex_pergunta.sh:877`, `bin/codex_runner.py:281` |
| 6. Evidência da rodada | O código imprime HEAD, os três SHA-256 e a fixture. Confere `abriu` e `fechou` para a mesma vaga, obra e PID. A inicialização em `main` casa com a ref gravada pela fixture. A pendência da r3 fechou no código. O vínculo do placar à r5 ainda está em fila. `bin/codex_runner_compara.py:216`, `bin/codex_runner_compara.py:234`, `bin/codex_runner_compara.py:512`, `bin/codex_runner_compara.py:652`, `x_6_entrega_r5.md:9` |

**Prova de mudança no texto.** No caso `leitura_rc_75`, alterei em memória só a linha do wrapper de `Toda afirmacao` para `toda afirmacao`. O comparador devolveu `executor.stdin`, com 446 bytes dos dois lados, SHA-256 distintos e primeira diferença na posição 122, `t` no wrapper e `T` no runner. Usei um hash de fixture simulado de 40 caracteres e a pergunta do caso. Esse é um caso que falharia. A linha `COMMIT:` tem o furo de cobertura do bloqueio 1. `bin/codex_pergunta.sh:901`, `bin/codex_runner.py:327`, `bin/codex_runner_compara.py:100`, `bin/codex_runner_compara.py:492`

**Isolamento.** Na matriz e no RED, o wrapper encontra o falso no `PATH` da fixture e o runner recebe seu caminho conferido. `CODEX_VIVO`, `LOGD` e `TMPDIR` apontam para a fixture. Os REDs de isolamento usam destinos sentinela dentro da pasta descartável. Nessa via, a vaga é da fixture e o executor recebe o raspado ou nenhuma chamada nas duas recusas. Os mutantes que passam o bruto o entregam ao replay falso. A pergunta segue literal nos dois lados. A variação de `vagas.log` do anexo fica sem atribuição à rodada **[nao verificado]**. `bin/codex_runner_compara.py:242`, `bin/codex_runner_compara.py:308`, `bin/codex_runner_compara.py:362`, `bin/codex_runner_compara.py:967`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:909`, `bin/codex_runner.py:294`, `bin/codex_runner.py:479`, `x_4_matriz_e_red.txt:21`

**FILA — 2**

1. **Vincular o placar à r5.** A seleção tem 54 casos, sete deles `NAO COBERTO`, e sete mutantes novos da guarda 3. A entrega traz comandos e patches. O extrato traz os totais, mas faltam as linhas `HEAD`, `SHA256` e `VAGA` da execução integral. A cópia disponível também não resolveu `HEAD`. A igualdade de todos os casos, a preservação dos resultados anteriores e o RED integral no hash pedido ficam **[nao verificado]**. `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:759`, `x_3_entrega.md:11`, `x_4_matriz_e_red.txt:18`, `x_6_entrega_r5.md:9`
2. **Completar as sondas de stdin.** Levar `censo`, `verificador` e a pergunta sem LF até o replay. Guardar no RED a troca de uma linha comum do wrapper demonstrada acima. `bin/codex_runner_compara.py:65`, `bin/codex_runner_compara.py:131`, `bin/codex_runner_compara.py:275`, `bin/codex_runner_compara.py:579`

A primeira coleta pediu janelas maiores que o limite e teve saída truncada. As sondas foram em memória, sem rodar a matriz ou o RED integrais. `bin/codex_runner.py:1`, `bin/codex_runner_compara.py:1`

**Próxima fatia proposta, só em cópia, após fechar a guarda 3**

- **Guardas.** Portar o pré-check de saída e de topologia do construtor. Começar pelos casos `leitura_com_flag_em_final` e `common_dir_sem_sitio`. A troca do wrapper segue condicionada ao aval do Ronald. `bin/codex_runner_compara.py:104`, `bin/codex_pergunta.sh:232`, `bin/codex_pergunta.sh:553`, `app/docs/BACKLOG.md:3367`
- **CENSO FECHADO.** A fixture fornece repositório normal ou bare, worktree, resposta e `LOGD`. Wrapper e runner leem os caminhos resolvidos e o `git-common-dir`. O comparador lê rc, motivo, chamadas, artefatos e trilha de vaga. `bin/codex_runner_compara.py:208`, `bin/codex_runner_compara.py:254`, `bin/codex_pergunta.sh:130`, `bin/codex_runner_compara.py:422`, `bin/codex_runner_compara.py:512`
- **RED.** Retirar a reserva de `final/` ou a exigência de sítio da vaga deve derrubar a recusa esperada. Na cura, ambos recusam com zero chamadas e zero abertura de vaga. `bin/codex_runner_compara.py:104`, `bin/codex_runner_compara.py:428`, `bin/codex_pergunta.sh:553`, `bin/codex_pergunta.sh:749`

## 17/12 15:29 · sessao e4b10d719513 · BO-PILULA-DISSONANTE-FALLBACK · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: cobrir pela rota a falha da partição e corrigir a origem da contagem da Central | onde: app/chamados/services/painel.py:230

**Bloqueios**

1. **A Central quebra se `particionar_verbos` falhar também na montagem do painel.** A rota chama `montar_contexto_painel` antes do `render`. A exceção da partição sobe sem tratamento e a mensagem de indisponibilidade fica inacessível. O teste renderiza os templates com o contexto injetado, pulando justamente a chamada que quebra. [app/chamados/views.py:728](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/views.py:728) · [app/chamados/services/painel.py:230](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/services/painel.py:230) · [app/chamados/tests/test_badge_topo_coerente.py:70](/home/ronald/codex_ws/042b0f56ea3a0b49bf78d0a13952daf04377253b/app/chamados/tests/test_badge_topo_coerente.py:70)
2. **Um gestor sem `is_staff` e com colaborador pode ver a própria fila sob o rótulo “pra decidir (validar + decidir)”.** A rota admite gestores por grupo. Para esse usuário, o contexto fornece `qs_na_fila(f_colab=...).count()` e o painel o imprime como soma administrativa. O cruzamento de universos já existia no diff anterior. Para um gestor sem `is_staff` e sem colaborador, faltam as duas chaves e o painel fica com os rótulos sem números. Staff sem colaborador recebe o contexto de staff. `app/chamados/views.py:37`, `app/core/context_processors.py:154`, `app/core/context_processors.py:159`, `app/core/context_processors.py:185`, `app/templates/chamados/painel_gestao.html:200`, `x_1_diff.patch` [nao verificado em produção]

**Conferido**

- No ramo staff, sem lavra e com falha no cálculo, o badge resolve para `None` e registra `WARNING` com a exceção. Os dois templates usam `== None` com o `SimpleLazyObject`. No render de teste, a falha mostra “Contagem indisponível” no título do topo, sem bolinha, e no painel, com `17 registrados`. Zero dá título “Chamados”, sem bolinha, e `0 pra decidir` no painel. Com Validar 2 e Decidir 3, ambos mostram 5. `app/core/context_processors.py:87`, `app/core/context_processors.py:154`, `app/templates/base.html:173`, `app/templates/chamados/painel_gestao.html:200`, `app/chamados/tests/test_badge_topo_coerente.py:61`
- Os leitores de produção do **contexto** são `base.html` e `painel_gestao.html`. A auditoria lê o **campo lavrado**. O diff preserva o cálculo individual, a lavra e `badge_registrados`. A asserção anterior de coerência foi preservada e o tripwire ainda encontra `qs_na_fila` nos ramos de registrados e colaborador. `app/templates/base.html:173`, `app/templates/chamados/painel_gestao.html:200`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1298`, `app/core/context_processors.py:131`, `app/core/context_processors.py:185`, `app/chamados/tests/test_badge_topo_coerente.py:29`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:392`
- O recorte fornecido como `x_9_red.txt` relata 66 testes aprovados na candidata e falha nos cinco mutantes. As asserções cobram o retorno à fila, a troca de `None` por zero, a remoção do log, zero marcado como indisponível no topo e a manchete incorreta no painel. Os patches exatos dos mutantes e a execução em produção ficam [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:5`, `x_9_red.txt:8`, `x_9_red.txt:10`, `x_9_red.txt:12`, `app/chamados/tests/test_badge_topo_coerente.py:49`

**Fila**

1. Com cálculo vivo positivo e sem lavra, o título termina em “atualizado” sem idade. O teste confere apenas o trecho anterior. `app/core/context_processors.py:124`, `app/templates/base.html:175`, `app/chamados/tests/test_badge_topo_coerente.py:85`
2. `app/msg_construtor_c1.txt`, pedido no brief, está ausente na cópia. `x_2_brief.md:32`

_3855 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
