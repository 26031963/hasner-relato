# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 12:40** · publicado em **18/12/2026 12:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 12:40 · sessao 65654ec4e4a5 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte de 950 testes e RED-CERTO | onde: app/ponto/services/efeito_mensal.py:95

## O317 f4 — causa e cura dos três vermelhos

### 1. `test_r5_vizinha_mantem_pedido_duravel`

O contexto autorizava o despacho tardio quando encontrava uma lavra de qualquer competência. Isso explica a lavra antecipada da vizinha observada no x_1.

A cura passa a consultar a chave completa `(empresa, colaborador, mês, ano)` pela prova existente no contexto do ato. O escritor mensal continua responsável pela conferência dos insumos e pela baixa do pedido. `app/ponto/services/efeito_mensal.py:83,95` · `app/ponto/portas/celula.py:1538,1550` · `app/ponto/services/fechamento.py:774,1060`

As asserções do R5 foram preservadas. O D6 continua exigindo baixa do pedido tardio no mesmo ato, com exatamente uma lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:231,1427`

### 2. `test_RED_mensal_da_celula_lavrado_sob_cerca`

O escritor já recebe `ato=contexto_da_lavra()`. A fixture passou a executar o contexto real sobre a mesma fila transacional simulada e a capturar o contexto pertencente ao efeito agendado. [nao verificado]

A asserção exige todos os argumentos anteriores, uma única chamada e a identidade do `ContextoDaLavra` daquele ato. `app/ponto/services/fechamento.py:2542` · `app/chamados/tests/test_e4b_c4v7_memoria.py:207,233,248`

### 3. `test_cerca_do_posto_retrata_e_julga_no_contexto_do_ato`

O x_1 apresenta atas idênticas, ambas com 540 minutos previstos. A fixture agora apresenta uma ata com zero minutos previstos e impressão vencida, exigindo julgamento inclusive pelo caminho `nunca_bateu`.

O teste exige a correção para **540 minutos previstos**, o chamado resolvido, pelo menos dois despachos e exatamente uma lavra mensal e diária. `app/ponto/services/cartorio.py:775,1477` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1606,1616`

A rota de produção liga a reavaliação do posto à retratação e ao julgamento pelo signal do chamado. Se a ata continuar incorreta após esse ajuste, o defeito será nessa rota de produção. Sua execução efetiva permanece **[nao verificado]**. `app/ponto/signals.py:333` · `app/ponto/services/geofence.py:452` · `app/chamados/signals.py:243`

## Quem mais produz pedido durável

A emissão está concentrada em `_emitir_pedido_recalculo`, por dois caminhos da regeneração. `app/ponto/portas/celula.py:413,420,1543`

| Produtor | Efeito da cura |
|---|---|
| Regeneração ordinária | Registra o pedido no contexto. Despacha imediatamente se sua chave já possui prova. `app/ponto/portas/celula.py:414,1550` |
| REGEN exportada | Conserva a baixa direta da chave confirmada. Os demais pedidos passam pela regra da chave específica. `app/ponto/portas/regen_exportada.py:299,304` |
| Alteração do vínculo, vigência, âncora, trabalho em feriado e correção retroativa | Recebem a cura pela porta comum de regeneração. `app/colaboradores/services/vinculo.py:357,943` · `app/escala/signals.py:73,125` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233` |
| Foto de folgas e regeneração por dia | Recebem a mesma regra quando produzem pedido durável. `app/escala/folgas.py:308` · `app/ponto/portas/celula.py:1299` |

As chamadas explicitamente futuras da escala automática, as regenerações com `recalculo=False` e as correções que fornecem `apos_julgar` seguem suas respectivas rotas existentes. A condição de emissão durável permanece em `app/ponto/portas/celula.py:281`. Chamadores em `app/escala/services/escala_auto_executor.py:107,147` · `app/colaboradores/services/vinculo.py:992` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/folgas.py:393,408`.

## Mutantes f4

Cada bloco é independente. Todos passaram em `git apply --check`. A morte por asserção será aferida pelo Code **[nao verificado]**.

### `f4_qualquer_pedido`

Restaura a causa da regressão. O R5 deve acusar a lavra antecipada da competência vizinha em `app/chamados/tests/test_o317_b1_lavra_unica.py:231`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,8 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        conn = transaction.get_connection()
+        return bool(self.confirmadas) or any(isinstance(e[1], _RegistroDaLavra) for e in conn.run_on_commit)
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_nunca_despacha`

Elimina o despacho de qualquer pedido tardio. O D6 deve acusar a ausência da baixa em `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,7 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        return False
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_ato_alheio`

Entrega ao escritor um contexto recém-criado. O teste mensal sob a cerca deve acusar a identidade incorreta do argumento em `app/chamados/tests/test_e4b_c4v7_memoria.py:250`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2535,11 +2535,11 @@
         return 'exportada'
     if competencia_trancada(empresa_id, mes, ano):
         return None
-    from ponto.services.efeito_mensal import contexto_da_lavra
+    from ponto.services.efeito_mensal import ContextoDaLavra
 
     _, barrados = recalcular_fechamento_mes(
         mes, ano, empresa_id=empresa_id, colaborador_ids=[colaborador.pk],
-        propagar_falha=True, retornar_barrados=True, ato=contexto_da_lavra())
+        propagar_falha=True, retornar_barrados=True, ato=ContextoDaLavra())
     return barrados.get(colaborador.pk)
 
 
```

Para a cerca do posto, o mutante D10b do x_2 continua aplicável. A testemunha é a contagem de lavras em `app/chamados/tests/test_o317_b1_lavra_unica.py:1620`.

## Mutantes do x_2 que deixaram de aplicar

Dos 16 blocos fornecidos, D3 e D6c precisaram ser refeitos devido à nova assinatura de `registrar_pedido`. Os outros 14 passaram individualmente em `git apply --check`.

### D3 refeito

Testemunha do rollback de savepoint. `app/chamados/tests/test_o317_b1_lavra_unica.py:922`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -90,7 +90,7 @@
         return self.confirmadas.get(chave)
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk, chave):
         self._registrar(_PedidoDoAto(pk))
```

### D6c refeito

Testemunha do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1547,7 +1547,7 @@
             baixar_pedido_recalculo(evento, agora)
         else:
             eventos.append(evento)
-            if contexto_da_lavra().registrar_pedido(evento.pk, chave):
+            if contexto_da_lavra().registrar_pedido(evento.pk, chave) and False:
                 from ponto.services.fechamento import recalcular_por_evento
 
                 recalcular_por_evento(colaborador, evento.data, motivo=motivo, serializar=True)
```

## Entrega

AST dos quatro arquivos alterados e `git diff --check` passaram. Os três mutantes f4 e os dois blocos refeitos passaram individualmente na verificação de aplicabilidade. Suíte, RED por asserção, morte dos mutantes e igualdade financeira **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=`ponto/services/efeito_mensal.py:95`, testemunha=competência confirmada no contexto, RED=`test_r5_vizinha_mantem_pedido_duravel`, quem-mais-le=`ponto/portas/celula.py:1550`, `ponto/services/fechamento.py:1060`, juizes novos=0, padrao=escritor único.

**Perguntas de lei: 0.**

## 18/12 12:35 · sessao e645d12c2bfc · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**RESUMO: achado | proximo: Code rodar RED-CERTO, suíte e mutantes | onde: [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:1)** [nao verificado]

Construção c70 entregue, com os 21 vermelhos de x_1 documentados.

Três mutantes preparados:

- `c70_b_i28_sem_relato_do_par` — suprime a linha CxR da cauda.
- `c70_b_o272b_sem_releitura` — elimina a segunda publicação CxR.
- `c70_c62_heranca_reescreve_bordas` — reintroduz a mistura de bordas pela herança.

Os três passaram em `git apply --check`. [Diffs e RED esperado](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:67).

**Achado:** três casos L-084 conservam divergências da grade do espelho. As contas e expectativas estão registradas no [laudo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:15).

Sintaxe, censo estático e hashes conferidos. Suíte, mypy, morte dos mutantes, aplicabilidade exata dos mutantes c69 e impacto na frota [nao verificado]. [nao verificado]

## 18/12 12:32 · sessao d719e0acc94e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/ponto/turnos.py:1440-1457

```python
# MOTOR-LE-O-TURNO — MOTOR-REDUZ-1812-1135.
# Executar pelo shell Django da sombra.
# Execucao e tempo de processamento [nao verificado].

import datetime as dt
import json
import linecache
import logging
import sys
from collections import Counter, defaultdict
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core import feriados as FER
from escala.alimentacao import vinculo_do_dia_carregado
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from escala.servico_jornada import turno_cruza_meia_noite
from folha.export import (
    competencia_entregue,
    eventos_do_fechamento_da_competencia,
)
from ponto import turnos as T, janela_he as J, janelas
from ponto import motor_calculo_v2 as MV
from ponto.models import Batida, DecisaoHE
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as H
from ponto.services.veredito_celula import _marcos_do_dia

D = dt.date
M = MV.MotorBase
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
COMPS = ((2026, 10), (2026, 11))
NV = '[nao verificado]'
EPS = 1e-6

# Identidades exatas do x_1, inclusive os tres pares da comp12.
# Estes tres entram na selecao B e na conferencia de identidade.
# A publicacao financeira fica nas comps10/11.
ORIGEM = {
    (129, '2026-10-25T17:30:12.069865-03:00',
          '2026-10-26T06:30:29.198318-03:00'),
    (129, '2026-11-01T17:30:07.744000-03:00',
          '2026-11-02T06:30:08.116367-03:00'),
    (129, '2026-11-02T17:31:11.878543-03:00',
          '2026-11-03T06:30:12.590370-03:00'),
    (129, '2026-11-08T17:30:08.944000-03:00',
          '2026-11-09T06:30:26.084000-03:00'),
    (129, '2026-11-15T17:30:15.037536-03:00',
          '2026-11-16T06:30:14.485000-03:00'),
    (129, '2026-11-29T17:32:25.652000-03:00',
          '2026-11-30T06:32:26.137000-03:00'),
    (155, '2026-10-25T17:28:22.965000-03:00',
          '2026-10-26T06:29:24.327000-03:00'),
    (155, '2026-11-01T17:29:30.681000-03:00',
          '2026-11-02T06:31:13.210000-03:00'),
    (155, '2026-11-15T17:29:21.626000-03:00',
          '2026-11-16T06:32:10.963000-03:00'),
    (155, '2026-11-22T17:30:10.497000-03:00',
          '2026-11-23T06:28:55.920000-03:00'),
    (155, '2026-11-29T17:28:59.316000-03:00',
          '2026-11-30T06:29:03.287000-03:00'),
}

NOMINAIS = defaultdict(set)
for cid, e, s in ORIGEM:
    NOMINAIS[cid].add(dt.datetime.fromisoformat(e).date())

TETO = T._teto_da_jornada
PAREAR = T.parear_turnos
APURAR = F.apurar_por_fatia
RECALC = F.recalcular_fechamento_mes
FORMA = F._forma_da_leitura
LAVRAR = DP.lavrar
DOBRA = DP.dobra_da_folga_feriado
MES = M.calcular_mes
JPAR = M._janela_do_par
JDIA = M._janela_do_dia
SETATTR = MV.PeriodoCalculo.__setattr__

falhas = []
origens_vistas = Counter()
frota = {'A': {}, 'B': {}}
impacto10 = {'A': defaultdict(list), 'B': defaultdict(list)}
contagem = {'A': Counter(), 'B': Counter()}


def col(cid):
    return f'col{cid:03d}'


def emitir(rotulo, obj):
    print(rotulo, json.dumps(
        obj, default=lambda v: v.isoformat(),
        ensure_ascii=True, sort_keys=True,
    ))


def erro(cid, etapa, exc):
    falhas.append(dict(
        colab=col(cid) if cid is not None else None,
        etapa=etapa,
        tipo=type(exc).__name__,
        causa=type(exc.__cause__).__name__ if exc.__cause__ else None,
    ))


def verificar(condicao, cid, etapa, **dados):
    if not condicao:
        falhas.append(dict(
            colab=col(cid) if cid is not None else None,
            etapa=etapa, **dados,
        ))


def local(b):
    return timezone.localtime(b.timestamp)


def chave(p):
    return p['entrada'].pk, p['saida'].pk


def instantes(p):
    return local(p['entrada']), local(p['saida'])


def identidade(cid, p):
    e, s = instantes(p)
    return cid, e.isoformat(), s.isoformat()


def competencia(d, emp):
    fim = janelas.janela_atual(d, emp)[1]
    return fim.year, fim.month


def texto_comp(comp):
    return f'{comp[1]:02d}/{comp[0]}'


def teto_seletivo(alvos):
    # PROVA DO SITIO:
    # app/ponto/turnos.py:1440 recebe o teto quando o pareador
    # tem simultaneamente cur["entrada"] e b (a saida).
    # :1441-1452 preserva a L-084.
    # :1453-1462 efetua o corte e carimba o excesso.
    # Os outros leitores do teto (:70 e pos-passagens) ficam
    # integralmente sujeitos ao retorno original.
    # A dispensa exige a DUPLA exata de PKs e vao <= 26h.
    # Nenhuma alteracao em Batida, cadastro ou timestamp.

    alvos = frozenset(alvos)

    def ler(marcos, envelope):
        teto, do_dia = TETO(marcos, envelope)
        f = sys._getframe(1)

        if (f.f_code is PAREAR.__code__
                and f.f_lineno == 1440
                and envelope == T.ENVELOPE_FECHO_SEGUNDOS):
            e = f.f_locals['cur']['entrada']
            s = f.f_locals['b']
            vao = (s.timestamp - e.timestamp).total_seconds()

            if ((e.pk, s.pk) in alvos
                    and do_dia and teto < vao <= envelope):
                return envelope, False

        return teto, do_dia

    return patch.object(T, '_teto_da_jornada', ler)


def ler_c9(c, ini, fim):
    # Mesmo leitor de itens C9.
    # app/ponto/services/teto_na_lista.py:39-84
    # app/ponto/turnos.py:190-213,1864
    turnos = T.turnos_do_colab(c.pk, ini, fim, ate=AGORA)

    pares = {}
    for p in T.pares_separados_pelo_teto(turnos):
        p['comp'] = competencia(p['data_turno'], c.empresa)
        pares[chave(p)] = p

    fechados = {
        (t.entrada.pk, t.saida.pk)
        for t in turnos
        if t.entrada is not None and t.saida is not None
    }
    return pares, fechados


def censo():
    grupos = []

    # Mesmo universo por batidas e empresa de x_2.
    # app/ponto/janelas.py:66
    # app/ponto/services/teto_na_lista.py:39-62
    for emp in Empresa.objects.all().order_by('pk'):
        ini = janelas.janela_fechamento(10, 2026, emp)[0]
        fim = min(janelas.janela_fechamento(11, 2026, emp)[1], HOJE)
        lo, hi = T.janela_com_pad(ini, fim)

        ids = set(Batida.objects.filter(
            colaborador__empresa_id=emp.pk,
            timestamp__gte=timezone.make_aware(
                dt.datetime.combine(lo, dt.time.min)),
            timestamp__lt=timezone.make_aware(
                dt.datetime.combine(
                    hi + dt.timedelta(days=1), dt.time.min)),
            timestamp__lte=AGORA,
        ).order_by().values_list('colaborador_id', flat=True))

        ids.update(Colaborador._base_manager.filter(
            empresa_id=emp.pk,
            pk__in=NOMINAIS,
        ).values_list('pk', flat=True))

        for cid in sorted(ids):
            try:
                with transaction.atomic():
                    c = Colaborador._base_manager.get(pk=cid)
                    a = min({ini} | NOMINAIS[cid])
                    z = min(HOJE, max({fim} | NOMINAIS[cid]))

                    pares, fechados = ler_c9(c, a, z)
                    for p in pares.values():
                        ident = identidade(cid, p)
                        if ident in ORIGEM:
                            origens_vistas[ident] += 1

                    if any(p['comp'] in COMPS for p in pares.values()):
                        grupos.append((c, a, z, pares, fechados))

            except Exception as exc:
                erro(cid, 'censo', exc)

    for cid, e, s in sorted(ORIGEM):
        verificar(
            origens_vistas[(cid, e, s)] == 1,
            cid, 'cardinalidade_origem',
            entrada=e, saida=s,
            encontrados=origens_vistas[(cid, e, s)],
        )

    return grupos


def geometria(c, p):
    # Criterio ii e tipo estrito de x_2.
    # app/ponto/turnos.py:73,172,2485,2512
    # app/ponto/services/veredito_celula.py:23
    # app/escala/regua_defesa.py:437
    d = p['data_turno']
    e, s = instantes(p)
    _, mk_flip, _ = _marcos_do_dia(c, d)
    mk = p['saida']._separada_pelo_teto[1]
    hi, hf = (mk or (None, None))[:2]

    teto, do_dia = TETO(mk, T.ENVELOPE_FECHO_SEGUNDOS)
    me = J.marco_no_dia(e, hi, d)
    ms = J.marco_de_saida(s, hi, hf, e, dia=d)
    vao = (s - e).total_seconds()
    vao_marco = (s - me).total_seconds() if me else None

    perto = perto_do_marco(ms, s)
    ancorado = bool(
        ms and abs((s - ms).total_seconds()) <= RAIO_DO_MARCO_MIN * 60
    )
    cabe = bool(
        do_dia and vao_marco is not None and 0 <= vao_marco <= teto
    )
    ii = bool(
        do_dia and vao > teto and me and e < me
        and perto and ancorado and cabe
    )

    tipos = [
        T.decidir_tipo_estrito(mk_flip, local(b), b.tipo)
        for b in (p['entrada'], p['saida'])
    ]

    return dict(
        marcos=dict(
            cadastro_carimbado=mk,
            flip=mk_flip,
            entrada=me,
            saida=ms,
        ),
        teto=dict(minutos=teto / 60, do_dia=do_dia),
        vao_min=vao / 60,
        ii=ii,
        tipos_estritos=tipos,
        coerente=bool(mk_flip and tipos == ['E', 'S']),
        # app/escala/servico_jornada.py:104-111
        cruza=turno_cruza_meia_noite(hi, hf),
    )


def pendencia(c, ano, mes):
    # Mesmo leitor da Gestao de HE de x_2.
    # app/ponto/services/he_pendente_lavrado.py:60-118
    ini, fim = janelas.janela_fechamento(mes, ano, c.empresa)
    decisoes = {
        (c.pk, q.data): q
        for q in DecisaoHE.objects.vigentes().filter(
            colaborador_id=c.pk, data__range=(ini, fim))
    }

    dias = H.dias_na_janela(c, ini, fim, ano, AGORA)
    retrato = H._linha_do_colaborador(c, dias, decisoes)
    publicados = { [nao verificado]
        D.fromisoformat(v['data']): v
        for v in (retrato or {}).get('dias', [])
    }

    estados = {
        d: getattr(q, 'estado', None)
        for (_, d), q in decisoes.items()
    }
    pend = {}

    for d, dia_esp in dias:
        estado = estados.get(d) or 'sem_decisao'
        v = publicados.get(d, {}) [nao verificado]
        minutos = H.minutos_fora_do_dia(dia_esp)

        pend[d] = dict(
            estado=estado,
            minutos_fora=minutos,
            minutos_sem_decisao=(
                minutos if estado == 'sem_decisao' else 0
            ),
            pontas=v.get('pontas', []),
        )

    return pend, estados


class CapturaLavra(Exception):
    pass


def dias_em_memoria(L, mensal):
    # A propria lavra monta as rubricas diarias.
    # app/ponto/services/fechamento.py:1461-1489
    # app/ponto/services/dia_pago.py:202-307,372-395
    # Interromper ANTES do atomic que contem delete/bulk_create.

    arquivo = LAVRAR.__code__.co_filename
    if (linecache.getline(arquivo, 393).strip()
            != 'with transaction.atomic():'):
        raise RuntimeError('sitio da lavra diverge da copia')

    if '.delete()' not in linecache.getline(arquivo, 394):
        raise RuntimeError('sitio da escrita diverge da copia')

    novas = []

    def trace(frame, event, arg):
        if frame.f_code is not LAVRAR.__code__:
            return None

        if event == 'line' and frame.f_lineno == 393:
            novas.extend(frame.f_locals['novas'])
            raise CapturaLavra()

        return trace

    r = L['resultado']
    anterior = sys.gettrace()
    sys.settrace(trace)

    try:
        LAVRAR(
            L['colab'], L['mes'], L['ano'],
            periodos=r.periodos,
            ft_certa=L['_ft_certa'],
            ft_feriado=L['_ft_feriado'],
            ft_sem_escala=L['_ft_sem_escala'],
            orfaos_por_dia=L['_orfaos_por_dia'],
            faltas_por_dia=L['_faltas_por_dia'],
            atraso_por_dia=L['_atrasos_dia'],
            credito_por_dia=L['_creditos_dia'],
            reflexo_dsr=mensal.horas_reflexo_dsr,
            banco=mensal.saldo_banco_horas,
            abono_por_dia=L['_abono_dia'],
            previsto_por_dia=L['_prev_dia_m'],
            realizado_por_dia=L['_real_dia_m'],
            dia_da_jornada=r.dia_da_jornada,
            furos_do_motor=L['_furos_afirmaveis'],
            regua_por_dia=L['_regua_por_dia'],
            versao='motor',
        )
        raise RuntimeError('lavra nao interceptada')

    except CapturaLavra:
        if not novas:
            raise RuntimeError('captura da lavra vazia')

    finally:
        sys.settrace(anterior)

    return {v.data: v for v in novas if v.data is not None}


def minutos(obj, campo):
    valor = getattr(obj, campo)
    if valor is None:
        return None
    fator = 1 if campo.startswith('minutos_') else 60
    return float(valor) * fator


def calcular(c, ano, mes, alvos):
    capturas = []
    apuracoes = []
    motores_dia = defaultdict(list)
    contexto = {}
    escritores = {}
    janelas_lidas = {}
    observacoes = defaultdict(list)
    dobras = []

    def apurar(colab, ini, fim, batidas, escalas, celulas,
               montar_motor, **kw):

        def montar(esc, a, z):
            motor = montar_motor(esc, a, z)
            frame = sys._getframe(1)

            # Dias efetivamente atribuidos pelo juiz da fatia.
            # app/ponto/services/fechamento.py:318-344
            if frame.f_code is APURAR.__code__:
                for d in frame.f_locals['_dias_da_fatia']:
                    motores_dia[d].append((motor, esc))

            return motor

        r = APURAR(
            colab, ini, fim, batidas, escalas, celulas,
            montar, **kw,
        )

        if colab.pk == c.pk and kw.get('competencia') == (ano, mes):
            apuracoes.append(r)

        return r

    def forma(fechamento, retornar_objeto):
        # Captura os insumos da lavra no ramo somente_leitura.
        # app/ponto/services/fechamento.py:1383-1389
        f = sys._getframe(1)

        if (f.f_code is RECALC.__code__
                and f.f_lineno == 1389
                and fechamento.colaborador_id == c.pk):
            capturas.append(dict(f.f_locals))

        return FORMA(fechamento, retornar_objeto)

    def mes_motor(self, *a, **kw):
        r = MES(self, *a, **kw)

        # Identidade preservada na composicao das fatias.
        # app/ponto/services/fechamento.py:420-440
        for p in r.periodos + r.periodos_ft:
            contexto[id(p)] = (p, self)

        return r

    def escrever(p, campo, valor):
        SETATTR(p, campo, valor)

        # Registrar o escritor efetivo de HE100 ate a ultima
        # atribuicao, inclusive quando outro ramo a zera.
        if campo == 'minutos_extra_100':
            f = sys._getframe(1)
            escritores[id(p)] = (
                p, f.f_code.co_name,
                f.f_lineno, f.f_code.co_filename,
            )

    def janela(self, entrada, saida=None):
        j = JDIA(self, entrada, saida)
        janelas_lidas[(id(self), entrada, saida)] = j
        return j

    def observar(self, entrada, saida=None, *, com_base_da_he=False):
        r = JPAR(
            self, entrada, saida,
            com_base_da_he=com_base_da_he,
        )

        # app/ponto/motor_calculo_v2.py:1950-1976
        k = (id(self), entrada, saida)
        j = janelas_lidas[k]

        leitura = dict(
            janela=j,
            entrada_efetiva=r[0],
            saida_efetiva=r[1],
            minutos_fora_antes=r[2],
            minutos_fora_depois=r[3],
            saida_base_he=r[4] if com_base_da_he else r[1],
            autorizado=j['autorizado'] if j else None,
            decisoes_lidas=(
                getattr(self, '_he_decisoes', None) is not None
            ),
        )

        if leitura not in observacoes[k]:
            observacoes[k].append(leitura)

        return r

    def dobra(*a, **kw):
        r = DOBRA(*a, **kw)
        dobras.extend(r)
        return r

    # Nova carga ORM e novos motores em cada passagem.
    # app/ponto/services/fechamento.py:648,961-991
    with teto_seletivo(alvos):
        with (
            patch.object(F, 'apurar_por_fatia', apurar),
            patch.object(F, '_forma_da_leitura', forma),
            patch.object(M, 'calcular_mes', mes_motor),
            patch.object(M, '_janela_do_dia', janela),
            patch.object(M, '_janela_do_par', observar),
            patch.object(MV.PeriodoCalculo, '__setattr__', escrever),
            patch.object(DP, 'dobra_da_folga_feriado', dobra),
        ):
            mensal = RECALC(
                mes, ano,
                colaborador_ids=[c.pk],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                retornar_objeto=True,
                propagar_falha=True,
                calcular_devido=True,
                agora=AGORA,
            )

        if (c.pk not in mensal
                or len(apuracoes) != 1
                or len(capturas) != 1):
            raise RuntimeError('apuracao ausente ou ambigua')

        mensal = mensal[c.pk]
        L = capturas[0]
        diarios = dias_em_memoria(L, mensal)
        pend, estados = pendencia(c, ano, mes)

    r = apuracoes[0].resultado
    periodos_dia = defaultdict(list)
    fechados = defaultdict(list)
    causas = defaultdict(list)
    ft_ids = {id(p) for p in r.periodos_ft}

    def estado_motor(motor, d):
        # Inclui a recusa do sistema que o motor ainda considera.
        # app/ponto/motor_calculo_v2.py:1569-1592
        motor._carregar_decisoes_he()
        if motor._he_decisoes is None:
            raise RuntimeError('decisoes HE indisponiveis no motor')
        return motor._he_decisoes.get(d, 'sem_decisao')

    for p in r.periodos + r.periodos_ft:
        d = DP._dia_de(p, r.dia_da_jornada)
        if d is None:
            continue

        motor = contexto[id(p)][1]
        periodos_dia[d].append(p)

        if p.entrada is not None and p.saida is not None:
            fechados[(p.entrada, p.saida)].append(d)

        # FT segue a particao e a dobra reais do fechamento.
        # app/ponto/services/fechamento.py:1222-1248
        if id(p) in ft_ids:
            continue

        he50 = float(p.minutos_extra_50 or 0)
        he100 = float(p.minutos_extra_100 or 0)
        fer = float(p.minutos_extra_100_feriado or 0)

        if he50 + he100 <= EPS:
            continue

        base = MV._trabalhado_da_base_da_he(p)
        fonte = None

        if he100 > EPS:
            _, funcao, linha, arquivo = escritores[id(p)]
            fonte = dict(
                funcao=funcao,
                onde=f'app/ponto/motor_calculo_v2.py:{linha}',
            )

            if arquivo != MV.__file__:
                raise RuntimeError('escritor HE100 inesperado')

            if funcao == '_escrever_dobra_do_dia' and linha == 2012:
                classe = 'feriado_devido_pelo_ciclo'
                desconto = base - fer

                verificar(
                    motor._feriado_dobra_no_dia(d)
                    and abs(he100 - fer) <= EPS,
                    c.pk, 'classificacao_dobra_divergente',
                    comp=texto_comp((ano, mes)), dia=d,
                )

            elif linha in (3165, 3443, 3587, 3713):
                classe = 'HE_excedente_apos_juizo_da_janela'
                desconto = 0.0

            else:
                classe = NV
                desconto = None
                verificar(
                    False, c.pk, 'escritor_HE100_nao_classificado',
                    comp=texto_comp((ano, mes)), dia=d, fonte=fonte,
                )

        else:
            classe = 'HE_excedente_apos_juizo_da_janela'
            desconto = 0.0

        obs = observacoes.get(
            (id(motor), p.entrada, p.saida), []
        )

        causas[d].append(dict(
            classe=classe,
            escritor_he100=fonte,
            entrada=p.entrada,
            saida=p.saida,
            he50=he50,
            he100=he100,
            he100_feriado=fer,
            base_efetiva=base,
            intra_suprimida_descontada=de

[truncado em 20000 de 44100 caracteres]

## 18/12 12:26 · sessao 99711f382bf5 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suite candidata, RED-CERTO e mutantes | onde: app/ponto/services/fechamento.py:834

## O317 f3 — construção

Cura entregue na cópia, sobre a base `0e568a55086144f0d9336d16fbb017b9885c81fd`.

- A consulta e a publicação da cobertura permanecem no escritor mensal, sob a trava do colaborador. `app/ponto/services/fechamento.py:796,1060,1792`
- O callback financeiro passou a carregar a própria sentinela transacional, eliminando o registro adicional no `on_commit` da batida. `app/ponto/services/efeito_mensal.py:132`
- A fotografia inicial foi recortada pela janela de apuração. A conferência ocorre na solicitação seguinte. `app/ponto/services/fechamento.py:636,734`
- A correção retroativa recebeu atomic externo. A recusa de âncora precede as escritas. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165`

Verificação estática executada nos 16 arquivos alterados. AST e `git diff --check` passaram. Os 16 patches de mutação abaixo passaram individualmente em `git apply --check`.

**Suite, RED por asserção, morte dos mutantes e igualdade financeira em banco [nao verificado].** A certificação pertence ao Code. [nao verificado]

## 1. Vermelhos do x_7

### A. Transporte de argumentos

O escritor recebe `lavras_completas` quando existe obrigação de confirmação da lavra. As chamadas ordinárias recuperaram a assinatura esperada pelos testes anteriores. `app/ponto/services/fechamento.py:2492`

| Teste em `app/ponto/tests/test_juiz_unico_eventos.py` | Linha |
|---|---:|
| `test_f4h_he_recalcula_e_relavra_dentro_do_ato` | 644 |
| `test_f4l_conflito_revisado_lavra_o_dia_informado_e_o_dia_julgado` | 801 |
| `test_f4n_regularizacao_que_move_saida_lavra_os_dois_meses` | 1011 |
| `test_f4n_regularizacao_que_remove_saida_lavra_o_dia_do_turno` | 1027 |
| `test_f4n_retratar_saida_com_instancia_obsoleta` | 849 |
| `test_f4p_correcao_so_do_instante_lavra_as_duas_competencias` | 311 |
| `test_f5_exclusao_preserva_as_duas_competencias_se_o_juiz_pos_delete_falhar` | 429 |
| `test_r5b_evento` | 774 |
| `test_r5b_mudanca_do_dono_agenda_duas_competencias` | 791 |
| `test_r5b_retratacao_agenda_a_competencia_anterior` | 816 |
| `test_rf4_3_apagar_agenda_competencia_do_dia_da_saida` | 365 |
| `test_rf4b_a_controle_overnight` | 421 |
| `test_rf4b_a_marca_viva_sem_dias_do_post_delete` | 497 |
| `test_rf4b_a_uniao_no_corte` | 401 |
| `test_rf4c_k2_apagar_julga_e_exclui_a_linha_relida` | 508 |
| `test_rf4c_k3_outro_dia_retenta_quando_a_excecao_sobe_ao_callback` | 621 |
| `test_rf4d_b3_info_registra_zero_processados` | 633 |

No teste síncrono de HE, adaptei os argumentos esperados à confirmação da cobertura, preservando a sequência mensal e relavratura. Nas demais chamadas, as expectativas anteriores foram preservadas mediante a retirada do argumento desnecessário. `app/ponto/tests/test_juiz_unico_eventos.py:644` · `app/ponto/services/fechamento.py:2460,2492`

Resultado dos 17 testes [nao verificado]. [nao verificado]

### B. Travas vivas

| Teste | Cura | [nao verificado]
|---|---|
| `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` | A fotografia consulta `DecisaoHE.objects.vigentes()`. `app/ponto/services/fechamento.py:700` |
| `test_registrar_batida_sem_pergunta` | A própria função registrada transporta o contexto. A descoberta de contexto durante o agendamento dispensa uma sentinela adicional na fila. `app/ponto/services/efeito_mensal.py:117,132` |

Os dois selos conservam suas asserções. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:556` · `app/ponto/tests/test_selo_chokepoint_escrita.py:387`

### C. Suspeitas de lavra perdida

Os dez vermelhos de `EventoDoMensalTest` possuem a mesma incompatibilidade de chamada. Seu escritor substituto aceita `pautas_dp`, enquanto a f2 acrescentava `lavras_completas`. A exceção era absorvida pelo tratamento do callback financeiro. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:128` · `app/ponto/services/fechamento.py:2492,2509`

| Teste em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py` | Linha |
|---|---:|
| `test_entrada_depois_do_recalculo_publica_um_aberto` | 170 |
| `test_saida_depois_de_gravado_tres_publica_zero` | 181 |
| `test_batida_retroativa_em_exportada_sem_guarda_publica_um_aberto` | 196 |
| `test_batida_retroativa_em_trancada_publica_e_a_guardada_conserva_o_gravado` | 204 |
| `test_anotacao_que_destroca_tipo_publica_o_mensal` | 214 |
| `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` | 234 |
| `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` | 254 |
| `test_geracao_publica_uma_vez_por_competencia` | 269 |
| `test_regeneracao_em_frota_publica_mesmo_sem_julgamento_previo` | 305 |
| `test_regeneracao_sem_julgamento_usa_um_evento_pos_commit` | 313 |

Os demais casos do grupo C:

- `test_c32_red_batida_serializa_a_competencia_dos_dias_julgados` possui a mesma incompatibilidade na assinatura do escritor substituto. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:156`
- `test_PROVA_a_MORDE_a_porta_sem_savepoint_agenda_on_commit` verifica a chamada por mock com os argumentos anteriores. `app/colaboradores/tests/test_feriado_previa_da_marca.py:195`
- `test_troca_municipio_do_posto_hoje_e_futuro` construía um vínculo cujo padrão é trabalhar em feriado. A fixture passou a estabelecer um vínculo que folga em feriado e exigir a mudança efetiva da célula, além da contagem financeira. `app/escala/models.py:1032` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1384`

Provas preparadas com escrituras reais de banco:

- Batida e anotação, pelo escritor financeiro real. `app/chamados/tests/test_o317_b1_lavra_unica.py:1578`
- Geração e julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1187`
- Propagação da marca de feriado, contando a lavratura de `DiaPago`. `app/colaboradores/tests/test_feriado_previa_da_marca.py:210`
- Troca de município com alteração efetiva do trabalho no dia. `app/chamados/tests/test_o317_b1_lavra_unica.py:1384`

A caracterização definitiva desses vermelhos como artefatos de teste depende da execução dessas provas com banco. **Lavra perdida [nao verificado].** [nao verificado]

### Erros de execução do x_7

- `test_RED_c32_carimbo_nao_decide_despacho_da_folga`, suas duas ocorrências, `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` e `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` receberam PK no evento durável da fixture. `app/ponto/tests/test_e4b_c5_sem_banco.py:975,1472,1479,1492`
- `test_r28_pedido_ordinario_e_lavra_direta_no_mesmo_ato` recebeu o filtro correto `colaborador_id`, também corrigido no escritor da baixa. `app/chamados/tests/test_o317_b1_lavra_unica.py:1024` · `app/ponto/services/fechamento.py:774`

Resultados [nao verificado].

## 2. Pendências do x_6

| Pendência | Construção e prova preparada |
|---|---|
| D10, correção retroativa | Atomic envolvendo o comando inteiro, com teste de rollback e unicidade por competência. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1508` |
| D10, ausência | Captura do contexto no consumidor. Teste de decisão, encerramento do chamado e julgamento da célula. `app/ponto/signals.py:313` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1546` |
| R32 | Conservado o caso de aplicação do command. `app/chamados/tests/test_o317_b1_lavra_unica.py:1325` |
| R37 | Julgamento realmente adiado, mudança da ata, conferência recusada e duas lavras efetivas esperadas. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226` |
| D6 | Pedido durável emitido após a lavra equivalente, com baixa esperada no mesmo ato e uma única lavra. `app/ponto/portas/celula.py:1550` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1411` |
| D7 | Ensaio direto revertido antes e depois de uma publicação válida. O teste exige execução do ensaio e preservação da prova pertencente ao ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:1433` |

### Cerca do posto

Recebeu contexto porque existe caminho financeiro pela retratação do chamado.

A reavaliação chama `retratar_com_motivo`, que executa a transição e rejeita justificativas vinculadas. O save do chamado com dia forte e o save da justificativa podem reativar o cartório, chegando ao mensal pela porta da célula. `app/ponto/services/geofence.py:452` · `app/chamados/reconciliador.py:647` · `app/chamados/signals.py:243` · `app/ponto/signals.py:197` · `app/ponto/portas/celula.py:1586`

O caso de teste utiliza chamado com dia identificável e ata que exige julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1593`

A ocorrência desse caminho nos chamados geofence de produção [nao verificado].

## 3. D11 — custo e prova dos insumos

A fotografia recorta batidas, células, ausências, justificativas, HE e agendas. Folgas usam o carregador existente, cuja janela inclui os meses civis necessários à autoridade da foto mensal. `app/ponto/services/fechamento.py:662,670,697,703` · `app/escala/alimentacao.py:83`

Há uma particularidade relevante para a D4. O pareador histórico pode atribuir marcas antigas a turnos apresentados na janela. Por isso, a conferência posterior também compara as saídas dos leitores de furos e sobras efetivamente consumidas pela lavra. Essas leituras complementares ocorrem quando há uma solicitação de cobertura. `app/ponto/turnos.py:3027` · `app/ponto/services/fechamento.py:734,1490,1795`

O teste D11 exige: [nao verificado]

- Uma fotografia na lavra com contexto.
- Sobrecusto máximo de 60 consultas em relação ao caminho financeiro sem cobertura, sob as mesmas travas.
- Sobrecusto igual antes e depois de acrescentar histórico fora da janela.
- Igualdade da fotografia após inserir registros históricos das famílias recortadas.

`app/chamados/tests/test_o317_b1_lavra_unica.py:1457`

O caminho financeiro sem cobertura é o controle utilizado pelo teste, confrontado estaticamente com o corpo do escritor de `2d9c78993`. O número absoluto de consultas da base e a execução do teste [nao verificado].

## 4. D2 — ContextVar

Mantive o `ContextVar`. O proprietário do contexto é a fila transacional. O `ContextVar` transporta a referência durante a execução do callback, com restauração do token no `finally`. `app/ponto/services/efeito_mensal.py:76,117,132`

A captura explícita do primeiro callback é insuficiente para o encadeamento em que ele chama uma porta que registra outro callback através de signals e serviços intermediários. O teste do callback encadeado exige uma lavra. Os testes de atos consecutivos exigem duas. `app/chamados/tests/test_o317_b1_lavra_unica.py:797,939,962`

A conformidade comportamental da implementação com D2 e a ausência de vazamento entre atos [nao verificado].

## 5. Mutantes RED-CERTO

Cada patch é independente e aplicável à cópia final. Os casos indicados são as testemunhas de morte esperada. A morte por asserção será verificada pelo Code.

### D1 — retirar a consulta central

Caso R14/R20. `app/chamados/tests/test_o317_b1_lavra_unica.py:755`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1058,5 +1058,5 @@
             # Em competência guardada a cobertura só pode ser usada depois
             # de percorrer o portão e suas verificações de precedência.
-            if (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
+            if False and (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
                 _entregar_cobertura(ato, colab, mes, ano, prova, _agora_da_passada, lavras_completas, pautas_dp)
                 continue
```

### D2 — retirar a propagação pelo callback

Caso do callback encadeado. `app/chamados/tests/test_o317_b1_lavra_unica.py:939`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2512,5 +2512,5 @@
 
     try:
-        callback = callback_do_ato(_rodar)
+        callback = _rodar
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
```

### D3 — publicar fora da vida do savepoint

Caso de savepoint revertido. A asserção adicional exige que a prova exista dentro do savepoint e desapareça após rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:922`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -91,5 +91,5 @@
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk):
```

### D4 — aceitar prova sem conferir insumos

Casos R16, R34, R35 e R36/R37. `app/chamados/tests/test_o317_b1_lavra_unica.py:786,1061,1081,1226`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -739,4 +739,5 @@
     try:
         with transaction.atomic():
+            return True
             agora = timezone.now()
             if (insumos['entrada'] != _insumos_da_lavra(colab, mes, ano, agora=agora)
```

### D5 — publicar com grade incompleta

Caso R33. `app/chamados/tests/test_o317_b1_lavra_unica.py:903`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1781,7 +1781,5 @@
                 if pauta_lavrada is not None and pautas_dp is not None:
                     pautas_dp.append(pauta_lavrada)
-                if (not somente_leitura and not falhou_oraculo
-                        and all(getattr(fechamento, campo) is not None for campo in
-                                ('minutos_previstos', 'minutos_abonados', 'minutos_realizados'))):
+                if not somente_leitura and not falhou_oraculo:
                     completa = {'janela': [_data_ini.isoformat(), _data_fim.isoformat()],
                                 'feriados': _feriados_da_lavra((_data_ini, _data_fim), _feriados_lote)}
```

### D6a — perder a baixa durável na cobertura

Caso do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1411`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -787,5 +787,4 @@
 
 def _entregar_cobertura(ato, colab, mes, ano, prova, agora, lavras_completas, pautas_dp):
-    _baixar_pedidos_da_lavra(ato, colab, mes, ano, agora)
     if lavras_completas is not None:
         lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = prova
```

### D6b — perder `apos_lavra` na cobertura

Caso R24. `app/chamados/tests/test_o317_b1_lavra_unica.py:874`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2465,5 +2465,5 @@
             raise RuntimeError('evento %s sem lavra: colab=%s competencia=%02d/%s veto=%s'
                                % (motivo, colaborador.pk, _m, _a, barrados.get(colaborador.pk)))
-        if apos_lavra is not None and coberto:
+        if apos_lavra is not None and lavrados:
             apos_lavra(colaborador, _m, _a)
         _log.getLogger(__name__).info(
```

### D6c — deixar o pedido tardio sem despacho

Caso do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1411`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1548,5 +1548,5 @@
         else:
             eventos.append(evento)
-            if contexto_da_lavra().registrar_pedido(evento.pk):
+            if contexto_da_lavra().registrar_pedido(evento.pk) and False:
                 from ponto.services.fechamento import recalcular_por_evento
 
```

### D7a — compartilhar confirmações entre atos independentes

Caso R17. `app/chamados/tests/test_o317_b1_lavra_unica.py:797`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -69,6 +69,7 @@
 
 class ContextoDaLavra:
+    confirmadas = {}
+
     def __init__(self):
-        self.confirmadas = {}
         self.pedidos = set()
 
```

### D7b — incluir o ensaio direto na cobertura

Caso do ensaio revertido. `app/chamados/tests/test_o317_b1_lavra_unica.py:1433`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -939,5 +939,5 @@
             or not set(colaborador_ids) <= colaboradores_travados()):
         ato = None
-    elif ato is None and em_callback_da_lavra():
+    elif ato is None:
         ato = contexto_da_lavra()
 
```

### D11a — reintroduzir histórico inteiro na fotografia

Caso D11, igualdade da fotografia após acrescentar histórico. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -670,5 +670,5 @@
     aplicacoes = colab.empresa.aplicacoes_convencao.all()
     inicio_busca, fim_busca = limites_das_batidas_da_apuracao(ini, fim)
-    batidas = Batida.objects.filter(colaborador=colab, timestamp__range=(inicio_busca, fim_busca))
+    batidas = Batida.objects.filter(colaborador=colab)
     agendas = AgendaDia.objects.filter(colaborador=colab, data__range=(pad_ini, pad_fim))
     entrega = competencia_entregue(colab.empresa_id, mes, ano, registro=True)
```

### D11b — cobrar a segunda fotografia na primeira lavra

Caso D11, contagem de fotografias. `app/chamados/tests/test_o317_b1_lavra_unica.py:1482`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1789,5 +1789,6 @@
                                       and entrada_lavra['janela'] == completa['janela']
                                       and entrada_lavra['feriados'] == completa['feriados']
-                                      and bool(entrada_lavra['entrega']) == (colab.empresa_id in _exportadas))
+                                      and bool(entrada_lavra['entrega']) == (colab.empresa_id in _exportadas)
+                                      and entrada_lavra == _fotografar_insumos_da_lavra(colab, mes, ano, agora=timezone.now()))
                     if prova_completa:
                         completa.update(entrada=entrada_lavra, gravado=_gravado_da_lavra(colab, mes, ano),
```

### D12 — retirar o atomic externo

Caso da correção retroativa com falha após regeneração. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508`

```diff
--- a/app/colaboradores/management/commands/corrigir_escala_retroativa.py
+++ b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
@@ -163,5 +163,4 @@
         self._aplicar(colab, ec, novo, desde, ate, o)
 
-    @transaction.atomic
     def _aplicar(self, colab, ec, novo, desde, ate, o):
         import datetime as _dt
```

### D10a — perder o contexto do consumidor de ausência

Caso de encerramento do chamado de ausência. `app/chamados/tests/test_o317_b1_lavra_unica.py:1546`

```diff
--- a/app/ponto/signals.py
+++ b/app/ponto/signals.py
@@ -311,5 +311,5 @@
     from ponto.services.efeito_mensal import callback_do_ato
 
-    transaction.on_commit(callback_do_ato(_depois))
+    transaction.on_commit(_depois)
 
 
```

### D10b — perder o contexto da cerca do posto

Caso de retratação com julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1593`

```diff
--- a/app/ponto/signals.py
+++ b/app/ponto/signals.py
@@ -348,3 +348,3 @@
     from ponto.services.efeito_mensal import callback_do_ato
 
-    transaction.on_commit(callback_do_ato(_reavaliar))
+    transaction.on_commit(_reavaliar)
```

### Despacho — perder a lavra do fato

Casos de batida, anotação e marca de feriado pela porta real. `app/chamados/tests/test_o317_b1_lavra_unica.py:1578` · `app/colaboradores/tests/test_feriado_previa_da_marca.py:210`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2512,5 +2512,5 @@
 
     try:
-        callback = callback_do_ato(_rodar)
+        callback = callback_do_ato(lambda: None)
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
```

## 6. Entrega ao Code

`LEI-AKITA: origem=ponto/services/fechamento.py::recalcular_fechamento_mes, testemunha=lavra mensal e diaria completa, RED=D1-D7,

[truncado em 20000 de 20306 caracteres]

## 18/12 12:25 · sessao be486c20d773 · - · - · origem=Ronald (tmux)

- Os números diários podem sair da `DiaPago.lavrar`, capturando os objetos `novas` antes da primeira operação de escrita. Os insumos são os próprios locais do recálculo mensal em leitura. `app/ponto/services/dia_pago.py:377-395`, `app/ponto/services/fechamento.py:1383-1389`, `:1461-1489`.
- Horas normais correspondem a `horas_trabalhadas` no leitor de pagamento. A função `pago_do_dia` inclui as folgas pagas. `app/ponto/services/dia_pago.py:913-953`.
- A competência 10 deve publicar tanto as rubricas mensais quanto os eventos do TXT retornados por `eventos_do_fechamento_da_competencia`. A guarda efetiva combina `GUARDA_COMPETENCIA` e entrega vigente. `app/folha/export.py:388-397`, `:668-706`, `app/ponto/services/fechamento.py:39-53`, `:1932-1945`.
- A contagem administrativa deve executar novamente `pares_separados_pelo_teto` sob cada cenário. `app/ponto/services/teto_na_lista.py:39-84`.
- O desempenho e a execução na sombra permanecem [nao verificado].

## 18/12 12:25 · sessao 8988d39341c3 · - · - · origem=Ronald (tmux)

- O calendário deve usar `core.feriados.feriados_do_colab`, com `lugar_do_vinculo` e `alcanca`, e conferir a decisão efetiva de `MotorBase.eh_feriado`. `app/core/feriados.py:57-83`, `:124-169`, `app/ponto/motor_calculo_v2.py:1076`.
- A origem da HE100 pode ser observada interceptando `PeriodoCalculo.__setattr__` em memória. Os escritores reais são `_escrever_dobra_do_dia` e os quatro ramos de excedente. `app/ponto/motor_calculo_v2.py:2012`, `:3165`, `:3443`, `:3587`, `:3713`.
- A dobra de folga tem escritor próprio e deve ser atribuída separadamente. `app/ponto/services/dia_pago.py:139-157`.
- As rubricas diárias podem ser obtidas pela própria `lavrar`, interrompida por sentinela antes de alcançar a transação de escrita, capturando os objetos ainda em memória. `app/ponto/services/dia_pago.py:372-395`.
- A execução e os resultados na sombra permanecem [nao verificado].

## 18/12 12:25 · sessao 39b390a6d8ca · - · - · origem=Ronald (tmux)

Patch seletivo proposto, com a guarda da chamada exata do pareador (`app/ponto/turnos.py:1440-1462`):

```python
TETO = T._teto_da_jornada
PAREAR = T.parear_turnos

def teto_seletivo(alvos):
    def ler(marcos, envelope):
        teto, do_dia = TETO(marcos, envelope)
        f = sys._getframe(1)
        if (f.f_code is PAREAR.__code__
                and f.f_lineno == 1440
                and envelope == T.ENVELOPE_FECHO_SEGUNDOS):
            e = f.f_locals['cur']['entrada']
            s = f.f_locals['b']
            vao = (s.timestamp - e.timestamp).total_seconds()
            if ((e.pk, s.pk) in alvos
                    and do_dia and teto < vao <= envelope):
                return envelope, False
        return teto, do_dia
    return patch.object(T, '_teto_da_jornada', ler)
```

- O motor e o juiz usam o mesmo pareador (`app/ponto/motor_calculo_v2.py:504-554`, `:971-985`). A identificação pelo PK permanece válida nas cópias (`app/ponto/turnos.py:1947-1960`).
- C9 lê a separação efetiva após as pós-passagens. Reexecutar `pares_separados_pelo_teto` sob cada cenário e conferir as identidades remanescentes (`app/ponto/turnos.py:190-213`).
- A exige `turno_cruza_meia_noite(*mk[:2])` e `iii_estrito`, incluindo o critério I sobre o recálculo seletivo (`app/escala/servico_jornada.py:104-111`, anexo x2).
- B abrange os 11 pares identificados no anexo, oito na competência 11 e três na competência 12. As publicações financeiras permanecem limitadas às competências 10 e 11 (anexo x1).

## 18/12 12:21 · sessao 08e383659070 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1/N | proximo: decidir alcance da classe e medir a origem da HE100 nas comps 10/11 | onde: app/ponto/turnos.py:1453

Leitura da cópia fornecida. A identidade do hash permanece [nao verificado], pois a cópia não contém metadados Git. As linhas dos anexos correspondem à numeração do material fornecido.

## 1. Predicado que separa col788 dos 11

**LACUNA REAL.** Existem predicados que distinguem geometricamente os casos, mas nenhum dos examinados tem autorização escrita para selecionar quais pares excedentes devem fechar nesta fatia.

| Candidato | Resposta pela regra e pelo código |
|---|---|
| **(a) Pausa declarada e não batida** | Distingue col788 dos 11 na amostra. A L-032 admite intervalo pré-assinalado. A L-031 disciplina indenização e pergunta por batida faltante. O pareador já trata pausa fixa não batida por interseção com a janela declarada. Transformar sua ausência em cadastro que não descreve o dia seria uma condição nova. `app/docs/LEIS.md:79-82`, `app/ponto/turnos.py:694-703`, `:738-752`. |
| **(b) CADASTRO_NAO_DESCREVE_MIN** | A L-084 exige **ambas** as pontas a mais de 180 min dos respectivos marcos. Col788 e os 11 excedem somente na entrada. Aplicar a L-084 pela maior distância da entrada isolada alteraria a lei. `app/docs/LEIS.md:118`, `app/ponto/turnos.py:1441-1452`, `x_1_pares.txt:7-8`. |
| **(c) Janela de HE** | Ambos os grupos excedem os 60 min da entrada e recebem recorte. A L-097 responde quais minutos ficam pendentes. O raio de proximidade da saída também admite ambos. `app/docs/LEIS.md:117`, `app/ponto/janela_he.py:112-136`, `app/escala/regua_defesa.py:437-451`. |
| **Jornada máxima** | O limite existente de 14 h separaria os 11 dos dois casos de col788. Entretanto, `cont_max_s` governa a absorção de pausa. Promovê-lo a teto geral do par E→S seria uma aplicação nova. As 26 h preservadas pelo aval admitem ambos os grupos. `app/ponto/turnos.py:1178`, `:1356-1362`, `:1457`, `app/docs/CORTES.md:710`. |
| **Descanso** | As 11 h medem a distância entre jornadas consecutivas. O descanso de col788 em relação aos turnos vizinhos permanece [nao verificado]. `app/ponto/portas/celula.py:1070-1097`. |
| **Cruzamento da meia-noite** | É o discriminador objetivo já existente mais diretamente aplicável aos dados: `turno_cruza_meia_noite` distingue `21:30–05:42` de `14:00–22:00`. Seu uso como limite desta fatia exige decisão de alcance. O aval ENTRADA-IGUAL-SAIDA-V2 aplica essa distinção ao trabalhado e ao noturno. `app/escala/servico_jornada.py:104-111`, `app/ponto/janela_he.py:54-58`, `x_4_avais.txt:3980`. |

A **L-099** determina o destino administrativo de CADASTRO e BATIDA. O juiz existente `dono_da_divergencia` utiliza informações de vínculo, folga, fase, paridade, batida fora do turno e Cadastro x Realidade. O raspado não apresenta todos esses insumos julgados para col788. Seu dono efetivo permanece [nao verificado]. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:53-111`.

C9 também não resolve a seleção. Ele recebe os pares separados pelo teto e anexa o dono existente. A distinção entre jornada regular repetida e saída esquecida foi expressamente retirada desse leitor. `app/ponto/services/teto_na_lista.py:12-21`, `:68-83`.

## 2. Os três domingos adicionais e a competência 10

**Pela redação literal do MOTOR-REDUZ, vão à lista do admin**, pois estão fora dos 11 pares nomeados. Pela geometria e pelo tipo estrito, pertencem à mesma classe observada. Um filtro baseado nessa classe incluiria os três. `x_4_avais.txt:3995`, `x_1_pares.txt:1-3`, `:36-38`.

**O gravado da competência 10 pode mudar.**

- O COMP11-SEM-TRAVA retirou a restrição anterior e autorizou o recálculo das competências 10 e 11 pela L-113. A `GUARDA_COMPETENCIA` contém somente 09/2026. `app/docs/CORTES.md:714`, `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-53`.
- A sonda calcula em memória. A porta normal da batida chama `recalcular_por_evento`, que pode regravar `FechamentoMensal` e `DiaPago`. `x_2_sonda.py:315-329`, `app/ponto/registro_batida.py:267-277`, `app/ponto/services/fechamento.py:2266-2287`, `:1390-1427`, `:1453-1468`.
- A L-113 exige guardar a versão anterior do TXT e publicar o DIFF antes de ato de frota, com aviso ao DP. `app/docs/LEIS.md:160-161`.

Se já ocorreu regravação efetiva da competência 10 em produção, [nao verificado].

## 3. Os 432 minutos de HE100

### O que a sombra demonstrou

| Colaborador | Dia | HE100 com teto | HE100 sem teto | HE100_feriado sem teto |
|---|---|---:|---:|---:|
| col129 | 02/11 | 0 | 432 | 432 |
| col129 | 08/11 | 0 | 432 | 432 |
| col129 | 15/11 | 0 | 432 | 432 |
| col155 | 15/11 | 0 | 432 | 432 |

Fonte: `x_1_pares.txt:19-21`, `:24`.

A elevação ocorre integralmente na rubrica de feriado, que é componente da HE100. São **1.728 min adicionais**, contando cada minuto uma vez. `app/ponto/services/dia_pago.py:139`, `app/folha/export.py:383-397`, `x_1_pares.txt:19-21`, `:24`.

### A main já os paga por outro caminho?

O recálculo com teto encontrou **zero HE nos quatro dias**, somando os períodos e a dobra de folga em feriado. O período aberto possui caminho de crédito de trabalhado, sem gerar por si aquela HE100. Pagamento em horas normais, em outra rubrica, em outro dia ou no gravado permanece [nao verificado]. `x_2_sonda.py:335-369`, `app/ponto/motor_calculo_v2.py:2833-2857`, `:3044-3049`.

### Qual é a natureza desses minutos pela lei?

- **L-085:** feriado e domingo são julgados pelo dia de início da jornada. `app/docs/LEIS.md:119`.
- **L-086:** domingo previsto na escala não gera dobra pelo mero fato de ser domingo. Feriado segue a regra vigente do ciclo. `app/docs/LEIS.md:120`, `app/ponto/motor_calculo_v2.py:1017-1074`.
- **L-097:** o feriado trabalhado, quando devido pelo ciclo, paga diretamente. A HE das pontas segue sujeita à decisão. `app/docs/LEIS.md:117`.
- **TETO-VIRA-AVISO:** autoriza fechar a jornada válida e sinalizar o excesso. A autorização de HE continua pela janela. `app/docs/CORTES.md:710`, `x_4_avais.txt:3985`.

**Há uma explicação pelo código para os 432 min:** a base entre 21:30 e 05:42 tem 492 min. O cálculo atual pode descontar 60 min de intrajornada suprimida dessa base de dobra, chegando a **432 min**. A aplicação concreta do piso, a classificação do feriado e a regra do ciclo nesses quatro dias permanecem [nao verificado]. `app/escala/models.py:6-20`, `app/ponto/motor_calculo_v2.py:2058-2084`, `:3068-3094`, `:3121-3127`, `:774-812`.

Se confirmada essa origem, são horas devidas de feriado dentro da base do marco, abrangidas pela exceção da L-097. O feriado efetivamente cadastrado em 08/11 e o ciclo aplicável precisam ser demonstrados. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1076-1087`, `app/core/feriados.py:57-83`.

### Medida que fecha o PRONTO

Na sombra, comparar os dois cenários por colab, dia e identidade do par, publicando:

- Feriado julgado, ciclo, folga, decisão HE e base efetiva da dobra. `app/ponto/motor_calculo_v2.py:1017-1087`, `:3121-3127`.
- Trabalhadas, normais, intrajornada, HE50, HE100, HE100_feriado e dobra de folga. `app/ponto/services/fechamento.py:1217-1251`, `app/ponto/services/dia_pago.py:139`.
- Aumento de HE paga sem decisão em cada colaborador da frota 10/11, identificando expressamente as dobras devidas pela lei. `x_4_avais.txt:3995`.

A sonda atual retira o teto para toda a apuração do colaborador e apresenta aumentos também nos controles col879 e col924. A origem de cada aumento precisa ser julgada. O PRONTO permanece [nao verificado]. `x_2_sonda.py:59-62`, `:315-369`, `x_1_pares.txt:11`, `:13-14`.

Também falta provar a publicação do excesso como C9 após o fechamento, pois a sonda elimina a condição que produz o carimbo hoje lido pela lista. `app/ponto/turnos.py:190-213`, `app/ponto/services/teto_na_lista.py:68-83`.

## 4. LACUNA REAL — decisão de alcance

Duas opções de alcance para devolver ao aval, sem instituir lei nova.

- **A — Reconhecer expressamente a classe dos turnos que cruzam a meia-noite.** Aproveita o predicado existente e, na amostra que passou no critério estrito, alcança os 11 mais os três domingos, deixando os dois de col788 para o admin. Custo: ampliar a fatia e medir novamente o impacto na competência 10 e os demais casos da frota. `app/escala/servico_jornada.py:104-111`, `x_1_pares.txt:1-8`, `:36-38`.

- **B — Manter o alcance literal dos 11.** Aguardar evidência julgada por autoridade existente que permita estabelecer a distinção exigida pelo aval. Custo: a cura automática permanece bloqueada, inclusive para os 11, e os três domingos geometricamente equivalentes seguem para conferência administrativa. `x_4_avais.txt:3995`, `app/docs/LEIS.md:124`, `app/ponto/turnos.py:1453`.

**Veredito:** a sonda encontrou 11/11 na origem e cinco pares externos aprovados também pelo tipo estrito. Falta resolver a seleção da fatia e demonstrar o PRONTO financeiro. `x_1_pares.txt:36-38`.

## 18/12 12:21 · sessao d04a80580352 · - · - · origem=Ronald (tmux)

**Q3 — Dobra de feriado compatível com hora devida dentro do marco, ainda sem comprovação por par.**

- Os quatro aumentos de 432 min pertencem integralmente ao subconjunto `he100_feriado`. A janela recorta a entrada em 21:30 e limita a base da HE a 05:42. A dobra de 492 min menos 60 min de intrajornada indenizada explica os 432 min. A intrajornada mínima de 60 min pode existir mesmo sem pausa declarada. `x_1_pares.txt:19-21,24` (anexo fornecido), `app/ponto/motor_calculo_v2.py:3053-3094`, `:1994-2016`, `:774-812`, `:2058-2084`, `app/escala/models.py:6-20`. O perfil, a intra efetiva e a origem específica dos 432 min ficam [nao verificado].
- A presença da janela exclui folga para o par observado. Domingo previsto segue trabalho normal. A dobra de feriado depende do dia da jornada, ciclo e CCT. Em 08/11, a existência de feriado aplicável fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1713-1714`, `:1056-1087`, `:1017-1037`, `:3928-3996`, `app/core/feriados.py:57-83`.
- A main calcula zero HE50 e HE100 nos quatro dias. O turno aberto pode creditar trabalhadas dos pares fechados sem transportar HE. Folga comum e folga sem escala certa também têm outras rubricas. O dado deixa [nao verificado] se a main já pagava esses minutos por essas vias ou em outro dia. `app/ponto/motor_calculo_v2.py:3044-3049`, `:2833-2857`, `app/ponto/services/fechamento.py:1217-1251`, `x_1_pares.txt:19-21,24`.
- A sonda suspende o teto para todos os pares do colaborador na competência, soma HE por dia de períodos normais e FT-feriado e compara com o próprio mensal recalculado. O teste final exclui exatamente a dobra de feriado e verifica somente as 11 origens. O PRONTO permanece sem prova. `x_2_sonda.py:59-62`, `:315-329`, `:335-369`, `:560-569` (numeração contada do anexo). [nao verificado]
- Medida faltante na sombra: identificar cada período pelos pares e dia do juiz, comparar main e alteração restrita, ler previsto, folga, feriado aplicável, ciclo/CCT, decisão, base HE, intra e rubrica que recebe cada minuto. Reconciliar todas as rubricas e dias com os totais mensais de todos os colaboradores das competências 10 e 11. A dobra de feriado tem evento próprio no TXT, portanto exige comprovação da sua causa. `app/folha/export.py:437-460`, `app/ponto/services/fechamento.py:1217-1251`, `x_4_avais.txt:3995`.

## 18/12 12:19 · sessao 680190cc9d79 · - · - · origem=Ronald (tmux)

**Q1 — LACUNA REAL na seleção do fecho.** Há predicados existentes que distinguem os casos, mas seu emprego como condição para fechar o par excedente não está estabelecido nos respectivos contratos.

- **Pausa ausente:** pausa fixa declarada e não batida é reconhecida pelo próprio cálculo, com desconto da interseção da janela. A pausa livre não batida tem tratamento próprio. Isso não constitui L-084. O detector `furos_intervalo` exige também bordas acesas na ata, condição [nao verificado]. `app/ponto/turnos.py:694-703`, `:738-752`, `app/ponto/management/commands/detectar_intervalo_ausente.py:29-88`.
- **L-084:** exige **ambas** as pontas a mais de 180 minutos dos respectivos marcos. Pela sonda, os dois grupos excedem na entrada, mas têm saída próxima. Selecionar pela magnitude da entrada isolada alteraria o predicado. `app/ponto/turnos.py:1441-1452`, `:1714`, `app/ponto/motor_calculo_v2.py:2184`.
- **Janela de HE:** ambos excedem seu teto de entrada de 60 min e recebem recorte e sinalização. O raio de proximidade também admite ambos. `app/ponto/janela_he.py:112-136`, `app/escala/regua_defesa.py:387`, `:437-451`.
- **Duração:** ambos excedem previsto+240 e cabem em 26h. O limite existente de 14h discriminaria os brutos observados, mas pertence à absorção de pausa e aos caminhos com `cont_max_s`. Aplicá-lo ao fecho E→S geral criaria novo uso da regra. `app/ponto/turnos.py:73-89`, `:390`, `:1178`, `:1356-1362`, `:1440-1457`.
- **Dia/noite:** o predicado existente `turno_cruza_meia_noite` diferencia inequivocamente os marcos 21:30–05:42 de 14:00–22:00. A autoridade estabelece o encadeamento dos marcos. Usá-la como seletor da fatia depende de o aval efetivamente limitar esta cura à classe noturna. `app/escala/servico_jornada.py:104-111`, `app/ponto/janela_he.py:54-58`.
- **Descanso:** a guarda de 11h da permuta mede o intervalo entre dois turnos. Os vizinhos dos pares de col788 estão [nao verificado]. `app/ponto/portas/celula.py:957`, `:1070-1097`.
- **C9/C12:** C9 recebe todos os pares separados exclusivamente pelo teto e anexa o dono existente. A divisão entre repetição regular e saída esquecida foi expressamente retirada. C12 formata os sinais publicados pelo motor, incluindo chegada fora da janela, comum aos dois grupos. A sonda não comprova os insumos completos do dono. `app/ponto/services/teto_na_lista.py:12-21`, `:68-83`, `app/escala/services/cadastro_realidade.py:431-467`, `app/ponto/motor_calculo_v2.py:1896-1897`.

Diante disso, a decisão necessária é entre reconhecer documentalmente a classe objetiva de turnos que cruza a meia-noite como alcance da fatia, com nova medida para provar os limites, ou encaminhar os pares cuja distinção segue indeterminada ao admin, com custo de manter trabalho potencialmente válido em aberto até a confirmação. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1453-1460`, `x_4_avais.txt:3995`.

## 18/12 12:18 · sessao f3ab23684642 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Construção c69 entregue na cópia autorizada.

- Julgamento diário da L-084 integrado à pausa e à janela. `app/ponto/motor_calculo_v2.py:1671`
- Oito casos da tabela G escritos e curas D9 preservadas. `app/ponto/tests/test_intervalo_pre_assinalado.py:1131`
- Quinze mutantes conferidos com `git apply --check`. [r.md](./r.md)

**Achado:** o contraexemplo de 90 minutos de HE paga permanece pela leitura do código, conforme o escopo autorizado. `app/ponto/motor_calculo_v2.py:3859`

RED executado, morte dos mutantes, suíte e impacto de frota [nao verificado]. Certificação reservada ao Code e ao opus. [nao verificado]

## 18/12 12:17 · sessao 305bf3018d6f · - · - · origem=Ronald (tmux)

**Questão 2.** O aval delimita nominalmente os 11 pares do caso de origem. Os outros três domingos têm a mesma geometria e coerência, segundo o raspado, mas estão fora da lista nominal. Pela redação vigente, vão à lista do admin até que a lacuna do predicado seja resolvida. `x_4_avais.txt:3995`.

A competência 10 pode ter seu gravado recalculado. O aval posterior libera 10 e 11 pela L-113, mantendo somente a guarda da 09. `x_4_avais.txt:3979`, `app/ponto/services/fechamento.py:39-53`.

- A sonda calcula em memória com `somente_leitura=True` e `lavrar_dias_pagos=False`. `app/ponto/services/fechamento.py:746`, `:1383-1389`.
- A porta automática da batida chama o escritor mensal, que pode persistir `FechamentoMensal` e `DiaPago`, inclusive em competência exportada. `app/ponto/registro_batida.py:267-277`, `app/ponto/services/fechamento.py:2266-2267`, `:1390-1427`, `:1453-1468`.
- A exportação anterior é preservada e mudanças do gravado são destinadas à Pauta DP. `app/ponto/services/fechamento.py:698-717`, `:613-624`, `:1559-1560`.
- A guarda da regeneração de célula e o veto E4B têm alcance próprio. `app/ponto/portas/celula.py:244-251`, `app/ponto/services/fechamento.py:2293-2309`.

Se ocorreu regravação efetiva em produção na competência 10, **[nao verificado]**.

## 18/12 11:56 · sessao 922e51d805df · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar a excecao de HE da c68 e alimentar a pausa pelo julgamento diario da L-084 | onde: app/ponto/motor_calculo_v2.py:2186

## A. Conferência do aval INTERVALO-PERGUNTA-A-L084-1812-1145

| Referência | Conferência independente |
|---|---|
| L-084 | Correta. Exige ambas as pontas estritamente acima de 3 h dos marcos. `app/docs/LEIS.md:118` |
| Juiz único | Existe no sítio indicado. `app/ponto/motor_calculo_v2.py:2186` |
| Janela de HE | As chamadas existentes julgam o par e o dia, respectivamente. `app/ponto/motor_calculo_v2.py:1749,1790` |
| L-097 | O dia L-084 fica dispensado do recorte da janela. `app/docs/LEIS.md:117-118` |
| L-031 e complemento | Cadastro decide a pausa não batida. Pausa batida a menor indeniza sem tolerância pela regra geral. `app/docs/LEIS.md:79-81` |
| L-032 | Fundamenta o desconto cadastral nos dias descritos pelo cadastro. `app/docs/LEIS.md:82` |
| L-131 | Déficit diário atribuído ao período após o último vão reconhecido. `app/docs/LEIS.md:154` |
| L-099 | Cadastro inconsistente vai à lista do admin. `app/docs/LEIS.md:124` |
| ATA-X-TURNO-PAUSA | A referência existe e a obra está interrompida. `app/docs/BACKLOG.md:1930` |
| CLAUDE.md | Juiz único, escopo literal, RED, aval explícito do motor e proteção das exportadas conferem. `CLAUDE.md:12-43,119,162-180,189-212` |
| CORTES.md | Confirma o escopo sem PAR e o tratamento do turno curto. `app/docs/CORTES.md:702,708` |

**Sem DIVERGE no aval novo.** O corte literal estabelece a preservação do resultado da MAIN como exceção para o dia L-084, inclusive quanto à indenização. Sua aplicação prevalece dentro desse alcance. `x_1:item 1`, `CLAUDE.md:208-212`

**Sim, x_1 supera x_6 item 2 somente nos dias L-084.** Nos demais dias permanece o desconto da parcela alcançada e a regra normal de HE. `x_1:itens 1-2`, `x_6:item 2`

A confirmação independente do hash Git, o registro dos avais de 18/12 em CORTES.md e os números produtivos de col1023 estão [nao verificado].

## B. Complementos ao x_9

As fórmulas dos quatro motores conferem, com duas ressalvas:

- **Partido:** quando as batidas adjacentes pertencem ao mesmo turno, mas o vão não consta dos intervalos reconhecidos, a MAIN usa `gap_min = 0` e pode indenizar o mínimo integral. `app/ponto/motor_calculo_v2.py:3271-3297`
- O mínimo antigo consulta o previsto pela data de `e` no Comercial e 12x36, ou pela saída anterior no Partido. Trocar essa alimentação pelo dia atribuído pode alterar o resultado que x_1 manda preservar. `app/ponto/motor_calculo_v2.py:1399,3074,3286,3540`

## C. Complementos ao encaixe

Há dois pontos adicionais indispensáveis.

- **A publicação precisa sair do julgamento diário.** O ramo individual da janela apenas contabiliza a dispensa. A pontualidade pode eliminar o marco de saída por proximidade à pausa, impedindo a acusação posterior. Isso alcança justamente a geometria do exemplo col1023. `app/ponto/motor_calculo_v2.py:1749-1758,2426-2429`
- Separar a alimentação dos operandos da vigência da janela, reaproveitando o julgamento de `:1769-1814`. Entregar seu resultado à preparação dos pares e à apuração diária. Usar `_l084_do_dia_acusado` para publicar uma vez e impedir nova acusação pela pontualidade. O contador `_janela_fora_por_l084` continua contando os dias efetivamente dispensados da janela. `app/ponto/motor_calculo_v2.py:1792-1814,2241-2257,2556,2658`

Atenção a `chave_da_pausa`. Sua guarda atual pode perder um dia legitimamente herdado quando a entrada não consta originalmente do mapa. A resposta deve acompanhar `origem_julgada` e chegar também ao crédito R3. `x_2:motor_calculo_v2.py:2861-2867,2894-2908,3006-3028`

## D. Complemento ao descarte da c68

O descarte e a preservação enumerados em x_9 conferem.

A cura D9 da precedência tem alcance específico. A chave do par é publicada quando `_dmap.get(ent) == dia`. A família das entradas E com dia geométrico divergente permanece na fila descrita pelo x_4. `x_3:motor_calculo_v2.py:745-760`, `x_4:FILA item 1` [nao verificado]

A reivindicação exclusiva permanece necessária, com a substituição da comparação de distância pela chamada ao juiz existente. `x_3:turnos.py:1808-1823`, `app/escala/utils.py:636-642`

## E. Correção de precisão

O contraexemplo do x_9 confirma **+90 min de HE50 paga** dentro da janela efetiva após o desconto parcial. `app/ponto/motor_calculo_v2.py:3691-3715`, `x_2:motor_calculo_v2.py:2188-2240`

Os 60 min indicados como pendentes são seguramente `minutos_fora_janela` no motor. A publicação no espelho depende da atribuição das células e das guardas do relato. A pendência efetivamente publicada nesse cadastro legado está [nao verificado]. `app/ponto/janela_he.py:192-201,278-398`

A L-099 determina o destino do cadastro inválido. `app/docs/LEIS.md:124`

## F. Complementos ao censo

**leitores:**

- Medição e DIFF — `app/core/medida_leitor_do_dia.py:53`, `app/ponto/management/commands/diff_calculador.py:254`, `app/ponto/management/commands/diff_janela_he.py:70`, `app/ponto/management/commands/diff_reclassificar_partido.py:223`.
- Lista administrativa — `app/escala/services/cadastro_realidade.py:447-450`.

**escritores:**

- Apuração própria das rubricas no calculador — `app/ponto/calculador/regras.py:829-830,862-867`. Na obra passa a consumir os valores apurados pelo motor. `x_2:regras.py:775-797,850-860`.
- Composição efetiva da lista CxR — `app/ponto/services/fechamento.py:423`.

## G. Complementos aos REDs

| Caso | Asserção adicional em minutos |
|---|---|
| Pares partidos, figura col577 do x_9 | Comercial: trabalhado 438, desconto 0, devido 0, suprimido 0, indenizado 0. Os dois trechos de 267 e 171 minutos ficam abaixo do gatilho de indenização da MAIN. `app/ponto/motor_calculo_v2.py:2801-2855,3530-3551` |
| Janela desligada | Exigir uma publicação de L-084 em CxR, inclusive quando a própria pontualidade deixa de ter marco de saída. `app/ponto/motor_calculo_v2.py:1720-1722,2426-2429`, `x_1:item 1` |
| Partido com vão não reconhecido dentro do mesmo turno | Com mínimo 60, confirmar indenização 60 pela fórmula antiga quando `gap_min = 0`. `app/ponto/motor_calculo_v2.py:3271-3297` |

Pronto produtivo, partição dos 15 dias/814 minutos, impacto por competência e execução dos REDs [nao verificado].

perguntas de lei: 0

## 18/12 11:56 · sessao 7b26f7dbdf86 · O317 · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: resolver as pendencias da D10 e submeter a construcao ao Code | onde: app/colaboradores/management/commands/corrigir_escala_retroativa.py:164

**O317 f2 — construção parcial entregue na cópia.**

Base conferida em `2d9c78993194191002b7be336356ada980aa37c3`.

### Construção

- Consulta e publicação da cobertura incorporadas ao escritor mensal, sob a trava do colaborador. `app/ponto/services/fechamento.py:798,1023,1761`
- Contexto transacional com sentinelas sujeitas ao rollback e propagação pelos callbacks. `app/ponto/services/efeito_mensal.py:43,90,99,127`
- Prova ampliada para batidas, células, ausências, HE, vínculos, CCT, calendário e gravado. `app/ponto/services/fechamento.py:636,701,713`
- Integração da REGEN, dos efeitos de célula, do julgamento adiado e do E4B. `app/ponto/portas/regen_exportada.py:281` · `app/ponto/portas/celula.py:631,817` · `app/ponto/services/cartorio.py:2437` · `app/chamados/services/foto_e4b.py:73`
- Retirada do transporte anterior pela instância do colaborador, com adaptação do teste de obrigatoriedade do relógio da REGEN. `app/ponto/registro_batida.py:254` · `app/chamados/tests/test_dia_batida_c1.py:109`

### Bloqueios

| Item | Pendência |
|---|---|
| D10 — correção retroativa | O command carece de atomic externo envolvendo regeneração e reconciliação. Está fora dos arquivos autorizados. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164,231,238,243` |
| D10 — ausência | O callback de ausência também pode desencadear julgamento e perder o contexto. Seu produtor está fora dos arquivos autorizados. `app/ponto/signals.py:289,311` |
| R32 | A base Obriga `--sem-recalculo` no apply. Construí o teste pelos julgamentos efetivamente despachados pelo command. `app/ponto/management/commands/celula_veredito_velho.py:119` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1304` |
| R37 | Falta montar o julgamento realmente adiado que conserve os insumos e produza outro despacho financeiro. [nao verificado] |
| D6 | Falta cobrir o pedido durável emitido depois da lavra direta equivalente. `app/ponto/services/fechamento.py:738,1760` |
| D7 | Falta garantir a exclusão de todos os ensaios revertidos que chamam o escritor com colaborador nomeado. `app/ponto/services/fechamento.py:760` |

A completude transitiva da prova dos insumos e a igualdade financeira sob concorrência continuam [nao verificado].

### Matriz de testes [nao verificado]

Todos os resultados comportamentais, RED e mutantes estão **[nao verificado]**. Os testes estão preparados para execução pelo Code. [nao verificado]

| Casos | Local em `app/chamados/tests/test_o317_b1_lavra_unica.py` |
|---|---:|
| R14, R20 | 751 |
| R15–R18 | 763, 782, 793, 803 |
| R19 — três formatos sintéticos do x_5 | 822 |
| R21–R23 | 960, 999, 857 |
| R24 | 870, 1157 |
| R25–R27 | 1282, 1177, 882 |
| R28–R29 | 1014, 610 |
| R30–R35 | 1192, 1038, 1304, 899, 1051, 1071 |
| R36, R38 | 1216, 1121 |
| Savepoint, rollback externo, autocommit e callbacks encadeados | 918, 240, 952, 929, 936 |
| E4B recusado após fotografia e concorrência | 1138, 1237 |
| Ajuste automático, desfazer, feriado e município | 1318, 1344, 1363 |

A comparação posterior usa o próprio escritor financeiro e os valores mensais e diários gravados. `app/chamados/tests/test_o317_b1_lavra_unica.py:736,745`

O bloco inicial de RED foi escrito antes da cura. Os casos complementares foram acrescentados durante a construção. A execução do RED-CERTO permanece pendente.

### Verificação estática

- AST dos 13 arquivos alterados passou. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Os sete patches abaixo passaram em `git apply --check` contra a cópia construída.

Certificação da suíte e morte dos mutantes pelo Code [nao verificado]. As contagens finais dos três pares do x_5 em produção também estão [nao verificado]. [nao verificado]

## Mutantes f2

**f2_d1_escritor_sem_consulta** — R14, linha 751. Suprime a consulta central da cobertura em competência aberta.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1020,7 +1020,7 @@
         if ato is not None:
             # Em competência guardada a cobertura só pode ser usada depois
             # de percorrer o portão e suas verificações de precedência.
-            if (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
+            if False and (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
                 _entregar_cobertura(ato, colab, mes, ano, prova, _agora_da_passada, lavras_completas, pautas_dp)
                 continue
             entrada_lavra = _fotografar_insumos_da_lavra(colab, mes, ano, agora=_agora_da_passada)
```

**f2_d2_callback_sem_contexto** — teste de callback encadeado, linha 929. Retira a propagação do contexto. [nao verificado]

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2473,7 +2473,7 @@
                     colaborador_id, dia, campo, motivo, _e)
 
     try:
-        callback = contexto.envolver(_rodar)
+        callback = _rodar
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
         else:
```

**f2_d3_publicacao_sem_savepoint** — teste de savepoint revertido, linha 918. Torna a publicação imediata, escapando ao rollback. [nao verificado]

```diff
diff --git a/app/ponto/services/efeito_mensal.py b/app/ponto/services/efeito_mensal.py
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -97,7 +97,7 @@
         return self.confirmadas.get(chave)
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk):
         self._registrar(_PedidoDoAto(pk))
```

**f2_d4_prova_ignora_insumos** — R16, R34 e R35, linhas 782, 1051 e 1071. Aceita a prova sem conferir os insumos atuais.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -717,8 +717,7 @@
         return False
     try:
         with transaction.atomic():
-            return (insumos['entrada'] == _insumos_da_lavra(colab, mes, ano, agora=timezone.now())
-                    and insumos['gravado'] == _gravado_da_lavra(colab, mes, ano))
+            return True
     except Exception:
         logger.exception('prova da lavra não pôde ser conferida colab=%s %02d/%s', colab.pk, mes, ano)
         return False
```

**f2_d5_publica_grade_incompleta** — R33, linha 899. Permite publicação após falha da grade.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1743,9 +1743,7 @@
                 pauta_lavrada = {'mes': mes, 'ano': ano, 'pauta_id': pauta.pk} if pauta is not None else None
                 if pauta_lavrada is not None and pautas_dp is not None:
                     pautas_dp.append(pauta_lavrada)
-                if (not somente_leitura and not falhou_oraculo
-                        and all(getattr(fechamento, campo) is not None for campo in
-                                ('minutos_previstos', 'minutos_abonados', 'minutos_realizados'))):
+                if not somente_leitura and not falhou_oraculo:
                     completa = {'janela': [_data_ini.isoformat(), _data_fim.isoformat()],
                                 'feriados': _feriados_da_lavra((_data_ini, _data_fim), _feriados_lote)}
                     prova_completa = (entrada_lavra is not None
```

**f2_d6_perde_efeitos** — R24 e R28, linhas 870 e 1014. Retira a baixa durável e perde o `apos_lavra` da solicitação coberta.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -750,7 +750,6 @@
 
 
 def _entregar_cobertura(ato, colab, mes, ano, prova, agora, lavras_completas, pautas_dp):
-    _baixar_pedidos_da_lavra(ato, colab, mes, ano, agora)
     if lavras_completas is not None:
         lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = prova
     if pautas_dp is not None and prova['pauta'] is not None and prova['pauta'] not in pautas_dp:
@@ -1757,7 +1756,6 @@
                     if prova_completa:
                         completa.update(entrada=entrada_lavra, gravado=_gravado_da_lavra(colab, mes, ano),
                                         pauta=pauta_lavrada)
-                        _baixar_pedidos_da_lavra(ato, colab, mes, ano, _agora_da_passada)
                         ato.publicar(chave_lavra, completa)
                     if lavras_completas is not None and (ato is None or prova_completa):
                         lavras_completas[chave_lavra] = completa
@@ -2429,7 +2427,7 @@
         if not coberto and barrados.get(colaborador.pk) != 'competencia_entregue':
             raise RuntimeError('evento %s sem lavra: colab=%s competencia=%02d/%s veto=%s'
                                % (motivo, colaborador.pk, _m, _a, barrados.get(colaborador.pk)))
-        if apos_lavra is not None and coberto:
+        if apos_lavra is not None and lavrados:
             apos_lavra(colaborador, _m, _a)
         _log.getLogger(__name__).info(
             'fechamento por evento: colab=%s competencia=%02d/%s motivo=%s',
```

**f2_d7_mapa_entre_atos** — R17, linha 793. Compartilha confirmações entre atos independentes.

```diff
diff --git a/app/ponto/services/efeito_mensal.py b/app/ponto/services/efeito_mensal.py
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -68,8 +68,9 @@
 
 
 class ContextoDaLavra:
+    confirmadas = {}
+
     def __init__(self):
-        self.confirmadas = {}
         self.pedidos = set()
 
     @contextmanager
```

**Estado da entrega:** diff disponível na cópia, base preservada. PRONTO da O317 f2 pendente. A sessão do Code deverá estabelecer os RED por asserção, a morte individual dos mutantes e a igualdade financeira.

## 18/12 11:52 · sessao b471e5dc6d1d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda na sombra | onde: app/ponto/turnos.py:1453

```python
# MOTOR-LE-O-TURNO 1/N — sonda do criterio (iii).
# Executar pelo shell Django da sombra, sobre a main 797365f92 [nao verificado].
import datetime as dt
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, nullcontext
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from ponto import turnos as T, janela_he as J, janelas
from ponto.models import Batida, DecisaoHE
from ponto.motor_calculo_v2 import MotorBase as M
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as H
from ponto.services.veredito_celula import _marcos_do_dia

D = dt.date
ORIGEM = {
    (129, D(2026, m, d))
    for m, d in [(10, 25), (11, 1), (11, 2), (11, 8), (11, 15), (11, 29)]
} | {
    (155, D(2026, m, d))
    for m, d in [(10, 25), (11, 1), (11, 15), (11, 22), (11, 29)]
}
CONTROLES = {
    (879, D(2026, 10, 16)),
    (924, D(2026, 9, 21)),
    (934, D(2026, 10, 16)),
    (988, D(2026, 10, 29)),
    (451, D(2026, 10, 23)),
}

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
TETO = T._teto_da_jornada
APURAR = F.apurar_por_fatia
DOBRA = DP.dobra_da_folga_feriado
JPAR = M._janela_do_par
falhas = []
linhas = []

def emitir(rotulo, obj):
    print(rotulo, json.dumps(obj, default=lambda v: v.isoformat(),
                             ensure_ascii=True, sort_keys=True))

def local(b):
    return timezone.localtime(b.timestamp)

def chave(p):
    return p['entrada'].pk, p['saida'].pk

def sem_teto():
    # Mesmo patch de x_1; preserva o envelope entregue pelo chamador.
    # app/ponto/turnos.py:73, :1440
    return patch.object(T, '_teto_da_jornada', lambda m, c: (c, False))

def competencia(d, emp):
    fim = janelas.janela_atual(d, emp)[1]
    return fim.year, fim.month

def censo():
    # Universo da C9, por janela da empresa e identidade das batidas.
    # app/ponto/services/teto_na_lista.py:39
    # app/ponto/janelas.py:66
    # turnos_do_colab(colab, ini, fim, celulas=None, *, ..., ate=None)
    # app/ponto/turnos.py:1864
    grupos = defaultdict(list)
    nominais = ORIGEM | CONTROLES

    for emp in Empresa.objects.all().order_by('pk'):
        ini = janelas.janela_fechamento(10, 2026, emp)[0]
        fim = min(janelas.janela_fechamento(12, 2026, emp)[1], HOJE)
        lo, hi = T.janela_com_pad(ini, fim)
        ids = set(Batida.objects.filter(
            colaborador__empresa_id=emp.pk,
            timestamp__gte=timezone.make_aware(dt.datetime.combine(lo, dt.time.min)),
            timestamp__lt=timezone.make_aware(
                dt.datetime.combine(hi + dt.timedelta(days=1), dt.time.min)),
            timestamp__lte=AGORA,
        ).order_by().values_list('colaborador_id', flat=True))

        ids.update(Colaborador._base_manager.filter(
            empresa_id=emp.pk,
            pk__in={cid for cid, _ in nominais},
        ).values_list('pk', flat=True))

        for cid in sorted(ids):
            ds = {d for c, d in nominais if c == cid}
            dc = {d for c, d in CONTROLES if c == cid}
            a, z = min({ini} | ds), max({fim} | ds)
            try:
                with transaction.atomic():
                    ts = T.turnos_do_colab(cid, a, z, ate=AGORA)
                    pares = {}
                    # pares_separados_pelo_teto(turnos)
                    # app/ponto/turnos.py:190
                    for p in T.pares_separados_pelo_teto(ts):
                        d = p['data_turno']
                        ano, mes = competencia(d, emp)
                        if (ano == 2026 and mes in (10, 11, 12)) or d in ds:
                            p['separado'] = True
                            pares[chave(p)] = p

                    if dc:
                        with sem_teto():
                            ts2 = T.turnos_do_colab(cid, a, z, ate=AGORA)

                        # Controles do laudo podem ter outro pareamento.
                        # Ler os pares efetivamente entregues pelos dois cenarios.
                        for t in [*ts, *ts2]:
                            if (t.data_turno not in dc or
                                    t.entrada is None or t.saida is None):
                                continue
                            k = (t.entrada.pk, t.saida.pk)
                            pares.setdefault(k, dict(
                                data_turno=t.data_turno,
                                entrada=t.entrada, saida=t.saida,
                                separado=False,
                            ))

                    for p in pares.values():
                        grupos[(cid, *competencia(p['data_turno'], emp))].append(p)

                    for d in dc - {p['data_turno'] for p in pares.values()}:
                        # Controle nominal sem par identificavel no dia.
                        grupos[(cid, *competencia(d, emp))].append(dict(
                            data_turno=d, entrada=None, saida=None,
                            separado=False,
                        ))
            except Exception as exc:
                falhas.append([cid, 'censo', type(exc).__name__])

    return grupos

def geometria(c, p):
    d = p['data_turno']
    e, s = local(p['entrada']), local(p['saida'])

    # Autoridade usada pela fila de flip.
    # _marcos_do_dia(colaborador, data)
    # app/ponto/services/veredito_celula.py:23
    _, mk_flip, _ = _marcos_do_dia(c, d)

    # Nos separados, ler os marcos exatamente carimbados pelo pareador.
    # app/ponto/turnos.py:172, :190
    mk = (p['saida']._separada_pelo_teto[1]
          if p['separado'] else mk_flip)
    hi, hf = (mk or (None, None))[:2]

    teto, do_dia = TETO(mk, T.ENVELOPE_FECHO_SEGUNDOS)
    vao = (s - e).total_seconds()
    # marco_no_dia(instante, hora, dia=None)
    # marco_de_saida(saida, hi, hf, entrada, dia=None)
    # app/ponto/janela_he.py:20, :41
    me = J.marco_no_dia(e, hi, d)
    ms = J.marco_de_saida(s, hi, hf, e, dia=d)

    # perto_do_marco(marco, instante, tol_min=RAIO_DO_MARCO_MIN)
    # app/escala/regua_defesa.py:387, :437
    perto = perto_do_marco(ms, s)
    ancorado = bool(ms and abs((s - ms).total_seconds()) <=
                    RAIO_DO_MARCO_MIN * 60)
    vao_no_marco = (s - me).total_seconds() if me else None
    cabe = bool(do_dia and vao_no_marco is not None and
                0 <= vao_no_marco <= teto)
    ii = bool(do_dia and vao > teto and me and e < me
              and perto and ancorado and cabe)

    # decidir_tipo_estrito(marcos, ts_local, tipo_gravado, ...)
    # tipo_por_marcos(marcos, ts_local, tipo_cliente, tol_min=30)
    # app/ponto/turnos.py:2485, :2512
    tipos = []
    for b in (p['entrada'], p['saida']):
        tipos.append(dict(
            gravado=b.tipo,
            estrito=T.decidir_tipo_estrito(mk_flip, local(b), b.tipo),
            por_marcos=T.tipo_por_marcos(mk_flip, local(b), b.tipo),
        ))
    coerente = ([v['estrito'] for v in tipos] == ['E', 'S']
                if mk_flip else None)

    return dict(
        marcos=dict(carimbo_ou_cadastro=mk, flip=mk_flip,
                    entrada=me, saida=ms),
        teto=dict(minutos=teto / 60, do_dia=do_dia),
        vao=vao / 60,
        geometria=dict(perto_do_marco=perto, ancorado=ancorado,
                       vao_com_entrada_no_marco_min=(
                           vao_no_marco / 60 if vao_no_marco is not None else None),
                       cabe=cabe),
        ii=ii,
        decidir_tipo_estrito=dict(
            entrada=tipos[0], saida=tipos[1],
            coerente_com_par=coerente,
            sem_flip=all(v['gravado'] == v['estrito'] for v in tipos),
        ),
    )

def calcular(cid, ano, mes, pares, relaxar):
    alvo = {
        (local(p['entrada']), local(p['saida']))
        for p in pares if p['entrada'] is not None
    }
    apuracoes, dobras = [], []
    vistos = defaultdict(list)

    # apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas,
    #                 montar_motor, *, competencia=None, ...)
    # app/ponto/services/fechamento.py:167, :991
    def apurar(*a, **kw):
        r = APURAR(*a, **kw)
        if a[0].pk == cid and kw.get('competencia') == (ano, mes):
            apuracoes.append(r)
        return r

    # dobra_da_folga_feriado(ft_feriado, dia_da_jornada=None)
    # app/ponto/services/dia_pago.py:139
    def dobra(*a, **kw):
        r = DOBRA(*a, **kw)
        dobras.extend(r)
        return r

    # Observar os retornos REAIS, inclusive a linha exata do None.
    # _janela_do_dia(self, entrada, saida=None) :1677
    # _entrada_efetiva(self, entrada, saida=None, _j=Ellipsis) :1860
    # _saida_efetiva(self, entrada, saida, _j=Ellipsis,
    #               *, com_base_da_he=False) :1900
    # _janela_do_par(self, entrada, saida=None, *, com_base_da_he=False) :1950
    # Todas em app/ponto/motor_calculo_v2.py.
    codigos = {
        M._janela_do_dia.__code__: 'janela',
        M._empresa_da_janela_do_dia.__code__: 'empresa',
        M._entrada_efetiva.__code__: 'entrada_efetiva',
        M._saida_efetiva.__code__: 'saida_efetiva',
    }
    motivos = {
        1708: 'entrada ausente',
        1714: 'folga',
        1722: 'empresa/janela/vigencia',
        1725: 'sem leitor de marcos',
        1729: 'falha do leitor de marcos',
        1733: 'sem hi',
        1758: 'L-084 do par',
        1813: 'L-084 do dia',
    }

    def observar(self, entrada, saida=None, *, com_base_da_he=False):
        k = (entrada, saida)
        if k not in alvo or not relaxar:
            return JPAR(self, entrada, saida,
                        com_base_da_he=com_base_da_he)

        rastro = {}

        def trace(frame, event, arg):
            nome = codigos.get(frame.f_code)
            if nome is None:
                return None
            if event == 'return':
                rastro[nome] = dict(linha=frame.f_lineno,
                                    retorno=arg if nome != 'empresa' else None)
            return trace

        anterior = sys.gettrace()
        sys.settrace(trace)
        try:
            r = JPAR(self, entrada, saida,
                     com_base_da_he=com_base_da_he)
        finally:
            sys.settrace(anterior)

        j = rastro['janela']['retorno']
        linha = rastro['janela']['linha']
        motivo = motivos.get(linha, '[nao verificado]') if j is None else None

        if linha == 1722:
            emp = getattr(self, '_empresa_da_janela', None)
            if emp is None:
                motivo = 'empresa ausente ou erro de leitura'
            elif not emp.janela_he_ativa:
                motivo = 'janela desligada'
            else:
                motivo = 'sem vigencia no dia'

        base_saida = r[4] if com_base_da_he else r[1]
        leitura = dict(
            motor=type(self).__name__,
            dia_juiz=self._dia_do_turno_do_par(entrada)[1],
            janela=j,
            motivo_none=motivo,
            linha_janela=linha,
            entrada_efetiva=rastro['entrada_efetiva']['retorno'],
            saida_efetiva=rastro['saida_efetiva']['retorno'],
            minutos_fora_antes=r[2],
            minutos_fora_depois=r[3],
            saida_base_he=base_saida,
            minutos_depois_fora_base_he=(
                (saida - base_saida).total_seconds() / 60),
            autorizado=j['autorizado'] if j else None,
            decisoes_lidas=(getattr(self, '_he_decisoes', None) is not None),
        )
        if leitura not in vistos[k]:
            vistos[k].append(leitura)
        return r

    # Cada passagem recebe nova carga ORM e novos motores.
    # app/ponto/services/fechamento.py:961, :977
    with ExitStack() as stack:
        stack.enter_context(sem_teto() if relaxar else nullcontext())
        with patch.object(F, 'apurar_por_fatia', apurar), \
                patch.object(DP, 'dobra_da_folga_feriado', dobra), \
                patch.object(M, '_janela_do_par', observar):

            # recalcular_fechamento_mes(mes, ano, ..., somente_leitura,
            #                           retornar_objeto, *, propagar_falha,
            #                           calcular_devido, agora, ...)
            # app/ponto/services/fechamento.py:648
            mensal = F.recalcular_fechamento_mes(
                mes, ano, colaborador_ids=[cid],
                somente_leitura=True, lavrar_dias_pagos=False,
                retornar_objeto=True, propagar_falha=True,
                calcular_devido=True, agora=AGORA,
            )

        if cid not in mensal or len(apuracoes) != 1:
            raise RuntimeError('apuracao ausente ou ambigua')

        r = apuracoes[0].resultado
        he = defaultdict(lambda: dict(
            he50=0.0, he100=0.0, he100_feriado=0.0))
        periodos = defaultdict(list)

        # Mesmas rubricas e mesmo dia do juiz consumidos pelo mensal/DiaPago.
        # app/ponto/services/fechamento.py:1217, :1231
        # app/ponto/services/dia_pago.py:109, :204
        for p in r.periodos:
            d = DP._dia_de(p, r.dia_da_jornada)
            he[d]['he50'] += p.minutos_extra_50 or 0
            he[d]['he100'] += p.minutos_extra_100 or 0
            he[d]['he100_feriado'] += p.minutos_extra_100_feriado or 0

        ids_ft = {id(p) for p in r.periodos_ft}
        for f, minutos, _ in dobras:
            if id(f.periodo) in ids_ft:
                d = DP._dia_de(f.periodo, r.dia_da_jornada)
                he[d]['he100'] += minutos
                he[d]['he100_feriado'] += minutos

        for p in r.periodos + r.periodos_ft:
            if p.entrada is not None and p.saida is not None:
                periodos[(p.entrada, p.saida)].append(
                    r.dia_da_jornada.get(id(p)))

        for campo, rubrica in (
            ('horas_extras_50', 'he50'),
            ('horas_extras_100', 'he100'),
            ('horas_extras_100_feriado', 'he100_feriado'),
        ):
            total = round(sum(v[rubrica] for v in he.values()) / 60, 2)
            if total != round(float(getattr(mensal[cid], campo) or 0), 2):
                falhas.append([cid, ano, mes, relaxar,
                               'soma_diaria_diverge_mensal', rubrica])

        pendentes = {}
        if relaxar:
            # Leitor da pendencia que alimenta a Gestao de HE.
            # dias_na_janela(colaborador, ini, fim, ano, agora)
            # _linha_do_colaborador(colaborador, dias_na_competencia, decisoes)
            # app/ponto/services/he_pendente_lavrado.py:76, :98
            c = Colaborador._base_manager.get(pk=cid)
            ini, fim = janelas.janela_fechamento(mes, ano, c.empresa)
            decisoes = {
                (cid, q.data): q
                for q in DecisaoHE.objects.vigentes().filter(
                    colaborador_id=cid, data__range=(ini, fim))
            }
            dias = H.dias_na_janela(c, ini, fim, ano, AGORA)
            retrato = H._linha_do_colaborador(c, dias, decisoes)
            # Projetar exclusivamente os campos sem identificacao pessoal.
            por_data = {D.fromisoformat(v['data']): v
                        for v in (retrato or {}).get('dias', [])}
            for d, _ in dias:
                decisao = decisoes.get((cid, d))
                estado = getattr(decisao, 'estado', None) or 'sem_decisao'
                v = por_data.get(d, {})
                minutos = v.get('minutos', 0)
                pendentes[d] = dict(
                    estado=estado, minutos_fora=minutos,
                    minutos_sem_decisao=(
                        minutos if estado == 'sem_decisao' else 0),
                    pontas=v.get('pontas', []),
                )

    return he, vistos, periodos, pendentes

def criterio_i(obs, pend, e, s, d):
    # Predicado de auditoria de x_3 B, lendo o recorte e a pendencia.
    # app/ponto/janela_he.py:78, :86, :107, :150
    # app/ponto/motor_calculo_v2.py:1885, :1935, :1947
    if obs is None:
        return None
    j = obs['janela']
    if j is None or obs['autorizado']:
        return False
    if not obs['decisoes_lidas'] or pend is None:
        return None
    if j['dia'] != d or j['marco_saida'] is None:
        return False

    antes = obs['minutos_fora_antes']
    sobra_depois = J.minutos_fora_da_extra(
        J.minutos_apos_o_marco(s, j['marco_saida']),
        j['extra_depois'],
    )
    exige_recorte_saida = not J.dentro_da_janela(sobra_depois, j['piso'])
    limite_saida = j['marco_saida'] + dt.timedelta(minutes=j['extra_depois'])
    protege_saida = (
        not exige_recorte_saida or
        (j['saida_ativa'] and obs['saida_base_he'] <= limite_saida)
    )

    def publicada(instante, sentido): [nao verificado]
        return any(x['sentido'] == sentido and
                   x['hora'] == instante.strftime('%H:%M') and
                   x['minutos'] > 0 for x in pend['pontas'])

    return bool(
        antes > 0 and obs['entrada_efetiva'][0] > e
        and protege_saida
        and pend['estado'] == 'sem_decisao'
        and publicada(e, 'antes') [nao verificado]
        and (not exige_recorte_saida or publicada(s, 'depois')) [nao verificado]
    )

def medir_grupo(cid, ano, mes, pares):
    com = sem = obs = periodos = pend = None
    try:
        with transaction.atomic():
            com, _, _, _ = calcular(cid, ano, mes, pares, False)
        with transaction.atomic():
            sem, obs, periodos, pend = calcular(cid, ano, mes, pares, True)
    except Exception as exc:
        falhas.append([cid, ano, mes, 'calculo', type(exc).__name__])

    for p in pares:
        d = p['data_turno']
        e, s = (local(p['entrada']), local(p['saida'])
                ) if p['entrada'] is not None else (None, None)
        k = (e, s)
        observacoes = obs.get(k, []) if obs is not None else []
        o = observacoes[0] if len(observacoes) == 1 else None
        dias_motor = periodos.get(k, []) if periodos is not None else []
        pendencia = pend.get(d) if pend is not None else None

        linha = dict(
            comp=f'{mes:02d}/{ano}',
            colab=cid, dia=d, entrada=e, saida=s,
            origem=(cid, d) in ORIGEM and p['separado'],
            controle=(cid, d) in CONTROLES,
            separado_pelo_teto=p['separado'],
            marcos=None, teto=None, vao=None, ii=None,
            decidir_tipo_estrito=None,
            janela=observacoes or '[nao verificado]',
            motor=o['motor'] if o else '[nao verificado]',
            dias_motor_sem_teto=dias_motor,
            he_com_teto=dict(com[d]) if com is not None else None,
            he_sem_teto=dict(sem[d]) if sem is not None else None,
            pendente_sem_teto=pendencia,
            unidade_he='minutos',
            i=None, iii=None,
        )

        if e is None:
            falhas.append([cid, str(d), 'controle_sem_par_identificado'])
        else:
            try:
                with transaction.atomic():
                    c = Colaborador._base_manager.get(pk=cid)
                    linha.update(geometria(c, p))

                    # Outra autoridade: papel publicado pela ata. [nao verificado]
                    # papel_por_minuto_da_ata(colab, ini, fim, ...)
                    # _papel_da_ata(b, papel_por_minuto)
                    # app/ponto/turnos.py:1562, :873
                    a, z = T.janela_com_pad(d, d)
                    papeis = T.papel_por_minuto_da_ata(cid, a, z)
                    linha['papel_ata'] = [
                        T._papel_da_ata(b, papeis)
                        for b in (p['entrada'], p['saida'])
                    ]

                if len(dias_motor) != 1 or dias_motor[0] != d:
                    falhas.append([cid, str(d), 'par_ou_dia_diverge_no_motor'])
                elif

[truncado em 20000 de 24806 caracteres]

## 18/12 11:50 · sessao 35758809a22f · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar a excecao de HE da c68, ligar a pausa ao juiz da L-084 e medir o impacto restante | onde: app/ponto/motor_calculo_v2.py:2186

## A. Conferência do aval

O aval x_1 confere com a lei viva dentro do seu alcance. A c68 ainda precisa de correção para realizá-lo.

| Referência | Conferência |
|---|---|
| L-084 | Correta. As duas pontas precisam estar a mais de 3 h dos respectivos marcos. `app/docs/LEIS.md:118` |
| Juiz único | Existe exatamente no sítio citado. `app/ponto/motor_calculo_v2.py:2186` |
| Leitor da janela | A chamada existe na linha 1749. O segundo sítio, indispensável para o dia de pares partidos, está na linha 1790. `app/ponto/motor_calculo_v2.py:1749-1790` |
| ATA-X-TURNO-PAUSA | Referência correta. Obra registrada e interrompida. `app/docs/BACKLOG.md:1930` |
| L-031 e L-032 | Regem a indenização e o desconto da pausa. O corte literal x_1 estabelece a exceção para o dia L-084. `app/docs/LEIS.md:79-82`, `x_1:item 1` |
| L-097 | Preserva a disciplina da HE pela janela, ressalvado o dia L-084. `app/docs/LEIS.md:117-118` |
| L-131 | Continua regendo a atribuição do déficit após o último vão reconhecido na apuração normal. `app/docs/LEIS.md:154` |
| L-099 | A divergência cadastral segue para a lista do admin. `app/docs/LEIS.md:124` |
| CLAUDE | O aval respeita origem, juiz único, escopo literal, RED e proteção das exportadas. `CLAUDE.md:11-39,118,162-180,199-201` |
| CORTES | A remontagem sem PAR e a regra do turno curto estão registradas. `app/docs/CORTES.md:702,708` |

**Sem DIVERGE de lei aberta no aval.** A expressão «vale o resultado da main» determina expressamente o comportamento excepcional do dia L-084, inclusive onde a fórmula antiga difere da L-031 complemento. Fora desse dia, continua valendo a apuração nova. `x_1:item 1`, `app/docs/LEIS.md:80,118`, `CLAUDE.md:210-212`

**Sim, x_1 supera x_6 item 2 somente nos dias L-084.** O recorte da pausa parcialmente alcançada continua devido nos demais dias. `x_1:itens 1-2`, `x_6:item 2`

O registro independente dos avais de 18/12 no CORTES.md, a identidade Git da cópia e a confirmação produtiva dos números de col1023 estão [nao verificado]. Os avais foram conferidos pelo texto fornecido.

## B. MAIN hoje — fórmula que deve ser preservada

Definições em minutos:

- `B` = duração bruta do par efetivo.
- `G` = soma dos intervalos reconhecidos, recortados ao par.
- `M` = mínimo do perfil, quando existente. Caso contrário, `max(cadastro nominal, piso_art71(previsto ou int(B)))`.
- `T(x)` = zero quando `x <= 10`, e `x` integral acima de 10.

Em dia L-084, a janela devolve as pontas reais e a base da HE coincide com o par integral. `app/ponto/motor_calculo_v2.py:1749-1758,1790-1814,1930-1933,2079-2084,2098-2158,69`

| Motor | Sem pausa batida | Com pausa batida |
|---|---|---|
| 12x36 | Desconto 0. Se `B > 360`, devido `M`, suprimido e indenizado `T(M)`. Senão, ambos zero. | Desconto `G` se `B > 360`. Devido `M` sob o mesmo gatilho. Suprimido e indenizado `T(max(0,M-G))`. |
| Comercial | Desconto 0. Se `B > 360`, devido `M`, suprimido e indenizado `T(M)`. | Desconto `G` se `B > 240`. Só calcula devido e déficit se `B-G > 360`. Indenização `T(max(0,M-G))`. |
| Partido | Desconto cadastral 0. Par único, indenização 0. | Trabalhado é a soma dos pares fechados. Para cada vão entre pares do mesmo turno, aplica `M` sobre a soma trabalhada do dia e indeniza `T(max(0,M-gap))` no sucessor. |
| Intermitente | Herda a fórmula do 12x36. | Herda a fórmula do 12x36. |

Fontes: `app/ponto/motor_calculo_v2.py:3053-3094,3198-3208,3253-3297,3509-3551,3868-3884`.

Ressalvas importantes:

- No Partido, `intra_descontada` permanece zero. O vão já está ausente da soma dos pares. A main pode indenizar mais de um vão elegível, pois o laço calcula o déficit por vão. `app/ponto/motor_calculo_v2.py:3198-3208,3257-3297`
- A main não possui campos persistidos em `PeriodoCalculo` para devido e suprimido. São resultados intermediários das fórmulas. `app/ponto/motor_calculo_v2.py:244-263,3074-3092`
- O Intermitente normalmente carece dos marcos necessários para caracterizar L-084. Sua fórmula herdada precisa ser preservada quando aplicável. `app/ponto/motor_calculo_v2.py:1723-1749,3868-3884`
- A flag `intervalo_indenizavel` não decide a indenização na main. Portanto, simplesmente zerar o desconto cadastral na c68, mantendo seu `_deficit_intervalo`, **não reproduz a main**. `app/ponto/motor_calculo_v2.py:911-950,3080-3092`, `x_2:motor_calculo_v2.py:2084-2090`

A HE normal continua usando o limite acrescido de `min(indenizado, intervalo já descontado do previsto)`. `app/ponto/motor_calculo_v2.py:2038-2056,3151,3429,3701`

## C. Menor encaixe no juiz existente

A publicação de `l084` pelo dicionário da janela da c68 é insuficiente. A main pode sair antes de julgar a L-084 quando a empresa tem a janela desligada. A c68 acrescenta ainda dependência da janela de saída. `app/ponto/motor_calculo_v2.py:1544-1567,1720-1722`, `x_2:motor_calculo_v2.py:1753-1755`

Proponho:

1. Extrair a alimentação do julgamento diário que já existe em `:1769-1814`. Usar o dia atribuído, os marcos originais e as bordas reconhecidas pelo juiz de turno. A única comparação continua sendo `_cadastro_nao_descreve(_de_b, _ds_b)`. `app/ponto/motor_calculo_v2.py:1769-1814,2186-2202`
2. Na montagem em duas passagens da obra, terminar a atribuição do dia antes de preparar a janela e a pausa. Transportar o resultado diário para ambas pelo agrupamento existente em `pares_por_dia`. O dia integralmente aceito pela ata tem precedência. `x_2:motor_calculo_v2.py:2852-2908,2954-2961,3020-3028`, `x_4:bloqueio 1`
3. A janela lê esse resultado antes de aplicar sua própria vigência. A pausa lê a mesma resposta, inclusive com ambas as flags de janela desligadas. O julgamento de um par isolado atualmente existente na janela continua distinto da classificação do dia para a pausa. Há controle explícito dessa distinção na main. `app/ponto/motor_calculo_v2.py:1749-1790`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:95-109`
4. Dia L-084 entra na fórmula da seção B dentro de `_intervalos_da_jornada`. Isso inclui desarmar o desconto pre-assinalado e preservar os gatilhos, o mínimo e a tolerância antigos. A c68 precisa também reproduzir a indenização por vão do Partido nessa exceção. `x_2:motor_calculo_v2.py:2166-2252`, `app/ponto/motor_calculo_v2.py:3067-3094,3253-3297,3530-3551`
5. Reutilizar `_l084_do_dia_acusado` para a publicação única do dia, inclusive na passagem de `aplicar_tolerancia`. A segunda leitura da janela em `Motor12x36ComEscala` pode ler `periodo.efetivo_entrada`, já carimbada. `app/ponto/motor_calculo_v2.py:1797-1814,2094-2096,2241-2257,2658,3845-3855`

**Falta saída.** A borda posicional reconhecida pela L-115 vale como saída do dia. Sem essa borda e sem saída final, o dia permanece aberto. Um fechamento intermediário usado no crédito R3 não prova, sozinho, a L-084 do dia. `app/docs/LEIS.md:158`, `app/ponto/motor_calculo_v2.py:1765-1790,2801-2855`

Sítios do motor que o encaixe exige:

- MAIN `:1677-1814`, `:2241-2257`, `:2656-2658`, `:3845-3855`.
- Obra `x_2:2133`, `:2166-2252`, `:2254-2274`, `:2954-3028`, `:3070-3116`.

O crédito R3 merece atenção adicional. A main transporta trabalhado, fora da janela e base da HE. A c68 transporta também os campos da pausa. É necessário preservar a resposta monetária da main no dia L-084. `x_2:motor_calculo_v2.py:3068-3116`

## D. O que sai e o que fica da c68

### Sai de x_3

| Trecho da candidata | Destino |
|---|---|
| `motor_calculo_v2.py:1691,1739-1755,1768-1812,1835-1842` | Retirar a publicação de `l084` condicionada à janela e à saída ativa. |
| `motor_calculo_v2.py:1875,1927` | Retirar os desvios dos clipadores associados à nova publicação. |
| `motor_calculo_v2.py:1949-1968,2133-2140` | A injeção de `_j` e o sexto elemento da janela perdem sua finalidade original. O encaixe diário pode aproveitar a preparação comum. |
| `motor_calculo_v2.py:2142-2150` | Retirar `_fim_da_base_liquida`. |
| `motor_calculo_v2.py:2166-2169` | A localização antecipada das janelas fica redundante com a retirada da comparação especial, pois `_intervalos_na_janela` já localiza ambos os extremos. |
| `motor_calculo_v2.py:2194,2207-2232,2271` | Retirar o sexto elemento, o cálculo `trabalhado-previsto`, a alteração do fim da base e a acusação especial de pausa parcial. |
| `janela_he.py:342-345,370-418` | Retirar a substituição da ponta geométrica, a chave especial de deduplicação e a exceção de publicação por sentido. |
| `services/espelho.py:760-764` | Restaurar a concatenação normal do relato. |
| `tests/test_intervalo_pre_assinalado.py:1150-1249` | Substituir os dois testes de pausa parcial L-084 pelos gabaritos do aval novo. |

Fontes dos trechos: `x_3_delta_c64_c68.patch`, `app/ponto/motor_calculo_v2.py:2135-2142`, `x_1:item 1`.

### Fica de x_3

- **D9, precedência da ata.** A chave temporária do par integralmente aceito, seu consumo após a montagem e a guarda contra a herança indevida. Corrigem o primeiro bloqueio da c64. `x_3:motor_calculo_v2.py:745-760,2798-2803,2894-2908`, `x_4:bloqueio 1`
- **D9, exclusividade da reivindicação.** A recusa da segunda ata precisa ocorrer mesmo quando a L-084 impede a emissão dos papéis. Ficam `reivindicadas`, a ordem das guardas e a propagação por `atas_recusadas`. `x_3:turnos.py:1708-1724,1738-1743,1808-1823`, `x_4:bloqueio 2`
- Ficam os dois REDs correspondentes à precedência e à reivindicação. `x_3:test_intervalo_pre_assinalado.py:1082-1149`

**Alcance do PROIBIDO.** As duas curas D9 sustentam o dia que a pausa precisa ler e já pertencem à obra avalizada. Entretanto, a comparação `all(_x > _MB.CADASTRO_NAO_DESCREVE_MIN ...)` deslocada pela c68 ainda constitui uma regra própria de distância fora do método. Deve chamar o método existente, pela forma já empregada na main: `_MB._cadastro_nao_descreve(_MB, *_dd)`, com a guarda das duas distâncias. `x_7:invariantes`, `x_1:PROIBIDO`, `x_3:turnos.py:1818-1823`, `app/escala/utils.py:636-642`

## E. Fora da L-084 — contraexemplo

**O recorte restante resolve o desconto na janela efetiva. A HE resultante ainda merece conferência.** Existe contraexemplo estático em que a HE paga sem decisão aumenta. `x_2:motor_calculo_v2.py:2188-2207,2233-2240`, `app/ponto/motor_calculo_v2.py:3691-3706`

Caso sintético de cadastro legado, Comercial, janela ativa, piso zero, sem autorização ou extra declarada:

- Marcos 08:00–16:00.
- Pausa fixa 15:30–17:30, flag falsa.
- Batidas 08:00 E, 17:00 S.
- Previsto `480-120 = 360`.
- L-084 falsa, distâncias 0 e 60.
- A janela efetiva termina às 16:00.

A função de previsto subtrai a duração declarada da pausa. Existe validação cadastral contra pausa fora do turno. A presença desse cadastro na frota está [nao verificado]. `app/escala/utils.py:2466-2480`, `app/escala/models.py:625-671`

| Rubrica em minutos | Main | Obra após retirar x_3 especial |
|---|---:|---:|
| Presença na janela efetiva | 480 | 480 |
| Desconto da pausa | 0 | 30 |
| Trabalhado | 480 | 450 |
| Devido | 120 | 120 |
| Indenizado | 120 | 0 |
| Limite de HE | 480 | 360 |
| HE50 paga | 0 | **90** |
| Pendente geométrica | 60 | 60 |

Dedução de `app/ponto/motor_calculo_v2.py:1935-1949,2038-2056,3530-3551,3691-3706`, `x_2:motor_calculo_v2.py:2084-2090,2188-2207,2233-2240`, `app/ponto/janela_he.py:192-198,278-309`.

A pausa alcança 90 minutos da presença real, dos quais 60 já estão fora da janela efetiva. O desconto de 30 evita descontar esses 60 novamente. O excedente de 90 dentro da base nasce pago pelo limite diário, enquanto os 60 da ponta seguem pendentes. Portanto, **retirar o bloco especial da c68 não garante que toda sobra líquida nasça pendente**. Mesmas referências acima.

O caso deve entrar na sombra solicitada por x_6, com o número de HE paga e a lista dos cadastros cuja pausa ultrapassa a escala. A L-099 dá o destino dos cadastros inconsistentes. Alterar a classificação geral da HE exigiria novo `!` de motor, caso se prove necessário. `app/docs/LEIS.md:117,124`, `CLAUDE.md:199-201`, `x_1:PROIBIDO`, `x_6:item 2`.

## F. Censo

**leitores:**

- Motor, limite da HE e dobra — `app/ponto/motor_calculo_v2.py:2009,2038`; total mensal `:391`.
- Calculador, segmentos e rubricas — `app/ponto/calculador/alimentacao.py:35,149,555`; `app/ponto/calculador/regras.py:825-867`; novos campos em `x_2:alimentacao.py:95-106,546-592`, `x_2:regras.py:775-797`.
- DiaPago, fechamento, espelho e exportação — `app/ponto/services/dia_pago.py:155,210,240`, `app/ponto/services/fechamento.py:1271`, `app/ponto/services/espelho.py:106`, `app/folha/porta_export.py:351,361`, `app/folha/export.py:462`, `app/relatorios/pdf_espelho.py:540`.
- Cadastro x Realidade e pendência — `app/ponto/services/fechamento.py:120-121`, `app/ponto/services/espelho.py:760-762,1310-1313`, `app/ponto/janela_he.py:313`, `app/ponto/services/cxr_na_lista.py:79`, `app/ponto/management/commands/e6_oraculo.py:170`, `app/ponto/services/he_pendente_lavrado.py:73`, `app/folha/porta_export.py:190-202`.

**escritores:**

- Main, desconto e indenização — `app/ponto/motor_calculo_v2.py:3083-3092,3291-3293,3537-3549`; zeramento por dia sem previsto `:1662`.
- Releitura legada — `app/ponto/calculador/periodo.py:770-771`; na obra, passa a ler a apuração já publicada. `x_2:periodo.py:744-769`
- Obra, apuração e escrita dos novos campos — `x_2:motor_calculo_v2.py:2166-2274`; transporte R3 `:3083-3093`.
- Cadastro x Realidade — `app/ponto/motor_calculo_v2.py:1806-1813,1854-1856,2244-2257,2536,3013`; composição de fatias `app/ponto/services/fechamento.py:120-121`.

## G. REDs pela regra

Casos sintéticos, em minutos, para passagem pela porta real. Considero dias normais de trabalho, sem feriado, com pausa reconhecida pela autoridade quando batida. Execução dos testes [nao verificado]. [nao verificado]

| Caso | Marcos, pausa e batidas | Resposta esperada |
|---|---|---|
| L-084, pausa em parte | 14:40–23:00, pausa 18–19. E10:00:06 S18:22:06 | Desconto 0, trabalhado 502, devido 60, suprimido 60, indenizado 60, HE 0, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3706` |
| L-084, pausa inteira alcançada | Mesmos marcos. E10 S19 | Desconto 0, trabalhado 540, devido 60, indenizado 60, HE50 40, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3715` |
| L-084, pares partidos | 07–15:20, pausa 13–14. E12:34 S17:01 E18:00 E20:51 | Trabalhado `267+171=438`, sem desconto cadastral nem corte da janela, HE 0, CxR uma vez. A última E é borda posicional reconhecida. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:61-67,158-164`, `app/docs/LEIS.md:158` |
| Uma ponta longe, desconta | 07–19, pausa 14–15. E11 S19 | L-084 falsa, desconto 60, trabalhado 420, devido 60, indenizado 0, atraso 240. `app/docs/LEIS.md:82,113,118`, `x_2:motor_calculo_v2.py:2188-2240` |
| Janela desligada | Repetir o primeiro caso com janela geral desligada e, em outra rodada, somente saída desligada | Mesmos 502/0/60 de trabalhado/desconto/indenizado, HE 0, pendente 0, CxR uma vez. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:1544-1567,2186-2202` |
| Fora da L-084, pausa em parte | 08–17, pausa 12–13. E08 S12:30 | Desconto 30, trabalhado 240, devido 60, suprimido e indenizado 0, HE 0. `x_6:item 2`, `x_2:motor_calculo_v2.py:2188-2240` |
| Pausa batida em dia L-084 | 14:40–23:00, pausa cadastrada 18–19. E10 S14:30 E15:20 S18:30, pausa reconhecida de 50 | Desconto 50, trabalhado 460, devido 60. Déficit bruto 10, suprimido e indenizado da main zerados pela tolerância. HE50 20, pendente 0. `x_1:item 1`, `app/ponto/motor_calculo_v2.py:3530-3551,3701-3715` |
| Falta saída | 14:40–23:00, pausa 18–19. Somente E10 | Turno aberto, trabalhado 0, desconto 0, nenhuma L-084 afirmada. `app/ponto/motor_calculo_v2.py:1765-1786,3501-3506` |

Acrescentar ao RED o contraexemplo da seção E, os dois D9 preservados e a repetição do cálculo no mesmo motor. A publicação única do CxR precisa ser afirmada por igualdade a 1. `x_3:test_intervalo_pre_assinalado.py:1082-1149`, `app/ponto/motor_calculo_v2.py:1797-1814`, `CLAUDE.md:22-28,39-43`

**Antes do pouso:** particionar os 15 dias/814 minutos entre L-084 e demais dias, medir os colaboradores e minutos das competências 10/11/12 e conferir a guarda das exportadas. A partição e o impacto efetivo estão [nao verificado]. `x_1:item 2`, `app/ponto/services/fechamento.py:1106-1130`

**perguntas de lei: 0**



## 18/12 11:50 · sessao 99078cef9a0b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda na sombra | onde: app/ponto/motor_calculo_v2.py:2186

```python
import collections
import io
import json
import logging
import math
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from ponto import janela_he
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import dia_pago, fechamento

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('transacao preexistente')

ANO = 2026
MESES = (10, 11, 12)

# Assinaturas na arvore com x_4:
# app/ponto/motor_calculo_v2.py:2089 e :2166.
real_c = MotorBase._cadastro_intervalo_da_jornada
real_i = MotorBase._intervalos_da_jornada

# Assinaturas na main:
# app/ponto/motor_calculo_v2.py:2518
# app/ponto/services/fechamento.py:167
real_m = MotorBase.calcular_mes
real_a = fechamento.apurar_por_fatia

cad = {}
estado = {}
falhas = []
totais = collections.defaultdict(
    lambda: {'dias': 0, 'colabs': set(), 'minutos': []}
)
universo = vistos = 0


class FalhaSonda(Exception):
    pass


def iso(x):
    return x.isoformat() if x is not None else None


def c(self, dia, escala, vinculo):
    r = real_c(self, dia, escala, vinculo)
    cad[id(self)] = r
    return r


def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    cad.pop(id(self), None)
    try:
        r = real_i(
            self, dia, pares, reconhecidos,
            escala, vinculo, pausas_posicionais
        )
        mi, fonte, jan, flag = cad[id(self)]
    finally:
        cad.pop(id(self), None)

    # x_4, app/ponto/motor_calculo_v2.py:2179, :2189, :2209:
    # sem_batida positivo exige ausencia de pausa batida,
    # incluindo vaos reconhecidos e pausas posicionais.
    desconto = math.fsum(m.sem_batida for m in r)
    if fonte != 'janela declarada' or desconto <= 0:
        return r

    cid = getattr(vinculo, 'colaborador_id', None) or self._colab_do_calculo
    if cid != estado['cid']:
        raise FalhaSonda('identidade_divergente')

    # x_4, app/ponto/motor_calculo_v2.py:2954:
    # p[0] e p[1] sao as pontas reais; p[2] contem a janela.
    reais = sorted(
        (localizar(p[0]), localizar(p[1])) for p in pares
    )
    entrada = min(e for e, s in reais)
    saida = max(s for e, s in reais)

    # app/ponto/motor_calculo_v2.py:1039, :1723, :2543 (main).
    dia_marcos, dia_juiz = self._dia_do_turno_do_par(entrada)
    data = dia if dia is not None else dia_marcos

    linha = {
        'comp': estado['comp'],
        'colab': cid,
        'data': iso(data),
        'motor': type(self).__name__,
        'marcos': [],
        'pares_reais': [[iso(e), iso(s)] for e, s in reais],
        'pausa': [[iso(localizar(a)), iso(localizar(z))]
                  for a, z in jan],
        'fonte': fonte,
        'minutos_cadastro': mi,
        'desconto_em_parte': desconto,
        'dist_entrada': None,
        'dist_saida': None,
        'l084': None,
        'motivo_null': None,
    }

    if dia != dia_marcos and dia is not None:
        linha['motivo_null'] = 'dia_da_pausa_diverge_do_dia_dos_marcos'
    else:
        try:
            md = getattr(self, '_marcos_do_dia_fn', None)
            marcos = tuple(md(dia_marcos) or ()) if callable(md) else ()
            linha['marcos'] = [iso(m) for m in marcos]

            if len(marcos) < 2 or marcos[0] is None or marcos[1] is None:
                linha['motivo_null'] = 'marcos_de_entrada_ou_saida_indisponiveis'
            else:
                hi, hf = marcos[:2]

                # Mesmas assinaturas e sinais de _janela_do_dia.
                # app/ponto/janela_he.py:41 e :64
                # app/ponto/motor_calculo_v2.py:1735-1749 (main).
                ms = janela_he.marco_de_saida(
                    saida, hi, hf, entrada, dia_juiz
                )
                if ms is None:
                    linha['motivo_null'] = 'marco_saida_indisponivel'
                else:
                    de = -janela_he.minutos_ate_o_marco(
                        entrada, hi, dia_juiz
                    )
                    ds = (ms - saida).total_seconds() / 60

                    linha['dist_entrada'] = de
                    linha['dist_saida'] = ds

                    # Juiz unico.
                    # app/ponto/motor_calculo_v2.py:2186 (main).
                    linha['l084'] = self._cadastro_nao_descreve(de, ds)
        except Exception as exc:
            linha['motivo_null'] = 'falha_classificacao_' + type(exc).__name__

    estado['linhas'].append(linha)
    return r


def a(colab, ini, fim, batidas, escalas, *args, **kwargs):
    # app/ponto/services/fechamento.py:991, :1032-1036.
    estado['em_fatia'] = True
    try:
        ap = real_a(colab, ini, fim, batidas, escalas, *args, **kwargs)
    finally:
        estado['em_fatia'] = False

    estado['orfaos'] = {
        timezone.localtime(b.timestamp).date()
        for b in batidas if getattr(b, 'timestamp', None) is not None
    } if escalas else set()

    estado['orfaos'] = {
        d for d in estado['orfaos']
        if ini <= d <= fim and d not in ap.dias_cobertos
    }
    return ap


def m(self, batidas, data_ini, data_fim, tipo_escala=None,
      escala_colaborador=None, colaborador_id=None):
    inicio = len(estado['linhas'])
    resultado = real_m(
        self, batidas, data_ini, data_fim,
        tipo_escala, escala_colaborador, colaborador_id
    )

    if not estado['em_fatia']:
        # A passada orfa tambem calcula vizinhos.
        # O fechamento aproveita somente os dias-alvo orfaos.
        # app/ponto/services/fechamento.py:1065-1080.
        novas = estado['linhas'][inicio:]
        del estado['linhas'][inicio:]

        descontos = collections.defaultdict(list)
        for p in resultado.periodos + resultado.periodos_ft:
            if localizar(p.entrada).date() in estado['orfaos']:
                d = resultado.dia_da_jornada[id(p)]
                descontos[iso(d)].append(p.intra_descontada_sem_batida)

        for linha in novas:
            aproveitado = math.fsum(descontos.get(linha['data'], ()))
            if aproveitado > 0:
                if not math.isclose(
                    aproveitado, linha['desconto_em_parte'],
                    rel_tol=0, abs_tol=1e-8
                ):
                    raise FalhaSonda('rateio_orfao_divergente')
                estado['linhas'].append(linha)

    return resultado


def emitir(prefixo, objeto):
    print(prefixo + ' ' + json.dumps(objeto, allow_nan=False))


agora = timezone.now()
nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ')
            cur.execute('SET TRANSACTION READ ONLY')
            cur.execute('SHOW transaction_read_only')
            if cur.fetchone()[0] != 'on':
                raise RuntimeError('transacao sem READ ONLY')

        with (
            patch.object(MotorBase, '_cadastro_intervalo_da_jornada', c),
            patch.object(MotorBase, '_intervalos_da_jornada', i),
            patch.object(MotorBase, 'calcular_mes', m),
            patch.object(fechamento, 'apurar_por_fatia', a),
            patch.object(dia_pago, 'lavrar', lambda *a, **k: 0),
        ):
            for comp in MESES:
                # Autoridade do universo do fechamento.
                # app/ponto/services/fechamento.py:505 e :750.
                ids = list(
                    fechamento.universo_da_competencia(comp, ANO)
                    .order_by('pk').values_list('pk', flat=True)
                )
                universo += len(ids)

                for cid in ids:
                    estado.clear()
                    estado.update(
                        comp=comp, cid=cid, linhas=[],
                        em_fatia=False, orfaos=set()
                    )
                    cad.clear()

                    try:
                        # Savepoint por colaborador, inclusive para erro SQL.
                        with transaction.atomic():
                            with redirect_stdout(io.StringIO()), \
                                 redirect_stderr(io.StringIO()):
                                # app/ponto/services/fechamento.py:648.
                                ret = fechamento.recalcular_fechamento_mes(
                                    comp, ANO,
                                    colaborador_ids=[cid],
                                    somente_leitura=True,
                                    lavrar_dias_pagos=False,
                                    retornar_objeto=True,
                                    propagar_falha=True,
                                    calcular_devido=True,
                                    agora=agora,
                                )

                            if cid not in ret:
                                raise FalhaSonda('sem_retorno_do_fechamento')

                            por_dia = {}
                            for linha in estado['linhas']:
                                d = linha['data']
                                anterior = por_dia.get(d)
                                if anterior is not None and anterior != linha:
                                    raise FalhaSonda(
                                        'apuracoes_divergentes_no_mesmo_dia_' + d
                                    )
                                por_dia[d] = linha

                            # Comparacao sobre a soma sem arredondamento.
                            selecionadas = [
                                linha for _, linha in sorted(por_dia.items())
                                if 0 < linha['desconto_em_parte']
                                < linha['minutos_cadastro']
                            ]

                    except Exception as exc:
                        falhas.append({
                            'comp': comp,
                            'colab': cid,
                            'motivo': str(exc) if isinstance(exc, FalhaSonda)
                            else type(exc).__name__,
                        })
                        continue

                    vistos += 1
                    for linha in selecionadas:
                        emitir('DIA', linha)
                        t = totais[comp, linha['l084']]
                        t['dias'] += 1
                        t['colabs'].add(cid)
                        t['minutos'].append(linha['desconto_em_parte'])

    for comp in MESES:
        for l084 in (True, False, None):
            t = totais[comp, l084]
            emitir('TOTAL', {
                'comp': comp,
                'l084': l084,
                'dias': t['dias'],
                'colabs': len(t['colabs']),
                'minutos_descontados': math.fsum(t['minutos']),
            })

    print(
        f'FIM universo={universo} vistos={vistos} '
        f'falhas={json.dumps(falhas, ensure_ascii=True)}'
    )
finally:
    logging.disable(nivel_log)
```

**Limites**

- `universo` e `vistos` contam colaborador-competência, utilizando a seleção oficial. app/ponto/services/fechamento.py:505.
- `calcular_devido=True` permite a derivação em memória em todo o universo. app/ponto/services/fechamento.py:669.
- O desconto parcial é medido pela soma de `sem_batida` da jornada. app/ponto/motor_calculo_v2.py:2166 (x_4).
- Apurações divergentes do mesmo dia são registradas em `falhas`.
- Execução, cobertura efetiva e quantitativos da sombra [nao verificado].
- Uma janela de leitura excedeu a dieta combinada. app/ponto/motor_calculo_v2.py:1677.

## 18/12 11:42 · sessao f70792981e38 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: medir o criterio (iii) na sombra antes de abrir a construcao da 1/N | onde: app/ponto/turnos.py:1453

## A. Conferência do aval

**Aval compatível com a lei viva como redução de escopo.** O corte Ronald pode reduzir a construção e guardar as demais fatias. A regra de negócio da V6 continua vigente. `CLAUDE.md:170`, `CLAUDE.md:210`, `app/docs/PROMPTS.md:2852`.

| Referência | Conferência |
|---|---|
| `app/ponto/turnos.py:1453` | Correta. É a comparação que separa o par quando sua duração ultrapassa o teto. |
| 732 min | Correto. Marcos 21:30–05:42 dão 492 + 240 min. `app/ponto/turnos.py:85`. |
| 11 pares | O anexo x_7 contém seis de col129 e cinco de col155. Conferência independente em produção [nao verificado]. |
| 2.404 min | Correto pelo raspado, à precisão dos horários apresentados. São 1.198 de col129 e 1.206 de col155 nos dez domingos. Com 02/11, são 2.643 min. Duração exata em segundos [nao verificado]. |
| `motor_calculo_v2.py:1748` | Existe. O julgamento da L-084 está na linha seguinte, `app/ponto/motor_calculo_v2.py:1749`. |
| `motor_calculo_v2.py:1927` | Existe. A devolução da saída crua com janela desligada começa em `app/ponto/motor_calculo_v2.py:1928`. |
| `janela_he.py:173` | Mesmo sentido, deslocamento de linha. A exceção da saída após a virada está em `app/ponto/janela_he.py:184`. |
| `BACKLOG.md:2538` | Correto. Contém o escopo amplo da MOTOR-LE-O-TURNO. |
| DOIS-DAS-OITO, col988, 472 min | Constam do aval fornecido. Confirmação independente na cópia [nao verificado]. |

A autorização específica anterior para alterar os três sítios do motor está [nao verificado]. Os sítios existem, mas o aval TETO-VIRA-AVISO proibia alteração do motor. A zona inviolável continua exigindo autorização explícita, nos limites da respectiva obra. `app/docs/CORTES.md:710`, `CLAUDE.md:119`, `CLAUDE.md:191`.

**Conferência do PRONTO e do PROIBIDO**

- Fechar o par válido e levar o excesso à conferência cumpre a V6. O corte de 26 h permanece. `app/docs/PROMPTS.md:2852`.
- A antecipação pendente de decisão cumpre a L-097, respeitadas a vigência, a extra declarada e as exceções que a própria lei contém. A dobra legal de feriado deve ser identificada separadamente na medida do dinheiro. `app/docs/LEIS.md:117`.
- Encaminhar os demais pares cortados à lista do admin é compatível com a L-099. O dono continua vindo do juiz existente. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:53`.
- A proibição de tocar exportada é válida como limite desta construção. A competência 11 permanece sujeita ao aval COMP11-SEM-TRAVA para eventos ordinários. A guarda da 09 está presente. `app/docs/CORTES.md:714`, `app/ponto/services/fechamento.py:39`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:31`.
- A medição precisa incluir também a comp 12, onde estão cinco pares do universo anterior. O PRONTO de frota nas comps 10 e 11 permite completar a medida na 12. O corte de estratificação exige testar a causa no universo inteiro e na competência anterior. `app/docs/CORTES.md:710`, `app/docs/CORTES.md:713`.

As referências aos avais anteriores HJ026, TETO-VIRA-AVISO e COMP11 conferem, com deslocamento de linhas para `app/docs/CORTES.md:707`, `app/docs/CORTES.md:710` e `app/docs/CORTES.md:714`.

## B. Critério técnico

**Nenhum dos três predicados está demonstrado como separador exato dos 11 pares pelos dados fornecidos.** Col451 é o contraexemplo geométrico decisivo. Sua saída coincide com o marco e toda a extensão da jornada decorre da entrada antecipada. A janela existente admite antecipações arbitrariamente grandes, quando vigente e aplicável. `app/ponto/janela_he.py:127`, `app/ponto/turnos.py:1453`.

### (i) Excesso pendente pela janela existente

O predicado deve ler:

- Vigência e ativação da empresa em `MotorBase._empresa_da_janela_do_dia`. `app/ponto/motor_calculo_v2.py:1544`.
- Folga, marcos, L-084 do par e L-084 do dia em `MotorBase._janela_do_dia`. `app/ponto/motor_calculo_v2.py:1677`.
- Extra declarada pela escala do dia e decisão vigente. `app/escala/models.py:1357`, `app/ponto/motor_calculo_v2.py:1830`, `app/ponto/models.py:1315`.
- Piso, teto da entrada e ativação e teto da saída. `app/ponto/motor_calculo_v2.py:1833`.
- Resultado efetivo de `entrada_efetiva` e `saida_efetiva`. `app/ponto/janela_he.py:107`, `app/ponto/janela_he.py:150`.
- Turno previsto que cruza meia-noite e classe efetivamente escolhida pelo motor. `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:3928`.

É possível reutilizar os cálculos puros da janela. A aplicabilidade completa, entretanto, pertence hoje ao motor. Reescrever suas guardas dentro do pareador duplicaria o julgamento da L-097 e da L-084. `CLAUDE.md:14`, `app/ponto/motor_calculo_v2.py:1677`.

### (ii) Excesso atribuível à entrada antecipada

A formulação geométrica mais favorável aos casos de origem é:

1. A saída pertence ao marco de saída da jornada iniciada em D.
2. A saída está próxima desse marco pelo raio existente.
3. Com a entrada deslocada para seu marco, o par cabe no teto do dia.

Há funções existentes para essas três leituras, respectivamente `marco_de_saida`, `perto_do_marco` e `_teto_da_jornada`. `app/ponto/janela_he.py:41`, `app/escala/regua_defesa.py:437`, `app/ponto/turnos.py:73`.

A proximidade utiliza o raio existente de 90 min. É indispensável ancorar primeiro o marco no dia da jornada, pois `perto_do_marco` mede distância circular pela hora do dia. `app/escala/regua_defesa.py:387`, `app/escala/regua_defesa.py:390`, `app/docs/LEIS.md:119`.

Se a expressão «excesso todo da entrada» exigir que a entrada, sozinha, ultrapasse os 240 min adicionais, apenas quatro dos onze passam pelos horários apresentados. Os demais precisam também da prorrogação para ultrapassar o teto. A redação estrita perderia casos do PRONTO. `app/ponto/turnos.py:85`, anexo x_7 [nao verificado].

### (iii) Combinação de (i) e (ii)

É a interseção dos dois predicados. Exige simultaneamente a geometria da antecipação e a proteção efetiva da janela nas pontas. É a mais restritiva. `app/ponto/janela_he.py:107`, `app/ponto/janela_he.py:150`, `app/ponto/turnos.py:73`.

### Resultado nos 11 pares

AP significa antecipação. PR significa prorrogação. Os números abaixo vêm dos horários apresentados em x_7, com precisão de minuto. A configuração real da janela e as decisões de HE estão [nao verificado].

| Colab | Dia | AP | PR | (i) | (ii) | (iii) |
|---|---|---:|---:|---|---|---|
| 129 | 25/10 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 01/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 02/11 | 239 | 48 | Condicional | Sim | Condicional |
| 129 | 08/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 15/11 | 240 | 48 | Condicional | Sim | Condicional |
| 129 | 29/11 | 238 | 50 | Condicional | Sim | Condicional |
| 155 | 25/10 | 242 | 47 | Condicional | Sim | Condicional |
| 155 | 01/11 | 241 | 49 | Condicional | Sim | Condicional |
| 155 | 15/11 | 241 | 50 | Condicional | Sim | Condicional |
| 155 | 22/11 | 240 | 46 | Condicional | Sim | Condicional |
| 155 | 29/11 | 242 | 47 | Condicional | Sim | Condicional |

Nos onze, o turno previsto cruza meia-noite e a L-084 do par não incide. A saída está entre 46 e 50 min do marco. A aprovação de (i) depende ainda dos insumos efetivos da janela e do dia completo. `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:1749`, `app/ponto/motor_calculo_v2.py:1769`.

### Resultado nos controles reais

| Colab | (i) | (ii) | (iii) |
|---|---|---|---|
| 879 | [nao verificado] | Sim, na geometria do RED existente | [nao verificado] |
| 451 | [nao verificado] | **Sim, falso positivo** | [nao verificado] |
| 924 | [nao verificado] | [nao verificado] | [nao verificado] |
| 934 | [nao verificado] | [nao verificado] | [nao verificado] |
| 988 | Não, se confirmado MotorComercial | [nao verificado] | Não, sob a mesma condição |

- **Col879:** o RED registra entrada 08:00 contra 20:00 e saída 05:27 contra 05:00. A geometria de (ii) aceita essas pontas, embora a entrada tenha sido identificada como botão errado. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`.
- **Col451:** entrada 06:52 contra 19:00 equivale a 728 min antecipados. A saída está exatamente no marco 07:00. Mesmo com janela vigente, piso zero e ausência de extra declarada, a função existente recortaria a entrada e aprovaria a hipótese de (i). Seus insumos reais estão [nao verificado]. `app/ponto/janela_he.py:127`, anexo x_7.
- **Col924 e col934:** o B1 fornece diferenças de rubricas, sem as batidas, os marcos e o estado da janela necessários à classificação individual [nao verificado].
- **Col988:** o aval o associa à fatia Comercial. A classe efetivamente selecionada em 29/10 está [nao verificado]. A escolha da classe é da fábrica existente. `app/ponto/motor_calculo_v2.py:3928`.

A função `decidir_tipo_estrito` também merece leitura na sonda. Ela reconheceria a proximidade da entrada de col451 com um marco de saída, mas tem contrato próprio de inversão de tipo e depende dos demais marcos. Seu resultado não autoriza reclassificar automaticamente a batida durante o fecho. `app/ponto/turnos.py:2485`, `app/ponto/services/flip_auto.py:307`.

### Recomendação

**Recomendo (iii) como hipótese técnica da 1/N, sujeita à certificação da causa na sombra.** O caso col451 precisa obrigatoriamente ser discriminado por resposta de autoridade existente. Se também satisfizer (iii), o predicado estará reprovado como delimitador desta fatia. `app/docs/CORTES.md:713`, `CLAUDE.md:26`.

A leitura das funções existentes dentro do juiz atual é permitida. Inventar limite máximo de antecipação, modificar papel da batida ou atribuir nova autoridade à janela para decidir a existência do par exigiria corte. `CLAUDE.md:70`, `CLAUDE.md:193`, `.claude/skills/paradas-e-avais/SKILL.md:62`.

**Não há base para entregar ao construtor um filtro certificado agora.** Faltam os resultados reais de aplicabilidade da janela para os 16 casos, especialmente col451. [nao verificado].

## C. Motor

**Motor intocado quanto ao cálculo da HE.** O fechamento do par já permite alcançar o caminho existente que recorta a entrada e classifica seus minutos. `app/ponto/motor_calculo_v2.py:3053`.

O caminho completo é:

1. `parear_turnos` aceita as bordas e forma o turno. `app/ponto/turnos.py:1500`.
2. `turnos_via_autoridade` lê o pareador. `app/ponto/motor_calculo_v2.py:551`.
3. `periodos_de_turnos` converte o par em período para apuração. `app/ponto/motor_calculo_v2.py:578`.
4. `calcular_periodo` consulta `_janela_do_par`. `app/ponto/motor_calculo_v2.py:3053`.
5. `_janela_do_dia` consulta cadastro, L-084, extra declarada e decisão vigente. `app/ponto/motor_calculo_v2.py:1677`.
6. `_entrada_efetiva` consulta `janela_he.entrada_efetiva`, que desloca a entrada para o limite autorizado quando a antecipação excede o piso. `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/janela_he.py:127`.
7. O período calcula a base da HE a partir das pontas efetivas. A antecipação recortada fica fora dessa base. `app/ponto/motor_calculo_v2.py:3058`, `app/ponto/motor_calculo_v2.py:3103`.
8. A antecipação acima do teto publica `chegada fora da janela de HE`. `app/ponto/motor_calculo_v2.py:1895`.
9. O espelho obtém a pendência pelo marco atribuído ou pelo relato do motor, inclusive quando a célula continua `missing`. `app/ponto/services/espelho.py:746`, `app/ponto/services/espelho.py:760`.
10. A lavra atribui `sem_decisao` e publica o retrato consumido pela Gestão de HE. `app/ponto/services/he_pendente_lavrado.py:104`, `app/ponto/services/he_pendente_lavrado.py:238`, `app/ponto/views.py:943`.

### Limite técnico do encaixe

O predicado geométrico (ii) cabe no pareador atual, que recebe batidas, marcos e papéis. As funções de geometria podem ser importadas localmente e executadas sem banco. `app/ponto/turnos.py:1177`, `app/ponto/janela_he.py:41`, `app/escala/regua_defesa.py:437`.

Já (i) e (iii) precisam de contexto que as portas atuais não entregam ao pareador:

- `turnos_do_colab` carrega células, vínculos e DNA em lote, mas não alimenta o pareador com o julgamento da janela. `app/ponto/turnos.py:3224`.
- `turnos_via_autoridade` entrega parâmetros geométricos e papéis. `app/ponto/motor_calculo_v2.py:551`.
- `_turnos_do_juiz` também chega ao pareador sem esse contexto. `app/ponto/motor_calculo_v2.py:985`.
- O julgamento completo da janela depende dos turnos e da folga apurada posteriormente. `app/ponto/motor_calculo_v2.py:1769`, `app/ponto/motor_calculo_v2.py:2740`.

Portanto, **a implementação fiel de (iii), no encaixe atual, exigiria ampliar a alimentação das portas do motor em :551 e :985, ou demonstrar outro encaixe pela autoridade existente**. A autorização desses sítios está [nao verificado]. Chamar `_janela_do_dia` mediante uma instância improvisada do motor dentro de `parear_turnos` quebraria o contrato puro do pareador. `app/ponto/turnos.py:1177`, `CLAUDE.md:14`.

Não há necessidade demonstrada de alterar :1749, :1928 ou `janela_he.py:184` para os onze casos. O bloqueio atual é a comprovação e alimentação do critério.

## D. Volta da t9

| Arquivo e função | Destino |
|---|---|
| `app/ponto/turnos.py:1453` — `parear_turnos` | Único fecho a afrouxar nesta fatia, após certificação do predicado. Preservar os ramos de pausa e par degenerado. |
| `app/ponto/turnos.py:172` — carimbo | Aproveitar a ideia do carimbo de excesso da t9. Carimbar a decisão efetivamente tomada no ramo, com marcos e teto já consultados. |
| `app/ponto/turnos.py:190` — leitor | Ler tanto separados quanto fechados com aviso, validando o resultado final e deduplicando pelas identidades das duas batidas. |
| `app/ponto/turnos.py:1014` — O68b | Voltar à main, inclusive guarda de duração e saída posicional L-115. |
| `app/ponto/turnos.py:1091` — O95 | Voltar à main, inclusive guarda de duração e fato posterior. |
| `app/ponto/turnos.py:1245` — `_vespera` | Voltar à main, inclusive ocupação da véspera. |
| `app/ponto/turnos.py:1356` — absorção | Preservar a main. Retirar a alteração da t9 que transporta recusas da absorção aos pós-passes. |
| `app/ponto/turnos.py:1507` — pós-passes | Voltar às chamadas da main. A revisão generalizada da cascata fica nas fatias seguintes. |
| `app/ponto/services/teto_na_lista.py:39` — `medir` | Aproveitar a adaptação da lavra para o aviso, incluindo os dois estados possíveis. |
| `app/ponto/services/teto_na_lista.py:110` — `lavrar` | Conservar escritor, chave e idempotência. |
| `app/escala/services/cadastro_realidade.py:431` — `_teto_do_dia` | Aproveitar os textos da t9 com situação por item. |
| `app/ponto/management/commands/lavrar_teto_do_dia.py:26` — `handle` | Adaptar o resumo ao universo misto. |
| `app/config/crons.py:558` | Atualizar comentário conforme o novo leitor. |

O patch x_4 usa `pares_fechados=True` no snapshot inteiro. Isso é insuficiente para a 1/N, que exige as duas situações simultaneamente. O formato precisa indicar por item **par separado** ou **jornada fechada, conferir excesso**. A chave histórica fica e snapshots anteriores conservam seu sentido. `app/ponto/services/teto_na_lista.py:25`, `app/escala/services/cadastro_realidade.py:431`, anexo x_4.

A lista deve mostrar os pares que continuam cortados e os onze fechados com aviso, mantendo dono, vínculo e horário cadastrado ao lado do real. O leitor único do carimbo deve impedir a duplicação do mesmo par. Esse comportamento ainda precisa de RED, pois o leitor atual exige entrada aberta e saída órfã. `app/ponto/turnos.py:190`, `app/ponto/services/teto_na_lista.py:81`.

## E. Censo fechado para o brief

### leitores:

- `app/ponto/turnos.py:190` — leitor do carimbo.
- `app/ponto/turnos.py:237` — teto da véspera.
- `app/ponto/turnos.py:1071` — teto O68b.
- `app/ponto/turnos.py:1162` — teto O95.
- `app/ponto/turnos.py:1544` — pareamento de batidas carregadas.
- `app/ponto/turnos.py:1958` — pareamento por segmentos.
- `app/ponto/turnos.py:2310` — turno aberto vivo.
- `app/ponto/services/teto_na_lista.py:68` — C9.
- `app/escala/services/cadastro_realidade.py:431` — lista do admin.
- `app/chamados/services/vigia_fio.py:197` — fio do admin.
- `app/ponto/motor_calculo_v2.py:551` — pareamento do motor.
- `app/ponto/motor_calculo_v2.py:985` — turnos do juiz no motor.
- `app/ponto/adaptador_motor.py:36` — conversão em períodos.
- `app/escala/utils.py:2050` — grade.
- `app/ponto/services/espelho.py:630` — espelho.
- `app/ponto/services/he_pendente_lavrado.py:101` — pendências de HE.
- `app/ponto/services/gestao_he.py:256` — Gestão de HE.
- `app/folha/export.py:1136` — retenção do colaborador por HE.
- `app/ponto/nucleo.py:40` — materialização dos turnos.
- `app/ponto/utils_turno_orfao.py:31` — órfãos.
- `app/escala/regua_defesa.py:153` — régua.
- `app/ponto/services/diagnostico_escala.py:143` — diagnóstico.
- `app/ponto/services/piso_intervalo.py:48` — intervalo.
- `app/ponto/services/lastro.py:317` — lastro.
- `app/ponto/management/commands/reconciliar_fantasmas.py:96` — reconciliação.
- `app/escala/services/semana_do_posto.py:120` — semana.
- `app/escala/services/propositor.py:117` — proposta.
- `app/escala/services/propositor.py:152` — pares fechados da proposta.
- `app/escala/services/meio_periodo.py:168` — meio período.
- `app/chamados/services/fila_por_causa.py:197` — fila.

### escritores:

- `app/ponto/turnos.py:172` — carimbo em memória.
- `app/ponto/turnos.py:1453` — decisão do fecho em fluxo.
- `app/ponto/turnos.py:1080` — fecho O68b.
- `app/ponto/turnos.py:1168` — fecho O95.
- `app/ponto/services/teto_na_lista.py:113` — snapshot C9.
- `app/ponto/nucleo.py:63` — turnos materializados.
- `app/ponto/services/he_pendente_lavrado.py:238` — retrato da HE.
- `app/ponto/services/dia_pago.py:395` — DiaPago.
- `app/ponto/services/fechamento.py:648` — fechamento mensal.
- `app/ponto/services/fechamento.py:2210` — recálculo por evento.

O censo contém os leitores diretos do pareador e do carimbo encontrados por busca, além dos destinos principais de apuração, publicação e escrita. A prova de integração de todos os consumidores transitivos está [nao verificado].

### Testes que afirmam o corte atual [nao verificado]

| Arquivo | Tratamento na 1/N |
|---|---|
| `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` | Inverter o caso de origem com os insumos necessários à nova condição. |
| `app/ponto/tests/test_col129_par_separado_pelo_teto.py:92` | Preservar a saída esquecida. |
| `app/ponto/tests/test_col129_teto_vira_lista.py:71` | Ampliar para a lista mista, preservando contador e dono. |
| `app/ponto/tests/test_h_portao_teto_do_dia.py:32` | Preservar col879 cortado. |
| `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:133` | Preservar. |
| `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:111` | Preservar. |
| `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:286` | Preservar. |
| `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65` | Preservar a atribuição da véspera. |
| `app/ponto/tests/test_o280_bateria_da_lei.py:2291` | Preservar A6. |
| `app/ponto/tests/test_o280_bateria_da_lei.py:2321` | Preservar A6b. |
| `app/core/tests/test_medida_turno_do_par.py:251` | Preservar a catraca do juiz. |

O arquivo `test_teto_vira_aviso.py` da candidata não integra a cópia fornecida. Seu conteúdo executável está [nao verificado]. Aproveitar os casos da t9 que correspondam ao escopo reduzido, conforme x_5.

## F. Casos RED

### Origem

Os onze casos da tabela B devem exercitar as portas reais e afirmar:

- Um par fechado em D, com as marcas originais.
- Um aviso C9 com teto 732 e duração do par.
- Ausência da falsa falta de entrada.
- Pendência de HE nas pontas excedentes, conforme a fixture com janela vigente, piso zero, saída ativa, extra declarada zero e ausência de decisão.
- Zero HE automática **pelos minutos excedentes**, respeitando as rubricas legais do dia.

`app/ponto/turnos.py:1453`, `app/ponto/janela_he.py:107`, `app/ponto/services/espelho.py:760`, `app/docs/LEIS.md:117`.

Em 01–02/11, col129 deve cont

[truncado em 20000 de 22512 caracteres]

## 18/12 11:31 · sessao f698704b2bcb · O317 · verificador · origem=Code

RESUMO: verde | proximo: construir a fatia 2/2, RED primeiro | onde: app/ponto/services/fechamento.py:648

## 1. Conferência do aval

**Referência procedente, com deslocamento de linha.**

- `app/ponto/portas/celula.py:1546` → linha viva **1577**, dentro de `salvar_e_emitir`, definida na linha 1557. Continua agendando `recalcular_por_evento` com motivo `lavra da célula`, sem transmitir `lavras_regen`.
- O mapa chega pelo evento da batida e pela REGEN, que publica a chave após o retrato. O sentido apontado pelo aval permanece correto. `app/ponto/registro_batida.py:267-277` e `app/ponto/portas/regen_exportada.py:286-307`.

**Os números do aval conferem com o laudo.**

| Par | Main | Fatia 1/2 |
|---|---:|---:|
| col224 | 3 | 2 |
| col831 | 4 | 3 |
| col865 | 4 | 2 |
| Outros 9 pares | 2 a 4 | 1 |
| 2 pares sob GUARDA | 0 | 0 |

Fonte: `x_3_laudo_e2.md:14-23`.

Dos 12 pares que lavram, nove ficaram em uma lavra. Os 14 pares com plantio conservaram os valores mensais e diários. O impacto zero confere dentro do universo medido. `x_3_laudo_e2.md:16-23,40`.

Impacto na frota inteira e pilha exata dos agendamentos adicionais [nao verificado].

## 2. Censo dos produtores

**Os quatro produtores anteriormente omitidos entraram no censo complementar e no brief.**

| Produtor | Referência viva | Cobertura por D1 |
|---|---|---|
| Ajuste automático de escala e desfazimento | `app/escala/services/escala_auto_executor.py:107,147` | Sim, pela regeneração |
| Correção retroativa | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231,238,243` | Sim, pela regeneração e pelo julgamento |
| Trabalho em feriado e município do posto | `app/colaboradores/services/vinculo.py:943,949,992,996` | Sim, inclusive despacho diferido em `app/ponto/portas/celula.py:615` |
| Pedido financeiro durável ordinário | `app/ponto/portas/celula.py:407-420` | Sim, pelo consumidor em `app/chamados/reconciliador.py:1651` |

Todos constam em `x_6_brief_f2.md:20-24`. A centralização está determinada em `x_6_brief_f2.md:28`.

**Resultado do censo combinado: nenhum produtor adicional de recálculo mensal identificado fora das famílias relacionadas.** Os caminhos síncronos, diferidos e duráveis convergem em `app/ponto/services/fechamento.py:648,2231,2266,2307,2360`.

Dois sítios indiretos merecem referência explícita dentro das famílias já censadas:

- `app/colaboradores/services/vinculo.py:358` — regeneração pelo alias `_regen`, no ato de vínculo já enumerado no x_5 pelas linhas 364 e 373.
- `app/ponto/services/veredito_celula.py:517` — geração de célula durante veredito administrativo, alcançando o agendamento de `app/ponto/portas/celula.py:1493`.

Ambos passam pelo ponto central de D1.

A busca de escritas mensais também encontrou operações de restauração e aplicação direta de campos em `bin/restore_relavratura_10_2026.py:81`, `bin/restore_o263_comp10.py:50` e `app/ponto/management/commands/aplicar_09_he_intra.py:147`. Pertencem à classe de restauração excluída da supressão no dossiê, cujo contrato está em `app/ponto/services/fechamento.py:1710-1727`.

Despachos dinâmicos externos [nao verificado].

## 3. Compatibilidade com a lei viva

**Nenhuma divergência de lei identificada.**

- **Escritor único:** D1 centraliza consulta e publicação na autoridade canônica, conforme `CLAUDE.md:26-28`, `app/docs/LEIS.md:65` e `app/docs/GLOSSARIO.md:12`.
- **PRONTO:** uma lavra por pessoa e competência, dentro do mesmo ato e com insumos equivalentes. Quando os fatos mudam, D4 exige nova apreciação, respeitando a L-113. `app/docs/LEIS.md:160-161` e `x_6_brief_f2.md:31`.
- **PROIBIDO:** preservar os valores e o alcance das escritas já autorizadas é compatível com a literalidade do aval e a proteção da GUARDA. `CLAUDE.md:31-32,189-192`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.
- **Censo e certificação:** a volta integral da classe, com RED primeiro, atende ao `CLAUDE.md:22-23,171-174` e à `.claude/skills/cura-e-selos/SKILL.md:19`.
- **Escopo do corte:** a destinação da B1 à O317 e a proibição de aplicar o passivo ou mexer no gravado exportado constam em `app/docs/CORTES.md:701`. A liberação específica da 1/2 segue a regra de B3 da `.claude/skills/paradas-e-avais/SKILL.md:20-31`.

## 4. Fecho

O aval está coerente com o código, os números fornecidos e a lei viva. O censo permite abrir a construção pelo escritor mensal em `app/ponto/services/fechamento.py:648`.

Ressalva documental: o brief atribui confirmação da pilha ao x_5, que contém o censo mecânico. A pilha efetiva permanece [nao verificado].

Identidade Git da cópia, execução dos RED, suite inteira da 2/2 e resultado financeiro da futura cura [nao verificado]. [nao verificado]

## 18/12 11:26 · sessao c41afc3807dc · O317 · verificador · origem=Code

RESUMO: vermelho | proximo: complementar o censo e o brief da 2/2 | onde: .claude/skills/fila-e-dossie/SKILL.md:34

O aval é compatível com a lei viva. O bloqueio está no censo declarado fechado pelo dossiê, que omite produtores operacionais da lavra mensal. A lei exige seu fechamento antes do construtor. `.claude/skills/cura-e-selos/SKILL.md:19`

## 1. Conferência do aval — verde [nao verificado]

**Referência atualizada:** `app/ponto/portas/celula.py:1546` corresponde hoje à função `salvar_e_emitir`, definida na linha 1557, com o agendamento da lavra mensal na linha **1577**. A chamada continua sem repassar `lavras_regen`. O sentido do aval permanece correto.

A causa descrita pelo laudo também permanece possível pelo código. `_cartorio_post_save_chamado` chama `cartorio.julgar_celula`, agora em `app/chamados/signals.py:241`. A pilha exata dos callbacks extras permanece [nao verificado].

Os números do aval conferem com a tabela de `x_3_laudo_e2.md:15-24`:

| Par | Main | Fatia 1/2 |
|---|---:|---:|
| col224 | 3 | 2 |
| col831 | 4 | 3 |
| col865 | 4 | 2 |
| Outros nove pares que lavram | — | 1 |
| Dois pares sob GUARDA | 0 | 0 |

Os 14 pares com plantio tiveram mensal e diárias iguais nas duas árvores. O impacto declarado de 0 colabs e 0 minutos confere nesse universo medido. `x_3_laudo_e2.md:41`

Igualdade na frota inteira e certificação independente do hash [nao verificado]. O próprio laudo informa medição de 58 dos 122 pares exportados. `x_3_laudo_e2.md:59`

## 2. Censo da 2/2 — vermelho

A fatia 1/2 consta como pousada às 11:02 no merge `797365f92`. O construtor da 2/2 recebeu a base da junção DESLIGADO. `RELATO:10128-10129,10151`, fornecido no x_4.

O dossiê cobre os principais despachos diretos, inclusive o escritor mensal, evento, revisão, REGEN, E4B e consumidor durável. `app/ponto/services/fechamento.py:648,2210,2293,2337` · `app/ponto/portas/regen_exportada.py:286` · `app/chamados/reconciliador.py:1651`

**Faltam estes produtores no inventário explícito do x_2:**

| Produtor | Sítio vivo |
|---|---|
| Aplicação e desfazimento do ajuste automático de escala | `app/escala/services/escala_auto_executor.py:107,147` |
| Correção retroativa de escala com `--apply` | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` |
| Alteração de trabalho em feriado e troca de município do posto | `app/colaboradores/services/vinculo.py:943,992` |
| Regeneração de vínculo que emite pedido financeiro durável ordinário | `app/ponto/portas/celula.py:407-414` |

Esses caminhos alcançam o despacho mensal pela regeneração, pelo agendamento comum ou pelo pedido durável. `app/ponto/portas/celula.py:465-468,567-581,614-615,1400-1411` · `app/chamados/reconciliador.py:1651-1656`

A centralização proposta pode abrangê-los. A herança efetiva do contexto do ato permanece [nao verificado].

Também atualizar as referências deslocadas na junção: `app/chamados/services/validacao.py:636,820`, `app/chamados/signals.py:204-241` e `app/colaboradores/services/vinculo.py:1073,1176`. Essas mudanças de linha preservam os despachos financeiros identificados.

O selo **CENSO FECHADO** do x_2 precisa ser revisto em razão dessas omissões. `.claude/skills/fila-e-dossie/SKILL.md:34`

## 3. Compatibilidade com a lei viva — verde [nao verificado]

- **PRONTO:** centralizar a cobertura no escritor mensal realiza o escritor único, cuja autoridade já existe. `CLAUDE.md:26-28` · `app/docs/LEIS.md:65` · `app/core/portas.py:505`
- **Uma lavra por ato:** a cobertura exige insumos equivalentes e lavra completa. Fatos novos devem continuar provocando nova apuração, conforme a L-113 e o corte ESPELHO-ONLINE. `app/docs/LEIS.md:160-161` · `app/docs/CORTES.md:688`
- **PROIBIDO:** preservar valores e limitar alterações no gravado exportado é compatível com o escopo literal do aval, a GUARDA e a proteção financeira vigente. `CLAUDE.md:31-32` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:28-38`
- **B3:** a liberação da árvore da fatia 1/2 respeita o mecanismo de aprovação por desenho. `.claude/skills/paradas-e-avais/SKILL.md:20-27`

**Conclusão:** nenhuma pergunta de lei nova identificada. O vermelho decorre do requisito de censo completo, exigido tanto pelo aval quanto pela lei viva. Completar o inventário antes de prosseguir com a construção da 2/2. `x_1_aval.txt:3` · `.claude/skills/fila-e-dossie/SKILL.md:34`

_4203 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
