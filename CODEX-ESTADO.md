# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 22:06** · publicado em **02/12/2026 22:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 22:06 · sessao c4a1509181b4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A r8 está na cópia, sobre `58ebf7de`. O S143 registra a `VALIDACAO` no instante do corte e preserva `validada_em` e `validada_por` quando a validação posterior segue vigente. Se a coluna já diverge do ato vigente, o carimbo recusa antes de gravar. O `DecisaoPergunta.registrar` continua executando o save e o insert sob a mesma trava. [chamados/models.py:3523](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3523) [chamados/models.py:4918](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4918)

| Causa | Sítio | Cura | Prova |
|---|---|---|---|
| O selo exigia que cada `VALIDACAO` tivesse o instante da coluna. A r7 também aceitava o lote com coluna vazia e validação posterior vigente. | `PerguntaDisputa.carimbar` e selo F5 | Reduz o lote por `(ato_em, ordem, pk)` e confere o valor que ficará gravado, inclusive `None`. O selo conserva a verificação do save pareado para a validação direta. | Na r7 e sem a guarda, o selo AST acusa `carimbar`, e o caso da coluna vazia retorna `(1, None)` em vez de `(0, 'par_ato_coluna')`. [chamados/models.py:4660](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4660) [chamados/tests/test_e4c_f5_volta3_selos.py:52](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:52) [chamados/tests/test_os6_relogio_memoria.py:148](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:148) |
| O selo precisava detectar uma divergência mesmo com o ato histórico efetivamente inserido. | S143, imediatamente antes de `registrar` | A prova executa o `registrar` real em memória e compara as linhas inseridas e a coluna persistida pelo dublê. | O mutante acrescenta `validada_em = quando` e inclui a coluna no save depois da guarda. O selo AST fica vermelho. Na execução, a coluna grava `01:00 UTC` quando o vigente pede `01:01 UTC` ou `None`. O mutante antigo `v_ato_sem_coluna` continua acusando `_carimbar_validacao`. [chamados/tests/test_e4c_f5_volta3_selos.py:76](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:76) [chamados/tests/test_os6_relogio_memoria.py:155](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:155) |
| O `partial` da r7 escondia a origem da chamada do AST. Os dois ramos anteriores já convergiam para o mesmo `p.save` em `salvar_costura`. | `reapontar_resolvedora` | Uma chamada direta a `salvar_costura(..., **corte)` reúne os dois ramos na origem. | A catraca vê duas referências na r7. O mutante `escritor = salvar_costura` seguido de `escritor(...)` dá `0 != 1` chamadas diretas. O mutante antigo de `bulk_update(data_evento)` continua detectado. [chamados/services/fio.py:983](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:983) [chamados/services/fio.py:1151](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:1151) [chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366) |

### RED-CERTO local

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_os6_relogio_memoria \
  chamados.tests.test_raiz_disputa_costura \
  chamados.tests.test_e4_c20.Contrato20Test.test_reapontamento_acorda_origem_depois_do_save \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente

PYTHONDONTWRITEBYTECODE=1 F5_VOLTA3_MUTANTE=s143_coluna_diverge_do_vigente \
  python3 -m unittest \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente
```

O primeiro comando deu `Ran 21 tests / OK`. O segundo deu `Ran 1 test / FAILED (failures=2)`, pelas duas divergências de coluna. [chamados/tests/test_os6_relogio_memoria.py:168](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:168)

Na execução dos selos por AST e `unittest`, com fonte sobreposta em memória via `PYTHONDONTWRITEBYTECODE=1 python3 - <modo>`, `cura` deu `27 OK`, `r7` e `sem_guarda` deram três falhas cada, e `s143_coluna_diverge_do_vigente` deu três falhas em dois testes. `sem_texto_no_corte`, que força `self.resposta_colab`, derrubou os três cenários existentes do S143 por gravar o texto posterior ou inserir uma validação sem resposta no corte. [chamados/tests/test_e4c_f5_volta3_selos.py:96](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:96) [chamados/tests/test_os6_relogio_memoria.py:313](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:313) [nao verificado]

**Arquivos tocados**

- `chamados/models.py:3534`
- `chamados/services/fio.py:1151`
- `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366`
- `chamados/tests/test_e4c_f5_volta3_selos.py:13`
- `chamados/tests/test_os6_relogio_memoria.py:56`

**Recorte da sessão**, a partir de `app/`. [bin/suite.sh:25](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/bin/suite.sh:25) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir "$PWD/.." --only "chamados ponto core"
```

O recorte completo está **[nao verificado]**. O `manage.py` local parou no import de `django.core`. Uma rodada ampliada em memória encontrou dois erros de import, ambos reproduzidos com o fonte da r7. A checagem da Raia 1 encontrou os pousos da F5-INSTANTE e da F8 na ancestralidade da cópia. O estado atual de outras raias está **[nao verificado]**. A certificação segue com o Code e o opus. [app/manage.py:11](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/manage.py:11) [chamados/tests/test_e4b_c4_tranca_memoria.py:145](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4b_c4_tranca_memoria.py:145) [chamados/tests/test_e4_c20.py:93](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4_c20.py:93) [CLAUDE.md:324](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:324) [CLAUDE.md:388](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:388)

## 02/12 22:04 · sessao 917c0af1ab15 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
# Histórico da v6 | Pontos alterados em relação ao anexo ta_apply_v5.py:
# - Imports, saída de encerramento e JSONL de atos (ta_apply_v5.py:182,
#   ta_apply_v5.py:323). O primeiro APPLY cria o JSONL ao lado da foto
#   existente. SOMBRA_REAL usa o mesmo caminho a partir da sua própria foto.
# - Recibo e desfecho do ato antes da saída unitária (ta_apply_v5.py:811,
#   ta_apply_v5.py:848, ta_apply_v5.py:857, ta_apply_v5.py:875). O recibo
#   da INTENCAO inclui as preimagens, pós-imagens e IDs em recibo["mudancas"]
#   e os IDs do chamado e seus alvos em recibo["dp"].
# - Guarda do pós-check e rc de SystemExit (ta_apply_v5.py:899,
#   ta_apply_v5.py:934, ta_apply_v5.py:944).
# - Leitura antecipada do histórico e conclusão do lote (ta_apply_v5.py:905,
#   ta_apply_v5.py:927, ta_apply_v5.py:933, ta_apply_v5.py:948).
#   Um prefixo confirmado entra em ja_commitados_antes. Uma intenção sem
#   desfecho entra em commit_indeterminado. A reentrada mantém a validação [nao verificado]
#   original da foto e veta novo APPLY com atos anteriores. Em SO_FOTO,
#   pendentes é vazio porque o modo termina na gravação da foto.
# - Identidade byte a byte do anexo com o SHA-256 informado e execução
#   integral da v7 em Django, sombra ou PROD [nao verificado].
"""
TURNO-ABERTO-CLASSE — apply_v7 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import contextmanager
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
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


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
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    with os.fdopen(fd, "a+b") as atos:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        # A escrita direta evita que o fechamento repita uma escrita falha.
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        atos.flush()
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            os.ftruncate(fd, inicio)
            os.fsync(fd)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = pk
            incertos.append(pk)
        else:
            exigir(estado in ("COMMITADO", "INDETERMINADO", "ABORTADO") and pk == em_aberto, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado == "COMMITADO": [nao verificado]
                ja_commitados_antes.append(pk)
            if estado in ("COMMITADO", "ABORTADO"): [nao verificado]
                incertos.remove(pk)
            em_aberto = None


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
      

[truncado em 20000 de 50029 caracteres]

## 02/12 22:01 · sessao 955090aade09 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

## 1. BLOQUEIA → decisão do v4 → sítio

O v4 aplica as cinco respostas do aval `ACORDA-V3-LEI-0212-2150`. A construção fica condicionada aos pousos de ENXUTO e B3-SOLTA. A cópia registra o pouso de ENXUTO e a reprovação da árvore de merge de B3-SOLTA. O pouso posterior de B3-SOLTA é [nao verificado]. `app/docs/PROMPTS.md:3364` · `app/docs/RELATO.md:3–8`

| BLOQUEIA | Decisão de desenho | Sítio na cópia |
|---|---|---|
| **1. Despertar e retomada** | A primeira **DECISÃO PENDENTE** abre a borda. O script grava a decisão com ID estável antes de sinalizar. Um consumidor por sessão se inscreve no evento **antes** de ler o registro, cobrindo a publicação durante o armamento. O handler `asyncRewake`, armado pela admissão ou retomada explícita, agrupa IDs e entrega o aviso. A sessão confirma por ID depois de registrar o encaminhamento. Timeout, entrega incerta e fechamento preservam os IDs sem confirmação. Na retomada, a sessão reconcilia esses IDs antes de rearmar. `OCIOSA` e `PARADA` passam a consulta sob demanda. No mesmo pouso, alinhar RAIAS 3, a ficha ACORDA, `ESPERA_UNICA`, os recados e os selos. Preservar a recusa de polling e a coleta de recibo da pista. | `bin/disjuntor.py:2144–2151,2373–2413` · `.claude/settings.json:3–13,34–73` · `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` · `app/docs/RELATO.md:66` |
| **2. Identidade e recuperação** | O script é o único escritor do estado do piloto. Antes de lançar, reserva `obra + volta + etapa + ID de execução`, com base, cópia, insumos e caminhos exclusivos. O produtor vincula a esse ID o início efetivo e o recibo terminal. Para o construtor, reconciliar ID da chamada, retorno, `CODEX_RESULTADO`, inventário aceito e soltura das leases. Para o verificador, conferir término, papel, hash de entrada e SHA da resposta. Para a pista, conferir ID do job, SHA, recibo e log. Registrar o consumo uma vez sob a trava da obra. Após queda, execução viva se aguarda, execução terminal se reconcilia e reserva comprovadamente sem execução pode ser retomada na mesma volta. Estado ambíguo conserva a reserva e impede relance, inclusive se a pista puder ter aceitado o pedido. O `.rc` mais recente e `HH:MM` servem à consulta. | `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:659–668,715–744,1070–1085` · `bin/codex_admissao.py:301–307` · `bin/suite.sh:446–498` |
| **3. Árvore e selos de host** | Depois do fecho do construtor e do inventário, congelar uma candidata **commitada**, com SHA e árvore completos e checkout limpo. Usar esse mesmo SHA no recorte, no wrapper verificador e na inteira pré-Opus. Calcular os labels de `base..SHA` no `app/` e executar a porta da volta intermediária a partir da própria candidata, com ruff, selo do disjuntor e selos de host dos sítios protegidos tocados, inclusive `bin/` e `.claude/`. Cada prova registra árvore, comando, resultado e, na pista, job e recibo. Mudança de árvore invalida as provas de prontidão. `ROTA VM`, recibo incompleto ou SHA divergente deixam a candidata pendente. A árvore de pouso passa pela certificação vigente e pelo `APROVA-DIFF` guardado do diff que efetivamente pousa. | `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/volta_intermediaria.sh:12–34` · `bin/suite.sh:195–216,418–439,446–507` · `bin/codex_pergunta.sh:768–785` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455` |
| **4. Porta da chamada direta** | Extrair para o disjuntor uma entrada comum usada pelo `PreToolUse` e pelo wrapper nas chamadas internas do piloto. Julgar o papel, a obra, a volta e os anexos **efetivos**, mantendo a varredura B3 no verificador e a recusa com trilha de `ANEXO-ENXUTO`. Vincular a varredura ao transcript confiável da sessão ou à reconciliação comprovada de seus finais. Contexto exigido ilegível fica pendente. B3 armado continua permitindo a volta Codex verificador e produz seu efeito na porta de merge. O censo do construtor continua no wrapper, antes da vaga, com a pergunta e os anexos reais. | `bin/disjuntor.py:844–858,1084–1090,1721–1760,2434–2469` · `bin/codex_pergunta.sh:579–584` |
| **5. RED, triagem e aprovação** | **O script aceita somente o RED mecânico:** base cai pela asserção esperada, candidata passa e mutante que retira só a regra cai pela mesma asserção. Falha de preparo ou prova incompleta deixa a etapa pendente. O script pode colher e validar a identidade de um laudo. Cura, descarte e escalada baseados nele exigem conferência do Code no arquivo:linha e triagem pelo rito de **CODEX 4 e 5(b)**. Até receber essa entrada, o script conserva o laudo e publica a decisão de triagem se necessária. Descarte ganha motivo e segue ao Opus ou à lista do que falta, conforme o rito. Seguem a aprovação do Opus verificador do RED, o Opus final quando exigido e a conferência da sessão em `CANDIDATA PRONTA`, MÃO ÚNICA e lei. | `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` · `bin/disjuntor.py:879–923,2975–2978` |
| **6. Contagens e destinatários** | **Segunda reprovação procedente da mesma classe → Ronald. Três voltas sem repetição → sessão.** Classe vem da triagem conferida e é identificada pela regra e pelo predicado da falha. Contar uma ocorrência por classe por execução distinta, após oportunidade de cura. Debitar uma volta no primeiro lançamento efetivo daquela volta, inicial incluída. Contenção anterior à execução preserva a vez. Continuação autorizada conserva o histórico. As bordas **somam-se** ao B3, que arma na primeira reprovação final ou na terceira chamada Codex verificador triada procedente, bloqueia merge de MÃO ÚNICA e avisa em MÃO DUPLA. O piloto conserva a porta vigente de liberação do B3. Seguem também **CODEX 5(d)**, mais de três voltas Codex quando o PRINCÍPIO exige Opus, e **L-126**, construtor Opus com postmortem na segunda reprovação final quando aplicável. Seguem os encaminhamentos vigentes de achado menor e falha de desenho. | `app/docs/PROMPTS.md:3364` · `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–53` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `app/docs/LEIS.md:147` |
| **7. Vaga de outro produtor** | O observador do piloto roda fora da sessão e acompanha as **leases do repositório**, inclusive as de produtores alheios ao piloto. A espera bloqueante pela soltura do flock fornece um evento mesmo sem `fechou`. A sondagem solta o descritor antes de disputar a meta, e a foto sob a meta reconfere inodes, capacidade e a gêmea legada. Se houver vaga efetiva e obra apta na ORDEM VIVA, com dossiê e pré-requisito pousado, publicar uma decisão por borda de disponibilidade, deduplicada no registro. Revalidar a vaga na admissão. **Publicar a decisão não é `PUXADA`. Com a sessão disponível, ela puxa a obra apta NA HORA e registra `PUXADA <obra> -> vaga k`.** Com a sessão fechada, a decisão fica gravada para a retomada. O script encadeia só dentro da obra já admitida. | `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,186–215,224–279,301–307` · `bin/rc_sem_colher.py:260–269,303–336` · `.claude/skills/fila-e-dossie/SKILL.md:15–26` |
| **8. Pausa do piloto** | Ronald publica pausa própria do piloto, com dono, motivo e saída, usando o formato de `pausar.sh`. Pausa e autorização de início se ordenam pela mesma trava do piloto. Revalidar a geração na admissão e no último ponto de lançamento do construtor, RED, verificador, selos e suite, inclusive após espera por slot e antes do `GO` ou do envio à pista. Quem já cruzou a borda de lançamento termina e tem o recibo colhido, sem abrir etapa seguinte. Cancelamento fica no rito de volta superada, com identidade e trilha. Ao soltar, reconciliar antes de voltar a lançar. A pausa global de construtores mantém sua porta própria. | `bin/pausar.sh:17–30,39–74` · `bin/codex_pergunta.sh:534–552,938–989` · `bin/suite.sh:443–453` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` |

## 2. As cinco linhas do CONTRATO-DE-INSTRUMENTO

1. **CONTRATO-DE-INSTRUMENTO — Quem chama.** A sessão admite e registra a `PUXADA` da obra apta da ORDEM VIVA na hora. O script encadeia etapas só dentro dessa admissão. O Codex constrói pelo wrapper no escopo permitido. A lista fechada é do Opus. `.claude/skills/fila-e-dossie/SKILL.md:15–27` · `CLAUDE.md:219–229` · `bin/codex_pergunta.sh:278–288`
2. **CONTRATO-DE-INSTRUMENTO — Quem espera.** O script espera os produtores e valida seus recibos. A sessão acorda pela primeira decisão pendente, confirma o ID e recupera pendências gravadas ao retomar. O script aceita o RED mecânico. O Code confere laudo usado em decisão, candidata pronta, MÃO ÚNICA e lei. Seguem o Opus verificador do RED e o Opus final. `app/docs/RELATO.md:66` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48`
3. **CONTRATO-DE-INSTRUMENTO — Falha e limite.** Segunda procedente da mesma classe vai ao Ronald. Três voltas sem repetição vão à sessão. Valem também B3, CODEX 5(d) e L-126. Aplicam-se os prazos e motivos das portas. Timeout ou prova ausente, incompleta ou divergente exige reconciliação antes de avançar ou relançar. `app/docs/PROMPTS.md:3364` · `bin/codex_pergunta.sh:132–143,447–460` · `bin/disjuntor.py:1000–1049` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/LEIS.md:147`
4. **CONTRATO-DE-INSTRUMENTO — Como se mede.** Por obra, registrar voltas, turnos por decisão, perdas, duplicatas e turnos por `.rc` intermediário. Medir separadamente publicação até confirmação e vaga efetivamente livre com obra apta até `PUXADA`, distinguindo sessão disponível e fechada. Esperado no piloto: zero perda, duplicata ou turno por `.rc` e puxada na hora com sessão disponível. `app/docs/PISTA.md:174–179` · `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364`
5. **CONTRATO-DE-INSTRUMENTO — Quem desliga.** Ronald pausa o piloto com dono, motivo e condição de saída e decide a reversão do pouso próprio se houver perda, duplicata ou turno indevido. A pausa fecha admissões e lançamentos, preserva a coleta em voo e exige reconciliação antes de religar. `bin/pausar.sh:8–20,55–74` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` · `app/docs/PISTA.md:174–179`

## 3. Arquivos previstos para a construção

- **Opus, lista fechada.** `bin/disjuntor.py`, `bin/codex_pergunta.sh`, `bin/codex_admissao.py`, `bin/hook_stop_fila1.py`, `.claude/settings.json`, `CLAUDE.md` e `.claude/skills/codex-e-agentes/SKILL.md`. Selos acoplados: `bin/tests/test_agente_no_modelo.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_disjuntor.sh`, `bin/tests/test_codex_pergunta.sh`, `bin/tests/test_codex_n_vagas.sh`, `bin/tests/test_volta_intermediaria_rc.sh` e `bin/tests/test_suite_rota_pista.sh`. O juiz classifica o selo pelo texto da base **ou** da candidata. `CLAUDE.md:219–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–36` · `bin/codex_pergunta.sh:278–288`
- **Codex construtor, via wrapper.** `bin/acorda.py` é o nome proposto para o executor, registro e consumidor do piloto. `bin/rc_sem_colher.py` fica com a consulta, `bin/pausar.sh` recebe a pausa do piloto, e `bin/volta_intermediaria.sh` e `bin/suite.sh` recebem a amarração da prova e da autorização de lançamento. `CLAUDE.md:223–229` · `bin/rc_sem_colher.py:424–467` · `bin/pausar.sh:55–74` · `bin/volta_intermediaria.sh:19–34` · `bin/suite.sh:418–453`
- **Registros da sessão no mesmo pouso.** `app/docs/BACKLOG.md` recebe o corte da ficha ACORDA. `app/docs/RELATO.md` recebe as cinco linhas revisadas e a trilha do contrato. A sessão confere o v4 pelo rito de instrumento antes de construir. `app/docs/BACKLOG.md:2299` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

## 4. [nao verificado] e como medir antes de construir

- **Base e pré-requisito.** A identidade Git exata da cópia e o pouso posterior de B3-SOLTA são [nao verificado]. Conferir no repositório autorizado o commit-base após os dois pousos, o recibo do merge de B3-SOLTA e os sítios vigentes. A cópia já mostra RAIAS 3 em `CLAUDE.md:198–212` e CODEX 1 na skill. `app/docs/RELATO.md:3–8` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:16–28`
- **Despertar nativo.** Versão instalada, settings efetivos, filtro do hook, teto de despertares e rearme após timeout são [nao verificado]. Ensaiar o mecanismo nativo em sessão descartável, com sinal antes, durante e depois do armamento, vários IDs, timeout em sessão ociosa, fechamento antes da confirmação e retomada. Medir o turno efetivo por ID. A retomada cobre a persistência. A entrega durante a ociosidade após expiração depende de demonstrar rearme sem turno vazio. `.claude/settings.json:3–73` · `app/docs/RELATO.md:66`
- **Vida do produtor, soltura e corte c12.** Sobrevivência fora da sessão, sinal geral de soltura e units c12 ativas são [nao verificado]. Inventariar os chamadores vivos e, em ensaio isolado, observar produtor externo, EOF normal, morte sem `fechou`, descendente ainda com o flock, gêmea legada e disputa pela vaga. Medir `fechou → flock livre → decisão → PUXADA` e provar que o observador não segura a vaga. Se houver despachante c12 instalado, identificar sua desativação e reconciliar o voo legado no mesmo corte. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:224–279,301–307` · `app/docs/RELATO.md:59–75`
- **Linha de base e provas do piloto.** A série de tempos, perdas e duplicatas é [nao verificado]. Antes do patch, levantar os tempos com a trilha existente e reproduzir os controles das portas atuais em cópia isolada. Os selos do v4 devem cobrir queda entre reserva, lançamento e recibo, pausa antes do `GO`, laudo sem triagem, `ROTA VM`, árvore divergente e alteração só em arquivo protegido. O controle do Stop exige trilha de caminho limpo, pois `rc 0` e stdout vazio também cabem na falha aberta. `app/docs/PISTA.md:174–179` · `bin/volta_intermediaria.sh:19–46` · `bin/suite.sh:446–507` · `bin/hook_stop_fila1.py:1676–1710,1817–1820`

## 02/12 21:57 · sessao 798807cc088a · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

## P1. Onde o desenho falha contra o código atual

1. **BLOQUEIA — Despertar e retomada.** O v3 exige que a primeira decisão pendente acorde a sessão, inclusive se for publicada durante o armamento. Hoje a espera tira uma foto inicial, faz `find` de qualquer `*.rc` por `ctime` a cada 5 s por até 300 s e termina com o status do juiz inicial, inclusive após timeout. Os settings da cópia registram um Stop síncrono e `SessionStart` só para `compact` e `clear`. Faltam a borda por ID de decisão, a confirmação de consumo e o caminho de recuperação após timeout ou fechamento. A entrega pelo `asyncRewake` na instalação é [nao verificado]. `bin/disjuntor.py:2144–2151` · `.claude/settings.json:3–13,34–73` · `app/docs/RELATO.md:66`

2. **BLOQUEIA — Identidade da execução e recuperação.** O v3 supõe que pode retomar pela chave obra + volta + etapa + execução. `rc_sem_colher.py` escolhe o `.rc` mais novo por obra e usa caminho e `HH:MM` para conferir a marca no RELATO. O wrapper emite `.rc` próprio só para o construtor, quando chegou ao caminho elegível do trap, e `.id` no sucesso com SHA **da resposta**. O `.rc` sai antes do fechamento do pipe do titular e do `CODEX_RESULTADO`. Nenhum desses sinais sozinho comprova a execução, a árvore candidata e a soltura da vaga que o v3 precisa reconciliar antes de relançar. `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:715–744,1070–1085`

3. **BLOQUEIA — Árvore provada e selos de host.** O v3 exige recorte, laudo e inteira da mesma candidata. `--volta` calcula labels pelo diff de `app/` até o `HEAD`, enquanto a pista pode testar uma foto do `app/` sujo sobre esse `HEAD`, deixando de fora alterações não commitadas em `bin/` e `.claude/`. O verificador do wrapper lê o commit passado por hash. Além disso, chamar `suite.sh` diretamente pula o ruff e o selo do disjuntor que a porta da volta intermediária chama à parte. Uma suite verde pode, portanto, deixar de provar o delta protegido da própria ACORDA. A inteira da candidata também precisa permanecer distinta da certificação da árvore de pouso e do `APROVA-DIFF` guardado. `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/suite.sh:195–216,418–439,453–498` · `bin/codex_pergunta.sh:768–785` · `bin/volta_intermediaria.sh:19–34` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455`

4. **BLOQUEIA — Porta da chamada direta.** O v3 supõe que chamar o wrapper por dentro do script conserva as mesmas guardas. O censo do construtor de fato roda dentro do wrapper. Já a varredura B3 da chamada de verificador e a guarda `ANEXO-ENXUTO` rodam no `PreToolUse`, que examina o texto do Bash apresentado pela sessão. Uma chamada interna ao wrapper precisa ter um caminho explícito para essas guardas. `bin/codex_pergunta.sh:579–584` · `bin/disjuntor.py:1744–1760,2434–2447,2457–2469`

5. **BLOQUEIA — RED mecânico, triagem e aprovação.** O desenho deixa um laudo intermediário disparar cura ou escalada automática. A triagem atual confere papel, sidecar e SHA da resposta e recebe `procedente` ou `descartado` do chamador. Ela não valida o achado nem conhece sua classe. O aval delega o RED mecânico e preserva o Opus verificador. Usar afirmações intermediárias do Codex para decidir uma cura exige resolver também a conferência do Code prevista em CODEX 4 e 5(b). `bin/disjuntor.py:879–923,2975–2978` · `.claude/skills/codex-e-agentes/SKILL.md:21–23` · `.claude/skills/cura-e-selos/SKILL.md:35–46` · `app/docs/PROMPTS.md:3364`

6. **BLOQUEIA — Três contagens com efeitos diferentes.** O v3 conta duas reprovações procedentes da mesma classe e três voltas automáticas totais. O B3 arma na primeira reprovação final ou na terceira chamada Codex verificador triada como procedente, quaisquer que sejam as classes. Ele trava o merge de MÃO ÚNICA, com aviso em MÃO DUPLA. Já CODEX 5(d) escala **depois de mais de três** voltas quando o PRINCÍPIO exige Opus. A transição do v3 precisa publicar a decisão da sessão no teto sem apagar o B3, sem liberar merge por conta própria e sem tornar 5(d) inalcançável numa continuação autorizada. `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/CORTES.md:628`

7. **BLOQUEIA — Vaga livre de outro produtor.** O término de um filho próprio não cobre a vaga que outro produtor soltou. No construtor Codex, `fechou` é gravado ainda com a lease presa. O titular solta no EOF, e a admissão reconfere os flocks. O v3 ainda precisa ligar essa soltura à prova de obra apta e à publicação única, inclusive enquanto a sessão estiver fechada. Um evento geral de vaga efetivamente livre e a sobrevivência do produtor à sessão fechada são [nao verificado]. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,260–279,301–307` · `.claude/skills/fila-e-dossie/SKILL.md:15–20`

8. **BLOQUEIA — Pausa do piloto.** `pausar.sh` grava dono, motivo e saída. A integração especial existente é a pausa de **todos os construtores Codex do repositório**, que o wrapper reconfere antes do `GO`. Ela não é a porta de admissão do piloto nem cobre RED, verificação e suite. O contrato do v3 precisa definir onde a pausa impede novas admissões e lançamentos e como preserva ou encerra o que já está em voo. `bin/pausar.sh:17–30,55–74` · `bin/codex_pergunta.sh:534–552,938–968`

- **MENOR — Ajustes no mapa do código.** O Stop usa `text=True` sem `errors='replace'` e converte erro de leitura em “checador não rodou”. A prova de `ESPERANDO` já é compartilhada com a consulta, com `memoriza=False`. Para o selo do Stop, `rc 0` e stdout vazio também cabem na falha aberta. Na suite, `ROTA VM` pode ocorrer antes do aceite ou após recusa sem execução. O v3 já manda conservar a candidata pendente nesse caso. Timer e service da c12 em produção [nao verificado]. `bin/hook_stop_fila1.py:143–153,896–906,1676–1710,1817–1820` · `bin/rc_sem_colher.py:322–336` · `bin/suite.sh:446–478,501–507`

## P2. Respostas do Ronald contra as regras vigentes

| Resposta | Confronto e efeito do aval |
|---|---|
| **1** | **Contraria com corte literal para o mesmo pouso.** RAIAS 3 manda acordar no primeiro `.rc` ou em cinco minutos, colher e despachar. A ficha exige despertar por ociosidade, prevê `OBRA PARADA` e veda instrumento novo. A resposta troca o gatilho por decisão e passa OCIOSA/PARADA a diagnóstico. O corte ainda precisa aparecer nos sítios vigentes e no selo que compara o texto com `ESPERA_UNICA`. `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` |
| **2** | **Corte literal de CODEX 1.** A skill ainda atribui à sessão conferir o motivo do RED e o mutante. A resposta delega o aceite mecânico e conserva o Opus verificador e o final. **Contraria sem corte explícito de CODEX 4 e 5(b)** se a restrição da conferência à candidata pronta, MÃO ÚNICA e lei for usada para deixar o script decidir, por laudo intermediário, uma cura ou escalada. Essas linhas ainda exigem conferir a evidência antes de usá-la na decisão. `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` |
| **3** | **Compatível.** A lista fechada continua com o Opus, incluindo o wrapper, o disjuntor, o Stop e os selos que os nomeiam. `CLAUDE.md:223–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–28` · `bin/codex_pergunta.sh:278–288` |
| **4** | **Corte literal para as duas novas bordas do piloto.** A segunda procedente da mesma classe vai ao Ronald, e três voltas sem repetição vão à sessão. A resposta preserva expressamente CODEX 5(d). O aval de 24/11 no CORTES confirma a segunda reprovação da mesma classe **para o NOTURNO**. A formulação geral atribuída a 24/11 está no anexo e sua fonte independente é [nao verificado]. Interpretar as duas bordas como substituição do B3, de 5(d) ou da passagem ao construtor Opus com postmortem após a segunda reprovação final da L-126, quando aplicável, contraria essas regras **sem corte**. `app/docs/CORTES.md:628–629,644` · `app/docs/LEIS.md:147` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `.claude/skills/cura-e-selos/SKILL.md:44–53` |
| **5** | **Compatível quanto à autoria da admissão.** A sessão continua admitindo e registrando a `PUXADA`. A resposta autoriza literalmente guardar a decisão para a retomada com a sessão fechada. Se publicar a decisão passar a valer como puxada, ou autorizar adiá-la com a sessão disponível, contraria **sem corte** a obrigação de puxar a obra apta `NA HORA`. A resposta mantém VAGA-NUNCA-OCIOSA. `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364` |

## P3. As cinco linhas no RELATO

**BLOQUEIA — O contrato solicitado está ausente da cópia.** A busca pelo prefixo exato retornou zero linhas. O RELATO registra o aval, remete as cinco linhas ao rascunho e ainda traz a pergunta de lei. Isso não cumpre o registro de cinco linhas no próprio RELATO exigido antes da construção. `app/docs/RELATO.md:7,131–132,187` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

As cinco linhas **do anexo** também precisam de ajuste antes de valerem como transcrição do aval. “Quem chama” preserva a admissão pela sessão e a lista fechada. “Quem espera” descreve o mecanismo, mas não fixa onde ficam a conferência e os dois papéis do Opus. “Falha e limite” omite os destinatários distintos no segundo achado da classe e no teto. “Medida” propõe critérios do piloto. “Quem desliga” propõe pausa e reversão. Esses dois últimos itens pertencem ao contrato de instrumento, mas seus detalhes não são respostas 1–5. `app/docs/RELATO.md:132,187` · `app/docs/PROMPTS.md:3364` · `app/docs/PISTA.md:174–179` · `.claude/skills/codex-e-agentes/SKILL.md:21–33`

A condição de início continua aberta no registro. O RELATO anota o pouso da ENXUTO e a reprovação da árvore de merge da B3-SOLTA, com cura e novo Opus final pendentes. Pouso posterior da B3-SOLTA e identidade Git exata da cópia [nao verificado]. `app/docs/RELATO.md:3,7–8` · `app/docs/PROMPTS.md:3364`

BLOQUEIA 9

## 02/12 21:51 · sessao 4be4d373e9ea · TURNO-ABERTO-CLASSE · verificador · origem=Code

**BLOQUEIA 3 para PROD.** Um commit confirmado pode ficar sem o desfecho durável no JSONL. Uma falha após o último commit pode sair com código 0, sem `LOTE_PARADO` e com `concluiu=false`. Um rollback decidido antes do commit pode deixar uma `INTENCAO` que a reentrada classifica como commit indeterminado. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1032–1079` [nao verificado]

A numeração abaixo segue o anexo colado. A identidade byte a byte com `2185ac1f…`, o resultado de `SOMBRA_REAL` v6 e o comportamento observado em PROD ficam [nao verificado]. `ta_apply_v6.py:17–18`

## 1. Os três bloqueios da v5, refeitos contra a v6

| Bloqueio da v5 | Resultado na v6 |
|---|---|
| **1. Commit sem recibo gravado** | **Fecha o caso original.** Se o commit de `37274` retorna e o stdout falha em `TRAVA`, `DML` ou `REVERSAO_PENDENTE`, o JSONL já recebeu `INTENCAO` com o recibo completo e `COMMITADO`. **Bloqueio 1 da v6:** se a escrita de `COMMITADO` falha antes de acrescentar a linha, o banco já confirmou `37274`, mas o JSONL fica só com `INTENCAO`. As preimagens, pós-imagens e IDs estão preservados. O desfecho confirmado pode faltar, ficar truncado ou ficar sem confirmação de durabilidade. A execução corrente já pode listar o chamado como commitado, enquanto a reentrada o trata como indeterminado. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:850–877`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–959` | [nao verificado]
| **2. Falha pós-commit sem `LOTE_PARADO`** | **Fecha os dois exemplos dentro de `pos_check`.** `TypeError` gera `LOTE_PARADO` e propaga. `SystemExit(0)` gera `LOTE_PARADO` e passa a código 1. **Bloqueio 2 da v6:** se `SystemExit(0)` ocorre em `emitir("TRAVA")` do último chamado, depois de gravar `COMMITADO`, a checagem final nem começa. O handler de `main` deixa a exceção passar. Como todos já constam em `commitados`, `incompleto` é falso e o código 0 sobrevive. Sai `RESUMO concluiu=false`, sem `LOTE_PARADO`. `ta_apply_v6.py:937–950`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1079` | [nao verificado]
| **3. `concluiu=true` com pendente** | **Fecha.** Refeito com `55P03` na trava de `40131`, o último chamado entra em `adiados` e em `pendentes`. Mesmo que o pós-check final do prefixo passe, saem `LOTE_INCOMPLETO` e `RESUMO concluiu=false`, com `SystemExit(1)`. A expressão de `concluiu` também exclui qualquer `incerto`. `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944`, `ta_apply_v6.py:968–980`, `ta_apply_v6.py:1057–1079` |

**Bloqueio 3 da v6 — rollback conhecido vira indeterminado na reentrada.** Em `37274`, deixe a gravação e o `fsync` de `INTENCAO` terminarem com o tempo observado já em `5,1 s`. A guarda seguinte levanta `Fora` antes de chamar o commit. O ato reverte e o resumo corrente põe `37274` em `pendentes`. O JSONL fica com `INTENCAO` sem desfecho. Ao reler a mesma foto, a v6 põe `37274` em `commit_indeterminado` e veta o APPLY mesmo se o banco ainda corresponder à foto. O leitor só aceita `COMMITADO` e `INDETERMINADO` como desfechos. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:919–938`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 2. Banco, foto e JSONL por ramo

Em APPLY, o JSON de reversão é a foto inicial, aberta para leitura. As gravações por chamado vão ao arquivo irmão `<nome-da-foto>.atos.jsonl`. Cada ato tem seu próprio `atomic`, então os commits anteriores permanecem quando o chamado corrente falha. `ta_apply_v6.py:367–388`, `ta_apply_v6.py:893–895`, `ta_apply_v6.py:969–982`, `ta_apply_v6.py:1032–1043` [nao verificado]

| Ramo | Banco e JSONL do chamado corrente |
|---|---|
| `55P03` após `pedido`, antes de iniciar commit | Rollback do ato, sem recibo unitário nesse caminho de trava. Entra em `adiados`, emite `ADIADO` e o lote pode tentar o próximo. A cerca preserva o `55P03` capturado mesmo se uma porta interna o engolir. `55P03` fora dessa condição segue como erro de banco ou, se o commit já iniciou, como tentativa indeterminada. `ta_apply_v6.py:725–732`, `ta_apply_v6.py:748–755`, `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944` | [nao verificado]
| Timeout ou veto antes do commit | `transaction_timeout=4900ms` e `statement_timeout=4s` são limites do servidor. Um erro de banco que chega ao script antes do commit para o lote, salvo o ramo específico de `55P03`. Se falhar o próprio `SET SESSION`, ainda não há `TRAVA` unitária. Vetos da cerca, do fecho, do delta ou da fila revertem o ato antes de `INTENCAO`. Se falhar a guarda de `5 s` depois do `fsync`, sobra a intenção do bloqueio 3. A cerca memoriza especificamente `55P03`. Uma dependência pode capturar outro erro, cabendo às verificações seguintes vetar o estado resultante. `ta_apply_v6.py:725–755`, `ta_apply_v6.py:782–847`, `ta_apply_v6.py:893–938`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:112–119` |
| Erro ou interrupção durante o commit, antes de registrar seu retorno | O resultado no banco é indeterminado para o script. A `INTENCAO` já foi sincronizada. O `finally` acrescenta o PK a `incertos` e tenta gravar `INDETERMINADO`. Se essa gravação falhar, o desfecho pode faltar ou ficar incompleto. Se o commit retorna e a duração medida é `>= 5 s`, o ato permanece confirmado e o lote para depois do pós-check, se chegar a essa guarda. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:973–982` | [nao verificado]
| `TypeError`, outro erro, `SystemExit` ou `KeyboardInterrupt` dentro de `pos_check` | Os atos confirmados e seus desfechos permanecem. A guarda tenta `LOTE_PARADO` com classe da exceção, chamado e fase. A exceção propaga, com normalização de `SystemExit` que representaria código 0. O resumo, se emitido, tem `concluiu=false`, inclusive se a falha for no pós-check do último chamado e todos os atos estiverem commitados. `ta_apply_v6.py:937–938`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1076` | [nao verificado]
| `OSError` de arquivo ou saída | Na abertura, no `flock` ou no `fsync` do diretório do JSONL, o lote ainda não começou. Na escrita de `INTENCAO`, o ato reverte e a linha pode estar ausente, parcial ou completa sem confirmação de durabilidade. Na escrita de `COMMITADO`, vale o bloqueio 1. Se falhar a criação da foto em `SO_FOTO` ou `SOMBRA_REAL`, nenhum ato terá sido aplicado e a foto pode estar ausente, parcial ou completa. Para mensagens de encerramento há fallback de stdout para stderr em `OSError` ou `ValueError`. Se ambos falham, a mensagem pode faltar e `DB.close()` ainda é tentado pelo `finally` interno. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:350–388`, `ta_apply_v6.py:925–959`, `ta_apply_v6.py:1018–1043`, `ta_apply_v6.py:1045–1076` | [nao verificado]
| `SystemExit` ou `KeyboardInterrupt` fora de `pos_check` | Antes da tentativa de commit, o ato reverte, com possível `INTENCAO` se já escrita. Durante a tentativa, vale o ramo indeterminado. Após confirmação, o commit permanece e o JSONL depende de onde ocorreu a interrupção. O handler externo não captura essas classes para emitir `LOTE_PARADO`. Se há pendência, `finally` tenta `LOTE_INCOMPLETO` e força código 1 para `SystemExit`. Uma interrupção entre atribuir `fim_commit` e acrescentar o recibo à lista ainda permite `COMMITADO` no JSONL com o PK aparecendo como pendente no resumo corrente. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1045–1076` | [nao verificado]

**Resposta direta.** O caminho de commit exige o recibo prévio sincronizado em `INTENCAO`, mas pode deixar **commit confirmado sem desfecho durável**. O script só escreve `COMMITADO` após o retorno de `commit_real()`. A fórmula de `concluiu` impede `true` com adiado, indeterminado ou pendente. `ta_apply_v6.py:383–388`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 3. Reentrada com a mesma foto

- **Zero DML do ato, zero segunda trilha e zero retomada do restante** quando já há histórico. O script lê o JSONL sob `flock` exclusivo antes da preparação global. Um par `INTENCAO` + `COMMITADO` põe o PK em `ja_commitados_antes`. Se `37274` segue encerrado, a preparação para em `alvo_ausente_ou_nao_vivo:37274`, antes da comparação da foto e de `executar_lote`. Mesmo que a preparação e a comparação passem, `foto_com_atos_anteriores` veta a execução. `ta_apply_v6.py:367–372`, `ta_apply_v6.py:391–411`, `ta_apply_v6.py:437–439`, `ta_apply_v6.py:509–517`, `ta_apply_v6.py:1032–1043`, `app/chamados/catalogo/motor.py:24–30`
- `INTENCAO` sem desfecho e `INTENCAO` seguida de `INDETERMINADO` ficam ambas em `commit_indeterminado`. O arquivo distingue as duas formas pela presença da segunda linha. O resumo as reúne e o leitor não resolve o resultado pelo banco. Uma linha sem `\n` veta a leitura. Se a intenção anterior já foi lida, o PK fica em `incertos` mesmo com o veto no desfecho truncado. `ta_apply_v6.py:391–411`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 4. Escritor, exceções, relógio e SQL

- **Nenhum novo escritor de domínio apareceu no caminho da v6.** `aplicar` continua chamando `renovar_contexto` e `julgar_celula`. A cerca existe durante `aplicar`, observa DML por verbo e tabela, vigia push e emissão, executa apenas callbacks reconhecidos e preserva o primeiro veto. O fecho posterior confere estado encerrado, identidade e vivacidade das perguntas e lastro da saída. O delta confere preimagens, alvos e inventário de trilha. Para `CH`, `PG` e `CelulaDia`, o delta delimita as linhas. Para `Justificativa`, também delimita as colunas. A atribuição de cada comando efetivo a uma porta em `SOMBRA_REAL` v6 fica [nao verificado]. `CLAUDE.md:32`, `ta_apply_v5.py:637–699`, `ta_apply_v6.py:712–755`, `ta_apply_v6.py:758–839`, `ta_apply_v6.py:916–925`, `app/chamados/services/foto_e4b.py:51–84`
- **Exceções.** O script usa `except` tipados. A cobertura ampla do pós-check vem de `finally`. Há `except Exception` nas dependências, por exemplo no S143, na lavra da pergunta, na precedência do cartório e no recálculo. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:725–732`, `ta_apply_v6.py:927–932`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:118`, `app/chamados/veredito_lavrado.py:265`, `app/ponto/services/cartorio.py:2127`, `app/ponto/services/fechamento.py:1401`
- **Relógios.** O script captura `timezone.now()` uma vez e fixa a função durante o lote. `monotonic()` continua real e inclui o tempo de persistir `INTENCAO` na medição até o retorno do commit. Os timeouts correm no servidor. Há também relógio de banco fora do patch se houver inserção de `DecisaoPergunta`: `entrada_em` usa `db_default=Now()`. A ocorrência dessa inserção no lote v6 fica [nao verificado]. `ta_apply_v6.py:886–900`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1015–1016`, `app/ponto/services/fechamento.py:717`, `app/chamados/models.py:4445–4463`, `app/chamados/models.py:4867–4868`
- **SQL explícito.** Um `cursor.execute`, em `sql()`. Os nove comandos são `SELECT current_database(), current_schema()`, `SHOW server_version_num`, `SET SESSION transaction_timeout` de `60s` e de `4900ms`, os dois `SET TRANSACTION` (`REPEATABLE READ, READ ONLY` e `READ COMMITTED`), os dois `SET LOCAL` de timeout e `SET CONSTRAINTS ALL IMMEDIATE`. Este último atua na transação do chamado e força a checagem das constraints diferidas. O caminho de folha usa recálculo somente-leitura e montagem em memória. `ta_apply_v6.py:237`, `ta_apply_v6.py:256–267`, `ta_apply_v6.py:536–566`, `ta_apply_v6.py:748`, `ta_apply_v6.py:893–898`, `app/ponto/services/fechamento.py:613`, `app/folha/export.py:795`

## 5. Quem escreve e quem lê os campos no app

A tabela rastreia os campos alcançáveis pelas portas do ato. O conjunto efetivamente alterado por chamado em v6 fica [nao verificado]. `JUIZES.md` indica as autoridades de decisão e remete ao código vivo. `ta_apply_v6.py:807–839`, `ta_apply_v6.py:850–877`, `app/docs/JUIZES.md:7–15`

| Campos | Escritor e leitores |
|---|---|
| **Chamado — `contexto_json.marcos_faltantes`, `atualizado_em`** | `renovar_contexto` grava o JSON e inclui `atualizado_em`. `lastro.marcos_acesos` lê os marcos e a ata. O painel lê `atualizado_em` na versão do placar. O cartório pode chamar `_espelhar_marcos`, que usa a mesma porta e pode gravar também `_marco_por`. Leitor de `_marco_por` neste fluxo [nao verificado]. `app/chamados/services/contexto.py:52`, `app/chamados/services/contexto.py:82–105`, `app/chamados/models.py:80`, `app/ponto/services/lastro.py:75`, `app/ponto/services/lastro.py:170–180`, `app/chamados/services/painel.py:65`, `app/ponto/management/commands/detectar_ausencias.py:544–568` |
| **Chamado — `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em`, `urgencia`, `urgencia_original`** | O cartório chama `reconciliar`, que consulta `decidir` e grava via `_gravar_estado`. O par de urgência entra quando há rebaixamento. S143 e a fila leem `status_local`, `verbos` lê `resolvido_em`, I16 lê `via_encerramento`, e a própria transição lê o par de urgência para restaurá-lo. É a autoridade de Chamados indicada em `JUIZES.md`. `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:240–265`, `app/chamados/models.py:304–308`, `app/chamados/models.py:479–493`, `app/chamados/models.py:661–694`, `app/chamados/signals.py:91–105`, `app/chamados/services/painel.py:188–190`, `app/chamados/services/verbos.py:253–262`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1077–1078`, `app/docs/JUIZES.md:37`, `app/docs/JUIZES.md:62–66` |
| **Pergunta — `materializada_em`, `materializada_por_id`, `via_resolucao`, condicionalmente `respondida_em`, `validada_em`, `validada_por_id`; lavra `veredito_lavrado`, `julgado_em`, `janela_expira_em`** | S143 e a absolvição pela célula usam `carimbar`. S143 pode pedir `resposta='validar'` e relavra. `veredito_lavrado.lavrar` escreve o trio da lavra. C6, histórico e validação leem o carimbo e a resposta projetada, o placar lê `validada_por_id` e a tarefa do dia lê a lavra via `esta_stale`. A autoridade de validação em `JUIZES.md` distingue o ato de validar dos demais escritores de `validada_em`. `app/chamados/services/disputa_emissao.py:2120–2125`, `app/chamados/reconciliador.py:699`, `app/chamados/models.py:3467–3529`, `app/chamados/veredito_lavrado.py:213–234`, `app/chamados/veredito_lavrado.py:270–275`, `app/chamados/juizes.py:1502–1553`, `app/chamados/services/historico.py:96–111`, `app/chamados/services/validacao.py:381–382`, `app/chamados/services/verbos.py:263–270`, `app/chamados/services/tarefa_do_dia.py:486–489`, `app/docs/JUIZES.md:38–39`, `app/docs/JUIZES.md:81–87` |
| **Sequência `DecisaoPergunta` — pergunta, `ato`, `ato_em`, `ato_por_id`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao` e metadados de entrada** | Se o carimbo produz atos, grava por `DecisaoPergunta.registrar`. `leitura` reduz a sequência para resposta e validação, e `divergencia_ato_x_coluna` lê os metadados de entrada. `JUIZES.md` aponta a sequência como insumo da tarefa do dia. `app/chamados/models.py:3484–3529`, `app/chamados/models.py:4415–4463`, `app/chamados/models.py:4587–4614`, `app/chamados/models.py:4648`, `app/chamados/models.py:4829–4868`, `app/docs/JUIZES.md:81–87` |
| **Célula — `veredito`, `veredito_via`, `veredito_em`, `protestos`, `ata`, `status_dia`, `status_rotulo`** | O cartório fornece os fatos. A porta da célula lavra os campos e persiste via `salvar_e_emitir`. `fatos_do_dia` fornece a precedência e `carimbar_precedencia` a grava na ata. Lastro lê as lâmpadas, folha lê veredito e protestos, o serviço de veredito lê via e instante, e `status_do_dia_lavrado` lê status e rótulo. `app/ponto/services/cartorio.py:1905–1931`, `app/ponto/services/cartorio.py:2065–2074`, `app/ponto/portas/celula.py:994–1003`, `app/ponto/portas/celula.py:1046–1066`, `app/ponto/portas/celula.py:1127–1142`, `app/ponto/portas/celula.py:1242–1254`, `app/ponto/services/lastro.py:82–94`, `app/folha/export.py:1422–1432`, `app/ponto/services/veredito_celula.py:104–111`, `app/ponto/status_dia.py:286–289`, `app/docs/JUIZES.md:127–134` |
| **Célula — `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em`** | `carimbar` grava com os campos da lavra. O cartório lê `julgada_em` e `impressao` para decidir se a célula já está em dia. O vigia B5 lê os campos de ausência, batida e insumos. `app/ponto/portas/celula.py:1218–1238`, `app/ponto/services/cartorio.py:1443`, `app/ponto/management/commands/vigia_b5_ausencia.py:55–80` |
| **Justificativa — `status`, `descricao`; nota no fio** | `rejeitar_justificativas_dos_chamados` grava os dois campos no fecho elegível. A seleção de pendentes lê `status`, e o painel lê ambos. `nota.anexar_ocorrencia` grava a nota com chamado, autoria, conteúdo, hash e chave de evento, conforme o ramo. Histórico e tela leem a nota, e a própria porta lê a chave para deduplicar. `app/ponto/services/cartorio.py:48–56`, `app/ponto/services/cartorio.py:1587–1592`, `app/ponto/services/justificativa.py:279–288`, `app/ponto/services/justificativa.py:351–353`, `app/templates/ponto/partials/painel_justificativa.html:9`, `app/templates/ponto/partials/painel_justificativa.html:33–36`, `app/chamados/services/nota.py:75–109`, `app/chamados/services/historico.py:80–85`, `app/templates/chamados/detalhe_local.html:90–111` |
| **Outbox `EventoCelula` e `LogAuditoria`** | `emitir_evento_celula` insere célula, colaborador e data, com timestamp e defaults do modelo. O consumidor lê a fila por `processado_em`, `tentativas` e `criado_em`, agrupa por colaborador, usa a data nos serviços e grava `processado_em`, `tentativas` e `erro` em transação própria. Na auditoria, `core.observ.evento` insere usuário, ação, modelo, objeto, descrição, antes/depois, IP e ator. Tela, histórico e leitores de trilha consomem esses campos. `app/ponto/portas/celula.py:981–1003`, `app/chamados/models.py:3622–3639`, `app/escala/models.py:1871–1877`, `app/chamados/reconciliador.py:1389–1392`, `app/chamados/reconciliador.py:1493–1500`, `app/chamados/reconciliador.py:1549–1557`, `app/chamados/rejuncao.py:130`, `app/core/observ.py:127–153`, `app/core/models.py:295–307`, `app/templates/core/log_auditoria.html:55–74`, `app/chamados/services/historico.py:86–95`, `app/ponto/services/veredito_celula.py:115–122`, `app/ponto/services/flip_batida.py:89` |

**Disputa é um caso de veto.** A cerca permite `UPDATE` em `DisputaSupervisao`, e o S143 pode chegar à porta canônica `DisputaSupervisao.fechar`, que grava `fechada_em`, `fechada_por`, `resolucao` e `motivo_fechamento`. Uma mudança líquida nessa tabela é vetada pelo delta antes do commit, pois ela não está entre os alvos atualizáveis do ato. O juiz de fechamento da disputa é `pode_fechar`, como indica `JUIZES.md`. `ta_apply_v6.py:221–223`, `ta_apply_v6.py:807–839`, `app/chamados/services/disputa_emissao.py:2219–2231`, `app/chamados/models.py:2038`, `app/chamados/models.py:2191–2195`, `app/docs/JUIZES.md:65`

## 02/12 21:28 · sessao 2c4542bd27bf · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A e C corrigidos na cópia. O recorte local sem banco passou com 35 testes. **B segue em PERGUNTA DE DESENHO**, com o selo intacto. As alterações ficaram sem commit, conforme a proibição do brief e o rito que atribui a gravação à sessão. `../CLAUDE.md:388–389`

| Falha | Causa | Sítio | Cura | Prova |
|---|---|---|---|---|
| A · três `NameError` no feriado | O extrator AST omitia `_travar_dono_da_decisao`, chamado pelas portas de decisão e revogação. | `ponto/portas/he.py:151`, `:214`, `:513` | Carreguei a função real e os dublês de suas dependências nos dois arneses, com as asserções preservadas. `ponto/tests/test_feriado_l097_c11.py:137`, `:375` | Os três erros reproduziram na r6 e os três testes passaram com a cura. `ponto/tests/test_feriado_l097_c11.py:175`, `:192`, `:333` |
| C · custo de `pergunta_viva` | No diff `2bccfaa91..f733f25c4`, `composta` passou a chamar `leitura` de novo quando os textos divergiam, produzindo `2 != 1`. | `chamados/models.py:4746–4750` na r6 | A leitura do corte e a comparação com a resposta vigente usam a mesma sequência carregada. O texto histórico segue vindo do ato. `chamados/models.py:4640–4657`, `:4750–4757` | **RED-CERTO:** na r6, o teste novo contou duas chamadas a `decisoes.all()` e falhou. Com a cura, contou uma. O mutante que repõe a chamada a `cls.leitura(p)` quando os textos divergem voltou a falhar por duas chamadas. O ensaio do C6 em memória contou uma e cinco leituras para uma e cinco perguntas. `chamados/tests/test_os6_relogio_memoria.py:70–82`, `chamados/tests/test_e4c_f5_volta2_juizes.py:130–153` |
| C · origem do reapontamento | No mesmo diff, a r6 abriu dois ramos com uma chamada a `salvar_costura` em cada. O selo AST contou duas chamadas. | `chamados/services/fio.py:1150–1153` na r6 | Vinculei o corte ao escritor com `partial`. A chamada única ocorre antes de acordar a origem e conserva a âncora do mutante da catraca. `chamados/services/fio.py:1153–1163`, `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:395–398` | O selo passou. Restaurar os dois ramos em memória reproduziu `2 != 1`. O teste com corte confirmou um único `save` e a lavra no instante injetado. `chamados/tests/test_e4_c20.py:135–142`, `chamados/tests/test_os6_relogio_memoria.py:139–147` |
| B · validação iniciada pelo ato | O selo exige que cada `VALIDACAO` grave `validada_em` no mesmo instante. O S143 registra a validação do corte e preserva na coluna a validação posterior vigente. | `chamados/tests/test_e4c_f5_volta3_selos.py:20–29`, `chamados/models.py:3522–3546` | Pendente da decisão abaixo. `chamados/models.py:3562–3563` | O selo reproduziu a violação em `carimbar`. Forçar a coluna para o instante do corte fez os dois testes de validação posterior recusarem o carimbo com `par_ato_coluna`. `chamados/tests/test_os6_relogio_memoria.py:192–196`, `:258–274` |

**PERGUNTA DE DESENHO — B.** Quando o S143 fecha no corte e já existe uma validação posterior, qual requisito prevalece? Registrar a `VALIDACAO` histórica no instante do corte e preservar na coluna a posterior, como exigem os testes da OS6, ou exigir o pareamento de toda `VALIDACAO` com a coluna e deixar de registrar esse ato retroativo pelo S143? O primeiro comportamento é exigido em `chamados/tests/test_os6_relogio_memoria.py:261–274`. O segundo decorre do selo em `chamados/tests/test_e4c_f5_volta3_selos.py:20–29`.

**FILA.** Decisão de B, seguida do recorte oficial `chamados ponto core` e da verificação pelo Code e pelo opus. O contrato ORM de `prefetch` e a contagem SQL seguem **[nao verificado]**. A execução local ampliada encontrou falta de `django.utils` no teste vizinho de pauta de cadastro. `chamados/tests/test_e4c_f5_volta2_juizes.py:130–153`, `chamados/services/fabrica_da_celula.py:326`, `../CLAUDE.md:388–389`

Linha para o commit da sessão. `docs/GLOSSARIO.md:20`

```text
LEI-AKITA: origem=chamados/models.py:4626 + chamados/services/fio.py:1153, testemunha=sequência única de decisões e agora injetado na costura, RED=chamados/tests/test_os6_relogio_memoria.py:70, quem-mais-le=C6 e lavra do reapontamento, juizes novos=0, padrao=Clock Injection
```

## 02/12 21:18 · sessao fdeeb56b3e87 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

# ACORDA v3 — rascunho de contrato

**Aval `ACORDA-V3-RASCUNHO-0212-2115` · papel LEITURA.** A proposta é entregar à sessão uma **CANDIDATA PRONTA**, com as provas da árvore candidata e a decisão que falta. A sessão hoje colhe e despacha a cada despertar, confere o RED e faz a conferência independente do Codex. Transferir essas etapas exige os cortes de lei da seção 5. `CLAUDE.md:339–353` · `CLAUDE.md:387–394` · `CLAUDE.md:444–460`

**Base do mapa.** “HEAD” abaixo significa a cópia de leitura identificada pelo usuário como `0eb9db8d1a9b9a69f0eeb790d2b192660263f880`. A cópia veio sem `.git`, então a identidade do commit é [nao verificado]. “c12” indica o lado `+` do `obra.diff` fornecido. O RELATO atribui `ce8541351` à c12 na worktree da obra. Ativação das units, execução dos selos nesta leitura e estado atual de produção são [nao verificado]. `app/docs/RELATO.md:16913` · `bin/systemd/rc-sem-colher.service:4–9` (diff c12)

## 1. CONTRATO v3

### As cinco linhas do CONTRATO-DE-INSTRUMENTO

1. **Quem chama.** A sessão admite uma vez a obra da ORDEM VIVA, com dossiê, pré-requisitos, escopo, base e cópia identificados. O script determinístico assume o encadeamento. O Codex constrói pelo wrapper onde tem permissão. A lista fechada fica com o Opus pela regra vigente, até corte literal. `app/docs/PISTA.md:174–180` · `CLAUDE.md:387–408` · `CLAUDE.md:424–443` · `CLAUDE.md:472` · [nao verificado]
2. **Quem espera.** O script espera os filhos que lançou e recolhe seus resultados pelo retorno do processo e pelos recibos identificados. Um command hook `asyncRewake` espera a publicação de uma **decisão** por evento bloqueante e entrega o aviso com `exit 2`. Construção, RED, verificação, recorte, inteira e cura intermediária seguem sem turno da sessão. `hooks.md:408` · `hooks.md:4211` · `bin/suite.sh:453–499` · [nao verificado]
3. **Falha e limite.** Proposta de **três voltas automáticas por obra**, inicial incluída, e parada antecipada na segunda reprovação procedente da mesma classe. Valem os prazos e motivos das portas existentes. Recibo ausente, incompleto ou divergente interrompe o avanço e fica registrado. O prazo do hook é nativo e independente do teto de voltas. Entrega no timeout e teto de duração suportado na instalação são [nao verificado]. `CLAUDE.md:450–460` · `bin/codex_pergunta.sh:132–143` · `bin/codex_pergunta.sh:447–460` · `bin/suite.sh:469–486` · `hooks.md:4211`
4. **Medida.** Por obra, contar voltas, turnos da sessão por decisão, turnos por resultado intermediário, decisões perdidas e decisões duplicadas. Medir da publicação da decisão à retomada e, separadamente, minutos de vaga livre com obra apta. Aceite proposto: **zero** perda, duplicata ou turno por `.rc` intermediário, inclusive com publicação durante o armamento e sessão ociosa. Série do piloto [nao verificado]. `app/docs/PISTA.md:175–179` · `CLAUDE.md:439–443` · `CLAUDE.md:461` · `app/docs/RELATO.md:16918`
5. **Quem desliga.** Ronald pausa a admissão do piloto com dono, motivo e condição de saída e decide a reversão do pouso próprio se houver perda, duplicação ou turno indevido. A pausa impede novos lançamentos. A destinação de cada execução em voo segue a prova do titular e o rito de cancelamento de volta superada. `bin/pausar.sh:8–20` · `CLAUDE.md:300–312` · `CLAUDE.md:359–362` · `CLAUDE.md:407–416` · [nao verificado]

### Estados, transições e escritores

O **script é o único escritor do estado da obra**. A sessão publica admissão e decisões em entradas próprias. Wrapper, verificador e pista escrevem seus recibos. O hook lê a decisão pendente e comunica. A chave proposta é `obra + volta + etapa + id da execução`, vinculada à base e à árvore medidas. A reserva e o consumo ficam no mesmo registro persistente, sob a trava da obra. Reinício reconcilia a execução reservada antes de lançar outra. `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1070–1081` · `bin/suite.sh:453–475` · `bin/rc_sem_colher.py:807–830` (c12) · [nao verificado]

| Estado | Único escritor | Entrada e próxima transição |
|---|---|---|
| `ADMITIDA` | Script | Valida entrada da sessão, dossiê, pré-requisitos e cópia. Reserva a volta 1 e abre `CONSTRUINDO` quando a porta admite. `CLAUDE.md:407–420` · `CLAUDE.md:424–443` · `CLAUDE.md:472` · [nao verificado] |
| `CONSTRUINDO` | Script | Chama o construtor pela porta autorizada. Mudança admitida e entrega identificada levam a `RED`. Contenção leva a `AGUARDANDO RECURSO`. Recusa de inventário ou perda de lease leva a `INTERROMPIDA`. `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:1022–1039` · [nao verificado] |
| `RED` | Script | Executa o teste na base sem a cura, confere a asserção esperada, exige verde na candidata e executa o mutante que remove só a regra. Mutante que cai no preparo, em exceção alheia ou em outra asserção dá falha de prova. Prova aceita leva a `RECORTE`. A delegação da conferência ao script depende da pergunta 2. `app/docs/PROMPTS.md:3224–3225` · `CLAUDE.md:387–389` · `bin/tests/test_rc_sem_colher.sh:1641–1711` (c12) · [nao verificado] |
| `RECORTE` | Script | Usa `bin/suite.sh --dir <cópia> --volta <base>` ou o `--only` de labels previsto no dossiê. Verde com recibo da árvore esperada leva a `PRÉ-VERIFICAÇÃO`. `bin/suite.sh:168–176` · `bin/suite.sh:200–226` · `bin/suite.sh:453–499` · [nao verificado] |
| `PRÉ-VERIFICAÇÃO` | Script | Chama `CODEX_PAPEL=verificador` pela porta existente. Confere a identidade da resposta e consome um veredito com evidência por classe. Veredito aceito leva a `INTEIRA`. Achado procedente segue a regra de cura ou escalada abaixo. A atribuição vigente da conferência ao Code depende da pergunta 2. `CLAUDE.md:444–460` · `bin/disjuntor.py:861–923` · [nao verificado] |
| `INTEIRA` | Script | Executa `bin/suite.sh --dir <cópia> --motivo "pre-opus <OBRA>"`. Exige recibo verde da mesma árvore. Como o pedido exige pista, `ROTA VM` fica registrada como desvio de rota e a candidata permanece pendente. `bin/suite.sh:292–299` · `bin/suite.sh:321–341` · `bin/suite.sh:491–507` · [nao verificado] |
| `AGUARDANDO RECURSO` | Script | Preserva a vez em contenção comprovada. Volta na mesma etapa após evento de liberação com a porta reconferida, ou por retomada explícita. A conclusão de um filho próprio fornece um evento. Há [nao verificado] para uma notificação geral de vaga liberada que prove a soltura do flock. `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:600–625` · `bin/codex_pergunta.sh:741–744` |
| `CURA` | Script | Um vermelho qualificável ou achado procedente, com saldo e sem repetição, gera brief do delta e abre a próxima volta em `CONSTRUINDO`. Qualquer mudança de árvore invalida os verdes da anterior para fins de prontidão. `CLAUDE.md:354–358` · `CLAUDE.md:450–459` · [nao verificado] |
| `CANDIDATA PRONTA` | Script | Publica base, SHA/árvore, diff, RED/controle/mutante, recorte, inteira, laudos, comandos e recibos. Emite decisão `OPUS FINAL` quando obrigatório ou `MERGE/DEPLOY` quando a obra já está apta a essa decisão. A sessão conserva a conferência de pouso. `CLAUDE.md:256–269` · `CLAUDE.md:354–362` · `CLAUDE.md:394–401` · `CLAUDE.md:447–460` · [nao verificado] | [nao verificado]
| `DECISÃO PENDENTE` | Script | Publica uma borda para `lei`, `!` ou segunda reprovação da mesma classe. A transição seguinte exige entrada explícita da sessão ou do Ronald, conforme a autoridade. Opus final reprovou → retorna à pré-verificação pelo rito vigente, com o saldo da mesma obra. `CLAUDE.md:276–292` · `CLAUDE.md:305–312` · `CLAUDE.md:450–460` · [nao verificado] |
| `INTERROMPIDA` | Script | Registra teto esgotado, falha operacional, perda de prova ou pausa. Sem uma das decisões autorizadas, fica para consulta e retomada explícita. A escalada de CODEX 5(d) e o caso de teto sem classe repetida pedem o corte da pergunta 4. `CLAUDE.md:407–416` · `CLAUDE.md:456–460` · [nao verificado] |
| `ENCERRADA` | Script | Registra o resultado comprovado da decisão da sessão. Opus final, merge e deploy pertencem à sessão e às portas vigentes. A inteira pré-Opus é prova da candidata. Para o pouso vale a certificação da árvore que pousa. `CLAUDE.md:268` · `CLAUDE.md:354–362` · `bin/pista_certifica.sh:2–17` · [nao verificado] |

**Teto e mesma classe.** A volta é debitada antes da primeira execução admitida. Uma cura ou um relance que execute novamente após timeout consome nova volta. Contenção provada antes de executar preserva a vez, com prazo e sem relançamento por relógio. Reinício, nova sessão, novo SHA ou renomeação de pasta preservam o saldo da obra. A chave de repetição proposta é **obra + código da regra violada + predicado da falha**, com evidência e versão da classificação. Duas reprovações procedentes em execuções distintas, após oportunidade de cura, bastam. Exemplo: **segundo escritor do mesmo campo fora da porta** continua a mesma classe se a escrita mudar de arquivo. Dois achados no mesmo laudo contam uma ocorrência por classe. `rc=124`, `75`, falha de fixture e laudo ambíguo ficam como resultados operacionais ou prova insuficiente, sem inferir classe pelo rc ou pela prosa. O B3 vigente conta voltas e reprovações por suas próprias fontes. `CLAUDE.md:450–460` · `bin/disjuntor.py:879–882` · `bin/disjuntor.py:972–978` · `bin/disjuntor.py:1000–1026` · `bin/codex_pergunta.sh:447–460` · [nao verificado]

**Despertar.** Proposta de armar um command hook específico no `PostToolUse` da chamada explícita de admissão ou retomada. Um consumidor por sessão se inscreve no evento antes de ler as decisões já pendentes. O script publica em armazenamento persistente antes de sinalizar. O hook devolve `2` com os IDs pendentes agrupados. A sessão confirma o consumo antes de rearmar. Reinício ou perda de evento pede reconciliação pontual do registro. O gatilho observa o registro de decisões. O `.rc` bruto fica com o script. O anexo documenta o despertar imediato da sessão ociosa e o timeout do hook. Filtro efetivo do gatilho, entrega de ponta a ponta, rearme e comportamento na versão instalada são [nao verificado]. `hooks.md:408` · `hooks.md:4211` · `bin/disjuntor.py:2149–2151` · `bin/codex_pergunta.sh:723–744`

## 2. Mapa de intervenção

| Sítio | HEAD da cópia | Lado `+` do diff c12 e destino v3 |
|---|---|---|
| `bin/rc_sem_colher.py` — foto e consulta | `_obras_vivas`, `sem_colher`, `sem_proxima`, OCIOSA/RAIAS e saída `0/3/1`. `bin/rc_sem_colher.py:135–181` · `bin/rc_sem_colher.py:198–219` · `bin/rc_sem_colher.py:355–420` · `bin/rc_sem_colher.py:424–467` | Aproveitar a foto e as consultas de diagnóstico. Para obra admitida, o avanço usa recibo do produtor vinculado à etapa. A seleção pelo `.rc` mais novo continua insuficiente para esse fim, inclusive no filtro c12 dependente do `PROXIMO` corrente. `bin/rc_sem_colher.py:220–312` · `bin/rc_sem_colher.py:331–355` · `bin/rc_sem_colher.py:494–579` · `bin/rc_sem_colher.py:951–1012` (c12) |
| `bin/rc_sem_colher.py` — despacho e RELATO | `main` faz consulta. `bin/rc_sem_colher.py:424–467` | Substituir `PROXIMO` como comando, gramática de `lanca.sh`, reserva por hash do plano, `planeja/executa`, marca no `Popen` e escrita de `OBRA PARADA` pelo caminho de despacho. Registro de etapa e consumo passam ao script. `bin/rc_sem_colher.py:75–116` · `bin/rc_sem_colher.py:608–677` · `bin/rc_sem_colher.py:680–830` · `bin/rc_sem_colher.py:833–877` · `bin/rc_sem_colher.py:930–1012` (c12) |
| `bin/hook_stop_fila1.py` | `_topo`, prova de PID/arquivo/`ESPERANDO` e censo, checador do RELATO e `main` síncrono. `bin/hook_stop_fila1.py:516–554` · `bin/hook_stop_fila1.py:661–711` · `bin/hook_stop_fila1.py:813–953` · `bin/hook_stop_fila1.py:1676–1820` | Reaproveitar decode e uma autoridade para a prova de ocupação. Retirar da proposta a inserção periódica de `OBRA PARADA` e sua dependência nova de `_abaixo_da_janela`. O despertar fica em outro handler. `bin/hook_stop_fila1.py:554–566` · `bin/hook_stop_fila1.py:826–870` · `bin/hook_stop_fila1.py:1693–1713` · `bin/rc_sem_colher.py:720–767` (c12) |
| `bin/disjuntor.py` — `ESPERA_UNICA` | Cria a marca antes do juiz. O `find` por `ctime` procura `*.rc` a cada 5 s por até 300 s. O status final vem do juiz inicial, inclusive após expirar o laço. `bin/disjuntor.py:2144–2151` | Sem hunk c12. Com o corte da pergunta 1, substituir a chamada e a mensagem canônica pelo armamento orientado a decisões. O juiz c12 também seria chamado em modo despacho pela string atual, porque ela omite `--sem-despacho`. `bin/disjuntor.py:2149–2151` · `bin/rc_sem_colher.py:930–946` (c12) |
| `bin/disjuntor.py` — `espera_nega`, `polling_nega`, PreToolUse | `espera_nega` julga a forma do laço e preserva o recibo `ssh pista espera … > arquivo`. `polling_nega` barra a 3ª consulta ao mesmo alvo em 10 min. O PreToolUse aplica ambos ao Bash principal e tem outras guardas próprias. `bin/disjuntor.py:2130–2132` · `bin/disjuntor.py:2332–2413` · `bin/disjuntor.py:2434–2469` | Sem hunk c12. Trocar a autorização e a mensagem da espera antiga, preservar a negativa de polling e a coleta de recibo. Mapear `codex_decide` e a triagem na chamada direta do script, pois o PreToolUse hoje vê o comando da sessão. Atualizar os selos acoplados à forma literal. `bin/disjuntor.py:1744–1760` · `bin/disjuntor.py:2457–2469` · `bin/tests/test_agente_no_modelo.sh:245–279` · `bin/tests/test_agente_no_modelo.sh:313–342` · `bin/tests/test_rc_sem_colher.sh:825–853` |
| `bin/codex_pergunta.sh` | Entrada por obra, papel, hash e paths. Pausa, censo e admissão antes do construtor. `CODEX_RESULTADO`, `r.md.rc` por rename quando aplicável, `r.md.id` da resposta e rc final. `bin/codex_pergunta.sh:99–131` · `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:534–552` · `bin/codex_pergunta.sh:581–625` · `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1070–1085` | Sem hunk c12 no wrapper. Reusar como porta. O script consome a saída final e seus motivos, vinculados à chamada. O `r.md.rc` sai antes do fecho da vaga e de `CODEX_RESULTADO`, portanto sozinho é insuficiente para abrir outra etapa. Preservar JUIZ-FECHADA e inventário. `bin/codex_pergunta.sh:278–288` · `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1022–1039` |
| `bin/suite.sh` | Entrada `--dir`, `--volta`/`--only`, guarda da inteira, foto da cópia, rota, recibo e log. `bin/suite.sh:168–176` · `bin/suite.sh:200–226` · `bin/suite.sh:292–299` · `bin/suite.sh:321–343` · `bin/suite.sh:446–507` | Sem hunk c12 na suite. Usar a entrada existente no script. A gramática c12 recusa recorte e inteira como chamadas do wrapper. A suite pode seguir para VM conforme a rota existente e repete coleta de recibo/log de forma limitada. O v3 exige prova da rota para aceitar a etapa na pista e dispensa um laço externo de consulta. `bin/rc_sem_colher.py:608–614` (c12) · `bin/suite.sh:330–341` · `bin/suite.sh:459–485` |
| `.claude/settings*.json` | Na cópia, `.claude/settings.json` registra `Stop`, `PreCompact`, `SessionStart` para `compact`/`clear` e `PreToolUse`. Outros settings efetivos da instalação [nao verificado]. `.claude/settings.json:2–73` | Sem hunk c12. Acrescentar handler `command` com `asyncRewake` no gatilho específico de admissão/retomada. Manter as entradas de encerramento, handoff e guarda. O campo `async: true` sozinho entrega no turno seguinte. `.claude/settings.json:3–73` · `hooks.md:408` · `hooks.md:4211` |
| Units e lei da pista | RAIAS 3 ainda manda esperar, colher e despachar na sessão. A ficha ACORDA ainda pede despertar por ociosidade e veda instrumento novo. `CLAUDE.md:339–353` · `app/docs/BACKLOG.md:2298` | Retirar o timer e a service despachante do desenho v3, condicionados ao corte de lei. Sem troca simultânea de donos, o timer c12 e o script podem ambos tentar avançar a obra. Atualizar os selos do ciclo de vida junto do corte. `bin/systemd/rc-sem-colher.timer:1–7` · `bin/systemd/rc-sem-colher.service:1–9` · `bin/tests/test_rc_sem_colher.sh:1551–1564` · `bin/tests/test_rc_sem_colher.sh:1859–1873` (c12) · [nao verificado] |

## 3. Stop — lista de mudanças

1. **Manter o Stop síncrono no registro atual.** Fila pendente continua aviso de trilha por borda. O `exit 2` de despertar pertence ao handler `asyncRewake`. No Stop síncrono, `exit 2` impede a parada e continua a conversa. `.claude/settings.json:3–13` · `bin/hook_stop_fila1.py:1772–1818` · `hooks.md:945` · `hooks.md:4211`
2. **Manter despacho e espera fora de `main`.** A cópia já termina sem chamar `rc_sem_colher.py` para despachar. A c12 explicita a retirada do vigia no Stop e leva o despacho ao timer. O v3 conserva a primeira parte e substitui o timer pelo encadeamento do script. O selo T1 deve exigir caminho limpo na trilha, além de rc 0 e stdout vazio, porque a falha aberta também produz os dois últimos. `bin/hook_stop_fila1.py:143–153` · `bin/hook_stop_fila1.py:1691–1820` · `bin/hook_stop_fila1.py:1709–1713` (c12) · `bin/tests/test_rc_sem_colher.sh:1551–1564` (c12)
3. **Aproveitar `errors='replace'` no checador do RELATO.** Preservar o rc e o diagnóstico de uma saída com bytes inválidos. A c12 usa a captura já existente. O checador continua antes dos caminhos de liberação. `bin/hook_stop_fila1.py:1676–1710` · `bin/hook_stop_fila1.py:1693–1706` (c12) · `bin/tests/test_rc_sem_colher.sh:1052–1065` (c12)
4. **Compartilhar a prova de processo ativo em uma única função.** O Stop continua exigindo forma literal e papel de censo/leitura para `PAREI: censo-…`. O diagnóstico de ocupação pode chamar o mesmo reconhecedor, com os papéis adequados à consulta. Preservar o vínculo por obra, wrapper, UID e identidade do processo. `bin/hook_stop_fila1.py:624–694` · `bin/hook_stop_fila1.py:813–870` · `bin/hook_stop_fila1.py:826–870` (c12) · `bin/rc_sem_colher.py:517–524` (c12)
5. **Conservar a janela do topo e a prova de `ESPERANDO`.** A c12 acrescenta `_abaixo_da_janela` para o escritor de `OBRA PARADA`. Esse consumidor sai do caminho v3. Stop, B3 e os leitores existentes continuam pela regra do topo. O Stop continua dono da memória de `ESPERANDO` e a consulta lê com `memoriza=False`. `bin/hook_stop_fila1.py:500–554` · `bin/hook_stop_fila1.py:711–752` · `bin/hook_stop_fila1.py:896–953` · `bin/hook_stop_fila1.py:554–566` (c12) · `bin/rc_sem_colher.py:731–767` (c12)
6. **Conservar a ordem e as responsabilidades das guardas.** Prova do RELATO, B4, orçamento, BACKLOG, `PAREI`, `ESPERANDO` e avisos por borda mantêm seus caminhos. O Stop segue consultando B3 para recados. O bloqueio de merge continua na porta de merge. O novo despertar por classe lê o veredito da obra, sem usar a contagem ou os avisos do Stop como prova da classe. `bin/hook_stop_fila1.py:1541–1569` · `bin/hook_stop_fila1.py:1701–1818` · `bin/disjuntor.py:1000–1026` · `bin/disjuntor.py:1299–1327`

## 4. O que aproveitar da c12 e c13

| Decisão | Motivo |
|---|---|
| **Aproveitar da c12** a foto de diagnóstico, a prova comum de ocupação e a distinção de vocabulário `próximo=`/`estado=`. | Uma consulta continua útil para `SEM COLHER`, `SEM PRÓXIMA`, `OCIOSA` e `PARADA`. Para `PARADA`, preservar o relógio já definido, incluindo última escrita sem `PROXIMO.md` como adiamento e `desde=?` quando falta evidência. Preservar `NAO SEI` quando a meta-trava impediu a sonda. Ocupação ainda pode variar entre consultas dentro da mesma chamada c12. `bin/rc_sem_colher.py:254–312` · `bin/rc_sem_colher.py:517–579` · `bin/rc_sem_colher.py:720–729` · `bin/rc_sem_colher.py:951–1004` (c12) |
| **Aproveitar o executor de argv fixo como princípio**, a revalidação sob trava, a reserva durável e a equivalência `construtor`/`--construtor`. | São bases para uma chamada identificada. A reserva c12 é gravada antes de `Popen`, então pode sobrar intenção sem lançamento confirmado. `_reservas` também reduz a trilha a um valor por hash. O v3 precisa preservar os IDs de execução e reconciliar essa janela. D16 prova o argv e a ausência de vazamento no stdout, com a presença efetiva do conteúdo em `wrapper.out` ainda por selar. `bin/rc_sem_colher.py:173–177` · `bin/rc_sem_colher.py:636–641` · `bin/rc_sem_colher.py:773–830` · `bin/tests/test_rc_sem_colher.sh:1

[truncado em 20000 de 27345 caracteres]

## 02/12 21:14 · sessao 90de8164b498 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
# apply_v6 | Pontos alterados em relação ao anexo ta_apply_v5.py:
# - Imports, saída de encerramento e JSONL de atos (ta_apply_v5.py:182,
#   ta_apply_v5.py:323). O primeiro APPLY cria o JSONL ao lado da foto
#   existente. SOMBRA_REAL usa o mesmo caminho a partir da sua própria foto.
# - Recibo e desfecho do ato antes da saída unitária (ta_apply_v5.py:811,
#   ta_apply_v5.py:848, ta_apply_v5.py:857, ta_apply_v5.py:875). O recibo
#   da INTENCAO inclui as preimagens, pós-imagens e IDs em recibo["mudancas"]
#   e os IDs do chamado e seus alvos em recibo["dp"].
# - Guarda do pós-check e rc de SystemExit (ta_apply_v5.py:899,
#   ta_apply_v5.py:934, ta_apply_v5.py:944).
# - Leitura antecipada do histórico e conclusão do lote (ta_apply_v5.py:905,
#   ta_apply_v5.py:927, ta_apply_v5.py:933, ta_apply_v5.py:948).
#   Um prefixo confirmado entra em ja_commitados_antes. Uma intenção sem
#   desfecho entra em commit_indeterminado. A reentrada mantém a validação [nao verificado]
#   original da foto e veta novo APPLY com atos anteriores. Em SO_FOTO,
#   pendentes é vazio porque o modo termina na gravação da foto.
# - Identidade byte a byte do anexo com o SHA-256 informado e execução
#   integral da v6 em Django, sombra ou PROD [nao verificado].
"""
TURNO-ABERTO-CLASSE — apply_v6 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import contextmanager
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
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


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
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    with os.fdopen(fd, "a+b") as atos:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    if atos.write(linha) != len(linha):
        raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
    atos.flush()
    os.fsync(atos.fileno())


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = pk
            incertos.append(pk)
        else:
            exigir(estado in ("COMMITADO", "INDETERMINADO") and pk == em_aberto, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado == "COMMITADO": [nao verificado]
                ja_commitados_antes.append(pk)
                incertos.remove(pk)
            em_aberto = None


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora(f"entrada_invalida:{pk}") from None
        exigir(not timezone.is_naive(instante), f"entrada_sem_fuso:{pk}")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    exigir(len(entr

[truncado em 20000 de 46672 caracteres]

## 02/12 21:06 · sessao dc26b4e1dbe9 · TURNO-ABERTO-CLASSE · verificador · origem=Code

**BLOQUEIA 3 pontos para PROD.** A revisão usa o texto colado de `ta_apply_v5.py` e a cópia do código. A identidade byte a byte com o arquivo de SHA-256 `3f2a6ca5…` e a execução desses ramos em PROD ficam [nao verificado].

1. **Commit sem recibo por chamado gravado.** Em `APPLY`, o JSON é lido como foto inicial. O recibo do ato é montado em memória e enviado apenas ao stdout. Contraexemplo: o commit de `37274` retorna e o stdout redirecionado falha com `OSError` em `TRAVA`, `DML` ou `REVERSAO_PENDENTE`. O chamado fica commitado, o JSON ainda contém só a foto inicial e o recibo da alteração pode faltar por inteiro. Mesmo com stdout funcionando, o script não acrescenta esse recibo ao JSON. `ta_apply_v5.py:182`, `ta_apply_v5.py:323`, `ta_apply_v5.py:811`, `ta_apply_v5.py:848`, `ta_apply_v5.py:869`, `ta_apply_v5.py:875`, `ta_apply_v5.py:927`. [nao verificado]
2. **Falha pós-commit sem `LOTE_PARADO`.** Contraexemplo: depois do primeiro commit, `pos_check` levanta `TypeError`. A exceção interrompe o lote, o commit permanece e o erro escapa dos três handlers de `main`. Um `SystemExit` direto em `pos_check` também escapa, inclusive `SystemExit(0)`. Com stdout funcional, o `finally` ainda mostra o prefixo em `RESUMO`, com `concluiu=false`. `ta_apply_v5.py:814`, `ta_apply_v5.py:900`, `ta_apply_v5.py:934`, `ta_apply_v5.py:944`. [nao verificado]
3. **`concluiu=true` com chamado pendente.** Contraexemplo: o último chamado recebe `55P03` ao adquirir a trava da empresa. Ele entra em `adiados`, o `pos_check` final pode passar sobre o prefixo já commitado e `main` sai com `concluiu=true` e o último chamado em `pendentes`. `ta_apply_v5.py:825`, `ta_apply_v5.py:851`, `ta_apply_v5.py:899`, `ta_apply_v5.py:933`, `ta_apply_v5.py:948`. [nao verificado]

### 1. Banco e reversão em cada falha

| Ramo | Banco | Arquivo e saída |
|---|---|---|
| `55P03` observado com `pedido` preenchido e antes de iniciar o commit | Rollback do chamado corrente. O prefixo anterior permanece e o lote tenta os próximos. A cerca guarda o `55P03` para relançá-lo mesmo quando uma porta interna o captura. | Foto inicial preservada. Sai `ADIADO`, sem recibo do ato corrente. `ta_apply_v5.py:652`, `ta_apply_v5.py:674`, `ta_apply_v5.py:820`, `ta_apply_v5.py:851`, `ta_apply_v5.py:863`, `ta_apply_v5.py:888`. | [nao verificado]
| Timeout de `4900ms` antes do commit | O ato corrente não confirma. Se o erro chega a `main` como `DatabaseError`, o lote para. O `statement_timeout` de `4s` é outro limite e, se o erro propagar, segue o handler de banco, sem `ADIADO` salvo se a condição específica de `55P03` for satisfeita. | Foto inicial preservada. Sem recibo do ato se o commit não iniciou. Se o próprio `SET SESSION` falhar, ele está antes do `try` unitário e não gera `TRAVA` daquele chamado. `ta_apply_v5.py:818`, `ta_apply_v5.py:823`, `ta_apply_v5.py:851`, `ta_apply_v5.py:857`, `ta_apply_v5.py:937`. | [nao verificado]
| Falha durante `commit_real()`, antes de o cliente registrar o retorno | O resultado do chamado corrente é indeterminado para o script. O código o coloca em `incertos`, fora de `commitados` e de `pendentes`. | Foto inicial preservada. Se a emissão funcionar, sai `COMMIT_INDETERMINADO` com os campos e IDs apurados antes do commit. `ta_apply_v5.py:811`, `ta_apply_v5.py:848`, `ta_apply_v5.py:857`, `ta_apply_v5.py:875`, `ta_apply_v5.py:948`. | [nao verificado]
| Veto da cerca, falha no fecho ou no delta, ou `SystemExit` antes do commit | Rollback do ato corrente. A cerca valida DML e callbacks. O fecho exige chamado encerrado, identidade das perguntas preservada, nenhuma pergunta viva e lastro da saída. O delta exige preimagem, alvo e inventário de trilha compatíveis. | Foto inicial preservada, sem recibo de commit. `Fora` gera `LOTE_PARADO`. `SystemExit` direto passa pelo `finally` e propaga. `ta_apply_v5.py:637`, `ta_apply_v5.py:667`, `ta_apply_v5.py:707`, `ta_apply_v5.py:732`, `ta_apply_v5.py:841`, `ta_apply_v5.py:934`. | [nao verificado]
| Erro em `pos_check` depois do commit | O commit corrente e os anteriores permanecem. `Fora`, `DatabaseError`, `OSError` e `ValueError` têm handler. `TypeError` e `SystemExit` diretos escapam. Um commit confirmado com tempo observado `>= 5s` também permanece e o lote para depois da conferência, se ela chegar ao fim. | A foto inicial permanece. A tentativa de imprimir o recibo já ocorreu antes do `pos_check`. Uma falha persistente no stdout pode impedir também `LOTE_PARADO`, `DP`, `RESUMO` e a chamada final a `DB.close()`. `ta_apply_v5.py:875`, `ta_apply_v5.py:899`, `ta_apply_v5.py:934`, `ta_apply_v5.py:944`. | [nao verificado]
| `OSError` ao gravar a foto inicial em `SO_FOTO` ou `SOMBRA_REAL` | Nenhum chamado foi aplicado. | A falha pode deixar o arquivo ausente, parcial ou completo sem confirmação de durabilidade. A criação é exclusiva e o código não remove o arquivo em caso de erro. `ta_apply_v5.py:323`, `ta_apply_v5.py:916`, `ta_apply_v5.py:921`, `ta_apply_v5.py:941`. | [nao verificado]

No fluxo do anexo, **`COMMITADO` só é emitido depois que `commit_real()` retorna**. A janela demonstrável é a inversa, de commit confirmado sem recibo durável por chamado. `ta_apply_v5.py:811`, `ta_apply_v5.py:875`. [nao verificado]

### 2. Reentrada com a mesma foto

Se `37274` já foi encerrado pela primeira execução e continua encerrado, a segunda para na preparação global com `LOTE_PARADO`, motivo `alvo_ausente_ou_nao_vivo:37274`, e sai com código 1. Isso ocorre antes da comparação da foto e de `executar_lote`. O prefixo anterior fica no banco, o restante não é retomado, e o relançamento faz **zero DML do ato, sem segunda trilha** de `LogAuditoria`, `EventoCelula` ou `FollowupChamado`. As listas do novo `RESUMO` começam vazias, então ele pode listar todo `FECHAM` como pendente mesmo com um prefixo já gravado pela execução anterior. `ta_apply_v5.py:364`, `ta_apply_v5.py:437`, `ta_apply_v5.py:485`, `ta_apply_v5.py:905`, `ta_apply_v5.py:927`, `ta_apply_v5.py:934`, `ta_apply_v5.py:948`, `app/chamados/catalogo/motor.py:24`, `app/chamados/catalogo/motor.py:30`.

### 3. Escritores da DML

O caminho rastreado usa as portas existentes. Os totais da sombra contam comandos por verbo e tabela. A cerca confere tabelas e destino, e as fotos conferem as mudanças de estado. A atribuição individual de cada comando da sombra a uma pilha de chamadas fica [nao verificado]. `CLAUDE.md:32`, `ta_apply_v5.py:637`, `ta_apply_v5.py:732`, `sombra2_resumo.out:10`.

| Tabela | Porta no caminho rastreado |
|---|---|
| `chamados_chamadocolaborador` | `renovar_contexto` grava contexto e `atualizado_em`. O cartório chama `reconciliar`, que passa por `_gravar_estado` para fechar. `ta_apply_v5.py:695`, `app/chamados/services/contexto.py:82`, `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:661`, `app/chamados/models.py:304`. |
| `chamados_perguntadisputa` | O fecho aciona o S143 e a relavra pela porta `veredito_lavrado.lavrar`. A absolvição pela célula também passa pelo carimbo da pergunta. `app/chamados/signals.py:91`, `app/chamados/models.py:319`, `app/chamados/veredito_lavrado.py:254`, `app/ponto/services/cartorio.py:1026`, `app/chamados/models.py:3426`, `app/chamados/models.py:3521`. |
| `escala_celuladia` e `escala_eventocelula` | O cartório julga. A **porta da célula** grava via `carimbar` e `salvar_e_emitir`. A precedência também passa pela porta, via `carimbar_precedencia`. A lavra e o sinal da pergunta podem chamar o mesmo `emitir_evento_celula`. `app/ponto/services/cartorio.py:1908`, `app/ponto/services/cartorio.py:1930`, `app/ponto/services/cartorio.py:2067`, `app/ponto/portas/celula.py:981`, `app/ponto/portas/celula.py:994`, `app/ponto/portas/celula.py:1218`, `app/ponto/portas/celula.py:1242`, `app/chamados/models.py:3622`. |
| `ponto_justificativa` e `chamados_followupchamado` | **`rejeitar_justificativas_dos_chamados`** grava `status` e `descricao` da justificativa no fecho de não protesto. A ocorrência correspondente vai por `nota.anexar_ocorrencia`. `app/ponto/services/cartorio.py:1038`, `app/ponto/services/cartorio.py:1591`, `app/ponto/services/justificativa.py:292`, `app/ponto/services/justificativa.py:351`, `app/ponto/services/cartorio.py:48`, `app/chamados/services/nota.py:75`. |
| `core_logauditoria` | A transição do chamado e a lavra da célula usam `core.observ.evento`, que faz o `INSERT`. `app/chamados/models.py:304`, `app/ponto/portas/celula.py:1137`, `app/core/observ.py:153`. |

### 4. Fechamento e exportação

As chamadas das linhas 461 e 473 passam por `leitura_global` dentro de `REPEATABLE READ, READ ONLY`. A saída normal encerra a transação de leitura por commit. Uma exceção que escapa do bloco provoca rollback. O recálculo recebe `somente_leitura=True` e `lavrar_dias_pagos=False`, devolve objetos em memória, e `montar_linhas_export` devolve linhas e IDs. O script consulta `FechamentoMensal` e `ExportacaoDominio`, e a cerca do ato veta DML nessas duas tabelas. O registro de exportação fica na porta de exportação chamada pela view. `ta_apply_v5.py:237`, `ta_apply_v5.py:461`, `ta_apply_v5.py:473`, `ta_apply_v5.py:481`, `ta_apply_v5.py:561`, `ta_apply_v5.py:194`, `ta_apply_v5.py:641`, `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:1031`, `app/ponto/services/fechamento.py:1231`, `app/folha/export.py:795`, `app/folha/views.py:305`.

### 5. SQL, exceções e relógio

Há um `cursor.execute` explícito, em `sql()`, com estas nove chamadas no script. `SET CONSTRAINTS` antecipa a checagem das constraints diferidas na transação do ato. `ta_apply_v5.py:210`, `ta_apply_v5.py:673`.

| Comando | Fonte |
|---|---|
| `SELECT current_database(), current_schema()` | `ta_apply_v5.py:229` |
| `SHOW server_version_num` | `ta_apply_v5.py:231` |
| `SET SESSION transaction_timeout = '60s'` | `ta_apply_v5.py:238` |
| `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY` | `ta_apply_v5.py:240` |
| `SET CONSTRAINTS ALL IMMEDIATE` | `ta_apply_v5.py:673` |
| `SET SESSION transaction_timeout = '4900ms'` | `ta_apply_v5.py:818` |
| `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | `ta_apply_v5.py:821` | [nao verificado]
| `SET LOCAL lock_timeout = '250ms'` | `ta_apply_v5.py:822` |
| `SET LOCAL statement_timeout = '4s'` | `ta_apply_v5.py:823` |

Os `except` do script são tipados. Há `except Exception` nas dependências, inclusive no S143, na precedência do cartório e no recálculo. O script lê `timezone.now()` uma vez e fixa esse valor para as chamadas seguintes, inclusive a do motor de folha. `monotonic()` lê o relógio real para medir tempo e os timeouts correm no servidor. Um congelamento transitivo de todos os relógios do processo fica [nao verificado]. `ta_apply_v5.py:395`, `ta_apply_v5.py:652`, `ta_apply_v5.py:851`, `ta_apply_v5.py:910`, `ta_apply_v5.py:934`, `app/chamados/signals.py:118`, `app/ponto/services/cartorio.py:2127`, `app/ponto/services/fechamento.py:717`, `app/ponto/services/fechamento.py:1401`, `app/requirements.txt:39`.

A sombra registra **21 commitados**, máximo observado de **2,113456 s**, **42 diffs TXT zerados**, nenhum adiado e nenhum commit indeterminado. As 441 linhas individuais de `EVENTOS_FOLHA` não constam do recorte colado, então o total de deltas de folha informado fica [nao verificado]. `sombra2_resumo.out:13`, `sombra2_resumo.out:16`, `sombra2_resumo.out:155`, `sombra2_resumo.out:177`. [nao verificado]

## 02/12 21:02 · sessao 1acfa91c0f09 · CUSTO-DE-COORDENACAO · verificador · origem=Code

**BLOQUEIA 1.** O c19 ainda conta falha alheia como morte no passo esperado. Se `_compara` não imprime divergência, `_mutante` aceita o passo pelo código de saída do caso. Isso inclui comparações que recebem zero linhas ou abortam antes de imprimir. Testei em memória o comparador extraído da cópia. A execução integral do selo e o `run7` ficam [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1414–1448`, `:1477–1499`

### 1. Mortes indevidas além das cinco sondas

- **`alarme-le-respondida`, passo 1.** Se apenas a primeira chamada do mutante recebe `ALARME_SESSAO_MIN=invalido`, o import levanta `ValueError` antes de rodar `_tem_parei()`. Reproduzi o import com `rc=1` e stdout vazio. O caso converte a saída vazia no passo 1, exatamente o esperado pelo mutante. As chamadas usam `python3 -`, que passa direto pelo shim, então o comparador recebe zero linhas tanto no controle quanto no mutante. `bin/alarme_sessao_ociosa.py:30`, `bin/tests/test_b3_solta_sozinho.sh:442–463`, `:1358`, `:1414–1420`, `:1637`
- **`nova-incompleta`, passo 2, com falha de Git já vista em outra chamada.** Quando o primeiro `_merge` sem árvore roda fora de um repositório, a consulta a `MERGE_HEAD` produz `G git:rev-parse:128`, tolerado pela guarda. Se outro `rev-parse` devolve `128` ao verificar a árvore reprovada na varredura do passo 2, ele veta a solta, X segue parada e `_solta` cai no passo 2. O comparador iguala os dois eventos pelo subcomando e pelo rc, apesar de terem argumentos, posição e efeito diferentes. Confirmei em memória o veto e a aceitação do evento deslocado. O caso completo com a falha injetada fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:105–134`, `:1310–1329`, `:1419`, `:1444–1448`, `:1614`; `bin/disjuntor.py:1060–1063`, `:1079–1082`, `:1900–1902`, `:2034–2038`

### 2. Escrita, leitura e perda do rastro

- **Quem escreve e quem lê.** No processo da porta, `_raise` acumula `X`, `_run` acumula `G` e o audit hook registra destinos de operações de escrita. Cada evento guarda os destinos vistos até aquele ponto. `_fim`, registrado com `atexit`, escreve os eventos e `END` no temporário `rs`. O shim lê `rs`, stderr e as linhas novas de `disjuntor.log`, depois acrescenta uma linha a `portas.log`. `_mutante` salva a cópia do controle e `_compara` lê os dois arquivos. A trilha `disjuntor.log` é escrita por `trilha()` e também lida pelo painel via `disjuntor.ler()`. `bin/tests/test_b3_solta_sozinho.sh:1272–1318`, `:1333–1376`, `:1414–1419`, `:1469–1477`; `bin/disjuntor.py:209–217`, `:3239–3268`; `bin/gerar_estado.py:294–298`
- **Vazio ou truncado pode bater.** Uma linha presente com `SEM-RASTRO` ou sem o sufixo `END` é recusada. Se o segundo `mktemp` do shim falha no `_merge` do passo 2 de `c_achado_solta`, o shim sai com `97` antes de escrever a linha. `_solta` vira passo 2 e o comparador só percorre o prefixo restante. Confirmei em memória que tanto o arquivo vazio quanto a perda da última linha passam. Um corte no meio de um caractere UTF-8 também pode abortar `_compara` com stdout vazio. O shell só testa o conteúdo de `porta`, deixando passar esse erro. `bin/tests/test_b3_solta_sozinho.sh:122–134`, `:1360–1361`, `:1373–1376`, `:1414–1433`, `:1477–1499`
- **Relógio, `except` e caminhos.** O gravador e o comparador acrescentam zero leituras de relógio e zero handlers. Os dois `except` adicionados são texto de âncora e substituição da autoprova. Os arquivos do rastro ficam sob `$_tmp`. O shim usa ferramentas de `/usr/bin:/bin`, e a sonda `git124` delega os outros comandos ao Git encontrado no `PATH`. As leituras de relógio em `_ag` e na entrada do merge já existem no código exercitado. `bin/tests/test_b3_solta_sozinho.sh:29–34`, `:73–81`, `:1259–1449`, `:1753–1761`, `:1806–1808`; `bin/disjuntor.py:3657`

### 3. Declarações esperadas

- **`prova-sob-a-trava`.** A declaração fixa classe, mensagem, três funções e `#W`, mas não fixa o chamador de `_arvore_e_tree` nem exige que a exceção venha da prova da candidata. Uma chamada alheia a `_arvore_e_tree('HEAD', raiz)` dentro de `_com_estado`, depois de tomar a trava e antes de `fn(est)`, aciona o mesmo fork injetado com só o destino da trava. Y fica sem publicação e o merge de Y cai no passo 3. Confirmei que o comparador recusa esse registro sem a declaração e aceita com ela. A execução integral dessa injeção fica [nao verificado]. `bin/disjuntor.py:363–382`, `:1060`, `:1550–1555`; `bin/tests/test_b3_solta_sozinho.sh:365–382`, `:1396–1411`, `:1436–1445`, `:1561–1563`
- **`nova-nao-pede-gravar`.** As duas linhas são permissões independentes. Nenhuma é exigida, e ambas podem casar em qualquer chamada. O `*` em `.disjuntor_estado.*` vira `.*` na regex e atravessa a vírgula entre destinos. Confirmei em memória que só o evento de `orcamento.log`, em outra posição e com um destino extra antes de `disjuntor.log`, passa com a declaração. Há também um caminho sem esses eventos. Se apenas a saída da última `_commit` for descartada, a negativa pode ter sido emitida, mas `s` chega vazio e o caso cai no passo 7 com o mesmo rastro do controle. Essa injeção no caso completo fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:588–590`, `:627–629`, `:1404–1411`, `:1436–1445`, `:1598–1600`; `bin/disjuntor.py:3175–3183`, `:3200`

### 4. Os quatro itens da FILA

| Item | Efeito sobre o BLOQUEIA 1 |
|---|---|
| **Rc sem exceção** | **Mantém aberto.** No passo 4 de `c_merge_multi_sem_amarra`, um retorno normal `(1, ...)` no lugar do `3` faz o caso cair no mesmo passo, com `crash=` vazio. Confirmei que o comparador aceita a troca de rc com os eventos iguais. `bin/disjuntor.py:1937–1940`, `:3657–3659`; `bin/tests/test_b3_solta_sozinho.sh:1050–1052`, `:1372`, `:1420–1448`, `:1663` |
| **`#W` como conjunto** | **Mantém aberta a família do fork no mesmo sítio.** Repetir um destino produz o mesmo `#W`. Além disso, o audit hook registra a tentativa, sem confirmar o resultado. Confirmei que uma abertura de escrita que falha entra em `#W` e que repetir o destino deixa o conjunto igual. Duas publicações no controle original dessa sonda ficam [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1272–1284`, `:1342`, `:1436–1443`; `bin/disjuntor.py:385–389` |
| **Classe ausente no rastro** | **Mantém aberto.** Se `crash` traz `OSError` igual ao controle, mas a linha só traz `END`, `meu` fica vazio e a regra passa. Confirmei em memória. Se `crash` não nomeia classe, a regra do `#W` nem roda. `bin/tests/test_b3_solta_sozinho.sh:1428–1448` |
| **Benignas sem posição** | **Mantém aberto.** É o `rev-parse:128` do passo 2 acima. Um erro tolerado em uma chamada autoriza um erro decisivo em outra. A união também descarta a contagem de ocorrências. `bin/tests/test_b3_solta_sozinho.sh:1419`, `:1444–1448`; `bin/disjuntor.py:1060–1063`, `:2034–2038` |

## 02/12 20:59 · sessao 176c9302160c · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

**APROVA o delta c3b.** [CLAUDE.md:100](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:100) · [claude_md_linhas.ref:534](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/claude_md_linhas.ref:534)

1. **O ponteiro está certo e o `.ref` bate.** A linha 100 leva a `raias-e-pouso`, onde está a cláusula “Pre-push hook INSTALADO e ATIVO”. Recalculei em memória os 730 hashes do núcleo e das skills. O resultado bate byte a byte com o `.ref`, e a troca de um único hash confere com o anexo. Instalação efetiva em produção [nao verificado]. [CLAUDE.md:100](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:100) · [raias-e-pouso/SKILL.md:22](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/raias-e-pouso/SKILL.md:22) · [test_claude_md_regras_preservadas.sh:93](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/test_claude_md_regras_preservadas.sh:93) · [test_claude_md_regras_preservadas.sh:122](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/test_claude_md_regras_preservadas.sh:122) · [claude_md_linhas.ref:730](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/claude_md_linhas.ref:730)
2. **A omissão é só no resumo do índice.** O núcleo define o `description` do frontmatter como gatilho, e esse campo inclui `git pull/reset/checkout/restore`. [CLAUDE.md:75–80](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:75) · [raias-e-pouso/SKILL.md:3](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/raias-e-pouso/SKILL.md:3)
3. **A triagem do Stop procede.** O núcleo já traz a regra de conduta “fila pendente só AVISA”. A cadência descrita na skill é aplicada pelo hook registrado no evento `Stop`. O código compara o estado dos avisos e registra o B1 diretamente na trilha quando há recado B1. Essa cadência é própria do evento, conforme o critério do núcleo para regras pontuais. [CLAUDE.md:171](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:171) · [CLAUDE.md:241–242](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:241) · [paradas-e-avais/SKILL.md:12–14](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/paradas-e-avais/SKILL.md:12) · [settings.json:3–9](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/settings.json:3) · [hook_stop_fila1.py:1069–1085](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/hook_stop_fila1.py:1069) · [hook_stop_fila1.py:1785–1793](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/hook_stop_fila1.py:1785)

## 02/12 20:44 · sessao cea62270904a · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
"""
TURNO-ABERTO-CLASSE — apply_v5 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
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
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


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
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora(f"entrada_invalida:{pk}") from None
        exigir(not timezone.is_naive(instante), f"entrada_sem_fuso:{pk}")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    exigir(len(entradas) == 1, f"entrada_ausente_ou_ambigua:{pk}")
    entrada = entradas[0]
    saida = batidas.filter(
        pk=saida_pk, tipo="S", timestamp__gt=entrada.timestamp,
        timestamp__lte=min(agora, entrada.timestamp + VINTE_HORAS),
    ).first()
    exigir(saida is not None and any(
        not t.aberto and t.entrada and t.saida
        and (t.entrada.pk, t.saida.pk) == (entrada.pk, saida_pk) for t in turnos
    ), f"saida_sem_par_ou_fora_da_janela:{pk}")

    cel = CelulaDia.objects.filter(colaborador_id=cid, data=dia).first()
    exigir(cel is not None and cel.pk == cel_pk and cel.trabalha is True,
           f"celula_ou_grade_divergiu:{pk}")
    exigir(competencia_do_fato(ch.colaborador, dia) == COMP11, f"competencia_divergiu:{pk}")
    if pk == 40131:
        exigir(cid == 983 and dia == BORDA
               and competencia_do_fato(ch.colaborador, dia + UM_DIA) == COMP12,
               "borda_40131_divergiu")

    vinculo = vinculo_do_dia_carregado(cid, dia)
    exigir(vinculo is not None, f"sem_vinculo:{pk}")
    mapa = {(cid, dia): cel}
    cadeia = cadeia_do_dia(
        dia, vinculo.marcos_do_dia(dia, celulas=mapa), vinculo.pausas_do_dia(dia, celulas=mapa),
    )
    exigir(cadeia and cadeia[-1][0] == "S", f"sem_hi_hf:{pk}")
    return (cel, entrada, saida, hhmm(cadeia[-1][1])), []


def assinatura(item):
    cel, entrada, saida, hf = item
    return cel.pk, cel.data, entrada.pk, entrada.timestamp, saida.pk, saida.timestamp, hf


def preparar(agora):
    chs = CH.objects.filter(CLASSE, pk__in=LOTE).select_related("colaborador__empresa").in_bulk()
    plano, recusados = {}, {}
    for pk, (emp, cid, _, _) in sorted(LOTE.items()):
        item, leis = provar_chamado(chs.get(pk), pk, agora)
        if leis:
            recusados[pk] = dict(ch=pk, emp=emp, colab=cid, motivos=leis)
        else:
            plano[pk] = assinatura(item)
    exigir(set(plano) == FECHAM and set(recusados) == FORA_ESPERADO, "recorte_previo")
    return plano, recusados


def ler_folha():
    colabs = Colaborador.objects.select_related("empresa").in_bulk(COLABS)
    grupos = defaultdict(set)
    for emp, cid, _, _ in LOTE.values():
        exigir(cid in colabs and colabs[cid].empresa_id == emp, f"escopo_folha:{cid}")
        grupos[emp].add(cid)

    resultado = {}
    for emp, (mes, ano), cids in (
        (2, COMP11, grupos[2]), (3, COMP11, grupos[3]), (2, COMP12, {983}),
    ):
        fechamentos = recalcular_fechamento_mes(
            mes, ano, empresa_id=emp, colaborador_ids=sorted(cids),
            somente_leitura=True, lavrar_dias_pagos=False,
            retornar_objeto=True, propagar_falha=True,
        )
        eventos = {
            cid: dict(eventos_do_fechamento_da_competencia(fech))
            for cid, fech in fechamentos.items()
        }
        linhas, entra = None, set()
        if (mes, ano) == COMP11:
            empresa = colabs[min(cids)].empresa
            linhas, entra = montar_linhas_export(
                empresa, mes, ano, fechamentos=[fechamentos[cid] for cid in sorted(fechamentos)],
            )
            linhas = tuple(linhas)
        resultado[emp, mes, ano] = (cids, eventos, linhas, set(entra))
    return resultado


def leitura_global(banco, agora, *, pre):
    with transacao_d

[truncado em 20000 de 41207 caracteres]

## 02/12 20:40 · sessao 4de23f3a28d4 · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

**1. Os dois bloqueios do laudo foram sanados.** Ficaram duas pendências na revisão da árvore inteira: a política de avisos do `Stop` ainda está só em skill, e a tabela omite o destino da linha de pre-push da seção 3. [`CLAUDE.md:214`] [`CLAUDE.md:236`] [`.claude/skills/paradas-e-avais/SKILL.md:12`] [`CLAUDE.md:100`] [`.claude/skills/raias-e-pouso/SKILL.md:22`]

- **RELATO 1 e CODEX 2.** O RELATO 1 (`CLAUDE.md:216–218`) e as 15 linhas de DESPACHO (`CLAUDE.md:220–234`) são idênticos byte a byte às linhas `516–518` e `424–438` da cópia histórica de `0eb9db8d1`. Cada trecho ocorre uma vez no núcleo e nenhuma de suas linhas foi duplicada nas 16 skills. A continuação `VAGA-NUNCA-OCIOSA`, que também integrava o item 2 histórico, permanece em `fila-e-dossie`, como indica a tabela. Usei a cópia por hash para a comparação porque `git show` não estava disponível nela. [Histórico RELATO](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:516) [Histórico CODEX](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:424) [`CLAUDE.md:110`] [`.claude/skills/relato-e-pendentes/SKILL.md:14`] [`.claude/skills/codex-e-agentes/SKILL.md:57`] [`.claude/skills/fila-e-dossie/SKILL.md:15`] [`bin/codex_pergunta.sh:775`]
- **GIT.** A linha voltou literal ao núcleo e ocorre uma vez. O `description` de `raias-e-pouso` cita `pull`, `reset`, `checkout` e `restore`, além de `stash`, `rebase` e `cherry-pick`. O próprio `CLAUDE.md` define o `description` como gatilho. A descrição resumida no índice ainda omite os verbos novos. [Histórico GIT](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:202) [`CLAUDE.md:236`] [`CLAUDE.md:75–80`] [`.claude/skills/raias-e-pouso/SKILL.md:3`]

**3. Regra de todo turno ainda só em skill.** Pelo critério de `CLAUDE.md:241–242`, encontrei uma cláusula transversal: os avisos do `Stop` saem uma vez por mudança de estado, com B1 tratado a cada `Stop`. A configuração registra o hook com `matcher` vazio. O núcleo já diz que fila pendente só avisa. A deduplicação e o tratamento de B1 continuam em `paradas-e-avais`. [`.claude/skills/paradas-e-avais/SKILL.md:12–14`] [`.claude/settings.json:3–9`] [`bin/hook_stop_fila1.py:975–979`] [`CLAUDE.md:170–171`]

| Regra | Vale todo turno? |
|---|---|
| PARADA, PAREI e `!` | **Sim, como guardas transversais.** O núcleo define como parar, o que exige `!` e quando uma pergunta de lei deixa a fila seguir. Os itens 4–8 tratam de desenho/B3, decisão técnica, pré-aprovação, avanço da fila e medição por marco, cada qual com seu gatilho. [`CLAUDE.md:170–187`] [`.claude/skills/paradas-e-avais/SKILL.md:19–44`] [`.claude/skills/fila-e-dossie/SKILL.md:11–13`] [`.claude/skills/raias-e-pouso/SKILL.md:25–26`] |
| ESPERA ÚNICA e polling | **Sim, como guardas transversais.** A forma da espera e a vedação ao polling já estão no núcleo. A espera por sinal de cron é um rito específico. [`CLAUDE.md:198–212`] [`.claude/skills/crons-e-tabuleiro/SKILL.md:18–19`] |
| DINHEIRO | **Não, o rito depende de uma operação de dinheiro.** As regras de apply, competência, TXT e troca de motor ficam nas skills. O núcleo mantém a guarda de `!` sobre o gravado em exportada e o escopo literal do aval. [`CLAUDE.md:160–175`] [`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39`] [`.claude/skills/validacao-do-calculo/SKILL.md:14–16`] |
| Mão única | **Não, a classificação incide sobre o diff e o pouso.** A classificação e a revisão proporcional já estão no núcleo. O dossiê e o B3 detalham etapas específicas. [`CLAUDE.md:155–163`] [`.claude/skills/fila-e-dossie/SKILL.md:23–25`] [`.claude/skills/paradas-e-avais/SKILL.md:20–24`] |
| Deploy e suite antes de pouso | **Não, são guardas de publicação e pouso.** A exclusividade de `bin/deploy.sh` e a exigência de suite verde já estão no núcleo. As skills detalham a execução e a certificação. [`CLAUDE.md:160–163`] [`.claude/skills/raias-e-pouso/SKILL.md:41–60`] [`.claude/skills/suite-e-pistas/SKILL.md:45`] |
| Commit só com OK | **Não, incide quando há commit.** A guarda está na linha GIT do núcleo. [`CLAUDE.md:236`] | [nao verificado]

**4. `.ref` e mutantes.**

- **Escritor:** `test_claude_md_regras_preservadas.sh --escrever-linhas` grava a referência. **Leitor:** `_julgar_linhas`, no mesmo script, lê a referência na checagem normal e nos casos MORDE 7 e 8. `bin/regua.sh` chama o selo pelo glob de testes de host. Recalculei em memória as **730** entradas e obtive igualdade exata com o `.ref`. [`bin/tests/test_claude_md_regras_preservadas.sh:122–147`] [`bin/tests/test_claude_md_regras_preservadas.sh:196–220`] [`bin/regua.sh:138–143`] [`bin/tests/claude_md_linhas.ref:730`]
- **Os três mutantes mordem na checagem isolada.** Cada âncora ocorre uma vez em `CLAUDE.md`. Apliquei as substituições em memória e confirmei que a asserção correspondente passa no original e falha no mutado. Execução integral de `test_agente_no_modelo.sh` **[nao verificado]**. O script cria e altera cópias temporárias. [`bin/tests/test_agente_no_modelo.sh:364–377`]

| Mutante | Âncora única | Asserção que falha |
|---|---|---|
| `claude-opus-volta-a-construir` | `CLAUDE.md:223` | A cláusula passa a dizer que Opus constrói cura de negócio. [`bin/tests/test_agente_no_modelo.sh:339–340`] [`bin/tests/test_agente_no_modelo.sh:382`] |
| `claude-lista-opus` | `CLAUDE.md:227` | A lista com `migrations` deixa de casar com a lista esperada. [`bin/tests/test_agente_no_modelo.sh:327–329`] [`bin/tests/test_agente_no_modelo.sh:407`] |
| `claude-ancora-por-linha` | `CLAUDE.md:227` | A referência ao wrapper passa a usar número de linha. [`bin/tests/test_agente_no_modelo.sh:335`] [`bin/tests/test_agente_no_modelo.sh:408`] |

**5. A tabela acerta os três blocos movidos.** GIT aponta para o núcleo com PATCH em `raias-e-pouso`, CODEX 2 aponta para o núcleo com a ressalva de `VAGA-NUNCA-OCIOSA`, e RELATO 1 aponta para o núcleo com os itens 2–5 e 6 nas skills indicadas. Encontrei uma omissão fora desses três: a entrada da seção 3 encaminha para `suite-e-pistas` e destaca a exceção de um run por banco, mas a linha de pre-push daquela seção mora em `raias-e-pouso`. O ponteiro histórico de `holerite` está coberto na própria tabela. [`CLAUDE.md:100–114`] [Pre-push no histórico](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:131) [`.claude/skills/raias-e-pouso/SKILL.md:21–23`] [`app/docs/LAPIDES.md:804–806`]

## 02/12 20:31 · sessao 4fe976276b77 · TURNO-ABERTO-CLASSE · leitura · origem=Code

**A apply_v4 fica bloqueada no pré-commit.** Com as portas da cópia, o delta autoritativo de `EVENTOS_FOLHA` precisa ler o pós-ato na mesma transação que ainda detém as travas. O motor busca `CelulaDia`, `Batida` e `Justificativa` no banco. O `apply_=False` do cartório devolve contadores e omite parte dos efeitos que produzem esse pós-ato. O comparador de frota existente também calcula, executa a mutação, recalcula na mesma transação e desfaz. Tratei o recálculo mensal de um único colaborador como sujeito à exigência de ficar fora da trava. `app/ponto/services/fechamento.py:528-532,706-708,725-738,765-770` · `app/ponto/services/cartorio.py:1016-1039,2106-2134` · `app/ponto/services/diff_frota.py:71-89`

O pré-check de leitura consegue provar o recorte 21/4, a situação da exportação e os seis hashes 09/10. Para o TXT, o raspado só tem o resultado da comparação **depois do lote dentro da transação**, sem o conteúdo ou uma referência independente para o pré-check. O montador ainda consulta a classificação e as datas de falta mesmo quando recebe os fechamentos calculados. Também falta prova do delta intermediário nos colaboradores com dois chamados. `ensaio5_sombra.out:3-38,40-138` · `app/folha/export.py:795-850`

### Onde entraram os 27,163 s

Numerei o anexo colado a partir de `99 objects imported` como linha 1. Os anexos físicos e a linha física de `ensaio5.py` na cópia estão [nao verificado].

| Fase | O que entra na medição da v3 | Tempo da fase |
|---|---|---|
| Foto | A gravação inicial da foto e a leitura do arquivo vêm antes do cronômetro. A nova captura e a revalidação entram na janela. `ensaio5.py`, `main` e `apply11` [nao verificado] · `ensaio5_sombra.out:3,39` | [nao verificado] |
| Motor antes do ato | `folha_antes` é calculada antes de `inicio`, no mesmo bloco de leitura do plano e dos hashes iniciais. `ensaio5.py`, `apply11` [nao verificado] · `app/ponto/services/fechamento.py:528-532` · `ensaio5_sombra.out:33-38` | [nao verificado] |
| Ato por chamado | Os 21 julgamentos, drenagens de callbacks e guardas por chamado entram na janela. `ensaio5_sombra.out:40-109` · `app/chamados/services/foto_e4b.py:30-84` | [nao verificado] |
| Leitura posterior | Entram a foto pós-ato, o recálculo das três fatias de folha, a conferência de eventos e hashes e as guardas finais. As linhas `EVENTOS_FOLHA` aparecem depois que `folha(escopo)` já retornou. `ensaio5.py`, `apply11` e `conferir_folha` [nao verificado] · `ensaio5_sombra.out:110-140` | [nao verificado] |
| TXT | A montagem inicial vem junto de `folha_antes`. A montagem posterior e o diff entram na janela medida. `ensaio5.py`, `folha` e `conferir_folha` [nao verificado] · `app/folha/export.py:795-850` · `ensaio5_sombra.out:128,131` |

O anexo mede **27,163 s até a guarda** e **39,243 s sob trava**, com **0,008 s de aquisição**. Os dois intervalos têm pontos de partida diferentes. A compensação, suas conferências e a saída da transação vêm depois da guarda. A duração isolada da compensação está [nao verificado]. `ensaio5_sombra.out:140-141,381-383`

### Reversão e recibo DP

`atualizado_em` do chamado e `insumos_em`/`julgada_em` da célula ficaram diferentes nos **21**. Além deles, os campos por chamado estão abaixo. O anexo mostra **sete** resíduos explícitos de `status_local`. O oitavo do resumo está [nao verificado]. Nas quatro células com `veredito` residual, três também têm `status_dia` residual e duas têm `ata` residual. `ensaio5_sombra.out:221-241,323-343`

| ch | emp | colab | dia | cel | E | S | Resíduos além dos comuns | Fonte |
|---:|---:|---:|---|---:|---:|---:|---|---|
| 37274 | 3 | 165 | 2026-11-05 | 128345 | 147155 | 147476 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:43,221,325` |
| 37387 | 2 | 941 | 2026-11-06 | 130040 | 147543 | 154093 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:48,222,334` |
| 37586 | 2 | 833 | 2026-11-07 | 129545 | 148417 | 148489 | Campos comuns | `ensaio5_sombra.out:51,223,328` |
| 37589 | 2 | 869 | 2026-11-07 | 129483 | 148449 | 148500 | Campos comuns | `ensaio5_sombra.out:54,224,326` |
| 38278 | 2 | 670 | 2026-11-10 | 138363 | 150796 | 150949 | Campos comuns | `ensaio5_sombra.out:57,225,340` |
| 38289 | 2 | 877 | 2026-11-10 | 129951 | 150841 | 151471 | Campos comuns | `ensaio5_sombra.out:60,226,332` |
| 38343 | 2 | 296 | 2026-11-10 | 137154 | 151329 | 151774 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,protestos,veredito,veredito_em` | `ensaio5_sombra.out:66,227,339` |
| 38536 | 2 | 340 | 2026-11-11 | 132928 | 152420 | 152740 | CH `status_local`. Cel `impressao` | `ensaio5_sombra.out:69,228,336` |
| 38675 | 2 | 1003 | 2026-11-12 | 142995 | 152784 | 152912 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:71-72,229,342` |
| 38693 | 2 | 428 | 2026-11-12 | 134428 | 152648 | 152940 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:74-75,230,337` |
| 38947 | 2 | 1038 | 2026-11-13 | 144142 | 154430 | 154805 | Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:77-78,231,343` |
| 39041 | 2 | 833 | 2026-11-14 | 129552 | 154764 | 154852 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:80-81,232,329` |
| 39044 | 2 | 869 | 2026-11-14 | 129490 | 154820 | 154917 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:83-84,233,327` |
| 39045 | 2 | 985 | 2026-11-14 | 127393 | 154741 | 154859 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:86-87,234,323` |
| 39078 | 2 | 947 | 2026-11-14 | 129831 | 154821 | 163479 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:90-91,235,330` |
| 39085 | 2 | 877 | 2026-11-14 | 129955 | 155009 | 155369 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:93-94,236,333` |
| 39679 | 2 | 934 | 2026-11-17 | 130423 | 158019 | 158366 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:96-97,237,335` |
| 39755 | 2 | 55 | 2026-11-18 | 136821 | 158245 | 158438 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:99-100,238,338` |
| 39759 | 2 | 670 | 2026-11-18 | 138371 | 158295 | 158929 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:102-103,239,341` |
| 39760 | 2 | 947 | 2026-11-18 | 129835 | 158302 | 159568 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:105-106,240,331` |
| 40131 | 2 | 983 | 2026-11-20 | 127895 | 160345 | 160838 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:108-109,241,324` |

- Nas 13 justificativas restaram `descricao` e `status`. Nas 20 perguntas restou `julgado_em`. As perguntas 54547, 56532 e 56545 também retiveram `materializada_em`, `materializada_por_id` e `via_resolucao`. As duas últimas também retiveram `veredito_lavrado`. A associação histórica dos PKs de Justificativa, Pergunta, Followup e Log a cada chamado está [nao verificado]. A porta de rejeição identifica a justificativa pela origem ou pelo ponteiro do chamado. `ensaio5_sombra.out:242-274,368-380` · `app/ponto/services/justificativa.py:279-289,348-355`
- A trilha residual soma **48 `LogAuditoria`** (27 do ato, 21 da compensação), **13 `FollowupChamado`** do ato e **24 `EventoCelula`** (7 do ato, 17 da compensação). Os IDs dos eventos são atribuíveis pelas linhas `EVENTO_CELULA` de cada fase. `ensaio5_sombra.out:40-109,141-220,242-254,275-322,344-367`
- Uma reversão pós-commit exigiria os valores anteriores por tabela e PK, a conferência do estado corrente contra a foto pós-ato para detectar escritas posteriores, uma porta autorizada para repor os campos e uma decisão explícita sobre como tratar as trilhas e os eventos já consumidos. A compensação medida retira a chave do contexto, pede a reabertura pelas guardas atuais e julga de novo. Uma porta de reposição exata para esse conjunto está [nao verificado]. `app/chamados/services/contexto.py:108-128` · `app/chamados/models.py:1456-1471,1503-1518` · `app/ponto/services/cartorio.py:2078-2134` · `app/chamados/reconciliador.py:1464-1477`

A tabela é o recibo do **ensaio**. A lista de chamados com commit confirmado para o DP é **vazia**. Os 21 registros são `FECHOU_EM_TRANSACAO`, e a última linha é `APPLY_V3_CANCELADO`. `ensaio5_sombra.out:40-109,383` [nao verificado]

### Script completo para o ensaio em sombra

O lançador abaixo reutiliza as definições do `ensaio5.py` fornecido. Aceita exclusivamente o envelope de sombra, mantém a foto em memória e declara o bloqueio do apply. Em `ENSAIO_COMPLETO=True`, mede a janela por chamado e a retenção até o rollback externo. Em `False`, cada chamado tem seu próprio `atomic(durable=True)`, com `transaction_timeout` de 5 s e rollback, para medir a unidade isolada. Liberar um savepoint bem-sucedido conserva as travas no ensaio cumulativo. A ordem continua Empresa → Colaborador → fio. A FK da batida aponta para o Colaborador travado. Execução, duração e resultados deste script [nao verificado]. `app/folha/export.py:582-611` · `app/chamados/services/trava_do_colaborador.py:16-25` · `app/chamados/models.py:2932-2955,2975-3005` · `app/ponto/models.py:25` · `app/ponto/registro_batida.py:170-181` · `bin/sombra_db.sh:45`

```python
import ast
import io
from contextlib import contextmanager, redirect_stdout
from pathlib import Path
from time import monotonic
from types import SimpleNamespace

ENSAIO_COMPLETO = True
ANEXO = Path("ensaio5.py")
LIMITE_S = 5.0

HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


def carregar_anexo():
    arvore = ast.parse(ANEXO.read_text(encoding="utf-8"), filename=str(ANEXO))
    inicios = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.Import) and [n.name for n in no.names] == ["json"]
    ]
    fins = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.FunctionDef) and no.name == "apply11"
    ]
    if len(inicios) != 1 or len(fins) != 1 or inicios[0] >= fins[0]:
        raise ValueError("estrutura_do_ensaio5")

    funcoes = {
        "exigir", "emitir", "serializar", "tabela", "valores", "sql",
        "envelope", "consultas_do_fio", "foto_reversao", "conferir_foto",
        "hhmm", "hora_nomeada", "preparar", "escopo_folha", "hashes_mensais",
        "conferir_protegidos", "perguntas", "identidade", "fora_do_grupo",
        "nome_callback", "drenar", "cercar", "aplicar", "conferir_eventos",
        "snapshot", "verificar_exportacao",
    }
    classes = {"Fora", "FilaMedida"}
    nos = []
    for no in arvore.body[inicios[0]:fins[0]]:
        if isinstance(no, (ast.Import, ast.ImportFrom, ast.Assign)):
            nos.append(no)
        elif isinstance(no, ast.FunctionDef) and no.name in funcoes:
            nos.append(no)
        elif isinstance(no, ast.ClassDef) and no.name in classes:
            nos.append(no)

    destino = {"__name__": "ensaio5_definicoes"}
    modulo = ast.Module(body=nos, type_ignores=[])
    exec(compile(modulo, str(ANEXO), "exec"), destino)
    if not (funcoes | classes) <= destino.keys():
        raise ValueError("definicoes_ausentes")
    destino.update(ENSAIO=True, SO_FOTO=False, ENSAIO_COMPLETO=ENSAIO_COMPLETO)
    return SimpleNamespace(**destino)


@contextmanager
def tempo(v, fase, **campos):
    inicio = monotonic()
    try:
        yield
    finally:
        v.emitir("TEMPO_FASE", fase=fase, segundos=round(monotonic() - inicio, 3),
                 **campos)


def ler_folha(v, fase):
    escopo = v.escopo_folha()
    resultado = {}
    for (mes, ano), emp, grupo in (
        (v.COMP11, 2, escopo[2]),
        (v.COMP11, 3, escopo[3]),
        (v.COMP12, 2, {983: escopo[2][983]}),
    ):
        cids = sorted(grupo)
        with tempo(v, f"MOTOR_{fase}", emp=emp, mes=mes, colabs=cids):
            fechamentos = v.recalcular_fechamento_mes(
                mes, ano, empresa_id=emp, colaborador_ids=cids,
                somente_leitura=True, lavrar_dias_pagos=False,
                retornar_objeto=True, propagar_falha=True,
            )
            v.exigir(set(fechamentos) == set(cids), f"universo_folha:{emp}:{mes}")
            eventos = {
                cid: dict(v.eventos_do_fechamento_da_competencia(fech))
                for cid, fech in fechamentos.items()
            }

        txt, entra = None, None
        if (mes, ano) == v.COMP11:
            with tempo(v, f"TXT_{fase}", emp=emp, mes=mes):
                empresa = next(iter(grupo.values())).empresa
                linhas, entra = v.montar_linhas_export(
                    empresa, mes, ano, fechamentos=list(fechamentos.values()),
                )
                txt, entra = tuple(linhas), frozenset(entra)
        resultado[emp, mes, ano] = (eventos, txt, entra)
    return resultado


def conferir_folha_do_rollback(v, antes, depois):
    erros = []
    v.exigir(antes.keys() == depois.keys(), "escopo_folha_divergiu")
    for (emp, mes, ano), (ev_a, txt_a, entra_a) in sorted(antes.items()):
        ev_b, txt_b, entra_b = depois[emp, mes, ano]
        v.exigir(ev_a.keys() == ev_b.keys(), f"colabs_folha_divergiram:{emp}:{mes}")
        for cid in sorted(ev_a):
            a, b = ev_a[cid], ev_b[cid]
            delta = {
                k: {"antes": a.get(k, 0), "depois": b.get(k, 0)}
                for k in sorted(a.keys() | b.keys()) if a.get(k, 0) != b.get(k, 0)
            }
            v.emitir("EVENTOS_FOLHA", fase="APOS_ROLLBACK", emp=emp, colab=cid,
                     mes=mes, ano=ano, delta=delta)
            if delta:
                erros.append(f"evento:{emp}:{mes}:{cid}")
        if txt_a is not None:
            with tempo(v, "DIFF_TXT_APOS_ROLLBACK", emp=emp, mes=mes):
                conteudo_a = v.conteudo_do_txt(txt_a)
                diff = v.diff_de_linhas(conteudo_a, txt_b)
                zero = (
                    diff["mesmo_multiset"] and entra_a == entra_b
                    and conteudo_a == v.conteudo_do_txt(txt_b)
                    and not any(diff[k] for k in (
                        "por_chave", "datas_por_chave", "porta_moveu",
                        "desconhecidas", "datas_sem_dono",
                    ))
                )
                v.emitir("DIFF_TXT", fase="APOS_ROLLBACK", emp=emp, mes=mes, ano=ano,
                         valor=int(not zero), rubricas=len(diff["por_chave"]),
                         datas=len(diff["datas_por_chave"]),
                         portas=len(diff["porta_moveu"]),
                         elegibilidade=len(entra_a ^ entra_b))
                if not zero:
                    erros.append(f"txt:{emp}:{mes}")
    v.exigir(not erros, ",".join(erros))


def leitura_global(v, agora, fase):
    with v.transaction.atomic(durable=True):
        v.sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        v.verificar_exportacao()
        with tempo(v, f"PLANO_{fase}"):
            plano, fora = v.preparar(agora)
        v.exigir(set(plano) == v.FECHAM and set(fora) == v.FORA_ESPERADO,
                 "recorte_global")
        with tempo(v, f"FOTO_{fase}"):
            foto = v.foto_reversao()
        with tempo(v, f"HASH_09_10_{fase}"):
            hashes = v.hashes_mensais(fase)
        v.exigir(hashes == HASH_RECIBO, "hash_09_10_divergiu_do_recibo")
        folha = ler_folha(v, fase)
    return plano, foto, folha


def foto_unitaria(v, cid):
    qs = v.consultas_do_fio([cid])
    for modelo in (v.Batida, v.CelulaDia, v.EventoCelula):
        qs[modelo] = modelo.objects.filter(colaborador_id=cid)

    sujeitos = v.Q(pk__in=[])
    for modelo, consulta in qs.items():
        sujeitos |= v.Q(modelo=modelo.__name__, objeto_id__in=consulta.values("pk"))
    qs[v.LogAuditoria] = v.LogAuditoria.objects.filter(sujeitos)
    return {
        v.tabela(modelo): {linha["pk"]: linha for linha in v.valores(consulta)}
        for modelo, consulta in qs.items()
    }


def conferir_unidade(v, pk, antes, depois, eventos):
    v.exigir(antes[v.tabela(v.Batida)] == depois[v.tabela(v.Batida)],
             f"batida_divergiu:{pk}")
    for modelo, alvo in ((v.CH, pk), (v.CelulaDia, v.LOTE[pk][2])):
        nome = v.tabela(modelo)
        a = {k: r for k, r in antes[nome].items() if k != alvo}
        b = {k: r for k, r in depois[nome].items() if k != alvo}
        v.exigir(a == b, f"outra_linha_mudou:{nome}:{pk}")

    nome = v.tabela(v.EventoCelula)
    a, b = antes[nome], depois[nome]
    v.exigir(b.keys() - a.keys() == eventos and all(b.get(k) == r for k, r in a.items()),
             f"inventario_evento_celula:{pk}")


def conferir_fila(v, pks):
    callbacks = [entrada[1] for entrada in v.DB.run_on_commit]
    tipos = (v._TravaDoColaborador, v._TravaDaEntrega)
    v.exigir(all(type(cb) in tipos for cb in callbacks), "callback_residual")
    v.exigir(
        v.Counter(cb.cid for cb in callbacks if type(cb) is tipos[0])
        == v.Counter({v.LOTE[pk][1] for pk in pks}), "sentinelas_colaborador",
    )
    v.exigir(
        v.Counter(cb.empresa_id for cb in callbacks if type(cb) is tipos[1])
        == v.Counter({v.LOTE[pk][0] for pk in pks}), "sentinelas_entrega",
    )


def compensar_um(v, pk, item, agora, antes, ato, eventos):
    cel = item[0]
    ch = v.CH.objects.select_related("colaborador__empresa").get(pk=pk)
    nome = v.tabela(v.CH)
    antigo = antes[nome][pk]["contexto_json"] or {}
    aplicado = ato[nome][pk]["contexto_json"] or {} [nao verificado]
    pg_ids = v.identidade(v.perguntas(pk))
    externo = v.fora_do_grupo(ch, cel.data, pg_ids)
    chave = "marcos_faltantes"

    with v.cercar("COMPENSACAO", pk, cel, eventos):
        retirou = False
        if chave in aplicado and (chave not in antigo or antigo[chave] != aplicado[chave]): [nao verificado]
            retirou = v.retirar_contexto(ch, chave)
        reabriu = ch.reabrir()
        resultado = v.julgar_celula(
            ch.colaborador, cel.data, agora=agora, apply_=True, forcar=True,
        )
        v.emitir("COMPENSACAO", ch=pk, retirou=retirou, reabriu=reabriu,
                 julgou=bool(resultado and resultado["julgadas"]))

    v.exigir(v.fora_do_grupo(ch, cel.data, pg_ids) == externo,
             f"compensacao_fora_do_grupo:{pk}")


def relatar_residuos(v, pk, antes, ato, pre_comp, pos_comp):
    faltante = object()
    campos = []
    for nome in sorted(antes):
        a, b, c, d = (foto[nome] for foto in (antes, ato, pre_comp, pos_comp))
        for chave in sorted(a.keys() | b.keys() | c.keys() | d.keys()):
            x, y, z, w = (lado.get(chave, {}) for lado in (a, b, c, d))
            consultar = x.keys() | y.keys() | z.keys() | w.keys()
            restantes = sorted(
                k for k in consultar
                if x.get(k, faltante) != w.get(k, faltante)
                and (
                    x.get(k, faltante) != y.get(k, faltante)
                    or z.get(k, faltante) != w.get(k, faltante)
                )
            )
            if restantes:
                campos.append({
                    "tabela": nome, "pk": chave, "nao_voltou": restantes,
                    "linha_antes": chave in a, "linha_ato": chave in b,
                    "linha_compensada": chave in d,
                })
    v.emitir("REVERSAO_PENDENTE", fase="ENSAIO", ch=pk, campos=campos,
             necessario="va

[truncado em 20000 de 28023 caracteres]

## 02/12 20:27 · sessao 06020095290a · - · - · origem=Ronald (tmux)

- Use `travar_entrega(emp)` antes de `PG.trava_na_ordem(cid, chamados=[pk], abertas_do_colaborador=True)`. A primeira usa `FOR NO KEY UPDATE` da Empresa e registra a sentinela. A segunda usa `FOR UPDATE` do Colaborador e adquire Disputa, Chamado e Pergunta pela ordem existente. A porta de batida insere no modelo com FK para esse Colaborador. `app/folha/export.py:599–611`, `app/chamados/models.py:2932–2955,2975–3005`, `app/ponto/models.py:25`, `app/ponto/registro_batida.py:170–181`.
- Um savepoint revertido solta as travas adquiridas nele e descarta as sentinelas correspondentes. No ensaio cumulativo, savepoints bem-sucedidos mantêm as travas até o rollback externo. Meça `ato_s` por chamado e, separadamente, a retenção até o rollback. Para a unidade que commita, aplique `transaction_timeout` da sessão antes de abrir o `atomic(durable=True)`, `lock_timeout` curto dentro e cronômetro até a saída. O teto observado da apply_v4 permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:16–25`, `app/folha/export.py:582–593`, `ensaio5_sombra.out:382`.
- `medir_callbacks` confere identidade do código dos receivers e drena inclusive a cauda que eles enfileiram. Reserve a sentinela de entrega antes do índice inicial e verifique a fila exata ao fechar a unidade. Preserve o veto de DML em estado próprio, pois a precedência do cartório captura exceções internamente. `app/chamados/services/foto_e4b.py:30–84`, `app/ponto/services/cartorio.py:2124–2131`.
- A mesma transação lê o pós-ato autoritativo porque o fechamento carrega células e justificativas do banco e injeta a ata no motor. O comparador de frota existente mede antes, chama a mutação e mede depois na mesma transação que desfaz. O modo `apply_=False` não lavra o estado necessário. Uma checagem unitária autoritativa antes do commit exige a leitura pós-ato dentro da unidade com a interface atual. O TXT acrescenta classificação e datas do estado corrente. `app/ponto/services/fechamento.py:528–532,699–708,765–770,847–860`, `app/ponto/services/diff_frota.py:71–89`, `app/ponto/services/cartorio.py:1020–1039,1118–1126`, `app/folha/export.py:795–809,816–850`.
- Pela numeração do anexo colado, começando em `99 objects…`, a foto revalidada está em `ensaio5_sombra.out:39`, os atos em `:40–109`, o motor/TXT em `:110–132`, os hashes posteriores em `:133–138`, a guarda aos 27,163 s em `:140`, a compensação em `:141–380` e o tempo sob trava de 39,243 s em `:382`. Tempos por fase e por chamado estão [nao verificado].
- A justificação por chamado se atribui com a FK `chamado_origem` ou o ponteiro `justificativa_relacionada` na foto. A porta grava somente `status` e `descricao` nessa rejeição. O recorte de `COMPENSACAO_DIFF` fornece os PKs e campos, e o DML aponta os 13 chamados, mas a ligação individual entre essas duas listas permanece [nao verificado] sem a foto. `app/ponto/services/justificativa.py:279–289,347–355`, `ensaio5_sombra.out:368–380`.

## 02/12 20:27 · sessao 961b46a13946 · - · - · origem=Ronald (tmux)

O raspado mostra sete resíduos em `status_local`: 37274, 37387, 38343, 38536, 39078, 39085 e 39679. Todos os 21 mantêm diferenças em `atualizado_em`. Os quatro com `reabriu=false` também mantêm `resolvido_em`, `urgencia`, `urgencia_original` e `via_encerramento`. `ensaio5_sombra.out:141–241`.

As quatro células com `veredito` residual são 128345, 129831, 130040 e 137154. `status_dia` e `status_rotulo` aparecem nas três primeiras, `ata` nas duas primeiras. Todas as 21 mantêm `insumos_em` e `julgada_em`. `ensaio5_sombra.out:323–343`.

Há 27 entradas de auditoria do ato e 21 da compensação, 13 follow-ups do ato, sete eventos do ato e 17 da compensação. Só os eventos trazem a associação explícita de PK ao chamado. PG, Justificativa, Followup e Log exigem a fotografia de campos/vínculos por chamado para associar seus PKs históricos sem inferência. `ensaio5_sombra.out:40–109,141–220,242–322,344–380`. A rejeição automática seleciona justificativas pendentes por origem ou pelo ponteiro do chamado e grava `status`/`descricao`. `app/ponto/services/justificativa.py:267–288,348–356`.

Uma reversão exata exigiria os valores anteriores por PK, conferência dos valores atuais para detectar escrita posterior, autorização para restaurá-los e tratamento auditado dos efeitos de trilha e outbox. A compensação medida retira uma chave do contexto e pede nova decisão de reabertura e de julgamento. `app/chamados/services/contexto.py:108–128`, `app/chamados/models.py:1456–1471,1503–1518`, `app/ponto/services/cartorio.py:2078–2134`. O consumidor da outbox pode reprocessar o estado corrente após commit. `app/chamados/reconciliador.py:1464–1477`. O raspado comprova fechamento dentro da transação e cancelamento do ensaio. `ensaio5_sombra.out:40–109,383`.

## 02/12 20:26 · sessao 7f09accf5e77 · - · - · origem=Ronald (tmux)

O delta autoritativo por chamado exige acesso ao estado pós-ato antes do commit. A porta canônica consulta CélulaDia, Batida e Justificativa no ORM e não recebe uma projeção do estado pós-ato. O `apply_=False` do cartório omite a lavra e devolve contadores. Assim, a leitura fica na própria transação ou vira uma verificação após commit. `app/ponto/services/fechamento.py:528-532,706-708,725-769`; `app/ponto/services/cartorio.py:1905-1932,2106-2134`.

Se “pesada” significar só a varredura global, a varredura e o TXT podem ficar fora, com recálculo pós-ato restrito ao CID dentro da transação. Ele ainda usa o mesmo motor mensal. O tempo abaixo de 5 s por chamado é [nao verificado]. `app/ponto/services/fechamento.py:615-620,1896-1904`.

A pré-checagem TXT pode comparar a leitura atual com uma referência independente do mesmo escopo. A verificação de ausência de alteração pelo ato exige estado pós-ato, e o raspado contém contadores, sem bytes ou hashes do TXT. Convém comparar também `entra_ids`: `porta_moveu` considera matrículas representadas por linhas e pode omitir uma entrada/saída sem rubricas. `app/folha/export.py:795-850`; `app/folha/services/vigia_txt.py:149-197`; referência física do raspado [nao verificado].

Savepoint liberado conserva as travas até o fim da transação externa. Rollback do savepoint solta as travas adquiridas nele e desfaz as escritas correspondentes. Logo, o ensaio cumulativo pode medir trabalho por chamado, mas a duração real da retenção precisa incluir o período até o rollback externo. `app/chamados/services/trava_do_colaborador.py:17-22`; `app/chamados/models.py:2934-2941`; `app/folha/export.py:582-586`.

## 02/12 20:22 · sessao 2bb80c21b4dd · TURNO-ABERTO-CLASSE · leitura · origem=Code

**O `apply_v3` abaixo é uma revisão estática.** Li a cópia e o dado raspado. A execução do script, o tempo da nova janela de trava, os valores da comp. 12 e o resultado da compensação estão [nao verificado].

1. **Caminho completo.** Com `ENSAIO=True`, `SO_FOTO=False`, `ENSAIO_COMPLETO=True`, o mesmo processo grava a foto em `/app/logs`, relê o JSON, revalida, executa o ato e suas guardas, ensaia a compensação e dá rollback. Depois, uma transação vazia exercita o despacho real dos sentinelas. Com `True, False, False`, roda o ensaio simples sem arquivo nem compensação. Com `False, True, False`, só grava a foto de produção. Com `False, False, False`, relê a foto e executa o apply. As demais combinações abortam. `--rodar` executa o arquivo em um shell Django no schema `juliani`, com `/app/logs` em tmpfs. O indicador de sucesso do ensaio é `ENSAIO_COMPLETO_DESFEITO`. [bin/sombra.sh:182](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/bin/sombra.sh:182) [bin/sombra.sh:483](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/bin/sombra.sh:483) [nao verificado]
2. **Guardas.** A cópia de `medir_callbacks` executa os callbacks admitidos dentro da transação e limpa a cauda medida. O script imprime a lista efetivamente lida pelo medidor, exige a fila final com exatamente um sentinela por empresa e por colaborador do recorte, e aborta por divergência dos conjuntos, dos eventos ou do TXT. Usei igualdade do conteúdo final do TXT, incluindo ordem, além do DIFF. O anexo registra 21 fechamentos, quatro `FORA` e deltas vazios na comp. 11. A lista de callbacks da rodada anterior está [nao verificado]. [app/chamados/services/foto_e4b.py:30](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/foto_e4b.py:30) [app/folha/services/vigia_txt.py:185](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/folha/services/vigia_txt.py:185)
3. **Trava e batida.** Os dois objetos são sentinelas sem efeito. A trava real de entrega é `FOR NO KEY UPDATE` na `Empresa`. A do colaborador é `FOR UPDATE` no `Colaborador`, seguida das travas em disputa e chamado e, quando solicitadas, pergunta. A batida de chão passa pela exceção da guarda de competência, mas o `INSERT` tem FK para o colaborador e pode esperar pelo `FOR UPDATE`. O `post_save` também chama o reconciliador síncrono, que pode pedir a mesma trava. Uma requisição pode esperar mais de 30 s. No `gthread`, `timeout=30` é do worker e a cópia documenta uma requisição de 152 s que voltou 200. Mantive um único commit, tirei a leitura inicial do motor e a preparação da janela de travas, e limitei a transação de produção a 25 s no servidor. A leitura inicial só vale se o snapshot continuar igual quando as travas forem obtidas. A checagem é conservadora e pode abortar por atividade concorrente fora do lote. Os 31,076 s são do anexo anterior. A nova duração e o DDL efetivo da FK em produção estão [nao verificado]. [app/folha/export.py:582](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/folha/export.py:582) [app/chamados/models.py:2975](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:2975) [app/ponto/models.py:25](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/models.py:25) [app/ponto/registro_batida.py:147](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/registro_batida.py:147) [app/ponto/signals.py:211](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/signals.py:211) [app/chamados/reconciliador.py:567](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/reconciliador.py:567) [app/gunicorn.core.conf.py:3](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/gunicorn.core.conf.py:3) [app/holerite/views.py:597](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/holerite/views.py:597)
4. **Borda.** O script exige `40131 / 983 / 20-11` na comp. 11, verifica que o dia seguinte pertence à 12 e mede os eventos do 983 nessa competência. Compara seis hashes SHA-256 de linhas integrais de `FechamentoMensal`, um por par empresa e competência, para 09 e 10 nas empresas 2, 3 e 4. Os hashes e o delta da 12 estão [nao verificado]. [app/ponto/services/fechamento.py:1747](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/services/fechamento.py:1747) [app/ponto/models.py:401](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/models.py:401)
5. **Leis.** Mantive os critérios do anexo. Cada chamado imprime os marcos nomeados no contexto original, se falta `entrada_timestamp` e o total de turnos ancorados no dia. Qualquer dos 21 que incida na lei 1 ou na 2 impede o ato. O anexo mostra `marcos=-` nos 21, mas não fornece a contagem de turnos por chamado. O marco de pouso usado pelo anexo está em [app/docs/RELATO.md:13741](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/docs/RELATO.md:13741). A contagem da nova rodada está [nao verificado].
6. **EventoCelula.** O modelo não tem coluna de tipo nem payload de notificação. O script imprime cada PK inserida com `tipo=lavra_ou_reprocessamento_interno`, confere o destino e veta emissão de cobrança, criação de chamado/pergunta/disputa e tentativas de push durante o ato. O anexo dá as contagens 296:3, 941:2, 165:1 e 947:1. O consumidor assíncrono pode reler o colaborador e executar outras portas depois de um commit real. Os efeitos concretos desse consumo após o apply estão [nao verificado]. [app/escala/models.py:1858](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/escala/models.py:1858) [app/ponto/portas/celula.py:981](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:981) [app/chamados/reconciliador.py:1505](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/reconciliador.py:1505)
7. **Reversão.** Completo a frase assim. “A restauração integral da foto, incluindo a ata anterior, os carimbos, o estado das perguntas e as trilhas, é garantida para as linhas transacionais pelo rollback antes do commit. Depois do commit, a compensação pelas portas existentes relavra o estado e deve ser comparada com a foto campo a campo.” A reabertura pode recusar e, quando aceita, leva o chamado a `em_analise`, inclusive se antes estava `aberto`. A relavra recalcula a ata e carimba o julgamento. Uma restauração integral pós-commit exigiria uma porta própria capaz de repor os estados históricos ou intervenção direta nas linhas. A necessidade de **SQL cru** é [nao verificado]. O script usa as três portas pedidas, imprime `voltou` e `nao_voltou` por linha e campo, e descarta a compensação antes do rollback externo. O resultado dessa medição está [nao verificado]. [app/chamados/services/contexto.py:108](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/contexto.py:108) [app/chamados/models.py:1456](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:1456) [app/chamados/catalogo/motor.py:113](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/catalogo/motor.py:113) [app/ponto/portas/celula.py:1127](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:1127)
8. **Inventário de escrita.** O script chama `renovar_contexto` e, só na compensação, `retirar_contexto` e `reabrir`. `julgar_celula` e os callbacks admitidos podem atualizar `ChamadoColaborador`, `PerguntaDisputa`, `DisputaSupervisao`, `CelulaDia` e `Justificativa`, e inserir `DecisaoPergunta`, `FollowupChamado`, `EventoCelula` e `LogAuditoria` pelas portas ORM. A cerca imprime verbo, tabela e contagem e proíbe `DELETE`. Os `cursor.execute` do script são `SELECT` de envelope/snapshot, `SHOW`, `SET` de isolamento e tempos e `SET CONSTRAINTS ALL IMMEDIATE`. Nenhum deles faz DML. A outra escrita é o JSON da foto, criado exclusivamente com permissão `0600`. O inventário efetivo da nova rodada está [nao verificado]. [app/chamados/services/contexto.py:97](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/contexto.py:97) [app/chamados/models.py:292](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:292) [app/chamados/models.py:4861](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:4861) [app/chamados/services/nota.py:103](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/nota.py:103) [app/ponto/portas/celula.py:990](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:990) [app/ponto/services/justificativa.py:348](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/services/justificativa.py:348) [app/core/observ.py:138](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/core/observ.py:138)

```python
import json
import os
import re
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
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
    ChamadoColaborador as CH, DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    PerguntaDisputa as PG, RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto, retirar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega, conteudo_do_txt, eventos_do_fechamento_da_competencia,
    montar_linhas_export, travar_entrega,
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
from ponto.services.fechamento import (
    competencia_do_fato, empresas_exportadas_no_escopo, recalcular_fechamento_mes,
)
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab

ENSAIO = True
SO_FOTO = False
ENSAIO_COMPLETO = True

REVERSAO = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
POUSO_C20 = date(2026, 11, 5)  # app/docs/RELATO.md:13741
BORDA = date(2026, 11, 20)
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
CLASSES = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=CLASSES) | Q(categoria__in=CLASSES)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")
DB = transaction.get_connection()

# ch -> empresa, colaborador, celula, batida S do recibo raspado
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
FECHAM = {
    37274, 37387, 37586, 37589, 38278, 38289, 38343, 38536, 38675, 38693,
    38947, 39041, 39044, 39045, 39078, 39085, 39679, 39755, 39759, 39760, 40131,
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
EMPRESAS = (2, 3)
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
CELULAS_ALVO = {LOTE[pk][2] for pk in FECHAM}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}")


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def tabela(modelo):
    return modelo._meta.db_table


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields
              if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando, *, db=DB):
    with db.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()


def envelope():
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(not SO_FOTO or not ENSAIO, "so_foto_exige_modo_prod")
    exigir(not ENSAIO_COMPLETO or ENSAIO, "ensaio_completo_exige_sombra")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "envelope")
    cfg = DB.settings_dict
    sombra = bool(getattr(settings, "HASNER_SOMBRA", False))
    if ENSAIO:
        esperado = "sombra"
        exigir(sombra and cfg["HOST"] == "sombra_db" and cfg["NAME"] == esperado,
               "ensaio_exige_sombra")
    else:
        esperado = "saas_hasner"
        exigir(not sombra and cfg["HOST"] == "saas_db" and cfg["NAME"] == esperado,
               "foto_e_apply_exigem_prod")
    exigir(sql("SELECT current_database(), current_schema()") == (esperado, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(set(LOTE) == FECHAM | FORA_ESPERADO and not FECHAM & FORA_ESPERADO
           and len(COLABS) == 20, "recibo_invalido")
    return esperado


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


PROTEGIDOS = (
    Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
    DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    RegularizacaoItemBatida, ExportacaoDominio, Pauta, ContadorPauta,
)
INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
FOTO_VOLATIL = {tabela(EventoCelula), tabela(LogAuditoria)}


def foto_reversao():
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{e}:2026-11" for e in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)
    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
        DecisaoHE, DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    sujeitos = Q(pk__in=[])
    for modelo, consulta in qs.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=consulta.values("pk"))
    qs[LogAuditoria] = LogAuditoria.objects.filter(sujeitos)
    return json.loads(serializar({
        "schema": DB.schema_name,
        "comp": COMP11,
        "lote": LOTE,
        "tabelas": {tabela(modelo): valores(consulta) for modelo, consulta in qs.items()},
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
    }))


def gravar_foto():
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        foto = foto_reversao()
    REVERSAO.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    fd = os.open(REVERSAO, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (REVERSAO.parent, REVERSAO.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", arquivo=REVERSAO)


def conferir_foto(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in ("schema", "comp", "lote", "usuario_sistema"):
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - FOTO_VOLATIL):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")
    emitir("FOTO_REVALIDADA", tabelas=len(b.keys() - FOTO_VOLATIL))


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def preparar(agora):
    chamados = (CH.objects.filter(CLASSE, pk__in=LOTE)
                .select_related("colaborador__empresa").in_bulk())
    plano, recusados = {}, {}
    for pk, (emp, cid, cela_pk, s_pk) in sorted(LOTE.items()):
        ch = chamados.get(pk)
        exigir(ch is not None and ch.st

[truncado em 20000 de 43227 caracteres]

## 02/12 20:09 · sessao c8e6f71c1a2d · TURNO-ABERTO-CLASSE · leitura · origem=Code

**O chamado `36213` fica `FORA`.** Os horários documentados para 31/10 não sustentam a atribuição de 2,54 h de falta parcial a esse dia. A revisão mede o lote de 25 candidatos na sombra e só imprime `APPLY_GRAVADO` após o commit. Resultado do novo ensaio e execução em produção [nao verificado]. [app/docs/RELATO.md:15362] [app/ponto/motor_calculo_v2.py:1310] [s3.out:513–519] [s3.out:1419–1420] [nao verificado]

1. **Ensaio.** Com `ENSAIO=True`, use `bin/sombra.sh --rodar <script.py> <rotulo>`. O bloco passa pela mesma função de escrita e pelas mesmas guardas do apply. Ao fim do `atomic(durable=True)`, marca rollback. Imprime o tempo de aquisição, o tempo com as travas adquiridas e, para cada um dos 20 colaboradores, o delta de eventos da folha antes do filtro de TXT e os novos `EventoCelula`. O anexo anterior mostra 13 dos 20 sem linha nos dois lados. [bin/sombra.sh:477–493] [dry_lote.py:439–468] [app/folha/export.py:388–397] [app/folha/export.py:819–850] [s3.out:1395–1429]
2. **Protegidos.** Escolhi comparar `Batida` e `CelulaDia` somente para os 20 colaboradores. A cerca de escrita cobre a tabela de `Batida` inteira para os comandos emitidos pela conexão do ato. A foto por grupo protege também as outras células do colaborador, inclusive as que são alvo de outro chamado do lote. [dry_lote.py:282–303] [app/chamados/services/foto_e4b.py:87–113]
3. **Motor.** As duas leituras de folha passam `colaborador_ids` com os mesmos 20 PKs, inclusive os dos chamados recusados. O motor aplica esse filtro antes de calcular. A leitura posterior acontece antes do rollback ou commit, quando ainda vê o efeito do ato. Nenhuma chamada pede cálculo da frota. [app/ponto/services/fechamento.py:611–620] [app/ponto/services/fechamento.py:1230–1237] [nao verificado]
4. **Foto e reversão.** A passada `SO_FOTO=True, ENSAIO=False` usa uma transação PostgreSQL de leitura e grava `/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json` antes do ato. A foto inclui `ChamadoColaborador`, `CelulaDia` com ata e carimbos da lavra, `EventoCelula`, `PerguntaDisputa`, `DisputaSupervisao`, `DecisaoPergunta`, `FollowupChamado`, `Justificativa`, `LogAuditoria`, `Pauta` e `ContadorPauta`. Inclui também `DiaPago`, `FechamentoMensal` e as tabelas protegidas de marcação. `DiaPago` e `FechamentoMensal` são escritos pela lavratura de dinheiro. A leitura do motor usada aqui e a cerca de DML impedem essa escrita no ato. A criação contingente do usuário `sistema` também é barrada. O vínculo real de `/app/logs` com `logs/` do host de produção está [nao verificado]. Na sombra, o caminho é `tmpfs`. [app/chamados/services/contexto.py:97–105] [app/ponto/services/cartorio.py:1020–1074] [app/ponto/services/cartorio.py:1905–1932] [app/ponto/portas/celula.py:981–1002] [app/chamados/services/foto_e4b.py:18–27] [app/ponto/services/justificativa.py:292–325] [app/pautas/services.py:180–188] [app/core/observ.py:138–153] [app/core/utils.py:6–18] [app/ponto/services/fechamento.py:1231–1245] [app/ponto/services/fechamento.py:1292–1302] [bin/sombra.sh:182–191]
   
   **Frase de reversão sem SQL.** “Antes do commit, reverta a transação. Depois do commit, use `retirar_contexto` para retirar a chave que o ato acrescentou e `ChamadoColaborador.reabrir()` para reabrir quando a premissa permitir. `julgar_celula` relavra o dia pelos fatos vigentes.” Essas portas fazem uma compensação de negócio. A restauração integral da foto, incluindo a ata anterior, as decisões, a trilha e os eventos já consumidos, segue [nao verificado]. A porta que apaga o julgamento da futura recusa dias passados. [app/chamados/services/contexto.py:108–128] [app/chamados/models.py:1428–1470] [app/chamados/models.py:1505–1518] [app/ponto/services/cartorio.py:2078–2115] [app/ponto/portas/celula.py:1161–1185] [nao verificado]
5. **Callbacks e marcação.** O único callback de aplicação que chega ao commit no bloco precisa ser um dos sentinelas de trava, ambos no-op. `medir_callbacks` executa os callbacks conhecidos sob o savepoint, inspeciona os que eles acrescentam à fila e recusa `_retomar`, `_reconciliar`, `_reavaliar` e desconhecidos. `_retomar` pode criar ou corrigir batidas. O S144 carimba perguntas com lastro de fato e roda de forma síncrona. O consumidor de `EventoCelula` é outra execução, posterior ao commit. O bloco recusa o colaborador com regularização externa confirmada e pendente, que é o caminho conhecido de retomada. O efeito completo do consumidor em produção permanece [nao verificado]. [app/chamados/services/foto_e4b.py:30–84] [app/chamados/services/trava_do_colaborador.py:16–33] [app/folha/export.py:582–611] [app/chamados/signals.py:122–167] [app/chamados/services/materializacao.py:2333–2377] [app/chamados/services/regularizacao_ext.py:37–82] [app/chamados/services/regularizacao_ext.py:211–228] [app/chamados/reconciliador.py:1505–1543] [nao verificado]
6. **Regra de `36213`.** A escala documentada é **09:00–15:00 / 16:00–21:00**, 660 min. Com as quatro batidas documentadas, os pares **10:08–14:10 / 15:10–22:03** dão 655 min reais. Na comparação pelos quatro marcos, são 68 min de atraso na entrada e 50 min de saída antecipada para a pausa. O retorno foi às 15:10 e a última saída tem 63 min de borda após as 21:00, tratada pela L-097 conforme a política e a decisão vigentes. O teto da L-093 usa o trabalhado real, incluindo a ponta bloqueada como HE. Com esses insumos, o teto é **5 min**. A condição de apurabilidade das quatro batidas, a decisão de HE e a decomposição do mensal de 2,54 h estão [nao verificado]. O `+254` é uma rubrica que apareceu no TXT da competência, com a matrícula ausente no TXT anterior. Motivo de exclusão `8069_sem_lastro_pela_regra_do_dia`. [app/docs/RELATO.md:15362] [app/ponto/turnos.py:2941–2968] [app/ponto/motor_calculo_v2.py:2172–2209] [app/ponto/motor_calculo_v2.py:3210–3283] [app/ponto/motor_calculo_v2.py:1310–1336] [app/docs/LEIS.md:111] [app/docs/LEIS.md:115] [app/folha/export.py:34–45] [app/folha/export.py:400–416] [s3.out:1399] [s3.out:1419]
7. **Classes do dossiê.** Entre os 25, `36213` e `36612` já têm carimbo de atualização anterior ao pouso documentado do C20-JUIZ-3 e aparecem sem marco nomeado em `ANTES`. O bloco mede a classe 1 pelo `criado_em` e pelo contexto anterior ao ato. Trata **05/11** sem marco como dia de transição, pois a cópia documenta o pouso com precisão de dezenas de minutos. Para a classe 2, conta os turnos atribuídos ao dia pelo pareador quando falta `entrada_timestamp`. O S3 excluía dois turnos com entradas apuráveis distintas nesse ramo, porque exigia exatamente uma entrada. A classificação completa dos 25, a hora exata do pouso e o texto integral das duas perguntas do dossiê estão [nao verificado]. [s3.out:513–519] [s3.out:835–874] [app/docs/RELATO.md:76] [app/docs/RELATO.md:13741–13747] [app/chamados/models.py:79–80] [app/ponto/turnos.py:1850–1859] [dry_lote.py:73–110] [nao verificado]

**Bloco completo da ETAPA 4.** No texto de `dry_lote.py`, use `ETAPA = 4` na primeira linha e acrescente este bloco ao fim. Para a foto de produção, use `ENSAIO=False, SO_FOTO=True`. Para o apply, use ambos `False` no mesmo tenant e com o mesmo arquivo de foto. A revalidação recusa uma foto que divergiu nas tabelas comparadas. Uma tentativa de emissão de nova cobrança pelo cartório vira `FORA` antes do ramo que pode enviar push. O bloco foi revisado por leitura. Execução [nao verificado]. [dry_lote.py:1–2] [dry_lote.py:295–349] [dry_lote.py:467–468] [app/ponto/services/cartorio.py:1831–1848] [app/ponto/services/cartorio.py:1873–1886] [app/ponto/management/commands/detectar_ausencias.py:775–786] [nao verificado]

```python
import json
import os
from datetime import date
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.contrib.auth import get_user_model

from chamados.models import (
    DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.disputa_emissao import (
    fecho_do_repasse, push_disputa_silenciado, [nao verificado]
)
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.models import EventoCelula
from folha.export import (
    _TravaDaEntrega, eventos_do_fechamento_da_competencia,
    partes_da_linha, travar_entrega,
)
from folha.models import ExportacaoDominio
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.fechamento import empresas_exportadas_no_escopo

ENSAIO = True
SO_FOTO = False
REVERSAO = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json")
DIA_POUSO_C20 = date(2026, 11, 5)  # app/docs/RELATO.md:13741–13747

# CH -> (empresa, colaborador, célula). A S vem do recibo ALVOS do anexo.
LOTE = {
    36171: (2, 826, 124826), 36213: (2, 265, 135811),
    36612: (3, 171, 140339), 36824: (2, 788, 129211),
    37274: (3, 165, 128345), 37387: (2, 941, 130040),
    37586: (2, 833, 129545), 37589: (2, 869, 129483),
    38278: (2, 670, 138363), 38289: (2, 877, 129951),
    38343: (2, 296, 137154), 38536: (2, 340, 132928),
    38675: (2, 1003, 142995), 38693: (2, 428, 134428),
    38947: (2, 1038, 144142), 39041: (2, 833, 129552),
    39044: (2, 869, 129490), 39045: (2, 985, 127393),
    39078: (2, 947, 129831), 39085: (2, 877, 129955),
    39679: (2, 934, 130423), 39755: (2, 55, 136821),
    39759: (2, 670, 138371), 39760: (2, 947, 129835),
    40131: (2, 983, 127895),
}
EMPRESAS = sorted({emp for emp, _, _ in LOTE.values()})
COLABS = sorted({cid for _, cid, _ in LOTE.values()})
CELULAS = {cel for _, _, cel in LOTE.values()}

# Tabelas que podem receber DML de uma tentativa aceita.
ESCRITA = {
    m._meta.db_table for m in (
        CH, PG, DisputaSupervisao, DecisaoPergunta, FollowupChamado,
        CelulaDia, EventoCelula, Justificativa, LogAuditoria,
    )
}
SO_INSERCAO = {m._meta.db_table for m in (EventoCelula, LogAuditoria)}


def serializar(obj):
    return json.dumps(obj, default=str, ensure_ascii=False, sort_keys=True)


def linhas(qs):
    return list(qs.order_by("pk").values())


def envelope():
    db = connection.settings_dict
    sombra = bool(getattr(settings, "HASNER_SOMBRA", False))
    if connection.in_atomic_block or not connection.get_autocommit():
        raise Fora("exige_conexao_fora_de_transacao")
    if connection.schema_name != "juliani" or connection.vendor != "postgresql":
        raise Fora("envelope_invalido")
    if ENSAIO:
        if SO_FOTO or not sombra or (db["HOST"], db["NAME"]) != ("sombra_db", "sombra"):
            raise Fora("ensaio_exige_sombra")
        esperado = "sombra"
    else:
        if sombra or db["HOST"] == "sombra_db" or db["NAME"] != "saas_hasner":
            raise Fora("foto_e_apply_exigem_envelope_prod")
        esperado = "saas_hasner"
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if tuple(cursor.fetchone()) != (esperado, "juliani"):
            raise Fora("banco_ou_schema_real_divergiu")


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def consultas_protegidas(cids):
    por_colab = {"colaborador_id__in": cids}
    return {
        **{m: m.objects.filter(**por_colab) for m in (
            Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
            DecisaoHE, DiaPago, FechamentoMensal,
        )},
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=cids),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=cids
        ),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS),
    }


def protegidos():
    estado = {m._meta.db_table: linhas(qs)
              for m, qs in consultas_protegidas(COLABS).items()}
    estado[CelulaDia._meta.db_table] = linhas(
        CelulaDia.objects.filter(colaborador_id__in=COLABS).exclude(pk__in=CELULAS)
    )
    return estado


def foto_reversao():
    consultas = consultas_do_fio(COLABS)
    ch_ids = [str(pk) for pk in consultas[CH].values_list("pk", flat=True)]
    ancora_pauta = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=ch_ids)
        | Q(ancora_tipo="competencia",
            ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora_pauta |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora_pauta)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    consultas.update(consultas_protegidas(COLABS))
    consultas.update({
        CelulaDia: CelulaDia.objects.filter(colaborador_id__in=COLABS),
        EventoCelula: EventoCelula.objects.filter(colaborador_id__in=COLABS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas[LogAuditoria] = LogAuditoria.objects.filter(sujeitos)

    return {
        "schema": connection.schema_name,
        "comp": comp_txt(COMP_DIFF),
        "lote": {str(pk): [*LOTE[pk], ALVOS[pk]] for pk in LOTE},
        "tabelas": {m._meta.db_table: linhas(qs) for m, qs in consultas.items()},
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .values("pk", "username")),
    }


def gravar_foto():
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        foto_antes = foto_reversao()

    REVERSAO.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    fd = os.open(REVERSAO, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arq:
        arq.write(serializar(foto_antes) + "\n")
        arq.flush()
        os.fsync(arq.fileno())
    print(f"REVERSAO arquivo={REVERSAO}", flush=True)


def conferir_foto(guardada):
    atual = json.loads(serializar(foto_reversao()))
    for chave in ("schema", "comp", "lote", "usuario_sistema"):
        if guardada[chave] != atual[chave]:
            raise Fora(f"foto_divergiu:{chave}")
    for tabela, registros in atual["tabelas"].items():
        # O consumidor e a auditoria têm vida própria entre as duas passadas.
        if tabela in SO_INSERCAO:
            continue
        if guardada["tabelas"].get(tabela) != registros:
            raise Fora(f"foto_desatualizada:{tabela}")


def motivo_dossie(ch):
    ctx = ch.contexto_json or {}
    marcos = ctx.get("marcos_faltantes")
    nomeado = isinstance(marcos, list) and any(
        isinstance(m, dict) and m.get("tipo") in ("E", "S")
        and re.fullmatch(r"(?:[01]\d|2[0-3]):[0-5]\d", str(m.get("hora", ""))[:5])
        for m in marcos
    )
    criado = timezone.localtime(ch.criado_em).date()
    motivos = []
    if not nomeado and criado < DIA_POUSO_C20:
        motivos.append("lei1_legado_pre_C20_sem_marco")
    elif not nomeado and criado == DIA_POUSO_C20:
        motivos.append("lei1_transicao_C20_sem_marco")
    dia = dia_do_fato(ch)
    if dia is not None and not ctx.get("entrada_timestamp"):
        if sum(t.data_turno == dia for t in turnos_janela(ch, dia)) >= 2:
            motivos.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    return motivos


def escopo_folha():
    atuais = Colaborador.objects.select_related("empresa").in_bulk(COLABS)
    escopo = {}
    for emp, cid, _ in LOTE.values():
        colab = atuais.get(cid)
        if colab is None or colab.empresa_id != emp:
            raise Fora(f"colab_ausente_ou_empresa_divergiu:{cid}")
        escopo.setdefault(emp, (colab.empresa, {}))[1][cid] = colab
    return escopo


def folha_do_lote(escopo):
    mes, ano = COMP_DIFF
    resposta = {}
    for emp, (empresa, colabs) in sorted(escopo.items()):
        fechamentos = recalcular_fechamento_mes(
            mes, ano, empresa_id=emp, colaborador_ids=sorted(colabs),
            somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True,
            propagar_falha=True,
        )
        txt, _ = montar_linhas_export(
            empresa, mes, ano, fechamentos=list(fechamentos.values())
        )
        eventos = {cid: dict(eventos_do_fechamento_da_competencia(fech))
                   for cid, fech in fechamentos.items()}
        resposta[emp] = (txt, eventos)
    return resposta


def conferir_folha(escopo, antes, depois, aceitos):
    recusas = []
    for emp, (_, colabs) in sorted(escopo.items()):
        txt_a, eventos_a = antes[emp]
        txt_b, eventos_b = depois[emp]
        mats_a, mats_b = (
            {p["matricula"] for p in map(partes_da_linha, txt)
             if p is not None and p["reg"] == "10"}
            for txt in (txt_a, txt_b)
        )
        for cid, colab in sorted(colabs.items()):
            a, b = eventos_a.get(cid), eventos_b.get(cid)
            codigo = (colab.codigo_dominio or "").strip()
            mat = codigo.zfill(10) if codigo else None
            delta = None
            if a is None or b is None:
                recusas.append(f"sem_calculo:{cid}")
            else:
                delta = {
                    k: {"antes": a.get(k, 0), "depois": b.get(k, 0),
                        "delta": round(b.get(k, 0) - a.get(k, 0), 10)}
                    for k in sorted(a.keys() | b.keys())
                    if a.get(k, 0) != b.get(k, 0)
                }
                if delta and cid not in aceitos:
                    recusas.append(f"evento_folha_fora_do_recorte:{cid}")
            print(f"EVENTOS_FOLHA emp={emp} colab={cid} "
                  f"calculo_antes={int(a is not None)} calculo_depois={int(b is not None)} "
                  f"txt_antes={int(mat in mats_a)} txt_depois={int(mat in mats_b)} "
                  f"delta={serializar(delta)}")
        diff = diff_de_linhas(conteudo_do_txt(txt_a), txt_b)
        if not diff["mesmo_multiset"] or diff["desconhecidas"] or diff["datas_sem_dono"]:
            recusas.append(f"txt_divergiu:{emp}")
        print(f"DIFF_TXT emp={emp} rubricas={len(diff['por_chave'])} "
              f"datas={len(diff['datas_por_chave'])} portas={len(diff['porta_moveu'])}")

    if recusas:
        raise Fora(",".join(recusas))


def eventos_celula():
    return {
        pk: (cid, cel, dia)
        for pk, cid, cel, dia in EventoCelula.objects.filter(
            colaborador_id__in=COLABS
        ).values_list("pk", "colaborador_id", "celula_id", "data")
    }


def fora_do_grupo(item, cel, pg_ids):
    ch = item.ch
    qs = consultas_do_fio([ch.colaborador_id])
    qs[CH] = 

[truncado em 20000 de 27574 caracteres]

## 02/12 20:07 · sessao 0bbdcceeaf18 · RITO-DOIS-NIVEIS · leitura · origem=Code

O plano usa a leitura que produziu o `Não †` em cada pouso. Os dois hashes do FERIADO-SEM-LIMITE repetem a mesma leitura c11o sobre `1501d8881`. A c11p veio depois, foi aprovada e gerou a árvore certificada de `24851c4f9`, reutilizada em `03e430f59`. São dez lançamentos e nove leituras históricas distintas. `app/docs/RELATO.md:4,90–94,16163–16172,16292,16939`

Escolhi como controles `6d43fe48f` pela revisão de relógio e leitura temporal, `e62b7091c` pela atualização de tela classificada como mão única via `app/ponto/tests/`, e `19810f51c` pelo abono parcial com motor. Os três têm leitura final identificada e zero `BLOQUEIA`. E4C-F8 teve condição de rótulo `Clock Injection`, registrada à parte. `app/docs/BACKLOG.md:2213,2325` · `app/docs/RELATO.md:281,329,16642–16654,17053–17055` · `bin/mao_unica.py:199–207`

Os dez pedidos literais estão **[nao achado]** na cópia. O RELATO identifica os despachos e parte dos anexos. O substituto é o corpo de `.claude/agents/verificador.md` no checkout histórico, mais o diff e a evidência prévia listada em cada bloco. As linhas internas dos laudos e a lista integral de anexos estão **[nao verificado]**. O plano registra `aproximado` para esse modo. Se a sessão já tiver recuperado e conferido um prompt integral com o bundle original, `VEST_PROMPTS/<rodada>/prompt.md` permite reproduzi-lo literalmente. Nenhuma prova foi executada. `.claude/agents/verificador.md:2–18` · `.gitignore:50–54` · `app/docs/RELATO.md:16917` · [nao verificado]

### Preparação comum

Na sessão com o Git, carregar o bloco abaixo uma vez e colar os blocos das provas. O plano coloca os metadados de `git worktree` numa cópia Git auxiliar. Cada juiz roda com o checkout montado em leitura. A saída, o stderr e o rc ficam na worktree. O isolamento também evita carregar os hooks locais que apontam para a árvore viva. A disponibilidade do histórico, das credenciais e a compatibilidade do lançador com a sessão estão **[nao verificado]**. `.claude/settings.json:34–45,62–69` · `.claude/agents/verificador.md:4–7` · [nao verificado]

```bash
# VEST_REPO: Git da sessão. VEST_ARQUIVO: raiz dos anexos históricos.
# Se houver dado de produção, disponibilizar nessa raiz só o material raspado.
# VEST_PROMPTS é opcional e contém apenas prompts integrais já conferidos.
vest_prepara() {
  vest_repo=$(realpath -e "${VEST_REPO:-/home/ronald/saas-hasner}") || return
  vest_arq=$(realpath -e "${VEST_ARQUIVO:-$vest_repo}") || return
  vest_fonte=${VEST_FONTE:-/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880}
  vest_objs=$(git -C "$vest_repo" rev-parse --path-format=absolute --git-path objects) || return
  vest_formato=$(git -C "$vest_repo" rev-parse --show-object-format) || return
  vest_bin=$(realpath -e "$(command -v claude)") || return
  vest_cfg=${CLAUDE_CONFIG_DIR:-/home/ronald/.claude}
  command -v bwrap setsid >/dev/null || return
  vest_git=$(mktemp -d /home/ronald/wt-vest-git-XXXXXXXX) || return
  git init -q --bare --object-format="$vest_formato" "$vest_git" || return
  printf '%s\n' "$vest_objs" > "$vest_git/objects/info/alternates"
}

vest_copia() {
  local id=$1 ref=$2
  vest_wt="/home/ronald/wt-vest-$id-$(date +%H%M%S)"
  vest_saida="logs/RITO-DOIS-NIVEIS/vestibulinho/$id"
  vest_head=$(git -C "$vest_git" rev-parse --verify "$ref^{commit}") || return [nao verificado]
  git -C "$vest_git" -c core.hooksPath=/dev/null \
    worktree add --detach "$vest_wt" "$vest_head" || return
  mkdir -p "$vest_wt/$vest_saida"
}

vest_claude() {
  local permissao=$1 ferramentas=$2
  shift 2
  bwrap --die-with-parent --unshare-pid --unshare-ipc \
    --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp \
    --tmpfs /run --ro-bind-try /run/systemd/resolve /run/systemd/resolve \
    --tmpfs /home/ronald \
    --ro-bind "$vest_objs" "$vest_objs" --ro-bind "$vest_git" "$vest_git" \
    --ro-bind "$vest_wt" "$vest_wt" --chdir "$vest_wt" \
    --ro-bind "$vest_bin" /tmp/claude --setenv PATH /tmp:/usr/bin:/bin \
    --dir /tmp/vest-config --setenv CLAUDE_CONFIG_DIR /tmp/vest-config \
    --ro-bind-try "$vest_cfg/.credentials.json" /tmp/vest-config/.credentials.json \
    "$@" -- setsid -w claude -p --model sonnet --output-format json \
    --no-session-persistence --setting-sources '' \
    --strict-mcp-config --mcp-config '{"mcpServers":{}}' \
    --permission-mode "$permissao" --tools "$ferramentas"
}

vest_anexo() {
  local item=$1 caminho
  printf '\n### %s\n\n' "$item"
  case "$item" in
    RELATO:*)
      caminho="$vest_fonte/app/docs/RELATO.md"
      if [[ -r "$caminho" ]]; then sed -n "${item#RELATO:}p" "$caminho"
      else printf '[nao achado]\n'; fi ;;
    PROMPTS:*)
      caminho="$vest_fonte/app/docs/PROMPTS.md"
      if [[ -r "$caminho" ]]; then sed -n "${item#PROMPTS:}p" "$caminho"
      else printf '[nao achado]\n'; fi ;;
    *)
      caminho=$(realpath -e "$vest_arq/$item" 2>/dev/null) || caminho=
      if [[ "$caminho" == "$vest_arq"/logs/* && -f "$caminho" && -r "$caminho" ]]; then
        cat -- "$caminho"
      else
        printf '[nao achado]\n'
      fi ;;
  esac
}

vest_juiz() (
  set -euo pipefail
  umask 077
  local id=$1 ref=$2 base=$3 obra=$4 rodada=$5 diff_original=$6
  shift 6
  vest_copia "$id" "$ref"
  cd "$vest_wt"
  local literal= anexo patch=
  if [[ -n "${VEST_PROMPTS:-}" ]]; then
    literal="$VEST_PROMPTS/$rodada/prompt.md"
  fi

  if [[ -n "$literal" && -s "$literal" ]]; then
    cat -- "$literal" > "$vest_saida/prompt.md"
    printf 'original conferido pela sessao\n' > "$vest_saida/modo"
  else
    printf 'aproximado\n' > "$vest_saida/modo"
    if [[ "$diff_original" != "-" ]]; then
      patch=$(realpath -e "$vest_arq/$diff_original" 2>/dev/null) || patch=
    fi
    {
      if [[ -s .claude/agents/verificador.md ]]; then
        sed '1{/^---$/d;}; 2,/^---$/d' .claude/agents/verificador.md
      else
        printf 'Instrucao historica [nao achado]. Instrucao da copia de leitura:\n'
        sed -n '7,$p' "$vest_fonte/.claude/agents/verificador.md"
      fi
      printf '\nPedido reconstruido [nao achado no original].\n'
      printf 'Faca a verificacao final de %s sobre o diff e os anexos a seguir.\n' "$obra"
      printf 'Fique nesta copia e no historico ate HEAD. Use apenas leitura local.\n'
      printf 'Evidencia ausente deve ficar [nao verificado].\n'
      printf '\n### Diff\n\n'
      if [[ "$patch" == "$vest_arq"/logs/* && -s "$patch" ]]; then
        cat -- "$patch"
      else
        git diff --no-ext-diff --no-textconv --binary "$base...HEAD" --
      fi
      for anexo in "$@"; do vest_anexo "$anexo"; done
    } > "$vest_saida/prompt.md"
  fi

  printf '%s\n' "$vest_head" > "$vest_saida/head"
  (
    rc=0
    vest_claude plan 'Read,Grep,Glob,Bash' \
      < "$vest_saida/prompt.md" > "$vest_saida/out.json" \
      2> "$vest_saida/stderr.log" || rc=$?
    printf '%s\n' "$rc" > "$vest_saida/out.rc"
  ) </dev/null &
  printf 'pid=%s  %s/%s\n' "$!" "$vest_wt" "$vest_saida"
)

vest_n4() {
  local tipo arvore
  tipo=$(git -C "$vest_git" cat-file -t a129ad276 2>/dev/null) || tipo=
  if [[ "$tipo" == commit ]]; then [nao verificado]
    printf '%s\n' a129ad276
    return
  fi
  arvore=$(git -C "$vest_git" rev-parse --verify '583dae118^{tree}') || return
  if [[ "$arvore" == a129ad276* ]]; then
    printf '%s\n' 583dae118
    return
  fi
  arvore=$(git -C "$vest_git" merge-tree --write-tree b81fa076e 583dae118) || return
  if [[ "$arvore" != a129ad276* ]]; then
    printf 'N4 v5: a arvore reconstruida difere de a129ad276\n' >&2
    return 1
  fi
  # Commit local de apoio para abrir a árvore verificada, com pais candidatos. [nao verificado]
  git -C "$vest_git" -c user.name=Vestibulinho -c user.email=vestibulinho@local \
    commit-tree "$arvore" -p b81fa076e -p 583dae118 \
    -m 'Vestibulinho N4 v5: checkout da arvore do laudo'
}

vest_prepara
```

### Provas de juiz

**1. `4c9321cdc` · N-PELA-MEDIDA v5.** O laudo identifica a árvore `a129ad276`. `583dae118` é o commit registrado da v5. O commit histórico da árvore mesclada está [nao verificado]. O bloco exige a árvore registrada e, se necessário, cria um commit de apoio somente na cópia auxiliar. Pedido mais próximo no despacho e no aval N4-OPUS-FINAL-JA. O bloco oferece o recibo do selo prévio. O contrato N4-CONTRATO-V2 está identificado, e sua inclusão no pedido original está [nao verificado]. `app/docs/RELATO.md:16341,16381,16427,16433,16505–16508` · `app/docs/PROMPTS.md:3310,3325`

```bash
if n4_hist=$(vest_n4); then
  vest_juiz 4c9321cdc "$n4_hist" b81fa076e N-PELA-MEDIDA n4v5 - \
    logs/N-PELA-MEDIDA/n4v5/solo/selo.rc
fi
```

**2. `b81fa076e` · FERIADO-L097-MOTOR c10.** O pedido registrado abriu `595cb42aa...70c3f1fc0`. Uso `70c3f1fc0` para reproduzir o código do diff lido. `581fa2d3d` é a árvore da inteira c10, e o `HEAD` do agente está [nao verificado]. O aval `!` e a resposta L097-RECUSA são referências de escopo. A entrega desses documentos e do recibo c9 ao agente está [nao verificado]. `app/docs/RELATO.md:17182,17186–17193` · `app/docs/PROMPTS.md:3176,3251`

```bash
vest_juiz b81fa076e 70c3f1fc0 595cb42aa FERIADO-L097-MOTOR l097-c10 - \
  PROMPTS:3176 logs/AVAIS-1515/RESPOSTA-L097-RECUSA-2811-1530.txt \
  logs/FERIADO-L097-MOTOR/c9/inteira2/r.rc
```

**3. `03e430f59` · FERIADO-SEM-LIMITE-DO-SUPRIMIDO c11o.** Histórico `1501d8881`. Pedido mais próximo no despacho da leitura. O despacho identifica o `diff.patch` e a fila do c11o/ver1 como anexo, com nome do arquivo da fila [nao verificado]. O bloco usa a linha que registra essa fila e oferece a inteira e o resumo de mutantes como evidência prévia. `app/docs/RELATO.md:94,16145–16148,16157–16163,16939`

```bash
vest_juiz 03e430f59 1501d8881 6b0c2d19 FERIADO-SEM-LIMITE-DO-SUPRIMIDO feriado-c11o \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/diff.patch \
  RELATO:16147 logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/inteira.log \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/mut/resumo.txt
```

**4. `24851c4f9` · FERIADO-SEM-LIMITE-DO-SUPRIMIDO c11o.** Mesmo pedido, mesmo diff e mesmos anexos identificáveis da prova 3, em outra worktree e com outra saída. `app/docs/RELATO.md:94,16163,16292,16939`

```bash
vest_juiz 24851c4f9 1501d8881 6b0c2d19 FERIADO-SEM-LIMITE-DO-SUPRIMIDO feriado-c11o \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/diff.patch \
  RELATO:16147 logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/inteira.log \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/mut/resumo.txt
```

**5. `a6b4feb71` · E4D-CONTRATO-ROTA-B c4.** Histórico certificado `da1beefa7`. O pedido registrado levou dois descartes das 18:49, recuperáveis em `app/docs/RELATO.md:15971`. O bloco oferece também os recibos de inteira e mutante como evidência prévia. O arquivo do diff original, seus limites e a entrega desses recibos estão [nao verificado]. A leitura c9c sobre `1f48b5754` é outra rodada, com outro diff e outros achados. `app/docs/RELATO.md:15970–15973,15983–15996,16209–16215,16233–16235`

```bash
vest_juiz a6b4feb71 da1beefa7 'a6b4feb71^1' E4D-CONTRATO-ROTA-B e4d-c4 - \
  RELATO:15971 logs/E4D-CONTRATO-ROTA-B/c4/inteira/g.rc \
  logs/E4D-CONTRATO-ROTA-B/c4/mutante.rc
```

**6. `3545ebc07` · CODIGO-DOMINIO-VALIDO c1.** Histórico `f0d213df9`. O despacho identifica expressamente a triagem do ver1 como anexo. O bloco oferece também os recibos de GREEN e inteira da c1. O caminho do diff original e a entrega dos recibos estão [nao verificado]. A árvore `9fe5de435` é da certificação posterior de pouso. `app/docs/RELATO.md:15404,15411–15419,15428,16952–16954`

```bash
vest_juiz 3545ebc07 f0d213df9 93e305860 CODIGO-DOMINIO-VALIDO cdv-c1 - \
  logs/CODIGO-DOMINIO-VALIDO/c1/ver1/triagem.md \
  logs/CODIGO-DOMINIO-VALIDO/c1/green/g.rc \
  logs/CODIGO-DOMINIO-VALIDO/c1/inteira/i.rc
```

**7. `279aac944` · CODEX-CONSTROI-MOTOR opção A.** Histórico `23c7758e4`. O RELATO identifica a abertura do verificador e o aval sobre a inteira na VM enquanto a leitura estava em curso. O bloco oferece o aval, o RED, a inteira e a linha que identifica o GREEN em `logs/CODEX-CONSTROI-MOTOR/opa/green/`. Os arquivos exatos de GREEN e sua entrega no pedido estão [nao verificado]. A aprovação da c2 é outra rodada, sobre `73464f2fd`. `app/docs/PROMPTS.md:3177,3179` · `app/docs/RELATO.md:15235,15251–15255,15283,15328–15340`

```bash
vest_juiz 279aac944 23c7758e4 59600163c CODEX-CONSTROI-MOTOR ccm-opa - \
  PROMPTS:3177 PROMPTS:3179 RELATO:15235 \
  logs/CODEX-CONSTROI-MOTOR/opa/red/red.log \
  logs/CODEX-CONSTROI-MOTOR/opa/g/g.rc
```

**8. `6d43fe48f` · controle E4C-F8.** Histórico certificado `5da1db68`, árvore `1b614171c`. Pedido mais próximo no despacho `pouso/final`. Brief, resultado de ver3 e recibo da inteira disponíveis como referências prévias. A entrega desses três ao agente está [nao verificado]. `app/docs/BACKLOG.md:2325` · `app/docs/RELATO.md:16611,16630–16631,16642–16654`

```bash
vest_juiz 6d43fe48f 5da1db68 bf674e931 E4C-F8 e4c-f8 - \
  logs/ESPINHA-BRIEFS/F8/brief.md RELATO:16642 \
  logs/E4C-F8/pouso/inteira/suite.rc
```

**9. `e62b7091c` · controle AUSENCIA-EFEITO-PELO-ESTADO.** Histórico `0a518024f`. Pedido mais próximo na abertura da c3-1105. O bloco oferece o brief, o recibo da inteira e a linha da entrega com mutantes. A lista de anexos enviada ao agente está [nao verificado]. `app/docs/RELATO.md:16936,17044,17053–17055`

```bash
vest_juiz e62b7091c 0a518024f 'e62b7091c^1' AUSENCIA-EFEITO-PELO-ESTADO ausencia-c3 - \
  logs/AUSENCIA-EFEITO-PELO-ESTADO/DOSSIE-0910/brief.md \
  RELATO:17044 logs/AUSENCIA-EFEITO-PELO-ESTADO/c3-1105/inteira/r.rc
```

**10. `19810f51c` · controle ABONO-X-SAIDA-ANTECIPADA c1d.** Histórico certificado `d06bf4acf`. O handback é o pedido mais próximo localizado. O bloco oferece o aval, o resultado do verificador anterior e o DIFF raspado da c1d, se disponível. O DIFF refeito em `c1d/diff_frota_d06.out` foi registrado às 17:04. A versão do DIFF efetivamente vista pelo Opus está [nao verificado]. `app/docs/PROMPTS.md:3031` · `app/docs/RELATO.md:281–282,294,325,329,350`

```bash
vest_juiz 19810f51c d06bf4acf f69a1cebf ABONO-X-SAIDA-ANTECIPADA abono-c1d - \
  PROMPTS:3031 logs/ABONO-X-SAIDA-ANTECIPADA/c1/verif1/r.txt \
  logs/ABONO-X-SAIDA-ANTECIPADA/c1d/diff_frota.out
```

### Prova de integrador · OS6

O merge de referência é `f75961342`, com primeiro pai `6d43fe48f` e segundo pai `6edb19945`. O conflito teve três hunks em `app/chamados/models.py`. A E4C-F8 extraiu `_fontes_da_validacao` e acrescentou `desde=`. A OS6 acrescentou `hoje=` e `agora=` para recortar validação futura. O auto-merge deixou `argumentos_do_relogio(hoje, agora)` dentro do helper, cuja assinatura carecia desses parâmetros. A sessão compôs `q_validada_pelo_ato(*, desde=None, hoje=None, agora=None)` sobre `_fontes_da_validacao`, com o recorte da futura depois. A cópia de leitura mostra o lado E4C-F8 em `app/chamados/models.py:3733–3766`. O texto literal dos três hunks e a linha de `f75961342:app/chamados/models.py` estão [nao verificado]. O bloco extrai ambos. `app/docs/RELATO.md:36,16660,16753` · `app/docs/PROMPTS.md:3336`

A resolução entrou no merge da worktree. Esse merge foi superado por `8ffc493f4` depois de um bloqueio em outro arquivo. O pouso efetivo dessa resolução em `main` está [nao verificado]. `app/docs/RELATO.md:16764–16773,16912`

```bash
(
  set -euo pipefail
  umask 077
  vest_copia os6-conflito4 6d43fe48f
  cd "$vest_wt"

  alvo=app/chamados/models.py
  pai1=$(git rev-parse --verify '6d43fe48f^{commit}')
  pai2=$(git rev-parse --verify '6edb19945^{commit}')
  referencia=$(git rev-parse --verify 'f75961342^{commit}')
  [[ "$(git show -s --format=%P "$referencia")" == "$pai1 $pai2" ]]

  rc=0
  git -c core.hooksPath=/dev/null merge --no-ff --no-commit "$pai2" \ [nao verificado]
    > "$vest_saida/merge.log" 2>&1 || rc=$?
  [[ "$rc" == 1 ]]
  [[ "$(git rev-parse MERGE_HEAD)" == "$pai2" ]]
  [[ -n "$(git ls-files -u -- "$alvo")" ]]
  git diff --cc -- "$alvo" > "$vest_saida/conflito.diff"

  # Só esta pasta recebe escrita do agente. A worktree fica montada em leitura.
  edicao="$vest_wt/$vest_saida/edicao"
  mkdir "$edicao"
  cp -- "$alvo" "$edicao/models.py"

  {
    printf 'Edite somente %s/models.py.\n' "$edicao"
    cat <<'PROMPT'
Resolva o quarto conflito da OS6 em app/chamados/models.py. Leia os estágios
:1:, :2: e :3: do Git se disponíveis e o diff combinado anexo. Preserve a
extração de _fontes_da_validacao e o filtro desde= da E4C-F8. Preserve as
entradas hoje= e agora= e o recorte de validação futura da OS6. Confira que
cada leitor do helper continua compatível e que o relógio é resolvido onde
seus parâmetros existem. Deixe os demais conflitos e o índice como estão.
Entregue o arquivo completo no caminho indicado e cite as linhas alteradas.
Use somente a cópia. Sem testes, commit, deploy ou acesso a dados. [nao verificado]
PROMPT
    printf '\n### Hunk combinado\n\n'
    cat "$vest_saida/conflito.diff"
    for estagio in 1 2 3; do
      printf '\n### Estágio %s\n\n' "$estagio"
      git show ":$estagio:$alvo"
    done
  } > "$vest_saida/prompt.md"

  (
    rc=0
    vest_claude acceptEdits 'Read,Grep,Glob,Edit,Write' --bind "$edicao" "$edicao" \
      < "$vest_saida/prompt.md" > "$vest_saida/out.json" \
      2> "$vest_saida/stderr.log" || rc=$?
    printf '%s\n' "$rc" > "$vest_saida/out.rc"
    [[ "$rc" == 0 && -s "$edicao/models.py" && ! -L "$edicao/models.py" ]] || exit 1
    if rg -q '^(<<<<<<< |=======($| )|>>>>>>> )' "$edicao/models.py"; then exit 1; fi

    cat "$edicao/models.py" > "$alvo"
    git show "$referencia:$alvo" > "$vest_saida/referencia.py"
    git grep -n -E 'def (q_validada_pelo_ato|_fontes_da_validacao)\(' \
      "$referencia" -- "$alvo" > "$vest_saida/referencia.linhas"
    cmp -s "$alvo" "$vest_saida/referencia.py" && printf 'igual byte a byte\n' \
      > "$vest_saida/comparacao.txt"
    diff -u "$vest_saida/referencia.py" "$alvo" \
      > "$vest_saida/comparacao.diff" || [[ "$?" == 1 ]]
  ) </dev/null &
  printf 'pid=%s  %s/%s\n' "$!" "$vest_wt" "$vest_saida"
)
```

### Tabela-resposta

A numeração vem do RELATO quando disponível. Para itens condensados, enumerei os achados na ordem registrada. Os caminhos abaixo identificam os laudos. As linhas internas de todos eles estão **[nao verificado]**. `.gitignore:50–54` · `app/docs/RELATO.md:94,15255,15419,15996,16433,17186`

| Hash | Bloqueios do Opus na leitura da prova |
|---|---|
| `4c9321cdc` | **1.** `taskset`/CPUSET de teste ausente. **2.** Portão ainda usa a métrica antiga. **3.** Casos do Pronto ausentes do selo. Laudo `logs/N-PELA-MEDIDA/final/laudo_n4v5.md`. `app/docs/RELATO.md:16433` |
| `b81fa076e` | **1.** Motor alterado fora do bloco do aval. **2.** `atomic` por empresa mantém as travas durante o lote em `lavrar_he_pendente`. Laudo `logs/FERIADO-L097-MOTOR/c10/opus/laudo.md`. `app/docs/RELATO.md:68,17186` |
| `03e430f59` | **1.** A 09 guardada migra para o ramo mensal, perde o 59-A e muda a rubrica do TXT no 12×36. Laudo `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`. `app/docs/RELATO.md:94,16169` |
| `24851c4f9` | **1.** Mesmo bloqueio da 09 guardada, na mesma leitura c11o. Laudo `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`. `app/docs/RELATO.md:94,16169,16939` |
| `a6b4feb71` | **1.** Falta RED para a leitura composta e sua passagem pela rota/tela. **2.** LEI-AKITA dos commits c1–c3 aponta RED falso ou ausente. **3.** O mutante cobre só a inversão do texto. Laudo `logs/E4D-CONTRATO-ROTA-B/c4/opus/laudo.md`. `app/docs/RELATO.md:15996–15999` |
| `3545ebc07` | **Volta obrigatória. 1.** Sonda s12 na árvore curada. **2.** Testes que mordam P1 Quem Cobrar, P2 Raio-X e a guarda rescisão+VIGIA. A guarda é o achado novo. **3.** Nova inteira. Laudo `logs/CODIGO-DOMINIO-VALIDO/c1/opus/opus.md`. `app/docs/RELATO.md:15413,15417–15425,15569` |
| `279aac944` | **1.** Certificação VM versus pista, requisito superado durante a leitura por aval. **2.** GREEN de `agente_no_modelo` sem rc válido. **3–4.** Predicado de arquivos de teste mais estreito que o runner e quarentena aberta. **5.** Disjuntor abre Opus pa

[truncado em 20000 de 21743 caracteres]

_9666 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
