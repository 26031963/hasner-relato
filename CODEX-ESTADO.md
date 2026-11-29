# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 06:36** · publicado em **29/11/2026 06:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 06:36 · sessao deb0486afab4 · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c4.** A identidade do recibo fecha, e o leitor passou a executar a mesma definição de `final/` que o wrapper. Ainda ficam abertos a autoria do recibo, o recorte do digest, saídas efetivas fora da fronteira validada e lacunas nos selos. A prova real de leitura pode dar verde sem chamar o Codex. `bin/disjuntor.py:1347–1444` · `bin/codex_pergunta.sh:153–182,659–660,787–788` · `bin/tests/prova_codex_pergunta_real.sh:169–190`

Conferi a cópia em só leitura e executei apenas checagens de sintaxe e avaliações em memória. A cópia veio sem metadados Git. Hash e autoria dos commits, resultados integrais dos selos e mutantes, pouso do FERIADO, hooks ativos, logs e produção **[nao verificado]**. [nao verificado]

## BLOQUEIA

| Item do c2/ver2 | O que fecha na c4 e qual selo morde |
|---|---|
| **1. Autoria e fronteira de escrita — parcial** | A recusa ordinária de resposta e `LOGD` fora de `logs/` vale para os cinco papéis. `w2_resposta_todos` e o mutante `saidas_todos` cobram os quatro de leitura. `w2_final_reservado` e `w2_final_topologia` cobram a reserva de `final/` no wrapper. O **7e** cobra ancestral symlink com controle positivo. O **7f** cobra que o leitor siga a alteração no bloco vizinho e recuse bloco ausente. A identidade de quem gravou o recibo segue sem verificação. O merge aceita o texto correspondente de um arquivo regular, e o próprio selo fabrica esse recibo com `echo`. `bin/codex_pergunta.sh:153–182,500–502` · `bin/disjuntor.py:1370–1412,1432–1444` · `bin/tests/test_codex_pergunta.sh:500–533,856–859` · `bin/tests/test_wrapper2_lista_fechada.sh:117–128,176–205` |
| **2. Um recibo por obra e identidade com cauda — fecha** | O **7b** exige o segundo recibo e recusa o segundo digest errado. O **7d** exige o positivo `O9 (C)` e recusa recibo sem cauda, com outra cauda ou partido em duas linhas. A mensagem do merge e o recibo usam `_OBRA_TOK` e `_obra_lida`, linha a linha. `bin/disjuntor.py:167–178,626–637,1143,1308–1315,1349–1352,1408–1410,1432–1444` · `bin/tests/test_wrapper2_lista_fechada.sh:135–143,163–173` |
| **4. Recorte e gatilho do digest — parcial** | O digest usa registros Git em bytes. O **7c** agora exige dois digests de 64 caracteres para os dois nomes com bytes inválidos. Continua excluindo todo `app/docs/` e só dispara para `bin/` ou segmento `migrations/`. O 7c afirma a exclusão de `app/docs/` e põe `.gitignore` e `.claude/settings.json` junto de `bin/x.sh`. Uma mudança isolada nesses guardados continua sem recibo e sem caso que cobre essa lacuna. `bin/disjuntor.py:1347–1367,1425–1427` · `bin/tests/test_wrapper2_lista_fechada.sh:146–160` |
| **6. RED pelo motivo e por efeito — parcial** | `MUTANTE_FECHADA` exige a acusação do item removido. O bloco 4 exige mão única **pela regra de migrations** em `app/core`, com `bin/x.sh` como controle de mão dupla. O bloco 5 agora exige `None` nos positivos. `w2_git_em_bin` cobra o motivo `.git*`, e `w2_bin_link` cobra a recusa antes do executor. `w2_sem_migrate` observa chamadas aos espiões e demonstra que a chamada adulterada a Docker chega ao espião. A abertura real de escrita em `wt/bin` ainda tem apenas prova de argv e executor falso. O selo do deploy mede os portões existentes e permite restart com pendência só no mensageria, sem medir `APROVA-DIFF` antes do apply ou do restart. `bin/tests/test_wrapper2_lista_fechada.sh:47–57,72–98` · `bin/tests/test_codex_pergunta.sh:43–49,119–129,489–497,537–554,854–860` · `bin/tests/prova_codex_pergunta_real.sh:67–85,137–144` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` |

- **A fronteira valida os argumentos e deixa destinos efetivos sem a mesma guarda.** `_saidas_sob_logs` usa o caminho resolvido de `R/logs` como limite. Se esse próprio diretório for um symlink, o destino dele passa a valer como limite de escrita. A fronteira de `final/` resolve o candidato em relação a `R`, enquanto o merge exige que o destino ainda tenha a forma `R/logs/<obra>/final`. Além disso, a guarda valida `LOGD` como diretório e as escritas posteriores abrem seus filhos, como `chamadas.log` e `slot.gate`, sem conferir o destino desses arquivos. O selo novo cobre symlink na pasta da resposta e `LOGD` explicitamente fora, deixando esses dois casos sem mordida. Topologia e permissões na viva **[nao verificado]**. `bin/codex_pergunta.sh:153–179,619–625,659–660,725,787–788,846–847` · `bin/disjuntor.py:1388–1395,1432–1439` · `bin/tests/test_codex_pergunta.sh:518–533`
- **A prova real de leitura pode dar falso verde.** Quando `mktemp -d` cai fora de `R/logs`, as duas chamadas com respostas em `$T` são recusadas com rc 2. A preparação descarta essa saída, a segunda chamada só imprime o rc e o script depois atribui `rc=0`. Com a cópia ausente antes e depois, `sha` devolve `ausente` dos dois lados. A igualdade e a ausência dos arquivos intrusos podem aprovar uma prova sem executor. A prova manual fica fora do glob da régua. `bin/codex_pergunta.sh:170–182` · `bin/tests/prova_codex_pergunta_real.sh:2,169–190` · `bin/regua.sh:138–145`
- **O contador da sonda corrige o falso vermelho da mensagem e deixa chamadas passarem.** Apliquei o próprio contador em memória. O trecho atual fora do construtor dá **1**, a prosa de `_prazo_espera` dá **0**, e subshell, pipe e `r=$(codex exec -)` dão **1** cada quando literais na mesma linha. `"$CX" exec -` dá **0**, assim como `codex \` seguido de `exec -` na próxima linha. `codex exec -; codex exec -` dá **1** porque `grep -c` conta linhas. Portanto, acrescentar uma segunda chamada na mesma linha da existente pode manter o total em **1**. Prosa entre aspas contendo `; codex exec -` também dá **1**. A checagem de `--sandbox read-only` usa outro grep e não vincula a opção a cada invocação. `bin/tests/test_codex_sonda.sh:90–98` · `bin/codex_pergunta.sh:731,828–847`

## Quem escreve e quem lê

As raízes coincidem na chamada documentada a partir da principal. O wrapper usa `bin/..` para as saídas, `CODEX_VIVO` para resolver o hash e o common-dir para as vagas. O `commit-msg` instalado executa o `bin/commit_msg.sh` da casa, entrega a árvore do índice do merge ao disjuntor e, por padrão, o recibo é lido na casa do disjuntor. `HOOK_STOP_RAIZ` ou `raiz=` podem mudar a raiz dos dados do leitor. A fonte do bloco continua sendo o wrapper **ao lado do `disjuntor.py` executado**. `app/docs/MODO-CHAT-CODEX.md:6–13,24–27,60–67` · `bin/codex_pergunta.sh:89–90,109–118,533–536` · `bin/hooks.sh:73–83` · `bin/commit_msg.sh:13–24,33–41` · `bin/disjuntor.py:121,1370–1395`

| Campo ou caminho | Escritor e leitores |
|---|---|
| **`RESPOSTA`, `.novo`, `.lock`, `.id`** | O chamador escolhe o terceiro argumento. O executor escreve `.novo.<pid>` e o wrapper promove o arquivo. Em rc 0 com resposta nova, o wrapper grava `.id` em pares `chave<TAB>valor` com `obra`, `papel`, `hash`, `pid`, `fim` e `sha`. A triagem recebe o caminho explicitamente, pode criar `.lock`, toma trava compartilhada, exige `verificador` e confere o SHA da resposta. Ela grava na própria raiz de estado e usa `obra` tal como veio do sidecar. `bin/codex_pergunta.sh:100–101,766–797,833–851,907–912` · `bin/disjuntor.py:861–891,902–926` |
| **`.rc`, `.inventario`, `.recusa`** | O ramo construtor grava inventário e recusa e publica `<resposta>.rc` com `chamada=… rc=… fim=…` quando tem a trava da resposta. O disjuntor oferece a espera por `*.rc`, `rc_sem_colher` varre `logs/<obra>` e a prova real recolhe os três sidecars. O guia também grava `$D/r.rc` com outro formato, enquanto o wrapper para `$D/r.md` grava `$D/r.md.rc`. São dois sinais de fim que entram no mesmo glob. `bin/codex_pergunta.sh:623–625,789–790,853–877` · `bin/disjuntor.py:2145–2151` · `bin/rc_sem_colher.py:50–82` · `bin/tests/prova_codex_pergunta_real.sh:85–97` · `app/docs/MODO-CHAT-CODEX.md:24–31` |
| **`LOGD`, trilhas e sinal de espera** | O chamador pode definir `CODEX_LOGD`. O wrapper escreve `chamadas.log` (`ini`/`fim` por obra, hash e PID), `limite.log`, JSONL e stderr, e abre as travas de slot. `codex_limite_estado` lê os nomes fixos em `logs/codex`; estado, painel do disjuntor e retenção usam essa localização. Um `LOGD` alternativo aceito fica fora dessas leituras por padrão. O Stop lê o caminho do JSONL no `ESPERANDO` e verifica PID e avanço do arquivo. Para `PAREI` de censo, procura o wrapper de sua própria raiz pelo processo, obra e papel. `bin/codex_pergunta.sh:144,612–625,725–743,787–791,833–847,885–890` · `bin/codex_limite_estado.py:20–27,49–68` · `bin/gerar_estado.py:275–278` · `bin/disjuntor.py:2646–2657,2746–2748` · `bin/retencao_disco.py:531` · `bin/hook_stop_fila1.py:693–712,779–819,863–885` |
| **`FRONTEIRA-FINAL`, `final/`, `APROVA-DIFF`** | A definição está no wrapper. Ele executa o bloco contra os dois caminhos de saída. O disjuntor extrai o mesmo bloco e exige `(obra, True)` para a pasta composta do recibo. O guia manda o Opus final gravar a linha. `--digest-guardado` calcula o SHA, e o merge o recalcula sobre `HEAD` e a árvore recebida do hook. `APROVA_DIFF_RE` só é lida por `_aprovacoes_da_obra`. `_obra_lida` também serve aos leitores de prompt, linha do B3, `OBRA:` do merge e célula do backlog. O `CODEX_OBRA` do wrapper é outro contrato: na leitura basta estar preenchido e vai cru à trilha e ao sidecar. `app/docs/MODO-CHAT-CODEX.md:60–66` · `bin/codex_pergunta.sh:119–123,153–164,481,659–660,909–912` · `bin/disjuntor.py:612–648,1310,1347–1444,1988–2002,2979–2996` |

Nos selos, `sonda` usa a raiz do wrapper executado. `pergunta` e `n_vagas` instalam o wrapper em raízes de teste e passam resposta sob os `logs/` correspondentes. `limite` resolve `T` pela raiz do próprio **selo**, embora aceite `CODEX_PERGUNTA_ALVO`; se o alvo estiver em outra raiz, resposta e `LOGD` ficam na raiz errada. **7–7e** usam o hook real com repositório Git e raiz de recibos separados. **7f** importa o disjuntor da cópia com o wrapper alterado ao lado. A prova manual de construtor usa resposta sob `R/logs`. A de leitura fica no temporário. O loop de `test_*.sh` é da **régua**. O `pre-push` chama selos específicos e lê `LABELS` da régua para a suite. `bin/tests/test_codex_sonda.sh:10–12,46–51` · `bin/tests/test_codex_pergunta.sh:79,143–154,672–676` · `bin/tests/test_codex_n_vagas.sh:35–40,198–202,494–496` · `bin/tests/test_codex_limite.sh:7–9,24–25` · `bin/tests/test_wrapper2_lista_fechada.sh:101–116,189–205` · `bin/tests/prova_codex_pergunta_real.sh:84–91,169–182` · `bin/regua.sh:138–145` · `bin/pre-push.sh:13–19,33–42,184–199`

## FILA

- **Leis abertas (3) e (5), conforme o recorte pedido.** O recibo segue na porta do commit com `MERGE_HEAD`. Apply e restart têm guardas próprias, e as dependências decisórias continuam carregadas à parte. A migration do mensageria também segue fora da abertura executável do construtor, que libera caminhos em `app/` e `bin/`. Sua inclusão na matriz original consta do relato fornecido **[nao verificado]**. `bin/commit_msg.sh:33–43` · `bin/deploy.sh:302–317,339–343` · `docker-compose.mensageria.yml:20` · `bin/disjuntor.py:197–200` · `bin/pre-push.sh:91–92` · `bin/codex_pergunta.sh:208–219,834–838` · `mensageria/nucleo/migrations/0001_initial.py:4–9`
- **Derivação paralela e formatos.** O inventário classifica selo pelo texto da worktree **e** da base. `agente_nega` oferece ao mesmo juiz apenas o arquivo regular da sua raiz. Um selo novo ausente ali pode ser protegido pelo inventário quando aparece na cópia e ficar sem abertura de Opus se declarado sozinho. O guia também publica `r.rc` ao lado de `r.md.rc`, com formatos distintos. O BACKLOG ainda registra o falso vermelho anterior da sonda. `bin/codex_pergunta.sh:226–231,276–286` · `bin/disjuntor.py:2313–2328` · `app/docs/MODO-CHAT-CODEX.md:24–31` · `app/docs/BACKLOG.md:2504`

## SEM ACHADO

- **`_xwprep` preserva o alvo nos controles e mutantes.** Cada um recebe `M/bin`, deriva `RD` de `M/bin/..` e executa wrapper e disjuntor por esse mesmo `B`. A árvore de estado `A` e o Git fictício `$_tmp/vivo` têm funções separadas. Há uso de `$R/bin` no passe-base deliberado. Nos controles e mutantes, `$R/bin` fornece os arquivos a copiar, e a execução do alvo usa `M/bin`. O `cx12` verifica o sidecar preso e `b3cx_resposta_trava` verifica a espera, a triagem sob trava e a resposta velha sem novo `.id`. Resultados integrais desses casos **[nao verificado]**. `bin/tests/test_disjuntor.sh:1322–1336,1362–1371,1549–1567,1617–1655,1738`
- **Segundo juiz, relógio, ordem de trava e `except`.** Uma função decide a geometria de `final/`, e um validador normaliza a identidade do recibo e do merge. O CLI lê o relógio na borda e o passa ao B3. A guarda nova antecede a vaga e a trava da resposta, e a triagem usa a mesma trava para ler o par. A leitura e compilação do bloco deixam erros subirem, e o hook recusa qualquer rc diferente de zero. A falha de append do `fim` ainda pode ficar silenciosa no wrapper, em trecho preexistente. Corridas efetivas, suite inteira verde, Opus final desta árvore e cumprimento do pré-requisito de pouso **[nao verificado]**. `bin/codex_pergunta.sh:153–182,500–502,619–631,766–795` · `bin/disjuntor.py:626–637,885–899,1326–1331,1370–1385,2985–2996` · `bin/commit_msg.sh:39–41` · `CLAUDE.md:447–457`

## 29/11 05:01 · sessao 21da500e177c · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

O item (A) fica demonstrado para cada empresa em que `G_IGUAL=sim` e o SHA-256 de `TG_PAI_CURA` é igual. A igualdade de `G` confere os IDs dos colaboradores, os IDs dos mensais e um SHA-256 dos demais campos gravados de cada mensal. `entra` registra o veredito da classificação. A montagem aplica `STATUS_NO_TXT`, e os registros `10` e `11` mostram o que foi emitido. Os totais contam diferenças de registros, com multiplicidade. Uma troca de valor ou data na mesma chave conta uma vez. Uma mudança só de ordem aparece no hash do bloco. `app/ponto/services/fechamento.py:659–677,1880–1886` `app/folha/export.py:539–567,780–838,857–882` `diff_txt.py:58–69`

Validei os dois scripts em memória, com dados sintéticos e as funções de layout e hash da cópia. A execução no banco sombra, a árvore pai e os resultados reais de (A) ficam [nao verificado]. `app/folha/export.py:224–307,539–567`

| Chamada ou contrato | Cura `6a5519eb` | Pai `6b0c2d19` |
|---|---|---|
| `competencia_entregue(..., registro=True)` | `app/folha/export.py:649–687`, `app/folha/models.py:192–226` | [nao verificado] |
| `Empresa.objects.get`, `universo_da_competencia`, consulta e construção do `FechamentoMensal` destacado | `app/colaboradores/models.py:40`, `app/ponto/services/fechamento.py:444–507,615–620,659–677,1880–1886`, `app/ponto/models.py:398–485` | [nao verificado] |
| `classificar_export` e `montar_linhas_export` com os mesmos objetos | `app/folha/export.py:783–838,857–882`, `app/folha/views.py:215–220,270–276` | [nao verificado] |
| `_feriado_no_mensal`, corte de vigência e detecção de `empresas_com_competencia_guardada` | `app/folha/export.py:383–397,1123–1128`, `app/ponto/services/fechamento.py:1688–1700` | [nao verificado] |
| `recalcular_fechamento_mes` para `T`, com propagação de erro | `app/ponto/services/fechamento.py:528–553,659–677,1397–1409`, `sonda_txt.py:54–71` | [nao verificado] |
| `validar_layout_dominio`, `partes_da_linha`, `conteudo_do_txt` e `hash_do_txt` | `app/folha/export.py:224–307,539–567` | [nao verificado] |
| `schema_context`, `transaction.atomic`, cursor e `freeze_time` | Envelope do anexo `sonda_txt.py:5–7,98–119` | Execução [nao verificado] |

### `sonda_txtg.py`

```python
import json
import logging
import sys
from datetime import datetime
from decimal import Decimal
from hashlib import sha256

from django.db import connection, transaction
from django_tenants.utils import schema_context
from freezegun import freeze_time

from colaboradores.models import Empresa
from folha import export
from ponto.models import FechamentoMensal
from ponto.services import fechamento

MES, ANO = 9, 2026
EMPRESAS = (2, 3, 4)
INSTANTE = "2026-11-29T12:00:00-03:00"


def out(tag, **campos):
    print("J " + json.dumps(dict(tag=tag, **campos), sort_keys=True), flush=True)


def codificar_valor(valor):
    if isinstance(valor, Decimal):
        return str(valor)
    if isinstance(valor, datetime):
        return valor.isoformat(timespec="microseconds")
    raise TypeError(f"Tipo de campo nao previsto: {type(valor).__name__}")


def ler_g(eid):
    ids = set(fechamento.universo_da_competencia(MES, ANO, empresa_id=eid)
              .order_by().values_list("pk", flat=True))
    gravados = FechamentoMensal.objects.filter(
        mes=MES, ano=ANO, colaborador_id__in=ids,
    ).select_related("colaborador")

    g, foto = [], {}
    for gravado in gravados:
        cid = gravado.colaborador_id
        if cid in foto:
            raise ValueError(f"emp={eid}: mensal duplicado para colab_id={cid}")
        valores = {
            campo.attname: getattr(gravado, campo.attname)
            for campo in gravado._meta.concrete_fields
            if not campo.primary_key and campo.name != "colaborador"
        }
        g.append(FechamentoMensal(colaborador=gravado.colaborador, **valores))
        serializado = json.dumps(valores, default=codificar_valor, sort_keys=True,
                                 separators=(",", ":"))
        codigo = (gravado.colaborador.codigo_dominio or "").strip()
        foto[cid] = dict(mensal_id=gravado.pk, status=gravado.status,
                         matricula=codigo.zfill(10) if codigo else None,
                         sha256_valores=sha256(serializado.encode("utf-8")).hexdigest())
    return g, foto


def conferir_ramo_historico(eid):
    seletor = getattr(export, "_feriado_no_mensal", None)
    if seletor is not None:
        novo_ramo = seletor(MES, ANO, eid)
    else:
        corte = getattr(export, "_FERIADO_CLASSIFICADO_NO_MENSAL", None)
        novo_ramo = corte is not None and (ANO, MES) >= corte
    if novo_ramo:
        raise ValueError(f"TG emp={eid}: competencia fora do ramo historico")


def emitir_txt(tag, eid, linhas, entra_ids):
    erros = export.validar_layout_dominio(linhas)
    if erros:
        raise ValueError(f"{tag} emp={eid}: layout invalido ({len(erros)}): {erros[0]}")

    conteudo = export.conteudo_do_txt(linhas)
    out(tag + "_HASH", emp=eid, estado="ok", sha256=export.hash_do_txt(conteudo),
        n_linhas=len(linhas), ids_entra=sorted(entra_ids))
    dono = None
    for pos, linha in enumerate(linhas, 1):
        parte = export.partes_da_linha(linha)
        if parte is None:
            raise ValueError(f"{tag} emp={eid} linha={pos}: registro desconhecido")
        if parte["reg"] == "10":
            dono = dict(matricula=parte["matricula"], rubrica=parte["rubrica"])
            out(tag, emp=eid, reg="10", linha=linha, valor=parte["valor"], **dono)
        elif parte["reg"] == "11" and dono is not None and dono["rubrica"] == "8792":
            out(tag, emp=eid, reg="11", linha=linha, data=parte["data"], **dono)
        else:
            raise ValueError(f"{tag} emp={eid} linha={pos}: registro sem dono ou invalido")


def montar(empresa, mensais):
    itens = export.classificar_export(empresa, MES, ANO, fechamentos=mensais)
    linhas, entra_ids = export.montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=mensais,
    )
    return itens, linhas, entra_ids


def medir_empresa(eid, tem_guarda):
    vigente = export.competencia_entregue(eid, MES, ANO, registro=True)
    if vigente is None:
        out("empresa", emp=eid, vigente_id=None, n_g=0)
        return

    empresa = Empresa.objects.get(pk=eid)
    conferir_ramo_historico(eid)
    g, foto = ler_g(eid)
    itens, linhas, entra_ids = montar(empresa, g)
    ids_classificados = {item["colaborador_id"] for item in itens}
    if len(ids_classificados) != len(itens) or ids_classificados != foto.keys():
        raise ValueError(f"TG emp={eid}: classificacao nao cobre G uma vez por colab")

    out("empresa", emp=eid, vigente_id=vigente.pk, n_g=len(g))
    for cid, valores in sorted(foto.items()):
        out("G", emp=eid, colab_id=cid, entra=cid in entra_ids, **valores)
    emitir_txt("TG", eid, linhas, entra_ids)

    if tem_guarda:
        mensais = list(fechamento.recalcular_fechamento_mes(
            MES, ANO, empresa_id=eid, somente_leitura=True, retornar_objeto=True,
            propagar_falha=True,
        ).values())
        _, linhas_t, entra_t = montar(empresa, mensais)
        emitir_txt("T", eid, linhas_t, entra_t)


def main():
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise RuntimeError("A sonda exige banco sombra, schema juliani e READ ONLY")

        nivel = logging.root.manager.disable
        logging.disable(sys.maxsize)
        try:
            with freeze_time(INSTANTE):
                tem_guarda = callable(getattr(fechamento, "empresas_com_competencia_guardada", None))
                out("rodada", mes=MES, ano=ANO, instante=INSTANTE, guarda=tem_guarda)
                for eid in EMPRESAS:
                    medir_empresa(eid, tem_guarda)
        finally:
            logging.disable(nivel)
    out("fim")


main()
```

### `diff_txtg.py`

```python
import json
import sys
from collections import Counter, defaultdict
from hashlib import sha256
from itertools import zip_longest

EMPRESAS = (2, 3, 4)
RODADA = (9, 2026, "2026-11-29T12:00:00-03:00")
TAGS_HASH = {"TG_HASH": "TG", "T_HASH": "T"}
REGISTROS = ("10", "11")
NAO_VERIFICADO = "[nao verificado]"


def guardar_unico(destino, chave, d, caminho):
    if chave in destino:
        raise ValueError(f"{caminho}: registro duplicado tag={d['tag']} chave={chave}")
    destino[chave] = d


def ler(caminho):
    rodada, fim = None, False
    empresas, hashes = {}, {}
    g, linhas = defaultdict(dict), defaultdict(list)
    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if not linha.startswith("J "):
                continue
            d = json.loads(linha[2:])
            tag = d["tag"]
            if fim:
                raise ValueError(f"{caminho}: registro apos fim")
            if tag == "fim":
                fim = True
                continue
            if tag == "rodada":
                if rodada is not None:
                    raise ValueError(f"{caminho}: rodada duplicada")
                rodada = (d["mes"], d["ano"], d["instante"], d["guarda"])
                continue

            emp = d["emp"]
            if emp not in EMPRESAS:
                raise ValueError(f"{caminho}: empresa fora do escopo {emp}")
            if tag == "empresa":
                guardar_unico(empresas, emp, d, caminho)
            elif tag == "G":
                guardar_unico(g[emp], d["colab_id"], d, caminho)
            elif tag in TAGS_HASH:
                guardar_unico(hashes, (TAGS_HASH[tag], emp), d, caminho)
            elif tag in ("TG", "T") and d["reg"] in REGISTROS:
                linhas[tag, emp].append(d)
            else:
                raise ValueError(f"{caminho}: registro invalido tag={tag} emp={emp}")

    if (not fim or rodada is None or rodada[:3] != RODADA
            or type(rodada[3]) is not bool or set(empresas) != set(EMPRESAS)):
        raise ValueError(f"{caminho}: rodada incompleta ou fora do escopo")

    vigentes = {emp for emp, meta in empresas.items() if meta["vigente_id"] is not None}
    blocos = ("TG", "T") if rodada[3] else ("TG",)
    esperados = {(tag, emp) for emp in vigentes for tag in blocos}
    if set(hashes) != esperados or set(linhas) - esperados or set(g) - vigentes:
        raise ValueError(f"{caminho}: blocos incompletos ou fora do escopo")

    for emp, meta in empresas.items():
        if meta["n_g"] != len(g[emp]):
            raise ValueError(f"{caminho}: n_g inconsistente emp={emp}")
    for (tag, emp), meta in hashes.items():
        registros = linhas[tag, emp]
        # Reconstrói os mesmos bytes a partir dos registros J, na ordem de emissão.
        conteudo = "".join(d["linha"] + "\r\n" for d in registros)
        if (meta["estado"] != "ok" or meta["n_linhas"] != len(registros)
                or meta["sha256"] != sha256(conteudo.encode("utf-8")).hexdigest()):
            raise ValueError(f"{caminho}: hash ou contagem invalida bloco={tag} emp={emp}")
        ids_entra = meta["ids_entra"]
        if len(ids_entra) != len(set(ids_entra)):
            raise ValueError(f"{caminho}: ids_entra duplicados bloco={tag} emp={emp}")
        if tag == "TG" and set(ids_entra) != {cid for cid, d in g[emp].items() if d["entra"]}:
            raise ValueError(f"{caminho}: ids_entra de TG nao conferem com G emp={emp}")
    return empresas, g, hashes, linhas


def sim_nao(igual):
    return "sim" if igual else "nao"


def comparar_g(emp, pai, cura):
    ids_pai = {cid: d["mensal_id"] for cid, d in pai.items()}
    ids_cura = {cid: d["mensal_id"] for cid, d in cura.items()}
    valores_pai = {cid: d["sha256_valores"] for cid, d in pai.items()}
    valores_cura = {cid: d["sha256_valores"] for cid, d in cura.items()}
    ids_iguais = ids_pai == ids_cura
    valores_iguais = valores_pai == valores_cura
    print(f"emp={emp} G_IGUAL={sim_nao(ids_iguais and valores_iguais)} "
          f"G_IDS_IGUAIS={sim_nao(ids_iguais)} G_VALORES_IGUAIS={sim_nao(valores_iguais)} "
          f"n_g_pai={len(pai)} n_g_cura={len(cura)}")


def agrupar(registros):
    grupos = defaultdict(Counter)
    for d in registros:
        chave = (d["matricula"], d["rubrica"], d["reg"])
        grupos[chave][d["linha"]] += 1
    return grupos


def comparar_txt(rotulo, emp, hash_a, linhas_a, hash_b, linhas_b):
    a, b = hash_a["sha256"], hash_b["sha256"]
    print(f"emp={emp} {rotulo} HASH_IGUAL={sim_nao(a == b)} antes={a} depois={b}")
    entra_a, entra_b = set(hash_a["ids_entra"]), set(hash_b["ids_entra"])
    print(f"emp={emp} {rotulo} ENTRA", json.dumps({
        "so_antes": sorted(entra_a - entra_b), "so_depois": sorted(entra_b - entra_a),
    }))
    grupos_a, grupos_b = agrupar(linhas_a), agrupar(linhas_b)
    contagem = Counter()
    for chave in sorted(grupos_a.keys() | grupos_b.keys()):
        matricula, rubrica, reg = chave
        antes = grupos_a.get(chave, Counter())
        depois = grupos_b.get(chave, Counter())
        removidas = sorted((antes - depois).elements())
        adicionadas = sorted((depois - antes).elements())
        for velha, nova in zip_longest(removidas, adicionadas):
            print(rotulo, f"REG{reg}", json.dumps([emp, matricula, rubrica, velha, nova]))
            contagem[reg] += 1
    print(f"emp={emp} {rotulo} DIFF_10={contagem['10']} DIFF_11={contagem['11']}")
    return sum(contagem.values())


def main(pai_out="txtg_pai.out", cura_out="txtg_cura.out"):
    ep, gp, hp, lp = ler(pai_out)
    ec, gc, hc, lc = ler(cura_out)
    diff_tg = diff_t = comparaveis_tg = comparaveis_t = 0
    for emp in EMPRESAS:
        tg, t = ("TG", emp), ("T", emp)
        if tg in hp and tg in hc:
            comparar_g(emp, gp[emp], gc[emp])
            diff_tg += comparar_txt("TG_PAI_CURA", emp, hp[tg], lp[tg], hc[tg], lc[tg])
            comparaveis_tg += 1
        else:
            print(f"emp={emp} G_IGUAL={NAO_VERIFICADO} TG_HASH_IGUAL={NAO_VERIFICADO} "
                  f"vigente_pai={ep[emp]['vigente_id']} vigente_cura={ec[emp]['vigente_id']}")

        if t in hc:
            diff_t += comparar_txt("TCURA_TGCURA", emp, hc[t], lc[t], hc[tg], lc[tg])
            comparaveis_t += 1

    n = len(EMPRESAS)
    print(f"EMPRESAS_COMPARAVEIS_TG_PAI_CURA={comparaveis_tg}/{n}")
    print(f"EMPRESAS_COMPARAVEIS_TCURA_TGCURA={comparaveis_t}/{n}")
    print(f"DIFF_TG_PAI_CURA={diff_tg}")
    print(f"DIFF_TCURA_TGCURA={diff_t}")


if __name__ == "__main__":
    main(*sys.argv[1:])
```

## 29/11 04:54 · sessao 6c1c842ba762 · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

**O `T0` da cura usa um recorte diferente do da guarda.** A sonda chama `montar_linhas_export` sem injetar mensais. Na cópia, a classificação consulta todos os mensais gravados da empresa e da competência, e o montador consulta essa mesma base com o filtro `STATUS_NO_TXT`. A guarda parte dos IDs de `universo_da_competencia` das empresas com vigente e busca os mensais gravados desses IDs. A igualdade efetiva entre os conjuntos da rodada está [nao verificado]. No pai, a sonda faz a mesma chamada sem injeção. O recorte que o exportador do pai efetivamente consultou está [nao verificado]. `sonda_txt.py:54–71` `app/folha/export.py:780,807–816,877–882` `app/ponto/services/fechamento.py:615–620,659–677,1662–1668,1688–1700`

**Para (A) medir a mesma fonte guardada**, fixe por empresa com vigente o conjunto de mensais gravados de 09/2026 cujos `colaborador_id` pertencem ao universo da guarda. Aplique esse mesmo conjunto, com os mesmos valores gravados, aos dois lados **antes** da classificação e da montagem pelo ramo histórico. Preserve todos os status na entrada da classificação e deixe `STATUS_NO_TXT` para o montador. O filtro é pelo ID do colaborador no mensal gravado. Uma interseção dos IDs que já entraram descartaria justamente as entradas e saídas que (A) precisa detectar. `app/ponto/services/fechamento.py:490–507,615–620,659–677` `app/folha/export.py:807–838,868–882,1123–1128`

A saída existente permite comparar os `10`, os `11` e os SHA-256 dos blocos inteiros. Em `T`, os IDs que entram vêm de `H` com `status="entra"`. Em `T0`, há só `n_entra`. Em `V`, há as matrículas com registro quando o conteúdo é legível. Faltam a correspondência ID–matrícula e o conteúdo bruto para aplicar o recorte e calcular seu SHA-256 a partir desses `.out`. O aval de (A) sobre a fonte guardada e os totais da rodada ficam [nao verificado]. `sonda_txt.py:34–50,62–95` `app/folha/export.py:224–255,539–567,807–838`

O comparador usa o `V` da cura como referência comum de (C) e mostra a igualdade dos hashes de `V` entre as duas saídas. Cada total final soma as diferenças de registros `10` e `11` nas empresas comparáveis. Uma troca de valor ou data conta uma vez, como no comparador original. `diff_txt.py:58–69,85–104` `sonda_txt.py:73–87`

```python
# diff_txt0.py
import json
import sys
from collections import Counter, defaultdict
from itertools import zip_longest

EMPRESAS = (2, 3, 4)
BLOCOS = ("T", "T0", "V")
TAGS_HASH = {tag + "_HASH": tag for tag in BLOCOS}
CAMPO_POR_REG = {"10": "valor", "11": "data"}
NAO_VERIFICADO = "[nao verificado]"


def ler(caminho):
    universo, n_entra, hashes = {}, {}, {}
    linhas = defaultdict(lambda: defaultdict(Counter))
    ids_entram_t = defaultdict(set)
    rodada = None
    fim = False
    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if not linha.startswith("J "):
                continue
            d = json.loads(linha[2:])
            tag = d["tag"]
            if fim:
                raise ValueError(f"{caminho}: registro apos fim")
            if tag == "fim":
                fim = True
            elif tag == "rodada":
                if rodada is not None:
                    raise ValueError(f"{caminho}: rodada duplicada")
                rodada = (d["mes"], d["ano"], d["instante"])
            elif tag == "universo":
                emp = d["emp"]
                ids = frozenset(d["ids"])
                if len(ids) != d["n"] or emp in universo:
                    raise ValueError(f"{caminho}: universo invalido na emp={emp}")
                universo[emp] = ids
                n_entra["T", emp] = d["n_entra"]
            elif tag == "universo0":
                chave = ("T0", d["emp"])
                if chave in n_entra:
                    raise ValueError(f"{caminho}: universo0 duplicado {chave}")
                n_entra[chave] = d["n_entra"]
            elif tag in TAGS_HASH:
                chave = (TAGS_HASH[tag], d["emp"])
                if chave in hashes:
                    raise ValueError(f"{caminho}: hash duplicado {chave}")
                hashes[chave] = d
            elif tag in BLOCOS:
                reg = d["reg"]
                chave = (d["matricula"], d["rubrica"], reg)
                linhas[tag, d["emp"]][chave][d[CAMPO_POR_REG[reg]]] += 1
            elif tag == "H" and d["tipo"] == "classificacao" and d["status"] == "entra":
                ids = ids_entram_t[d["emp"]]
                if d["colab"] in ids:
                    raise ValueError(f"{caminho}: ID entra duplicado na emp={d['emp']}")
                ids.add(d["colab"])

    esperadas = {(tag, emp) for tag in BLOCOS for emp in EMPRESAS}
    esperadas_n_entra = {(tag, emp) for tag in ("T", "T0") for emp in EMPRESAS}
    if (not fim or rodada is None or rodada[:2] != (9, 2026)
            or set(universo) != set(EMPRESAS) or set(hashes) != esperadas
            or set(n_entra) != esperadas_n_entra or set(linhas) - esperadas
            or set(ids_entram_t) - set(EMPRESAS)):
        raise ValueError(f"{caminho}: saida incompleta ou fora do escopo")

    for chave, meta in hashes.items():
        tag, emp = chave
        registros = linhas[chave]
        n = sum(sum(c.values()) for c in registros.values())
        if n != meta["n_linhas"]:
            raise ValueError(f"{caminho}: contagem de registros inconsistente {chave}")
        if meta["estado"] == "ok":
            if not meta["sha256"]:
                raise ValueError(f"{caminho}: SHA-256 ausente {chave}")
        elif tag != "V" or n or meta["sha256"] is not None:
            raise ValueError(f"{caminho}: bloco em estado invalido {chave}")
        if tag == "T" and len(ids_entram_t[emp]) != n_entra[chave]:
            raise ValueError(f"{caminho}: contagem de IDs entra inconsistente {chave}")
        meta["registros"] = registros
        meta["n_entra"] = n_entra.get(chave, NAO_VERIFICADO)
        meta["ids_entram"] = sorted(ids_entram_t[emp]) if tag == "T" else NAO_VERIFICADO
    return rodada, universo, hashes


def sim_nao(igual):
    return "sim" if igual else "nao"


def imprimir_diff(rotulo, emp, antes, depois):
    contagem = Counter()
    for chave in sorted(antes.keys() | depois.keys()):
        matricula, rubrica, reg = chave
        a = antes.get(chave, Counter())
        b = depois.get(chave, Counter())
        for velho, novo in zip_longest(sorted((a - b).elements()),
                                       sorted((b - a).elements())):
            tipo = "LINHA" if reg == "10" else "DATA"
            print(rotulo, tipo, json.dumps([emp, matricula, rubrica, velho, novo]))
            contagem[reg] += 1
    return contagem


def imprimir_hash(rotulo, emp, antes, depois):
    comparavel = antes["estado"] == depois["estado"] == "ok"
    a, b = antes["sha256"], depois["sha256"]
    igual = sim_nao(a == b) if comparavel else "incomparavel"
    print(f"emp={emp} {rotulo} HASH_IGUAL={igual} sha256_antes={a} sha256_depois={b} "
          f"estado_antes={antes['estado']} estado_depois={depois['estado']}")
    return comparavel


def comparar(rotulo, emp, antes, depois):
    print(f"emp={emp} {rotulo} ENTRA", json.dumps({
        lado: {"n_entra": bloco["n_entra"], "ids": bloco["ids_entram"]}
        for lado, bloco in (("antes", antes), ("depois", depois))
    }))
    if not imprimir_hash(rotulo, emp, antes, depois):
        print(f"emp={emp} {rotulo} REGISTROS=incomparavel")
        return None

    a, b = antes["registros"], depois["registros"]
    ma = {mat for mat, _, reg in a if reg == "10"}
    mb = {mat for mat, _, reg in b if reg == "10"}
    print(f"emp={emp} {rotulo} MATRICULAS_COM_REG10", json.dumps({
        "n_antes": len(ma), "n_depois": len(mb),
        "so_antes": sorted(ma - mb), "so_depois": sorted(mb - ma),
    }))
    contagem = imprimir_diff(rotulo, emp, a, b)
    print(f"emp={emp} {rotulo} DIFF_10={contagem['10']} DIFF_11={contagem['11']}")
    return contagem


def main(pai_out="txt_pai.out", cura_out="txt_cura.out"):
    rp, up, pai = ler(pai_out)
    rc, uc, cura = ler(cura_out)
    if rp != rc:
        raise ValueError("Competencia ou instante diferente entre pai e cura")

    totais = defaultdict(Counter)
    comparaveis = Counter()
    rotulos = ("T0_PAI_CURA", "TCURA_T0CURA", "T0PAI_V", "T0CURA_V")
    for emp in EMPRESAS:
        print(f"emp={emp} UNIVERSO_IGUAL={sim_nao(up[emp] == uc[emp])} "
              f"n_pai={len(up[emp])} n_cura={len(uc[emp])}")
        t0_pai, t0_cura = pai["T0", emp], cura["T0", emp]
        v = cura["V", emp]
        imprimir_hash("V_PAI_CURA", emp, pai["V", emp], v)
        pares = ((t0_pai, t0_cura), (cura["T", emp], t0_cura), (t0_pai, v), (t0_cura, v))
        for rotulo, (antes, depois) in zip(rotulos, pares):
            contagem = comparar(rotulo, emp, antes, depois)
            if contagem is not None:
                totais[rotulo].update(contagem)
                comparaveis[rotulo] += 1

    for rotulo in rotulos:
        total = totais[rotulo]
        print(f"{rotulo} DIFF_10={total['10']} DIFF_11={total['11']} "
              f"EMPRESAS_COMPARAVEIS={comparaveis[rotulo]}/{len(EMPRESAS)}")
    print(f"DIFF_T0_PAI_CURA={sum(totais['T0_PAI_CURA'].values())}")
    print(f"DIFF_TCURA_T0CURA={sum(totais['TCURA_T0CURA'].values())}")
    print(f"DIFF_T0CURA_V={sum(totais['T0CURA_V'].values())}")


if __name__ == "__main__":
    main(*sys.argv[1:])
```

## 29/11 04:50 · sessao d9b81b77a2f7 · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

### 1. SEM ACHADO — Fonte do TXT da 09

- **Pai (`T`).** A sonda chama `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)` e injeta o retorno na classificação e na montagem. Os anexos são compatíveis com recálculo em memória no pai. O ramo exato de `6b0c2d19` está [nao verificado]. Na cópia da cura, o caminho que calcula fora da guarda também pode usar o mensal gravado como base do objeto antes de preencher os campos apurados. `sonda_txt.py:54–68` `m9_pai_cura_head.txt:1–9` `app/ponto/services/fechamento.py:1045–1048,1069–1075,1231–1237`
- **Cura (`T`).** A mesma chamada, para a 09 das empresas com exportação vigente, devolve cópias destacadas dos `FechamentoMensal` gravados. A guarda roda sobre os IDs do universo, devolve os mensais existentes e tira esses colaboradores da apuração. A montagem recebe essa lista e aplica o ramo histórico do 59-A. `difftxt_pai_cura.txt:147,401,457` `app/ponto/services/fechamento.py:37–51,659–677,1688–1700,1880–1886` `app/folha/export.py:388–397,807–824,1123–1128`
- **Quem grava e quem lê.** `recalcular_fechamento_mes` grava os números do mensal no modo de escrita e veta a escrita nas empresas guardadas. `classificar_export` e `montar_linhas_export` leem a lista injetada ou consultam o mensal diretamente, como em `T0`. A geração pela tela usa a lista da leitura e grava o arquivo em `ExportacaoDominio.registrar`. `V` lê o `conteudo` desse registro vigente. O histórico também serve esse conteúdo no download. `app/ponto/services/fechamento.py:971–979,1231–1245,1261–1291` `app/folha/export.py:811–816,877–882` `app/folha/views.py:215–220,273–276,303–308,575–589` `app/folha/models.py:174–187` `sonda_txt.py:69–87`

### 2. FILA — Origem das diferenças por rubrica

A contagem abaixo usa os registros `10` impressos no anexo. O comparador agrupa por empresa, matrícula, rubrica e tipo de registro. Uma troca de valor pode ocupar uma única linha do DIFF. As datas do registro `11` têm contagem própria. `diff_txt.py:31–40,58–69` `difftxt_pai_cura.txt:1–469` `app/folha/export.py:224–255`

| Rubrica | PAI_CURA | VIGENTE_CURA | Fonte na montagem |
|---|---:|---:|---|
| `0025` | 43 | 36 | Adicional noturno de `horas_noturnas`. O subconjunto de HE100 noturna é outro campo. `app/folha/export.py:441–461` |
| `0243` | 16 | 80 | Intrajornada indenizada de `horas_intra_indenizada`. `app/folha/export.py:462` `app/folha/tests/test_sm1_monster_export.py:72–83` |
| `8069` | 85 | 32 | Atraso mais saída antecipada. Um total zero deixa de emitir linha. `app/folha/export.py:400–416,463–466,824–831` |
| `8792` | 0 | 20, mais 86 datas | Ausências aprovadas que descontam, recortadas à janela. O registro `10` traz a quantidade e os `11` trazem as datas. `app/folha/export.py:71–92,169–185,215–220,832–836` |
| `0200` | 24 | 28 | Pode receber HE100 de feriado, sujeita ao 59-A histórico, e folga trabalhada conforme o mapa da empresa. `app/folha/export.py:437–460,824–831,1087–1094` |
| `0150` e `0270` | 0 | 3 | Uma inclusão `0150` e duas saídas `0270`. Na empresa 4, as duas saídas têm valores iguais às inclusões `0243` nas mesmas matrículas, padrão compatível com troca de vínculo de rubrica. O cadastro histórico que produziu o vigente está [nao verificado]. `difftxt_pai_cura.txt:149–377,459–462` `app/folha/export.py:1087–1094` `app/folha/tests/test_sm1_monster_export.py:72–83` |
| **Total** | **168, zero datas** | **199, mais 86 datas** | `difftxt_pai_cura.txt:467–469` |

Na cura, a execução do motor sobre os mensais guardados contribui **zero por construção**. A retirada do suprimido atua na HE100 da dobra quando o motor roda. As 168 diferenças atravessam a troca de fonte, inclusive as 24 da `0200`, que incluem 23 entradas e uma redução. A parcela isolada da obra nessas 168 linhas está [nao verificado]. As 199 linhas e 86 datas comparam a foto entregue com a montagem atual, que consulta também ausências, cadastro e rubricas. O motivo de cada entrada ou saída do vigente está [nao verificado]. `app/ponto/services/fechamento.py:659–676` `app/ponto/motor_calculo_v2.py:753–765,1942–1947` `app/folha/export.py:807–836,1071–1094` `difftxt_pai_cura.txt:1–469`

### 3. BLOQUEIA — O DIFF exigido para a 09 segue sem medida

O anexo mede `T_pai × T_cura` com a troca de fonte e `V × T_cura` com a foto entregue. Ele confirma igualdade dos hashes de `V` nas três empresas. A sonda também emite `T0`, mas o comparador só lê `T` e `V`. Portanto, o **DIFF da montagem sobre a mesma fonte guardada** está [nao verificado]. A prova no código cobre a leitura do mensal guardado e o ramo histórico. `aval_comp09.txt:1` `sonda_txt.py:58–87` `diff_txt.py:31–45` `difftxt_pai_cura.txt:147,401,457` `app/ponto/tests/test_feriado_um_juiz.py:64–91` `app/folha/tests/test_export_59a.py:99–134`

**Sonda que mede o aval.** Nas duas árvores, usar o mesmo dump, o mesmo instante e transação `READ ONLY`. Confirmar as empresas guardadas pelo juiz de vigência e montar dos dois lados com o **mesmo conjunto de mensais gravados no universo da guarda**, passando-o à classificação e ao montador histórico. Comparar os IDs que entram, os registros `10` e `11` e o hash do conteúdo. `T0_pai × T0_cura` mede a consulta direta ao gravado e serve como controle. Ele só representa o caminho guardado se o conjunto de mensais coincidir com o recorte da guarda. `sonda_txt.py:69–71,98–115` `app/ponto/services/fechamento.py:615–620,659–677,1688–1700` `app/folha/export.py:681–687,807–836,1123–1128`

### 4. SEM ACHADO — O 690 → 577 é do retorno mensal

O `m9` registra 113 chaves mensais a menos, distribuídas em **99 na empresa 2, 12 na 3 e 2 na 4**. O código começa no universo cadastral e, para empresa guardada, só insere no retorno quem tem mensal gravado. A sonda de TXT, por sua vez, conta os IDs de `universo_da_competencia` antes dessa seleção e mostra **538 + 130 + 22 = 690** em ambos os lados da sua rodada. A queda do `m9` é explicada pelo recorte do retorno da guarda. A conferência dos 113 IDs contra as linhas gravadas do dump do `m9` está [nao verificado]. `m9_pai_cura_head.txt:1–9` `difftxt_pai_cura.txt:1–2,378,451` `sonda_txt.py:56–67` `app/ponto/services/fechamento.py:490–507,659–677,1430–1433`

### 5. SEM ACHADO — Mesmo delta de frota da c8 em m10/m11

Os anexos coincidem no universo, nos deltas mensais e por colaborador, nos dias G, nos blocos P e no vigia de minuto em duas rubricas. Em m11, `cartao_x_txt` sobe **+2 nas duas rodadas**, de `6 → 8` na c8 e de `0 → 2` na c11p. O código conta colaboradores divergentes em toda a competência, comparando o resumo do cartão com valores do mensal gravado. `medir()` repete esse total para cada empresa, copia-o em `falhas_da_competencia` e soma-o às falhas próprias. Isso explica as outras linhas de contadores que acompanham o deslocamento de seis. Os seis já aparecem no pai da rodada c8. Quais colaboradores, rubricas ou dados de entrada explicam esse patamar estão [nao verificado]. O anexo sustenta a igualdade do **delta** pedido pelo B3 nesses dois meses. `aval_b3.txt:1` `diff_m10.txt:1–43` `difffrota_m10_pai_cura.txt:1–43` `diff_m11.txt:1–104` `difffrota_m11_pai_cura.txt:1–104` `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51–75` `app/relatorios/cartao_pela_celula.py:250–278` `app/folha/porta_export.py:679–685,777–779`

## 29/11 03:58 · sessao 8bca111d244d · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**1. As duas falhas do c10 têm substitutas mais fortes para o contrato vigente.** O selo mantém a posição e a condição do Reabrir no modal, verifica que as duas telas alcançam o parcial e exige o mesmo verbo exato no HTML renderizado. O teste de UI troca a busca por `APAGA` e pelo nome do filtro no fonte pela inspeção dos dois formulários. A garantia literal de dizer `APAGA` saiu. A garantia de anunciar o efeito e a quantidade ficou mais forte: o texto diz que as respostas saem da pergunta e ficam no histórico, como faz o escritor. [Selo c10:208–223](/home/ronald/codex_ws/3e89f657c1ba76f4d38f2c4dbae122c12d2317a0/app/chamados/tests/test_selo_painel_oferece_cobrar.py:208) [UI c10:252–261](/home/ronald/codex_ws/3e89f657c1ba76f4d38f2c4dbae122c12d2317a0/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:252) [Selo c11:211–232](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_selo_painel_oferece_cobrar.py:211) [UI c11:438–456](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:438) [Escritor:1699–1718](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/services/disputa_emissao.py:1699)

**2. Os três testes, em conjunto, pegam as quatro mutações.** A remoção do include em cada tela foi conferida em memória com `alcance`. As demais mordidas abaixo vêm da leitura das asserções. Execução Django do c11 e dos mutantes completos **[nao verificado]**. [Selo:115–145](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_selo_painel_oferece_cobrar.py:115)

| Teste | O que faz falhar | [nao verificado]
|---|---|
| Selo do painel | `apaga` no parcial, include ausente em qualquer tela e perda da guarda de zero. Um positivo fixado em `2` passa neste teste isolado. [Selo:224–232](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_selo_painel_oferece_cobrar.py:224) |
| GETs com o juiz devolvendo `2` | `apaga` na confirmação ou no botão, verbo alterado, include ausente e contagem que continua em `1`. Só exercita o ramo positivo. [UI:258–282](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:258) |
| GETs com o juiz real | Alteração na frase exata ou no verbo, include ausente em `1` ou `0`, perda da guarda de zero e positivo fixado em `2`. No detalhe também exige o `onclick` exato em `1` e sua ausência em `0`. [UI:412–456](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412) |

**3. O patch acerta o nome lido.** `respostas_que_o_reabrir_apaga` importa `perguntas_corrigiveis` de `chamados.juizes` dentro da função, em `chamados_tags.py:235`, e chama `.count()` na linha 236. O detalhe chama o filtro diretamente e a tag do modal delega ao mesmo filtro. O mock exige a chamada com a disputa da fixture e o `2` no hidden, na confirmação e no botão. O juiz real continua exercitado com `0` e `1` nos testes de UI e com `2` no teste existente do detalhe e modal do furo. [Filtro e tag:228–246](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/templatetags/chamados_tags.py:228) [Detalhe:319](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/templates/chamados/detalhe_local.html:319) [Mock:267–282](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:267) [Dois reais:121–140](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121)

**4. Sem relógio solto, `except` novo ou dependência entre testes no delta.** A classe usa `relogio_rota_b` e monta a fixture em `setUp`. O patch fica restrito a cada GET. A ordem `1 → 0` é interna ao teste, que limpa a resposta antes da segunda rodada. O selo renderiza o parcial com números explícitos. [Relógio:18–20](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/_fixture_rota_b.py:18) [Setup:189–194](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:189) [Patch:267–282](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:267) [Transição:412–428](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412) [Selo:227–232](/home/ronald/codex_ws/6eab1405825caa545a739e55f9d267799b790502/app/chamados/tests/test_selo_painel_oferece_cobrar.py:227)

SEM ACHADO

## 29/11 03:55 · sessao 1a1919413e6c · E4D-CONTRATO-ROTA-B · construtor · origem=Code

Entreguei a c11 em [r.md](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/r.md:1). O delta se limita aos dois arquivos de teste e ao relatório. [nao verificado]

- **Selo do painel.** Preserva a ordem, a condição escrita e o ramo da disputa aberta. Confere o partial compartilhado no modal e no detalhe. Comentar qualquer include ou retirar a guarda de zero derruba o selo. [test_selo_painel_oferece_cobrar.py:211](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/chamados/tests/test_selo_painel_oferece_cobrar.py:211)
- **Selo da contagem.** Usa 2 como retorno controlado do juiz, diante de 1 resposta na fixture, para conferir o número no campo enviado, na mensagem e no rótulo das duas telas. Fixar a contagem em 1 ou voltar a dizer que as respostas são apagadas derruba o selo. [test_ui_resposta_diz_o_que_e.py:258](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:258)
- **RED dos formulários.** Exige `Reabrir (guarda as respostas)` com uma resposta e a ausência dos dois atributos de confirmação com zero. Apagar só `data-confirmar-verbo` ou retirar a guarda de zero derruba o RED. [test_ui_resposta_diz_o_que_e.py:438](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:438)

A sintaxe e as asserções foram exercitadas em memória com o grafo da cópia e HTML de controle. GETs pelo Django, mutantes no runner e suíte integral c11 **[nao verificado]**. [r.md:16](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/r.md:16) [nao verificado]

## 29/11 03:43 · sessao 08ac9f05b6a8 · E4D-CONTRATO-ROTA-B · verificador · origem=Code

## 1. Achados do opus c9c

- **1 — fecha em parte.** O POST nativo do detalhe agora volta por 302 ao mesmo chamado, com a mensagem no corpo da página. A correção cobre o caminho do botão. A garantia de página com frase para **toda** recusa falha quando o GET de destino barra a leitura ou o chamado tem `ticket_id_glpi`. `app/chamados/views.py:1397–1417`, `app/chamados/views.py:363–370`, `app/templates/chamados/detalhe_local.html:1–18`.
- **2 — fecha.** Os REDs nativos seguem o redirect e exigem `detalhe_local.html`, `base.html` e a frase no alerta. O fragmento de c9c falha na primeira asserção de template. `1f48b5754:app/chamados/views.py:1398`, `app/chamados/tests/_fixture_rota_b.py:72–76`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186–192`.
- **3 — fecha a contradição da confirmação, com um bloqueio de suíte.** Os dois formulários incluem a mesma frase de guarda das respostas. Com zero, o parcial omite a confirmação e o detalhe omite o `onclick`. O selo existente ainda procura o verbo no arquivo do modal e falha na linha 223, pois o literal foi movido para o parcial. `app/templates/chamados/detalhe_local.html:319–327`, `app/templates/chamados/partials/modal_fio.html:404–411`, `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`, [test_selo_painel_oferece_cobrar.py:223](/home/ronald/codex_ws/3e89f657c1ba76f4d38f2c4dbae122c12d2317a0/app/chamados/tests/test_selo_painel_oferece_cobrar.py:223).
- **F1 — fecha na cópia.** Saíram a entrada do dispatcher, o ramo, a função escritora e a opção de chamar a guarda sem `disputa_anunciada`. A rota B é a única chamadora de produção da guarda. `app/chamados/services/fio.py:697–698`, `app/chamados/services/fio.py:795–796`, `app/chamados/services/acoes_disputa.py:105–121`, `app/chamados/views.py:1425–1428`.

## 2. Quem escreve e quem lê

| Campo ou valor | Escritor → leitor |
|---|---|
| `HX-Request`, redirect e fragmento | O formulário do modal declara `hx-post`, e a base carrega HTMX. O detalhe emite `method="post"` e a confirmação chama `form.submit()`. `_responder` lê `HX-Request == 'true'`. `resposta_acao` devolve o redirect para o GET do detalhe. `resposta_render` devolve o parcial para o `innerHTML` de `#fio-conteudo`. `app/templates/base.html:19`, `app/templates/chamados/detalhe_local.html:320–326`, `app/templates/core/_dialogo.html:228–243`, `app/chamados/views.py:1399–1406`, `app/core/respostas.py:63–85`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/painel_gestao.html:260`. |
| `tipo`, `msg`, `messages`, `HX-Trigger` | A view escolhe nível e frase. No nativo, `resposta_acao` enfileira a Django message. O detalhe lê `message.tags` e o texto para o alerta. A base também publica o aviso para o toast. No HTMX, `resposta_render` escreve `showToast.{msg,tipo}` e `_dialogo` lê o cabeçalho em `htmx:afterRequest`. Os dois helpers delegam a trilha de recusa ao mesmo `registrar`. `app/chamados/views.py:1411–1454`, `app/chamados/views.py:1476–1478`, `app/core/respostas.py:54–85`, `app/core/recusa_critica.py:70–86`, `app/templates/chamados/detalhe_local.html:14–18`, `app/templates/base.html:334`, `app/templates/core/_dialogo.html:46–54`, `app/templates/core/_dialogo.html:78–87`. |
| `disputa_obj`, `disputa_anunciada` | O detalhe publica a aberta eleita do mesmo colaborador. O fio publica a eleita pelo mesmo juiz em lote e usa uma fechada como fallback do cartão. `disputa_obj` já tem essas duas acepções no modal. O formulário de reabertura exige `.aberta`. Os dois formulários escrevem o PK no hidden. A view lê o valor e a guarda o compara com a eleição relida após a trava. `app/docs/JUIZES.md:43`, `app/chamados/services/fio.py:120–157`, `app/chamados/services/fio.py:335`, `app/chamados/services/fio.py:352–363`, `app/chamados/services/acoes_chamado.py:343–349`, `app/templates/chamados/detalhe_local.html:323`, `app/templates/chamados/partials/modal_fio.html:363`, `app/templates/chamados/partials/modal_fio.html:408`, `app/chamados/views.py:1418`, `app/chamados/services/acoes_disputa.py:109–117`. |
| `respostas_que_o_reabrir_apaga`, `corrigiveis_anunciadas` | O filtro conta `perguntas_corrigiveis` na disputa inteira. A tag do modal chama o filtro e guarda o número por PK durante o render. Hidden, rótulo e confirmação leem aquele número. O POST lê o hidden e compara com nova contagem do **mesmo juiz**, sob a trava. Zero continua sendo uma contagem e habilita o ramo que consulta pendentes vivas. A fixture c2 também lê o filtro. `app/chamados/templatetags/chamados_tags.py:228–246`, `app/chamados/juizes.py:1858–1863`, `app/chamados/services/acoes_disputa.py:109–117`, `app/chamados/views.py:1419–1445`, `app/templates/chamados/detalhe_local.html:319–327`, `app/templates/chamados/partials/modal_fio.html:404–411`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:21`. |
| `data-confirmar`, `data-confirmar-verbo` | O parcial escreve os dois atributos para `n > 0`. O botão nativo lê ambos via `dataset` e passa a `hxConfirmSubmit`. O listener HTMX lê ambos do formulário e, após confirmação, chama `issueRequest(true)`. `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`, `app/templates/chamados/detalhe_local.html:326`, `app/templates/core/_dialogo.html:228–243`, `app/templates/core/_dialogo.html:251–262`. |
| `acao`, despacho do fio e auditoria | As duas views do fio delegam ao mesmo `processar_post_fio`, que lê `acao`, `chamado_id`, `conteudo` e `novo_status`. O token retirado, enviado só com `chamado_id`, cai em “Nada a fazer”. O literal `reabrir_disputa` ainda é gravado como evento de auditoria pela rota B. O modal ainda emite `next_url`, que `_responder` ignora ao escolher o detalhe. `app/chamados/views.py:675–682`, `app/chamados/views.py:959–962`, `app/chamados/services/fio.py:639–642`, `app/chamados/services/fio.py:697–698`, `app/chamados/services/fio.py:862–897`, `app/chamados/views.py:1399–1406`, `app/chamados/views.py:1473–1475`, `app/templates/chamados/partials/modal_fio.html:410`. |

**Juízes e escritores.** A eleição em lote e a avulsa compartilham o corpo. A elegibilidade usa `perguntas_corrigiveis`, que lê a face SQL do juiz de resposta. A view delega o ato ao escritor `reabrir_para_correcao`, que grava a foto em `DecisaoPergunta.registrar` e limpa a projeção por `descarimbar_em_lote`. O leitor do histórico é `PerguntaDisputa.respostas_anteriores`, usado pelo modal. O delta remove um caminho de escrita, preserva os juízes e deixa uma única fonte para a confirmação. `app/docs/JUIZES.md:43`, `app/docs/JUIZES.md:102`, `app/chamados/services/fio.py:131–136`, `app/chamados/juizes.py:1679–1695`, `app/chamados/juizes.py:1858–1863`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/services/disputa_emissao.py:1699–1720`, `app/chamados/models.py:3674–3676`, `app/chamados/models.py:3983–3989`, `app/templates/chamados/partials/modal_fio.html:207–214`.

**Derivação paralela preexistente na recobrança.** A frase da tela conta as **sem resposta vivas**. O serviço conta **todas as sem resposta** para nota, auditoria e retorno. Assim, os dois números têm universos distintos, embora ambos usem o juiz de resposta. O serviço escreve o prazo por `definir_prazo_sla`, e o detalhe lê o followup. `app/chamados/views.py:1441–1450`, `app/chamados/services/disputa_emissao.py:1837–1863`, `app/chamados/models.py:608–611`, `app/chamados/views.py:372`.

## 3. Emissores e órfãos da porta apagada

A busca pelo token exato em `app/templates/`, `app/static/` e `app/api/` deu zero. Os formulários vivos apontam à rota B. A ação administrativa usa `reabrir_disputa_admin` e conserva seu despacho. Na cópia, só o RED negativo ainda envia o token antigo. A referência ao handler removido fora da lápide está num snapshot `.py.txt`. Nenhum leitor executável ficou órfão no censo da cópia. Clientes externos e uso em produção **[nao verificado]**. `app/templates/chamados/detalhe_local.html:320`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/partials/modal_fio.html:429–432`, `app/chamados/services/fio.py:720–722`, `app/chamados/services/fio.py:795`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:269–280`, `app/chamados/tests/e4b_c6_bases/0a65a5d64ae282a4ec55e468baf227b93609dcba/chamados/services/fio.py.txt:641–644`, `app/docs/LEIS.md:137`.

## 4. Garantias dos testes retirados [nao verificado]

- **`ParidadeReabrirDisputaTest`.** Testava a antiga ação nos dois endpoints. `validada_em` já começava `None`, então a asserção desse campo só provava que continuava vazio. A rota B testa o retorno a pendente, o escritor tem teste de limpeza com validação preenchida e os testes-base de validação dos gêmeos continuam. `1f48b5754:app/chamados/tests/test_paridade_fio_modal.py:82–104`, `app/chamados/tests/test_paridade_fio_modal.py:38–43`, `app/chamados/tests/test_paridade_fio_modal.py:59–79`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:96–107`, `app/chamados/tests/test_reabrir_nao_destroi.py:54–58`.
- **`test_RED_r1b...`.** Saiu a prova direta da supervisão para **validação e materialização interpostas na tomada da trava**. A regra continua no código. Sobrevivem o mesmo interposto pela porta do colaborador, o caso com a pergunta já materializada na rota B e a releitura sob a trava com uma corrigível a mais. Nenhum desses repete a materialização interposta pela rota B. `1f48b5754:app/chamados/tests/test_f5_v4_guarda_sob_trava.py:63`, `app/chamados/services/acoes_disputa.py:111–117`, `app/chamados/juizes.py:1599–1603`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:23–26`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:52–61`, `app/chamados/tests/test_chamados_views_s109.py:370–396`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:191–203`.
- **`test_RED_a1...`.** O caso de fechamento interposto permanece na rota B. A asserção verifica que a trava foi atingida, que o texto sobreviveu e que houve zero atos de reabertura. `1f48b5754:app/chamados/tests/test_f5_v5_guarda_sob_trava.py:54`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:48–71`.

## 5. Mordida, vácuos, relógio e `except`

- **Mordida pela leitura das asserções.** Restaurar o fragmento no POST nativo derruba a asserção da página. Restaurar o despacho antigo derruba primeiro o zero de atos. Repor a confirmação antiga derruba a frase anunciada, e retirar a guarda de zero derruba a ausência de `data-confirmar`. `app/chamados/tests/_fixture_rota_b.py:72–76`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:269–280`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:420–432`.
- **Vácuos localizados.** O RED do parcial não verifica `data-confirmar-verbo`. A asserção de substring de `onclick` também aceitaria apenas `dataset.confirmarVerbo`. O RED nativo de recobrança verifica a frase e zero reaberturas. Prazo, nota e chamada de push são cobertos pelos testes existentes da recobrança HTMX. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:420–432`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:253–267`, `app/chamados/tests/test_recobrar_questionario.py:81–101`.
- **Execução.** Rodei em memória os 14 casos do selo estático com `unittest.TestCase` no lugar de `SimpleTestCase`. Houve uma falha, a do verbo movido. Conferi também dez ramos da view nos dois transportes com dublês. Suíte Django integral, REDs e mutantes completos, navegador e concorrência real **[nao verificado]**. `app/chamados/tests/test_selo_painel_oferece_cobrar.py:165–168`, `app/chamados/tests/test_selo_painel_oferece_cobrar.py:223`, `app/chamados/views.py:1399–1478`, `app/config/settings_test.py:4`.
- **Relógio e exceções.** Os REDs alterados usam `relogio_rota_b` ou `freeze_time(AGORA)`. O delta não acrescenta leitura direta de relógio nem `except` de produção. As leituras de instante da reabertura e da recobrança já estão nos serviços. `app/chamados/tests/_fixture_rota_b.py:18–20`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:25`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:93`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:189`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:36`, `app/chamados/views.py:1455–1472`, `app/chamados/services/disputa_emissao.py:1683`, `app/chamados/services/disputa_emissao.py:1843`.

## 6. Página visível e HTMX

**Nativo.** Para quem pode abrir o detalhe local, o GET renderiza o alerta para reabertura, recobrança, falta de permissão de ação, disputa ausente ou alheia, anúncio incompleto, eleição mudada, contagem mudada, nenhuma pendente viva e nenhuma pergunta cadastrada. A exceção é o **GET 404** por falta de leitura ou por vínculo GLPI. A rota de POST busca só pelo PK e redireciona também nesses casos. O RED do detalhe autentica um superusuário e deixa esse desnível fora da cobertura. `app/chamados/views.py:1395–1478`, [views.py:363](/home/ronald/codex_ws/3e89f657c1ba76f4d38f2c4dbae122c12d2317a0/app/chamados/views.py:363), `app/chamados/views.py:557–559`, `app/templates/chamados/detalhe_local.html:1–18`, `app/chamados/tests/_fixture_rota_b.py:51–56`.

**HTMX.** No painel de chamados, a rota B conserva o fragmento 200 para `#fio-conteudo` e o toast por `HX-Trigger`. A fila de benefícios insere o mesmo modal em `#painel-conteudo`, enquanto o formulário aponta para `#fio-conteudo`. Essa divergência já existia no pai. Com zero, ambos os botões ainda dizem “Reabrir questionario”, inclusive no cenário testado em que o clique recobra. `app/chamados/views.py:1403–1406`, `app/core/respostas.py:83–86`, `app/templates/chamados/partials/modal_fio.html:405–412`, `app/templates/chamados/painel_gestao.html:260`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:85–86`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:116–125`, `1f48b5754:app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/detalhe_local.html:327`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:253–267`.

BLOQUEIA (selo do modal vermelho em `test_selo_painel_oferece_cobrar.py:223`, recusa nativa sem frase quando o destino dá 404 em `views.py:363–370`) / FILA (materialização interposta sem RED na rota B, verbo da confirmação sem asserção, rótulo com zero, F2 recobrança sob a trava `views.py:1427–1450`, F3 guarda de `None` `chamados_tags.py:235–245`, contagens da recobrança com universos distintos, alvo do modal de benefícios)

## 29/11 03:35 · sessao df9e98b58de2 · E4D-CONTRATO-ROTA-B · construtor · origem=Code

Implementei a c10 e registrei em [r.md](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/r.md:1) os arquivos alterados, quem escreve e lê cada campo, os REDs e o escopo da volta.

O POST nativo volta ao detalhe com a mensagem visível no sucesso, nas recusas do anúncio e na recobrança. O HTMX continua recebendo o fragmento. Os dois formulários leem a mesma confirmação de guarda das respostas e a omitem quando a contagem é zero. Removi o despacho genérico `acao=reabrir_disputa` e os testes que exigiam sua escrita. [views.py:1399](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/chamados/views.py:1399), [confirmação compartilhada](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1), [fio.py:795](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/chamados/services/fio.py:795). [nao verificado]

Os mutantes descritos no relatório fazem o POST nativo voltar ao fragmento, restauram a confirmação destrutiva ou removem a guarda de zero, e religam o despacho antigo para gravar sem o par. As sondas em memória e `git diff --check` passaram. Suíte Django, REDs e mutantes na suíte, navegador e produção **[nao verificado]**. A certificação cabe ao Code e ao opus. [RED-CERTO](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/r.md:31), [verificação](/home/ronald/wt-codex-e4d-contrato-rota-b-032509/app/r.md:42). [nao verificado]

## 29/11 03:25 · sessao 49528a0ec22d · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c2.** O commit de merge agora exige um recibo por obra, mas a porta ainda aceita o recibo pela presença de texto, e a migration pode ser aplicada pela árvore viva antes dessa consulta. `bin/disjuntor.py:1367–1418` · `bin/commit_msg.sh:33–43` · `bin/deploy.sh:185–234,306–317,339–343`

Conferi a cópia e o diff fornecido em modo somente leitura. Fiz checagens de sintaxe e avaliações em memória. Hashes e autoria dos commits, hooks instalados, permissões de `logs/`, execuções integrais de RED/GREEN e mutantes, pouso do FERIADO e estado da produção **[nao verificado]**. [nao verificado]

## 1. Os seis BLOQUEIA da c1

| c1 | Veredito na c2 |
|---|---|
| **1. Autoria de `APROVA-DIFF`** | **Fecha em parte.** O wrapper recusa `RESPOSTA` e `LOGD` quando o caminho resolvido tem a forma `logs/<obra>/final/`, antes da vaga e para todos os papéis. O leitor aceita qualquer arquivo regular elegível com a linha esperada. Ele também aceita ancestrais do diretório por symlink, enquanto o wrapper decide pela forma do caminho resolvido. A identidade do escritor segue sem prova. `bin/codex_pergunta.sh:119–151,512–535` · `bin/disjuntor.py:1367–1381` · `bin/tests/test_wrapper2_lista_fechada.sh:115–126` |
| **2. Um recibo valendo por todas as obras** | **Fecha a aprovação cruzada.** Cada `OBRA:` exige uma linha com sua própria identidade e o digest do merge inteiro coberto. O selo 7b exige o segundo recibo e rejeita o segundo digest errado. Há uma regressão de representação: `OBRA: O9 (C)` é válida para o B3, mas o `\S+` do recibo não representa `O9 (C)`. Conferi as duas regexes em memória. `bin/disjuntor.py:167–178,626–637,1143,1310–1315,1349,1378–1407` · `bin/tests/test_wrapper2_lista_fechada.sh:133–141` |
| **3. Pouso ou aplicação fora da porta** | **Aberto.** O `commit-msg` chama a porta só com `MERGE_HEAD`. Push e deploy têm verificações próprias e seguem sem `APROVA-DIFF`. A documentação da c2 registra o limite. `bin/commit_msg.sh:23–43` · `bin/pre-push.sh:33–42,65–74` · `bin/deploy.sh:185–234,306–317,339–343` · `app/docs/MODO-CHAT-CODEX.md:38,60–68` |
| **4. Digest parcial e nomes Git** | **Fecha em parte.** A c2 preserva os bytes crus e inclui as mudanças fora de `bin/` e `migrations/` quando o gatilho dispara. Exclui todo `app/docs/`, sem distinguir documentação regravada no pouso de outra mudança ali. Um merge isolado de `.claude/` ou `.gitignore` também fica sem digest e sem recibo. O 7c testa esses dois caminhos somente junto de `bin/x.sh`. `bin/disjuntor.py:1347–1365,1394–1396` · `bin/tests/test_wrapper2_lista_fechada.sh:143–158` · `contrato_wrapper_2_2911_0025.txt:1` |
| **5. Dependências decisórias e hooks graváveis** | **Aberto.** `orcamento_contexto.py` continua dentro da leitura do recibo. `recursos.sh` continua no certificador e no push. O deploy continua delegando portões a scripts graváveis. `handoff_sessao.sh` e `marco_de_clear.py` são fontes de hooks configurados e ficam fora da proteção executável. `bin/disjuntor.py:197–200,1378–1380` · `bin/pista_certifica.sh:21,41–45` · `bin/pre-push.sh:92,142–145` · `bin/deploy.sh:101,146,163,297,306` · `.claude/settings.json:14–59` · `bin/codex_pergunta.sh:181–200` |
| **6. RED pelo motivo e mordida** | **Fecha em parte.** O caso 3 agora exige `.git*` como motivo exclusivo da entrada acusada. O caso 6 exige a recusa canônica de `bin/` antes do executor, com mutante próprio. A matriz segue sem prova do executor real escrevendo em `bin/`, da aprovação antes do apply/restart e de autoria. Os REDs e GREENs registrados no laudo seguem **[nao verificado]**. `bin/tests/test_codex_pergunta.sh:161–164,480–510,810–814` · `bin/tests/prova_codex_pergunta_real.sh:67–74,137–144` · `bin/tests/test_wrapper2_lista_fechada.sh:99–158` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` |

## 2. Quem escreve e quem lê

| Campo, arquivo ou valor | Escritor e leitor |
|---|---|
| `OBRA:` e árvore do commit | A sessão monta a mensagem com `OBRA:`. Git fornece a árvore do índice por `git write-tree`. `commit_msg.sh` passa ambos ao `disjuntor.py`. O B3 usa a identidade para consultar estado e para localizar e conferir o recibo. A identidade com cauda usa gramáticas incompatíveis nas duas leituras. `app/docs/MODO-CHAT-CODEX.md:63–66` · `bin/commit_msg.sh:19–39` · `bin/disjuntor.py:626–637,1310–1332,1349,1367–1407` |
| Digest e `guardado=` | `digest_guardado()` é a fonte única. O CLI imprime o valor para o Opus final e o merge o recalcula com `HEAD` e a árvore que vai commitar. Git fornece metadados, blobs e caminhos crus do diff. `guardado=` identifica o diff coberto, com a exclusão de `app/docs/`. A decisão de disparar usa apenas `bin/` e `migrations/`. `bin/disjuntor.py:1335–1365,1394–1407,2942–2957` |
| Linha `APROVA-DIFF` e `logs/<obra>/final/` | O guia manda o Opus final gravar. `_aprovacoes_da_obra()` lê todos os arquivos regulares elegíveis no diretório, confere a identidade textual e devolve os digests a `aprovacao_do_guardado()`. O fixture exerce a mesma autoridade gravando texto diretamente. A exclusividade do escritor na viva **[nao verificado]**. `app/docs/MODO-CHAT-CODEX.md:63–64` · `bin/disjuntor.py:1367–1407` · `bin/tests/test_wrapper2_lista_fechada.sh:115–126,133–140` |
| `RESPOSTA`, sidecars e `LOGD` | O chamador escolhe `RESPOSTA` e pode escolher `LOGD`. O executor grava a resposta temporária e o wrapper a promove. O wrapper grava os sidecars e a trilha. Nos papéis de leitura, a promoção ainda pode escrever fora de `logs/`, inclusive em caminho sujeito à LISTA FECHADA, porque a restrição à raiz de logs e o inventário ficam no ramo construtor. É uma via de escrita do envelope fora do juiz do inventário. Ocorrência na viva **[nao verificado]**. `bin/codex_pergunta.sh:100–101,144–151,447–480,595–604,766–776,817–850,885–891` |
| LISTA FECHADA e selos | A tupla e `fechada()` moram no wrapper. O inventário usa worktree **e** blob da base. `agente_nega` executa a mesma função, mas só oferece o arquivo regular da raiz. Um selo novo que nomeia um guarda fica protegido pelo inventário quando seu conteúdo aparece na cópia e fica sem abertura de Opus pelo caminho isolado enquanto estiver ausente da raiz. A regra é lexical, inclusive para comentários. Conferi **56 de 130** arquivos de teste classificados na cópia, incluindo `test_lei_akita.sh`. `bin/codex_pergunta.sh:191–200,245–255` · `bin/disjuntor.py:2184–2198,2270–2289` · `bin/tests/test_wrapper2_lista_fechada.sh:33–44` |
| Tags `PROIBIDOS` | O wrapper define e aplica `p_crons`, `p_models`, `p_claudemd`, `p_claude`, `p_git`, `p_compose`, `p_env`, `p_fora` e `p_autoload`. `p_migr` e `p_bin` saíram. O disjuntor extrai as regexes do texto e usa apenas `p_models`, `p_crons`, `p_claude` e `p_git` para abrir Agent Opus. `p_fechada` etiqueta a chamada da função e `p_ignorado`, `p_especial`, `p_link` e `p_hardlink` etiquetam verificações do inventário. `CLAUDE.md` é recusado ao Codex e seu caminho isolado também não abre Agent Opus. `bin/codex_pergunta.sh:171–200,251–261` · `bin/disjuntor.py:2097–2106,2168–2207,2270–2289` · `bin/tests/test_agente_no_modelo.sh:153–165` |

`JUIZES.md` aponta para o registro de domínio. A LISTA FECHADA tem uma função executável e dois leitores com insumos diferentes. O prompt e `CLAUDE.md` repetem a lista em texto, e o selo tem uma cópia de referência que compara com a tupla. A fronteira de `final/` tem duas definições executáveis, a regex sobre o caminho resolvido no escritor e a composição do caminho no leitor. `app/docs/JUIZES.md:7–15` · `bin/mao_unica.py:10–11` · `bin/codex_pergunta.sh:144–151,191–200,245–255,676` · `bin/disjuntor.py:1367–1381,2184–2198,2281–2287` · `CLAUDE.md:389–398` · `bin/tests/test_wrapper2_lista_fechada.sh:18–32`

## 3. Caminhos até `main` ou aplicação na viva

| Caminho | Quem lê o recibo |
|---|---|
| **Merge com `--no-ff`, hook ativo e gatilho no diff** | `commit_msg.sh` chama `disjuntor.py --merge-obra --arvore`, que lê um recibo por obra antes da decisão de mão única. Sem hook ativo ou sem gatilho, essa leitura não ocorre. `bin/hooks.sh:73–83` · `bin/commit_msg.sh:19–43` · `bin/disjuntor.py:1310–1332,1394–1407` |
| **Fast-forward** | Nenhum leitor no avanço da ref. `hooks.sh` configura `merge.ff=false`, e o PreToolUse recusa pedidos explícitos de ff reconhecidos. O guia ainda manda seguir para deploy quando interpreta a ausência de `MERGE_HEAD` como ff. `bin/hooks.sh:48–53,79–83` · `bin/disjuntor.py:1231–1242,1289–1291,2397–2404` · `app/docs/MODO-CHAT-CODEX.md:60–67` |
| **Cherry-pick, rebase e commit direto** | Nenhum. Mesmo quando `commit-msg` roda, o ramo do recibo depende de `MERGE_HEAD`. O `pos_push.sh` também faz commit comum: adiciona `TICKETS.md` por caminho e chama `git commit` sem limitar o commit ao arquivo, usando o índice. Ocorrências efetivas com `bin/` ou migration **[nao verificado]**. `bin/commit_msg.sh:7–11,19–43` · `bin/pos_push.sh:22–38` |
| **Push ou atualização de `main` por uma ref já construída** | `push.sh` chama Git. O pre-push seleciona o SHA e confere LEI-AKITA, árvore e testes. Nenhum desses pontos lê o recibo. Guardas do servidor e proteção remota de `main` **[nao verificado]**. `bin/push.sh:4–9` · `bin/pre-push.sh:5–8,33–42,65–74,178–200` |
| **Deploy do core e boot do mensageria** | Nenhum. O core aplica no deploy normal antes do HUP. O mensageria aplica ao iniciar, inclusive no `--restart`. O deploy consulta a árvore viva. A guarda de conflito olha entradas não resolvidas e marcadores, portanto uma árvore de merge já resolvida pode passar antes do commit que leria o recibo. `bin/arvore_sem_conflito.sh:19–35` · `bin/deploy.sh:94–101,185–234,306–317,339–360` · `docker-compose.mensageria.yml:13–20` |

A migration do mensageria também continua fora da abertura para o construtor. A matriz do dossiê a inclui, mas a regra libera apenas `app/` e `bin/`, enquanto a migration está em `mensageria/`. `DOSSIE/r.md`, seção 2 · `mensageria/nucleo/migrations/0001_initial.py:4–7` · `bin/codex_pergunta.sh:188,813–817`

## 4. Dependências graváveis que participam das portas

A classificação abaixo é da escrita pelo construtor na cópia. Os totais de dependências diretas e transitivas alegados no laudo **[nao verificado]**. `bin/codex_pergunta.sh:181–200,251–263,813–817`

| Porta | Dependências abertas e decisão |
|---|---|
| **Recibo, B3, Agent e Stop** | `bin/orcamento_contexto.py` fornece `_abre` ao leitor do recibo e às leituras do disjuntor, além de participar do orçamento do Stop. `bin/relato_afirma_com_prova.py` é importado pelo disjuntor e seu retorno pode bloquear o Stop. `app/core/esteira_vigia.py` é carregado por caminho para gravar a negativa e a faixa do censo. `app/core/juizes.py` fornece dados por AST para a classificação mão única, inclusive da árvore candidata. `bin/disjuntor.py:197–200,254–263,294–305,326–338,1378–1380,2172–2197` · `bin/hook_stop_fila1.py:1213–1217,1627–1661` · `bin/mao_unica.py:152–185,220–236` |
| **Wrapper e raspagem** | `bin/codex_health.sh` fornece o `200` exigido para vaga adicional. `bin/relato_nomes.sh` fornece o insumo da raspagem. `bin/sonda_leitura.sh` é o envelope padrão e seu retorno decide se o dado segue. `bin/nome_no_texto.py` fornece a máscara e o predicado de resíduo que pode recusar a saída. `bin/codex_pergunta.sh:550–568,615–628,653–665` · `bin/raspar_publico.py:15–40` |
| **Certificador e pre-push** | `bin/recursos.sh` é carregado por ambos e fornece camadas ao certificador e parâmetros de execução ao push. `bin/regua.sh` e `bin/suite.sh` fornecem critérios lidos da fonte. O pre-push também delega verificações a `regua_tickets.sh`, `tickets_rodape.sh`, `tests/test_lei_protege_sitio.sh`, `index_vs_arvore.sh`, `regua_rotas_mensageria.sh` e `gerar_haiku_dentes.py`. `app/core/arvore_do_push.py` escolhe o SHA. `arvore_do_push.sh`, `arvore_hash.sh` e `trava_teste.sh` participam da seleção da árvore, reaproveitamento da régua e execução dos testes. `bin/pista_certifica.sh:19–21,41–45,63–73` · `bin/pre-push.sh:10–42,63–74,91–92,142–145,184–188` |
| **Deploy** | `arvore_sem_conflito.sh`, `janela_auth.sh`, `sombra.sh`, `prova_de_casca.sh` e `selo_reciclagem.sh` podem vetar. `auth_sitios.txt` alimenta a guarda de janela. `cron_run.sh` grava a marca lida no veto ao restart. `prova_de_casca.sh` carrega `recursos.sh` e executa `prova_de_casca.py`. `importerror_na_janela.sh` entra como contador depois da publicação. `bin/deploy.sh:94–112,130–166,293–306,421–429` · `bin/janela_auth.sh:28–39` · `bin/cron_run.sh:9` · `bin/prova_de_casca.sh:25–34` |
| **Hooks configurados e selos** | A configuração chama `handoff_sessao.sh` e `marco_de_clear.py` nos hooks, e `statusline_cota.py` na barra de status. O selo protegido de LEI-AKITA pode recusar pelo conteúdo gravável de `bin/fabricante_prompt.md` e `bin/molde_fatia/LEIAME`. O selo de Stop executa `relato_prova_no_commit.sh` e o selo do disjuntor importa `orcamento_contexto.py`. Essas dependências já bastam para demonstrar que proteger o chamador deixa controle do resultado em arquivos abertos. `.claude/settings.json:14–59,74–77` · `bin/marco_de_clear.py:23–45` · `bin/statusline_cota.py:3–6` · `bin/tests/test_lei_akita.sh:31–33,60–62` · `bin/tests/test_relato_prova_no_stop.sh:39` · `bin/tests/test_disjuntor.sh:168` |

## 5. Selos, casos vazios e mutantes

- **Mordida identificável no código.** O bloco E compara os 12 nomes individualmente. A bateria do inventário cobre remoção de item, selo reconhecido pelo texto da base, `p_git` isolado e `bin/` não canônico. O selo dedicado de Agent exige `is None` nos positivos. Os casos 7, 7b e 7c conferem ausência, digest errado, laudo só de testes, recibo por obra e mudanças fora do recorte antigo. `bin/tests/test_wrapper2_lista_fechada.sh:21–60,115–158` · `bin/tests/test_codex_pergunta.sh:475–510,800–814` · `bin/tests/test_agente_no_modelo.sh:127–165`
- **Vacuidades que ficaram.** No bloco 4, `app/folha/migrations` segue mão única por `folha` mesmo sem a regra de migrations, e o resultado do controle `bin/x.sh` só é impresso. O selo dedicado usa `app/core/migrations` e tem `sem-migrations`. No bloco 5, uma negativa por outro motivo satisfaz o positivo. No 7c, a comparação de nomes com bytes inválidos exige 64 caracteres apenas do primeiro digest. O modo `MUTANTE_FECHADA` conta qualquer erro do bloco E como morte. Seu teste de pertinência tem mordida estática, mas o resultado do modo sozinho não demonstra o motivo da falha. `bin/tests/test_wrapper2_lista_fechada.sh:47–54,69–96,151–155` · `bin/mao_unica.py:23,199–207` · `bin/tests/test_mao_unica.sh:38,259`
- **Regras sem teste de efeito.** O selo de `--add-dir` verifica argv de executor falso. O teste de migrate/HUP no wrapper procura texto. O fixture do merge grava a aprovação diretamente e não cobre identidade com cauda, guarda isolada, folga F2 explícita nem migração antes do recibo. O laudo relata um `VIVO` falso na primeira rodada e os totais da rodada corrigida. Logs, repetição integral e sobreviventes efetivamente observados **[nao verificado]**. `bin/tests/test_codex_pergunta.sh:43–52,122–133,397–403,814` · `bin/tests/test_wrapper2_lista_fechada.sh:69–76,99–158` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230`

## 6. Classes que já reprovaram obra

| Classe | Resultado |
|---|---|
| **Segundo juiz e derivação paralela** | **SEM ACHADO** de função duplicada para a LISTA FECHADA ou de juiz de domínio clonado. **BLOQUEIA** a divergência executável na fronteira do recibo e nos insumos dos leitores de selo. **FILA** para a lista repetida em prosa e o cabeçalho que ainda diz que `bin/` e migrations são proibidos. `app/docs/JUIZES.md:7–15` · `bin/codex_pergunta.sh:29–36,144–151,191–200,245–255,676` · `bin/disjuntor.py:1367–1381,2184–2198,2281–2287` |
| **Segundo escritor e campo com dois significados** | **BLOQUEIA.** O recibo textual faz as vezes de prova de autoria. A identidade canônica do B3 serve de chave ao recibo, cuja gramática rejeita uma identidade que o B3 aceita. A promoção da resposta de leitura também escreve fora do inventário do construtor. `bin/disjuntor.py:626–637,1349,1367–1407` · `bin/codex_pergunta.sh:447–480,825–839` |
| **Relógio, ordem de trava e `except` novo** | **SEM ACHADO** de nova leitura de relógio no juiz do recibo, inversão demonstrada na admissão ou `except` novo que engula falha na porta. O CLI lê a hora na borda. A leitura do recibo acontece antes da consulta de estado do B3 e sem protocolo comum com o escritor. Corrida efetiva **[nao verificado]**. `bin/disjuntor.py:1310–1332,1352–1418,2948–2959` · `bin/commit_msg.sh:39–41` · `bin/codex_pergunta.sh:778–806` |
| **Selo sem mordida e pouso antes do pré-requisito** | **BLOQUEIA.** Persistem os testes sem efeito descritos no item 5 e a aplicação antes da leitura do recibo. A regra escrita exige suite inteira antes do Opus final e pouso próprio de instrumento. O guia ainda registra o FERIADO em espera de `valida`. Pouso do FERIADO, Opus final desta árvore e cumprimento efetivo da sequência **[nao verificado]**. `bin/tests/test_wrapper2_lista_fechada.sh:69–96,151–158` · `bin/deploy.sh:306–317,339–343` · `CLAUDE.md:353–361,445–455` · `app/docs/MODO-CHAT-CODEX.md:72–77` |

BLOQUEIA (1. autoria e fronteira de escrita, 2. identidade do recibo, 3. pouso e apply fora da porta, 4. recorte e gatilho do digest, 5. dependências decisórias e hooks abertos, 6. matriz e mordida incompletas) / FILA (cabeçalho e listas em prosa, vermelho anterior de `test_codex_sonda` em `app/docs/BACKLOG.md:2504`) / SEM ACHADO (juiz de domínio duplicado, relógio fora da borda, inversão de trava demonstrada, `except` novo na porta)

## 29/11 02:38 · sessao 07948e064e6d · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**C7 c6 — SEM ACHADO bloqueante no delta fornecido.** A inversão A/B da c5 está curada para fechamentos gravados pela c6. Cartão, POST e cabeçalho do fio elegem B no cenário do anexo. A janela em que a disputa já está fechada e o silêncio ainda fica fora do horizonte da tarefa segue em **FILA**. `app/chamados/models.py:2315` · `app/chamados/services/fio.py:171,350,359` · `app/chamados/services/acoes_disputa.py:296` · `app/chamados/services/tarefa_do_dia.py:401`

Os três arquivos compilam e seus hashes de blob coincidem com os do diff fornecido. O hash do commit, o intervalo Git, a suíte Django/ORM, o HTML renderizado, a contenção real e a incidência em produção ficam **[nao verificado]**. `app/chamados/models.py:2315` · `app/chamados/tests/test_c7_tela_admin_encerra.py:635` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:197`

## 1. Escritores, leitores e trava

| Item | Veredito |
|---|---|
| Escrita de `fechada_em` | **SEM ACHADO nas escritas atuais.** `DisputaSupervisao.fechar` é o único escritor de valor preenchido na cópia. Por pergunta, persiste a leitura do relógio sob a trava, antes dos carimbos. No modo integral, lê o relógio depois dos carimbos, na atribuição que precede o `save`. O campo representa o horário do fecho da disputa nos dois caminhos, com pontos de coleta distintos. `reabrir_admin` e `reabrir_sistema` gravam `None`. `app/chamados/models.py:2263,2289,2315,2322,2542,2556,2568,2573` |
| Leitura de `fechada_em` | **SEM ACHADO.** O valor preenchido serve para ordenar no fio e no seletor da reabertura, exibir o horário no modal e no POST de fecho, e compor a mensagem de disputa já fechada. A devolução da validação leva o valor para a foto antes/depois da auditoria. A nulidade serve de estado para `aberta`, travas, guardas, filas, views/API, signals e auditorias de estado. `app/chamados/services/fio.py:170,254` · `app/templates/chamados/partials/modal_fio.html:407` · `app/chamados/views_disputa_admin.py:84` · `app/chamados/models.py:2019,2167,3114` · `app/chamados/services/validacao.py:192,333,339,342` · `app/chamados/services/pergunta_no_app.py:88` · `app/api/views.py:1018,1034` · `app/chamados/signals.py:29,131,155` · `app/chamados/services/foto_e4b.py:182` |
| Escrita e leitura do instante efetivo | **SEM ACHADO.** `DecisaoPergunta.instante_do_silencio` calcula o máximo entre `relogio_do_fecho` e os `ato_em` de `REABERTURA`, `DEVOLUCAO` e `RECUSA` das escolhidas. C6 usa esse horizonte na seleção. `fechar_por_admin` recebe o instante em `quando`, o carimbo preenche `materializada_em`, e o callback copia esse valor para `SILENCIO.ato_em`. `registrar` persiste os dois no mesmo `atomic`. C7 recebe o instante na releitura e o passa a C6 via `fio_vivo`. Depois, a tarefa corta as decisões por `ato_em`, C6 projeta o carimbo no horizonte e o histórico lê `materializada_em`. `app/chamados/models.py:2207,2212,2289,2312,2077,3515,3558,3707,3713,4513,4868,4878,4972,4977` · `app/chamados/juizes.py:1495,1505,1625` · `app/chamados/services/tarefa_do_dia.py:390,401` · `app/chamados/services/historico.py:104` |
| Ordem `lock → relógio` | **SEM ACHADO.** A porta entra no `atomic`, adquire a trava de colaborador e disputa, relê estado e dono, lê `relogio_do_fecho` e então carrega as decisões e julga. A trava adicional dos destinos das vivas vem depois do julgamento e antes do carimbo. A reabertura do questionário pelo colaborador usa a mesma trava de colaborador e disputa antes de reler e escrever. `app/chamados/models.py:2235,2240,2247,2252,2263,2264,2193,2274,2289,2634,2638,2649,3104,3113` |

## 2. A/B e `fechada_em < SILENCIO.ato_em`

- **SEM ACHADO — cartão, POST e fio.** A fecha às 12:00 com silêncio efetivo às 12:02. B fecha às 12:01. O seletor compartilhado faz `max(fechada_em, pk)` e elege B. O cartão nomeia B, o POST executa `reabrir_admin` em B e o cabeçalho histórico usa B quando inexiste disputa aberta eleita. A outra ordenação encontrada é a carga SQL do fio por `chamado_id, -fechada_em, -aberta_em`. A eleição da própria fechada para o cabeçalho e para o formulário passa pelo seletor compartilhado. Na sonda em memória, trocar a atribuição de volta para `instante_efetivo` elegeu A. `app/chamados/models.py:2315` · `app/chamados/services/fio.py:171,254,350,359,373` · `app/chamados/services/acoes_disputa.py:296,300` · `app/templates/chamados/partials/modal_fio.html:419`
- **SEM ACHADO — quebra por comparação direta.** Nas leituras da cópia, encontrei comparação entre horários de fechos, teste de nulidade e foto antes/depois. A tarefa compara `ato_em` com `agora`, enquanto C6 compara `materializada_em` com seu horizonte. Nenhum desses caminhos exige `fechada_em >= SILENCIO.ato_em`. `app/chamados/services/fio.py:170,171,254` · `app/chamados/services/validacao.py:329,333` · `app/chamados/services/tarefa_do_dia.py:401` · `app/chamados/juizes.py:1495`
- **FILA — divergência observável entre horizontes.** No cenário A, às 12:00 a disputa já pode aparecer fechada e o leitor da tarefa ainda devolver `aguarda_validacao` pela `RESPOSTA` anterior. Às 12:02, `RECUSA` e `SILENCIO` entram juntos e o maior PK deixa `silencio_decidido`. A sonda em memória confirmou as duas saídas. O corte da tarefa já existia na c5. O efeito novo é o horário exibido do fecho poder anteceder o silêncio efetivo. Efeito ponta a ponta na tela ou na fila real **[nao verificado]**. `app/chamados/models.py:2315,4868` · `app/chamados/services/tarefa_do_dia.py:166,183,390,401,476,479` · `app/templates/chamados/partials/modal_fio.html:407`
- **FILA — acervo anterior.** O delta muda a atribuição dos próximos fechamentos. O seletor continua usando o valor persistido, então uma linha eventualmente gravada pela c5 com hora elevada ainda pode ganhar a eleição. A existência dessas linhas em produção está **[nao verificado]**. `app/chamados/models.py:2315,2322` · `app/chamados/services/fio.py:170,171`

## 3. Mordida dos REDs

| Item | Veredito |
|---|---|
| A/B e mutante `fechada_em = instante_efetivo` | **SEM ACHADO.** O novo RED exige silêncio de A às 12:02 e fechos às 12:00/12:01. O mutante falha na dupla de horários, no `data-reabertura-admin` e no estado após o POST. A sonda confirmou a troca da disputa eleita. O RED verifica o alvo do formulário e a escrita do POST. O cabeçalho histórico foi conferido pelo código. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:213,222,227,234,237` · `app/chamados/services/fio.py:350,359,362` |
| Virada, leitura antes da trava, novo `now()` e callback | **SEM ACHADO.** O teste move o relógio após adquirir a trava e de novo ao entrar no carimbo. Ler cedo muda os horizontes esperados de C6/C7. Ler novamente no `save` muda `fechada_em`. Omitir `quando` move o silêncio para depois da virada, e antecipar o callback usa o carimbo anterior da fixture. As asserções distinguem esses mutantes. `app/chamados/tests/test_c7_tela_admin_encerra.py:639,645,651,663,667,669` · `app/chamados/models.py:2263,2289,2315,3515,3707,3713` |
| `RECUSA` e `REABERTURA` adiantadas | **SEM ACHADO.** Filtrar só `REABERTURA` deixa `RECUSA` por último e devolve `responder`, como confirmou a sonda. Suprimir o piso põe o silêncio antes da `REABERTURA` adiantada. Ler antes da trava também falha no caso em que a trava fornece o instante maior. `app/chamados/models.py:4868,4878` · `app/chamados/tests/test_c7_tela_admin_encerra.py:691,693,698,704,728,733` · `app/chamados/services/tarefa_do_dia.py:170,183` |
| Chave do reenvio | **SEM ACHADO.** Persistir só as carimbadas falha na seleção inteira. Omitir a chave do `refresh` falha no segundo reenvio da instância velha. Omiti-la do `save` de qualquer reabertura falha na releitura. `app/chamados/models.py:2247,2319,2322,2548,2573` · `app/chamados/tests/test_c7_tela_admin_encerra.py:474,478,549,564,571` |
| Teste vizinho `test_e4c_f5_82c3c_cartao_misto` | **SEM ACHADO — nenhuma asserção enfraquecida.** Reverti em memória os imports e o método acrescentado e obtive o blob-base `34c520aec` do anexo. Permanecem as asserções de empate por PK, de horário prevalecendo sobre PK e do alvo efetivamente reaberto. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:33,180,186,191,194,197` |

## 4. Classes estruturais

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO.** A seleção usa C6, o fecho usa C7 e `fio_vivo` delega a C6. O cartão e o POST compartilham o seletor da reabertura. `app/core/juizes.py:298,299,307` · `app/chamados/models.py:2077,2212,2312` · `app/chamados/juizes.py:1625` · `app/chamados/services/fio.py:350` · `app/chamados/services/acoes_disputa.py:296` |
| 2º escritor | **SEM ACHADO.** O fecho grava a disputa por uma porta. O veredito da célula também produz `SILENCIO` e usa o mesmo caminho de carimbo e registro. O receiver de outbox cede a emissão ao registrador quando ele salva a projeção. `app/chamados/models.py:2322,3713,4972,4977` · `app/ponto/services/veredito_celula.py:200` · `app/chamados/signals.py:255,261` |
| Relógio fora da borda | **FILA herdada.** O integral usa relógios independentes para o carimbo e o fecho, inclusive no desligamento. No selecionado, uma escolhida pode elevar o horizonte antes de C6 decidir se ela está viva. Esse horizonte pode mudar o dia civil e a janela em que C7 julga uma irmã. `app/chamados/models.py:2209,2212,2289,2312,2315,3515` · `app/colaboradores/services/desligamento.py:167` · `app/chamados/juizes.py:937,1572` |
| Derivação paralela | **FILA herdada.** C6 reduz a sequência inteira e depois projeta as colunas no horizonte. A tarefa corta as linhas antes da redução. Uma `RECUSA` futura pode já ter zerado a resposta para C6 enquanto a tarefa ainda lê a resposta anterior. A guarda de respostas sem veredito também lê a composta atual. `app/chamados/models.py:2063,4700,4731,4805` · `app/chamados/juizes.py:1479,1505` · `app/chamados/services/tarefa_do_dia.py:401,434` |
| Selo sem mordida | **FILA herdada.** O selo textual verifica o prefixo de `update_fields`. A seleção é coberta pelos REDs funcionais de reenvio. O teste de rollback injeta falha já no primeiro carimbo e deixa sem prova o cenário em que o primeiro escreveu e o segundo falhou. `app/chamados/tests/test_selo_resolucao_um_escritor.py:243,245` · `app/chamados/tests/test_c7_tela_admin_encerra.py:549,735,739` |
| Ordem de trava | **SEM ACHADO** no fecho por pergunta com instância aberta e na reabertura do questionário. **FILA herdada** no reenvio com instância já fechada: ele pode decidir pela foto anterior à trava se a disputa foi reaberta depois da carga. `app/chamados/models.py:2158,2168,2240,2263,2542,2568,2634` |
| Campo com dois significados | **SEM ACHADO** para novas escritas de `fechada_em`. **FILA herdada** no histórico de `materializada_em`: o carimbo de `admin_decidiu` sobre o silêncio pode aparecer como “o fato do dia foi registrado”. `app/chamados/models.py:2289,2315,3515` · `app/chamados/services/historico.py:104,106` |
| `except` e fallback | **FILA herdada.** O POST de fecho captura `RecusaDaPorta`, e a falha interna tem teste de propagação. C6 registra a exceção do juiz de materialização e pode devolver `False`. Trilha e receivers de fecho têm tratamento best-effort. Sem compensador posterior, o fallback devolve o próprio relógio recebido. `app/chamados/views_disputa_admin.py:75,77` · `app/chamados/tests/test_c7_tela_admin_encerra.py:739` · `app/chamados/juizes.py:1580,1593,1596` · `app/core/observ.py:94,98` · `app/chamados/signals.py:47,166` · `app/chamados/models.py:4878` |
| Relógio solto em teste | **SEM ACHADO.** As duas classes congelam o relógio. Os REDs movem a hora explicitamente na trava, no carimbo, na recusa e entre A e B. `app/chamados/tests/test_c7_tela_admin_encerra.py:70,645,651,713,725` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:56,204,206,211,215` |

## 29/11 02:31 · sessao 15f54ade22c2 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

No fecho por pergunta, `fechada_em` passou a guardar `relogio_do_fecho`, lido uma vez sob a trava. C6, `SILENCIO.ato_em` e a releitura C7 usam o mesmo `instante_efetivo`, que pode subir até o ato compensador. Assim, A pode fechar às 12:00 com silêncio efetivo às 12:02, e B, fechada às 12:01, é a escolhida para reabrir. `chamados/models.py:2239,2263,2207,2289,2312,2315` · `chamados/services/fio.py:160,350` · `chamados/services/acoes_disputa.py:296`

### Cura × RED × mutante

| Regra | RED | Mutante e motivo da falha |
|---|---|---|
| Ordenar pelo relógio do fecho | Duas disputas do mesmo chamado. A tem `RECUSA` às 12:02. O teste exige que o cartão nomeie B e que o POST reabra B. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:197,222,227,234` | Gravar `instante_efetivo` em `fechada_em` faz A ficar com 12:02. A base e o mutante elegeram e reabriram A na sonda. `chamados/models.py:2315` · `chamados/services/fio.py:171` · `chamados/services/acoes_disputa.py:296` |
| Reusar a leitura sob a trava na virada | O teste move o relógio ao adquirir a trava e novamente no carimbo. C6, C7, silêncio e `fechada_em` devem refletir a leitura da trava nesse cenário. `chamados/tests/test_c7_tela_admin_encerra.py:635,645,651,663,667,669` | Gravar um novo `_tz.now()` no save desloca `fechada_em` para depois da virada. Ler antes da trava deixa o horário um minuto cedo. Omitir `quando` atrasa o silêncio, e antecipar o callback usa o carimbo anterior. `chamados/models.py:2263,2289,2315,3515,3707,3713` |
| Preservar a `RECUSA` adiantada da c5 | A `RECUSA` das 12:01 deve dar lugar a `silencio_decidido`. `chamados/tests/test_c7_tela_admin_encerra.py:710,728,733` | Filtrar só `REABERTURA` deixa `RECUSA` por último e a tarefa volta a pedir `responder`. `chamados/models.py:4868` · `chamados/services/tarefa_do_dia.py:170,183` |
| Preservar a `REABERTURA` adiantada | Os testes exigem o silêncio no maior instante entre a trava e a reabertura. `chamados/tests/test_c7_tela_admin_encerra.py:698,704` | Suprimir o piso deixa o silêncio antes da reabertura adiantada. Ler antes da trava perde o instante posterior da trava. `chamados/models.py:2263,4870,4878` |
| Preservar a chave do reenvio | Persiste a seleção inteira, relê a chave na instância antiga e limpa a chave em ambas as reaberturas. `chamados/tests/test_c7_tela_admin_encerra.py:468,537,564,571` | Gravar só as carimbadas troca `[A, B]` por `[B]`. Omitir a chave do `refresh` deixa a instância antiga sem a seleção. Omiti-la do `save` de uma reabertura conserva a seleção anterior. `chamados/models.py:2247,2319,2548,2573` |

A sonda em memória exercitou o fecho, o seletor e a ação de reabertura com dublês de persistência, trava e C6. Também conferi a compilação dos três arquivos e executei sete verificações estáticas sem banco. Suite Django com ORM, HTML renderizado, contenção real e incidência em produção **[nao verificado]**. A certificação fica com Code e Opus. `chamados/models.py:2263,2315` · `chamados/tests/test_c7_tela_admin_encerra.py:764` · `chamados/tests/test_selo_resolucao_um_escritor.py:152`

### `fechada_em`

- **Escrita.** `DisputaSupervisao.fechar` grava o horário. `reabrir_admin` e `reabrir_sistema` gravam `None`. `chamados/models.py:2315,2322,2542,2568`
- **Leitura.** O seletor compartilhado pelo cartão e pelo POST ordena por horário e, no empate, pelo maior PK. A mensagem do fecho, a recusa de novo fecho e o modal exibem a data. A propriedade `aberta`, a fila do app e os signals consultam a nulidade. `chamados/services/fio.py:160,350` · `chamados/services/acoes_disputa.py:296` · `chamados/views_disputa_admin.py:84` · `templates/chamados/partials/modal_fio.html:407` · `chamados/models.py:2019,2167` · `chamados/services/pergunta_no_app.py:88` · `chamados/signals.py:29,131,155`

### Fila

- `ATOS_QUE_COMPENSAM` inclui `DEVOLUCAO`, que preserva a resposta e devolve ao admin para validar. `chamados/models.py:4513` · `chamados/services/validacao.py:249,265` · `chamados/services/tarefa_do_dia.py:172`
- `ABSORCAO` rejeitada pode exigir resposta do colaborador. A porta de rejeição tenta reabrir as perguntas recuperáveis. `chamados/services/tarefa_do_dia.py:185` · `chamados/services/materializacao.py:1287,1293`
- O modo integral mantém leituras independentes para o carimbo e para o fecho. A cascata de desligamento usa esse modo. `chamados/models.py:2289,2315,3515` · `colaboradores/services/desligamento.py:167`

## 29/11 02:25 · sessao 1137efa446df · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c9 pelo retorno do POST nativo.** A rota recusa corretamente o formulário sem o par, mas devolve um fragmento do fio que não exibe “Recarregue a pagina” na navegação do detalhe. No modal do painel, o HTMX lê o aviso e substitui o conteúdo. `app/templates/chamados/detalhe_local.html:319`, `app/templates/core/_dialogo.html:228`, `app/chamados/views.py:1398`, `app/core/respostas.py:74`, `app/templates/core/_dialogo.html:78`.

Conferi os 11 arquivos do delta `880cb9f54..6f9211897` contra o commit e rodei sondas em memória sobre os ramos de POST. Suíte Django, navegador, troca real de workers e ocorrência ou volume em produção **[nao verificado]**.

## 1. Emissores vivos — SEM ACHADO no par

| Emissor | O que envia e o que mostra |
|---|---|
| Detalhe | POST nativo. O PK oculto vem de `chamado.disputa_obj.pk`, a mesma disputa publicada como `disputa_aberta` no cabeçalho. O hidden, o rótulo e a confirmação leem o mesmo `n`. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:423`, `app/templates/chamados/detalhe_local.html:273`, `app/templates/chamados/detalhe_local.html:319`. |
| Modal | POST HTMX. O PK oculto e o cabeçalho leem `chamado.disputa_obj.pk`. O hidden, o rótulo e a confirmação leem o mesmo `n_apaga`. A confirmação só aparece com contagem positiva. `app/templates/chamados/partials/modal_fio.html:126`, `app/templates/chamados/partials/modal_fio.html:404`. |

Esses são os dois formulários encontrados para a rota nomeada ou seu caminho literal na cópia. As views renderizam esses templates. O JS do painel carrega e ativa o parcial. O push de reabertura e o de recobrança enviam título e texto, sem link POST. E-mail ou integração externa à cópia **[nao verificado]**. `app/chamados/urls.py:20`, `app/chamados/views.py:557`, `app/chamados/views.py:935`, `app/chamados/views.py:1401`, `app/templates/chamados/painel_gestao.html:528`, `app/chamados/views.py:1461`, `app/chamados/services/disputa_emissao.py:1850`, `app/chamados/fcm_utils.py:101`.

**FILA — casca VA/VT.** A fila injeta o mesmo parcial em `#painel-conteudo`, sem chamada local a `htmx.process`. O formulário aponta para `#fio-conteudo`, presente no painel de chamados. O clique nessa casca **[nao verificado]**. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:85`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:116`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/painel_gestao.html:260`.

## 2. Recusa e deploy — BLOQUEIA o retorno nativo, SEM ACHADO de escrita de negócio [nao verificado]

- **SEM ACHADO — recusa antes da trava.** Com permissão e disputa aberta elegível, faltar qualquer campo devolve `aviso` com “O formulario de reabertura esta incompleto. Recarregue a pagina.” A recusa sai antes do `atomic` e preserva respostas, atos de reabertura, prazo e followups da ação. O envelope emite um `WARNING` de recusa e, no POST nativo, enfileira uma Django message. Permissão negada ou ausência de disputa elegível têm precedência e devolvem suas próprias mensagens. `app/chamados/views.py:1406`, `app/chamados/views.py:1416`, `app/chamados/views.py:1425`, `app/core/respostas.py:74`, `app/core/recusa_critica.py:70`.
- **BLOQUEIA — o que aparece.** No painel, a resposta `200` traz o parcial atualizado e o aviso em `HX-Trigger`, que o JS mostra em toast. No detalhe, `hxConfirmSubmit` chama `form.submit()` e navega para a resposta `200`. A view devolve o parcial do modal, sem a casca que renderiza a mensagem. O teste legado verifica o cabeçalho `HX-Trigger` num POST nativo e deixa a mensagem visível sem cobertura. `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/core/_dialogo.html:78`, `app/templates/core/_dialogo.html:228`, `app/chamados/views.py:1398`, `app/templates/chamados/partials/modal_fio.html:1`, `app/templates/base.html:334`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`.
- **FILA — janela de deploy.** O Python e o modal entram no mesmo commit. O HUP gracioso drena os workers e espera a troca de PIDs. HTML novo com Python c8 já envia o par que c8 confere. HTML antigo em aba aberta ainda pode postar sem o par para c9, mesmo após a troca de workers. O painel injeta o HTML no DOM e o service worker não intercepta POST nem inclui esse template no cálculo da sua versão. Cache efetivo do loader em produção, restauração por histórico do navegador ou HTMX e duração da janela **[nao verificado]**. `app/chamados/views.py:1416`, `app/templates/chamados/partials/modal_fio.html:405`, `880cb9f54:app/chamados/views.py:1416`, `880cb9f54:app/templates/chamados/partials/modal_fio.html:405`, `bin/deploy.sh:323`, `bin/deploy.sh:352`, `app/templates/chamados/painel_gestao.html:528`, `app/static/sw.js:33`, `app/core/views.py:523`.

## 3. Zero e alcance — SEM ACHADO na guarda, FILA no anúncio do efeito

- **SEM ACHADO — mesmo contrato no POST.** Ambos enviam `0` explicitamente. Sob a trava, o PK ainda precisa coincidir e o juiz precisa continuar contando zero corrigíveis. Com pendente viva, a rota recobra, renova o SLA e tenta enviar push. Esse ramo preserva as respostas e não grava ato de reabertura. Com apenas pendentes mortas, avisa que não há nada a cobrar. `app/templates/chamados/detalhe_local.html:323`, `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/views.py:1429`, `app/chamados/services/disputa_emissao.py:1815`, `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71`.
- **FILA — pode atingir perguntas que o usuário não viu no cartão.** Com zero, o detalhe confirma “APAGA as 0 resposta(s)” e o modal não pede confirmação. Nenhum dos dois anuncia o conjunto de pendentes que o POST vai recobrar. A view lê a disputa inteira, inclusive uma pendente viva de outro cartão ou surgida depois do GET, desde que o total de corrigíveis continue zero. Com contagem positiva, o teste do furo já codifica o outro caso: a irmã não aparece na lista do detalhe e o POST do modal registra os dois atos. Uma troca de perguntas que preserve PK da disputa e contagem também passa. `app/templates/chamados/detalhe_local.html:316`, `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/fio.py:319`, `app/chamados/views.py:1429`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:115`.

## 4. Oito vizinhos e REDs — SEM ACHADO de enfraquecimento, FILA na cobertura

| Vizinho | Veredito |
|---|---|
| `test_b8_smoke_reabertura` | **SEM ACHADO.** Ainda exige que supervisão zere a resposta com o teto do colaborador esgotado. `app/chamados/tests/test_b8_smoke_reabertura.py:69`. |
| `test_chamados_views_s109` | **SEM ACHADO.** Mantém o caso feliz e a proteção da materializada. No negativo, calcular o anúncio com o juiz deixa o teste alcançar a escrita se o próprio juiz passar a incluir a materializada. A asserção continua conferindo o carimbo. `app/chamados/tests/test_chamados_views_s109.py:352`, `app/chamados/tests/test_chamados_views_s109.py:370`. |
| `test_e4c_f5_voltaC3_reabrir` | **SEM ACHADO.** Passa a postar os campos do HTML e mantém as verificações de sucesso, rótulo após o POST e contagem chamada uma vez no novo GET. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:104`. |
| `test_e4d_contrato_rota_b_deploy` | **SEM ACHADO.** Preserva as asserções do GET c2 e acrescenta POST, ausência de ato e push, resposta preservada e aviso no cabeçalho. O form histórico é extraído do `<title>`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`. |
| `test_f5_v5_guarda_sob_trava` | **SEM ACHADO.** Ainda exige que a intercalação aconteça, que a resposta fique intacta e que não haja reabertura nem sucesso. `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:49`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66`. |
| `test_reabrir_pendente_pelo_juiz` | **SEM ACHADO.** O zero explícito conserva os casos de viva, morta e mistura. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:55`, `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:66`. |
| `test_recobrar_questionario` | **SEM ACHADO.** O zero continua passando pelos casos de prazo, trilha e push. O caso positivo de reabertura envia `1` e ainda exige limpar a resposta. `app/chamados/tests/test_recobrar_questionario.py:70`, `app/chamados/tests/test_recobrar_questionario.py:81`, `app/chamados/tests/test_recobrar_questionario.py:113`. |
| `test_ui4_reabrir_por_destino` | **SEM ACHADO.** Mantém recobrança e reabertura pelo furo, recobrança pelo container e mensagem sem disputa. `app/chamados/tests/test_ui4_reabrir_por_destino.py:44`. |

| RED novo ou ampliado | Mutante e asserção atingida |
|---|---|
| Par e efeito pelo modal | Retirar qualquer hidden derruba a igualdade com o detalhe. Com o par, o teste exige os dois IDs de reabertura. `app/templates/chamados/partials/modal_fio.html:408`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:129`. |
| Modal anuncia `1`, trava relê `2` | Retirar a comparação de quantidade leva duas perguntas ao escritor e derruba a asserção de zero atos. Na sonda com c8 e o POST antigo, reabre uma, pelo recorte anterior à trava. `app/chamados/views.py:1426`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209`, `880cb9f54:app/chamados/views.py:1426`. |
| Metades ausentes | Trocar `or` por `and` derruba o aviso esperado. O subcaso novo, só com a contagem, fecha a lacuna do c8/ver1. `app/chamados/views.py:1418`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:220`. |
| Ambos ausentes | Restaurar XOR e contagem opcional volta a chamar recobrança no caso pendente e a reabrir a resposta no POST legado. Restaurar só XOR já derruba a asserção da mensagem. `app/chamados/views.py:1418`, `app/chamados/views.py:1430`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`. |

**FILA — selo sem mordida em duas bordas.** Deslocar a guarda de ausência para logo depois da releitura sob a trava preserva as asserções dos casos de anúncio ausente. Eles conferem mensagem e efeitos, sem espiar a trava. O zero positivo é montado à mão nos testes de recobrança. O teste de render após reabrir confere apenas o rótulo nesse estado, então omitir o hidden da contagem quando ela vale zero escapa a esses testes. Mutantes na suíte Django **[nao verificado]**. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:220`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`, `app/chamados/tests/test_recobrar_questionario.py:70`, `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:116`.

## 5. Quem escreve e quem lê — SEM ACHADO nos dois campos

| Campo | Escritores e leitores |
|---|---|
| `disputa_anunciada` | Os dois templates serializam `chamado.disputa_obj.pk`. A view lê `request.POST` e passa o valor a `corrigiveis_sob_a_trava`, que compara o PK relido. `app/templates/chamados/detalhe_local.html:324`, `app/templates/chamados/partials/modal_fio.html:408`, `app/chamados/views.py:1416`, `app/chamados/views.py:1426`, `app/chamados/services/acoes_disputa.py:113`. |
| `corrigiveis_anunciadas` | Os dois templates serializam a contagem do mesmo juiz. No modal, a tag reutiliza a contagem por PK durante o render. A view lê e compara `str(n)` sob a trava, antes de reabrir ou recobrar. São campos de formulário, sem persistência nesses caminhos. `app/templates/chamados/detalhe_local.html:325`, `app/templates/chamados/partials/modal_fio.html:409`, `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/views.py:1417`, `app/chamados/views.py:1429`. |

## 6. Classes

| Classe | Veredito |
|---|---|
| Segundo juiz | **SEM ACHADO no delta.** A eleição unitária delega ao lote. Render e POST usam `perguntas_corrigiveis`. **FILA** no fallback por destino do juiz existente, cuja consulta exige disputa aberta e não filtra a vida da pergunta que elege. `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:148`, `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/services/acoes_disputa.py:121`, `app/chamados/juizes.py:1855`. |
| Segundo escritor | **SEM ACHADO.** A reabertura delega ao lote que registra o ato e descarimba. A recobrança usa as portas de SLA, nota e auditoria. `app/chamados/views.py:1433`, `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1841`. |
| Relógio fora da borda | **SEM ACHADO no instante dos atos.** Reabertura e SLA tomam o relógio sob a trava. **FILA** no instante da leitura de vida, resolvido pelo juiz sob demanda, sem um `agora` comum passado pela view. `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/services/disputa_emissao.py:1843`, `app/chamados/views.py:1439`, `app/chamados/juizes.py:911`, `app/chamados/juizes.py:1568`. |
| Derivação paralela | **FILA.** A lista do modal seleciona a primeira aberta própria por container sem o `-pk` do cabeçalho. Na recobrança, o aviso conta as vivas sem resposta, enquanto nota e auditoria contam todas as sem resposta. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:349`, `app/chamados/views.py:1439`, `app/chamados/services/disputa_emissao.py:1838`. |
| Selo sem mordida | **FILA.** A linha `LEI-AKITA` consta no corpo do commit. Os REDs distinguem os mutantes centrais pela leitura e pela sonda de ramos. As lacunas de trava e render zero estão no item 4. `CLAUDE.md:28`, `CLAUDE.md:62`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227`. |
| Ordem de trava | **SEM ACHADO de inversão nova.** Colaborador → Disputa → Chamados por PK → escrita do lote. **FILA** para a comparação com o `ch` carregado antes da trava e para push e render síncronos dentro do `atomic` da recobrança. Concorrência entre conexões **[nao verificado]**. `app/chamados/views.py:1396`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/models.py:2969`, `app/chamados/models.py:2979`, `app/chamados/models.py:2991`, `app/chamados/views.py:1441`, `app/chamados/services/disputa_emissao.py:1850`. |
| Campo com dois significados | **SEM ACHADO no par. FILA** em `disputa_obj`, que no detalhe representa a aberta elegível e no fio também serve ao histórico. A supervisão só recebe o form do modal no ramo de disputa aberta. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/fio.py:352`, `app/templates/chamados/partials/modal_fio.html:362`. |
| `except` que engole | **FILA.** A reabertura captura exceção do push e ainda diz que notificou. A recobrança absorve e registra a exceção, e a view ignora o retorno. A função FCM também pode devolver `ok=False` sem levantar exceção. `app/chamados/views.py:1441`, `app/chamados/views.py:1461`, `app/chamados/services/disputa_emissao.py:1850`, `app/core/observ.py:86`, `app/chamados/fcm_utils.py:101`. |
| Fallback sem anúncio | **SEM ACHADO na rota nomeada. FILA na outra porta.** Os POSTs genéricos do fio e do modal ainda despacham `acao_reabrir_disputa`, que alcança o mesmo escritor sem ler o par. O ramo tem teste por POST direto. Emissor de tela para esse despacho não apareceu na busca da cópia. `app/chamados/views.py:1418`, `app/chamados/views.py:675`, `app/chamados/views.py:959`, `app/chamados/services/fio.py:795`, `app/chamados/services/acoes_disputa.py:125`, `app/chamados/tests/test_paridade_fio_modal.py:83`. |

## 29/11 02:24 · sessao dbc41f7c8ac1 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**BLOQUEIA — `fechada_em` passou a misturar a hora efetiva do `SILENCIO` com a hora do relógio. Isso pode fazer a reabertura administrativa escolher uma disputa fechada antes de outra do mesmo chamado.** O bloqueante anterior, `RECUSA` adiantada, está curado na origem para o POST por pergunta. [app/chamados/models.py:2206, :2285, :2311, :4858] [app/chamados/services/fio.py:160] [app/chamados/services/acoes_disputa.py:295] [nao verificado]

Os hashes dos dois arquivos da cópia coincidem com os blobs finais do diff anexado. O hash do commit e o intervalo Git `9b35e4f42..HEAD` são **[nao verificado]**. Conferi o código e executei em memória o cálculo do instante, o leitor da tarefa e o seletor da reabertura. Execução ORM dos REDs, contenção real, banco, logs e incidência em produção **[nao verificado]**. [app/chamados/models.py:2311, :4858] [app/chamados/tests/test_c7_tela_admin_encerra.py:661, :702]

## 1. `RECUSA` adiantada e conjunto de atos

- **SEM ACHADO — cura da `RECUSA` no POST.** A recusa limpa resposta e carimbo. Sob a trava, o fecho relê as decisões e eleva o instante até a `RECUSA` adiantada. A porta atribui `materializada_em` antes de avaliar o callback que monta `SILENCIO.ato_em`. No empate, o PK maior põe `SILENCIO` por último. Em memória, a c5 retornou `('silencio_decidido', [])` no horizonte da recusa. O filtro antigo retornou `responder` para o colaborador. [app/chamados/services/validacao.py:1020] [app/chamados/services/disputa_emissao.py:1696, :1715] [app/chamados/models.py:2260, :2285, :3703, :3709, :4864] [app/chamados/services/tarefa_do_dia.py:170, :183, :388]
- **FILA — `ATOS_QUE_COMPENSAM` tem outro significado.** A tupla é a regra F5 de avanço do instante dos atos compensadores. `DEVOLUCAO` preserva a resposta e devolve **ao admin** para validar. `REABERTURA` comum e `RECUSA` devolvem ao colaborador. A `REABERTURA` marcada como ressuscitação também está na tupla, mas a tarefa a exclui antes de eleger a última decisão. [app/chamados/models.py:4506, :4608, :4877] [app/chamados/services/validacao.py:249, :265] [app/chamados/services/tarefa_do_dia.py:170, :395]
- **FILA — há outros ramos que exigem ação do colaborador.** `ABSORCAO` rejeitada e `RESPOSTA` sem texto podem exigir `responder`. `ABSORCAO` aguardando documento exige `entregar_documento`. Em memória, uma `ABSORCAO` rejeitada adiantada ficou depois do `SILENCIO` e devolveu `responder`. No fluxo normal, a rejeição tenta gravar `REABERTURA` para as absorvidas recuperáveis. Os escritores atuais rejeitam o meio-par de resposta. Reprodução completa desses casos pelo POST **[nao verificado]**. [app/chamados/services/tarefa_do_dia.py:166, :185] [app/chamados/services/materializacao.py:1235, :1287, :1293] [app/chamados/services/fio.py:1890] [app/chamados/models.py:4864]
- **SEM ACHADO — demais leitores da tupla.** `_no_ultimo_ato`, dentro de `registrar`, aplica o máximo por pergunta aos três atos. O vigia I23 conta esses mesmos atos acima de `agora + 1 min`. A c5 mantém a composição da tupla e acrescenta o consumo em `instante_do_silencio`. Alterar a tupla mudaria tanto a gravação quanto o universo do vigia. Nos testes, há um dublê que copia a tupla e um mutante que a amplia para todos os atos. [app/chamados/models.py:4509, :4864, :4889, :4896, :4972] [app/chamados/management/commands/auditar_invariantes_chamados.py:1131] [app/chamados/tests/test_e4_expand.py:400] [app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:151] [nao verificado]

## 2. `fechada_em` e coerência C6/C7

- **SEM ACHADO — igualdade dentro do fecho selecionado.** O `agora` efetivo chega à seleção C6, ao `SILENCIO`, à releitura C7 depois dos carimbos e a `fechada_em` quando a disputa fecha. Se ainda houver fio vivo ou resposta sem veredito, o C7 mantém a disputa aberta. [app/chamados/models.py:2068, :2206, :2260, :2285, :2306]
- **BLOQUEIA — ordem usada pela reabertura.** Se A fecha às 12:00 com `RECUSA.ato_em=12:02`, a c5 grava `fechada_em=12:02`. Se B, do mesmo chamado, fecha depois às 12:01 com o relógio corrente, o seletor escolhe **A**. Confirmei a inversão em memória com o seletor da cópia. O cartão usa a mesma escolha e o POST reabre a disputa eleita. Há teste do fluxo com duas fechadas do mesmo chamado. [app/chamados/models.py:2311, :4864] [app/chamados/services/fio.py:160, :350] [app/chamados/services/acoes_disputa.py:295] [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:178] [nao verificado]
- **FILA herdada — modo integral.** Pode gravar `fechada_em` anterior ao `SILENCIO`: o carimbo lê `now()` primeiro e o fecho lê outro `now()` depois. Se o relógio recuar de 12:01 para 12:00 entre ambos, a ordem persistida se inverte. Esse ramo também fica sem o piso da `RECUSA` e sem o horizonte único da seleção C6/C7. A cascata de desligamento chama esse caminho. [app/chamados/models.py:2206, :2260, :2277, :2306, :2311, :3511] [app/colaboradores/services/desligamento.py:164]

## 3. Mordida dos REDs

| Veredito | Mutante e ponto de falha |
|---|---|
| **SEM ACHADO — `RECUSA` nova** | Voltar a `d.ato == cls.REABERTURA` deixa `RECUSA` por último às 12:01. A leitura exige `silencio_decidido` na linha 720. A inversão também falha na comparação `(ato_em, pk)` da linha 725. Reproduzi a troca de saída do leitor em memória. [app/chamados/models.py:4864] [app/chamados/tests/test_c7_tela_admin_encerra.py:702, :720, :725] |
| **SEM ACHADO — reabertura adiantada e relógio antes da trava** | Tirar o ajuste deixa o silêncio antes da reabertura adiantada e falha na ordenação. Ler o relógio antes da trava deixa o carimbo no máximo no instante da reabertura, enquanto o outro RED exige o instante posterior da trava. [app/chamados/models.py:2260, :4864] [app/chamados/tests/test_c7_tela_admin_encerra.py:664, :683, :690, :696] |
| **SEM ACHADO — virada** | Tirar `quando=agora` faz `SILENCIO.ato_em` cair depois da virada e falhar na linha 659. Restaurar `_tz.now()` só no fecho falha na linha 661. Avaliar o callback antes de atribuir o carimbo também falha na linha 659, pois a fixture começa com carimbo anterior. [app/chamados/models.py:2285, :2311, :3511, :3703] [app/chamados/tests/test_c7_tela_admin_encerra.py:635, :659, :661] |
| **SEM ACHADO — chave do reenvio** | Gravar só as carimbadas faz persistir `[B]` onde o teste exige `[A,B]`. Tirar a chave do `refresh` quebra o segundo reenvio da instância velha. Tirar a chave do `save` de qualquer reabertura deixa a seleção antiga na releitura. [app/chamados/models.py:2155, :2244, :2315, :2544, :2569] [app/chamados/tests/test_c7_tela_admin_encerra.py:468, :537, :564, :571] | [nao verificado]

## 4. Quem escreve e quem lê

| Campo ou função | Escrita, leitura e significado |
|---|---|
| **SEM ACHADO — `ato_em`** | `DecisaoPergunta.registrar` persiste. Os produtores são resposta humana, automática e pela trilha, validação, devolução, recusa/reabertura, retratação, absorção e silêncio. O passivo copia os instantes das colunas. O sentido é **instante efetivo do ato**: a redução e a face SQL ordenam por instante e PK, a tarefa corta pelo horizonte, o modal exibe e o I23 mede adiantamento. Na absorção vigente, o instante casa com o carimbo e o PK ordena a inserção. [app/chamados/models.py:2285, :2445, :3618, :3876, :4601, :4650, :4719, :4848, :4972] [app/chamados/services/disputa_emissao.py:1565, :1696, :1762, :1797] [app/chamados/services/validacao.py:176, :315, :394] [app/chamados/services/materializacao.py:1149] [app/ponto/services/veredito_celula.py:200] [app/chamados/management/commands/backfill_decisoes_pergunta.py:358] [app/chamados/services/tarefa_do_dia.py:388] [app/templates/chamados/partials/modal_fio.html:210] [app/chamados/management/commands/auditar_invariantes_chamados.py:1131] |
| **BLOQUEIA — `fechada_em`** | `fechar` grava o valor. `reabrir_admin` e `reabrir_sistema` limpam. Estado aberto, fila do app e signals leem a nulidade. A tela apresenta o valor como hora do fecho e o fio ordena por ele. A nulidade continua coerente. A ordenação e a apresentação recebem agora uma mistura de hora efetiva e hora do relógio. [app/chamados/models.py:2017, :2311, :2318, :2538, :2564] [app/chamados/services/pergunta_no_app.py:88] [app/chamados/signals.py:29, :131, :155] [app/chamados/views_disputa_admin.py:84] [app/chamados/services/fio.py:160, :254] |
| **SEM ACHADO — `instante_do_silencio` como escrita** | É cálculo em memória, chamado por `_guardas` no fecho selecionado. Lê decisões já carregadas e devolve um piso temporal que o chamador usa para seleção, carimbo e C7. O efeito desse piso sobre o dia civil e sobre as irmãs está na fila abaixo. [app/chamados/models.py:2192, :2206, :2260, :2285, :2308, :4858] |

## 5. Classes estruturais

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO.** A seleção usa C6 e o fecho selecionado consulta C7, que delega a redução a C15. A view apresenta o retorno da porta. [app/core/juizes.py:298, :307] [app/chamados/models.py:2068, :2209, :2308] [app/chamados/views_disputa_admin.py:75] |
| 2º escritor | **SEM ACHADO no delta.** O callback roda depois da atribuição do carimbo. O mesmo `registrar` salva projeção e linha. O receiver de outbox cede a emissão a essa porta. O veredito do dia é outro produtor de `SILENCIO` que usa a mesma porta. [app/chamados/models.py:3703, :3709, :4968, :4986] [app/chamados/signals.py:255] [app/ponto/services/veredito_celula.py:200] |
| Relógio fora da borda | **FILA.** O integral conserva leituras independentes. No selecionado, até uma escolhida que não será carimbada pode adiantar o horizonte usado para julgar uma irmã, inclusive mudando o dia civil e a janela viva. [app/chamados/models.py:2206, :2260, :2311, :3511] [app/chamados/juizes.py:637, :937, :1571] |
| Derivação paralela | **FILA.** C6 reduz a sequência inteira e depois projeta os campos no horizonte. A tarefa corta as linhas antes da redução. Uma `RECUSA` futura pode já ter zerado a resposta para o primeiro leitor enquanto o segundo ainda vê a resposta anterior. A guarda de resposta sem veredito também lê a composta atual. [app/chamados/models.py:2061, :4696, :4725, :4795] [app/chamados/juizes.py:1479, :1502] [app/chamados/services/tarefa_do_dia.py:394, :434] |
| Selo sem mordida | **FILA.** O selo textual aceita o prefixo de `update_fields` sem verificar a seleção. O teste de rollback injeta falha no primeiro carimbo. Os REDs de instante também deixam passar, pelas asserções presentes, um mutante que grava em `fechada_em` só o relógio bruto sob a trava, mantendo o `SILENCIO` elevado. A virada testa a igualdade sem compensador adiantado e o RED de recusa não confere `fechada_em`. [app/chamados/tests/test_selo_resolucao_um_escritor.py:231] [app/chamados/tests/test_c7_tela_admin_encerra.py:635, :702, :727] | [nao verificado]
| Ordem de trava | **SEM ACHADO** entre fecho aberto e reabertura do questionário. **FILA** no reenvio com instância já fechada, que pode responder pela foto antiga antes da trava se outra chamada reabriu a disputa. [app/chamados/models.py:2167, :2237, :2270, :2538, :2564, :2630, :3099] |
| Campo com dois significados | **BLOQUEIA** em `fechada_em` pelo efeito na escolha da disputa. **FILA** no histórico de `materializada_em`, que descreve `admin_decidiu` como “o fato do dia foi registrado”. [app/chamados/models.py:2311, :2285] [app/chamados/services/fio.py:160] [app/chamados/services/historico.py:99] |
| `except` que engole e fallback | **FILA herdada.** O POST captura a recusa tipada. C6 registra falhas e pode retornar `False` quando o juiz de materialização falha. A trilha e os receivers de fecho operam em best-effort. O fallback normal de `instante_do_silencio` sem compensador devolve o `agora` recebido. [app/chamados/views_disputa_admin.py:75] [app/chamados/juizes.py:667, :1580, :1593] [app/core/observ.py:85, :129] [app/chamados/signals.py:47, :166] [app/chamados/models.py:4864, :4869] |
| Relógio solto em teste | **SEM ACHADO.** A classe congela o relógio e os REDs movem explicitamente o tempo nos pontos de recusa, carimbo e trava. [app/chamados/tests/test_c7_tela_admin_encerra.py:70, :621, :644, :667, :705] | [nao verificado]

## 29/11 02:22 · sessao 0870071ba817 · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c1.** O merge confere o hash de `bin/` e de migrations, mas aceita texto sem prova de autoria como aprovação do Opus. O leitor dessa aprovação é código liberado ao Codex. O deploy também pode aplicar uma migration presente na árvore viva sem consultar a aprovação. `bin/disjuntor.py:197–200,1341–1395` · `bin/codex_pergunta.sh:181–193` · `bin/deploy.sh:185–234,306–317,339–343`

Conferi a cópia em modo somente leitura e usei o diff fornecido para comparar com a base. A cópia veio sem metadados Git. O hash, as execuções completas dos selos e o estado da produção ficam **[nao verificado]**.

## 1. BLOQUEIA — contrato literal

| Cláusula | Resultado na cópia |
|---|---|
| Codex escreve o restante de `bin/` na cópia | **SEM ACHADO no desenho do acesso.** O wrapper exige `app/` e `bin/` canônicos, revalida antes do executor e passa `-C` em `app/` e `--add-dir` em `bin/`. O selo usa executor falso. Escrita real em `bin/` **[nao verificado]**. `bin/codex_pergunta.sh:475–485,785–810` · `bin/tests/test_codex_pergunta.sh:120–137,467–469` |
| Lista fechada, `.claude/` inteira, `.git*`, hooks ativos fora, legado como código comum | **BLOQUEIA.** Os 12 nomes e as duas regras de diretório/prefixo estão presentes. O legado `app/core/hooks/` cai na regra comum de `app/`. Há fontes de hooks configurados fora dos 12 e selos reconhecidos por menção textual. `bin/codex_pergunta.sh:174–193,238–249` · `.claude/settings.json:14–29,34–57` · `app/docs/BACKLOG.md:2503` |
| Migrations na cópia, mão única, Opus antes de qualquer aplicação | **BLOQUEIA.** O aceite cobre migrations sob `app/` e `bin/`. A migration do mensageria fica fora das raízes graváveis, embora apareça na matriz do dossiê. Mão única está preservada. A aplicação ainda carece de uma verificação de aprovação no deploy. `bin/codex_pergunta.sh:170–182,805–810` · `mensageria/nucleo/migrations/0001_initial.py:7` · `bin/mao_unica.py:23,199–207` · `bin/deploy.sh:306–317,339–343` |
| Opus final do diff que pousa, inclusive caso 7 | **BLOQUEIA.** A porta roda antes da distinção mão única/mão dupla e abrange qualquer `bin/`. O hash deixa de fora o restante da árvore, inclusive alterações só em `.claude/` ou `.gitignore`. A autoria e o vínculo com a obra ficam abertos. `bin/disjuntor.py:1310–1327,1341–1384` |
| Opus construtor pela exceção, `CLAUDE.md` no mesmo commit, entrada após FERIADO, pouso próprio de instrumento | **FILA.** O diff fornecido inclui `CLAUDE.md` junto com as mudanças de instrumento. A regra de pouso próprio está escrita. A última posição do FERIADO no guia ainda é “espera valida”; autoria, exceção efetivamente usada, pouso do FERIADO e pouso próprio desta c1 **[nao verificado]**. `CLAUDE.md:358–361,388–403,421–426` · `app/docs/MODO-CHAT-CODEX.md:73–75` |
| Sete REDs antes e sete GREENs depois, selo com mutante | **BLOQUEIA o aceite literal.** Há casos e mutantes no código. O laudo declara cura anterior à captura do RED e casos 3 e 6 vermelhos pela forma de `--add-dir`, enquanto o comportamento que deveriam provar já passava. A cronologia e os recibos de execução **[nao verificado]**. `bin/tests/test_codex_pergunta.sh:45–52,479–490` · `bin/tests/test_wrapper2_lista_fechada.sh:21–67,99–129` |

## 2. BLOQUEIA — lista fechada e autoridade dos guardas

- **Uma função, dois leitores com entradas diferentes.** O inventário e `agente_nega` executam o mesmo `fechada()`. O inventário lê a worktree e o blob da base. O Agent lê o arquivo regular na raiz. Um selo novo pode ser recusado ao Codex e, enquanto ausente na raiz, também deixar de habilitar o Opus. A tupla executável é única. As enumerações do prompt, do `CLAUDE.md` e do selo são cópias textuais. `bin/codex_pergunta.sh:184–194,238–248,667–669` · `bin/disjuntor.py:2161–2175,2253–2268` · `CLAUDE.md:389–393` · `bin/tests/test_wrapper2_lista_fechada.sh:18–32`
- **SEM ACHADO para mudanças persistentes pelos atalhos de caminho examinados.** O inventário julga o caminho relativo observado, independentemente de a escrita usar `../` ou caminho absoluto. Git entrega nomes delimitados por NUL, e a varredura compara arquivos e ausências com a base. Renome de arquivo fechado acusa a origem removida. Symlink novo ou alterado e hardlink são recusados. Arquivo novo dentro de `.claude/` ou sob componente `.git*` também cai na regra. Caixa diferente ou quebra de linha dentro do nome literal cria outro nome para esse juiz. Um consumidor que trate a variante como o mesmo alvo **[nao verificado]**. O inventário final enxerga o estado deixado pela chamada. Escrita temporária restaurada durante a execução fica fora dessa prova. `bin/codex_pergunta.sh:174–193,205–257,482–485,785–810,825–856`
- **BLOQUEIA a cobertura semântica.** Conferi 56 de 130 entradas imediatas de `bin/tests/` classificadas pelo juiz na cópia, incluindo `test_lei_akita.sh`. O reconhecimento procura o nome no texto, então uma referência indireta fica fora e uma menção em comentário basta para fechar. Além disso, `handoff_sessao.sh` e `marco_de_clear.py` são alvos de hooks configurados e ficam graváveis pela regra de `bin/`. `bin/codex_pergunta.sh:181–193` · `bin/tests/test_wrapper2_lista_fechada.sh:39–44` · `bin/tests/test_lei_akita.sh:444,1030` · `.claude/settings.json:14–29,34–57`
- **BLOQUEIA por dependência aberta.** `disjuntor.py` importa `orcamento_contexto.py` para abrir o próprio recibo de aprovação. O pre-push e o certificador de pista carregam `recursos.sh`. O deploy executa `arvore_sem_conflito.sh` e `selo_reciclagem.sh`. Todos esses arquivos ficam graváveis pelo Codex. `encadeado.sh` também fica aberto e é chamado pela configuração de crons. A lista protege os arquivos de entrada dos guardas, mas deixa sob outro escritor código que participa dos vereditos ou roda com a autoridade do chamador. `bin/disjuntor.py:197–200,1375–1384` · `bin/pre-push.sh:91–92` · `bin/pista_certifica.sh:19–21,41–45` · `bin/deploy.sh:94–101,302–306` · `app/config/crons.py:1929–1933` · `bin/codex_pergunta.sh:181–193`

## 3. BLOQUEIA — `APROVA-DIFF`

- **Qual árvore.** `commit_msg.sh` passa a árvore efetiva do índice, via `git write-tree`. O disjuntor compara essa árvore com `HEAD`, sem detecção de renomes, e hasheia metadados e caminhos ordenados de `^bin/` ou de um segmento `migrations/`. Mudanças fora desse recorte conservam o digest. O `decode(..., 'replace')` também perde a identidade de nomes Git com bytes UTF-8 inválidos. `bin/commit_msg.sh:19–26,33–41` · `bin/disjuntor.py:1341–1353,2919–2924`
- **O que recusa.** Com `MERGE_HEAD`, árvore informada, caminho guardado e hook ativo, a ausência de linha válida, outro digest ou laudo só de testes devolvem `5` no disjuntor e abortam o commit. A chamada ao B3 está condicionada a `MERGE_HEAD`. Fast-forward e commit comum ficam fora dessa porta. O pre-push mostrado verifica LEI-AKITA e a árvore do push, sem repetir `APROVA-DIFF`. `bin/commit_msg.sh:29–45` · `bin/disjuntor.py:1356–1395` · `bin/pre-push.sh:33–42,65–74`
- **Quem pode escrever.** A porta aceita qualquer arquivo regular elegível em `logs/<OBRA>/final/` com a linha esperada. O teste comprova que texto escrito pelo próprio fixture libera o merge. A escrita direta em `logs/` pelo construtor fica fora do sandbox anunciado, mas a resposta do Codex é promovida a um destino escolhido pelo chamador sob `logs/`, sem excluir `final/`, antes do inventário. Isso dá à saída do Codex um canal até o leitor de aprovação quando o chamador usa esse destino. Uso desse canal em produção **[nao verificado]**. `bin/disjuntor.py:1369–1384` · `bin/tests/test_wrapper2_lista_fechada.sh:113–124` · `bin/codex_pergunta.sh:464–474,765–769,805–832`
- **Qualquer obra declarada vale.** Sim, é furo. O B3 recebe todas as obras declaradas, mas a aprovação retorna sucesso no primeiro par obra/digest que casa, sem vincular os caminhos àquela obra. O teste de “outra obra” só troca o nome dentro do recibo e mantém uma única `OBRA:` no merge. Ele deixa sem prova o caso com duas obras declaradas e um único recibo. `bin/disjuntor.py:1310–1332,1369–1384` · `bin/tests/test_wrapper2_lista_fechada.sh:110–124`

## 4. BLOQUEIA — migration até produção

**SEM ACHADO na classificação e na ordem normal.** `migrations/` segue mão única. Depois da aprovação, o B3 de mão única ainda recusa PARADA e estado ilegível. O ramo construtor chama o executor e o inventário. No deploy, a aplicação do core vem depois dos portões e antes do HUP. O mensageria aplica no boot, com entrada pelo `--restart`. `bin/mao_unica.py:23,199–207` · `bin/disjuntor.py:1313–1332` · `bin/codex_pergunta.sh:800–832` · `bin/deploy.sh:195–234,293–317,335–343` · `docker-compose.mensageria.yml:13–20`

**Há caminho no código sem Opus.** O deploy opera sobre a árvore viva. Sua guarda de conflito confere entradas não resolvidas e marcadores, e uma árvore de merge já preparada, com a migration no disco e ainda sem commit, pode passar por essa guarda. Se os demais portões estiverem verdes e o deploy normal for chamado, a migration do core pode ser aplicada sem que `commit-msg` tenha aprovado a árvore. O guia também manda seguir para deploy ao identificar fast-forward. Execução desse caminho em produção **[nao verificado]**. `bin/arvore_sem_conflito.sh:19–35` · `bin/deploy.sh:94–101,185–234,306–317` · `bin/commit_msg.sh:23–41` · `app/docs/MODO-CHAT-CODEX.md:60–65`

## 5. FILA — coerência dos leitores

CODEX 1/2, RAIAS 3, `OPUS_CONSTROI_TAGS`, `agente_nega` e os casos principais de `test_agente_no_modelo` concordam para `bin/` comum, migrations, `models/`, crons e os nomes fechados usuais. `CLAUDE.md` fica reservado ao Opus no CODEX 1, mas sozinho o arquivo fica sem abertura pelo Agent. A abertura também aceita um pedido misto por um único caminho fechado. O parser do brief divide em whitespace, vírgula e `;`, trata `./` e prefixo de worktree, e deixa `../`, outros absolutos e nomes com quebra de linha com semântica diferente da varredura. `CLAUDE.md:333–337,388–403,421–426` · `bin/disjuntor.py:2080–2083,2187–2202,2247–2268` · `bin/tests/test_agente_no_modelo.sh:137–169`

Encontrei a regra antiga no cabeçalho vivo do wrapper, que ainda diz `bin/` e migrations proibidos e só `-C …/app`. O BACKLOG ainda apresenta como aberta a versão do aval que libera hooks e `.claude/`. PROMPTS conserva esse aval histórico. O guia principal já traz a nova regra de escrita, mas conserva a instrução de deploy em fast-forward. A configuração e os hooks efetivamente ativos na viva **[nao verificado]**. `bin/codex_pergunta.sh:29–36,667–669,805–810` · `app/docs/BACKLOG.md:1937,2503` · `app/docs/PROMPTS.md:3268` · `app/docs/MODO-CHAT-CODEX.md:38,60–65`

## 6. BLOQUEIA — mordida dos selos e RED

| Selo | Mordida conferida no código |
|---|---|
| Lista fechada e inventário | Remover qualquer um dos 12 faz falhar a comparação do bloco E. A bateria do wrapper também neutraliza a consulta ao juiz, a leitura do blob da base, a proteção do symlink de `bin/` e o argumento `--add-dir`. Os controles de edição, remoção e esvaziamento exercitam o selo antigo. Os totais de mutantes mortos do laudo **[nao verificado]**. `bin/tests/test_wrapper2_lista_fechada.sh:23–54` · `bin/tests/test_codex_pergunta.sh:470–490,771–782` |
| Agent | Há mutantes para tirar o juiz, aceitar juiz ausente, recolocar migrations na proibição e retirar tags. O selo dedicado exige `is None` para os casos que devem abrir. O bloco 5 do selo novo é mais fraco, pois aceita uma negativa positiva por motivo diferente de `nao toca nenhum`. `bin/tests/test_agente_no_modelo.sh:137–169,377–412` · `bin/tests/test_wrapper2_lista_fechada.sh:78–96` |
| Mão única e deploy | O bloco 4 usa `app/folha/migrations`, que ainda seria mão única por `folha` se a regra `migrations` sumisse. O selo dedicado usa `app/core/migrations` e tem mutante `sem-migrations`. O selo de deploy morde a ordem operacional, sem testar prova de aprovação antes do apply ou do restart. `bin/tests/test_wrapper2_lista_fechada.sh:69–76` · `bin/mao_unica.py:23,204–207` · `bin/tests/test_mao_unica.sh:38,259` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` |
| Merge e prova real | O bloco 7 cobre comum, fechado e migration com hook real no fixture. Ficam sem mordida autoria, duas obras declaradas, digest parcial e estado F2 explícito. A prova com Codex real ainda tem controle positivo só em `app/`, enquanto o aceite de `bin/` usa executor falso. `bin/tests/test_wrapper2_lista_fechada.sh:99–129` · `bin/tests/prova_codex_pergunta_real.sh:67–74,137–140` · `bin/tests/test_codex_pergunta.sh:120–137,467–469` |

**FILA — `test_codex_sonda` é vermelho anterior pelo motivo citado.** Reapliquei só o filtro de forma, em leitura. Ele conta duas linhas fora do ramo construtor, a mensagem `gate/slot de codex exec` e a chamada real read-only. O diff fornecido preserva ambas e mantém os delimitadores reconhecíveis. O RELATO e o BACKLOG registram o mesmo `rc 1` na main anterior. A execução integral nesta cópia **[nao verificado]**. `bin/tests/test_codex_sonda.sh:88–92,112–113` · `bin/codex_pergunta.sh:703,800–818` · `app/docs/RELATO.md:15782` · `app/docs/BACKLOG.md:2504`

## 7. Classes

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO** na função dos 12. **BLOQUEIA** na definição de selo protegido, reduzida a menção lexical, com entradas diferentes por papel. `bin/codex_pergunta.sh:184–194,238–248` · `bin/disjuntor.py:2161–2175,2258–2268` |
| 2º escritor | **BLOQUEIA.** Recibo aceito sem autoria autenticada e dependências decisórias graváveis pelo construtor. `bin/disjuntor.py:197–200,1369–1384` · `bin/codex_pergunta.sh:181–193,464–474,823` |
| Relógio fora da borda | **SEM ACHADO.** O CLI captura `time.time()` na borda do B3. A porta nova decide por digest e texto. `bin/disjuntor.py:1326–1327,1356–1395,2933–2936` |
| Derivação paralela | **FILA.** As listas do prompt, da documentação e do selo são mantidas à parte da tupla executável. O selo compara a sua cópia com a tupla. `bin/codex_pergunta.sh:188,669` · `CLAUDE.md:389–393` · `bin/tests/test_wrapper2_lista_fechada.sh:18–32` |
| Selo sem mordida | **BLOQUEIA.** Os casos 3 e 6 carecem de RED pelo comportamento exigido. O caso 7 deixa abertas autoria e aprovação cruzada entre obras declaradas. `bin/tests/test_codex_pergunta.sh:45–52,479–490` · `bin/tests/test_wrapper2_lista_fechada.sh:110–124` |
| Ordem de trava | **SEM ACHADO** de inversão nova na admissão. **FILA** para o recibo, lido fora da trava de estado do B3 e sem protocolo de publicação com o escritor. Corrida observada **[nao verificado]**. `bin/codex_pergunta.sh:770–813` · `bin/disjuntor.py:345–361,1313–1327,1369–1384` |
| Campo com dois significados | **BLOQUEIA.** `OBRA:` identifica todas as obras para o B3 e serve como lista de qualquer obra autorizadora para o recibo. `guardado=` vincula um recorte, embora a promessa seja o diff que pousa. `bin/disjuntor.py:1310–1332,1341–1384` · `CLAUDE.md:393–396` |
| `except` que engole erro | **SEM ACHADO novo nessa porta.** Erros de Git e de leitura sobem, e `commit_msg.sh` recusa qualquer retorno diferente de zero. `bin/disjuntor.py:1345–1353,1375–1384,2929–2936` · `bin/commit_msg.sh:39–41` |
| Fallback | **BLOQUEIA** no percurso de pouso. O hook dá autoridade de aprovação só ao merge com `MERGE_HEAD`, e o roteiro manda seguir ao deploy no caso de fast-forward. O deploy tem caminhos de aplicação próprios, sem ler o recibo. `bin/commit_msg.sh:29–42` · `app/docs/MODO-CHAT-CODEX.md:60–65` · `bin/deploy.sh:306–317,339–343` |

## 29/11 02:20 · sessao 8cf04c53f290 · E4D-CONTRATO-ROTA-B · censo · origem=Code

## Escritores

Há dois pontos de escrita de `PerguntaDisputa.chamado_destino` pelas portas da aplicação. `_nascer` grava no nascimento e no reuso, e `reapontar_resolvedora` grava na pergunta existente. Os três `create` de `DisputaSupervisao` gravam `chamado` e `colaborador` juntos. `app/chamados/models.py:3315` `app/chamados/models.py:3326` `app/chamados/services/fio.py:1090` `app/chamados/services/disputa_emissao.py:601` `app/chamados/services/disputa_emissao.py:1137` `app/chamados/services/disputa_emissao.py:1372`

| Campo | Escritor e gravação | Guarda de dono antes da gravação |
|---|---|---|
| `PerguntaDisputa.chamado_destino` | `PerguntaDisputa._nascer`, chamado por `abrir` e `abrir_conversa`. Instancia a pergunta e faz `save(force_insert=True)`. `app/chamados/models.py:3080` `app/chamados/models.py:3098` `app/chamados/models.py:3323` | **Sim.** `recusa_destino_de_outro_colaborador(chamado_destino, disputa.colaborador_id, ...)` roda antes da trava. O helper aceita destino nulo ou `chamado.colaborador_id == colaborador_id`. `app/chamados/models.py:3144` `app/chamados/services/fio.py:1942` |
| `PerguntaDisputa.chamado_destino` | `PerguntaDisputa._nascer`, ramo de reuso da pergunta canônica. Atribui `ex.chamado_destino` e o inclui no `save(update_fields=upd)`. `app/chamados/models.py:3291` `app/chamados/models.py:3315` | **Sim.** Passa pela guarda inicial contra o dono da disputa e por `resolvedora_valida(chamado_destino, ex, ...)` antes da atribuição. O juiz compara com `ex.colaborador_id`. `app/chamados/models.py:3144` `app/chamados/models.py:3281` `app/chamados/juizes.py:2449` |
| `PerguntaDisputa.chamado_destino` | `fio.reapontar_resolvedora`, inclusive para limpar o destino com `None`. `app/chamados/services/fio.py:1029` `app/chamados/services/fio.py:1088` | **Sim, pela coluna da pergunta.** Compara `chamado.colaborador_id` com `p.colaborador_id` antes de datar ou travar. Depois chama `resolvedora_valida` antes do `save`. A identidade no nascimento deriva `p.colaborador_id` da disputa. `app/chamados/services/fio.py:1026` `app/chamados/services/fio.py:1070` `app/chamados/models.py:3908` |
| `DisputaSupervisao.chamado` e `.colaborador` | `_abrir_ou_agregar_disputa`, no `create`. `app/chamados/services/disputa_emissao.py:601` | **Igualdade por construção.** O container vem de `ChamadoColaborador.abrir(colaborador=colaborador, ...)` e o `create` usa esse mesmo colaborador. A porta do chamado restringe a busca e o `get_or_create` a esse dono. `app/chamados/services/disputa_emissao.py:582` `app/chamados/services/disputa_emissao.py:602` `app/chamados/models.py:972` `app/chamados/models.py:995` `app/chamados/models.py:1037` |
| `DisputaSupervisao.chamado` e `.colaborador` | `criar_disputa_a_partir_de_chamados_orfaos`, no `create`. `app/chamados/services/disputa_emissao.py:1137` | **Igualdade por construção.** Abre ou busca o pai com o mesmo `colaborador` que grava na disputa. `app/chamados/services/disputa_emissao.py:1118` `app/chamados/services/disputa_emissao.py:1138` `app/chamados/models.py:972` `app/chamados/models.py:1037` |
| `DisputaSupervisao.chamado` e `.colaborador` | `criar_disputa_ancora_de_chamado`, no `create`. `app/chamados/services/disputa_emissao.py:1372` | **Igualdade por construção.** Toma o colaborador do chamado de limbo e usa esse dono tanto para abrir ou buscar o pai quanto para criar a disputa. `app/chamados/services/disputa_emissao.py:1335` `app/chamados/services/disputa_emissao.py:1353` `app/chamados/services/disputa_emissao.py:1373` |
| `PerguntaDisputa.chamado_destino` e `DisputaSupervisao.chamado` | `on_delete=SET_NULL` ao excluir o chamado. O comando `zerar_dados_operacionais` alcança os dois campos por `ChamadoColaborador.apagar_em_ensaio`. `app/chamados/models.py:1914` `app/chamados/models.py:3828` `app/ponto/management/commands/zerar_dados_operacionais.py:84` | A exclusão limpa os vínculos. A guarda do comando exige banco de ensaio. `app/chamados/models.py:583` |
| Os três campos, em restauração de acervo | `pg_restore` no restore da sombra e no restore de tenant. `bin/sombra.sh:257` `bin/sombra.sh:259` `scripts/restore_tenant.sh:8` | O restore carrega os valores do dump diretamente. `bin/sombra.sh:257` `scripts/restore_tenant.sh:8` |

O comando `reatar_beco_folga_ao_limbo` passa por P4 tanto na aplicação quanto na reversão. Também chamam P4 o reconciliador, a declaração de horário, o agrupamento de limbo, a migração de resolvedoras vivas e a troca de destino no fechamento de chamado. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:118` `app/chamados/services/limbo_folgas.py:245` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135` `app/chamados/reconciliador.py:1076` `app/chamados/reconciliador.py:1801` `app/chamados/reconciliador.py:1822` `app/chamados/services/declaracao_texto.py:398` `app/chamados/services/limbo_folgas.py:283` `app/chamados/services/fio.py:2533` `app/chamados/models.py:456`

Na cópia, a busca por `update`, gravação em lote e migrations de dados não encontrou outro ponto operacional que atribua os três campos. O lote de lavra grava seus próprios campos. A migration `0013` cria as FKs da disputa, a `0016` adiciona o destino anulável e a `0051` preenche **`PerguntaDisputa.colaborador_id`**, copiando o dono da disputa. `app/core/censo_escritas.py:63` `app/core/censo_escritas.py:720` `app/chamados/veredito_lavrado.py:250` `app/chamados/migrations/0013_disputasupervisao.py:26` `app/chamados/migrations/0016_s84_pergunta_chamado_destino.py:16` `app/chamados/migrations/0051_decisao_pergunta.py:22`

**Alcance do aval.** `PARE-P4-DESTINO-DE-OUTRO-COLAB` cobre a recusa explícita na entrada de P4 antes da trava, a comparação de dono em `resolvedora_valida` antes das saídas de conversa, sem dia ou fora do escopo DIA, e o contador de acervo. `_nascer` já tinha a guarda g1 contra o dono da disputa e passou a usar o mesmo helper na volta 15h. O reuso também consulta o juiz. `app/docs/PROMPTS.md:1993` `app/chamados/services/fio.py:1023` `app/chamados/juizes.py:2445` `app/chamados/services/fio.py:1349` `app/chamados/models.py:3141` `app/chamados/models.py:3281`

**Fora do aval.** Os três `create` da disputa, o `SET_NULL`, o restore e o ORM direto. `PerguntaDisputa.save()` confere a identidade pergunta–disputa na inserção, mas a guarda de destino fica em `_nascer` e P4. As fixtures demonstram os acessos diretos com `create` de pergunta cruzada, `update` do destino, `create` de disputa com container alheio e `update` do dono da disputa. `app/chamados/services/disputa_emissao.py:601` `app/chamados/services/disputa_emissao.py:1137` `app/chamados/services/disputa_emissao.py:1372` `app/chamados/models.py:1914` `app/chamados/models.py:3828` `bin/sombra.sh:259` `app/chamados/models.py:3856` `app/chamados/models.py:3903` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:41` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:69` `app/chamados/tests/test_e1_v15h.py:137` `app/chamados/tests/test_e1_fila_v2_2_integracao.py:134` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:153`

## Contadores e vigias

| Forma | O que existe na cópia | Esperado |
|---|---|---|
| F1 | `fio.perguntas_com_destino_de_outro_colaborador()`, exibido como `DESTINO_DE_OUTRO_COLABORADOR dry` por `backfill_decisoes_pergunta`. Lê toda pergunta com destino, inclusive conversa, viva ou morta. A comparação do vigia é com **`PerguntaDisputa.colaborador_id`**. A F1 pedida usa **`DisputaSupervisao.colaborador_id`**. A igualdade entre essas colunas é conferida ao inserir a pergunta. `app/chamados/services/fio.py:1349` `app/chamados/management/commands/backfill_decisoes_pergunta.py:601` `app/chamados/models.py:3908` | **0**. `app/chamados/services/fio.py:1368` |
| F1, cobertura parcial | `I8b` de `auditar_invariantes_chamados`. Lê perguntas vivas com destino e dia preenchidos e consulta `resolvedora_valida`. Pode acusar dono cruzado pelo juiz. Também alcança recusa por turno e reparte os casos de competência exportada e de carimbo sem lastro. `app/chamados/management/commands/auditar_invariantes_chamados.py:873` `app/chamados/management/commands/auditar_invariantes_chamados.py:897` `app/chamados/management/commands/auditar_invariantes_chamados.py:942` `app/chamados/juizes.py:2449` | **0**. `app/chamados/management/commands/auditar_invariantes_chamados.py:942` |
| F2 | Nenhum contador dedicado localizado na cópia. O detalhe compara o dono da eleita com o do chamado exibido e descarta a eleita alheia. `app/chamados/services/acoes_chamado.py:346` | Esperado de um vigia dedicado **[nao verificado]**. |
| F3 | Nenhum contador dedicado localizado na cópia. O detalhe lista as perguntas vivas da eleita quando o chamado exibido é o container, inclusive quando a pergunta tem outro destino. `app/chamados/services/acoes_chamado.py:353` `app/chamados/services/acoes_chamado.py:360` | Esperado de um vigia dedicado **[nao verificado]**. |

## Sonda

**Aberta** é `fechada_em is None`, a propriedade `DisputaSupervisao.aberta` e o filtro da eleição. Para **F3**, a sonda exige container do dono, disputa eleita para esse container e `pergunta_viva(pergunta)`, os mesmos passos do detalhe. Por isso F3 tem o mesmo total em `abertas` e `todas`. A unidade é a pergunta em F1 e F3, e a disputa em F2. `app/chamados/models.py:1988` `app/chamados/services/fio.py:136` `app/chamados/services/acoes_chamado.py:346` `app/chamados/services/acoes_chamado.py:360` `app/chamados/juizes.py:911`

A sonda agrupa pela empresa do colaborador da disputa, inclui todas as empresas de `juliani` e imprime até cinco PKs por forma em cada linha. O Python verifica banco, schema e transação antes das consultas e falha se o juiz registrar erro interno. O envelope Bash tem gravações próprias de configuração e trilha. Sintaxe e agregação foram conferidas em memória. Execução no Django com banco, contagens e PKs reais **[nao verificado]**. `app/colaboradores/models.py:321` `app/core/observ.py:60` `app/chamados/juizes.py:1577` `bin/sonda_leitura.sh:126` `bin/sonda_leitura.sh:239` `bin/sonda_leitura.sh:248`

```python
import json
import logging
import sys
from collections import defaultdict

from django.db import connection, transaction
from django.db.models import F
from django_tenants.utils import schema_context

from chamados.juizes import pergunta_viva
from chamados.models import DisputaSupervisao, PerguntaDisputa
from chamados.services.fio import disputas_do_chamado_em_lote
from colaboradores.models import Empresa
from core.observ import engolidos


FORMAS = ("F1", "F2", "F3")


def registrar(placar, forma, pk, empresa_id, aberta):
    recortes = ("todas", "abertas") if aberta else ("todas",)
    for recorte in recortes:
        for chave_empresa in (None, empresa_id):
            item = placar[recorte, chave_empresa][forma]
            item["n"] += 1
            if len(item["pks"]) < 5:
                item["pks"].append(pk)


def medir(placar):
    # F1 compara com o dono da disputa. app/chamados/models.py:1901
    f1 = PerguntaDisputa.objects.filter(chamado_destino__isnull=False).exclude(
        chamado_destino__colaborador_id=F("disputa__colaborador_id"),
    )
    for pk, empresa_id, fechada_em in f1.order_by("pk").values_list(
        "pk", "disputa__colaborador__empresa_id", "disputa__fechada_em",
    ).iterator(chunk_size=500):
        registrar(placar, "F1", pk, empresa_id, fechada_em is None)

    # F2 usa o chamado da disputa. app/chamados/models.py:1914
    f2 = DisputaSupervisao.objects.filter(chamado__isnull=False).exclude(
        chamado__colaborador_id=F("colaborador_id"),
    ).select_related("colaborador")
    for disputa in f2.order_by("pk").iterator(chunk_size=500):
        registrar(placar, "F2", disputa.pk, disputa.colaborador.empresa_id, disputa.aberta)

    # F3 segue a eleição e a lista do detalhe. app/chamados/services/acoes_chamado.py:346
    f3 = f1.filter(
        disputa__fechada_em__isnull=True,
        disputa__chamado__isnull=False,
        disputa__chamado__colaborador_id=F("disputa__colaborador_id"),
    )
    containers = f3.order_by().values_list("disputa__chamado_id", flat=True).distinct()
    eleitas = disputas_do_chamado_em_lote(containers)
    perguntas = f3.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").order_by("pk")
    for pergunta in perguntas.iterator(chunk_size=500):
        disputa = pergunta.disputa
        eleita = eleitas.get(disputa.chamado_id)
        if eleita is not None and eleita.pk == disputa.pk and pergunta_viva(pergunta):
            registrar(placar, "F3", pergunta.pk, disputa.colaborador.empresa_id, disputa.aberta)


def main():
    placar = defaultdict(lambda: {forma: {"n": 0, "pks": []} for forma in FORMAS})
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise RuntimeError("A sonda exige banco sombra, schema juliani e READ ONLY")

        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        # O juiz pode registrar falhas internas. app/core/observ.py:73
        antes = engolidos()["total"]
        nivel = logging.root.manager.disable
        logging.disable(sys.maxsize)
        try:
            medir(placar)
        finally:
            logging.disable(nivel)
        falhas = engolidos()["total"] - antes
        if falhas:
            raise RuntimeError(f"A leitura registrou {falhas} falha(s) interna(s)")

    for recorte in ("abertas", "todas"):
        for empresa_id in (None, *empresas):
            linha = {
                "escopo": "frota" if empresa_id is None else "empresa",
                "empresa_id": empresa_id,
                "disputas": recorte,
                **placar[recorte, empresa_id],
            }
            print("J " + json.dumps(linha, sort_keys=True), flush=True)


main()
```

## 29/11 02:19 · sessao c3b6bccc7333 · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O modal agora envia o mesmo par do detalhe. A rota recusa a falta de qualquer campo antes da trava e, sob a trava, confere o PK da disputa e a contagem de corrigíveis antes de reabrir ou recobrar. Zero anunciado continua válido para recobrar perguntas pendentes vivas. [chamados/views.py:1416](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416), [chamados/services/acoes_disputa.py:112](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:112), [chamados/views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430).

### Emissores da rota

A busca pelo nome da rota e pelo trecho `reabrir-disputa` em `templates/` e `static/js/` encontrou estes dois formulários vivos. [chamados/urls.py:20](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/urls.py:20), [detalhe_local.html:319](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:319), [modal_fio.html:405](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:405).

| Emissor | O que envia |
|---|---|
| [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:319) | POST com CSRF, `disputa_anunciada` igual ao PK exibido e `corrigiveis_anunciadas` igual a `n`, usado no rótulo e na confirmação. |
| [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:404) | POST HTMX com CSRF, `next_url`, `disputa_anunciada` igual ao PK do cabeçalho e `corrigiveis_anunciadas` igual a `n_apaga`, usado no rótulo e na confirmação. [Cabeçalho do modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:126). |

### RED-CERTO

| Cura | Teste e falha esperada | Mutante | [nao verificado]
|---|---|---|
| Modal envia o par do detalhe | O formulário do furo deve enviar o mesmo PK e a mesma contagem do detalhe. O POST deve registrar os dois atos esperados. No c8, a comparação dos campos falha. [Teste:115](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:115). | Remover um dos campos ocultos do [modal:408](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:408). | [nao verificado]
| Contagem mudou sob a trava | O modal anuncia uma corrigível. Uma segunda chega na intercalação. O POST deve avisar e registrar zero reaberturas. No c8, a primeira resposta reabre. [Teste:209](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209). | Remover a comparação de contagem em [views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430). O lote recebe as duas respostas. | [nao verificado]
| Ambos ausentes são recusados | O POST vazio deve avisar, registrar zero reaberturas e deixar de chamar a recobrança. O POST reproduzido a partir da fixture do detalhe c2 também deve avisar, registrar zero reaberturas e preservar a resposta. No c8, o primeiro recobra e o segundo reabre. [Teste do POST vazio:227](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227), [teste da fixture:167](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167). | Voltar a guarda de presença para XOR e só comparar a contagem quando ela estiver presente. Com os dois campos ausentes, a ação volta a alcançar a reabertura ou a recobrança. [views.py:1418](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1418), [views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430). | [nao verificado]

A sonda em memória reproduziu os ramos do c8, da cura e dos mutantes. Suíte Django, REDs e mutantes na suíte, e comportamento em produção **[nao verificado]**. A certificação cabe ao Code e ao opus. [Regra do construtor](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:385). [nao verificado]

## 29/11 02:18 · sessao a986c76c3a17 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

Na C7 c5, o `SILENCIO` usa o conjunto da compensação existente: `REABERTURA`, `DEVOLUCAO` e `RECUSA`. Se um desses atos estiver adiantado, o carimbo usa o maior instante e o PK põe o `SILENCIO` depois no empate. Quando a seleção fecha a disputa, `fechada_em` recebe o mesmo `agora` do carimbo. [Conjunto](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4509) [Instante](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4858) [Fecho](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311)

| Cura | RED | Mutante e ponto de falha |
|---|---|---|
| [Usar `ATOS_QUE_COMPENSAM`](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4864) | [Recusa às 12:01, POST às 12:00](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:702) | Voltar o filtro a `d.ato == cls.REABERTURA`. Às 12:01, o leitor devolve `responder` onde o teste exige `('silencio_decidido', [])`. [Asserção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:720) | [nao verificado]
| [Gravar `fechada_em` com o `agora` da seleção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311) | [RED da virada reforçado](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:635) | Restaurar `self.fechada_em = _tz.now()`. O fecho fica depois da virada e falha na igualdade com `ANTES_DA_VIRADA`. [Asserção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:661) |

O ensaio em memória reproduziu as duas falhas na base e nos mutantes, e obteve os resultados esperados com a cura, inclusive nos cenários de reabertura adiantada e de trava posterior. Os REDs existentes de reabertura foram preservados. Execução ORM dos REDs, suíte, certificação pelo Code e verificação pelo Opus [nao verificado]. [REDs de reabertura](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:690) [Rito](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/docs/LEIS.md:147) [nao verificado]

**Quem escreve e quem lê**

- `recusar_pergunta` pede a `RECUSA` a `reabrir_para_correcao`, que fornece `ato_em` sob a trava e limpa a resposta e o carimbo. `DecisaoPergunta.registrar` aplica a compensação e insere a linha. [validacao.py:1020](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/validacao.py:1020) [disputa_emissao.py:1680](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/disputa_emissao.py:1680) [disputa_emissao.py:1696](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/disputa_emissao.py:1696) [models.py:4972](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4972)
- `_guardas` chama `instante_do_silencio` sob a trava e entrega o resultado ao C6. No carimbo, `carimbar_identidade` atribui `materializada_em` antes de avaliar o callback. O callback copia esse valor para `SILENCIO.ato_em` e a porta grava ambos via `registrar`. [models.py:2206](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2206) [models.py:2260](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2260) [models.py:2285](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2285) [models.py:3703](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:3703)
- A tarefa ordena as linhas por `(ato_em, pk)` e corta pelo horizonte consultado. `_pela_decisao` lê a última linha e devolve `responder` para `RECUSA` ou `silencio_decidido` sem ações para `SILENCIO`. [tarefa_do_dia.py:388](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/tarefa_do_dia.py:388) [tarefa_do_dia.py:159](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/tarefa_do_dia.py:159)

**Fora desta volta**

- Migrations, inclusive a 0059, e arquivos da E4D. O diff ficou restrito ao model e ao teste da C7. [models.py](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311) [Teste C7](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:702) [nao verificado]
- Filas do ver1 sobre horizonte compartilhado entre perguntas, relógio do carimbo no modo integral, reenvio antes da trava, texto do histórico, selo da seleção, rollback após a primeira escrita e tratamento de falhas herdado. [Horizonte](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2206) [Modo integral](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:3511) [Reenvio](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2167) [Histórico](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/historico.py:99) [Selo](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_selo_resolucao_um_escritor.py:231) [Rollback](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:727) [Falhas](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/juizes.py:1570)
- Incidência em produção e contenção real entre transações [nao verificado].

## 29/11 02:09 · sessao eb8c6dba5803 · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c8.** O Reabrir do detalhe atual confere o dono, o PK anunciado e a contagem sob a trava. O modal ainda exibe dados da eleita alheia e envia o Reabrir sem o par anunciado. Regularizar e os verbos por pergunta ainda têm caminhos que alcançam escrita em disputa de outro colaborador. `app/chamados/views.py:1413`, `app/chamados/views.py:1429`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/services/fio.py:335`, `app/chamados/services/fio.py:827`, `app/chamados/views.py:506`, `app/templates/chamados/partials/modal_fio.html:405`.

## 1. Vínculo cruzado e anúncio por caminho

| Caminho | Veredito |
|---|---|
| GET do detalhe | **SEM ACHADO** no caso do c7 em que o furo elege disputa alheia. O montador descarta a eleita antes de publicar o cabeçalho, as perguntas e o Reabrir. **BLOQUEIA** no sentido inverso do mesmo vínculo. No container do dono da disputa, a lista inclui a pergunta viva mesmo quando o destino pertence a outro colaborador. A evidência consulta as batidas do **dono do destino** e pode mostrá-las no cartão. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/acoes_chamado.py:373`, `app/chamados/services/acoes_chamado.py:391`, `app/templates/chamados/partials/_pergunta_card.html:38`. |
| Reabrir do detalhe atual | **SEM ACHADO** para troca do PK ou da contagem com os dois campos presentes. A borda recusa a eleita alheia e a porta relê dono e eleição sob a trava. A view compara a contagem antes de reabrir ou recobrar. Uma troca de perguntas que preserve PK e contagem passa pela conferência. `app/chamados/views.py:1413`, `app/chamados/views.py:1429`, `app/chamados/services/acoes_disputa.py:112`. |
| Modal GET e parciais HTMX do fio | **BLOQUEIA.** A lista principal do cartão fica sem a pergunta alheia, como atesta a fixture existente. O montador ainda atribui a eleita alheia a `disputa_obj` e carrega suas perguntas para o explicador. O HTML pode mostrar o número da disputa, a quantidade de corrigíveis e, na gaveta, o dia e o texto das perguntas. A própria recusa do Reabrir renderiza esse parcial. `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:159`, `app/chamados/services/fio.py:335`, `app/chamados/services/fio.py:363`, `app/chamados/services/fio.py:422`, `app/chamados/services/explicador.py:98`, `app/chamados/services/fio.py:585`, `app/chamados/views.py:1398`, `app/templates/chamados/partials/modal_fio.html:124`, `app/templates/chamados/partials/modal_fio.html:404`, `app/templates/chamados/partials/modal_fio.html:473`. |
| Reabrir do modal | **BLOQUEIA** para alvo e contagem entre tela e POST. O modal mostra a contagem e chama a mesma view do detalhe sem os campos do anúncio. A ação usa a eleita e o recorte do próprio POST. **SEM ACHADO** de reabertura alheia nessa view. O outro despacho, `processar_post_fio`, também recusa a alheia na releitura antes da escrita, embora possa consultar suas perguntas e informar a quantidade pendente antes da trava. `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/views.py:1414`, `app/chamados/views.py:1426`, `app/chamados/services/fio.py:795`, `app/chamados/services/acoes_disputa.py:114`, `app/chamados/services/acoes_disputa.py:125`. |
| Regularizar | **BLOQUEIA.** No detalhe, exigir o container barra a alheia eleita **por destino**, mas aceita uma disputa cujo próprio container está vinculado a outro dono. Há fixture desse vínculo direto. No modal, a porta autoriza pelo chamado exibido e entrega a eleita ao materializador, inclusive a alheia por destino. Se o C7 liberar, o materializador pode fechar essa disputa. Os dois formulários resolvem o alvo de novo no POST, sem compará-lo com o da tela. `app/chamados/views.py:476`, `app/chamados/tests/test_e1_fila_v2_2_integracao.py:126`, `app/chamados/services/fio.py:702`, `app/chamados/services/fio.py:800`, `app/chamados/services/fio.py:827`, `app/chamados/services/materializacao.py:2164`, `app/templates/chamados/detalhe_local.html:289`, `app/templates/chamados/partials/modal_fio.html:390`. |
| Validar / Rejeitar / Corrigir por pergunta | **BLOQUEIA** no detalhe para os três verbos e no fio para Rejeitar e Corrigir. Eles resolvem a disputa pela pergunta, aceitam a âncora cruzada e conferem âncora e abertura sob a trava, sem comparar o dono da disputa com o do cartão. Cumpridas as demais guardas, chegam ao carimbo, à recusa ou à gravação da resposta alheia. O parcial HTMX do detalhe relê a pergunta pelo PK e pode renderizar a resposta alheia mesmo quando o serviço devolve uma recusa de negócio. **SEM ACHADO** no Validar do fio e no Validar inline de `views_cobrar`, que conferem o dono na borda e na releitura. `app/chamados/views.py:498`, `app/chamados/views.py:516`, `app/chamados/views.py:534`, `app/chamados/views.py:402`, `app/chamados/services/fio.py:737`, `app/chamados/services/fio.py:753`, `app/chamados/services/fio.py:779`, `app/chamados/services/validacao.py:760`, `app/chamados/services/validacao.py:802`, `app/chamados/services/validacao.py:996`, `app/chamados/services/validacao.py:1016`, `app/chamados/services/acoes_disputa.py:430`, `app/chamados/services/acoes_disputa.py:449`, `app/chamados/views_cobrar.py:168`, `app/chamados/views_cobrar.py:218`. |

## 2. Campos ausentes, inválidos e fechamento no meio

| Entrada | Veredito |
|---|---|
| Ambos ausentes | **BLOQUEIA** como contrato do modal atual. **FILA** para a compatibilidade com o detalhe antigo. Ambos podem anunciar um número na tela e agir sobre a eleição do POST. A porta intersecta os IDs corrigíveis lidos antes e depois da trava. Se a interseção zerar após haver corrigíveis, avisa. Se já começou sem corrigíveis, pode recobrar as pendentes vivas. `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:9`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:21`, `app/chamados/views.py:1426`, `app/chamados/views.py:1439`, `app/chamados/services/acoes_disputa.py:121`. |
| Só um presente | **SEM ACHADO.** A presença é testada por `is None`. Com a eleição inicial válida, qualquer metade isolada recebe “formulário incompleto” antes da trava. `app/chamados/views.py:1413`, `app/chamados/views.py:1416`. |
| Ambos presentes, valor não numérico ou vazio | **SEM ACHADO.** A comparação é textual e exata. PK inválido cai no aviso de disputa mudada. Com PK correto, contagem inválida cai no aviso de quantidade mudada. Ambas as comparações ocorrem após a trava. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/services/acoes_disputa.py:116`, `app/chamados/views.py:1429`, `app/chamados/views.py:1434`. |
| Anunciada fecha no meio | **SEM ACHADO** no Reabrir com anúncio. Sem eleita válida na entrada do POST, retorna “Nenhuma disputa aberta” antes da trava. Se outra do mesmo dono já foi eleita, ou se a disputa sumiu da eleição entre o POST e a releitura, retorna “A disputa aberta mudou” sob a trava. O seletor só traz abertas. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/views.py:1413`, `app/chamados/services/acoes_disputa.py:112`. |
| Efeitos da recusa | **SEM ACHADO** de escrita de negócio no Reabrir recusado. Preserva respostas, atos de reabertura, prazo e followup da ação. O envelope emite um `WARNING` de recusa para `erro` ou `aviso`, inclusive sob a trava quando a recusa vem de dentro do `atomic`. No POST genérico do modal há outro efeito, a marcação de followups como lidos antes do despacho. `app/chamados/views.py:1398`, `app/chamados/views.py:1429`, `app/chamados/views.py:1459`, `app/core/respostas.py:74`, `app/core/recusa_critica.py:34`, `app/core/recusa_critica.py:85`, `app/chamados/views.py:885`, `app/chamados/views.py:959`, `app/chamados/services/nota.py:126`. |

## 3. Guarda de dono e juiz

- **SEM ACHADO de segundo juiz para a eleita ou para as corrigíveis.** O c8 repete a mesma igualdade de `colaborador_id` do Validar inline, em pontos novos. É a mesma regra escrita em separado. A eleição continua no juiz registrado, com chamada unitária delegando ao lote. A guarda descarta ou recusa a eleita alheia sem procurar substituta. O nascimento e o reapontamento já têm uma guarda própria de vínculo, que também compara os IDs. `app/chamados/views_cobrar.py:166`, `app/chamados/views_cobrar.py:223`, `app/chamados/services/acoes_chamado.py:347`, `app/chamados/services/acoes_disputa.py:114`, `app/docs/JUIZES.md:43`, `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:1930`, `app/chamados/juizes.py:1855`.
- **FILA — derivação paralela no fio.** A carga das perguntas escolhe a primeira aberta própria por container em uma consulta sem desempate explícito por PK. O cabeçalho usa a eleição em lote, com `-pk`. A lista, o cabeçalho e `todas_respondidas` podem falar de disputas diferentes. O fallback da eleita por destino também aceita pergunta morta. A consulta filtra disputa aberta e ordena pela PK da pergunta, sem consultar sua vida. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:265`, `app/chamados/services/fio.py:349`, `app/chamados/services/fio.py:478`.

## 4. REDs e mutantes

**SEM ACHADO de RED vazio nas asserções centrais.** A tabela indica a falha esperada pela leitura dos testes. A compilação dos quatro Python do delta e as sondas em memória dos ramos de POST passaram. Execução dos REDs e mutantes na suíte Django **[nao verificado]**. [nao verificado]

| RED | Mutante de 1–3 linhas e asserção atingida |
|---|---|
| GET cruzado | Remover as duas linhas da guarda expõe a pergunta e o Reabrir. `app/chamados/services/acoes_chamado.py:347`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:132`. |
| POST cruzado antes da trava | Trocar a condição por `if not d:` derruba `trava.assert_not_called()`, mesmo com a recusa posterior. `app/chamados/views.py:1414`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:141`. |
| Dono trocado sob trava | Remover a guarda de `fresca.colaborador_id` deixa passar o mesmo PK com novo dono e perde a recusa esperada. `app/chamados/services/acoes_disputa.py:114`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:151`. |
| Eleita trocada com contagem igual | Reduzir a condição a `if mudou:` aceita a nova eleita, que coincide com a primeira eleição do POST. Cai a asserção de zero reaberturas. `app/chamados/services/acoes_disputa.py:116`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:162`. |
| Uma corrigível a mais | Remover as três linhas da comparação de `n` leva o lote à escrita e derruba a asserção de zero reaberturas. `app/chamados/views.py:1434`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:174`. |
| Queda a zero | O mesmo mutante chega a `recobrar_questionario` e derruba `assert_not_called()`. `app/chamados/views.py:1434`, `app/chamados/views.py:1447`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:186`. |
| Anúncio incompleto | Remover as duas linhas da guarda permite reabrir com só o PK. Caem as asserções de zero atos e da mensagem. `app/chamados/views.py:1418`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200`. |
| Furo sem vivas ancoradas | Tirar `eh_container and` derruba `assertFalse(todas_validadas)`. Trocar o `elif` por `else` derruba a ausência do aviso no furo. `app/chamados/services/acoes_chamado.py:404`, `app/templates/chamados/detalhe_local.html:309`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:205`. |
| Empate estável, RED alterado | Fixar o hidden da contagem em `0` mantém o rótulo correto e derruba a asserção dos dois atos. `app/templates/chamados/detalhe_local.html:325`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:84`. |

**FILA — mutante sobrevivente pela leitura.** Trocar o XOR por `if disputa_anunciada is not None and corrigiveis_anunciadas is None:` conserva o único caso incompleto testado e deixa passar o inverso quando a contagem coincide. Fechamento sob trava tem RED anterior sem anúncio. O teste c2 confere o HTML do GET, e o teste do modal confere o rótulo. Ambos deixam o POST sem campos fora dessa cobertura. `app/chamados/views.py:1416`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:129`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66`.

## 5. Quem escreve e quem lê

| Campo | Escritor, leitor e significado |
|---|---|
| `disputa_anunciada` e `corrigiveis_anunciadas` | **SEM ACHADO de duplo significado.** O detalhe escreve o PK da eleita e a contagem integral de corrigíveis da disputa, a mesma do rótulo e da confirmação. O filtro lê `disputa_obj`; a view lê os dois campos; a porta confere o PK e a view confere a contagem. A contagem abrange a disputa inteira, inclusive quando o furo lista só suas próprias âncoras. O modal usa o mesmo contador por PK para exibição. `app/templates/chamados/detalhe_local.html:323`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/templatetags/chamados_tags.py:246`, `app/chamados/views.py:1416`, `app/chamados/views.py:1434`, `app/chamados/services/acoes_disputa.py:117`, `app/chamados/services/acoes_chamado.py:360`. |
| `disputa_obj` | **FILA — significados distintos.** O detalhe atribui em memória a aberta eleita do mesmo dono ou `None`. O fio atribui a aberta eleita, inclusive alheia, ou a histórica de fallback. Leem o atributo o detalhe, os filtros, o modal, as cores no fio e o cartão de atendimento. O pedido de correção do colaborador reconfere o dono pelo PK na sua porta. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/fio.py:352`, `app/chamados/services/fio.py:363`, `app/templates/chamados/detalhe_local.html:316`, `app/chamados/templatetags/chamados_tags.py:242`, `app/templates/chamados/partials/modal_fio.html:124`, `app/templates/chamados/fio_colaborador.html:164`, `app/templates/chamados/partials/_card_atendimento.html:200`, `app/chamados/views.py:1331`. |
| `perguntas_disputa` | **FILA — universos distintos.** O contexto do detalhe publica as vivas da eleita, com filtro de âncora no furo. O detalhe itera a lista e a usa para mostrar Reabrir. O fio escreve `chamado.perguntas_disputa` agrupando por âncora perguntas da sua própria carga, com vivas de fechadas na tela de gestão. Leem o atributo o modal, o atendimento e a proposta. A API publica uma chave homônima própria. `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/acoes_chamado.py:424`, `app/templates/chamados/detalhe_local.html:282`, `app/templates/chamados/detalhe_local.html:316`, `app/chamados/services/fio.py:306`, `app/chamados/services/fio.py:349`, `app/templates/chamados/partials/modal_fio.html:158`, `app/templates/chamados/partials/_card_atendimento.html:73`, `app/chamados/services/proposta_no_fio.py:75`, `app/api/views.py:1148`. |
| `todas_validadas` | **FILA — o nome promete mais que a condição.** O detalhe escreve `True` para container com perguntas e zero vivas. Competência trancada também retira da lista uma pergunta. Os dois templates do detalhe usam a flag para oferecer Regularizar. O fechamento exige também zero respostas sem veredito. O template histórico ainda exibe o aviso indevido no furo. `app/chamados/services/acoes_chamado.py:404`, `app/chamados/services/acoes_chamado.py:425`, `app/chamados/juizes.py:1503`, `app/templates/chamados/detalhe_local.html:289`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:314`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:334`, `app/chamados/models.py:2038`. |

## 6. Classes restantes

- **SEM ACHADO — segundo escritor persistente no delta.** Reabrir delega ao escritor do lote. Recobrar delega à porta de SLA e à nota. Regularizar usa o materializador e a porta `fechar()`. **FILA — derivação paralela.** O modal tem rito próprio de Regularizar e usa `todas_respondidas` do cartão, com lista vazia valendo `True`. A recobrança também usa dois universos para pendentes, vivas na mensagem da view e todas as sem resposta na nota e auditoria do serviço. `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1838`, `app/chamados/services/materializacao.py:2181`, `app/chamados/services/fio.py:478`, `app/chamados/services/fio.py:800`, `app/chamados/views.py:1445`.
- **SEM ACHADO de inversão nova na trava do Reabrir.** Dentro do `atomic`, a ordem é **Colaborador → Disputa → Chamados**, com os chamados por PK. A escrita de pergunta vem depois, pelo lote. A recobrança reutiliza as travas de dono e chamado. **FILA** para o push síncrono e o render da recobrança dentro da transação, para o `ch.colaborador_id` da instância anterior à trava na comparação com a disputa relida, e para o Regularizar, que elege fora das travas do materializador e segue com aquele alvo. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/models.py:2969`, `app/chamados/models.py:2979`, `app/chamados/models.py:2991`, `app/chamados/models.py:610`, `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/services/disputa_emissao.py:1851`, `app/chamados/views.py:1449`, `app/chamados/views.py:479`, `app/chamados/services/materializacao.py:2297`.
- **SEM ACHADO — relógio do ato de reabertura e dos REDs novos.** O escritor toma `now()` depois da trava, e a fixture congela instante e fuso. A intercalação roda na primeira chamada à trava real e simula a mudança. Concorrência entre conexões **[nao verificado]**. **FILA — relógio de exibição.** O cartão HTMX lê o dia civil após o ato, e os renderizadores do detalhe e do modal deixam o juiz resolver a data sob demanda. `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:25`, `app/chamados/tests/_fixture_rota_b.py:17`, `app/chamados/tests/_fixture_rota_b.py:51`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:37`, `app/chamados/views.py:408`, `app/chamados/views.py:937`, `app/chamados/services/acoes_chamado.py:428`, `app/chamados/juizes.py:2110`.
- **FILA — `except` e fallback.** A classificação pode suprimir alerta e frase, o explicador pode sumir, e o Reabrir pode responder que notificou após engolir erro de push. A recobrança também promete reenvio sem ler o resultado do serviço. A falta dos dois campos é o fallback que mantém aberto o bloqueio do modal. `app/chamados/templatetags/chamados_tags.py:197`, `app/chamados/services/fio.py:438`, `app/chamados/views.py:1475`, `app/chamados/views.py:1480`, `app/chamados/services/disputa_emissao.py:1850`, `app/chamados/views.py:1449`, `app/chamados/views.py:1426`.
- **FILA — selo e verificação.** O rito exige `LEI-AKITA` no corpo do commit e evidência do RED. Conferi os pontos do patch na cópia de leitura. Identidade Git do delta, linha do selo, suíte Django, render em navegador, troca real de workers e ocorrência ou volume em produção **[nao verificado]**. `CLAUDE.md:28`, `CLAUDE.md:62`, `CLAUDE.md:380`. [nao verificado]

## 29/11 02:03 · sessao 50b59f59c15f · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O c8 aplica a guarda de vínculo do Validar inline ao GET e ao POST de Reabrir. O detalhe oculta as perguntas e o botão quando a eleita pertence a outro colaborador. O POST recusa com “Nenhuma disputa aberta neste chamado.” e confere o vínculo novamente sob a trava. [Precedente](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views_cobrar.py:166) [GET](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346) [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1413) [Releitura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:112)

Segui o precedente F5 da reabertura entre o POST e a trava. A porta compara a eleita e a contagem relidas sob a trava com o anúncio do detalhe. Cada divergência tem sua mensagem e interrompe o ato antes de reabrir ou recobrar. Quando **ambos os campos estão ausentes**, o detalhe antigo e o modal seguem pelo recorte do próprio POST, com a guarda de vínculo. Um campo isolado é recusado. A recobrança passa pela mesma trava. [Precedente F5](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66) [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) [Detalhe c2](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:9) [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:405)

| Item | Cura | Teste | Mutante e motivo do RED | [nao verificado]
|---|---|---|---|
| A · GET cruzado | Zera a disputa alheia no contexto. [Montador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:347) | [Oculta pergunta e Reabrir](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:132) | Apagar as duas linhas da guarda faz o cartão alheio aparecer. |
| A · POST cruzado | Recusa antes da trava. [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1414) | [Recusa com zero atos e sem entrar na trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:141) | Trocar a condição por `if not d:` faz o POST chegar à porta sob trava. |
| A · Dono muda sob trava | Compara o dono da disputa relida. [Porta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:113) | [Troca de dono com o mesmo PK e zero atos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:151) | Apagar a guarda da disputa fresca deixa a resposta seguir para reabertura. |
| B · Eleita muda entre GET e POST | Compara o PK relido com o anunciado. [Porta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:116) | [Nova eleita, mesma contagem, zero atos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:162) | Trocar a condição por `if mudou:` deixa reabrir a nova eleita. |
| B · Contagem muda | Compara a contagem sob trava antes de qualquer ato. [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/chamados/views.py:1433) | [Uma a mais sob trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:174) · [Queda a zero](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:186) | Apagar o `if` da contagem e seu retorno faz o primeiro caso reabrir e o segundo recobrar. |
| B · Contrato do formulário | Publica o par e recusa envio incompleto. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:322) [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) | [Empate estável envia os dois campos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:84) · [Envio incompleto](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200) | Fixar o valor da contagem em `0` derruba o POST estável. Apagar a guarda de envio incompleto permite gravar com só o PK. |
| D · `todas_validadas` | Cobertura da regra existente no arquivo de testes da obra. [Regra](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:404) | [Furo sem viva ancorada e com irmã viva no container](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:205) | Tirar `eh_container and` publica `True` no furo. Trocar o `elif` do template por `else` também faz o teste acusar o aviso indevido. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:309) | [nao verificado]

**Quem escreve e quem lê**

- O template do detalhe escreve `disputa_anunciada` a partir de `chamado.disputa_obj.pk` e `corrigiveis_anunciadas` a partir do mesmo `n` do rótulo e da confirmação. A view lê os dois valores e passa o PK à porta compartilhada. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:322) [Leitura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) [Conferência](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430)
- Os montadores do detalhe e do fio atribuem `disputa_obj` em memória. Leem o atributo o formulário e os filtros de contagem, o modal, o fio do colaborador e o cartão de atendimento. [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:349) [Fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:363) [Filtros](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:363) [Fio do colaborador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/fio_colaborador.html:164) [Atendimento](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_card_atendimento.html:200)

**Fora da entrega.** Juiz do fio, arquivos do C7 em voo, demais filas do ver1, detalhe histórico e formulário do modal. A entrega ficou nos cinco arquivos de código e teste citados, dentro de `app/`, conforme o rito do construtor. [Juiz](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:120) [Escopo](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:394) [nao verificado]

**Verificação.** `git diff --check`, compilação em memória e conferência estática do formulário passaram. As sondas com objetos simulados reproduziram os desvios do pai e dos mutantes de GET e POST. Suíte Django, REDs e mutantes na suíte, renderização real, troca de workers e produção **[nao verificado]**. A certificação fica com o Code e o veredito com o opus. [Configuração da suíte](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/config/settings/ci.py:6) [Rito](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:386) [nao verificado]

## 29/11 01:57 · sessao 2e138083982a · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · verificador · origem=Code

**BLOQUEIA a certificação da c11p.** O BLOQUEIA 1 do Opus está curado na origem para a 09, na projeção do mesmo mensal. A regra geral ainda permite que uma competência já classificada perca rubrica ao entrar na guarda. A única linha ativa na cópia é 09/2026. O DIFF de frota da 09 exigido pelo aval e a comparação executada contra `6b0c2d19` estão [nao verificado]. `app/folha/export.py:385,388,1123` · `app/ponto/services/fechamento.py:37` · `feriado_comp09_guarda_2811_1940.txt:1` (anexo).

### 1. 09 guardada por caminho

| Caminho | Veredito |
|---|---|
| TXT e homologação | **SEM ACHADO.** A montagem e a homologação passam a mesma decisão à projeção central. Na 09 ela retorna `False`. O 59-A suprime a parcela feriado no 12x36 sem cláusula e preserva a HE100 comum, calculada como `HE100 − HE100 feriado`. Isso recupera o comportamento da base descrito no anexo para o mesmo mensal e o mesmo cadastro. A geração HTTP injeta a leitura guardada. Validação em PDF e regeração passam pela montagem comum. O download histórico serve o conteúdo registrado. `app/folha/export.py:388,437,810,824,885,1077,1105,1123` · `app/folha/views.py:215,276,575,588` · `app/folha/validacao_pdf.py:65` · `app/folha/management/commands/regerar_txt_dominio.py:90` |
| `feriado_emitivel` | **SEM ACHADO.** Na 09 guardada é `False`, então a rubrica mensal deixa de dispensar `cadastro_zero`. O RED confirma `fora/cadastro_zero` com duas batidas e previsto zero. `app/folha/export.py:885,1003,1017` · `app/ponto/tests/test_feriado_um_juiz.py:702,713,724` |
| Cartão, PDF do espelho e tela do espelho | **SEM ACHADO na projeção da folha.** O total da rubrica feriado e a soma das extras emitidas seguem o 59-A. `total_extras_100` mostra a HE100 bruta do mensal. **FILA:** se faltar resposta mensal, `folha_manda` pode usar `DiaPago`, somar a HE100 feriado bruta em `total_extras_100_feriado` e rotular a fonte como `lavratura`. Se também faltar lavratura, conserva o resumo de apuração. Incidência na 09 [nao verificado]. `app/relatorios/cartao_pela_celula.py:71,90,94,143,180,325,344` · `app/relatorios/pdf_espelho.py:628` · `app/ponto/services/espelho.py:1328` |
| Telas e demais leitores do mensal | **SEM ACHADO no seletor.** Prévia, raio X e PDF de retidos chamam `classificar_export` sobre o gravado. Painel de ponto, aprovação individual, detalhe do ranking, foto E4B e scores passam pela leitura que devolve o gravado sob guarda. O ranking agregado lê a parcela bruta diretamente. Há uma diferença de universo: o leitor do fechamento filtra colaboradores antes de buscar a foto, e o export direto parte das linhas mensais. Paridade de linhas e valores na frota [nao verificado]. `app/folha/views.py:357,616,885` · `app/folha/export.py:877` · `app/ponto/views.py:1021,1508` · `app/ponto/services/fechamento.py:501,616,659,1902` · `app/folha/services/ranking_he.py:150,206,228` · `app/chamados/services/foto_e4b.py:289,328` · `app/inteligencia/management/commands/calcular_scores.py:91` |
| Pauta, retrato e medidores | **FILA.** A pauta compara o gravado com a leitura que, sob guarda, devolve os mesmos campos do gravado. O rótulo `devido` pode produzir `sem_movimento` sem medir a diferença contra uma apuração de hoje. `retratar_exportada` devolve veto antes de alterar `DiaPago` quando a guarda já está efetiva. `diff_calculador` declara “sem DIFF diário”, e as duas leituras do `diff_frota` ficam presas à foto guardada. A Q1 compara TXT vigente com TXT remontado a partir do gravado. O zero dessa comparação na frota está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130,135,139` · `app/ponto/services/fechamento.py:668,1889` · `app/ponto/portas/regen_exportada.py:77` · `app/ponto/services/dia_pago.py:485` · `app/ponto/management/commands/diff_calculador.py:98,108` · `app/ponto/services/diff_frota.py:84,87` · `app/folha/services/vigia_txt.py:207,231,244` |

Nos caminhos de **projeção** rastreados, nenhum manda a 09 guardada pelo ramo mensal classificado. Os leitores de horas brutas e de lavratura da tabela podem mostrar um valor diferente da rubrica do TXT. `app/folha/export.py:388,437,1123` · `app/folha/services/ranking_he.py:150,228` · `app/relatorios/cartao_pela_celula.py:94,180`.

### 2. Guarda em competência a partir de 11/2026

**BLOQUEIA como regra geral.** A guarda preserva os campos, mas a emissão pode mudar com a inclusão da linha na guarda. O próprio RED usa o mesmo colaborador e o mesmo mensal na 11: sem guarda, emite `0200=2000` e `0201=200`. Com guarda sintética, emite só `0201=200`. Assim, uma parcela válida de uma fatia anterior pode desaparecer se a competência termina em 12x36 sem cláusula. `app/folha/tests/test_export_59a.py:103,112,130` · `app/ponto/tests/test_feriado_um_juiz.py:667,689` · `app/folha/export.py:341,359,395,437,1123`.

**Os campos existem.** O ramo histórico lê `horas_extras_100` e `horas_extras_100_feriado`, presentes também no mensal novo. Para decidir a supressão, ele volta ao vínculo e à régua CCT do fim da janela. O booleano `feriado_classificado` é local ao cálculo. Congelar a linha, portanto, preserva os números gravados e ainda permite reinterpretá-los na emissão. `app/ponto/models.py:417` · `app/ponto/services/fechamento.py:611,1073,1074` · `app/folha/export.py:359,370,380,437`.

### 3. `restaurar_fechamento` e contagem

**SEM ACHADO no contrato.** O default continua sendo lista: vazia sem campos, sob veto ou sem linha atualizada, e ordenada quando há atualização, incluindo `derivado_em` quando acrescentado pela porta. Chamadores com default: `app/ponto/management/commands/aplicar_09_corte_b.py:249,296` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` · `app/ponto/management/commands/desvio_o68b.py:197`. Os testes também chamam o default. `app/ponto/services/fechamento.py:1480,1498,1504,1517,1524` · `app/ponto/tests/test_feriado_guarda_c11n.py:198` · `app/ponto/tests/test_o48p6_projecao_carimbada.py:169`.

**SEM ACHADO na contagem e nos motivos.** `aplicar_09_he_intra` pede a tupla, soma um colaborador por retorno com campos e imprime cada recusa. A soma final é rotulada como deltas **medidos** e inclui os vetados. O ensaio simulado confirma 0 restaurações na 09 e 1 na 10. **FILA na admissão:** esse comando aceita entrar em `--aplicar` na 09 e pode terminar com `APLICADO: 0`. A recusa monetária vem da porta de restauração. `app/ponto/management/commands/aplicar_09_he_intra.py:147,157,191` · `app/ponto/services/fechamento.py:1507` · `app/ponto/tests/test_feriado_um_juiz.py:38,54,60`.

### 4. REDs e mutantes

**SEM ACHADO nos cinco mutantes anunciados.** Rodei os cinco em memória. Todos tiveram controle verde e morreram por asserção. As 41 verificações estruturais passaram. `app/ponto/tests/feriado_um_juiz_mutantes.py:92,204,633,657,808,844`.

| Mutação de 1–3 linhas | Asserção que mordeu |
|---|---|
| Repor as três linhas da c11o em `_feriado_no_mensal` | O selo de 59-A e o RED de TXT recebem `0200=2000` na 09. O RED também recebe a rubrica na 11 guardada. O RED de `cadastro_zero` muda de `fora` para `entra`. `app/ponto/tests/feriado_um_juiz_mutantes.py:92` · `app/folha/tests/test_export_59a.py:92,132` · `app/ponto/tests/test_feriado_um_juiz.py:713` |
| Trocar o `elif` da leitura guardada por `elif False:` | O RED das 7,25 h pega a entrada indevida em `apurar_por_fatia`. `app/ponto/tests/feriado_um_juiz_mutantes.py:204` · `app/ponto/tests/test_feriado_um_juiz.py:84,89` |
| Trocar `if escritos:` por `if True:` | O comando conta 3 em cada mês simulado, frente a 0 e 1 esperados. `app/ponto/tests/feriado_um_juiz_mutantes.py:207` · `app/ponto/tests/test_feriado_um_juiz.py:38,56` |
| Remover as duas linhas do veto da restauração | A 09 simula 2 atualizações, frente a 0 esperadas. `app/ponto/tests/feriado_um_juiz_mutantes.py:210` · `app/ponto/tests/test_feriado_um_juiz.py:39,56` |
| Trocar `'linha_da_guarda'` por `None` | Os dois motivos impressos na 09 ficam incorretos. `app/ponto/tests/feriado_um_juiz_mutantes.py:213` · `app/ponto/tests/test_feriado_um_juiz.py:57` |

**FILA na costura de homologação.** Forcei `feriado_no_mensal=True` dentro de `_codigos_nao_homologados` e o RED caiu na asserção de homologação. Forcei o mesmo argumento só no chamador real, `classificar_export`, e os três testes associados ao mutante ficaram verdes. Também retirei só a consulta à guarda do seletor: apenas a **11 sintética** ficou vermelha, pois a data já manda a 09 ao histórico. A ordem do RED no histórico do commit e o `RED=` da LEI-AKITA estão [nao verificado]. `app/folha/export.py:1077,1105,1126` · `app/folha/tests/test_export_59a.py:91,132,133` · `app/ponto/tests/test_feriado_um_juiz.py:713,731` · `CLAUDE.md:28`.

### 5. Quem escreve e quem lê

| Nome | Escritores, leitores e significado |
|---|---|
| `feriado_classificado` | **SEM ACHADO como estado persistido.** Fechamento e medidor atribuem o booleano pelo corte. O fechamento o usa na composição e o passa a `rubricas_por_dia`, que o usa para alimentar `do_dia`. A partição de folga também compara a competência com o corte. Todos esses usos selecionam regras de **apuração**. `app/ponto/services/fechamento.py:611,1100,1360` · `app/ponto/management/commands/diff_calculador.py:123,420` · `app/ponto/calculador/alimentacao.py:466,527,589,592` · `app/ponto/calculador/regras.py:405,790,878` |
| `horas_extras_100_feriado` | **FILA de semântica na apresentação.** No mensal, o recálculo grava a parcela da HE100 originada em feriado, incluindo a promoção de folga. A restauração pode repor o campo fora da guarda. Na diária, `lavrar` agrega os períodos e promoções, ou recebe as rubricas do calculador na versão oráculo. TXT e homologação projetam a rubrica. Classificação usa o bruto para a dispensa de `cadastro_zero`. Ranking, pauta, foto, simulador e medidor podem ler o bruto. No cartão a mesma chave de resumo pode conter a rubrica emitida ou a parcela bruta da lavratura. `app/ponto/services/fechamento.py:1074,1087,1245,1269,1518` · `app/ponto/services/dia_pago.py:207,267,354,395` · `app/folha/export.py:437,1003` · `app/folha/services/ranking_he.py:150,228` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/chamados/services/foto_e4b.py:289,328` · `app/folha/management/commands/simular_folha.py:60,130` · `app/ponto/management/commands/diff_calculador.py:109` · `app/relatorios/cartao_pela_celula.py:95,180` |
| `_feriado_no_mensal` | **SEM ACHADO de seletor duplicado.** A decisão nasce em `export.py:1123`. Leitores diretos: adaptador de eventos, montagem do TXT e `classificar_export`. Homologação e cartão chegam pelo adaptador. O booleano seleciona a **projeção de emissão**. `app/folha/export.py:388,392,810,885,1077,1105,1123` · `app/relatorios/cartao_pela_celula.py:90` |

### 6. Classes

| Classe | Veredito |
|---|---|
| 2º juiz | **FILA.** K6 decide entrega vigente. A guarda efetiva combina linha e K6. Restauração e admissões de comandos vetam pela linha sozinha. As duas respostas divergem para empresa sem TXT vigente em mês listado. `app/folha/export.py:649` · `app/ponto/services/fechamento.py:1507,1667,1688` · `app/ponto/management/commands/aplicar_09_corte_b.py:187` |
| 2º escritor | **SEM ACHADO novo.** A composição mensal continua na porta do fechamento, a restauração repõe snapshot e a lavra diária usa a mesma porta para motor e oráculo. O retrato é a operação preexistente de grade e ajuste, com veto quando a guarda está efetiva. `app/ponto/services/fechamento.py:1245,1261,1300,1344,1518` · `app/ponto/services/dia_pago.py:485,514,539,567` |
| Relógio fora da borda / teste com relógio solto | **SEM ACHADO no recorte novo.** A decisão usa competência explícita. O RED do comando fixa o relógio do nome do arquivo e do update. O RED da leitura injeta instante fixo na fixture. `app/folha/export.py:1123` · `app/ponto/tests/test_feriado_um_juiz.py:29,50,51,68,70` |
| Derivação paralela / fallback | **FILA.** Com mensal, cartão e export compartilham a projeção. Sem resposta mensal, o cartão pode usar a lavratura bruta ou manter o resumo do motor. A coleta O140 roda a apuração para obter furos e preserva o mensal devolvido pela guarda. `app/relatorios/cartao_pela_celula.py:90,143,180,344` · `app/ponto/services/fechamento.py:668,674,859,1005,1011` |
| Selo ou RED sem mordida | **FILA.** A costura real da homologação sobreviveu ao mutante isolado. Os vetos de `--aplicar` e `HASNER_SOMBRA` têm teste c11n, mas estão fora dos cinco mutantes c11p. `app/folha/export.py:1077` · `app/ponto/tests/test_feriado_guarda_c11n.py:165,179` · `app/ponto/tests/feriado_um_juiz_mutantes.py:92,204` |
| Ordem de trava | **FILA.** `ordem_travas` entra na trilha e no retorno opt-in. O botão de recálculo usa o default e responde sucesso com a contagem, sem informar a recusa. O retrato consulta a guarda antes da transação de escrita e não reconfirma sob a trava de Empresa, deixando uma janela entre a consulta e a escrita se a entrega mudar. `app/ponto/services/fechamento.py:977,982,985,1423,1430` · `app/ponto/views.py:1280` · `app/ponto/services/dia_pago.py:485,567` |
| Campo com dois significados | **FILA.** `total_extras_100_feriado` no cartão pode ser rubrica emitida ou soma bruta. `feriado_emitivel` é a condição de dispensa de `cadastro_zero` no ramo classificado e pode ser falso mesmo quando o histórico emite feriado. `app/relatorios/cartao_pela_celula.py:95,180` · `app/folha/export.py:437,1003` |
| `except` que engole erro | **FILA preexistente.** `aplicar_09_he_intra` reduz falhas de medição a um contador e segue. Falha de gravação da reversão depois do apply vira mensagem, sem alterar o resultado do comando. `app/ponto/management/commands/aplicar_09_he_intra.py:104,121,157,182,188` |
| Escrita na 09 | **SEM ACHADO de escrita monetária nova na 09 já guardada.** Recálculo, restauração e retrato têm veto. “Zero escrita na 09” seria mais amplo: O140 escreve `furo_apurado` e `lavrado_em`, e gerar TXT pode carimbar aprovação. No comparativo do `aplicar_09_corte_b`, segue **FILA**: o JSON traz deltas e vetos, sem um estado explícito de validade do comparativo. Execução em produção [nao verificado]. `app/ponto/services/fechamento.py:722,977,1507` · `app/ponto/services/dia_pago.py:485,704` · `app/folha/views.py:256,260` · `app/ponto/management/commands/aplicar_09_corte_b.py:234,376` |

_9079 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
