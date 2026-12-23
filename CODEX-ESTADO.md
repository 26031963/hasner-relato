# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 08:47** · publicado em **23/12/2026 08:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 08:47 · sessao 97a08c016618 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/docs/BACKLOG.md:3003

Conteúdo para `r.md`. As contagens atuais e a execução dos dois roteiros na sombra estão [nao verificado].

## 1. Cadastro

A sonda usa o juiz do piso, a projeção da lista do DP, o juiz do desenho e a porta real de aceite da folga. Interrompe o aceite antes da gravação. `app/escala/models.py:355-359,830-835,936` · `app/relatorios/pendencias.py:138` · `app/escala/servico_jornada.py:159` · `app/chamados/services/limbo_folgas.py:66-87`

```python
import logging
import signal
from collections import Counter, defaultdict
from unittest.mock import patch

from django.db.models import Model, Q
from django.core.exceptions import ValidationError
from django.utils import timezone

from escala.models import TipoEscala, EscalaColaborador
from escala.alimentacao import q_vinculo_cobre_a_data
from escala.servico_jornada import eh_turno_partido_do_tipo
from relatorios.pendencias import _intervalos_a_conferir
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import COBRANCA
from chamados.services.limbo_folgas import aceitar_sugestao
from ponto.models import Justificativa

logging.disable(logging.CRITICAL)


class Prazo(BaseException):
    pass


class FimAntesDeGravar(BaseException):
    pass


def alarme(*args):
    raise Prazo()


tipos = {}
vinculos = defaultdict(list)
violacoes = {}
categorias = defaultdict(set)
pedidos = Counter()
solicitantes = defaultdict(set)

erros = Counter()
total = {}
respondidos = Counter()

classes = (
    "PISO", "DIA_REAL", "SO_ENVELOPE", "ESCALAR_INDETERMINADO",
    "PISO_15", "PISO_60", "PISO15_OMITIDO_INTEIRO",
    "PISO15_OMITIDO_PARCIAL", "INDENIZAVEL",
    "COPIA_CANDIDATA", "ORIGEM_CANDIDATA", "SEM_EMPRESA",
    "BASE_PARTIDA_DESENHO_CONTINUO",
    "BASE_NAO_PARTIDA_DESENHO_PARTIDO",
    "ACEITE_FOLGA_RECUSA_PISO",
    "ACEITE_FOLGA_OUTRA_RECUSA",
    "ACEITE_FOLGA_PASSA_VALIDACAO",
    "TROCA_ACEITE",
    "PEDIDO_ASSOCIADO_SEM_PROVA",
)

for classe in classes:
    categorias[classe] = set()


def col(cid):
    return f"col{cid:03d}"


def pessoas(tid):
    return sorted({cid for cid, _ in vinculos[tid]})


def erro(etapa, exc, tid=None, cid=None):
    nome = type(exc).__name__
    erros[etapa, nome] += 1
    print("ERRO", nome, "contagem=1", "etapa", etapa,
          "tipo", tid if tid is not None else "-",
          col(cid) if cid is not None else "-")


def emitir(classe, tid, *dados):
    categorias[classe].add(tid)
    print(classe, "tipo", tid,
          "vinculos", len(vinculos[tid]),
          "pessoas", ",".join(map(col, pessoas(tid))) or "-",
          *dados)


def emitir_pedido(classe, tid, cid):
    pedidos[classe] += 1
    solicitantes[classe].add(cid)
    emitir(classe, tid, "solicitante", col(cid))


def classe_da_recusa(tipo, ocorrencias):
    # models.py:676-703,713-720,758-835
    if tipo.tipo_ciclo != TipoEscala.CICLO_PERSONALIZADO:
        return "DIA_REAL"

    if any(dia is not None for dia, _, _ in ocorrencias):
        return "DIA_REAL"

    dias = list(tipo._horarios_para_validar())
    bruto = tipo._jornada_bruta_cadastro(
        tipo.hora_inicio, tipo.hora_fim
    )

    if dias and bruto not in {jornada for _, jornada, _ in dias}:
        return "SO_ENVELOPE"

    return "ESCALAR_INDETERMINADO"


def testar_aceite(chamado):
    # limbo_folgas.py:66-87; cadastro_tipo.py:143-309.
    # models.py:355-359,595-607,897-936.
    # O save real valida e encontra a sentinela no super().save().
    juiz = TipoEscala._validar_intervalo_piso_legal
    recusou_piso = False

    def observar_piso(self, *args, **kwargs):
        nonlocal recusou_piso
        try:
            return juiz(self, *args, **kwargs)
        except ValidationError:
            recusou_piso = True
            raise

    def interromper(*args, **kwargs):
        raise FimAntesDeGravar()

    with patch.object(Model, "save", interromper), \
         patch.object(TipoEscala, "_validar_intervalo_piso_legal",
                      observar_piso):
        try:
            aceitou, _ = aceitar_sugestao(chamado, None)
        except FimAntesDeGravar:
            return "ACEITE_FOLGA_PASSA_VALIDACAO"

    if aceitou:
        raise RuntimeError()

    return ("ACEITE_FOLGA_RECUSA_PISO" if recusou_piso
            else "ACEITE_FOLGA_OUTRA_RECUSA")


def medir():
    # Universo de vigência: escala/alimentacao.py:227-238.
    hoje = timezone.localdate()
    tipos.update({
        t.pk: t for t in TipoEscala.objects.order_by("pk")
    })

    for tid, cid, empresa in (
        EscalaColaborador.objects
        .filter(q_vinculo_cobre_a_data(hoje))
        .values_list("tipo_escala_id", "colaborador_id",
                     "colaborador__empresa_id")
    ):
        vinculos[tid].append((cid, empresa))

    for etapa in ("PISO", "CLASSE", "LISTA_DP", "AVISO", "COPIAS"):
        total[etapa] = len(tipos)

    # Itens 2, 4, 5 e 7.
    for tid, t in tipos.items():
        try:
            vs = list(t.violacoes_intervalo_piso_legal())
            violacoes[tid] = vs
            if vs:
                emitir("PISO", tid, vs)
                for piso in sorted({p for _, _, p in vs}):
                    emitir(f"PISO_{piso}", tid)
            respondidos["PISO"] += 1
        except Exception as exc:
            erro("PISO", exc, tid)

        if tid in violacoes:
            try:
                if violacoes[tid]:
                    emitir(classe_da_recusa(t, violacoes[tid]), tid)
                respondidos["CLASSE"] += 1
            except Exception as exc:
                erro("CLASSE", exc, tid)

            try:
                # relatorios/pendencias.py:138-148
                lista = _intervalos_a_conferir(t)
                if any(p == 15 for _, _, p in violacoes[tid]):
                    emitir(
                        "PISO15_OMITIDO_PARCIAL" if lista
                        else "PISO15_OMITIDO_INTEIRO",
                        tid
                    )
                respondidos["LISTA_DP"] += 1
            except Exception as exc:
                erro("LISTA_DP", exc, tid)

        if t.intervalo_indenizavel:
            emitir("INDENIZAVEL", tid)

        try:
            # x_3: escala/servico_jornada.py:159-164.
            partido = eh_turno_partido_do_tipo(t)
            base_partida = (
                t.tipo_base == TipoEscala.TIPO_BASE_TURNO_PARTIDO
            )
            if base_partida and not partido:
                emitir("BASE_PARTIDA_DESENHO_CONTINUO", tid)
            elif partido and not base_partida:
                emitir("BASE_NAO_PARTIDA_DESENHO_PARTIDO", tid)
            respondidos["AVISO"] += 1
        except Exception as exc:
            erro("AVISO", exc, tid)

    # Cópias candidatas: cadastro_tipo.py:391-413.
    # Empresa inferida pelo vínculo vigente; pk maior como proxy de ordem.
    empresas = {
        tid: {eid for _, eid in vinculos[tid] if eid is not None}
        for tid in tipos
    }
    campos = (
        "hora_inicio", "hora_fim",
        "hora_inicio_intervalo", "hora_fim_intervalo",
        "hora_inicio_intervalo2", "hora_fim_intervalo2",
        "noturno", "tipo_base", "tipo_ciclo",
        "folga_dia_semana", "dias_trabalho_semana",
        "minutos_jornada", "template_pai_id",
    )
    assinaturas = {
        tid: tuple(getattr(t, campo) for campo in campos)
        for tid, t in tipos.items()
    }

    for tid, t in tipos.items():
        try:
            if not empresas[tid]:
                emitir("SEM_EMPRESA", tid)
            else:
                for oid, origem in tipos.items():
                    if (
                        oid >= tid
                        or origem.tipo_base != t.tipo_base
                        or origem.intervalo_indenizavel
                        == t.intervalo_indenizavel
                        or not empresas[tid] & empresas[oid]
                    ):
                        continue

                    categorias["ORIGEM_CANDIDATA"].add(oid)
                    pedidos["PARES_COPIA"] += 1

                    emitir(
                        "COPIA_CANDIDATA", tid,
                        "origem_candidata", oid,
                        "flag_origem", int(origem.intervalo_indenizavel),
                        "flag_copia", int(t.intervalo_indenizavel),
                        "campos_copiados_iguais",
                        int(assinaturas[tid] == assinaturas[oid]),
                        "pessoas_origem",
                        ",".join(map(col, pessoas(oid))) or "-"
                    )

            respondidos["COPIAS"] += 1
        except Exception as exc:
            erro("COPIAS", exc, tid)

    por_pessoa = defaultdict(set)
    for tid, linhas in vinculos.items():
        for cid, _ in linhas:
            por_pessoa[cid].add(tid)

    # Pedidos em cobrança: chamados/catalogo/motor.py:24-29.
    # Folga fixa: limbo_folgas.py:66-87.
    # Confirmação de troca: colaboradores/services/vinculo.py:432-456.
    # Pedidos genéricos: chamados/classificador.py:39-48.
    chamados = list(
        ChamadoColaborador.objects.filter(
            Q(modulo_origem="sem_previsao_escala",
              subcategoria="folga_nao_definida")
            | Q(categoria="escala_aceite")
            | Q(categoria="Escala",
                subcategoria__in=("Folga", "Troca de turno")),
            status_local__in=COBRANCA,
        )
    )

    total["CHAMADOS"] = len(chamados)

    for ch in chamados:
        cid = ch.colaborador_id
        tid = None
        try:
            ctx = ch.contexto_json or {}

            if ch.modulo_origem == "sem_previsao_escala":
                tid = int(ctx["tipo_escala_id"])
                vs = violacoes[tid]
                sug = ctx.get("sugestao") or {}

                if vs and sug.get("classe") == "fixa" and sug.get("dias"):
                    emitir_pedido(testar_aceite(ch), tid, cid)
                elif vs:
                    pedidos["LIMBO_SEM_SUGESTAO_ACEITAVEL"] += 1

            elif ch.categoria == "escala_aceite":
                tid = int(ctx["template_id"])
                if violacoes[tid]:
                    # O SIM confirma o vínculo já alterado.
                    # chamados/services/acoes_chamado.py:129-156.
                    emitir_pedido("TROCA_ACEITE", tid, cid)

            else:
                for tid in sorted(por_pessoa[cid]):
                    if violacoes[tid]:
                        emitir_pedido("PEDIDO_ASSOCIADO_SEM_PROVA",
                                      tid, cid)

            respondidos["CHAMADOS"] += 1
        except Exception as exc:
            erro("CHAMADOS", exc, tid, cid)

    # Autorizações pendentes de folga trabalhada/troca.
    # api/views.py:1984-1985; ponto/services/justificativa.py:357-454.
    justificativas = list(
        Justificativa.objects.filter(
            status="pendente",
            tipo__in=("folga_trabalhada", "troca_turno")
        ).values_list("colaborador_id", flat=True)
    )
    total["JUSTIFICATIVAS"] = len(justificativas)

    for cid in justificativas:
        tid = None
        try:
            for tid in sorted(por_pessoa[cid]):
                if violacoes[tid]:
                    emitir_pedido("PEDIDO_ASSOCIADO_SEM_PROVA",
                                  tid, cid)
            respondidos["JUSTIFICATIVAS"] += 1
        except Exception as exc:
            erro("JUSTIFICATIVAS", exc, tid, cid)


signal.signal(signal.SIGALRM, alarme)
signal.alarm(870)

try:
    medir()
except Prazo as exc:
    erro("PRAZO", exc)
except Exception as exc:
    erro("SONDA", exc)
finally:
    signal.alarm(0)

print("RESUMO UNIVERSO tipos_lidos", len(tipos),
      "vinculos_lidos", sum(map(len, vinculos.values())),
      "pessoas_lidas", len({
          cid for linhas in vinculos.values() for cid, _ in linhas
      }))

for classe, ids in categorias.items():
    print("RESUMO", classe,
          "tipos_observados", len(ids),
          "vinculos_observados", sum(len(vinculos[t]) for t in ids),
          "pessoas_vinculadas", len({
              cid for t in ids for cid, _ in vinculos[t]
          }),
          "pedidos_associados", pedidos[classe],
          "solicitantes", len(solicitantes[classe]))

print("RESUMO PARES_COPIA", pedidos["PARES_COPIA"])
print("RESUMO LIMBO_SEM_SUGESTAO_ACEITAVEL",
      pedidos["LIMBO_SEM_SUGESTAO_ACEITAVEL"])

for etapa in ("PISO", "CLASSE", "LISTA_DP", "AVISO",
              "COPIAS", "CHAMADOS", "JUSTIFICATIVAS"):
    n = total.get(etapa)
    print("RESUMO COBERTURA", etapa,
          "universo", n if n is not None else "[nao verificado]",
          "respondidos", respondidos[etapa],
          "sem_resposta",
          n - respondidos[etapa] if n is not None
          else "[nao verificado]")

for (etapa, classe), n in sorted(erros.items()):
    print("RESUMO ERRO", classe, etapa, "contagem", n)

print("FIM")
```

**Limites da medida**

- `SO_ENVELOPE` exige recusa escalar da personalizada cuja duração inexiste nos dias cadastrados. A coincidência de durações sem identificação do dia fica em `ESCALAR_INDETERMINADO`. `app/escala/models.py:758-835`
- A cópia histórica carece de referência direta à origem e data de criação no modelo. O critério usa empresa inferida pelos vínculos vigentes e ordem de pk. Cópias sem vínculo vigente, importações, alteração posterior da flag e múltiplas origens possíveis deixam a perda efetiva [nao verificado]. `app/escala/models.py:23-239` · `app/escala/services/cadastro_tipo.py:391-413`
- `ACEITE_FOLGA_RECUSA_PISO` comprova a recusa atual. A confirmação de troca segue outra porta. Os pedidos genéricos associados têm recusa pelo piso [nao verificado]. `app/chamados/services/limbo_folgas.py:76-87` · `app/chamados/services/acoes_chamado.py:129-156`

## 2. Folha

A direção da comparação é **cadastro menos histórico**. A segunda passagem fornece ao consumidor do histórico o intervalo obtido pelo ramo cadastro do próprio juiz. A projeção diária real é interrompida na fronteira anterior à persistência, com as linhas já calculadas em memória. `app/ponto/juiz_batida.py:136-185` · `app/ponto/motor_calculo_v2.py:2129-2155` · `app/ponto/services/fechamento.py:1470-1506` · `app/ponto/services/dia_pago.py:356-383`

```python
import logging
import signal
from collections import Counter, defaultdict
from datetime import timedelta
from inspect import currentframe
from math import isfinite
from unittest.mock import patch

from django.db import transaction
from django.utils import timezone

from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto.services import fechamento as f
from ponto.services import dia_pago as dp
from ponto import juiz_batida as j
from ponto.motor_calculo_v2 import MotorBase
from folha.export import competencia_entregue

logging.disable(logging.CRITICAL)


class Prazo(BaseException):
    pass


class FimAntesDaLavratura(BaseException):
    pass


class FronteiraInesperada(BaseException):
    pass


def alarme(*args):
    raise Prazo()


agora = timezone.now()
intervalo = j.intervalo_cadastrado
minimo = MotorBase._intra_minima
forma = f._forma_da_leitura

S = {m: Counter() for m in (12, 11)}
erros = Counter()
universos = defaultdict(set)
divergentes = defaultdict(set)
afetados = defaultdict(set)
sem_resposta = defaultdict(set)
entregas = {}
divergencias = {}
ramos = defaultdict(set)
saidas = {}
mensais = {}

impacto_dia = defaultdict(Counter)
impacto_mes = defaultdict(Counter)

campos_mes = (
    "horas_trabalhadas", "horas_noturnas", "horas_extras",
    "horas_extras_50", "horas_extras_50_noturna",
    "horas_extras_100", "horas_extras_100_feriado",
    "horas_extras_100_noturna", "horas_folga_trabalhada",
    "horas_atraso", "horas_saida_antecipada", "horas_falta",
    "horas_intra_indenizada", "horas_reflexo_dsr",
    "saldo_banco_horas",
)


def col(cid):
    return f"col{cid:03d}"


def erro(m, etapa, exc, n=1, cid=None):
    classe = type(exc).__name__
    erros[m, etapa, classe] += n
    print("ERRO", classe, "contagem", n, "comp", m,
          "etapa", etapa, col(cid) if cid is not None else "-")


def numero(valor, fator=1):
    if valor is None:
        return None
    x = float(valor) * fator
    if not isfinite(x):
        raise ValueError()
    return x


def projetar_dias(L, mensal):
    # Mesmos argumentos da lavratura motor em fechamento.py:1470-1506.
    # dia_pago.py:356-383: captura anterior ao atomic/delete/bulk_create.
    novas = []

    def fronteira(*args, **kwargs):
        quadro = currentframe().f_back
        if (
            quadro.f_code is not dp.lavrar.__code__
            or "novas" not in quadro.f_locals
        ):
            raise FronteiraInesperada()

        novas.extend(quadro.f_locals["novas"])
        raise FimAntesDaLavratura()

    r = L["resultado"]

    try:
        with patch.object(transaction, "atomic", fronteira):
            dp.lavrar(
                L["colab"], L["mes"], L["ano"],
                periodos=r.periodos,
                ft_certa=L["_ft_certa"],
                ft_feriado=L["_ft_feriado"],
                ft_sem_escala=L["_ft_sem_escala"],
                orfaos_por_dia=L["_orfaos_por_dia"],
                faltas_por_dia=L["_faltas_por_dia"],
                atraso_por_dia=L["_atrasos_dia"],
                credito_por_dia=L["_creditos_dia"],
                reflexo_dsr=mensal.horas_reflexo_dsr,
                banco=mensal.saldo_banco_horas,
                abono_por_dia=L["_abono_dia"],
                previsto_por_dia=L["_prev_dia_m"],
                realizado_por_dia=L["_real_dia_m"],
                dia_da_jornada=r.dia_da_jornada,
                furos_do_motor=L["_furos_afirmaveis"],
                versao="motor",
                versao_motor=L["_carimbo_regua"],
                regua_por_dia=L["_regua_por_dia"],
                evento_origem="backfill",
            )
    except FimAntesDaLavratura:
        pass
    else:
        raise RuntimeError()

    linhas = {}

    for linha in novas:
        if linha.tipo != linha.TIPO_DIA:
            continue

        valores = {}
        for campo in dp.CAMPOS_DIA:
            # dia_pago.py:33-41; fechamento.py:1371-1378.
            if campo in (
                "minutos_previstos",
                "minutos_realizados",
                "minutos_abonados",
            ) and getattr(mensal, campo, None) is None:
                valores[campo] = None
            else:
                valores[campo] = numero(
                    getattr(linha, campo),
                    60 if campo.startswith("horas_") else 1
                )

        linhas[linha.data] = valores

    return linhas


def medir_folha(m, emp, cid, alternativo):
    alvo = {
        d: v for (mm, cc, d), v in divergencias.items()
        if mm == m and cc == cid
    }

    def vigia(te, dia=None, *, cadastro=False, pausas=()):
        valor = intervalo(te, dia, cadastro=cadastro, pausas=pausas)

        # juiz_batida.py:375,417; motor_calculo_v2.py:940,1198,2205.
        L = currentframe().f_back.f_locals
        cel = L.get("celula")
        ec = getattr(L.get("self"), "_ec", None)
        dono = (getattr(cel, "colaborador_id", None)
                or getattr(ec, "colaborador_id", None))
        d = dia or getattr(cel, "data", None)
        v = alvo.get(d)

        if v is None or dono != cid or te.pk != v[0]:
            return valor

        ramo = ("cadastro" if cadastro else
                ("historico_dia" if dia is not None
                 else "historico_sem_dia"))

        if not alternativo:
            ramos[m, cid, d].add((ramo, valor[0]))

        if not alternativo or cadastro:
            return valor

        esperado = v[3] if dia is not None else v[2]
        if valor[0] != esperado:
            ramos[m, cid, d].add(("origem_indeterminada", valor[0]))
            return valor

        return intervalo(te, d, cadastro=True, pausas=v[5])

    def troca_minimo(self, quando, bruto_

[truncado em 20000 de 33214 caracteres]

## 23/12 08:45 · sessao 594dca9a89d1 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver brief por divergencia de escopo | onde: app/ponto/services/cartorio.py:1431

O aval (a) é compatível com as leis vivas. O brief, porém, conserva caminhos pelos quais a marca pode continuar interferindo no dia e na HE, contrariando a própria regra declarada em `x_3_brief.md:14`.

## 1. Compatibilidade com cortes e leis — verde [nao verificado]

- **CORTE-LU2-06-PAGA:** “o sistema passa a trata-la como paga”. O corte exige cadastro pela tela, trilha e desfazimento. A redução preserva essas exigências. `app/docs/CORTES.md:706`.
- **GUARDA-10-B:** “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. `app/docs/PROMPTS.md:2967`.
- **L-113:** “o sistema calcula o que tem”. `app/docs/LEIS.md:160`.
- **K9:** “predicado = competencia_entregue OU holerite publicado”. A retirada da marca restabelece precisamente o predicado autorizado. `app/docs/CORTES.md:551`.
- **L-001 e L-002:** “cura vai no sitio que e a FONTE” e “testemunha le, nao recalcula”. A redução respeita ambas, desde que os consumidores consultem a autoridade correspondente à sua pergunta. `app/docs/LEIS.md:59-60`, `CLAUDE.md:11-16`.

## 2. Fidelidade do brief — vermelho

A opção escolhida diz literalmente “dia e hora extra seguem como hoje”. `app/docs/RELATO.md:14`.

Há três divergências entre o brief, o contrato anterior e os caminhos existentes na cópia.

| Item | Divergência |
|---|---|
| R2 e R3 | A K1 manda a composição de `vigia_fio` consultar K10. Na cópia, essa mesma composição é consumida pela ponta pequena, pela porta de HE e pelo cartório, que pula o rejulgamento da célula quando recebe verdadeiro. `x_4_contrato_k1.md:15`, `app/chamados/services/vigia_fio.py:853-861`, `app/ponto/services/ponta_pequena.py:58`, `app/ponto/portas/he.py:397`, `app/ponto/services/cartorio.py:1431,1677-1681`. |
| R3 — marco visual | `materializar_turnos` consome o marco `paga` como veto à materialização. A K1 prevê expressamente K10 nesse leitor. Conservar essa integração alcança uma escrita além da cobrança. `x_4_contrato_k1.md:16`, `app/ponto/management/commands/materializar_turnos.py:37-48`. |
| R3 — abandono | O leitor de competência entregue antecede a gravação da falta. Se migrado ao K10 conforme a regra original da K1, conservar o abandono preserva um veto produzido pela marca. `x_4_contrato_k1.md:11`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99-104`. |

O primeiro ponto é decisivo. Restaurar os dois consumidores de HE à chamada existente na cópia, mantendo a composição da espinha prevista na K1, ainda permite que a marca afete a HE e a célula.

**Fila:** R4 e R5 incluem correções de prosa e testes. O brief autoriza 16 arquivos diante dos quatro anunciados no aval. Isso, por si só, não constitui bloqueio funcional. `x_3_brief.md:7,20-21`, `app/docs/RELATO.md:14`.

A implementação efetiva da K1, a equivalência com o commit `9298e0799` e a eliminação dos quatro defeitos ficam [nao verificado].

## 3. Teto e vagas — verde [nao verificado]

- **Apetite:** “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. O aval autoriza expressamente uma última volta de retirada. `CLAUDE.md:277-283`, `app/docs/RELATO.md:14`.
- **CODEX-SO-CONSTROI-V2:** “construir; conferir aval; o verificador de volta”. Os papéis solicitados são permitidos. O opus final continua sujeito ao rito vigente. `app/docs/CORTES.md:1110-1116`.
- **Vagas:** “FABRICA e PRODUTO juntas, uma vaga cada”, respeitada a precedência da cadeia de instrumentos. `app/docs/PROMPTS.md:4199`, `app/docs/CORTES.md:892,1469-1470`. Disponibilidade efetiva da vaga [nao verificado].

**Limite da conferência:** somente os anexos fornecidos e o código disponível. Houve sobreposição de janelas de leitura ao recuperar saídas truncadas [nao verificado].

## 23/12 08:43 · sessao 29b726ee3be1 · - · - · origem=Ronald (tmux)

Todos os argumentos da projeção diária estão disponíveis antes da captura em `_forma_da_leitura`. `app/ponto/services/fechamento.py:1019,1046,1108,1113,1159,1182,1245,1283,1284,1339,1395`

A opção `lavrar_dias_pagos` deve permanecer `False`, pois ativa o caminho de escrita quando verdadeira. `app/ponto/services/fechamento.py:755`

A função `rubricas_do_dia` lê os campos da linha diária projetada, com horas e `minutos_extra` em minutos. `app/ponto/services/dia_pago.py:994-1021`

## 23/12 08:41 · sessao 29b726ee3be1 · - · - · origem=Ronald (tmux)

Roteiro integrado enviado em três partes. O fechamento real pode comparar os mensais e os períodos calculados pelo motor, enquanto a chamada de `rubricas_por_dia()` mede as rubricas do oráculo com os mesmos insumos da folha. `app/ponto/services/fechamento.py:1389,1525`

A atribuição do histórico sem dia ocorre no consumo de `_intra_minima()`. `app/ponto/motor_calculo_v2.py:2129,3214,3424,3681`

A comparação das rubricas finais entregues por dia, incluindo a partição da folga e o crédito de atraso, permanece [nao verificado] quando se utiliza apenas `ResultadoMes`. `app/ponto/services/fechamento.py:1242,1282`

Nenhum roteiro executado em produção. [nao verificado]

## 23/12 08:41 · sessao 6537f1070fcc · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | decisao: b | proximo: corrigir a leitura quando não houver trava do colaborador | onde: app/chamados/services/disputa_emissao.py:235

**1. Travas**

- **Batida pelo app:** nenhuma obrigatória. As transações anteriores do cartório terminam antes do reconciliador, salvo transação externa. `app/ponto/registro_batida.py:229–232` · `app/ponto/signals.py:245–254` · `app/ponto/services/cartorio.py:2507–2532`
- **Emissão:** Colaborador, adquirido antes da derivação. `app/chamados/services/disputa_emissao.py:712–779`
- **Fecho:** o reatamento disparado por `on_commit` já perdeu as travas do encerramento. `app/chamados/signals.py:383–403`
- PostgreSQL, sem isolamento explicitamente configurado. READ COMMITTED por padrão. Isolamento efetivo em produção [nao verificado]. `app/config/settings/prod.py:9–18`

**2. Entrelaçamentos**

- **Batida × emissão:** piora. A batida lê a ocupação em lote. Enquanto examina o primeiro candidato, de outro dia, a emissão pendura Q no segundo, sem dia, e confirma. A cópia ainda escolhe o segundo para P. A base já o encontraria ocupado. P e Q podem ter dias distintos, evitando colisão de identidade. A costura aceita destino sem dia e não reconfere ocupação. `app/chamados/services/disputa_emissao.py:235–247,474–487` · `app/chamados/models.py:4434–4447` · `app/chamados/juizes.py:2582–2597` · `app/chamados/services/fio.py:1270–1314`
- **Batida × batida:** podem correr juntas. A ordem concreta em que duas perguntas distintas alcançam essa mesma brecha, considerando o laço de órfãs, [nao verificado]. `app/chamados/reconciliador.py:1987–2023`
- **Batida × fecho:** piora possível. O fecho automático pode transferir uma pergunta para outro chamado vivo durante a derivação. A base consultaria novamente sua ocupação ao chegar ao candidato. A cópia conserva a leitura anterior. A duplicação pode alcançar identidades preexistentes do legado, fora da restrição parcial. `app/chamados/models.py:426–497,2996–3002,4434–4447`

A janela adicional vai da consulta do primeiro candidato compatível até o ponto em que a base consultaria o candidato posterior, incluindo os `dia_do_fato` intermediários. Duração em segundos [nao verificado]. `app/chamados/services/disputa_emissao.py:235–247`

**3. Efeito**

Duas perguntas ainda vivas podem aparecer no mesmo cartão. Fecho errado, perda de minutos ou dinheiro [nao verificado]. `app/api/views.py:1133–1155` · `app/chamados/services/materializacao.py:1473–1515,1592–1637`

**4. Decisão b**

Menor correção que preserva a leitura da base nos caminhos concorrentes: usar o lote quando o colaborador constar em `colaboradores_travados()` e manter o `exists()` original nos demais casos. Reconferir somente o escolhido deixaria passar a divergência inversa, de ocupado para livre. `app/chamados/services/trava_do_colaborador.py:55–62` · `app/chamados/services/disputa_emissao.py:235–249`

Pelo dado fornecido, a economia de 7.041 corresponde a 7.851 − 810. A consulta individual nas derivações sem trava consome parte dessa economia. O PRONTO de consultas permanece [nao verificado].

- **RED:** durante `dia_do_fato` do primeiro candidato, ocupar o segundo e exigir que seja excluído. Repetir liberando o segundo. Exercitar o teto de uma consulta com a trava existente adquirida.
- **Mutante:** tornar novamente incondicional a leitura em lote. `app/chamados/services/disputa_emissao.py:235–243`

**5. Caso faltante**

Dois chamados compatíveis do mesmo dia D. A, mais recente, livre. B, ocupado por pergunta pendente de `intervalo_saida` em outra disputa. Derivar `intervalo_saida` para D deve devolver **`(A, D)`**. `app/chamados/models.py:120` · `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:131–165`

## 23/12 08:40 · sessao 652aafc6406b · - · - · origem=Ronald (tmux)

- Emissão segura o Colaborador antes de derivar e escrever a pergunta, no mesmo `atomic`. A trava é `SELECT FOR NO KEY UPDATE`. `app/chamados/services/disputa_emissao.py:712–779`, `app/chamados/models.py:3301–3306`.
- Fecho automático também pode aumentar a ocupação de outro chamado vivo por reatamento. `app/chamados/models.py:426–447,462–497`. O fecho humano recusa perguntas vivas. `app/chamados/models.py:180–203`.
- As cascatas do cartório sob trava de Colaborador adiam lavras que exigem Empresa até depois do commit. `app/ponto/services/cartorio.py:2448–2475,2533–2537`.
- Contraexemplo proposto: primeiro candidato compatível ocupado, segundo sem dia livre, duas perguntas do mesmo motivo em dias distintos. A emissão ocupa o segundo entre a primeira e a segunda leitura da base. A cópia conserva a fotografia livre. A identidade por dia admite perguntas distintas. `app/chamados/models.py:3424–3439,3674–3685,4434–4446`. Viabilidade final depende da validação do candidato sem dia na costura, [nao verificado] neste recorte.
- Ante a concorrência comprovada, manter consultas individuais quando o Colaborador não estiver travado preserva o comportamento original. O custo agregado desse ramo não consta do dado fornecido [nao verificado].

## 23/12 08:40 · sessao 0b1ab274e755 · - · - · origem=Ronald (tmux)

- Duas perguntas pendentes do mesmo motivo em dias diferentes têm identidades distintas e podem apontar ao mesmo chamado sem dia. A restrição inclui `data_evento`, e `resolvedora_valida` admite destino sem data declarada. `app/chamados/models.py:4434–4447`, `app/chamados/juizes.py:2582–2597`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:201–211`.
- Se ambas permanecerem vivas, aparecem individualmente no mesmo cartão, por PK. O fecho e o plantio têm guardas próprias. Dano em minutos ou dinheiro [nao verificado]. `app/api/views.py:1013–1020,1133–1155`, `app/chamados/models.py:462–497`, `app/chamados/services/materializacao.py:1592–1637`.
- Teste faltante. Dois chamados compatíveis do mesmo dia D, A mais recente e livre, B ocupado por pergunta pendente de `intervalo_saida` em outra disputa. O par esperado é `(A, D)`. `app/chamados/models.py:120`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:131–165`.

## 23/12 08:39 · sessao c780f03ab5a8 · - · - · origem=Ronald (tmux)

Cadastro verificado na cópia, com roteiro e referências encaminhados ao agente principal. A origem e a data de criação de tipos copiados permanecem [nao verificado]. `app/escala/services/cadastro_tipo.py:391-413`

## 23/12 08:39 · sessao c91af789d9d2 · - · - · origem=Ronald (tmux)

- **Batida pelo app:** nenhuma trava de Empresa ou Colaborador é obrigatória na derivação. `registrar_batida` usa apenas um contexto local, e o reconciliador roda sincronamente no `post_save`. `app/api/views.py:392-394,659-673`; `app/ponto/registro_batida.py:29-38,229-232`; `app/ponto/signals.py:245-254`.
- O cartório anterior pode travar Empresa → Colaborador, mas libera ambas ao sair da transação da lavra em autocommit. Com transação externa, permanecem até seu commit. `app/ponto/services/cartorio.py:1072-1100,2442-2447,2507-2532`.
- **Fecho:** o callback de reatamento roda após o commit que encerrou o filho, portanto sem as travas desse encerramento. `app/chamados/signals.py:383-403`.
- **Isolamento:** PostgreSQL conforme configuração, sem isolamento explicitamente configurado. READ COMMITTED é o padrão esperado. Isolamento efetivo em produção [nao verificado]. `app/config/settings/prod.py:9-18`; `app/config/settings/saas.py:83-92`.

## 23/12 08:38 · sessao e7836f1f88ca · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/folha/export.py:388

### Roteiro

A geração atual utiliza o fechamento em memória, passa pela classificação e monta o TXT. Outubro ainda aplica a regra de feriado pelo vínculo do fim da janela. Novembro introduz a classificação mensal por fatia. `app/folha/views.py:203-210,254-260`; `app/folha/export.py:383-397,1192-1197`.

```python
import logging
from datetime import timedelta
from decimal import Decimal
from collections import defaultdict

from django.db import connection
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo,
    vinculo_cobre_a_data, vinculo_do_dia,
)
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes
from folha.export import (
    competencia_entregue, hash_do_txt, partes_da_linha,
    validar_layout_dominio, montar_linhas_export, classificar_export,
    eventos_do_fechamento, montar_linha_10, montar_bloco_falta,
    datas_falta, codigo_no_sistema_dominio, STATUS_NO_TXT,
    _rubricas_map,
)
from folha.services.vigia_txt import _desmontar
from folha.porta_export import estado_da_porta


def codigo_interno(codigo):
    # app/folha/export.py:843; app/colaboradores/services/cadastro.py:53
    codigo = (codigo or "").strip()
    if not codigo_dominio_e_numerico(codigo) or len(codigo) > 10:
        return None
    return codigo.zfill(10)


def perfil(linhas, codigo, mes):
    # app/folha/export.py:224-255,266-307
    # app/folha/services/vigia_txt.py:53-95
    if validar_layout_dominio(linhas):
        raise ValueError("layout")
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("registro")
        if p["reg"] == "10" and p["competencia"] != f"2026{mes:02d}":
            raise ValueError("competencia")

    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        raise ValueError("desmontagem")

    return {
        rub: (valor, tuple(sorted(datas.get((mat, rub), ()))))
        for (mat, rub), valor in valores.items()
        if mat == codigo
    }


def vinculos(c, ini, fim):
    # app/escala/alimentacao.py:165-188,213-224,281-298
    celulas = celulas_do_periodo([c.pk], ini, fim)
    escalas = escalas_do_periodo(
        c.pk, ini, fim,
        mais=[cel.escala_geradora_id for cel in celulas.values()],
    )
    cobertos = set()
    sobrepostos = []

    dia = ini
    while dia <= fim:
        candidatos = [e for e in escalas if vinculo_cobre_a_data(e, dia)]
        cobertos.update(e.pk for e in candidatos)
        if len(candidatos) > 1:
            dono = vinculo_do_dia(c.pk, dia, escalas, celulas)
            sobrepostos.append((
                dia, sorted(e.pk for e in candidatos),
                dono.pk if dono else None,
            ))
        dia += timedelta(days=1)

    for e in sorted(escalas, key=lambda e: e.pk):
        print(
            "VINCULO", e.pk, e.data_inicio, e.data_fim,
            "ativa=", e.ativa,
            "ciclo=", e.tipo_escala.tipo_ciclo,
            "cobre_janela=", e.pk in cobertos,
        )

    for dia, candidatos, dono in sobrepostos:
        print("SOBREPOSICAO", dia, candidatos, "vale=", dono)

    print("DIAS_SOBREPOSTOS", len(sobrepostos))


def potencial(mensal, codigo, mapa, incluir_faltas):
    # Leitura dos campos mensais antes da supressao do emissor.
    # app/folha/export.py:34-45,419-475,1156-1163
    empresa = mensal.colaborador.empresa
    sistema = codigo_no_sistema_dominio(empresa)
    comp = f"{mensal.ano:04d}{mensal.mes:02d}"
    linhas = []

    for evento, valor in eventos_do_fechamento(mensal):
        if not valor:
            continue
        rub = mapa.get(evento)
        if rub is None:
            raise LookupError("rubrica sem cadastro")
        linhas.append(montar_linha_10(
            codigo, comp, rub.codigo_fopag.zfill(4),
            rub.tipo, valor, sistema,
        ))

    # As datas de falta sao lidas das decisoes da janela.
    # app/folha/export.py:169-185,215-221
    if incluir_faltas:
        faltas = datas_falta(
            mensal.colaborador, empresa, mensal.mes, mensal.ano,
        )
        if faltas:
            rub = mapa["falta_diurna"]
            linhas.extend(montar_bloco_falta(
                codigo, comp, faltas, sistema,
                rub.codigo_fopag, rub.tipo,
            ))

    return perfil(linhas, codigo, mensal.mes)


def diferente(a, b):
    return {
        rub for rub in a.keys() | b.keys()
        if a.get(rub) != b.get(rub)
    }


def lista(rubricas):
    return ",".join(sorted(rubricas)) or "0"


def formato(dados, rub, tipo):
    if dados is None:
        return "[nao verificado]"
    if rub not in dados:
        return "0 (sem linha)"
    valor, datas = dados[rub]
    if tipo == "horas":
        return f"{Decimal(valor) / 100:.2f}h"
    if tipo == "dias":
        return f"{valor}d datas={','.join(datas) or '-'}"
    raise ValueError("unidade")


def rodar(mes):
    comp = f"{mes:02d}/2026"
    entregue = "[nao verificado]"

    try:
        c = Colaborador.objects.select_related("empresa").get(pk=859)
        empresa = c.empresa
        agora = timezone.now()

        # app/folha/export.py:670-708; app/folha/models.py:75-86
        reg = competencia_entregue(empresa.pk, mes, 2026, registro=True)
        entregue = "sim" if reg is not None else "nao"
        print("COMP", comp, "empresa=", empresa.pk,
              "regime=", empresa.regime_trabalhista,
              "entregue=", entregue,
              "data=", reg.gerado_em.isoformat() if reg else "-")

        ini, fim = janela_fechamento(mes, 2026, empresa)
        print("JANELA", ini, fim)
        vinculos(c, ini, fim)

        codigo = codigo_interno(c.codigo_dominio)
        codigos = Colaborador.objects.filter(
            empresa_id=empresa.pk,
        ).values_list("codigo_dominio", flat=True)

        if codigo is None or sum(
            codigo_interno(x) == codigo for x in codigos
        ) != 1:
            raise ValueError("identificacao ambigua")

        vigente = None
        if reg is not None:
            if hash_do_txt(reg.conteudo) != reg.hash_sha256:
                raise ValueError("hash")
            linhas = reg.conteudo.splitlines()
            if len(linhas) != reg.total_linhas:
                raise ValueError("quantidade de linhas")
            vigente = perfil(linhas, codigo, mes)
            print("LINHAS_COL859_ENTREGUE", bool(vigente))

        mapa = _rubricas_map(empresa)
        tipos = defaultdict(set)
        for r in mapa.values():
            tipos[r.codigo_fopag.zfill(4)].add(r.tipo)

        # app/ponto/models.py:403-432,490
        gravado = FechamentoMensal.objects.filter(
            colaborador=c, mes=mes, ano=2026,
        ).first()
        pg = None
        if gravado is None:
            print("GRAVADO ERRO DoesNotExist")
        else:
            pg = potencial(gravado, codigo, mapa, False)
            print("GRAVADO", "status=", gravado.status,
                  "falta_h=", gravado.horas_falta,
                  "dsr_h=", gravado.horas_reflexo_dsr)

        # Caminho real da geracao, incluindo o universo da empresa.
        # app/folha/views.py:179-210,254-260
        # app/folha/porta_export.py:1377-1417
        abertos = dict(FechamentoMensal.objects.filter(
            colaborador__empresa=empresa, mes=mes, ano=2026,
            status__in=STATUS_NO_TXT,
        ).values_list("colaborador_id", "turnos_abertos"))

        print("PORTA_EMPRESA",
              estado_da_porta(empresa, mes, 2026)["codigo"],
              "tem_mensais_para_gerar=", bool(abertos))

        fechs = list(recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            somente_leitura=True, retornar_objeto=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).values())

        itens = classificar_export(
            empresa, mes, 2026, fechamentos=fechs,
            abertos_gravados=abertos,
        )
        item = next(
            (i for i in itens if i["colaborador_id"] == c.pk), None,
        )
        print("CLASSIFICACAO_HOJE",
              item["status"] if item else "fora_universo",
              item["motivo"] if item else "-")

        linhas, _ = montar_linhas_export(
            empresa, mes, 2026, itens=itens, fechamentos=fechs,
        )
        hoje = perfil(linhas, codigo, mes)

        # Escritor canonico em leitura, passando por apurar_por_fatia.
        # app/ponto/services/fechamento.py:654-679,1007-1011,1389-1395
        devido = recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            colaborador_ids=[c.pk], somente_leitura=True,
            retornar_objeto=True, calcular_devido=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).get(c.pk)

        if devido is None:
            raise LookupError("sem apuracao por fatia")

        pf = potencial(devido, codigo, mapa, True)
        print("FATIA", "falta_h=", devido.horas_falta,
              "dsr_h=", devido.horas_reflexo_dsr)

        # Braco B do roteiro de 17/12, pela porta real do TXT.
        # app/folha/export.py:804-859
        linhas_b, _ = montar_linhas_export(
            empresa, mes, 2026, fechamentos=[devido],
        )
        txt_b = perfil(linhas_b, codigo, mes)

        rubricas = (
            set(vigente or {}) | set(pg or {}) |
            set(hoje) | set(pf) | set(txt_b)
        )

        rub_falta = mapa.get("falta_diurna")
        cod_falta = rub_falta.codigo_fopag.zfill(4) if rub_falta else None

        print("RUBRICA | ENTREGUE | GRAVADO | HOJE | FATIA(apurado / TXT_B)")
        for rub in sorted(rubricas):
            if len(tipos[rub]) != 1:
                raise ValueError("unidade desconhecida ou ambigua")
            tipo = next(iter(tipos[rub]))

            g = formato(pg, rub, tipo)
            if rub == cod_falta and gravado is not None:
                g = f"{gravado.horas_falta}h (datas [nao verificado])"

            print(
                rub, "|", formato(vigente, rub, tipo),
                "|", g,
                "|", formato(hoje, rub, tipo),
                "|", formato(pf, rub, tipo),
                "/", formato(txt_b, rub, tipo),
            )

        referencia = vigente if reg is not None else hoje
        print("REFERENCIA", "entregue" if reg is not None else "hoje")
        print("DIF_X_FATIA_APURADA", lista(diferente(referencia, pf)))
        print("DIF_X_TXT_B", lista(diferente(referencia, txt_b)))

        dif = diferente(referencia, pf) | diferente(referencia, txt_b)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes={lista(dif)}")

    except Exception as exc:
        classe = type(exc).__name__
        print("ERRO", classe)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes=ERRO {classe}")


# bin/sonda_leitura.sh:225-241
# Evita mensagens internas com identificacao nominal.
logging.disable(logging.CRITICAL)
try:
    if connection.schema_name != "juliani":
        raise RuntimeError("tenant")
    for mes in (10, 11):
        rodar(mes)
except Exception as exc:
    print("ERRO", type(exc).__name__)
finally:
    print("FIM")
```

### Competência paga fora do sistema

O CORTE-LU2-06-PAGA declara que **outubro de 2026 das empresas 2, 3 e 4 foi pago fora do sistema**. A pertinência de col859 depende do `empresa` impresso pela sonda. `app/docs/CORTES.md:706`.

### Qual coluna vale pela regra

A referência de cálculo é a **apuração por fatia**, aplicando o regime CLT/CCT cadastrado e o vínculo que responde por cada dia, conforme L-034, L-035 e L-110. Na sobreposição, vale a geradora da célula dentro da sua vigência. Sem geradora, aplica-se a precedência existente dos vínculos elegíveis. `app/docs/LEIS.md:84-85,138`; `app/escala/alimentacao.py:281-298`; `app/ponto/services/fechamento.py:977-1011`.

A coluna FATIA mostra também o TXT B para expor eventual diferença introduzida pelo emissor histórico. Em outubro, até esse TXT pode suprimir feriado pelo ciclo do fim da janela. A rubrica juridicamente devida no caso concreto depende dos fatos e da régua aplicável. `app/folha/export.py:388-397,419-440`; `app/ponto/tests/test_feriado_um_juiz.py:757-776`. Resultado concreto de col859 [nao verificado].

### Desfechos

| Resultado | Decisão |
|---|---|
| Sem TXT entregue | Se confirmado abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:263-271`. |
| Empresa 2, 3 ou 4, outubro | Conferir com o pagamento externo pelo DP. `app/docs/CORTES.md:706`; `app/ponto/services/fechamento.py:46-49`. |
| TXT entregue e concordante com o devido | Sem dinheiro exportado errado e abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:268-271`. |
| TXT entregue com rubrica comprovadamente indevida | A exceção monetária exige prosseguir pelo rito da entrada. Pauta DP com os valores e `!` antes de tocar o gravado exportado ou o vínculo. `CLAUDE.md:193-196,250-253`; `app/docs/LEIS.md:127,160`. |
| Erro ou comparação inconclusiva | Completar a medida da pergunta (2). `CLAUDE.md:263-269`. |

O anexo x_2 compara duas simulações. A existência de TXT vigente, a alteração efetivamente entregue, a eventual quitação incorreta e os valores de outubro e novembro permanecem [nao verificado].

Roteiro entregue em texto, conforme a restrição de somente leitura. Execução na sombra [nao verificado].

## 23/12 08:37 · sessao fb2de3d5ddd5 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: verde | proximo: rodar | onde: app/chamados/services/disputa_emissao.py:170

```python
import datetime as dt
import io
import logging
import signal
import sys
from contextlib import redirect_stdout, redirect_stderr
from itertools import zip_longest

from django.db import connection

from chamados.models import DisputaSupervisao, PerguntaDisputa
from chamados.catalogo.query import pergunta_para_motivo, texto_pergunta_com_data
from chamados.services.disputa_emissao import (
    _derivar_chamado_destino,
    _data_furo_da_grade,
    MOTIVOS_DATADOS_SET,
    MOTIVOS_DO_DIA_SEM_FECHAR,
    MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET,
)
from ponto.models import Batida
from ponto.turnos import dia_do_turno_da_batida

necessarios = MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET
motivos = sorted(
    necessarios
    | ((MOTIVOS_DATADOS_SET - necessarios) & set(MOTIVOS_DO_DIA_SEM_FECHAR))
)
vias_excluidas = (
    *PerguntaDisputa.VIAS_FORA_DO_FATO,
    PerguntaDisputa.VIA_DESLIGAMENTO,
)

saida = sys.stdout
cont = dict(derivacoes=0, com_destino=0, consultas=0, erros=0)
grupos = dict(orfas=0, vivas=0, encerradas=0)
encerradas = [0, 0]
erros_preparo = 0


class Teto(BaseException):
    pass


def alarme(*args):
    raise Teto()


def emitir(linha):
    print(linha, file=saida, flush=True)


def data_iso(valor):
    return valor.isoformat() if valor is not None else "-"


def registrar_erro(disputa, motivo, exc):
    cont["erros"] += 1
    emitir(f"ERRO p{disputa.pk} {motivo} {type(exc).__name__}")


def parse_data(valor):
    try:
        return dt.date.fromisoformat(str(valor)[:10]) if valor else None
    except Exception:
        return None


def preparar_emissao(disputa, motivo):
    # disputa_emissao.py:333-437
    if pergunta_para_motivo(motivo) is None:
        return False, None

    ctx = disputa.contexto or {}
    dia = None
    texto = texto_pergunta_com_data(motivo, ctx)
    if texto is None:
        grade = _data_furo_da_grade(disputa)
        if grade:
            temporario = dict(ctx)
            temporario[motivo] = {
                **(ctx.get(motivo) or {}),
                "data": grade,
            }
            texto = texto_pergunta_com_data(motivo, temporario)
            dia = parse_data(grade)
        if texto is None:
            return False, None

    if dia is None:
        dia = parse_data((ctx.get(motivo) or {}).get("data"))

    if dia is None:
        bid = (ctx.get("ultima_batida") or {}).get("id")
        if bid:
            batida = Batida.objects.filter(
                pk=bid, colaborador=disputa.colaborador
            ).first()
            dia = dia_do_turno_da_batida(disputa.colaborador, batida)

    # Deduplicacao anterior a chamada do ramo de intervalo.
    if motivo in MOTIVOS_DATADOS_SET and motivo not in necessarios:
        if dia is None:
            return False, None
        if PerguntaDisputa.objects.filter(
            disputa=disputa, motivo=motivo,
            data_evento=dia, conversa=False,
        ).exclude(via_resolucao__in=vias_excluidas).exists():
            return False, None

    return True, dia


def derivar(disputa, motivo, dia, grupo):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        return execute(sql, params, many, context)

    cont["derivacoes"] += 1
    grupos[grupo] += 1

    try:
        with connection.execute_wrapper(contar):
            chamado, data_devolvida = _derivar_chamado_destino(
                disputa, motivo, data_pergunta=dia
            )

        destino = chamado.pk if chamado is not None else "-"
        cont["com_destino"] += int(chamado is not None)
        emitir(
            f"DEST p{disputa.pk} {motivo} {data_iso(dia)} "
            f"-> {destino} {data_iso(data_devolvida)} "
            f"consultas={consultas}"
        )
    except (Exception, Teto) as exc:
        registrar_erro(disputa, motivo, exc)
        if isinstance(exc, Teto):
            raise
    finally:
        cont["consultas"] += consultas


def sondar_emissao(disputa, grupo):
    global erros_preparo

    for motivo in motivos:
        try:
            passa, dia = preparar_emissao(disputa, motivo)
        except (Exception, Teto) as exc:
            erros_preparo += 1
            registrar_erro(disputa, motivo, exc)
            if isinstance(exc, Teto):
                raise
            continue

        if passa:
            derivar(disputa, motivo, dia, grupo)


def rodar():
    # Limite por comando SQL, exclusivamente nesta sessao.
    with connection.cursor() as cursor:
        cursor.execute("SET statement_timeout = '20s'")

    orfas = PerguntaDisputa.objects.filter(
        chamado_destino__isnull=True,
        materializada_em__isnull=True,
    ).select_related(
        "disputa__colaborador", "disputa__chamado"
    ).order_by("pk")

    for p in orfas.iterator(chunk_size=100):
        derivar(p.disputa, p.motivo, p.data_evento, "orfas")

    disputas = DisputaSupervisao.objects.select_related(
        "colaborador", "chamado"
    ).order_by("pk")

    vivas = disputas.filter(fechada_em__isnull=True)
    for d in vivas.iterator(chunk_size=100):
        sondar_emissao(d, "vivas")

    if cont["derivacoes"] < 300:
        novembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 11, 1),
            fechada_em__date__lt=dt.date(2026, 12, 1),
        )
        dezembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 12, 1),
            fechada_em__date__lt=dt.date(2027, 1, 1),
        )
        for par in zip_longest(
            novembro.iterator(chunk_size=100),
            dezembro.iterator(chunk_size=100),
        ):
            for mes, disputa in enumerate(par):
                if disputa is not None:
                    encerradas[mes] += 1
                    sondar_emissao(disputa, "encerradas")
            if cont["derivacoes"] >= 300:
                break


logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, alarme)
signal.alarm(870)

try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        rodar()
except (Exception, Teto) as exc:
    emitir(f"INCOMPLETO {type(exc).__name__}")
finally:
    signal.alarm(0)
    emitir(
        f"UNIVERSO orfas={grupos['orfas']} "
        f"emissao_vivas={grupos['vivas']} "
        f"encerradas_11={encerradas[0]} "
        f"encerradas_12={encerradas[1]} "
        f"derivacoes_encerradas={grupos['encerradas']} "
        f"erros_preparo={erros_preparo}"
    )
    emitir(
        f"RESUMO derivacoes={cont['derivacoes']} "
        f"com_destino={cont['com_destino']} "
        f"consultas={cont['consultas']} erros={cont['erros']}"
    )
    emitir("FIM")
```

**Fundamento no código**

- Órfãs selecionadas pelos dois campos nulos solicitados. A data passada é `p.data_evento`, exatamente como no reatamento. `app/chamados/models.py:4303` e `app/chamados/reconciliador.py:2022`.
- Disputa viva significa `fechada_em IS NULL`. `app/chamados/models.py:2079`.
- Os cinco motivos possíveis da emissão são `orfao_14h`, `saida_sem_entrada`, `ancora_ausente`, `intervalo_saida` e `intervalo_volta`. O roteiro considera os cinco por disputa, aplicando as guardas anteriores às duas chamadas. `app/chamados/models.py:4617`, `app/chamados/models.py:4660` e `app/chamados/services/disputa_emissao.py:416-437`.
- A data reproduz `_data_fallback`, incluindo a consulta à grade, o contexto do motivo e o dia do turno da última batida. Usa o contexto persistido disponível na disputa. O envelope de uma futura emissão é [nao verificado]. `app/chamados/services/disputa_emissao.py:323-326` e `app/chamados/services/disputa_emissao.py:365-413`.
- A medição usa `execute_wrapper`, abrangendo exclusivamente as consultas executadas dentro do derivador real. `app/pautas/tests/test_atomicidade_contador.py:33`.
- O complemento histórico alterna novembro e dezembro, por PK, até atingir 300 derivações ou esgotar o período. Critério adotado para a sonda. Campo de encerramento em `app/chamados/models.py:1991`.

**Aceite:** comparar todas as linhas `DEST` das duas execuções, desconsiderando apenas `consultas=`, exigindo universos iguais, zero erros e ausência de `INCOMPLETO`. Equivalência, volumes efetivos e duração real [nao verificado].

Conteúdo de `r.md` entregue nesta resposta, sob a regra de leitura exclusiva.

## 23/12 08:36 · sessao ea8ba8bea74d · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: verificar concorrencia e concluir sombra/volta | onde: app/chamados/services/disputa_emissao.py:235

1. **Mesma resposta — verde com dados estáveis.** Os filtros permanecem equivalentes. Destinos nulos não entram, destinos repetidos são absorvidos pelo conjunto e o dicionário preserva a ordem de inserção. A consulta dos chamados não tem junção multiplicadora. O desempate, o aviso e o dia devolvido permanecem iguais. `app/chamados/services/disputa_emissao.py:195–266` · `app/chamados/models.py:120`

2. **Instante da leitura — verde sequencialmente.** O juiz do dia percorre caminhos de leitura. Nenhuma gravação de pergunta foi encontrada dentro da derivação. A ocupação renasce a cada chamada, e a emissão grava a primeira pergunta antes da próxima iteração. `app/chamados/juizes.py:51–174` · `app/chamados/services/disputa_emissao.py:208–243,341,479–506`

3. **Concorrência — BLOQUEIA.** A janela de desatualização cresceu para os candidatos posteriores ao primeiro compatível. A emissão principal trava o colaborador antes de derivar. Já o reatamento pela batida deriva antes da trava da costura. Os índices únicos protegem identidades de marco e episódio, sem garantir unicidade por destino e motivo pendente. A costura relê a pergunta e o estado do chamado, sem reconferir essa ocupação. `app/chamados/services/disputa_emissao.py:712–779` · `app/chamados/reconciliador.py:1987–2023,2133` · `app/chamados/services/fio.py:1262–1273,1308–1314` · `app/chamados/models.py:4434–4447`. Duplicação efetiva em produção [nao verificado].

4. **Quem mais lê — verde.** Reatamento e emissão continuam recebendo o par. Dependência externa da quantidade antiga de consultas [nao verificado]. `app/chamados/reconciliador.py:2022` · `app/chamados/services/disputa_emissao.py:442–445`

5. **Testes — fila 1.** M6 morre pelo motivo certo, pois antecipa uma exceção que a guarda evitava. P5 também falha pelo destino indevido, independentemente do dublê. O contraexemplo faltante combina dois chamados compatíveis, primeiro livre e segundo ocupado, exigindo o par exato. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69–88,110–119,213–230` · `x_5_placar.txt:8,14`

6. **Dinheiro.** O diff introduz somente leitura. A costura existente grava a pergunta e acorda células. Divergência financeira ou em competência exportada decorrente da concorrência [nao verificado]. `app/chamados/services/disputa_emissao.py:235–241` · `app/chamados/services/fio.py:1342–1354`

7. **Pouso — BLOQUEIA pelo PRONTO pendente.** RED correto, 273 testes de controle verdes e 12 mutantes mortos (`x_5_placar.txt:1–14`). Falta confirmar a volta, resolver a dúvida concorrente e comprovar na sombra resultados idênticos com pelo menos 7.041 consultas a menos [nao verificado]. `CLAUDE.md:166–177` [nao verificado]

## 23/12 08:34 · sessao dd7a3f1407a0 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: medir e fechar contrato de cadastro | onde: app/docs/BACKLOG.md:3003

A INTERVALO-PRE-ASSINALADO-CONTRATO fechou em 23/12. `app/docs/BACKLOG.md:2955`  
A identificação Git da cópia como main está [nao verificado].

### Entrada de obra

| Item | Ainda existe? | Quem sente e efeito | Saída 7b | Cruzamento |
|---|---|---|---|---|
| 1. Dia 0/00 | Sim. `app/escala/models.py:705` | Cadastro. 0/407 tipos com colisão na medida anterior. Sem dinheiro errado. `app/docs/RELATO.md:8988` | Nada agora. | Entrada da célula. |
| 2. Personalizada | Sim. `app/escala/models.py:781` | Tela/DP. Recusa jornada fictícia. Pessoas [nao verificado]. | Validação pelo horário real do dia. | Modelo hospeda juiz da célula. `app/core/juizes.py:192` |
| 3. Minutos divergentes | Sim. `app/ponto/juiz_batida.py:153-185` | Folha. Pode alterar indenização. Pessoas e valores [nao verificado]. `app/docs/RELATO.md:6829` | Caso na bateria v3 e medida. | `app/ponto/turnos.py:1583`. DIA-DA-BATIDA-JUIZ-UNICO, `app/docs/BACKLOG.md:1943`. |
| 4. Legado impede edição | Sim. `app/escala/models.py:356`, `app/chamados/services/limbo_folgas.py:76-87` | DP. Impede aceite. Dois colabs ligados a tipo irregular na medida anterior. Edições recusadas [nao verificado]. `app/docs/RELATO.md:6466,8268` | Lista ao DP e correção cadastral. | Aceite também consta na O121 F2. `app/docs/BACKLOG.md:1415` |
| 5. Lista só piso 60 | Sim. `app/relatorios/pendencias.py:138` | DP. Omissão na lista, sem escrita financeira direta. Pessoas [nao verificado]. | Lista ao DP. Escopo de 60 deliberado. `app/docs/RELATO.md:9400` | Validação existente. |
| 6. Ajuste automático | Sim. `app/escala/management/commands/ajustar_escalas_auto.py:95` | DP. Recusa interrompe lote; ajustes anteriores podem permanecer aplicados. Pessoas [nao verificado]. | Lista ao DP pelo DRY. | Derivação e regeneração da célula. `app/escala/services/escala_auto_executor.py:101-114` |
| 7. Cópia perde indenizável | Sim. `app/escala/services/cadastro_tipo.py:391-413` | Cadastro e folha. Pode alterar dinheiro futuro. Pessoas [nao verificado]. `app/docs/LEIS.md:79` | Preservar a escolha na origem. | Entrada do juiz da ata. `app/ponto/juiz_batida.py:438` |
| 8. ERROR como prova | Histórico confirmado. Erro atual [nao verificado]. `app/docs/RELATO.md:6747` | Certificação. Efeito no produto [nao verificado]. | Nada próprio. RED pela regra. `CLAUDE.md:169-176` | [nao verificado] |
| 9. Smoke de 1 s | Sim. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:78,145` | Teste. Sem efeito financeiro. | Nada. Saldo já aceito. `app/docs/BACKLOG.md:3005` | Instrumento. |
| x₂. Aviso da base | Ausente. `app/escala/services/cadastro_tipo.py:302-309` | Tela/DP. 36/242 tipos, 41 colabs nas comps 10/11. Efeito financeiro [nao verificado]. `app/docs/RELATO.md:9135` | Aviso que permite salvar. `app/docs/RELATO.md:15305` | Juiz existente `app/escala/servico_jornada.py:159`. |

### 1. Fatia escolhida — cadastro (2, 7 e x₂)

| Arquivo | Regra e RED | Mutante |
|---|---|---|
| `app/escala/models.py:758-835` | Personalizada seg. 06–10, ter. 15–19, pausa zero: aceita. Dia real acima de 6 h com pausa 59: recusa. | Restaurar piso sobre envelope fictício ou dispensar piso do HPD. |
| `app/escala/services/cadastro_tipo.py:391-413` | Cópia preserva `True` e `False`, inclusive indenizável com pausa inferior a 60. | Omitir a flag. |
| `app/escala/views_wizard.py:110-126` | Avisar divergência nos dois sentidos pelo juiz existente. Vão 120/121, concordância, noturno legítimo e legado. | Omitir aviso, inverter comparação ou recusar noturno legítimo. |

**Teto proposto:** uma fatia, duas voltas. Mão única por `models.py`. `bin/mao_unica.py:31-34`. Sem necessidade de editar os três arquivos da O121 pelo recorte acima.

### 2. Medida antes do construtor

- **Cadastro:** todos os tipos e vínculos vigentes, `TipoEscala.violacoes_intervalo_piso_legal()` e `piso_intervalo_art71()`. Contar falsas recusas da personalizada, legado e piso 15. `app/escala/models.py:6,830`, `app/escala/alimentacao.py:227`.
- **Ajustes e cópias:** `dry_da_frota()`, propostas automáticas e tipos indenizáveis vinculados. A cópia histórica não registra diretamente o original. Perda efetiva [nao verificado]. `app/escala/services/escala_auto.py:163`, `app/escala/services/cadastro_tipo.py:406`.
- **Dinheiro:** universo inteiro das comps 12 e 11, por `universo_da_competencia()`, `janela_fechamento()`, `intervalo_cadastrado()` e `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Colabs, dias, minutos por rubrica e competência. `app/ponto/services/fechamento.py:511,654`, `app/ponto/janelas.py:66`, `app/ponto/juiz_batida.py:136`. Aplicar o limite da entrada. `CLAUDE.md:262-276`.

### 3. Lei

**Nenhuma pergunta nova.** L-031 decide a flag, L-032 a autoridade do intervalo cadastrado e L-091 a geometria. A saída simples já está decidida pela MENOS-E-MAIS. `app/docs/LEIS.md:79,82,126`, `CLAUDE.md:179-183`.

## 23/12 08:33 · sessao c2d617b9da6c · - · - · origem=Ronald (tmux)

| Item | Estado e efeito | Saída e cruzamento |
|---|---|---|
| 0/00 | Existe. Aceita chaves não canônicas. Medida de 0/407 tipos com duplicidade, POST artesanal, sem dinheiro errado. `app/escala/models.py:676–711`, `app/docs/RELATO.md:8988`. | Validação na origem, dispensável como obra isolada. |
| Personalizada | Existe. Menor entrada e maior saída produzem jornada escalar fictícia e recusa indevida. Pessoas [nao verificado]. `app/escala/services/cadastro_tipo.py:63–71,208–221`, `app/escala/models.py:781–789,998–1003`. | Validação pelo HPD real. A mesma cura beneficia a lista DP (`models.py:830–835`). |
| Minutos divergentes | Existe. Uma pausa HPD cai indevidamente no escalar/duração. Pode alterar indenização. Pessoas e dinheiro exportado [nao verificado]. `app/ponto/juiz_batida.py:153–185`, `app/ponto/motor_calculo_v2.py:940–956,2155,3214–3232`. | Caso na bateria v3 e medida. Eventual fatia da DIA, que recebeu os sítios do motor (`BACKLOG.md:1943`). |
| Legado recusando edição | Existe. `full_clean` barra save, aceite devolve recusa ao DP. Dois colaboradores com tipo irregular anteriormente medidos, quantidade de edições impedidas [nao verificado]. `app/escala/models.py:356–360,934–935`, `app/chamados/services/limbo_folgas.py:76–87`, `app/docs/RELATO.md:6466,8268`. | Lista DP e correção do cadastro. O121 F2 também trata aceite de folga (`BACKLOG.md:1415`). |

**RED sugerido para personalizada:** HPD segunda 06–10, terça 15–19, duração zero deve salvar. Dia realmente superior a seis horas, pausa 59, deve recusar. Padrão regular e plantão integral conservam validação. Mutante restaura piso sobre envelope fictício. `cadastro_tipo.py:63–71,208–221`, `models.py:758–835`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:282–321`.

O aviso x2 deve permitir salvar, conforme decisão expressa em `app/docs/RELATO.md:15305`.

**Sonda:** universo completo de tipos com vínculos, competências 12 e 11 via `universo_da_competencia` e `janela_fechamento`, comparar pausas do vínculo com `intervalo_cadastrado`; derivar rubricas por `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)`. `app/ponto/services/fechamento.py:511,654–684`, `app/ponto/janelas.py:66`, `app/escala/alimentacao.py:240`.

L-032 já resolve a autoridade do cadastro e o aval registrado determina que, com dia, sejam lidas as pausas daquele dia. Nenhuma pergunta de lei necessária para esses quatro itens. `app/docs/LEIS.md:82`, `app/docs/RELATO.md:8015`.

## 23/12 08:33 · sessao 701756efc076 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: completar o DIFF do Esmeril na main de 23/12 | onde: app/ponto/services/esmeril_espelho.py:186

**1. Medida de 17/12**

| Competência | Pessoas A1/A6 | Colab-dias | Minutos |
|---|---:|---:|---|
| 10 | 0 | 0 | [nao verificado] |
| 11 | 1 | 1 | [nao verificado] |
| 12 | 0 | 0 | [nao verificado] |
| Lavra efetiva | 3 | 33 | [nao verificado] |

Fonte: `x_3_medida_da_sombra.txt:2-6`. Leitor: `assinaturas_do_colab`, A1/A6, `app/ponto/services/esmeril_espelho.py:186-225`.

Na folha, a geradora vencida atinge 44/57/20 pessoas. Há mudanças de DSR em 38/52/57 pessoas conforme o BACKLOG. O anexo apresenta `exportada None` e registra mudança de rubricas TXT em uma pessoa na comp 10. Dinheiro efetivamente exportado errado [nao verificado]. `app/docs/BACKLOG.md:1830`; `x_3_medida_da_sombra.txt:18,29,35-37`.

**2. Leitores restantes**

- Esmeril e export resolvem pelo **fim da janela**. `app/ponto/services/esmeril_espelho.py:186`; `app/folha/export.py:359`.
- Vigia resolve por **hoje**. `app/ponto/management/commands/vigiar_motor_autoridade.py:51`.
- Diff conserva `ativa=True` deliberadamente como comparador histórico. `app/ponto/management/commands/diff_espelho_alimentacao.py:95`; `app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:187-194`.
- Espelho e PDF migraram. Triagem e reconciliação consultam o dia pertinente. `app/ponto/services/espelho.py:1231`; `app/relatorios/pdf_espelho.py:243`; `app/ponto/services/triagem_batida.py:147,414-415`; `app/ponto/management/commands/reconciliar_grade.py:195`.

**3. ENTRADA-DE-OBRA**

1. **Já faz?** O escritor apura por fatia. O Esmeril ainda usa um motor para toda a janela. `app/ponto/services/fechamento.py:1007`; `app/ponto/services/esmeril_espelho.py:193-198`.
2. **Quanto?** A1/A6 abaixo de dez pessoas na medida antiga. Minutos, cobertura integral da classe e impacto atual [nao verificado].
3. **Saída existente?** Lista ao DP para A1/A6, admin para geradora vencida, O69 para DSR. Troca de vínculo entra como caso do v3. `CLAUDE.md:265-273`; `app/docs/BACKLOG.md:1830`.
4. **Dependência?** A causa A da DIA ainda altera os cálculos consumidos pelo Esmeril. Espera medida e `!`. O121 tem as fatias 2/3 e 3/3 pendentes sobre atos de cadastro. Sobreposição direta com uma cura exclusiva do Esmeril [nao verificado]. `app/docs/CORTES.md:1220,1228`; `app/docs/BACKLOG.md:1943,1414-1416`.
5. **Teto?** Obra encerrada após c6. Teto contratual disponível [nao verificado]. Nova abertura exige teto escrito. `app/docs/BACKLOG.md:1830`; `CLAUDE.md:277-280`.

**4. Decisão — medida**

Manter o encerramento enquanto se completa a pergunta (2) da entrada. `CLAUDE.md:251-271`.

Medir, somente em leitura, nas comps 10/11/12 e lavra efetiva, todo o universo do Esmeril. Comparar `assinaturas_do_colab` atual com a apuração pela porta existente `apurar_por_fatia`, contando pessoas, jornadas, datas publicadas e minutos de atraso, antecipada e HE, com diferenças positivas e negativas separadas. Estratificar por vínculo divergente, testar o filtro no universo inteiro e na competência anterior. Conferir TXT vigente contra devido e identificar casos sem resposta. `app/ponto/services/esmeril_espelho.py:186-225`; `app/ponto/services/fechamento.py:167`; `CLAUDE.md:265-271`.

Abaixo de dez pessoas e sem dinheiro exportado errado, lista ao DP e fecha. `CLAUDE.md:252-253`.

Identidade Git da cópia [nao verificado].

## 23/12 08:32 · sessao ec692ca15c48 · - · - · origem=Ronald (tmux)

| Item | Existe e efeito | Saída e dependência |
|---|---|---|
| Piso 60 na lista | Sim. DP/tela, sem escrita financeira direta. `relatorios/pendencias.py:138–168` | Lista ao DP, conforme escopo deliberado em `RELATO.md:9400`. |
| Recusa no ajuste automático | Sim. Interrompe comando manual após ajustes anteriores; atomicidade por vínculo. `ajustar_escalas_auto.py:93–100`, `escala_auto_executor.py:101–114` | Lista DRY ao DP. Derivação e regeneração de células. |
| Cópia perde flag | Sim. Pode alterar dinheiro futuro. `cadastro_tipo.py:391–413`, `models.py:107`, `LEIS.md:79–80` | Preservar flag na origem; entrada do juiz `juiz_batida.py:438`. |
| ERROR como prova | Causas específicas [nao verificado]. | RED pela regra, `CLAUDE.md:169–176`. |
| Smoke com teto de 1 s | Sim, somente teste. `test_smoke_feriado_chromium_encerramento.py:78,145` | Nada. Risco já registrado e aceito em `RELATO.md:8623–8627`. | [nao verificado]

Pessoas efetivamente atingidas pelos cinco itens [nao verificado].

A cópia pode ser corrigida na mesma porta do aviso x₂. RED preserva `True` e `False`, incluindo intervalo inferior a 60 com flag `True`. Mutante omite a flag e restaura o defeito. A decisão registrada para x₂ é **aviso sem impedir salvar** (`RELATO.md:15305`).

Nenhuma pergunta de lei demonstrada. O piso está em `models.py:6–20`, a flag em `LEIS.md:79–80`.

## 23/12 08:32 · sessao 22f747bd2f7c · - · - · origem=Ronald (tmux)

**x2 — aviso do tipo de escala:** permanece ausente. São 36 de 242 tipos em uso, ligados a 41 colaboradores (BACKLOG.md:841). A ausência do aviso incomoda o DP e a tela, com efeito financeiro dos tipos divergentes [nao verificado]. O motor ainda consulta a base no sentido inverso da divergência (motor_calculo_v2.py:4089-4150).

**Saída:** aviso simples na origem, conforme decisão explícita de RELATO.md:15305. A recusa impediria cadastro legítimo de noturno contínuo (test_jm_derivado.py:77-85). L-091 (LEIS.md:126) responde à geometria existente.

Fatia de uma volta em cadastro_tipo.py:302-309 e views_wizard.py:110-126, reaproveitando `eh_turno_partido_do_tipo` (servico_jornada.py:159-164), sem cruzar os arquivos da O121. RED nos dois sentidos da divergência, acordo sem aviso, noturno e legado salvos com aviso e base preservada. Mutantes de supressão, inversão da comparação e recusa indevida. A base personalizada sob pai vem de `tipo_base_ref` (cadastro_tipo.py:166-173). Nenhuma pergunta adicional de lei.

## 23/12 08:30 · sessao 08fc0562432b · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code roda o controle de 31 módulos, Ruff e mutantes | onde: app/core/tests/test_selo_performance.py:568

### Acertos

- **D-1:** `precedencia.py` está byte a byte igual a `8c1318dc6`. O calendário deixou de fornecer `folgas_lancadas`. (`app/ponto/precedencia.py:333`, `app/colaboradores/services/calendario.py:754`)
- **D-2:** a segunda foto mensal é lida pela autoridade do espelho, chamada uma vez por abertura, fora dos candidatos. Sua assinatura não recebe a carga. O teste exige `(2, 2)` para 1, 5 e 31 candidatos, preservando os tetos de consultas dentro dos ensaios. (`app/ponto/services/espelho.py:396`, `app/ponto/services/espelho.py:1031`, `app/ponto/services/espelho.py:1128`, `app/core/tests/test_selo_performance.py:568`)
- **D-3:** o dublê ganhou os três métodos consumidos pelo calendário. As asserções permanecem intactas. (`app/ponto/tests/test_resolver_f1a_grade.py:176`)
- **D-4:** a inserção atualiza as células existentes em caso de conflito. A asserção de 420 minutos permanece. (`app/ponto/tests/test_veredito_view.py:669`, `app/ponto/tests/test_veredito_view.py:687`)

### Verificação

- 44 testes sem banco passaram em `app/ponto/tests/test_resolver_f1a.py:62`.
- Sintaxe dos cinco arquivos alterados e `git diff --check` passaram.
- Os seis testes de apresentação encontraram `ModuleNotFoundError: django.template`. (`app/ponto/tests/test_resolver_f1a_grade.py:25`)
- Controle de 408 testes, Ruff, mutantes e abertura de col926 abaixo de 3 s: [nao verificado]. [nao verificado]

### Mutantes

As definições de M1 a M6 da entrega anterior não constam dos anexos. Aplicabilidade individual: [nao verificado].

Seguem patches independentes para os pontos alcançados pelo acerto.

**Retorno do parâmetro proibido.** RED esperado no selo de assinatura (`app/ponto/tests/test_grade_folga_juiz_sitios.py:182`).

```diff
--- a/app/ponto/precedencia.py
+++ b/app/ponto/precedencia.py
@@ -331,7 +331,7 @@
 
 
 def fatos_do_periodo(colab, data_ini, data_fim, *, feriados=None, vinculos=None, folgas_foto=None,
-                     celulas_geradoras=None, diagnosticar=False):
+                     celulas_geradoras=None, diagnosticar=False, folgas_lancadas=None):
     """A MESMA lei de `fatos_do_dia`, para a janela inteira. -> {data: fatos}
 
     `diagnosticar=True` conserva a janela para apresentacao: um dia recusado
```

**Remoção do reúso da foto mensal.** RED esperado por crescimento das leituras (`app/core/tests/test_selo_performance.py:568`).

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3418,10 +3418,8 @@
 
     def folgas_foto(self, colab):
         from escala.alimentacao import folgas_do_periodo
-        if colab.pk not in self._folgas_foto:
-            self._folgas_foto[colab.pk] = folgas_do_periodo(
-                [e.pk for e in self.vinculos_de(colab.pk)], self.ini - datetime.timedelta(days=1), self.fim)
-        return self._folgas_foto[colab.pk]
+        return folgas_do_periodo(
+            [e.pk for e in self.vinculos_de(colab.pk)], self.ini - datetime.timedelta(days=1), self.fim)
 
     def folgas_lancadas(self, colab):
         from ponto.precedencia import folgas_lancadas_do_periodo
```

**Remoção do reúso das folgas lançadas.** RED esperado pelo mesmo controle de custo constante (`app/core/tests/test_selo_performance.py:568`).

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3425,9 +3425,7 @@
 
     def folgas_lancadas(self, colab):
         from ponto.precedencia import folgas_lancadas_do_periodo
-        if colab.pk not in self._folgas_lancadas:
-            self._folgas_lancadas[colab.pk] = folgas_lancadas_do_periodo(colab, self.ini, self.fim)
-        return self._folgas_lancadas[colab.pk]
+        return folgas_lancadas_do_periodo(colab, self.ini, self.fim)
 
     def cobertura_folha(self, colab):
         if colab.pk not in self._ausencias_folha:
```

**Retorno da consulta da reserva intermitente por candidato.** RED esperado pela consulta de `CelulaDia` (`app/ponto/tests/test_veredito_view.py:688`).

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1632,9 +1632,7 @@
         _inicio_reserva = min(_pre_ini, _d_min_locs) - datetime.timedelta(days=1)
         _pad_reserva, _ = _janela_com_pad(_inicio_reserva, ref)
         _fim_reserva = _pad_ini - datetime.timedelta(days=1)
-        _cels_gr.update(celulas_do_periodo([colab.id], _pad_reserva, _fim_reserva)
-                        if not getattr(carga, '_ensaio', False)
-                        else carga.celulas_de(colab.id, _pad_reserva, _fim_reserva))
+        _cels_gr.update(celulas_do_periodo([colab.id], _pad_reserva, _fim_reserva))
 
     _turnos_pre = {}
     for _t_pre in _parear({_dk: _c for (_cc, _dk), _c in _cels_gr.items()}, inicio=_inicio_reserva,
```

Motivo efetivo dos REDs e morte dos mutantes: [nao verificado].

LEI-AKITA: origem=app/colaboradores/services/calendario.py:733, testemunha=app/ponto/turnos.py:3419, RED=app/core/tests/test_selo_performance.py:495, juizes novos=0, padrao=Identity Map.

## 23/12 08:29 · sessao 315752cdcff8 · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/escala/utils.py:480

```python
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import datetime, time, timedelta
from types import SimpleNamespace
from unittest.mock import patch
import signal

from django.db import transaction  # app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:16
from django.utils import timezone  # app/ponto/turnos.py:39

from escala.alimentacao import vinculo_do_dia  # app/escala/alimentacao.py:240
from escala.utils import (
    _papeis_do_turno,                 # app/escala/utils.py:450
    montar_grade_prevista_periodo,   # app/escala/utils.py:2278
)
from folha.export import (
    competencia_entregue,           # app/folha/export.py:670
    grade_do_fechamento,            # app/folha/export.py:329
)
from ponto import turnos as pt
from ponto.janelas import janela_fechamento  # app/ponto/janelas.py:66
from ponto.models import DiaPago             # app/ponto/models.py:286
from ponto.services.dia_pago import por_dia_da_grade  # app/ponto/services/dia_pago.py:386
from ponto.services.fechamento import universo_da_competencia  # app/ponto/services/fechamento.py:511

COMPS = [(m, 2026) for m in range(8, 13)] + [(1, 2027)]
EMPRESAS = (1, 2, 3, 4)
LOTE = 80
UM_DIA = timedelta(days=1)
AGORA = timezone.now()

contas = {comp: Counter() for comp in COMPS}
erros = Counter()
realizado_original = pt.realizado_do_dia       # app/ponto/turnos.py:757
intervalos_original = pt.intervalos_do_turno   # app/ponto/turnos.py:485


class PrazoSonda(BaseException):
    pass


class SemObservacaoDoJuiz(Exception):
    pass


class ConvocacaoIndeterminada(Exception):
    pass


def prazo(signum, frame):
    raise PrazoSonda()


def comp_txt(comp):
    return f"{comp[0]:02d}/{comp[1]}"


def numero(valor):
    return "NA" if valor is None else f"{valor:g}"


def erro(comp, empresa, cid, etapa, exc):
    tipo = type(exc).__name__
    erros[etapa, tipo] += 1
    contas[comp]["erros"] += 1
    print("ERRO", comp_txt(comp), empresa,
          f"col{cid:03d}" if cid is not None else "-",
          etapa, tipo, flush=True)


@contextmanager
def leitura():
    # Defesa adicional ao role leitor do envelope.
    # bin/sonda_leitura.sh:10-16
    # app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:205-229
    with transaction.atomic():
        try:
            yield
        finally:
            transaction.set_rollback(True)


def pares(turno):
    # Leitores complementares das marcas do mesmo juiz.
    # app/ponto/turnos.py:485-549
    return set(intervalos_original(turno)) | set(pt.pausas_abaixo_do_piso(turno))


def conflitos(conjunto):
    return {
        (s, e) for s, e in conjunto
        if any(s < a < e < z or a < s < z < e
               for a, z in conjunto)
    }


def aninhados(conjunto):
    # LEI-PAR-ANINHADO: a externa absorve a interna.
    # Preserva os conflitos segundo app/docs/PROMPTS.md:2003.
    cruzados = conflitos(conjunto)
    return {
        (s, e) for s, e in conjunto - cruzados
        if any(a <= s < e <= z and (a, z) != (s, e)
               for a, z in conjunto - cruzados)
    }


def intervalos_regra(turno):
    # O somatorio real desconta cada intervalo devolvido pelo leitor.
    # Absorcao somente na avaliacao da regra, em memoria.
    # app/ponto/turnos.py:739-742; app/docs/PROMPTS.md:2003
    return [p for p in intervalos_original(turno)
            if p not in aninhados(pares(turno))]


def par_txt(turnos):
    conjunto = {p for turno in turnos for p in pares(turno)}
    return ",".join(
        f"{timezone.localtime(s).isoformat()}>{timezone.localtime(e).isoformat()}"
        for s, e in sorted(conjunto)
    ) or "-"


def peneira(turno, obs):
    # Reproduz o criterio de x_3 sobre o consumidor REAL.
    # app/escala/utils.py:450-487
    locais = sorted(
        (timezone.localtime(b.timestamp), b.tipo)
        for b in turno.batidas
    )
    pos = {instante: i for i, (instante, _) in enumerate(locais)}

    internos = {
        (s, e) for s, e in pares(turno)
        if s in pos and e in pos
        and 0 < pos[s] < pos[e] < len(locais) - 1
    }
    if not internos:
        return False

    cruzados = conflitos(internos)
    obs["pares_conflitantes"] += len(cruzados)
    internos -= cruzados

    papeis = _papeis_do_turno(turno, locais, [False] * len(locais))
    if papeis is None:
        obs["turnos_sem_papeis"] += 1
        return False

    publicados = defaultdict(dict) [nao verificado]
    for indice, papel in papeis:
        if isinstance(papel, tuple) and papel[0] == "par":
            publicados[papel[1]][papel[2]] = locais[indice][0] [nao verificado]

    pares_publicados = {
        (p["S"], p["E"]) for p in publicados.values() [nao verificado]
        if "S" in p and "E" in p
    }

    filtro = {(s, e) for s, e in internos if pos[e] - pos[s] > 1}
    omitidos = internos - pares_publicados
    obs["fp"] += len(filtro - omitidos)
    obs["fn"] += len(omitidos - filtro)
    obs["pares_omitidos"] += len(filtro & omitidos)
    return bool(filtro & omitidos)


def minuto_folha(linha):
    # Exatamente a derivacao do realizado que alimenta FechamentoMensal
    # e DiaPago, incluindo teto diario e SUPRIME.
    # app/ponto/services/fechamento.py:1338-1342
    # app/ponto/services/dia_pago.py:386-421
    if linha is None or linha.get("tipo_dia") in (
        "sem_celula", "indefinido"
    ):
        return None

    _, _, real = por_dia_da_grade({"dias": [linha]})
    return real.get(linha["data"], 0)


def montar_hoje(colab, ini, fim, dias_achados):
    observacoes = {}

    def observar(colaborador, data, *args, **kwargs):
        # Observador da chamada REAL posterior a realimentacao da ata.
        # Os parametros de janela, intervalo livre e previsto sao os
        # mesmos que a grade passou ao juiz. [nao verificado]
        # app/escala/utils.py:2059-2078,2233-2246
        resultado = realizado_original(colaborador, data, *args, **kwargs)
        if data in dias_achados:
            observacoes[data] = (
                dict(kwargs),
                [t for t in kwargs["turnos"] if t.data_turno == data],
            )
        return resultado

    # Mesmo envelope do julgamento do cartorio. Chamamos somente
    # o montador em memoria, uma vez por pessoa e competencia.
    # app/ponto/services/cartorio.py:1378-1396
    inicio = timezone.make_aware(datetime.combine(ini - UM_DIA, time.min))
    limite = timezone.make_aware(
        datetime.combine(fim + timedelta(days=3), time.min)
    )
    batidas = list(pt.batidas_apuraveis(
        colab, inicio, limite - timedelta(microseconds=1)
    ))  # app/ponto/turnos.py:2997

    ref = fim + UM_DIA
    with patch.object(pt, "realizado_do_dia", observar):
        grade = montar_grade_prevista_periodo(
            colab, batidas, dias=(fim - ini).days + 2,
            ref=ref, agora=AGORA,
        )

    # O montador devolve dias em ordem decrescente, sem chave data.
    # app/escala/utils.py:1949-1990; app/ponto/services/cartorio.py:1404-1406
    linhas = {
        ref - timedelta(days=i): dict(linha, data=ref - timedelta(days=i))
        for i, linha in enumerate(grade["dias"])
        if ini <= ref - timedelta(days=i) <= fim
    }
    return linhas, observacoes


def regra_do_dia(colab, dia, turnos_dia, observacao, linha, carga):
    argumentos, turnos_ata = observacao

    # Conserva os turnos JA julgados na primeira passagem do censo.
    # Assim realizado_do_dia nao consulta novamente a ata para parear.
    # app/ponto/turnos.py:757-779
    argumentos = dict(argumentos, turnos=turnos_dia)
    with patch.object(pt, "intervalos_do_turno", intervalos_regra):
        regra = realizado_original(colab, dia, **argumentos)

    bruto_regra = regra.minutos
    bruto_hoje = linha["minutos_realizados"]
    if bruto_regra is None:
        return None, bruto_hoje, None

    referencia = dict(linha, minutos_realizados=bruto_regra)

    # No intermitente convocado, o previsto deriva do realizado.
    # Conservar um previsto produzido pelo minuto errado mascararia
    # o efeito da omissao. app/escala/utils.py:2250-2258
    esc = vinculo_do_dia(
        colab.pk, dia, carga.vinculos_de(colab.pk),
        celulas=carga.celulas_de(colab.pk, dia, dia),
    )
    if (esc and esc.tipo_escala
            and esc.tipo_escala.tipo_ciclo == "intermitente"):
        if linha["tipo_dia"] == "trabalho":
            referencia["minutos_previstos"] = bruto_regra
        elif linha["tipo_dia"] == "ausencia":
            if bruto_hoje > 0 and linha["minutos_previstos"] == bruto_hoje:
                referencia["minutos_previstos"] = bruto_regra
            elif bruto_regra != bruto_hoje:
                raise ConvocacaoIndeterminada()

    return bruto_regra, bruto_hoje, minuto_folha(referencia)


def medir_pessoa(comp, empresa, exportada, colab, ini, fim, achados, carga):
    obs = contas[comp]
    cid = colab.pk
    mes, ano = comp
    gravados = {}
    vigentes = {}
    linhas = {}
    observacoes = {}

    try:
        with leitura():
            # Campo diario gravado em MINUTOS, somente versao motor.
            # app/ponto/models.py:316-329,345-356,391-392
            gravados = dict(DiaPago.objects.filter(
                colaborador_id=cid, mes=mes, ano=ano,
                tipo=DiaPago.TIPO_DIA, versao="motor",
                data__in=list(achados),
            ).values_list("data", "minutos_realizados"))
    except Exception as exc:
        erro(comp, empresa, cid, "gravado", exc)

    try:
        with leitura():
            linhas, observacoes = montar_hoje(colab, ini, fim, achados)
            obs["apuracoes"] += 1
    except Exception as exc:
        erro(comp, empresa, cid, "apuracao", exc)

    try:
        with leitura():
            # Leitura adicional do insumo que a folha tem HOJE no banco.
            # Nao remonta a grade nem chama motor.
            # app/folha/export.py:329-338
            # app/escala/services/leitor_celula.py:494-559
            g = grade_do_fechamento(SimpleNamespace(
                colaborador=colab, mes=mes, ano=ano
            ))
            vigentes = {linha["data"]: linha for linha in g["dias"]}
    except Exception as exc:
        erro(comp, empresa, cid, "ata_vigente", exc)

    for dia, turnos_dia in sorted(achados.items()):
        min_regra = min_hoje = min_vigente = None
        par_juiz = par_ata = "NA"
        n_aninhado = None
        min_gravado = gravados.get(dia)

        try:
            with leitura():
                par_juiz = par_txt(turnos_dia)
                n_aninhado = sum(len(aninhados(pares(t))) for t in turnos_dia)
                obs["aninhados"] += n_aninhado

                if dia not in observacoes or dia not in linhas:
                    raise SemObservacaoDoJuiz()

                par_ata = par_txt(observacoes[dia][1])
                min_hoje = minuto_folha(linhas[dia])

                bruto_regra, bruto_hoje, min_regra = regra_do_dia(
                    colab, dia, turnos_dia, observacoes[dia],
                    linhas[dia], carga,
                )
                if bruto_regra is not None:
                    delta_bruto = bruto_hoje - bruto_regra
                    obs["bruto_div_dias"] += int(delta_bruto != 0)
                    obs["bruto_dif_min"] += delta_bruto
                    obs["bruto_abs_min"] += abs(delta_bruto)

                min_vigente = minuto_folha(vigentes.get(dia))

        except Exception as exc:
            erro(comp, empresa, cid, "dia", exc)

        dif = None
        if min_regra is not None and min_hoje is not None:
            dif = min_hoje - min_regra
            obs["comparados"] += 1
            obs["div_dias"] += int(dif != 0)
            obs["dif_min"] += dif
            obs["abs_min"] += abs(dif)

        if min_gravado is None:
            obs["sem_gravado"] += 1

        if min_regra is not None and min_vigente is not None:
            delta = min_vigente - min_regra
            obs["vigente_comparados"] += 1
            obs["vigente_div_dias"] += int(delta != 0)
            obs["vigente_dif_min"] += delta

        if exportada is True:
            obs["exportados_dias"] += 1
            if min_regra is None or min_gravado is None:
                obs["exportados_inconclusivos"] += 1
            else:
                delta = min_gravado - min_regra
                obs["exportados_comparados"] += 1
                obs["exportados_gravado_div"] += int(delta != 0)
                obs["exportados_gravado_dif_min"] += delta
                obs["exportados_gravado_abs_min"] += abs(delta)

        print(
            "DIA", comp_txt(comp),
            "NA" if exportada is None else int(exportada),
            empresa, f"col{cid:03d}", dia.isoformat(),
            par_juiz, par_ata, numero(n_aninhado),
            numero(min_regra), numero(min_hoje),
            numero(min_gravado), numero(dif),
            flush=True,
        )
        obs["emitidos"] += 1


def medir_empresa(empresa):
    contextos = {}
    pessoas = {}

    for comp in COMPS:
        mes, ano = comp
        try:
            with leitura():
                # Mesmo universo e corte da competencia que o escritor usa.
                # app/ponto/services/fechamento.py:511-572
                # app/ponto/janelas.py:66-69
                ini, fim = janela_fechamento(mes, ano, empresa)
                colabs = list(
                    universo_da_competencia(mes, ano, empresa)
                    .select_related("empresa").order_by("pk")
                )
            ids = {c.pk for c in colabs}
            for colab in colabs:
                pessoas[colab.pk] = colab
            contas[comp]["universo"] += len(ids)
            contas[comp]["empresas_lidas"] += 1
        except Exception as exc:
            erro(comp, empresa, None, "universo", exc)
            continue

        try:
            with leitura():
                # Juiz de existencia de TXT vigente entregue.
                # app/folha/export.py:670-708
                exportada = competencia_entregue(empresa, mes, ano)
        except Exception as exc:
            erro(comp, empresa, None, "exportada", exc)
            exportada = None

        contextos[comp] = (ini, fim, ids, exportada)

    if not contextos or not pessoas:
        return

    # A carga julga o historico e depois recorta pela data_turno.
    # Usar um envelope para as seis competencias evita repetir
    # seis vezes a leitura da vida das mesmas pessoas.
    # app/ponto/turnos.py:3154-3247,3318-3387
    primeira = min(ctx[0] for ctx in contextos.values())
    ultima = max(ctx[1] for ctx in contextos.values())
    cids = sorted(pessoas)

    for offset in range(0, len(cids), LOTE):
        lote = cids[offset:offset + LOTE]
        try:
            with leitura():
                carga = pt.CargaDaJanela(
                    [pessoas[cid] for cid in lote], primeira, ultima
                )  # app/ponto/turnos.py:3318
                turnos_lote = {
                    cid: carga.turnos(cid) for cid in lote
                }  # app/ponto/turnos.py:3384
        except Exception as exc:
            for comp, (_, _, ids, _) in contextos.items():
                faltaram = len(ids.intersection(lote))
                if faltaram:
                    contas[comp]["universo_sem_varrer"] += faltaram
                    erro(comp, empresa, None, "carga_lote", exc)
            continue

        for cid in lote:
            por_dia = defaultdict(list)
            for turno in turnos_lote[cid]:
                por_dia[turno.data_turno].append(turno)

            for comp, (ini, fim, ids, exportada) in contextos.items():
                if cid not in ids:
                    continue

                obs = contas[comp]
                achados = {}
                for dia, turnos_dia in por_dia.items():
                    if not ini <= dia <= fim:
                        continue

                    for turno in turnos_dia:
                        try:
                            if peneira(turno, obs):
                                achados[dia] = turnos_dia
                        except Exception as exc:
                            erro(comp, empresa, cid, "peneira", exc)
                            obs["turnos_erro"] += 1

                obs["varridos"] += 1
                if achados:
                    obs["colabs"] += 1
                    obs["dias"] += len(achados)
                    medir_pessoa(
                        comp, empresa, exportada, pessoas[cid],
                        ini, fim, achados, carga,
                    )


def main():
    # Limite de seguranca de 19 minutos. Tempo integral da VM
    # e comportamento do temporizador sob I/O [nao verificado].
    anterior = signal.signal(signal.SIGALRM, prazo)
    signal.alarm(19 * 60)

    try:
        for empresa in EMPRESAS:
            medir_empresa(empresa)
    except PrazoSonda as exc:
        erros["prazo", type(exc).__name__] += 1
        print("ERRO", "PRAZO", type(exc).__name__, flush=True)
    except Exception as exc:
        erros["geral", type(exc).__name__] += 1
        print("ERRO", "GERAL", type(exc).__name__, flush=True)
    finally:
        signal.alarm(0)
        signal.signal(signal.SIGALRM, anterior)

        campos = (
            "empresas_lidas", "universo", "varridos",
            "universo_sem_varrer", "colabs", "dias", "emitidos",
            "pares_omitidos", "pares_conflitantes", "aninhados",
            "turnos_sem_papeis", "turnos_erro", "fp", "fn",
            "apuracoes", "comparados", "div_dias", "dif_min", "abs_min",
            "bruto_div_dias", "bruto_dif_min", "bruto_abs_min",
            "vigente_comparados", "vigente_div_dias", "vigente_dif_min",
            "sem_gravado", "exportados_dias", "exportados_comparados",
            "exportados_inconclusivos", "exportados_gravado_div",
            "exportados_gravado_dif_min", "exportados_gravado_abs_min",
            "erros",
        )
        for comp in COMPS:
            obs = contas[comp]
            print("COMP", comp_txt(comp),
                  *(f"{k}={numero(obs[k])}" for k in campos),
                  flush=True)

        for (etapa, tipo), quantidade in sorted(erros.items()):
            print("EXCECAO", etapa, tipo, quantidade, flush=True)

        completo = not erros and all(
            o["empresas_lidas"] == len(EMPRESAS)
            and o["varridos"] == o["universo"]
            and o["emitidos"] == o["dias"]
            and o["comparados"] == o["dias"]
            for o in contas.values()
        )
        print("ESTADO", "COMPLETO" if completo else "PARCIAL", flush=True)
        print("FIM", flush=True)


# O envelope executa o texto pelo shell Django.
# bin/sonda_leitura.sh:239-240
main()
```

- `par_juiz` vem da primeira passagem de x_3. `par_ata` vem do juiz após a realimentação da ata montada em memória. `app/escala/utils.py:2059-2078`
- `min_regra` e `min_hoje` recebem o mesmo tratamento de minutos exigíveis da folha. `dif` negativo significa perda de minutos. `app/ponto/services/dia_pago.py:386-421`
- `bruto_*` mede também a divergência anterior ao teto diário. `vigente_*` confronta a regra com a ata atualmente disponível à folha. `app/folha/export.py:329-338`
- `exportados_gravado_div` conta divergências encontradas no DiaPago das competências entregues. `NA` indica medida indisponível. `app/ponto/models.py:356`
- A regra conserva o julgamento inicial alimentado pela ata existente, sem repetir seu pareamento. Defeitos anteriores a essa primeira passagem ficam fora da medida. `app/ponto/turnos.py:1908-1910`
- Rubricas, valores monetários e conteúdo histórico do TXT efetivamente entregue ficam [nao verificado].
- Execução, duração integral e resultados da sonda na sombra [nao verificado].

## 23/12 08:25 · sessao 707590ba2eab · - · - · origem=Ronald (tmux)

A porta correta do campo `minutos_realizados` da folha é `grade_do_fechamento` seguida de `por_dia_da_grade`. O fechamento soma esse mapa e o entrega à lavra do DiaPago. `app/folha/export.py:329-338`, `app/ponto/services/fechamento.py:1310-1342,1482`.

```python
from types import SimpleNamespace
from folha.export import grade_do_fechamento
from ponto.services.dia_pago import por_dia_da_grade

grade = grade_do_fechamento(
    SimpleNamespace(colaborador=colab, mes=mes, ano=ano)
)
_, previstos, realizados = por_dia_da_grade(grade)
min_hoje = realizados.get(dia)
```

Para medir o cenário de novo julgamento pelo código atual, a porta pura utilizada pelo cartório é:

```python
from datetime import datetime, time, timedelta
from django.utils import timezone
from escala.utils import montar_grade_prevista_periodo
from ponto.turnos import batidas_apuraveis

lo = timezone.make_aware(datetime.combine(ini - timedelta(days=1), time.min))
hi = timezone.make_aware(datetime.combine(fim + timedelta(days=3), time.min))
bs = list(batidas_apuraveis(colab, lo, hi - timedelta(microseconds=1)))
ref = fim + timedelta(days=1)
g = montar_grade_prevista_periodo(
    colab, bs, dias=(fim - ini).days + 2, ref=ref, agora=agora
)
g["dias"] = [
    dict(d, data=ref - timedelta(days=i))
    for i, d in enumerate(g["dias"])
    if ini <= ref - timedelta(days=i) <= fim
]
_, _, realizado_reapurado = por_dia_da_grade(g)
```

Essa montagem reproduz a entrada do cartório, sem chamar a lavra. `app/ponto/services/cartorio.py:1376-1397`, `app/escala/utils.py:1949-1986,2230-2246,2278`.

O teto do previsto é aplicado por `por_dia_da_grade`. Convém reaplicar essa função à grade em memória com os minutos da regra. O campo `DiaPago.minutos_realizados` é desse mesmo mapa, enquanto `resultado.periodos[].minutos_trabalhados` responde à conta do motor. `app/ponto/services/dia_pago.py:305-310,386-421`, `app/ponto/motor_calculo_v2.py:213,324-329`.

O marcador de exportação usa `competencia_entregue(empresa_id, mes, ano)`. `app/folha/export.py:670-705`.

_6755 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
