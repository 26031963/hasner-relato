# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 16:33** · publicado em **06/12/2026 16:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 16:33 · sessao 9e3590b32d9c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em main e c4 sob a mesma trava da sombra | onde: app/docs/RELATO.md:500, bin/sombra.sh:182  
leis lidas: L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), ATELA-L088-0612-1310 (`app/docs/PROMPTS.md:3578`), E2 (`CLAUDE.md:150`) e O217 (`bin/sombra.sh:609`).

- **D1 e D2.** A definição histórica está em `app/docs/RELATO.md:3684` nesta cópia. `contexto_calendario` entrega a frase de `do_dia` e o status de `status_dos_dias_lavrados`. A sonda conta D1 quando a frase contém “Em aberto” e o status dispensa decisão. Conta D2 quando o status pede decisão e a frase deixa de mostrar “Em aberto”. Usa `STATUS_QUE_PEDEM_DECISAO` da tela e imprime a classe como `(status, veredito_dia)`. `app/colaboradores/services/calendario.py:93`, `app/colaboradores/services/calendario.py:731`, `app/colaboradores/services/calendario.py:839`, `app/colaboradores/services/calendario.py:845`
- **Estoque.** `julgar_colab` executa o corpo alterado pela c4. O protesto de sem par e o marco `batida_sem_par` vêm desse corpo. A sonda exige ambos na lavra e uma `PerguntaDisputa` do motivo desse marco, nascida durante o ato e ainda viva ao final pelo juiz `pergunta_viva`. A unidade é a PK da célula, única por colaborador e dia. A diferença `c4 − main` dá o estoque que passou a ter pergunta. A saída também mostra os totais observados em cada árvore e as eventuais perdas. `obra_c4.diff → app/ponto/services/cartorio.py:1563`, `obra_c4.diff → app/ponto/supra_juiz.py:88`, `app/ponto/services/cartorio.py:989`, `app/ponto/services/cartorio.py:1103`, `app/chamados/models.py:3350`, `app/chamados/juizes.py:962`, `app/escala/models.py:1847`
- **Exportadas.** `competencia_entregue` identifica as entregas vigentes e `_hash_dos_fechamentos` calcula o hash por empresa e competência. A sonda confere o hash dentro de cada execução, antes e depois da lavra, e compara os mapas entre as duas árvores. O lote recebe apenas células de competências abertas. As proteções temporárias cobrem as tabelas financeiras e os fatos datados listados no bloco, pois o cartório também chama rotinas que percorrem o colaborador inteiro. Uma recusa dessas proteções invalida a rodada. `app/folha/export.py:661`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `app/chamados/reconciliador.py:732`
- **Recorte da sonda.** Cada empresa e competência aberta com célula passada entra no censo. Para cada colaborador dessa fila, D1/D2 percorrem os dias passados que o calendário devolve na janela da competência. Fixei o relógio em 06/12 às 16:14, horário do despacho, e usei `forcar=False` para medir também os pulos do caminho normal. A equivalência com o recorte da sonda histórica, a execução do bloco e os números de main e c4 ficam [nao verificado]. `app/docs/RELATO.md:508`, `app/docs/RELATO.md:3684`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/management/commands/processar_cartorio.py:45`, `app/colaboradores/services/calendario.py:308`

```python
# medida_d3.py — conteúdo para bin/sombra.sh --rodar.
import ast
import io
import logging
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from pathlib import Path

from django.db import DatabaseError, connection, transaction
from django.db.models.signals import post_save, pre_save
from django.utils import timezone
from freezegun import freeze_time

from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
    FollowupChamado, PerguntaDisputa,
)
from chamados.services.fio import UniversoMudouSobATrava
from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    STATUS_QUE_PEDEM_DECISAO, contexto_calendario,
)
from escala.models import CelulaDia, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from inteligencia.models import MetricaSnapshot
from ponto import supra_juiz
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.management.commands.lavrar_dias_pagos import Command as LavraPagos
from ponto.models import Batida, DiaPago, FechamentoMensal
from ponto.services.cartorio import contadores, julgar_colab
from ponto.services.dia_decidido import EM_ABERTO, PALAVRA
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD

AGORA = datetime.fromisoformat("2026-12-06T16:14:00-03:00")
C4 = hasattr(supra_juiz, "protesto_da_ponta_sem_par")
SAIDA_MAIN = Path("/sombra/medida_d3_main.out")
MARCADOR = "D3_AMOSTRA "
ERRO_EXPORTADA = "D3_ESCRITA_EXPORTADA"


class ReverterMedida(Exception):
    pass


class MedidaIncompleta(Exception):
    pass


def proteger_exportadas(janelas, exportada):
    ids = defaultdict(set)
    for pk, cid, dia in CelulaDia.objects.values_list("pk", "colaborador_id", "data").iterator():
        if exportada(cid, dia):
            ids["celula"].add(pk)

    perguntas = PerguntaDisputa.objects.values_list(
        "pk", "colaborador_id", "data_evento", "celula_id", "chamado_destino_id",
    )
    for pk, cid, dia, celula_id, chamado_id in perguntas.iterator():
        if celula_id in ids["celula"] or exportada(cid, dia):
            ids["pergunta"].add(pk)
            if chamado_id is not None:
                ids["chamado"].add(chamado_id)

    for chamado in ChamadoColaborador.objects.select_related("celula").iterator():
        if exportada(chamado.colaborador_id, dia_do_fato(chamado, fortes=True)):
            ids["chamado"].add(chamado.pk)

    with connection.cursor() as cur:
        cur.execute("""
            CREATE TEMP TABLE d3_janela (
                colaborador_id bigint, inicio date, fim date
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany("INSERT INTO d3_janela VALUES (%s, %s, %s)", janelas)
        cur.execute("CREATE INDEX ON d3_janela (colaborador_id)")
        cur.execute("""
            CREATE TEMP TABLE d3_id (
                tipo text, pk bigint, PRIMARY KEY (tipo, pk)
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany(
            "INSERT INTO d3_id VALUES (%s, %s)",
            [(tipo, pk) for tipo, pks in ids.items() for pk in pks],
        )
        cur.execute("""
            CREATE FUNCTION pg_temp.d3_guardar() RETURNS trigger
            LANGUAGE plpgsql AS $$
            DECLARE
                linhas jsonb[] := ARRAY[]::jsonb[];
                linha jsonb;
            BEGIN
                IF TG_NARGS = 0 THEN
                    RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                END IF;
                IF TG_OP <> 'INSERT' THEN
                    linhas := array_append(linhas, to_jsonb(OLD));
                END IF;
                IF TG_OP <> 'DELETE' THEN
                    linhas := array_append(linhas, to_jsonb(NEW));
                END IF;
                FOREACH linha IN ARRAY linhas LOOP
                    IF EXISTS (
                        SELECT 1 FROM pg_temp.d3_janela j
                        WHERE j.colaborador_id = (linha->>'colaborador_id')::bigint
                          AND (linha->>TG_ARGV[0])::date BETWEEN j.inicio AND j.fim
                    ) OR EXISTS (
                        SELECT 1
                        FROM unnest(TG_ARGV) AS campo(nome)
                        JOIN pg_temp.d3_id i
                          ON i.tipo = split_part(campo.nome, ':', 1)
                         AND i.pk = (linha->>split_part(campo.nome, ':', 2))::bigint
                        WHERE strpos(campo.nome, ':') > 0
                    ) THEN
                        RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                    END IF;
                END LOOP;
                IF TG_OP = 'DELETE' THEN
                    RETURN OLD;
                END IF;
                RETURN NEW;
            END
            $$
        """)
        guardas = (
            (ExportacaoDominio, ()),
            (FechamentoMensal, ()),
            (DiaPago, ()),
            (Batida, ()),
            (CelulaDia, ("data", "celula:id")),
            (EventoCelula, ("data", "celula:celula_id")),
            (PerguntaDisputa, ("data_evento", "pergunta:id", "celula:celula_id")),
            (DecisaoPergunta, ("", "pergunta:pergunta_id")),
            (ChamadoColaborador, ("", "chamado:id", "celula:celula_id")),
            (FollowupChamado, ("", "chamado:chamado_id")),
            (DisputaSupervisao, ("", "chamado:chamado_id")),
        )
        for modelo, campos in guardas:
            tabela = connection.ops.quote_name(modelo._meta.db_table)
            nivel = "ROW" if campos else "STATEMENT"
            argumentos = ", ".join(repr(campo) for campo in campos)
            cur.execute(
                f"CREATE TRIGGER d3_guardar BEFORE INSERT OR UPDATE OR DELETE "
                f"ON {tabela} FOR EACH {nivel} "
                f"EXECUTE FUNCTION pg_temp.d3_guardar({argumentos})"
            )


def medir():
    with connection.cursor() as cur:
        cur.execute("SELECT current_database(), current_schema()")
        if cur.fetchone() != ("sombra", "juliani"):
            raise MedidaIncompleta("banco ou schema divergente")

    hoje = timezone.localdate(AGORA)
    empresas = Empresa.objects.in_bulk()
    entregues = {
        (eid, ano, mes)
        for eid, ano, mes in ExportacaoDominio.objects.order_by().values_list(
            "empresa_id", "ano", "mes"
        ).distinct()
        if competencia_entregue(eid, mes, ano)
    }
    comando = LavraPagos()

    def hashes():
        return {
            (eid, ano, mes): comando._hash_dos_fechamentos(empresas[eid], mes, ano)
            for eid, ano, mes in sorted(entregues)
        }

    hash_antes = hashes()
    lavra = (
        MetricaSnapshot.objects.filter(chave=CHAVE_LAVRA_DE_PROD, escopo="frota")
        .order_by("-data_ref", "-pk").values_list("detalhe", flat=True).first()
    )
    lavra_md5 = (lavra or {}).get("md5")
    if not lavra_md5:
        raise MedidaIncompleta("marcador de lavra ausente")

    cels_por_colab = defaultdict(list)
    grupos = defaultdict(set)
    destino_da_celula = {}
    colabs = {}
    cels = CelulaDia.objects.filter(
        data__lt=hoje, colaborador__empresa_id__in=empresas,
    ).select_related("colaborador__empresa").order_by("colaborador_id", "data")
    for cel in cels.iterator():
        colab = cel.colaborador
        _, fim = janela_atual(cel.data, colab.empresa)
        grupo = (colab.empresa_id, fim.year, fim.month)
        if grupo in entregues:
            continue
        colabs[colab.pk] = colab
        cels_por_colab[colab.pk].append(cel)
        grupos[grupo].add(colab.pk)
        destino_da_celula[cel.pk] = grupo

    janelas_empresa = defaultdict(list)
    for eid, ano, mes in sorted(entregues):
        janelas_empresa[eid].append(janela_fechamento(mes, ano, empresas[eid]))
    from colaboradores.models import Colaborador

    janelas_colab = {
        cid: janelas_empresa[eid]
        for cid, eid in Colaborador.objects.values_list("pk", "empresa_id").iterator()
        if eid in janelas_empresa
    }

    def exportada(cid, dia):
        return dia is not None and any(
            inicio <= dia <= fim for inicio, fim in janelas_colab.get(cid, ())
        )

    proteger_exportadas(
        [(cid, ini, fim) for cid, janelas in janelas_colab.items() for ini, fim in janelas],
        exportada,
    )

    nascidas = set()
    vetos_exportada = []
    recusas_repasse = 0

    def registrar_nascimento(sender, instance, created, **kwargs):
        if created and not instance.conversa:
            nascidas.add(instance.pk)

    def guardar_chamado(sender, instance, **kwargs):
        if exportada(instance.colaborador_id, dia_do_fato(instance, fortes=True)):
            vetos_exportada.append(1)
            raise MedidaIncompleta(ERRO_EXPORTADA)

    def detectar_veto(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except DatabaseError as exc:
            if ERRO_EXPORTADA in str(exc):
                vetos_exportada.append(1)
            raise

    post_save.connect(registrar_nascimento, sender=PerguntaDisputa, weak=False)
    pre_save.connect(guardar_chamado, sender=ChamadoColaborador, weak=False)
    try:
        with connection.execute_wrapper(detectar_veto):
            for cid, fila in cels_por_colab.items():
                try:
                    with transaction.atomic():
                        julgar_colab(
                            colabs[cid], fila, hoje=hoje, agora=AGORA, apply_=True,
                            emissor=Emissor(), out=contadores(), forcar=False,
                        )
                except UniversoMudouSobATrava:
                    if not C4:
                        raise
                    recusas_repasse += 1

            d = Counter()
            for (eid, ano, mes), cids in sorted(grupos.items()):
                for cid in sorted(cids):
                    tela = contexto_calendario(
                        colabs[cid], {"modo": "competencia", "mes": mes, "ano": ano},
                        agora=AGORA,
                    )
                    for dia in tela["dias"]:
                        if dia["data"] >= hoje:
                            continue
                        if not dia["em_aberto_perguntado"]:
                            raise MedidaIncompleta("texto do calendario sem resposta")
                        mostra = PALAVRA[EM_ABERTO] in dia["palavra_dia"]
                        pede = dia["status"] in STATUS_QUE_PEDEM_DECISAO
                        if mostra != pede:
                            classe = (dia["status"], dia["veredito_dia"])
                            d[(eid, ano, mes, "D1" if mostra else "D2", *classe)] += 1

            estoque = defaultdict(set)
            # A consulta descarta IDs de perguntas desfeitas por savepoint.
            perguntas = PerguntaDisputa.objects.filter(pk__in=nascidas).select_related("celula")
            for pergunta in perguntas.iterator():
                cel = pergunta.celula
                if cel is None or cel.pk not in destino_da_celula:
                    continue
                if (pergunta.colaborador_id, pergunta.data_evento) != (cel.colaborador_id, cel.data):
                    continue
                marco = (cel.ata or {}).get("batida_sem_par")
                if (
                    marco and marco["motivo"] == pergunta.motivo
                    and "FURO_PARCIAL" in (cel.protestos or ())
                    and pergunta_viva(pergunta, agora=AGORA)
                ):
                    estoque[destino_da_celula[cel.pk]].add(cel.pk)
    finally:
        pre_save.disconnect(guardar_chamado, sender=ChamadoColaborador)
        post_save.disconnect(registrar_nascimento, sender=PerguntaDisputa)

    hash_depois = hashes()
    if vetos_exportada or hash_antes != hash_depois:
        raise MedidaIncompleta(ERRO_EXPORTADA)

    return {
        "arvore": "c4" if C4 else "main",
        "agora": AGORA.isoformat(),
        "lavra_md5": lavra_md5,
        "universo": {k: len(v) for k, v in sorted(grupos.items())},
        "d": dict(d),
        "estoque": {k: sorted(v) for k, v in estoque.items()},
        "hash": hash_depois,
        "recusas_repasse": recusas_repasse,
    }


def comparar(antes, depois):
    if antes["arvore"] != "main":
        raise MedidaIncompleta("referencia de main ausente")
    for campo in ("agora", "lavra_md5", "universo", "hash"):
        if antes[campo] != depois[campo]:
            raise MedidaIncompleta(f"main x c4 divergem em {campo}")

    print("D1_D2 empresa ano mes medida status veredito ante depois")
    for k in sorted(antes["d"].keys() | depois["d"].keys(), key=repr):
        print("D1_D2", *k, antes["d"].get(k, 0), depois["d"].get(k, 0))

    print("ESTOQUE empresa ano mes main c4 passaram_a_ter deixaram_de_ter")
    for k in depois["universo"]:
        a = set(antes["estoque"].get(k, ()))
        b = set(depois["estoque"].get(k, ()))
        print("ESTOQUE", *k, len(a), len(b), len(b - a), len(a - b))

    print("HASH_EXPORTADAS_N", len(depois["hash"]))
    for k, hash_c4 in depois["hash"].items():
        print("HASH_EXPORTADA", *k, antes["hash"][k], hash_c4)
    print("RECUSAS_REPASSE", antes["recusas_repasse"], depois["recusas_repasse"])
    print("D3_OK")


try:
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with freeze_time(AGORA), transaction.atomic():
                resultado = medir()
                raise ReverterMedida
    except ReverterMedida:
        pass

    if C4:
        [linha_main] = [
            linha[len(MARCADOR):]
            for linha in SAIDA_MAIN.read_text(encoding="utf-8").splitlines()
            if linha.startswith(MARCADOR)
        ]
        comparar(ast.literal_eval(linha_main), resultado)
    else:
        print(MARCADOR + repr(resultado))
except MedidaIncompleta as exc:
    print("D3_FALHA", str(exc))
    raise SystemExit(1) from None
except Exception as exc:
    print("D3_FALHA", type(exc).__name__)
    raise SystemExit(1) from None
```

São **duas execuções** do mesmo bloco. `SOMBRA_ARVORE` escolhe o `app` montado em cada processo. Aponte para a árvore main do despacho e para uma árvore completa com a c4. O anexo é o delta de c3 para c4. O terceiro argumento é o rótulo da saída do lançador. `sombra/medida_d3_main` coloca o resultado de main no diretório que a segunda execução recebe montado em `/sombra`. A trava externa cobre o par inteiro. O lançador repõe a lavra a cada chamada, e a sonda exige o mesmo marcador nas duas. `app/docs/RELATO.md:500`, `app/docs/RELATO.md:508`, `bin/sombra.sh:157`, `bin/sombra.sh:182`, `bin/sombra.sh:615`, `bin/sombra_trava.sh:3`

```bash
(
  . bin/sombra_trava.sh
  trancar_sombra medida_d3 || exit 1

  SOMBRA_ARVORE="$ARVORE_MAIN/app" \
    bin/sombra.sh --rodar medida_d3.py sombra/medida_d3_main
  rg -q '^D3_AMOSTRA ' logs/sombra/medida_d3_main.out || exit 1

  SOMBRA_ARVORE="$ARVORE_C4/app" \
    bin/sombra.sh --rodar medida_d3.py medida_d3_c4
  rg -q '^D3_OK$' logs/medida_d3_c4.out
)
```

O bloco lê apenas a saída textual da própria rodada de main para comparar as árvores. `D3_OK` sai após o rollback da c4 e a conferência dos dois mapas de hash. A aplicação das proteções temporárias no banco lateral e a cobertura integral de efeitos indiretos na árvore completa da c4 ficam [nao verificado]. `bin/sombra.sh:622`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `obra_c4.diff → app/ponto/services/cartorio.py:1563`

## 06/12 16:24 · sessao 1beb5500a590 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar o critério de inclusão no estoque da competência não exportada na sonda original | onde: app/docs/RELATO.md:3510, app/docs/RELATO.md:3511  
leis lidas: RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), A-TELA-V13-DESENHO-2511 (`app/docs/PROMPTS.md:2955`), L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), O217 (`bin/sombra.sh:609`), E2 (`CLAUDE.md:150`).

- **D1** — dia por colaborador cujo texto mostra “Em aberto” e cujo status dispensa decisão. A medição histórica da competência 11 registrou 394. `app/docs/RELATO.md:3681`
- **D2** — dia por colaborador cujo status pede decisão e cujo texto deixa de mostrar “Em aberto”. A mesma medição registrou 788. O uso de `D2` em `adiar_pela_lampada` trata da releitura do cartório no ensaio v13. Q1 e Q2 tratam, respectivamente, da janela de pareamento e da retenção na folha. `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:3475`, `app/docs/RELATO.md:3674`
- **Estoque** — não definido em `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:2940`, `app/docs/RELATO.md:3508` a `app/docs/RELATO.md:3521`, `app/docs/BACKLOG.md:2094` e `app/docs/BACKLOG.md:2239`. O relato da v10 registra `acusadas_antes`, `rejulgadas` e totais por empresa e competência, mas deixa em aberto o critério de entrada dos dias sem par na contagem da competência não exportada. O total 71 pertence ao PAR-RELÂMPAGO. `app/docs/RELATO.md:3510`, `app/docs/RELATO.md:3511`, `app/docs/PROMPTS.md:2940`

Os dossiês de `logs/A-TELA-DO-DIA-LE-UM-JUIZ/` e `logs/A-TELA-DO-DIA/` estavam ausentes da cópia. O critério usado pela sonda original e a régua citada em `final_c3/r.md:8` ficam [nao verificado]. A entrega do bloco Python depende da recuperação desse critério de estoque. `app/docs/RELATO.md:3511`, `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:504`

O bloqueio anterior do lançador está resolvido. `--rodar` é a porta da sonda, `lavra_de_prod` lê o snapshot em produção e o importa no banco lateral, e o despacho prevê a medida em `atomic` com `raise`. O método real `_hash_dos_fechamentos` começa na linha 54 da cópia. D1, D2, estoque e igualdade dos hashes entre main e c4 [nao verificado]. `bin/sombra.sh:136`, `bin/sombra.sh:157`, `bin/sombra.sh:609`, `app/config/settings/sombra.py:47`, `app/docs/RELATO.md:507`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`

## 06/12 16:18 · sessao 0d6938a0c18f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: recuperar a regua do item D e confirmar uma entrada de sombra sem importacao de prod e com recorte de competencia | onde: bin/sombra.sh:621, app/ponto/management/commands/processar_cartorio.py:49, app/docs/CORTES.md:649  
leis lidas: LEI-AKITA 8 (`CLAUDE.md:29`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38`, `:1845`).

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from hashlib import sha256

from django.conf import settings
from django.core.management import call_command
from django.core.serializers.json import DjangoJSONEncoder
from django.db import connection, transaction
from django.utils import timezone

from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import (
    classificar_export,
    competencia_entregue,
    hash_do_txt,
    motivos_retencao_celula,
)
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from ponto.services.fechamento import (
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
)


EMPRESA_ID = 2
CLASSES = ("E", "S", "sem_marca_lavrada", "tipo_inesperado", "sem_celula")
SEM_MEDIDA = "[nao verificado]"


class SaidaReservada:
    def write(self, mensagem):
        return len(mensagem)

    def flush(self):
        pass


class EncoderDaFoto(DjangoJSONEncoder):
    def default(self, valor):
        if isinstance(valor, datetime) and timezone.is_aware(valor):
            return timezone.localtime(valor).isoformat(timespec="microseconds")
        return super().default(valor)


def emitir(**campos):
    print(json.dumps(campos, sort_keys=True), file=sys.__stdout__, flush=True)


def hash_das_linhas(queryset):
    digest = sha256()
    total = 0
    for linha in queryset.order_by("pk").values().iterator(chunk_size=500):
        serializada = json.dumps(
            linha, cls=EncoderDaFoto, sort_keys=True, separators=(",", ":")
        )
        digest.update(serializada.encode("utf-8"))
        digest.update(b"\n")
        total += 1
    return total, digest.hexdigest()


def foto_exportadas(fase, anteriores=()):
    # K6 e a guarda reais. O acervo inclui as versões da mesma tripla.
    # app/folha/export.py:661; app/ponto/services/fechamento.py:1845
    triplas_com_txt = ExportacaoDominio.objects.order_by().values_list(
        "empresa_id", "mes", "ano"
    ).distinct()
    entregues = {tripla for tripla in triplas_com_txt if competencia_entregue(*tripla)}
    foto = {}
    for empresa_id, mes, ano in sorted(entregues.union(anteriores)):
        exportacoes = ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=mes, ano=ano)
        mensais = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=mes, ano=ano
        )
        chave = (empresa_id, mes, ano)
        n_export, sha_export = hash_das_linhas(exportacoes)
        n_mensal, sha_mensal = hash_das_linhas(mensais)
        registro = {
            "entregue": int(chave in entregues),
            "guardada": int(bool(empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id))),
            "n_exportacoes": n_export,
            "sha256_exportacoes": sha_export,
            "n_mensais": n_mensal,
            "sha256_mensais": sha_mensal,
        }
        foto[chave] = registro
        emitir(fase=fase, empresa=empresa_id, mes=mes, ano=ano, **registro)
        for pk, conteudo in exportacoes.order_by("pk").values_list("pk", "conteudo").iterator():
            emitir(fase=fase, exportacao_id=pk, sha256_txt=hash_do_txt(conteudo))
    emitir(fase=fase, competencias_entregues=len(entregues))
    return foto


def classe_da_ata(ata):
    # Lê o tipo que o cartório gravou na ata. Não julga batida.
    # wt-144600/app/ponto/services/cartorio.py:1584, :2011
    marco = (ata or {}).get("batida_sem_par")
    if marco is None:
        return "sem_marca_lavrada"
    tipo = marco.get("tipo")
    return tipo if tipo in ("E", "S") else "tipo_inesperado"


def foto_aberta(fase, empresa, ini, fim, agora):
    # Mesma apuração em memória e mesmo classificador da porta do TXT.
    # app/folha/views.py:181; app/folha/export.py:1084, :1298
    lidos = recalcular_fechamento_mes(
        fim.month, fim.year, empresa_id=empresa.pk, somente_leitura=True,
        retornar_objeto=True, propagar_falha=True, agora=agora,
    )
    itens = classificar_export(empresa, fim.month, fim.year, fechamentos=lidos.values())
    retidos = {
        item["colaborador_id"] for item in itens
        if item["status"] == "fora" and item["motivo"] == "furo_espelho"
    }

    classes = {}
    celulas_por_classe = Counter()
    colabs_por_classe = defaultdict(set)
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(ini, fim)
    ).values_list("pk", "colaborador_id", "ata")
    for pk, colaborador_id, ata in celulas.iterator(chunk_size=500):
        classe = classe_da_ata(ata)
        classes[pk] = classe
        celulas_por_classe[classe] += 1
        colabs_por_classe[classe].add(colaborador_id)

    dias_retidos = Counter()
    retidos_por_classe = defaultdict(set)
    for colaborador_id in sorted(retidos):
        _, dias = motivos_retencao_celula(
            lidos[colaborador_id].colaborador, ini, fim, hoje=agora.date(), com_dias=True
        )
        for dia in dias:
            pk = dia["celula_id"]
            classe = "sem_celula" if pk is None else classes[pk]
            dias_retidos[classe] += 1
            retidos_por_classe[classe].add(colaborador_id)

    emitir(fase=fase, empresa=empresa.pk, mes=fim.month, ano=fim.year,
           universo_txt=len(itens), n_retidos_furo_espelho=len(retidos),
           ids_retidos_furo_espelho=sorted(retidos))
    for classe in CLASSES:
        emitir(fase=fase, classe=classe, celulas=celulas_por_classe[classe],
               colabs_com_celula=len(colabs_por_classe[classe]),
               dias_retidos=dias_retidos[classe],
               n_retidos_furo_espelho=len(retidos_por_classe[classe]),
               ids_retidos_furo_espelho=sorted(retidos_por_classe[classe]),
               estoque=SEM_MEDIDA, D1=SEM_MEDIDA, D2=SEM_MEDIDA)


def medir():
    with transaction.atomic():
        # bin/sombra.sh:184, :622; app/config/settings/sombra.py:47
        if (not settings.HASNER_SOMBRA or connection.settings_dict["NAME"] != "sombra"
                or connection.settings_dict["HOST"] != "sombra_db"
                or connection.schema_name != "juliani"):
            raise SystemExit("BLOQUEADO_AMBIENTE")

        inicio = foto_exportadas("INICIO")
        agora = timezone.localtime(timezone.now())
        hoje = agora.date()
        empresa = Empresa.objects.get(pk=EMPRESA_ID)
        ini, fim = janela_atual(hoje, empresa)
        if competencia_do_dia_entregue(hoje, empresa):
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_COMPETENCIA_ENTREGUE")

        foto_aberta("ANTES_DO_LOTE", empresa, ini, fim, agora)
        # O comando real pega todas as células passadas e não oferece recorte.
        # app/ponto/management/commands/processar_cartorio.py:25, :49, :61
        fora_da_janela = CelulaDia.objects.filter(
            colaborador__empresa=empresa, data__lt=hoje
        ).exclude(data__range=(ini, fim)).count()
        emitir(celulas_passadas_fora_da_janela=fora_da_janela)
        if fora_da_janela:
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_LOTE_FORA_DA_COMPETENCIA")

        reservada = SaidaReservada()
        call_command("processar_cartorio", empresa=empresa.pk, apply=True,
                     stdout=reservada, stderr=reservada)
        if timezone.localtime(timezone.now()).date() != hoje:
            raise SystemExit("BLOQUEADO_VIROU_DIA_LOCAL")
        foto_aberta("DEPOIS_DO_LOTE", empresa, ini, fim, agora)
        fim_exportadas = foto_exportadas("FIM", inicio)
        emitir(hashes_exportadas_iguais=int(inicio == fim_exportadas))
        if inicio != fim_exportadas:
            raise SystemExit("DIVERGENCIA_EXPORTADAS_ROLLBACK")
        raise SystemExit(0)


nivel_anterior = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with redirect_stdout(SaidaReservada()), redirect_stderr(SaidaReservada()):
        medir()
except Exception as erro:
    # A falha sai com código não zero, sem imprimir mensagens com dados pessoais.
    raise SystemExit(f"FALHA_MEDIDA {type(erro).__name__}") from None
finally:
    logging.disable(nivel_anterior)
```

- **D1 e D2** — o corte pede ambos por classe e **não define** nenhum. O relato histórico registra D1 como “texto ‘Em aberto’ x status sem decisao” e D2 como “status pede decisao x texto nao”. A régua do `final_c3/r.md:8` está [nao verificado]. `app/docs/CORTES.md:649`, `app/docs/RELATO.md:3674`.
- **Estoque** — a resposta exige “estoque na sombra antes + hash exportadas igual” e **não define** o estoque da A-TELA. O `71` da mesma linha pertence ao PAR-RELÂMPAGO. `app/docs/PROMPTS.md:2940`.
- **Classes e retenção** — `E` e `S` são os tipos do marco gravado na ata. `dias_retidos` conta os dias devolvidos pelo juiz para os IDs cujo veredito do TXT é `fora/furo_espelho`. Um ID pode aparecer em mais de uma classe. A contagem é por colaborador ou por dia, conforme o campo. `wt-144600/app/ponto/services/cartorio.py:1584`, `app/folha/views.py:181`, `app/folha/export.py:1084`, `:1315`.
- **Hashes** — por empresa, mês e ano, os dois agregados incluem todos os campos das respectivas linhas em ordem de PK. `sha256_txt` mede o conteúdo de cada TXT pelo leitor canônico. `guardada=1` identifica a interseção da guarda com a entrega vigente. `app/folha/models.py:75`, `app/ponto/models.py:401`, `app/folha/export.py:568`, `:661`, `app/ponto/services/fechamento.py:1845`.
- **Lote** — o script conta as células passadas fora da janela e para se o total for positivo. A c4 muda a recusa por colaborador no comando e a ordem entre guarda de entrega, ata, protesto e repasse. O próprio cartório pode gravar células e disparar recálculo. `app/ponto/management/commands/processar_cartorio.py:49`, `wt-144600/app/ponto/management/commands/processar_cartorio.py:66`, `wt-144600/app/ponto/services/cartorio.py:1574`, `:2037`, `wt-144600/app/ponto/management/commands/detectar_ausencias.py:820`, `app/ponto/portas/celula.py:1116`.
- **Lançador** — `--rodar` usa `config.settings.sombra`, tenant `juliani` e grava a saída em `logs/<rotulo>.out`. Antes de iniciar o Python, lê a lavra de produção e grava dois snapshots na sombra, fora do `atomic()` acima. Essa versão do lançador bloqueia as duas rodadas sob as restrições do pedido. Execução e números [nao verificado]. `bin/sombra.sh:136`, `:157`, `:184`, `:615`.

## 06/12 16:17 · sessao d80ea5e684b7 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Apliquei o anexo com `git apply -3` em um índice temporário e resolvi os nove conflitos do driver conforme a decisão. A entrega ficou na árvore de trabalho. O relato registra cada resolução, as asserções alteradas, a adaptação do teste de interceptação do main ao helper e o diff final de 51 arquivos. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:1) [nao verificado]

O RED em memória observou **3 → 1 → 3** respostas ao mesmo `favicon` na base, na cura e com `MUT_RESPONDE_PAUSA_REPETIDA`. Esse mutante remove a reserva de `(sessionId, requestId)` antes da escrita no pipe. [RED e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:28)

Passaram 90 testes Python e dois testes dos lançadores. Outros 13 testes CDP passaram com os dublês em memória. A ausência de `node` bloqueou `node --check` e os testes CDP em subprocesso. Chromium real e produção [nao verificado]. [Verificações](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:33) [nao verificado]

## 06/12 16:15 · sessao 36aa567695e4 · TIPO-NA-FONTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: concluir a série com ATELA c4 e abrir o RED do item 3 sobre a base recomposta | onde: app/docs/RELATO.md:499  
leis lidas: LEI-AKITA 1, 2, 4, 5, 7, 8, 9 e 13 (`CLAUDE.md:11`, `:14`, `:19`, `:22`, `:26`, `:29`, `:31`, `:39`), PADRÃO-NA-CURA e TRAVA JUIZ-NOVO (`CLAUDE.md:61`, `:70`), LEI-SO-QUANDO-NOVA-2611 (`CLAUDE.md:180`), DOSSIE-ANTES-DO-CONSTRUTOR e DEPENDENCIA-PUXA (`.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`).

## 1. Mapa curto

- **Base e ordem.** O RELATO registra a puxada às 14:35 e o pouso da E4B em `dd003c450` às 15:50. A leitura usa a árvore entregue localmente. A identidade Git do HEAD e o original `logs/CADEIA-DO-CONTRATO-20/situa_c1/r.md` ficam [nao verificado]. A função real `core.arquitetura_leitura.contratos_estruturais()` devolveu **18/20** nesta árvore, com `turno/marcos` e `chamado` parciais em `um juiz por pergunta`. O item 3 abre a cadeia de `chamado`, cuja célula só vira depois do LASTRO. `app/docs/RELATO.md:511`, `:512`, `:493`, `:495`, `app/core/arquitetura_leitura.py:49`, `app/core/contratos_estruturais.py:225`, `:265`, `app/docs/BACKLOG.md:2082`.
- **Entrega do item 3.** Acessor de tipo fechado para `CelulaDia.ata`, com `LAVRADA`, `NAO_LAVRADA` e variantes `LEGADO_*` nomeadas no Expand. A leitura exige escolha explícita de estado, sem coerção por `bool`, `len`, iteração ou default. A dupla `orfas`/`n_orfas` sai por `gravar_orfas`, inclusive na ata sintética. O aceite exige dois selos por nome com mutante, tripwire de execução `acessos_crus_ata` e DIFF de frota zero por leitor. `app/docs/BACKLOG.md:2081`, `:2781`, `app/docs/PROMPTS.md:2207`, `:2577`, `app/docs/RELATO.md:3524`.
- **O que já existe.** O item 1 está registrado como pousado. RAZAO-DA-SOBRA pousou em `c45e9d33a`. O juiz vigente `razao_da_sobra` publica PK, instante ISO, data da linha, tipo, hora e razão de cada ocorrência. O cartório ainda monta `orfas` com as horas da grade, deriva `n_orfas` dessa lista e, quando cabível, anexa `razoes_orfas`. O leitor existente `sobras_da_ata` devolve uma lista, inclusive `[]` quando falta foto. `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:672`, `app/escala/orfa_classe.py:27`, `:68`, `:105`, `app/ponto/services/cartorio.py:768`, `:798`, `app/escala/services/leitor_celula.py:186`, `:191`.
- **Quanto se usa.** Na árvore local há **1** sítio de chamada do juiz `razao_da_sobra`, alimentado pelos dois ramos da grade, **7** chamadas a `sobras_da_ata` nos sítios abaixo e **3** a `sobras_das_linhas`, no espelho, calendário e fechamento. Rodei a ferramenta real do item 1. O modo padrão devolveu `rc=2` pela declaração obsoleta `_orfas_da_ata`. Com `--sem-declaracoes`, as seções de produção devolveram **14 / 5 / 1** linhas para `orfas` / `n_orfas` / `razoes_orfas`, com a cópia integral `*` em cada seção. São eventos reconhecidos pela ferramenta nesse modo diagnóstico. O censo histórico anotou **158.721 células** no schema Juliani, com **142.485** pares casados, **16.236** atas nulas e **0** nos quatro casos legados contados naquela execução. Estoque e frequência de uso em produção para esta árvore [nao verificado]. `app/escala/utils.py:1036`, `:1126`, `:2211`, `app/escala/services/leitor_celula.py:219`, `:269`, `:499`, `app/ponto/services/cartorio.py:800`, `:810`, `app/ponto/supra_juiz.py:541`, `app/relatorios/cartao_pela_celula.py:281`, `app/ponto/services/espelho.py:508`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `bin/leitores_de_chave.py:4`, `:78`, `:813`, `:822`, `:841`, `app/docs/RELATO.md:3524`, `:3531`.

## 2. Censo de escritores e leitores

**Escritores e atos sobre a ata**

| Sítio | O que faz com o estado |
|---|---|
| `app/ponto/services/cartorio.py:756`, `:768`, `:798` | `ata_do_dia` monta a dupla e anexa a razão quando aplicável. A mesma montagem alimenta o ramo `nunca_bateu`, a ata em curso e a lavra principal. `app/ponto/services/cartorio.py:1357`, `:1402`, `:1563`, `:2010`. |
| `app/escala/utils.py:2017`, `:2026`, `:2029` | Segundo produtor da dupla no perímetro, em cópia de célula entregue ao pareador. Hoje só escreve a lista. O desenho já manda que essa cópia nasça `LAVRADA` pela porta. `app/docs/RELATO.md:3524`, `app/docs/BACKLOG.md:2081`. |
| `app/escala/models.py:1832`, `app/ponto/portas/celula.py:1199`, `:1254`, `:1281`, `:1373` | A porta de célula recebe e persiste a foto. O cartório usa `save=False` e `carimbar` conclui o save do ato. A projeção em curso copia a foto para o consumidor. `app/ponto/services/cartorio.py:2014`, `:2037`, `app/ponto/portas/celula.py:1156`, `app/chamados/juizes.py:472`. |
| `app/ponto/portas/celula.py:1397`, `:1357` | `carimbar_precedencia` preserva o conteúdo e pode produzir uma ata só com precedência, classificada `NAO_LAVRADA` pelo corte já aplicado. A regeneração autorizada de célula futura pode limpar a ata, com trilha e proteção da decisão humana. `app/docs/RELATO.md:3524`, `app/ponto/portas/celula.py:1314`, `:1347`, `:1360`. |

**Leitores da dupla e da anotação que a acompanha**

| Sítio | Quem mais lê |
|---|---|
| `app/escala/services/leitor_celula.py:186`, `:191`, `:258`, `:499` | Presença de foto, horas, contagem e razões. A projeção chega ao espelho, calendário e fechamento. A grade projetada chega à contagem de furos, causas da folha e classificação do dia. `app/ponto/services/espelho.py:508`, `:856`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `:1321`, `app/escala/services/furos_diarios.py:22`, `:43`, `app/folha/causas.py:43`, `:100`, `app/ponto/supra_juiz.py:528`. |
| `app/ponto/services/cartorio.py:798`, `:810`, `:888`, `:1161`, `:1542` | Composição da razão na própria lavra, medida de cobertura, triestado de entrada/saída e preservação da foto anterior ao horizonte. O triestado também chega ao backfill e ao vigia B5. `app/ponto/management/commands/backfill_b5_insumos.py:73`, `app/ponto/management/commands/vigia_b5_ausencia.py:79`. |
| `app/chamados/juizes.py:554`, `:566`, `:571` | `_celula_furada` usa existência de sobra na premissa de furo. O julgamento em curso pode fornecer a ata por projeção. `app/chamados/juizes.py:472`, `:520`. |
| `app/chamados/services/materializacao.py:458`, `:467` | Usa as horas conhecidas na guarda de plantio, pela célula dona da pergunta. `app/chamados/services/materializacao.py:451`, `:470`, `:478`. |
| `app/ponto/juiz_batida.py:190`, `:206` | Projeta horas junto da resposta dos períodos. A mesma função serve ao pareador e a leitores de cadastro, chamados e folha. `app/ponto/turnos.py:1643`, `app/escala/services/cadastro_realidade.py:300`, `app/chamados/juizes.py:1077`, `app/folha/export.py:1272`. |
| `app/ponto/services/cluster_espurio.py:15`, `:29`, `:31` | Lê lista e lâmpadas para abrir, manter ou fechar pelo lastro do próprio dia. `app/ponto/services/cluster_espurio.py:47`, `:74`, `:126`, `app/docs/LEIS.md:146`. |
| `app/ponto/services/esmeril_espelho.py:130`, `app/ponto/services/vigia_pareador_celula.py:74`, `app/ponto/management/commands/tripwire_celulas.py:264` | Contagem de carga do esmeril, conjunto de horas condicionado pela contagem no vigia e peneira de sobra na borda. A carga lavrada chega à lista Cadastro × Realidade. `app/ponto/services/esmeril_espelho.py:237`, `app/escala/services/cadastro_realidade.py:1055`, `app/ponto/services/vigia_pareador_celula.py:109`, `app/ponto/management/commands/tripwire_celulas.py:135`. |
| `app/ponto/supra_juiz.py:532`, `:535`, `:541`, `app/relatorios/cartao_pela_celula.py:268`, `:281` | O supra lê a anotação da foto para detalhar o protesto. O leitor de cartão projeta o conjunto de horas conhecidas. HTML e PDF consomem também a projeção de ocorrências do espelho. `app/ponto/supra_juiz.py:543`, `app/templates/ponto/espelho.html:262`, `app/relatorios/pdf_espelho.py:575`. |
| `bin/snapshot_o118_col221.py:25`, `:32` | Leitor operacional avulso do JSON. O script também grava um artefato em disco. A conferência foi pela fonte. `bin/snapshot_o118_col221.py:30`. |

A fronteira do censo é a dupla persistida ou sintética e a sua projeção. `dia['orfas']` também é a saída da grade, consumida por status, propositor, furos e turnos. `FuroDiario.orfas` é uma agregação. Essas ocorrências entram no DIFF pela saída que consomem. As fixtures de contagem legada, duplicidade, horizonte e paridade HTML/PDF dão entradas para os REDs. `app/escala/utils.py:1936`, `app/ponto/status_dia.py:188`, `app/ponto/propositor.py:39`, `app/ponto/turnos.py:2711`, `app/escala/services/furos_diarios.py:54`, `:136`, `app/escala/tests/test_t41_leitor_celula.py:75`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `app/ponto/tests/test_razao_sobra_leitores.py:144`.

## 3. Leis herdadas

- **INSTANTE-NA-FONTE.** O instante de fato pertence à fonte. Nesta cadeia, primeiro vem o tipo fechado do par existente, depois `orfas` como instantes ISO na fonte. O corte `(A)` retirou a chave paralela `orfas_instantes` do item 3. `app/docs/PROMPTS.md:2183`, `:2184`, `:2227`, `app/docs/RELATO.md:7351`, `app/docs/BACKLOG.md:2082`.
- **CORTE-TIPO-SOMA e LEI-AKITA 2 e 7.** Ausência de lavra e lavra vazia têm respostas distintas. A lista e a contagem nascem juntas por um escritor. Os consumidores leem essa autoridade. A sequência é escritor, estoque, leitores e tripwire. `app/docs/PROMPTS.md:2929`, `app/docs/GLOSSARIO.md:34`, `app/docs/PLANO-PADROES.md:50`, `CLAUDE.md:14`, `:26`, `app/docs/LEIS.md:95`.
- **Contrato `chamado × um juiz por pergunta`.** A célula segue parcial até o LASTRO. O LASTRO é o primeiro cliente declarado do acessor. A regra dessa obra exige faixa nomeada para cada tipo ativo, recusa nomeada para tipo sem faixa, contador esperado zero e RED para PK 5356 e tipo fantasma. O `faixa_de` local ainda usa `atestado` por default. `app/core/contratos_estruturais.py:265`, `:273`, `app/docs/BACKLOG.md:2082`, `:2219`, `app/ponto/precedencia.py:52`, `:76`.
- **Prova.** Cada RED fixa a resposta pela regra antes do código. O DIFF zero por leitor mede impacto nessa troca. Os selos precisam morder pelo resultado, inclusive nos escapes por parâmetro, alias e ternário registrados na volta anterior. `CLAUDE.md:22`, `:39`, `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:7350`.

## 4. Contrato de entrada e matriz RED

**Fonte, unidade e universo.** A entrada é a ata da célula por colaborador e data da linha, persistida, em curso ou sintética do pareador. Uma unidade é uma ocorrência de sobra. A dupla usa a lista visual `HH:MM` e a cardinalidade em ocorrências. A anotação vigente conserva o instante com fuso e o PK quando lavrados. O cartório entrega ao montador as batidas apuráveis na janela do ato, incluindo pendentes de DP e excluindo retratadas. A linha produtora fornece a data da sobra. A apuração do turno conserva a autoridade sobre o dia de início, inclusive na virada da meia-noite. `app/escala/models.py:1787`, `app/escala/utils.py:1941`, `:2017`, `:2175`, `app/ponto/services/cartorio.py:1257`, `:1275`, `app/ponto/turnos.py:2907`, `app/escala/orfa_classe.py:105`, `app/docs/LEIS.md:117`, `:119`.

**Exclusões do item 3.** Conversão da dupla para ISO, adianto do LASTRO, Contract estrito, migração das onze chaves vizinhas, mudança do DNA e mudança de juiz pertencem aos cortes e etapas próprios. Para o histórico, valem o horizonte da razão e a guarda aplicável à competência. `app/docs/BACKLOG.md:2081`, `:2082`, `:2772`, `:2773`, `:2774`, `:2781`, `app/docs/CORTES.md:658`, `app/ponto/services/cartorio.py:1535`, `app/docs/LEIS.md:145`, `:156`.

| RED | Entrada → resposta esperada pela regra |
|---|---|
| 1. Sem lavra | Ata `None`, ou ata com só `precedencia` → `NAO_LAVRADA`. Com célula de trabalho e cluster sem insumo, a resposta é `não medido`. Se a autoridade declara dia sem trabalho, prevalece a resposta dessa autoridade. `app/docs/RELATO.md:3524`, `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cluster_espurio.py:15`, `:25`, `app/docs/LEIS.md:146`. |
| 2. Primeira lavra vazia | Dia julgado com zero sobras → `LAVRADA` com `[]` e `0`. A foto vazia dá resposta medida. Exercitar `None` no mesmo teste exige saída de estado distinta. `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cartorio.py:768`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:594`. |
| 3. Primeira lavra com sobras | Duas ocorrências de PKs distintos no mesmo `HH:MM` → `LAVRADA` com duas entradas e contagem `2`. O instante e a razão já lavrados continuam ligados ao PK correto, inclusive em D+1. `app/escala/orfa_classe.py:105`, `app/escala/services/leitor_celula.py:227`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/docs/LEIS.md:117`. |
| 4. Lavra antiga com chaves ausentes | Ata efetivamente lavrada sem a dupla → estado legado nomeado e contado. Só lista → variante própria, com as horas disponíveis. Só contagem → variante própria, com a quantidade disponível e hora desconhecida onde ela falta. O Expand mantém a resposta anterior de cada leitor por caso explícito. `app/docs/PROMPTS.md:2207`, `app/docs/RELATO.md:5793`, `app/escala/services/leitor_celula.py:205`, `:211`, `app/escala/tests/test_t41_leitor_celula.py:75`. |
| 5. Lavra antiga com par descasado | Lista de uma hora com contagem `2`, e o adversarial com contagem abaixo do tamanho da lista → legado de divergência contado e leitura explícita. As evidências disponíveis sobrevivem. Na projeção atual, uma hora mais uma ocorrência de hora desconhecida é a resposta do primeiro caso. `app/docs/PROMPTS.md:2207`, `app/escala/services/leitor_celula.py:198`, `:205`, `:211`. |
| 6. Escrita nova ilegal ou incompleta | Tentar nascer com só uma chave, contagem incompatível ou forma inválida → recusa no escritor, sem persistência parcial. A ata sintética com uma sobra → `LAVRADA` com lista de uma e contagem `1`, antes de alimentar o pareador. `CLAUDE.md:26`, `app/docs/GLOSSARIO.md:34`, `app/docs/RELATO.md:3524`, `app/escala/utils.py:2017`. |
| 7. Releitura e relavra | Repetir a mesma entrada → mesma foto, sem novo carimbo por diferença artificial. Antes do horizonte, a foto antiga sobrevive sem fato novo. Com fato novo, a relavra usa a regra vigente daquele dia. `app/ponto/portas/celula.py:1205`, `:1248`, `app/ponto/services/cartorio.py:1535`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `:158`, `app/docs/LEIS.md:145`. |
| 8. Escape e observabilidade | Mutante com leitura crua fora da porta, ou que colapse o estado por coerção/default → selo vermelho com a violação identificada. Célula passada sem lavra → entra em `nao_lavrada_passado`. Exercitar banco e cópia sintética cobre as duas origens. `app/docs/BACKLOG.md:2081`, `:2208`, `:2777`, `app/docs/RELATO.md:7350`, `CLAUDE.md:22`, `:26`. |

## 5. Padrão nomeado

**`padrao=TIPO-SOMA`**, na fase **Expand** de **Parallel Change / Expand-Contract**. O primeiro nome é o corte específico do item 3. O Contract estrito tem ordem própria, após o contador de forma de estoque chegar a zero na frota. `app/docs/GLOSSARIO.md:19`, `:34`, `app/docs/PLANO-PADROES.md:88`, `app/docs/BACKLOG.md:2781`.

## 6. Arquivos tocados × obras em voo

| Obra | Cruzamento |
|---|---|
| **ATELA-PERGUNTA-PROPRIA-SEM-PAR c4** | **Série**, por **`app/ponto/services/cartorio.py`** e **`app/ponto/supra_juiz.py`**. O primeiro escreve a dupla. O segundo lê a anotação da foto. Dos outros dois nomes da c4, `processar_cartorio.py` é chamador da lavra e `test_atela_pergunta_sem_par_lote.py` é teste da c4. A lista vem do RELATO de `f7d4baa31`, com RED-CERTO e sombra ainda registrados como próximos. `app/docs/RELATO.md:499`, `app/ponto/services/cartorio.py:768`, `app/ponto/supra_juiz.py:532`, `app/ponto/management/commands/processar_cartorio.py:65`. |
| **SMOKE-CHROMIUM-ENCERRA-0** | **Zero arquivos em comum no perímetro nomeado**. O JS de smoke e os testes de encerramento, interceptação e clique ficam no perímetro Chromium. O conflito registrado ali é com a E4B já pousada. `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:493`, `:498`, `:500`, `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/test_smoke_feriado_encerramento.py:100`, `app/core/tests/test_smoke_chromium_interceptacao.py:134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619`. |
| **REGEN-09-PREVISTO-612-935** | **Interseção pelo log do ramo [nao verificado]**. O aval nomeia a porta `regen_exportada.py` e o escritor em `fechamento.py`. O fechamento consta neste censo como consumidor de `sobras_das_linhas`. A coincidência de referência fica registrada para o cruzamento do diff. `app/docs/BACKLOG.md:1520`, `app/docs/PROMPTS.md:3562`, `:3589`, `app/ponto/services/fechamento.py:590`, `:608`. |

A regra **arquivo em comum = série** dá um bloqueio de construção confirmado, a ATELA c4. A trava anterior da E4B está baixada pelo pouso registrado. `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:493`, `:499`, `:512`.

## 7. Perguntas de lei

**0 — abre pela lei.** A série com a ATELA c4 determina a ordem de construção. `CLAUDE.md:180`, `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:499`.

1. **Triada e respondida — o carimbo isolado de precedência constitui lavra de sobras?** LEI-AKITA 7 não responde porque fixa escritor e trilha. L-061 não responde porque fixa a fonte de leitura. O CORTE-TIPO-SOMA, aplicado expressamente no RELATO, responde `NAO_LAVRADA`. `CLAUDE.md:26`, `app/docs/LEIS.md:95`, `app/docs/PROMPTS.md:2929`, `app/docs/RELATO.md:3524`.
2. **Triada e respondida — o que fazer no Expand com ata lavrada sem evidência para reconstituir o par?** LEI-AKITA 2 não responde porque fixa a autoridade de leitura. INSTANTE-NA-FONTE não responde porque fixa a origem do instante. O corte `TIPO-ITEM3-LEGADO=(A)` manda nomear e contar o legado, com Contract posterior. A medida histórica levou a pergunta de estoque a zero no schema examinado. Estoque atual [nao verificado]. `CLAUDE.md:14`, `app/docs/PROMPTS.md:2184`, `:2207`, `app/docs/BACKLOG.md:2781`, `app/docs/RELATO.md:3524`, `:3531`.

## 06/12 16:01 · sessao 7a89e0b4d31d · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Recomposição bloqueada por conflito semântico.** Com a mesma sequência CDP, o main publicou a medição do contexto novo e o anexo publicou a do contexto antigo. Os testes do anexo também exigem sucesso sem os eventos de troca de documento que a E4B usa para validar a recarga. Parei nesse ponto, conforme o brief. [r.md:4](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:4) [nao verificado]

O RED em memória reproduziu três respostas ao mesmo `favicon` no main. O anexo intacto respondeu uma vez. O mutante `MUT_RESPONDE_PAUSA_REPETIDA` remove a reserva de `(sessionId, requestId)` antes da escrita no pipe e voltou a responder três vezes. Suite oficial e Chromium real [nao verificado]. [r.md:15](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:15) [nao verificado]

A simulação a três vias encontrou nove blocos em conflito no driver e nenhum no teste Python. O `git diff --stat` contra `dd003c450` ficou vazio. Só foi gravado o [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:20).

## 06/12 15:55 · sessao b8560262058e · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Entreguei a cura de A e B e os testes de C na wt. O [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:1) registra os REDs, os mutantes e a lista de 479 módulos para o Code. [nao verificado]

- **A.** O atomic existente desfaz a lavra e o espelho do dia recusado. O lote registra `UniversoMudouSobATrava` em stderr e julga o próximo colaborador. O mutante relança a exceção e interrompe o lote. [processar_cartorio.py:70](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/ponto/management/commands/processar_cartorio.py:70)
- **B.** O cartório completa a ata antes de avaliar `_protesta`. A classificação, os acusadores e o fecho usam o mesmo resultado. O mutante volta a avaliar antes do marco na classificação e depois do marco no fecho, reproduzindo `chamados_vivos=0` para o chamado preservado. [cartorio.py:1589](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/ponto/services/cartorio.py:1589)
- **C.** Os três testes sem `forcar` passam na c3. Cada mutante falha ao remover, isoladamente, o primeiro pulo, o segundo pulo ou a restauração de `_tl.atas`. [r.md:16](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:16) [nao verificado]

**Verificação local:** 18 testes passaram sem banco e os cinco mutantes falharam pelos motivos registrados. Suíte Django, rollback no PostgreSQL, verificação do opus e medidas de D [não verificado]. [r.md:28](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:28) [nao verificado]

A entrega ficou sem commit pela vedação explícita do brief. O `q.md` anterior estava indisponível na cópia [não verificado]. [r.md:530](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:530) [nao verificado]

## 06/12 15:55 · sessao 7899fac1561b · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 18/20 | proximo: REGEN-09 conforme o aval | onde: app/core/contratos_estruturais.py:1067  
leis lidas: corte de 13/09 sobre classe de teste, exceções vazias e idempotência (`app/docs/ESTRUTURAL.md:19`, `app/docs/ESTRUTURAL.md:22`), L-100 sobre o teto (`app/docs/LEIS.md:126`) e aval LIBERA-E4B-0612-1550 (`app/docs/PROMPTS.md:3591`).

Em `dd003c450`, `linha_do_placar()` devolve **`contratos_estruturais: 18/20 verdes`**. `verdes()` soma 17 flags verdes na `MATRIZ` e 1 no `GLOBAL`. `total()` calcula `7 × 3 + 1 − 2`, descontando o contrato de parâmetro de `escala` e `chamado`, as duas famílias sem cadastro na declaração. Consultei os objetos do commit no repositório local cujo `main` aponta para esse hash. `app/core/contratos_estruturais.py:45`, `app/core/contratos_estruturais.py:55`, `app/core/contratos_estruturais.py:1038`, `app/core/contratos_estruturais.py:1049`, `app/core/contratos_estruturais.py:1058`, `app/core/contratos_estruturais.py:1067`, `app/core/configuracao_efeito.py:269`, `/home/ronald/saas-hasner/.git/refs/heads/main:1`.

| Família | Um juiz por pergunta | Um escritor por entidade | Parâmetro consumido ou sem efeito |
|---|---|---|---|
| `batida` | Verde · `app/core/contratos_estruturais.py:381` | Verde · `app/core/contratos_estruturais.py:96` | Verde · `app/core/contratos_estruturais.py:288` |
| `celula/precedencia` | Verde · `app/core/contratos_estruturais.py:168` | Verde · `app/core/contratos_estruturais.py:118` | Verde · `app/core/contratos_estruturais.py:282` |
| `turno/marcos` | **Não verde** · `app/core/contratos_estruturais.py:229` | Verde · `app/core/contratos_estruturais.py:107` | Verde · `app/core/contratos_estruturais.py:296` |
| `escala` | Verde · `app/core/contratos_estruturais.py:450` | Verde · `app/core/contratos_estruturais.py:144` | Fora do teto por falta de cadastro · `app/core/contratos_estruturais.py:336` |
| `ausencia/ferias` | Verde · `app/core/contratos_estruturais.py:253` | Verde · `app/core/contratos_estruturais.py:133` | Verde · `app/core/contratos_estruturais.py:304` |
| `chamado` | **Não verde** · `app/core/contratos_estruturais.py:265` e `app/core/contratos_estruturais.py:62` | Verde · `app/core/contratos_estruturais.py:504` | Fora do teto por falta de cadastro · `app/core/contratos_estruturais.py:330` |
| `folha/export` | Verde · `app/core/contratos_estruturais.py:359` | Verde · `app/core/contratos_estruturais.py:156` | Verde · `app/core/contratos_estruturais.py:313` |

**GLOBAL — verde.** `app/core/contratos_estruturais.py:83`.

- **`turno/marcos × juiz`** tem a classe `JuizTurnoContratoTest` e `verde=False` explícito. Das duas exceções declaradas, `PENDENTES_TURNO = ()` e `DIVIDA_DIA_DA_BATIDA` contém **87 sítios**. O registro abaixo identifica todos eles pelas linhas de classe `J`, com um sítio por ordinal. `app/core/contratos_estruturais.py:225`, `app/ponto/tests/test_contract_juiz_turno.py:22`, `app/core/juizes.py:417`, `app/core/juizes.py:1400`, `app/ponto/tests/test_contract_no_batida_date.py:497`, `app/ponto/tests/test_contract_no_batida_date.py:506`.
- **`chamado × juiz`** tem a classe `JuizChamadoContratoTest` e as duas exceções estão vazias: `JUIZES_POR_VARREDURA = ()` e `PENDENTES_CHAMADO = ()`. A declaração omite `verde`, então `C()` aplica `verde=False`. É esse valor que mantém a célula fora do numerador. `app/chamados/tests/test_contract_juiz_chamado.py:22`, `app/config/crons.py:2082`, `app/core/juizes.py:491`, `app/core/juizes.py:1402`, `app/core/contratos_estruturais.py:265`, `app/core/contratos_estruturais.py:62`.

**Lista `DIVIDA_DIA_DA_BATIDA` por linha do registro.** Cada linha abaixo do índice aponta para o arquivo que contém as expressões e os ordinais. [app/ponto/tests/test_contract_no_batida_date.py:150](/home/ronald/codex_ws/dd003c450db035a9e4b2702a2f1fabb6533e7077/app/ponto/tests/test_contract_no_batida_date.py:150)

- `153, 154, 155, 161, 162, 163, 166, 169, 170, 171, 172, 175, 178, 191` · `app/ponto/tests/test_contract_no_batida_date.py:153`
- `194, 195, 196, 199, 202, 203, 207, 211, 214, 264, 265, 268, 269, 274, 280, 281, 287` · `app/ponto/tests/test_contract_no_batida_date.py:194`
- `294, 298, 301, 311, 314, 317, 320, 321, 324, 331, 337, 341, 347, 348` · `app/ponto/tests/test_contract_no_batida_date.py:294`
- `363, 364, 365, 366, 367, 368, 369, 370, 371, 374, 378, 381, 385, 389, 392, 395, 398, 401` · `app/ponto/tests/test_contract_no_batida_date.py:363`
- `410, 414, 415, 416, 417, 420, 421, 425, 429, 430, 433, 435, 436, 465, 466` · `app/ponto/tests/test_contract_no_batida_date.py:410`

**Diff do merge.** `git diff dd003c450^1 dd003c450 -- app/` deixou intactas todas as células e todas as listas de exceção referenciadas pela `MATRIZ`. O único hunk em `core/juizes.py` mudou o texto da pergunta ligada a `pode_executar_csf` no registro `JUIZES`. `app/core/contratos_estruturais.py:90`, `app/core/juizes.py:318`, `app/core/juizes.py:1399`.

Em selos fora do placar, o merge **alterou listas**: `FORA` perdeu `_rec` no selo D2, e `PERMITIDO` ganhou `chamados/reconciliador.py` para o consumidor do outbox, com essa entrada descontada na verificação do teto anterior. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:421`, `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:46`, `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:148`.

## 06/12 15:46 · sessao 4fe9670a8fb1 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Recompus a c32 sobre `f18985a67` com `git apply -3` usando um índice temporário. Resolvi os conflitos no driver CDP e no teste de volta ao contexto. O diff final cobre 49 arquivos, incluindo dois testes do main que precisaram adotar o helper de lançamento para passar no censo. [r.md:6](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/r.md:6) · [r.md:34](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/r.md:34)

O driver publica um único veredito. Um erro CDP na mesma leitura de `pronto` tem precedência, e um erro no pipe 4 durante a execução também vira falha. Cada par `(sessionId, requestId)` é reservado antes da escrita, e o driver descarta os quadros recebidos após o início do encerramento. [smoke_feriado_chromium.js:44](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/core/tests/smoke_feriado_chromium.js:44) · [smoke_feriado_chromium.js:62](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/core/tests/smoke_feriado_chromium.js:62) · [smoke_feriado_chromium.js:90](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/core/tests/smoke_feriado_chromium.js:90)

**RED local.** O mutante remove apenas `interceptacoesRespondidas.add(chave)`. Com os dublês em V8, ele produziu três respostas para `favicon`; o controle produziu uma. Também passaram 92 testes locais, e 97 mutantes Python falharam por assert. A suíte inteira e a certificação pelo Code e pelo opus ficam [nao verificado]. [r.md:20](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/r.md:20) [nao verificado]

**Commit pendente.** O brief proíbe `git commit` nesta sessão, e o índice real fica na árvore viva. As alterações estão na cópia e a mensagem solicitada está no relatório. [r.md:24](/home/ronald/wt-codex-smoke-chromium-encerra-0-153841/app/r.md:24) [nao verificado]

## 06/12 15:34 · sessao aedf55cdc6af · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**c31 implementada na cópia.** O handler de `Fetch.requestPaused` reserva o par `(sessionId, requestId)` antes de escrever no pipe. Uma pausa repetida recebe uma única resposta, inclusive se reaparecer antes da confirmação CDP. [smoke_feriado_chromium.js](/home/ronald/wt-codex-smoke-chromium-encerra-0-152843/app/core/tests/smoke_feriado_chromium.js:89)

**RED-CERTO local.** No dublê CDP executado em V8, a base enviou três `Fetch.fulfillRequest` para o mesmo ID e recebeu `Invalid InterceptionId.`. Com a cura, passou com uma resposta por ID. O mutante removeu em memória o `Set` e a guarda, restaurando a falha na mesma asserção. A sequência CDP das ocorrências reais segue [nao verificado]. [RED](/home/ronald/wt-codex-smoke-chromium-encerra-0-152843/app/core/tests/test_smoke_feriado_chromium_encerramento.py:501) [nao verificado]

**Dois itens pendentes.** O wrapper em `--seco` retornou `rc=0`. O selo real ficou pendente pelas restrições de rede, Docker e banco. O commit ficou pendente pela proibição expressa do papel construtor. O relato inclui as saídas, o censo e a mensagem de commit com `LEI-AKITA`. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-152843/app/r.md:1) [nao verificado]

## 06/12 15:14 · sessao 37570b670f55 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado | proximo: conferir o diff do merge na origem antes do pouso | onde: app/ponto/portas/celula.py:399
leis lidas: L-007, L-026, L-094, L-095, L-092, L-105, L-113 e L-113 × DINHEIRO 2 (app/docs/LEIS.md:65,77,112,113,125,131,155,156), DINHEIRO 1–3 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20), MÃO ÚNICA (CLAUDE.md:152)

A leitura abaixo é do snapshot fornecido. Sem metadados Git no workspace, o diff exato `2d8f851af..e68ad1137` e a atribuição de cada mudança ao merge ficam **[nao verificado]**.

**1. No ato do deploy — 0 escritas** em `FechamentoMensal`, `ExportacaoDominio`, `CelulaDia` ou rubricas de folha. A 0045 acrescenta ao esquema de `EventoCelula` apenas `pedido_recalculo` (`JSONField`) e `recalculado_em` (`DateTimeField`), ambos com `null=True` e sem `default` declarado. As linhas existentes ficam com `NULL` nos dois campos. A migração contém apenas os dois `AddField`, sem backfill ou emissão de eventos. (app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5–16)

O deploy aplica as migrações e manda HUP. Os `ready()` registram os sinais, e a regeneração por sinal depende de `post_save` do vínculo. O consumidor roda pelo cron a cada minuto, fora do reload. Um evento antigo com `pedido_recalculo=NULL` pula a nova etapa financeira. O cron ainda pode tratar eventos comuns já pendentes, inclusive cobranças, e gravar a baixa da fila. (bin/deploy.sh:297–310,341; app/escala/apps.py:8–9; app/escala/signals.py:34,86; app/chamados/apps.py:8–10; app/config/crons.py:394; app/chamados/reconciliador.py:1587–1621,1675–1681)

**2. Depois do deploy — quem × rubricas** [nao verificado]

- **Gatilho.** A regeneração de vínculo com cobrança viva e recálculo habilitado grava um pedido durável no mesmo `atomic` da grade. Nesse ramo sai a chamada mensal direta da regeneração. O consumidor recalcula depois do commit, antes de adquirir a trava de colaborador da reconciliação. O teste aberto fixa o efeito no `DiaPago`: o previsto fica em 240 minutos durante o ato e passa a 480 após o consumo. (app/ponto/portas/celula.py:263–273,399–405,448–453; app/chamados/reconciliador.py:1587–1596,1633–1655; app/ponto/tests/test_e4b_c42_recalculo_regen.py:87–97)
- **Quem e em que competência.** É o próprio colaborador do vínculo, com pelo menos uma cobrança viva de módulo de batida em dia até `hoje` no intervalo da regeneração ou entre os dias pedidos para rejulgamento. Exige `recalculo=True`, `apos_julgar is None` e pelo menos um dia efetivamente tocado. Sai um pedido por competência dos dias tocados, pelo corte da empresa, inclusive quando a cobrança está em outra competência do mesmo ato. O escritor recorta pelo PK do evento e pelo universo mensal: quem tem situação diferente de `desligado`, ou desligado com `data_demissao` igual ou posterior ao início da janela. (app/ponto/services/cartorio.py:133–157; app/ponto/portas/celula.py:260–273,328–356,380–405,1086–1098; app/ponto/janelas.py:48–75; app/chamados/reconciliador.py:1646–1650; app/ponto/services/fechamento.py:550–565,721–726)
- **Campos e escritor único.** `ponto.services.fechamento.recalcular_fechamento_mes` reapura a competência inteira desse PK e lavra `DiaPago` no mesmo ato. O conjunto de campos regraváveis inclui horas trabalhadas e noturnas, HE 50% e 100% com seus recortes, folga trabalhada, atraso, saída antecipada, falta, intrajornada, DSR, saldo de banco, previsto, abonado, realizado, dias incertos, turnos abertos, inconsistências, motivos e causa do espelho e carimbos. O delta de cada campo depende dos insumos da competência. (app/ponto/services/fechamento.py:827–843,1361–1424)
- **Rubricas.** Num próximo TXT, os eventos derivados do mensal que podem mudar são HE 50%, HE 100% normal, HE de feriado, folga trabalhada, adicional noturno, intrajornada e falta parcial, que soma atraso e saída antecipada. O exportador resolve os códigos pelo cadastro ativo da empresa, com fallback global, e monta a falta em dias a partir das ausências decididas. O recálculo pode gerar Pauta DP se mudar o gravado de uma exportada fora da guarda. O registro de `ExportacaoDominio` ocorre no ato de gerar o TXT. Pares nominais e deltas efetivos **[nao verificado]**. (app/folha/export.py:169–185,419–475,831–848,1100–1107; app/ponto/services/fechamento.py:612–623,1520–1521; app/folha/views.py:264–269)

**3. 09/2026 exportada e guardada.** O novo pedido **não escreve o mensal, `DiaPago` ou o TXT** da empresa protegida. A guarda combina `(9, 2026)` no cadastro com exportação vigente da empresa. O escritor veta com `competencia_entregue` antes da lavra e reconfirma sob a trava de entrega quando necessário. O veto grava `LogAuditoria` com a origem do pedido e preenche `EventoCelula.recalculado_em`. Esse carimbo também significa **veto concluído**. A regeneração comum pula a janela lavrada. Um ato explícito com `apesar_da_lavra` pode escrever a célula e emitir o pedido, que continua sujeito ao veto financeiro. O teste da 09 cobre esse caso e compara o mensal e `DiaPago` antes e depois. (app/ponto/services/fechamento.py:38–44,827–830,1078–1103,1554–1565,1845–1857; app/folha/export.py:661–693; app/ponto/portas/celula.py:244–247,299–303,328–332; app/chamados/reconciliador.py:1651–1655; app/ponto/tests/test_e4b_c42_recalculo_regen.py:99–123)

**4. Reversão.** `git revert` do merge mais deploy devolve o comportamento do código anterior em tese. A execução contra o pai exato fica **[nao verificado]**. O revert não repõe valores de fechamentos, `DiaPago` ou células já gravados e não remove trilhas ou carimbos já persistidos. O deploy normal aplica pendências para frente. A reversão de esquema da 0045 é separada: voltar a `escala.0044` com a 0045 ainda disponível desfaz os dois `AddField`, removendo as colunas e seus valores. (bin/deploy.sh:297–299; app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5–16; app/ponto/portas/celula.py:336–353; app/ponto/services/fechamento.py:1361–1424,1554–1565)

Se só o código voltar, ficam nas linhas sobreviventes o JSON `pedido_recalculo` (`autor_id`, `motivo`, `ator`) e o `recalculado_em`, preenchido após lavra ou veto definitivo de competência entregue. O leitor financeiro desses campos é o ramo introduzido no consumidor, com leitura do JSON também pelo escritor mensal para motivo e auditoria. Retirado esse ramo, sobra o processamento comum da fila pelos campos antigos, como `processado_em` e `tentativas`. Um pedido pendente pode receber baixa comum sem passar pelo recálculo da regeneração. (app/ponto/portas/celula.py:1086–1098; app/chamados/reconciliador.py:1468–1471,1587–1621,1629,1641–1658; app/ponto/services/fechamento.py:715–716,1554–1565)

## 06/12 15:14 · sessao e34f5a147c07 · ACORDA-FATIA2-0612 · construtor · origem=Code

Implementei a porta de colheita e o predicado único. A porta valida o candidato, publica o `PROXIMO.md` sob `lanca.lock` e só então registra a V6 no RELATO. Entrada inválida retorna `2`. Repetir o mesmo rc preserva o plano e a marca. O juiz reconhece trava nomeada em `RC SEM PROXIMA`, e a ACORDA continua responsável pelo despacho. `bin/colher_rc.py:86,133,167` `bin/rc_sem_colher.py:448,491` `bin/acorda.py:111`

Os oito casos falharam na reprodução local do fluxo anterior à porta, passaram com a cura e voltaram a falhar com estes mutantes. `bin/tests/test_colher_rc.sh:78,341`

| Caso | Regra retirada pelo mutante |
|---|---|
| Armada | Pular o rename do `PROXIMO.md`. `bin/colher_rc.py:158` |
| Sem lançador | Aceitar `_plano` sem consultar `_passo`. `bin/rc_sem_colher.py:437` |
| Terminal | Aceitar terminal sem `superado` da mesma chave. `bin/rc_sem_colher.py:450` |
| Trava sem nome | Tratar a ausência de motivo como trava válida. `bin/rc_sem_colher.py:472` |
| Marca órfã | Publicar a V6 antes do plano. `bin/colher_rc.py:158` |
| Mesmo rc | Inserir a V6 mesmo com a chave já registrada. `bin/colher_rc.py:124` |
| Sem próxima | Ignorar o predicado em `sem_proxima`. `bin/rc_sem_colher.py:502` |
| Disparo | Retirar a leitura dos PROXIMOs da passagem da ACORDA. `bin/acorda.py:132` |

O [r.md](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:1) ficou em `bin/`, dentro da raiz autorizada, e contém a linha LEI-AKITA com `padrao=TIPO-SOMA`. `bin/r.md:4`

O controle de vaga e saúde usou a fixture. Escritores do RELATO fora de `lanca.lock` ainda podem concorrer com a publicação. A suíte inteira, a certificação do Code, o opus final e a medição de 24 h estão [nao verificado]. `bin/tests/test_colher_rc.sh:313` `bin/r.md:29,31`

## 06/12 15:00 · sessao cd5c887da638 · ACORDA-FATIA2-0612 · censo · origem=Code

RESUMO: achado | proximo: registrar o brief vivo e abrir o construtor pelo disjuntor | onde: bin/disjuntor.py:2797  
leis lidas: L-002, L-007, L-105 e L-117 (`app/docs/LEIS.md:60,65,131,138`), PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:35`), CONTRATO-DE-INSTRUMENTO (`app/docs/PISTA.md:174`), COLHEITA-NUM-BASH (`.claude/skills/relato-e-pendentes/SKILL.md:33`), cláusula pétrea (`CLAUDE.md:239`) e aval nominal ACORDA-FATIA2-COLHEITA-ARMA-0612-1445 (`app/docs/PROMPTS.md:3586`).

# CENSO — ACORDA-FATIA2-0612

Conferência estática na cópia fornecida. A confirmação independente do hash pelo Git e a leitura dos `logs/` vivos estão [nao verificado]. O disjuntor exige os rótulos literais `leitores:`, `escritores:` e `DECISOES:` sob o CENSO. A abertura procura `*brief*.md` na pasta da obra ou até um nível abaixo e considera o mtime para identificar o brief vivo. A aceitação do brief na abertura real está [nao verificado]. `bin/disjuntor.py:2657–2682,2697–2773,2797–2821,2944–2961`

## leitores

leitores:

- **`PROXIMO.md`**. `bin/acorda.py` lê o plano e procura o primeiro passo pendente. `bin/rc_sem_colher.py` reutiliza `_plano` e `_passo` para detectar gatilho pendente e lê diretamente o estado terminal, a trava e o mtime. O wrapper `--encadeia` lê o estado no GO e confere o conteúdo exato antes de armar. A sessão lê o plano no mesmo Bash da colheita. `bin/acorda.py:39–98,129–139` `bin/rc_sem_colher.py:229–237,262–274,306–317,431–440` `bin/codex_pergunta.sh:599–611` `.claude/skills/relato-e-pendentes/SKILL.md:28–39`
- **Marca V6**. `rc_sem_colher.py` lê `colhido` e `superado` no início da linha e cruza obra, caminho relativo do `.rc` e minuto local do mtime. `sem_colher` usa a presença da chave. `sem_proxima` lê o tipo e a hora da marca, com prazo superior a 900 s contado do fim do minuto da colheita. O `vercodex` é consumidor documentado do veredito. Seu executável está [nao verificado]. `bin/rc_sem_colher.py:3–8,143–148,173–186,376–428,723–742`
- **`.rc` em `logs/`**. O juiz lê conteúdo e mtime pelo mesmo descritor e escolhe o `.rc` elegível mais novo da obra. A ACORDA testa a existência do `r.rc` irmão do lançador e lê o primeiro token do gatilho, aceitando `rc=0` ou `0`. O wrapper testa a presença dos `r.rc` no GO. A `ESPERA_UNICA` do disjuntor observa o ctime para decidir quando consultar de novo o juiz. A sessão lê o resultado no Bash único. `bin/rc_sem_colher.py:199–237,282–303` `bin/acorda.py:73–98` `bin/codex_pergunta.sh:1055–1065` `bin/disjuntor.py:3042–3056` `.claude/skills/relato-e-pendentes/SKILL.md:28–39`
- **Stop e leitores do RELATO**. `hook_stop_fila1.py` lê o painel e a faixa do censo. Se `ESPERANDO` nomeia um arquivo, confere identidade e avanço do mtime, inclusive se o alvo for um `.rc`. A memória dessa prova é escrita pelo Stop e consultada pelo juiz. A interpretação da V6 fica em `rc_sem_colher.py`. `handoff_sessao.sh` lê o topo e `relato.sh` lê o RELATO para prova e publicação. `bin/hook_stop_fila1.py:488–543,711–733,760–805,912–941` `bin/rc_sem_colher.py:173–186,601` `bin/handoff_sessao.sh:101–110` `bin/relato.sh:69–76,231`
- **Selos existentes**. `test_acorda.sh` lê o plano e confere que a passagem preserva seu conteúdo. `test_codex_pergunta.sh` inspeciona o plano durante o GO e depois da armação. Os selos do juiz leem o veredito sobre marcas, resultados e travas de fixture. `bin/tests/test_acorda.sh:680–698` `bin/tests/test_codex_pergunta.sh:1165–1204` `bin/tests/test_rc_sem_colher.sh:123–149` `bin/tests/test_rc_sem_colher_trava_vencida.sh:59–77`

## escritores

escritores:

- **`PROXIMO.md`**. `_enc_grava`, de `bin/codex_pergunta.sh --construtor --encadeia`, publica `construindo/codex` no GO e `armada/pista` após rc 0, promoção da resposta e commit aceito. Usa `lanca.lock` e rename. A sessão também escreve o plano por conduta, conforme os registros de renovação da UI-RESCISAO e do terminal da OS6. Há uma ordem histórica para Codex leitura escrever um plano, posteriormente substituída. A execução dessa ordem está [nao verificado]. `bin/codex_pergunta.sh:145–146,587–616,1052–1065,1184–1193` `app/docs/RELATO.md:137,155,205,309,434–440` `app/docs/PROMPTS.md:3290`
- **Marca V6**. A sessão é a escritora identificada no RELATO. O contrato atribui a ela a chamada da porta de colheita, e o registro da LISTA-LIMPA mostra marcas `superado` publicadas após a gravação dos terminais. O ramo `--encadeia` publica o plano, e o trap do wrapper publica o sidecar de fim. A ACORDA escreve sua trilha de disparos. `app/docs/RELATO.md:432,434–440,457` `bin/codex_pergunta.sh:800–820,1184–1193` `bin/acorda.py:101–105,140–149`
- **Escritores concorrentes do RELATO**. O disjuntor escreve negativas e `PAREI` do censo pelo escritor da esteira. `disco_estado.py` usa a mesma trava do diretório para o topo. `gerar_cortes.py` e `deploy_agendado.sh` reescrevem o RELATO por inteiro em seus fluxos, fora dessa trava. São pontos de concorrência da publicação da marca. `bin/disjuntor.py:307–353` `app/core/esteira_vigia.py:834–862,865–892` `bin/disco_estado.py:413–453` `bin/gerar_cortes.py:114–136` `bin/deploy_agendado.sh:31–44,77`
- **`.rc` em `logs/`**. O trap `_saida` do wrapper publica `<resposta>.rc` do construtor iniciado, por rename, com `chamada=… rc=N fim=…`. O `r.rc` que destrava a F1 é atribuído pelo próprio wrapper ao `lanca.sh` da sessão. Os lançadores vivos e os comandos avulsos que escrevem outros `.rc` estão [nao verificado]. O sidecar com `chamada=` no primeiro token e o gatilho `r.rc` têm contratos diferentes. `bin/codex_pergunta.sh:94–104,800–820,1007–1008` `bin/acorda.py:56–58,73–74` `.gitignore:53–54`
- **Fixtures**. `test_acorda.sh` grava plano e `r.rc`. `test_rc_sem_colher.sh` grava resultados, marcas V6 e planos. `test_rc_sem_colher_trava_vencida.sh` semeia plano e resultado. `test_codex_pergunta.sh` planta um plano de outra volta e um `r.rc` preexistente para provar as recusas. `bin/tests/test_acorda.sh:66–79` `bin/tests/test_rc_sem_colher.sh:123–149,931,1028–1032` `bin/tests/test_rc_sem_colher_trava_vencida.sh:59–77` `bin/tests/test_codex_pergunta.sh:1251–1273`

## DECISOES

DECISOES:

- **Porta e juiz único.** A sessão chama `bin/colher_rc.py` no Bash da colheita. A porta e `sem_proxima` usam o mesmo predicado em `bin/rc_sem_colher.py`. `armada` reutiliza a gramática de `_plano` e a escolha de `_passo`, com `lanca.sh` canônico, gatilho zero correspondente e verificação de reserva do gatilho **e** do lançador. `terminal` exige `POUSADA` ou `ENCERRADA` com `superado` V6 da mesma chave. `travada` exige referência concreta à lei, ao `!`, ao B3 ou ao pré-requisito. `OBRA PARADA` continua expondo a trava vencida. `app/docs/RELATO.md:432,457,445,19984–19992` `bin/acorda.py:35–98,118–139` `bin/rc_sem_colher.py:146,173–186,306–317,407–498`
- **Efeito no juiz.** Hoje um `PROXIMO.md` recente pode calar `RC SEM PROXIMA` só pelo mtime. O terminal no plano e o `superado` também podem calar a lista de forma independente. Para a decisão de colheita, fazer o plano valer pelo predicado do par. Preservar a evidência independente de etapa posterior, disparo já registrado ou pouso confirmado no HEAD. A ACORDA continua responsável pelo disparo pela rota de vaga e `/health` do contrato. No código atual, `LANCADO` comprova criação do processo. A cobertura dos lançadores vivos pelo portão está [nao verificado]. `bin/rc_sem_colher.py:229–237,291–303,320–351,407–428` `bin/acorda.py:140–149` `bin/codex_pergunta.sh:691–735` `app/docs/RELATO.md:432`
- **Um escritor por estado da volta.** `_enc_grava` é o dono de `construindo → armada` na F1. Se a cadeia F1 ainda cobre a volta, `colher_rc.py` valida e reaproveita o plano byte a byte. A porta de colheita é a dona de `armada`, `terminal` ou `travada` da próxima volta entregue à sessão. Para assumir, comprova que a F1 terminou ou perdeu o passo, que a entrega pertence àquela volta e que a versão esperada ainda está no arquivo. Uma mera reserva, um lançador ainda em andamento ou um plano de versão incerta exigem preservar o dono atual. O GO de `--encadeia` hoje protege `armada`, e a armação final confere os bytes desde o GO. Por isso, a sessão só abre outro GO para a obra após a entrega ou reabertura explícita. O lock serializa as gravações, e essa regra de despacho evita que um GO posterior tome um terminal ou uma trava da colheita. A execução dessa coordenação está [nao verificado]. `app/docs/LEIS.md:65` `app/docs/PROMPTS.md:3546,3586` `app/docs/BACKLOG.md:1521` `bin/codex_pergunta.sh:599–616,1052–1065,1184–1193` `bin/acorda.py:85–98,118–149`
- **Publicação e recusa.** Sob `logs/acorda/lanca.lock`, reler plano, resultado e versão esperada e validar o par antes de alterar os destinos. Caso inválido retorna **rc 2** com ambos os destinos preservados. Publicar o `PROXIMO.md` por rename **antes** da marca V6 e gravar a marca ainda sob a trava, reaproveitando a coordenação existente do RELATO. Se houver interrupção entre as publicações, a repetição completa o par sem duplicar a marca nem renovar o mtime de um plano idêntico. Marca legada sozinha exige reparar o plano. A garantia de concorrência depende da coordenação com as reescritas do RELATO que hoje operam fora da trava do diretório. `app/docs/RELATO.md:432` `bin/acorda.py:108–118` `bin/codex_pergunta.sh:599–616` `bin/rc_sem_colher.py:173–186,393–428` `app/core/esteira_vigia.py:834–862` `bin/gerar_cortes.py:114–136` `bin/deploy_agendado.sh:31–44`
- **Selo `bin/tests/test_colher_rc.sh`**. O runner de host descobre `test_*.sh`. Os oito casos abaixo são o aceite do construtor. A execução está [nao verificado]. `app/docs/RELATO.md:457` `bin/suite_impacto_host.sh:5–15`

| Caso | Aceite |
|---|---|
| 1. Armada válida | Rc 0, uma marca V6, gatilho e lançador corretos. Controle com F1 utilizável preserva bytes e mtime. `bin/acorda.py:39–98` `bin/tests/test_acorda.sh:680–698` |
| 2. `lanca.sh` inexistente | Rc 2, com os dois destinos iguais ao estado anterior, inclusive se ausentes. `bin/acorda.py:56–70,85–98` `app/docs/RELATO.md:432` |
| 3. Terminal sem `superado` | `POUSADA` e `ENCERRADA` com marca ausente ou só `colhido` dão rc 2. `superado` da mesma chave aceita. `bin/rc_sem_colher.py:173–186,306–317,415–420` `app/docs/RELATO.md:432` |
| 4. Trava sem nome | Ausente, vazia, `nada` ou categoria solta dão rc 2. Cada motivo com referência tem controle positivo. Pré-requisito vencido permanece visível em `OBRA PARADA`. `bin/rc_sem_colher.py:431–498` `app/docs/RELATO.md:432` |
| 5. Marca sem PROXIMO | Falha no rename do plano deixa a marca intacta. Interrupção entre as publicações deixa o plano para a repetição completar o par. Mudança de versão sob concorrência preserva o plano do outro dono. `bin/codex_pergunta.sh:599–616` `bin/rc_sem_colher.py:173–186` |
| 6. Mesmo `.rc` duas vezes | Uma marca e plano estável, inclusive na repetição após o disparo. Controle com marca legada isolada repara o plano. `bin/rc_sem_colher.py:173–186,415–428` `bin/acorda.py:125–149` |
| 7. Colhida sem próxima | `RC SEM PROXIMA` aparece com plano ausente, velho ou recente inválido. A linha some após registrar o par válido. A UI-RESCISAO, a OS6 e a E4B dão os registros de referência. `bin/rc_sem_colher.py:229–237,407–428` `app/docs/RELATO.md:137,309,319` `app/docs/BACKLOG.md:1521` |
| 8. ACORDA dispara o plano da porta | A passagem real registra `SHA_PLANO`, um `RESERVADO` e um `LANCADO`, e o lançador produz seu efeito. Segunda passagem mantém um disparo. Controle de recusa no portão verifica a diferença entre processo criado e trabalho admitido. `bin/acorda.py:129–166` `bin/tests/test_acorda.sh:58–63,680–698` `bin/codex_pergunta.sh:691–735` |

## perguntas de lei

perguntas de lei: 0

O aval nominal autoriza este elo e define os três estados, o juiz e o contrato. A pergunta registrada da tf2 é sobre a duração do pouso nas cabeças da `OBRA OCIOSA`. O brief deixa essa regra com a tf2. `app/docs/PROMPTS.md:3502,3586` `app/docs/RELATO.md:96,177,432,457`

## arquivos tocados x obra em voo

- **Diff da fatia**. `bin/colher_rc.py`, `bin/rc_sem_colher.py` e `bin/tests/test_colher_rc.sh`. Os destinos em execução são `logs/<OBRA>/PROXIMO.md` e `app/docs/RELATO.md`. O selo de bin comum pode exercitar a colisão com um plano representativo da F1. Referenciar um arquivo da lista fechada no texto do selo o sujeita à cláusula pétrea. `app/docs/RELATO.md:432–433,457` `bin/codex_pergunta.sh:293–302` `CLAUDE.md:239–248`
- **Colisões**. `bin/rc_sem_colher.py` é compartilhado com TRAVA-VENCIDA-FONTE, da CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA. A cópia registra tf1 em `paradas()` e tf2 em `cabecas()`, com tf2 parada por desenho. Conferir a base e a sobreposição antes de integrar. Os diffs e worktrees vivos estão [nao verificado]. A F1 compartilha o `PROXIMO.md`, com a entrega de dono decidida acima. `app/docs/BACKLOG.md:1516,1521,2485` `app/docs/RELATO.md:96,136,145,171,177,789` `bin/codex_pergunta.sh:599–616`
- **Padrão TIPO-SOMA**. Formas fechadas `armada`, `terminal` e `travada`, com os dados obrigatórios de cada caso verificados pelo mesmo predicado. A porta concentra a escrita da colheita e o selo prova que as formas inválidas são recusadas. `app/docs/GLOSSARIO.md:34` `app/docs/RELATO.md:432,457`
- **Pronto da obra**. Suíte verde, opus final e a medida registrada para 07/12 às 14:42. Meta de `RC SEM PROXIMA` igual a zero fora de lei, `!` ou B3, com mais de zero eventos `LANCADO` depois da referência de 05/12 às 21:32. O horário do último disparo na trilha, a medida, a suíte e o opus final estão [nao verificado]. O contrato atribui a reversão do pouso a Ronald, por aval. `app/docs/BACKLOG.md:2343` `app/docs/RELATO.md:432` `bin/rc_sem_colher.py:733–757` `bin/acorda.py:140–149`

## 06/12 14:54 · sessao a0e0a4cfc48b · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Entreguei o diff dos grupos 1 a 3 na cópia e o [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:1), com os três registros LEI-AKITA.

- **C6.** `ponto/marcos.py` concentra o leitor do marco sem par. O C6 importa `marcos_acesos` só quando precisa consultar o estado do marco especial. Os dez métodos da triagem passaram. `app/ponto/marcos.py:11`, `app/chamados/juizes.py:1051`, `app/r.md:8`.
- **Ata em curso.** O cartório publica a ata antes da primeira classificação. O teste novo verifica que o supra recebe o mesmo objeto publicado, já com a razão da sobra. `app/ponto/services/cartorio.py:1537`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:165`.
- **Lavra final.** Restaurei do primeiro pai a montagem com `dia=dia`, preservando os acusadores ordenados e o `batida_sem_par`. O ensaio com portas dubladas confirmou o carimbo antes da emissão e do repasse. `app/ponto/services/cartorio.py:2010`, `app/ponto/services/cartorio.py:2045`, `app/r.md:24`.

**RED-CERTO.** M1 recolocou a importação de `lastro` no caminho comum e reproduziu o `ImportError`. M2 atrasou a publicação até depois da classificação e o teste novo voltou a ler `None`. M3 removeu a dispensa da lavra final e o OS6 registrou zero chamadas. `app/r.md:8`, `app/r.md:16`, `app/r.md:24`.

**Placar local.** 60 testes diretos e 8 de dispensa em memória passaram. A rodada ampliada registrou 25 erros, todos reproduzidos na base. Os testes ORM e a inteira ficaram [nao verificado]. O smoke Chromium ficou fora do recorte e é provável flake pela intermitência registrada. A causa desta ocorrência está [nao verificado]. `app/r.md:28`, `app/r.md:32`, `app/docs/RELATO.md:183`.

## 06/12 14:50 · sessao 21bf5095df8e · ACORDA-FATIA2-0612 · leitura · origem=Code

RESUMO: achado | proximo: selar a porta de colheita com o juiz existente | onde: bin/rc_sem_colher.py:407  
leis lidas: L-002 e L-007 (`app/docs/LEIS.md:60,65`), L-105 (`app/docs/LEIS.md:131`), PARADA 5 e L-117 (`CLAUDE.md:173–184`), CONTRATO-DE-INSTRUMENTO (`app/docs/PISTA.md:173–180`), COLHEITA-NUM-BASH (`.claude/skills/relato-e-pendentes/SKILL.md:28–39`).

## 1. O que a ACORDA aceita e dispara

`--uma-vez` faz uma passagem em `logs/*/PROXIMO.md` e retorna normalmente mesmo com zero disparos. O ID da pasta casa `[A-Z0-9][A-Z0-9-]+`. `_arquivo` exige arquivo regular com caminho igual ao resolvido. `_plano` divide cada linha no primeiro `:`, reconhece a chave literal sem apará-la e aplica `strip()` ao valor. Ignora chaves desconhecidas e rejeita qualquer chave reconhecida duplicada. A ordem dos campos é livre. `bin/acorda.py:30–50,129–139,153–167`

| Campo de `_CAMPOS` | Gramática aceita |
|---|---|
| `- estado` e `- quem` | Exatamente `armada` e `pista`, respectivamente. `bin/acorda.py:49–50` |
| `- sha` | Exatamente 40 dígitos hexadecimais minúsculos, `[0-9a-f]{40}`. Essa checagem é de formato. `bin/acorda.py:52–54` |
| `- travada por` e `- lanca` | `<etapa>/r.rc` e `<etapa>/lanca.sh`, relativos à pasta da obra. `<etapa>` casa `[A-Za-z0-9][A-Za-z0-9_.-]*`. As pastas do gatilho, do lance e de todos os elos são distintas. `bin/acorda.py:31,56–70` |
| `- cadeia` | Opcional. Ausente ou vazia equivale a zero elos. Cada token separado por whitespace casa `[^=\s]+=<etapa>/lanca.sh`. Token malformado invalida o plano inteiro. O tipo é filtrado na hora de avançar. `bin/acorda.py:60–70,77–97` |

**Disparo.** `_passo` pula etapas cujo `r.rc` irmão já existe, inclusive symlink quebrado, e examina a primeira pendente. Exige o primeiro token `rc=0` ou `0` no gatilho regular e canônico e um `lanca.sh` regular e canônico. Depois do primeiro lance, exige também `RESERVADO` para o lançador anterior e tipo `red`, `mutantes`, `inteira` ou `verificador` em mão dupla pelo `mao_unica` sobre `HEAD...<sha>`. O primeiro `- lanca` é executado por Bash sem filtro de tipo. `bin/acorda.py:35–36,73–98,144–148`

**Silêncio.** Pausa, plano inválido, cadeia esgotada, gatilho ausente ou não zero, lançador ausente, elo inelegível ou caminho de gatilho **ou** de lançador já `RESERVADO` impedem o disparo. A reserva é por caminho, inclusive se a geração mudou. Uma passagem que lança grava `SHA_PLANO` e `RESERVADO` antes do `Popen`, e `LANCADO` depois. `LANCADO` registra a criação do processo. A admissão e o `/health/` pertencem ao executor que usa o portão existente. A cobertura dos lançadores reais por esse portão está [nao verificado]. `bin/acorda.py:85–98,101–149` `bin/codex_pergunta.sh:691–735`

**Por que o cron pode rodar verde e ficar quieto.** O aval fornecido relata `rc 0` e último disparo em 05/12 às 21:32. A trilha e esse horário estão [nao verificado]. O mecanismo bate com o código: a ACORDA consulta o plano e os caminhos reservados. Uma marca nova no RELATO não muda nenhum dos dois. O cron de minuto consta no registro da cópia. `bin/acorda.py:118–149,153–166` `app/docs/RELATO.md:993`

A cópia veio sem `logs/`, diretório excluído pelo `.gitignore`. A leitura direta dos três `PROXIMO.md` reais, seus conteúdos integrais e seus mtimes estão [nao verificado]. Estes são os três registros que a cópia permite conferir. `.gitignore:53–54`

| Obra | O que ficou registrado |
|---|---|
| `E4B-SCA-25-COBRANCA-INDEVIDA` | `armada`, travada por `c25/r.rc`, escrito por `--encadeia`. O gatilho já tinha sido consumido e o plano ficou na c25 após c26/c27, ainda citado assim com o laudo c41 pronto. A recusa de sobrescrita da c26 também consta. `app/docs/BACKLOG.md:1521` `app/docs/RELATO.md:319,605` |
| `UI-RESCISAO` | Renovação após `RC SEM PROXIMA`, apontando para `inteira_c1w`. Em outra volta, o RELATO registra `--encadeia` armando `c1y_red/lanca.sh`, seguido de `LANCADO` para a inteira. `app/docs/RELATO.md:137,212,229` |
| `OS6-BOTAO-DO-DIA` | `pouso_c5os6/r.rc` foi colhido às 21:22. Às 21:39 o RELATO ainda registra `RC SEM PROXIMA` e a troca para um PROXIMO `POUSADA`. O registro não estabelece se o arquivo anterior estava ausente ou velho. `app/docs/RELATO.md:292,309` |

## 2. O que o juiz já lê

- **Marca V6.** `_MARCA_RE.match` começa na margem esquerda com `- HH:MM colhido|superado <OBRA> <caminho.rc> (HH:MM`, seguido de espaço ou `)`. O ID segue a mesma forma da ACORDA. O caminho é um token sem whitespace terminado em `.rc` e a comparação é com o caminho **relativo à obra**. O segundo horário é o minuto local do mtime do `.rc`. `rc=N` pode seguir no texto e fica fora da chave. Prosa, marca no meio da linha e a segunda marca na mesma linha ficam fora do reconhecimento. `bin/rc_sem_colher.py:143–146,173–186,380–389,415–419`
- **`RC SEM COLHER` e `RC SEM PROXIMA`.** A foto pega o `.rc` mais novo elegível em obra viva de 24 h, excluindo rc zero consumido ou a consumir pela ACORDA. Para o pendente, o juiz importa `_plano` e `_passo`, honra a pausa e aplica teto de 180 s. Sem marca, o rc pode sair em `SEM COLHER`. Com `colhido` e sem `superado` para a mesma chave, sai em `SEM PROXIMA` quando passaram **mais de 900 s do fim do minuto da colheita**. O juiz usa a ocorrência local mais antiga possível de cada HH:MM e, entre marcas válidas, a colheita mais recente. Uma escrita da obra mais de 5 s depois do rc ou um fim que cubra o rc tira-o da lista. Hoje um `PROXIMO.md` recente pode contar só pelo mtime, mesmo com conteúdo inválido. `bin/rc_sem_colher.py:139–149,199–237,262–303,376–428`
- **Terminal.** `_fim_no_proximo` lê o valor do primeiro `- estado:` ou, na ausência desse campo, o texto do primeiro item iniciado por `- `. Casa `[^\w]*(ENCERRADA|POUSADA)\b`, com `_` também permitido no prefixo pela regex literal `[\W_]*`. A caixa é significativa. Usa o mtime do arquivo e toma o maior instante entre ele e o pouso vigente no HEAD. O efeito cobre fatos até esse instante. Hoje, um terminal no PROXIMO pode valer sem marca, e um `superado` pode calar `SEM PROXIMA` sem terminal no PROXIMO. A exigência do par é da porta pedida. `bin/rc_sem_colher.py:165–168,306–351,407–420`
- **`OBRA PARADA`.** `_travada_por` lê o primeiro `- travada por:` e a lista acusa uma trava **já satisfeita**. Reconhece `pouso d[aoe]s? <ID>` com possíveis `e d[aoe]s? <ID>` e exige todos fechados pelo juiz do BACKLOG. Sem esse trecho, testa caminhos com `/`, relativos à obra ou à raiz quando começam por `logs/`, existentes e fora do consumo da ACORDA. Também reconhece o ID inteiro de outra obra com pasta em `logs/` e, quando citada, uma volta `[a-z][0-9]+[a-z]?` vencida por subpasta direta posterior da mesma série. RC SEM COLHER, job ou lease vivos e os cortes de fim aplicáveis filtram essa lista. `bin/rc_sem_colher.py:158–162,431–498`
- **Travado nomeado.** Hoje o juiz **não distingue** `lei`, `!`, `B3` ou pré-requisito vigente como estado do PROXIMO para `SEM PROXIMA`. A leitura de `PAREI:` no topo do RELATO pertence a `OBRA OCIOSA`. Há exemplos documentais de `- travada por:` com `lei <nome>`, `! Ronald (...)`, `B3` e `pre-requisito <OBRA>`, mas o código da lista não os valida como colheita completa. `bin/rc_sem_colher.py:407–428,431–440,551–567,634–657` `app/docs/RELATO.md:19953–19962,20063`

## 3. Censo na cópia

| Alvo | Escritores e leitores identificados |
|---|---|
| `PROXIMO.md`, operação | **Escritor executável encontrado:** `_enc_grava` do `bin/codex_pergunta.sh --construtor --encadeia`. No GO grava `construindo/codex`. Depois de volta limpa com rc zero, resposta promovida e commit da porta, grava `armada/pista` com SHA, primeiro RED em `- lanca` e o restante em `- cadeia`. Usa `lanca.lock`, rename e verificação de que o arquivo continua sendo o da própria volta. A sessão também escreve por conduta, com registros de armação e reescrita manual. Há despacho histórico para Codex leitura escrever um PROXIMO, cuja execução está [nao verificado]. `bin/codex_pergunta.sh:145–146,570–616,1052–1065,1184–1192` `app/docs/RELATO.md:155,205,2336–2337` `app/docs/PROMPTS.md:3290` |
| Marca `colhido` / `superado`, operação | **Escritor identificado: a sessão**, com linhas V6 registradas no RELATO. O wrapper publica o resultado da chamada e seu sidecar. Seu ramo `--encadeia` grava o plano, sem emitir a marca V6. A skill `.claude` instrui a sessão a ler no mesmo Bash. Os hooks configurados chamam Stop, handoff e disjuntor. `gerar_cortes.py` e `deploy_agendado.sh` reescrevem o arquivo RELATO em outros fluxos e são relevantes para concorrência de escrita. `app/docs/RELATO.md:350,433–434` `bin/codex_pergunta.sh:1175–1193` `.claude/skills/relato-e-pendentes/SKILL.md:28–39` `.claude/settings.json:3–32,62–70` `bin/gerar_cortes.py:114–136` `bin/deploy_agendado.sh:31–44,77` |
| Leitores operacionais | **PROXIMO:** `acorda.py`, `rc_sem_colher.py` por import para o plano e diretamente para fim/trava, o próprio wrapper para conferir a versão que pretende substituir e a sessão pela skill. **Marca V6:** `rc_sem_colher.py::marcas_datadas` e `marcas`, consumidas por `sem_proxima` e `sem_colher`. `disjuntor.py::ESPERA_UNICA` consome o veredito na entrada e no laço. `vercodex` é consumidor documentado pelo juiz. Seu executável externo está [nao verificado]. `bin/acorda.py:129–135` `bin/rc_sem_colher.py:3–8,173–186,262–274,306–317,376–440` `bin/codex_pergunta.sh:607–611` `.claude/skills/relato-e-pendentes/SKILL.md:33–38` `bin/disjuntor.py:3042–3056` |
| Fixtures de host | `test_acorda.sh` escreve e lê planos locais, `test_rc_sem_colher.sh` planta planos e marcas V6, `test_rc_sem_colher_trava_vencida.sh` planta travas, e `test_codex_pergunta.sh` exercita e inspeciona o plano do wrapper e escreve planos de colisão. `bin/tests/test_acorda.sh:66–74,674–698` `bin/tests/test_rc_sem_colher.sh:123–149,931,1028–1032` `bin/tests/test_rc_sem_colher_trava_vencida.sh:41–60` `bin/tests/test_codex_pergunta.sh:1165–1196,1251–1260` |

O censo acima fecha os caminhos identificáveis da cópia. Comandos avulsos da sessão, scripts vivos sob `logs/` e instalação externa estão [nao verificado].

## 4. Forma da porta

**Proposta: `bin/colher_rc.py`, script comum novo chamado pela sessão no Bash da colheita.** O caminho está fora dos 12 da lista fechada. O wrapper atual é a porta de despacho do construtor, e `--encadeia` só entra nesse papel. A nova porta recebe o rc e o plano candidato, importa o predicado do juiz existente e publica o par. A ACORDA continua sendo quem lança. `bin/codex_pergunta.sh:145–146,293–303,1184–1193` `.claude/skills/relato-e-pendentes/SKILL.md:28–39` `bin/acorda.py:129–149`

- **Um predicado em `rc_sem_colher.py`, chamado pela porta e por `sem_proxima`.** Para **armada**, delega a `_plano` e `_passo` e confirma o lançador canônico e o gatilho zero correspondente, com a reserva considerada. Para **terminal**, reutiliza a leitura de estado de `_fim_no_proximo` e exige `superado` V6 da mesma chave. Para **travada**, reutiliza `- travada por:` e reconhece ali o motivo com referência concreta. Os formatos documentados já dão exemplos de lei identificada, aval `!`, B3 com referência à pendência e pré-requisito com obra identificada. Um rótulo solto ou `nada` recusa. A trava vencida continua visível em `OBRA PARADA`. Em `SEM PROXIMA`, quando o único avanço é o próprio PROXIMO, o conteúdo precisa passar pelo predicado. Uma etapa real escrita na obra continua sendo evidência de avanço. `bin/rc_sem_colher.py:262–317,407–498` `bin/acorda.py:39–98,118–139` `app/docs/RELATO.md:19953–19962,20063`
- **Contrato de escrita.** Validar antes de alterar os dois destinos. Usar o `logs/acorda/lanca.lock` que a ACORDA e o wrapper já tomam, reler a versão corrente e preservar a cadeia F1 enquanto ela estiver utilizável. Se o plano é da volta vencida, confirmar a versão antes de substituí-la. Publicar por rename o PROXIMO válido **antes** da marca, sob a trava, e revalidar na repetição. Assim, uma interrupção entre as duas publicações pode deixar plano sem marca e o retry completa o par. Uma marca já existente com plano ausente ainda exige reparo. A garantia vale para novas marcas por essa porta, com os escritores concorrentes respeitando o protocolo. O lock da ACORDA sozinho não coordena os outros escritores do RELATO. `bin/acorda.py:108–118` `bin/codex_pergunta.sh:599–616` `bin/rc_sem_colher.py:173–186` `bin/gerar_cortes.py:114–136` `bin/deploy_agendado.sh:31–44` `app/docs/PROMPTS.md:3546` `app/docs/BACKLOG.md:1521`
- **Recusa e portão.** Caso inválido devolve `2` antes de alterar o par. `- lanca` com arquivo existente é necessário e o teste de aceite precisa provar que a ACORDA chega ao passo. A porta da sessão só registra lançador da rota já admitida. O `Popen` da ACORDA não prova passagem por vaga ou `/health/`. O gate do construtor tem lease, limite de vagas e `_portao` quando já há outra viva. `bin/acorda.py:73–98,129–149` `bin/codex_pergunta.sh:691–735`

## 5. Matriz RED de host

Proposta de selo isolado `bin/tests/test_colher_rc.sh`. Os casos abaixo são especificação. Execução e resultado do selo estão [nao verificado]. O runner de host descobre `test_*.sh`. Os selos existentes que mencionam arquivos da lista fechada servem de referência. `bin/suite_impacto_host.sh:7` `bin/codex_pergunta.sh:293–302` `bin/tests/test_rc_sem_colher.sh:84` `bin/tests/test_acorda.sh:764`

| Caso | O que o selo precisa observar |
|---|---|
| Armada válida | Porta retorna `0`, aparece exatamente uma marca V6 e `_plano`/`_passo` reconhecem o gatilho e o lançador esperados. Nenhum despacho antes da passagem da ACORDA. `bin/rc_sem_colher.py:173–186,262–274` `bin/acorda.py:39–98` |
| `lanca.sh` inexistente | Porta retorna `2`. Comparar os dois destinos antes/depois, inclusive a ausência de um destino quando a fixture começa sem ele. `_plano` sozinho pode aceitar a forma. `_passo` pega a falta do arquivo. `bin/acorda.py:56–70,85–98` |
| Terminal sem `superado` | `POUSADA` e `ENCERRADA`, cada uma com marca ausente ou só `colhido`, retornam `2` e preservam os destinos. Controle com `superado` da chave correta retorna `0`. `bin/rc_sem_colher.py:146,173–186,306–317,417–420` |
| Travado sem nome | Campo ausente, vazio, `nada` ou só a categoria retornam `2` sem alterar o par. Controle positivo para cada um dos quatro motivos com referência. Controle de pré-requisito vencido continua acusando `OBRA PARADA`. `bin/rc_sem_colher.py:431–498` `app/docs/RELATO.md:19953–19962,20063` |
| Marca sem PROXIMO | Injetar falha na publicação do PROXIMO e interrupção entre as duas publicações. Em ambas, nenhuma marca nova pode ficar sem plano correspondente. No segundo caso, repetir e obter um par único. `bin/codex_pergunta.sh:599–616` `bin/rc_sem_colher.py:173–186,407–428` |
| Mesmo rc duas vezes | Mesmo arquivo de rc, plano e colheita, duas chamadas e uma só marca. A segunda chamada preserva bytes e mtime do plano, inclusive depois do disparo. Controle: marca legada sozinha não impede reparar o PROXIMO. `bin/rc_sem_colher.py:173–186,393–428` `bin/acorda.py:125–143` |
| Colhida sem próxima | Reproduzir o sintoma registrado para UI-RESCISAO e OS6. Na fixture, plantar marca acima do prazo e zero PROXIMO, depois repetir com plano velho à maneira da E4B. O juiz mostra `RC SEM PROXIMA` antes e a linha daquela obra some depois da porta. Controle com PROXIMO recente inválido deve continuar listando. A ausência do arquivo no caso real de hoje está [nao verificado]. `app/docs/RELATO.md:137,309` `app/docs/BACKLOG.md:1521` `bin/tests/test_rc_sem_colher.sh:123–149` |
| ACORDA dispara o plano da porta | Executar a passagem real `--uma-vez` na fixture. Ver `SHA_PLANO`, um `RESERVADO`, um `LANCADO` e o efeito do `lanca.sh`. Repassar e confirmar contagem 1. Incluir controle de recusa na rota com portão para distinguir processo iniciado de trabalho admitido. `bin/acorda.py:129–166` `bin/tests/test_acorda.sh:58–63,674–698` `bin/codex_pergunta.sh:691–735` |

## 6. Padrão, colisões e perguntas de lei

- **Padrão nomeado: TIPO-SOMA**, com `armada`, `terminal` e `travada` como os três casos validados na mesma fonte. `app/docs/GLOSSARIO.md:34`
- **Arquivos da proposta.** `bin/colher_rc.py`, `bin/rc_sem_colher.py` e `bin/tests/test_colher_rc.sh`. Na operação, os destinos são `app/docs/RELATO.md` e `logs/<OBRA>/PROXIMO.md`. O chamador é a sessão pela regra já publicada do Bash único. O ponto de colisão operacional é o PROXIMO que `--encadeia` também escreve. O ponto de colisão de código é `rc_sem_colher.py`, nomeado pela `TRAVA-VENCIDA-FONTE`. Há despacho anterior e parada registrada da tf2. Sobreposição de diffs e worktrees atualmente em voo estão [nao verificado]. `bin/codex_pergunta.sh:599–616` `.claude/skills/relato-e-pendentes/SKILL.md:28–39` `app/docs/BACKLOG.md:1516` `app/docs/RELATO.md:96,758`
- **Medida do contrato.** Para 07/12 às 14:42, contar `RC SEM PROXIMA` fora de lei, `!` ou B3 pela saída do próprio juiz, e contar eventos `LANCADO` posteriores a 05/12 às 21:32 na trilha. Meta `0` e `> 0`, respectivamente. `RESERVADO` e `SHA_PLANO` têm outros significados na trilha. Medida, suíte verde e opus final estão [nao verificado]. `bin/rc_sem_colher.py:733–757` `bin/acorda.py:101–105,140–149`

**0. Abre quanto a lei**, pelo aval nominal fornecido para este elo. A decisão técnica é preservar a cadeia F1 utilizável e permitir a troca da versão comprovadamente vencida no ato da colheita. A fonte e o prazo de `pousada` nas cabeças da OCIOSA já têm pergunta própria na tf2, fora da decisão desta porta. `app/docs/PISTA.md:8–12` `app/docs/PROMPTS.md:3502,3546` `app/docs/BACKLOG.md:1521,2485` `app/docs/RELATO.md:96`

## 06/12 14:50 · sessao 5b8756d6663d · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: abrir brief da fila própria com RED do repasse de limbo fora da fábrica | onde: app/docs/BACKLOG.md:2842  
leis lidas: L-050/O44 (`app/docs/LEIS.md:91`), F1C4-3-EMISSORES (`app/docs/PROMPTS.md:1719`, `app/docs/RELATO.md:9049`), L-092 (`app/docs/LEIS.md:125`), L-113 × DINHEIRO 2 (`app/docs/LEIS.md:155–156`), RESPOSTAS-1711-1750 item 1 (`app/docs/PROMPTS.md:2489`, `app/docs/RELATO.md:6038`), LEI-PASSADO-SEM-MARCOS (`app/docs/PROMPTS.md:2004`), L-061 e L-088 (`app/docs/LEIS.md:95,120`).

**A cura da classe é fazer toda cobrança de marco de limbo passar pela decisão que a fábrica já aplica.** Com motivo devido, `trabalha=None` e competência entregue, nasce **Pauta DP com dia e motivo**, sem pergunta ao colaborador nem push pedindo resposta. Dia de trabalho confirmado segue podendo gerar pergunta. Chamado pode nascer em competência já paga pela L-113. A guarda protege o gravado e a inserção de pergunta fica fora da cerca B2. `app/docs/RELATO.md:9049,6038` · `app/docs/LEIS.md:91,155–156` · `app/chamados/services/fabrica_da_celula.py:207–231,268–285`

O anexo mede **32 perguntas de fato nascidas em entregue de 12.934**, sendo 11 com guarda e 21 sem guarda. `usuarios` tem 7 + 13 e `sistema:vigia_de_hora` tem 4 + 8. A trilha registra dia, motivo e PKs, mas não fotografa `trabalha`, empresa, corte da empresa ou ramo emissor. A atribuição identifica o contexto da requisição ou do comando. Quantos dos 32 eram limbo sujeito ao desvio e por qual caminho nasceram ficam **[nao verificado]**. `sonda/anexos:4–15` · `app/docs/RELATO.md:409` · `app/chamados/models.py:3524–3532` · `app/core/observ.py:112–127`

## 1. Onde nasce hoje e quem consulta K6

| Caminho | Nascimento e consulta na cópia |
|---|---|
| **Cartório, vigia de hora e toque humano no cartório** | O comando do cartório entra em `julgar_colab`. O vigia seleciona células `trabalha=True` de hoje e de ontem, entra em `julgar_celula`, que relê a célula e chama `julgar_colab`. O toque humano entra por `cobrar_dia`. Na saída pós-lavra, os três chegam a `perguntar_pela_celula`, que consulta K6 **só para limbo com motivo**. A seleção inicial do vigia não identifica o ramo que gravou cada emissão do anexo. `app/ponto/management/commands/processar_cartorio.py:36–65` · `app/ponto/services/vigia_de_hora.py:23–31,173–186` · `app/ponto/services/cartorio.py:1088–1107,2152–2175` · `app/chamados/services/cobrar_dia.py:39–49` · `app/chamados/services/fabrica_da_celula.py:223–231` |
| **Segundo caminho do mesmo cartório e do mesmo vigia** | No corpo do julgamento, `_abrir_chamado` pode abrir o chamado de furo, emitir push de supervisão e repassar os órfãos do colaborador. O repasse pode abrir pai e disputa, emitir pergunta por intervalo, ata, batida-origem ou fallback, e disparar push de disputa. **Esse repasse não passa por `limbo_vai_a_pauta` nem consulta K6 antes da pergunta.** É o desvio de fluxo a cobrir no RED, inclusive quando a fábrica roda no fim do mesmo julgamento. `app/ponto/services/cartorio.py:1088–1107,1899–1904,1938–1942` · `app/ponto/management/commands/detectar_ausencias.py:694–714,775–805` · `app/chamados/services/disputa_emissao.py:837–860,1117–1124,1149–1192,1194–1265,1284–1305` |
| **Outras entradas do repasse** | `detectar_ausencias`, `emitir_furo_retroativo`, `processar_alertas_turno`, `processar_alertas_avancados`, repasse manual da mesa, fallback de `cobrar_dia` e `perguntar_chamados_sem_pergunta --apply` chegam ao mesmo repasse **sem K6 no nascimento da pergunta**. `app/ponto/management/commands/detectar_ausencias.py:440,793–805` · `app/ponto/management/commands/emitir_furo_retroativo.py:154` · `app/ponto/management/commands/processar_alertas_turno.py:375–385` · `app/ponto/management/commands/processar_alertas_avancados.py:149–159` · `app/chamados/services/acoes_disputa.py:220–230` · `app/chamados/services/cobrar_dia.py:45–53` · `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:19–29` · `app/chamados/services/pergunta_no_app.py:274–294` |
| **Consumidor de eventos, rejulgamento e backfill** | O consumidor relê a célula atual e entra na fábrica. Os sinais de ponto e chamado, a regeneração e o pós-vínculo entram pelo cartório. `censo_fase_12x36 --curar` entra pela porta de vínculo, e `lavrar_foto_folgas --apply` pela relavra da foto. O `backfill_fio_morto_e4b` também chama a fábrica e tem recusa própria para aplicar na guardada. A emissão via fábrica consulta K6 no limbo. O evento de prazo do vigia tem outra finalidade e já consulta K6 pela elegibilidade de HE. `app/chamados/reconciliador.py:1538–1546` · `app/chamados/services/fabrica_da_celula.py:288–301` · `app/ponto/signals.py:105` · `app/chamados/signals.py:224` · `app/ponto/portas/celula.py:483–495` · `app/ponto/management/commands/censo_fase_12x36.py:423–427` · `app/colaboradores/services/vinculo.py:349–350` · `app/colaboradores/services/pos_vinculo.py:57–79` · `app/escala/management/commands/lavrar_foto_folgas.py:163–170` · `app/escala/folgas.py:228–234,263–310` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:231–232,386–398` · `app/ponto/services/vigia_de_hora.py:104–124` · `app/ponto/services/ponta_pequena.py:44–61` |
| **Anomalia de batida e foto retroativa** | As duas APIs de batida, a triagem e `marcar_foto_ausente_retro` entram diretamente em `criar_ou_atualizar_disputa`. O serviço pode gerar fatos pelo dia do motivo, da grade ou da batida, e processa entradas pendentes. **Sem K6 nessa via de nascimento.** A fábrica também usa o gerador, depois de decidir seu próprio caso. `app/api/views.py:775` · `app/api/views_core.py:767` · `app/ponto/services/triagem_batida.py:734` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` · `app/chamados/services/disputa_emissao.py:270–294,370–461,673–702` · `app/chamados/services/fabrica_da_celula.py:160–174,214–219` |
| **Declaração humana e conversa** | Colaborador declara hora e admin aplica declaração por dois caminhos que podem inserir pergunta datada para registrar a resposta, **sem K6 no INSERT**. O gerador genérico sem dia de fato, a âncora e a reabertura administrativa usam `abrir_conversa`, com dia civil do ato. O anexo excluiu uma conversa. `app/chamados/views.py:480,1091` · `app/chamados/services/declaracao_texto.py:388–405,693–703` · `app/chamados/services/disputa_emissao.py:430–450,1383–1395` · `app/chamados/services/acoes_disputa.py:267–277` · `app/chamados/models.py:3291–3300` · `sonda/anexos:15` |
| **Comandos que hoje leem** | `disparar_perguntas_competencia` é vigia na cópia, embora o anexo atribua cinco nascimentos em aberta a esse ator. `reconciliar_chamados` também é vigia. O consumidor de eventos é um caminho de escrita distinto. A execução histórica que explica a atribuição do anexo fica [nao verificado]. `app/chamados/management/commands/disparar_perguntas_competencia.py:129–145,181–225` · `app/chamados/management/commands/reconciliar_chamados.py:16–29` · `app/chamados/reconciliador.py:1538–1546` · `sonda/anexos:7` |

## 2. Censo de escritores e leitores

| Superfície | Escritores e leitores da classe |
|---|---|
| **Pergunta e trilha** | **Quatro entradas diretas de fato e três de conversa** nos serviços. Fato em `disputa_emissao` e nas duas declarações. Conversa no gerador, na âncora e na reabertura administrativa. As duas portas convergem em `_sob_contrato` → `_nascer`. O reuso retorna antes de `pergunta_emitida`. Leem a pergunta o gerador e a fábrica para dedup, o reconciliador para costura, C6 e `pergunta_no_app` para app, API e tarefa do dia, o fio e a mesa para supervisão, e a mensageria para validação. A auditoria lê `LogAuditoria`. `app/chamados/services/disputa_emissao.py:407–461,837–860,1385` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` · `app/chamados/models.py:3273–3325,3509–3532` · `app/chamados/services/fabrica_da_celula.py:145–157` · `app/chamados/reconciliador.py:1727–1787` · `app/core/juizes.py:300` · `app/chamados/services/pergunta_no_app.py:45–79` · `app/api/views.py:1005–1006,2501–2506` · `app/chamados/services/tarefa_do_dia.py:671–688` · `app/chamados/services/fio.py:322–340` · `app/api/views_mensageria.py:524–556` · `app/core/views.py:709–737` |
| **Chamado do dia e pai da disputa** | O dia nasce nos dois gates `ChamadoColaborador.abrir/criar`. O pai de disputa nasce em três sítios de `disputa_emissao`. A reemissão `c2` consulta K6 para o alcance novo do O261(C), com a regra anterior no alcance legado. Os gates gerais leem motor, célula e régua. Cartório, repasse, painel, lista do colaborador e relatório consomem o chamado. `app/chamados/models.py:901–904,1039,1122–1163` · `app/chamados/services/disputa_emissao.py:582–606,1117–1124,1353–1377` · `app/chamados/reconciliador.py:858–897,1048–1063` · `app/ponto/services/cartorio.py:1840–1859` · `app/chamados/services/pergunta_no_app.py:254–271` · `app/chamados/services/painel.py:96–132` · `app/relatorios/views.py:750,926` |
| **Pauta DP e leitores da decisão** | `pauta_dp_do_limbo_exportado` escreve por `pautas.services.escrever`, com âncora de dia. Seu dedup lê cabeças vivas, feitas e canceladas. `pauta_cadastro_sem_turno` usa a mesma porta, com âncora de colaborador e dedup sob trava. A aba DP e a API de mensageria leem as Pautas. `vigiar_fio_morto` lê o contador de CADASTRO. `disparar_perguntas_competencia` lê o destino correto na contagem da célula, mas o contador `fio_mudo_alvos` lê os motivos **antes** do desvio. `pergunta_no_app.retencao` também pode devolver `fabrica_nao_rodou` sem consultar o desvio, resultado que alimenta o repasse avulso e o fallback manual. `app/chamados/services/fabrica_da_celula.py:234–285,308–373` · `app/pautas/services.py:176–211,334–355` · `app/pautas/views.py:29–48` · `app/api/views_mensageria.py:1329–1345` · `app/chamados/management/commands/vigiar_fio_morto.py:203` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–124,181–189` · `app/docs/BACKLOG.md:2684` · `app/chamados/services/pergunta_no_app.py:164–196,274–294` · `app/chamados/services/cobrar_dia.py:45–49` |
| **Avisos** | O questionário dispara Web Push/FCM no gerador de disputa, no repasse e na âncora. A fábrica silencia esse push. O funil de ausência tem push próprio à supervisão. Alertas de turno são gravados por `registrar_alerta`, acionado pelos dois crons de alertas, e lidos pelo painel. `aviso_texto_livre` projeta perguntas que já estavam pendentes. Geofence grava alerta de batida e pode abrir chamado próprio. Esses caminhos de aviso não consultam K6 para a emissão. O sinal C13 tem encaminhamento escrito próprio para Pauta DP quando entregue. `app/chamados/services/disputa_emissao.py:684–701,1303–1305,1395,1882–1910` · `app/chamados/services/fabrica_da_celula.py:214–219` · `app/ponto/management/commands/detectar_ausencias.py:775–805` · `app/ponto/services/alerta_turno.py:19–26` · `app/ponto/management/commands/processar_alertas_turno.py:225–267` · `app/ponto/management/commands/processar_alertas_avancados.py:74–85,144,190,230` · `app/ponto/utils.py:222–237` · `app/core/views.py:244,411` · `app/chamados/services/aviso_pendencia.py:7–20` · `app/ponto/services/geofence.py:254–361` · `app/static/sw.js:88–106` · `app/docs/PROMPTS.md:3008` |

Outras entradas diretas de `abrir/criar` encontradas na varredura estática registram atos de ponto, cadastro, atendimento ou auditoria. Entradas de ponto incluem justificativa, ausência, cluster, turno aberto retroativo, grade e batida. Entradas administrativas incluem adesão, régua, abertura manual, regularização externa, vínculo, desligamento, benefício e aceite. A sonda mede perguntas, portanto o número de chamados e avisos que nasceram junto aos 32 está [nao verificado]. `app/api/views.py:727,1955,2138` · `app/api/views_core.py:719` · `app/ponto/services/justificativa.py:411` · `app/ponto/services/ausencia.py:805` · `app/ponto/services/cluster_espurio.py:196` · `app/ponto/services/triagem_batida.py:107,336,459` · `app/ponto/utils.py:40,103` · `app/ponto/views.py:310,3204` · `app/ponto/management/commands/detectar_ausencias.py:191,272,511,694` · `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151` · `app/ponto/management/commands/reconciliar_grade.py:507` · `app/ponto/management/commands/processar_alertas_turno.py:335` · `app/ponto/management/commands/processar_alertas_avancados.py:121` · `app/chamados/services/adesao.py:76` · `app/escala/regua_defesa.py:51` · `app/chamados/services/abertura.py:47,172` · `app/chamados/views.py:974` · `app/chamados/services/regularizacao_ext.py:250` · `app/colaboradores/services/vinculo.py:413` · `app/colaboradores/services/desligamento.py:233` · `app/colaboradores/views.py:2081,2467` · `sonda/anexos:3–15`

## 3. Porta única e fonte

- **Fonte da decisão de emissão da classe** — `app/chamados/services/fabrica_da_celula.py::limbo_vai_a_pauta`. A porta existente é `perguntar_pela_celula`. O desenho do brief é o repasse consultar a mesma decisão para o **dia e motivo de cobrança** antes de abrir pai, pergunta ou push por esse motivo. Os vigias e o leitor que escolhe o fallback precisam reconhecer a Pauta como destino cumprido. O INSERT continua sob o contrato de identidade, inclusive para as declarações e conversas. `app/chamados/services/fabrica_da_celula.py:207–245,251–285` · `app/chamados/services/disputa_emissao.py:837–860,1059–1063,1117–1124,1303–1305` · `app/chamados/services/pergunta_no_app.py:176–196` · `app/chamados/models.py:3273–3325`
- **Juiz da entrega** — `competencia_entregue`, registrado como `_K6` em `app/core/juizes.py:352` e implementado em `app/folha/export.py:661`. O fato é TXT vigente para a tripla `(empresa_id, mês, ano)`. Para um dia, a composição já existe em `competencia_do_dia_entregue`, que chama `janela_atual` com o corte da empresa e usa mês e ano do **fim** da janela. TXT revogado sem substituto não configura entrega. A guardada exige também linha na `GUARDA_COMPETENCIA`. `app/core/juizes.py:343–361` · `app/folha/export.py:661–699` · `app/chamados/services/vigia_fio.py:839–861` · `app/ponto/services/fechamento.py:38–52,1826–1838`
- **Destino decidido** — A leitura escrita de F1C4-3 em `RELATO:9049` restringe a Pauta DP substitutiva ao limbo. A L-113 permite o nascimento do chamado e DINHEIRO 2 limita a trava do gravado à guardada. A diferença protegida tem destino DP com os dois números pela L-092. Para eventual mudança de números na entregue sem guarda vale o rito da L-113 × DINHEIRO 2, com versão anterior preservada, DIFF antes de ato de frota e aviso ao DP. A Pauta de limbo leva **dia e motivo**. `app/docs/PROMPTS.md:1719` · `app/docs/RELATO.md:9049` · `app/docs/LEIS.md:125,155–156` · `app/chamados/services/fabrica_da_celula.py:268–285`

## 4. Matriz de REDs descritos

Casos de aceitação para o brief. A cópia já tem testes escritos para limbo aberto, limbo entregue, trabalho entregue e repetição da Pauta. Resultado de execução nesta leitura [nao verificado]. `app/chamados/tests/test_f1c4_3_emissores.py:199–256`

| RED | Cadastro, dia e escritor | Aberta | Entregue sem guarda | Entregue guardada | Regra |
|---|---|---|---|---|---|
| **1** | Ativo, limbo, dia com marco vencido e motivo devido. Sistema pela fábrica **e pelo repasse**. | Pergunta de fato. | Pauta DP de dia e motivo, zero pergunta e zero push de questionário pelo motivo. | Mesmo destino. Gravado protegido. | `app/docs/RELATO.md:9049` · `app/docs/LEIS.md:156` · `app/chamados/services/fabrica_da_celula.py:207–231` |
| **2** | Mesmo limbo em dia passado, com chamado já vivo. Humano por cobrar dia ou repasse da mesa. | Pergunta devida pela ata. | Pauta DP ainda que o fallback encontre órfão. | Mesmo destino. | `app/docs/RELATO.md:9049` · `app/chamados/services/cobrar_dia.py:39–53` · `app/chamados/services/acoes_disputa.py:220–230` |
| **3** | Ativo, `trabalha=True`, marco devido. Sistema, inclusive vigia de hora, ou humano cobrando pela lavra. | Pergunta devida. | Pergunta devida. | Pergunta devida. Gravado protegido. | `app/docs/LEIS.md:91,120,155–156` · `app/docs/RELATO.md:9049` · `app/ponto/services/vigia_de_hora.py:23–31,173–183` |
| **4** | Ativo, dia passado sem turno previsto, hipótese de CADASTRO. Sistema ou humano pelo julgamento. | Uma pendência de CADASTRO por colaborador. | Mesmo destino. | Mesmo destino. | `app/docs/PROMPTS.md:2004` · `app/chamados/services/fabrica_da_celula.py:199–205,317–373` |
| **5** | Dia futuro, limbo sem motivo devido, ou dia que o juiz considera sem trabalho. Cobrança pela célula, humana ou de sistema. | Zero emissão de cobrança por esse motivo. | Mesmo resultado. | Mesmo resultado. | `app/docs/PROMPTS.md:1726` · `app/chamados/juizes.py:501` · `app/chamados/services/fabrica_da_celula.py:105–125,223–231` |
| **6** | Humano declara um horário ou faz uma conversa administrativa. Na conversa, o dia é o civil do ato. | Segue a porta do ato. | Segue a porta do ato. A inserção por si só está fora de B2. | Segue a porta do ato. Eventual escrita no gravado obedece à guarda. | `app/docs/RELATO.md:6038` · `app/docs/LEIS.md:155–156` · `app/chamados/services/declaracao_texto.py:388–405,693–703` · `app/chamados/models.py:3273–3300` |
| **7** | Mesmo limbo e motivo repetido por humano e sistema. Pauta já viva, feita ou cancelada. | Dedup da pergunta de fato. | Uma Pauta para aquele motivo. Fábrica, contador e repasse reconhecem o destino cumprido. | Mesmo resultado. | `app/chamados/models.py:3273–3288,3509–3518` · `app/chamados/services/fabrica_da_celula.py:234–285` · `app/docs/BACKLOG.md:1076,2684` |
| **8** | Mesmo dia em empresa com corte próprio. TXT vigente da competência vizinha ou TXT daquela tripla revogado sem substituição. Humano e sistema. | K6 falso para o dia. Segue a coluna aberta mesmo que haja linha de guarda no mês. | Com TXT vigente da tripla, desvio do limbo. | Com TXT vigente e linha de guarda, mesmo desvio do limbo. | `app/chamados/services/vigia_fio.py:839–861` · `app/folha/export.py:669–699` · `app/ponto/services/fechamento.py:1826–1838` |

## 5. Padrão, obras em voo e perguntas de lei

**Padrão nomeado** — **Single Writer Principle**, no glossário como juiz único / escritor único. A autoridade de entrega continua em K6. O sítio existente da decisão de limbo serve ao escritor e aos leitores. O ponto de concorrência da Pauta de limbo já está registrado em `EMIS-PAUTA-DEDUP`. `app/docs/GLOSSARIO.md:12` · `app/core/juizes.py:352` · `app/chamados/services/fabrica_da_celula.py:223–285` · `app/docs/BACKLOG.md:1076`

| Arquivos candidatos para o brief | Cruzamento documentado |
|---|---|
| `fabrica_da_celula.py`, `disputa_emissao.py`, `pergunta_no_app.py` e o vigia `disparar_perguntas_competencia.py` | Núcleo do desvio, do repasse e dos leitores. `EMIS-PAUTA-DEDUP` e `E4A2-LIMBO-EXPORTADO-COMO-ALVO` já registram os pontos comuns. `ATELA-PERGUNTA-PROPRIA-SEM-PAR` cruza o repasse e está registrada com c2 `e5754a513` e inteira da recomposição `5bcc9c666`. `app/chamados/services/fabrica_da_celula.py:207–285` · `app/chamados/services/disputa_emissao.py:837–860,1041–1063` · `app/chamados/services/pergunta_no_app.py:164–196` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–124` · `app/docs/BACKLOG.md:1076,2239,2684` · `app/docs/RELATO.md:417–433,453` |
| `cartorio.py`, `detectar_ausencias.py` e `reconciliador.py` | São entradas do RED e pontos de cruzamento se o diff chegar nelas. O RELATO registra BECO em `cartorio.py` com `a4f99a66f`, ATELA em `detectar_ausencias.py` e E4B em `reconciliador.py`, com c45 `8274f718e` e c46 `03a32a4b2`. `app/ponto/services/cartorio.py:1102–1107,1899–1904` · `app/ponto/management/commands/detectar_ausencias.py:788–805` · `app/chamados/reconciliador.py:1538–1546` · `app/docs/RELATO.md:411–418,453,547` |
| `chamados/models.py`, `tarefa_do_dia.py`, `folha/export.py` e `fechamento.py` | São dependências de leitura do contrato. O histórico documentado registra E4C-F8 em modelo e tarefa do dia, REGEN-09 na porta da exportada e COMPETENCIA-PAGA-UM-JUIZ em guarda e export. O 

[truncado em 20000 de 21180 caracteres]

## 06/12 14:46 · sessao 7428df7b148b · REMEDE-BECOS-0612 · leitura · origem=Code

RESUMO: achado 3 | proximo: validar a v2 na sombra carimbada | onde: becos.py:235
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-003 (`app/docs/LEIS.md:61`), PARADA 2 e 3 (`CLAUDE.md:170`, `CLAUDE.md:174`), UI L2 e L4 (`app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`)

### Âncoras na cópia `7223f3026161c217dd76c26e6878c33d409b823c`

| Âncora original do anexo | Count original | Texto na cópia | Count atual | Fonte |
|---|---:|---|---:|---|
| Modal, `{{ perg.pergunta }}</div>` | 1 | `{{ perg.pergunta }}</div>` | 1 | `app/templates/chamados/partials/modal_fio.html:163` |
| Modal, `<strong>Resposta:</strong> {{ perg.resposta_colab }}` | 0 | `<strong>Resposta:</strong> {{ resposta.resposta_colab }}` | 1 | `app/templates/chamados/partials/modal_fio.html:222` |
| Modal, `{{ it.dia }}</span>` | 1 | `{{ it.dia }}</span>` | 1 | `app/templates/chamados/partials/modal_fio.html:482` |
| Modal, `<form hx-post="{% url 'chamados:conferir_data_pergunta' perg.pk %}"␠` | 0 | `<form method="post" action="{% url 'chamados:conferir_data_pergunta' perg.pk %}" hx-post="{% url 'chamados:conferir_data_pergunta' perg.pk %}"␠` | 1 | `app/templates/chamados/partials/modal_fio.html:176` |
| Cartão local, `{{ perg.pergunta }}</div>` | 1 | `{{ perg.pergunta }}</div>` | 1 | `app/templates/chamados/partials/_pergunta_card.html:33` |
| Cartão local, `<strong>Resposta do colab:</strong> {{ perg.resposta_display }}` | 0 | `<strong>Resposta do colab:</strong> {{ resposta.resposta_display }}` | 1 | `app/templates/chamados/partials/_pergunta_card.html:36` |

`␠` representa o espaço final da âncora do formulário. As três substituições preservam o ponto de marcação dos pares nos respectivos blocos de resposta e do formulário na mesma rota por `perg.pk`. A guarda `count == 1` passa nas seis ocorrências da v2. `becos.py:235`, `becos.py:248`, `app/templates/chamados/partials/modal_fio.html:175`, `app/templates/chamados/partials/modal_fio.html:220`, `app/templates/chamados/partials/_pergunta_card.html:34`.

O `RELATO` cita `98be0e9e5`, `447bfa672` e `868d54c8e`. `git log` e `git show` devolveram `not a git repository` na cópia criada por `git archive`. A atribuição de cada mudança a um commit fica **[nao verificado]**. `app/docs/RELATO.md:435`, `bin/codex_pergunta.sh:864`.

Compilei a v2 em memória e conferi as inserções de `template_marcado` nos dois arquivos. O diff altera apenas os três literais de ancoragem. A renderização pelo Django e a execução na sombra ficam **[nao verificado]**. O conteúdo de `r.md` segue na resposta, pois a cópia é somente leitura. `becos.py:221`, `becos.py:235`, `becos.py:248`, `bin/codex_pergunta.sh:865`, `bin/codex_pergunta.sh:1087`.

### `becos_v2.py`

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
from collections import defaultdict
from datetime import date
from functools import lru_cache
from html.parser import HTMLParser
from types import SimpleNamespace
from typing import NamedTuple


def parar(fonte, motivo):
    print(f"BECO|ABORTOU|{fonte}|{motivo}", flush=True)
    raise SystemExit(1) from None


def fonte_segura(caminho, linha):
    _, separador, relativo = caminho.rpartition("/app/")
    return f"{'app/' + relativo if separador else caminho.rsplit('/', 1)[-1]}:{linha}"


SINAIS_DE_DOMINIO = {('chamados.materializacao', 'tipo_marco_divergente')}
SINAIS_CONTADOS = {}


class FalhasSemDados:
    def __enter__(self):
        self.anterior = logging.getLogRecordFactory()

        def fabrica(*args, **kwargs):
            registro = self.anterior(*args, **kwargs)
            _a = registro.args if isinstance(registro.args, tuple) else ()
            if (registro.name, _a[0] if _a else None) in SINAIS_DE_DOMINIO:
                # alarme de dominio emitido pelo codigo real (materializacao.py:595-602): a leitura
                # deu certo e devolveu o tipo; conta-se, nao aborta. Qualquer outro ERROR aborta.
                SINAIS_CONTADOS[_a[0]] = SINAIS_CONTADOS.get(_a[0], 0) + 1
            elif registro.levelno >= logging.ERROR or (
                registro.exc_info and registro.exc_info[0]
            ):
                parar(fonte_segura(registro.pathname, registro.lineno), "erro_do_leitor")
            registro.msg, registro.args = "", ()
            registro.levelno = logging.NOTSET - 1
            return registro

        logging.setLogRecordFactory(fabrica)

    def __exit__(self, tipo, erro, quadro):
        logging.setLogRecordFactory(self.anterior)
        if tipo is None or (tipo is SystemExit and erro.code == 1):
            return False
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        parar(fonte_segura(quadro.tb_frame.f_code.co_filename, quadro.tb_lineno), tipo.__name__)


with FalhasSemDados():
    from django.conf import settings
    from django.db import connection
    from django.utils import timezone
    from django_tenants.utils import schema_context

    if getattr(settings, "HASNER_SOMBRA", False) is not True:
        parar("bin/sonda_leitura.sh:94", "HASNER_SOMBRA_ausente")
    db = connection.settings_dict
    if (db["NAME"], db["HOST"]) != ("sombra", "sombra_db"):
        parar("bin/sonda_leitura.sh:94", "conexao_fora_da_sombra")
    if connection.in_atomic_block or not connection.get_autocommit():
        parar("app/chamados/models.py:761", "sonda_exige_transacao_propria")

    from django.contrib.auth.models import User
    from django.db.models import Q
    from django.template import Context, engines

    from chamados.catalogo.motor import TERMINAIS, VIVOS, decidir
    from chamados.juizes import (
        _dia_de_turno_da_pergunta,
        competencia_do_chamado,
        dia_do_fato,
        pergunta_viva,
        perguntas_vivas_de,
    )
    from chamados.models import (
        ChamadoColaborador,
        DecisaoPergunta,
        DisputaSupervisao,
        PerguntaDisputa,
        motivo_implausivel_validacao,
    )
    from chamados.reconciliador import (
        _veredito_premissa,
        eventos_pendentes,
        retencao_da_retratacao,
    )
    from chamados.services.acoes_chamado import montar_contexto_detalhe
    from chamados.services.fio import (
        chamado_que_lista,
        contexto_parcial_fio,
        data_do_fato_de,
        disputas_do_chamado_em_lote,
    )
    from chamados.services.materializacao import (
        _data_em_disputa,
        estado_aplicacao_pergunta,
        espera_declarado_x_gravado,
    )
    from chamados.services.tarefa_do_dia import (
        carga_da_tarefa,
        exigencia_das_perguntas,
        porta_da_tarefa,
    )
    from chamados.services.validacao import (
        _e_aceite_de_folga,
        _resposta_de_hora,
        entrega_que_barra_a_validacao,
        fila_validar_classificada,
    )
    from chamados.services.verbos import particionar_verbos
    from chamados.utils import pode_agir_chamado
    from chamados.views import _is_gestor
    from chamados.views_cobrar import _pode_validar_lote
    from colaboradores.mixins import tem_acao
    from colaboradores.models import Empresa
    from folha.fora_da_folha import dias_que_seguram
    from folha.models import RetratoFolha
    from folha.retrato_folha import TIPO_SEM_CAUSA, TIPOS, dono_da_linha
    from ponto.janelas import janela_fechamento
    from ponto.services.declarar_dia import checar_declaracao, o_dia_ja_e_folga
    from ponto.supra_juiz import perguntas_que_seguram_csf


MES, ANO = 11, 2026
EMPRESAS = (2, 3, 4)
GESTOR_S1_PK = 909
NV = "[nao verificado]"
FAMILIAS = ("a", "b", "c", "d", "e", "e_retido_pelo_fechamento",
            "e_retido_na_retratacao", "f")
OBRAS = {
    "a": ("O261-FIO-MORTO-PELO-RETRATO", 1132),
    "b": ("ORFAS-VOLTOU", 2102),
    "c": ("FDS-S1-C2-SEM-ACAO", 2197),
    "d": ("O261-E-CELULA-20-UM-DONO", 1012),
    "e": ("FDS-S1-C3-PREMISSA-MORTA", 2198),
    "f": ("FDS-S1-C1-SEM-SAIDA", 2196),
}
ACOES = {"validar_pergunta", "recusar_pergunta", "corrigir_resposta", "conferir_data"}


class Linha(NamedTuple):
    colab: int
    dia: date | None
    referencia: str
    motivo: str
    fonte: str
    obra: tuple


def ref(pk):
    return str(pk) if pk is not None else "-"


def dia_pergunta(p):
    # O fallback pela celula e a costura da S1. app/chamados/juizes.py:58,339
    dia = _dia_de_turno_da_pergunta(p)
    if dia is None and not p.conversa and p.celula_id:
        return p.celula.data, "celula"
    return dia, "dia_do_turno"


def consulta_perguntas(emp):
    return PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id=emp).select_related(
        "disputa__colaborador__empresa", "disputa__chamado",
        "chamado_destino__colaborador", "chamado_destino__celula", "celula",
    ).prefetch_related("decisoes")


class Cartoes(HTMLParser):
    def __init__(self, html, chamado_local=None):
        super().__init__()
        self.perguntas = defaultdict(set)
        self.pares = defaultdict(set)
        self.formularios = defaultdict(list)
        self.chamado_local = chamado_local
        self.formulario = None
        self.feed(html)
        self.close()

    def handle_starttag(self, tag, atributos):
        a = dict(atributos)
        if "data-beco-pergunta" in a:
            self.perguntas[int(a["data-beco-pergunta"])].add(int(a["data-beco-chamado"]))
        if "data-beco-par" in a:
            self.pares[int(a["data-beco-par"])].add(int(a["data-beco-chamado"]))
        if tag == "form":
            self.formulario = {}
            if "data-beco-conferir" in a:
                self.formulario.update(
                    acao="conferir_data",
                    pergunta_id=a["data-beco-conferir"],
                    chamado_id=a["data-beco-chamado"],
                )
        elif tag == "input" and self.formulario is not None and a.get("type") == "hidden":
            nome = a.get("name")
            if nome in {"acao", "pergunta_id", "chamado_id", "confirmar_implausivel"}:
                self.formulario[nome] = a.get("value", "")

    def handle_endtag(self, tag):
        if tag != "form" or self.formulario is None:
            return
        f, self.formulario = self.formulario, None
        if f.get("acao") in ACOES:
            cid = int(f.get("chamado_id", self.chamado_local))
            self.formularios[int(f["pergunta_id"])].append(
                (cid, f["acao"], f.get("confirmar_implausivel") == "1")
            )


@lru_cache(maxsize=2)
def template_marcado(modal):
    # Marcadores em memoria nas ramificacoes reais. O HTML fica em memoria.
    # app/templates/chamados/partials/modal_fio.html:160,173,219,470
    # app/templates/chamados/partials/_pergunta_card.html:28,31
    engine = engines["django"].engine
    nome = "modal_fio.html" if modal else "_pergunta_card.html"
    caminho = f"chamados/partials/{nome}"
    fonte = engine.get_template(caminho).source
    pk = "perg.pk"
    card = "chamado.pk"

    def marca(tipo, pergunta=pk):
        return f'<span data-beco-{tipo}="{{{{ {pergunta} }}}}" data-beco-chamado="{{{{ {card} }}}}"></span>'

    resposta = (
        "<strong>Resposta:</strong> {{ resposta.resposta_colab }}" if modal
        else "<strong>Resposta do colab:</strong> {{ resposta.resposta_display }}"
    )
    pergunta = "{{ perg.pergunta }}</div>"
    trocas = [(pergunta, marca("pergunta") + pergunta), (resposta, marca("par") + resposta)]
    if modal:
        gaveta = "{{ it.dia }}</span>"
        conferir = (
            """<form method="post" action="{% url 'chamados:conferir_data_pergunta' perg.pk %}" """
            """hx-post="{% url 'chamados:conferir_data_pergunta' perg.pk %}" """
        )
        trocas.extend((
            (gaveta, marca("pergunta", "it.pergunta_id") + gaveta),
            (conferir, conferir + 'data-beco-conferir="{{ perg.pk }}" data-beco-chamado="{{ chamado.pk }}" '),
        ))
    for original, marcado in trocas:
        if fonte.count(original) != 1:
            parar(f"app/templates/{caminho}:1", "marcador_do_template_mudou")
        fonte = fonte.replace(original, marcado, 1)
    return engine.from_string(fonte)


@lru_cache(maxsize=None)
def chamado_de(pk):
    return ChamadoColaborador.objects.select_related(
        "colaborador__empresa", "celula"
    ).get(pk=pk)


def validar_em_leitura(p, confirma):
    # RECONSTRUIDO: testemunhas da S1, sem executar o ato sob trava.
    # app/chamados/services/validacao.py:218,755,779,782
    if not p.respondida or DecisaoPergunta.composta(p).validada_em is not None:
        return False
    if not confirma and motivo_implausivel_validacao(p):
        return False
    if _e_aceite_de_folga(p):
        dia, colab = p.data_evento, p.disputa.colaborador
        return bool(dia and (
            o_dia_ja_e_folga(colab, dia)
            or checar_declaracao(colaborador=colab, dias=[dia], tipo="folga")["aceitos"]
        ))
    if entrega_que_barra_a_validacao(p):
        return False
    if _resposta_de_hora(p):
        if espera_declarado_x_gravado(p):
            return False
        aplicacao = estado_aplicacao_pergunta(p.disputa, p)
        if aplicacao is None:
            parar("app/chamados/services/materializacao.py:880", "sem_testemunha_da_resposta_de_hora")
        return aplicacao["estado"] in ("aplicavel", "ja_satisfeita", "aplicada") [nao verificado]
    return not (p.tipo_resposta == "data_hora" and _data_em_disputa(p))


class TelaGestor:
    def __init__(self, conta, verbos, lote):
        self.conta = conta
        self.req = SimpleNamespace(user=conta, GET={})
        self.verbos = verbos
        self.lote = lote
        self.pode_inline = tem_acao(conta, "gerir_chamados")

    @lru_cache(maxsize=None)
    def modal(self, colab):
        # O GET marca lidas. O construtor do parcial le o mesmo fio.
        # app/chamados/views.py:870,881,890; app/chamados/services/fio.py:573,610
        ctx = contexto_parcial_fio(self.req, colab)
        ctx["cor_disputas_map"] = DisputaSupervisao.cor_map_por_colaborador(colab)
        for ch in ctx["chamados"]:
            if ch.disputa_obj is not None and ch.explicacao is None:
                parar("app/chamados/services/fio.py:437", "explicador_sem_resposta")
            for p in ch.perguntas_disputa:
                estado = p.estado_aplicacao or {}
                if estado.get("detalhe") == "estado de aplicacao indisponivel -- sem validar":
                    parar("app/chamados/services/fio.py:470", "erro_na_testemunha_da_aplicacao")
        return Cartoes(template_marcado(True).render(Context(ctx, use_l10n=False)))

    @lru_cache(maxsize=None)
    def local(self, pk):
        ch = chamado_de(pk)
        # Colisao GLPI -> detalhe local, igual a casca. app/chamados/views.py:219
        if ch.ticket_id_glpi is not None:
            alvo = ChamadoColaborador.objects.filter(
                pk=ch.ticket_id_glpi, ticket_id_glpi__isnull=True
            ).values_list("pk", flat=True).first()
            return self.local(alvo) if alvo is not None else Cartoes("")
        ctx = montar_contexto_detalhe(self.req, ch, True, ())
        html = "".join(
            template_marcado(False).render(Context({**ctx, "perg": p}, use_l10n=False))
            for p in ctx["perguntas_disputa"]
        )
        return Cartoes(html, chamado_local=pk)

    @lru_cache(maxsize=None)
    def eleita(self, pk):
        return disputas_do_chamado_em_lote([pk]).get(pk)

    @lru_cache(maxsize=None)
    def inline(self, pk):
        ch = chamado_de(pk)
        if not (self.pode_inline and self.verbos.get(pk) == "validar"
                and pode_agir_chamado(self.conta, ch)):
            return set()
        d = self.eleita(pk)
        if d is None or d.colaborador_id != ch.colaborador_id:
            return set()
        return {p.pk for p in perguntas_vivas_de(d) if p.respondida}

    def formularios(self, p, cartoes, canal):
        ancora = chamado_que_lista(p)
        for cid, acao, confirma in cartoes.formularios.get(p.pk, ()):
            if acao == "conferir_data":
                # O POST e por pergunta, com a permissao de tela. app/chamados/views.py:1288
                if self.pode_inline and data_do_fato_de(p)[1] and p.data_conferida_em is None:
                    yield acao
                continue
            if cid != ancora or not pode_agir_chamado(self.conta, chamado_de(cid)):
                continue
            if canal == "local" and not p.disputa.aberta:
                continue
            if acao == "validar_pergunta":
                if canal == "fio" and chamado_de(cid).colaborador_id != p.disputa.colaborador_id:
                    continue
                if validar_em_leitura(p, confirma):
                    yield acao
                continue
            # app/chamados/services/fio.py:694,709,776
            if not p.disputa.aberta or (canal == "fio" and self.eleita(cid) is None):
                continue
            if DecisaoPergunta.composta(p).validada_em is not None:
                continue
            if acao == "recusar_pergunta" and p.respondida and not p.fora_do_fato():
                yield acao
            if acao == "corrigir_resposta" and p.tipo_resposta == "hora":
                yield acao

    def consultar(self, p, ch=None, *, medir_acoes=False):
        ids = {chamado_que_lista(p), p.disputa.chamado_id, ch.pk if ch else None} - {None}
        colabs = {p.disputa.colaborador} | {chamado_de(pk).colaborador for pk in ids}
        canais = [("fio", self.modal(colab)) for colab in sorted(colabs, key=lambda c: c.pk)]
        canais += [("local", self.local(pk)) for pk in sorted(ids)]
        no_lote = p.pk in self.lote  # app/chamados/views_cobrar.py:371
        visivel = no_lote or any(p.pk in c.perguntas for _, c in canais)
        par = no_lote or any(p.pk in c.pares for _, c in canais)
        acoes = set()
        if medir_acoes and par:
            acoes = {acao for canal, c in canais for acao in self.formularios(p, c, canal)}
            if (no_lote or any(p.pk in self.inline(pk) for pk in ids)) and validar_em_leitura(p, False):
                acoes.add("validar_pergunta")
        return visivel, par, acoes


def medir_a(empresa, janela, agora, hoje, vivos, perguntas_dia, tela):
    universo = dias_que_seguram(empresa, MES, ANO, hoje=hoje)
    ancoras = defaultdict(set)
    for ch in vivos.values():
        dia = dia_do_fato(ch, fortes=True)
        if dia is not None:
            ancoras[ch.colaborador_id, dia].add(ch.pk)
    for chave, perguntas in perguntas_dia.items():
        for p, _ in perguntas:
            pk = chamado_que_lista(p)
            if pk in vivos and vivos[pk].colaborador_id == chave[0]:
                ancoras[chave].add(pk)

    candidatos = {}
    for cid, (_, dias) in universo["dias"].items():
        for r in dias:
            chave = (cid, r["data"])
            if chave not in ancoras:
                candidatos[chave] = r
    if not candidatos:
        return []

    colabs = universo["colabs"]
    carga = carga_da_tarefa(
        [colabs[cid] for cid in sorted({cid for cid, _ in candidatos})],
        *janela, agora,
    )
    linhas = []
    for (cid, dia), r in sorted(candidatos.items()):
        tarefa = carga.tarefa(colabs[cid], dia)
        porta = porta_da_tarefa(tarefa)
        fila = (porta or {}).get("fila") or ()
        if any(pk in vivos and vivos[pk].colaborador_id == cid for pk in fila):
            continue
        ps = [p for p, viva in perguntas_dia.get((cid, dia), ()) if viva]
        if any(tela.consultar(p)[0] for p in ps):
            continue
        linhas.append(Linha(
            cid, dia, "-",
            f"{r['motivo']} celula={ref(r['celula_id'])} "
            f"rota_tarefa={(porta or {}).get('rota') or '-'} "
            f"fio_tarefa={(porta or {}).get('fio') or '-'} nao_sei={int(tarefa['nao_sei'])} "
            "RECONSTRUIDO: juncao_colab_dia_ancora_e_superficies_admin",
            "app/folha/export.py:1240", OBRAS["a"],
        ))
    return linhas


def medir_c(emp, janela, agora, ho

[truncado em 20000 de 32548 caracteres]

## 06/12 14:44 · sessao 9c35e0904256 · CERCA-DO-DEV-0612 · leitura · origem=Code

RESUMO: verde | proximo: medir as duas janelas a partir de 07/12 14:33 | onde: app/docs/BACKLOG.md:2341  
leis lidas: LEI-AKITA 2, 4, 8 e 9 (CLAUDE.md:14, CLAUDE.md:19, CLAUDE.md:29, CLAUDE.md:31), L-003 (app/docs/LEIS.md:61), CERCA-DO-DEV-0612-1435 (app/docs/PROMPTS.md:3584).

`padrao=n/a (medida)`. O medidor passou pela comparação dos três trechos extraídos com o fonte e por casos sintéticos de borda, p95 e recusa. Os agregados reais estão pendentes. O lado depois fecha em 07/12 às 14:33. A promoção deste texto para `r.md` pelo wrapper está [nao verificado]. `bin/codex_pergunta.sh:727`, `bin/codex_pergunta.sh:728`, `bin/codex_pergunta.sh:732`, `bin/codex_pergunta.sh:1087`, `bin/codex_pergunta.sh:1098`, `app/docs/BACKLOG.md:2341`.

- **Série.** O comentário `#V:health_serie` aparece também na recusa por falta de série. Para conferir, abra `hser=` e compare os dois textos entre aspas simples com as capturas de `re_serie`. São o valor integral de `u` e o programa `awk`, repassados como `awk -v u="$ua_portao" "$awk_serie"`. O filtro de janela entrega a linha inteira ao programa original. Em `hlim=`, confira o mesmo `sort -g` e o `awk` extraído que seleciona o posto `ceil(0,95 × n)`. O p95 é em segundos e sai como `NA` se a série filtrada estiver vazia. `bin/codex_pergunta.sh:724`, `bin/codex_pergunta.sh:727`, `bin/codex_pergunta.sh:728`, `bin/codex_pergunta.sh:730`.
- **Recusas.** Conta cada `wrapper.out` uma vez quando o diagnóstico é `health_lento` e o resultado final é `rc=2 motivo=PORTAO`. A hora vem do **mtime do próprio `wrapper.out`**, como aproximação do fim da chamada. A leitura histórica depende de os arquivos disponíveis preservarem esse mtime. `bin/codex_pergunta.sh:189`, `bin/codex_pergunta.sh:475`, `bin/codex_pergunta.sh:547`, `bin/codex_pergunta.sh:711`, `bin/codex_pergunta.sh:732`, `app/docs/MODO-CHAT-CODEX.md:27`, `app/docs/MODO-CHAT-CODEX.md:31`.
- **Janela.** `INI` entra e `FIM` fica de fora, com corte em `14:33:00` no fuso `America/Sao_Paulo`. O carimbo do access log vem sem offset. O script assume o mesmo fuso para o carimbo e aceita `TZ_ACCESS_CORE` se o logger usar outro. O fuso efetivo do logger está [nao verificado]. `app/gunicorn.core.conf.py:75`, `app/gunicorn.core.conf.py:76`, `app/docs/INFRA.md:14`.

`mede_cerca.sh INI FIM`

```bash
#!/usr/bin/env bash
set -uo pipefail

falha() { printf '%s\n' "$1" >&2; exit 1; }

extrai_awk() {
  # bin/codex_pergunta.sh:712,727,728
  local linha dentro=0 series=0 postos=0 literal="'([^']+)'"
  local re_serie='^[[:space:]]*hser="\$\(awk -v u='"$literal $literal"
  re_serie+=' "\$VIVO"/app/logs/access-core\.log\* 2>/dev/null\)"[[:space:]]+#V:health_serie[[:space:]]*$'
  local re_p95='^[[:space:]]*hlim="\$\(printf '"$literal"' "\$hser" \| sort -g \| awk '"$literal"'\)"[[:space:]]*$'
  while IFS= read -r linha; do
    [[ $linha == '  _portao() {' ]] && dentro=1
    (( dentro )) || continue
    [[ $linha == '  }' ]] && break
    if [[ $linha =~ $re_serie ]]; then
      ua_portao=${BASH_REMATCH[1]}
      awk_serie=${BASH_REMATCH[2]}
      ((series+=1))
    elif [[ $linha =~ $re_p95 ]]; then
      [[ ${BASH_REMATCH[1]} == '%s\n' ]] || return 1
      awk_p95=${BASH_REMATCH[2]}
      ((postos+=1))
    fi
  done
  (( series == 1 && postos == 1 ))
}

serie_na_janela() {
  # app/gunicorn.core.conf.py:75,76; bin/codex_pergunta.sh:727
  LC_ALL=C awk -v ini="$ini_log" -v fim="$fim_log" '
    {
      t = substr($0, 1, 19)
      if (substr($0, 20, 1) == " " && t >= ini && t < fim) print $0
    }
  ' "$@" | awk -v u="$ua_portao" "$awk_serie"
}

classifica_recusa() {
  # bin/codex_pergunta.sh:189,475,547,711,732
  awk '
    /^construtor: vaga [0-9]+ fechada pelo portao \([0-9]+ outra\(s\) viva\(s\)\): \/health\/ do saas_core lento: [0-9]+[.][0-9]+ s > p95 [0-9]+([.][0-9]+)? s da serie do proprio \/health\/ \(rc 2; Codex nao chamado\)$/ {
      lento = 1
    }
    /^CODEX_RESULTADO rc=[0-9]+ motivo=[A-Z_]+$/ {
      conta = (lento && $0 == "CODEX_RESULTADO rc=2 motivo=PORTAO")
      lento = 0
      next
    }
    NF { conta = 0 }
    END { print conta+0 }
  ' "$@"
}

conta_recusas() {
  # app/docs/MODO-CHAT-CODEX.md:27,31
  find -P "$vivo/logs" -type f -name wrapper.out -print0 |
    {
      total=0
      while IFS= read -r -d '' arquivo; do
        hora=$(stat -c %Y -- "$arquivo") || exit 1
        (( hora >= ini_s && hora < fim_s )) || continue
        conta=$(classifica_recusa "$arquivo") || exit 1
        ((total+=conta))
      done
      printf '%s\n' "$total"
    }
}

minuto='^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}$'
[[ $# == 2 && $1 =~ $minuto && $2 =~ $minuto ]] ||
  falha "uso: mede_cerca.sh 'AAAA-MM-DD HH:MM' 'AAAA-MM-DD HH:MM'"

fuso=America/Sao_Paulo
ini_s=$(TZ="$fuso" date -d "$1" +%s 2>/dev/null) || falha 'INI invalido'
fim_s=$(TZ="$fuso" date -d "$2" +%s 2>/dev/null) || falha 'FIM invalido'
agora_s=$(date +%s) || falha 'relogio indisponivel'
(( ini_s < fim_s && fim_s <= agora_s )) || falha 'janela invalida ou ainda aberta'

fuso_log=${TZ_ACCESS_CORE:-$fuso}
ini_log=$(TZ="$fuso_log" date -d "@$ini_s" '+%F %T') || falha 'INI do log invalido'
fim_log=$(TZ="$fuso_log" date -d "@$fim_s" '+%F %T') || falha 'FIM do log invalido'

extrai_awk 2>/dev/null < bin/codex_pergunta.sh ||
  falha 'forma de hser ou hlim inesperada em _portao'
vivo=$(cd -- "${CODEX_VIVO:-.}" 2>/dev/null && pwd -P) ||
  falha 'raiz dos logs inacessivel'
shopt -s nullglob
acessos=("$vivo"/app/logs/access-core.log*)
(( ${#acessos[@]} )) || falha 'serie de acesso indisponivel'

serie=$(serie_na_janela "${acessos[@]}" 2>/dev/null) ||
  falha 'falha ao ler a serie'
n=$(printf '%s\n' "$serie" | awk 'NF {n++} END {print n+0}') ||
  falha 'falha ao contar amostras'
# bin/codex_pergunta.sh:728. -T /dev/null impede temporarios do sort.
p95=$({ printf '%s\n' "$serie" | sort -g -T /dev/null | awk "$awk_p95"; } 2>/dev/null) ||
  falha 'falha ao calcular p95'
recusas=$(conta_recusas 2>/dev/null) || falha 'falha ao ler wrapper.out'

printf 'n=%s p95_s=%s recusas_health_lento=%s\n' "$n" "${p95:-NA}" "$recusas"
```

A partir da raiz que contém o wrapper, execute o bloco direto do `r.md`. A primeira saída é **antes** e a segunda é **depois**. Use `CODEX_VIVO` se os dois diretórios de logs estiverem em outra raiz. `bin/codex_pergunta.sh:110`, `bin/codex_pergunta.sh:727`, `app/docs/MODO-CHAT-CODEX.md:27`, `app/docs/BACKLOG.md:2341`.

```sh
relatorio=/caminho/para/r.md
mede_cerca() {
  sed -n '/^```bash$/,/^```$/{ /^```/d; p; }' "$relatorio" |
    bash -s -- "$@"
}
mede_cerca '2026-12-05 14:33' '2026-12-06 14:33'
mede_cerca '2026-12-06 14:33' '2026-12-07 14:33'
```

## 06/12 14:44 · sessao 4eed4eab8e20 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: vermelho 16 | proximo: isolar a leitura do marco sem par no juiz existente | onde: app/chamados/juizes.py:1051  
leis lidas: LEI-AKITA origem e testemunha (`CLAUDE.md:11`, `CLAUDE.md:14`), L-061 (`app/docs/LEIS.md:95`), L-085/L-088/L-089 (`app/docs/LEIS.md:117`, `app/docs/LEIS.md:120`, `app/docs/LEIS.md:121`), L-092/L-113/L-117/L-124/L-130 (`app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:145`, `app/docs/LEIS.md:151`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), ATELA-L088-0612-1310 (`app/docs/PROMPTS.md:3578`).

Conteúdo de `r.md` entregue aqui, em modo só leitura. O RELATO identifica `659cd8703` como base e `e5754a513` como commit da ATELA. Os pais e os diffs de `5bcc9c666` estão [nao verificado]. O anexo traz os nomes dos vermelhos. As exceções abaixo foram reproduzidas em memória na cópia. `app/docs/RELATO.md:412`, `app/docs/RELATO.md:415`.

### 1. Dez ERROR — (a), import da ATELA no caminho comum do C6

`fato_do_marco_no_espelho` importa `marco_sem_par_do_chamado` antes de saber se a pergunta cobra sem par. O dublê compartilhado do C6 só expõe `marcos_pendentes`. Os dez métodos reproduziram o mesmo `ImportError`. Alimentação chega pela vitalidade da pergunta. Sentinela chega pela materialização sem slot. O lado anterior é SENTINELA-DO-SLOT volta 5, cura `e6cb7d127` e separação do harness em `f1d73910b`. O lado novo é a leitura especial da ATELA, `e5754a513`. `app/chamados/juizes.py:1051`, `app/chamados/juizes.py:1622`, `app/chamados/juizes.py:849`, `app/chamados/tests/e3_c8b_apoio.py:170`, `app/docs/RELATO.md:3824`, `app/docs/RELATO.md:3827`, `app/docs/RELATO.md:415`.

| Vermelho | Prova no teste | [nao verificado]
|---|---|
| `test_slot_hora_noturno_alimenta_grade_vinculo_e_plantio_reais` | `app/chamados/tests/test_e3_c8b_sem_banco.py:437` |
| `test_RED_sentinela_volta5_plantio_sem_ts_de_resposta_vigente` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:270` |
| `test_sem_slot_25844_batida_depois_do_corte_nao_prova_a_luz` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:106` |
| `test_sem_slot_25844_duas_pausas_exigem_as_duas_voltas` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:117` |
| `test_sem_slot_25844_luz_do_dia_nao_prova_vinculada_de_outro_dia` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:83` |
| `test_sem_slot_25844_tipo_da_vinculada_diverge_do_marco` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:125` |
| `test_sem_slot_25844_tipo_real_da_luz_diverge_do_marco` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:133` |
| `test_sem_slot_25844_vinculo_prova_a_luz_com_resposta_divergente` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:171` |
| `test_sem_slot_27212_vinculo_em_outro_marco_deixa_saida_sem_lastro` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:183` |
| `test_sem_slot_vinculo_precisa_do_tipo_do_marco_cobrado` | `app/chamados/tests/test_sentinela_volta5_sem_banco.py:143` |

**Cura mínima na origem.** Mover o leitor puro `marco_sem_par_do_chamado` para `ponto/marcos.py` e importar `marcos_acesos` dentro do ramo que reconheceu o marco especial. O ensaio dessa mudança em memória passou os dez métodos acima. `app/ponto/services/lastro.py:62`, `app/ponto/marcos.py:1`, `app/chamados/juizes.py:1051`.

### 2. Dois FAIL — a ata em curso é publicada depois do primeiro consumidor [nao verificado]

O ramo normal monta a ata, chama o supra e só depois publica o mesmo objeto em `_tl.atas`. Na primeira chamada, o supra recebe a ata pelo argumento, enquanto `ata_deste_julgamento` ainda lê a entrada anterior ou `None`. A inversão é visível na cópia. A asserção registrada no traceback da inteira está [nao verificado]. `app/ponto/services/cartorio.py:78`, `app/ponto/services/cartorio.py:1530`, `app/ponto/services/cartorio.py:1568`, `app/ponto/services/cartorio.py:1603`.

- **(a) — `test_MORDE_ramo_normal_entrega_a_ata_deste_julgamento`.** F1C4-3-EMISSORES, pouso `836c57b7`, exige identidade entre a ata entregue ao supra e a ata em curso. A etapa de sem par da ATELA ficou entre a consulta e a publicação. `app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:134`, `app/docs/RELATO.md:16524`, `app/ponto/services/cartorio.py:1582`, `app/ponto/services/cartorio.py:1603`.
- **(b) no contrato — `test_v2_primeira_ata_antes_do_consumidor_e_duas_relavras`.** RAZAO-DA-SOBRA, pouso `c45e9d33a`, exige que o primeiro supra já veja a ata em curso com as razões e que duas relavras preservem o resultado. A mesma inversão quebra a primeira comparação. Se a regressão entrou no commit da ATELA ou na composição do merge está [nao verificado]. `app/ponto/tests/test_razao_sobra_lavra.py:45`, `app/ponto/tests/test_razao_sobra_lavra.py:58`, `app/ponto/tests/test_razao_sobra_lavra.py:63`, `app/docs/RELATO.md:575`, `app/ponto/services/cartorio.py:1568`, `app/ponto/services/cartorio.py:1603`.

**Cura mínima na origem.** Publicar `_ata_agora.ata` imediatamente após montá-la, antes de `classificar_dia`. Acrescentar `batida_sem_par` ao mesmo objeto após o protesto e conservar a ordem de carimbar antes de emitir ou repassar. `app/ponto/services/cartorio.py:1530`, `app/ponto/services/cartorio.py:1590`, `app/ponto/services/cartorio.py:2035`, `app/ponto/services/cartorio.py:2040`.

### 3. Um ERROR e dois FAIL — (b) no contrato da lavra final

- **`test_cartorio_lavra_ids_dos_chamados_que_protestaram`.** O teste do OS6 executa isoladamente o último bloco AST do laço e exige os PKs ordenados na ata enviada ao carimbo. O bloco agora começa lendo `_ata_agora`, montada antes do recorte. Reproduzi `NameError` nessa linha. O contrato dos acusadores é do OS6, com alteração registrada em `73a60ef96` e pouso `dc4b9867d`. A ordenação continua presente no caminho completo. `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `app/ponto/tests/test_os6_lastro_sem_banco.py:37`, `app/ponto/services/cartorio.py:2003`, `app/ponto/services/cartorio.py:2006`, `app/docs/RELATO.md:1053`, `app/docs/RELATO.md:21190`.
- **`test_MORDE_o_cartorio_dispensa_nos_tres_lugares_em_que_monta_a_ata`** e **`test_MORDE_os_tres_lugares_passam_o_dia`.** Ambos reproduziram `2 != 3`. As duas chamadas atuais passam `dia`. O terceiro ponto do contrato de AUSENCIA-ATA-DISPENSA / ATA-NAO-DISPENSA-JUSTIFICADA, `44e268a8`, era a montagem na lavra final. A cópia congelada da E4B mostra essa montagem. A cópia atual reaproveita a ata já dispensada no ramo normal. `app/ponto/tests/test_ausencia_ata_dispensa.py:47`, `app/ponto/tests/test_ausencia_ata_dispensa.py:79`, `app/ponto/services/cartorio.py:1327`, `app/ponto/services/cartorio.py:1531`, `app/ponto/services/cartorio.py:2003`, `app/chamados/tests/e4b_c12_base.json:24`, `app/docs/RELATO.md:11815`.

**Cura na origem.** Recompor o trecho final de `_julgar_colab_corpo` a partir do bloco de lavra do pai do main, preservando a dispensa com o `dia` da grade, os acusadores e a sequência `carimbar → emitir/repassar`. A ATELA depende dessa sequência para o C6 ler a célula gravada. O commit que suprimiu a terceira chamada e o encaixe mínimo que satisfaz os três selos com uma só ata estão [nao verificado]. O RELATO registra os mesmos dois selos de contagem vermelhos na raia BECO `c6d75ede8`, o que impede atribuir a supressão exclusivamente à ATELA pela lista do anexo. `app/ponto/services/cartorio.py:2002`, `app/ponto/services/cartorio.py:2029`, `app/ponto/services/cartorio.py:2039`, `app/docs/RELATO.md:677`, `app/docs/RELATO.md:681`.

### 4. Um FAIL — (c) provável, smoke Chromium

**`test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel`.** O teste verifica primeiro a gravação pelo Django e depois mede a recarga, os chips e o painel no Chromium. O helper usa interceptação assíncrona CDP. O RELATO registra falha intermitente nesse smoke com `Invalid InterceptionId.` e aponta a obra SMOKE-CHROMIUM-ENCERRA-0. A asserção que caiu nesta inteira e a repetição da mesma assinatura estão [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:175`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:93`, `app/docs/RELATO.md:683`, `app/docs/RELATO.md:686`.

## 06/12 14:42 · sessao 0cafc3e524a0 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a atribuição por rubrica da comp 10 no delta_c4 já gerado | onde: app/docs/RELATO.md:436,450–451  
leis lidas: L-085, L-092, L-097, L-099 e L-113 (app/docs/LEIS.md:115,117,122,125,155–156), DINHEIRO 1–2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39), GUARDA-10-B e GUARDA-10-LISTA-DP (app/docs/PROMPTS.md:2967,2970), RAMO2-LEI-A, CINCO item 1 e HERANCA-PELO-CINCO (app/docs/PROMPTS.md:3401,3462,3579).

### 1. Comp 10/2026 — DIFF do anexo raspado

**Zero comprovado no recorte para `horas_extras_100_feriado`: 0 linhas, 0 PKs, 0 h nas empresas 2, 3 e 4.** O mesmo vale para `horas_extras` e `horas_extras_100`. Conferi os dois lados dos blocos nas linhas 1–371, inclusive `372c522,527`, e as duas entradas da comp 10 para o PK 857 no bloco `930,1118c1247,1263`, posições 1247–1248 do lado `>`. O zero se refere à mudança entre os motores no recorte. As divergências de HE100-feriado de 15 PKs registradas no RELATO vieram da comparação entre o gravado e o motor atual. (delta_c4/delta.txt:1–372, delta_c4/script.py:57–75, app/docs/RELATO.md:463)

A tabela conta as linhas `<` e `>` do DIFF e os PKs distintos por rubrica. A soma é a variação de `hoje − gravado` do lado `>` menos a do lado `<`, no recorte. A única chave da comp 10 com os dois lados é empresa 2, PK 673, `inconsistencias`: o motor antes dava 2, o depois dá 0 e o gravado é 1. A contribuição dessa chave é **−2**. Somando somente as linhas `>` dessa rubrica na empresa 2, o resultado é **−181**. (delta_c4/delta.txt:178–186, delta_c4/script.py:57–75)

| Empresa | Rubrica | Linhas | PKs distintos | Soma | Fonte |
|---|---|---:|---:|---:|---|
| 2 | `horas_trabalhadas` | 98 | 98 | +67,34 h | delta_c4/delta.txt:2–280 |
| 2 | `inconsistencias` | 107 | 106 | −182 | delta_c4/delta.txt:3–279 |
| 2 | `horas_noturnas` | 9 | 9 | +6,76 h | delta_c4/delta.txt:59–236 |
| 2 | `turnos_abertos` | 17 | 17 | −34 | delta_c4/delta.txt:16–277 |
| 2 | `horas_extras_100_noturna` | 2 | 2 | +2,07 h | delta_c4/delta.txt:13,221 |
| 2 | `horas_reflexo_dsr` | 1 | 1 | −0,1838 h | delta_c4/delta.txt:60 |
| 2 | `horas_atraso` | 1 | 1 | +0,96 h | delta_c4/delta.txt:169 |
| 3 | `horas_trabalhadas` | 31 | 31 | +51,31 h | delta_c4/delta.txt:282–354 |
| 3 | `inconsistencias` | 29 | 29 | −52 | delta_c4/delta.txt:284–359 |
| 3 | `horas_noturnas` | 3 | 3 | +35,48 h | delta_c4/delta.txt:293,317,328 |
| 3 | `turnos_abertos` | 10 | 10 | −14 | delta_c4/delta.txt:295–355 |
| 4 | `horas_trabalhadas` | 6 | 6 | +3,87 h | delta_c4/delta.txt:360–372 |
| 4 | `inconsistencias` | 7 | 7 | −13 | delta_c4/delta.txt:360–372 |

- Empresa 2: **235 linhas, 155 PKs distintos**. Na HE100 noturna, PKs **200 e 865**. No reflexo DSR, PK **297**. No atraso, PK **634**. (delta_c4/delta.txt:1–280)
- Empresa 3: **73 linhas, 45 PKs distintos**. Em horas noturnas, PKs **81, 129 e 155**. (delta_c4/delta.txt:281–359)
- Empresa 4: **13 linhas, 7 PKs distintos**. Em horas trabalhadas, PKs **28, 29, 33, 37, 44 e 857**. Em inconsistências, os mesmos PKs mais o **27**. (delta_c4/delta.txt:360–372)

**DIFF próprio da obra na comp 10, considerando todas as rubricas: [nao verificado].** O anexo atribui o reflexo DSR do PK 297 a RAMO2-ESTRUTURA. O RELATO registra que o `delta_c4` mistura donos, e o código mostra que o bloqueio pode alterar também minutos trabalhados e noturnos. A ausência de HE100-feriado no recorte comprova o zero dessa rubrica. A atribuição das demais linhas ainda é necessária para registrar o zero da obra inteira. (r.md:17, app/docs/RELATO.md:436,450–451, app/ponto/motor_calculo_v2.py:1655–1663)

### 2. Exportação e aviso ao DP

**A comp 10 consta como paga à mão, sem TXT.** A `GUARDA_COMPETENCIA` tem apenas 09/2026, e a GUARDA-10-B registra a retirada da 10. Todas as linhas da 10 no recorte têm `exportada=0`, obtido pelo juiz `competencia_entregue`, que verifica a existência de TXT vigente por empresa e competência. O estado atual em produção está [nao verificado]. (app/ponto/services/fechamento.py:38–52, app/docs/PROMPTS.md:2967, delta_c4/delta.txt:1–372, delta_c4/script.py:34–39, app/folha/export.py:661–672,693–699)

**O aviso de exportada do DINHEIRO 2/L-092 não se aplica à comp 10.** Se a atribuição demonstrar impacto próprio, cabe a lista da GUARDA-10-B pela L-113. Os dois números a conciliar são **pago à mão** e **devido recalculado**, por PK e rubrica. O pago à mão está fora do sistema e seu valor está [nao verificado]. O formato aprovado para a lista usa o devido **antes e depois do recálculo**. O campo `gravado` do anexo vem do `FechamentoMensal` e não comprova pagamento. Com a atribuição pendente, o recorte não sustenta um aviso próprio desta obra. (app/docs/LEIS.md:125,155–156, .claude/skills/dinheiro-e-exportacao/SKILL.md:25–36, app/docs/PROMPTS.md:2967,2970, delta_c4/script.py:41–47,57–75, app/docs/RELATO.md:436,3355)

### 3. Comp 11/2026 — empresa 2, PK 174

**Confirmado no RELATO: HE100-feriado −62,675 min**, com D em 14/11, D+1 em 15/11 e `d_folga=0`. No DIFF textual, sai a linha `<` com `gravado=6.67` e `hoje=7.72`. Os valores exibidos em centésimos de hora dão uma redução aproximada de **63 min** de 7,72 h para 6,67 h. A precisão de **−62,675 min** vem do registro do `caso_c5`. (delta_c4/delta.txt:372–374, app/docs/RELATO.md:430,450)

_10962 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
