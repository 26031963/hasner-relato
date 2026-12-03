# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 07:45** · publicado em **03/12/2026 07:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 07:45 · sessao 78763916eebb · SITUACAO-LEITOR-CRU · construtor · origem=Code

RESUMO: juiz em lote, login, refresh e leitores migrados; batida pendente | proximo: definir o contrato de férias e situação inválida | onde: api/views.py:411 e api/views_core.py:397

`esta_desligado` agora atende QuerySets e lotes de PKs, e a chamada por objeto delega a um lote de um. O login de afastado devolve `403` com “Colaborador inativo.” O refresh usa o mesmo motivo e mantém a exigência de situação `ativo`. O censo por sítio e o texto para o commit estão em `docs/SITUACAO-LEITOR-CRU.commit.txt:1`. Sem commit, conforme a proibição do brief. `colaboradores/services/desligamento.py:25`, `api/login_helpers.py:114`, `api/views.py:119`, `api/views_core.py:175`

**Batida.** A base exige `403` com códigos próprios para `ferias` e situação inválida. Deixar apenas `esta_desligado` elimina essas recusas. Mantive as asserções enquanto essa decisão está pendente. O novo RED confirma que, com situação `desligado` e juiz retornando `False`, os dois kernels ainda devolvem `403 colab_situacao_invalida`. `api/tests/test_l030_batida_pela_porta.py:65`, `api/tests/test_situacao_leitor_cru_pelo_juiz.py:89`, `api/views.py:411`, `api/views_core.py:397`

**RED-CERTO local**

- **Login:** na base, o teste falhou com “Colaborador desligado.” para afastado. Passou com a cura usando autenticação simulada. O mutante que restaura esse rótulo para `colab_inativo` fez o teste falhar novamente. `api/tests/test_login_helpers.py:81`
- **Lote:** a base rejeitou o argumento `lote`. Com a cura, a paridade passou para todas as `CHOICES` usando um substituto do ORM. Esvaziar o conjunto de situações desligadas quebrou a paridade esperada. Trocar a delegação por comparação direta quebrou a asserção de chamada em lote. `api/tests/test_situacao_leitor_cru_pelo_juiz.py:38`
- **Catraca:** o recorte da base acusou `core/busca.py:104`. Na cópia, o selo passou. O mutante que faz o detector devolver zero achados deixou escapar os seis leitores plantados e fez o teste falhar. `core/tests/test_selo_leitores_de_desligamento.py:118`

**Execução:** 7 testes locais passaram. O recorte de `suite.sh --dir … --only … --seco` retornou `0` para os dez módulos tocados. A execução integrada ficou [nao verificado], pois a rota real usa SSH e grava referência Git, com alternativa em Docker e banco. `api/tests/test_l030_selo_porta.py:92`, `core/tests/test_selo_leitores_de_desligamento.py:118`, `bin/suite.sh:302`, `bin/suite.sh:379`, `bin/suite.sh:441`, `bin/suite.sh:564`

## 03/12 07:44 · sessao ffcc54b5833a · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2

1. **Documento servido — falso verde.** A regex do filho aceita `x-data-smoke-cdp` como se fosse `data-smoke-cdp`. Em memória, com o marcador real vazio e `x-data-smoke-cdp` contendo as medidas codificadas, a expressão extraiu `pronto: true` e largura `1366`. O filho transforma esse valor em um binding mesmo sem chamada à sonda. A reprodução ponta a ponta no Chromium fica [nao verificado]. [smoke_feriado_chromium_controlado.js:178](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:178) · [smoke_feriado_chromium_controlado.js:190](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:190)

2. **Erro CDP — ainda pode ficar fora do veredito.** A c6 corrige o caso injetado na c5. Um `-32603` após a destruição do contexto chega a `falha` enquanto o smoke está ativo. A publicação de `pronto`, porém, espera só a liberação e a confirmação da própria medição. Se um erro interno de um comando concorrente chega com `encerrando` ativo, o handler rejeita a promessa sem chamar `falha` nem marcar saída `1`. O teste novo entrega o erro junto da destruição e cobre a ordem anterior ao encerramento. A reprodução ponta a ponta da resposta tardia fica [nao verificado]. [smoke_feriado_chromium.js:74](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:74) · [smoke_feriado_chromium.js:162](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:162) · [smoke_feriado_chromium_controlado.js:283](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:283)

**Contexto e documento — curado no delta.** A guarda de documento atual passou a valer também para parciais. O filho usa comandos CDP para liberar a resposta antiga depois da nova, sem atraso cronometrado. O RED compara primeiro a largura, `999` contra `1366`, que é a falha observada na c5. O RED de erro interno compara primeiro o motivo que a c5 omitia. A execução dos testes novos contra a c5 fica [nao verificado]. [smoke_feriado_chromium.js:168](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:168) · [smoke_feriado_chromium_controlado.js:259](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:259) · [test_smoke_feriado_chromium.py:141](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/test_smoke_feriado_chromium.py:141) · `r.md:5` · `r.md:7`

**RED do documento e mutante nomeado.** O anexo confirma que o HTML inteiro comentado matou o mutante da regex restaurada na c5. Também confirma que `nomodule` devolveu `pronto: true` e `1366` na c5, o que dispara a primeira asserção do RED novo pelo motivo certo. A morte do mutante na c6 e o verde nativo dos dois casos ficam [nao verificado]. `r.md:3` · [test_smoke_feriado_chromium.py:69](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/test_smoke_feriado_chromium.py:69)

## 03/12 07:41 · sessao dd6228c485a7 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

**RESUMO** · c6 trata os três bloqueios na cópia. Os três REDs falharam na c5 e nos mutantes em memória. O verde do `nomodule` no Chromium real segue [nao verificado]. [nao verificado]

| Item | Sítio | RED na c5 | Mutante aplicado em memória | rc do teste c5 / mutante / c6 | [nao verificado]
|---|---|---|---|---|
| 1. Documento servido | [Filho controlado:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:168) | `<script nomodule>` publicou `pronto: true` e largura `1366`. [Teste:77](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:77) | Restaurar o parser e a execução em VM da c5 no lugar do sinal emitido pelo script no Chromium. | `1 / 1 / [nao verificado]` | [nao verificado]
| 2. Parcial atrasada | [Guarda de publicação:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:168) | A parcial inicial atrasada trocou `1366` por `999`. [Teste:141](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:141) | Voltar a verificar o documento atual só para `pronto: true`. | `1 / 1 / 0` | [nao verificado]
| 3. Erro CDP | [Resposta de comando:73](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:73) | O erro interno de `Runtime.evaluate` sumiu do veredito, que saiu com `pronto: true` e rc `0`. [Teste:150](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:150) | Restaurar a resolução em `{}` para qualquer erro de comando cujo contexto já saiu do mapa. | `1 / 1 / 0` | [nao verificado]

As 18 verificações de transporte passaram em memória com quadros separados e agrupados. A suíte nativa encontrou `node` e Chromium indisponíveis na cópia. Os três casos de documento servido, incluindo os controles de largura e comentário, seguem [nao verificado]. [Execução da suíte:29](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:29) · [Controles do documento:63](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:63) [nao verificado]

**FILA** · Commit pendente pela proibição de `git commit` no brief e pelo acesso somente leitura a `.git`. Certificação pendente com Code e Opus. [nao verificado]

## 03/12 07:37 · sessao 0c042fdf61c0 · RAIOX-DIAS-DERIVA · construtor · origem=Code

RESUMO: cura aplicada e dois REDs reproduzidos em memória | proximo: recorte pelo Code e verificação pelo opus | onde: app/folha/views.py:638, app/folha/fora_da_folha.py:186, app/docs/PROMPTS.md:3225

A matriz usa `furos_por_dia` para os horários apagados e a marca de furo total. Se a retenção publicou a data, a célula permanece na matriz. Dias sem âncora ou fora das condições de trabalho aceitas pela função ficam com o rótulo da retenção em âmbar, sem horários faltantes. [app/folha/views.py:633](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:633) · [app/relatorios/furos.py:190](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/relatorios/furos.py:190)

**RED-CERTO em memória**

- `test_matriz_respeita_as_guardas_dos_marcos_apagados` falhou na base `4ed45201c28dee5dae5be46001c54046393a47cf` porque 05/10 e 06/10 saíram em vermelho com horários faltantes. Retirar isoladamente a guarda `sem_ancora` ou a guarda de dia sem trabalho matou o subcaso correspondente. O dia de trabalho com todos os marcos apagados continuou vermelho na cura. `app/folha/tests/test_raiox_dias_deriva.py:124`, `app/relatorios/furos.py:201`.
- `test_lista_vazia_de_dias_fica_sem_numero_nos_tres_leitores` falhou na base porque o retrato gravou `0` para o furo sem dias. Remover `or None` da autoridade matou a asserção do valor. Restaurar o `len` inline para férias no retrato matou a asserção de chamada à autoridade. `app/folha/tests/test_raiox_dias_deriva.py:151`, `app/folha/fora_da_folha.py:192`, `app/folha/retrato_folha.py:1243`.

**Execução.** Os dois módulos funcionais passaram em memória com dublês de Django, ORM e ReportLab, 8 testes. Os dois selos estruturais passaram com `unittest`, 40 testes. `suite.sh --dir … --only … --seco` aceitou os quatro rótulos, rc 0. A execução efetiva segue `[nao verificado]`: o wrapper usa SSH e pode criar uma ref Git, com fallback para Docker e banco. O commit segue pendente pela proibição expressa no brief. `app/folha/tests/test_raiox_dias_deriva.py:20`, `app/relatorios/tests/test_furos_irmas.py:27`, `app/core/tests/test_medida_turno_do_par.py:28`, `app/folha/tests/test_retrato_folha_um_derivador.py:55`, `bin/suite.sh:302–308,438–446,564–570`.

**Mensagem do commit** [nao verificado]

```text
RAIOX-DIAS-DERIVA c3 (Codex construtor): raiox_export le furos_por_dia e dias retidos tem uma contagem so (laudo final BLOQUEIA 2)

A matriz lê horários e furo total de furos_por_dia e mantém as datas
publicadas por dias_que_seguram (app/folha/views.py:633–644).
quantidade_dias_retidos publica None para lista vazia. O retrato lê
a contagem publicada em colabs para furo de espelho e chama a mesma [nao verificado]
função para os demais itens (app/folha/fora_da_folha.py:186–192,267,
app/folha/retrato_folha.py:1240–1252).

Preview: None e 0 exibem travessão (app/folha/views.py:427–431).
Os templates apenas pedem o fragmento (app/templates/folha/exportar.html:26,
app/templates/folha/index.html:71).
PDF de retidos: None e 0 exibem hífen (app/folha/retidos_pdf.py:89–96).
Retrato lavrado: a lista deixa None em branco e imprime 0. O drawer
omite o sufixo para None e exibe “· 0” para zero. O PDF do retrato
deixa None em branco, imprime 0 e ordena None depois de 0 no mesmo
dono (app/templates/folha/_retrato_lista.html:66,
app/templates/folha/_retrato_raiox.html:74,
app/folha/views_retrato.py:407–409,456).

Assim, furo com lista vazia passa de 0 a vazio em novas lavras.
Pode mudar de posição no PDF entre linhas do mesmo dono. Preview e
PDF de retidos mantêm a apresentação. O saldo trata os dois valores
da mesma forma (app/folha/retrato_folha.py:458–464). A ordenação em
fora_da_folha usa peso zero para ambos (app/folha/fora_da_folha.py:286).
Os testes existentes exigem None para férias vazias e preservam a [nao verificado]
distinção entre 0 e None em retratos já gravados
(app/folha/tests/test_retrato_folha_quadros.py:1409–1418,
app/folha/tests/test_retrato_pdf_pacote.py:386–390).

LEI-AKITA: origem=app/relatorios/furos.py::furos_por_dia, testemunha=furos_por_dia e folha/fora_da_folha.py::quantidade_dias_retidos, RED=test_matriz_respeita_as_guardas_dos_marcos_apagados e test_lista_vazia_de_dias_fica_sem_numero_nos_tres_leitores, quem-mais-le=raiox_export e testes de furos; preview_exportacao, gerar_pdf_retidos_bytes, fora_da_folha e montar_linhas para a contagem, juizes novos=0, padrao=juiz unico
OBRA: RAIOX-DIAS-DERIVA
```

O alias `juiz unico` consta no glossário e é aceito no campo `padrao=`. [app/docs/GLOSSARIO.md:12](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/GLOSSARIO.md:12) · [app/docs/PLANO-PADROES.md:58](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PLANO-PADROES.md:58)

## 03/12 07:34 · sessao 732337acf7cb · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal. Os leitores diretos adicionais que perguntam pelo desligamento estão em `colaboradores/views.py:1084,2923,2973,2989`, `ponto/services/vinculo_na_lista.py:152`, `colaboradores/management/commands/efetivar_desligamentos_agendados.py:40`, `colaboradores/management/commands/fechar_vinculo_de_desligado.py:35`, `ponto/views.py:1152–1153` e `inteligencia/views.py:83`. A precedência do rótulo também repete a condição via alias em `colaboradores/services/situacao_exibida.py:56–58`.

As guardas de ação dos templates devem ler o juiz. Os badges e filtros selecionados continuam lendo seus próprios valores de exibição e seleção. `templates/colaboradores/editar.html:12,211`, `templates/colaboradores/partials/painel_colaborador.html:90,163`, `templates/colaboradores/partials/_lista_tabela.html:38`, `templates/colaboradores/lista.html:41`, `colaboradores/views.py:1086`.

A batida tem testes existentes que exigem continuar recusando férias e situação desconhecida. O mesmo juiz pode devolver o motivo da política de batida sem deixar guarda crua no consumidor. `api/tests/test_l030_batida_pela_porta.py:65–76`, `api/tests/test_api_bater_ponto.py:81–90`. O diagnóstico do login pode consumir a mesma política e ainda exibir a situação cadastrada. `colaboradores/management/commands/diagnostico_login.py:36`.

A rota de `suite.sh --dir … --only …` aciona SSH e pode criar objeto e ref Git. O caminho alternativo aciona Docker com banco. `bin/suite.sh:322–330,432–446,503–509,564–570`. Suite integral e estado de produção [nao verificado].

## 03/12 07:34 · sessao 5731ed695c63 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: O v10 remove o modo `DELTA` e a leitura da pré-imagem histórica (`ta_apply_v9.py:208–217,488–489,765–815`). `SO_FOTO` grava apenas a foto no caminho existente e imprime `HASH_RECIBO` com os seis SHA-256 completos da leitura atual (`ta_apply_v10.py:285–310,333–334,357–360,570–583,727–751`). `APPLY` e `SOMBRA_REAL` continuam recusando recibo vazio e revalidando os hashes e a foto antes do lote (`ta_apply_v10.py:311–323,459–468,761–764`). Execução em PROD [nao verificado].

```python
"""TURNO-ABERTO-CLASSE — apply_v10 para o shell Django do tenant juliani.

SO_FOTO gera a foto e os seis SHA-256 da leitura atual.
Copie a atribuição HASH_RECIBO emitida antes de rodar APPLY ou SOMBRA_REAL.
A criação da foto exige destino livre (ta_apply_v9.py:599–612).
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO != "SO_FOTO":
                                atos = recursos.enter_context(abrir_atos(arquivo))
                                sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                gravar_foto(arquivo, base["foto"])
                                emitir("FOTO", **base["foto"])
                                hashes = {k: v[1] for k, v in base["hashes"].items()}
                                print(f"HASH_RECIBO = {hashes!r}", flush=True)
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    if atos is not None:
                        gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})

GRUPOS_HASH = ((2, 9), (2, 10), (3, 9), (3, 10), (4, 9), (4, 10))
HASH_RECIBO = {}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    if MODO in {"SOMBRA_REAL", "APPLY"}:
        exigir(HASH_RECIBO, "hash_recibo_vazio")
        exigir(
            isinstance(HASH_RECIBO, dict) and HASH_RECIBO.keys() == set(GRUPOS_HASH)
            and all(isinstance(sha, str) and re.fullmatch(r"[0-9a-f]{64}", sha)
                    for sha in HASH_RECIBO.values()),
            "hash_recibo_invalido",
        )
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir

[truncado em 20000 de 50121 caracteres]

## 03/12 07:34 · sessao fa264584bed5 · - · - · origem=Ronald (tmux)

A contagem existente em `app/folha/fora_da_folha.py:186-191` pode ser a autoridade. Preserve `None` para férias com lista vazia ou ausência de leitura e preserve `0` para a lista publicada de furo vazia. O retrato já distingue esses casos, e `fora_da_folha` também deve chamar a autoridade ao publicar `dias`. A ordenação de `fora_da_folha` usa a contagem numérica da linha de furo. `app/folha/retrato_folha.py:1246-1255`, `app/folha/fora_da_folha.py:234,263-265,284`, `app/folha/tests/test_retrato_folha_quadros.py:1409-1418`.

- Preview escreve travessão para `None` ou `0`. PDF de retidos escreve hífen para ambos. `app/folha/views.py:427-431`, `app/folha/retidos_pdf.py:89-97`.
- Lista do retrato deixa `None` em branco e imprime `0`. Drawer omite o sufixo para `None` e imprime `· 0`. PDF do retrato deixa `None` em branco, imprime `0` e o ordena antes de `None` no mesmo dono. `app/templates/folha/_retrato_lista.html:66`, `app/templates/folha/_retrato_raiox.html:74`, `app/folha/views_retrato.py:407-409,450-456`, `app/folha/tests/test_retrato_pdf_pacote.py:386-390`.
- Saldo trata os dois valores igualmente e mantém a faixa Cadastro. O recorte sem janela preserva o valor publicado. `app/folha/retrato_folha.py:459-465,1368-1379`.
- O RED das férias vazias deve testar o valor antes da formatação além das apresentações. Remover a conversão para `None` faz a autoridade voltar a devolver `0`, embora as duas saídas formatadas permaneçam idênticas. `app/folha/fora_da_folha.py:186-191`, `app/folha/views.py:427-431`, `app/folha/retidos_pdf.py:89-97`.
- As guardas de `furos_por_dia` limitam os detalhes de marcos e a severidade. A ausência de data no retorno também ocorre quando todos os marcos foram batidos. A matriz precisa manter a retenção publicada por discordância, conforme o teste existente. `app/relatorios/furos.py:198-208`, `app/folha/tests/test_raiox_dias_deriva.py:118-119`.
- `fonte unica` e `juiz unico` estão no glossário. `app/docs/GLOSSARIO.md:11-12`.
- O wrapper efetivo requer SSH e pode criar um commit e uma ref da cópia suja. O fallback usa Docker e rede. `--seco` termina antes das rotas. `bin/suite.sh:302-308,321-329,385-386,427-446,552-566`.

## 03/12 07:33 · sessao 6c2218f9ac51 · - · - · origem=Ronald (tmux)

O login e o refresh recusam toda situação diferente de `ativo`. A batida aceita `ativo` e `afastado` e tem códigos próprios para `desligado`, `ferias` e valores inválidos. A migração pode preservar os três contratos fazendo `esta_desligado` devolver o motivo de recusa conforme a operação e mantendo a chamada padrão como predicado booleano de desligamento. [api/login_helpers.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/login_helpers.py:141), [api/views.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views.py:117), [api/tests/test_l030_batida_pela_porta.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_batida_pela_porta.py:65)

O RED focal executado com a função da base e autenticação simulada confirmou 403 e `colab_inativo` para afastado. A asserção da mensagem falhou com `Colaborador desligado.` O diagnóstico de login também calcula a recusa pela situação crua e pode consumir a mesma decisão. [api/login_helpers.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/login_helpers.py:38), [diagnostico_login.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/management/commands/diagnostico_login.py:36)

A execução integral do recorte ficou [nao verificado]. A rota do wrapper usa SSH e grava referência Git, com fallback para Docker. `--seco` permite conferir os argumentos dentro das restrições. [suite.sh](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:302), [rota SSH](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:379), [referência Git](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:441), [fallback Docker](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:564) [nao verificado]

## 03/12 07:33 · sessao df5d2c3c773f · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO: teste AST passou sobre o fonte da base e falhou nas duas mutações esperadas | proximo: Code rodar o `--only` e certificar | onde: app/chamados/tests/test_c2_endpoints_janela.py:59–84

A única alteração da cópia está no teste. Ele verifica a chamada a `chamados_visiveis_colab` por `Name` ou `Attribute`, aceita apelido de import e rejeita fatias com limite superior literal `30`, inclusive em funções aninhadas. `git diff --check` passou. (app/chamados/tests/test_c2_endpoints_janela.py:4,59–84)

**RED-CERTO em memória**, com o método isolado e o fonte de `api/views.py` lido do hash `ba3dec0ba58f8490e1eeb1c0d181229e259877ad`:

- **Base:** a versão antiga falhou na busca pelo nome no recorte. A versão AST passou as duas asserções. (app/chamados/tests/test_c2_endpoints_janela.py:59–84, app/api/views.py:965,1006–1007)
- **Cópia inline:** mantive o import e troquei a chamada pela cópia da consulta do juiz no próprio GET. Falhou na asserção que exige a chamada. (app/api/views.py:1006–1007, app/chamados/services/janela_colab.py:49–74, app/chamados/tests/test_c2_endpoints_janela.py:73–79)
- **Teto de 30:** mantive a chamada e inseri `chamados = chamados[:30]` após a ordenação. Falhou na asserção da fatia. (app/api/views.py:1007–1015, app/chamados/tests/test_c2_endpoints_janela.py:80–84)

**`--only chamados.tests.test_c2_endpoints_janela`: [nao verificado].** O recorte oficial exige pista remota ou Docker com banco, operações vedadas nesta volta. (bin/suite.sh:320–329,561–566)

Mensagem do commit único para o Code. `HEAD` segue em `ba3dec0ba58f8490e1eeb1c0d181229e259877ad`. (app/docs/LEIS.md:147)

```text
E4C-F5-82-FALTA c15 (Codex construtor): test_api_v2_usa_o_juiz_unico pergunta por AST, sem recorte de 2.200 caracteres (tri14 item 1)

Verifica no corpo de api_chamados_v2 a chamada ao juiz e a ausência de fatia
com limite superior 30. Os mutantes em memória falham nas respectivas
asserções em app/chamados/tests/test_c2_endpoints_janela.py:73–84.

LEI-AKITA: origem=app/chamados/tests/test_c2_endpoints_janela.py, testemunha=chamados_visiveis_colab, RED=mutantes da copia inline e do [:30], quem-mais-le=so o proprio teste, juizes novos=0, padrao=n/a (instrumento) [nao verificado]
OBRA: E4C-F5-82-FALTA
```

## 03/12 07:33 · sessao f43c26773fe5 · - · - · origem=Ronald (tmux)

A suíte real depende de SSH e, na rota local, de Docker e PostgreSQL. O `--seco` valida os rótulos e imprime o comando, com saída antes dessas rotas. [bin/suite.sh:302](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:302), [bin/suite.sh:377](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:377), [bin/suite.sh:564](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:564) [nao verificado]

Na base, o selo de batida executável via `unittest` passou em 6 de 6 testes. Os módulos `django.core`, `django.db` e `rest_framework` estão indisponíveis no Python local [nao verificado por arquivo:linha]. [api/tests/test_l030_selo_porta.py:1](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_selo_porta.py:1) [nao verificado]

Para o RED local, a fonte da base pode ser lida em memória com `git show`. As situações do teste de lote devem vir das `CHOICES`. A catraca pode receber diretamente uma fonte com `return colab.situacao == 'desligado'`, seguindo o padrão de mutantes do selo de posto. [colaboradores/models.py:295](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/models.py:295), [colaboradores/tests/test_selo_marca_do_posto_um_escritor.py:240](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/tests/test_selo_marca_do_posto_um_escritor.py:240) [nao verificado]

A forma por objeto precisa aceitar `SimpleNamespace` sem PK, pois a porta avalia uma situação proposta antes de gravá-la. Os testes existentes também cobram 403 sem batida para férias e situação inválida, 401 no refresh de situação legada `inativo` e o bloco de recusa por desligamento nos dois kernels. [colaboradores/services/colaborador.py:55](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/services/colaborador.py:55), [api/tests/test_l030_batida_pela_porta.py:65](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_batida_pela_porta.py:65), [api/tests/test_api_login.py:238](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_api_login.py:238), [ponto/tests/test_afastado_nunca_bloqueia.py:33](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/ponto/tests/test_afastado_nunca_bloqueia.py:33) [nao verificado]

## 03/12 07:33 · sessao 14f706698723 · - · - · origem=Ronald (tmux)

`padrao=juiz unico` consta no glossário e é aceito no campo da LEI-AKITA. [GLOSSARIO.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/GLOSSARIO.md:12) [PLANO-PADROES.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PLANO-PADROES.md:58)

O recorte real usa SSH para `pista3`, pode gerar um `commit-tree` e atualiza a ref da pista. O fallback executa Docker com rede e banco. `--seco` retorna após validar e imprimir a seleção. [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:302) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:379) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:438) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:564) [nao verificado]

Os dois selos estruturais podem rodar em memória com `unittest.TestCase` no lugar de `SimpleTestCase`, conforme receita do próprio selo de turno. A sessão verifica cada RED na base e no mutante. [test_medida_turno_do_par.py](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/tests/test_medida_turno_do_par.py:28) [test_retrato_folha_um_derivador.py](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/tests/test_retrato_folha_um_derivador.py:28) [PROMPTS.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PROMPTS.md:3225)

## 03/12 07:32 · sessao a5a5939ed34f · - · - · origem=Ronald (tmux)

A matriz pode indexar os horários e a marca de furo total devolvidos por `furos_por_dia` e manter a lista de retenções para as colunas, o total por data e o rótulo dos demais dias retidos. Isso preserva a discordância que retém mesmo com todos os marcos batidos. `app/folha/views.py:634-653,692-710`, `app/relatorios/furos.py:190-214`, `app/folha/tests/test_raiox_dias_deriva.py:118-122`.

O RED usa um dia retido com `sem_ancora=True` e todos os marcos apagados. A matriz deve exibir “Furo no espelho” na célula âmbar. A base mostra os horários faltantes na célula vermelha. O mutante apaga a guarda `or d.get('sem_ancora')`, restaurando esse resultado. `app/folha/views.py:642-648,692-696`, `app/folha/export.py:1355-1358`, `app/relatorios/furos.py:199`.

`padrao=juiz unico` consta em `app/docs/GLOSSARIO.md:12` e `app/docs/PLANO-PADROES.md:58`. O recorte efetivo da suíte aciona SSH e atualização de referência Git, com rota alternativa em Docker. O `--seco` apenas imprime o comando. `bin/suite.sh:302-308,426-446,503-508,564-570`. Nenhuma execução de teste nesta exploração.

## 03/12 07:21 · sessao a82145400c04 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: DELTA compara as seis pré-imagens validadas pelo recibo v8 e bloqueia qualquer alteração fora de `previsto_em`, `derivado_em` e `atualizado_em` (`ta_apply_v8.py:404–420,723–727`, `app/ponto/models.py:456–467,481–482`). SO_FOTO roda o DELTA na mesma leitura, grava e imprime a foto e emite os seis hashes para preenchimento manual. APPLY e SOMBRA_REAL recusam `HASH_RECIBO` vazio (`ta_apply_v8.py:297–311,556–557,733–741`). A pré-imagem histórica e o delta efetivo em PROD estão [nao verificado].

```python
"""TURNO-ABERTO-CLASSE — apply_v9 para o shell Django do tenant juliani.

DELTA e SO_FOTO leem TURNO_ABERTO_PREIMAGEM_RECIBO. Aponte a variável
para um JSON histórico com as chaves "2:9", "2:10", "3:9", "3:10",
"4:9" e "4:10". Cada valor é a lista integral das linhas da respectiva
empresa e competência à época do recibo v8, no formato de valores() e
em ordem de PK. Os seis hashes antigos validam essa entrada
(ta_apply_v8.py:404–420,723–727). Disponibilidade do JSON histórico:
[nao verificado].

O DELTA compara os estados persistidos. Escritor e toques sem diferença
entre esses estados: [nao verificado].

Copie a atribuição HASH_RECIBO emitida por SO_FOTO para a constante
deste script antes de APPLY ou SOMBRA_REAL. O caminho da foto é fixo
e a criação exige destino livre (ta_apply_v8.py:348–349,385–392).
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    if MODO == "DELTA":
        try:
            envelope()
            with transacao_de_leitura():
                conferir_delta_recibo(linhas_do_hash())
        finally:
            with preservar_erro("fechar conexao Django"):
                DB.close()
        return

    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            atos = recursos.enter_context(abrir_atos(arquivo))
                            sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                gravar_foto(arquivo, base["foto"])
                                emitir("FOTO", **base["foto"])
                                hashes = {k: v[1] for k, v in base["hashes"].items()}
                                print(f"HASH_RECIBO = {hashes!r}", flush=True)
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})

HASH_RECIBO_V8 = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}
HASH_RECIBO = {}

# app/ponto/models.py:456–467,481–482
CAMPOS_DELTA_RECIBO = {"previsto_em", "derivado_em", "atualizado_em"}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:

[truncado em 20000 de 53456 caracteres]

## 03/12 07:18 · sessao 7c3fc494f771 · FERIADO-POR-POSTO · sonda · origem=Code

RESUMO 20/11 — HE100 / saída antecipada, em minutos, na sonda fornecida: **114: 418,45 / 0,00 · 278: 414,02 / 0,00 · 468: 0,00 / 0,00.** A borda preservou os turnos de 20/11 nos três casos na reprodução local. [fechamento.py:155](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/fechamento.py:155)

- **114** teve 24,74 min de saída antecipada no período de folga trabalhada. O total soma apenas `periodos` e ficou em 0,00 min. [motor_calculo_v2.py:351](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:351)
- **468** teve 140 min bloqueados pela L-097 na sonda. O bloqueio zera os minutos trabalhados e a HE100 do período. [motor_calculo_v2.py:1649](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:1649)

Na comparação em memória, usei os marcos fornecidos dos dias de trabalho como horários do modelo de escala. O filtro retirou apenas batidas de turnos fechados de 21/11. [motor_calculo_v2.py:944](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:944) [fechamento.py:167](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/fechamento.py:167)

Reexecução da `sonda.py` original e efeito da borda em produção [nao verificado].

## 03/12 07:12 · sessao 0b4697fe7529 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: `invalidar_previsto` `app/ponto/services/fechamento.py:1752–1758` (autoria em PROD [nao verificado]) | muda valor: nao (rubricas) | proximo: conferir o delta, reemitir `HASH_RECIBO` e gerar nova foto com `SO_FOTO` `ta_apply_v8.py:297–311,738–741`

- O `post_save` de `EscalaColaborador` chama `invalidar_previsto`. Um único `UPDATE` zera `previsto_em` e grava o mesmo `atualizado_em` nas linhas daquele colaborador cujo previsto estava preenchido, em qualquer competência. Os IDs 4397 e 5053 são compatíveis com essa assinatura. Para atribuí-los à mesma chamada, faltam o colaborador comum e os valores anteriores de `previsto_em` [nao verificado]. `app/escala/signals.py:137–151`, `app/ponto/services/fechamento.py:1752–1758`, `r2.md:9`.
- `invalidar_fechamento` zera `derivado_em` por competência. O 5053 aparece com `derivado_em` de 25/11. Já os três carimbos próximos do 5136 são compatíveis com recálculo, que pode regravar rubricas. O delta do 5136 e sua posição frente à emissão do recibo estão [nao verificado]. `app/ponto/services/fechamento.py:1204–1225,1238–1245,1261–1290,1793–1804`, `r2.md:8–11`.
- A agenda da cópia tem `gerar_celulas` às 05:50, `termometro_regua` às 06:00 e `consumir_eventos_celula` a cada minuto. O HUP diário está às 03:30 e troca workers. Uma batida nova aciona recálculo de uma competência, a do fato. Os acessos de 03/12 e as mensagens de fechamento de 28–30/11 deixam o nexo com os dois IDs [nao verificado]. `app/config/crons.py:326–327,393–394,425–429`, `bin/deploy.sh:323–330,357–360`, `app/ponto/registro_batida.py:176–198`, `app/ponto/services/fechamento.py:1952–1966`, `log_0559.txt:1–36`.
- **O hash bruto deve mudar se só os carimbos mudaram.** `valores()` lê o PK e todos os campos concretos em ordem de PK, incluindo `previsto_em`, `atualizado_em` e `derivado_em`. O script serializa essas linhas e aplica SHA-256 por empresa e competência. O invalidador altera dois campos dessa entrada. O delta efetivo contra o recibo está [nao verificado]. `ta_apply_v8.py:404–405,419–420,436–438,723–727`, `app/ponto/models.py:456–467,481–482`, `app/ponto/services/fechamento.py:1755–1758`, `r2.md:11`.
- **Para este apply, manteria o hash bruto.** Conferir o delta campo a campo contra a pré-imagem e, se aceito, atualizar o `HASH_RECIBO` antes de gerar a foto. `SO_FOTO` exige igualdade com o recibo antes de gravar só `base["foto"]`. O caminho é fixo e `O_EXCL` exige um destino livre. `APPLY` revalida o hash e a foto antes do lote. `ta_apply_v8.py:297–311,348–349,385–392,556–557,733–741`.
- Se a regra passar a proteger apenas valores, a projeção do hash deve tratar também `previsto_em` e `derivado_em`, além de `atualizado_em`, e gerar o recibo com a mesma projeção. Há precedente no hash de regeneração em exportada. A foto integral dos colaboradores do lote tem sua própria comparação e também pode acusar carimbos. `app/ponto/portas/regen_exportada.py:35–38,56–74`, `ta_apply_v8.py:533–535,571–579,788–809`.

## 03/12 07:11 · sessao f23e1496436d · - · - · origem=Ronald (tmux)

O escritor canônico compatível com o toque em lote é `invalidar_previsto`. Ele atualiza, numa instrução, todas as linhas com previsto preenchido de um colaborador, limpando `previsto_em` e aplicando um único `atualizado_em`. O `post_save` de `EscalaColaborador` chama essa função e só registra falhas. A autoria em PROD, o colaborador comum aos dois IDs e o previsto anterior das linhas seguem [nao verificado]. `app/ponto/services/fechamento.py:1752-1758`, `app/escala/signals.py:137-151`.

A cópia agenda `consumir_eventos_celula` a cada minuto, `lavrar_foto_folgas` às 05:47, `gerar_celulas` às 05:50 e `termometro_regua` às 06:00. A gravação da régua usa `update()` sem emitir o signal. O outbox processa chamados, perguntas e HE, além de marcar `EventoCelula`. Execução e nexo em PROD [nao verificado]. `app/config/crons.py:393-394,425-429`, `app/colaboradores/services/vinculo.py:1061-1064,1079-1083`, `app/chamados/reconciliador.py:1527-1557,1575-1591`.

O reload diário está declarado para 03:30. O HUP substitui os workers e o boot registra o signal. O agendador também aceita deploy avulso em horário informado. Um deploy às 05:59 em PROD está [nao verificado]. `app/config/crons.py:319-327`, `bin/deploy.sh:323-330,344-373`, `app/escala/apps.py:8-9`, `bin/deploy_agendado.sh:49-57,63-76`.

A batida nova aciona recálculo de um colaborador na competência do fato. Upload de foto pode validar pergunta e acionar a mesma porta. O trecho de 03/12 tem acessos HTTP e as mensagens de fechamento no anexo são de 28–30/11. O vínculo entre requisições e os dois IDs está [nao verificado]. `app/ponto/registro_batida.py:137-146,176-180,195-198`, `app/ponto/services/fechamento.py:1952-1966`, `app/api/foto_recebida.py:89-95,109-116`, `app/chamados/services/validacao.py:802-814`, `log_0559.txt:1-36`.

## 03/12 07:11 · sessao 6271feafa242 · - · - · origem=Ronald (tmux)

`invalidar_previsto` faz um único `UPDATE` por colaborador, em todas as competências com `previsto_em` preenchido. Grava `previsto_em=None` e o mesmo `atualizado_em` em todas as linhas atingidas. O `post_save(EscalaColaborador)` chama essa porta em qualquer save. `app/ponto/services/fechamento.py:1752–1758`, `app/escala/signals.py:137–146`.

O padrão de 4397 e 5053 é compatível. Para atribuir ambas à mesma chamada, faltam o colaborador comum e os valores de `previsto_em` anteriores. A origem em PROD está [nao verificado]. `r2.md:9`. `invalidar_fechamento` escreve `derivado_em=None` e carimba uma competência de cada vez. O 5053 preservou seu `derivado_em` de 25/11. `app/ponto/services/fechamento.py:1793–1804`, `r2.md:9`. O 5136 é compatível com recálculo, que pode regravar valores. O delta efetivo e a posição frente à emissão do recibo estão [nao verificado]. `app/ponto/services/fechamento.py:1204–1225,1238–1245,1261–1290`, `r2.md:8,11`.

O cron fixa `gerar_celulas` às 05:50, `termometro_regua` às 06:00 e `consumir_eventos_celula` a cada minuto. A avaliação do termômetro usa `QuerySet.update` no vínculo, sem `post_save`. O HUP agendado é às 03:30 e sinaliza os processos. Execução às 05:59 e causa em PROD [nao verificado]. `app/config/crons.py:326,394,425–429`, `app/escala/management/commands/termometro_regua.py:41–47`, `app/escala/regua_defesa.py:766–770`, `app/colaboradores/services/vinculo.py:1061–1064,1079–1083`, `bin/deploy.sh:324–330,360`. Batida nova recalcula só a competência do fato. Os `200` não identificam as linhas, nem garantem que houve criação. `app/api/views_core.py:643–646`, `app/ponto/registro_batida.py:137–146,176–180,195–198`, `app/ponto/services/fechamento.py:1952–1966`, `log_0559.txt:1–23`.

O precedente da projeção sem `previsto_em`, `atualizado_em` e `derivado_em` é `app/ponto/portas/regen_exportada.py:35–38,56–72`. Para manter a garantia bruta, conferir delta por campo contra a referência e renovar explicitamente os hashes antes da foto nova. `SO_FOTO` já exige a igualdade com `HASH_RECIBO` antes de gravar e a foto usa `O_EXCL`. Se o contrato for proteger valores, usar uma projeção própria do hash e recalcular o recibo no mesmo formato. A foto integral continua servindo à revalidação e à reversão.

## 03/12 07:07 · sessao b8dcd9a4607a · FERIADO-POR-POSTO · leitura · origem=Code

RESUMO: Sonda para `manage.py shell` no schema `juliani`, em transação somente leitura. Usa a janela da empresa para apurar 11/2026 e exibe o dia 20/11. Execução e valores de produção dos IDs 114, 278 e 468 [nao verificado]. `bin/gate_cobranca.sh:20–25` · `app/ponto/services/fechamento.py:725–738,829–860`

```python
from datetime import date, datetime, time, timedelta
from pprint import pprint

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab, lugar_do_vinculo
from core.regua_cct import get_motor_cct
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, previstas_do_periodo, vinculo_do_dia,
)
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia
from ponto.calculador.alimentacao import _rubricas_da_particao_ft
from ponto.calculador.nucleo import exige_memos
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.motor_calculo_v2 import ResultadoMes
from ponto.services.dia_pago import _dia_de
from ponto.services.efeito_ausencia import efeitos_da_ausencia
from ponto.services.espelho import datas_anomalia_janela
from ponto.services.fechamento import apurar_por_fatia
from ponto.turnos import batidas_apuraveis

IDS = (114, 278, 468)
COMPETENCIA = (2026, 11)
ANO, MES = COMPETENCIA
DIAS = tuple(date(ANO, MES, dia) for dia in (19, 20, 21))
ALVO = DIAS[1]
UM_DIA = timedelta(days=1)


def instante(dia, hora):
    return timezone.make_aware(datetime.combine(dia, hora))


def local(ts):
    return timezone.localtime(ts).isoformat() if ts is not None else None


# app/escala/alimentacao.py:54–78,163–182,269–286
def carregar_vinculos(cid, inicio, fim, celulas):
    geradoras = {
        cel.escala_geradora_id for (_, dia), cel in celulas.items()
        if inicio <= dia <= fim and cel.escala_geradora_id is not None
    }
    return sorted(escalas_do_periodo(cid, inicio, fim, mais=geradoras),
                  key=lambda vinculo: vinculo.data_inicio)


# app/ponto/motor_calculo_v2.py:208–253
def mostrar_periodo(p):
    return {
        "entrada": local(p.entrada), "saida": local(p.saida),
        "aberto": p.turno_aberto, "trabalhado_min": p.minutos_trabalhados,
        "intra_suprimida_min": p.minutos_intrajornada_indenizada,
        "he100_min": p.minutos_extra_100,
        "he100_feriado_min": p.minutos_extra_100_feriado,
        "saida_antecipada_min": p.minutos_saida_antecipada,
        "alertas": p.alertas,
    }


def sondar(colab):
    cid = colab.pk
    inicio, fim = janela_fechamento(MES, ANO, colab.empresa)

    # Envelope do mensal e feriados da borda. app/ponto/services/fechamento.py:682–708,752–763
    env_ini = periodo_apuracao(MES, ANO, 2)[0]
    env_fim = periodo_apuracao(MES, ANO, 28)[1]
    celulas = celulas_do_periodo([cid], env_ini, env_fim)
    feriados = feriados_do_colab(
        colab, env_ini - UM_DIA, env_fim + UM_DIA, celulas=celulas,
    )

    diagnostico = carregar_vinculos(cid, DIAS[0], DIAS[-1], celulas)
    # Agrupamento pela data local do instante. app/ponto/turnos.py:45–48,2941–2968
    batidas_por_dia = {dia: [] for dia in DIAS}
    for b in batidas_apuraveis(colab, instante(DIAS[0], time.min), instante(DIAS[-1], time.max)):
        ts = timezone.localtime(b.timestamp)
        batidas_por_dia[ts.date()].append((b.pk, b.tipo, ts.isoformat()))

    for dia in DIAS:
        vinculo = vinculo_do_dia(cid, dia, diagnostico, celulas=celulas)
        posto = vinculo.posto if vinculo is not None else None
        municipio = lugar_do_vinculo(vinculo)
        celula = celulas.get((cid, dia))
        # app/core/feriados.py:124–167; app/escala/models.py:1682–1712
        # app/escala/utils.py:2284–2325,2340–2345; app/colaboradores/models.py:219–231,962–965
        pprint({
            "colaborador_id": cid,
            "dia": dia.isoformat(),
            "vinculo_do_dia": vinculo.pk if vinculo is not None else None,
            "posto": (posto.pk, posto.nome) if posto is not None else None,
            "municipio": (municipio.codigo_ibge, municipio.nome, municipio.uf)
            if municipio is not None else None,
            "feriados_do_colab": sorted(d.isoformat() for d in feriados.intersection((dia,))),
            "celula": None if celula is None else {
                "id": celula.pk,
                "eh_trabalho": celula.trabalha,
                "previsto_min": minutos_previstos_do_dia(colab, dia, celulas=celulas),
                "marcos": CelulaDia.marcos_presentes((celula.dna or {}).get("marcos")),
            },
            "batidas_apuraveis": batidas_por_dia[dia],
        }, sort_dicts=False)

    escalas = carregar_vinculos(cid, inicio, fim, celulas)
    # app/ponto/services/fechamento.py:725–738,829–860
    batidas = list(batidas_apuraveis(
        colab, instante(inicio - UM_DIA, time.min), instante(fim + UM_DIA, time(23, 59, 59)),
    ))
    efeitos = efeitos_da_ausencia(colab, inicio, fim)
    previstas = set()

    # app/ponto/services/efeito_ausencia.py:28–65; app/escala/alimentacao.py:361–399
    def montar_motor(vinculo, fatia_ini, fatia_fim):
        nonlocal previstas
        previstas |= previstas_do_periodo(
            (vinculo,), fatia_ini, fatia_fim, celulas=celulas, folgas=None,
            suprimidas=efeitos["suprimidas"],
        )
        motor = get_motor_cct(
            colab, fatia_ini, tipo_escala=vinculo.tipo_escala, feriados=feriados,
            datas_justificadas=efeitos["justificadas"], datas_previstas_trabalho=previstas,
        )
        exige_memos(motor)
        motor.celulas_alimentadas = celulas
        motor.dias_com_ausencia_inteira = efeitos["dia_inteiro"]
        return motor

    ap = apurar_por_fatia(
        colab, inicio, fim, batidas, escalas, celulas, montar_motor, competencia=COMPETENCIA,
    )
    r = ap.resultado
    mapa = getattr(r, "dia_da_jornada", None)
    normais = [p for p in r.periodos if _dia_de(p, mapa) == ALVO]
    folgas = [p for p in r.periodos_ft if _dia_de(p, mapa) == ALVO]
    resultado_dia = ResultadoMes(periodos=normais, periodos_ft=folgas)

    # Dia da jornada e rubricas de FT. app/ponto/services/dia_pago.py:109–156
    # app/ponto/services/fechamento.py:1073–1092; app/ponto/calculador/alimentacao.py:353–396
    particao = particionar_ft(
        colab, r, ap.contexto_por_periodo_ft, {}, competencia=COMPETENCIA,
        contexto_por_dia=ap.contexto_por_dia,
    )
    rubricas = _rubricas_da_particao_ft(r, particao).get(ALVO, {})
    # As datas das ocorrências vêm do texto do motor. app/ponto/services/espelho.py:240–264
    ocorrencias = [
        msg for msg in r.anomalias
        if ALVO in datas_anomalia_janela((msg,), ALVO, ALVO, ANO)
    ]
    pprint({
        "colaborador_id": cid,
        "apuracao": ALVO.isoformat(),
        "competencia": "11/2026",
        "janela": (inicio.isoformat(), fim.isoformat()),
        "dia_coberto": ALVO in ap.dias_cobertos,
        "periodos": [mostrar_periodo(p) for p in normais],
        "periodos_ft": [mostrar_periodo(p) for p in folgas],
        "he100_h": rubricas.get("horas_extras_100", resultado_dia.horas_extra_100),
        "he100_feriado_h": rubricas.get("horas_extras_100_feriado", resultado_dia.horas_extra_100_feriado),
        "saida_antecipada_h": resultado_dia.horas_saida_antecipada,
        "ocorrencias": ocorrencias,
    }, sort_dicts=False)


# bin/gate_cobranca.sh:20–25; app/config/settings/base.py:93–96
with schema_context("juliani"), timezone.override(timezone.get_default_timezone()), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    colaboradores = Colaborador.objects.select_related("empresa").in_bulk(IDS)
    for cid in IDS:
        if cid in colaboradores:
            sondar(colaboradores[cid])
        else:
            pprint({"colaborador_id": cid, "cadastro": "ausente"})
```

## 03/12 07:07 · sessao 64cd09029f24 · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: escritor [nao verificado] 02/12/2026 às 12h e 03/12/2026 às 05h (UTC−03) | proximo: investigar | onde: linhas HORA e RECENTE da saída raspada

| Competência | Linhas tocadas no universo do hash | Último toque observado, hora local |
|---|---:|---|
| 09/2026 | 1 de 463 | ID 4397, 03/12 às 05:59:25.526677. Saída `COMP 09/2026` e `RECENTE id=4397`. |
| 10/2026 | 2 de 533 | ID 5136, 02/12 às 12:07:47.722971. ID 5053, 03/12 às 05:59:25.526677. Saída `COMP 10/2026` e `RECENTE ids=5136,5053`. |

- **02/12 às 12h:** no ID 5136, `previsto_em` e `derivado_em` ficaram a menos de 2 ms de `atualizado_em`. O padrão é compatível com recálculo canônico. Escritor, autor e origem efetivos: [nao verificado]. Saída `RECENTE id=5136`; `app/ponto/services/fechamento.py:1207,1244-1245,1261-1262,1289-1290`.
- **03/12 às 05h:** os IDs 4397 e 5053 têm o mesmo `atualizado_em`. Ambos têm `previsto_em` nulo. O `derivado_em` está nulo no 4397 e é de 25/11 no 5053. O código permite avançar `atualizado_em` ao invalidar o previsto. Atribuição a um mesmo escritor, a recálculo, fechamento, deploy ou escrita fora do escritor: [nao verificado]. Saída `RECENTE ids=4397,5053`; `app/ponto/services/fechamento.py:1752-1758`.

O corte começa à meia-noite de 02/12. A posição do toque das 12:07 em relação à emissão do recibo e o delta contra o recibo estão [nao verificado]. O próximo passo é investigar a origem dos toques e conferir o delta antes de decidir por `SO_FOTO` e recibo novo. Saída `RESUMO` e `RECENTE ids=4397,5053,5136`.

## 03/12 07:06 · sessao ed84b5b04174 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO — Para a empresa 2, a sonda conta os toques por hora local e mostra até 10 linhas recentes por competência, com autor e valores do ato quando a trilha os registra. `ta_apply_v8.py:723-727` (anexo), `app/ponto/models.py:457-482`, `app/core/models.py:295-307`. O carimbo do recibo deve ser informado em `RECIBO_EM`. A execução em PROD e o delta por linha contra o recibo estão [nao verificado].

```python
# Em manage.py shell, defina RECIBO_EM no ambiente com a data ISO ou
# o instante ISO 8601 com offset do recibo. O valor real é [nao verificado].
import json
import os
import re
from collections import Counter, defaultdict
from datetime import datetime

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django_tenants.utils import schema_context

from core.models import LogAuditoria
from ponto.models import FechamentoMensal, PeriodoFechado

NV = "[nao verificado]"
FUSO = timezone.get_default_timezone()  # app/config/settings/base.py:94-96
FONTE_TOQUE = "app/ponto/models.py:457-482"


def emitir(tag, **dados):
    print(tag, json.dumps(dados, ensure_ascii=False, sort_keys=True), flush=True)


def local(instante):
    return timezone.localtime(instante, FUSO).isoformat() if instante else None


def autor(usuario_id, ator=None):
    # app/core/observ.py:22-32,112-127
    trilha = {}
    if usuario_id is not None:
        trilha["usuario_id"] = usuario_id
    if ator and re.fullmatch(r"sistema:[a-zA-Z0-9_-]+", ator):
        trilha["ator"] = ator
    return trilha or NV


def trilhas_da_competencia(emp, mes, corte, por_id, por_colab, registrar):
    comp = f"{mes:02d}/2026"
    # app/ponto/views.py:1453-1459,1484-1486; app/ponto/portas/regen_exportada.py:204-214
    # app/folha/views.py:257-264; app/core/models.py:295-307
    alvos = (
        Q(acao="reabrir_fech_colab", objeto_id__in=por_id)
        | Q(acao="regen_em_exportada", objeto_id__in=por_colab,
            descricao__startswith=f"REGEN-EM-EXPORTADA competencia {comp},")
        | Q(acao="reavaliar_vazios", objeto_id=0,
            descricao__startswith=f"Reavaliacao {comp} empresa {emp}:")
        | Q(acao="aprovacao_por_geracao", objeto_id=0,
            descricao__startswith=f"Competencia {comp} empresa {emp}:")
    )
    logs = LogAuditoria.objects.filter(
        alvos, modelo="FechamentoMensal", criado_em__gte=corte,
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "objeto_id", "usuario_id", "ator", "criado_em", "descricao", "valor_depois",
    )
    for log in logs:
        acao = log["acao"]
        dados = dict(ato=acao, quando=local(log["criado_em"]), log_id=log["pk"],
                     autor_do_ato=autor(log["usuario_id"], log["ator"]))
        if acao == "regen_em_exportada":
            # A trilha guarda os campos numéricos do ato, com Decimal em float.
            # app/ponto/portas/regen_exportada.py:77-84,194-215,228-250
            # app/ponto/management/commands/aplicar_09_corte_b.py:71-78
            depois = log["valor_depois"]
            delta = NV
            if isinstance(depois, dict):
                valores = depois.get("campos")
                mudaram = depois.get("campos_que_mudaram")
                if isinstance(valores, dict) and isinstance(mudaram, list):
                    delta = {campo: valores[campo] for campo in mudaram
                             if isinstance(campo, str) and campo in valores
                             and (valores[campo] is None or type(valores[campo]) in (int, float))}
            registrar(por_colab[log["objeto_id"]], fonte="app/ponto/portas/regen_exportada.py:204-214",
                      delta_do_ato=delta, **dados)
        elif acao == "reabrir_fech_colab":
            registrar(por_id[log["objeto_id"]], fonte="app/ponto/views.py:1479-1486",
                      delta_do_ato={"status": "aberto"}, **dados)
        elif acao == "reavaliar_vazios":
            pks = re.search(r"\(pks ([0-9,]+)(\.\.\.)?\)\.$", log["descricao"])
            fonte = "app/ponto/views.py:1453-1459"
            ids = [int(pk) for pk in pks[1].split(",")] if pks else []
            emitir("TRILHA_COMP", comp=comp, fonte=fonte,
                   lista_pks_truncada=bool(pks[2]) if pks else NV, **dados)
            for pk in ids:
                if pk in por_id:
                    registrar(por_id[pk], fonte=fonte, vinculo="pk_listado_no_lote",
                              valores_do_ato={"status": "aberto"}, **dados)
        else:
            emitir("TRILHA_COMP", comp=comp, fonte="app/folha/views.py:254-264", **dados)

    # Autor da reabertura da competência. PKs afetados individualmente [nao verificado].
    # app/ponto/models.py:923-952; app/ponto/services/fechamento.py:1559-1579
    periodos = PeriodoFechado.objects.filter(
        empresa_id=emp, mes=mes, ano=2026, reaberto_em__gte=corte,
    ).order_by("pk").values("pk", "reaberto_em", "reaberto_por_id")
    for periodo in periodos:
        emitir("TRILHA_COMP", comp=comp, ato="reabrir_periodo", periodo_id=periodo["pk"],
               quando=local(periodo["reaberto_em"]), autor_do_ato=autor(periodo["reaberto_por_id"]),
               fonte="app/ponto/services/fechamento.py:1559-1579")


def sondar_competencia(emp, mes, corte):
    comp = f"{mes:02d}/2026"
    # Queryset literal de ta_apply_v8.py:723-727 (numeração citada no anexo sonda.py).
    qs = FechamentoMensal.objects.filter(
        colaborador__empresa_id=emp, mes=mes, ano=2026,
    )
    linhas = list(qs.order_by("-atualizado_em", "-pk").values(
        "pk", "colaborador_id", "atualizado_em", "criado_em", "previsto_em",
        "derivado_em", "aprovado_em", "aprovado_por_id",
    ))
    tocadas = [linha for linha in linhas if linha["atualizado_em"] >= corte]
    horas = Counter(
        timezone.localtime(linha["atualizado_em"], FUSO)
        .replace(minute=0, second=0, microsecond=0).isoformat()
        for linha in tocadas
    )
    emitir("COMP", comp=comp, universo_hash=len(linhas), linhas_com_toque=len(tocadas),
           fontes=["ta_apply_v8.py:723-727 (anexo)", FONTE_TOQUE])
    for hora, total in sorted(horas.items()):
        emitir("HORA", comp=comp, hora_local=hora, linhas=total, fonte=FONTE_TOQUE)

    trilhas = defaultdict(list)

    def registrar(linha, **dados):
        trilhas[linha["pk"]].append(dados)
        emitir("TRILHA_LINHA", comp=comp, id=linha["pk"], colaborador_id=linha["colaborador_id"], **dados)

    trilhas_da_competencia(
        emp, mes, corte, {linha["pk"]: linha for linha in linhas},
        {linha["colaborador_id"]: linha for linha in linhas}, registrar,
    )
    # O carimbo persistido identifica o ato de aprovação.
    # app/ponto/models.py:474-478; app/ponto/services/fechamento.py:1445-1463
    for linha in linhas:
        aprovado_em = linha["aprovado_em"]
        if aprovado_em is not None and aprovado_em >= corte:
            registrar(linha, ato="aprovacao_carimbada", quando=local(aprovado_em),
                      autor_do_ato=autor(linha["aprovado_por_id"]),
                      valores_do_ato={"status": "aprovado"},
                      fonte="app/ponto/services/fechamento.py:1445-1463")

    for linha in tocadas[:10]:
        # O recibo guarda hashes agregados. Delta contra o recibo [nao verificado].
        # ta_apply_v8.py:385-392,723-727 (anexo).
        emitir("RECENTE", comp=comp, id=linha["pk"], colaborador_id=linha["colaborador_id"],
               atualizado_em=local(linha["atualizado_em"]),
               carimbos_atuais={campo: local(linha[campo])
                                for campo in ("criado_em", "previsto_em", "derivado_em")},
               trilhas=sorted(trilhas[linha["pk"]], key=lambda ato: ato["quando"], reverse=True) or NV,
               autor_do_toque=NV, delta_contra_recibo=NV, fonte=FONTE_TOQUE)


def sondar():
    bruto = os.environ.get("RECIBO_EM")
    if not bruto:
        emitir("RESUMO", recibo_em=NV, entrada="Defina RECIBO_EM com a data ou o instante do recibo.")
        return
    corte = datetime.fromisoformat(bruto)
    so_data = re.fullmatch(r"\d{4}-\d{2}-\d{2}", bruto) is not None
    if so_data:
        corte = timezone.make_aware(corte, FUSO)
    elif timezone.is_naive(corte):
        raise ValueError("Informe RECIBO_EM com offset ou use somente a data ISO.")

    # bin/sonda_leitura.sh:38-46,93-97; app/chamados/tests/cef_c3_sonda.py:17-22
    if connection.vendor != "postgresql" or connection.settings_dict["HOST"] != "saas_db":
        raise RuntimeError("A sonda exige PostgreSQL no host saas_db.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige transação própria de leitura.")

    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("saas_hasner", "juliani"):
                raise RuntimeError("A sonda exige o banco saas_hasner e o schema juliani.")

        # Recalcular, restaurar e invalidar podem carimbar a mesma coluna.
        # app/ponto/services/fechamento.py:1238-1262,1517-1522,1752-1758,1797-1804
        emitir("RESUMO", empresa_id=2, competencias=["09/2026", "10/2026"],
               desde=local(corte), precisao_corte="data_local" if so_data else "instante",
               campo="atualizado_em", escritor_sem_trilha=NV, recalculo_folha_ou_origem=NV,
               fonte=FONTE_TOQUE)
        for emp, mes in ((2, 9), (2, 10)):
            sondar_competencia(emp, mes, corte)


sondar()
```

_9785 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
