# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 18:32** · publicado em **13/12/2026 18:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 18:32 · sessao 788b7d98378f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: executar a sonda na cópia de ensaio | onde: app/chamados/services/fio.py:1480

```python
import sys

sys.dont_write_bytecode = True

import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from importlib import import_module
from types import SimpleNamespace
from unittest.mock import patch

from django.db import DatabaseError, connection, transaction
from django.db.models import BooleanField, Case, OuterRef, Q, Value, When
from django.utils import timezone

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
UM_DIA = timedelta(days=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo):
        self.tipo = tipo


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def somente_leitura(executar, sql, params, many, contexto):
    # A transação READ ONLY também é imposta pelo PostgreSQL.
    if not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("BloqueioDeLinha")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        # Preserva a falha mesmo quando o leitor da aplicação captura Exception.
        raise FalhaDeLeitura(type(erro).__name__) from erro


def falha_registrada(_logger, _operacao, erro, **_contexto):
    # app/core/observ.py:73 — leva a falha ao resultado, sem publicar o log.
    raise FalhaDeLeitura(type(erro).__name__) from erro


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6 — lê a identidade que o juiz espera, sem inicializá-la.
    from django.contrib.auth.models import User

    try:
        return User.objects.only("pk").get(username="sistema")
    except User.DoesNotExist as erro:
        raise FalhaDeLeitura(type(erro).__name__) from erro


def observar(funcao, *args, campo=None):
    # app/chamados/juizes.py:525 e app/chamados/services/disputa_emissao.py:47
    # Os dois leitores têm except best-effort. O trace se limita ao corpo chamado.
    observado = None

    def eventos(frame, evento, arg):
        nonlocal observado
        if evento == "exception" and isinstance(arg[1], Exception):
            raise FalhaDeLeitura(type(arg[1]).__name__) from arg[1]
        if evento == "return" and campo is not None:
            observado = frame.f_locals.get(campo)
        return eventos

    def entrar(frame, evento, _arg):
        if evento == "call" and frame.f_code is funcao.__code__:
            return eventos
        return None

    anterior = sys.gettrace()
    try:
        sys.settrace(entrar)
        resposta = funcao(*args)
    finally:
        sys.settrace(anterior)
    return resposta, observado


class Contagem:
    def __init__(self):
        self.unidades = set()
        self.colabs = set()
        self.dias = set()
        self.sem_dia = set()
        self.referencias_sem_turno = set()
        self.grupos = set()

    def incluir(self, cid, dia, unidade, referencia, grupo):
        self.unidades.add(unidade)
        self.colabs.add(cid)
        if dia is None:
            self.sem_dia.add(unidade)
            if referencia is not None:
                self.referencias_sem_turno.add((cid, referencia))
        else:
            self.dias.add((cid, dia))
        if grupo is not None:
            self.grupos.add(grupo)

    def resumo(self, entregue):
        return {
            "unidades": len(self.unidades),
            "colaboradores_distintos": len(self.colabs),
            "colab_dias_turno_distintos": len(self.dias),
            "colab_dias_turno_em_competencia_exportada": len(self.dias) if entregue else 0,
            "unidades_sem_dia_do_turno": len(self.sem_dia),
            "colab_datas_de_referencia_sem_turno": len(self.referencias_sem_turno),
            "colab_datas_de_referencia_em_competencia_exportada": (
                len(self.referencias_sem_turno) if entregue else 0
            ),
            "grupos_indice_distintos": len(self.grupos),
        }


class Sonda:
    def __init__(self):
        from chamados.services.vigia_fio import _em_operacao
        from colaboradores.queries import empresas_visiveis
        from folha.export import competencia_entregue
        from folha.models import ExportacaoDominio, anotar_vigencia, so_vigentes
        from ponto.janelas import janela_fechamento

        # app/chamados/services/vigia_fio.py:282,556
        self.empresas = {e.pk: e for e in _em_operacao(empresas_visiveis())}
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, empresa)
            for eid, empresa in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.dados = defaultdict(Contagem)
        self.secoes = {}

        registros = ExportacaoDominio.objects.filter(
            empresa_id__in=self.empresas, mes__in=(10, 11, 12), ano=2026,
        ).only("empresa_id", "mes", "ano", "gerado_em", "invalidada_em")
        vigentes = defaultdict(list)
        for reg in so_vigentes(anotar_vigencia(list(registros))):
            vigentes[reg.empresa_id, reg.mes, reg.ano].append(reg)
        self.entregas = {
            chave: competencia_entregue(*chave, exportacoes=vigentes[chave])
            for chave in self.janelas
        }

    def secao(self, universo, *casos):
        self.secoes[universo] = casos

    def chave(self, colab, dia):
        from ponto.janelas import janela_atual

        if dia is None or colab.empresa_id not in self.empresas:
            return None
        _, fim = janela_atual(dia, self.empresas[colab.empresa_id])
        chave = (colab.empresa_id, fim.month, fim.year)
        return chave if chave in self.janelas else None

    def marcar(self, secao, colab, dia, *casos, unidade=None, referencia=None, grupo=None):
        chave = self.chave(colab, dia if dia is not None else referencia)
        if chave is None:
            return
        if unidade is None:
            unidade = (colab.pk, dia)
        for rotulo in ("universo", *casos):
            self.dados[chave, secao, rotulo].incluir(
                colab.pk, dia, unidade, referencia, grupo,
            )

    def publicar(self, item):
        if not self.janelas:
            print({"item": item, "universo": "universo vazio"}, flush=True)
            return
        for chave in sorted(self.janelas):
            eid, mes, ano = chave
            for secao, casos in self.secoes.items():
                base = {
                    "item": item, "empresa_id": eid,
                    "competencia": f"{mes:02d}/{ano}", "recorte": secao,
                }
                universo = self.dados[chave, secao, "universo"]
                entregue = self.entregas[chave]
                if not universo.unidades:
                    print({**base, "universo": "universo vazio"}, flush=True)
                    continue
                print({**base, "universo": universo.resumo(entregue)}, flush=True)
                print({
                    **base, "resultado": {
                        caso: self.dados[chave, secao, caso].resumo(entregue)
                        for caso in casos
                    },
                }, flush=True)


def perguntas(sonda):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(
        disputa__colaborador__empresa_id__in=sonda.empresas,
    )


def carregar_perguntas(qs):
    return qs.select_related(
        "disputa__colaborador__empresa", "celula",
        "chamado_destino__celula", "disputa__chamado__celula",
    ).prefetch_related("decisoes")


def envelope(sonda):
    return (
        min(ini for ini, _ in sonda.janelas.values()),
        max(fim for _, fim in sonda.janelas.values()),
    )


def bloco_1(s):
    from chamados.juizes import _celula_furada, dia_sem_trabalho
    from chamados.services.materializacao import _coberto_por_ausencia
    from colaboradores.models import Colaborador
    from ponto.catalogo.ausencias import parciais_vigentes
    from ponto.models import Ausencia
    from ponto.services.lastro import marcos_apagados
    from ponto.turnos import (
        CargaDaJanela, _pelo_efeito, _q_cobertura, cobre_parte_do_dia,
        dia_do_turno_da_celula,
    )

    sec = "parcial_vencedora_na_cobranca"
    s.secao(sec, "ambos_calam", "ambos_calam_com_prova_no_rotulo_de_ausencia",
            "a_cala_b_acusa", "a_cala_b_sem_resposta", "b_cala_a_nao")
    parciais = parciais_vigentes()
    for eid, mes, ano in s.janelas:
        ini, fim = s.janelas[eid, mes, ano]
        ids = _pelo_efeito(Ausencia.objects.filter(
            colaborador__empresa_id=eid, tipo__in=parciais,
        ), "cobranca").filter(_q_cobertura(ini, fim)).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            for data, ausencia in carga.cobertura(colab, "cobranca").items():
                if not cobre_parte_do_dia(ausencia, parciais=parciais):
                    continue
                dia = dia_do_turno_da_celula(data)
                a = _coberto_por_ausencia(colab, dia)
                b, _ = observar(_celula_furada, colab, dia.isoformat())
                casos = []
                if a and b is False:
                    casos.append("ambos_calam")
                    cel = carga.celula(colab.pk, data)
                    if (
                        cel is not None and cel.trabalha is not False
                        and (cel.ata or {}).get("tipo_dia") == "ausencia"
                        and dia_sem_trabalho(cel)
                        and marcos_apagados(cel, incluir_sem_par=True, apenas_apagados=True)
                    ):
                        casos.append("ambos_calam_com_prova_no_rotulo_de_ausencia")
                if a and b is True:
                    casos.append("a_cala_b_acusa")
                if a and b is None:
                    casos.append("a_cala_b_sem_resposta")
                if not a and b is False:
                    casos.append("b_cala_a_nao")
                s.marcar(sec, colab, dia, *casos)


def bloco_2(s):
    from chamados.catalogo.query import texto_pergunta_com_data
    from chamados.juizes import ausencia_parcial_cobra_o_resto
    from chamados.models import DisputaSupervisao
    from chamados.services.disputa_emissao import MOTIVOS_DATADOS_SET, _data_furo_da_grade
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia
    from escala.services.leitor_celula import grade_da_celula
    from folha.causas import classificar_causa
    from ponto.services.fechamento import vinculo_de_referencia
    from ponto.turnos import CargaDaJanela, dia_do_turno_da_celula
    from relatorios.furos import contagem_de_marcos, marcos_apagados

    s.secao("causa", "omite_previsto", "omite_furo_nominal", "muda_causa",
            "furo_sem_marco_nominal_na_grade")
    s.secao("emissao_sem_data", "leitor_sem_data", "leitor_devolve_dia")
    parciais_com_furo = defaultdict(set)
    for chave, (ini, fim) in s.janelas.items():
        eid, _, _ = chave
        ids = CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=(ini, fim),
            ata__cobertura_parcial=True,
        ).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            cels = carga.celulas_de(colab.pk, ini, fim)
            escalas = carga.vinculos_de(colab.pk)
            grade = grade_da_celula(
                colab, ini, fim, celulas={d: c for (_, d), c in cels.items()},
                escalas=escalas,
            )
            if grade["isento_ponto"]:
                continue
            esc = vinculo_de_referencia(colab.pk, ini, fim, escalas, cels)
            regua = {"classe": getattr(esc, "regua_classe", "") or ""}
            atual = classificar_causa(grade, regua=regua)
            for i, linha in enumerate(grade["dias"]):
                if not ausencia_parcial_cobra_o_resto(linha):
                    continue
                dia = dia_do_turno_da_celula(linha["data"])
                _, furados = contagem_de_marcos(linha)
                if furados:
                    parciais_com_furo[colab.pk].add(dia)
                # Mede a sensibilidade do classificador ao rótulo com o resto da grade intacto.
                dias = list(grade["dias"])
                dias[i] = dict(linha, tipo_dia="trabalho")
                contraste = classificar_causa(dict(grade, dias=dias), regua=regua)
                casos = []
                if contraste["dias_previstos"] > atual["dias_previstos"]:
                    casos.append("omite_previsto")
                if contraste["dias_furo"] > atual["dias_furo"] and marcos_apagados(
                    linha["celulas"], linha["marcos"],
                ):
                    casos.append("omite_furo_nominal")
                if contraste["causa"] != atual["causa"]:
                    casos.append("muda_causa")
                if furados and not marcos_apagados(linha["celulas"], linha["marcos"]):
                    casos.append("furo_sem_marco_nominal_na_grade")
                s.marcar("causa", colab, dia, *casos)

    disputas = DisputaSupervisao.objects.filter(
        colaborador_id__in=parciais_com_furo,
    ).select_related("colaborador__empresa", "chamado")
    for disputa in disputas.iterator(chunk_size=500):
        motivos = [
            motivo for motivo in set(disputa.motivos or ()) & MOTIVOS_DATADOS_SET
            if texto_pergunta_com_data(motivo, disputa.contexto) is None
        ]
        if not motivos:
            continue
        resposta, dia = observar(_data_furo_da_grade, disputa, campo="ref")
        if dia not in parciais_com_furo[disputa.colaborador_id]:
            continue
        caso = "leitor_sem_data" if resposta is None else "leitor_devolve_dia"
        for motivo in motivos:
            s.marcar("emissao_sem_data", disputa.colaborador, dia, caso,
                     unidade=(disputa.pk, motivo))


def bloco_3(s):
    from chamados.management.commands.backfill_decisoes_pergunta import admin_decidiu_sem_ato
    from chamados.models import PerguntaDisputa
    from chamados.services.fio import perguntas_sobre_batida_retratada

    s.secao("retratadas", "admin_sem_ato")
    s.secao("familia_do_indice", "em_grupo_duplicado", "grupo_pre_horizonte",
            "grupo_misto", "grupo_colide_0053", "grupo_com_linha_sem_referencia",
            "em_grupo_duplicado_e_admin_sem_ato")
    migracao = import_module("chamados.migrations.0053_pergunta_unica_por_familia")
    indice = next(c for c in PerguntaDisputa._meta.constraints
                  if c.name == "pergunta_unica_por_episodio")
    retratadas = perguntas_sobre_batida_retratada()["pks"]
    sem_ato = set(admin_decidiu_sem_ato(pks=retratadas))
    linhas = list(perguntas(s).filter(pk__in=retratadas)
                  .select_related("disputa__colaborador__empresa").annotate(
                      elegivel_0053=Case(When(indice.condition, then=Value(True)),
                                          default=Value(False), output_field=BooleanField()),
                  ))
    grupos = defaultdict(list)
    for p in linhas:
        s.marcar("retratadas", p.disputa.colaborador, None,
                 *(("admin_sem_ato",) if p.pk in sem_ato else ()),
                 unidade=p.pk, referencia=p.data_evento)
        if p.motivo in migracao.MOTIVOS_BATIDA:
            grupos[p.batida_origem_id, p.motivo].append(p)

    for chave, membros in grupos.items():
        elegiveis = sum(p.elegivel_0053 for p in membros)
        pre = sum(p.data_evento is not None and p.data_evento < migracao.HORIZONTE_DO_FATO
                  for p in membros)
        grupo_casos = []
        if len(membros) > 1:
            grupo_casos.append("em_grupo_duplicado")
            if pre == len(membros):
                grupo_casos.append("grupo_pre_horizonte")
            if pre and elegiveis:
                grupo_casos.append("grupo_misto")
            if elegiveis >= 2:
                grupo_casos.append("grupo_colide_0053")
            if any(p.data_evento is None for p in membros):
                grupo_casos.append("grupo_com_linha_sem_referencia")
        for p in membros:
            casos = list(grupo_casos)
            if grupo_casos and p.pk in sem_ato:
                casos.append("em_grupo_duplicado_e_admin_sem_ato")
            s.marcar("familia_do_indice", p.disputa.colaborador, None, *casos,
                     unidade=p.pk, referencia=p.data_evento, grupo=chave)


def bloco_4(s):
    from chamados.juizes import perguntas_corrigiveis, q_respondida_com_texto
    from chamados.models import DisputaSupervisao
    from ponto.turnos import batidas_apuraveis

    sec = "respondidas_com_origem_fora_da_apuracao"
    s.secao(sec, "corrigiveis", "corrigiveis_conversa")
    candidatas = perguntas(s).filter(
        q_respondida_com_texto(), data_evento__range=envelope(s),
        batida_origem__isnull=False,
    ).exclude(batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"))
    por_disputa = defaultdict(list)
    for p in candidatas.select_related("disputa__colaborador__empresa").iterator(chunk_size=500):
        if s.chave(p.disputa.colaborador, p.data_evento):
            por_disputa[p.disputa_id].append(p)
    for disputa in DisputaSupervisao.objects.filter(pk__in=por_disputa):
        corrigiveis = set(perguntas_corrigiveis(disputa).values_list("pk", flat=True))
        for p in por_disputa[disputa.pk]:
            casos = []
            if p.pk in corrigiveis:
                casos.append("corrigiveis")
                if p.conversa:
                    casos.append("corrigiveis_conversa")
            s.marcar(sec, p.disputa.colaborador, None, *casos,
                     unidade=p.pk, referencia=p.data_evento)


def bloco_5(s):
    from chamados.catalogo.motor import VIVOS
    from chamados.reconciliador import no_ato_de_aprovar, retencao_da_retratacao
    from ponto.models import Justificativa
    from ponto.turnos import dia_do_turno_da_celula

    sec = "justificativas_aprovadas"
    s.secao(sec, "sem_autor", "sem_instante", "sem_autor_ou_instante", "origem_viva",
            "sem_autor_ou_instante_e_origem_viva", "origem_viva_retida",
            "origem_viva_sem_retencao_nesse_leitor")
    qs = Justificativa.objects.filter(
        colaborador__empresa_id__in=s.empresas, status="aprovada",
        data_turno__range=envelope(s),
    ).select_related("colaborador__empresa", "chamado_origem")
    for j in qs.iterator(chunk_size=500):
        colab = j.colaborador
        dia = dia_do_turno_da_celula(j.data_turno)
        if not s.chave(colab, dia):
            continue
        casos = []
        if j.aprovada_por_id is None:
            casos.append("sem_autor")
        if j.aprovada_em is None:
            casos.append("sem_instante")
        sem_trilha = bool(casos)
        if sem_trilha:
            casos.append("sem_autor_ou_instante")
        ch = j.chamado_origem
        if ch is not None and ch.status_local in VIVOS:
            casos.append("origem_viva")
            if sem_trilha:
                casos.append("sem_autor_ou_instante_e_origem_viva")
            with no_ato_de_aprovar(j.pk):
                retida = retencao_da_retratacao(ch)
            casos.append("origem_viva_retida" if retida else
                         "origem_viva_sem_retencao_nesse_leitor")
      

[truncado em 20000 de 40191 caracteres]

## 13/12 18:30 · sessao 6f06fbbb604c · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte, os REDs e os mutantes no PostgreSQL, seguido da verificação pelo opus | onde: app/ponto/services/ausencia.py:704

Verde no Ruff 0.17.4 nos dois arquivos alterados. Usei a versão disponível no cache local. A versão 0.16.4 fixada em `app/requirements.txt:34` ficou [nao verificado].

- **D1** `_lancar_ausencia` limpa o upload novo se uma exceção escapar da trilha ou do acordador, inclusive do SELECT do teto. A limpeza compara com o nome anterior e relança a exceção original. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:278`, `app/ponto/services/ausencia.py:663`, `app/ponto/services/ausencia.py:690`.
- **D2** O `atomic` de `criar_ausencia` desfaz o INSERT na porta genérica e também no INSS, que abre outro `atomic` na view. O espelho de férias pula o `atomic` da porta e pode chegar à cauda com o INSERT confirmado. A guarda exclui esse caminho da limpeza. `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:707`, `app/ponto/services/ausencia.py:1557`, `app/ponto/views.py:2628`.
- **D3** A limpeza por commit recusado mantém a guarda existente. Na falha de cauda, `_lancar_ausencia` relança antes de devolver a linha. `linha` fica `None` na porta e `ausencia` fica `None` na view, evitando uma segunda tentativa de apagar. `app/ponto/services/ausencia.py:429`, `app/ponto/services/ausencia.py:443`, `app/ponto/services/ausencia.py:450`, `app/ponto/views.py:2623`, `app/ponto/views.py:2655`.
- **D4** As consultas e a escrita da Pauta passam pelo savepoint próprio. A falha retorna `False` após registrar o erro fora do savepoint, preservando a transição do item e a contagem esperada de `vencidos=1, pautas=0`. `app/ponto/services/ausencia.py:1323`, `app/ponto/services/ausencia.py:1357`, `app/ponto/services/ausencia.py:1408`, `app/ponto/services/ausencia.py:1430`.
- **D5** A ordem das travas, o dry, os textos e a contagem normal seguem os caminhos existentes. A única captura nova limpa o upload e relança. `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1323`, `app/ponto/services/ausencia.py:1413`.
- **D6** Cinco testes com relógio fixo injetam `22012` pelo `execute_wrapper`. Cobrem a porta genérica, a view do INSS, o anexo antigo homônimo e as duas consultas da Pauta. Os casos do cron leem a transição de novo após o ato e conferem a cobrança da linha seguinte na mesma rodada. `app/ponto/tests/test_lost_update_ausencia_c10.py:25`, `app/ponto/tests/test_lost_update_ausencia_c10.py:34`, `app/ponto/tests/test_lost_update_ausencia_c10.py:69`, `app/ponto/tests/test_lost_update_ausencia_c10.py:105`.
- **D7** Os dois patches abaixo passaram em `git apply --check`, a partir de `app/`. Os motivos de falha são previstos por leitura. Execução PostgreSQL da suíte, dos REDs e dos mutantes, certificação e identidade Git da base [nao verificado]. `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1408`.

**Mutante D1.** Remove a limpeza da cauda. Os testes da porta genérica, do INSS e do anexo homônimo devem falhar na listagem do storage. O INSERT é desfeito e o PDF novo fica na pasta. `app/ponto/tests/test_lost_update_ausencia_c10.py:69`, `app/ponto/tests/test_lost_update_ausencia_c10.py:75`, `app/ponto/tests/test_lost_update_ausencia_c10.py:91`.

```diff
--- a/ponto/services/ausencia.py
+++ b/ponto/services/ausencia.py
@@ -705,7 +705,4 @@
         a._criada = True
     except Exception:
-        # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
-        if agendamento_ferias is None:
-            _apagar_anexo_escrito_agora(a, _nome_antes)
         raise
     return a
```

**Mutante D4.** Retira o savepoint da Pauta. Os dois testes do cron devem falhar na releitura da vencida. O erro SQL aborta a transação do item e a linha continua em `aguardando_documento`, apesar de o resultado contar um vencimento. `app/ponto/tests/test_lost_update_ausencia_c10.py:117`, `app/ponto/tests/test_lost_update_ausencia_c10.py:124`, `app/ponto/tests/test_lost_update_ausencia_c10.py:127`.

```diff
--- a/ponto/services/ausencia.py
+++ b/ponto/services/ausencia.py
@@ -1408,3 +1408,3 @@
-        with transaction.atomic():
+        with nullcontext():
             if _pauta_aberta_do_a4(ausencia).exists():
                 return False
```

## 13/12 18:28 · sessao a145c1417f30 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: verde | proximo: aguardar o pouso da habilitação da pétrea e usar a primeira vaga Codex de ferramenta elegível | onde: CLAUDE.md:303 [nao verificado]

1. **Sítios conferidos.** `disjuntor.py:30` e `:32` descrevem a regra atual, `:2726` lê a cota, `:2837` abre a porta do Stop e `statusline_cota.py:6` identifica o escritor único. `escada` é a decisão comum: Agent novo e Stop chamam a mesma função. `bin/disjuntor.py:2803–2817,2837–2839`

2. **O corte abre uma exceção expressa ao item 1 da F1 v2:** a escada arma em 98%, sem restaurar as faixas antigas. Li “próxima vaga” como primeira vaga com o pré-requisito pousado, conforme a regra da fila. A recusa ainda registrada em LEIS.md é coerente com a transição da pétrea. O literal da F1 v2 está [nao verificado]. `x_aval.txt:2,5`, `bin/disjuntor.py:30–34`, `app/docs/LEIS.md:149`, `app/docs/CORTES.md:681–682`, `.claude/skills/fila-e-dossie/SKILL.md:15–18`

3. **O Codex constrói o disjuntor e o selo.** Ambos estão na JUIZ-FECHADA. É mão única, com opus final completo e `APROVA-DIFF` antes do merge. A frase que governa a espera é “parte entregue ao Codex em obra nova espera esse pouso como pre-requisito (DEPENDENCIA-PUXA).” O wrapper da cópia ainda recusa o diff. `bin/codex_pergunta.sh:297–302,355–366`, `bin/tests/test_disjuntor.sh:31`, `CLAUDE.md:297–305`

4. **Selo.** Inverta a expectativa de Agent e Stop a 99% e cubra as duas portas com 97% passa, 98% arma e ilegível passa com aviso. No AST, permita `ler_cota` só em `escada`. Exercite `freio-religado-agent` e `b4-aviso-calado` a 97%. Preserve as bordas antigas, a escada pela palavra, Codex a 99% com orçamento estourado e os mutantes `freio-religado-codex` e `freio-religado-estado`. `x_aval.txt:4–5`, `bin/tests/test_disjuntor.sh:507–514,551–563,581–627,2009–2014`

5. **Retomada.** Com o handoff válido, o B4 encerra o turno em silêncio. O clear documentado exige `! CLEAR`, `rc_sem_colher` lista pendências e a ACORDA dispara passos mecânicos. O keepalive respeita `PAREI` quando o vê no painel. O comportamento efetivo dos scripts externos do host está [nao verificado]. Com o corte, a cota anterior ≥98% mantém a escada armada até uma gravação válida abaixo de 98% ou até o reset semanal invalidá-la. O `session_id` é só forense. `bin/disjuntor.py:2710–2729,2852–2856`, `bin/statusline_cota.py:8–13,45–54`, `bin/hook_stop_fila1.py:144–150,1875–1877`, `app/docs/PROMPTS.md:3275`, `bin/rc_sem_colher.py:901–926`, `bin/acorda.py:2–14`, `bin/keepalive.sh:5–8`, `app/config/crons.py:345–347`

## 13/12 18:28 · sessao 5af5b2019324 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 11 | fila 5 | proximo: corrigir os bloqueios e repetir os casos pelas portas do mensal | onde: app/ponto/adaptador_motor.py:176

Conferi os fontes da cópia e usei o diff anexado para comparar com a main. A cópia veio sem metadados Git. Onde o diff não dá a origem do defeito, marquei `[nao verificado]`. As reproduções citadas rodaram em memória, com as fronteiras de banco substituídas. Ocorrência e valores gravados em produção `[nao verificado]`. `z1_diff_motor.patch:1` · `x_emenda_v3.txt:1`

## BLOQUEIO

1. **Partido — dois pares recebem crédito pelo mesmo trecho.** Reproduzi com escala `08:00–17:00`, intervalo `11:00–14:00` e marcas `06:45 E, 11:30 S, 11:45 S, 20:30 S`. O mensal creditou **825 min** ao envelope `1/4` e mais **210 min** ao fragmento `1/2`, com **75 min de antecipação pendente em ambos**. O adaptador só procura fragmentos contidos nos envelopes com blocos, e o veto mensal exige o vínculo que o adaptador deixou de registrar. A obra introduziu esse caminho pela segunda receita. As marcas têm produtor em `registrar_batida` e chegam pelo fechamento. O mensal soma o trabalhado duplicado e a lavra recebe os dois períodos. Efeito em exportada `[nao verificado]`. `app/ponto/adaptador_motor.py:132` · `app/ponto/adaptador_motor.py:176` · `app/ponto/motor_calculo_v2.py:2710` · `app/ponto/registro_batida.py:187` · `app/ponto/services/fechamento.py:414` · `app/ponto/services/dia_pago.py:213` · `z1_diff_motor.patch:1`

2. **Fecho posicional — um lote admitido pela porta interrompe a apuração.** Na mesma escala, `09:00 E, 10:45 E, 11:00 S, 13:30 S` reproduziu `StopIteration` no juiz. O fecho escolhe a última marca e exige, com `next()` sem reserva, que ela seja a única marca de um turno. A porta de batida admite marcas nesses intervalos, inclusive pela via humana quando há colisão de tipo oposto. O fechamento chama o juiz antes do trecho que captura erro por colaborador. O defeito interrompe a apuração antes do aviso e da lavra do colaborador. Gravação errada ou efeito em exportada `[nao verificado]`. Origem na main `[nao verificado]`. `app/ponto/turnos.py:1546` · `app/ponto/turnos.py:1555` · `app/ponto/registro_batida.py:171` · `app/ponto/registro_batida.py:213` · `app/ponto/services/fechamento.py:977` · `app/ponto/services/fechamento.py:1100`

3. **Intermitente — C9 muda a compatibilidade expressa com a main.** Com DNA `19:00–07:00`, janela ativa, `19:00 E / 11:15 S` e sem decisão, a cópia publicou **975 min trabalhados**, dos quais **255 min de cauda**, e HE zero. No corpo removido da main, o Intermitente seguia o corte da saída no marco, que dá **720 min** nessa geometria. A obra passou a restaurar a saída bruta quando recebe C9, inclusive no Intermitente. Cadastro com marcos e batidas são os produtores. A diferença entra no trabalhado mensal e na lavra. Efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2886` · `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `app/escala/models.py:1128` · `app/ponto/services/fechamento.py:1224` · `app/docs/PROMPTS.md:3160` · `z1_diff_motor.patch:1`

4. **12x36 — a versão antiga mantém o agrupamento antigo, mas mudou a HE do par.** Reproduzi em **20/10**, com versão abaixo de 6, escala `08:00–16:00`, par `07:30–11:30`, previsto 480 e decisão `sim`. A cópia publicou **30 min de HE**. O corpo da main pagava o excedente positivo sobre o previsto, que nesse caso era zero. A obra acrescentou o piso pela cauda autorizada também ao ramo antigo. A decisão pode vir da porta de HE, e o fechamento escreve a rubrica. O corte de agrupamento em 11 existe nos dois ramos da fábrica. O exemplo prova mudança na regra antiga da comp. 10. Ocorrência nas comps. 08 e 09 e efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:437` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/services/cartorio.py:165` · `app/ponto/portas/he.py:178` · `app/ponto/services/fechamento.py:1225` · `z1_diff_motor.patch:1`

5. **Comercial e Partido diário — a ponta autorizada tem dono, mas o excedente da base pode cair num par sem minutos suficientes.** No Comercial, reproduzi pares de **540 e 30 min**, previsto 480 e HE diária 90. O escritor pôs as **90 min de HE no par de 30**, manteve os **540 min** do primeiro na contribuição ao banco e publicou contribuição de **−60 min** no segundo. O total isolado fecha em 480 min de banco, mas a atribuição financeira por par fica errada. O lançamento no último par é legado documentado. A obra criou a publicação da contribuição por par com esse lançamento e o Partido diário chama o mesmo escritor. O produtor é o mensal com mais de um par no dia. Diferença no total desse exemplo ou em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/motor_calculo_v2.py:3825` · `app/ponto/calculador/periodo.py:566` · `z1_diff_motor.patch:1`

6. **Feriado com troca confirmada — a prioridade está invertida em relação ao corte dado nesta verificação.** O motor testa a troca antes da herança `< 6 h`. O teste fixa essa prioridade para `20:00–00:00` seguido de `05:00–09:00`. Pelo corte dado, o segundo par herda o feriado também na troca. A prioridade da troca já estava no trecho removido da main e foi mantida pela obra. A montagem real produz os dois juízos da virada. A ordem muda o dia que governa a dobra e pode mudar o dinheiro gravado. Efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2809` · `app/ponto/tests/test_par_pelo_turno_p1.py:442` · `app/ponto/services/fechamento.py:350` · `app/ponto/motor_calculo_v2.py:3771` · `z1_diff_motor.patch:1`

7. **Foto de HE — correta dentro de uma chamada, tardia na virada e repetida no fechamento por fatias.** `calcular_mes` lê antes do seu próprio juiz. Na porta real, `apurar_por_fatia` já chamou o juiz dos dois vínculos da virada e só depois chama `calcular_mes`. Cada fatia roda um motor e pode tirar outra foto. Uma decisão gravada entre essas etapas pode entrar na mesma passagem do mensal, contrariando a foto única no início. A main lia sob demanda. A obra moveu a leitura, mas deixou esse produtor fora do selo da c42. O caminho pode misturar duas fotografias na mesma gravação. Ocorrência da corrida em produção e efeito em exportada `[nao verificado]`. `app/ponto/services/fechamento.py:343` · `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:414` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/motor_calculo_v2.py:2700` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:33` · `z1_diff_motor.patch:1`

8. **Comercial — a segunda passada de DSR dá veredito em semana com decisão de HE desconhecida.** Reproduzi falha da consulta com o par em `nao_sei`, aviso emitido e **uma semana de DSR OK**. O laço base pula a semana por falha do previsto ou da HE. O Comercial zera os contadores e refaz o DSR, pulando somente falha do previsto. A guarda para falha de HE foi introduzida na obra e ficou incompleta nesse segundo escritor. O fechamento aberto com aviso preserva o gravado, mas o resultado do motor já carrega o veredito contraditório. O efeito financeiro isolado em exportada fica `[nao verificado]`. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3165` · `app/ponto/motor_calculo_v2.py:3871` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1195` · `z1_diff_motor.patch:1`

9. **O85 — o segundo motor perde o próprio “não sei”.** O fechamento coleta os avisos do motor das fatias, decide se preserva a lavra e só depois roda o motor para dias órfãos de vínculo. Deste segundo resultado, lê os períodos e descarta as anomalias. Em feriado sem previsto, uma falha da foto pode bloquear o par, devolver trabalhado zero e produzir aviso no segundo motor. O fechamento consome o zero sem receber o aviso. O produtor é o próprio mensal para batida fora dos dias cobertos. O O85 é legado. A perda do novo estado `nao_sei` é da obra. O caminho pode gravar trabalhado menor em silêncio. Efeito em exportada `[nao verificado]`. `app/ponto/services/fechamento.py:983` · `app/ponto/services/fechamento.py:1025` · `app/ponto/services/fechamento.py:1060` · `app/ponto/services/fechamento.py:1071` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1776`

10. **Falha ao buscar a empresa aborta antes do tratamento de “não sei”.** A busca da empresa roda antes do savepoint da foto e antes do tratamento por colaborador. O vínculo da porta do espelho pode chegar com a relação de colaborador e empresa ainda por carregar. A main capturava essa exceção e desativava a janela. A obra retirou a captura e antecipou a busca, deixando a falha subir sem publicar a linha com aviso. O efeito direto é interrupção da apuração. Dinheiro errado ou efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1615` · `app/ponto/motor_calculo_v2.py:1635` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `app/ponto/services/fechamento.py:977` · `z1_diff_motor.patch:1`

11. **Exportada fora da guarda — a porta genérica deixa o motivo vazio passar e o mensal pode substituir totais parciais.** O comando com `--apply` omite o argumento quando vazio. O serviço registra “sem motivo declarado” e segue. A guarda da 09 continua no código. Para exportada fora dela, a obra exclui o caso da preservação da lavra quando há aviso, e o serviço segue até a gravação dos totais. O efeito demonstrado pela árvore é sobre o **gravado da competência**, por essa porta genérica. Substituição do TXT emitido `[nao verificado]`. A origem da aceitação de motivo vazio na main fica `[nao verificado]`. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:743` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1225` · `app/ponto/services/fechamento.py:1423` · `x_avais_2207_0015_0115.txt:3`

## FILA

1. **Semanal.** Em memória, cinco jornadas de 600 min no Partido `semanal_44` publicaram **360 min de HE50** e **zero de reflexo DSR**. O laço do DSR roda antes do escritor da HE semanal, que põe o excedente no último par da semana. A origem na main fica `[nao verificado]`. A árvore mostra a fábrica com régua `relogio` ou `legais`. Produtor de `semanal_44` nas portas de produção e efeito em gravação ou exportada `[nao verificado]`. `app/core/regua_cct.py:40` · `app/core/regua_cct.py:378` · `app/core/regua_cct.py:464` · `app/ponto/motor_calculo_v2.py:3082` · `app/ponto/motor_calculo_v2.py:3165` · `app/ponto/motor_calculo_v2.py:3619`

2. **Deduplicação.** Com identidades estáveis e distintas, o filtro atual ordena por instante e identidade. A main retinha a primeira recebida no empate. O filtro conserva a alternância estrita e a marca a `3:00`, corta a de mesmo tipo a `2:59` sem oposta retida entre as duas e derruba uma das duas simultâneas do mesmo tipo. A porta normal e a chave do banco impedem duas marcas do mesmo colaborador no mesmo instante. A porta aceita mesmo tipo depois de 60 s, então uma marca entre `1:00` e `3:00` pode chegar e cair **antes** de a ata atribuir o papel. Esse corte pelo tipo gravado já existia na main. Que uma marca descartada fosse legítima, que uma retida fosse eco e que isso tenha gravado dinheiro errado ou mexido em exportada fica `[nao verificado]`. `app/ponto/models.py:109` · `app/ponto/registro_batida.py:187` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1082` · `app/ponto/tests/test_par_pelo_turno_he_c32.py:24` · `z1_diff_motor.patch:1`

3. **Valores de reserva.** O Comercial ainda começa pelo limite de **480 min** e engole exceção da leitura de marcos. Há também a reserva pela jornada do template quando `_jornada_do_dia` recebe ausência sem falha registrada, e o leitor do intervalo cadastrado captura erro e tenta outros campos. O fallback do template consta na main do anexo. Origem dos outros dois e reprodução com dado ausente por porta de produção `[nao verificado]`. O fallback comercial é executável no caminho que calcula HE. Diferença efetivamente gravada ou em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1512` · `app/ponto/motor_calculo_v2.py:3800` · `app/ponto/motor_calculo_v2.py:3825` · `app/ponto/juiz_batida.py:159` · `z1_diff_motor.patch:1`

4. **Sombra — cotejo de HE perdido no dia de trabalho com C9 e cauda autorizada positiva.** A c40 passa a somar **as cinco rubricas de HE de todos os pares de trabalho daquele dia**, inclusive os pares sem C9. Na regra, isso pula o cálculo independente de limite, excedente, faixas, dobra e split de HE noturna, e remove os respectivos estados sem decisão. Intra, noturno trabalhado e pontualidade ainda passam pela regra. A folga que retorna antes desse ponto segue a partição de FT. Nos demais dias, o `else` mantém a conta legada local, mas a sombra inteira pode mudar porque a função compartilhada de noturno passou a medir a união das janelas. Identidade integral com os dois arquivos da main `[nao verificado]`. Os produtores são o fechamento da sombra e o DIFF. Escreve a versão `oraculo`; a lavra `motor` vem antes, e a falha da sombra fica registrada no savepoint próprio. Alteração em dinheiro oficial ou TXT emitido `[nao verificado]`. `app/ponto/calculador/alimentacao.py:413` · `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:777` · `app/ponto/calculador/regras.py:845` · `app/ponto/calculador/regras.py:886` · `app/ponto/calculador/regras.py:969` · `app/ponto/motor_calculo_v2.py:122` · `app/ponto/services/fechamento.py:1508` · `app/ponto/services/fechamento.py:1527` · `app/ponto/services/fechamento.py:1563` · `app/ponto/management/commands/diff_calculador.py:416`

5. **`reler` — a c40 também zera HE de folga-feriado autorizada sem C9.** Reproduzi uma folga-feriado Comercial com `sim` e **480 min** trabalhados. Antes da releitura, os campos davam **480/480/True**. Depois, **0/0/False**, com as **8 h de FT** intactas. A janela comum pula a FT, e o `sim` da folga sai sem criar a medida que a nova exceção da zeragem procura. A c40 testa a exceção do C9 autorizado. Os chamadores encontrados são de teste, incluindo a bateria e o controle c40. A sombra real chama `rubricas_por_dia`, e a dobra de FT sem C9 na lavra usa o trabalhado e a partição de FT. Produtor em porta de produção para essa mutação, dinheiro oficial errado e efeito em exportada `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1736` · `app/ponto/motor_calculo_v2.py:1832` · `app/ponto/calculador/periodo.py:826` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/tests/test_o280_bateria_da_lei.py:165` · `app/ponto/services/fechamento.py:1535` · `app/ponto/services/dia_pago.py:151` · `x_entrega_c40.md:1`

## Fecho dos invariantes

- **Partição, crédito único e dono da HE.** O escritor da partição é compartilhado por 12x36, 24x48 e Intermitente, com chamadas próprias no Comercial e no Partido. O Partido fura o crédito único no bloqueio 1. O Intermitente conserva ainda um recorte legado que pode incluir distância anterior à entrada, fora da soma dos trechos. No 12x36 por jornada, a faixa é imputada par a par. No Comercial e no Partido diário, a autorização fica no par da ponta, com o furo do excedente descrito no bloqueio 5. No semanal o excedente vai ao último par da semana. Garantia universal nas seis famílias `[nao verificado]`. `app/ponto/motor_calculo_v2.py:2059` · `app/ponto/motor_calculo_v2.py:2137` · `app/ponto/motor_calculo_v2.py:3314` · `app/ponto/motor_calculo_v2.py:3379` · `app/ponto/motor_calculo_v2.py:3627` · `app/ponto/motor_calculo_v2.py:3670` · `app/ponto/motor_calculo_v2.py:3948`
- **Juiz, dia e intervalo.** A geometria principal continua em `parear_turnos`. O Partido roda o mesmo juiz com outra receita, que pode fornecer dia e pausa vazia para um par ausente na primeira, como mostra o bloqueio 1. No laço mensal, par sem identidade julgada vira aviso sem data. O teste de data civil na cobertura do Partido é uma condição de herança, e o dia civil usado para escolher batidas de borda é seleção de entrada. A indenização segue sem leitura da flag, inclusive para pausa não batida, comportamento já presente na main. O aval de 01:15 mantém a flag adiada e remete essa regra a INTERVALO. Pausa batida a menor tem regra própria no complemento da L-031. `app/ponto/motor_calculo_v2.py:608` · `app/ponto/adaptador_motor.py:183` · `app/ponto/motor_calculo_v2.py:2775` · `app/ponto/motor_calculo_v2.py:2790` · `app/ponto/services/fechamento.py:252` · `app/ponto/motor_calculo_v2.py:2233` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `x_avais_2207_0015_0115.txt:3` · `z1_diff_motor.patch:1`
- **Limite e reuso da foto.** Dentro de `calcular_mes`, a vigência da janela tem só limite inferior, e o laço financeiro descarta dias julgados fora da apuração. Uma janela ativa em dia efetivamente calculado passa na guarda da borda. O `SELECT` filtra por colaborador e estado, sem recorte por data. Cada chamada limpa foto, erro, empresa e indicadores de leitura. Fora dela, o censo encontrou `montar_periodos` para geometria. A consulta avulsa com dia e janela alimentados pode chegar a `None` sem foto, mas produtor financeiro dessa chamada avulsa `[nao verificado]`. A exceção do `SELECT` retorna `desconhecida`, distinta de `nao`, e publica aviso por dia consultado. Os bloqueios 7 a 10 descrevem onde essa garantia deixa de chegar ao consumidor. `app/ponto/motor_calculo_v2.py:1623` · `app/ponto/motor_calculo_v2.py:1643` · `app/ponto/motor_calculo_v2.py:1651` · `app/ponto/motor_calculo_v2.py:2615` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2851` · `app/ponto/selecao_periodo.py:37`
- **Dia sem veredito e C9.** O caminho principal do fechamento aberto conserva a linha e a lavra anterior, grava o aviso e a porta do TXT tem o veto de `par_nao_medido`. O C9 retido mantém sua contribuição de trabalhado, pois a HE automática é zerada antes do cálculo dessa contribuição. A suíte integral, o DIFF da frota e a leitura final ficam para os portões posteriores. `app/ponto/services/fechamento.py:1195` · `app/folha/porta_export.py:1502` · `app/ponto/motor_calculo_v2.py:1662` · `app/ponto/motor_calculo_v2.py:3175` · `x_aval.txt:1` · `x_aval_motor_2130.txt:1`

## 13/12 18:27 · sessao a1aab5ca23e7 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda a suíte HTTP, o RED na base e os mutantes | onde: app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:27

O aviso mostra o posto gravado no cadastro e o posto do vínculo que responde pelo dia. O painel de postos usa `fetch` e insere apenas o corpo da resposta. Por isso, o aviso também aparece no fragmento devolvido a esse painel. `app/colaboradores/services/aviso_posto.py:4`, `app/templates/colaboradores/postos.html:96`, `app/colaboradores/views.py:637`

### Decisões e RED esperado

| Decisão | Implementação e falha esperada |
|---|---|
| D1 | O serviço chama `vinculo_do_dia_carregado(colaborador, hoje)`. Na base, a troca fica sem aviso. O mutante escolhe o vínculo mais recente em B e omite o aviso que deveria informar A, posto da geradora da célula. `app/colaboradores/services/aviso_posto.py:6`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:92` |
| D2 | O texto distingue cadastro em B e cadastro sem posto. Na base, falta o texto nos dois casos. O mutante apaga a primeira frase e falha na comparação da mensagem completa. `app/colaboradores/services/aviso_posto.py:10`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146` |
| D3 | Posto igual, ausência de vínculo e vínculo sem posto deixam a resposta sem aviso. Os três testes incluem uma troca divergente de controle, que acusa a falta do aviso na base. O mutante emite aviso indevido nos casos que deveriam ficar silenciosos. O caso sem posto usa um substituto do carregador porque o FK é obrigatório. `app/colaboradores/services/aviso_posto.py:7`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:105`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:120`, `app/escala/models.py:1001` |
| D4 | `resposta_acao` recebe o aviso após a confirmação. A renderização HTMX usa `showToast` com `info`, que fica fora dos tipos de recusa. Os casos HTTP acusam a falta do aviso na base e no mutante que o retira das quatro portas. `app/colaboradores/views.py:382`, `app/colaboradores/views.py:637`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`, `app/core/respostas.py:172`, `app/core/recusa_critica.py:34`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139` |
| D5 | Cada porta usa uma leitura de `timezone.localdate()` para o aviso e consulta o vínculo depois do `atomic`. `vincular_posto` reutiliza a data do histórico. O teste congela o relógio em um instante em que São Paulo e UTC estão em dias diferentes e confere o posto e o histórico já gravados. Na base, falta a consulta. O mutante faz uma segunda leitura do relógio. `app/colaboradores/views.py:354`, `app/colaboradores/views.py:382`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:26`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:164` |
| D6 | A falha na leitura do aviso se propaga. Na base, a leitura não ocorre e o teste não recebe a exceção esperada. O mutante captura a falha e a converte em aviso vazio. Os contratos citados dispensaram edição. `app/colaboradores/views.py:357`, `app/colaboradores/views.py:382`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:189`, `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/juizes.py:1109` |
| D7 | Os testes HTTP conferem posto, empresa e histórico, incluindo a empresa de destino na transferência e o posto de origem no histórico da retirada. As três portas que já datavam o histórico com `date.today()` continuam usando essa data. Na base, os casos positivos acusam a falta do aviso. O mutante elimina o posto de origem do histórico da retirada, com o aviso ainda presente. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:64`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:153`, `app/colaboradores/views.py:687`, `app/colaboradores/views.py:712`, `app/colaboradores/views.py:1493` |

### Verificação local

Passaram os quatro testes de geolocalização, 17 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase` e cinco casos do serviço com o carregador substituído. A sintaxe dos três arquivos passou e os sete patches passaram em `git apply --check`. `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/tests/test_contract_juiz_tela.py:23`, `app/colaboradores/services/aviso_posto.py:4`

A suíte HTTP com banco, a execução do RED na base, a queda dos testes sob os mutantes e a exibição no navegador ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [nao verificado]

### Patches dos mutantes

Cada bloco pode ser aplicado separadamente com `git apply` na raiz da cópia. [nao verificado]

**D1 · Escolher o vínculo mais recente.** `app/colaboradores/services/aviso_posto.py:6`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -5,3 +5,3 @@
     """Descreve a divergência entre o cadastro gravado e o vínculo do dia."""
-    vinculo = alimentacao.vinculo_do_dia_carregado(colaborador, hoje)
+    vinculo = colaborador.escalas.order_by('-data_inicio').first()
     if vinculo is None or vinculo.posto_id is None or vinculo.posto_id == colaborador.posto_id:
```

**D2 · Apagar a primeira frase do aviso.** `app/colaboradores/services/aviso_posto.py:10`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -10,5 +10,5 @@
     if colaborador.posto_id is None:
-        cadastro = 'Cadastro sem posto.'
+        cadastro = ''
     else:
-        cadastro = f'Posto do cadastro: {colaborador.posto.nome}.'
+        cadastro = ''
     return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo.posto.nome}.'
```

**D3 · Emitir aviso nos três casos de silêncio.** `app/colaboradores/services/aviso_posto.py:7`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -7,3 +7,3 @@
     if vinculo is None or vinculo.posto_id is None or vinculo.posto_id == colaborador.posto_id:
-        return ''
+        return 'Aviso indevido.'
 
```

**D4 · Retirar o aviso das quatro portas.** `app/colaboradores/views.py:382`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,3 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    aviso = ''
     if is_htmx:
@@ -692,3 +692,3 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(colab, timezone.localdate()))
+    return painel_posto(request, pid)
 
@@ -715,3 +715,3 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(colab, timezone.localdate()))
+    return painel_posto(request, pid)
 
@@ -1503,3 +1503,3 @@
     from django.urls import reverse
-    aviso = aviso_posto(colaborador, timezone.localdate())
+    aviso = ''
     msg = f'{colaborador.nome} transferido para {novo_posto.nome}.'
```

**D5 · Ler o relógio pela segunda vez.** `app/colaboradores/views.py:382`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,3 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    aviso = aviso_posto(colaborador, timezone.localdate())
     if is_htmx:
```

**D6 · Silenciar a falha do carregador.** `app/colaboradores/views.py:382`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -381,3 +381,6 @@
         return resposta_acao(request, ok=False, msg=f'Erro: {e}', redirect_url=reverse('colaboradores:vincular'))
-    aviso = aviso_posto(colaborador, hoje)
+    try:
+        aviso = aviso_posto(colaborador, hoje)
+    except RuntimeError:
+        aviso = ''
     if is_htmx:
```

**D7 · Omitir o posto no histórico da retirada.** `app/colaboradores/views.py:712`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -711,3 +711,3 @@
         registrar_evento_de_vinculo(
-            colab, posto=posto, data=date.today(),
+            colab, posto=None, data=date.today(),
             motivo='desvinculo', obs=f'Desvinculado do posto {posto}.',
```

## 13/12 18:25 · sessao ad39a891f655 · O143 · censo · origem=Code

RESUMO: achado | proximo: preparar os REDs da lista e da pauta e definir o vencimento | onde: app/escala/services/previsto_cego.py:109

## 1. Mapa de hoje

1. **Batida → dia.** `registrar_batida` grava a marca sem exigir vínculo para o dia. `batidas_apuraveis` inclui marca pendente de DP e exclui retratada. `dia_das_batidas` responde por PK com o dia do turno que reclama a marca ou, se nenhum a reclamar, com o dia local em que ocorreu. O fechamento já tem o tratamento O85 para somar o realizado de dias descobertos quando a competência tem vínculo em outra fatia. O corte da O143 manda preservar o trabalho realizado. Rubricas e valores dos casos da sonda [nao verificado]. `app/ponto/registro_batida.py:199`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/ponto/services/fechamento.py:983`, `app/ponto/services/fechamento.py:1221`, `app/docs/BACKLOG.md:1592`
2. **Dia → dono.** `vinculo_do_dia` julga a vigência da geradora da célula e devolve `None` se ela estiver fora da vigência. Sem geradora, procura vínculo que cubra a data. `cadastro_do_dia` leva a resposta ao supra, que já emite `PREVISTO_COM_DIA_INDEFINIDO` nos ramos pertinentes. `dono_da_divergencia` responde `CADASTRO` antes de considerar paridade ou batida fora de turno. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/ponto/supra_juiz.py:162`, `app/ponto/supra_juiz.py:446`, `app/ponto/supra_juiz.py:458`, `app/ponto/management/commands/e6_oraculo.py:98`
3. **Dia → lista.** O C3 mede a competência corrente por colaborador ativo e não isento com pelo menos duas batidas apuráveis. `_causa_do_colab` encerra ao encontrar qualquer dia previsto. `medir` guarda até 20 exemplos e `_previsto_cego` monta uma assinatura sem `data`. Até quando o C3 exibe a pessoa e o motivo “nenhum vinculo cobre os dias do periodo”, `dias_na_lista` só reconhece assinaturas que nomeiam uma data. A assinatura que pôs o único dia da sonda na lista [nao verificado]. `app/escala/services/previsto_cego.py:61`, `app/escala/services/previsto_cego.py:78`, `app/escala/services/previsto_cego.py:131`, `app/escala/services/previsto_cego.py:167`, `app/escala/services/previsto_cego.py:189`, `app/escala/services/cadastro_realidade.py:703`, `app/escala/services/cadastro_realidade.py:1245`
4. **Dia → pauta.** No julgamento ou no consumo de evento, `perguntar_pela_celula` pode encaminhar ao DP uma célula passada de colaborador ativo, após as guardas de adesão e dia sem trabalho, quando `vencidos_no_instante` devolve `None`. `pauta_cadastro_sem_turno` trava por colaborador, consulta se a pendência já foi entregue e chama `pautas.services.escrever` sem `prazo`. Esse caminho depende da célula e da falta de turno previsto. `app/ponto/services/cartorio.py:1158`, `app/chamados/services/fabrica_da_celula.py:35`, `app/chamados/services/fabrica_da_celula.py:178`, `app/chamados/services/fabrica_da_celula.py:288`, `app/chamados/services/fabrica_da_celula.py:354`

**Sonda anexada.** Cada linha abaixo conta colaboradores naquela competência e pares dia-colaborador. Os anexos são a origem desses números. `x4_medida.txt:1`, `x4_medida.txt:2`, `x4_medida.txt:3`

| Empresa | Competência não exportada | Colaboradores | Dias-colaborador | Dias na lista | Dias cujo colaborador tinha outro dia previsto |
|---|---|---:|---:|---:|---:|
| 2 | 10/2026 | 4 | 13 | 0 | 13 `x4_medida.txt:1` |
| 2 | 11/2026 | 8 | 22 | 1 | 18 `x4_medida.txt:1` |
| 2 | 12/2026 | 2 | 10 | 0 | 5 `x4_medida.txt:1` |
| 3 | 10/2026 | 1 | 1 | 0 | 1 `x4_medida.txt:2` |

São **13 pessoas distintas**, **12 fora da lista** pelo campo da sonda, **45 de 46 dias-colaborador fora da lista** e **37 de 46** com outro dia previsto. As três empresas somam zero casos exportados, zero pautas de cadastro e zero batidas sem dia no mapa. A empresa 4 tem zero casos. Tranca, afastamento e desligamento por caso [nao verificado]. A cópia tem o hash no nome do diretório e veio sem metadados Git para confirmação independente [nao verificado]. `x4_medida.txt:1`, `x4_medida.txt:2`, `x4_medida.txt:3`

## 2. Censo de escritores e leitores

| Objeto | Escritores e produtores | Leitores |
|---|---|---|
| Cadastro x Realidade | `lista` monta a lista em memória. Reúne vigências, jornada, afastamento, nunca bateu e folga indefinida com as lavras de previsto cego, régua, vínculo divergente, teto, fase, motor, par relâmpago e esmeril. Para o C3, `lavrar_previsto_cego.Command.handle` é quem grava o `MetricaSnapshot`, no cron existente. `app/escala/services/cadastro_realidade.py:956`, `app/escala/services/cadastro_realidade.py:978`, `app/escala/services/cadastro_realidade.py:1004`, `app/escala/services/cadastro_realidade.py:1046`, `app/ponto/services/esmeril_espelho.py:344`, `app/escala/management/commands/lavrar_previsto_cego.py:30`, `app/config/crons.py:554` | `cadastro_x_realidade` lê com o recorte das empresas visíveis e entrega a mesma lista ao HTML e ao PDF. `ListaDoAdmin` lê `dias_na_lista` e `dias_da_pauta_dp`. Os fechadores de avisos leem C7 e C8. A API de mensageria lê a lavra do C3 diretamente. `app/escala/views.py:526`, `app/templates/escala/cadastro_x_realidade.html:25`, `app/escala/services/cadastro_realidade.py:1281`, `app/chamados/services/vigia_fio.py:192`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31`, `app/api/views_mensageria.py:636` |
| Pauta de cadastro ao DP | `pauta_cadastro_sem_turno` é o emissor da família e `escrever` é a porta de gravação. A família atual é identificada pelo prefixo `CADASTRO: PASSADO SEM TURNO PREVISTO`, âncora de colaborador, DP e pauta sem pai. `app/chamados/services/fabrica_da_celula.py:305`, `app/chamados/services/fabrica_da_celula.py:354`, `app/pautas/services.py:176` | `pauta_cadastro_existente` lê a família e aceita uma viva ou uma encerrada no dia do fato ou depois. `contador_cadastro_sem_turno` lê as vivas para `vigiar_fio_morto`. A aba do DP lê `listar_por_aba` e mostra `p.texto`. `dias_da_pauta_dp` lê o encaminhamento do C13 da lista, um caminho distinto. `app/chamados/services/fabrica_da_celula.py:317`, `app/chamados/services/fabrica_da_celula.py:339`, `app/chamados/management/commands/vigiar_fio_morto.py:203`, `app/pautas/services.py:332`, `app/pautas/views.py:28`, `app/templates/core/_copiloto.html:406`, `app/escala/services/cadastro_realidade.py:1270` |
| `Pauta.prazo` | `escrever` persiste a data opcional. O compositor manual repassa a data escolhida. O gerador de **férias** usa 30 dias. O escritor de cadastro omite o campo. `app/pautas/models.py:90`, `app/pautas/services.py:176`, `app/pautas/views.py:72`, `app/templates/core/_copiloto.html:545`, `app/ferias/management/commands/pautas_de_ferias.py:35`, `app/ferias/management/commands/pautas_de_ferias.py:169`, `app/chamados/services/fabrica_da_celula.py:369` | A aba serializa `prazo`; o painel hoje renderiza o texto. `lavrar` conta vivas com `prazo < hoje` e `lavrar_pautas` atualiza esse total com a passagem do tempo. `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`, `app/pautas/services.py:395`, `app/pautas/management/commands/lavrar_pautas.py:5`, `app/config/crons.py:417` |

## 3. Contrato de entrada

- **Fonte e unidade.** Uma ou mais `batidas_apuraveis`, agrupadas por empresa, colaborador e **dia atribuído pelo turno**. Cada par dia-colaborador elegível gera uma assinatura datada. A pauta continua com uma pendência viva por colaborador. O C3 mantém seu mínimo de duas batidas e sua pergunta sobre previsto. Para a O143, basta uma batida apurável e outro dia previsto na competência é irrelevante. `app/docs/PROMPTS.md:600`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/chamados/services/fabrica_da_celula.py:317`, `app/escala/services/previsto_cego.py:61`
- **Juízes e exclusões.** `vinculo_do_dia` responde se o dia tem vínculo, e `dono_da_divergencia` responde `CADASTRO` quando recebe `sem_vinculo_no_dia`. Usar `esta_desligado` e a guarda de afastamento já usada pelo Cartório, `afastado_na_batida`, no instante da emissão. Para tranca ou exportação, aplicar `competencia_trancada` e `competencia_entregue` à competência **do dia julgado**, definida por `janela_atual` da empresa. Retratação fica na autoridade de `batidas_apuraveis`. Essas guardas determinam a entrada na O143. `app/escala/alimentacao.py:281`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/colaboradores/services/desligamento.py:26`, `app/ponto/services/cartorio.py:1576`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/services/fechamento.py:1779`, `app/folha/export.py:668`, `app/ponto/janelas.py:72`, `app/ponto/turnos.py:3023`
- **Escala da leitura.** Usar a carga por lote de colaboradores e janela, com `CargaDaJanela.dia_das_batidas` e `.vinculo`, incluindo as geradoras e as marcas das bordas. Considerar as competências elegíveis do recorte, inclusive 10, 11 e 12 na prova da obra. O auxiliar de HE cobre só a corrente e a anterior e deixaria outubro de fora nesse recorte. Publicar todos os pares elegíveis pela lavra existente, fora do request. Teto de consultas e duração em frota [nao verificado]. `app/ponto/turnos.py:3304`, `app/ponto/turnos.py:3389`, `app/ponto/services/he_pendente_lavrado.py:328`, `app/escala/services/cadastro_realidade.py:703`, `x4_medida.txt:1`

## 4. Menor diff proposto

1. `previsto_cego.medir` acrescenta os dias julgados ao detalhe do **mesmo snapshot**. `Command.handle` usa o mesmo resultado para publicar a lavra e entregar os candidatos à fábrica existente no `--apply`. `ultimo_lavrado` pode entregar o detalhe nominal aos leitores que o pedem, preservando o payload atual da mensageria. `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:217`, `app/escala/management/commands/lavrar_previsto_cego.py:30`, `app/api/views_mensageria.py:646`
2. `cadastro_realidade._previsto_cego`, `lista` e `acao` acrescentam a assinatura **Batida sem vínculo**, com `data`, dono lavrado e a ação existente de abrir o cadastro do vínculo. A assinatura participa de `DONO_PELO_JUIZ` e fica visível na mesa mesmo com pauta aberta. HTML, PDF e `dias_na_lista` já leem esse formato. `app/escala/services/cadastro_realidade.py:703`, `app/escala/services/cadastro_realidade.py:736`, `app/escala/services/cadastro_realidade.py:970`, `app/escala/services/cadastro_realidade.py:1177`, `app/escala/services/cadastro_realidade.py:1245`, `app/escala/services/cadastro_realidade.py:1313`
3. `fabrica_da_celula.pauta_cadastro_sem_turno` recebe o colaborador, o dia já julgado e o vencimento para a O143, usando a mesma trava e a mesma porta. `_pautas_cadastro` reconhece os dois textos na mesma família, inclusive o histórico. No painel, exibir o `prazo` já serializado pela aba. **Prazo existente de cadastro: nenhum na criação atual.** Os 30 dias encontrados têm regra própria de férias. `app/chamados/services/fabrica_da_celula.py:308`, `app/chamados/services/fabrica_da_celula.py:354`, `app/pautas/services.py:176`, `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`, `app/ferias/management/commands/pautas_de_ferias.py:169`

O diff atua sobre a lavra da lista e a pauta. As provas de batida, escala, vínculo e fechamento entram como leitura e comparação de resultados. `CLAUDE.md:175`, `app/docs/BACKLOG.md:1592`

## 5. Matriz para RED

Casos propostos com empresa visível e competência elegível por padrão. As datas são de outubro de 2026. Cada mutante abaixo altera uma regra. Resultados de execução [nao verificado]. `app/ponto/janelas.py:72`, `app/docs/PROMPTS.md:600`

| Cadastro e batidas | Resultado esperado | Mutante que o RED deve matar |
|---|---|---|
| Vínculo termina dia 06. E 08h, S 16h no dia 07. | Dia 07 em CADASTRO, uma pauta nova com prazo, realizado preservado. `app/escala/alimentacao.py:281`, `app/ponto/services/fechamento.py:1221` | Aceitar o dia seguinte ao fim como coberto. |
| Primeiro vínculo começa dia 08. Uma E às 08h do dia 07. | Dia 07 em CADASTRO, uma pauta nova, marca preservada. O realizado segue o pareador. `app/escala/alimentacao.py:292`, `app/ponto/management/commands/e6_oraculo.py:98` | Usar vínculo futuro para cobrir o dia da marca. |
| A termina dia 06, B começa dia 07 e as geradoras correspondem. E/S diurnas nos dois dias. | Nenhuma assinatura O143 e nenhuma pauta O143. `app/escala/alimentacao.py:281` | Resolver todo o período pelo vínculo ativo hoje. |
| Último dia coberto é o 06, com turno previsto 22h–06h. E dia 06 às 22h, S dia 07 às 06h, reclamada pelo turno do dia 06. | Ambas pertencem ao dia 06. Nenhuma O143 no dia 07. `app/ponto/turnos.py:3036`, `app/ponto/turnos.py:3114` | Atribuir a saída ao dia civil da marca. |
| Dia 07 descoberto com E/S. Repetir com dois cadastros, um com outro dia previsto na competência e um sem. | Dia 07 em CADASTRO nos dois casos, com pauta quando ainda não entregue. `app/docs/PROMPTS.md:600`, `app/escala/services/previsto_cego.py:109` | Encerrar a leitura O143 no primeiro dia previsto. |
| Dia 07 descoberto com E/S e pauta de cadastro viva. Repetir a entrega em duas chamadas. | Dia 07 na lista, mesmo ID de pauta, zero novas. `app/chamados/services/fabrica_da_celula.py:317`, `app/chamados/services/fabrica_da_celula.py:364` | Remover a guarda de pauta existente. |
| Dia 07 descoberto, com uma única marca retratada. | Zero assinatura e zero pauta O143 na lavra. `app/ponto/turnos.py:3001` | Ler `Batida.objects` sem o filtro da autoridade. |
| Dia 07 descoberto com E/S. Repetir com afastado no instante, desligado, só trancada e só exportada. | Zero nova entrada O143 em cada variante. `app/ponto/services/cartorio.py:1576`, `app/colaboradores/services/desligamento.py:26`, `app/ponto/services/fechamento.py:1779`, `app/folha/export.py:668` | Retirar, isoladamente, a respectiva guarda em cada variante. |
| Dia 07 descoberto com E/S, sem pauta anterior. Relógio e vencimento fixados pela regra a definir. | Uma pauta com `prazo` igual ao vencimento e data visível ao DP. `app/docs/PROMPTS.md:603`, `app/pautas/services.py:208`, `app/pautas/views.py:42` | Omitir `prazo` da chamada de criação. |

## 6. Padrão

**Single source of truth / um juiz por pergunta.** A lista e a pauta consomem o mesmo dia julgado. O mapa por PK responde pelo dia, a juíza do vínculo responde pela cobertura e o oráculo responde pelo dono. A lavra publica as respostas. `app/docs/PLANO-PADROES.md:53`, `app/ponto/turnos.py:3389`, `app/escala/alimentacao.py:240`, `app/ponto/management/commands/e6_oraculo.py:98`

## 7. Arquivos em comum

| Obra | Cruzamento com a O143 |
|---|---|
| PAR-PELO-TURNO | `app/ponto/turnos.py` é dependência direta. `app/escala/utils.py` delega à mesma juíza de vínculo. `app/ponto/services/espelho.py` e `app/ponto/services/fechamento.py` são pontos de conferência do realizado. Há registro de toque da PAR em `app/escala/services/cadastro_realidade.py` pelo C9, o arquivo da lista que a O143 também precisa editar. Interseção com o diff da volta em voo [nao verificado]. `app/ponto/turnos.py:3389`, `app/escala/utils.py:2303`, `app/ponto/services/espelho.py:741`, `app/ponto/services/fechamento.py:983`, `app/docs/RELATO-ARQUIVO.md:58675`, `app/docs/BACKLOG.md:3323` |
| LOST-UPDATE-AUSENCIA | A obra atua em `app/ponto/services/ausencia.py`, na escrita da ausência. A O143 lê o afastamento pela autoridade de `turnos` usada pelo Cartório. Nenhum arquivo de escrita em comum no diff proposto. `app/docs/BACKLOG.md:2665`, `app/ponto/services/ausencia.py:614`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/turnos.py:2866` |
| DP-LOTE-SEM-TRAVA | O ponto documentado da obra é `app/ponto/views.py::rejeitar_lote_justificativas`. O diff O143 usa a trava da fábrica de pauta. Nenhum arquivo de escrita em comum identificado. `app/docs/BACKLOG.md:2488`, `app/ponto/views.py:1938`, `app/chamados/services/fabrica_da_celula.py:364` |
| SAIDA-NOTURNA-NO-DIA-CERTO | Ponto comum de leitura em `app/ponto/turnos.py`. A O143 usa o **dia do turno** para consultar o vínculo. A outra obra usa também a **data do marco** na pergunta, em `app/chamados/juizes.py` e `app/chamados/services/disputa_emissao.py`. Nenhum arquivo de escrita em comum no diff proposto. `app/ponto/turnos.py:3036`, `app/chamados/juizes.py:313`, `app/chamados/services/disputa_emissao.py:273`, `app/docs/PROMPTS.md:2161`, `app/docs/BACKLOG.md:2602` |

## 8. Pergunta de lei

**Uma. Qual é o vencimento da pauta O143, contado de qual data e em dias corridos ou úteis?** O corte de 03/10 exige prazo. A regra de passado sem turno fixa destino e uma pauta por colaborador, sem fixar vencimento. A porta aceita uma data opcional e a única duração encontrada pertence a férias. O corte resolve o restante dos casos. `app/docs/PROMPTS.md:600`, `app/docs/PROMPTS.md:2004`, `app/chamados/services/fabrica_da_celula.py:369`, `app/pautas/services.py:176`, `app/ferias/management/commands/pautas_de_ferias.py:169`

## 9. Texto exato proposto

- **Lista** — **Batida sem vínculo** (Há registro de ponto em `{dia}` e nenhum vínculo cobre esse dia, CADASTRO) — **Conferir vínculo**. `app/templates/escala/cadastro_x_realidade.html:31`, `app/docs/PROMPTS.md:602`
- **Pauta do DP** — **Batida sem vínculo. Há registro de ponto de `{nome}` em `{dia}` e nenhum vínculo cobre esse dia. Confira o cadastro do vínculo. Prazo até `{data_limite}`.** A data do último período da frase vem do campo `prazo`. `app/chamados/services/fabrica_da_celula.py:369`, `app/pautas/views.py:42`, `app/templates/core/_copiloto.html:406`

## 13/12 18:25 · sessao d450bda49246 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir os sete achados e repetir a verificação da obra inteira | onde: app/ponto/services/fechamento.py:989

## BLOQUEIO

1. **O caminho genérico regrava mensal e DiaPago de exportada ou paga com a régua da PAR.** A permissão de regravar e o `--apply` sem motivo efetivamente obrigatório já existiam na main. A obra põe a nova apuração nesse caminho e desliga `preservar_lavra` justamente na exportada. Com aviso datado, o mensal pode gravar o parcial enquanto o DiaPago conserva a linha antiga e o ajuste. Com aviso sem data, a lista de dias a preservar fica vazia e a lavra pode substituir dias e ajuste. Os produtores são o POST de recálculo, o comando de recálculo e a relavra por decisão de HE. A guarda continua protegendo a 09 exportada. Holerite publicado é um marco separado e não protege, por si, o gravado do recálculo. O regerador também continua capaz de registrar substituta e invalidar o TXT anterior, operação que já existia na main. Há escrita financeira e possibilidade de misturar duas apurações na mesma competência. Ocorrência em produção [nao verificado]. `07659dc8a:app/ponto/services/fechamento.py:1369` · `07659dc8a:app/folha/management/commands/regerar_txt_dominio.py:127` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/portas/he.py:250` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1111` · `app/ponto/services/fechamento.py:1439` · `app/ponto/services/fechamento.py:1505` · `app/ponto/services/fechamento.py:1900` · `app/ponto/services/dia_pago.py:415` · `app/folha/management/commands/regerar_txt_dominio.py:138`

2. **A obra pode alterar a ata e o retrato de competência já entregue.** A escrita já existia. O novo conteúdo é `identidade_batida` nas lâmpadas da ata e o novo motivo de retenção que chega ao retrato. O cartório tem guardas para casos específicos. Um dia com vínculo normal pode passar na relavra forçada e gravar a nova ata. O produtor é `processar_cartorio --apply --forcar`. O retrato, por sua vez, percorre o classificador alterado e faz `update_or_create` na competência pedida, inclusive em `lavrar_retrato_folha --apply --mes … --ano …`. São escritas em dado de competência entregue, ainda que nenhuma delas, por si, grave uma rubrica. Ocorrência em produção [nao verificado]. `app/escala/utils.py:327` · `app/ponto/services/cartorio.py:751` · `app/ponto/services/cartorio.py:1295` · `app/ponto/services/cartorio.py:1659` · `app/ponto/services/cartorio.py:2191` · `app/ponto/portas/celula.py:1249` · `app/ponto/management/commands/processar_cartorio.py:27` · `app/folha/fora_da_folha.py:151` · `app/folha/retrato_folha.py:1220` · `app/folha/management/commands/lavrar_retrato_folha.py:57` · `app/folha/management/commands/lavrar_retrato_folha.py:77`

3. **O atestado perde o transporte positivo e pode ler ausência como lista limpa.** A obra criou o atestado da PAR. `medir` consulta dia, base e estado, mas `lavrar` recebe somente a versão e `par_nao_medido` com colaborador e dia. Base zero publicada, outra base medida e estado conhecido não chegam ao atestado exigido na seção 6. Para um `cadastro_zero`, o job lê somente `motivos_espelho` gravado e segue adiante se estiver vazio. Assim, um fechamento antigo sem o aviso fica fora da medição. O teste indicado injeta um aviso **já gravado e datado**, deixando sem prova o aviso sem dia descoberto na apuração. O produtor é `selo_leitores_no_mesmo_numero`. Um verde incompleto pode liberar a emissão dos demais colaboradores. TXT emitido nessa condição [nao verificado]. `x_contrato_v5_2.md`, §6 · `app/ponto/tests/test_par_pelo_turno_he_c30.py:289` · `app/folha/porta_export.py:398` · `app/folha/porta_export.py:585` · `app/folha/porta_export.py:669` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:889` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`

4. **A testemunha de HE veta ponta autorizada usando um teto em outra base.** A comparação já existia. A regressão está em alimentar a comparação com a nova base sem a cauda e manter do outro lado a HE total, que inclui a cauda autorizada. Na sonda em memória, com **510 min trabalhados, base 480, 30 min de HE autorizada, previsto 480 e 60 min de intra indenizada sem intervalo declarado**, a main devolveu lista vazia e a cópia acusou `30 > 0`. O Comercial publica a ponta autorizada e o job real ainda executa essa comparação e soma a divergência ao veto. Por si, o defeito bloqueia um TXT válido. O vetor foi reproduzido na testemunha isolada. Execução ponta a ponta e ocorrência em produção [nao verificado]. `07659dc8a:app/ponto/motor_calculo_v2.py:281` · `07659dc8a:app/ponto/motor_calculo_v2.py:1933` · `app/ponto/motor_calculo_v2.py:2140` · `app/ponto/motor_calculo_v2.py:3828` · `app/folha/porta_export.py:356` · `app/folha/porta_export.py:371` · `app/folha/porta_export.py:687` · `app/folha/porta_export.py:789`

5. **Crédito de ausência parcial ainda abate atraso pelo dia civil.** Já estava na main. O fechamento entrega períodos a `atraso_por_dia` sem o mapa do motor. O serviço usa a data local da entrada, enquanto a lavra principal usa o dia atribuído à jornada. Quando as datas divergem, um crédito da data civil pode abater atraso de outra jornada, ou um crédito do dia julgado pode deixar de abater. Os produtores são o recálculo mensal e a relavra por evento. A diferença chega a `horas_atraso` e à chave do abatimento do DiaPago sem aviso. Caso efetivo no dado fornecido [nao verificado]. `07659dc8a:app/ponto/services/credito_parcial.py:73` · `app/ponto/motor_calculo_v2.py:2781` · `app/ponto/motor_calculo_v2.py:2811` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:213` · `app/ponto/services/dia_pago.py:305`

6. **Ponta pequena recebe a medida de uma decisão desconhecida como se fosse acionável.** A obra publica `pendente=0` quando a decisão é `desconhecida`, mas inclui a medida positiva em `avisos_he_do_par`. O espelho entrega essa lista a `minutos_fora_por_dia`, que soma os avisos sem carregar o estado. Também devolve zero para `data=None`. O produtor de falha é a leitura de `DecisaoHE` do motor. O consumidor de produção é o reconciliador, que pode encaminhar a medida à recusa automática. A porta protege uma decisão já existente e a competência entregue. O efeito demonstrado é perder a distinção entre medida para exibição, pendência e ausência de resposta no caminho que decide. Gravação indevida efetiva [nao verificado]. `app/ponto/motor_calculo_v2.py:1630` · `app/ponto/motor_calculo_v2.py:2150` · `app/ponto/services/espelho.py:419` · `app/ponto/services/he_pendente_lavrado.py:69` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/ponto/services/ponta_pequena.py:74` · `app/ponto/services/ponta_pequena.py:101` · `app/chamados/reconciliador.py:1609` · `app/ponto/portas/he.py:317`

7. **A Pauta DP perde a linha quando o devido fica desconhecido.** A obra passou a omitir o colaborador no retorno `calcular_devido=True` sem `retornar_objeto`. A correção de folga usa essa forma para a guardada, faz `.get(colab.pk)` e entrega `None` ao formatador, que devolve lista vazia. O aviso mensal desse ramo também fica sem persistência. O produtor é a correção de folga em competência guardada. O efeito é sumir com o aviso da comparação pago × devido. Esse caminho de leitura não regrava dinheiro da guardada. A entrega à lista única do DP com **motivo, batidas e escala** também fica [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1414` · `app/escala/folgas.py:840` · `app/escala/folgas.py:846` · `app/pautas/services.py:117`

## FILA

1. **Projeções das fatias 2–4.** O espelho já diferencia o pago lavrado do realizado de relógio. A obra muda as pontas do espelho, mas o riscado ainda junta por `HH:MM` e sentido, podendo ficar vazio se duas ocorrências disputarem a chave. A emissão por família e a apresentação no retrato também continuam nos seus leitores próprios. Os produtores são o montador do espelho, o gerador do TXT e o lavrador do retrato. Os efeitos de escrita em exportada estão no bloqueio 2. Divergência monetária autônoma dessas projeções [nao verificado]. `app/ponto/janela_he.py:210` · `app/ponto/services/espelho.py:687` · `app/ponto/services/espelho.py:748` · `app/folha/views.py:247` · `app/folha/retrato_folha.py:1240`
2. **Duas marcas legítimas de mesmo tipo e mesmo instante.** A main retinha a primeira recebida. A obra ordena por instante e identidade e pode descartar uma antes de entregar as batidas à ata e ao juiz. A entrada normal é o lote de batidas da apuração. Um par legítimo perdido por esse desempate em porta de produção ou no dado fornecido [nao verificado]. `07659dc8a:app/ponto/motor_calculo_v2.py:1008` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1082`
3. **Sombra e releitura ainda têm conta própria.** A obra passou a transportar HE autorizada C9 em horas e zerar HE do dia só de FT em `reler`. O produtor da comparação é o fechamento e o comando de DIFF. A escrita da sombra usa `versao='oraculo'`. Efeito dessas mudanças por si no gravado financeiro `motor` [nao verificado]. `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/periodo.py:826` · `app/ponto/calculador/regras.py:886` · `app/ponto/services/fechamento.py:1530` · `app/ponto/services/fechamento.py:1560` · `app/ponto/management/commands/diff_calculador.py:416`

## Respostas aos seis pontos

1. **Leitores da lista fechada.** `periodos_de_turnos`, `_periodos_via_autoridade` e `calcular_mes` transportam e selecionam por identidade E/S, e o mensal veta envelope e fragmento creditados juntos. `_marcos_do_pareamento`, `_turnos_do_juiz`, `turnos_via_autoridade`, `parear_turnos` e `_pares_marcados` trabalham sobre entradas do juiz e da ata. `realizado_dos_turnos` ainda mede o relógio e desconta a pausa da sua própria projeção. O Partido ainda mede o gozo entre blocos pela pausa julgada e refaz o casamento da pontualidade com `_match_marcos`. `_janela_do_dia` e `aplicar_tolerancia` leem o `cadastro_x_realidade` do pareamento. `get_motor_cct` alimenta a versão nos dois ramos e o vigia a passa explicitamente. `montar_periodos_de` usa a fábrica para geometria. O corte de HE por jornada começa na competência 11. `app/ponto/adaptador_motor.py:90` · `app/ponto/motor_calculo_v2.py:594` · `app/ponto/motor_calculo_v2.py:608` · `app/ponto/motor_calculo_v2.py:994` · `app/ponto/motor_calculo_v2.py:1051` · `app/ponto/motor_calculo_v2.py:1859` · `app/ponto/motor_calculo_v2.py:2372` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/motor_calculo_v2.py:3445` · `app/ponto/motor_calculo_v2.py:3501` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:789` · `app/ponto/turnos.py:1309` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58` · `app/ponto/selecao_periodo.py:37` · `app/ponto/services/cartorio.py:163` · `app/ponto/motor_calculo_v2.py:3331`

   No dinheiro, as funções de noturno, HE e dobra leem a partição e a ponta autorizada. `_aplicar_he_noturna` ainda mede a HE de duração no fim da base. O Comercial ainda aplica a meta semanal ao banco. `particionar_ft` ainda classifica a rubrica pelo vínculo e pelo ciclo, e a dobra de folga sem C9 ainda é calculada em `dobra_da_folga_feriado`. O fechamento e a lavra somam a publicação, com contas próprias para falta decidida, crédito parcial e campos da grade. No espelho e na ponta pequena, o valor vem da publicação, com a perda de estado do bloqueio 6. No TXT, `avisos_de_apuracao` e `classificar_export` transportam motivos, o selo mede e conclui, `lavrar` persiste o carimbo e `estado_da_porta`/`conferir` o leem nas três entradas de emissão. A testemunha ainda refaz a conta dos bloqueios 3 e 4. `app/ponto/motor_calculo_v2.py:1153` · `app/ponto/motor_calculo_v2.py:1186` · `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/motor_calculo_v2.py:3842` · `app/ponto/calculador/regras.py:400` · `app/ponto/services/dia_pago.py:137` · `app/ponto/services/fechamento.py:1206` · `app/ponto/services/fechamento.py:1343` · `app/folha/export.py:1084` · `app/folha/export.py:1439` · `app/folha/porta_export.py:1379` · `app/folha/porta_export.py:1495`

2. **Campos e unidades.** `TrechoDoPar` mede bruto e liberável em segundos. `_publicar_particao` escreve trabalhado, base, recorte e desconto em minutos, e arredonda a ponta consolidada em minutos inteiros. O recorte de `minutos_fora_janela` é bruto. O riscado e o aviso usam medida líquida, e o intermitente conserva o acréscimo legado fora do envelope no recorte. `pausa_julgada` conserva os instantes da pausa. `intra_descontada` mede o que saiu e `minutos_intrajornada_indenizada` segue em rubrica própria. O motor mantém noturno de relógio e noturno legal separados. Mensal e DiaPago convertem rubricas de minutos para horas e conservam os campos de grade em minutos. O banco lê a contribuição do par antes da meta e conserva o C9 enquanto a HE está retida. Os instantes do motor são locais com fuso, os da lâmpada antiga vêm de `HH:MM` e do marco, e o dia financeiro viaja em `dia_da_jornada`. As divergências de chave e medida estão nos bloqueios 4–6. `app/config/settings/base.py:94` · `app/ponto/motor_calculo_v2.py:96` · `app/ponto/motor_calculo_v2.py:211` · `app/ponto/motor_calculo_v2.py:1171` · `app/ponto/motor_calculo_v2.py:1663` · `app/ponto/motor_calculo_v2.py:2068` · `app/ponto/motor_calculo_v2.py:2136` · `app/ponto/motor_calculo_v2.py:2150` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3227` · `app/ponto/juiz_batida.py:90` · `app/ponto/services/dia_pago.py:213` · `app/ponto/services/dia_pago.py:331`

   Na herança, o vão usa a saída **julgada**. A cópia dá precedência à troca **confirmada pelos dois juízos** e aplica `< 6 h` no feriado no ramo seguinte, inclusive com C9. Essa ordem é a do D6/C04 e diverge da leitura literal da frase do pedido de que a herança vence também na troca. A aplicação em frota [nao verificado]. `x_contrato_v5_2.md`, D6(b) e C04 · `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2808` · `app/ponto/motor_calculo_v2.py:2845`

3. **Dia sem veredito.** Sem dia julgado, o motor guarda batidas e identidade no aviso, deixa o par fora do trabalhado, HE e desconto e não abre novo veredito de falta/DSR naquele lote. Falha de previsto ou da foto de HE conserva a geometria conhecida e publica `nao_sei`. O DSR base pula a semana afetada. O Comercial faz uma segunda passada que pula a falha de previsto, mas não a falha de decisão de HE. Na não exportada, **o mensal inteiro anterior permanece**, inclusive rubricas, DSR e banco. O escritor atualiza só o aviso e não chama a lavra. Sem mensal anterior, cria a linha com os defaults numéricos e o aviso. O teste E5 explicita que o outro dia apurado em 540 fica lavrado em 480. Na exportada, vale a inconsistência do bloqueio 1. `app/ponto/motor_calculo_v2.py:2775` · `app/ponto/motor_calculo_v2.py:2904` · `app/ponto/motor_calculo_v2.py:3004` · `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1195` · `app/ponto/models.py:415` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:207`

4. **Exportada ou paga.** Há caminhos de regravação para mensal, DiaPago, ata da célula e retrato, detalhados nos bloqueios 1 e 2. O veto mínimo de emissão a partir de 11/2026 recusa carimbo legado, versão ou lista ausente, lista não vazia e tentativa diferente. O POST consulta o carimbo antes de aprovar. O registro confere antes do `create` e o regerador confere antes de publicar `NOVO` ou substituir. Essas guardas protegem a emissão contra um carimbo inválido. O bloqueio 3 descreve como a medição pode produzir um carimbo incompleto. `app/folha/views.py:136` · `app/folha/views.py:229` · `app/folha/models.py:179` · `app/folha/management/commands/regerar_txt_dominio.py:84` · `app/folha/management/commands/regerar_txt_dominio.py:138` · `app/folha/porta_export.py:1495`

5. **Ata e lavra antigas.** A ata antiga continua legível por marco e `HH:MM`. O leitor de papéis ainda usa o minuto local e se abstém se mais de uma marca ocupa o minuto, inclusive quando a lâmpada nova já tem identidade. O DiaPago antigo continua legível por colaborador, versão e data, sem identidade de par. Os leitores de pago e rubricas conservam as horas lavradas. O atestado novo não recupera a evidência histórica só dessa lavra. O ponto cego está no bloqueio 3. Compatibilidade de todos os leitores transitivos [nao verificado]. `app/ponto/juiz_batida.py:109` · `app/ponto/turnos.py:884` · `app/ponto/turnos.py:1817` · `app/ponto/services/dia_pago.py:928` · `app/ponto/services/dia_pago.py:963` · `app/ponto/services/dia_pago.py:974` · `app/folha/porta_export.py:669`

6. **Migration e transação.** O diff de `folha/models.py` acrescenta a conferência ao método `registrar`, sem alteração de campo, índice ou constraint. Não há migration devida por esse diff. O mensal e a lavra `motor` entram no mesmo `atomic`. Falha da lavra do motor marca rollback e propaga quando o chamador pede. Falha da alimentação ou da lavra da sombra reverte o savepoint dela, fica registrada e deixa o mensal e a lavra `motor` seguirem. Rollback em banco, suíte integral, DIFF de frota e leitura final [nao verificado]. `app/folha/models.py:174` · `app/ponto/services/fechamento.py:1103` · `app/ponto/services/fechamento.py:1517` · `app/ponto/services/fechamento.py:1530` · `app/ponto/services/fechamento.py:1563` · `app/ponto/services/fechamento.py:1580`

## 13/12 18:24 · sessao a74744dd044a · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: corrigir C04, o selo da grade e a prova do TXT, fechar a matriz e preservar o estado do C9 | onde: app/ponto/tests/test_par_pelo_turno_he_c20.py:30

A cópia disponível veio sem metadados Git. Conferi as mudanças visíveis no z1 contra os arquivos atuais. O anexo termina no meio de B27c, então o inventário completo desde `152158124` e a origem de cada mudança contra `07659dc8a` ficam [nao verificado]. Suíte inteira, DIFF de frota e leitura final ficam para as etapas indicadas. A falta dessas execuções ficou fora da contagem de bloqueios. `x_aval.txt:1` · `x_emenda_v3.txt:1`

## BLOQUEIO

1. **C04 fixa o resultado inverso ao corte informado para o feriado.** `20:00–00:00 = 240`, `05:00–09:00 = 240`, com vão de 300 min. Aplicando a precedência dada neste pedido, os 480 min pertencem a D. A matriz v5.2 ainda diz `240 em D + 240 em D+1`, o teste crava essa divisão e o motor verifica a troca confirmada antes da herança de feriado. Há prova pelo fechamento com vínculos reais de teste: ela exige 4 h de HE100 feriado e 240 min pendentes em D+1, onde a herança daria 8 h de HE100 na fixture. Portanto o gabarito protege uma diferença de **240 min de HE100** no escritor. Efeito em exportada e presença do caso na frota [nao verificado]. A incompatibilidade da cópia é provada. A origem da mesma precedência na main fica [nao verificado]. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:155` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:30` · `app/ponto/motor_calculo_v2.py:2801` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1892` · `app/ponto/services/fechamento.py:1423`

2. **O fuzz da grade rejeita o campo que a obra passou a publicar.** O gabarito pede exatamente seis chaves. O montador singular entrega a batida como quarto elemento e `_celula_do_marco` acrescenta `identidade_batida`. A fixture usa objetos sem PK, mas eles também ganham identidade. Portanto uma célula casada já contradiz a asserção por leitura estática. O acréscimo da obra é o que o RED de C37 cobra nos dois montadores. A falha é do selo e, por si, não altera dinheiro, exportada ou dado gravado. `app/escala/tests/test_grade_fuzz.py:96` · `app/escala/tests/test_grade_cenarios.py:56` · `app/escala/utils.py:327` · `app/escala/utils.py:734` · `app/escala/utils.py:830` · `app/ponto/turnos.py:56` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:40`

3. **A testemunha pode declarar limpa uma família que não mediu.** O motor publica `regime_he='semanal'` e `regime_he='comercial'`. A cobertura da porta ignora os dois campos. Num par semanal diurno, com dia e base presentes, sem C9, grupo, dobra ou intra indenizada, a cobertura deixa o dia passar e o diagnóstico também o pula porque `_intra <= 0`. Com as demais verificações limpas, o resultado pode sair com `par_nao_medido=[]`. O teste fabrica seis famílias, omite a semanal e a Comercial diurna, e usa para `grupo_he` `(1, 2)` no lugar da identidade publicada pelo motor. Além disso, o teste do zero chama auxiliares, e o carimbo guarda versão e lista de exceções, sem evidência do dia, base e estado do par medido. É falha na entrega obrigatória introduzida pelo atestado da obra. O produtor é `medir → concluir → lavrar`, consumido pelas três portas do TXT. A brecha permite liberar emissão sem a evidência requerida. Gravação de valor incorreto em produção ou alteração efetiva de exportada [nao verificado]. `app/ponto/motor_calculo_v2.py:3344` · `app/ponto/motor_calculo_v2.py:3573` · `app/ponto/motor_calculo_v2.py:3831` · `app/folha/porta_export.py:358` · `app/folha/porta_export.py:398` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:887` · `app/folha/porta_export.py:1385` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:300` · `app/ponto/tests/test_par_pelo_turno_he_c34.py:90`

4. **Faltam provas obrigatórias pela porta real.** Encontrei as seguintes lacunas na bateria da obra. Elas bloqueiam pelo aceite do v5.2. Cada lacuna é de prova e, por si, não grava dinheiro, não altera exportada e não corrompe dado. `x_emenda_v3.txt:1` · `app/docs/LEIS.md:159`

   - **C06 com PKs invertidos no contato** tem prova do filtro. A lavra integral dessa orientação fica [nao verificado]. Os produtores são o juiz chamado pelo mensal e a montagem que o segue. `app/ponto/tests/test_par_pelo_turno_he_c31.py:33` · `app/ponto/motor_calculo_v2.py:2700`
   - **C16, C17 Partido e C26 Partido noturno** chegam ao cálculo com resposta do juiz injetada. Cobrem a conta após o julgamento. A prova dessas mesmas figuras desde as batidas, pelo juiz ligado ao mensal, fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c22.py:37` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:102` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:136` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:106` · `app/ponto/motor_calculo_v2.py:2700`
   - **C27 60/245** apura as identidades em chamadas separadas. A sobrevivência dos dois pares legítimos no mesmo lote fica [nao verificado], como o próprio contrato registra. **C30a** força a divergência alterando um PK na montagem. O teste cobre a reação ao erro, mas um produtor natural desse contraexemplo pela porta de produção fica [nao verificado]. A prova do TXT injeta separadamente a linha `cadastro_zero` e o aviso mensal. `app/ponto/tests/test_par_pelo_turno_he_c27.py:108` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:125` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:182` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:21`
   - **P9 e rótulos da matriz.** C04, C05, C23b e C38 passam pelo mesmo comparador de instantes, dia e trabalhado, que deixa de cobrar IDs, papéis e rubricas. A classe também mistura C38 comum e feriado sem os rótulos distintos exigidos. **C19** aceita qualquer leitura AST de um nome como prova de chamador. Uma mera referência passa por esse selo. `app/ponto/tests/test_par_pelo_turno_he_c20.py:13` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:68` · `app/ponto/tests/test_par_pelo_turno_he_c20.py:84` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:32`
   - **Veto do TXT.** As três entradas exercitam o código de recusa. No subcaso de lista não vazia, a fixture também põe `valor=1`, então as três podem recusar pela divergência anterior sem exercitar a guarda da lista. O teste com `valor=0` e lista não vazia chega só a `estado_da_porta`. `app/ponto/tests/test_par_pelo_turno_he_c30.py:47` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:70` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:110` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:207` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:29` · `app/folha/porta_export.py:1500`

5. **O C9 fechado é gravado como se fosse um par separado.** O juiz põe C9 em turno fechado, e a lista recolhe qualquer turno com C9. O produtor `lavrar_teto_do_dia` grava o snapshot com rótulo de aberto mais saída órfã. Cadastro × Realidade ainda imprime “par separado” para todos os itens. O z1 removeu justamente o teste que distinguia as duas lavras. O substituto confere o turno fechado e o dono, mas deixa o texto falso passar. É mistura silenciosa de estado no snapshot da lista, produzida pela combinação que a obra deixou. A origem exata do formatador na main fica [nao verificado]. O escritor identificado grava a lista administrativa. Efeito sobre rubrica ou TXT [nao verificado]. `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:100` · `app/ponto/services/teto_na_lista.py:109` · `app/escala/services/cadastro_realidade.py:430` · `app/ponto/tests/test_col129_teto_vira_lista.py:209`

## Gabaritos refeitos

| Mudança visível | Conta e fundamento |
|---|---|
| API, foto `10 → 11 h` | `11` é dado arbitrário da fixture. `19:00–07:01 = 721 min = 12,0167 h`, exibidos como `12,0`. Descontando 60 min, seriam `661 min = 11,0167 h`, exibidos como `11,0`. O teste exige diferença da foto e igualdade com o próprio leitor, portanto prova a fonte e a precisão, e a correção dos 721 minutos fica [nao verificado]. O dia de `06:57` continua 31/08 no gabarito, agora sem a célula explícita da véspera. `app/api/tests/test_espelho_app_fonte_e_geometria.py:97` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:119` · `app/api/tests/test_espelho_app_fonte_e_geometria.py:292` · `app/api/views.py:1410` |
| F7b/F7c e intervalo | `09:30–15:00 = 330`; menos `12:00–13:00 = 60` dá **270**. F7b fixa a regra. F7c mudou de `270/60` para `330/0`, número da compatibilidade do 12x36 abaixo de 360, autorizado para ficar na INTERVALO. O pino separado ainda pede `270/60`. No calculador, `540/0` sem previsto recoloca `60 min = 1 h` do piso sobre o fato. Para `363,7` realizados com previsto `360`, o previsto dá piso 15 e o cadastro de 60 prevalece quando presente. A legenda que diz que 6 h exatas dispensam intervalo conflita com o piso de 15 min acima de 4 h. O zero do teste é da compatibilidade do ramo. A retirada de `675−660=15` deixa ali só `668−660=8`, que fica abaixo de 10. `app/ponto/tests/test_o280_bateria_da_lei.py:2087` · `app/ponto/tests/test_o280_bateria_da_lei.py:3407` · `app/ponto/tests/test_calculador_regras.py:78` · `app/ponto/tests/test_calculador_regras.py:93` · `app/ponto/tests/test_calculador_regras.py:113` · `app/escala/models.py:6` · `app/ponto/motor_calculo_v2.py:3236` · `x_avais_2207_0015_0115.txt:3` |
| Col129 e BOB | `21:30–05:42 = 492`, teto `492+240=732`, real `17:30–06:30 = 780`. Na outra figura, `08:00–12:00 = 240`, teto `480`, real `07:00–17:00 = 600`. Corrigir o cadastro para 10 h leva o teto a `840`. A troca de duas órfãs por uma é alteração do insumo. No BOB, a ponta pertence ao segundo par `16:00–17:30 = 90`, delimitada pela entrada dele, com os IDs 3/4. O marco nominal `15:20` daria 130 min se fosse usado sozinho. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56` · `app/ponto/tests/test_col129_teto_vira_lista.py:209` · `app/ponto/tests/test_col129_teto_vira_lista.py:223` · `app/ponto/tests/test_col129_teto_vira_lista.py:256` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:216` |
| B-B27/B27c e B22 | `08–12 + 13–18 = 240+300 = 540`, pausa `60`, em `4! = 24` ordens. Sai a distribuição histórica `540×14`, `600×4`, `300×6`. O novo valor sai das batidas. B27b exige invariância e ao menos um aberto, deixando passar uma contagem uniformemente inflada. Em B22, `19–07 = 720` em D e a E de `07:05` deixa **zero abertos em D e um em D+1**, com zero crédito nessa janela. O `60` de intra de D foi preservado. `app/ponto/tests/test_o280_bateria_da_lei.py:4943` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:216` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:383` |
| Dobra, sombra e foto de HE | `540−60=480` de HE100 e 60 de intra, ou `8 h + 1 h`. O mutante `540/60/480` passou de excesso acusado a família **NÃO MEDIDA**, conforme o recorte do TXT. No C13 da sombra, `07:02–12:59 = 357 min = 5,95 h`. Preservar esse mensal, a lavra `motor` e a sombra anterior segue o aval. Na foto de HE, `08:00–12:00 = 240`, e `12:00–12:30 = 30` só entra na apuração seguinte, que dá `270`. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:377` · `app/ponto/tests/test_feriado_um_juiz.py:373` · `app/ponto/tests/test_feriado_um_juiz.py:619` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:44` · `x_aval.txt:1` |

Na amostra restante, **C01** dá T244, B235, G9 e N124 de relógio, ou `124×8/7 = 992/7` legais. **C16** dá `800−60−20=720`, com B660 e G60. Sem a pausa interna, T780 e B720. **C25** dá `14×60−60=780` de HE100, com BH0 após o `sim`. **C33** dá `round(29,5/60)+round(29,5/60)=0`. **C37** dá `(240−120)×2=240` na antiga e `240+240−120=360` na nova. A versão nova começa em 11/2026, mantendo 08, 09 e 10 na anterior. `app/ponto/tests/test_par_pelo_turno_he_c23.py:60` · `app/ponto/tests/test_par_pelo_turno_he_c22.py:102` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:168` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:193` · `app/ponto/tests/test_par_pelo_turno_he_c23.py:229` · `app/ponto/services/cartorio.py:163`

## FILA

1. **Grade e ata histórica.** O z1 apaga a prova dos quatro estados da lâmpada legada e a prova integrada da saída `05:05:45`, que espera 6 min. Pelo `HH:MM`, a conta dá 5. O teste atual chama `_status_da_luz(None)` diretamente e deixa passar a perda do instante absoluto. O produtor é o cartório, e o leitor real é `_celulas_da_ata`. A retirada desde c28 é visível. A origem na main e um efeito sobre dinheiro ou exportada ficam [nao verificado]. A projeção pertence à fatia 3. `app/escala/tests/test_leitor_status_pela_fonte.py:27` · `app/escala/services/leitor_celula.py:70` · `app/escala/services/leitor_celula.py:177` · `app/ponto/services/cartorio.py:751`

2. **Calendário, espelho e PDF.** O teste de falha LU3 trocou duas consultas e dois avisos exatos por “algum aviso”. O teste do marco passou a iterar sobre as marcações sem exigir que exista uma, e o selo do espelho passou de transporte das duas pontas a presença de nomes na AST. Saíram ainda as contraprovas da ata legada ambígua, dos dois relógios de mesma hora e do PDF da saída posicional. A prova do PDF c36 cobre aviso sem data, outra figura. Os produtores são o calendário e os montadores de espelho/PDF. São perdas de cobertura desde c28 em projeções das fatias seguintes. Regressão funcional contra a main, dano no gravado e alteração de exportada [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:822` · `app/colaboradores/services/calendario.py:697` · `app/colaboradores/tests/test_relogio_riscado_calendario.py:167` · `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:147` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1239` · `app/ponto/tests/test_par_pelo_turno_he_c36.py:47`

3. **Pauta da exportada.** O z1 remove cinco testes sobre versões, concorrência de batida, TTL do catálogo, parcelas que se anulam e guarda da leitura explícita. A conta removida é `pago 3`, `antigo 4`, `novo 6 h`, com `cura 2`, `outras origens 1` e `total 3`. Fechar outro par de 4 h com 2 h previstas acrescentaria 2 h a ambas as regras na foto seguinte, dando 6 e 8 h. Na cópia, o comando pede uma leitura única e, na composição guardada, essa chamada pode devolver o gravado. O comando é produtor de Pauta, e a comparação dupla da 09 está fora da fatia pedida. Equivalente para os testes de concorrência e origem da retirada contra a main [nao verificado]. Esse caminho escreve Pauta, sem demonstração de alteração no mensal, no DiaPago ou no TXT. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` · `app/ponto/services/fechamento.py:778` · `app/docs/PROMPTS.md:3840`

4. **Sombra.** As asserções antigas de transporte e paridade pela lavra `oraculo` saíram do teste de porta, que conserva mensal e lavra `motor`. C40 recupera uma prova em memória de `120+120 min` de HE C9 e de FT `480/480/True → 480/0/False`. A conta da sombra também mudou no código, além do isolamento de falha autorizado. O produtor de produção grava `versao='oraculo'` depois da lavra oficial, em savepoint próprio. Origem de cada delta contra a main e efeito na frota [nao verificado]. A conta legada da sombra segue fora desta fatia. `app/ponto/tests/test_feriado_um_juiz_porta.py:970` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:72` · `app/ponto/services/fechamento.py:1525` · `x_aval.txt:1`

5. **Catálogos e catracas.** A composição acrescenta `copiar_batida_para_parear` e `identidade_da_batida` e retira `folgas_do_periodo` e `_geometria_do_plantao`. As retiradas são da lista da composição, pois as funções continuam na árvore. `segmentos_do_motor` e `reler` entram na classificação informativa `A2_menos_A1`, cuja igualdade também tem selo. Os registros mostram 8 pareadores e 52 derivações. Atribuição integral do delta à PAR contra a main [nao verificado]. Há catálogo desatualizado: B-B27 ainda descreve o pino e a distribuição antiga, embora o teste cobre 540 nas 24 ordens. A catraca de LU3 também passa de 144 para 143 junto com o afrouxamento. São registros de teste, sem produtor de dinheiro ou de exportada. `app/core/tests/test_medida_turno_do_par.py:138` · `app/core/tests/test_medida_turno_do_par.py:190` · `app/core/tests/test_medida_turno_do_par.py:330` · `app/core/tests/test_medida_turno_do_par.py:640` · `app/escala/alimentacao.py:83` · `app/ponto/turnos.py:1658` · `app/ponto/tests/test_o280_bateria_da_lei.py:868` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`

**Dublês e contagem de abertos.** Além do dublê do TXT no bloqueio 3, o teste de espelho substituiu `PeriodoCalculo` por um `SimpleNamespace` que omite pontas efetivas, identidade, partição e estado. Ele serve às asserções de posicionamento das batidas. Uma falha de produção encoberta por esse dublê fica [nao verificado]. Na bateria, `ps + fts` conta ocorrências. Um `calcular_mes` deduplica candidatos por identidade e põe cada período em um único ramo, portanto o B22 não demonstra contagem dupla. A composição entre fatias concatena as listas, e o teste B22 não verifica disjunção por identidade nessa junção. Aberto duplicado produzido pelas portas reais fica [nao verificado]. `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:39` · `app/ponto/motor_calculo_v2.py:249` · `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/ponto/motor_calculo_v2.py:2715` · `app/ponto/motor_calculo_v2.py:2936` · `app/ponto/services/fechamento.py:423` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256`

## 13/12 18:24 · sessao b3ce5bc8962a · FILA-LIVRE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir se o destino comum pode fechar com resposta ainda a validar fora do CSF | onde: app/docs/CORTES.md:532

## 1. O que a sonda mediu

**O item 1 original fica sem caso na amostra.** O anexo x3 registra **0 pais legados com resposta sem veredito**. Para chamados vivos de outra categoria que são destinos de pergunta e ficaram elegíveis em `reconciliaria()`, registra **1 colaborador / 1 dia em 10/2026**, **16 / 13 em 11/2026** e **29 / 18 em 12/2026**, todos em competências classificadas como não exportadas. A contagem é por competência. O número de pessoas distintas entre os três meses fica **[nao verificado]**. `x3_medida.txt:1` `app/docs/BACKLOG.md:1616` `app/ponto/supra_juiz.py:688`

**O `True` é da porta interna.** O anexo x4 troca a aquisição da trava por uma função vazia. A releitura do estado, a decisão do motor, a guarda da premissa e o plano da pergunta viva continuam rodando. Se ainda houver pergunta viva ancorada no chamado após simular o fechamento, o plano só passa quando encontra destino legítimo para todas as vivas. No ato, a porta relê sob trava, executa o reaponte e grava o estado na mesma transação. A sonda também deixa de fora as guardas do chamador e o que acontece durante a escrita. `x4_funcao.txt:1` `app/chamados/models.py:679` `app/chamados/models.py:701` `app/chamados/models.py:769` `app/chamados/models.py:403` `app/chamados/models.py:437`

## 2. Quem tenta fechar e onde a resposta aparece

- **Batida salva e evento de célula.** O `post_save` da batida roda por evento. O consumidor de `EventoCelula` está configurado para rodar **a cada minuto**. Ambos chegam ao retratador por premissa morta. Para módulos de furo, ele consulta o CSF ou a guarda de conversa antes da transição. A unidade de retratação também aplica a retenção BUG 31 ao destino comum. Nesse universo, uma resposta como a da sonda já pode barrar a chamada antes de `reconciliar()`. `app/ponto/signals.py:233` `app/config/crons.py:429` `app/chamados/reconciliador.py:1683` `app/chamados/reconciliador.py:1796` `app/chamados/reconciliador.py:1824` `app/chamados/reconciliador.py:454` `app/chamados/reconciliador.py:593`
- **Varreduras e caminho direto.** `supra_juiz --executar` está configurado diariamente a partir de **07:31 por empresa** e recusa CSF com conversa. `reconciliar_chamados` e `reconciliar_fantasmas` estão configurados **a cada 15 minutos** com `--alarme`. Há um caminho direto demonstrável em `detectar_ausencias`, configurado **a cada 5 minutos**: o ramo de afastamento chama a transição para `batida_ausente` viva com premissa morta, sem consulta prévia de conversa nesse ramo. O ramo de entrada atrasada do mesmo comando consulta a guarda pelo lastro. O cruzamento dos candidatos de x3 com esses atos, a cadência instalada e os fechamentos efetivos ficam **[nao verificado]**. `app/config/crons.py:397` `app/config/crons.py:427` `app/config/crons.py:648` `app/ponto/management/commands/supra_juiz.py:209` `app/ponto/supra_juiz.py:683` `app/ponto/management/commands/detectar_ausencias.py:340` `app/ponto/management/commands/detectar_ausencias.py:843` `app/ponto/management/commands/detectar_ausencias.py:404` `app/ponto/services/lastro.py:228`
- **Na tela, fechar o chamado e perder a resposta são resultados distintos.** O chamado sai da fila ativa e entra no histórico. Se a resposta segue viva e estava ancorada nele em competência aberta, o gate exige reaponte válido para fechar. O modal do gestor lista a pergunta pelo destino atual, mostra o texto e oferece **Validar** quando a guarda do formulário libera. Se o destino fecha sem reaponte, o S143 ainda pode reabrir o pai para recuperar crédito na fila. A fila global de validação seleciona perguntas respondidas e vivas pelo C6. O modal também carrega chamados encerrados e pode exibir a resposta no fio. Em dia trancado, o C6 retira a pergunta da fila ativa e a porta da tranca encaminha a resposta sem veredito à Pauta do DP. O destino de cada resposta de x3 e o botão que seu validador veria ficam **[nao verificado]**. `app/chamados/services/painel.py:158` `app/chamados/services/painel.py:302` `app/chamados/models.py:377` `app/chamados/models.py:437` `app/chamados/services/fio.py:117` `app/chamados/services/fio.py:344` `app/chamados/views.py:891` `app/templates/chamados/partials/modal_fio.html:222` `app/templates/chamados/partials/modal_fio.html:283` `app/chamados/services/disputa_emissao.py:2221` `app/chamados/juizes.py:1988` `app/chamados/services/fio.py:465` `app/chamados/juizes.py:1623` `app/chamados/services/competencia_trancada.py:236`

## 3. O que a lei escrita decide

| Fonte | Resposta para este caso |
|---|---|
| **O168 — JUIZ-CSF e JUIZ-DO-VEREDITO** | Decide o **CSF**: a resposta sem veredito protege pai e destino. A resposta validada ou materializada libera essa guarda. O aval anterior nomeava o gate **do pai**. O alcance a todos os fechadores do destino comum fica em aberto. `app/docs/CORTES.md:531` `app/docs/CORTES.md:532` `app/docs/PROMPTS.md:2191` |
| **O261 — FIO-MORTO-E-ESTRUTURAL e FIO-LE-O-JUIZ** | A célula governa a vida da pergunta e o fechamento deve preservar o alcance de uma pergunta viva. Isso fundamenta reatar ou recusar e permite listar uma viva até em disputa fechada. O corte deixa em aberto se a própria conversa deve manter **aquele chamado** aberto quando a resposta continua acessível por outro chamado. `app/docs/CORTES.md:412` `app/docs/CORTES.md:475` `app/docs/PROMPTS.md:1685` |
| **L-130** | Decide o que é resposta: **instante e texto não vazio**. O efeito dessa resposta sobre o fechamento do destino comum fica a cargo da regra que usa o juiz. `app/docs/LEIS.md:153` |
| **CLAUDE.md** | A regra manda buscar a decisão na lei vigente, medir na fonte e subir a lacuna com números e opções. O limiar de entrada de obra exige colaboradores e dias **afetados**. Os candidatos da porta interna ainda precisam passar pelo recorte do ato real. `CLAUDE.md:23` `CLAUDE.md:31` `CLAUDE.md:193` `CLAUDE.md:233` |

**Pai foi o escopo do aval da guarda interna. Categoria foi escolha de construção.** O predicado testa `pk` e `categoria == 'disputa_supervisao'`. A relação real de pai é `DisputaSupervisao.chamado_id`, usada na sonda. O destino comum continua coberto nos caminhos que consultam CSF ou BUG 31. `app/docs/PROMPTS.md:2191` `app/chamados/models.py:727` `app/ponto/supra_juiz.py:693` `app/chamados/juizes.py:2344` `x4_funcao.txt:1`

## 4. Veredito

**FECHA SEM OBRA para o item 1 na amostra. LEI QUE FALTA para a classe nova:** fora dos caminhos já cobertos por CSF ou BUG 31, a resposta sem veredito deve manter o destino comum aberto mesmo quando outro chamado pode recebê-la e oferecer validação? `x3_medida.txt:1` `app/docs/CORTES.md:532` `app/chamados/models.py:727` `app/chamados/models.py:437` `CLAUDE.md:193`

- **A. Manter o destino aberto até o veredito.** Estender a guarda central pelo mesmo juiz. O custo é reter também fechamentos legítimos por deduplicação que hoje podem reapontar a pergunta, além de ampliar a consulta no caminho de fechamento. `app/chamados/models.py:714` `app/chamados/models.py:403` `app/chamados/models.py:815`
- **B. Permitir o fechamento com acesso à validação preservado.** Manter as proteções já decididas e, nos demais atos, exigir que a resposta ainda a julgar fique em uma porta utilizável pelo validador, com reaponte atômico quando necessário. O custo é provar esse resultado da escrita até o botão para cada caminho alcançado. Um crédito na fila ou um texto no histórico, sozinho, não prova que a ação está disponível. `app/chamados/models.py:459` `app/chamados/services/raiox.py:65` `app/chamados/services/fio.py:380` `app/chamados/services/tarefa_do_dia.py:814`

O número que falta para decidir a entrada de obra é **colaboradores e dias que passam pelas guardas do ato real e qual acesso à validação sobra depois**. Esse número, o impacto financeiro e a confirmação independente do hash no diretório sem metadados Git ficam **[nao verificado]**. `CLAUDE.md:233` `app/chamados/reconciliador.py:593` `app/chamados/services/fio.py:380`

## 13/12 18:20 · sessao fc97ed857644 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: medir colaboradores distintos e conferir o exportado antes de abrir obra | onde: app/chamados/services/fio.py:1480

**Leitura da cópia indicada.** O diretório tem o nome do hash pedido. A identidade do commit ficou [nao verificado], pois a cópia veio sem metadados Git. A análise foi só leitura. Os REDs abaixo são casos propostos e a execução deles ficou [nao verificado]. [nao verificado]

**O que bloqueia.** Seis itens ficam sem autorização para virar obra nesta triagem. Para cada um, o número decisivo é o de **colaboradores distintos com o efeito específico**, acompanhado de dias do turno distintos e do valor errado já exportado. Abaixo de dez, com erro exportado igual a zero, fica cadastro, aviso ou lista, conforme a regra do pedido. Os anexos deixam esses dois números [nao verificado] para os oito itens. A conferência de dinheiro precisa ligar a pessoa, a competência e a rubrica à versão do TXT que saiu e confrontá-la com a regra. Diferença estrutural ou mudança em recálculo, por si só, não comprova pagamento errado. A L-113 alterou o alcance da L-092 e preservou a versão anterior do TXT e a trilha. Nesta leitura, a conferência proposta é sem gravação. `app/folha/export.py:668`, `app/folha/haiku_export.py:59`, `app/folha/haiku_export.py:88`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:160-161`

### 1. E1-RECUSAS-SEM-CONTADOR

**FECHA SEM OBRA para a falta de contador geral.** O backlog descreve a 15c. Hoje, a porta da pergunta datada recusa com os motivos `origem_inexistente`, `origem_de_outro_colaborador` e `origem_sem_dia_do_turno`. As três causas entram no total `SEM_DIA_NA_SAIDA` do dry. O operador vê o total agregado e a linha separada `PERGUNTA_SOBRE_RETRATADA`. A causa individual aparece na recusa da porta. Contador separado por motivo, vigia de tentativas recusadas e mensagem efetivamente mostrada ao DP ou ao colaborador em cada rota ficam [nao verificado]. `app/docs/BACKLOG.md:941`, `app/chamados/models.py:3404-3420`, `app/chamados/services/fio.py:1480-1511`, `app/chamados/services/fio.py:2003-2046`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`

**Medida e menor diff.** Rodar o dry existente e, sobre os PKs de `sem_dia_na_saida()`, chamar `dia_do_turno_da_linha()` e agrupar as exceções pelo `motivo` real. Contar colaboradores e pares colaborador/dia por motivo. Para uma linha sem dia pelo juiz, manter um grupo `sem dia`; a data gravada pode aparecer como referência do acervo. Isso mede linhas persistidas. Frequência de tentativas recusadas e efeito no exportado ficam [nao verificado]. Se a lista precisar do detalhe, basta o resumo do próprio dry. Validação de cadastro só cabe onde a lista demonstrar erro de origem corrigível pela porta que o produziu. `app/chamados/services/fio.py:1493-1511`, `app/chamados/services/fio.py:2022-2046`, `app/chamados/services/fio.py:2152-2163`, `CLAUDE.md:11-16`, `CLAUDE.md:29-38`

**Lei e casos do detalhe por motivo.** O aval da retratada exigiu seu contador. A volta 15e ampliou o contrato para saída sem dia com contador. Para detalhá-lo, os leitores diretos são o dry e a triagem da migração, e a fonte continua sendo a recusa de `fio.py`. Alteração eventual em `fio.py` e na impressão do dry. REDs e mutantes, respectivamente: origem ausente → uma `origem_inexistente`, mutar para causa genérica; origem de outra pessoa → uma `origem_de_outro_colaborador`, retirar a comparação de dono; origem própria e apurável cujo juiz devolve `None` → uma `origem_sem_dia_do_turno`, retirar a contagem desse ramo. A retratada continua no total geral e na sua linha específica, com uma ocorrência em cada universo. `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1989-1990`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:428-437`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`, `app/chamados/tests/test_e1_v15c.py:133-147`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:409`

### 2. E1-DUPLICATA-SOBRE-RETRATADA

**TEXTO/AVISO, como lista de acervo.** A retratada sai do fecho do fato. Por isso, duas linhas da mesma chave podem aparecer na busca inicial e desaparecer quando `grupos_de_colisao()` exige um fecho com duas linhas. Há uma diferença importante: a guarda da migration 0053 agrupa pela chave `(batida_origem_id, motivo)` no horizonte e pode recusar a instalação do índice por um grupo que o dry deixa de mostrar. Com a constraint instalada, duas linhas elegíveis à mesma chave dentro do horizonte ficam impedidas pelo banco. Ainda pode haver acervo dos dois lados do horizonte. Estado da migration em produção [nao verificado]. `app/docs/BACKLOG.md:942`, `app/chamados/services/fio.py:2257-2271`, `app/chamados/services/fio.py:2470-2474`, `app/chamados/services/fio.py:2494-2508`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:31-66`

**O segundo achado procede em código.** `admin_decidiu_sem_ato()` seleciona pelo estado legado, pelo horizonte e pela ausência de decisão. O apply repete a seleção sob trava e pode gravar `SILENCIO` para uma pergunta sobre retratada. É uma linha nova no histórico da decisão. O efeito na tela de DP ou do colaborador fica [nao verificado]. O operador, no dry, tem o total de retratadas e a seleção de `sem_ato`, sem o cruzamento dos dois. O aval exclui a retratada como fato e proíbe gerar ou reatar pergunta sobre ela. O destino do mérito entre duas linhas históricas e a autorização para reconstruir esse `SILENCIO` ficam [nao verificado]. Exemplo da lacuna: uma das duas linhas tem resposta histórica e a outra tem carimbo legado sem ato. `app/chamados/management/commands/backfill_decisoes_pergunta.py:121-135`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:328-365`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:519-522`, `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1973-1975`

**Sonda, censo e diff.** Cruzar `perguntas_sobre_batida_retratada().pks` com `admin_decidiu_sem_ato()` e, em separado, agrupar as retratadas pela chave real do índice. Exibir grupos pré-horizonte, mistos e elegíveis à 0053, com pessoas e dias distintos em cada ramo e na união. Dinheiro errado exportado [nao verificado]. Leitores diretos: `universo_do_grupo`, `grupos_de_colisao`, backfill, dedup e guarda 0053. Escritores atuais: apply do backfill, via `DecisaoPergunta.registrar` e `retratar_para_canonica`. Menor diff para a lista: `backfill_decisoes_pergunta.py` e seu teste, com predicado compartilhado em `fio.py` se houver segundo leitor. RED: duas linhas da mesma retratada, uma de cada lado do horizonte, → um grupo no aviso e zero eleição pelo fecho. Mutante: usar o fecho para montar o aviso. RED do cruzamento: retratada elegível a `sem_ato` → aparece na lista antes do apply. Mutante: retirar a interseção. A escrita histórica só entra em eventual obra com decisão sobre o mérito. `app/chamados/services/fio.py:2401-2436`, `app/chamados/services/fio.py:2447-2512`, `app/chamados/management/commands/dedup_perguntas_fato.py:59`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:335-365`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:36-46`

### 3. RETRATADA-CONVERSA-E-REABRIR

**TEXTO/AVISO enquanto se mede. O corte segue parcial.** Na emissão, a última batida é consultada pelo juiz do turno quando falta a data. Sem dia, pergunta de hora é pulada e fica no log. Se a execução alcança o ramo sem dia de outro tipo, abre conversa sem transportar a origem consultada. Portanto, esse ramo perde a distinção entre conversa legítima e uma tentativa que partiu de episódio retratado. Conversa legítima, como a de âncora de ciclo, grava dia civil. Na correção, uma pergunta respondida sem carimbo passa pelo critério de corrigibilidade mesmo com origem retratada. Se enviada ao escritor, o lote pode guardar a foto da resposta e zerar resposta, validação e carimbo. A via terminal `motivo_retratado` protege a própria linha da pergunta. A retratação da batida de origem é uma condição diferente. O colaborador pode pedir correção no HTML e no app, e a supervisão vê a contagem anunciada no modal. Ocorrências reais por rota [nao verificado]. `app/chamados/services/disputa_emissao.py:394-462`, `app/chamados/services/disputa_emissao.py:1414-1423`, `app/chamados/models.py:2910`, `app/chamados/models.py:3331-3339`, `app/chamados/models.py:3908-3947`, `app/chamados/juizes.py:1712-1716`, `app/chamados/juizes.py:1980-1985`, `app/chamados/views.py:1338`, `app/api/views.py:2673`, `app/templates/chamados/partials/modal_fio.html:405-411`

**Sonda e menor diff.** Testar `gerar_perguntas_disputa()` nos contextos de emissão com origem conhecida, interceptando a abertura antes de escrever. No acervo, cruzar o contador da retratada com a saída de `perguntas_corrigiveis()` e com os alvos das chamadas diretas de `reabrir_para_correcao()`. Contar a união de pessoas cujo nascimento ou correção indevidos seriam recusados e separar dias do turno, referências gravadas e tentativas sem dia. A taxa de conversas antigas atribuíveis à retratada e dinheiro errado exportado ficam [nao verificado]. O menor diff de obra, se a medida habilitar, conserva a origem no chamador até a decisão e usa a mesma recusa tipada na seleção e no escritor de correção sob trava, antes da foto, do update e do evento. A exclusão deve aparecer na contagem já usada pela tela. `app/docs/PROMPTS.md:1986`, `app/docs/RELATO-ARQUIVO.md:47359`, `app/chamados/models.py:4239-4254`, `app/chamados/services/fio.py:2114-2128`, `app/chamados/services/disputa_emissao.py:1696-1751`

**Censo e REDs.** Nascimentos de conversa entram pela emissão, pela âncora e pela ação administrativa, todos em `PerguntaDisputa.abrir_conversa`. A seleção da correção tem como leitores a tag do modal, a supervisão sob trava e a porta do colaborador. O escritor também recebe validação, materialização e o comando de cura do limbo. Alterar `app/chamados/services/disputa_emissao.py`, `app/chamados/juizes.py` e testes dessas portas. RED de emissão: episódio R do mesmo colaborador com caminho que iria virar conversa → recusa `batida_retratada`, zero pergunta. Mutante: descartar o episódio antes da decisão. RED de correção: R respondida sem carimbo ao lado de K legítima → tela anuncia uma, POST direto de R grava zero ato e zero update, K volta a pendente. Mutantes: retirar o filtro da seleção e retirar, em outro ensaio, a guarda do escritor. A tela de marc ação retratada é uma raia adjacente. O diff proposto usa as portas da pergunta e a contagem existente do modal. `app/chamados/services/disputa_emissao.py:449`, `app/chamados/services/disputa_emissao.py:1416`, `app/chamados/services/acoes_disputa.py:105-117`, `app/chamados/services/acoes_disputa.py:272`, `app/chamados/templatetags/chamados_tags.py:247-248`, `app/chamados/models.py:2690-2729`, `app/chamados/views.py:1426-1434`, `app/chamados/services/validacao.py:1033`, `app/chamados/services/materializacao.py:1383`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`, `app/docs/BACKLOG.md:2268`

### 4. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA

**TEXTO/AVISO ao operador enquanto se mede.** O Django Admin registra `JustificativaAdmin` editável. Ali é possível gravar `aprovada` fora das rotas que atribuem autor e instante, invalidam o fechamento e tentam encerrar a cobrança de origem. O DP tem esses efeitos na aprovação individual, no lote de aprovação e na materialização de saída. O fechamento lê a justificativa aprovada, e a origem pode seguir cobrando se a gravação veio do admin. A trilha da porta e o aviso ao colaborador estão no fluxo de DP. A existência e o conteúdo de entradas do log próprio do Django Admin em produção ficam [nao verificado]. O aval é aprovação e encerramento no mesmo atomic, com as guardas da origem. `app/ponto/admin.py:18-22`, `app/ponto/services/justificativa.py:37-68`, `app/ponto/services/justificativa.py:225-273`, `app/ponto/services/justificativa.py:528-558`, `app/ponto/views.py:1873-1916`, `app/ponto/services/fechamento.py:871-881`, `app/docs/PROMPTS.md:1616`, `CLAUDE.md:26-28`

**Medida e menor diff.** Buscar mudanças de status atribuíveis ao admin e cruzar com a trilha de aprovação e com a origem viva. Interceptar a escrita de `encerrar_chamado_de_origem()` para separar os casos que a porta fecharia das retenções por irmã ou outra justificativa. Contar pessoas e dias por competência. O número de mudanças atribuíveis ao admin e o dinheiro errado exportado ficam [nao verificado]. Lista provisória para o DP tratar pela porta existente. Se a medida habilitar obra, o menor diff é aplicar o `SoLeitura` já usado em `AusenciaAdmin`, com teste no admin. `app/ponto/services/justificativa.py:37-68`, `app/chamados/reconciliador.py:442-466`, `app/core/models.py:285`, `app/core/admin.py:53-74`, `app/ponto/admin.py:37-45`, `app/docs/BACKLOG.md:952`

**Censo e RED.** A aprovação vem pelo individual e pela célula, pelo lote, pela materialização e pelo admin genérico. Os escritores vizinhos são os cadastros do pedido web/API, a rejeição individual, a rejeição em lote e a rejeição automática. Leitores da classe afetada: lista do DP, fechamento e encerramento da origem. Alteração em `app/ponto/admin.py` e no selo `app/core/tests/test_admin_so_leitura.py`. RED: operador autorizado a ver uma justificativa pendente consegue consultá-la, e uma tentativa de gravar `aprovada` pelo admin fica recusada sem mudar estado. A aprovação pela porta do DP invalida o fechamento e tenta fechar a origem no mesmo ato. Mutante: remover `SoLeitura` da classe. Há vizinhança direta com **DP-LOTE-SEM-TRAVA** em `ponto/views.py`. O diff proposto fica no admin. **LOST-UPDATE-AUSENCIA** é precedente de porta e trilha, em outro escritor. `app/ponto/views.py:1715`, `app/ponto/views.py:1783`, `app/ponto/views.py:1842-1916`, `app/ponto/views.py:1938-1954`, `app/ponto/views.py:1990-2007`, `app/api/views.py:1960`, `app/ponto/services/veredito_celula.py:319-345`, `app/ponto/services/justificativa.py:317`, `app/ponto/services/justificativa.py:476`, `app/core/tests/test_admin_so_leitura.py:65-112`, `app/docs/BACKLOG.md:2488`, `app/docs/BACKLOG.md:2665`

### 5. REATAR-ESCREVE-EM-DIA-TRANCADO

**TEXTO/AVISO enquanto se mede. A reata ainda tem caminhos de escrita.** A batida e a emissão chamam a mesma porta. O filtro de órfãs admite a pergunta trancada. A cerca da O261(C) tira a pergunta do HIST novo pelo juiz, mas deixa o HIST legado por igualdade. Com candidato único, pode costurar e chamar o resolver. No `c1`, C6 devolve falso pela própria tranca, o que deixa a pergunta sem resposta passar à tentativa de carimbo `sem_turno_aberto`. Há também a costura direta em candidato vivo. A cerca do HIST verifica competência **entregue**, uma condição diferente da tranca viva. O colaborador já perde a pergunta viva pela leitura do C6 e pode perder a volta esperada ao destrancar se ficar um carimbo. A L-051 preserva a história, e o corte posterior fez o silêncio reversível por leitura de `dia_da_pergunta_trancado`. O toque humano é consultado pelo próprio juiz. `app/ponto/signals.py:242`, `app/chamados/services/disputa_emissao.py:469-475`, `app/chamados/reconciliador.py:1842-1863`, `app/chamados/reconciliador.py:1947-1979`, `app/chamados/reconciliador.py:2002-2028`, `app/chamados/reconciliador.py:403-418`, `app/chamados/services/fio.py:1704-1726`, `app/chamados/juizes.py:1110-1147`, `app/chamados/juizes.py:1621-1627`, `app/docs/LEIS.md:94`, `app/docs/CORTES.md:379`, `app/docs/CORTES.md:523`

**Medida, diff e REDs.** Passar as candidatas reais de `perguntas_orfas_reatavies()` por `reatar_pergunta_orfa()` com interceptação de carimbo, costura, emissão e fecho. Contar somente quem chegaria a uma escrita com a tranca viva no dia da pergunta ou do destino, por ramo e na união. Quantidade atual e erro no exportado [nao verificado]. A primeira fronteira de cura é `app/chamados/reconciliador.py`, usando o juiz já registrado antes de liberar a escrita em cada destino efetivo, e o teste existente da O261(C). Leitores são emissão e reconciliação da batida. Escritores alcançados são `carimbar`/fecho no `c1`, `reapontar_resolvedora` e resolver no HIST, `reemitir_chamado_do_dia` no `c2` e `reapontar_resolvedora` no ramo direto. As alças próximas citadas em x2 precisam entrar no censo da classe antes de alargar o diff. `app/chamados/reconciliador.py:403-418`, `app/chamados/reconciliador.py:951`, `app/chamados/reconciliador.py:1760`, `app/chamados/reconciliador.py:1883`, `app/chamados/reconciliador.py:1976-2028`, `app/chamados/services/disputa_emissao.py:474`, `app/docs/RELATO-ARQUIVO.md:45935`

- Órfã `orfao_14h`, muda, dia trancado e sem turno aberto → zero carimbo e zero fecho. Mutante: liberar o `c1` na tranca. `app/chamados/reconciliador.py:335-376`, `app/chamados/reconciliador.py:403-418`
- Órfã com um chamado histórico que casa por igualdade, inclusive sem data própria mas com destino trancado → zero costura e zero resolução. Mutante: deixar o HIST legado fora da guarda. Os R8/R9 atuais cobrem o alcance novo com intervalo. `app/chamados/reconciliador.py:1949-1967`, `app/chamados/reconciliador.py:2002-2017`, `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:258-282`
- Destino vivo de dia trancado → zero costura direta. Mesmo caso com a tranca levantada pelo juiz → volta ao fluxo ordinário. Mutante: aplicar a guarda só depois da derivação que já encontrou o destino vivo. `app/chamados/reconciliador.py:1913-1915`, `app/chamados/reconciliador.py:2023-2028`, `app/chamados/juizes.py:1110-1117`

### 6. TRAVA-COLAB-X-DISPUTA

**FECHA SEM OBRA para a inversão nominal do backlog.** O aval de outubro registrou `Disputa → Colaborador` naquele HEAD e mandou reproduzir a hipótese. A ordem vigente na cópia é `Colaborador → Disputa → Chamado → Pergunta`. A retratação adquire o universo do colaborador antes da transição e do signal. O signal pode chegar ao cartório, e há uma postergação explícita para lavras que exigem a trava da entrega. `ChamadoColaborador.abrir`, o repasse dos órfãos e a declaração de texto passam pela catraca com Colaborador primeiro. A composição descrita em x1 perdeu o lado inverso. Isso responde à hipótese por leitura do código. Execução concorrente e incidentes reais percebidos pelo operador, DP ou colaborador [nao verificado]. `app/docs/BACKLOG.md:948`, `app/docs/PROMPTS.md:1604`, `app/docs/PROMPTS.md:1971`, `app/chamados/models.py:969-973`, `app/chamados/models.py:3150-3228`, `app/chamados/reconciliador.py:571-599`, `app/chamados/signals.py:222-230`, `app/ponto/services/cartorio.py:2421-2447`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/chamados/services/declaracao_texto.py:290-304`

**Prova que faltaria para reabrir.** Em banco de teste, instrumentar a catraca e executar a retratação no atomic externo em paralelo com repasse ou declaração para o mesmo colaborador. A ordem esperada é a mesma nos dois lados. Mutante do selo: adquirir Disputa antes de Colaborador no repasse. Para impacto, contar transações da composição de fato abortadas e os colaboradores e dias distintos ligados a elas. Sem banco nem log, esse número e erro exportado ficam [nao verificado]. Cadastro e rótulo não ordenam locks. O diff é zero para a hipótese nominal. O repasse tem chamador em `detectar_ausencias`; a hipótese examinada usa as travas de chamados e disputas, em vez dos escritores de ausência da raia LOST. `app/chamados/tests/test_e1_v7_catracas.py:387`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/ponto/management/commands/detectar_ausencias.py:816-828`, `app/docs/BACKLOG.md:2665`

### 7. C6-TETO-MARCO-PENDENTE

**TEXTO/AVISO enquanto se mede e se fecha o resultado esperado.** O cartório grava `pendente=True, acesa=None`. C6 já protege a pergunta contra absolvição por veredito provisório sem luz confirmada. Ainda devolve `True` direto quando o veredito do dia acusa. Em pausa, a leitura booleana também deixa `None` e `False` com o mesmo efeito no `all()`. Isso prova a

[truncado em 20000 de 27987 caracteres]

## 13/12 18:20 · sessao 62e3e76b4588 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar as falhas de lançamento com upload e de contagem do cron, depois rodar os REDs | onde: app/ponto/services/ausencia.py:702

## BLOQUEIO

1. **O lançamento aprovado ainda pode desfazer a linha e deixar o arquivo novo.** A c7 colocou o SELECT de `_insumo_da_folha` no `atomic` do `save`, mas `_acordar_projecao` ainda consulta o teto quando o insumo que entrou na folha tem `data_fim=None`. Se essa consulta falhar, `_lancar_ausencia` ainda não devolveu a linha. O `atomic` externo desfaz o INSERT e a limpeza encontra `linha=None`. O painel produz esse caso com lançamento aprovado, upload e um dia. No INSS, a limpeza da view também depende de `criar_ausencia` já ter retornado. A consulta já podia falhar na main, onde o lançamento comum em autocommit já teria confirmado a linha. **A obra criou a combinação de linha desfeita e arquivo órfão.** O teste da c8 falha em outro SELECT. Incidência [nao verificado]. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:228`, `app/ponto/services/ausencia.py:427`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:664`, `app/ponto/services/ausencia.py:702`, `app/ponto/models.py:915`, `app/ponto/views.py:2631`, `app/ponto/views.py:2655`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`.
2. **O cron pode perder a transição e ainda contá-la como vencida.** As consultas de Pauta aberta e de autor rodam depois da mudança de estado, dentro do `atomic` do item e fora do savepoint de `escrever`. Um erro SQL que aborte a transação é capturado em `_pauta_de_vencido`, que devolve `False`. Se o encerramento da transação resultar em rollback silencioso, o laço soma `fila=1`, `vencidos=1`, `pautas=0` apesar de a ausência continuar em `aguardando_documento`. Uma falha no próprio `escrever` tem savepoint e pode deixar a transição confirmada com `pautas=0`. A main já aceitava transição sem Pauta em caso de falha na Pauta, mas a transição já estava confirmada antes dessas consultas. **A obra criou a possibilidade de contar uma transição desfeita no cron de produção.** Resultado executado e incidência [nao verificado]. `app/ponto/services/ausencia.py:1316`, `app/ponto/services/ausencia.py:1350`, `app/ponto/services/ausencia.py:1396`, `app/ponto/services/ausencia.py:1422`, `app/pautas/services.py:175`, `app/config/crons.py:766`.

A cópia contém o código e os testes finais, mas veio sem metadados Git. A comparação com a main e a c6 usa o material colado. O texto recebido termina no meio do laudo da c6, antes das linhas raspadas de produção, do laudo separado da escalada e de `x_mutantes.txt`/`x_red.txt`. Identidade Git, ocorrências em produção, resultados do recorte final e resultado nominal dos mutantes [nao verificado]. [nao verificado]

## 1. Decisões D1–D9 da c7

| Decisão | Veredito |
|---|---|
| D1 | **Cumprida.** `order_by('pk')`, transação única e rollback do dry. O teste observa os dois FOR UPDATE em dias já vivos. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:98`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`. |
| D2 | **Cumprida na fronteira pedida.** O commit da própria porta limpa criada ou reaberta, e a viva devolvida fica fora. Os dois testes distinguem essas saídas. `app/ponto/services/ausencia.py:440`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:487`, `app/ponto/services/ausencia.py:1488`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`. |
| D3 | **Mudança literal cumprida, garantia incompleta.** O SELECT pedido está com o `save`. O evento e o acordador seguem na cauda, inclusive em férias. A premissa sobre o acordador falha no SELECT do teto. O selo estrutural já tinha mudado contra a main para reconhecer `_lancar_ausencia`. `app/ponto/services/ausencia.py:185`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:690`, `app/ponto/services/ausencia.py:702`, `app/ponto/services/ausencia.py:1549`, `app/ponto/tests/test_lote7_selo_escritor_acorda.py:303`. |
| D4 | **Cumprida.** A releitura compara só `colaborador_id`. Se a nova Empresa estiver fora das travas, o cartório permite a lavra ordinária e adia após o commit a que exige a entrega. O teste c3 distingue os dois campos e o c7 exige dois vencidos. `app/ponto/services/ausencia.py:95`, `app/ponto/services/cartorio.py:2426`, `app/ponto/services/cartorio.py:2445`, `app/ponto/services/cartorio.py:2495`, `app/ponto/tests/test_lost_update_ausencia_c3.py:76`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`. |
| D5 | **Cumprida.** Gate e foto usam a peça local. O teste recusa o clique na irmã e aprova o grupo pela raiz. O dublê perdeu o campo da referência. `app/ponto/services/ausencia.py:856`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1190`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1785`. |
| D6 | **Cumprida no predicado.** Status e prazo governam a fila, férias ficam fora e a peça local não exclui. C5 conserva a corrida do prazo. A falha de Pauta do bloqueio 2 fica fora dessa prova. `app/ponto/services/ausencia.py:1334`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`, `app/ponto/tests/test_lost_update_ausencia_c5.py:356`. |
| D7 | **Cumprida por leitura.** Os seis casos estão no arquivo da c7, com relógio fixo, ganchos de SQL e sem função criada em laço capturando variável. Ruff desta cópia [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:25`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`. |
| D8 | **Entregue no anexo.** Os sete patches e os testes esperados estão na entrega colada. Aplicabilidade nesta cópia e mortes observadas [nao verificado]. Os alvos de teste estão em `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D9 | **Inventário entregue, com uma correção.** A view da main já substituía tipo vazio pelo tipo da foto. A obra deslocou o fallback para a linha travada. A entrega também registra que o acordador pode consultar o teto, consequência examinada no bloqueio 1. `app/ponto/views.py:3044`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:228`. |

## 2. Quem escreve e quem lê

| Campos | Escritores e leitores de produção |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Lançamento e edição escrevem as entradas. `Ausencia.save` deriva fim, dias e minutos. Transição e curador persistem os derivados. Leem sobreposição, precedência, folha, cartório e H06. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:759`, `app/ponto/services/ausencia.py:1114`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:881`, `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:430`, `app/folha/export.py:70`, `app/ponto/signals.py:142`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:144`. |
| `status`, `prazo_documento` | Lançamento inicializa. Transição escreve o estado e limpa prazo. Rejulgamento e reabertura repõem prazo. Anexo, DP e cron delegam à transição. Férias têm escritor próprio de `status`. Leem cron, painel, app, folha e consumidor de chamados. `app/ponto/services/ausencia.py:580`, `app/ponto/services/ausencia.py:802`, `app/ponto/services/ausencia.py:1103`, `app/ponto/services/ausencia.py:1156`, `app/ponto/services/ausencia.py:1334`, `app/ponto/services/ausencia.py:1482`, `app/ponto/services/ausencia.py:1655`, `app/ponto/views.py:2845`, `app/api/views.py:3066`, `app/folha/export.py:87`, `app/ponto/signals.py:277`. |
| `documento`, `descricao` | Lançamento, anexo e reabertura gravam a peça. Lançamento, edição, decisão e reabertura gravam o texto. Leem gate, download, reenvio, lote de atestados, cartas de troca e backfill de férias. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:764`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1151`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1475`, `app/ponto/services/ausencia.py:1674`, `app/ponto/views.py:2206`, `app/api/views.py:1807`, `app/ponto/services/atestados_lote.py:46`, `app/ponto/portas/celula.py:801`. |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Lançamento aprovado e decisão põem os carimbos. O modelo deriva a data faltante. Aprovação com período e correção do período gravam as horas. Edição, curador, período e rejeição de férias incluem `atualizado_em`. Leem cartão, cobertura parcial, cartório e reversão H06. `app/ponto/services/ausencia.py:594`, `app/ponto/services/ausencia.py:763`, `app/ponto/services/ausencia.py:1174`, `app/ponto/services/ausencia.py:1226`, `app/ponto/services/ausencia.py:1657`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:827`, `app/ponto/models.py:881`, `app/ponto/services/dia_decidido.py:555`, `app/ponto/turnos.py:2731`, `app/ponto/services/cartorio.py:383`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:154`. |
| `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100`, `criado_em`, `documento_referencia` | INSERT grava identidade, autor, origens e opção de HE. O modelo carimba criação. Backfill/reversão gravam a FK de férias. A referência documental é lida por download e grupos, e tem `SET_NULL` na exclusão da raiz. Escritor atual de negócio da referência [nao verificado]. Dono é lido no escopo e na trava, autor no gate, chamado na origem do ato, agendamento no espelho e criação na ordenação da API. Leitor de `Ausencia.hora_extra_100` [nao verificado]. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:599`, `app/ponto/services/ausencia.py:1759`, `app/ponto/services/ausencia.py:1868`, `app/ponto/models.py:789`, `app/ponto/models.py:804`, `app/ponto/models.py:826`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:885`, `app/ponto/views.py:2206`, `app/api/views.py:1817`, `app/core/juizes.py:509`. |

**FILA — composição pela foto, herdada e com produtor.** Os dois saves integrais saíram e `mudar_estado` relê. Rejeição em lote e cancelamento individual/em lote ainda montam `descricao` com o texto anterior à trava. Se Corrigir gravar uma descrição nesse intervalo, `decidir` pode sobrescrevê-la com o texto composto pela view. O antes da auditoria de cancelamento também vem da foto. A preservação de CID na árvore F3 [nao verificado]. `app/ponto/services/ausencia.py:769`, `app/ponto/services/ausencia.py:1092`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1915`, `app/ponto/views.py:2494`, `app/ponto/views.py:2530`, `app/ponto/views.py:2978`, `app/docs/BACKLOG.md:2658`.

## 3. Pares de trava e duração

| Caminhos que se cruzam | Comparação |
|---|---|
| Lançamento ou ato genérico × INSS, Resolver ou lançamento concorrente | A porta genérica toma Empresa → Colaborador → Ausência ou chave do INSERT. O caminho inverso da main era Ausência/chave → signal → Empresa → Colaborador. A obra fecha essa volta entre produtores genéricos antes da consulta de conflito. INSS e Resolver já entram com Colaborador, e a lavra que exige Empresa é adiada. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:437`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:1055`, `app/ponto/services/cartorio.py:2422`, `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`. |
| Abandono × regularização externa de um fio com vários donos | A c6 podia tomar os mesmos Colaboradores em sequência inversa, inclusive em dias já vivos que na main retornavam antes da lavra. Hoje o abandono percorre PK crescente e a regularização toma o conjunto em PK crescente antes de Disputa e Chamado. A inversão específica fechou. `app/ponto/management/commands/marcar_abandono_provisorio.py:35`, `app/ponto/services/ausencia.py:558`, `app/api/views.py:2964`, `app/chamados/services/regularizacao_ext.py:104`, `app/chamados/models.py:3180`. |
| Plantio × ato genérico com lavra síncrona | Plantio toma Colaborador → Disputa → Chamado → Pergunta → Ausência. No sentido inverso, o save da ausência pode chegar a Disputa/Chamado pela lavra. O Colaborador comum serializa os dois caminhos. A main já tinha essas chamadas e também podia entrar pela Ausência sem a trava inicial do dono. Ciclo que feche por vínculos entre donos diferentes [nao verificado]. `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:2338`, `app/chamados/services/materializacao.py:2463`, `app/chamados/models.py:3201`, `app/ponto/services/cartorio.py:1090`, `app/ponto/services/cartorio.py:1128`, `app/ponto/signals.py:299`. |
| Troca de plantão × ato genérico | A troca toma as Ausências e depois os Colaboradores. INSS/Resolver já ofereciam a volta na main pela reabertura. Corrigir, Anexar e outros atos ampliam o lado Colaborador → Ausência. **FILA.** Chamador de produção da troca [nao verificado]. `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:812`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:1145`, `app/ponto/views.py:2628`. |
| Férias × portas de Empresa/Colaborador/Ausência | Cancelar ou remarcar toma Agendamento → Período → Ausência e o signal pode pedir Empresa e Colaborador. Agendamento novo começa pelo Período. O backfill trava Agendamentos com o Período no join e depois Ausências. São caminhos herdados. A porta genérica recusa a derivada antes da trava, e a consulta de conflito é leitura. A volta que feche ciclo sobre o mesmo Agendamento, Período ou espelho [nao verificado]. `app/ferias/services.py:575`, `app/ferias/services.py:636`, `app/ferias/services.py:691`, `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:1644`, `app/ponto/services/ausencia.py:1835`, `app/ponto/turnos.py:2950`. |

**Quem já entra em transação.** INSS entra com Colaborador, assim como Resolver. O plantio pode entrar com Colaborador, Disputa, Chamado e Pergunta. A resposta simples materializa depois do seu `atomic` local, embora uma transação do chamador possa sobreviver. O backfill do fio toma Empresas antes dos donos. A regularização de turno entra após a Justificativa, cujo signal pode já ter tomado Empresa/Colaborador. O abandono entra pelo `atomic` do comando e acumula travas. Férias entram pelo agendamento ou período quando a origem os detém e passam pelo ramo que pula as travas genéricas. `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:2463`, `app/chamados/services/disputa_emissao.py:1520`, `app/chamados/services/disputa_emissao.py:1632`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/ponto/services/regularizacao.py:87`, `app/ponto/signals.py:188`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/ausencia.py:437`.

**Por quanto tempo.** A batida comum não cria ausência. Sua lavra síncrona e o recálculo pós-commit podem esperar a mesma Empresa. No app, PWA, painel comum e copiloto, Empresa fica presa desde antes do conflito até o commit ou rollback da porta. O anexo do reenvio pode tomar Empresa de novo em outro ato. Na aprovação/rejeição individual de intervalo, a trava dura até o fim do grupo. Nos lotes HTTP, até o fim de cada item. No cron de documentos, até o fim do item com ação, inclusive Pauta, antes do push. No passivo de status e no curador, por linha. No H06, também no dry e durante `fsync` no apply. Na regularização, até o fim da Justificativa, ausências, chamados e auditoria no mesmo `atomic`. No abandono, da primeira chamada que toma Empresa até o fim de **todo** o comando, inclusive no dry. Na main isso dependia de uma escrita disparar lavra elegível. Agora vale mesmo se todos aqueles dias já estiverem cobertos. Essa retenção alcança o TXT da mesma empresa. Tempos e volume real de espera [nao verificado]. `app/ponto/registro_batida.py:222`, `app/ponto/registro_batida.py:254`, `app/ponto/services/fechamento.py:2216`, `app/ponto/services/ausencia.py:437`, `app/api/views.py:1809`, `app/ponto/views.py:2766`, `app/core/views_ia.py:997`, `app/ponto/views.py:2451`, `app/ponto/views.py:2870`, `app/ponto/views.py:2942`, `app/ponto/services/ausencia.py:1316`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/services/ausencia.py:1903`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:255`, `app/ponto/services/regularizacao.py:142`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/folha/views.py:135`.

## 4. Nascimento, reabertura e reenvio

| Chamador | Saída observável |
|---|---|
| App | INSERT devolve HTTP 200 `ok` com ID e abre chamado no DP. Viva da mesma chave ou rejeitada reaberta devolve 200 `ja_recebido` com o mesmo ID. Com upload, a reabertura já o grava, e a viva só recebe o upload se o campo local ainda estiver vazio. Veto `sobreposicao` vira 409 com aviso. Outras recusas da criação viram 400, inclusive `estado_mudou` se alcançar esse ramo. Erro de banco sobe e o anexo do reenvio está fora da captura da criação. `app/api/views.py:1777`, `app/api/views.py:1785`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:484`, `app/ponto/services/ausencia.py:1145`, `app/ponto/services/ausencia.py:1488`. |
| Painel, PWA e copiloto | Usam veto no lançamento. Recebem a criada ou a rejeitada reaberta. Viva conflitante pode recusar. O PWA tem veto antes da porta e usa o estado devolvido para orientar o usuário. Painel e PWA traduzem recusa de negócio. O PWA também traduz outras exceções em erro de tela. `app/ponto/views.py:2631`, `app/ponto/views.py:2661`, `app/ponto/views.py:2754`, `app/ponto/views.py:2773`, `app/ponto/views.py:2785`, `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:997`. |
| Abandono e regularização de turno | `garantir_ausencia` devolve `(linha, True)` no INSERT e `(linha, False)` na devolução por conflito ou na reabertura. Só o INSERT aumenta o contador. Erro de banco desfaz a transação do chamador. `app/ponto/services/ausencia.py:525`, `app/ponto/services/ausencia.py:558`, `app/ponto/services/ausencia.py:707`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/regularizacao.py:116`. |
| Resolver, plantio e férias | Resolver usa a linha para anunciar o ato e traduz `AusenciaInvalida`. Plantio pede `retornar_mesmo_tipo`, pode receber a viva ou reaberta e segue a materialização. Férias passam a origem e contam a chamada bem-sucedida como criada. Recusa de negócio do espelho entra no relatório de recusadas. Erro de banco segue além desse `except`. `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:1144`, `app/ponto/services/ausencia.py:541`, `app/ponto/services/ausencia.py:1549`. |
| Reversão e upload direto | Reversão exige motivo e rejeitada atual. A view de reversão não envia upload. No upload do app, o filtro exige a própria ausência e a porta reconfirma aberta, com 404 se sumir e 409 se deixar de estar aberta. O painel pode substituir em qualquer estado permitido pela guarda de férias. `app/ponto/services/ausencia.py:1459`, `app/ponto/views.py:2813`, `app/api/views.py:3062`, `app/api/views.py:3095`, `app/ponto/views.py:2224`. |

**Disco e commit.** Veto anterior ao save não grava no storage do mo

[truncado em 20000 de 37418 caracteres]

## 13/12 18:19 · sessao e339aa80c559 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir o juiz duplo da ausência parcial e fechar o recorte dos avisos | onde: app/chamados/services/materializacao.py:83

Usei a cópia entregue no diretório do hash indicado. A cópia veio sem `.git`, então a identidade do commit e a execução dos testes ficam [nao verificado]. Os casos RED abaixo são especificações para verificação. A análise ficou em leitura. [nao verificado]

O número de entrada é **colaboradores distintos com efeito comprovado**, acompanhado de dias por colaborador. Com menos de 10 e sem dinheiro errado já exportado, o destino é cadastro, aviso ou lista. Para verificar dinheiro, a sonda lê o TXT vigente pelo K6 e compara as rubricas com o devido pela porta real, em memória, com os fatos da época quando disponíveis. Divergência de estado, número de chamados e hash diferente, isoladamente, deixam o erro financeiro [nao verificado]. A lei posterior L-113 prevalece fora da guarda nos termos de DINHEIRO 2. Neste parecer, o destino de uma divergência entregue é leitura e Pauta DP, conforme o recorte pedido. `CLAUDE.md:233–238`, `app/folha/export.py:668–706`, `app/ponto/services/fechamento.py:627–653`, `app/docs/LEIS.md:127,160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:29–40`.

## 1. BUG-PAR-F6-EXPORTADO — FECHA SEM OBRA

- **Já faz.** O F6 lê a competência do turno e a do instante civil e trata `FechamentoMensal.status` `aprovado` e `exportado` no mesmo ramo. Na tentativa de **criar** a batida administrativa, a recusa do chokepoint volta pelo par como L2, `COMPETENCIA_APROVADA`, com devolução ao admin. Se já existe batida compatível, há ramo de reaproveitamento. O K6 consulta a entrega efetiva do TXT e tem precedência. Com entrega, card e modal retiram o botão Validar. Com F6 sozinho, esses dois leitores mantêm o botão e a porta devolve a recusa ao toque. O Resolver do dia expõe o impedimento em sua própria lista de ações. `app/ponto/janelas.py:87–103`, `app/ponto/registro_batida.py:204–210`, `app/chamados/services/materializacao.py:933–949,1022–1028,1594–1599,1703–1726`, `app/chamados/services/validacao.py:837–861,883–898`, `app/templates/chamados/partials/_pergunta_card.html:48–54`, `app/templates/chamados/partials/modal_fio.html:237–285`, `app/colaboradores/services/calendario.py:106–132`.
- **Quanto afeta.** A frequência em produção e dinheiro errado já exportado estão [nao verificado]. A sonda percorre perguntas respondidas no universo de `estado_aplicacao_pergunta`, usa `competencia_do_fato`, o K6 e `competencia_fechada`, e devolve colabs e colab-dias em F6 com status `exportado`, discriminando entrega e reaproveitamento. O número decisório seria o de colabs em que uma criação indevida passasse ou a recusa divergisse do contrato. `app/chamados/services/materializacao.py:876–914,933–949,968–1028`, `app/ponto/janelas.py:87–103`.
- **Menor diff e lei.** A lacuna remanescente é o selo. Parametrizar a matriz L2 em `app/chamados/tests/test_bug_par_volta.py:220–270`. RED com par que precisa criar batida, mensal `exportado` e K6 falso deve devolver L2, motivo e trilha, com zero batidas novas. Mutante retira `exportado` de F6. Controle com TXT vigente deve cair em K6 primeiro. Mutante inverte a precedência. O O44 sustenta a diferença entre toque e recusa. O x1 registra o teste fora da c4 e o x2 fornecido deixa o literal desse complemento [nao verificado]. O diff de teste passa pela porta da saída noturna, cujo trabalho em curso cita `validacao.py`. `app/docs/CORTES.md:378,486`, `app/docs/PROMPTS.md:2435`, `app/chamados/tests/test_bug_par_volta.py:326–348`, `app/docs/BACKLOG.md:2602`.

## 2. TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO — TEXTO/AVISO

- **Já faz.** No plantio, `t1` é o tipo do marco cobrado e `t2` é o candidato mais próximo na grade. Quando divergem, prevalece `t1` e a divergência vai à observação interna. A validação comunica o resultado geral. O espelho do colaborador entrega hora, tipo e origem, e o calendário já marca um flip posterior com sua trilha. A escolha de tipo do HJ-092 está cumprida. O aviso específico segue pendente. O x2 registra a fila, mas o momento do aviso, o canal e se «trocar» inclui flip posterior ficam [nao verificado]. `app/docs/PROMPTS.md:2239`, `app/docs/RELATO-ARQUIVO.md:46332`, `app/chamados/services/materializacao.py:547–611,749–776,1760–1786`, `app/chamados/services/validacao.py:905–915`, `app/api/views.py:1436–1442,2502–2518`, `app/templates/colaboradores/partials/_calendario_grade.html:136`.
- **Quanto afeta.** O recorte traz **15 casos em que `t2` estava certo**, destinados à lista por colab-dia, e **469 sem ação**. Colaboradores distintos, dias distintos, flips posteriores e dinheiro errado já exportado estão [nao verificado]. A sonda chama `_tipo_pelo_marco` sobre perguntas de hora e a grade autorizada, cruza atos de criação efetiva e reaproveitamento e deduplica por colaborador e dia do turno. Se o escopo incluir flip, cruza os atos de `ACOES_FLIP` por `batida_id`. O número decisório é o de colabs em que a divergência visível exige aviso, com as 15 linhas tratadas pela lista já decidida. `app/docs/PROMPTS.md:2239`, `app/chamados/services/materializacao.py:547–611,1585–1599,1703–1716`, `app/ponto/services/flip_batida.py:64–103`, `app/ponto/turnos.py:3079`.
- **Origem, censo e selo.** Adotei como menor saída o aviso preventivo nas perguntas de hora. “O tipo da batida segue o marco cobrado. Confira o tipo e a hora no espelho.” Leitores a alterar são o card e o modal do admin e a apresentação da pergunta no payload do colaborador. O consumo do campo pelo cliente instalado está [nao verificado]. Escritores atuais do fato são o plantio e a porta de registro. O flip posterior tem escritor próprio. RED pergunta de hora exibe a frase no admin e no payload, enquanto pergunta de escolha fica fora. Mutante exibe a frase em toda pergunta. Para um aviso seletivo pós-ato, a testemunha precisa ler o resultado efetivo do plantio, com RED `t1=S`, `t2=E` → nasce `S` e aparece o aviso, e reaproveitamento ou recusa → zero aviso de criação. Mutantes escolhem `t2` ou confundem reaproveitamento com criação. O aviso preventivo evita o calendário da obra de tela retratada e o caminho de plantio da saída noturna. Regem o corte HJ-092 e L-001, L-002 e L-007. `app/templates/chamados/partials/_pergunta_card.html:54`, `app/templates/chamados/partials/modal_fio.html:285`, `app/api/views.py:1126–1146,2502–2518`, `app/chamados/services/acoes_disputa.py:67–74`, `app/chamados/services/materializacao.py:786,1594–1599,1703–1716,1760–1786`, `app/ponto/services/flip_batida.py:10–61`, `app/docs/BACKLOG.md:2268,2602`, `app/docs/LEIS.md:59–60,65`.

## 3. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — TEXTO/AVISO

- **Já faz em parte.** Criar mostra o texto da exceção. Editar identifica parte dos fatos da outra ausência e marca o campo. Aprovar passa pelas guardas existentes de documento, período e transição, e a aprovação em lote agrega recusas. O corte pede número, tipo, período inteiro, status, presença de documento, motivo e ações disponíveis na tela. Essa entrega segue aberta. “Aprovar como está” só pode aparecer onde a porta atual já permite a ação. A regra é L-002, com os fatos do juiz plural e a precedência existentes. `app/docs/CORTES.md:497`, `app/docs/LEIS.md:60`, `app/ponto/views.py:2439–2475,2661–2662,2837–2894,3033–3061`, `app/ponto/services/ausencia.py:637–644`, `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:136`.
- **Quanto afeta.** O aval traz **1 colaborador nominal**, col298, com #5209 e #5210. Frota, dias recusados e dinheiro errado já exportado estão [nao verificado]. A sonda cruza os registros de recusa por rota e código com a ausência e seu período, e usa `ausencias_sobrepostas` e `linha_que_veta` para confirmar quem barrou, excluindo a própria linha na edição. Criação e lote podem deixar identificadores fora do registro. Nesses ramos, uma varredura de cadastros mede exposição. A contagem decisória de recusas reais exige os eventos identificáveis. `app/docs/CORTES.md:497`, `app/core/recusa_critica.py:70–92`, `app/core/respostas.py:150–179`, `app/ponto/views.py:2439–2475,2661–2662,3033–3061`.
- **Origem e censo.** Enriquecer a recusa com os fatos já lidos, na origem em `app/ponto/services/ausencia.py:429,468,527,576,637–644`, com apresentação em `app/ponto/views.py:2439,2661,2837,2896,3033` e nos três templates abaixo. As portas são criar, editar, aprovar individual, aprovar em lote e editar período. Abrir a outra ausência e rejeitar já têm ações no painel. Escritores de estado são criação, edição e transição em `app/ponto/services/ausencia.py:561–562,646–675,955–989,1083–1124`. A API do colaborador tem contrato próprio. O código `sobreposicao` abrange range, precedência e colisão de constraint. O censo inclui também tipo, origem, férias derivadas, minutos, tipo não parcial e período inválido. A recusa de motivo obrigatório pertence à reversão. `app/ponto/urls.py:54,57,67–68,78`, `app/templates/ponto/lancar_ausencia.html:7–12`, `app/templates/ponto/ausencias.html:213–229,245–269,308–316`, `app/templates/ponto/partials/painel_ausencia.html:148,311–344`, `app/api/views.py:1785–1795`, `app/ponto/services/ausencia.py:327–347,533,565–579,625–641,1045–1049,1280`.
- **RED e concorrência.** #5209 aguardando, com documento, de 26 a 29/10, contra #5210 em 28/10 → cinco fatos, interseção explicada e ações permitidas. Mutante omite o fim. Falta mais recente permitida ao lado de atestado vetante → nomear o atestado. Mutante usa a última linha. INSS sem fim → mostrar prazo indeterminado. Mutante inventa data final. Período inválido ou falta de documento → motivo e ação já previstos. Mutante renderiza a recusa genérica. O diff cruza `ausencia.py` com **LOST-UPDATE-AUSENCIA** e `ponto/views.py` com **DP-LOTE-SEM-TRAVA**. A proibição de `ponto/` do aval de 29/11 era da vaga 3 até o pouso da WRAPPER-2. `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:136,461–469,511–518,536–543`, `app/ponto/views.py:2837–2875`, `app/docs/PROMPTS.md:3289`, `app/docs/BACKLOG.md:2488,2665,2769`.

## 4. TROCA-DE-POSTO-SEM-VINCULO — TEXTO/AVISO

- **Já faz.** A troca no painel grava o posto cadastral e o histórico. O retorno HTMX exibe o novo posto e o retorno comum confirma a vinculação ao posto. A tela de transferência pode alterar também a empresa. Para escala e feriado, a autoridade continua sendo o posto do vínculo que responde pelo dia. Dia sem vínculo tem só o feriado nacional. O corte da autoridade está cumprido e o aviso segue pendente. `app/colaboradores/views.py:329–395,1449–1491`, `app/escala/alimentacao.py:240–298`, `app/core/feriados.py:124–167`, `app/docs/PROMPTS.md:1854`, `app/docs/RELATO-ARQUIVO.md:47865`.
- **Quanto afeta.** No recorte, **45** divergências de posto, **11** em outro município e **1 colaborador em 1 dia com efeito no feriado**, col872 em 08/11, com **zero dinheiro**. O **1** decide a saída simples nesse recorte. Atualização da frota e dinheiro exportado fora dele estão [nao verificado]. A sonda atualiza o comparativo por colab-dia com `vinculo_do_dia_carregado` e `feriados_do_colab`. O aval posterior do caso #237 descreve ação humana para aquele caso. A autoridade continua a mesma pela L-002 e L-099. `app/docs/RELATO-ARQUIVO.md:47865`, `app/docs/CORTES.md:584`, `app/escala/alimentacao.py:301`, `app/core/feriados.py:135`, `app/docs/LEIS.md:60,124`.
- **Diff, censo e RED.** Em `app/colaboradores/views.py:380–395`, acrescentar aos dois retornos do painel “Posto do cadastro B. Para escala e feriado, o vínculo do dia segue no posto A.” Leitores são o formulário HTMX, o diálogo de mensagem e o envelope comum. As quatro portas cadastrais no censo são vincular, transferir, adicionar e remover pelo posto. Escritores de cadastro e histórico estão nos serviços abaixo. RED A→B com vínculo em A → linha B e aviso A/B. Mutante lê A do cadastro já salvo. RED A→A → zero aviso. Mutante alerta sempre. RED vínculo futuro em B com geradora vigente em A → aviso A. Mutante escolhe a escala mais recente. O arquivo do diff fica em `colaboradores/`, fora das cinco obras citadas. `app/templates/colaboradores/partials/painel_vinculo.html:109–125`, `app/templates/core/_dialogo.html:45–52,84–85`, `app/core/respostas.py:159–170`, `app/colaboradores/urls.py:11,43–44,51`, `app/colaboradores/views.py:657–703,1470–1484`, `app/colaboradores/services/colaborador.py:126–161`, `app/colaboradores/services/historico_vinculo.py:7–27`, `app/chamados/tests/test_jv1_volta4_posto_do_dia.py:112–138`.

## 5. TENTATIVA-DO-ADMIN-VIRA-COBRANCA — FECHA SEM OBRA

- **Já faz.** Salvar uma mudança real de vínculo pode regenerar passado e futuro. O pós-vínculo rejulga dias elegíveis, atualiza furos e pode chegar à abertura ou reabertura de cobrança. Repetir a mesma intenção é `no_op`. O rejuízo respeita o piso de emissão e as guardas de chamado vivo, célula, régua e feriado. O admin tem prévia de **furos** no fluxo 12×36 e a frase de impacto no resultado ou histórico. Pela cadeia de emissão, supervisão pode receber push e colaborador pode receber pergunta. A prévia de **dias alterados e novas cobranças** era proposta de tela. Reter a emissão até confirmação ficou como pergunta de lei. Exemplo da lacuna: A→B emite em um dia elegível antes de o admin restaurar A, e o aval deixa indefinido quando B seria rascunho. `app/colaboradores/views.py:435–479`, `app/colaboradores/services/vinculo.py:101–148,319–358`, `app/templates/colaboradores/partials/painel_vinculo.html:174–178`, `app/colaboradores/services/pos_vinculo.py:56–103`, `app/ponto/services/cartorio.py:2030–2112`, `app/ponto/management/commands/detectar_ausencias.py:604–639,703–820`, `app/docs/CORTES.md:469`.
- **Quanto afeta e destino.** **1 colaborador** demonstrado, col789, com 7 regenerações em 23 minutos e 50–61 células por ato. O corte registra 14 chamados e o relato enumera 13 no seu recorte, dos quais 12 nos três horários do x1. Dias únicos, frota, push entregue e dinheiro errado exportado estão [nao verificado]. A sonda cruza `janelas_de_regeneracao`, trilha por ato e autor, nascimento ou reabertura e `data_turno_do_chamado`, deduplicando colab-dia das emissões atribuíveis a atos separados por menos de uma hora. `julgar_celula(apply_=False)` identifica candidatos. O evento comprova emissão. O **1** é o número disponível para a baixa registrada em 11/12. Uma eventual frase no botão Salvar cabe na origem como aviso de emissão possível. Prévia numérica ou retenção exigiriam outro corte. A cadeia atual lê a porta da célula e a apuração de furos. A baixa dispensa diff nessas superfícies e nos arquivos em voo. `app/docs/CORTES.md:469`, `app/docs/RELATO-ARQUIVO.md:49676`, `app/docs/BACKLOG.md:915`, `app/docs/PROMPTS.md:3768`, `app/escala/services/regeneracao.py:37–69,130–138`, `app/chamados/models.py:1039–1040,1084–1090`, `app/ponto/services/cartorio.py:2397`.

## 6. COBPARC-AUSENCIA-CALA-DOIS-JUIZES — OBRA condicionada à sonda

- **Já faz em parte.** A escolhe a ausência vencedora e cala por dia inteiro **ou** por parcial sem período que não seja falta. B só encerra a pergunta de cobertura por dia inteiro e lê a ata para decidir o furo. Assim, uma parcial aprovada de 240 minutos sem horas, com ata legada mostrando marco apagado, pode calar A e deixar B com furo. O fluxo próprio de `parcial_so_lista` já encaminha o caso de cadastro ao admin. A divergência estrutural continua. O x2 cita o aval posterior com a descrição truncada. O registro dessa decisão no hash manda A ler `ausencia_explica_o_dia_inteiro`, #23109 ir à Pauta DP e a reabertura em exportada ficar em zero. L-002 e L-061 dão a autoridade comum. O corte da parcial sem horas e a L-124 sustentam a lista e o horizonte. `app/chamados/services/materializacao.py:60–87`, `app/chamados/juizes.py:525–588`, `app/ponto/services/cartorio.py:424–455`, `app/docs/RELATO-ARQUIVO.md:47380`, `app/docs/PROMPTS.md:1984`, `app/docs/CORTES.md:478,521`, `app/docs/LEIS.md:60,97,147`.
- **Quanto afeta.** Colabs, colab-dias com efeito em porta e dinheiro errado já exportado estão [nao verificado]. A sonda seleciona colab-dia pela vencedora de `ausencia_cobre`, compara A e B em atas carimbadas e legadas, e passa pela lista, pelo veto de reabertura e pelo `executar=False` onde a porta oferece essa leitura. Conta mudanças efetivas por rota e classifica cada competência pelos juízes K6 e K4. O **número decisório** é o de colabs com diferença que chega à emissão, lista ou reabertura. Abaixo de 10 e sem erro exportado demonstrado, fica a lista de cadastro do DP. A sonda do x2 menciona “0 erro”, com escopo financeiro e contagem de colabs [nao verificado]. `app/ponto/turnos.py:2811`, `app/chamados/models.py:1385`, `app/chamados/services/disputa_emissao.py:1961–2022`, `app/folha/export.py:668`, `app/ponto/services/fechamento.py:1779`, `app/docs/RELATO-ARQUIVO.md:47380`.
- **Diff e censo.** Alterar o predicado em `app/chamados/services/materializacao.py:83–87` e selar as portas. A é reexportado em `app/chamados/models.py:5420` e lido por `app/chamados/services/disputa_emissao.py:848`, `app/chamados/reconciliador.py:984,1045` e `app/chamados/services/pergunta_no_app.py:187–190`. B é lido na premissa de `app/chamados/models.py:1366`. Os efeitos de estado estão em `PerguntaDisputa.abrir` no emissor e na reabertura canônica do chamado. A lista é lida por cartório, fábrica, disputa, reconciliador, cluster e emissão retroativa. Esses leitores entram no teste de regressão. O diff mínimo toca `materializacao.py`, que também contém a passagem da saída overnight, e o teste de COBPARC. O compartilhamento integral com o diff da saída noturna fora da main está [nao verificado]. `app/chamados/services/disputa_emissao.py:855,959,1067`, `app/chamados/models.py:1509–1518`, `app/ponto/services/cartorio.py:2076`, `app/chamados/services/fabrica_da_celula.py:123`, `app/chamados/reconciliador.py:1072`, `app/chamados/services/cluster_espurio.py:170`, `app/chamados/management/commands/emitir_furo_retroativo.py:117`, `app/chamados/services/materializacao.py:786`, `app/docs/BACKLOG.md:2602`.
- **RED e mutantes.** Parcial sem hora e ata legada com marco apagado → A responde dia inteiro falso e B lê o furo. Mutante recoloca `or sem_periodo`. Parcial sem hora na porta de emissão → lista de cadastro, zero chamados ou perguntas novos. Mutante desliga `parcial_so_lista`. Parcial 08–12 com saída 17h faltante → só o resto pode cobrar. Mutante trata a parcial como integral. Integral vencedora → cala. Falta vencedora → segue o julgamento. Mutante usa qualquer ausência da janela. #23109 em entregue → Pauta DP, zero reabertura, FM e TXT idênticos. Mutante pula a guarda da família. `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:136–163,184–216`, `app/ponto/turnos.py:2811`, `app/docs/PROMPTS.md:1984`.

## 7. COBPARC-FUROS-LEITOR-PARCIAL — FECHA SEM OBRA no recorte principal

- **Já faz.** A grade marca a cobertura parcial, o cartório a lavra e `grade_da_celula` a transporta. `apurar_colab`, `preenchimento_espelho` e `preenchimento_marcos` incluem o restante pelo predicado compartilhado. Os marcos dispensados saem da conta. A porta `gravar_furos` materializa a apuração que o operador vê em **Quem cobrar**, e os indicadores chegam à API por snapshot. O `supra_juiz` lê a célula e tem ramo de furo parcial. `mapa_divergencia` compara as grades e os marcos faltantes diretamente. O comportamento principal descrito no x1 já está corrigido. O x2 registra a triagem do Médio 3 e deixa o corte literal dos quatro leitores acessórios [nao verificado]. Regem L-002, L-061 e L-099. `app/escala/utils.py:1352`, `app/ponto/services/cartorio.py:801–802`, `app/escala/services/leitor_celula.py:558–565`, `app/chamados/juizes.py:494–504`, `app/escala/services/furos_diarios.py:34–50,89–102`, `app/inteligencia/calculadores.py:42–73,141–159`, `app/ponto/portas/celula.py:1434–1462`, `app/relatorios/views.py:1657–1713`, `app/inteligencia/metricas.py:36–54`, `app/api/views_mensageria.py:600–620`, `app/ponto/supra_juiz.py:434–450`, `app/ponto/management/commands/mapa_divergencia.py:1

[truncado em 20000 de 22555 caracteres]

## 13/12 18:17 · sessao 19342d08eee2 · - · - · origem=Ronald (tmux)

**BUG-PAR-F6-EXPORTADO — FECHA SEM OBRA.** F6 já inclui `FechamentoMensal.exportado`. Sem K6, o cartão e o modal conservam Validar, mas a criação administrativa é recusada, a validação é desfeita e a pergunta volta ao admin com o motivo de competência. Com K6 vigente, a metade fica preservada para Pauta DP e Validar some. O Resolver mostra o motivo e só oferece validação quando aplicável. A regressão mínima é parametrizar a matriz para `exportado` com K6 falso. O mutante retira `exportado` da guarda F6. [app/ponto/janelas.py:87] [app/ponto/registro_batida.py:204] [app/chamados/services/validacao.py:837] [app/chamados/services/materializacao.py:897] [app/chamados/services/fio.py:380] [app/colaboradores/services/calendario.py:125] [app/chamados/tests/test_bug_par_volta.py:220]

**TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO — TEXTO/AVISO.** O marco cobrado vence a ATA e a divergência sai em log. O administrador recebe confirmação genérica, e o app exibe a resposta e o tipo gravado em superfícies diferentes. O calendário já mostra a trilha de inversões posteriores. O menor passo é a lista aprovada e, para o aviso preventivo, texto nos pontos da pergunta que já existem. Aviso seletivo sobre uma batida criada exigiria consumir o fato da criação, pois `pergunta_origem` abrange reuso. O canal, o instante do aviso, os colaboradores distintos e dinheiro errado exportado permanecem [nao verificado]. [app/docs/PROMPTS.md:2239] [app/docs/RELATO-ARQUIVO.md:46332] [app/chamados/services/materializacao.py:547] [app/chamados/services/materializacao.py:1594] [app/chamados/services/validacao.py:914] [app/api/views.py:1436] [app/api/views.py:2502] [app/colaboradores/services/calendario.py:769]

## 13/12 18:16 · sessao 7f3944c5cd71 · - · - · origem=Ronald (tmux)

- **TROCA-DE-POSTO-SEM-VINCULO — TEXTO/AVISO.** O corte do posto do vínculo já vale. Salvar posto no painel grava cadastro e histórico, a linha HTMX mostra o novo posto e o retorno comum diz “vinculado ao posto”. A transferência pela edição também pode mudar a empresa. Adicionar e remover pela lista de postos são outras duas portas do cadastro. Nenhuma corta o vínculo. A precedência e a cobrança de feriado leem o vínculo do dia. O corpo de alguns chamados ainda rotula como “Posto” o do cadastro. `app/colaboradores/views.py:329–395,657–703,1449–1491`, `app/escala/alimentacao.py:240–298`, `app/core/feriados.py:124–167`, `app/ponto/management/commands/detectar_ausencias.py:621–635,690–698`.
  
  O anexo registra 45 divergências cadastrais, 11 municípios divergentes e **1 colaborador em 1 dia com efeito no feriado, zero dinheiro naquele recorte**. O número decisório é o dos colaboradores com efeito, não os 45 de cadastro. Atualização e dinheiro exportado fora do recorte [nao verificado]. Sonda por colab-dia lendo `vinculo_do_dia_carregado`, `feriados_do_colab`, `fatos_do_periodo` e as rubricas dos TXT vigentes K6. O menor diff é a view do aval, avisando nos dois retornos que o cadastro foi para B e escala/feriado seguem o vínculo A. Leitores do aviso são o formulário HTMX, `showToast` e o envelope de redirect. RED A→B com geradora A deve mostrar A e B sem regenerar. Mutante lê o cadastro. RED A→A sem aviso. Mutante alerta sempre. RED futuro B ao lado da geradora vigente A deve mostrar A. Mutante escolhe a escala ativa/mais recente. `app/docs/PROMPTS.md:1854`, `app/docs/RELATO-ARQUIVO.md:47865`, `app/docs/LEIS.md:60–61,124`, `app/colaboradores/views.py:380–395`, `app/templates/colaboradores/partials/painel_vinculo.html:112–115`, `app/templates/core/_dialogo.html:45–52,84–85`, `app/core/respostas.py:159–170`, `app/chamados/tests/test_jv1_volta4_posto_do_dia.py:112–138`.

- **TENTATIVA-DO-ADMIN-VIRA-COBRANCA — FECHA SEM OBRA pelo corte vigente.** Mudança real de vínculo no Salvar direto pode regenerar células e rejulgar o passado. Repetição idêntica é `no_op`. A tela tem prévia de furos no fluxo 12×36 e o serviço agrega a frase de furos ao resultado ou histórico. Continua possível abrir ou reabrir cobrança de dia elegível. O pós-vínculo pula decisão humana e seu `forcar` não atravessa o piso de emissão. Chamado vivo, veto de célula/régua/feriado e outros vetos do funil podem calar a cobrança. Supervisão pode receber push e colaborador pode receber pergunta conforme o fluxo. A prévia dos dias mudados e das novas cobranças era proposta de tela. A retenção até confirmação era pergunta de lei. `app/colaboradores/views.py:435–479`, `app/colaboradores/services/vinculo.py:101–148,319–358`, `app/templates/colaboradores/partials/painel_vinculo.html:174–178`, `app/colaboradores/services/pos_vinculo.py:56–103`, `app/ponto/services/cartorio.py:2030–2112`, `app/ponto/management/commands/detectar_ausencias.py:604–639,703–820`, `app/docs/CORTES.md:469`.

  O anexo documenta **1 colaborador**, 7 regenerações em 23 minutos e 50–61 células por ato. Os relatos de 14 e 13 chamados são recortes diferentes, dos quais 12 estão nos três horários citados pelo backlog. Frota, dias únicos atingidos, push e dinheiro errado exportado [nao verificado]. Sonda somente leitura: cruzar `janelas_de_regeneracao`, trilhas de ato/nascimento/reabertura e `data_turno_do_chamado`, deduplicar `(colab,dia)` com emissão atribuível em atos separados por menos de uma hora. `julgar_celula(apply_=False)` sinaliza candidatos e não confirma emissão. Em competências entregues, conferir rubricas do TXT vigente contra a autoridade do período com retrato histórico suficiente. O número que muda o destino é 10 colaboradores com efeito comprovado ou dinheiro errado já exportado. Se surgir texto eventual, cabe aviso prévio sobre emissão possível na tela, sem anunciar contagem que o juiz não fornece. A conciliação fecha como morta, com exceção de dinheiro/segurança que exige conferência; a árvore confirma chamados possíveis e o dado não prova desconto exportado. `app/docs/CORTES.md:469`, `app/docs/RELATO-ARQUIVO.md:49676`, `app/docs/BACKLOG.md:915`, `app/docs/PROMPTS.md:3768`, `app/escala/services/regeneracao.py:37–69,130–138`, `app/chamados/models.py:1039–1040,1084–1090`, `app/ponto/services/cartorio.py:2092–2112,2397`, `app/folha/export.py:668,743–791`, `app/ponto/services/espelho.py:1008`.

## 13/12 18:16 · sessao 051ee86a0f1e · - · - · origem=Ronald (tmux)

**RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — TEXTO/AVISO.** O corte segue aberto. Criar mostra a mensagem da exceção, editar já identifica parcialmente a outra ausência e destaca o campo, e aprovar usa os vetos de documento, período e transição existentes. A mensagem deve receber os fatos do juiz plural e oferecer as ações já permitidas, inclusive no retorno em lote. A sonda precisa contar colaboradores e dias distintos por recusa nas portas, com lacuna para lançamentos e lotes que deixam os identificadores de fora. O caso nominal é col298, e dinheiro exportado está [nao verificado]. O diff cruza os arquivos de LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA. `app/docs/CORTES.md:497`, `app/ponto/views.py:2439,2661,2837,3057`, `app/ponto/services/ausencia.py:637,762,1040`, `app/ponto/turnos.py:2950`, `app/core/recusa_critica.py:70`, `app/docs/BACKLOG.md:2488,2665`.

**COBPARC-AUSENCIA-CALA-DOIS-JUIZES — achado estrutural, obra condicionada à sonda.** O A ainda cala a parcial sem período, enquanto o B só encerra a pergunta de cobertura por dia inteiro e consulta a ata para o resto. O corte posterior manda o A chamar o juiz de dia inteiro, preserva a ida da parcial sem período para a lista e destina #23109 à Pauta DP com zero reabertura em exportada. O documento histórico registra 61 atas distintas de uma contagem de colaboradores, das quais 55 entregues e 6 trancadas. O número atual de colaboradores que mudariam de resultado e dinheiro exportado errado estão [nao verificado]. O mínimo é corrigir o predicado A e selar as portas que mantêm lista, emissão e reabertura coerentes. `app/chamados/services/materializacao.py:83`, `app/chamados/juizes.py:539,555`, `app/ponto/services/cartorio.py:424`, `app/docs/PROMPTS.md:1984`, `app/docs/BACKLOG.md:938`.

## 13/12 18:11 · sessao 9de84e636031 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na cópia e registrar PAREI se A > 0 | onde: app/docs/CORTES.md:538

```python
# Execute no shell Django do tenant da cópia de ensaio. Contagens e duração [nao verificado].
import sys

sys.dont_write_bytecode = True

from time import monotonic

LIMITE = monotonic() + 585

import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from math import isfinite
from typing import NamedTuple

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
COMPETENCIAS = ((2026, 9), (2026, 10), (2026, 11), (2026, 12))
# Data-base adotada do molde. As janelas de competência são integrais.
# O total de futuras começa em 13/12, pode se sobrepor à competência 12
# e entra uma vez em total_sem_duplicar. app/ponto/janelas.py:22–75
DATA_BASE = date(2026, 12, 12)
FUTURO_ATE = date(2027, 1, 31)


class TempoSonda(BaseException):
    pass


class SaidaDescartada:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def interromper_sonda(_sinal, _quadro):
    raise TempoSonda()


def rodar(nome, bloco, segundos, *args):
    inicio = monotonic()
    print(f"SONDA_INI {nome}", flush=True)
    try:
        if connection.vendor != "postgresql" or connection.in_atomic_block:
            raise RuntimeError()
        restante = min(segundos, LIMITE - monotonic())
        if restante <= 0:
            raise TempoSonda()

        anterior = signal.signal(signal.SIGALRM, interromper_sonda)
        nivel = logging.root.manager.disable
        descarte = SaidaDescartada()
        try:
            logging.disable(logging.CRITICAL)
            with redirect_stdout(descarte), redirect_stderr(descarte):
                signal.setitimer(signal.ITIMER_REAL, restante)
                with transaction.atomic():
                    with connection.cursor() as cursor:
                        cursor.execute(
                            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                        )
                        cursor.execute("SET LOCAL statement_timeout = '8s'")
                    resultado = bloco(*args)
                    transaction.set_rollback(True)
        finally:
            signal.setitimer(signal.ITIMER_REAL, 0)
            signal.signal(signal.SIGALRM, anterior)
            logging.disable(nivel)
    except (Exception, TempoSonda) as erro:
        quadro = erro.__traceback__
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        arquivo = quadro.tb_frame.f_code.co_filename
        trecho = arquivo.rfind("/app/")
        if trecho >= 0:
            arquivo = arquivo[trecho + 1:]
        else:
            arquivo = arquivo.rsplit("/", 1)[-1]
        resultado = {
            "bloco": nome,
            "erro": type(erro).__name__,
            "onde": f"{arquivo}:{quadro.tb_lineno}",
        }
    print(resultado, flush=True)
    print(f"SONDA_FIM {nome} {monotonic() - inicio:.3f}s", flush=True)


class DiaSondado(NamedTuple):
    celula: object
    competencia: tuple
    template: object
    bruto: int
    juiz: int


class Contagem:
    def __init__(self):
        self.celulas = 0
        self.colaboradores = set()
        self.dias = set()
        self.minutos = Counter()

    def incluir(self, colaborador_id, data, juiz, minutos):
        self.celulas += 1
        self.colaboradores.add(colaborador_id)
        self.dias.add(data)
        self.minutos["juiz"] += juiz
        self.minutos.update(minutos)

    def resultado(self, campos):
        minutos = {campo: self.minutos[campo] for campo in campos}
        minutos.update(self.minutos)
        return {
            "celulas": self.celulas,
            "colaboradores_distintos": len(self.colaboradores),
            "dias_distintos": len(self.dias),
            "dias_colab_distintos": self.celulas,  # app/escala/models.py:1975
            "minutos": {"juiz": self.minutos["juiz"], **minutos},
        }


def recorte(competencia):
    ano, mes = competencia
    return f"{mes:02d}/{ano}"


def registrar(totais, grupo, dia, competencias, data_base, **minutos):
    chaves = ["total_sem_duplicar"]
    if dia.competencia in competencias:
        chaves.append(recorte(dia.competencia))
    if dia.celula.data > data_base:
        chaves.append("futuras")
    for chave in chaves:
        totais[chave, grupo].incluir(
            dia.celula.colaborador_id, dia.celula.data, dia.juiz, minutos
        )


def resumir(totais, competencias, grupos, *campos):
    chaves = (*map(recorte, competencias), "futuras", "total_sem_duplicar")
    return {
        chave: {grupo: totais[chave, grupo].resultado(campos) for grupo in grupos}
        for chave in chaves
    }


def minuto(hora):
    return hora.hour * 60 + hora.minute


# app/colaboradores/models.py:321 | app/escala/models.py:1000–1002,1820–1840
# app/ponto/janelas.py:22–75 | app/escala/utils.py:2303–2355,2391–2435
# app/escala/models.py:1208–1235,1237–1272
def universo(competencias, data_base, futuro_ate):
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia, EscalaColaborador
    from escala.utils import _esc_vigente_do_dia, minutos_previstos_do_dia
    from ponto.janelas import janela_atual, janela_fechamento

    ano, mes = min(competencias)
    menor_data = janela_fechamento(mes, ano)[0].replace(day=1)
    candidatas = CelulaDia.objects.filter(
        trabalha=True, data__range=(menor_data, futuro_ate)
    ).filter(
        Q(dna__isnull=True) | Q(dna__marcos__isnull=True) | Q(dna__marcos=None)
    )
    ids = list(
        candidatas.order_by("colaborador_id")
        .values_list("colaborador_id", flat=True)
        .distinct()
    )
    for inicio in range(0, len(ids), 100):
        lote = ids[inicio:inicio + 100]
        colaboradores = Colaborador.objects.select_related("empresa").in_bulk(lote)
        vinculos = defaultdict(list)
        for esc in EscalaColaborador.objects.filter(
            colaborador_id__in=lote
        ).select_related("tipo_escala"):
            vinculos[esc.colaborador_id].append(esc)

        por_colaborador = defaultdict(list)
        for cel in candidatas.filter(colaborador_id__in=lote).only(
            "colaborador", "data", "trabalha", "escala_geradora", "dna"
        ).order_by().iterator(chunk_size=500):
            if cel.dna is not None and not isinstance(cel.dna, dict):
                continue
            if (cel.dna or {}).get("marcos") is not None:
                continue
            colab = colaboradores[cel.colaborador_id]
            _, fim = janela_atual(cel.data, colab.empresa)
            competencia = (fim.year, fim.month)
            if competencia not in competencias and cel.data <= data_base:
                continue
            celulas = {(colab.pk, cel.data): cel}
            escalas = vinculos[colab.pk]
            esc = _esc_vigente_do_dia(
                colab, cel.data, escalas=escalas, celulas=celulas
            )
            if esc is None or not esc.tipo_escala:
                continue
            if esc.eh_dia_trabalho(cel.data, celulas=celulas) is not True:
                continue
            hi, hf, _, _ = esc.marcos_do_dia(cel.data, celulas=celulas)
            if not hi or not hf:
                continue
            bruto = (minuto(hf) - minuto(hi)) % 1440 or 1440
            juiz = minutos_previstos_do_dia(
                colab, cel.data, celulas=celulas, escalas=escalas
            )
            por_colaborador[colab.pk].append(
                DiaSondado(cel, competencia, esc.tipo_escala, bruto, juiz)
            )
        for cid, dias in por_colaborador.items():
            yield colaboradores[cid], vinculos[cid], dias


CLASSES_PAUSA = (
    "pausa_fixa_unica", "mais_de_uma_pausa_fixa",
    "pausa_por_duracao_declarada", "zero_explicito", "sem_informacao_de_pausa",
)


# app/escala/models.py:93–109,231–238,268–317,335–354
# app/escala/services/cadastro_tipo.py:240–248
# app/templates/escala/wizard_tipo_escala.html:448–458
def pausa_do_corte(dia):
    te = dia.template
    duracao = te.intervalo_duracao_min
    if te.intervalo_modo == te.INTERVALO_DURACAO:
        if duracao == 0:
            return "zero_explicito", 0
        if duracao is not None and duracao > 0:
            return "pausa_por_duracao_declarada", duracao
    elif te.intervalo_modo == te.INTERVALO_FIXO:
        override = te._override_do_dia(dia.celula.data)
        if override:
            pausas = te.pausas_do_dia(dia.celula.data)
            tem_marco = bool(override.get("hii") or override.get("hfi"))
        else:
            # Inclui o segundo par escalar mesmo que esteja sozinho no cadastro.
            pausas = te.pausas_cadastradas()
            tem_marco = any(
                getattr(te, campo) is not None
                for par in te.PARES_PAUSA_CADASTRO for campo in par
            )
        if pausas:
            classe = "pausa_fixa_unica" if len(pausas) == 1 else "mais_de_uma_pausa_fixa"
            pausa = sum((minuto(fim) - minuto(ini)) % 1440 for ini, fim in pausas)
            return classe, pausa if pausa > 0 else None
        if duracao == 0 and not tem_marco:
            return "zero_explicito", 0
    # O wizard pode persistir um override sem o par tanto por omissão quanto por
    # "sem pausa". Sem outro marcador de zero, o comparador fica indeterminado.
    return "sem_informacao_de_pausa", None


def delta_do_corte(dia, pausa):
    if pausa is None:
        return None
    return dia.juiz - (dia.bruto - pausa)


# A | app/docs/CORTES.md:538 | app/escala/utils.py:2417–2435,2452–2481
# app/escala/models.py:1263–1272,1328–1347
def bloco_a(competencias, data_base, futuro_ate):
    totais = defaultdict(Contagem)
    for _, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            registrar(totais, "ramo", dia, competencias, data_base, turno_bruto=dia.bruto)
    resultado = resumir(totais, competencias, ("ramo",), "turno_bruto")
    numero = resultado["total_sem_duplicar"]["ramo"]["celulas"]
    resultado["corte"] = {"decisao": "PAREI" if numero else "A=0", "celulas": numero}
    return resultado


# B | app/escala/models.py:93–109,268–317,335–354
# app/escala/services/cadastro_tipo.py:240–248
def bloco_b(competencias, data_base, futuro_ate):
    totais = defaultdict(Contagem)
    for _, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            classe, pausa = pausa_do_corte(dia)
            registrar(
                totais, classe, dia, competencias, data_base,
                **({"pausa_quantificada": pausa} if pausa is not None else {}),
            )
    resultado = resumir(totais, competencias, CLASSES_PAUSA)
    for grupos in resultado.values():
        grupos["sem_informacao_de_pausa"]["minutos"]["pausa_quantificada"] = NV
    return resultado


# C | app/docs/CORTES.md:538 | app/escala/utils.py:2358–2388,2391–2481
# app/ponto/services/espelho.py:1188–1195 | app/folha/porta_export.py:591–600
# app/ponto/models.py:315–326,353–355,389–391 | app/ponto/services/dia_pago.py:316–323
def bloco_c(competencias, data_base, futuro_ate):
    from escala.utils import intervalo_declarado_do_dia
    from ponto.models import DiaPago

    totais = defaultdict(Contagem)
    for colab, escalas, dias in universo(competencias, data_base, futuro_ate):
        datas = [dia.celula.data for dia in dias]
        folha = {
            (ano, mes, data): previsto
            for ano, mes, data, previsto in DiaPago.objects.filter(
                colaborador=colab, data__range=(min(datas), max(datas)),
                tipo=DiaPago.TIPO_DIA, versao="motor",
            ).values_list("ano", "mes", "data", "minutos_previstos")
        }
        for dia in dias:
            data = dia.celula.data
            _, pausa = pausa_do_corte(dia)
            delta = delta_do_corte(dia, pausa)
            intervalo = intervalo_declarado_do_dia(
                colab, data, celulas={(colab.pk, data): dia.celula}, escalas=escalas
            )
            if delta is None:
                registrar(
                    totais, "sem_comparador", dia, competencias, data_base,
                    intervalo_declarado_do_sistema=intervalo,
                )
            else:
                medidas = {
                    "intervalo_declarado_do_sistema": intervalo,
                    "corte": dia.bruto - pausa,
                    "juiz_menos_corte": delta,
                }
                registrar(totais, "comparaveis", dia, competencias, data_base, **medidas)
                if delta:
                    registrar(totais, "divergentes", dia, competencias, data_base, **medidas)
                    sinal = "juiz_acima" if delta > 0 else "juiz_abaixo"
                    registrar(totais, sinal, dia, competencias, data_base, **medidas)

            lavrado = folha.get((*dia.competencia, data))
            if lavrado is None or not isfinite(lavrado):
                registrar(totais, "sem_previsto_diario_da_folha", dia, competencias, data_base)
            else:
                grupo = "folha_igual_ao_juiz" if lavrado == dia.juiz else "folha_diferente_do_juiz"
                registrar(
                    totais, grupo, dia, competencias, data_base,
                    folha_lavrada=lavrado, folha_menos_juiz=lavrado - dia.juiz,
                )

    grupos = (
        "comparaveis", "sem_comparador", "divergentes", "juiz_acima", "juiz_abaixo",
        "folha_igual_ao_juiz", "folha_diferente_do_juiz", "sem_previsto_diario_da_folha",
    )
    resultado = resumir(totais, competencias, grupos, "juiz_menos_corte")
    for recortes in resultado.values():
        recortes["sem_comparador"]["minutos"]["juiz_menos_corte"] = NV
    return resultado


# D | app/ponto/services/espelho.py:490–506,530–583,1057–1058,1084–1103,1272–1279
# app/relatorios/pdf_espelho.py:237–257 | app/relatorios/cartao_pela_celula.py:37–39
# app/escala/alimentacao.py:54–80,165–166,240–298
# app/escala/services/leitor_celula.py:371,418–436,487–552
# app/escala/utils.py:1007–1025,2245–2251,2484–2503
def bloco_d(competencias, data_base, futuro_ate):
    from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
    from escala.services.leitor_celula import (
        AtaAgregadaSemMarcos, grade_da_celula, remapear_na_regua,
    )
    from escala.utils import clipar_grade_janela, grade_espelho_janela
    from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
    from ponto.turnos import batidas_apuraveis
    from relatorios.cartao_pela_celula import ate_ontem

    totais = defaultdict(Contagem)
    hoje = data_base + UM_DIA
    agora = timezone.make_aware(datetime.combine(hoje, time.min))

    for colab, escalas, dias in universo(competencias, data_base, futuro_ate):
        por_competencia = defaultdict(list)
        for dia in dias:
            if dia.celula.data > data_base:
                registrar(totais, "fora_janela_do_cartao", dia, competencias, data_base)
            else:
                por_competencia[dia.competencia].append(dia)

        for (ano, mes), linhas in por_competencia.items():
            ini, fim_competencia = janela_fechamento(mes, ano, colab.empresa)
            fim = ate_ontem(fim_competencia, hoje=hoje)
            celulas = celulas_do_periodo([colab.pk], ini, fim)
            geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
            vinculos = escalas_do_periodo(colab.pk, ini, fim, mais=geradoras)
            esc = vinculo_do_dia(colab.pk, fim, vinculos, celulas=celulas)
            te = esc.tipo_escala if esc else None
            grade_por_data = {}
            if te and (te.hora_inicio or te.tipo_ciclo == "personalizado"):
                try:
                    grade = remapear_na_regua(
                        grade_da_celula(
                            colab, ini, fim,
                            celulas={data: cel for (_, data), cel in celulas.items()},
                            escalas=escalas,
                        ),
                        colaborador_id=colab.pk,
                    )
                    clipar_grade_janela(grade, fim, hoje, ini)
                    grade_por_data = {linha["data"]: linha for linha in grade["dias"]}
                except AtaAgregadaSemMarcos:
                    lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                    batidas = list(batidas_apuraveis(colab, lo, hi))
                    grade = grade_espelho_janela(
                        colab, batidas, ini, fim, hoje=hoje, floor=ini, agora=agora,
                    )
                    grade_por_data = {
                        fim - timedelta(days=i): linha
                        for i, linha in enumerate(grade["dias"])
                    }

            for dia in linhas:
                linha = grade_por_data.get(dia.celula.data)
                if linha is None or linha.get("futuro") or linha.get("fora_janela"):
                    registrar(totais, "sem_grade", dia, competencias, data_base)
                    continue
                exibido = linha.get("minutos_previstos")
                if exibido is None:
                    registrar(totais, "sem_minuto_na_grade", dia, competencias, data_base)
                    continue
                medidas = {"grade": exibido, "grade_menos_juiz": exibido - dia.juiz}
                registrar(totais, "comparadas", dia, competencias, data_base, **medidas)
                if exibido != dia.juiz:
                    registrar(totais, "divergentes", dia, competencias, data_base, **medidas)

    return resumir(totais, competencias, (
        "comparadas", "divergentes", "fora_janela_do_cartao",
        "sem_grade", "sem_minuto_na_grade",
    ), "grade_menos_juiz")


# E | app/folha/export.py:668–706 | app/ponto/services/fechamento.py:1827–1847
# app/ponto/janelas.py:72–75 | app/docs/CORTES.md:538
def bloco_e(competencias, data_base, futuro_ate):
    from folha.export import competencia_entregue

    totais = defaultdict(Contagem)
    entregas = {}
    for colab, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            _, pausa = pausa_do_corte(dia)
            delta = delta_do_corte(dia, pausa)
            if not delta:
                continue
            ano, mes = dia.competencia
            chave = (colab.empresa_id, mes, ano)
            if chave not in entregas:
                entregas[chave] = competencia_entregue(*chave)
            grupo = "exportada" if entregas[chave] else "sem_exportacao_vigente"
            registrar(
                totais, grupo, dia, competencias, data_base,
                corte=dia.bruto - pausa, juiz_menos_corte=delta,
            )
    return resumir(
        totais, competencias, ("exportada", "sem_exportacao_vigente"), "juiz_menos_corte"
    )


ARGUMENTOS = (COMPETENCIAS, DATA_BASE, FUTURO_ATE)
rodar("A", bloco_a, 60, *ARGUMENTOS)
rodar("B", bloco_b, 60, *ARGUMENTOS)
rodar("C", bloco_c, 100, *ARGUMENTOS)
rodar("D", bloco_d, 275, *ARGUMENTOS)
rodar("E", bloco_e, 75, *ARGUMENTOS)
print("SONDA_COMPLETA")
```

- **A** conta as células que chegam ao fallback com vínculo, trabalho e duas bordas. Usei 12/12 como data-base do molde. As competências são integrais e o total de futuras pode sobrepor dezembro. O total geral deduplica essa sobreposição. O número na cópia e a decisão `PAREI` estão [nao verificado]. `app/docs/CORTES.md:538`, `app/ponto/janelas.py:22`, `app/escala/utils.py:2421`, `app/escala/models.py:1263`
- **B** conta as cinco classes de pausa do template. Para zero explícito, usei o zero persistido. A intenção de um override sem par e sem esse zero fica [nao verificado]. `app/escala/models.py:268`, `app/escala/models.py:313`, `app/

[truncado em 20000 de 21223 caracteres]

## 13/12 18:10 · sessao 846dcc6b3218 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite e o RED-CERTO, depois opus | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:4

- **D1.** O campo agora diz “Sem comprovante, o pedido é recebido e fica aguardando o documento.” [app/ponto/models.py:588](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/models.py:588)
- **D2.** A `0080` depende da `0079_alter_batida_origem_s84` e contém um único `AlterField` para registrar o novo `help_text`, com `default=False`. [app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6)
- **D3.** O diff se limita ao campo, à migration e ao teste. O serviço recebe em `aguardando_documento`, calcula o prazo e, ao receber o anexo, passa a `aguardando_decisao`, estado contado na fila do DP. [Criação](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:475) · [Anexo](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:1034) · [Fila do DP](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:1139) [nao verificado]
- **D4.** O teste cadastra um tipo que exige documento, chama `criar_ausencia` em 23/06/2026 e confere o estado gravado e o prazo de 30/06/2026. Depois chama `anexar_documento` com armazenamento em memória, relê o pedido e confere o estado do DP e a frase exata do campo. [app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:18](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:18) [nao verificado]

**Verificação local.** A compilação dos três arquivos e `git diff --check` passaram. Na sonda sem banco, com persistência, storage e auditoria simulados, a base falhou pela frase antiga, a cura passou e os quatro mutantes falharam pelas asserções abaixo. Os quatro patches passaram individualmente por `git apply --check` na raiz da cópia. [Teste exercitado](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:20) [nao verificado]

**Pendências e dúvidas.** A execução direta parou no import de `django.core`. A suite com Django e banco, o SQL efetivo da migration e a certificação pelo Code e pelo opus ficam [nao verificado]. A aparência no app nativo e o alcance do texto em produção ficam [nao verificado]. [Import que bloqueou a execução](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:4) [nao verificado]

### RED e mutantes independentes

**Texto.** O RED da base e o mutante falham na comparação do `help_text` porque ambos trazem “Recusa o lancamento sem comprovante anexado.” [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:50)

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.')
+        help_text='Recusa o lancamento sem comprovante anexado.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**Recebimento.** O mutante restaura a recusa por falta de documento. O teste falha com “O pedido sem comprovante deveria ser recebido: Documento obrigatorio”. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:36) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        raise AusenciaInvalida('Documento obrigatorio')
     return 'aguardando_decisao', False
```

**Prazo.** O mutante desliga o cálculo do prazo no ramo que recebe o pedido. O teste encontra `None` onde espera 30/06/2026. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:40) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        return 'aguardando_documento', False
     return 'aguardando_decisao', False
```

**Entrega ao DP.** O mutante grava o anexo e suprime a transição. O teste encontra `aguardando_documento` onde espera `aguardando_decisao`. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:48) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,5 +1033,2 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
-        mudar_estado(ausencia, 'aguardando_decisao', por=por,
-                     motivo='documento anexado', request=request)
     return ausencia
```

## 13/12 18:10 · sessao f820c209b256 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o selo do calendário e a suíte integral | onde: app/ponto/motor_calculo_v2.py:2662

A he_c39 tirava a foto na primeira pergunta, depois do juiz. Agora `calcular_mes` limpa a foto e a empresa da apuração anterior, usa a margem existente quando há batida após `data_fim` e lê `DecisaoHE` uma vez, antes do juiz, se a empresa tem janela na borda do lote. Uma gravação posterior à foto vale na próxima apuração. `x_vermelhos_he_c41.txt:9` · `app/ponto/janelas.py:9` · `app/ponto/motor_calculo_v2.py:2617` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2700`

As três perguntas passam pela mesma guarda de empresa. Os leitores são a retenção C9, o bloqueio sem previsto e a janela do par. O bloqueio sem previsto também lê o mapa diretamente na guarda de folga-feriado. A falha continua protegida por savepoint e rende um aviso por dia consultado. Fora de `calcular_mes`, a he_c39 repete a pergunta e espera `desconhecida` sem duplicar avisos. A he_c42 pergunta pela data da virada e espera `autorizado` da foto já carregada, sem nova consulta. `app/ponto/motor_calculo_v2.py:1630` · `app/ponto/motor_calculo_v2.py:1651` · `app/ponto/motor_calculo_v2.py:1671` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1767` · `app/ponto/motor_calculo_v2.py:1837` · `app/ponto/tests/test_par_pelo_turno_he_c39.py:86` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:83`

**Calendário.** O vínculo da apuração chega com tipo de escala e posto/município. Colaborador e empresa ficam fora dessa carga. A leitura estática da rota dá **+2 consultas de cadastro** com o vínculo sem cache, uma para `vínculo.colaborador` e outra para `colaborador.empresa`. A fixture tem janela desligada, então são **zero consultas a `DecisaoHE`**. Com as 53 da sonda, a projeção é 55, igual ao teto. SQL da rota nesta cópia [nao verificado]. `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `app/ponto/motor_calculo_v2.py:1615` · `app/colaboradores/models.py:58` · `app/core/tests/test_selo_performance.py:257` · `app/core/tests/test_selo_performance.py:288` · `x_diagnostico.txt:5`

**Verificação local.** Passaram 67 testes em memória com interfaces Django simuladas, incluindo `g08` sem edição, os três casos da he_c39, os cinco da he_c42, as catracas e as regressões de feriado. Na base, quatro casos da he_c42 falharam pelas asserções esperadas. O controle sem janela já passava na base e falhou com o mutante que remove a guarda. Suíte integral, mypy, C30c até a lavra, rollback em banco e totais de folha em produção [nao verificado]. A certificação fica com Code e opus. `app/ponto/tests/test_par_pelo_turno_he_c29.py:148` · `app/ponto/tests/test_par_pelo_turno_he_c39.py:33` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:33` · `app/core/tests/test_medida_turno_do_par.py:571` · `app/ponto/tests/test_feriado_l097_c11.py:172` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:199`

### Mutantes independentes

Cada patch passou em `git apply --check` a partir da raiz da cópia. Executado isoladamente em memória, cada um derrubou o teste indicado pela asserção da regra. `app/ponto/tests/test_par_pelo_turno_he_c42.py:33`

**A. Foto depois do juiz.** O juiz encontra zero consultas. `app/ponto/tests/test_par_pelo_turno_he_c42.py:37`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,4 +2661,2 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
@@ -2701,2 +2699,4 @@
                                             escala_colaborador, colaborador_id)
+        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
+            self._carregar_decisoes_he()
         batidas_limpas = self.remover_duplicatas(batidas)
```

**B. Foto na primeira pergunta.** A primeira apuração concede 270 minutos em vez de 240. `app/ponto/tests/test_par_pelo_turno_he_c42.py:57`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1652,2 +1652,4 @@
         """Lê a foto da apuração e registra a falha no dia que a consultou."""
+        if self._he_decisoes is None and self._falha_decisoes_he is None:
+            self._carregar_decisoes_he()
         if self._falha_decisoes_he:
@@ -2661,4 +2663,2 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
```

**C. Leitura sem guarda.** A empresa sem janela faz uma consulta. `app/ponto/tests/test_par_pelo_turno_he_c42.py:67`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,4 +2661,3 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
+        self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
```

**D. Vigência limitada a `data_fim`.** A saída da virada continua no par, mas a foto esperada fica ausente. `app/ponto/tests/test_par_pelo_turno_he_c42.py:82`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,3 +2661,3 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
+        if self._empresa_da_janela_do_dia(data_fim or limite_da_foto) is not None:
             self._carregar_decisoes_he()
```

**E. Empresa reaproveitada.** O segundo colaborador chega ao juiz sem a foto da sua empresa com janela. `app/ponto/tests/test_par_pelo_turno_he_c42.py:103`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2652,4 +2652,2 @@
         # entre colaboradores levaria a extra de um para o dia do outro.
-        self._empresa_da_janela = None
-        self._janela_lida = False
         # P12: a busca inclui a borda da apuração quando há marca após o último dia.
```

## 13/12 18:08 · sessao a2b5c3b8e6a4 · - · - · origem=Ronald (tmux)

D pode comparar diretamente `minutos_previstos` da grade escolhida pelo espelho com o juiz. Na competência, o espelho remapeia `grade_da_celula`, que lê primeiro o previsto da ata e usa o juiz se a ata não o trouxe. Uma ata agregada que impede o remap faz a janela inteira cair em `grade_espelho_janela`. A seleção exige a escala da ponta da janela e pode depender de atas de células fora de A. `app/ponto/services/espelho.py:490–538,539–583` `app/escala/services/leitor_celula.py:418–436,487–511,525–552`

Para reproduzir o cartão PDF, determine a ponta com `ate_ontem(fim, hoje=hoje)`. No fallback, forneça ao builder `list(batidas_apuraveis(colab, *limites_das_batidas_da_apuracao(ini, fim)))`, extraia as datas por `fim - i` e trate a chave ausente como comparação indisponível. A saída do template HTML são os marcos da grade, e o total previsto do PDF vem do próprio juiz. O número D compara os minutos na fonte diária da apresentação. `app/relatorios/pdf_espelho.py:194,237–256` `app/relatorios/cartao_pela_celula.py:37–39` `app/ponto/services/espelho.py:685–695,1057–1058,1314–1321` `app/escala/utils.py:1944–1956,2484–2503` `app/templates/ponto/espelho.html:231–237`

Em E, `competencia_do_dia_entregue(dia, empresa, memo={})` converte a data na competência oficial da empresa e consulta `competencia_entregue(empresa_id, mes, ano)`, que devolve a presença de TXT vigente e válido. `app/chamados/services/vigia_fio.py:839–861` `app/folha/export.py:668–706`

## 13/12 18:08 · sessao 145383ceaceb · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda no shell Django da cópia de ensaio | onde: app/chamados/models.py:727

```python
# Shell Django da cópia de ensaio. Execução e duração [nao verificado].
import sys

sys.dont_write_bytecode = True

import logging
import signal
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.janelas import janela_atual, janela_fechamento


COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
HOJE = date(2026, 12, 12)
AGORA = timezone.make_aware(datetime.combine(HOJE, time.max))
UM_DIA = timedelta(days=1)
NV = "[nao verificado]"


class TempoSonda(BaseException):
    pass


class SaidaDescartada:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def interromper(_sinal, _quadro):
    raise TempoSonda()


def rodar(nome, sonda, segundos):
    inicio = monotonic()
    print(f"SONDA_INI {nome}", flush=True)
    try:
        restante = min(segundos, LIMITE - monotonic())
        if restante <= 0:
            raise TempoSonda()
        if connection.vendor != "postgresql" or connection.in_atomic_block:
            raise RuntimeError()

        anterior = signal.signal(signal.SIGALRM, interromper)
        nivel = logging.root.manager.disable
        saida = SaidaDescartada()
        try:
            logging.disable(sys.maxsize)
            signal.setitimer(signal.ITIMER_REAL, restante)
            with redirect_stdout(saida), redirect_stderr(saida):
                with transaction.atomic():
                    with connection.cursor() as cursor:
                        cursor.execute(
                            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                        )
                        cursor.execute("SET LOCAL statement_timeout = '8s'")
                    with patch.object(timezone, "now", new=lambda: AGORA):
                        resultado = sonda()
                    transaction.set_rollback(True)
        finally:
            signal.setitimer(signal.ITIMER_REAL, 0)
            signal.signal(signal.SIGALRM, anterior)
            logging.disable(nivel)
    except (Exception, TempoSonda) as erro:
        quadro = erro.__traceback__
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        arquivo = quadro.tb_frame.f_code.co_filename
        prefixo, separador, relativo = arquivo.rpartition("/app/")
        arquivo = f"app/{relativo}" if separador else arquivo.rsplit("/", 1)[-1]
        resultado = {
            "erro": type(erro).__name__,
            "onde": f"{arquivo}:{quadro.tb_lineno}",
        }
    print({"obra": nome, **resultado}, flush=True)
    print(f"SONDA_FIM {nome} {monotonic() - inicio:.3f}s", flush=True)


# app/ponto/janelas.py:66 e :72, app/folha/export.py:668.
def competencia_do_dia(empresa, dia):
    if dia is None:
        return None
    fim = janela_atual(dia, empresa)[1]
    return fim.month, fim.year


class Placar:
    def __init__(self, classes, *, com_minutos=False):
        self.classes = classes
        self.com_minutos = com_minutos
        self.linhas = defaultdict(list)
        self.exportadas = {}

    def somar(self, empresa_id, comp, classe, cid, dia, *, unidade=None, minutos=0):
        if comp is None:
            faixa = NV
        else:
            chave = (empresa_id, *comp)
            if chave not in self.exportadas:
                self.exportadas[chave] = competencia_entregue(*chave)
            faixa = "exportada" if self.exportadas[chave] else "nao_exportada"
        unidade = (cid, dia) if unidade is None else unidade
        self.linhas[comp, faixa, classe].append((cid, dia, unidade, minutos))

    def resumo(self, comp, faixa, classe):
        linhas = self.linhas.get((comp, faixa, classe), ())
        pares = {(cid, dia) for cid, dia, _, _ in linhas
                 if cid is not None and dia is not None}
        resultado = {
            "colaboradores": len({cid for cid, _, _, _ in linhas if cid is not None}),
            "dias": len({dia for _, dia in pares}),
            "colab_dias": len(pares),
            "ocorrencias": len({unidade for _, _, unidade, _ in linhas}),
        }
        if self.com_minutos:
            resultado["minutos"] = round(sum(m for _, _, _, m in linhas), 2)
        return resultado

    def resultado(self, **extra):
        por_competencia = {
            f"{mes:02d}/{ano}": {
                faixa: {classe: self.resumo((mes, ano), faixa, classe)
                        for classe in self.classes}
                for faixa in ("exportada", "nao_exportada")
            }
            for mes, ano in COMPETENCIAS
        }
        if any(comp is None for comp, _, _ in self.linhas):
            por_competencia["sem_data_do_fato"] = {
                NV: {classe: self.resumo(None, NV, classe) for classe in self.classes}
            }
        return {**extra, "por_competencia": por_competencia}


# app/colaboradores/models.py:40, :44, :45 e :321.
def empresa_amostra(*, rollout=False):
    from colaboradores.models import Empresa

    empresas = Empresa.objects.filter(ativa=True).order_by("pk")
    if rollout:
        empresas = empresas.filter(em_rollout=True)
    empresa = empresas.filter(pk=2).first() or empresas.first()
    if empresa is None:
        raise LookupError()
    return empresa


# app/escala/services/cadastro_realidade.py:931 e :1245.
def lista_do_admin(empresa):
    from escala.services.cadastro_realidade import dias_na_lista, lista

    return dias_na_lista(lista(
        HOJE, empresas={empresa.pk}, agora=AGORA, falha_da_c5_sobe=True,
    ))


# app/chamados/models.py:53, :686, :727, :770 e :1927.
# app/chamados/juizes.py:90, app/ponto/supra_juiz.py:688, :754 e :777.
# app/ponto/management/commands/supra_juiz.py:153 e :205.
# app/chamados/reconciliador.py:442, :609 e :647.
# app/ponto/services/justificativa.py:282 e :317, app/ponto/models.py:163 e :177.
def o168():
    from django.db.models import Exists, OuterRef, Q

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dia_do_fato, pergunta_viva
    from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
    from chamados.reconciliador import retencao_da_retratacao
    from chamados.services.materializacao import pergunta_em_voo
    from escala.models import CelulaDia
    from escala.services.regeneracao import janelas_de_regeneracao
    from ponto.models import Justificativa
    from ponto.services.justificativa import pendentes_do_vinculo
    from ponto.supra_juiz import (
        com_perguntas_da_conversa_csf, perguntas_que_seguram_csf, pode_executar_csf,
    )

    placar = Placar((
        "legados_com_resposta_sem_veredito", "legados_que_passam",
        "pais_legados_com_resposta_sem_veredito", "pais_legados_que_passam",
        "justificativas_candidatas_csf", "justificativas_fix_a_portas_em_seco",
        "justificativas_fix_a_depende_da_baixa", "justificativas_fix_a_retidas_em_seco",
    ))
    vivos = ChamadoColaborador.objects.filter(
        status_local__in=VIVOS, criado_em__lte=AGORA,
    ).select_related("colaborador__empresa", "celula").order_by("pk")
    pais = DisputaSupervisao.objects.filter(chamado_id=OuterRef("pk"))
    legados = com_perguntas_da_conversa_csf(
        vivos.exclude(categoria="disputa_supervisao").annotate(e_pai=Exists(pais))
    ).filter(Q(e_pai=True) | Q(_tem_perguntas_csf=True))

    pendentes = Justificativa.objects.filter(status="pendente").order_by()
    candidatos = vivos.filter(modulo_origem__in=FURO_MODULES).filter(
        Q(pk__in=pendentes.values("chamado_origem_id"))
        | Q(justificativa_relacionada_id__in=pendentes.values("pk"))
    )
    janelas = lru_cache(maxsize=128)(janelas_de_regeneracao)

    # app/chamados/models.py:770 e :3150. Dentro do atomic, elimina só a
    # aquisição de trava para a consulta reconciliaria() na cópia de ensaio.
    def reconciliaria(ch):
        with patch.object(PerguntaDisputa, "trava_na_ordem", new=lambda *a, **kw: None):
            return ch.reconciliaria(agora=AGORA)

    for ch in legados.iterator(chunk_size=200):
        empresa = ch.colaborador.empresa
        dia = dia_do_fato(ch)
        comp = competencia_do_dia(empresa, dia)
        if dia is not None and (dia > HOJE or comp not in COMPETENCIAS):
            continue
        respostas = perguntas_que_seguram_csf(ch, agora=AGORA)
        if not respostas:
            continue
        passa = reconciliaria(ch)
        classes = ["legados_com_resposta_sem_veredito"]
        if passa:
            classes.append("legados_que_passam")
        if ch.e_pai:
            classes.append("pais_legados_com_resposta_sem_veredito")
            if passa:
                classes.append("pais_legados_que_passam")
        for classe in classes:
            placar.somar(empresa.pk, comp, classe, ch.colaborador_id, dia, unidade=ch.pk)

    for ch in candidatos.iterator(chunk_size=200):
        empresa = ch.colaborador.empresa
        dia = dia_do_fato(ch, fortes=True)
        comp = competencia_do_dia(empresa, dia)
        if comp not in COMPETENCIAS or dia > HOJE:
            continue
        celula = ch.celula
        if celula is None or celula.data != dia or celula.colaborador_id != ch.colaborador_id:
            celula = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
        if not pode_executar_csf(
            ch, celula, agora=AGORA, janelas_regen=lambda: janelas(ch.colaborador_id),
        ):
            continue
        justificativas = pendentes_do_vinculo([ch])
        if not justificativas:
            continue
        if retencao_da_retratacao(ch, via_reconciliar=True, agora=AGORA) is not None:
            classe = "justificativas_fix_a_retidas_em_seco"
        elif any(
            p.celula_id == celula.pk and p.data_evento == celula.data
            and not pergunta_em_voo(p.pk) and pergunta_viva(p, agora=AGORA)
            for p in ch._ancoradas(agora=AGORA)
        ):
            classe = "justificativas_fix_a_depende_da_baixa"
        elif reconciliaria(ch):
            classe = "justificativas_fix_a_portas_em_seco"
        else:
            classe = "justificativas_fix_a_retidas_em_seco"
        for j in justificativas:
            for grupo in ("justificativas_candidatas_csf", classe):
                placar.somar(empresa.pk, comp, grupo, j.colaborador_id, dia, unidade=j.pk)
    return placar.resultado(
        dias_do_item_4="dia_do_fato_do_chamado_csf",
        rejeicoes_efetivas_do_item_4=NV,
    )


# app/ponto/management/commands/pautas_discordantes.py:55 e :69.
# app/ponto/services/pautas_dos_discordantes.py:38, :104, :115, :147 e :187.
# app/pautas/models.py:57, :77 e :89, app/pautas/services.py:382.
def o178():
    from pautas.models import Pauta
    from ponto.management.commands.pautas_discordantes import Command
    from ponto.services import pautas_dos_discordantes as produtor

    empresa = empresa_amostra()
    apurador = Command()
    classes = (
        "alvo", "alvo_sem_pauta", "pautas_com_alvo", "pautas_sem_prazo",
        "pautas_sem_leitura", "pautas_sem_prazo_e_sem_leitura",
        "pautas_vencidas_sem_leitura", "pautas_legadas_sem_alvo",
        "legadas_sem_prazo_e_sem_leitura", "sem_leitura_do_juiz", "estrutura",
    )
    placares = {dono: Placar(classes) for dono in (*produtor.DONOS_DE_PAUTA, "indeterminado")}

    for comp in COMPETENCIAS:
        mes, ano = comp
        sem_leitura = []
        apurado = apurador.apurar(mes, ano, [empresa.pk], HOJE, agora=AGORA, sem_leitura=sem_leitura)
        alvo_completo, _ = produtor.alvo_da_apuracao(apurado)
        ate_o_corte = [it for it in apurado if it["data"] <= HOJE]
        alvo, estrutura = produtor.alvo_da_apuracao(ate_o_corte)
        sem_destino = placares["indeterminado"]
        for it in sem_leitura:
            if it["data"] <= HOJE:
                sem_destino.somar(empresa.pk, comp, "sem_leitura_do_juiz",
                                  it["colaborador_id"], it["data"])
        if estrutura:
            for it in ate_o_corte:
                if it["dono"] not in produtor.DONOS_DE_PAUTA:
                    sem_destino.somar(empresa.pk, comp, "estrutura", it["colaborador_id"], it["data"])

        ancora = f"{empresa.pk}:{ano:04d}-{mes:02d}"
        pautas = defaultdict(list)
        for p in Pauta.objects.vivas().filter(
            ancora_tipo=produtor.ANCORA, destinatario_departamento=produtor.DEPARTAMENTO,
            texto__startswith=produtor.MARCADOR, ancora_id=ancora, criado_em__lte=AGORA,
        ).only("texto", "lido_em", "prazo").iterator(chunk_size=200):
            pautas[produtor._chave_do_texto(p.texto)].append(p)

        for chave, it in alvo.items():
            placar = placares[it["dono"]]
            cid = it["colaborador_id"]
            for dia in it["datas"]:
                placar.somar(empresa.pk, comp, "alvo", cid, dia, unidade=chave)
                if not pautas.get(chave):
                    placar.somar(empresa.pk, comp, "alvo_sem_pauta", cid, dia, unidade=chave)
                for p in pautas.get(chave, ()):
                    grupos = ["pautas_com_alvo"]
                    if p.prazo is None:
                        grupos.append("pautas_sem_prazo")
                    if p.lido_em is None:
                        grupos.append("pautas_sem_leitura")
                        if p.prazo is None:
                            grupos.append("pautas_sem_prazo_e_sem_leitura")
                        elif p.prazo < HOJE:
                            grupos.append("pautas_vencidas_sem_leitura")
                    for grupo in grupos:
                        placar.somar(empresa.pk, comp, grupo, cid, dia, unidade=p.pk)

        for chave in pautas.keys() - alvo_completo.keys():
            partes = chave.split()
            dono, cid = "indeterminado", None
            if len(partes) == 4 and partes[2].startswith("col") and partes[2][3:].isdecimal():
                candidato = int(partes[2][3:])
                if (partes[1] in produtor.DONOS_DE_PAUTA
                        and produtor.cabeca(partes[1], candidato, ano, mes) == chave):
                    dono, cid = partes[1], candidato
            for p in pautas[chave]:
                placares[dono].somar(empresa.pk, comp, "pautas_legadas_sem_alvo",
                                     cid, None, unidade=p.pk)
                if p.prazo is None and p.lido_em is None:
                    placares[dono].somar(empresa.pk, comp, "legadas_sem_prazo_e_sem_leitura",
                                         cid, None, unidade=p.pk)
    return {
        "empresa_id": empresa.pk,
        "dias_das_pautas_legadas_sem_alvo": NV,
        "por_dono": {dono: placar.resultado() for dono, placar in placares.items()},
    }


# app/ponto/turnos.py:1848, :3001, :3036 e :3066.
# app/escala/alimentacao.py:301 e :346, app/escala/utils.py:2391.
# app/chamados/services/fabrica_da_celula.py:307 e :317.
def o143():
    from chamados.services.fabrica_da_celula import _pautas_cadastro, pauta_cadastro_existente
    from colaboradores.models import Colaborador
    from escala.alimentacao import vinculos_dos_dias
    from escala.utils import minutos_previstos_do_dia
    from ponto.turnos import batidas_apuraveis, dias_das_batidas_identificadas, janela_com_pad

    empresa = empresa_amostra()
    admin = lista_do_admin(empresa)
    placar = Placar((
        "batida_apuravel_sem_vinculo_do_dia", "na_lista_do_admin",
        "com_pauta_de_cadastro", "com_pauta_de_cadastro_com_prazo",
        "com_outro_dia_previsto_ate_o_corte",
    ))
    sem_dia = 0
    for comp in COMPETENCIAS:
        ini, fim = janela_fechamento(*comp, empresa)
        fim = min(fim, HOJE)
        if ini > fim:
            continue
        pad_ini, pad_fim = janela_com_pad(ini, fim)
        lo = timezone.make_aware(datetime.combine(pad_ini, time.min))
        hi = timezone.make_aware(datetime.combine(pad_fim, time.max))
        batidas = list(batidas_apuraveis(None, lo, hi).filter(colaborador__empresa=empresa)
                       .only("colaborador").iterator(chunk_size=1000))
        dias = dias_das_batidas_identificadas(batidas)
        sem_dia += sum(dia is None for dia in dias.values())
        pares = {(b.colaborador_id, dias[b.pk]) for b in batidas
                 if dias[b.pk] is not None and ini <= dias[b.pk] <= fim}
        afetados = {par for par, vinculo in vinculos_dos_dias(pares).items() if vinculo is None}
        colabs = Colaborador.objects.in_bulk({cid for cid, _ in afetados})
        pautas_com_prazo = defaultdict(list)
        for ancora, feito, cancelado in _pautas_cadastro(vivas=False).filter(
            ancora_id__in=[str(cid) for cid in colabs], prazo__isnull=False,
        ).values_list("ancora_id", "feito_em", "cancelado_em"):
            fechou = cancelado or feito
            pautas_com_prazo[ancora].append(timezone.localdate(fechou) if fechou else None)

        @lru_cache(maxsize=None)
        def dias_previstos(cid):
            colab = colabs[cid]
            return {dia for n in range((fim - ini).days + 1)
                    if minutos_previstos_do_dia(colab, dia := ini + n * UM_DIA) > 0}

        for cid, dia in sorted(afetados):
            classes = ["batida_apuravel_sem_vinculo_do_dia"]
            if (cid, dia.isoformat()) in admin:
                classes.append("na_lista_do_admin")
            if pauta_cadastro_existente(cid, dia):
                classes.append("com_pauta_de_cadastro")
                if any(fechou is None or fechou >= dia for fechou in pautas_com_prazo[str(cid)]):
                    classes.append("com_pauta_de_cadastro_com_prazo")
            if dias_previstos(cid) - {dia}:
                classes.append("com_outro_dia_previsto_ate_o_corte")
            for classe in classes:
                placar.somar(empresa.pk, comp, classe, cid, dia)
    return placar.resultado(empresa_id=empresa.pk, batidas_sem_dia_no_mapa=sem_dia)


# app/ponto/services/furos_sem_cobranca.py:38, :54, :76 e :108.
# app/ponto/services/afastado_avisa.py:20, app/ponto/turnos.py:2866.
# app/ponto/management/commands/e6_oraculo.py:124 e :182.
# app/escala/services/cadastro_realidade.py:1245.
def o125():
    from colaboradores.models import Colaborador, Empresa
    from ponto import janelas
    from ponto.management.commands.e6_oraculo import InsumosDoDono
    from ponto.services import afastado_avisa, furos_sem_cobranca as vigia

    empresa = empresa_amostra(rollout=True)
    admin = lista_do_admin(empresa)
    placar = Placar((
        "cadastro_fora_da_lista", "batida_sem_chamado_vivo",
        "batida_pergunta_ao_colab", "batida_supervisao_sem_push",
    ))
    filtrar_empresa = Empresa.objects.filter
    afastado_real = afastado_avisa.afastado_na_batida

    def restringir_empresas(*args, **kwargs):
        consulta = filtrar_empresa(*args, **kwargs)
        if not args and kwargs == {"em_rollout": True}:
            return consulta.filter(pk=empresa.pk)
        return consulta

    def afastado_no_corte(colaborador, dia=None):
        return afastado_real(colaborador, dia=dia or HOJE)

    for comp in COMPETENCIAS:
        ini, fim = janela_fechamento(*comp, empresa)
        ate = min(fim, HOJE)
        if ini > ate:
            continue
        hoje_do_vigia = ate + UM_DIA

        # app/ponto/services/furos_sem_cobranca.py:54. Alimenta a janela
        # pedida mantendo a borda exclusiva de hoje e os filtros do vigia.
        def janela_do_vigia(data, emp=None):
            if data == hoje_do_vigia and getattr(emp, "pk", emp) == empresa.pk:
                return ini, fim
            return ja

[truncado em 20000 de 24881 caracteres]

_3097 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
