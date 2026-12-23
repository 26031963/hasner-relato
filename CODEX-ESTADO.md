# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 08:30** · publicado em **23/12/2026 08:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 23/12 08:25 · sessao bffa26ecd784 · - · - · origem=Ronald (tmux)

- `realizado_do_dia(colab, dia, turnos=turnos_da_carga).minutos` usa o julgamento já obtido pelo censo, sem novo pareamento. `app/ponto/turnos.py:757-779`.
- Para aninhados, absorver os intervalos internos numa avaliação em memória, conforme `app/docs/PROMPTS.md:2003`. O somatório atual admite desconto duplicado. `app/ponto/turnos.py:735-742`.
- A grade monta uma ata em memória, reaplica o juiz e calcula o realizado. `app/escala/utils.py:2059-2078`, `app/escala/utils.py:2233-2246`.
- A folha lê a ata lavrada e aplica o limite diário pelo previsto. Portanto, usar `por_dia_da_grade` para obter minutos comparáveis ao DiaPago. `app/folha/export.py:329-339`, `app/ponto/services/fechamento.py:1339-1342`, `app/ponto/services/dia_pago.py:386-420`.
- O montador real pode ser chamado diretamente, uma vez por pessoa afetada, reproduzindo o envelope do cartório. `app/ponto/services/cartorio.py:1374-1396`.

Tempo de execução e resultados em produção [nao verificado].

## 23/12 08:24 · sessao f97da43f9755 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes, volta e sombra | onde: app/chamados/services/disputa_emissao.py:235

## Entrega

- Leitura única dos destinos ocupados, iniciada no primeiro candidato compatível. O conjunto é local à derivação. `app/chamados/services/disputa_emissao.py:202–241`
- Chamados carregados por PK, preservando a ordem de leitura e reutilizando as chaves na consulta de ocupação. `app/chamados/services/disputa_emissao.py:202–209`
- Ordem motivo → ocupação → dia → desempate preservada. `app/chamados/services/disputa_emissao.py:219–249`
- RED escrito antes da alteração do derivador. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69`

**LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:235, testemunha=app/chamados/juizes.py:90 e :2443, RED=app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69, quem-mais-le=app/chamados/reconciliador.py:2022 e app/chamados/services/disputa_emissao.py:442 e :444, juizes novos=0, padrao=Identity Map**

## RED de volume

O teste semeia oito chamados vivos em oito dias distintos e exige o par exato do quarto chamado, acompanhado de no máximo uma consulta de ocupação. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69–88`

A identificação do SQL usa a tabela obtida de `PerguntaDisputa._meta.db_table` e a presença dos campos `chamado_destino_id`, `motivo` e `materializada_em` no `WHERE`. A contagem independe da posição da consulta. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:61–67`

O caso de categoria incompatível exige zero consultas de ocupação. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:110–119`

## Paridade

| Caso | Selo |
|---|---|
| Ocupado por pergunta de outra disputa | `test_selo_mapa_motivos_do_dia.py:157` |
| Dois motivos pendurados e terceiro livre | `test_selo_mapa_motivos_do_dia.py:141` |
| Pergunta materializada | `test_selo_mapa_motivos_do_dia.py:167` |
| Terminal, outro colaborador e disputa_supervisao | `test_selo_mapa_motivos_do_dia.py:180` |
| Categoria incompatível | `test_selo_mapa_motivos_do_dia.py:110` |
| Dois candidatos do mesmo dia | `test_selo_desempate_destino.py:97,109` |
| Candidato único sem dia | `test_selo_mapa_motivos_do_dia.py:201` |
| Data da pergunta diferente do contexto | `test_selo_derivacao_pela_data_da_pergunta.py:80` |
| Ocupado ou incompatível com juiz de dia que levanta exceção | `test_selo_mapa_motivos_do_dia.py:213` |

O último caso também exige que uma nova derivação enxergue o destino recém-liberado e propague a exceção do juiz. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:224–230`

## Mutantes

Os patches abaixo passaram individualmente por `git apply --check` sobre a cópia. A morte de cada mutante pela execução do selo está [nao verificado].

### M1 — Voltar ao `exists()` dentro do laço

Teste que deve matar: `test_MORDE_oito_chamados_uma_consulta_de_ocupacao`, `test_selo_mapa_motivos_do_dia.py:69`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -200,12 +200,9 @@
         or ctx.get('data')
     cands = []
-    vivos = {
-        ch.pk: ch for ch in ChamadoColaborador.objects.filter(
-            colaborador=disputa.colaborador,
-            status_local__in=VIVOS,
-        ).exclude(categoria='disputa_supervisao')
-    }
-    ocupados = None
-    for ch in vivos.values():
+    vivos = ChamadoColaborador.objects.filter(
+        colaborador=disputa.colaborador,
+        status_local__in=VIVOS,
+    ).exclude(categoria='disputa_supervisao')
+    for ch in vivos:
         cat = (ch.categoria or '').lower().strip()
         sub = (ch.subcategoria or '').lower().strip()
@@ -231,12 +228,7 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
-        # So na primeira passagem que casa com o motivo, usando os IDs ja
-        # carregados. A ocupacao e local a esta derivacao.
-        if ocupados is None:
-            ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True))
-        if ch.pk in ocupados:
+        if PerguntaDisputa.objects.filter(
+                chamado_destino=ch, motivo=motivo,
+                materializada_em__isnull=True).exists():
             continue
         # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
```

### M2 — Retirar o filtro de motivo

Teste que deve matar: `test_MORDE_pendente_de_OUTRO_motivo_nao_tranca_a_porta`, `test_selo_mapa_motivos_do_dia.py:141`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -235,5 +235,5 @@
         if ocupados is None:
             ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
+                chamado_destino_id__in=vivos.keys(),
                 materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True))
```

### M3 — Retirar o filtro de carimbo nulo

Teste que deve matar: `test_MORDE_pendente_MATERIALIZADA_do_mesmo_motivo_nao_barra`, `test_selo_mapa_motivos_do_dia.py:167`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -236,5 +236,4 @@
             ocupados = set(PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
```

### M4 — Filtrar também pela disputa

Teste que deve matar: `test_MORDE_pendente_do_MESMO_motivo_SEGUE_barrando`, `test_selo_mapa_motivos_do_dia.py:157`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -236,5 +236,5 @@
             ocupados = set(PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
+                materializada_em__isnull=True, disputa=disputa,
             ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
```

### M5 — Ler a ocupação antes do motivo

Teste que deve matar: `test_MORDE_batida_espuria_NAO_responde_por_orfao_14h`, `test_selo_mapa_motivos_do_dia.py:110`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -206,5 +206,8 @@
         ).exclude(categoria='disputa_supervisao')
     }
-    ocupados = None
+    ocupados = set(PerguntaDisputa.objects.filter(
+        chamado_destino_id__in=vivos.keys(), motivo=motivo,
+        materializada_em__isnull=True,
+    ).order_by().values_list('chamado_destino_id', flat=True))
     for ch in vivos.values():
         cat = (ch.categoria or '').lower().strip()
@@ -231,11 +234,4 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
-        # So na primeira passagem que casa com o motivo, usando os IDs ja
-        # carregados. A ocupacao e local a esta derivacao.
-        if ocupados is None:
-            ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
             continue
```

### M6 — Perguntar o dia antes da ocupação

Teste que deve matar: `test_MORDE_dia_so_depois_do_motivo_e_da_ocupacao`, `test_selo_mapa_motivos_do_dia.py:213`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -231,4 +231,7 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
+        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
+        _dia_ch = dia_do_fato(ch)
+        dt_ch = _dia_ch.isoformat() if _dia_ch else None
         # So na primeira passagem que casa com o motivo, usando os IDs ja
         # carregados. A ocupacao e local a esta derivacao.
@@ -240,7 +243,4 @@
         if ch.pk in ocupados:
             continue
-        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
-        _dia_ch = dia_do_fato(ch)
-        dt_ch = _dia_ch.isoformat() if _dia_ch else None
         if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
             continue
```

### M7 — Escolher o primeiro candidato

Teste que deve matar: `test_MORDE_sem_turno_aberto_segue_None`, `test_selo_desempate_destino.py:109`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -247,5 +247,5 @@
         cands.append((ch, dt_ch))
     if len(cands) > 1:
-        cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
+        cands = cands[:1]
     if len(cands) != 1:
         if len(cands) > 1:
```

## Mutantes complementares de paridade

### P1 — Admitir chamado terminal

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -203,5 +203,4 @@
         ch.pk: ch for ch in ChamadoColaborador.objects.filter(
             colaborador=disputa.colaborador,
-            status_local__in=VIVOS,
         ).exclude(categoria='disputa_supervisao')
     }
```

### P2 — Admitir chamado de outro colaborador

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -202,5 +202,4 @@
     vivos = {
         ch.pk: ch for ch in ChamadoColaborador.objects.filter(
-            colaborador=disputa.colaborador,
             status_local__in=VIVOS,
         ).exclude(categoria='disputa_supervisao')
```

### P3 — Admitir disputa_supervisao

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -204,5 +204,5 @@
             colaborador=disputa.colaborador,
             status_local__in=VIVOS,
-        ).exclude(categoria='disputa_supervisao')
+        )
     }
     ocupados = None
```

### P4 — Exigir dia do chamado

Deve morrer em `test_selo_mapa_motivos_do_dia.py:201`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -243,5 +243,5 @@
         _dia_ch = dia_do_fato(ch)
         dt_ch = _dia_ch.isoformat() if _dia_ch else None
-        if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
+        if not dt_ch or (data_ctx and str(dt_ch) != str(data_ctx)):
             continue
         cands.append((ch, dt_ch))
```

### P5 — Admitir motivo incompatível

Deve morrer em `test_selo_mapa_motivos_do_dia.py:110`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -217,6 +217,4 @@
         # (o `par_relampago` denuncia batidas coladas, nao dia sem fechar).
         from chamados.juizes import motivos_atendidos as _motivos_atendidos
-        if motivo not in _motivos_atendidos(cat, sub):
-            continue
         # BUG-UMA-PERGUNTA-POR-CHAMADO (06/09, corte Ronald ITEM 6d). A guarda
         # existia para nao pendurar duas perguntas no mesmo chamado -- mas o
```

## Estado da volta

- Sintaxe Python, `git diff --check` e aplicabilidade individual dos 12 patches conferidas. `app/chamados/services/disputa_emissao.py:170`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69`.
- RED executado na base, verde dos selos, morte dos mutantes, Ruff, volta intermediária e aprovação do verificador [nao verificado]. [nao verificado]
- Economia prevista de pelo menos 7.041 consultas nas 68 batidas, conforme x_1, seção 4. Economia efetiva e identidade dos resultados na sombra [nao verificado].
- Equivalência sob escritas concorrentes e falhas SQL intercaladas [nao verificado].

A construção está entregue nos dois arquivos autorizados. A certificação permanece com o Code e o opus verificador, conforme `bin/codex_pergunta.sh:965`.

## 23/12 08:24 · sessao 2542e294c960 · - · - · origem=Ronald (tmux)

- `DiaPago.objects.filter(mes=mes, ano=ano, colaborador_id__in=ids, tipo=DiaPago.TIPO_DIA, versao='motor').values_list('colaborador_id', 'data', 'minutos_realizados')`. Campo em minutos, unicidade por colaborador, competência, dia e versão. Ausência de linha deve sair como `NA`. `app/ponto/models.py:316-329,356,391-392`.
- `competencia_entregue(empresa_id, mes, ano)` responde se existe TXT vigente entregue para a empresa. `app/folha/export.py:670-706`.
- `por_dia_da_grade(grade)[2]` devolve o realizado diário que o fechamento lavra, com limite pelo previsto e efeito da ausência. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/fechamento.py:1339-1342`.
- `grade_da_celula(colab, ini, fim, *, celulas=None, escalas=None)` é a porta usada pela folha, lendo o realizado da ata existente. `app/escala/services/leitor_celula.py:494-559`, `app/folha/export.py:329-338`.
- Divergência do DiaPago atual em competência exportada não comprova divergência histórica do TXT. Existe porta de retrato posterior à exportação. `app/ponto/services/dia_pago.py:478-510`.

## 23/12 08:21 · sessao 03477b599758 · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: medir minutos e rubricas por competencia | onde: app/escala/utils.py:480

**1. JÁ FAZ?** Parcialmente. A exigência `_iz == _i + 1` continua. A ata ainda realimenta o juiz por `periodos_do_dia(com_intervalo=False)`, antes da valoração do intervalo. `app/escala/utils.py:480`, `app/ponto/turnos.py:1645`, `app/ponto/juiz_batida.py:371`.

Os pousos C, E, G, O121 e INTERVALO não eliminaram o defeito. D encerrou com lista ao DP. O circuito permanece funcionalmente igual ao dossiê nesse ponto. Diff textual entre os hashes [nao verificado]. `app/docs/BACKLOG.md:1943`, `:2955`, `:1414`.

**2. QUANTO AFETA?** Outubro 3 pessoas/4 dias, novembro 3/3, dezembro 0/0. A sonda mediu papéis omitidos. Minutos e rubricas dessas competências [nao verificado]. `x_2/d2.out:12,18,24`.

Existe prova histórica de efeito em minutos: 211, 03/09, regra 660 contra código 599, diferença de 61 minutos. Competência exportada, gravado correto de 660. Valor incorreto efetivamente exportado [nao verificado]. `app/docs/BACKLOG.md:936`, `app/docs/RELATO-ARQUIVO.md:47282`.

**3. CABE EM SAÍDA EXISTENTE?** Sim, lista ao DP e caso na bateria v3. A lei do par aninhado já responde o caso. Solução pela porta do admin [nao verificado]. `CLAUDE.md:270`, `app/docs/BACKLOG.md:1779`, `app/docs/PROMPTS.md:2003`.

**4. DEPENDE DE JUIZ EM OBRA?** O121 segue viva na fatia 2/3. A causa A da DIA espera medida e `!`. Sobreposição efetiva com o mesmo juiz ou sua entrada na cópia O121 [nao verificado]. Se confirmada, cabe fatia da dona. `app/docs/RELATO.md:1489`, `app/docs/BACKLOG.md:1943`, `CLAUDE.md:273`.

**5. DECIDIDO PELA LETRA — medida antes de abrir.** A peneira de 19/12 classificou como obra pelos 13 de agosto. Falta medir o efeito financeiro e o alcance acionável hoje. Nenhuma volta autorizada nesta entrada. `app/docs/BACKLOG.md:1378`, `CLAUDE.md:263-282`.

**Sonda, somente leitura:**

- Universo inteiro das competências 08–12/2026, por `universo_da_competencia` e `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`.
- Repetir a estratificação pelos pares de `turnos_do_colab`, `intervalos_do_turno`, `pausas_abaixo_do_piso` e `_papeis_do_turno`, com a mesma carga da grade. `app/ponto/turnos.py:1864,485,532`, `app/escala/utils.py:450`.
- Conferir o realizado antes e depois da leitura da ata em memória, pelas funções reais `realizado_do_dia` e `apurar_por_fatia`. Confrontar com o gravado e o TXT vigente, preservando as exportadas. `app/escala/utils.py:2078`, `app/ponto/turnos.py:757`, `app/ponto/services/fechamento.py:167,654`, `app/docs/LEIS.md:127`.
- Colunas propostas — `competencia`, `colaborador_id`, `dia_turno`, `exportada`, `par_juiz`, `par_ata`, `aninhado`, `minutos_regra`, `minutos_codigo`, `minutos_gravados`, `delta_rubricas`, `erro_exportado`, `fn`, `fp`. `CLAUDE.md:263-269`.

Confirmados menos de dez afetados por competência acionável e ausência de dinheiro errado exportado, lista ao DP e encerramento. `CLAUDE.md:268-282`.

## 23/12 08:19 · sessao d6f430d0ad49 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado | decisao: lista | proximo: lista ao DP e encerra | onde: CLAUDE.md:270-273

**1. TRAVA.** A entrada única ainda não pousou. `turnos_de_batidas` e `turnos_do_colab` continuam alimentando diferentemente o pareador. O acusador independe da correção da causa A, mas a equivalência entre os pares da sonda e os recebidos pelo motor segue [nao verificado]. (`app/ponto/turnos.py:1526-1544`, `:1963`, `app/docs/CORTES.md:1216`)

**2. AVAL.** O `!` da ATA continua válido para o acusador, condicionado a 10/10 explicados e dinheiro igual no DIFF. O V3 preserva esse aval específico. (`app/docs/CORTES.md:579`, `:1228`)

O contrato permanece tecnicamente aplicável, com âncoras atualizadas:

- Turnos do juiz: `app/ponto/motor_calculo_v2.py:2791`.
- Predicado das duas pontas: `app/ponto/motor_calculo_v2.py:2321-2337`.
- Publicação: `app/ponto/motor_calculo_v2.py:3148`.
- Transporte e apresentação: `app/ponto/services/cxr_na_lista.py:30-31`, `app/escala/services/cadastro_realidade.py:447-466`.

**3. ENTRADA-DE-OBRA.** A medida de hoje dá:

| Competência aberta | Pessoas | Dias |
|---|---:|---:|
| 10/2026 | 5 | 5 |
| 11/2026 | 7 | 14 |
| 12/2026 | 5 | 20 |
| 01/2027 | 2 | 2 |

41 dias abertos, envolvendo entre 15 e 19 pessoas distintas. Número exato de pessoas distintas nas abertas [nao verificado]. Total geral: 19 pessoas, 56 dias ausentes de 94. (`x_4_medida_de_hoje.txt:72-83`)

A sonda demonstra ausência do aviso. Dinheiro ou minutos errados [nao verificado]. O limite de dez pessoas foi superado, mas a pergunta (3) permite resolver pela lista existente. **Lista ao DP e fecha**, pela MENOS-E-MAIS. (`app/docs/PROMPTS.md:4160`, `CLAUDE.md:259-273`, `:179-183`)

**4. LISTA.** ID numérico do colaborador, empresa, competência, dia do turno, pausa real, pausa cadastrada, delta de ida, delta de volta. Destino: DP da empresa, com encaminhamento ao administrador responsável pelo cadastro. (`app/ponto/services/cxr_na_lista.py:84-101`, `app/docs/LEIS.md:124`)

Relação individual completa dos 56 dias [nao verificado].

## 23/12 08:19 · sessao c8117327a1b0 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar Ruff e teste | onde: app/core/tests/test_selo_performance.py:555

LEI-AKITA: n/a (instrumento)

- Alterada somente a assinatura para `def abertura(params=params):`.
- Asserções e tetos preservados (linhas 549–579).
- Sintaxe e `git diff --check` verdes.
- Mutante: restaurar `def abertura():` reintroduz B023 (linha 555). [nao verificado]
- Ruff indisponível na cópia. Teste pendente por depender de banco (`app/config/settings/ci.py:8`). [nao verificado]

## 23/12 08:15 · sessao 15e693f4af2f · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e medir T1 na sombra | onde: app/colaboradores/services/calendario.py:211

## O121-GERAR-TXT-F2 — T1

Construção entregue na cópia. A carga da abertura chega ao simulador, com histórico integral, células, vínculos e overlays compartilhados. Cada candidato conserva seus dois pareamentos e suas próprias atas. `app/ponto/services/veredito_celula.py:388`, `app/ponto/turnos.py:3451`, `app/escala/utils.py:2093`.

Acrescentei `app/ponto/precedencia.py:333` aos arquivos inicialmente previstos para permitir que a precedência e a grade consumam o mesmo mapa integral de folgas lançadas.

**Relatório completo, incluindo os seis patches independentes:** [r.md](/tmp/tmp.8yLX7YQUYg/r.md).

## Consultas por fonte

Contagem estrutural do percurso T1. Medição efetiva depois da cura [nao verificado].

| Fonte | Antes/grade | Depois/abertura | Onde |
|---|---:|---:|---|
| Vínculos próprios | 1 | 1 | `app/ponto/turnos.py:3355` |
| Células, histórico e reserva | 1 | 1 compartilhada | `app/ponto/turnos.py:3345` |
| Marcos DNA | 1 | 0 adicional | `app/escala/utils.py:1575` |
| Pausas DNA | 1 | 0 adicional | `app/escala/utils.py:1576` |
| Foto mensal | 1 | 1 | `app/ponto/turnos.py:3419` |
| Células históricas, primeiro par | 1 | 0 adicional | `app/ponto/turnos.py:3218` |
| Vínculos históricos, primeiro par | 1–2 | 1–2 compartilhadas | `app/ponto/turnos.py:3400` |
| Folgas lançadas | 1 | 1 | `app/ponto/turnos.py:3426` |
| Ausência de folha | 1 | 1 | `app/ponto/turnos.py:3432` |
| Catálogo | 0–1 | 0–1 | `app/ponto/turnos.py:3437` |
| Justificativas | 1 | 1 | `app/ponto/turnos.py:3443` |
| Células históricas, segundo par | 1 | 0 adicional | `app/escala/utils.py:2093` |
| Vínculos históricos, segundo par | 1–2 | 0 adicional | `app/ponto/turnos.py:3451` |

O percurso mapeado passa de 12–15 consultas por grade para 7–9 consultas compartilhadas por abertura, quando todas essas fontes são necessárias. Atendimento efetivo ao teto de 3 segundos [nao verificado].

## col278

A sonda informa 969 consultas, 9.575 ms e um dia pendente. `x_3_frota_2312.txt:4`.

Se esse dia corresponde a uma chamada de Trabalhou, existem até dois ramos de candidato e cinco montagens de grade. A parcela bruta removível pelo T1 nesse percurso é de até 75 consultas. `app/ponto/services/veredito_celula.py:412-490`.

As quantidades efetivas de candidatos, grades e consultas removidas de col278 permanecem [nao verificado].

Há custo potencial fora do T1 na testemunha das perguntas, na composição de fechos e na derivação dos pares. A atribuição específica das consultas de col278 a esses caminhos está [nao verificado].

- `app/colaboradores/services/calendario.py:107-141`
- `app/chamados/services/materializacao.py:893-1100`
- `app/chamados/services/validacao.py:214-229`

## RED e mutantes

| Caso | Prova | Mutante |
|---|---|---|
| 1, 5 e 31 dias, igualdade das duas telas | `app/core/tests/test_selo_performance.py:495` | M1, M4 |
| Histórico integral, retratada e marca posterior | `app/ponto/tests/test_veredito_view.py:485` | M1, M2, M3, M4 |
| Dia perfeito e flip com eco | `app/ponto/tests/test_resolver_f1a.py:880`, `:909` | M4 |
| Noturno na virada e veto da competência seguinte | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748` | M1, M4 |
| Foto mensal, ausência parcial e justificativa | `app/ponto/tests/test_veredito_view.py:556` | M5, M6 |
| Duas pausas | `app/ponto/tests/test_veredito_view.py:604` | M4 |
| Reserva intermitente | `app/ponto/tests/test_veredito_view.py:644` | M4 |

Os patches estão também disponíveis individualmente:

- [M1.patch](/tmp/tmp.8yLX7YQUYg/M1.patch) — retira a propagação da carga.
- [M2.patch](/tmp/tmp.8yLX7YQUYg/M2.patch) — usa o histórico cortado por agora.
- [M3.patch](/tmp/tmp.8yLX7YQUYg/M3.patch) — introduz o lote cru no histórico.
- [M4.patch](/tmp/tmp.8yLX7YQUYg/M4.patch) — reutiliza os turnos de um candidato nos demais.
- [M5.patch](/tmp/tmp.8yLX7YQUYg/M5.patch) — trunca a foto mensal à janela.
- [M6.patch](/tmp/tmp.8yLX7YQUYg/M6.patch) — troca cobertura de folha por cobrança.

Os seis passaram em `git apply --check`. A morte de cada mutante na execução dos selos permanece [nao verificado].

## LEI-AKITA

LEI-AKITA: origem=`app/colaboradores/services/calendario.py:201`, testemunha=`app/ponto/services/veredito_celula.py:388`, RED=`app/core/tests/test_selo_performance.py:495`, quem-mais-le=calendário, gaveta, cartório, espelho, flip automático, fio, explicador e validação, juizes novos=0, padrao=Identity Map (`app/docs/GLOSSARIO.md:31`).

## Execução

- 83 testes sem banco passaram, incluindo os casos de flip e dia perfeito. `app/ponto/tests/test_resolver_f1a.py:880-955`
- AST dos dez arquivos modificados e `git diff --check` passaram.
- Seis testes de formulário ficaram bloqueados pela indisponibilidade de `django.template`. `app/ponto/tests/test_resolver_f1a_grade.py:24`
- Teto anterior de 20 consultas por dia preservado. `app/core/tests/test_selo_performance.py:288`
- RED em banco, suite integral, paridade com a base e desempenho da frota [nao verificado]. [nao verificado]

**Próximo passo da obra:** certificação do Code e medida de T1 isoladamente, conforme o apetite informado.

## 23/12 08:12 · sessao 5e0834978234 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:281-335

**1. Mesmo defeito de origem.** A1 e x_2 compartilham a admissão do mesmo par em duas fatias sobrepostas quando `_julgados` está vazio. A diferença está no efeito: A1 identifica crédito duplicado na folha; x_2 deduz duas pendências de 240 minutos na HE. A execução do contraexemplo permanece [nao verificado]. (`app/docs/CORTES.md:801`, `app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:771-773`).

**2. Alcance do corte.**

- **A favor da fila:** a volta aproxima a janela da lavra daquela utilizada pela folha. A causa é preexistente e tem destino expresso na O69. A nova sonda encontrou 98 dias sobrepostos, todos com célula, e zero casos. (`app/ponto/services/fechamento.py:1007-1009`, `app/ponto/services/espelho.py:1315-1323`, `app/docs/BACKLOG.md:1568`, `x_4_sonda_frota.txt:3-14`).
- **A favor do bloqueio:** o recorte passa a expor à Gestão de HE uma duplicação que a janela anterior excluía. É alinhamento da janela de apuração, com regressão deduzida na publicação. (`app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:1315-1323`, `CLAUDE.md:166-171`).

**3. Consequência persistente.**

- CXR elimina itens idênticos e contabiliza a repetição. (`app/ponto/services/cxr_na_lista.py:105-111`).
- HE soma as pontas. O admin pode gravar os 480 minutos como `minutos_na_decisao`, com trilha e recálculo. A recusa automática exige célula julgada, mas a revogação de recusa existente também consome o total apurado. (`app/ponto/services/he_pendente_lavrado.py:60-74,165-173`, `app/ponto/services/ponta_pequena.py:55-60`, `app/ponto/portas/he.py:66-85,228-250,542-550`).
- O retrato pode ser atualizado e a decisão pode ser trocada com trilha. A próxima lavra, por si só, não desfaz a decisão. Dinheiro efetivamente errado ou alteração de exportada [nao verificado]. (`app/ponto/services/he_pendente_lavrado.py:288-311`, `app/ponto/portas/he.py:72-95`).

**4. Decisão: mantenho x_1.** O corte preserva A1 como fatia latente da O69. A exposição nova de um número duplicado a uma porta de decisão continua sujeita ao PRINCIPIO, inclusive à cláusula «Dúvida bloqueia». Encerrar esta fatia sem pouso é compatível com manter A1 na fila, sem construtor. (`app/docs/CORTES.md:797,801`, `CLAUDE.md:166-171`).

## 23/12 08:08 · sessao 0bf9995d6fbe · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:286-335

1. **Produtor.** Nas portas rotineiras examinadas, nenhum produtor foi identificado. A manutenção sob ordem permite criar o vínculo inativo e pular a regeneração. No uso padrão, regenera os dias, salvo competência protegida. O cron não recupera dias passados de vínculos inativos. (`app/colaboradores/services/vinculo.py:244-287,1065-1072`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:223-245`, `app/config/crons.py:1521`, `app/ponto/portas/celula.py:354-366,1511-1524`).

2. **Folha: DEPOIS.** O recorte aproxima a lavra do fechamento, expondo uma ambiguidade preexistente, expressamente registrada em fila. A igualdade financeira efetiva permanece [nao verificado]. (`app/ponto/services/fechamento.py:281-335,875-885,1007-1009`).

3. **Bloqueia pela cláusula “Dúvida bloqueia”.** Existe uma porta de manutenção capaz de produzir o estado. A exceção que permite enfileirar reprodução exclusivamente em memória exige ausência demonstrada de produtor. Dinheiro errado, alteração de exportada e corrupção efetiva [nao verificado]. (`CLAUDE.md:166-171`).

4. **Teto esgotado.** Encerrar a fatia sem pouso. Redução que preserve D-1 e D-2 e elimine o achado [nao verificado]. (`x_5_contrato.md:3,14-15`, `CLAUDE.md:277-283`). [nao verificado]

5. **Impacto atual.** 98 dias sobrepostos, zero pessoas no contraexemplo e zero minutos atribuíveis aos casos encontrados. A sonda não apura minutos trabalhados, dinheiro, exportadas nem validade da geradora. (`x_3_sonda_frota.txt:3-14`, `x_4_codigo_da_sonda.txt:8-29`, anexos).

## 23/12 08:07 · sessao 9bfe5c8e85ef · - · - · origem=Ronald (tmux)

- `gerar_celulas` roda às 05:50, na janela das competências correntes (`app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:290-300,337-350`). **Não preenche o contraexemplo histórico**, pois os dois vínculos são inativos e o gerador pula dias até hoje de vínculos inativos (`app/ponto/portas/celula.py:1511-1524`).
- A regeneração explícita cria células ausentes dentro da vigência, inclusive de vínculo encerrado, salvo competência protegida (`app/ponto/portas/celula.py:186-195,300-303,354-366`).
- A correção retroativa está catalogada como ato excepcional sob ordem, fora da rotina (`app/config/crons.py:1521`). A porta do propositor fixa `novo_trecho=False` e usa a regeneração normal (`app/escala/services/propositor.py:765-771`).
- A execução efetiva dos crons permanece [nao verificado].

## 23/12 08:07 · sessao 60dd03f83ad1 · - · - · origem=Ronald (tmux)

**Q2 — DEPOIS**, quanto à seleção das fatias. O fechamento começa na competência e chama a mesma `apurar_por_fatia`. A célula histórica de 03/11 fica fora das duas fatias, deixando `_julgados` vazio e ambas apurando o intervalo. `app/ponto/services/fechamento.py:281-335,875-885,1007-1009`, `app/ponto/services/espelho.py:1238-1241,1318-1323`.

O recorte aproxima a lista da folha e expõe uma ambiguidade preexistente, expressamente posta em fila. `app/ponto/services/fechamento.py:295-298`. A igualdade efetiva dos minutos e valores pagos permanece [nao verificado].

## 23/12 08:04 · sessao 8593c76ad67e · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: colher ensaio integral e encerrar a volta com o contraexemplo | onde: app/ponto/services/fechamento.py:284-335

**1. Achado do construtor — procedente, bloqueia.** Existe produtor de sobreposição. `corrigir_escala_retroativa --novo-trecho` cria vínculo inativo com vigência declarada e permite pular a regeneração. A porta `editar_dia` permite criar uma célula isolada. `app/colaboradores/services/vinculo.py:1065-1072`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-245`, `app/ponto/portas/celula.py:772-793`.

Contraexemplo mínimo deduzido:

- Dois vínculos 12x36, iniciados em 01/11 e 02/11, ambos encerrados em 20/12, mesma âncora em 01/11. Única célula em 03/11. Corte em 02/12.
- Antes, `_julgados` restringe ambas as fatias e exclui os dias sobrepostos sem célula. Depois, `_julgados` fica vazio e ambas apuram esses dias. `app/ponto/services/fechamento.py:280-335`.
- Em 02/12, E05:30–S09:30, a previsão é de duas pendências de 240 minutos na folga. Em variante com trabalho em 03/12, a chegada 90 minutos antes do marco gera CXR e repetição. `app/escala/models.py:1439-1442`, `app/ponto/motor_calculo_v2.py:1691-1746,1956-1969`, `app/ponto/services/espelho.py:445-450`, `app/ponto/services/cxr_na_lista.py:105-111`.

Execução desse contraexemplo e ocorrência atual na frota [nao verificado]. A dúvida bloqueia pelo `CLAUDE.md:166-171`.

**2. Alimentação**

| Insumo | Verificação |
|---|---|
| Batidas | Carga igual, seleção por fatia diferente. `espelho.py:1086-1088`, `fechamento.py:399-402`. |
| Feriados | Conjunto do motor preservado. `espelho.py:1095-1096`. |
| Células, geradoras, vínculos | Carga histórica preservada, cobertura sujeita ao achado. `espelho.py:1114-1123`. |
| Folgas, ausências | Alimentação histórica preservada. `espelho.py:1134-1138`. |
| Previstas | Mesmo cálculo diário em D−1 até o fim. `_d_prev` conserva ambos os memos nesse intervalo. Dias anteriores perdem a alimentação antecipada. `espelho.py:1136-1138,1219-1227`. |
| CCT | Fonte e carimbo podem mudar. Os parâmetros atingem rubricas, sem alteração direta identificada nas duas listas. `core/regua_cct.py:459-478`, `ponto/motor_calculo_v2.py:3231-3239,3543-3567`. |
| Contexto FT | Continua associado ao motor da fatia, cuja cobertura pode mudar. `fechamento.py:425-426`. |
| Sobras | Builder preserva a janela histórica e a associação diária. Igualdade nas bordas complexas [nao verificado]. `espelho.py:485-490,509-526`, `escala/services/leitor_celula.py:321-334`. |

**3. Outros leitores.** Com a opção desligada, os argumentos efetivos permanecem iguais para tela, app, PDF e folha. Evento, lote e relavra compartilham a conta alterada. O export também consome o retrato HE publicado. `espelho.py:1274-1276,1312-1323`, `he_pendente_lavrado.py:91-96,148-151,298-311`, `app/folha/export.py:1129-1139`.

**4. Selos.** R1 prova forma. R2 prova regra, mas o vermelho na BASE morreu pela última asserção de forma. M3 morreu semanticamente. M6 morreu pela chamada mockada, antes das asserções de resultado — fila 1. M4 também teve erros de chave ausente, além das falhas legítimas. C1/C2/C4/C5 verificam comportamento, C8 verifica o consumidor simulado. `app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:144-267`, `x_5_placar.txt:1-9` (anexo).

**5. Dinheiro.** O diff muda os minutos que alimentam portas existentes de recusa e revogação. A revogação grava decisão, trilha e dispara fechamento e relavra. A igualdade financeira permanece [nao verificado]. `ponta_pequena.py:98-105`, `he_pendente_lavrado.py:165-173`, `app/ponto/portas/he.py:438-453,542-550`.

**6. Pouso.** Segundo bloqueio: falta comprovar a entrega obrigatória — igualdade integral dos dois comandos reais, decisões, gravados, exportadas, ganho efetivo, consultas, suíte inteira, censo e opus final [nao verificado]. O placar fornecido comprova 179 testes e sete mutantes abatidos (`x_5_placar.txt:1-9`, anexo). Portão obrigatório em `CLAUDE.md:166-178`. [nao verificado]

## 23/12 08:00 · sessao 875be64cdd8d · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: encaminhar os quatro saldos à bateria v3 e encerrar a fatia 2/2 | onde: app/docs/BACKLOG.md:2955

**A fatia 2/2 não justifica abrir construtor.** O calculador lavra a versão oráculo, enquanto calendário e exportação consomem a versão motor. O destino existente é a bateria v3. `app/ponto/services/fechamento.py:1519-1551`, `CLAUDE.md:268-283`.

### S1 — Noturno prorrogado após a pausa

- **Hoje:** defeito do calculador. O motor preserva os 420 minutos-relógio. O oráculo divide o par pela pausa, perdendo 180 minutos de prorrogação. Regra L-035. `app/ponto/motor_calculo_v2.py:1109-1112`, `app/ponto/calculador/regras.py:82-89`, `app/docs/LEIS.md:85`.
- **Impacto:** dos 341 carimbados com noturno positivo, nenhum tem prorrogação ativa e todos passam na conta do relógio pela regra. Incidência de S1 fora desse recorte [nao verificado]. `x_3_universo_b1.txt:18-32`.

### S2 — Intrajornada da FT no dia misto

- **Hoje:** defeito do calculador. O motor soma a intra normal e a da FT. O oráculo usa a intra carimbada como valor do dia e perde os 60 minutos da FT no contraexemplo. A regra está decidida pelo corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA, item 2. `app/ponto/motor_calculo_v2.py:399`, `app/ponto/calculador/alimentacao.py:626-638`, `app/ponto/calculador/regras.py:885-896,1006-1010`, `app/docs/PROMPTS.md:299`.
- **Impacto:** zero mistos nos 483 carimbados da comp 11 e 467 da comp 12. Fora desse recorte [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### S3 — FT no trabalhado da L-093

**Hoje:** permanece a divergência. O motor soma períodos normais, dando teto 30. A releitura acrescenta a FT, dando teto zero. A cura d45c06645 exclui dias com FT do novo desconto de duração. `app/ponto/motor_calculo_v2.py:1163,1240-1245,1400-1402`, `app/ponto/calculador/periodo.py:830-835`.

**Candidatas à resposta de lei**

- L-093 define o teto pelo trabalhado do dia, sem explicitar a composição normal + FT. `app/docs/LEIS.md:113`.
- L-084 e FOLGA-TRABALHADA-NAO-APAGA-RUBRICA extinguem a pontualidade da própria FT, sem decidir sua contribuição ao teto do período normal. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:299`.
- L-085 determina o dia da jornada. L-097 e L-TETO-USA-O-TRABALHADO-REAL tratam do minuto bloqueado pela janela. `app/docs/LEIS.md:119,117`, `app/docs/PROMPTS.md:14`.
- TETO-PAUSA-BATIDA-2212-0110 resolve exclusivamente a dedução da pausa por duração. `app/docs/CORTES.md:1018-1023`.

**Lacuna confirmada:** Ronald retirou expressamente a afirmação de que 30 era o número da lei, preservou o motor b1 e deixou a pergunta no BACKLOG. `app/docs/PROMPTS.md:4215`.

Impacto observado de zero dias mistos carimbados. Impacto nos demais dias mistos [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### S4 — Fator noturno da col174

- **Hoje:** defeito do calculador. O motor aplica corretamente 60/52,5 no 6x1. A cláusula 38-d afasta a hora reduzida exclusivamente no 12x36. O calculador conserva o parâmetro mensal mesmo após resolver a escala diária. `app/docs/LEIS.md:86`, `app/core/regua_cct.py:470-472`, `app/ponto/calculador/alimentacao.py:479-495,597-608,653`.
- **Impacto:** comp 11, uma pessoa, dois dias, 69,06 minutos divergentes. Comp 12, zero entre carimbados. O RELATO identifica col174 em 07 e 14/11. Os 76 dias 6x1 examinados têm fator correto no motor. `x_3_universo_b1.txt:6,30`, `app/docs/RELATO.md:12321,12325`.

### Contagem que falta

- S1 — comparar `rubricas_por_dia` com `calcular_noturnas` nos pares efetivos com pausa recortada e prorrogação ativa. `app/ponto/calculador/alimentacao.py:650-653`, `app/ponto/motor_calculo_v2.py:1095`.
- S2 — agrupar normal e FT pelo dia da jornada, filtrar carimbo e comparar a intra do oráculo com a soma dos períodos. `app/ponto/motor_calculo_v2.py:321,399`.
- S3 — nos dias mistos, medir ambas as opções do teto pela função real, variando somente a contribuição da FT ao trabalhado. `app/ponto/motor_calculo_v2.py:1205,1400-1402`.
- S4 — comparar réguas por fatia e minutos legais com relógio igual, isolando a diferença do fator. `app/ponto/calculador/nucleo.py:328-335`, `app/ponto/calculador/alimentacao.py:653`.
- Em todos, contar pessoas distintas, dias e minutos por competência, incluindo não carimbados. A sonda registra 248 ocorrências de erro e 356 lacunas. Cobertura integral e dinheiro exportado [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### Fechamento

| Saldo | Afeta | Dono | Saída | O que falta |
|---|---|---|---|---|
| S1 | 180 min no caso de papel | Calculador | Bateria v3 | Incidência real [nao verificado] |
| S2 | 60 min no caso de papel | Calculador | Bateria v3 | Incidência real [nao verificado] |
| S3 | Teto 0 ou 30 | Ronald, questão de lei | Bateria v3, caso pendente | Resposta da lei (`PROMPTS.md:4215`) |
| S4 | 1 pessoa, 2 dias, 69,06 min no oráculo (`x_3_universo_b1.txt:6`) | Calculador | Bateria v3 | Extensão do defeito [nao verificado] |

**Teto de construção: zero voltas.** A bateria existente admite caso com dúvida de lei como `skip` acompanhado da pergunta. `app/docs/BACKLOG.md:1779`. Encerrar a fatia como obra independente, conforme `CLAUDE.md:268-283`.

## 23/12 07:59 · sessao 37db3204be3b · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: encerrar fatia 2/2 como obra e destinar os saldos à v3 | onde: CLAUDE.md:259-285

**Apetite: zero voltas novas.** O oráculo já tem retirada determinada pelo corte APOSENTA-ORACULO-1112-1645. Sua lavratura é sombra, e a folha consome a versão motor. `app/docs/PROMPTS.md:3766`, `app/ponto/services/fechamento.py:1517-1553`.

### S1 — Noturno prorrogado

O defeito permanece no calculador. O motor mede o par integral descontando a pausa (420 min). `segmentos_do_motor` divide o par e perde a prorrogação no segmento 05h–08h (240 min no total). `periodo.reler` conserva a medição integral. `app/ponto/motor_calculo_v2.py:1110-1113`, `app/ponto/calculador/alimentacao.py:154-176`, `app/ponto/calculador/regras.py:82-89`, `app/ponto/calculador/periodo.py:508-511`.

L-035 e L-032 respondem o caso. Saída: bateria v3. `app/docs/LEIS.md:82,85,138`.

### S2 — Intrajornada da FT no dia misto

Defeito permanece no calculador. O carimbo do período normal fornece zero de intra ao dia inteiro. A partição FT omite essa rubrica, enquanto o motor e o DiaPago somam os 60 minutos do contraexemplo. `app/ponto/calculador/alimentacao.py:150-153,390-433,626-636`, `app/ponto/calculador/regras.py:885-894`, `app/ponto/motor_calculo_v2.py:399`, `app/ponto/services/dia_pago.py:225-242`.

A regra está expressa na L-031 e no corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA. Saída: bateria v3. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:299`.

### S3 — Teto da pontualidade no misto

Motor continua com teto 30, pois agrega somente `resultado.periodos`. A releitura agrega normal e FT, chegando a zero. A cura da pausa batida exclui o misto. `app/ponto/motor_calculo_v2.py:1163-1169,1240-1245,1400-1402`, `app/ponto/calculador/periodo.py:830-836`.

Candidatas à resposta da lei:

- **L-093** — estabelece previsto menos trabalhado do dia. A composição desse trabalhado permanece indeterminada. `app/docs/LEIS.md:113`.
- **L-084 e corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA** — definem pontualidade contra marcos e rubricas próprias da FT. O corte trata a antecipada da própria FT. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:299`.
- **L-085 e L-086** — definem dia da jornada e dobra, respectivamente. `app/docs/LEIS.md:119-120`.
- **L-097 e L-TETO-USA-O-TRABALHADO-REAL** — tratam minutos fora da janela de HE. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`.
- **TETO-PAUSA-BATIDA-2212-0110** — restringe a cura à pausa por duração elegível. `app/docs/CORTES.md:1021-1022`.
- **Resposta de 21/12, 22:26** — retira expressamente o gabarito de 30 e mantém o comportamento do motor naquele pouso. `app/docs/PROMPTS.md:4215`.

**Lacuna confirmada.** Saída: caso pendente de resposta na bateria v3, conforme L-110. `app/docs/LEIS.md:138`.

### S4 — Fator da col174

Motor aplica corretamente o fator 60/52,5 no 6x1. O calculador obtém uma única régua para o recorte inteiro, embora resolva o vínculo por dia. Essa divergência de alimentação permanece possível. A causa específica na col174 está [nao verificado]. `app/core/regua_cct.py:467-472`, `app/ponto/calculador/alimentacao.py:478-495,596-605`, `app/ponto/services/fechamento.py:987-994,1103-1107`.

L-036 restringe a hora de 60 minutos ao 12x36. Saída: bateria v3. `app/docs/LEIS.md:86,138`.

### Quanto afeta

- **Cobertura:** 950 dias carimbados, 483 na comp 11 e 467 na 12. Zero mistos nesse recorte. São 665 colaboradores somados nas quatro partes, 987 pares colaborador-competência OK e 248 erros. `x_3_universo_b1.txt:5,12,19,26`.
- **S1 e S4:** comp 11 apresenta dois dias carimbados com noturno divergente, de uma pessoa. Minutos e atribuição causal [nao verificado]. O RELATO registra zero prorrogações em 341 dias noturnos e col174 em 07 e 14/11 com fator divergente. A confirmação pelos trechos raspados está [nao verificado]. `app/docs/RELATO.md:12323-12325`.
- **S2 e S3:** zero incidências entre os carimbados mistos observados. Dias mistos sem carimbo, erros da sonda e minutos fora desse recorte [nao verificado]. `x_3_universo_b1.txt:5,12,19,26`.

**Contagem que decide**, pela função real:

- Usar os períodos de `apurar_por_fatia`, agrupados pelo dia da jornada. `app/ponto/services/fechamento.py:167`, `app/ponto/calculador/alimentacao.py:89-94`.
- S1: medir divergência de noturno prorrogado entre par integral e segmentos. `app/ponto/calculador/periodo.py:486-511`, `app/ponto/calculador/regras.py:82-89`.
- S2: comparar a intra somada dos períodos normais e FT com `rubricas_por_dia`. `app/ponto/motor_calculo_v2.py:399`, `app/ponto/calculador/alimentacao.py:436`.
- S3: contar todos os mistos cujo desconto efetivo difere entre os dois tetos. `app/ponto/motor_calculo_v2.py:1387-1415`, `app/ponto/calculador/periodo.py:830-836`.
- S4: comparar minutos noturnos legais pela régua da fatia e pela régua do calculador. `app/ponto/services/fechamento.py:987-994`, `app/ponto/calculador/regras.py:88-89`.
- Consolidar pessoas, dias e minutos absolutos por competência, registrando lacunas. O x₄ agrega resultados já produzidos. `x_4_sonda_universo.txt:14-27`.

### Saída consolidada

| Saldo | Afeta | Dono | Saída | O que falta |
|---|---|---|---|---|
| S1 | 180 min no caso teórico | Calculador (`regras.py:82-89`) | v3 | Incidência real [nao verificado] |
| S2 | 0 mistos carimbados | Calculador (`alimentacao.py:150-153`) | v3 | Cobertura dos erros [nao verificado] |
| S3 | 0 mistos carimbados | Lei (`PROMPTS.md:4215`) | v3, pergunta pendente | Gabarito 0 ou 30 |
| S4 | 2 dias divergentes na comp 11, causa [nao verificado] | Calculador (`alimentacao.py:478-495`) | v3 | Minutos e causa da col174 [nao verificado] |

**Encerra a fatia como obra independente.** A lista do DP existente permanece a indicada no BACKLOG, sem novo caso financeiro comprovado por estes saldos. `app/docs/BACKLOG.md:2955`, `CLAUDE.md:265-285`.

## 23/12 07:58 · sessao 9d9b66cb8d4c · - · - · origem=Ronald (tmux)

**S4 — calculador, caso na bateria v3.**

- Motor correto pela L-036, cuja cláusula 38-d afasta a hora reduzida somente no 12x36. O 6x1 mantém o fator 60/52,5. `app/docs/LEIS.md:86`, `app/core/regua_cct.py:470-472`, `app/ponto/motor_calculo_v2.py:1110-1118`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140-148`.
- O calculador ainda lê a CCT uma vez pela escala do chamador e propaga o fator mensal mesmo após resolver o vínculo diário. `app/ponto/calculador/alimentacao.py:479-495,597-608,653`. A fórmula está correta em `app/ponto/calculador/regras.py:88-89`.
- X3 registra 1 pessoa, 2 dias, 69,06 minutos divergentes na comp 11 e zero na 12 entre carimbados. A identificação de col174 em 07 e 14/11 consta de `app/docs/RELATO.md:12321,12325`. Os 76 dias 6x1 da conta x5 têm fator correto no motor. Causalidade individual do fator mensal e incidência fora dos carimbados [nao verificado].
- Contagem faltante: por fatia real, comparar `cct_do_motor` com a CCT usada por `rubricas_por_dia`; com relógio igual, somar diferenças de minutos legais, agrupar por pessoa/dia/competência, incluir não carimbados e lacunas. `app/ponto/services/fechamento.py:981-1010`, `app/ponto/calculador/nucleo.py:328-335`, `app/ponto/calculador/alimentacao.py:653`.
- Saída pela bateria v3, conforme `CLAUDE.md:268-272`. Exportação lê a lavra do motor e o calculador lavra a versão oráculo. `app/ponto/services/fechamento.py:1519-1551`.

## 23/12 07:58 · sessao a12e48f21a22 · - · - · origem=Ronald (tmux)

**S2 — Caso na bateria do motor v3.** O defeito permanece no oráculo: o mapa conserva a intra do período pré-assinalado, e a partição FT não restitui a intra da folga. Motor e DiaPago somam ambos os períodos. `app/ponto/calculador/alimentacao.py:150-153,390-433,626-638`, `app/ponto/calculador/regras.py:885-896,1006-1010`, `app/ponto/motor_calculo_v2.py:399`, `app/ponto/services/dia_pago.py:197,227`.

A regra está decidida pelo aval FOLGA-TRABALHADA-NAO-APAGA-RUBRICA, item 2, `app/docs/PROMPTS.md:299`.

Dos 483 dias carimbados na comp 11 e 467 na comp 12, nenhum misto comprovado no x3. A medida histórica de 13 pessoas e 18 dias mistos não identifica pré-assinalação nem intra FT. `app/docs/CORTES.md:974`. Incidência fora da amostra [nao verificado].

Contagem necessária: agrupar períodos normais e FT por `resultado.dia_da_jornada`, selecionar dias com ambas as parcelas e carimbo pré-assinalado, comparar intra de `rubricas_por_dia` à soma dos períodos, contar pessoas, dias e minutos absolutos e assinados por competência. `app/ponto/motor_calculo_v2.py:2877-2879,2911-2913,399`, `app/ponto/services/fechamento.py:1528-1535`.

Cabe na saída existente da entrada de obra, sem abrir construtor. `CLAUDE.md:263-283`.

## 23/12 07:58 · sessao 687176e58922 · - · - · origem=Ronald (tmux)

**S1 — calculador/oráculo, defeito ainda presente.** O motor e `reler` preservam o par integral, resultando em 420 minutos. O oráculo recebe segmentos partidos pela pausa e perde 180 minutos de prorrogação. `motor_calculo_v2.py:105-118,1109-1112`; `calculador/periodo.py:501-511`; `calculador/alimentacao.py:154-176,650-653`; `calculador/regras.py:82-89,976-983`.

A sonda mostra 1 pessoa, 2 dias e 69,0595 minutos divergentes entre carimbados da comp11. Comp12 zero. Nos 341 dias com noturno positivo examinados pela regra, todos têm prorrogação desativada. Incidência específica de S1 e valores exportados [nao verificado]. Anexos x_3 e x_5.

**Saída:** caso na bateria V3, pela L-035 e L-110. A lavratura do oráculo é sombra isolada do motor que paga. `app/docs/LEIS.md:85,138`; `app/docs/BACKLOG.md:1779`; `app/ponto/services/fechamento.py:1514-1555`.

Para decidir a incidência, chamar `rubricas_por_dia` e `MotorBase.calcular_noturnas` nas duas competências, por par efetivo com carimbo, pausa descontada e flag de prorrogação ativa. Comparar relógio separadamente do fator legal e somar divergências por dia, colaborador e competência, declarando erros e lacunas. `calculador/alimentacao.py:436-653`; `motor_calculo_v2.py:1109-1112`.

_6738 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
