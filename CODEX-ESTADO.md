# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 20:59** · publicado em **20/12/2026 21:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 20:59 · sessao 4a324c061158 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: lacuna | proximo: rodar mede.py corrigido na sombra | onde: app/ponto/calculador/alimentacao.py:630-643 (f21f)

## 1. Causa encontrada

**A f21f devolve o dia com uma recusa explícita de decidir as rubricas, antes de chamar `do_dia`.** A sonda interpreta essa resposta como uma inconsistência. `app/ponto/calculador/alimentacao.py:630-643`, `x_1_mede.py:662-663`.

As referências abaixo foram conferidas na cópia f21f indicada pelo driver, correspondente ao commit `9b6b3c878`. `x_2_driver.py:2`, `app/docs/RELATO.md:645`.

| Hipótese | Evidência na f21f |
|---|---|
| Chave de data diferente | `k_str` é convertido em `date` e a resposta é gravada em `out[k]`. `alimentacao.py:620-621,635,732` |
| Data local ou UTC | O consumidor recebe batidas locais e pares com o dia da jornada atribuído. `fechamento.py:1523`, `nucleo.py:78-85` |
| Competência anterior | O consumidor utiliza os limites efetivos da competência. `alimentacao.py:622-623` |
| Alvo do patch | O consumidor importa o módulo `ponto.calculador.regras` e chama seu atributo `do_dia`. `alimentacao.py:498,732` |
| **Pendência de crédito** | **O consumidor escreve diretamente `regras.Rubricas` em `out[k]` e executa `continue`.** `alimentacao.py:630-643` |

O caminho determinante é este.

1. A alimentação recolhe as decisões de intervalo dos períodos, agrupadas pelo dia da jornada. `alimentacao.py:118-136`.
2. Encontrando alguma decisão com `pendencia_credito`, constrói `Rubricas` com `valores={}`, todas as rubricas em `nao_decide` e resposta `R1`. `alimentacao.py:629-642`.
3. O `continue` pula inclusive a preparação de `he_publicada` e a chamada de `do_dia`. `alimentacao.py:643,720-765`.
4. O consumidor devolve `out` normalmente. `alimentacao.py:784`.

O lote raspado da competência 10 confirma exatamente esse caminho para seus **16 dias**, todos com `visitou_do_dia=false`, `publicacao_capturada=null` e o erro disparado pela condição de inconsistência. `x_3_c001_i3.out:4-20`, `x_1_mede.py:652-663`.

Os outros 15 registros individuais permanecem [nao verificado].

## 2. Consequência para a medida

A recusa é deliberada pela f21f. O próprio teste B4 verifica que, diante de crédito pendente, o oráculo registra `pendencias_credito`, recusa a rubrica e a lavra conserva os 300 minutos oriundos do motor. `app/ponto/tests/test_intervalo_reducao_f9.py:82-94`.

O juiz pode originar essa pendência em dois caminhos.

- Composição aberta conservada, nas condições de `app/ponto/juiz_batida.py:1315-1331`.
- Jornada aberta com classe `SEM_DIA_JULGADO` ou `CONTEXTO_DE_OUTRA_JORNADA`. `app/ponto/juiz_batida.py:1336-1341`.

A classe individual de cada pendência permanece [nao verificado].

A correção registra a resposta como `recusa_credito`, conserva as cinco HE indeterminadas e mantém o destino `PENDENTE_DE_MEDIDA`. A contraprova sem publicação depende de uma chamada cujos argumentos só existem depois do ramo de recusa. `alimentacao.py:630-643,720-765`.

**A comparação numérica permanece em 0/31 no dado disponível.** O resultado da sonda corrigida está [nao verificado]. `x_3_c001_i3.out:21-22`, `x_4_c004_main.out:5-6`.

## 3. `mede.py` completo corrigido

A interface do driver foi preservada. A versão da medição passa a `destinos_pendentes31_v2`, considerando a seleção de lotes pela marca em `x_1_mede.py`. A execução desta versão está [nao verificado].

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


# Interface de x_2_driver.py.
MODO = "i3"
ANO = 2026
MES = 10
INICIO = 0
TAMANHO = 50
AGORA_ISO = "2026-12-20T23:01:49.897267+00:00"

ENTRADAS = r"""
"""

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
MARCA = "destinos_pendentes31_v2"

# f21f: alimentacao.py:635-636.
MOTIVO_RECUSA = "pendência de crédito na decisão da pausa"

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


def rubricas_indecididas(resposta):
    return [
        r for r in HE
        if r in resposta.nao_decide
    ]


def recusa_de_credito(resposta):
    # Contrato observado na f21f:
    # alimentacao.py:630-643.
    #
    # Confere a resposta efetivamente devolvida pelo
    # consumidor, inclusive motivo e testemunha R1.
    return (
        not resposta.valores
        and all(
            resposta.nao_decide.get(r) == MOTIVO_RECUSA
            for r in HE
        )
        and "R1" in resposta.detalhe.get(
            "respostas_intervalo_f5", ()
        )
        and bool(
            resposta.detalhe.get("pendencias_credito")
        )
    )


def mensagem_segura(exc):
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
        "dia_no_retorno": None,
        "publicacao_capturada": None,
        "motivo_captura": None,
        "pendencia_credito": None,
        "nao_decide_real": None,
        "nao_decide_sem_publicacao": None,
        "main_h": dict.fromkeys(HE),
        "regra_real_h": dict.fromkeys(HE),
        "regra_sem_publicacao_h": dict.fromkeys(HE),
        "erros": [],
    }


def consumidor_de_um_dia(original):
    """
    Recorta a iteracao diaria em memoria.

    Preserva a janela e os insumos da competencia.
    f21f: alimentacao.py:471-784.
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
            c["nao_decide_real"] = rubricas_indecididas(real)

            fase = "regra_sem_publicacao"
            sem = (
                do_dia_real(**dict(kw, he_publicada=None))
                if publicada else real [nao verificado]
            )

            c["regra_sem_publicacao_h"] = valores(sem)
            c["nao_decide_sem_publicacao"] = (
                rubricas_indecididas(sem)
            )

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
                    particao_ft=(
                        particao
                        if loc["feriado_classificado"]
                        else None
                    ),
                    feriado_classificado=loc[
                        "feriado_classificado"
                    ],
                    batidas_locais=[
                        timezone.localtime(b.timestamp)
                        for b in loc["batidas"]
                    ],


[truncado em 20000 de 37019 caracteres]

## 20/12 20:59 · sessao dfd09b628d10 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 2, fila 6 | proximo: garantir a entrega do fato posterior mesmo com pauta ordinária viva e revalidar a batida antes da escrita | onde: app/chamados/services/fabrica_da_celula.py:405-429

## 1. Bloqueios da c19

### B1 — Pauta ordinária viva com prazo cala a entrega do fato posterior

O contraexemplo é sequencial e utiliza as portas existentes.

1. Um colaborador ativo sem vínculo recebe uma pauta ordinária da O143, com prazo.
2. O colaborador é desligado e a lavra identifica a batida como posterior ao desligamento.
3. A fábrica procura uma pauta viva **sem prazo**. A seleção devolve `None`, porque a pauta ordinária já tem prazo.
4. O juiz considera a pauta ordinária viva uma entrega suficiente. A fábrica retorna `False` sem transmitir o diagnóstico posterior.

`app/chamados/services/fabrica_da_celula.py:348-364,405-429`

O DP continua vendo o texto ordinário. A lista Cadastro x Realidade já apresenta o diagnóstico posterior. Enquanto a pauta ordinária permanecer viva, as lavras seguintes repetirão essa omissão. `app/pautas/views.py:37-43`, `app/escala/services/cadastro_realidade.py:1365-1377`

T12 prepara precisamente a transição de uma ocorrência ordinária para posterior, mas verifica somente a lista. T15 testa a pauta ordinária com prazo depois de fechá-la, deixando descoberto o caso em que continua viva. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380,452-467`

**Bloqueia por entrega incompleta do novo fato ao DP.** Reprodução executada [nao verificado].

### B2 — Retração anterior à trava ainda permite criar uma pauta de diagnóstico superado

O contraexemplo utiliza a mesma janela temporal que T16 protege.

1. A medida nominal encontra uma única batida apurável posterior ao desligamento. `app/escala/services/previsto_cego.py:156-170`
2. Antes de a fábrica adquirir a trava, a batida é retratada pela porta real, que também adquire a trava do colaborador. `app/ponto/registro_batida.py:346-357,392-400`
3. A fábrica relê o colaborador, que continua desligado, e consulta `_fora`. Na ausência de batidas apuráveis, esse juiz devolve `POS_DEMISSAO_CURA`. Essa classe também satisfaz `apos_demissao`. `app/escala/services/leitor_celula.py:30-31,48-59`
4. A guarda aceita o fato superado e grava a pauta posterior com prazo. `app/chamados/services/fabrica_da_celula.py:405-429`

A lista, revalidada pela carga atual, já elimina essa C14. A pauta nova permanece disponível ao DP, embora a única marca tenha saído do universo apurável antes da escrita. `app/ponto/turnos.py:2992-3025`, `app/escala/services/cadastro_realidade.py:1365-1379`

**Bloqueia por gravação de diagnóstico superado.** A retração ocorrida depois da entrega continua sendo o caso residual da fila. Reprodução executada [nao verificado].

## 2. Os dois bloqueios do verif_c18

| Bloqueio anterior | Parecer |
|---|---|
| B1 — DP fecha a pauta entre seleção e UPDATE | **Curado.** A complementação devolve `False` quando afeta zero linhas. A fábrica cria a nova pauta sob a mesma trava. A fechada antiga sem o texto posterior e prazo também deixa de calar a entrega. `app/pautas/services.py:216-229`, `app/chamados/services/fabrica_da_celula.py:338-364,420-429` |
| B2 — Desligamento lido antes da trava | **Curado para reativação.** O encaminhamento preserva a indicação nominal, a fábrica relê o colaborador depois da trava e descarta o diagnóstico posterior quando o desligamento deixou de valer. `app/escala/management/commands/lavrar_previsto_cego.py:79-86`, `app/chamados/services/fabrica_da_celula.py:402-407` |

T15 fecha pela porta real do DP e verifica nova pauta, texto, prazo, trilha e idempotência. T16 reativa pela porta real antes do lote e imediatamente antes da aquisição da trava. `app/escala/tests/test_o143_batida_sem_vinculo.py:440-557`

A ordem inversa, expressamente destinada à fila pela D4 do brief, continua possível. `app/pautas/services.py:273-290`, `x_3_brief.md`

## 3. Reexame dos B1–B5 da c16

| Bloqueio | Parecer na origem |
|---|---|
| B1 — Texto falso | Curado no cenário original. Pauta, assinatura e agrupador usam o mesmo `texto_c14`. Persiste o novo contraexemplo da pauta ordinária viva. `app/escala/services/previsto_cego.py:64-70`, `app/chamados/services/fabrica_da_celula.py:310-319,420-424` |
| B2 — Pauta viva sem prazo | Curado, inclusive no fechamento concorrente coberto por T15. `app/pautas/services.py:216-229`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365,440-500` |
| B3 — C14 promovida sobrevive à retração | Curado na lista. A batida atribuída ao dia é condição de permanência. `app/escala/services/cadastro_realidade.py:1365-1379`, `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380` |
| B4 — Horizonte temporal divergente | Curado para o insumo posterior ao desligamento nas cargas unitária e em lote. `app/ponto/supra_juiz.py:231-235`, `app/escala/services/cadastro_realidade.py:1355` |
| B5 — Consulta cadastral por dia na C14 | Curado no ramo posterior. O carregamento é agrupado por empresa e o juiz recebe as marcas carregadas. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:198-203` |

Reexecução independente dos cinco contraexemplos [nao verificado].

## 4. D9 — Escritor, contador e travas

**A complementação é uma porta canônica.** Está no módulo proprietário da Pauta, utiliza `_trilha` e `lavrar` e executa a alteração dentro de `transaction.atomic`. `responder` também passa por `escrever`. `app/pautas/services.py:203-241,424-429`

Quando bem-sucedida, preserva:

- Identificador, âncora, autoria, destinatário e leitura, pois altera somente texto e prazo. `app/pautas/services.py:223-224`
- Reconhecimento pelo contador cadastral, mediante inclusão do texto posterior no seletor. `app/chamados/services/fabrica_da_celula.py:329-345,371-382`
- Recálculo do contador departamental de não lidas e atrasadas. `app/pautas/services.py:227,399-412`

### Ordem das travas

| Caminho | Ordem |
|---|---|
| Fábrica O50/O143 | Colaborador → alteração ou criação da pauta → contador. `app/chamados/services/fabrica_da_celula.py:402-429` |
| DP marca lida ou feita | Pauta → contador. `app/pautas/services.py:244-259,273-293` |
| Sistema marca feita ou autor cancela | Pauta → contador. `app/pautas/services.py:296-338` |
| Escrita manual e resposta | Criação → contador. `app/pautas/views.py:72-83,109-115`, `app/pautas/services.py:203-241` |
| Agrupador E4B | Contador DP → âncoras de competência → criação. `app/chamados/services/fecho_runtime.py:105-142` |

Duas fábricas concorrentes para o mesmo colaborador ficam serializadas pela trava da linha antes da seleção. A garantia vale para os caminhos que cooperam com essa trava. `app/chamados/models.py:3239-3249,3301-3306`, `app/chamados/services/fabrica_da_celula.py:402-422`

A escrita manual aceita texto e âncora livres. A reserva do prefixo cadastral já consta como dívida congelada. `app/pautas/views.py:72-82`, `app/docs/BACKLOG.md:2777`

### Selo da fábrica

A mordida original foi preservada. O selo continua exigindo trava, juiz e escrita em ordem, dentro do bloco atômico. Conserva as contraprovas antigas e rejeita chamadas diretas a `save`. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:205-264,338-399`

A c19 apertou o ramo complementar. Exige a chamada diretamente na condição que determina se haverá criação. A seleção da âncora e a obrigatoriedade das duas novas guardas continuam descobertas pelo selo estrutural. T16 protege as guardas funcionalmente. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:212-264`, `app/escala/tests/test_o143_batida_sem_vinculo.py:502-556`

## 5. D10/D11 — C14, horizonte e consumidores

A C14 exige uma batida apurável atribuída ao dia pela carga atual. O mesmo corte temporal chega à carga unitária e à coletiva, que excluem marcas posteriores a `agora`. `app/ponto/supra_juiz.py:229-243`, `app/escala/services/cadastro_realidade.py:1355-1379`, `app/ponto/turnos.py:3158-3160`

Para quem permanece ativo, uma C14 ordinária desaparece quando a batida é retirada ou o vínculo passa a cobrir o dia. Os critérios ordinários do juiz de dono conservam sua precedência. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380`, `app/ponto/management/commands/e6_oraculo.py:102-115`

O horizonte demonstrado é o do fato posterior. As consultas de oráculo e turnos mantêm suas respectivas janelas. `app/ponto/management/commands/e6_oraculo.py:154-173`

| Consumidor | Efeito |
|---|---|
| Teto/C9 | Pode corrigir o dono de BATIDA para CADASTRO. Publica snapshot diagnóstico. `app/ponto/services/teto_na_lista.py:68-86,110-116` |
| CXR/C12 | Pode corrigir o dono do item do motor. Publica snapshot diagnóstico. `app/ponto/services/cxr_na_lista.py:79-103,142-148` |
| Censo de fase | Pode corrigir o dono em C10. A decisão de cura ocorre antes da composição desse dono. `app/ponto/management/commands/censo_fase_12x36.py:268-302` |
| Férias com batida | Pode corrigir a coluna de dono do relatório. `app/ferias/management/commands/listar_ferias_com_batida.py:41-70` |

Essas mudanças são coerentes com a precedência cadastral do juiz quando existe o fato posterior atribuído. A quantidade de ocorrências efetivamente alteradas em produção está [nao verificado].

**Dinheiro, retenção e exportação**

- C5 e C11 recebem o horizonte e seus universos excluem desligados. `app/escala/services/cadastro_realidade.py:169-175,202,538-541,573-593`
- A retenção utiliza diretamente o insumo de defeito de folga. `app/folha/portas_retencao.py:375-388`
- O caminho da lavra grava snapshot e pauta. O teste do acervo compara integralmente fechamento mensal, exportação Domínio e células. `app/escala/management/commands/lavrar_previsto_cego.py:45-57`, `app/escala/tests/test_o143_batida_sem_vinculo.py:558-578`
- PDF diagnóstico e CSV do E6 podem apresentar os rótulos e donos alterados. `app/escala/services/cadastro_realidade.py:1493-1496`, `app/ponto/management/commands/e6_oraculo.py:396-399,460-469`

Impacto monetário, retenção incorreta ou alteração do TXT entregue em produção [nao verificado].

## 6. D12/T14 — Consultas

T14 mede a execução da lista nas seguintes expansões.

| Pessoas | Dias por pessoa | Ocorrências |
|---:|---:|---:|
| 2 | 1 | 2 |
| 2 | 3 | 6 |
| 3 | 3 | 9 |

As expansões exigem exatamente o número inicial de consultas e conferem o dono publicado. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

A prova abrange a lista inteira do cenário, com uma empresa, vínculos 6x1 e leitura do esmeril substituída. Constância para composição heterogênea da frota [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:93-95,409-438`

No ramo da C14 posterior, a carga coletiva evita a consulta individual por dia. Outros ramos ainda podem consultar folga, turnos e batidas soltas. `app/ponto/supra_juiz.py:238-253`, `app/ponto/management/commands/e6_oraculo.py:198-213`

## 7. Selos existentes e mutantes

As três adequações anteriores conservam a mordida original.

| Selo | Conferência |
|---|---|
| Fábrica | Conserva as contraprovas de ordem, argumentos, atomicidade e saídas antecipadas. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:338-399` |
| O66 | Conserva os resultados de furo, retração e classe T4.2. O dublê acrescenta atribuição das marcas e horizonte. `app/chamados/tests/test_o66_classe_c_memoria.py:110-135,283-308` |
| Teto | Conserva a falha na segunda consulta, a saída com erro e a ausência de resultado parcial. `app/ponto/tests/test_col129_teto_vira_lista.py:126-137` |

O E4 conserva a escrita única e acrescenta a recusa explícita de complementação ordinária. O dublê do beco exige o mesmo `agora`. `app/chamados/tests/test_e4_c20.py:81-109`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:112-119,234-241`

### Placar da c19

| Mutante | Falhas informadas | Mordida material esperada |
|---|---:|---|
| M15a | 2 | Entrega perdida após UPDATE de zero linhas. |
| M15b | 3 | Fechamento ordinário impede a nova entrega. |
| M15c | 1 | Pauta posterior sem prazo impede a entrega. |
| M16a | 1 | Objeto desatualizado imediatamente antes da trava. |
| M16b | 2 | Diagnóstico superado após reativação. |

`x_5_placar.txt:3-7`, `app/escala/tests/test_o143_batida_sem_vinculo.py:480-500,540-556`

As falhas informadas correspondem aos testes funcionais que devem matar cada mutante. A mensagem exata de cada asserção e sua execução independente estão [nao verificado]. [nao verificado]

A morte efetiva dos oito mutantes da c17 permanece [nao verificado]. O placar fornecido nesta volta contém os cinco mutantes acima.

## 8. Fila

1. Corrida inversa. O DP pode fechar pelo identificador uma pauta recém-complementada usando a apresentação anterior. `app/pautas/views.py:101-104`, `app/pautas/services.py:273-290`
2. Pauta residual após correção posterior à entrega. A lista elimina a C14 e a lavra vazia deixa a pauta existente. `app/escala/services/cadastro_realidade.py:1378-1379`, `app/escala/management/commands/lavrar_previsto_cego.py:60-64`
3. A complementação preserva `lido_em`. A necessidade de reacender a condição de não lida está [nao verificado]. `app/pautas/services.py:223-227,409-412`
4. Apertar o selo da seleção complementar para garantir a mesma âncora e a obrigatoriedade das guardas novas. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-264`
5. Medir consultas nos consumidores unitários e na composição heterogênea da lista. `app/ponto/supra_juiz.py:205-235`, `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`
6. Recuperar a certificação RED e o placar dos oito mutantes da c17. [nao verificado]

## Parecer final

O dado fornecido registra controle de **403 testes verdes**, RED com seis falhas em T15/T16 e volta integral de **21.096 testes, zero vermelhos e Ruff zero**. `x_5_placar.txt:1-2`, `x_6_volta.txt:1` [nao verificado]

Os dois bloqueios específicos da c18 foram curados. A entrega do fato posterior ainda apresenta os dois contraexemplos apontados neste laudo. `app/chamados/services/fabrica_da_celula.py:405-429`

Verificação exclusivamente por leitura, sem subagentes, execução de testes ou alteração de arquivos. Uma janela de 130 linhas ultrapassou o limite aproximado solicitado. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:271-400`

A identidade Git da cópia, indisponível como repositório, e a incidência dos bloqueios em produção estão [nao verificado].

## 20/12 20:59 · sessao 2e5a4a4ccb22 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: lacuna | proximo: fechar o RED e medir o delta funcional de D7 sobre a main | onde: app/ponto/propositor.py:365

# BRIEF — DIA-DA-BATIDA-JUIZ-UNICO — jan4

**Papel:** Codex construtor, em cópia da main HEAD. A INTERVALO está fechada sem pouso e a DIA ocupa a primeira posição da raia PRODUTO, respeitada a precedência dos instrumentos. `app/docs/CORTES.md:920`, `app/docs/BACKLOG.md:8-9,2025`.

A identidade do HEAD informado [nao verificado]. A cópia disponibilizada não contém metadados Git.

## 1. Escopo decidido pela medida

**D7 é o único item remanescente como obrigação estrutural.** A saída de D2–D6 está registrada expressamente no RELATO. A sonda x_3 encerra D1. `app/docs/RELATO.md:801`, `x_3_sonda_2012d.md:8`.

A jan4 fica limitada à conferência e à retirada da derivação própria de dia em `dia_posicional_completo`, condicionada à prova pela regra. O delta produtivo dessa troca permanece [nao verificado]. `app/ponto/propositor.py:341-369`, `app/docs/CORTES.md:788-791`.

### Medida por competência

Valores em **colaboradores/dias de fato**, conforme as sondas fornecidas. Reprodução independente em produção [nao verificado].

| Item | 10/2026 | 11/2026 | 12/2026 | Natureza da medida |
|---|---:|---:|---:|---|
| D1 | 0/0 | 0/0 | 0/0 | Parcial encontrado após completar a auditoria. |
| D2 | 508/5.009 | 533/4.126 | 496/4.007 | Chamados persistidos. |
| D3 | 525/4.941 | 566/4.965 | 527/5.454 | Disputas com fato. |
| D3 | 176/682 | 265/1.080 | 367/1.958 | Órfãos regularizáveis. |
| D4 | 12/360 | 12/372 | 12/360 | Limite potencial de exposição em dias de calendário. |
| D5 | 0/0 | 0/0 | 0/0 | Efeito produtivo direto. |
| D6 | 510/4.625 | 547/4.461 | 491/4.408 | Perguntas de hora. |
| D6 | 0/0 | 0/0 | 0/0 | Mudança de veto encontrada. |
| D7 | 181/451 | 184/396 | 325/647 | Turnos abertos. |
| D7 | 34/105 | 19/31 | 16/36 | Dias completos pelo coletor atual. |
| D7 | 189/829 | 189/729 | 325/1.077 | Janela do reconciliador. |
| D7 | 35/169 | 18/49 | 17/56 | Janela vetada pelo coletor atual. |

Fonte: `x_2_sonda_2012b.md:23-48`, `x_3_sonda_2012d.md:8`.

Em D7, os minutos previstos dos turnos abertos são 182.786, 175.528 e 310.381, respectivamente. Minutos efetivamente corrigidos, exportações comprovadamente erradas e diferença funcional entre os coletores permanecem [nao verificado]. `x_2_sonda_2012b.md:33-50`.

## 2. ENTRADA-DE-OBRA e MENOS-E-MAIS

Aplicar as perguntas de entrada, a saída simples existente, o corte de dez colaboradores e a separação por dono da L-099. `CLAUDE.md:159-180,233-237`, `app/docs/CORTES.md:752,862-865,922`, `app/docs/LEIS.md:124`.

| Item | Decisão e destino |
|---|---|
| **D1** | **SAI.** Os 530 atos auditados e as 381 pendências classificadas resultaram em zero parciais nas três competências. Defeito estrutural residual segue ao ESMERIL. `x_3_sonda_2012d.md:8`, `app/ponto/services/veredito_celula.py:490-535`. |
| **D2** | **SAI.** A exposição foi medida, mas o envio indevido de push permanece [nao verificado]. A classe histórica tem dona, O-OUTBOX-PUSH-ANTES-DO-COMMIT. `app/docs/BACKLOG.md:2251`, `app/ponto/management/commands/detectar_ausencias.py:790-799`. |
| **D3** | **SAI.** A regularização do acervo cabe à porta existente. Os três casos sem âncora forte seguem em lista ao DP, pela L-099. A proteção transacional dos transportes vai à O-OUTBOX. `app/chamados/services/disputa_emissao.py:845-893,2054-2086`, `app/chamados/services/pergunta_no_app.py:275-297`. |
| **D4** | **SAI.** Os 12 colaboradores por competência representam exposição potencial. Ocorrência efetiva [nao verificado]. A restauração da instância era condição da atomicidade introduzida na jan3. Saldo estrutural ao ESMERIL. `app/ponto/services/veredito_celula.py:513-524`, `app/colaboradores/signals.py:86-102`. |
| **D5** | **SAI como construção.** A fábrica existente atende à regra. A prova pela porta real acompanha a obra que voltar a exercer esse caminho. `app/chamados/services/fabrica_da_celula.py:180-222`. |
| **D6** | **SAI.** Zero casos elegíveis encontrados. Cobertura do ramo legado fica no ESMERIL, vinculada à futura alteração da testemunha. O produtor atual já impede pergunta de hora sem dia forte. `app/chamados/services/materializacao.py:913-929`, `app/chamados/tests/test_plantio_noturno_mais1.py:198-208`. |
| **D7** | **FICA como obrigação estrutural.** Existe juiz canônico para a pergunta. Retirar o cálculo próprio do leitor pertence à própria DIA. Qualquer cura adicional depende da medida do delta. `app/ponto/propositor.py:341-369`, `app/ponto/turnos.py:3027-3055`, `app/docs/CORTES.md:788-791`. |

### Apetite da jan4

Teto proposto para este contrato **uma fatia, um sítio de derivação, uma volta construtora**. O teto específico anterior da jan4 [nao verificado]. A exigência do teto escrito já consta do corte vigente de entrada. `app/docs/CORTES.md:922`.

## 3. Arquivos da construção

| Arquivo | Intervenção |
|---|---|
| `app/ponto/propositor.py:341-369` | Fazer `dia_posicional_completo` consumir a atribuição canônica por PK do juiz existente. |
| `app/chamados/tests/test_turno_aberto_veto_posicional.py:17-60` | RED de pertencimento na virada, controles de veto e furo real. |
| `app/core/tests/test_medida_turno_do_par.py:131-132,229,287,518-550` | Registrar a diminuição real da catraca e a composição restante. |
| `app/ponto/tests/test_contract_no_batida_date.py:313-314,410,432-437` | Retirar do inventário a ocorrência efetivamente eliminada pelo código. |

**Leitor a conferir:** `app/chamados/reconciliador.py:90-116`, que exige a completude posicional pelo dia de cada turno aberto.

**Autoridade:** `app/ponto/turnos.py:3027-3055`. Consumir `dia_das_batidas`, selecionando as PKs pertencentes ao dia consultado. Preservar ordenação, slots e o caráter conservador da segunda opinião. `app/ponto/propositor.py:277-338`.

## 4. Zonas invioláveis

- `app/ponto/motor_calculo_v2.py` permanece fora dos arquivos da jan4. Qualquer intervenção exige o **! de Ronald** correspondente ao sítio e à regra. O aval dos 14 sítios da dívida possui escopo delimitado. `CLAUDE.md:118-139`, `app/docs/CORTES.md:788-791,850-855`.
- Preservar batida de chão, seus escritores, CPF e nome completo, convenção de fuso, fonte única da grade, DNA congelado da célula e universo de batidas apuráveis. `CLAUDE.md:118-139`.
- Preservar as regras de cálculo, vínculos, escalas e gravado de competência exportada. `CLAUDE.md:118-139`, `app/docs/CORTES.md:791,922`.

D7 pode ser executado integralmente fora do motor. `app/ponto/propositor.py:341-369`, `app/ponto/turnos.py:3027-3055`.

## 5. RED-CERTO

Escrever os casos antes da alteração, demonstrar o vermelho na main pela asserção da regra e obter controle verde após a cura. Neutralizar na preparação as guardas que possam produzir falso verde. `CLAUDE.md:20-21,37-45`, `app/docs/PROMPTS.md:3224-3225`.

### Casos da jan4

| Caso | Resposta exigida |
|---|---|
| R7a — saída da véspera | Uma saída civilmente às 07h de D, reclamada pelo turno de D−1, não completa os slots de D. |
| R7b — pertencimento na virada | Uma marca reclamada pelo turno de D é selecionada pelo dia atribuído pelo juiz, inclusive quando ocorrida em D+1. |
| C7a — controle completo | Dia diurno posicionalmente completo continua derrubando a premissa do turno aberto. |
| C7b — furo real | Turno realmente incompleto conserva a cobrança. |
| C7c — conservador | Caso noturno ambíguo e caso sem dia conservam o comportamento previsto. |
| C7d — universo | Marca retratada permanece fora do universo apurável. |

Preparar as marcas e os turnos pela produção real, conferir o mapa de PKs e exercer o consumidor do reconciliador. `app/ponto/turnos.py:3027-3055`, `app/ponto/propositor.py:277-369`, `app/chamados/reconciliador.py:90-116`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:49-60`.

Alcançabilidade e execução dos novos REDs [nao verificado].

### REDs retirados da jan4

- R1–R4, relativos ao rollback do Resolver e dos avisos, acompanham a questão transacional da O-OUTBOX e a eventual retomada de D1. `app/ponto/services/veredito_celula.py:490-535`, `app/docs/BACKLOG.md:2251`.
- R5 acompanha o saldo de D4 no ESMERIL. `app/colaboradores/signals.py:86-102`.
- R6 acompanha a cobertura legada de D6. `app/chamados/services/materializacao.py:913-929`.

A presença do arquivo novo da jan3 `test_guarda_f6_dia_julgado.py` na base da construção [nao verificado]. Ele não foi localizado na cópia consultada.

## 6. Mutantes

Substituições literais propostas para a implementação de D7.

| Mutante | Troca | Prova |
|---|---|---|
| M1 | `dias.get(b.pk) == dia` → `_tzp.localdate(b.timestamp) == dia` | R7a/R7b |
| M2 | `dias.get(b.pk) == dia` → `b.pk in dias` | R7a |
| M3 | `return bool(r['confiavel'] and r['furo_tipo'] is None)` → `return True` | C7b/C7c |
| M4 | `return bool(r['confiavel'] and r['furo_tipo'] is None)` → `return False` | C7a |

Sítio e controles. `app/ponto/propositor.py:365-369`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:49-60`.

P1–P3 do laço original seguem à O-OUTBOX, P4 sai com D1, P5 acompanha D4 e P6 acompanha D6. `app/ponto/management/commands/detectar_ausencias.py:790-799`, `app/chamados/services/disputa_emissao.py:2054-2086`, `app/ponto/services/veredito_celula.py:513-524`, `app/chamados/services/materializacao.py:913-929`.

Morte dos mutantes [nao verificado].

## 7. F4 e catraca no mesmo rebase

O RELATO atribui expressamente F4 ao registro da catraca no rebase. A volta jan3 apresentou seis vermelhos decorrentes da baixa de 47 para 46 derivações. `app/docs/RELATO.md:1193,1315`.

A leitura executou o censo AST real em memória, sem escrita, sobre 804 arquivos. A substituição lexical simulada da ocorrência-alvo confirmou:

| Contador | Antes | Simulação |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações de dia | 47 | 46 |
| B1 | 44 | 43 |
| B2 | 165 | 164 |
| Ocorrência em `dia_posicional_completo` | 1 | 0 |

A única retirada foi a derivação B1 de `ponto/propositor.py::dia_posicional_completo`. A identidade do conjunto restante foi conservada na simulação. `app/core/medida_turno_do_par.py:335-445`, `app/core/tests/test_medida_turno_do_par.py:518-550`.

Os valores esperados dos dois `id_restante` não constam do envelope transcrito. Sua igualdade literal permanece [nao verificado].

**Portão da volta:**

- Remedir pela função real depois da implementação, retirando exclusivamente as ocorrências extintas.
- Atualizar números, sítios e ocorrências no mesmo rebase. `app/core/tests/test_medida_turno_do_par.py:131-132,229,287,518-550`.
- Preservar as provas históricas de F4. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-184`, `app/ponto/tests/test_selo_f4_universo_do_dia.py:68-119`, `app/chamados/tests/test_selo_f4_fatia4.py:87-153`.
- Exigir RED-CERTO, mutantes mortos, volta e inteira verdes sobre a mesma base. `app/docs/PROMPTS.md:3224-3225`, `CLAUDE.md:307`.

A catraca da implementação futura e a suite da jan4 permanecem [nao verificado]. [nao verificado]

## 8. LEI-AKITA

`LEI-AKITA: origem=propositor.dia_posicional_completo, testemunha=turnos.dia_das_batidas, RED=test_turno_aberto_veto_posicional.py, quem-mais-le=chamados.reconciliador, juizes novos=0, padrao=juiz unico`

`CLAUDE.md:10-24,58-65`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`.

**Lacuna final:** falta o delta funcional de D7 nas competências 10/11/12 para autorizar eventual cura adicional pela medida. A conferência estrutural da catraca tem alvo delimitado e verificável na cópia. `app/docs/CORTES.md:752,788-791`, `x_2_sonda_2012b.md:64`.

Nenhum arquivo foi criado, alterado ou apagado nesta leitura. O brief foi entregue em texto, conforme a restrição da tarefa.

## 20/12 20:58 · sessao 20c8f5b34dd2 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: pergunta | proximo: corte Ronald sobre antecipacao parcial da ORDEM-CADASTRO-CELULA, medir alcance e fixar teto | onde: app/docs/BACKLOG.md:2217

## 1. Fronteira entre as obras

**O redesenho integral de x_1 exige antecipar uma parte da ORDEM-CADASTRO-CELULA.** A parte necessária é adquirir todas as Empresas pertinentes na origem dos atos compostos, antes das travas de vínculo e célula, com releitura dos objetos. Essa intervenção consta expressamente da obra programada para depois do pouso. `app/docs/BACKLOG.md:2217`

Corrigir somente o calendário deixaria outras entradas com aquisição tardia de Empresa.

| Origem | Evidência na cópia |
|---|---|
| Salvar calendário | Trava vínculo e células antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário do vínculo | Grava o vínculo antes de sincronizar a fotografia. `app/colaboradores/services/vinculo.py:490-493` |
| Restaurar snapshot | Trava vínculos e células antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| Fechar e reabrir vigência | Grava vínculos antes da regeneração. `app/colaboradores/services/vinculo.py:668-692,757-780` |
| Propagar template | Percorre vários vínculos dentro do ato composto. `app/escala/services/cadastro_tipo.py:341-372` |

A antecipação mínima pode preservar D1, que exige somente a trava adicional de Empresa na regeneração sem cobrança viva. A ordenação integral dos Colaboradores por PK pertence ao restante da obra posterior. `app/docs/RELATO.md:745-746` `app/docs/BACKLOG.md:2217`

### Leis candidatas

- LEI-AKITA 1, 2, 6 e 7 determinam cura na origem, autoridade única e correção do defeito estrutural. A precedência entre as duas obras continua sem autorização para mudança. `CLAUDE.md:11-28`
- L-099 identifica o dono estrutural da cura. L-113 estabelece o tratamento da competência exportada. Ambas deixam a ordem de execução das obras em aberto. `app/docs/LEIS.md:124,160-161`
- O aval original exige migração integral dos consumidores. A ordem posteriormente registrada reserva a intervenção transversal para depois do pouso. `app/docs/BACKLOG.md:2552,2217`
- A LEI-PELO-CODEX (b) exige respeitar a ordem viva e os limites do corte Ronald. `CLAUDE.md:204-211`

**Pergunta ao Ronald**

Autoriza **(A)** antecipar exclusivamente a aquisição de Empresa e a releitura nas origens compostas para a m10, preservando D1 e deixando a ordenação integral dos Colaboradores para depois, ou **(B)** inverter a precedência e executar primeiro a ORDEM-CADASTRO-CELULA?

- **A** exige intervenção nas bordas compostas e certificação dos cinco bloqueios de x_2.
- **B** exige executar o contrato integral da f1 e reconciliá-lo com o selo c30 antes de retomar a COMPETENCIA-PAGA. `app/docs/BACKLOG.md:2217` `app/docs/RELATO.md:745`

Custo em horas de ambas as opções [nao verificado].

## 2. ENTRADA-DE-OBRA (2)

### Medições encontradas

| Medida | Resultado registrado | Fonte |
|---|---|---|
| Alcance da marca de pagamento da competência 10 | 620 colabs mudariam de estado, 1.134 chamados vivos sairiam da cobrança. Cadastro simulado em memória. | `app/docs/RELATO-ARQUIVO.md:45711` |
| FURO4, sombra de 90 dias | 73 ausências posteriores à entrega, 50 aprovadas na competência 09. | `app/docs/BACKLOG.md:2552` `app/docs/RELATO.md:13758` |
| Estoque histórico da pauta do beco | 135 dias de 31 colabs na 09 exportada, 140 dias de 35 colabs na aberta. | `app/docs/RELATO-ARQUIVO.md:47855` |
| Impacto m4 | Zero alterações de limite, corte ou empresa encontradas em 120 dias de trilha incompleta. Universo de 562 ativos, quatro empresas. | `app/docs/RELATO.md:1557` |
| Competência 10, empresas 2 e 3 | 96 colabs com diferença entre 597 gravados, 58 sem fechamento. Valor efetivamente pago fora do sistema desconhecido. | `app/docs/RELATO.md:14261` |
| ORDEM-CADASTRO-CELULA | 15 colabs, 106 dia-colab contrafactuais, pertencentes à f1. | `app/docs/BACKLOG.md:2217` |

**Lacuna:** colabs e dias efetivamente atingidos pelos cinco bloqueios m9, minutos por competência e dinheiro exportado errado [nao verificado].

### Sonda mínima pendente

Em sombra, usando as funções reais e a janela da competência do fato:

1. Medir divergências das guardas K6, K9 e K10 por empresa, competência e colaborador. Repetir a medida contratual com o cadastro real, destino dos chamados e hash intacto da 09. `app/folha/export.py:668-740` `app/docs/CORTES.md:652`
2. Medir o universo exposto por `alcance_celulas_geradas`, pelo juiz real do beco e por `turnos_do_colab` no abandono. Contabilizar separadamente as filhas legadas cuja identidade histórica seja indeterminada. `app/ponto/services/cadastro_futuro.py:20-35` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-111` `app/ponto/management/commands/marcar_abandono_provisorio.py:51-71`
3. Medir as diferenças por rubrica com `q1_vigente_x_gravado` e a leitura existente de devido versus pago, classificando as causas. `app/folha/services/vigia_txt.py:207-271` `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98-142`

Incidência histórica das corridas concorrentes [nao verificado]. A trilha disponível nas medições anteriores tem cobertura incompleta. `app/docs/RELATO.md:1557`

Entregar tabela de classe, competência, colabs únicos, dias únicos, minutos e dinheiro exportado errado. Aplicar a estratificação e o limite da ENTRADA-DE-OBRA à medida resultante. `app/docs/CORTES.md:752,759`

## 3. Apetite e próximo despacho

O corte ENTRADA-COM-APETITE-V2 já exige teto escrito no contrato das obras vivas na próxima colheita do verificador. O teto contratual desta obra [nao verificado]. `app/docs/CORTES.md:922` `app/docs/BACKLOG.md:2552`

**Construtor m10 pendente do corte de ordem, da medida e do teto.** `CLAUDE.md:204-225` `app/docs/CORTES.md:922`

A cópia lida ainda consulta a lavra antes do atomic e compõe K9 diretamente com K6. A correspondência integral com a m9 `f309e69d1` está [nao verificado]. `app/ponto/portas/celula.py:248-267` `app/folha/export.py:728-740`



## 20/12 20:58 · sessao 5bd4c272fe83 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · leitura · origem=Code

RESUMO: pronto | proximo: reproduzir os dois REDs no instrumento existente e segurar mi7 | onde: app/docs/BACKLOG.md:1840

## 1. O que o instrumento faz hoje

**O deploy encerra a convivência de versões, mas permite que ela aconteça durante a publicação.** `bin/deploy.sh:4-14,298-353`.

| Componente | Comportamento atual |
|---|---|
| Publicação | O bind-mount expõe os arquivos novos enquanto os módulos antigos permanecem residentes. `bin/deploy.sh:4-14` |
| Precedente | O BUG 110 documenta exatamente um `TypeError` por incompatibilidade de assinatura entre chamador e juiz. `bin/deploy.sh:10-14` |
| Reload conjunto | HUP nas três cascas, com espera pela saída dos PIDs antigos. As requisições em curso podem terminar durante a troca. `bin/deploy.sh:302-353` |
| Portões | Conferência de migrations, estáticos, prova de casca e selo de reciclagem antes do HUP. `bin/deploy.sh:153-217,249-296` |
| Prova posterior | Executa `django.test.Client` em processo próprio, depois do reload. `bin/deploy.sh:373-397` |

O `--reload-copia` encurta a janela desde o BUG 143. A própria cadeia ainda executa operações entre a cópia e a chamada ao deploy. `bin/molde_fatia/cadeia.sh:36-49`.

### Limitação do selo existente

`bin/import_tardio_contra_o_ar.py`:

- Obtém o commit publicado pelo `deploy.stamp` ou `COMMIT_NO_AR`. `bin/import_tardio_contra_o_ar.py:45-55`.
- Localiza imports tardios mediante AST e consulta os arquivos históricos com `git show`. `bin/import_tardio_contra_o_ar.py:64-81,141-147`.
- Compara a existência dos símbolos no módulo histórico. `bin/import_tardio_contra_o_ar.py:101-130,164-202`.

A assinatura antiga possui `validar_pergunta`, porém desconhece `motivo_implausivel`. A existência do símbolo satisfaria a comparação atual. Há ainda um agravante específico: o checador pula módulos que exportam `__getattr__`, como `validacao.py`. `app/chamados/services/validacao.py:705-707,1282-1290`, `bin/import_tardio_contra_o_ar.py:187-190`.

O selo de host comprova que acusa um símbolo historicamente ausente mediante `COMMIT_NO_AR`. O contador posterior reconhece `ImportError`, deixando o `TypeError` dessa classe fora da contagem. `bin/tests/test_import_tardio_contra_o_ar.sh:33-44`, `bin/importerror_na_janela.sh:34-49`.

## 2. Menor cura na origem — MENOS-E-MAIS

**Primeira candidata: preservar a compatibilidade dos contratos durante a publicação, usando o deploy existente.** `bin/deploy.sh:10-14,302-353`, `CLAUDE.md:175-180`.

A janela começa na primeira escrita sobre o bind-mount e termina quando os workers antigos efetivamente saem. Antecipar o HUP reduz a exposição. Uma requisição anterior ao HUP ainda pode alcançar um import tardio durante a drenagem. `bin/deploy.sh:4-14,302-353`.

A solução mínima a conferir é publicar em duas etapas:

1. Publicar primeiro os módulos fornecedores, com a assinatura compatível e os símbolos novos disponíveis, preservando as chamadas antigas. A exigência de motivo deve continuar centralizada no escritor. `app/chamados/services/validacao.py:705-707,794-810`, `app/docs/BACKLOG.md:1143`.
2. Depois da substituição comprovada dos workers, publicar os consumidores novos pelo mesmo deploy. `bin/deploy.sh:330-353`, `app/docs/LEIS.md:135`.

A viabilidade integral dessa divisão, incluindo dependências transitivas e retorno à versão anterior, permanece [nao verificado].

**Quanto ao instrumento:** completar o selo existente com a verificação de compatibilidade dos argumentos efetivamente passados e dos símbolos utilizados é uma extensão candidata. Comparar assinaturas por igualdade produziria acusações até por acréscimos opcionais compatíveis. A comparação precisa demonstrar que a chamada nova cabe na assinatura anterior. `bin/import_tardio_contra_o_ar.py:64-81,101-130`, `app/chamados/services/validacao.py:705-707`.

Isso detecta a incompatibilidade. A garantia geral contra misturas arbitrárias exigiria que cada processo lesse uma geração estável de código até sua saída. A existência de uma solução assim na infraestrutura atual está [nao verificado].

Pela MENOS-E-MAIS, testar primeiro o fracionamento compatível evita abrir outro mecanismo de publicação. `CLAUDE.md:175-180`, `app/docs/CORTES.md:922`.

## 3. A P14 pode pousar já?

| Opção | Veredito e custo |
|---|---|
| Mi7 integral + deploy imediato | **Bloqueia.** A janela continua aberta durante a publicação e a drenagem. `bin/deploy.sh:298-353` |
| Fornecedores primeiro, consumidores depois | Candidata à saída existente. Custa dois pousos, provas de compatibilidade e ordem inversa no retorno. A segurança da transição está [nao verificado]. |
| Chamador tolerante ao módulo antigo | Possível mediante tratamento explícito de capacidade anterior, com recusa segura da confirmação implausível e resolução antecipada dos símbolos antes de escrever. A compatibilidade funcional está [nao verificado]. |
| Reload antes de qualquer requisição | O HUP atual mantém atendimento e permite concluir requisições em curso. Uma porta existente que assegure exclusão integral de requisições antes da publicação está [nao verificado]. `bin/deploy.sh:302-311` |
| `--restart` | Exige motivo, recusa com cron em curso e pode interromper atendimento. A batida de chão é inviolável. `bin/deploy.sh:66-76,308-322`, `CLAUDE.md:120-121` |

**Proibitivo para a tolerância:** simplesmente retirar o argumento novo permitiria novamente a confirmação sem motivo pelo escritor antigo. Reutilizar indiscriminadamente a declaração textual antiga também manteria `confirmar_implausivel=True`. `app/chamados/services/validacao.py:794-810`, `app/chamados/services/declaracao_texto.py:747-749`.

**Veredito:** segurar o pouso da mi7 até a prova da saída compatível. O teto contratual também segue [nao verificado]. `CLAUDE.md:162-167`, `app/docs/CORTES.md:922`.

## 4. Dono e cláusula pétrea

| Caminho | Dono da construção |
|---|---|
| `bin/import_tardio_contra_o_ar.py` | Codex, conforme a lista fechada. `bin/codex_pergunta.sh:345-359` |
| `bin/tests/test_import_tardio_contra_o_ar.sh` | Opus, por nomear exclusivamente `deploy.sh` dentre os itens pétreos. `bin/tests/test_import_tardio_contra_o_ar.sh:14,28`, `bin/codex_pergunta.sh:351-357` |
| `bin/deploy.sh` | Opus, residual expressamente excluído do Codex. `CLAUDE.md:297-300` |

Todo diff que toca a pétrea exige mão única, opus final completo e `APROVA-DIFF`. `CLAUDE.md:301-303`.

O destino é **EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO**, cujo pouso próprio já está registrado. O vizinho DEPLOY-RESPAWN-SEM-PORTAO permanece responsável pelo renascimento de workers após crash ou timeout, ainda com frequência por medir. `app/docs/BACKLOG.md:1840,2580`.

## 5. REDs pelas portas reais

### RED 1 — assinatura incompatível

1. Em processo isolado com a versão anterior, fazer GET autenticado em `chamados:conferir_data_pergunta`. O import de `validacao` antecede a guarda do método HTTP. `app/chamados/urls.py:19`, `app/chamados/views.py:1343-1349`.
2. Preservar o módulo residente e disponibilizar o chamador mi7. Fazer POST de validação inline com gestor autorizado e pergunta plausível. A porta chega a `acao_validar_pergunta`. `app/chamados/views_cobrar.py:154-162,226`.
3. Resultado esperado no código incompatível: `TypeError` ao passar `motivo_implausivel` ao escritor antigo. `app/chamados/services/acoes_disputa.py:25-31` (mi7, anexo x_2), `app/chamados/services/validacao.py:705-707`.

Repetir pelo Resolver, com `acao_f1a=validar_hora`, alcançando o segundo chamador. `app/ponto/views.py:3583-3596`, `app/ponto/services/veredito_celula.py:310-316` (mi7, anexo x_2).

### RED 2 — símbolo ausente

1. Fazer POST em `chamados:validar_inline` com permissão geral, porém fora da área do chamado. A resposta 403 ocorre depois do import de `acoes_disputa` e antes do import de `fio`. `app/chamados/views_cobrar.py:154-162`.
2. Manter `acoes_disputa` residente e carregar `fio` da mi7 pela porta `chamados:fio_colaborador`. `app/chamados/views.py:694-709`.
3. Enviar `acao=aplicar_declaracao_texto`. Espera-se `ImportError` de `acao_aplicar_declaracao_texto`. `app/chamados/services/fio.py:829` (mi7, anexo x_2).
4. Repetir com `acao=regularizar_disputa`, conferindo também os efeitos persistidos, pois `avisar_regularizacao` é importado após materialização e auditoria. `app/chamados/services/fio.py:946-954` (mi7, anexo x_2).

Os controles devem cobrir versão antiga integral, mi7 integral e as duas direções de mistura admitidas pela transição. Conferir validação plausível, recusa sem motivo, trilha antes do plantio e ausência de escrita duplicada. `app/docs/BACKLOG.md:1143`, `app/chamados/services/validacao.py:815-885` (mi7, anexo x_2).

Execução dos REDs, incidência em produção e duração real da janela da P14 [nao verificado].

## Encaminhamento

`PUXA P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO -> EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO: incompatibilidade de assinatura e símbolo durante publicação.` `.claude/skills/fila-e-dossie/SKILL.md:35`, `app/docs/BACKLOG.md:1840`.

Primeiro provar a menor saída pelo deploy existente. O instrumento pousa em ato próprio pela L-105. `app/docs/LEIS.md:133-135`.

## 20/12 20:58 · sessao c7da638bffa2 · - · - · origem=Ronald (tmux)

**D7 permanece como cura estrutural e F4 no mesmo rebase.** A incidência produtiva adicional permanece pendente. D2–D6 saíram pela medida e D1 foi retirado pelo x_3. `app/docs/RELATO.md:801,1193,1315`, `app/docs/CORTES.md:786-793`.

Medição independente executada em memória, sem bytecode nem escrita, pela função real `app/core/medida_turno_do_par.py:335-445`:

| Medida | Main | Substituição lexical simulada |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 47 | 46 |
| B1 | 44 | 43 |
| B2 | 165 | 164 |
| Ocorrência-alvo | 1 | 0 |

Única retirada `ponto/propositor.py::dia_posicional_completo/B1`. Nenhuma adição. Identidades ordenadas restantes e composição iguais. Valores de `id_restante` do envelope [nao verificado].

**Arquivos e casos**

- `app/ponto/propositor.py:341-369` — trocar seleção civil pela autoridade `app/ponto/turnos.py:3027-3055`, por PK, preservando completude posicional e guardas conservadoras.
- `app/chamados/tests/test_turno_aberto_veto_posicional.py:17-60` — RED pela virada, quando saída pertencente ao turno anterior preenche falsamente a régua diurna corrente. Confirmar o mapa real das PKs e preservar controles de dia completo, furo real, sem dia e noturno conservador.
- `app/ponto/tests/test_contract_no_batida_date.py:313-314,391-410` — retirar J efetivamente curado, dívida 30→29. Retirar P apenas se a carga civil também desaparecer.
- `app/core/tests/test_medida_turno_do_par.py:131-132,229,287,480-490,518-550` — registrar baixa, critério, identidade e ocorrência no mesmo commit, preservando os demais registros.

Mutante proposto: `if dias.get(b.pk) == dia` → `if _tzp.localdate(b.timestamp) == dia`. Segundo mutante troca por `if b.pk in dias`, deixando passar marcas da véspera. Execução dos REDs e morte dos mutantes [nao verificado].

O registro vigente confirma abertura da jan4 sobre a main após encerramento da INTERVALO sem pouso. A ordem prioritária das raias continua aplicável. `app/docs/BACKLOG.md:9,2025`. O teto específico da jan4 [nao verificado]. O contrato deve escrevê-lo antes da abertura conforme `app/docs/CORTES.md:922`.

Nenhum acesso ao banco ou modificação de arquivo realizada.

## 20/12 20:58 · sessao 35934b522c30 · - · - · origem=Ronald (tmux)

**Parecer: pergunta de fronteira ao Ronald.**

- A antecipação necessária é somente a aquisição do conjunto de Empresas, em ordem crescente, nas origens dos atos compostos antes de vínculo/célula. A ordenação global dos Colaboradores permanece atribuída à ORDEM-CADASTRO-CELULA, que está expressamente programada para depois desta obra. `app/docs/BACKLOG.md:2216-2217`
- Corrigir apenas o calendário seria insuficiente. A troca do calendário pelo vínculo grava o vínculo antes de chamar a mesma sincronização, inclusive em lote multiempresa sob um único atomic. `app/colaboradores/services/vinculo.py:478-493`, `app/escala/views.py:627-651`
- A restauração de snapshot também adquire vínculo e célula antes da regeneração, sendo alcançável pela recusa de escala. `app/colaboradores/services/vinculo.py:1053-1071`, `app/chamados/services/acoes_chamado.py:127-149`
- L-001/L-002, LEI-AKITA 6, L-099 e L-113 determinam a cura estrutural na origem e a proteção dos valores. A atribuição dessa parcela a uma obra anterior exige resolver a ordem expressa no BACKLOG pelo rito da LEI-PELO-CODEX. `CLAUDE.md:11-25`, `CLAUDE.md:204-211`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:160-161`

**Pergunta proposta:** autoriza antecipar somente Empresa antes das travas nas origens compostas para a m10, preservando D1, ou determina o pouso da ORDEM-CADASTRO-CELULA primeiro? A segunda opção envolve a obra de 15 colabs e 106 dia-colab contrafactuais, com provas próprias. Custo em horas de ambas [nao verificado]. `app/docs/BACKLOG.md:2217`

O teto contratual também precisa ser escrito, conforme corte de aplicação imediata. O teto existente para m10 está [nao verificado]. `app/docs/CORTES.md:922`

## 20/12 20:57 · sessao 4ff8ce449581 · - · - · origem=Ronald (tmux)

### Alcance documentado

| Medição | Evidência |
|---|---|
| 620 colaboradores mudariam de estado e 1.134 chamados vivos sairiam da cobrança ao marcar a competência 10 das empresas 2, 3 e 4 como paga. Cadastro simulado em memória. | `app/docs/RELATO-ARQUIVO.md:45711` |
| FURO4: 73 ausências posteriores à entrega em 90 dias, sendo 50 aprovadas na competência 09. | `app/docs/BACKLOG.md:2552`, `app/docs/RELATO.md:13758` |
| Estoque histórico da pauta do beco: 135 dias de 31 colaboradores na competência 09 exportada e 140 dias de 35 colaboradores na aberta. | `app/docs/RELATO-ARQUIVO.md:47855` |
| Impacto m4: zero alterações cadastrais encontradas na trilha de 120 dias, cuja cobertura é incompleta. Universo de 4 empresas e 562 ativos. | `app/docs/RELATO.md:1557` |
| 13 chamados vivos em análise de competências pagas no col824. | `app/docs/RELATO-ARQUIVO.md:60696` |
| Dias e colaboradores efetivamente atingidos pelos cinco bloqueios da m9, minutos e dinheiro exportado errado. | [nao verificado] |

A sonda mínima deve comparar os leitores pelas funções reais K6/K9/K10, usando a competência do fato, contabilizar colaboradores e dias únicos, separar pelo rótulo e pela causa, e medir deltas de rubrica pelo vigia de TXT existente. `app/folha/export.py:668-740`, `app/chamados/services/vigia_fio.py:839-859`, `app/folha/services/vigia_txt.py:207-271`, `app/docs/CORTES.md:752,759`. A implementação K10 da candidata é descrita em x₂, mas está ausente nesta cópia [nao verificado].

O corte original exige repetir a medida na sombra com cadastro real, destino da cobrança e hash intacto da 09. Surpresa contra 1.134/620 exige PAREI. `app/docs/CORTES.md:652`.

### Apetite

O corte vigente exige teto numérico escrito no contrato, inclusive na revisão da próxima colheita do verificador de obra viva. Sem teto, não abre. `app/docs/CORTES.md:922`. Teto contratual desta obra [nao verificado]. `app/docs/BACKLOG.md:2552`.

Padrão adequado às guardas nas portas de origem: `Policy Enforcement Point`. `app/docs/GLOSSARIO.md:33`.

## 20/12 20:57 · sessao 50366e0d4e6e · - · - · origem=Ronald (tmux)

A seção 3 exige antecipar a parte da ORDEM-CADASTRO-CELULA que adquire Empresa e relê os objetos na origem dos atos compostos, antes das travas de vínculo ou célula. A obra posterior inclui expressamente essa intervenção e mantém o selo D1 sem trava adicional de Colaborador até o pouso da obra atual. `app/docs/BACKLOG.md:2217`

A aquisição de Empresa somente no calendário ou no suplemento deixaria outros caminhos com aquisição tardia:

- `trocar_calendario_de_folga` grava o vínculo antes de sincronizar sua foto. `app/colaboradores/services/vinculo.py:490-493`
- `fechar_vigencia` atualiza os vínculos antes da regeneração. `app/colaboradores/services/vinculo.py:668-692`
- `reabrir_vigencia_impossivel` atualiza antes de regenerar. `app/colaboradores/services/vinculo.py:757-780`
- `reverter_para_snapshot` trava vínculos e células antes da regeneração, em caminho acessível pela recusa do aceite. `app/colaboradores/services/vinculo.py:1053-1071`, `app/chamados/services/acoes_chamado.py:142-152`
- A propagação de template atravessa vários vínculos, exigindo resolver as Empresas do conjunto antes da primeira aquisição subordinada. `app/escala/services/cadastro_tipo.py:341-372`

O corte precisa autorizar precisamente esse recorte de Empresa/releitura nas origens, preservando D1. A ordem integral que inclui todos os Colaboradores continua definida pela obra posterior. `app/docs/BACKLOG.md:2217,2552`

A cópia diverge da m9 fornecida. Ainda há consulta de K9 antes do atomic de regeneração, composição K9 com K6 e selo de custo que exige um callback, sob teto de quatro consultas. `app/ponto/portas/celula.py:248-267`, `app/folha/export.py:730-738`, `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-337`. Os resultados executados na m9 estão [nao verificado].

## 20/12 20:57 · sessao 2d28e4012bd4 · - · - · origem=Ronald (tmux)

- **Ordem:** a DIA abre jan4 sobre a main. INTERVALO encerrada sem pouso, substituído o item 3 do corte anterior. `app/docs/CORTES.md:920`; `app/docs/BACKLOG.md:8-9,2025`.
- **Entrada:** `CLAUDE.md:233-237` exige verificar se já faz, quantos colaboradores/dias afeta e se saída simples resolve. Menos de dez colaboradores sem dinheiro exportado errado vai ao DP. `app/docs/CORTES.md:752,862-865,922` acrescenta medição no laço, dependência de juiz em obra, saídas existentes e teto escrito. Teto específico da DIA [nao verificado].
- **MENOS-E-MAIS:** aproveitar portas existentes, validação na origem e aviso simples. Saldo de cadastro/batida vai ao DP, saldo fora do marco ao ESMERIL. `CLAUDE.md:159-180`; `app/docs/LEIS.md:124`. Push histórico pré-commit tem dona O-OUTBOX, cuja trilha de atos desfeitos inexiste. `app/docs/BACKLOG.md:2251`.
- **Zonas:** motor exige ! literal, batida de chão nunca barrada, escritor único, CPF/nome completo, UTC no banco e UTC-3 na apresentação, grade fonte única, DNA congelado da célula, universo apurável excluindo retratadas. `CLAUDE.md:118-139,189-192`. Os 14 sítios de motor têm aval delimitado nas invariantes do corte anterior. Nenhum dos D2–D7 propostos exige diretamente motor. `app/docs/CORTES.md:845-852`.
- **RED-CERTO:** caso pela regra antes do código; prova no HEAD pela asserção esperada, identificar guardas que dão falso verde, mutante específico; registro por teste. `CLAUDE.md:20-21,37-45`; `app/docs/PROMPTS.md:3224-3225`. Mutantes na cadeia que abre o opus final. `app/docs/CORTES.md:755`. O arquivo `app/ponto/tests/test_guarda_f6_dia_julgado.py` citado no anexo está ausente na cópia [nao verificado quanto à jan3].
- **F4:** preservar cinco provas dos instrumentos, incluindo entrada reclamada pela véspera, mapa publicado, autópsia dos dois blocos 468/460 minutos, ausência explícita de dia para retratada e controle diurno de 480 minutos. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-184`. Preservar universo do dia e adesão. `app/ponto/tests/test_selo_f4_universo_do_dia.py:68-119`; `app/chamados/tests/test_selo_f4_fatia4.py:87-153`.
- **Catraca:** a obra mantém objetivo de zerar dívida, 20/20, sem juiz novo, afrouxamento do selo ou mudança de cálculo. DIFF das três competências antes de pouso que toque motor. `app/docs/CORTES.md:788-791`. Registro das ocorrências e composição no mesmo commit. `app/core/tests/test_medida_turno_do_par.py:33-43`.
- **Padrão:** `juiz unico` e `escritor unico` são aliases válidos do Single Writer Principle. `app/docs/GLOSSARIO.md:12`; `app/docs/PLANO-PADROES.md:56-58`; `CLAUDE.md:58-65`.

## 20/12 20:57 · sessao e6c3a25ed012 · - · - · origem=Ronald (tmux)

### Conferência da main

- **D1 — sai.** O código ainda admite ações parciais no retorno `if erros and not acoes`, mas x_3 informa 530 atos auditados, zero parciais e 381/381 pendências classificadas. `app/ponto/services/veredito_celula.py:490-535`. Validação independente [nao verificado].
- **D2 — condição transacional do laço, fora da contagem de cura autônoma.** Exposição de 508/5.009, 533/4.126 e 496/4.007 colaboradores/dias. Incidência de push indevido [nao verificado]. O emissor síncrono permanece em `app/ponto/management/commands/detectar_ausencias.py:790-799`. A classe histórica pertence à O-OUTBOX. `app/docs/BACKLOG.md:2251`.
- **D3 — mesma condição de D2.** Acervo regularizável de 176/682, 265/1.080 e 367/1.958, pelo predicado existente. `app/chamados/services/disputa_emissao.py:845-893`. Encaminhar pela porta `app/chamados/services/pergunta_no_app.py:275-297`, com os três registros sem dia forte ao DP. O emissor síncrono WebPush/FCM está em `app/chamados/services/disputa_emissao.py:2054-2086`. Incidência de notificações indevidas [nao verificado].
- **D4 — condição de integridade da instância.** Universo potencial 12/360, 12/372, 12/360, incidência efetiva [nao verificado]. O sinal altera a instância, a porta não a restaura nos dois rollbacks e a view reutiliza o objeto. `app/colaboradores/signals.py:86-102`, `app/colaboradores/services/colaborador.py:126-136`, `app/ponto/services/veredito_celula.py:513-524`, `app/ponto/views.py:3612-3628`.
- **D5 — prova obrigatória, efeito produtivo direto zero.** Usar a fábrica existente, que verifica adesão e silencia a emissão. `app/chamados/services/fabrica_da_celula.py:180-222`. Teste existente em `app/chamados/tests/test_e4a2_nunca_bateu.py:293-298`.
- **D6 — zero casos elegíveis, prova legada apenas.** A testemunha atual chama F6 com o dia declarado, sem consulta pela tentativa. `app/chamados/services/materializacao.py:913-929`. O produtor já rejeita pergunta de hora sem dia do turno, como prova `app/chamados/tests/test_plantio_noturno_mais1.py:198-208`. Não fabricar estado legado como caso produtivo.

O arquivo jan3 `test_guarda_f6_dia_julgado.py` está ausente na cópia [nao verificado quanto ao conteúdo do anexo]. Há testes existentes de rollback e independência do lote por falha de consulta em `app/ponto/tests/test_veredito_view.py:164-223`.

### RED e mutantes sobre a main

Para D2/D3, um `atomic` exterior que execute o emissor produtivo real, observe o nascimento do chamado ou repasse e depois provoque rollback permite provar a classe mesmo sem reintroduzir D1. Interceptar apenas os transportes. Controle positivo após commit exterior, autocommit, savepoint e silêncio com previsão. Mutantes P1/P2 devem chamar diretamente os respectivos callbacks e P3 deve romper `_PUSH_SILENCIADO`. Sítios `app/ponto/management/commands/detectar_ausencias.py:790-831`, `app/chamados/services/disputa_emissao.py:2042-2086`. O teste existente de previsão silenciada está em `app/chamados/tests/test_e4b_classe_e_memoria.py:749-762`. Execução [nao verificado].

D4/D5 somente como prova de ato que realmente desfaz escrita. D6 deve distinguir um teste unitário do ramo legado da prova pela porta real. P4 ligado à ampliação de rollback da jan3 depende de D1 e sai com ele. `app/ponto/services/veredito_celula.py:513-524`, `app/chamados/services/materializacao.py:978-1047`.

A entrada pela main está expressa em `app/docs/BACKLOG.md:2025`. O corte quantitativo está atualmente em `app/docs/CORTES.md:752`. A redução da dívida, as restrições do motor e a proibição de afrouxar a catraca estão em `app/docs/CORTES.md:786-792`. O corte de apetite e saídas existentes consta em `app/docs/CORTES.md:922` e exige teto escrito para abertura de obra. Teto específico da jan4 [nao verificado].

## 20/12 20:55 · sessao 8a1fc935f63e · O38 · leitura · origem=Code

RESUMO: reduzir | proximo: fechar a fatia 1 com uma volta limitada aos B1–B3 e aos selos afetados | onde: app/chamados/services/validacao.py:1306,1314,1326

## 1. Decisão

**DECIDIDO PELA LEI PRINCIPIO 7b e ENTRADA-DE-OBRA: REDUZIR ESCOPO | contestavel.** (`CLAUDE.md:163-180`, `app/docs/CORTES.md:922`)

O laço disparou legitimamente. Os dois verificadores bloquearam três vezes no mesmo arquivo, satisfazendo a condição de `CLAUDE.md:212-217`.

Houve progresso funcional entre dz7 e dz10.

| Bloqueio dz7 | Situação segundo o laudo dz10 |
|---|---|
| B1 — Desfecho desatualizado | Curado no contraexemplo original. `validacao.py:1301-1337` |
| B2 — Avisos desatualizados | Parcialmente curado. `validacao.py:1256,1306` |
| B3 — Copiloto omite avisos | Curado. `_copiloto.html:255-261` |

Os bloqueios restantes concentram-se na atualidade dos motivos e na preservação dos detalhes do recibo. As autoridades escolhidas na dz10 foram aprovadas pelo verificador. Isso sustenta uma cura localizada. (`x_1_verif_dz10.md`, seções 1, 2 e 4)

**Limitação da conferência:** a cópia disponível contém a implementação anterior do lote, sem o agregador descrito na dz10. As referências da dz10 neste parecer provêm dos anexos. A identidade Git da cópia e a reprodução independente dos contraexemplos estão [nao verificado]. (`app/chamados/services/validacao.py:1175-1226`)

## 2. Entrada de obra e MENOS-E-MAIS

| Pergunta | Resposta |
|---|---|
| Já faz? | A origem conhece os detalhes do reaproveitamento, da folga e da recusa. O defeito está na informação entregue ao administrador. `app/chamados/services/validacao.py:577-579,642-645,880-913` |
| Quanto afeta? | O BACKLOG registra 64 escolhas de 13 pessoas em 30 dias com aviso errado. O ROTULO incorporado registra 361 perguntas de 88 colaboradores. `app/docs/BACKLOG.md:1500,2526` |
| Cabe em saída existente? | Sim. Recibo, aviso, catálogo de recusas e juízes existentes. `app/chamados/catalogo/recusa.py:54-70,96-107`, `app/chamados/juizes.py:738-759` |
| Depende de juiz em obra? | Dependência adicional [nao verificado]. |
| Apetite | Teto anterior da O38 [nao verificado]. Proponho registrar o limite residual de uma volta curativa, conforme `app/docs/CORTES.md:922`. |

O impacto específico dos novos B1–B3, em colaboradores, dias e minutos por competência, está [nao verificado]. A medida registrada sustenta a relevância da reclamação original. (`app/docs/CORTES.md:752`, `app/docs/BACKLOG.md:1500`)

## 3. Brief do próximo construtor

**B1 — Causa vigente da irmã.** Na releitura final já protegida pela trava, consultar o motivo persistido aplicável à situação vigente. Reutilizar o catálogo de recusas e os juízes existentes. O escritor da materialização já substitui `recusa_motivo` quando a causa muda. (`app/chamados/services/materializacao.py:1917-1933`, `app/chamados/catalogo/recusa.py:96-107`)

**B2 — Recusa própria superada.** Distinguir a tentativa recusada da pendência vigente. Se outro administrador resolveu A, retirar o aviso de ação pendente de A e preservar a autoria correta da contagem. Manter a identidade do ato adotada na dz10. (`app/chamados/services/validacao.py:1310-1312`, `app/chamados/views_cobrar.py:246-249`, referências do laudo dz10)

**B3 — Detalhes factuais.** Preservar por pergunta o retorno produzido na origem. Reaproveitamento conserva PK, tipo, hora existente e hora declarada. Folga conserva data, situação anterior e ações executadas. A releitura final confirma a aplicabilidade desse relato. (`app/chamados/services/materializacao.py:1571-1581`, `app/chamados/services/validacao.py:577-579,642-645`)

### RED e mutantes

| RED pelas portas reais | Mutante que deve morrer |
|---|---|
| Inline e lote: terceiro confirma a data de C e valida B entre itens. C passa a ter recusa por competência aprovada. | Recuperar exclusivamente a causa acumulada anteriormente. `validacao.py:1306-1307` |
| Inline e lote: A recusada, DP reabre e outro administrador resolve A. O clique original valida B. | Conservar incondicionalmente o aviso antigo de A ou atribuir sua validação ao clique original. `validacao.py:1310-1312`, `views_cobrar.py:246-249` |
| Inline: dois reaproveitamentos distintos e aceites de folga nova/existente. Conferir os detalhes apresentados. | Substituir os relatos individuais por frases genéricas. `validacao.py:1326-1331` |

Referências dos sítios mutados conforme o laudo dz10. Execução dos REDs e mutantes propostos [nao verificado].

Preservar os REDs anteriores de par, reabertura, identidade do ato, retratação e Copiloto. Corrigir as âncoras dos mutantes e catracas afetadas pela mudança do agregador. (`app/chamados/tests/e4c_f5_voltaD_mutantes.py:33-59`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17-29`, `x_1_verif_dz10.md`, seções 3, 4 e 7)

**LEI-AKITA:** origem=`validar_pergunta` e composição do recibo; testemunha=ato vigente, juiz de materialização e Batida; RED=três cenários acima; quem-mais-le=inline, lote, detalhe, fio e Copiloto; juizes novos=0; padrao=Single Source of Truth. (`CLAUDE.md:11-30,58-59`, `app/docs/LEIS.md:146`, `app/docs/GLOSSARIO.md:11`)

## 4. Recorte e destino do saldo

- **Pousa:** a fatia 1 da O38 com o ROTULO incorporado, recibo fiel, motivos vigentes e B1–B3 curados. (`app/docs/BACKLOG.md:1500,2526`)
- **F1/F2:** corrigir os selos diretamente afetados pela volta no mesmo marco. (`CLAUDE.md:168`, `app/docs/LEIS.md:139`)
- **F3/F4:** variantes adicionais de substituição da batida e envelope vazio do Copiloto seguem ao ESMERIL, com prova pendente de alcance. (`x_1_verif_dz10.md`, seção 7; `CLAUDE.md:168-170`)
- **Fatia 2:** permanece a fatia de apresentação com contagem e smoke nas duas cascas, já registrada. (`app/docs/BACKLOG.md:1500`)
- **Cadastro e batida:** eventuais casos individuais seguem à lista do administrador pela L-099. (`app/docs/LEIS.md:124`)

O pouso continua condicionado à cura dos três bloqueios, à certificação e ao smoke exigível. (`CLAUDE.md:163-174`, `app/docs/BACKLOG.md:1500`)

Só leitura. Nenhum arquivo alterado. Suíte, banco e produção [nao verificado]. [nao verificado]

## 20/12 20:54 · sessao 953d62c56333 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: redesenhar | proximo: redesenhar a serializacao nas portas de origem e acertar a fronteira com ORDEM-CADASTRO-CELULA | onde: app/docs/BACKLOG.md:2217

## 1. Decisão do laço

O gatilho da PARADA 3 foi atingido. A m7d bloqueou quatro, a m8 teve volta vermelha e a m9 bloqueou cinco, novamente em `celula.py`. A LEI-PELO-CODEX exige decisão antes do próximo construtor. `app/docs/BACKLOG.md:2552` `CLAUDE.md:197-220`

**REDESENHAR a implementação, mantendo o escopo funcional da obra.** A migração integral dos consumidores pertence ao aval original, que estabelece que meia migração não pousa. `app/docs/BACKLOG.md:2552`

## 2. O que os laudos demonstram

| Bloqueio m9 | Diagnóstico |
|---|---|
| B1 | A cura da regeneração composta introduziu aquisição tardia de Empresa, permitindo espera circular. `app/ponto/portas/celula.py:280` |
| B2 | A guarda continua vulnerável à transferência concorrente. `app/colaboradores/services/colaborador.py:152` |
| B3 | O publicador pode adquirir Empresas em ordem global decrescente. `app/holerite/management/commands/processar_lote_holerite.py:138-145` |
| B4 | A complementação da pauta pode suprimir ou duplicar dias por inferir identidade pelo nome corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178` |
| B5 | O abandono consulta pagamento usando filiação carregada anteriormente. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

São cinco bloqueios estruturais segundo os contraexemplos de x_1. A L-099 reserva a lista administrativa aos casos de cadastro e batida. `app/docs/LEIS.md:124`

**Limite da conferência:** a cópia disponível diverge do código descrito pela m9. K9 ainda compõe K6 com holerite, e a regeneração consulta a lavra antes do atomic. As referências da m9 na tabela provêm do laudo fornecido. Sua correspondência com a implementação atual está [nao verificado]. `app/folha/export.py:728-740` `app/ponto/portas/celula.py:248-272`

## 3. Desenho da próxima intervenção

O MAPA-TRAVAS já identificou o problema transversal e originou ORDEM-CADASTRO-CELULA. Esta obra está programada para depois do pouso de COMPETENCIA-PAGA-UM-JUIZ. Existe, portanto, uma dependência de desenho que precisa ser resolvida antes de outra volta. `app/docs/BACKLOG.md:2216-2217`

Proposta de contrato para a fronteira entre as obras:

- **Calendário e regeneração composta.** Adquirir Empresa na origem do ato, antes de vínculo e célula, preservando a restrição de D1 sobre travas adicionais do colaborador. `app/escala/folgas.py:627-688` `app/ponto/services/cadastro_futuro.py:30-65`
- **Transferência.** Serializar a mudança de filiação com as Empresas de origem e destino, em ordem crescente, antes do colaborador. Relê-las antes de gravar. `app/colaboradores/services/colaborador.py:84-91`
- **Publicador e abandono.** Resolver o conjunto de Empresas antes dos colaboradores. Divergência na releitura exige recomposição do ato na sua borda transacional. `app/holerite/management/commands/processar_lote_holerite.py:138-145` `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`
- **Pauta.** Usar identidade estável do colaborador e dia nas novas filhas. Para legadas sem identidade histórica demonstrável, apresentar a pendência ao DP para conferência, conservando a cabeça existente e a cobertura dos dias. `app/pautas/models.py:83-102` `app/docs/LEIS.md:124`

Reutilizar `travar_entrega`, `exigir_entrega_travada` e a trava existente do colaborador. O código já possui o registro transacional e a conferência da precedência Empresa–Colaborador. `app/folha/export.py:599-665`

Caso a cura exija antecipar a intervenção mais ampla de ORDEM-CADASTRO-CELULA, submeter a mudança de ordem a corte explícito. `app/docs/BACKLOG.md:2217` `app/docs/LEIS.md:140`

## 4. REDs e mutantes exigidos pelo redesenho

| RED proposto | Mutante que deve morrer |
|---|---|
| Calendário concorrente com edição de feriado, ambos concluindo. | Empresa adquirida depois da célula. `app/ponto/services/cadastro_futuro.py:32` |
| Regeneração composta concorrente com transferência para empresa paga. | Transferência protegida apenas por Colaborador. `app/colaboradores/services/colaborador.py:152` |
| Publicadores concorrentes com conjunto multiempresa e transferência intercalada. | Aquisição tardia de Empresa após Colaborador. `app/holerite/management/commands/processar_lote_holerite.py:138-145` |
| Renomeação, homônimo e reutilização do nome de titular legado. | Deduplicação pelo nome corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178` |
| Abandono com transferência entre seleção e guarda. | Consulta pela filiação original. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

Preservar a testemunha concorrente por PID e a mordida do selo de custo descritos em x_1. `app/folha/tests/test_consumidores_competencia_paga.py:1035-1072` `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

## 5. MENOS-E-MAIS, ENTRADA-DE-OBRA e fila

A MENOS-E-MAIS favorece a cura na origem. A ENTRADA-DE-OBRA exige medir o alcance e verificar se o mecanismo já existe. Aqui há portas, travas e uma obra de ordenação identificadas. `CLAUDE.md:175-180` `CLAUDE.md:233-237` `app/docs/BACKLOG.md:2216-2217`

A redução por impacto depende de medição pela função real. Quantidade de colaboradores afetados em produção, minutos, dinheiro exportado incorretamente e teto contratual desta intervenção [nao verificado]. `app/docs/CORTES.md:752` `app/docs/CORTES.md:759` `app/docs/CORTES.md:922`

F1, `materializar_turnos`, tem destino existente no O175, sujeito à triagem ESMERIL e à confirmação de pertencimento ao escopo obrigatório. `app/docs/BACKLOG.md:1631` `CLAUDE.md:162-170`

**PRONTO para nova construção:** contrato redesenhado nas origens, fronteira com ORDEM-CADASTRO-CELULA acertada e cinco bloqueios convertidos em provas discriminantes, preservando K6, K9, K10 e a L-113. `app/docs/BACKLOG.md:2552` `app/docs/LEIS.md:160-161`

Execução dos REDs, mutantes, suíte e incidência em produção [nao verificado]. [nao verificado]

## 20/12 20:53 · sessao aff7b03ee97d · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · leitura · origem=Code

RESUMO: instrumento | proximo: encaminhar a recorrencia ao instrumento de deploy existente, reproduzir a janela e segurar mi8 | onde: app/docs/BACKLOG.md:1840

## 1. O deploy impede a coexistência de versões? [nao verificado]

**NÃO. O bloqueio permanece procedente.**

- O bind-mount disponibiliza o código novo enquanto os módulos antigos continuam residentes. O BUG 110 documenta precisamente um `TypeError` causado por essa mistura. `bin/deploy.sh:4-14`.
- O deploy normal usa HUP gracioso. Cada worker termina a requisição em curso antes de ser substituído. O script aguarda até 90 segundos pela saída dos workers antigos. `bin/deploy.sh:298-353`.
- A prova de rota acontece posteriormente, em outro processo. `bin/deploy.sh:373-397`.

A comparação entre a cópia e o mi7 descrito no anexo confirma a incompatibilidade de assinatura. O `validar_pergunta` antigo desconhece `motivo_implausivel`, argumento introduzido pelos chamadores novos segundo x_1. `app/chamados/services/validacao.py:705-707`, `app/chamados/services/acoes_disputa.py:25-31` (mi7), `app/ponto/services/veredito_celula.py:310-316` (mi7).

A reprodução efetiva com módulos misturados permanece [nao verificado].

## 2. A classe já foi tratada?

**SIM. Há precedentes e instrumentos registrados.**

| Precedente | Saída adotada |
|---|---|
| BUG 110 | Reload conjunto das três cascas. `bin/deploy.sh:10-14,24-28`. |
| BUG 128 | Desativação da reciclagem por contagem. `app/docs/LAPIDES.md:453-459`. |
| BUG 143 | Reload imediatamente após a cópia. `bin/deploy.sh:77-82`. |
| L-107 | Merge e deploy no mesmo ato, reduzindo a janela. `app/docs/LEIS.md:135`, `app/docs/LAPIDES.md:71-79`. |
| REABRIR-QUESTIONARIO-DESTRUTIVO | Encerrada após rq8 pela saída existente, o botão Cobrar resposta. `app/docs/BACKLOG.md:3343`, `app/docs/RELATO.md:784-790`. |

**A REABRIR é a obra mencionada pelo verificador.** O laudo rq7 encontrou símbolo ausente e o rq8 encontrou comportamento antigo no módulo residente. A decisão anterior reconheceu expressamente a mesma classe de incompatibilidade. `app/docs/RELATO.md:790`.

A cura geral continua incompleta. O selo existente verifica símbolos ausentes nos imports tardios, enquanto a P14 também apresenta incompatibilidade na assinatura de uma função existente. `bin/import_tardio_contra_o_ar.py:164-202`, `app/chamados/services/validacao.py:705-707`.

Já existem dois destinos registrados na fila de instrumento:

- `EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO`. `app/docs/BACKLOG.md:1840`.
- `DEPLOY-RESPAWN-SEM-PORTAO`, que trata outro caminho de publicação pelo disco durante a residência de código anterior. `app/docs/BACKLOG.md:2580`.

## 3. ENTRADA-DE-OBRA e MENOS-E-MAIS

- **(1) Já faz?** A porta atual permite confirmar uma hora implausível sem motivo. `app/chamados/services/validacao.py:794-797`.
- **(2) Quanto afeta?** O impacto histórico é irreconstruível pela trilha existente. `app/docs/BACKLOG.md:1143`. Quantidade de colaboradores e minutos [nao verificado].
- **(3) Cabe em saída existente?** Sim, a correção de produto cabe na própria `validar_pergunta`, com motivo obrigatório e trilha, conforme a entrada aprovada da P14. `app/docs/BACKLOG.md:1143`.
- **(5) Apetite.** O corte vigente exige teto escrito no contrato. A P14 chegou à mi7, mas seu teto contratual permanece [nao verificado]. `app/docs/CORTES.md:922`.

## 4. Decisão

**DECIDIDO PELA LEI L-107, L-105, PRINCIPIO e MENOS-E-MAIS — instrumento | contestável.** `app/docs/LEIS.md:133-135`, `CLAUDE.md:162-180`.

Encaminhar a recorrência à fila de deploy existente, com RED que reproduza os dois casos: assinatura incompatível e símbolo ausente, mantendo um módulo anterior residente enquanto o chamador novo é carregado. O caso deve alcançar as portas reais identificadas pelo verificador. `app/chamados/views.py:1343-1349`, `app/chamados/views_cobrar.py:154-162`.

Segurar o pouso da mi7 e a abertura da mi8 até conferir o teto e resolver o bloqueio de publicação. Preservar como contrato da P14 a correção simples já aprovada na porta canônica. `app/docs/CORTES.md:922`, `app/docs/BACKLOG.md:1143`, `CLAUDE.md:162-180`.

## 20/12 20:53 · sessao f3ce25132113 · - · - · origem=Ronald (tmux)

**Recomendação: REDESENHAR o protocolo transacional da guarda de pagamento, mantendo o escopo obrigatório.** A migração integral está expressamente exigida pelo aval original. A mesma obra já retirou o selo AST e redesenhou o selo comportamental, conservando o escopo integral. `app/docs/BACKLOG.md:2552`, `app/docs/PROMPTS.md:2328`.

- Reaproveitar o contrato de `ORDEM-CADASTRO-CELULA`, que prevê travas na origem dos atos de cadastro e releitura dos objetos. Sua execução integral está programada depois do pouso da competência paga. A eventual antecipação exige explicitar a mudança de ordem. `app/docs/BACKLOG.md:2216-2217`.
- Curar a identidade histórica necessária à cobertura da pauta. A fila existente `EMIS-PAUTA-DEDUP` pode receber o saldo independente de unicidade e remedição. `app/docs/BACKLOG.md:1087`.
- Curar B5 mantendo a unidade transacional do abandono. A mudança dessa unidade e seu custo têm destino próprio. `app/docs/BACKLOG.md:1932`, `app/docs/BACKLOG.md:3367`.
- Encaminhar F1 como complemento da O175 pelo ESMERIL. Seu contrato já exige recusar competência exportada ou paga. A incidência atual e inclusão em D1–D6 estão [nao verificado]. `app/docs/BACKLOG.md:1631`.
- Preservar a separação já decidida para Furo4 e SAIDA-NOTURNA-D3. `app/docs/BACKLOG.md:2552`, `app/docs/BACKLOG.md:3362`.

## 20/12 20:53 · sessao a5d2810a5abf · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: verde | proximo: retirar D1 da jan4 | onde: app/chamados/juizes.py:1473-1484

## JSON integral

Transcrição da saída fornecida de `aud.py` (`f065a5a8836c70d3`). Execução independente [nao verificado]. A cópia consultada não contém `aud.py` e não há acesso ao banco de produção.

```json
{"D1_jan4":"sai","amostra_x2_presente":1,"auditorias_lidas":665332,"auditorias_por_motivo_pendente":{"b":0,"c":0,"celula_posterior_ao_ato":0,"e":0,"sem_celula":0},"avisos_internos_por_etapa":{},"candidatos_classificados":381,"candidatos_encontrados":381,"candidatos_esperados":381,"candidatos_pendentes":0,"colabs_com_erro":0,"competencias":{"2026-10":{"D1_atos_auditados_somados_x2":311,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}},"2026-11":{"D1_atos_auditados_somados_x2":203,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":31496,"colabs_existentes":1016}},"2026-12":{"D1_atos_auditados_somados_x2":16,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}}},"completa":1,"coorte_compativel_x2":1,"data_consulta":"2026-12-20","desfechos_candidatos":{"fora_competencia":381},"erros_por_etapa":{},"erros_quantidade":0,"formas_descricao":[{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa","pks":[24742,24956,32603],"quantidade":7},{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa; aaaaaaa #99999 aaaaaaaaa","pks":[24683,24684,24685],"quantidade":4},{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa; aaaaaaaa #99999 aaaaaaa (aa","pks":[39095,39099,39102],"quantidade":9},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: a aaa aa aaaaaa aaaaaaaa, aaaa a aaaaaaaa","pks":[34703,34704,34705],"quantidade":175},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: a aaa aa aaaaaa aaaaaaaa, aaaa a aaaaaaaa; aaa","pks":[34797,34800,34801],"quantidade":17},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa","pks":[22189,22190,22191],"quantidade":72},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa; aaaaaaa #999","pks":[24400,24410,24412],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa; aaaaaaaa #99","pks":[32732,32793,32794],"quantidade":9},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99)","pks":[24716,36429,78982],"quantidade":3},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaa #99999 a->a (99","pks":[22194,24389,32486],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaaaaaa #9999 aaaaa","pks":[34799],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaaaaaaaaaa a 99/99","pks":[18701,22186,24384],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99","pks":[22296,24354,24356],"quantidade":11},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaa #99999 aaa","pks":[24465,32451,36398],"quantidade":4},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaa #9999 aaa","pks":[36313],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaa #99999 aa","pks":[36251],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaaaaaa a 99/","pks":[23741,24382,24385],"quantidade":45},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa","pks":[32387,32388],"quantidade":2},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa","pks":[39123,392148],"quantidade":2},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa; aaaaaaa ","pks":[35808],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa; aaaaaaaa","pks":[22219],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaaaaa","pks":[475052],"quantidade":1}],"grupos_chaves_valor_depois":[{"chaves":["acoes","erros","veredito"],"quantidade":381}],"interrupcao":0,"pk_por_motivo":{"b":[],"c":[],"celula_posterior_ao_ato":[],"e":[],"sem_celula":[]},"segundos":6.48,"universo_colabs":1016,"varredura_auditoria_completa":1}
```

## 1. Classificação das 381 auditorias

Segundo o JSON fornecido:

- **381/381 classificadas (100%)**.
- 381 com desfecho `fora_competencia`.
- Zero pendências e zero erros.
- 22 formas mascaradas, discriminadas integralmente em `formas_descricao`, com respectivas quantidades e PKs amostrais.
- Todas as 381 possuem as chaves `acoes`, `erros` e `veredito`.

Fonte dos números: dado raspado fornecido. Reprodução independente [nao verificado].

A recuperação da identidade pelo vínculo da célula é compatível com o leitor canônico em `app/chamados/juizes.py:1473-1484` e com os campos de `app/escala/models.py:1839-1843` e `app/escala/models.py:1860`.

A identidade integral da coorte original de x_2 permanece [nao verificado].

## 2. D1 consolidado por competência

| Competência | Atos auditados | Atos adicionais das 381 | Parciais encontrados |
|---|---:|---:|---:|
| 10/2026 | 311 | 0 | 0 |
| 11/2026 | 203 | 0 | 0 |
| 12/2026 | 16 | 0 | 0 |
| **Total** | **530** | **0** | **0** |

Fonte: `competencias` do JSON fornecido. Reprodução independente [nao verificado].

A competência segue o período de apuração definido em `app/ponto/janelas.py:22-45`. O critério de parcial utiliza a coexistência de ações e erros registrados em `app/ponto/services/veredito_celula.py:487-536`.

## 3. Decisão da jan4

**D1 SAI da jan4.**

O dado fornecido apresenta `completa=1`, 381 candidatos classificados e zero parciais nas três competências. Satisfaz integralmente o critério de saída estabelecido no anexo x_1. Validação independente em produção [nao verificado].

## 20/12 20:52 · sessao d3becabca405 · - · - · origem=Ronald (tmux)

**REDESENHAR**, concentrando a serialização nas origens dos atos e coordenando a ordem transversal com a MAPA-TRAVAS. O corte vigente atribui expressamente a essa obra o inventário de travas, a releitura cadastral e os ciclos envolvendo células. A construção permanece condicionada à conclusão desse inventário. `app/docs/CORTES.md:906-908`

- Preservar o pagamento por cadastro, com trilha e reversibilidade, conforme `app/docs/CORTES.md:652`.
- Preservar K9/K10 como composição das autoridades existentes. `app/docs/CORTES.md:498`, `app/folha/services/competencia_paga.py:52-69`.
- B1, B2, B3 e B5 são defeitos estruturais. B4 também contém um defeito estrutural na inferência de identidade. A resolução de casos legados sem identidade demonstrável cabe à lista do admin, pela L-099. `app/docs/LEIS.md:124`.
- O limiar que autorizaria reduzir por impacto exige medida pela função real, estratificada por causa e competência. Quantidade atual de afetados, minutos e valores exportados incorretamente [nao verificado]. `app/docs/CORTES.md:752`, `app/docs/CORTES.md:759`.
- Conferir o teto contratual antes do próximo construtor, conforme o corte de apetite vigente. Teto desta obra [nao verificado]. `app/docs/CORTES.md:922`.
- Preservar o recálculo autorizado pela L-113 e a proteção específica da GUARDA, sem expansão da trava monetária. `app/docs/LEIS.md:160-161`.

## 20/12 20:52 · sessao 54c593f0e8e8 · - · - · origem=Ronald (tmux)

**REDESENHAR** a implementação da serialização na obra existente, preservando os juízes de pagamento. O gatilho do laço exige decisão registrada antes de novo construtor (`CLAUDE.md:212-220`).

- Falhas demonstradas nas portas produtivas, regressões e mistura silenciosa bloqueiam o pouso (`CLAUDE.md:162-170`). [nao verificado]
- A MENOS-E-MAIS exige tratamento do cadastro na origem e aviso simples. Mecanismo novo para casuísmo exige corte Ronald com custo explícito (`CLAUDE.md:175-180`).
- A ENTRADA-DE-OBRA exige comprovar cálculo atual, quantidade afetada e possibilidade de solução na origem (`CLAUDE.md:233-237`). Colaboradores e dias afetados em produção [nao verificado].

A aquisição ordenada das travas precisa ser resolvida nas bordas dos atos existentes. A identificação das filhas legadas exige prova histórica ou resolução administrativa explícita dos casos sem identidade demonstrável (`app/ponto/portas/celula.py:272-293`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178`, `CLAUDE.md:175-180`).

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

_5940 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
