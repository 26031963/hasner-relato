# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 21:30** · publicado em **20/12/2026 21:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 21:30 · sessao 87464d2c5ff0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: pronto | proximo: executar a sonda corrigida em PROD e colher completa/erro_tipo/pilha | onde: bin/sonda_leitura.sh:239-251

## 1. Diagnóstico

| Causa investigada | Conclusão |
|---|---|
| **Concatenação lista + tupla** | **Bug confirmado na sonda.** Em `exemplo()`, quando somente um dos universos contém batidas naquele dia, a expressão `civil.get(d, ()) + juiz.get(d, ())` lança `TypeError`. Particularmente relevante para os casos R7. `x_1_d7.py:165-172,297-310,348-355` |
| Assinatura e substituição em memória | A assinatura e o trecho substituído correspondem à cópia. `app/ponto/propositor.py:341-369` |
| Portas do juiz | As assinaturas, o mapa por PK e o retorno de `batidas_apuraveis` são compatíveis. `app/ponto/turnos.py:1864-1880,2992-3055` |
| Patch do reconciliador | Correto. O consumidor importa o coletor dentro da função, portanto enxerga o patch. `app/chamados/reconciliador.py:113-116` |
| Minutos previstos | Assinatura compatível e retorno inteiro. `app/escala/utils.py:2395-2485` |
| Exportação | Assinaturas, campos, parser e retorno `(linhas, entra_set)` compatíveis. `app/folha/export.py:224-255,551-579,668-707,802-857` |
| Imports | Os símbolos da aplicação conferem com o código. Os imports originais estão fora do `try`, podendo produzir rc=1 sem o diagnóstico previsto. `x_1_d7.py:9-30` |
| `somente_select` | Pode rejeitar SQL de controle ou consultas iniciadas por outra palavra. A sonda corrigida configura a transação antes dessa guarda e usa iteração normal do queryset. A ocorrência desse problema em PROD é [nao verificado]. `x_1_d7.py:76-79,252-258` |
| Isolamento | O original altera o isolamento padrão da sessão e depois exige `repeatable read` na transação. A correção declara explicitamente o isolamento e `READ ONLY` na própria transação. `x_1_d7.py:82-108` |
| Timeout | Os 60 segundos são por comando SQL. O juiz carrega o histórico apurável, potencialmente custoso. Mantive o limite e melhorei o diagnóstico. `x_1_d7.py:102`, `app/ponto/turnos.py:3140-3233` |

**Principal suspeito do rc=1: o `TypeError` em `exemplo()`.** A falha é demonstrável pelo código do anexo. A identificação da exceção que efetivamente ocorreu em PROD permanece [nao verificado].

O export utiliza o gravado e o veredito lavrado da célula. A comparação projetada continua sendo medida, mas não constitui recálculo financeiro de D7. `app/folha/export.py:802-857,1350-1388,1487-1494`

A identidade Git da cópia pelo hash informado e a execução integral da sonda corrigida permanecem [nao verificado].

## 2. Sonda corrigida inteira

```python
import datetime as dt
import inspect
import json
import logging
import traceback
from collections import defaultdict
from functools import lru_cache
from itertools import chain
from unittest.mock import patch


ANO = 2026
MESES = (10, 11, 12)
UM = dt.timedelta(days=1)
LIMITE_EXEMPLOS = 10
TIMEOUT = "60s"

logging.disable(logging.CRITICAL)

contexto = {"etapa": "imports", "colab_id": None}

# app/ponto/propositor.py:341-369
TRECHO_ATUAL = """    viz = (dia - _dtp.timedelta(days=1), dia, dia + _dtp.timedelta(days=1))
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in Batida.objects.filter(
                  colaborador=colab, timestamp__date__in=viz).order_by('timestamp')
              if _tzp.localdate(b.timestamp) == dia]"""

TRECHO_JUIZ = """    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in batidas_por_dia.get(dia, ())]"""


def preparar_coletor():
    linhas, primeira_linha = inspect.getsourcelines(coletor_atual)
    fonte = "".join(linhas)
    assinatura = "def dia_posicional_completo(colab, dia):"

    if fonte.count(TRECHO_ATUAL) != 1 or fonte.count(assinatura) != 1:
        raise RuntimeError("Fonte D7 divergente")

    # Preserva a numeracao original para a pilha de diagnostico.
    complemento = (
        TRECHO_ATUAL.count("\n") - TRECHO_JUIZ.count("\n")
    )

    fonte = fonte.replace(
        assinatura,
        "def dia_posicional_completo(colab, dia, batidas_por_dia):",
        1,
    ).replace(
        TRECHO_ATUAL,
        TRECHO_JUIZ + "\n" * complemento,
        1,
    )

    ambiente = dict(coletor_atual.__globals__)
    codigo = compile(
        "\n" * (primeira_linha - 1) + fonte,
        coletor_atual.__code__.co_filename,
        "exec",
    )
    exec(codigo, ambiente)
    return ambiente["dia_posicional_completo"]


def somente_select(execute, sql, params, many, context):
    palavras = sql.lstrip().split(None, 1) if isinstance(sql, str) else []

    if many or not palavras or palavras[0].upper() != "SELECT":
        raise RuntimeError("SQL fora de SELECT")

    return execute(sql, params, many, context)


def preparar_conexao():
    # bin/sonda_leitura.sh:38-46,139-142,235-240
    if not connection.get_autocommit():
        raise RuntimeError("Esperado shell em autocommit")

    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT current_user, current_database(), current_schema(),
                   current_setting('default_transaction_read_only'),
                   current_setting('transaction_read_only')
        """)
        identidade = cursor.fetchone()

    if identidade != (
        "leitor", "saas_hasner", "juliani", "on", "on"
    ):
        raise RuntimeError("Contexto de producao divergente")


def configurar_transacao():
    # Configuracao local da transacao, antes de instalar somente_select.
    with connection.cursor() as cursor:
        cursor.execute("""
            SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY
        """)

        cursor.execute(
            "SELECT set_config('statement_timeout', %s, true)",
            [TIMEOUT],
        )

        cursor.execute("""
            SELECT current_setting('transaction_read_only'),
                   current_setting('transaction_isolation'),
                   current_setting('statement_timeout')
        """)
        leitura, isolamento, timeout = cursor.fetchone()

    if (
        leitura != "on"
        or isolamento != "repeatable read"
        or timeout in ("0", "0ms")
    ):
        raise RuntimeError("Protecoes da transacao divergentes")


GRUPOS = (
    "completos_atual",
    "completos_juiz",
    "dias_1_para_0",
    "dias_0_para_1",
    "dias_delta",
    "efeito_retratadas_no_civil",
    "efeito_dia_com_universo_apuravel",
    "turnos_abertos",
    "abertos_completos_atual",
    "abertos_completos_juiz",
    "abertos_dia_1_para_0",
    "abertos_dia_0_para_1",
    "abertos_dia_delta",
    "janelas_reconciliador",
    "janelas_vetadas_atual",
    "janelas_vetadas_juiz",
    "janelas_vetada_para_visivel",
    "janelas_visivel_para_vetada",
    "turnos_ganham_visibilidade",
    "turnos_perdem_visibilidade",
    "R7a",
    "R7b",
    "R7a_com_delta_1_para_0",
    "R7b_com_delta_0_para_1",
    "R7a_remocao_isolada_muda_veredito",
    "R7b_inclusao_isolada_muda_veredito",
    "dias_afetados",
    "afetados_competencia_entregue",
    "afetados_fechamento_exportado",
    "afetados_matricula_no_txt_vigente",
    "afetados_matricula_txt_indeterminada",
)


def novo_grupo():
    return {
        "dias": set(),
        "turnos": set(),
        "batidas": set(),
        "minutos_previstos": 0,
    }


def resumir(grupo):
    return {
        "colaboradores": len({cid for cid, _ in grupo["dias"]}),
        "dias": len(grupo["dias"]),
        "turnos": len(grupo["turnos"]),
        "batidas": len(grupo["batidas"]),
        "minutos_previstos": grupo["minutos_previstos"],
    }


def agrupar_pelo_juiz(batidas, mapa):
    # app/ponto/turnos.py:3027-3055
    grupos = defaultdict(list)

    for batida in batidas:
        dia = mapa.get(batida.pk)
        if dia is not None:
            grupos[dia].append(batida)

    return grupos


@lru_cache(maxsize=None)
def entrega(empresa_id, mes):
    # app/folha/export.py:668-707,1119-1124
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True
    )

    if registro is None:
        return None, None

    conteudo = registro.conteudo or ""

    if hash_do_txt(conteudo) != registro.hash_sha256:
        return registro, None

    partes = [
        partes_da_linha(linha)
        for linha in conteudo.splitlines()
    ]

    if any(p is None for p in partes):
        return registro, None

    matriculas = {
        p["matricula"] for p in partes
        if p["reg"] == "10"
        and p["competencia"] == f"{ANO}{mes:02d}"
    }

    return registro, matriculas


def selecionar_exemplos(amostras):
    resultado = []
    vistos = set()

    for indice in range(LIMITE_EXEMPLOS):
        for lista in amostras.values():
            if indice >= len(lista):
                continue

            exemplo = lista[indice]
            chave = (exemplo["colab_id"], exemplo["data"])

            if chave in vistos:
                continue

            vistos.add(chave)
            resultado.append(exemplo)

            if len(resultado) == LIMITE_EXEMPLOS:
                return resultado

    return resultado


def medir(variante):
    medidas = {
        mes: {grupo: novo_grupo() for grupo in GRUPOS}
        for mes in MESES
    }
    amostras = {mes: defaultdict(list) for mes in MESES}
    cobertura = {mes: defaultdict(int) for mes in MESES}
    cortes = {mes: set() for mes in MESES}
    cache_juiz = {}
    entregues_afetadas = set()

    contexto.update(etapa="carga_frota", colab_id=None)

    colaboradores = (
        Colaborador.objects.select_related("empresa")
        .only(
            "id",
            "empresa",
            "empresa__dia_inicio_competencia",
            "codigo_dominio",
        )
        .order_by("pk")
    )

    total_colabs = colaboradores.count()
    processados = 0

    # Iteracao normal, evitando cursor nomeado de iterator().
    for colab in colaboradores:
        cid = colab.pk
        contexto.update(etapa="carga", colab_id=cid)

        # app/ponto/janelas.py:22-34,47-69
        janelas = {
            mes: janela_fechamento(mes, ANO, colab.empresa)
            for mes in MESES
        }

        mes_por_dia = {}

        for mes, (ini, fim) in janelas.items():
            cortes[mes].add((ini.isoformat(), fim.isoformat()))

            for deslocamento in range((fim - ini).days + 1):
                dia = ini + dt.timedelta(days=deslocamento)
                mes_por_dia[dia] = mes

        inicio = min(mes_por_dia)
        final = max(mes_por_dia)

        # app/ponto/turnos.py:3027-3055,3140-3233
        contexto["etapa"] = "mapa_juiz"

        mapa = dia_das_batidas(colab, inicio - UM, final + UM)

        contexto["etapa"] = "carga_batidas"

        cruas = list(
            Batida.objects.filter(colaborador_id=cid)
            .filter(
                Q(timestamp__date__range=(inicio - UM, final + UM))
                | Q(pk__in=list(mapa))
            )
            .only("id", "timestamp", "tipo", "retratada_em")
            .order_by("timestamp")
        )

        vivas = batidas_apuraveis(colab, batidas=cruas)

        if set(mapa) - {b.pk for b in vivas}:
            raise RuntimeError("PK julgada ausente do universo apuravel")

        civil = defaultdict(list)
        civil_vivas = defaultdict(list)

        for batida in cruas:
            dia = timezone.localtime(batida.timestamp).date()
            civil[dia].append(batida)

        for batida in vivas:
            dia = timezone.localtime(batida.timestamp).date()
            civil_vivas[dia].append(batida)

        juiz = agrupar_pelo_juiz(vivas, mapa)

        # app/chamados/reconciliador.py:90-101
        contexto["etapa"] = "carga_abertos"

        abertos = defaultdict(list)

        for pk, dia in (
            TurnoMaterializado.objects.filter(
                colaborador_id=cid,
                entrada__isnull=False,
                saida__isnull=True,
                data_turno__range=(inicio - UM, final),
            ).values_list("pk", "data_turno")
        ):
            abertos[dia].append(pk)

        @lru_cache(maxsize=None)
        def previsto(dia):
            # app/escala/utils.py:2395-2485
            return minutos_previstos_do_dia(colab, dia)

        @lru_cache(maxsize=None)
        def vereditos(dia):
            antigo = coletor_atual(colab, dia)
            canonico = variante(colab, dia, juiz)
            cache_juiz[cid, dia] = canonico
            return antigo, canonico

        def registrar(mes, grupo, dia, turnos=(), batidas=()):
            item = medidas[mes][grupo]
            chave = (cid, dia)

            if chave not in item["dias"]:
                item["dias"].add(chave)
                item["minutos_previstos"] += previsto(dia)

            item["turnos"].update(turnos)
            item["batidas"].update(batidas)

        def exemplo(mes, dia, categorias, r7a=(), r7b=(),
                    janela=None):
            dias = (dia,) if janela is None else (dia - UM, dia)
            marcas = {}

            # Corrige TypeError de x_1_d7.py:354.
            # chain aceita listas e tuplas vazias em qualquer combinacao.
            for d in dias:
                for b in chain(civil.get(d, ()), juiz.get(d, ())):
                    marcas[b.pk] = b

            atual, canonico = vereditos(dia)

            item = {
                "colab_id": cid,
                "data": dia.isoformat(),
                "categorias": categorias,
                "atual": atual,
                "juiz": canonico,
                "R7a_pks": list(r7a),
                "R7b_pks": list(r7b),
                "batidas": [
                    {
                        "pk": b.pk,
                        "local": timezone.localtime(
                            b.timestamp
                        ).isoformat(),
                        "tipo_gravado": b.tipo,
                        "dia_juiz": (
                            mapa[b.pk].isoformat()
                            if b.pk in mapa else None
                        ),
                        "retratada": b.retratada_em is not None,
                    }
                    for b in sorted(
                        marcas.values(),
                        key=lambda b: (b.timestamp, b.pk),
                    )
                ],
            }

            if janela is not None:
                item["janela"] = janela

            for categoria in categorias:
                lista = amostras[mes][categoria]

                if len(lista) < LIMITE_EXEMPLOS:
                    lista.append(item)

        contexto["etapa"] = "R7"

        # app/ponto/turnos.py:43,1864-1880
        candidatos_r7a = []
        r7b_por_dia = defaultdict(list)

        for batida in vivas:
            instante = timezone.localtime(batida.timestamp)
            dia_civil = instante.date()
            atribuido = mapa.get(batida.pk)

            if atribuido != dia_civil - UM:
                continue

            if atribuido in mes_por_dia:
                r7b_por_dia[atribuido].append(batida.pk)

            if dia_civil in mes_por_dia and instante.hour == 7:
                candidatos_r7a.append((dia_civil, batida.pk))

        r7a_por_dia = defaultdict(list)

        if candidatos_r7a:
            saidas = {
                (t.data_turno, t.saida.pk)
                for t in turnos_do_colab(
                    colab, inicio - UM, final
                )
                if t.saida is not None
            }

            for dia, pk in candidatos_r7a:
                if (dia - UM, pk) in saidas:
                    r7a_por_dia[dia].append(pk)

        afetados = set()

        contexto["etapa"] = "dias"

        for dia, mes in sorted(mes_por_dia.items()):
            cobertura[mes]["dias_calendario"] += 1

            if dia not in civil and dia not in juiz and dia not in abertos:
                # app/ponto/propositor.py:366-367
                cobertura[mes]["sem_marcas_nos_dois"] += 1
                continue

            cobertura[mes]["dias_comparados_pelas_funcoes"] += 1

            atual, canonico = vereditos(dia)
            ids_abertos = abertos.get(dia, ())
            tags = []

            if atual:
                registrar(mes, "completos_atual", dia)

            if canonico:
                registrar(mes, "completos_juiz", dia)

            sem_retratadas = atual

            if len(civil.get(dia, ())) != len(civil_vivas.get(dia, ())):
                sem_retratadas = variante(colab, dia, civil_vivas)

            if atual != sem_retratadas:
                registrar(mes, "efeito_retratadas_no_civil", dia)

            if sem_retratadas != canonico:
                registrar(mes, "efeito_dia_com_universo_apuravel", dia)

            if atual != canonico:
                sentido = "1_para_0" if atual else "0_para_1"
                registrar(mes, "dias_" + sentido, dia)
                registrar(mes, "dias_delta", dia)
                afetados.add(dia)
                tags.append(sentido)

            if ids_abertos:
                registrar(mes, "turnos_abertos", dia, ids_abertos)

                if atual:
                    registrar(
                        mes, "abertos_completos_atual", dia, ids_abertos
                    )

                if canonico:
                    registrar(
                        mes, "abertos_completos_juiz", dia, ids_abertos
                    )

                if atual != canonico:
                    registrar(
                        mes, "abertos_dia_" + sentido, dia, ids_abertos
                    )
                    registrar(
                        mes, "abertos_dia_delta", dia, ids_abertos
                    )

            r7a = r7a_por_dia.get(dia, ())
            r7b = r7b_por_dia.get(dia, ())

            if r7a:
                registrar(mes, "R7a", dia, batidas=r7a)
                tags.append("R7a")

                if atual and not canonico:
                    registrar(
                        mes, "R7a_com_delta_1_para_0", dia, batidas=r7a
                    )

                restantes = [
                    b for b in civil.get(dia, ())
                    if b.pk not in r7a
                ]

                if atual and not variante(colab, dia, {dia: restantes}):
                    registrar(
                        mes,
                        "R7a_remocao_isolada_muda_veredito",
                        dia,
                        batidas=r7a,
                    )
                    tags.append("R7a_isolado")

            if r7b:
                registrar(mes, "R7b", dia, batidas=r7b)
                tags.append("R7b")

                if not atual and canonico:
                    registrar(
                        mes, "R7b_com_delta_0_para_1", dia, batidas=r7b
                    )

                inclusao = sorted(
                    list(civil.get(dia, ())) + [
                        b for b in juiz.get(dia, ()) if b.pk in r7b
                    ],
                    key=lambda b: b.timestamp,
                )

                if not atual and variante(colab, dia, {dia: inclusao}):
                    registrar(
                        mes,
                        "R7b_inclusao_isolada_muda_veredito",
                        dia,
                        batidas=r7b,
                    )
                    tags.append("R7b_isolado")

            if tags:
                exemplo(mes, dia, tags, r7a, r7b)

        # app/chamados/reconciliador.py:84-116
        contexto["etapa"] = "reconciliador"

        consultas = {
            dia
            for d in abertos
            for dia in (d, d + UM)
            if dia in mes_por_dia
        }

        for dia in sorted(consultas):
            mes = mes_por_dia[dia]

            candidatos = (
                list(abertos.get(dia - UM, ()))
                + list(abertos.get(dia, ()))
            )

            registrar(mes, "janelas_reconciliador", dia, candidatos)

            with patch.object(
                propositor,
                "dia_posicional_c

[truncado em 20000 de 28298 caracteres]

## 20/12 21:24 · sessao 661131520a75 · TRAVA-DA-VM-POR-CHEGADA · leitura · origem=Code

RESUMO: confere | proximo: cancelar medida_f21c e preservar volta_i7 | onde: app/docs/BACKLOG.md:2935 e app/docs/BACKLOG.md:2738

### 1. INTERVALO-PRE-ASSINALADO-CONTRATO — CANCELAR

- FECHADA sem pouso desde 19:06. `app/docs/BACKLOG.md:2935`, `app/docs/CORTES.md:920`.
- `roda_31b` concluiu a medida às 21:03, com a lista do DP completa, segundo `x_2_estado.txt:36`. A correspondente linha no RELATO está [nao verificado].
- A `medida_f21c` aguardava `host_cj5`, também superada. `app/docs/RELATO.md:802`, `x_2_estado.txt:30`.
- Nenhum consumidor de `medida_f21c/r.rc` localizado na cópia. As quatro obras dependentes foram liberadas. `app/docs/RELATO.md:776`. Consumidores externos à cópia [nao verificado].

### 2. BO-ROTULO-FILA-DO-VERIF-RF2 — NÃO CANCELAR

- A C6 fechou com os pousos `f14753762` e `464118b3a`. A RF2 é a obra posterior, ainda ABERTA. `app/docs/BACKLOG.md:2737-2738`, `app/docs/RELATO.md:1166,1309`.
- A i7 foi construída sobre i6 + rq5. A REABRIR encerrou sem pouso. `app/docs/RELATO.md:1488,1497,790`.
- A recomposição sem REABRIR registrada às 19:33 pertence à P14, conforme `app/docs/RELATO.md:791`. Recomposição equivalente da i7 ou fatia posterior [nao verificado].
- A i7 permanece como caminho registrado da RF2, com `verif_i7` encadeado. Sua base precisa de recomposição, mas a substituição ainda carece de confirmação. `x_2_estado.txt:73-76`.

### 3. Trava

O titular registrado é **VINCULO-DE-HOJE-FORA-DO-CENSO/volta_pr7**, PID **1659835**, desde 20:49:34. Nenhum dos dois candidatos figura como titular. `x_2_estado.txt:24`, `bin/trava_teste.sh:28,35-41`.

### 4. Cancelamento autorizado

| Job | PID identificado | Decisão |
|---|---:|---|
| medida_f21c | 3333784 | Cancelar |
| volta_i7 | 1659797, 1659801 | Preservar |

Fonte: `x_2_estado.txt:8-9,22`. Outros descendentes do PID 3333784 [nao verificado].

Linha proposta para o RELATO, após o cancelamento efetivo:

```text
- HH:MM superado INTERVALO-PRE-ASSINALADO-CONTRATO medida_f21c/r.rc (obra fechada sem pouso pelo INTERVALO-ENCERRA-PELA-MEDIDA-V2-2012-1850, lista DP concluida pela roda_31b)
```

Fundamento: `app/docs/CORTES.md:920`, `x_2_estado.txt:36`. Horário e rc efetivos [nao verificado].



## 20/12 21:23 · sessao 2aae6bff93b7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: acertar o alcance do corte e reconferir antes do construtor_m10 | onde: app/colaboradores/services/vinculo.py:757

A opção (A) é compatível com a precedência das obras. A divergência está na lista incompleta das origens e na necessidade de explicitar a intervenção na porta de transferência para resolver B2. `app/docs/BACKLOG.md:2217` `app/colaboradores/services/colaborador.py:152-161`

**Base conferida:** a cópia antecede a implementação descrita na m9. K9 ainda compõe exportação e holerite, e a regeneração consulta a lavra antes do atomic. A identidade do commit `f309e69d1` está [nao verificado]. Uso os anexos para os achados específicos da m9. `app/folha/export.py:728-740` `app/ponto/portas/celula.py:248-267`

## 1. As cinco origens

| Origem | Conferência na cópia |
|---|---|
| Salvar calendário | Confere. Trava vínculo e células antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário | Confere. Grava vínculo antes de sincronizar a fotografia. `app/colaboradores/services/vinculo.py:490-493` |
| Fechar vigência | Confere. UPDATE anterior à regeneração. `app/colaboradores/services/vinculo.py:668-692` |
| Restaurar snapshot | Confere. Travas explícitas de vínculo e células. `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | Confere. Percorre vínculos ativos e vínculos com células futuras. `app/escala/services/cadastro_tipo.py:341-372` |

**Omissão objetiva:** x_2 reúne fechar **e reabrir vigência** na mesma família. O corte cita somente o fechamento. A reabertura também executa UPDATE antes da regeneração, dentro do atomic. Acrescentar `app/colaboradores/services/vinculo.py:757-780` à quarta família do x_2, mantendo cinco famílias.

**Exaustividade das cinco origens:** há outros caminhos na cópia que merecem resposta antes de fechar o alcance.

- Propagação da marca de feriado do posto. Abre atomic, grava vínculo e chama regeneração. `app/colaboradores/services/feriado_do_posto.py:364-372` `app/colaboradores/services/vinculo.py:928-952`
- Alteração de município do posto. Regenera vários vínculos dentro do ato de cadastro. `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998`
- Alteração e exclusão de feriado. O signal alcança a mesma porta que seleciona células sob trava antes da regeneração. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:52-66,94-96`

A cobertura desses caminhos na m9 está [nao verificado]. O contrato precisa demonstrar por que estão cobertos ou excluí-los com fundamento.

## 2. Os cinco bloqueios

| Bloqueio | Cabe somente nas cinco origens de (A)? | Cura exigida |
|---|---|---|
| **B1 — espera circular** | **Sim**, para o contraexemplo do calendário. | Adquirir previamente todas as Empresas pertinentes, reler e só então travar vínculo e célula. `app/escala/folgas.py:649-688` `app/ponto/services/cadastro_futuro.py:30-33` |
| **B2 — transferência** | **Não.** | A transferência precisa adquirir Empresa de origem e destino, em PK crescente, antes da trava do colaborador que já existe. A porta atual consegue gravar a filiação sem essa serialização. `app/colaboradores/services/colaborador.py:84-91,152-161` `app/colaboradores/views.py:1432,1461` |
| **B3 — publicador** | **Não.** | Resolver o conjunto completo de Empresas antes dos colaboradores. Se a releitura revelar outra Empresa, recompor o atomic. O publicador é uma borda própria. `app/holerite/management/commands/processar_lote_holerite.py:124-131` |
| **B4 — identidade legada** | **Não.** | Identidade estável nos novos registros. Legadas sem titular demonstrável seguem para conferência do DP, preservando a cabeça e a cobertura. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140` |
| **B5 — abandono** | **Não.** | Reler filiação sob serialização e consultar o juiz pela competência do fato antes de criar a ausência adicional. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-105` |

B2–B5 podem integrar a cura funcional da COMPETENCIA-PAGA-UM-JUIZ sem antecipar a ordenação integral dos Colaboradores. Contudo, B2 exige explicitar a aquisição de Empresa na transferência, uma borda exterior às cinco citadas. B3 exige corrigir a aquisição das Empresas no publicador. O desenho desses dois reparos consta do x_4, seção 3. Sua implementação na m9 está [nao verificado]. [nao verificado]

B3 admite correção na coordenação do publicador. Deve preservar a empresa impressa no documento e evitar alteração do motor. `app/holerite/motor.py:409-411,489-513`

## 3. Citações e D1

| Citação | Veredito |
|---|---|
| MAPA-TRAVAS, mãe da ORDEM-CADASTRO-CELULA pela f1 | **Confere.** `app/docs/BACKLOG.md:2216-2217` |
| 15 colabs e 106 dia-colab | **Confere**, expressamente contrafactuais da f1. `app/docs/BACKLOG.md:2217` |
| Precedência após o pouso da COMPETENCIA-PAGA | **Confere.** `app/docs/BACKLOG.md:2217` |
| ENTRADA-COM-APETITE-V2 item (5) | **Confere.** Teto escrito no contrato. Estourado, reduzir ao que cabe ou encerrar pela saída do item (3). `app/docs/CORTES.md:922` |

**D1** é a decisão técnica das 18:30 de 20/12. A regeneração da frota sem cobrança viva recebe a trava adicional de Empresa, preservando a ausência de trava adicional de Colaborador. A decisão protege o selo c30 e o mutante `regen_trava_sem_cobranca`. `app/docs/RELATO.md:745`

O assert exato do c30 na cópia está em `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`.

## 4. Lei viva

- **L-117:** confere. Trata-se de corte literal de precedência e escopo, sem necessidade de L-NNN nova. `app/docs/LEIS.md:140` `CLAUDE.md:207-211`
- **PARADA 2:** confere, desde que preservada a proibição de tocar motor, gravado de exportada ou dado de escala/vínculo sem `!`. `CLAUDE.md:189-192`
- **PRINCIPIO:** os cinco bloqueios precisam de certificação. Uma redução que deixe bug estrutural provado no caminho impede o pouso. `CLAUDE.md:158-174` [nao verificado]
- **MENOS-E-MAIS:** a antecipação parcial é coerente com curar na origem e reutilizar as travas existentes. A pendência de identidade histórica deve aproveitar a saída existente do DP. `CLAUDE.md:175-180` `app/folha/export.py:599-665` `app/docs/LEIS.md:124`

O impacto real dos cinco bloqueios em colaboradores, dias, minutos e dinheiro exportado está [nao verificado]. Os números da f1 pertencem à ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2217`

## 5. Registros propostos

### BACKLOG

`app/docs/BACKLOG.md:2552`, célula ESTADO identificada pelo escritor `bin/backlog_estado.py:47-59`.

Texto integral proposto, com preservação das condições vigentes e do teto, em 277 caracteres contando os espaços externos:

```text
LU2-06 16/11: comp 10 emp2/3/4 PAGA (admin, trilha, desfazivel). Pouso so apos espinha chamados/models.py:364 e fio.py:815. Lateral tela+sombra 1.134/620. TETO M10-2120: a m10 e mais uma volta de verificador. Estourado, reduzir ao que cabe ou encerrar pela saida do item (3).
```

Preservar o histórico no RELATO conforme L-109. `app/docs/LEIS.md:137`

### CORTES

Próxima linha da tabela, `app/docs/CORTES.md:923`, após o item de apetite em `:922`, seguindo o formato declarado em `:394-395`.

Minuta do registro, sujeita ao acerto do texto literal com Ronald:

```markdown
| **COMPETENCIA-M10-OPCAO-A-2012-2120** | 2026-12-20 21:20 | conferencia diverge: aguarda acerto do alcance e reconferencia | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-2012-2120 -- corte Ronald; resposta (A); antecipacao parcial da aquisicao de Empresa, com releitura e D1 preservado; teto: a m10 e mais uma volta de verificador. |
```

A coluna da frase deverá receber o literal integral do corte corrigido. `app/docs/CORTES.md:394,920-922`

### RELATO

Proposta de registro da revisão de apetite, conforme `app/docs/CORTES.md:922`:

> COMPETENCIA-PAGA-UM-JUIZ: revisão ENTRADA-COM-APETITE-V2. Teto Ronald: a m10 e mais uma volta de verificador. Conferência diverge na cobertura das origens e na explicitação da borda da transferência. Retorna ao chat. Segue a fila independente.

## 6. Brief do construtor_m10

**Despacho condicionado à reconferência do corte.** `CLAUDE.md:204-225`

**ARQUIVOS:**

- `app/escala/folgas.py`
- `app/colaboradores/services/vinculo.py`
- `app/escala/services/cadastro_tipo.py`
- `app/ponto/services/cadastro_futuro.py`
- `app/ponto/portas/celula.py`
- `app/colaboradores/services/colaborador.py`
- `app/holerite/management/commands/processar_lote_holerite.py`
- `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py`
- `app/ponto/management/commands/marcar_abandono_provisorio.py`
- `app/folha/tests/test_consumidores_competencia_paga.py` — existência na m9 conforme x_3, [nao verificado] na cópia.

Reutilizar `travar_entrega` e `exigir_entrega_travada`, com aquisição de todas as Empresas pertinentes antes das travas de vínculo e célula. `app/folha/export.py:599-665`

### RED por origem

Cada RED deve testemunhar concorrência real, falhando pela inversão da aquisição da Empresa. O controle deve concluir os dois atos e preservar D1. `CLAUDE.md:22-25` `app/docs/RELATO.md:745`

| Caso | Motivo certo do vermelho |
|---|---|
| R1 — salvar calendário multiempresa | Trava vínculo/célula de qualquer titular antes de completar as travas das Empresas pertinentes. `app/escala/folgas.py:649-688` |
| R2 — trocar calendário do vínculo | UPDATE do vínculo antecede a trava de Empresa. `app/colaboradores/services/vinculo.py:488-493` |
| R3 — fechar e reabrir vigência, em dois subcasos | UPDATE de fechamento ou reabertura antecede a trava de Empresa. `app/colaboradores/services/vinculo.py:668-692,757-780` |
| R4 — restaurar snapshot | Trava de vínculo ou célula antecede a de Empresa. `app/colaboradores/services/vinculo.py:1053-1071` |
| R5 — propagar template multiempresa | Regeneração de um titular inicia antes da aquisição do conjunto das Empresas, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:341-372` |

### Cinco certificações

- **B1:** calendário × edição de feriado, ambos concluindo sem inversão. `app/escala/folgas.py:667-688`
- **B2:** transferência concorrente A aberta → B paga, sem regenerar pela guarda obsoleta de A. `app/colaboradores/views.py:1432-1461`
- **B3:** publicadores concorrentes multiempresa, com transferência intercalada, sem aquisição tardia de Empresa. `app/holerite/management/commands/processar_lote_holerite.py:124-131`
- **B4:** renomeação, homônimo e reutilização de nome, sem supressão ou duplicação silenciosa de dias. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`
- **B5:** transferência entre seleção e guarda do abandono, consultando K10 da filiação válida. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-105`

**Preservar os selos:** c30 sem trava adicional de Colaborador e E2 com teto de quatro consultas. `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506` `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`

**PROIBIDO:** lei nova, antecipação da ordenação integral dos Colaboradores, alterações de motor ou de gravado protegido, alteração de dado de escala/vínculo sem `!`, afrouxamento de selos, derivador paralelo e ampliação autônoma do escopo. `CLAUDE.md:11-28,189-192` `app/docs/BACKLOG.md:2217`

**PRONTO:** cinco famílias com RED pelo motivo certo, reabertura incluída, cinco bloqueios certificados e teto no contrato e RELATO. A cobertura das demais bordas deve ser resolvida pela reconferência. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

## 20/12 21:16 · sessao 516e0379eda4 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite intermediaria | onde: app/chamados/services/validacao.py:799

## Entrega mi7a

Aplicados os nove hunks A de x_2, com o conteúdo de x_1. O escritor exige motivo antes do carimbo e do plantio. `app/chamados/services/validacao.py:795-842`.

**Verificação executada:** `python3 -m py_compile` retornou rc 0 nos oito arquivos alterados. `git diff --check` retornou rc 0. Os cinco mutantes abaixo passaram em `git apply --check --recount`.

Execução dos REDs, resultado da suite e certificação dos mutantes [nao verificado]. [nao verificado]

## 1. Hunks aplicados [nao verificado]

| Arquivo | Coordenada BASE | Coordenada curada |
|---|---|---|
| `app/chamados/services/acoes_disputa.py` | `-10,6` | 13-16 |
| `app/chamados/services/acoes_disputa.py` | `-121,6` | 130-156 |
| `app/chamados/services/validacao.py` | `-54,7` | 57 |
| `app/chamados/services/validacao.py` | `-704,7` | 705-707 |
| `app/chamados/services/validacao.py` | `-721,6` | 724 |
| `app/chamados/services/validacao.py` | `-795,6` | 799-806 |
| `app/chamados/services/validacao.py` | `-802,6` | 814-837 |
| `app/chamados/services/validacao.py` | `-847,6` | 883-885 |
| `app/chamados/services/validacao.py` | `-868,11` | 907-912 |

A exigência de motivo permanece centralizada em `validar_pergunta`. A casca antiga comunica a recusa pelo tratamento preexistente de `ok=False`. `app/chamados/services/acoes_disputa.py:66-67`.

## 2. REDs deduzidos da BASE

Os resultados abaixo são deduções estáticas. A execução permanece [nao verificado].

| Teste em `app/chamados/tests/test_implausivel_exige_motivo.py` | RED esperado na BASE | Mutante |
|---|---|---|
| `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite`, linha 111 | A confirmação vazia ultrapassa a guarda antiga, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_service_motivo_so_para_hora_implausivel_preserva_folga`, linha 129 | O controle final implausível recebe aceite, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_service_motivo_irregistravel_desfaz_ato`, linha 168 | A assinatura antiga rejeita o argumento novo. A remoção da guarda da trilha permite prosseguir após falha de registro, `validacao.py:705-707` (BASE), 833-837 (curada). | M4 |
| `test_RED_trilha_irregistravel_recusa_antes_do_plantio_e_do_push`, linha 183 | A assinatura antiga rejeita o argumento novo. A trilha tardia provoca plantio antes da recusa, `validacao.py:705-707` (BASE), 825-874 (curada). | M2, M4 |
| `test_RED_trilha_antecede_plantio_e_some_na_devolucao`, linha 225 | A assinatura antiga rejeita o argumento novo. Sua auditoria ocorre depois do materializador, `validacao.py:847-875` (BASE). | M2, M5 |
| `test_RED_mistura_inline_antigo_e_escritor_A`, linha 253 | O POST com confirmação ultrapassa a guarda antiga, `views_cobrar.py:210-232`, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_mistura_resolver_antigo_e_escritor_A`, linha 285 | O Resolver transmite a confirmação antiga, permitindo o aceite, `app/ponto/services/veredito_celula.py:310-316`. | M1 |
| `test_RED_mistura_declaracao_texto_antiga_e_escritor_A`, linha 334 | A declaração solicita confirmação automática, `declaracao_texto.py:747-749`. O teste exige recusa, resposta preservada e ausência de plantio. | M1 | [nao verificado]
| `test_RED_mistura_regularizacao_antiga_preserva_efeitos_e_avisos`, linha 365 | O símbolo fornecedor está ausente na BASE. O teste também exige seus zero chamadores nas portas antigas, os avisos legados e a persistência sem duplicação no POST repetido. `acoes_disputa.py:121-170` (BASE). | M3 | [nao verificado]

O CPF raspado da fixture foi substituído por um valor de teste já usado em `app/chamados/tests/test_auditar_disputas_padroes.py:134`.

## 3. Regressões e ajuste intermediário

- Regressões diretas atualizadas conforme x_1. `app/chamados/tests/test_service_validar_puro.py:86-94`, `test_bug31_irma_orfa.py:90-94`, `test_bug_par_projetado.py:350-355`, `test_e3_porta_A_reabrir_nao_planta_segunda.py:125-126,178-179`.
- D3 prova a recusa do detalhe antigo tanto com motivo omitido quanto com motivo enviado no POST. O RED esperado na BASE é o aceite da confirmação. M1 remove a proteção. `app/chamados/tests/test_validacao_implausivel.py:93-106`.
- O selo existente já verifica todos os estados literais contra `ESTADOS`. A inclusão do estado novo satisfaz seu contrato por leitura. `app/chamados/tests/test_porta_validacao_pergunta.py:140-165`.

LEI-AKITA: origem=app/chamados/services/validacao.py:705-837, testemunha=validar_pergunta, RED=app/chamados/tests/test_implausivel_exige_motivo.py:111-425, quem-mais-le=app/chamados/services/acoes_disputa.py:25-31, app/ponto/services/veredito_celula.py:310-316, app/chamados/services/declaracao_texto.py:747-749, app/chamados/views_cobrar.py:226, app/chamados/management/commands/validar_classe_a.py:132, app/api/foto_recebida.py:96, juizes novos=0, padrao=escritor unico

## 4. Mutantes

Aplicáveis individualmente sobre a cópia curada pela raiz da worktree.

**M1 — Retira a exigência de motivo vazio.** Alvo `app/chamados/services/validacao.py:801-803`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -798,9 +798,6 @@
                     'msg': frase_implausivel(imp), 'erros': [], 'implausivel': imp}
         if imp and confirmar_implausivel:
             motivo_implausivel = (motivo_implausivel or '').strip()
-            if not motivo_implausivel:
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Informe o motivo para validar a hora implausivel.', 'erros': [], 'implausivel': imp}
             if len(motivo_implausivel) > 300:
                 return {'ok': False, 'estado': 'implausivel',
                         'msg': 'O motivo deve ter ate 300 caracteres.', 'erros': [], 'implausivel': imp}
```

**M2 — Desloca o registro da trilha para depois do plantio.** Alvo `app/chamados/services/validacao.py:814-837,874`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -811,30 +811,6 @@
         _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
-        if imp:
-            # O motivo integra o aceite. Registre-o antes do carimbo e do plantio,
-            # cujo post_save pode emitir uma notificacao imediatamente.
-            from core.observ import evento_kw, ip_da_requisicao
-            req = request or _req_para_trilha(autor)
-            usuario = getattr(req, 'user', None)
-            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
-                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
-                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
-                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
-            trilha = evento_kw(
-                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
-                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
-                ip=ip_da_requisicao(req),
-                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                             'delta_min': imp['delta_min']},
-                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
-            )
-            if trilha is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                        'erros': [], 'implausivel': imp}
         if somente_pergunta:
             escopo_do_plantio.enter_context(preservar_irmas_no_plantio(perg))
         # O261 RECUSA-FALA: a devolução compara o desfecho com a foto anterior ao carimbo.
@@ -872,6 +848,30 @@
                     par = None
                 elif par is None:
                     _materializar_uma(perg.disputa, perg, autor, erros_proprios, reusos_proprios)
+            if imp:
+                # O motivo integra o aceite. Registre-o antes do carimbo e do plantio,
+                # cujo post_save pode emitir uma notificacao imediatamente.
+                from core.observ import evento_kw, ip_da_requisicao
+                req = request or _req_para_trilha(autor)
+                usuario = getattr(req, 'user', None)
+                descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
+                             'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
+                                 perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
+                                 imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+                trilha = evento_kw(
+                    acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
+                    usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
+                    ip=ip_da_requisicao(req),
+                    valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
+                                 'delta_min': imp['delta_min']},
+                    valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
+                                  'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+                )
+                if trilha is None:
+                    transaction.set_rollback(True)
+                    return {'ok': False, 'estado': 'implausivel_sem_motivo',
+                            'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
+                            'erros': [], 'implausivel': imp}
             # K6 pode ter mudado desde a foto anterior. O ato inteiro volta antes de qualquer DEVOLUCAO.
             entregue_depois_do_ato = entrega_que_barra_a_validacao(perg)
             if entregue_depois_do_ato:
```

**M3 — Ativa antecipadamente o auxiliar de regularização na porta antiga do detalhe.** O caso sem materialização perde os avisos legados. `app/chamados/services/acoes_disputa.py:185-204`, `app/chamados/tests/test_implausivel_exige_motivo.py:391,425`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -185,20 +185,7 @@
     _fechada = resultado['disputa_fechada']
     registrar_log(request, 'regularizar_disputa_granular', 'DisputaSupervisao', d.pk,
         'Mat=%s Pend=%s Fechada=%s Erros=%s' % (_n_mat, _pend, _fechada, len(_erros)))
-    try:
-        from chamados.push_utils import push_colaborador [nao verificado]
-        from chamados.catalogo.query import label_motivo
-        motivos_txt = ', '.join(label_motivo(m) for m in (d.motivos or []))
-        push_colaborador(ch.colaborador, 'Sua situacao foi regularizada', [nao verificado]
-            'Supervisao regularizou: %s' % motivos_txt, url='/meu-atendimento/')
-    except Exception:
-        pass
-    try:
-        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
-        push_fcm_colaborador(ch.colaborador, 'Situacao regularizada', [nao verificado]
-            'Supervisao resolveu sua disputa #%s.' % d.pk, tipo='chamado')
-    except Exception:
-        pass
+    avisar_regularizacao(ch, d, resultado)
     if _n_mat == 0 and _pend == 0:
         return resp('aviso', 'Nenhuma pergunta validada para materializar.')
     if _fechada:
```

**M4 — Permite prosseguir quando a trilha falha.** Alvo `app/chamados/services/validacao.py:833-837`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -830,11 +830,6 @@
                 valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
                               'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
             )
-            if trilha is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                        'erros': [], 'implausivel': imp}
         if somente_pergunta:
             escopo_do_plantio.enter_context(preservar_irmas_no_plantio(perg))
         # O261 RECUSA-FALA: a devolução compara o desfecho com a foto anterior ao carimbo.
```

**M5 — Conserva indevidamente a trilha do aceite devolvido.** Alvo `app/chamados/services/validacao.py:883-885`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -880,9 +880,6 @@
                 devolvida = devolver_validacao_recusada(perg, autor, antes=antes_do_ato, request=request,
                                                         origem='validacao recusada pela porta',
                                                         reabrir=not sem_reabrir)
-                if imp and devolvida is not False:
-                    # A devolucao (inclusive a recusa repetida) retira o aceite desta tentativa.
-                    trilha.delete()
         if (somente_pergunta and not entregue_depois_do_ato
                 and not perguntas_prontas_da_disputa(perg.disputa).exists()):
             _fechar_disputa_se_quitada(perg.disputa, autor,
```

**Estado da entrega:** construção e compilação concluídas. Certificação RED-CERTO e autorização de pouso [nao verificado]. [nao verificado]

## 20/12 21:08 · sessao c02c1e170b0a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: pronto | proximo: executar a sonda em prod e fechar o RED de D7 pelo resultado | onde: app/ponto/propositor.py:341-369

### O que cada número mede

| Indicador | Medida e fundamento |
|---|---|
| Completos atual × juiz | Pares únicos `(colab_id, dia)` com veredito verdadeiro, usando a mesma atribuição posicional. `app/ponto/propositor.py:277-369` |
| `1_para_0` e `0_para_1` | Mudanças efetivas de completude nos dois sentidos. `app/ponto/propositor.py:365-369`, `app/ponto/turnos.py:3027-3055` |
| Turnos abertos afetados | Turnos materializados com entrada e sem saída cujo dia muda de veredito. `app/chamados/reconciliador.py:90-116` |
| Janelas afetadas | Mudanças efetivas na resposta do reconciliador, considerando conjuntamente os turnos de D−1 e D. `app/chamados/reconciliador.py:84-116` |
| Minutos previstos | Jornada líquida prevista, somada uma vez por colaborador-dia em cada indicador. `app/escala/utils.py:2395-2484` |
| R7a | Saída julgada pertencente à véspera, ocorrida entre 07h00 e 07h59 locais de D. `app/ponto/turnos.py:1864-1880,3105-3113` |
| R7b | Marca ocorrida em D+1 e atribuída a D pelo juiz. `app/ponto/turnos.py:3027-3055` |
| Exposição financeira | Dias afetados em competência com TXT vigente e presença da matrícula atual no TXT entregue. `app/folha/export.py:668-707,1119-1124` |
| Delta no TXT | Comparação das duas projeções de exportação sobre o gravado existente. `app/folha/export.py:802-853` |

**Achado importante para D7:** o coletor atual consulta `Batida.objects` diretamente, enquanto o juiz exclui as retratadas. A sonda mede também a contribuição dessa diferença de universo para o delta. `app/ponto/propositor.py:362-365`, `app/ponto/turnos.py:2992-3025`.

A substituição exata do trecho coletor em memória passou pela compilação Python na cópia. A execução integral, os novos REDs e os resultados produtivos permanecem [nao verificado]. [nao verificado]

### Sonda completa

```python
import datetime as dt
import inspect
import json
import logging
from collections import defaultdict
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from ponto.models import Batida, TurnoMaterializado, FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto import propositor
from ponto.turnos import (
    batidas_apuraveis,
    dia_das_batidas,
    turnos_do_colab,
)
from chamados.reconciliador import turnos_abertos_de
from escala.utils import minutos_previstos_do_dia
from folha.export import (
    competencia_entregue,
    partes_da_linha,
    montar_linhas_export,
    conteudo_do_txt,
    hash_do_txt,
)


ANO = 2026
MESES = (10, 11, 12)
UM = dt.timedelta(days=1)
LIMITE_EXEMPLOS = 10

logging.disable(logging.CRITICAL)

contexto = {"etapa": "inicio", "colab_id": None}

# app/ponto/propositor.py:341-369
# Executa o coletor original e prepara uma variante somente em memoria.
# Slots, escala, ordenacao, confiabilidade e veredito continuam
# sendo executados pelo corpo original da funcao.
coletor_atual = propositor.dia_posicional_completo

TRECHO_ATUAL = """    viz = (dia - _dtp.timedelta(days=1), dia, dia + _dtp.timedelta(days=1))
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in Batida.objects.filter(
                  colaborador=colab, timestamp__date__in=viz).order_by('timestamp')
              if _tzp.localdate(b.timestamp) == dia]"""

TRECHO_JUIZ = """    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in batidas_por_dia.get(dia, ())]"""


def preparar_coletor():
    fonte = inspect.getsource(coletor_atual)
    assinatura = "def dia_posicional_completo(colab, dia):"

    if fonte.count(TRECHO_ATUAL) != 1 or fonte.count(assinatura) != 1:
        raise RuntimeError("Fonte D7 diferente da copia conferida")

    fonte = fonte.replace(
        assinatura,
        "def dia_posicional_completo(colab, dia, batidas_por_dia):",
        1,
    ).replace(TRECHO_ATUAL, TRECHO_JUIZ, 1)

    ambiente = dict(coletor_atual.__globals__)
    exec(compile(fonte, "<sonda-d7-em-memoria>", "exec"), ambiente)
    return ambiente["dia_posicional_completo"]


def somente_select(execute, sql, params, many, context):
    if many or sql.lstrip().split(None, 1)[0].upper() != "SELECT":
        raise RuntimeError("SQL fora de SELECT")
    return execute(sql, params, many, context)


def preparar_conexao():
    # bin/sonda_leitura.sh:38-43,139-142,234-240
    if not connection.get_autocommit():
        raise RuntimeError("Esperado shell em autocommit")

    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT current_user, current_database(), current_schema(),
                   current_setting('default_transaction_read_only'),
                   current_setting('transaction_read_only')
        """)
        role, banco, schema, padrao, leitura = cursor.fetchone()

        if (role, banco, schema, padrao, leitura) != (
            "leitor", "saas_hasner", "juliani", "on", "on"
        ):
            raise RuntimeError("Contexto de producao leitor divergente")

        # Apenas parametros da sessao, por SELECT.
        cursor.execute("""
            SELECT set_config('statement_timeout', '60s', false),
                   set_config(
                       'default_transaction_isolation',
                       'repeatable read',
                       false
                   )
        """)


GRUPOS = (
    "completos_atual",
    "completos_juiz",
    "dias_1_para_0",
    "dias_0_para_1",
    "dias_delta",
    "efeito_retratadas_no_civil",
    "efeito_dia_com_universo_apuravel",
    "turnos_abertos",
    "abertos_completos_atual",
    "abertos_completos_juiz",
    "abertos_dia_1_para_0",
    "abertos_dia_0_para_1",
    "abertos_dia_delta",
    "janelas_reconciliador",
    "janelas_vetadas_atual",
    "janelas_vetadas_juiz",
    "janelas_vetada_para_visivel",
    "janelas_visivel_para_vetada",
    "turnos_ganham_visibilidade",
    "turnos_perdem_visibilidade",
    "R7a",
    "R7b",
    "R7a_com_delta_1_para_0",
    "R7b_com_delta_0_para_1",
    "R7a_remocao_isolada_muda_veredito",
    "R7b_inclusao_isolada_muda_veredito",
    "dias_afetados",
    "afetados_competencia_entregue",
    "afetados_fechamento_exportado",
    "afetados_matricula_no_txt_vigente",
    "afetados_matricula_txt_indeterminada",
)


def novo_grupo():
    return {
        "dias": set(),
        "turnos": set(),
        "batidas": set(),
        "minutos_previstos": 0,
    }


def resumir(grupo):
    return {
        "colaboradores": len({cid for cid, _ in grupo["dias"]}),
        "dias": len(grupo["dias"]),
        "turnos": len(grupo["turnos"]),
        "batidas": len(grupo["batidas"]),
        "minutos_previstos": grupo["minutos_previstos"],
    }


def agrupar_pelo_juiz(batidas, mapa):
    # app/ponto/turnos.py:3027-3055
    grupos = defaultdict(list)
    for batida in batidas:
        dia = mapa.get(batida.pk)
        if dia is not None:
            grupos[dia].append(batida)
    return grupos


@lru_cache(maxsize=None)
def entrega(empresa_id, mes):
    # app/folha/export.py:668-707,1119-1124
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True
    )
    if registro is None:
        return None, None

    conteudo = registro.conteudo or ""

    if hash_do_txt(conteudo) != registro.hash_sha256:
        return registro, None

    partes = [
        partes_da_linha(linha)
        for linha in conteudo.splitlines()
    ]

    if any(p is None for p in partes):
        return registro, None

    matriculas = {
        p["matricula"] for p in partes
        if p["reg"] == "10"
        and p["competencia"] == f"{ANO}{mes:02d}"
    }

    return registro, matriculas


def selecionar_exemplos(amostras):
    resultado = []
    vistos = set()

    # Alterna categorias para preservar testemunhas dos dois sentidos
    # e dos dois casos RED, respeitando o teto total.
    for indice in range(LIMITE_EXEMPLOS):
        for lista in amostras.values():
            if indice >= len(lista):
                continue

            exemplo = lista[indice]
            chave = (exemplo["colab_id"], exemplo["data"])
            if chave in vistos:
                continue

            vistos.add(chave)
            resultado.append(exemplo)

            if len(resultado) == LIMITE_EXEMPLOS:
                return resultado

    return resultado


def medir():
    variante = preparar_coletor()

    medidas = {
        mes: {grupo: novo_grupo() for grupo in GRUPOS}
        for mes in MESES
    }
    amostras = {mes: defaultdict(list) for mes in MESES}
    cobertura = {mes: defaultdict(int) for mes in MESES}
    cortes = {mes: set() for mes in MESES}
    cache_juiz = {}
    entregues_afetadas = set()

    colaboradores = (
        Colaborador.objects.select_related("empresa")
        .only(
            "id",
            "empresa",
            "empresa__dia_inicio_competencia",
            "codigo_dominio",
        )
        .order_by("pk")
    )

    total_colabs = colaboradores.count()
    processados = 0

    for colab in colaboradores.iterator(chunk_size=100):
        cid = colab.pk
        contexto.update(etapa="carga", colab_id=cid)

        # app/ponto/janelas.py:22-34,47-65
        janelas = {
            mes: janela_fechamento(mes, ANO, colab.empresa)
            for mes in MESES
        }

        mes_por_dia = {}
        for mes, (ini, fim) in janelas.items():
            cortes[mes].add((ini.isoformat(), fim.isoformat()))
            for deslocamento in range((fim - ini).days + 1):
                mes_por_dia[ini + dt.timedelta(days=deslocamento)] = mes

        inicio = min(mes_por_dia)
        final = max(mes_por_dia)

        # O juiz carrega o historico apuravel internamente e inclui PKs
        # reclamadas pelos turnos, inclusive alem do pad.
        # app/ponto/turnos.py:3027-3055,3140-3246
        mapa = dia_das_batidas(colab, inicio - UM, final + UM)

        cruas = list(
            Batida.objects.filter(colaborador_id=cid)
            .filter(
                Q(timestamp__date__range=(inicio - UM, final + UM))
                | Q(pk__in=list(mapa))
            )
            .only("id", "timestamp", "tipo", "retratada_em")
            .order_by("timestamp")
        )

        vivas = batidas_apuraveis(colab, batidas=cruas)

        if set(mapa) - {b.pk for b in vivas}:
            raise RuntimeError("PK julgada ausente do universo apuravel")

        civil = defaultdict(list)
        civil_vivas = defaultdict(list)

        for batida in cruas:
            civil[timezone.localtime(batida.timestamp).date()].append(
                batida
            )

        for batida in vivas:
            civil_vivas[
                timezone.localtime(batida.timestamp).date()
            ].append(batida)

        juiz = agrupar_pelo_juiz(vivas, mapa)

        # Exatamente o universo consultado pelo reconciliador.
        # app/chamados/reconciliador.py:90-101
        abertos = defaultdict(list)
        for pk, dia in (
            TurnoMaterializado.objects.filter(
                colaborador_id=cid,
                entrada__isnull=False,
                saida__isnull=True,
                data_turno__range=(inicio - UM, final),
            )
            .values_list("pk", "data_turno")
        ):
            abertos[dia].append(pk)

        @lru_cache(maxsize=None)
        def previsto(dia):
            return minutos_previstos_do_dia(colab, dia)

        @lru_cache(maxsize=None)
        def vereditos(dia):
            antigo = coletor_atual(colab, dia)
            canonico = variante(colab, dia, juiz)
            cache_juiz[cid, dia] = canonico
            return antigo, canonico

        def registrar(mes, grupo, dia, turnos=(), batidas=()):
            item = medidas[mes][grupo]
            chave = (cid, dia)

            if chave not in item["dias"]:
                item["dias"].add(chave)
                item["minutos_previstos"] += previsto(dia)

            item["turnos"].update(turnos)
            item["batidas"].update(batidas)

        def exemplo(mes, dia, categorias, r7a=(), r7b=(),
                    janela=None):
            dias = (dia,) if janela is None else (dia - UM, dia)
            marcas = {}

            for d in dias:
                for b in civil.get(d, ()) + juiz.get(d, ()):
                    marcas[b.pk] = b

            item = {
                "colab_id": cid,
                "data": dia.isoformat(),
                "categorias": categorias,
                "atual": vereditos(dia)[0],
                "juiz": vereditos(dia)[1],
                "R7a_pks": list(r7a),
                "R7b_pks": list(r7b),
                "batidas": [
                    {
                        "pk": b.pk,
                        "local": timezone.localtime(
                            b.timestamp
                        ).isoformat(),
                        "tipo_gravado": b.tipo,
                        "dia_juiz": (
                            mapa[b.pk].isoformat()
                            if b.pk in mapa else None
                        ),
                        "retratada": b.retratada_em is not None,
                    }
                    for b in sorted(
                        marcas.values(),
                        key=lambda b: (b.timestamp, b.pk),
                    )
                ],
            }

            if janela is not None:
                item["janela"] = janela

            for categoria in categorias:
                lista = amostras[mes][categoria]
                if len(lista) < LIMITE_EXEMPLOS:
                    lista.append(item)

        contexto["etapa"] = "R7"

        # R7a exige a SAIDA julgada do turno, independentemente
        # do tipo gravado na batida.
        # app/ponto/turnos.py:43,1864-1880
        candidatos_r7a = []
        r7b_por_dia = defaultdict(list)

        for batida in vivas:
            instante = timezone.localtime(batida.timestamp)
            dia_civil = instante.date()
            atribuido = mapa.get(batida.pk)

            if atribuido != dia_civil - UM:
                continue

            if atribuido in mes_por_dia:
                r7b_por_dia[atribuido].append(batida.pk)

            if dia_civil in mes_por_dia and instante.hour == 7:
                candidatos_r7a.append((dia_civil, batida.pk))

        r7a_por_dia = defaultdict(list)

        if candidatos_r7a:
            saidas = {
                (t.data_turno, t.saida.pk)
                for t in turnos_do_colab(
                    colab, inicio - UM, final
                )
                if t.saida is not None
            }

            for dia, pk in candidatos_r7a:
                if (dia - UM, pk) in saidas:
                    r7a_por_dia[dia].append(pk)

        afetados = set()

        contexto["etapa"] = "dias"

        for dia, mes in sorted(mes_por_dia.items()):
            cobertura[mes]["dias_calendario"] += 1

            if dia not in civil and dia not in juiz and dia not in abertos:
                # Sem marcas nos dois universos, ambos devolvem False.
                # app/ponto/propositor.py:366-367
                cobertura[mes]["sem_marcas_nos_dois"] += 1
                continue

            cobertura[mes]["dias_comparados_pelas_funcoes"] += 1

            atual, canonico = vereditos(dia)
            ids_abertos = abertos.get(dia, ())
            tags = []

            if atual:
                registrar(mes, "completos_atual", dia)
            if canonico:
                registrar(mes, "completos_juiz", dia)

            # Diagnostico da contribuicao do universo de retratadas.
            sem_retratadas = atual
            if len(civil.get(dia, ())) != len(civil_vivas.get(dia, ())):
                sem_retratadas = variante(colab, dia, civil_vivas)

            if atual != sem_retratadas:
                registrar(mes, "efeito_retratadas_no_civil", dia)

            if sem_retratadas != canonico:
                registrar(mes, "efeito_dia_com_universo_apuravel", dia)

            if atual != canonico:
                sentido = "1_para_0" if atual else "0_para_1"
                registrar(mes, "dias_" + sentido, dia)
                registrar(mes, "dias_delta", dia)
                afetados.add(dia)
                tags.append(sentido)

            if ids_abertos:
                registrar(mes, "turnos_abertos", dia, ids_abertos)

                if atual:
                    registrar(
                        mes, "abertos_completos_atual", dia, ids_abertos
                    )
                if canonico:
                    registrar(
                        mes, "abertos_completos_juiz", dia, ids_abertos
                    )

                if atual != canonico:
                    registrar(
                        mes, "abertos_dia_" + sentido, dia, ids_abertos
                    )
                    registrar(
                        mes, "abertos_dia_delta", dia, ids_abertos
                    )

            r7a = r7a_por_dia.get(dia, ())
            r7b = r7b_por_dia.get(dia, ())

            if r7a:
                registrar(mes, "R7a", dia, batidas=r7a)
                tags.append("R7a")

                if atual and not canonico:
                    registrar(
                        mes, "R7a_com_delta_1_para_0", dia, batidas=r7a
                    )

                # Prova isolada: retira apenas as saidas R7a.
                restantes = [
                    b for b in civil.get(dia, ())
                    if b.pk not in r7a
                ]

                if atual and not variante(colab, dia, {dia: restantes}):
                    registrar(
                        mes,
                        "R7a_remocao_isolada_muda_veredito",
                        dia,
                        batidas=r7a,
                    )
                    tags.append("R7a_isolado")

            if r7b:
                registrar(mes, "R7b", dia, batidas=r7b)
                tags.append("R7b")

                if not atual and canonico:
                    registrar(
                        mes, "R7b_com_delta_0_para_1", dia, batidas=r7b
                    )

                # Prova isolada: inclui apenas as marcas R7b.
                inclusao = sorted(
                    list(civil.get(dia, ())) + [
                        b for b in juiz.get(dia, ()) if b.pk in r7b
                    ],
                    key=lambda b: b.timestamp,
                )

                if not atual and variante(colab, dia, {dia: inclusao}):
                    registrar(
                        mes,
                        "R7b_inclusao_isolada_muda_veredito",
                        dia,
                        batidas=r7b,
                    )
                    tags.append("R7b_isolado")

            if tags:
                exemplo(mes, dia, tags, r7a, r7b)

        # Exerce o consumidor REAL nos dois cenarios.
        # app/chamados/reconciliador.py:84-116
        contexto["etapa"] = "reconciliador"

        consultas = {
            dia
            for d in abertos
            for dia in (d, d + UM)
            if dia in mes_por_dia
        }

        for dia in sorted(consultas):
            mes = mes_por_dia[dia]
            candidatos = (
                list(abertos.get(dia - UM, ()))
                + list(abertos.get(dia, ()))
            )

            registrar(mes, "janelas_reconciliador", dia, candidatos)

            with patch.object(
                propositor, "dia_posicional_completo",
                new=lambda c, d: vereditos(d)[0],
            ):
                antes = turnos_abertos_de(colab, dia)

            with patch.object(
                propositor, "dia_posicional_completo",
                new=lambda c, d: vereditos(d)[1],
            ):
                depois = turnos_aber

[truncado em 20000 de 27391 caracteres]

## 20/12 21:08 · sessao acc2765bb50f · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/chamados/services/validacao.py:1312

**O38 dz11 — cura entregue na cópia.**

- **B1:** causa vigente da irmã relida do `recusa_motivo` persistido. `validacao.py:1312`
- **B2:** aviso superado retirado, preservando a autoria da validação. `validacao.py:1320,1324,1451`, `views_cobrar.py:249`
- **B3:** relatos individuais de reaproveitamento e folga preservados. `materializacao.py:1504`, `validacao.py:1245,1340-1343`

**REDs e mutantes**

| RED | Mutante |
|---|---|
| `test_validar_diz_o_desfecho.py:574` | Recupera a causa acumulada anteriormente. |
| `test_validar_diz_o_desfecho.py:624` | Conserva o aviso superado ou ignora a identidade do ato. |
| `test_validar_diz_o_desfecho.py:676` | Descarta o relato factual individual. |

Mutantes e âncoras históricas corrigidos em `e4c_f5_voltaD_mutantes.py:33-58`. Catraca atualizada em `test_e4c_f5_selo_catraca.py:25`.

**Prova estática:** sete arquivos Python compilados, 18 âncoras únicas e Ruff verde com `ruff.toml:5`. Utilizei a versão local 0.17.4, enquanto a dependência declarada é 0.16.4 (`requirements.txt:34`). [nao verificado]

Execução dos REDs, morte dos mutantes e suíte [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do cabeçalho. [nao verificado]

LEI-AKITA: origem=validar_pergunta e composicao do recibo, testemunha=ato vigente + juiz de materializacao + Batida, RED=tres cenarios do laco_dz10, quem-mais-le=inline/lote/detalhe/fio/Copiloto, juizes novos=0, padrao=Single Source of Truth

## 20/12 21:08 · sessao adcd5b4b1d63 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes, selos e Ruff | onde: app/chamados/services/fabrica_da_celula.py:419

**Cura entregue em três arquivos.**

- D1: complementação da pauta ordinária viva, inclusive com prazo, pela porta pública que preserva sua identidade e registra a atualização. `app/chamados/services/fabrica_da_celula.py:435`, `app/pautas/services.py:216`
- D2: revalidação da batida apurável atribuída ao dia, sob a trava do colaborador. `app/chamados/services/fabrica_da_celula.py:389`, `app/chamados/services/fabrica_da_celula.py:413`

**RED e mutantes esperados**

| Teste | Mutante | [nao verificado]
|---|---|
| T17 | Restaurar o filtro de pauta sem prazo ou o UPDATE restrito a prazo nulo. A entrega esperada pelo DP falha. `app/escala/tests/test_o143_batida_sem_vinculo.py:558` |
| T18 | Retirar a revalidação da batida apurável. A fábrica entrega o diagnóstico retratado. `app/escala/tests/test_o143_batida_sem_vinculo.py:604` |

**Validação:** sintaxe dos três arquivos e `git diff --check` passaram. Ruff indisponível no ambiente. RED, mutantes, T15/T16 e selos aguardam certificação [nao verificado].

Commit pendente pela proibição expressa de `git commit` e escrita em `.git*` no brief. [nao verificado]

LEI-AKITA: origem=fabrica_da_celula (entrega do fato posterior), testemunha=batidas_apuraveis + porta publica da Pauta, RED=T17 T18, quem-mais-le=lista de pautas, chip, C14, juizes novos=0, padrao=escritor unico

## 20/12 21:07 · sessao 45f7d25e0ccd · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: lacuna | proximo: executar a sonda na sombra com a arvore da m9 | onde: app/folha/export.py:728

A cópia contém K6 e K9, mas a implementação de K10 documentada para a m9 está ausente. A pauta também conserva o formato legado baseado em nome. A correspondência integral com `f309e69d1` está [nao verificado]. `app/folha/export.py:668-740` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`

## 1. Contrato das colunas

| Coluna | Medida |
|---|---|
| Classe | B1–B5 do verif_m9 e filhas de identidade indeterminada. |
| Competência | Janela da empresa e competência do fato. `app/ponto/janelas.py:66-72` `app/ponto/services/fechamento.py:1979` |
| Colabs únicos | PKs distintos nos resultados das funções reais. |
| Dias únicos | Pares distintos `(colaborador_id, data)`. |
| Minutos | Jornada prevista líquida desses pares, como medida de exposição. `app/escala/utils.py:2395-2436` |
| Dinheiro exportado errado | [nao verificado]. O TXT fornece quantidades de rubricas em dias e horas centesimais. `app/folha/export.py:34-43,224-256` |

### Alcance por bloqueio

| Classe | Universo medido pela sonda |
|---|---|
| B1 | Estoque gerado alcançável, com subconjunto de K9 aberta e oferta real do botão de feriado. `app/ponto/services/cadastro_futuro.py:8-34` `app/colaboradores/services/calendario.py:879-881` |
| B2 | Células geradas cuja K9 atual permite edição e para as quais existe outra empresa com K9 impeditiva na competência daquele dia. `app/folha/export.py:709-740` |
| B3 | Titulares dos documentos e candidatos registrados pelo motor dos lotes, incluindo o censo de documentos em lotes sem carimbo final. `app/holerite/motor.py:373-411,489-508` |
| B4 | Dias retornados pelo juiz do beco em competência entregue. `app/escala/services/cadastro_realidade.py:492-609` |
| B5 | Dias examináveis após turnos abertos no universo do abandono. `app/ponto/turnos.py:1864-1879` `app/ponto/management/commands/marcar_abandono_provisorio.py:41-105` |
| Legadas | Filhas das cabeças da pauta cuja identificação histórica não pode ser certificada. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140` |

**B1, B2, B3 e B5:** incidência histórica das corridas e respectivos prejuízos são impossíveis de quantificar pela trilha fornecida. A sonda mede exposição potencial. [nao verificado]

**B4:** a identidade histórica das filhas legadas e a ocorrência efetiva de supressões ou duplicações permanecem [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`

## 2. Sonda completa

Executar pelo mecanismo `bin/sonda_leitura.sh --sombra`, sobre a árvore desejada. `bin/sonda_leitura.sh:225-240`

O script consulta o estoque atual nas janelas históricas. A configuração do relógio para alcançar células geradas de competências anteriores constitui uma medida contrafactual sobre esse estoque. `app/ponto/services/cadastro_futuro.py:8-34`

A disponibilidade e a assinatura de K10 na árvore da m9, assim como a execução integral da sonda, estão [nao verificado].

```python
from collections import Counter, defaultdict
from datetime import date, timedelta
from functools import lru_cache
from io import StringIO
import json
import re

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import contexto_calendario
from chamados.catalogo.motor import VIVOS, COBRANCA
from chamados.juizes import competencia_do_chamado
from chamados.models import ChamadoColaborador, PerguntaDisputa
from escala.services.cadastro_realidade import (
    dias_folga_nao_definida_sem_porta,
)
from escala.utils import minutos_previstos_do_dia
from folha.export import (
    competencia_entregue,
    competencia_fechada_para_celula,
    classificar_export,
    hash_do_txt,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import q1_vigente_x_gravado
from holerite.models import Holerite, LoteHolerite
from pautas.models import Pauta
from pautas.management.commands.pauta_folga_nao_definida_exportada import MARCA
from pautas.management.commands.pauta_pago_x_devido_exportada import (
    Command as PagoDevido,
)
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import hash_do_gravado
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.fechamento import (
    competencia_do_fato,
    universo_da_competencia,
)
from ponto.turnos import turnos_do_colab


NV = "[nao verificado]"
ANO = 2026
MESES = (9, 10, 11, 12)

# Implementacao mencionada pelo anexo m9 e RELATO.md:4869.
# Ausente na copia examinada. Nenhum substituto local para K10.
try:
    from folha.services.competencia_paga import competencia_ja_paga
except ModuleNotFoundError as exc:
    if exc.name != "folha.services.competencia_paga":
        raise
    competencia_ja_paga = None


def emitir(tipo, **dados):
    print(tipo, json.dumps(
        dados, ensure_ascii=False, default=str, sort_keys=True
    ))


def dias_entre(ini, fim):
    return (
        ini + timedelta(days=n)
        for n in range(max(0, (fim - ini).days + 1))
    )


def como_data(valor):
    return date.fromisoformat(valor) if isinstance(valor, str) else valor


def main():
    agora = timezone.localtime()
    hoje = agora.date()
    print("timezone.localtime =", agora.isoformat())
    print("K10_disponivel =", competencia_ja_paga is not None)

    empresas = list(Empresa.objects.order_by("pk"))
    colabs = {
        c.pk: c
        for c in Colaborador.objects.select_related("empresa")
    }

    pares = defaultdict(set)
    titulares = defaultdict(set)
    legadas = defaultdict(set)
    universos = defaultdict(set)

    # Autoridades reais: folha/export.py:668-740.
    @lru_cache(maxsize=None)
    def k6(eid, mes):
        return competencia_entregue(eid, mes, ANO)

    @lru_cache(maxsize=None)
    def k9(eid, mes, cid):
        return competencia_fechada_para_celula(eid, mes, ANO, cid)

    @lru_cache(maxsize=None)
    def k10(eid, mes):
        if competencia_ja_paga is None:
            return NV
        return competencia_ja_paga(eid, mes, ANO)

    @lru_cache(maxsize=None)
    def minutos(cid, dia):
        return minutos_previstos_do_dia(colabs[cid], dia)

    def resumo_pares(conjunto):
        return {
            "colabs_unicos": len({cid for cid, _ in conjunto}),
            "dias_unicos": len(conjunto),
            "datas_civis_distintas": len({d for _, d in conjunto}),
            "minutos_previstos": sum(
                minutos(cid, d) for cid, d in conjunto
            ),
        }

    def hash_txt_09():
        # Registros vigentes e historicos, sem expor o TXT.
        # folha/models.py:75-100; folha/export.py:568.
        return {
            r.pk: (
                r.empresa_id,
                r.hash_sha256,
                hash_do_txt(r.conteudo) if r.conteudo else None,
                r.invalidada_em,
                r.substituida_por_id,
            )
            for r in ExportacaoDominio.objects.filter(
                mes=9, ano=ANO
            )
        }

    txt_antes = hash_txt_09()

    gravados_09 = set(
        FechamentoMensal.objects.filter(mes=9, ano=ANO)
        .values_list("colaborador_id", flat=True)
    )
    gravado_antes = {
        cid: hash_do_gravado(colabs[cid], 9, ANO)
        for cid in gravados_09
    }

    # 1. Censo das guardas no universo real da competencia.
    # ponto/services/fechamento.py:505-566.
    for emp in empresas:
        for mes in MESES:
            ids = set(
                universo_da_competencia(mes, ANO, emp.pk)
                .values_list("pk", flat=True)
            )
            universos[mes].update(ids)

            grupos = defaultdict(list)
            for cid in sorted(ids):
                respostas = (
                    k6(emp.pk, mes),
                    k9(emp.pk, mes, cid),
                    k10(emp.pk, mes),
                )
                grupos[respostas].append(cid)

            for (entregue, fechada, paga), cids in grupos.items():
                emitir(
                    "GUARDAS",
                    empresa_id=emp.pk,
                    competencia=mes,
                    K6=entregue,
                    K9=fechada,
                    K10=paga,
                    colabs_unicos=len(cids),
                    colab_ids=cids,
                )

    # Chamados vivos pela competencia real de seu fato.
    # chamados/catalogo/motor.py:24-29
    # chamados/juizes.py:2651-2673.
    chamados_medidos = set()

    chamados = ChamadoColaborador.objects.filter(
        status_local__in=VIVOS
    ).select_related("colaborador__empresa")

    for ch in chamados.iterator():
        cc = competencia_do_chamado(ch)
        if cc is None or cc.ano != ANO or cc.mes not in MESES:
            continue

        eid = ch.colaborador.empresa_id
        cid = ch.colaborador_id

        entregue = k6(eid, cc.mes)
        fechada = k9(eid, cc.mes, cid)
        paga = k10(eid, cc.mes)

        chamados_medidos.add(ch.pk)
        emitir(
            "CHAMADO_VIVO",
            chamado_id=ch.pk,
            colab_id=cid,
            empresa_id=eid,
            competencia=cc.mes,
            dia=cc.dia,
            estado_atual=ch.status_local,
            em_cobranca=ch.status_local in COBRANCA,
            K6=entregue,
            K9=fechada,
            K10=paga,
            destino_apos_migracao=NV,
        )

    # Vinculos efetivamente persistidos das perguntas aos destinos.
    for pid, destino in PerguntaDisputa.objects.filter(
        chamado_destino_id__in=chamados_medidos
    ).values_list("pk", "chamado_destino_id"):
        emitir(
            "DESTINO_OBSERVADO",
            pergunta_id=pid,
            chamado_id=destino,
        )

    # 2. B1/B2: estoque gerado nas janelas reais.
    # cadastro_futuro.py:8-34.
    for emp in empresas:
        for mes in MESES:
            ini, fim = janela_fechamento(mes, ANO, emp)

            estoque = alcance_celulas_geradas(
                hoje=ini - timedelta(days=1),
                travar=False,
            ).filter(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            ).values_list("colaborador_id", "data")

            brutos = set(estoque)
            abertos = {
                (cid, dia)
                for cid, dia in brutos
                if not k9(emp.pk, mes, cid)
            }

            emitir(
                "ESTOQUE_B1_B2",
                empresa_id=emp.pk,
                competencia=mes,
                natureza="contrafactual sobre estoque atual",
                bruto=resumo_pares(brutos),
                K9_aberta=resumo_pares(abertos),
            )

            # B1: oferta real da tela, sem copiar seu predicado.
            # colaboradores/services/calendario.py:293-315,879-881.
            for cid in sorted({cid for cid, _ in abertos}):
                ctx = contexto_calendario(
                    colabs[cid],
                    {
                        "modo": "competencia",
                        "mes": str(mes),
                        "ano": str(ANO),
                    },
                    agora=agora,
                )

                oferecidos = {
                    como_data(d["data"])
                    for d in ctx["dias"]
                    if d.get("feriado_vira_trabalho_oferecido")
                }

                pares["B1", mes].update(
                    (c, d)
                    for c, d in abertos
                    if c == cid and d in oferecidos
                )

            # B2: possibilidade de transferencia entre guardas.
            # A janela do destino tambem e perguntada ao sistema.
            for cid, dia in abertos:
                for destino in empresas:
                    if destino.pk == emp.pk:
                        continue

                    borda = janela_atual(dia, destino)[1]
                    if borda.year != ANO:
                        continue

                    if k9(destino.pk, borda.month, cid):
                        pares["B2", mes].add((cid, dia))
                        break

    # B3: titulares e candidatos registrados pelo motor.
    # holerite/motor.py:373-411,489-508.
    for mes in MESES:
        sem_carimbo = set()
        empresa_divergente = set()
        lotes_sem_carimbo = set()

        docs = Holerite.objects.filter(
            competencia_mes=mes,
            competencia_ano=ANO,
            lote__isnull=False,
        ).values_list(
            "lote_id",
            "colaborador_id",
            "empresa_folha_id",
            "colaborador__empresa_id",
            "lote__publicado_em",
        )

        for lid, cid, impressa, atual, publicado in docs: [nao verificado]
            titulares["B3", mes].add(cid)

            if publicado is None: [nao verificado]
                sem_carimbo.add(cid)
                lotes_sem_carimbo.add(lid)

            if impressa is not None and impressa != atual:
                empresa_divergente.add(cid)

        for lote in LoteHolerite.objects.filter(
            competencia_mes=mes,
            competencia_ano=ANO,
        ):
            for item in (lote.detalhe or {}).get("itens", []):
                if item.get("status") == "ok":
                    cid = item.get("colaborador_id")
                    if cid is not None:
                        titulares["B3", mes].add(cid)

        emitir(
            "B3_ESTADO_OBSERVADO",
            competencia=mes,
            colab_ids_sem_carimbo=sorted(sem_carimbo),
            lote_ids_sem_carimbo=sorted(lotes_sem_carimbo),
            colab_ids_empresa_impressa_divergente=sorted(
                empresa_divergente
            ),
            causa_deadlock=NV,
        )

    # B4: juiz real do beco e acervo de filhas.
    # escala/services/cadastro_realidade.py:492-609.
    # pautas/management/commands/
    # pauta_folga_nao_definida_exportada.py:104-140.
    for emp in empresas:
        for mes in MESES:
            ini, fim = janela_fechamento(mes, ANO, emp)

            if k6(emp.pk, mes):
                for cid, fato in dias_folga_nao_definida_sem_porta(
                    emp, ini, fim, hoje, agora=agora
                ):
                    pares["B4", mes].add(
                        (cid, como_data(fato["data"]))
                    )

            cabecas = Pauta.objects.nao_canceladas().filter(
                ancora_tipo="competencia",
                ancora_id=f"{emp.pk}:{ANO:04d}-{mes:02d}",
                pai__isnull=True,
                texto__startswith=MARCA,
            )

            filhas = Pauta.objects.nao_canceladas().filter(
                pai__in=cabecas,
                ancora_tipo="competencia",
                remetente_departamento="ti",
                destinatario_departamento="dp",
            )

            for pid, texto in filhas.values_list("pk", "texto"):
                # Censo textual, sem resolver pessoas pelo nome.
                # O marcador col<ID> vem do anexo x_2, B4.
                # O parser real da m9 esta ausente da copia.
                if not re.search(r"\bcol[0-9]+\b", texto):
                    legadas[mes].add(pid)
                else:
                    emitir(
                        "FILHA_COM_MARCADOR",
                        competencia=mes,
                        pauta_id=pid,
                        identidade_historica=NV,
                    )

    # B5: leitura dos turnos no universo do abandono.
    # marcar_abandono_provisorio.py:41-105.
    # O comando nao e chamado, nem em dry-run.
    candidatos = Colaborador.objects.filter(
        situacao="ativo",
        usuario__isnull=False,
        onboarding_completo=True,
    ).select_related("empresa")

    for c in candidatos.iterator():
        turnos = turnos_do_colab(
            c,
            hoje - timedelta(days=365),
            hoje,
            ate=agora,
        )

        for t in turnos:
            if not t.aberto or not t.entrada:
                continue

            # Universo bruto de datas examinaveis.
            # A selecao adicional embutida no escritor nao e refeita.
            for dia in dias_entre(
                t.data_turno + timedelta(days=1),
                hoje - timedelta(days=1),
            ):
                mes, ano = competencia_do_fato(c, dia)
                if ano == ANO and mes in MESES:
                    pares["B5", mes].add((c.pk, dia))

    if competencia_ja_paga is not None:
        for mes in MESES:
            expostos_transferencia = set()

            for cid, dia in pares["B5", mes]:
                c = colabs[cid]
                if k10(c.empresa_id, mes):
                    continue

                for destino in empresas:
                    if destino.pk == c.empresa_id:
                        continue

                    borda = janela_atual(dia, destino)[1]
                    if borda.year == ANO and k10(
                        destino.pk, borda.month
                    ):
                        expostos_transferencia.add((cid, dia))
                        break

            emitir(
                "B5_TRANSFERENCIA_POTENCIAL",
                competencia=mes,
                **resumo_pares(expostos_transferencia),
            )

    # 3. TXT vigente x gravado, pela funcao existente.
    # folha/services/vigia_txt.py:163-197,207-271.
    emp_por_id = {emp.pk: emp for emp in empresas}

    for linha in q1_vigente_x_gravado(empresas=empresas)["linhas"]:
        mes = linha["mes"]
        if linha["ano"] != ANO or mes not in MESES:
            continue

        eid = linha["empresa_id"]
        emitir(
            "Q1",
            empresa_id=eid,
            competencia=mes,
            export_id=linha["export_id"],
            estado=linha["estado"],
            classe=linha.get("classe"),
            causalidade_B1_B5=NV,
            dinheiro_reais=NV,
        )

        diff = linha.get("diff")
        if not diff:
            continue

        # Indice apenas para correlacao com cadastro atual.
        # A matricula jamais sai na impressao.
        # folha/export.py:955-957,1125.
        por_codigo = defaultdict(set)

        for item in classificar_export(emp_por_id[eid], mes, ANO):
            codigo = item.get("codigo_dominio")
            if codigo:
                por_codigo[codigo.zfill(10)].add(
                    item["colaborador_id"]
                )

        for classe in (
            "valor_moveu",
            "porta_moveu",
            "datas_por_chave",
        ):
            for mov in diff.get(classe, []):
                ids = por_codigo.get(mov["matricula"], set())

                dados = {
                    chave: mov[chave]
                    for chave in (
                        "rubrica",
                        "rubricas",
                        "valor_vigente",
                        "valor_hoje",
                        "lado",
                        "status",
                        "motivo",
                        "so_no_vigente",
                        "so_em_hoje",
                    )
                    if chave in mov
                }

                emitir(
                    "Q1_DIFERENCA",
                    classe=classe,
                    empresa_id=eid,
                    competencia=mes,
                    colab_id_atual=(
                        next(iter(ids)) if len(ids) == 1 else NV
                    ),
                    identidade_historica=NV,
                    **dados,
                )

    # Gravado x devido, pelo leitor da pauta existente.
    # pauta_pago_x_devido_exportada.py:97-142.
    leitor = PagoDevido(
        stdout=StringIO(),
        stderr=StringIO(),
    )

    for mes in MESES:
        ids = universos[mes] | set(
            FechamentoMensal.obje

[truncado em 20000 de 23562 caracteres]

## 20/12 21:03 · sessao be4ed39bbea4 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · leitura · origem=Code

RESUMO: lacuna | proximo: executar os REDs de mistura com a particao de 9 hunks em mi7a e 13 em mi7b | onde: app/chamados/services/acoes_disputa.py:25-31

**A partição é viável pela leitura dos contratos.** Exige dividir `acoes_disputa.py` e `validacao.py` por hunk. Publicar esses dois arquivos integralmente no primeiro pouso reproduziria a incompatibilidade de assinatura. A comprovação executada das misturas permanece [nao verificado]. `app/chamados/services/acoes_disputa.py:25-31`.

## 1. Partição exata de x_3

As coordenadas dos hunks abaixo são as do lado antigo do diff fornecido.

| Arquivo | Hunk | Pouso | Conteúdo e referência na mi7 | [nao verificado]
|---|---:|---|---|
| `acoes_disputa.py` | -10,6 | A | Acrescenta `acao_aplicar_declaracao_texto`, linhas 13-16. |
| `acoes_disputa.py` | -21,6 | B | Transporta `motivo_implausivel`, linhas 27-31. |
| `acoes_disputa.py` | -37,7 | B | Trata explicitamente o estado novo, linhas 47-48. |
| `acoes_disputa.py` | -121,6 | A | Acrescenta `avisar_regularizacao`, linhas 131-157. |
| `acoes_disputa.py` | -150,20 | B | Ativa o aviso novo no detalhe, linha 189. |
| `declaracao_texto.py` | -744,6 | B | Retira confirmação automática, linhas 747-749. |
| `fio.py` | -816,7 | B | Admite a ação de declaração textual, linhas 818-819. |
| `fio.py` | -825,6 | B | Importa e chama a ação nova, linhas 828-830. |
| `fio.py` | -947,22 | B | Importa e chama o aviso novo, linhas 953-954. |
| `validacao.py` | -54,7 | A | Registra o estado novo em `ESTADOS`, linha 57. |
| `validacao.py` | -113,7 | B | Altera a mensagem que orienta a confirmação, linhas 114-118. |
| `validacao.py` | -704,7 | A | Acrescenta argumento opcional à assinatura, linhas 705-707. |
| `validacao.py` | -721,6 | A | Documenta o argumento novo, linha 724. |
| `validacao.py` | -795,6 | A | Exige motivo válido, linhas 799-806. |
| `validacao.py` | -802,6 | A | Registra trilha antes do carimbo, linhas 814-837. |
| `validacao.py` | -847,6 | A | Retira trilha quando o aceite é devolvido, linhas 880-885. |
| `validacao.py` | -868,11 | A | Evita segunda trilha do aceite implausível, linhas 907-912. |
| `app/chamados/views.py` | -509,9 | B | Delega declaração textual, linhas 511-513. |
| `app/ponto/services/veredito_celula.py` | -310,6 | B | Transporta motivo ao escritor, linhas 310-316. |
| `app/templates/chamados/partials/_pergunta_card.html` | -83,6 | B | Campo de motivo, linhas 83-91. |
| `app/templates/chamados/partials/modal_fio.html` | -303,6 | B | Campo de motivo, linhas 303-311. |
| `app/templates/ponto/partials/_veredito_dia.html` | -24,6 | B | Campo de motivo no Resolver, linhas 24-33. |

Os cinco primeiros arquivos da tabela estão em `app/chamados/services/`. A distribuição contabiliza os 22 hunks do `x_3_mi7_producao.diff` fornecido.

Dois cuidados determinam o recorte:

- A mensagem de `frase_implausivel` fica em B para preservar a orientação anterior enquanto os formulários antigos estiverem publicados. `app/chamados/services/validacao.py:114-118`.
- A extração de `avisar_regularizacao` fica em A, e sua ativação fica em B. Ativá-la em A já mudaria o comportamento dos pushes da regularização. `app/chamados/services/acoes_disputa.py:131-189`.

### Dependências transitivas

| Consumidor | Cadeia de dependência |
|---|---|
| Detalhe, fio, modal, inline | `views.py:517-534`, `views.py:701-708,988-991`, `fio.py:871-885` e `views_cobrar.py:154-162,226` → `acoes_disputa.py:19-31` → `validacao.py:705-707`. |
| Validação em lote | `validacao.py:1197,1244` importa tardiamente a própria casca de `acoes_disputa.py:25-31`, que retorna ao escritor. As assinaturas continuam compatíveis. |
| Declaração textual | `views.py:512` e `fio.py:829` → `acoes_disputa.py:14` → `declaracao_texto.py:678,747-749` → `validacao.py:705-707`. |
| Consulta da declaração | `declaracao_texto.py:695` → `fio.py:2303-2314` → `declaracao_texto.instancia_do_motivo`. O ciclo tardio já existe e os símbolos permanecem disponíveis. |
| Regularização | `views.py:503-508` → `acoes_disputa.py:189`. `fio.py:946-954` também passa a importar o aviso após materialização e auditoria. |
| Pushes | `acoes_disputa.py:143-157` importa tardiamente os fornecedores existentes `push_utils.py:114-118`, `catalogo/query.py:34-41` e `fcm_utils.py:101-106`. |
| Trilha obrigatória | `validacao.py:817-837` → `app/core/observ.py:35-42,94-162`, cuja API existente devolve o registro ou `None`. |
| Resolver | `app/ponto/views.py:3583-3596` → `app/ponto/services/veredito_celula.py:255,310-316` → `validacao.py:705-707`. |

Os caminhos abreviados da tabela referem-se a `app/chamados/`, com os serviços em `app/chamados/services/`.

Os templates são consumidores de B. O detalhe inclui `_pergunta_card.html` em `app/templates/chamados/detalhe_local.html:290`, o modal é renderizado em `app/chamados/views.py:964`, e a grade inclui `_veredito_dia.html` em `app/templates/colaboradores/partials/_calendario_grade.html:158`. Nenhum dos três hunks introduz tag Python nova.

## 2. Prova de compatibilidade

### Mi7a com consumidores antigos

**A assinatura permanece retrocompatível.** `motivo_implausivel` é acrescentado como argumento exclusivamente nomeado, com valor padrão vazio. Todas as chamadas antigas continuam admissíveis sintaticamente. `app/chamados/services/validacao.py:705-707`.

**Para a operação plausível, o caminho permanece equivalente.**

- Os blocos novos dependem de `imp`, e o aceite de folga conserva sua porta. `app/chamados/services/validacao.py:795-837`.
- A auditoria convencional mantém os argumentos e a descrição anteriores. `app/chamados/services/validacao.py:907-912`, x_3.
- Os dois símbolos acrescentados em A ainda não recebem chamadas pelas portas antigas. `app/chamados/services/acoes_disputa.py:13-16,131-157`, x_3.

**Para a confirmação implausível sem motivo, a recusa acontece antes do carimbo e do plantio.** A leitura, a trava e o juiz antecedem a exigência de motivo, que retorna antes da escrita do aceite. `app/chamados/services/validacao.py:741-806,842-875`.

Os consumidores antigos sabem comunicar a recusa:

- `acao_validar_pergunta` possui tratamento genérico preexistente de `ok=False`, devolvendo aviso com `r['msg']`. `app/chamados/services/acoes_disputa.py:67-68`.
- O Resolver devolve `resultado['ok']` e a mensagem. `app/ponto/services/veredito_celula.py:310-316`.
- A declaração textual antiga ainda solicita confirmação automática. O escritor A recusa essa confirmação por ausência de motivo. A declaração pode ter criado a pergunta ou gravado a resposta em atomic anterior, portanto a garantia é ausência de aceite e plantio implausível. `app/chamados/services/declaracao_texto.py:684-749`, x_3.

As chamadas preexistentes de correção, CLI e API também continuam admissíveis, pois utilizam a assinatura antiga e consultam o resultado. `app/chamados/services/acoes_disputa.py:400,463-474`, `app/chamados/management/commands/validar_classe_a.py:115,132-133`, `app/api/foto_recebida.py:62,96-98`.

### Mi7b com mi7a residente

Os símbolos e a assinatura que B exige já estarão disponíveis tanto nos módulos A residentes quanto nos módulos B carregados posteriormente. A declaração textual também conserva sua assinatura própria. `app/chamados/services/acoes_disputa.py:13-16,27-31,131-157`, `app/chamados/services/validacao.py:705-707`, `app/chamados/services/declaracao_texto.py:670-678`.

| Mistura | Resultado deduzido do código |
|---|---|
| Consumidor base + fornecedor A | Compatível. Confirmação implausível sem motivo recusada. `validacao.py:799-806`. |
| Consumidor A + fornecedor B | Compatível. A chamada antiga continua válida, com a mesma recusa centralizada. `validacao.py:705-707,799-806`. |
| Consumidor B + fornecedor A | Compatível. Argumento e símbolos já existem. `acoes_disputa.py:13-31,131-157`. |
| Consumidor B + fornecedor base | **Quebra.** `TypeError` em `acoes_disputa.py:30` e `app/ponto/services/veredito_celula.py:313`. `ImportError` em `app/chamados/views.py:512` e `fio.py:829,953`. |

Durante a janela de B, um formulário novo atendido por consumidor A pode ter seu motivo ignorado e sofrer recusa segura. Um formulário antigo atendido por consumidor B também será recusado se tentar confirmar sem motivo. `app/chamados/services/acoes_disputa.py:27-31`, x_3, `app/chamados/services/validacao.py:799-806`.

### Publicação e retorno

A janela de A ainda contém workers integralmente antigos, capazes de executar o comportamento vulnerável anterior. A garantia de exigência de motivo em todos os workers começa com a substituição comprovada desses processos. `bin/deploy.sh:4-14,302-353`.

A condição entre os pousos precisa conferir efetivamente os PIDs das três cascas. O próprio deploy admite continuar quando não consegue listar os workers anteriores, e a prova de rota usa processo próprio. Uma saída geral `OK` isoladamente é insuficiente para comprovar essa condição. `bin/deploy.sh:334-353,373-397`.

No retorno, a ordem compatível é reverter B, executar o deploy e comprovar a saída dos consumidores B. Somente depois pode ser revertido A. Permanecer em A preserva a cura centralizada. Reverter A integralmente restaura a vulnerabilidade original. `bin/deploy.sh:330-353`, `app/chamados/services/validacao.py:795-806`, x_3.

## 3. Testes por metade [nao verificado]

A cópia carece de metadados Git e x_3 exclui testes. A distribuição abaixo é por dependência funcional dos testes presentes. A identidade histórica de cada hunk de teste permanece [nao verificado]. [nao verificado]

### Mi7a

Em `app/chamados/tests/test_implausivel_exige_motivo.py`:

| Linhas | Prova |
|---|---|
| 149-166 | Recusa sem motivo, espaços, limite de tamanho e aceite com trilha. |
| 167-198 | Preservação da validação plausível e do aceite de folga. |
| 412-425 | Motivo irregistrável recusa o ato e permite nova tentativa. |
| 427-467 | Trilha anterior ao plantio e aos pushes. | [nao verificado]
| 469-495 | Retirada da trilha quando o aceite é devolvido. |

Regressões diretas do escritor que precisam acompanhar A:

- `app/chamados/tests/test_service_validar_puro.py:86-94`.
- `app/chamados/tests/test_bug31_irma_orfa.py:90-94`.
- `app/chamados/tests/test_bug_par_projetado.py:334-354`.
- `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:125-126,178-179`.
- Selo de estados do escritor em `app/chamados/tests/test_porta_validacao_pergunta.py:140-165`.

**Há um ajuste intermediário obrigatório na suite.** O teste `test_implausivel_com_confirmar_valida_e_materializa` exige sucesso pela porta do detalhe. Em A, a casca antiga ignora até o motivo enviado no POST. A expectativa intermediária deve demonstrar recusa e ausência de carimbo/materialização. Em B, restaura-se o teste positivo com motivo explícito. Simplesmente postergar a alteração desse teste deixaria sua expectativa incompatível com A. `app/chamados/tests/test_validacao_implausivel.py:75-103`.

### Mi7b

Em `app/chamados/tests/test_implausivel_exige_motivo.py`:

| Linhas | Prova |
|---|---|
| 111-147 | Detalhe, fio, modal e Resolver, incluindo formulário, POST legado e aceite fundamentado. |
| 200-292 | Declaração textual no detalhe e modal, incluindo permissão. |
| 294-386 | Regularização sem falso aviso e avisos parcial e total nas duas portas. |
| 394-410 | Motivo irregistrável pela porta modal. |

Também acompanham B:

- Teste positivo da confirmação pelo detalhe. `app/chamados/tests/test_validacao_implausivel.py:75-103`.
- Prova sem banco da regularização e dos pushes, dependente da efetiva chamada de `avisar_regularizacao`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:211-263`.
- Controles de declaração plausível e idempotência. `app/chamados/tests/test_declaracao_texto.py:69-80`.
- Controles de renderização e anúncio da reabertura. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-165`, `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:104-119`.

### REDs de mistura exigidos pelos pousos

| RED de x_1 §5 | Controle vermelho | Prova exigida em A | Prova exigida em B |
|---|---|---|---|
| Assinatura, inline | Residir `validacao` base pelo GET de conferência de data, depois carregar `acoes_disputa` B. | Consumidor antigo com escritor A valida plausível e recusa implausível sem motivo. | Mesma sequência com A residente e consumidor B, incluindo aceite com motivo. |
| Assinatura, Resolver | Residir `validacao` base e carregar Resolver B. | Resolver antigo com escritor A, mesmos controles de plausibilidade e recusa. | Resolver B com escritor A residente, sem exceção de assinatura. |
| Símbolo, declaração | Residir `acoes_disputa` base pelo POST inline fora da área, depois carregar fio B. | Símbolo novo disponível e comportamento antigo do detalhe preservado, com a recusa centralizada. | Fio e detalhe B contra `acoes_disputa` A residente, com permissão e declaração implausível recusada. |
| Símbolo, regularização | Mesma residência anterior, com `acao=regularizar_disputa`. | Regularização antiga mantém seus efeitos e avisos. | Helper A resolve o import de B, com avisos corretos e sem duplicação de escrita. |

Portas e pontos exatos dos REDs:

- Residência de `validacao`: `app/chamados/urls.py:19`, `app/chamados/views.py:1343-1349`.
- Inline: `app/chamados/views_cobrar.py:154-162,226`, `app/chamados/services/acoes_disputa.py:25-31`.
- Resolver: `app/ponto/views.py:3583-3596`, `app/ponto/services/veredito_celula.py:310-316`.
- Residência de `acoes_disputa`: `app/chamados/views_cobrar.py:154-162`.
- Fio: `app/chamados/views.py:694-709`, `app/chamados/services/fio.py:829,946-954`.

**O segundo RED de regularização precisa conferir persistência e repetição do POST.** A importação incompatível ocorre depois do materializador e do registro de auditoria. A ausência de escrita duplicada após uma falha real permanece [nao verificado]. `app/chamados/services/fio.py:946-954`.

## 4. Veredito MENOS-E-MAIS

A saída de dois pousos permanece a candidata de menor custo da tabela de x_1 §3. Existe uma partição dos hunks de produção que elimina as incompatibilidades de contrato nas direções admitidas pela publicação ordenada. `app/chamados/services/validacao.py:705-707`, `app/chamados/services/acoes_disputa.py:13-16,131-157`.

O selo atual é insuficiente como prova dessa partição. Compara existência de símbolos, pula módulos com `__getattr__` e o contador posterior reconhece `ImportError`. `bin/import_tardio_contra_o_ar.py:187-202`, `bin/importerror_na_janela.sh:34-49`.

Se os REDs demonstrarem inviabilidade da divisão, a próxima candidata da tabela é a tolerância explícita do chamador, com recusa segura e resolução dos símbolos antes de escrever. Suprimir o argumento novo reintroduziria a confirmação sem motivo pelo escritor base. A viabilidade dessa alternativa permanece [nao verificado]. `app/chamados/services/validacao.py:799-806`, `app/chamados/services/fio.py:946-954`, x_3.

**Decisão: segurar o pouso.** O recorte está definido, mas faltam as suites intermediárias, o RED de cada mistura e a prova da ordem de retorno. O PRINCIPIO exige suite verde antes de cada pouso e determina que a dúvida bloqueia. `CLAUDE.md:162-175`. [nao verificado]

Execução dos REDs, resultado das suites repartidas, tempo de janela e incidência em produção [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 21:03 · sessao 61cc409e3557 · - · - · origem=Ronald (tmux)

- **B1/B2:** `alcance_celulas_geradas(hoje=..., travar=False)` retorna o estoque de células geradas futuras. Classificar pelos limites de `janela_fechamento` e calcular minutos com `minutos_previstos_do_dia`. Exposição histórica efetiva [nao verificado]. `app/ponto/services/cadastro_futuro.py:8-34`, `app/ponto/janelas.py:66-69`, `app/escala/utils.py:2395-2435`.
- **B1:** cruzar com o booleano `feriado_vira_trabalho_oferecido` retornado por `contexto_calendario`, sem reproduzir seu predicado. `app/colaboradores/services/calendario.py:293-315,879-881`.
- **B5:** `turnos_do_colab` retorna os turnos julgados, incluindo `data_turno`, `entrada.timestamp` e `aberto`. O universo de dias examináveis é D+1 até ontem. A seleção adicional está embutida no comando escritor. `app/ponto/turnos.py:43,1864-1879`, `app/ponto/management/commands/marcar_abandono_provisorio.py:41-105`.
- O dry-run do abandono efetua escritas e rollback. A sonda não deve chamá-lo. `app/ponto/management/commands/marcar_abandono_provisorio.py:34-39,104-112,121-128`.
- A cópia consultada ainda usa K6 no abandono. A implementação K10 da m9 está [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:98-101`.

As assinaturas e definições das métricas foram encaminhadas ao agente principal.

## 20/12 21:03 · sessao 178f1de1f676 · - · - · origem=Ronald (tmux)

**B3.** A cópia confirma a gravação dos documentos em uma transação anterior ao carimbo final do lote. As travas descritas pela m9 estão ausentes desse trecho. `app/holerite/motor.py:409-411` `app/holerite/management/commands/processar_lote_holerite.py:124-147`

Medir exposição pelos IDs dos titulares das publicações e dos candidatos registrados no placar (`detalhe['itens']`, `status == 'ok'`). Contabilizar separadamente titulares com documentos vinculados a lote sem `publicado_em`. A incidência de deadlock, seus dias, minutos e valores monetários fica [nao verificado]. `app/holerite/motor.py:373-376,391-395,432-433,489-508` `app/holerite/models.py:103-125,173-182`

**B4.** Chamar `dias_folga_nao_definida_sem_porta(emp, ini, fim, hoje, agora=agora)`. O retorno contém ID do colaborador e data ISO, permitindo deduplicar dia-colab e calcular a exposição sob a guarda real. `app/escala/services/cadastro_realidade.py:492-498,597-609`

A cópia ainda gera filhas identificadas pelo nome e pula a cabeça existente. A identificação `col<ID>` pertence ao anexo m9. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140` `x_2_verif_m9.md:B4`

Selecionar filhas não canceladas das cabeças marcadas, com remetente TI e destinatário DP, inclusive as feitas. Contabilizar IDs das filhas cuja identificação histórica esteja indeterminada. Atribuir colabs ou dia-colab legados pela unicidade do nome atual fica [nao verificado]. `app/pautas/models.py:60-64,72-104` `app/pautas/services.py:215-223`

A função real `minutos_previstos_do_dia` fornece jornada prevista líquida. Retorna zero também quando o trabalho do dia é indeterminado, portanto esse resultado não demonstra ausência de impacto financeiro. `app/escala/utils.py:2395-2436`

## 20/12 21:03 · sessao 503af772b840 · - · - · origem=Ronald (tmux)

A cópia possui K6 e K9, mas o módulo de K10 está ausente. A medição contratual com cadastro real permanece [nao verificado]. `app/folha/export.py:668-740` `app/docs/RELATO.md:4869`

- `q1_vigente_x_gravado(empresas=empresas)['linhas']` retorna divergências por rubrica, movimentos de porta, mudanças de datas e estado de comparabilidade. `app/folha/services/vigia_txt.py:163-197,207-271,324-353`
- `Command(stdout=io.StringIO())._medir(mes, ano, ids)` do comando `pauta_pago_x_devido_exportada` retorna diferenças entre gravado e devido, discriminadas por ID. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`
- `hash_do_gravado(colab, mes, ano)` permite conferir a preservação da competência antes e depois da sonda. `app/ponto/portas/regen_exportada.py:62-75`
- Os valores exportados representam horas centesimais ou dias. O montante em reais e a atribuição causal de divergências aos bloqueios concorrentes continuam [nao verificado]. `app/folha/export.py:34-43,224-256`

## 20/12 21:02 · sessao afd396efaa83 · - · - · origem=Ronald (tmux)

**Testes de mi7a** [nao verificado]

- `test_implausivel_exige_motivo.py:149-198,412-495` — validação direta, motivos inválidos, controles de plausibilidade e folga, trilha anterior ao plantio, falha segura e retirada da trilha na devolução.
- `test_service_validar_puro.py:86-94`, `test_bug31_irma_orfa.py:90-103`, `test_bug_par_projetado.py:334-357`, `test_e3_porta_A_reabrir_nao_planta_segunda.py:109-149,152-182` — regressões com motivo enviado diretamente ao escritor.
- Selo do vocabulário de estados, `test_porta_validacao_pergunta.py:140-165`.

**Ajuste intermediário obrigatório.** O teste positivo legado `test_validacao_implausivel.py:91-96` exige materialização de hora implausível por POST. A casca antiga ignora motivo eventualmente enviado. Em mi7a esse teste deve exigir recusa e ausência de materialização. Em mi7b volta a exigir sucesso mediante o motivo explícito de `test_validacao_implausivel.py:75-81`. A partição literal dos testes históricos está [nao verificado]. [nao verificado]

**Testes de mi7b** [nao verificado]

- `test_implausivel_exige_motivo.py:111-147,200-292,294-386,394-410` — portas, templates, declaração textual, autorização, avisos e trilha do POST.
- `test_saida_noturna_c45_sem_banco.py:211-263` — regularização pela casca com o novo símbolo e ambos os pushes. [nao verificado]
- Preservar os controles HTML existentes em `test_e4d_contrato_rota_b_deploy.py:100-165`.

**Misturas.** RED1 e RED2 devem ser reproduzidos pelos caminhos de x1, com controle antigo integral, fornecedor mi7a residente, mi7 integral e a mistura inversa. O RED1 envolve os dois consumidores (`acoes_disputa.py:25-31`, `veredito_celula.py:310-316`). O RED2 deve conferir declaração e regularização, inclusive efeitos persistidos antes do import tardio e ausência de plantio duplicado (`fio.py:827-830,946-954`). Resultados executados [nao verificado].

## 20/12 21:02 · sessao c38b9328c216 · - · - · origem=Ronald (tmux)

Partição viável por hunk, com prova estática. O intermediário deve manter as alterações comportamentais dos consumidores para mi7b.

- **mi7a.** Em `validacao.py`, vocabulário, assinatura, documentação, recusa, trilha anterior ao plantio, remoção da trilha devolvida e supressão do registro duplicado (`app/chamados/services/validacao.py:57,705-724,799-806,814-837,883-885,907-912`). Em `acoes_disputa.py`, somente as definições dos símbolos novos (`app/chamados/services/acoes_disputa.py:13-16,131-157`).
- **mi7b.** Inclusive o hunk de redação do aviso inicial (`app/chamados/services/validacao.py:114-118`), pois altera uma mensagem anterior à confirmação. A casca passa o motivo, traduz explicitamente a recusa e chama o novo aviso (`app/chamados/services/acoes_disputa.py:30,47-48,189`). As demais mudanças consumidoras seguem nesta metade (`app/chamados/services/declaracao_texto.py:747,app/chamados/services/fio.py:818-830,953-954,app/chamados/views.py:512-513,app/ponto/services/veredito_celula.py:313`).

O escritor novo aceita integralmente a assinatura antiga. A confirmação implausível antiga, que omite o motivo, retorna antes do carimbo e materialização. A casca antiga já traduz `ok=False` em aviso com a mensagem do escritor (`app/chamados/services/validacao.py:705-707,795-806,842-875,app/chamados/services/acoes_disputa.py:67-68`). O caminho plausível pula todos os novos blocos condicionados por `imp` e mantém o registro anterior (`app/chamados/services/validacao.py:795-837,883-885,907-912`, x3).

Antes da recusa, há aquisição de travas, releitura e aplicação de juízes. O registro da trava em `on_commit` é um sentinela sem efeito persistente (`app/chamados/services/validacao.py:741-798,app/chamados/services/materializacao.py:2314-2369,app/chamados/models.py:3298-3344,app/chamados/services/trava_do_colaborador.py:33-51,74-83`). A declaração textual pode já ter gravado a resposta no atomic anterior, portanto a garantia diz respeito à validação e ao plantio (`app/chamados/services/declaracao_texto.py:684-749`).

Consumidor mi7b com fornecedor mi7a é compatível, inclusive durante a reversão de mi7b. Um consumidor intermediário residente poderá ignorar o motivo transmitido pelo template novo e receber recusa segura até reciclar (`app/chamados/services/validacao.py:799-806`, x3). Consumidor mi7b com fornecedor integralmente anterior apresenta os `TypeError` e `ImportError` de x1. A reversão deve retirar primeiro mi7b, aguardar a troca dos workers e somente depois retirar mi7a. A última retirada restaura a falha original (`bin/deploy.sh:302-353`, x3). A janela do primeiro pouso ainda permite que um escritor integralmente anterior residente execute seu comportamento anterior (`bin/deploy.sh:4-14`, x3).

Execução dos REDs, troca efetiva dos PIDs e comportamento observado em produção [nao verificado].

## 20/12 21:02 · sessao da94aef3c07c · - · - · origem=Ronald (tmux)

A divisão é estaticamente viável por hunks, preservando a compatibilidade dos contratos.

- **Mi7a:** novos símbolos `acao_aplicar_declaracao_texto` e `avisar_regularizacao`, sem ativar seus consumidores (`acoes_disputa.py:13–16,131–157`). Escritor com assinatura compatível, estado adicional, exigência de motivo e trilha (`validacao.py:55–57,705–707,725,799–842,880–885,907–911`).
- **Mi7b:** transporte do motivo e tradução explícita do estado (`acoes_disputa.py:27–48`), chamada ao aviso (`acoes_disputa.py:189`), declaração sem confirmação automática (`declaracao_texto.py:747–749`), consumidores do fio (`fio.py:818–830,953–954`), detalhe (`views.py:511–513`) e Resolver (`veredito_celula.py:310–316`). Os três templates e a alteração de texto de `frase_implausivel` também pertencem a B, preservando a apresentação anterior durante A (`validacao.py:114–118`, `_pergunta_card.html:83–90`, `modal_fio.html:303–310`, `_veredito_dia.html:24–32`).

O consumidor antigo traduz corretamente a recusa nova por seu tratamento preexistente de `ok=False` (`acoes_disputa.py:59–68`). Os helpers adicionados permanecem inativos até B. A declaração antiga pode persistir pergunta e resposta antes da recusa, pois utiliza outro atomic para a validação (`declaracao_texto.py:685–745`).

Dependências transitivas:

- Declaração passa pelo escritor e consulta o fio mediante imports locais (`acoes_disputa.py:14`, `declaracao_texto.py:678,695`, `fio.py:2303–2314`).
- Aviso depende do materializador reexportado e de APIs preservadas (`models.py:5588–5591`, `materializacao.py:2495–2501`, `push_utils.py:114–118`, `fcm_utils.py:101–106`, `catalogo/query.py:34–41`).
- Validação em lote também usa import tardio de `acao_validar_pergunta`, cuja assinatura permanece compatível (`validacao.py:1197,1244–1262`).
- Detalhe, fio, modal e inline chegam à mesma ação (`views.py:517–534,701–708,988–991`, `fio.py:871–885`, `views_cobrar.py:154–162,226`).

Durante B, a combinação de template novo com consumidor A pode recusar mesmo um motivo digitado, pois o consumidor antigo ainda não o transporta. A recusa continua segura pelo escritor A (`acoes_disputa.py:27–31`, `validacao.py:799–806`). O caminho reverso com consumidores B e fornecedores anteriores a A quebra pelos quatro pontos descritos em x₂ (`acoes_disputa.py:30`, `veredito_celula.py:313`, `views.py:512`, `fio.py:829,953`). Reverter B e comprovar a saída de seus workers antes de reverter A preserva os contratos (`bin/deploy.sh:330–353`). Reverter A restaura a possibilidade original de confirmação sem motivo.

A primeira publicação mantém por algum tempo a possibilidade de execução antiga integral até o término dos workers residentes (`bin/deploy.sh:4–14,302–353`). A execução dos REDs e a comprovação dinâmica das misturas permanecem [nao verificado].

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

_5955 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
