# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 11:42** · publicado em **19/12/2026 11:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 11:42 · sessao 37df0631c35d · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar suite e RED contra c19 | onde: app/ponto/tests/test_envio_justificativa_unico.py:477

## Alteração

Somente o teste R14 foi alterado. Os quatro subcasos web por entrada agora utilizam uma escala real de 19h às 7h, com entrada registrada às 19h e saída faltante. A montagem reaproveita a escala do E6 e verifica a existência da célula gerada. (`app/ponto/tests/test_envio_justificativa_unico.py:214`, `:489`, `:519`).

No caso do envelope, a grade é gerada antes do nascimento da cobrança. Essa ordem preserva o cenário de envelope pré-existente, pois o cartório pode emitir cobrança de furo durante o primeiro envio. (`app/ponto/services/cartorio.py:2159`, `app/ponto/tests/test_envio_justificativa_unico.py:512`).

## Subcasos corrigidos

Estados esperados por leitura do código, com execução pendente **[nao verificado]**.

| `origem_cobranca` | Módulo nascente | Estado esperado após o ato |
|---|---|---|
| False | `turno_aberto` | Vivo, pela saída faltante. |
| False | `batida_ausente` | Vivo, pelo marco S das 07h apagado. |
| True | `turno_aberto` | Ambas as cobranças vivas, reenvio recusado. |
| True | `batida_ausente` | Ambas as cobranças vivas, reenvio recusado. |

Fundamento comum aos quatro casos em `app/ponto/services/cartorio.py:1722`, a cobrança protesta enquanto seus marcos continuam sem lastro. O cartório também contempla o furo parcial e atualiza os marcos faltantes de `batida_ausente` (`:2172`).

O controle julga expressamente as duas cobranças antes do reenvio, confirma a mesma justificativa pendente e exige a recusa com estado idêntico. (`app/ponto/tests/test_envio_justificativa_unico.py:523–535`).

## RED-CERTO

**Mutante:** retirar o filtro `modulo_origem__in=COBRANCAS_DO_TURNO` da comparação da origem viva em `app/ponto/services/justificativa.py:139–144`.

Com a produção da c19, a asserção da linha 540, através de `conferir_resposta` na linha 86, deve falhar nos dois subcasos web por entrada com envelope pré-existente, recebendo `erro` quando exige `sucesso`. O anexo x_2 demonstra essa recusa. RED da montagem corrigida **[nao verificado]**.

As asserções de mesma J, texto atualizado, vínculo e unicidade permanecem nas linhas 546–554.

## Verificação

- Sintaxe Python e `git diff --check` aprovados.
- Diff restrito ao R14, com 25 inserções e 2 remoções.
- Ruff, suíte Django e mutante **[nao verificado]**. Certificação pendente pelo Code e opus. [nao verificado]

## 19/12 11:42 · sessao 8c0d2bb17507 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: rodar a sonda na sombra da main e recuperar as chaves dos DIFFs das candidatas | onde: app/docs/CORTES.md:736

A sonda segue o envelope transacional de x_2. Para obter as rubricas diárias exatas do motor, captura os insumos finais do fechamento e interrompe a preparação do DiaPago antes do bloco de persistência. Assim, utiliza a soma e a atribuição de rubricas existentes no produto. `app/ponto/services/fechamento.py:1389,1463-1498`, `app/ponto/services/dia_pago.py:377-395`.

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from datetime import date
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from folha import porta_export
from folha.export import classificar_export, competencia_entregue
from escala.servico_jornada import turno_cruza_meia_noite

from ponto import turnos as t
from ponto import juiz_batida as juiz
from ponto.models import DiaPago, DecisaoHE
from ponto.motor_calculo_v2 import Motor12x36
from ponto.janelas import periodo_apuracao, periodo_apuracao_atual
from ponto.services import fechamento as f
from ponto.services import dia_pago as dp
from ponto.services import teto_na_lista as teto
from ponto.services.espelho import espelho_do_colab
from ponto.services.gestao_he import estado_por_dia, estado_do_dia
from ponto.services.he_pendente_lavrado import (
    data_do_dia, minutos_fora_do_dia,
)
from ponto.management.commands.e6_oraculo import (
    InsumosDoDono, minutos_do_espelho,
)

ANO = 2026
MESES = (10, 11, 12)
NV = '[nao verificado]'
EPS = 1e-7

# periodo_apuracao(mes, ano, dia_corte=21)
# app/ponto/janelas.py:22
JANELAS = {m: periodo_apuracao(m, ANO, 21) for m in MESES}
INI = JANELAS[10][0]
FIM = JANELAS[12][1]

logging.disable(logging.CRITICAL)

lidos = Counter()
achados = Counter()
erros = Counter()
casos = defaultdict(list)
exposicao = {}
f7c_achados = set()


def competencia(dia):
    # periodo_apuracao_atual(data, dia_corte=21)
    # app/ponto/janelas.py:36
    return periodo_apuracao_atual(dia, 21)[1].month


def local(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def imprimir(**dados):
    print(json.dumps(dados, ensure_ascii=False, default=str))


def erro(grupo, cid, dia, mes, exc):
    erros[grupo] += 1
    tb = exc.__traceback__
    while tb is not None and tb.tb_next is not None:
        tb = tb.tb_next

    onde = (
        f'{tb.tb_frame.f_code.co_filename}:{tb.tb_lineno}'
        if tb is not None else NV
    )

    # Sem mensagem da excecao: pode conter dado pessoal.
    imprimir(
        grupo='ERRO_' + grupo,
        colab=cid,
        dia=dia,
        competencia=mes,
        rubricas_main_min=None,
        excecao=type(exc).__name__,
        onde=onde,
    )


def tentar(grupo, cid, dia, mes, fn):
    lidos[grupo] += 1
    try:
        # Savepoint para uma falha SQL nao inutilizar a leitura seguinte.
        with transaction.atomic():
            return fn()
    except Exception as exc:
        erro(grupo, cid, dia, mes, exc)
        return None


def incluir(grupo, cid, mmdd, **extras):
    dia = (
        mmdd if isinstance(mmdd, date)
        else date.fromisoformat(f'{ANO}-{mmdd}')
    )
    casos[cid, dia].append((grupo, extras))


# H: inventario de origem, inclusive ambos os pares de 29/11.
# app/docs/CORTES.md:736; app/docs/RELATO.md:45
for cid, dia in (
    (129, '10-11'),
    (155, '10-04'),
    (155, '10-18'),
    (129, '10-25'),
    (129, '11-08'),
    (129, '11-15'),
    (155, '11-15'),
    (129, '11-02'),
    (129, '11-29'),
    (155, '11-29'),
):
    incluir('H_ORIGEM', cid, dia)

# F: casos financeiros do inventario.
# app/docs/RELATO.md:54; x_1, secao 1.
for cid, dia in (
    (879, '10-16'),
    (988, '10-16'),
    (988, '10-29'),
    (924, '09-21'),
    (934, '10-16'),
    (865, '10-12'),
):
    incluir('F', cid, dia)

# J: complemento, E6, NOTURNO, REMEDE-R1 e DIA-DO-PAR.
# x_1, secao 1; app/docs/BACKLOG.md:2552
for cid, dia in (
    (174, '10-26'),
    (865, '11-08'),
    (174, '11-14'),
    (200, '10-29'),
    (200, '11-02'),
    (218, '11-14'),
    (296, '11-02'),
    (382, '11-10'),
    (516, '10-23'),
    (727, '11-10'),
    (727, '11-11'),
    (110, '11-12'),
    (113, '10-30'),
    (113, '11-01'),
    (37, '11-14'),
    (841, '11-16'),
    (218, '11-21'),
    (218, '11-30'),
    (272, '12-03'),
    (601, '11-22'),
    (857, '11-28'),
    (911, '10-06'),
    (922, '10-29'),
    (1010, '11-04'),
    (1010, '11-05'),
    (302, '12-06'),
    (992, '12-01'),
):
    incluir('J', cid, dia)

# Dias civis adjacentes para conferir a cauda pelo juiz.
# app/docs/RELATO.md:10987
incluir('J_CAUDA', 516, '10-24')
incluir('J_CAUDA', 727, '11-12')

incluir('I_CONTRAPROVA', 868, '11-16')
incluir('H_CENSO', 788, '09-30')
incluir('H_CENSO', 788, '10-02')
incluir('H_CENSO', 451, '10-23')

# F7c: quatro colaboradores documentados.
# app/docs/RELATO.md:1477
F7C = {81, 788, 936, 369}


# V: consultas reais no instante informado.
def medir_vivo(c, instante):
    # turno_aberto_de(colaborador, agora=None, *,
    #                 hoje=None, para_apuracao=False)
    # app/ponto/turnos.py:2327
    individual = t.turno_aberto_de(c, instante)

    # turnos_abertos_de(colaboradores, agora=None, *,
    #                  celulas=None, batidas=None)
    # app/ponto/turnos.py:2354
    lote = t.turnos_abertos_de([c], instante)[c.pk]

    # sequencia_na_jornada(colaborador, ts)
    # app/ponto/turnos.py:2454
    sequencia = t.sequencia_na_jornada(c, instante)

    # proximo_tipo_de(colaborador, agora=None)
    # app/ponto/turnos.py:2538
    proximo = t.proximo_tipo_de(c, instante)

    return {
        'consulta': local(instante),
        'presenca_individual': bool(individual),
        'presenca_lote': bool(lote),
        'sequencia': sequencia,
        'proximo_tipo': proximo,
    }


def censo_h_v(c, agora):
    # turnos_do_colab(colab, ini, fim, celulas=None, *,
    #                 batida_reapresentada=None, ate=None)
    # app/ponto/turnos.py:1864
    turnos = t.turnos_do_colab(c, INI, FIM, ate=agora)

    # pares_separados_pelo_teto(turnos)
    # app/ponto/turnos.py:190
    pares = t.pares_separados_pelo_teto(turnos)

    # medir(hoje=None, competencias=COMPETENCIAS, colaborador=None)
    # app/ponto/services/teto_na_lista.py:39
    medida = teto.medir(
        hoje=min(FIM, timezone.localtime(agora).date()),
        competencias=3,
        colaborador=c.pk,
    )

    if medida['erros']:
        for _ in range(medida['erros']):
            erro(
                'C9', c.pk, None, None,
                RuntimeError('erro declarado pelo medidor C9'),
            )

    achados['C9_MEDIDOR'] += medida['total']

    for p in pares:
        dia = p['data_turno']
        if not INI <= dia <= FIM:
            continue

        extras = {
            'entrada': local(p['entrada'].timestamp),
            'saida': local(p['saida'].timestamp),
            'vao_min': p['vao_min'],
            'teto_min': p['teto_min'],
            'marco_entrada': str(p['hi']),
            'marco_saida': str(p['hf']),
        }

        # Selecao do inventario HJ, pelo dia devolvido pelo juiz.
        # app/docs/CORTES.md:736
        if c.pk in (129, 155) and (
            dia.weekday() == 6
            or (c.pk == 129 and dia == date(ANO, 11, 2))
        ):
            incluir('H_C9', c.pk, dia, **extras)
            achados['H_C9_PARES'] += 1

        if c.pk in (451, 788):
            incluir('H_CENSO_C9', c.pk, dia, **extras)

        if p['hi'] is None or p['hf'] is None:
            incluir('C9_SEM_MARCO', c.pk, dia, **extras)
            continue

        # turno_cruza_meia_noite(hi, hf)
        # app/escala/servico_jornada.py:104
        if not turno_cruza_meia_noite(p['hi'], p['hf']):
            vivo = tentar(
                'V', c.pk, dia, competencia(dia),
                lambda: medir_vivo(c, p['saida'].timestamp),
            )
            incluir(
                'B_C9_DIURNO_CANDIDATO', c.pk, dia,
                **extras,
                vivo_main=vivo,
                identidade_B_vivo_original=NV,
            )
            achados['B_C9_PARES'] += 1

    # Complemento ainda sem dia conhecido, col882.
    # x_1, secao 1; app/docs/BACKLOG.md:2552
    if c.pk == 882:
        for turno in turnos:
            if (
                turno.aberto
                and INI <= turno.data_turno <= FIM
                and turno.entrada is not None
            ):
                incluir(
                    'V_882_CANDIDATO', c.pk, turno.data_turno,
                    entrada=local(turno.entrada.timestamp),
                )

    return True


def minutos_da_linha(linha):
    if linha is None:
        return None

    # CAMPOS_DIA: unidade declarada em app/ponto/services/dia_pago.py:34-44.
    # Horas: app/ponto/models.py:330-344.
    # Minutos: app/ponto/models.py:345-356.
    # Conversao de unidade apenas.
    return {
        campo: float(getattr(linha, campo)) * (
            60 if campo.startswith('horas_') else 1
        )
        for campo in dp.CAMPOS_DIA
    }


class FimDaPreparacao(BaseException):
    pass


def projetar_dia_pago(**kwargs):
    """
    Executa a preparacao real das instancias em memoria.
    Intercepta a entrada no atomic interno antes da persistencia.
    app/ponto/services/dia_pago.py:160-166,377-395
    """
    projetadas = {}

    def impedir_persistencia(*args, **kw):
        frame = sys._getframe(1)

        if (
            frame.f_code is not dp.lavrar.__code__
            or frame.f_lineno != 393
            or 'novas' not in frame.f_locals
        ):
            raise RuntimeError('borda de preparacao inesperada')

        for linha in frame.f_locals['novas']:
            if linha.tipo == DiaPago.TIPO_DIA:
                projetadas[linha.data] = minutos_da_linha(linha)

        # Interrompe ANTES das linhas 394-395.
        raise FimDaPreparacao()

    with patch.object(transaction, 'atomic', impedir_persistencia):
        try:
            dp.lavrar(**kwargs)
        except FimDaPreparacao:
            return projetadas

    raise RuntimeError('preparacao terminou sem interceptacao')


def financeiro(c, mes, agora):
    capturado = {}
    rastros_f7c = {}
    pausas = defaultdict(list)

    orig_forma = f._forma_da_leitura
    orig_calcular = Motor12x36.calcular_periodo
    orig_juiz = juiz.periodos_do_dia

    # periodos_do_dia(celula, tipo_escala, *, com_intervalo=True,
    #     vinculos_por_id=None, ata_recusada=False,
    #     conferir_tipo_nominal=False)
    # app/ponto/juiz_batida.py:225-226
    def observar_juiz(celula, tipo_escala, **kw):
        try:
            r = orig_juiz(celula, tipo_escala, **kw)
        except Exception as exc:
            # O proprio motor pode capturar esta excecao.
            # app/ponto/motor_calculo_v2.py:664-670
            erro(
                'I_JUIZ', c.pk,
                getattr(celula, 'data', None), mes, exc,
            )
            raise

        if celula is not None:
            intervalo = r.get('intervalo') or {}
            pausas[celula.data].append({
                'minutos': intervalo.get('minutos'),
                'fonte': intervalo.get('fonte'),
            })
        return r

    # Motor12x36.calcular_periodo(self, entrada, saida,
    #                           intervalos=(), *, dia_jornada=None)
    # app/ponto/motor_calculo_v2.py:3044
    def observar_calcular(m, *args, **kw):
        p = orig_calcular(m, *args, **kw)

        if c.pk in F7C and p.saida is not None:
            # _intra_real(intervalos)
            # app/ponto/motor_calculo_v2.py:2145
            gozo = m._intra_real(p.intervalos_do_motor)

            # Selecao pela resposta produzida pelo motor.
            # app/ponto/motor_calculo_v2.py:251-263,3068-3083
            if gozo > EPS and p.intra_descontada <= EPS:
                rastros_f7c[id(p)] = (p, gozo)

        return p

    # _forma_da_leitura(fechamento, retornar_objeto)
    # app/ponto/services/fechamento.py:2171
    def observar_forma(fechamento, retornar_objeto):
        frame = sys._getframe(1)

        if (
            frame.f_code is f.recalcular_fechamento_mes.__code__
            and frame.f_lineno == 1389
        ):
            loc = frame.f_locals
            resultado = loc['resultado']
            grupos = defaultdict(list)

            for p in resultado.periodos + resultado.periodos_ft:
                dia = resultado.dia_da_jornada[id(p)]

                grupos[dia].append({
                    'entrada': local(p.entrada),
                    'saida': local(p.saida),
                    'trabalhados_min': p.minutos_trabalhados,
                    'intra_descontada_min': p.intra_descontada,
                    'aberto': p.turno_aberto,
                })

                rastro = rastros_f7c.get(id(p))
                if (
                    rastro
                    and rastro[0] is p
                    and INI <= dia <= FIM
                    and competencia(dia) == mes
                ):
                    chave = (c.pk, dia)
                    if chave not in f7c_achados:
                        incluir(
                            'F7c_CANDIDATO', c.pk, dia,
                            gozo_min=rastro[1],
                            descontado_main_min=p.intra_descontada,
                        )
                        f7c_achados.add(chave)

            # Mesmos argumentos da lavra motor.
            # app/ponto/services/fechamento.py:1463-1498
            capturado['rubricas'] = projetar_dia_pago(
                colab=c,
                mes=mes,
                ano=ANO,
                periodos=resultado.periodos,
                ft_certa=loc['_ft_certa'],
                ft_feriado=loc['_ft_feriado'],
                ft_sem_escala=loc['_ft_sem_escala'],
                orfaos_por_dia=loc['_orfaos_por_dia'],
                faltas_por_dia=loc['_faltas_por_dia'],
                atraso_por_dia=loc['_atrasos_dia'],
                credito_por_dia=loc['_creditos_dia'],
                reflexo_dsr=fechamento.horas_reflexo_dsr,
                banco=fechamento.saldo_banco_horas,
                abono_por_dia=loc['_abono_dia'],
                previsto_por_dia=loc['_prev_dia_m'],
                realizado_por_dia=loc['_real_dia_m'],
                dia_da_jornada=resultado.dia_da_jornada,
                furos_do_motor=loc['_furos_afirmaveis'],
                versao='motor',
                versao_motor=loc['_carimbo_regua'],
                regua_por_dia=loc['_regua_por_dia'],
            )
            capturado['periodos'] = grupos

        return orig_forma(fechamento, retornar_objeto)

    with (
        patch.object(juiz, 'periodos_do_dia', observar_juiz),
        patch.object(
            Motor12x36, 'calcular_periodo', observar_calcular,
        ),
        patch.object(f, '_forma_da_leitura', observar_forma),
    ):
        # recalcular_fechamento_mes(mes, ano, empresa_id=None,
        #     colaborador_ids=None, ..., somente_leitura=False,
        #     lavrar_dias_pagos=False, retornar_objeto=False,
        #     ..., propagar_falha=False, calcular_devido=False,
        #     ..., agora=None, ...)
        # app/ponto/services/fechamento.py:648-653
        leitura = f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            calcular_devido=True,
            propagar_falha=True,
            agora=agora,
        )

    if c.pk not in leitura or 'rubricas' not in capturado:
        raise RuntimeError('fechamento sem apuracao capturada')

    capturado['pausas'] = pausas
    return capturado


def insumos_j(c, mes, agora):
    ini, fim = JANELAS[mes]
    hoje = timezone.localtime(agora).date()

    # espelho_do_colab(colab, hoje, ..., agora=..., periodo_exato=...)
    # app/ponto/services/espelho.py:1260
    #
    # Chama a autoridade_do_periodo(colaborador, ini, fim, *,
    #                             competencia=None).
    # app/ponto/services/espelho.py:1031,1305-1307
    esp = espelho_do_colab(
        c, hoje, ini, fim,
        agora=agora,
        periodo_exato=True,
    )

    # InsumosDoDono(colaborador, ini, fim, hoje, espelho=None,
    #               *, agora, ...)
    # app/ponto/management/commands/e6_oraculo.py:128
    dono = InsumosDoDono(c, ini, fim, hoje, espelho=esp, agora=agora)

    # estado_por_dia(ids, ini, fim)
    # app/ponto/services/gestao_he.py:69
    decisoes = estado_por_dia([c.pk], ini, fim)

    # data_do_dia(d)
    # app/ponto/services/he_pendente_lavrado.py:32
    dias = {
        data_do_dia(linha): linha
        for linha in esp['dias']
    }

    return dias, dono, decisoes


def medir_j(c, dia, dados_j):
    dias, ins, decisoes = dados_j
    linha = dias.get(dia)

    if linha is None:
        return {'espelho': NV}

    marcas = []
    for b in linha['batidas']:
        # dia_do_turno_da_batida(colab, batida=None, *,
        #     reapresentar=False, tentativa=None, com_turnos=False)
        # app/ponto/turnos.py:3070
        julgado = t.dia_do_turno_da_batida(c, b)
        marcas.append({
            'tipo': b.tipo,
            'hora': local(b.timestamp),
            'dia_julgado': julgado,
        })

    # InsumosDoDono.dono(self, data)
    # app/ponto/management/commands/e6_oraculo.py:182
    dono = ins.dono(dia)

    # minutos_do_espelho(linha)
    # app/ponto/management/commands/e6_oraculo.py:242
    minutos_espelho, fonte = minutos_do_espelho(linha)

    # estado_do_dia(vivo, colab_id, data)
    # app/ponto/services/gestao_he.py:98
    estado = estado_do_dia(decisoes, c.pk, dia)

    # minutos_fora_do_dia(d)
    # app/ponto/services/he_pendente_lavrado.py:60
    pendente = minutos_fora_do_dia(linha)

    # Fotografia da decisao vigente.
    # app/ponto/models.py:1322-1372
    # app/ponto/services/gestao_he.py:110-128
    decisao = (
        DecisaoHE.objects.vigentes()
        .filter(colaborador_id=c.pk, data=dia)
        .values('estado', 'minutos_na_decisao')
        .first()
    )

    return {
        'marcas': marcas,
        'dono_E6': dono,
        'espelho_min': minutos_espelho,
        'fonte_espelho': fonte,
        'oraculo_min': ins.oraculo.minutos.get(str(dia)),
        'he_estado': estado,
        'he_pendente_min': pendente,
        'he_decisao_foto': decisao,
    }


def medir_export(empresa, mes):
    # medir(empresa, mes, ano)
    # app/folha/porta_export.py:374
    r = porta_export.medir(empresa, mes, ANO)

    if r['cartao_x_txt'] is None or r['erro_cartao_x_txt']:
        raise RuntimeError('medidor TXT sem resposta')

    # competencia_entregue(empresa_id, mes, ano, registro=False, *,
    #                      exportacoes=None)
    # app/folha/export.py:668
    entregue = competencia_entregue(empresa.pk, mes, ANO)

    # classificar_export(empresa, mes, ano, fechamentos=None, *,
    #                    abertos_gravados=None)
    # app/folha/export.py:879
    itens = classificar_export(empresa, mes, ANO)

    for item in itens:
        exposicao[item['colaborador_id'], mes] = {
            'status_txt': item['status'],
            'retido_he': item['motivo'] == 'he_sem_decisao',
            'competencia_entregue': entregue,
        }

    imprimir(
        grupo='TXT_RESUMO',
        competencia=mes,
        universo=r['universo'],
        classificados=len(itens),
        cartao_x_txt=r['cartao_x_txt'],
        falhas_proprias=r['falhas_proprias'],
        sem_lavratura=len(r['colabs_sem_lavratura']),
        espelho_x_dia_pago_nao_medido=(
            sum(r['espelho_x_dia_pago_nao_medido'].values())
        ),
        entregue=entregue,
    )


def emitir(c, dia, mes, fin, dados_j, gravados):
    rubricas = fin['rubricas'].get(dia) if fin else None

    j = (
        tentar('J_DIA', c.pk, dia, mes,
              

[truncado em 20000 de 28913 caracteres]

## 19/12 11:42 · sessao 14b2582fb67c · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: fechar atomicidade da recusa, prova do zero e porta do Plano de Folgas | onde: app/ponto/services/cartorio.py:1214

# ABONO-LE-O-CATALOGO — Verificação a7

## 1. A1 — Alcance da recusa

As guardas da primeira passada foram corrigidas nos dois ramos.

| Guarda | Resultado na a7 | Referência |
|---|---|---|
| Competência fechada | Pula antes da recusa | `cartorio.py:1525,1656` |
| Cedo | Pula no ramo normal, conforme a MAIN | `cartorio.py:1658` |
| Completar status | Dispensa a conferência do efeito | `cartorio.py:1449,1537,1687` |
| Entregue com ponta sem par | Conserva a ata nos dois ramos | `cartorio.py:1539,1694` |
| Impressão em dia | Pula antes da recusa | `cartorio.py:1541,1698` |
| Foto L-124 | Conserva a guarda anterior | `cartorio.py:1704` |
| Comparação final da ponta | Também integra a conferência | `cartorio.py:1830-1843` |

Referências da tabela em `app/ponto/services/cartorio.py`.

A validação de faixa permanece anterior a essas guardas. Trata-se da recusa preexistente da MAIN. `app/ponto/services/cartorio.py:1303-1306`, `x_1_diff_obra.patch`.

**A1 fecha para uma passada com insumos estáveis. A atomicidade do ato completo permanece aberta pelo achado B1 abaixo.** `app/ponto/services/cartorio.py:1122,1157,1214`.

## 2. Conferência antecipada

A conferência deixa os contadores e a lavratura para o laço efetivo. Entretanto, ela publica temporariamente a ata em `_tl.atas`, restaura a entrada anterior, alimenta caches locais e pode alimentar o memo de `pergunta_viva`. Também pode adquirir a trava de entrega e acrescentar datas a `dias_entregues`. `app/ponto/services/cartorio.py:1455-1463,1666,1751-1754,1772-1776,1825,1832-1843`, `app/chamados/juizes.py:964-977`.

Os pulos são consultados novamente. A cobertura é relida e o memo das perguntas pode sobreviver à conferência porque as instâncias dos chamados são reutilizadas. Uma divergência concreta causada exclusivamente por esse memo dentro da mesma passada permanece [nao verificado]. `app/ponto/services/cartorio.py:1618,1666,1718-1725`, `app/chamados/juizes.py:924-933`.

### B1 — BLOQUEIA | A recusa ainda pode chegar depois do push [nao verificado]

A conferência antecede os efeitos de cada chamada de `_julgar_colab_corpo`. O ato completo pode chamar esse corpo novamente depois de emitir cobranças, reconciliar e fabricar perguntas. Cada chamada remonta a grade. `app/ponto/services/cartorio.py:1122,1157,1180,1208-1214,1399`.

**Contraexemplo por intercalação permitida pelo código:**

1. Dia A tem furo cobravel. Dia B tem ausência aprovada com efeito ABONA válido. Ambos passam pela primeira conferência. `app/ponto/services/cartorio.py:1429-1451`.
2. A emite chamado e push de supervisão. B recebe sua lavra válida. `app/ponto/services/cartorio.py:2185-2205`, `app/ponto/management/commands/detectar_ausencias.py:788-799`.
3. Antes da releitura, o DP inativa o tipo de B. A edição grava o catálogo diretamente, sem adquirir as travas do julgamento. Com a invalidação ou expiração do cache, a nova grade recebe efeito `None`. `app/ponto/services/ausencia.py:1987-2000`, `app/ponto/catalogo/ausencias.py:257-281,293-295`, `app/escala/utils.py:1310-1313`.
4. A releitura posterior à emissão recusa B. A transação desfaz as gravações, enquanto o push já foi chamado. `app/ponto/services/cartorio.py:1208-1214,1250-1252,1276-1277,1840`.

**MAIN:** essa recusa de efeito inexistia. O produtor do julgamento é o cron diário com `--apply`. `x_1_diff_obra.patch`, `app/config/crons.py:671`.

Ocorrência real dessa intercalação [nao verificado]. O teste novo cobre a ausência inválida desde o início do ato e deixa essa segunda geometria sem prova. `app/ponto/tests/test_abono_a4_portas.py:275-307`.

## 3. Contadores, ordem e veredito

A extração conserva a correspondência dos contadores da MAIN.

- `status` chama `_completar_status`.
- `cedo` incrementa exclusivamente `cedo`.
- `sem_dia` mantém o silêncio.
- Os demais pulos incrementam `pulados`, inclusive a contagem especial da competência fechada.

`app/ponto/services/cartorio.py:1323-1333`, `x_1_diff_obra.patch`.

A seleção efetiva conserva sua ordem original. Os candidatos da conferência passam antes dela, sem incrementar os contadores por seus pulos. As alterações de impressão pela v6 são as previstas pela obra. `app/ponto/services/cartorio.py:592-593,1547-1559,1716-1754,1830-1847`.

Regressão adicional de contador ou veredito em dia de efeito válido [nao verificado].

## 4. A2 — Propagação da recusa

| Porta | Situação na a7 |
|---|---|
| Lote principal | Registra a recusa e continua por colaborador. `app/ponto/management/commands/processar_cartorio.py:80-85` |
| Vigia | Registra, conta e continua por célula. `app/ponto/services/vigia_de_hora.py:185-195` |
| Passivo | Registra, conta e continua por item. `app/ponto/services/furos_sem_cobranca.py:130-136` |
| Cobrança manual | Preserva a trilha do toque e devolve aviso com o motivo. `app/chamados/services/cobrar_dia.py:39-46`, `app/chamados/views_cobrar.py:347-348` |

**O `fechados.pop()` está correto.** A mesma condição `apply_ and not _pend` controla a inclusão e a retirada. Nenhuma outra célula é acrescentada à lista entre essas duas operações. `app/ponto/services/vigia_de_hora.py:175-189`.

### B2 — BLOQUEIA | Plano de Folgas ainda derruba o ato e esconde o motivo do admin

**Contraexemplo:** retirar uma folga de novembro sobre a qual existe ausência integral aprovada de tipo posteriormente inativado. A retirada da folga passa pela porta existente, a grade continua classificando o dia como ausência e a relavra forçada recusa seu efeito. `app/escala/folgas.py:369-384,398-409`, `app/escala/utils.py:1332-1346`, `app/ponto/services/cartorio.py:1429-1444`.

O Plano fornece `apos_julgar`, modalidade que propaga a exceção. As duas views executam em transação e deixam a recusa escapar. A interface apresenta apenas “Falha ao aplicar as folgas.” O admin perde a data, o tipo e a instrução de correção. `app/escala/folgas.py:393-409`, `app/ponto/portas/celula.py:540-560`, `app/escala/views_plano_folgas.py:134-135,169-174,181-182,244-254`, `app/templates/escala/plano_folgas.html:264-265`.

**MAIN:** a recusa de efeito não existia. A porta de produção é efetivamente ligada às duas rotas da tela. `x_1_diff_obra.patch`, `app/escala/urls.py:9-10`.

### Demais chamadores

| Chamador | Tratamento |
|---|---|
| Signals de batida e ausência | Registram o erro e interrompem os demais dias daquela chamada. `app/ponto/signals.py:97-114,167-188` |
| Signal de chamado | Captura pelo tratamento existente. `app/chamados/signals.py:233-241` |
| Regeneração ordinária | Registra e prossegue conforme modalidade. `app/ponto/portas/celula.py:552-563` |
| Pós-vínculo | Registra e continua. `app/colaboradores/services/pos_vinculo.py:78-85` |
| Reconciliador C2 | Captura e devolve contexto sem nomeação do marco. O nascimento indevido de chamado por essa recusa específica permanece [nao verificado]. `app/chamados/reconciliador.py:890-903,1045-1060,1100-1112` |
| Desfazer corroboração | Grava a régua antes de rejulgar. O comando captura outra classe de exceção. `app/escala/regua_defesa.py:717-725`, `app/escala/management/commands/desfazer_corroboracao_regua.py:47-55` |
| Comandos avulsos | Propagam a recusa visivelmente, conforme D4. `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/management/commands/curar_residuo_bug115.py:146` |

## 5. A3 — Prova de zero

### B3 — BLOQUEIA | O juiz converte jornada desconhecida em zero

A cura resolve o contraexemplo anterior do plantão de 660 minutos sem linha. Entretanto, exige `== 0` de uma função que também devolve zero quando a jornada é desconhecida. `app/ponto/services/dia_pago.py:481-493`, `app/escala/utils.py:2428-2433`.

**Contraexemplo concreto:**

- Dia A possui ata SUPRIME e DiaPago zerado.
- Dia B está sem linha, pertence a uma escala 12x36 sem âncora declarada e sem fotografia de folgas. A resposta de `eh_dia_trabalho` é `None`.
- `minutos_previstos_do_dia` converte essa resposta em `0`. O cartão aceita a supressão do previsto de todo o recorte como comprovada.

`app/escala/models.py:960-965,1121-1125,1515-1521`, `app/escala/utils.py:2428-2429`, `app/ponto/services/dia_pago.py:478-493`, `app/relatorios/cartao_pela_celula.py:162-167`.

A mesma confusão ocorre com uma célula `trabalha=None`, estado explicitamente admitido pelo modelo. `app/escala/models.py:1241-1243,1844-1847`.

**MAIN:** a soma zero conservava o previsto apresentado pelo espelho. `x_1_diff_obra.patch`, `app/relatorios/cartao_pela_celula.py:194-204`.

O RED atual simula `None` no retorno de `minutos_previstos_do_dia`. Assim, deixa de exercitar justamente a conversão real de desconhecido para zero. `app/relatorios/tests/test_lavratura_parcial.py:235-237`.

### Demais fronteiras

| Dia sem linha | Resultado |
|---|---|
| Folga conhecida | Aceita zero. `app/escala/utils.py:2428-2429` |
| Sem escala vigente | Aceita zero. `app/escala/utils.py:2418-2424` |
| Antes da admissão | Consulta a vigência da escala, independentemente da admissão. `app/escala/alimentacao.py:222-224,281-298` |
| Depois do desligamento | Também depende da vigência da escala. Um vínculo ainda abrangente pode responder previsto positivo. `app/escala/utils.py:2422-2436` |

Nas duas últimas fronteiras, a grade possui uma autoridade adicional de vínculo empregatício. Portanto, uma escala abrangendo data fora do vínculo pode impedir a publicação de zero mesmo quando a grade exclui aquele dia. Ocorrência dessa configuração em produção [nao verificado]. `app/escala/services/leitor_celula.py:38-65,517-523`.

### F1 — FILA | Custo adicional específico da a7

Além das consultas anteriores, a cura carrega células, escalas e folgas por colaborador. O carregador de folgas respeita meses completos. Entretanto, dias sem célula sujeitos à regra de feriado ainda podem provocar consultas individuais ao calendário.

`app/ponto/services/dia_pago.py:489-493`, `app/escala/alimentacao.py:75-104`, `app/escala/models.py:1519,1548-1553`, `app/core/feriados.py:81-83,101-105`.

**MAIN:** esse percurso adicional de comprovação do zero inexistia. Quantidade efetiva de consultas em lote [nao verificado]. `x_1_diff_obra.patch`.

## 6. Dinheiro e exportação

- As rubricas diretas do TXT continuam lendo os campos próprios de HE, adicional noturno, intrajornada, atraso, saída antecipada e datas de falta. Os três mapas alterados não entram diretamente nesse gerador. `app/folha/export.py:437-475,843-857`.
- A 09 exportada permanece sujeita à guarda existente do mensal e do retrato. A igualdade integral dos registros é exigida pelo teste específico. `app/ponto/services/fechamento.py:39-55,773-792`, `app/ponto/services/dia_pago.py:540-549`, `app/ponto/tests/test_abono_a4_portas.py:110-129`.
- Uma exportada fora da guarda pode receber alterações nos três campos do retrato. Esse caminho já existia na MAIN. A v6 acrescenta a possibilidade de alteração dos respectivos valores lavrados. `app/ponto/services/dia_pago.py:550-575`, `app/ponto/services/fechamento.py:760-765`, `x_1_diff_obra.patch`.

Impacto efetivo por rubrica, elegibilidade, retenções e igualdade do TXT em produção [nao verificado]. O ensaio de folha na sombra fica fora da contagem deste laudo.

## 7. RED, mutantes e asserções antigas

O placar fornecido registra controle de 124 testes OK. O RED tem seis resultados negativos, coerentes com os seis defeitos que a a6 ainda apresentava. A prova de recusa antecipada já era satisfeita pela validação integral da a6. `x_7_placar.txt:1-2`, `x_2_diff_volta.patch`. [nao verificado]

| Mutante | Teste que aparece no placar | Motivo esperado | [nao verificado]
|---|---|---|
| N1 | Entregue sem par | Recusa indevidamente o colaborador |
| N2 | Recusa antes da emissão e lote | Permite efeitos antes da recusa |
| N3 | Completar status | Interrompe preenchimento de status |
| N4 | Vigia | Interrompe a varredura |
| N5 | Passivo | Interrompe os itens seguintes |
| N6 | POST cobrar dia | Exceção escapa da resposta |
| N7 | Cartão | Apaga as 11 horas do plantão sem linha |

`x_7_placar.txt:3-9`, `x_4_relato.md`, `app/ponto/tests/test_abono_a4_portas.py:215,250,275,310`, `app/ponto/tests/test_vigia_de_hora.py:132`, `app/chamados/tests/test_cobrar_dia.py:113`, `app/relatorios/tests/test_lavratura_parcial.py:193`.

Todos os onze mutantes anteriores também aparecem mortos. A asserção ou exceção exata responsável por cada morte permanece [nao verificado], pois o placar apresenta somente nomes e totais. `x_7_placar.txt:10-20`.

**Asserções antigas:** o diff da volta acrescenta testes sem remover asserções existentes. No diff integral, as alterações de C7 e O219 acompanham a v6, e o mutante B5u passa a retirar também o novo insumo da cobertura. Não encontrei afrouxamento no material fornecido. `x_2_diff_volta.patch`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`, `app/ponto/tests/test_o219_versao_da_regra.py:79-82`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177`.

---

**Veredito:** A1 parcialmente fechado, A2 fechado nas quatro portas tratadas e A3 ainda aberto. Antes do opus final, faltam provas pela releitura posterior à emissão, pelo POST do Plano de Folgas e pelo juiz real diante de jornada indeterminada. `app/ponto/services/cartorio.py:1214`, `app/escala/views_plano_folgas.py:245`, `app/escala/utils.py:2428`.

Identidade Git da cópia, execução independente da suíte e reprodução em produção [nao verificado]. A verificação foi exclusivamente em leitura. [nao verificado]

## 19/12 11:38 · sessao a36f24ad66d2 · - · - · origem=Ronald (tmux)

- **Rubricas atuais por dia:** capturar os insumos finais do fechamento em `_forma_da_leitura` e a projeção em memória de `dia_pago.lavrar`, interrompendo-a antes da linha 391. As duas operações de persistência estão nas linhas 394–395. `app/ponto/services/fechamento.py:1389,1463–1498`, `app/ponto/services/dia_pago.py:377–395`.
- **F7c:** capturar retornos reais de `Motor12x36.calcular_periodo`, medindo a pausa por `_intra_real` e confrontando `intra_descontada`. `app/ponto/motor_calculo_v2.py:2145,3044–3089`.
- **B3 INTERVALO:** requer a candidata f14. O campo `decisao_intervalo` utilizado pelo anexo x_2 não existe no `PeriodoCalculo` da cópia. `app/ponto/motor_calculo_v2.py:208–264`, `app/docs/RELATO.md:1421,1432`.

Assinaturas, pontos de captura e fragmentos foram enviados ao agente principal. Execução e resultados na sombra [nao verificado].

## 19/12 11:38 · sessao 2e2439f0bfdb · - · - · origem=Ronald (tmux)

- **J:** `dia_do_turno_da_batida` devolve a data julgada ou `None`; `espelho_do_colab` fornece as marcas e a autoridade empregada; `InsumosDoDono.dono` classifica em CADASTRO, BATIDA ou ESTRUTURA. `app/ponto/turnos.py:3070`, `app/ponto/services/espelho.py:1260,1392`, `app/ponto/management/commands/e6_oraculo.py:182`.
- **F7c:** capturar os retornos reais de `Motor12x36.calcular_periodo` nos quatro colaboradores, com período fechado, pausa positiva medida por `_intra_real(p.intervalos_do_motor)` e `p.intra_descontada == 0`. O dia deve vir de `resultado.dia_da_jornada[id(p)]`. `app/ponto/motor_calculo_v2.py:251-261,2145,3044,3068-3083`.
- **B3 INTERVALO:** exige a candidata f14. O seletor de x_2 depende de `decisao_intervalo`, ausente na árvore consultada. Identidades e diferenças individuais permanecem [nao verificado]. `app/docs/RELATO.md:1421,1432`.
- **HE:** medir a pendência viva por `minutos_fora_do_dia`, o estado por `estado_por_dia` e `estado_do_dia`, e a fotografia da autorização por `DecisaoHE.objects.vigentes()`. `app/ponto/services/he_pendente_lavrado.py:60`, `app/ponto/services/gestao_he.py:69,98,110-128`, `app/ponto/models.py:1322-1372`.

Nenhuma rotina do produto executada. Medidas na sombra [nao verificado].

## 19/12 11:37 · sessao 8ec173d0f9d9 · - · - · origem=Ronald (tmux)

H e B devem partir do C9 efetivamente declarado por `pares_separados_pelo_teto(turnos_do_colab(...))`, com os campos `data_turno`, `entrada`, `saida`, `hi`, `hf`, `teto_min` e `vao_min`. `app/ponto/turnos.py:190-222,1864-1881`.

A seleção dos domingos dos colaboradores 129 e 155, incluindo o caso 129 de 02/11, corresponde ao inventário fornecido. `app/docs/RELATO.md:45,10257`.

Para B, a classificação diurna usa `turno_cruza_meia_noite(hi,hf)`. A sonda pode confrontar a contagem C9 diurna com os 13 pares esperados. A correspondência com os nove B_vivo permanece [nao verificado], pois o predicado e o instante de consulta da sonda original não constam do material fornecido. `app/escala/servico_jornada.py:104`, `app/docs/RELATO.md:1388`.

As consultas retrospectivas de presença exigem cuidado com marcas posteriores ao instante consultado e com o desligamento atual. `app/ponto/turnos.py:2250-2255,2337-2351,2430-2451`.

As assinaturas e limitações foram encaminhadas ao agente principal. Nenhuma rotina do produto foi executada.

## 19/12 11:36 · sessao ca5ce97a8c11 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: certificar os REDs e fechar B-I28 pela regra | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5259

## 1. Diff por decisão

| Decisão | Alteração realizada | Onde |
|---|---|---|
| D1 | Predicado cadastral compartilhado entre o previsto e o juiz financeiro. Plantão conserva o previsto bruto. | `app/ponto/juiz_batida.py:298,315,1009` |
| D2 | Juiz entrega `base_financeira_main` quando a duração saiu do previsto e a valoração permanece conservada. | `app/ponto/juiz_batida.py:847,1270` |
| D2 | Leitura da base financeira no teto L-093, limite do 12x36 e limite do Comercial. O suprimido continua respeitando o desconto histórico do cadastro. | `app/ponto/motor_calculo_v2.py:1338,2114,2179,3870` |
| D3 | Juiz entrega as faltas escalares lavradas. Export consome a resposta e conserva as recusas existentes. | `app/ponto/juiz_batida.py:759`, `app/folha/export.py:1327-1335` |
| D4 | Esmeril alimenta células e utiliza a apuração por fatia de vínculo. | `app/ponto/services/esmeril_espelho.py:193-210` |
| D5 | Fixtures e gabaritos tratados conforme a tabela abaixo. B-I28 permanece com pendência numérica. | `app/ponto/tests/test_o280_bateria_da_lei.py:5141,5259` |
| D6 | Composição atualizada, censo da geradora corrigido e controle temporal acrescentado. | `app/core/tests/test_medida_turno_do_par.py:136`, `app/escala/tests/test_contract_juiz_escala.py:126`, `app/ponto/tests/test_intervalo_regressoes_f17.py:175` |
| D7 | Retirado o retorno sem leitor de `_reapurar_he_das_parcelas`. | `app/ponto/motor_calculo_v2.py:2206` |
| D8 | F7c conserva a valoração histórica e recebe a base financeira entregue pelo juiz. | `app/ponto/juiz_batida.py:373,1270` |

**Juízes novos = 0.** A decisão continua publicada por `app/ponto/juiz_batida.py:1235`.

## 2. REDs da f17

Todos escritos com relógio fixado e gabaritos definidos pelas contas abaixo.

| Caso | Conta exigida | RED |
|---|---|---|
| I26-A1 | P720−60=660, T680−60=620, A40, HE0 | `app/ponto/tests/test_intervalo_regressoes_f17.py:82` |
| Plantão 24h | P1440, T1410, A30 | `app/ponto/tests/test_intervalo_regressoes_f17.py:103` |
| F7c 21–03 | P publicado300, base financeira360, T histórico360, HE0 | `app/ponto/tests/test_intervalo_regressoes_f17.py:108` |
| Multipar 12x36 | T600+50=650, base financeira720, teto70, A30, HE0 | `app/ponto/tests/test_intervalo_regressoes_f17.py:118` |
| Multipar Comercial | T330+230=560, base financeira540, HE20 | `app/ponto/tests/test_intervalo_regressoes_f17.py:128` |
| L-084 | P publicado300, base financeira360, T360, A0, HE0 | `app/ponto/tests/test_intervalo_regressoes_f17.py:138` |
| L-033, flag falsa | P480, T480, I0, duas perguntas vivas, pagável | `app/ponto/tests/test_intervalo_regressoes_f17.py:166` |
| L-033, flag verdadeira | Mesma conta e mesmas perguntas | `app/ponto/tests/test_intervalo_regressoes_f17.py:169` |
| Ponta externa | Retenção com saída aberta, inclusive diante de falta escalar previamente lavrada | `app/ponto/tests/test_intervalo_regressoes_f17.py:172`, `app/folha/tests/test_furo_so_intervalo_nao_retem.py:151` |
| Teto temporal | 19–07, sem pergunta às 06:57, duas perguntas às 07:05 e controle com turno aberto | `app/ponto/tests/test_intervalo_regressoes_f17.py:175,187` |
| Esmeril | Testemunha financeira com célula e vínculo alimentados | `app/ponto/tests/test_intervalo_regressoes_f17.py:82` |

Execução dos REDs e morte dos mutantes [nao verificado].

## 3. Relação dos 56 vermelhos

### F2 — 26 testes abastecidos pela mesma fixture [nao verificado]

A fixture compartilhada de `c_mat` recebe S00:00/E01:00. O destino passa a representar a jornada completa de 19–07, com P=T=720−60=660. As assertivas originais dos 26 testes foram preservadas. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-58`.

| Nº | Teste | Alteração e conta | [nao verificado]
|---:|---|---|
| 1 | `test_RED_json_legado_sem_prova_de_escrita_recusa_mesmo_com_dia_igual` — `app/chamados/tests/test_e1_v15f.py:263` | F2, destino 660 min |
| 2 | `test_RED_reversao_da_ida_mista_preserva_correcao_posterior_da_recusada` — `app/chamados/tests/test_e1_v15f.py:222` | F2, destino 660 min |
| 3 | `test_RED_reversao_recusa_dia_que_mudou_apos_a_ida` — `app/chamados/tests/test_e1_v15f.py:250` | F2, destino 660 min |
| 4 | `test_RED_grupo_de_DUAS_linhas_do_arquivo_fica_inteiro` — `app/chamados/tests/test_e1_c2_reversao_por_grupo.py:69` | F2, destino 660 min |
| 5 | `test_RED_grupo_vetado_fica_intacto_e_contado_e_os_outros_revertem` — `app/chamados/tests/test_e1_c2_reversao_por_grupo.py:29` | F2, destino 660 min |
| 6 | `test_controle_pk_sumido_desfaz_todas` — `app/chamados/tests/test_e1_c2_reversao_por_grupo.py:45` | F2, destino 660 min |
| 7 | `test_controle_sem_veto_reverte_todas` — `app/chamados/tests/test_e1_c2_reversao_por_grupo.py:59` | F2, destino 660 min |
| 8 | `test_RED_reversao_passa_pelo_mesmo_veto` — `app/chamados/tests/test_e1_v13d_exportada_fora.py:400` | F2, destino 660 min |
| 9 | `test_RED_a_linha_da_exportada_fica_fora_contada_e_as_outras_migram` — `app/chamados/tests/test_e1_v13d_exportada_fora.py:222` | F2, destino 660 min |
| 10 | `test_RED_o_GRUPO_sai_inteiro_a_linha_aberta_do_fato_da_exportada_nao_migra` — `app/chamados/tests/test_e1_v13d_exportada_fora.py:268` | F2, destino 660 min |
| 11 | `test_RED_o_apply_nao_move_a_conversa` — `app/chamados/tests/test_e1_v15f.py:84` | F2, destino 660 min |
| 12 | `test_G7_colisao_no_apply_a_segunda_recusa` — `app/chamados/tests/test_e1_v15f.py:373` | F2, destino 660 min |
| 13 | `test_G8_escrita_parcial_no_grupo_desfaz_o_grupo_inteiro` — `app/chamados/tests/test_e1_v15f.py:396` | F2, destino 660 min |
| 14 | `test_MORDE_o_reverter_sem_o_atomic_proprio` — `app/chamados/tests/test_e1_v15g.py:147` | F2, destino 660 min |
| 15 | `test_RED_pk_de_conversa_no_arquivo_e_falha_e_nada_volta` — `app/chamados/tests/test_e1_v15g.py:108` | F2, destino 660 min |
| 16 | `test_a_reversao_escreve_dentro_do_atomic_proprio` — `app/chamados/tests/test_e1_v15g.py:136` | F2, destino 660 min |
| 17 | `test_o_fonte_real_recompilado_e_fiel` — `app/chamados/tests/test_e1_v15g.py:141` | F2, destino 660 min |
| 18 | `test_RED_a_reversao_trava_na_ordem` — `app/chamados/tests/test_e1_v15f.py:151` | F2, destino 660 min |
| 19 | `test_RED_ida_e_volta_de_pergunta_com_batida_origem` — `app/chamados/tests/test_e1_v15f.py:171` | F2, destino 660 min |
| 20 | `test_RED_ida_recusa_turno_de_outra_batida` — `app/chamados/tests/test_e1_v15f.py:211` | F2, destino 660 min |
| 21 | `test_MORDE_as_vivas_vao_ao_dia_do_turno_e_o_diurno_fica` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:129` | F2, destino 660 min |
| 22 | `test_MORDE_migrada_o_plantio_e_reconhecido_e_o_descarimbo_nao_dispara` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:112` | F2, destino 660 min, `descarimbaria=0` |
| 23 | `test_MORDE_aplicar_duas_vezes_mesmo_estado_e_uma_linha_de_trilha` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:166` | F2, destino 660 min |
| 24 | `test_MORDE_colisao_com_o_fato_ja_aberto_no_dia_do_turno_fica_FORA` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:198` | F2, destino 660 min |
| 25 | `test_MORDE_dry_nao_escreve` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:151` | F2, 3 candidatas, `descarimbaria=0` |
| 26 | `test_MORDE_reversao_devolve_o_gravado` — `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:177` | F2, destino 660 min, um arquivo de reversão |

O controle complementar retira as duas batidas internas e exige veto, rollback e ausência do arquivo de reversão. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:139`.

### Demais 30 testes [nao verificado]

| Nº | Teste e origem | Grupo | Alteração e conta | [nao verificado]
|---:|---|---|---|
| 27 | `test_MORDE_os_dias_batidos_sao_ponto_fixo_na_PRIMEIRA_passada` — `app/ponto/tests/test_bateria_lavratura.py:1281` | G1 | Janela12–13 e pausa batida. P=T=240+240=480 |
| 28 | `test_O222_o_furo_ja_sai_cobrado_na_PRIMEIRA_passada` — `app/ponto/tests/test_bateria_lavratura.py:1182` | G1 | Dias completos480, uma releitura do dia23 |
| 29 | `test_DRY_K3_le_a_coluna_vigente_e_nao_grava` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:209` | G1 | Jornada480, classificação vazia, contador1 |
| 30 | `test_K1_cartorio_furo_que_vira_cobrado_na_releitura_nao_conta` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:112` | G1 | Três jornadas completas480, contador0 |
| 31 | `test_P1_segundo_ato_sem_forcar_nao_conta_dia_pulado` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:125` | G1 | Jornadas completas480, contadores1 e 0 |
| 32 | `test_RED1_K2_com_releitura` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:103` | G1 | Controles480, coluna administrativa vazia, protestos0 |
| 33 | `test_RED1_K2_primeira_passada` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:100` | G1 | Controles480, releituras0 |
| 34 | `test_RED1_K3_com_releitura` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:109` | G1 | Jornada480, classificação vazia, protestos1 |
| 35 | `test_RED1_K3_primeira_passada` — `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:106` | G1 | Jornada480, releituras0 |
| 36 | `test_MORDE_o_credito_nao_fabrica_minuto_que_ninguem_bateu` — `app/ponto/tests/test_bateria_lavratura.py:811` | G2 | P540−60=480, realizado0 |
| 37 | `test_MORDE_as_duas_pontas_sao_orfas_e_nada_some` — `app/ponto/tests/test_bateria_lavratura.py:633` | G2 | P480, realizado22:50−03:10=1180 |
| 38 | `test_DISCRIMINA_declarado_zero_a_dobra_tira_o_suprimido_inteiro` — `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:323` | F3 | DNA histórico montado antes da asserção. Declarado0, HE100=540−60=480 |
| 39 | `test_MORDE_a_pontualidade_do_dia_sobrevive_ao_lote_da_frota` — `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:160` | F1 | Período apurado. P480, T420, A60 isolado e em lote |
| 40 | `test_sitio_c_atraso_pelo_dna_congelado` — `app/ponto/tests/test_motor_dna.py:41` | F1 | Células alimentadas. P660, T540, A120 |
| 41 | `test_v3_B_I27f_o_plantao_de_24h_MORDE_a_comparacao_que_nao_e_juiz` — `app/ponto/tests/test_o280_bateria_da_lei.py:4327` | R1 | Alimentação completa e D1. P1440, T1410, A30 |
| 42 | `test_F11r_referencia_o_12x36_ja_passa_a_dobra_pelo_split` — `app/ponto/tests/test_o280_bateria_da_lei.py:1758` | G2 | P=T=360−60=300, HE100300, noturna300 |
| 43 | `test_F2_borda_utc_turno_21_03` — `app/ponto/tests/test_o280_bateria_da_lei.py:1384` | G2 | P=T=300, I0, HE0, noturna legal342,86 |
| 44 | `test_i26_A1_cabeca_longe_conta_a_TOTALIDADE` — `app/ponto/tests/test_o280_bateria_da_lei.py:5698` | F1 | P660−T620=A40 |
| 45 | `test_i26_A4_cauda_antes_do_marco_conta_a_TOTALIDADE` — `app/ponto/tests/test_o280_bateria_da_lei.py:5735` | F1 | P660−T540=SA120 |
| 46 | `test_i26_F1_cabeca_longe_no_noturno` — `app/ponto/tests/test_o280_bateria_da_lei.py:5929` | F1 | P660−T645=A15 |
| 47 | `test_i26_F2_cauda_antes_do_marco_no_noturno` — `app/ponto/tests/test_o280_bateria_da_lei.py:5937` | F1 | P660−T630=SA30 |
| 48 | `test_i26_F3_as_DUAS_pontas_no_noturno_e_o_PAR_que_se_afirma` — `app/ponto/tests/test_o280_bateria_da_lei.py:5945` | F1 | P660−T636=24, A12+SA12 |
| 49 | `test_i26_o_previsto_dos_cadastros_novos_e_o_MEDIDO` — `app/ponto/tests/test_o280_bateria_da_lei.py:5679` | G2 | D12F/N12S=720−60=660, COM7=600−75=525 |
| 50 | `test_v3_B_I28_o_par_da_CAUDA_nao_tem_janela_e_o_dia_paga_HE` — `app/ponto/tests/test_o280_bateria_da_lei.py:5165` | G2 | P660 e P0 na folga. Gabarito financeiro pendente |
| 51 | `test_o_primeiro_bloco_ainda_responde_pelo_marco_de_entrada` — `app/ponto/tests/test_o73_volta_do_intervalo.py:104` | F1 | Células alimentadas. P420, T385, A30 |
| 52 | `test_MORDE_previsto_vem_dos_marcos_nao_do_minutos_jornada` — `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:51` | G2 | 5×660/60=55h |
| 53 | `test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run` — `app/escala/tests/test_contract_juiz_escala.py:246` | C2 | TOMADORES vazio, instrumento reconhece transporte |
| 54 | `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit` — `app/core/tests/test_medida_turno_do_par.py:530` | C1 | 82+12=94 funções |
| 55 | `test_nenhum_emissor_novo_sem_teto` — `app/ponto/tests/test_contract_teto_temporal.py:111` | C3 | Registra teto existente e RED antes/depois do encerramento |
| 56 | `test_d_credito_com_pausa_integral_conserva_he_por_par` — `app/ponto/tests/test_intervalo_he_parcela_f13.py:109` | G3 | Feriado HE100=600+10=610. Dia comum HE50=600−480=120 |

**Total da triagem fornecida:** 35 F, 17 G, 3 C e 1 R. Resultado dos 56 após as alterações [nao verificado].

### B-I28 — pendência D5

A asserção cadastral passa a exigir P660 e P0 na folga. `app/ponto/tests/test_o280_bateria_da_lei.py:5141`.

A conta é:

- Primeiro par, pela janela da HE e duração: 720−60=660.
- Segundo par: 07:43−07:32=11 minutos.
- Pela L-097, os 11 minutos fora do marco geram HE0. `app/docs/LEIS.md:117`.
- A conservação financeira multipar precisa respeitar a main. O gêmeo histórico ainda afirma T735 e HE11. `app/ponto/tests/test_o280_bateria_da_lei.py:5259-5262`.

O valor definitivo de trabalhado desse caso permanece [nao verificado]. Mantive as assertivas financeiras existentes para aplicação do comando **PARE nesse teste**. [nao verificado]

## 4. Classes de `conservar_main`

Para a comparação abaixo, **B** representa a base histórica do cadastro e **D** a duração que a f15 retirou do previsto. A base financeira atual recebe B−D+D=B somente quando a fonte cadastral confirma a retirada. **J** representa o previsto histórico de janela fixa.

A publicação cadastral permanece independente do realizado. `app/escala/utils.py:2394-2399,2498-2499`, `app/ponto/juiz_batida.py:847-883`.

| Classe | Main | f16 | Agora, base financeira | Origem |
|---|---:|---:|---:|---|
| `FAMILIA_FORA_DA_FATIA_2` | B | B−D | B, por D1 | `app/ponto/juiz_batida.py:1011` |
| `DNA_SEM_MODO_DE_INTERVALO` | B | B | B | `app/ponto/juiz_batida.py:1018` |
| `SEM_DESTINATARIO_UNICO_DA_PAUSA` | B | B−D | B | `app/ponto/juiz_batida.py:1036` |
| `EFEITO_RESERVADO_FATIA_1` | B | B−D | B | `app/ponto/juiz_batida.py:373` |
| `L084_COM_PAUSA` | B | B−D | B | `app/ponto/juiz_batida.py:1034` |
| `L084_SEM_MARCOS` | Conforme cadastro | Conforme cadastro | Conforme cadastro | `app/ponto/juiz_batida.py:1040` |
| `PERFIL_DIVERGE_DO_NOMINAL` | B | B−D | B | `app/ponto/juiz_batida.py:937` |
| `ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA` | B | B−D | B | `app/ponto/juiz_batida.py:1032` |
| `CELULAS_SEM_ALIMENTACAO` | B | B−D | B, se comprovado | `app/ponto/juiz_batida.py:1015` |
| `SEM_VINCULO` | Conforme autoridade disponível | Conforme autoridade disponível | Base histórica quando comprovada | `app/ponto/juiz_batida.py:1013` |
| `VINCULO_DA_GEOMETRIA_DIVERGENTE` | B | B−D | B, se comprovado | `app/ponto/juiz_batida.py:1027` |
| `SEM_DIA_JULGADO` | Conforme autoridade disponível | Conforme autoridade disponível | Base do dia pago quando comprovada | `app/ponto/juiz_batida.py:1004` |
| `CONTEXTO_DE_OUTRA_JORNADA` | Conforme autoridade disponível | Conforme autoridade disponível | Base do dia pago quando comprovada | `app/ponto/juiz_batida.py:1006` |
| `CONTEXTO_INTERVALO_INCOMPLETO` | B | B−D | B | `app/ponto/juiz_batida.py:451` |
| `FOLGA_SEM_MARCO` | 0 | 0 | 0 | `app/ponto/juiz_batida.py:1029` |
| `MODO_DURACAO_COM_MARCOS_FIXOS` | J | J | J | `app/ponto/juiz_batida.py:932` |
| `SEM_PAUSA_POSITIVA_DECLARADA` | B | B | B | `app/ponto/juiz_batida.py:935` |
| `SEM_TURNO_UNICO_PARA_EVIDENCIA` | B | B−D | B | `app/ponto/juiz_batida.py:942` |
| `GEOMETRIA_DIVERGE_DO_PAR` | B | B−D | B | `app/ponto/juiz_batida.py:947` |
| `EVIDENCIA_INTERNA_SEM_PAPEL_RESOLVIDO` | B | B−D | B | `app/ponto/juiz_batida.py:954` |
| `DURACAO_MAIOR_QUE_PRESENCA` | B | B−D | B | `app/ponto/juiz_batida.py:334` |
| `PAUSA_SEM_GOZO_APURAVEL` | B | B−D | B | `app/ponto/juiz_batida.py:365` |
| `MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO` | B | B−D | B | `app/ponto/juiz_batida.py:367` |
| `DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA` | B | B−D | B | `app/ponto/juiz_batida.py:379` |
| `JANELA_SEM_PRESENCA` | B | B−D | B | `app/ponto/juiz_batida.py:1064` |
| `NOTURNO_BRUTO_INCONSISTENTE` | B | B−D | B | `app/ponto/juiz_batida.py:1066` |
| `NOTURNO_LIQUIDO_INCONSISTENTE` | B | B−D | B | `app/ponto/juiz_batida.py:409` |
| `DESCONTO_EXCEDE_PRESENCA` | B | B−D | B | `app/ponto/juiz_batida.py:407` |
| `PAUSAS_JULGADAS_SOBREPOSTAS` | B | B−D | B | `app/ponto/juiz_batida.py:401` |
| `LUZ_SEM_BATIDA_UNIVOCA` | J | J | J | `app/ponto/juiz_batida.py:497` |
| `BATIDAS_NAO_EXPLICADAS_PELA_ATA` | J | J | J | `app/ponto/juiz_batida.py:505` |
| `DNA_PAUSA_INCOMPLETA` | J | J | J | `app/ponto/juiz_batida.py:528` |
| `LAMPADA_ACESA_SEM_INSTANTE` | B | B−D | B | `app/ponto/juiz_batida.py:1072` |
| `LAMPADA_SEM_ESTADO_LAVRADO` | J | J | J | `app/ponto/juiz_batida.py:548` |
| `PONTAS_DA_PAUSA_CADASTRADA_INVERTIDAS` | J | J | J | `app/ponto/juiz_batida.py:545` |
| `PONTAS_DA_PAUSA_INVERTIDAS` | J | J | J | `app/ponto/juiz_batida.py:578` |
| `VALIDACAO_INTERVALO_INDISPONIVEL` | J | J | J | `app/ponto/juiz_batida.py:569` |
| `VALIDADA_SEM_PAR_APURAVEL` | J | J | J | `app/ponto/juiz_batida.py:571` |
| `MULTIPLAS_PAUSAS_SEM_IDENTIDADE_GEOMETRICA` | J | J | J | `app/ponto/juiz_batida.py:970` |
| `CREDITO_FATIA_4` | Base histórica da parte fechada | B−D | B após decisão da composição conservada | `app/ponto/juiz_batida.py:1008,1251` |
| `CREDITO_CONFLITO_PAR_PAGO` | B | B−D | B | `app/ponto/juiz_batida.py:1122` |
| `CREDITO_COMPOSICAO_INSEGURA` | B | B−D | B | `app/ponto/juiz_batida.py:1132` |
| `DESTINO_DEFICIT_PAUSA_INTERNA` | B | B−D | B | `app/ponto/juiz_batida.py:1199` |
| `JORNADA_ABERTA_SEM_PAR_FECHADO` | Sem pagamento do par | Sem pagamento do par | Sem pagamento do par | `app/ponto/juiz_batida.py:1133` |

A tabela descreve a base financeira do motor quando a classe chega à decisão financeira publicada. Incidência por classe, comparação executável com a main e valores efetivamente gravados [nao verificado]. [nao verificado]

## 5. Catracas

**C1:** medição estática efetuada pelo próprio `censo`. Registro final igual à composição medida, com 94 funções. As 12 inclusões foram:

```text
escala/servico_jornada.py::_minuto_do_dia
escala/servico_jornada.py::eh_turno_partido
escala/servico_jornada.py::eh_turno_partido_do_tipo
escala/utils.py::_celula_do_dia
escala/utils.py::_esc_vigente_do_dia
escala/utils.py::intervalo_declarado_do_dia
ponto/juiz_batida.py::_base_financeira_main
ponto/juiz_batida.py::_desconto_da_duracao
ponto/juiz_batida.py::_familia_da_pausa_continua
ponto/juiz_batida.py::_marcos_da_duracao_sem_batidas
ponto/juiz_batida.py::_presenca_sem_batida_interna
ponto/juiz_batida.py::duracao_descontada_do_dia
```

`app/core/tests/test_medida_turno_do_par.py:136`, `app/core/medida_turno_do_par.py:335-389`.

**C2:** medição estática final retornou `{'escala/alimentacao.py': 1}`. A contraprova retornou `{'escolha.py': 1}`. O transporte da identidade exclusivamente a `periodos_do_dia` foi reconhecido. `TOMADORES` continua vazio. `app/escala/tests/test_contract_juiz_escala.py:70,126,293`.

**C3:** exemption com o mecanismo nomeado e REDs do cartório antes e depois do fim do turno e com jornada aberta. A remoção de `_turno_encerrado(data)` deve ser exercitada como mutante. `app/ponto/tests/test_contract_teto_temporal.py:27`, `app/ponto/tests/test_intervalo_regressoes_f17.py:175,187`.

## 6. Quem mais lê

| Leitor | Efeito |
|---|---|
| Grade | Consome o desconto cadastral pelo predicado compartilhado. `app/escala/utils.py:1788` |
| Intervalo declarado | Identifica o desconto escalar efetivamente retirado do previsto. `app/escala/utils.py:2394` |
| Previsto do dia | Consome a duração decidida na origem. `app/escala/utils.py:2499` |
| Cartório | Usa a declaração escalar e grava os marcos faltantes. `app/ponto/services/cartorio.py:1701-1713` |
| Motor, pontualidade | Lê a base financeira histórica. `app/ponto

[truncado em 20000 de 24522 caracteres]

## 19/12 11:35 · sessao 581d2236155a · MOTOR-VIRA-FATIA-V2-1912-1135 · verificador · origem=Code

RESUMO: vermelho | proximo: completar o alcance do portao e reconferir o aval | onde: app/docs/CORTES.md:736,746,749-751

## DIVERGÊNCIA

**O portão da competência 12 ainda está incompleto.** O x_1:2 acrescentou os dois pares de 29/11, mas deixou de mencionar 22/11, que integra os dez casos originais do HJ-026. O corte posterior exige os onze pares como casos de origem e PRONTO. (`app/docs/CORTES.md:736,749`)

**Correção pela lei escrita:** CASO-DE-ORIGEM-1812-0825 e MOTOR-1N-ALCANCE-E-DOBRA-1812-1320. O portão deve abranger expressamente os onze pares do HJ-026, incluindo 22/11, os dois pares de 29/11 e os três domingos adicionais da competência 10. As identidades e os minutos ainda desconhecidos ficam para medição. (`app/docs/CORTES.md:746,749-751`)

## 1. As três correções do x_2

| Correção | Conferência |
|---|---|
| Dois pares de 29/11 | Entraram no x_1:2. Confere com `CORTES.md:751`. |
| 1626,6 e 1755,6 | Entraram corretamente no x_1:5. Confere com `RELATO.md:46`. |
| Construção em arquivos livres | Entrou corretamente no x_1:4. Confere com `.claude/skills/raias-e-pouso/SKILL.md:36-40`. |

O x_6 comprova arquivos compartilhados, especialmente `test_medida_turno_do_par.py` e `escala/utils.py`. A relação de arquivos da INTERVALO inclui também o motor. (`x_6_arquivos.txt:6-7,14,37,40`)

## 2. Ponteiros, números e leis

| Ponteiro do aval | Resultado |
|---|---|
| `RELATO.md:3` | Correto. Registra precisamente as três divergências anteriores. |
| `PROMPTS.md:4049` | Correto. É o CAMINHO-DO-20-1912-1020. |
| `espelho.py:1107` | Correto. Carrega a geometria e recorta as células entregues ao motor em 1108-1109 e 1191. |
| `fechamento.py:840` | Correto. Carrega pelo envelope dos cortes 2–28, definido em 819, e entrega ao motor em 987. |
| `teto_na_lista.py:69` | Ponteiro uma linha adiante. A chamada ao histórico está em 68. A linha 69 extrai o dia julgado. |

A divergência de alimentação também existe entre o histórico, que entrega `marcos_por_dia`, e o turno vivo, que monta seus marcos e papéis antes do pareamento. A DIA é a dona adequada da correção pela célula turno/marcos × um juiz por pergunta. (`app/ponto/turnos.py:1958-1959,2280-2312`; `app/core/contratos_estruturais.py:225-231`)

**NOTAS para o contrato sobre o IMPACTO**

- A fonte correta é `app/docs/RELATO.md:46`, lei de 18/12 12:44. Confirma os dois colaboradores, 1626,6 min trabalhados, 1755,6 noturnos e 1728 de dobra. Registra também **180 min de intrajornada**.
- Os **472 min de col988** são 196 + 276 min residuais de HE sem decisão na candidata t10. Registrar esse rótulo pela LEI-AKITA 8. O devido atual está [nao verificado]. (`app/docs/RELATO.md:55`; `CLAUDE.md:29-30`)
- As quatro invariantes e os seis desenhos permanecem válidos. Os desenhos foram colhidos às 10:26 e 10:27. (`app/docs/PROMPTS.md:3700`; `app/docs/RELATO.md:1489,1491`)
- O `!` da DIA permanece limitado aos 14 sítios. Qualquer necessidade de ampliar a escrita no motor exige o rito correspondente. (`app/docs/CORTES.md:772,828`; `CLAUDE.md:189-192`)
- Continua obrigatória a proteção da competência 09 e a aplicação da L-113 às demais, observadas as condições de dinheiro e exportação. (`app/docs/CORTES.md:743`; `app/docs/LEIS.md:160-161`; `app/ponto/services/fechamento.py:39-53`)

O texto integral do aval 1115 está [nao verificado]. As alterações acima foram conferidas pelo x_2 e pelo registro vivo da conferência em `app/docs/RELATO.md:3,1534`.

## 3. Destino dos casos do x_4

O item 4 e o PRONTO do x_1 estabelecem a obrigação geral de conservar cada caso. A lista do DP, isoladamente, é insuficiente para cumprir os portões, REDs e destinos por dono exigidos pelas leis. (`x_1_aval.txt:2,5,7`; `app/docs/CORTES.md:746`; `app/docs/LEIS.md:124,159`)

**NOTAS obrigatórias para o contrato**

| Casos | Destino a explicitar |
|---|---|
| HJ-026 | Onze pares de origem, três domingos adicionais da 10 e DIFF 10–12. `CORTES.md:736,749-751` |
| Col879 | Redecisão dos 747 min e bateria v3. `CORTES.md:795` |
| Col924, col934 e col988 | Preservar os casos de origem da t10, incluindo 786, 658 e 472 min registrados. `RELATO.md:55` |
| 13 pares B, incluindo nove B_vivo | Matriz RED e medição nominal. `RELATO.md:1394`; x_5, seção 7. |
| Complementos E6, Comercial, L-084, NOTURNO D+1 e demais casos estruturais | Matriz da DIA, com resultado pela regra. `BACKLOG.md:2552`; `RELATO.md:1923,1994,11017` |
| Cinco casos R10-11/R29-30/R66 e conjunto de 62 dias em 23 colaboradores | Preservar o inventário estrutural. `BACKLOG.md:2552`; `RELATO.md:6321` |
| F7c e B3 da INTERVALO | Preservar os destinos próprios da INTERVALO. `RELATO.md:1426,1483` |
| Col451, col302 e col992 | Lista do admin, pela L-099. `CORTES.md:736` |
| A9 | Conservar o gabarito da L-133. `LEIS.md:156` |

Identidades faltantes, minutos individuais, sobreposição entre inventários, impacto integral e entrega efetiva ao DP estão [nao verificado]. São notas para completar o contrato e a medida que o próprio aval exige. (`x_1_aval.txt:5,7`; `app/docs/RELATO.md:547-548`)

## 4. Ordem e dependências

**A simples troca na raia deixaria esperas obsoletas.** O registro atual ainda exige os pousos da MOTOR e da INTERVALO para a DIA. (`app/docs/CORTES.md:823`; `app/docs/BACKLOG.md:1928,2023,2922`)

O item 3 do novo aval resolve a ordem material. No registro, a lei DEPENDENCIA-PUXA exige reapontar as dependências reais. (`.claude/skills/fila-e-dossie/SKILL.md:35`)

| Obra | Reaponte |
|---|---|
| INTERVALO | Pouso próprio. `BACKLOG.md:2922` | [nao verificado]
| DIA | Construção em arquivos livres, pouso após INTERVALO. `BACKLOG.md:1928` | [nao verificado]
| ABONO e APP | Retirar a espera pelo comboio extinto e conferir conflitos reais de arquivos. `RELATO.md:1479` |
| EC141 e TOLERANCIA | Preservar as dependências próprias da INTERVALO e demais condições vigentes. `BACKLOG.md:2024,1849` |
| VAO | Preservar a espera pelo 20/20 e a responsabilidade pelo sítio 2691. `BACKLOG.md:2411`; `RELATO.md:3406` |
| COMPETENCIA-PAGA | Dependência direta vigente da MOTOR [nao verificado]. `BACKLOG.md:2545` |

O reaponte é **NOTA de execução do aval**, com atualização do marcador no mesmo commit. (`x_1_aval.txt:4,6,7`; `app/docs/BACKLOG.md:8-9`)

## 5. Verificador n2b

**Sim. São três bloqueios distribuídos pelas mesmas duas classes.**

| Bloqueio do x_5 | Classe da matriz DIA |
|---|---|
| 1. DNA divergente entre alimentadores financeiros | Borda da competência. `espelho.py:1107-1109`; `fechamento.py:819,840-841` |
| 2. Presença, próximo tipo e sequência alterados | Turno vivo. `turnos.py:2258-2312,2454,2538` |
| 3. Descontinuidade artificial no primeiro dia do vínculo | Turno vivo, com contraprova de continuidade do vínculo. `turnos.py:1947-1963,2280-2312` |

Os três cabem como REDs adicionais da DIA. A fila dos comandos de diagnóstico e proteção financeira deve integrar o censo de alimentadores. (`app/ponto/management/commands/aplicar_09_corte_b.py:142`; `app/ponto/management/commands/diff_espelho_alimentacao.py:100-106`)

Incidência real e execução integrada da n2b [nao verificado].

**Conferência exclusivamente por leitura.** Nenhum arquivo alterado. Identidade Git do hash informado [nao verificado], pois a cópia disponibilizada não contém metadados Git.

## 19/12 11:28 · sessao 786dadb770f2 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: corrigir a janela financeira e certificar o turno vivo nos casos recusados pelo aviso | onde: app/ponto/services/fechamento.py:840, app/ponto/turnos.py:1469,1545

## 1. BLOQUEIA — A alimentação financeira ainda diverge pela classe

O RED da borda inicial foi atendido, mas os dois alimentadores continuam com alcances diferentes. O espelho carrega `ini−1..fim+1`. O fechamento carrega o envelope dos cortes 2 a 28, sem acrescentar margem às células. `app/ponto/services/espelho.py:1107,1191`, `app/ponto/services/fechamento.py:819,840–841,987`.

**Contraexemplo A — corte 21, competência 11**

Vínculo contínuo 6x1, cadastro 20:00–05:00, folga domingo, células geradas regularmente, sem ata interveniente. `app/ponto/portas/celula.py:341–346`.

| Batida | Instante |
|---|---|
| E1 | 20/10 04:00 |
| S1 | 20/10 06:00 |
| E2 | 21/10 08:00 |
| S2 | 22/10 05:27 |

O motor procura DNA desde a véspera da primeira batida. Nesse caso, procura 19/10. `app/ponto/motor_calculo_v2.py:520–522,983–984`.

| Julgamento | Espelho | Fechamento |
|---|---|---|
| DNA de 19/10 | Ausente | Presente |
| Dia do primeiro par | 20/10 | 19/10 |
| `_cauda` para E2 | Verdadeira | Falsa |
| Segundo par | Separado | Fechado com aviso |

A atribuição do primeiro par decorre da consulta à véspera. A autorização do segundo depende dessa atribuição. `app/ponto/turnos.py:297–318,1305–1307,1474–1484`.

O intervalo entre S1 e E2 é de 26 horas, portanto supera a herança financeira de seis horas. O segundo período fechado permanece dentro da competência no fechamento. `app/ponto/motor_calculo_v2.py:2665–2716`.

**Contraexemplo B — corte 2, competência 11**

Deslocar o RED 1 para E1 em 01/10 às 20:00, S1 em 02/10 às 01:00, E2 em 02/10 às 08:00 e S2 em 03/10 às 05:27. O corte 2 é aceito pelo cadastro de empresa. `app/colaboradores/views.py:551–554`.

O fechamento começa sua carga de células em 02/10. A célula de 01/10 pode ser recuperada para a geometria especial da troca de vínculo, mas essa recuperação fica no `ChainMap` auxiliar. Com vínculo contínuo, o motor continua recebendo `_cels_lote`, sem o DNA necessário à guarda `_cauda`. O espelho recebe 01/10. `app/ponto/services/fechamento.py:262–275,357–381,819,840–841,987`.

Nos dois contraexemplos, o fechamento pode apurar um período fechado de 1.287 minutos brutos onde a main separava o par pelo teto de 780 minutos. O resultado monetário exato e a incidência na frota estão **[nao verificado]**. `app/ponto/turnos.py:1458–1497,1581–1585`, `app/ponto/motor_calculo_v2.py:3045–3059`.

## 2. BLOQUEIA — Turno vivo muda presença e tipagem sem candidato pendente

O próprio RED 1 fornece o contraexemplo. Cadastro contínuo 20:00–05:00, E1 em 20/10 às 20:00, S1 em 21/10 às 01:00, E2 às 08:00 e S2 em 22/10 às 05:27. Consultar o turno vivo em 22/10 às 06:30. `app/ponto/tests/test_teto_vira_aviso.py:786–814`.

A main fechava E2–S2 pelo envelope de 26 horas no vivo. A n2b aplica o teto de 780 minutos, reconhece `_cauda` e separa o par. Nenhum pendente de fecho com aviso é criado. O O68b recusa recuperar os 1.287 minutos pelo teto ordinário de 840 minutos. `x_2_diff_obra.patch` (hunk do fecho E→S), `app/ponto/turnos.py:1074–1086,1458–1497,2420–2424`.

| Resposta às 06:30 | Main | n2b |
|---|---|---|
| Segundo turno | Fechado | Aberto |
| Presença | Falsa | Verdadeira |
| Próximo tipo | E | S |
| Próxima sequência | 1 | 2 |

A aberta da n2b expira somente às 09:00. `app/ponto/turnos.py:2067–2102,2564–2574,2675–2679`.

A regressão chega à triagem, ao painel e à tipagem efetivamente consumida pelos dois kernels. `app/ponto/services/triagem_batida.py:196–202`, `app/core/services/painel_op.py:80–83`, `app/api/views.py:560–584,660–675`, `app/api/views_core.py:543–567,648–662`.

A separação do argumento resolveu a entrada isolada do bloqueio anterior. A propriedade geral de invariância continua falsa. `app/ponto/tests/test_teto_vira_aviso.py:836–893`. Execução integrada **[nao verificado]**.

## 3. BLOQUEIA — A guarda do O68b pode fabricar uma descontinuidade

**Contraexemplo:** primeiro dia D de um vínculo 12x36, cadastro 21:30–05:42, sem vínculo na véspera, célula de trabalho em D, E às 00:00 e S às 13:00 de D. Vão de 780 minutos e teto de 732. O produtor admite vínculo iniciado em D e célula com esses marcos. `app/escala/alimentacao.py:263–282`, `app/ponto/management/commands/gerar_celulas.py:73–112`.

- **Histórico:** o DNA de D existe e o da véspera está ausente. As duas peças pertencem a D. O vínculo contínuo durante o dia permite fechar com aviso. `app/ponto/turnos.py:1305–1307,1568–1585,2037–2063`.
- **Vivo:** os marcos fixos atribuem a entrada aberta a D−1. Para o fecho proposto, a saída das 13:00 ultrapassa o envelope da véspera e determina D. `app/ponto/turnos.py:309–318,1310,1472–1489`.
- O O68b teria recuperado os 780 minutos, pois cabem em 840. A guarda nova impede a recuperação. Depois, a certificação exige dono também em D−1 e recusa a materialização. `app/ponto/turnos.py:1071–1086,1545–1550,1568–1585`.

A main fechava o par no vivo em D. A n2b conserva uma aberta e uma órfã, embora ambas as marcas tenham ocorrido dentro do mesmo vínculo. `x_2_diff_obra.patch` (hunk do fecho E→S), `app/ponto/turnos.py:297–318,1488–1497`.

Resultado de presença nesse exemplo após a expiração e execução integrada **[nao verificado]**.

## 4. FILA — Comandos ainda alimentam o motor pelo recorte

O contraexemplo do RED 1 também alcança `_tem_saida_real_em_turno_aberto`, que busca batidas com margem e células em `[ini,fim]`. A guarda pode receber um par fechado quando o fechamento o considera aberto. O comando usa essa resposta para proteger reduções de horas totais. `app/ponto/management/commands/aplicar_09_corte_b.py:129–153,274–288`.

O comando de diagnóstico `diff_espelho_alimentacao` também mantém a alimentação recortada e uma janela própria de batidas. `app/ponto/management/commands/diff_espelho_alimentacao.py:54–59,88–110`.

Execução contemporânea desses comandos e efeito concreto sobre gravação **[nao verificado]**.

## 5. Demais alimentadores e efeitos da carga

| Caminho | Verificação |
|---|---|
| Cartão/PDF | Delega ao espelho corrigido. `app/relatorios/pdf_espelho.py:240–243,314–323` |
| Testemunha da exportação | Usa `autoridade_do_periodo`, inclusive com ampliação própria de `fim`. `app/folha/porta_export.py:71–77` |
| Fatias | Recebem a alimentação dos respectivos chamadores. A troca de vínculo consulta uma geometria auxiliar. `app/ponto/services/fechamento.py:357–418` |
| Motor das órfãs | Continua recebendo `_cels_lote`. `app/ponto/services/fechamento.py:1063–1068` |
| Banco comercial | A folga editada na véspera passa a integrar o denominador semanal do espelho. `app/ponto/motor_calculo_v2.py:3727–3749` |

A alimentação ampliada também alcança as atas vizinhas. O mapa de papéis reúne as luzes de todas as células recebidas antes de classificar as marcas internas. Portanto, existe um caminho de influência sobre dias interiores além do teto e do banco semanal. Contraprova concreta envolvendo ata acesa, troca de vínculo, folga ou feriado **[nao verificado]**. `app/ponto/services/fechamento.py:399–409`, `app/ponto/turnos.py:1733–1760,1847–1864`.

Na volta n2b, a alteração direta da alimentação financeira está no espelho. O fechamento continua recebendo o mapa anterior. Contra a main, os contraexemplos do bloqueio 1 atingem o resultado que alimenta a gravação de horas trabalhadas. `x_1_diff_volta.patch` (hunk `espelho.py:1188`), `app/ponto/services/fechamento.py:987,1247–1251,1383–1397`.

## 6. REDs, mutantes e asserções

**Os três REDs novos usam insumos compatíveis com os produtores.**

- **RED 1:** DNA de geradora completo e batidas alternadas. `app/ponto/tests/test_teto_vira_aviso.py:602–629,795–803`.
- **RED 2:** folga e trabalho consecutivos, com âncora 12x36 ajustada e registro efetivo pelas duas APIs. `app/ponto/tests/test_teto_vira_aviso.py:853–891`.
- **RED 3:** edição real pela porta de célula, conferência da folga persistida e saldo esperado de −203,20 h. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:723–769`.

O ajuste de V3 passa a exigir o DNA completo com pausa. As demais asserções anteriores da volta conservam seus resultados esperados, com a troca da chave de alimentação conferida. `app/ponto/tests/test_teto_vira_aviso.py:717–783`.

O placar informa 85 testes verdes no controle e falha nos 12 mutantes. `x_7_placar.txt:1–14`. [nao verificado]

| Mutante | Conferência da mordida registrada |
|---|---|
| M1/M2 | Compatível com a recusa financeira de D+2. `x_7_placar.txt:3–4` |
| M3/M4 | Compatível com os limites por instante e os fechos legítimos. `x_7_placar.txt:5–6` |
| M5 | Compatível com a preservação dos fechos ordinários. `x_7_placar.txt:7` |
| M6/M8 | Falham em V2–V5. Asserção discriminante **[nao verificado]**. `x_7_placar.txt:8,10` |
| M7 | Falhas de continuidade e um erro. Causa exata **[nao verificado]**. `x_7_placar.txt:9` |
| M9 | Falha no teste de continuidade com mapa vazio e no lote. `x_7_placar.txt:11` | [nao verificado]
| M10 | Mordida nos dois REDs financeiros esperados. `x_7_placar.txt:12` |
| M11 | Duas falhas no RED de tipagem e cinco erros em V2–V5. O teste também exige a presença da chave renomeada. `x_7_placar.txt:13`, `app/ponto/tests/test_teto_vira_aviso.py:718,748,763,781,892–893` |
| M12 | Falhas compatíveis com a guarda de continuidade. Diff do mutante e causa do erro **[nao verificado]**. `x_7_placar.txt:14` |

Certificação de que todos morreram pelo motivo correto, tracebacks e identidade da árvore executada **[nao verificado]**.

## 7. Consultas e exportadas

O lote vivo possui uma lacuna de custo ligada ao bloqueio 3. Consultar aquele mesmo exemplo em D+2 coloca D no primeiro dia da janela viva. A atribuição artificial a D−1 dispara `carregar_bordas`, que pode consultar células e vínculos separadamente para cada colaborador candidato. O teste de custo constante cobre candidatos recentes. `app/ponto/turnos.py:2305–2313,1570–1577,1838–1843`, `app/escala/utils.py:111–141`, `app/escala/alimentacao.py:346–371`, `app/ponto/tests/test_colabs_em_turno_stored.py:63–97`.

A troca do mapa no espelho reaproveita a consulta existente. Contagem completa de consultas da n2b **[nao verificado]**. `app/ponto/services/espelho.py:1107,1191`.

A sonda registra zero exposição TXT, 13 pares B em oito colaboradores e nove pares B_vivo em cinco colaboradores. A árvore indicada é n1v. `x_6_alcance.txt:2–4,39–50`.

O DIFF financeiro da n2b contra a main, minuto por minuto nas competências exportadas, permanece **[nao verificado]**.

Verificação exclusivamente estática, em leitura. Identidade Git da cópia **[nao verificado]**. Nenhum arquivo foi criado, editado ou apagado.

## 19/12 11:26 · sessao ffa6ef486347 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes, Ruff e suite [nao verificado] | onde: app/ponto/services/justificativa.py:139

## 1. Cura c20

- `origem_divergente` exige uma origem viva pertencente a `COBRANCAS_DO_TURNO` e diferente da cobrança eleita. (`app/ponto/services/justificativa.py:139`)
- O reenvio conserva o envelope como origem da mesma J, atualiza a resposta e vincula a cobrança pelo escritor existente. (`app/ponto/services/justificativa.py:153–181`)
- Na aprovação, `encerrar_chamado_de_origem` alcança também as cobranças vivas do mesmo colaborador e dia que apontam para aquela J, quando sua origem é o envelope. Ambos passam por `retratar`. (`app/ponto/services/justificativa.py:222–229`)

## 2. Aprovação e rejeição

A extensão do encerramento é necessária para D3.

| Porta | Caminho de encerramento |
|---|---|
| Aprovação individual | Grava a aprovação e chama `encerrar_chamado_de_origem` no mesmo atomic. (`app/ponto/services/justificativa.py:393–405`) |
| Aprovação em lote | Chama a mesma função após a decisão e eventual geração da saída. (`app/ponto/views.py:1776–1826`) |
| Materialização de saída | Encerra pela cascata existente e chama a mesma função para alcançar a origem. (`app/ponto/services/justificativa.py:740–752`) |
| Rejeição | Grava a rejeição e cria o chamado de comunicação ao colaborador. (`app/ponto/services/justificativa.py:504–520`, `:612–645`) |

O save da J acorda o cartório, que retorna imediatamente quando inexiste célula. Por isso, depender desse caminho para encerrar a cobrança pode deixar vivo um `turno_aberto` sem célula. (`app/ponto/signals.py:198`, `app/ponto/services/cartorio.py:2427–2429`)

A unidade `retratar` aplica as retenções existentes, decide pela porta `reconciliar` e executa a resolução das perguntas. A justificativa apontada e aprovada regulariza a premissa da cobrança. (`app/chamados/reconciliador.py:442–469`, `:562–608`, `:647–677`, `app/chamados/models.py:1353–1367`)

O estado é lido sob a trava do colaborador. Na aprovação, a trava abrange os chamados vivos antes da trava da J. (`app/chamados/models.py:3239–3260`, `app/ponto/services/justificativa.py:72`, `:278–329`)

## 3. Caso × main × c19 × c20

Comparação por leitura das respectivas versões. Resultados de execução [nao verificado].

| Caso | Main 5140f952b | c19 | c20 |
|---|---|---|---|
| App envia antes da cobrança e reenvia depois | Aceita e aponta para J existente. `api/views.py:1978–1992` | Recusa por origem divergente. `justificativa.py:137–141` | Aceita e liga à mesma J. `justificativa.py:139–181` |
| Web por entrada, mesma sequência | Origem inicial nula. Reenvio preenche com a cobrança. `ponto/views.py:1690–1727` | Envelope impede reenvio. `justificativa.py:137–141` | Aceita, conserva envelope e liga cobrança. `justificativa.py:139–181` |
| Web por dia, mesma sequência | Primeiro envio sem cobrança é recusado. `ponto/views.py:1664` | Primeiro envio aceito. Reenvio recusado. `justificativa.py:106–141` | Ambos aceitos. `justificativa.py:106–181` |
| Duas cobranças reais, origem viva perdedora | App e web por dia podem recusar por ambiguidade. Web por entrada elege por PK. `justificativa.py:16–35` | Recusa por origem divergente. `justificativa.py:137–141` | Recusa preservada. `justificativa.py:139–144` |
| Reenvio repetido | App reutiliza J. `api/views.py:1978–1992` | Bloqueado no caso do envelope vivo. `justificativa.py:137–141` | Mesma J, mesmo envelope, mesma cobrança vinculada. `justificativa.py:153–184` |
| DP aprova após web por entrada | Cobrança de origem encerrada pela retratação. `justificativa.py:37–70` | Reenvio bloqueado. | Cobrança e envelope passam pela retratação. `justificativa.py:222–229` |
| DP aprova com envelope de origem e cobrança apontada, sem célula ou nova batida | Fecha diretamente o envelope. A cobrança pode continuar viva. `justificativa.py:37–70` | Mesmo limite no encerramento, se montado o vínculo. `justificativa.py:186–218` | Alcança os dois chamados. `justificativa.py:222–229` |
| DP rejeita | J rejeitada e chamado de rejeição criado. `justificativa.py:451–478` | Mesmo caminho de decisão. `justificativa.py:600–631` | Mesmo caminho de decisão. `justificativa.py:612–645` |

Os encerramentos seguem sujeitos às retenções da unidade existente. (`app/chamados/reconciliador.py:442–469`)

## 4. Testes e RED esperado [nao verificado]

Acrescentei dois métodos, com relógio fixado pelo `setUp` existente. (`app/ponto/tests/test_envio_justificativa_unico.py:36–39`)

| Teste | Cobertura | RED esperado contra c19 | [nao verificado]
|---|---|---|
| `test_R14_envelope_vivo_aceita_cobranca_nascente_e_origem_cobranca_viva_recusa` | Três portas, dois módulos, reenvio repetido, identidade da J e do envelope, ponteiro da cobrança e controle de duas cobranças reais. | Falha na asserção de sucesso do reenvio, linha 517. |
| `test_R14_dp_decide_envelope_e_cobranca_pela_porta_de_producao` | Aprovação integrada, aprovação isolada do reenvio e rejeição pela porta HTTP do DP. | No cenário isolado sem célula, falha na asserção de cobrança resolvida, linha 579. |

Arquivo dos testes `app/ponto/tests/test_envio_justificativa_unico.py:477–588`.

O cenário isolado monta o vínculo com `apontar_justificativa`, permitindo ao Code medir diretamente o defeito de encerramento da c19. Os nascimentos das cobranças são montados por fixtures. (`app/ponto/tests/test_envio_justificativa_unico.py:544–560`)

RED e execução dos testes [nao verificado]. [nao verificado]

## 5. Mutantes de produto

Os cinco diffs tiveram aplicabilidade conferida com `git apply --check` sobre a entrega. A morte por asserção indicada abaixo é esperada por leitura [nao verificado].

### M1 — Envelope volta a ser disputa

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -139,5 +139,6 @@
                 if (j.chamado_origem_id not in (None, chamado_turno.pk)
                         and ChamadoColaborador.objects.filter(
-                            pk=j.chamado_origem_id, modulo_origem__in=COBRANCAS_DO_TURNO, status_local__in=VIVOS,
+                            pk=j.chamado_origem_id, modulo_origem__in=(*COBRANCAS_DO_TURNO, 'justificativa_colab'),
+                            status_local__in=VIVOS,
                         ).exists()):
                     transaction.set_rollback(True)
```

Morte esperada na asserção de sucesso do reenvio. (`app/ponto/tests/test_envio_justificativa_unico.py:517`)

### M2 — Cobrança viva deixa de ser disputa

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -139,5 +139,5 @@
                 if (j.chamado_origem_id not in (None, chamado_turno.pk)
                         and ChamadoColaborador.objects.filter(
-                            pk=j.chamado_origem_id, modulo_origem__in=COBRANCAS_DO_TURNO, status_local__in=VIVOS,
+                            pk=j.chamado_origem_id, modulo_origem__in=COBRANCAS_DO_TURNO, status_local__in=(),
                         ).exists()):
                     transaction.set_rollback(True)
```

Morte esperada na asserção de recusa do controle novo e em `test_R8_E4`. (`app/ponto/tests/test_envio_justificativa_unico.py:510–512`, `:334–348`)

### M3 — Cobrança nascente deixa de apontar para a J

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -176,5 +176,7 @@
                     chamado_origem=chamado_turno,
                 )
-            if chamado_turno.justificativa_relacionada_id != j.pk:
+            if (chamado_turno.justificativa_relacionada_id != j.pk
+                    and (j.chamado_origem_id == chamado_turno.pk
+                         or chamado_turno.modulo_origem not in COBRANCAS_DO_TURNO)):
                 if not _vinc.apontar_justificativa(chamado_turno, j):
                     chamado_turno.refresh_from_db(fields=['justificativa_relacionada'])
```

Morte esperada na igualdade entre o ponteiro da cobrança e a PK da J. (`app/ponto/tests/test_envio_justificativa_unico.py:526`)

### M4 — Aprovação deixa a cobrança viva

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -221,10 +221,4 @@
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
     fechou = ch.status_local in VIVOS and retratar(ch, conteudo=conteudo)
-    if ch.modulo_origem == 'justificativa_colab':
-        # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
-        for dia, cobranca in _cobrancas_com_dia(j.colaborador):
-            if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
-                if retratar(cobranca, conteudo=conteudo):
-                    fechou = True
     return fechou
 
```

Morte esperada na asserção `('resolvido', 'sistema')` da cobrança, no cenário de aprovação isolada sem célula. (`app/ponto/tests/test_envio_justificativa_unico.py:579`)

### M5 — Aprovação deixa o envelope vivo

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -220,5 +220,5 @@
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
-    fechou = ch.status_local in VIVOS and retratar(ch, conteudo=conteudo)
+    fechou = ch.status_local in VIVOS and ch.modulo_origem != 'justificativa_colab' and retratar(ch, conteudo=conteudo)
     if ch.modulo_origem == 'justificativa_colab':
         # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
```

Morte esperada na asserção `('resolvido', 'sistema')` do envelope. (`app/ponto/tests/test_envio_justificativa_unico.py:580`)

## 6. Entrega e verificação

- HEAD conferido em `6e89789b916bb37043a59f68ff7251db37906c78`. Diff restrito aos dois arquivos autorizados.
- Sintaxe Python e `git diff --check` aprovados para os dois arquivos.
- Os 42 métodos existentes do arquivo de testes foram comparados integralmente por AST, incluindo `test_R8_E4` e os dois `test_R13`. (`app/ponto/tests/test_envio_justificativa_unico.py:334–476`)
- Ruff indisponível no host, com retorno 127. Resultado do Ruff, RED, mutantes e suite [nao verificado]. [nao verificado]
- Nenhum Django executado, commit realizado ou bytecode gerado. [nao verificado]

**LEI-AKITA**

- Origem = `app/ponto/services/justificativa.py:47`
- Testemunha = `app/chamados/catalogo/modulos.py:83` e `app/chamados/catalogo/motor.py:24`
- RED = `app/ponto/tests/test_envio_justificativa_unico.py:477–588`
- Quem mais lê = censo fechado do brief, incluindo `app/ponto/services/justificativa.py:450`, `app/chamados/reconciliador.py:442`, `app/api/views.py:1938` e `app/ponto/views.py:1639`.
- Juízes novos = 0. Escritores existentes reutilizados em `app/ponto/services/justificativa.py:179` e `:222–229`.

A certificação fica pendente do Code e do opus verificador.

## 19/12 11:25 · sessao b61231cb93bc · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: registrar os destinos e fechar as lacunas nominais na sombra antes do export 12 | onde: app/docs/BACKLOG.md:2552

O encerramento sem pouso está autorizado pelo aval MOTOR-VIRA-FATIA-DA-DIA-1912-1115. A DIA assume os casos de origem, a entrada única do juiz e os REDs dos verificadores. A enumeração disponível ainda tem lacunas nominais e financeiras. `x_2_aval.txt:1-8`, `app/docs/BACKLOG.md:1928,2552`.

## 1. Inventário nominal e destino

Competências de 2026 pelo corte 21, conforme `app/ponto/janelas.py:22-34`.

As seguintes abreviações valem para toda a tabela.

| Abreviação | Significado e fundamento |
|---|---|
| Portão | Portão da DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/CORTES.md:746`, `app/docs/BACKLOG.md:1928`, `x_2_aval.txt:2` |
| RED | RED da matriz da DIA. `app/docs/BACKLOG.md:1928`, `x_2_aval.txt:2` |
| DP | Inclusão ou conferência na lista antes do export 12. Entrega efetiva [nao verificado]. `x_2_aval.txt:5` |
| Fechar com aviso | Pela classe que cruza a meia-noite, conservar o limite de 26 h, encaminhar o excesso para conferência e pagar a dobra devida pelo ciclo. `app/docs/CORTES.md:739,749-751` |
| NV | [nao verificado] |

A última coluna contém a pergunta de sombra de cada linha. As funções correspondentes estão identificadas na seção 3.

| Colab | Dia | Comp. | Resultado pela regra e minutos comprovados | Origem | Destino | Pergunta na sombra |
|---:|---|---:|---|---|---|---|
| 129 | 11/10 | 10 | Fechar com aviso. Parcela individual NV. `RELATO.md:43` | Aval alcance | Portão + DP | H — quanto recupera? |
| 155 | 04/10 | 10 | Fechar com aviso. Parcela individual NV. `RELATO.md:43` | Aval alcance | Portão + DP | H — quanto recupera? |
| 155 | 18/10 | 10 | Fechar com aviso. Parcela individual NV. `RELATO.md:43` | Aval alcance | Portão + DP | H — quanto recupera? |
| 129 | 25/10 | 11 | Fechar com aviso se vínculo e cauda permitirem. Vão de referência 780, teto 732. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-71`, `x_3_relato_motor.txt:1100,1105` | HJ-026 | Portão + DP | H — qual o valor financeiro e a continuidade real? |
| NV | 01/11 | 11 | Fechar com aviso. Identidade e minutos NV. `CORTES.md:736` | HJ-026 | Portão + DP | H — qual colaborador e quais minutos? |
| 129 | 08/11 | 11 | Fechar com aviso, dobra 432. `x_3_relato_motor.txt:43,422,2148` | HJ-026 | Portão + DP | H — demais rubricas e diferença individual? |
| 129 | 15/11 | 11 | Fechar com aviso, dobra 432. `x_3_relato_motor.txt:43,422` | HJ-026 | Portão + DP | H — demais rubricas? |
| 155 | 15/11 | 11 | Fechar com aviso, dobra 432. `x_3_relato_motor.txt:43,422` | HJ-026 | Portão + DP | H — demais rubricas? |
| NV | 22/11 | 12 | Fechar com aviso. Identidade e minutos NV. `CORTES.md:736` | HJ-026 | Portão + DP | H — qual colaborador e quais minutos? |
| NV | 29/11 | 12 | Fechar com aviso. Minutos NV. `RELATO.md:43,11140` | HJ-026, primeiro par | Portão + DP | H — identificar o par e medir suas rubricas. |
| NV | 29/11 | 12 | Fechar com aviso. Minutos NV. `RELATO.md:43,11140` | HJ-026, segundo par | Portão + DP | H — identificar o outro par e medir suas rubricas. |
| NV | NV | 11 ou 12 | Fechar com aviso. Dia e minutos NV. `CORTES.md:736` | HJ-026, nono par | Portão + DP | H — recuperar a chave nominal faltante. |
| NV | NV | 11 ou 12 | Fechar com aviso. Dia e minutos NV. `CORTES.md:736` | HJ-026, décimo par | Portão + DP | H — recuperar a outra chave nominal faltante. |
| 129 | 02/11 | 11 | Fechar com aviso, dobra 432. `RELATO.md:43,10233` | 11º par HJ-026 | Portão + DP | H — demais rubricas? |
| 879 | 16/10 | 10 | HE devida zero, 747 a redecidir. Main medida com 480 trabalhados e HE zero. `CORTES.md:795`, `x_3_relato_motor.txt:811` | Aval, t10 | Portão + DP já determinado + O280, `BACKLOG.md:1766` | F — conferir dia remunerado e redecisão dos 747. |
| 988 | 16/10 | 10 | HE sem decisão deve ficar pendente. t10: 445 → 196. `RELATO.md:52` | Aval, t10 | Portão + DP | F — quanto deve ficar pendente hoje? |
| 988 | 29/10 | 11 | Mesma regra. t10: 741 → 276. `RELATO.md:52` | Aval, t10 | Portão + DP | F — quanto deve ficar pendente hoje? |
| 924 | 21/09 | 10 | HE sem decisão deve ficar pendente. t10: 786 → 0. `RELATO.md:52` | t10 | Portão + DP | F — reproduzir o RAMO2(b) e medir devido. |
| 934 | 16/10 | 10 | HE sem decisão deve ficar pendente. t10: 658 → 0. `RELATO.md:52,67` | t10 | Portão + DP | F — conferir a atribuição da saída e o devido. |
| NV | NV | NV | Preservar tipagem do turno vivo. Minutos NV. `x_4_verif_n1y.md`, §3.5; `RELATO.md:1386` | B_vivo 1/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 2/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 3/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 4/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 5/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 6/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 7/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 8/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B_vivo 9/9 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Conservar regra diurna. Minutos NV. `RELATO.md:1386`, anexo x_4 §3.5 | B 10/13 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B 11/13 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B 12/13 | RED + DP | V — identificar e medir. |
| NV | NV | NV | Idem | B 13/13 | RED + DP | V — identificar e medir. |
| 81 | NV | NV | Descontar pausa gozada. Minutos NV. `RELATO.md:1475` | F7c | DP, dona INTERVALO-PRE-ASSINALADO-CONTRATO, `BACKLOG.md:2922` | I — dia e diferença? |
| 788 | NV | NV | Idem | F7c | DP, INTERVALO | I — dia e diferença? |
| 936 | NV | NV | Idem | F7c | DP, INTERVALO | I — dia e diferença? |
| 369 | NV | NV | Idem | F7c | DP, INTERVALO | I — dia e diferença? |
| NV | NV | NV | Quinto dia da F7c, identidade e minutos NV. `RELATO.md:1475` | F7c | DP, INTERVALO | I — a qual dos quatro pertence? |
| NV | NV | NV | Comercial deve conservar a mesma regra de pareamento. Minutos NV. `x_3_relato_motor.txt:10531,10536` | B3 Comercial t3 | RED | H — incidência nominal e financeira? |
| NV | NV | 11 | Corrigir regressão da INTERVALO. 7 colaboradores, 15,3 min conjuntos. `RELATO.md:1418,1430` | B3 INTERVALO | INTERVALO-PRE-ASSINALADO-CONTRATO, f15, `BACKLOG.md:2922` | I — identificar dias e parcelas. |
| NV | NV | 12 | Mesma regressão. 1 colaborador, 0,1 min. `RELATO.md:1418,1430` | B3 INTERVALO | INTERVALO-PRE-ASSINALADO-CONTRATO, f15 | I — identificar dia e colaborador. |
| 174 | 26/10 | 11 | Mesmo julgamento em fatia diária e cron. Minutos NV. `BACKLOG.md:2552` | Complemento | RED + DP | J — qual divergência nominal? |
| 865 | 08/11 | 11 | Idem. `BACKLOG.md:2552` | Complemento | RED + DP | J — qual divergência nominal? |
| 865 | 12/10 | 10 | HE noturna pelo mesmo juiz. Minutos NV. `BACKLOG.md:2552` | Complemento | Portão + DP | F — qual valor devido para certificar com DP? |
| 174 | 14/11 | 11 | Pausa 60; coerência juiz × motor com o mesmo cadastro. Due financeiro NV. `BACKLOG.md:2552` | Complemento | RED + DP; cadastro via admin | J — qual dia e valor julgados pelas portas? |
| 200 | 29/10 | 11 | Espelho e E6 devem responder pelos mesmos turnos. Minutos individuais NV. `BACKLOG.md:2552` | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 200 | 02/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 218 | 14/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 296 | 02/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 382 | 10/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 516 | 23/10 | 11 | Julgar cauda no dia devido. Cerca de 4 h na medida D+1. `BACKLOG.md:2552`, `RELATO.md:10987` | Complemento E6 e NOTURNO | Portão + DP | J — quanto vale exatamente a cauda? |
| 727 | 10/11 | 11 | Espelho e E6 coerentes. Minutos NV. `BACKLOG.md:2552` | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 727 | 11/11 | 11 | Julgar cauda no dia devido. Cerca de 4 h. `RELATO.md:10987` | Complemento NOTURNO | Portão + DP | J — quanto vale exatamente a cauda? |
| 110 | 12/11 | 11 | Espelho e E6 coerentes. Minutos NV. `BACKLOG.md:2552` | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 113 | 30/10 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 113 | 01/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 37 | 14/11 | 11 | Idem | Complemento E6 | RED + DP | J — qual origem dos minutos positivos? |
| 841 | 16/11 | 11 | Dia do turno e dono coerentes. Minutos NV. `BACKLOG.md:2552` | Complemento | RED + DP | J — qual dia e dono devidos? |
| 218 | 21/11 | 12 | E6 e espelho coerentes quanto à véspera. Minutos NV. `x_3_relato_motor.txt:1902` | REMEDE-R1 | RED + DP | J — qual chave e minutos? |
| 218 | 30/11 | 12 | Idem | REMEDE-R1 | RED + DP | J — qual chave e minutos? |
| 272 | 03/12 | 12 | Idem | REMEDE-R1 | RED + DP | J — qual chave e minutos? |
| 601 | 22/11 | 12 | Idem | REMEDE-R1 | RED + DP | J — qual chave e minutos? |
| 857 | 28/11 | 12 | Idem | REMEDE-R1 | RED + DP | J — qual chave e minutos? |
| 334 | NV | NV | Divergência estrutural. Minutos NV. `x_3_relato_motor.txt:1973` | ORACULO | RED + DP | J — recuperar caso nominal completo. |
| 922 | NV | NV | Idem | ORACULO | RED + DP | J — recuperar caso nominal completo. |
| 935 | NV | NV | Idem | ORACULO | RED + DP | J — recuperar caso nominal completo. |
| 868 | 16/11 | 11 | Descontar pausa gozada. Pausa 56min36s, diferença +1,0781 h na rubrica 25. `x_3_relato_motor.txt:2583` | Contraprova | RED + DP; reconferir INTERVALO | I — quanto devido e qual sítio causa a diferença? |
| 788 | 30/09 | 10 | Julgar alcance pela classe. Minutos MOTOR NV. `RELATO.md:11097` | Censo alcance | RED + DP | H — entra na classe autorizada? |
| 788 | 02/10 | 10 | Idem | Censo alcance | RED + DP | H — entra na classe autorizada? |
| 911 | 06/10 | 10 | Distinguir volta de intervalo de jornada L-084. Minutos NV. `BACKLOG.md:953,2552` | Complemento volta | RED + DP | J — qual papel e valor do par? |
| 882 | NV | NV | Turno aberto não presume jornada completa. Minutos NV. `BACKLOG.md:2552` | Complemento turno aberto | RED + DP | V — recuperar caso nominal completo. |
| 922 | 29/10 | 11 | Regra = oráculo = DiaPago, 402,1 min. `RELATO.md:12234` | DIA-DO-PAR | RED de controle DIA | J — conservar o gabarito. |
| 1010 | 04/11 | 11 | Trilha de retratação não sustenta continuidade. Minutos individuais NV. `RELATO.md:12234` | DIA-DO-PAR | DP nominal + RED | J — parcela deste dia? |
| 1010 | 05/11 | 11 | Idem | DIA-DO-PAR | DP nominal + RED | J — parcela deste dia? |
| 451 | 23/10 | 11 | Conferir cadastro/batida. Minutos NV. `CORTES.md:736`, `RELATO.md:10234` | Censo HJ-026 | Lista do admin, L-099 | H — confirmar dono. |
| 451 | NV | NV | Segundo candidato do censo, dia e minutos NV. `RELATO.md:11097` | Censo alcance | Conferência de dono + RED se estrutural | H — identificar dia e motivo da exclusão. |
| 302 | 06/12 | 12 | Conferir entrada sem saída e marcas seguintes. Minutos NV. `RELATO.md:10234` | Censo HJ-026 | Lista do admin, L-099 | J — confirmar dono. |
| 992 | 01/12 | 12 | Conferir cadastro do par 22:55–07:00. Minutos NV. `RELATO.md:10234` | Censo HJ-026 | Lista do admin, L-099 | J — confirmar dono. |

Os caminhos abreviados `BACKLOG.md`, `CORTES.md` e `RELATO.md` da tabela correspondem aos arquivos em `app/docs/`.

### Fechamento das contagens

- **HJ-026:** dez pares, cinco por colaborador, mais 129 em 02/11. Os 2.404 minutos de antecipação são coletivos. O registro antigo de 155 enumera cinco domingos no intervalo 18/10–15/11, com vãos de 781–783 min. A correspondência nominal completa com a sonda de 17/12 permanece [nao verificado]. `app/docs/BACKLOG.md:757`, `app/docs/CORTES.md:736`, `app/docs/RELATO.md:95,10233`.
- **29/11:** dois pares efetivamente previstos no DIFF da competência 12. A distribuição individual entre 129 e 155 e os minutos permanecem [nao verificado]. `app/docs/RELATO.md:43,11140`.
- **Pares B:** 13 pares em oito colaboradores, dos quais nove B_vivo em cinco. A divisão por competência registra 5, 2 e 2 colaboradores, respectivamente. Zero exposição TXT na sonda n1v. A numeração da tabela conserva a quantidade, com as chaves nominais pendentes. `app/docs/RELATO.md:1386`, anexo `x_4_verif_n1y.md`, §3.5.
- **F7c:** cinco dias em quatro colaboradores, competências 10–12, zero em competência entregue. A decisão de encaminhamento ao DP está expressamente escrita no RELATO. `app/docs/RELATO.md:1475`.
- **B3 INTERVALO:** zero na competência 10. Os números da 11 e da 12 representam medidas coletivas da regressão, com quantidade de dias [nao verificado]. `app/docs/RELATO.md:1418,1430`.

Ainda devem ser conservados no portão da DIA os cinco casos R10-11/R29-30/R66 e o conjunto de 62 dias em 23 colaboradores, com soma registrada de 18.032 min. A sobreposição com as linhas nominais acima está [nao verificado]. `app/docs/BACKLOG.md:2552`, `x_3_relato_motor.txt:6300`.

### Impacto correto do aval

| Competência | Impacto comprovado | Fonte |
|---|---|---|
| 10 | +1.626,6 min trabalhados | `app/docs/RELATO.md:43` |
| 10 | +1.755,6 min noturnos | `app/docs/RELATO.md:43` |
| 10 | +180 min de intrajornada | `app/docs/RELATO.md:43` |
| 11 | +1.728 min de dobra, quatro dias de 432 | `app/docs/RELATO.md:43` |
| 10 e 11 | 472 min residuais de HE sem decisão na candidata t10, de 988 | `app/docs/RELATO.md:52` |
| 12 | Impacto dos dois pares de 29/11 [nao verificado] | `app/docs/RELATO.md:43` |

O impacto integral do encerramento permanece aberto. A sonda anterior registrou 19 pares em seis colaboradores e o DIFF t9 registrou 14 colaboradores e 31 dias alterados. `x_3_relato_motor.txt:1533,10804`.

## 2. Prova da lista do DP

| Caso | Evidência documental | Situação |
|---|---|---|
| 879, 16/10 | `app/docs/CORTES.md:795`, `app/docs/BACKLOG.md:2552` | Encaminhamento nominal registrado. Entrega [nao verificado]. |
| 1010, 04–05/11 | `app/docs/RELATO.md:12234` | Pendente nominal em `logs/COMP11-LISTA-DP/pendente_col1010_r1.md`, HE50 2,00 h e HE100 1,91 h em disputa. Entrega [nao verificado]. |
| 788, 30/09 | `app/docs/RELATO.md:5766` | Aviso ao DP da PAR, 57,4 min daquela regra. Inclusão específica pela MOTOR [nao verificado]. |
| F7c | `app/docs/RELATO.md:1475` | Destino DP determinado para quatro colaboradores e cinco dias. Conteúdo nominal da lista entregue [nao verificado]. |
| 516, 23/10 e 727, 11/11 | `app/docs/RELATO.md:10987` | Expressamente fora da lista pronta da NOTURNO por pertencerem à MOTOR. Inclusão pendente. |
| 129 e 155, competência 10 | `app/docs/CORTES.md:749` | Lista determinada. Inclusão efetiva [nao verificado]. |

A lista pronta da NOTURNO contém 111 dias em 26 pessoas. O registro comprova sua preparação e a exclusão dos dois casos D+1 mencionados. `app/docs/RELATO.md:10987`.

**Resultado da auditoria:** para os casos exigidos no aval x_2, a prova de entrega efetiva ao DP permanece [nao verificado].

## 3. Medidas pela função real

As perguntas H, F, V, I e J de cada linha devem ser respondidas pelas seguintes portas existentes.

| Medida | Funções reais a chamar na sombra |
|---|---|
| H — pareamento e valor do HJ/C9 | `turnos_do_colab`, `app/ponto/turnos.py:1864`; `pares_separados_pelo_teto`, `:190`; `medir`, `app/ponto/services/teto_na_lista.py:39`; `autoridade_do_periodo`, `app/ponto/services/espelho.py:1031` |
| F — dinheiro | `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)`, `app/ponto/services/fechamento.py:648-674` |
| V — turno vivo | `turno_aberto_de`, `app/ponto/turnos.py:2327`; `turnos_abertos_de`, `:2354`; `sequencia_na_jornada`, `:2454`; `proximo_tipo_de`, `:2538` |
| I — pausa e rubricas | `periodos_do_dia`, `app/ponto/juiz_batida.py:225`; `recalcular_fechamento_mes`, `app/ponto/services/fechamento.py:648`; `calcular_periodo`, `app/ponto/motor_calculo_v2.py:3045` |
| J — dia, geometria e dono | `dia_do_turno_da_batida`, `app/ponto/turnos.py:3070`; `turnos_do_colab`, `:1864`; `espelho_do_colab`, `app/ponto/services/espelho.py:1260`; `InsumosDoDono.dono`, `app/ponto/management/commands/e6_oraculo.py:182` |

Para fechar a lista, o DIFF precisa devolver identidade, dia julgado, competência, marcas, rubricas antes/devido, HE autorizada/pendente e dono. A exposição TXT deve ser conferida pela função `medir`, `app/folha/porta_export.py:374`. A obrigação de medir pela função real e publicar o impacto decorre de `app/docs/CORTES.md:735,746,751` e `app/docs/LEIS.md:160-161`.

## 4. Matriz RED da DIA

### Quatro bloqueios dos verificadores

| RED | Entrada | Resultado devido | Porta e situação na main |
|---|---|---|---|
| n1v — borda | Escala 21:30–05:42, E20/10 23:00, S22/10 01:00, 1.560 min | Recusar a nova autorização de fecho além da carga D+1 | Espelho e fechamento terminam a carga em D+1. A main separa pelo teto de 732; a divergência de fecho foi introduzida pela candidata. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:1453-1458`, `app/ponto/services/espelho.py:1080-1081`, `app/ponto/services/fechamento.py:869-870` |
| n1v — diurno | Escala 08–17, E04:00/S17:01, 781 min, consulta 20:30 | Conservar presença falsa e próxima E. Excesso fora da classe autorizada | Histórico recebe DNA diário, turno vivo recebe marcos fixos. A candidata alterou presença para verdadeira e próximo tipo S. `app/ponto/turnos.py:1958-1960,2309-2312,2538-2565` |
| n1y — véspera | E20/10 20:00/S21/10 01:00; E21/10 08:00/S22/10 05:27; segundo vão 1.287 min, teto 780 | Conservar segundo par separado. E2 cabe no envelope da véspera até 09:00 | Espelho exclui DNA de 20/10, fechamento o carrega. Main separa; candidata fechava apenas no espelho. `app/ponto/services/espelho.py:1107-1109,1191`, `app/ponto/services/fechamento.py:819-841,987` |
| n1y — entrada isolada | 12x36 21:30–05:42; D−1 folga, D trabalho; única E04:00 de D; consulta D20:30 | Preservar gabarito do turno vivo: D−1, expira D09:42, ausência, próxima E, sequência 1 | A candidata respondeu D, expiração D+1 09:42, presença e S/2. A entrada do turno vivo na main difere da histórica. `app/ponto/turnos.py:1241,1982,2258,2310,2454,2538` |

Os resultados acima são contraexemplos estáticos dos anexos `x_4_verif_n1y.md`, §§1–2, e `x_5_verif_n1v.md`, BLOQUEIA 1–2. Execução integrada e incidência dos novos bloqueios na frota [nao verificado].

A falha estrutural já existente na main é a multiplicidade de montagens da entrada. Os quatro bloqueios são REDs de regressão que a DIA precisa conservar durante a unificação. `app/ponto/turnos.py:1958-1959,2309-2312`, `app/ponto/motor_calculo_v2.py:505-554,970-985`.

### Contraexemplos e controles adicionais

| Caso | Resultado pela regra | Porta a selar |
|---|---|---|
| Dissenso entre vínculos, 870 e 1.050 min | Conservar separação | Histórico e fatia financeira. `app/ponto/turnos.py:1864,1895-1959`, `app/ponto/services/fechamento.py:167` |
| Troca A→B→A ou dia intermediário sem dono | Recusar composição | Julgamento segmentado e dono do dia. `app/escala/utils.py:85-143` |
| Vínculo contínuo, fecho legítimo de 26 h em D+1 | Preservar fecho | Histórico, espelho e fechamento. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:1177` |
| Tentativa sem PK e posterior marca gravada | Mesmo julgamento | `app/ponto/turnos.py:3070,3169-3173` |
| Partido, mapa vazio de papéis | Preservar significado do mapa e continuidade do dono | `app/ponto/motor_calculo_v2.py:523-554` |
| Consulta `[D,D]`, competência e mês civil | Julgar antes do recorte | `app/ponto/turnos.py:1864-1881` |
| E14:00/S04:30 e E05:00/S08:00 | Conservar atribuição devida do segundo par em D+1 | Herança financeira de seis horas. `app/ponto/motor_calculo_v2.py:2663-2707` |
| Fecho ordinário de 1.620 min

[truncado em 20000 de 24507 caracteres]

## 19/12 11:22 · sessao 49989e589e2f · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: fechar o inventario das autoprovas e comprovar a medida p9 sob carga normal | onde: bin/tests/test_b3_solta_sozinho.sh:2178

## BLOQUEIO

**1. O inventário permite omitir as autoprovas da própria cura de `_norm`.**

As seis verificações de normalização executadas na parte 0 não incrementam `_N_AUTOS`. Trocar a condição de entrada desse bloco por `if false` preservaria o inventário exigido pelo pai. Assim, a prova determinística da instabilidade que motivou a obra poderia desaparecer sem derrubar o selo. `bin/tests/test_b3_solta_sozinho.sh:2178-2194`, `:1925`, `:2678`.

O juntador também confere o total agregado. Uma unidade faltante numa parte, compensada por uma excedente noutra, satisfaz a comparação de inventário. `bin/tests/test_b3_solta_sozinho.sh:166-185`.

**2. Falta a evidência exigida pelo aval vigente para o pouso.** [nao verificado]

O dado recebido termina durante x_6. Os anexos x_7, x_8, x_9 e x_14 estão ausentes. A duração da p9 sob carga normal da fábrica, a certificação dos mutantes externos e a paridade independente com a base ficam [nao verificado]. O requisito de medição sob carga normal consta de `x_11_aval_vigente.txt:5`.

## FILA

1. **Executor pode aceitar falha auxiliar como morte.** `_compara` é chamado por substituição de comando e seu código de saída é descartado. Uma exceção do comparador sem stdout deixa `porta` vazia. Além disso, `_auto` aceita qualquer incremento unitário de `falhas`, inclusive falha de aplicação da âncora. São fraquezas preservadas pelo diff. `bin/tests/test_b3_solta_sozinho.sh:2219-2229`, `:2243-2266`, `:2507-2513`.

2. **A guarda contra SIGPIPE tem alcance incompleto.** Existem pipelines equivalentes com `cut` e `awk` intermediários, em scripts com `pipefail`, que escapam à expressão. `bin/tests/test_grep_q_sem_sigpipe.sh:16`, `bin/tests/test_codex_pergunta.sh:1708`, `bin/tests/test_codex_n_vagas.sh:1373`, `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:47`.

3. **Ambiente de recursos herdado.** `TESTE_CPUSET`, `TESTE_CONTAINERS` e `TESTE_ENVFILE` podem influenciar o julgamento de outros selos. Detalhamento em J3. `bin/recursos.sh:41`, `:82`, `:99-100`.

4. **HOME vazio**, conforme triagem de x_16. Permanece a diferença entre ambiente vazio e ausente no forno. `bin/tests/test_censo_antes_da_vaga.sh:497-500`, `:538`.

5. **Asserção `linha-abertos`**, conforme triagem de x_16. O rótulo pode ser encontrado com contagem diferente de zero. `bin/tests/test_censo_antes_da_vaga.sh:1907`.

6. **M3 pelo forno**, conforme triagem de x_16. A prova via `SO_CASOS` encerra antes de acender o forno. `bin/tests/test_censo_antes_da_vaga.sh:2214-2228`.

7. **Fixtures de falha ainda amplas.** A injeção de ENOMEM continua atingindo qualquer argv contendo Git. A retirada e restauração de permissões continuam sem conferência explícita do rc de cada `chmod`. `bin/tests/test_b3_solta_sozinho.sh:717-725`, `:956-963`.

## 1. Instabilidades e suas curas

| Instabilidade | Julgamento |
|---|---|
| Sufixo aleatório de `mkstemp` parcialmente mascarado por `0x` ou `mut_` | Cura na origem da divergência de representação. A ordem nova normaliza primeiro o sufixo inteiro. `bin/tests/test_b3_solta_sozinho.sh:2012-2017` |
| `printf \| grep -q` sob `pipefail` | Cura na origem. A here-string elimina o produtor sujeito a SIGPIPE. `bin/tests/test_achado_por.sh:38`, `:49` |
| Custo de recompilação e montagem das cópias | Redução de custo mediante cache por conteúdo, molde e publicação por rename. `bin/tests/test_b3_solta_sozinho.sh:1898-1911`, `:2199-2229` |
| Custo dos coletores auxiliares | Substituição de subprocessos por operações do Bash, preservando stderr, rc e rastro. `bin/tests/test_b3_solta_sozinho.sh:2050-2075` |
| Variáveis da volta herdadas pelos selos | Cura na fronteira de isolamento. `bin/suite_impacto_host.sh:218-220` |

A contraprova de normalização conserva a distinção entre outro arquivo e outro conjunto de escritas `#W`. A comparação de classe, mensagem e cadeia de funções permanece. `bin/tests/test_b3_solta_sozinho.sh:2092-2144`, `:2161-2191`.

A atribuição da falha original ao sufixo específico sorteado naquela rodada permanece [nao verificado].

## 2. Paridade dos casos

Conferi estaticamente **81 casos distintos, 81 controles e 101 declarações distintas de mutantes ordinários** na candidata. A relação seguinte também é a relação da base inferida pelo diff integral de x_1, que preserva as declarações de casos e mutantes. A conferência byte a byte contra x_6 integral permanece [nao verificado].

### Lista completa antes e depois, agrupada pela parte nova

**Parte 0 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1854-1860`.

```text
c_git_oserror_nao_perde_outra
c_merge_arvore_aprovada
c_so_o_opus_final_solta
c_merge_completa_so_no_merge
c_indice_e_a_arvore
c_meta_ilegivel_conta_contra
c_inc_inode_novo
c_reprovacao_pela_metade_legado
c_merge_x_dispara_no_git_de_z
c_chave_sem_selo_incompleta
c_arvore_inteira
c_clear_adia_como_stop
c_merge_reprova_envelhecida
c_merge_historico_ilegivel
c_escrita_falha_mantem_amarra
c_desenho_nao_solta
c_git_falha_nao_perde_outra
c_t2_le_transcript_fresco
c_merge_alcance_da_decisao
c_desenho_depois_da_resposta
c_resp_item_e_parentese
c_reprovacao_continuada
c_resp_id_colado
c_inc_append_lido
c_historico_invalido_recusa
c_pretool_sh_corrida_alheia
c_pretool_sh_liberado_coincide
```

**Parte 1 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1861-1867`.

```text
c_clear_sem_stop
c_achado_solta
c_independente
c_merge_multi_sem_amarra
c_reprovada_de_outro_transcript
c_reprovacao_pela_metade_nova
c_merge_multi_amarrada
c_arquivada_nao_trava
c_merge_w_rearmada_no_git_de_x
c_oid_inexistente_nao_veta
c_git_exec_levanta
c_sem_arvore_nao_incompleta
c_merge_rearme_no_meio
c_merge_disparo_no_meio
c_docs_nao_readmite
c_aval_antigo_nao_solta
c_lei_aberta_segura
c_vinculo_dono_unico
c_pergunta_dois_pontos
c_historico_ilegivel_nao_solta
c_aprova_antes_do_aval
c_topo_erro_bobo_nao_solta
c_resp_item_hora
c_inc_posicao_corrompida
c_desenho_respondida_solta
c_sem_obra_obs_forma
c_estado_ilegivel_recusa
```

**Parte 2 — 27 casos.** `bin/tests/test_b3_solta_sozinho.sh:1868-1874`.

```text
c_arvore_de_outra_obra
c_recado_desenho_e_do_ronald
c_pretool_sh_efeito_da_chamada
c_declaracao_de_duas_obras
c_rearma_parcial
c_meta_ilegivel_guarda_arvore
c_reprovacoes_acumulam
c_meta_sem_papel_conta_contra
c_rearma_responde
c_legado_vazio_rearme_sem_marca
c_inc_meta_muda
c_merge_w_nasce_no_git_de_x
c_rearme_intercalado_nao_readmite
c_merge_le_o_historico
c_inc_le_so_o_novo
c_desenho_respondida_sem_aprova
c_sem_classe_nao_solta
c_inc_handback_dividido
c_respondida_ver2_segura
c_leitor_recusa_prefixo
c_aprovador_aberto_antes
c_f40_persistido_nao_veta
c_revparse_128_nao_solta
c_reprovador_nao_opus_nao_solta
c_inc_agente_novo
c_sem_obra_ilegivel_recusa
c_sem_obra_id_vazio_recusa
```

Os quatro casos artificiais continuam reservados às autoprovas. `c_auto_ag_falha` pertence à parte 1. `c_auto_passa`, `c_auto_nove` e `c_auto_passo5` pertencem à parte 2. `bin/tests/test_b3_solta_sozinho.sh:1867`, `:1874`, `:2521-2525`, `:2592-2595`.

### Mutantes obrigatórios de x_2

| Mutante | Passo preservado | Local |
|---|---:|---|
| `arquivada-pede-gravar` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2395` |
| `nova-nao-pede-gravar` | 7 | `bin/tests/test_b3_solta_sozinho.sh:2396` |
| `foto-perdida` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2349` |
| `retorno-descartado` | 5 | `bin/tests/test_b3_solta_sozinho.sh:2362` |
| `rearma-sem-ok` | 3 | `bin/tests/test_b3_solta_sozinho.sh:2441-2443` |

Nenhuma remoção dessas asserções aparece no diff fornecido. O modo antigo de executar somente os casos com uma `bin/` indicada por argumento foi retirado. A entrada pública agora exige a execução completa, e `--parte` serve à divisão interna. `bin/tests/test_b3_solta_sozinho.sh:20`, `:249-253`, `:1849`, `:1926-1935`.

## 3 e 4. Reaproveitamento, isolamento e mutantes

- O cache contém código compilado por SHA-256 do texto. Cada invocação carrega código e o executa num processo próprio. O caminho do código é corrigido antes da execução. `bin/tests/test_b3_solta_sozinho.sh:1898-1921`.
- Os hardlinks ligam o molde às cópias da mesma parte. A mutação exige uma única ocorrência da âncora e publica um inode novo por `os.replace`. A falha de aplicação incrementa `falhas`. `bin/tests/test_b3_solta_sozinho.sh:2219-2229`.
- A morte ordinária exige aplicação, preparo válido, ausência de falha divergente no rastro e rc igual ao passo nomeado. Sobrevivência, passo incorreto e ausência de passo reprovam. `bin/tests/test_b3_solta_sozinho.sh:2248-2266`.
- A árvore julgada é reconstruída por `_arv`. Os arquivos de controle são preservados por caso, e `portas.log` é reiniciado antes de cada execução. `bin/tests/test_b3_solta_sozinho.sh:288-291`, `:2233-2239`.
- Os arquivos `er.$$` e `rs.$$` são exclusivos por PID vivo e truncados antes de uso. As partes possuem diretórios distintos. `bin/tests/test_b3_solta_sozinho.sh:2053-2054`, `:232-253`.

A execução efetiva de todos os mutantes na árvore da junção permanece [nao verificado]. A falha de subprocessos auxiliares indicada na FILA 1 também permanece possível.

## 5 e 11. Teto, bateria e tempos

O executor mantém 300 s por selo e 420 s para o censo. A seleção continua percorrendo `test_*.sh`. A p9 modifica somente a fronteira do ambiente e a prova correspondente. `bin/suite_impacto_host.sh:17-48`, `:218-220`, `bin/tests/test_suite_impacto_host_mundo.sh:408-426`.

| Medição fornecida | Tempo | Folga perante 300 s |
|---|---:|---:|
| B3 rodada 1 | 186 s | 114 s |
| B3 rodada 2 | 170 s | 130 s |
| P8 final | 235 s | 65 s |

Fonte das duas primeiras medições e do registro da terceira: `x_4_tempos.txt:1-5`. A evidência bruta da terceira está [nao verificado].

A primeira divisão relatada em x_10 consumiu 292 s, com apenas 8 s de margem. A medição final relatada ficou em 235 s. `b3-primeira-tempo.txt:1`, `b3-candidata-tempo.txt:1` [nao verificado].

Pelo diff fornecido, os três proibidos foram preservados nas declarações, no teto e na inclusão da bateria. O cumprimento do requisito adicional da p9 sob carga normal depende de x_14. [nao verificado].

## 6. Escritores e leitores do estado

| Arquivo ou conjunto | Escritor | Leitor |
|---|---|---|
| `disjuntor_estado.json`, `.lock` e temporário | Transação do disjuntor e adulterações deliberadas das fixtures | `_com_estado`, `ler_estado` e verificações das fixtures. `bin/disjuntor.py:365-431`, `bin/tests/test_b3_solta_sozinho.sh:978-988`, `:1663-1697` |
| `disjuntor.log` | `trilha()` e PreToolUse falsos | Asserções dos casos e coletor de rastro. `bin/disjuntor.py:220-234`, `bin/tests/test_b3_solta_sozinho.sh:1508-1511`, `:2058-2068` |
| `RELATO.md` e trava do diretório | `_topo`, fixtures e rearme real | Disjuntor e Stop. `bin/tests/test_b3_solta_sozinho.sh:292`, `:755-795`, `bin/disjuntor.py:2237-2264`, `app/core/esteira_vigia.py:850-865`, `:919-939` |
| `orcamento_estado.json`, `.lock`, `orcamento.log` | Hook de orçamento | O mesmo hook e as asserções CLEAR. `bin/hook_stop_fila1.py:1202-1243`, `:1287-1334`, `:1365`, `bin/tests/test_b3_solta_sozinho.sh:815-850` |
| `pisos.log`, `ultimo_clear.json` | `_orc0` | Orçamento de contexto. `bin/tests/test_b3_solta_sozinho.sh:804-808`, `bin/orcamento_contexto.py:57-60`, `:272` |
| JSONL e `meta.json` | `_ag`, `_pad`, `_ap` e fixtures de adulteração | Leitores do disjuntor e espia incremental. `bin/tests/test_b3_solta_sozinho.sh:313-326`, `:1575-1610`, `:1760-1835` |
| `shim.*`, `pre.n`, pedidos e `efeito.py` | Shims e construtores da fixture | Git intercalado e prova de autoria. `bin/tests/test_b3_solta_sozinho.sh:1077-1139` |
| `portas.log`, `ctl_portas_*`, `er.*`, `rs.*` | Instrumentador e `_mutante` | Comparador e autoprovas. `bin/tests/test_b3_solta_sozinho.sh:2031-2075`, `:2110-2144`, `:2233-2243` |
| `saida`, `resumo` | Cada processo de parte | Juntador do pai. `bin/tests/test_b3_solta_sozinho.sh:67-69`, `:140-185`, `:2678` |

Os caminhos de escrita examinados pertencem ao temporário da respectiva parte. A árvore real fornece código e fixtures. O Git ainda pode consultar configuração do usuário, pois HOME não é isolado pelo B3. Há também um `git init` SHA-256 sem `--template=`. `bin/tests/test_b3_solta_sozinho.sh:24-28`, `:253-283`, `:569`.

## 7. Equivalência das here-strings

Conferência das 19 substituições visíveis em x_1.

| Arquivo | Pergunta preservada |
|---|---|
| `bin/regua_tickets.sh:96` | ID literal, linha inteira |
| `bin/tests/test_achado_por.sh:38`, `:49` | Padrões do diagnóstico e termômetro |
| `bin/tests/test_cpuset_de_teste.sh:83-84` | Presença de errado e ausência de certo |
| `bin/tests/test_fabricante_le_a_ordem.sh:76-77` | Linhas exatas de espera e livre |
| `bin/tests/test_montagem_vem_do_arvore_do_push.sh:61-63` | Três predicados de montagem |
| `bin/tests/test_rm_com_guarda.sh:96` | Acusação do mutante |
| `bin/tests/test_segredo_fora_do_argv.sh:60-61` | Código acusado e comentário aceito |
| `bin/tests/test_selo_espera_processo_morde.sh:36-39` | Presença e ausência, preservando `!` |
| `bin/tests/test_vigia_arvore_delega_no_relato.sh:41-45` | Âncora, escrita e delegação |

Nos casos anteriormente alimentados por `printf '%s\n'`, os bytes de entrada são equivalentes. Nos de `printf '%s'`, a here-string acrescenta uma quebra de linha. Os padrões apresentados exigem conteúdo, inclusive quando há âncoras de linha, de modo que uma linha vazia adicional não muda essas perguntas. As expansões permanecem entre aspas e as negações conservam sua posição. Locais da tabela.

A guarda nova reconhece as cinco formas de sua fixture. Ainda escapa de pipelines com produtores intermediários, flags separadas e expansões fora do formato simples previsto pela expressão. Não encontrei ocorrência indevidamente acusada pela expressão nova na cópia lida. `bin/tests/test_grep_q_sem_sigpipe.sh:16-35`.

## 8. Divisão p8

A contagem estática dos casos e das chamadas ordinárias de `_mutante` confirma:

| Parte | Casos | Controles | Mutantes | Autoprovas contabilizadas |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |
| Total | 81 | 81 | 101 | 26 |

`bin/tests/test_b3_solta_sozinho.sh:1853-1887`, `:1926-1935`, `:2208-2278`, `:2279-2506`, `:2507-2674`.

- `_DONO` recusa atribuição duplicada e caso sem parte. O laço principal, controles, mutantes e autoprovas usam essa atribuição. `bin/tests/test_b3_solta_sozinho.sh:1876-1887`, `:1927`, `:2214`, `:2509`, `:2655`.
- O controle é exigido na mesma parte do mutante. Um controle encontrado fora da parte também reprova. `bin/tests/test_b3_solta_sozinho.sh:2215-2218`, `:2270-2277`.
- Parte morta, rc diferente de zero, resumo ausente ou ilegível e total inferior ao inventário reprovam. `bin/tests/test_b3_solta_sozinho.sh:153-190`.
- TERM e INT fazem o pai fechar a ponta de escrita do pipe. KILL também provoca EOF pelo fechamento dos descritores. Cada vigia espera EOF ou saída da parte e envia SIGKILL ao respectivo grupo. `bin/tests/test_b3_solta_sozinho.sh:48-83`, `:125-133`.
- Cada parte recebe diretório e TMPDIR próprios. `bin/tests/test_b3_solta_sozinho.sh:232-253`.

A lógica de encerramento cobre os processos pertencentes aos grupos criados. A observação de zero processos vivos após os três sinais está [nao verificado]. A insuficiência do inventário das novas autoprovas consta do BLOQUEIO 1.

## 9. Mutantes da divisão

| Mutante de x_10 | Julgamento pela leitura |
|---|---|
| A — ignorar rc | Exerce a guarda declarada. A autoprova fornece rc 2 com inventário completo e exige a mensagem específica. `bin/tests/test_b3_solta_sozinho.sh:153-154`, `:196-222` |
| B — pular `nova-incompleta` | Exerce a conferência de inventário. A declaração pertence à parte 1 e sua omissão deixa 100 mutantes ordinários. `bin/tests/test_b3_solta_sozinho.sh:2412`, `:2265`, `:184-185` |
| C — deslocar controle | Exerce a guarda de copartição. `c_achado_solta` pertence à parte 1, cujo controle faltará, enquanto a parte 2 detectará o controle indevido. `bin/tests/test_b3_solta_sozinho.sh:1861`, `:2215-2218`, `:2270-2277` |

Os três patches apresentados em x_10 atingem as guardas que nomeiam. Seus resultados integrais na junção estão [nao verificado].

## 10. Cura p9

**A cura está na origem.** A volta exporta as duas variáveis, o seletor herda esse ambiente, e a execução dos selos passa pela mesma função `isolamento`. A remoção ocorre na fronteira do bwrap. `bin/volta_intermediaria.sh:70-71`, `bin/suite.sh:260-276`, `bin/vizinhos_da_volta.py:27-31`, `bin/suite_impacto.py:303`, `bin/suite_impacto_host.sh:218-220`.

O caso `ambiente_volta` efetivamente entrega ambas as variáveis ao executor e exige sua ausência, inclusive se estivessem definidas com valor vazio. O dublê executa `unset` quando recebe a opção correspondente. Retirar qualquer uma das remoções mantém a variável presente no selo fictício, que sai com rc 1. `bin/tests/test_suite_impacto_host_mundo.sh:212`, `:355`, `:408-426`.

O RED/GREEN relatado em x_13 é coerente com esse fluxo. A execução observada real permanece [nao verificado].

## JUNÇÃO j1

### J1. Identidade e interferência

Os hashes Git, calculados em leitura dos 14 arquivos modificados, coincidem com todos os hashes de destino declarados em x_1. Destaco os quatro arquivos centrais.

| Arquivo | Hash de destino |
|---|---|
| `bin/tests/test_b3_solta_sozinho.sh:1` | `ea6ec61c1` |
| `bin/tests/test_censo_antes_da_vaga.sh:1` | `0805ce2fd` |
| `bin/suite_impacto_host.sh:1` | `9bdda9abd` |
| `bin/tests/test_suite_impacto_host_mundo.sh:1` | `35b385cdb` |

Os hunks de x_17 coincidem com a seção do censo em x_1. Os de x_12 coincidem com as duas seções da p9. A identidade com a soma integral da p9 sobre a main atual permanece [nao verificado], pois a cópia carece de metadados Git e x_7 chegou ausente.

Ambiente, HOME e TMPDIR das partes B3 e dos lotes do censo são manipulados pelos respectivos processos filhos. O executor chama os selos sequencialmente e conserva os tetos individuais. `bin/tests/test_b3_solta_sozinho.sh:232-253`, `bin/tests/test_censo_antes_da_vaga.sh:61`, `:135`, `:1900-1906`, `bin/suite_impacto_host.sh:17-48`.

Há uma interação de custo potencial. O censo copia toda a pasta `bin/`, incluindo os scripts maiores modificados pela B3. Isso pode alterar seu custo de montagem e conferência do molde. `bin/tests/test_censo_antes_da_vaga.sh:2231-2234`. O impacto temporal conjunto está [nao verificado].

### J2. Triagem de x_16

Os três itens podem permanecer em fila, conforme a triagem, pelas evidências disponíveis.

Para o item HOME vazio, encontrei somente atribuições de HOME próprio em outros selos e as três novas atribuições do censo a `$_tmp/linha_home`. `bin/tests/test_suite_motivo.sh:46`, `bin/tests/test_disjuntor.sh:55`, `bin/tests/test_codex_pergunta.sh:93`, `bin/tests/test_censo_antes_da_vaga.sh:1900-1906`.

Nenhum produtor adicional de HOME exportado vazio foi identificado na cópia pesquisada. A procedência externa desse ambiente continua [nao verificado].

### J3. Outros vazamentos de ambiente

Encontrei um contraexemplo relevante além das duas variáveis curadas.

- **`TESTE_CONTAINERS`** é exportado por `recursos.sh` e preservado pela fronteira atual. O selo `test_recursos_sourced` usa o valor herdado ao conferir a presença de `sombra_db`. Uma candidata que retire `sombra_db` do valor padrão pode permanecer verde pelo valor exportado da origem. `bin/volta_intermediaria.sh:41`, `bin/suite.sh:41`, `bin/recursos.sh:60-82`, `bin/suite_impacto_host.sh:218-220`, `bin/tests/test_recursos_sourced.sh:99`.

- **`TESTE_CPUSET`** também é exportado. O selo de cpuset compara a fotografia dos containers com o valor herdado ou com o padrão da candidata. A herança pode encobrir uma mudança do padrão julgado. `bin/recursos.sh:41`, `:82`, `bin/tests/test_cpuset_de_teste.sh:38-45`.

- **`TESTE_ENVFILE`** é exportado com caminho absoluto. O selo de segredo usa esse caminho, cu

[truncado em 20000 de 20618 caracteres]

## 19/12 11:21 · sessao 4556e294a279 · - · - · origem=Ronald (tmux)

- **F7c:** quatro colaboradores identificados, 81, 788, 936 e 369, cinco dias nas competências 10–12, destinados à lista do DP. Data de cada caso, distribuição do quinto dia, minutos individuais e entrega efetiva [nao verificado]. `app/docs/RELATO.md:1475`. Caso de bateria: 330 trabalhados contra 270 devidos, pausa 60, HE zero. `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`. Origem atual em `app/ponto/motor_calculo_v2.py:3045,3070-3092`.
- **B3 INTERVALO:** competência 10 zero, 11 sete colaboradores e 15,3 minutos, 12 um colaborador e 0,1 minuto. Destino `INTERVALO-PRE-ASSINALADO-CONTRATO`, f15. `app/docs/RELATO.md:1418,1430,1453,1487`; `app/docs/BACKLOG.md:2922`. Datas e identidades [nao verificado].
- **B3 Comercial:** apontado pelo verificador t3; transferir como RED da DIA. `app/docs/RELATO.md:10522`; anexo x_2, item 1. Incidência nominal [nao verificado].
- **Lista DP:** 879/16-10 tem encaminhamento registrado no BACKLOG:2552, com 747 minutos a redecidir e bateria O280, `CORTES.md:795`, `BACKLOG.md:1766`. Inclusão entregue [nao verificado].
- **516/23-10 e 727/11-11:** expressamente excluídos da lista pronta da NOTURNO, cerca de quatro horas cada, destinados à MOTOR. `RELATO.md:10987`. Transferir ao portão da DIA e à lista DP até o export da 12. O 727/11-11 é distinto do 727/10-11 registrado no BACKLOG:2552.
- **200/30-10:** RED da `NOTURNO-NAO-APURADO`; cálculo duplicado, hoje zero, risco de 205 minutos em dobro na cura. `RELATO.md:10988`; `BACKLOG.md:2142`.
- **451/23-10, 302/06-12 e 992/01-12:** lista do admin pela L-099, conforme `CORTES.md:736`.
- **Sonda futura:** `recalcular_fechamento_mes` com `somente_leitura=True, calcular_devido=True` (`app/ponto/services/fechamento.py:648`), `medir` do C9 (`app/ponto/services/teto_na_lista.py:39`), `turnos_do_colab` (`app/ponto/turnos.py:1864`), `espelho_do_colab` (`app/ponto/services/espelho.py:1260`) e `periodos_do_dia` (`app/ponto/juiz_batida.py:225`).
- **Reaponte:** atualizar marcador RAIAS e linha da ORDEM-VIVA, `BACKLOG.md:9,2023`, DIA `:1928`, INTERVALO `:2922`, EC141 `:2024`, ABONO `:2325`, APP `:2707`. Competência 09 permanece guardada, competências abertas sob L-113. `CORTES.md:743`; `LEIS.md:160-161`.

Nenhuma execução do sistema ou alteração de arquivo.

## 19/12 11:21 · sessao 0e0dd9349f3f · - · - · origem=Ronald (tmux)

**Inventário e destinos encontrados na cópia**

- HJ-026: 10 pares, cinco por colaborador, mais 129 em 02/11. As datas coletivas são 25/10, 01/11, 08/11, 15/11, 22/11 e 29/11. O total de antecipação é 2.404 min, com teto de 732 min e jornadas reais de 778–782 min. Distribuição nominal completa e minutos individuais [nao verificado]. `CORTES.md:736,739`, `RELATO.md:10233`.
- O registro anterior comprova cinco domingos de 155 entre 18/10 e 15/11, com vãos de 781–783 min. A correspondência integral com a sonda posterior permanece [nao verificado]. `BACKLOG.md:757`.
- Os dois pares de 29/11 pertencem à competência 12 e são portão da DIA. Minutos e associação nominal individual [nao verificado]. `CORTES.md:751`, `RELATO.md:11140`.

**Complementos nominais a preservar**

| Colab | Dia | Comp. | Fonte e destino |
|---|---|---|---|
| 174 | 26/10 | 11 | Divergência fatia diária × cron. RED DIA. `BACKLOG.md:2552` |
| 865 | 08/11 | 11 | Mesma classe. RED DIA. `BACKLOG.md:2552` |
| 865 | 12/10 | 10 | Juiz de HE noturna, certificação junto ao DP. `BACKLOG.md:2552` |
| 174 | 14/11 | 11 | Pausa de 60 min, divergência juiz × motor. Cadastro à lista do admin e RED estrutural da DIA. `BACKLOG.md:2552` |
| 200 | 29/10 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 200 | 02/11 | 11 | Idem. `BACKLOG.md:2552` |
| 218 | 14/11 | 11 | Idem. `BACKLOG.md:2552` |
| 296 | 02/11 | 11 | Idem. `BACKLOG.md:2552` |
| 382 | 10/11 | 11 | Idem. `BACKLOG.md:2552` |
| 516 | 23/10 | 11 | Idem, aproximadamente 4 h no caso D+1 excluído da lista noturna. Portão DIA e lista DP pendente. `BACKLOG.md:2552`, `RELATO.md:10987` |
| 727 | 10/11 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 727 | 11/11 | 11 | D+1, aproximadamente 4 h, excluído da lista noturna por pertencer à MOTOR. Portão DIA e lista DP pendente. `RELATO.md:10987` |
| 110 | 12/11 | 11 | E6 e pareador vazios × espelho positivo. RED DIA. `BACKLOG.md:2552` |
| 113 | 30/10 | 11 | Idem. `BACKLOG.md:2552` |
| 113 | 01/11 | 11 | Idem. `BACKLOG.md:2552` |
| 37 | 14/11 | 11 | Idem. `BACKLOG.md:2552` |
| 841 | 16/11 | 11 | Dia julgado muda dono. RED DIA. `BACKLOG.md:2552` |
| 218 | 21/11 | 12 | E6 zero × espelho com turno da véspera. RED DIA. `x_3_relato_motor.txt:1902` |
| 218 | 30/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 272 | 03/12 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 601 | 22/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 857 | 28/11 | 12 | Idem. `x_3_relato_motor.txt:1902` |
| 334 | [nao verificado] | [nao verificado] | Estrutura, dona MOTOR transferida à DIA. `x_3_relato_motor.txt:1973` |
| 922 | [nao verificado] | [nao verificado] | Idem. `x_3_relato_motor.txt:1973` |
| 935 | [nao verificado] | [nao verificado] | Idem. `x_3_relato_motor.txt:1973` |
| 868 | 16/11 | 11 | Pausa de 56min36s sem desconto, delta +1,0781 h. DIA/INTERVALO deve reconferir dono. `x_3_relato_motor.txt:2583` |
| 788 | 30/09 | 10 | Candidato fora dos 11 de origem. `RELATO.md:11097` |
| 788 | 02/10 | 10 | Idem. `RELATO.md:11097` |

Minutos dos onze casos E6/espelho são conhecidos apenas como intervalo coletivo de 103–418 min. Os demais minutos sem identificação acima permanecem [nao verificado]. `BACKLOG.md:2552`.

**F7c e B3**

- F7c afeta 81, 788, 936 e 369, cinco dias nas competências 10–12 e zero em competência entregue. Datas, distribuição e minutos individuais [nao verificado]. O destino foi expressamente decidido como lista DP, fora da f15, com dona `INTERVALO-PRE-ASSINALADO-CONTRATO`. `RELATO.md:1385,1475`, `BACKLOG.md:2922`.
- A bateria prova 330 min contra 270 devidos, pausa de 60 min. `app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`.
- B3 INTERVALO é regressão da candidata, sete colaboradores e 15,3 min na 11, um e 0,1 min na 12, zero na 10. Sua cura pertence à f15 da INTERVALO. `RELATO.md:1418,1430`.
- B3 Comercial foi curado na candidata t4. Incidência real, valores e cura na main [nao verificado]. RED DIA. `x_3_relato_motor.txt:10531,10536`.

**Prova documental de lista DP**

- 879, 16/10, encaminhamento registrado em `BACKLOG.md:2552` e `CORTES.md:795`, entrega [nao verificado].
- 1010, 04–05/11, pendente nominal em `logs/COMP11-LISTA-DP/pendente_col1010_r1.md`, com HE50 2,00 h e HE100 1,91 h em disputa. `RELATO.md:12234`, `BACKLOG.md:2145`. Valores por dia e entrega [nao verificado]. É contraprova da fatia MOTOR-DIA-DO-PAR.
- 788, 30/09, aparece no aviso ao DP da PAR com 57,4 min. A medida pertence àquela regra, e a entrega ficou com Ronald. `RELATO.md:5766,5913`.
- 516, 23/10, e 727, 11/11, constam expressamente fora da lista DP da NOTURNO, por serem da MOTOR. `RELATO.md:10987`.

**Portas para completar as medidas**

`turnos_do_colab`, `app/ponto/turnos.py:1864`; `pares_separados_pelo_teto`, `app/ponto/turnos.py:190`; `espelho_do_colab`, `app/ponto/services/espelho.py:1260`; `fechamento_em_memoria`, `app/ponto/services/fechamento.py:2151`; `periodos_do_dia`, `app/ponto/juiz_batida.py:225`. Medidas efetivas na sombra [nao verificado]. Nenhuma execução de produto ou alteração de arquivo.

## 19/12 11:21 · sessao 8f9c32340afa · - · - · origem=Ronald (tmux)

Os quatro bloqueios dos verificadores devem entrar na matriz RED da DIA, com origem e resultados esperados descritos nos anexos `x_4_verif_n1y.md` (§1–2) e `x_5_verif_n1v.md` (BLOQUEIA 1–2).

| Entrada | Resultado exigido | Porta envolvida |
|---|---|---|
| E20/10 23:00, S22/10 01:00, 1.560 min | Separar. A autorização nova não alcança D+2. | Espelho e fechamento carregam até D+1 23:59:59. `app/ponto/janelas.py:12-20`; main separa em `app/ponto/turnos.py:1453-1458`. |
| Diurno 08–17, E04:00/S17:01, 781 min | Preservar presença falsa e próxima E às 20:30. | Turno vivo usa marcos sem mapa diário, diferentemente do histórico. `app/ponto/turnos.py:1958-1960,2309-2312,2538-2565`. |
| E20/10 20:00/S21/10 01:00, E21/10 08:00/S22/10 05:27 | Segundo par separado, 1.287 min contra teto 780; E2 cabe no envelope da véspera até 09:00. | Espelho recorta DNA da véspera, fechamento carrega o envelope mensal. `app/ponto/services/espelho.py:1107-1109,1191`; `app/ponto/services/fechamento.py:819-841`. Main separa pelo teto. |
| 12x36 21:30–05:42, D−1 folga, D trabalho, única E04:00 de D | Preservar gabarito do turno vivo da main, D−1, expiração D09:42, ausência às 20:30, próxima E/seq1. | `app/ponto/turnos.py:1241,1982,2258,2310,2454,2538`. |

Os quatro representam regressões das candidatas, com incidência na frota [nao verificado]. A main possui a divergência estrutural de alimentação documentada nos anexos e nas portas citadas.

Para a sombra, usar `turnos_do_colab` (`app/ponto/turnos.py:1864`), `teto_na_lista.medir` (`app/ponto/services/teto_na_lista.py:39`), `autoridade_do_periodo` (`app/ponto/services/espelho.py:1031`), `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)` (`app/ponto/services/fechamento.py:648-674`), `turno_aberto_de`, `turnos_abertos_de`, `sequencia_na_jornada` e `proximo_tipo_de` (`app/ponto/turnos.py:2327,2354,2454,2538`). As APIs reais são `api_bater_ponto` (`app/api/views.py:395`, `app/api/views_core.py:378`).

As filas residuais, controles e respectivas referências foram encaminhados ao agente principal. Nenhum arquivo foi alterado e nenhuma rotina do produto executada.

## 19/12 11:18 · sessao cc47b0baaa21 · MOTOR-VIRA-FATIA-DA-DIA-1912-1115 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o alcance dos casos, os numeros e a ordem das fatias; reconferir o aval | onde: app/docs/CORTES.md:749-751

## DIVERGÊNCIAS

**1. Os casos da competência 12 ficaram fora da enumeração do aval.** O item 1 cita os domingos das competências 10 e 11. O aval anterior inclui expressamente os dois pares de 29/11, da competência 12.

Lei e correção pelo MOTOR-1N-ALCANCE-E-DOBRA e CASO-DE-ORIGEM. Incluir as três competências no portão da DIA. (`app/docs/CORTES.md:746,749-751`)

**2. IMPACTO com perda de precisão.** A fonte registra **1.626,6 minutos trabalhados e 1.755,6 minutos noturnos**, além de 180 minutos de intrajornada. O aval truncou os dois primeiros valores. (`x_7_relato_motor.txt:43`)

**3. Construção simultânea tem condição de arquivo livre.** A autorização para construir a DIA já precisa respeitar RAIAS item 1. A espera apenas pelo pouso da INTERVALO é insuficiente para liberar a escrita nos arquivos compartilhados. (`.claude/skills/raias-e-pouso/SKILL.md:36-40`; `x_9_arquivos.txt:6-7,14`)

Correção pela lei escrita. Liberar somente fatia com dossiê completo, arquivos livres e duração compatível com a cota. (`.claude/skills/fila-e-dossie/SKILL.md:34`; `app/docs/CORTES.md:827`)

## NOTAS PARA O CONTRATO

### 1. Fato de origem

**Confirmadas as mesmas duas classes de bloqueio.**

| Classe | n1v | n1y |
|---|---|---|
| Borda da competência | Fecho autorizado ultrapassa a carga financeira | Espelho exclui o DNA da véspera |
| Turno vivo | Muda a tipagem no diurno | Muda dia, expiração e tipagem mesmo com uma única entrada |

(`x_7_relato_motor.txt:1344,1489`)

Os três sítios citados conferem, com uma particularidade. C9 utiliza diretamente o histórico, enquanto espelho e fechamento alimentam o motor.

| Porta | Montagem |
|---|---|
| Espelho | Recorta as células pela competência. `app/ponto/services/espelho.py:1107-1109,1191` |
| Fechamento | Carrega células pelo envelope mensal. `app/ponto/services/fechamento.py:819,840,987` |
| C9 | Consulta `turnos_do_colab`. `app/ponto/services/teto_na_lista.py:68` |

**Outras portas que precisam entrar no censo da entrada única:**

- Turno vivo, `_turno_aberto_puro`, monta marcos e papéis próprios antes de chamar o pareador. `app/ponto/turnos.py:2258-2312`
- Histórico e julgamento por PK, com segmentação por vínculo e carregamento de DNA. `app/ponto/turnos.py:1895-1959,3223-3225`
- Motor, com montagem de marcos, DNA e papéis, e uma segunda passagem para consultar os turnos do juiz. `app/ponto/motor_calculo_v2.py:505-554,970-985`

Há ainda chamadas diretas ou com alimentação reduzida do pareador em `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/escala/services/propositor.py:117,152`, `app/chamados/services/fila_por_causa.py:197` e `app/ponto/management/commands/reconciliar_fantasmas.py:95`.

A necessidade de migrar cada uma dessas chamadas depende da semântica de sua pergunta [nao verificado].

### 2. Destino

**A DIA é a dona adequada.** A célula turno/marcos × um juiz por pergunta permanece vermelha, com dívida de 30 sítios, sendo 14 no motor e 16 fora. (`app/core/contratos_estruturais.py:225-231`; `app/docs/BACKLOG.md:1928`)

O novo corte amplia expressamente a DIA com a fatia da entrada única. O contrato deve incorporar essa ampliação ao objetivo anterior de zerar a catraca. (`app/docs/CORTES.md:769-775`)

O encerramento da MOTOR fica coberto pela decisão expressa de encerrá-la no x_1. Devem sobreviver as obrigações materiais dos avais anteriores:

- Col879 na lista do DP, redecisão dos 747 minutos e padrão na bateria v3. (`app/docs/CORTES.md:795`)
- Alcance pela classe que cruza a meia-noite, dobra devida pelo ciclo, demais HE sem decisão proibidas de subir e DIFF das competências 10–12. (`app/docs/CORTES.md:749-751`)

**O que cai do x_2 pela substituição integral:**

- Comboio MOTOR + INTERVALO.
- Barreira geral de pousos em `ponto/` até o comboio.
- Proibição de construir a DIA antes desses dois pousos.
- Cláusula específica «Nada exportado se toca», cuja repetição deixou de existir no x_1.

As quatro invariantes, o limite dos 14 sítios, a regra de cota e os desenhos permanecem. A proteção das competências pela legislação interna e a GUARDA também seguem vigentes. (`app/docs/CORTES.md:827-831`; `app/docs/PROMPTS.md:3700`; `app/docs/LEIS.md:160-161`)

### 3. Casos e lista do DP

Datas de competência consideradas pelo corte 21, conforme `app/ponto/janelas.py:22-34`.

| Caso | Dias identificados | Comp. | Minutos comprovados | Destino DP |
|---|---|---:|---|---|
| col129 | 11/10 | 10 | Parcela dos totais conjuntos de 1.626,6 trabalhados e 1.755,6 noturnos. Individual [nao verificado] | Lista determinada pelo. `app/docs/CORTES.md:749` |
| col155 | 04 e 18/10 | 10 | Mesma medida conjunta. Individual [nao verificado] | `app/docs/CORTES.md:749` |
| col129 | 02, 08 e 15/11 | 11 | 432 min de dobra por dia | `x_7_relato_motor.txt:43,422` |
| col155 | 15/11 | 11 | 432 min de dobra | `x_7_relato_motor.txt:43,422` |
| col879 | 16/10 | 10 | 747 min a redecidir. Main com 480 trabalhados e HE zero | Lista determinada e registrada em `app/docs/BACKLOG.md:2552`; `x_7_relato_motor.txt:796,811` |
| col988 | 16/10 | 10 | 196 min residuais de HE sem decisão | `x_7_relato_motor.txt:52,10874` |
| col988 | 29/10 | 11 | 276 min residuais de HE sem decisão | `x_7_relato_motor.txt:52,10874` |

A inclusão efetiva de cada linha na lista entregue ao DP está [nao verificado]. O dado fornecido comprova encaminhamentos e medidas, mas não contém o conteúdo nominal da lista.

Outros casos que precisam de destino explícito:

- **HJ-026:** 25/10, 01/11, 08/11, 15/11, 22/11 e 29/11 aparecem no corte de origem. São dez pares, mais col129 em 02/11. A distribuição nominal completa dos dez pares e seus minutos individuais está [nao verificado]. (`app/docs/CORTES.md:736`; `x_7_relato_motor.txt:10242`)
- **Pares B:** 13 pares em oito colaboradores, incluindo nove B_vivo em cinco. O aval não os enumera como RED. Identidades, dias e minutos individuais [nao verificado]. (`x_5_verif_n1y.md`, item 3.5; `x_7_relato_motor.txt:1386`)
- **col924 e col934:** 786 min em 21/09 e 658 min em 16/10, respectivamente, zerados na t10. Com o encerramento sem pouso, precisam de destino comprovado. (`x_7_relato_motor.txt:52`) [nao verificado]
- **F7c:** caso de bateria com 330 min apurados contra 270 devidos e 60 de pausa. Sua incidência real e inclusão na lista DP [nao verificado]. (`app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`)
- **B3:** o B3 Comercial havia sido apontado pelo verificador t3. Há também B3 da INTERVALO, medido separadamente. O destino integral desses resíduos está [nao verificado]. (`x_7_relato_motor.txt:10531,1418`)

O BACKLOG da MOTOR contém outros complementos e casos de origem além dos quatro colaboradores enumerados no novo aval. O encerramento deve dar destino também a eles. (`app/docs/BACKLOG.md:2552`; `x_7_relato_motor.txt:1902,1973,2583`)

### 4. Números do impacto

| Aval | Fonte | Conferência |
|---|---|---|
| 2 colaboradores | col129 e col155 | Confere |
| 1.626 min trabalhados, comp. 10 | 1.626,6 min | Corrigir |
| 1.755 min noturnos, comp. 10 | 1.755,6 min | Corrigir |
| 1.728 min de dobra, comp. 11 | 4 × 432 min de HE100 de feriado | Confere |
| col988, 472 min | 196 + 276 min de HE sem decisão residuais na t10 | Confere com esse rótulo |

(`x_7_relato_motor.txt:43,52,2138,10874`)

Os 472 minutos são uma medida da candidata t10. O valor atualmente devido na produção está [nao verificado].

### 5. Ordem da construção

O x_9 comprova dois arquivos em comum entre MOTOR n2b e INTERVALO f16:

- `app/core/tests/test_medida_turno_do_par.py`
- `app/escala/utils.py`

(`x_9_arquivos.txt:6-7,37,40`)

Com a DIA, a INTERVALO compartilha também `motor_calculo_v2.py`, `disputa_emissao.py`, `cartorio.py` e a segunda catraca. Esta exige registrar a baixa no mesmo commit. (`x_9_arquivos.txt:4,6-7,14-15`; `app/core/tests/test_medida_turno_do_par.py:518-550`)

Os seis desenhos constituem parte do dossiê. O dossiê atualizado da entrada única, com censo das portas, contrato de entrada e matriz RED fechados, está [nao verificado].

**A entrada única pode começar fora do motor.** Existem carregadores de DNA, de células e de papéis que permitem unificar a alimentação pelas autoridades existentes. Porém, o motor possui duas montagens próprias que também precisam entrar no censo. A suficiência de uma cura inteiramente externa está [nao verificado]. (`app/escala/utils.py:85-107`; `app/ponto/turnos.py:1958-1959`; `app/ponto/motor_calculo_v2.py:505-554,970-985`)

Qualquer toque no motor além dos 14 sítios autorizados exige novo `!`. (`app/docs/CORTES.md:772,828`)

### 6. Exportação

**A entrega da lista antes do export da competência 12 é compatível com a lei.** A L-113 permite o encaminhamento da diferença ao DP, preservando a trilha e o TXT anterior quando houver. (`app/docs/LEIS.md:160-161`)

A LACO-MEDE-IMPACTO exige medida pela função real, em colaboradores e minutos por competência, antes da decisão de redução. Abaixo de dez colaboradores e sem exportada errada, cabe lista ou aviso. (`app/docs/CORTES.md:735`)

O impacto de dois colaboradores corresponde ao recorte dos domingos. Há outras medidas da MOTOR, inclusive 19 pares em seis colaboradores e uma rodada anterior com 14 colaboradores afetados. O impacto integral do encerramento para lista está [nao verificado]. (`x_7_relato_motor.txt:1533,10804`)

### 7. Ordem viva e dependências

| Obra | Espera vigente identificada | Correção de ponteiro |
|---|---|---|
| INTERVALO | Comboio com MOTOR | Passa a pousar pelo rito próprio. `app/docs/BACKLOG.md:2922` |
| DIA | Pousos de MOTOR e INTERVALO | Assume a fatia MOTOR e espera a INTERVALO para pousar. `app/docs/BACKLOG.md:1928,2023` |
| ABONO | Pouso atrás do comboio | Retirar espera pela MOTOR e conferir arquivos com a DIA. `x_7_relato_motor.txt:1471,1494` | [nao verificado]
| APP | Pouso atrás do comboio | Mesma correção de dependência. `x_7_relato_motor.txt:1471` | [nao verificado]
| COMPETENCIA-PAGA | PREVISTO/FOLHA-ONLINE | Dependência direta atual da MOTOR [nao verificado]. `app/docs/BACKLOG.md:2545`; `x_7_relato_motor.txt:10854` |
| EC141 | INTERVALO, B3 e condições próprias | Eliminar referência histórica ao comboio encerrado. `app/docs/BACKLOG.md:2023-2024` |
| VAO-DA-JORNADA | 20/20 | Reconferir o dono do sítio 2691 com a DIA. `app/docs/BACKLOG.md:2411`; `x_7_relato_motor.txt:3385` |

O item 5 deve incluir o reaponte das dependências, além da troca do marcador da ORDEM-VIVA, para evitar esperas por pouso inexistente. (`.claude/skills/fila-e-dossie/SKILL.md:35`; `app/docs/BACKLOG.md:8-9`)

**Veredito:** transferência arquitetural procedente. O vermelho decorre da enumeração incompleta dos casos, dos números truncados e da condição de construção em arquivos compartilhados.

Conferência somente por leitura, sem alterações. Identidade Git da cópia [nao verificado]. Uma janela de leitura de `app/ponto/turnos.py:3100-3235` excedeu o limite solicitado.

## 19/12 11:10 · sessao eda405528e6f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: casar previsto e trabalhado na origem e corrigir a retencao L-033 | onde: app/ponto/juiz_batida.py:298

## 1. Classificação dos 56 vermelhos

| Grupo | Causa | Classe | Testes | [nao verificado]
|---|---|---|---:|
| F1 | Motor e oráculo alimentados incompletamente | F | 8 |
| F2 | Destino da migração deixou de ser um dia sem furo | F | 26 |
| F3 | Fixture do declarado zero montada depois da asserção | F | 1 |
| G1 | Cartório agora reconhece a falta da pausa por duração | G | 9 |
| G2 | Previsto cadastral anteriormente bruto | G | 7 |
| G3 | Publicação da HE de crédito em feriado | G | 1 |
| R1 | Previsto líquido combinado com valoração financeira conservada | R | 1 |
| C1 | Composição estática do juiz | C | 1 |
| C2 | Censo da geradora captura alimentação legítima | C | 1 |
| C3 | Contrato do teto temporal | C | 1 |
| **Total** | | | **56** |

A classificação individual está ao final, com os respectivos arquivos e linhas. Além da R1, encontrei a **R2, retenção indevida pela folha**, exposta pelos testes do cartório. Os dois defeitos de produção bloqueiam o pouso pelo PRINCIPIO de `CLAUDE.md:158-168`. [nao verificado]

Os nove vermelhos da L-086 ficam fora desta contagem, conforme o recorte fornecido. A cura em curso e a execução da f14 foram informadas pelo solicitante. Sua reprodução independente permanece [nao verificado].

## 2. Atraso que some

### F1 — O caso imediato nos oito testes [nao verificado]

**A regra manda descontar a pausa por duração também do trabalhado**, quando a jornada efetiva supera quatro horas e cabe nela a pausa cadastrada. Até quatro horas, sem pausa batida, conserva-se a presença integral. A indenização da duração sem batida fica zerada no recorte contratado. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`, `app/docs/PROMPTS.md:2901`, `app/ponto/juiz_batida.py:310-324`.

O I26-A1 apresenta dois insumos em bases diferentes:

- O previsto é produzido líquido por `app/escala/utils.py:2490-2493`.
- O teste chama o motor sem carregar `celulas_alimentadas`. O juiz financeiro responde `CELULAS_SEM_ALIMENTACAO` e conserva a valoração histórica, cujo desconto depende de segmentos de pausa. Sem segmentos, conserva o trabalhado bruto. `app/ponto/tests/test_o280_bateria_da_lei.py:129-160`, `app/ponto/juiz_batida.py:833-849,951-960`.
- A L-093 aplica corretamente sua fórmula aos insumos recebidos. O teto torna-se `max(0,660−680)=0`. `app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1338-1363`.

As contas devidas nos casos determinados, em minutos, são:

| Caso | Cadastro e batidas | P | T líquido | Atraso | Antecipada |
|---|---|---:|---:|---:|---:|
| I26-A1 | 07–19, E07:40/S19 | 660 | 680−60=620 | 40 | 0 |
| I26-A4 | 07–19, E07/S17 | 660 | 600−60=540 | 0 | 120 |
| I26-F1 | 19–07, E19:15/S07 | 660 | 705−60=645 | 15 | 0 |
| I26-F2 | 19–07, E19/S06:30 | 660 | 690−60=630 | 0 | 30 |
| I26-F3 | 19–07, E19:12/S06:48 | 660 | 696−60=636 | 12 | 12 |
| DNA congelado | 07–19, E09/S19 | 660 | 600−60=540 | 120 | 0 |
| O73 | 16–00, E16:30/S23:55 | 420 | 445−60=385 | 30 | 0 |
| Lote | 08–17, E09/S17 | 480 | 480−60=420 | 60 | 0 |

Fontes dos casos: `app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685,5720-5721,5913-5932`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:67-69,104`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:109-120`. Régua: `app/docs/LEIS.md:82,113`.

O DNA congelado continua exigindo 120 minutos de atraso. O resultado de 60 decorre do teto aplicado ao trabalhado bruto de 600 contra previsto660. `app/ponto/tests/test_motor_dna.py:41-54`, `app/ponto/motor_calculo_v2.py:1355-1363`.

A fixture do lote fabrica `_PerFalso` com trabalhado bruto, zero intervalo descontado e nenhuma `decisao_intervalo`. Deve consumir um período efetivamente calculado ou representar a decisão determinada completa. O atraso precisa ser 1h tanto isoladamente quanto no lote. `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:35-49,109-120,149-159`.

**Cura dos testes F1:** alimentar os mapas de células e vínculos como fazem as portas de produção, mantendo a geometria e as assertivas de pontualidade. `app/ponto/services/fechamento.py:400-418,987`, `app/ponto/services/espelho.py:1191,1214-1219`.

### R1 — A incompatibilidade também existe em produção

A classificação F dos oito testes resolve sua causa imediata. Há uma regressão financeira mais abrangente. [nao verificado]

O produtor da duração descontada limita apenas intermitentes, modo do intervalo, nominal e duração. O juiz financeiro tem outras condições de conservação. `app/ponto/juiz_batida.py:298-307,947-975`.

| Caminho | Por que P e T podem ficar descasados |
|---|---|
| Plantão | Desconta no previsto, embora a família financeira fique fora do recorte. `app/ponto/juiz_batida.py:298-307,949-950`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989` |
| Múltiplos pares fechados | O contexto informa ausência de destinatário único e o juiz conserva a valoração histórica. `app/ponto/motor_calculo_v2.py:2953-2955`, `app/ponto/juiz_batida.py:974-975` |
| Ata recusada ou evidência incompleta | A decisão financeira é conservada, enquanto a fonte do previsto pode descontar a duração. `app/ponto/juiz_batida.py:879-892,970-972,1005-1007` |
| L-084 | Conserva expressamente o resultado histórico. O novo previsto pode alterar o limite da HE. `app/docs/PROMPTS.md:3996`, `app/ponto/juiz_batida.py:972-990` |
| F7c reservada | O gozo comprovado em presença de até 360 minutos permanece sem desconto na valoração histórica do 12x36. `app/ponto/juiz_batida.py:355,833-849` |
| Perfil divergente | O juiz conserva a valoração. A incidência em produção está [nao verificado]. `app/ponto/juiz_batida.py:876-877`, `app/core/configuracao_efeito.py:57` |

Existe inclusive um leitor de produção que carrega as células e chama o motor sem alimentá-las, o esmeril do espelho. A omissão afeta seus indicadores de pontualidade e HE. `app/ponto/services/esmeril_espelho.py:122-134,193-226`.

**O contraexemplo B-I27f independe da fixture incompleta.** Plantão 07–07, E07:30/S07 do dia seguinte. O previsto passa a 1.380, o trabalhado permanece 1.410 e desaparece o atraso30. A exclusão da família financeira permanece mesmo com alimentação completa. `app/ponto/tests/test_o280_bateria_da_lei.py:1195-1197,1315`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989`.

Pela conservação exigida no contrato para famílias fora da fatia, o controle deve manter P1440/T1410/A30. A ampliação dessa família exigiria casar também a valoração do trabalhado. `x_2_contrato.md`, §4, item 2, `app/ponto/juiz_batida.py:949-950`.

**Quem perde dinheiro:** a redução indevida de atraso ou antecipada diminui o desconto. A redução do limite de HE, combinada com trabalho bruto, também pode aumentar a HE a pagar. O efeito depende do suprimido que retorna ao limite. `app/ponto/motor_calculo_v2.py:1355-1363,2093,2160-2178,3851-3867`.

Na L-084, a ausência de cobrança de pontualidade é legítima. O risco dessa classe está na mudança do resultado financeiro conservado, especialmente a HE. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.

**Cura na origem:** `app/ponto/juiz_batida.py:298-324,947-975` e seus consumidores `app/escala/utils.py:2393,2493`, `app/ponto/motor_calculo_v2.py:2229-2273`. A decisão única deve fornecer bases financeiras compatíveis, inclusive nas classes conservadas. O previsto cadastral continua independente das batidas, conforme L-110, `app/docs/LEIS.md:138`.

**REDs necessários:**

- I26-A1 pela porta de produção, com célula, vínculo e batidas reais, exigindo P660/T620/A40/HE0. `app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685`.
- Plantão 24h, com alimentação completa, exigindo a conservação P1440/T1410/A30. `app/ponto/tests/test_o280_bateria_da_lei.py:1315`.
- B6 21–03, E21/S22/E23/S03, gozo60. A regra dá P300/T300/I0/HE0. A classe reservada pode conservar T360 e criar HE60 pela redução do previsto. Caso proposto para certificação, execução [nao verificado]. `app/ponto/juiz_batida.py:355,833-849`, `app/ponto/motor_calculo_v2.py:2163-2178`.

**Grava dinheiro errado?** Sim, o descasamento alcança rubricas graváveis de atraso, antecipada e HE no fechamento e DiaPago. Incidência efetiva e valores exportados [nao verificado]. `app/ponto/services/fechamento.py:1217-1218,1268-1269,1422-1429`, `app/ponto/services/dia_pago.py:204-209,296`.

**Já existia na f14?** O trabalhado histórico da classe F7c é herança, registrada no contrato x2. O descasamento específico causado pela redução do previsto nasce na f15, conforme o diff fornecido de `app/escala/utils.py:2493`. Comparação executável com a f14 [nao verificado].

## 3. Migração que não aplica — F2

Os 26 vermelhos compartilham a fixture `_Cenario`, diretamente ou por herança. O colaborador da pergunta materializada tem cadastro 19–07, duração padrão60, entrada plantada às 19h e saída às 07h do dia seguinte. Faltam as duas batidas da pausa. `app/chamados/tests/test_plantio_noturno_mais1.py:48-56`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-84`, `app/escala/models.py:107-109,928-930`.

A cadeia causal dedutível é:

1. A f15 reconhece a falta dos dois marcos da duração e lavra um furo no dia de destino. `app/ponto/services/cartorio.py:1690-1713`.
2. A migração vincula a pergunta materializada ao dia correto. `app/chamados/services/fio.py:1369-1378`.
3. A pergunta encontra um dia acusador. A concordância da resposta com a luz exige também veredito coerente. `app/chamados/juizes.py:1572,1622-1634`.
4. `_descarimbados` consulta `pergunta_viva` nos dias velho e novo. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:477-500`.
5. O comando veta a aplicação quando `desc`, `delta` ou `erros` são positivos, faz rollback e deixa de criar o JSON. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:250-283`.

O DRY é especialmente esclarecedor. Passou pelas afirmações de três candidatas e três migrações tentadas. Falhou em `descarimbaria=0`. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:136-144`.

O veto compatível com essa cadeia é `descarimbaria >= 1`. O texto integral do veto, o valor exato, o delta e eventual exceção adicional estão [nao verificado]. Os três `ValueError` do anexo acontecem posteriormente, ao tentar encontrar o JSON de reversão inexistente. `app/chamados/tests/test_e1_v15f.py:222,250,263`.

### O veto deve permanecer

O aval PERGUNTA-RESPONDIDA-E-MARCO-ACESO exige explicitamente veredito que não acusa para a morte pela resposta concordante. Há selos que cobram essa condição. `app/docs/PROMPTS.md:1442,1445`, `app/chamados/tests/test_bug117_marco_no_espelho.py:145-153`, `app/chamados/tests/test_pergunta_respondida_e_marco_aceso.py:62-63`.

**Cura F2:** montar no `c_mat` a pausa efetivamente batida, por exemplo S00:00/E01:00, além das duas pontas já existentes. Assim a fixture volta a testar uma migração para destino limpo. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:53-84`.

O controle complementar deve conservar o caso com duas batidas e exigir o veto, e usar quatro batidas para exigir `descarimbaria=0`, `modo=APLICADO` e arquivo de reversão. A proteção é a mesma para produção. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:263-283`.

Ocorrências reais da migração com esse veto [nao verificado].

## 4. Cartório, protestos e O222 — G1

Os nove testes utilizam um produtor real de cadastro e DNA. A escala é 5x2, 08–17, sem janela de intervalo, com nominal persistido de 60 e flag falsa. O `save` deriva o modo duração. `app/ponto/tests/test_bateria_lavratura.py:448-465`, `app/escala/models.py:107-109,928-930`, `app/ponto/management/commands/gerar_celulas.py:95-112`.

O dia de controle E08/S17 tem previsto `540−60=480`, presença factual540 e duas batidas internas faltantes. A L-031 manda perguntar pela pausa pré-assinalada e o contrato da f15 estende o caso à marca verdadeira. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`, `x_2_contrato.md`, §4, item 9.

Portanto, **a pergunta nova é legítima nesses dias**. O cartório injeta os dois marcos faltantes na classificação, preservando as lâmpadas externas efetivamente acesas. Surge `FURO_PARCIAL` e veredito `furo`. `app/ponto/juiz_batida.py:784-799`, `app/ponto/services/cartorio.py:1690-1713`, `app/ponto/supra_juiz.py:468-478`, `app/escala/models.py:1769-1770`.

As contas dos contadores são:

- O222, quatro releituras, sendo uma do dia 23 originalmente sem batida e três dos dias 21, 22 e 24 com pausa faltante. `app/ponto/tests/test_bateria_lavratura.py:1169-1174,1214`.
- K2, dois protestos dos dias 21 e 24. O admin do dia 22 mantém a coluna vazia. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:83-89`.
- K3, três protestos, sendo dois novos e um congelado pelo admin. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:91-95`.
- DRY K3, classificação `FURO_PARCIAL` e contador1 pela coluna vigente do admin. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:194-215`, `app/ponto/services/cartorio.py:1216-1224`.

As releituras adicionais decorrem de dias adicionais alcançados pela emissão. O contador da falta escalar tem deduplicação por dia e ato. `app/ponto/services/cartorio.py:1204-1207,2177-2179,2279-2285`.

Para conservar a finalidade original dos nove REDs, a melhor atualização da fixture é declarar janela12–13 e bater S12/E13 nos dias que devem representar jornadas completas. A conta desses dias passa a ser P=T=`240+240=480`. Os dias propositalmente incompletos continuam discriminando O222, a precedência administrativa e o contador. `app/ponto/tests/test_bateria_lavratura.py:448-465,1169-1174`, `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:69-107`, `app/ponto/portas/celula.py:1693-1703`.

### R2 — A pergunta legítima pode indevidamente segurar a folha

A L-033 determina que um dia com entrada e saída batidas, cujo único furo seja a pausa, é pagável. A pergunta ao colaborador continua aberta. `app/docs/LEIS.md:83`.

O leitor `_furo_so_da_pausa` exige pelo menos uma lâmpada posicional apagada. Na nova classe escalar, as duas lâmpadas externas estão acesas e as faltas estão em `marcos_intervalo_faltantes`. Consequentemente, `apagadas=[]` e a isenção retorna falso. `app/folha/export.py:1327-1335`, `app/ponto/services/cartorio.py:1710-1713`.

O veredito acusador segue então para a retenção por `espelho_furo`. `app/folha/export.py:1353,1424-1429,1482-1486`.

**Cura na origem:** fazer o juiz da pausa entregar, na leitura da ata lavrada, a identidade das faltas escalares. `_furo_so_da_pausa` deve consumir essa resposta, preservando as recusas de ponta externa aberta, dúvida e desalinhamento. `app/ponto/juiz_batida.py:576-582`, `app/folha/export.py:1327-1335`.

**RED:** cadastro07–16, duração60, ambas as flags, E07/S16. P480/T480/I0, duas perguntas legitimamente abertas, `FURO_PARCIAL` somente da pausa e export pagável. Controle com ponta externa faltante continua retido. `app/docs/LEIS.md:82-83`, `app/folha/tests/test_furo_so_intervalo_nao_retem.py`.

**Grava dinheiro errado?** A falha comprovada pelo caminho de código é retenção indevida de pagamento, inclusive a exclusão pelo classificador do export. Dinheiro efetivamente gravado ou exportado errado [nao verificado]. `app/folha/export.py:1096-1102,1427-1429,1482-1486`.

**Já existia na f14?** A falta escalar lavrada é criação da f15. O leitor antigo da L-033 permaneceu restrito às lâmpadas posicionais. `x_4_diff_producao.patch`, alteração de `app/ponto/services/cartorio.py:1690-1713`, `app/folha/export.py:1327-1335`. Reprodução comparativa da f14 [nao verificado].

**Punição:** há alteração de veredito, protesto, chamado, push e retenção. Plantio de batida depende de resposta e anuência. Advertência disciplinar ou falta aprovada decorrente dessas perguntas na produção [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:786-807`, `app/chamados/services/materializacao.py:1546-1557`.

## 5. Teto temporal — C3

A emissão da pausa por duração tem teto de produção.

O único chamador de produção que fornece `batidas_para_perguntas` está no cartório. Ele exige `_turno_encerrado(data)` antes de consultar o juiz. `app/ponto/services/cartorio.py:1690-1701`.

Esse predicado utiliza `dias_encerrados`, que verifica turno vivo e instante de fim previsto, inclusive na virada da meia-noite. `app/ponto/services/cartorio.py:1336-1342`, `app/ponto/turnos.py:2074-2092,2127-2140`.

Ainda exige duas pontas com testemunha unívoca, ausência de órfãs, dispensas e pendências. `app/ponto/juiz_batida.py:276-295,784-799`.

O acusador estático encontrou a consulta de `PerguntaDisputa` e os campos de marcos faltantes dentro do juiz. A consulta trata validação existente. A emissão passa pela lavra do cartório. `app/ponto/juiz_batida.py:540-548`, `app/ponto/tests/test_contract_teto_temporal.py:19-25`.

Registrar em `app/ponto/tests/test_contract_teto_temporal.py:27`, dentro de `EXEMPT`:

```python
# Consulta de validacao existente. A declaracao escalar emitivel exige
# par fechado e _turno_encerrado no cartorio (teto por instante).
"ponto/juiz_batida.py",
```

RED adicional pela porta do cartório, turno 19–07, julgamento antes e depois das 07h, com controle de turno ainda aberto. `app/ponto/services/cartorio.py:1690-1701`.

Emissão efetiva antes do encerramento [nao verificado].

## 6. Outros gabaritos financeiros

### G2 — O previsto do PDF confirma 55h

O cadastro é 07–19, 12x36, com cinco dias de trabalho e duração padrão60. O `minutos_jornada=480` é deliberadamente diferente do previsto obtido dos marcos. `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:36-58`, `app/escala/models.py:109,928-930`.

Pela L-024, L-032 e pelo corte do turno curto:

**5 × (720−60) / 60 = 55 horas.**

O PDF deve afirmar 55h, preservar o confronto com 40h provenientes do campo `minutos_jornada` e ler o saldo pela mesma fonte. `app/docs/LEIS.md:75,82`, `app/docs/CORTES.md:719`, `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:56-60`.

Os demais valores:

- B6, cadastro21–03, duração60, E21/S03. P300, T300, I0, noturno300 de relógio e 342,86 legais. F2 tem HE0. F11r em dobra tem HE100300, toda noturna. `app/ponto/tests/test_o280_bateria_da_lei.py:1182-1185,1384-1390,1757-1763`, `app/docs/LEIS.md:82,85`, `app/docs/CORTES.md:719`.
- I26, D12F e N12S passam a P660=`720−60`. COM7 conserva P525=`600−75`. `app/ponto/tests/test_o280_bateria_da_lei.py:1238-1250,5674-5676`.
- Isento, P480=`540−60`, uma batida e realizado0. Órfãs, P480 pela mesma conta cadastral, realizado1180=`22:50−03:10` sob L-084. `app/ponto/tests/test_bateria_lavratura.py:633-645,811-819`.
- B-I28, P660 e P0 na folga seguinte. E18:51/S07:04, E07:32/S07:43. A base do primeiro par, pela janela e duração, é `720−60=660`. A cauda de 11 minutos pertence à discussão explicitamente pinada da L-097, cujo devido de HE é zero. O restante do gabarito de trabalhado precisa respeitar a decisão sobre essa cauda e a pendência multipar de R1. `app/ponto/tests/test_o280_bateria_da_lei.py:5125-5147,5240-5274`, `app/docs/LEIS.md:117`.

### F3 — Declarado zero no feriado

O teste do feriado consulta o declarado antes de `_batidas` montar a célula com DNA v1 sem modo de intervalo. Até esse ponto, o cadastro07–15 possui duração padrão60, logo P420=`480−60` e declarado60. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:231-247,323-328`.

A cura que preserva a finalidade discriminante é deslocar a asserção para depois da montagem da célula histórica. Com DNA v1 sem modo, o declarado permanece zero e a valoração conserva a classe histórica. `app/ponto/juiz_batida.py:298-307,951-957`.

O teste pode então continuar cobrando a retirada dos 60 minutos de suprimido da dobra integral de 540, obtendo HE100480. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:329-333`, `app/docs/PROMPTS.md:2956`.

### G3 — HE do crédito em feriado

Cadastro07–16, intervalo60. Batidas E07/S17, E18/E18:10, com crédito fechado10 e gozo60 ent

[truncado em 20000 de 30901 caracteres]

## 19/12 11:06 · sessao fbd84fa04cbb · - · - · origem=Ronald (tmux)

**Cartório — 9 G e 1 C, com regressão adicional na retenção da folha.**

Os nove testes de cartório usam cadastro real 5x2, 08–17, sem janela declarada. O modo duração é derivado pelo `save`, com nominal persistido de 60 minutos e flag falsa. O DNA vem do produtor real. `app/ponto/tests/test_bateria_lavratura.py:448-465`, `app/escala/models.py:107-109,928`, `app/ponto/management/commands/gerar_celulas.py:95-112`.

A L-031 manda perguntar para flag falsa, e o contrato x2 item 9 estende a pergunta à marca verdadeira. Pela L-032 e pelo corte de turno curto, P = 540−60 = 480. A presença lavrada pelas duas batidas continua 540. As duas faltas escalares entram no classificador, gerando `FURO_PARCIAL` e veredito `furo`. `app/docs/LEIS.md:79-83`, `app/docs/CORTES.md:719`, `app/ponto/services/cartorio.py:1690-1712`, `app/ponto/supra_juiz.py:468-478`, `app/escala/models.py:1769-1770`.

- O222 `test_O222_o_furo_ja_sai_cobrado_na_PRIMEIRA_passada` — G, 4 releituras = dia 23 sem batida + três dias com pausa não batida. `test_bateria_lavratura.py:1214`.
- `test_MORDE_os_dias_batidos_sao_ponto_fixo_na_PRIMEIRA_passada` — G, dias 21/22/24 = (`furo`, [`FURO_PARCIAL`], 540). `test_bateria_lavratura.py:1285`.
- `test_RED1_K2_primeira_passada` — G, 2 releituras e 2 protestos dos dias 21/24, admin22 coluna vazia. `test_a_tela_v18_protestos_gravado.py:76,98`.
- `test_RED1_K2_com_releitura` — G, 2 protestos dos dias 21/24. `:87,101`.
- `test_RED1_K3_primeira_passada` — G, 2 releituras dos dias 21/24, 3 protestos = 2 novos + 1 congelado admin22. `:76,104`.
- `test_RED1_K3_com_releitura` — G, `cods[22]=[FURO_PARCIAL]`. `:93,107`.
- `test_K1_cartorio_furo_que_vira_cobrado_na_releitura_nao_conta` — G, 3 protestos dos dias 21/22/24, dia 23 cobrado sem protesto. `:119`.
- `test_P1_segundo_ato_sem_forcar_nao_conta_dia_pulado` — G, primeiro ato 3 protestos = 2 novos + 1 congelado. Segundo ato deve contar zero pelo contrato de idempotência, execução da asserção [nao verificado]. `:127-129`.
- `test_DRY_K3_le_a_coluna_vigente_e_nao_grava` — G, `cods[22]=[FURO_PARCIAL]`, contador continua 1 pela coluna congelada. `:213-215`.

Para preservar os REDs originais, declarar janela 12–13 e bater S12/E13 nos dias completos, inclusive admin22 em K3. P=T=(12−8+17−13)×60=480. K2 mantém somente E08 no dia admin, e O222 mantém dia 23 totalmente sem batida. A propriedade do contador e precedência do admin permanece testável. `app/ponto/services/cartorio.py:1204-1224`, `app/ponto/portas/celula.py:1693-1703`.

**R adicional L-033.** A pergunta da pausa pode reter indevidamente o pagamento. `folha/export.py:1327-1335` exige lâmpada de pausa apagada, embora a falta escalar seja publicada em chave separada e as duas lâmpadas externas estejam acesas. A isenção falha, conduzindo a `espelho_furo` e colaborador fora do export. `app/folha/export.py:1424-1429,1482-1486,1096-1102`. Cura na resposta de leitura do juiz da pausa e seu consumo em `_furo_so_da_pausa`. RED com cadastro 07–16, pausa duração60, duas flags, E07/S16, pergunta viva, P/T480 e folha liberada. L-033 `app/docs/LEIS.md:83`. A classe escalar de falta nasceu na f15 conforme x4; ocorrência e dinheiro efetivamente exportado [nao verificado].

As perguntas e chamados novos são legítimos nesse cadastro. A sanção disciplinar efetiva permanece [nao verificado]. Plantio exige anuência e resposta humana, `app/chamados/services/materializacao.py:1546-1557`. Há opção humana `FALTA_DIA`, que pode gerar ausência aprovada, `app/chamados/catalogo/perguntas.py:124-136`, `app/chamados/services/materializacao.py:1266`. A simples emissão não demonstra essa escolha.

**C teto temporal.** Registrar em `EXEMPT`, `app/ponto/tests/test_contract_teto_temporal.py:26`, `ponto/juiz_batida.py`, com justificativa nominal: consulta `PerguntaDisputa` em `:540-548`, não emite. A falta escalar exige duas pontas com testemunha unívoca (`:276-295,784-799`) e seu único chamador com `batidas_para_perguntas` verifica `_turno_encerrado(data)` (`app/ponto/services/cartorio.py:1336-1342,1690-1701`), que exige ausência de turno vivo e fim previsto atingido (`app/ponto/turnos.py:2074-2092,2127-2140`). RED noturno antes/depois do fim previsto. Não há prova de emissão em turno aberto no dado fornecido.

## 19/12 11:06 · sessao ba00f8540419 · - · - · origem=Ronald (tmux)

**Financeiro: 18 testes.** Classificação por causa imediata, com uma regressão de produção adicional demonstrável pela leitura. [nao verificado]

- **F — 8 testes:** I26-A1/A4/F1/F2/F3, DNA, O73, pontualidade no lote. A bateria, DNA e O73 chamam o motor sem alimentar `celulas_alimentadas`; o juiz então conserva a valoração histórica, embora o previsto já seja líquido. O lote fabrica o período bruto sem decisão de intervalo. `app/ponto/tests/test_o280_bateria_da_lei.py:129-160`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:76-89`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:35-49,109-120`, `app/ponto/juiz_batida.py:951-960`.
- **R — 1 teste:** B-I27f plantão. O desconto do previsto alcança plantão, mas sua família financeira fica expressamente fora do recorte. Previsto 1380 contra trabalhado 1410 apaga atraso30; pela conservação exigida, P1440/T1410/A30. `app/ponto/juiz_batida.py:295-307,949-950`, `app/ponto/motor_calculo_v2.py:2242-2246,3961-3989`.
- **G — 8 testes:** previstos da bateria (2), F2/F11r (2), I26, B-I28, PDF e HE f13. [nao verificado]
- **F — 1 teste:** declarado zero no feriado. A asserção precede a construção da célula DNA v1 sem modo, a qual faria o declarado voltar a zero. Mover a asserção para depois da fixture preserva a discriminação pretendida. Antes dela, P480−60=420 e declarado60 são devidos. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:231-247,323-333`.

**Contas da pontualidade:** L-032 e intervalo de duração acima de quatro horas exigem desconto também do trabalhado. `app/docs/LEIS.md:82,113`, `app/docs/CORTES.md:719`.

| Caso | Conta devida |
|---|---|
| I26-A1 | P660, T680−60=620, A40 |
| I26-A4 | P660, T600−60=540, S120 |
| I26-F1 | P660, T705−60=645, A15 |
| I26-F2 | P660, T690−60=630, S30 |
| I26-F3 | P660, T696−60=636, A12/S12 |
| DNA | P660, T600−60=540, A120 pelo DNA congelado 07–19 |
| O73 | P420, T445−60=385, A30, saída 5 tolerada |
| Lote | P480, T480−60=420, A60=1h |

`app/ponto/tests/test_o280_bateria_da_lei.py:5684-5685,5720-5721,5913-5932`, `app/ponto/tests/test_motor_dna.py:41-53`, `app/ponto/tests/test_o73_volta_do_intervalo.py:46-49,67-69`, `app/ponto/tests/test_lote_de_celulas_nao_troca_de_colaborador.py:95-96,109-120`.

**Regressão de produção no casamento P/T:** folha e espelho alimentam as células, porém esmeril carrega células e omite a alimentação ao calcular, contaminando seus indicadores A1/A6. Além disso, a conservação financeira por múltiplos pares, ata recusada, L-084, evidência interna inconclusiva e F7c independe dessa omissão. O produtor de previsto desconhece todas essas recusas. `app/ponto/services/fechamento.py:987,400-418`, `app/ponto/services/espelho.py:1191,1214-1219`, `app/ponto/services/esmeril_espelho.py:122-134,193-226`, `app/ponto/juiz_batida.py:295-307,355,970-975,879-892`.

RED integral proposto: B6, 21–03, E21/S22/E23/S03, gozo reconhecido60. O ramo reservado F7c conserva T360, I0. A f15 reduz P a300, o que permitiria HE60 indevida. Pela regra T300/I0/HE0. A diferença de HE é nova, enquanto o T bruto pertence à herança F7c. Corrigir no juiz de intervalo e no casamento da fonte prevista, respeitando o recorte de conservação. `app/ponto/juiz_batida.py:355,833-849`, `app/ponto/motor_calculo_v2.py:2163-2178`, `app/docs/LEIS.md:82`. Execução desse RED [nao verificado].

Outro RED L-084 proposto para ciclo comercial 08–17, duração60, E13/S17/E17:30/S23. Se atribuída à mesma jornada e reconhecida a pausa30, T570/I30 em ambas versões, mas HE30 vira HE60 pela troca do limite 540 por 480+30. Viola o aval de conservação da main para L-084. `app/docs/PROMPTS.md:3996`, `app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:3851-3867`. Execução [nao verificado]. Perfil divergente é possível pelo juiz, mas os leitores declaram o ramo `parametros=` morto. `app/ponto/juiz_batida.py:876-877`, `app/core/configuracao_efeito.py:57`.

O erro alcança rubricas graváveis no fechamento e DiaPago. `app/ponto/services/fechamento.py:1217-1218,1268-1269,1422-1429`, `app/ponto/services/dia_pago.py:204-209,296`. Incidência e dinheiro efetivamente gravado/exportado [nao verificado].

**Gabaritos pela regra:**

- Bateria lavratura, órfãs e isento: P540−60=480. Órfãs 03:10–22:50, realizado1180 preservado pela L-084. Isento com uma E08:05, realizado0. `app/ponto/tests/test_bateria_lavratura.py:448-481,633-645,811-819`.
- F2/F11r: P360−60=300, E21/S03, T300, I0, noturno300 relógio/342,86 reduzido, abatimento pelo diurno; F2 HE0 e F11r HE100300, noturna300. Alimentar a autoridade para os valores seguintes à primeira asserção. `app/ponto/tests/test_o280_bateria_da_lei.py:1182-1185,1384-1390,1757-1763`, `app/docs/CORTES.md:719`.
- Previsto I26: COM7 600−75=525; D12F/N12S 720−60=660. `app/ponto/tests/test_o280_bateria_da_lei.py:1238-1250,5674-5676`.
- B-I28: P660, dia seguinte P0. Lei da cauda: E18:51/S07:04 e E07:32/S07:43, T(720+4−60)+11=675, I0, HE0 mediante atribuição da pausa ao primeiro turno. O teste é um gêmeo medido que afirma HE11, associado a um PINADO HE0 pela lei; conservar o mecanismo de teste e certificar separadamente a pausa, pois a composição multipar continua recusada. `app/ponto/tests/test_o280_bateria_da_lei.py:5125-5147,5240-5274`, `app/docs/LEIS.md:117`.
- PDF: cinco dias de 07–19, P=5×(720−60)/60=55 h. `app/relatorios/tests/test_pdf_previsto_pelo_juiz.py:36-58`.
- HE f13: E07/S17 + crédito18–18:10, gozo60, I0, HE100 feriado600+10=610, portador `(10,0,10,10,0,0,True)`. Dia comum conserva portador zero e HE50 paga120=600−480. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`, `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:154`.

A duração60 vem do cadastro, inclusive quando omitida na construção do objeto, e `save()` deriva o modo duração na falta de janela. `app/escala/models.py:109,928-931`. A reprodução direta da f14 permanece [nao verificado], embora sua volta verde tenha sido informada e o anexo x2 registre o previsto bruto nessa versão.

## 19/12 11:05 · sessao 72042ddb0133 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, suite e mutantes | onde: app/ponto/motor_calculo_v2.py:2031

## 1. Cura construída

A publicação das sete contribuições financeiras no portador passou para `_escrever_dobra_do_dia`. A reapuração repassa os argumentos sob o juízo existente. `app/ponto/motor_calculo_v2.py:2031,2058-2066,2200-2203`.

| Decisão | Conferência por leitura |
|---|---|
| D1 | Publicação concentrada no escritor único. `motor_calculo_v2.py:2058-2065` |
| D2 | Mesmas somas, preservada a ordem relativa ao consumo do intervalo e à escrita das noturnas. `motor_calculo_v2.py:3119-3122` |
| D3 | Chamada guardada pelo juízo, total acumulado exclusivamente sobre as parcelas. `motor_calculo_v2.py:2057,2200-2202` |
| D4 | Escritas da dobra concentradas nas linhas 2054 e 2062. Os demais sítios são resets. `motor_calculo_v2.py:1683,2115,3435,3786` |

A equivalência financeira executada permanece [nao verificado].

## 2. Ordem das escritas

| Antes — base | Depois — cópia |
|---|---|
| Valorar intervalo e noturnas das parcelas, `3101-3107` | Valorar intervalo e noturnas das parcelas, `3111-3117` |
| Escrever dobra das parcelas, `2192` | Escrever dobra das parcelas, `2202` |
| Reapurar HE por par pago, `2196-2199` | Publicar créditos no portador, `2058-2065` |
| Publicar créditos no portador, `3110-3117` | Reapurar HE por par pago, `2206-2209` |
| Consumir intervalo do portador, `3118` | Consumir intervalo do portador, `3120` |
| Escrever noturnas do portador, `3120` | Escrever noturnas do portador, `3122` |

Referências da tabela em `app/ponto/motor_calculo_v2.py`.

A antecipação da publicação atravessa somente a reapuração dos pares pagos. `_pagos_dia` seleciona períodos fechados, `_creditos` contém os períodos calculados para crédito e `_portador` é um período aberto. A reapuração escreve sobre `pagos` e consulta dos créditos o déficit de intrajornada. Portanto, por leitura, as contribuições creditadas permanecem iguais nesse deslocamento. `app/ponto/motor_calculo_v2.py:3043-3044,3070-3077,2206-2209`.

## 3. Gabaritos pela regra

| Rubrica | B1 existente | Dois créditos |
|---|---:|---:|
| Trabalhado | 390 | 375 |
| Intra indenizada | 45 | 30 |
| HE100 paga | 255 | 270 |
| HE100 creditada | 90 | 75 |
| HE100 feriado do dia | **345** | **345** |
| HE100 noturna | 90 | 75 |

`app/ponto/tests/test_intervalo_regressoes_f15.py:21-61`, `app/ponto/motor_calculo_v2.py:782-819`.

O novo teste atua na fronteira financeira com parcelas já julgadas. Essa escolha decorre da guarda de composição insegura quando existe mais de um turno aberto e inexiste borda posicional. `app/ponto/juiz_batida.py:1088`, `app/ponto/turnos.py:659`.

A conta verifica separadamente os créditos de 45 e 30 minutos, os 75 publicados no portador, o total retornado pelo escritor e a soma publicada do dia de 345 minutos. `app/ponto/tests/test_intervalo_regressoes_f15.py:43-61`.

## 4. Demais selos

Pelos predicados estruturais conferidos, nenhuma segunda acusação à publicação da f15 foi identificada.

| Selo | Objeto fiscalizado |
|---|---|
| `app/ponto/tests/test_ramo2b_c2_base_da_he.py:546-641` | Escrita dos dois campos da base da HE. |
| `app/ponto/tests/test_noturno_sitio_unico.py:29-158` | Escritor dos minutos noturnos legais e de relógio. |
| `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:129-148` | Delegação do cálculo do split à função compartilhada. |
| `app/ponto/tests/test_contract_juiz_batida.py:145,282,386` | Censo das portas e impressões de minutos trabalhados. |
| `app/ponto/tests/test_s5b_porta_unica.py:147-155` | Unicidade do carimbo. |
| `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:65-85` | Chamadas ao juiz e contadores do pareamento. |
| `app/ponto/tests/test_bug100_intra_da_autoridade.py:151-174` | Ausência do juiz paralelo e do pareamento por tipo. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156-208` | Autoridade do cadastro e do piso. |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:72-79` | Hash dos corpos dos motores partidos. |
| `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:23-33` | Leituras dos campos de jornada declarados lixo. |

O L-086 identifica precisamente o `setattr` registrado no anexo x_1. A cura mantém as duas escritas não nulas dentro do escopo reconhecido por `_dentro_do_escritor`. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:213-261`.

Resultado executado dos selos [nao verificado].

## 5. Diff

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
@@ -2030,3 +2030,3 @@
-    def _escrever_dobra_do_dia(self, periodos, *, reapuracao=False):
+    def _escrever_dobra_do_dia(self, periodos, *, reapuracao=False, portador=None, creditos=()):
@@ -2037,2 +2037,4 @@
         anterior: o comercial passa o par por `calcular_periodo` e por `calcular_mes`, e nao subtrai duas vezes.
+        Na composicao aberta, publica a contribuicao dos creditos no portador. O total continua sendo
+        o das parcelas valoradas, pois o portador representa os creditos na publicacao do dia.
         """
@@ -2055,2 +2057,10 @@
             total += he
+        if portador is not None:
+            portador.minutos_extra = sum(p.minutos_extra for p in creditos)
+            portador.minutos_extra_50 = sum(p.minutos_extra_50 for p in creditos)
+            portador.minutos_extra_100 = sum(p.minutos_extra_100 for p in creditos)
+            portador.minutos_extra_100_feriado = sum(p.minutos_extra_100_feriado for p in creditos)
+            portador.minutos_extra_50_noturna = sum(p.minutos_extra_50_noturna for p in creditos)
+            portador.minutos_extra_100_noturna = sum(p.minutos_extra_100_noturna for p in creditos)
+            portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
         return total
@@ -2183,3 +2193,3 @@
-    def _reapurar_he_das_parcelas(self, pagos, creditos, dia):
+    def _reapurar_he_das_parcelas(self, pagos, creditos, dia, *, portador=None):
@@ -2191,3 +2201,3 @@
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
-            self._escrever_dobra_do_dia(partes, reapuracao=True)
+            self._escrever_dobra_do_dia(partes, reapuracao=True, portador=portador, creditos=creditos)
             dobra = True
@@ -3108,11 +3118,3 @@
                         if not _comercial:
-                            dobra_reapurada = self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a)
-                            if dobra_reapurada:
-                                # O escritor da dobra já valorou cada crédito, inclusive o split.
-                                # Publicar a contribuição na mesma peça que recebe o trabalhado.
-                                for campo in ('minutos_extra', 'minutos_extra_50', 'minutos_extra_100',
-                                              'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
-                                              'minutos_extra_100_noturna'):
-                                    setattr(_portador, campo, sum(getattr(p, campo) for p in _creditos))
-                                _portador.hora_extra_100 = any(p.hora_extra_100 for p in _creditos)
+                            self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a, portador=_portador)
                         self._consumir_intervalo(_portador, None, None, None, (),
```

```diff
diff --git a/app/ponto/tests/test_intervalo_regressoes_f15.py b/app/ponto/tests/test_intervalo_regressoes_f15.py
@@ -7,2 +7,3 @@
 from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
+from ponto.motor_calculo_v2 import Motor12x36, PeriodoCalculo
@@ -10,3 +11,3 @@
-from ponto.tests.test_intervalo_nucleo_f2 import DIA
+from ponto.tests.test_intervalo_nucleo_f2 import DIA, instante
@@ -41,2 +42,22 @@
+    def test_b1_dobra_de_dois_creditos_contada_uma_vez(self):
+        # Parcelas já julgadas no mesmo dia: 300 diurnos pagos + 45 e 30
+        # noturnos creditados, dois gozos de 15 e déficit 30 no último crédito.
+        # Pela regra da dobra, os 30 saem dos diurnos: 270 + 45 + 30 = 345.
+        # O portador recebe 75 de HE100, todos noturnos. No dia, 270 + 75 = 345.
+        motor = Motor12x36(feriados={DIA}, prorrogacao_noturna_pos5h=False)
+        pago = PeriodoCalculo(instante('17:00'), instante('22:00'), minutos_trabalhados=300)
+        primeiro = PeriodoCalculo(instante('22:15'), instante('23:00'), minutos_trabalhados=45)
+        segundo = PeriodoCalculo(instante('23:15'), instante('23:45'), minutos_trabalhados=30,
+                                 minutos_intrajornada_indenizada=30)
+        portador = PeriodoCalculo(instante('22:15'), None, turno_aberto=True)
+
+        total = motor._escrever_dobra_do_dia(
+            [pago, primeiro, segundo], reapuracao=True, portador=portador, creditos=[primeiro, segundo])
+
+        for p, he, noturna in ((pago, 270, 0), (primeiro, 45, 45), (segundo, 30, 30), (portador, 75, 75)):
+            f13.IntervaloHEParcelaF13Test.conferir_he(self, p, 0, he, feriado=he, not100=noturna)
+        self.assertEqual(total, 345)
+        self.assertEqual(sum(p.minutos_extra_100_feriado for p in (pago, portador)), 345)
+
```

## 6. Mutantes para o RED-CERTO

### M1 — Portador sem publicação

`app/ponto/motor_calculo_v2.py:2058-2065`.

```diff
-        if portador is not None:
-            portador.minutos_extra = sum(p.minutos_extra for p in creditos)
-            portador.minutos_extra_50 = sum(p.minutos_extra_50 for p in creditos)
-            portador.minutos_extra_100 = sum(p.minutos_extra_100 for p in creditos)
-            portador.minutos_extra_100_feriado = sum(p.minutos_extra_100_feriado for p in creditos)
-            portador.minutos_extra_50_noturna = sum(p.minutos_extra_50_noturna for p in creditos)
-            portador.minutos_extra_100_noturna = sum(p.minutos_extra_100_noturna for p in creditos)
-            portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
         return total
```

Falhas esperadas:

- B1 existente recebe zero no portador, onde espera 90. `app/ponto/tests/test_intervalo_regressoes_f15.py:32-33`.
- B1 com dois créditos recebe zero no portador, onde espera 75. `app/ponto/tests/test_intervalo_regressoes_f15.py:58-59`.

Execução [nao verificado].

### M2 — Crédito somado duas vezes

`app/ponto/motor_calculo_v2.py:2065-2066`.

```diff
             portador.hora_extra_100 = any(p.hora_extra_100 for p in creditos)
+            total += portador.minutos_extra_100_feriado
         return total
```

O retorno passa de 345 para 420 minutos, devendo morrer na asserção do total. `app/ponto/tests/test_intervalo_regressoes_f15.py:60`.

Execução [nao verificado].

### M3 — `setattr` de volta ao laço

`app/ponto/motor_calculo_v2.py:3119`.

```diff
-                            self._reapurar_he_das_parcelas(_pagos_dia, _creditos, _d_a, portador=_portador)
+                            dobra_reapurada = self._reapurar_he_das_parcelas(
+                                _pagos_dia, _creditos, _d_a, portador=_portador)
+                            if dobra_reapurada:
+                                for campo in ('minutos_extra', 'minutos_extra_50', 'minutos_extra_100',
+                                              'minutos_extra_100_feriado', 'minutos_extra_50_noturna',
+                                              'minutos_extra_100_noturna'):
+                                    setattr(_portador, campo, sum(getattr(p, campo) for p in _creditos))
+                                _portador.hora_extra_100 = any(p.hora_extra_100 for p in _creditos)
```

O mutante restaura o segundo escritor com as mesmas somas financeiras. O selo deve acusá-lo pela resolução do nome do campo no laço literal. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:232-261,385-386`.

Execução [nao verificado].

## 7. Estado da entrega

- HEAD conferido em `69c3e239720840a069d48f029ebab346ca2b7324`.
- Sintaxe AST dos dois arquivos conferida com `PYTHONDONTWRITEBYTECODE=1`. `app/ponto/motor_calculo_v2.py:2031`, `app/ponto/tests/test_intervalo_regressoes_f15.py:43`.
- `git diff --check` passou e o diff contém exclusivamente os dois arquivos autorizados. [nao verificado]
- Os nove REDs da base são os fornecidos no anexo x_1. Sua reprodução, o verde de B1, o RED do novo contrato de argumentos, a morte dos mutantes e a suíte inteira permanecem [nao verificado]. [nao verificado]
- Certificação pendente conforme o rito em `.claude/skills/codex-e-agentes/SKILL.md:22-23`.

**LEI-AKITA** — origem `MotorBase._escrever_dobra_do_dia`, testemunha do escritor único em `app/ponto/motor_calculo_v2.py:2054-2065`. RED em `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385`. Juízes novos = 0.

_4975 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
