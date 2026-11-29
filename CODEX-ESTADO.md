# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 19:08** · publicado em **29/11/2026 19:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 19:08 · sessao 9b12905a03ce · RAMO2-HERANCA-VAO · leitura · origem=Code

A lista mensal inclui os IDs com virada em qualquer lado. Quando falta o registro do outro lado, a contagem é zero. Os diagnósticos por colaborador exibem IDs e contagens. `logs/sombra/herancadiff_compara_c7.py:40`, `logs/sombra/herancadiff_compara_c7.py:87`, `logs/sombra/herancadiff_compara_c7.py:91`, `logs/sombra/herancadiff_compara_c7.py:93`

O tamanho do universo com virada e o RC da nova versão com os dumps reais seguem [nao verificado].

```python
import argparse
import json
from pathlib import Path

ANO = 2026
MESES = (11, 12)
EMPRESAS = [2, 3, 4]
ARQUIVO_MOTOR = "/app/ponto/motor_calculo_v2.py"
MD5_C7 = "3a972f6d7a7d17aeb1c258330ff4be43"


def ler(rotulo, mes):
    caminho = Path("logs/sombra") / f"herancadiff_{rotulo}_{mes:02d}.json"
    with caminho.open(encoding="utf-8") as entrada:
        dump = json.load(entrada)
    if (dump["rotulo"], dump["ano"], dump["mes"], dump["empresas"]) != (
        rotulo, ANO, mes, EMPRESAS,
    ):
        raise ValueError(f"Identificação incorreta: {caminho}")
    if dump["banco"] != "sombra" or dump["arquivo"] != ARQUIVO_MOTOR:
        raise ValueError(f"Banco ou módulo fora da sombra: {caminho}")
    if dump["colabs"] != len(dump["dados"]) or not dump["dados"]:
        raise ValueError(f"Universo vazio ou contagem inválida: {caminho}")
    return dump


def comparar(mes, antes, depois):
    dados_a = antes["dados"]
    dados_d = depois["dados"]
    ids_a, ids_d = dados_a.keys(), dados_d.keys()
    mesmo_universo = ids_a == ids_d
    ids_virada_a = {
        cid for cid, dado in dados_a.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada_d = {
        cid for cid, dado in dados_d.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada = ids_virada_a | ids_virada_d
    fm_a = antes["fm_antes"] == antes["fm_depois"]
    fm_d = depois["fm_antes"] == depois["fm_depois"]
    mesmo_fm_base = antes["fm_antes"] == depois["fm_antes"]
    motores_diferem = antes["motor_md5"] != depois["motor_md5"]
    c7_confere = depois["motor_md5"] == MD5_C7

    print(f"\n{mes:02d}/{ANO}")
    print(f"FM intacto ANTES={fm_a} DEPOIS={fm_d} FM-base igual={mesmo_fm_base}")
    print(f"motor_md5 ANTES={antes['motor_md5']} ({antes['arquivo']}) "
          f"DEPOIS={depois['motor_md5']} ({depois['arquivo']}) "
          f"diferem={motores_diferem} c7_confere={c7_confere}")
    print(f"Universo ANTES={len(ids_a)} DEPOIS={len(ids_d)} IDs iguais={mesmo_universo}")
    if not mesmo_universo:
        print(f"IDs só ANTES={sorted(ids_a - ids_d, key=int)} "
              f"só DEPOIS={sorted(ids_d - ids_a, key=int)}")
    print(f"Universo COM virada ANTES={len(ids_virada_a)} "
          f"DEPOIS={len(ids_virada_d)} IDs iguais={ids_virada_a == ids_virada_d}")

    grupos = {"SEM virada": [], "COM virada": []}
    metadados = ("empresa", "janela", "dias_virada", "virada_borda_seguinte")
    contexto_divergente = []
    campos_comparados = {}
    ausente = {"campo_ausente": True}

    for cid in sorted(ids_a & ids_d, key=int):
        a, d = dados_a[cid], dados_d[cid]
        contexto_a = {chave: a[chave] for chave in metadados}
        contexto_d = {chave: d[chave] for chave in metadados}
        if contexto_a != contexto_d:
            contexto_divergente.append(int(cid))

        campos_a, campos_d = a["campos"], d["campos"]
        campos = campos_a.keys() | campos_d.keys()
        campos_comparados[cid] = len(campos)
        mudancas = 0
        for campo in sorted(campos):
            valor_a = campos_a.get(campo, ausente)
            valor_d = campos_d.get(campo, ausente)
            if json.dumps(valor_a, sort_keys=True) != json.dumps(valor_d, sort_keys=True):
                mudancas += 1

        if mudancas:
            grupo = "COM virada" if cid in ids_virada_d else "SEM virada"
            grupos[grupo].append((int(cid), mudancas))

    for cid in sorted(ids_virada, key=int):
        print(f"COM virada id={int(cid)} campos_comparados={campos_comparados.get(cid, 0)}")
    for grupo, colaboradores in grupos.items():
        print(f"{grupo}: {len(colaboradores)} colaboradores com mudança")
        for cid, mudancas in colaboradores:
            print(f"id={cid} campos_com_mudanca={mudancas}")
    for cid in contexto_divergente:
        print(f"Contexto de vínculo divergente id={cid}")

    valido = all((fm_a, fm_d, mesmo_fm_base, motores_diferem, c7_confere, mesmo_universo,
                  not contexto_divergente, not grupos["SEM virada"]))
    return valido, bool(ids_virada)


parser = argparse.ArgumentParser()
parser.add_argument("antes")
parser.add_argument("depois")
args = parser.parse_args()

resultados = []
universos_com_virada = []
motores = set()
for mes in MESES:
    a, d = ler(args.antes, mes), ler(args.depois, mes)
    valido, tem_virada = comparar(mes, a, d)
    resultados.append(valido)
    universos_com_virada.append(tem_virada)
    motores.add((a["motor_md5"], d["motor_md5"]))
if len(motores) != 1:
    print("Os MD5 de um mesmo lado variam entre competências.")
    resultados.append(False)
if not any(universos_com_virada):
    print("Universo COM virada vazio em todas as competências.")
    resultados.append(False)

raise SystemExit(0 if all(resultados) else 1)
```

## 29/11 19:04 · sessao 3fae2415ca13 · N-PELA-MEDIDA · leitura · origem=Code

## N4-CONTRATO-V2-2911-1855 · rascunho para o Opus

**CPUSET.** Na cópia, `:785` antecede o bloco de sonda. O construtor monta o argv em `:966–971`, envia `GO` em `:974` e o titular chama `Popen` com `pass_fds` e sessão própria. Leitura, censo, verificador e sonda usam o `timeout … codex … --sandbox read-only` de `:979–980`. Os dois lançamentos herdam a afinidade do pai. O anexo relata execução nos vCPU 0–3. A máscara efetiva em produção está [nao verificado]. [bin/codex_pergunta.sh:785](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:785) · [bin/codex_pergunta.sh:966](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:966) · [bin/codex_pergunta.sh:979](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:979) · [bin/codex_admissao.py:294](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:294)

O wrapper atual não executa `recursos.sh`. O diff extrai só o literal da atribuição versionada `TESTE_CPUSET` (`4-7`) e põe `taskset -c` antes de `timeout` nos dois ramos. A afinidade passa aos descendentes por herança. No construtor, o mesmo `Popen` entrega os descritores da vaga, da gêmea quando aplicável e da wt pela cadeia `taskset → timeout → codex`. O patch atua no executor do host. [bin/recursos.sh:41](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/recursos.sh:41) · [bin/codex_admissao.py:249](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:249) · [bin/codex_admissao.py:267](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:267) · [bin/codex_admissao.py:294](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:294)

**Portão atual.** Sob a meta-trava e com outra vaga viva, exige média `ldavg-5 ≤ 7` em `:635–636`, `load5 < nproc-2` em `:637–640`, hora fora de 06:00–07:30 com bordas fechadas em `:641–644`, último `STATUS 200` do helper sob `timeout 5` em `:645–646` e ausência de lançador legado sem lease de wt em `:647`. A recusa é `2 PORTAO`. `CODEX_TESTE_LOADAVG` troca o arquivo em `:549–556`, exclusivamente no cenário de selo. No selo, `TESTE_HM` é lido por `date`, `TESTE_NPROC` por `nproc`, `TESTE_SAR` por `sar`, e `TESTE_HEALTH`, `TESTE_HEALTH_SONO` e `TESTE_DOCKER_ARGV` pelo `docker` falso. O ambiente é montado em `:196–201`. [bin/codex_pergunta.sh:604](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:604) · [bin/codex_pergunta.sh:632](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:632) · [bin/codex_pergunta.sh:549](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:549) · [bin/tests/test_codex_n_vagas.sh:125](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:125) · [bin/tests/test_codex_n_vagas.sh:159](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:159) · [bin/tests/test_codex_n_vagas.sh:196](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:196)

**Série e limite.** O Gunicorn do core já registra rota, status e duração `%(L)s` em `/app/logs/access-core.log`, com rotação às 00:12. O deploy e o helper atual usam o `Client` do Django e imprimem status. O `health_crawl` registra status e contagens, e `selo_paginas_500.sh` conta 5xx. O comentário do wrapper registra uma medição HTTPS histórica. As amostras e o p95 vivo estão [nao verificado]. [app/gunicorn.core.conf.py:40](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/gunicorn.core.conf.py:40) · [app/gunicorn.core.conf.py:89](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/gunicorn.core.conf.py:89) · [app/config/crons.py:359](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/config/crons.py:359) · [bin/deploy.sh:395](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/deploy.sh:395) · [bin/codex_health.sh:8](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_health.sh:8) · [app/core/management/commands/health_crawl.py:43](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/core/management/commands/health_crawl.py:43) · [bin/selo_paginas_500.sh:15](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/selo_paginas_500.sh:15) · [bin/codex_pergunta.sh:16](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:16)

Escolha do rascunho: medir o tempo total HTTPS pela rota que o Caddy encaminha ao core. Antes da rajada, o Opus coleta uma amostra por minuto com o próprio helper do diff, em período saudável representativo, e publica por renomeação `logs/vagas/health.serie` na viva. Cada linha contém `status segundos`. O wrapper calcula `ceil(0,95 × n)` sobre as latências ordenadas dos `200` nas últimas 100 linhas, com piso de 20 amostras válidas. Série ausente ou insuficiente fecha as vagas extras. A janela e a guarda do legado continuam no bloco. [Caddyfile:8](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/Caddyfile:8) · [Caddyfile:32](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/Caddyfile:32) · [bin/codex_pergunta.sh:593](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:593) · [bin/codex_pergunta.sh:641](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:641)

**RED e leitores.** Com só os hunks do selo, rodar `SO_CASOS='carga health_lento cpuset' bash bin/tests/test_codex_n_vagas.sh` sobre o wrapper anterior. Os mutantes do diff recolocam `load5` e `sar`, neutralizam a recusa por latência e retiram `taskset` de cada ramo. O Codex falso lê `Cpus_allowed_list` de si e de um filho, com uma CPU escolhida de uma máscara inicial de pelo menos duas. `CLAUDE.md` descreve o portão, `test_codex_sonda.sh` cobra o helper e a chamada read-only, e os selos de wrapper e disjuntor montam cópias que agora precisam de `recursos.sh`. O ESTADO lê os cinco campos de `vagas.log`, cujo formato o diff preserva. [bin/tests/test_codex_n_vagas.sh:337](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:337) · [bin/tests/test_codex_n_vagas.sh:1098](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:1098) · [CLAUDE.md:416](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/CLAUDE.md:416) · [bin/tests/test_codex_sonda.sh:112](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_sonda.sh:112) · [bin/tests/test_codex_pergunta.sh:80](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_pergunta.sh:80) · [bin/tests/test_disjuntor.sh:1626](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_disjuntor.sh:1626) · [bin/codex_vagas_estado.py:30](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_vagas_estado.py:30)

`git apply --check` contra a cópia, `bash -n` e as provas isoladas do portão e de `taskset` com `pass_fds` passaram. O hash Git da cópia, o selo completo, a série real e o RELATO da primeira rajada com quatro vagas, por vCPU e `/health/`, ficam [nao verificado]. O teto na cópia é 4. **CHECK-DESEMPENHO** `consumir_eventos_celula` roda a cada minuto. Os ~90% de um núcleo são o valor do anexo, [nao verificado] em produção nesta sessão. [bin/codex_admissao.py:53](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:53) · [bin/codex_vagas.conf:1](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_vagas.conf:1) · [app/config/crons.py:394](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/config/crons.py:394)

```diff
diff --git a/bin/codex_pergunta.sh b/bin/codex_pergunta.sh
--- a/bin/codex_pergunta.sh
+++ b/bin/codex_pergunta.sh
@@ -67,6 +67,6 @@
 #       construtor termina com `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>` (CENSO-RC); rc bruto 2 ou 75 do executor sem
-#       evidencia de limite = 1 FALHA_EXECUCAO. Com OUTRA vaga viva, entrar exige o PORTAO, lido na abertura: load5 (2o campo de /proc/loadavg) <
-#       nproc-2; fora de 06:00-07:30 (`date`, bordas fechadas); media do dia do ldavg-5 (`sar -q`) <= 7 (o DESLIGADOR: acima,
-#       volta a 1 vaga sozinho); /health/ do saas_core = 200 em 5 s (o caminho do prova() do deploy); k=1 presa so pelo [nao verificado]
-#       lancador legado = recusa (ele nao toma lease de wt). UMA chamada por wt (aval WRAPPER-N-VAGAS-ENTRA-V2): o titular
+#       evidencia de limite = 1 FALHA_EXECUCAO. Com OUTRA vaga viva, entrar exige o PORTAO, lido na abertura:
+#       fora de 06:00-07:30 (bordas fechadas) e /health/ do saas_core HTTP 200 com latencia <= p95 da serie de referencia
+#       em logs/vagas/health.serie; k=1 presa so pelo lancador legado = recusa (ele nao toma lease de wt).
+#       UMA chamada por wt (aval WRAPPER-N-VAGAS-ENTRA-V2): o titular
 #       tambem segura flock no DIRETORIO da wt (o inode decide, nao o caminho; vai ao executor por pass_fds como a vaga);
@@ -548,10 +548,2 @@
   [[ "$META_S" =~ ^[1-9][0-9]{0,2}$ ]] || _recusa2 "meta_timeout_s='$META_S' fora de 1..999 (conf de main)"   #V:meta_s
-  # /proc/loadavg e a fonte do load5; o selo troca por CODEX_TESTE_LOADAVG, que so vale com a raiz do script FORA de repo
-  #   git e fora da viva de prod (a raiz temporaria do selo): em qualquer arvore real o override recusa, nunca vale calado
-  LOADAVG_F=/proc/loadavg
-  if [ -n "${CODEX_TESTE_LOADAVG:-}" ]; then
-    { ! git -C "$R" rev-parse --git-dir >/dev/null 2>&1 && [ "$(realpath -m "$VIVO")" != /home/ronald/saas-hasner ]; } \
-      || _recusa2 "CODEX_TESTE_LOADAVG so vale no selo (raiz $R dentro de repo git ou viva de prod)"                  #V:teste_guarda
-    LOADAVG_F="$CODEX_TESTE_LOADAVG"
-  fi
   # (3) pausa ANTES de qualquer escrita
@@ -633,10 +625,4 @@
   _portao() {
-    local sar_ld l5 np hm h
-    sar_ld="$(LC_ALL=C sar -q 2>/dev/null | awk '$1=="Average:" {print $(NF-2); exit}')"
-    { [[ "$sar_ld" =~ ^[0-9]+([.][0-9]+)?$ ]] && awk -v x="$sar_ld" 'BEGIN {exit !(x <= 7)}'; } || _recusa_portao "desligador: media do dia do ldavg-5 (sar -q) '${sar_ld:-ilegivel}' > 7 ou sem dado: 1 vaga so"   #V:desligador
-    l5="$(awk '{print $2}' "$LOADAVG_F" 2>/dev/null)"                                                                 #V:carga
-    np="$(nproc 2>/dev/null)"
-    { [[ "$l5" =~ ^[0-9]+([.][0-9]+)?$ ]] && [[ "$np" =~ ^[0-9]+$ ]] && awk -v l="$l5" -v n="$np" 'BEGIN {exit !(l < n-2)}'; } \
-      || _recusa_portao "load5 ${l5:-ilegivel} nao e < nproc-2 (nproc ${np:-ilegivel})"                               #V:carga
-    hm="$(date +%H%M)"
+    local hm h lat limite
+    hm="$(date +%H%M)"   #V:janela
     [[ "$hm" =~ ^[0-9]{4}$ ]] || _recusa_portao "janela 06:00-07:30: hora ilegivel ('$hm')"                            #V:janela
@@ -644,4 +630,14 @@
     { [ "$hm" -lt 600 ] || [ "$hm" -gt 730 ]; } || _recusa_portao "janela 06:00-07:30 (agora $hm, bordas fechadas)"   #V:janela
-    h="$(timeout 5 "$R/bin/codex_health.sh" 2>/dev/null | sed -n 's/^STATUS //p' | tail -1)"   #V:health
-    [ "$h" = 200 ] || _recusa_portao "/health/ do saas_core = '${h:-sem resposta em 5 s}' (prova do deploy, so 200 passa)"   #V:health [nao verificado]
+    h="$(timeout 5 "$R/bin/codex_health.sh" 2>/dev/null)" || _recusa_portao "/health/ do saas_core: sonda falhou ou passou de 5 s"   #V:health [nao verificado]
+    [[ "$h" =~ ^200\ [0-9]+[.][0-9]+$ ]] || _recusa_portao "/health/ do saas_core: esperado HTTP 200 com latencia (recebi '$h')"   #V:health
+    lat="${h#* }"
+    # Mesma sonda HTTPS no portao e na referencia. Janela de ate 100 registros, p95 por posto.
+    [ -f "$VV/health.serie" ] && [ ! -L "$VV/health.serie" ] || _recusa_portao "/health/ do saas_core: serie de referencia ausente"
+    limite="$(tail -n 100 "$VV/health.serie" |
+      LC_ALL=C awk 'NF==2 && $1=="200" && $2 ~ /^[0-9]+[.][0-9]+$/ {print $2}' |
+      LC_ALL=C sort -n |
+      awk '{a[NR]=$0} END {if (NR<20) exit 1; print a[int((95*NR+99)/100)]}')" \
+      || _recusa_portao "/health/ do saas_core: serie de referencia ilegivel ou com menos de 20 respostas 200"
+    LC_ALL=C awk -v x="$lat" -v p="$limite" 'BEGIN {exit !(x <= p)}' \
+      || _recusa_portao "/health/ do saas_core: latencia ${lat}s acima do p95 ${limite}s"   #V:health_lento
     [ "$_LEG" = 0 ] || _recusa_portao "construtor.vaga presa pelo lancador legado (k=1 sem lease de wt): uma chamada por wt nao se prova contra ele"   #V:gemea_nao_sei
@@ -930,2 +926,5 @@
 rm -f "$RP.novo.$$"; NOVA="$DADOS/novo"; [ "$PAPEL" != construtor ] || NOVA="$RESPOSTA.novo.$$"; rm -f "$NOVA"
+# Le so o valor literal da declaracao em recursos.sh, sem executar o arquivo.
+_CPUSET="$(sed -nE 's/^TESTE_CPUSET=\$\{TESTE_CPUSET:-([0-9]+(-[0-9]+)?(,[0-9]+(-[0-9]+)?)*)\}$/\1/p' "$R/bin/recursos.sh")" \
+  && [[ -n "$_CPUSET" && "$_CPUSET" != *$'\n'* ]] || _trava_quebrada "TESTE_CPUSET ilegivel em $R/bin/recursos.sh"
 if [ "$PAPEL" = construtor ]; then
@@ -964,5 +963,6 @@
   # o EXECUTOR sobe pelo titular da lease (GO): stdin/stdout/stderr e argv num arquivo NUL; pass_fds = SO a vaga
+  _PIN_CONSTRUTOR=(taskset -c "$_CPUSET")   #V:cpu_construtor
   _ARGV="$(mktemp)" || { MOTIVO=FALHA_OPERACIONAL; echo "mktemp falhou" >&2; exit 3; }
   printf '%s\0' "$CAB" "$JLP" "$ELP" \
-  timeout -k "$_KILL_S" "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox workspace-write \
+    "${_PIN_CONSTRUTOR[@]}" timeout -k "$_KILL_S" "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox workspace-write \
     -c sandbox_workspace_write.network_access=false -c sandbox_workspace_write.exclude_slash_tmp=true \
@@ -978,3 +978,4 @@
 else
-timeout "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox read-only \
+_PIN_LEITURA=(taskset -c "$_CPUSET")   #V:cpu_leitura
+"${_PIN_LEITURA[@]}" timeout "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox read-only \
   -c model_reasoning_effort=high -C "$WS" --json -o "$NOVA" - < "$CAB" >&"$JF" 2>&"$EF" {LDF}<&- {RDF}<&- {CHFD}>&- {JF}>&- {EF}>&-
diff --git a/bin/codex_health.sh b/bin/codex_health.sh
--- a/bin/codex_health.sh
+++ b/bin/codex_health.sh
@@ -1,9 +1,4 @@
 #!/usr/bin/env bash
-# HELPER de health do PORTAO do construtor Codex (WRAPPER-N-VAGAS volta 3; r.txt "Helper do wrapper mede status e rc em
-# separado", S1 "selo de forma com consulta no helper"). O wrapper bin/codex_pergunta.sh NAO toca container nem
-# manage.py (selo bin/tests/test_codex_sonda.sh): a consulta mora aqui, e o wrapper so le a linha.
-# Mesmo caminho do prova() do bin/deploy.sh: rota /health/ do saas_core com o host do tenant, pelo Client do Django.
-# Saida: a do shell do Django, com a linha `STATUS <codigo http>` (o wrapper le so ela; nada = sem resposta); rc = o do
-#   docker exec. O prazo (5 s) e do chamador: `exec` para que o `timeout` dele alcance o proprio docker, sem filho orfao.
-exec docker exec saas_core python manage.py shell --command "from django.test import Client
-print('STATUS', Client(HTTP_HOST='juliani.hasner.com.br').get('/health/').status_code)"
+# Sonda HTTPS do core para o portao e sua serie de referencia (codigo HTTP e segundos).
+exec curl -q --noproxy '*' --silent --show-error --max-time 5 --output /dev/null \
+  --write-out '%{http_code} %{time_total}\n' https://juliani.hasner.com.br/health/
diff --git a/CLAUDE.md b/CLAUDE.md
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -415,4 +415,4 @@
      (prazo `meta_timeout_s`, nunca espera vaga); sem vaga = 75 SEM_VAGA; toda saida termina com
-     `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>`; com outra vaga viva so entra quem passa o PORTAO lido na abertura (load5 < nproc-2, fora de 06:00-07:30, media do
-     dia do ldavg-5 <= 7, /health/ do saas_core 200 em 5 s); UMA chamada por wt (o titular segura tambem flock no diretorio da wt; presa = 2 MESMA_WT); arquivo em comum entre wts diferentes e conduta do Code (RAIAS item 1) e o merge acusa no pouso (L-107); trilha [nao verificado]
+     `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>`. Com outra vaga viva, o PORTAO exige hora fora de 06:00-07:30 (bordas fechadas) e /health/ do saas_core HTTP 200 com tempo total ate o p95 da serie da mesma sonda em `logs/vagas/health.serie`.
+     O executor de cada papel roda com o TESTE_CPUSET de `bin/recursos.sh`. UMA chamada por wt (o titular segura tambem flock no diretorio da wt; presa = 2 MESMA_WT); arquivo em comum entre wts diferentes e conduta do Code (RAIAS item 1) e o merge acusa no pouso (L-107); trilha
      `logs/codex/vagas.log`, leitor `bin/codex_vagas_estado.py`, selo `bin/tests/test_codex_n_vagas.sh`; o opus
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -7,10 +7,7 @@
 #   `meta_timeout_s` do mesmo blob; com OUTRA vaga viva so entra quem passa o PORTAO, lido NA ABERTURA:
-#   load5 (2o campo de /proc/loadavg) < nproc-2, fora de 06:00-07:30 (bordas fechadas), media do dia do ldavg-5 (sar) <= 7,
-#   /health/ do saas_core = 200 em 5 s (caminho do prova() do deploy); V2: uma chamada por wt (lease do diretorio) [nao verificado]
+#   fora de 06:00-07:30 (bordas fechadas), /health/ HTTP 200 com latencia ate o p95 da serie; uma chamada por wt (lease do diretorio)
 #   (k=1 presa so pela gemea = "nao sei" = recusa: a gemea nao tem registro).
 #   Trilha logs/codex/vagas.log (hora obra pid k abriu|fechou), leitor bin/codex_vagas_estado.py (ESTADO).
-# Raiz temporaria, Codex FALSO no PATH (bloqueia ate um arquivo de soltura quando pedido) e nproc/sar/docker FALSOS, mais
-#   date FALSO so no `+%H%M` da janela: a carga e o saas_core nunca sao os de verdade; o relogio real ainda e lido no
-#   `date +%s` do c_health e no `time.strftime` da projecao (verif_v5 P5). /proc/loadavg sai de CODEX_TESTE_LOADAVG, que o wrapper so
-#   aceita fora de repo git e fora da viva de prod (#V:teste_guarda).
+# Raiz temporaria, Codex e sonda HTTPS falsos. Afinidade real, lida do kernel pelo Codex falso e pelo seu filho.
+# date falso so em +%H%M. A carga e o docker falsos permitem a rodada RED contra o wrapper anterior.
 # MUTANTES: cada guarda `#V:<nome>` do wrapper e neutralizada, uma por vez; o caso dela TEM de ficar VERMELHO com a FALHA
@@ -41,2 +38,4 @@
 cp "$W_ORIG" "$T/orig.sh"; cp "$W_ORIG" "$T/root/bin/codex_pergunta.sh"; W="$T/root/bin/codex_pergunta.sh"
+CPU_SELO="$(python3 -I -c 'import os; a=sorted(os.sched_getaffinity(0)); assert len(a)>1, "selo precisa de duas CPUs permitidas"; print(a[0])')" || exit 1
+printf 'TESTE_CPUSET=${TESTE_CPUSET:-%s}\n' "$CPU_SELO" > "$T/root/bin/recursos.sh"
 # disjuntor: o `--censo` e FALSO (grava nada; recusa rc 1 com root/censo_recusa) e o IMPORT e o REAL (o coletor de briefs
@@ -92,2 +91,3 @@
 _prov
+{ for _i in $(seq 18); do echo '200 0.080'; done; printf '%s\n' '200 0.100' '200 0.800'; } > "$VV/health.serie"
 # fd de VAGA visto por git/python3 (nunca deve ser): os shims gravam em $SHIM_FD.<bin> e seguem pelo binario real
@@ -108,2 +108,4 @@
 echo $$ > "$CAPTURA.pid"
+awk '/^Cpus_allowed_list:/ {print $2}' "/proc/$$/status" > "$CAPTURA.cpu"
+awk '/^Cpus_allowed_list:/ {print $2}' /proc/self/status >> "$CAPTURA.cpu"
 # v13 (mata): TERM_LENTO=1 = o executor leva 1 s para morrer no TERM e marca $CAPTURA.morto: quem espera o RC o ve antes de sair
@@ -179,2 +181,13 @@
 FK
+cat > "$T/fakebin/curl" <<'FK'
+#!/usr/bin/env bash
+if [ -n "${SHIM_FD:-}" ]; then
+  for f in /proc/$$/fd/*; do
+    case "$(readlink "$f" 2>/dev/null)" in *construtor.vaga*|*/vagas/vaga.*) echo curl >> "$SHIM_FD.curl";; esac
+  done
+fi
+[ "${@: -1}" = https://juliani.hasner.com.br/health/ ] || exit 9
+[ -z "${TESTE_HEALTH_SONO:-}" ] || /usr/bin/sleep "$TESTE_HEALTH_SONO" </dev/n

[truncado em 20000 de 27879 caracteres]

## 29/11 19:03 · sessao 79973ba496c3 · CUSTO-DE-COORDENACAO · leitura · origem=Code

## Mapa no HEAD

| Campo ou evento | Quem escreve e quem lê |
|---|---|
| `reprovados` | `decide_b3` acrescenta IDs de verificadores finais reprovados e lê a contagem para armar. A migração do limiar, a liberação e o rearme esvaziam a lista. `rearma_b3` também a lê para arquivar os IDs. `bin/disjuntor.py:801–818, :844–858, :1003–1024, :1043–1047, :1123–1127` |
| `disparado` | `decide_b3` inicializa, arma, consulta e baixa. `rearma_b3` inicializa ou baixa. O merge lê o resultado de `estado_b3`, que chama o mesmo juiz. O Stop usa o resultado para avisar. `bin/disjuntor.py:1003–1049, :1084–1101, :1118–1127, :1318–1332` · `bin/commit_msg.sh:33–41` · `bin/hook_stop_fila1.py:1506–1514` |
| `rearmado` | `_migra_limiar` e `rearma_b3` arquivam IDs. `decide_b3` lê a lista para excluir reprovações e voltas Codex já tratadas. `bin/disjuntor.py:813–817, :1003–1014, :1123–1127` |
| `topo_no_disparo` | `_fotografa` grava hashes das linhas observadas, ou `None` quando a fotografia é ilegível. `decide_b3` pede fotografia tardia quando falta e recusa linha já presente no disparo. `bin/disjuntor.py:821–841, :1032–1042` |
| `codex` | `decide_b3` recalcula pela trilha de triagem e lê a contagem. `_triagens` lê a lista gravada para detectar perda da fonte. Liberação e rearme arquivam e limpam os IDs. `bin/disjuntor.py:931–967, :1009–1023, :1043–1047, :1123–1127` |
| `REARMA B3` | `--rearma-b3` chama `rearma_b3`. O callback grava a linha depois do JSON, sob a trava. O nome vem de `$USER`. A decisão lê estado e RELATO. O placar lê `LIBERA`, e sua lista de eventos não inclui `REARMA`. `bin/disjuntor.py:203–210, :345–395, :991–997, :1131–1140, :2594–2623, :2997–3000` |

- **PAREI.** A PARADA 4 manda publicar a reprovação no topo. A cópia contém `PAREI: ! <obra> B3` na linha 7, fora das duas primeiras linhas úteis. O Stop testa `PAREI:` na primeira linha útil e cruza com o item em curso. O handoff procura até o primeiro `##` e consulta o Stop para o veredito. O alarme de ociosidade ainda busca `PAREI:` por substring nas primeiras 40 linhas, inclusive dentro de `RESPONDIDA`. `CLAUDE.md:277–292` · `app/docs/RELATO.md:1–7` · `bin/hook_stop_fila1.py:500–538, :1533–1578` · `bin/handoff_sessao.sh:94–142` · `bin/alarme_sessao_ociosa.py:119–145`
- **Liberação hoje.** `linhas_libera_b3` lê `DESENHO` e `ERRO-BOBO` nas duas linhas úteis do RELATO. Exige lei, pergunta e sítio válido para `DESENHO`, e motivo para `ERRO-BOBO`. `decide_b3` verifica foto, mtime e consumo. A trilha recebe `LIBERA` como consequência. O RELATO contém exemplos de `ERRO-BOBO` transcrito de aval. `bin/disjuntor.py:734–762, :770–798, :1032–1049` · `app/docs/RELATO.md:33–43`
- **Laudo hoje.** Para armar, o B3 lê `agent-*.jsonl` com `.meta.json` de `agentType=verificador`. Identifica obra e leitura final pelo primeiro prompt e lê o prefixo do `SubagentHandback`. Para merge com `bin/` ou migrations, a porta procura `APROVA-DIFF <obra> guardado=<sha256>` em qualquer arquivo regular direto de `logs/<OBRA>/final/`. `laudo.md` é um nome usado no RELATO, sem exigência desse nome no leitor. A fronteira do wrapper reserva a pasta contra saída do Codex e declara que isso não prova autoria do opus. O leitor do B3 na cópia não extrai nem grava classe `ACHADO|DESENHO`. `bin/disjuntor.py:443–471, :654–676, :844–858, :1003–1008, :1335–1455` · `bin/codex_pergunta.sh:151–170` · `app/docs/RELATO.md:16324`

## Rascunho para o opus

A primeira linha da entrega passa a valer por igualdade literal com `APROVADO` para a liberação automática. O opus que reprova escreve a classe e o OID da árvore revisada na segunda linha. O novo opus entrega `ERRO-BOBO` com a referência à reprovação e outro OID. O B3 exige evento de assistente `SubagentHandback`, modelo Opus, metadado de verificador final, mesma obra, outro ID e instante posterior. O escritor publica a linha no RELATO e o juiz reaproveita foto, mtime e consumo. Reprovação antiga sem classe, causas finais simultâneas ou limiar Codex também atingido ficam na via manual. `.claude/agents/verificador.md:2–7, :18` · `bin/disjuntor.py:654–676, :844–858, :1017–1049, :2175–2181`

O REARMA usa a mesma trava do estado e o escritor existente do RELATO. Guarda a operação pendente, grava a trilha com um identificador, prefixa o PAREI exato antes do primeiro `##` e conclui o estado. Se o ato for interrompido, o B3 continua retido até a repetição do comando, que reaproveita a mesma linha de trilha. O alarme passa a respeitar linha respondida. `bin/disjuntor.py:345–396, :1110–1140` · `app/core/esteira_vigia.py:846–862, :915–933` · `bin/handoff_sessao.sh:106–126` · `bin/alarme_sessao_ociosa.py:119–145`

**Fora do diff** ficam `bin/mao_unica.py`, `bin/commit_msg.sh` e a porta `APROVA-DIFF`. O aval humano de `DESENHO` segue pela via existente. **[nao verificado]** Logs e laudos reais, permissões efetivas dos transcripts contra escrita pelo mesmo usuário, formato emitido pelo harness instalado, correspondência do OID atestado com o merge fora de `APROVA-DIFF`, tempos do anexo e execução do RED, GREEN e mutantes. Conferi `git apply --check` contra os arquivos da cópia e a sintaxe Python e Bash em memória. A identidade Git da cópia com o hash informado fica **[nao verificado]**. `bin/mao_unica.py:220` · `bin/commit_msg.sh:33–41` · `bin/disjuntor.py:1313–1332, :1415–1455` · `CLAUDE.md:288–292, :305–311`

O selo tem um mutante por caso. Na base, `--red` exige falha de ACHADO, autoria da sessão, REARMA e repetição. Com a cura, a execução normal exige todos os controles verdes e todos os mutantes mortos. `bin/tests/test_b3_solta_sozinho.sh:1` no diff.

```diff
--- a/.claude/agents/verificador.md
+++ b/.claude/agents/verificador.md
@@ -18,1 +18,7 @@
 Saida: primeira linha APROVADO ou REPROVADO; depois no maximo 15 linhas, so os itens com problema, cada um com arquivo:linha e o porque. Sem elogio, sem resumo do que esta certo.
+
+Na entrega da LEITURA FINAL via SubagentHandback, use APROVADO ou REPROVADO exatamente na primeira linha.
+Se REPROVADO, escreva na segunda linha `CLASSE-REPROVACAO: ACHADO arvore=<oid da arvore revisada>`
+para a correcao de implementacao, ou `CLASSE-REPROVACAO: DESENHO arvore=<oid>` se exige decisao de desenho.
+Se APROVADO na volta curada de ACHADO, escreva na segunda linha `ERRO-BOBO <OBRA>: reprova=<id do agente que reprovou> arvore=<oid da arvore revisada>`.
+Confirme a arvore e a referencia da reprovacao antes de emitir a linha. Mantenha a entrega no SubagentHandback.
--- a/bin/alarme_sessao_ociosa.py
+++ b/bin/alarme_sessao_ociosa.py
@@ -138,2 +138,4 @@
     for l in topo:
+        if H is not None and H._ESTADO_TERMINAL.match(l.strip().lstrip('> ')):
+            continue
         if 'PAREI:' not in l or DE.LINHA_TOPO.match(l.strip()):
--- a/bin/disjuntor.py
+++ b/bin/disjuntor.py
@@ -10,4 +10,4 @@
   B2  LAPIDE (SIMPLIFICA-2211-1040): a fila 1 nao bloqueia mais o Stop, e o B2 so escapava daquele bloqueio.
-  B3  REPROVA-E-DESENHO (aval Ronald 31/10 12:4x, substitui o limiar 3 de 30/10): a 1a reprovacao do verificador em
-      LEITURA FINAL de uma obra PARA a obra -> o PreToolUse nega o proximo verificador final dela (e o Stop pede) ate o
+  B3  REPROVA-E-DESENHO: a 1a reprovacao do verificador em LEITURA FINAL arma o B3 da obra.
+      O B3 recusa apenas o merge de mao unica ate o
       topo do RELATO trazer UMA das duas linhas (`linhas_libera_b3`, o reconhecedor UNICO):
@@ -15,3 +15,3 @@
           (o `arquivo:linha` EXISTE na raiz do repo)
-        `ERRO-BOBO <obra>: <motivo>`
+        `ERRO-BOBO <obra>: reprova=<id> arvore=<oid>` (publicada de entrega estruturada do novo opus final) [nao verificado]
       escrita DEPOIS do disparo; a linha e CONSUMIDA uma vez (sha guardado) e a reprovacao seguinte dispara de novo.
@@ -202,9 +202,20 @@
 
+def _grava_trilha(cam, linha, unica=False):
+    os.makedirs(os.path.dirname(cam), exist_ok=True)
+    if unica and os.path.lexists(cam):
+        with _abre(cam, encoding='utf-8', newline='') as fh:
+            anterior = fh.read()
+        if linha in anterior.splitlines(keepends=True):
+            return
+        if anterior and not anterior.endswith('\n'):
+            linha = '\n' + linha
+    with _abre(cam, 'a', encoding='utf-8') as fh:
+        fh.write(linha)
+
+
 def trilha(evento, detalhe='', raiz=None):
     try:
-        cam = _cam(TRILHA, raiz)
-        os.makedirs(os.path.dirname(cam), exist_ok=True)
-        with _abre(cam, 'a', encoding='utf-8') as fh:
-            fh.write('%s %s %s\n' % (datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'), evento,
-                                     ' '.join(str(detalhe).split())[:300]))
+        _grava_trilha(_cam(TRILHA, raiz), '%s %s %s\n' % (
+            datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'), evento,
+            ' '.join(str(detalhe).split())[:300]))
     except Exception:                          # noqa: BLE001 -- trilha nunca derruba a porta
@@ -237,3 +248,3 @@
     if tool == 'Bash' and '--rearma-b3' in str(inp.get('command') or ''):
-        return 'DISJUNTOR CHAVE: o rearme do B3 e so do Ronald (terminal dele); o Code libera por DESENHO ou ERRO-BOBO no topo'
+        return 'DISJUNTOR CHAVE: o rearme do B3 e so do Ronald (terminal dele); DESENHO no topo exige aval, e ERRO-BOBO e do opus final independente'
     if cam and os.path.basename(cam).startswith('DISJUNTOR_DESLIG'):
@@ -344,3 +355,3 @@
 
-def _com_estado(fn, raiz=None, gravou=None, anuncia=None):
+def _com_estado(fn, raiz=None, gravou=None, anuncia=None, finaliza=None):
     """Le o estado, chama fn(est) e grava, sob flock. -> o retorno de fn.
@@ -351,3 +362,4 @@
     `anuncia(ok)` (volta 4, item 4): chamado AINDA SOB a trava, depois da tentativa de gravar -- dois anuncios de
-    transicoes concorrentes saem na trilha na ordem em que as transicoes foram gravadas."""
+    transicoes concorrentes saem na trilha na ordem em que as transicoes foram gravadas.
+    `finaliza(est)` roda sob a mesma trava depois do estado pendente de REARMA. True pede a gravacao final."""
     import fcntl
@@ -375,16 +387,23 @@
             raise RuntimeError('estado do disjuntor ilegivel (nao e objeto JSON)')
-        r = fn(est)
-        tmp, ok = None, False
-        try:
-            t_fd, tmp = tempfile.mkstemp(prefix='.disjuntor_estado.', dir=os.path.dirname(cam))
-            with os.fdopen(t_fd, 'w', encoding='utf-8') as fh:
-                json.dump(est, fh)
-            os.replace(tmp, cam)
-            ok = True
-        except Exception as e:                 # noqa: BLE001
+        def _grava():
+            tmp, ok = None, False
             try:
-                os.unlink(tmp)
-            except Exception:                  # noqa: BLE001
-                pass
-            trilha('FALHA', 'estado nao gravado (%s: %s); a decisao tomada vale' % (e.__class__.__name__, e), raiz)
+                t_fd, tmp = tempfile.mkstemp(prefix='.disjuntor_estado.', dir=os.path.dirname(cam))
+                with os.fdopen(t_fd, 'w', encoding='utf-8') as fh:
+                    json.dump(est, fh)
+                os.replace(tmp, cam)
+                ok = True
+            except Exception as e:                 # noqa: BLE001
+                try:
+                    os.unlink(tmp)
+                except Exception:                  # noqa: BLE001
+                    pass
+                trilha('FALHA', 'estado nao gravado (%s: %s); a decisao tomada vale' % (e.__class__.__name__, e), raiz)
+            return ok
+
+        anterior = json.dumps(est) if finaliza else None
+        r = fn(est)
+        ok = bool(finaliza and anterior == json.dumps(est)) or _grava()
+        if ok and r and finaliza and finaliza(est):
+            ok = _grava()
         if gravou is not None:
@@ -653,6 +672,27 @@
 
+_B3_ARVORE = r'([0-9a-f]{40}|[0-9a-f]{64})'
+_B3_INSTANTE = re.compile(r'([0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2})(?:\.([0-9]{1,6}))?(?:Z|\+00:00)')
+
+
+def _selo_b3(obra, msg, evento):
+    ts = _B3_INSTANTE.fullmatch(str(evento.get('timestamp') or ''))
+    if _familia(evento['message'].get('model')) != 'opus' or not ts:
+        return None
+    instante = ts[1] + '.' + (ts[2] or '').ljust(6, '0') + 'Z'
+    linhas = msg.splitlines()
+    if len(linhas) < 2:
+        return None
+    if linhas[0] == 'REPROVADO':
+        m = re.fullmatch(r'CLASSE-REPROVACAO: (ACHADO|DESENHO) arvore=' + _B3_ARVORE, linhas[1])
+    elif linhas[0] == 'APROVADO':
+        m = re.fullmatch(r'ERRO-BOBO ' + re.escape(obra) + r': reprova=([A-Za-z0-9_-]+) arvore='
+                         + _B3_ARVORE, linhas[1])
+    else:
+        return None
+    return [*m.groups(), instante] if m else None
+
+
 def _veredito_e_obra(jsonl):
-    """Verificador FINAL: (obra, 'REPROVADO'|'APROVADO'|None); (None, None) se nao e final; ('', ver) se e final e a obra
-    nao se le (anotada em `b3_sem_obra_obs`; contador = IDs distintos, esperado 0)."""
-    obra, ver, primeiro = None, None, True
+    """(obra, veredito legado, selo estruturado da ultima entrega)."""
+    obra, ver, selo, primeiro = None, None, None, True
     for d in _linhas(jsonl):
@@ -663,3 +703,3 @@
             if not _eh_final(p):
-                return None, None
+                return None, None, None
             obra = _obra_de(p) or ''
@@ -669,4 +709,5 @@
             if isinstance(x, dict) and x.get('type') == 'tool_use' and x.get('name') == 'SubagentHandback':
-                msg = str((x.get('input') or {}).get('message') or '').strip()
-                ln1 = msg.split('\n', 1)[0].strip().lstrip('*_` ').upper()
+                msg = str((x.get('input') or {}).get('message') or '')
+                selo = _selo_b3(obra, msg, d) if obra else None
+                ln1 = msg.strip().split('\n', 1)[0].strip().lstrip('*_` ').upper()
                 if ln1.startswith('REPROVADO'):
@@ -675,3 +716,3 @@
                     ver = 'APROVADO'
-    return obra, ver
+    return obra, ver, selo
 
@@ -844,5 +885,5 @@
 def _reprovacoes_finais(transcript_path):
-    """Leitura dos transcripts (sem estado): -> ({agent_id: obra} de REPROVADO final, [agent_id final sem obra])."""
+    """Reprovados, finais sem obra e selos dos veredictos, por agent_id do harness."""
     sub = dir_subagentes(transcript_path)
-    achados, sem_obra = {}, []
+    achados, sem_obra, selos = {}, [], {}
     if sub and os.path.isdir(sub):
@@ -851,3 +892,3 @@
                 continue
-            obra, ver = _veredito_e_obra(jl)
+            obra, ver, selo = _veredito_e_obra(jl)
             aid = os.path.basename(jl)[len('agent-'):-len('.jsonl')]
@@ -857,5 +898,58 @@
                 achados[aid] = obra
-    return achados, sem_obra
+            if selo:
+                selos[aid] = (obra, ver, selo)
+    return achados, sem_obra, selos
 
 
+def _edita_relato_b3(raiz, edita):
+    import tempfile
+    import hook_stop_fila1 as H
+
+    ev = _no_relato()
+    ev.RELATO = _cam(RELATO, raiz)
+
+    def _travado():
+        with _abre(ev.RELATO, encoding='utf-8', newline='') as fh:
+            antes = fh.read()
+        linhas = antes.splitlines(keepends=True)
+        edita(H, linhas)
+        depois = ''.join(linhas)
+        if depois != antes:
+            ev._grava_relato(depois, tempfile)
+
+    ev._sob_trava_do_relato(_travado)
+
+
+def _erro_bobo_b3(obra, r, selos):
+    rejeicoes = r.get('reprovados') or []
+    arma = r.get('b3_disparo_final')
+    if len(rejeicoes) != 1 or not arma or len(r.get('codex') or []) >= B3_CODEX_VOLTAS:
+        return None
+    rejeitado, classe, antiga, instante = arma
+    if rejeicoes != [rejeitado] or classe != 'ACHADO':
+        return None
+    for aid, (ob, ver, (ref, arvore, fim)) in sorted(selos.items()):
+        if (ob, ver, ref) != (obra, 'APROVADO', rejeitado):
+            continue
+        if aid != rejeitado and arvore != antiga and fim > instante:
+            return 'ERRO-BOBO %s: reprova=%s arvore=%s' % (obra, ref, arvore)
+    return None
+
+
+def _publica_erro_bobo(raiz, linha):
+    import io
+
+    def _edita(H, linhas):
+        indices = []
+        H._topo(io.StringIO(''.join(linhas)), indices)
+        if any(linhas[i].rstrip('\r\n') == linha for i in indices):
+            return
+        i = indices[0] + 1 if indices else len(linhas)
+        if i and not linhas[i - 1].endswith('\n'):
+            linhas[i - 1] += '\n'
+        linhas.insert(i, linha + '\n')
+
+    _edita_relato_b3(raiz, _edita)
+
+
 def _le_id(caminho_r):
@@ -987,3 +1081,3 @@
     agora = time.time() if agora is None else agora
-    achados, sem_obra = _reprovacoes_finais(transcript_path)
+    achados, sem_obra, selos = _reprovacoes_finais(transcript_path)
     avisos, liberadas, nao_sei = [], set(), []
@@ -992,2 +1086,3 @@
         topo, mt = _topo_consistente()
+        mt_topo = mt
         tri = _triagens(raiz, est)             # Codex v1 #7: a triagem se le SOB a trava, junto do estado que ela muda
@@ -1018,4 +1113,12 @@
             nc = len(r.get('codex') or [])
+            if r.get('rearma_pendente'):
+                out[obra] = (n, nc)
+                continue
             if (n >= B3_REPROVACOES or nc >= B3_CODEX_VOLTAS) and not r.get('disparado'):
                 r['disparado'] = True
+                r.pop('b3_disparo_final', None)
+                if n == 1 and nc < B3_CODEX_VOLTAS:
+                    aid = r['reprovados'][0]
+                    if aid in selos:
+                        r['b3_disparo_final'] = [aid, *selos[aid][2]]
                 novas.append((obra, 'disparo'))
@@ -1024,4 +1127,3 @@
                 avisos.append(('DISJUNTOR', 'B3 %s: %s | obra PARADA: topo do RELATO com DESENHO (lei + pergunta '
-                               'arquivo:linha) ou ERRO-BOBO (motivo); proximo verificador final e proxima volta Codex '
-                               'verificador negados ate la' % (obra, quem)))
+                               'arquivo:linha) ou ERRO-BOBO do opus final independente se ACHADO' % (obra, quem)))
                 out[obra] = (n, nc)
@@ -1036,3 +1138,11 @@
                 continue
-            for tipo, ln in linhas_libera_b3(obra, topo, raiz):
+            candidatas = [(tipo, ln, mt_topo) for tipo, ln in linhas_libera_b3(obra, topo, raiz)
+                          if tipo != 'erro-bobo']
+            erro = _erro_bobo_b3(obra, r, selos)
+            if erro and _sha_b3(erro) not in (r.get('consumidas') or []) + r['topo_no_disparo']:
+                _publica_erro_bobo(raiz, erro)
+                novas_linhas, novo_mt = _topo_consistente()
+                candidatas += [(tipo, ln, novo_mt)
+                               for tipo, ln in linhas_libera_b3(obra, novas_linhas, raiz) if ln == erro]
+            for tipo, ln, mt in candidatas:
                 sha = _sha_b3(ln)
@@ -1110,7 +1220,7 @@
 def rearma_b3(obra, motivo, raiz=None):
-    antes = []
+    import uuid
 
-    def _fn(est):
+    def _prepara(est):
         tri = _triagens(raiz, est)
-        if tri is None:                        # Codex v2 #8/#9: trilha de triagem que nao se leu nao se rearma
+        if tri is None:
             trilha('FALHA', 'B3 %s: rearme recusado, trilha de triagem Codex ilegivel ou truncada' % obra, raiz)
@@ -1118,3 +1228,3 @@
         r = (est.get('b3') or {}).get(obra)
-        if not r and tri.get(obra):            # Codex v2 #7: obra so com triagens (nenhuma decisao ainda) tambem rearma
+        if not r and tri.get(obra):
             r = est.setdefault('b3', {})[obra] = {'reprovados': [], 'disparado': False}
@@ -1122,22 +1232,48 @@
             return False
-        antes.append(len(r.get('reprovados') or []) + len(r.get('codex') or []))
-        # Codex v1 #8 + v2 #6: TODA volta ja triada da obra (qualquer veredito) fica para tras -- nao volta a contar
-        r['rearmado'] = sorted(set(r.get('rearmado') or []) | set(r.get('reprovados') or []) | set(r.get('codex') or [])
-                               | set(tri.get(obra, {})))
-        r['reprovados'], r['codex'], r['disparado'] = [], [], False

[truncado em 20000 de 35223 caracteres]

## 29/11 18:59 · sessao 830467deaedf · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Retirei a memória de veto da c14 e o retorno antecipado de S2. A guarda larga voltou a consultar todas as perguntas ligadas à célula e a incluir o dia da própria célula. O candidato ao CSF passa `hoje` e `agora` do ato a `pergunta_viva`. **Padrão = lâmpada. Juízes novos = 0.** [cartorio.py:973](ponto/services/cartorio.py:973) · [cartorio.py:1560](ponto/services/cartorio.py:1560) · [veredito_lavrado.py:254](chamados/veredito_lavrado.py:254) · [GLOSSARIO.md:13](docs/GLOSSARIO.md:13)

**Testes sem banco.** Os 18 testes de adesão passaram. Com os mesmos dublês mínimos de Django, o recorte de 31 testes reproduziu os 24 `NameError: _tl` da c14 e passou com zero erros na cópia corrigida. A contagem AST nos quatro arquivos tocados deu **0 `except` novos**. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_e3_nb_impressao_memoria.py:181](ponto/tests/test_e3_nb_impressao_memoria.py:181) · [test_e3_pos_suite_sem_banco.py:123](chamados/tests/test_e3_pos_suite_sem_banco.py:123)

| RED | Base e mutante |
|---|---|
| **R2** | Na c14, a segunda passada reapõe o CSF. Na cópia, o mutante `veto_de_competencia → False` falhou por asserção no contador de proteção. A releitura sem adesão também falhou na c14, pela falta da segunda lavra. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_adesao_cartorio_memoria.py:530](ponto/tests/test_adesao_cartorio_memoria.py:530) |
| **R4** | A c13 e o mutante que omite `hoje=` e `agora=` chamaram `localdate()` e falharam por asserção. [test_adesao_cartorio_memoria.py:223](ponto/tests/test_adesao_cartorio_memoria.py:223) |
| **R5** | A c13 levou em conta um carimbo posterior ao ato e deixou `cods=[CSF]`. Com o relógio do ato, a pergunta só de novembro compõe e sai com `cods=[]`. O mutante de guarda sempre vetada falhou nessa igualdade. [test_adesao_cartorio_memoria.py:270](ponto/tests/test_adesao_cartorio_memoria.py:270) · [test_adesao_cartorio_memoria.py:481](ponto/tests/test_adesao_cartorio_memoria.py:481) |
| **R1** | O teste ORM fecha pela porta canônica após a primeira lavra e força o próximo ato, exigindo impressão nova, `cods=[]` e protestos vazios. Mutante proposto: reaproveitar o CSF gravado quando a classificação já saiu sem chamado vivo. A memória original da c14 era reiniciada entre atos. Base e mutante ORM **[nao verificado]**. [test_csf_turno_sem_marcos.py:234](ponto/tests/test_csf_turno_sem_marcos.py:234) · [test_csf_turno_sem_marcos.py:342](ponto/tests/test_csf_turno_sem_marcos.py:342) |
| **R3 / R6** | R6 usa uma pergunta de novembro para o gate existente manter o chamado vivo durante a primeira lavra e o consumo. R3 fotografa a pergunta de setembro após duas lavras, com `materializada_em=None` e zero `save` da pergunta. Mutante proposto: liberar o veto da primeira lavra para o E2 alcançar a pergunta. Base e mutante ORM **[nao verificado]**. [test_csf_turno_sem_marcos.py:271](ponto/tests/test_csf_turno_sem_marcos.py:271) · [test_csf_turno_sem_marcos.py:302](ponto/tests/test_csf_turno_sem_marcos.py:302) · [test_csf_turno_sem_marcos.py:368](ponto/tests/test_csf_turno_sem_marcos.py:368) |

**Limite da entrega.** O módulo ORM parou no import de `django.contrib`. Em R1/R3, a pergunta de setembro foi ancorada pela disputa, com `chamado_destino_id=None`, e o sinal de rejulgamento foi calado durante o fecho. Isso isola o segundo ato e deixa a pergunta fora do alvo de S2. Para uma pergunta com destino direto, o fecho ainda pode acionar S2. Se o próprio B5.3b fechar o chamado, a releitura no mesmo ato já pode retirar o CSF. O consumo dos eventos da segunda lavra, o efeito em produção e a suíte integral ficam **[nao verificado]**. [test_csf_turno_sem_marcos.py:5](ponto/tests/test_csf_turno_sem_marcos.py:5) · [test_csf_turno_sem_marcos.py:342](ponto/tests/test_csf_turno_sem_marcos.py:342) · [models.py:315](chamados/models.py:315) · [cartorio.py:1087](ponto/services/cartorio.py:1087) · [cartorio.py:1685](ponto/services/cartorio.py:1685)

| Campo | Quem escreve e quem lê |
|---|---|
| `cods` | O suprajuiz emite CSF com chamado vivo. O cartório escreve `out['cods']`. A lavra e B5.3b leem a classificação. [supra_juiz.py:479](ponto/supra_juiz.py:479) · [cartorio.py:1584](ponto/services/cartorio.py:1584) · [cartorio.py:1617](ponto/services/cartorio.py:1617) · [cartorio.py:1685](ponto/services/cartorio.py:1685) |
| `protestos` e retenção | A porta da célula grava `protestos`. A folha lê `veredito` e `protestos` e deriva a retenção, que `o_que_segura` publica. O E2 lê `veredito` para selecionar candidatas. [celula.py:1127](ponto/portas/celula.py:1127) · [export.py:1409](folha/export.py:1409) · [fora_da_folha.py:302](folha/fora_da_folha.py:302) · [reconciliador.py:740](chamados/reconciliador.py:740) |
| Estado do chamado | `_gravar_estado` persiste a transição após o gate de fechamento. Cartório e S143 leem o estado. [models.py:240](chamados/models.py:240) · [models.py:308](chamados/models.py:308) · [models.py:683](chamados/models.py:683) · [cartorio.py:1474](ponto/services/cartorio.py:1474) · [signals.py:91](chamados/signals.py:91) |
| Carimbos | A porta da célula grava `julgada_em` e `impressao`, lidos pelo cartório. A porta da pergunta grava a materialização lida pelo E2. S2 grava `veredito_lavrado`, `julgado_em` e `janela_expira_em`. [celula.py:1231](ponto/portas/celula.py:1231) · [cartorio.py:1498](ponto/services/cartorio.py:1498) · [models.py:3420](chamados/models.py:3420) · [reconciliador.py:749](chamados/reconciliador.py:749) · [veredito_lavrado.py:270](chamados/veredito_lavrado.py:270) |

**Arquivos tocados:** [cartorio.py](ponto/services/cartorio.py:973), [veredito_lavrado.py](chamados/veredito_lavrado.py:254), [test_adesao_cartorio_memoria.py](ponto/tests/test_adesao_cartorio_memoria.py:217) e [test_csf_turno_sem_marcos.py](ponto/tests/test_csf_turno_sem_marcos.py:228). Os testes que exigiam a memória da c14 foram revistos para exigir a releitura, e a prova de S2 passou para a foto e o `save` observados em R3. A certificação fica com o Code e o opus. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_csf_turno_sem_marcos.py:368](ponto/tests/test_csf_turno_sem_marcos.py:368) · [LEIS.md:147](docs/LEIS.md:147)

## 29/11 18:48 · sessao b2d9356b0630 · RAMO2-HERANCA-VAO · construtor · origem=Code

Implementei a c7 na cópia. Em vínculo único, o vão de até 6 h volta a herdar o dia do período anterior fechado. Na troca de vínculo, a herança só cede quando os dois juízos reconhecem as duas pontas dos pares e atribuem cada par ao seu dia. Conferi byte a byte que o diff do motor está dentro do bloco c6:2562–2611. A contagem de `except` ficou em **37 → 37** nos arquivos tocados, sendo **18 → 18** no motor. [motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562)

### Os dois REDs da bateria

| Caso | Linha da c6 e efeito observado |
|---|---|
| **F10i** | `ponto/motor_calculo_v2.py:2595` marcava `_novo_turno` pelo juízo local mesmo sem troca. Em `:2607`, isso impedia a herança e deixava a cauda de 120 min fora dos períodos de trabalho do caso. A c6 deu **1 par e 270 min**. A c7 deu **2 pares, 390 min e os mesmos 90 min noturnos de relógio e 102,86 legais**. [Bateria:1696](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:1696) |
| **B-I28** | O mesmo veto da c6 em `:2595` e `:2607` deixava a cauda de 11 min cair no dia de folga. A reprodução deu **1 período de trabalho e 1 de folga trabalhada**. A asserção própria de B-I28 na cópia é **2 períodos de trabalho, zero de folga trabalhada, 731 min trabalhados e 11 min de HE50**. Ela passou na c7 com a bateria intacta. Os 390/270 min são do F10i. [Bateria:5179](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5179) · [Bateria:5225](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5225) | [nao verificado]

### Bloqueios do ver1 e fluxo dos dados

| Campo ou função | Quem escreve e quem lê |
|---|---|
| **Batidas, vínculo e DNA da borda** | O registro grava `timestamp` e `tipo`. As portas de vínculo e célula gravam vigência, tipo de escala, geradora e DNA. `batidas_apuraveis` fornece as marcações. `apurar_por_fatia` carrega a célula e os candidatos da borda antes de chamar `vinculo_do_dia`. Folha, Espelho e PDF usam o mesmo limite de busca para a geometria. O PDF conserva seu recorte anterior de apresentação. [registro_batida.py:170](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/registro_batida.py:170) · [vinculo.py:1121](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/colaboradores/services/vinculo.py:1121) · [celula.py:289](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/portas/celula.py:289) · [turnos.py:2941](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/turnos.py:2941) · [alimentacao.py:229](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/escala/alimentacao.py:229) · [fechamento.py:305](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:305) · [janelas.py:10](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/janelas.py:10) · [pdf_espelho.py:271](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:271) |
| **`_turnos_na_virada`, `data_jornada` e `_dias_do_corte_da_virada`** | `apurar_por_fatia` obtém as respostas de `_turnos_do_juiz` e instala os mapas na instância. O laço de `MotorBase` lê `_turnos_na_virada`, decide `data_jornada`, publica o dia por entrada e usa o mesmo dia no corte. A adaptação de `_dia_do_turno`, instalada só durante a fatia, entrega esse dia ao agrupamento diário de Comercial e Turno Partido. O `finally` restaura a instância. [fechamento.py:178](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:178) · [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:410) · [motor_calculo_v2.py:2601](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2601) · [motor_calculo_v2.py:2632](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2632) · [Turno Partido:3128](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3128) · [Comercial:3524](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3524) |
| **`dia_da_jornada`, `dia_do_corte_da_virada`, `periodos` e `periodos_ft`** | O motor cria os períodos e o mapa de jornada. `apurar_por_fatia` mescla o mapa e publica os dias decididos na virada por `id(periodo)`. Na virada, o filtro de feriado entrega os pares ao laço e `particionar_ft` lê o dia publicado. `DiaPago` agrupa pelo mapa composto. O TXT novo usa os objetos do fechamento em leitura. [motor_calculo_v2.py:2661](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2661) · [fechamento.py:431](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:431) · [fechamento.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:471) · [regras.py:428](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/calculador/regras.py:428) · [dia_pago.py:197](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/dia_pago.py:197) · [folha/views.py:215](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:215) · [folha/views.py:276](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:276) | [nao verificado]
| **Resumo e linhas do Espelho e do PDF** | `montar_dias` lê o dia publicado para os totais e cartões de turno na virada. O GET e o PDF recebem essas linhas do Espelho. Para os totais do período livre, o PDF soma os períodos devolvidos pela mesma `apurar_por_fatia`. No caso de sobreposição reproduzido, o PDF da c6 dava **5 h** e o Espelho **0 h**. Com a cura, os dois deram **0 h**. [espelho.py:430](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:430) · [ponto/views.py:162](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/views.py:162) · [pdf_espelho.py:422](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:422) · [pdf_espelho.py:603](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:603) · [Teste PDF:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:237) | [nao verificado]

**Cartório e `supra_juiz`.** A divergência apontada descreve dois campos com contratos próprios. `realizado_dos_turnos` mede o fato pelas marcações e pela pausa. O Cartório grava esse realizado na ata e o `supra_juiz` lê o campo da grade lavrada. O corte da fatia atribui períodos da apuração. No Comercial, o agrupamento diário e o mapa publicado leem o corte, e os filtros semanais de banco e DSR ainda usam a data civil nos pontos fora do bloco autorizado. Efeito desses caminhos na frota **[nao verificado]**. [turnos.py:707](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/turnos.py:707) · [cartorio.py:759](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/cartorio.py:759) · [supra_juiz.py:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/supra_juiz.py:237) · [Banco:3642](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3642) · [DSR:3663](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3663) [nao verificado]

### RED → mutante

- **F10i, B-I28 e vínculo único.** Recolocar o veto pelo juízo local quando falta a virada reproduziu os dois REDs da bateria e derrubou A, B e os subcasos de D sem troca em 0 h e 6 h. As expectativas de A, B e do trecho sem troca de D seguem a herança anterior à c1. [F10i:1696](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:1696) · [B-I28:5179](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5179) · [A e B:53](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:53) · [D:109](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:109)
- **`_juizos=None`.** Substituir a leitura do mapa por `None` causou **8 falhas de asserção e zero erros**. Em D, a virada perde o dia 21 nos vãos de 0 h e 6 h. O controle de 6 h + 1 s passa. [Leitura mutada:2601](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2601) · [D:109](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:109)
- **Comercial e Turno Partido.** Devolver o juízo local no leitor da fatia fez os dois motores publicarem a cauda no dia 21. [Teste:172](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:172) [nao verificado]
- **PDF e Espelho.** Carregar a célula da borda só quando a vigência não responde, ou entregar ao PDF só as batidas do envelope curto, fez o PDF divergir do Espelho. Os mutantes foram rodados separadamente. [Teste:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:237) [nao verificado]
- **Resumo e cartões.** Recortar a soma pela data civil fez o resumo voltar de **9 h / 0 h** para **4 h / 5 h**. Tirar a leitura do corte dos cartões voltou a exibir um cartão em cada dia. [Teste:299](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:299) [nao verificado]
- **Feriado e folga trabalhada.** Recolocar o filtro de feriado na virada fez a fatia perder 300 min. Em outra execução, fazer `particionar_ft` consultar novamente o turno local moveu a cauda do dia 20 para o 21. [Teste:340](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:340) [nao verificado]

**Validação sem banco.** Rodei **53 testes** com substitutos de Django, ORM e renderização em memória e `PYTHONDONTWRITEBYTECODE=1`. Passaram os 16 testes da obra, incluindo os casos 1–3 e D, os dois métodos originais da bateria e 35 regressões de composição, Espelho e feriado, incluindo o C7. `git diff --check` passou. [Testes da obra:35](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:35) · [Composição:67](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_composicao_de_fatias_e_total.py:67) · [Espelho:132](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:132) · [C7:1092](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz.py:1092) [nao verificado]

**Arquivos tocados.** [motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562), [fechamento.py:178](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:178), [janelas.py:10](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/janelas.py:10), [espelho.py:51](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:51), [regras.py:398](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/calculador/regras.py:398), [pdf_espelho.py:271](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:271) e [test_ramo2_heranca_vao.py:53](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:53).

**Pendente de Code e Opus [nao verificado].** Suite com ORM real, GET completo, renderização do PDF, diff de frota em pista e sombra, lista das viradas por colaborador e efeito sobre exportadas. A guarda da 09 continua no caminho de escrita, a leitura guardada busca o mensal gravado e o PDF do TXT lê a exportação gravada. [Guarda 09:37](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:37) · [Leitura guardada:761](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:761) · [PDF do TXT:845](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:845) [nao verificado]

## 29/11 18:40 · sessao d6d25837a1b4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c14.** O fecho ordinário preserva o CSF dentro do mesmo ato, e a prova do candidato agora usa o relógio do ato. A proteção da pergunta volta a ficar exposta quando outro ato rejulga a célula. Reproduzi em memória a passagem de `cobranca_indevida` para `concorde` e a volta da pergunta ao seletor de E2. O carimbo efetivo depois desse segundo ato e o verde dos RED_4 com ORM ficam [nao verificado]. `app/ponto/services/cartorio.py:1046–1050,1209–1212,1493–1524,1580–1612`, `app/chamados/reconciliador.py:747–762`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5,228–232`.

## (a) Os três bloqueios da c13

| Bloqueio da c13 | Triagem da c14 |
|---|---|
| **(b) Fecho ordinário** | **SEM ACHADO dentro do mesmo ato.** O B5.3b continua podendo resolver o chamado. A passada seguinte classifica com os vivos relidos e repõe `COBRANCA_SEM_FURO` antes da lavra. O fecho usa `cobranca_indevida`, calculada antes dessa reposição. Se a releitura perder a adesão, o ramo sem adesão pula a célula já protegida e conserva a primeira lavra. **BLOQUEIA** no rejulgamento posterior, descrito em (b). `app/ponto/services/cartorio.py:1102–1106,1300–1304,1493–1498,1580–1612,1713–1726,2001–2028`. |
| **(d) Fixture e mordida** | **SEM ACHADO na fixture. BLOQUEIA na prova ORM.** Os dois RED_4 deixam só a pergunta de setembro na disputa do caso, exigem plano `([], [])` antes do ato e conferem o chamado resolvido por `sistema` depois. A pergunta de novembro e a conversa que seguravam o fecho saíram. A execução ORM parou no import de `django.contrib`. `app/ponto/tests/test_csf_turno_sem_marcos.py:5,262–275,285–305`. |
| **(e) Relógio da prova** | **SEM ACHADO no caminho apontado pelo ver1.** O candidato passa `hoje` e `agora` a C6, e C6 os repassa à janela e à classificação da falta. O mutante que omite os argumentos voltou a chamar `localdate()` e falhou por asserção. `app/ponto/services/cartorio.py:973–989,1584–1586`, `app/chamados/juizes.py:633–646,914–946,1571–1578`, `app/ponto/tests/test_adesao_cartorio_memoria.py:254–299`. |

## (b) Memória do veto, alcance e cura 1

**SEM ACHADO no escopo por thread e por ato.** `_tl.csf_vetado` é estado novo em memória. `julgar_colab` instala `{}` ao entrar e restaura o valor anterior no `finally`. O corpo escreve, por PK da célula, o `codigo`, os `dias_por_pergunta` que F6 leu e a referência ao `memo_competencia`. O corpo lê a entrada no ramo sem adesão e nas passadas de classificação. `pergunta_vetada_no_csf` lê a entrada por FK da célula e PK da pergunta, e consulta o veto canônico com os dias guardados. O memo de K6 guarda o resultado por empresa, mês e ano. `app/ponto/services/cartorio.py:32–35,993–1004,1046–1050,1185–1212,1219,1300–1304,1461,1580–1609`, `app/chamados/services/fio.py:1470–1480,1501–1524`, `app/chamados/services/vigia_fio.py:845–855`.

- **Outro colaborador ou thread.** O próximo `julgar_colab` do mesmo processo começa com mapa vazio. Uma chamada incidental na mesma thread só encontra o veto se coincidirem FK da célula e PK da pergunta. O helper usa a empresa de `_tl.colaborador` e faz a identificação por essas duas chaves. Outra thread tem seu próprio `_tl`. `calado()` só altera `_tl.ativo`. `app/ponto/services/cartorio.py:32–35,109–129,993–1004,1046–1050,1209–1212`, `app/ponto/management/commands/processar_cartorio.py:59–65`.
- **Cron e view fora do ato.** Sem entrada no mapa, `lavrar` segue pela S2 usual. O cron `lavrar_perguntas_stale --apply` seleciona perguntas com destino vivo, então o chamado resolvido da fixture fica fora desse recorte. O GET do placar lê a projeção ou monta o painel, e o leitor do fio consulta o campo ou o juiz. Uma transição iniciada por request pode chegar a `_gravar_estado` e relavrar pela S2 usual. O consumidor de eventos chama E2 para o colaborador inteiro e relê a célula gravada. `app/config/crons.py:390–394`, `app/chamados/management/commands/lavrar_perguntas_stale.py:50–60,86–90`, `app/chamados/views.py:848–870`, `app/chamados/services/raiox.py:182–194`, `app/chamados/models.py:211–215,308–325`, `app/chamados/reconciliador.py:1493–1515`.
- **Cura 1 da c9.** A primeira lavra de novembro e a precedência do avulso seguem. O `continue` da c14 tem efeito na releitura sem adesão, depois que essa célula já foi julgada no ato. Nesse ramo conserva a ata, a impressão e o veredito da primeira passada. O mutante que devolve o descarte da ata e o `continue` à primeira passada falha em `julgada_em`. `c9/opus/laudo.md:14`, `app/ponto/services/cartorio.py:1300–1304,1593–1612,2001–2028,2215–2234`, `app/ponto/tests/test_adesao_cartorio_memoria.py:215–222,521–551`.

**BLOQUEIA no ato seguinte que efetivamente rejulga.** Mantive os insumos da sonda de memória e forcei só a segunda rodada. O primeiro ato resolveu o chamado e deixou `cobranca_indevida` com `[CSF]`. O segundo lavrou `concorde` com `[]`, e o seletor real de E2, com ORM dublado, voltou a devolver a pergunta. O código explica o resultado: o mapa foi limpo, o chamado resolvido saiu de `vivos` e o classificador exige chamado vivo para emitir CSF. O cron ordinário pode pular pela impressão. Com `--forcar` ou uma impressão nova, chega de novo à classificação. A folha deriva a retenção do veredito e dos protestos gravados. `app/ponto/tests/test_adesao_cartorio_memoria.py:345–354,428–435,499–569`, `app/ponto/services/cartorio.py:1046–1050,1209,1493–1524,1580–1612`, `app/ponto/supra_juiz.py:476–484`, `app/folha/export.py:1409–1433`, `app/config/crons.py:616`.

**FILA para a lacuna geral da B2b.** No caminho específico acima, se C6 der a pergunta por morta, C20 deixar passar e a porta aceitar, E2 pode gravar `celula_absolveu`. E2 chama `carimbar` diretamente, e a guarda geral de escrita depende de cerca ou coletor. A gravação depois do segundo ato, alterações no TXT ou no retrato, ocorrência e quantidade em produção são [nao verificado]. `app/chamados/reconciliador.py:695–704,747–794`, `app/chamados/models.py:3497–3523,3863–3867`, `app/chamados/services/fio.py:1544–1551,1635–1649`.

## (c) `lavrar(p)` e chamadores

**SEM ACHADO de segundo juiz ou segundo escritor.** É uma guarda adicional de escrita na S2. O cartório já decidiu o veto agregado para a célula. `pergunta_vetada_no_csf` aplica o mesmo `veto_de_competencia` aos dias guardados daquela pergunta. É uma segunda **consulta** ao veto, com universo menor e o mesmo memo. Se vetada com `salvar=True`, `lavrar` devolve `p.veredito_lavrado` da instância antes de chamar o juiz S2, ler o relógio, atribuir os três campos ou salvar. K6 continua em `folha.export.competencia_entregue`. `app/ponto/services/cartorio.py:993–1004,1593–1600`, `app/chamados/veredito_lavrado.py:254–280`, `app/chamados/services/fio.py:1470–1480`, `app/core/juizes.py:350`.

| Modo | Chamadores diretos na cópia |
|---|---|
| `salvar=True` por padrão | `_gravar_estado`, após cruzar a fronteira dos encerrados, para perguntas de destino ainda sem validação pelo ato. Também o comando `lavrar_perguntas_stale`. `app/chamados/models.py:285,308–325`, `app/chamados/management/commands/lavrar_perguntas_stale.py:86–90`. |
| `salvar=False` | Reuso em `_nascer`, `carimbar` quando pede S2, `reapontar_resolvedora`, `rechavear_data_evento` e `relavra_via.relavrar`. Esses caminhos calculam em memória e gravam com a operação que os chamou. A guarda nova cobre o modo `salvar=True`. `app/chamados/veredito_lavrado.py:260–279`, `app/chamados/models.py:3306–3315,3511–3523`, `app/chamados/services/fio.py:1084–1088,1194–1203`, `app/chamados/services/relavra_via.py:114–128`. |

## (d) Mordida e RED_4 ORM

**SEM ACHADO nos alvos de memória.** Rodei os 18 testes do arquivo, todos verdes. Em memória, desabilitar a composição na primeira passada deu três falhas de asserção no contador e zero erros. Os mutantes isolados falharam com `cods=[]` sem a reposição do CSF, `nunca_bateu` com protestos vazios sem o pulo da releitura sem adesão, `save()` indevido sem a guarda da S2, `localdate()` chamado sem o relógio do ato e `julgada_em` antigo ao reintroduzir o raio da c9. Ao forçar somente o veto de competência a liberar, o caso avulso falhou no contador e o caso em lote bateu num `NameError` do dublê no ramo adiado. Esse erro fica fora da prova de mordida. `app/ponto/tests/test_adesao_cartorio_memoria.py:215–299,345–381,465–486,521–551`, `app/ponto/services/cartorio.py:1072–1073,1083–1096,1300–1304,1597–1612`.

**BLOQUEIA na execução ORM.** Os dois RED_4 **afirmam** `cods == [CSF]`, `protestos == [CSF]` e retenção `espelho_cobranca_indevida` antes e depois do consumo. Exigem IDs novos, zero falhas, chamada ao E2 real por `wraps` e `processado_em == self.agora` para cada ID. Também comparam pergunta, decisões, foto de setembro, TXT e retrato. O `cods` pós-consumo é o mesmo `out` em memória. As releituras de célula, retenção e eventos são as verificações persistidas. O módulo falhou no import, antes da fixture. Verde ORM, mordida ORM sem a regra e com mutante, e suíte integral ficam [nao verificado]. `app/ponto/tests/test_csf_turno_sem_marcos.py:5,247–260,277–330`, `app/chamados/reconciliador.py:1483–1488,1547–1558`.

## (e) Quem escreve e quem lê

| Campo ou valor | Escritor → leitor |
|---|---|
| `_tl.colaborador`, `_tl.csf_vetado`, `codigo`, `dias_por_pergunta`, `memo` | `julgar_colab` instala e restaura o estado. O corpo grava a entrada a partir de `cods` e F6. O corpo relê a presença e o código. S2 lê os dias por `celula_id` e `pk`, e o vigia preenche e lê o memo de K6. `app/ponto/services/cartorio.py:993–1004,1046–1050,1209,1300–1304,1461,1580–1609`, `app/chamados/services/vigia_fio.py:849–855`. |
| `hoje`, `agora`, `compor_csf`, `salvar` | O comando e o avulso fornecem os relógios. `julgar_colab` habilita composição na primeira passada. O corpo, o candidato, C6 e a porta da célula consomem os relógios. Cada chamador S2 escolhe o modo de gravação. `app/ponto/management/commands/processar_cartorio.py:38–39,65`, `app/ponto/services/cartorio.py:973–985,1058–1073,1102–1106,1215–1219,2001–2028,2180,2215–2218`, `app/chamados/veredito_lavrado.py:254–279`. |
| Pergunta e disputa: `pk`, `celula_id`, `disputa_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`, `fechada_em` | `_nascer` insere, `gravar_dia_do_fato` atribui a data, o reaponte muda o destino, o rechaveamento pode mudar a célula e `DisputaSupervisao.fechar` grava o fecho. Candidato, F6, S2, gate do chamado e S143 leem essas identidades e datas. `app/chamados/models.py:361–387,2191–2193,3318–3328`, `app/chamados/services/fio.py:950–961,1084–1088,1194–1203,1501–1524`, `app/ponto/services/cartorio.py:973–1004,1593–1596`, `app/chamados/services/disputa_emissao.py:2044–2048`. |
| Resposta, validação, `materializada_em`, `materializada_por_id`, `via_resolucao`, decisões e os três campos S2 | Emissão e validação gravam resposta e validação. A porta de carimbo atribui a materialização e a via. `DecisaoPergunta.registrar` persiste a sequência e a projeção aplicável. S2 atribui `veredito_lavrado`, `julgado_em`, `janela_expira_em`. C6 lê a decisão composta, E2 lê os carimbos, a varredura stale e a tarefa do dia leem a lavra S2. `app/chamados/services/disputa_emissao.py:1532–1533,1762–1768`, `app/chamados/services/validacao.py:164–179`, `app/chamados/models.py:3420–3424,3508–3523,4789–4824`, `app/chamados/veredito_lavrado.py:213–234,254–279`, `app/chamados/juizes.py:1502–1524`, `app/chamados/reconciliador.py:747–762`, `app/chamados/services/raiox.py:31–48`, `app/chamados/services/tarefa_do_dia.py:440–444`. |
| Chamado: identidade, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento` | `abrir` e `criar` inserem, o emissor fornece contexto e `_gravar_estado` faz a transição. Cartório e catálogo leem identidade, classe e contexto. Cartório e S143 leem estado. RED_4 confirma estado, via e instante. `app/chamados/models.py:233–257,304–325,899,1120–1165`, `app/ponto/management/commands/processar_alertas_avancados.py:121–129`, `app/ponto/services/cartorio.py:964–970,1493–1498,1713–1726`, `app/chamados/signals.py:91–117`, `app/ponto/tests/test_csf_turno_sem_marcos.py:292–299`. |
| Célula e adesão: `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo, primeira batida; lavra de `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Geração e edição escrevem a previsão. Registro, retratação e restauração definem as batidas que `primeira_batida` lê. `lavrar_veredito` e `carimbar` escrevem a lavra. O cartório lê impressão e carimbos, C6 e E2 leem a célula, e a folha lê veredito e protestos. `app/ponto/portas/celula.py:289–310,646–659,1127–1141,1226–1238`, `app/ponto/registro_batida.py:170–178,287–318`, `app/ponto/services/adesao.py:30–36`, `app/ponto/services/cartorio.py:1258–1266,1294–1304,1507–1524,2001–2028`, `app/chamados/juizes.py:1547–1570`, `app/chamados/reconciliador.py:747–762`, `app/folha/export.py:1409–1433`. |
| `cods`, `cobranca_indevida`, `rejulgar`, `julgadas`, `reconciliados`, `csf_competencia_protegida` | O corpo produz. B5.3b lê o bool da passada e escreve a fila. O orquestrador drena a fila, usa as datas de `cods` na fábrica e agrega o resultado ao lote. A projeção da lavra e a porta leem a lista de códigos, que agora pode conter CSF da passada anterior. O comando lê o contador de proteção e o RED lê o resultado do ato. `app/ponto/services/cartorio.py:1102–1133,1182–1209,1597–1612,1642–1646,1713–1726,2004,2031–2038`, `app/ponto/management/commands/processar_cartorio.py:66–72`, `app/ponto/tests/test_csf_turno_sem_marcos.py:290–299,319–322`. |
| Empresa, corte, competência, TXT, retrato, retenção e outbox | Cadastro grava o corte, a janela o lê, registro e invalidação do TXT alimentam K6, e o comando do retrato grava `linhas` e `lavrado_em`. A folha deriva a retenção e `o_que_segura` a publica. A porta da célula emite `EventoCelula`. O consumidor lê pendentes e atualiza `processado_em` ou `tentativas` e `erro`. RED_4 fotografa esses registros e a trilha. `app/colaboradores/views.py:547–563`, `app/ponto/janelas.py:42–63`, `app/folha/models.py:143–187`, `app/folha/export.py:685–699,1395–1433`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/fora_da_folha.py:298–319`, `app/ponto/portas/celula.py:981–1002`, `app/chamados/reconciliador.py:1389–1392,1493–1502,1547–1558`, `app/ponto/tests/test_csf_turno_sem_marcos.py:252–260,307–330`. |

- **SEM ACHADO de `except` novo. FILA para o alcance da falha.** A consulta nova fica antes do `try` de S2. Se a consulta levantar dentro de `_gravar_estado`, o savepoint da relavra e o `engolir` existentes tratam a falha do lote de relavra, com registro de erro. A transição já escrita fica no atomic externo. `app/chamados/veredito_lavrado.py:260–273`, `app/chamados/models.py:292–325`, `app/core/observ.py:73–91`.
- **FILA para os relógios preexistentes.** `_gravar_estado` ainda lê `_tz.now()` para `resolvido_em`. S2 chama o juiz sem relógio explícito e lê `timezone.now()` para `julgado_em`. O RED_4 congela `timezone.now`, então a igualdade com `self.agora` confere o valor gravado, sem provar sua propagação desde a borda. `app/chamados/models.py:252–257`, `app/chamados/veredito_lavrado.py:265–279`, `app/ponto/tests/test_csf_turno_sem_marcos.py:59–61,295–297`.
- **SEM ACHADO no tratamento de dia indecidível.** Mapa, célula ou dias ausentes fazem o helper devolver `False` e seguir pela S2 usual. Um conjunto com `None` chega ao veto canônico e preserva a lavra antiga. A ausência do mapa no ato seguinte é o alcance que bloqueia em (b). `app/ponto/services/cartorio.py:993–1004`, `app/chamados/services/fio.py:1470–1480`, `app/chamados/veredito_lavrado.py:260–279`.
- **SEM ACHADO na troca deliberada de asserção.** A foto integral do chamado foi substituída por três campos esperados de uma transição e por `reconciliados == 1`. As demais colunas do chamado deixaram de ser comparadas. As fotos da pergunta, das decisões e da 09 continuam integrais, com nova conferência da pergunta depois do consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:252–260,277–305,324–330`.

## 29/11 18:33 · sessao c605aac0f632 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c14 na cópia. Os 18 testes de memória passaram. Os quatro REDs novos falharam por asserção na base e com seus respectivos mutantes. O RED_4 ORM parou no import de `django.contrib`. A execução ORM, a suíte integral e o efeito em produção ficam **[nao verificado]**. `ponto/tests/test_adesao_cartorio_memoria.py:218`, `ponto/tests/test_csf_turno_sem_marcos.py:5`

### Desenho em três linhas

- A primeira passada guarda por célula o CSF que `classificar_dia` emitiu e que `veto_de_competencia` protegeu pelos dias de `dias_das_perguntas` e pelo dia da célula. `ponto/services/cartorio.py:1578`, `ponto/services/cartorio.py:1593`
- B5.3b e a releitura pós-emissão usam a mesma decisão do ato. O fecho ordinário lê a classificação da passada corrente, e a lavra conserva o CSF protegido. `ponto/services/cartorio.py:1106`, `ponto/services/cartorio.py:1164`, `ponto/services/cartorio.py:1605`
- A relavra S2 consulta o mesmo veto pelos dias próprios da pergunta. A classificação, a transição do chamado e a gravação da célula continuam nas autoridades existentes. `ponto/services/cartorio.py:993`, `chamados/veredito_lavrado.py:263`, `chamados/models.py:308`, `ponto/services/cartorio.py:2004`

### RED → mutante

| RED | Mutante e resultado |
|---|---|
| **Fecho ordinário e RED_4** | Esvaziar o veto do ato antes da segunda passada faz `cods[DIA]` cair de `[COBRANCA_SEM_FURO]` para `[]` em memória. A fixture ORM usa uma única pergunta datada na 09, exige o chamado resolvido e confere `cods`, protestos, retenção, `processado_em` e as fotos da 09 após o consumo. O mesmo mutante no ORM fica **[nao verificado]**. `ponto/tests/test_adesao_cartorio_memoria.py:534`, `ponto/tests/test_csf_turno_sem_marcos.py:270`, `ponto/tests/test_csf_turno_sem_marcos.py:295`, `ponto/tests/test_csf_turno_sem_marcos.py:317` |
| **Releitura sem adesão** | Remover a guarda desse ramo deixa a segunda passada sobrescrever a lavra com `nunca_bateu` e `protestos=[]`. `ponto/services/cartorio.py:1302`, `ponto/tests/test_adesao_cartorio_memoria.py:535` |
| **Relógio do candidato** | Voltar a `pergunta_viva(pergunta)` faz o C6 chamar `timezone.localdate()` uma vez. O RED congela o relógio e confere `hoje` na janela e `agora` em `classificar_falta`. `ponto/services/cartorio.py:985`, `ponto/tests/test_adesao_cartorio_memoria.py:295` |
| **Relavra S2** | Remover a consulta ao veto em `lavrar` faz a pergunta entregue receber um `save`. O teste também exige a gravação da pergunta aberta da mesma célula. `chamados/veredito_lavrado.py:263`, `ponto/tests/test_adesao_cartorio_memoria.py:249` |

### Quem escreve e quem lê

| Valor | Escritor → leitor |
|---|---|
| `cods` | O corpo do cartório grava a classificação em memória. O orquestrador lê as datas julgadas para acionar a fábrica. `ponto/services/cartorio.py:1612`, `ponto/services/cartorio.py:1119` |
| `protestos` | `lavrar_veredito` atribui e `carimbar` persiste. A folha lê a coluna para derivar a retenção, e o cartório lê a mesma coluna para contar protestos. `ponto/portas/celula.py:1129`, `ponto/portas/celula.py:1238`, `folha/export.py:1423`, `ponto/services/cartorio.py:1183` |
| Estado do chamado | `_gravar_estado` persiste a transição. O cartório relê `status_local` para montar `vivos`. `chamados/models.py:240`, `chamados/models.py:308`, `ponto/services/cartorio.py:1493` |
| Retenção | `motivos_retencao_celula` deriva `espelho_cobranca_indevida` do veredito e dos protestos. `o_que_segura` lê essa derivação. `folha/export.py:1409`, `folha/export.py:1431`, `folha/fora_da_folha.py:130`, `folha/fora_da_folha.py:302` |
| Carimbos | `PerguntaDisputa.carimbar` grava a materialização pela porta da decisão. E2 filtra pelo carimbo e consulta C6. O consumidor grava `EventoCelula.processado_em`, que o seletor de pendentes lê. `chamados/models.py:3420`, `chamados/models.py:3523`, `chamados/reconciliador.py:748`, `chamados/reconciliador.py:783`, `chamados/reconciliador.py:1556`, `chamados/reconciliador.py:1392` |

**Arquivos tocados, com 0 cláusulas `except` adicionadas.** `ponto/services/cartorio.py:973`, `chamados/veredito_lavrado.py:254`, `ponto/tests/test_adesao_cartorio_memoria.py:218`, `ponto/tests/test_csf_turno_sem_marcos.py:228`

## 29/11 18:27 · sessao 8d5f3bb46515 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

**BLOQUEIA a c2.** O lançador valida sessão e contexto, mas um segundo documento no mesmo frame e na mesma URL ainda pode publicar `pronto` e `larguraViewport`. O encerramento mudou no caminho exercitado pela c1. A cura do `TimeoutExpired` continua [nao verificado]. (`L:76–109`, `L:142–174`, `L:177–190`, `falhas.txt:27`)

Referências de arquivo usadas abaixo:

- `L` — [smoke_feriado_chromium.js](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/smoke_feriado_chromium.js)
- `C` — [smoke_feriado_chromium_controlado.js](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/smoke_feriado_chromium_controlado.js)
- `T` — [test_smoke_feriado_chromium.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_feriado_chromium.py)
- `F` — [test_smoke_clique_feriado_vira_trabalho.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py)
- `A` — [test_smoke_clique_ausencia_efeito.py](/home/ronald/codex_ws/4b088e87b0a418029b56a9a3bd08bae64b0cae01/app/core/tests/test_smoke_clique_ausencia_efeito.py)

### (a) BLOQUEIA — identidade do documento

- Os **eventos** passam pela sessão anexada, e `smokeRegistra` só entra pelo ID do contexto default que o lançador guardou para o frame principal. Já as **respostas a comandos** são consumidas por `id` antes do filtro de sessão. Uma resposta com ID pendente e `sessionId` divergente ainda resolve ou rejeita o comando. Emissão desse quadro pelo Chromium real [nao verificado]. (`L:69–90`, `L:101–109`, `L:112–116`, `L:142–147`)
- **Caminho que publica de outro documento.** Um novo contexto default no mesmo frame substitui `contextoPrincipal` e zera `urlDocumento`. Se esse outro documento carregar a mesma `urlInicial`, o script instalado para novos documentos informa a mesma URL e `leBinding` aceita sua medição. Na recarga, qualquer contexto posterior do frame principal com `urlDaRecarga` satisfaz a mesma guarda depois que o primeiro GET correspondente arma `recargaSolicitada`. O lançador lê da resposta de `Page.navigate` apenas `errorText`, e o GET arma a flag antes de servir o documento, inclusive antes de decidir entre 200 e 404. Ocorrência no recorte ou na pista [nao verificado]. (`L:78–88`, `L:101–109`, `L:120–139`, `L:153–157`, `L:172–174`)
- O consumidor real da recarga é o smoke de ausência. Ele muda a URL do documento inicial com `history.replaceState`, aciona o formulário e espera um novo documento na URL da lista. Registrar a URL antes dos scripts preserva a distinção nesse fluxo. O teste controlado de “outro documento” usa `about:blank`, e o de recarga troca ao mesmo tempo o ID do contexto e a URL. Falta o caso de dois documentos com a mesma URL. (`A:35–47`, `A:59–89`, `A:148–192`, `app/templates/ponto/ausencias.html:257–268`, `L:153–157`, `C:43–63`, `T:59–69`)

### (b) BLOQUEIA — cura do timeout da c1 em aberto

- **A c2 toca o caminho da falha.** O recorte mostra que o `subprocess.run` da c1 esgotou 10 s. A c2 dá tratamento às rejeições de ambos os comandos Fetch pendentes, marca `encerrando` antes de `kill()` e testa um filho que responde à navegação, deixa os dois Fetch pendentes e sai ao receber `SIGTERM`. Isso cobre o encerramento com rejeições pendentes sob `--unhandled-rejections=strict`. A etapa em que a c1 travou, a causa do timeout e a passagem da c2 na pista estão [nao verificado]. (`falhas.txt:12–27`, `L:41–63`, `L:91–96`, `L:177–190`, `C:68–88`, `T:19–43`)
- **O teto de 10 s é do teste controlado.** Ele já aparece na falha da c1 e continua na c2. Na comparação com o main fornecida, `T` é arquivo novo. O smoke real mantém **120 s** no Python e o lançador mantém **30 s** para esperar `fim`. Esses 30 s começam após a configuração CDP, e `mede()` ainda aguarda a resposta de `Page.navigate` antes de devolver `resultado`. As três esperas CDP acrescentadas ficam antes do prazo interno. A possibilidade de o Python ainda atingir o teto externo permanece. (`falhas.txt:27`, `diff.patch`, cabeçalhos de `T` e hunks de `L` e `F`, `T:19–24`, `F:598–610`, `L:142–174`) [nao verificado]

### (c) BLOQUEIA — mordida parcial

Leitura estática dos contrafactuais. Execução da c2 e dos mutantes [nao verificado].

| RED | O que a asserção pega |
|---|---|
| Fetch pendente no encerramento | Retirar o tratamento das rejeições deixa as duas Promises expostas a `--unhandled-rejections=strict`. O teste também exige um JSON completo, `SIGTERM` e a ordem `finally`, `exit`, com dois IDs pendentes. Tirar só a guarda do `catch` contra `encerrando` pode continuar verde, pois o `fim` já foi consumido e `falha()` já limpou o mapa no `exit`. (`L:41–63`, `L:91–96`, `L:163–190`, `C:68–88`, `T:19–43`) | [nao verificado]
| Saída zero antes de `pronto` | Tirar a atribuição de `process.exitCode = 1` quebra a expectativa de retorno 1. O filho controlado sai no `Page.navigate`, antes de emitir as medidas. (`L:60–62`, `L:172–185`, `C:81–86`, `T:45–51`) |
| Outra sessão, outro contexto, outro documento, recarga | Retirar respectivamente o filtro de sessão, a igualdade do contexto, a comparação de URL ou o veto ao `pronto` inicial permite que o quadro com largura **999** vença o quadro de **1366**. A fixture só emite contextos com `isDefault: true`, só pausa Fetch no frame principal e nunca emite `executionContextsCleared` ou `executionContextDestroyed`. Essas guardas, e o documento concorrente com a mesma URL, ficam sem RED dedicado. (`C:25–65`, `C:73–89`, `L:76–109`, `L:120–126`, `T:53–69`) |
| Motivo no JSON, medidas antes do motivo, `pronto` booleano | Os três testes do verificador isolam o motivo errado com a frase esperada no console, as chaves ausentes e `pronto: 1`. Tirar a conferência correspondente faz faltar a exceção esperada ou muda sua mensagem. O caso `drawer-fechado` é exercitado pelo smoke real. (`F:527–547`, `F:637–638`, `F:801–833`) | [nao verificado]
| `gatilho-ausente`, `drawer-fechado`, `excecao-na-medicao` | Tirar a remoção do `summary`, o fechamento forçado ou o `throw` tira a evidência que o respectivo teste exige. Com o mutante, cada controle exige motivo exato e medidas da etapa alcançada, incluindo a largura. (`F:120–130`, `F:252–268`, `F:319–325`, `F:340–362`, `F:516–520`, `F:634–650`, `F:757–765`) | [nao verificado]
| `painel-recortado`, `viewport-do-host`, `drawer-sem-z-index-no-cabecalho`, `painel-sobre-gatilho` | Os quatro controles exigem divergência e a assinatura correspondente. Os mutantes aplicam `clip-path`, pedem 1365, removem o `z-index` inline ou sobrepõem o painel. O efeito geométrico exato de cada mutante no Chromium está [nao verificado]. O comparador permite outras divergências junto da assinatura esperada. (`F:72–82`, `F:220–249`, `F:412–428`, `F:527–547`, `F:598–603`, `F:625–655`) |

### (d) SEM ACHADO de segundo escritor de negócio — mapa de escrita e leitura

No diff, `confere_medidas` é o verificador do ensaio. O anexo de juízes remete a autoridade de domínio ao registro vivo. (`F:527–547`, `F:796–798`, `app/docs/JUIZES.md:7–15`)

| Campo ou variável | Quem escreve → quem lê |
|---|---|
| `executavel`, `caminho`, `largura`, `arquivoRespostas`, `urlRecarga` | Chamadores Python montam o `argv`; `L` extrai e usa para spawn, resolução de página, emulação e recarga. `respostas` vem do JSON preparado pelos chamadores. `origem`, `caminhoPagina`, `urlInicial`, `urlDaRecarga` e `tipos` são calculados no lançador e lidos na navegação, na triagem de bindings ou no Fetch. (`T:19–24`, `F:598–609`, `A:148–163`, `L:10–25`, `L:101–149`, `L:158–172`) |
| Pipe, `id`, `method`, `params`, `sessionId`, `result`, `error.message` | `comando` incrementa `proximoId`, grava `pendentes[id] = {resolve, reject, method, enviadoEm}` e escreve no fd 3. O filho responde no fd 4, explicitamente em `C`. O receptor usa `buffer` para recompor os quadros, localiza e apaga a pendência, resolve `result` ou rejeita `error.message`. `falha` rejeita e limpa as restantes. (`L:25–44`, `L:65–77`, `L:112–117`, `C:19–23`, `C:73–89`) |
| `targetId`, `flatten`, `sessao`, `frameTree.frame.id`, `framePrincipal`, `width`, `height`, `deviceScaleFactor`, `mobile`, `errorText` | `L` envia a criação, `targetId` no attach, `flatten`, os parâmetros da emulação e `url` na navegação. As respostas CDP fornecem `targetId`, `sessionId`, `frameTree` e `errorText`; `C` preenche as três respostas de setup e devolve `{}` na navegação. `mede()` guarda `sessao` e `framePrincipal`; filtros de evento, contexto e Fetch os leem. (`L:76–86`, `L:120–126`, `L:142–174`, `C:8–15`, `C:77–88`) |
| `context.id`, `auxData.isDefault`, `auxData.frameId`, `executionContextId`, `name`, `payload`, `contextoPrincipal`, `urlDocumento`, `naRecarga` | Eventos CDP entregam contexto e binding; `C` os fabrica. `L` atualiza ou limpa o contexto e zera a URL em eventos de ciclo de vida. O script registrado escreve o `location.href` em `smokeDocumento`; as sondas escrevem o JSON em `smokeRegistra`; `leBinding` lê esses campos e calcula `naRecarga`. (`L:76–109`, `L:151–157`, `C:32–65`, `F:42–57`, `F:139–145`, `A:35–47`) |
| Fetch `requestId`, `request.url`, `request.method`, `resourceType`, `frameId`, `recargaSolicitada` | `Fetch.requestPaused` entrega os campos; `C` os escreve nos quadros sintéticos. `responde` lê os campos, calcula `url`, `rota`, `arquivo`, `serveArquivo`, `temResposta`, `tipo` e `conteudo`, e escreve `recargaSolicitada`. `leBinding` e o prazo leem a flag. `responde` envia `errorReason` ou `responseCode`, `responseHeaders[].{name,value}` e `body`; o filho real recebe pelo fd 3 e o controlado deixa esses comandos sem resposta. (`L:91–96`, `L:101–109`, `L:120–139`, `L:158–169`, `C:25–29`, `C:73–86`) |
| `ultima`, `medidas`, `pronto`, `etapa`, `motivo`, `errosConsole`, `inicio` | `F` escreve o estado pela sonda e pelo coletor de console; `A` escreve `pronto`, `etapa` e `inicio`, este vindo de `sessionStorage`; `C` escreve seu veredito sintético. `L` inicializa `ultima`, substitui pela medição aceita e pode acrescentar `motivo` no caminho de falha ou prazo. `leBinding` lê `pronto`, o prazo lê `pronto` e `inicio`, e `falha`/`leBinding` emitem `fim` para `resultado`. O stdout vai aos três leitores Python. (`F:42–57`, `F:139–145`, `F:516–547`, `A:35–47`, `A:73–76`, `A:165–192`, `C:6–16`, `L:28–48`, `L:101–109`, `L:163–185`, `T:27–69`) |
| Medidas do feriado | A sonda escreve `larguraViewport`, `drawerAberto`, `fichaReal`, presença de campo/form/summary, `rotulo`, `gatilhoVisivel` e `fechadoAntes`. Escreve ainda os campos de histórico, cabeçalho, geometria, clique, formulário, foco, rolagem e fechamento. `registra` serializa o objeto inteiro; `esperado` escolhe as chaves de cada cenário; `confere_medidas` lê o subconjunto e, nos RED geométricos, inspeciona também o restante via `repr`. (`F:139–145`, `F:158–249`, `F:252–377`, `F:380–510`, `F:527–547`, `F:694–765`) |
| Medidas da ausência | A sonda escreve `url`, `efeito`, `chips`, `aprovadas`, `chipAtivo`, `vazia`, `painelAberto` e `tipoNoPainel`, além de `inicio.{efeito,tipo,data,hx}`. `L` transporta o objeto e usa `inicio` no prazo. `_salva_pelo_painel` e os dois testes leem os campos. (`A:28–47`, `A:66–89`, `A:165–192`, `L:163–181`) | [nao verificado]
| Diagnóstico e encerramento | `comando` grava `enviadoEm`; `exit` lê `agora`, calcula `idadeMs`, usa `codigo`/`sinal`, grava `erroDeSaida` e pode gravar `process.exitCode`. Os dois ramos de `mede().then` gravam `motivoFim`; `finally` lê e grava `encerrando`; os eventos, `falha` e o `catch` leem a flag. `diagnostico` escreve `evento`, `etapa` e os campos do evento no stderr; `T` lê `finally`, `exit`, `motivo`, `codigo` e `pendentes[].{id,method,idadeMs}`. `F` lê retorno, stdout e as linhas `:ERROR:CONSOLE` do stderr. (`L:37–63`, `L:76–96`, `L:112–116`, `L:177–190`, `T:27–51`, `F:608–614`) |
| Controles dos testes | `T` escreve a variável de ambiente `SMOKE_CDP_CENARIO`; `C` lê em `cenario` e seleciona quadros. `C` grava `bindings`, `scriptDeDocumento` e seu `buffer`, e os lê ao filtrar/emoldurar o lote. Em `F`, os testes passam `mutante`, `local_controle`, `motivo_esperado` e `divergencia_esperada`; `_testa_cenarios` escolhe `esperado`, `mede_ficha` e `respostas_htmx` e escreve o JSON `feriado-smoke`, lido pela sonda. `_mede` devolve `veredito` e `erros`; `confere_medidas` lê e deriva `incompleta`, `observado`, `diagnostico` e `medidas_geometricas`. Os três testes puros constroem seus próprios `medidas` e `erros`. (`T:19–24`, `T:53–69`, `C:6–19`, `C:43–65`, `C:73–88`, `F:136–138`, `F:527–547`, `F:598–614`, `F:616–659`, `F:750–833`) | [nao verificado]

### (e) FILA — tratamento, relógio, fallback, asserções e teto

- **Tratamento de exceção.** A c2 aplica o `catch` a todo Fetch. Durante a execução, a rejeição chama `falha`; no encerramento, a rejeição já registrada pelo `exit` é suprimida e as demais saem como diagnóstico. O `catch` cobre rejeições da Promise. Uma exceção síncrona em `new URL` ou na leitura do arquivo ocorre antes de `responde` devolver a Promise. (`L:51–64`, `L:91–96`, `L:120–139`)
- **Relógio e teto.** Os novos `performance.now()` ficam nas bordas de envio e saída e só alimentam `idadeMs`. Os tetos existentes permanecem em 30 s no lançador e 120 s no smoke real, e o controlado usa os mesmos 10 s observados na c1. (`L:52–58`, `L:112–116`, `L:162–174`, `F:608–610`, `T:19–24`, `falhas.txt:27`)
- **Fallback.** O ramo já existente pode devolver a lista antiga com `pronto` falso quando falta o GET e há `inicio`. O smoke de ausência ainda exige o efeito da lista recarregada e `pronto is True`. O novo texto `recarga não observada` entra no diagnóstico do `finally`; o stdout conserva a medição devolvida. A fixture também responde `{}` aos comandos sem resposta específica, o que limita a verificação dos parâmetros do CDP. (`L:163–189`, `A:165–192`, `C:77–88`)
- **Asserções.** O caminho positivo ganha presença das chaves e tipos de `etapa` e `errosConsole`, além de conservar igualdade, motivo e console limpo. Os RED geométricos passam a exigir motivo e console válidos e a buscar a assinatura no JSON observado. Fica em **FILA** a precisão desses RED, pois o comparador aceita divergências adicionais e busca a assinatura no `repr` do conjunto de medidas. (`F:527–547`, `F:625–655`, `diff.patch`, hunk de substituição de `_confere_medidas`)

## 29/11 18:22 · sessao 2c07e5c138dd · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c2 confere o `sessionId` do alvo criado, o `executionContextId` do frame principal e a URL registrada na criação do documento. No smoke de ausência, o GET continua obrigatório e o `pronto` precisa vir do documento recarregado. O juiz do feriado exige `pronto is True`, confere as medidas da etapa e só então compara o campo `motivo` do JSON. [smoke_feriado_chromium.js:76](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:76) · [smoke_feriado_chromium.js:101](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:101) · [test_smoke_clique_feriado_vira_trabalho.py:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)

### RED → mutante

No modelo V8 com pipes simulados, os quatro quadros indevidos tinham `pronto: true` e largura `999`. A c1 e cada mutante publicaram `999`. A c2 publicou `1366`. No juiz Python isolado, os três testes passaram na c2 e falharam ao usar o juiz e o regex da c1. [Filho controlado:43](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:43) · [Testes CDP:53](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:53) · [Testes do juiz:801](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801) [nao verificado]

| RED | Mutante que o teste derruba | [nao verificado]
|---|---|
| Outra sessão, com o mesmo ID de contexto | Retirar `mensagem.sessionId !== sessao`. [Lançador:76](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:76) |
| Outro contexto, na mesma sessão | Retirar `executionContextId !== contextoPrincipal`. [Lançador:102](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:102) |
| `about:blank` no frame principal | Retirar a guarda da URL do documento e manter a guarda do nome do binding. [Lançador:105](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:105) |
| `pronto` do documento antigo após o GET | Retirar a guarda que exige o documento da recarga para concluir. [Lançador:107](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:107) |
| Frase esperada só no console, nos dois MORDE | Trocar a igualdade de `medidas['motivo']` por regex no diagnóstico inteiro. A rejeição muda de motivo incorreto para erro de console, e o RED exige a primeira. [Teste:807](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:807) | [nao verificado]
| JSON parcial, nos dois MORDE | Remover a verificação das medidas ou antecipar a leitura do motivo. O teste exige `Medição incompleta` inclusive quando o JSON também traz motivo incorreto. [Teste:816](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:816) | [nao verificado]
| `pronto: 1`, nos dois MORDE | Trocar `assertIs(..., True)` por `assertTrue(...)`. [Teste:827](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:827) | [nao verificado]

### Arquivos tocados e fluxo dos dados

- A sonda do feriado chama `smokeRegistra` com as medidas e o `motivo`. O Python captura o stdout, decodifica o JSON e lê `medidas['motivo']` depois das medidas. [test_smoke_clique_feriado_vira_trabalho.py:141](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141) · [Captura:608](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:608) · [Juiz:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)
- O Node instala os bindings, lê os quadros do fd 4 e publica o JSON no stdout. Em falha do instrumento, o próprio Node escreve o `motivo`. [smoke_feriado_chromium.js:65](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:65) · [Bindings:142](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:142) · [Saída:177](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:177)
- O filho controlado escreve os quadros `Runtime.bindingCalled` no fd 4. O teste Python lê rc, JSON e stderr do lançador. [smoke_feriado_chromium_controlado.js:21](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:21) · [test_smoke_feriado_chromium.py:19](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19) [nao verificado]
- A sonda da ausência também chama `smokeRegistra`. Seu teste Python lê o JSON, cobra `motivo` nulo e verifica a URL e as medidas. [test_smoke_clique_ausencia_efeito.py:35](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [Leitura:161](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:161) [nao verificado]

### Roteiro com Node real

Rode o Bash a partir de `app` no container de teste. Se o container não tiver Git ou os objetos da cópia, exporte o blob na cópia com `git show c8fe9d364:app/core/tests/smoke_feriado_chromium.js > pista3-base-c8fe9d364.js` e passe o caminho desse arquivo como primeiro argumento. O roteiro confere o hash do blob e roda o caso Fetch nas três árvores, seguido pelo módulo completo na cura. [Contrato do teste:19](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19)

```bash
set -euo pipefail
export PYTHONDONTWRITEBYTECODE=1
p=core/tests
js=smoke_feriado_chromium.js
cdp=smoke_feriado_chromium_controlado.js
teste=test_smoke_feriado_chromium [nao verificado]
caso=SmokeFeriadoChromiumTest.test_fetch_pendente_no_encerramento_preserva_um_unico_veredito
raiz=$(mktemp -d ./pista3-red.XXXXXXXX)
trap 'rm -rf -- "$raiz"' EXIT

for arvore in base cura mutante; do
  mkdir "$raiz/$arvore"
  cp -p "$p/$cdp" "$p/$teste.py" "$raiz/$arvore/" [nao verificado]
done
if [[ $# -gt 0 ]]; then
  cp "$1" "$raiz/base/$js"
else
  git show "c8fe9d364:app/$p/$js" >"$raiz/base/$js"
fi
cp "$p/$js" "$raiz/cura/$js"
cp "$p/$js" "$raiz/mutante/$js"
python3 - "$raiz/base/$js" "$raiz/mutante/$js" <<'PY'
from hashlib import sha1
from pathlib import Path
import sys

base, mutante = map(Path, sys.argv[1:])
blob = base.read_bytes()
assert sha1(f'blob {len(blob)}\0'.encode() + blob).hexdigest() == '2016d65084114ab9fe44250009ecefdc9bc33c77'
src = mutante.read_text()
antes = 'responde(params, sessao).catch(erro => {'
depois = 'const resposta = responde(params, sessao);\n      if (urlRecarga) resposta.catch(erro => {'
assert src.count(antes) == 1
mutante.write_text(src.replace(antes, depois, 1))
PY

for arvore in base cura mutante; do
  (
    cd "$raiz/$arvore"
    teste_rc=0
    python3 -m unittest "$teste.$caso" || teste_rc=$? [nao verificado]
    node_rc=0
    SMOKE_CDP_CENARIO=normal timeout -k 2s 10s node --unhandled-rejections=strict \
      "$js" "$PWD/$cdp" p.html 1366 /dev/stdin \
      >stdout.json 2>stderr.log <<<'{"/p.html":"<html></html>"}' || node_rc=$?
    printf '%s unittest=%s node=%s\n' "$arvore" "$teste_rc" "$node_rc"
    cat stdout.json
    printf '\n'
    cat stderr.log >&2
    python3 - "$arvore" "$teste_rc" "$node_rc" <<'PY'
import json
import sys
from pathlib import Path
from test_smoke_feriado_chromium import MEDIDAS

esperado = 0 if sys.argv[1] == 'cura' else 1
assert [int(rc) for rc in sys.argv[2:]] == [esperado, esperado]
assert json.loads(Path('stdout.json').read_text()) == MEDIDAS
stderr = Path('stderr.log').read_text()
assert 'CDP controlado recebeu SIGTERM' in stderr
assert ('Error: Chromium encerrou (0)' in stderr) == bool(esperado)
PY
  )
done
(cd "$raiz/cura" && python3 -m unittest "$teste") [nao verificado]
```

| Árvore | Saída esperada com Node real [nao verificado] |
|---|---|
| `c8fe9d364` | `unittest=1 node=1`, JSON único intacto e rejeição solta `Error: Chromium encerrou (0)` no stderr. |
| Cura c2 sobre c1 | `unittest=0 node=0`, mesmo JSON e diagnóstico dos dois Fetch pendentes no stderr. |
| Mutante `.catch()` sob `if (urlRecarga)` | `unittest=1 node=1`, mesmo JSON intacto e a mesma rejeição solta no stderr. |

A sintaxe Python, JS e Bash, a preparação das três árvores e `git diff --check` passaram localmente. O diff acrescenta **0 `except`, 0 `try/catch` e 0 `.catch()` vazio**. Node real, Chromium real, pista e certificação pelo Code e pelo opus seguem [nao verificado]. [Tratamento Fetch:91](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:91) · [RED-CERTO](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/PROMPTS.md:3225)

## 29/11 18:18 · sessao a2c7ba3eb81e · SUITE-POR-IMPACTO · verificador · origem=Code

**c1 BLOQUEIA.** A volta pode omitir um teste afetado e ainda devolver um recorte. O leitor também aceita um mapa com universo incompleto, e a execução dos selos de host pode cair na árvore da porta ou aprovar zero selos. `bin/suite_impacto.py:62–69,176–198` · `bin/suite.sh:339–343` · `bin/regua.sh:7–22`

### (a) BLOQUEIA — falso negativo na volta

| Classe | O que acontece |
|---|---|
| Import dinâmico | Um import alterado no corpo de função pode passar pela comparação AST, que esvazia esses corpos. A captura de leituras descarta frames de `importlib`. Se o arquivo já tiver ligação com algum teste, a ausência de outro não força a inteira nem ganha motivo. `bin/suite_impacto.py:129–135,183–198` · `bin/suite_impacto_contexto.py:29–43` |
| Template, fixture, migration, settings | Vão à `INTEIRA` com classe e caminho quando casam as regras. Template é `templates/` ou `.html`, fixture é `fixtures/` ou prefixo `fixture_`/`_fixture`, migration é o segmento `migrations` e settings casa `settings/`, `settings.py` ou prefixo `settings_`. Caminhos fora dessas convenções seguem o filtro geral. `bin/suite_impacto.py:95–111,163–168,192–198` |
| JS | Sob `static/`, vai à `INTEIRA` com motivo `static`. Fora de `static/`, pode virar recorte com uma ligação ou inteira se faltar toda ligação. Há JS fora de `static/` executado via Node no smoke, e a captura só observa `open` no processo Python instrumentado. A volta chama apenas o modo de selos da régua. O `node_check.sh` fica no fluxo normal da régua. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:33–34,566–571` · `bin/suite_impacto.py:110–111,192–198` · `bin/suite_impacto_contexto.py:29–34,61–63` · `bin/suite.sh:339–343` · `bin/regua.sh:20–23,155–159` |
| Selo de host que lê por caminho | Um diff em `bin/` força inteira. Se mudar só a entrada lida pelo selo, a proteção vem da execução separada dos `test_*.sh`. Por exemplo, há selo que abre `app/docs/BACKLOG.md`, caminho excluído pelo seletor. Sem `bin/tests` na candidata, a volta roda os selos da árvore da porta. Com a pasta vazia, passa com zero selos. `bin/suite_impacto.py:98–99,163–168` · `bin/tests/test_hook_estado_e_a_coluna.sh:23–31,79–83` · `bin/suite.sh:339–343` · `bin/regua.sh:7–22` |

Conferi em memória com `reconciliador.py`: retirei só a ligação de `ponto.tests.test_furo_parcial_sem_cobranca`, mantendo as outras duas. O seletor omitiu o módulo e devolveu recorte tanto com ele declarado no universo quanto sem ele. O selo da c1 exige as três ligações na fixture que ele próprio monta. A ligação no mapa real e os cinco REDs e o GREEN de negócio seguem [nao verificado]. `app/chamados/reconciliador.py:883` · `bin/suite_impacto.py:176–198` · `bin/tests/test_suite_impacto.py:52–75` · `bin/suite_impacto_replay.py:12–21,50–72`

### (b) SEM ACHADO — pouso canônico e certificação [nao verificado]

O `--motivo "pouso <OBRA>"` sem recorte continua na VM, pela trava, com as LABELS da régua. O certificador continua exigindo camadas, SHA, recibo do mesmo job/SHA, `rc=0`, `oom=0`, cada LABEL exatamente uma vez no `AMBIENTE argv` e `Ran = Found − podados`. `bin/suite.sh:528–533,585–595` · `bin/pista_certifica.sh:41–92`

Um recorte pode ter recibo verde e `rc 0`. O recibo normal da rota confere o job e o veredito, enquanto o certificador confere também o argv real. Passar `--motivo "pouso …"` numa volta que decidiu recorte manda esse recorte à VM. Se o seletor devolver `INTEIRA`, a porta limpa `ONLY` e usa as LABELS completas, sob a guarda de motivo. A execução e a certificação reais na pista seguem [nao verificado]. `app/core/tests/test_ambiente_do_run.py:30–40,50–56` · `bin/suite.sh:213–221,311–319,480–532,594–595` · `bin/pista_certifica.sh:67–92`

### (c) BLOQUEIA — origem e universo do mapa

- Há um publicador canônico no diff, com troca atômica via `os.replace`. Ele recebe o destino e confia no `HASNER_SHA` fornecido pelo lançador após validar seu formato. Não vincula o SHA ao conteúdo do `cwd` nem arbitra duas publicações concorrentes para o mesmo destino. A trava e a chamada real pela noturna da pista3 seguem [nao verificado]. `bin/suite_impacto_mapa.py:2–5,23–31,85–109`
- O leitor valida digest, formato, igualdade das LABELS, idade entre zero e 24 horas e SHA ancestral do `HEAD`. Para o universo, usa os módulos declarados no próprio TSV que ainda existem e acrescenta os encontrados pelo diff e pelos selos. Assim, um mapa com digest correto, SHA ancestral e universo incompleto passa. A seleção também ocorre antes dos selos e da foto ou medição usada para executar. Se a candidata mudar nesse intervalo, a porta pode rodar a árvore nova com a seleção anterior. `bin/suite_impacto.py:40–92,144–176,200–216` · `bin/suite.sh:208–209,339–343,385–394,443–470,585–595`
- Pelo produtor, retorno não zero, `FAILED`, `Ran` diferente da descoberta pós-quarentena ou módulo descoberto sem contexto impedem publicação. `OK (skipped=…)` pode passar se as outras condições fecharem. Uma tentativa recusada preserva o mapa anterior, e o leitor não tem veredito, job ou recibo no formato para distinguir a origem de outro TSV válido. `bin/suite_impacto_runner.py:8–13` · `bin/suite_impacto_mapa.py:49–72,85–95` · `bin/suite_impacto.py:18–37` · `bin/tests/test_suite_impacto.py:175–189`

### (d) FILA — semântica preservada, falta prova da rota nova

A trava da VM, o `75` de fila, o `--only` por labels e a lista fechada depois de `--` mantêm a semântica. Na régua, `--only` continua sem carimbo. Na porta, inteira sem motivo válido sai `2`. `--so-decidir` sai `0` antes da guarda e serve de diagnóstico. O wrapper da volta continua convertendo `2` da suite em `1` e preservando `75` quando ruff e disjuntor passam. `bin/trava_teste.sh:35–42` · `bin/regua.sh:63–68,175–191` · `bin/suite.sh:225–255,279–319,585–595` · `bin/volta_intermediaria.sh:35–48` · `bin/tests/test_volta_intermediaria_rc.sh:19–28`

- `test_suite_sh.sh` passou nas checagens estáticas do comando da seção 3 e da porta. Os mutantes com temporários ficaram [nao verificado] nesta revisão. `CLAUDE.md:95–96` · `bin/tests/test_suite_sh.sh:22–89,92–139`
- `test_suite_motivo.sh` usa helper, régua e trava dublês. Confere recusa, argv e `75`. A régua dublê é só uma atribuição de `LABELS`, então retorna sucesso sem exercitar os selos. O verde completo ficou [nao verificado]. O selo novo prova recusa sem motivo e os dois motivos em `--seco`. O selo de rota existente prova a volta com recorte. Falta a prova da promoção real para pista3 com `pre-opus` e VM com `pouso`. `bin/tests/test_suite_motivo.sh:23–46,89–113` · `bin/tests/test_suite_impacto.py:130–151` · `bin/tests/test_suite_rota_pista.sh:215–226`
- `test_labels_fonte_unica.sh` passou na cópia. Ele verifica cobertura de apps e duplicação literal, e emitiu aviso de hook ausente. O hook instalado na casa segue [nao verificado]. `bin/tests/test_labels_fonte_unica.sh:20–46,66–100`

### (e) BLOQUEIA — fallback dos selos e tempo total

**Zero `except` novos** nos arquivos novos e **zero líquidos** nos tocados. O único `except` do diff foi movido para `arvore_ast` com os mesmos três tipos. No caminho novo, falha de parse da fonte força inteira. `bin/vizinhos_da_volta.py:68–79,100–103` · `bin/suite_impacto.py:183–191` · `bin/suite_impacto_contexto.py:45–51`

Há teto de 30 s por Git do seletor, 10 s por `cat`, 7.200 s para o subprocesso da noturna e 300 s por selo, com as tolerâncias de término onde configuradas. Falta teto global para decisão e bateria. A espera e a coleta remotas já usam keepalive e até três tentativas, sem prazo total de parede. O fallback bloqueante pela LEI-AKITA 1 é aceitar os selos da árvore da porta quando falta a pasta na candidata, ou aceitar zero selos quando ela vem vazia. A conversão de mapa imprestável em inteira é explícita e exige o motivo vigente para executar. `CLAUDE.md:17–19` · `bin/suite_impacto.py:72–74,144–157,178–208` · `bin/suite_impacto_mapa.py:49–52` · `bin/regua.sh:7–22` · `bin/suite.sh:311–319,339–343,484–509`

### (f) FILA — escritores e leitores

| Artefato | Quem escreve e quem lê |
|---|---|
| `mapa.tsv` | `suite_impacto_mapa.py` serializa, valida e publica. `suite.sh` resolve o caminho, `vizinhos_da_volta.py` encaminha e `suite_impacto.py` lê e decide. O produtor também lê os bytes em memória para validar antes da publicação. `bin/suite_impacto_mapa.py:85–95` · `bin/suite.sh:205–209` · `bin/vizinhos_da_volta.py:100–103` · `bin/suite_impacto.py:144–168` |
| `.porque` | `volta_intermediaria.sh` escolhe `$OUT.porque`. O seletor emite os motivos em stderr e `suite.sh` redireciona, relê e pode acrescentar `INTEIRA`. A volta lê com `awk` para contar labels. Se a porta recusar antes do redirecionamento, por exemplo com `--motivo ''`, o contador pode ler o `.porque` de uma volta anterior com o mesmo `OUT`. `bin/volta_intermediaria.sh:13–19,35–42` · `bin/suite.sh:169–182,205–212,298–301` · `bin/suite_impacto.py:138–141,211–216` |
| LABELS | A declaração está em `regua.sh`. Leitores do fluxo são `suite.sh`, o produtor noturno e `pista_certifica.sh`. O seletor compara a lista recebida com o conjunto no TSV. Também leem a régua o pre-push e o selo de fonte única. `bin/regua.sh:40,178` · `bin/suite.sh:198–209` · `bin/suite_impacto_mapa.py:23–29` · `bin/suite_impacto.py:148–150` · `bin/pista_certifica.sh:67–87` · `bin/pre-push.sh:184–185` · `bin/tests/test_labels_fonte_unica.sh:20` |

### (g) SEM ACHADO no diff anexo — JUIZ-FECHADA

Apliquei a regra do juiz aos 11 caminhos do **diff.patch** e ao texto dos dois selos novos. Nenhum dos 12 arquivos fechados aparece entre os caminhos e nenhum dos dois selos nomeia um deles. O `r.md` cita `bin/pre-push.sh` em **outro intervalo**, `2d91d5905..7cd053ac`. Esse intervalo e o hash da cópia ficaram [nao verificado]. Se esse `pre-push.sh` integrar o diff de pouso, entra na lista fechada. `bin/codex_pergunta.sh:276–285,330–340` · `bin/tests/test_suite_impacto.py:1–193` · `bin/tests/test_suite_impacto.sh:1–4` · `CLAUDE.md:389–393`

## 29/11 18:16 · sessao c7d94c823bb5 · RAZAO-DA-SOBRA · construtor · origem=Code

**RAZAO-DA-SOBRA c11 entregue na cópia sobre `14eefdd9764d8a9c15e2f18fb8a04e6b96dbac39`.** Tela e PDF usam as ocorrências da mesma linha do espelho. Com ata, a razão vem da foto. Sem ata, a grade fornece a ocorrência visual e ambos exibem **Desconhecida**. O PDF consulta a grade viva apenas no ramo de créditos do Art. 62. `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:210` · `app/relatorios/pdf_espelho.py:536` · `app/relatorios/pdf_espelho.py:543` · `app/relatorios/pdf_espelho.py:556`

### RED → mutante

| Bloqueio | RED na c10 | Mutante ensaiado em memória |
|---|---|---|
| **(a) Fonte da razão** | Sem ata, o PDF trouxe `BATIDA_REPETIDA` e a tela trouxe `[]`. Na cura, ambos recebem `DESCONHECIDA`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108` | Restaurar a escolha paralela da c10 só no PDF recoloca `BATIDA_REPETIDA` no PDF. Remover a abstenção na projeção da grade recoloca a razão viva nos dois. O RED falhou nos dois ensaios. `app/relatorios/pdf_espelho.py:556` · `app/escala/services/leitor_celula.py:210` |
| **(f) Ata mista** | A c10 marcou só o PK 31 às 21:15. A cura também marca a sobra legada quando há uma única candidata, às 21:16 ou no mesmo minuto depois de reservar o PK. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:116` | Retornar só as ocorrências identificadas sempre que houver algum PK descarta a sobra legada e derruba os dois subcasos. `app/escala/services/leitor_celula.py:221` |
| **(f) CxR sem medida** | `None` saiu como `PERIODO_ADICIONAL` na fonte e na leitura da foto. Agora sai `DESCONHECIDA`. Os casos medidos `False` e `True` conservam seus respectivos códigos. A compatibilidade da foto antiga ocorre em memória. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:127` | Restaurar a decisão booleana na fonte ou retirar a correção da foto antiga derruba a asserção correspondente. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` |
| **(e) Selo do coletor** | Com uma sobra legada e duas candidatas no minuto, a c10 marcou `[31, 32]` e zerou os abertos. Na cura, a sobra aparece como **batida não identificada**, com as duas candidatas preservadas. Com PK lavrado, a cura marca só `[31]` e conserva um aberto. Esse último caso com ata já tinha a contagem correta na c10. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163` · `app/relatorios/pdf_espelho.py:860` | Manter a chamada à porta e trocar a seleção por PK por `HH:MM → DESCONHECIDA` passa na catraca AST. No caso com PK, o mutante entrega `marcadas=[31, 32]`, `turnos_abertos=0`, `entradas_turno_aberto=set()` e `datas_turno_aberto=[]`. O selo comportamental falha. `app/ponto/tests/test_razao_sobra_porta_pdf.py:182` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:173` · `app/relatorios/pdf_espelho.py:556` |

Resultado local sem banco: **4 REDs na c10, 7 falhas de asserção e 0 erros. Na cura, 10 testes passaram**, incluindo os seis selos anteriores. Os seis mutantes acima falharam por asserção. A certificação do rito e da suíte fica com o Code e o opus verificador. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:175`

### Quem escreve e quem lê

| Campo | Escrita e leitura |
|---|---|
| `ata.orfas`, `ata.n_orfas`, `ata.razoes_orfas` | `ata_do_dia` monta a foto. `lavrar_veredito` atribui e `carimbar` persiste. `sobras_da_ata` projeta **uma ocorrência por sobra** e conserva a multiplicidade legada. A grade da célula, o espelho, o supra, o cartão da célula e o placar leem essa porta. `app/ponto/services/cartorio.py:769` · `app/ponto/services/cartorio.py:798` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/escala/services/leitor_celula.py:186` · `app/escala/services/leitor_celula.py:470` · `app/ponto/services/espelho.py:715` · `app/ponto/supra_juiz.py:536` · `app/relatorios/cartao_pela_celula.py:294` · `app/ponto/services/cartorio.py:810` |
| `batida_id`, `instante`, `data`, `tipo`, `hora`, `razao`, `escala_nao_descreve` | `razao_da_sobra` produz os campos e a grade publica a lista. A porta de leitura usa PK para identidade, hora para a ocorrência legada e `escala_nao_descreve` para corrigir a leitura da foto antiga. `hora_da_sobra` usa `instante` como reserva de apresentação. O placar lê também PK e instante. `data` e `tipo` da ocorrência são transportados pela projeção. Leitura direta desses dois campos pelos consumidores alterados **[nao verificado]**. `app/escala/orfa_classe.py:129` · `app/escala/utils.py:1036` · `app/escala/services/leitor_celula.py:180` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:216` · `app/ponto/services/cartorio.py:811` |
| `orfas_grade`, `sobras_sem_batida`, `Batida.orfa`, `Batida.razao_orfa` | `montar_dias` publica `orfas_grade`. A tela e o coletor PDF leem a lista. A porta de projeção cruza as ocorrências com o PK das batidas exibidas e só recorre ao minuto para uma ocorrência legada com uma candidata restante. O coletor preenche em memória os campos de renderização e usa os instantes das sobras vinculadas na contagem de abertos. Tela, PDF e supra usam o mesmo vocabulário da razão. `app/ponto/services/espelho.py:871` · `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:854` · `app/core/templatetags/hasner_filters.py:22` · `app/ponto/supra_juiz.py:539` · `app/escala/orfa_classe.py:68` |
| Folha, TXT e chamados | `grade_do_fechamento` e a declaração de chamados leem `grade_da_celula`. A causa de folha lê a presença de `orfas`; a retenção consulta a célula. As rubricas do TXT e os totais do cartão vêm dos eventos do fechamento. `ExportacaoDominio.registrar` grava o conteúdo do TXT. `app/folha/export.py:329` · `app/chamados/services/declaracao_texto.py:104` · `app/folha/causas.py:43` · `app/folha/export.py:1438` · `app/folha/export.py:836` · `app/relatorios/cartao_pela_celula.py:92` · `app/folha/models.py:174` |

### Arquivos tocados

`app/core/templatetags/hasner_filters.py:22`, `app/escala/orfa_classe.py:68`, `app/escala/services/leitor_celula.py:186`, `app/ponto/services/espelho.py:502`, `app/ponto/supra_juiz.py:535`, `app/relatorios/pdf_espelho.py:556` e `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:1`. Os sete arquivos compilaram em memória. O diff tem **0 `except` adicionados e 0 removidos**. A compatibilidade da foto antiga é de leitura e o teste confere que a ata fica intacta. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:156`

### Fila e pista

- **FILA (a)** — guarda de versão no ramo `nunca_bateu`. Uma sobra apurável chegando por esse ramo **[nao verificado]**. `app/ponto/services/cartorio.py:1276` · `app/ponto/services/cartorio.py:1330`
- **FILA (d)** — cálculo em leitura e caminhos de relavra da 09, inclusive `forcar` e `precedencia`. Impacto no PDF da 09, hashes e equivalência em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1501` · `app/ponto/services/cartorio.py:2181` · `app/ponto/portas/celula.py:1242`
- **FILA (e)** — relógio ambiente no `folha_manda` chamado pelo espelho e no cartório unitário. `app/ponto/services/espelho.py:1337` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`
- **FILA (f)** — diferença de insumo na parcial noturna entre deslocamento desde a meia-noite da linha e `HH:MM`. Ocorrência em produção **[nao verificado]**. `app/escala/orfa_classe.py:77` · `app/escala/utils.py:1336`
- **Pista, [nao verificado]** — fonte com ORM, lavra e col306, leitores com PDF real e equivalência de dinheiro, causa e retenção, espúria no cartão, borda da folha e tetos SQL. `app/escala/tests/test_razao_sobra_fonte.py:86` · `app/ponto/tests/test_razao_sobra_lavra.py:25` · `app/ponto/tests/test_razao_sobra_lavra.py:193` · `app/ponto/tests/test_razao_sobra_leitores.py:134` · `app/ponto/tests/test_razao_sobra_leitores.py:231` · `app/relatorios/tests/test_cartao_marca_espuria.py:70` · `app/folha/tests/test_borda_celula.py:11` · `app/relatorios/tests/test_selo_job_lote_espelho.py:50` · `app/ponto/tests/test_selo_chokepoint_escrita.py:491`

## 29/11 18:16 · sessao 7844bddda63a · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

## (a) SEM ACHADO — delta c12 → c13

A c13 alterou um único arquivo, no helper dos dois RED_4. Acrescentou a pergunta `intervalo_volta` ao caso acusador e duas asserções: o plano de fechamento deve apontar essa pergunta como impedimento, e a pergunta de saída deve continuar com a data de 17/09 e a FK da célula de 01/11. Nenhuma asserção anterior foi suprimida ou teve o esperado trocado. As igualdades de `cods[DIA] == [CSF]` e das fotos do chamado, da pergunta e das decisões mudaram de posição, ficando depois das verificações de `julgada_em` e `impressao`. `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`, `685dad4f7:app/ponto/tests/test_csf_turno_sem_marcos.py:272–313`.

## (b) BLOQUEIA — o fecho ordinário contorna o veto no mesmo ato

O caminho é alcançável pelo código de produção com a regra da obra. A pista da c12 chegou ao contador de proteção `1` com `carimbar.assert_not_called()` satisfeito e depois encontrou `cods[DIA] == []`. A ocorrência em produção, a quantidade de casos e o efeito observado na madrugada seguinte são [nao verificado]. `red4_falha.txt:9–12`, `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:292–294`, `app/config/crons.py:616`, `app/ponto/management/commands/processar_cartorio.py:59–65`.

1. **Primeira passada.** O cartório usa a ata corrente para provar a saída e confirma que a premissa do turno morreu. A guarda encontra a pergunta factual datada de setembro pela FK, F6 relê a data gravada, e K6 reconhece a 09 entregue. O ramo soma `1`, conserva o protesto e deixa `sem_protesto_fim` vazio. O chamado segue fora dos adiados pela lâmpada. `app/ponto/services/cartorio.py:973–990,1525–1530,1554–1583,1640–1644`, `app/chamados/services/fio.py:1470–1480,1513–1523`, `app/chamados/services/vigia_fio.py:849–855`.
2. **Fecho ordinário.** Com `COBRANCA_SEM_FURO` ainda presente, o B5.3b chama `reconciliar`. A guarda da premissa lê a ata em curso e aceita o dia completo. A guarda da pergunta viva pula a pergunta entregue pelo `data_evento` **antes** de chamar C6. Sem outra viva que segure o chamado, `_gravar_estado` repete a mesma leitura, grava `resolvido` e o cartório enfileira a célula em `rejulgar`. Esse fecho ordinário já existia no main. `app/ponto/services/cartorio.py:1684–1697`, `app/chamados/models.py:233–257,379–404,436–440,670–674,691–711,804–805,1345–1367`, `app/chamados/juizes.py:554–567`, `bafb36d5b:app/ponto/services/cartorio.py:1626`.
3. **Segunda passada no mesmo ato.** O despacho usa `forcar=True`, sem passar `compor_csf`, cujo default é `False`. O corpo relê os chamados e o resolvido sai de `vivos`. No caso da pista, o classificador fica sem protesto e escreve `[]` por cima de `[CSF]`. A lavra ordinária deriva `concorde` e persiste `protestos=[]`. A retenção viva `espelho_cobranca_indevida` daquele dia de novembro cai, pois a folha a deriva do veredito e dos protestos gravados. `app/ponto/services/cartorio.py:1087–1091,1200–1201,1396,1474,1557–1585,1972–1999`, `app/ponto/supra_juiz.py:476–484`, `app/escala/models.py:1624,1635–1642`, `app/ponto/portas/celula.py:1127–1135,1231–1238`, `app/folha/export.py:1409–1433`.
4. **Carimbo da pergunta.** No caso da pista, o carimbo de materialização ainda estava ausente no ponto da falha. O S143 síncrono filtra disputas abertas e roda dentro da sua cerca. O fecho pode, separadamente, relavrar a projeção S2 da pergunta. Depois, a ata ou o veredito gravado emite `EventoCelula`. O consumidor por minuto relê E2 para o colaborador inteiro. A célula `concorde` pode admitir a pergunta de setembro no seletor, inclusive sob disputa fechada. Se C6 a der por morta, a pergunta passar pela checagem de tranca e a porta aceitar o carimbo, E2 grava `celula_absolveu`. Nesse caminho o coletor está desligado e a guarda de escrita só age dentro de um ato cercado. O carimbo pode, portanto, cair já no consumo seguinte. Preservação efetiva da pergunta, do TXT e do retrato de setembro nesse caso [nao verificado]. `app/chamados/models.py:308–325,3420–3424,3497–3523,3863–3867`, `app/chamados/signals.py:91–119`, `app/chamados/services/disputa_emissao.py:2005–2018,2044–2048`, `app/ponto/portas/celula.py:977–1002`, `app/config/crons.py:394`, `app/chamados/reconciliador.py:651–653,679–699,747–762,783–794,1513–1515`, `app/chamados/services/fio.py:1544–1551,1635–1642`.

A madrugada seguinte pode pular a célula se a impressão final já estiver em dia. O cron roda sem `--forcar`, e o diff deixou `REGRA_VERSOES` intacta. A perda de `cods` e da retenção do dia, quando o fecho acontece, já se dá na segunda passada do primeiro ato. `app/config/crons.py:616`, `app/ponto/services/cartorio.py:165,1488–1505,1583,1975–1999`, `app/folha/export.py:1409–1433`.

A pergunta de novembro é uma condição acrescentada à fixture. É um motivo que o chamado de turno pode atender, mas sua presença no caso real é [nao verificado]. No teste ela faz o plano devolver `([pergunta_aberta], None)`, impedindo justamente o fecho que fez a c12 falhar. `app/chamados/models.py:393–414,436–448,4174–4186`, `app/ponto/tests/test_csf_turno_sem_marcos.py:272–285`.

## (c) SEM ACHADO nas curas 1, 2 e 5 — universo e data seguiram o desenho da c12

| Cura | Triagem |
|---|---|
| **1 — SEM ACHADO** | O veto impede a composição e a lavra ordinária segue. Saíram `csf_protegidos`, o descarte da ata e o `continue` desse ramo. O avulso volta a aplicar precedência. Isso preserva o raio solicitado e permite o fecho descrito em (b). `718558cc5:app/ponto/services/cartorio.py:1581–1584,2205`, `app/ponto/services/cartorio.py:1572–1583,1972–1999,2198–2200`. |
| **2 — SEM ACHADO** | Usa `veto_de_competencia` sobre os dias de F6, mais a data da célula. `None` veta. Janela e K6 continuam nas autoridades existentes. `app/ponto/services/cartorio.py:1572–1576`, `app/chamados/services/fio.py:1470–1480,1513–1523`, `app/chamados/services/vigia_fio.py:845–855`. |
| **3 — FILA** | O universo literal pedido no laudo c9, `qs_perguntas_absolviveis(c).filter(celula_id=cel.pk)`, saiu na c12. A guarda lê **todas** as perguntas com a FK antes da lavra, inclusive as ainda excluídas pelo veredito acusador. E2 seleciona **depois**, por colaborador. O alcance residual fica na B2b. `5b3f450a0:app/ponto/services/cartorio.py:1570`, `app/ponto/services/cartorio.py:1572`, `app/chamados/reconciliador.py:679–699,747–762`, `app/chamados/services/fio.py:1544–1548`. |
| **4 — SEM ACHADO** | A questão do laudo virou critério executável na c12. `cel.data` entra primeiro em `dias_csf`, e o RED específico cobra o veto pela data da célula. O commit c12 atribui a decisão ao item 5 do aval `LEIS-DO-FIM-DA-TARDE-2911-1630`. O texto literal desse item [nao verificado]. `app/ponto/services/cartorio.py:1573–1576`, `app/ponto/tests/test_adesao_cartorio_memoria.py:232–233,428–447`. |
| **5 — SEM ACHADO** | `Policy Enforcement Point` é o rótulo usado nos commits c10 e c12 e descreve o ramo que aplica o veto existente. O `Single Writer Principle` apontado no laudo está na mensagem histórica da c9. A c13 marca `n/a (instrumento)` para o delta da fixture. `app/docs/GLOSSARIO.md:12,33`, `app/ponto/services/cartorio.py:1572–1580`, `app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`. |

## (d) BLOQUEIA — mutante ORM sem execução e caminho original sem cobertura na c13

Rodei os **14 testes de memória**, todos verdes. Reintroduzi `csf_protegidos` e os pulos da c9 apenas em memória, mantendo o veto da c13. O RED avulso caiu com **1 falha de asserção e 0 erros**, em `julgada_em`, com a mensagem “o veto da composição permite a lavra do fato novo”. O RED_4 ORM parou no import de `django.contrib`. A falha esperada com o mutante é a asserção de `julgada_em`, agora antes de `cods[DIA]`. Verde ORM, primeira falha do mutante ORM e suíte integral da c13 [nao verificado]. `718558cc5:app/ponto/services/cartorio.py:1046,1202,1289,1450,1581–1584,2205`, `app/ponto/tests/test_adesao_cartorio_memoria.py:213–214,426–435`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5,299–305`.

O RED_4 tem condições positivas para o recorte que executa. Exige proteção `1`, nova lavra e IDs novos de outbox, além de verificar que o consumidor chamou E2. A lacuna é o caso com **só** a pergunta entregue. A fixture c13 impede sua segunda passada, e o teste de memória substitui tanto o fecho ordinário quanto E2. A checagem do consumidor confirma entrada em E2, sem conferir `processado_em` nem a retenção após o consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:272–285,299–331`, `app/ponto/tests/test_adesao_cartorio_memoria.py:293–304,376–389`, `app/chamados/reconciliador.py:1547–1556`.

## (e) BLOQUEIA — relógio no novo caminho de prova

- **SEM ACHADO — `except`.** Contei **0** cláusulas `except` adicionadas em c12 → c13 e **0** em main → c13. O `except` da precedência é preexistente. `app/ponto/tests/test_csf_turno_sem_marcos.py:272–307`, `bafb36d5b:app/ponto/services/cartorio.py:2125–2132`, `app/ponto/services/cartorio.py:2198–2205`.
- **BLOQUEIA — relógio.** A chamada nova `pergunta_viva(pergunta)` no candidato CSF omite `hoje` e `agora`, embora o ato já os receba. No degrau temporal, C6 pode cair em `timezone.localdate()` e chamar `classificar_falta` com `agora=None`. A lavra da célula recebe o instante da borda. A relavra S2 do chamado também lê o relógio internamente, em caminho preexistente. `app/ponto/services/cartorio.py:978–989,1044–1057,1975–1998`, `app/chamados/juizes.py:633–646,914–946,1571–1578`, `app/chamados/veredito_lavrado.py:270–275`, `CLAUDE.md:436–442`.
- **SEM ACHADO — segundo juiz ou escritor novo.** A composição chama os juízes de marco, premissa, C6 e K6 e usa o mesmo `classificar_dia` nas duas classificações. As escritas continuam nas portas de estado, da célula e do carimbo. **FILA** para a consulta de adesão em lote já existente, que ainda repete o filtro `retratada_em__isnull=True`. A leitura mexida nesta obra delega a `batidas_apuraveis`. `app/ponto/services/cartorio.py:965–989,1431–1440,1557–1580,1975–1999`, `app/chamados/models.py:670–674,3420–3426`, `app/ponto/services/adesao.py:30–36,48–65`, `app/ponto/turnos.py:2960–2968`.
- **SEM ACHADO — significado novo de campo.** `data_evento` já guarda dia do turno em pergunta factual e dia civil em conversa. F6 respeita `conversa` nas duas leituras. `csf_competencia_protegida` conta vetos na classificação inicial, enquanto `cods[data]` guarda a classificação da última passada. Um contador `1` com `cods[data] == []` é possível no mesmo ato. `app/chamados/juizes.py:339–343`, `app/chamados/services/fio.py:1513–1523`, `app/ponto/services/cartorio.py:1036–1042,1574–1583`.

## (f) SEM ACHADO de escritor novo — mapa de escrita e leitura

| Campo ou valor | Quem escreve → quem lê |
|---|---|
| **Batida** — `pk`, `colaborador_id`, `timestamp`, `tipo`, `retratada_em` | `registrar_batida` insere, `retratar_batida` e `restaurar_batida` mudam a retratação. `batidas_apuraveis` filtra e ordena para adesão e grade. O cartório lê a primeira marca e põe PK, tipo e instante na impressão. `app/ponto/registro_batida.py:170–178,287–318`, `app/ponto/turnos.py:2960–2968`, `app/ponto/services/adesao.py:30–36`, `app/ponto/services/cartorio.py:503–508,1246–1250,1278`. |
| **TurnoMaterializado** — colaborador, dia, entrada, saída | `recompute_turnos` monta e insere. O reconciliador lê turnos com entrada e sem saída e recorta pela data ou pelo `entrada_timestamp` do chamado. `app/ponto/nucleo.py:40–59`, `app/chamados/reconciliador.py:96–115,140–158,287–290`. |
| **Célula** — `pk`, `colaborador_id`, `data`, `trabalha`, `dna`, `escala_geradora_id` | A geração cria a linha, a regeneração e a edição alteram a previsão pela porta. O cartório lê data, DNA e `trabalha` para janela, impressão, classificação e seleção por FK. O carregador de cadastro lê o vínculo do dia. `app/ponto/portas/celula.py:289–310,646–659`, `app/ponto/services/cartorio.py:1016–1022,1213–1219,1434–1448,1561–1574,2162–2174`, `app/escala/alimentacao.py:228`. |
| **Cadastro, cobertura e grade** — `isento_ponto`, `data_demissao`, vínculo, `cob.status`, marcos e batidas do dia | A porta de cadastro recebe os campos do colaborador, o Passe Livre grava a isenção, a porta de ausência mantém a cobertura e a grade produz os marcos. O cartório lê esses insumos e entrega a `classificar_dia`. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/views.py:179–182`, `app/ponto/services/ausencia.py:262`, `app/ponto/turnos.py:2575`, `app/escala/utils.py:2138`, `app/ponto/services/cartorio.py:1213–1228,1250–1254,1264–1265,1434–1446,1514–1519`. |
| **Lavra da célula** — `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | `lavrar_veredito`, `carimbar` e `carimbar_precedencia` gravam. O cartório lê carimbo e impressão para decidir o pulo. C6, a premissa e E2 leem ata ou veredito. O leitor de status lê a coluna lavrada e a folha lê veredito e protestos. `app/ponto/portas/celula.py:1061,1127–1138,1226–1253`, `app/ponto/services/cartorio.py:1488–1505`, `app/ponto/status_dia.py:201`, `app/chamados/juizes.py:460–474,1547–1570`, `app/chamados/models.py:1345–1367`, `app/chamados/reconciliador.py:747–762`, `app/folha/export.py:1409–1433`. |
| **Chamado** — `pk`, `colaborador_id`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento` | `abrir` e `criar` nascem pela porta. O emissor fornece `data_turno` e `entrada_timestamp` e espelha os marcos. A rejunção pode ligar a célula. `_gravar_estado` persiste a transição. Cartório, catálogo, juiz do dia, guarda do chamado, S143 e fila leem esses campos. `app/chamados/models.py:899,1120–1165,240–257,304–308`, `app/ponto/management/commands/processar_alertas_avancados.py:121–129`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/rejuncao.py:38`, `app/ponto/services/cartorio.py:132–161,965–985,1474–1479`, `app/chamados/catalogo/modulos.py:219–225`, `app/chamados/models.py:361–387,691–711`, `app/chamados/signals.py:91–117`, `app/chamados/services/painel.py:158`. |
| **Pergunta e disputa** — `pk`, `disputa_id`, `chamado_destino_id`, `celula_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`, `fechada_em` | `_nascer` insere a pergunta, `gravar_dia_do_fato` atribui a data, `reapontar_resolvedora` pode mudar o destino e `rechavear_data_evento` pode mudar a FK. `DisputaSupervisao.fechar` grava o fecho. O candidato lê a âncora, a FK, o motivo e `conversa`. A guarda local lê a data pela âncora, F6 lê pela FK e PK, e S143 lê o fecho da disputa. `app/chamados/models.py:3318–3328,2191–2193,349–387`, `app/chamados/services/fio.py:950–974,1194–1203,1513–1523`, `app/ponto/services/cartorio.py:982–989,1572–1574`, `app/chamados/services/disputa_emissao.py:2044–2048`. |
| **Resposta, validação, carimbo e projeção S2** | A resposta entra pela porta de emissão de disputa, a validação pela porta de validação e o carimbo por `PerguntaDisputa.carimbar`, que atribui `materializada_em`, `materializada_por_id` e `via_resolucao`. `DecisaoPergunta.registrar` persiste a projeção e os atos aplicáveis. S2 grava `veredito_lavrado`, `julgado_em` e `janela_expira_em`. C6 lê a decisão composta, E2 filtra carimbo e validação, e a tarefa do dia lê a lavra S2 vigente. `app/chamados/services/disputa_emissao.py:1532–1533,1762–1768`, `app/chamados/services/validacao.py:164–179`, `app/chamados/models.py:3420–3424,3487–3493,3511–3523`, `app/chamados/veredito_lavrado.py:254–275`, `app/chamados/juizes.py:1502–1524`, `app/chamados/reconciliador.py:747–762`, `app/chamados/services/tarefa_do_dia.py:441–444`. |
| **Competência, TXT e retrato** — empresa, corte, mês, ano, vigência, `invalidada_em`, conteúdo, hash, linhas e `lavrado_em` | O cadastro grava o corte e `janela_atual` o lê. `ExportacaoDominio.registrar` e `invalidar` gravam o TXT e sua invalidação, K6 lê a vigência. `lavrar_retrato_folha` grava as linhas e o instante, `linhas_do_retrato` lê a foto. O RED compara as fotos da 09. `app/colaboradores/views.py:547–563`, `app/ponto/janelas.py:42–63`, `app/folha/models.py:158–162,174–187`, `app/folha/export.py:685–699`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/retrato_folha.py:134–146`, `app/ponto/tests/test_csf_turno_sem_marcos.py:326–331`. |
| **Trava, anotação, filas e contadores** | `trava_na_ordem` registra o colaborador e `julgar_celula` consulta o registro para produzir `_tem_chamado_vivo_de_batida`, lido por `julgar_colab`. O corpo produz `dias_csf`, `cods`, `rejulgar`, `_adiados_pela_lampada` e os contadores. O veto lê os dias, a janela preenche o memo, o orquestrador drena as filas, a fábrica lê as datas julgadas e o comando imprime os contadores. `app/chamados/models.py:2972`, `app/chamados/services/trava_do_colaborador.py:39–46,58–68`, `app/ponto/services/cartorio.py:1016–1022,1061–1117,1442,1574–1583,1640–1644,1692–1697,1997–1999,2162–2168`, `app/chamados/services/vigia_fio.py:849–855`, `app/ponto/management/commands/processar_cartorio.py:66–72`. |
| **Outbox, trilha e retenção** | A porta da célula emite `EventoCelula` com FK, colaborador e data. O consumidor lê pendentes, grava `processado_em` ou `tentativas` e `erro`, e devolve `eventos` e `falhas`. A transição e a lavra registram a trilha que o RED lê. A folha deriva a retenção da célula e `o_que_segura` publica o motivo para o dia. `app/ponto/portas/celula.py:981–1002,1136–1141`, `app/chamados/models.py:304–308,416–427`, `app/chamados/reconciliador.py:1389–1392,1493–1499,1547–1558`, `app/folha/export.py:1395–1433`, `app/folha/fora_da_folha.py:298–319`, `app/ponto/tests/test_csf_turno_sem_marcos.py:115–118,315–324`. |

## 29/11 18:16 · sessao 5110e3cd367c · FERIADO-L097-MOTOR · construtor · origem=Code

**C16.** O único arquivo tocado foi `test_feriado_um_juiz_porta.py`, com **0 `except` novos**. O caso `DiaPago` exige `RuntimeError` por fora e confere em `exception.__cause__` o tipo `RuntimeError` e a mensagem exata `falha de lavra`. O caso do retrato continua conferindo a exceção direta. As asserções de vigência, pagamento zero, carimbos, retrato e nova tentativa foram preservadas. [Teste C6](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:938) [nao verificado]

**Origem e leitores da exceção.** `recalcular_fechamento_mes` guarda a falha de `DiaPago`, relança e a encadeia com `raise RuntimeError(...) from _e_colab`. O `git blame` da `main` local atribui o embrulho a `8639de6ca7`, ancestral da `main` e da c15. A obra passou a usar esse contrato de `propagar_falha=True` no recálculo síncrono da revogação. O C6 lê a causa, e o teste da revisão de batida já confere a mensagem externa e a causa. [Captura](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1338) · [Embrulho](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1399) · [Chamada síncrona](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/fechamento.py:1954) · [Teste da revisão](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz.py:215)

**Escritor e leitores da revogação.** `_marcar_revogada` grava o carimbo, o motivo e os minutos dentro do `atomic` da porta. `vigentes()` lê o carimbo. A porta consulta esse filtro antes de repetir o ato, e o motor, o retrato e a Gestão leem as decisões vigentes. O lote lê o retorno `['revogada']`. [Escrita](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:420) · [Atomic](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:439) · [Vigência](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/models.py:1282) · [Nova tentativa](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:501) · [Motor](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1577) · [Retrato](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/he_pendente_lavrado.py:295) · [Gestão](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/gestao_he.py:92) · [Lote](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/he_pendente_lavrado.py:193)

**RED → mutante.** Em memória, com persistência e transações simuladas, a c15 reproduziu a falha de mensagem do anexo e os dois C6 passaram na c16. O mutante encerra o `atomic` logo após `_marcar_revogada` e roda o mesmo recálculo síncrono em seguida. A exceção ainda chega ao teste, mas a marca fica gravada. Os dois C6 falharam em `vigentes.exists()` com `a falha na lavra deixou a revogação gravada`. [Ponto do mutante](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:520) · [Asserção que derruba o mutante](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:966) [nao verificado]

**[nao verificado]** C6 integrado no PostgreSQL, recorte `ponto folha` da c16 e incidência em produção. A certificação fica com o Code e o opus verificador.

## 29/11 18:12 · sessao a3d32994dc1c · SUITE-POR-IMPACTO · construtor · origem=Code

**SUITE-POR-IMPACTO c1.** A parte aberta está na cópia sobre `c8fe9d3646fe616989a08d9ebca8d37a38ea7b6e`, confirmado por `git rev-parse HEAD`. O selo local passou em **7 testes**, e **12 mutantes** falharam por asserção. O mapa real da pista3 e o PRONTO‑5(a) de negócio seguem **[nao verificado]**. `bin/tests/test_suite_impacto.py:70` · `app/docs/BACKLOG.md:1176`

### Entrega

- **Escreve o mapa:** `suite_impacto_mapa.py` é a entrada para a noturna da pista3. Recebe o `HASNER_SHA` do lançador, mede cobertura por módulo nos workers, confere a descoberta contra o veredito e publica atomicamente o TSV com SHA, instante, duração e universo. `bin/suite_impacto_mapa.py:39` · `bin/suite_impacto_mapa.py:57` · `bin/suite_impacto_mapa.py:93` · `bin/suite_impacto_contexto.py:61` · `bin/suite_impacto_runner.py:9`
- **Lê o mapa:** `suite.sh --volta` lê `logs/suite_impacto/mapa.tsv`, com caminho configurável por `SUITE_IMPACTO_MAPA`. O seletor compara a SHA do mapa com a árvore candidata, inclui testes novos ou alterados e justifica cada label. A régua fornece as labels e os selos de host. A volta registra os motivos em `.porque`. `bin/suite.sh:198` · `bin/suite.sh:208` · `bin/vizinhos_da_volta.py:99` · `bin/suite_impacto.py:77` · `bin/suite_impacto.py:176` · `bin/regua.sh:7` · `bin/regua.sh:40` · `bin/volta_intermediaria.sh:35`
- **Inteira:** mapa ausente, inválido, vencido, SHA incomparável e classes previstas devolvem `INTEIRA` com o motivo. Na porta real, `--so-decidir` devolveu `rc 0` e a tentativa sem motivo foi recusada com `rc 2`. A guarda aceita `pre-opus <OBRA>` ou `pouso <OBRA>`, com conferência de árvore e rota pela porta vigente. A classificação também força inteira quando muda a estrutura Python ou falta ligação para um arquivo tocado. `bin/suite_impacto.py:95` · `bin/suite_impacto.py:144` · `bin/suite_impacto.py:189` · `bin/suite.sh:142` · `bin/suite.sh:300` · `bin/suite.sh:528`

A conferência do diff encontrou **11 arquivos em `bin/` comum e zero `except` novos**. Entre `2d91d5905` e `7cd053ac`, `git diff --stat` mostrou 11 caminhos em `bin/`, com 4 inserções e 240 remoções. A lista foi `gerar_estado.py`, `pista_estado.py`, `pre-push.sh`, `regua.sh`, `suite.sh`, `trava_teste.sh` e, em `tests/`, `test_medida_suites_por_pouso.sh`, `test_porta_le_env_da_casa.sh`, `test_selo_espera_processo_morde.sh`, `test_suite_sh.sh` e `test_trava_teste.sh`. `app/docs/RELATO.md:5943` · `bin/codex_pergunta.sh:280`

### RED e GREEN locais

| Prova | Mutante que falhou por asserção |
|---|---|
| Três módulos do dossiê e contrato AST | Removi a ligação de `app/chamados/reconciliador.py` com `ponto.tests.test_furo_parcial_sem_cobranca`. O selo acusou essa label. Em outra cópia, suprimi a inclusão do contrato AST e o selo acusou a label estrutural. `bin/tests/test_suite_impacto.py:70` |
| Teste novo com função de produção alterada | Removi a entrada do teste novo pelo diff e, separadamente, a inclusão de arquivos locais não rastreados. `bin/tests/test_suite_impacto.py:79` · `bin/tests/test_suite_impacto.py:115` |
| Fall­backs | Suprimi separadamente a idade, a verificação de integridade, a regra para mapa ausente, a regra para SHA incomparável e a classificação dos caminhos. O selo exigiu o motivo de cada fallback. `bin/tests/test_suite_impacto.py:87` · `bin/tests/test_suite_impacto.py:97` |
| Guarda e publicação | Removi a guarda de motivo, a exigência de contexto de todos os módulos e a exigência de veredito verde, em três mutantes separados. `bin/tests/test_suite_impacto.py:130` · `bin/tests/test_suite_impacto.py:153` |

Na fixture, a seleção levou **4 de 5 módulos (80%)** e **5 de 6 (83,33%)** com o teste novo. Os selos `test_suite_sh.sh`, `test_labels_fonte_unica.sh`, `test_grep_q_sem_sigpipe.sh`, `test_fonte_unica_antes_do_uso.sh` e o contrato host `test_papel_prazo_nao_deriva.sh` passaram. Os 25 módulos da lista global passaram pela leitura sintática AST. A execução Django desses contratos e a bateria completa de host ficam **[nao verificado]**. `bin/tests/test_suite_impacto.py:70` · `bin/tests/test_suite_sh.sh:94` · `bin/tests/test_labels_fonte_unica.sh:31` · `bin/tests/test_grep_q_sem_sigpipe.sh:30` · `bin/tests/test_fonte_unica_antes_do_uso.sh:58` · `bin/tests/test_papel_prazo_nao_deriva.sh:54` · `bin/selos_globais_da_volta.txt:1`

### PRONTO‑5(a) e passagem ao Code

O replay emite um patch que retira a recusa no c2 e faz a guarda de nascimento devolver `None`. O patch passou em `git apply --check` sobre a base. O conferidor exige, caso a caso, quatro falhas de cobrança sob veto e uma falha de repetição com veto estável. **Os cinco REDs e o GREEN de negócio, a ligação dos três módulos no mapa real, o tempo e a idade reais do mapa e a chamada pela noturna da pista3 estão [nao verificado].** `bin/suite_impacto_replay.py:12` · `bin/suite_impacto_replay.py:26` · `bin/suite_impacto_replay.py:50` · `app/docs/RELATO.md:6917`

Para o selo fechado de rota, o rascunho é acrescentar um dublê que devolva `INTEIRA` e verificar três saídas: sem motivo, `rc 2` antes de SSH ou trava; com `pre-opus`, pista3; com `pouso`, VM. Em caso de corte do Ronald, a operação retorna a `--only` ou à inteira por motivo vigente. A certificação cabe ao Code e ao opus verificador. `bin/tests/test_suite_rota_pista.sh:215` · `bin/suite.sh:311` · `bin/suite.sh:528` · `CLAUDE.md:387`

## 29/11 18:11 · sessao 33badd369d0f · CUSTO-DE-COORDENACAO · verificador · origem=Code

**(a) FILA.** `_ruins(raiz)` cobre `.py`, `.html`, `.js` e `.md` em `app/`. A F4 acrescenta exatamente três dispensas. A base já pulava diretórios ocultos e os de `_FORA`, além de qualquer caminho terminado em `test_contract_vocabulario.py`. Na cópia, ficam fora, por exemplo, o `CLAUDE.md` da raiz, a migração inicial de Pautas e o CSS de produto. O filtro de extensão distingue caixa (`.PY`, `.HTML` e `.MD` ficam fora). `os.walk` não segue links para diretórios por padrão, e `open` segue links para arquivos. A sonda encontrou zero symlinks em `app/`. [test_contract_vocabulario.py:22](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:22) · [test_contract_vocabulario.py:39](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:39) · [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [0001_initial.py:8](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/migrations/0001_initial.py:8) · [hasner-ui.css:1](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/static/css/hasner-ui.css:1)

Continuam dentro `FABRICANTE.md` (registro de corridas), `RELATO-CHAMADO-EM-RAIA.md` (diário da raia) e `HANDOFF_SESSAO.md` (passagem em prosa). A sonda leu os três sem encontrar vocábulo vetado. Escrita automática recorrente de `FABRICANTE.md` **[nao verificado]**. [test_contract_vocabulario.py:45](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:45) · [FABRICANTE.md:1](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/FABRICANTE.md:1) · [RELATO-CHAMADO-EM-RAIA.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-CHAMADO-EM-RAIA.md:3) · [HANDOFF_SESSAO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/HANDOFF_SESSAO.md:3)

**(b) SEM ACHADO.** A dispensa compara o caminho relativo inteiro, com caixa exata. `docs/RELATO.md` escapa. `x/RELATO.md` e `docs/relato.md` entram se a pasta for percorrida e o arquivo for legível. Confirmei os três casos em memória. [test_contract_vocabulario.py:29](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:29) · [test_contract_vocabulario.py:44](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:44)

**(c) BLOQUEIA.** Em memória, m1 morreu na asserção dos diários e m2 morreu nas duas asserções. O bloqueio é o P1 da árvore real: ele compara só os achados com `[]` e passou com zero arquivos na sonda. Os casos sintéticos provam que o detector encontra a palavra nas três extensões, mas não exigem nenhuma leitura em `RAIZ`. Na cópia, a sonda leu **3.713 arquivos** e retornou zero achados. O selo de host tem seu próprio caso de universo vazio, imprime `ZERO DECLARADO` e sai com o código de retorno da checagem de leitura, que pode ser `0`. Execução com `SimpleTestCase` e teste de metadados de `Pauta` **[nao verificado]**. [test_contract_vocabulario.py:61](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:61) · [test_contract_vocabulario.py:73](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:73) · [test_contract_vocabulario.py:87](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:87) · [test_relato_guarda_pedido_de_patch.sh:248](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/tests/test_relato_guarda_pedido_de_patch.sh:248) · [test_relato_guarda_pedido_de_patch.sh:285](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/tests/test_relato_guarda_pedido_de_patch.sh:285)

**(d) BLOQUEIA.** `except` **1 → 1**. O diff mostra o mesmo `except (UnicodeDecodeError, OSError): continue` na base (`test_contract_vocabulario.py:39` antes do patch) e em `_ruins` na c1. A falha silenciosa é herdada. Um `PermissionError` injetado fez a fonte sumir da varredura e `_ruins` devolver `[]`. Erro ao listar diretório também pode passar em silêncio, pois `os.walk` é chamado sem `onerror`. A sonda na cópia não registrou erro de leitura. [test_contract_vocabulario.py:39](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:39) · [test_contract_vocabulario.py:49](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:49) · [test_contract_vocabulario.py:63](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/pautas/tests/test_contract_vocabulario.py:63)

**(e) SEM ACHADO.** A dispensa dos três se sustenta pela função de registro. A autoria é mista no `RELATO`, o arquivo herda o conteúdo pela DIETA e o handoff tem gerador identificado. [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [RELATO-ARQUIVO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-ARQUIVO.md:3) · [handoff_sessao.sh:346](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:346)

| Diário | Quem escreve | Quem lê |
|---|---|---|
| `RELATO.md` | A sessão registra marcos. O vigia grava alarmes, o disjuntor registra recusas pela porta do vigia, `gerar_cortes.py` atualiza a tabela e `deploy_agendado.sh` registra eventos. [CLAUDE.md:516](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:516) · [esteira_vigia.py:911](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/core/esteira_vigia.py:911) · [disjuntor.py:304](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/disjuntor.py:304) · [gerar_cortes.py:136](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/gerar_cortes.py:136) · [deploy_agendado.sh:44](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/deploy_agendado.sh:44) | O gerador do handoff, o Stop e o disjuntor leem para consultar o topo. `rc_sem_colher.py` lê marcas de colheita e `relato.sh` passa o arquivo ao raspador. [handoff_sessao.sh:106](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:106) · [hook_stop_fila1.py:521](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/hook_stop_fila1.py:521) · [disjuntor.py:787](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/disjuntor.py:787) · [rc_sem_colher.py:102](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/rc_sem_colher.py:102) · [relato.sh:130](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/relato.sh:130) |
| `RELATO-ARQUIVO.md` | A sessão move os blocos do `RELATO` com mais de três dias pela DIETA. Escritor automático **[nao verificado]**. [CLAUDE.md:519](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/CLAUDE.md:519) · [RELATO-ARQUIVO.md:3](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/RELATO-ARQUIVO.md:3) | A sessão registra uma consulta em `DOSSIES.md`, e o censo Esmeril registra ocorrências no arquivo. Leitor operacional recorrente **[nao verificado]**. [DOSSIES.md:158](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/app/docs/DOSSIES.md:158) · [esmeril_celula_censo_de_hoje.txt:30](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/esmeril_celula_censo_de_hoje.txt:30) |
| `HANDOFF-SESSAO.md` | `handoff_sessao.sh` gera a saída e grava o arquivo nos dois ramos do limite de linhas. [handoff_sessao.sh:346](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:346) · [handoff_sessao.sh:350](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/handoff_sessao.sh:350) | Os hooks `SessionStart` de `compact` e `clear` leem o conteúdo. O Stop consulta o `mtime`. [settings.json:40](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/.claude/settings.json:40) · [settings.json:53](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/.claude/settings.json:53) · [hook_stop_fila1.py:1133](/home/ronald/codex_ws/1b24a44e15340bde869bc0d5202705cdf429a986/bin/hook_stop_fila1.py:1133) |

## 29/11 18:11 · sessao 8d16342dcb28 · RAMO2-HERANCA-VAO · verificador · origem=Code

**BLOQUEIA o pouso da c6.** O diff do motor cabe no bloco liberado, mas muda a atribuição de jornada com vínculo único. Na virada, o PDF pode receber outra resposta, e os motores Comercial e Turno Partido podem devolver um dia diferente daquele usado no corte da fatia. [app/ponto/motor_calculo_v2.py:2595](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2595) · [app/relatorios/pdf_espelho.py:419](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/relatorios/pdf_espelho.py:419)

**(a) SEM ACHADO — escopo físico do motor.** Conferi os blobs do patch anexo e reconstruí o anterior em memória. As **23 adições e 8 remoções** estão integralmente na preparação e no corpo do laço de herança de `MotorBase.calcular_mes`. As alterações ficam entre as linhas 2562 e 2611 da cópia. Nenhuma linha do motor fora do bloco. [app/ponto/motor_calculo_v2.py:2562](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2562) · [app/ponto/motor_calculo_v2.py:2611](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2611)

**(b) BLOQUEIA — o juízo local muda fora da virada em relação ao main anexo.** Mesmo com `_juizos=None`, `_novo_turno` já pode ser verdadeiro se o juiz local reconhecer os dois pares fechados em dias diferentes. O main anexo herdava incondicionalmente no vão de 0 a 6 h. Reproduzi o caso A em memória, com um único motor e sem mapa de virada. O par de **480 min** passa a entrar no dia 21, na competência 12, onde o trecho antigo o excluía. [app/ponto/motor_calculo_v2.py:2590](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2590) · [app/ponto/tests/test_ramo2_heranca_vao.py:53](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/tests/test_ramo2_heranca_vao.py:53)

- **Vínculo único real ou dia sem entrada no mapa:** `.get(_dia)` devolve `None`. **Fatia única ou janela de um dia:** pode devolver as duas respostas, pois a busca alcança o vínculo vizinho. O selo Espelho prova a diferença de **300 para 0 min** nesse recorte. O GET chega à mesma apuração pela janela visual. O recálculo por evento de um dia aciona a competência inteira do fato. [app/ponto/services/fechamento.py:274](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:274) · `app/ponto/services/fechamento.py:376` · `app/ponto/tests/test_ramo2_heranca_vao.py:212` · `app/ponto/views.py:162` · `app/ponto/services/espelho.py:1273` · `app/ponto/services/fechamento.py:2015`

**(c) BLOQUEIA — há caminhos que divergem na virada.**

- **Escrita e leitura.** Só `apurar_por_fatia` escreve `_turnos_na_virada`, antes de chamar o motor, e o apaga no `finally`. Só `MotorBase.calcular_mes` lê o atributo. GET, PDF e fechamento chegam a ele por `apurar_por_fatia`, com alimentações diferentes. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:402` · `app/ponto/services/fechamento.py:412` · `app/ponto/motor_calculo_v2.py:2570` · `app/ponto/motor_calculo_v2.py:2601` · `app/ponto/services/espelho.py:1204` · `app/relatorios/pdf_espelho.py:419` · `app/ponto/services/fechamento.py:922`
- **PDF do Espelho.** O cálculo de totais carrega células só da janela pedida. Se o vínculo ativo também cobre a véspera, `carregar_dono` aceita esse vínculo por vigência e pula a busca da célula da véspera. O Espelho carrega essa célula e usa a geradora. Reproduzi em memória, com os insumos das duas portas sobre a mesma fatia, **300 min no caminho do PDF e 0 no do Espelho**. As linhas diárias do PDF vêm do Espelho. Em período livre, os totais vêm da apuração própria do PDF. `app/relatorios/pdf_espelho.py:354` · `app/relatorios/pdf_espelho.py:419` · `app/ponto/services/fechamento.py:274` · `app/escala/alimentacao.py:269` · `app/ponto/services/espelho.py:1087` · `app/relatorios/pdf_espelho.py:502` · `app/relatorios/pdf_espelho.py:598` · `app/relatorios/pdf_espelho.py:628`
- **Folha e TXT.** A folha passa o mapa composto ao `DiaPago`. Reproduzi uma cauda de **300 min** admitida pelo corte do dia 20 que Comercial e Turno Partido devolvem no mapa como dia 21, porque ambos consultam novamente o juízo local. A partição de folga trabalhada também pode reatribuir o dia no mapa sob condição de feriado. O TXT novo usa o recálculo mensal em leitura e monta as linhas com os mesmos objetos. A competência guardada usa o mensal gravado, e o PDF do TXT lê a exportação gravada. `app/ponto/motor_calculo_v2.py:2630` · `app/ponto/motor_calculo_v2.py:3146` · `app/ponto/motor_calculo_v2.py:3163` · `app/ponto/motor_calculo_v2.py:3523` · `app/ponto/motor_calculo_v2.py:3704` · `app/ponto/calculador/regras.py:427` · `app/ponto/services/fechamento.py:1380` · `app/ponto/services/dia_pago.py:197` · `app/folha/views.py:215` · `app/folha/views.py:276` · `app/ponto/services/fechamento.py:728` · `app/folha/views.py:845`
- **Cartório e `supra_juiz`.** O cartório recompõe o realizado da ata via `turnos_do_colab` e `realizado_do_dia`, por `data_turno`. O comando `supra_juiz` lê a ata lavrada e classifica esse realizado. O Espelho também recompõe o realizado por esse caminho. A atribuição do realizado pode, portanto, diferir da atribuição do motor. Divergência efetiva de ata ou veredito na frota **[nao verificado]**. `app/ponto/services/cartorio.py:1205` · `app/escala/utils.py:1952` · `app/escala/utils.py:2099` · `app/ponto/turnos.py:707` · `app/ponto/services/cartorio.py:759` · `app/ponto/management/commands/supra_juiz.py:129` · `app/escala/services/leitor_celula.py:423` · `app/ponto/supra_juiz.py:237` · `app/ponto/services/espelho.py:689`

**(d) SEM ACHADO — asserções dos casos pedidos.** Os casos 1–3 fixam pontas, dono e minutos nas duas competências e na janela conjunta. Espelho exige resultado vazio no dia 21. D exige 240 min em cada dia nos vãos de 0 h, 6 h e 6 h + 1 s, com e sem fatia. Em memória, com substitutos de Django e ORM, os **12 testes** do arquivo passaram. Com `_juizos=None`, **1–3 e Espelho falharam por asserção, com zero erros**, e D passou. No C7, a expectativa foi preservada e a fixture passou a declarar previsto zero. C7 passou também sem esse zero na rodada em memória. A cobertura do GET completo e o C7 com ORM real ficam **[nao verificado]**. `app/ponto/tests/test_ramo2_heranca_vao.py:102` · `app/ponto/tests/test_ramo2_heranca_vao.py:134` · `app/ponto/tests/test_ramo2_heranca_vao.py:155` · `app/ponto/tests/test_ramo2_heranca_vao.py:212` · `app/ponto/tests/test_feriado_um_juiz.py:1092`

**(e) BLOQUEIA — dois significados para o dia publicado.** O mesmo `resultado.dia_da_jornada` pode guardar o dia da herança no motor base e o dia do turno local nas subclasses. Há ainda um recorte por **data civil** no resumo do Espelho. Na reprodução, a cauda de 300 min atribuída ao dia 20 pelo motor base foi somada no dia 21 pelo resumo. No diff contei **0 `except` novos** e **2 `finally` novos**, para restaurar as células e limpar o mapa. O motor ficou em **18 → 18** tratadores. **0 leituras novas do relógio corrente e 0 novos juízes de pareamento**. O laço alterado decide a herança sobre respostas dos juízes existentes. `app/ponto/motor_calculo_v2.py:2601` · `app/ponto/motor_calculo_v2.py:2661` · `app/ponto/motor_calculo_v2.py:3163` · `app/ponto/motor_calculo_v2.py:3704` · `app/ponto/services/espelho.py:82` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:410` · `app/ponto/motor_calculo_v2.py:944`

**Provas de pouso pendentes.** O zero fora da virada em pista e sombra, a lista por colaborador nas viradas e o efeito sobre competências exportadas estão **[nao verificado]**. A guarda mostrada na cópia lista 09/2026 e a via de escrita consulta a guarda por competência. `app/ponto/services/fechamento.py:37` · `app/ponto/services/fechamento.py:1034`

## 29/11 18:11 · sessao a7ac7ac10323 · RAMO2-HERANCA-VAO · leitura · origem=Code

A fonte da virada é `escala.alimentacao.vinculo_do_dia`. O dump chama essa função com os vínculos e as células entregues pelo recálculo a `apurar_por_fatia`. Registra a data em que dois dias consecutivos têm vínculos efetivos distintos. A troca em `fim + 1` sai em um campo próprio e conta como **COM virada** na comparação, pois o motor pode atribuir a jornada à véspera, dentro da competência. [app/escala/alimentacao.py:228](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/escala/alimentacao.py:228) · [app/ponto/services/fechamento.py:274](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:274) · [app/ponto/services/fechamento.py:373](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:373) · [app/ponto/services/fechamento.py:922](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:922) · [app/ponto/motor_calculo_v2.py:2601](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/motor_calculo_v2.py:2601)

**Script 1 — dump.** Use `ROT = "antes"` com o main `c8fe9d364` e `ROT = "depois"` com a c6. Cada chamada de `SOMBRA_ARVORE=<árvore>/app bin/sombra.sh --rodar <script.py>` gera os dois meses. O caminho do módulo será `/app/ponto/motor_calculo_v2.py` nos dois contêineres. O comparador confere o MD5 da c6 com o da cópia disponível. O MD5 do main `c8fe9d364` fica **[nao verificado]**. O `echo` final do wrapper pode sair mesmo se o Python falhar. A confirmação do dump são as linhas `DUMP` emitidas pelo próprio script. [bin/sombra.sh:182](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/bin/sombra.sh:182) · [bin/sombra.sh:483](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/bin/sombra.sh:483)

```python
import hashlib
import json
from datetime import timedelta
from decimal import Decimal
from functools import partial
from pathlib import Path
from unittest.mock import patch

from django.db import connection, transaction

from escala.alimentacao import vinculo_do_dia, vinculo_do_dia_carregado
from folha.export import competencia_entregue
from ponto import motor_calculo_v2 as motor
from ponto.models import FechamentoMensal
from ponto.services import fechamento

ROT = "antes"
ANO = 2026
MESES = (11, 12)
EMPRESAS = (2, 3, 4)
UM_DIA = timedelta(days=1)


def fm_hash():
    tabela = connection.ops.quote_name(FechamentoMensal._meta.db_table)
    pk = connection.ops.quote_name(FechamentoMensal._meta.pk.column)
    digest = hashlib.md5()
    total = 0
    with connection.cursor() as cursor:
        cursor.execute(f"SELECT to_jsonb(fm)::text FROM {tabela} AS fm ORDER BY fm.{pk}")
        for (linha,) in cursor:
            digest.update(linha.encode("utf-8") + b"\n")
            total += 1
    return [total, digest.hexdigest()]


def codificar(valor):
    if isinstance(valor, Decimal) and valor.is_finite():
        return {"decimal": str(valor)}
    raise TypeError(f"Valor fora do contrato JSON: {type(valor).__name__}")


def observar(viradas, apurar, colab, ini, fim, batidas, escalas, celulas,
             montar_motor, **kwargs):
    # A alimentação vem do recálculo (ponto/services/fechamento.py:922).
    # O juiz é escala/alimentacao.py:228, chamado em fechamento.py:245 e :276.
    def dono(dia):
        vinculo = vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
        if vinculo is None and dia in (ini - UM_DIA, fim + UM_DIA):
            vinculo = vinculo_do_dia_carregado(colab.pk, dia)
        return vinculo.pk if vinculo is not None else None

    anterior = dono(ini - UM_DIA)
    dias = []
    for deslocamento in range((fim - ini).days + 2):
        dia = ini + deslocamento * UM_DIA
        seguinte = dono(dia)
        if anterior is not None and seguinte is not None and anterior != seguinte:
            dias.append(dia)
        anterior = seguinte

    if colab.pk in viradas:
        raise RuntimeError(f"Apuração repetida para colab={colab.pk}")
    viradas[colab.pk] = {
        "janela": [ini.isoformat(), fim.isoformat()],
        "dias_virada": [dia.isoformat() for dia in dias if dia <= fim],
        "virada_borda_seguinte": dias[-1].isoformat() if dias and dias[-1] > fim else None,
    }
    return apurar(colab, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs)


arquivo = Path(motor.__file__).resolve()
if arquivo != Path("/app/ponto/motor_calculo_v2.py"):
    raise RuntimeError(f"Motor fora de /app: {arquivo}")
motor_md5 = hashlib.md5(arquivo.read_bytes()).hexdigest()

with connection.cursor() as cursor:
    cursor.execute("SELECT current_database()")
    banco = cursor.fetchone()[0]
if banco != "sombra" or connection.schema_name != "juliani":
    raise RuntimeError(f"Banco/schema fora do ensaio: {banco}/{connection.schema_name}")

fm_antes = fm_hash()
por_mes = {}
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    for mes in MESES:
        exportadas = [eid for eid in EMPRESAS if competencia_entregue(eid, mes, ANO)]
        if exportadas:
            raise RuntimeError(f"{mes:02d}/{ANO} exportada nas empresas {exportadas}")

    apurar_real = fechamento.apurar_por_fatia
    for mes in MESES:
        dados = {}
        for eid in EMPRESAS:
            universo = set(fechamento.universo_da_competencia(mes, ANO, eid)
                           .order_by().values_list("pk", flat=True))
            viradas = {}
            with patch.object(fechamento, "apurar_por_fatia",
                              partial(observar, viradas, apurar_real)):
                mensal = fechamento.recalcular_fechamento_mes(
                    mes, ANO, empresa_id=eid, somente_leitura=True, propagar_falha=True,
                )
            if set(mensal) != universo or set(viradas) != universo:
                raise RuntimeError(
                    f"Universo incompleto em {mes:02d}/{ANO}, empresa={eid}: "
                    f"mensal={sorted(universo ^ set(mensal))} "
                    f"apuração={sorted(universo ^ set(viradas))}"
                )
            for cid, campos in mensal.items():
                if str(cid) in dados:
                    raise RuntimeError(f"Colaborador duplicado: {cid}")
                dados[str(cid)] = {"empresa": eid, "campos": campos, **viradas[cid]}
        por_mes[mes] = dados
    transaction.set_rollback(True)

fm_depois = fm_hash()
if fm_antes != fm_depois:
    raise RuntimeError(f"FechamentoMensal divergiu: {fm_antes} / {fm_depois}")

dumps = {}
for mes, dados in por_mes.items():
    dumps[mes] = json.dumps(
        dict(rotulo=ROT, mes=mes, ano=ANO, empresas=EMPRESAS, banco=banco,
             motor_md5=motor_md5, arquivo=str(arquivo), fm_antes=fm_antes,
             fm_depois=fm_depois, colabs=len(dados), dados=dados),
        default=codificar, allow_nan=False, sort_keys=True, ensure_ascii=False,
    )

for mes, conteudo in dumps.items():
    destino = Path(f"/sombra/herancadiff_{ROT}_{mes:02d}.json")
    with destino.open("x", encoding="utf-8") as saida:
        saida.write(conteudo + "\n")
    print(f"DUMP {destino} banco={banco} colabs={len(por_mes[mes])} "
          f"motor_md5={motor_md5} FM antes={fm_antes} depois={fm_depois}")
```

**Script 2 — comparação.** Rode da raiz com `python3 logs/sombra/herancadiff_compara.py antes depois`. A saída é `1` se houver mudança **SEM virada**, divergência de universo ou contexto, FM alterado ou divergente entre as bases, ou falha na conferência dos motores. A regra do zero é a do aval fornecido **[nao verificado]**.

```python
import argparse
import json
from pathlib import Path

ANO = 2026
MESES = (11, 12)
EMPRESAS = [2, 3, 4]
ARQUIVO_MOTOR = "/app/ponto/motor_calculo_v2.py"
MD5_C6 = "bf4b2162956afdf033b76f4ed7654784"


def ler(rotulo, mes):
    caminho = Path("logs/sombra") / f"herancadiff_{rotulo}_{mes:02d}.json"
    with caminho.open(encoding="utf-8") as entrada:
        dump = json.load(entrada)
    if (dump["rotulo"], dump["ano"], dump["mes"], dump["empresas"]) != (
        rotulo, ANO, mes, EMPRESAS,
    ):
        raise ValueError(f"Identificação incorreta: {caminho}")
    if dump["banco"] != "sombra" or dump["arquivo"] != ARQUIVO_MOTOR:
        raise ValueError(f"Banco ou módulo fora da sombra: {caminho}")
    if dump["colabs"] != len(dump["dados"]) or not dump["dados"]:
        raise ValueError(f"Universo vazio ou contagem inválida: {caminho}")
    return dump


def comparar(mes, antes, depois):
    dados_a = antes["dados"]
    dados_d = depois["dados"]
    ids_a, ids_d = dados_a.keys(), dados_d.keys()
    mesmo_universo = ids_a == ids_d
    fm_a = antes["fm_antes"] == antes["fm_depois"]
    fm_d = depois["fm_antes"] == depois["fm_depois"]
    mesmo_fm_base = antes["fm_antes"] == depois["fm_antes"]
    motores_diferem = antes["motor_md5"] != depois["motor_md5"]
    c6_confere = depois["motor_md5"] == MD5_C6

    print(f"\n{mes:02d}/{ANO}")
    print(f"FM intacto ANTES={fm_a} DEPOIS={fm_d} FM-base igual={mesmo_fm_base}")
    print(f"motor_md5 ANTES={antes['motor_md5']} ({antes['arquivo']}) "
          f"DEPOIS={depois['motor_md5']} ({depois['arquivo']}) "
          f"diferem={motores_diferem} c6_confere={c6_confere}")
    print(f"Universo ANTES={len(ids_a)} DEPOIS={len(ids_d)} IDs iguais={mesmo_universo}")
    if not mesmo_universo:
        print(f"IDs só ANTES={sorted(ids_a - ids_d, key=int)} "
              f"só DEPOIS={sorted(ids_d - ids_a, key=int)}")

    grupos = {"SEM virada": [], "COM virada": []}
    metadados = ("empresa", "janela", "dias_virada", "virada_borda_seguinte")
    contexto_divergente = []
    ausente = {"campo_ausente": True}

    for cid in sorted(ids_a & ids_d, key=int):
        a, d = dados_a[cid], dados_d[cid]
        contexto_a = {chave: a[chave] for chave in metadados}
        contexto_d = {chave: d[chave] for chave in metadados}
        if contexto_a != contexto_d:
            contexto_divergente.append(dict(id=int(cid), antes=contexto_a, depois=contexto_d))

        campos_a, campos_d = a["campos"], d["campos"]
        mudancas = []
        for campo in sorted(campos_a.keys() | campos_d.keys()):
            valor_a = campos_a.get(campo, ausente)
            valor_d = campos_d.get(campo, ausente)
            if json.dumps(valor_a, sort_keys=True) != json.dumps(valor_d, sort_keys=True):
                mudancas.append(dict(id=int(cid), campo=campo, antes=valor_a, depois=valor_d))

        if mudancas:
            tem_virada = d["dias_virada"] or d["virada_borda_seguinte"]
            grupo = "COM virada" if tem_virada else "SEM virada"
            grupos[grupo].append(dict(id=int(cid), **contexto_d, mudancas=mudancas))

    for grupo, colaboradores in grupos.items():
        print(f"{grupo}: {len(colaboradores)} colaboradores com mudança")
        for colaborador in colaboradores:
            print(json.dumps(colaborador, ensure_ascii=False, sort_keys=True))
    for divergencia in contexto_divergente:
        print("Contexto de vínculo divergente", json.dumps(divergencia, sort_keys=True))

    return all((fm_a, fm_d, mesmo_fm_base, motores_diferem, c6_confere, mesmo_universo,
                not contexto_divergente, not grupos["SEM virada"]))


parser = argparse.ArgumentParser()
parser.add_argument("antes")
parser.add_argument("depois")
args = parser.parse_args()

resultados = []
motores = set()
for mes in MESES:
    a, d = ler(args.antes, mes), ler(args.depois, mes)
    resultados.append(comparar(mes, a, d))
    motores.add((a["motor_md5"], d["motor_md5"]))
if len(motores) != 1:
    print("Os MD5 de um mesmo lado variam entre competências.")
    resultados.append(False)

raise SystemExit(0 if all(resultados) else 1)
```

**Fora do escopo.** O DIFF cobre o dicionário mensal devolvido pelo serviço nas competências 11 e 12 de 2026, empresas 2, 3 e 4. Ficam fora a competência 10, os GETs do Espelho e do PDF, o TXT exportado e a lavratura de `DiaPago`. A lista de viradas dá o contexto do colaborador. Atribuir cada diferença mensal a um dia específico fica **[nao verificado]**. O dump aborta se o juiz de entrega identificar competência exportada no escopo. `propagar_falha=True` relança falhas do colaborador tratadas pelo laço do serviço. [app/ponto/services/fechamento.py:591](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:591) · [app/ponto/services/fechamento.py:1464](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:1464) · [app/ponto/services/fechamento.py:1952](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/services/fechamento.py:1952) · [app/folha/export.py:661](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/folha/export.py:661) · [app/ponto/urls.py:10](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/ponto/urls.py:10) · [app/relatorios/urls.py:29](/home/ronald/codex_ws/9af8ef8c41496db8b0887c60df56d9a27b4bf142/app/relatorios/urls.py:29)

Execução com Django e banco, DIFF em pista e sombra, zero fora das viradas e lista real por colaborador **[nao verificado]**.

## 29/11 18:10 · sessao fd6d4225b2e1 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

### (a) SEM ACHADO

A c1 cobre todas as promessas dos comandos que hoje passam pelo fd 3. `Target.createTarget`, `Target.attachToTarget`, `Emulation.setDeviceMetricsOverride`, `Runtime.enable`, `Runtime.addBinding`, `Fetch.enable` e `Page.navigate` têm `await`. `Fetch.enable` é condicional, mas o `await` está no próprio ramo que envia o comando. `Fetch.fulfillRequest` e `Fetch.failRequest` passam pelo mesmo `.catch()`, inclusive sem `urlRecarga`. Esse é o único `.catch()` dos comandos CDP. `smoke_feriado_chromium.js:74–111,114–139`

### (b) BLOQUEIA

O `exit(0)` durante o `finally` preserva o JSON que o Node já escreveu. O `exit(0)` antes do `finally` marca rc 1. A guarda usa `encerrando`, que também fica verdadeiro quando a limpeza começa por falha ou prazo. Nesses caminhos, o JSON de falha é o que leva à reprovação pelo juiz Python. `smoke_feriado_chromium.js:35–56,126–156` · `test_smoke_clique_feriado_vira_trabalho.py:574–586`

O lançador aceita `smokeRegistra` pelo nome e por `pronto` truthy, sem conferir sessão, contexto de execução ou documento. Para ausência, `recargaSolicitada` é marcada ao interceptar o pedido do documento, antes da resposta. O juiz de ausência ainda cobra a URL, as medidas e `pronto is True`. No feriado comum, JSON truncado falha no parse e um objeto sem os campos esperados falha na comparação. Um objeto de outro contexto com todos os valores esperados pode passar. `smoke_feriado_chromium.js:59–79,92–111` · `test_smoke_clique_feriado_vira_trabalho.py:579–586` · `test_smoke_clique_ausencia_efeito.py:165–192`

**Os dois MORDE podem dar verde sem medir.** No modelo CDP, um quadro de outra sessão com apenas `pronto: true` e o `motivo` esperado saiu com rc modelado 0. No juiz Python da cópia, confirmei em memória que os dois MORDE passam com JSON parcial. Também passam com um motivo diferente se a frase esperada estiver apenas no console, porque o regex examina a mensagem inteira da asserção e a checagem do motivo vem antes de `pronto` e das medidas. Ocorrência em Chromium real ou na pista: [nao verificado]. `smoke_feriado_chromium.js:70–72,142–156` · `test_smoke_clique_feriado_vira_trabalho.py:579–586,606–620,764–769` [nao verificado]

### (c) BLOQUEIA

No modelo em memória, reconstruí o blob anterior `2016d6508` do diff e conferi seu hash. O filho respondeu a `Page.navigate`, deixou os dois Fetch pendentes, enviou `pronto` e saiu 0 no SIGTERM. A base escreveu o JSON intacto e deixou escapar duas rejeições `Chromium encerrou (0)`, com rc modelado 1. A c1 deu rc modelado 0. Recolocar o `.catch()` sob `if (urlRecarga)` restaurou as duas rejeições e o rc modelado 1. A saída antecipada da c1 também deu o rc 1 e o motivo esperados no modelo. `smoke_feriado_chromium_controlado.js:22–41` · `smoke_feriado_chromium.js:35–56,74–79,142–156` · `test_smoke_feriado_chromium.py:14–49`

A execução com Node real no commit `c8fe9d364` e no mutante segue [nao verificado]. O teste cobra rc 0 como primeira asserção, então qualquer rc 1 também o deixa vermelho. Para fechar o RED-CERTO, a evidência precisa mostrar o JSON intacto e a rejeição solta no stderr da base e do mutante. `test_smoke_feriado_chromium.py:16–39` · `app/docs/PROMPTS.md:3224–3225`

### (d) SEM ACHADO

A c1 acrescenta **0 `except`, 0 `try/catch` e 0 `.catch()` vazio**. O `.catch()` existente ganhou cobertura. Durante a medição, encaminha a rejeição a `falha()`. Na limpeza, a rejeição do próprio `exit` já consta no diagnóstico, e outra rejeição Fetch vai ao stderr sem alterar o veredito já escrito. Os relógios novos só calculam a idade dos pendentes. O teste novo tem teto de 10 s. Seguem os 30 s da espera por `fim` e os 120 s externos dos dois smokes. Setup, navegação e recolhimento do filho continuam sem prazo próprio no Node. `smoke_feriado_chromium.js:45–56,74–88,114–155` · `test_smoke_feriado_chromium.py:16–20` · `test_smoke_clique_feriado_vira_trabalho.py:571–574` · `test_smoke_clique_ausencia_efeito.py:161–165` [nao verificado]

### (e) SEM ACHADO

- **Stdout, JSON e rc.** A página produz as medidas via `smokeRegistra`. O Node lê o evento no fd 4, escreve o JSON no stdout e marca rc 1 quando recebe `exit(0)` antes do `finally`. O Python captura o retorno e os fluxos, cobra rc 0 e lê o JSON. O teste controlado também lê o JSON e cobra rc 1 na saída antecipada. `test_smoke_clique_feriado_vira_trabalho.py:129–133,571–586` · `smoke_feriado_chromium.js:46–72,142–156` · `test_smoke_clique_ausencia_efeito.py:161–173` · `test_smoke_feriado_chromium.py:22–49` [nao verificado]
- **Stderr.** O filho escreve no próprio stderr. O Node encaminha esse fluxo e acrescenta `smoke-cdp`. O Python do feriado seleciona `:ERROR:CONSOLE` para o juiz. O teste controlado lê o aviso de SIGTERM e os eventos `smoke-cdp`. `smoke_feriado_chromium_controlado.js:22–24` · `smoke_feriado_chromium.js:18–24,41–56,74–79,152–155` · `test_smoke_clique_feriado_vira_trabalho.py:571–586` · `test_smoke_feriado_chromium.py:30–41` [nao verificado]
- **Perfil.** Python cria e limpa o diretório temporário pai. Node calcula `<temporário>/perfil` e o passa no `--user-data-dir`. O Chromium é o leitor e escritor esperado do perfil. Arquivos internos, dono efetivo e uso na pista: [nao verificado]. `test_smoke_clique_feriado_vira_trabalho.py:561–573` · `test_smoke_clique_ausencia_efeito.py:152–164` · `smoke_feriado_chromium.js:18–23`

## 29/11 18:09 · sessao b14c7504a1e9 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Corrigi apenas a fixture do [RED_4](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_csf_turno_sem_marcos.py:272). O diff preserva todas as asserções anteriores e acrescenta **0 `except`**.

**Por que `cods[DIA]` saía vazio.** No recorte da pista, `carimbar.assert_not_called()` e `csf_competencia_protegida == 1` passaram antes da falha em `cods`. Isso situa a falha depois da classificação inicial e do veto. A primeira passada encontrou a célula com DNA, a ata corrente com a saída provada e a pergunta ligada à célula. F6 leu a data gravada da pergunta e K6 reconheceu a 09 entregue. A versão da regra entra na impressão da célula. `5f1260bfa:app/ponto/tests/test_csf_turno_sem_marcos.py:292–294`, `ponto/services/cartorio.py:973–990,1488–1494,1559–1583`, `chamados/services/fio.py:1470,1513–1523`, `chamados/services/vigia_fio.py:849`.

O passo que faltava na fixture era **segurar o chamado na reconciliação ordinária**. A ata completa libera a premissa do fechamento. A guarda do chamado pula perguntas de competência entregue e, como a fixture só tinha a pergunta da 09, permite fechar. O cartório enfileira a célula em `rejulgar`. A segunda passada já lê o chamado resolvido, classifica sem protesto e sobrescreve `cods[DIA]` com `[]`. Essa sequência foi rastreada pelo código. O anexo mostra o resultado final da pista. `chamados/juizes.py:554–567`, `chamados/models.py:383–404,436–440,670–674,804`, `ponto/services/cartorio.py:1087–1091,1474,1583,1684–1697`, `ponto/supra_juiz.py:476–484`.

**Cura da fixture.** Acrescentei uma pergunta factual de volta do intervalo, sem resposta, datada de novembro e ancorada no mesmo chamado de turno. Esse chamado pode atender os dois motivos. Enquanto a célula acusa, C6 mantém a nova pergunta viva e a guarda ordinária recusa o fechamento. A fixture confere esse plano e também confere que a pergunta de saída continua gravada em `17/09`, ligada à célula de `01/11`. A checagem da lavra vem antes do acesso a `cods[DIA]`, para o mutante cair pelo congelamento de novembro. `chamados/models.py:393–414,4174–4186`, `chamados/juizes.py:1554–1558`, `ponto/tests/test_csf_turno_sem_marcos.py:248–250,272–285,299–313`.

**Quem escreve e quem lê**

| Dado | Escritor → leitor |
|---|---|
| Célula, batidas e ata | A fixture cria a célula com DNA, insere as batidas, recompõe o turno e lavra a ata inicial. O cartório lê a célula e as batidas apuráveis, monta a ata corrente e grava a nova lavra pela porta da célula. `ponto/tests/test_csf_turno_sem_marcos.py:63–97`, `ponto/nucleo.py:40–59`, `ponto/services/cartorio.py:1246–1250,1525–1530,1972–1998`, `ponto/portas/celula.py:1127–1135,1231–1238`. |
| Perguntas e datas | A fixture cria as perguntas e monta o legado com `update(data_evento=…)` na pergunta da saída. O cartório lê pela FK da célula e F6 relê a data gravada. A guarda ordinária lê pela âncora no chamado. O E2 relê após o evento e exclui células que acusam. `ponto/tests/test_csf_turno_sem_marcos.py:85–89,247–248,275–281`, `ponto/services/cartorio.py:1572–1575`, `chamados/services/fio.py:1513–1523`, `chamados/models.py:349–387`, `chamados/reconciliador.py:747–762,1515`. |
| TXT e retrato da 09 | A fixture cria as duas linhas. K6 lê a exportação vigente pela janela da empresa. O teste relê as duas fotos após o consumidor. `ponto/tests/test_csf_turno_sem_marcos.py:241–246,287–292,326–331`, `chamados/services/vigia_fio.py:849–855`, `folha/export.py:693–699`. |

**RED → mutante.** Sobre a c12, restaurar `csf_protegidos` compartilhado entre passadas e, depois de incrementar o contador do veto, executar `csf_protegidos.add(data)`, retirar a ata corrente de `_tl.atas` e dar `continue`. Restaurar os pulos nas passadas seguintes e a supressão da precedência no avulso. Mantêm-se o seletor de perguntas e o veto da c12. `718558cc5:app/ponto/services/cartorio.py:1046,1202,1289,1450,1581,2205`, `ponto/services/cartorio.py:1572–1576`.

Os **14 testes em memória passaram**. Com esse mutante em memória, o caso avulso deu `FAILED (failures=1)`, sem erro, na asserção de `julgada_em` com a mensagem `o veto da composição permite a lavra do fato novo`. No RED_4 ORM, a falha esperada é `o veto ainda permite a lavra ordinária de novembro`, após o contador de proteção chegar a 1. Verde ORM, saída do mutante ORM, suíte integral e produção **[nao verificado]**. `ponto/tests/test_adesao_cartorio_memoria.py:213,428–432`, `ponto/tests/test_csf_turno_sem_marcos.py:299–305`.

**Comando para o Code rodar na pista** (`config/settings/ci.py:6–18,40`, `ponto/tests/test_csf_turno_sem_marcos.py:228`)

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test \
  ponto.tests.test_csf_turno_sem_marcos.CsfTurnoSemMarcosTest.test_RED_4_pergunta_protegida_fica_guardada_com_a_competencia_09 \
  --settings=config.settings.ci --noinput
```

## 29/11 18:04 · sessao 09c5cbf5c69b · FERIADO-L097-MOTOR · verificador · origem=Code

**FERIADO-L097-MOTOR c15 — FILA de prova.** Os quatro bloqueios da c14 foram curados no caminho das novas lavras. Comparei as duas cópias pelos arquivos e pelos blobs do anexo. Os quatro arquivos do delta conferem e `motor_calculo_v2.py` é idêntico byte a byte. Ancestralidade Git, incidência em produção e DIFF das frotas 10/11 **[nao verificado]**. `diff.patch:1`, `leis_do_fim_da_tarde_2911_1630.txt:1`.

## (a) Os quatro BLOQUEIA da c14

| Bloqueio | Veredito |
|---|---|
| Derivação paralela do alcance | **SEM ACHADO no caminho da c15.** A composição concatena as publicações das fatias. O espelho agrupa por data e transporta cada registro, inclusive pontas idênticas. Caiu a projeção que cruzava data, mapa privado e `eh_feriado`. A remoção vale para a classe inteira. `diff.patch:1`, `app/ponto/services/fechamento.py:119`, `app/ponto/services/fechamento.py:354`, `app/ponto/services/espelho.py:409`, `app/ponto/services/espelho.py:766`. |
| 12x36 fora do escopo do `!` | **SEM ACHADO.** A guarda continua excluindo todo ciclo em `CICLOS_FERIADO_SIMPLES`. O retrato aplica a mesma regra de vigência a qualquer ciclo. Em memória, 12x36 com e sem recusa revogada deu 0 min pagos, 240 min fora, `sem_decisao` e 1 pendente. `app/ponto/motor_calculo_v2.py:1645`, `app/ponto/motor_calculo_v2.py:3818`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/tests/test_feriado_l097_c11.py:260`. |
| Estado com dois significados | **SEM ACHADO nas linhas novas.** Todo `estado` vem do mapa de vigentes da medição. `sem_decisao`, `pendentes` e `numerador` seguem essa fonte. **FILA para foto herdada da c14.** Em memória, a relavra parcial conservou `nao/0` de outra pessoa e incluiu `sem_decisao/1` na linha nova. O total foi 1 pendente em 2 dias. A classe fica corrigida nas linhas produzidas pela c15 e uma foto inteira é refeita pelo próximo lote. Existência de foto c14 em produção **[nao verificado]**. `app/ponto/services/he_pendente_lavrado.py:102`, `:114`, `:118`, `:226`, `:241`, `:295`, `:300`. |
| Extensão da foto C5/C6 | **SEM ACHADO no contrato.** A foto com recusa vigente continua exigindo `nao/0`. Após revogação, o helper comum exige `sem_decisao/1`, os mesmos 240 min e a ponta completa. O código aplica isso no lote, na relavra e na projeção do seco. Execução dos integrados **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz_porta.py:874`, `:882`, `:936`, `:975`, `:1015`, `:1034`, `app/ponto/services/he_pendente_lavrado.py:167`, `:215`, `:295`. |

## (b) Lista lida por cada peça

**SEM ACHADO na fonte das pontas de dia inteiro.** Espelho, tela, PDF do cartão e portão usam `he_fora_da_janela` de `montar_dias`. O retrato copia essas pontas, e a Gestão e seu PDF leem os minutos da foto. O portão mede ao vivo, usa a mesma soma por dia que o retrato e aplica o filtro de competência, limite e decisão vigente. O TXT emitido lê as rubricas do `FechamentoMensal`. A projeção removida era o leitor que voltava a `eh_feriado` e aos mapas privados. `app/ponto/services/espelho.py:766`, `:795`, `app/ponto/services/he_pendente_lavrado.py:71`, `:84`, `:96`, `app/templates/ponto/espelho.html:189`, `app/relatorios/pdf_espelho.py:598`, `:935`, `app/ponto/views.py:865`, `app/folha/porta_export.py:181`, `:231`, `:483`, `:696`, `app/folha/export.py:437`, `:836`, `diff.patch:1`.

**FILA — paridade entre atos.** Os leitores compartilham o caminho de montagem, com medições e recortes próprios. O PDF usa `ate_ontem`, o portão usa `hoje` e o retrato pede `fim`. Há uma segunda guarda de apresentação, já na base, por `janela_he_ativa` e `janela_he_desde`. Em memória, ao injetar publicação de 240 min e cadastro da tela desligado, o montador suprimiu a ponta. Ocorrência dessa divergência na operação **[nao verificado]**. As pontas com marco têm ainda o caminho preexistente de grade e relato. `app/relatorios/pdf_espelho.py:596`, `app/ponto/services/he_pendente_lavrado.py:84`, `app/folha/porta_export.py:483`, `app/ponto/motor_calculo_v2.py:1536`, `app/ponto/services/espelho.py:742`, `:747`, `:760`, `:766`, `diff.patch:1`.

## (c) Escopo literal do `!`

**SEM ACHADO.** Zero alterações no motor no delta c15. O item 1 das 16:30 cobre a guarda `self._he_decisoes is not None` e o loader que leva a recusa revogada do sistema como `nao`. Fora do motor, o delta remove a extensão da c14 no espelho e restaura no retrato a regra de pendência por decisão vigente. A prova exigida pelo `!` no RED `:601` e nas frotas 10/11 segue **[nao verificado]**. `diff.patch:1`, `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/ponto/motor_calculo_v2.py:1577`, `:1645`, `app/docs/PROMPTS.md:1226`, `app/ponto/tests/test_feriado_um_juiz_porta.py:601`.

## (d) Teste afrouxado [nao verificado]

**SEM ACHADO.** As trocas no helper são `estado` de `nao` para `sem_decisao` e ambos os contadores de 0 para 1. O item 2 das 14:50 remete ao aval de 14/10, cuja frase literal é “a recusa perde efeito com trilha (antes/depois, motivo) e o dia volta a pendente”. Permanecem as asserções de 240 min, zero pago após revogar, 4 h após o ato do ADMIN, rollback, igualdade seco/apply e carimbos. `leis_da_tarde_2911_1450.txt:1`, `app/docs/PROMPTS.md:1226`, `app/ponto/tests/test_feriado_um_juiz_porta.py:882`, `:908`, `:920`, `:959`, `:1016`, `:1035`.

## (e) Exceções, relógio e mordida

- **SEM ACHADO — exceções e REDs.** A comparação por AST contou **0 `except` novos**. Os 9 testes sem banco passaram. Os 3 REDs da c15 deram **4 falhas de asserção** sobre a base, contando subcasos. Em memória, retirar a guarda do ciclo, repor `eh_feriado`, sobrescrever ponta do mesmo dia, restaurar a precedência do estado da c14 e gravar `dias` no numerador falharam nas asserções correspondentes. A trava tardia também falhou na ordem dos eventos. `diff.patch:1`, `app/ponto/tests/test_feriado_l097_c11.py:269`, `:275`, `:297`, `:299`, `:316`, `:325`, `:441`.
- **FILA — selo O273.** O selo original passou e o acesso cru por alias de importação caiu em `AssertionError`. O mesmo acesso por alias de atribuição passou. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:529`, `:533`, `:539`, `:556`.
- **FILA — borda do relógio e banco.** Zero novas leituras de relógio. Cada `apurar` captura seu instante, então revisão, publicação e retry podem atravessar uma borda em instantes distintos. A relavra individual captura o seu após a trava. Efeito na virada, `NOWAIT` real, RED `:601`, integrados C4/C5/C6 e diffs de frota **[nao verificado]**. `diff.patch:1`, `app/ponto/services/he_pendente_lavrado.py:135`, `:207`, `:226`, `:292`, `:297`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:400`, `app/ponto/tests/test_feriado_um_juiz_porta.py:601`, `leis_do_fim_da_tarde_2911_1630.txt:1`.

## (f) Quem escreve e quem lê

| Campo | Escritor → leitores |
|---|---|
| `estado` | A porta `_gravar` escreve `DecisaoHE.estado`. Revogar escreve a marca e `vigentes()` a consulta. O motor lê o estado pelo loader do `!`. Lote e relavra alimentam `_linha_do_colaborador`, que escreve `detalhe.colabs[].dias[].estado`, lido pelo contador da linha. Gestão e espelho projetam o estado vigente para exibição. Central e portão consultam o mesmo mapa vigente. `app/ponto/portas/he.py:65`, `:75`, `:420`, `app/ponto/models.py:1282`, `app/ponto/motor_calculo_v2.py:1577`, `app/ponto/services/he_pendente_lavrado.py:102`, `:114`, `:215`, `:295`, `app/ponto/services/gestao_he.py:92`, `:302`, `:502`, `app/ponto/services/espelho.py:949`, `app/folha/porta_export.py:697`. |
| `sem_decisao` | `_linha_do_colaborador` escreve a contagem da foto e `_totais_do_retrato` a lê. `enriquecer` escreve a contagem da visão vigente, inclusive após filtros. Tela e PDF da Gestão leem essa visão. `app/ponto/services/he_pendente_lavrado.py:114`, `:118`, `app/ponto/services/gestao_he.py:305`, `:369`, `:389`, `app/templates/ponto/gestao_he.html:127`, `app/ponto/views.py:865`. |
| `pendentes` | `_totais_do_retrato` escreve o total no lote e na relavra. `lavrar` e o comando do lote leem. A Central calcula seu total sobre os dias da foto e as vigentes atuais. `app/ponto/services/he_pendente_lavrado.py:118`, `:181`, `:241`, `:307`, `app/ponto/management/commands/lavrar_he_pendente.py:38`, `app/ponto/services/gestao_he.py:493`, `:502`. |
| `numerador` | `lavrar` grava `pendentes` no `MetricaSnapshot` pelo mesmo escritor no lote e na relavra. O RED inspeciona o valor entregue ao ORM. `ler` devolve o detalhe e o carimbo. Consumidor direto do numerador desta métrica em produção **[nao verificado]**. `app/ponto/services/he_pendente_lavrado.py:236`, `:247`, `:251`, `:311`, `app/ponto/tests/test_feriado_l097_c11.py:325`. |
| `he_fora_da_janela` | `montar_dias` escreve. Retrato, ponta pequena, tela, PDF do cartão e portão leem a lista ou sua soma. `app/ponto/services/espelho.py:795`, `app/ponto/services/he_pendente_lavrado.py:71`, `:99`, `app/ponto/services/ponta_pequena.py:72`, `app/templates/ponto/espelho.html:189`, `app/relatorios/pdf_espelho.py:935`, `app/folha/porta_export.py:190`. |
| `dias_sem_previsto_fora_da_janela` | O motor escreve `dia/hora/minutos` e publica no resultado. `apurar_por_fatia` concatena. O montador e o calculador leem. `app/ponto/motor_calculo_v2.py:1665`, `:2920`, `app/ponto/services/fechamento.py:119`, `:354`, `app/ponto/services/espelho.py:409`, `app/ponto/calculador/alimentacao.py:74`, `:521`. |

**SEM ACHADO — segundo juiz, segundo escritor persistente e ordem de trava no delta.** `vigentes()` responde pela vigência e o motor pelo alcance financeiro. Lote e relavra gravam pelo mesmo `lavrar`. No lote, a trava do retrato antecede leitura, medição, reconferência e publicação. Na revogação, a ordem exercitada em memória é decisão → mensal → `DiaPago` → retrato. As ressalvas de derivação paralela e de estado herdado estão em (b) e (a). `app/core/juizes.py:319`, `app/ponto/models.py:1282`, `app/ponto/services/he_pendente_lavrado.py:222`, `:266`, `:308`, `app/ponto/portas/he.py:490`, `:525`, `app/ponto/tests/test_feriado_l097_c11.py:399`, `:441`.

_9309 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
