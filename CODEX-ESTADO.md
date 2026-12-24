# CODEX-ESTADO

> Ultima resposta processada: **24/12/2026 06:27** · publicado em **24/12/2026 06:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 24/12 06:27 · sessao 6084a1a50dc0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: medir com a lista de casos | onde: app/ponto/turnos.py:3041

```python
# Executar a partir de app/, com DJANGO_SETTINGS_MODULE da copia:
# python -B - --schema ESQUEMA_DA_COPIA --casos casos.json
#
# Sonda entregue sem execucao. Resultados e tempo: [nao verificado].
#
# Escopo conferido: CLAUDE.md:31-33,325-336;
# app/docs/CORTES.md:1112-1119,1232-1234,1484.
# Literal do aval fornecido em x_0; seu registro na copia [nao verificado].
#
# FOLGA: dois dias antes e um depois da janela de exibicao.
# Da menor data do caso menos quatro ate a maior mais tres.
# E a vizinhanca declarada pelo juiz em app/ponto/turnos.py:1848-1861.
# A copia atual julga o historico apuravel inteiro e depois
# recorta a resposta: app/ponto/turnos.py:3199-3246.
# A folga amplia os turnos apresentados pelo juiz.
#
# ESTAVEL compara, por PK de cada batida das datas solicitadas,
# dia_juiz e conjunto de dias_turno, contra a janela curta de x_2.
# Sem batidas nessas datas, a igualdade e vazia.
# Desempenho da carga historica nesta sonda [nao verificado].

import sys

sys.dont_write_bytecode = True

import argparse
import calendar
import datetime as dt
import json
import logging
import re
from collections import defaultdict
from contextlib import contextmanager
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, connections, transaction
from django.utils import timezone


NV = "[nao verificado]"
DIA = dt.timedelta(days=1)


def emitir(texto):
    print(texto, flush=True)


def col(cid):
    return f"col{cid:03d}"


def local(ts):
    return timezone.localtime(ts) if timezone.is_aware(ts) else ts


def instante(ts):
    return local(ts).isoformat(timespec="seconds") if ts is not None else "-"


def valor(v):
    if isinstance(v, dt.datetime):
        return instante(v)
    return str(v)


def linha(rotulo, **campos):
    return rotulo + " " + " ".join(
        f"{k}={valor(v)}" for k, v in campos.items()
    )


def datas_texto(datas):
    return ",".join(sorted(str(d) for d in set(datas) if d is not None)) or "-"


def data_iso(v):
    if not isinstance(v, str):
        return None
    if not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", v):
        return None
    a, m, d = map(int, v.split("-"))
    if not 1 <= a <= 9999 or not 1 <= m <= 12:
        return None
    if not 1 <= d <= calendar.monthrange(a, m)[1]:
        return None
    return dt.date(a, m, d)


def ler_casos(caminho):
    with open(caminho, encoding="utf-8") as arquivo:
        bruto = json.load(arquivo)

    if not isinstance(bruto, list) or len(bruto) > 400:
        raise ValueError("universo invalido")

    casos = []
    for i, item in enumerate(bruto):
        n = item["n"]
        pessoa = item["pessoa"]
        comp = item["comp"]
        datas = item["datas"]

        if type(n) is not int:
            raise ValueError("numero invalido")
        if not isinstance(pessoa, str) or not re.fullmatch(
            r"col[0-9]{3,}", pessoa
        ):
            raise ValueError("pessoa invalida")

        cid = int(pessoa[3:])
        if cid <= 0 or pessoa != col(cid):
            raise ValueError("identificador invalido")
        if not isinstance(comp, str) or not data_iso(comp + "-01"):
            raise ValueError("competencia invalida")
        if not isinstance(datas, list) or not datas:
            raise ValueError("datas ausentes")

        datas = [data_iso(d) for d in datas]
        if any(d is None for d in datas) or datas != sorted(datas):
            raise ValueError("datas invalidas")

        casos.append({
            "i": i,
            "n": n,
            "cid": cid,
            "comp": comp,
            "datas": datas,
            "ini": min(datas) - 2 * DIA,
            "fim": max(datas) + 2 * DIA,
        })

    return casos


def limites(ini, fim):
    return (
        timezone.make_aware(dt.datetime.combine(ini, dt.time.min)),
        timezone.make_aware(dt.datetime.combine(fim + DIA, dt.time.min)),
    )


@contextmanager
def foto_em_leitura(schema):
    # app/config/settings/saas.py:83-93
    # bin/sonda_leitura.sh:42
    if connection.vendor != "postgresql":
        raise RuntimeError("backend invalido")
    if not hasattr(connection, "set_schema"):
        raise RuntimeError("backend sem selecao de esquema")
    if not re.fullmatch(r"[a-zA-Z_][a-zA-Z_0-9]*", schema):
        raise ValueError("esquema invalido")

    connection.set_schema(schema)

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '90s'")
            cursor.execute("""
                SELECT current_user, session_user, current_schema(),
                       current_setting('transaction_read_only'),
                       statement_timestamp()
            """)
            usuario, sessao, esquema, leitura, foto = cursor.fetchone()

            if (usuario, sessao, esquema, leitura) != (
                "leitor", "leitor", schema, "on"
            ):
                raise RuntimeError("guarda de leitura recusou")

        try:
            yield foto
        finally:
            transaction.set_rollback(True)


def contagens():
    from escala.models import CelulaDia
    from ponto.models import Batida, FechamentoMensal

    return {
        "batida": Batida.objects.count(),
        "celula": CelulaDia.objects.count(),
        "fechamento": FechamentoMensal.objects.count(),
    }


def membros(t):
    # app/ponto/turnos.py:43
    # Mesma associacao por PK de x_2.
    return {
        b.pk for b in (*t.batidas, t.entrada, t.saida)
        if b is not None
    }


def linha_turno(t):
    ent = instante(t.entrada.timestamp) if t.entrada else "-"
    sai = instante(t.saida.timestamp) if t.saida else "-"
    return (
        f"T dia={t.data_turno} entrada={ent} "
        f"saida={sai} aberto={int(t.aberto)}"
    )


def carregar(cid, ini, fim):
    from colaboradores.models import Colaborador
    from ponto.turnos import batidas_apuraveis

    # Uma carga das batidas de exibicao por pessoa.
    c = Colaborador.objects.only(
        Colaborador._meta.pk.name
    ).get(pk=cid)

    lo, hi = limites(ini, fim)

    bs = list(
        batidas_apuraveis(c, lo)
        .filter(timestamp__lt=hi)
        .order_by("timestamp", "pk")
    )

    # Cache das respostas por janela exata, dentro da mesma foto.
    return c, bs, {}


def consultar_juiz(c, ini, fim, cache):
    from ponto.turnos import dia_das_batidas, turnos_do_colab

    chave = (ini, fim)

    if chave not in cache:
        # As duas portas reais, chamadas como em x_2.
        # app/ponto/turnos.py:1864,3041
        turnos = turnos_do_colab(c, ini, fim)
        dias = dia_das_batidas(c, ini, fim)

        reclamantes = defaultdict(set)

        for t in turnos:
            for pk in membros(t):
                reclamantes[pk].add(t.data_turno)

        cache[chave] = (turnos, dias, reclamantes)

    return cache[chave]


def resposta(pk, consulta):
    _, dias, reclamantes = consulta
    return dias.get(pk), frozenset(reclamantes.get(pk, ()))


def apurar_casos(caso, carga):
    from ponto.turnos import janela_com_pad

    c, bs, cache = carga
    ini, fim = caso["ini"], caso["fim"]

    # Janela de consulta ampliada pela vizinhanca canonica.
    # app/ponto/turnos.py:1848-1861
    ini_juiz, fim_juiz = janela_com_pad(ini, fim)

    larga = consultar_juiz(c, ini_juiz, fim_juiz, cache)
    juiz, dias, reclamantes = larga

    bs_caso = [
        b for b in bs
        if ini <= local(b.timestamp).date() <= fim
    ]

    out = [
        f"CASO {caso['n']} {col(c.pk)} {caso['comp']} "
        f"datas={datas_texto(caso['datas'])}",
        linha("JANELA", inicio=ini, fim=fim),
    ]

    for b in bs_caso:
        tipo = b.tipo if b.tipo in {"E", "S", "D"} else "outro"

        out.append(
            f"B {local(b.timestamp):%d/%m %H:%M:%S} "
            f"tipo={tipo} "
            f"dia_juiz={dias.get(b.pk, '-')} "
            f"dias_turno={datas_texto(reclamantes.get(b.pk, ()))}"
        )

    # Exibicao restrita aos dias de turno da janela do caso.
    # As bordas continuam com os instantes devolvidos pelo juiz.
    # app/ponto/turnos.py:1864-1867,3242
    out.extend(
        linha_turno(t)
        for t in juiz
        if ini <= t.data_turno <= fim
    )

    por_data = defaultdict(list)
    for b in bs_caso:
        por_data[local(b.timestamp).date()].append(b)

    estavel = True

    for d in sorted(set(caso["datas"])):
        # Janela curta literal de x_2 para esta data.
        curta = consultar_juiz(c, d - 2 * DIA, d + DIA, cache)

        for b in por_data.get(d, ()):
            if resposta(b.pk, larga) != resposta(b.pk, curta):
                estavel = False

    out.append("ESTAVEL " + ("sim" if estavel else "nao"))
    return out


[nome] = """
CASO.n entrada --casos [nao verificado]
CASO.pessoa app/colaboradores/models.py:283
CASO.comp entrada --casos [nao verificado]
CASO.datas entrada --casos [nao verificado]
JANELA entrada --casos [nao verificado]
B.universo app/ponto/turnos.py:2997-3030
B.timestamp app/ponto/models.py:28
B.tipo app/ponto/models.py:29
B.dia_juiz app/ponto/turnos.py:3041-3066,3119-3127
B.dias_turno app/ponto/turnos.py:43,1864-1885
T.dia app/ponto/turnos.py:43
T.entrada app/ponto/turnos.py:43; app/ponto/models.py:28
T.saida app/ponto/turnos.py:43; app/ponto/models.py:28
T.aberto app/ponto/turnos.py:43
FOLGA app/ponto/turnos.py:1848-1861
HISTORICO app/ponto/turnos.py:3154-3246
ESTAVEL app/ponto/turnos.py:1864,3041; comparacao por PK
ESTAVEL.janela_curta x_2 fornecido [nao verificado]
FOTO_CONSULTA_LOCAL app/config/settings/base.py:94
LINHAS_ANTES.batida app/ponto/models.py:12
LINHAS_ANTES.celula app/escala/models.py:1793
LINHAS_ANTES.fechamento app/ponto/models.py:403
LINHAS_DEPOIS.batida app/ponto/models.py:12
LINHAS_DEPOIS.celula app/escala/models.py:1793
LINHAS_DEPOIS.fechamento app/ponto/models.py:403
ERRO classe Python da excecao por caso [nao verificado]
SEM_FICHA casos sem conclusao nesta execucao [nao verificado]
CONCLUIU contagem da entrada e dos erros [nao verificado]
"""


def medir(args, casos, estado):
    import django

    estado["etapa"] = "guarda_configuracao"

    if settings.DATABASES["default"]["USER"] != "leitor":
        raise RuntimeError("usuario recusado")

    # Guarda reaproveitada de x_1.
    # app/config/settings/saas.py:138,162
    settings.LOGGING_CONFIG = None
    settings.CACHES = {
        alias: {
            "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
            "LOCATION": alias,
        }
        for alias in settings.CACHES
    }

    logging.disable(logging.CRITICAL)
    django.setup()
    timezone.activate(ZoneInfo(settings.TIME_ZONE))
    connections.close_all()

    grupos = defaultdict(list)
    for caso in casos:
        grupos[caso["cid"]].append(caso)

    estado["etapa"] = "guarda_transacao"
    blocos = {}

    with foto_em_leitura(args.schema) as foto:
        emitir(linha("FOTO_CONSULTA_LOCAL", instante=foto))

        estado["etapa"] = "contagens_antes"
        antes = contagens()
        emitir(linha("LINHAS_ANTES", **antes))

        try:
            estado["etapa"] = "casos"

            for cid, grupo in grupos.items():
                ini = min(c["ini"] for c in grupo)
                fim = max(c["fim"] for c in grupo)
                carga = None

                for caso in grupo:
                    try:
                        with transaction.atomic():
                            if carga is None:
                                carga = carregar(cid, ini, fim)

                            bloco = apurar_casos(caso, carga)

                        blocos[caso["i"]] = bloco

                    except Exception as erro:
                        emitir(
                            f"ERRO caso={caso['n']} {col(cid)} "
                            f"classe={type(erro).__name__} {NV}"
                        )

            # Preserva a ordem da entrada, inclusive numeros repetidos.
            for caso in casos:
                bloco = blocos.get(caso["i"])
                if bloco is not None:
                    for texto in bloco:
                        emitir(texto)
                    estado["concluidos"].add(caso["i"])

        finally:
            estado["etapa"] = "contagens_depois"
            depois = contagens()
            emitir(linha("LINHAS_DEPOIS", **depois))

        estado["etapa"] = "rollback"

    return (
        antes == depois
        and len(estado["concluidos"]) == len(casos)
    )


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--schema", required=True)
    parser.add_argument("--casos", required=True)

    casos = []
    estado = {"concluidos": set(), "etapa": "entrada"}
    ok = False

    sys.excepthook = lambda *_: None

    try:
        args = parser.parse_args()
        casos = ler_casos(args.casos)
        ok = medir(args, casos, estado)

    finally:
        connections.close_all()

        for fonte in [nome].strip().splitlines():
            emitir("FONTE " + fonte)

        faltantes = [
            c for c in casos if c["i"] not in estado["concluidos"]
        ]

        emitir("SEM_FICHA " + (
            " ".join(
                f"{c['n']}:{col(c['cid'])}" for c in faltantes
            ) or "-"
        ))

        if not ok:
            emitir(f"INCOMPLETA etapa={estado['etapa']} {NV}")

        emitir(f"CONCLUIU universo={len(casos)} erros={len(faltantes)}")

    raise SystemExit(0 if ok else 1)
```

## 24/12 06:13 · sessao 1d7aaa314720 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: colher as fichas em leitura | onde: app/escala/models.py:1793

```python
# Executar a partir de app/, com DJANGO_SETTINGS_MODULE da copia:
# python -B - --schema ESQUEMA_DA_COPIA --casos casos.json
#
# Sonda nao executada. Dados e comportamento em execucao: [nao verificado].
# Guarda: x_1_sonda_a2.py.txt e bin/sonda_leitura.sh:42.
# Proximidade da admissao/desligamento: mais dois dias de cada lado da janela.
# Os vinculos sao apresentados pelas vigencias gravadas e pela FK da celula.
# Nenhum desempate entre vinculos e efetuado.
# CLAUDE.md:31; app/docs/CORTES.md:1484; x_0_aval.txt.

import sys
sys.dont_write_bytecode = True

import argparse
import calendar
import datetime as dt
import json
import logging
import re
import unicodedata
from collections import defaultdict
from contextlib import contextmanager
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, connections, transaction
from django.db.models import Q
from django.utils import timezone


NV = "[nao verificado]"
DIA = dt.timedelta(days=1)
CHAVES_MARCOS = ("hi", "hii", "hfi", "hii2", "hfi2", "hf")


def emitir(texto):
    print(texto, flush=True)


def col(cid):
    return f"col{cid:03d}"


def valor(v):
    if v is None:
        return "nulo"
    if isinstance(v, bool):
        return "sim" if v else "nao"
    if isinstance(v, dt.datetime):
        if timezone.is_aware(v):
            v = timezone.localtime(v)
        return v.isoformat(timespec="seconds")
    if isinstance(v, dt.time):
        return v.isoformat(timespec="seconds")
    if isinstance(v, dt.date):
        return v.isoformat()
    if v == "":
        return "vazio"
    return str(v)


def linha(rotulo, **campos):
    return rotulo + " " + " ".join(
        f"{k}={valor(v)}" for k, v in campos.items()
    )


def codigo(modelo, campo, v):
    if v is None or v == "":
        return v
    permitidos = dict(modelo._meta.get_field(campo).flatchoices)
    return v if v in permitidos else NV


def data_iso(v):
    if not isinstance(v, str):
        return None
    if not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", v):
        return None
    a, m, d = map(int, v.split("-"))
    if not 1 <= a <= 9999 or not 1 <= m <= 12:
        return None
    if not 1 <= d <= calendar.monthrange(a, m)[1]:
        return None
    return dt.date(a, m, d)


def marco(v):
    if v is None:
        return None
    if not isinstance(v, str):
        return NV
    if not re.fullmatch(
        r"(?:[01][0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?", v
    ):
        return NV
    return dt.time.fromisoformat(v)


def dia_local(v):
    if v is None:
        return None
    return timezone.localtime(v).date() if timezone.is_aware(v) else v.date()


def dentro(d, ini, fim):
    return d is not None and ini <= d <= fim


def intercepta(inicio, termino, ini, fim):
    return inicio is not None and inicio <= fim and (
        termino is None or termino >= ini
    )


def limites(ini, fim):
    return (
        timezone.make_aware(dt.datetime.combine(ini, dt.time.min)),
        timezone.make_aware(dt.datetime.combine(fim + DIA, dt.time.min)),
    )


def datas_texto(datas):
    return ",".join(str(d) for d in sorted(set(datas))) or "-"


def norm(s):
    s = unicodedata.normalize("NFKD", (s or "").strip())
    return "".join(c for c in s if not unicodedata.combining(c)).lower()


def ler_casos(caminho):
    with open(caminho, encoding="utf-8") as arquivo:
        bruto = json.load(arquivo)

    if not isinstance(bruto, list) or len(bruto) > 400:
        raise ValueError("universo invalido")

    casos = []
    for i, item in enumerate(bruto):
        n = item["n"]
        pessoa = item["pessoa"]
        comp = item["comp"]
        datas = item["datas"]

        if type(n) is not int:
            raise ValueError("numero invalido")
        if not isinstance(pessoa, str) or not re.fullmatch(r"col[0-9]{3,}", pessoa):
            raise ValueError("pessoa invalida")
        cid = int(pessoa[3:])
        if cid <= 0 or pessoa != col(cid):
            raise ValueError("identificador invalido")
        if not isinstance(comp, str) or not data_iso(comp + "-01"):
            raise ValueError("competencia invalida")
        if not isinstance(datas, list) or not datas:
            raise ValueError("datas ausentes")

        datas = [data_iso(d) for d in datas]
        if any(d is None for d in datas) or datas != sorted(datas):
            raise ValueError("datas invalidas")

        casos.append({
            "i": i, "n": n, "cid": cid, "comp": comp, "datas": datas,
            "ini": min(datas) - 2 * DIA,
            "fim": max(datas) + 2 * DIA,
        })
    return casos


@contextmanager
def foto_em_leitura(schema):
    # app/config/settings/saas.py:83-93; bin/sonda_leitura.sh:42.
    if connection.vendor != "postgresql":
        raise RuntimeError("backend invalido")
    if not hasattr(connection, "set_schema"):
        raise RuntimeError("backend sem selecao de esquema")
    if not re.fullmatch(r"[a-zA-Z_][a-zA-Z_0-9]*", schema):
        raise ValueError("esquema invalido")

    connection.set_schema(schema)

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '90s'")
            cursor.execute("""
                SELECT current_user, session_user, current_schema(),
                       current_setting('transaction_read_only'),
                       statement_timestamp()
            """)
            usuario, sessao, esquema, leitura, foto = cursor.fetchone()

            if (usuario, sessao, esquema, leitura) != (
                "leitor", "leitor", schema, "on"
            ):
                raise RuntimeError("guarda de leitura recusou")

        try:
            yield foto
        finally:
            transaction.set_rollback(True)


def contagens():
    from escala.models import CelulaDia
    from ponto.models import Batida, FechamentoMensal

    return {
        "batida": Batida.objects.count(),
        "celula": CelulaDia.objects.count(),
        "fechamento": FechamentoMensal.objects.count(),
    }


def carregar(cid, ini, fim):
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia, EscalaColaborador, FolgaDia
    from ponto.models import Batida, Ausencia, Justificativa
    from ferias.models import AgendamentoFerias, SolicitacaoFerias, Afastamento
    from chamados.models import (
        ChamadoColaborador, PerguntaDisputa, RegularizacaoItemBatida,
    )

    lo, hi = limites(ini, fim)

    colaborador = Colaborador.objects.values(
        "data_admissao", "data_demissao", "empresa__regime_trabalhista",
    ).get(pk=cid)

    batidas = list(Batida.objects.filter(
        colaborador_id=cid, timestamp__gte=lo, timestamp__lt=hi,
    ).order_by("timestamp", "pk").values(
        "pk", "timestamp", "tipo", "origem", "canal", "is_intervalo",
        "aprovada", "retratada_em", "criado_em",
    ))

    celulas = list(CelulaDia.objects.filter(
        colaborador_id=cid, data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "data", "trabalha", "origem", "dna", "escala_geradora_id",
        "regenerada_em", "regeneracoes",
    ))

    geradoras = {
        c["escala_geradora_id"] for c in celulas
        if c["escala_geradora_id"] is not None
    }

    # Inclui geradoras nomeadas mesmo quando sua vigencia gravada
    # nao intercepta a janela.
    vinculos = list(EscalaColaborador.objects.filter(
        Q(colaborador_id=cid) | Q(pk__in=geradoras)
    ).order_by("data_inicio", "pk").values(
        "pk", "colaborador_id", "data_inicio", "data_fim", "ativa",
        "tipo_escala__tipo_ciclo", "tipo_escala__tipo_base",
        "trabalha_em_feriado",
        "posto__municipio__uf", "posto__municipio__nome",
    ))

    folgas = list(FolgaDia.objects.filter(
        escala_colaborador_id__in=[v["pk"] for v in vinculos],
        data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "escala_colaborador_id", "data", "tipo",
    ))

    ausencias = list(Ausencia.objects.filter(
        colaborador_id=cid, data__lte=fim,
    ).filter(
        Q(data_fim__gte=ini) | Q(data_fim__isnull=True)
    ).order_by("data", "pk").values(
        "tipo", "data", "data_fim", "status", "hora_ini", "hora_fim",
        "chamado_origem_id",
    ))

    ferias = list(AgendamentoFerias.objects.filter(
        periodo_aquisitivo__colaborador_id=cid,
        data_inicio__lte=fim, data_fim__gte=ini,
    ).order_by("data_inicio", "pk").values(
        "data_inicio", "data_fim", "status",
    ))

    solicitacoes = list(SolicitacaoFerias.objects.filter(
        colaborador_id=cid,
        data_inicio_desejada__lte=fim, data_fim_desejada__gte=ini,
    ).order_by("data_inicio_desejada", "pk").values(
        "data_inicio_desejada", "data_fim_desejada", "status",
    ))

    afastamentos = list(Afastamento.objects.filter(
        colaborador_id=cid, data_inicio__lte=fim,
    ).filter(
        Q(data_retorno_real__gte=ini) | Q(data_retorno_real__isnull=True)
    ).order_by("data_inicio", "pk").values(
        "motivo", "data_inicio", "data_retorno_real",
        "data_retorno_estimada",
    ))

    justificativas = list(Justificativa.objects.filter(
        colaborador_id=cid,
    ).order_by("data_turno", "pk").values(
        "pk", "tipo", "status", "data_turno", "chamado_origem_id",
        "batida_entrada__timestamp", "batida_gerada__timestamp",
        "saida_informada",
    ))

    chamados = list(ChamadoColaborador.objects.filter(
        colaborador_id=cid,
    ).order_by("criado_em", "pk").values(
        "pk", "modulo_origem", "status_local", "contexto_json",
        "celula__data", "criado_em",
        "justificativa_relacionada__status",
        "justificativa_relacionada__data_turno",
    ))

    perguntas = list(PerguntaDisputa.objects.filter(
        colaborador_id=cid,
    ).order_by("pk").values(
        "disputa__chamado_id", "chamado_destino_id", "data_evento",
        "celula__data", "batida_origem__timestamp",
    ))

    regularizacoes = list(RegularizacaoItemBatida.objects.filter(
        regularizacao__colaborador_id=cid,
        data__range=(ini, fim),
    ).order_by("data", "pk").values(
        "regularizacao__chamado_id", "data",
    ))

    return {
        "colaborador": colaborador,
        "batidas": batidas,
        "celulas": celulas,
        "vinculos": vinculos,
        "folgas": folgas,
        "ausencias": ausencias,
        "ferias": ferias,
        "solicitacoes": solicitacoes,
        "afastamentos": afastamentos,
        "justificativas": justificativas,
        "chamados": chamados,
        "perguntas": perguntas,
        "regularizacoes": regularizacoes,
    }


def ausencia_toca(a, ini, fim, tipos):
    if a["data_fim"] is not None:
        return intercepta(a["data"], a["data_fim"], ini, fim)

    # TipoAusencia.fim: app/ponto/models.py:606.
    # Data final desconhecida permanece desconhecida.
    if tipos.get(a["tipo"]) == "dia_unico":
        return dentro(a["data"], ini, fim)

    return a["data"] <= fim


def ficha_chamados(carga, ini, fim, ausencias):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.modulos import MOTIVOS, MOTIVOS_APOSENTADOS
    from ponto.models import Justificativa

    catalogo = {**MOTIVOS_APOSENTADOS, **MOTIVOS}
    alvos = defaultdict(set)
    aprovacoes = defaultdict(set)
    ligados = set()
    batidas = {b["pk"]: b["timestamp"] for b in carga["batidas"]}
    saida = []

    def acrescentar(ch, fonte, data):
        if ch is not None and data is not None:
            alvos[ch].add((fonte, data))
            if dentro(data, ini, fim):
                ligados.add(ch)

    for a in ausencias:
        ch = a["chamado_origem_id"]
        if ch is not None:
            ligados.add(ch)
            acrescentar(ch, "ausencia_inicio", a["data"])
            acrescentar(ch, "ausencia_fim", a["data_fim"])

    for j in carga["justificativas"]:
        ch = j["chamado_origem_id"]
        data = j["data_turno"]
        aprovado = j["status"] == "aprovada"

        acrescentar(ch, "justificativa_origem", data)
        if ch is not None:
            aprovacoes[ch].add(aprovado)

        toca = dentro(data, ini, fim) or any(
            dentro(dia_local(j[campo]), ini, fim)
            for campo in (
                "batida_entrada__timestamp",
                "batida_gerada__timestamp",
                "saida_informada",
            )
        )
        if toca:
            if ch is not None:
                ligados.add(ch)
            saida.append(linha(
                "JUSTIFICATIVA",
                tipo=codigo(Justificativa, "tipo", j["tipo"]),
                situacao=codigo(Justificativa, "status", j["status"]),
                data_alvo=data,
                aprovada=aprovado,
            ))

    for p in carga["perguntas"]:
        for ch in {p["disputa__chamado_id"], p["chamado_destino_id"]}:
            acrescentar(ch, "pergunta_data_evento", p["data_evento"])
            acrescentar(ch, "pergunta_celula", p["celula__data"])
            acrescentar(
                ch, "pergunta_batida",
                dia_local(p["batida_origem__timestamp"]),
            )

    for r in carga["regularizacoes"]:
        acrescentar(
            r["regularizacao__chamado_id"], "regularizacao_data", r["data"]
        )

    sem_alvo = 0

    for ch in carga["chamados"]:
        pk = ch["pk"]
        modulo = ch["modulo_origem"]
        ctx = ch["contexto_json"]
        ctx = ctx if isinstance(ctx, dict) else {}

        acrescentar(pk, "celula", ch["celula__data"])
        acrescentar(
            pk, "justificativa_relacionada",
            ch["justificativa_relacionada__data_turno"],
        )

        status_just = ch["justificativa_relacionada__status"]
        if status_just is not None:
            aprovacoes[pk].add(status_just == "aprovada")

        # Somente campos de data estruturados.
        chave = catalogo.get(modulo, {}).get("chave_data")
        chaves = {
            "data", "data_turno", "data_inicio", "data_fim",
            "data_demissao", "data_exemplo",
        }
        if chave:
            chaves.add(chave)

        for k in chaves:
            acrescentar(pk, "contexto." + k, data_iso(ctx.get(k)))

        inicio = data_iso(ctx.get("data_inicio"))
        termino = data_iso(ctx.get("data_fim"))
        if inicio is not None and termino is not None:
            if intercepta(inicio, termino, ini, fim):
                ligados.add(pk)

        # Identificador interno usado exclusivamente para associacao.
        bid = ctx.get("batida_id")
        if isinstance(bid, str) and re.fullmatch(r"[0-9]+", bid):
            bid = int(bid)
        if type(bid) is int and bid in batidas:
            acrescentar(pk, "batida_referenciada", dia_local(batidas[bid]))

        if not alvos[pk]:
            sem_alvo += 1
            # Chamado sem alvo conhecido, mas criado dentro da janela.
            if dentro(dia_local(ch["criado_em"]), ini, fim):
                ligados.add(pk)

        if pk not in ligados:
            continue

        alvo = ",".join(
            f"{fonte}/{data}" for fonte, data in sorted(alvos[pk])
        ) or NV
        aprovado = ",".join(
            valor(a) for a in sorted(aprovacoes[pk])
        ) or NV

        saida.append(linha(
            "CHAMADO",
            tipo=modulo if modulo in catalogo else NV,
            situacao=codigo(
                ChamadoColaborador, "status_local", ch["status_local"]
            ),
            data_alvo=alvo,
            aprovada_justificativa=aprovado,
            criado_em=ch["criado_em"],
        ))

    saida.append(linha(
        "CHAMADOS_SEM_ALVO_IDENTIFICADO",
        quantidade=sem_alvo,
        alcance_na_janela=NV,
    ))
    return saida


def ficha(caso, carga, feriados, tipos):
    from colaboradores.models import Empresa
    from escala.models import CelulaDia, TipoEscala, FolgaDia
    from ponto.models import Batida, Ausencia
    from ferias.models import AgendamentoFerias, SolicitacaoFerias, Afastamento
    from core.models import Feriado

    ini, fim = caso["ini"], caso["fim"]
    cid = caso["cid"]

    out = [
        f"CASO {caso['n']} {col(cid)} {caso['comp']} "
        f"datas={datas_texto(caso['datas'])}",
        linha("JANELA", inicio=ini, fim=fim),
    ]

    for b in carga["batidas"]:
        if dentro(dia_local(b["timestamp"]), ini, fim):
            out.append(linha(
                "BATIDA",
                timestamp=b["timestamp"],
                tipo_gravado=codigo(Batida, "tipo", b["tipo"]),
                origem=codigo(Batida, "origem", b["origem"]),
                canal=codigo(Batida, "canal", b["canal"]),
                intervalo_gravado=b["is_intervalo"],
                aprovada=b["aprovada"],
                retratada=b["retratada_em"] is not None,
                retratada_em=b["retratada_em"],
                criado_em=b["criado_em"],
            ))

    celulas = {
        c["data"]: c for c in carga["celulas"]
        if dentro(c["data"], ini, fim)
    }
    geradoras = defaultdict(list)
    for data, c in celulas.items():
        if c["escala_geradora_id"] is not None:
            geradoras[c["escala_geradora_id"]].append(data)

    vinculos = [
        v for v in carga["vinculos"]
        if v["pk"] in geradoras or (
            v["colaborador_id"] == cid and
            intercepta(v["data_inicio"], v["data_fim"], ini, fim)
        )
    ]
    # Referencias locais da ficha. Nenhuma PK de vinculo e emitida.
    refs = {v["pk"]: f"V{i}" for i, v in enumerate(vinculos, 1)}

    d = ini
    while d <= fim:
        c = celulas.get(d)
        if c is None:
            out.append(f"CELULA dia={d} sem celula")
        else:
            dna = c["dna"] if isinstance(c["dna"], dict) else {}
            marcos = dna.get("marcos")
            campo_marcos = {}

            if isinstance(marcos, dict):
                campo_marcos = {k: marco(marcos.get(k)) for k in CHAVES_MARCOS}

            out.append(linha(
                "CELULA",
                dia=d,
                trabalha=c["trabalha"],
                origem=codigo(CelulaDia, "origem", c["origem"]),
                regenerada=bool(c["regenerada_em"] or c["regeneracoes"]),
                regenerada_em=c["regenerada_em"],
                regeneracoes=c["regeneracoes"],
                geradora=refs.get(c["escala_geradora_id"], NV)
                if c["escala_geradora_id"] is not None else None,
                dna_tipo_ciclo=codigo(
                    TipoEscala, "tipo_ciclo", dna.get("tipo_ciclo")
                ),
                marcos_gravados=isinstance(marcos, dict),
                **campo_marcos,
            ))
        d += DIA

    c = carga["colaborador"]
    out.append(linha(
        "CADASTRO",
        regime=codigo(
            Empresa, "regime_trabalhista", c["empresa__regime_trabalhista"]
        ),
    ))

    if not vinculos:
        out.append("VINCULO sem linha na janela")

    for v in vinculos:
        out.append(linha(
            "VINCULO",
            ref=refs[v["pk"]],
            mesma_pessoa=v["colaborador_id"] == cid,
            inicio=v["data_inicio"],
            fim=v["data_fim"],
            ativa=v["ativa"],
            tipo_ciclo=codigo(
                TipoEscala, "tipo_ciclo", v["tipo_escala__tipo_ciclo"]
            ),
            tipo_base=codigo(
                TipoEscala, "tipo_base", v["tipo_escala__tipo_base"]
            ),
            trabalha_em_feriado=v["trabalha_em_feriado"],
            geradora_em=datas_texto(geradoras[v["pk"]]),
            municipio_cadastrado=bool(v["posto__municipio__nome"]),
        ))

    for campo in ("data_admissao", "data_demissao"):
        data = c[campo]
        if data is None or dentro(data, ini -

[truncado em 20000 de 33411 caracteres]

## 24/12 05:44 · sessao 08b03482640c · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: acrescentar a contraprova do col428 sem aprovação na fila | onde: app/ponto/tests/test_v3_justificativa_ate_previsto.py:114

1. **O bloqueio de S2 sumiu.** O arquivo está ausente da árvore candidata. Os hashes dos três arquivos conferem com os de x_1. Na leitura, não sobrou import, criador, nome ou frase exclusiva de S2. Os quatro auxiliares compartilhados continuam em uso nos casos mantidos. `x_1_diff.patch:3`, `:131`, `:247` · `x_2_laudo_anterior.md:3` · `app/ponto/tests/test_v3_pausa_l084.py:25`, `:90` · `app/ponto/tests/test_v3_par_nao_adjacente.py:18`, `:45` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:19`, `:60`

2. **A mensagem fecha o item 1 da fila.** Ela descreve os quatro casos nos três arquivos de teste, a retirada de S2 pela fronteira da competência 10 e os três pinos. No col789, distingue os **440 min do mensal gravado**, os **0 min do dia gravado** e os **0 min do mensal recalculado na montagem**. Também limita MA, MB e MC ao col1023 e seus controles, conforme a medição relatada no laudo anterior. `x_4_mensagem_do_commit.txt:1`, `:3`, `:6`, `:12` · `x_3_dados_reais.md:67`, `:68` · `x_2_laudo_anterior.md:29`, `:33` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:109` · `app/ponto/services/fechamento.py:1532` · `app/folha/export.py:385`

3. **A contraprova do col428 segue em fila.** O caso usa a aprovação persistida da foto e passa pelo fechamento real. A lacuna é que os 71 min também poderiam passar com uma implementação que abonasse qualquer déficit. Repetir a montagem com as mesmas batidas, sem aprovação e com abono esperado de zero, distinguiria esse comportamento. A lacuna de cobertura não demonstra regressão nem descumprimento da entrega obrigatória pelo PRINCÍPIO. `x_3_dados_reais.md:80` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:34`, `:52`, `:84`, `:114`, `:120` · `app/ponto/services/fechamento.py:913` · `app/docs/CORTES.md:693` · `CLAUDE.md:166`, `:169`, `:174`

Comparação direta com os commits `5df75c50c` e `d82a1d0a9`, reexecução dos mutantes, suíte inteira e recálculo do mês real completo do col789: [nao verificado].

## 24/12 05:41 · sessao bcd94eeddfb5 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: alinhar S2 à fronteira de produção ou retirar o caso do lote | onde: app/ponto/tests/test_v3_intra_dia_misto.py:58

**Bloqueio — S2 exercita uma chamada que o fechamento da competência 10 não faz.** O teste entra depois da classificação, como declara, mas monta `ResultadoMes` e passa `particao_ft=([folga], [], [])`. Na competência 10, o fechamento chama o calculador com `particao_ft=None` e `feriado_classificado=False`. A partição só chega a essa porta a partir da competência 11. Com o vínculo e a célula da fixture, os dois períodos atribuídos a 06/10 consultariam o mesmo `trabalha=True` e seriam classificados como normais. A existência de um dia misto real com outro cadastro está [nao verificado]. O contraexemplo ao teste é uma correção que faça a competência 10 pagar os 60/100 pela chamada que ela usa em produção e deixe o pino vermelho. É uma entrega obrigatória de fronteira, nos termos do PRINCÍPIO. `app/ponto/tests/test_v3_intra_dia_misto.py:30`, `:50`, `:58` · `app/ponto/services/fechamento.py:753`, `:1528` · `app/folha/export.py:385` · `app/ponto/motor_calculo_v2.py:2864`, `:2887` · `app/escala/models.py:1234` · `CLAUDE.md:166`

### Contas pela regra

| Caso | Conta refeita | Resultado de hoje |
|---|---|---|
| **S2**, 06/10 | Na composição declarada, a pausa normal integral suprime `60 − 60 = 0`. A pausa de 20 suprime `60 − 20 = 40`, acima da tolerância de 10. Na parcela de folga trabalhada de 15h a 22h, os 60 min sem gozo indenizam. Totais **60** e **100**. `app/docs/LEIS.md:80` · `app/docs/PROMPTS.md:299` · `app/ponto/tests/test_v3_intra_dia_misto.py:35` | Pinos em 60 e 100, gêmeos em **0** na chamada sintética. `app/ponto/tests/test_v3_intra_dia_misto.py:66` · `x_6_recorte.txt:9` |
| **col1023**, 06/11 | De 10:00:07.385 a 18:20:57.797 são **500 min inteiros**. As distâncias a 14:40 e 23:00 são aproximadamente **279 min 53 s** e **279 min 2 s**. As duas superam 180 min, então o desconto cadastral é **zero** pelo aval nominal. No controle, 14:40–23:00 dá `500 − 60 = 440`, com um desconto. `x_2_dados_reais.md:8`, `:12` · `app/docs/LEIS.md:118`, `:82` · `app/docs/PROMPTS.md:3996` · `app/ponto/tests/test_v3_pausa_l084.py:125`, `:136` | Verde no recorte, janela ligada e desligada. A asserção é sobre `horas_trabalhadas` do `DiaPago`. A foto traz 500,84 nessa rubrica, **480** na ata e **440** em `DiaPago.minutos_realizados`. `x_6_recorte.txt:2` · `x_2_dados_reais.md:13`, `:16` · `app/ponto/tests/test_v3_pausa_l084.py:128` |
| **col211**, 03/09 | Na escala 15h–03h, a marca 21:01 gravada como `E` cumpre o papel de ida à pausa. A volta é 22:00. Com as bordas reduzidas ao minuto, 14:51–21:01 dá **370** e 22:00–02:50 dá **290**, ambos no dia de início. Total **660 realizados na ata**. Sobram 20:00 e 21:02. `x_2_dados_reais.md:23`, `:35`, `:36` · `app/docs/LEIS.md:119`, `:121` · `app/docs/BACKLOG.md:1378` · `app/ponto/turnos.py:588`, `:739` | Pino em **660**, gêmeo em **599**. A ida às 20:00 deixa `309 + 290 = 599`. `app/ponto/tests/test_v3_par_nao_adjacente.py:98` · `app/escala/utils.py:478` · `x_6_recorte.txt:13` |
| **col789**, 11/10 | `10:00–18:20 − 60 = 440` previstos. A única entrada, às 11:00, fica sem saída. Com **0** realizado e justificativa aprovada, cabe `max(0, 440 − 0) = 440` de abono diário. Na fixture, a soma diária e o mensal devem dar os mesmos **440**. `x_2_dados_reais.md:56`, `:63`, `:65` · `app/docs/CORTES.md:693` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:103` | Pino em **440**, gêmeo em **0** no dia, na soma dos dias e no mensal recalculado da fixture. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:105` · `x_6_recorte.txt:17` |
| **col428**, 25/09 | `07:00–19:00 − 60 = 660` previstos. Pelos minutos da ata, `08:11–12:00 = 229` e `13:00–19:00 = 360`. São **589** realizados. A justificativa aprovada cobre `660 − 589 = 71`, e `589 + 71 = 660`. `x_2_dados_reais.md:73`, `:79`, `:81` · `app/docs/CORTES.md:693` · `app/ponto/turnos.py:588`, `:739` | Pino em **71**, gêmeo em **0**. O teste cobra abono e o total do dia. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114` · `x_6_recorte.txt:15` |

Os gabaritos normativos acima saem da L-110 aplicada às batidas e ao cadastro. Os **0** e **599** caracterizam a execução atual. `app/docs/LEIS.md:138` · `app/ponto/tests/test_o280_bateria_da_lei.py:50` · `x_6_recorte.txt:8`

### Motivos dos laudos anteriores e portas

- **S2.** A competência 09 fora da vigência foi corrigida para 06/10, já na competência 10 pelo corte 21. A injeção manual dos dois tipos de período continua. Agora está explícita a fronteira pós-classificação, mas a chamada atribuída ao fechamento de outubro continua incorreta, pelo bloqueio acima. `app/ponto/tests/test_v3_intra_dia_misto.py:1`, `:38`, `:50` · `app/ponto/janelas.py:22` · `app/docs/PROMPTS.md:299` · `app/ponto/services/fechamento.py:1532`
- **col1023.** Saiu a cobrança anterior de desconto parcial em dia L-084. Entraram as batidas reais com segundos, o cadastro do dia, as duas posições da janela de HE e o controle de desconto único. A montagem chama cartório, motor CCT e `lavrar`, e relê o `DiaPago`. A justificativa rejeitada da foto ficou fora da fixture. O docstring delimita o caso a trabalhado e desconto de pausa. `app/docs/PROMPTS.md:3990`, `:3996` · `x_2_dados_reais.md:8`, `:14` · `app/ponto/tests/test_v3_pausa_l084.py:1`, `:75`, `:90`, `:115`, `:136`
- **col211.** Saíram a geometria 19h–07h, a omissão da marca das 20h e a montagem em que a deduplicação podia remover a batida sob teste. Entraram as seis marcas reais, com o `E` de 21:01 entre os dois `S`, o controle de que todas chegam livres ao alinhamento e o pino em 660 com gêmeo em 599. O docstring cita a falha de adjacência e descreve uma batida solta, que é o que a fixture exerce. A cobertura de uma pausa interna inteira pertence a outro caso. `app/ponto/tests/test_v3_par_nao_adjacente.py:1`, `:24`, `:65`, `:75`, `:98` · `app/escala/utils.py:480`, `:1478` · `app/docs/PROMPTS.md:2003`
- **Ata de partida do col211.** As lâmpadas e órfãs condicionam os papéis e o primeiro pareamento. O cartório volta a alinhar as batidas, monta novas lâmpadas e calcula o realizado com o novo pareamento. A fixture começa sem `minutos_realizados` e confere a ata relida com `julgada_em` novo. Ela prova a releitura a partir da ata gravada de x₂. O resultado de uma primeira lavra sem essa ata está [nao verificado]. `app/ponto/tests/test_v3_par_nao_adjacente.py:49`, `:85` · `app/escala/utils.py:1624`, `:2066`, `:2078`, `:2233` · `app/ponto/services/cartorio.py:780`
- **col789 e col428.** As fixtures carregam a aprovação como fato já decidido. A porta de aprovação pode produzir esse estado sem gerar batida quando falta `saida_informada`. O teste chama cartório, leitor da grade e fechamento, e confere previsto e realizado até o `DiaPago` persistido. `app/ponto/services/justificativa.py:385`, `:443` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:30`, `:44`, `:52`

### Gêmeos, RED e mutantes

Os gêmeos passam pelas mesmas montagens dos pinos. S2 confere os três segmentos e as duas parcelas de trabalho antes de ler a intra. Col211 exige turno fechado, par da pausa, seis batidas livres e ata relavrada. Os abonos conferem ata, grade e linha financeira. Col789 ainda exige três dispensas por justificativa. Assim, um zero vindo de resultado vazio ou linha ausente derruba as verificações compartilhadas. A lacuna específica do col428 está na fila abaixo. `app/ponto/tests/test_v3_intra_dia_misto.py:55` · `app/ponto/tests/test_v3_par_nao_adjacente.py:65`, `:85` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:40`, `:52`, `:77`

Uma falha qualquer no corpo pode ser absorvida por `expectedFailure`. Um erro na montagem compartilhada derruba o gêmeo. O pino só dá `unexpected success` quando todas as suas asserções passam. No RED fornecido, os cinco caíram nos valores, inclusive col789 depois de conferir a igualdade da soma com o mensal. Na cura provisória, os cinco pinos inverteram e os cinco gêmeos caíram. MA fez col1023 cair para **440** nas duas configurações, MB para **220** com janela ligada, e MC fez os controles caírem para **380** nas duas. A cura é evidência de sensibilidade dos testes. Seu ramo de abono também cobre indiscriminadamente `tipo_dia == 'trabalho'`, por isso o recorte não demonstra que ele distingue dias com aprovação. `app/ponto/tests/test_o280_bateria_da_lei.py:50` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:106` · `x_6_recorte.txt:3`, `:4`, `:5`, `:6`, `:7`, `:8`

### Fila

1. **Precisar a mensagem sobre o col789 e o alcance das provas.** O docstring dá a conta devida, e o nome do gêmeo diz “recalculados em zero”. A mensagem do commit lista o valor da regra e a existência do gêmeo, mas deixa implícita a distinção: o **mensal gravado tinha 440**, o **dia gravado tinha 0**, e o **mensal recalculado na fixture deu 0**. O recálculo do mês real completo está [nao verificado]. A mensagem também pode explicitar que MA, MB e MC atingiram os casos do col1023 e seus controles. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:1`, `:109` · `x_2_dados_reais.md:67`, `:68` · `x_6_recorte.txt:4`, `:5`, `:6`, `:17` · `mensagem do commit d82a1d0a9:3`, `:10`
2. **Dar ao col428 uma contraprova da aprovação.** O gêmeo demonstra que chegou ao abono zero com 589 realizados. Como as quatro lâmpadas já têm batidas, suas asserções também podem passar se o fechamento deixar de consumir a aprovação persistida. Um controle sem aprovação distinguiria a regra de abonar qualquer déficit, que a cura provisória consegue fazer passar. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:40`, `:84`, `:114`, `:120` · `app/ponto/services/cartorio.py:881` · `app/ponto/services/fechamento.py:913` · `x_6_recorte.txt:7`

### Selos

| Selo | Veredito por leitura |
|---|---|
| **Relógio** | Os quatro têm `freeze_time`, que o varredor reconhece antes de procurar chamadas ao relógio real. `app/core/tests/test_selo_teste_sem_relogio.py:28`, `:48`, `:67` · `app/ponto/tests/test_v3_intra_dia_misto.py:25` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:27` · `app/ponto/tests/test_v3_par_nao_adjacente.py:41` · `app/ponto/tests/test_v3_pausa_l084.py:87` |
| **Nome e CPF** | O selo varre o Git do repositório **público**, usando a lista do banco e um padrão de CPF. A aprovação dos literais contra o universo publicado e a correspondência com pessoas reais estão [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:24`, `:37`, `:64` · `bin/nome_no_texto.py:41`, `:222` |
| **Cadastro** | O gate de escrita usa o censo de produção, que exclui `tests/` e `test_*.py`. As criações das fixtures ficam fora do censo. `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52` · `app/core/censo_escritas.py:78`, `:788` |
| **Inventário pessoal e inventário de casos** | O pessoal percorre modelos de tenant, sem efeito pelos quatro arquivos. O de casos busca módulos fixos e `test_inventario_*.py`. Os quatro `test_v3_*.py` ficam fora da exigência de `ETIQUETA`, que derrubou o primeiro lote. `bin/inventario_pessoal_dos_modelos.py:46`, `:65` · `app/folha/tests/_inventario_bateria.py:8` · `bin/gerar_inventario.py:232`, `:253` |
| **Proporção** | Os quatro caminhos satisfazem o critério de teste da classe B. A classificação de mão única para mudanças em `ponto/` segue o PRINCÍPIO. `bin/selo_proporcao.py:110`, `:126` · `CLAUDE.md:163` |
| **Importações e descoberta** | Os nomes importados existem. Os três consumidores importam funções. A descoberta coleta classes `TestCase`, então importar esses criadores não roda `PausaL084Test` duas vezes. Os quatro módulos também declaram casos próprios, como exige o selo de arquivo de teste. `app/core/tests/test_contract_import_local_resolve.py:59`, `:81` · `app/ponto/tests/test_v3_pausa_l084.py:25`, `:89`, `:130` · `app/ponto/tests/test_v3_intra_dia_misto.py:18`, `:67` · `app/ponto/tests/test_v3_justificativa_ate_previsto.py:19`, `:103` · `app/ponto/tests/test_v3_par_nao_adjacente.py:18`, `:98` · `/usr/lib/python3.12/unittest/loader.py:97` · `bin/tests/test_selo_nao_nasce_vazio.sh:40` |

O recorte fornecido registra **246 testes**, com **18 falhas esperadas**. A execução dos selos e o resultado da suíte inteira estão [nao verificado]. `x_6_recorte.txt:2` [nao verificado]

## 24/12 05:32 · sessao 1ec0cc9ec3b1 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: registrar a nova decisão do LAÇO no RELATO | onde: CLAUDE.md:219 [nao verificado]

**B1 fechado.** O estado que falhava era a decisão apoiada em um zero agregado, sem universo por competência. O x_4 identifica a foto da sombra de 24/12 às 04:00, com pessoas com fechamento em quatro empresas. Os universos são **704 na comp. 10, 660 na 11 e 608 na 12**. Em cada uma, a s7 afeta **0 colaboradores, 0 dias e 0 minutos**. A estratificação por causa fica vazia. O x_5 apresenta essa resposta na seção 2, antes de decidir «reduzir escopo» na seção 3. `CLAUDE.md:228-229,250-269` `x_4_medida_por_competencia.txt:20-25` `x_5_decisao_do_laco.md:10-28`

**Conferência na cópia.** Os hashes recalculados de `app/` e das cinco subpastas coincidem com os valores que x_4 declara para s7 e main. Os hashes dos quatro arquivos alterados coincidem com os do diff fornecido. A busca em `app/`, fora de `app/docs/`, encontrou zero referências aos quatro arquivos. A comparação com a main usa os hashes do anexo. A repetição do `git diff` contra a main e a execução da sonda b ficam [nao verificado]. A s7 tem zero efeito atribuível sobre o gravado e o TXT. Quais competências já haviam sido exportadas e se havia erro anterior ficam [nao verificado]. `x_4_medida_por_competencia.txt:3-25` `x_5_decisao_do_laco.md:20-24`

**Diff x_1 — nenhum outro bloqueio ou item novo de fila pelo 7b.** Mantenho os itens conferidos em x_3. A skill entrega a regra do aval, preserva as guardas de lease e recusa, e o selo cobre o texto vigente. A equivalência de títulos com outra formatação Markdown já está registrada como saldo do Code. `CLAUDE.md:166-178` `x_2_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-76` `bin/codex_pergunta.sh:1203-1214` `bin/tests/test_copias_por_obra.sh:4-7,41-61` `app/docs/RELATO.md:3955`

A pétrea exige opus final com `APROVA-DIFF` antes do merge. O recibo, a suite inteira e a bateria de selos ficam [nao verificado]. O primeiro efeito da regra na origem e o teto de duas cópias por obra viva também ficam [nao verificado]. O total de 521 cópias não traz a distribuição por obra. `CLAUDE.md:175-178,344-355` `.claude/skills/raias-e-pouso/SKILL.md:67-75` `x_4_medida_por_competencia.txt:27` `app/docs/BACKLOG.md:3022`

## 24/12 05:31 · sessao 92c11916a816 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: medir os gêmeos, confirmar os REDs sem pino e rodar os mutantes na sessão | onde: app/ponto/tests/test_v3_intra_dia_misto.py:67

| Caso | Teste | Resposta da regra | Lei | Espera hoje | Gêmeo | Mutante que o caso pega | [nao verificado]
|---|---|---|---|---|---|---|
| S2 · pausa normal integral | `app/ponto/tests/test_v3_intra_dia_misto.py:67` | 0 + 60 = **60 min de intra** | `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` | Vermelho pinado. A partição deixa a intra da folga fora da soma. `app/ponto/calculador/alimentacao.py:394` | **0 min**, com 360 min normais e 420 de folga trabalhada na mesma data. `app/ponto/tests/test_v3_intra_dia_misto.py:58`, `:71` | Descartar a intra do período de folga ao compor a rubrica do dia. |
| S2 · pausa normal de 20 min | `app/ponto/tests/test_v3_intra_dia_misto.py:75` | (60 − 20) + 60 = **100 min de intra** | `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` | Vermelho pinado. A conta atual absorve também o vão entre os turnos. `app/ponto/calculador/nucleo.py:133`, `app/ponto/calculador/regras.py:891` | **0 min**, com 400 min normais e 420 de folga trabalhada. `app/ponto/tests/test_v3_intra_dia_misto.py:58`, `:79` | Sobrescrever os 40 min do normal pelos 60 min da folga. |
| col1023 · janela ligada e desligada | `app/ponto/tests/test_v3_pausa_l084.py:130`, `:133` | Pontas a mais de 180 min dos marcos, **0 de desconto e 500 min inteiros trabalhados no `DiaPago`** | `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996` | Verde sem pino. O crédito do par fechado pode compor o trabalhado de um turno em aberto. `app/ponto/motor_calculo_v2.py:2916`, `:2974` | Controle na linha seguinte, nas duas configurações. | Aplicar o recorte cadastral de 18h até a saída ao par creditado mesmo quando as duas pontas disparam a L-084. |
| Controle L-084 · pontas nos marcos | `app/ponto/tests/test_v3_pausa_l084.py:144`, `:147` | 500 − 60 = **440 min trabalhados**, com um desconto | `app/docs/PROMPTS.md:3990`, `:3996` | Verde sem pino. `app/ponto/motor_calculo_v2.py:3671` | Controle positivo do desconto, com janela ligada e desligada. | Descontar a mesma pausa no período e descontá-la de novo na soma ou na publicação. |
| col211 · par não adjacente | `app/ponto/tests/test_v3_par_nao_adjacente.py:98` | 370 + 290 = **660 min realizados na ata** | `app/docs/LEIS.md:119`, `:121`, `app/docs/BACKLOG.md:1378` | Vermelho pinado pela exigência de adjacência. `app/escala/utils.py:480` | **599 min na ata relida**, com as seis batidas presentes no alinhamento. `app/ponto/tests/test_v3_par_nao_adjacente.py:84`, `:108` | Reintroduzir `_iz == _i + 1` e perder o par de 21h01 a 22h por causa da solta de 21h02. |
| col789 · só entrada | `app/ponto/tests/test_v3_justificativa_ate_previsto.py:103` | 440 − 0 = **440 min abonados no dia**, com soma diária igual ao mensal | `app/docs/CORTES.md:693` | Vermelho pinado. O fechamento recalculado soma o mesmo mapa que alimenta o diário. `app/ponto/services/fechamento.py:1338`, `:1481` | **0 diário e 0 mensal previstos na fixture**, com entrada relida e três marcos dispensados. A foto fornecida traz 440 no mensal gravado. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:77`, `:109` | Excluir do mapa de abono o dia `trabalho` com justificativa aprovada e realizado zero. |
| col428 · trabalho parcial | `app/ponto/tests/test_v3_justificativa_ate_previsto.py:114` | 660 − 589 = **71 min abonados** e 589 + 71 = 660 | `app/docs/CORTES.md:693` | Vermelho pinado. O mapa atual abona a classe `ausencia`. `app/ponto/services/dia_pago.py:412` | **0 min de abono**, com 589 realizados na ata relida e no dia pago. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:51`, `:120` | Exigir realizado zero para conceder abono e descartar o saldo de um dia parcialmente trabalhado. |

A conferência estática passou nos quatro arquivos da tabela. São 14 testes, com cinco pinos e cinco gêmeos. Os resultados em execução, os motivos do RED e a detecção dos mutantes estão [nao verificado]. [nao verificado]

Col879 ficou fora porque o dado fornecido não permite derivar os 747 min, e o dia do par pertence à DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/CORTES.md:869`, `:907`. Col507 ficou fora porque o brief atribui ao DP a decisão sobre a falta e a justificativa no mesmo dia. A resolução desse caso está [nao verificado].

## 24/12 05:30 · sessao 7586a17b3396 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: verde | proximo: registrar a medida do LAÇO e seguir os portões da s7 | onde: CLAUDE.md:219 [nao verificado]

### 1. Os bloqueios são da mesma classe?

**Sim.** Ambos bloqueiam a certificação do LAÇO por falta de comprovação do **QUANTO AFETA** antes da decisão. O x_2 aponta a falta da medida e o x_1 especifica o que o agregado ainda deixava sem prova. O gatilho por classe vale mesmo quando o `onde:` aponta para arquivos diferentes. `CLAUDE.md:222-229`

- **x_2, s6:** “x_6 escolhe reduzir escopo e registra a medição exigida como [nao verificado].” `anexo:x_2_laudo_s6.md:46-54`
- **x_1, s7:** “O dado fornecido não mostra a medição pela função real por competência, o universo e a estratificação usados, nem a situação das exportadas.” `anexo:x_1_laudo_s7.md:19-23`

### 2. Quanto afeta, antes da decisão?

O universo informado pelo x_4 é o de pessoas com fechamento em quatro empresas, na foto da sombra de 24/12 às 04:00. Os zeros são o efeito atribuível à s7. `anexo:x_4_medida_por_competencia.txt:20-23`

| Competência | Universo | Colaboradores afetados | Dias afetados | Minutos afetados | Fonte |
|---|---:|---:|---:|---:|---|
| 10 | 704 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:21` |
| 11 | 660 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:22` |
| 12 | 608 | 0 | 0 | 0 | `anexo:x_4_medida_por_competencia.txt:23` |

**A comparação basta para demonstrar o zero da s7 neste escopo.** Recalculei os hashes das árvores das duas cópias. `app/` e as cinco subpastas conferem com o x_4. O diff se limita à skill, ao selo e aos dois `.ref`. A busca em `app/`, fora da documentação, não encontrou leitores desses arquivos. A sonda fornece o universo e o diff demonstra a ausência de alteração na função de folha. `anexo:x_4_medida_por_competencia.txt:3-23`

**Exportadas.** O x_4 demonstra zero alteração atribuível à s7 nos caminhos de gravação e exportação. Quais empresas e competências já exportaram, e se havia erro anterior no gravado ou no TXT, ficam **[nao verificado]**. Uma medição direta nas duas versões, sobre a mesma foto, usaria `universo_da_competencia` e `recalcular_fechamento_mes` em leitura para conferir o universo e o cálculo. `empresas_exportadas_no_escopo` identificaria as exportadas, e `porta_export.medir` poderia mostrar divergências preexistentes nas duas versões. `anexo:x_4_medida_por_competencia.txt:17-25` `app/ponto/services/fechamento.py:511,654-676,1880-1903` `app/folha/porta_export.py:378-380,518-531,729-745`

**Estratificação.** A obrigação de responder vale para o LAÇO. Com zero afetados pela s7, o conjunto a estratificar por causa é vazio. `CLAUDE.md:263-269` `anexo:x_4_medida_por_competencia.txt:20-23`

### 3. Decisão

**DECIDIDO PELA LEI, `CLAUDE.md:166-171,179-184,228-233,250-253` — REDUZIR ESCOPO | contestável.** A s7 segue como está, com a regra na skill e o selo limitado à garantia textual que já oferece. Essa é a redução do x_3 e preserva a entrega literal do aval. `anexo:x_3_decisao_anterior.md:17-23` `anexo:x_5_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-76` `bin/tests/test_copias_por_obra.sh:4-7,41-61`

Neste caso, a lista ao DP é vazia. O aviso é operacional, no RELATO existente, com as cópias, a ocupação e o recibo da limpeza. O x_4 registra **521 cópias e `/` em 71%**. O RELATO já registra o ato de 22/12 com **48,7 GiB liberados e `/` de 81% para 65%**. O PRONTO integral segue pendente de comprovação do limite por obra viva. Opus final com `APROVA-DIFF`, suite integral e primeiro efeito da regra na origem ficam **[nao verificado]**. `CLAUDE.md:166-176,270-272,354-355` `.claude/skills/raias-e-pouso/SKILL.md:67-72` `anexo:x_4_medida_por_competencia.txt:27` `anexo:x_5_aval.txt:1` `app/docs/RELATO.md:1891,9252` `anexo:x_1_laudo_s7.md:39`

### 4. Teto do contrato

**O contrato fornecido não fixa apetite em fatias ou voltas.** Nesse sentido, teto gasto fica **[nao verificado]**. O limite escrito de **duas cópias por obra viva** é um critério do PRONTO. O total de 521 cópias não informa a distribuição por obra, então o cumprimento atual desse limite também fica **[nao verificado]**. `CLAUDE.md:277-289` `anexo:x_5_aval.txt:1` `app/docs/BACKLOG.md:3022` `anexo:x_4_medida_por_competencia.txt:27`

## 24/12 05:26 · sessao 0d41c559378c · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: comprovar a medida do LAÇO por competência | onde: CLAUDE.md:250

### 1. Recomposição da s6

A skill inteira e o selo inteiro são idênticos byte a byte nas cópias s6 e s7. A entrada `LIMPEZA-3-ORIGEM-1212-2010` também é idêntica no `.ref` de regras. Ela está na linha 122 da s6 e na 131 da s7. Frente à main `5df75c50c`, é a única entrada acrescentada nesse `.ref`. `app/docs/RELATO.md:3964` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `bin/tests/test_copias_por_obra.sh:1-168` `bin/tests/claude_md_regras.ref:131`

Recalculei em memória o inventário pelo algoritmo do selo. A main tem 934 hashes e a s7 tem 937, ambos idênticos ao inventário recalculado. Cada hash novo aparece uma vez. A linha 74 da skill gera o hash da linha 688 do `.ref`, a 75 gera o da 826 e a 76 gera o da 337. A linha vazia 77 fica fora do inventário. `bin/tests/test_claude_md_regras_preservadas.sh:93-97,122-129` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `bin/tests/claude_md_linhas.ref:337,688,826`

### 2. Compatibilidade com a main

A skill `raias-e-pouso` da main difere da s6 só pela ausência da seção nova. A skill `codex-e-agentes`, o wrapper e o disjuntor são idênticos nas duas cópias. O `CLAUDE.md` ganhou texto sobre caso de origem, LAÇO e entrada de obra. Nos trechos comparados, nenhuma dessas mudanças contradiz ou duplica a regra de cópias. O histórico de commits desde o ancestral da s6 está [nao verificado]. `.claude/skills/raias-e-pouso/SKILL.md:67-79` `.claude/skills/codex-e-agentes/SKILL.md:43-47` `bin/codex_pergunta.sh:1193-1214` `bin/disjuntor.py:4196-4223` `CLAUDE.md:46-49,219-235,250-289`

| Frase da seção nova | Correspondência na lei e no código vigentes |
|---|---|
| `LEASE_PERDIDA` impede remover a cópia. `raias-e-pouso/SKILL.md:76` | O wrapper prevê perda antes do `GO`, no inventário final e no fechamento. No fechamento, o motivo final pode virar `LEASE_PERDIDA` depois do inventário. `bin/codex_pergunta.sh:579-584,1151-1152,1203-1207` |
| Recusa do inventário final com `rc 3` segue a `.recusa`. `raias-e-pouso/SKILL.md:76` | Com a lease confirmada e inventário recusado, a `.recusa` traz o comando específico com `flock -n` e `--force`. Esse é o descarte excepcional previsto no CODEX item 1. A limpeza ordinária usa `worktree remove` sem `--force`. `.claude/skills/codex-e-agentes/SKILL.md:44-47` `bin/codex_pergunta.sh:1205-1214` `.claude/skills/raias-e-pouso/SKILL.md:75` |
| Recusa antes do início com `rc 2` segue a regra ordinária. `raias-e-pouso/SKILL.md:75-76` | Cópia suja, chamada já admitida na mesma cópia e falha de revalidação podem dar `rc 2`. O código de saída por si só não torna a cópia elegível à remoção. `bin/codex_pergunta.sh:761,796-801,1108-1118` |

### 3. B1 — bloqueia a certificação do LAÇO

**Estado que falha:** x_5 informa zero colaboradores, zero dias de folha e zero minutos em agregado. Também informa 403 cópias, disco a 67% e 159,85 GiB liberados em cinco atos. O dado fornecido não mostra a medição pela função real por competência, o universo e a estratificação usados, nem a situação das exportadas. A fonte primária citada como `x_4_medida.txt` está [nao verificado]. `x_5_medida_do_laco.md:5-19`

A lei pede que toda decisão do LAÇO responda **antes da escolha**, pela função real, com colaboradores e minutos por competência. O item (2) inclui dias e estratificação. A saída reduzida exige menos de 10 colaboradores e ausência de dinheiro errado já exportado. A cópia do RELATO registra a decisão como fechada, mas o registro traz os totais e o inventário de disco, sem demonstrar a medição exigida. Mantive B1 pelo PRINCÍPIO 7b. `CLAUDE.md:166-171,228-229,250-268` `app/docs/CORTES.md:809,816` `app/docs/RELATO.md:1259,3978-3979`

### 4. Leitores e corredores de host

O selo novo e o de instrumento leem a skill diretamente. Conferi em memória o juiz textual novo e o juiz do instrumento. Ambos aceitaram a s7, e o segundo continuou rejeitando a remoção da própria seção. O selo de preservação lê os dois `.ref` e o texto composto. Nenhum nome congelado falta, e os 25 nomes informativos fora do `.ref` já estavam fora na main. Os outros leitores inspecionados procuram âncoras específicas de agentes, segredo, comando da suite ou teto de construtores. A seção nova fica fora desses trechos. `bin/tests/test_copias_por_obra.sh:12-62` `bin/tests/test_instrumento_so_com_efeito.sh:11-37` `bin/tests/test_claude_md_regras_preservadas.sh:44-68,93-150` `bin/tests/test_agente_no_modelo.sh:357-367,433-440` `bin/tests/test_segredo_fora_do_argv.sh:34-40` `bin/tests/test_suite_sh.sh:20-35` `bin/tests/test_teto_construtores_fonte_unica.sh:14-19,47-51`

O wrapper e o disjuntor tratam os caminhos pelo inventário e pelo juiz da pétrea. Os hooks inspecionados delegam às portas existentes. O selo entra automaticamente em `bin/regua.sh` e na bateria da candidata por `test_*.sh`. A volta seleciona a bateria porque o diff toca `bin/` e `.claude/`. Nenhuma lista de inscrição precisa mudar. `bin/codex_pergunta.sh:342-358,1193-1201` `bin/disjuntor.py:4196-4223` `bin/hooks.sh:72-92` `.claude/settings.json:62-68` `bin/regua.sh:138-145` `bin/suite_impacto_host.sh:20-55,450-456` `bin/suite_impacto.py:199-216,296-305`

### 5. Aval e destino

O diff confere com a **regra na origem** do aval. Preserva a limpeza no mesmo ato da criação, as duas cópias mais novas, a limpeza no pouso, a ref prévia, a remoção ordinária sem `--force` e as seis proibições. A segunda linha explicita as guardas vigentes de lease e recusa. A comparação integral com a main encontrou só a seção, as duas referências e o selo novo. `bin/retencao_disco.py` é idêntico nas duas árvores. `x_2_aval.txt:1` `.claude/skills/raias-e-pouso/SKILL.md:74-77` `.claude/skills/codex-e-agentes/SKILL.md:43-47` `bin/tests/test_copias_por_obra.sh:4-7,22-29` `bin/retencao_disco.py:6-17`

**Fila 0.** A divergência de atribuição do laudo s6 está sanada no BACKLOG, que nomeia o Codex construtor. O toque em `.claude/` exige mão única e opus final com `APROVA-DIFF`. A execução da bateria de host, dos 20 MORDE e da suite inteira, o `APROVA-DIFF`, o PROXIMO vivo, o primeiro efeito da regra na origem e o teto efetivo por obra estão [nao verificado]. O x_7 registra saídas alegadas. `app/docs/BACKLOG.md:3022` `CLAUDE.md:344-358` `.claude/skills/raias-e-pouso/SKILL.md:67-72` `x_7_selos.txt:1-26`

## 24/12 05:20 · sessao 0109701f5231 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: verde | proximo: recibo da conferência e depois o mesmo construtor | onde: CLAUDE.md:239 [nao verificado]

1. **Sim.** A trilha registra `2026-12-23 21:26:35 REARMA B3 V3-BATERIA-DE-CASOS-PELA-REGRA por ronald`, com motivo `aval V3-LIBERA-B3-2312-2108`, cujo texto diz `opcao (a), pousa junto da trava do Enter` (anexo:x_2_estado.md:27948, anexo:x_3_avais_citados.md:2). A saída de terminal `rearmado` é relatada por Ronald (anexo:x_1_aval.txt:1). A saída efetiva fica [nao verificado].

2. **Sim.** Depois de gravar o estado, o rearme procura no início da linha limpa do bloco do topo o padrão `r'PAREI:\s*!\s*' + re.escape(obra) + r'\s+B3\b'`. Exige o ID literal e `B3` imediatamente após um ou mais espaços em branco, com maiúsculas e fronteira de palavra. Aceita sufixo, inclusive `| espera <quem>`. Ao casar, grava `RESPONDIDA por REARMA B3` (bin/disjuntor.py:2233, :2240, :2244, :2300, bin/hook_stop_fila1.py:582, CLAUDE.md:191).

3. **Sim, conforme o registro.** O rearme contou `0 PAREI marcado RESPONDIDA no topo`. Às 21:36, a linha consta como `RESPONDIDA por Ronald` e diz `conferido em logs/sessao/disjuntor.log`. O diário atribui o zero a `"libera B3" em vez de "B3"` (anexo:x_2_estado.md:27948, :23, :1920).

4. **Sem divergência bloqueante.** A leitura de fila é pôr `B3` logo após o ID no pedido do topo, como já aceita o rearme. O corte preserva `A liberacao segue so pela mao dele`, e a skill diz que o rearme `marca o PAREI dela RESPONDIDA no mesmo ato`. Pelo escopo literal, `Daqui para frente escreve esse pedido` é instrução de conduta. O texto não pede mudança de código, hook, portão, skill ou CLAUDE.md (app/docs/CORTES.md:764, .claude/skills/paradas-e-avais/SKILL.md:27, app/docs/LEIS.md:62, CLAUDE.md:206, anexo:x_3_avais_citados.md:7).

## 24/12 02:28 · sessao 215a54cb6c09 · GESTAO-DE-CAMPO · leitura · origem=Code

RESUMO: achado | classe igual: sim | decisao: encerrar | proximo: registrar o encerramento no RELATO e no BACKLOG com aviso simples | onde: app/colaboradores/services/estrutura.py:292

**1. Mesma classe? Sim.** O x_1 diz que a atribuição “grava o vínculo de B ativo, registra `A → sem supervisor`” (`x_1_laudo_volta_2.md:3`). O x_2, bloqueio 3, diz “Desfazer reativa vínculo de desligado em silêncio” (`x_2_laudo_volta_1.md:5`). Nos dois, o desligamento separa o vínculo ativo do dono que a tela reconhece, com efeito no Desfazer. No x_2, A já estava desligado. No x_1, o desligamento fica visível durante o ato. `app/colaboradores/services/estrutura.py:150–155,246–254`

**2. Conferência de x_5.** A sequência confere por leitura, com uma correção de linha. A trava explícita é só a dos postos, em ordem de PK, e a checagem de B em `219` é uma leitura simples. `289` grava e `291` cria. A releitura do dono é em **`292`**. A retirada da trava do colaborador foi pedida em E-2 para cortar o ciclo com feriado. `app/colaboradores/services/estrutura.py:205–223,288–308`, `x_3_contrato.md:74`, `app/colaboradores/services/feriado_do_posto.py:364–372`

- Se o desligamento de B já estiver visível na releitura, a porta deixa o vínculo de B com `ativo=True`, registra `A → sem supervisor` e responde “Posto atribuído.” Se ficar visível só depois do ato, registra `A → B`. O quadro relido mostra o posto solto nos dois casos. O Desfazer pode restaurar A no primeiro, se A continuar elegível e o evento for o último, e recusa no segundo. A restauração também tem uma janela entre validar A e gravar. `app/colaboradores/services/estrutura.py:150–155,246–254,272–308`, `app/colaboradores/services/desligamento.py:230–232`, `app/core/views_supervisao_campo.py:49–54,175–187`
- **Leitores.** Página, gaveta, busca de posto e a própria porta leem o dono. O ranking agrega furos já gravados, sem emitir cobrança. O Desfazer lê a trilha e grava vínculo e novo evento. A Auditoria do sistema lista os eventos. `app/core/views_supervisao_campo.py:23–37,90–95,137–153`, `app/escala/services/furos_diarios.py:122–166`, `app/colaboradores/services/estrutura.py:189–200,215–236,246–254`, `app/core/views.py:704–740`
- **Leitura indireta.** `supervisor_posto` lê o `ativo` bruto para definir acesso a postos e colaboradores. Esse escopo pode autorizar a emissão de PDF de rescisão e a revisão de batida, que gravam registros próprios. Nos caminhos lidos, o vínculo decide **quem pode acessar o ato**. Nenhum leitor identificado usa o vínculo ou a trilha para calcular, cobrar ou pagar valores. `app/colaboradores/mixins.py:221–226,258–260`, `app/folha/views_rescisao.py:87–102`, `app/relatorios/pdf_base.py:92–95`, `app/ponto/services/par_relampago_na_lista.py:413–435,509–539`

**3. PRINCÍPIO, item a item.** `CLAUDE.md:166–174`

- **Dinheiro errado.** Nenhuma escrita de valores no ato. A revisão indireta de batida tem autorização e guardas próprias. `app/colaboradores/services/estrutura.py:232–236,288–308`, `app/ponto/services/par_relampago_na_lista.py:327–346,519–539`
- **Competência exportada.** A atribuição grava vínculo e auditoria. A revisão indireta consulta o impedimento da competência antes de agir. `app/colaboradores/services/estrutura.py:288–308`, `app/ponto/services/par_relampago_na_lista.py:327–346,360–366`
- **Dado corrompido ou misturado em silêncio.** O vínculo ativo de um desligado também existe no desligamento posterior normal. A perda silenciosa aqui está na trilha, que omite B do ato que o vinculou. `app/colaboradores/services/desligamento.py:230–232`, `app/colaboradores/services/estrutura.py:278–308`
- **Sem volta.** A porta conserva as linhas. A recusa do Desfazer é real no segundo intercalamento, mas o administrador pode atribuir A de novo se ele estiver ativo. `app/colaboradores/services/estrutura.py:218–223,246–254,272–291`
- **Regressão da volta.** A retirada da trava abriu essa janela na atribuição. O laudo anterior descrevia a atribuição serializada com o desligamento e já apontava janelas em tirar e desfazer. `x_2_laudo_volta_1.md:10`, `x_3_contrato.md:74`, `app/colaboradores/services/estrutura.py:205–223`
- **Bug provado no caminho.** [nao verificado] Falta reproduzir o intercalamento pelas portas ou observá-lo em dado real. A sonda de 23/12 informa zero vínculos e zero usuários `supervisor_posto`. Ela não mede o efeito da corrida em colaboradores, dias ou minutos por competência. `x_5_conferencia_da_sessao.md:6–7`, `CLAUDE.md:169–170,263–269`
- **Entrega do aval. Decide o bloqueio.** O item (5) exige a trilha de antes e depois. A atribuição bem-sucedida pode gravar B e perder sua identidade no evento. Se o posto já estava solto, o próprio evento de atribuição pode dizer `sem supervisor → sem supervisor`. Isso deixa incompleta a trilha obrigatória do ato. `x_4_aval.txt:7`, `app/colaboradores/services/estrutura.py:272–308`
- **Dúvida.** A ocorrência em produção segue [nao verificado]. O item do aval decide pela leitura do que a porta grava. A dúvida também impede tratar o achado como saldo elegível. `CLAUDE.md:167–174`

**4. Decisão do LAÇO.** Encerrar a fatia pelo item (3), com aviso simples do impedimento e registro no RELATO e no BACKLOG. O aval trata a entrega como produto novo e dá duas voltas, ambas usadas. Reduzir a uma tela de consulta retiraria atribuição avulsa e em lote, retirada, transferência e Desfazer. O restante deixaria de cumprir os itens (4) e (5). `x_4_aval.txt:1–2,6–7`, `x_5_conferencia_da_sessao.md:8`, `CLAUDE.md:270–283`

**5. MENOS-E-MAIS.** A decisão permanece. O aviso simples cabe como saída do encerramento. A exigência de trilha continua sendo parte do aval. `CLAUDE.md:168,179–183,270–272`, `x_4_aval.txt:7`

## 24/12 02:24 · sessao e8ce304ad99c · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: conferir e sanar a corrida nas pistas, suíte da junção, pouso e cinco cliques de Ronald | onde: app/colaboradores/services/estrutura.py:219

**Bloqueio — desligamento no meio do ato.** Se B passa na leitura de `ativo` e o desligamento fica visível antes da releitura final, a atribuição grava o vínculo de B ativo, registra `A → sem supervisor` e responde “Posto atribuído”. O quadro atualizado mostra o posto solto. Se B é desligado um segundo depois do ato, a trilha registra `A → B` e o quadro também acaba mostrando posto solto. O mesmo **Desfazer** pode restaurar A no primeiro caso e recusa no segundo, pois compara o dono visível com o `depois` da trilha. A janela também existe ao restaurar A, entre a guarda de desligamento e a escrita. Reprodução em duas conexões [nao verificado]. `app/colaboradores/services/estrutura.py:215–236,246–254,272–294`, `app/colaboradores/services/desligamento.py:230`, `app/core/views_supervisao_campo.py:175–187`, `CLAUDE.md:166–171`.

- **Tela.** O defeito de montagem foi curado nas duas cascas. O smoke percorre busca, pôr, lote, tirar e desfazer com HTML real das rotas, gravado antes pelo cliente Django. No Chromium a sonda intercepta `fetch` e confere URL, método e corpo. A transferência usa o mesmo POST avulso e fica fora desse smoke. A abertura encontrada é por link normal, os fragmentos trocam só partes do DOM e o PWA recarrega no retorno pelo cache de navegação. HTTP real no navegador [nao verificado]. `app/templates/base.html:402–416`, `app/templates/base_app.html:142–154`, `app/templates/core/config/hub.html:15`, `app/templates/core/config/supervisao_campo.html:67–72,153–194`, `app/static/pwa.js:430–431`, `app/core/tests/test_smoke_supervisao_campo.py:20–31,79–90,138–185`.
- **Trava e desfazer.** O ciclo com feriado foi cortado. Nas portas lidas, a supervisão segura postos em ordem de PK com `NO KEY UPDATE`, compatível com a trava de FK usada pelos outros caminhos. Fora da corrida acima, desfazer restaura o dono visível anterior. Se um destino já está desligado na validação, recusa tudo e deixa vínculo e trilha intactos, conforme E-3. O lote da tela começa só com postos soltos, portanto esse caso de destino anterior desligado é exercitado pela porta no teste. A linha antiga do desligado permanece inativa. O leitor bruto de escopo é preexistente. Os bloqueios 4 e 6 saem pelo PRINCÍPIO, dada a medição informada de 24/12 e a permissão expressa no aval. `app/colaboradores/services/estrutura.py:141–155,205–222,246–291`, `app/colaboradores/services/feriado_do_posto.py:321–326,364–372`, `app/colaboradores/views.py:1563–1578`, `app/ponto/registro_batida.py:228–236`, `app/colaboradores/tests/test_porta_posto_supervisor.py:166–189`, `app/colaboradores/mixins.py:221–226`, `app/core/views_config.py:12–13,31–36`, `x_4_aval.txt:4`.
- **Ranking, lote e consultas.** O ranking também muda para posto inativo, que vai a “sem supervisor”, e para dois vínculos ativos, em que só o maior PK elegível recebe os totais. A sonda de 23/12 mediu zero vínculos. Só encontrei chamada desse eixo no teste. O lote confere praça sob trava e continua recusando posto inativo, inexistente ou com dono. Praça inválida ou divergente fala primeiro. O avulso da gaveta dispensa praça. Afastados aparecem sem marcar “Mostrar também” e a contagem de ativos continua própria. Página, gaveta, busca, ranking e lote consultam em conjunto, com trilha por posto. `app/escala/services/furos_diarios.py:139–156`, `app/colaboradores/services/estrutura.py:150–155,205–223,264–308`, `app/core/views_supervisao_campo.py:23–31,108–127,137–178`, `app/core/busca.py:128`, `app/colaboradores/tests/test_porta_posto_supervisor.py:247–280`, `x_4_aval.txt:3`.
- **Provas e fila.** N1 morde na busca, N2 na contagem de travas e no deadlock, N3–N6 em recusa, totais ou HTML, N7 na trava e na espera, N8 na recusa. O RED agregado também tem erros de assinatura do lote. **Fila nas pistas:** cobertura direta de ID inexistente no lote e dos casos adicionais do ranking. Patches integrais dos mutantes e verde da junção [nao verificado]. Pelo delta fornecido, não achei alteração fora do escopo nem leitor órfão de `vinculo_ativo`. `x_3_provas.txt:3–13,19–72,88–105`, `app/colaboradores/tests/test_porta_posto_supervisor.py:100–116,259–281`, `app/colaboradores/services/estrutura.py:240–254,270–308`.

## 24/12 02:04 · sessao ac397c60cf15 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência no despacho da tabela da DIA | onde: CLAUDE.md:299

1. **Alcance do item (2).** Para as duas entregas, até 26/12 às 18:58, o texto afasta o trecho “nao abre agente opus novo” do LEITURA (2), os itens (1) e (5) e a proibição de substituir o verificador de volta do CODEX-SO-CONSTROI-V2, e o `CODEX_PAPEL=verificador` da cura-e-selos 5(a). Ainda vale o “O resto segue”. O CODEX item 2 mantém “CODEX (primeiro, sempre)” e limita a exceção de leitura ao Sonnet. No estado medido, “nenhum rc LIMITE vivo”. `anexo:x_1_aval.txt:3–4` · `anexo:x_2_avais_citados.txt:41–46,60` · `.claude/skills/cura-e-selos/SKILL.md:38–41` · `CLAUDE.md:325–338` · `anexo:x_3_estado.md:5`

2. **Tabela da DIA.** A RAIAS 3 diz “Leitura, censo, sonda e espera em subagente sao recusadas” e remete ao CODEX item 2. Para a verificação da volta da GESTAO, cabe `subagent_type: verificador`, `PAPEL: verificar`, obra no pedido e modelo da sessão ou herdado. Para a tabela, o aval pede “a leitura da tabela”. O rótulo pode passar pela guarda, que extrai o papel do pedido, mas a conduta exige trabalho de verificação de fato. A dispensa do LEITURA (2) deixa essa divergência viva. `CLAUDE.md:293–300,335–337` · `bin/disjuntor.py:4167–4195` · `anexo:x_1_aval.txt:3–4` · `app/docs/LEIS.md:62`

3. **B3.** Convive. A sessão confere os achados e registra classe, motivo, destino e linha no RELATO. **Fila de redação:** “contador do B3” se lê como o contador de *voltas Codex procedentes*. Ele exige recibo da chamada, com papel de verificador e SHA da resposta. A triagem do Opus no RELATO fica fora dessa contagem. O B3 também conta reprovações de leitura final em separado. `anexo:x_1_aval.txt:4` · `.claude/skills/cura-e-selos/SKILL.md:42–50` · `bin/disjuntor.py:1701–1708,1952–1966`

4. **Troca de conta e V1.** Sim. O LEITURA (4) diz “Uma linha no topo do RELATO me pede a troca da conta”. O V2 retira o item inteiro, distribui a espera e a retomada nos itens (1), (3) e (5) e diz “Substitui o CODEX-NO-FIM-OPUS-VERIFICA-2412-0148 inteiro”. Nenhum item do V1 segue vigente por si. O inventário literal do V1 está [nao verificado]. `anexo:x_2_avais_citados.txt:62` · `anexo:x_1_aval.txt:1,3–7`

5. **OMITI.** Os dois motivos conferem. O QUEIMA consta como “encerrado 23/12 23:33” no anexo, e o 0750 como “substituido inteiro”. A ESCALADA suspende a regra das três voltas e preserva um agente para o mapa da causa A “so se a causa A for abrir”. Isso deixa intacta a divergência da tabela, que esperava medição na sombra. A abertura da causa A está [nao verificado]. `anexo:x_1_aval.txt:12` · `anexo:x_2_avais_citados.txt:3,22,73–76` · `anexo:x_3_estado.md:4` · `app/docs/CORTES.md:1231`

6. **Alterações.** Nenhum item pede mudança de código, hook, portão, skill ou `CLAUDE.md`. O texto é “Conduta, sem obra e sem mudar codigo, hook, portao ou dial”. **Fila de redação:** a conferência pelo Opus cabe como parecer textual. Onde o AVAL-CONFERIDO for exigível, vale “prova da chamada real do Codex pelo wrapper e recibo valido” ou “dispensa literal do Ronald”. `anexo:x_1_aval.txt:1,8–10` · `CLAUDE.md:239–242`

## 24/12 02:03 · sessao 03d7f0b2d0fb · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code executar test_ruff_zero | onde: app/core/tests/test_supervisao_campo.py:234

```diff
@@ app/core/tests/test_supervisao_campo.py:234 @@
-        posto = self.posto('Centro', praca=self.londrina)
+        self.posto('Centro', praca=self.londrina)
```

LEI-AKITA: origem=app/core/tests/test_supervisao_campo.py:234, testemunha=app/core/tests/test_contract_esmeril.py:24, RED=test_ruff_zero, quem-mais-le=nenhum, juizes novos=0, padrao=single source of truth (app/docs/PLANO-PADROES.md:55).

Ruff 0.17.4 executado diretamente mostrou F841 na base e passou na cópia. O contrato via Django e a versão fixada 0.16.4 ficam [nao verificado]. app/core/tests/test_contract_esmeril.py:23, app/requirements.txt:34.

AST e `git diff --check` passaram. O diff tem uma linha trocada, `find app -name __pycache__` saiu vazio e há zero mutantes novos. app/core/tests/test_supervisao_campo.py:234.

## 24/12 02:02 · sessao 3ecec92d2556 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: rodar recorte com M6/M7, suíte inteira e comparação na sombra | onde: CLAUDE.md:175 [nao verificado]

1. **Escopo.** O diff fornecido contém só D-6/D-7 e seus testes. Os cinco hashes conferem. A fila por causa está fora do diff e não encontrei import, parâmetro, teste ou texto dependente de D-1 a D-5. Comparação independente com a main [nao verificado], pois a cópia veio sem `.git`. `x_1_diff.patch:1` `app/chamados/services/fila_por_causa.py:139`
2. **Leitores.** Nenhum leitor encontrado em `app/`, `bin/` ou `mensageria/` passa a mostrar vazio, zero ou erro pela omissão. A mensageria dispensa a chave, Python mantém o contador por padrão e o GET o inclui com `?sem_dia=1`. `mensageria/nucleo/ferramentas.py:1155` `app/chamados/services/fila.py:88` `app/api/views_mensageria.py:686`
3. **Carga.** O `only()` cobre todos os campos lidos de cada chamado, inclusive `celula_id` pela junção e `colaborador_id` explícito. **Fila → ESMERIL de desempenho:** o fallback preexistente por timestamp ainda consulta por chamado. Frequência real e paridade de ordem e exemplos [nao verificado], pendentes da sombra. `app/chamados/services/juizes_do_dia.py:92` `app/chamados/juizes.py:102` `app/chamados/juizes.py:158` `app/chamados/juizes.py:233` `app/ponto/turnos.py:3170` `app/chamados/models.py:120`
4. **Escrita.** Nenhum caminho novo para `get_user_sistema()`. O caminho antigo por `respostas_sem_veredito()` permanece na fila por causa. `app/chamados/services/juizes_do_dia.py:95` `app/chamados/services/fila_por_causa.py:225` `app/chamados/juizes.py:1405`
5. **Provas.** Nos mesmos bytes, R4 e R5 falham no RED. M6 cai em R5 pela chamada indevida e M7 cai em R4 por `7 != 2` consultas. Execução na cópia reduzida [nao verificado]. `x_2_provas.txt:3` `x_2_provas.txt:4` `x_2_provas.txt:5`

## 24/12 01:59 · sessao 17467e4ca7ee · IA-LEITURAS-LENTAS · leitura · origem=Code

RESUMO: achado | o admin pode deixar `sistema` ausente e o lote pode recriá-lo pela leitura | proximo: reduzir a D-6 e D-7 | onde: app/chamados/services/fila_por_causa.py:150

1. **Mesma classe? Sim.** x₂ diz “Se `sistema` faltar, o `get_or_create` preexistente pode criar o usuário pelo GET”. x₁ mantém o bloqueio porque “a proteção contra renomear `sistema` nessa porta [nao verificado]”. `x_2_laudo_v1.md:6` `x_1_laudo_v2.md:7`

2. **A main já chega lá.** O GET do assistente, o badge a cada cinco minutos e o pré-fechamento passam por `particionar`. Na main, `_gaveta_de` chama `respostas_sem_veredito`. Resposta sem veredito e sem materialização passa por `dias_trancados` e, com tranca viva, `fechado_em` e memo frio, chega a `_admin_tocou_o_dia_depois` e `get_user_sistema`. A sessão erra se tratar a mudança como só volume. O lote consulta a tranca antes do filtro de resposta, então pode criar o usuário mais cedo ou numa execução em que a main nem tentaria. `app/api/views_mensageria.py:1611–1616` `app/chamados/services/fila_por_causa.py:295,379` `app/core/management/commands/lavrar_badge_navbar.py:58–65` `app/config/crons.py:411` `app/folha/management/commands/pre_fechamento.py:42–46` `x_4_fatos.txt:23–36,43–60` `app/chamados/models.py:2127–2134` `app/chamados/juizes.py:1327–1329,1373–1406`

3. **Portas de produção.**
   - **Django admin:** pode renomear com permissão de alteração, sem guarda específica encontrada para `sistema`. A exclusão exige permissão própria e pode esbarrar em referências `PROTECT`. Quantas contas podem excluir e quais referências protegem essa linha [nao verificado]. No público, sem chamados, havia 1 conta apta a editar e `sistema` ausente. No esquema com chamados, eram 10 contas e 1 `sistema` inativo. Houve 0/2 edições de usuários em geral, 0 edições de `sistema` e 0 renomes a partir dele nos dois esquemas. `Caddyfile:8–10` `app/config/urls.py:24` `app/config/settings/saas.py:26–27` `app/core/models.py:220` `x_4_fatos.txt:17–20`
   - **Produto:** `core` não apaga nem renomeia pela ficha, que exige `gerir_usuarios`, POST e alvo staff. `colaboradores` não apaga pela gestão de usuários, mas renomeia a conta vinculada ao trocar o CPF, com permissão, validação e unicidade. Vínculo de `sistema` a colaborador [nao verificado]. `app/core/views_usuarios.py:16–17,324–353` `app/colaboradores/views.py:1401–1405,1456–1478,1506–1513,1651–1682,1777–1789`
   - **Comando e migration:** `garantir_user_sistema` cria ou normaliza a conta, sem apagar ou renomear. A migration semeia a conta e o reverso é um no-op. Após um renome, o primeiro outro chamador que alcançar `get_user_sistema` recria o mesmo **nome**, com outro PK, com ou sem a obra. Qual chegaria primeiro [nao verificado]. `app/core/management/commands/garantir_user_sistema.py:12–47` `app/core/migrations/0003_user_sistema.py:6–25` `app/core/utils.py:17–18` `x_4_fatos.txt:62–103`

4. **Bloqueia pelo PRINCÍPIO.** A dúvida é concreta: o admin pode deixar o nome ausente e a leitura ampliada pode gravá-lo antes dos chamadores antigos. Zero renomes observados não demonstra ausência de produtor. A ocorrência real, dinheiro errado, alteração de exportada, corrupção silenciosa e irreversibilidade [nao verificado]. O caminho adicional de escrita contraria o contrato de só leitura. `CLAUDE.md:166–175` `x_3_contrato.md:38–40` `app/chamados/services/fila_por_causa.py:148–152` `app/core/utils.py:18`

5. **Portões.** x₄ registra 9/9 patches aplicáveis, 9/9 mutantes mortos e 21.651 testes verdes na cópia. Patches por extenso [nao verificado]. A comparação da fila real com zero diferenças, incluindo ordem e exemplos, e o pico de RSS das duas versões [nao verificado]. Mesmo fechados esses pontos, resta o requisito de só leitura. A suíte do que for integrado também precede o pouso. `x_4_fatos.txt:3–16,104–122` `x_1_laudo_v2.md:6,9` `x_3_contrato.md:27,38–40,48` `CLAUDE.md:175–176` [nao verificado]

6. **Impacto e saída.** A inserção direta toca **0 colabs, 0 dias e 0 minutos de folha**. O alcance indireto por competência, medido pelo juiz real, é [nao verificado]. Se a ausência de produtor fosse demonstrada, caberia como aviso simples na porta do admin, **“Conta `sistema` recriada pela consulta de toque”**. `app/core/utils.py:17–18` `app/chamados/juizes.py:1439–1441` `CLAUDE.md:169–174,250–253,264–272`

**DECIDIDO PELA LEI, §7b — B | contestável.** Com as duas voltas gastas, ficam só D-6 e D-7, com R4/R5: carga da célula no contador e `fila-idade` com `sem_dia_do_fato` sob pedido na API, mantendo o padrão integral em Python. D-1 a D-5 ficam fora. Sem volta nova. `CLAUDE.md:235–236,277–281` `x_3_contrato.md:3,11–25`

## 24/12 01:56 · sessao 174f1121125d · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: achado | proximo: rodar RED na base, mutantes e suite nas pistas | onde: app/core/tests/test_smoke_supervisao_campo.py:172

### Diff

- A tela monta os eventos da gaveta uma vez, em `DOMContentLoaded`, nas duas cascas. O lote envia a praça exibida, inclusive quando a busca começou pela pílula de um posto. `app/templates/core/config/supervisao_campo.html:67`, `app/templates/core/config/supervisao_campo.html:164`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:29`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:66`.
- A atribuição trava apenas os postos, em ordem de PK, com `FOR NO KEY UPDATE`. A situação do destinatário é lida depois. O lote recusa a operação inteira se a praça estiver ausente, for inválida ou divergir de algum posto. `estrutura.py` ficou com 23 inserções e 26 remoções. `app/colaboradores/services/estrutura.py:182`, `app/colaboradores/services/estrutura.py:206`, `app/colaboradores/services/estrutura.py:219`.
- O Desfazer restaura `valor_antes['supervisor']`. Supervisor desligado provoca recusa integral, afastado pode voltar e posto antes solto volta a ficar solto. A chave `vinculo_ativo` saiu da escrita e da leitura da trilha. `app/colaboradores/services/estrutura.py:240`, `app/colaboradores/services/estrutura.py:275`, `app/colaboradores/services/estrutura.py:292`.
- O ranking consulta `donos_dos_postos` uma vez para os postos das linhas do eixo supervisor. A gaveta conta quem está na empresa na mesma consulta que conta as pessoas ativas. Posto só com afastados aparece e entra no lote. `app/escala/services/furos_diarios.py:139`, `app/core/views_supervisao_campo.py:23`, `app/core/views_supervisao_campo.py:109`.

### RED esperado

| Caso | Falha esperada na BASE |
|---|---|
| R1 | Nas duas cascas, a inscrição dos eventos falha antes de existir o corpo da gaveta. O smoke verifica o console e a sequência de pedidos dos cinco gestos, servindo HTML das rotas reais. O último clique desfaz a retirada. O caso de desfazer o lote inteiro segue no teste da porta. `app/core/tests/test_smoke_supervisao_campo.py:126`, `app/core/tests/test_smoke_supervisao_campo.py:172`, `app/colaboradores/tests/test_porta_posto_supervisor.py:146`. |
| R2 | `pg_blocking_pids` testemunha a atribuição à espera do posto. Quando a transação que segura o posto pede o colaborador, a ordem da BASE fecha o ciclo entre as duas conexões. `app/colaboradores/tests/test_porta_posto_supervisor.py:287`, `app/colaboradores/services/feriado_do_posto.py:364`, `app/chamados/models.py:3301`. |
| R3 | A captura SQL da BASE contém a trava adicional do colaborador. O teste agora exige uma única trava de postos, por PK, e leitura simples da situação depois dela. `app/colaboradores/tests/test_porta_posto_supervisor.py:77`. |
| R4 | A BASE aceita restaurar A desligado. No subcaso de A afastado, também reativa o vínculo de um desligado no outro posto, que a tela mostrava solto. A recusa exige a frase inteira e compara os vínculos e a trilha antes e depois. `app/colaboradores/tests/test_porta_posto_supervisor.py:166`. |
| R5 | A BASE atribui três furos ao supervisor desligado. O teste espera esses furos em “(sem supervisor)”, um furo para o supervisor ativo e duas consultas. `app/colaboradores/tests/test_porta_posto_supervisor.py:259`. |
| R6 | A BASE aceita o posto movido e o lote com praça ausente ou inválida. Na pílula de um posto, falta o marcador da praça. O teste exige esse marcador, recusa sem praça e atribuição com a praça exibida. `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_supervisao_campo.py:223`, `app/core/tests/test_supervisao_campo.py:233`. |
| R7 | A BASE esconde o posto só com afastado e oferece um único posto no lote. O teste exige dois, mantendo escondido o posto só com desligado até pedir para mostrá-lo. `app/core/tests/test_supervisao_campo.py:249`. |

O teste da trilha agora compara os dicionários completos para cobrar a retirada de `vinculo_ativo`. Os testes de lote existentes passaram a enviar a praça da fixture. O teste de mudança posterior continua usando o caso em que o dono voltou ao mesmo valor depois de outro ato, para cobrar a conferência da trilha em N8. `app/colaboradores/tests/test_porta_posto_supervisor.py:41`, `app/colaboradores/tests/test_porta_posto_supervisor.py:56`, `app/colaboradores/tests/test_porta_posto_supervisor.py:191`, `app/core/tests/test_supervisao_campo.py:184`.

### Conferências e leitores

- `ast.parse` passou nos seis arquivos Python da entrega. `git diff --check` passou, o smoke novo passou na checagem de whitespace avulsa e `find app -name __pycache__` saiu vazio. Os oito patches abaixo passaram individualmente em `git apply --check` contra a cópia. `app/colaboradores/services/estrutura.py:182`, `app/core/views_supervisao_campo.py:23`, `app/escala/services/furos_diarios.py:139`, `app/colaboradores/tests/test_porta_posto_supervisor.py:77`, `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_smoke_supervisao_campo.py:172`.
- RED na BASE, verde da cópia, execução dos mutantes, suíte, cliques em produção e certificação pelo Code e pelo opus [nao verificado]. O smoke exige Chromium, conforme o molde vizinho. `app/core/tests/test_smoke_supervisao_campo.py:172`, `app/core/tests/test_smoke_chromium.py:143`.
- Página e gaveta leem `_postos`, a busca consulta `donos_dos_postos` e o ranking passa a ler esse mesmo juiz. A regra de acesso do perfil `supervisor_posto` continua no leitor próprio. O Desfazer lê a trilha por ato e a escrita de `PostoSupervisor` segue pela porta registrada. `app/core/views_supervisao_campo.py:23`, `app/core/views_supervisao_campo.py:86`, `app/core/views_supervisao_campo.py:143`, `app/escala/services/furos_diarios.py:144`, `app/colaboradores/mixins.py:221`, `app/colaboradores/services/estrutura.py:194`, `app/core/portas.py:459`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:182 e app/templates/core/config/supervisao_campo.html:67, testemunha=app/colaboradores/services/estrutura.py:141 e app/colaboradores/services/desligamento.py:27, RED=R1–R7 nas linhas da tabela, quem-mais-le=app/core/views_supervisao_campo.py:23 e app/escala/services/furos_diarios.py:144 e app/colaboradores/mixins.py:221, juizes novos=0, padrao=single source of truth

### Mutantes

**N1 — Executa o script antes de o documento terminar.** R1 espera a falha no registro dos eventos da gaveta e acusa o erro de console. `app/core/tests/test_smoke_supervisao_campo.py:172`.

```diff
diff --git a/app/templates/core/config/supervisao_campo.html b/app/templates/core/config/supervisao_campo.html
--- a/app/templates/core/config/supervisao_campo.html
+++ b/app/templates/core/config/supervisao_campo.html
@@ -64,7 +64,7 @@
 {% block scripts %}
 {{ block.super }}
 <script>
-document.addEventListener('DOMContentLoaded', function () {
+(function () {
   const pagina = document.getElementById('supervisao-campo');
   const corpo = document.getElementById('drawer-geral-corpo');
   const aviso = pagina.querySelector('[data-supervisao-aviso]');
@@ -225,6 +225,6 @@
     }
   });
   document.getElementById('drawer-geral').addEventListener('drawer:fechou', cancelarFiltro);
-}, {once: true});
+})();
 </script>
 {% endblock %}
```

**N2 — Restaura a trava do colaborador antes dos postos.** R2 testemunha a espera que dá origem ao ciclo, e R3 detecta a segunda trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:287`, `app/colaboradores/tests/test_porta_posto_supervisor.py:77`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -202,6 +202,10 @@
         ids = set(postos_ids)
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
+        if acao == _POR_SUPERVISAO:
+            from chamados.models import PerguntaDisputa
+            PerguntaDisputa.trava_na_ordem(supervisor_id)
+
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
         postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
```

**N3 — Desfaz sem conferir se o supervisor anterior foi desligado.** R4 exige a recusa integral com a frase do contrato. `app/colaboradores/tests/test_porta_posto_supervisor.py:166`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -240,7 +240,6 @@
 def _destinos_do_desfazer(eventos, donos):
     from django.db.models import Max
 
-    from colaboradores.services.desligamento import esta_desligado
     from core.models import LogAuditoria
 
     ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
@@ -248,10 +247,7 @@
     if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
            for pk, evento in eventos.items()):
         raise SupervisaoRecusada(_CONFLITO_DESFAZER)
-    destinos = {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
-    if esta_desligado(lote=set(destinos.values()) - {None}):
-        raise SupervisaoRecusada('O supervisor de antes não está mais na empresa; nada foi desfeito.')
-    return destinos
+    return {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
 
 
 def _gravar_supervisao(destinos, donos, *, restaurando):
```

**N4 — Restaura a leitura do vínculo ativo bruto no ranking.** R5 cobra os furos de um vínculo com desligado em “(sem supervisor)”. `app/colaboradores/tests/test_porta_posto_supervisor.py:259`.

```diff
diff --git a/app/escala/services/furos_diarios.py b/app/escala/services/furos_diarios.py
--- a/app/escala/services/furos_diarios.py
+++ b/app/escala/services/furos_diarios.py
@@ -137,20 +137,17 @@
                 'colabs': 1, 'dias': r['dias'], 'prev': r['prev'], 'fur': r['fur'], 'orf': r['orf'],
                 'pct': round(100.0 * r['fur'] / r['prev'], 1) if r['prev'] else 0.0} for r in rows]
     elif eixo == 'supervisor':
-        from colaboradores.services.estrutura import donos_dos_postos
-
-        rows = list(base.values('colaborador__posto_id').annotate(
-            prev=Sum('marcos_previstos'), fur=Sum('marcos_furados'), colabs=Count('colaborador_id', distinct=True)))
-        donos = donos_dos_postos({r['colaborador__posto_id'] for r in rows})
+        from colaboradores.models import PostoSupervisor
+        sup = {}
+        for ps in PostoSupervisor.objects.filter(ativo=True).select_related('supervisor'):
+            sup.setdefault(ps.posto_id, []).append(ps.supervisor)
+        rows = base.values('colaborador__posto_id').annotate(prev=Sum('marcos_previstos'), fur=Sum('marcos_furados'), colabs=Count('colaborador_id', distinct=True))
         agg = {}
         for r in rows:
-            dono = donos.get(r['colaborador__posto_id'])
-            k = dono.pk if dono else 0
-            a = agg.setdefault(k, {'chave': k, 'nome': dono.nome if dono else '(sem supervisor)',
-                                   'colabs': 0, 'prev': 0, 'fur': 0})
-            a['colabs'] += r['colabs']
-            a['prev'] += r['prev'] or 0
-            a['fur'] += r['fur'] or 0
+            for s in sup.get(r['colaborador__posto_id'], []) or [None]:
+                k = s.id if s else 0
+                a = agg.setdefault(k, {'chave': k, 'nome': s.nome if s else '(sem supervisor)', 'colabs': 0, 'prev': 0, 'fur': 0})
+                a['colabs'] += r['colabs']; a['prev'] += r['prev'] or 0; a['fur'] += r['fur'] or 0
         out = list(agg.values())
         for a in out:
             a['pct'] = round(100.0 * a['fur'] / a['prev'], 1) if a['prev'] else 0.0
```

**N5 — Aceita lote sem conferir a praça.** R6 cobra 409 para posto movido ou praça inválida ou ausente, inclusive na busca de um posto. `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_supervisao_campo.py:223`, `app/core/tests/test_supervisao_campo.py:233`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -205,8 +205,6 @@
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
         postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
-        if so_sem_supervisor and (not praca_id or any(posto.praca_id != praca_id for posto in postos)):
-            raise SupervisaoRecusada('Um posto mudou de praça. Confira os postos novamente.')
         if len(postos) != len(ids) or any(not posto.ativo for posto in postos):
             motivo = _CONFLITO_DESFAZER if eventos else 'Um posto não está mais ativo.'
             raise SupervisaoRecusada(motivo)
```

**N6 — Volta a usar apenas pessoas ativas para decidir se o posto está vazio.** R7 exige o posto só com afastado na gaveta e no lote. `app/core/tests/test_supervisao_campo.py:249`.

```diff
diff --git a/app/core/views_supervisao_campo.py b/app/core/views_supervisao_campo.py
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -12,7 +12,6 @@
 from colaboradores.mixins import tem_acao
 from colaboradores.models import Colaborador, Posto
 from colaboradores.services import estrutura
-from colaboradores.services.desligamento import esta_desligado
 from core import filtro
 from core.busca import qs_colaborador
 
@@ -22,11 +21,7 @@
 
 def _postos():
     postos = list(Posto.objects.filter(ativo=True).select_related('empresa', 'praca')
-                 .annotate(
-                     pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')),
-                     pessoas_na_empresa=Count('colaboradores', filter=~esta_desligado(
-                         filtro=True, relacao='colaboradores')),
-                 )
+                 .annotate(pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')))
                  .order_by('praca__nome', 'praca_id', 'nome', 'empresa__razao_social', 'pk'))
     donos = estrutura.donos_dos_postos([posto.pk for posto in postos])
     nomes = Counter(posto.nome.casefold() for posto in postos)
@@ -106,7 +101,7 @@
         entradas.pop('praca', None)
     praca = pracas.get(praca_id)
     vazios = request.GET.get('vazios') == '1'
-    visiveis = [linha for linha in linhas if vazios or linha['posto'].pessoas_na_empresa]
+    visiveis = [linha for linha in linhas if vazios or linha['posto'].pessoas]
     leitor = {'nome': lambda linha: linha['posto'].nome}
     por_nome = filtro.aplicar(visiveis, {k: v for k, v in entradas.items() if k != 'praca'}, leitor)
     contagens = Counter(linha['praca'].pk for linha in por_nome)
```

**N7 — Retira `select_for_update` dos postos.** R3 exige `FOR NO KEY UPDATE`, e R2 exige que a atribuição espere a transação que segura o posto. `app/colaboradores/tests/test_porta_posto_supervisor.py:77`, `app/colaboradores/tests/test_porta_posto_supervisor.py:287`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,7 +203,7 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = list(Posto.objects.filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
         if so_sem_supervisor and (not praca_id or any(posto.praca_id != praca_id for posto in postos)):
             raise SupervisaoRecusada('Um posto mudou de praça. Confira os postos novamente.')
```

**N8 — Ignora mudanças posteriores ao ato.** O teste de Desfazer antigo exige recusa integral mesmo quando o dono voltou ao valor anterior após outros atos. `app/colaboradores/tests/test_porta_posto_supervisor.py:191`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -214,7 +214,7 @@
         postos_ids = [posto.pk for posto in postos]
         donos = {pk: dono.pk for pk, dono in donos_dos_postos(postos_ids).items()}
         if eventos:
-            destinos = _destinos_do_desfazer(eventos, donos)
+            destinos = _destinos_do_desfazer(eventos)
         elif acao == _POR_SUPERVISAO:
             if not Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists():
                 raise SupervisaoRecusada('O colaborador precisa estar ativo para receber postos.')
@@ -237,17 +237,9 @@
     return ato
 
 
-def _destinos_do_desfazer(eventos, donos):
-    from django.db.models import Max
-
+def _destinos_do_desfazer(eventos):
     from colaboradores.services.desligamento import esta_desligado
-    from core.models import LogAuditoria
-
-    ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
-                   .values('objeto_id').annotate(ultimo=Max('pk')).values_list('objeto_id', 'ultimo'))
-    if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
-           for pk, evento in eventos.items()):
-        raise SupervisaoRecusada(_CONFLITO_DESFAZER)
+
     destinos = {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
     if esta_desligado(lote=set(destinos.values()) - {None}):
         raise SupervisaoRecusada('O supervisor de antes não está mais na empresa; nada foi desfeito.')
```

## 24/12 01:54 · sessao 6d996a9ac5d0 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: esclarecer a proteção de `sistema` no admin, conferir os patches M1–M7 e comparar a fila real na sombra com pico de RSS | onde: app/config/urls.py:24

1. **Selo curado.** A API antiga, a partição antiga e a lista voltaram byte a byte à base `f93cf25ca`. O selo detecta 6 pontos de relógio solto na API e 1 na partição. O arquivo do contador conserva o R4 da volta 1. `app/core/tests/test_selo_teste_sem_relogio.py:28–45` `app/core/tests/testes_sem_relogio.txt:11,81` `app/chamados/tests/test_e0_juizes_contador.py:153–171`
2. **Relógio.** As duas classes entram no patch antes de `super().setUpClass()`. `enterClassContext` registra a restauração mesmo se o setup falhar. O patch cobre `localdate()` sem argumento e os `auto_now_add` exercitados. O GET da fixture só envia o token. Relógio residual em metadados internos de `User`, sessão ou SQL [nao verificado]. `app/api/tests/test_api_mensageria_fila_idade.py:10–13` `app/chamados/tests/test_fila_por_causa_em_lote.py:17–20` `app/api/tests/test_api_mensageria_fila.py:27–49` `/usr/lib/python3.12/unittest/case.py:458–466`
3. **Casos preservados.** Comparei os corpos por AST. Os 11 casos movidos mantêm as asserções, o R4 fica no lugar e as duas bases importadas só têm fixtures e auxiliares. `app/api/tests/test_api_mensageria_fila_idade.py:15–45` `app/chamados/tests/test_fila_por_causa_em_lote.py:77–180` `app/api/tests/test_api_mensageria_fila.py:23–49` `app/chamados/tests/test_fila_por_causa.py:90–121`
4. **Produção idêntica à volta 1, byte a byte.** Segue o laudo sobre eleição, falha propagada, leitores, memória do Core e pré-fechamento. Paridade real e pico de RSS [nao verificado]. **Fila 1:** conferir ordem em empate e exemplos do contador na sombra, ambos preexistentes. `x_6_delta_da_volta_2.patch:1` `x_5_laudo_da_volta_1.md:10–16`
5. **Bloqueio 2 mantido por dúvida.** `get_or_create` consulta mesmo com `sistema` presente e só insere na ausência. A sonda dá 1 usuário às 01:27. O ramo é preexistente, mas o lote ampliou seu alcance a perguntas datadas sem resposta em competência trancada. O Django admin é uma porta de produção para edição de usuários. A proteção contra renomear `sistema` nessa porta [nao verificado]. Outro caminho de gravação próprio da leitura [nao verificado]. A ausência de produtor ficou em aberto pelo PRINCÍPIO. `Caddyfile:8–10` `app/config/urls.py:24` `app/chamados/services/fila_por_causa.py:148–152` `app/chamados/juizes.py:1403–1406` `app/core/utils.py:6–18` `CLAUDE.md:166–171`
6. **Mordida conferida.** Os cinco RED e M1–M7 falham nas asserções esperadas. M4 morde por consultas. M8 morde pelos dois lados da lista. M9 morde pela lista correta com os arquivos antigos ainda ocultando o relógio. Controle com 102 verdes e inteira com 21.651 verdes no hash. `x_3_provas.txt:3–13,35` `app/core/tests/test_selo_teste_sem_relogio.py:66–74`
7. **PRONTO.** AST, `git diff --check` e ausência de `__pycache__` conferidos. Falta conferir os sete patches por extenso e o `git apply --check` de cada um [nao verificado]. `x_2_contrato.md:27,48–49`

Uma janela de leitura excedeu o limite pedido. `app/chamados/juizes.py:1300–1459`

## 24/12 01:50 · sessao 9ef7456eecd1 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência do item (1) | onde: app/docs/CORTES.md:1118

**1. Despacho das três leituras.** O item (1) manda ao Opus dois verificadores de volta e uma leitura de tabela. O `CODEX-SO-CONSTROI-V2` ainda reserva ao Codex “o verificador de volta, cuja triagem o B3 conta pelo recibo do wrapper” e proíbe “verificador Opus no lugar do verificador Codex de volta”. O item 5 exige `CODEX_PAPEL=verificador` antes de declarar pronto e registra a triagem “por CHAMADA”. A guarda recusa a triagem “sem sidecar [...] do wrapper”. Isso impede a substituição de um verificador de volta. `anexo:x_1_aval.txt:3` · `anexo:x_2_avais_citados.txt:39–46` · [CORTES.md:1113](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/docs/CORTES.md:1113) · `.claude/skills/cura-e-selos/SKILL.md:38–50` · `bin/disjuntor.py:1701–1708`

Para a tabela, o DESPACHO diz “CODEX (primeiro, sempre)” e permite “SONNET em subagente SO para leitura, censo ou sonda com rc LIMITE (75) ou falha do Codex”, com `model: sonnet`, papel, obra e despacho no RELATO citando o motivo. RAIAS 3 permite agente com `PAPEL: verificar`, no modelo da sessão, e diz “Leitura, censo, sonda e espera em subagente sao recusadas”, remetendo à exceção do item 2. Chamar a leitura da tabela de `verificar` deixa o trabalho pedido igual. O `CODEX-ASSUME` atribui a “verificacao FINAL pelo Codex verificador” à mão dupla e preserva o Opus final onde exigido. A ressalva do aval sobre as finais cabe nesse rito. `CLAUDE.md:293–300,325–338,357–358` · `.claude/skills/cura-e-selos/SKILL.md:55–57` · `anexo:x_1_aval.txt:3`

**2. Espera e cura.** Os itens (2) e (3) convivem com as regras citadas. VAGA-NUNCA-OCIOSA manda puxar quando há “vaga de construtor Codex livre”. O `CODEX-ASSUME` manda preencher as vagas disponíveis antes de esperar. A leitura aplicável é preencher as vagas quando o Codex puder receber chamadas e, durante `LIMITE`, seguir com pista, bateria, pouso com prova e sonda já escrita nos ritos próprios. No estado medido, “nenhum rc LIMITE vivo”. `anexo:x_1_aval.txt:3–5` · `anexo:x_3_estado.md:5` · `.claude/skills/fila-e-dossie/SKILL.md:16–24` · `CLAUDE.md:175–178`

A PARADA 3 exige “Codex leitura” nos gatilhos do LAÇO e deixa a obra “sem construtor novo” até a decisão. A ENTRADA (5) manda que, “Estourado o teto”, o LAÇO escolha “so entre reduzir ao que cabe no teto ou encerrar”. **Fila de redação:** “a cura espera” se lê como espera pela decisão do Codex, com nova cura somente quando o rito e o teto permitirem. “Laudo ja dado pelo opus nao se refaz” preserva o laudo entregue. A verificação Codex exigida pelo portão continua sendo uma entrega própria. `CLAUDE.md:216–233,277–281` · `anexo:x_1_aval.txt:5–6` · `anexo:x_2_avais_citados.txt:41–46`

**3. Corte citado.** Sim, o item (4) é o da troca de conta. Ele diz “Uma linha no topo do RELATO me pede a troca da conta” e também manda a leitura esperar, afasta o Sonnet e prevê relançar só o que caiu. Ronald retirou o item (4) inteiro e escreveu “os outros itens seguem”. Sobram a devolução das leituras ao Codex no (1), o despacho e a colheita pela sessão no (3) e, no (2), “nao abre agente opus novo alem da leitura final onde ela e exigida e do que so o opus constroi”. O mesmo (2) deixa terminar o agente já aberto. A regra vale também para **um** agente novo por vez e impede o despacho do item (1), mesmo para trabalho que dispense o B3. `anexo:x_1_aval.txt:1,3` · `anexo:x_2_avais_citados.txt:56,59–65`

**4. Omissões.**

- **QUEIMA-OPUS:** confere a retirada de 23/12 às 23:33. O estado vivo é mais preciso que “o item de leitura [...] ja saiu”: o corte consta como “encerrado” pelo fim dos verificadores Opus em paralelo. A cópia ainda o mostra “em curso”. Vale o estado do anexo. `anexo:x_1_aval.txt:11` · `anexo:x_2_avais_citados.txt:3,60` · `app/docs/CORTES.md:1036–1037`
- **CODEX-SO-CONSTROI-V2:** confere a retirada do item (2) às 23:33. O V2 segue “em curso ate 26/12 18:58, menos o item (2)”. O motivo do OMITI deixa de fora justamente a parte que muda o veredito: o item (1) e a proibição expressa de substituir o verificador de volta continuam vivos. `anexo:x_2_avais_citados.txt:39–46,59` · `app/docs/CORTES.md:1112–1118`
- **CODEX-SO-CONSTROI original:** confere. Está “substituido inteiro” pelo V2. `anexo:x_2_avais_citados.txt:22,40` · `app/docs/CORTES.md:1087`
- **ESCALADA-OPUS-SUSPENSA**, viva até 30/12 às 18:00, faltou no OMITI. Para a regra das três voltas, manda “a obra vai a decisao do LACO no Codex e o opus olha so na leitura final”. Preserva um agente para o **mapa da causa A**, “so se a causa A for abrir”. Essa autorização tem objeto próprio. A tabela nomeada no item (1) ainda aguardava medição, e a abertura da causa A está [nao verificado]. `anexo:x_1_aval.txt:3,11` · `anexo:x_2_avais_citados.txt:73–76` · `anexo:x_3_estado.md:4` · `app/docs/CORTES.md:1223,1231`

**5. Alcance e estado medido.** O verificador da volta 2 de GESTAO-DE-CAMPO **espera o Codex** se houver `LIMITE`. O texto nomeia “o verificador da volta 1 [...] (verif_postos1d)” e condiciona o envio a “so se o Codex nao as tiver entregue”. Essa volta já foi entregue às 01:42, `rc=0`, com seis bloqueios apontados e quatro confirmados. O construtor da volta 2, última do teto, abriu às 01:45. Pela LEI-AKITA 9, “ESCOPO DO AVAL E' LITERAL”, a nova volta fica fora da lista. `verif_v2` da IA-LEITURAS-LENTAS estava armado e ainda não tinha aberto. A tabela da DIA ainda esperava a medida na sombra, depois das baterias. `anexo:x_1_aval.txt:3–4` · `anexo:x_3_estado.md:1–5` · `CLAUDE.md:31` · `app/docs/LEIS.md:62`

**6. Pétrea.** Nenhum item pede alteração de código, hook, portão, skill ou `CLAUDE.md`. O texto diz “Conduta, sem obra e sem mudar codigo, hook, portao ou dial” e pede duas linhas no RELATO. A divergência é de despacho e de prova exigida. A conferência textual pelo Opus, prevista no aval em caso de limite, pode produzir um parecer. Onde o `AVAL-CONFERIDO` for exigível, o verde exige “prova da chamada real do Codex pelo wrapper e recibo valido” ou dispensa literal do Ronald. `anexo:x_1_aval.txt:1,7–9` · `CLAUDE.md:239–242,344–354` · `bin/disjuntor.py:3721–3726`

## 24/12 01:42 · sessao 9428ca18f8d4 · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: volta 2, pistas, pouso e cinco cliques de Ronald | onde: app/templates/core/config/supervisao_campo.html:212

1. **Tela.** A entrada está no lugar, e o HTML traz cartões, barra, quadro de 0/12/216, grupos, filtros e lote. Nas duas cascas, porém, o script roda antes de existir `drawer-geral-corpo`. O clique da página pode abrir a gaveta, mas o registro dos eventos dela quebra. Busca, filtros e os cinco gestos ficam sem funcionar pelo navegador. `app/templates/core/config/hub.html:14–17`, `app/core/tests/test_supervisao_campo.py:81–102`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:50–88`, `app/templates/core/config/supervisao_campo.html:64–73,211–226`, `app/templates/base.html:402–416`, `app/templates/base_app.html:142–154`.
2. **Deadlock novo com feriado.** Atribuir segura o colaborador e espera o posto. A propagação da marca de feriado segura esse posto e, se o vínculo do mesmo colaborador tem cobrança viva na janela, a regeneração pede a trava desse colaborador. `NO KEY UPDATE` permite a referência por FK nos caminhos de vínculo, batida e transferência, mas não evita esse ciclo entre duas travas de escrita. `app/colaboradores/services/estrutura.py:205–211`, `app/colaboradores/services/feriado_do_posto.py:321–326,364–372`, `app/colaboradores/services/vinculo.py:993–1009`, `app/ponto/portas/celula.py:286–298`.
3. **Desfazer reativa vínculo de desligado em silêncio.** Se A perdeu o posto para B e depois foi desligado, desfazer pode reativar a linha de A e responder “Mudança desfeita”. O quadro mostra posto solto, mas o ranking passa a atribuir a A os furos existentes. O ranking já lia o `ativo` bruto. Esta volta passa a produzir o estado divergente. Emissão de cobrança nova [nao verificado]. `app/colaboradores/services/estrutura.py:150–156,246–251,270–296`, `app/core/views_supervisao_campo.py:162–164`, `app/escala/services/furos_diarios.py:139–153`.
4. **O vínculo muda acesso efetivo.** Um `supervisor_posto` ganha ou perde os postos e seus colaboradores ao atribuir, tirar ou desfazer, mesmo sem alteração de perfil, grupo ou permissão. O teste fotografa esses cadastros e não mede o acesso resultante. A existência desse perfil em produção [nao verificado]. `x_4_aval.txt:9`, `app/colaboradores/mixins.py:221–226,258–260`, `app/colaboradores/tests/test_porta_posto_supervisor.py:188–217`.
5. **Lote aceita posto que saiu da praça.** A trava rejeita posto inativado ou que ganhou dono, com recusa integral. O POST manda só os IDs e o supervisor. Um posto que mudou de praça e segue ativo e solto entra no lote, assim como um ID acrescentado que satisfaça essas duas condições. A gaveta também chama de vazio o posto que só tem pessoas em férias ou afastadas. `app/core/views_supervisao_campo.py:23–26,103–122,169–173`, `app/colaboradores/services/estrutura.py:210–224`, `x_4_aval.txt:6`.
6. **Escopo e busca.** As seis rotas exigem `gerir_usuarios` na própria view, como o hub. As três escritas exigem POST e CSRF. A nova tela lê postos e pessoas sem cerca por empresa e aceita cruzar empresas na gravação. As listas de cadastro também são globais para quem tem suas ações próprias, e o seletor de empresa das Configurações omite inativas e diagnóstico. A busca geral já confirma CPF e matrícula para `staff`. A nova busca confirma a associação pelo resultado, sem devolver o CPF cadastrado, inclusive para não `staff` com `gerir_usuarios`. Quem reúne essas permissões em produção [nao verificado]. `app/core/views_config.py:12–13,31–36,483–488`, `app/core/views_supervisao_campo.py:22–38,81–86,128–173`, `app/colaboradores/views.py:797–813,1167–1185`, `app/colaboradores/queries.py:78–87`, `app/core/views.py:87–103`, `app/core/busca.py:129–149`.

**Concorrência e trilha.** Os postos em ordem de PK serializam atribuir × tirar, atribuir × desfazer e dois desfazeres. Enquanto o desfazer espera, outro ato pode mudar o dono e acrescentar trilha. Depois da trava, ele relê dono e último evento e recusa o lote inteiro, inclusive uma segunda tentativa. Atribuir e desligar o destinatário se serializam pela trava do colaborador. Tirar e desfazer deixam a situação mudar entre a leitura e a escrita. O UUID permite a qualquer autorizado desfazer ato de outro usuário, sem prazo enquanto for o último. O navegador não escolhe subconjunto. Se faltarem linhas na trilha, o código não tem como detectar a falta. As três escritas reais passam pela porta registrada e gravam ator, posto e antes/depois via `evento(estrito=True)` no mesmo atomic. O MAPA conta chamadas literais na view. `app/colaboradores/services/estrutura.py:171–251,301–311`, `app/colaboradores/services/desligamento.py:155–185`, `app/core/portas.py:459`, `app/core/portas_da_tela.py:132–150`.

**Leitura e apresentação.** Página, quadro, gaveta, contagens e escrita usam `donos_dos_postos`. Página e gaveta consultam em lote, a busca carrega empresa junto e a atribuição não consulta posto a posto fora da trilha. O JS prevê botão travado com texto de progresso, usa `data-*` e dispensa diálogos nativos. O “ja” sem acento é literal do contrato, não do aval. Celular estreito [nao verificado]. `app/core/views_supervisao_campo.py:22–58,85–122,132–148`, `app/core/busca.py:128`, `app/colaboradores/services/estrutura.py:263–297`, `app/templates/core/config/supervisao_campo.html:153–201`, `x_2_contrato.md:14`, `x_4_aval.txt:3–10`.

**Provas e fila.** O anexo registra suite verde com 21.666 testes, dois RED no recorte e 13 mutantes com falhas. **M3 também morde**: o `refresh_from_db()` exige a mesma linha e o desfazer recusa porque ela sumiu. O erro no teste de perfis é consequência dessa recusa, não prova sobre permissões. **Fila 1, pistas:** corrigir o placar que marcou M3 vivo. Os casos básicos do aval têm teste de servidor. Faltam o gesto no navegador, a corrida com feriado e a mudança de praça entre exibição e POST. O RED das duas catracas, o pouso e os cinco cliques [nao verificado]. `x_3_provas.txt:2–18,51–67`, `app/colaboradores/tests/test_porta_posto_supervisor.py:115–163,216,235`, `app/core/tests/test_supervisao_campo.py:63–79,151–202`, `x_4_aval.txt:10`.

## 24/12 01:33 · sessao c621c3f6b45f · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: encerrar esta volta pelo caminho novo de verde falso | onde: bin/tentativa.py:134

## Bloqueios

1. **O pai pode trocar o código da porta pelo de outro processo.** A porta sai 1 e o pai a colhe, guardando 1. Um descendente mantém a tentativa viva. Se um processo criado depois herdar o PID já liberado da porta, tornar-se órfão, for adotado pelo pai e sair 0, o laço grava 0 por cima do 1. Quando `waitpid` enfim disser que acabaram os filhos, o pai devolve 0. Com `success/exited/0`, tanto `estado` quanto `lanca` dão verde. Segurar o `Popen` evita a coleta antecipada pelo Python, mas a comparação por PID continua valendo depois que o próprio pai colheu a porta. A base executava a porta diretamente, e nenhum dos buracos numerados cobre essa troca. Ocorrência na VM [nao verificado]. O caminho novo e a dúvida que ele abre acionam o encerramento do aval. `bin/tentativa.py:73–75,99–121,124–136,156–168`, `48cb5f056:bin/tentativa.py:141–146`, `bin/tests/test_suite_pouso_na_pista.sh:58–59`, `x_2_desenho.md:214–229`, `x_3_aval_0115.txt:4–6`, `CLAUDE.md:166–171`.
2. **B5 ainda segura o pouso pelo pronto.** O anexo relata os 19 casos, os defeitos plantados, `impacto=0` e `mundo=0`. A inteira da árvore e o verde da bateria de host completa estão [nao verificado]. O anexo também traz a saída da prova preliminar. A guarda dos dois scripts pedida no item (1) está [nao verificado]. A semana de uma porta passou para depois do pouso e é portão do orquestrador. Este bloqueio é de pronto. A condição de encerramento vem do achado 1. `x_4_provas.txt:1–2,30–66`, `bin/suite_impacto_host.sh:38,89–90`, `x_3_aval_0115.txt:3,6–7`, `CLAUDE.md:166–175`.

## Verde, sinais e memória [nao verificado]

Na tabela, **vermelho** significa `estado=vermelho` quando há fechamento. Se a unidade cai e o gancho deixa apenas `abriu`, o estado é `sem fim` e `lanca` devolve 90. A coluna de escopo segue os buracos numerados do desenho. `bin/tentativa.py:83–121,163–168`, `x_2_desenho.md:214–229`.

| Sequência | Veredito | Fora de escopo |
|---|---|---|
| Porta sai 0, filho continua e termina normalmente | **Verde** depois da espera. C17 exige filho vivo após a coleta da porta, uma linha antes de liberá-lo e fechamento após a marca do filho. `bin/tentativa.py:124–136`, `bin/tests/test_tentativa.sh:161–167,247–254`, `x_4_provas.txt:48,54`. | Nenhum. `x_2_desenho.md:214–229`. |
| `stop`, TERM ou KILL antes de a porta nascer | Se atingir o pai já vivo, **vermelho** com fechamento `killed`. Se o lançamento for cancelado sem fechamento, `sem fim`. A ordem exata no nascimento, inclusive um sinal que chegue sem processo-alvo, está [nao verificado]. `bin/tentativa.py:73–75,99–121,124–127,143–162`. | Nenhum. `x_2_desenho.md:214–229`. |
| `stop`, TERM ou KILL com a porta viva | **Vermelho** nas provas de principal vivo. TERM e `stop` podem dar `success/killed/TERM`, KILL deu `signal/killed/KILL`. Na cópia, C2/C3 esperam a unidade ativa, o que por si só não prova que o `Popen` já ocorreu. `bin/tests/test_tentativa.sh:52–63,169–181`, `x_4_provas.txt:37–38,58–60`. | Nenhum. `x_2_desenho.md:214–229`. |
| Porta colhida em 0, filho vivo, `stop`, TERM ou KILL | **Vermelho** nos três ramos de C16. O teste espera o PID da porta desaparecer e o filho continuar vivo, depois exige `lanca=90`, estado vermelho e fim cru por sinal. `bin/tests/test_tentativa.sh:161–178,246`, `x_4_provas.txt:47,55–57`. | Nenhum. Matar deliberadamente **só** o filho é o nº 13. `x_3_aval_0115.txt:8`, `x_2_desenho.md:229`. |
| `stop`, TERM ou KILL quando o pai já está saindo, após colher todos | **Vermelho** se o sinal determinar o fim do pai. **Verde legítimo** se todos já terminaram e o pai concluiu com 0 antes de a intervenção surtir efeito. O desempate exato na VM está [nao verificado]. `bin/tentativa.py:73–75,124–136,156–165`. | Nenhum. `x_2_desenho.md:214–229`. |
| OOM mata o filho com o pai vivo e a porta já em 0 | **Vermelho** no caso medido. O aval relata três verdes falsos com `continue` e três `oom-kill` com `stop`. A cópia fixa `OOMPolicy=stop` na unidade e C18 exige `oom-kill`. `x_3_aval_0115.txt:2,4`, `bin/tentativa.py:156–157`, `bin/tests/test_tentativa.sh:256–259`, `x_4_provas.txt:25,49`. | Nenhum. `x_2_desenho.md:214–229`. |
| OOM mata a porta ou o próprio pai | **Vermelho pela leitura**, com o fim registrado. Porta morta por KILL rende 137 ao pai se ele completar a coleta. Pai morto por KILL tem fim por sinal. `oom-kill` também basta para rejeitar verde. A vítima exata, o trio cru e a presença do gancho nesses dois ensaios estão [nao verificado]. `bin/tentativa.py:73–96,124–136,156–159`. | Nenhum. `x_2_desenho.md:214–229`. |
| Filho troca de grupo de processos ou sessão, ou um neto fica órfão | **Verde** após término normal com porta 0. A espera usa qualquer filho adotado e independe de grupo ou sessão. Enquanto houver descendência viva, o pai espera. Ensaio específico com troca de sessão ou neto órfão [nao verificado]. `bin/tentativa.py:124–136,156–157`, `bin/tests/test_tentativa.sh:161–167,261–278`. | Nenhum para grupo, sessão ou orfandade. Trabalho na pista e contêiner que sobrevive ao cliente são os nº 4 e 5. `x_2_desenho.md:218–219`. |
| Filho sai com código diferente de 0 depois da porta em 0 | **Verde** se o resultado da unidade for `success`. O pai descarta o status comum dos outros filhos. O aval manda esperar todos e devolver o código **da porta**. A base também podia fechar em verde nessa sequência. Se a porta engoliu uma falha que era dela, cabe o nº 9. A saída autônoma não zero de um filho não tem item próprio. Ensaio na VM [nao verificado]. `bin/tentativa.py:124–136,163–168`, `48cb5f056:bin/tentativa.py:141–150`, `x_3_aval_0115.txt:4`, `x_2_desenho.md:223,229`. |

## Pai, fim cru e leitores

- `prctl` com retorno de erro dá 90 antes de criar a porta. Se `Popen` levantar `OSError` ou `ValueError`, `main` imprime o erro e devolve 90. Na rota de `lanca`, o executável é `/bin/bash`. Se o Bash abrir e falhar ao ler o script, vale a saída do Bash. Pasta de trabalho inexistente é outra situação. C6 exige `sem fim`, uma linha e rc 90. Depois de `--`, argumentos com hífen seguem como elementos da lista até a porta. Sem o separador exigido, o parser rejeita a chamada. `bin/tentativa.py:124–128,150–162,198–216`, `bin/tests/test_tentativa.sh:194–197,261–275`.
- Na saída normal do laço, o pai espera até `waitpid(-1)` indicar ausência de filhos. Um descendente que não termina pode segurar o verbo `pai` direto indefinidamente. Na unidade há `RuntimeMaxSec` e uma fase de parada configurada em 60 s. C9 mede o teto com descendente vivo. O caso novo de perda do código está no bloqueio 1. `bin/tentativa.py:124–136,156–157`, `bin/tests/test_tentativa.sh:211–214`.
- O fim cru agora é o do pai. Uma porta morta isoladamente por KILL, com o pai sobrevivendo até concluir, passa de `killed/KILL` para `exited/137`. O mapeamento é `128+sinal`. Continua vermelho, mas `codigo_saida` passa de 90 para 137 nessa sequência. Quando o próprio pai é morto por sinal, o fim pode continuar `killed` e o rc fica 90. A regra do verde continua exigindo os três campos. A porta que sai 75 normalmente continua dando `sem vez`, rc 75 em `lanca` e rc 1 em `estado`. `codigo_saida` examina forma e código, inclusive quando `resultado` traz outra causa. `48cb5f056:bin/tentativa.py:82–95,141–146`, `bin/tentativa.py:73–121,124–136,156–168`, `bin/tests/test_tentativa.sh:199–202`, `x_4_provas.txt:42`.
- **B2** segue possível pelo verbo público `fechou`. A invocação não é vinculada à unidade. É o nº **11**, fora do escopo literal do aval. **B3** está curado na sequência do laudo, pelos três ramos de C16 e pela prova preliminar. **B4** está fora pelo nº **12** para o 71. Para 2 e 3, a diferença de vocabulário persiste e fica com o leitor. A volta distingue uso e suíte não executada. `lanca` preserva os códigos e `estado` mostra vermelho. **B5** segue aberto quanto ao pronto do pouso, conforme o bloqueio 2. `x_5_laudo_anterior.txt:8–14`, `bin/tentativa.py:83–121,163–168,200–216`, `bin/volta_intermediaria.sh:8–13,88–110`, `bin/tests/test_tentativa.sh:161–178,246`, `x_2_desenho.md:227–229`, `x_3_aval_0115.txt:7–8`.

## Teto, escopo e mordida dos selos

- **220 linhas de código e 290 de teste**, contadas nas cópias, ante 200 e 254 na base. A volta usa o teto exato. Há compressão visível no `parser.error` em linha única e, no selo, na limpeza, em atribuições seguidas de comandos, em C10, C14 e nos dois `wait` de C13. A comparação de `fim_cru` passou de trio inteiro para prefixo para acomodar C18. Os casos antigos que passam três valores continuam conferindo três. `x_3_aval_0115.txt:6`, `bin/tentativa.py:205,220`, `bin/tests/test_tentativa.sh:18–24,57,70–75,99–100,117–119,231–238,259,290`, `48cb5f056:bin/tentativa.py:200`, `48cb5f056:bin/tests/test_tentativa.sh:21–27,74–77,254`.
- **C2/C3** mantêm as verificações de rc 90, diagnóstico, vermelho e `success/killed/TERM`. Antes o principal era a própria porta. Agora a unidade ativa basta para mandar o sinal ao pai. **C9** mantém rc 90, vermelho e `timeout`, com fim cru mudando de `exited/0` para `killed/TERM`. Esse trio novo já não demonstra que a porta chegou a sair 0 antes do teto. C16 e C18 têm uma barreira explícita para a coleta da porta. `48cb5f056:bin/tests/test_tentativa.sh:165–178,208–212`, `bin/tests/test_tentativa.sh:161–181,211–214,246–259`.
- **Escopo da volta.** A comparação entre `48cb5f056` e a cópia entregue encontrou diferenças de conteúdo só em `bin/tentativa.py` e `bin/tests/test_tentativa.sh`. O diff inteiro de pouso em x_1 leva também o coletor da dispensa e seu teste, ambos já presentes na base da volta. Nesta volta, a unidade criada pelo código é transitória. Não apareceu ligação em lançador, suíte, volta, ACORDA, sombra ou wrapper, unidade ou timer permanente, nem leitor operacional novo. O censo de C15 cobre a ocorrência literal em Python e shell sob `bin` e `app`. Histórico do ref guardado e leitores por caminhos indiretos [nao verificado]. `x_3_aval_0115.txt:4–5,10`, `bin/tentativa.py:16,154–162`, `bin/tests/test_tentativa.sh:123–145`, `bin/suite_impacto_host.sh:75–89`, `bin/tests/test_suite_impacto.py:761–789`.
- **C16 a C19.** C16 morde a parada após a coleta da porta. C17 e C18 seguram o filho até `libera`, eliminando o término natural antes da liberação. C17 confere a marca e o mtime, mas a marca precede a saída do filho e `ExitType=cgroup` também pode atrasar o fechamento. Assim, C17 sozinho pode passar com o pai saindo cedo. Em C18, se o limite não pegar e a alocação terminar normalmente, o teste falha, pois exige rc 90, vermelho e `oom-kill`. O teste não identifica a vítima pelo PID. C19 faz 100 portas instantâneas, força uma porta já coletável e verifica o caso órfão diretamente no pai. Os 24 plantados relatados não exercitam um segundo status com o mesmo PID da porta. `bin/tentativa.py:131–136,156`, `bin/tests/test_tentativa.sh:161–178,246–278`, `x_4_provas.txt:2–29,47–49`.
- **53 s sob carga [nao verificado].** O selo dispara TERM em 53 s e dá mais 3 s antes de KILL. O anexo relata passagem, sem duração do selo nem carga da VM. As esperas são sucessivas e o teto de parada da unidade, sozinho, pode durar 60 s. `bin/tests/test_tentativa.sh:4–5,18–25,52–65,162–176,223–227,281–289`, `bin/tentativa.py:157`, `x_4_provas.txt:2`.

## Segredo

O código grava os rótulos, o caminho da evidência e os campos de encerramento. A descrição da unidade leva obra, passo e tipo. Os argumentos chegam ao `argv` do novo pai e os valores de ambiente selecionados chegam ao processo antes do `Popen`. A saída da porta vai para a evidência, com stderr herdando esse destino. C11 confirmou a ausência de um argumento secreto no registro e no diário numa execução bem-sucedida. Valores de ambiente no diário, diagnósticos de falha do `systemd-run` na tela e exposição de argumentos em falhas de lançamento estão [nao verificado]. `bin/tentativa.py:19–23,83–88,127,143–162,167,214–216`, `bin/tests/test_tentativa.sh:216–229`, `x_4_provas.txt:20,45`.

## Fila

1. **Leitores do registro.** Vocabulário dos códigos 2 e 3, interpretação de `exited 137`, casos em que `resultado` e `codigo_saida` contam fatos diferentes e limite do censo literal. `bin/volta_intermediaria.sh:8–13`, `bin/tentativa.py:91–121,134–136`, `bin/tests/test_tentativa.sh:123–145`.
2. **Selos do ESMERIL.** Margem de tempo sob carga, janela de nascimento em C2/C3, prova de saída da porta em C9 e distinção entre saída do pai e fim do cgroup em C17. `bin/tests/test_tentativa.sh:4–5,169–181,211–214,247–254`, `x_4_provas.txt:2`.
3. **Isolamento da volta e da inteira.** Fase de parada, descendência fora da unidade e casos de pista e contêiner dos buracos 4 e 5. `bin/tentativa.py:156–157`, `x_2_desenho.md:218–219,248`.
4. **ESMERIL da exposição da porta.** Ambiente selecionado e diagnósticos de falha no diário e na tela. `bin/tentativa.py:154–162,214–216`, `bin/tests/test_tentativa.sh:216–229`.
5. **RUNNER-ORQUESTRADOR-1812-1345.** Semana de uma porta como portão do orquestrador depois do pouso. `x_3_aval_0115.txt:7`, `app/docs/CORTES.md:827–831`.

_6976 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
