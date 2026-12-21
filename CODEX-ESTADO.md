# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 10:25** · publicado em **21/12/2026 10:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 10:25 · sessao 2c7ef77cad94 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir o contrafactual na sombra antes do construtor | onde: app/ponto/motor_calculo_v2.py:925

## 1. Onde entra a regra

A main ainda ignora expressamente `TipoEscala.intervalo_indenizavel`. O corte da E3 que deixou a flag sem leitor financeiro está documentado no próprio motor. `app/ponto/motor_calculo_v2.py:913-948`

| Etapa | Sítio atual |
|---|---|
| Cadastro da marca | `app/escala/models.py:107` |
| Leitura da pausa cadastrada | `app/ponto/juiz_batida.py:136-188` |
| Juiz entrega minutos, fonte, pausas batidas e marca | `app/ponto/juiz_batida.py:374-440` |
| Mínimo de intervalo devido | `app/ponto/motor_calculo_v2.py:2058-2084` |
| Apuração da indenização, família 12x36 | `app/ponto/motor_calculo_v2.py:3068-3094` |
| Apuração da indenização, família comercial | `app/ponto/motor_calculo_v2.py:3530-3551` |
| Apuração dos gaps do turno partido | `app/ponto/motor_calculo_v2.py:3253-3297` |
| Proteção contra duplicação HE/intra | `app/ponto/motor_calculo_v2.py:2018-2056` |
| Soma mensal | `app/ponto/motor_calculo_v2.py:384-391` |
| Escrita mensal | `app/ponto/services/fechamento.py:1271` |
| Evento exportável de intrajornada e resolução da rubrica | `app/folha/export.py:462,1154-1161` |

### Sítio único proposto

Em `MotorBase`, junto de `_intra_minima`, concentrar a decisão financeira sobre os minutos de pausa cadastrada sem batida. Os dois ramos contínuos consomem essa decisão antes de escrever o trabalhado, a base da HE e a indenização. `app/ponto/motor_calculo_v2.py:2058,3080-3094,3533-3551`

| Pausa | Marca | Resposta |
|---|---|---|
| Cadastrada, sem batida completa | True | Apuração vigente |
| Cadastrada, sem batida completa | False | Descontar o cadastrado, indenização zero |
| Batida a menor | Ambas | Apuração vigente do suprimido |
| Integralmente batida | Ambas | Desconto do intervalo gozado |

Fonte da decisão: `app/docs/BACKLOG.md:1513,2937`, `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:3703`.

Dois cuidados de implementação:

- Usar o vínculo do dia da jornada e a pausa que aquele dia declara, inclusive DNA congelado e overrides. `app/ponto/services/fechamento.py:961-994`, `app/escala/models.py:1313-1355`
- Identificar a existência da pausa batida antes do recorte da janela efetiva. Uma pausa real recortada a zero continua tendo origem batida. `app/ponto/motor_calculo_v2.py:2098-2142,3061-3063`

**Invariante BUG-HE-INTRA-DOBRADA.** Exemplo de turno com 720 minutos brutos e previsto líquido de 660:

| Apuração | Trabalhado | Indenização | Limite HE | HE |
|---|---:|---:|---:|---:|
| Vigente | 720 | 60 | 720 | 0 |
| Pré-assinalado | 660 | 0 | 660 | 0 |
| Apenas zerar a indenização | 720 | 0 | 660 | 60 |

A última linha reproduziria o defeito. A proteção existente devolve ao limite somente a parcela indenizada que o previsto descontou. `app/ponto/motor_calculo_v2.py:2038-2056`

A duração sem horário fixo exige atenção porque o leitor do previsto trabalha pelos marcos do dia. `app/escala/utils.py:2383-2399`

## 2. Sonda de leitura

### Medida disponível

Os números abaixo são os informados no anexo `x_1_aval.txt`, parte B. [nao verificado]

| Indicador — comp. 11 | Valor |
|---|---:|
| Pessoas com 243 apenas no nosso lado, em escala não marcada | 165 |
| Horas correspondentes | 369 h |
| Pessoas com pausa de horário fixo dentro das 165 | 159 |
| Pessoas pagas pelo DP em escala marcada | 116 |
| Pessoas sem diferença apontada | 74 |
| Pessoas pagas pelo DP em escala não marcada | ~24 |

**Lacunas da medida:**

- Quantas das 165 teriam a rubrica zerada. [nao verificado]
- Identidades das aproximadamente 24 da lista ao DP. [nao verificado]
- Identidades dos três casos de origem. [nao verificado]
- Valores individuais e totais da competência 12. [nao verificado]

O dado fornecido não contém essas linhas individuais. A sonda abaixo admite o recorte original raspado como entrada e produz as listas quando ele estiver disponível. [nao verificado]

### Script integral

A porta utilizada deriva o mensal em memória, inclusive em competências guardadas, com `somente_leitura=True` e `calcular_devido=True`. `app/ponto/services/fechamento.py:648-676`

O contrafactual injeta temporariamente uma única decisão financeira nos dois métodos do motor da cópia. Casos com geometria insuficiente ficam identificados como pendentes da projeção. O script foi elaborado por leitura estática e sua execução está [nao verificado].

Execução prevista: `bin/sonda_leitura.sh --sombra <arquivo.py>`. `bin/sonda_leitura.sh:4-5,226-240`

```python
import inspect
import json
import textwrap
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from core import regua_cct
from escala.models import CelulaDia
from folha.export import (
    _rubricas_map,
    eventos_do_fechamento_da_competencia,
)
from ponto import motor_calculo_v2 as motor
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso


ANO = 2026
MESES = (11, 12)

# Preencher com o recorte original do CONTRASTE-COMP11.
# PK -> (marca, horas_243_nosso_lado, horas_243_DP).
# None significa que o anexo individual não foi fornecido.
RECORTE_11 = None

# Identificadores de escalas SDF confirmados no recorte, se disponíveis.
# None mantém a cobertura SDF da projeção como não verificada.
SDF_FORA = None

EVENTOS_HE = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
)
EVENTO_INTRA = "intrajornada_diurna"

AGORA = timezone.now()
mes_atual = None
motivos = defaultdict(Counter)
dias = defaultdict(list)
marcas = defaultdict(set)
mapas = {}


def emitir(tipo, **dados):
    print(json.dumps(
        {"tipo": tipo, **dados},
        ensure_ascii=False,
        default=str,
        sort_keys=True,
    ))


def minutos(a, z):
    return max(0.0, (z - a).total_seconds() / 60)


def registrar(m, dia, motivo, intra_antes, desconto=0):
    cid = getattr(m, "_colab_do_calculo", None)
    motivos[(mes_atual, cid)][motivo] += 1
    dias[(mes_atual, cid)].append({
        "dia": dia,
        "motivo": motivo,
        "intra_antes_min": intra_antes,
        "desconto_min": desconto,
    })


def decidir(m, entrada, saida, intervalos, dia, e, s, base):
    # app/ponto/motor_calculo_v2.py:2742-2744
    # O dia vem do laço mensal e o vínculo vem da fatia.
    ec = getattr(m, "_ec", None)
    if ec is None or dia is None:
        return "pendente_sem_vinculo_ou_dia", 0, 0

    te = ec.tipo_escala
    if te.intervalo_indenizavel:
        return "marcada", 0, 0

    if SDF_FORA is not None and te.pk in SDF_FORA:
        return "sdf_fora", 0, 0

    if intervalos:
        return "pausa_batida", 0, 0

    if getattr(m, "_folga_do_par", {}).get(
        motor.localizar(entrada)
    ):
        return "folga_trabalhada", 0, 0

    # Reutiliza as respostas do juiz que já alimentam o motor.
    turnos = [
        t for t in getattr(m, "_turnos_juiz_calc", ())
        if t.data_turno == dia
    ]

    if any(
        intervalos_do_turno(t) or pausas_abaixo_do_piso(t)
        for t in turnos
    ):
        return "pausa_batida_ou_curta", 0, 0

    if len(turnos) != 1:
        return "pendente_multiplos_turnos_ou_sem_turno", 0, 0

    cels = getattr(m, "celulas_alimentadas", None)
    if cels is None:
        return "pendente_sem_carga_celula", 0, 0

    cel = cels.get((ec.colaborador_id, dia))
    if cel is None or cel.escala_geradora_id != ec.pk:
        return "pendente_sem_celula_do_vinculo", 0, 0

    resposta = periodos_do_dia(cel, te)
    pausa = resposta.get("intervalo") or {}

    if pausa.get("fonte") == "batido":
        return "pausa_batida", 0, 0

    if (
        resposta.get("desalinhado")
        or resposta.get("em_aberto")
        or resposta.get("nao_sei")
        or resposta.get("orfas")
        or not resposta.get("entrada")
        or not resposta.get("saida")
    ):
        return "pendente_ata", 0, 0

    def minuto(dt):
        return motor.localizar(dt).replace(second=0, microsecond=0)

    if (
        minuto(resposta["entrada"]) != minuto(entrada)
        or minuto(resposta["saida"]) != minuto(saida)
    ):
        return "pendente_par_divergente", 0, 0

    # app/escala/models.py:1313-1355
    ps = ec.pausas_do_dia(dia, celulas=cels)
    dna = cel.dna or {}

    if ps:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=ps
        )

        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=cels)
        lampadas = montar_lampadas(dia, hi, hf, pausas=ps)
        if not lampadas:
            return "pendente_marcos", 0, 0

        instantes = {
            item["chave"]: motor.localizar(
                datetime.fromisoformat(item["instante"])
            )
            for item in lampadas
        }

        janelas = []
        for chave_a, chave_z in CelulaDia.PARES_PAUSA_DNA:
            if chave_a in instantes and chave_z in instantes:
                janelas.append((
                    instantes[chave_a], instantes[chave_z]
                ))

        if (
            not janelas
            or any(a < e or z > s or z <= a for a, z in janelas)
            or abs(sum(minutos(a, z) for a, z in janelas) - cad) > 0.01
        ):
            return "pendente_pausa_fora_da_janela", 0, 0

        desconto_base = sum(
            minutos(max(a, e), min(z, base))
            for a, z in janelas
        )
        return "pre_assinalado_fixo", cad, desconto_base

    if dna.get("intervalo_livre") is True:
        cad, _ = intervalo_cadastrado(
            te, dia, cadastro=True, pausas=None
        )
        if not cad:
            return "sem_pausa_cadastrada", 0, 0

        if base != s or cad > minutos(e, s):
            return "pendente_duracao_sem_posicao_na_base", 0, 0

        return "pre_assinalado_duracao", cad, cad

    if dna.get("intervalo_livre") is None:
        return "pendente_dna_sem_modo", 0, 0

    return "sem_pausa_cadastrada", 0, 0


def projetar(
    m, p, entrada, saida, intervalos_brutos, dia,
    e, s, base, duracao, liquido,
):
    intra_antes = p.minutos_intrajornada_indenizada
    motivo, desconto, desconto_base = decidir(
        m, entrada, saida, intervalos_brutos,
        dia, e, s, base,
    )

    if desconto and (
        desconto > liquido or desconto_base > duracao
    ):
        motivo = "pendente_desconto_maior_que_par"
        desconto = desconto_base = 0

    registrar(m, dia, motivo, intra_antes, desconto)

    if desconto:
        # Desconto e zeramento antes da escrita da base de HE.
        # app/ponto/motor_calculo_v2.py:3093-3094,3550-3551
        p.minutos_intrajornada_indenizada = 0.0
        p.intra_descontada = float(desconto)
        duracao -= desconto_base
        liquido -= desconto

    return duracao, liquido


def metodo_projetado(cls):
    fonte = textwrap.dedent(
        inspect.getsource(cls.calcular_periodo)
    )

    recorte = (
        "    intervalos = "
        "self._intervalos_na_janela(e, s, intervalos)"
    )
    escrita = "    periodo.minutos_trabalhados = max(0, _liq)"

    # Falhar explicitamente se o código da cópia mudar.
    assert fonte.count(recorte) == 1, cls.__name__
    assert fonte.count(escrita) == 1, cls.__name__

    fonte = fonte.replace(
        recorte,
        "    intervalos_brutos = tuple(intervalos or ())\n"
        + recorte,
    )

    fonte = fonte.replace(
        escrita,
        "    duracao, _liq = projetar("
        "self, periodo, entrada, saida, intervalos_brutos, "
        "dia_jornada, e, s, _s_he, duracao, _liq)\n"
        + escrita,
    )

    ns = dict(vars(motor))
    ns["projetar"] = projetar
    exec(compile(fonte, "<sonda-intervalo>", "exec"), ns)
    return ns["calcular_periodo"]


fabrica_original = regua_cct.get_motor_cct


def fabrica_observada(colaborador, competencia, **kwargs):
    te = kwargs.get("tipo_escala")
    marcas[(mes_atual, colaborador.pk)].add(
        getattr(te, "intervalo_indenizavel", None)
    )

    m = fabrica_original(colaborador, competencia, **kwargs)

    if isinstance(m, motor.MotorTurnoPartido):
        motivos[
            (mes_atual, colaborador.pk)
        ]["ramo_partido"] += 1

    return m


def apurar(mes):
    return recalcular_fechamento_mes(
        mes,
        ANO,
        somente_leitura=True,
        retornar_objeto=True,
        calcular_devido=True,
        propagar_falha=True,
        agora=AGORA,
    )


def valores(f):
    empresa = f.colaborador.empresa
    if empresa.pk not in mapas:
        mapas[empresa.pk] = _rubricas_map(empresa)

    rubricas = mapas[empresa.pk]
    eventos = dict(eventos_do_fechamento_da_competencia(f))

    linha = {
        "243": 0.0,
        "HE": round(sum(eventos.get(k, 0) for k in EVENTOS_HE), 2),
        "intrajornada": round(float(f.horas_intra_indenizada), 2),
    }

    for nome, valor in eventos.items():
        rub = rubricas.get(nome)
        codigo = rub.codigo_fopag.lstrip("0") if rub else None

        if codigo == "243":
            linha["243"] += valor

        if nome in EVENTOS_HE or nome in (
            EVENTO_INTRA, "folga_trabalhada_diurna"
        ):
            chave = f"{nome}/{codigo or 'sem_rubrica'}"
            linha[chave] = valor

    return (
        {k: round(v, 2) for k, v in linha.items()},
        {k: round(v, 2) for k, v in eventos.items()},
    )


def medir(mes):
    global mes_atual
    mes_atual = mes

    with patch.object(
        regua_cct, "get_motor_cct", fabrica_observada
    ):
        antes = apurar(mes)

        with ExitStack() as stack:
            for cls in (motor.Motor12x36, motor.MotorComercial):
                stack.enter_context(patch.object(
                    cls, "calcular_periodo", metodo_projetado(cls)
                ))
            depois = apurar(mes)

    resultado = {}
    totais_a = Counter()
    totais_d = Counter()
    marcadas_alteradas = []

    for cid in sorted(set(antes) | set(depois)):
        if cid not in antes or cid not in depois:
            emitir(
                "universo_divergente",
                mes=mes, pessoa=f"col{cid}",
            )
            continue

        a, todos_a = valores(antes[cid])
        d, todos_d = valores(depois[cid])

        delta = {
            k: round(d.get(k, 0) - a.get(k, 0), 2)
            for k in sorted(set(a) | set(d))
        }

        chave = (mes, cid)
        if marcas[chave] == {True} and todos_a != todos_d:
            marcadas_alteradas.append(f"col{cid}")

        totais_a.update(a)
        totais_d.update(d)
        resultado[cid] = (a, d)

        emitir(
            "pessoa",
            mes=mes,
            pessoa=f"col{cid}",
            marcas=list(marcas[chave]),
            antes=a,
            depois=d,
            delta=delta,
            motivos=dict(motivos[chave]),
            dias=dias[chave] if a["243"] or d["243"] else [],
        )

    emitir(
        "total_competencia",
        mes=mes,
        pessoas_comparadas=len(resultado),
        antes=dict(totais_a),
        depois=dict(totais_d),
        marcadas_alteradas=marcadas_alteradas,
    )

    return resultado


def contraste_11(resultado):
    if RECORTE_11 is None:
        emitir(
            "lacuna_contraste_11",
            esperado_coorte=165,
            esperado_dp_nao_marcadas="aprox. 24",
            zeram="[nao verificado]",
            lista_dp="[nao verificado]",
            casos_origem="[nao verificado]",
        )
        return

    coorte = {
        cid for cid, (marca, nosso, dp) in RECORTE_11.items()
        if marca is False and nosso > 0 and dp == 0
    }

    lista_dp = [
        {"pessoa": f"col{cid}", "dp_243_h": dp}
        for cid, (marca, nosso, dp) in RECORTE_11.items()
        if marca is False and dp > 0
    ]

    zeram = []
    sobram = []
    indisponiveis = []

    for cid in sorted(coorte):
        if cid not in resultado:
            indisponiveis.append(f"col{cid}")
            continue

        a, d = resultado[cid]
        detalhe = {
            "pessoa": f"col{cid}",
            "243_antes": a["243"],
            "243_depois": d["243"],
            "HE_antes": a["HE"],
            "HE_depois": d["HE"],
            "motivos": dict(motivos[(11, cid)]),
        }

        if a["243"] <= 0:
            indisponiveis.append(detalhe)
        elif d["243"] == 0:
            zeram.append(detalhe)
        else:
            sobram.append(detalhe)

    # Escolhe os 3 maiores valores zerados, com desempate por ID.
    casos = sorted(
        zeram,
        key=lambda x: (-x["243_antes"], x["pessoa"]),
    )[:3]

    emitir(
        "contraste_11",
        universo_original=len(coorte),
        zeram_na_projecao=len(zeram),
        sobram=sobram,
        indisponiveis=indisponiveis,
        lista_dp=lista_dp,
        casos_origem=casos,
    )


# Mesma fotografia do banco para ambas as passadas.
with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ READ ONLY"
        )

    resultados = {mes: medir(mes) for mes in MESES}
    contraste_11(resultados[11])

emitir(
    "cobertura",
    sdf=(
        "[nao verificado]" if SDF_FORA is None
        else sorted(SDF_FORA)
    ),
    noturno="fora da conclusao desta projecao",
    pendencias={
        f"{mes}/col{cid}": dict(contagem)
        for (mes, cid), contagem in motivos.items()
        if any(k.startswith("pendente") for k in contagem)
    },
)
```

A sonda mede valores mensais apurados e mapeados nas rubricas. A emissão efetiva do TXT passa também pelo filtro de situação e pela classificação do export. `app/folha/export.py:802-850`

Os motivos dos resíduos ficam disponíveis por pessoa e dia. Batida curta, marca verdadeira em outra fatia, ausência de cadastro naquele dia e cobertura insuficiente são categorias a conferir. A distribuição real entre elas permanece [nao verificado].

A projeção deixa explícita a lacuna de posicionamento da pausa por duração quando existe cauda do turno. Os leitores de noturno e de segmentos trabalham com janelas temporais. `app/ponto/motor_calculo_v2.py:1950-1973,1089-1143`

## 3. REDs pela regra

| Caso | Entrada | Esperado |
|---|---|---|
| te#187, fixo, False, 13/08 | E06:56, S13:15, S15:57 | HE 0, intra 0 |
| te#187, fixo, False, 18/08 | E06:52, S13:30, S15:50 | HE 0, intra 0 |
| te#177, duração 60, True | Turno integral sem par de pausa | Intra 60 min |
| Duração 60, False | Turno integral sem par de pausa | HE 0, intra 0, desconto 60 min |
| Batida a menor, ambas as flags | 60 cadastrados, 20 batidos | Intra 40 min |
| Cruza meia-noite, False | E19:00 D, S07:00 D+1, pausa 01:00–02:00 | HE 0, intra 0 |
| Cruza meia-noite, True | Mesmo turno | HE 0, intra 60 min |
| Excedente real, False | Jornada de 12h com pausa de 60, saída uma hora além | HE 60 min, intra 0 |

Fontes dos casos: `app/docs/BACKLOG.md:1513`, `app/ponto/tests/test_juiz_batida.py:71-103`, `app/ponto/tests/test_intervalo_universal.py:53-68`, `app/ponto/tests/test_noturno_desconta_intervalo.py:27-61`, `app/ponto/tests/test_he_intra_dobrada.py:77-104`, `app/docs/LEIS.md:80`.

Os REDs financeiros devem passar pelo `get_motor_cct(...).calcular_mes(...)`, com vínculo e célula do dia. Sem esses insumos, o teste pode obter HE zero por ausência de previsto. `app/ponto/tests/test_he_intra_dobrada.py:53-75`

Dois selos existentes precisam acompanhar o corte:

- `test_intervalo_universal.py:60-65` ainda exige 60 minutos indenizados para False.
- `test_e3_metade_intervalo_cadastrado.py:156-179` exige que o motor ignore a flag. Substituir essa expectativa pela regra autorizada, preservando o teste do leitor do cadastro em `:181-200`. [nao verificado]

A execução dos REDs 

[truncado em 20000 de 22823 caracteres]

## 21/12 10:25 · sessao 1b7f111c8bde · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado | proximo: REDs pela porta e medida antes/depois na sombra | onde: app/escala/utils.py:1585

**RESOLVER-F1 — fatia 2/2.** O aval está registrado em `app/docs/PROMPTS.md:4169` e `app/docs/BACKLOG.md:2573`. O censo da NOTURNO mencionado no aval já consta como RESPONDIDA em `app/docs/RELATO.md:3`.

## 1. Sítio da origem

### Caminho da recusa

| Etapa | Sítio |
|---|---|
| POST Resolver dia, opção Trabalhou | `app/templates/ponto/partials/_veredito_dia.html:47`, `app/ponto/urls.py:58` |
| Despachante do ato | `app/ponto/views.py:3611-3625` |
| Ensaio das reais, flips e preenchimentos | `app/ponto/services/veredito_celula.py:388-466` |
| Juiz do ensaio, `grade_dia` e `dia_perfeito` | `app/ponto/services/simular_dia.py:5-23` |
| Montagem da grade | `app/escala/utils.py:2488-2507` |
| **Origem do defeito** | **`app/escala/utils.py:1585-1607`** |

A grade recebe as batidas ensaiadas em `locs_brutas`. Entretanto, `_parear` chama `turnos_do_colab`, que recarrega as batidas apuráveis persistidas. Na cópia, esse julgamento sobre o banco é o equivalente funcional ao turno gravado mencionado no aval. `TurnoMaterializado` é produzido por esse mesmo pareamento. (`app/escala/utils.py:1458,1585-1607`, `app/ponto/turnos.py:1864-1879,3140-3165`, `app/ponto/nucleo.py:40-63`.)

O defeito se completa assim.

- O turno fechado do banco fornece os papéis das batidas ao alinhamento dos marcos. (`app/escala/utils.py:1740-1748,1853-1856`.)
- `_papeis_do_turno` enumera as ocorrências daquele turno. `_match_marcos` marca como consumidas as ocorrências reconhecidas. (`app/escala/utils.py:450-487,628-659`.)
- As batidas acrescentadas pelo ensaio podem ficar sem consumo e aparecer como órfãs na grade. (`app/escala/utils.py:1967-1987`.)
- `dia_perfeito` recusa órfãs, marcos faltantes e tipos incompatíveis. O Resolver então devolve a recusa de dia ambíguo. (`app/ponto/services/simular_dia.py:11-23`, `app/ponto/services/veredito_celula.py:469-471`.)

### Juiz único

A correção deve alimentar o mesmo juiz do turno com as batidas do ensaio. Há uma alimentação em memória existente, `batidas_exibicao`, em `_carregar_dias_das_batidas`. Ela chega ao corpo puro `_turnos_do_colab_puro`. (`app/ponto/turnos.py:3140-3154,1885-1905,3220-3225`.)

As duas chamadas de `_parear` precisam receber essa alimentação, inclusive a que utiliza a ata recém-ensaiada. (`app/escala/utils.py:1605,2031-2053`.)

É necessário conservar o histórico exterior à janela ensaiada, substituir as versões das batidas dentro dela e distinguir as ocorrências sintéticas. Hoje os stand-ins dos flips e preenchimentos possuem uma representação parcial da batida. (`app/ponto/services/simular_dia.py:26-33`, `app/ponto/services/veredito_celula.py:451`, `app/ponto/turnos.py:3151-3154,3186-3191`.)

### Ponta faltante da pausa

A autoridade dos marcos já existe em `_marcos_do_dia`, com DNA da célula e vínculo vigente como fallback. A duração da pausa única já é obtida pela diferença dos marcos absolutos. (`app/ponto/services/veredito_celula.py:23-72,413-419`.)

A ordem atual tenta o template antes do vizinho. Além disso, procura o vizinho por proximidade, sem exigir o papel correto da batida. (`app/ponto/services/veredito_celula.py:443-460`.)

A decisão do aval fica assim, aplicada ao preenchimento existente. [nao verificado]

- Duas pontas ausentes → marcos cadastrados.
- Volta ausente → timestamp da saída real da pausa + duração cadastrada.
- Saída ausente → timestamp da volta real da pausa − duração cadastrada.

O ocupante deve sair do casamento já efetuado pela grade, que conserva as ocorrências concretas do alinhamento. (`app/escala/utils.py:608-614,654,698-699`.) Isso permite cumprir o caso de 13/12 com volta às 14:01, conforme o aval. (`app/docs/BACKLOG.md:2573`.)

## 2. Censo de leitores e escritores

| Consumidor | Efeito da cura |
|---|---|
| `veredito_celula` | Passa a julgar efetivamente os candidatos ensaiados. `app/ponto/services/veredito_celula.py:398-466` |
| `flip_auto.avaliar_fila` | Compartilha `grade_dia`, `dia_perfeito` e `com_flips`. Podem mudar os vereditos antes/depois do flip. `app/ponto/services/flip_auto.py:258-327` |
| Fila humana de flip | Consome `avaliar_fila`, mostra os humanos e conta os automáticos. `app/ponto/views.py:3544-3555` |
| `flip_automatico` | Consome a mesma avaliação. Expande todos os flips aprovados de cada item. `app/ponto/management/commands/flip_automatico.py:21-53` |
| Cron das 07:49 | Executa `flip_automatico --competencia --apply`. Seu alcance de escrita precisa ser medido. `app/config/crons.py:756` |

O cron possui ainda sua tentativa existente `etiquetas_pela_celula`, quando o primeiro julgamento responde humano. A comparação deve alcançar o resultado final de `avaliar_fila`, inclusive essa tentativa. (`app/ponto/services/flip_auto.py:310-327`.)

**Escritores existentes**

- `flip_tipo`, escritor da alteração E/S. (`app/ponto/services/flip_batida.py:1-60`.)
- `registrar_batida`, chamado para materializar cada marca vencedora com aprovação humana e indicação de intervalo. (`app/ponto/services/veredito_celula.py:491-501`.)
- `recompute_turnos`, recomposição de `TurnoMaterializado`. (`app/ponto/nucleo.py:40-63`.)
- Fechamento de perguntas, chamados, veredito da célula e trilha do ato. (`app/ponto/services/veredito_celula.py:211-245,526-537`.)
- Ocorrências do flip automático nos chamados e aviso ao DP. (`app/ponto/management/commands/flip_automatico.py:72-91`.)

O contrato genérico `grade_espelho_janela` também é consumido pelo calendário, PDF, fechamento, espelho e mapa de divergências. A alimentação ensaiada deve ser explícita, preservando o contrato das consultas de fatos reais. (`app/colaboradores/services/calendario.py:442-449`, `app/relatorios/pdf_espelho.py:276-285`, `app/ponto/services/fechamento.py:588-607`, `app/ponto/services/espelho.py:508-513`, `app/ponto/management/commands/mapa_divergencia.py:35-41`.)

## 3. REDs pela porta

**Fixture mínima comum**

Usar `TestCase` com empresa, colaborador, vínculo, escala fixa 06:00–18:00, pausa 14:00–15:00, célula de trabalho com DNA, competência sem tranca e admin autorizado. Escolher um ciclo sintético que seja de trabalho nas duas datas. O ciclo efetivo de col502 é [nao verificado].

A base para a fixture está em `app/ponto/tests/test_veredito_celula.py:19-44`. O padrão do POST com verificação do toast está em `app/ponto/tests/test_veredito_view.py:60-74`.

Antes de cada POST, persistir as batidas reais, recompor o turno e assegurar que existe `TurnoMaterializado` fechado com as bordas externas correspondentes. (`app/ponto/tests/test_nucleo_recompute.py:58-68`.)

| RED | Batidas iniciais | Resultado obrigatório |
|---|---|---|
| col502 — 09/12 | 06:00 E, 18:02 S | 06:00 E, **14:00 S, 15:00 E**, 18:02 S |
| col502 — 13/12 | 06:01 E, 13:01 S, 18:11 S | 06:01 E, 13:01 S, **14:01 E**, 18:11 S |

Casos e resultados determinados pelo aval fornecido e registrados em `app/docs/BACKLOG.md:2573`. Execução dos REDs [nao verificado].

Nos dois testes, chamar individualmente `reverse('ponto:veredito_celula')` com `colab`, `data`, `veredito='trabalhou'`, `motivo` e `HTTP_HX_REQUEST='true'`. [nao verificado]

Asserções obrigatórias.

- Toast de sucesso e veredito humano lavrado. (`app/ponto/views.py:3629-3638`, `app/ponto/services/veredito_celula.py:235-236`.)
- Exatamente duas novas batidas no primeiro caso e uma no segundo.
- Identidade, horário e tipo das reais preservados.
- Novas batidas manuais, aprovadas pelo admin e marcadas como intervalo. (`app/ponto/services/veredito_celula.py:483-501`.)
- Segundo POST idempotente. (`app/ponto/services/veredito_celula.py:351-352`, `app/ponto/tests/test_veredito_celula.py:51-62`.)

Para o segundo RED, afirmar explicitamente a ausência da volta às 15:00. Ambos devem usar a grade e o pareador reais.

## 4. BRIEF do construtor Codex

**OBRA** RESOLVER-F1, fatia 2/2, aval RESOLVER-E-INTERVALO-2112-1025, parte A. (`app/docs/BACKLOG.md:2573`.)

**ARQUIVOS:**

- `app/ponto/services/simular_dia.py:5-33`
- `app/escala/utils.py:1585-1607,2031-2053`
- `app/ponto/turnos.py:1864-1905,3140-3225`
- `app/ponto/services/veredito_celula.py:413-471`
- `app/ponto/services/flip_auto.py:258-327` — alcance do consumidor automático.
- `app/ponto/tests/test_veredito_view.py:60-74` — REDs pela porta.
- `app/ponto/tests/test_flip_auto.py:3-22` — regressão do julgamento automático.

**DECISÕES**

1. Corrigir a alimentação do juiz existente nas duas passagens de `_parear`. (`app/escala/utils.py:1605,2053`.)
2. Reutilizar a geometria de `_turnos_do_colab_puro` com as ocorrências do ensaio identificáveis e ordenadas. Preservar a autoridade do universo apurável. (`app/ponto/turnos.py:1885-1905,2992-3024`.)
3. Completar a ponta faltante a partir da batida real e duração do cadastro. Preservar o preenchimento pelos marcos quando ambas faltarem. (`app/ponto/services/veredito_celula.py:413-460`.)
4. Conservar a exigência de dia perfeito e a recusa honesta de candidato incoerente. (`app/ponto/services/simular_dia.py:11-23`.)
5. Escrever somente pelo despachante e escritores censados acima. (`app/ponto/services/veredito_celula.py:483-537`.)
6. Medir os leitores e o conjunto de flips automáticos antes e depois. O aumento de candidatos automáticos fica fora do corte e em lista, conforme o aval fornecido [nao verificado em execução].

**RED e mutantes**

| Mutante a matar | Prova exigida |
|---|---|
| Repor as batidas do banco no pareamento inicial | RED 09/12 e 13/12 |
| Repor as batidas do banco no parecer final | Conferência da geometria e das ocorrências do candidato vencedor |
| Tentar template antes da ponta real | RED 13/12 exigindo 14:01 |
| Escolher qualquer vizinho próximo | Caso espelhado com saída de pausa faltante e preservação das bordas |
| Aceitar órfãs ou tipos incompatíveis | Caso negativo pela porta, sem escrita |
| Aumentar o conjunto de flips automáticos | Comparação dos pares `(batida_id, tipo_destino)` na sombra |

Os pontos de mutação correspondem a `app/escala/utils.py:1585-1607,2053`, `app/ponto/services/veredito_celula.py:443-471`, `app/ponto/services/simular_dia.py:11-23` e `app/ponto/services/flip_auto.py:310-327`. Efetividade dos mutantes [nao verificado].

**PROIBIDOS do aval**

- Porta, juiz ou escritor novo. (`app/docs/LEIS.md:60,65`.)
- Gravação em lote dos 373 dias.
- Ampliação da escrita do cron.
- Tocar `app/ponto/motor_calculo_v2.py` nesta parte A. O aval libera o motor na parte B. (`app/docs/PROMPTS.md:4169`.)

**PRONTO** — REDs, três voltas de verificador no máximo, medida na sombra, opus final, pouso e conferência dos dois casos pela tela. (`app/docs/BACKLOG.md:2573` e aval fornecido.)

## 5. Medida na sombra

A referência fornecida é de **373 dias, 123 pessoas, competência 12**. A relação individual dos 373 pares `(colaborador, dia)` e o filtro exato da sonda original são [nao verificado]. A contagem está registrada em `app/docs/PROMPTS.md:4169`.

A proposta abaixo mede o próprio ensaio do despachante, interceptando os escritores exclusivamente no processo da sonda. Os pontos de interceptação correspondem a `app/ponto/services/veredito_celula.py:371-374,483-501`. A dispensa da trava física permite a leitura pela credencial `leitor`, preservando as consultas de negócio. (`app/chamados/services/trava_do_colaborador.py:92-116`, `bin/sonda_leitura.sh:142,178-179`.)

**Sonda Python proposta, não executada** [nao verificado].

```python
from collections import Counter
from datetime import datetime
from unittest.mock import patch
import json

from django.utils import timezone
from chamados.models import PerguntaDisputa
from chamados.services import trava_do_colaborador as trava
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import contexto_calendario
from ponto.janelas import janela_atual, janela_fechamento
from ponto.services import simular_dia, veredito_celula as vc
from ponto.services.flip_auto import avaliar_fila

AGORA = timezone.make_aware(datetime(2026, 12, 21, 10, 25))

# Preencher com as chaves da coorte original quando disponíveis.
ALVO = None
ORIGEM = {(502, "2026-12-09"), (502, "2026-12-13")}
PARTE = (63, "2026-12-01")


def emitir(**dados):
    print(json.dumps(dados, default=str, ensure_ascii=False))


class FimDoEnsaio(BaseException):
    pass


def sondar(colab, dia):
    plano, grades = [], []
    grade_original = simular_dia.grade_dia

    def grade(*args, **kwargs):
        marcos, dd = grade_original(*args, **kwargs)
        grades.append({
            "orfas": dd.get("orfas"),
            "faltantes": [
                m for m, c in zip(marcos, dd.get("celulas", []))
                if c and c.get("missing")
            ],
        })
        return marcos, dd

    def flip(batida, **kwargs):
        tipo = "S" if batida.tipo == "E" else "E"
        plano.append(("flip", batida.pk, tipo))
        return True, ""

    def materializar(colab, ts, tipo, origem, **kwargs):
        plano.append(("nova", timezone.localtime(ts).isoformat(),
                      tipo, kwargs.get("is_intervalo")))
        return object(), None

    def terminar(*args, **kwargs):
        raise FimDoEnsaio()

    with (
        patch.object(timezone, "now", return_value=AGORA),
        patch.object(PerguntaDisputa, "trava_do_colaborador"),
        patch.object(trava, "exigir_colaboradores_travados"),
        patch.object(simular_dia, "grade_dia", side_effect=grade),
        patch("ponto.services.flip_batida.flip_tipo", side_effect=flip),
        patch("ponto.registro_batida.registrar_batida",
              side_effect=materializar),
        patch("ponto.nucleo.recompute_turnos", side_effect=terminar),
    ):
        try:
            r = vc.veredito_celula(
                colaborador=colab, data=dia,
                veredito="trabalhou", autor=None,
                motivo="sonda de leitura",
            )
        except FimDoEnsaio:
            return {"resolve_ensaio": True, "plano": plano,
                    "grades": grades}
        return {"resolve_ensaio": False, "erros": r["erros"],
                "grades": grades}


coorte = set()

for c in Colaborador.objects.select_related("empresa").iterator():
    ctx = contexto_calendario(
        c, {"modo": "competencia", "mes": "12", "ano": "2026"},
        agora=AGORA,
    )
    for d in ctx["dias"]:
        dia = d["data"]
        chave = (c.pk, dia.isoformat())
        bs = sorted(d["batidas"], key=lambda b: b.timestamp)
        _, _, pausas = vc._marcos_do_dia(c, dia)
        forma = "".join(b.tipo for b in bs)

        # Recorte exploratório das figuras de origem.
        candidato = (
            d["resolver_dia_oferecido"] is True
            and bool(pausas)
            and forma in ("ES", "ESS", "EES")
        )
        pertence = candidato if ALVO is None else chave in ALVO
        if pertence:
            coorte.add(chave)

        if pertence or chave in ORIGEM or chave == PARTE:
            emitir(
                classe="resolver", col=c.pk, dia=dia,
                coorte=pertence, botao=d["resolver_dia_oferecido"],
                batidas=[(timezone.localtime(b.timestamp), b.tipo)
                         for b in bs],
                pausas=pausas, resultado=sondar(c, dia),
            )

emitir(classe="censo", dias=len(coorte),
       pessoas=len({cid for cid, _ in coorte}))

# Mesma janela que flip_automatico --competencia.
hoje = timezone.localdate(AGORA)
empresas = list(Empresa.objects.filter(ativa=True))
ini = min(janela_atual(hoje, e)[0] for e in empresas)
ini12 = min(janela_fechamento(12, 2026, e)[0] for e in empresas)

for classe, inicio in (("cron", ini), ("varredura_comp12", ini12)):
    itens, placar = avaliar_fila(
        (hoje - inicio).days + 1, agora=AGORA
    )
    propostas = Counter()
    for it in itens:
        if it["veredito"] == "auto":
            for bid, tipo in it["flips"] or [(it["bid"], it["para"])]:
                propostas[(bid, tipo)] += 1
                emitir(classe=classe, col=it["cid"],
                       dia=it["dia"], bid=bid, tipo=tipo,
                       motivo=it["motivo"])
    emitir(classe=classe, placar=dict(placar),
           pares_distintos=len(propostas),
           tentativas=sum(propostas.values()))
```

O recorte exploratório usa a própria oferta da tela e as figuras de duas ou três batidas. A janela por competência e as batidas apresentadas vêm de `app/colaboradores/services/calendario.py:293-316,437-440,852,899-901`. A correspondência desse filtro com os 373 dias originais precisa ser conferida [nao verificado].

**Roteiro de execução futura**

1. Usar a mesma restauração da sombra, o mesmo relógio e a mesma lista de pessoas/dias para as duas árvores. `SONDA_ARVORE` permite mudar o código mantendo o banco de leitura. (`bin/sonda_leitura.sh:227-240`.)
2. Executar `bin/sonda_leitura.sh --sombra <sonda.py>` na base e na candidata.
3. Conferir a coorte original de 373/123. Se divergir, publicar o alcance encontrado e obter as chaves da sonda original.
4. Cruzar cada par antes/depois, contabilizar os que passam a resolver e listar os restantes por motivo, com órfãs e marcos faltantes.
5. Comparar os conjuntos e multiplicidades de `(bid, tipo)` automáticos, inclusive substituições de candidatos com contagem total igual. O command expande todos os flips do item. (`app/ponto/management/commands/flip_automatico.py:38-50`.)
6. Publicar os novos candidatos automáticos em lista. A aceitação final pelo escritor depende também de suas guardas de competência e retratação, cuja execução permanece [nao verificado]. (`app/ponto/services/flip_batida.py:29-46`.)

| Medida | Antes | Depois |
|---|---:|---:|
| Dias da coorte fornecida | 373 | [nao verificado] |
| Pessoas da coorte | 123 | [nao verificado] |
| Dias que passam a resolver | — | [nao verificado] |
| Dias restantes e motivos | [nao verificado] | [nao verificado] |
| Flips automáticos adicionais | — | [nao verificado] |

Nesta leitura, nenhum comando de sombra foi executado. O próprio wrapper escreve seus arquivos auxiliares de credencial e trilha. (`bin/sonda_leitura.sh:51-52,126-136,246-249`.)

## 6. MEDIDA À PARTE — pausa batida longe do cadastro

**80 dias, 16 pessoas**, incluindo col63 em 01/12, com quatro batidas em ordem e Resolver recusado, conforme o dado fornecido. (`app/docs/PROMPTS.md:4169`.)

A **L-032 responde quando a pausa está dentro do envelope de 90 minutos**, mesmo deslocada do horário cadastrado. Ela determina seu reconhecimento como intervalo. (`app/docs/LEIS.md:82`.)

Existe também o tratamento **PAUSA-DESLOCADA**, no juiz `parear_turnos`, para pausas fora do horário, mediante distância das bordas, volta em até três horas e saída posterior que comprova continuidade. (`app/ponto/turnos.py:1464-1487`.) O teste F7d exemplifica uma pausa real às 14:40–15:10 com cadastro de 12:00–13:00. (`app/ponto/tests/test_o280_bateria_da_lei.py:3815-3848`.)

A porta humana que deve aceitar o dia reconhecido como completo é o próprio **Resolver dia → Trabalhou**, pela ramificação que aceita a grade perfeita sem acrescentar batidas. (`app/ponto/services/veredito_celula.py:398-407`.)

Se existir pergunta viva de horário, a F1A permite validá-la reutilizando uma batida apurável existente. Essa porta encerra a pendência correspondente. (`app/ponto/services/veredito_celula.py:268-316`, `app/chamados/services/materializacao.py:1565-1581`.)

**Lacuna específica de col63:** faltam os quatro horários, DNA, papéis do turno, sobras e perguntas vivas. A porta que efetivamente consegue resolver esse caso e seu enquadramento no envelope da L-032 são [nao verificado]. A leitura dos 80 dias deve conferir esses dados antes de concluir se há falha no reconhecimento da pausa deslocada ou pendência de outra natureza, conforme a L-099. (`app/docs/LEIS.md:124`.)

A medida fica na parte A como investigação de leitura, conforme `app/docs/PROMPTS.md:4169`. Nenhum arquivo foi criado, editado ou apagado.

## 21/12 10:22 · sessao 6d1dff39e9f5 · - · - · origem=Ronald (tmux)

- A sonda deve usar `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True, propagar_falha=True, agora=...)`. Essa porta deriva o mensal com o motor e mantém a leitura nas competências guardadas. `app/ponto/services/fechamento.py:648-676`.
- A comparação deve usar `eventos_do_fechamento_da_competencia` e `_rubricas_map`, pois a correspondência intrajornada → 243 pode variar por empresa. `app/folha/export.py:388-397`, `:453-462`, `:1154-1161`.
- A base de HE precisa sofrer o mesmo desconto preassinalado simultaneamente ao zeramento da indenização. Alterar somente a indenização recoloca o intervalo no excedente. `app/ponto/motor_calculo_v2.py:2018-2056`, `:3080-3094`, `:3533-3551`.
- O ensaio pode injetar a mesma política temporariamente nos dois métodos de cálculo por período das famílias contínuas, usando `patch.object` e deixando as contas posteriores originais. Os casos ambíguos precisam constar como pendentes da projeção. [nao verificado]
- O wrapper seleciona a sombra, executa Python no schema `juliani` sob a role leitora e aceita uma árvore alternativa de código. `bin/sonda_leitura.sh:64-94`, `:226-240`.
- Os IDs das 165 pessoas, das aproximadamente 24 pagas pelo DP e seus valores individuais estão ausentes do dado fornecido. A proporção que zerará e os três casos individuais permanecem [nao verificado].

## 21/12 10:22 · sessao 1806173ef970 · - · - · origem=Ronald (tmux)

**Medida à parte — col63, 01/12.**

- A L-032 determina que a pausa batida fora da hora exata, mas dentro do envelope de 90 minutos, é intervalo. Fora do envelope, a L-032 não basta para decidir. `app/docs/LEIS.md:82`.
- O juiz existente `parear_turnos` já reconhece PAUSA-DESLOCADA, mediante continuidade, distância das bordas e retorno em até três horas. `app/ponto/turnos.py:1464-1487`. O alinhamento da grade consome os papéis desse turno e associa cada par à pausa cadastrada. `app/escala/utils.py:524-535,579-585,617-630`.
- A porta humana do fato trabalhado é o POST `ponto:veredito_celula`. Ela aceita um dia completo sem acrescentar batidas e recusa um dia ambíguo. `app/ponto/urls.py:58`, `app/ponto/services/veredito_celula.py:398-407,469-471`.
- Existindo pergunta viva, o Resolver F1A permite validá-la pela porta existente. O materializador reutiliza a batida apurável e encerra a pendência correspondente. `app/ponto/services/veredito_celula.py:268-316`, `app/chamados/services/materializacao.py:1565-1581`. Isso não comprova a regularização do dia inteiro.
- A regularização externa pula horários já existentes e permite corrigir ou remover marcações mediante confirmação do colaborador. `app/chamados/services/regularizacao_ext.py:37-44,61-72,127-169`. A edição humana da célula usa os marcos do vínculo. `app/ponto/portas/celula.py:663-675`. Nenhuma dessas portas comprova a aceitação das quatro batidas verdadeiras do col63.

**Conclusão:** falta colher os quatro horários efetivos, DNA da célula, turno pareado/materializado, sobras e perguntas vivas. A porta que efetivamente resolve col63 permanece [nao verificado]. A L-032 responde condicionalmente à distância das marcas. O teste existente F7d descreve uma pausa deslocada aceita pelo pareador e F7e fixa a geometria de borda ainda problemática. `app/ponto/tests/test_o280_bateria_da_lei.py:3815-3887`.

## 21/12 10:21 · sessao 19bd39aef98e · - · - · origem=Ronald (tmux)

- Cadastro `app/escala/models.py:107`; leitor de duração e horário `app/ponto/juiz_batida.py:136-188`; juiz retorna janela realmente batida, fonte, duração cadastrada e flag em `:374-438`.
- Motor ignora expressamente a flag em `app/ponto/motor_calculo_v2.py:925-930`. A indenização nasce em `:3068-3094`, `:3530-3551` e, para os gaps de turno partido, `:3253-3297`.
- Sítio proposto para decisão única em `MotorBase`, junto de `_intra_minima` (`:2058-2084`), consumido pelos cálculos de período antes de gravar duração, base HE e indenização. Usar pausa declarada pelo dia efetivo (`app/escala/models.py:1313-1355`) e distinguir pausa realmente batida antes do recorte. Preservar a invariante de `motor_calculo_v2.py:2018-2056` e a tolerância vigente da pausa curta.
- O mensal recebe a soma de intra (`app/ponto/motor_calculo_v2.py:384-391`, `app/ponto/services/fechamento.py:1271`), incluindo FT. TXT consome os campos mensais (`app/folha/export.py:437-462`) e mapeia empresa/global (`:1154-1161`).
- Oráculo e releitura precisam ser conferidos pelos mesmos insumos (`app/ponto/calculador/periodo.py:747-771`, `app/ponto/calculador/alimentacao.py:600-622`), evitando duplicação da decisão. O oráculo é gravado separadamente (`app/ponto/services/fechamento.py:1493-1530`).
- Quantidades, identidades das pessoas e distribuição dos motivos residuais [nao verificado].

Uma janela exploratória de 151 linhas excedeu a dieta. Reportado ao agente principal. Nenhum arquivo criado ou alterado.

## 21/12 10:21 · sessao e079dfec3520 · - · - · origem=Ronald (tmux)

**Origem localizada.** Nesta cópia, o problema nasce da alimentação do juiz com batidas do banco durante a simulação.

- O POST `ponto:veredito_celula` entra em `veredito_celula_view`, que chama o serviço `veredito_celula`. O serviço julga sucessivamente as batidas reais, os flips ensaiados e os preenchimentos em memória. [app/ponto/urls.py:58](app/ponto/urls.py:58), [app/ponto/views.py:3613](app/ponto/views.py:3613), [app/ponto/services/veredito_celula.py:454](app/ponto/services/veredito_celula.py:454).
- O juiz único `simular_dia.grade_dia` chama `grade_espelho_janela`. `dia_perfeito` exige trabalho, ausência de órfãs, marcos preenchidos e tipos coerentes. [app/ponto/services/simular_dia.py:5](app/ponto/services/simular_dia.py:5).
- A grade recebe os candidatos em `locs`, porém sua função `_parear` chama `turnos_do_colab`, que busca novamente as batidas apuráveis gravadas. O equivalente funcional ao turno do banco é esse pareamento refeito sobre os dados persistidos. `TurnoMaterializado` é uma saída dele. [app/escala/utils.py:1458](app/escala/utils.py:1458), [app/escala/utils.py:1585](app/escala/utils.py:1585), [app/ponto/turnos.py:1876](app/ponto/turnos.py:1876), [app/ponto/turnos.py:3158](app/ponto/turnos.py:3158), [app/ponto/nucleo.py:40](app/ponto/nucleo.py:40).
- O turno fechado alimenta `_match_marcos` com os papéis das marcas persistidas. As novas batidas ficam sem consumo e entram na lista de órfãs, fazendo `dia_perfeito` recusar o ensaio. [app/escala/utils.py:1740](app/escala/utils.py:1740), [app/escala/utils.py:1853](app/escala/utils.py:1853), [app/escala/utils.py:450](app/escala/utils.py:450), [app/escala/utils.py:657](app/escala/utils.py:657), [app/escala/utils.py:1967](app/escala/utils.py:1967), [app/ponto/services/simular_dia.py:12](app/ponto/services/simular_dia.py:12).

**Decisão para o construtor.** Alimentar o pareador existente com a versão ensaiada das marcas, conservando o histórico necessário. O carregador possui entrada para marcas reapresentadas em memória (`batidas_exibicao`). Ambas as chamadas de `_parear` precisam receber a mesma alimentação, inclusive a segunda, que usa a ata recém-montada. Os stand-ins devem preservar identidade, colaborador, tipo, timestamp e condição de apuração. [app/ponto/turnos.py:3117](app/ponto/turnos.py:3117), [app/ponto/turnos.py:3140](app/ponto/turnos.py:3140), [app/ponto/turnos.py:2992](app/ponto/turnos.py:2992), [app/escala/utils.py:1605](app/escala/utils.py:1605), [app/escala/utils.py:2053](app/escala/utils.py:2053).

**Pausa parcialmente batida.** A fonte dos marcos já é DNA da célula, com vínculo vigente como fallback. A duração já é calculada pela diferença dos marcos absolutos. Hoje o código tenta primeiro o template e procura qualquer vizinho próximo do marco. Deve usar o ocupante real do marco da pausa e seu timestamp, somando ou subtraindo a duração cadastrada. Com ambas as pontas ausentes, usa-se o cadastro. A grade dispõe das ocorrências concretas do casamento. [app/ponto/services/veredito_celula.py:23](app/ponto/services/veredito_celula.py:23), [app/ponto/services/veredito_celula.py:413](app/ponto/services/veredito_celula.py:413), [app/ponto/services/veredito_celula.py:443](app/ponto/services/veredito_celula.py:443), [app/ponto/services/veredito_celula.py:460](app/ponto/services/veredito_celula.py:460), [app/escala/utils.py:608](app/escala/utils.py:608).

**Mutantes a derrubar**

- Reconsultar as batidas persistidas durante o parecer prévio ou final.
- Aceitar o ensaio com órfãs.
- Usar o template quando há uma ponta real.
- Escolher uma borda externa como vizinho da pausa.
- Perder identidade ou tipo das batidas em memória.

Todos correspondem aos sítios identificados acima. A execução dos REDs e sua efetividade permanecem [nao verificado].

## 21/12 10:21 · sessao d5c2138f3bf8 · RESOLVER-F1 · verificador · origem=Code

RESUMO: verde | proximo: corrigir redacao, abrir A e medir B(1); B(2) espera NOTURNO | onde: app/docs/BACKLOG.md:2573

**Aval conferido, com quatro correções de redação.**

### A — RESOLVER-F1

- Reabertura 2/2 correta, com 1/2 pousada em 05/12 (`880cabf6b`). A prioridade cabe na exceção de bug grave da ESPINHA. `app/docs/BACKLOG.md:2573`
- Confirmada a origem do defeito. A grade recebe as batidas ensaiadas, mas o pareamento consulta novamente o histórico gravado. Corrigir a expressão “turno gravado no banco” para “turno julgado a partir das batidas gravadas”. `app/escala/utils.py:1591`, `app/ponto/turnos.py:3158`
- A tentativa pelo horário cadastrado precede a tentativa pela duração a partir da batida real. O RED de 13/12 deve exigir 14:01. `app/ponto/services/veredito_celula.py:443-460`
- O automático consome o mesmo ensaio. Manter a medição antes/depois exigida pelo aval. `app/ponto/services/flip_auto.py:310-312`
- Medida separada de col63. A L-032 responde quando a pausa está dentro do envelope. A porta existente é `celula/veredito/`. Sua capacidade de resolver especificamente esse dia permanece [nao verificado]. `app/docs/LEIS.md:82`, `app/ponto/urls.py:58`

### B — INTERVALO-PRE-ASSINALADO-CONTRATO

- O49 confirma os REDs te#187 e te#177. Escala não marcada, sem pausa batida, exige desconto do cadastrado, zero indenização e zero HE decorrente da pausa. Preservar a pergunta pela batida faltante. `app/docs/BACKLOG.md:1513`, `app/docs/LEIS.md:79-82`
- **Corrigir a referência 2204 para 2207 e L-031 complemento.** A expressão “como hoje” precisa distinguir a preservação do comportamento nesta fatia da regra vigente. A lei prevê indenização do suprimido independentemente da marca, sem tolerância. A main ainda aplica tolerância de dez minutos. `app/docs/PROMPTS.md:3703-3704`, `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:3084-3085`
- A revogação da opção A e da espera de trilha é válida pelo novo corte Ronald. `app/docs/CORTES.md:823`, `app/docs/PROMPTS.md:38`, `CLAUDE.md:210`
- **Precisar a cobertura da medida anterior.** Foram 13 pessoas e 18 dias mistos, com comp 11 apenas 89/654 e comp 12 sem cobertura. O encerramento anterior ocorreu sem pouso. `app/docs/RELATO.md:52`, `app/docs/CORTES.md:925`
- O apetite de três voltas, o reinício pela main e o `!` exclusivo da parte B são compatíveis com a lei viva. `app/docs/CORTES.md:927`, `app/docs/BACKLOG.md:2937`, `CLAUDE.md:119`

### Contagens

Os números registrados de 373 dias/123 pessoas e 165 pessoas/369 h coincidem com o aval. `app/docs/PROMPTS.md:4169`

Os demais números da sonda são aritmeticamente compatíveis com os agregados fornecidos. Sua conferência independente e a quantidade efetivamente curada ficam [nao verificado].

### ESPINHA e PAREI

- **B(2) fica travado.** NOTURNO atingiu o teto de uma volta, com 14 vermelhos, e aguarda Ronald. B(1) pode começar imediatamente. `app/docs/RELATO.md:1`, `app/docs/BACKLOG.md:2937`
- A posição de INTERVALO na ESPINHA fica imediatamente após NOTURNO, antes da LOTE. DIA, FABRICA e os passos independentes continuam. A volta da LOTE já despachada segue. `app/docs/BACKLOG.md:9`, `app/docs/RELATO.md:1370`, `CLAUDE.md:187`
- **Censo NOTURNO já RESPONDIDO.** A quarta correção é o horário registrado, 08:35. Às 10:15 surgiu o novo `PAREI !` pelo teto estourado. `app/docs/RELATO.md:3`, `app/docs/RELATO.md:1381`

## 21/12 10:20 · sessao 137a76fe5a9a · - · - · origem=Ronald (tmux)

- **RED te#187** — `app/ponto/tests/test_juiz_batida.py:35-41` e `:71-103`. Os dias 13/08 e 18/08 já possuem fixtures com pausa incompleta e 90 minutos cadastrados. Estender pela porta financeira real para exigir HE=0 e intra=0, conforme `app/docs/BACKLOG.md:1513`.
- **RED te#177** — duração 60, marcada, deve pagar 60 min de intra. Controle equivalente em `app/ponto/tests/test_intervalo_universal.py:53-59`; o teste `:60-65` espera 60 para escala não marcada e precisa passar a esperar zero.
- **Batida curta** — 60 cadastrados, 20 batidos, 40 indenizados com ambas as flags. Aval em `app/docs/PROMPTS.md:3703` e complemento em `app/docs/LEIS.md:80`.
- **Meia-noite** — fixture 19h–07h, pausa 01h–02h, jornada líquida 660 em `app/ponto/tests/test_noturno_desconta_intervalo.py:27-61`. Exigir HE=0 e intra=0 para False, HE=0 e intra=60 para True. Manter o dia da entrada e verificar também excedente real.
- **Invariante de não duplicação** — `app/ponto/tests/test_he_intra_dobrada.py:77-104`. Explicitar True na fixture atualmente sem flag (`:44-48`), preservar os três controles e adicionar equivalentes False. Porta financeira canônica e célula de jornada em `:53-75`.
- **Selo superado** — `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156-179` exige ausência de leitura da flag. Substituir pela regra comportamental autorizada, preservando o selo do leitor único em `:181-200`.
- **BRIEF** — motor e testes acima. Padrão juiz único (`app/docs/GLOSSARIO.md:12`). Escritores existentes `app/ponto/services/fechamento.py:648-676`, `:1271`, `:1449-1486`. Oráculo paralelo e consumidores de versão motor em `:1493-1532`. Recalcular pela porta existente `app/ponto/management/commands/recalcular_fechamento.py:1-24`, após DIFF e reversão conforme L-121 (`app/docs/LEIS.md:144`). Abertura após NOTURNO-NAO-APURADO, antes da LOTE, limite de três voltas (`app/docs/BACKLOG.md:2937`). Sem lei nova (`app/docs/LEIS.md:140`).

Nenhum teste executado nem arquivo alterado. Resultados dos REDs e dados individuais de produção [nao verificado]. [nao verificado]

## 21/12 10:20 · sessao 4855c51e7288 · - · - · origem=Ronald (tmux)

Censo concluído por leitura estática.

- **Resolver dia**: o formulário envia POST para `ponto:veredito_celula`, com `colab`, `data`, `motivo` e `veredito=trabalhou`. O despachante ensaia em memória, escreve a combinação vencedora por `flip_tipo` e `registrar_batida`, recompõe o turno, fecha o fio e registra a trilha. `app/templates/ponto/partials/_veredito_dia.html:47-54`, `app/ponto/urls.py:58`, `app/ponto/views.py:3611-3625`, `app/ponto/services/veredito_celula.py:398-501,526-537`.
- **Cron e fila humana**: `avaliar_fila` compartilha `grade_dia`, `dia_perfeito` e `com_flips`. Julga o antes/depois do flip e possui fallback existente pela célula. A fila mostra os humanos e o contador de automáticos. O cron das 07:49 usa `--competencia --apply`, escreve os flips aprovados pelo escritor existente e registra ocorrências. `app/ponto/services/flip_auto.py:258-328`, `app/ponto/views.py:3544-3555`, `app/config/crons.py:756`, `app/ponto/management/commands/flip_automatico.py:33-91`.
- **Proteção do cron**: comparar o conjunto de `(pk,tipo)` que chegaria à escrita. Uma quantidade igual pode esconder substituição de candidatos. A classificação também pode mudar pela passagem ao fallback. `app/ponto/services/flip_auto.py:310-327`, `app/ponto/management/commands/flip_automatico.py:38-50`.
- **Leitores do contrato de grade**: calendário, PDF, fechamento, espelho e mapa de divergência também chamam `grade_espelho_janela`. Preservar a semântica das leituras reais, com a alimentação de batidas de ensaio explicitamente localizada. `app/escala/utils.py:2488-2507`, `app/colaboradores/services/calendario.py:442-449`, `app/relatorios/pdf_espelho.py:276-285`, `app/ponto/services/fechamento.py:597-607`, `app/ponto/services/espelho.py:508-513`, `app/ponto/management/commands/mapa_divergencia.py:39-41`.

**REDs propostos pela porta**

Fixture real de banco `TestCase`, adaptando `app/ponto/tests/test_veredito_celula.py:19-44` e o POST com toast de `app/ponto/tests/test_veredito_view.py:60-74`. Escala sintética 06–18, pausa 14–15, ambos os dias de trabalho, competência aberta, usuário admin autorizado, célula com DNA dos marcos. O ciclo efetivo e as flags das batidas de col502 não estão demonstrados [nao verificado]. Materializar os turnos antes do POST e afirmar a existência da linha fechada e suas duas bordas, conforme `app/ponto/tests/test_nucleo_recompute.py:58-68`.

- 09/12: `06:00 E, 18:02 S` → `06:00 E, 14:00 S, 15:00 E, 18:02 S`. Exatamente duas novas.
- 13/12: `06:01 E, 13:01 S, 18:11 S` → `06:01 E, 13:01 S, 14:01 E, 18:11 S`. Exatamente uma nova; ausência de `15:00`.

Horários e resultados esperados provêm do aval raspado [nao verificado em execução]. Afirmar toast de sucesso, identidade/horários/tipos das reais preservados, batidas novas manuais de intervalo aprovadas pelo admin e repetição idempotente. `app/ponto/services/veredito_celula.py:483-501`, `app/ponto/tests/test_veredito_celula.py:51-62`.

Mutantes que devem morrer: usar turno gravado durante ensaio, aceitar sobras, completar pela hora fixa quando há ponta real, retipar/mover batidas reais para obter sucesso, escrever quantidade indevida de marcas e ampliar o conjunto de flips automáticos. `app/ponto/services/simular_dia.py:5-23`, `app/ponto/services/veredito_celula.py:429-471`, `app/ponto/services/flip_auto.py:310-327`.

Nenhum teste executado e nenhuma alteração na cópia. [nao verificado]

## 21/12 10:18 · sessao 43722904486a · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o mock de 5 pontas e atualizar as 8 expectativas pelo aval de 17/12 | onde: app/ponto/tests/test_ramo2b_c2_base_da_he.py:492; app/docs/CORTES.md:766

## 1. Autópsia dos 14 vermelhos

Há duas causas distintas. Os seis ERROR decorrem de uma incompatibilidade de aridade. Os oito FAIL decorrem da recuperação da entrada autorizada pelo corte de 17/12. `app/ponto/motor_calculo_v2.py:1981-1989,3084,3541`

### Seis ERROR

O mock em `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492` devolve cinco elementos. O diff passou a exigir seis nos motores 12x36 e Comercial, acrescentando a entrada da base da HE. `app/ponto/motor_calculo_v2.py:3084-3085,3541-3542`

| Teste e subcasos | Regra que protege | [nao verificado]
|---|---|
| `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` — 12x36 e Comercial (2) | Integral 760, base 700, pausa na base 20, indenização 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:514-522` |
| `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` — 12x36 e Comercial (2) | Com previsto zero, o piso incide sobre a base bruta de 720 minutos. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:529-533` |
| `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` — 07:00–07:20 e 06:40–07:00 (2) | Gozo dentro da base de 0 e 20 minutos, indenização de 60 e 40, respectivamente. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:535-543` |

**Veredito pela regra:** os seis casos protegem a L-031, a L-032, o art. 71 §4 da CLT e a decisão específica RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600. A evidência de x_2 termina no desempacotamento, antes da apuração da pausa. Violação dessas regras pelos seis ERROR [nao verificado]. `app/docs/LEIS.md:79,82,117`; `app/docs/PROMPTS.md:3071`

### Oito FAIL

A linha causal comum é `e, fe = entrada, 0.0`, em `app/ponto/motor_calculo_v2.py:1982`. Ela recupera a entrada integral, conservando `_e_he` como início da base da HE. A saída mantém o alcance anterior do RAMO2-B. `app/ponto/motor_calculo_v2.py:1952-1959,1978-1989`

| Teste e subcasos | Mecanismo da falha | [nao verificado]
|---|---|
| `test_RED_as_duas_pontas_juntas_nao_geram_HE` (1) | Recupera 9 minutos antes das 19h. Trabalhado 666 → 675; base líquida 660. A asserção de HE zero passou antes do FAIL. `app/ponto/tests/test_janela_he_saida.py:82-91` |
| `test_RED_so_a_entrada_18h51_conta_do_marco` (1) | Recupera os mesmos 9 minutos, sem cauda de saída. Trabalhado 660 → 669. `app/ponto/tests/test_janela_he_saida.py:100-104` |
| `test_pausa_colada_na_entrada_efetiva_e_a_mesma_do_motor` — 12x36 e Comercial (2) | Entrada 18:40 recuperada acrescenta 20 minutos brutos e 10 de pausa descontada. Trabalhado 780 → 790; pausa 20 → 30; base 700 e indenização 40. `app/ponto/tests/test_ramo2b_c2h_saida.py:228-256`; `app/ponto/motor_calculo_v2.py:3090-3126,3557-3584` |
| `test_segmentos_descontam_a_pausa_colada_na_entrada_efetiva` — 12x36 e Comercial (2) | Entrada efetiva passa de 19:00 para 18:40. O intervalo integral passa a começar às 18:50. O FAIL ocorre antes da medição dos segmentos. `app/ponto/tests/test_ramo2b_c2h_saida.py:266-283`; `app/ponto/motor_calculo_v2.py:3092-3095,3557-3560` |
| `test_releitura_e_alimentacao_seguem_desconto_do_motor` — fim 00:00 e 07:00 (2) | O carimbo da pausa passa de 19:00–19:20 para 18:50–19:20. O FAIL antecede a releitura e a alimentação. `app/ponto/tests/test_ramo2b_c2u_escopo.py:38-58`; `app/ponto/motor_calculo_v2.py:3092-3105` |

## 2. Julgamento pela regra — L-110

**Os oito FAIL guardam expectativas de entrada superadas pelo aval vigente.** O corte ENTRADA-IGUAL-SAIDA-V2-1712-1915 autoriza a entrada anterior ao marco no trabalhado e no noturno, para turnos que cruzam a meia-noite no 12x36 e no Comercial. `app/docs/CORTES.md:766`

A autorização alcança inclusive as antecipações diurnas das fixtures. O critério escrito é o horário do **turno previsto**, cuja autoridade verifica `hf <= hi`. `app/escala/servico_jornada.py:104-111`

A L-097 continua exigindo classificação da HE pela janela. As regras de pausa dentro da base e indenização continuam aplicáveis pela L-031, L-032 e pelo aval de 26/11. `app/docs/LEIS.md:79,82,117`; `app/docs/PROMPTS.md:3071`

Portanto, restaurar os oito números antigos pelo motor violaria o corte posterior. Certificá-los novamente exige aplicar a regra vigente, conforme a L-110. `app/docs/CORTES.md:766`; `app/docs/LEIS.md:138`

## 3. Menor ajuste para recuperar a inteira

**Nos seis ERROR**, alterar uma linha da fixture:

`app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`

```diff
- return_value=(entrada, saida, 0, 0, marco)
+ return_value=(entrada, saida, 0, 0, marco, entrada)
```

A entrada da fixture já coincide com o marco das 19h. Todas as asserções permanecem válidas pela regra. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:474-477,514-543`

**Nos oito FAIL**, atualizar as expectativas e os comentários pela emenda autorizada.

| Local | Expectativa derivada da regra vigente |
|---|---|
| `app/ponto/tests/test_janela_he_saida.py:90,103` | Trabalhado 675 e 669. Preservar HE zero. |
| `app/ponto/tests/test_ramo2b_c2h_saida.py:256` | `(790, 700, 30, 40)`. Preservar HE zero na releitura. |
| `app/ponto/tests/test_ramo2b_c2h_saida.py:272-283` | Entrada 18:40, pausa 18:50–19:20. Medidas integral/base 790/700, pausas 30/20, divergências zero. |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:42-58` | Pausa carimbada desde 18:50 nos dois casos. Até 00:20, `(340, 0)`; até 07:20, `(730, 30)`. |

Valores derivados dos portões de desconto e das duas pontas da base. `app/ponto/motor_calculo_v2.py:3088-3126,3545-3584`; `app/ponto/calculador/alimentacao.py:152-185`; `app/ponto/calculador/periodo.py:759-773`

Preservar integralmente as testemunhas:

- **Col200, par cru:** uma única parcela de `180 × 8/7` minutos legais, sem duplicação na releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:5585-5611`
- **Folga noturna:** 240 minutos de relógio, adicional pela régua cadastrada, bloqueio de HE preservado. `app/ponto/tests/test_he100_dia_sem_previsto.py:370-395`
- **Entrada noturna:** 390 minutos trabalhados e noturnos, base 360, HE zero, teto de pontualidade respeitado e controle dos regimes excluídos. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:326-365`

O menor ajuste identificado para os 14 vermelhos está nos testes. O retorno efetivo ao verde e a inteira integrada [nao verificado]. [nao verificado]

## 4. Dinheiro se a e5b pousar como está

| Classe de dia | Efeito deduzido do código |
|---|---|
| Folga noturna bloqueada, HE pendente ou recusada | Passa a pagar adicional noturno. Trabalhadas, FT pagável e HE continuam zeradas pelo bloqueio. `app/ponto/motor_calculo_v2.py:1660-1678` |
| Mesmo par cru repetido na mesma jornada de folga bloqueada | Adicional contado uma vez. Na fixture sintética do col200, 205,7143 minutos legais. `app/ponto/motor_calculo_v2.py:2764-2776`; `app/ponto/tests/test_o280_bateria_da_lei.py:5585-5598` |
| Turno que cruza com entrada antecipada | Aumenta o trabalhado líquido e, quando houver sobreposição noturna, o adicional conforme CCT. A HE continua calculada pela base recortada. `app/ponto/motor_calculo_v2.py:1092-1115,3088-3133,3545-3588` |
| Antecipação diurna dos oito FAIL | Aumenta o trabalhado líquido. A própria cabeça recuperada está fora da faixa noturna das 22h–05h. `app/ponto/motor_calculo_v2.py:82-119`; `app/ponto/tests/test_janela_he_saida.py:82-104` |

O adicional chega à lavratura e à rubrica 25 do TXT. O fator de redução é 8/7 ou 1 conforme o cadastro. `app/ponto/services/dia_pago.py:203,238-240`; `app/folha/export.py:437-462`; `app/ponto/motor_calculo_v2.py:1110-1115`

**Ressalva de alcance monetário:** recuperar a entrada pode fazer o par ultrapassar o gatilho de desconto de pausa de 360 minutos no 12x36 ou 240 no Comercial. Nessa classe limítrofe, a pausa dentro da base passa a ser descontada e a HE pode cair indiretamente. Isso merece conferência pelo alcance do aval, que destina a entrada recuperada ao trabalhado e ao noturno. `app/ponto/motor_calculo_v2.py:3099-3115,3563-3573`; `app/docs/CORTES.md:766`

O registro anterior do corte indica 9 colaboradores e 862 minutos de noturno na competência 11. `app/docs/CORTES.md:766` O impacto efetivo da e5b nas competências 11 e 12, os valores em reais, a unidade dos 205 minutos de produção do col200 e a incidência da classe limítrofe [nao verificado].

**Conclusão:** corrigir o contrato do mock, adequar as oito expectativas à regra já autorizada e conferir o efeito limítrofe antes do pouso. A base normativa está nos cortes existentes, observada a L-117. `app/docs/CORTES.md:755,766`; `app/docs/LEIS.md:140`

## 21/12 10:18 · sessao b8166cf0387e · - · - · origem=Ronald (tmux)

- **HE zero, noturno recuperado:** folga com previsto zero, janela ativa e autorização pendente ou recusada conserva o adicional, mantendo bloqueado o trabalhado e a HE. Feriado isolado conserva o bloqueio integral. `app/ponto/motor_calculo_v2.py:1624-1678`, `app/docs/CORTES.md:755`.
- **Turnos que cruzam a meia-noite, 12x36 e Comercial:** a entrada recuperada aumenta o trabalhado líquido e o noturno quando incide na janela noturna. A base da HE conserva o marco de entrada e a pausa dentro dos marcos. `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:3084-3133`, `:3541-3588`.
- Nos oito FAIL, os valores divergentes representam a aplicação da regra superveniente da entrada. A HE dos exemplos permanece zero onde testada, com base de 700 minutos no c2h. `app/ponto/tests/test_janela_he_saida.py:85-104`, `app/ponto/tests/test_ramo2b_c2h_saida.py:247-284`, `app/docs/CORTES.md:766`.
- Há possibilidade de alteração indireta da base quando a recuperação atravessa o limiar de desconto de pausa. Incidência concreta [nao verificado]. `app/ponto/motor_calculo_v2.py:3100-3115`, `:3563-3573`.
- O adicional chega à rubrica 25 em horas legais. A conversão usa 8/7 ou 1 conforme a régua cadastrada. HE noturna permanece subconjunto da HE exportada. `app/ponto/motor_calculo_v2.py:1106-1115`, `app/ponto/services/fechamento.py:1215-1244`, `app/folha/export.py:441-462`, `app/docs/LEIS.md:85-86`.
- O impacto financeiro efetivo da e5b por colaborador, competência e valor monetário permanece [nao verificado].

## 21/12 10:17 · sessao 5ce42e2996cf · - · - · origem=Ronald (tmux)

Os oito FAIL decorrem diretamente da recuperação de entrada em `app/ponto/motor_calculo_v2.py:1981-1982`, autorizada pelo corte posterior `app/docs/CORTES.md:766`.

| Vermelhos | Expectativa revista pela regra |
|---|---|
| `test_janela_he_saida.py:90,103` (2) | Trabalhado 675 e 669, respectivamente. HE zero. Base 660. |
| `test_ramo2b_c2h_saida.py:256` (2) | `(790,700,30,40)` — trabalhado, base, pausa descontada, indenização. |
| `test_ramo2b_c2h_saida.py:272` (2) | Entrada 18:40, pausa 18:50–19:20. Segmentos integral/base 790/700, pausas 30/20. |
| `test_ramo2b_c2u_escopo.py:47` (2) | Pausa carimbada 18:50–19:20 nos dois casos. Até 00:20, `(340,0)`; até 07:20, `(730,30)`. |

Cálculos deduzidos de `app/ponto/motor_calculo_v2.py:3088-3126,3545-3584`, `app/ponto/calculador/alimentacao.py:152-185` e `app/ponto/calculador/periodo.py:759-771`. Execução das expectativas revistas [nao verificado].

O menor ajuste compatível com o aval é atualizar essas expectativas antigas, preservando as asserções de HE, recorte de base, pausa e concordância entre leitores. Forçar os números antigos pela produção contrariaria `app/docs/CORTES.md:766` e a L-110, `app/docs/LEIS.md:138`.

Apenas os dias de turno que cruza no 12x36 e Comercial entram nesse alcance. Nas fixtures vermelhas, a antecipação é anterior às 22h, sem ganho de noturno pela entrada recuperada. `app/escala/servico_jornada.py:104-111`, `app/ponto/motor_calculo_v2.py:1092-1114`.

Há uma classe limítrofe a conferir: recuperar entrada pode acionar o desconto de pausa pelo limiar de duração integral, reduzindo indiretamente a base HE. `app/ponto/motor_calculo_v2.py:3094-3115,3560-3573`. Frequência e dinheiro em produção [nao verificado].

## 21/12 10:16 · sessao 643a5fa5c4e5 · - · - · origem=Ronald (tmux)

Seis ERROR têm a mesma causa: o mock de `_janela_do_par` devolve cinco elementos, enquanto os dois motores passaram a pedir e desempacotar seis. A porta real mantém a aridade determinada pelas opções. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`, `app/ponto/motor_calculo_v2.py:1961-1989,3084,3541`.

| Teste | ERROR | Regra preservada | [nao verificado]
|---|---:|---|
| `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` | 2 | Integral 760, base 700, pausa na base 20, suprimido 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:514-522` |
| `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` | 2 | Piso do Art. 71 sobre base bruta 720 quando previsto é zero. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:529-533`, `app/ponto/calculador/regras.py:841-859` |
| `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` | 2 | Pausa após marco abate zero da base, pausa anterior abate 20. Indenização respectivamente 60 e 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:535-543` |

Esses testes guardam L-031, L-032, L-097 emendada e o aval específico RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600. `app/docs/LEIS.md:79,82,117`, `app/docs/PROMPTS.md:3071`.

**Ajuste mínimo** em `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`, acrescentar a sexta ponta ao mock:

```python
return_value=(entrada, saida, 0, 0, marco, entrada)
```

A fixture começa no próprio marco, às 19:00. A recuperação autorizada de entrada não altera suas medidas. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:474-477`, `app/ponto/motor_calculo_v2.py:3087-3126,3545-3584`.

Preservar todas as asserções e o contrato de quatro e cinco elementos dos demais chamadores. `app/ponto/tests/test_ramo2b_c2x_janela.py:28-42`. Resultado após o ajuste [nao verificado].

## 21/12 10:15 · sessao 16ba80576820 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: incorporar os achados da guarda após o pouso da jp4 e fechar as lacunas de prova | onde: app/docs/CORTES.md:918-921

## 1. Placar da reconciliação

A lista nominal recuperada pelo x_2 coincide com o lote de 35 fichas registrado pela P2. A permanência agora exige violação comprovada, conforme o corte V3. `app/docs/RELATO.md:3747`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-68`.

| Disposição | Fichas |
|---|---:|
| Permanecem | 22 |
| Saíram | 2 |
| Duplicadas | 4 |
| Lacunas de prova | 7 |
| **Total reconciliado** | **35** |

**Lacunas nominais = 0.** A soma fecha sobre os 35 IDs do x_2, com as provas individualizadas abaixo.

## 2. Reconciliação ficha a ficha

A camada indicada corresponde ao papel da função onde ocorre a violação. Quando necessário, indico também a camada da autoridade consultada, seguindo `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24-40`.

### Colaboradores e API

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| CO18 | Quantos dias úteis multiplicam VT e VA? | 3 | **Duplicada de IN07.** Os dias úteis já vêm da autoridade. O recálculo encontrado é o do custo do VT. `app/inteligencia/views.py:148,152,452,460`, `app/colaboradores/models.py:821-826,993-1006`. |
| CO45 | Que lançamentos entram na conferência, CSV e consulta pessoal? | 3 | **[nao verificado].** CSV por competência e ativos, consulta pessoal de todas as competências. Equivalência dos universos e cura histórica sem prova. `app/colaboradores/views.py:2044-2046,2072`, `app/docs/RELATO.md:1790`. |
| CO48 | Que linha de VT e valor de VA entram na configuração? | 3 | **Duplicada de IN07** quanto aos sítios R, que repetem o custo. A configuração permanece em `app/colaboradores/views.py:2269-2293,2310-2341`. A fórmula está em `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:826`. |
| AP12 | De quem é o PDF e quando o download sela o visto? | 0/3 | **Duplicada de HL26** quanto ao primeiro visto. As guardas de acesso dos canais possuem recortes próprios. `app/api/views.py:1215-1218,1235-1240`, `app/holerite/views.py:1236-1249,1296`. |
| AP13 | Quando o titular pode assinar ciência? | 0/3 | **Duplicada de HL28** quanto ao ato persistente da ciência. `app/api/views.py:1274-1291`, `app/holerite/views.py:1521-1537`. |
| AP20 | Que opção de hora é ofertável? | 3 | **Permanece.** `_opcoes_servidas` reproduz a recusa de `OUTRO_MOTIVO` da guarda da resposta. `app/api/views.py:2480-2487,2500`, `app/chamados/services/disputa_emissao.py:1604-1622`. |
| AP24 | Quando prontidão vem de snapshot, empresa ao vivo ou frota? | 3 | **[nao verificado].** Os caminhos agregam recortes diferentes e consultam vereditos publicados. A equivalência necessária para provar o recálculo permanece aberta. `app/api/views_mensageria.py:206-245,261-314`, `app/inteligencia/calculadores.py:182-235`. |
| AP28 | Quem aparece sem plano, adesão ou código cadastral? | 3 | **Permanece** pela componente adesão, com os leitores irregulares identificados no x_1. A API já consulta `ids_com_adesao`. O R histórico relativo à validade do código continua [nao verificado], pois código ausente e código inválido são perguntas distintas. `app/api/views_mensageria.py:1234-1263,1289-1302`, `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161`, `app/colaboradores/services/cadastro.py:53-60`. |

### Relatórios e holerite

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| RL09 | Em qual universo medir e publicar divergência? | 3 | **Saiu.** LIMPEZA-1 retirou `bin/gate_cobranca.sh`. Os leitores atuais preservam a ausência de medição como `None` ou `?`. `app/docs/LAPIDES.md:1010`, `app/docs/CORTES.md:747`, `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332`. |
| RL18 | Que pessoas compõem o lote conforme situação? | 3 | **[nao verificado].** Seleção explícita de IDs e seleção por situação representam recortes diferentes. `app/relatorios/views.py:1263-1269`, `app/relatorios/services.py:124-130,247`, `app/relatorios/lote_espelho.py:200-208`. |
| HL07 | Quem conta como publicado, ausente ou transferido? | 3 | **Permanece.** Com primeira sequência assinada e segunda sem ciência, a matriz pode produzir âmbar e o resumo indicar zero sem ciência. `app/holerite/matriz.py:59-76,154-160,207,262-265,455-475`, `app/holerite/views.py:295-305`. |
| HL23 | Quando avulso publica ou substitui? | 1/2 | **[nao verificado].** Substituição avulsa e publicação incremental possuem guardas e atos distintos. A identidade do R histórico permanece sem demonstração. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-448,490-510`. |
| HL26 | Que entrega carimba sessão ou visto? | 0 | **Permanece.** Dois escritores do primeiro visto. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240`. |
| HL27 | Que fato satisfaz a prova de entrega? | 3 | **Permanece.** O JavaScript habilita a ação de ciência pelo clique, enquanto a porta consulta a prova de entrega. `app/templates/holerite/meus.html:24-36,49-55`, `app/holerite/views.py:1486-1503,1526`. |
| HL28 | Quando o titular assina e qual ato único fica? | 0 | **Permanece.** Dois escritores da assinatura. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291`. |
| HL31 | Que estados entram no CSV da célula? | 3 | **Permanece.** CSV usa igualdade individual de estado onde a gaveta usa o conjunto de estados do filtro. `app/holerite/views.py:397-413,434,1079`, `app/holerite/matriz.py:379-380`. |

### Férias

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| FE05 | Qual ciclo permite oferecer agendamento? | 3 | **Permanece.** O template repete `pode_agendar`. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`. |
| FE06 | Quando oferecer venda e qual quantidade gravar? | 3 | **[nao verificado].** A prévia consulta o teto publicado e calcula a quantidade solicitada. Equivalência integral com o predicado de oferta sem prova. `app/core/views_ia.py:544-552`, `app/ferias/models.py:237-242`, `app/ferias/services.py:337-357`. |
| FE07 | Que ciclo pode ser excluído? | 3, porta | **Permanece.** Coordenada recuperada. A porta reproduz a condição de inexistência de agendamentos vivos. `app/ferias/models.py:245-246,296-307`, `app/ferias/services.py:881-894`. |
| FE08 | Qual agendamento oferece cancelamento comum? | 3 | **Permanece.** `saldo.html` oferece pelo estado gravado, sem considerar o início do gozo conforme o juiz temporal. `app/templates/ferias/saldo.html:70-77`, `app/ferias/models.py:334-341`, `app/ferias/views.py:846`. |
| FE09 | Que estado admite correção administrativa? | 3, porta | **Permanece.** Duplicidade entre `RECUSA_*` e `pode_cancelar_admin` expressamente registrada. A cura `96796e7a` impediu cancelamento duplo, mas a regra duplicada segue aberta. `app/ferias/models.py:344-355`, `app/ferias/services.py:695-696`, `app/docs/BACKLOG.md:2321,2558`. |
| FE25 | Que empresa e situação selecionam o PDF? | 3 | **Permanece.** Lista e PDF recompõem o filtro de vencendo, e há repetição também no recorte sem agendamento. `app/ferias/views.py:40,65-75`, `app/relatorios/services.py:312-321`, `app/ferias/models.py:255-261`. |

### Pautas, configuração e inteligência

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| PA03 | Que universo compara pago e devido e em qual grupo cai a pessoa? | 2/3 | **[nao verificado].** O comando mede lista explícita e o corretor de folgas mede competências afetadas pela edição. Ambos consultam o recálculo de fechamento. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-144`, `app/escala/folgas.py:794-853`. |
| PA10 | Quando gravar leitura, conclusão automática ou cancelamento? | 3 | **Permanece** pela oferta de cancelamento. A view repete `not p.feito_em` no universo que a porta já verifica. `app/pautas/views.py:58`, `app/pautas/services.py:322-338,352-371`. |
| CF02 | Que elos rodam depois da raiz, com qual ordem? | 3 | **Permanece** no componente de ordenação. A sombra reconstrói o percurso dos gatilhos cuja ordem deve acompanhar a cadeia real. `app/config/crons.py:1962-2007,2077-2095`. |
| IN06 | Que datas e empresa o painel aceita ou assume? | 3 | **Permanece.** Autoridade devolve `data_fim`, mas o template transmite `hoje`, podendo alterar o recorte do detalhe. `app/inteligencia/views.py:32-51,72,240,517`, `app/templates/inteligencia/index.html:33,255`. |
| IN07 | Quais valores de VA e VT compõem total e detalhe? | 3 | **Permanece.** VT repete `custo_mensal` e VA possui duas fórmulas respondedoras do custo. `app/colaboradores/models.py:821-826`, `app/inteligencia/views.py:152-160,460-481`. |
| IN08 | Que indicadores e limites de jornada entram no detalhe e PDF? | 3 | **Permanece.** Limiar de extras acima de dez horas repetido no painel e detalhe. `app/inteligencia/views.py:126,388`. |

### Fichas c5

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| H15 | Quantos minutos fixos de HE declara a escala? | 1, autoridade | **Permanece.** O produtor de DNA repete a conversão do juiz e é efetivamente chamado pela porta da célula. Camada formal do produtor [nao verificado]. `app/escala/models.py:319-333`, `app/ponto/management/commands/gerar_celulas.py:128-131,349`, `app/ponto/portas/celula.py:1419,1471,1480`. |
| NE2 | Qual é a data-limite da âncora do vínculo? | 1, com caminho consumidor 3 | **Permanece.** Dois respondedores da mesma expressão. `app/escala/models.py:1113`, `app/escala/services/fase_na_tela.py:23-25`. |
| NC4 | Qual resposta admite validação em lote sob trava? | 3 | **Permanece.** O comando usa o juiz genérico, que classifica em A escolha afirmativa classificada em C pelo juiz específico do lote. `app/chamados/juizes.py:2244-2257`, `app/chamados/services/validacao.py:1347-1383`, `app/chamados/management/commands/validar_classe_a.py:41,79-82`. |
| NK25 | Quando a associação do código é inequívoca e qual unidade fica? | 3 | **Permanece.** O PDF escolhe descrição arbitrariamente quando a associação é ambígua e a FK está ausente. `app/folha/rubricas.py:11-31`, `app/folha/pdf_export.py:86-101`, `app/folha/models.py:54-61,261-277`. |
| NK28 | Quando a tentativa é falha, divergente ou zero? | 2/3 | **[nao verificado].** Leitor atual consome `estado_da_porta`. Ocorrência do R histórico e cura correspondente sem prova. `app/folha/porta_export.py:1237-1254,1367,1428-1434`, `app/docs/RELATO.md:1790`. |
| NK30 | Como repartir vigências e combinar resultados? | 2/3 | **Saiu.** Ambos os caminhos consultam `apurar_por_fatia`. O ramo sem vigência preserva o universo de batidas da tela por corte explícito. `app/ponto/services/fechamento.py:167-209,991-994`, `app/ponto/services/espelho.py:1223-1246`. Commit específico posterior ao P0 [nao verificado]. |
| NK31 | Quando aplicações empatam e qual consequência? | 3 | **Permanece.** A apresentação considera todas as aplicações ativas, mas o juiz exige vigência na competência. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:254-274`, `app/templates/core/config/aplicacoes.html:47-51,67-71`. |

**Conferência do subtotal:** 22 + 2 + 4 + 7 = **35**.

HL19 permanece uma remissão a HL31, conforme x_2, e a divergência do CSV continua demonstrada em `app/holerite/views.py:1079`.

## 3. Casamento das nove perguntas do x_1

| Pergunta | Correspondência no lote nominal | Prova viva |
|---|---|---|
| Pode agendar férias? | **FE05, mesma** | `app/ferias/models.py:234`, `app/templates/ferias/saldo.html:46` |
| Quem pertence ao filtro da célula? | **HL31, mesma** | `app/holerite/views.py:434,1079` |
| Silêncio continua vigente? | **TELA-26, nova perante as 35** | `app/chamados/models.py:561-565`, `app/templates/chamados/partials/_busca_arquivados.html:48` |
| Quais batidas apuráveis determinam a última marca viva? | **Nova perante as 35** | `app/ponto/turnos.py:2992-3024`, `app/colaboradores/services/ficha.py:145`, `app/ponto/services/deslogados.py:174-175` |
| Já aderiu ao ponto? | **AP28, mesma componente** | `app/ponto/services/adesao.py:48-65`, `app/api/views_mensageria.py:1254-1263`, `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161` |
| Período está vencido? | **TELA-49, nova expressão de apresentação perante as 35**, relacionada ao estado selecionado em FE25 | `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53` |
| Período está vencendo nos próximos 60 dias? | **FE25 / TELA-107, mesma componente** | `app/ferias/views.py:65`, `app/relatorios/services.py:319,352`, `app/ferias/models.py:255-261` |
| Pode enviar para confirmação? | **Nova perante as 35** | `app/ferias/views.py:946-956`, `app/templates/ferias/_secao_colab.html:124-125` |
| Pode oferecer cancelamento normal? | **FE08, mesma** | `app/ferias/models.py:340-341`, `app/templates/ferias/saldo.html:70-77` |

**Subtotal do casamento:** cinco correspondências com o lote nominal e quatro perguntas adicionais. O inventário nominal das demais 588 fichas da P0 permanece [nao verificado]. Portanto, a novidade perante toda a P0 permanece [nao verificado].

## 4. NE2

| Elemento | Identificação |
|---|---|
| Pergunta | Qual é a data-limite admissível da âncora? |
| Autoridade | `EscalaColaborador.recusa_ancora_futura`, que calcula o limite em `app/escala/models.py:1085-1118`. |
| Respondedor redundante | `teto_da_ancora(hoje, data_inicio)`, função autônoma que devolve a mesma data em `app/escala/services/fase_na_tela.py:23-25`. |
| Leitor direto do redundante | `ancora_da_marcacao`, `app/escala/services/fase_na_tela.py:28-37`. |
| Leitores indiretos | `fase_sugerida`, `app/escala/services/fase_na_tela.py:72,86`, e `app/colaboradores/views_fase.py:60,64,119-134`. |
| Leitores da autoridade | `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185-189`. |
| Apresentação | `app/templates/colaboradores/partials/_fase_12x36.html:19,26,34,38,43`, `app/templates/colaboradores/painel_vinculo.html:172-174`. |

**Classificação:** pergunta elementar de camada 1, com segundo respondedor utilizado pelo caminho de camada 3. A identidade é contada uma vez, na camada 1. `app/escala/models.py:1113`, `app/escala/services/fase_na_tela.py:23-37`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24`.

Consumidores dinâmicos ou externos [nao verificado].

## 5. Camada 0 — revisão do censo anterior

O x_4 demonstra irregularidades de escrita que o x_1 deixou fora do placar. A L-007 exige escritor canônico por estado. `app/docs/LEIS.md:65`.

| Pergunta violada | Escritores vivos | Ficha |
|---|---|---|
| Quando ocorreu o primeiro visto do holerite? | `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` | HL26 / AP12 |
| Quando foi registrada a ciência? | `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` | HL28 / AP13 |
| Quando houve aviso bem-sucedido do holerite? | `app/holerite/servicos.py:112-114`, `app/holerite/views.py:1762-1772`, `app/holerite/management/commands/lembrar_holerites.py:94-104` | Adicional ao lote de 35 |

**Camada 0 = 3 perguntas violadas, envolvendo sete sítios de escrita.**

O universo examinado compreende as 12 perguntas factuais do x_1, acrescidas de primeiro visto e aviso de holerite. Das 14, três possuem irregularidade comprovada. As outras onze correspondem aos fatos abaixo, nos sítios examinados.

| Fato | Referência |
|---|---|
| Batida | `app/ponto/models.py:25-72`, `app/ponto/registro_batida.py:171-230` |
| Publicação de holerite | `app/holerite/models.py:103-123`, `app/holerite/motor.py:490-510` |
| Lote de holerites | `app/holerite/models.py:7-30` |
| TXT entregue | `app/folha/models.py:75-101,145-188` |
| Célula editada | `app/escala/models.py:1793-1801,1837-1861` |
| Ausência | `app/ponto/models.py:665-779` |
| Vínculo | `app/escala/models.py:1007-1039` |
| Histórico do vínculo | `app/colaboradores/models.py:548-582` |
| Tipo de escala | `app/escala/models.py:23-79` |
| Folga pontual | `app/escala/models.py:1740-1763`, `app/ponto/precedencia.py:226-250`, `app/escala/alimentacao.py:83-104` |
| Silêncio do chamado | `app/chamados/models.py:104,561-565` |

Duas questões de escrita ainda merecem classificação:

- Publicação avulsa e incremental, com identidade dos atos [nao verificado]. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-510`.
- Leitura e conclusão de pauta, com operações humanas e automáticas numa mesma porta. A equivalência de seus atos para efeito da contagem permanece [nao verificado]. `app/pautas/services.py:245-319`, `app/pautas/tests/test_contract_um_escritor.py:18-19,35-60`.

## 6. Camada 3 — contador fechado do universo reconciliado

Às nove perguntas do x_1 somam-se as seguintes quinze, deduplicadas pelos sítios e perguntas comprovados.

| Pergunta adicional | Ficha | Prova |
|---|---|---|
| Opção de hora ofertável | AP20 | `app/api/views.py:2480-2487` |
| Universo de documentos e ciência | HL07 | `app/holerite/matriz.py:154-160,262-265` |
| Prova de entrega para oferecer ciência | HL27 | `app/templates/holerite/meus.html:49-55` |
| Elegibilidade de exclusão de período | FE07 | `app/ferias/services.py:881-894` |
| Elegibilidade da correção administrativa | FE09 | `app/ferias/services.py:695-696` |
| Oferta de cancelamento de pauta | PA10 | `app/pautas/views.py:58` |
| Ordem dos elos encadeados | CF02 | `app/config/crons.py:2077-2095` |
| Recorte temporal do painel | IN06 | `app/inteligencia/views.py:32-51`, `app/templates/inteligencia/index.html:255` |
| Custo do VT | IN07 / CO18 / CO48 | `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:821-826` |
| Custo do VA | IN07 | `app/inteligencia/views.py:155-160,474-481` |
| Limiar de alerta de HE | IN08 | `app/inteligencia/views.py:126,388` |
| Elegibilidade da validação em lote | NC4 | `app/chamados/management/commands/validar_classe_a.py:41`, `app/chamados/services/validacao.py:1347-1383` |
| Associação de rubrica no PDF | NK25 | `app/folha/pdf_export.py:86-101` |
| Consequência do empate de aplicações | NK31 | `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:254-274` |
| Competência pré-selecionada | Pendência já registrada | `app/core/juizes.py:837-838`, `app/folha/views.py:100-109`, `app/ponto/janelas.py:36-45,72-75` |

A última pendência possui contraprova estática. Em empresa com corte dia 21, no dia 21/12 a competência corrente termina em janeiro, enquanto o seletor assume dezembro. `app/ponto/janelas.py:22-45`, `app/folha/views.py:100-103`.

**Camada 3 = 9 + 15 = 24 perguntas violadas.** IN07 contribui com duas perguntas componentes independentes, VT e VA. NE2 está reservado à camada 1 e H15 aguarda classificação do produtor derivado. `app/inteligencia/views.py:152-160,460-481`, `app/escala/services/fase_na_tela.py:23-25`, `app/ponto/management/commands/gerar_celulas.py:128-131`.

## 7. Totais por camada

| Camada | Contador comprovado | Universo contado |
|---|---:|---|
| 0 — Fato cru | **3** | Perguntas de escrita comprovadamente violadas entre os 14 fatos e carimbos examinados. |
| 3 — Consumidor | **24** | União deduplicada das nove perguntas do x_1, das violações consumidoras demonstradas na reconciliação das 35 e da competência pré-selecionada. |
| **Total C0 + C3** | **27** | As 27 perguntas individualizadas nas seções 3, 5 e 6. |

O contador fecha sobre esse universo nominal comprovado. A cobertura exaustiva das 623 fichas da P0 e de todos os escritores e consumidores da aplicação permanece [nao verificado]. O P0 registrou 1.031 faces em 623 fichas. `app/docs/RELATO.md:90,503,4332`.

## 8. Reservado para depois do pouso da jp4 [nao verificado]

- Extrair as arestas proibidas, ciclos, respondedores redundantes e recalculadores efetivamente encontrados pela guarda. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:69-78`.
- Reconciliar as 101 de 103 perguntas classificadas na P3a, o passivo de `status_do_dia_lavrado` e as 175 arestas da P3d, com uma proibida registrada e zero cicl

[truncado em 20000 de 20887 caracteres]

## 21/12 10:12 · sessao eafd1aef3baf · - · - · origem=Ronald (tmux)

**16 fichas reconciliadas nominalmente.** 6 permanecem, 1 saiu, 4 duplicam outras fichas e 5 têm comprovação semântica pendente.

| ID | Camada do sítio | Disposição e prova |
|---|---:|---|
| CO18 | 3 | Duplicada de IN07. Os dias úteis já vêm da autoridade. O recálculo é do custo mensal de VT. `app/inteligencia/views.py:148,152,452,460`, `app/colaboradores/models.py:821-826,993-1006` |
| CO45 | 3 | [nao verificado]. CSV por competência e ativos, consulta pessoal de todas as competências. `app/colaboradores/views.py:2044-2046,2072` |
| CO48 | 3 | Duplicada de IN07 nos sítios R. `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:826` |
| AP12 | 0 | Duplicada de HL26 quanto ao visto. A guarda de acesso distingue expressamente API e web. `app/api/views.py:1215-1218,1235-1240`, `app/holerite/views.py:1236-1249,1296` |
| AP13 | 0 | Duplicada de HL28. `app/api/views.py:1274-1291`, `app/holerite/views.py:1521-1537` |
| AP20 | 3 | Permanece. Opções de hora filtradas pelo consumidor, repetindo a recusa de `OUTRO_MOTIVO`. `app/api/views.py:2480-2487,2500`, `app/chamados/services/disputa_emissao.py:1604-1622` |
| AP24 | 3 | [nao verificado]. Agregação de prontidão por snapshot ou consulta ao juiz, sem equivalência indevida demonstrada. `app/api/views_mensageria.py:206-245,261-314`, `app/inteligencia/calculadores.py:182-235` |
| AP28 | 3 | [nao verificado]. Ausência de código e validade numérica são perguntas distintas. Adesão já consulta sua autoridade. `app/api/views_mensageria.py:1234-1263,1289-1302`, `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:989-997` |
| RL09 | 3 | Saiu pela LIMPEZA-1. Script removido e ausência de medição preservada nos leitores. `app/docs/LAPIDES.md:1010`, `app/docs/CORTES.md:747`, `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332` |
| RL18 | 3 | [nao verificado]. Escolha explícita de IDs distinta da seleção por situação. `app/relatorios/views.py:1263-1269`, `app/relatorios/services.py:124-130,247`, `app/relatorios/lote_espelho.py:200-208` |
| HL07 | 3 | Permanece. Matriz conta pessoa com documento sem ciência, resumo/drawer considera primeira sequência. Primeira assinada e segunda sem ciência produzem âmbar e zero pessoas sem ciência no resumo. `app/holerite/matriz.py:59-76,154-160,207,262-265,455-475`, `app/holerite/views.py:295-305`, `app/templates/holerite/_quadrinho_celula.html:13-15` |
| HL23 | 1/2 | [nao verificado]. Guardas vivas, mas publicação incremental e substituição avulsa são atos distintos. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-448,490-510` |
| HL26 | 0 | Permanece. Dois escritores do primeiro visto. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` |
| HL27 | 3 | Permanece na oferta da ciência. JS habilita por clique, independentemente da prova que o servidor consulta. `app/templates/holerite/meus.html:24-36,49-55`, `app/holerite/views.py:1486-1503,1526` |
| HL28 | 0 | Permanece. Dois escritores da assinatura. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` |
| HL31 | 3 | Permanece. CSV diverge do filtro universal. `app/holerite/views.py:397-413,434,1079`, `app/holerite/matriz.py:379-380` |

**Camada 0 adicional.** O carimbo de aviso do holerite possui três escritores vivos. `app/holerite/models.py:134-135`, `app/holerite/servicos.py:112-114`, `app/holerite/views.py:1762-1772`, `app/holerite/management/commands/lembrar_holerites.py:94-104`. A operação representa um push entregue ao titular. As rotas estão em `app/holerite/urls.py:14-15,39`. A execução automática do lembrete em produção permanece [nao verificado], conforme `app/config/crons.py:1495`.

Total comprovado neste recorte, fora das perguntas de outros exploradores, de três perguntas violadas de C0 — visto, assinatura e aviso — e quatro de C3 — AP20, HL07, HL27 e HL31.

## 21/12 10:12 · sessao 244cf8438bb3 · - · - · origem=Ronald (tmux)

**Subtotal 12/12 fichas nominais:** 10 permanecem, 0 saíram, 0 duplicadas internas e 2 com violação ou cura [nao verificado]. Base nominal x_2, conferida em `app/docs/RELATO.md:3747`.

| ID | Pergunta e camada do leitor irregular | Disposição e código vivo |
|---|---|---|
| FE05 | Oferta de agendamento, C3 | Permanece. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`. |
| FE06 | Venda e quantidade, C3 | [nao verificado]. O preview calcula quantidade solicitada e consulta teto publicado. `app/core/views_ia.py:544-552`, `app/ferias/models.py:237-242`, `app/ferias/services.py:337-357`. |
| FE07 | Elegibilidade da exclusão, C3/porta | Permanece. A porta decide pela contagem do mesmo conjunto de estados vivos. `app/ferias/models.py:245-246,296-307`, `app/ferias/services.py:881-894`. |
| FE08 | Oferta de cancelamento comum, C3 | Permanece no template. `app/templates/ferias/saldo.html:70-77`, `app/ferias/models.py:334-341`, `app/ferias/views.py:846`. Escritor sob trava possui universo próprio. `app/ferias/services.py:661-674`. |
| FE09 | Estado elegível para cancelamento administrativo, C3/porta | Permanece. A fila declara a duplicidade entre `RECUSA_*` e `pode_cancelar_admin`. `app/docs/BACKLOG.md:2558`, `app/ferias/models.py:296-307,344-355`, `app/ferias/services.py:695-696`. A cura `96796e7a` impediu cancelamento duplo e preservou a dívida da regra. `app/docs/BACKLOG.md:2321`. |
| FE25 | Seleção dos períodos vencendo, C3 | Permanece. `app/ferias/views.py:65-75,761-776`, `app/relatorios/services.py:312-321`, `app/ferias/models.py:255-261`. |
| PA03 | Universo pago/devido e classificação, C2/C3 | [nao verificado]. Comando mede lista explícita e correção de folgas mede competências afetadas pela edição. Ambos chamam autoridade de recálculo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-144`, `app/escala/folgas.py:794-853`. |
| PA10 | Oferta de cancelamento, C3 | Permanece. A vista de autoria filtra enviadas e não canceladas antes de decidir `not p.feito_em`. A porta decide pela mesma condição nesse universo. `app/pautas/services.py:322-338,352-371`, `app/pautas/views.py:58`. |
| CF02 | Ordem dos elos encadeados, C3 | Permanece. A sombra percorre novamente o grafo de gatilhos, exigindo mesma ordem. `app/config/crons.py:1962-2007,2077-2095`. Igualdade integral do universo simulado [nao verificado]. |
| IN06 | Recorte temporal aceito, C3 | Permanece. A autoridade devolve `data_fim` e o template transmite `hoje`, alterando o recorte do detalhe e PDF. `app/inteligencia/views.py:32-51,72,166-199,240,517`, `app/templates/inteligencia/index.html:33,255`. |
| IN07 | Custo VT e custo VA, C3 | Permanece. VT possui autoridade `custo_mensal` em `app/colaboradores/models.py:821-826`, repetida em `app/inteligencia/views.py:152,460`. VA possui dois respondedores, painel e detalhe em `app/inteligencia/views.py:155-160,474-481`. Autoridade VA independente [nao verificado]. |
| IN08 | Limiar de alerta HE, C3 | Permanece. Mesmo limiar `horas_extras__gt=10` no painel e detalhe. `app/inteligencia/views.py:126,388`. |

**Contagem C3 neste recorte:** 10 fichas, 11 perguntas componentes se contabilizados VT e VA individualmente. Dessas, três pertencem às nove perguntas do x_1 — FE05, FE08 e FE25/TELA-107. As outras oito são adicionais. As fórmulas de CO18/CO48 incidem nos mesmos sítios de custo da IN07. `app/inteligencia/views.py:147-161,451-486`.

TELA-49 e envio de confirmação possuem perguntas diferentes das 35 fichas nominais. `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53`, `app/ferias/views.py:938-956`, `app/templates/ferias/_secao_colab.html:124-125`. Correspondência com as demais 588 fichas da P0 [nao verificado].

PA10 tem escritas humanas e automáticas de `feito_em` e `lido_em` em funções distintas do mesmo service. O tripwire existente considera o arquivo como escritor canônico. A equivalência dos atos humano e automático para contagem de C0 requer resolução [nao verificado]. `app/pautas/services.py:245-258,274-319`, `app/pautas/tests/test_contract_um_escritor.py:18-19,41-60`.

## 21/12 10:11 · sessao f9df125ba133 · - · - · origem=Ronald (tmux)

| ID | Pergunta | Camada e disposição | Prova viva |
|---|---|---|---|
| H15 | Quantos minutos fixos de HE declara o template? | C1 autoridade, **permanece**. Camada formal do produtor de DNA [nao verificado]. | O produtor repete a conversão do juiz, sendo chamado pela porta de geração. `app/escala/models.py:319-333`, `app/ponto/management/commands/gerar_celulas.py:128-131,349`, `app/ponto/portas/celula.py:1419,1471,1480`. |
| NE2 | Qual o limite da âncora? | C1, **permanece**, dois respondedores elementares, um usado no caminho C3. | `app/escala/models.py:1085-1118`, `app/escala/services/fase_na_tela.py:23-25`. |
| NC4 | Qual resposta admite validação em lote sob trava? | C2 autoridade, C3 CLI, **permanece**. | O CLI usa classe genérica, que aceita escolha afirmativa em A, enquanto o lote a classifica em C. `app/chamados/juizes.py:2244-2257`, `app/chamados/services/validacao.py:1223,1244,1347-1383`, `app/chamados/management/commands/validar_classe_a.py:41,79-82,128-132`. |
| NK25 | Qual associação de código é inequívoca e qual unidade fica? | C1 autoridade, C3 PDF, **permanece** quanto ao rótulo. | O vínculo recusa catálogo ambíguo, porém o PDF escolhe descrição por sobrescrita do dicionário quando não há FK. A unidade vem corretamente de `r.tipo`. `app/folha/rubricas.py:11-31`, `app/folha/models.py:54-61,261-277`, `app/folha/pdf_export.py:86-101,117-119`. |
| NK28 | Quando a tentativa é falha, divergente ou zero? | C2/C3, **[nao verificado]**. | Sítio atual consome estado publicado. Prova de ocorrência histórica ou cura ausente. `app/folha/porta_export.py:1237-1254,1367,1428-1434`, `app/docs/RELATO.md:1790`. |
| NK30 | Como repartir vigências e combinar resultados? | C2 autoridade, C3 consumidor, **saiu**. | Extração de `apurar_por_fatia` descrita em `app/ponto/services/fechamento.py:167-209`, chamado pela folha `:991-994` e pelo espelho `app/ponto/services/espelho.py:1223-1229`. Ramo sem vigência preserva universo explicitamente autorizado de batidas `:1231-1246`. A data de retirada posterior ao P0 [nao verificado]. |
| NK31 | Quando aplicações empatam e qual consequência? | C1 autoridade, C3 apresentação, **permanece**. | Contador considera apenas linhas ativas, enquanto juiz exige vigência na competência. Alerta anuncia piso legal mesmo quando uma linha não é vigente. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/views_config.py:377-385`, `app/core/regua_cct.py:254-274`, `app/templates/core/config/aplicacoes.html:47-51,67-71`. |

**Subtotal C5:** cinco permanecem, uma saiu, uma [nao verificado], zero duplicadas.

**NE2.** `teto_da_ancora`, função autônoma que retorna uma data, repete a expressão interna de `recusa_ancora_futura`. O único chamador direto encontrado é `ancora_da_marcacao`, que alimenta `fase_sugerida` e a view. A tela consome a âncora proposta. `app/escala/services/fase_na_tela.py:23-37,72,86`, `app/colaboradores/views_fase.py:60,64,119-134`, `app/templates/colaboradores/partials/_fase_12x36.html:19,26,34,38,43`. Leitores diretos da recusa canônica são a porta de vínculo e comando retroativo. `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185-189`.

Contar NE2 uma vez, na pergunta elementar C1, com o recálculo situado no caminho C3. Impacto produtivo [nao verificado].

## 21/12 10:07 · sessao 184af391904d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## 1. Mutantes

Reconstruí cinco mutantes a partir de x_2. Os cinco passaram individualmente por `git apply --check --recount --unidiff-zero` sobre os arquivos da cópia. Os nomes foram atribuídos neste recorte. O conteúdo exato dos mutantes originais em memória e a certificação do SHA permanecem [nao verificado].

```diff
# mut: CartorioAdesaoCivil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

Testemunha comportamental em `app/ponto/tests/test_pisos_adesao_f5.py:134-138`.

```diff
# mut: NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170` e `:207-214`.

```diff
# mut: NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-186`.

```diff
# mut: AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

Testemunha em `app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`.

```diff
# mut: DiaPagoCivil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

Este mutante cobre os três casos de x_2 relativos a DiaPago, testemunhas e lavratura. Todos passam pelo mesmo ponto em `app/ponto/services/dia_pago.py:112-119,181,233,245,259` e `app/folha/porta_export.py:109,351`.

A restituição civil mesmo quando existe mapa permite reproduzir também a falha de atribuição das rubricas relatada em x_2. `app/ponto/tests/test_dia_pago_soma.py:297-345`.

## 2. RED

Retornar à base `5a7e7f6c6` os cinco arquivos de produção do diff x_1, conservando os testes da cura.

| Arquivo | Ponto revertido |
|---|---|
| `app/ponto/services/cartorio.py` | 1429-1430 |
| `app/ponto/calculador/nucleo.py` | 115-120 |
| `app/ponto/calculador/alimentacao.py` | 439-443 |
| `app/ponto/services/dia_pago.py` | 112-119 |
| `app/folha/porta_export.py` | 107-115 |

**O RED literal é suficiente por inspeção.** Os novos testes exigem a recusa de pares e períodos sem dia, comportamento ausente na base mostrada em x_1. `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-205`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:64-103`, `app/ponto/tests/test_dia_pago_soma.py:327-345`.

O veredito do RED na pista permanece [nao verificado].

## 3. N e NM

Recorte proposto com testemunhas, catracas e vizinhos dos pontos alterados, incluindo fixtures incompatíveis identificados na leitura.

```text
N="ponto.tests.test_pisos_adesao_f5 ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_o116_lavratura_le_o_dia_do_motor ponto.tests.test_dia_pago_soma ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_calculador_regras ponto.tests.test_o140_furo_lavrado folha.tests.test_porta_do_export ponto.tests.test_ramo2b_c2u_export ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta ponto.tests.test_feriado_sem_limite_do_suprimido ponto.tests.test_ramo2b_turno_que_cruza ponto.tests.test_ramo2_heranca_vao ponto.tests.test_ramo2b_porta_7a_testemunha ponto.tests.test_ramo2b_c2_base_da_he ponto.tests.test_ramo2b_c2u_escopo ponto.tests.test_ramo2b_c2t_escopo ponto.tests.test_ramo2b_c2h_saida ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_s5b_porta_unica ponto.tests.test_s5b_vinculo_do_dia_efeito ponto.tests.test_s5b_regra_pontualidade ponto.tests.test_esmeril_espelho ponto.tests.test_lote_de_celulas_nao_troca_de_colaborador ponto.tests.test_o280_bateria_da_lei ponto.tests.test_v3_dobra_split_noturno_porta ponto.tests.test_e6_oraculo_le_a_retratacao ponto.tests.test_motor_partido_dia_do_turno ponto.tests.test_e6_turno_nao_cresce_sem_fim ponto.tests.test_razao_sobra_fechamento ponto.tests.test_chamador_do_calculador_aplica_a_janela ponto.tests.test_he100_dia_sem_previsto ponto.tests.test_selo_b5d_retratada_fora_do_juizo ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_cartorio_nb_readesao ponto.tests.test_bo_inss_nunca_bateu_le_a_precedencia ponto.tests.test_c1_cartorio_pergunta_a_juiza ponto.tests.test_celula_concorde_meio_turno ponto.tests.test_hx_nbat_dia_turno ponto.tests.test_hx_cartorio_universo ponto.tests.test_veredito_celula ponto.tests.test_selo_chokepoint_escrita ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada chamados.tests.test_o66_classe_c_memoria chamados.tests.test_e3_pos_suite_sem_banco ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_e3_nb_impressao_memoria ponto.tests.test_ausencia_ata_dispensa ponto.tests.test_e4b_c5_sem_banco chamados.tests.test_o317_passivo_pela_porta chamados.tests.test_o317_b1_lavra_unica relatorios.tests.test_lavratura_parcial"
NM="ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_contract_no_batida_date"
```

### Cobertura de NM por inspeção

| Mutante | Módulo que deve matá-lo |
|---|---|
| CartorioAdesaoCivil | `test_contract_no_batida_date.py:316,428-434` |
| NucleoDiaCivil | `test_e6_oraculo_julga_impar.py:151-170` |
| NucleoAceitaSemDia | `test_e6_oraculo_julga_impar.py:172-186` |
| AlimentacaoSemGuarda | `test_e6_oraculo_julga_impar.py:188-205` |
| DiaPagoCivil | `test_contract_no_batida_date.py:322,428-434` |

NM usa a catraca para reduzir o conjunto a dois módulos. Para morte exclusivamente comportamental, o conjunto de testemunhas é `test_pisos_adesao_f5`, `test_e6_oraculo_julga_impar` e `test_o116_lavratura_le_o_dia_do_motor`, pelos casos citados junto aos patches. A minimalidade empírica e os cinco vereditos na pista permanecem [nao verificado].

### Referências dos vizinhos de N

Considerando os arquivos sob `app/ponto/tests/`:

- Calculador e alimentação — `test_s5b_porta_unica.py:26,50`, `test_s5b_vinculo_do_dia_efeito.py:97,111`, `test_s5b_regra_pontualidade.py:653`, `test_esmeril_espelho.py:121`, `test_lote_de_celulas_nao_troca_de_colaborador.py:106,114`, `test_o280_bateria_da_lei.py:3093`, `test_v3_dobra_split_noturno_porta.py:61`, `test_e6_oraculo_le_a_retratacao.py:22`, `test_motor_partido_dia_do_turno.py:168`, `test_e6_turno_nao_cresce_sem_fim.py:159`, `test_razao_sobra_fechamento.py:127`, `test_chamador_do_calculador_aplica_a_janela.py:99`, `test_he100_dia_sem_previsto.py:299`.
- Ramos e lavratura — `test_ramo2b_c2u_escopo.py:52`, `test_ramo2b_c2t_escopo.py:39`, `test_ramo2b_c2h_saida.py:100`, `test_ramo2b_c2_base_da_he.py:191,775`, `test_ramo2_heranca_vao.py:218,223`, `test_ramo2b_turno_que_cruza.py:299`, `test_ramo2b_porta_7a_testemunha.py:53`, `test_feriado_sem_limite_do_suprimido.py:471`, `test_feriado_um_juiz_porta.py:443,1327`, `test_bob_b2_abono_feriado_guarda.py:154`.
- Cartório e adesão — `test_selo_b5d_retratada_fora_do_juizo.py:89`, `test_selo_b5u_nunca_bateu_ve_ausencia.py:134`, `test_cartorio_nb_readesao.py:11`, `test_bo_inss_nunca_bateu_le_a_precedencia.py:103`, `test_c1_cartorio_pergunta_a_juiza.py:31`, `test_celula_concorde_meio_turno.py:31`, `test_hx_nbat_dia_turno.py:40`, `test_hx_cartorio_universo.py:34`, `test_veredito_celula.py:131`, `test_selo_chokepoint_escrita.py:151,463`, `test_grade_v5_cartorio_rejulga_a_exportada.py:95,107`.

Demais leitores em `app/chamados/tests/test_o317_passivo_pela_porta.py:693`, `app/chamados/tests/test_o317_b1_lavra_unica.py:96-111` e `app/relatorios/tests/test_lavratura_parcial.py:173`.

A completude do censo transitivo permanece [nao verificado].

## 4. Achados que comprometem o controle

A leitura revela incompatibilidades que precisam aparecer no resultado do recorte.

| Fixture | Incompatibilidade com a cura |
|---|---|
| `app/ponto/tests/test_calculador_regras.py:171,187` | Pares de dois elementos. |
| `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` | Períodos sem mapa. |
| `app/folha/tests/test_porta_do_export.py:502` | Período sem mapa. |
| `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` | Exige expressamente a derivação civil. |
| `app/ponto/tests/test_feriado_um_juiz.py:916-934` | Insumos sem `contadores`, exigidos em `alimentacao.py:441`. |

Cinco fixtures ainda passam o argumento `Batida`, retirado da assinatura de `app/ponto/services/cartorio.py:1279`.

- `app/chamados/tests/test_o66_classe_c_memoria.py:177`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:185`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:141`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:201`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:162`

Há também mock sem a nova dependência `dia_das_batidas` em `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`, requerida em `app/ponto/services/cartorio.py:1429`.

**Controle verde [nao verificado].** [nao verificado]

Exijo de mim que a PRIMEIRA linha do `r.md` siga literalmente este molde.

`RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha` [nao verificado]

## 21/12 10:07 · sessao dbe4deb2d22c · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: lacuna | proximo: recuperar o inventário nominal P0/P2 e incorporar os achados da P3 após o pouso | onde: app/docs/CORTES.md:918-921

## 1. Placar comprovado nesta leitura

| Camada | Violações comprovadas | Total fechado |
|---|---:|---|
| 0 — Fato cru | 0 nos fatos examinados | [nao verificado] |
| 1 — Juiz de fato | Espera consolidação da P3 | [nao verificado] |
| 2 — Juiz composto | Espera consolidação da P3 | [nao verificado] |
| 3 — Consumidor | **9 perguntas**, demonstradas abaixo | [nao verificado] |

A unidade de contagem é a pergunta respondida e sua função. A matriz e o lote vigente estão em `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:25-44,61-68`.

## 2. Camada 0 — censo dos fatos examinados

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta | Condição da matriz | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| Batida | Qual marcação foi registrada? | 0 | `app/ponto/models.py:25-72` | `app/ponto/registro_batida.py:171-230,330-469` | `app/ponto/turnos.py:2992-3024` | 0→0, 1→0 | C, P | Escritor confere duplicata. Juiz seleciona universo apurável. | Conforme |
| Holerite | Há documento publicado? | 0 | `app/holerite/models.py:103-123` | `app/holerite/motor.py:490-510`, `app/holerite/views.py:1192-1202` | `app/folha/export.py:709-741` | 2→0 | C | O fato responde uma metade da composição K9. ADR:46 | Conforme |
| Lote de holerites | Quando foi publicado? | 0 | `app/holerite/models.py:7-30` | `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `app/folha/export.py:709-741` | 2→0 | C | Carimbo e relacionamento lidos diretamente. | Conforme |
| Ciência de holerite | O titular confirmou ciência? | 0 | `app/holerite/models.py:192-201` | `app/holerite/views.py:1517-1545`, `app/api/views.py:1268-1300` | `app/holerite/matriz.py:455-489` | 0→0, 1→0 | C, P | `get_or_create` na escrita; ciência como fato do ciclo. | Conforme nas arestas examinadas |
| TXT entregue | Qual exportação está registrada? | 0 | `app/folha/models.py:75-101` | `app/folha/models.py:145-188` | `app/folha/export.py:668-706` | 1→0 | P | Juiz de entrega lê o registro de exportação. | Conforme |
| Célula editada | Qual decisão humana foi registrada? | 0 | `app/escala/models.py:1793-1801,1837-1861` | `app/ponto/portas/celula.py:729-758` | `app/escala/models.py:1216-1244` | 0→0 | C | Identidade e idempotência da edição. | Conforme |
| Ausência | Qual ausência foi declarada e decidida? | 0 | `app/ponto/models.py:665-779` | `app/ponto/services/ausencia.py:704-748,793-839,1307-1331` | `app/ponto/turnos.py:2867-2901` | 1→0 | P | Juiz lê ausência gravada para determinar cobertura. | Conforme |
| Vínculo | Qual vínculo foi cadastrado? | 0 | `app/escala/models.py:1007-1039` | `app/colaboradores/services/vinculo.py:285-328,854-873,1002-1018` | `app/escala/alimentacao.py:240-295` | 1→0 | P | Juiz determina vigência sobre fatos cadastrados. | Conforme |
| Histórico do vínculo | Qual evento cadastral ocorreu? | 0 | `app/colaboradores/models.py:548-582` | `app/colaboradores/services/historico_vinculo.py:7-27` | `app/colaboradores/views.py:313-316` | 0→0, 3→0 | C, C | Identidade na escrita e exibição do evento. | Conforme |
| Tipo de escala | Quais horários foram declarados? | 0 | `app/escala/models.py:23-79` | `app/escala/services/cadastro_tipo.py:143-185,300-309` | `app/escala/models.py:1246-1249` | 1→0 | P | Leitura dos marcos declarados. | Conforme |
| Folga pontual | Qual folga foi lançada? | 0 | `app/escala/models.py:1740-1763` | `app/escala/folgas.py:355-385` | Inventário completo [nao verificado] | 0→0 | C | Identidade e idempotência do lançamento. | Completar leitores |
| Silêncio do chamado | Até quando foi silenciado? | 0 | `app/chamados/models.py:104` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/chamados/models.py:561-565` | 0→0, 1→0 | C, P | Escrita idempotente e juiz temporal do silêncio. | Conforme |

**Projeções que exigem classificação por pergunta.** Os escritores demonstram a natureza derivada de `TurnoMaterializado`, `DiaPago` e dos campos calculados de `CelulaDia` e `FechamentoMensal`. Atribuir camada 0 indiscriminadamente a esses registros distorceria o censo. `app/ponto/nucleo.py:40-71`, `app/ponto/services/dia_pago.py:380-396`, `app/ponto/portas/celula.py:1453-1484,1646-1726`, `app/ponto/services/fechamento.py:1168-1224`.

## 3. Camada 3 — violações comprovadas

Os IDs TELA pertencem ao inventário disponível no BACKLOG. Sua correspondência com os IDs nominais da P0 permanece [nao verificado].

| Ficha | Pergunta | Camada | Fonte | Escritor dos insumos | Leitores | Aresta | Condição violada | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| **FE05** | Pode agendar férias? | 3 | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603,661-675` | `app/templates/ferias/saldo.html:46` | 3→0/1 | C, resposta recalculada | Mesmo predicado `status == 'adquirido' and dias_saldo > 0`. | P4 |
| **HL31** | Quais pessoas pertencem ao filtro da célula? | 3 | `app/holerite/views.py:397-410`, `app/core/filtro.py:159-205` | `app/holerite/motor.py:490-510` | `app/holerite/views.py:434,1070-1079` | 3→ universo publicado | Regra de negócio refeita | CSV usa igualdade de estado e perde os agrupamentos do filtro universal. | P4 |
| **TELA-26** | O silêncio do chamado continua vigente? | 3 | `app/chamados/models.py:561-565` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/templates/chamados/partials/_busca_arquivados.html:48` | 3→0 | C, predicado próprio | Repete `silenciado_ate > agora`. | P4 |
| ID P0 [nao verificado] | Quais batidas são apuráveis para obter a última marca viva? | 3 | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/colaboradores/services/ficha.py:145-148`, `app/ponto/services/deslogados.py:174-186` | 3→0 | C, universo recalculado | Reproduz `retratada_em__isnull=True`. A autoridade aceita a vida inteira do colaborador. | P4 |
| ID P0 [nao verificado] | O colaborador já aderiu ao ponto? | 3 | `app/ponto/services/adesao.py:46-61` | `app/ponto/registro_batida.py:171-230` | `app/ponto/services/faltas_de_hoje.py:51-59`, `app/ponto/services/deslogados.py:159-165` | 3→0 | C, predicado próprio | Os contadores reconstroem por `exists()` a existência de batida viva. | P4 |
| **TELA-49** | O período de férias está vencido? | 3 | `app/ferias/models.py:98-105` | `app/ferias/services.py:367-402` | `app/templates/relatorios/ferias_vencendo.html:50-53` | 3→0 | C, regra temporal recalculada | Template usa `<= hoje`. Juiz usa `< hoje`. | P4 |
| **TELA-107** | O período está vencendo nos próximos 60 dias? | 3 | `app/ferias/models.py:252-261` | `app/ferias/services.py:367-402` | `app/relatorios/services.py:298-323` | 3→ estado gravado e prazo | Predicado próprio | Seleção do PDF usa estado gravado e limite. O próprio PDF usa `vencendo` para colorir, na linha 352. | P4 |
| ID P0 [nao verificado] | Pode enviar agendamento para confirmação? | 3 | `app/ferias/views.py:936-956` | `app/ferias/services.py:897-931` | `app/templates/ferias/_secao_colab.html:124-125` | 3→0 | C, condição da ação repetida | Predicados equivalentes no domínio declarado em `app/ferias/models.py:317-327`. | P4 |
| ID P0 [nao verificado] | Pode oferecer cancelamento normal do agendamento? | 3 | `app/ferias/models.py:334-341` | `app/ferias/services.py:661-675` | `app/templates/ferias/saldo.html:70-77` | 3→ estado gravado | Condição da ação recalculada | Exibe pelo estado `agendado`. A outra tela usa o juiz temporal para oferecer a mesma ação. `app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159-160`. | P4 |

### Contraprovas estáticas

- **HL31.** Uma linha hipotética no estado `lido`, com filtro `chip=sem_ciencia`, pertence ao conjunto da gaveta e fica fora do CSV. Resultado lógico de uma linha contra zero. `app/core/filtro.py:68-91,185-192`, `app/holerite/matriz.py:368-382`, `app/holerite/views.py:1077-1079`.
- **TELA-49.** Com saldo positivo, período aquisitivo encerrado e limite de concessão igual a hoje, o juiz devolve `adquirido` e o template exibe `Vencido!`. `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53`.
- **TELA-107.** Período com limite anterior a hoje e estado ainda gravado como `adquirido` entra pelo filtro do PDF e sai pelo juiz `vencendo`. `app/relatorios/services.py:318-319`, `app/ferias/models.py:101-105,255-261`.

Ocorrência efetiva desses exemplos em produção [nao verificado].

## 4. Camada 3 — controles conformes

| Ficha | Pergunta | Fonte | Escritor | Leitor | Aresta e condição | Destino |
|---|---|---|---|---|---|---|
| Marcação | Qual marcação ocorreu? | `app/ponto/models.py:25-43` | `app/ponto/registro_batida.py:171-230` | `app/core/cell.py:7-18`, `app/ponto/views.py:208-224` | 3→0 C, leitura expressamente autorizada pelo ADR:46-48 | Controle negativo |
| Apuração | Quantas batidas apuráveis existem? | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/core/views.py:106-114` | 3→1 C, juiz responde a pergunta | Controle negativo |
| FE05, leitor conforme | Pode agendar? | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603` | `app/templates/ferias/_secao_colab.html:57` | 3→ autoridade da pergunta | Controle negativo |
| TELA-63 | Quais totais constam do espelho? | `app/ponto/services/espelho.py:54-121,1364-1375` | `app/ponto/services/fechamento.py:1239-1242,1385` | `app/relatorios/pdf_espelho.py:239-250` | 3→ composição do espelho, transporte dos valores | Controle negativo |

## 5. Reconciliação obrigatória das 35 fichas

A P0 registrou 4.344 candidatos, 124 fichas relativas a dinheiro e 51 sítios de recálculo em 34 fichas. HL31 completa o conjunto de 35. O RELATO registra a conferência da lista nominal pela P2. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`, `app/docs/RELATO.md:3736,4293,4302,4321`.

O conteúdo dos laudos nominais em `logs/PIRAMIDE-DOS-JUIZES` está indisponível nesta cópia [nao verificado].

| Ficha anterior | Disposição | Evidência |
|---|---|---|
| FE05 | **Permanece** | `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:234` |
| HL31 | **Permanece** | `app/holerite/views.py:434,1079` |
| FE07 | Lacuna | Coordenada deslocada já registrada na P2. `app/docs/RELATO.md:3736` |
| NK28 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| CO45 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| 30 fichas restantes | Lacuna nominal | Identidades e correspondências individuais [nao verificado] |

**Subtotal da reconciliação** — 2 permanências comprovadas, 0 saídas comprovadas e 33 lacunas. As sete outras perguntas demonstradas neste censo ainda podem corresponder a fichas da P0 [nao verificado].

## 6. Evolução em relação às leituras anteriores

| Registro anterior | Situação nesta cópia |
|---|---|
| P2 — 35 fichas conferidas | FE05 e HL31 reconfirmadas. Inventário nominal restante indisponível. `app/docs/RELATO.md:3736` |
| P3a — 101 de 103 perguntas classificadas, 26 arestas | Passivos registrados FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060` |
| P3d — 175 arestas, zero ciclos | Uma aresta proibida registrada após seguir auxiliares. `app/docs/RELATO.md:1750`. Prova nominal final [nao verificado] |
| JP4 | Consta em espera da volta e verificadores. `app/docs/RELATO.md:3,1326` |

A linha `lei:` da P1 já consta como RESPONDIDA nesta cópia. `app/docs/RELATO.md:503`.

## 7. Lacunas restantes

- **NE2.** Inclusão expressamente exigida pelo corte, com identidade, função, leitores e camada [nao verificado]. `app/docs/CORTES.md:918`.
- **Escritores de fatos.** A exaustividade do inventário permanece [nao verificado]. Há, por exemplo, caminhos distintos de gravação de aviso de holerite que merecem cotejo. `app/holerite/servicos.py:78-133`, `app/holerite/views.py:1743-1778`.
- **Competência pré-selecionada.** O registro aponta leitura esperada de `janela_atual`, enquanto o seletor usa mês civil. A equivalência das perguntas requer confirmação pelo corte. `app/core/juizes.py:835-836`, `app/folha/views.py:100-109`, `app/ponto/janelas.py:72-76`.
- **Impacto produtivo, financeiro e quantidade de colaboradores afetados.** [nao verificado].

## 8. Entrada da P4

Após o pouso da P3, incorporar os achados efetivos da guarda, reconciliar as 35 fichas individualmente, deduplicar pelas perguntas e funções e fechar os totais das quatro camadas. A ordem da P4 permanece da base para cima, respeitando as obras donas e os limites de autorização. `app/docs/CORTES.md:918-921`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-68`.

**P4 fechada até concluir essa medida.** `app/docs/CORTES.md:919-920`.

## 21/12 10:06 · sessao 3f26dd9f619e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## (1) Mutantes -U0

Os cinco patches reconstituem os comportamentos descritos em `x_2_construtor_gd.md:9-13`, com as linhas removidas conferidas na cópia em `app/folha/export.py:501-530`. Identidade textual com os mutantes em memória e aplicação na pista [nao verificado].

**Selecionar presença pelo dia do turno** — `app/folha/export.py:516-520`.

```diff
# mut: Selecionar presença pelo dia do turno
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -516,0 +517 @@
+        dias_julgados = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
@@ -519,2 +520,2 @@
-            d = _tz.localdate(b.timestamp)
-            if any(a <= d <= z for a, z in faixas):
+            d = dias_julgados.get(b.pk)
+            if d is not None and any(a <= d <= z for a, z in faixas):
```

**Consultar batidas cruas** — preserva os filtros de colaborador e janela, retirando a exclusão de retratadas (`app/folha/export.py:501,517`, `app/ponto/turnos.py:3016-3024`).

```diff
# mut: Consultar batidas cruas
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501,2 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.models import Batida
+    from ponto.turnos import dia_das_batidas
@@ -517 +518,2 @@
-        for b in batidas_apuraveis(por_colab[cid], de, ate):
+        for b in Batida.objects.filter(colaborador=por_colab[cid], timestamp__gte=de,
+                                       timestamp__lte=ate).order_by('timestamp'):
```

**Remover recorte da competência** — `app/folha/export.py:509`.

```diff
# mut: Remover recorte da competência
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -509 +509 @@
-            (max(ag.data_inicio, ini), min(ag.data_fim, fim)))
+            (ag.data_inicio, ag.data_fim))
```

**Substituir o mapa do juiz pela data civil** — `app/folha/export.py:501,519-530`.

```diff
# mut: Substituir o mapa do juiz pela data civil
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.turnos import batidas_apuraveis
@@ -529,2 +529 @@
-            por_batida = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
-            turnos[cid] = sorted({por_batida[pk] for pk in batidas_retidas if pk in por_batida})
+            turnos[cid] = sorted(dias)
```

**Usar timestamp.date()** — `app/folha/export.py:519`.

```diff
# mut: Usar timestamp.date()
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -519 +519 @@
-            d = _tz.localdate(b.timestamp)
+            d = b.timestamp.date()
```

## (2) RED

Lista de produção para retorno à base `5a7e7f6c6`, conforme x_1 (`app/folha/export.py:518,527-528`).

```text
app/folha/export.py
```

**O RED literal passou nos três casos novos**, conforme a execução relatada em `x_2_construtor_gd.md:17`. O diff de produção contém somente alterações de comentários. [nao verificado]

Para a fila, usar como `RED.patch` o mutante **Selecionar presença pelo dia do turno**. A testemunha exige retenção pela presença de 07/11 e endereço do turno de 06/11 (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:79-91`).

## (3) N e NM

N proposto reúne as duas testemunhas novas, as catracas obrigatórias e os vizinhos identificados do gate do TXT e dos consumidores de suas datas.

| Inclusão | Evidência |
|---|---|
| Testemunhas | `app/folha/tests/test_ferias_com_batida.py:197,206`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76` |
| Catracas | `app/ponto/tests/test_contract_no_batida_date.py:244`, `app/core/tests/test_medida_turno_do_par.py:31`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:16,29` |
| Gate e precedência | `app/folha/tests/test_classificar_export.py:37`, `app/folha/tests/test_codigo_dominio_invalido.py:154`, `app/folha/tests/test_contrato_export_um_juiz.py:129`, `app/folha/tests/test_cadastro_zero_com_batida.py:94` |
| Demais leitores diretos do gate | `app/folha/tests/test_inventario_competencia.py:153`, `app/folha/tests/test_dono_cadastral_do_dia.py:392`, `app/folha/tests/test_he_retem_so_o_colab.py:170`, `app/folha/tests/test_integracao.py:147`, `app/folha/tests/test_lei_desligado_nao_trava.py:64`, `app/folha/tests/test_rescisao_modulo_proprio.py:29`, `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:271`, `app/ponto/tests/test_feriado_um_juiz.py:826`, `app/ponto/tests/test_feriado_um_juiz_porta.py:176`, `app/chamados/tests/test_e3_portas_tarefa.py:370` |
| Contagem, fechamento e lavra | `app/ponto/tests/test_fech_tique_pelo_juiz.py:88`, `app/folha/tests/test_raiox_dias_deriva.py:40-42`, `app/folha/tests/test_retrato_folha_contador.py:297`, `app/folha/tests/test_retrato_folha_quadros.py:1467-1478`, `app/folha/tests/test_retrato_por_que_por_dia.py:349-356` |
| Portas e publicação | `app/folha/tests/test_retrato_destinos_no_core.py:76`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:178,218`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:387-406`, `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_botao_do_dia_c6.py:176-177` |

```text
N="folha.tests.test_ferias_com_batida folha.tests.test_retrato_portas_ferias_com_batida ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_tripwire_bocais_apuracao folha.tests.test_classificar_export folha.tests.test_codigo_dominio_invalido folha.tests.test_contrato_export_um_juiz folha.tests.test_cadastro_zero_com_batida folha.tests.test_inventario_competencia folha.tests.test_dono_cadastral_do_dia folha.tests.test_he_retem_so_o_colab folha.tests.test_integracao folha.tests.test_lei_desligado_nao_trava folha.tests.test_rescisao_modulo_proprio folha.tests.test_txt_le_a_celula_e_o_juiz ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta chamados.tests.test_e3_portas_tarefa ponto.tests.test_fech_tique_pelo_juiz folha.tests.test_raiox_dias_deriva folha.tests.test_retrato_folha_contador folha.tests.test_retrato_folha_quadros folha.tests.test_retrato_por_que_por_dia folha.tests.test_retrato_destinos_no_core folha.tests.test_retrato_porta_pelo_motivo folha.tests.test_os6_fio_unico_sem_banco folha.tests.test_os6_botao_do_dia_c3 folha.tests.test_os6_botao_do_dia_c6"
NM="folha.tests.test_ferias_com_batida"
```

**NM mínimo por leitura estática, um módulo.** A borda 20–21/11 testemunha quatro mutantes, e a saída retratada testemunha o quinto.

| Mutante | Falha esperada em `test_ferias_com_batida.py` |
|---|---|
| Selecionar presença pelo dia do turno | Dezembro perde a retenção da saída — `app/folha/tests/test_ferias_com_batida.py:211-214` |
| Consultar batidas cruas | Retém a saída retratada — `app/folha/tests/test_ferias_com_batida.py:200-204` |
| Remover recorte da competência | Retém as duas datas — `app/folha/tests/test_ferias_com_batida.py:215` |
| Substituir mapa do juiz pela data civil | Dezembro recebe turno 21/11 — `app/folha/tests/test_ferias_com_batida.py:216` |
| Usar timestamp.date() | Perde a presença física de 20/11 — `app/folha/tests/test_ferias_com_batida.py:132-137,214-215`, `app/config/settings/base.py:94-96` |

Veredito efetivo de N, NM, RED e dos cinco patches na pista [nao verificado]. Exaustividade dos leitores indiretos [nao verificado].

**Exigência para a primeira linha de `r.md`**, no molde `RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha`. [nao verificado]

```text
RESUMO: achado | proximo: aplicar os cinco patches e rodar N/NM na pista | onde: app/folha/export.py:519
```

_6148 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
