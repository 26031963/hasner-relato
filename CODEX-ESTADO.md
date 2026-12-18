# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 18:04** · publicado em **18/12/2026 18:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 18:04 · sessao 9d0b94b15111 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: executar o DIFF integral nas duas arvores | onde: app/ponto/turnos.py:1955-1963, app/ponto/services/fechamento.py:1464-1498

**Coleta.** Duas execuções pelo lançador x_5, com os SHAs efetivos da main e da próxima candidata, sob a mesma trava, carimbo e instante. A porta `--rodar` relavra a sombra antes de cada execução. `bin/sombra.sh:588-628`.

O diário financeiro será capturado pela chamada real do mensal à lavra, interceptando em memória as duas operações de persistência. Esse modo de instrumentação tem precedente em `app/ponto/management/commands/diff_calculador.py:119-145`. As competências 10–12 estão fora da guarda da 09. `app/ponto/services/fechamento.py:39-53`, `app/ponto/services/dia_pago.py:377-395`.

**Custo estimado por árvore.** Aproximadamente 6 minutos para os três mensais, mais 24 minutos para os espelhos, totalizando 30 minutos, acrescidos da leitura dos turnos e da lavra em memória. Extrapolação de medições históricas. Custo efetivo [nao verificado]. `app/ponto/services/fechamento.py:2041-2044,505-568`, `app/ponto/services/he_pendente_lavrado.py:4-7`.

```python
# coleta.py
# Argumentos do lançador x_5: SHA CARIMBO_SHA256 INSTANTE_ISO
# Executar com settings.sombra, PGOPTIONS read-only, -B e mounts read-only.

import os
import sys
import json
import hashlib
import logging
from datetime import date, datetime, timedelta
from decimal import Decimal
from pathlib import Path
from collections import defaultdict
from types import SimpleNamespace
from unittest.mock import patch

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.sombra")
sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

import django
django.setup()

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from freezegun import freeze_time

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto.models import DiaPago, DecisaoHE
from ponto.turnos import (
    turnos_do_colab, pares_separados_pelo_teto,
    realizado_dos_turnos, batidas_apuraveis,
)
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as HE
from folha import export as EXPORT

ANO = 2026
MESES = (10, 11, 12)
SHA, STAMP, INSTANTE = sys.argv[1:]
AGORA = datetime.fromisoformat(INSTANTE.replace("Z", "+00:00"))
ARQUIVO_STAMP = Path("/sombra_stamp")

falhas = []
emitidos = defaultdict(int)


def json_default(valor):
    if isinstance(valor, Decimal):
        return str(valor)
    return valor.isoformat()


def canon(valor):
    return json.dumps(
        valor, default=json_default, sort_keys=True, allow_nan=False
    )


def emitir(tipo, **dados):
    print(canon(dict(tipo=tipo, **dados)), flush=True)
    emitidos[tipo] += 1


def falha(porta, cid=None, mes=None, erro=None):
    # Sem texto livre de exceções: pode conter nome.
    # app/ponto/services/fechamento.py:1573-1580
    falhas.append({
        "porta": porta, "colab": cid, "mes": mes,
        "erro": type(erro).__name__ if erro else "resposta_ausente",
    })


def datas(ini, fim):
    return [
        ini + timedelta(days=n)
        for n in range((fim - ini).days + 1)
    ]


def conferir_carimbo():
    # bin/sombra.sh:82-83,545-567
    bruto = ARQUIVO_STAMP.read_bytes()
    assert hashlib.sha256(bruto).hexdigest() == STAMP

    selo = dict(
        linha.split("=", 1)
        for linha in bruto.decode().splitlines()
        if "=" in linha
    )
    assert selo["SOMBRA_STATUS"] == "OK"
    assert selo["SOMBRA_DIVERGE"] == "0"
    assert selo["SOMBRA_DIA"] == timezone.localdate(AGORA).strftime("%Y%m%d")


def pk(batida):
    if batida is None:
        return None
    if batida.pk is None:
        raise ValueError("batida sem identidade persistida")
    return batida.pk


def forma(t):
    # app/ponto/turnos.py:43,1955-1963
    return {
        "dia": t.data_turno,
        "e": pk(t.entrada),
        "s": pk(t.saida),
        "aberto": t.aberto,
        "orfa": t.entrada is None and t.saida is not None,
        "batidas": [pk(b) for b in t.batidas],
    }


def c9_do_par(p):
    # app/ponto/turnos.py:190-220
    # x_3: a candidata acrescenta situacao ao leitor histórico.
    return {
        "dia": p["data_turno"],
        "e": pk(p["entrada"]),
        "s": pk(p["saida"]),
        "situacao": p.get("situacao", "separado"),
        "hi": p["hi"],
        "hf": p["hf"],
        "teto": p["teto_min"],
        "vao": p["vao_min"],
        # app/escala/servico_jornada.py:104-111
        "cruza": turno_cruza_meia_noite(p["hi"], p["hf"]),
    }


def minutos(campo, valor):
    if valor is None:
        return None
    # Conversão de unidade, sem derivação de rubrica.
    # app/ponto/services/dia_pago.py:34-46,197-210
    n = Decimal(str(valor))
    if not campo.startswith("minutos_"):
        n *= 60
    return str(n.quantize(Decimal("0.000001")))


def colher_turnos(c, janelas, marcas):
    # Julga o histórico completo antes do recorte de competências.
    # app/ponto/turnos.py:1864-1882,1955-1963
    ts = turnos_do_colab(c, None, None, ate=AGORA)
    cs = [c9_do_par(p) for p in pares_separados_pelo_teto(ts)]

    grupos = defaultdict(list)
    for t in ts:
        grupos[t.data_turno].append(t)

    ds = set(grupos)
    ds.update(p["dia"] for p in cs)
    for ini, fim in janelas.values():
        ds.update(datas(ini, fim))

    # Alimentação da juíza do vínculo.
    # app/escala/alimentacao.py:54,165,240-298
    celulas = celulas_do_periodo([c.pk], min(ds), max(ds))
    escalas = escalas_do_periodo(
        c.pk, min(ds), max(ds),
        mais={x.escala_geradora_id for x in celulas.values()
              if x.escala_geradora_id},
    )

    contexto = {}
    for d in sorted(ds):
        ec = vinculo_do_dia(c.pk, d, escalas, celulas=celulas)
        # Mesmos insumos de realizado_do_dia.
        # app/ponto/turnos.py:690-711,757-777
        livre = bool(ec and ec.tipo_escala
                     and ec.tipo_escala._intervalo_livre())
        pausa = ec.intervalo_do_dia(d, celulas=celulas) if ec else None

        contexto[str(d)] = {
            "vinculo": ec.pk if ec else None,
            "template": ec.tipo_escala_id if ec else None,
            "realizado": realizado_dos_turnos(
                grupos[d], d, livre=livre, intervalo=pausa,
            )._asdict(),
            # app/escala/models.py:1357-1380
            "extra_declarada": (
                ec.extra_declarada_do_dia(d, celulas=celulas)
                if ec else (0, 0)
            ),
        }

    emitir(
        "turnos", colab=c.pk,
        marcas=marcas,
        turnos=sorted(map(forma, ts), key=canon),
        c9=sorted(cs, key=canon),
        contexto=contexto,
    )


def periodo(p):
    # Carimbos do período produzidos pelo motor.
    # app/ponto/motor_calculo_v2.py:208-255
    campos = (
        "entrada", "saida", "efetivo_entrada", "efetivo_saida",
        "minutos_trabalhados", "minutos_base_da_he",
        "saida_da_base_da_he", "minutos_fora_janela",
        "minutos_extra_50", "minutos_extra_100",
        "minutos_extra_100_feriado",
        "minutos_intrajornada_indenizada",
    )
    return {k: getattr(p, k) for k in campos}


def colher_mensais(mes, universo):
    capturados = {}
    janelas_julgadas = defaultdict(set)
    grade_falhou = set()

    lavrar_real = DP.lavrar
    janela_real = MotorBase._janela_do_dia
    grade_real = EXPORT.grade_do_fechamento

    def observar_grade(fech):
        try:
            return grade_real(fech)
        except Exception:
            grade_falhou.add(fech.colaborador_id)
            raise

    def observar_janela(motor, entrada, saida=None):
        # Leitura do retorno do juiz, inclusive quando afastado pela L-084.
        # app/ponto/motor_calculo_v2.py:1039-1054,1677-1837
        resposta = janela_real(motor, entrada, saida)
        cid = getattr(motor, "_colab_do_calculo", None)
        if cid is not None and entrada is not None:
            dia, _ = motor._dia_do_turno_do_par(entrada)
            janelas_julgadas[(cid, dia)].add(canon({
                "entrada": entrada,
                "saida": saida,
                "janela": resposta,
                "l084": dia in getattr(motor, "_janela_fora_por_l084", ()),
            }))
        return resposta

    def capturar(c, m, a, **kw):
        # Chamada real do escritor mensal.
        # app/ponto/services/fechamento.py:1464-1498,1525-1548
        if kw["versao"] != "motor":
            return 0
        assert (m, a) == (mes, ANO)
        assert c.pk not in capturados

        novas = []

        def guardar(objetos, **opcoes):
            novas.extend(objetos)
            return objetos

        # Únicas operações de persistência da lavra.
        # app/ponto/services/dia_pago.py:392-395
        with patch.object(
            DiaPago.objects, "filter",
            return_value=SimpleNamespace(delete=lambda: None),
        ), patch.object(DiaPago.objects, "bulk_create", side_effect=guardar):
            lavrar_real(c, m, a, **kw)

        linhas = {}
        ajustes = []
        for x in novas:
            valores = {
                k: minutos(k, getattr(x, k))
                for k in DP.CAMPOS
            }
            if x.tipo == DiaPago.TIPO_AJUSTE:
                ajustes.append(valores)
                continue

            assert x.data not in linhas
            for campo, mapa in (
                ("minutos_previstos", "previsto_por_dia"),
                ("minutos_realizados", "realizado_por_dia"),
                ("minutos_abonados", "abono_por_dia"),
            ):
                if x.data not in (kw[mapa] or {}):
                    valores[campo] = None

            linhas[x.data] = {
                "rubricas": valores,
                "furo_apurado": x.furo_apurado,
                # Subconjunto de HE100, conforme a autoridade.
                # app/ponto/services/dia_pago.py:204-208,259-266
                "dobra_ciclo_min": valores["horas_extras_100_feriado"],
            }

        assert len(ajustes) == 1

        periodos = defaultdict(list)
        for grupo in ("periodos", "ft_certa", "ft_feriado", "ft_sem_escala"):
            for item in kw.get(grupo, ()):
                p = item[0] if grupo == "ft_feriado" else item
                # Mesmo dia empregado por lavrar.
                # app/ponto/services/dia_pago.py:109-134
                d = DP._dia_de(p, kw["dia_da_jornada"])
                periodos[d].append(dict(grupo=grupo, **periodo(p)))

        capturados[c.pk] = linhas, ajustes[0], periodos
        return len(novas)

    # Precedente de captura sem persistir DiaPago:
    # app/ponto/management/commands/diff_calculador.py:119-145
    # A flag de lavra alcança o call site real, integralmente interceptado.
    # app/ponto/services/fechamento.py:746,1383-1389,1453-1498
    assert (mes, ANO) not in F.GUARDA_COMPETENCIA
    with patch.object(DP, "lavrar", capturar), \
         patch.object(MotorBase, "_janela_do_dia", observar_janela), \
         patch.object(EXPORT, "grade_do_fechamento", observar_grade):

        mensais = F.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=sorted(universo),
            somente_leitura=True,
            lavrar_dias_pagos=True,
            retornar_objeto=True,
            calcular_devido=True,
            agora=AGORA,
        )

    return mensais, capturados, janelas_julgadas, grade_falhou


def colher_financeiro(c, mes, ini, fim, captura, mensal, julgadas):
    linhas, ajuste, periodos = captura

    # Mesma porta e contador de apurar, sem seu filtro de somente ativos.
    # app/ponto/services/he_pendente_lavrado.py:60-117,147-159
    espelho = dict(HE.dias_na_janela(c, ini, fim, ANO, AGORA))
    ds = set(datas(ini, fim)) | set(linhas)

    # Mantém também eventual dia pago que escapou da janela.
    for d in ds - set(datas(ini, fim)):
        espelho.update(HE.dias_na_janela(c, d, d, ANO, AGORA))

    if ds - espelho.keys():
        raise ValueError("dia de espelho ausente")

    # app/ponto/models.py:1315-1319,1335-1399
    decisoes = {
        x.data: {
            "pk": x.pk, "estado": x.estado, "origem": x.origem,
            "minutos_na_decisao": x.minutos_na_decisao,
            "atualizada_em": x.atualizada_em,
        }
        for x in DecisaoHE.objects.vigentes().filter(
            colaborador=c, data__range=(min(ds), max(ds)),
        )
    }

    dias = {}
    for d in sorted(ds):
        e = espelho[d]
        dias[str(d)] = {
            "pago": linhas.get(d),
            "periodos_motor": sorted(periodos.get(d, []), key=canon),
            "janela_julgada": [
                json.loads(s) for s in sorted(julgadas.get((c.pk, d), ()))
            ],
            "he_fora_min": HE.minutos_fora_do_dia(e),
            "he_estado_espelho": e["he_estado"],
            "pontas": [
                {k: p.get(k) for k in ("hora", "marco", "minutos", "sentido")}
                for p in e["he_fora_da_janela"]
            ],
            "decisao": decisoes.get(d),
        }

    emitir(
        "financeiro", colab=c.pk, mes=mes, dias=dias,
        ajuste=ajuste,
        mensal={k: minutos(k, getattr(mensal, k))
                for k in DP.CAMPOS},
    )


def coleta():
    conferir_carimbo()

    # app/config/settings/sombra.py:47-60
    assert settings.HASNER_SOMBRA
    assert connection.settings_dict["HOST"] == "sombra_db"

    with connection.cursor() as cur:
        cur.execute("""
            SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY
        """)
        cur.execute("""
            SELECT current_database(), current_schema(),
                   current_setting('transaction_read_only')
        """)
        assert cur.fetchone() == ("sombra", "juliani", "on")
        cur.execute("SELECT count(*) FROM juliani.django_migrations")
        assert cur.fetchone()[0] > 0

    # Pertença cobre inclusive pessoas fora do universo mensal.
    frota = {
        c.pk: c for c in Colaborador.objects.all().select_related("empresa")
    }

    # Universo oficial do dinheiro, independente de fechamento já gravado.
    # app/ponto/services/fechamento.py:505-568
    universos = {
        m: set(F.universo_da_competencia(m, ANO)
               .values_list("pk", flat=True))
        for m in MESES
    }

    janelas = {
        cid: {m: janela_fechamento(m, ANO, c.empresa) for m in MESES}
        for cid, c in frota.items()
    }

    emitir(
        "cabecalho", banco="sombra", schema="juliani", ano=ANO,
        unidade="minutos", versao="motor",
        sha=SHA, stamp=STAMP, instante=INSTANTE,
        campos=list(DP.CAMPOS),
        frota={
            cid: {
                "empresa": c.empresa_id,
                "janelas": janelas[cid],
                # app/colaboradores/models.py:58-117
                "cadastro_he": {
                    k: getattr(c.empresa, k)
                    for k in (
                        "janela_he_ativa", "janela_he_desde",
                        "janela_he_piso_min", "janela_he_teto_min",
                        "janela_he_saida_ativa", "janela_he_saida_teto_min",
                    )
                },
            }
            for cid, c in frota.items()
        },
        universos={m: sorted(u) for m, u in universos.items()},
    )

    # Universo das marcas antes do julgamento, inclusive não reivindicadas.
    # app/ponto/turnos.py:2992-3026
    marcas = defaultdict(dict)
    for cid, bid, ts, tipo in batidas_apuraveis(
        None, fim=AGORA,
    ).values_list("colaborador_id", "pk", "timestamp", "tipo"):
        marcas[cid][bid] = [ts, tipo]

    for cid, c in sorted(frota.items()):
        try:
            colher_turnos(c, janelas[cid], marcas[cid])
        except Exception as err:
            falha("turnos/C9", cid, erro=err)

    for mes, universo in universos.items():
        try:
            mensais, capturas, julgadas, grade_falhou = colher_mensais(
                mes, universo,
            )
        except Exception as err:
            for cid in universo:
                falha("mensal", cid, mes, err)
            continue

        for cid in sorted(universo):
            try:
                if cid not in mensais or cid not in capturas:
                    falha("mensal/DiaPago", cid, mes)
                    continue
                if cid in grade_falhou:
                    falha("grade", cid, mes)
                    continue
                colher_financeiro(
                    frota[cid], mes, *janelas[cid][mes],
                    capturas[cid], mensais[cid], julgadas,
                )
            except Exception as err:
                falha("financeiro", cid, mes, err)

    conferir_carimbo()


try:
    with freeze_time(AGORA), schema_context("juliani"), transaction.atomic():
        coleta()
except Exception as err:
    falha("coleta", erro=err)

emitir(
    "rodape", sha=SHA, stamp=STAMP, instante=INSTANTE,
    nao_lidos=len(falhas), falhas=falhas, contagens=dict(emitidos),
)
sys.exit(2 if falhas else 0)
```

**Comparador.** A autorização exige a identidade exata do C9 separado na main e fechado com aviso na candidata, com sobrevivência das pontas e preservação da composição. `app/ponto/turnos.py:190-220`, x_3.

O saldo residual é calculado individualmente por colaborador e competência. A exclusão da dobra acontece uma vez, pois HE100 feriado integra HE100. Também ficam discriminados os dias sem decisão vigente e os dias com recusa vigente. `app/ponto/services/dia_pago.py:204-208,259-266`, `app/ponto/models.py:1335-1342`.

```python
# compara.py
# Uso: compara.py ANTES OBRA SHA_ANTES SHA_OBRA STAMP INSTANTE
# Controle fabricado: compara.py --morde

import sys
import io
import json
import copy
from datetime import date, timedelta
from decimal import Decimal
from collections import Counter, defaultdict

MESES = ("10", "11", "12")
ZERO = Decimal(0)


def exigir(condicao, mensagem):
    if not condicao:
        raise ValueError(mensagem)


def canon(x):
    return json.dumps(x, sort_keys=True, default=str, allow_nan=False)


def dias_da_janela(janela):
    ini, fim = map(date.fromisoformat, janela)
    return {
        str(ini + timedelta(days=n))
        for n in range((fim - ini).days + 1)
    }


def ler(entrada, sha, stamp, instante):
    registros = [json.loads(l) for l in entrada]
    h, r = registros[0], registros[-1]

    exigir(h["tipo"] == "cabecalho" and r["tipo"] == "rodape",
           "dump incompleto")
    exigir((h["banco"], h["schema"], h["ano"], h["versao"], h["unidade"])
           == ("sombra", "juliani", 2026, "motor", "minutos"), "origem")
    for x in (h, r):
        exigir((x["sha"], x["stamp"], x["instante"])
               == (sha, stamp, instante), "carimbo/arvore/instante divergente")

    exigir(r["nao_lidos"] == 0 and not r["falhas"], "houve nao lido")
    exigir(r["contagens"] == dict(Counter(x["tipo"] for x in registros[:-1])),
           "contagens divergentes")
    exigir(set(h["universos"]) == set(MESES), "competencias incompletas")

    ts, fs = {}, {}
    for x in registros[1:-1]:
        cid = str(x["colab"])
        exigir(cid in h["frota"], "colab desconhecido")

        if x["tipo"] == "turnos":
            exigir(cid not in ts, "turnos duplicados")
            ts[cid] = x
        elif x["tipo"] == "financeiro":
            k = (str(x["mes"]), cid)
            exigir(k not in fs, "financeiro duplicado")
            fs[k] = x
            janela = h["frota"][cid]["janelas"][k[0]]
            exigir(dias_da_janela(janela) <= x["dias"].keys(),
                   "dia sem leitura financeira")
            for linha in x["dias"].values():
                pago = linha["pago"]
                if pago

[truncado em 20000 de 33200 caracteres]

## 18/12 18:02 · sessao 46f932a64786 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: verde 11 | proximo: executar a sonda de leitura | onde: bin/sonda_leitura.sh:235-240.

```python
import io
import logging
import re
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from time import monotonic

from django.db import connection, transaction
from django.utils import timezone


# Orcamento: 20 segundos por obra, 220 segundos para as 11.
# Duracao efetiva em producao [nao verificado].
# FIM contabiliza obras integralmente lidas.
# Nos casos nominais, universo inclui os casos esperados.


class LimiteTempo(BaseException):
    pass


class LimiteConsultas(BaseException):
    pass


class SQLProibido(BaseException):
    pass


class PortaIncorreta(Exception):
    pass


class JuizIncompleto(Exception):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def executar(numero, funcao):
    consultas = 0
    falha_sql = None
    nivel_log = logging.root.manager.disable
    anterior = signal.getsignal(signal.SIGALRM)

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1

        try:
            teto = 2000 if numero == 1837 else 500
            if consultas > teto:
                raise LimiteConsultas()

            # Complementa o guard oficial contra travas SQL.
            if re.search(
                r"\bFOR\s+(?:UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b"
                r"|\bPG_(?:TRY_)?ADVISORY_\w+\b",
                str(sql),
                re.IGNORECASE,
            ):
                raise SQLProibido()

            # app/chamados/management/commands/diff_e3_sombra.py:30-38
            return somente_leitura(execute, sql, params, many, context)

        except BaseException as erro:
            falha_sql = erro
            raise

    try:
        signal.signal(signal.SIGALRM, expirar)
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()):

            from core.observ import engolidos
            from chamados.management.commands.diff_e3_sombra import (
                somente_leitura,
            )

            antes = engolidos()["total"]

            # bin/sonda_leitura.sh:136-164,235-240
            if connection.schema_name != "juliani" or connection.in_atomic_block:
                raise PortaIncorreta()

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '5s'")
                    cursor.execute("SET LOCAL lock_timeout = '1s'")
                    cursor.execute(
                        "SELECT current_user, "
                        "current_setting('transaction_read_only')"
                    )
                    if cursor.fetchone() != ("leitor", "on"):
                        raise PortaIncorreta()

                with connection.execute_wrapper(limitar):
                    universo, nao_lidos, resultado, criterio = funcao(
                        timezone.now()
                    )

                if falha_sql is not None:
                    raise falha_sql

                # app/core/observ.py:60-79
                if engolidos()["total"] != antes:
                    raise JuizIncompleto()

                transaction.set_rollback(True)

        print(
            f"LINHA {numero} | universo={universo} "
            f"| nao_lidos={nao_lidos} | resultado={resultado} "
            f"| criterio={criterio}"
        )
        return int(nao_lidos == 0)

    except (Exception, LimiteTempo, LimiteConsultas, SQLProibido) as erro:
        print(f"LINHA {numero} | NAO LIDA | {type(erro).__name__}")
        return 0

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


def obra1462(agora):
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from ponto.janelas import janela_fechamento
    from ponto.turnos import CargaDaJanela, _fim_fechado

    # app/docs/BACKLOG.md:1462
    ids = (43, 924, 882, 968, 947, 30, 643)
    pessoas = list(
        Colaborador.objects.filter(pk__in=ids).select_related("empresa")
    )
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=10, ano=2026
        )
    }

    grupos = defaultdict(list)
    for p in pessoas:
        grupos[janela_fechamento(10, 2026, p.empresa)].append(p)

    zero = ausente = sem_vinculo = zero_trabalhadas = com_par = 0

    for (ini, fim), grupo in grupos.items():
        # Pareador real: app/ponto/turnos.py:3295-3389
        carga = CargaDaJanela(grupo, ini, fim)

        for p in grupo:
            # app/ponto/turnos.py:592-607
            pares = [
                t for t in carga.turnos(p)
                if ini <= t.data_turno <= fim
                and _fim_fechado(t) is not None
            ]
            if not pares:
                continue

            com_par += 1
            f = mensais.get(p.pk)

            if f is None:
                ausente += 1
            else:
                # app/ponto/models.py:417-430
                # app/docs/RELATO-ARQUIVO.md:26848-26879
                zero_trabalhadas += int(f.horas_trabalhadas == 0)
                zero += int(not any((
                    f.horas_trabalhadas,
                    f.horas_folga_trabalhada,
                    f.horas_extras_50,
                    f.horas_extras_100,
                    f.horas_extras_100_feriado,
                )))

            sem_vinculo += int(any(
                carga.vinculo(p, t.data_turno) is None
                for t in pares
            ))

    return (
        7, 7 - len(pessoas),
        (zero, ausente, sem_vinculo, zero_trabalhadas, com_par),
        "zero,ausente,sem_vinculo,zero_trabalhadas,com_par; "
        "primeiros 3 zerados e leitura completa=MORTA nominal; "
        "positivo=SEM PROVA do dono",
    )


def obra1622(agora):
    from ponto.models import FechamentoMensal
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    criterio = "delta_min; delta=0 FEITA atual; delta!=0 DIVIDA"

    # app/docs/BACKLOG.md:1622
    f = (
        FechamentoMensal.objects.filter(
            colaborador_id=369, mes=10, ano=2026
        )
        .select_related("colaborador__empresa")
        .first()
    )
    if f is None or f.minutos_realizados is None:
        return 1, 1, (), criterio

    # app/folha/export.py:329-339
    grade = grade_do_fechamento(f)
    dias = grade.get("dias") or []

    # Guarda de cobertura: app/ponto/services/fechamento.py:1293-1323
    if not dias or any(d.get("tipo_dia") == "sem_celula" for d in dias):
        return 1, 1, (), criterio

    # Derivacao usada pelo escritor.
    # app/ponto/services/dia_pago.py:399-436
    # app/ponto/services/fechamento.py:1334-1337
    _, _, realizado = por_dia_da_grade(grade)
    esperado = f._meta.get_field("minutos_realizados").get_prep_value(
        sum(realizado.values())
    )

    return 1, 0, (esperado - f.minutos_realizados,), criterio


def obra1674(agora):
    from chamados.models import PerguntaDisputa
    from chamados.services.validacao import _e_aceite_de_folga
    from escala.alimentacao import vinculos_dos_dias
    from escala.models import FolgaDia
    from ponto.precedencia import folga_lancada_do_dia

    # Validacao vigente: app/chamados/models.py:4164-4202
    perguntas = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_validada_pelo_ato()
    ).only("colaborador_id", "data_evento", "resposta_colab")

    dias = set()
    sem_data = 0

    for p in perguntas.iterator(chunk_size=1000):
        # app/chamados/services/validacao.py:509-511
        if _e_aceite_de_folga(p):
            if p.data_evento is None:
                sem_data += 1
            else:
                dias.add((p.colaborador_id, p.data_evento))

    folgas = defaultdict(list)
    faltam = 0

    if dias:
        # app/escala/alimentacao.py:346-371
        vinculos = vinculos_dos_dias(dias)

        # Alimentacao em lote das candidatas do juiz.
        # app/ponto/precedencia.py:194-209
        for f in FolgaDia.objects.filter(
            escala_colaborador__colaborador_id__in={cid for cid, _ in dias},
            data__in={d for _, d in dias},
        ).select_related("escala_colaborador").order_by("pk"):
            chave = (f.escala_colaborador.colaborador_id, f.data)
            if chave in dias:
                folgas[chave].append(f)

        # Juiz real: app/ponto/precedencia.py:212-237
        faltam = sum(
            folga_lancada_do_dia(folgas.get(ch), vinculos[ch]) is None
            for ch in dias
        )

    # Universo: dias distintos e registros sem data.
    return (
        len(dias) + sem_data, sem_data, (faltam,),
        "aceites_sem_folga; universo>0 e zero completo=MORTA atual; "
        "positivo=SEM PROVA da precedencia e competencia",
    )


def obra1795(agora):
    from colaboradores.models import Colaborador
    from ponto.services.he_pendente_lavrado import competencias_a_lavrar, ler
    from ponto.services.gestao_he import enriquecer
    from folha.export import competencia_entregue

    criterio = "autorizaveis; positivo=FEITA insumo; zero=SEM PROVA"

    # app/docs/BACKLOG.md:1789,1795
    p = (
        Colaborador.objects.select_related("empresa")
        .filter(matricula_hasner=1805)
        .first()
    )
    if p is None:
        return 1, 1, (), criterio

    # app/ponto/services/he_pendente_lavrado.py:330-345
    # app/folha/export.py:668-705
    comps = [
        (m, a)
        for m, a in competencias_a_lavrar(p.empresa, timezone.localdate(agora))
        if not competencia_entregue(p.empresa_id, m, a)
    ]

    nao_lidos = autorizaveis = 0

    for m, a in comps:
        # Retrato lavrado: app/ponto/services/he_pendente_lavrado.py:313-320
        foto, _ = ler(p.empresa, m, a)
        if foto is None:
            nao_lidos += 1
            continue

        recorte = dict(
            foto,
            colabs=[
                c for c in (foto.get("colabs") or [])
                if c["colab"] == p.pk
            ],
        )

        # Juiz interno real da Gestao de HE.
        # app/ponto/services/gestao_he.py:234-301,379-395,429-434
        vis = enriquecer(
            recorte,
            limite=int(p.empresa.limite_decisao_he_min or 0),
            colab=p.pk,
        )
        autorizaveis += vis["totais"]["acima_sem_decisao"]

    return len(comps), nao_lidos, (autorizaveis,), criterio


def obra1837(agora):
    from ponto.models import DiaPago
    from folha.porta_export import regua_das_linhas

    # app/docs/BACKLOG.md:1837
    # app/ponto/models.py:379
    qs = DiaPago.objects.filter(
        colaborador__empresa_id=2,
        mes=9, ano=2026,
        versao="motor", tipo=DiaPago.TIPO_DIA,
    )
    universo = qs.count()

    # Selecao das candidatas ao carimbo vazio.
    ids = list(
        qs.filter(versao_motor="")
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )
    if not ids and universo:
        ids = [qs.order_by("pk").values_list("colaborador_id", flat=True).first()]

    # Contagem pelo leitor oficial: app/folha/porta_export.py:286-294
    vazio = sum(
        regua_das_linhas(cid, 9, 2026)["lavra_regua"].get("", 0)
        for cid in ids
    )

    return (
        universo, 0, (vazio,),
        "dias_sem_carimbo; universo>0 e zero=MORTA atual; "
        "positivo=SEM PROVA do dono",
    )


def obra1914(agora):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import TERMINAIS, COBRANCA
    from chamados.services.cobranca_folha import dia_do_chamado
    from ponto.services.lastro import marcos_inexistentes, marcos_acesos
    from escala.models import CelulaDia

    # app/docs/BACKLOG.md:1914
    casos = {
        34548: date(2026, 10, 24),
        29292: date(2026, 10, 6),
    }
    chamados = {
        c.pk: c for c in ChamadoColaborador.objects.filter(
            pk__in=casos, colaborador_id=868
        )
    }

    terminais = vizinhos = outros = nao_lidos = 0

    for pk, dia in casos.items():
        ch = chamados.get(pk)

        # app/chamados/services/cobranca_folha.py:29-36
        if ch is None or dia_do_chamado(ch) != dia:
            nao_lidos += 1
            continue

        # app/chamados/catalogo/motor.py:24-29
        if ch.status_local in TERMINAIS:
            terminais += 1
            continue
        if ch.status_local not in COBRANCA:
            outros += 1
            continue

        vespera = dia - timedelta(days=1)
        celulas = {
            c.data: c for c in CelulaDia.objects.filter(
                colaborador_id=868, data__in=(dia, vespera)
            )
        }
        atual, anterior = celulas.get(dia), celulas.get(vespera)

        if atual is None or anterior is None or not atual.ata or not anterior.ata:
            nao_lidos += 1
            continue

        # Juizes reais: app/ponto/services/lastro.py:100-117,180-211
        if marcos_inexistentes(ch, atual) and marcos_acesos(ch, anterior) is True:
            vizinhos += 1
        else:
            outros += 1

    return (
        2, nao_lidos, (terminais, vizinhos, outros),
        "terminais,vizinhos_em_cobranca,outros; "
        "terminais=2 MORTA atual; vizinhos>0 DIVIDA; demais SEM PROVA",
    )


def obra1923(agora):
    from colaboradores.models import Colaborador
    from ponto.models import DiaPago
    from escala.models import CelulaDia
    from ponto.janelas import janela_fechamento
    from folha.export import minutos_de_falta_por_dia
    from ponto.services.cxr_na_lista import cxr_lavrado
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # Os 18 nominais originais: app/docs/BACKLOG.md:1726,1923
    ids = (
        200, 248, 307, 373, 427, 444, 569, 666, 697,
        699, 736, 769, 857, 889, 924, 944, 950, 954,
    )
    pessoas = {
        p.pk: p for p in Colaborador.objects.filter(pk__in=ids)
        .select_related("empresa")
    }
    pagos = defaultdict(list)
    for p in DiaPago.objects.filter(
        colaborador_id__in=ids, mes=10, ano=2026,
        versao="motor", tipo=DiaPago.TIPO_DIA,
    ):
        pagos[p.colaborador_id].append(p)

    # app/ponto/services/cxr_na_lista.py:165-189
    cxr = cxr_lavrado()
    cont = Counter()
    nao_lidos = 0

    for cid in ids:
        c = pessoas.get(cid)
        if c is None or not pagos[cid]:
            nao_lidos += 1
            continue

        ini, fim = janela_fechamento(10, 2026, c.empresa)
        atas = dict(
            CelulaDia.objects.filter(
                colaborador_id=cid, data__range=(ini, fim)
            ).values_list("data", "ata")
        )

        juiz = None
        incompleto = False

        for p in pagos[cid]:
            if not p.horas_falta:
                cont["dias"] += 1
                continue

            ata = atas.get(p.data) or {}
            if ata.get("minutos_previstos") is None:
                incompleto = True
                continue

            cont["dias"] += 1
            previsto = float(ata["minutos_previstos"])

            # Comparacao literal entre os gravados do BACKLOG:1923.
            # Conversao de unidade: app/ponto/services/dia_pago.py:305-308
            if p.horas_falta <= previsto / 60.0:
                continue

            cont["excesso"] += 1

            if juiz is None:
                # Leitor do escritor: app/folha/export.py:125-143
                # app/ponto/services/fechamento.py:1159-1165
                declaradas = minutos_de_falta_por_dia(c, ini, fim)

                # Juiz real sem motor.
                # app/ponto/management/commands/e6_oraculo.py:139-195
                juiz = InsumosDoDono(
                    c, ini, fim, timezone.localdate(agora),
                    agora=agora, sem_motor=True, cxr=cxr(cid, ini),
                )

            cont["excesso_declarado"] += int(
                declaradas.get(p.data, 0) > previsto
            )
            dono = juiz.dono(p.data)
            cont[dono] += 1
            incompleto |= dono is None

        nao_lidos += int(incompleto)

    return (
        len(ids), nao_lidos,
        tuple(cont[k] for k in (
            "dias", "excesso", "excesso_declarado",
            "ESTRUTURA", "CADASTRO", "BATIDA", None,
        )),
        "dias,excessos,declarados_entre_excessos,estrutura,cadastro,"
        "batida,indeterminados; zero completo=MORTA no recorte; "
        "estrutura>0 DIVIDA; demais SEM PROVA",
    )


def obra2118(agora):
    from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
    from escala.services.escala_certa import escala_certa_no_dia
    from core.feriados import carregar, feriados_de, lugar_do_vinculo
    from ponto.calculador.regras import (
        dobra_de_feriado_do_dia,
        feriado_em_dobra_do_ciclo,
        intermitente_do_tipo,
        rubrica_da_folga,
    )
    from ponto.models import DiaPago

    # app/docs/BACKLOG.md:2118
    casos = [
        (1036, date(2026, 11, 20)),
        (968, date(2026, 11, 2)),
        (968, date(2026, 11, 15)),
        (334, date(2026, 11, 2)),
    ]
    ids = {cid for cid, _ in casos}
    ini = min(d for _, d in casos)
    fim = max(d for _, d in casos)

    celulas = celulas_do_periodo(ids, ini, fim)
    # app/escala/alimentacao.py:346-371
    vinculos = vinculos_dos_dias(casos)
    feriados = carregar(ini, fim)

    pagos = {
        (p.colaborador_id, p.data): p
        for p in DiaPago.objects.filter(
            colaborador_id__in=ids, mes=11, ano=2026,
            versao="motor", tipo=DiaPago.TIPO_DIA,
        )
    }

    rubricas = (
        "horas_trabalhadas",
        "horas_folga_trabalhada",
        "horas_extras_100_feriado",
    )
    resultados = []
    cache = {}
    nao_lidos = 0

    for cid, dia in casos:
        chave = (cid, dia)
        c, p, v = celulas.get(chave), pagos.get(chave), vinculos.get(chave)
        r = concorda = cadastro = diverge = alterada = 0

        if (
            c is None or c.trabalha is None or not c.ata
            or c.ata.get("minutos_realizados") is None
        ):
            nao_lidos += 1

        elif (
            c.origem != "gerada" or c.trabalha
            or c.ata["minutos_realizados"] <= 0
        ):
            alterada = 1

        elif v is None or v.tipo_escala is None:
            cadastro = 1
            nao_lidos += 1

        elif p is None:
            nao_lidos += 1

        else:
            # app/core/feriados.py:70-83,96-98,124-133
            calendario = feriados_de(
                lugar_do_vinculo(v), ini, fim, carregados=feriados
            )

            # app/escala/services/escala_certa.py:49-51
            certa = escala_certa_no_dia(cid, dia, cache)
            tipo = v.tipo_escala

            # Autoridades usadas por particionar_ft.
            # app/ponto/calculador/regras.py:313-377,398-431
            dobra = bool(dobra_de_feriado_do_dia(
                dia, c.ata["minutos_realizados"],
                feriados=calendario,
                feriado_em_dobra=feriado_em_dobra_do_ciclo(tipo.tipo_ciclo),
                calendario_injetado=True,
            ))
            rubrica = rubrica_da_folga(
                escala_certa=certa,
                folga_e_feriado=bool(
                    certa and dobra
                    and v.feriado_vira_folga(dia, feriados=cal

[truncado em 20000 de 28678 caracteres]

## 18/12 18:01 · sessao 218e70e06b6f · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a ordem nas bordas compostas, estabilizar o cadastro e executar os REDs | onde: app/chamados/views_cobrar.py:218

## 1. Auditoria por decisão do desenho

As linhas das funções existentes referem-se à cópia disponível. As linhas identificadas como **x_1** referem-se à árvore resultante do diff fornecido. A identidade do HEAD, a aplicação efetiva do patch, os testes e o estado de produção estão [nao verificado]. [nao verificado]

### Decisão 1 — Ordem das travas nas bordas

**PARCIAL.** O novo helper adquire Empresas por PK, depois Colaboradores por PK, reconfirma o conjunto e as FKs e desfaz o savepoint quando precisa repetir a aquisição. `app/ponto/services/fechamento.py:2372` (x_1).

Funções modificadas:

- `app/chamados/services/fio.py:745` — `processar_post_fio`.
- `app/chamados/services/materializacao.py:2367` — `travar_o_ato_do_plantio`.
- `app/colaboradores/services/feriado_do_posto.py:298` — `aplicar_marca`.
- `app/colaboradores/services/vinculo.py:53` — `_reler_dono_para_vinculo`.
- `app/colaboradores/services/vinculo.py:199` — `executar_vinculo`.
- `app/colaboradores/services/vinculo.py:478` — `trocar_calendario_de_folga`.
- `app/colaboradores/services/vinculo.py:854` — `encerrar_vinculo`.
- `app/colaboradores/services/vinculo.py:897` — `marcar_trabalha_em_feriado`.
- `app/colaboradores/services/vinculo.py:1002` — `criar_trecho_retroativo`.
- `app/colaboradores/services/vinculo.py:1012` — `corrigir_vinculo_retroativo`.
- `app/colaboradores/services/vinculo.py:1140` — `ajustar_vinculo_pelo_sistema`.
- `app/colaboradores/services/vinculo.py:1157` — `desfazer_ajuste_do_sistema`.
- `app/escala/services/cadastro_tipo.py:143` — `salvar_tipo`.
- `app/escala/views.py:611` — `aplicar_folga_calendario`.
- `app/ferias/services.py:273` — `agendar_ferias_porta`.
- `app/ferias/services.py:511` — `registrar_gozo_historico`.
- `app/ferias/services.py:563` — `executar_agendamento`.
- `app/ferias/services.py:661` — `cancelar_agendamento_dp`.
- `app/ferias/services.py:679` — `executar_cancelamento_admin`.
- `app/ferias/services.py:711` — `_trocar_janela`.
- `app/ferias/services.py:765` — `aprovar_solicitacao`.
- `app/ferias/services.py:881` — `excluir_periodo_aquisitivo`.
- `app/ferias/services.py:957` — `alinhar_status_por_data`.
- `app/ponto/services/ausencia.py:75` — `_travar_donos`.
- `app/ponto/services/ausencia.py:88` — `_abrir_ato`.
- `app/ponto/services/ausencia.py:320` — `criar_ausencia`.
- `app/ponto/services/ausencia.py:1524` — `espelhar_ferias`.
- `app/ponto/services/ausencia.py:1636` — `apagar_ausencias_de_ferias`.
- `app/ponto/services/ausencia.py:1653` — `rejeitar_ausencias_de_ferias`.
- `app/ponto/services/ausencia.py:1911` — `apagar_ausencias_em_ensaio`.
- `app/ponto/services/justificativa.py:112` — `travar_origem_antes`.
- `app/ponto/services/justificativa.py:117` — `_travar_origem_antes`.
- `app/ponto/services/veredito_celula.py:249` — `resolver_horario`.
- `app/ponto/services/veredito_celula.py:349` — `veredito_celula`.
- `app/ponto/views.py:2566` — `lancar_ausencia`.
- `app/ponto/services/fechamento.py:2372` (x_1) — `travar_colaboradores_do_evento`, nova.

**Bloqueio 1 — bordas compostas ainda invertidas.** A validação inline pode levantar `EntregaNaoTravada` com `declara_falta`. Edição de férias, regularização de retorno e alteração de posto também conservam ordens incompatíveis com as novas aquisições. O detalhamento está no item 3. `app/chamados/views_cobrar.py:218`, `app/ferias/views.py:537`, `app/ponto/services/regularizacao.py:89`, `app/colaboradores/services/estrutura.py:77`.

### Decisão 2 — Autoridade de cadastro

**PARCIAL.** Edição e transferência intencionais passaram a adquirir as travas da origem e do destino. Saves completos sem intenção de mudar Empresa preservam a FK gravada. A tela e o Admin de Empresa passam pela mesma trava de entrega. `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/views.py:1518` (x_1), `app/colaboradores/services/estrutura.py:18` (x_1).

Funções modificadas:

- `app/colaboradores/services/colaborador.py:152` — `salvar_inteiro`.
- `app/colaboradores/services/colaborador.py:184` — `salvar_reativacao`.
- `app/colaboradores/views.py:1352` — `editar_colaborador`.
- `app/colaboradores/views.py:1490` — `transferir_posto`.
- `app/colaboradores/services/estrutura.py:18` — `atualizar_empresa`.
- `app/colaboradores/admin.py:21` (x_1) — `EmpresaAdmin.save_model`, nova.

**Bloqueio 2 — autoridade relida incompletamente e conjunto instável.**

- `transferir_posto` continua usando o Posto carregado antes da espera. A edição concorrente do Posto permite alterar sua Empresa, possibilitando gravar no Colaborador a Empresa anterior do destino. `app/colaboradores/views.py:899`, `app/colaboradores/views.py:1501`, `app/colaboradores/views.py:1518` (x_1).
- `executar_vinculo` recebe o veredito calculado anteriormente, incluindo o piso dependente do corte e o vínculo existente. A nova trava relê o dono, mas o veredito continua sendo consumido da foto anterior. `app/colaboradores/services/vinculo.py:64`, `app/colaboradores/services/vinculo.py:129`, `app/colaboradores/services/vinculo.py:209` (x_1).
- Wizard e aplicação de calendário podem reencontrar vínculos que entraram no universo depois da confirmação inicial. Uma nova Empresa ou PK inferior pode provocar recusa do helper. A aplicação de calendário também pode indexar um dono ausente do mapa. `app/escala/services/cadastro_tipo.py:342`, `app/escala/services/cadastro_tipo.py:369`, `app/escala/views.py:647` (x_1).

### Decisão 3 — Guarda dos escritores mensais

**PARCIAL.** Os dois invalidadores aplicam a guarda sob Empresa e Colaborador, antes de dependerem da existência do mensal. O previsto percorre todas as chaves cadastradas. O derivado conserva o savepoint por competência e encerra na primeira falha. A frota conserva agrupamento e pré-veto. `app/ponto/services/fechamento.py:2065` (x_1), `app/ponto/services/fechamento.py:2110` (x_1), `app/ponto/portas/celula.py:118` (x_1).

Funções modificadas:

- `app/ponto/services/fechamento.py:2019` — `invalidar_previsto`.
- `app/ponto/services/fechamento.py:2028` — `invalidar_fechamento`.
- `app/ponto/portas/celula.py:118` — `invalidar_mensal_da_frota`.
- `app/escala/signals.py:138` — `_ec_invalida_previsto`, alteração da docstring.

**Bloqueio 3 — regressão da sonda somente leitura.** A sonda existente executa `SET TRANSACTION READ ONLY` e chama `invalidar_mensal_da_frota(..., somente_leitura=True)`. O x_1 passa incondicionalmente pelo helper, chegando a `SELECT FOR NO KEY UPDATE` nessa transação. A sonda fica incompatível com o caminho de leitura do PostgreSQL. `app/scripts/medir_custo_frota_razao.py:44`, `app/scripts/medir_custo_frota_razao.py:55`, `app/ponto/portas/celula.py:127` (x_1), `app/folha/export.py:612`.

A paridade da sonda precisa contemplar esse consumidor real. Sua execução está [nao verificado].

### Decisão 4 — Portas administrativas e TXT

**PARCIAL.** As cinco operações receberam veto. A aprovação automática do TXT delega ao lote protegido. Reabertura de período verifica a guarda antes do `save()`. A REGEN nominal conserva validação e escrita próprias. `app/ponto/services/fechamento.py:1637` (x_1), `app/ponto/services/fechamento.py:1852` (x_1), `app/folha/views.py:223` (x_1), `app/ponto/portas/regen_exportada.py:177`.

Funções modificadas:

- `app/ponto/services/fechamento.py:1637` (x_1) — `_recusar_mensal_guardado`, nova.
- `app/ponto/services/fechamento.py:1642` (x_1) — `_mensais_livres_do_lote`, nova.
- `app/ponto/services/fechamento.py:1633` — `aprovar_lote`.
- `app/ponto/services/fechamento.py:1645` — `aprovar`.
- `app/ponto/services/fechamento.py:1676` — `reabrir_lote`.
- `app/ponto/services/fechamento.py:1681` — `reabrir`.
- `app/ponto/services/fechamento.py:1771` — `trancar_periodo`.
- `app/ponto/services/fechamento.py:1803` — `reabrir_periodo`.
- `app/ponto/views.py:1280` — `aprovar_fechamento`.
- `app/ponto/views.py:1406` — `reavaliar_vazios`.
- `app/ponto/views.py:1457` — `reabrir_colaborador`.
- `app/ponto/views.py:1484` — `aprovar_colaborador`.
- `app/ponto/views.py:1543` — `reabrir_periodo`.
- `app/folha/views.py:104` — `gerar_dominio_txt`.

**Bloqueio 4 — disparo da tranca antes do commit.** A aprovação agora engloba `trancar_periodo` no atomic da view. Para competências grandes, `disparar_no_ato` inicia processo externo, que pode consultar a competência antes de a tranca estar visível no banco. `app/ponto/views.py:1403` (x_1), `app/ponto/services/fechamento.py:1836` (x_1), `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/competencia_trancada.py:326`.

**Bloqueio 5 — teste preexistente incompatível com o patch.** O módulo simulado do teste sem banco fornece `invalidar_fechamento` e os leitores da guarda, mas não fornece `travar_colaboradores_do_evento`. A execução do novo `salvar_tipo` encontrará o import ausente antes de chegar às asserções originais. O arquivo ficou fora do diff. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:83`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:323`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:382`, `app/escala/services/cadastro_tipo.py:156` (x_1).

Os outros arquivos de teste alterados são: [nao verificado]

- `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403` — `test_c6b_mover_a_falta_aprovada_pula_a_competencia_do_meio`.
- `app/ponto/tests/test_previsto_zerado_sem_guarda.py:1` (x_1) — arquivo novo, incluindo a classe `PrevistoZeradoSemGuardaTest`.

## 2. Doze mutantes

Cada bloco é independente, preparado sobre o contexto pós-x_1. Os nomes e as linhas dos testes referem-se ao novo arquivo de testes. A aplicação com `git apply` e os vermelhos efetivos estão [nao verificado]. [nao verificado]

O mutante de aprovação em lote cobre também o sexto chamador, o TXT, porque ambos utilizam o mesmo escritor.

### M01 — Previsto sem veto

Deve cair `test_previsto_guarda_toda_chave_e_hash_09`. A linha guardada perde `previsto_em`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:194`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2074,6 +2074,6 @@ def invalidar_previsto(colaborador_id):
             if linhas.filter(mes=mes, ano=ano).exists() and empresas_com_competencia_guardada(
                 mes, ano, empresa_ids=(colaborador.empresa_id,),
             ):
-                linhas = linhas.exclude(mes=mes, ano=ano)
+                pass
         # auto_now não dispara em update.
         return linhas.update(previsto_em=None, atualizado_em=timezone.now())
```

### M02 — Derivado sem veto

Deve cair `test_derivado_guarda_e_sonda_tem_a_mesma_selecao`, já na contagem da sonda. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:204`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2120,7 +2120,7 @@ def invalidar_fechamento(colaborador, quando, *, motivo, ate=None, somente_leitura=False):
                         if (mes, ano) in GUARDA_COMPETENCIA and linhas.exists() and empresas_com_competencia_guardada(
                             mes, ano, empresa_ids=(colaborador.empresa_id,),
                         ):
-                            continue
+                            pass
                         if somente_leitura:
                             n += linhas.count()
                         else:
```

### M03 — Aprovação individual sem veto

Deve cair `test_post_aprovar_individual_recusa_guardada`, pela ausência da recusa e alteração da linha. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:765`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1680,7 +1680,6 @@ def aprovar(fechamento, *, por):
     with transaction.atomic():
         dono = travar_colaboradores_do_evento([fechamento.colaborador_id])[fechamento.colaborador_id]
-        _recusar_mensal_guardado(dono.empresa_id, fechamento.mes, fechamento.ano)
         if competencia_entregue(dono.empresa_id, fechamento.mes, fechamento.ano):
             fechamento.status = 'aprovado'
             fechamento.aprovado_por = por
             fechamento.aprovado_em = timezone.now()
```

### M04 — Aprovação em lote e reentrega sem veto

Devem cair `test_post_aprovar_lote_misto_retorna_o_persistido` e `test_post_txt_reentrega_preserva_mensal_e_primeira_entrega_carimba`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:820`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:943`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1662,6 +1662,7 @@ def aprovar_lote(qs, *, por, observacao=None, retornar_ids=False):
     if observacao is not None:
         campos['observacao'] = observacao
     with transaction.atomic():
         ids = _mensais_livres_do_lote(qs)
+        ids = list(qs.order_by('pk').values_list('pk', flat=True))
         n = qs.filter(pk__in=ids).update(**campos)
     return ids if retornar_ids else n
```

### M05 — Reabertura individual sem veto

Deve cair `test_post_reabrir_individual_recusa_guardada`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:772`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1716,7 +1716,6 @@ def reabrir(fechamento):
     with transaction.atomic():
         dono = travar_colaboradores_do_evento([fechamento.colaborador_id])[fechamento.colaborador_id]
-        _recusar_mensal_guardado(dono.empresa_id, fechamento.mes, fechamento.ano)
         fechamento.status = 'aberto'
         fechamento.aprovado_por = None
         fechamento.aprovado_em = None
         fechamento.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
```

### M06 — Reabertura em lote sem veto

Deve cair `test_post_reavaliar_vazios_preserva_guardada_e_relata_zero`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:923`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1704,6 +1704,7 @@ def reabrir_lote(qs, *, retornar_ids=False):
     from django.db import transaction
 
     with transaction.atomic():
         ids = _mensais_livres_do_lote(qs)
+        ids = list(qs.order_by('pk').values_list('pk', flat=True))
         n = qs.filter(pk__in=ids).update(status='aberto', aprovado_por=None, aprovado_em=None)
     return ids if retornar_ids else n
```

### M07 — Reabertura de período sem veto

Deve cair `test_post_reabrir_periodo_recusa_antes_de_gravar_periodo`. A violação alcança também `PeriodoFechado`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:780`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1848,8 +1848,7 @@ def reabrir_periodo(periodo, *, por, motivo):
         travar_colaboradores_do_evento(
             lambda: Colaborador.objects.filter(empresa_id=periodo.empresa_id).values_list('pk', flat=True),
             empresa_ids=(periodo.empresa_id,),
         )
-        _recusar_mensal_guardado(periodo.empresa_id, periodo.mes, periodo.ano)
         periodo.ativo = False
         periodo.reaberto_por = por
         periodo.reaberto_em = timezone.now()
```

### M08 — K6 anterior à espera

Deve cair `test_escritor_previsto_consulta_k6_depois_da_entrega`. O escritor espera, mas conserva a decisão tomada antes do commit do TXT. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:251`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2067,13 +2067,16 @@ def invalidar_previsto(colaborador_id):
     from django.db import transaction
     from ponto.models import FechamentoMensal
 
+    guardadas = {
+        (mes, ano) for mes, ano in GUARDA_COMPETENCIA
+        if empresas_com_competencia_guardada(mes, ano, colaborador_ids=(colaborador_id,))
+    }
+
     with transaction.atomic():
         colaborador = travar_colaboradores_do_evento([colaborador_id])[colaborador_id]
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
         for mes, ano in GUARDA_COMPETENCIA:
-            if linhas.filter(mes=mes, ano=ano).exists() and empresas_com_competencia_guardada(
-                mes, ano, empresa_ids=(colaborador.empresa_id,),
-            ):
+            if (mes, ano) in guardadas and linhas.filter(mes=mes, ano=ano).exists():
                 linhas = linhas.exclude(mes=mes, ano=ano)
         # auto_now não dispara em update.
         return linhas.update(previsto_em=None, atualizado_em=timezone.now())
```

### M09 — Derivado sem trava

Deve cair `test_derivado_espera_empresa_livre`, pela ausência de espera observável. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:263`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2105,10 +2105,11 @@ def invalidar_fechamento(colaborador, quando, *, motivo, ate=None, somente_leitura=False):
     from django.db import transaction
+    from colaboradores.models import Colaborador
     from ponto.models import FechamentoMensal
 
     try:
         with transaction.atomic():
-            colaborador = travar_colaboradores_do_evento([colaborador.pk])[colaborador.pk]
+            colaborador = Colaborador.objects.select_related('empresa').get(pk=colaborador.pk)
             comps = competencias_do_fato(colaborador, quando, ate)
             n = 0
             for mes, ano in comps:
                 try:
```

### M10 — FK antiga regravada

Deve cair `test_save_antigo_de_posto_preserva_fk_nova`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:405`.

```diff
diff --git a/app/colaboradores/services/colaborador.py b/app/colaboradores/services/colaborador.py
--- a/app/colaboradores/services/colaborador.py
+++ b/app/colaboradores/services/colaborador.py
@@ -160,8 +160,6 @@ def salvar_inteiro(colab, operacao, *, empresa_intencional=False):
         if empresa_intencional and colab.pk is not None:
             from ponto.services.fechamento import travar_colaboradores_do_evento
             travar_colaboradores_do_evento([colab.pk], empresa_ids=(colab.empresa_id,))
         _guarda_da_linha(colab, colab.situacao)
-        if not empresa_intencional and colab.pk is not None:
-            colab.empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=colab.pk)
         colab.save()
     return colab
```

### M11 — Último TXT revogado aceito

Deve cair `test_revogado_sem_substituta_libera_ambos_e_nao_ressuscita_antigo`, já no `assertFalse` de K6. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:213`.

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -700,7 +700,7 @@ def competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None):
     _vig = so_vigentes(anotar_vigencia(list(ExportacaoDominio.objects.filter(
         empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])))
         if exportacoes is None else list(exportacoes))
-    vig = _vig[0] if _vig and _vig[0].invalidada_em is None else None
+    vig = _vig[0] if _vig else None
     if registro:
         return vig
     return vig is not None
```

### M12 — Savepoint por competência retirado

Deve cair `test_controle_savepoint_derivado_preserva_competencia_anterior`. O erro SQL na segunda compe

[truncado em 20000 de 29678 caracteres]

## 18/12 18:00 · sessao f6fc926ef0dc · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite, RED e cinco mutantes | onde: app/templates/folha/exportar.html:23-56

## Cura s14

- A troca de empresa, mês ou ano esvazia as duas caixas e cancela o Raio-X pendente. Cada caixa possui sua própria sincronização HTMX. `app/templates/folha/exportar.html:23-56`
- O atalho Raio-X lê o formulário vigente pelo ouvinte existente. Selecionar Todas as empresas encaminha a empresa vazia à resposta prevista pela rota. `app/templates/ponto/fechamento.html:50-59,89` `app/templates/base.html:345-356` `app/folha/views.py:622-626`
- O cabeçalho identifica a razão social escapada ao lado da competência. `app/folha/views.py:674-678`

## RED-CERTO esperado na BASE

| Caso | Teste novo e motivo da falha esperada | [nao verificado]
|---|---|
| N1 | `test_raiox_e_previa_entregues_somem_ao_trocar_empresa_mes_ano`: o Raio-X entregue permanece após cada troca. `app/folha/tests/test_fechamento_para_folha.py:414-458` |
| N2/N3 | `test_raiox_concorre_com_previa_e_resposta_antiga_nao_reaparece`: a resposta atrasada repovoa a caixa. O mesmo teste exige as duas respostas do novo recorte. `app/folha/tests/test_fechamento_para_folha.py:460-504` |
| N4 | `test_atalho_raiox_le_empresa_no_clique_e_respeita_todas`: o endereço conserva E após selecionar F. `app/folha/tests/test_fechamento_para_folha.py:506-521` |
| N5 | `test_raiox_identifica_empresa_com_nome_escapado_no_cabecalho`: falta a razão social escapada no cabeçalho. `app/folha/tests/test_fechamento_para_folha.py:523-528` |

Os testes de interação usam Chromium, HTMX local e fragmentos das rotas reais. `app/folha/tests/test_fechamento_para_folha.py:65-125,414-521`

As asserções anteriores foram preservadas. `app/folha/tests/test_fechamento_para_folha.py:136-412`

## Quem mais lê

- Prévia e formulário do TXT recebem o recorte dos seletores. `app/templates/folha/exportar.html:24-48` `app/folha/views.py:465-471`
- Raio-X em gaveta da Folha também recebe o cabeçalho atualizado. `app/templates/folha/index.html:30-38`
- Menu de Folha e atalho Exportar compartilham o ouvinte de navegação. `app/templates/base.html:259,345-356` `app/templates/ponto/fechamento.html:88-89`
- Permissão, classificação e contagens permanecem nas respectivas funções existentes. `app/folha/views.py:620-645,679-685`

LEI-AKITA: origem=folha/exportar.html e base.html; testemunha=formulário da tela; RED=folha.tests.test_fechamento_para_folha; quem-mais-le=prévia, Raio-X e formulário do TXT; juízes novos=0; padrao=fonte unica. `app/templates/folha/exportar.html:23-56` `app/templates/base.html:345-356`

## Smoke de clique

1. PWA/admin: abrir Fechamento em E, 11/2026, selecionar F e clicar Raio-X sem Filtrar. Conferir F e 11/2026. `app/templates/ponto/fechamento.html:50-89`
2. Selecionar Todas as empresas e clicar Raio-X. Conferir pedido de seleção. `app/folha/views.py:622-626`
3. Em Exportar, entregar Raio-X e trocar empresa, mês e ano. Conferir esvaziamento imediato e descarte da resposta atrasada. `app/templates/folha/exportar.html:23-56`
4. Pedir Raio-X durante a prévia do mesmo recorte e conferir ambos os resultados. `app/templates/folha/exportar.html:24,56`
5. No WebView autorizado, repetir os cliques nas telas administrativas, que estendem `base.html`. `app/templates/ponto/fechamento.html:1` `app/templates/folha/exportar.html:1`
6. Na casca `base_app.html`, abrir Espelho e clicar um dia do calendário. Conferir a navegação ao dia. `app/templates/ponto/espelho.html:1,154`

## Mutantes

Os cinco diffs passaram em `git apply --check`, com três linhas de contexto. A execução da suite, dos REDs e dos mutantes está pendente da sessão certificadora [nao verificado]. [nao verificado]

### nome: s14_raiox_fica

Retira o esvaziamento do Raio-X. Deve morrer em N1. `app/folha/tests/test_fechamento_para_folha.py:454`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -23,8 +23,7 @@
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
          hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
          hx-on:change="document.getElementById('preview-box').replaceChildren();
-                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort');
-                       document.getElementById('raiox-box').replaceChildren()">
+                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort')">
       <div>
         <label>Empresa *</label>
         <select name="empresa" id="sel-empresa" required hx-get="{% url 'folha:preview_exportacao' %}" hx-target="#preview-box" hx-trigger="change{% if empresa_selecionada %}, load{% endif %}" class="w-full">
```

### nome: s14_raiox_atrasado_volta

Retira o cancelamento da requisição antiga. Deve morrer em N2. `app/folha/tests/test_fechamento_para_folha.py:493-494`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -23,7 +23,6 @@
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
          hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
          hx-on:change="document.getElementById('preview-box').replaceChildren();
-                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort');
                        document.getElementById('raiox-box').replaceChildren()">
       <div>
         <label>Empresa *</label>
```

### nome: s14_raiox_cancela_previa

Faz o Raio-X compartilhar a sincronização da prévia. Deve morrer em N3. `app/folha/tests/test_fechamento_para_folha.py:495-498`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -53,7 +53,7 @@
         </div>
       </div>
     </div>
-    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-target="#raiox-box" hx-sync="#raiox-box:replace" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
+    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-target="#raiox-box" hx-sync="#preview-box:replace" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
   <div id="preview-box" style="margin-top:1rem;">
       <div style="font-size:12px;color:#6b7280;padding:8px;">Selecione empresa, mes e ano para ver quem entra e quem fica de fora antes de gerar. Competência = mês em que o período de apuração FECHA (corte 21: 21/06→20/07 = competência 07). O TXT sai carimbado com este mês.</div>
     </div>
```

### nome: s14_atalho_raiox_parado

Retira o vínculo do atalho com o formulário. Deve morrer em N4. `app/folha/tests/test_fechamento_para_folha.py:516`

```diff
--- a/app/templates/ponto/fechamento.html
+++ b/app/templates/ponto/fechamento.html
@@ -86,7 +86,7 @@
           <div style="font-size:10px;color:var(--hx-slate-500);text-transform:uppercase;font-weight:700;letter-spacing:.05em;margin-bottom:5px;">Atalhos</div>
           <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
             <a href="{% url 'folha:exportar' %}?empresa={{ empresa_id|default:'' }}&mes={{ mes }}&ano={{ ano }}" data-folha-form="fc-filtro-competencia" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Folha / Exportar</a>
-            {% if empresa_id %}<a href="{% url 'folha:raiox_export' %}?empresa={{ empresa_id }}&mes={{ mes }}&ano={{ ano }}" data-folha-form="fc-filtro-competencia" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Raio-X da competencia</a>{% endif %}
+            {% if empresa_id %}<a href="{% url 'folha:raiox_export' %}?empresa={{ empresa_id }}&mes={{ mes }}&ano={{ ano }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Raio-X da competencia</a>{% endif %}
             {% if empresa_id %}{# CATALOGO-RELATORIOS fatia 1 (censo 26/09, secao D1): o card "Quem cobrar" foi aposentado por CORTE (cobranca por EXCECAO, ranking de % sai) e esta pilula e a porta que o DP de fato usa -- 0 hits no card em 8 dias, mas a pilula esta na tela de Fechamento. Ela passa a levar para a AUDITORIA DE ESPELHOS da mesma empresa. O parametro MUDA DE NOME de proposito: `ranking_furos` lia `?empresa=`, `furos_espelho` le `?empresa_id=` (relatorios/views.py, `f_empresa = request.GET.get('empresa_id')`) -- manter `empresa=` mandaria o admin para a tela SEM empresa, que devolve lista vazia, e vazio por parametro errado e ausencia de sinal lida como sinal bom. O rotulo fica "Quem cobrar": e o nome da PERGUNTA do DP, nao do card que saiu. #}<a href="{% url 'relatorios:furos_espelho' %}?empresa_id={{ empresa_id }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Quem cobrar</a>{% endif %}
             <form method="post" action="{% url 'ponto:reavaliar_vazios' %}" style="display:inline;"
                   onsubmit="return hxConfirmSubmit(this, 'Reabrir TODOS os aprovados com conta vazia de {{ mes_nome }} {{ ano }}?')">
```

### nome: s14_cabecalho_sem_empresa

Retira a empresa do cabeçalho. Deve morrer em N5. `app/folha/tests/test_fechamento_para_folha.py:527`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -671,11 +671,11 @@
             '%s <b style="color:#0f172a;font-weight:700;">%d</b></span>')
     partes.append(
         '<div style="margin-bottom:10px;">'
-        '<div style="font-size:14px;font-weight:700;color:#0f172a;">Raio-X da competencia %02d/%d — %s</div>'
+        '<div style="font-size:14px;font-weight:700;color:#0f172a;">Raio-X da competencia %02d/%d</div>'
         '<div style="font-size:11px;color:#64748b;margin:2px 0 7px;">%d colaboradores no universo '
         '· clique num dia pintado para abrir os chamados do colaborador</div>'
         '<div style="display:flex;flex-wrap:wrap;gap:6px;">%s%s%s%s%s%s%s</div></div>'
-        % (mes, ano, escape(empresa.razao_social), len(itens),
+        % (mes, ano, len(itens),
            _pil % ('#ecfdf5', '#bbf7d0', '#15803d', 'Entram na folha', n_entra),
            _pil % ('#fef2f2', '#fecaca', '#b91c1c', 'Furo de espelho', n_furo),
            (_pil % ('#eff6ff', '#bfdbfe', '#1d4ed8', 'Bateu em ferias', len(fer))) if fer else '',
```

## Estado da entrega

Sintaxe Python conferida e `git diff --check` sem erros nos quatro arquivos alterados.

Suite, comportamento no navegador e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 17:59 · sessao cd68fb8bc431 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda de efeito na sombra | onde: app/ponto/motor_calculo_v2.py:3068

A troca amplia exclusivamente a guarda de desconto da pausa gozada. O próprio motor continua calculando trabalhado, base HE, indenização e noturno. A projeção diária utiliza os objetos produzidos pelo escritor `dia_pago.lavrar`, interceptado antes da persistência. (`app/ponto/motor_calculo_v2.py:3068-3101`, `app/ponto/services/dia_pago.py:369-397`)

O F7c reproduz o cadastro 07–19 da bateria efetivamente presente na cópia. (`app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2106-2110`)

Execução e impacto efetivo na sombra [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import inspect
import logging
import textwrap
from collections import Counter, defaultdict
from decimal import Decimal
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from escala.alimentacao import celulas_do_ato
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from folha.models import ExportacaoDominio
from folha.export import eventos_do_fechamento_da_competencia
from ponto.models import Batida, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    empresas_exportadas_no_escopo,
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
    universo_da_competencia,
)
from ponto.janelas import janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.turnos import _borda_posicional

import ponto.motor_calculo_v2 as m


# Envelope de x_3.
db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase

REAL_12 = m.Motor12x36.calcular_periodo
REAL_MES = MB.calcular_mes
REAL_F = recalcular_fechamento_mes
REAL_P = m._periodos_pelo_marco
REAL_LAVRA = dia_pago.lavrar

MODELOS = (
    Batida, CelulaDia, EscalaColaborador, TipoEscala,
    DiaPago, FechamentoMensal, PeriodoFechado, ExportacaoDominio,
)

CAMPOS_DIA = tuple(dia_pago.CAMPOS_DIA)
CAMPOS_GRADE = set(dia_pago.CAMPOS_GRADE)
CAMPOS_MENSAL = tuple(dia_pago.CAMPOS) + ('horas_extras',)

# Ruido numerico inferior a um decimo de microssegundo
# de minuto fica fora do delta publicado. [nao verificado]
EPS = Decimal('0.0000001')


class FimSonda(Exception):
    pass


class FimProjecao(BaseException):
    pass


class ControleDivergente(Exception):
    pass


class EstadoIncomparavel(Exception):
    pass


def conferir(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    i = numero - inicio
    if not (0 <= i < len(linhas) and trecho in linhas[i]):
        raise RuntimeError('sitio divergente: ' + funcao.__name__)


conferir(REAL_12, 3068, 'if _liq > 360:')
conferir(REAL_MES, 2839, '_pc.minutos_trabalhados')
conferir(REAL_MES, 2847, '_abs[0].minutos_trabalhados')
conferir(REAL_F, 1389, 'leitura[colab.pk]')
conferir(REAL_P, 664, 'periodos_do_dia')
conferir(REAL_LAVRA, 393, 'with transaction.atomic()')

for nome in (
    'somente_leitura', 'calcular_devido', 'propagar_falha',
    'lavrar_dias_pagos', 'retornar_objeto', 'agora',
):
    if nome not in inspect.signature(REAL_F).parameters:
        raise RuntimeError('assinatura divergente: ' + nome)


def contagens():
    return {model._meta.label: model.objects.count() for model in MODELOS}


def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')


def dias_da_janela(ini, fim):
    return tuple(
        ini + dt.timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def decimal(valor):
    return Decimal(str(valor))


def em_minutos(campo, valor):
    if valor is None:
        return None
    fator = 60 if campo.startswith('horas_') or campo == 'saldo_banco_horas' else 1
    return decimal(valor) * fator


def ler_campos(obj, campos):
    return {
        campo: em_minutos(campo, getattr(obj, campo))
        for campo in campos
    }


def delta(antes, depois):
    out = {}

    for campo in antes.keys() | depois.keys():
        a = antes.get(campo)
        b = depois.get(campo)

        if a is None or b is None:
            if a != b:
                raise EstadoIncomparavel()
            continue

        diferenca = b - a
        if abs(diferenca) > EPS:
            out[campo] = diferenca

    return out


def publicado(valores): [nao verificado]
    return {
        campo: round(float(valor), 4)
        for campo, valor in sorted(valores.items())
    }


# L-084: alimentacao do juiz real com as pontas CRUAS.
# app/ponto/motor_calculo_v2.py:1719-1749,1769-1790,2186-2201
# app/ponto/janela_he.py:41-67
def classificar_l084(motor, entrada, saida):
    entrada, saida = m.localizar(entrada), m.localizar(saida)
    dia, origem = motor._dia_do_turno_do_par(entrada)

    if getattr(motor, '_folga_do_par', {}).get(entrada):
        return 'FOLGA_SEM_MARCO'

    md = getattr(motor, '_marcos_do_dia_fn', None)
    if not callable(md):
        return 'L084_SEM_MARCOS'

    def julgar(a, z, d, referencia):
        if a is None or z is None:
            return None

        marcas = md(d) or (None, None)
        hi, hf = marcas[:2]

        if hi is None or hf is None:
            return None

        ms = marco_de_saida(z, hi, hf, a, referencia)
        if ms is None:
            return None

        return motor._cadastro_nao_descreve(
            -minutos_ate_o_marco(a, hi, referencia),
            (ms - z).total_seconds() / 60,
        )

    resposta_par = julgar(entrada, saida, dia, origem)
    if resposta_par is True:
        return 'L084'

    # O juiz da janela tambem julga as bordas do dia inteiro.
    turnos = sorted(
        (
            t for t in (getattr(motor, '_turnos_juiz_calc', None) or ())
            if origem is not None
            and t.data_turno == origem
            and t.entrada is not None
        ),
        key=lambda t: t.entrada.timestamp,
    )

    resposta_dia = None

    if turnos:
        pos = _borda_posicional(turnos)
        ultimo = turnos[-1]

        a = m.localizar(turnos[0].entrada.timestamp)
        z = (
            m.localizar(pos[1].timestamp) if pos is not None
            else m.localizar(ultimo.saida.timestamp)
            if ultimo.saida is not None else None
        )

        resposta_dia = julgar(a, z, origem, origem)

    if resposta_dia is True:
        return 'L084'

    if resposta_par is False or resposta_dia is False:
        return 'L084_NEGATIVA'

    return 'L084_SEM_MARCOS'


# Estado da instrumentacao, renovado para cada passada.
ATUAL = None


def novo_estado(ativar):
    return {
        'ativar': ativar,
        'erro': False,
        'chamadas': Counter(),
        'dias_predicado': set(),
        'dias_elegiveis': set(),
    }


def contexto_da_chamada():
    """
    Le o contexto vivo da composicao e do credito aberto.
    app/ponto/services/fechamento.py:266-276,413-418
    app/ponto/motor_calculo_v2.py:2742-2744,2838-2847
    """
    frame = sys._getframe(1)
    carregar_dono = None
    dia_credito = None
    via = 'AVULSO'

    while frame is not None:
        if frame.f_code is REAL_MES.__code__:
            if frame.f_lineno == 2838:
                via = 'CREDITO_ABERTO'
                dia_credito = frame.f_locals.get('_d_a')
            else:
                via = 'CALCULAR_MES'

        if frame.f_code is apurar_por_fatia.__code__:
            carregar_dono = frame.f_locals.get('carregar_dono')
            break

        frame = frame.f_back

    return via, dia_credito, carregar_dono


def predicado_curto(motor, entrada, saida, e, s, intervalos, dia_jornada):
    """
    Invocado no sitio 3068, depois do recorte real em 3061.

    Exclusoes:
      - ausencia de vinculo: contrato x_4 A.2 / L-099;
      - L-084 positiva: contrato x_4 A.1.

    Pausa entre pares (F10h) fica fora pelo proprio predicado
    intra_real do par. Nenhuma regra SDF e ativada.

    app/ponto/motor_calculo_v2.py:3057-3068,2562
    app/ponto/services/fechamento.py:1020-1081
    app/docs/LEIS.md:118,124
    app/docs/BACKLOG.md:2141,2906
    """
    estado = ATUAL

    try:
        if saida is None or e is None or s is None:
            return False

        bruto = (s - e).total_seconds() / 60
        if not 0 < bruto <= 360:
            return False

        # O argumento intervalos ja foi recortado pela funcao
        # REAL _intervalos_na_janela no sitio 3061.
        pausa = motor._intra_real(intervalos)
        if pausa <= 0:
            return False

        via, dia_credito, carregar_dono = contexto_da_chamada()
        dia_geometrico, _ = motor._dia_do_turno_do_par(entrada)
        dia_pago_motor = dia_jornada or dia_credito or dia_geometrico

        estado['dias_predicado'].add(dia_pago_motor)

        ec = getattr(motor, '_ec', None)

        if ec is None or (
            callable(carregar_dono)
            and carregar_dono(dia_geometrico) is None
        ):
            classe = 'SEM_VINCULO'
        else:
            classe = classificar_l084(motor, entrada, saida)

        elegivel = classe not in ('SEM_VINCULO', 'L084')

        estado['chamadas'][
            type(motor).__name__, via, classe
        ] += 1

        if elegivel:
            estado['dias_elegiveis'].add(dia_pago_motor)

        return estado['ativar'] and elegivel

    except Exception:
        estado['erro'] = True
        raise


def fabricar_motor_em_memoria():
    """
    UNICA troca financeira:
    app/ponto/motor_calculo_v2.py:3068

    O corpo 3072-3094 continua intacto, inclusive desconto
    separado da base HE e guarda da indenizacao.

    Alcanca delegacoes por alterar o metodo da classe:
    Plantao :3831-3834, CE :3845-3856,
    Intermitente :3868.
    """
    linhas, inicio = inspect.getsourcelines(REAL_12)
    fonte = textwrap.dedent(''.join(linhas))

    antigo = 'if _liq > 360:'
    novo = (
        'if _liq > 360 or '
        '_predicado_curto(self, entrada, saida, e, s, '
        'intervalos, dia_jornada):'
    )

    if fonte.count(antigo) != 1:
        raise RuntimeError('sitio da troca ambiguo')

    fonte = fonte.replace(antigo, novo, 1)
    ambiente = dict(vars(m))
    ambiente['_predicado_curto'] = predicado_curto

    exec(
        compile(
            '\n' * (inicio - 1) + fonte,
            REAL_12.__code__.co_filename,
            'exec',
        ),
        ambiente,
    )

    return ambiente['calcular_periodo']


MOTOR_SONDA = fabricar_motor_em_memoria()


def executar(modo, funcao):
    global ATUAL

    estado = novo_estado(ativar=(modo == 'B'))
    anterior = ATUAL
    ATUAL = estado

    # A: original.
    # A0: instrumento presente, troca financeira desligada.
    # B: troca financeira ligada.
    metodo = REAL_12 if modo == 'A' else MOTOR_SONDA

    try:
        with patch.object(m.Motor12x36, 'calcular_periodo', metodo):
            resultado = funcao()

        if estado['erro']:
            raise RuntimeError('predicado incompleto')

        return resultado, estado

    finally:
        ATUAL = anterior


# RED que morde, com o cadastro REAL da bateria em memoria.
# app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2086-2110
# app/escala/alimentacao.py:24-51
def f7c():
    from ponto.tests.test_o280_bateria_da_lei import _bats, leitura

    d = dt.date(2026, 9, 2)
    ancora = dt.date(2026, 8, 1)

    te = TipoEscala(
        tipo_ciclo='12x36',
        tipo_base='12x36',
        hora_inicio=dt.time(7),
        hora_fim=dt.time(19),
        hora_inicio_intervalo=dt.time(12),
        hora_fim_intervalo=dt.time(13),
        intervalo_modo='fixo',
        minutos_jornada=660,
    )

    ec = EscalaColaborador(
        tipo_escala=te,
        data_inicio=ancora,
        data_ancora_colaborador=ancora,
        ativa=True,
    )

    motor = m.get_motor(
        te, feriados=set(), datas_previstas_trabalho={d},
    )
    motor.celulas_alimentadas = {}
    motor.folgas_alimentadas = {}

    with celulas_do_ato(
        [ec], d - dt.timedelta(days=2),
        d + dt.timedelta(days=2), {},
    ):
        resultado = motor.calcular_mes(
            _bats(
                d,
                (9, 30, 'E'),
                (12, 0, 'S'),
                (13, 0, 'E'),
                (15, 0, 'S'),
            ),
            d, d,
            tipo_escala=te,
            escala_colaborador=ec,
        )

    lido = leitura(resultado)

    return tuple(
        lido[k] for k in (
            'pares', 'abertos', 'trab', 'intra_descontada',
            'intra_indenizada', 'extra',
        )
    )


def conferir_red():
    a, _ = executar('A', f7c)
    a0, _ = executar('A0', f7c)
    b, pred = executar('B', f7c)

    esperado_main = (1, 0, 330.0, 0.0, 0.0, 0.0)
    esperado_b = (1, 0, 270.0, 60.0, 0.0, 0.0)

    print(
        'F7c',
        'campos', (
            'pares', 'abertos', 'trabalhado_min',
            'descontado_min', 'indenizado_min', 'he_min',
        ),
        'main', a,
        'controle', a0,
        'troca', b,
    )

    if (
        a != esperado_main
        or a0 != a
        or b != esperado_b
        or not pred['dias_elegiveis']
    ):
        print('ERRO_F7c_MUTANTE_NAO_MORDEU')
        raise RuntimeError('F7c divergente')


# Porteira de leitura da lavra diaria.
# app/ponto/services/dia_pago.py:369-397
#
# O escritor REAL monta os objetos DiaPago.
# A interrupcao acontece ANTES do atomic e das duas escritas.
def projetar_dia_pago(captura, fechamento, mes):
    novas = None

    def trace(frame, evento, arg):
        nonlocal novas

        if frame.f_code is not REAL_LAVRA.__code__:
            return None

        if evento == 'line' and frame.f_lineno == 393:
            novas = list(frame.f_locals['novas'])
            raise FimProjecao()

        return trace

    resultado = captura['resultado']
    anterior = sys.gettrace()

    try:
        sys.settrace(trace)

        # Argumentos do escritor efetivo.
        # app/ponto/services/fechamento.py:1463-1491
        REAL_LAVRA(
            captura['colab'], mes, ANO,
            periodos=resultado.periodos,
            ft_certa=captura['_ft_certa'],
            ft_feriado=captura['_ft_feriado'],
            ft_sem_escala=captura['_ft_sem_escala'],
            orfaos_por_dia=captura['_orfaos_por_dia'],
            faltas_por_dia=captura['_faltas_por_dia'],
            atraso_por_dia=captura['_atrasos_dia'],
            credito_por_dia=captura['_creditos_dia'],
            reflexo_dsr=fechamento.horas_reflexo_dsr,
            banco=fechamento.saldo_banco_horas,
            abono_por_dia=captura['_abono_dia'],
            previsto_por_dia=captura['_prev_dia_m'],
            realizado_por_dia=captura['_real_dia_m'],
            dia_da_jornada=resultado.dia_da_jornada,
            furos_do_motor=captura['_furos_afirmaveis'],
            versao='motor',
            versao_motor=captura['_carimbo_regua'],
            regua_por_dia=captura['_regua_por_dia'],
            evento_origem='recalcular_fechamento_mes',
        )

    except FimProjecao:
        pass

    finally:
        sys.settrace(anterior)

    if novas is None:
        raise RuntimeError('projecao nao interceptada')

    return novas


def rodar(mes, cid, ini, fim, agora):
    captura = {}
    creditos = {}
    aceitos = {}
    erro_juiz = False

    def trace(frame, evento, arg):
        nonlocal erro_juiz
        codigo = frame.f_code

        if evento == 'call':
            if codigo is REAL_MES.__code__:
                creditos[frame] = Counter()
                return trace

            if codigo in (REAL_F.__code__, REAL_P.__code__):
                return trace

            return None

        l = frame.f_locals

        if codigo is REAL_P.__code__:
            if evento == 'exception' and frame.f_lineno == 664:
                erro_juiz = True

        elif codigo is REAL_MES.__code__:

            # Le a pausa calculada do par candidato ao credito.
            # app/ponto/motor_calculo_v2.py:2838-2844
            if evento == 'line' and frame.f_lineno == 2839:
                creditos[frame][l['_d_a']] += (
                    l['_pc'].intra_descontada
                )

            # Somente o credito realmente admitido.
            # app/ponto/motor_calculo_v2.py:2845-2857
            if evento == 'line' and frame.f_lineno == 2847:
                p = l['_abs'][0]
                aceitos[id(p)] = (
                    p, creditos[frame][l['_d_a']]
                )

            if evento == 'return':
                creditos.pop(frame, None)

        elif codigo is REAL_F.__code__:
            if evento == 'line' and frame.f_lineno == 1389:
                if l['colab'].pk == cid:
                    captura.update(l)

        return trace

    with transaction.atomic():
        anterior = sys.gettrace()

        try:
            sys.settrace(trace)
            retorno = REAL_F(
                mes, ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                calcular_devido=True,
                lavrar_dias_pagos=False,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            )

        finally:
            sys.settrace(anterior)

        if cid not in retorno or not captura or erro_juiz:
            raise RuntimeError('apuracao incompleta')

        if (
            captura['_data_ini'] != ini
            or captura['_data_fim'] != fim
        ):
            raise RuntimeError('janela divergente')

        fechamento = retorno[cid]
        dias = set(dias_da_janela(ini, fim))

        # Mensal efetivo retornado pela porta real.
        # app/ponto/services/fechamento.py:1215-1271,1374-1389
        mensal = ler_campos(fechamento, CAMPOS_MENSAL)

        # Eventos-horas pela autoridade real do exportador.
        # app/folha/export.py:388-475
        eventos = {
            evento: decimal(horas) * 60
            for evento, horas in
            eventos_do_fechamento_da_competencia(fechamento)
        }

        # Rubricas diarias efetivamente produzidas pelo escritor.
        diario = {}
        ajuste = None

        for linha in projetar_dia_pago(captura, fechamento, mes):
            if linha.data is None:
                if ajuste is not None:
                    raise RuntimeError('ajuste duplicado')

                ajuste = ler_campos(linha, dia_pago.CAMPOS_AJUSTE)
                continue

            if linha.data not in dias or linha.data in diario:
                raise RuntimeError('dia pago divergente')

            diario[linha.data] = ler_campos(linha, CAMPOS_DIA)

        if ajuste is None:
            raise RuntimeError('ajuste ausente')

        # Medidas auxiliares lidas do resultado COMPOSTO.
        # A pausa admitida no aberto vem do credito capturado.
        # app/ponto/motor_calculo_v2.py:208-285,2838-2857
        med = defaultdict(Counter)
        r = captura['resultado']

        periodos = r.periodos + r.periodos_ft

        if len({id(p) for p in periodos}) != len(periodos):
            raise RuntimeError('periodo repetido')

        for p in periodos:
            d = r.dia_da_jornada[id(p)]

            if d not in dias:
                raise RuntimeError('dia fora da competencia')

            credito = aceitos.get(id(p), (None, 0))[1]

            valores = {
                'intra_descontada_periodos': p.intra_descontada,
                'intra_descontada_credito_admitido': credito,
                'trabalhado_periodos': p.minutos_trabalhados,
                'base_he_periodos': m._trabalhado_da_base_da_he(p),
                'noturno_relogio_periodos': p.minutos_noturnos_relogio,
                'fora_janela_perio

[truncado em 20000 de 32022 caracteres]

## 18/12 17:59 · sessao 935e6a569de8 · - · - · origem=Ronald (tmux)

As quatro sondas têm autoridades de leitura disponíveis, e os corpos das funções foram encaminhados ao agente principal.

- **1837** — leitor oficial `regua_das_linhas`, app/folha/porta_export.py:286-294.
- **1914** — juízes `marcos_inexistentes` e `marcos_acesos`, app/ponto/services/lastro.py:100-117,180-211.
- **1923** — os 18 colaboradores estão identificados em app/docs/BACKLOG.md:1726. Julgamento pelo `InsumosDoDono`, com `sem_motor=True`, app/ponto/management/commands/e6_oraculo.py:139-195.
- **2118** — classificação pela autoridade `rubrica_da_folga`, app/ponto/calculador/regras.py:370-377.

Execução, duração e resultados em produção [nao verificado].

## 18/12 17:58 · sessao f753583c8091 · - · - · origem=Ronald (tmux)

- Universo mensal pela função `universo_da_competencia(mes, ano)`, independente de fechamento gravado e respeitando o corte de cada empresa. `app/ponto/services/fechamento.py:505-568`.
- Pendências pela leitura do espelho usando `data_do_dia` e `minutos_fora_do_dia`. A porta `apurar` restringe colaboradores ativos, portanto a varredura completa deve chamar o espelho individualmente. `app/ponto/services/he_pendente_lavrado.py:32-85,125-184`.
- Decisões vigentes por `DecisaoHE.objects.vigentes()`. `minutos_na_decisao` é histórico forense e a autorização é por dia. `app/ponto/models.py:1315-1342`.
- Custo histórico mensal de 117 s por competência de frota, aproximadamente 5,85 minutos para as três competências por árvore. Espelho, aproximadamente 24 minutos por árvore, extrapolando 532 colaboradores em sete minutos. Custo atual [nao verificado]. `app/ponto/services/fechamento.py:2041-2044`, `app/ponto/services/he_pendente_lavrado.py:4-7`.
- As rubricas diárias exatas podem ser observadas na função mensal em modo leitura e projetadas pela função real `dia_pago.lavrar`, interceptando exclusivamente o `delete` e `bulk_create` para manter seus objetos em memória. `app/ponto/services/fechamento.py:1383-1389,1464-1498`, `app/ponto/services/dia_pago.py:394-397`.
- A dobra já integra `horas_extras_100_feriado`, subconjunto de HE100, inclusive a folga-feriado pertinente. Descontar uma vez da soma HE50+HE100. `app/ponto/services/dia_pago.py:197-210,259-277`, `app/ponto/motor_calculo_v2.py:1994-2015`.

Nenhum arquivo alterado. Execução na sombra [nao verificado].

## 18/12 17:58 · sessao 9f268f9e10d0 · - · - · origem=Ronald (tmux)

As três linhas são sondáveis pela cópia.

- **2573**: `particionar_verbos` é leitor do comando de arquivamento. O ramo escritor começa após a saída do modo DRY. `app/chamados/services/verbos.py:30-62`, `app/chamados/management/commands/arquivar_prescritos.py:47-101`.
- **2578**: C6, lâmpada e tranca podem ser consultados em leitura. `app/chamados/juizes.py:974-1110,1130-1152,1346-1384`.
- **2753**: a tarefa do dia possui precedente de instrumentação explicitamente somente leitura, com o PK do usuário de sistema fornecido previamente ao memo. Isso evita `get_or_create`. `app/chamados/management/commands/diff_e3_sombra.py:109-145`, `app/core/utils.py:6-18`.

Corpos das três funções e ressalvas sobre o guard SQL enviados ao agente principal. Execuções em produção [nao verificado].

## 18/12 17:58 · sessao 60b7907a12be · - · - · origem=Ronald (tmux)

- `_disputar` comprova espera pelo PID da conexão principal e pelo SQL de Empresa. Os limites de 10/18/20 segundos podem produzir falso vermelho sob carga. A conexão principal não recebe `statement_timeout`, e o `join` não encerra uma thread ainda viva. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:127–184` (x1).
- As corridas do callback verificam apenas setembro intacto. O callback pode tomar a trava sem produzir efeito mensal e satisfazer os testes. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:524–555` (x1), `app/ponto/portas/celula.py:612–631` (base).
- O teste sem banco permanece incompatível com os novos imports de `travar_colaboradores_do_evento`. O módulo simulado não fornece o símbolo. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:83–87`, `:323–382`, `app/escala/services/cadastro_tipo.py:156` (x1).
- As fixtures do comando têm fundamento para gerar a rubrica 8069 pelo gravado. `app/folha/management/commands/regerar_txt_dominio.py:91`, `app/folha/export.py:830–847`, `:465–466`, `:1476–1477`. Execução [nao verificado].
- O teste de reentrega deveria confirmar o novo registro e a trilha. Atualmente aceita a existência de entrega anterior junto ao HTTP 200. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:297–302`, `:943–955` (x1).

Mutante da revogação, com contexto da base inalterada e teste alvo em `app/ponto/tests/test_previsto_zerado_sem_guarda.py:213` (x1):

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -700,7 +700,7 @@ def competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None):
     _vig = so_vigentes(anotar_vigencia(list(ExportacaoDominio.objects.filter(
         empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])))
         if exportacoes is None else list(exportacoes))
-    vig = _vig[0] if _vig and _vig[0].invalidada_em is None else None
+    vig = _vig[0] if _vig else None
     if registro:
         return vig
     return vig is not None
```

Aplicação e execução [nao verificado].

## 18/12 17:58 · sessao 26044f7aebbf · - · - · origem=Ronald (tmux)

A forma exata de colher o diário é interceptar `_forma_da_leitura` durante `recalcular_fechamento_mes(..., somente_leitura=True)`, usar seus insumos na função real `dia_pago.lavrar` e interceptar em memória as duas operações finais de persistência. `app/ponto/services/fechamento.py:1383-1389,1464-1498`, `app/ponto/services/dia_pago.py:377-395`.

- Universo oficial, inclusive sem fechamento anterior — `app/ponto/services/fechamento.py:505-568,1166-1180`.
- Rubricas completas — `CAMPOS_DIA` e `CAMPOS_AJUSTE`, `app/ponto/services/dia_pago.py:31-46`.
- Dobra excluída uma vez — HE50 + HE100 − HE100_feriado, sem somar componentes noturnos novamente. `app/ponto/services/dia_pago.py:204-208,259-266`.
- Decisão vigente é binária por colaborador e dia. `minutos_na_decisao` é fotografia histórica. `app/ponto/models.py:1338-1399`.
- Pendência integral da frota — `dias_na_janela` e `minutos_fora_do_dia`. `apurar` restringe a ativos. `app/ponto/services/he_pendente_lavrado.py:60-88,147-159`.
- Estimativa histórica do mensal para três competências, por árvore, aproximadamente 6–13,5 minutos. `app/ponto/services/fechamento.py:204,2043`. Duração desta medição [nao verificado].

Detalhes encaminhados ao agente principal. Nenhuma execução do banco [nao verificado].

## 18/12 17:57 · sessao a8008a3f8ea3 · - · - · origem=Ronald (tmux)

As quatro sondas são viáveis por leitura dos juízes reais. Encaminhei ao agente principal os corpos das funções, os critérios e as referências.

- 1462 — Pareador e autoridade do vínculo. `app/ponto/turnos.py:592-607,3295-3389`
- 1622 — Derivação do realizado usada pelo escritor. `app/ponto/services/fechamento.py:1334-1337`
- 1674 — Validação vigente e juiz da folga lançada. `app/chamados/models.py:4164-4202`, `app/ponto/precedencia.py:212-237`
- 1795 — Retrato recortado à matrícula sintética, enriquecido pelo juiz da Gestão de HE. `app/ponto/services/gestao_he.py:234-395`

Resultados e duração em produção [nao verificado].

## 18/12 17:57 · sessao 7ce983026ad9 · - · - · origem=Ronald (tmux)

- Porta de pertença integral, `turnos_do_colab(c, None, None, ate=agora)`, com identidade por PK e recorte posterior pelo comparador. `app/ponto/turnos.py:1864-1882,3140-3232`.
- Leitor C9, `pares_separados_pelo_teto(ts)`. Na main, situação implícita `separado`. Na candidata, situação explícita conforme x_3. A isenção deve exigir o mesmo par de PKs separado→fechado com aviso, com preservação da composição. `app/ponto/turnos.py:190-220,1885-1963`.
- Realizado, `realizado_do_dia(c, d, turnos=ts)._asdict()`. Vínculo, `vinculo_do_dia_carregado(c.pk, d)`. `app/ponto/turnos.py:581-584,757-777`, `app/escala/alimentacao.py:301-328`.
- Universo financeiro pela autoridade, `universo_da_competencia(mes, 2026, empresa_id)`. Para pertença, considerar também todos os colaboradores com batidas apuráveis. `app/ponto/services/fechamento.py:505-566`, `app/ponto/turnos.py:2992-3026`.
- Custo histórico do mensal de frota, 117 segundos por competência, aproximadamente 5,85 minutos por árvore para três competências. Custo atual e carga adicional [nao verificado]. `app/ponto/services/fechamento.py:2043`.

## 18/12 17:56 · sessao cafba887437f · - · - · origem=Ronald (tmux)

- **Decisão 1 parcial.** Wizard e Limbo passaram a adquirir Empresa → Colaborador antes de editar o template. A frota corrente e futura ainda reexecuta a seleção e pode encontrar um novo vínculo de outro colaborador após a confirmação inicial. Nesse caso, o novo helper pode levantar `EntregaNaoTravada`, subclasse de `RuntimeError`. `app/escala/services/cadastro_tipo.py:342-372`, x_1 `app/escala/services/cadastro_tipo.py:157`, `app/folha/export.py:645-665`.

- **Plano de Folgas parcial.** A ordem nominal é Empresa → Colaborador → vínculo, mas a Empresa vem de instância anterior à espera. A transferência concorrente pode deixar o dono relido em outra Empresa, levando o recálculo a barrar a escrita por ordem de trava ou empresa alterada. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/services/fechamento.py:1115-1138`.

- **Inversão concreta do posto.** A propagação agora toma Empresa → Colaborador → Posto. A retratação mantém Posto → Colaborador. A alteração do município também segura Posto antes de regenerar dias com cobrança viva, adquirindo Empresa → Colaborador depois. Há ciclo possível entre os atos. x_1 `app/colaboradores/services/feriado_do_posto.py:366-368`, HEAD `app/colaboradores/services/feriado_do_posto.py:347-355`, `app/chamados/models.py:315-326`, `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:989-998`, `app/ponto/portas/celula.py:267-279`.

- **Decisão 2 parcial.** A tela do posto permite modificar seu `empresa_id`. `transferir_posto` utiliza o posto carregado antes da espera. Uma alteração concorrente pode fazê-lo salvar a Empresa antiga do posto. `app/colaboradores/views.py:789`, `:899-929`, `:1501`; x_1 `app/colaboradores/views.py:1518-1523`.

- **Vínculo e escala-auto.** O vínculo continua consumindo o veredito calculado antes da trava, inclusive piso baseado no corte, situação e snapshot. Escala-auto calcula a próxima competência e grava o template derivado antes do helper. `app/colaboradores/services/vinculo.py:64-86`, `:99-142`, x_1 `:209-220`, `app/escala/services/escala_auto_executor.py:24-31`, `:99-103`.

- **Decisão 4 parcial.** O POST de aprovação agora chama `trancar_periodo` dentro da transação. Para competências grandes, o processo externo nasce antes do commit e pode medir a tranca ainda invisível. x_1 `app/ponto/views.py:1403-1404`, `app/ponto/services/fechamento.py:1834-1839`, HEAD `app/chamados/services/competencia_trancada.py:305-332`.

- A prévia de feriado engloba todos os segmentos em um atomic, podendo disparar `RuntimeError` por acumulação fora da ordem de PK. Essa entrada é exclusiva da sombra. HEAD `app/colaboradores/services/feriado_do_posto.py:224`, `:399-401`, `:418-424`.

A ocorrência efetiva das corridas, dos deadlocks e das exceções em produção está [nao verificado].

## 18/12 17:55 · sessao e13e7f325aee · - · - · origem=Ronald (tmux)

O sítio da troca em memória é `app/ponto/motor_calculo_v2.py:3068`. Ampliar a guarda com o predicado de elegibilidade preserva os cálculos existentes de desconto integral, base HE e indenização (`:3072-3094`).

A substituição deve alcançar o método da classe `Motor12x36`, incluindo Plantão, CE e Intermitente (`:3831-3856,3868`). A L-084 usa as pontas originais do par e do dia geométrico, alimentando o juiz existente (`:1737-1749,1769-1790,2186-2202`).

A fixture F7c efetiva possui cadastro **07–19**, com pausa 12–13 e batidas 09:30/12/13/15 (`app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2106-2110`). A reprodução sem lavra pode utilizar cadastro transitório, `_bats`, `montar_periodos` e `calcular_periodo`, exigindo 330/0/0 na main e 270/60/0 na intervenção. Execução [nao verificado].

A autoridade de vínculo, inclusive nas bordas geométricas, está em `app/ponto/services/fechamento.py:266-276`, usando `vinculo_do_dia`. A atribuição financeira continua pela data publicada pelo cálculo mensal (`app/ponto/motor_calculo_v2.py:2742-2744,2847`).

## 18/12 17:55 · sessao 1dd5bbd156d7 · - · - · origem=Ronald (tmux)

A projeção diária pode chamar `dia_pago.lavrar` em uma cópia da função em memória, substituindo exclusivamente a persistência final por `return novas`. Seus argumentos vêm do fechamento real capturado na linha 1389. Isso preserva folga trabalhada, feriado, créditos, horas órfãs e rubricas de ajustes. `app/ponto/services/dia_pago.py:160-397`; `app/ponto/services/fechamento.py:1463-1491`.

O F7c real utiliza cadastro **07–19**, pausa 12–13, e batidas 09:30/12/13/15. Sua reprodução pode usar `TipoEscala` e `EscalaColaborador` não salvos, `_bats`, `get_motor`, `celulas_do_ato` com mapa vazio e `calcular_mes`. A execução permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2086-2110`; `app/escala/alimentacao.py:24-51`.

## 18/12 17:54 · sessao 5e721f000ef6 · - · - · origem=Ronald (tmux)

**Bloqueios encontrados por leitura estática:**

- `validar_inline` trava Colaborador antes de chamar a validação, inclusive para `declara_falta`. O novo helper exige Empresa anterior ao Colaborador e levanta `EntregaNaoTravada`, subclasse de `RuntimeError`. `app/chamados/views_cobrar.py:172`, `:218`, `:226`; `app/chamados/services/validacao.py:759`; pós-x_1 `app/chamados/services/materializacao.py:2372`, `app/ponto/services/fechamento.py:2399`; `app/folha/export.py:645`, `:659`.
- Fio e lote de validação ainda podem entrar com Colaborador travado quando a pergunta principal tem outro motivo, mas a materialização da disputa alcança uma irmã `declara_falta` pronta. `app/chamados/services/fio.py:874`; `app/chamados/services/validacao.py:862`, `:1199`; `app/chamados/services/materializacao.py:2494`.
- Edição administrativa de férias trava Agendamento e Período antes de `_trocar_janela`, que agora trava Empresa e Colaborador. A concorrência com cancelamento tem ordem inversa. `app/ferias/views.py:471`, `:537`, `:542`; pós-x_1 `app/ferias/services.py:700`, `:734`.
- Aprovação de solicitação trava a Solicitação antes de Empresa e Colaborador. `app/ferias/views.py:802`, `:818`; pós-x_1 `app/ferias/services.py:785`.
- Regularização de retorno grava Justificativa antes de adquirir Empresa/Colaborador pela porta de ausência. A aprovação concorrente da justificativa tem ordem inversa. `app/ponto/services/regularizacao.py:87`, `:89`, `:116`; pós-x_1 `app/ponto/services/justificativa.py:155`, `:172`.

As aprovações direta e em lote de justificativa, a materialização retroativa e o Resolver passam a adquirir Empresa/Colaborador antes dos respectivos donos inferiores, preservando o atomic por item. `app/ponto/views.py:1871`; `app/ponto/services/justificativa.py:168`, `:526`; pós-x_1 `app/ponto/services/veredito_celula.py:259`.

O helper confirma conjunto e FK com releitura e rollback do savepoint, exige posição da Empresa no registro de travas e rejeita nova PK fora de ordem. Pós-x_1 `app/ponto/services/fechamento.py:2392-2417`.

Ocorrência em produção e resultados dos testes [nao verificado]. [nao verificado]

## 18/12 17:53 · sessao ca603e993001 · - · - · origem=Ronald (tmux)

- Universo e janelas: `universo_da_competencia` e `janela_fechamento`, conforme `app/ponto/services/fechamento.py:505-568,746-750`.
- Proteções reais: `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`, em `app/ponto/services/fechamento.py:1867-1889,1932-1944`.
- Mensal efetivo: capturar o objeto retornado pela leitura em `app/ponto/services/fechamento.py:1389`, com `calcular_devido=True`.
- Diário efetivo: executar `dia_pago.lavrar` com os argumentos de `app/ponto/services/fechamento.py:1460-1499`, interceptando a linha 393 de `app/ponto/services/dia_pago.py` antes da persistência. A variável `novas` já contém todos os objetos calculados, inclusive o ajuste mensal sem dia.
- Campos financeiros e unidades: `app/ponto/services/dia_pago.py:34-44`. Eventos-horas do exportador: `app/folha/export.py:388-475`.
- Execução na sombra e resultados [nao verificado].

## 18/12 17:53 · sessao e375e2d5179f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: redesenhar o momento do fecho autorizado e completar o DIFF financeiro | onde: app/ponto/turnos.py:1283-1286

**DECIDIDO PELA LEI L-085, L-123 e LEI-AKITA 9: redesenhar | contestavel.** O segundo laudo demonstra que restringir o predicado de elegibilidade foi insuficiente para preservar a pertença dos pares seguintes. `app/docs/LEIS.md:119,146`, `CLAUDE.md:30-31`.

A cópia disponível contém o fecho anterior à n1e. As referências à candidata correspondem ao patch x_6. Identidade Git e execução da n1e [nao verificado].

## 1. Bloqueio 1 — pertença

### Mesma família, outra geometria

Os dois verificadores encontraram regressões causadas pela alteração da lista de turnos que `_vespera` consulta durante o pareamento. A diferença está na elegibilidade do primeiro par.

| Laudo | Primeiro par | Segundo par prejudicado |
|---|---|---|
| x_1 | 390 min, teto da jornada 960 | 30 min |
| x_2 | 870 min, teto da jornada 732 | 180 min |

`app/ponto/turnos.py:85-89,1283-1286`, x_6, `app/ponto/turnos.py:1456-1460`.

A guarda da n1e resolveu a geometria específica de x_1. O primeiro par de x_2 satisfaz integralmente a classe autorizada. Portanto, apertar novamente a elegibilidade excluiria casos que o aval manda fechar. `app/docs/CORTES.md:730-733`.

### Menor cura local

Em `_vespera`, reconhecer que um turno fechado pela nova exceção ocupava a véspera quando permanecia aberto. O carimbo existente permite identificar esse fechamento. x_6, `app/ponto/turnos.py:176-180,1293-1299,1513-1514`.

Isso resolveria a geometria imediata de x_2:

- D recebe os 870 min do primeiro par, com excesso de 138 min.
- D+1 conserva os 180 min do segundo par.

`app/ponto/turnos.py:85-89,307-315,1283-1286`.

**Essa cura local é insuficiente para a família inteira.** Na main, a separação também produz uma saída órfã, cuja existência pode ocupar outro dia nas consultas posteriores. A n1e elimina essa ocupação ao fechar antecipadamente o par. `app/ponto/turnos.py:1459-1460,1283-1286`.

Um RED adicional deve exercitar justamente esse efeito. Conservar o primeiro par de x_2, cadastrar D+1 com marcos 21:30–05:42 e deslocar o segundo par de 05:00–08:00 para D+2. A saída órfã de D+1 ocupa aquele dia na main. O fechamento antecipado permite que o segundo par seja puxado para D+1. Derivação estática de `app/ponto/turnos.py:293-315,1283-1286,1459-1460`. Execução [nao verificado].

### Trajetórias alcançadas

- Os **11 pares de origem**, todos atravessando a meia-noite, passam pela nova trajetória de fechamento antecipado nas geometrias fornecidas.
- Os **3 domingos representativos da competência 10** também passam por ela.
- São **14 pares**, incluindo os dois de 29/11 já contados entre os onze. Todos podem alterar os insumos das consultas seguintes de `_vespera`.

x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-75`.

O col879 sintético acrescenta outro controle dessa classe, com 1.287 min e excesso de 507 min. x_6, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

Quantidade de pares seguintes efetivamente afetados na frota [nao verificado].

### Medida necessária

Comparar, pela identidade das batidas, os resultados completos de `turnos_do_colab` na main e na candidata, incluindo os dias seguintes a cada fechamento novo. Registrar dia julgado, abertura, orfandade, composição das batidas, realizado e C9. A contagem precisa abranger todas as ocorrências, inclusive mudanças de vínculo e de competência. `app/ponto/turnos.py:1955-1963`, `CLAUDE.md:26-27`.

Há também um efeito independente a conferir no motor. O fechamento novo disponibiliza um fim de período que pode acionar a herança de até seis horas. Preservar a pertença no pareador, isoladamente, é insuficiente para certificar o dia pago. `app/ponto/motor_calculo_v2.py:2663-2691,2707-2716`.

## 2. Bloqueio 2 — PRONTO financeiro

**O PRONTO é por colaborador da frota**, originalmente nas competências 10 e 11, estendido à medida das competências 10, 11 e 12 pelo corte de 13:20. A dobra de feriado devida pelo ciclo tem exclusão expressa. `app/docs/PROMPTS.md:3995,4001`, `app/docs/CORTES.md:732-733`.

O caso possível constitui teste adversarial e evidencia um caminho financeiro que precisa ser medido. Sua ocorrência em produção permanece [nao verificado]. [nao verificado]

### Contraexemplo da janela ativa

Com marcos 21:30–05:42 e batidas 00:00–22:00 em D:

| Medida | Minutos |
|---|---:|
| Vão | 1.320 |
| Teto | 732 |
| Distância circular da entrada, no pareador | 150 |
| Distância ancorada da entrada, no motor | 1.290 |
| Distância ancorada da saída, no motor | 462 |

O pareador permite o fechamento e o motor afasta a janela pela L-084. Com previsto líquido de 432 e intervalo suprimido de 60, a consequência potencial é **828 min de HE**, sendo 120 HE50 e 708 HE100. `app/ponto/turnos.py:333-346,1446-1453`, x_6, `app/ponto/turnos.py:1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1746-1758,3151-3165`.

A execução deste caso [nao verificado].

### O DIFF da n1e precisa entregar

Para cada competência, colaborador e dia:

- Identidade dos pares, dia da jornada e vínculo.
- Vigência da janela, situação das duas pontas, piso, extra declarada e decisões vigentes.
- HE pendente e rubricas pagáveis antes/depois, incluindo HE50, HE100, componentes noturnos e de feriado, trabalhado, intrajornada e demais rubricas afetadas.
- Dobra efetivamente devida pelo ciclo e saldo de HE paga sem decisão após sua exclusão.

`app/ponto/services/espelho.py:741-768`, `app/ponto/services/he_pendente_lavrado.py:98-116`, `app/ponto/services/dia_pago.py:197-210`, `app/docs/CORTES.md:730-733`.

O fechamento exige **nenhum aumento residual de HE paga sem decisão por colaborador e competência**, com cada alteração diária explicada. A dobra integra HE100 e deve ser descontada uma única vez. `app/docs/PROMPTS.md:3995`, `app/ponto/motor_calculo_v2.py:349-357,1994-2016`.

Os 1.728 min citados no laudo anterior correspondem aritmeticamente a quatro dobras de 432. A incidência dessas quatro dobras na frota [nao verificado].

Portas da medida:

- `recalcular_fechamento_mes(..., somente_leitura=True)` para o mensal. `app/ponto/services/fechamento.py:648-670`.
- `espelho_do_colab` e `he_pendente_lavrado.apurar` para pendências e decisões. `app/ponto/services/espelho.py:1258`, `app/ponto/services/he_pendente_lavrado.py:125`.
- Resultado diário pela autoridade consumida por `dia_pago.lavrar`. `app/ponto/services/fechamento.py:1464-1478`, `app/ponto/services/dia_pago.py:197-210`.

O universo deve incluir colaboradores sem fechamento gravado anterior, excluídos pelo recorte atual de `diff_frota.medir`. `app/ponto/services/diff_frota.py:61-88`.

**x_7 ainda não entrega essa medida.** O `diverge=0` informado pertence ao carimbo da sombra da n1d. `bin/sombra.sh:545-553`. Resultado financeiro da n1d e da n1e [nao verificado].

## 3. Portão do PRINCÍPIO

| Bloqueio | Prova disponível | Prova faltante |
|---|---|---|
| 1 — pertença | Contraexemplo estático com produtor identificado em `app/ponto/turnos.py:1958-1961` | Reprodução pela porta `turnos_do_colab` com cadastro, batidas e vínculo, seguida de conferência do dia pago. [nao verificado] |
| 2 — dinheiro | Caminho até o escritor identificado e N9 escrito pela porta do espelho. x_6, `app/ponto/tests/test_teto_vira_aviso.py:441-453` | Execução dos controles financeiros, reprodução do caso de 828 min e DIFF integral. [nao verificado] |

O PRINCÍPIO exige reprodução por porta de produção ou dado real. A identificação estática de um produtor estabelece alcançabilidade candidata. A execução permanece necessária. A dúvida bloqueia. `CLAUDE.md:162-170`.

Uma reprodução com dados sintéticos pela porta real pode cumprir a prova da LEI-AKITA 6. A ocorrência na frota é uma medida adicional, exigida expressamente pelo aval financeiro. `CLAUDE.md:165-166`, `app/docs/CORTES.md:733`.

## 4. Contrato da próxima volta — redesenhar

### Desenho

A decisão do excesso permanece no fecho E→S. A materialização do fechamento autorizado deve ser adiada até que o pareador tenha julgado os pares seguintes, aproveitando a fronteira dos pós-passes que já existe. `app/ponto/turnos.py:1453-1463,1503-1508`.

O desenho candidato deve:

1. Determinar a admissibilidade e o dia do par pelo juiz existente, guardando a decisão e a identidade das pontas.
2. Conservar, durante o julgamento dos pares seguintes, os turnos aberto e órfão que sustentam a ocupação original.
3. Efetivar o fechamento autorizado na fronteira final, respeitando a sobrevivência das pontas e as decisões de pausa, O68b e O95.

`app/ponto/turnos.py:319-331,1014-1088,1162-1174,1283-1286`, `CLAUDE.md:11-16`.

Isso elimina a causa da família de regressões de ocupação em fluxo para os fechamentos efetivamente adiados. A interação com absorção, pós-passes, carimbo e herança do motor precisa dos REDs abaixo. Correção integral desse desenho [nao verificado].

### Sítios

- `parear_turnos`, fecho E→S e fronteira final. `app/ponto/turnos.py:1428-1511`.
- Escritor e leitor do carimbo, com identidade e sobrevivência do par. x_6, `app/ponto/turnos.py:176-219`.
- Bateria `test_teto_vira_aviso.py` e controles existentes do pareador. x_6, `app/ponto/tests/test_teto_vira_aviso.py:57-218`.
- Instrumentação da medida pelas portas reais, sobre a mesma sombra carimbada. `bin/sombra.sh:588-628`.

A alteração é de sequência técnica dentro do juiz único, nos limites da MENOS-E-MAIS. `CLAUDE.md:175-179`.

### REDs pela regra

| Caso | Resultado exigido |
|---|---|
| x_2, segundo par diurno | 870 min em D, excesso 138; 180 min em D+1 |
| x_2, dia seguinte sem marcos ou com marcos iguais | Mesma pertença do segundo par |
| Variante D+2 descrita acima | 870 min em D e 180 min em D+2 |
| x_1, duas geometrias | 390 min em D−1; respectivamente 30 ou 270 min em D |
| N7 | 480 min em D−1, zero C9 |
| 11 pares de origem | 778–783 min, excesso 46–51, uma C9 por par |
| 3 domingos representativos | 780 min, excesso 48 |
| col879 | 1.287 min, excesso 507, primeira entrada aberta |
| Bordas do teto 732 | 732 sem aviso; 733 e 1.560 com aviso; 1.561 separado |
| Previsto de 23 h | Teto 1.620, par de 1.561 min fechado sem aviso |
| Pausa deslocada N8 | Pontas aceitas, vão 960 min, um aviso |
| Janela integral comum | Base 492; 288 pendentes; HE50/100 zero; intra indenizada 60 |
| Feriado devido pelo ciclo | Dobra 432 min, HE50 zero |
| Saída desligada | Controle financeiro de 48 HE50 |
| Janela desligada ou sem vigência | Controle financeiro de 120 HE50 + 168 HE100 |
| Janela integral afastada pela L-084 | Controle adversarial de 120 HE50 + 708 HE100 |

`app/ponto/turnos.py:85-89,307-315,1070-1087`, x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-260,367-393,441-453`, `app/ponto/motor_calculo_v2.py:1746-1758,1928-1948,3151-3165`.

Os três últimos controles financeiros documentam o risco pela regra atual. O aceite financeiro depende do DIFF e, caso haja saldo positivo real, da cura nos sítios já autorizados pelo `!`. `app/docs/PROMPTS.md:3985,3990,3995`.

Mutantes devem morder a antecipação indevida da materialização, a perda da identidade, a classe civil, a retirada das 26 h e o carimbo incorreto. RED executado, mutantes e inteira [nao verificado].

### Fora da fatia e donas

| Saldo | Destino |
|---|---|
| Comercial, L-084 geral, DIA e NOTURNO D+1 | MOTOR-LE-O-TURNO, fila k/N |
| Partido | Fora pelo aval de 10:13 |
| INTERVALO | INTERVALO-PRE-ASSINALADO-CONTRATO |
| Par longo de dono CADASTRO ou BATIDA | Lista do admin, L-099 |
| Filas 2, 4 e 5 do laudo, herdadas da C9 | ESMERIL |
| Fila 1, perda do carimbo ao reparear | Conferir produtor real; se comprovada regressão desta fatia, MOTOR 1/N |
| Comentários atingidos pelo diff | Própria MOTOR 1/N; restantes, ESMERIL |

`app/docs/BACKLOG.md:2538,2903`, `app/docs/PROMPTS.md:3990,3995`, `CLAUDE.md:162-170`, `app/docs/LEIS.md:124`.

Toda regressão de pertença ou dinheiro criada pela volta continua sendo responsabilidade da 1/N, inclusive se aparecer no consumidor do motor. `CLAUDE.md:162-168`.

A competência 09 conserva sua guarda. A 10 e a 11 recalculam pela L-113, com a diferença da 10 encaminhada ao DP. `app/ponto/services/fechamento.py:39-53`, `app/docs/LEIS.md:160`, `app/docs/CORTES.md:725,731`.

**LEI-AKITA:** origem=`parear_turnos`, testemunha=`_data_do_turno`, `_teto_da_jornada` e `turno_cruza_meia_noite`, RED=matriz acima, quem-mais-le=censo x_5, juízes novos=0, padrão=juiz único. `CLAUDE.md:59-65`, `app/docs/GLOSSARIO.md:12`.

Pouso condicionado à reprodução, REDs, mutantes, inteira, DIFF integral e opus final, conforme o rito de mão única. `CLAUDE.md:159-174`, `app/docs/CORTES.md:733`.

## 5. Perguntas de lei

**0.** A classe, a pertença, a exclusão da dobra e a condição financeira já possuem autoridade escrita. O problema remanescente é de desenho técnico e prova. `app/docs/LEIS.md:117,119,138,146`, `app/docs/CORTES.md:730-733`, `CLAUDE.md:199-220`.

## 18/12 17:51 · sessao 692f023250dc · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 2 dívidas de código e 7 obras decididas por entrega ou absorção | decididas 9 | sonda 8 | sem prova 15 | proximo: executar a sonda de leitura | onde: app/docs/BACKLOG.md:1459-2174.

| BACKLOG linha | obra | balde ou SONDA ou SEM PROVA | prova ou o que resolveria | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | O novo split consta em `app/docs/BACKLOG.md:1132`. A causa da divergência original exige DIFF triplo da frota na sombra pelo instrumento `app/ponto/management/commands/diff_calculador.py:23-55,76-102`. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete colaboradores pelo pareador real e pelo gravado. `app/ponto/turnos.py:592-607,3295-3394`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | Há reabertura por `on_commit` em `app/ponto/signals.py:293-312`, passando por `app/chamados/services/materializacao.py:1375-1397` e `app/chamados/models.py:2672-2691`, fora da proteção K6. Classe autorizada em `app/docs/PROMPTS.md:3035`. Quantidade atual dos sítios [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 resolveu parte do item 6. O topo ainda lê totais com composição distinta da coluna paga, que inclui folga trabalhada. `app/relatorios/pdf_espelho.py:448,465,615-620,696-706`, `app/relatorios/cartao_pela_celula.py:89-106`, `app/ponto/services/dia_pago.py:926-949`. Itens 7 a 9 [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Falta decisão nominal de dinheiro. Medida posterior de 12 colaboradores e 219,02 h, com aval pendente, em `app/docs/RELATO.md:11737-11742`. | sim |
| 1622 | O171 | SONDA | Comparar o realizado gravado do col369 com a derivação da grade usada pelo próprio escritor. `app/ponto/services/fechamento.py:1286,1334-1337`, `app/ponto/services/dia_pago.py:399-436`. | sim |
| 1660 | O210 | ABSORVIDA — FOLHA-ESTRATIFICA-1712-1845 | Remedição posterior encontrou 161 colaboradores na competência 10 e encaminhou as causas às respectivas obras. `app/docs/BACKLOG.md:2618-2619`, `app/docs/PROMPTS.md:3982`. Quitação financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | Exige comparação integral TXT a TXT na sombra e comprovação da entrega da pauta ao DP. `app/docs/BACKLOG.md:1663,1751`. | sim |
| 1674 | O246 | SONDA | Remedir o estoque de aceites sem folga materializada pelo juiz atual. Os 103 dias encaminhados ao DP constam em `app/docs/BACKLOG.md:1650`. Juiz em `app/ponto/precedencia.py:194-218`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. O canal mascarado da sombra consta em `app/docs/RELATO.md:8470`. | não |
| 1795 | O312 | SONDA | A matrícula sintética 1805 está identificada em `app/docs/BACKLOG.md:1789`. Consultar o universo autorizável da Gestão de HE por `app/ponto/services/gestao_he.py:397-434`. | não |
| 1815 | O319 | SEM PROVA | Smoke dos três passos, incluindo sair e voltar do aplicativo e conferir a fila do supervisor. `app/docs/BACKLOG.md:1815`. | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | Autópsia das batidas por PK, sobras, retrato da HE e censo dos vigilantes. `app/ponto/services/espelho.py:779-849`, `app/relatorios/pdf_espelho.py:592-617`, `app/ponto/services/he_pendente_lavrado.py:313-327`. | sim |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | Recuperar a foto histórica e medir as quatro variantes com o mesmo dado, além do RED nominal da estrela. `app/docs/BACKLOG.md:1832`. | sim |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SONDA | Carimbo legado em `app/ponto/models.py:311-313,379`. Leitor oficial em `app/folha/porta_export.py:286-315`. | sim |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | Recuperar medição de duração posterior ao pouso no placar de execução. O instrumento preserva amostras antigas em `bin/crons_duracao.py:101-118`. | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SONDA | Conferir os dois chamados literais pela autoridade dos marcos acesos e inexistentes. `app/ponto/services/lastro.py:100-117,180-211`, `app/ponto/services/cartorio.py:2294-2328`. | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SONDA | Remedir o estoque e consultar o juiz de dono dos resíduos. `app/folha/export.py:125-143`, `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. | sim |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN | Despacho específico do selo em `app/docs/RELATO.md:3916,5986,5996`. Desaparecimento da intermitência [nao verificado]. | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | Construção condicionada à decisão de aplicar o passivo. `app/chamados/management/commands/reparar_passivo_desligamento.py:19-39`, `app/docs/RELATO.md:10038,10099`. | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | ABSORVIDA — CODEX-FECHA-A-VOLTA-VIVA e COLHEITA-NUM-BASH | Conduta incorporada em `app/docs/BACKLOG.md:2316,1531` e `.claude/skills/codex-e-agentes/SKILL.md:61-71`. Aplicação registrada em `app/docs/RELATO-ARQUIVO.md:57308,57330`. | não |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Recuperar o ato de ativação posterior à aprovação do rascunho. `app/docs/RELATO.md:11030,11061,11085-11086`. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | DIFF integral na sombra e lista das exportadas. Permanecem 231 excluídos e cobertura falsa em `app/docs/RELATO-ARQUIVO.md:48645-48654`. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 publicado em `app/docs/RELATO-ARQUIVO.md:55242-55252`, com tabela e lista do admin em `app/docs/RELATO-ARQUIVO.md:47703-47718`. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos disponíveis, tokens por turno e repartição sessão/agentes publicados em `app/docs/RELATO-ARQUIVO.md:55203-55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Quatro casos pelas autoridades de vínculo, feriado, escala certa e rubrica. `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS | Destinação dos nove vermelhos confrontada em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883-55896`. Falta prova do ato humano e do aviso ao DP exigido em `app/docs/RELATO.md:10503`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Recuperar pauta efetivamente emitida e hashes históricos dos fechamentos. Ensaio documentado em `app/docs/RELATO.md:10472,10482,10488`. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Recuperar relatório da execução v11k e prova do rollback. `app/docs/RELATO.md:10474,10489-10490`. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, com 26/26 rollbacks, publicados em `app/docs/RELATO-ARQUIVO.md:48423-48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Recuperar código do despertador externo e trilha de heartbeat. Alvo em `app/docs/BACKLOG.md:2174`, congelamento e revogação em `app/docs/RELATO.md:14459,14463`. | não |

**Balanço das decididas:** 3 FEITAS, 4 ABSORVIDAS, 2 DIVIDAS e 0 MORTAS, conforme a tabela.

## Resultado da sonda → balde

Os critérios abaixo são fixados antes da execução. Universo insuficiente, erro ou limite excedido deixam a respectiva obra SEM PROVA.

| BACKLOG | medida | resultado → balde |
|---:|---|---|
| 1462 | `zero_ausente_sem_vinculo` | Tupla com contagem de fechamentos zerados com par, ausentes com par e casos com par sem vínculo. Todos zero em universo 7 → MORTA quanto ao achado nominal atual. Positivo → SEM PROVA até determinar o dono e eventual ato financeiro. `app/ponto/services/espelho.py:1229-1239`. |
| 1622 | `delta_min` | Zero em universo 1 → FEITA quanto à convergência atual do col369. Diferente de zero → DIVIDA no gravado frente à ata. Identidade do primeiro evento posterior [nao verificado]. `app/ponto/services/fechamento.py:1334-1337`. |
| 1674 | `aceite_sem_folga` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA até decisão sobre competência, precedência e trilha do lote. `app/ponto/services/declarar_dia.py:78-95`, `app/docs/BACKLOG.md:1650,1674`. |
| 1795 | `casos_autorizaveis` | Positivo → FEITA, insumo sintético disponível. Zero → SEM PROVA, precisa localizar outro sintético ou preparar o caso. `app/ponto/services/gestao_he.py:397-434`. |
| 1837 | `dias_sem_carimbo` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA quanto ao dono histórico e eventual tratamento da competência paga. `app/folha/porta_export.py:286-315`. |
| 1914 | `encerrados_vizinhos_outros` | Dois encerrados → MORTA quanto aos chamados nominais. Vizinho indevidamente cobrado ainda vivo → DIVIDA. Outros casos → SEM PROVA. Cura geral do emissor depende de RED próprio. `app/ponto/services/lastro.py:100-117,180-211`. |
| 1923 | `excesso_e_donos` | Zero em universo positivo → MORTA quanto ao estoque. Excesso com dono ESTRUTURA → DIVIDA, dinheiro sim. Excesso somente CADASTRO, BATIDA ou dono indeterminado → SEM PROVA até tratar os casos. `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. |
| 2118 | `casos` | Quatro casos concordantes com a rubrica indicada pelo juiz → ABSORVIDA por FERIADO-UM-JUIZ. Cadastro inconsistente → ação do admin, SEM PROVA. Rubrica divergente ou assinatura alterada → SEM PROVA até apurar dono e efeito. `app/ponto/calculador/regras.py:370-377`. |

## Script único

Envelope seguido: `bin/sonda_leitura.sh:235-240` abre o Django no tenant `juliani`, conforme o exemplo de `bin/sonda_frota.sh:42-47`. A credencial de leitura está definida em `bin/sonda_leitura.sh:136-164`.

A proposta limita cada obra a 20 segundos e 80 consultas, com oito execuções independentes e transações somente leitura. O tempo efetivo e os resultados em produção estão [nao verificado]. O limite de consultas pode deixar um julgamento parcial, expressamente como ERRO ou dono indeterminado.

```python
import io
import logging
import signal
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta

from django.db import connection, transaction
from django.utils import timezone


class TempoExcedido(BaseException):
    pass


class ConsultasExcedidas(BaseException):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def executar(numero, funcao):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        if consultas > 80:
            raise ConsultasExcedidas()
        return execute(sql, params, many, context)

    def alarme(signum, frame):
        raise TempoExcedido()

    anterior = signal.signal(signal.SIGALRM, alarme)
    nivel = logging.root.manager.disable

    try:
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()), \
             transaction.atomic():

            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '5s'")

            with connection.execute_wrapper(contar):
                medida, valor, universo = funcao()

        print(f"BACKLOG {numero} | {medida}={valor} | universo={universo}")

    except (Exception, TempoExcedido, ConsultasExcedidas) as erro:
        print(
            f"BACKLOG {numero} | ERRO={type(erro).__name__}"
            " | universo=?"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel)


def obra1462():
    # app/ponto/turnos.py:592-607,3295-3394
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from ponto.janelas import janela_fechamento
    from ponto.turnos import CargaDaJanela, _fim_fechado

    ids = (43, 924, 882, 968, 947, 30, 643)
    pessoas = list(
        Colaborador.objects.filter(pk__in=ids)
        .select_related("empresa")
    )
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=10, ano=2026
        )
    }

    grupos = defaultdict(list)
    for pessoa in pessoas:
        grupos[janela_fechamento(10, 2026, pessoa.empresa)].append(pessoa)

    zero = ausente = sem_vinculo = 0

    for (ini, fim), grupo in grupos.items():
        carga = CargaDaJanela(grupo, ini, fim)

        for pessoa in grupo:
            pares = [
                turno for turno in carga.turnos(pessoa)
                if ini <= turno.data_turno <= fim
                and _fim_fechado(turno) is not None
            ]
            if not pares:
                continue

            fechamento = mensais.get(pessoa.pk)

            if fechamento is None:
                ausente += 1
            elif not any((
                fechamento.horas_trabalhadas,
                fechamento.horas_folga_trabalhada,
                fechamento.horas_extras_50,
                fechamento.horas_extras_100,
                fechamento.horas_extras_100_feriado,
            )):
                zero += 1

            if any(
                carga.vinculo(pessoa, turno.data_turno) is None
                for turno in pares
            ):
                sem_vinculo += 1

    return (
        "zero_ausente_sem_vinculo",
        (zero, ausente, sem_vinculo),
        len(pessoas),
    )


def obra1622():
    # app/folha/export.py:329-339
    # app/ponto/services/dia_pago.py:399-436
    from ponto.models import FechamentoMensal
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    fechamento = (
        FechamentoMensal.objects.filter(
            colaborador_id=369, mes=10, ano=2026
        )
        .select_related("colaborador__empresa")
        .first()
    )

    if fechamento is None or fechamento.minutos_realizados is None:
        return "delta_min", 0, 0

    grade = grade_do_fechamento(fechamento)
    _, previsto, realizado = por_dia_da_grade(grade)

    if not previsto:
        return "delta_min", 0, 0

    campo = fechamento._meta.get_field("minutos_realizados")
    devido = campo.get_prep_value(sum(realizado.values()))

    return (
        "delta_min",
        devido - fechamento.minutos_realizados,
        1,
    )


def obra1674():
    # app/chamados/models.py:4164-4176
    # app/chamados/services/validacao.py:509-511
    # app/ponto/precedencia.py:194-218
    from chamados.models import PerguntaDisputa
    from chamados.services.validacao import _e_aceite_de_folga
    from escala.alimentacao import vinculos_dos_dias
    from escala.models import FolgaDia
    from ponto.precedencia import folga_lancada_do_dia

    perguntas = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_validada_pelo_ato(),
        data_evento__isnull=False,
    ).only("colaborador_id", "data_evento", "resposta_colab")

    dias = {
        (p.colaborador_id, p.data_evento)
        for p in perguntas.iterator(chunk_size=1000)
        if _e_aceite_de_folga(p)
    }

    if not dias:
        return "aceite_sem_folga", 0, 0

    ids = {cid for cid, _ in dias}
    ini = min(d for _, d in dias)
    fim = max(d for _, d in dias)

    vinculos = vinculos_dos_dias(dias)
    folgas = defaultdict(list)

    for folga in (
        FolgaDia.objects.filter(
            escala_colaborador__colaborador_id__in=ids,
            data__range=(ini, fim),
        )
        .select_related("escala_colaborador")
        .order_by("pk")
    ):
        chave = (folga.escala_colaborador.colaborador_id, folga.data)
        folgas[chave].append(folga)

    pendentes = sum(
        folga_lancada_do_dia(folgas.get(chave), vinculos[chave]) is None
        for chave in dias
    )

    return "aceite_sem_folga", pendentes, len(dias)


def obra1795():
    # app/docs/BACKLOG.md:1789
    # app/ponto/views.py:668-676
    # app/ponto/services/gestao_he.py:397-434
    from colaboradores.models import Colaborador
    from ponto.services.gestao_he import (
        competencia_de_hoje,
        itens_sem_decisao,
    )
    from folha.export import competencia_entregue

    pessoa = (
        Colaborador.objects.select_related("empresa")
        .filter(matricula_hasner=1805)
        .first()
    )

    if pessoa is None:
        return "casos_autorizaveis", 0, 0

    mes, ano = competencia_de_hoje(pessoa.empresa)

    if competencia_entregue(pessoa.empresa_id, mes, ano):
        return "casos_autorizaveis", 0, 0

    itens = itens_sem_decisao(
        pessoa.empresa,
        mes,
        ano,
        limite=int(pessoa.empresa.limite_decisao_he_min or 0),
        so_acima=True,
        colab=pessoa.pk,
    )

    return "casos_autorizaveis", len(itens), 1


def obra1837():
    # app/folha/porta_export.py:286-315
    from django.db.models import Count, Q
    from ponto.models import DiaPago
    from folha.porta_export import regua_das_linhas

    grupos = list(
        DiaPago.objects.filter(
            colaborador__empresa_id=2,
            mes=9,
            ano=2026,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
        .values("colaborador_id")
        .annotate(
            n=Count("pk"),
            vazio=Count("pk", filter=Q(versao_motor="")),
        )
    )

    exemplo = next((g for g in grupos if g["vazio"]), None)

    if exemplo is not None:
        carimbos = regua_das_linhas(
            exemplo["colaborador_id"], 9, 2026
        )["lavra_regua"]

        if carimbos.get("", 0) != exemplo["vazio"]:
            raise ValueError()

    return (
        "dias_sem_carimbo",
        sum(g["vazio"] for g in grupos),
        sum(g["n"] for g in grupos),
    )


def obra1914():
    # app/ponto/services/lastro.py:100-117,180-211
    # app/chamados/services/cobranca_folha.py:29-36
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import VIVOS
    from chamados.services.cobranca_folha import dia_do_chamado
    from escala.models import CelulaDia
    from ponto.services.lastro import marcos_acesos, marcos_inexistentes

    encerrados = vizinhos = outros = universo = 0

    for chamado in ChamadoColaborador.objects.filter(
        pk__in=(34548, 29292), colaborador_id=868
    ):
        universo += 1

        if chamado.status_local not in VIVOS:
            encerrados += 1
            continue

        dia = dia_do_chamado(chamado)
        if dia is None:
            outros += 1
            continue

        vespera = dia - timedelta(days=1)
        celulas = {
            c.data: c
            for c in CelulaDia.objects.filter(
                colaborador_id=868, data__in=(dia, vespera)
            )
        }

        atual = celulas.get(dia)
        anterior = celulas.get(vespera)

        if (
            atual is not None
            and anterior is not None
            and marcos_inexistentes(chamado, atual)
            and marcos_acesos(chamado, anterior) is True
        ):
            vizinhos += 1
        else:
            outros += 1

    return (
        "encerrados_vizinhos_outros",
        (encerrados, vizinhos, outros),
        universo,
    )


def obra1923():
    # app/ponto/models.py:330-356
    # app/folha/export.py:125-143
    # app/ponto/management/commands/e6_oraculo.py:53-110,128-195
    from decimal import Decimal
    from colaboradores.models import Colaborador
    from ponto.models import DiaPago
    from escala.models import CelulaDia
    from ponto.janelas import janela_fechamento
    from ponto.services.cxr_na_lista import cxr_lavrado
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    linhas = list(
        DiaPago.objects.filter(


[truncado em 20000 de 26499 caracteres]

## 18/12 17:50 · sessao 6c4f1d521e98 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: invalidar o Raio-X quando mudar o recorte e selar a resposta atrasada | onde: app/templates/folha/exportar.html:23-55

## 1. PRONTO — os quatro bloqueios anteriores

| Bloqueio de s12b | Resultado na s13 | Evidência |
|---|---|---|
| D1 — Menu do Retrato perdia o recorte | **Fechou** | O Retrato fornece o recorte inicial e vincula o menu ao formulário vigente. `app/templates/folha/retrato_folha.html:28-50` |
| D2 — Atalho e menu discordavam | **Fechou** | Ambos consultam o mesmo formulário no clique. `app/templates/ponto/fechamento.html:3-4,50,88` `app/templates/base.html:345-356` |
| D3 — Ano válido substituído silenciosamente | **Fechou** | O ano solicitado passa a integrar as opções. `app/folha/views.py:99-105` |
| D4 — Prévia antiga conservava POST errado | **Fechou** | A troca elimina a prévia, sincroniza as requisições e mantém os formulários separados. `app/templates/folha/exportar.html:23-25` `app/templates/folha/index.html:86-99` |

O clique específico do aval, empresa visível em 11/2026, preserva o trio tanto pelo menu oficial do Retrato quanto pelo atalho do Fechamento anterior. `app/templates/base.html:153,259` `app/templates/folha/retrato_folha.html:28-29` `app/templates/ponto/fechamento.html:88` `app/folha/views.py:95-105`

A volta direta para Folha também preserva o recorte empacotado. As voltas condicionais pela prévia e pelo Raio-X receberam o mesmo tratamento, embora dependam de um motivo órfão, tratado na fila 4. `app/templates/folha/index.html:18-24,44-57` `app/folha/views.py:405-414,738-745` `app/core/respostas.py:97-120`

### FILA 1 — Navegação e recortes parciais

- Todas as empresas em 11/2026 abre Folha sem empresa e em 12/2026. O comportamento está expressamente selado pelo teste. `app/folha/views.py:93-105` `app/folha/tests/test_fechamento_para_folha.py:292-294`
- Filtrar dentro do Fechamento descarta o envelope de volta. As setas de competência conservam o envelope original, portanto Voltar recupera a competência de origem. `app/templates/ponto/fechamento.html:37-60`
- Abrir o link em outra aba pelo menu de contexto pode utilizar o endereço anterior, pois sua atualização depende do evento `click`. `app/templates/base.html:345-356`

## 2. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` sanitiza e resolve o GET. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem os valores resolvidos. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX transmite o trio e `dias_que_seguram` classifica aquele recorte. `app/folha/views.py:348-365` |
| POST | O formulário da prévia contém o trio consultado. Folha também possui formulário próprio com os seletores vigentes. `app/folha/views.py:465-472` `app/templates/folha/index.html:87-137` |
| TXT | A porta valida o POST, recalcula e monta as linhas para a empresa e competência recebidas. `app/folha/views.py:127-158,204-210,257-303` |

Competência designa o mês de encerramento da janela de apuração. Com corte 21, 11/2026 corresponde a 21/10–20/11. O mês civil permanece como valor padrão da chegada sem recorte. `app/ponto/janelas.py:22-45,66-76` `app/folha/views.py:93-105`

O contraexemplo anterior de geração pelo formulário antigo da prévia está corrigido. `app/templates/folha/exportar.html:23-25` `app/folha/tests/test_fechamento_para_folha.py:324-379`

### BLOQUEIA 1 — Raio-X de outra empresa permanece na tela de Exportar

Contraexemplo pelo caminho existente da interface.

1. Abrir Exportar em E, 11/2026, e consultar o Raio-X.
2. Trocar a empresa para F, mantendo 11/2026. A troca limpa exclusivamente `preview-box`.
3. O Raio-X de E permanece em `raiox-box`, enquanto a nova prévia e o formulário do TXT passam a representar F. `app/templates/folha/exportar.html:23-55`

O cabeçalho do Raio-X identifica somente mês e ano. Assim, a mesma tela pode apresentar silenciosamente os colaboradores e contadores de E junto da prévia de F. O produtor é a view efetiva, que consulta `dias_que_seguram` para a empresa recebida. `app/folha/views.py:622-636,674-685`

O atalho Raio-X do próprio Fechamento também conserva a empresa anterior quando se troca o seletor antes de Filtrar. `app/templates/ponto/fechamento.html:53-59,88-89`

O teste novo verifica os parâmetros enviados ao Raio-X, porém troca a empresa sem entregar sua resposta e sem conferir a permanência do conteúdo anterior. `app/folha/tests/test_fechamento_para_folha.py:381-412`

A classificação é **BLOQUEIA** pela mistura silenciosa de dados entre empresas na interface. Um TXT efetivamente incorreto em produção permanece [nao verificado].

## 3. VISIBILIDADE

Na chegada a Folha e Exportar:

| Entrada | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia e competência civil |
| Empresa textual ou ID fora da faixa | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano fora de 2000–2100 | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-122,480-493` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-87`

### FILA 2 — Visibilidade e sanitização das portas diretas

A visibilidade do dropdown considera empresas ativas e exclui empresas de diagnóstico. A autorização RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

Contraexemplos:

- A prévia direta aceita o ID de uma empresa excluída do dropdown e converte mês 13 sem validação de faixa, podendo falhar ao construir a janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O POST valida mês e ano, mas resolve a empresa pelo gerente geral de objetos. `app/folha/views.py:134-145`
- O Retrato também resolve a empresa da URL ou preferência pelo gerente geral. `app/folha/views_retrato.py:149-166`

A própria documentação de `empresas_visiveis` distingue exportação de visibilidade de UI. Uma proibição de acesso individual por empresa permanece [nao verificado]. `app/colaboradores/queries.py:78-83`

O SaaS configura isolamento por schema. Vazamento entre clientes em produção [nao verificado]. `app/config/settings/saas.py:34-53,68,83-95`

## 4. CHEGADA SEM RECORTE

A entrada pelo menu de outra tela administrativa conserva o comportamento civil descrito na main pelo anexo x_1. O menu tem os blocos vazios por padrão e a prévia automática exige empresa selecionada. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:28`

### FILA 3 — Custo da prévia automática

Entrar com uma empresa válida passa a executar a classificação da competência e o detalhamento por colaborador retido. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

O custo real para J.A em 11/2026 permanece [nao verificado].

A prévia consulta o estado da porta. O disparo da medição, a aprovação e o registro da exportação ficam no caminho POST. `app/folha/porta_export.py:1367-1407,1420-1459` `app/folha/views.py:127-158,237-247,298-303`

## 5. CASCAS

`base.html` é a casca administrativa. `base_app.html` possui estrutura própria. As quatro telas examinadas estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/base_app.html:84-95` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/folha/retrato_folha.html:1` `app/templates/ponto/fechamento.html:1`

- **Demais telas administrativas:** os blocos vazios conservam o destino padrão. O manipulador retorna quando inexiste formulário vinculado. `app/templates/base.html:259,345-348`
- **HTMX do Retrato:** funciona para a troca parcial da barra e lista, pois o formulário permanece e o manipulador consulta seus valores no clique. `app/templates/folha/retrato_folha.html:34-55` `app/folha/tests/test_fechamento_para_folha.py:245-294`
- **Duas trocas consecutivas:** os testes conferem os dois destinos após mudanças do seletor. `app/folha/tests/test_fechamento_para_folha.py:296-310`
- **Voltar do navegador:** há recarga no `pageshow` para páginas restauradas do bfcache. O Retrato pode retornar ao recorte original da URL depois de uma troca HTMX. Incluído na fila 1. `app/static/pwa.js:431` `app/templates/folha/retrato_folha.html:41-44` `app/folha/views_retrato.py:155-159`

Smoke integral nas duas cascas, restauração real pelo navegador e inserção de página inteira via HTMX [nao verificado].

## 6. SELO

O anexo x_3 registra controle com 44 testes verdes, RED com 11 falhas e cinco mutantes mortos, incluindo a reaplicação de `s13_atalho_parado`. `x_3_red_mutantes.txt:1-8` [nao verificado]

Há mordida pela regra. Os testes comparam parâmetros estruturados, opções selecionadas, envelopes, cancelamento de requisição e dados submetidos pelo formulário. `app/folha/tests/test_fechamento_para_folha.py:42-56,284-310,342-379` `app/core/tests/test_setas_voltar_origem.py:111-120`

### FILA 4 — Fixture sem produtor vivo

As setas da prévia e do Raio-X ainda dependem do motivo `nao_aprovado`, fabricado pelo mock. O juiz vivo retirou a aprovação das condições de entrada no TXT. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

Essas setas permanecem órfãs. `app/folha/views.py:405-414,738-745`

### FILA 5 — Limites do selo

As empresas da fixture são representáveis pelo modelo. Um universo com colaborador elegível também é possível pelo juiz vivo. `app/folha/tests/test_fechamento_para_folha.py:23-26,127-134` `app/colaboradores/models.py:40-44` `app/folha/export.py:954-967`

Restam lacunas:

- O teste fabrica a elegibilidade e intercepta o POST antes do envio efetivo. `app/folha/tests/test_fechamento_para_folha.py:127-134,361-379`
- A preferência testada usa a chave artificial `teste`, enquanto o Retrato usa `retrato_folha_empresa`. O relógio congelado também reduz a capacidade de detectar uma regravação pelo timestamp. `app/folha/tests/test_fechamento_para_folha.py:17,137,167-170` `app/folha/views_retrato.py:59,155-159`

## 7. CLASSES HISTÓRICAS

### FILA 6 — Competência civil e relógio fora da borda

O seletor foi consolidado, mas seu valor padrão permanece registrado como pendência do juiz de competência. `app/folha/views.py:93-105` `app/core/juizes.py:757,837`

Contraexemplo em 25/12/2026, com corte 21 e GET contendo somente empresa. Folha seleciona 12/2026 e `janela_atual` responde 01/2027. `app/ponto/janelas.py:36-45,72-75`

Permanece também o relógio independente da classificação da prévia, declarado no próprio serviço. `app/folha/fora_da_folha.py:141-144` `app/folha/export.py:1432-1439`

### FILA 7 — Comentário falso

O Retrato ainda afirma que fica fora do menu, embora seja o destino do botão Fechamento da navbar. `app/templates/folha/retrato_folha.html:26` `app/folha/views_retrato.py:255` `app/templates/base.html:153`

| Classe | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6. |
| Derivação paralela | D2 e D3 fechados. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Cinco mutantes mortos. Filas 4 e 5. |
| Campo com dois significados | Bloqueia 1 e fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Filas 4 e 7. |

**Veredito:** o item específico do aval está atendido, mas a certificação permanece bloqueada pela coexistência do Raio-X antigo com o novo recorte de Exportar. `app/templates/folha/retrato_folha.html:28-29` `app/templates/folha/exportar.html:23-55`

Verificação exclusivamente por leitura da cópia e dos anexos. Identidade Git, execução independente dos testes e efeitos reais em produção [nao verificado]. [nao verificado]

_4437 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
