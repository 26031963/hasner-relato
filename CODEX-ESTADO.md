# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 19:15** · publicado em **03/12/2026 19:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 19:15 · sessao 04b0856b6bff · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| Item | Sítio | Prova |
|---|---|---|
| **1. Mudança que permite criar a chave** | O commit `499876f6e` muda `por_dia_da_grade`. Em `a7db5c67a`, o mapa só cria chave para `tipo_dia='ausencia'`, pelo saldo `previsto − realizado`. Em `a558b4740`, o mapa também aceita `minutos_abonados` explícito em dia de `trabalho` ou `ausencia`. O cálculo por saldo fica restrito à ausência sem marca de parcial. Uma ata de dia de trabalho com abono explícito positivo, portanto, gera chave só na obra. | [Antes, dia_pago.py:421](/home/ronald/wt-codex-heranca-antes-123245/app/ponto/services/dia_pago.py:421) · [Obra, dia_pago.py:422](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/dia_pago.py:422) · `git blame -s -L 431,433 a558b4740 -- app/ponto/services/dia_pago.py` → `499876f6e` nas três linhas. |
| **1. De onde vem o valor explícito** | Na obra, a grade cruza os períodos das parciais pagas com os trechos previstos descobertos e limita o valor ao saldo da jornada. A parcial pode cair no dia da jornada da véspera. A ata passa a guardar `ausencia_id` e `minutos_abonados`, e o leitor os entrega ao agregador. Antes, o leitor só transportava `cobertura_parcial` e `periodo_parcial`. Os commits `2e2f9a113` e `47a665b15` tratam da madrugada, `499876f6e` introduz o valor explícito, e `0fd313130`, `29478d2c7` e `fce03aeb3` ajustam o cálculo conforme o realizado. | [Antes, utils.py:2112](/home/ronald/wt-codex-heranca-antes-123245/app/escala/utils.py:2112) · [Antes, leitor_celula.py:433](/home/ronald/wt-codex-heranca-antes-123245/app/escala/services/leitor_celula.py:433) · [Obra, credito_parcial.py:111](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/credito_parcial.py:111) · [Obra, utils.py:2145](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2145) · [Obra, cartorio.py:784](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/cartorio.py:784) · [Obra, leitor_celula.py:433](/home/ronald/wt-codex-abono-pouso-144436/app/escala/services/leitor_celula.py:433). |
| **1. O que a execução demonstra** | O lançador fixa os dois HEADs. O dump dos dois lados passa por `grade_do_fechamento` → `grade_da_celula` → `por_dia_da_grade`. O commit `6ebf8989d` acrescenta a relavra recortada, mas o anexo registra **zero dias relavrados** no `APPLY`. A atribuição dos 28 ganhos à relavra fica **[nao verificado]**. | [lanca_sombra.sh:7](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/diff_frota22/lanca_sombra.sh:7) · [abono_diff22_obra.py:84](/home/ronald/saas-hasner/logs/sombra/abono_diff22_obra.py:84) · [abono_diff22_obra.py:116](/home/ronald/saas-hasner/logs/sombra/abono_diff22_obra.py:116) · [abono_diff22_dump.py:112](/home/ronald/saas-hasner/logs/sombra/abono_diff22_dump.py:112) · [folha/export.py:329](/home/ronald/wt-codex-abono-pouso-144436/app/folha/export.py:329) · `obra.wrapper:14–22` no anexo. |
| **1. Obras no diff** | **O código e os testes alterados são da ABONO-X-SAIDA-ANTECIPADA.** O merge `a558b4740` junta `d50207bfa` à main `34642a384`. `a7db5c67a` é o repouso de **INVENTARIO-PELA-REGRA** e já integra a base comum. O pouso de **RAMO2-HERANCA-VAO**, `848b71c76`, está fora da ancestralidade da obra. | `git show -s --format='%h %p' a558b4740` → `a558b4740 34642a384 d50207bfa`. `git diff --quiet a7db5c67a 34642a384 -- . ':(exclude)app/docs'` → `0`. `git merge-base --is-ancestor 848b71c76 a558b4740` → `1`. [RELATO.md:6](/home/ronald/wt-codex-abono-pouso-144436/app/docs/RELATO.md:6) · [RELATO.md:155](/home/ronald/wt-codex-abono-pouso-144436/app/docs/RELATO.md:155). |
| **1. Outras obras presentes na documentação** | O diff completo inclui registros de **RESOLVER-PASSA-NA-FRENTE** (`448728c23`, `5980d212e`), **FIO-DUP** (`253385c99`), **E4C-F5-82-FALTA** (`063546f60`, `34642a384`) e **PISTA3-CACHE-NAO-E-FONTE** (`30bc8c2b7`). Os relatos incluem ainda **TURNO-ABERTO-CLASSE** e **HERANCA** (`b419a9e5a`), **RAZAO-DA-SOBRA** e **INTERVALO-PRE-ASSINALADO-CONTRATO** (`d6092b226`), **PISTA3-NA-ESTEIRA** (`27ec446fb`), **PISTA3-CHROMIUM-SAI** (`ca88c1f8b`), **OS6** (`4390e5364`), **FOLGA-ALCANCA-O-DIA** (`b3c8202ff`), **COMPETENCIA-PAGA-UM-JUIZ** (`3ff60ab9b`), **ACORDA** (`0e1e8485b`) e o registro do pouso de **INVENTARIO** (`99096de7b`). | `git log --first-parent --oneline a7db5c67a..34642a384` e `git diff --name-status a7db5c67a 34642a384`. O segundo comando lista cinco arquivos, todos em `app/docs`. [CORTES.md:316](/home/ronald/wt-codex-abono-pouso-144436/app/docs/CORTES.md:316) · [PROMPTS.md:3421](/home/ronald/wt-codex-abono-pouso-144436/app/docs/PROMPTS.md:3421) · [RELATO.md:70](/home/ronald/wt-codex-abono-pouso-144436/app/docs/RELATO.md:70). |
| **2. Marcos, batidas e direito ao abono** | Para os 28 dias, **marcos, batidas e cadastro de origem ficam [nao verificado]**. O dump serializa o total por data. Para decidir se era devido pela regra da cópia, é preciso verificar a ausência aprovada, o efeito do tipo no cadastro e a cobertura da jornada prevista. Para parcial com período, contam os minutos cobertos nos trechos descobertos. A referência ao art. 473, II, aparece no teste de licença por casamento. O enquadramento dos 28 dias no art. 473 fica **[nao verificado]**. | [abono_diff22_dump.py:120](/home/ronald/saas-hasner/logs/sombra/abono_diff22_dump.py:120) · [turnos.py:2556](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:2556) · [catalogo/ausencias.py:308](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/catalogo/ausencias.py:308) · [LEIS.md:121](/home/ronald/wt-codex-abono-pouso-144436/app/docs/LEIS.md:121) · [test_inventario_ausencia.py:229](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/tests/test_inventario_ausencia.py:229). |
| **2. Fonte técnica demonstrável para col306 em 24/11** | Os **185,34 min** vieram do campo explícito da ata de cobertura parcial. O leitor fornece previsto e realizado como inteiros, então o cálculo alternativo por saldo só produz minutos inteiros. O tipo, o ID e o período do lançamento seguem **[nao verificado]**. Nos outros 27 dias, o valor inteiro por si só é compatível com os dois ramos do agregador. | `obra.wrapper:26` e `comparacao.txt:42` no anexo · [leitor_celula.py:418](/home/ronald/wt-codex-abono-pouso-144436/app/escala/services/leitor_celula.py:418) · [leitor_celula.py:433](/home/ronald/wt-codex-abono-pouso-144436/app/escala/services/leitor_celula.py:433) · [dia_pago.py:429](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/dia_pago.py:429). | [nao verificado]
| **3. Classes** | **Uma classe observada, chave ausente → abono positivo.** São **28 colab-dias e +3.618,34 min**. A divisão por causa ou direito ao abono fica **[nao verificado]**. São **0 devidos confirmados, 0 indevidos confirmados e 28 sem adjudicação**. | Anexo `r_dia_c12.md`, `antes.wrapper:4–6`, `obra.wrapper:24–26` · [abono_diff22_dump.py:120](/home/ronald/saas-hasner/logs/sombra/abono_diff22_dump.py:120). |

| Colab | Comp. | Dia | Abono obra (min) | Fonte do abono | Devido pela regra | Prova |
|---|---|---|---:|---|---|---|
| col42 | 10/2026 | 2026-10-01 | 217 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:2` |
| col42 | 10/2026 | 2026-10-09 | 210 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:2` |
| col258 | 10/2026 | 2026-10-05 | 84 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:4` |
| col258 | 10/2026 | 2026-10-16 | 60 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:4` |
| col259 | 10/2026 | 2026-09-30 | 75 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:5` |
| col274 | 10/2026 | 2026-10-04 | 80 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:7` |
| col885 | 10/2026 | 2026-09-28 | 211 | [nao verificado] | [nao verificado] | `obra.wrapper:24`, `comparacao.txt:13` |
| col204 | 11/2026 | 2026-11-11 | 80 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:21` |
| col222 | 11/2026 | 2026-10-28 | 240 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:22` |
| col258 | 11/2026 | 2026-10-23 | 60 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:23` |
| col258 | 11/2026 | 2026-10-26 | 60 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:23` |
| col258 | 11/2026 | 2026-10-30 | 101 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:23` |
| col258 | 11/2026 | 2026-11-06 | 100 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:23` |
| col258 | 11/2026 | 2026-11-09 | 102 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:23` |
| col288 | 11/2026 | 2026-10-30 | 185 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:24` |
| col298 | 11/2026 | 2026-10-31 | 146 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:25` |
| col307 | 11/2026 | 2026-11-06 | 180 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:26` |
| col622 | 11/2026 | 2026-11-11 | 200 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:29` |
| col622 | 11/2026 | 2026-11-19 | 200 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:29` |
| col827 | 11/2026 | 2026-10-27 | 248 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:32` |
| col885 | 11/2026 | 2026-10-27 | 69 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:33` |
| col991 | 11/2026 | 2026-11-17 | 84 | [nao verificado] | [nao verificado] | `obra.wrapper:25`, `comparacao.txt:36` |
| col294 | 12/2026 | 2026-11-21 | 40 | [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:41` |
| col306 | 12/2026 | 2026-11-24 | 185,34 | Ata de cobertura parcial. Lançamento [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:42`, `leitor_celula.py:422–440`, `dia_pago.py:429–434` |
| col306 | 12/2026 | 2026-11-26 | 110 | [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:42` |
| col354 | 12/2026 | 2026-12-01 | 164 | [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:43` |
| col371 | 12/2026 | 2026-11-27 | 37 | [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:44` |
| col504 | 12/2026 | 2026-12-01 | 90 | [nao verificado] | [nao verificado] | `obra.wrapper:26`, `comparacao.txt:45` |

`CLASSE-B: 1 classe | devidos=0 indevidos=0 | mistura_obras=sim | prova: antes.wrapper:4–6, obra.wrapper:24–26, abono_diff22_dump.py:120, app/docs/CORTES.md:316`

## 03/12 19:14 · sessao cbfc12d38e05 · SITUACAO-LEITOR-CRU · leitura · origem=Code

| item | sitio | prova |
|---|---|---|
| 1. Classificação | **Falha do processo Node/Chromium na pista 2.** | O Chromium saiu com código `0`, o executor registrou `Error: Chromium encerrou (0)` e o processo Node retornou `1`. O assert do subprocesso falhou antes de `_confere_medidas`, onde o teste esperava o veredito `Gatilho ausente no calendário`. Motivo do encerramento do Chromium [nao verificado]. `logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/lanca.sh:1`, `logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/g.log:7902–7951`, `app/core/tests/smoke_feriado_chromium.js:34–41`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606–607`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764–767`. |
| 1. Stderr | `logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/g.log:7911–7951` | `AssertionError: 1 != 0 : [18370:18424:1203/184958.541601:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`<br>`[18370:18424:1203/184958.541869:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18424:1203/184958.542098:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`<br>`[18370:18424:1203/184958.542175:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`<br>`[18370:18424:1203/184958.542191:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18424:1203/184958.928332:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18460:18460:1203/184958.962553:WARNING:media/gpu/vaapi/vaapi_wrapper.cc:1660] drmGetDevices2() has not found any devices`<br>`[18460:18460:1203/184958.966779:WARNING:sandbox/policy/linux/sandbox_linux.cc:405] InitializeSandbox() called with multiple threads in process gpu-process.`<br>`[18370:18424:1203/184959.059866:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.515156:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.516700:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.517417:WARNING:device/bluetooth/dbus/bluez_dbus_manager.cc:209] Floss manager service not available, cannot set Floss enable/disable.`<br>`[18370:18370:1203/184959.518268:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.519235:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.520737:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18370:1203/184959.536213:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.623964:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`<br>`[18370:18424:1203/184959.625044:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`<br>`[18370:18370:1203/184959.626141:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18370:1203/184959.626810:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.627493:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.658219:WARNING:dbus/property.cc:94] Failed to connect to PropertiesChangedsignal.`<br>`[18370:18370:1203/184959.659508:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.Properties.GetAll: object_path= /org/freedesktop/UPower/devices/DisplayDevice: unknown error type:`<br>`[18370:18370:1203/184959.659940:WARNING:dbus/property.cc:174] GetAll request failed for: org.freedesktop.UPower.Device`<br>`[18370:18370:1203/184959.660837:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.661276:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.675525:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18424:1203/184959.676469:ERROR:dbus/bus.cc:405] Failed to connect to the bus: Could not parse server address: Unknown address type (examples of valid types are "tcp" and on UNIX "unix")`<br>`[18370:18370:1203/184959.802947:ERROR:dbus/object_proxy.cc:572] Failed to call method: org.freedesktop.DBus.NameHasOwner: object_path= /org/freedesktop/DBus: unknown error type:`<br>`[18370:18370:1203/184959.803417:WARNING:ui/base/idle/idle_linux.cc:111] None of the known D-Bus ScreenSaver services could be used.`<br>`/app/core/tests/smoke_feriado_chromium.js:41`<br>`` navegador.once('exit', (codigo, sinal) => falha(new Error(`Chromium encerrou (${codigo ?? sinal})`))); ``<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`^`<br><br>`Error: Chromium encerrou (0)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`at ChildProcess.<anonymous> (/app/core/tests/smoke_feriado_chromium.js:41:49)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`at Object.onceWrapper (node:events:639:26)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`at ChildProcess.emit (node:events:524:28)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`at ChildProcess._handle.onexit (node:internal/child_process:293:12)`<br><br>`Node.js v20.19.2` |
| 2. Diff | Painel que o smoke lê | **Sim.** O smoke faz GET do painel e inclui o HTML nos dados da sonda. O diff troca `colab.situacao == 'desligado'` pelo filtro `esta_desligado` na condição do botão **Reativar** e registra esse filtro. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:641–644`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:756–759`, `app/templates/colaboradores/partials/painel_colaborador.html:163–167`, `app/core/templatetags/hasner_filters.py:2–5`. |
| 2. Diff | Casca, calendário, feriado, JS e views | A comparação `b33d8017f..4617feb45` não tem hunks em `base.html`, no template da ficha, nos templates do calendário e do feriado, nem no JS do popover ou do executor. `app/colaboradores/views.py` muda no import e em `lista_colaboradores`, `reativar_colaborador` e `disponibilidade`. `app/ponto/views.py` muda em `fechamento_mensal`. Os corpos de `detalhe_colaborador`, `painel_colaborador`, `calendario_ponto` e `feriado_vira_trabalho_view` ficam fora desses hunks. `app/templates/base.html:440`, `app/templates/colaboradores/detalhe.html:1`, `app/templates/colaboradores/partials/_calendario_grade.html:96–97`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:6–9`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:31–34`, `app/colaboradores/views.py:1,483,953,1085,1478,2005,2924,2976,2994`, `app/ponto/views.py:1145,1153,3598`. |
| 3. Recorrência nas últimas 24 h | Pista3, `ABONO-X-SAIDA-ANTECIPADA/inteira15` | SHA `e50d250c`, mesmo teste e subteste, com `Error: Chromium encerrou (0)`. `logs/ABONO-X-SAIDA-ANTECIPADA/inteira15/suite.log:2,7931,7984,8037`, `bin/suite.sh:371,560–566`. |
| 3. Recorrência nas últimas 24 h | Pista3, `E4C-F5-82-FALTA/inteira21` | SHA `c17149aa`, mesmo teste e subteste, com `Error: Chromium encerrou (0)`. `logs/E4C-F5-82-FALTA/inteira21/suite.log:2,7949,8002,8235`, `bin/suite.sh:371,560–566`. |
| 3. Recorrência nas últimas 24 h | Pista 2 | Nos 103 `g.log` e `suite.log` examinados pelo horário de modificação, as duas ocorrências externas foram as da pista3 acima. A única ocorrência na pista 2 foi a do pouso c10. `logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/lanca.sh:1`, `logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/g.log:7892`, `logs/ABONO-X-SAIDA-ANTECIPADA/inteira15/suite.log:7931`, `logs/E4C-F5-82-FALTA/inteira21/suite.log:7949`. |

TRIAGEM: ambiente | prova: logs/SITUACAO-LEITOR-CRU/inteira_pouso_c10_p2/g.log:7945

## 03/12 19:10 · sessao b676c819e55f · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| Item | Sítio | Prova |
|---|---|---|
| 1. Reprodução da `diff_frota22_tri` | **Não.** A dia_c11 tem **36 pares e −1.796,66 min**. Por competência, 10/2026 tem 14 pares e −2.499,00 min, 11/2026 tem 17 e +76,00 min, e 12/2026 tem 5 e +626,34 min. A referência anterior tem **34 pares e −8.167,66 min**. Os dois pares adicionais são os IDs 294 e 354, empresa 2, em 12/2026. | [comparacao.txt:18](/home/ronald/saas-hasner/logs/sombra/abono_diff22/comparacao.txt:18), [comparacao.txt:39](/home/ronald/saas-hasner/logs/sombra/abono_diff22/comparacao.txt:39), [comparacao.txt:47](/home/ronald/saas-hasner/logs/sombra/abono_diff22/comparacao.txt:47), [comparacao.txt:41](/home/ronald/saas-hasner/logs/sombra/abono_diff22/comparacao.txt:41), [comparacao.txt:43](/home/ronald/saas-hasner/logs/sombra/abono_diff22/comparacao.txt:43), [diff_frota22_tri/r.md:1](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/diff_frota22_tri/r.md:1) |
| 2. Conciliação diária com a FM | **Sim, 36/36 pares.** A soma diária é igual à FM em **1.806/1.806 registros numéricos de cada lado**, com a mesma aritmética do dumper. Há 23 registros com ambos os campos nulos por lado. Os **52 deltas de colab-dia** somam −1.796,66 min e fecham com `comparacao.txt` em cada par, a duas casas. O `0` na tabela indica dia ausente do mapa daquele lado. | `antes.wrapper:4–6`, `obra.wrapper:24–26`, `comparacao.txt:2–45`, [abono_diff22_dump.py:112](/home/ronald/saas-hasner/logs/sombra/abono_diff22_dump.py:112) |
| 3. Classe b confirmada | **28 colab-dias** ganharam abono, totalizando **+3.618,34 min**. Cada data e valor consta abaixo. O mapa passou de chave ausente para valor positivo nesses dias. | `antes.wrapper:4–6`, `obra.wrapper:24–26` | [nao verificado]
| 3. Classe a | **[nao verificado]** nos **24 colab-dias** em que o abono sumiu, totalizando **−5.415,00 min**. O dump grava abono por dia e saída antecipada na FM mensal. Para demonstrar a classe a, faltam a saída antecipada da data e o intervalo de trabalho que o abono cobria. O `APPLY` da dia_c11 registrou **zero dias relavrados** em todos os lotes. | [abono_diff22_dump.py:114](/home/ronald/saas-hasner/logs/sombra/abono_diff22_dump.py:114), `antes.wrapper:4–6`, `obra.wrapper:14–22,24–26` |
| 3. ID 42, empresa 4, comp. 11/2026 | Em **22/10/2026**, o mapa passa de `{2026-10-22: 307}` para `{}`. A FM mostra `horas_saida_antecipada=0` e `minutos_realizados=3900` nos dois lados. O lote registra **0 candidatos e 0 relavrados**. A causa diária fica **[nao verificado]**. | `antes.wrapper:5`, `obra.wrapper:11,21,25`, `comparacao.txt:20` |

Os arquivos `antes.wrapper`, `obra.wrapper` e `comparacao.txt` citados abaixo estão em `logs/sombra/abono_diff22/`, sob `/home/ronald/saas-hasner`. [dia_c11/lanca.sh:1](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/dia_c11/lanca.sh:1) · [dia_c11/r.rc:1](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/dia_c11/r.rc:1)

| Colab | Empresa | Comp. | Dia | Antes (min) | Obra (min) | Delta (min) | Classe | Prova |
|---:|---:|---|---|---:|---:|---:|---|---|
| 42 | 4 | 10/2026 | 2026-10-01 | 0 | 217 | +217 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:2` |
| 42 | 4 | 10/2026 | 2026-10-08 | 240 | 0 | −240 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:2` |
| 42 | 4 | 10/2026 | 2026-10-09 | 0 | 210 | +210 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:2` |
| 42 | 4 | 10/2026 | 2026-10-15 | 214 | 0 | −214 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:2` |
| 205 | 2 | 10/2026 | 2026-09-21 | 71 | 0 | −71 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:3` |
| 258 | 2 | 10/2026 | 2026-09-28 | 86 | 0 | −86 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:4` |
| 258 | 2 | 10/2026 | 2026-10-02 | 119 | 0 | −119 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:4` |
| 258 | 2 | 10/2026 | 2026-10-05 | 0 | 84 | +84 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:4` |
| 258 | 2 | 10/2026 | 2026-10-16 | 0 | 60 | +60 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:4` |
| 258 | 2 | 10/2026 | 2026-10-19 | 143 | 0 | −143 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:4` |
| 259 | 2 | 10/2026 | 2026-09-30 | 0 | 75 | +75 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:5` |
| 259 | 2 | 10/2026 | 2026-10-14 | 88 | 0 | −88 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:5` |
| 259 | 2 | 10/2026 | 2026-10-15 | 96 | 0 | −96 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:5` |
| 266 | 2 | 10/2026 | 2026-10-20 | 242 | 0 | −242 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:6` |
| 274 | 2 | 10/2026 | 2026-10-04 | 0 | 80 | +80 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:7` |
| 349 | 2 | 10/2026 | 2026-10-07 | 83 | 0 | −83 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:8` |
| 354 | 2 | 10/2026 | 2026-10-19 | 480 | 0 | −480 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:9` |
| 368 | 2 | 10/2026 | 2026-09-21 | 66 | 0 | −66 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:10` |
| 369 | 2 | 10/2026 | 2026-09-28 | 420 | 0 | −420 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:11` |
| 655 | 2 | 10/2026 | 2026-09-30 | 114 | 0 | −114 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:12` |
| 885 | 2 | 10/2026 | 2026-09-28 | 0 | 211 | +211 | b | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:13` |
| 892 | 2 | 10/2026 | 2026-09-28 | 314 | 0 | −314 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:14` |
| 905 | 2 | 10/2026 | 2026-10-16 | 660 | 0 | −660 | [nao verificado] | `antes.wrapper:4`, `obra.wrapper:24`, `comparacao.txt:15` |
| 42 | 4 | 11/2026 | 2026-10-22 | 307 | 0 | −307 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:20` |
| 204 | 2 | 11/2026 | 2026-11-11 | 0 | 80 | +80 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:21` |
| 222 | 2 | 11/2026 | 2026-10-28 | 0 | 240 | +240 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:22` |
| 258 | 2 | 11/2026 | 2026-10-23 | 0 | 60 | +60 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:23` |
| 258 | 2 | 11/2026 | 2026-10-26 | 0 | 60 | +60 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:23` |
| 258 | 2 | 11/2026 | 2026-10-30 | 0 | 101 | +101 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:23` |
| 258 | 2 | 11/2026 | 2026-11-06 | 0 | 100 | +100 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:23` |
| 258 | 2 | 11/2026 | 2026-11-09 | 0 | 102 | +102 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:23` |
| 288 | 2 | 11/2026 | 2026-10-30 | 0 | 185 | +185 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:24` |
| 298 | 2 | 11/2026 | 2026-10-31 | 0 | 146 | +146 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:25` |
| 307 | 2 | 11/2026 | 2026-11-06 | 0 | 180 | +180 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:26` |
| 327 | 2 | 11/2026 | 2026-11-10 | 109 | 0 | −109 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:27` |
| 327 | 2 | 11/2026 | 2026-11-14 | 95 | 0 | −95 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:27` |
| 354 | 2 | 11/2026 | 2026-10-21 | 116 | 0 | −116 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:28` |
| 622 | 2 | 11/2026 | 2026-11-11 | 0 | 200 | +200 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:29` |
| 622 | 2 | 11/2026 | 2026-11-19 | 0 | 200 | +200 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:29` |
| 655 | 2 | 11/2026 | 2026-10-21 | 101 | 0 | −101 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:30` |
| 707 | 2 | 11/2026 | 2026-11-16 | 432 | 0 | −432 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:31` |
| 827 | 2 | 11/2026 | 2026-10-27 | 0 | 248 | +248 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:32` |
| 885 | 2 | 11/2026 | 2026-10-27 | 0 | 69 | +69 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:33` |
| 892 | 2 | 11/2026 | 2026-11-09 | 343 | 0 | −343 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:34` |
| 936 | 2 | 11/2026 | 2026-11-04 | 476 | 0 | −476 | [nao verificado] | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:35` |
| 991 | 2 | 11/2026 | 2026-11-17 | 0 | 84 | +84 | b | `antes.wrapper:5`, `obra.wrapper:25`, `comparacao.txt:36` |
| 294 | 2 | 12/2026 | 2026-11-21 | 0 | 40 | +40 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:41` |
| 306 | 2 | 12/2026 | 2026-11-24 | 0 | 185,34 | +185,34 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:42` |
| 306 | 2 | 12/2026 | 2026-11-26 | 0 | 110 | +110 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:42` |
| 354 | 2 | 12/2026 | 2026-12-01 | 0 | 164 | +164 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:43` |
| 371 | 2 | 12/2026 | 2026-11-27 | 0 | 37 | +37 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:44` |
| 504 | 2 | 12/2026 | 2026-12-01 | 0 | 90 | +90 | b | `antes.wrapper:6`, `obra.wrapper:26`, `comparacao.txt:45` |

CONCILIA: nao | pares=36 soma=-1796,66 classe_b=28 | prova: `logs/sombra/abono_diff22/comparacao.txt:18,39,47`, `antes.wrapper:4–6`, `obra.wrapper:24–26`

## 03/12 18:57 · sessao 726e2917b75b · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

Apliquei as correções da c2 na cópia. O commit ficou pendente porque o brief proíbe `git commit` e os metadados do Git estão em modo somente leitura nesta sessão. [nao verificado]

| Cura | Contraexemplo e RED |
|---|---|
| A raiz do calendário voltou a ter apenas `data-calendario-raiz`. O recorte ficou num filho que envolve a grade e o formulário de lote. | Repor o atributo na raiz quebra o teste de `outerHTML`. Remover o atributo do filho faz o teste novo perder os filtros nos dois formulários. `app/templates/colaboradores/calendario_partial.html:39`, `:67` e `app/chamados/tests/test_e3_r3_c14_sem_banco.py:95`, `:102` |
| O serviço serializa em ISO os limites da janela já resolvida. O template recebe a query pronta. | Para corte 26, o teste cobra `2026-08-26` a `2026-09-25`. O mutante que apaga `data_fim` da query falhou nos dois formulários. `app/colaboradores/services/calendario.py:205`, `:866`, `:870` e `app/chamados/tests/test_e3_r3_c14_sem_banco.py:102` |
| A chamada literal de três argumentos voltou. No retorno ao mesmo colaborador, o Espelho abre depois que o drawer insere e processa o painel. | A versão anterior falhou ao passar quatro argumentos. O mutante que apaga `trocarAbaColab('espelho')` falhou porque o painel carregou sem reabrir a aba. `app/templates/core/_drawer_generico.html:109` e `app/colaboradores/tests/test_volta_calendario_drawer.py:21` |

O registro congelado teve uma única alteração, de `3415` para `3414`, conforme a medição final. `app/core/tests/test_medida_turno_do_par.py:346` e `app/ponto/views.py:3414`

**Quem mais lê.** O drawer é incluído em `base.html`, `base_app.html`, Gestão de Atendimento e Folha. O callback de quarto argumento continua disponível para Postos e Raio-X de Chamados. O calendário é servido pela rota que atende o perfil do colaborador, a aba Espelho do drawer e o Resolver dia da Folha. `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/templates/chamados/painel_gestao.html:2`, `:633`, `app/templates/folha/index.html:2`, `app/templates/colaboradores/postos.html:65`, `app/colaboradores/views.py:2038`, `app/templates/colaboradores/detalhe.html:215`, `app/templates/core/_drawer_generico.html:160` e `app/folha/retrato_folha.py:1020`

**Dos oito casos do anexo:**

- **Quatro passaram localmente.** Raiz do calendário, painel em memória, guarda da competência e catraca. A rodada combinada teve **34 testes verdes**, com `SimpleTestCase` substituído por `unittest.TestCase` nas checagens estruturais. O teste novo do drawer passou à parte em Duktape. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:95`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:112`, `app/colaboradores/tests/test_ui_cal_competencia.py:147`, `app/core/tests/test_medida_turno_do_par.py:566` e `app/colaboradores/tests/test_volta_calendario_drawer.py:21`
- **Quatro ficaram sem veredito local.** As duas renderizações ORM pararam na importação de `django.contrib`. Os dois selos do diagrama, tentados com escrita simulada em memória, pararam na dependência de `django.conf`. A regeneração de `MAPA.md` e `ARQUITETURA.mmd` ficou para a sessão, conforme o brief. `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:16`, `:197`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `:85` e `app/core/portas_da_tela.py:135`

## 03/12 18:52 · sessao 72b8170a637c · RAMO2-HERANCA-VAO · construtor · origem=Code

Acrescentei dois testes RED em `test_ramo2_heranca_vao.py`. A correção de `espelho_c1` passou nos dois casos, então o diff contém apenas os testes. [test_ramo2_heranca_vao.py:834](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:834) [nao verificado]

- **`MUT_E1_JANELA`** troca `a.dia_turno in _dias_da_fatia` por `fatia_ini <= a.dia_turno <= fatia_fim`. Com células atribuídas a A, B e A em 20, 21 e 22/11, a janela civil de A inclui 21/11, mas sua fatia julga apenas 20 e 22/11. A saída órfã de 22/11 às 07h pertence ao turno de 21/11 e deve contar uma vez. O mutante contou duas. [fechamento.py:307](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:307) · [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:410) · [test_ramo2_heranca_vao.py:852](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:852)
- **`MUT_E1_DIA_CIVIL`** troca `t.data_turno` por `_tz.localtime(e_ts).date()` na anomalia de entrada sem saída. A entrada de 21/11 às 03h pertence ao turno noturno de 20/11 e deve contar na competência 11. O mutante retirou a anomalia da 11 e a incluiu na 12. [adaptador_motor.py:53](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/adaptador_motor.py:53) · [test_ramo2_heranca_vao.py:858](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:858)

Na checagem em memória, os dois testes falharam por asserção com o código anterior a `espelho_c1` e também com `MUT_E1_SEM_RECORTE`, que desativa o filtro de anomalias. Usei substitutos apenas nas interfaces de Django exigidas pelo caminho testado, pois `django.conf` está indisponível no Python local. A suíte oficial e a certificação pelo Code e pelo Opus ficam **[não verificado]**. [motor_calculo_v2.py:14](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/motor_calculo_v2.py:14) · [fechamento.py:408](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:408) [nao verificado]

O commit ficou pendente pela proibição explícita de `git commit` nas REGRAS do brief. Mensagem preparada: [nao verificado]

```text
RAMO2-HERANCA-VAO espelho_c2: cobre anomalias na virada noturna e em fatias alternadas

OBRA: RAMO2-HERANCA-VAO
LEI-AKITA: origem=app/ponto/turnos.py:312, testemunha=app/ponto/services/fechamento.py:410, RED=app/ponto/tests/test_ramo2_heranca_vao.py:834,855, quem-mais-le=fechamento e PDF, juizes novos=0, padrao=celula soberana
```

## 03/12 18:47 · sessao 5bab4eb2b774 · TELA-VOLTA-AO-CONTEXTO · leitura · origem=Code

| # | Falha | Causa e classe | Cura mínima na obra |
|---|---|---|---|
| 1 | `test_e3_r3_c14_sem_banco` — raiz e swap | **DA OBRA.** A base tinha `<div data-calendario-raiz>`. A obra acrescentou `data-volta-filtros` à raiz, e o teste compara o dicionário inteiro de atributos. Os seis links ainda miram `closest [data-calendario-raiz]` com `outerHTML`. `app/templates/colaboradores/calendario_partial.html:39`, `:43`, `:60`; `app/chamados/tests/test_e3_r3_c14_sem_banco.py:93` | Restaurar a raiz com seu único atributo e pôr `data-volta-filtros` num contêiner interno que envolva os formulários, inclusive o de lote. Assim o `form.closest(...)` encontra o recorte dentro do fragmento substituído. `app/templates/core/_posicao_volta.html:63`; `app/templates/colaboradores/calendario_partial.html:67` |
| 2 | `test_medida_turno_do_par` — linhas congeladas | **DERIVADO da obra.** O censo em memória encontrou zero divergências na base e uma no HEAD. A mesma expressão B1 de `regularizar_retorno` passou de `3415` para `3414` após as edições acima dela. O registro ainda guarda `[3415]`. `app/ponto/views.py:2750`, `:3414`; `app/core/tests/test_medida_turno_do_par.py:346`, `:567` | Medir de novo na árvore final e registrar a linha observada em `LINHAS_REGISTRADAS` no mesmo commit. Na cópia atual, o valor é `[3414]`. Preservar a assertiva e os critérios da catraca. `app/core/medida_turno_do_par.py:448`; `app/core/tests/test_medida_turno_do_par.py:25`, `:566` |
| 3 | `test_ui_painel_mostra_o_app` — memória | **DA OBRA.** A abertura comum tinha três argumentos na base. A obra passou um quarto argumento condicional, e a chamada literal procurada pelo teste deixou de existir no parcial compartilhado. `app/templates/core/_drawer_generico.html:92`, `:108`; `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:122` | Em `abrirPainelColab`, restaurar a chamada de três argumentos no caminho comum. Só no retorno ao calendário, usar o quarto argumento para abrir `espelho` depois que o conteúdo do drawer for inserido e processado. `app/templates/core/_drawer_generico.html:25`, `:33`, `:93`, `:108` |
| 4 | `test_ui_painel_mostra_o_app_orm` — `base.html` | **DA OBRA.** A casca inclui o drawer e o HTML do anexo falha na busca da chamada literal. A rota e a presença do drawer são verificadas antes dessa assertiva. `app/templates/base.html:399`; `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:203`, `:209` | Aplicar a cura da linha 3 no parcial compartilhado. `app/templates/core/_drawer_generico.html:108` |
| 5 | `test_ui_painel_mostra_o_app_orm` — `base_app.html` | **DA OBRA.** O segundo subteste renderiza a outra casca, que inclui o mesmo parcial e entrega a mesma chamada de quatro argumentos. `app/templates/base_app.html:154`; `app/templates/core/_drawer_generico.html:108`; `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:205` | A mesma alteração do parcial atende esta casca. `app/templates/base_app.html:154`; `app/templates/core/_drawer_generico.html:108` |
| 6 | `test_selo_diagrama_do_codigo` — commitado bate com o código | **DERIVADO da obra.** A mensagem da assertiva cita o `.mmd`, mas o gerador aponta `MAPA.md`. A obra ampliou o censo de portas de escrita, cujos totais o mapa publica. Um caso confirmado em memória é `agenda_bloco_deletar`, que passou a ser contado. O `.mmd` bateu na comparação em memória. Os novos totais do mapa estão [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:44`; `app/core/portas_da_tela.py:55`, `:139`; `app/colaboradores/urls.py:21`; `app/colaboradores/views.py:2391`; `app/docs/MAPA.md:236`; `app/core/management/commands/gerar_diagrama.py:921` | Rodar o gerador existente `python3 bin/gerar_diagrama.py` na árvore final de construção e conferir com `--check`. O gerador atualiza os dois artefatos. `bin/gerar_diagrama.py:9`, `:15`; `app/core/management/commands/gerar_diagrama.py:921`, `:932` |
| 7 | `test_selo_diagrama_do_codigo` — aresta extra | **DERIVADO**, pela mesma divergência do mapa. A falha reportada é na segunda checagem, depois de o `finally` restaurar o `.mmd`. Essa checagem também compara `MAPA.md`. `app/core/tests/test_selo_diagrama_do_codigo.py:88`, `:94`, `:98`; `app/core/management/commands/gerar_diagrama.py:923` | A mesma regeneração da linha 6 recompõe o estado que a segunda checagem exige. `app/core/management/commands/gerar_diagrama.py:920`, `:932` |
| 8 | `test_ui_cal_competencia` — template deriva a janela | **DA OBRA.** O novo atributo usa `\|date:` para serializar duas datas já calculadas. É esse filtro que a guarda literal rejeita. O serviço já entrega as datas e consulta o juiz da competência. `app/templates/colaboradores/calendario_partial.html:39`; `app/colaboradores/tests/test_ui_cal_competencia.py:147`, `:158`; `app/colaboradores/services/calendario.py:204`, `:849` | Montar no serviço a query de retorno com `colab`, `mes`, `ano`, `modo`, `dia` quando aplicável e os limites resolvidos em ISO. Renderizar o valor pronto no contêiner da linha 1, usando a janela e o `agora` já recebidos pelo serviço. `app/colaboradores/services/calendario.py:188`, `:209`, `:849`; `app/colaboradores/views.py:2014`, `:2038` |

**Ordem de construção — sim, recompor primeiro.** A ponta da `main` e as mudanças nela após `7fdaec9a3` ficaram **[nao verificado]**. A comparação das duas cópias identificadas sustenta cinco falhas **DA OBRA** e três **DERIVADAS**. Reaplicar os mesmos trechos com as mesmas guardas reproduziria as cinco falhas da obra. As linhas e o mapa da árvore recomposta dependem do código integrado. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:95`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:211`, `app/colaboradores/tests/test_ui_cal_competencia.py:158`, `app/core/tests/test_medida_turno_do_par.py:567`, `app/core/management/commands/gerar_diagrama.py:920`

1. Recompor sobre a `main` de destino e aplicar as curas do calendário e do drawer compartilhado. `app/templates/colaboradores/calendario_partial.html:39`, `app/templates/core/_drawer_generico.html:108`
2. Com o código final, medir a catraca e regenerar o mapa e o diagrama. Registrar os derivados no mesmo commit das mudanças que os geraram. `app/core/tests/test_medida_turno_do_par.py:25`, `app/core/management/commands/gerar_diagrama.py:861`
3. Rodar os oito casos e depois a inteira na árvore de construção. O teste da aresta grava e restaura o `.mmd`, portanto essa execução fica para a árvore gravável. O resultado pós-cura está **[nao verificado]**. `app/core/tests/test_selo_diagrama_do_codigo.py:88`

## 03/12 18:47 · sessao 9c382744472b · RAMO2-HERANCA-VAO · construtor · origem=Code

Acrescentei dois testes RED. O diff ficou restrito a [app/ponto/tests/test_ramo2_heranca_vao.py:834](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/tests/test_ramo2_heranca_vao.py:834). [nao verificado]

- **`MUT_E1_JANELA`** troca `a.dia_turno in _dias_da_fatia` pelo intervalo civil inclusivo. A célula de 21/11 atribui o dia a outro vínculo, embora ele esteja entre os dias 20 e 22 da primeira fatia. O mutante conta duas vezes a saída órfã da madrugada de 22/11 que o pareador atribui a 21/11. O teste exige uma ocorrência. `app/ponto/services/fechamento.py:278–307`, `:326–328`, `:410` e `app/ponto/tests/test_ramo2_heranca_vao.py:834–855`.
- **`MUT_E1_DIA_CIVIL`** troca `t.data_turno` por `_tz.localtime(e_ts).date()` na entrada sem saída. O pareador atribui a batida de 21/11 às 03h ao plantão de 20/11. O mutante tira a anomalia da competência 11 e a lança na 12. O teste verifica as duas competências. `app/ponto/adaptador_motor.py:53–58` e `app/ponto/tests/test_ramo2_heranca_vao.py:857–871`.

Na sondagem em memória com substitutos para os imports do Django, os dois testes passaram na base atual e falharam por asserção com os módulos de `HEAD^`, com `MUT_E1_SEM_RECORTE` e com seus respectivos mutantes. A suíte oficial e a certificação pelo Code e pelo verificador seguem [nao verificado]. [nao verificado]

A entrega ficou na cópia de trabalho, conforme a vedação de `git commit` no brief. Mensagem preparada: [nao verificado]

```text
RAMO2-HERANCA-VAO espelho_c2: cobre anomalias no recorte da célula e na virada noturna

OBRA: RAMO2-HERANCA-VAO
LEI-AKITA: origem=app/ponto/turnos.py:312, testemunha=app/ponto/services/fechamento.py:410, RED=app/ponto/tests/test_ramo2_heranca_vao.py:834 e :857, padrao=celula soberana
```

## 03/12 18:46 · sessao 8ff08a694980 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**O formato demonstrado é mensal.** `antes.wrapper` recebe um `JSONDUMP` por competência, com `dados[ID]` contendo `empresa`, `fm` e `rubricas`. O campo `fm.minutos_abonados` é o total da competência. `compara.py` lê os `JSONDUMP` dos dois wrappers e calcula os deltas a partir de `fm` e `rubricas`. O lançador usa um script separado para `obra.wrapper`. A presença de campos extras nesse wrapper é [nao verificado]. `abono_diff22_dump.py:92-117`, `compara.py:12-33,40-66,69-79`, `lanca_sombra.sh:50-66`

**A dia_c7 usou outra entrada.** `diagnostico.py` abre quatro JSONs avulsos de 11 e 12 e lê `registro["minutos_abonados"]`. A diff_frota22 compara dois wrappers de 10, 11 e 12 e lê `item["fm"]["minutos_abonados"]`. O relato da `DIFF-FROTA` registra mudanças em saída antecipada e atraso, com zero nos demais campos. Isso é compatível com `pares_dumps=0`. A origem exata dos quatro arquivos montados e seus valores são [nao verificado]. `diagnostico.py:62-109`, `compara.py:8-9,40-58,69-79`, `lanca_sombra.sh:50-66`, `app/docs/RELATO.md:202,1106`

**A referência mensal fecha em 34 pares e −8.167,66 minutos a duas casas.** São 14 pares em 10/2026, 17 em 11/2026 e 3 em 12/2026. A soma textual é `-8167.65999999999997`. A conciliação por dia é [nao verificado]. `comparacao_diff22.txt:1-45`

### Bloco para o `r.md`

Falta `dados[ID]["minutos_abonados_por_dia"]`, um mapa de data ISO para minutos em cada lado. O patch abaixo substitui `dump()` em `logs/sombra/abono_diff22_dump.py`. Ele usa a mesma grade e a mesma função que a FM usa, relê a grade no mesmo snapshot da competência e confere a soma antes de emitir o JSON. `null` indica FM sem resposta e `{}` indica mapa vazio. A execução na sombra e o ponto de integração em `abono_diff22_obra.py` são [nao verificado]. `abono_diff22_dump.py:70-72,92-122`, `app/folha/export.py:329-338`, `app/ponto/services/dia_pago.py:421-437`, `app/ponto/services/fechamento.py:1134-1135,1181-1183,1208-1220`, `lanca_sombra.sh:57-66`

```python
def dump():
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    guarda()
    campos = sorted(set(CAMPOS) - {"mes", "ano"})
    for mes in MESES:
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )
            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                fechamentos = recalcular_fechamento_mes(
                    mes, ANO, somente_leitura=True, retornar_objeto=True, propagar_falha=True,
                )
                dados = {}
                mapas = {}
                for cid, fech in fechamentos.items():
                    empresa = fech.colaborador.empresa
                    if empresa.pk not in mapas:
                        mapas[empresa.pk] = _rubricas_map(empresa)

                    por_dia = None
                    if fech.minutos_abonados is not None:
                        abono, _, _ = por_dia_da_grade(grade_do_fechamento(fech))
                        if sum(abono.values()) != fech.minutos_abonados:
                            raise ValueError(
                                f"abono diario diverge da FM empresa={empresa.pk} "
                                f"colab={cid} comp={mes:02d}/{ANO}"
                            )
                        por_dia = {dia.isoformat(): valor for dia, valor in abono.items()}

                    dados[str(cid)] = {
                        "empresa": empresa.pk,
                        "fm": {campo: getattr(fech, campo) for campo in campos},
                        "rubricas": rubricas(fech, empresa, mapas[empresa.pk]),
                        "minutos_abonados_por_dia": por_dia,
                    }
        print("JSONDUMP " + json.dumps({
            "banco": "sombra", "schema": "juliani", "ano": ANO, "mes": mes,
            "campos": campos, "colabs": len(dados), "dados": dados,
        }, sort_keys=True, default=str, allow_nan=False), flush=True)
    print("ABONO_DUMP_OK", flush=True)
```

## 03/12 18:38 · sessao 9db96cae2478 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| item | sítio | prova |
|---|---|---|
| 1. Cadeia dos 34 pares | `logs/ABONO-X-SAIDA-ANTECIPADA/` | O relato registra `diff_roteiro/r.rc` (14:54) → `diff_frota22/r.rc` (15:14), com `comparacao.txt` de 45 linhas → `diff_frota22_tri/r.rc` (15:21), com 34 mudanças em `fm.minutos_abonados` e soma de −8.167,66 min. [RELATO.md:256](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:256) · [RELATO.md:248](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:248) · [RELATO.md:237](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:237) |
| 1. Entradas efetivas e metadados | `diff_roteiro/`, `diff_frota22/`, `diff_frota22_tri/` | O `find` retornou `No such file or directory` nos três diretórios. Caminhos dos arquivos efetivamente lidos, tamanhos em bytes e `mtime` [nao verificado]. |
| 2(a). Contagem por campo | `DIFF-FROTA/{antes_11,depois_11,antes_12,depois_12}.json` | Rodei o comando do anexo com `stderr` visível. Saída: `FileNotFoundError: [Errno 2] No such file or directory: 'logs/ABONO-X-SAIDA-ANTECIPADA/DIFF-FROTA/antes_11.json'`. Código de saída 1, `stdout` vazio. O `stat` retornou `No such file or directory` para os quatro caminhos. |
| 2(b) e 3(b). Contagem e reprodução | Entradas da `diff_frota22_tri` | Sem execução em (b). O `find` falhou nos diretórios da cadeia e o relato registra o total histórico. Contagem por campo e reprodução dos 34 pares [nao verificado]. [RELATO.md:237](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:237) |
| 3(a). Divergência publicada | `DIFF-FROTA` de 26/11 e `diff_frota22_tri` | Segundo `r_dia_c8.md`, item 1, o DIFF de 26/11 publicou zero mudanças em `minutos_abonados` para 11 e 12, com mudanças em atraso e saída antecipada. A cadeia dos 34 também registra atividade na competência 10. Identidade das entradas, igualdade integral dos dumps e causa da divergência [nao verificado]. [RELATO.md:1102](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:1102) · [RELATO.md:248](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:248) |

CAUSA: outra ([nao verificado] para a divergência histórica; entradas indisponíveis para reprodução) | prova: app/docs/RELATO.md:237,248,1102 e saídas de `find` e `stat` acima

## 03/12 18:38 · sessao 41cde8bb0eb2 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Entreguei a cura e o relato em [r.md](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:1).

- **Caso 3.** O `DoesNotExist` vinha da fixture: a ata já tinha sido relavrada, mas a folga sem batidas podia deixar apenas a linha de ajuste da competência. O teste agora usa um dia batido, mantém a consulta estrita por `DiaPago` e verifica que a ata muda antes do recálculo. [Causa e correção](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:3) [nao verificado]
- **Caso 8.** O Plano individual e em lote mostra quem editou, quando e o que muda. O aceite do DIFF habilita a edição pela porta existente, com trilha L-007 e Pauta DP quando o cálculo muda. [Resumo do diff](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:9)
- **Verificação.** A tentativa de RED anterior à implementação e a rodada das quatro suítes pararam antes da coleta por falta de `django.core`. As sondas em memória reproduziram o efeito dos dois mutantes. RED, GREEN e morte dos mutantes no Django **[nao verificado]**. [Execuções e mutantes](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:16)

LEI-AKITA: origem=escala/folgas.py:416 e ponto/portas/celula.py:586, testemunha=ESPELHO-ONLINE-0312-1810 item 3 (literal do brief) + docs/CORTES.md:658 + docs/LEIS.md:65, RED=escala/tests/test_folga_alcanca_o_dia.py:323 e escala/tests/test_folga_alcanca_o_dia.py:348, quem-mais-le=toggle e lote em escala/views_plano_folgas.py:159 e escala/views_plano_folgas.py:227, diálogo em templates/escala/plano_folgas.html:158, declaração em ponto/services/declarar_dia.py:191, feriado em ponto/views.py:3636 e troca em ponto/portas/celula.py:754, juizes novos=0, padrao=Single Writer Principle (docs/GLOSSARIO.md:12)

## 03/12 18:36 · sessao 303169643623 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| item | sítio | prova |
|---|---|---|
| 1. Origem dos 34 pares e de −8167,66 min | `app/docs/RELATO.md:232,243,251` · `dia_c7/diagnostico.py:16–23` | A referência vem da triagem `diff_frota22_tri`. O RELATO registra 34 mudanças em `fm.minutos_abonados`, somando −8167,66 min, com −307 min para o colab 42 em 11/2026. A cadeia registrada é `diff_roteiro/r.rc` → `diff_frota22/r.rc` e `comparacao.txt` de 45 linhas → `diff_frota22_tri/r.rc`. O comando literal e os JSON de entrada dessa rodada estão [nao verificado]. A rodada inclui a comp. 10, mas a divisão dos 34 por competência está [nao verificado]. |
| 1. Medida do `DIFF.md` anexado | `DIFF.md`, trechos “ANTES”, tabelas de 11 e 12 e “Prova sombra / nada gravado” · `app/docs/RELATO.md:1097` | A medida de 26/11 rodou `recalcular_fechamento_mes(mes, 2026, empresa_id=e, somente_leitura=True)` na sombra, para as empresas 2, 3 e 4, em `transaction.atomic()` com rollback. O anexo identifica `bin/sombra.sh --rodar` como executor. O nome do script passado ao comando está [nao verificado]. O conjunto informado é `DIFF-FROTA/{antes_11,depois_11,antes_12,depois_12}.json`, com resumo em `DIFF.md` e evidência de parciais em `evidencia_parciais.out`. As duas tabelas publicam zero mudanças em `minutos_abonados`. Os movimentos publicados são em atraso e saída antecipada. |
| 2. Chave, campo e filtro | `dia_c7/diagnostico.py:62–126` | O leitor percorre `dump["dados"]`. Monta `(empresa, colab_id, ano, mes)` com o ID na chave JSON e os demais valores no registro, validando a competência contra o topo. Lê `registro["minutos_abonados"]` como `Decimal` ou `None`. Conta só chaves comuns com dois valores numéricos diferentes e soma `obra − antes`. Iguais são pulados. Chaves exclusivas e transições com `null` têm contadores próprios. |
| 3. Causa e alcance | `dia_c7/sonda.err:1–3` · `dia_c7/diagnostico.py:91–126,149–159` · `dia_c7/lanca_sombra.sh:24–31,38–43,72–75` | A sonda publicou zero nas duas competências, sem chaves exclusivas nem transições com `null`. Portanto, o campo lido coincidiu para cada chave dos arquivos que ela abriu. Um campo ausente em registro lido interromperia o acesso direto da linha 91. A divergência está na referência usada pelo diagnóstico: ele aplicou o total da `diff_frota22_tri` à leitura de quatro entradas configuráveis. A identidade histórica dessas entradas com os quatro arquivos de 26/11 está [nao verificado]. O hash do FM publicado no `DIFF.md`, trecho “Prova sombra / nada gravado”, cobre sete colunas e deixa `minutos_abonados` fora. A igualdade integral dos quatro dumps e do estado do FM está [nao verificado]. |
| 4. Como interpretar a contagem | Comando abaixo · `dia_c7/diagnostico.py:96–131` · `DIFF.md`, tabelas de 11 e 12 | `minutos_abonados` com `sem_campo=0`, `transicoes_null=0`, `mudam=0` e zero chaves exclusivas reproduz o zero nos arquivos testados. Se atraso ou saída tiver `mudam>0`, há registros diferentes nesses mesmos pares de dumps. Se `minutos_abonados` tiver `mudam>0`, esses arquivos produzem deltas e a reprodução diverge da sonda. `sem_campo>0` identifica campo ausente, `transicoes_null>0` identifica mudança excluída do delta numérico e chaves exclusivas indicam universos diferentes. Erro de leitura ou formato deixa a competência sem resultado [nao verificado]. Execute também com os quatro caminhos efetivos de `TRI_C6_*`, se recuperados, na mesma ordem. |

```bash
d=logs/ABONO-X-SAIDA-ANTECIPADA/DIFF-FROTA
setsid --wait python3 -I -B -c '
import json
import sys
from decimal import Decimal

def objeto(pares):
    resultado = dict(pares)
    assert len(resultado) == len(pares)
    return resultado

def ler(caminho, mes):
    with open(caminho, encoding="utf-8") as arquivo:
        dump = json.load(arquivo, parse_float=Decimal, object_pairs_hook=objeto)
    assert (dump["ano"], dump["mes"]) == (2026, mes)
    foto = {}
    for cid, registro in dump["dados"].items():
        assert cid.isascii() and cid.isdecimal()
        chave = (registro["empresa"], int(cid), registro["ano"], registro["mes"])
        assert chave[0] > 0 and chave[1] > 0
        assert chave[2:] == (2026, mes) and chave not in foto
        foto[chave] = registro
    return foto

for mes, a, b in ((11, *sys.argv[1:3]), (12, *sys.argv[3:5])):
    antes, depois = ler(a, mes), ler(b, mes)
    comuns = antes.keys() & depois.keys()
    print(mes, "comuns", len(comuns),
          "so_antes", len(antes.keys() - depois.keys()),
          "so_depois", len(depois.keys() - antes.keys()))
    for campo in ("minutos_abonados", "horas_atraso", "horas_saida_antecipada"):
        ausentes = sum(campo not in r for foto in (antes, depois) for r in foto.values())
        pares = [(antes[k][campo], depois[k][campo]) for k in comuns
                 if campo in antes[k] and campo in depois[k]]
        nulos = sum((x is None) != (y is None) for x, y in pares)
        mudam = sum(Decimal(str(x)) != Decimal(str(y)) for x, y in pares
                    if x is not None and y is not None)
        print(mes, campo, "sem_campo", ausentes, "transicoes_null", nulos, "mudam", mudam)
' "$d/antes_11.json" "$d/depois_11.json" "$d/antes_12.json" "$d/depois_12.json" 2>/dev/null
```

HIPOTESE: c | prova: app/docs/RELATO.md:232,1097 e dia_c7/diagnostico.py:16–23,96–126

## 03/12 18:32 · sessao ee0320d557d2 · E4C-F5-82-FALTA · construtor · origem=Code

Escrevi o [teste c24](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82_falta.py:11). Ele exige que a guarda recuse a correção quando a disputa eleita, relida sob a trava, já atingiu o limite e `self` ainda tem o contador antigo. [nao verificado]

A sonda em memória passou com `eleita`, falhou na asserção de negócio com `MUT_C23_SELF_NA_ELEITA` e passou após a retirada do mutante. A execução dos quatro módulos parou com `ModuleNotFoundError: No module named 'django.core'`. O resultado da suíte e da trava no banco fica [não verificado]. [Saídas e veredito em r.md](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:7) [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:2495, testemunha=DisputaSupervisao.permite_correcao_no_cartao na eleita (app/chamados/models.py:2468), RED=test_RED_c24_disponibilidade_rele_a_eleita_sob_a_trava (app/chamados/tests/test_e4c_f5_82_falta.py:11), quem-mais-le=D1 antes e sob a trava (app/chamados/models.py:2547 e app/chamados/models.py:2569) + cartão Web (app/chamados/services/fio.py:526 e app/templates/chamados/partials/_card_atendimento.html:199) + API v2 (app/api/views.py:1164), juizes novos=0, padrao=fonte unica

## 03/12 18:31 · sessao e583eff0ba8e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

O [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:1) contém o caso, as duas saídas do teste e a linha LEI-AKITA. [nao verificado]

O teste novo passou com o código atual (`rc=0`). Com `MUT_C9_SEM_FILTRO_MOTIVO`, falhou (`rc=1`) porque `espelho_nunca_bateu` recebeu `(41, 42)` onde esperava `()`. O controle de cobrança indevida passou nas duas execuções. O export foi restaurado byte a byte. (`app/ponto/tests/test_os6_lastro_sem_banco.py:49`, `app/folha/export.py:1412`, `app/r.md:9`)

O módulo sem banco passou com 3 testes. Os dois módulos de folha pararam na importação de `django.contrib` e `freezegun`, respectivamente. Seus testes ficam [nao verificado]. (`app/r.md:53`)

## 03/12 18:28 · sessao ae489538c8f6 · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c10 restaurou [fecho_runtime.py](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/fecho_runtime.py:146) à base `c4b20682b` e corrigiu os dois textos sobre a recusa exclusiva do gate de `disputa_supervisao`. [juizes.py](/home/ronald/wt-codex-fio-dup-143112/app/chamados/juizes.py:2717) · [JUIZES.md](/home/ronald/wt-codex-fio-dup-143112/app/docs/JUIZES.md:113)

**LEI-AKITA** — origem=`app/ponto/services/cartorio.py:1706/1722` e gate=`app/chamados/models.py:742`, quem-mais-le=`app/chamados/models.py:745`, `app/ponto/supra_juiz.py:588`, `app/chamados/juizes.py:2729` e os chamadores de `transicionar_com_pauta` no censo abaixo, padrao=juiz unico (`app/docs/GLOSSARIO.md:12`).

| Item | Sítio | Prova | rc |
|---|---|---|---|
| 1 | `app/chamados/services/fecho_runtime.py:146` | Antes da restauração, `git grep -w condicao_do_ato` encontrou apenas a implementação; os sítios alterados do cartório passavam `ato=` em `app/ponto/services/cartorio.py:1706/1722`. Depois da restauração, `git diff c4b20682b -- app/chamados/services/fecho_runtime.py` ficou vazio. | 0 |
| 2 | `app/chamados/juizes.py:2717/2729` | A comparação por AST mostrou alteração apenas na docstring. O filtro está em `:2729`; a categoria e a escrita do motivo estão em `app/chamados/models.py:742/757`. | 0 |
| 3 | `app/docs/JUIZES.md:113` | O texto registra que os dois fechos passam por `reconciliar` e que a recusa na trilha e no fio vem do gate de `disputa_supervisao`. `app/ponto/services/cartorio.py:1706/1722`, `app/chamados/models.py:742/749/757/764`. | 0 |
| 4 | `app/ponto/services/cartorio.py:1706/1722` | LEI-AKITA e censo de 55 chamadas no código de aplicação, em 33 arquivos, listados abaixo. | 0 |
| `py_compile` | `app/chamados/juizes.py:2717`, `app/chamados/services/fecho_runtime.py:146` | Compilação dos dois arquivos Python editados com a escrita de bytecode interceptada. | 0 |
| Ruff | `app/chamados/juizes.py:2717`, `app/chamados/services/fecho_runtime.py:146` | Os dois arquivos passaram com o Ruff 0.17.4 disponível no cache. A versão fixada em `app/requirements.txt:34` ficou [nao verificado]. | 0 |
| `chamados.tests.test_e4b_c12_selo` | `app/chamados/tests/test_e4b_c12_selo.py:21` | 11 testes passaram. | 0 |
| `chamados.tests.test_e4b_c12_base_sitio_mudou` | `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19` | 5 testes passaram. | 0 |
| `chamados.tests.test_laco_hx_x_bug31` | `app/chamados/tests/test_laco_hx_x_bug31.py:24/45` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_fechar3_troca_escala_gate` | `app/ponto/tests/test_fechar3_troca_escala_gate.py:16/30` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `chamados.tests.test_o168_fechadores_fora_do_gate` | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:22/169/189` | A tentativa nativa parou na importação de `django.conf`. Os 9 testes passaram com `unittest.TestCase` e `FORA_DE_PIPELINE` lido por AST. | 1 nativo, 0 por AST |
| `chamados.tests.test_fio_disputa_resolvido` | `app/chamados/tests/test_fio_disputa_resolvido.py:1/22` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_selo_chokepoint_escrita` | `app/ponto/tests/test_selo_chokepoint_escrita.py:61/322` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_os6_turno_aberto_saida` | `app/ponto/tests/test_os6_turno_aberto_saida.py:90` | 8 testes passaram. | 0 |
| RED em memória | `app/chamados/tests/test_os6_relogio_memoria.py:452/493` | O módulo passou com 16 testes. `MUT_pula_guarda_do_pai`, aplicado em memória, fez a asserção de `:493` falhar nos subtestes de origem e destino. | 0 sem mutação, 1 com mutação |

Os RED da c9 e da c7 foram preservados. Os quatro mutantes abaixo têm âncoras únicas e sintaxe válida na cópia. A execução ORM desses mutantes nesta volta fica [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:463/477/495/528`, `app/chamados/tests/test_laco_hx_x_bug31.py:133`, `app/chamados/tests/test_os6_relogio_memoria.py:452`.

**Censo de `git grep -w transicionar_com_pauta`**

- `app/chamados/management/commands/` — `auditar_chamados_orfaos.py:68`, `smoke_chamados.py:135/148/164`.
- `app/chamados/` — `models.py:484`, `reconciliador.py:542/606`, `signals.py:45`.
- `app/chamados/services/` — `acoes_chamado.py:71/110/155/229/241/286/325`, `adesao.py:116/151`, `competencia_trancada.py:209`, `feriado_reavaliar.py:48`, `fio.py:888`, `limbo_folgas.py:102/284/287`, `materializacao.py:1175/1387`, `regularizacao_ext.py:206`, `silencio_ausencia.py:102`.
- `app/colaboradores/` — `services/desligamento.py:187`, `services/feriado_do_posto.py:354`, `services/pos_vinculo.py:43`, `services/vinculo.py:406`, `views.py:2145`.
- `app/escala/management/commands/fechar_avisos_regua_na_lista.py:48`.
- `app/ponto/management/commands/` — `curar_residuo_bug115.py:155`, `detectar_ausencias.py:159/826/837/849`, `detectar_intervalo_ausente.py:139`, `fechar_chamados_meio_periodo.py:110`, `fechar_chamados_vinculo_na_lista.py:58`.
- `app/ponto/services/` — `ausencia.py:841`, `cartorio.py:1034/1587/1605/1626/1706/1722`, `cluster_espurio.py:190`, `cobertura.py:123/319`, `entrada_sincronizada.py:32`, `lastro.py:402`, `triagem_batida.py:598`, `veredito_celula.py:208`.

```json
[
  {
    "nome": "MUT_guarda_em_x",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "                    if transicionar_com_pauta(\n                            x, 'resolvido', None, ato=x.reconciliar):",
    "depois": "                    from ponto.supra_juiz import pode_executar_csf\n                    if pode_executar_csf(x) and transicionar_com_pauta(\n                            x, 'resolvido', None, ato=x.reconciliar):",
    "deve_cair": ["app/ponto/tests/test_fechar3_troca_escala_gate.py:463"]
  },
  {
    "nome": "MUT_guarda_em_y",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "                        _out_dup = [y for y in vivos\n                                    if y is not x and y.status_local in VIVOS\n                                    and y.modulo_origem in CALADOS_POR_ISENCAO\n                                    # a MESMA isencao do laco, pelo MESMO predicado (achado 2 do verificador Codex)\n                                    and not _tem_resposta_do_colab(y.perguntas_que_resolvem.all())\n                                    and transicionar_com_pauta(\n                                        y, 'resolvido', None, ato=y.reconciliar)]",
    "depois": "                        from ponto.supra_juiz import pode_executar_csf\n                        _out_dup = [y for y in vivos\n                                    if y is not x and y.status_local in VIVOS\n                                    and y.modulo_origem in CALADOS_POR_ISENCAO\n                                    # a MESMA isencao do laco, pelo MESMO predicado (achado 2 do verificador Codex)\n                                    and not _tem_resposta_do_colab(y.perguntas_que_resolvem.all())\n                                    and pode_executar_csf(y)\n                                    and transicionar_com_pauta(\n                                        y, 'resolvido', None, ato=y.reconciliar)]",
    "deve_cair": ["app/ponto/tests/test_fechar3_troca_escala_gate.py:477"]
  },
  {
    "nome": "MUT_gate_sem_categoria",
    "arquivo": "app/chamados/models.py",
    "antes": "        if not self.pk or self.categoria != 'disputa_supervisao':\n            return True\n        from ponto.supra_juiz import perguntas_que_seguram_csf",
    "depois": "        if not self.pk:\n            return True\n        from ponto.supra_juiz import perguntas_que_seguram_csf",
    "deve_cair": [
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:463",
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:477"
    ]
  },
  {
    "nome": "MUT_pula_guarda_do_pai",
    "arquivo": "app/chamados/models.py",
    "antes": "        if not self._gate_conversa_do_pai(registrar=registrar, perguntas=perguntas, **corte):\n            self._f1_ancoradas = None\n            return None     # a trilha do DEDUP pendente cai com a recusa: o chamado nao fechou\n",
    "depois": "",
    "deve_cair": [
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:495",
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:528",
      "app/chamados/tests/test_laco_hx_x_bug31.py:133",
      "app/chamados/tests/test_os6_relogio_memoria.py:452"
    ]
  }
]
```

## 03/12 18:26 · sessao feb5e1190289 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Implementei a rota c6. Vermelho comprovado sai com `rc 1` sem repetir. Só o smoke Chromium da pista3 refaz uma vez na pista 2. Pedido sem id e infra de pouso após recibo final tentam a outra pista elegível antes da VM. A coleta fica no host do aceite, e a saída do certificador passa inteira. [bin/suite.sh](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/suite.sh:635) · [classificação do resultado](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/suite.sh:790) [nao verificado]

Os três selos pedidos saíram com **rc 0** na cópia: `test_suite_sh.sh`, `test_suite_pista_c16.sh` e `test_suite_pouso_na_pista.sh`. [Execuções](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:92)

O `r.md` traz a LEI-AKITA, as saídas exatas e os mutantes. Eles preservam o rc remoto, repetem vermelho real, desativam a repetição do Chromium, pulam a outra pista em infra, mandam o pedido sem id direto à VM, cortam a saída do juiz ou removem o host do aceite. O aceite com host e a repetição do Chromium já passavam isoladamente em `711894cda`. As linhas do c5 são [nao verificado]. [Casos para o opus](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:7) · [RED dos selos](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:85)

O selo fechado fica para o opus. `cheia/sem_prova` e `cheia/esgota_log` ainda esperam `rc 71`. Com os dublês, ambos concluíram na pista3 com `rc 0`. A execução integral do selo fechado é [nao verificado]. [Selo fechado](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:100)

## 03/12 18:25 · sessao c568118092c7 · RAMO2-HERANCA-VAO · construtor · origem=Code

O fechamento agora conta as anomalias pelo dia atribuído pelo pareador, dentro dos dias cobertos por cada fatia. Com corte 21, uma anomalia julgada em 20/11 pertence à competência 11. O corte da empresa e o dia julgado no caso de produção estão [não verificado]. [fechamento.py:405](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:405) · [teste sintético](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/tests/test_ramo2_heranca_vao.py:796) [nao verificado]

O teste passou com a cura e falhou por asserção nas duas bases. Os três mutantes também falharam em memória com substitutos do Django. [RED-CERTO](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/r.md:42) [nao verificado]

- Remover o filtro da fatia fez a competência 12 contar anomalias da borda. [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:410)
- Trocar o filtro da fatia pela janela inteira duplicou uma anomalia entre duas fatias. [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:410)
- Trocar `t.data_turno` pela data civil da saída deslocou a anomalia noturna da competência 11 para a 12. [adaptador_motor.py:48](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/adaptador_motor.py:48)

A cura está na árvore de trabalho sobre `6e8c40463`. A proibição inicial de `git commit` prevaleceu. O `r.md` reúne a mensagem com `LEI-AKITA`, o dono de crédito parcial, o comando de leitura da 09 e a matriz RED. Hashes da 09, execução na pista e certificação pelo Code e pelo opus seguem [não verificado]. [r.md](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/r.md:1)

## 03/12 18:24 · sessao 3091fc0d11fa · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei o delta nos quatro arquivos da cópia. O calendário preserva a projeção temporal de C6 da main, vincula as sobras por ocorrência e consulta `dia_aberto_descontada_a_sobra`. [calendario.py:519](/home/ronald/wt-codex-razao-da-sobra-181451/app/colaboradores/services/calendario.py:519)

O censo AST confirmou 137 asserções no módulo do dublê e sete deslocamentos B1. A leitura estática encontrou `classificar_orfas` apenas na lápide e no teste de remoção. [r.md:8](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:8) [nao verificado]

A entrega ficou no diff local, sem commit, conforme a regra inicial. O relatório inclui a linha `LEI-AKITA` e os mutantes por teste, com arquivo, linha e troca. A execução da suíte e dos mutantes fica com a sessão. Certificação e efeito em produção [nao verificado]. [r.md:14](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:14) [nao verificado]

## 03/12 18:13 · sessao 292e52d5eaf8 · RAZAO-DA-SOBRA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 18:10 · sessao 706c1cac02f9 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

`PARES_ESPERADOS` vale **34**. É uma constante escrita no anexo `diagnostico.py:19`. O relato de `diff_frota22_tri` registra 34 mudanças em `fm.minutos_abonados`, somando −8.167,66 minutos. O relato que aponta para `DIFF-FROTA/DIFF.md` descreve mudanças em saída antecipada e atraso nas competências 11 e 12. A correspondência entre os quatro JSONs montados e o universo dos 34 pares está [nao verificado]. [app/docs/RELATO.md:198](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/docs/RELATO.md:198) [app/docs/RELATO.md:1063](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/docs/RELATO.md:1063)

| Medida pedida | Resultado |
|---|---|
| Pares com delta em 11/2026 | [nao verificado] |
| Pares com delta em 12/2026 | [nao verificado] |
| Total de pares com delta nos dumps | [nao verificado] |
| IDs no DIFF fora dos deltas dos dumps | [nao verificado] |
| IDs nos deltas dos dumps fora do DIFF | [nao verificado] |

Os quatro JSONs e a lista integral dos 34 pares ficaram indisponíveis na cópia. A mensagem fornecida indica que a guarda de contagem disparou, com o número observado [nao verificado]. `sonda.err:1` (anexo), `lanca_sombra.sh:24–31` (anexo).

O texto completo abaixo preserva o JSON de `antes` para `obra` e publica `CONTAGENS` e `DIFERENCAS` antes do veredito. `CHAVES_DIFF` fica em `None` até haver a lista integral de chaves do DIFF. O lançador fornecido aponta para `dia_c6` na linha 11. Para executar o texto no destino pedido, o lançador de `dia_c7` precisa apontar `sonda` para `dia_c7`. Execução na sombra [nao verificado]. `lanca_sombra.sh:11,71–94` (anexo), `diagnostico.py:23,129,380` (texto abaixo).

```python
import io
import json
import logging
import os
import sys
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from hashlib import sha256
from zoneinfo import ZoneInfo

INCERTO = "[nao verificado]"
ZERO = Decimal("0")
CENTESIMO = Decimal("0.01")
PARES_ESPERADOS = 34  # Anexo diagnostico.py:19 e app/docs/RELATO.md:198.
TOTAL_DIFF = Decimal("-8167.66")  # app/docs/RELATO.md:198.
REFERENCIA = (4, 42, 2026, 11)  # Anexo diagnostico.py:18.
DELTA_REFERENCIA = Decimal("-307")  # app/docs/RELATO.md:198.

# Preencher somente com a lista integral do diff_frota22_tri.
# Cada chave tem a forma (empresa_id, colab_id, ano, mes).
CHAVES_DIFF = None


class Falha(RuntimeError):
    pass


def numero(valor):
    resultado = Decimal(str(valor))
    if not resultado.is_finite():
        raise Falha("minutos fora do dominio numerico")
    return resultado


def minutos(valor):
    return None if valor is None else format(numero(valor), "f")


def inteiro_fm(valor):
    if type(valor) is int:
        return valor
    if (
        isinstance(valor, Decimal)
        and valor.is_finite()
        and valor == valor.to_integral_value()
    ):
        return int(valor)
    raise Falha("valor nao inteiro na chave FM ou na competencia do dump")


def objeto_fm(pares):
    objeto = {}
    for chave, valor in pares:
        if chave in objeto:
            raise Falha("chave JSON repetida no dump FM")
        objeto[chave] = valor
    return objeto


def ler_dump_fm(caminho_11, caminho_12):
    foto = {}
    competencias = set()
    for mes_esperado, caminho in ((11, caminho_11), (12, caminho_12)):
        with open(caminho, encoding="utf-8") as arquivo:
            dump = json.load(arquivo, parse_float=Decimal, object_pairs_hook=objeto_fm)
        if not isinstance(dump, dict) or not isinstance(dump.get("dados"), dict):
            raise Falha("dump FM fora do formato esperado")

        ano_topo = inteiro_fm(dump["ano"])
        mes_topo = inteiro_fm(dump["mes"])
        if mes_topo != mes_esperado:
            raise Falha("mes do topo do dump FM diverge do mes esperado")
        date(ano_topo, mes_topo, 1)
        competencias.add((ano_topo, mes_topo))
        for colab_id, registro in dump["dados"].items():
            if not colab_id.isascii() or not colab_id.isdecimal():
                raise Falha("colab_id invalido no dump FM")
            if not isinstance(registro, dict):
                raise Falha("registro fora do formato esperado no dump FM")
            empresa = inteiro_fm(registro["empresa"])
            cid = int(colab_id)
            ano = inteiro_fm(registro["ano"])
            mes = inteiro_fm(registro["mes"])
            if (ano, mes) != (ano_topo, mes_topo):
                raise Falha("competencia do registro FM diverge do topo do dump")
            chave = empresa, cid, ano, mes
            if empresa <= 0 or cid <= 0 or chave in foto:
                raise Falha("chave FM invalida ou repetida")
            valor = registro["minutos_abonados"]
            foto[chave] = None if valor is None else numero(valor)
    return foto, competencias


def medir_dumps(contagens, diferencas):
    antes, comps_antes = ler_dump_fm("/fm-antes-11.json", "/fm-antes-12.json")
    obra, comps_obra = ler_dump_fm("/fm-obra-11.json", "/fm-obra-12.json")

    deltas = {}
    com_null = []
    for par in sorted(antes.keys() & obra.keys()):
        valor_antes, valor_obra = antes[par], obra[par]
        if valor_antes == valor_obra:
            continue
        if valor_antes is None or valor_obra is None:
            com_null.append(par)
            continue
        deltas[par] = valor_obra - valor_antes

    por_comp = Counter(par[2:] for par in deltas)
    contagens.update(
        pares_dumps=len(deltas),
        pares_dumps_por_competencia={
            f"{ano:04d}-{mes:02d}": por_comp[ano, mes]
            for ano, mes in sorted(comps_antes | comps_obra)
        },
        soma_delta_fm=minutos(sum(deltas.values(), ZERO)),
        delta_fm_id_42=minutos(deltas.get(REFERENCIA)),
    )
    diferencas.update(
        chaves_apenas_antes=sorted(antes.keys() - obra.keys()),
        chaves_apenas_obra=sorted(obra.keys() - antes.keys()),
        transicoes_com_null=com_null,
    )
    return deltas


def medir_diferencas(deltas, diferencas):
    if CHAVES_DIFF is None:
        return

    chaves = set()
    for chave in CHAVES_DIFF:
        empresa, cid, ano, mes = chave
        if any(type(valor) is not int or valor <= 0 for valor in chave):
            raise Falha("chave invalida na lista do DIFF")
        date(ano, mes, 1)
        chaves.add((empresa, cid, ano, mes))
    if len(chaves) != len(CHAVES_DIFF) or len(chaves) != PARES_ESPERADOS:
        raise Falha("lista do DIFF deve conter as 34 chaves distintas")

    diferencas.update(
        diff_fora_dos_dumps=sorted(chaves - deltas.keys()),
        dumps_fora_do_diff=sorted(deltas.keys() - chaves),
    )


def divergencia(deltas, diferencas):
    if diferencas["chaves_apenas_antes"] or diferencas["chaves_apenas_obra"]:
        return "universos dos dumps FM divergem"
    if diferencas["transicoes_com_null"]:
        return "delta FM envolve NULL e a regra do DIFF esta [nao verificado]"
    if len(deltas) != PARES_ESPERADOS:
        return "contagem de pares dos dumps diverge da referencia do DIFF"
    if deltas.get(REFERENCIA) != DELTA_REFERENCIA:
        return "delta FM do ID 42 em 11/2026 diverge da referencia"
    if sum(deltas.values(), ZERO).quantize(CENTESIMO) != TOTAL_DIFF:
        return "soma dos deltas dos dumps diverge da referencia do DIFF"
    if CHAVES_DIFF is not None and (
        diferencas["diff_fora_dos_dumps"] or diferencas["dumps_fora_do_diff"]
    ):
        return "conjuntos de pares dos dumps e do DIFF divergem"
    return None


def candidatos_relavra(fech, celulas, agora):
    from django.utils import timezone
    from escala.utils import montar_grade_prevista_periodo
    from folha.export import competencia_entregue
    from ponto.turnos import batidas_apuraveis

    colab = fech.colaborador
    hoje = timezone.localtime(agora).date()
    datas = sorted(dia for dia in celulas if dia < hoje)
    if not datas or competencia_entregue(colab.empresa_id, fech.mes, fech.ano):
        return set()

    d0, d1 = datas[0], datas[-1]
    ini = timezone.make_aware(datetime.combine(d0 - timedelta(days=1), time.min))
    fim = timezone.make_aware(datetime.combine(d1 + timedelta(days=3), time.min))
    batidas = list(batidas_apuraveis(colab, ini, fim - timedelta(microseconds=1)))
    ref = d1 + timedelta(days=1)
    grade = montar_grade_prevista_periodo(
        colab, batidas, dias=(d1 - d0).days + 2, ref=ref, agora=agora,
    )
    por_data = {
        ref - timedelta(days=i): dia
        for i, dia in enumerate(grade["dias"])
    }
    if not set(datas) <= por_data.keys():
        raise Falha("grade da jornada incompleta")
    return {
        dia for dia in datas
        if (por_data[dia].get("minutos_abonados") or 0) > 0
    }


def retrato_dia(dia, ata, abono, realizado_fm):
    tipo = dia["tipo_dia"]
    cobertura = dia.get("cobertura_parcial")
    periodo = dia.get("periodo_parcial")
    if tipo not in {
        "trabalho", "ausencia", "falta", "folga", "indefinido",
        "fora_vinculo", "sem_celula",
    }:
        raise Falha("tipo de dia fora do dominio esperado")
    if periodo not in (None, "sem_periodo", "dentro", "fora", "nao_sei"):
        raise Falha("periodo parcial fora do dominio esperado")
    return {
        "tipo_dia": tipo,
        "cobertura_parcial": None if cobertura is None else bool(cobertura),
        "periodo_parcial": periodo,
        "ata.minutos_abonados_presente": "minutos_abonados" in ata,
        "ata.minutos_abonados": minutos(ata.get("minutos_abonados")),
        "previsto": minutos(dia["minutos_previstos"]),
        "realizado": minutos(dia["minutos_realizados"]),
        "realizado_fm": minutos(realizado_fm),
        "abono": minutos(abono),
    }


def coletar(lado, deltas, agora):
    from escala.models import CelulaDia
    from folha.export import grade_do_fechamento, janela_competencia
    from ponto.models import FechamentoMensal
    from ponto.services.dia_pago import por_dia_da_grade

    linhas = []
    insumos = []
    for par in sorted(deltas, key=lambda chave: (chave != REFERENCIA, chave)):
        empresa, cid, ano, mes = par
        fech = FechamentoMensal.objects.select_related("colaborador__empresa").get(
            colaborador__empresa_id=empresa, colaborador_id=cid, ano=ano, mes=mes,
        )
        ini, fim = janela_competencia(fech.colaborador.empresa, mes, ano)
        celulas = {
            dia: (pk, trabalha, ata)
            for dia, pk, trabalha, ata in CelulaDia.objects.filter(
                colaborador_id=cid, data__range=(ini, fim),
            ).values_list("data", "pk", "trabalha", "ata")
        }
        insumos.append([
            par, fech.pk, fech.minutos_abonados,
            [(dia.isoformat(), *celulas[dia]) for dia in sorted(celulas)],
        ])

        grade = grade_do_fechamento(fech)
        abono, _, realizado_fm = por_dia_da_grade(grade)
        dias = {dia["data"]: dia for dia in grade["dias"]}
        datas = {ini + timedelta(days=i) for i in range((fim - ini).days + 1)}
        if dias.keys() != datas or len(dias) != len(grade["dias"]):
            raise Falha("grade do FM incompleta ou com data repetida")
        candidatos = candidatos_relavra(fech, celulas, agora) if lado == "obra" else set()

        for dia in sorted(datas):
            ata = celulas[dia][2] if dia in celulas else None
            foto = retrato_dia(
                dias[dia], {} if ata is None else ata,
                abono.get(dia, ZERO), realizado_fm.get(dia),
            )
            if lado == "obra":
                foto["candidato_relavra"] = "S" if dia in candidatos else "N"
            linhas.append((par, dia.isoformat(), foto))

    selo = sha256(json.dumps(insumos, sort_keys=True, allow_nan=False).encode()).hexdigest()
    return {"selo": selo, "linhas": linhas}


def indexar(foto):
    indice = {}
    for (empresa, cid, ano, mes), dia, retrato in foto["linhas"]:
        chave = empresa, cid, dia
        if chave in indice:
            raise Falha("empresa, colab e data repetidos na coleta")
        indice[chave] = ((empresa, cid, ano, mes), retrato)
    return indice


def comparar(foto_antes, foto_obra, deltas_fm, publicar):
    antes = indexar(foto_antes)
    obra = indexar(foto_obra)
    if foto_antes["selo"] != foto_obra["selo"] or antes.keys() != obra.keys():
        raise Falha("FM, atas ou chaves diarias mudaram entre as leituras")

    saidas = []
    somas = dict.fromkeys(deltas_fm, ZERO)
    for (empresa, cid, dia), (par, retrato_obra) in obra.items():
        par_antes, retrato_antes = antes[empresa, cid, dia]
        if par_antes != par:
            raise Falha("competencia mudou entre as leituras")
        _, _, ano, mes = par
        a = numero(retrato_antes["abono"])
        o = numero(retrato_obra["abono"])
        delta = o - a
        somas[par] += delta
        saidas.append(("DIA", {
            "empresa": empresa,
            "colab_id": cid,
            "comp": f"{mes:02d}/{ano}",
            "data": dia,
            "antes": retrato_antes,
            "obra": {k: v for k, v in retrato_obra.items() if k != "candidato_relavra"},
            "abono_antes": minutos(a),
            "abono_obra": minutos(o),
            "delta": minutos(delta),
            "candidato_relavra": retrato_obra["candidato_relavra"],
            "fonte": (
                "app/escala/services/leitor_celula.py:375-440, "
                "app/ponto/services/dia_pago.py:399-437, "
                "app/ponto/services/cartorio.py:1192-1223, antes [nao verificado]"
            ),
        }))

    for (empresa, cid, ano, mes), soma in somas.items():
        delta_fm = deltas_fm[empresa, cid, ano, mes]
        saidas.append(("PAR", {
            "empresa": empresa,
            "colab_id": cid,
            "comp": f"{mes:02d}/{ano}",
            "soma_delta_dias": minutos(soma),
            "delta_fm": minutos(delta_fm),
            "residuo": minutos(soma - delta_fm),
            "fonte": "app/ponto/services/fechamento.py:1181-1183, dumps montados",
        }))

    total = sum(somas.values(), ZERO)
    saidas.append(("TOTAL", {
        "pares": len(somas),
        "soma_delta_dias": minutos(total),
        "soma_delta_fm": minutos(sum(deltas_fm.values(), ZERO)),
        "referencia_fm": minutos(TOTAL_DIFF),
        "residuo": minutos(total - TOTAL_DIFF),
        "fonte": "app/docs/RELATO.md:198, app/ponto/services/fechamento.py:1181-1183",
    }))
    textos = [f"{tipo} {json.dumps(linha, allow_nan=False)}" for tipo, linha in saidas]
    publicar("\n".join(textos))


def coletar_sombra(lado, deltas):
    import django
    from django.conf import settings
    from freezegun import freeze_time

    instante = datetime.fromisoformat(os.environ["TRI_C7_INSTANTE"])
    fuso = ZoneInfo("America/Sao_Paulo")
    if instante.utcoffset() is None or (
        instante.astimezone(fuso).date().isoformat() != os.environ["TRI_C7_DIA"]
    ):
        raise Falha("instante fora do dia da sombra")

    with freeze_time(instante):
        settings.LOGGING_CONFIG = None
        logging.disable(logging.CRITICAL)
        alvo = settings.DATABASES["default"]
        # app/config/settings/sombra.py:29,47-51.
        if (alvo["HOST"], alvo["NAME"]) != ("sombra_db", "sombra"):
            raise Falha("banco fora da sombra")
        opcoes = alvo.setdefault("OPTIONS", {})
        opcoes["options"] = (
            opcoes.get("options", "") + " -c default_transaction_read_only=on"
        ).strip()
        django.setup()
        from django.db import connection, transaction
        from django.utils import timezone
        from django_tenants.utils import schema_context

        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute(
                    "SELECT current_database(), current_schema(), "
                    "current_setting('transaction_read_only')"
                )
                if cursor.fetchone() != ("sombra", "juliani", "on"):
                    raise Falha("banco, schema ou modo da transacao invalido")
            return coletar(lado, deltas, timezone.now())


def executar():
    saida = sys.stdout
    contagens = {
        "pares_dumps": INCERTO,
        "pares_dumps_por_competencia": INCERTO,
        "pares_esperados": PARES_ESPERADOS,
        "soma_delta_fm": INCERTO,
        "soma_referencia_fm": minutos(TOTAL_DIFF),
        "delta_fm_id_42": INCERTO,
        "delta_referencia_id_42": minutos(DELTA_REFERENCIA),
    }
    diferencas = dict.fromkeys((
        "diff_fora_dos_dumps", "dumps_fora_do_diff",
        "chaves_apenas_antes", "chaves_apenas_obra", "transicoes_com_null",
    ), INCERTO)
    medicao_publicada = False

    def publicar(texto):
        print(texto, file=saida, flush=True)

    def publicar_medicao():
        nonlocal medicao_publicada
        if medicao_publicada:
            return
        publicar(f"CONTAGENS {json.dumps(contagens, allow_nan=False)}")
        publicar(f"DIFERENCAS {json.dumps(diferencas, allow_nan=False)}")
        medicao_publicada = True

    def veredito(causa):
        publicar_medicao()
        publicar(
            f"VEREDITO: pares_dumps={contagens['pares_dumps']} "
            f"pares_esperados={PARES_ESPERADOS} causa={causa}"
        )

    def erro(tipo, valor, trilha):
        while trilha.tb_next is not None:
            trilha = trilha.tb_next
        codigo = trilha.tb_frame.f_code
        local = f"{codigo.co_filename}:{trilha.tb_lineno}"
        causa = str(valor) if tipo is Falha else f"falha {tipo.__name__}"
        publicar_medicao()
        publicar(f"FALHA {causa} {local} {INCERTO}")
        veredito(f"{causa} {local} {INCERTO}")

    sys.excepthook = erro
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        if len(sys.argv) != 2 or sys.argv[1] not in ("antes", "obra"):
            raise Falha("lado invalido")
        lado = sys.argv[1]
        deltas = medir_dumps(contagens, diferencas)
        medir_diferencas(deltas, diferencas)
        motivo = divergencia(deltas, diferencas)
        if lado == "antes":
            # null leva o launcher ao lado obra para publicar a divergencia.
            foto = None if motivo else coletar_sombra(lado, deltas)
            publicar(json.dumps(foto, allow_nan=False))
            return 0

        publicar_medicao()
        if motivo:
            veredito(motivo)
            return 1

        foto_antes = json.load(sys.stdin)
        if not isinstance(foto_antes, dict):
            raise Falha("coleta antes ausente ou invalida")
        foto_obra = coletar_sombra(lado, deltas)
        comparar(foto_antes, foto_obra, deltas, publicar)
        causa = "contagem dos dumps coincide com a referencia do DIFF"
        if CHAVES_DIFF is None:
            causa += f" com a igualdade dos conjuntos {INCERTO}"
        veredito(causa)
        return 0


if __name__ == "__main__":
    sys.exit(executar())
```

VEREDITO: pares_dumps=[nao verificado] pares_esperados=34 causa=Os quatro JSONs e a lista integral dos pares do DIFF ficaram indisponíveis para conferência [nao verificado].

## 03/12 18:09 · sessao d11f62233fa9 · - · - · origem=Ronald (tmux)

A fonte da medição é `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True)`, com censo por `universo_da_competencia`. A lista `RUBRICAS` do próprio comando de recálculo contém as 24 grandezas mensais. Some os valores retornados e compare cada ID antes de agregar. Preserve os nulos e conte mudanças de disponibilidade à parte. [app/ponto/services/fechamento.py:444](../../app/ponto/services/fechamento.py#L444) [app/ponto/services/fechamento.py:528](../../app/ponto/services/fechamento.py#L528) [app/ponto/services/fechamento.py:1208](../../app/ponto/services/fechamento.py#L1208) [app/ponto/management/commands/recalcular_fechamento.py:54](../../app/ponto/management/commands/recalcular_fechamento.py#L54)

Se o relatório também trouxer rubricas do Domínio, `montar_linhas_export` aceita os fechamentos destacados, chama o juiz de entrada e aplica o cadastro de rubricas. `partes_da_linha` extrai os valores no formato original. Atrele as matrículas emitidas aos IDs somente em memória e interrompa se uma matrícula emitida tiver mais de um ID na empresa. [app/folha/export.py:224](../../app/folha/export.py#L224) [app/folha/export.py:795](../../app/folha/export.py#L795) [app/colaboradores/models.py:311](../../app/colaboradores/models.py#L311)

Use o molde com flock contínuo, verificação dos hashes Git e do carimbo da sombra, código em bind somente leitura, mesmo instante congelado e transação PostgreSQL `REPEATABLE READ, READ ONLY`. A configuração precisa encontrar `/app/logs` no import, portanto o `tmpfs` do lançador existente resolve o caso da worktree sem esse diretório. [logs/ABONO-X-SAIDA-ANTECIPADA/dia_c6/lanca_sombra.sh:33] [app/config/settings/saas.py:118](../../app/config/settings/saas.py#L118) [bin/simular_folha.sh:47](../../bin/simular_folha.sh#L47)

O resultado mede diferença das duas árvores sobre as atas existentes. O dry-run do cartório lê a coluna vigente e descarta as atas temporárias, enquanto a relavratura e a persistência entram por `apply_`. O efeito pós-relavratura fica [nao verificado]. [obra app/ponto/services/cartorio.py:1152] [obra app/ponto/services/cartorio.py:1197] [obra app/ponto/services/cartorio.py:1960]

_10032 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
