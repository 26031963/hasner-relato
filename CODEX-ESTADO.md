# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 02:39** · publicado em **04/12/2026 02:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 02:39 · sessao 0a5cad9f0c5d · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fazer o prazo publicar com Page.navigate pendente e tornar os testes independentes da divisão das leituras do pipe | onde: app/core/tests/smoke_feriado_chromium.js:129

### 1. PRONTO do brief

O brief anexado enumera as decisões e o RED proposto. Uma seção literal `PRONTO` está [nao verificado]. Conferi os critérios operacionais do anexo contra o código.

- **Feito no código.** O driver testa a corrida sem `urlRecarga` com um `Fetch.fulfillRequest` pendente. As asserções cobram retorno `0`, um único JSON, preservação de `Gatilho ausente no calendário`, falha em saída prematura e falha por erro CDP. Os dois leitores reais também reprovam quando o JSON traz erro, mesmo com retorno `0`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:13`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:77`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`.
- **Bloqueio 1 — prazo sem veredito.** Se o filho continuar vivo e `Page.navigate` ficar pendente, aos 30 s o timer retorna cedo quando já há `pronto`. Sem `pronto`, ele monta o diagnóstico, mas `publica()` o barra por falta da confirmação de navegação. Executei os dois caminhos em memória, com o relógio controlado: zero JSON, zero `fim`, zero `kill`. Nos leitores reais, esse caminho pode chegar ao timeout externo de 120 s. O delta manteve o literal de 30 s e não acrescentou retry nem skip. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:40`, `app/core/tests/smoke_feriado_chromium.js:129`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`.
- **Evidência pendente.** A execução do RED original sobre `995bbfbbe` antes da cura, o resultado da `inteira_c5` e o nexo entre a corrida reproduzida e a ocorrência real do c4b estão [nao verificado]. O relato registra retorno 1 e stderr de D-Bus, sem mostrar a ordem entre JSON, rejeição de Fetch e saída do filho. `app/docs/RELATO.md:431`.

### 2. Origem e censo Chromium

A cura da rejeição pendente está na origem. `publica()` marca `encerrando`, escreve o JSON e emite o único `fim` que aciona `kill()`. Cada `Fetch.requestPaused` instala o mesmo `.catch(falha)` imediatamente, tanto para `Fetch.failRequest` quanto para `Fetch.fulfillRequest`, qualquer que seja a URL. A supressão usa o estado `encerrando` e abrange também erros tardios de transporte. A guarda não distingue a causa de cada erro tardio. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:57`, `app/core/tests/smoke_feriado_chromium.js:76`, `app/core/tests/smoke_feriado_chromium.js:94`.

Na busca textual da cópia, **Efeito da ausência** é o único outro smoke com o mesmo caminho CDP. Importa `CHROMIUM_JS` de **Feriado vira trabalho** e passa `urlRecarga`. Feriado pode passar respostas HTMX e omite `urlRecarga`. O teste de encerramento também executa o mesmo JS, usando o dublê. Os caminhos de `abre()`, do formulário de feriado e os demais lançamentos diretos encontrados não passam pelo driver Node com Fetch pendente. `app/core/tests/test_smoke_clique_ausencia_efeito.py:18`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:162`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:34`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:69`, `app/core/tests/test_smoke_chromium.py:114`, `app/core/tests/test_smoke_clique_feriado_form.py:75`.

### 3. REDs, mutantes e fidelidade do dublê

O recibo fornecido registra GREEN `0` e quedas `6 / 1 / 1 / 9`. Os cenários são coerentes com os mecanismos abaixo. A linha da asserção que caiu em cada execução, o patch efetivamente aplicado a cada mutante e a exclusão de falhas de fixture ou de tempo estão [nao verificado] no placar, que traz nomes e contagens. `red_placar.txt:1`, `red_placar.txt:2`, `red_placar.txt:9`, `red_placar.txt:11`, `red_placar.txt:13`. [nao verificado]

| Mutante | O que o teste cobra | [nao verificado]
|---|---|
| `FIM_POR_FALHA` | Emitir `fim` direto em `falha()` contorna o escritor do JSON e pode disparar o kill antes de publicar o motivo. O teste exige retorno, JSON e ordem dos eventos. `c4c5_r.md:13`, `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98` |
| `MUT_SEM_NAVEGACAO` | O segundo Fetch confirma que o driver leu `pronto` antes do erro e da resposta de navegação. A retirada da espera produziu `motivo: null` na simulação em memória, onde o teste exige o erro CDP. `app/core/tests/chromium_cdp_de_teste.py:62`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:89` |
| `MUT_ULTIMO_ERRO_VENCE` | Com os dois erros Fetch no mesmo callback, retirar a guarda fez o segundo motivo sobrescrever o primeiro na simulação em memória. A igualdade do JSON cobra o primeiro. `app/core/tests/smoke_feriado_chromium.js:52`, `app/core/tests/chromium_cdp_de_teste.py:71`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:104` |
| `MUT_SEM_GUARDA_FETCH` | O dublê deixa uma promessa pendente até o `SIGTERM`. O `exit` rejeita a promessa, e o teste roda com `--unhandled-rejections=strict` e exige retorno `0`. Essa é a mordida esperada também quando o JSON já saiu. `app/core/tests/chromium_cdp_de_teste.py:82`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:69`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:80` |

O dublê usa filho e pipes reais com quadros delimitados por NUL. O código `7`, os erros Fetch e a ordem de `pronto` são injetados. Isso exercita o contrato do driver sob as ordens escolhidas. A ocorrência dessas ordens no Chromium real, inclusive a confirmação tardia de `Page.navigate`, está [nao verificado]. `app/core/tests/chromium_cdp_de_teste.py:32`, `app/core/tests/chromium_cdp_de_teste.py:46`, `app/core/tests/chromium_cdp_de_teste.py:57`, `app/core/tests/chromium_cdp_de_teste.py:89`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:57`.

### 4. Contraexemplos e estabilidade

- **Fetch pendente depois de `fim`, sem `urlRecarga`.** O `exit` limpa as promessas e preserva o JSON já escrito. O teste exige `fim` seguido de `exit` por `SIGTERM`. O driver tem um único listener de kill e um único listener de `exit`. Confirmei um JSON e um kill com `exit` duplicado em memória. Dois `SIGTERM` reais estão [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:77`.
- **Saída antes do veredito e erro CDP durante a medição.** O controle exige `exit(7)` antes de um único `fim` com motivo de infraestrutura. Um erro Fetch processado antes da publicação reprova. A precedência é pela primeira chamada a `falha()`. Na simulação, um erro de `Page.navigate` apareceu primeiro no lote e um erro Fetch posterior ganhou, porque a rejeição de navegação passa pelo `await` antes de chegar a `falha()`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:87`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:64`, `app/core/tests/smoke_feriado_chromium.js:141`.
- **Bloqueio 2 — a asserção depende da divisão do pipe.** O dublê escreve erro e `pronto` juntos, mas o driver arbitra por callback `data`. Se a primeira leitura terminar após o erro completo, a publicação ocorre com `pronto: false` e a leitura seguinte é descartada. Reproduzi essa divisão em memória. O teste exige `pronto: true`. A mesma dependência afeta `dois-erros-cdp` e a mordida do mutante quando as rejeições chegam em callbacks diferentes. O teste usa troca de mensagens, sem `sleep`, e um limite externo de 10 s. A ocorrência dessa divisão na pista está [nao verificado]. `app/core/tests/chromium_cdp_de_teste.py:33`, `app/core/tests/chromium_cdp_de_teste.py:69`, `app/core/tests/chromium_cdp_de_teste.py:76`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:60`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:74`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:87`.

### 5. `try/except` e `try/catch`

**Zero** blocos novos de `try/except` em Python e **zero** de `try/catch` em JS. O delta integral adiciona **dois** handlers de Promise `.catch()` e remove o `.catch()` condicional antigo. Os dois novos encaminham a rejeição a `falha()`, que registra o primeiro erro em aberto e suprime a republicação após o fechamento. `app/core/tests/chromium_cdp_de_teste.py:32`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:13`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/smoke_feriado_chromium.js:77`, `app/core/tests/smoke_feriado_chromium.js:147`.

### 6. LEI-AKITA

`escritor unico` existe no vocabulário e descreve o delta. `publica()` é o único escritor do veredito em stdout e o único emissor de `fim`. `n/a (instrumento)` também é aceito para o recorte em `tests/`. A linha no corpo do commit informado está [nao verificado]. A cópia permitiu conferir os três blobs do anexo, mas veio sem metadados Git. `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:56`, `app/core/tests/smoke_feriado_chromium.js:40`, `bin/tests/test_lei_akita.sh:151`, `CLAUDE.md:57`.

### 7. Mão dupla

Executei `bin/mao_unica.py::mao_unica` sobre os três caminhos do delta fornecido, com o registro da cópia. Retornou **mão dupla**. O recorte não toca dinheiro, célula, export, fechamento ou arquivos de produção apagados. Ao passar o hash como `arvore`, o juiz retornou `NAO SEI = mao unica` porque a consulta Git não pôde ler a árvore. A classificação do merge pelo hash está [nao verificado]. `bin/mao_unica.py:23`, `bin/mao_unica.py:152`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`.

## 04/12 02:34 · sessao 37f684c33baf · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: capturar pk e booleano antes da mascara e publicar com o carimbo final | onde: bin/sombra.sh:266

**(a) Existe o ponto de inserção. Nenhum passo ali lê o cadastro hoje.** `refazer()` restaura `public` e depois `juliani`. Em seguida, conta erros nos logs e já chama a máscara. O ponto é entre `:264` e `:266`. A máscara consulta `pk` e `usuario_id` em `juliani` e depois sobrescreve `nome` com `COLABORADOR %05d`, preservando o `pk`. `bin/sombra.sh:236–267`, `bin/sombra_mascara.py:51–73`

**(b) Diff mínimo proposto, em dois arquivos.**

- **`app/ponto/management/commands/checklist_golive.py:14,98–105`** — Extrair o lookup da linha `:101` para uma função de módulo `filtro_colaborador_teste(prefixo="")`, que retorna `{f"{prefixo}nome__icontains": "teste"}`. O checklist passa a chamar `Batida.objects.filter(**filtro_colaborador_teste("colaborador__")).count()`. A extração importa a mesma função com prefixo vazio e consulta `Colaborador`, incluindo candidatos sem batidas. `app/ponto/management/commands/checklist_golive.py:98–105`
- **`bin/sombra.sh:259–266`** — Na rodada solicitada, calcular o SHA-256 dos mesmos bytes de `$dj` entregues ao restore. Depois de validar o restore e antes da máscara, usar o `container()` existente para consultar `sombra_db/sombra`, schema `juliani`, em transação somente leitura. Usar `Case/When` com o lookup importado e projetar `values_list("pk", "teste")`. Gravar em temporário privado somente `[[pk, bool], …]`, para exatamente os IDs dos deltas mais `950`. Exigir todas as chaves e `950=true`. O nome fica no predicado do banco. Se a captura falhar, deixar a máscara e o selo rodarem e barrar a publicação. `bin/sombra.sh:182–191,257–277`, `intervalo_dia_coleta.py:21–50,487–509` (anexo e diff)
- **`bin/sombra.sh:302–305,400–406`** — Registrar o digest do dump em `SOMBRA_DUMP_SHA256` no carimbo de `refazer()`. Depois de `bloco()` gravar `OK`, conferir o digest contra o da captura, calcular `carimbo_sha256` sobre os bytes finais do carimbo e publicar por renomeação atômica o JSON com `schema: "juliani"`, `carimbo_sha256` e `classificacao`. Manter a mesma trava da captura à publicação. O `container()` atual monta `$SAIDA` em `/sombra`. O caminho no host que a coleta monta como `/diff_frota` está **[nao verificado]**. `bin/sombra.sh:82,89–98,182–191,302–305,400–406,436–456`, `bin/sombra_trava.sh:21–38`, `intervalo_dia_coleta.py:21–50,455–463` (diff)
- **JUIZ-FECHADA: não para os dois arquivos.** A lista literal não inclui `bin/sombra.sh` nem `checklist_golive.py`. A extensão da regra vale para selos sob `bin/tests/`. `bin/codex_pergunta.sh:278–287`

**(c) `pg_restore` para stdout, direto em `pk + bool`: não.** A saída SQL/COPY carrega os valores brutos das colunas restauradas. Mesmo um recorte por tabela ainda contém `nome` e `cpf`. O caminho sem tocar `sombra.sh` é restaurar os arquivos exatos em uma instância isolada, aplicar o lookup importado no banco e emitir somente `pk` e booleano. Para reaproveitar um carimbo já existente, é preciso comprovar por outra evidência que o arquivo restaurado foi o mesmo. Hoje `SOMBRA_DUMP` guarda a **data**, e a sonda calcula `hashlib.sha256(texto).hexdigest()` sobre os bytes de `/sombra_stamp` e compara com o argumento `carimbo`. A origem do argumento no lançador e o vínculo com os bytes do dump de 03/12 estão **[nao verificado]**. `scripts/backup_tenant.sh:9–12`, `app/colaboradores/models.py:319–320`, `bin/sombra.sh:239–267,302–305,400–406`, `intervalo_dia_coleta.py:455–463` (anexo)

**(d) Censo dos leitores.**

| Insumo | Leitores encontrados |
|---|---|
| `/diff_frota` | A sonda passa o diretório a `C.referencia()` e, no diff proposto, abre `teste_pre_mascara.json` dali. Outros leitores diretos e os arquivos internos que `C.referencia()` abre estão **[nao verificado]**. `intervalo_dia_coleta.py:455–463,501–506` (anexo e diff) |
| `/sombra_stamp` e `carimbo_sha256` | A sonda lê os bytes, compara o SHA, exige `SOMBRA_STATUS=OK` e aplica a cobertura. O diff de `compara.py` confere o carimbo nos dois resultados e emite o atual e o original. `intervalo_dia_coleta.py:455–458,487–525` (anexo), `compara.py:242–269,276–279` (diff) |
| `.sombra_stamp` no host | Leituras diretas em `sombra.sh` (`carimbar`, incremental, cobertura, bloco e conferência) e `placar_code.sh` (`SOMBRA_INCOMPLETA`). A cobertura interpreta o texto em `core.sombra_cobertura`. `bin/sombra.sh:89–98,198–230,328–330,400–418`, `bin/placar_code.sh:160`, `app/core/sombra_cobertura.py:15–22,32–49` |
| Carimbo via `--conferir` ou cobertura | `bin/deploy.sh:163–164`, `bin/trava.sh:52`, `bin/placar_code.sh:155`, `bin/simular_folha.sh:68–70`, `bin/diff_janela_he_total.sh:19–22`, `fatias_agendadas/o135-teto20/esteira.sh:81`, `fatias_agendadas/abono-no-ar/esteira.sh:30` |

A classificação real, inclusive o booleano do `950`, e a execução da proposta estão **[nao verificado]**. Nenhum arquivo foi alterado.

## 04/12 02:31 · sessao c3de7b8f0e1e · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a classificacao por ID do dump exato antes da mascara | onde: bin/sombra.sh:302

### 1. Autoridade do produto

**A única autoridade individual é o nome.** `checklist_golive.Command.handle()` conta batidas pelo filtro `colaborador__nome__icontains='teste'`. Os campos de rollout e os recortes de colaboradores tratam de operação, uso e situação cadastral. Uma autoridade individual equivalente por ID ou flag está **[nao verificado]**. (`app/ponto/management/commands/checklist_golive.py:22–30,98–105`, `app/colaboradores/models.py:302–325,369–371`, `app/colaboradores/queries.py:15–65`.)

`empresas_visiveis()` define o universo de empresas da tela de fechamento mensal. Ela retorna empresas ativas e exclui CNPJs com prefixo `11222333`. A classificação individual de teste continua dependendo do filtro do checklist. (`app/colaboradores/queries.py:78–87`, `app/ponto/views.py:1127–1134`, `app/ponto/management/commands/checklist_golive.py:98–105`.)

A máscara preserva `pk`, `empresa_id` e `usuario_id` e grava `COLABORADOR %05d` no nome. O `pk` permite juntar a classificação calculada antes da máscara ao cadastro mascarado. A fonte anterior à máscara é o dump de `juliani` que `sombra.sh` seleciona e restaura. As escritas do carimbo registram metadados da sombra e contagens operacionais, sem lista de colaboradores de teste. A classificação dos candidatos no carimbo de 03/12 está **[nao verificado]**. (`bin/sombra_mascara.py:51–73`, `bin/sombra.sh:213–215,236–267,302–305,400–406`.)

### 2. Diff unificado

O diff exige um insumo externo em `/diff_frota/teste_pre_mascara.json`, com `schema`, `carimbo_sha256` e `classificacao` no formato `[[pk, booleano], …]`. Cada booleano deve vir do lookup `nome__icontains='teste'` aplicado ao cadastro do **mesmo dump**, antes da máscara. O SHA-256 identifica o carimbo conferido pela coleta. A origem dos booleanos no dump exato precisa ser estabelecida na extração. Esse insumo para 03/12 está **[nao verificado]**. (`app/ponto/management/commands/checklist_golive.py:98–105`, `bin/sombra.sh:236–267,302–305`, `intervalo_dia_coleta.py:21–50,455–463` no diff.)

O universo de classificação é o conjunto de IDs com delta, acrescido do `950`. A igualdade das chaves exige uma classificação por ID, inclusive quando dois conjuntos diferentes têm a mesma contagem. O `950` precisa retornar `true` antes da exclusão por empresa. Para cada lado, o comparador também exige que os pares medidos e os barrados por entrega componham exatamente o plano. (`intervalo_dia_coleta.py:40–69,503–509`, `compara.py:245–269` no diff.)

```diff
--- a/intervalo_dia_coleta.py
+++ b/intervalo_dia_coleta.py
@@ -7,10 +7,8 @@
 import sys
 from collections import defaultdict
 from contextlib import redirect_stderr, redirect_stdout
-from io import StringIO
 from pathlib import Path
 from textwrap import dedent
-from types import SimpleNamespace
 from unittest.mock import patch
 
 import compara as C
@@ -20,52 +18,54 @@
     return C.dec(horas) * 60
 
 
-def JUIZ_DIFF(Colaborador, ids):
-    from colaboradores.models import Empresa
-    from config.crons import EMPRESAS
-    from ponto.management.commands.checklist_golive import Command
-
-    # app/config/crons.py:17–18; app/docs/BACKLOG.md:1685,2667
-    empresas = set(Empresa.objects.values_list("pk", flat=True))
-    sinteticas = empresas - set(EMPRESAS)
-    if sinteticas != {1}:
-        C.falha(f"empresas fora do universo do tenant: {sorted(sinteticas)}")
-
-    # 950 testemunha o filtro individual, antes da uniao com empresa 1.
-    candidatos = Colaborador.objects.filter(pk__in=ids | {950})
+def ler_teste_por_id(caminho, carimbo, universo):
+    if not caminho.is_file():
+        C.falha("insumo de teste individual pre-mascara ausente") [nao verificado]
+    prova = C.ler(caminho)
+    if not isinstance(prova, dict) or (
+        prova.get("schema"), prova.get("carimbo_sha256")
+    ) != ("juliani", carimbo):
+        C.falha("proveniencia da classificacao individual divergiu do carimbo da sombra")
+
+    linhas = prova.get("classificacao")
+    if not isinstance(linhas, list):
+        C.falha("classificacao individual fora do formato")
+    for linha in linhas:
+        if (
+            not isinstance(linha, list) or len(linha) != 2
+            or type(linha[0]) is not int or type(linha[1]) is not bool
+        ):
+            C.falha("esperado [colaborador_id, teste_booleano]")
+
+    por_id = C.indice(linhas, lambda linha: linha[0])
+    if 950 not in por_id or not por_id[950][1]:
+        C.falha("testemunha 950 sem classificacao individual positiva de teste") [nao verificado]
+    if por_id.keys() != universo:
+        faltantes = sorted(universo - por_id.keys())
+        extras = sorted(por_id.keys() - universo)
+        C.falha(
+            f"classificados={len(por_id)} universo={len(universo)} "
+            f"faltantes={faltantes} extras={extras}"
+        )
+    return {cid for cid, (_, teste) in por_id.items() if teste} [nao verificado]
+
+
+def JUIZ_DIFF(Colaborador, ids, caminho, carimbo):
+    from colaboradores.queries import empresas_visiveis
+
+    visiveis = set(empresas_visiveis().values_list("pk", flat=True))
+    universo = ids | {950}
+    candidatos = Colaborador.objects.filter(pk__in=universo)
     empresas_por_id = dict(candidatos.values_list("pk", "empresa_id"))
-    faltantes = (ids | {950}) - empresas_por_id.keys()
+    faltantes = universo - empresas_por_id.keys()
     if faltantes:
         C.falha(f"IDs de colaborador ausentes na sombra: {sorted(faltantes)}")
 
-    filtrados = []
-
-    # app/ponto/management/commands/checklist_golive.py:98–105
-    # O comando entrega o lookup. O adaptador troca a raiz Batida pela
-    # relacao Colaborador e conserva o sufixo e o valor recebidos.
-    def filtrar_batidas(*args, **filtros):
-        if args or not filtros or any(not k.startswith("colaborador__") for k in filtros):
-            C.falha("formato do filtro de teste do checklist mudou") [nao verificado]
-        qs = candidatos.filter(**{
-            k.removeprefix("colaborador__"): v for k, v in filtros.items()
-        })
-        filtrados.append(set(qs.values_list("pk", flat=True)))
-        return qs
-
-    batida = SimpleNamespace(objects=SimpleNamespace(count=lambda: 0, filter=filtrar_batidas))
-    comando = Command(stdout=StringIO(), stderr=StringIO())
-    with (
-        patch("ponto.models.Batida", batida),
-        patch.object(comando, "_universo", return_value=(Colaborador.objects.none(), "sonda")),
-    ):
-        comando.handle(modo="min", detalhe=False)
-
-    if len(filtrados) != 1 or 950 not in filtrados[0] or empresas_por_id[950] not in sinteticas:
-        C.falha("testemunha 950 divergiu no filtro individual ou na empresa")
-    excluidos = filtrados[0] | {
-        cid for cid, empresa in empresas_por_id.items() if empresa in sinteticas
+    teste_ids = ler_teste_por_id(caminho, carimbo, universo)
+    excluidos = teste_ids | {
+        cid for cid, empresa in empresas_por_id.items() if empresa not in visiveis
     }
-    return empresas_por_id, excluidos
+    return empresas_por_id, teste_ids, excluidos
 
 
 class Rastro:
@@ -459,7 +459,8 @@
     agora = dt.datetime.fromisoformat(instante)
     if agora.utcoffset() is None:
         C.falha("instante sem fuso")
-    ref = C.referencia("/diff_frota", sha_antes, sha_obra)
+    diretorio_ref = Path("/diff_frota")
+    ref = C.referencia(diretorio_ref, sha_antes, sha_obra)
     if (lado, sha) not in (("antes", sha_antes), ("obra", sha_obra)):
         C.falha("lado e sha divergentes")
 
@@ -500,7 +501,9 @@
             if selo.get("SOMBRA_STATUS") != "OK":
                 C.falha("carimbo sem OK")
             ids = {par[1] for par in ref["deltas"]}
-            empresas_por_id, excluidos = JUIZ_DIFF(Colaborador, ids)
+            empresas_por_id, teste_ids, excluidos = JUIZ_DIFF(
+                Colaborador, ids, diretorio_ref / "teste_pre_mascara.json", carimbo,
+            )
             for par in sorted(ref["deltas"]):
                 emp, cid, _, _ = par
                 if empresas_por_id[cid] != emp:
@@ -530,7 +533,7 @@
 
     return {
         "lado": lado, "sha": sha, "carimbo": carimbo, "instante": instante,
-        "plano": plano, "excluidos": sorted(excluidos),
+        "plano": plano, "teste_ids": sorted(teste_ids), "excluidos": sorted(excluidos),
         "entregues": entregues, "medidas": medidas,
     }
 
--- a/compara.py
+++ b/compara.py
@@ -242,10 +242,18 @@
             lado, sha, carimbo, instante,
         ):
             falha(f"proveniencia da coleta divergiu no lado {lado}")
+        testes = set(obj["teste_ids"]) [nao verificado]
+        if 950 not in testes: [nao verificado]
+            falha(f"testemunha 950 sem classificacao individual de teste no lado {lado}") [nao verificado]
+        if testes - set(obj["excluidos"]): [nao verificado]
+            falha(f"colaborador de teste fora das exclusoes no lado {lado}") [nao verificado]
+
+    if a["teste_ids"] != o["teste_ids"]:
+        falha("classificacao individual de teste divergiu entre arvores") [nao verificado]
 
     if a["excluidos"] != o["excluidos"]:
         diferenca = set(a["excluidos"]) ^ set(o["excluidos"])
-        falha(f"classificacao de teste divergiu entre arvores: {sorted(diferenca)}") [nao verificado]
+        falha(f"exclusoes divergiram entre arvores: {sorted(diferenca)}")
     plano = preparar(ref["deltas"], set(a["excluidos"]))
     if a["plano"] != o["plano"] or emitir_plano(plano) != a["plano"]:
         falha("amostra coletada divergiu da referencia preparada")
@@ -268,6 +276,7 @@
         "carimbo_sha256": carimbo, "instante": instante,
         "carimbo_original_sha256": ref["carimbo"], "instante_original": ref["instante"],
         "residuo_referencia": 28, "excluidos_ids": a["excluidos"],
+        "teste_ids": a["teste_ids"],
         "entregues_barradas": {"antes": sorted(ea), "obra": sorted(eo)},
     })
 
```

### 3. Contraexemplos

- **Testemunha excluída só pela empresa.** Com `[950, false]` e a empresa do `950` fora de `empresas_visiveis()`, a coleta aborta antes de montar o plano. Com `[950, true]` e empresa visível, o `950` entra em `teste_ids` e é excluído pelo filtro individual. Conferi os dois casos em memória. (`intervalo_dia_coleta.py:40–42,56–68` no diff.)
- **Contagem igual com universo trocado.** Se o universo esperado for `{504, 826, 950, 1023}` e o insumo trocar `826` por `999`, a coleta aborta com `classificados=4 universo=4 faltantes=[826] extras=[999]`. A igualdade é por ID. (`intervalo_dia_coleta.py:43–49` no diff.)
- **Limite do diff.** Um arquivo extraído de outro dump e rotulado com o hash esperado pode passar se tiver as mesmas chaves e trouxer `950=true`. A validação confere o vínculo declarado com o carimbo. A extração pré-máscara é a evidência da classe de cada ID. Em 03/12, a classificação individual e o resultado da nova rodada estão **[nao verificado]**. (`intervalo_dia_coleta.py:21–50` no diff, `bin/sombra.sh:236–267,302–305`, `app/docs/RELATO.md:484`.)

## 04/12 02:29 · sessao 2e66cd8ce09b · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: rodar o RED-CERTO na sessão | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:90

O cenário `dois-erros-cdp` espera pelos dois comandos Fetch e envia as duas rejeições distintas no mesmo lote. O subteste exige o motivo `Fetch rejeitado pelo CDP` no JSON e em um único evento `fim`, seguido do `exit` por `SIGTERM`. [chromium_cdp_de_teste.py:71](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:71), [test_smoke_feriado_chromium_encerramento.py:90](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:90), [assertivas:104](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:104)

**RED esperado.** `MUT_ULTIMO_ERRO_VENCE` troca `if (encerrando || motivoFalha !== undefined) return;` por `if (encerrando) return;`. As duas rejeições agendam suas chamadas a `falha` antes de `publica`. Com a guarda atual, prevalece o primeiro erro. Com o mutante, `Segunda resposta Fetch recusada pelo CDP` sobrescreve o motivo e derruba a igualdade do JSON. A conferência foi por leitura. [guarda:49](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:49), [processamento CDP:64](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:64), [assertiva:104](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:104)

Conferi em Python a ordem e o lote dos dois erros. O diff tem **0** adições de `try`, `except`, `catch` ou `timezone.now`. GREEN e RED-CERTO estão [nao verificado] nesta cópia, onde `node` estava ausente do `PATH`. [duplo CDP:71](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/chromium_cdp_de_teste.py:71), [subteste:90](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:90)

```text
SMOKE-CHROMIUM-ENCERRA-0 c5: cobre a precedência do primeiro erro CDP

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:52, testemunha=JSON e fim único em app/core/tests/test_smoke_feriado_chromium_encerramento.py:104, RED=dois-erros-cdp contra MUT_ULTIMO_ERRO_VENCE [nao verificado], quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582, juizes novos=0, padrao=n/a (instrumento)
```

## 04/12 02:24 · sessao 2eb3f4d651e9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a classificacao individual de teste por ID para o mesmo carimbo | onde: bin/sombra_mascara.py:66

### 1. Por que a sonda parou

**O universo foi mal derivado pelo guarda.** `JUIZ_DIFF` consulta todos os PKs de `Empresa` no schema `juliani`, subtrai `config.crons.EMPRESAS = (2, 3, 4)` e só aceita o resto exato `{1}`. O resto observado foi `{1, 20, 21, 29}`. A tupla é o recorte dos crons por empresa. A ocorrência de `compara.py:25` aponta para o `raise` de `C.falha`, chamado pelo coletor ainda na fase `antes`, antes de medir qualquer par. (`app/config/crons.py:10–18,29–33`, `intervalo_dia_coleta.py:23–32,489–503,509–528`, `compara.py:24–34`, `err.txt:1–3`.)

**A autoridade para visibilidade é `empresas_visiveis()`**, usada pela tela de fechamento mensal. Ela consulta as empresas ativas e exclui os CNPJs de diagnóstico. O isolamento do tenant vem do schema `juliani`, conferido na própria sessão. A classificação de visibilidade das quatro empresas no carimbo de 03/12 está **[nao verificado]**. (`app/colaboradores/queries.py:78–87`, `app/ponto/views.py:1127–1134`, `app/config/settings/saas.py:34–38`, `intervalo_dia_coleta.py:489–497`, `err.txt:1–3`.)

**O coletor mede as empresas dos pares do plano.** O comparador lê os dois dumps, exige a mesma empresa para cada colaborador e competência e retém os pares com delta. O coletor confere a empresa atual, monta a amostra e chama o motor em leitura para a empresa e o colaborador de cada par cuja competência não foi entregue. A lista do erro veio da consulta de cadastro, antes dessa seleção. As empresas efetivamente presentes no plano daquela rodada estão **[nao verificado]**. (`compara.py:104–132,137–184`, `intervalo_dia_coleta.py:29–32,261–265,502–528`.)

### 2. Correção do guarda de empresas

O diff usa a autoridade de visibilidade e mantém a validação individual do `checklist_golive`. O comparador continua exigindo, em cada lado, que os pares medidos mais os barrados por entrega correspondam exatamente ao plano. Para cada par medido, a soma diária conciliada tem de ser exatamente igual ao total do motor nos quatro campos. (`app/colaboradores/queries.py:78–87`, `app/ponto/management/commands/checklist_golive.py:98–105`, `compara.py:8–12,212–233,246–261`.)

```diff
--- a/logs/INTERVALO-PRE-ASSINALADO-CONTRATO/dia3_sombra/intervalo_dia_coleta.py
+++ b/logs/INTERVALO-PRE-ASSINALADO-CONTRATO/dia3_sombra/intervalo_dia_coleta.py
@@ -21,17 +21,12 @@
 
 
 def JUIZ_DIFF(Colaborador, ids):
-    from colaboradores.models import Empresa
-    from config.crons import EMPRESAS
+    from colaboradores.queries import empresas_visiveis
     from ponto.management.commands.checklist_golive import Command
 
-    # app/config/crons.py:17–18; app/docs/BACKLOG.md:1685,2667
-    empresas = set(Empresa.objects.values_list("pk", flat=True))
-    sinteticas = empresas - set(EMPRESAS)
-    if sinteticas != {1}:
-        C.falha(f"empresas fora do universo do tenant: {sorted(sinteticas)}")
+    visiveis = set(empresas_visiveis().values_list("pk", flat=True))
 
-    # 950 testemunha o filtro individual, antes da uniao com empresa 1.
+    # A testemunha valida o filtro individual, qualquer que seja a empresa.
     candidatos = Colaborador.objects.filter(pk__in=ids | {950})
     empresas_por_id = dict(candidatos.values_list("pk", "empresa_id"))
     faltantes = (ids | {950}) - empresas_por_id.keys()
@@ -60,10 +55,10 @@
     ):
         comando.handle(modo="min", detalhe=False)
 
-    if len(filtrados) != 1 or 950 not in filtrados[0] or empresas_por_id[950] not in sinteticas:
-        C.falha("testemunha 950 divergiu no filtro individual ou na empresa")
+    if len(filtrados) != 1 or 950 not in filtrados[0]:
+        C.falha("checklist_golive nao confirmou a testemunha de teste 950") [nao verificado]
     excluidos = filtrados[0] | {
-        cid for cid, empresa in empresas_por_id.items() if empresa in sinteticas
+        cid for cid, empresa in empresas_por_id.items() if empresa not in visiveis
     }
     return empresas_por_id, excluidos
 
```

**A rodada completa segue bloqueada pela evidência individual.** A construção da sombra completa troca os nomes por `COLABORADOR <id>`, e o checklist procura `teste` no nome. Se a testemunha `col950` estiver com o nome produzido pela máscara, o guarda individual falha antes do plano. O anexo registra a falha anterior, portanto o resultado desse segundo guarda em 03/12 está **[nao verificado]**. (`bin/sombra.sh:255–267`, `bin/sombra_mascara.py:51–68`, `app/ponto/management/commands/checklist_golive.py:98–105`, `intervalo_dia_coleta.py:43–68,502–509`, `err.txt:1–3`.)

### 3. Contraexemplo

**Empresa ou colaborador real indevidamente incluído ou excluído em 03/12: [nao verificado].** O caso concreto que impede relaxar o guarda é `col950`, a testemunha de teste. Se a empresa dele for visível, o nome estiver mascarado e ele tiver um delta elegível nos dumps, a visibilidade sozinha deixa esse candidato passar para a seleção. A combinação dessas condições no carimbo da rodada está **[nao verificado]**. (`intervalo_dia_coleta.py:34–39,43–68`, `bin/sombra_mascara.py:63–68`, `compara.py:112–132,169–180`.)

## 04/12 02:16 · sessao f4b0faf37175 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: tratar EIO na validação da nascente da ETIQUETA e distinguir tabela auxiliar de retomada da grade | onde: bin/gerar_inventario.py:234, bin/placar_grade.py:103

Os dois casos exatos do ver_c3 passaram nas sondas em memória. Suíte, DIFF DP, lista, `nascentes.md`, grade e foto de ensaio deram **75**, com diagnóstico da fonte e retenção simulada de bytes e mtimes, tanto para `EIO` em `stat` quanto para `ENOENT` em `stat` seguido de `EIO` em `lstat`. Links quebrados simulados também deram 75. Na grade da cópia usada como grade atual e como foto, linha em branco e texto avulso antes de `TIPO-NA-FONTE` deram **75**, com rejeito na linha 104. O gerador usa o mesmo `ler_linhas` do PLACAR para ambas as entradas. [bin/gerar_inventario.py:100] [bin/gerar_inventario.py:131] [bin/gerar_inventario.py:144] [bin/gerar_inventario.py:314] [bin/gerar_inventario.py:424] [bin/placar_grade.py:69] [bin/tests/test_inventario_gerador.sh:386] [app/docs/GRADE-MESTRA.md:104] [nao verificado]

1. **Uma fonte obrigatória ainda escapa do rc 75.** Injetei `EIO` em `stat` de `app/ponto/janelas.py`, referenciado por uma ETIQUETA da cópia. A chamada real de `ler_casos` saiu com **rc 1 e traceback**. A pré-checagem em `resolve()`/`is_file()` antecede `ler_texto`, por onde passaria o tratamento de metadados. A falha ocorre antes da promoção. [app/folha/tests/test_inventario_folha.py:294] [bin/gerar_inventario.py:234] [bin/gerar_inventario.py:552] [bin/gerar_inventario.py:574]
2. **Tabela auxiliar legítima gera falso rejeito.** Duas seções com cabeçalho de obras repetido e EOF sem linha em branco deram **2 obras e zero rejeitos**. Mantive essas duas seções e acrescentei, após uma linha em branco, a tabela válida `| métrica | valor |`, `|---|---|`, `| linhas | 1 |`, também sem linha em branco no EOF. A c3 leu as duas obras com zero rejeitos. A c4 emitiu `métrica: tabela interrompida`, e o inventário devolveu **75** tanto na grade quanto na foto. O primeiro cabeçalho auxiliar é confundido com uma retomada da tabela de obras. [bin/placar_grade.py:81] [bin/placar_grade.py:91] [bin/placar_grade.py:103] [bin/gerar_inventario.py:314] [bin/gerar_inventario.py:424]

**Compatibilidade em bytes.** Comparei em memória a c4 com a c3 reconstruída pela reversão do delta fornecido, fixando hora e SHA. Todos os pares tiveram rc 0, stderr vazio e igualdade byte a byte. Rodei também as asserções Bash do selo do PLACAR com as fixtures em memória. As 16 chamadas da CLI e os 17 arquivos de ensaio coincidiram entre as versões. [app/docs/GRADE-MESTRA.md:12] [bin/placar_grade.py:251] [bin/placar_grade.py:259] [bin/tests/test_placar_grade.sh:23] [bin/tests/test_placar_grade.sh:207] [nao verificado]

| Chamada | Arquivo comparado | Stdout comparado |
|---|---|---|
| `--placar` e `relato.sh:112` | 5.090 B, SHA-256 `290c97de92cf3c754c6343bc33f7b5aa226a417bf89ca0605752c16d31379da2` | 55 B. [bin/placar_grade.py:291] [bin/relato.sh:112] |
| `--cabecalho` | 285.572 B, idêntico à grade original, SHA-256 `c83037945c60e95dff165d71e97be63dcfda24d9261c7316bf8f106b77306342` | 58 B. [bin/placar_grade.py:213] |
| `--conferir` | Mesmos 285.572 B da grade original | 103 B. [bin/placar_grade.py:230] |
| `test_placar_grade.sh` | 17 arquivos de ensaio idênticos | 502 B, SHA-256 `1d60b403a296a0fd6687ad8cefd774ccf413cea49648b4b8a6a1fbbe5cf6b6fa`. [bin/tests/test_placar_grade.sh:220] |

**Mutantes e LEI-AKITA.** Os dois mutantes caíram pelo comportamento, em ensaios isolados. Tratar `modo is None` como ausência e remover o `nao.append` produziram, cada um, **`(0, False)`** diante da asserção **`(75, True)`**. O delta fornecido acrescenta **zero cláusulas `except`** e três usos de `suppress`. A linha do corpo traz os seis campos exigidos, e `padrao=n/a (instrumento)` passou no predicado do selo para os três caminhos do delta. [bin/gerar_inventario.py:104] [bin/placar_grade.py:103] [bin/tests/test_inventario_gerador.sh:144] [bin/tests/test_inventario_gerador.sh:386] [bin/tests/test_inventario_gerador.sh:400] [corpo.txt:5] [CLAUDE.md:57] [bin/tests/test_lei_akita.sh:337] [nao verificado]

Vínculo da cópia com os objetos Git, foto oficial de 17/11, produção e reexecução integral do selo do INVENTARIO-GERADOR nesta verificação [nao verificado].

## 04/12 02:11 · sessao ea99fb85cbe7 · INVENTARIO-GERADOR · construtor · origem=Code

Corrigi os dois bloqueios da c4 na origem. Falhas de `stat` ou `lstat` agora retornam **75** com retenção para suíte, DIFF DP e fontes obrigatórias. O leitor canônico sinaliza tabelas interrompidas na grade e na foto de ensaio, e o gerador também retorna **75** com retenção. [gerar_inventario.py](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:100) · [placar_grade.py](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:74) [nao verificado]

O selo integral deu **rc 1 antes da cura** e **rc 0 depois**, com 32 casos. Os dois mutantes deram **rc 1** na asserção de retenção. [test_inventario_gerador.sh](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:781)

- **Metadados:** devolver ausência quando `modo is None` fez o gerador voltar a retornar 0 e avançar o carimbo sob `EIO`. [Caso RED](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:386)
- **Tabela:** apagar o `nao.append` que registra a interrupção fez o gerador voltar a retornar 0 e avançar o carimbo. [Caso RED](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:400)

Na grade intacta, `--placar`, `--cabecalho`, `--conferir` e a chamada da linha 112 do RELATO deram **rc 0** e produziram bytes idênticos antes e depois, com relógio fixo e leitura de SHA simulada. A comparação e a linha **LEI-AKITA** estão em [bin/r.md](/home/ronald/wt-codex-inventario-gerador-005059/bin/r.md:1).

Certificação pelo Code e pelo opus, suíte Django completa e produção [nao verificado]. [nao verificado]

## 04/12 02:08 · sessao 8b1b0bd752bb · RAMO2-HERANCA-VAO · construtor · origem=Code

`montar_dias` agora exige argumentos nomeados após `data_fim_mes`. A chamada antiga com `ini.year` levanta `TypeError` antes de entrar no corpo. Migrei as quatro chamadas diretas e os três substitutos de teste. O censo com as aridades antes e depois e a linha LEI-AKITA estão em [r.md](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:7). [Assinatura](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/espelho.py:358) [nao verificado]

**RED-CERTO local.** O selo falhou na assinatura recebida, passou com a cura e voltou a falhar quando movi, em memória, o `*` para antes de `agora`. O mutante reabriu doze posições e deixou a chamada antiga atingir o sentinela no corpo. No RED e no mutante, simulei os dois imports que precedem o sentinela. [Selo](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_montar_dias_assinatura.py:9) · [Resultados](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:21) [nao verificado]

**Suíte `ponto` [nao verificado].** Executei `--seco`, que retornou rc 0 e confirmou a seleção de `ponto`. A execução real ficou bloqueada pelas restrições da volta, pois o script usa Git e SSH na pista e Docker e banco na rota da VM. [Rota da pista](/home/ronald/wt-codex-ramo2-heranca-vao-184823/bin/suite.sh:330) · [Rota da VM](/home/ronald/wt-codex-ramo2-heranca-vao-184823/bin/suite.sh:784) [nao verificado]

## 04/12 02:02 · sessao b9de08d87ff1 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: distinguir falha de metadados de ausência e rejeitar tabelas interrompidas no leitor do PLACAR | onde: bin/gerar_inventario.py:102, bin/placar_grade.py:80

**Dois bloqueios reproduzidos em memória.**

1. **Falha de leitura vira ausência nos itens 1, 2 e 4.** Injetei `EIO` em `stat` e `lstat` de um arquivo existente. `ler_local` devolveu o estado de ausência. Como entrada de suíte e DP, a falha deixou `rodar` devolver **0** e preparar `sem suite`, `sem DP` e carimbo novo. Como grade obrigatória, a mesma falha devolveu **1** em vez de **75**. [bin/gerar_inventario.py:99] [bin/gerar_inventario.py:122] [bin/gerar_inventario.py:135] [bin/gerar_inventario.py:536] [nao verificado]
2. **Grade ou foto parcialmente ilegível passa no item 4.** Uma linha em branco antes de `TIPO-NA-FONTE` encerrou a tabela para o leitor canônico, que descartou as dez linhas seguintes com **zero rejeitos**. A ESPINHA-E caiu de **77 para 67** obras e o gerador devolveu **0**, com carimbo novo na saída preparada. A mesma interrupção na foto de ensaio fez `TIPO-NA-FONTE` perder o estado anterior e a rodada seguiu. [app/docs/GRADE-MESTRA.md:104] [bin/placar_grade.py:80] [bin/placar_grade.py:96] [bin/gerar_inventario.py:305] [bin/gerar_inventario.py:415] [bin/gerar_inventario.py:565]

| Item do c2 | Veredito |
|---|---|
| **1. Suíte e bateria** | **Cura parcial.** Ausência real rende `sem suite`. SHA, rc, recorte e IDs incompatíveis rendem 75, inclusive com carimbo igual. O gerador exige as 13 `LABELS` da régua e os 64 IDs da cópia quando recebe testemunho. Módulo obrigatório ausente ou vazio bloqueia mesmo sem suíte. A falha de metadados acima ainda permite promoção. A origem e a data de término de uma última inteira consumível em produção estão [nao verificado]. [bin/regua.sh:23] [bin/gerar_inventario.py:196] [bin/gerar_inventario.py:242] [bin/gerar_inventario.py:536] | [nao verificado]
| **2. DIFF DP** | **Cura parcial.** Ausência de arquivo ou competência rende `sem DP`. JSON malformado, `null`, chave duplicada e esquema incompatível rendem 75. O selo agora exige 75 e retenção nos casos corrompidos. A falha de metadados acima ainda passa como ausência. [bin/gerar_inventario.py:135] [bin/gerar_inventario.py:275] [bin/tests/test_inventario_gerador.sh:144] [bin/tests/test_inventario_gerador.sh:306] |
| **4. Fontes obrigatórias** | **Cura parcial.** Para lista anterior, nascentes, grade e foto, a ausência exercitada deu 1 e a ilegibilidade sinalizada pelo leitor deu 75. Os dois contraexemplos acima ainda escapam. O delta fornecido acrescenta zero `except`. [bin/gerar_inventario.py:99] [bin/gerar_inventario.py:305] [bin/gerar_inventario.py:322] [bin/tests/test_inventario_gerador.sh:342] |
| **5. Mutantes** | **Curado nos dois casos pedidos.** Sem a guarda do histórico vazio, reproduzi rc 1 em vez de 75 com retenção preservada. Sem `flock -s`, o escritor passou pela trava durante a leitura. Com a trava, só passou após a liberação. O selo compara rc e retenção no primeiro caso e avanço de carimbo no segundo. [bin/gerar_inventario.py:589] [bin/relato.sh:125] [bin/tests/test_inventario_gerador.sh:144] [bin/tests/test_inventario_gerador.sh:315] [bin/tests/test_inventario_gerador.sh:689] | [nao verificado]
| **6. Classe e contador** | **Curado.** A ESPINHA-E usa `estado_c` e `balde_c` do PLACAR, sem reclassificar a nota. Na grade intacta, **42 REGISTRADA + 14 PARADA + 21 NO AR hoje = 77**. O filtro emite **56** e `TIPO-NA-FONTE` fica `PARADA`. [bin/placar_grade.py:123] [bin/gerar_inventario.py:305] [bin/gerar_inventario.py:415] [app/docs/GRADE-MESTRA.md:104] |
| **7. LEI-AKITA** | **Atende no corpo fornecido.** `corpo.txt` traz a linha com os campos exigidos, e `padrao=n/a (instrumento)` passa no predicado do selo para os seis caminhos do delta. O vínculo do texto com o objeto Git `fa0328429` está [nao verificado]. [corpo.txt:5] [CLAUDE.md:57] [bin/tests/test_lei_akita.sh:151] [bin/tests/test_lei_akita.sh:337] |

**Outros leitores do PLACAR.** O RELATO chama `--placar`. `--cabecalho`, `--conferir` e o selo do PLACAR também passam por `ler(caminho)`, que agora abre o arquivo e delega a `ler_linhas`. Reproduzi em memória as saídas c2 e c3 do PLACAR e do cabeçalho com os mesmos bytes na cópia. `--conferir` devolveu 0 nas duas versões. [bin/relato.sh:112] [bin/placar_grade.py:69] [bin/placar_grade.py:203] [bin/placar_grade.py:220] [bin/placar_grade.py:249] [bin/tests/test_placar_grade.sh:23]

**Auxiliares Django.** `_inventario_bateria.py` guarda os quatro caminhos lidos pelo gerador e pelo censo de `_inventario_c3_mutantes.py`. O segundo roda como CLI de censo e ensaios. Os nomes ficam fora da descoberta padrão, o runner CI delega a descoberta ao Django e o carregamento explícito dos dois módulos pelo `unittest` retornou zero casos. A suíte Django inteira e a reexecução integral dos 26 mutantes estão [nao verificado]. [app/folha/tests/_inventario_bateria.py:3] [bin/gerar_inventario.py:61] [app/folha/tests/_inventario_c3_mutantes.py:14] [app/folha/tests/_inventario_c3_mutantes.py:98] [app/folha/tests/_inventario_c3_mutantes.py:694] [app/core/runner_quarentena.py:72] [bin/suite.sh:789] [nao verificado]

## 04/12 01:57 · sessao ddaabcd4bc9c · INVENTARIO-GERADOR · construtor · origem=Code

Implementei a cura da c3 na cópia. Suíte presente inválida, DIFF DP corrompido e bateria incompleta agora retornam 75 e preservam a rodada e o carimbo. A validação também vale na tentativa de republicar com carimbo igual. Ausências legítimas de suíte e DP mantêm `sem suite` e `sem DP`. [gerar_inventario.py:135](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:135) · [gerar_inventario.py:536](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:536) [nao verificado]

A ESPINHA-E passou a consumir a classe do leitor do PLACAR. Na cópia, contou 77 obras, com 14 em `PARADA`, e emitiu 56 após filtrar as 21 em `NO AR hoje`. Os 30 casos do selo do inventário e o selo do PLACAR passaram localmente. [gerar_inventario.py:415](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:415) · [r.md:63](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:63) [nao verificado]

**RED-CERTO.** Os 26 mutantes falharam. O `r.md` lista cada alteração e o caso que a derrubou. Entre eles, retirar a guarda da última linha do histórico fez o gerador devolver 1 em vez de 75, com retenção preservada. Retirar apenas `flock -s` deixou o escritor avançar o carimbo durante a raspagem. [r.md:41](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:41) · [r.md:58](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:58)

**Commit pendente.** A proibição de `git commit` e de escrita em `.git*` impediu esse passo. A linha `LEI-AKITA` ficou no `r.md` para o corpo do commit. Suíte inteira, artefato consumível da última inteira em produção e certificação pelo Code e pelo opus [nao verificado]. [r.md:5](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:5) · [r.md:67](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:67) [nao verificado]

## 04/12 01:50 · sessao bf252c07c340 · FIO-DUP-BUG31-PAI · verificador · origem=Code

RESUMO: verde | proximo: verificação final | onde: app/chamados/tests/test_laco_hx_x_bug31.py:169

**APROVA.** Os dois bloqueios do `ver_c1` estão sanados no código e nos anexos fornecidos. `app/chamados/tests/test_laco_hx_x_bug31.py:169`, `suite.txt:1`, `corpos.txt:5`, `corpos.txt:13`

1. **Recusa em seco.** O vigia usa a mesma retenção prévia da retratação e chama `reconciliaria()`, que consulta a mesma decisão de fechamento com `registrar=False`. O teste exige uma chamada para o pai, `retidos=1`, `erros=0`, `mortos=0` e preservação do estado vivo, da contagem de trilhas e dos follow-ups. O recibo do c2 registra 6.158 testes em `chamados`, com 2 pulados e 14 falhas esperadas. `app/chamados/reconciliador.py:591`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/chamados/models.py:679`, `app/chamados/models.py:689`, `app/chamados/tests/test_laco_hx_x_bug31.py:160`, `suite.txt:1`
2. **Corpo e padrão.** Os dois corpos fornecidos trazem os seis campos da LEI-AKITA, `OBRA` e coautoria. O c1 identifica o teste de retratação e os quatro leitores diretos. O `RED=` do c2 descreve o mutante `reconciliaria()` com `RuntimeError`, exercitado no teste do vigia. `juiz unico` consta no Glossário e é aceito pelo Plano. O diff realiza o padrão na origem: a retenção prévia usa o predicado de aplicabilidade existente e encaminha o pai ao O168. O gate e o executor CSF leem `perguntas_que_seguram_csf`. O c2 sela essa delegação no teste. A autenticação dos corpos e da ancestralidade pelos objetos Git fica [nao verificado]. `corpos.txt:4`, `corpos.txt:12`, `CLAUDE.md:57`, `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:58`, `app/chamados/reconciliador.py:452`, `app/chamados/models.py:738`, `app/ponto/supra_juiz.py:589`

**RED-CERTO e contraexemplo.** Em memória, com dependências de ORM substituídas, devolver o BUG 31 ao pai derrubou a retratação na contagem de recusas O168 e o vigia na contagem de chamadas. Injetar `RuntimeError` passou pela asserção antiga do vigia e derrubou a nova com `retidos=0` e `erros=1`. O controle de chamado comum exige `(False, 'retencao')` e trilha BUG 31 com o ID da pergunta. Tirar o BUG 31 desse controle derrubou a asserção de retorno. A execução dos mutantes com ORM e o Ruff com `app/ruff.toml` ficam [nao verificado]. `app/chamados/tests/test_laco_hx_x_bug31.py:148`, `app/chamados/tests/test_laco_hx_x_bug31.py:169`, `app/chamados/tests/test_laco_hx_x_bug31.py:172`, `app/chamados/tests/test_laco_hx_x_bug31.py:188`, `app/chamados/management/commands/reconciliar_chamados.py:82`, `app/ruff.toml:1`

**Censo por `git grep --no-index -w`.**

- **Retenção prévia:** S128 e vigia passam `via_reconciliar=True`. Fecho forçado e portão de rejeição leem pelo padrão, que mantém o BUG 31. `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:541`, `app/chamados/reconciliador.py:591`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/ponto/services/justificativa.py:346`
- **O168 e fechamento em seco:** materialização encaminha o pai ao O168. O executor CSF e o contador de pais segurados consultam `pode_executar_csf`. Lastro e detecção de intervalo ausente também leem `reconciliaria()`. `app/chamados/services/materializacao.py:1378`, `app/chamados/services/materializacao.py:1387`, `app/ponto/management/commands/supra_juiz.py:261`, `app/chamados/juizes.py:2740`, `app/ponto/services/lastro.py:318`, `app/ponto/management/commands/detectar_intervalo_ausente.py:139`
- **HX e I12r:** HX ainda usa BUG 31 para decidir se tenta reabrir o pai fora de `VIVOS` de uma disputa aberta. I12r usa BUG 31 e confere a trilha, mas seu filtro por módulo exclui o pai do brief. Ocorrência em produção de categoria `disputa_supervisao` combinada com módulo de turno [nao verificado]. `app/chamados/services/disputa_emissao.py:2148`, `app/chamados/management/commands/auditar_invariantes_chamados.py:12`, `app/chamados/management/commands/auditar_invariantes_chamados.py:123`, `app/chamados/management/commands/auditar_invariantes_chamados.py:987`, `app/chamados/models.py:728`

**Zero `except` novos.** O `except Exception` do vigia já existia e contabiliza a falha em `erros`. `delta.diff:18`, `app/chamados/management/commands/reconciliar_chamados.py:82`

## 04/12 01:45 · sessao aaa5b3a9e6bf · ENSAIO-SOMBRA-0412 · leitura · origem=Code

RESUMO: vermelho | proximo: refazer com --dump-agora, rodar --bloco e validar com --conferir | onde: bin/sombra.sh:403

**1. Causa dos 28 `rc=1`.** A contagem por causa é **0 com causa individual confirmada e 28 com causa [nao verificado]**. O `ensaio.log:14–42` e o `resultado.tsv:1–82` registram os retornos, e o trecho de `bloco_cauda.log` veio vazio. A saída de cada comando fica em `logs/sombra/cmd/<HHMM>_<comando>.log`, diretório que o próximo `--bloco` recria. `bin/sombra.sh:81,350–354,381–387`

A coluna ausente é uma causa plausível. Por exemplo, `fechar_becos_disputa` e `alertar_disputas_pendentes` carregam objetos `DisputaSupervisao` inteiros, cujo modelo inclui o campo novo. A exceção efetiva desses dois comandos e a hipótese de causa única para os 28 ficam **[nao verificado]**. A divergência de esquema, por si só, já deixa o ensaio vermelho mesmo com zero erros no bloco. `ensaio.log:30,41` · `app/chamados/management/commands/fechar_becos_disputa.py:28–36` · `app/ponto/management/commands/alertar_disputas_pendentes.py:30–42` · `app/chamados/models.py:1988` · `bin/sombra.sh:399–407`

**2. Coluna, migration e origem.** A cópia aponta para `juliani.chamados_disputasupervisao.selecao_do_fechamento` e `chamados.0059_disputa_selecao_do_fechamento`, presentes em prod e ausentes na sombra do dump de 03/12 às 04:00. O anexo traz só os totais. O relato de outra restauração do mesmo backup registra a coluna ausente, erro `42703`, e a aplicação da `0059` às **09:09**, no pouso **`57796e460`** da **C7-TELA-ADMIN-ENCERRA**. O registro de integração cita `9b35e4f42`, onde a `0057` da raia virou `0059`. O `be537f593` das 23:57 foi o pouso da FIO-DUP, cujo lançador foi registrado com `--sem-migrate`. A confirmação pelo `git log` ficou **[nao verificado]**, pois a cópia veio sem metadados Git. `ensaio.log:2,9` · `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:5–17` · `app/docs/RELATO.md:545,573,815,840,849,17504`

**3. Depois do restore.** O `--refazer` aplica as máscaras, roda o selo pessoal, compara colunas e `django_migrations`, mede a completude e carimba. Ele aplica zero migrations. Enquanto o dump restaurado divergir de prod, o portão fica vermelho por conduta prevista. Nesta rodada foram **1 coluna + 1 migration + 1 pelo dump de ontem = 3**. A regra E2 está em `CLAUDE.md:153`. A conduta para 00:00–04:00 e para migration posterior ao dump está em `.claude/skills/infra-operacional/SKILL.md:17` e `app/docs/INFRA.md:54–62`. O aval em `app/docs/CORTES.md:492` trata da cobertura do bloco. `ensaio.log:9,43` · `bin/sombra.sh:266–305,399–407`

**4. Restore `public rc=1`.** Teve **peso zero** neste veredito. O código registra o `rc` e exclui `schema "public" already exists` da contagem de erros. O ensaio registrou `erros_nao_aceitos=0` e `restore=0`. A mensagem exata emitida pelo `pg_restore` fica **[nao verificado]** sem `restore_public.log`. `ensaio.log:3,9` · `bin/sombra.sh:255–264,298–301`

**5. Próximo passo para o verde.** Se o cron da sombra estiver em curso, aguardar pelo arquivo em `logs/crons_em_curso`. Na VM, rodar `bin/sombra.sh --refazer --dump-agora && bin/sombra.sh --bloco && bin/sombra.sh --conferir`. O verde exige carimbo de hoje, `diverge=0`, `erros=0` e `status=OK`. Se o cron já tiver produzido esse carimbo com os dumps de 04/12, basta confirmá-lo com `--conferir`. O resultado da nova rodada fica **[nao verificado]**. `.claude/skills/infra-operacional/SKILL.md:17` · `app/config/crons.py:350–352` · `bin/sombra.sh:239–246,399–433`

## 04/12 01:44 · sessao 724f36d542ee · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: separar ausência de corrupção e exigir a bateria completa antes de promover | onde: bin/gerar_inventario.py:173

### Cinco bloqueios da c1

1. **Última suíte — cura parcial.** A ausência agora rende `sem suite`, conforme a PARADA 5. A chamada normal segue sem selecionar a última inteira. O gerador aceita um JSON explícito com SHA, módulos e IDs completos, mas não verifica qual job o produziu nem quando terminou. A existência em produção de um artefato consumível está [nao verificado]. Além disso, suíte presente com SHA incompatível, rc inconclusivo ou recorte incompleto também vira `sem suite` e permite gravar o novo carimbo. Para esses estados, o brief exige preservar a publicação anterior. [bin/relato.sh:117] [bin/suite.sh:643] [bin/suite.sh:697] [bin/suite.sh:705] [bin/gerar_inventario.py:220] [bin/gerar_inventario.py:442] [bin/gerar_inventario.py:513] [bin/gerar_inventario.py:542] [nao verificado]

2. **DIFF DP — cura parcial.** Arquivo ou competência ausente rende `sem DP` com delta `[nao verificado]`. Unidade incompatível invalida a rodada. Reproduzi em memória três entradas **presentes** que também viram `sem DP`: JSON malformado, `null` e chave duplicada. Elas chegam ao mesmo `None` da fonte ausente, e o gerador pode substituir a rodada e avançar o carimbo. O selo exige esse comportamento para JSON malformado, embora o brief mande invalidar a rodada quando o agregado presente está ilegível. A origem de um agregado raspado consumível para as competências 10 e 11 está [nao verificado]. [bin/gerar_inventario.py:119] [bin/gerar_inventario.py:135] [bin/gerar_inventario.py:239] [bin/gerar_inventario.py:258] [bin/gerar_inventario.py:529] [bin/tests/test_inventario_gerador.sh:230] [app/docs/RELATO.md:16469] [app/docs/RELATO.md:16481] [app/docs/PROMPTS.md:3412]

3. **Promoção por arquivo — curada.** A c2 prepara as cinco saídas e troca o diretório inteiro. No Bash simulado, a falha na troca pública fez o script sair com 1, sem promoção nem chamadas Git. Restaurar os `mv` da c1 passou em `bash -n` e promoveu `lista.md` antes de falhar no segundo `mv`. Com **rc 75 do gerador**, o RELATO pulou a promoção e o staging do inventário, levou `RELATO.md` ao commit simulado e chegou ao push. A prova do RELATO e as operações Git continuam sendo condições próprias da publicação. Há uma aresta local: ao injetar falha na limpeza **depois** da troca, o gerador devolveu 1 com o conjunto novo inteiro já instalado. A publicação pública ficou protegida pelo ramo de falha do gerador. [bin/gerar_inventario.py:464] [bin/gerar_inventario.py:489] [bin/relato.sh:65] [bin/relato.sh:116] [bin/relato.sh:143] [bin/relato.sh:160] [bin/relato.sh:181] [bin/relato.sh:199] [bin/relato.sh:209] [bin/tests/test_inventario_gerador.sh:512] [bin/tests/test_inventario_gerador.sh:537] [nao verificado]

4. **Fonte obrigatória ausente ou ilegível — cura parcial.** O diff traz **zero `try`/`except` novos**, incluindo os heredocs Python. O descarte ocorre via código de retorno: as falhas de `cat` e da pré-checagem de sintaxe são reduzidas a estados genéricos, e o leitor JSON perde a distinção entre corrupção e ausência. Histórico, FILA e módulo encontrado mas ilegível chegam a 75. Lista anterior, nascentes, grade e foto usam rc 1 quando a leitura falha. O contraexemplo mais grave é um módulo **ausente**: ocultando só `test_inventario_competencia.py` do glob, a rodada devolveu **0**, preparou as cinco saídas e reduziu a lista de **64 para 43 casos**. A origem já enumera os quatro módulos. [bin/gerar_inventario.py:88] [bin/gerar_inventario.py:92] [bin/gerar_inventario.py:113] [bin/gerar_inventario.py:139] [bin/gerar_inventario.py:172] [bin/gerar_inventario.py:301] [bin/gerar_inventario.py:382] [bin/gerar_inventario.py:503] [bin/gerar_inventario.py:554] [app/folha/tests/_inventario_c3_mutantes.py:17]

5. **RED-CERTO — cura parcial.** Rodei os 14 casos do gerador com filesystem em memória e reconstruí as 12 mutações descritas na cópia, oito Python e quatro Bash. Todas compilaram ou passaram em `bash -n`. Os mutantes de `git add`, caminhos do `git commit` e saída antecipada no 75 atingiram os predicados esperados. O mutante do histórico caiu **só pelo literal** `(ilegivel)`, com rc 75 e retenção preservados. A retirada do `flock -s` sobreviveu aos seis cenários Bash simulados: o shim valida os argumentos quando chamado, mas o selo não exige a chamada. A fixture de módulo ilegível também só tem um módulo, por isso não pega a perda silenciosa de um entre quatro. A execução integral em disco, os patches originais e a ordem histórica do RED estão [nao verificado]. [app/docs/INVENTARIO-GERADOR/r.md:33] [bin/tests/test_inventario_gerador.sh:5] [bin/tests/test_inventario_gerador.sh:43] [bin/tests/test_inventario_gerador.sh:244] [bin/tests/test_inventario_gerador.sh:256] [bin/tests/test_inventario_gerador.sh:375] [bin/tests/test_inventario_gerador.sh:395] [bin/relato.sh:125] [nao verificado]

### Dois bloqueios adicionais

6. **Testemunha deriva em paralelo na ESPINHA-E.** O delta c1→c2 não acrescenta medição. A obra conserva um leitor próprio da GRADE-MESTRA e conta obras por estado em paralelo ao PLACAR. Na cópia, ambos leram **77** obras da ESPINHA-E, com **21** em `NO AR hoje`. A emissão divergiu em `PARADA`: **14** no PLACAR, **13** na ESPINHA-E, que reclassifica `TIPO-NA-FONTE` pela nota da grade. O contador ESTRUTURA conta as próprias linhas emitidas, como pede o brief, e o delta DP é lido pronto. [CLAUDE.md:14] [bin/placar_grade.py:69] [bin/placar_grade.py:244] [bin/gerar_inventario.py:257] [bin/gerar_inventario.py:269] [bin/gerar_inventario.py:382] [bin/gerar_inventario.py:423] [bin/gerar_inventario.py:443] [app/docs/GRADE-MESTRA.md:104]

7. **LEI-AKITA no corpo do commit.** A linha preparada passa no predicado de `padrao=n/a (instrumento)` para os caminhos fornecidos. O corpo de `e5b98e654` e seu vínculo com a árvore entregue estão [nao verificado]: a cópia não contém os objetos Git. A linha do laudo registra a minuta, e a lei exige a linha no corpo do commit. [app/docs/INVENTARIO-GERADOR/r.md:83] [bin/tests/test_lei_akita.sh:151] [bin/tests/test_lei_akita.sh:337] [CLAUDE.md:57]

### Leitores e limite da prova

- Usei `git grep --no-index -w` na cópia. O serviço chama `relato.sh`, e o RELATO chama o gerador e importa `gravar`. Passaram os predicados de PLACAR, CODEX-ESTADO, CODEX-ESTADO-EVENTO, CLAUDE.md e AFIRMA-COM-PROVA. O selo de privacidade toma seu universo de `git ls-files`. Quebra nesses leitores estáticos não foi reproduzida. [bin/hasner-relato.service:15] [bin/relato.sh:117] [bin/relato.sh:149] [bin/tests/test_placar_grade.sh:210] [bin/tests/test_codex_estado.sh:100] [bin/tests/test_codex_estado_evento.sh:28] [bin/tests/test_relato_publica_claude_md.sh:11] [bin/tests/test_relato_afirma_com_prova.sh:43] [bin/tests/test_publicacao_sem_nome.sh:58]
- A leitura da cópia deu **64 casos e 7 donos ESTRUTURA**. As fixtures em memória confirmaram falha versus skip, preservação de perguntas e X1/X2, carimbo igual e novo, `--check` sem escrita e paridade dos 12 campos da ESPINHA-E. O acervo vivo, a foto histórica, a aderência integral ao contrato separado da ESPINHA-E, o suporte a `renameat2` no destino e a publicação após pouso real estão [nao verificado]. [bin/gerar_inventario.py:172] [bin/gerar_inventario.py:440] [bin/gerar_inventario.py:464] [bin/tests/test_inventario_gerador.sh:133] [bin/tests/test_inventario_gerador.sh:141] [bin/tests/test_inventario_gerador.sh:181] [bin/tests/test_inventario_gerador.sh:195] [bin/tests/test_inventario_gerador.sh:328] [app/docs/RELATO.md:18313] [app/docs/BACKLOG.md:2311] [nao verificado]

## 04/12 01:40 · sessao 28109558505a · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o RED-CERTO na suíte do Code com Node | onde: app/core/tests/test_smoke_feriado_chromium_encerramento.py:69

O driver passou a publicar o JSON e o `fim` em uma única função. O primeiro erro registrado prevalece sobre a medição. Para publicar um resultado sem erro, o driver aguarda `pronto` e a confirmação de `Page.navigate`. `app/core/tests/smoke_feriado_chromium.js:40`, `app/core/tests/smoke_feriado_chromium.js:140`

O dublê confirmou pelos pipes a ordem dos quadros. Na simulação do driver, os três cenários falharam na base e passaram com a cura, cada um com um JSON e um `fim`. `app/core/tests/chromium_cdp_de_teste.py:46`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:87`

| Cenário | Falha observada na base simulada |
|---|---|
| `erro-cdp-leitura-posterior` | JSON verde com `motivo: null`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:89` |
| `saida-prematura` | Dois `fim` após a saída com código 7. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:99` |
| `erro-cdp` | Dois `fim` quando o erro e `pronto` chegam na mesma leitura. `app/core/tests/chromium_cdp_de_teste.py:69` |

O mutante `FIM_POR_FALHA` substitui o registro do erro e o agendamento do árbitro por um `fim` emitido diretamente em `falha()`. Na simulação, os dois cenários CDP voltaram a publicar `motivo: null`, e a saída prematura ficou sem JSON. `app/core/tests/smoke_feriado_chromium.js:49`

O recorte parou com `FileNotFoundError` para `node`. RED, GREEN, mutante e regressões c2/c3 na suíte ficam [nao verificado]. O delta ficou na cópia. O commit segue pendente com a `.git` em modo somente leitura. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:69` [nao verificado]

`LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:40, testemunha=app/core/tests/test_smoke_feriado_chromium_encerramento.py:87, RED=3 cenários na simulação; suíte [nao verificado], quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566 e app/core/tests/test_smoke_clique_ausencia_efeito.py:162, juizes novos=0, padrao=escritor unico`

C4-SMOKE: commit=sem-commit cenarios=erro-cdp-leitura-posterior,saida-prematura,erro-cdp mutante=FIM_POR_FALHA morre=nao verificado [nao verificado]

## 04/12 01:36 · sessao 8254b618bb05 · INVENTARIO-GERADOR · construtor · origem=Code

A c2 está na cópia sobre `30d1ce8d2`. O selo passou nos 18 casos, e `bash -n bin/relato.sh` saiu com rc 0. O laudo registra os REDs contra a c1 e as saídas da rodada final. [r.md:13](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:13) · [r.md:48](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:48)

A chamada do RELATO publica `sem suite` e `sem DP` quando faltam fontes consumíveis. A promoção troca a rodada inteira nos destinos local e público. Histórico, FILA ou módulos de etiquetas ilegíveis devolvem 75 e preservam a rodada anterior. O selo confirma que, nesse ramo, o RELATO segue com o inventário anterior preservado. [gerar_inventario.py:2](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:2) · [gerar_inventario.py:464](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:464) · [test_inventario_gerador.sh:512](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:512) [nao verificado]

O selo derrubou os mutantes que retiram o `git add` ou os caminhos do `git commit`, encerram o RELATO no 75, restauram o 75 para suíte ou DP ausentes, preenchem delta ausente com zero, promovem arquivo por arquivo ou removem as validações de UTF-8, histórico, JSON e sintaxe dos módulos. [r.md:29](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:29) [nao verificado]

**Commit pendente.** A regra da volta veda `git commit` e escrita em `.git*`. A mensagem com `OBRA` e `LEI-AKITA` está pronta no laudo. Suíte inteira, certificação pelo Code e pelo opus e publicação após deploy real estão [nao verificado]. [r.md:5](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:5) · [r.md:83](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:83) [nao verificado]

## 04/12 01:35 · sessao f4ac7b4ebc5e · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Corrigi as 12 chamadas do selo para usar `pre-opus -- --failfast` e acrescentei o Docker falso ao `PATH` das quatro chamadas de sinal. A sonda confirmou a seleção inteira, a passagem pela trava local e zero chamadas SSH. [Selo](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/tests/test_rm_com_guarda.sh:151) · [Sonda](/home/ronald/wt-codex-rota-pista-primeiro-180730/app/r.md:12)

O selo curado passou com **rc 0** antes e depois do mutante, com uma árvore viva sintética. `test_suite_pouso_na_pista.sh` e `test_suite_sh.sh` também passaram com **rc 0**. [Resultados](/home/ronald/wt-codex-rota-pista-primeiro-180730/app/r.md:22) [nao verificado]

**RED-CERTO:** a versão da base terminou com **rc 1**. Substituí a linha de `rmdir "${alvo:?}"`, incluindo o tratamento de erro, por `:` numa cópia temporária de `suite.sh`. Os casos de limpeza 4, 5 e 6 falharam e o selo terminou com **rc 1**. Removi a cópia mutada. [Evidências](/home/ronald/wt-codex-rota-pista-primeiro-180730/app/r.md:50) [nao verificado]

**Duas pendências:** o commit novo e a execução integral de `test_suite_rota_pista.sh`, cuja fixture cria `.git*` e faz `git commit`. A proibição expressa do brief deixou ambos pendentes. A linha `LEI-AKITA` está no relatório. [Fixture Git](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/tests/test_suite_rota_pista.sh:159) · [r.md](/home/ronald/wt-codex-rota-pista-primeiro-180730/app/r.md:78) [nao verificado]

## 04/12 01:33 · sessao e03551e661b1 · FIO-DUP-BUG31-PAI · construtor · origem=Code

Ajustei o teste do vigia para exigir `retidos == 1`, `erros == 0` e `mortos == 0` quando o O168 segura o pai. [test_laco_hx_x_bug31.py](/home/ronald/wt-codex-fio-dup-bug31-pai-001123/app/chamados/tests/test_laco_hx_x_bug31.py:169) [nao verificado]

- **RED em memória.** Substituí `reconciliaria()` por uma função que levanta `RuntimeError`. O teste anterior passou (`rc=0`). O ajustado falhou (`rc=1`) porque o vigia contou zero retidos e um erro. Após reverter o mutante, o teste ajustado passou (`rc=0`). [r.md](/home/ronald/wt-codex-fio-dup-bug31-pai-001123/app/r.md:9) [nao verificado]
- **Recorte com ORM bloqueado.** Com SSH e Docker bloqueados pelas restrições da volta, a porta retornou `rc=1` com `bin/suite.sh: teste_envfile nao produziu env-file de teste`. Parei nessa recusa. Módulo e vizinhos com ORM [nao verificado]. [r.md](/home/ronald/wt-codex-fio-dup-bug31-pai-001123/app/r.md:40)
- **HX fora do brief.** A decisão D4 exclui esse leitor da fatia. HX ainda consulta o BUG 31 para decidir se tenta reabrir o pai. [r.md](/home/ronald/wt-codex-fio-dup-bug31-pai-001123/app/r.md:55)
- **Commit c2 pendente.** A proibição de escrever nos metadados Git impediu o commit. O corpo `LEI-AKITA` solicitado ficou no relatório. [r.md](/home/ronald/wt-codex-fio-dup-bug31-pai-001123/app/r.md:57) [nao verificado]

## 04/12 01:32 · sessao ff0b3e547efd · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: arbitrar o fim no driver e selar a ordem dos quadros CDP | onde: app/core/tests/smoke_feriado_chromium.js:67

**1. PRONTO do brief.** A correção da corrida de encerramento está na origem e cobre o caso sem `urlRecarga`. O controle de saída prematura devolve `Chromium encerrou (7)`, e o teste cobra o JSON inteiro, inclusive `Gatilho ausente no calendário`. O diff fornecido tem três caminhos em `app/core/tests/`, sem retry, skip ou aumento do timeout do driver. Falta preservar o erro CDP em todas as ordens em que ele chega antes da publicação do veredito. A execução do RED na base **antes** da cura e a inteira `Ran 18809` estão [nao verificado]. (`app/core/tests/smoke_feriado_chromium.js:59`, `app/core/tests/smoke_feriado_chromium.js:114`, `app/core/tests/smoke_feriado_chromium.js:124`, `app/core/tests/smoke_feriado_chromium.js:129`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:13`)

**2. Origem e censo.** Há um único `.catch` no despacho de `Fetch.requestPaused`, compartilhado por `Fetch.failRequest` e `Fetch.fulfillRequest`. O driver chama `stdout.write`, marca `encerrando = true` e então chama `kill()`. Na busca textual equivalente a `git grep` na cópia, o único outro smoke funcional na mesma classe é **efeito da ausência**. Ele importa o mesmo `CHROMIUM_JS` e sempre passa a URL de recarga, combinação que já ativava as duas guardas antigas. A ocorrência do flake nesse vizinho é [nao verificado]. O teste novo também usa o mesmo JS. `abre()` e o formulário de feriado usam `--dump-dom`, fora desse caminho de promessas CDP. (`app/core/tests/smoke_feriado_chromium.js:59`, `app/core/tests/smoke_feriado_chromium.js:79`, `app/core/tests/smoke_feriado_chromium.js:93`, `app/core/tests/smoke_feriado_chromium.js:129`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:18`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:162`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:72`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/test_smoke_clique_feriado_form.py:75`)

**3. RED e fidelidade do dublê.** O placar registra GREEN 0, `MUT_SEM_GUARDA_FETCH` 5 e `MUT_ENCERRANDO_SO_RECARGA` 1. A leitura explica os dois cortes. Sem o `.catch`, o `exit` ou a resposta de erro CDP rejeita a promessa sob `--unhandled-rejections=strict`. Com a guarda antiga de encerramento, o JSON e o retorno ainda podem estar certos, mas a asserção da sequência acusa o `fim` extra. O motivo exato de cada falha registrada, inclusive a exclusão de falha de sintaxe ou fixture, é [nao verificado] porque o placar traz os nomes dos testes sem as asserções que falharam. (`red_placar.txt:1`, `red_placar.txt:2`, `red_placar.txt:8`, `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:49`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:23`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:78`)

Rodei o dublê isolado por pipes. Nos casos de conclusão ele entregou `pronto`, deixou o comando sem resposta e saiu por `SIGTERM`. No controle, saiu com `7` antes de `pronto`. Ele sintetiza os eventos sem navegar nem executar a página. No cenário de erro, põe a resposta CDP e o `pronto` na mesma escrita. A ocorrência dessa sequência no Chromium real e o nexo com o c4b estão [nao verificado]. (`app/core/tests/chromium_cdp_de_teste.py:21`, `app/core/tests/chromium_cdp_de_teste.py:33`, `app/core/tests/chromium_cdp_de_teste.py:42`, `app/docs/RELATO.md:431`)

**4. Contraexemplos.** Executei o JS da cópia em memória com eventos e pipes simulados. A integração em Node e Chromium reais ficou [nao verificado]. (`app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:43`)

| Caso | Resultado |
|---|---|
| Fetch pendente após `pronto`, sem `urlRecarga` | Um JSON correto e um `fim`. O driver chama `kill()` uma vez e o listener de `exit` é `once`, portanto uma segunda notificação de saída não repete o veredito. Dois sinais reais ao filho ficaram [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:40`, `app/core/tests/smoke_feriado_chromium.js:59`, `app/core/tests/smoke_feriado_chromium.js:129` |
| Filho sai antes de `pronto`, com Fetch pendente | Um JSON de infraestrutura correto, mas dois `fim`. O `exit` chama `falha()` e a rejeição que ele próprio provocou volta ao mesmo `falha()` com a guarda aberta. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/smoke_feriado_chromium.js:60` |
| Erro CDP e `pronto` na mesma leitura | Um JSON com o erro, mas dois `fim`. A microtarefa que publica a medição continua agendada depois do `fim` de infraestrutura. `app/core/tests/smoke_feriado_chromium.js:52`, `app/core/tests/smoke_feriado_chromium.js:60`, `app/core/tests/smoke_feriado_chromium.js:65` |
| **Bloqueio: erro CDP antes do JSON, em leitura posterior** | Com `Page.navigate` pendente, um `pronto` consome o `once`. Se a leitura seguinte trouxer a rejeição do Fetch e a resposta bem-sucedida de `Page.navigate`, `falha()` emite o erro sem ouvinte. O único JSON sai **verde**, com `motivo: null`. O teste atual só exige uma emissão no cenário de encerramento normal. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:47`, `app/core/tests/smoke_feriado_chromium.js:114`, `app/core/tests/smoke_feriado_chromium.js:124`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:80` |

O teste avança por comandos, EOF e sinal, sem `sleep`. Os 10 s são o limite externo do subprocesso, enquanto o driver conserva o prazo de diagnóstico de 30 s. A janela descoberta é de ordem de eventos, independente de esperar um intervalo específico. (`app/core/tests/chromium_cdp_de_teste.py:8`, `app/core/tests/chromium_cdp_de_teste.py:26`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:26`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:75`, `app/core/tests/smoke_feriado_chromium.js:114`)

**5. Except.** Zero blocos `try/except` novos e zero `try/catch` novos. O diff substitui um `.catch()` condicionado à URL por um `.catch()` comum. Ele encaminha a rejeição a `falha()` enquanto a guarda está aberta e absorve qualquer rejeição entregue após `encerrando`, sem distinguir a causa. (`app/core/tests/smoke_feriado_chromium.js:59`, `app/core/tests/smoke_feriado_chromium.js:129`, `app/core/tests/chromium_cdp_de_teste.py:21`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:20`)

**6. LEI-AKITA.** A cópia permite conferir os blobs do delta, mas veio sem metadados Git. O corpo de `03f40f635` e seu `padrao=` estão [nao verificado]. O diff realiza uma guarda compartilhada no driver, com um único escritor de `encerrando`, compatível com `escritor unico`. A seleção do veredito ainda tem duas origens de emissão. `n/a (instrumento)` é aceito pela regra. (`CLAUDE.md:57`, `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:62`, `app/core/tests/smoke_feriado_chromium.js:32`, `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_feriado_chromium.js:67`, `app/core/tests/smoke_feriado_chromium.js:133`)

**7. Mão dupla.** Executei `mao_unica` sobre os três caminhos do delta fornecido, com o registro de juízes da cópia. Retornou `False`, mão dupla. O delta não toca dinheiro, célula, export nem fechamento. A classificação da árvore Git completa do commit fica [nao verificado]. (`bin/mao_unica.py:23`, `bin/mao_unica.py:28`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`)

## 04/12 01:30 · sessao f11a24d5f73e · FIO-DUP-BUG31-PAI · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: provar a recusa em seco e conferir o corpo do commit | onde: app/chamados/tests/test_laco_hx_x_bug31.py:169

A cura está na origem prevista pelo brief. A retratação do pai pula o BUG 31 na retenção prévia e chega ao `reconciliar()`. O vigia usa a mesma retenção e chama `reconciliaria()`. Os dois chegam ao mesmo gate O168, que lê `perguntas_que_seguram_csf`, a lista usada por `pode_executar_csf`. O diff aproveita o predicado de categoria e os escritores existentes. `app/chamados/reconciliador.py:452`, `app/chamados/reconciliador.py:591`, `app/chamados/reconciliador.py:609`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/chamados/models.py:679`, `app/chamados/models.py:689`, `app/chamados/models.py:738`, `app/chamados/models.py:748`, `app/ponto/supra_juiz.py:589`

### PRONTO e bloqueios

| Item | Verificação |
|---|---|
| 1. RED pela regra | O teste monta o pai persistido e aberto, a disputa vinculada, o turno encerrado e a resposta com instante e texto, sem consumo, em destino terminal. Exige a recusa O168, a nota com o ID e zero trilhas BUG 31. O vermelho na base consta no placar. `app/chamados/tests/test_laco_hx_x_bug31.py:64`, `app/chamados/tests/test_laco_hx_x_bug31.py:81`, `app/chamados/tests/test_laco_hx_x_bug31.py:120`, `app/chamados/tests/test_laco_hx_x_bug31.py:141`, `red_placar.txt:1` |
| 2. Cura na origem | Feito. `tem_guarda_de_conversa_no_reconciliar()` resolve a aplicabilidade. O168 resolve o veredito. A retenção por justificativa alheia continua aplicável. `app/chamados/reconciliador.py:452`, `app/chamados/reconciliador.py:457`, `app/chamados/models.py:726`, `app/chamados/models.py:738` |
| 3. Chamado comum | Feito. A guarda O168 é falsa pela categoria, e o teste exige `(False, 'retencao')` e trilha BUG 31 com o ID da pergunta. `app/chamados/tests/test_laco_hx_x_bug31.py:175` |
| 4. Mutante que devolve o BUG 31 ao pai | O placar registra as duas falhas esperadas. A asserção exata de cada execução fica [nao verificado]. `red_placar.txt:5`, `app/chamados/tests/test_laco_hx_x_bug31.py:148`, `app/chamados/tests/test_laco_hx_x_bug31.py:169` |
| 5. Módulo, vizinhos e Ruff | O laudo informa Ruff e 15 casos sem ORM. O vínculo da inteira de 18.820 testes com este SHA, a cobertura do módulo e vizinhos com ORM e o uso de `app/ruff.toml` ficam [nao verificado]. `c1_r.md:5`, `app/ruff.toml:1` |
| 6. Commit e LEI-AKITA | `juiz unico` é termo válido e o diff o realiza para a retratação do pai. A cópia veio sem metadados Git. Corpo do commit, base e coautoria ficam [nao verificado]. O laudo informa `commit=nao-gerado`. `app/docs/GLOSSARIO.md:12`, `app/docs/PLANO-PADROES.md:58`, `CLAUDE.md:57`, `c1_r.md:9` |

**Bloqueio 1 — o teste do vigia aceita erro como recusa.** Executei o laço do comando em memória, sem ORM. Com `reconciliaria()` devolvendo `False`, houve uma chamada, zero mortos, um retido e zero erros. Com `reconciliaria()` levantando `RuntimeError`, houve uma chamada, zero mortos, zero retidos e um erro. As asserções atuais aceitam os dois resultados. Falta exigir `retidos=1` e `erros=0`, e comprovar a execução do módulo e dos vizinhos com ORM. `app/chamados/tests/test_laco_hx_x_bug31.py:164`, `app/chamados/management/commands/reconciliar_chamados.py:75`, `app/chamados/management/commands/reconciliar_chamados.py:107`, `app/chamados/management/commands/reconciliar_chamados.py:116`

**Bloqueio 2 — falta a prova do selo no commit.** Os três blobs da cópia conferem com o lado novo do diff. Isso valida o código avaliado. A linha `LEI-AKITA` no corpo do commit, exigida para pouso, fica [nao verificado]. `delta.diff:1`, `CLAUDE.md:57` [nao verificado]

### Censo dos leitores

Usei `rg` sobre os fontes da cópia porque `git grep` depende dos metadados Git, que ficam [nao verificado].

| Leitor | Autoridade que lê |
|---|---|
| Retratação S128, vigia e materialização do pai | O168 nos três. Na materialização, o destino comum continua no BUG 31. `app/chamados/reconciliador.py:591`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/chamados/services/materializacao.py:1378` |
| Executor CSF e contador de pais segurados | Chamam `pode_executar_csf` diretamente. O executor consulta antes de tentar retratar. O contador usa a trilha para selecionar candidatos e o juiz para o veredito atual. `app/ponto/management/commands/supra_juiz.py:257`, `app/ponto/management/commands/supra_juiz.py:279`, `app/chamados/juizes.py:2733` |
| `encerrar_com_retencao` e portão de rejeição | Continuam lendo `retencao_da_retratacao` pelo caminho padrão, com BUG 31. Após a retratação bem-sucedida, o Fix A reaproveita a decisão anterior. `app/chamados/reconciliador.py:541`, `app/ponto/services/justificativa.py:343`, `app/chamados/reconciliador.py:617` |
| HX | **Ainda decide sobre o pai.** Lê BUG 31 para tentar reabrir o pai fora de `VIVOS` de uma disputa aberta. Compartilha o predicado de veredito com O168 e usa o universo de crédito do BUG 31. `app/chamados/services/disputa_emissao.py:2148`, `app/chamados/juizes.py:2241`, `app/ponto/supra_juiz.py:573` |
| I12r | Lê BUG 31 e confere sua trilha. O filtro de módulo exclui o pai do brief. Se a categoria for `disputa_supervisao` e o módulo for de turno, o filtro admite o chamado. Ocorrência dessa combinação em produção [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:12`, `app/chamados/management/commands/auditar_invariantes_chamados.py:123`, `app/chamados/management/commands/auditar_invariantes_chamados.py:987`, `app/chamados/models.py:728` |

Os leitores do predicado `respostas_sem_veredito` incluem `pode_fechar` e `fechar`, o reconciliador de disputas, `validar_classe_a`, competência trancada, fila por causa, ficha e desligamento. `lastro` e `detectar_intervalo_ausente` leem `reconciliaria()` em seus recortes. `app/chamados/models.py:2086`, `app/chamados/models.py:2208`, `app/chamados/reconciliador.py:1327`, `app/chamados/management/commands/validar_classe_a.py:70`, `app/chamados/services/competencia_trancada.py:126`, `app/chamados/services/fila_por_causa.py:226`, `app/colaboradores/services/ficha.py:169`, `app/colaboradores/services/desligamento.py:185`, `app/ponto/services/lastro.py:318`, `app/ponto/management/commands/detectar_intervalo_ausente.py:139`

### RED, bordas e escopo

- **RED e mutantes.** A base e `MUT_O168_TRUE` deixam a retenção BUG 31 cortar o fluxo antes da recusa O168 e antes da chamada seca. `MUT_VIGIA_SEM_RECONCILIAR` reproduz esse corte só no vigia. `MUT_CONTRA_TODO_S128` registra quatro falhas compatíveis com a perda da retenção comum e de sua trilha. O placar registra `failures` e um GREEN. Tracebacks e patches dos mutantes ficam [nao verificado], portanto o motivo exato de cada falha executada também fica [nao verificado]. `red_placar.txt:1`, `red_placar.txt:4`, `red_placar.txt:5`, `red_placar.txt:8`, `red_placar.txt:10`, `app/chamados/tests/test_laco_hx_x_bug31.py:148`, `app/chamados/tests/test_laco_hx_x_bug31.py:169`, `app/chamados/tests/test_laco_hx_x_bug31.py:184`, `app/chamados/tests/test_laco_hx_x_bug31.py:250`
- **Disputa sem pai.** O vínculo é anulável e HX pula a disputa sem chamado-pai. Uma resposta sem veredito ainda entra pelo destino se ele for o alvo consultado. `app/chamados/models.py:1923`, `app/chamados/services/disputa_emissao.py:2152`, `app/ponto/supra_juiz.py:573`
- **Pai terminal ou respostas consumidas.** O motor barra nova transição de pai terminal. Resposta validada ou materializada sai da lista. Se ainda sobrar uma irmã com instante e texto e sem consumo, ela segura pelo O168, inclusive se o destino dela estiver vivo. A liberação por conversa ainda passa pelas demais guardas de fechamento. Execução dessas bordas com ORM [nao verificado]. `app/chamados/catalogo/motor.py:111`, `app/chamados/models.py:700`, `app/chamados/models.py:713`, `app/chamados/models.py:2072`, `app/chamados/juizes.py:1671`, `app/ponto/supra_juiz.py:573`
- **Pai de outro tipo.** Fica no BUG 31. Irmã pendente creditada ao chamado retém, e irmã consumida sai pelo mesmo predicado de veredito. `app/chamados/models.py:728`, `app/chamados/reconciliador.py:452`, `app/chamados/juizes.py:2241`, `app/chamados/models.py:2072`
- **Brief sem except.** Zero `try` e zero `except` novos no diff, conferidos pela AST dos três arquivos antes e depois. O `except Exception` preexistente do vigia absorve a exceção e incrementa `erros`; com `--alarme`, o erro entra no total que pode terminar com código 2. `delta.diff:1`, `app/chamados/management/commands/reconciliar_chamados.py:82`, `app/chamados/management/commands/reconciliar_chamados.py:116`
- **Mão dupla.** Executei `mao_unica` sobre os três caminhos do diff anexado. Retornou `False`, mão dupla. Zero caminhos protegidos de dinheiro, célula, export ou fechamento. O diff muda o encaminhamento do **fechamento de chamado** ao gate existente. Efeito em produção [nao verificado]. `delta.diff:1`, `bin/mao_unica.py:22`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `app/chamados/reconciliador.py:591`

O rodapé usa o SHA informado, o RED e o mutante do placar e `rc=1` para esta pré-verificação. Metadados do SHA [nao verificado]. `red_placar.txt:1`, `red_placar.txt:5`, `CLAUDE.md:59`

C1-BUG31: commit=f86700dfeeb50e4bca6fa25e2583370ee174999f red=vermelho mutante=morre rc=1

## 04/12 01:23 · sessao 1f72140c35ad · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: ligar as duas fontes ao RELATO, corrigir a promoção e reforçar o selo | onde: bin/gerar_inventario.py:468

O PRONTO exige regeneração automática após pouso real, com `donos ESTRUTURA: N` no topo. A cópia confirma o contador e o encaixe no timer. A regeneração após pouso real está [nao verificado]. [app/docs/BACKLOG.md:2311] [bin/gerar_inventario.py:391] [bin/relato.sh:112] [bin/hasner-relato.service:15] [nao verificado]

### Cinco bloqueios

1. **Última suíte.** O RELATO chama o gerador só com `--se-novo-deploy`. A suíte vem de `--suite` ou `INVENTARIO_SUITE`, e a unit da cópia não fornece nenhum dos dois. A autoridade do veredito da rodada é o recibo com SHA e o log do job consumidos por `bin/suite.sh`. O registro da C3 comprova um recorte histórico, com totais e classes vermelhas. O artefato vigente que entrega a última suíte por ID completo ao gerador está [nao verificado]. [bin/relato.sh:117] [bin/gerar_inventario.py:173] [bin/gerar_inventario.py:468] [bin/hasner-relato.service:15] [bin/suite.sh:630] [bin/suite.sh:643] [bin/suite.sh:661] [app/docs/RELATO.md:16371]
2. **DIFF DP.** A mesma chamada depende de `--diff-dp` ou `INVENTARIO_DIFF_DP`. A cópia cita `diff_dp_comp10.md` no despacho e `causas_diff_comp10.md` no laudo posterior. O agregado raspado vigente, seu esquema e a fonte da competência 11 estão [nao verificado]. Sem o arquivo agregado, o gerador devolve 75. Com agregado válido e uma competência em falta, emite `sem DP`. [bin/relato.sh:117] [bin/gerar_inventario.py:80] [bin/gerar_inventario.py:192] [bin/gerar_inventario.py:469] [app/docs/PROMPTS.md:3174] [app/docs/RELATO.md:16481]
3. **Promoção parcial.** O gerador troca os arquivos locais um por um. Em memória, uma falha no segundo `os.replace` deixou `nascentes.md` trocado e a lista com o carimbo antigo. No destino, simulei sucesso do gerador e falha no segundo `mv`. A lista já havia sido promovida quando o RELATO saiu com 1, antes do commit e do push. O diretório público de trabalho ficou com uma rodada mista. [bin/gerar_inventario.py:50] [bin/gerar_inventario.py:415] [bin/relato.sh:118] [bin/relato.sh:142] [bin/relato.sh:204] [nao verificado]
4. **Espera por fonte ilegível.** Ausência e histórico vazio chegam a `sem fonte` com 75. Bytes UTF-8 inválidos no histórico ou na suíte fizeram a rodada sair com 1 antes de gravar. JSON malformado também propaga a exceção do leitor. A retenção funciona nesses casos, mas o estado de espera 75 fica incompleto. [bin/gerar_inventario.py:76] [bin/gerar_inventario.py:80] [bin/gerar_inventario.py:93] [bin/gerar_inventario.py:439] [bin/gerar_inventario.py:480] [nao verificado]
5. **RED e selo de integração.** O RED anterior ao código relatado no laudo foi por script e chamada ausentes. Ele não demonstra uma rodada executável que viola a regra. O selo atual recorta o RELATO antes da raspagem geral e só procura uma ocorrência de `INVENTARIO_PATHS` depois do `git add` geral. Verifiquei que retirar somente o `git add` do inventário ou somente seus caminhos do `git commit` passa pelos predicados e deixa o bloco executado pelo selo intacto. O selo também não exercita a continuação do RELATO com gerador em 75. A ordem histórica entre aprovação do contrato, escrita do selo e implementação está [nao verificado]. [app/docs/INVENTARIO-GERADOR/r.md:13] [bin/tests/test_inventario_gerador.sh:241] [bin/tests/test_inventario_gerador.sh:277] [bin/relato.sh:195] [bin/relato.sh:205] [app/docs/RELATO.md:17566] [nao verificado]

### Conferências do restante do brief

- **Derivação e formatos.** A leitura local encontrou 64 casos em quatro módulos e sete linhas com dono `ESTRUTURA`. O gerador rejeita etiqueta ausente, incompleta ou duplicada com ID e `arquivo:linha`, cruza a suíte pelo ID completo e mantém `falha`, `erro` e `skip` explícitos. Emite lista, nascentes e `por_frente.md` da mesma rodada, com contador, carimbo e hora no topo. Carimbo igual preservou bytes e mtime na reprodução em memória. `--check` só compara. O encaixe está sob a trava existente, após o PLACAR e antes da raspagem geral. [bin/gerar_inventario.py:128] [bin/gerar_inventario.py:173] [bin/gerar_inventario.py:391] [bin/gerar_inventario.py:429] [bin/tests/test_inventario_gerador.sh:176] [bin/relato.sh:27] [bin/relato.sh:112] [nao verificado]
- **Acervo e ESPINHA-E.** As fixtures preservaram perguntas, sondas e X1/X2 em duas rodadas. O código copia o acervo que recebe e aceita qualquer acervo não vazio. A integridade do legado real está [nao verificado]. O par da ESPINHA-E mantém a ordem da grade, filtra `NO AR hoje` e usa os mesmos 12 campos em Markdown e JSON. A foto histórica e a aderência integral ao contrato de saída separado estão [nao verificado]. [bin/gerar_inventario.py:53] [bin/gerar_inventario.py:252] [bin/gerar_inventario.py:333] [bin/gerar_inventario.py:408] [bin/tests/test_inventario_gerador.sh:136] [bin/tests/test_inventario_gerador.sh:225] [app/docs/GRADE-MESTRA.md:129] [app/docs/RELATO.md:18313]
- **Os 19 mutantes do laudo.** Recriei 17 em memória. Cada um compilou e caiu pelo predicado da regra correspondente, incluindo o de escrita parcial antes da grade ilegível. No Bash, trocar a chamada por `true` passou em `bash -n` e caiu na procura da chamada. Inserir uma cópia no ramo de raspagem falha também passou em `bash -n` e alcançou o destino que o selo exige preservar. O selo integral cria fixtures em disco. A execução integral e os patches originais dos 19 mutantes estão [nao verificado]. [bin/tests/test_inventario_gerador.sh:5] [bin/tests/test_inventario_gerador.sh:115] [bin/tests/test_inventario_gerador.sh:157] [bin/tests/test_inventario_gerador.sh:176] [bin/tests/test_inventario_gerador.sh:205] [bin/tests/test_inventario_gerador.sh:225] [bin/tests/test_inventario_gerador.sh:244] [bin/tests/test_inventario_gerador.sh:295] [nao verificado]
- **RELATO com rc 75.** Na execução simulada do Bash, o ramo registrou 75, deixou os caminhos do inventário vazios, passou `RELATO.md` à raspagem geral e chegou ao push simulado. Nessa volta, o ramo de falha do gerador não copia, apaga nem inclui inventário no commit. O RELATO continua sujeito ao seu verificador de prova e às falhas da publicação geral. [bin/relato.sh:65] [bin/relato.sh:116] [bin/relato.sh:156] [bin/relato.sh:172] [bin/relato.sh:195] [bin/relato.sh:204] [nao verificado]
- **Testemunha e `except`.** O gerador lê o veredito por caso e usa `any(falha/erro)` para conferir o rc recebido. Lê o delta DP pronto e confere a unidade. O total ESTRUTURA conta as linhas emitidas, com dono lido da FILA. Há totais próprios da projeção ESPINHA-E, calculados da GRADE-MESTRA, que também alimenta o PLACAR. São **zero `try/except` novos** no diff, incluindo os heredocs Python. [bin/gerar_inventario.py:97] [bin/gerar_inventario.py:173] [bin/gerar_inventario.py:192] [bin/gerar_inventario.py:373] [bin/gerar_inventario.py:391] [bin/placar_grade.py:69] [bin/relato.sh:126] [bin/tests/test_inventario_gerador.sh:8]
- **Quem mais lê `relato.sh`.** Usei `git grep --no-index -w relato.sh` na cópia. O chamador é `hasner-relato.service`. Passaram os predicados que leem o script nos selos de CODEX-ESTADO, PLACAR e CLAUDE.md. As chamadas esperadas por CODEX-ESTADO-EVENTO e AFIRMA-COM-PROVA seguem presentes. O selo de privacidade enumera arquivos rastreados e inclui os novos quando entrarem no Git. Regressão no host vivo [nao verificado]. [bin/hasner-relato.service:15] [bin/tests/test_codex_estado.sh:100] [bin/tests/test_placar_grade.sh:210] [bin/tests/test_relato_publica_claude_md.sh:8] [bin/tests/test_codex_estado_evento.sh:28] [bin/tests/test_relato_afirma_com_prova.sh:43] [bin/tests/test_publicacao_sem_nome.sh:58]
- **LEI-AKITA.** O corpo do commit `30d1ce8d2` está [nao verificado]. A linha disponível está no laudo, usa `LEI-AKITA (...)` e traz `padrao=n/a (instrumento)`. A regra local admite esse valor para instrumento e exige `LEI-AKITA:` no corpo do commit. Para o critério explícito desta verificação, `escritor unico` consta no GLOSSÁRIO e corresponde ao desenho de um produtor para a lista. Sua presença no commit está [nao verificado]. [app/docs/INVENTARIO-GERADOR/r.md:45] [CLAUDE.md:57] [bin/tests/test_lei_akita.sh:85] [app/docs/GLOSSARIO.md:12]

_10122 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
