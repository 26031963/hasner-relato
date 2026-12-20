# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 20:47** · publicado em **20/12/2026 20:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 20:47 · sessao deb6d63de2a9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: lacuna | chamadas=7 | proximo: medir os 31 dias na sombra e consolidar | onde: app/docs/RELATO.md:805, x_4_total.txt:271

## 1. Causa dos 31 dias pendentes

A perda da captura está localizada em `x_1_mede.py:238-304`. Existem três possibilidades:

- Exceção durante a preparação dos insumos ou execução do consumidor.
- Exceção durante a resposta real ou a contraprova de `do_dia`.
- Dia ausente do universo efetivamente visitado pelo consumidor, formado pelos minutos do núcleo e pelos dias bloqueados admitidos na janela.

As duas primeiras possibilidades podem provocar `respostas.clear()`. A terceira deixa `respostas.get(d)` vazio. Os anexos apresentam o mesmo resultado final para ambas as situações. `x_1_mede.py:257-304`, `app/ponto/calculador/alimentacao.py:518-556`

### Diagnóstico individual

| Competência | Colab ID | Data | Causa concreta | Evidência |
|---|---:|---|---|---|
| 10 | 277 | 2026-10-02 | [nao verificado] | x_4_total.txt:4-8 |
| 10 | 277 | 2026-10-18 | [nao verificado] | x_4_total.txt:9-13 |
| 10 | 384 | 2026-09-26 | [nao verificado] | x_4_total.txt:14-18 |
| 10 | 439 | 2026-10-10 | [nao verificado] | x_4_total.txt:19-23 |
| 10 | 516 | 2026-09-22 | [nao verificado] | x_4_total.txt:24-28 |
| 10 | 820 | 2026-10-05 | [nao verificado] | x_4_total.txt:29-33 |
| 10 | 879 | 2026-10-16 | [nao verificado] | x_4_total.txt:34-38 |
| 10 | 922 | 2026-09-26 | [nao verificado] | x_4_total.txt:39-43 |
| 10 | 932 | 2026-10-07 | [nao verificado] | x_4_total.txt:44-48 |
| 10 | 932 | 2026-10-09 | [nao verificado] | x_4_total.txt:49-53 |
| 10 | 932 | 2026-10-15 | [nao verificado] | x_4_total.txt:54-58 |
| 10 | 932 | 2026-10-17 | [nao verificado] | x_4_total.txt:59-63 |
| 10 | 932 | 2026-10-19 | [nao verificado] | x_4_total.txt:64-68 |
| 10 | 944 | 2026-10-11 | [nao verificado] | x_4_total.txt:69-73 |
| 10 | 949 | 2026-10-16 | [nao verificado] | x_4_total.txt:74-78 |
| 10 | 962 | 2026-10-11 | [nao verificado] | x_4_total.txt:79-83 |
| 11 | 81 | 2026-11-11 | [nao verificado] | x_4_total.txt:84-88 |
| 11 | 130 | 2026-10-29 | [nao verificado] | x_4_total.txt:89-93 |
| 11 | 220 | 2026-11-10 | [nao verificado] | x_4_total.txt:104-108 |
| 11 | 250 | 2026-11-06 | [nao verificado] | x_4_total.txt:109-113 |
| 11 | 515 | 2026-10-27 | [nao verificado] | x_4_total.txt:114-118 |
| 11 | 788 | 2026-11-02 | [nao verificado] | x_4_total.txt:119-123 |
| 11 | 820 | 2026-10-28 | [nao verificado] | x_4_total.txt:124-128 |
| 11 | 820 | 2026-11-03 | [nao verificado] | x_4_total.txt:129-133 |
| 11 | 1011 | 2026-11-03 | [nao verificado] | x_4_total.txt:144-148 |
| 12 | 250 | 2026-12-18 | [nao verificado] | x_4_total.txt:149-153 |
| 12 | 282 | 2026-12-08 | [nao verificado] | x_4_total.txt:154-158 |
| 12 | 865 | 2026-12-13 | [nao verificado] | x_4_total.txt:179-183 |
| 12 | 1052 | 2026-12-12 | [nao verificado] | x_4_total.txt:199-203 |
| 12 | 1102 | 2026-12-18 | [nao verificado] | x_4_total.txt:209-213 |
| 12 | 1105 | 2026-12-18 | [nao verificado] | x_4_total.txt:214-218 |

O x_3 conserva os resultados nulos, inclusive em lotes com estado `completo`. O x_6 contém somente os caminhos das quatro chamadas posteriores. Tipo, mensagem e sequência das exceções originais permanecem [nao verificado]. `x_3_lotes_i3.txt:1-41`, `x_6_chamadas.txt:1-8`

**Resultado: 0/31 causas individuais comprovadas.** O atendimento ao limite de dez colaboradores continua [nao verificado]. `CLAUDE.md:233-238`, `x_4_total.txt:271`

## 2. Script completo substituto de `mede.py`

Há um detalhe importante na captura. O consumidor pode falhar enquanto monta os argumentos, antes de chamar `regras.do_dia`. Por isso, cada dia precisa ter sua própria execução protegida, preservando os insumos e a janela integral da competência. `app/ponto/calculador/alimentacao.py:453-490,553-629`

O script abaixo seleciona o dia no laço do consumidor mediante instrumentação em memória. Preserva a chamada original do fechamento, o cálculo das cinco rubricas do motor e o juiz de entrega. `app/ponto/services/fechamento.py:1222-1238,1503-1512`, `app/ponto/services/dia_pago.py:197-208,261-268`, `app/folha/export.py:668-706`

A execução na f21f e a compatibilidade da estrutura do seu consumidor estão [nao verificado]. Mensagens livres de exceção são raspadas quando sua publicação puder expor dados pessoais.

```python
import ast
import hashlib
import inspect
import io
import json
import logging
import math
import re
import signal
import sys
import textwrap

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime
from unittest.mock import patch


# Interface de x_2_driver.py
MODO = "i3"
ANO = 2026
MES = 10
INICIO = 0
TAMANHO = 50
AGORA_ISO = "2026-12-20T23:01:49.897267+00:00"

ENTRADAS = r"""
"""

# Competencia explicita: a data civil pode pertencer
# ao mes anterior.
# Fonte: x_4_total.txt:4-218.
ALVOS = {
    10: [
        (277, "2026-10-02"),
        (277, "2026-10-18"),
        (384, "2026-09-26"),
        (439, "2026-10-10"),
        (516, "2026-09-22"),
        (820, "2026-10-05"),
        (879, "2026-10-16"),
        (922, "2026-09-26"),
        (932, "2026-10-07"),
        (932, "2026-10-09"),
        (932, "2026-10-15"),
        (932, "2026-10-17"),
        (932, "2026-10-19"),
        (944, "2026-10-11"),
        (949, "2026-10-16"),
        (962, "2026-10-11"),
    ],
    11: [
        (81, "2026-11-11"),
        (130, "2026-10-29"),
        (220, "2026-11-10"),
        (250, "2026-11-06"),
        (515, "2026-10-27"),
        (788, "2026-11-02"),
        (820, "2026-10-28"),
        (820, "2026-11-03"),
        (1011, "2026-11-03"),
    ],
    12: [
        (250, "2026-12-18"),
        (282, "2026-12-08"),
        (865, "2026-12-13"),
        (1052, "2026-12-12"),
        (1102, "2026-12-18"),
        (1105, "2026-12-18"),
    ],
}

HE = {
    "horas_extras_50": "minutos_extra_50",
    "horas_extras_100": "minutos_extra_100",
    "horas_extras_100_feriado": "minutos_extra_100_feriado",
    "horas_extras_50_noturna": "minutos_extra_50_noturna",
    "horas_extras_100_noturna": "minutos_extra_100_noturna",
}

NV = "[nao verificado]"
EPS = 1e-7
MARCA = "destinos_pendentes31_v1"

TODOS = {
    (mes, cid, dia)
    for mes, pares in ALVOS.items()
    for cid, dia in pares
}

TXT_RESOLVIDO = {
    "nao_entregue", "igual", "moveu", "porta_moveu"
}


class Prazo(BaseException):
    pass


class FalhaSonda(Exception):
    pass


def interromper(*_):
    raise Prazo()


def imprimir(rotulo, objeto):
    print(rotulo + json.dumps(
        objeto,
        ensure_ascii=False,
        sort_keys=True,
        allow_nan=False,
    ))


def assinatura(mes):
    return hashlib.sha256(
        json.dumps(sorted(ALVOS[mes])).encode()
    ).hexdigest()


def chave(c):
    return c["mes"], c["colab_id"], c["data"]


def ler_lotes():
    lotes = [
        json.loads(linha.strip()[5:])
        for linha in ENTRADAS.splitlines()
        if linha.strip().startswith("LOTE=")
    ]

    # Os lotes antigos continuam aceitos pelo driver.
    # A consolidacao usa exclusivamente a nova medicao.
    return [
        p for p in lotes
        if p.get("sonda") == MARCA
        and p.get("modo") in ("i3", "main")
    ]


def medidas(h):
    if h is None:
        return {"h": NV, "min": NV, "h+min": NV}

    minutos = h * 60
    inteiro = round(abs(minutos))
    sinal = "-" if minutos < 0 and inteiro else ""

    return {
        "h": round(h, 8),
        "min": round(minutos, 4),
        "h+min": (
            f"{sinal}{inteiro // 60}h{inteiro % 60:02d}"
        ),
    }


def valores(resposta):
    saida = dict.fromkeys(HE)

    for r in HE:
        if (
            resposta is not None
            and r not in resposta.nao_decide
            and r in resposta.valores
        ):
            h = float(resposta.valores[r])

            if math.isfinite(h):
                saida[r] = h

    return saida


def mensagem_segura(exc):
    # Mensagens de autoria desta sonda contem somente
    # textos fixos, sem interpolacao de registros.
    if isinstance(exc, FalhaSonda):
        return str(exc)

    if isinstance(exc, Prazo):
        return "prazo global da sonda"

    mensagem = str(exc).strip()

    seguras = {
        "division by zero",
        "float division by zero",
        "list index out of range",
        "tuple index out of range",
        "canceling statement due to statement timeout",
    }

    if mensagem in seguras:
        return mensagem

    campos = (
        "he_publicada|decisao_intervalo|valores|"
        "nao_decide|dia_da_jornada|periodos|dia|"
        "minutos_base_da_he|pausa_base_da_he_min"
    )

    padroes = (
        rf"do_dia\(\) got an unexpected keyword argument "
        rf"'(?:{campos})'",
        rf"'NoneType' object has no attribute '(?:{campos})'",
        rf"'(?:{campos})'",
    )

    if any(re.fullmatch(p, mensagem) for p in padroes):
        return mensagem

    # Localizacao diagnostica sem imprimir repr de
    # modelos, parametros SQL ou mensagem livre.
    tb = exc.__traceback__

    if tb is not None:
        while tb.tb_next is not None:
            tb = tb.tb_next

        arquivo = tb.tb_frame.f_code.co_filename
        arquivo = arquivo.rsplit("/", 1)[-1]

        return (
            f"{NV} mensagem raspada "
            f"em {arquivo}:{tb.tb_lineno}"
        )

    return f"{NV} mensagem raspada"


def registrar(c, fase, tipo, mensagem):
    c["erros"].append({
        "fase": fase,
        "tipo": tipo,
        "mensagem": mensagem,
    })


def registrar_excecao(c, fase, exc):
    registrar(
        c, fase, type(exc).__name__, mensagem_segura(exc)
    )


def imprimir_erros(c):
    for e in c["erros"]:
        print(
            f"ERRO_DIA {c['colab_id']} {c['data']} "
            f"{e['tipo']} {e['mensagem']} "
            f"(fase={e['fase']})"
        )


def novo_caso(cid, dia):
    return {
        "mes": MES,
        "colab_id": cid,
        "data": dia,
        "escala_id": None,
        "captura": "nao_executado",
        "visitou_do_dia": False,
        "publicacao_capturada": None,
        "main_h": dict.fromkeys(HE),
        "regra_real_h": dict.fromkeys(HE),
        "regra_sem_publicacao_h": dict.fromkeys(HE),
        "erros": [],
    }


def consumidor_de_um_dia(original):
    """
    Recorta a iteracao do consumidor em memoria.

    Conserva data_ini, data_fim, nucleo, CCT, particao FT
    e demais insumos da competencia.

    Referencia da estrutura:
    app/ponto/calculador/alimentacao.py:416-629.
    """
    linhas, primeira = inspect.getsourcelines(original)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))

    if len(arvore.body) != 1:
        raise FalhaSonda("estrutura do consumidor desconhecida")

    funcao = arvore.body[0]

    if (
        not isinstance(funcao, ast.FunctionDef)
        or funcao.decorator_list
        or original.__code__.co_freevars
    ):
        raise FalhaSonda("estrutura do consumidor desconhecida")

    lacos = [
        no for no in funcao.body
        if isinstance(no, ast.For)
        and any(
            isinstance(x, ast.Call)
            and isinstance(x.func, ast.Attribute)
            and x.func.attr == "do_dia"
            for x in ast.walk(no)
        )
    ]

    if len(lacos) != 1:
        raise FalhaSonda("laco diario do consumidor indeterminado")

    laco = lacos[0]

    if (
        not isinstance(laco.target, ast.Tuple)
        or len(laco.target.elts) != 2
        or not isinstance(laco.target.elts[0], ast.Name)
    ):
        raise FalhaSonda("chave diaria do consumidor indeterminada")

    variavel = laco.target.elts[0].id

    guarda = ast.parse(
        f"if {variavel} not in "
        "(_sonda_dia, _sonda_dia.isoformat()):\n"
        "    continue\n"
    ).body[0]

    ast.increment_lineno(guarda, laco.lineno - 1)
    laco.body.insert(0, guarda)

    funcao.args.kwonlyargs.append(
        ast.arg(arg="_sonda_dia")
    )
    funcao.args.kw_defaults.append(None)

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, primeira - 1)

    globais = dict(original.__globals__)

    exec(
        compile(
            arvore,
            original.__code__.co_filename,
            "exec",
        ),
        globais,
    )

    return globais[original.__name__]


def comparar_txt(colab, registro, fechamentos):
    from colaboradores.models import Colaborador

    from folha.export import (
        classificar_export,
        montar_linhas_export,
        partes_da_linha,
    )
    from folha.services.vigia_txt import diff_de_linhas

    # Matricula usada internamente pelo comparador do TXT.
    mat = (colab.codigo_dominio or "").strip().zfill(10)

    codigos = [
        (codigo or "").strip().zfill(10)
        for codigo in Colaborador.objects.filter(
            empresa_id=colab.empresa_id
        ).values_list("codigo_dominio", flat=True)
    ]

    if not colab.codigo_dominio or codigos.count(mat) != 1:
        return {"estado": "matricula_indeterminada"}

    itens = classificar_export(
        colab.empresa, MES, ANO,
        fechamentos=fechamentos,
    )

    linhas, _ = montar_linhas_export(
        colab.empresa, MES, ANO,
        itens=itens,
        fechamentos=fechamentos,
    )

    diff = diff_de_linhas(
        registro.conteudo, linhas, itens=itens
    )

    if diff["desconhecidas"] or diff["datas_sem_dono"]:
        return {"estado": "layout_indeterminado"}

    def matriculas(ls):
        encontrados = set()

        for linha in ls:
            p = partes_da_linha(linha)

            if p and p["reg"] == "10":
                encontrados.add(p["matricula"])

        return encontrados

    antigas = matriculas(
        (registro.conteudo or "").splitlines()
    )
    atuais = matriculas(linhas)

    porta = next(
        (
            x["lado"] for x in diff["porta_moveu"]
            if x["matricula"] == mat
        ),
        None,
    )

    moveu = any(
        x["matricula"] == mat
        for x in diff["valor_moveu"]
    )

    datas_moveu = any(
        x["matricula"] == mat
        for x in diff["datas_por_chave"]
    )

    if porta:
        estado = "porta_moveu"
    elif mat in antigas and mat in atuais:
        estado = "moveu" if moveu or datas_moveu else "igual"
    else:
        estado = "ausente_dos_dois_txt"

    return {
        "estado": estado,
        "porta": porta,
        "datas_moveu": datas_moveu,
    }


def conferir_entrega(cid, mensal, casos):
    from django.db import transaction
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from folha.export import competencia_entregue, hash_do_txt

    t = {
        "mes": MES,
        "colab_id": cid,
        "entregue": None,
        "exportacao_id": None,
        "gravado": {"estado": NV},
        "recalculado": {"estado": NV},
    }

    try:
        with transaction.atomic():
            colab = Colaborador.objects.select_related(
                "empresa"
            ).get(pk=cid)

            reg = competencia_entregue(
                colab.empresa_id, MES, ANO, registro=True
            )

            t["entregue"] = reg is not None
            t["exportacao_id"] = reg.pk if reg else None

            if reg is None:
                t["gravado"] = {"estado": "nao_entregue"}
                t["recalculado"] = {"estado": "nao_entregue"}
                return t

            valido = (
                bool(reg.conteudo or not reg.total_linhas)
                and (
                    not reg.hash_sha256
                    or hash_do_txt(reg.conteudo or "")
                    == reg.hash_sha256
                )
            )

            if not valido:
                t["gravado"] = {
                    "estado": "conteudo_indeterminado"
                }
                t["recalculado"] = {
                    "estado": "conteudo_indeterminado"
                }
                return t

            gravados = list(
                FechamentoMensal.objects.filter(
                    colaborador_id=cid,
                    ano=ANO,
                    mes=MES,
                ).select_related("colaborador")
            )

            fontes = {
                "gravado": gravados,
                "recalculado": (
                    [mensal] if mensal is not None else None
                ),
            }

            for fonte, fotos in fontes.items():
                if fotos is None:
                    continue

                try:
                    with transaction.atomic():
                        t[fonte] = comparar_txt(
                            colab, reg, fotos
                        )

                except Exception as exc:
                    t[fonte] = {"estado": "erro_comparacao"}

                    for c in casos:
                        registrar_excecao(
                            c, "txt_" + fonte, exc
                        )

    except Exception as exc:
        for c in casos:
            registrar_excecao(c, "entrega", exc)

    return t


def executar(agora):
    from django.db import connection, transaction
    from django.utils import timezone

    from ponto.services import fechamento as F
    from ponto.calculador import regras as R
    from ponto.calculador import alimentacao as A
    from ponto.services.dia_pago import dobra_da_folga_feriado

    por_colab = defaultdict(list)

    for cid, dia in ALVOS[MES]:
        por_colab[cid].append(novo_caso(cid, dia))

    ids = sorted(por_colab)

    if not 0 <= INICIO <= len(ids) or TAMANHO <= 0:
        raise FalhaSonda("fatia invalida")

    fim = min(INICIO + TAMANHO, len(ids))
    fatia = ids[INICIO:fim]

    pacote = {
        "sonda": MARCA,
        "modo": MODO,
        "ano": ANO,
        "mes": MES,
        "agora": agora.isoformat(),
        "estado": "parcial_erro",
        "universo": len(ids),
        "assinatura": assinatura(MES),
        "inicio": INICIO,
        "fim": fim,
        "casos": [
            c for cid in fatia for c in por_colab[cid]
        ],
        "apurados": 0,
        "mensais_lidos": 0,
        "txt": [],
    }

    particionar_real = R.particionar_ft
    do_dia_real = R.do_dia
    capturados = set()
    consumidor = None

    def regra(c, colab, resultado, particao, cache, loc):
        d = date.fromisoformat(c["data"])
        ini, fim = loc["_data_ini"], loc["_data_fim"]

        if not ini <= d <= fim:
            raise FalhaSonda("dia fora da janela da competencia")

        fase = "insumos_competencia"

        def observar_dia(**kw):
            nonlocal fase

            if kw.get("dia") != d:
                raise FalhaSonda("consumidor chamou dia diverso")

            c["visitou_do_dia"] = True
            publicada = kw.get("he_publicada") is not None [nao verificado]
            c["publicacao_capturada"] = publicada [nao verificado]

            fase = "regra_real"
            real = do_dia_real(**kw)
            c["regra_real_h"] = valores(real)

            fase = "regra_sem_publicacao"
            sem = (
                do_dia_real(**dict(kw, he_publicada=None))
                if publicada else real [nao verificado]
            )

            c["regra_sem_publicacao_h"] = valores(sem)
            fase = "consumidor"

            return real

        try:
            insumos = A.insumos_do_calculador(
                colab, resultado, ini, fim,
                celulas=loc["_cels_lote"],
            )

            fase = "consumidor"

            with patch.object(R, "do_dia", observar_dia):
                respostas = consumidor(
                    colab,
                    resultado,
                    ini,
                    fim,
                    insumos=insumos,
                    celulas=loc["_cels_lote"],
                    certa_cache=dict(cache),
                    tipo_escala=loc["tipo_escala"],
                    escala_colaborador=loc["esc"],
                    feriados=loc["feriados"],
                    part

[truncado em 20000 de 35143 caracteres]

## 20/12 20:43 · sessao 73ecf4c18106 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: corrigir a ordem das travas e a identificação das filhas legadas | onde: app/ponto/portas/celula.py:280

## 1. Bloqueios

### B1 — BLOQUEIA: espera circular entre Empresa e célula

Confirmado o achado do construtor. Dois atos acessíveis pelas telas de produção permitem esta sequência, sobre uma mesma célula futura gerada, em competência aberta.

| Ato A — salvar calendário | Ato B — feriado vira trabalho |
|---|---|
| Trava a célula. `app/ponto/services/cadastro_futuro.py:32` | Trava a Empresa. `app/ponto/portas/celula.py:731` |
| Solicita a Empresa. `app/ponto/portas/celula.py:281` | Solicita a célula. `app/ponto/portas/celula.py:761` |

O ato A chega pela tela `app/escala/views.py:591`, passando pelo atomic de `app/escala/folgas.py:627` e pela seleção travada de `app/escala/folgas.py:671`. O ato B chega por `app/ponto/views.py:3649`.

A espera circular existe mesmo sem cobrança viva. Adquirir somente a trava adicional da Empresa, conforme D1 ajustada, continua compatível com a necessidade de adquiri-la antes da célula. `app/ponto/portas/celula.py:276-293`

### B2 — BLOQUEIA: transferência durante regeneração composta

A regeneração composta sem cobrança toma a Empresa, relê a filiação e consulta K9, mas dispensa a trava do colaborador. `app/ponto/portas/celula.py:272-293`

Contraexemplo concreto:

1. O calendário regenera amanhã de um colaborador da empresa A, cuja competência está aberta.
2. Depois da leitura de K9, o cadastro transfere o colaborador para B, cuja competência está paga.
3. A transferência consegue confirmar, pois sua porta trava o colaborador e salva o cadastro. `app/colaboradores/services/colaborador.py:84-91` `app/colaboradores/services/colaborador.py:152-161`
4. A regeneração conserva `_exp` da empresa A e reescreve o DNA. `app/ponto/portas/celula.py:349-370`

A própria tela permite alterar essa filiação. `app/colaboradores/views.py:1432` `app/colaboradores/views.py:1461`

D1 precisa ser preservada mediante serialização da transferência com a guarda da Empresa. O caminho atual permite alterar uma célula cuja competência da filiação corrente está paga.

### B3 — BLOQUEIA: publicador adquire Empresas fora da ordem global [nao verificado]

O publicador adquire Empresas em ordem crescente, depois colaboradores e, finalmente, Empresas descobertas na releitura. `app/holerite/management/commands/processar_lote_holerite.py:138-145`

Isso permite dois ciclos.

- **Empresa × Colaborador.** O publicador seleciona C na empresa A. Uma transferência confirma C na empresa B. O publicador trava A e C. Uma edição trava B e espera C. O publicador relê C e espera B. `app/holerite/management/commands/processar_lote_holerite.py:139-145` `app/ponto/portas/celula.py:726-736`
- **Empresa × Empresa.** Considere empresas 2 e 3. O lote A seleciona um titular da 3, transferido para a 2 antes da trava do dono. A trava inicial fica na 3. O lote B, com titulares distintos das empresas 2 e 3, trava a 2 e espera a 3. O lote A solicita a 2 na segunda aquisição. `app/holerite/management/commands/processar_lote_holerite.py:139-145`

O segundo ciclo permanece possível com lotes multiempresa e titulares distintos. A ordenação individual dos dois conjuntos permite uma aquisição global decrescente.

Há uma consequência adicional. Os documentos já podem estar confirmados pelo atomic do motor quando o publicador entra no atomic final. Se este sofrer deadlock, o carimbo do lote pode ficar ausente apesar dos documentos existentes. `app/holerite/motor.py:409-411` `app/holerite/management/commands/processar_lote_holerite.py:124-147`

### B4 — BLOQUEIA: identidade legada inferida pelo nome atual

O reconhecimento usa a unicidade do nome no cadastro corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-175`

Contraexemplos:

- **Supressão silenciosa.** A filha antiga diz `Pessoa A: 25/10`. Seu titular passa a se chamar Pessoa B. Outro colaborador passa a se chamar Pessoa A e entra no beco em 25/10. O nome é atualmente único e a filha necessária é suprimida.
- **Duplicação.** Dois colaboradores passam a ter o mesmo nome. A filha legada deixa de ser reconhecida. O titular original recebe novamente uma filha pelo dia já pautado.
- **Renomeação simples.** O titular muda de nome e recebe novamente os dias da filha antiga.

A alteração de nome existe na tela de cadastro. `app/colaboradores/views.py:1430` A regra de deduplicação responsável pelos três casos está em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178`.

A segunda execução é idempotente para as novas filhas identificadas por `col<ID>`. Isso não recupera a identidade histórica das filhas legadas.

### B5 — BLOQUEIA: abandono consulta K10 com filiação anterior

O comando materializa candidatos, trava as Empresas daqueles objetos e posteriormente consulta K10 com `colab.empresa_id` da seleção original. A leitura e a criação da ausência usam esse cadastro carregado. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`

Contraexemplo: candidato transferido de A aberta para B paga entre a seleção e a aquisição das travas. O pagamento consultado continua sendo o de A, permitindo alcançar a criação da falta adicional que K10 deveria vetar.

A transferência está disponível pela porta de cadastro e o comando de abandono dispõe de `--apply`. `app/colaboradores/views.py:1432-1461` `app/ponto/management/commands/marcar_abandono_provisorio.py:18-20`

## 2. Certificação das portas

| Porta | Resultado |
|---|---|
| Edição | K9 passou para dentro do atomic, após releitura da filiação. A aquisição tardia de Empresa ainda permite inversão. `app/ponto/portas/celula.py:722-738` |
| Regeneração autônoma | Toma Empresa e colaborador, relê a empresa e consulta K9. `app/ponto/portas/celula.py:272-293` |
| Regeneração composta | Guarda parcialmente corrigida. Permanecem B1 e B2. |
| Reversão | Consulta K9 dentro do atomic. O UPDATE condicional preserva a proteção contra reversão de uma fotografia superada. `app/ponto/portas/celula.py:1381-1408` |
| Tela de feriado | Delega à edição e reconfirma a condição de folga sob a trava da célula. `app/ponto/views.py:3649` `app/ponto/portas/celula.py:761-763` |
| Pauta | Relê Empresa, atividade, filiação e beco sob E → C. A falha remanescente está na identidade legada. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-132` |
| Admin da marca | As escritas convergem para `marcar` e `desfazer`, que tomam a Empresa. `app/folha/admin.py:48-56` `app/folha/services/competencia_paga.py:101-144` |
| Reata | Reconfirma pai, cadastro, competência aberta e perguntas antes da costura. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112-137` |
| Publicador | Serializa K9 no caso de filiação estável. Permanece B3. | [nao verificado]

A cabeça corrente feita pelo DP é preservada. A consulta inclui pautas feitas, seleciona a cabeça existente e escreve somente as novas filhas. `app/pautas/models.py:60-64` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-148` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`

A correspondência exata com os quatro bloqueios numerados de `x_3` ficou [nao verificado], pois seu conteúdo não consta do recorte recebido.

## 3. Publicador e leitores de dinheiro [nao verificado]

O caminho de seleção dos titulares e gravação dos PDFs antecede as novas travas. O documento mantém a empresa impressa no PDF. `app/holerite/motor.py:489-513`

O carimbo `publicado_em` do lote já existia no contexto do diff fornecido. A alteração acrescenta espera antes desse carimbo. `app/holerite/management/commands/processar_lote_holerite.py:138-147`

A tela dos próprios holerites consulta os documentos diretamente. Consequentemente, eles podem estar visíveis enquanto o lote ainda aguarda a trava para concluir sua publicação. `app/holerite/views.py:1225-1227`

A resposta de `exportada` continua vindo de K6. O marco `paga` continua lendo os holerites de lotes carimbados. `app/ponto/services/fechamento.py:1911-1923`

Alteração efetiva de valores monetários em produção [nao verificado].

### F1 — FILA: consumidor legado de pagamento

`materializar_turnos` utiliza os marcos `exportada` e `paga` para recusar o backfill. Uma empresa com marca externa ativa, sem TXT e sem holerite publicado, recebe K10 verdadeiro e passa por essa guarda legada. `app/ponto/management/commands/materializar_turnos.py:37-48` `app/ponto/services/fechamento.py:1916-1919`

É um comando avulso sob ordem. `app/config/crons.py:1519` A inclusão desse consumidor no escopo D1–D6 ficou [nao verificado].

## 4. REDs, mutantes e sentinela m9

Os sete testes novos são localizáveis: [nao verificado]

| Testes | Comportamento exigido | [nao verificado]
|---|---|
| T8a | A marca concorrente espera a regeneração composta, sem trava adicional do colaborador. `app/folha/tests/test_consumidores_competencia_paga.py:1075-1097` |
| T8b × 3 | Edição, regeneração autônoma e reversão consultam a empresa transferida. `app/folha/tests/test_consumidores_competencia_paga.py:1140` `app/folha/tests/test_consumidores_competencia_paga.py:1163` `app/folha/tests/test_consumidores_competencia_paga.py:1179` |
| T8c × 2 | Complementação da pauta corrente e reconhecimento da filha legada. `app/folha/tests/test_consumidores_competencia_paga.py:607` `app/folha/tests/test_consumidores_competencia_paga.py:672` |
| T8d | Publicador espera a Empresa do titular e a edição posterior encontra K9 fechada. `app/folha/tests/test_consumidores_competencia_paga.py:1195-1236` |

**A espera concorrente tem mordida.** O teste exige PIDs distintos, observa o PID bloqueador via `pg_blocking_pids`, confere a tabela Empresa no SQL bloqueado e exige o registro da trava. Uma execução em que o escritor simplesmente termine antes não satisfaz esses asserts. `app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`

Os testes possuem limites de espera, portanto a estabilidade temporal absoluta ficou [nao verificado]. Eles exercitam a serialização em uma direção, deixando sem testemunha os ciclos de B1 e B3. [nao verificado]

O T8d substitui o motor por um dublê e prepara os documentos antecipadamente. Assim, certifica a fase final do publicador. `app/folha/tests/test_consumidores_competencia_paga.py:1208-1223`

Os sete REDs terem falhado pelo motivo exato e os oito mutantes terem morrido pelos respectivos asserts ficaram [nao verificado]. A nota fornecida informa o resultado agregado, mas o placar detalhado `x_7` está ausente do recorte.

**Sentinela da m9 — procedente.** `_TravaDaEntrega` representa a aquisição da Empresa na transação e seu callback retorna `None`. O callback do E2 executa a rejunção e a reavaliação. São responsabilidades distintas. `app/folha/export.py:582-618` `app/ponto/portas/celula.py:625-639`

A m9 exige exatamente dois callbacks, identifica o sentinela, confere a Empresa e executa ambos sob o teto de quatro consultas. Isso preserva a mordida do teste de custo. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

A contagem alcança o custo dos callbacks. O custo da aquisição da trava ocorre antes desse trecho medido.

## 5. Juízes e conclusão

K10 compõe K6 com a marca ativa e K9 acrescenta a autoridade individual do holerite. A eleição do TXT continua centralizada. `app/folha/services/competencia_paga.py:52-69` `app/folha/export.py:728-739`

A guarda de pagamento tem origem definida. As lacunas verificadas estão na serialização, na identidade histórica da pauta e no cadastro carregado pelo abandono.

Superação integral das classes de órfão e derivação paralela da obra inteira, resultado da suíte e estado real da produção [nao verificado]. [nao verificado]

**Parecer: m9 reprovada pelos cinco bloqueios acima.**

## 20/12 20:41 · sessao 48e2c182df2a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: lacuna | proximo: executar a sonda aud.py abaixo | onde: app/ponto/services/veredito_celula.py:534

## 1. Formato histórico

A cópia não contém `.git`. Os comandos `git log` e `git blame` retornaram `not a git repository`. Histórico e commits [nao verificado]. [nao verificado]

| Evidência | Referência |
|---|---|
| O BUG 120 documenta a mudança da identificação do ato para o texto da descrição. | `app/ponto/services/veredito_celula.py:531-536` |
| A descrição atual contém veredito, ID do colaborador, data e ações. | `app/ponto/services/veredito_celula.py:535` |
| O JSON atual contém `veredito`, `acoes` e `erros`. | `app/ponto/services/veredito_celula.py:536` |
| A cópia congelada da c11 já contém o formato atual. | `app/chamados/tests/e4b_c12_base.json:30` |
| O leitor canônico reconhece o ato do Resolver pela presença de `acoes` e identifica seu dia pelo vínculo com a célula. | `app/chamados/juizes.py:1473-1484` |
| As outras duas gravações da mesma ação pertencem à lavra. | `app/ponto/portas/celula.py:1719-1738` |

**Formato exato anterior da descrição, chaves anteriores do JSON e commit da mudança** [nao verificado]. [nao verificado]

A sonda recupera a identidade dos candidatos pela associação `LogAuditoria.objeto_id → CelulaDia.pk → (colaborador_id, data)`, seguindo o leitor canônico. Células ausentes ou posteriores ao ato impedem a conclusão. `app/chamados/juizes.py:1473-1484`, `app/escala/models.py:1839-1843`, `app/escala/models.py:1860`.

## 2. Sonda aud.py

Preserva o envelope da x_1 fornecida e a competência definida pela empresa (`app/ponto/janelas.py:22-60`). A correspondência integral da coorte original permanece [nao verificado], pois o x_2 fornece somente sua quantidade e três PKs.

```python
import datetime as dt
import hashlib
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.medida_turno_do_par import censo
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    dia_do_fato,
    pergunta_respondida,
    pergunta_viva,
)
from chamados.models import (
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.reconciliador import turnos_abertos_de
from chamados.services import materializacao
from chamados.services.disputa_emissao import (
    chamado_orfao_e_regularizavel,
)

from ponto import janelas
from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
from ponto.propositor import dia_posicional_completo
from ponto.services.simular_dia import grade_dia, dia_perfeito
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import dia_do_turno_da_batida


ANO = 2026
MESES = (10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
UM_DIA = dt.timedelta(days=1)
PRAZO = 420
MAX_IDS_ERRO = 3000

ESPERADAS = 381
AMOSTRA_X2 = {18701, 22186, 22189}
ATOS_X2 = {10: 311, 11: 203, 12: 16}
PARCIAIS_X2 = {10: 0, 11: 0, 12: 0}

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()

# app/ponto/services/veredito_celula.py:534-536
RE_AUDITORIA = re.compile(
    r"^veredito \S+ do colab #(\d+) em "
    r"(\d{4}-\d{2}-\d{2}):"
)

CHAVES = (
    "D1_atos_auditados",
    "D1_parcial",
)

MOTIVOS = (
    "sem_celula",
    "celula_posterior_ao_ato",
    "b",
    "c",
    "e",
)

# app/ponto/services/veredito_celula.py:536-544
# app/ponto/portas/celula.py:1719-1738
CHAVES_PUBLICAVEIS = {
    "veredito", "acoes", "erros", "via",
    "protestos", "status_dia", "ok",
    "datas_aviso_abono",
}

PONTUACAO = set(
    """ !"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~"""
)


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


motivos = Counter({m: 0 for m in MOTIVOS})
desfechos = Counter()
amostras = {m: [] for m in MOTIVOS}

formas = Counter()
pk_por_forma = defaultdict(list)
grupos_chaves = Counter()
candidatos = []
pks_candidatos = set()

erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
contexto = [0, "inicio"]

cortes = {}
periodos = {}
fechamentos = {}
universo = defaultdict(Counter)
minutos = {}

total_colabs = 0
auditorias_lidas = 0
fim_auditoria = False
fim_classificacao = False
fim_normal = False
interrupcao = 0


def nova_metrica():
    return {
        "colabs": set(),
        "dias_fato": set(),
        "registros": set(),
    }


metricas = defaultdict(nova_metrica)


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1

    if len(erros_colab) + sum(motivos.values()) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto

        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()

    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def forma(texto):
    partes = []

    for ch in (texto or "")[:80]:
        if ch.isnumeric():
            partes.append("9")
        elif ch.isalpha():
            partes.append("a")
        elif ch.isspace():
            partes.append(" ")
        elif ch in PONTUACAO:
            partes.append(ch)
        else:
            partes.append("?")

    return "".join(partes)


def chave_publicavel(chave):
    if chave in CHAVES_PUBLICAVEIS:
        return chave
    return "forma:" + forma(chave)


# app/ponto/janelas.py:36-45
def competencia(cid, dia):
    if dia is None:
        return None

    fim = janelas.periodo_apuracao_atual(
        dia, cortes[cid]
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month
    return None


def carregar_universo():
    global total_colabs, fechamentos

    cols = list(
        Colaborador.objects
        .select_related("empresa", "usuario")
        .order_by("pk")
    )
    total_colabs = len(cols)

    # app/ponto/janelas.py:22-60
    for c in cols:
        cid = c.pk
        corte = janelas.corte_da_empresa(c.empresa)
        cortes[cid] = corte

        periodos[cid] = {
            mes: janelas.periodo_apuracao(mes, ANO, corte)
            for mes in MESES
        }

        for mes, (ini, fim) in periodos[cid].items():
            universo[mes]["colabs_existentes"] += 1
            universo[mes]["colab_dias_calendario"] += (
                fim - ini
            ).days + 1

    fechamentos = {
        (cid, ano, mes): status
        for cid, ano, mes, status in (
            FechamentoMensal.objects.filter(
                Q(ano=ANO, mes__in=MESES)
                | Q(ano=ANO + 1, mes=1)
            ).values_list(
                "colaborador_id", "ano", "mes", "status"
            )
        )
    }

    for (cid, ano, mes), status in fechamentos.items():
        if ano == ANO and mes in MESES and status == "exportado":
            universo[mes]["colabs_com_exportada_hoje"] += 1

    return {c.pk: c for c in cols}


def registrar(mes, chave, cid, dia, pk):
    m = metricas[(mes, chave)]
    m["colabs"].add(cid)
    m["dias_fato"].add((cid, dia))
    m["registros"].add(pk)


def carregar_auditorias():
    global fim_auditoria, auditorias_lidas

    # Mesmo filtro e motivo (a) da x_1 fornecida.
    qs = LogAuditoria.objects.filter(
        acao="veredito_celula",
        modelo="CelulaDia",
    ).order_by("pk").values_list(
        "pk", "descricao", "valor_depois",
        "objeto_id", "criado_em",
    )

    for pk, descricao, depois, oid, criado in qs.iterator(
        chunk_size=500
    ):
        contexto[:] = [0, "auditoria"]
        auditorias_lidas += 1

        if RE_AUDITORIA.match(descricao or ""):
            continue

        if not isinstance(depois, dict) or "acoes" not in depois:
            continue

        f = forma(descricao)
        formas[f] += 1

        if len(pk_por_forma[f]) < 3:
            pk_por_forma[f].append(pk)

        grupos_chaves[tuple(sorted(depois))] += 1

        candidatos.append((pk, oid, criado, depois))
        pks_candidatos.add(pk)

    fim_auditoria = True


def carregar_celulas():
    # app/chamados/juizes.py:1473-1484
    ids = sorted({
        oid for _, oid, _, _ in candidatos
        if isinstance(oid, int) and oid > 0
    })

    return {
        pk: (cid, dia, gerada)
        for pk, cid, dia, gerada in (
            CelulaDia.objects.filter(pk__in=ids)
            .values_list(
                "pk", "colaborador_id", "data", "gerada_em"
            )
        )
    }


def classificar(pk, oid, criado, depois, celulas):
    cid = 0

    try:
        # Assinatura do Resolver:
        # app/chamados/juizes.py:1476-1479.
        # Identidade pela celula: linhas 1473-1484.
        cel = celulas.get(oid)

        if cel is None:
            return "sem_celula", cid

        cid, dia, gerada = cel

        # app/escala/models.py:1860
        if gerada > criado:
            return "celula_posterior_ao_ato", cid

        if cid not in cortes:
            return "b", cid

        mes = competencia(cid, dia)

        if mes is None:
            return "fora_competencia", cid

        if (
            not isinstance(depois.get("acoes"), list)
            or not isinstance(depois.get("erros"), list)
        ):
            return "c", cid

        # Mesmo criterio D1 da x_1.
        # app/ponto/services/veredito_celula.py:487-536
        parcial = bool(depois["acoes"] and depois["erros"])

        registrar(mes, "D1_atos_auditados", cid, dia, pk)

        if parcial:
            registrar(mes, "D1_parcial", cid, dia, pk)

        return "aceita_D1", cid

    except Exception:
        return "e", cid


def classificar_candidatos(celulas):
    global fim_classificacao

    for pk, oid, criado, depois in candidatos:
        contexto[:] = [0, "classificacao"]

        motivo, cid = classificar(
            pk, oid, criado, depois, celulas
        )

        desfechos[motivo] += 1

        if motivo in MOTIVOS:
            motivos[motivo] += 1

            if len(amostras[motivo]) < 3:
                amostras[motivo].append(pk)

            erro(cid, "classificacao")

    fim_classificacao = True


def medir_minutos(colaboradores):
    # app/escala/utils.py:2395
    dias = set()

    for mes in MESES:
        dias.update(
            metricas[(mes, "D1_parcial")]["dias_fato"]
        )

    for cid, dia in sorted(dias):
        contexto[:] = [cid, "minutos"]

        try:
            minutos[(cid, dia)] = minutos_previstos_do_dia(
                colaboradores[cid], dia
            )
        except Exception:
            erro(cid, "minutos")


def resumir(mes, chave):
    m = metricas.get((mes, chave), nova_metrica())
    dias = m["dias_fato"]

    r = {
        "colabs": len(m["colabs"]),
        "dias_fato": len(dias),
        "dias_referencia": len(dias),
        "registros": len(m["registros"]),
        "sem_dia_forte": 0,
        "dias_em_exportada_hoje": sum(
            fechamentos.get((cid, ANO, mes)) == "exportado"
            for cid, dia in dias
        ),
    }

    if chave == "D1_parcial":
        conhecidos = dias.intersection(minutos)

        r.update({
            "minutos_previstos_medidos": sum(
                minutos[d] for d in conhecidos
            ),
            "dias_com_minutos_medidos": len(conhecidos),
            "dias_sem_medida_minutos": len(dias - conhecidos),
        })

    return r


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                contexto[:] = [0, "ambiente"]

                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                contexto[:] = [0, "universo"]
                colaboradores = carregar_universo()

                contexto[:] = [0, "auditoria"]
                carregar_auditorias()

                contexto[:] = [0, "celulas"]
                celulas = carregar_celulas()

                contexto[:] = [0, "classificacao"]
                classificar_candidatos(celulas)

                contexto[:] = [0, "minutos"]
                medir_minutos(colaboradores)

                fim_normal = True

except PrazoAtingido:
    interrupcao = 1
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

except LimiteErros:
    interrupcao = 2

except Exception:
    interrupcao = 3
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)


coorte_compativel = (
    fim_auditoria
    and len(pks_candidatos) == ESPERADAS
    and AMOSTRA_X2.issubset(pks_candidatos)
)

classificadas = (
    desfechos["aceita_D1"]
    + desfechos["fora_competencia"]
)

completa = int(
    fim_normal
    and fim_classificacao
    and coorte_compativel
    and classificadas == ESPERADAS
    and not erros_colab
)

saida = {
    "data_consulta": HOJE.isoformat(),
    "segundos": round(time.monotonic() - INICIO, 2),
    "completa": completa,
    "interrupcao": interrupcao,
    "universo_colabs": total_colabs,
    "varredura_auditoria_completa": int(fim_auditoria),
    "auditorias_lidas": auditorias_lidas,
    "candidatos_esperados": ESPERADAS,
    "candidatos_encontrados": len(pks_candidatos),
    "amostra_x2_presente": int(
        AMOSTRA_X2.issubset(pks_candidatos)
    ),
    "coorte_compativel_x2": int(coorte_compativel),
    "candidatos_classificados": classificadas,
    "candidatos_pendentes": (
        len(pks_candidatos) - classificadas
    ),
    "desfechos_candidatos": dict(desfechos),
    "auditorias_por_motivo_pendente": dict(motivos),
    "pk_por_motivo": amostras,
    "erros_quantidade": sum(erros_colab.values()),
    "colabs_com_erro": sum(cid != 0 for cid in erros_colab),
    "erros_por_etapa": dict(erros_etapa),
    "avisos_internos_por_etapa": dict(avisos_internos),
    "formas_descricao": [
        {
            "forma": f,
            "quantidade": quantidade,
            "pks": pk_por_forma[f],
        }
        for f, quantidade in sorted(formas.items())
    ],
    "grupos_chaves_valor_depois": [
        {
            "chaves": sorted(
                chave_publicavel(chave) for chave in chaves
            ),
            "quantidade": quantidade,
        }
        for chaves, quantidade in sorted(grupos_chaves.items())
    ],
    "competencias": {},
}

total_parciais = 0

for mes in MESES:
    medidas = {
        chave: resumir(mes, chave)
        for chave in CHAVES
    }

    atos_adicionais = medidas["D1_atos_auditados"]["registros"]
    parciais_adicionais = medidas["D1_parcial"]["registros"]

    atos_somados = ATOS_X2[mes] + atos_adicionais
    parciais_somados = PARCIAIS_X2[mes] + parciais_adicionais

    total_parciais += parciais_somados

    saida["competencias"][f"{ANO}-{mes:02d}"] = {
        "universo_limite_superior": dict(universo[mes]),
        "medidas_381": medidas,
        "D1_atos_auditados_somados_x2": atos_somados,
        "D1_parcial_somados_x2": parciais_somados,
        "minutos_efetivamente_corrigidos": None,
        "exportacoes_comprovadamente_erradas": None,
    }

if coorte_compativel and total_parciais > 0:
    saida["D1_jan4"] = "entra"
elif completa:
    saida["D1_jan4"] = "sai"
else:
    saida["D1_jan4"] = "pendente"

print(json.dumps(
    saida,
    ensure_ascii=True,
    separators=(",", ":"),
    sort_keys=True,
))
```

A recuperação pelo vínculo atual da célula fundamenta-se em `app/chamados/juizes.py:1473-1484`. Sua cobertura das 381 auditorias e a execução da sonda permanecem [nao verificado].

## 3. Critério de saída da jan4

| Competência | Atos x_2 fornecidos | Parciais x_2 fornecidos |
|---|---:|---:|
| 10/2026 | 311 | 0 |
| 11/2026 | 203 | 0 |
| 12/2026 | 16 | 0 |

Fonte: x_2 fornecido. Reprodução independente [nao verificado].

- **Sai:** `completa=1` e zero parciais nas três competências após incorporar as 381.
- **Entra:** pelo menos um parcial encontrado nas três competências.
- **Pendente:** zero parciais encontrados com classificação incompleta.

A condição de parcial permanece `bool(acoes and erros)`, conforme a medida D1 fornecida e `app/ponto/services/veredito_celula.py:487-536`.

**Situação definitiva de D1 na jan4:** [nao verificado].

## 20/12 20:40 · sessao c5f27a707eb5 · O38 · verificador · origem=Code

RESUMO: bloqueia 3, fila 4 | proximo: corrigir os motivos pelo estado final e preservar os detalhes do recibo | onde: app/chamados/services/validacao.py:1306,1314,1326

## 1. Bloqueios

### B1 — O aviso pode conservar uma causa superada por outro administrador

A dz10 atualiza a causa da irmã quando uma **nova tentativa do próprio clique** devolve outro erro. Na releitura final, verifica se a irmã continua sem materialização, mas recupera a causa exclusivamente do mapa acumulado. O motivo persistido mais recente não participa dessa decisão. `app/chamados/services/validacao.py:1256,1306-1307`.

**Contraexemplo pelo inline e pelo lote:**

1. Partir do cenário do RED da mudança de causa, com duas perguntas selecionadas, A e B, e uma irmã C anteriormente validada, com divergência de data e competência aprovada. `app/chamados/tests/test_validar_diz_o_desfecho.py:526-540`.
2. Validar A. A tentativa de materializar C registra `DATA_EM_DISPUTA`. `app/chamados/services/materializacao.py:2170-2189`.
3. Entre os itens, outro administrador confere a data de C e valida B pelo detalhe. Essa validação percorre novamente a disputa e registra `COMPETENCIA_APROVADA` em C, substituindo seu motivo persistido. `app/chamados/views.py:534,1348`, `app/chamados/services/validacao.py:1204-1214,889`, `app/chamados/services/materializacao.py:1927-1933,2506-2521`.
4. O clique original encontra B já validada e pula a tentativa. Consequentemente, não recolhe a nova causa de C. `app/chamados/views_cobrar.py:228-230`, `app/chamados/services/validacao.py:1405-1409`.
5. Na releitura final, C continua sem materialização. O recibo recupera `DATA_EM_DISPUTA` do mapa antigo e pede uma conferência de data já realizada. `app/chamados/services/validacao.py:1301-1307`.

| Informação | Estado final derivado |
|---|---|
| Motivo persistido de C | `COMPETENCIA_APROVADA` |
| Motivo apresentado em `avisos` | `DATA_EM_DISPUTA` |
| Validações atribuídas ao clique original | 1 |

`app/chamados/services/validacao.py:1256,1306-1311,1439`.

O RED existente cobre a mudança de causa devolvida pela segunda tentativa do próprio clique. A variante em que outro administrador executa essa tentativa permanece sem cobertura demonstrada. `app/chamados/tests/test_validar_diz_o_desfecho.py:542-568`.

A sequência é demonstrável pelas portas de produção e pela leitura do código. Sua execução independente e ocorrência em produção estão [nao verificado].

### B2 — A recusa própria pode sobreviver à resolução por outra pessoa

A identidade do ato exclui corretamente uma validação posterior feita por outra pessoa. O filtro dos avisos próprios conserva, entretanto, a mensagem anterior sempre que houve devolução da validação. `app/chamados/services/validacao.py:1310-1312`, `app/chamados/views_cobrar.py:234-249`.

**Contraexemplo:**

1. A é uma pergunta de hora em competência aprovada. Sua validação é devolvida, e a mensagem informa que a pergunta segue com o administrador. `app/chamados/tests/test_validar_diz_o_desfecho.py:842-849`, `app/chamados/catalogo/recusa.py:119-122`.
2. Entre os itens A e B, o DP reabre o fechamento e outro administrador valida A pela porta do detalhe, gravando a batida. `app/ponto/views.py:1456-1478`, `app/ponto/services/fechamento.py:1681-1687`, `app/chamados/views.py:515-534`.
3. O clique original valida B normalmente. A releitura exclui A da contagem porque sua nova validação tem outra identidade. `app/chamados/services/validacao.py:1310-1312`.
4. O inline conserva o aviso antigo, pois `devolvida=True` produz `precisa_validacao=False`. O lote conserva a mesma mensagem em `recusados`. `app/chamados/views_cobrar.py:234-249`, `app/chamados/services/validacao.py:1418,1437`.

O resultado pode apresentar A como uma pergunta que ainda exige decisão, embora sua validação e batida já tenham sido resolvidas pelo outro administrador. A contagem de autoria está correta, mas o motivo apresentado diverge do estado final. `app/chamados/services/validacao.py:1311`, `app/chamados/views_cobrar.py:246-249`.

A execução integral do contraexemplo está [nao verificado].

### B3 — Regressão na informação factual apresentada pelo recibo inline

O materializador informa a PK da pergunta, o tipo e a hora da batida reaproveitada, além da hora declarada pelo colaborador. `app/chamados/services/materializacao.py:1735-1740`.

O serviço individual ainda entrega essa informação. O novo agregador descarta o texto e conserva somente o tipo de plantio. A releitura final produz uma mensagem genérica. `app/chamados/services/validacao.py:963-966,1243-1245,1326-1328`.

Consequências concretas:

- A diferença entre a hora declarada e a hora efetivamente reaproveitada desaparece do recibo inline. `app/chamados/services/materializacao.py:1736-1740`, `app/chamados/services/validacao.py:1327-1328`.
- Dois reaproveitamentos distintos passam a produzir a mesma frase, que o toast reduz a uma única ocorrência. `app/templates/chamados/partials/_lista_chamados.html:170-177`.
- No aceite de folga, também desaparecem a data, a distinção entre folga nova e existente e as ações realizadas. Ambas as situações recebem a frase genérica de encerramento sem batida. `app/chamados/services/validacao.py:583-585,648-651,1329-1331`.

O contrato anterior apresentava o motivo da resposta da ação em `nao_gravados`, conforme a remoção registrada em x_1, `app/chamados/views_cobrar.py:233-241` da base.

É uma regressão de informação operacional. O administrador perde dados que identificavam o que efetivamente aconteceu com cada pergunta. A reprodução pelo navegador está [nao verificado].

## 2. Os três bloqueios do laudo dz7

| Bloqueio anterior | Veredito |
|---|---|
| B1 — Desfecho desatualizado quando outra iteração materializa a pergunta | **Curado no contraexemplo original.** O agregador incorpora desfechos posteriores sem exigir nova validação e consulta novamente a materialização. `app/chamados/services/validacao.py:1246-1249,1301-1337`. |
| B2 — Irmã materializada posteriormente ou com mudança de causa | **Curado parcialmente.** A materialização posterior suprime o aviso e uma nova tentativa atualiza a causa. Permanece o B1 deste laudo. `app/chamados/services/validacao.py:1256,1306`. |
| B3 — Botão do Copiloto omite avisos | **Curado.** Apresenta `avisos` e os motivos de `nao_gravados`. `app/templates/core/_copiloto.html:255-261`. |

Os REDs dos contraexemplos originais de B1 passam pelo POST inline e pelo POST do lote. `app/chamados/tests/test_validar_diz_o_desfecho.py:450-524`.

O RED original de B2 exercita ambas as portas, tanto para desaparecimento quanto para mudança de causa da recusa. `app/chamados/tests/test_validar_diz_o_desfecho.py:526-572`.

A execução independente está [nao verificado].

## 3. Recibo por pergunta

| Quadro | Resultado da conferência |
|---|---|
| Par criado pelo inline | As duas validações entram no mapa, e as duas PKs selecionadas contam. `app/chamados/services/validacao.py:690-715`, `app/chamados/views_cobrar.py:209,240-245`. |
| Par criado pelo lote | A segunda metade já validada pelo clique permanece elegível à contagem final. `app/chamados/services/validacao.py:1405-1409,1421-1429`. |
| Par desfeito | A identidade da irmã só é incorporada depois do sucesso do savepoint. `app/chamados/services/validacao.py:690-715`. |
| Reabertura entre itens | A validação compensada deixa de contar. `app/chamados/services/validacao.py:1310-1312`. |
| Validação posterior por outra pessoa, inclusive no mesmo instante | A PK do ato distingue as duas validações. O RED cobre esse empate. `app/chamados/services/validacao.py:1277-1281,1311`, `app/chamados/tests/test_validar_diz_o_desfecho.py:424-447`. Permanece B2 quanto à mensagem da recusa anterior. |
| Folga nova ou existente | A identidade é recolhida e o encerramento por `admin_decidiu` permite `resolvida_sem_batida`. `app/chamados/services/validacao.py:569-585,601-651`, `app/chamados/models.py:3741`, `app/chamados/juizes.py:785-788`. Permanece B3 quanto à informação apresentada. |
| Pergunta sem cartório | O plantio conserva as derivações existentes do dia. A impossibilidade de consultar K6 nos casos sujeitos à guarda tem recusa explícita. `app/chamados/services/materializacao.py:623-650,883-889`. Divergência adicional introduzida pela dz10 [nao verificado]. |
| Posto | Pode conservar a validação com recusa de materialização. Está fora da classe A. `app/chamados/tests/test_validar_diz_o_desfecho.py:935-945`, `app/chamados/services/validacao.py:1534-1535`. |
| Irmã recusada | A deduplicação por dono e o agrupamento por causa estão implementados. Permanece B1 para mudança de causa fora do próprio clique. `app/chamados/services/validacao.py:1001-1024,1256,1306`. |

Os testes dos pares exercitam os dois POSTs e conferem o recibo completo e o espelho. `app/chamados/tests/test_bug_par_projetado.py:164-184`.

### Identidade da validação

A identidade usada no recibo provém da linha escrita pelo próprio ato. `_carimbar_validacao` acrescenta a nova validação ao fim do lote, `registrar` devolve as instâncias criadas, e `_recibo_do_carimbo` recolhe a última. `app/chamados/services/validacao.py:172-186`, `app/chamados/models.py:5238-5266,5342-5359`.

A fonte SQL exclui as validações compensadas e desempata pelo instante e pela PK. A releitura confronta essa identidade com a composta. `app/chamados/models.py:4182-4204`, `app/chamados/services/validacao.py:1277-1281,1310-1312`.

## 4. Juízes e selo de vitalidade

**A escolha dos juízes da dz10 procede.**

- `_decisao_materializacao_de_fato` é a autoridade cujo resultado booleano alimenta `_pergunta_materializada_de_fato`. O explicador da Central também consome diretamente seus ramos e `RAMOS_COM_BATIDA`. `app/chamados/juizes.py:738-752`, `app/chamados/services/explicador.py:98,123-125`.
- `pergunta_sem_lastro_ou_viva` é a regra usada por `perguntas_corrigiveis`. Sua combinação com o juiz de materialização é necessária porque C6 considera a pergunta validada imediatamente morta. `app/chamados/juizes.py:1605-1606,1698-1703,1966-1971`.
- `_VIAS_DE_RECUSA` é a mesma fonte usada pelo estado de aplicação apresentado no fio. `app/chamados/services/materializacao.py:936-967`.

### Divergências entre carimbo e juiz

| Quadro | Resultado correto |
|---|---|
| Batida retratada, carimbo mantido, sem outra testemunha | `sem_plantio`. A batida retratada perde força probatória. `app/chamados/juizes.py:817-825,889-891`, `app/chamados/services/validacao.py:1313-1322`. |
| Batida retratada com trilha de encerramento | `ja_materializada`, sem prova de batida viva. O ramo `retratacao_com_trilha` fica fora de `RAMOS_COM_BATIDA`. `app/chamados/juizes.py:744-752`, `app/chamados/services/validacao.py:1332-1334`. |
| Via de recusa | A pergunta pode estar encerrada, e a aplicação continua recusada. `app/chamados/services/materializacao.py:936-967`, `app/chamados/services/validacao.py:1301`. |

Existe porta real de retratação de batida. Ela retira a marca da apuração e grava sua trilha. `app/ponto/views.py:3448-3457`, `app/ponto/registro_batida.py:392-400`.

O RED da dz10 demonstra os dois quadros de retratação para batidas criadas e reaproveitadas mediante atualização direta da batida e inserção da trilha. A sequência integral pela porta humana, incluindo suas cascatas, está [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:573-611`.

### O `continue` antecipado

Não altera a composição dos avisos para o universo recebido. A condição exclui somente perguntas que não são donas de avisos e que tampouco possuem simultaneamente seleção e recibo. Os erros sem dono já foram recolhidos antes do laço. `app/chamados/services/validacao.py:1295-1309`.

O selo continua exigindo os juízes de vitalidade e rejeitando comparações diretas pelos carimbos. `app/chamados/tests/test_contract_leitores_vitalidade.py:2-10,366-369`.

## 5. Travas e transações

A releitura final toma a trava do colaborador dentro de um atomic próprio. O inline trava um colaborador. O lote trava o conjunto dos colaboradores alcançados. `app/chamados/views_cobrar.py:237-245`, `app/chamados/services/validacao.py:1424-1429`.

A autoridade `trava_na_ordem` normaliza os identificadores e adquire as travas por PK crescente, segundo a ordem Colaborador → Disputa → Chamado → Pergunta. A releitura final solicita somente a primeira dessas classes. `app/chamados/models.py:3239-3263,3272-3337`.

| Porta concorrente | Trava observada |
|---|---|
| Validação e plantio | Colaborador antes das demais linhas, com reconferência do universo. `app/chamados/services/materializacao.py:2372-2393`. |
| Conferência de data | Trava do colaborador antes da releitura e escrita. `app/chamados/services/validacao.py:1191-1207`. |
| Reabertura de pergunta | Colaboradores ordenados antes da compensação. `app/chamados/services/disputa_emissao.py:1840-1848`. |
| Retratação de batida | Colaborador antes da Batida. `app/ponto/registro_batida.py:346-348`. |

Os atomics por item terminam antes da aquisição final nas duas portas. `app/chamados/views_cobrar.py:218-237`, `app/chamados/services/validacao.py:1396-1425`.

As configurações apresentadas de SaaS e produção não estabelecem `ATOMIC_REQUESTS`. A configuração efetivamente implantada está [nao verificado]. `app/config/settings/saas.py:83-92`, `app/config/settings/prod.py:9-18`.

A trava final fornece uma leitura protegida contra as portas que compartilham essa trava. A classificação incorreta de B1 e B2 acontece mesmo depois de obtê-la, pois os textos recuperados pertencem às tentativas anteriores. `app/chamados/services/validacao.py:1306-1317`, `app/chamados/views_cobrar.py:246-249`.

Inversão nova de ordem ou deadlock reproduzido [nao verificado].

## 6. Copiloto e demais consumidores

### Botão e chat

O botão consome o JSON do endpoint `validar_lote`. O chat chama diretamente o mesmo serviço e produz outro JSON, contendo a frase construída pelo backend. Ambos compartilham o escritor e o resultado de origem. `app/templates/core/_copiloto.html:248-261`, `app/chamados/views_cobrar.py:300-308`, `app/core/views_ia.py:174-189`.

No fluxo normal de proposta não vazia, o botão apresenta “Todos entraram” somente quando `recusados`, `avisos` e `nao_gravados` estão vazios. `app/chamados/views_cobrar.py:330-345`, `app/templates/core/_copiloto.html:234-243,255-258`.

O RED executa o JavaScript para as quatro combinações correspondentes. `app/chamados/tests/test_validar_diz_o_desfecho.py:613-642`.

### Censo dos leitores

| Consumidor | Conferência |
|---|---|
| Toast inline | Lê `avisos`, `nao_gravados` e `pendentes`. Reaproveitamento e encerramento legítimo sem batida conservam o estilo de sucesso. `app/templates/chamados/partials/_lista_chamados.html:168-177`. Regressão B3. |
| JSON do lote | Preserva as chaves anteriores e acrescenta `avisos` quando necessário. `app/chamados/views_cobrar.py:301-308`. |
| Prévia do lote | Apresenta recusados, não gravados e avisos. `app/templates/chamados/partials/_lote_preview.html:6-11`. |
| Chat | Incorpora os avisos à frase do resultado. `app/core/views_ia.py:196-209`. |
| Detalhe e fio | Mantêm a mensagem própria acompanhada dos avisos das irmãs. `app/chamados/services/acoes_disputa.py:34-53`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`. |

Os outros leitores diretos de `validar_pergunta` são declaração textual, correção administrativa, veredito da célula, foto recebida e comando de validação classe A. As chaves de retorno anteriores continuam presentes nos caminhos alterados. `app/chamados/services/declaracao_texto.py:747`, `app/chamados/services/acoes_disputa.py:458`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`, `app/chamados/services/validacao.py:944-987`.

Regressão adicional nesses consumidores diretos [nao verificado].

## 7. Fila

**F1 — Mutantes históricos com âncoras desatualizadas.** `lote_entrada` ainda busca `recusados.append`, `lote_releitura` busca `validadas += 1`, e `lote_entrada_sem_prefetch` exige ocorrência única onde atualmente existem duas. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33-59`, `app/chamados/services/validacao.py:1371-1386,1400-1401,1429-1439`.

**F2 — Catracas nominais desatualizadas.** A allowlist conserva `_validacao_ficou`, função removida. A catraca nominal da composta ainda não inclui `validacoes_que_ficaram`. `app/chamados/tests/test_contract_leitores_vitalidade.py:300-301`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17-29`.

**F3 — Cobertura da retratação e procedência da batida.** O novo teste chama o agregador diretamente. O recibo conserva a identidade da validação e a espécie do plantio, enquanto a testemunha final da batida é descartada. Uma substituição da batida original por outra testemunha válida merece teste pelas portas reais. Divergência efetivamente alcançável nessa variante [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:590-610`, `app/chamados/services/validacao.py:1243-1245,1304,1323-1328`.

**F4 — Envelope de erro do Copiloto.** O endpoint pode responder HTTP 200 com `ok=False` e `erros` quando não há referências. O botão ignora esses campos e nesse envelope apresenta “Todos entraram”. A proposta normal impede a criação desse pedido vazio. Alcance desse quadro pela interface regular [nao verificado]. `app/chamados/views_cobrar.py:301-303`, `app/templates/core/_copiloto.html:234-238,252-261`.

## 8. Placar e decisão de pouso [nao verificado]

Segundo os anexos fornecidos:

- Controle — 546 testes verdes. `x_5_placar.txt:1`. [nao verificado]
- RED e M7 — cinco falhas cada, nas quatro verificações de retratação e no selo de vitalidade. `x_5_placar.txt:2-3`.
- Volta dz10 — hash solicitado, 21.016 testes, zero vermelhos e Ruff zero. `x_6_volta.txt:1`. [nao verificado]

A correção B023 vincula as três variáveis do laço à função interna, preservando as asserções. `app/chamados/tests/test_validar_diz_o_desfecho.py:590-610`.

A execução independente, a certificação dos mutantes históricos e a identidade Git da cópia estão [nao verificado].

**Decisão de pouso: bloqueia.** A contagem por identidade e a consulta ao juiz resolvem os contraexemplos centrais da dz7. Restam dois caminhos que apresentam motivos superados e uma regressão de informação factual do recibo. `app/chamados/services/validacao.py:1306-1307,1326-1331`, `app/chamados/views_cobrar.py:246-249`.

Laudo por leitura estática, sem subagentes, sem alteração de arquivos e sem execução da suíte. Ocorrências efetivas dos novos contraexemplos no banco de produção [nao verificado]. [nao verificado]

## 20/12 20:38 · sessao ffdf37384b5c · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: reduzir e resolver a incompatibilidade de versoes antes do pouso | onde: app/chamados/services/acoes_disputa.py:30

## 1. Independência da REABRIR

**SIM. A P14 recomposta cumpre seu contrato quando executada integralmente na versão mi7.** `app/chamados/services/validacao.py:795-885`.

- **Motivo obrigatório:** confirmação sem texto, com espaços ou com mais de 300 caracteres é recusada pelo escritor existente. `app/chamados/services/validacao.py:795-806`.
- **Trilha antes do plantio:** registra autor, IP, horários, diferença e motivo antes do carimbo. Se a trilha falhar, recusa o ato. A devolução retira o aceite da tentativa. `app/chamados/services/validacao.py:814-842,870-885`.
- **Aviso parcial:** os dois canais comunicam a pendência restante mediante a mesma função, consumida pelo detalhe e pelo fio. `app/chamados/services/acoes_disputa.py:131-189`, `app/chamados/services/fio.py:946-954`.
- **Declaração textual:** eliminada a confirmação automática da implausibilidade. `app/chamados/services/declaracao_texto.py:747`.

### Dependências de rq1–rq3

| Ponto examinado | Resultado |
|---|---|
| Anúncio do Reabrir | Voltou à contagem numérica pelo juiz existente. A P14 acrescenta somente o campo de motivo no formulário de validação. `app/templates/chamados/partials/modal_fio.html:308,410-418`, `app/chamados/templatetags/chamados_tags.py:252-269`. |
| Leitura composta | Autoridade anterior à REABRIR, utilizada normalmente pela validação e materialização. `app/chamados/models.py:5150-5163`, `app/chamados/services/validacao.py:773-782`. |
| `test_e3_porta_A_reabrir_nao_planta_segunda` | Exercita o escritor comum de reabertura. A alteração P14 fornece motivo nos horários implausíveis para alcançar as guardas contra plantio duplicado. `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:111-149,152-180`. |
| Teste do anúncio | Conserva a expectativa anterior de anúncio numérico e consulta ao juiz. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:104-119`. |

Nenhuma dependência funcional de rq1–rq3 identificada nos trechos que pousam. A comparação histórica dos cinco cherry-picks permanece [nao verificado], pois a cópia carece de metadados Git.

## 2. Preservação das mudanças da main

**SIM, nos quatro arquivos, conforme o delta x_7 fornecido e a conferência da cópia.**

| Arquivo | Evidência da coexistência |
|---|---|
| `chamados/services/fio.py` | Preserva a propagação de `hoje` à autoridade de vitalidade e incorpora a declaração textual e o aviso parcial. `app/chamados/services/fio.py:226-237,827-830,946-954`. |
| `chamados/views.py` | Conserva a permissão do contador de HE e a proteção da reabertura, junto da nova delegação da declaração textual. `app/chamados/views.py:511-513,793-805,1438-1458`. |
| `chamados/tests/test_saida_noturna_c45_sem_banco.py` | Preserva a simulação da permissão e do seletor de corrigíveis, acrescentando as verificações dos dois pushes. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:250-263,343-373`. |
| `ponto/services/veredito_celula.py` | Preserva trava, releitura da empresa, veto por competência e seleção da pergunta. Acrescenta o transporte do motivo ao escritor. `app/ponto/services/veredito_celula.py:249-277,310-316`. |

A identidade integral das mudanças de `90bcd7bdb..02f8a79ea` permanece [nao verificado].

## 3. Classe que encerrou a REABRIR

**BLOQUEIA 1 — a mesma classe de incompatibilidade entre módulos residentes reaparece na P14.** `bin/deploy.sh:4-14`.

| Chamador novo | Módulo antigo residente | Consequência deduzida do delta |
|---|---|---|
| `acoes_disputa` | `validacao` | `TypeError` pelo argumento novo `motivo_implausivel`, inclusive em validação de hora plausível. `app/chamados/services/acoes_disputa.py:25-31`. |
| `veredito_celula` | `validacao` | Mesmo erro pela porta Resolver. `app/ponto/services/veredito_celula.py:310-316`. |
| `views` ou `fio` | `acoes_disputa` | `ImportError` de `acao_aplicar_declaracao_texto`. `app/chamados/views.py:512`, `app/chamados/services/fio.py:829`. |
| `fio` | `acoes_disputa` | `ImportError` de `avisar_regularizacao` depois da chamada ao materializador e do registro de auditoria. `app/chamados/services/fio.py:946-954`. |

**Há caminho pelas portas reais para a residência anterior dos módulos.**

- A conferência da data importa `validacao` antes de conferir sequer o método HTTP. Uma requisição anterior à publicação pode deixar esse módulo residente. `app/chamados/views.py:1343-1349`.
- A validação inline importa `acoes_disputa` antes da recusa departamental e antes de importar `fio`. Uma recusa pode deixar o primeiro módulo residente, permitindo a importação posterior do segundo. `app/chamados/views_cobrar.py:154-162`.

Os templates acrescentam campos HTML comuns, sem exigir tag nova. `app/templates/chamados/partials/_pergunta_card.html:83-91`, `app/templates/chamados/partials/modal_fio.html:303-311`, `app/templates/ponto/partials/_veredito_dia.html:24-33`.

A reprodução com versões misturadas permanece [nao verificado]. O PRINCIPIO determina que essa dúvida bloqueia. `CLAUDE.md:162-167`.

## 4. ENTRADA-COM-APETITE-V2

O corte `ENTRADA-COM-APETITE-V2-2012-1905` e seu texto literal em `logs/AVAIS-2012/` permanecem [nao verificado]. Aplico a lei disponível na cópia.

- **(1) Já faz?** A main aceita a confirmação sem motivo. A necessidade de correção foi reconhecida na entrada anterior. A incidência histórica não é reconstruível pela trilha existente. `app/docs/BACKLOG.md:1142`, `app/docs/RELATO.md:12042`.
- **(3) Cabe na saída existente?** Sim. A porta `validar_pergunta` comporta a exigência de motivo e trilha. A entrada da P14 já decidiu por essa correção simples. `app/docs/RELATO.md:11907`, `app/chamados/services/validacao.py:795-837`.
- **(5) Teto:** sete voltas informadas no pedido. O teto normativo do novo corte permanece [nao verificado].

**DECIDIDO PELA LEI — ENTRADA-DE-OBRA e MENOS-E-MAIS: reduzir ao contrato aprovado na porta existente, resolver a incompatibilidade de publicação e conservar as entregas da P14 | contestável.** `CLAUDE.md:176-180,233-237`, `app/docs/CORTES.md:854-857`.

A abertura automática de mi8 deve aguardar a decisão sobre a classe de bloqueio e a conferência do teto vigente. `CLAUDE.md:214-220`.

## 5. LEI-AKITA e PRINCIPIO

- **Origem e escritor único:** atendidos na árvore mi7. O escritor canônico conserva a decisão e consulta o juiz existente. `app/docs/JUIZES.md:43`, `app/chamados/services/validacao.py:795-842`.
- **Dinheiro:** preservado o veto K6 antes do plantio e a reconferência posterior. Impacto em minutos ou reais da frota [nao verificado]. `app/chamados/services/validacao.py:214-230,811-813,876-898`.
- **Mão única:** obrigatório pelo arquivo `app/ponto/services/veredito_celula.py:313`, conforme `CLAUDE.md:159-175`. Opus final [nao verificado].
- **Regressão funcional:** o dado fornecido comprova controle com 167 testes verdes, RED e morte dos mutantes M1–M3. `x_4_placar.txt:1-5`. A volta registra 21.129 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]
- **Regressão de deploy:** permanece o bloqueio descrito no item 3. A suite fornecida não demonstra compatibilidade entre versões residentes. `bin/deploy.sh:9-14`, `CLAUDE.md:162-167`.

### Fila

Mantida a contagem de seis itens informada no enunciado para mi6. O conteúdo integral de `x_9_verif_mi6.md` permanece [nao verificado].

**Veredito:** a retirada da REABRIR preservou a cura funcional da P14. O pouso da mi7 permanece bloqueado pela incompatibilidade de contratos entre módulos durante a publicação. `app/chamados/services/acoes_disputa.py:25-31`, `app/chamados/services/fio.py:946-954`, `CLAUDE.md:162-167`.

## 20/12 20:36 · sessao 9c2e883ed499 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO de T15/T16 | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:440

**Cura construída — cinco arquivos tocados**

- `app/pautas/services.py:216` — D1. A complementação devolve `True` quando grava e `False` quando perde a corrida.
- `app/chamados/services/fabrica_da_celula.py:339` — D1. O juiz exige texto posterior e prazo nas pautas fechadas. A fábrica cria nova pauta se a complementação falhar, sob a mesma trava (`:420`).
- `app/chamados/services/fabrica_da_celula.py:402` — D2. Releitura do colaborador após a trava e descarte do diagnóstico posterior superado.
- `app/escala/management/commands/lavrar_previsto_cego.py:79` — Propagação da indicação nominal do fato posterior.
- `app/escala/tests/test_o143_batida_sem_vinculo.py:440` — T15 e T16 escritos antes da cura.
- `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:219` — D3. Selo adaptado à guarda de complementação condicionada.

**Mutantes para certificação**

| Mutante | Alteração | Mordida esperada |
|---|---|---|
| M15a | Devolver `True` quando o UPDATE afeta zero linhas (`pautas/services.py:229`). | T15, ausência da nova pauta, `test_o143_batida_sem_vinculo.py:485`. |
| M15b | Retirar `posterior=posterior` da consulta de fechadas (`fabrica_da_celula.py:363`). | T15, fechamento antigo impede entrega. |
| M15c | Retirar a exigência de prazo preenchido (`fabrica_da_celula.py:345`). | T15, texto posterior sem prazo impede entrega. |
| M16a | Retirar `refresh_from_db()` (`fabrica_da_celula.py:404`). | T16, reativação imediatamente antes da trava. |
| M16b | Retirar a guarda `posterior_lavrado and not posterior` (`fabrica_da_celula.py:406`). | T16, diagnóstico falso após reativação. |
| M17 | Restaurar escrita direta da pauta na fábrica. | `test_censo_escritas.py:298`. |
| M18 | Introduzir `select_for_update` fora da trava canônica. | `test_e1_v7_catracas.py:387`. |

Morte efetiva dos mutantes [nao verificado].

**Prova local**

- E4 C20 — **6 testes verdes**. `app/chamados/tests/test_e4_c20.py:52`.
- Catracas, selo do juiz e asserção do escritor único — **37 testes verdes**, executados com `unittest.TestCase` em memória devido à ausência de Django completo. `test_e1_v7_catracas.py:387`, `test_juiz_pauta_cadastro_sem_turno.py:301`, `test_censo_escritas.py:298`. [nao verificado]
- Censo adicional — 21 verdes, um erro de importação e dois dependentes do registro Django. `test_censo_escritas.py:215`, `:325`, `:347`.
- Cinco fontes compiladas em memória. `git diff --check` limpo.
- RED material na base, T15/T16 verdes na cura, T10–T14 e Ruff [nao verificado]. A tentativa anterior à cura falhou na importação de `django.contrib` (`test_o143_batida_sem_vinculo.py:5`).

**D4.** A corrida inversa segue na fila do laudo, conforme o brief (`app/pautas/services.py:272`).

LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:402, testemunha=app/pautas/services.py:216 e app/escala/services/leitor_celula.py:38, RED=T15/T16 pendentes de certificação, quem-mais-le=lista DP e chip (app/pautas/services.py:351 e :374), juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12)

## 20/12 20:31 · sessao 1b499bac1e47 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: lista ao DP e completar a medida dos 31 dias pendentes | onde: x_1_total.txt:271, x_5_sonda_destinos.md:332

## 1. Explicação da lacuna 12/43

**A lacuna é de medição da sonda.** Os 43 dias foram individualizados nas duas árvores, mas a i3 deixou de capturar a resposta da regra em 31 deles. `x_1_total.txt:271`

| Competência | Cobertura i3 | Dias mistos | Comparáveis | Publicação nula | Regra real e sem publicação nulas | Dias só na main |
|---|---:|---:|---:|---:|---:|---:|
| 2026-10 | 698/698 | 16 | 0 | 16 | 16 | 0 |
| 2026-11 | 654/654 | 13 | 4 | 9 | 9 | 0 |
| 2026-12 | 603/603 | 14 | 8 | 6 | 6 | 0 |
| **Total** | **1955/1955** | **43** | **12** | **31** | **31** | **0** |

Fonte da tabela: `x_3_lotes_i3.txt:1-41`, `x_2_main.txt:4,12,20`, `x_1_total.txt:253-271`.

### Onde a sonda perde a medida

- `observar_dia` registra a resposta real e a contraprova com `he_publicada=None`. `x_5_sonda_destinos.md:279-296`
- O `except Exception: respostas.clear()` pode apagar todas as capturas daquele colaborador na competência, permitindo que a apuração prossiga. `x_5_sonda_destinos.md:298-333`
- Quando `respostas.get(d)` devolve `None`, a sonda atribui `None` à publicação e às duas respostas da regra. `x_5_sonda_destinos.md:335-345`
- A consolidação depende de valores numéricos em `regra_sem_publicacao_h` e `main_h`. Sem eles, produz `PENDENTE_DE_MEDIDA`. `x_5_sonda_destinos.md:35`, função `consolidar`.

A causa concreta da ausência de cada captura, seja exceção ou dia não visitado pelo consumidor, permanece [nao verificado].

Os 31 dias podem ter destino determinável mediante uma captura completa. Sua impossibilidade de destinação permanece [nao verificado].

## 2. LISTA AO DP

### Rubricas com diferença medida

Delta positivo significa `regra_sem_publicacao_h − main_h`. A coluna h+min está arredondada ao minuto mais próximo. A equivalência dessa contraprova com a cura integral permanece [nao verificado]. `x_5_sonda_destinos.md:39`

| Colab ID | Data | Competência | Rubrica | Delta (min) | h+min | Estado | Fonte |
|---:|---|---|---|---:|---|---|---|
| 174 | 2026-11-14 | 2026-11 | HE50 | +32,9277 | 0h33 | nao_entregue | `x_1_total.txt:94` |
| 382 | 2026-12-18 | 2026-12 | HE50 | +117,9199 | 1h58 | nao_entregue | `x_1_total.txt:159` |
| 474 | 2026-12-17 | 2026-12 | HE50 | +84,9439 | 1h25 | nao_entregue | `x_1_total.txt:164` |
| 474 | 2026-12-18 | 2026-12 | HE50 | +85,4946 | 1h25 | nao_entregue | `x_1_total.txt:169` |
| 627 | 2026-12-17 | 2026-12 | HE50 | +120,0000 | 2h00 | nao_entregue | `x_1_total.txt:174` |
| 627 | 2026-12-17 | 2026-12 | HE100 | +530,1094 | 8h50 | nao_entregue | `x_1_total.txt:175` |
| 922 | 2026-10-25 | 2026-11 | HE100 | +319,4984 | 5h19 | nao_entregue | `x_1_total.txt:135` |
| 922 | 2026-10-27 | 2026-11 | HE100 | +457,8244 | 7h38 | nao_entregue | `x_1_total.txt:140` |
| 922 | 2026-12-15 | 2026-12 | HE100 | +360,8350 | 6h01 | nao_entregue | `x_1_total.txt:185` |
| 922 | 2026-12-18 | 2026-12 | HE50 | +120,0000 | 2h00 | nao_entregue | `x_1_total.txt:189` |
| 922 | 2026-12-18 | 2026-12 | HE100 | +173,8702 | 2h54 | nao_entregue | `x_1_total.txt:190` |

**Destino: `DP_CONFERIR_RUBRICA` — 11 diferenças, 9 dias, 5 colaboradores distintos.** `x_1_total.txt:94-218`

### Totais medidos por competência e rubrica

| Competência | HE50 | HE100 | HE100 feriado | HE50 noturna | HE100 noturna |
|---|---:|---:|---:|---:|---:|
| 2026-10 | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| 2026-11 | 32,9277 min (0h33) | 777,3228 min (12h57) | 0 | 0 | 0 |
| 2026-12 | 528,3585 min (8h48) | 1064,8146 min (17h45) | 0 | 0 | 0 |
| **Total medido** | **561,2862 min (9h21)** | **1842,1373 min (30h42)** | **0** | **0** | **0** |

Fonte: `x_1_total.txt:256-270`.

| Competência | HE50 + HE100 | h+min |
|---|---:|---:|
| 2026-10 | [nao verificado] | [nao verificado] |
| 2026-11 | 810,2505 min | 13h30 |
| 2026-12 | 1593,1731 min | 26h33 |
| **Total medido** | **2403,4235 min** | **40h03** |

Fonte: `x_1_total.txt:256-270`. A diferença de 0,0001 min na soma das competências decorre do arredondamento independente dos totais. `x_5_sonda_destinos.md:35`, função `consolidar`.

### Pendências de medida para o DP

Nas 31 linhas abaixo, as cinco rubricas têm delta em minutos e h+min [nao verificado]. O destino informado pela sonda é `PENDENTE_DE_MEDIDA`. `x_1_total.txt:4-218`

| Colab ID | Data | Competência | Rubrica | Estado | Fonte |
|---:|---|---|---|---|---|
| 277 | 2026-10-02 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:4-8` |
| 277 | 2026-10-18 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:9-13` |
| 384 | 2026-09-26 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:14-18` |
| 439 | 2026-10-10 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:19-23` |
| 516 | 2026-09-22 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:24-28` |
| 820 | 2026-10-05 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:29-33` |
| 879 | 2026-10-16 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:34-38` |
| 922 | 2026-09-26 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:39-43` |
| 932 | 2026-10-07 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:44-48` |
| 932 | 2026-10-09 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:49-53` |
| 932 | 2026-10-15 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:54-58` |
| 932 | 2026-10-17 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:59-63` |
| 932 | 2026-10-19 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:64-68` |
| 944 | 2026-10-11 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:69-73` |
| 949 | 2026-10-16 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:74-78` |
| 962 | 2026-10-11 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:79-83` |
| 81 | 2026-11-11 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:84-88` |
| 130 | 2026-10-29 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:89-93` |
| 220 | 2026-11-10 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:104-108` |
| 250 | 2026-11-06 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:109-113` |
| 515 | 2026-10-27 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:114-118` |
| 788 | 2026-11-02 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:119-123` |
| 820 | 2026-10-28 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:124-128` |
| 820 | 2026-11-03 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:129-133` |
| 1011 | 2026-11-03 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:144-148` |
| 250 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:149-153` |
| 282 | 2026-12-08 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:154-158` |
| 865 | 2026-12-13 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:179-183` |
| 1052 | 2026-12-12 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:199-203` |
| 1102 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:209-213` |
| 1105 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:214-218` |

### Dias comparados com delta zero

| Colab ID | Data | Competência | Rubrica | Delta | Estado | Fonte |
|---:|---|---|---|---|---|---|
| 219 | 2026-11-13 | 2026-11 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:99-103` |
| 992 | 2026-12-18 | 2026-12 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:194-198` |
| 1069 | 2026-12-08 | 2026-12 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:204-208` |

Conferência de cobertura da lista: **9 dias com diferença + 31 pendentes + 3 com delta zero = 43 dias.** `x_1_total.txt:271`

### Achados adicionais dos lotes

Há divergências mensais entre fechamento lido e gravado na passagem main que merecem conferência própria.

| Colab ID | Competência | Rubrica | Delta mensal (min) | Estado |
|---:|---|---|---:|---|
| 384 | 2026-10 | HE100/feriado | +441,6 | nao_entregue |
| 944 | 2026-10 | HE100/feriado | +422,4 | nao_entregue |
| 962 | 2026-10 | HE100/feriado | +439,8 | nao_entregue |

Fonte: `x_2_main.txt:4`. A atribuição desses minutos aos dias mistos está [nao verificado].

O ID 282, em 08/12, também apresenta divergência entre oráculo e motor gravados de **158,9319 min de HE100 e 120 min de HE50**, embora sua contraprova permaneça pendente. `x_2_main.txt:20`, `x_3_lotes_i3.txt:32`.

### Conferência da entrega

**Confirmado nos anexos:** todos os 43 dias e os 34 pares colaborador/competência apresentam `entregue=false`, `exportacao_id=null` e estado `nao_entregue`. `x_1_total.txt:219-252`, `x_2_main.txt:4,12,20`

O juiz de entrega verifica a existência de exportação vigente por empresa e competência. Exportações históricas revogadas e pagamentos efetivamente realizados permanecem [nao verificado]. `app/folha/export.py:668-686,700-706`

## 3. O corte x_4 é contrariado?

| Critério | Resultado |
|---|---|
| Diferença em competência entregue | Zero casos identificados. `x_1_total.txt:219-252` |
| 10 ou mais colaboradores com diferença pela contraprova | Cinco identificados, com nove dias afetados. `x_1_total.txt:94-218` |
| Impacto financeiro dos 31 dias restantes | [nao verificado] |
| Dinheiro efetivamente pago incorretamente | [nao verificado] |

A ENTRADA-DE-OBRA, item 2, encaminha ao DP os casos abaixo de dez colaboradores e sem dinheiro errado já exportado. `CLAUDE.md:233-238`

**Nenhum número da contraprova disponível contraria o encerramento determinado pelo x_4.** A ressalva é que a medida incompleta impede certificar o impacto integral abaixo do limite de dez colaboradores. `x_1_total.txt:271`, `x_4_confere_encerra2.md:63,85`

O encaminhamento sustentado pelos dados é manter o encerramento sem pouso, encaminhar as diferenças medidas ao DP e registrar os 31 dias pendentes. `x_4_confere_encerra2.md:63,77-85` [nao verificado]

## 20/12 20:26 · sessao 164d5e63809f · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 2, fila 5 | proximo: fechar a corrida de entrega ao DP e preservar o diagnóstico nominal durante o encaminhamento | onde: app/pautas/services.py:223

## 1. Bloqueios

### B1 — Entrega perdida silenciosamente quando o DP fecha a pauta

A cura da D9 funciona em execução sequencial. A concorrência entre a fábrica e o DP ainda permite perder a entrega obrigatória. `app/chamados/services/fabrica_da_celula.py:409-419`

Contraexemplo pela porta real:

1. Existe uma pauta cadastral viva, sem prazo, para um colaborador com batida posterior ao desligamento. A fábrica trava o colaborador e seleciona essa pauta. `app/chamados/services/fabrica_da_celula.py:397,409-412`
2. O DP marca a pauta antiga como feita. O endpoint chama `marcar_feita`, que atualiza a pauta sem adquirir a trava do colaborador. `app/pautas/views.py:101-104`, `app/pautas/services.py:270-290`
3. O `UPDATE` condicionado da complementação afeta zero linhas. A função termina normalmente, sem trilha da ocorrência posterior e sem comunicar o resultado à fábrica. `app/pautas/services.py:216-227`
4. A fábrica retorna `False`. O comando termina normalmente, tendo inclusive gravado o snapshot nominal. `app/chamados/services/fabrica_da_celula.py:414-416`, `app/escala/management/commands/lavrar_previsto_cego.py:49-57,80-83`
5. Nas lavras seguintes, a pauta antiga fechada continua impedindo nova entrega para aquele dia, pois o juiz considera suficiente um fechamento ocorrido em data igual ou posterior à ocorrência. `app/chamados/services/fabrica_da_celula.py:345-364`

**O que o DP vê:** a C14 permanece na lista Cadastro x Realidade, enquanto a aba de pautas pendentes e o chip do colaborador deixam de apresentar a pauta fechada. Consultando as feitas, o DP encontra o texto antigo, ainda sem prazo. `app/escala/services/cadastro_realidade.py:1365-1377`, `app/pautas/services.py:349-376`, `app/pautas/views.py:37-43`

A ordem inversa também merece correção. O DP pode fechar pelo identificador uma pauta cujo conteúdo acabou de ser complementado, usando uma tela que apresentava o conteúdo anterior. A porta de fechamento não verifica a versão do texto recebido. `app/pautas/views.py:101-104`, `app/pautas/services.py:278-290`

**Bloqueia por perda da entrega do fato posterior com prazo.** A execução efetiva dessa concorrência está [nao verificado].

### B2 — O diagnóstico nominal pode ser trocado por informação falsa no encaminhamento

A lavra identifica o fato posterior e grava `data_desligamento` no item nominal. O encaminhamento utiliza outra leitura do colaborador e descarta essa informação ao chamar a fábrica. `app/escala/services/previsto_cego.py:161-170`, `app/escala/management/commands/lavrar_previsto_cego.py:70-83`

Contraexemplo:

- A lavra encontra uma batida posterior ao desligamento em dia coberto por vínculo.
- Entre a medida nominal e o encaminhamento, o colaborador é reativado pela porta existente.
- A fábrica recebe o colaborador reativado, calcula `posterior=False` e grava a mensagem que afirma ausência de vínculo, embora o vínculo cubra o dia.

A reativação efetivamente limpa a data de demissão e restaura a situação ativa. A fábrica escolhe o texto exclusivamente pelo objeto recebido. `app/colaboradores/services/desligamento.py:315-327`, `app/chamados/services/fabrica_da_celula.py:398-419`

Existe ainda uma janela entre o `in_bulk` do comando e a aquisição da trava. O objeto utilizado pela fábrica não é relido depois da trava, embora o contrato da trava preveja essa releitura quando necessária. `app/escala/management/commands/lavrar_previsto_cego.py:70`, `app/chamados/models.py:3249`, `app/chamados/services/fabrica_da_celula.py:397-398`

**Bloqueia por possibilidade de gravar diagnóstico falso na pauta.** A ocorrência em produção está [nao verificado].

## 2. Reexame dos cinco bloqueios da c16

| Bloqueio original | Parecer |
|---|---|
| B1 — Texto falso | Curado no contraexemplo estável. Pauta, assinatura e agrupador utilizam `texto_c14`. T10 verifica inclusive o HTML e a convivência dos dois rótulos. Persiste a inconsistência concorrente descrita acima. `app/escala/services/previsto_cego.py:64-70`, `app/chamados/services/fabrica_da_celula.py:310-319,403-406`, `app/escala/tests/test_o143_batida_sem_vinculo.py:320-343` |
| B2 — Pauta viva sem prazo | Curado sequencialmente, com preservação do identificador. Persiste a perda silenciosa descrita no primeiro bloqueio. `app/pautas/services.py:223-227`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365` |
| B3 — C14 promovida sobrevive à retração | Curado na origem. A permanência agora exige batida atribuída ao dia, inclusive para a assinatura originalmente ordinária. T12 cobre a transição e o controle ativo. `app/escala/services/cadastro_realidade.py:1365-1379`, `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380` |
| B4 — Horizonte temporal diferente | Curado para a alimentação do fato posterior. T13 verifica a medida, a lista e o carregador unitário. `app/ponto/supra_juiz.py:233-235`, `app/escala/services/cadastro_realidade.py:1355`, `app/escala/tests/test_o143_batida_sem_vinculo.py:383-407` |
| B5 — Consulta cadastral individual na C14 | Curado no ramo da C14. A lista carrega por empresa, reutiliza o histórico e entrega as marcas ao juiz. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:198-203` |

Os cinco contraexemplos sequenciais possuem selos correspondentes. A execução independente desses testes nesta verificação está [nao verificado]. [nao verificado]

## 3. D9 e a porta canônica da c18

### Escrita, trilha e contador

`complementar_pauta_sem_prazo` está no módulo proprietário da escrita. Usa `_trilha` e `lavrar`, os mesmos mecanismos utilizados por `escrever` e, indiretamente, por `responder`. A alteração da pauta, sua trilha e a relavra estão dentro de `transaction.atomic`. `app/pautas/services.py:203-238,422-426`

Em caso de sucesso, preserva:

- PK, âncora, autoria, destinatário, data de criação e estado de leitura, pois atualiza somente texto e prazo. `app/pautas/services.py:223-224`
- Reconhecimento da pauta pelo seletor e pelo contador cadastral, pois o novo formato integra a expressão regular da família. `app/chamados/services/fabrica_da_celula.py:329-342,367-379`
- Contador departamental, recalculado pela própria porta `lavrar`. `app/pautas/services.py:227,397-412`

Uma pauta anteriormente lida continua lida após a complementação. Seu texto e prazo novos aparecem na consulta, mas ela não volta a contribuir para o número de não lidas. `app/pautas/services.py:223,409`, `app/pautas/views.py:37-43`

### Ordem das travas

| Caminho | Ordem observada |
|---|---|
| Fábrica O50/O143 | Colaborador → seleção da pauta → `UPDATE` ou criação → contador. `app/chamados/services/fabrica_da_celula.py:396-419`, `app/pautas/services.py:223-227` |
| DP marca feita ou lida | Atualização da pauta → contador. `app/pautas/services.py:242-257,271-290` |
| Sistema marca feita ou autor cancela | Atualização da pauta → contador. `app/pautas/services.py:294-336` |
| Escrita manual e resposta | Criação de pauta → contador. A resposta cria uma filha. `app/pautas/views.py:72-88,109-115`, `app/pautas/services.py:203-238` |
| Agrupador E4B | Contador DP → travas das âncoras de competência → criação. `app/chamados/services/fecho_runtime.py:105-110,130-142` |

**Duas fábricas para o mesmo colaborador ficam serializadas.** A trava efetiva da linha existe em `trava_na_ordem`, e ambas consultam o juiz somente depois dela. O `select_for_update` adicional sobre Pauta era dispensável para essa exclusão mútua específica. `app/chamados/models.py:3241-3249,3301-3306`, `app/chamados/services/fabrica_da_celula.py:396-419`

A garantia é da fábrica cooperante. A criação manual aceita texto e âncora próprios, e o modelo possui índice de âncora, sem restrição de unicidade para essa família de pautas. `app/pautas/views.py:72-82`, `app/pautas/models.py:113-133`

### Selo da fábrica

A mordida original sobre trava, juiz, escrita e bloco atômico foi preservada. A c18 ainda passou a rejeitar qualquer chamada a `save` dentro da fábrica. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:205-250`

O novo ramo, entretanto, admite uma chamada a `complementar_pauta_sem_prazo` em qualquer descendente AST do `if posterior`. Uma chamada enterrada em `if False`, ou uma seleção que perdeu o filtro da âncora, pode satisfazer o selo estrutural. T11 protege o comportamento sequencial, com apenas um colaborador neste cenário. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:214-226`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365`

Essa lacuna fica na fila.

## 4. D10/D11 e alcance dos consumidores

### C14

| Fotografia atual | Resultado |
|---|---|
| Desligado, batida atribuída ao dia posterior | Permanece, inclusive com vínculo. |
| Desligado, batida retratada, futura ou atribuída a outro dia | Sai. |
| Ativo, assinatura ordinária, batida atual, sem vínculo | Permanece ordinária. |
| Ativo, assinatura ordinária, batida retirada ou vínculo corrigido | Sai. |
| Reativado, assinatura originalmente posterior | Sai. |

`app/escala/services/cadastro_realidade.py:1365-1379`, `app/ponto/supra_juiz.py:229-243`

A mudança para quem não está desligado é a revalidação da existência da batida na C14 ordinária, prevista pela D10 e comprovada pelo controle de T12. Os insumos ordinários do juiz conservam seus critérios. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380`, `app/ponto/supra_juiz.py:244-253`, `app/ponto/management/commands/e6_oraculo.py:102-115`

### Horizonte

O limite chega aos dois carregadores do fato posterior e à consulta histórica que filtra `timestamp__lte=ate`. `app/ponto/management/commands/e6_oraculo.py:199`, `app/ponto/supra_juiz.py:234-235`, `app/escala/services/cadastro_realidade.py:1355`, `app/ponto/turnos.py:3158-3160`

O oráculo de minutos e a consulta de turnos continuam com suas janelas próprias. Portanto, a correção demonstrada refere-se ao insumo `data_desligamento_com_batida`. A correção temporal de todos os demais insumos do juiz está [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:154-173,204-213`

### Consumidores do censo

| Consumidor | Efeito verificado |
|---|---|
| Teto/C9 | Pode alterar o dono publicado para o par separado. Grava resultado diagnóstico em `MetricaSnapshot`. `app/ponto/services/teto_na_lista.py:68-86,110-116` |
| CXR/C12 | Pode alterar o dono do item publicado pelo motor. Grava resultado diagnóstico em `MetricaSnapshot`. `app/ponto/services/cxr_na_lista.py:79-103,142-148` |
| Censo de fase | Pode alterar o dono dos dias lavrados para C10. A composição do dono ocorre depois da eventual chamada de cura. `app/ponto/management/commands/censo_fase_12x36.py:268-302` |
| Férias com batida | Pode alterar a coluna de dono no relatório emitido pelo comando. `app/ferias/management/commands/listar_ferias_com_batida.py:41-70` |
| C5 e C11 | Recebem o horizonte. Seus universos excluem desligados. `app/escala/services/cadastro_realidade.py:169-175,202,233-243,538-541,573-593` |
| Retenção | Continua perguntando ao juiz exclusivamente pelo defeito de folga. `app/folha/portas_retencao.py:375-388` |

Os quatro primeiros podem mudar no sentido correto quanto à presença do fato posterior. O dono final ainda depende dos demais insumos. Quantos efetivamente mudariam na frota está [nao verificado].

### Dinheiro, retenção e exportações

O caminho direto da lavra O143 grava snapshot e pauta. T5 compara integralmente o fechamento mensal, a exportação Domínio e as células antes e depois da lavra. `app/escala/management/commands/lavrar_previsto_cego.py:45-53,80-83`, `app/escala/tests/test_o143_batida_sem_vinculo.py:440-459`

Há alteração possível no conteúdo do PDF diagnóstico e do CSV do E6, que consomem o rótulo, detalhe ou dono. `app/escala/services/cadastro_realidade.py:1493-1496`, `app/ponto/management/commands/e6_oraculo.py:396-399,460-469`

Alteração monetária, retenção incorreta ou alteração do TXT entregue em produção [nao verificado].

## 5. D12/T14 — consultas

A alimentação da C14 deixou de consultar o cadastro individualmente por dia. O carregamento de colaboradores ocorre em lote, seguido de uma `CargaDaJanela` por empresa. As consultas ao histórico são reutilizadas para os colaboradores da carga. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/turnos.py:3304-3351`

O caminho rápido do juiz evita consultar folga, turnos, oráculo e fase quando já possui o fato posterior atribuído. `app/ponto/supra_juiz.py:238-243`, `app/ponto/management/commands/e6_oraculo.py:198-203`

**T14 mede a lista inteira do cenário**, com:

- Duas pessoas e um dia cada, totalizando duas ocorrências.
- Duas pessoas e três dias cada, totalizando seis ocorrências.
- Três pessoas e três dias cada, totalizando nove ocorrências.

As duas expansões exigem exatamente a quantidade inicial de consultas e verificam o dono publicado. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

É um selo de crescimento dentro de uma empresa, com vínculos 6x1 e células preparadas. O helper chama `lista()` com a leitura da lavra do esmeril substituída. `app/escala/tests/test_o143_batida_sem_vinculo.py:93-95,410-424`

Fora desse ramo, há consultas residuais por vínculo/mês e consulta de existência de batida solta por dia. Constância de consultas para uma composição heterogênea da frota permanece [nao verificado]. `app/ponto/supra_juiz.py:249-251`, `app/escala/models.py:1388-1397`, `app/ponto/management/commands/e6_oraculo.py:204-206,225-230`

## 6. Adequação dos selos e mutantes

A seção 5 referida na pergunta está no relato da c17, x_9, fornecido no texto. As três adequações são estas:

| Selo | Parecer |
|---|---|
| Fábrica | Preserva a ordem e as contraprovas antigas. O ramo adicional tem a lacuna estrutural descrita na seção 3. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-250,322-384` |
| O66 | Preserva as asserções de furo, retração e classe T4.2. O dublê representa as marcas do fixture às 08h e passa a respeitar o horizonte. `app/chamados/tests/test_o66_classe_c_memoria.py:110-113,132-135,283-308` |
| Teto | Preserva a falha provocada na segunda consulta, a exigência de saída com erro e a ausência de item parcial. Encaminha `agora` à implementação original. `app/ponto/tests/test_col129_teto_vira_lista.py:126-137` |

A testemunha da C14 preserva a pergunta pelo colaborador e dia, agora pelo carregador em lote. `app/escala/tests/test_o143_batida_sem_vinculo.py:896-918`

Na c18, o E4 mantém a exigência de uma única escrita e acrescenta a recusa explícita da complementação ordinária. O dublê do beco confere `agora == AGORA` e conserva as asserções originais. `app/chamados/tests/test_e4_c20.py:81-109`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:112-119,234-241`

### Os oito mutantes da c17

O exame estático aponta estas mordidas:

| Mutante | Asserção material esperada |
|---|---|
| M10a | Texto verdadeiro da pauta. `app/escala/tests/test_o143_batida_sem_vinculo.py:328-329` |
| M10b | Rótulo correto do agrupador e HTML. `app/escala/tests/test_o143_batida_sem_vinculo.py:330-343` |
| M11 | Prazo preenchido na pauta existente. Também pode morrer pelo selo estrutural que exige `posterior`. `app/escala/tests/test_o143_batida_sem_vinculo.py:358`, `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:224-226` |
| M11-prazo | Prazo persistido. O patch da c17 precisa acompanhar a transferência da escrita para o serviço na c18. `app/escala/tests/test_o143_batida_sem_vinculo.py:358`, `app/pautas/services.py:223-227` |
| M12 | Retirada das duas C14 após retração. `app/escala/tests/test_o143_batida_sem_vinculo.py:377-380` |
| M13-lote | A futura não sustenta C14. `app/escala/tests/test_o143_batida_sem_vinculo.py:401-402` |
| M13-unitário | Ausência do insumo posterior na chamada ao juiz. `app/escala/tests/test_o143_batida_sem_vinculo.py:404-407` |
| M14 | Crescimento das consultas. Também pode morrer pela testemunha que exige a carga em lote. `app/escala/tests/test_o143_batida_sem_vinculo.py:426-438,913-915` |

**O placar fornecido tem somente M15 e M16.** Registra uma falha no censo dos escritores e uma na catraca de travas, respectivamente. Também registra controle de 401 testes verdes e RED com três resultados vermelhos. `x_5_placar.txt:1-4` [nao verificado]

A morte efetiva dos oito mutantes da c17, a asserção que matou cada um e a certificação RED de T10–T14 sobre c16 estão [nao verificado].

A volta integral fornecida registra **21.094 testes, zero vermelhos e Ruff zero**, para o hash solicitado. `x_6_volta.txt:1` [nao verificado]

## 7. Fila

1. **Pauta residual após correção do fato.** A C14 sai quando a batida é retratada ou a demissão desfeita. Pauta anterior pode permanecer viva porque a lavra vazia não atua sobre ela. `app/escala/services/cadastro_realidade.py:1378-1379`, `app/escala/management/commands/lavrar_previsto_cego.py:60-64`

2. **Resultado da complementação para pauta anteriormente lida.** O DP encontra o novo conteúdo, mas o evento novo não reacende a condição de não lida. A necessidade desse comportamento adicional está [nao verificado]. `app/pautas/services.py:223-227,409`

3. **Apertar o selo do ramo de complementação.** Cobrir seleção da mesma âncora, execução efetiva da chamada e preservação da pauta de outro colaborador. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:214-226`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365`

4. **Alcance do custo fora do cenário T14.** O carregador unitário ainda consulta o colaborador e pode carregar histórico individualmente. Medir consumidores unitários e composição mista da lista permanece [nao verificado]. `app/ponto/supra_juiz.py:205-212,231-235`, `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

5. **Certificação dos oito mutantes da c17.** O anexo atual só permite conferir o resultado informado de M15 e M16. `x_5_placar.txt:3-4`

## Parecer final

As voltas 17 e 18 corrigiram os contraexemplos sequenciais B1–B5 e restabeleceram o escritor único da Pauta. Ainda há dois bloqueios de integridade na entrega ao DP, ambos identificados pela composição das portas reais. `app/chamados/services/fabrica_da_celula.py:397-419`, `app/pautas/services.py:223-227`, `app/escala/management/commands/lavrar_previsto_cego.py:70-83`

A ocorrência desses quadros em produção está [nao verificado].

Verificação exclusivamente por leitura, sem subagentes, sem execução de testes e sem criação, edição ou remoção de arquivos. Duas janelas de leitura ultrapassaram o limite aproximado solicitado sem justificativa prévia. `app/pautas/services.py:294-433`, `app/ponto/management/commands/e6_oraculo.py:101-232`

## 20/12 20:24 · sessao 7ea26ee9ed80 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: vermelho | proximo: validar o formato histórico das 381 recusas | onde: app/ponto/services/veredito_celula.py:535

## 1. JSON integral

Transcrição da execução fornecida no DADO RASPADO. Nova execução em produção [nao verificado].

```json
{"auditorias_invalidas_quantidade":381,"auditorias_lidas":665318,"auditorias_por_escritor":{"candidato_resolver":381,"lavra_status":58318,"lavra_veredito":605919,"nao_identificado":0,"resolver":700},"auditorias_por_motivo":{"a":381,"b":0,"c":0,"d":0,"e":0},"avisos_internos_por_etapa":{"auditoria_de_outra_porta":664237},"cobertura_colabs_por_etapa":{"D1":1016},"colabs_com_erro":0,"competencias":{"2026-10":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":65,"dias_em_exportada_hoje":0,"dias_fato":207,"dias_referencia":207,"registros":311,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}},"2026-11":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":28,"dias_em_exportada_hoje":0,"dias_fato":135,"dias_referencia":135,"registros":203,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":31496,"colabs_existentes":1016}},"2026-12":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":5,"dias_em_exportada_hoje":0,"dias_fato":13,"dias_referencia":13,"registros":16,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}}},"completa":0,"data_consulta":"2026-12-20","desfechos_por_escritor":{"candidato_resolver":{"a":381},"lavra_status":{"outra_porta":58318},"lavra_veredito":{"outra_porta":605919},"nao_identificado":{},"resolver":{"aceita_D1":530,"fora_competencia":170}},"erros_por_etapa":{"auditoria":381},"erros_quantidade":381,"excluidas_lavra_identificada":664237,"ignoradas_x1_sem_acoes":664237,"interrupcao":0,"pk_por_motivo":{"a":[18701,22186,22189],"b":[],"c":[],"d":[],"e":[],"sem_assinatura":[]},"segundos":4.88,"sem_assinatura_identificada":0,"sem_competencia_forte_nas_tres_coortes":{},"universo_colabs":1016,"varredura_auditoria_completa":1}
```

## 2. Completude

**`completa=0`**, conforme JSON fornecido.

| Indicador | Resultado |
|---|---:|
| Varredura completa | 1 |
| Interrupção | 0 |
| Auditorias lidas | 665.318 |
| Cobertura de colaboradores D1 | 1.016/1.016 |
| Erros na etapa auditoria | 381 |
| Motivo (a) | 381 |
| Motivos (b), (c), (d), (e) | 0 cada |
| Tempo | 4,88 s |

Fonte dos números: DADO RASPADO fornecido. Reprodução independente [nao verificado].

As 381 recusas correspondem a candidatos a atos do Resolver cuja descrição falhou na expressão regular do formato atual. `app/ponto/services/veredito_celula.py:534-536`.

## 3. Classificação das recusas

| Classificação | Quantidade | Evidência |
|---|---:|---|
| Exclusão legítima — lavra de status | 58.318 | `app/ponto/portas/celula.py:1719-1723` |
| Exclusão legítima — lavra de veredito | 605.919 | `app/ponto/portas/celula.py:1734-1738` |
| Colaborador fora do universo (b) | 0 | JSON fornecido |
| Fora das competências pesquisadas | 170 | `app/ponto/janelas.py:36-45` |
| Candidato a defeito do filtro (a) | 381 | `app/ponto/services/veredito_celula.py:534-536` |

Quantidades extraídas do dado fornecido. Reprodução independente [nao verificado].

- **Exclusões legítimas de outra porta: 664.237.** A lavra e a auditoria do Resolver podem representar o mesmo ato. `app/ponto/services/veredito_celula.py:119-120`.
- **Das 381 recusas, nenhuma foi identificada como exclusão legítima.** Todas são candidatas a defeito do filtro. PKs de amostra fornecidas: **18701, 22186, 22189**.
- Confirmação de que as 381 pertencem a um formato histórico legítimo do Resolver: [nao verificado].

## 4. D1 e escopo da jan4

| Competência | Colabs | Dias auditados | Atos auditados | Parciais |
|---|---:|---:|---:|---:|
| 10/2026 | 65 | 207 | 311 | 0 |
| 11/2026 | 28 | 135 | 203 | 0 |
| 12/2026 | 5 | 13 | 16 | 0 |
| **Total** | | **355** | **530** | **0** |

Fonte dos números: DADO RASPADO fornecido. Reprodução independente [nao verificado].

**D1 medido sai do escopo da jan4 pelo critério de zero parciais nas três competências.**

A exclusão definitiva de D1 permanece [nao verificado], pois as 381 recusas ainda podem conter atos parciais pertencentes às competências pesquisadas.

## 20/12 20:07 · sessao 22237258d3dd · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED, mutante e volta | onde: app/folha/retrato_folha.py:1158

### Cura

- **D1:** a gaveta publica `Colab · não sei agora (autoridade sem resposta)` quando o C19 informa desconhecimento. Mapeamento único do envelope vigente. `app/folha/retrato_folha.py:1155-1162`.
- **D2:** RED escrito com foto canônica mista, perda das lâmpadas, falha da autoridade do calendário e abertura pela URL real. Exige o rótulo no resumo e no HTML, a ausência da negativa certa e a integridade da foto. `app/folha/tests/test_dono_cadastral_do_dia.py:519-543`.

### D3 — Mutante

Remover o tratamento de `nao_sei`, fazendo o desconhecimento cair em `sem_acao_exigivel`. Falha esperada na asserção do rótulo em `app/folha/tests/test_dono_cadastral_do_dia.py:539`.

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1155,8 +1155,6 @@
                     porta = porta_da_tarefa(carga.tarefa(colab, data))
                     if porta and porta['rota'] == 'porta_app':
                         rotulo = 'Responder no app'
-                    elif porta and porta['nao_sei']:
-                        rotulo = 'não sei agora (autoridade sem resposta)'
                     else:
                         rotulo = ROTULOS_DO_BOTAO_DA_DATA['sem_acao_exigivel']
                     dias[data.isoformat()]['rotulo'] = rotulo
```

### D4 — Fila

- Duplicação de carga C19 na gaveta. `app/folha/retrato_folha.py:1120,1153`, `app/folha/portas_retencao.py:298`.
- Divergência da contagem de donos no recorte temporal. `app/folha/retrato_folha.py:622-629,1492-1498`.

### Prova

Sintaxe Python aprovada por compilação em memória dos dois arquivos alterados. RED, morte do mutante e suíte [nao verificado]. [nao verificado]

## 20/12 20:05 · sessao fdfd3541c5fc · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: executar aud.py e classificar as 381 recusas | onde: app/ponto/services/veredito_celula.py:534

## 1. Censo dos escritores

**Dois módulos escritores, três sítios de emissão** encontrados no código de produção da cópia.

| Sítio | `descricao` | `valor_depois` |
|---|---|---|
| `app/ponto/services/veredito_celula.py:534-536` | `veredito %s do colab #%s em %s: %s` | `{'veredito': veredito, 'acoes': acoes, 'erros': erros}` |
| `app/ponto/portas/celula.py:1719-1723` | `status do dia %s -> %s (veredito %s via %s)` | `{'veredito': v, 'via': via, 'protestos': protestos, 'status_dia': _alvo[0]}` |
| `app/ponto/portas/celula.py:1734-1738` | `veredito %s -> %s via %s` | `{'veredito': v, 'via': via, 'protestos': list(cel.protestos or []), 'status_dia': cel.status_dia}` |

Os três sítios desembocam no escritor físico `core.observ.evento`, que persiste integralmente a descrição e o JSON recebidos. `app/core/auditoria.py:17-20`, `app/core/observ.py:140-152`.

A constante `ACAO_TRILHA` é usada para leitura em `app/ponto/services/veredito_celula.py:75,116`. A constante `TOQUE_RESOLVER_DIA` também é usada para leitura em `app/chamados/juizes.py:1230,1476`.

O próprio leitor do dia decidido reconhece que a lavra e o log do Resolver podem descrever o mesmo ato. Contar ambos duplicaria atos de D1. `app/ponto/services/veredito_celula.py:119-120`.

Escritores históricos que já desapareceram da cópia [nao verificado].

## 2. Diagnóstico das recusas

| Escritor | Resultado esperado na x_1 | Decisão |
|---|---|---|
| Resolver | Passa pela expressão regular e pelo teste das listas | Incluir em D1. `app/ponto/services/veredito_celula.py:534-536` |
| Lavra de status | Expressão regular falha, chave `acoes` ausente, segue pelo `continue` | Exclusão legítima. `app/ponto/portas/celula.py:1719-1723` |
| Lavra de veredito | Expressão regular falha, chave `acoes` ausente, segue pelo `continue` | Exclusão legítima. `app/ponto/portas/celula.py:1734-1738` |

**Nenhum dos três formatos atuais explica diretamente as 381 recusas.** `x_1_sonda_2012b.py:318-362`, `app/ponto/services/veredito_celula.py:534-536`, `app/ponto/portas/celula.py:1719-1738`.

| Motivo | Interpretação |
|---|---|
| (a) | Candidato a ato do Resolver com descrição incompatível. Defeito do filtro se confirmada a legitimidade do formato histórico. |
| (b) | Colaborador ausente do universo atual. Exclusão coerente com `cortes`, com impacto histórico pendente de identificação. |
| (c) | Estrutura incompatível com as duas listas que o Resolver grava. |
| (d) | Data reconhecida pela expressão regular, porém inválida no calendário. |
| (e) | Exceção inesperada durante a classificação. |

Fonte da classificação e da ordem das recusas: `x_1_sonda_2012b.py:318-362`.

O laudo informa 381 erros sem atribuição a colaborador. Isso é compatível com falhas anteriores à atribuição de `cid`, inclusive (a). A distribuição verdadeira entre os cinco motivos permanece [nao verificado]. `x_2_laudo_2012b.md:5-9`, `x_1_sonda_2012b.py:318-362`.

## 3. Sonda `aud.py`

Preserva a ordem de classificação da x_1 para permitir comparar os 381 erros. Reconhece as duas assinaturas de lavra e contabiliza separadamente registros sem assinatura identificável que a x_1 ignoraria. Mantém D1 restrito aos atos com identidade, data e listas reconhecidas. `x_1_sonda_2012b.py:318-362`, `app/ponto/portas/celula.py:1719-1738`, `app/ponto/services/veredito_celula.py:534-536`.

Sonda proposta, execução [nao verificado].

```python
import datetime as dt
import hashlib
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.medida_turno_do_par import censo
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    dia_do_fato,
    pergunta_respondida,
    pergunta_viva,
)
from chamados.models import (
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.reconciliador import turnos_abertos_de
from chamados.services import materializacao
from chamados.services.disputa_emissao import (
    chamado_orfao_e_regularizavel,
)

from ponto import janelas
from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
from ponto.propositor import dia_posicional_completo
from ponto.services.simular_dia import grade_dia, dia_perfeito
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import dia_do_turno_da_batida


ANO = 2026
MESES = (10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
UM_DIA = dt.timedelta(days=1)
PRAZO = 420
MAX_IDS_ERRO = 3000

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()

# app/ponto/services/veredito_celula.py:534-536
RE_AUDITORIA = re.compile(
    r"^veredito \S+ do colab #(\d+) em "
    r"(\d{4}-\d{2}-\d{2}):"
)

# app/ponto/portas/celula.py:1719-1723
RE_LAVRA_STATUS = re.compile(
    r"^status do dia .* -> .* "
    r"\(veredito .* via (admin|cartorio)\)$"
)

# app/ponto/portas/celula.py:1734-1738
RE_LAVRA_VEREDITO = re.compile(
    r"^veredito .* -> .* via (admin|cartorio)$"
)

MOTIVOS = ("a", "b", "c", "d", "e")
ESCRITORES = (
    "resolver",
    "lavra_status",
    "lavra_veredito",
    "candidato_resolver",
    "nao_identificado",
)

CHAVES = (
    "D1_atos_auditados",
    "D1_parcial",
)


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


motivos = Counter({m: 0 for m in MOTIVOS})
escritores = Counter({e: 0 for e in ESCRITORES})
desfechos = defaultdict(Counter)
amostras = {
    m: [] for m in (*MOTIVOS, "sem_assinatura")
}

erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
contexto = [0, "inicio"]

cortes = {}
periodos = {}
fechamentos = {}
universo = defaultdict(Counter)
minutos = {}

total_colabs = 0
fim_auditoria = False
fim_normal = False
interrupcao = 0


def nova_metrica():
    return {
        "colabs": set(),
        "dias_fato": set(),
        "registros": set(),
    }


metricas = defaultdict(nova_metrica)


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1

    if len(erros_colab) + sum(motivos.values()) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()

    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


# Mesma funcao de competencia da x_1.
# app/ponto/janelas.py:36-45
def competencia(cid, dia):
    if dia is None:
        return None

    fim = janelas.periodo_apuracao_atual(
        dia, cortes[cid]
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month
    return None


def carregar_universo():
    global total_colabs, fechamentos

    cols = list(
        Colaborador.objects
        .select_related("empresa", "usuario")
        .order_by("pk")
    )
    total_colabs = len(cols)

    # Mesmo universo de colaboradores e cortes da x_1.
    # app/ponto/janelas.py:22-60
    for c in cols:
        cid = c.pk
        corte = janelas.corte_da_empresa(c.empresa)
        cortes[cid] = corte

        periodos[cid] = {
            mes: janelas.periodo_apuracao(mes, ANO, corte)
            for mes in MESES
        }

        for mes, (ini, fim) in periodos[cid].items():
            universo[mes]["colabs_existentes"] += 1
            universo[mes]["colab_dias_calendario"] += (
                fim - ini
            ).days + 1

    fechamentos = {
        (cid, ano, mes): status
        for cid, ano, mes, status in (
            FechamentoMensal.objects.filter(
                Q(ano=ANO, mes__in=MESES)
                | Q(ano=ANO + 1, mes=1)
            ).values_list(
                "colaborador_id", "ano", "mes", "status"
            )
        )
    }

    for (cid, ano, mes), status in fechamentos.items():
        if ano == ANO and mes in MESES and status == "exportado":
            universo[mes]["colabs_com_exportada_hoje"] += 1

    return {c.pk: c for c in cols}


def identificar_escritor(match, descricao, depois):
    if match is not None:
        return "resolver"

    if not isinstance(depois, dict):
        return "nao_identificado"

    if "acoes" in depois:
        return "candidato_resolver"

    # Assinaturas da lavra.
    # app/ponto/portas/celula.py:1719-1738
    if (
        "veredito" not in depois
        or not isinstance(depois.get("protestos"), list)
    ):
        return "nao_identificado"

    via = depois.get("via")
    if via not in ("admin", "cartorio"):
        return "nao_identificado"

    for escritor, expressao in (
        ("lavra_status", RE_LAVRA_STATUS),
        ("lavra_veredito", RE_LAVRA_VEREDITO),
    ):
        m = expressao.fullmatch(descricao or "")
        if m is not None and m.group(1) == via:
            return escritor

    return "nao_identificado"


def registrar(mes, chave, cid, dia, pk):
    m = metricas[(mes, chave)]
    m["colabs"].add(cid)
    m["dias_fato"].add((cid, dia))
    m["registros"].add(pk)


def classificar_auditoria(pk, descricao, depois):
    cid = 0
    escritor = "nao_identificado"

    try:
        # Preserva a ordem das recusas da x_1:318-362.
        match = RE_AUDITORIA.match(descricao or "")
        escritor = identificar_escritor(match, descricao, depois)

        if match is None:
            if isinstance(depois, dict) and "acoes" in depois:
                return escritor, "a", cid

            if escritor in ("lavra_status", "lavra_veredito"):
                return escritor, "outra_porta", cid

            return escritor, "sem_assinatura", cid

        cid = int(match.group(1))

        try:
            dia = dt.date.fromisoformat(match.group(2))
        except ValueError:
            return escritor, "d", cid

        if cid not in cortes:
            return escritor, "b", cid

        mes = competencia(cid, dia)
        if mes is None:
            return escritor, "fora_competencia", cid

        if (
            not isinstance(depois, dict)
            or not isinstance(depois.get("acoes"), list)
            or not isinstance(depois.get("erros"), list)
        ):
            return escritor, "c", cid

        # app/ponto/services/veredito_celula.py:487-536
        parcial = bool(depois["acoes"] and depois["erros"])

        registrar(mes, "D1_atos_auditados", cid, dia, pk)

        if parcial:
            registrar(mes, "D1_parcial", cid, dia, pk)

        return escritor, "aceita_D1", cid

    except Exception:
        # O chamador contabiliza toda excecao como motivo (e).
        return escritor, "e", cid


def guardar_amostra(motivo, pk):
    if len(amostras[motivo]) < 3:
        amostras[motivo].append(pk)


def carregar_auditorias():
    global fim_auditoria

    # Sem corte por criado_em, conforme x_1:318-362.
    qs = LogAuditoria.objects.filter(
        acao="veredito_celula",
        modelo="CelulaDia",
    ).order_by("pk").values_list(
        "pk", "descricao", "valor_depois"
    )

    for pk, descricao, depois in qs.iterator(chunk_size=500):
        contexto[:] = [0, "auditoria"]

        escritor, motivo, cid = classificar_auditoria(
            pk, descricao, depois
        )

        escritores[escritor] += 1
        desfechos[escritor][motivo] += 1

        if motivo in MOTIVOS:
            motivos[motivo] += 1
            guardar_amostra(motivo, pk)
            erro(cid, "auditoria")

        elif motivo == "outra_porta":
            avisos_internos["auditoria_de_outra_porta"] += 1

        elif motivo == "sem_assinatura":
            avisos_internos["auditoria_sem_assinatura"] += 1
            guardar_amostra(motivo, pk)

    fim_auditoria = True


def medir_minutos(colaboradores):
    # Mesma medida de jornada prevista usada pela x_1.
    # app/escala/utils.py:2395
    dias = set()

    for mes in MESES:
        dias.update(
            metricas[(mes, "D1_parcial")]["dias_fato"]
        )

    for cid, dia in sorted(dias):
        contexto[:] = [cid, "minutos"]

        try:
            minutos[(cid, dia)] = minutos_previstos_do_dia(
                colaboradores[cid], dia
            )
        except Exception:
            erro(cid, "minutos")


def resumir(mes, chave):
    m = metricas.get((mes, chave), nova_metrica())
    dias = m["dias_fato"]

    r = {
        "colabs": len(m["colabs"]),
        "dias_fato": len(dias),
        "dias_referencia": len(dias),
        "registros": len(m["registros"]),
        "sem_dia_forte": 0,
        "dias_em_exportada_hoje": sum(
            fechamentos.get((cid, ANO, mes)) == "exportado"
            for cid, dia in dias
        ),
    }

    if chave == "D1_parcial":
        conhecidos = dias.intersection(minutos)

        r.update({
            "minutos_previstos_medidos": sum(
                minutos[d] for d in conhecidos
            ),
            "dias_com_minutos_medidos": len(conhecidos),
            "dias_sem_medida_minutos": len(dias - conhecidos),
        })

    return r


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                contexto[:] = [0, "ambiente"]

                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                contexto[:] = [0, "universo"]
                colaboradores = carregar_universo()

                contexto[:] = [0, "auditoria"]
                carregar_auditorias()

                contexto[:] = [0, "minutos"]
                medir_minutos(colaboradores)

                fim_normal = True

except PrazoAtingido:
    interrupcao = 1
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

except LimiteErros:
    interrupcao = 2

except Exception:
    interrupcao = 3
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)


sem_assinatura = sum(
    c["sem_assinatura"] for c in desfechos.values()
)

outra_porta = sum(
    c["outra_porta"] for c in desfechos.values()
)

saida = {
    "data_consulta": HOJE.isoformat(),
    "segundos": round(time.monotonic() - INICIO, 2),
    "completa": int(
        fim_normal
        and not erros_colab
        and sem_assinatura == 0
    ),
    "interrupcao": interrupcao,
    "universo_colabs": total_colabs,
    "varredura_auditoria_completa": int(fim_auditoria),
    "auditorias_lidas": sum(escritores.values()),
    "cobertura_colabs_por_etapa": {
        "D1": total_colabs if fim_auditoria else 0,
    },
    "erros_quantidade": sum(erros_colab.values()),
    "colabs_com_erro": sum(cid != 0 for cid in erros_colab),
    "erros_por_etapa": dict(erros_etapa),
    "avisos_internos_por_etapa": dict(avisos_internos),
    "auditorias_invalidas_quantidade": sum(motivos.values()),
    "auditorias_por_motivo": dict(motivos),
    "auditorias_por_escritor": dict(escritores),
    "desfechos_por_escritor": {
        e: dict(desfechos[e]) for e in ESCRITORES
    },
    "pk_por_motivo": amostras,
    "ignoradas_x1_sem_acoes": outra_porta + sem_assinatura,
    "excluidas_lavra_identificada": outra_porta,
    "sem_assinatura_identificada": sem_assinatura,
    "competencias": {},
    "sem_competencia_forte_nas_tres_coortes": {},
}

for mes in MESES:
    saida["competencias"][f"{ANO}-{mes:02d}"] = {
        "universo_limite_superior": dict(universo[mes]),
        "medidas": {
            chave: resumir(mes, chave)
            for chave in CHAVES
        },
        "minutos_efetivamente_corrigidos": None,
        "exportacoes_comprovadamente_erradas": None,
    }

print(json.dumps(
    saida,
    ensure_ascii=True,
    separators=(",", ":"),
    sort_keys=True,
))
```

A quantidade verdadeira de parciais em 10, 11 e 12/2026 continua [nao verificado].

## 20/12 20:05 · sessao a8a98f60cd47 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir HJ-068 na raia wt-ui | onde: app/chamados/services/fio.py:448

## (1) JÁ FAZ?

**Parcialmente.**

- **Fio somente com acionáveis: não.** O montador carrega todos os chamados do colaborador e o template percorre a lista inteira. `app/chamados/services/fio.py:464-472`, `app/templates/chamados/partials/modal_fio.html:69`
- **Histórico explícito: não.** As disputas encerradas continuam dentro dos cartões do mesmo fio. `app/templates/chamados/partials/modal_fio.html:417-457`
- **Contador: sim, na renderização completa.** Já conta pelo juiz `qs_na_fila`. Na renderização parcial, o contexto omite os contadores. `app/chamados/views.py:938-940,983-985`, `app/chamados/services/fio.py:721-742`

O juiz existente do acionável é `qs_na_fila`, que seleciona `COBRANCA` (aberto e em análise) e exclui o silêncio vigente. O contador completo já o lê. O fio ainda carrega o acervo integral, infringindo a LEI-AKITA 2. `app/chamados/services/painel.py:158-190`, `app/chamados/catalogo/motor.py:24-31`, `CLAUDE.md:14-16`

Há também uma divergência entre a pertença à fila e a partição por verbos. A própria composição das portas estabelece `qs_na_fila` como autoridade da pertença. `app/chamados/juizes.py:1813-1819,1839-1848`

## (2) QUANTO AFETA?

Consolidação das três partes de x_1 e x_2, com **997/997 colaboradores cobertos**.

| Medida | Colabs | Colab-dias | Colab-dias exportados |
|---|---:|---:|---:|
| `2.3_lista` — divergência da lista | 993 | 23.030 | 9.420 |
| `2.3_acionaveis` — acionáveis ausentes do fio | 0 | 0 | 0 |
| `2.2` — encerrados no fio | 871 | 22.304 | 9.286 |
| `2.3_parcial` — exposição potencial à perda do contador | 562 | 4.848 | 803 |
| `divergencia_juizes` | 14 | 14 | 7 |

Fonte da classificação — `app/chamados/services/fio.py:464-472`, `app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`, `app/folha/export.py:668-706`.

Como `2.3_acionaveis = 0` nas três partes, os **993 colaboradores e 23.030 colab-dias excedentes** de `2.3_lista` correspondem ao universo não acionável pelo juiz da fila. O resultado coincide com `2.1`. Medida x_1/x_2.

Dos excedentes, **40,9% dos colab-dias** pertencem a competências exportadas.

| Competência exportada | Colabs | Colab-dias |
|---|---:|---:|
| 06/2026 | 27 | 283 |
| 07/2026 | 157 | 960 |
| 08/2026 | 423 | 4.281 |
| 09/2026 | 515 | 3.896 |

Medida x_1/x_2, `2.3_lista`. O total de colaboradores distintos entre competências exportadas é [nao verificado].

**Dinheiro errado exportado: não demonstrado.** A sonda verifica a existência de TXT vigente na competência do fato. Ela não compara valores de rubricas, devido e pago. Prejuízo financeiro [nao verificado]. `app/chamados/juizes.py:177-237`, `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`

A medida também identifica 4.057 chamados excedentes sem dia do fato, cuja competência é [nao verificado]. Medida `2.3_lista`, x_1/x_2.

## (3) CABE NA ORIGEM?

**Sim. Basta corrigir a composição do leitor existente.**

Ler `qs_na_fila` uma vez, derivar dela a lista operacional, o contador e a âncora da próxima ação. Preservar o acervo em Histórico explícito. O juiz dos encerrados também existe, em `ENCERRADOS`. `app/chamados/services/painel.py:188-190`, `app/chamados/services/fio.py:683-694`, `app/chamados/catalogo/motor.py:30`

Um aviso sozinho deixaria a divergência entre lista e contador. A cura realiza a L-002. `app/docs/LEIS.md:60`

## (5)/(6) APETITE

**Estimativa de teto pequeno:** uma volta de construção e uma de verificação, quatro arquivos de produção e um de teste, estimativa [nao verificado]. [nao verificado]

**ARQUIVOS**

- `app/chamados/services/fio.py:697` — contexto comum e partição pelo juiz.
- `app/chamados/views.py:920` — renderização completa consumindo a mesma composição.
- `app/templates/chamados/partials/modal_fio.html:15,69` — contador, acionáveis e Histórico.
- `app/templates/chamados/painel_gestao.html:562-570` — preservar a abertura e navegação para cartões históricos.
- `app/chamados/tests/test_fio_contador_ativos_pela_fila.py:43-65` — ampliar o teste existente para igualdade entre lista e contador, inclusive após renderização parcial.

A navegação e o HTMX já existem no template do painel, permitindo estimar zero alterações em `static/`. `app/templates/chamados/painel_gestao.html:556-576`

Existe consulta ao Histórico e aos Arquivados no painel principal, mas ela não corrige a composição do fio lateral. `app/templates/chamados/painel_gestao.html:153-163,433-444`

O literal do corte ENTRADA-COM-APETITE-V2-2012-1905 permanece [nao verificado] na cópia.

## CONCLUSÃO — OBRA

Passou nas três condições da ENTRADA-DE-OBRA: defeito existente, 993 colaboradores afetados e cura pequena na origem do leitor. Escopo exclusivo de tela, conforme HJ-068. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:3451`

**DECIDIDO PELA LEI PARADA 3 (ENTRADA-DE-OBRA) + L-002: OBRA | contestavel**

## 20/12 20:01 · sessao e4844b22076d · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335

### D1 — Cura entregue

O segundo callback registra a trava da Empresa, necessária para B1 da m8. Sua permanência na fila permite verificar a posse da trava durante a transação (`app/folha/export.py:582-627`).

O selo agora exige exatamente dois callbacks, confere o sentinela e a identidade da Empresa, executa ambos e preserva o teto de quatro consultas (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335-342`).

### D2 — RED e mutantes

Sítios reconstruídos pelo diff da m8 e pelos testes que mataram os mutantes em x_3. Os patches individuais originais estão [nao verificado]. [nao verificado]

| Mutante | Sítio correspondente | Encostado |
|---|---|---|
| M1 | `app/ponto/portas/celula.py:280-289` — trava na regeneração composta | Não |
| M2 | `app/ponto/portas/celula.py:734-736` — edição | Não |
| M3 | `app/ponto/portas/celula.py:285-289` — regeneração autônoma | Não |
| M4 | `app/ponto/portas/celula.py:1387-1389` — reversão | Não |
| M5–M7 | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:152-199` e `app/escala/services/cadastro_realidade.py:652,1121` — cabeça, deduplicação e C11. Associação individual [nao verificado]. | Não |
| M8 | `app/holerite/management/commands/processar_lote_holerite.py:139-147` — publicação | Não |

Os sete testes T8 permanecem intactos (`app/folha/tests/test_consumidores_competencia_paga.py:607-1225`). Nova execução dos mutantes [nao verificado].

**RED esperado do selo ajustado:** na m7d, uma entrada na fila provoca falha na igualdade com dois (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335`).

**Mutante para o Code:** substituir por `pass` o registro `conn.on_commit(_TravaDaEntrega(empresa_id))` em `app/folha/export.py:618`. O selo deve falhar por ausência do segundo callback. Execução [nao verificado].

### D3 — Escopo preservado

Único arquivo alterado — `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:324-342`. K9/K10, travas e selo c30 preservados.

`ast.parse` e `git diff --check` passaram. Suite e selos [nao verificado], conforme o brief. A certificação permanece com o Code e o opus verificador. [nao verificado]

## 20/12 20:00 · sessao 17a224e4802c · O38 · construtor · origem=Code

RESUMO: verde | proximo: sessao conferir ruff e recorte M7 | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:590

**Cura:** `desfecho_final(*, p=p, recibos=recibos, irmas=irmas)` captura as três variáveis do laço. A única alteração está em `app/chamados/tests/test_validar_diz_o_desfecho.py:590`.

**Mutante M7:** voltar a julgar pelo carimbo cru e aceitar o plantio registrado sem confirmar uma batida viva (`app/chamados/services/validacao.py:1301`, `:1323`, `:1326`).

O teste preserva as verificações de `sem_plantio` após a retratação e `ja_materializada` após a trilha de encerramento, tanto para criação quanto para reaproveitamento (`app/chamados/tests/test_validar_diz_o_desfecho.py:596-610`). O anexo `x_3_placar.txt:3` registra as cinco falhas de M7. Sua edição literal está [nao verificado].

**Prova local:** sintaxe Python conferida em memória e `git diff --check` verde. Ruff, selo, suíte e mutante aguardam certificação da sessão [nao verificado]. [nao verificado]

## 20/12 19:50 · sessao 9d9950986a6a · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code roda os quatro REDs, opus confere APROVA-DIFF | onde: bin/trava_teste.sh:112

Construção entregue nos quatro arquivos autorizados. A validação verde nesta volta é de sintaxe. Selos, suite e mutantes em execução [nao verificado]. [nao verificado]

## Decisões implementadas

| Decisão | Implementação | Onde |
|---|---|---|
| D1 | Classes extraídas da lei escrita. Identificação por `CODEX_OBRA`, motivo da suite ou caminho da cópia. | `bin/trava_teste.sh:72`, `bin/trava_teste.sh:112` |
| D2 | Inscrição sob guarda, sequência de chegada, eleição por classe e sequência, publicação atômica e preservação do fd 9. | `bin/trava_teste.sh:159`, `bin/trava_teste.sh:175`, `bin/trava_teste.sh:272`, `bin/trava_teste.sh:305` |
| D3 | Exclusão de bilhetes mortos, zumbis ou com starttime divergente. | `bin/trava_teste.sh:59`, `bin/trava_teste.sh:198` |
| D4 | Prazo único, default 3600, saída 75 no vencimento e retorno do rc do comando. | `bin/trava_teste.sh:22`, `bin/trava_teste.sh:169`, `bin/trava_teste.sh:268`, `bin/trava_teste.sh:308` |
| D5 | Consulta passiva pelo inode em `/proc/locks`. Handoff exibe titular e fila por `--quem`. | `bin/trava_teste.sh:205`, `bin/trava_teste.sh:227`, `bin/handoff_sessao.sh:263` |
| D6 | Exclusão das cópias antigas pelo mesmo arquivo de trava. | `bin/trava_teste.sh:21`, `bin/trava_teste.sh:245` |
| D7 | Quatro REDs com travas isoladas. | `bin/tests/test_trava_teste.sh:100`, `bin/tests/test_handoff_sessao.sh:234` |
| D8 | Sombra conserva seu mecanismo. Selo pétreo segue para APROVA-DIFF. | `bin/handoff_sessao.sh:274`, `CLAUDE.md:297` |

## REDs e mutantes

| RED | Regra cobrada | Mutante proposto |
|---|---|---|
| Precedência | L chega primeiro, seguido de M e P. Exige P → M → L, inclusive após alteração da precedência na fixture. `bin/tests/test_trava_teste.sh:237` | Em `bin/trava_teste.sh:160`, trocar `return bilhete["classe"], bilhete["seq"]` por `return bilhete["seq"]`. |
| FIFO | Inscrições confirmadas de A, B e C. Exige A → B → C. `bin/tests/test_trava_teste.sh:257` | Em `bin/trava_teste.sh:160`, trocar `return bilhete["classe"], bilhete["seq"]` por `return bilhete["classe"], -bilhete["seq"]`. |
| Morte | Mata A com SIGKILL, cobra seu desaparecimento da fila e a execução de B. `bin/tests/test_trava_teste.sh:265` | Em `bin/trava_teste.sh:198`, trocar `if vivo(b) and b["prazo"] > agora` por `if b["prazo"] > agora`. |
| Espiada | Mantém A inscrito durante a cessão de H, intercepta tentativas de flock da VM e exige a vez de A. `bin/tests/test_handoff_sessao.sh:276` | Em `bin/handoff_sessao.sh:263`, trocar `if _vm=$(bash "$RAIZ/bin/trava_teste.sh" --quem); then` por `if _vm=$(flock -n /tmp/juliani_db_test.lock true; bash "$RAIZ/bin/trava_teste.sh" --quem); then`. |

Resultado dos quatro REDs e respectivos mutantes [nao verificado].

## Prova desta volta

- `bash -n` passou nos quatro arquivos. [nao verificado]
- A compilação em memória dos blocos Python passou com `PYTHONDONTWRITEBYTECODE=1`. [nao verificado]
- `git diff --check` passou. [nao verificado]
- O diff contém somente os quatro arquivos autorizados.

A execução dos selos e a certificação RED-CERTO ficam para o Code, conforme o rito solicitado. [nao verificado]

## 20/12 19:44 · sessao 1f506b28fb3a · BO-ROTULO-FILA-DO-LAUDO-J1 · verificador · origem=Code

RESUMO: bloqueia 1, fila 2 | proximo: preservar o desconhecimento publicado pelo C19 | onde: app/folha/retrato_folha.py:1156

## 1. B1 da rd3 — curado

A retirada da guarda de `Hoje` é equivalente nas fotos canônicas.

- Toda bloqueada recebe um fio válido na lavra. `app/folha/retrato_folha.py:415-419,1361,1383`.
- O grupo D exige exclusivamente fios `nada`. Outro fio altera o grupo agregado. `app/folha/fora_da_folha.py:109-116,277-293`.
- Zero ou um dono publicado conserva o rótulo original. `app/folha/retrato_folha.py:640-644`.

O escritor identificado grava o dono, inclusive na reunião de linhas bloqueadas. `app/folha/management/commands/lavrar_retrato_folha.py:65-79`, `app/folha/retrato_folha.py:1055-1062`.

A sonda fornecida confirma 16 retratos, 1.169 bloqueadas e zero bloqueadas sem dono agregado. `x_9_sonda_rd4.md:7-35`. Ocorrências posteriores à sonda [nao verificado].

A remoção do teste artificial é procedente. [nao verificado]

## 2. B2 da rd3 — curado no contraexemplo original

A gaveta consulta `carga_da_tarefa` e `porta_da_tarefa` para as datas originalmente publicadas como Colab. Após a resposta, desaparece `Responder no app`, preservando o dono lavrado. `app/folha/retrato_folha.py:1148-1163`.

O teste usa: [nao verificado]

- Lavra pelo produtor canônico e abertura da gaveta pela URL real. `app/folha/tests/test_dono_cadastral_do_dia.py:125-139`.
- Escritor real da resposta, com `exige_viva=True`. `app/folha/tests/test_dono_cadastral_do_dia.py:503-506`, `app/chamados/services/disputa_emissao.py:1636-1743`.
- Conferência da saída das pendências do app, da porta vigente, do HTML e da integridade da foto. `app/folha/tests/test_dono_cadastral_do_dia.py:507-518`.

A prova atravessa o escritor real. A entrada HTTP acrescenta o veto de absorção vigente pelo serviço intermediário. Sua execução integral nesse contraexemplo [nao verificado]. `app/chamados/models.py:5598-5601`, `app/chamados/services/disputa_emissao.py:1791-1798`.

### BLOQUEIA 1 — Estado desconhecido convertido em negativa certa

O novo leitor reduz a resposta do C19 a duas possibilidades:

| Porta vigente | Texto apresentado |
|---|---|
| `porta_app` | Colab · Responder no app |
| Ausência conhecida de porta | Colab · sem ação exigível |
| `rota=None, nao_sei=True` | Colab · sem ação exigível |

`app/folha/retrato_folha.py:1154-1158,595-600`.

A terceira possibilidade pertence expressamente ao contrato do C19. O desconhecimento pode decorrer de ata sem lâmpadas ou de indisponibilidade da autoridade do calendário. `app/chamados/services/tarefa_do_dia.py:249-258,798-799,1198-1212`.

Há inclusive testes existentes que exigem `('nao_sei', None, True)` perante falhas dessas autoridades. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:816-829`.

**Contraexemplo por leitura estática:** uma foto mista válida conserva um dia Colab cuja consulta vigente retorna esse envelope. A gaveta apresenta uma negativa certa e perde o testemunho de desconhecimento. Isso viola a entrega do estado vigente. `app/folha/retrato_folha.py:1156-1158`.

Ocorrência dessa combinação em produção [nao verificado].

## 3. Custo da consulta

**FILA 1 — Duplicação de carga na gaveta.**

Cada abertura de uma gaveta mista sem aviso acrescenta uma carga C19 para o intervalo das datas Colab. Havendo verbos administrativos, a carga anterior também é executada. São até duas cargas por abertura. `app/folha/retrato_folha.py:1120,1148-1158`, `app/folha/portas_retencao.py:294-301`.

O processamento dos dias dentro da carga é memorizado e alimentado em lote. `app/chamados/services/tarefa_do_dia.py:708-775`.

Resumo, PDF e raio-X acrescentam **zero consultas C19 por linha**, independentemente da quantidade de linhas da tela. Esses leitores utilizam o formatador do LED sobre os dados lavrados. `app/folha/views_retrato.py:287,444,536`, `app/folha/retrato_folha.py:612-644`.

Quantidade SQL efetiva por carga e latência da gaveta [nao verificado].

## 4. Fila 1 da rd3 — curada

O `linebreaksbr` utiliza o escape padrão do Django para texto comum sob autoescape. O template emprega o filtro diretamente, com a configuração padrão do motor DjangoTemplates. `app/templates/folha/_retrato_o_que_fazer.html:38`, `app/config/settings/base.py:71-90`.

O teste comprova a quebra `<br>`. Teste específico com entrada XSS [nao verificado]. `app/folha/tests/test_retrato_porta_pelo_motivo.py:281-286`.

PDF e `title` do LED recebem a mesma string multilinha original. `app/folha/views_retrato.py:444-454`, `app/templates/core/_led.html:17`.

## 5. Demais leitores e regressões

- **Dono:** gaveta, resumo, PDF e raio-X compartilham `_rotulo_do_dono_publicado`. `app/folha/retrato_folha.py:640-644,679,1221`.
- **Classificação:** filtro, cor do LED e agrupamento continuam seguindo o dono agregado. `app/folha/retrato_folha.py:578,672-679,701,778,815`.
- **Sonda dos botões:** o comando usa `somente_estados=True`, retornando antes da nova consulta Colab. Seu universo permanece o dos estados administrativos. `app/folha/management/commands/sondar_botoes_do_retrato.py:69-80`, `app/folha/retrato_folha.py:1135-1136`.
- **Juízes novos:** zero no diff fornecido. A consulta vigente delega ao C19 e a contagem lê os donos publicados. `app/core/juizes.py:313`, `app/folha/retrato_folha.py:612-644,1153-1155`.

**FILA 2 — Recorte temporal:** permanece a divergência visual já registrada na rd3. O recorte reduz dias e saldo, enquanto a contagem dos donos considera todas as publicações da competência. `app/folha/retrato_folha.py:622-629,1483-1486`.

## 6. Prova fornecida

- Controle verde, RED com duas falhas esperadas, M8 e M9 mortos individualmente. `x_4_placar.txt:1-4`. [nao verificado]
- Volta inteira com 21.083 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

Verificação realizada somente por leitura, sem escrita de arquivos ou execução de testes. Confirmação independente do hash da cópia [nao verificado], pois o diretório disponibilizado carece de metadados Git. [nao verificado]

**Próximo passo:** corrigir o tratamento de `nao_sei` e selar o contraexemplo com a resposta de desconhecimento do próprio C19. `app/folha/retrato_folha.py:1156-1158`.

## 20/12 19:34 · sessao 13f04e3dde5a · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: completar a auditoria e medir o delta da jan3 | onde: app/docs/CORTES.md:744

## 1. Cobertura da sonda

**Incompleta.** O envelope informa `completa=0`, apesar de registrar cobertura de 1.016/1.016 colaboradores nas etapas D1, D2_D3, D3_D6, D7 e minutos.

- 381 erros na etapa de auditoria. D1 e a medida de materialização parcial de D4 ficam inconclusivos.
- 664.183 avisos de auditoria de outra porta.
- Tempo de 138,76 segundos, sem interrupção e sem erro atribuído a colaborador.

Fonte dos números: envelope fornecido. Linhas correspondentes de `sonda.py` [nao verificado].

## 2. Impacto por competência

Cada célula apresenta **colaboradores / dias de fato / minutos previstos / registros sem dia forte**. `?` significa [nao verificado]. Os números são do envelope e as referências identificam o comportamento correspondente no código.

| Medida | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| **D1 — células existentes** | 607/17.634/?/0 | 623/18.424/?/0 | 629/17.976/?/0 |
| D1 — atos auditados | 65/207/?/0 | 28/135/?/0 | 5/13/?/0 |
| D1 — parcial encontrado¹ | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| D1 — guarda mista na virada | 0/0/?/0 | 0/0/?/0 | 0/0/?/0 |
| **D2 — chamados persistidos** | 508/5.009/?/0 | 533/4.126/?/0 | 496/4.007/?/0 |
| **D3 — disputas com fato** | 525/4.941/?/0 | 566/4.965/?/0 | 527/5.454/?/0 |
| D3 — disputas abertas no período | 235/0/?/1.769 | 235/0/?/1.104 | 165/0/?/828 |
| D3 — órfãos regularizáveis hoje | 176/682/?/3 | 265/1.080/?/3 | 367/1.958/?/3 |
| D3 — perguntas sem dia forte | 0/0/?/0 | 1/0/?/1 | 0/0/?/0 |
| **D4 — materialização parcial encontrada¹** | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| **D5 — efeito produtivo direto** | 0 | 0 | 0 |
| **D6 — perguntas de hora** | 510/4.625/?/0 | 547/4.461/?/0 | 491/4.408/?/0 |
| D6 — tentativa julgada | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| D6 — mudou veto | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| **D7 — turno aberto** | 181/451/182.786/0 | 184/396/175.528/0 | 325/647/310.381/0 |
| D7 — completo hoje | 34/105/44.052/0 | 19/31/12.648/0 | 16/36/14.600/0 |
| D7 — janela do reconciliador | 189/829/?/0 | 189/729/?/0 | 325/1.077/?/0 |
| D7 — janela vetada hoje | 35/169/?/0 | 18/49/?/0 | 17/56/?/0 |

¹ Zero encontrado na auditoria incompleta. A quantidade verdadeira permanece [nao verificado].

**Interpretação por item**

- **D1.** Células e atos auditados constituem exposição. O defeito existe no código, que admite ações acompanhadas de erros, mas sua incidência produtiva permanece inconclusiva. `app/ponto/services/veredito_celula.py:490-535`.
- **D2.** Chamados persistidos constituem exposição. Avisos enviados e endereços enviados de atos desfeitos [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:790-799`.
- **D3.** Há acervo efetivamente regularizável pelo predicado da fábrica, acima de dez colaboradores nas três competências. As disputas abertas têm respectivamente 1.208, 720 e 560 dias de referência, sem atribuição forte nessa medida. Entre os órfãos há três colaboradores e três registros sem competência forte no conjunto das três coortes. Incidência de push indevido [nao verificado]. `app/chamados/services/disputa_emissao.py:845-893`, `app/chamados/juizes.py:90-100`.
- **D4.** Universo potencial de 12 colaboradores em cada competência, com 360, 372 e 360 colaborador-dias de calendário. Alteração de instância sobrevivente ao rollback [nao verificado]. `app/colaboradores/signals.py:86-102`, `app/colaboradores/services/colaborador.py:126-135`.
- **D5.** Zero efeito direto informado. A fábrica produtiva já existe. `app/chamados/services/fabrica_da_celula.py:180-222`.
- **D6.** Todos os demais contadores específicos de perguntas de hora sem dia forte, alcance de F6, tentativa sem dia e mudança de resposta estão zerados nas três competências. Nenhum caso elegível encontrado nessa etapa completa. `app/chamados/services/materializacao.py:913-934`, `app/ponto/janelas.py:87-104`.
- **D7.** Turnos abertos, completude e vetos atuais são estados observados. A diferença produzida pelo coletor da jan3 permanece [nao verificado]. `app/ponto/propositor.py:341-369`, `app/chamados/reconciliador.py:84-116`.

Os minutos apresentados medem jornada prevista dos dias envolvidos. Minutos efetivamente corrigidos e exportações comprovadamente erradas são `null` nas três competências. O campo `dias_em_exportada_hoje` está zerado em todas as medidas fornecidas. A existência de erro histórico de exportação permanece [nao verificado]. `app/escala/utils.py:2395`.

## 3. Decisão pelo LACO-MEDE-IMPACTO

O corte exige impacto efetivo de pelo menos dez colaboradores ou exportação errada. `app/docs/CORTES.md:744`.

| Item | Destino |
|---|---|
| **D1** | **Pendente.** Completar a auditoria. Preservar a atomicidade por dia da jan3. `app/ponto/services/veredito_celula.py:511-535` |
| **D2** | **Sai da contagem da jan4.** `on_commit` como condição da jan3. Defeito histórico destinado à O-OUTBOX. `app/docs/BACKLOG.md:2248` |
| **D3** | **Sai da contagem da jan4 como defeito de push.** Proteção dos dois transportes como condição da jan3. Acervo regularizável encaminhado à porta existente, com os casos sem âncora em aviso ao DP. `app/chamados/services/disputa_emissao.py:888,1457,2074-2082` |
| **D4** | **Condição da jan3.** Restaurar a instância nos dois retornos com rollback. Impacto histórico inconclusivo. `app/ponto/services/veredito_celula.py:511-522` |
| **D5** | **Sai como item produtivo.** Continua como prova obrigatória da jan3. `app/chamados/services/fabrica_da_celula.py:219-222` |
| **D6** | **Sai como cura autônoma da jan4 pelo acervo encontrado.** Manter a prova do ramo legado na jan3. `app/chamados/services/materializacao.py:913-934` |
| **D7** | **Fica como conferência estrutural obrigatória.** Decisão sobre cura adicional condicionada ao delta do coletor. `app/docs/CORTES.md:778-784` |

## 4. Escopo final da jan4

**Nenhuma cura autônoma autorizada quantitativamente pelo envelope neste momento.** D1 aguarda auditoria válida. D7 aguarda a comparação do coletor. O fechamento definitivo aguarda a verificação de exportações. `app/docs/CORTES.md:744`.

### Condições da jan3

Casos RED propostos, com execução [nao verificado].

- **D1** — `app/ponto/services/veredito_celula.py:490-535`. RED: primeiro marco gravado, segundo recusado. Teste: rollback integral do dia e preservação dos demais dias do lote em `app/ponto/tests/test_veredito_view.py:194`.
- **D2** — `app/ponto/management/commands/detectar_ausencias.py:790-799`. RED: chamado criado e ato externo desfeito. Teste: nenhum push no rollback, envio após commit.
- **D3** — `app/chamados/services/disputa_emissao.py:2054-2086`. RED: repasse desfeito após emissão. Teste: zero WebPush e FCM no rollback, ambos após commit, preservando o silêncio da fábrica.
- **D4** — `app/ponto/services/veredito_celula.py:511-522`. RED: sinal completa onboarding, ato desfeito e mesma instância reutilizada. Teste: banco e instância restaurados nos dois retornos.
- **D5** — `app/chamados/services/fabrica_da_celula.py:180-222`. RED: produtor real convocado num dia julgado. Teste: exercer a fábrica e verificar sua abstenção pelo predicado real.
- **D6** — `app/chamados/services/materializacao.py:924`. RED: pergunta legada sem dia declarado na virada da competência. Teste: juiz pela tentativa, competência correta e recusa quando o dia permanecer desconhecido.

### D7 — conferência estrutural

- **Arquivo:** `app/ponto/propositor.py:341-369`.
- **RED:** turno atravessando meia-noite com marcas pertencentes a dias distintos pelo juiz.
- **Teste:** ampliar `app/chamados/tests/test_turno_aberto_veto_posicional.py:49-58`, preservando veto de dia completo e cobrança de furo real.
- **Catraca esperada:** derivações 47 → 46, pareadores 9 → 9, ocorrência-alvo 1 → 0 e igualdade de ambos os `id_restante` com o envelope. Conferir também registro dos sítios e suas ocorrências. `app/core/tests/test_medida_turno_do_par.py:518-547`.

A catraca após a jan3 permanece [nao verificado].

### Dependência da INTERVALO

A construção pode avançar nos arquivos comprovadamente livres de sobreposição. Arquivos tocados pela INTERVALO e todo pouso da DIA aguardam seu pouso, conforme `app/docs/CORTES.md:845`. A relação exata dos arquivos compartilhados permanece [nao verificado].

## 20/12 19:26 · sessao f31483e88d86 · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: achado | proximo: encerrar pela cobranca existente, sem rq9 | onde: app/templates/chamados/partials/modal_fio.html:389

## 1. Mesma classe? SIM.

- **RQ7:** “Um worker antigo pode carregar `acoes_disputa` por POST nativo [...] e carregar posteriormente o módulo novo de tags.” A incompatibilidade manifestava-se por símbolo ausente no módulo residente. Anexo `x_1_verif_rq7.md`, `app/chamados/templatetags/chamados_tags.py:265`.
- **RQ8:** “A view nova pode, portanto, encontrar o serviço antigo já carregado.” A incompatibilidade manifesta-se pelo comportamento antigo de `recobrar_questionario`. Anexo `x_2_verif_rq8.md`, `app/chamados/models.py:5594-5600`, `app/chamados/views.py:1483-1484`.

A classe comum é **incompatibilidade de contratos entre código recém-carregado e módulos de versão anterior residentes no mesmo processo**. A diferença entre símbolo ausente e comportamento divergente é uma manifestação dessa classe. `bin/deploy.sh:4-14`.

O segundo bloqueio do rq7, relativo à prova RED do relógio, pertence a outra classe e foi dado como fechado pelo rq8. Anexo `x_2_verif_rq8.md`, `app/chamados/tests/test_recobrar_questionario.py:96-105`.

## 2. Censo da classe

A cópia carece de metadados Git. O diff exato contra a base de produção e sua exaustividade permanecem [nao verificado]. O censo dos contratos identificáveis no código entregue é o seguinte.

| Chamador novo | Módulo potencialmente antigo | Contrato em risco |
|---|---|---|
| Modal e detalhe | `chamados_tags` | Contagem e anúncio da cobrança. `app/templates/chamados/partials/modal_fio.html:405-412`, `app/templates/chamados/detalhe_local.html:324-332` |
| `chamados_tags` | `acoes_disputa` | Import dos seletores, corrigido pela extração do rq8. `app/chamados/templatetags/chamados_tags.py:12,259,268` |
| `views` | `acoes_disputa` | Conjunto autorizado de respostas corrigíveis. `app/chamados/views.py:1467-1479` |
| `views` | `disputa_emissao` | Vitalidade das pendentes cobradas. `app/chamados/views.py:1483-1484` |
| `views` | `juizes` e `models` | Escritor da reabertura e contagem residual pela composta. `app/chamados/views.py:1466,1493-1496` |
| `acoes_disputa` | `reabrir_questionario` | Precedência da cobrança sobre a retirada. `app/chamados/services/acoes_disputa.py:118` |
| `disputa_emissao` | `reabrir_questionario` | Seleção das pendentes vivas. `app/chamados/services/disputa_emissao.py:2008` |
| `reabrir_questionario` | `juizes` e `models` | Resposta vigente, vitalidade e conjunto corrigível. `app/chamados/services/reabrir_questionario.py:14-36` |
| Porta do colaborador | `juizes` e `disputa_emissao` | Seleção e retirada efetiva das respostas. `app/chamados/models.py:2770-2813` |

Os consumidores HTML e API da porta do colaborador também integram o alcance da mudança de seleção. `app/chamados/views.py:1375`, `app/api/views.py:2649`.

### Como o deploy realmente funciona [nao verificado]

**O HUP substitui processos inteiros.** O master permanece, cada worker termina a requisição em voo e um worker novo importa o código do disco. O script verifica a saída dos PIDs antigos antes da prova de rota. `bin/deploy.sh:298-310,330-350`.

Existe, contudo, uma janela de exposição durante a publicação dos arquivos no bind-mount. Um processo anterior pode importar pela primeira vez um módulo cujo arquivo já mudou. O próprio deploy documenta ocorrência histórica dessa classe no BUG 110. `bin/deploy.sh:4-14`.

O rq8 tem fundamento técnico nessa janela. Os modelos importam `disputa_emissao` durante sua carga, enquanto a view é importada pelo URLconf. `app/chamados/models.py:5594-5600`, `app/chamados/urls.py:2,21`, `app/config/urls.py:28`.

**O contraexemplo específico do rq8 ocorreu em produção? [nao verificado].**

O teste da porta real cobre a recusa quando existe somente pergunta morta. A reprodução dessa mesma porta com o serviço antigo residente permanece [nao verificado]. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:78-83`.

Portanto, o HUP sozinho é insuficiente para demonstrar a impossibilidade do contraexemplo. A prova exigida pela LEI-AKITA 6 permanece pendente, e a dúvida bloqueia o pouso. `CLAUDE.md:162-167`. [nao verificado]

## 3. ENTRADA-COM-APETITE-V2

Os cortes `ENTRADA-COM-APETITE-V2-2012-1905` e `ENTRADA-E-LACO-POR-CLASSE-1912-1600` não foram localizados na cópia. Seus textos literais estão [nao verificado]. Aplico as perguntas fornecidas e a lei de entrada disponível em `CLAUDE.md:233-237`.

### (1) JÁ FAZ OU É PRODUÇÃO?

**O sistema já oferece a operação pretendida.** O histórico das respostas retiradas é preservado pelo escritor de reabertura, e existe uma operação própria de cobrança com trilha. `app/chamados/services/disputa_emissao.py:1834-1892`, `app/chamados/views_cobrar.py:24-59`.

O dado raspado informa 311 disputas mistas, zero divergências booleanas ato × coluna e 45 perguntas validadas sem materialização, em 18 colaboradores. Anexos rq7 e rq8, referência `mede.py:14-28`. Incidência de reabertura destrutiva, dano financeiro e minutos afetados por competência [nao verificado].

### (3) CABE EM SAÍDA QUE JÁ EXISTE?

**SIM.**

O modal já oferece **“Cobrar resposta (não apaga nada)”**, precisamente para a disputa que aguarda resposta. O comentário do próprio template registra a finalidade dessa operação e o caso histórico que motivou sua inclusão. `app/templates/chamados/partials/modal_fio.html:376-390`.

A porta envia o push, aplica o limite diário e registra a ocorrência com o autor. `app/chamados/views_cobrar.py:24-59`.

Essa saída atende à necessidade operacional de cobrar preservando respostas. A equivalência integral com a recobrança do rq8 é limitada, pois esta também renova o SLA e seleciona pendentes vivas no servidor. `app/chamados/services/disputa_emissao.py:2008-2036`.

### (5) Teto de fatias

O teto numérico estabelecido pelo novo corte está [nao verificado].

Minha decisão para esta obra é **zero fatias adicionais**. A saída operacional existente satisfaz o objetivo registrado no BACKLOG, permitindo encerrar a tentativa de construção após rq8. `app/docs/BACKLOG.md:3331`, `CLAUDE.md:233-237`.

## 4. Decisão pela lei viva

**DECIDIDO PELA LEI — ENTRADA-DE-OBRA e MENOS-E-MAIS: encerrar pela saída existente | contestável.** `CLAUDE.md:176-180,233-237`.

A orientação ao DP deve indicar o botão de cobrança existente quando houver resposta pendente. A reabertura permanece destinada à correção das respostas. `app/templates/chamados/partials/modal_fio.html:376-413`.

A obra pode terminar por essa saída operacional, evitando publicar a cópia rq8 com a incompatibilidade ainda em dúvida. `CLAUDE.md:162-170,233-237`.

O universo de 18 colaboradores supera o limiar de dez da lei de entrada anterior. A decisão se sustenta na existência da saída simples, enquanto o impacto efetivamente atribuível ao defeito permanece [nao verificado]. `app/docs/CORTES.md:736`, `CLAUDE.md:233-237`.

**Limites da leitura:** a presença dos dois cortes recentes, o diff integral, o hash efetivamente instalado em produção e a incidência específica do rq8 permanecem [nao verificado]. Foram feitas 20 chamadas de terminal, algumas agrupando comandos. A contagem individual dos comandos agrupados ultrapassa o teto solicitado.

## 20/12 19:26 · sessao 86b518700297 · ENTRADA-DE-OBRA-1112-1620 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code regravar claude_md_linhas.ref, rodar o selo e colher opus final com APROVA-DIFF | onde: CLAUDE.md:255 [nao verificado]

## Entrega

| Arquivo | Linhas alteradas |
|---|---|
| CLAUDE.md | 219, 221–234, 255–289 |
| app/docs/LAPIDES.md | 1019–1060 |
| bin/tests/claude_md_regras.ref | 62, 141 |

Lápide 83 criada com os dois trechos anteriores. A seção 0 conserva literalmente seus 13 itens. (CLAUDE.md:8–78, LAPIDES.md:1021–1060)

## Ressalvas D1/D2 preservadas

- Sistema que já calcula certo vira aviso ou cadastro. `CLAUDE.md:262`
- Nome FOLHA-ESTRATIFICA e limite explícito de `nao obra`. `CLAUDE.md:264,269`
- Proibição de mecanismo quando cadastro ou aviso resolvem. `CLAUDE.md:272`
- Vigência da pergunta (4) para toda obra viva na próxima colheita. `CLAUDE.md:276`
- Fechamento da entrada como obra independente. `CLAUDE.md:283`
- Identificação do corte por CLASSE, registro por disparo e preservação dos gatilhos por arquivo e suíte. `CLAUDE.md:218,222–227` [nao verificado]

CASO-DE-ORIGEM permanece literal em `CLAUDE.md:46–49`.

## Prova

Conferência estática realizada. O extrator identificou dois nomes novos, ambos acrescentados em ordem. `bin/tests/claude_md_regras.ref:62,141`

Mutante proposto: retirar o nome ENTRADA-COM-APETITE-V2-2012-1905 do CLAUDE.md mantendo a referência. O selo deve acusar nome ausente. `bin/tests/test_claude_md_regras_preservadas.sh:64–68` — execução [nao verificado].

Suíte e RED pendentes conforme o brief. A certificação cabe ao Code e ao opus final. [nao verificado]

## Diff

```diff
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -219 +219 @@
-     mesmo rito para decidir pela lei viva e pelos laudos entre continuar, reduzir escopo ou redesenhar, e a obra fica
+     mesmo rito para decidir pela lei viva e pelos laudos, nos limites da ENTRADA-DE-OBRA item (5), e a obra fica
@@ -221,8 +221,14 @@
-     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara o gatilho por arquivo; dispara
-     tambem por CLASSE (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600): na colheita de verificador com bloqueio, se o
-     verificador anterior da mesma obra tambem bloqueou, o Code despacha Codex leitura que compara os dois laudos e
-     responde "mesma classe? sim/nao", com o trecho de cada laudo; sim = o mesmo rito (continuar, reduzir escopo ou
-     redesenhar, pela lei viva e pelos laudos) antes de qualquer construtor novo, mesmo com arquivo diferente, com uma
-     linha no RELATO por disparo; os gatilhos por arquivo e o da suite seguem como estao; vale ja para toda obra viva, na [nao verificado]
-     proxima colheita de verificador dela; os gatilhos usam a colheita
-     existente, sem script, instrumento ou juiz novo. Registro: lei escrita que responde = `DECIDIDO PELA LEI <L-NNN ou
+     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara o gatilho por arquivo.
+     Dispara tambem por CLASSE (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600): na colheita de verificador
+     com bloqueio, se o anterior da mesma obra tambem bloqueou, o Code despacha Codex leitura para comparar
+     os dois laudos e responder "mesma classe? sim/nao",
+     com o trecho de cada laudo; sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente.
+     Uma linha no RELATO por disparo; os gatilhos por arquivo e o da suite seguem como estao. [nao verificado]
+     O gatilho por CLASSE vale ja para toda obra viva, na proxima colheita de verificador dela.
+     Toda decisao do LACO responde antes a pergunta (2) da ENTRADA-DE-OBRA.
+     Abaixo do limite ali escrito, reduz a lista ao DP ou aviso. Vale tambem para obra aberta antes de 11/12
+     que nunca passou pela ENTRADA-DE-OBRA, na proxima colheita dela. [nao verificado]
+     Dentro do teto escrito no contrato, o LACO decide pela lei viva e pelos laudos entre continuar, reduzir
+     escopo ou redesenhar. Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar pela
+     saida do item (3) da ENTRADA-DE-OBRA. A condicao usa a colheita existente, sem script, instrumento
+     ou juiz novo. Registro: lei escrita que responde = `DECIDIDO PELA LEI <L-NNN ou
@@ -249,14 +255,35 @@
-     ENTRADA-DE-OBRA (corte Ronald ENTRADA-DE-OBRA-1112-1620, complemento da MENOS-E-MAIS do PRINCIPIO): nenhuma obra nova
-     abre -- inclusive a que nasce de aval do chat, BO ou LACO -- sem o Codex responder, com arquivo:linha: (1) JA FAZ? se o
-     sistema ja calcula certo, nao e obra: vira aviso ou cadastro; (2) QUANTO AFETA? colabs e dias medidos; abaixo de 10
-     colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra; (3) CABE NA ORIGEM? se
-     validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo.
-     (4) DEPENDE DE JUIZ EM OBRA (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600)? a obra muda ou consome juiz, celula
-     ou entrada de juiz que outra obra viva ainda esta unificando? se sim, nao abre: vira fatia k/N da dona. A pergunta
-     (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.
-     Passou nas quatro = obra; senao, registra o destino definido pelas perguntas no RELATO e no BACKLOG e fecha a [nao verificado]
-     entrada como obra independente.
-     FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845). Em toda abertura, LACO e BO, QUANTO AFETA se
-     responde por estratificacao, com afetados pelo rotulo do juiz real e filtro so por atributo de causa (nunca id
-     de colab), testado no universo inteiro da comp ate falso positivo e falso negativo zerados e conferido na
-     comp anterior sem ajuste.
+     ENTRADA-DE-OBRA (corte Ronald ENTRADA-DE-OBRA-1112-1620, complemento da MENOS-E-MAIS do PRINCIPIO,
+     emendado por LACO-MEDE-IMPACTO-1712-1530, FOLHA-ESTRATIFICA-1712-1845,
+     ENTRADA-E-LACO-POR-CLASSE-1912-1600 e ENTRADA-COM-APETITE-V2-2012-1905):
+     nenhuma obra nova abre -- inclusive a que nasce de aval do chat, BO ou LACO --
+     sem o Codex responder, com arquivo:linha:
+     (1) JA FAZ OU E PRODUCAO? Se o caso e cadastro, decisao do admin ou pendencia
+     do DP, e o sistema nao erra para a classe, nao e obra.
+     Se o sistema ja calcula certo, nao e obra: vira aviso ou cadastro.
+     (2) QUANTO AFETA? Colabs e dias medidos pela funcao real, e minutos por comp.
+     FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845).
+     A resposta e por estratificacao: afetados pelo rotulo do juiz real; filtro so
+     com atributo de causa (nunca id de colab); filtro testado no universo inteiro
+     da comp ate falso positivo e falso negativo zerados, e conferido na comp
+     anterior sem ajuste. Vale para toda abertura, LACO e BO. Abaixo de 10 colabs
+     e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra.
+     (3) CABE EM SAIDA QUE JA EXISTE? Lista ao DP, porta do admin, validacao de
+     cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.
+     Se validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo.
+     (4) DEPENDE DE JUIZ EM OBRA? A obra muda ou consome juiz, celula ou entrada
+     de juiz que outra obra viva ainda esta unificando? Se sim, nao abre:
+     vira fatia k/N da dona.
+     A pergunta (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.
+     (5) APETITE: toda obra nasce com o teto escrito no contrato (quantas fatias
+     ou voltas ela vale); sem teto escrito, nao abre. Dentro do teto, o LACO
+     decide pela lei viva entre continuar, reduzir escopo ou redesenhar.
+     Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar
+     pela saida do item (3), sujeitos ao PRINCIPIO e a PARADA 2.
+     Passou pelas perguntas = obra; senao, registra a saida no RELATO e no [nao verificado]
+     BACKLOG e fecha a entrada como obra independente.
+     (6) Vale ja: toda obra de produto com passo na esteira (construtor, recorte,
+     volta ou verificador) nas ultimas 24 h, esteja ou nao na raia PRODUTO,
+     passa uma vez pelos itens (1), (3) e (5) na proxima colheita de verificador
+     dela, a comecar pela O50-CELULA-APOS-DESLIGAMENTO. Obra aberta sem passo
+     nas 24 h passa pelas perguntas quando ganhar vaga. Uma linha no RELATO
+     por obra revista, com o teto e o destino. (historia: LAPIDES.md#lap-83)
```

````diff
--- a/app/docs/LAPIDES.md
+++ b/app/docs/LAPIDES.md
@@ -1018,0 +1019,42 @@
+
+<a id="lap-83"></a>
+## LAPIDE 83 — ENTRADA-COM-APETITE-V2-2012-1905
+
+Redacao anterior dos dois trechos substituidos em CLAUDE.md na base `fb03c6029871e827baff71ba07c48cf23ee32f51`.
+
+ENTRADA-DE-OBRA (CLAUDE.md:249-262):
+
+```text
+     ENTRADA-DE-OBRA (corte Ronald ENTRADA-DE-OBRA-1112-1620, complemento da MENOS-E-MAIS do PRINCIPIO): nenhuma obra nova
+     abre -- inclusive a que nasce de aval do chat, BO ou LACO -- sem o Codex responder, com arquivo:linha: (1) JA FAZ? se o
+     sistema ja calcula certo, nao e obra: vira aviso ou cadastro; (2) QUANTO AFETA? colabs e dias medidos; abaixo de 10
+     colabs e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra; (3) CABE NA ORIGEM? se
+     validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo.
+     (4) DEPENDE DE JUIZ EM OBRA (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600)? a obra muda ou consome juiz, celula
+     ou entrada de juiz que outra obra viva ainda esta unificando? se sim, nao abre: vira fatia k/N da dona. A pergunta
+     (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.
+     Passou nas quatro = obra; senao, registra o destino definido pelas perguntas no RELATO e no BACKLOG e fecha a [nao verificado]
+     entrada como obra independente.
+     FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845). Em toda abertura, LACO e BO, QUANTO AFETA se
+     responde por estratificacao, com afetados pelo rotulo do juiz real e filtro so por atributo de causa (nunca id
+     de colab), testado no universo inteiro da comp ate falso positivo e falso negativo zerados e conferido na
+     comp anterior sem ajuste.
+```
+
+LEI-PELO-CODEX, item (c), ate o Registro (CLAUDE.md:216-228):
+
+```text
+     na colheita de todo verificador, se o arquivo do `onde:` da primeira linha `RESUMO` for o mesmo do verificador
+     anterior da mesma obra e a contagem de bloqueios nao tiver caido, ou se os mesmos testes falharem na suite inteira [nao verificado]
+     em duas voltas seguidas da mesma obra (LACO-SUITE-1112-0820, `corte Ronald`), o Code despacha ali mesmo Codex leitura pelo [nao verificado]
+     mesmo rito para decidir pela lei viva e pelos laudos entre continuar, reduzir escopo ou redesenhar, e a obra fica
+     sem construtor novo ate o Code conferir e aplicar a decisao e registrar uma linha no RELATO por disparo; arquivo ou
+     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara o gatilho por arquivo; dispara
+     tambem por CLASSE (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600): na colheita de verificador com bloqueio, se o
+     verificador anterior da mesma obra tambem bloqueou, o Code despacha Codex leitura que compara os dois laudos e
+     responde "mesma classe? sim/nao", com o trecho de cada laudo; sim = o mesmo rito (continuar, reduzir escopo ou
+     redesenhar, pela lei viva e pelos laudos) antes de qualquer construtor novo, mesmo com arquivo diferente, com uma
+     linha no RELATO por disparo; os gatilhos por arquivo e o da suite seguem como estao; vale ja para toda obra viva, na [nao verificado]
+     proxima colheita de verificador dela; os gatilhos usam a colheita
+     existente, sem script, instrumento ou juiz novo.
+```
````

```diff
--- a/bin/tests/claude_md_regras.ref
+++ b/bin/tests/claude_md_regras.ref
@@ -61,0 +62 @@
+ENTRADA-COM-APETITE-V2-2012-1905
@@ -139,0 +141 @@
+O50-CELULA-APOS-DESLIGAMENTO
```

LEI-AKITA: origem=CLAUDE.md ENTRADA-DE-OBRA e LEI-PELO-CODEX (c), testemunha=bin/tests/claude_md_regras.ref, RED=bin/tests/test_claude_md_regras_preservadas.sh, quem-mais-le=a sessao, juizes novos=0, padrao=n/a (instrumento)

## 20/12 19:18 · sessao 0567b1d1ceda · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: fechar a compatibilidade semântica da recobrança no deploy | onde: app/chamados/views.py:1483

### 1. Bloqueios da volta 7

- **Import tardio fechado na origem.** A tag nova encontra os seletores no módulo novo, mesmo com `acoes_disputa` antigo em memória. `app/chamados/templatetags/chamados_tags.py:12,259,268`.
- **Relógio fechado.** N3 registra a falha específica exigida. Retirar o congelamento faz o prazo inicial divergir da igualdade exigida antes do POST. `app/chamados/tests/test_recobrar_questionario.py:42,67,96-105`, `x_4_placar.txt:5`.

### 2. BLOQUEIA 1 — Regressão de deploy, incompatibilidade semântica [nao verificado]

`disputa_emissao` entra em memória durante a importação dos modelos. A view nova pode, portanto, encontrar o serviço antigo já carregado. `app/chamados/models.py:5594-5600`, `bin/deploy.sh:2-14`.

Contraexemplo concreto:

- Uma pergunta pendente perde a vitalidade pela tranca, permanecendo aberta a disputa cujo pai está fora da competência. `app/chamados/services/competencia_trancada.py:131-152,175-183`.
- O formulário anteriormente anunciado com zero corrigíveis passa pela guarda. A view nova chama incondicionalmente `recobrar_questionario`. `app/chamados/views.py:1473-1484`.
- O serviço antigo conta a pendente morta, renova o prazo, registra cobrança e tenta enviar push. A view antiga recusava antes dessa chamada. `app/chamados/services/disputa_emissao.py:2007-2036` e `app/chamados/views.py:1479-1490` (base, x_1).

O teste existente `test_MORDE_so_a_morta_nao_cobra_ninguem` fornece o contraexemplo da porta. Falta exercitá-lo com o serviço antigo residente. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:78-83`.

**Lei:** regressão de deploy, PRINCÍPIO e LEI-AKITA 6. `CLAUDE.md:25-26,162-167`. Incidência efetiva [nao verificado]. [nao verificado]

### 3. Extração e compatibilidade inversa

- Os dois corpos foram preservados integralmente conforme o delta. `app/chamados/services/reabrir_questionario.py:8-36`, x_7.
- O censo da cópia encontrou os consumidores migrados e nenhuma referência residual aos dois seletores em `acoes_disputa`. `app/chamados/services/acoes_disputa.py:118`, `app/chamados/services/disputa_emissao.py:2008`, `app/chamados/templatetags/chamados_tags.py:259,268`.
- Templates antigos continuam aceitando o filtro e a tag inteira. Anúncio antigo de uma retirada diante de pendente viva recebe recusa pela contagem divergente na porta nova. `app/chamados/templatetags/chamados_tags.py:252-278`, `app/chamados/views.py:1473-1477`.
- Caso a rq7 estivesse residente, suas tags e seu serviço antigo ainda importariam os símbolos removidos de `acoes_disputa`, produzindo `ImportError` (x_7). Presença da rq7 no ar [nao verificado].
- Os imports internos do módulo novo pedem autoridades existentes na base apresentada. `app/chamados/services/reabrir_questionario.py:14-15,29-30`, `app/chamados/models.py:5584-5585`. Censo independente contra o hash exato do ar [nao verificado].

### 4. Mordida

- **M14 e RED8:** os quatro erros do teste alvo são compatíveis, respectivamente, com atributo ausente e import ausente. M14 também quebra a versão homogênea. A causa literal dos erros permanece [nao verificado] sem traceback. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:131-167`, `x_4_placar.txt:2,19`.
- A instrumentação dos três testes preserva as asserções. A carga, identidade das instâncias, consultas, contagem, resposta e fotos continuam conferidas. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:117-124`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:434-483`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:345-373,516-529`.
- Inteira fornecida com 20.971 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

### 5. Fila preservada

| FILA | Contraexemplo |
|---|---|
| F1 | Todas respondidas e protegidas recebem mensagem de disputa vazia. `app/chamados/views.py:1499` |
| F2 | Desligado residual com pendente viva ainda pode ser cobrado. Produtor [nao verificado]. `app/chamados/services/reabrir_questionario.py:14-21` |
| F3 | A sai e B entra nas corrigíveis, mantendo n=1. `app/chamados/views.py:1473-1479` |
| F4 | Push sai antes de falhar a gravação do prazo. `app/chamados/services/disputa_emissao.py:2015-2026` |
| F5 | Reabertura integral sem token anuncia colaborador notificado. `app/chamados/views.py:1508-1521`, `app/chamados/fcm_utils.py:104-106` |

Produção fornecida mantém B2=0 e B3=45 em 18 colaboradores. Dano efetivo [nao verificado]. `mede.py:14-28` (anexo).

Verificação somente por leitura. A cópia carece de metadados Git, portanto a confirmação independente da base e a execução dos testes permanecem [nao verificado]. [nao verificado]

_5922 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
