# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 08:34** · publicado em **30/12/2026 08:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 08:34 · sessao ed77c25f9c65 · O280 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 1 | B7 retém o pronto da fatia | proximo: recontagem independente | onde: app/ponto/turnos.py:1749

## 1. Mesma classe

**Sim.** Os dois laudos encontram defeitos na determinação do dia da jornada e no fechamento dos blocos pelo motor v3.

- Anterior, B5: «Teto medido pela saída provisória». `app/ponto/turnos.py:1339`
- Atual, B5: «A saída provisória das 02:00:30 faz o juiz aceitar a continuidade». `app/ponto/turnos.py:1339,1575`
- O gatilho por classe está satisfeito. `CLAUDE.md:229-234`

## 2. B9

**Não segura mais por si.** Segundo a informação posterior fornecida, `cura_par1` passou com 453 testes e n4 foi detectado. A prova r_f2v3c está [nao verificado] na cópia. [nao verificado]

Suíte inteira, desempenho e sombra continuam sendo portões obrigatórios do pouso. `CLAUDE.md:175-178`, `x_1_laudo_desta_volta.md`, seção 5. [nao verificado]

## 3. B5, B7 e B8

### B5 — Defeito anterior

| Passo | Resultado | Referência |
|---|---|---|
| D 01:00–22:00 | 1.260 minutos | `app/ponto/turnos.py:1552-1554` |
| D+1 02:00 E | O juiz considera a saída provisória 02:00:30 | `app/ponto/turnos.py:1339-1343` |
| Julgamento | Vão de 4h, envelope de 25h00min30s. Continua em D | `app/ponto/turnos.py:398-404` |
| 02:00:30 S | Saída degenerada, vira órfã | `app/ponto/turnos.py:1548-1551` |
| 04:00 S | Fecha o segundo bloco | `app/ponto/turnos.py:1552-1554` |
| Revisão | Ambos já fechados. A condição de revisão é falsa | `app/ponto/turnos.py:1562,1575` |

Resultado **1.380/0**, esperado **1.260/120**, pois o envelope efetivo alcança 27h. `app/ponto/turnos.py:399`

**Destino:** saldo estrutural da O280, sujeito à medição real. A ocorrência em produção está [nao verificado]. Ausente nos dados, pode integrar a lista da mesma obra, fatia k/N, numeração [nao verificado]. `CLAUDE.md:166-174`

### B7 — Defeito desta volta

| Passo | Resultado | Referência |
|---|---|---|
| Ata 18:00–06:00 com saída incerta | O juiz conserva a luz, devolve `acesa=None` e `instante_luz=None` | `app/ponto/juiz_batida.py:113-118,337` |
| Alimentação v3 | A incerteza de uma borda marca todos os minutos civis de D | `app/ponto/turnos.py:1748-1749` |
| 07:00 E–10:00 S | Par físico de 180 minutos, anterior à entrada da ata | `app/ponto/turnos.py:1552-1554` |
| Revisão | As duas pontas da manhã pertencem a `disputadas` | `app/ponto/turnos.py:1589` |
| Publicação | O código retira a saída do bloco da manhã | `app/ponto/turnos.py:1590-1592` |

**Segura o pronto da fatia.** O defeito contraria diretamente a condição de x_4. Os 42 classificados como V1 pela sonda anterior precisam ser examinados novamente, assim como os demais blocos em dúvida. A sobra real permanece [nao verificado]. `x_4_aval_da_volta.txt:1`, `x_6_medida_e_prova.txt:7`, `CLAUDE.md:167-171`

### B8 — Defeito desta volta

| Passo | Resultado | Referência |
|---|---|---|
| D 01:00 E | Fica sem saída quando chega outra entrada | `app/ponto/turnos.py:1479-1483` |
| D 20:00 E | Mesmo dia permite separar | `app/ponto/turnos.py:402` |
| Início | Passa a ser 20:00 | `app/ponto/turnos.py:1345-1347` |
| D 21:00 S | Fecha 60 minutos | `app/ponto/turnos.py:1552-1554` |
| D+1 02:00–04:00 | Vão de 5h e envelope de 8h desde o início adotado. Continua em D | `app/ponto/turnos.py:398-404` |

Uma saída faltante às 19:00 permitiria herdar o início das 01:00 e alcançar 27h, separando o último par. Uma saída às 05:00 permitiria iniciar outra jornada às 20:00. O dia dos últimos 120 minutos permanece incerto pela regra. `app/ponto/turnos.py:398-404`, `app/docs/LEIS.md:119,122`

**Destino:** saldo estrutural da O280, sujeito à medição real. Ausente nos dados, integra a lista da mesma obra, fatia k/N, numeração [nao verificado]. `CLAUDE.md:166-174`

A busca de consumidores na cópia encontrou a ativação da v3 na porta nova e seu consumo por `diff_calculador`. `app/ponto/calculador/dia_e_pares.py:32-35`, `app/ponto/management/commands/diff_calculador.py:65-75`

## 4. Recontagem independente

**Limites da sonda**

- Usa o histórico integral da porta. A equivalência da população de blocos com os 192 anteriores precisa ser medida, pois x_5 aplicava um recorte de 12 dias. `app/ponto/calculador/dia_e_pares.py:74-82`, `x_5_sonda_da_sessao.py:17-21`
- Quando o juiz não identifica o instante da lâmpada incerta, a localização pode permanecer indeterminada. O contador correspondente impede declarar zero indevidamente. `app/ponto/juiz_batida.py:98-118`
- B5 e B8 são contados pelas suas formas estruturais, sem os horários fixos dos exemplos artificiais. O alcance em produção está [nao verificado].
- A execução integral em menos de 60 segundos está [nao verificado]. A sonda tem limite de 55 segundos e identifica execução incompleta.
- `jornadas` serve exclusivamente para selecionar os blocos que o produto abriu com motivo `duvida`. As pontas físicas anteriores à retirada da saída são capturadas em `turnos.py:1564`. O julgamento usa as marcas gravadas e as respostas diretas de `periodos_do_dia`.

```python
import datetime as dt
import signal
import time
from collections import Counter, defaultdict
from functools import lru_cache
from unittest import mock

from django.db import connection, transaction
from django.utils import timezone
from ponto.models import Batida
import ponto.calculador.dia_e_pares as m
import ponto.turnos as tr
import ponto.juiz_batida as juiz
from escala.alimentacao import vinculo_do_dia
from escala.utils import cadeia_do_dia, _match_marcos
from escala.regua_defesa import RAIO_DO_MARCO_MIN
from ponto.motor_calculo_v2 import MotorBase

comps = [
    ('10/2026', dt.date(2026, 9, 21), dt.date(2026, 10, 20)),
    ('11/2026', dt.date(2026, 10, 21), dt.date(2026, 11, 20)),
    ('12/2026', dt.date(2026, 11, 21), dt.date(2026, 12, 20)),
    ('01/2027', dt.date(2026, 12, 21), dt.date(2026, 12, 29)),
]

TETO = tr.ENVELOPE_FECHO_SEGUNDOS
DIA = dt.timedelta(days=1)
real = m.parear_turnos
real_dia = m.dia_e_pares_dos_juizes
real_ata = juiz.periodos_do_dia
real_fecho = tr._fechar_aberto_na_pausa_sem_volta
cap = []
ctx = {}

def minuto(z):
    if timezone.is_aware(z):
        z = timezone.localtime(z)
    return z.replace(tzinfo=None, second=0, microsecond=0)

def tipo(b):
    return (b.tipo or '').upper()[:1]

def seg(a, b):
    return (b.timestamp - a.timestamp).total_seconds()

def hora(b):
    return timezone.localtime(b.timestamp).strftime('%d/%m %H:%M:%S')

# Captura insumos originais da porta - dia_e_pares.py:14-35.
def espiao_dia(cid, ini, fim, **kw):
    ctx.clear()
    ctx.update(cid=cid, celulas=kw['celulas'],
               vinculos=tuple(kw['vinculos']), atas={}, pre=())
    return real_dia(cid, ini, fim, **kw)

# Resposta direta do juiz, antes de virar mapa do pareador.
def espiao_ata(cel, *a, **k):
    try:
        r = real_ata(cel, *a, **k)
    except Exception:
        ctx['atas'][cel.data] = None
        raise
    ctx['atas'][cel.data] = r
    return r

# Último estágio físico antes de turnos.py:1575-1592.
def espiao_fecho(*a, **k):
    r = real_fecho(*a, **k)
    ctx['pre'] = tuple(r)
    return r

# Mesmo ponto de observação de x_5.
def espiao(*a, **k):
    r = real(*a, **k)
    if a[0]:
        cap.append((tuple(a[0]), k['marcos_por_dia'], r, dict(ctx)))
    return r

def analisar(bs, marcos, r, dados, ini, fim, registrar, tot):
    cid = dados['cid']
    cru = sorted(bs, key=lambda b: (b.timestamp, b.pk))
    por_pk = {b.pk: b for b in cru}
    pos = {b.pk: i for i, b in enumerate(cru)}
    por_min = defaultdict(list)
    for b in cru:
        por_min[minuto(b.timestamp)].append(b)

    cs = dados['celulas']
    vs = dados['vinculos']
    chaves = {(cid, d): c for d, c in cs.items()}

    @lru_cache(None)
    def dono(d):
        v = vinculo_do_dia(cid, d, vs, celulas=chaves)
        return getattr(v, 'pk', None)

    disputas = set()
    sem_local = set()
    reivind = defaultdict(set)
    confirmadas = defaultdict(set)
    entradas = defaultdict(set)

    # juiz_batida.py:109-118,337-352.
    for d, a in dados['atas'].items():
        if a is None:
            sem_local.add(d)
            continue

        ps = a.get('papeis') or []
        ata = getattr(cs.get(d), 'ata', None)
        lamps = ata.get('lampadas') if isinstance(ata, dict) else None

        if a.get('desalinhado'):
            if lamps and a.get('porque') != 'ata sem geradora vigente':
                sem_local.add(d)
            continue

        completo = bool(a.get('entrada') and a.get('saida'))
        bordas = [
            p for p in ps
            if p.get('borda_externa') and p.get('instante_luz')
        ]
        if completo and len(bordas) == 2 and all(
            p.get('instante_marco') for p in bordas
        ):
            if all(
                abs((p['instante_luz'] - p['instante_marco'])
                    .total_seconds()) / 60
                > MotorBase.CADASTRO_NAO_DESCREVE_MIN
                for p in bordas
            ):
                continue

        for p in ps:
            z = p.get('instante_luz')
            if p.get('acesa') is None:
                z = z or juiz._instante_da_luz(
                    p.get('instante_marco'), p.get('luz')
                )
                if z is None:
                    # Ata posicional ou sem identidade temporal.
                    sem_local.add(d)
                else:
                    disputas.add(minuto(z))
                continue

            if not p.get('acesa') or not z:
                continue

            z = minuto(z)
            marcas = por_min.get(z, ())
            reivind[z].add((d, p.get('chave'), p.get('tipo')))

            if len(marcas) > 1:
                disputas.add(z)
            elif not marcas:
                if p.get('borda_externa'):
                    sem_local.add(d)
            else:
                b = marcas[0]
                k = p.get('tipo')
                if completo and k:
                    confirmadas[z].add((d, k))
                if (p.get('borda_externa') and k == 'E'
                        and (completo or tipo(b) == 'E')):
                    entradas[z].add(d)

        if completo:
            lo, hi = minuto(a['entrada']), minuto(a['saida'])
            disputas.update(
                z for z, marcas in por_min.items()
                if len(marcas) > 1 and lo < z < hi
            )

    disputas.update(
        z for z, pedidos in reivind.items() if len(pedidos) > 1
    )

    dias_disputa = {z.date() for z in disputas}

    def incerta(b, esperado):
        z = minuto(b.timestamp)
        return (
            z in disputas
            or len(por_min[z]) > 1
            or any(k != esperado for _, k in confirmadas[z])
        )

    def dia_bruto(b):
        z = minuto(b.timestamp)
        ds = {d for d, _ in confirmadas[z]} | entradas[z]
        return next(iter(ds)) if len(ds) == 1 else z.date()

    # Reutiliza o juiz de marco sobre os tipos gravados.
    # turnos.py:1644-1649; escala/utils.py:617.
    locs = [(timezone.localtime(b.timestamp), tipo(b)) for b in cru]

    @lru_cache(None)
    def entrada_marco(d):
        if d in cs:
            return None
        mm = marcos.get(d)
        if not mm:
            return None
        cadeia = cadeia_do_dia(
            d, mm, [mm[2:]] if mm[2] and mm[3] else []
        )
        if not cadeia:
            return None
        _, orfas = _match_marcos(
            cadeia, locs, [False] * len(locs),
            RAIO_DO_MARCO_MIN, derivar=False,
        )
        return orfas.ocupantes.get(0, (None,))[0]

    def prova_entrada(b):
        z = minuto(b.timestamp)
        return (
            bool(entradas[z])
            or entrada_marco(z.date()) == b.timestamp
        )

    pre = sorted(
        (t for t in dados['pre'] if t.entrada),
        key=lambda t: (t.entrada.timestamp, t.entrada.pk),
    )
    post = {t.entrada.pk: t for t in r if t.entrada}
    usados = {t.saida.pk for t in pre if t.saida}
    usadas_e = {t.entrada.pk for t in pre}

    def saida_bruta(t):
        e = por_pk[t.entrada.pk]

        # Ponta observada, cuja identidade será julgada pelo fato bruto.
        if t.saida:
            return por_pk[t.saida.pk]

        # Sem ponta física: procura S gravada imediatamente seguinte.
        i = pos[e.pk] + 1
        if i >= len(cru):
            return None
        s = cru[i]
        if (tipo(s) != 'S' or s.pk in usados or s.pk in usadas_e
                or tr._par_degenerado(seg(e, s))
                or seg(e, s) > TETO):
            return None
        return s

    def sem_cadastro(*bs):
        dias = {minuto(b.timestamp).date() for b in bs}
        return all(
            not any(marcos.get(d) or ())
            and not getattr(cs.get(d), 'ata', None)
            for d in dias
        )

    def par_limpo(e, s):
        return (
            s is not None and tipo(e) == 'E' and tipo(s) == 'S'
            and not e.is_intervalo and not s.is_intervalo
            and not incerta(e, 'E') and not incerta(s, 'S')
            and not tr._par_degenerado(seg(e, s))
            and seg(e, s) <= TETO
            and dono(dia_bruto(e)) == dono(dia_bruto(s))
        )

    # Inícios possíveis, deduzidos em ordem das marcas.
    # turnos.py:393-404; LEIS.md:119,122,155.
    estados = set()
    ant = None

    for k, t in enumerate(pre):
        e = por_pk[t.entrada.pk]
        s = saida_bruta(t)
        p = post[e.pk]
        de = dia_bruto(e)

        novos = {(e.pk, de)}
        if ant:
            ea, sa = ant
            continua = set()
            separa = False

            for pk, da in estados:
                a = por_pk[pk]
                if (
                    dono(da) != dono(de)
                    or prova_entrada(e)
                    or seg(a, s or e) > TETO
                ):
                    separa = True
                elif sa is None or incerta(sa, 'S'):
                    # Uma saída faltante pode mudar a decisão.
                    continua.add((pk, da))
                    if seg(ea, e) > 21600:
                        separa = True
                elif 0 <= seg(sa, e) <= 21600:
                    continua.add((pk, da))
                else:
                    separa = True

            novos = continua | (novos if separa or not continua else set())

        dias_possiveis = {d for _, d in novos}

        if ini <= p.data_turno <= fim:
            tot['blocos_com_entrada'] += 1

            # Uso exclusivo de jornadas: identificar a população-alvo.
            if r.jornadas[e.pk][2] == 'duvida':
                tot['abertos_em_duvida'] += 1
                dz = {minuto(e.timestamp).date(), de}
                if s:
                    dz.add(minuto(s.timestamp).date())

                if incerta(e, 'E') or (s and incerta(s, 'S')):
                    grupo = 'A_DUVIDA_PROPRIA'
                elif s is None:
                    grupo = (
                        'INDETERMINADO' if sem_local & dz
                        else 'C_SEM_SAIDA'
                    )
                elif len(dias_possiveis) > 1:
                    grupo = 'D_DEPENDE_DE_SAIDA_ANTERIOR'
                elif sem_local & dz or not par_limpo(e, s):
                    grupo = 'INDETERMINADO'
                elif dias_disputa & dz:
                    grupo = 'B_SOBRA_OUTRA_MARCA'
                else:
                    grupo = 'SOBRA_SEM_OUTRA_MARCA_LOCALIZADA'

                registrar(grupo, cid, e, s)

            # B5: saída provisória antes do teto, efetiva depois.
            # turnos.py:1339,1548-1554,1575.
            if k >= 1 and p.saida and t.saida:
                ta = pre[k - 1]
                pa = post[ta.entrada.pk]
                ea, sa = ta.entrada, ta.saida

                if (sa and pa.saida
                        and pa.data_turno == p.data_turno
                        and minuto(ea.timestamp).date()
                            != minuto(e.timestamp).date()
                        and 0 <= seg(sa, e) <= 21600
                        and not prova_entrada(e)
                        and dono(dia_bruto(ea)) == dono(de)
                        and seg(ea, t.saida) > TETO):

                    miolo = cru[pos[e.pk] + 1:pos[t.saida.pk]]
                    provisoria = miolo[0] if miolo else None

                    if (provisoria and tipo(provisoria) == 'S'
                            and seg(ea, provisoria) <= TETO
                            and (provisoria.is_intervalo
                                 or tr._par_degenerado(
                                     seg(e, provisoria)))):
                        grupo = (
                            'B5' if sem_cadastro(ea, sa, e, t.saida)
                            else 'B5_FORMA_COM_CADASTRO'
                        )
                        registrar(grupo, cid, e, t.saida,
                                  exemplo=(ea, sa, e, provisoria, t.saida))

            # B8: entrada aberta, par do mesmo dia, par na virada.
            # turnos.py:402,1345-1347.
            if k >= 2 and p.saida and t.saida:
                ta, tb = pre[k - 2:k]
                ea, eb, sb = ta.entrada, tb.entrada, tb.saida
                pb = post[eb.pk]

                if (ta.saida is None and saida_bruta(ta) is None
                        and sb and pb.saida
                        and minuto(ea.timestamp).date()
                            == minuto(eb.timestamp).date()
                        and minuto(eb.timestamp).date()
                            != minuto(e.timestamp).date()
                        and pb.data_turno == p.data_turno
                        and seg(ea, eb) > 21600
                        and 0 <= seg(sb, e) <= 21600
                        and seg(ea, t.saida) > TETO
                        and seg(eb, t.saida) <= TETO
                        and not prova_entrada(eb)
                        and not prova_entrada(e)
                        and dono(dia_bruto(ea))
                            == dono(dia_bruto(eb)) == dono(de)):
                    grupo = (
                        'B8' if sem_cadastro(ea, eb, sb, e, t.saida)
                        else 'B8_FORMA_COM_CADASTRO'
                    )
                    registrar(grupo, cid, e, t.saida,
                              exemplo=(ea, eb, sb, e, t.saida))

        estados = novos
        ant = (e, s)


class Prazo(BaseException):
    pass

def alarme(*_):
    raise Prazo()

inicio = time.monotonic()
geral = Counter()
gente_total = defaultdict(set)
mins_total = Counter()
completas = 0
antigo_handler = signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, 55)

try:
    with transaction.atomic(), \
         mock.patch.object(m, 'parear_turnos', espiao), \
         mock.patch.object(m, 'dia_e_pares_dos_juizes', espiao_dia), \
         mock.patch.object(juiz, 'periodos_do_dia', espiao_ata), \
         mock.patch.object(tr, '_fechar_aberto_na_pausa_sem_volta',
                           espiao_fecho):

        with connection.cursor() as cur:
            cur.execute('SHOW transaction_read_only')
            if cur.fetchone()[0] != 'on':
                raise RuntimeError('transacao')

        for nome, ini, fim in comps:
            ids = sorted(set(Batida.objects.filter(
                timestamp__date__gte=ini,
                timestamp__date__lte=fim + DIA,
            ).values_list('colaborador_id', flat=True)))

            n = Counter()
            gente = defaultdict(set)
            mins = Counter()
            ex = defaultdict(list)
            tot = Counter()

            def registrar(grupo, cid, e, s, exemplo=None):
                n[grupo] += 1
                gente[grupo].add(cid)
                if s:
                    mins[grupo] += int(seg(e, s) // 60)
                if len(ex[grupo]) < 3:
                    marcas = exemplo or ((e, s) if s else (e,))
                    ex[grupo].append(tuple(hora(b) for b in marcas))

            lotes = 0
            for i in range(0, len(ids), 40):
                restante = int((55 - (time.monotonic() - inici

[truncado em 20000 de 24289 caracteres]

## 30/12 08:33 · sessao 0efd3600cfd1 · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/static/pwa.js:174

Cura e sonda entregues na cópia, dentro dos dois tetos.

### Numstat

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/static/pwa.js | 70 | 34 |
| app/templates/ponto/bater_ponto_v2.html | 2 | 0 |
| app/templates/ponto/triagem/base_triagem.html | 2 | 0 |
| app/ponto/tests/test_fila_offline_recusa.py | 120 | 0 |

**Produto 74/74. Teste 120/120.** O arquivo novo está listado pela comparação com `/dev/null`. [nao verificado]

### Decisões

- **B-1** — Exclusão mediante HTTP 200 com `ok` ou `ja_registrada`, conforme ambos os kernels. `app/static/pwa.js:176-177`, `app/api/views_core.py:540,806`, `app/api/views.py:561,822`.
- **B-2** — Recusas definitivas conservam o item inteiro, acrescentando motivo e instante da recusa. `app/static/pwa.js:178-183`.
- **B-3** — Respostas inconclusivas conservam a pendência. `app/static/pwa.js:174-186`.
- **B-4** — Ordenação cronológica e salto das recusadas. `app/static/pwa.js:152-154`.
- **B-5** — Aviso persistente com tipo, hora local, dia e motivo em `textContent`. `app/static/pwa.js:210-236`, `app/templates/ponto/bater_ponto_v2.html:39`, `app/templates/ponto/triagem/base_triagem.html:16`.
- **B-6** — Botão individual condicionado a `hxConfirmar` e à confirmação positiva. `app/static/pwa.js:222-234`.
- **B-7** — Indicador conta exclusivamente as pendências de envio. `app/static/pwa.js:200-209`.
- **B-8** — Fluxo de batida direta preservado e falhas do aviso tratadas. `app/templates/ponto/bater_ponto_v2.html:376-425`, `app/static/pwa.js:195-199,238`.
- **B-9** — IndexedDB permanece na versão 2, compatível com itens sem `recusa`. `app/static/pwa.js:50,154`.
- **B-10** — Gatilhos existentes de sincronização preservados. `app/static/pwa.js:356-364`.

### Dez mutantes para o RED-CERTO

Todos os trechos a plantar pertencem a `app/static/pwa.js`. Os resultados esperados estão em `app/ponto/tests/test_fila_offline_recusa.py`.

| Linha | Trecho literal | Troca | Caso que deve cair |
|---:|---|---|---|
| 174 | `if (resp.redirected) continue;` | `if (false) continue;` | Redirecionamento, teste:81 | [nao verificado]
| 176 | `['ok', 'ja_registrada'].includes(data?.status)` | `!!data` | Estado desconhecido e intervalo, teste:80-81 | [nao verificado]
| 178 | `[400, 409, 422]` | `[409]` | Retenção de 400 e 422, teste:65,80 | [nao verificado]
| 179 | `['colab_desligado', 'colab_ferias', 'colab_situacao_invalida'].includes(data?.codigo)` | `true` | 403 de sessão, teste:81 | [nao verificado]
| 180 | `data?.erro === 'Colaborador não encontrado.'` | `true` | 404 inconclusivo, teste:81 | [nao verificado]
| 183 | `{...b, recusa:` | `{...b, foto: null, recusa:` | Integridade do item, teste:66 | [nao verificado]
| 154 | `if (b.recusa) continue;` | `if (false) continue;` | Reenvio indevido, teste:70 | [nao verificado]
| 200 | `fila.filter(b => !b.recusa).length` | `fila.length` | Contagem, teste:69,84 | [nao verificado]
| 220 | `linha.textContent = 'Batida das '` | `linha.innerHTML = 'Batida das '` | Motivo literal com `<b>`, teste:68 | [nao verificado]
| 229 | `if (!await hxConfirmar('Confirma que acertou esta batida com o DP?', 'Já acertei com o DP')) return;` | `await hxConfirmar('Confirma que acertou esta batida com o DP?', 'Já acertei com o DP');` | Cancelamento, teste:98 | [nao verificado]

### Verificação

A sonda usa IndexedDB real, `registrarBatidaOffline` e dublê de `fetch` em Chromium. `app/ponto/tests/test_fila_offline_recusa.py:20-55,112-120`.

- `git diff --check` e sintaxe Python conferidos.
- Sintaxe JS, RED, mutantes e suíte **[nao verificado]**. O executável `node` está ausente do PATH. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 08:29 · sessao 4bd71199992a · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: achado | mudar D-2, D-3 e D-4 | proximo: construir portão por cobertura e ensaio integral ordenado | onde: bin/sombra.sh:505-538, bin/deploy.sh:133-148

## 1. Censo dos leitores e lançadores

| Leitor | O que fazer com pendentes |
|---|---|
| `bin/deploy.sh:144-147` | Julgar a árvore candidata antes de migrar. |
| `bin/trava.sh:40-65` | Dinheiro exige cobertura integral enquanto desconhecer a fatia. |
| `bin/placar_code.sh:151-161,550` | Exibir os dois pendentes e distinguir cobertura reduzida de verde integral. |
| `bin/simular_folha.sh:67-70` | Exigir cobertura integral e conservar a guarda de competência. |
| `bin/diff_janela_he_total.sh:17-22` | Idem, sob a trava existente. |
| `bin/sombra.sh:198-233` | A cobertura temporal continua sendo julgada separadamente. |
| `app/core/sombra_cobertura.py:33-38` | Preservar a pergunta sobre o período coberto. |
| `bin/sombra.sh:274-317` | Publicar captura vinculada ao SHA-256 do carimbo efetivamente gravado. Republicar quando mudar a cobertura. |
| `app/core/management/commands/pipeline_placar.py:40-53,63-84,113-150` | Continuar julgando execuções de produção. Os encadeados não integram diretamente `esperados()`. |
| `bin/integrador.sh:14-32` | Herda o portão da trava por raia, antes de montar o lote. |
| `app/core/integrador_lote.py:638,753-761` | Usa duas portas de publicação com dispensa de sombra. Ambas precisam passar pelo novo juiz central. |
| `bin/molde_fatia/cadeia.sh:32,48,89` | Mesma obrigação no reload e no deploy final. |
| `bin/molde_autocura/cadeia.sh:31,45,86` | Mesma obrigação. |
| `bin/deploy_agendado.sh:8-13` | Encaminha as fatias pela esteira existente. |
| `bin/suite.sh:811-824` | Certifica a candidata. A exigência de cobertura permanece no portão de publicação. |
| `bin/pista_certifica.sh:54-56` | Certifica o SHA do pouso. |
| `bin/suite_impacto_host.sh:136-157` | Bateria de host, incluindo instrumentos da sombra. Preservar o isolamento. |

`bin/lote.sh` e `bin/pousa*.sh` estão ausentes da cópia. Lançadores existentes fora dela [nao verificado].

**Achado crítico:** `--sem-sombra` e `DEPLOY_SEM_SOMBRA` hoje desviam integralmente do portão. Alterar somente `--conferir` deixaria escapar justamente os pousos do integrador e das cadeias. (bin/deploy.sh:85-89,133-148)

## 2. D-1 — Confirmado

- A lista atual contém somente `pipeline_placar`, excluído porque depende do envelope de produção. (bin/sombra.sh:120-125)
- O container recebe a lista, compara o nome do comando e registra `pulado`, duração zero. (bin/sombra.sh:185,481-484)
- O contador `SOMBRA_FORA_DO_ENSAIO` já existe. Acrescentar os dois por uma única lista de pendências, mantendo distinguível a exclusão permanente. (bin/sombra.sh:516-532)
- O cron continua chamando `--refazer --dump-agora` e `--bloco`. Nenhuma mudança em `app/config/crons.py`. (app/config/crons.py:403-405)
- O selo permanece encadeado ao CXR. A auditoria permanece às 07:56. (app/config/crons.py:1959,608)
- **O selo é escritor.** Apura e lavra o retrato ausente, ou relavra colaboradores desatualizados. (app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61,266-269)
- Sem ele, os comandos posteriores podem encontrar HE anterior à relavratura. A ocorrência concreta de diferenças hoje [nao verificado]. (app/config/crons.py:2100-2117)
- O carimbo do TXT é uma `MetricaSnapshot` da empresa, competência e tentativa. O ensaio escreve no banco sombra. A execução produtiva escreve no banco produtivo. (app/folha/porta_export.py:1267-1292,1390-1417, bin/sombra.sh:182-191)

## 3. D-2 — Mudar

Executar os dois comandos ao final do bloco reduzido perde a ordem original das escritas. O nome `--pendentes` pode permanecer, mas deve restaurar a base do dia e repetir o bloco integral ordenado na candidata. (bin/sombra.sh:327-386,475-513)

- Usar a mesma trava, após 04:45, e verificar a identidade do dump e da árvore ensaiada. (bin/sombra_trava.sh:15-39, bin/trava.sh:28-36, bin/sombra.sh:428-429)
- A sombra pode ter recebido incrementais e outras escritas durante a manhã. O carimbo atual preserva o verde mesmo após incremental. (bin/sombra.sh:198-215,585-593)
- O ensaio integral deve preceder qualquer liberação da fatia afetada. A disponibilidade da janela necessária [nao verificado].
- Um resultado ausente deve reprovar. Hoje o bloco imprime a comparação de quantidades, mas decide pelo número de erros e divergências. (bin/sombra.sh:516-538)
- Retorno 2 continua registrado como alarme de negócio, conforme o contrato. Erro de argparse vira 64. (bin/sombra.sh:508-513)

## 4. D-3 e D-4 — Juiz único

**Dependências comprovadas**

- Selo: `folha/porta_export.py`, `folha/export.py`, `colaboradores/models.py`, `ponto/janelas.py`, `ponto/services/he_pendente_lavrado.py`. (app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:34-39,81-92,114-117)
- Medição: modelos de ponto e escala, espelho, dia pago, fechamento, PDF, motor de cálculo e inteligência. (app/folha/porta_export.py:343-407,1276)
- Há chamada dinâmica de outro comando, `cartao_x_txt_divergentes`. Um fecho apenas de imports pode perdê-lo. (app/folha/porta_export.py:701)
- Auditoria: chamados, catálogo, juízes, reconciliador, colaboradores, ponto, geração de células, escala e core. (app/chamados/management/commands/auditar_invariantes_chamados.py:4-9,124-162,560-646,1244-1262,1404-1408,1679-1690)

| Juiz | Segurança | Últimos 30 merges |
|---|---|---|
| (a) Lista de pastas | Pode omitir dependência nova ou transitiva. | [nao verificado] |
| (b) Fecho dos imports | Pode omitir chamadas dinâmicas, configuração e escritores anteriores. | [nao verificado] |
| (c) Todo `app/`, com exclusões comprovadamente inertes | Abrange código, modelos, migrations e escritores do bloco. | [nao verificado] |

A cópia não possui repositório Git. `git rev-parse` e `git log --merges -30 --format=%h` retornaram 128. As três contagens [nao verificado].

**Escolha: (c).** Excluir somente templates, static, testes e documentação comprovadamente inertes. Mudança em configuração, instrumentos, arquivos desconhecidos ou dúvida sobre classificação exige ensaio integral. (app/docs/BACKLOG.md:924, app/folha/porta_export.py:387-407,701)

D-3 precisa vincular a prova integral à candidata ensaiada. Limpar pendências globalmente permitiria que uma segunda fatia afetada aproveitasse a prova de outra. O carimbo atual sequer contém identidade da árvore. (bin/sombra.sh:530-532,548-568)

## 5. O que está no ar e a cláusula pétrea

- A testemunha é `logs/deploy.stamp`, campo `COMMIT`, gravado pelo próprio deploy. Já existe leitor `_commit_no_ar()`. (bin/deploy.sh:408-414, bin/import_tardio_contra_o_ar.py:45-55)
- O portão roda antes de `migrate`, portanto pode consultar o carimbo anterior. Sua existência e validade hoje [nao verificado]. (bin/deploy.sh:120-150,295)
- Comparar também alterações não commitadas, inclusões, exclusões e renomes. `--reload-copia` publica antes do commit, enquanto o carimbo grava HEAD. Comparar apenas dois commits é insuficiente nesse caminho. (bin/deploy.sh:77-82,412, bin/molde_fatia/cadeia.sh:36-48)
- O reload agendado somente fica dispensado quando comprovadamente não publica alteração afetada. (bin/deploy.sh:65,133)
- **Não dá para completar sem `bin/deploy.sh`.** Estimativa de 22 linhas para chamada central, modalidades dispensadas e identidade publicada. (bin/deploy.sh:133-148,408-414)
- Opus constrói `bin/deploy.sh` e os selos que exclusivamente o nomeiam dentro da lista fechada. Codex constrói sombra, trava, placar, instrumentos auxiliares e seus selos livres. (bin/codex_pergunta.sh:338-359)

## 6. Selos a preservar ou adaptar

- `bin/tests/test_sombra_bloco_falhou_rc.sh:38-83` — adaptar pendências, resultado ausente e retorno.
- `bin/tests/test_sombra_captura_teste.sh:62-88` — adaptar publicação e identidade.
- `bin/tests/test_deploy_portoes_antes_do_migrate.sh:78-146` — adaptar argumentos e testar recusa antes de migrate. Opus.
- `bin/tests/test_deploy_reload_gracioso.sh:17,119` — preservar modalidades e HUP.
- `bin/tests/test_deploy_recusa_conflito.sh:52-54` — preservar.
- `bin/tests/test_orcamento_contexto.sh:267-336` — preservar histórico.
- `bin/tests/test_sombra_guarda_num_sitio.sh:27-33` — preservar guarda única.
- `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:83-112` — preservar isolamento.
- `bin/tests/test_bloco_repoe_a_lavra.sh:18-23` — preservar ordem de reposição.
- `bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:14-26` — preservar.
- `bin/tests/test_placar_conta_o_retido_do_lastro.sh:504` — adaptar dublê se necessário.
- `bin/tests/test_recursos_sourced.sh:4-6` — preservar.
- `bin/tests/test_crons_na_documentacao.sh:18-20` — preservar.
- `bin/tests/test_medicao_de_cron_nao_expira.sh:150-174` — preservar.
- `app/core/tests/test_sombra_incremental.py:36-50` — preservar cobertura temporal.
- `app/core/tests/test_integrador_raia.py:65-66` — preservar portão por raia.
- `app/chamados/tests/test_contract_crons.py:564-594` — preservar universo e ordem.
- `app/chamados/tests/test_cron_longo_sai_da_medida.py:199-208` — preservar agendamento.
- `app/folha/tests/test_porta_sem_beco_cron.py:24-29` — preservar produção e rollout.
- `app/folha/tests/test_porta_do_export.py:59,589-605` — preservar recusa do TXT.
- `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:279-315` — preservar universo e veredito.

## 7. Matriz RED

| Caso | Plantar | Esperar |
|---|---|---|
| 1. Cobertura | Diff afetado, pendente, inclusive `--sem-sombra` | Recusa, zero migrate/HUP. Dublês de host. (bin/tests/test_deploy_portoes_antes_do_migrate.sh:141-146) |
| 2. Carimbo | `OK` com dois pendentes | Placar declara cobertura incompleta. Dublê. (bin/placar_code.sh:151-161) |
| 3. Leitores | Divergência 01/2027 | TXT fechado. Selo existente com dados de teste. (app/folha/tests/test_porta_do_export.py:59,589-605) |
| 4. Ordem | Selo altera HE, leitor posterior observa o valor | Completar ao final não libera. Bloco integral ordenado libera. Dublê de estado. (bin/sombra.sh:475-513) |
| 5. Falha | RC 1, linha ausente, carimbo não gravado | Pendente preservado, recusa e aviso. RC 2 registrado como alarme. Dublês. (bin/sombra.sh:508-538) |
| 6. Economia | Executor falso contabiliza os dois comandos | Corrida reduzida pula exatamente ambos. Histórico real posterior abaixo de 8.200 s. (bin/sombra.sh:481-484,521-524) |

O caso 6 comprova exclusão sem Docker. A duração real e a divergência produtiva de janeiro [nao verificado].

## 8. Primeira madrugada e retorno

- x_4 registra 1.305 + 526 = **1.831 s** nos dois comandos. Economia efetiva da primeira corrida reduzida [nao verificado].
- Carimbo legado sem campo, restauração interrompida ou resultado incompleto devem fechar o portão. (bin/sombra.sh:89-97,347-349,427-431)
- A grade conserva o p95 dos sete dias. A corrida pode caber enquanto o orçamento renderizado ainda recusa. (bin/crons_duracao.py:10,69-101)
- Retorno proposto em um único ato operacional: restaurar o bloco integral pelo mesmo instrumento e emitir carimbo integral novo. A reversão somente do código não recompõe o carimbo do dia. (bin/sombra.sh:427-431,530-538)

## 9. Teto proposto

| Arquivo | Linhas |
|---|---:|
| `bin/sombra.sh` — lista, juiz, carimbo, repetição ordenada | 125 |
| `bin/deploy.sh` — portão e identidade | 22 |
| `bin/trava.sh` | 7 |
| `bin/placar_code.sh` | 8 |
| `bin/simular_folha.sh` e `bin/diff_janela_he_total.sh` | 6 |
| Reserva | 12 |
| **Instrumento / testes / produto** | **180 / 120 / 0** | [nao verificado]

Estimativa, suficiência [nao verificado]. Distribuir testes em 60 linhas de bloco/juiz, 40 de deploy e 20 de placar. Cortar primeiro opções de apresentação e reaproveitar os dublês existentes. [nao verificado]

**Questão de lei:** o integrador e as cadeias copiam código para o bind-mount vivo antes do portão de deploy. Se a obrigação for impedir também essa cópia antes da prova, o fluxo do integrador exigirá compatibilização com o teto de zero linhas em `app/`. (bin/deploy.sh:77-80, app/core/integrador_lote.py:638, bin/molde_fatia/cadeia.sh:36-48)

PERGUNTAS DE LEI: 1

## 30/12 08:26 · sessao 4f48108abb35 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar o aval e abrir o dossie | onde: app/docs/CORTES.md:764

**1. Divergências.** Nenhuma encontrada. O aval atende à exigência de autorização expressa dos cortes anteriores. (app/docs/CORTES.md:2471,3323,3685; x_1_aval.txt:1)

**2. Registro.** Sim, no mesmo turno, pela regra CORTES-REGISTRADOS (app/docs/CORTES.md:612).
O CORTES.json é a fonte e o LEIS.md deve receber uma linha correspondente, como ato autorizado. Dispensa novo L-NNN. (bin/tests/test_leis_indice.sh:4-8; app/docs/LEIS.md:212,384)
Os documentos entram no commit do pouso próprio, conforme L-106. (app/docs/LEIS.md:134)

**3. Escopo.** O plano respeita os dois comandos, os horários, o teto e a prioridade autorizada. (x_3_aviso_respondido.md:1; x_1_aval.txt:1)
A divisão entre Codex e Opus está correta. O toque em deploy.sh torna obrigatórios mão única, Opus final independente e APROVA-DIFF. (CLAUDE.md:348-354) [nao verificado]
A porta do TXT tem carimbo próprio por empresa e competência. (app/folha/porta_export.py:1377-1417)

**Observações para o dossiê**

1. O registro do novo aval na documentação de 30/12 está [nao verificado].
2. O selo dos leitores também pode relavrar HE. O censo deve abranger seus escritores e leitores posteriores. (app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30-61)
3. Conferir os demais consumidores do carimbo e preservar as guardas existentes. (bin/diff_janela_he_total.sh:19; bin/simular_folha.sh:68; bin/deploy.sh:132-147)
4. Incluir o ensaio completo sob demanda, a leitura dos alarmes pelo Code e os seis casos obrigatórios do contrato. (x_2_contrato.md:16,33,82-87)
5. A economia efetiva e a recuperação da folga na grade permanecem [nao verificado]. O p95 conserva medições anteriores. (bin/crons_duracao.py:69-101)

## 30/12 08:26 · sessao 59f693f8a553 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor sobre a peça reduzida | onde: app/static/pwa.js:158

**1. Regra viva:** o aval x_1 autoriza expressamente a construção que aguardava decisão de Ronald. `app/docs/CORTES.md:3710`
O defeito existe. A fila apaga tanto o HTTP 400 quanto o HTTP 200 `ignorada_intervalo`. `app/static/pwa.js:158-175; app/api/views_core.py:677-691`
A cura respeita a L-030, conservando a batida recusada e preservando o envio direto. `app/docs/LEIS.md:78; CLAUDE.md:124-125`

**2. Escopo:** a sessão atende ao aval, inclusive o teto de 74/120 linhas, uma volta e o segundo defeito guardado no BACKLOG. `CLAUDE.md:277-281; app/docs/BACKLOG.md:2835`
O rito previsto está correto. RED primeiro, mutantes, verificação Codex, inteira certificada, opus final e pouso num ato só. `CLAUDE.md:21-22,176-177; .claude/skills/cura-e-selos/SKILL.md:38-51; .claude/skills/raias-e-pouso/SKILL.md:46-49`

**Observações**
1. As 55 pessoas expostas superam o mínimo de 10 em risco. Perdas efetivas, dias e minutos [nao verificado]. `app/docs/BACKLOG.md:2835; app/docs/CORTES.md:3710`
2. Registro do novo aval e do segundo defeito guardado [nao verificado]. A linha encontrada ainda aguarda Ronald. `app/docs/BACKLOG.md:2835`
3. A recarga original aparece na cópia. A integração completa da peça vizinha reduzida [nao verificado]. `app/static/pwa.js:42,431; app/templates/ponto/bater_ponto_v2.html:369-373`
4. Distinguir 403 cadastral de falha de autenticação e conservar respostas inconclusivas. `app/api/views_core.py:390-416; app/static/pwa.js:158-180`
5. O aviso persistente exige inserir o indicador na tela v2 e comprovar sua volta após reabertura. `app/templates/ponto/bater_ponto_v2.html:122-131; app/static/pwa.js:184-203`

## 30/12 08:25 · sessao a646cb8e97eb · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe sim | seguram 2 | reduzir | saldo 0 de produto e 0 de teste | proximo: isolar a confirmacao do fluxo anterior | onde: app/core/intake_operador.py:233

**DECIDIDO PELA LEI — PARADA 3(c): reduzir | contestavel.** B1 repete a mistura de pessoas do laudo x_2. Há consertos locais que cabem no teto, mas a preservação das demais respostas não está demonstrada. `CLAUDE.md:224-235`; `app/core/intake_operador.py:225-243`.

### 1. Julgamento pelo item (9)

| Achado | Decisão | Precisa de erro do modelo? | A prévia revela o erro? |
|---|---|---|---|
| B1 | **SEGURA.** Pessoa diferente da pedida. | Não. O modelo pode corretamente omitir o colaborador que não encontrou, e o core conservar Ana. | Sim, mostra Ana. |
| B5 | **SEGURA.** 30/12 não foi escrito nem veio de busca. | Não. Mesmo recebendo 30/01 corretamente, o core produz 30/12. | Sim, mostra 30/12/2026. |
| B6 | **LISTA.** O `template_id` efetivamente veio de busca, embora incompatível com a ordem dos horários pedidos. | Sim, na cena descrita. O modelo precisa preparar com a candidata incompatível. | Não na fixture. O rótulo contém código e descrição, sem horários. |

- B1 — `mensageria/nucleo/operador.py:25`; `app/core/intake_operador.py:122-140,225-243`.
- B5 — `app/core/intake_operador.py:31-49,59-91,265`.
- B6 — `app/core/intake_operador.py:142-150,180-188`; `app/core/tests/test_ia_operador.py:33`; `app/colaboradores/services/troca_pelo_chat.py:39-40`.
- A apresentação dos três passa por `app/core/views_ia.py:1045-1047`. Ocorrência com Haiku real [nao verificado].

### 2. Consertos locais dentro do teto

**B1 — candidato de conserto.** Substituir integralmente a linha 233 de `app/core/intake_operador.py` por:

```python
        elif set(re.findall(r'\b(?:da|de|do|pra|pro) ([a-z]+)\b', sobra) + re.findall(r'^\s*([a-z]+)\s*[,.;!?]?\s*$', sobra)) - COMUNS - PRONOMES - set(RELATIVOS) - set(SEMANA) - set(ik._MES_POR_NOME) - set(NUMEROS) - set(FESTAS) - set(busca.palavras_do_nome(anterior.get('nome'))):
```

Conserva a linha 234. Saldo zero. Conferência estática com Ana Prado em curso (`app/core/intake_operador.py:23-24,225-243`):

| Pedido | Resultado previsto |
|---|---|
| da joana amanha | Pergunta a pessoa. |
| joana amanha | Pergunta a pessoa, inclusive se o modelo omitir o colaborador. |
| ela amanha | Conserva Ana. |
| troca pra 5x2 amanha | Conserva Ana, recebidos os trechos de escala e data. |
| anaa amanha | Pergunta a pessoa. Hoje pode aceitar Ana por semelhança. |

Há ainda uma regressão concreta nessa solução. «comeca amanha» deixa `comeca` na sobra e passa a perguntar a pessoa. Portanto, o candidato **não satisfaz a condição de preservar as demais respostas**. `app/core/intake_operador.py:23-24,138,227-234`.

**B5 — recusar o trecho incompletamente interpretado.** Após `app/core/intake_operador.py:74`, inserir:

```python
    if re.search(r'\bmes (?:passado|que vem)\b', t) and any(isinstance(x, tuple) and len(x) == 3 and x[1] is None for x in ditos):
        return []
```

Para alcançar também o trecho abreviado pelo modelo, substituir a linha 104 por:

```python
    sufixo = re.search(r'\b' + re.escape(t) + r'( do mes (?:passado|que vem))\b', _plano(frase)) if t else None
    return (m[1] if m else '') + t + (sufixo[1] if sufixo else '')
```

Saem as linhas vazias 86, 141 e 151. Saldo zero. Os ordinais de mês que já são interpretados conservam suas tuplas de quatro elementos. `app/core/intake_operador.py:39-41,51-58`. Preservação integral das demais respostas [nao verificado].

### 3. Testes dos consertos candidatos [nao verificado]

Em `app/core/tests/test_ia_operador.py:253-263`, acrescentar à tabela `test_completa_ou_substitui_acao_aberta`:

```python
            ('joana amanha', self.joao.pk, 'joana', None, '2026-12-30'),
            ('joana amanha', None, None, None, '2026-12-30'),
            ('ela amanha', self.joao.pk, 'ela', self.joao.pk, '2026-12-30'),
            ('troca pra 5x2 amanha', None, None, self.joao.pk, '2026-12-30'),
            ('anaa amanha', self.joao.pk, 'anaa', None, '2026-12-30'),
```

Em `test_datas_soltas_e_ancora`, após `app/core/tests/test_ia_operador.py:296`:

```python
            ('dia 30 do mes que vem', ('2027-01-30', 'dia 30 do mes que vem'), None, ['data_inicio']),
            ('dia 30 do mes que vem', ('2027-01-30', 'dia 30'), None, ['data_inicio']),
```

Na linha 298, trocar `return_value=True` por `return_value='plant' in frase`, permitindo alcançar a prévia indevida do B5 antes da cura.

Retirar as sete linhas vazias 12, 13, 16, 19, 35, 38 e 63. Saldo zero. Nenhuma asserção retirada. Execução e contagem Git contra a base [nao verificado].

### 4. Regra única

**Não cabe com a semântica atual e a garantia de preservar respostas.** A mesma palavra desconhecida pode ser um nome alheio, um erro de digitação do nome anterior ou parte de uma instrução legítima. `app/core/intake_operador.py:122-140,225-243`.

Uma regra literal de rejeição de toda palavra sem testemunha recusaria três das quatro continuações válidas da tabela existente: «pode ser amanha», «nela, amanha» e «comeca na segunda». `app/core/tests/test_ia_operador.py:258-261`.

Além disso, retirar simplesmente os trechos fornecidos pelo modelo permite esconder a palavra problemática dentro de um trecho de data que o interpretador aceita parcialmente. `app/core/intake_operador.py:31-49,227-229,265`.

Quantidade de recusas indevidas nos 100 pedidos [nao verificado].

### 5. Menor pedaço independente

- Botões Confirmar e Cancelar, com identidade da proposta. `app/templates/core/_copiloto.html:171-192`.
- Consumo sob trava, recusa de proposta vencida e guarda de visibilidade no sim. `app/core/views_ia.py:916-934,166-167`.
- Conservar a preparação anterior por `_completar_intake` e `_abrir_intake`, retirando a entrada do operador. `app/core/views_ia.py:948-976`.

Esse recorte ainda precisa da prova integrada independente. Seu tamanho definitivo, impacto em produção e resultado das duas rodadas de 100 pedidos [nao verificado]. Os saldos zero acima referem-se aos consertos candidatos.

PERGUNTAS DE LEI: 0

## 30/12 08:24 · sessao 8d0ec02314c4 · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 2 | proximo: devolver ao dono com a sobra real por apurar | onde: app/ponto/turnos.py:1575

**1. Bloqueios anteriores**

- **B4 fechado.** Às 13:00, o mesmo dia permite separar o bloco. O fechamento posterior recupera 08:49–12:30 e a revisão preserva 13:00–16:46. São 221 + 226 = **447 minutos**. `app/ponto/turnos.py:402,1179,1575`
- **B5 continua bloqueando.** 01:00–22:00 = 1.260 min. A saída provisória das 02:00:30 faz o juiz aceitar a continuidade. Ela vira órfã e 04:00 fecha o segundo bloco. Como ambos já estão fechados antes de `rever_apos`, resultam **1.380/0**, quando deveriam resultar **1.260/120**. A variante 02:30 Si permanece vulnerável. `app/ponto/turnos.py:1339,1547,1562,1575`
- **Conserto B5:** consultar o juiz com a saída efetiva de cada bloco, incluindo os fechados antes das passagens posteriores. `app/ponto/turnos.py:1575-1587`

**2. Sobra zero**

- A recontagem reporta 192 dúvidas, distribuídas em 70 + 74 + 42 + 6, contra 1.822 abertos anteriormente. A sobra real está [nao verificado]. `x_6_medida_e_prova.txt:2-7`
- A sonda possui verificações próprias e consegue retornar `SOBRA`. Entretanto, utiliza as batidas, papéis, dias, início da jornada e recusas produzidos pelo próprio código examinado. Também restringe o histórico a 12 dias anteriores à competência. `x_7_sonda.py:17-21,31-42,90-99,115-117`
- **B7 — Falso zero.** Caso reproduzível por leitura: D 07:00 E, 10:00 S, 18:00 E, D+1 06:00 S. Ata de 18:00–06:00 com luz da saída incerta. O código disputa todas as marcas de D e abre também os 180 minutos claros da manhã. A sonda encontra `borda` na recusa e classifica a manhã como V1. `app/ponto/turnos.py:1748-1749,1589`, `x_7_sonda.py:84-85`
- **Conserto B7:** circunscrever a incerteza às marcas efetivamente afetadas e recontar pelo fato bruto, com o histórico integral da porta. `app/ponto/turnos.py:1743,1749,1778`, `app/ponto/calculador/dia_e_pares.py:74`

**3. Cinco pares de x_8**

| Colaborador | Par que deixou de fechar | Julgamento pela regra |
|---|---|---|
| col302 | 28/09 01:04–06:00 | Herança da véspera depende do bloco anterior [nao verificado]. |
| col382 | 26/09 21:25–23:05 | Dúvida na marca ou na ata [nao verificado]. |
| col788 | 30/09 08:05–21:59 | Dúvida nas pontas [nao verificado]. |
| col788 | 01/10 03:48–04:46 | Vão de 5h49min37s e envelope inferior a 26h favorecem a continuidade em 30/09. Exceções [nao verificado]. |
| col868 | 02/10 19:01–03/10 01:08 | Virada compatível com L-085. Disputa efetiva [nao verificado]. |

Faltam tipos gravados, demais batidas, atas, marcos e vínculos para julgar definitivamente os cinco. `app/docs/LEIS.md:119,121,122,155`

**4. Revisão depois do fecho**

- Uma passada em ordem basta se os pares físicos estiverem definitivos e cada dependência for recalculada. A propagação por `rever_apos` alcança o sucessor, inclusive quando este tinha motivo `continua` ou `separa`. Pode mudar seu dia. A seleção atual deixa escapar B5. `app/ponto/turnos.py:1575-1587`
- **B8 — Perda da incerteza do início.** Sem marcos ou ata, D 01:00 E, 20:00 E, 21:00 S, D+1 02:00 E, 04:00 S. O mesmo dia permite fechar 20:00–21:00, mas o código fixa início às 20:00 e atribui os 120 minutos seguintes a D. Se a saída faltante fosse 19:00, o envelope alcançaria 27h e cortaria. Se fosse 05:00, a jornada das 20:00 seria nova. O dia dos 120 minutos permanece incerto. `app/ponto/turnos.py:398-402,1345-1347,1575`
- **Conserto B8:** preservar a incerteza do início mesmo quando o dia do bloco já está determinado, propagando-a quando puder alterar o julgamento seguinte. `app/ponto/turnos.py:1345-1347`

**5. Leitores atuais e prova**

- Por leitura do patch, as mudanças ficam sob `jornada_v3` ou `separadores_v3`. Os parâmetros padrão preservam as respostas. O juiz do vão tem chamadas somente da porta nova e da bateria. `app/ponto/turnos.py:1193,1313,1562,1569,1735`
- A porta nova consulta e imprime. Gravação em banco por essa porta não foi identificada. `app/ponto/calculador/dia_e_pares.py:69-83`, `app/ponto/management/commands/diff_calculador.py:63-75`
- **B9 — Prova obrigatória incompleta.** O dado registra `cura_par1` com falha em `test_registro_por_sitio`. Há correção na allowlist, mas resultado posterior, suíte inteira, desempenho e igualdade da sombra nas quatro competências estão [nao verificado]. Completar a prova exigida no corte. `x_6_medida_e_prova.txt:15`, `app/ponto/tests/test_contract_no_batida_date.py:365`, `x_3_corte.txt:9,15`

**6. Invariantes**

- Repetições idênticas e embaralhamento são neutralizados por PK e ordenação. Recortar o universo de batidas pode mudar o resultado. `app/ponto/calculador/dia_e_pares.py:16-21,37-39`
- O consumo das pontas e a remoção do turno incorporado protegem contra reutilização da mesma marca. Prova universal [nao verificado]. `app/ponto/turnos.py:801-880,1092-1101`

**7. Casos 11 e 29**

- **11 correto.** A saída das 06:00 e a entrada das 12:00 distam seis horas exatas. Os 180 minutos adicionais pertencem a D, preservada a recusa da segunda ata. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`, `app/docs/CORTES.md:3554`
- **29 correto.** A ata incompleta se abstém diante da saída gravada às 04:00. O par 23:00–04:00 fecha 300 minutos em D. `app/ponto/turnos.py:1805-1811`, `app/ponto/tests/test_o280_bateria_da_lei.py:6523`

**8. Tetos e lista**

- Pelo patch fornecido, entram **59 linhas de produto e 40 de teste** (39 da bateria + 1 da allowlist). Dentro do teto. `x_1_volta.patch:1`, `x_4_aval_da_volta.txt:1` [nao verificado]
- Lista 1 — B6: registro literal do corte no pouso, conforme instrução recebida. `app/docs/CORTES.md:3553`, `app/docs/MAPA-JUIZES.md:45`
- Lista 2 — Ampliar a verificação das pontas exatas nos demais casos da bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:6581-6587`

PERGUNTAS DE LEI: 0

## 30/12 08:22 · sessao 84a23d2a6569 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 3 | reduzir | entram 0 de produto e 0 de teste (saldo) | proximo: separar 3f | onde: app/chamados/services/painel.py:238

**DECIDIDO PELA LEI — PRINCÍPIO e ENTRADA-DE-OBRA (5): reduzir | contestável.** Repetem-se a ausência de fala humana e o Pronto incompleto. `CLAUDE.md:166-171,222-233,277-281`.

### 1. Abertura pela equipe — SEGURA

O POST `para=colaborador` recebe a descrição digitada e passa `request.user` como autor. A abertura grava descrição, `aberto_por_user_id` e `pendente_glpi=False`. É escrita humana abrangida por 3c. `app/chamados/views.py:117,157-161,191-192`, `app/chamados/services/abertura.py:182-195`.

A consulta atual exclui justamente essa autoria. `app/chamados/services/painel.py:504-506`.

**Conserto que cabe no teto.** Em `painel.py:505-506`, saem as duas linhas atuais e entram:

```python
        ).filter(Q(contexto_json__aberto_por_user_id__isnull=True) | Q(contexto_json__aberto_por_user_id__gt=0)).exclude(descricao='').order_by('colaborador_id', '-criado_em', '-pk').distinct('colaborador_id')
        .values('criado_em', 'pk', conteudo=F('descricao'), autor_tipo=Case(When(contexto_json__aberto_por_user_id__isnull=True, then=Value('colaborador')), default=Value('dp_rh')), cid=F('colaborador_id'), fonte=Value(0)))
```

O R6 usa autor nulo para representar abertura da equipe. Trocar `None` por `self.gestor.pk` nessa abertura, na linha 156, e trocar o `None` esperado na posição de b por `('Aberto pela equipe', 'dp_rh')`, na linha 165. Saem duas linhas, entram duas. `app/chamados/tests/test_central_rapida.py:156,165`.

Saldo físico zero. Execução da consulta, RED e numstat dos testes [nao verificado]. Na redução para 3f, esse conserto fica na LISTA. [nao verificado]

### 2. Abertura pelo colaborador no site — SEGURA

A descrição digitada nasce em `ChamadoColaborador.descricao`. O modal a exibe como mensagem, com autor e hora. A pílula consulta exclusivamente followups. `app/chamados/services/abertura.py:47-66`, `app/templates/chamados/partials/modal_fio.html:500-509`, `app/chamados/services/painel.py:238-242`.

**Censo da prova de leitura existente:**

| Campo ou trilha | O que efetivamente prova |
|---|---|
| `lido_dp_em` | Leitura do followup existente. `app/chamados/models.py:1902`, `app/chamados/services/nota.py:131-138` |
| Modal aberto | Carimba somente followups. `app/chamados/views.py:1038-1040` |
| Resolver | Recibo dos IDs dos followups exibidos. `app/chamados/views_resolver.py:608-615` |
| Atribuição | Ato de assumir ou liberar responsabilidade. `app/chamados/views.py:1188-1199` |
| Resposta da equipe | Envio de resposta. `app/chamados/services/acoes_chamado.py:349-359` |
| Situação | Transição de estado. `app/chamados/models.py:330-333` |
| `fio_aberto` | Abertura pelo próprio colaborador. `app/chamados/views.py:626-652` |
| Log de acesso | Registro de requisição, com retenção prevista de sete dias. `app/gunicorn.conf.py:48-56` |

**Não existe carimbo persistente da leitura da descrição demonstrado pelas portas examinadas.** Um chamado web sem followup pode passar pelo modal e conservar exatamente o mesmo estado de leitura. `app/chamados/views.py:1040`, `app/chamados/services/nota.py:131-138`.

Eventuais acessos históricos da equipe no log [nao verificado]. Não há consulta existente capaz de distinguir integralmente as descrições lidas das não lidas.

O aval 3c/3d exige a marca de leitura dessa fala. O número menor que 274 decorre das exclusões autorizadas pelo próprio aval, conforme o recorte implementado em `app/chamados/services/painel.py:239-240`.

**Decisão — LISTA.** É necessária uma marca no contexto da abertura, pela porta canônica `renovar_contexto`, consumida pela mesma consulta que alimenta pílula, recorte e ponto. `app/chamados/services/contexto.py:82-104`, `app/chamados/services/painel.py:242,350,518`. Tratamento histórico correto e encaixe integral no teto [nao verificado].

A sonda citada em x_3 informa 137 pessoas afetadas e 38 sem outra fala viva. Quantas tiveram a descrição efetivamente lida [nao verificado].

### 3. Ensaio descartável — SEGURA pelo Pronto

As três correções de x_1 são necessárias, mas insuficientes. No x_6 fornecido:

- A seta precisa comparar `dois['msg']` com o valor esperado independente.
- O ensaio da abertura web deve consultar `verbo='mensagens'` e exigir `True` para `nao_lido`.
- A fotografia precisa produzir e conferir `alvo_visivel` na captura efetiva. A asserção isolada carece desse produtor.

As seis fotos efetivas, seus conteúdos e os tempos comparáveis anteriores [nao verificado]. O PRINCÍPIO segura entrega obrigatória sem Pronto cumprido. `CLAUDE.md:166-171`.

**Decisão — LISTA para a fatia completa.** Correções no ensaio descartável consomem zero linhas do teste que sobe. Para 3f, aproveitar a conferência browser de abertura explícita e ausência de abertura automática. `app/chamados/tests/test_smoke_central_limpa.py:111-134,161`.

### 4. Números e leitores

- A correção de autoria muda a última mensagem exibida. A leitura da abertura web muda Mensagens, seu recorte e o ponto da linha, todos derivados de `pessoas_nao_lidas`. `app/chamados/services/painel.py:238-242,349-350,518-519`.
- O JSON do placar e a lavra também recebem Mensagens. `app/chamados/views.py:1003-1023`, `app/core/management/commands/lavrar_badge_navbar.py:40-42,93-94`.
- O balão administrativo continua derivado de Validar + Decidir. A Inteligência lê `na_fila`. O aplicativo do titular lê mensagens DP/RH em followups. `app/chamados/services/verbos.py:20-26`, `app/inteligencia/views.py:119-121`, `app/chamados/services/pergunta_no_app.py:134-149`.
- A retirada da abertura automática preserva mensagens ainda não lidas, evitando o carimbo involuntário. `app/chamados/views.py:1038-1040`.

### 5. Menor pouso independente [nao verificado]

| Recorte | O que Ronald perde |
|---|---|
| Sem Última mensagem | Texto, autoria, hora, negrito e ponto. Mensagens continua com o bloqueio 2. `app/chamados/services/painel.py:238-242,519` |
| Sem pílula Mensagens | Contagem e seleção dos colaboradores por ler. O negrito da abertura web continua incorreto. `app/chamados/services/painel.py:518` |
| **Somente 3f** | Adia 3a–3e e 3g. Entrega a proteção contra leitura involuntária. `app/templates/chamados/painel_gestao.html:437-453` |

**Escolho 3f.** Retirar o fallback da primeira linha e preservar os destinos explícitos e a guarda `so_filtro`. Certificação isolada [nao verificado]. `app/templates/chamados/painel_gestao.html:437-453`, `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 08:21 · sessao e1173f1f73d3 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | A | seguram 2 | proximo: reduzir a peça e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:370

**1. Julgamento pelo LAÇO**

- x_2: «A página vencida pode absorver um toque verdadeiro». x_1: «O pedido de recarga é descartado». Mesma classe de regressão, com risco à integridade da batida. `app/static/pwa.js:42,431`, `app/api/views.py:554–603`.
- Impacto potencial de 55 colaboradores, 43 exclusivamente pelo site, conforme anexo x_4. Afetados efetivos, dias e minutos por competência [nao verificado]. `app/docs/BACKLOG.md:2835`.
- **DECIDIDO PELA LEI CLAUDE.md:166–174,231–233: REDUZIR (A) | contestavel.** As três primeiras curas são independentes da coordenação da recarga.

**2. Regressões eliminadas pelo corte**

- Desaparece o descarte deliberado da recarga durante o envio, que permitia conservar o tipo vencido após uma recusa. `app/templates/ponto/bater_ponto_v2.html:370–378,427`.
- Desaparece a recarga adiada até `online`, concorrente com a sincronização da fila e capaz de perder a selfie escolhida. `app/static/pwa.js:127–179,320,431`.
- B ainda descartaria eventos durante `_enviando`, conservando o primeiro bloqueio mesmo com rede. C exigiria coordenar fila, foto e atualização do tipo. `app/static/pwa.js:42,431`, `app/api/views.py:554–603`.
- Volta o comportamento anterior de recarga imediata, inclusive o risco de interromper envio ou perder selfie. `app/static/pwa.js:42,431`, `app/templates/ponto/bater_ponto_v2.html:370–374`, lados removidos do anexo x_5. Esse defeito antigo segue para a lista.

**3. Corte literal de produto**

- `app/static/pwa.js:42` restaura `if (_recarregou) return;`.
- `app/static/pwa.js:431` restaura `window.addEventListener('pageshow', function(e){ if(e.persisted){ location.reload(); } });`.
- São as únicas duas alterações desse arquivo no anexo x_5. Identidade byte a byte com produção [nao verificado].
- `app/templates/ponto/bater_ponto_v2.html:147` apaga `window.batidaEmCurso = () => _enviando;`.
- Na linha 370 apaga integralmente `function recarregarComRede(){if(_enviando)return; if(navigator.onLine)location.reload(); else window.addEventListener('online',recarregarComRede,{once:true});}`.
- Na linha 371 restaura `window.addEventListener('pageshow',function(e){if(e.persisted)location.reload();});`.
- Na linha 373 restaura `if(document.visibilityState==='visible'){if(Date.now()-_vistoEm>300000)location.reload();}`.

**4. Corte literal dos testes** — `app/ponto/tests/test_camera_alternativa_previa.py`

- DIRETA: apagar `function volta(){...}` (171–174), `volta(); await new Promise(function (r) { setTimeout(r, 150); });` (187) e o adiantamento de relógio (182).
- Trocar `R.em_curso = [hero.disabled, window.batidaEmCurso()]; soltar();` por `R.em_curso = hero.disabled; soltar();` (188).
- Trocar `R.avisos = avisos; R.livre = [hero.disabled, window.batidaEmCurso()]; guarda(); volta();` por `R.avisos = avisos; R.livre = hero.disabled; fim();` (193).
- Retirar `sessionStorage`, `cargas`, `guarda()` e a condição de segunda carga. Iniciar `R = {envios:[]}` e esperar `'em_curso': True, 'livre': False`, conservando os dois POSTs e avisos (151–152,168,180,293–294).
- VOLTA: apagar a sequência de desconexão/reconexão das linhas 226–227 e concluir com `fim();`. Retirar `sessionStorage`, `cargas`, `guarda()`, `sem_rede` e `so_pwa`. Conservar os dois POSTs com a selfie e o relógio adiantado para vencer o GPS (204–224,296–303).
- Renomear o segundo teste para `test_o_toque_leva_a_selfie_escolhida_e_descarta_o_gps_vencido`. Retirar `FALSO` e usar `renderiza(html, ...)` nos dois testes (233,290,302). O renderizador já desativa o SW real. `app/core/tests/test_smoke_chromium.py:62,128–129`.
- Retirar as menções à recarga das docstrings e os mutantes exclusivos dessa parte, B3–B6 e B14–B15 conforme os laudos. Âncoras individuais dos mutantes [nao verificado].

**5. Independência e L-111**

- **(1) Sem selfie:** o POST segue com foto opcional, a API marca `foto_ausente` e encaminha à disputa de supervisão. `app/templates/ponto/bater_ponto_v2.html:384–393`, `app/api/views.py:462–478,768–779`, `app/chamados/services/disputa_emissao.py:622–647`.
- **(2) Câmera e GPS:** permanecem os limites de 3 s, 1,5 s, 10 s e 12 s. A selfie escolhida conserva prioridade pelo encerramento do vídeo e pelo retorno de `_fotoBlob`. A posição vencida é limpa quando a renovação falha. `app/templates/ponto/bater_ponto_v2.html:267,299–344`.
- **(3) Botão:** permanece a guarda interna `_enviando`, com liberação no `finally` e reabilitação nos erros concluídos. Promessas que nunca resolvem continuam no saldo. `app/templates/ponto/bater_ponto_v2.html:378–427`.
- Botão e foto independem de `window.batidaEmCurso`. Retirados seus consumidores e `recarregarComRede`, nenhum auxiliar de produção desse corte fica órfão. Retirar também o dispensável `return true;` de `garantirRequisitos` (345). `app/docs/LEIS.md:139`.
- Os dois bloqueios perdem seu caminho introduzido pela peça reduzida. Prova do recorte, suíte integral, leitura final e igualdade com o ar [nao verificado]. `CLAUDE.md:175–177`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 08:19 · sessao 4a90c16b011f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | proximo: fechar a trava da mudança de empresa e conferir o teto do servidor | onde: app/colaboradores/services/colaborador.py:126

## (1) LEITORES

O desenho reduzido de x_4 procede, com quatro pontos adicionais de atenção: crédito das perguntas, resgate por ciclo, projeção da Resolver e concorrência com mudança de empresa. `app/chamados/services/raiox.py:160`, `app/chamados/services/arquivo.py:191`, `app/chamados/services/lista_resolver_lavrada.py:367`, `app/colaboradores/services/colaborador.py:126`.

### Censo das fontes que precisam conhecer o arquivo mensal

| Leitor | Ponto de entrada da guarda |
|---|---|
| Nascimento por `abrir` | Instância nascente, antes da inserção. `app/chamados/models.py:1060` |
| Nascimento por `criar` | Mesma guarda sobre a instância nascente. `app/chamados/models.py:1177` |
| Renascimento | Herda a guarda de `reabrir`. `app/chamados/models.py:1121` |
| Reabertura | `recusa_da_reabertura`, inclusive para consultas prévias. `app/chamados/models.py:1419` |
| Nascimento de pergunta | `_nascer`, depois de determinar o dia do turno. `app/chamados/models.py:3555` |
| Pergunta viva avulsa | C20, consultado pelo C6. `app/chamados/juizes.py:1119`, `:1632` |
| Pergunta viva em lote | `tranca_da_consulta` precisa transportar a identidade da pergunta. `app/chamados/juizes.py:1335`, `:1356` |
| C6 com carga | `CargaDaVida.trancada` hoje conhece somente o par colaborador/dia. Precisa distinguir resgate individual. `app/chamados/services/carga_pergunta_viva.py:145` |
| Resposta sem veredito | Herda C20. `app/chamados/models.py:2145` |
| Resposta simultânea | Web e API já reconsultam C6 sob trava. `app/chamados/services/disputa_emissao.py:1733` |
| Tarefa do dia | Precisa receber o silêncio mensal sem perder a exceção individual. `app/chamados/services/tarefa_do_dia.py:239`, `:551` |
| Crédito para Validar/Cobrar/Decidir | Precisa excluir perguntas arquivadas de chamados mistos. `app/chamados/services/raiox.py:72`, `:160` |
| Lista do colaborador | Precisa reconhecer a via de arquivo mensal para mandar o chamado ao histórico. `app/chamados/services/janela_colab.py:77`, `:135` |
| Gaveta Arquivados | Acrescentar a via mensal e a possibilidade de devolução. `app/chamados/views_arquivar.py:184`, `:203` |
| Projeção lavrada da Resolver | Publicar aviso pelo alcance da competência após cada ato mensal. `app/chamados/services/lista_resolver_lavrada.py:367` |

**Achado nas pílulas:** `creditos_perguntas` normalmente lê `q_vivas`, que deliberadamente contém mais perguntas que o C6. Um chamado preservado por pergunta de mês novo pode continuar recebendo crédito de uma resposta do mês arquivado. A correção pertence a essa fonte comum. `app/chamados/models.py:4261`, `app/chamados/services/raiox.py:160`.

### Leitores de x_3 que herdam a correção

- Central, lista detalhada, mensagens e contagens de trabalho. A fonte exclui chamados encerrados pelo estado. `app/chamados/services/painel.py:135`, `:158`, `:235`
- Alertas do colaborador, aplicativo e validação em lote. Consultam C6. `app/chamados/services/pergunta_no_app.py:49`, `app/chamados/services/aviso_pendencia.py:7`, `app/chamados/juizes.py:1998`
- Conversa, cobrança e perguntas do caso da Resolver. Consultam a vitalidade existente. `app/chamados/services/fio.py:465`, `app/chamados/services/cobranca.py:243`, `app/chamados/services/resolver_caso.py:57`
- Gestão de campo, painel operacional, emergências, ficha, mensageria e SLA. Consultam `qs_vivos` ou `qs_na_fila`. `app/core/views_gestao_campo.py:175`, `app/core/services/painel_op.py:110`, `app/core/views.py:212`, `app/colaboradores/services/ficha.py:154`, `app/api/views_mensageria.py:406`, `app/chamados/services/sla.py:62`
- Barra superior e placar lavrado. A próxima lavra herda a partição correta. A atualização imediata precisa passar pelo escritor existente. `app/core/management/commands/lavrar_badge_navbar.py:63`, `:92`
- Calendário e portas financeiras que consultam `acervo=True` precisam conservar a resposta da tranca financeira. `app/colaboradores/services/calendario.py:233`, `app/ponto/services/veredito_celula.py:283`

O fechamento integral dos chamadores indiretos e aliases permanece [nao verificado].

## (2) ESCRITORES

**Tabela proposta:** `CompetenciaArquivada`.

- `empresa` FK, `mes`, `ano`, `arquivado_em` anulável. Unicidade `(empresa, mes, ano)`. Linha ativa quando `arquivado_em` estiver preenchido. Migration vazia quanto aos registros. Desenho proposto a partir de `app/ponto/services/fechamento.py:1785`.
- A autoria e os ciclos anteriores ficam em `LogAuditoria`. Devolver limpa o instante vigente e conserva a linha. `app/core/observ.py:94`, `app/core/models.py:349`
- Escritor único proposto: `operar_arquivo(empresa_id, mes, ano, *, acao, autor, aplicar=False)`, em `competencia_trancada.py`, reutilizando o seletor existente. `app/chamados/services/competencia_trancada.py:66`, `:188`
- `aplicar=False` entrega a prévia, IDs dos chamados, pessoas distintas e pessoas com mensagem não lida. A confirmação repete a seleção sob trava. `app/chamados/services/competencia_trancada.py:101`, `app/chamados/services/painel.py:238`
- Via própria `VIA_COMPETENCIA_ARQUIVO = 'competencia_arquivo'`, registrada em `VIAS_ENCERRAMENTO`. Cabe no campo de 20 caracteres. `app/chamados/catalogo/motor.py:92`, `app/chamados/models.py:68`
- Porta proposta `encerrar_por_competencia_arquivo(self)`, compartilhando o corpo do encerramento da tranca e `_gravar_estado`. `app/chamados/models.py:1848`, `:233`
- Reutilizar a seleção pelo C14, exceções cadastrais, `cartorio.calado`, `transicionar_com_pauta`, nota, trilha e fechamento da disputa sob conferência. `app/chamados/services/competencia_trancada.py:105`, `:112`, `:204`, `:221`
- A disputa precisa reconhecer o motivo mensal na sua porta existente e conferir a autorização correspondente. `app/chamados/models.py:2030`, `:2206`, `:2258`
- A vassoura S128 precisa reconhecer a nova via nos seus dois pontos de exclusão para evitar carimbo de resolução sobre perguntas arquivadas. `app/chamados/services/disputa_emissao.py:2231`, `:2314`
- Trilha obrigatória com `evento(..., estrito=True)`, na transação do ato. O padrão atual de `evento` admite falha da trilha. `app/core/observ.py:94`, `:108`

### Ordem das travas

Proposta para a operação mensal:

1. Serializar a empresa e o estado mensal, inclusive na primeira criação da linha.
2. Travar todos os colaboradores do alcance por PK crescente.
3. Reler cadastro, empresa, competência e seleção.
4. Travar disputas, chamados e perguntas pela porta única, respeitando essa ordem.
5. Gravar estado, encerramentos e trilha, confirmando tudo junto.

Fundamento da ordem Empresa → Colaborador → Disputa → Chamado → Pergunta: `app/folha/export.py:655`, `app/chamados/models.py:3259`, `:3308`.

O conflito com nascimento, resposta e reabertura de colaboradores já selecionados fica coberto pela trava do colaborador. `app/chamados/models.py:997`, `:1560`, `:3521`, `app/chamados/services/disputa_emissao.py:1698`.

**Limite concreto:** há transferência que escreve a empresa do colaborador, e a porta genérica de gravação só exige a trava própria em determinados casos. A serialização completa da entrada e saída do universo mensal ainda precisa ser demonstrada. `app/colaboradores/views.py:1690`, `app/colaboradores/services/colaborador.py:126`.

## (3) A GUARDA ÚNICA

Ampliar C20 com uma leitura mensal em lote que receba `(colaborador, dia_do_turno, chamado)` e permita consulta apenas do dia. O resultado distingue arquivo vigente, toque posterior e resgate individual. `app/chamados/juizes.py:1153`, `:1405`.

- Chamados consultam C14, respeitando cadastro, rescisão e fato mais recente. Para nascente sem PK, C14 precisa evitar consultar perguntas de disputas sem chamado. `app/chamados/catalogo/modulos.py:290`, `app/chamados/juizes.py:2670`, `:2678`
- `abrir`, `criar` e `recusa_da_reabertura` perguntam essa mesma autoridade. Renascimento chega pela última. `app/chamados/models.py:1060`, `:1177`, `:1121`, `:1419`
- `_nascer` pergunta depois de `_dia_fato`, antes de criar ou costurar. Conversa sem dia de turno permanece fora do arquivo mensal. `app/chamados/models.py:3555`, `:3573`
- A guarda de emissão mensal é adicional ao horizonte aprovado. A correção de outubro já existe e protege a emissão automática abaixo de setembro de 2026. `app/chamados/reconciliador.py:1025`, `:1056`, `app/ponto/services/cartorio.py:328`
- Cobrar este dia já grava o toque antes de provocar emissão. Reaproveitar esse fato e exigir que seja posterior ao arquivamento vigente. `app/chamados/services/cobrar_dia.py:31`, `:40`

O aval para limpar os 166 pelo comando existente consta de x_1. O resultado da limpeza permanece [nao verificado].

## (4) DEVOLUÇÕES

| Ato | Efeito proposto |
|---|---|
| Devolver mês | Retirar o silêncio mensal e reabrir pelos gates existentes o que ainda estiver devido. `app/chamados/services/competencia_trancada.py:264`, `app/chamados/models.py:1468` |
| Devolver chamado | Trilha específica por PK e pelo ciclo mensal vigente. Liberar somente as perguntas cujo chamado de destino efetivo seja esse. `app/chamados/services/fio.py:98`, `app/chamados/views_arquivar.py:80` |
| Mexer num dia | Reconhecer toque humano posterior para aquele colaborador e dia. `app/chamados/juizes.py:1443`, `app/chamados/services/cobrar_dia.py:31` |

**Resgate:** o `resgatado_em` existente conserva o primeiro carimbo. O novo ciclo precisa consultar a trilha específica do último resgate mensal. O desarquivamento atual, se reaproveitado literalmente, libera todo o dia. `app/chamados/services/arquivo.py:191`, `app/chamados/juizes.py:1528`.

**Dois silêncios coexistentes:** a reabertura financeira e a devolução mensal precisam compartilhar a seleção de retorno quando ambos os silêncios cessarem. Caso contrário, o chamado pode ficar preso pela via que perdeu sua autoridade primeiro. `app/chamados/services/competencia_trancada.py:281`, `app/ponto/services/fechamento.py:1817`.

A disputa fechada pelo arquivo precisa voltar pela porta existente quando recuperar pergunta viva. A ressuscitação atual só reabre disputa quando efetivamente descarimba perguntas. `app/chamados/models.py:1799`, `:2693`.

## (5) MATRIZ PARA O TESTE VERMELHO [nao verificado]

Resultados esperados de construção [nao verificado].

| Cadastro | Ato | Resposta esperada |
|---|---|---|
| Corte 21, 30/12/26 | Arquivar 01/27 | 0 atos (a). `app/ponto/janelas.py:72` |
| Mesmo cadastro | Arquivar 12/26 | 0 atos (a). `app/ponto/janelas.py:78` |
| Corte 21, 01/01/27 | Arquivar 11/26 | 1 arquivo (a). `app/ponto/janelas.py:36` |
| Em 15/12, cortes 10 e 21 | Arquivar 11/26 | 1 aceita, 1 recusa (a). `app/ponto/janelas.py:48` |
| 3 chamados, 2 pessoas, 1 não lida | Prévia | 3, 2, 1 (c). `app/chamados/services/painel.py:238` |
| Cadastro, rescisão, misto e antigo | Arquivar | 3 ficam, 1 sai (d). `app/chamados/services/competencia_trancada.py:105` |
| Mês já arquivado | Arquivar novamente | 0 novas ações e trilhas efetivas (f). `app/chamados/services/competencia_trancada.py:188` |
| 2 usuários simultâneos | Arquivar | 1 ciclo, 1 trilha (f). `app/chamados/models.py:3259` |
| 1 pergunta pendente | Resposta simultânea | 1 resposta preservada ou 1 recusa; 0 respostas perdidas (f). `app/chamados/services/disputa_emissao.py:1733` |
| Mês arquivado | `abrir`, `criar`, renascer, `_nascer` | 0 novas emissões (d). `app/chamados/models.py:1060`, `:3496` |
| 2 chamados no mesmo dia | Devolver 1 | 1 volta, 1 calado (d). `app/chamados/juizes.py:1528` |
| Mês ativo, dois dias vizinhos | Tocar 1 dia | 1 dia liberado, 1 calado (d). `app/chamados/juizes.py:1405` |
| Arquivado, devolvido, arquivado | Repetir ciclo | 3 trilhas, resgate anterior vencido (f). `app/core/observ.py:94` |
| Mês aprovado | Arquivar e devolver | 0 alterações financeiras (b,e). `app/ponto/services/cartorio.py:122` |
| Mês trancado e arquivado | Devolver arquivo | 0 liberações pela tranca vigente (e). `app/ponto/services/fechamento.py:1849` |
| Mês trancado e arquivado | Reabrir financeiramente, depois devolver arquivo | 0 liberações antes da devolução, 1 retorno elegível depois (e). `app/ponto/services/fechamento.py:1827` |

## (6) MIGRATION

**0065**, dependente de `0064_origem_mensagem_dp`. Apenas criação da tabela, unicidade e acréscimo da escolha de motivo de fechamento da disputa. Sem migração de dados. `app/chamados/migrations/0064_origem_mensagem_dp.py:5`, `app/chamados/models.py:2053`.

## (7) CONTRATOS QUE ENUMERAM

| Selo | Cadastro ou exigência |
|---|---|
| `app/core/tests/test_censo_escritas.py:312`, `:353` | Modelo em `core/portas.py:73`, escritor em `:256`. O teste confere a validade dos registrados. |
| `app/core/tests/test_selo_mapa_contrato.py:41` | Inscrição da nova porta com `@bolha`, `@entra`, `@sai`, `@invariante`. Formato em `app/core/mapa/contrato.py:15`. |
| `bin/tests/test_mapa_juizes.sh:53` | Autoridade registrada precisa constar do mapa. C20 em `app/core/juizes.py:315`, `app/docs/MAPA-JUIZES.md:113`. |
| `app/chamados/tests/test_contract_juiz_chamado.py:43` | Impede segundo juiz respondendo pela mesma pergunta. |
| `app/chamados/tests/test_contract_status_nucleo.py:49` | Nova via em `app/chamados/catalogo/motor.py:93`. |
| `app/chamados/tests/test_selo_status_so_pelas_portas.py:340` | Escrita permanece dentro das portas existentes e do núcleo. |
| `app/chamados/tests/test_o261_veto_na_porta.py:300` | Eventual novo chamador de `reabrir(humano=True)` precisa entrar em `REABRE_HUMANO`, linha 60. |
| `app/core/tests/test_contract_import_local_resolve.py:59` | Todo símbolo importado localmente precisa existir. |
| `bin/tests/test_atomicidade_da_porta.sh:28` | `select_for_update` dentro de `atomic`. |
| `app/chamados/tests/test_e1_v7_catracas.py:387` | Trava das quatro entidades exclusivamente em `trava_na_ordem`. |
| `app/chamados/tests/test_f4_catalogo.py:33` | Se nascer módulo de origem, deve constar de `catalogo/modulos.py`. O desenho reaproveita os módulos atuais. |
| `bin/tests/test_inventario_pessoal_no_commit.sh:46` | Campos pessoais precisam constar de `bin/sombra_regras_pessoais.py:192`. Os quatro campos propostos não casam com o padrão atual. |
| `app/chamados/tests/test_e2_tarefa_do_dia.py:1333` | A tarefa consulta o juiz, sem leitura direta do estado mensal. |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:71` | Atualizar o caso que prende a exclusão da vassoura S128. |

## (8) ARQUIVOS E TETO

Distribuição proposta do orçamento de produto, ainda [nao verificado].

| Arquivo | Linhas |
|---|---:|
| `app/chamados/models.py:1848` | 50 |
| `app/chamados/juizes.py:1153` | 50 |
| `app/chamados/services/competencia_trancada.py:66` | 65 |
| `app/chamados/services/carga_pergunta_viva.py:145` | 8 |
| `app/chamados/services/tarefa_do_dia.py:551` | 14 |
| `app/chamados/services/raiox.py:160` | 8 |
| `app/chamados/services/disputa_emissao.py:2314` | 4 |
| `app/chamados/views_arquivar.py:80` | 10 |
| `app/chamados/services/janela_colab.py:77` | 3 |
| `app/core/portas.py:256` | 2 |
| `app/core/juizes.py:164` | 1 |
| `app/docs/MAPA-JUIZES.md:113` | 1 |
| `app/chamados/migrations/0065_competencia_arquivada.py` | 23 |
| `app/colaboradores/services/colaborador.py:126` | 19 |
| `app/ponto/services/cluster_espurio.py:144` | 2 |
| **Total** | **260** |

Orçamento de testes proposto [nao verificado]. [nao verificado]

| Arquivo | Linhas |
|---|---:|
| `app/chamados/tests/test_arquivo_competencia.py` | 180 |
| `app/chamados/tests/test_arquivo_competencia_corrida.py` | 70 |
| `app/chamados/tests/test_o261_veto_na_porta.py:60` | 4 |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:71` | 6 |
| `app/chamados/tests/test_c7_red_minimos.py:330` | 10 |
| `app/chamados/tests/test_e2_tarefa_do_dia.py:1333` | 20 |
| `app/chamados/tests/test_porta_arquivo_silencio.py:1` | 10 |
| `app/core/tests/test_censo_escritas.py:353` | 10 |
| `app/chamados/tests/test_porta_chamado_e3.py:175` | 10 |
| **Total** | **320** |

Se faltar espaço, cortar primeiro a cura geral da tranca, a reforma da Pauta e as alterações repetidas nos consumidores. Deixar a apresentação da busca para a segunda parte. `app/chamados/reconciliador.py:1056`, `app/chamados/services/competencia_trancada.py:241`, `app/chamados/views_arquivar.py:173`.

A conta é uma alocação de teto. O código disponível ainda não demonstra que a serialização completa do universo cabe nas 19 linhas reservadas. [nao verificado]

## (9) JUIZ NOVO

**Nenhum.** Ampliar C20 para o silêncio do atendimento, utilizando C14 para a competência do chamado e C6 para a vitalidade. A autoridade financeira continua em K4/K7. `app/core/juizes.py:301`, `:309`, `:315`, `:342`, `:354`.

As duas questões de alcance foram resolvidas em x_4. Resta fechar o desenho técnico de concorrência dentro do teto.

PERGUNTAS DE LEI: 0

## 30/12 08:16 · sessao c204479850b6 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 7 | proximo: corrigir a coordenação da recarga e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:370

## 1. Segunda leitura

- **B1 — CURADO.** A câmera tardia encerra suas trilhas quando já existe selfie. O `change` também esconde o vídeo e restaura a prévia. `app/templates/ponto/bater_ponto_v2.html:266–269,299–311`
- **B2 — FALTA.** A reconexão recupera a página ociosa, mas continua descartando pedidos de recarga durante o envio. `app/templates/ponto/bater_ponto_v2.html:370,427`, `app/static/pwa.js:42,431`
- **B3 — DIFERE: concordo com a LISTA.** A ativação forçada é comportamento anterior à peça. O PRINCÍPIO permite levar achados fora do marco ao saldo. `app/static/sw.js:14,23`, `CLAUDE.md:166–174`. Pouso fora da troca de turno [nao verificado].
- **B4 — CURADO.** Fracassadas as duas tentativas de renovação, coordenadas, precisão e instante são limpos. `app/templates/ponto/bater_ponto_v2.html:339–344,384–391`

## 2. Bloqueios e consertos

**1 — B2 permanece. Mesma classe sim.** Página vencida, toque iniciado sem rede, conexão recuperada durante a pergunta ou captura. O pedido de recarga é descartado. Após recusa ou erro, o botão volta com o tipo antigo. Outro toque verdadeiro pode cair no dedup anterior à autoridade do tipo. `app/templates/ponto/bater_ponto_v2.html:370–402,427`, `app/api/views.py:554–603`

Conserto literal proposto em `app/templates/ponto/bater_ponto_v2.html:370,427`, integrado ao segundo bloqueio:

```javascript
var _recargaPendente=false;
function pedirRecarga(){_recargaPendente=true; tentarRecarga();}
function tentarRecarga(){
  if(!_recargaPendente || _enviando || !navigator.onLine ||
     window.filaEmCurso?.() || _fotoBlob) return;
  _recargaPendente=false; location.reload();
}
```

Encaminhar as três portas a `pedirRecarga()` e consumir a pendência no `finally`. O toque iniciado com tipo vencido também precisa de prova de atualização do estado antes do POST, preservando a selfie. Cura completa [nao verificado].

**2 — FALTA: recarga concorrente com a fila e perda de selfie.** O evento `online` inicia a sincronização e permite recarga imediatamente. `_enviando` protege somente `v2Confirmar`. A selfie escolhida está em memória e o sincronizador possui POST e remoção do IndexedDB assíncronos. A nova recarga pode descartar a foto ou interromper a sincronização. `app/static/pwa.js:127–179,320,431`, `app/templates/ponto/bater_ponto_v2.html:146–147,301`

Conserto literal proposto em `app/static/pwa.js:127,320,431`:

```javascript
let _sync=null;
window.filaEmCurso=()=>!!_sync;
function sincronizarBatidas(){
  return _sync ||= sincronizarPendentes().finally(()=>{
    _sync=null; window.tentarRecargaBatida?.();
  });
}
```

Renomear o corpo existente para `sincronizarPendentes`, expor `tentarRecargaBatida` e centralizar a retomada após sincronização. A pendência com selfie exige atualização do estado preservando a foto. Cura completa [nao verificado].

Nas demais telas, conservar o `pageshow` anterior. O novo adiamento global pode recarregar depois de o usuário retomar o preenchimento de um formulário. `app/static/pwa.js:431`, `app/templates/base.html:20`, `app/templates/ponto/bater_ponto.html:237`

**Laço de recarga:** não identificado. Os ouvintes de reconexão são `once:true`, `pageshow` exige `persisted` e `_vistoEm` é reinicializado. Navegador físico [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:369–374`, `app/static/pwa.js:431`

## 3. Câmera e GPS

- **CURADO quanto ao cancelamento do seletor.** Sem arquivo, o `change` retorna antes de desligar a câmera. Após escolher uma selfie, é possível refazê-la pelo quadro. Cancelar a substituição conserva a foto anterior. `app/templates/ponto/bater_ponto_v2.html:264,299–305`
- **DIFERE quanto à supervisão.** O servidor aceita GPS vazio, converte-o em `None` e, havendo posto, cria alerta `sem_gps` e chamado para supervisão. `app/api/views.py:461,679–686,791–796`, `app/ponto/registro_batida.py:9–21,186`, `app/ponto/services/geofence.py:269–280,344–380`
- O painel de alertas do supervisor filtra `ponto_fora`. A exibição efetiva do chamado `gps_ausente` está [nao verificado]. `app/core/views.py:422–427`

## 4. Prova x_6 e L-111

- **CURADO no dado fornecido:** os 15 mutantes ficaram vermelhos com `certo=sim` na última execução de cada um. B13 sobreviveu inicialmente e caiu na repetição. `x_6_prova.txt:5–19,23–27`
- B1–B10 correspondem aos controles de POST, botão, recargas, prazo, GPS, trilha tardia e toque. B11–B15 correspondem ao vídeo, trilha, posição vencida e recargas na reconexão. O motivo individual observado em cada falha está [nao verificado]. `app/ponto/tests/test_camera_alternativa_previa.py:159–194,218–227,292–303`
- **FALTA na cobertura:** a sonda redispara `volta()` após o envio. A outra sonda reconecta somente depois dos dois POSTs concluídos. Nenhuma demonstra reconexão concorrente com a fila ou selfie ainda sem envio. `app/ponto/tests/test_camera_alternativa_previa.py:187–194,224–227`
- **L-111 — CURADO quanto às funções órfãs.** `estadoPermissao` saiu. Os auxiliares restantes têm chamadores. Sobrou `return true` dispensável em `garantirRequisitos`, pois seu retorno deixou de ser consultado. `app/templates/ponto/bater_ponto_v2.html:333–345,384`, `app/docs/LEIS.md:139`

**LISTA (7):** B3 e os seis saldos anteriores de x_2, incluindo os defeitos preexistentes da fila. `x_2_leitura_1.md`, `app/static/pwa.js:107–179`. Suíte integral antes do pouso [nao verificado]. `CLAUDE.md:175–177`

PERGUNTAS DE LEI: 0

## 30/12 08:16 · sessao 9a2fa4913eae · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 11 | proximo: separar 3f | onde: app/chamados/services/painel.py:504

**1. Os três pontos de x_2**

- **CURADO — B1, atomicidade.** A abertura web voltou a ter uma única escrita da fala, na descrição. A segunda gravação saiu inteira. `app/chamados/views.py:223-240`, `app/chamados/services/abertura.py:47-66`.
- **CURADO — B2, falsa cobrança.** Essa porta deixou de transformar a descrição livre em nota pesquisável pelos leitores de cobrança. `app/chamados/views.py:240`.
- **FALTA — B3, Pronto.** A composição das páginas foi apertada, mas permanece o problema descrito no item 5. `CLAUDE.md:167-171`.
- **CURADO — L-111 da escrita retirada.** A nota de abertura continua na porta independente do aplicativo. `app/api/views.py:2149`.

**2. União das últimas falas**

- **CURADO — ordem.** Cada ramo escolhe um registro por pessoa, por data decrescente e maior PK. A união ordena crescentemente e o dicionário conserva o último. No empate entre fontes, vence o followup. `app/chamados/services/painel.py:504-513`.
- **CURADO — sistema e aplicativo.** As notas de sistema são excluídas. A abertura pelo aplicativo entra pelo followup, pois não recebe `pendente_glpi`. `app/chamados/services/painel.py:504-512`, `app/api/views.py:2134-2149`.
- **FALTA — bloqueio 1, abertura humana pela equipe.** O texto digitado pela equipe fica integralmente fora da seleção. É escrita humana abrangida por 3c e exibida na conversa. `app/chamados/views.py:117,157-158`, `app/chamados/services/abertura.py:182-195`, `app/chamados/services/painel.py:505`.

Conserto em `app/chamados/services/painel.py:505-506`, incluindo aberturas com autor humano identificado e classificando sua autoria:

```python
.filter(Q(contexto_json__aberto_por_user_id__isnull=True) | Q(contexto_json__aberto_por_user_id__gt=0))
# No values:
autor_tipo=Case(When(contexto_json__aberto_por_user_id__isnull=True,
                    then=Value('colaborador')), default=Value('dp_rh'))
```

Execução desse conserto e cobertura histórica [nao verificado].

**3. Consultas e tempo**

- **CURADO.** Uma consulta de falas para até 25 pessoas, devolvendo até 50 registros. O agrupamento anterior percorre a fila inteira. O trabalho interno da união depende também do histórico dessas pessoas e do plano SQL [nao verificado]. `app/chamados/services/painel.py:475-513`.
- x_6 informa abertura 0,195/0,297 s e Mensagens 0,098/0,149 s, dentro do teto. Medição independente [nao verificado]. O teste de consultas constantes cobre até 600 pessoas. `app/chamados/tests/test_central_rapida.py:82-102`.

**4. Decisão da sessão**

- **FALTA — bloqueio 2.** Cumpre a exibição da abertura web em 3c. Descumpre o indicador de leitura de 3c e a inclusão em Mensagens de 3d. Um chamado recém-aberto pelo site, ainda sem leitura humana, fica fora da pílula. A origem dos 274 não autoriza essa exclusão. `app/chamados/services/abertura.py:52-63`, `app/chamados/services/painel.py:238-242,518-519`, `app/templates/chamados/partials/_lista_resumo.html:60-63`.

Conserto para uma obra revista, aproveitando a porta de contexto existente:

```python
# abertura.py:63
'abertura_pendente_dp': True,
# views.py:1040, na abertura explícita da conversa
renovar_contexto(ch, abertura_pendente_dp=False)
# painel.py:242, antes de contar, sobre os chamados elegíveis
pessoas_nao_lidas.update(aberturas_pendentes.values_list('colaborador_id', flat=True))
```

A identificação das aberturas históricas efetivamente lidas permanece [nao verificado]. A implementação precisa preservar a porta `app/chamados/services/contexto.py:82-104`.

**5. x_7 — bloqueio 3, Pronto incompleto**

- **CURADO.** O ensaio fornecido compara os IDs e a ordem de todas as páginas dos quatro recortes, além das duas páginas abertas por endereço. x_7, execução independente [nao verificado].
- **FALTA.** A seta ainda aceita duas pílulas igualmente erradas. O ensaio da frase aceita expressamente a abertura web invisível em Mensagens. A captura das fotos pode terminar com a tela pretendida ausente. x_7 [nao verificado].

Consertos literais no ensaio, respectivamente:

```python
self.assertEqual(dois['msg'], ['true', str(len(sul & set(pks[:274])))] if nome == 'resumo' else ['false', '1'])
# Para a abertura web recém-criada: consultar verbo='mensagens'
self.assertTrue(grupos[self.ana.pk]['nao_lido'])
# Na sonda das fotos, conferir o painel esperado
self.assertTrue(lido['alvo_visivel'])
```

Faltam as seis fotos efetivas e as medidas de antes na mesma cena [nao verificado]. `CLAUDE.md:167-171`.

**6. Classe.** Mesma classe sim. A fala humana continua ausente de parte da entrega, repetindo B1, e o ensaio ainda aceita tela errada, repetindo B3. `app/chamados/services/painel.py:238-242,505`, `CLAUDE.md:222-226`. B2 está curado.

**7. Tetos e LISTA.** Produto: 350 linhas adicionadas no x_5 fornecido. Testes: 450 projetadas em x_3, com diff integral ausente [nao verificado]. Não existe `x_4_reducao.patch` na cópia. Permanecem os itens 1–8 e 10–12 da LISTA de x_2. Sai o item 9, pela retirada da nota web. `app/chamados/views.py:240`.

**8. Pouso independente — 3f.** Retirar a abertura automática da primeira conversa, preservando os destinos explícitos e a guarda `so_filtro`. `app/templates/chamados/painel_gestao.html:437-451`. Certificação isolada [nao verificado]. O teto encerrado determina reduzir ou encerrar. `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 08:15 · sessao 5ba797e61005 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 2 | proximo: reduzir a fatia ao que está seguro | onde: app/core/intake_operador.py:225

### 1. Fechamento dos quatro bloqueios

- **B1 — FALTA.** A condição prescrita entrou e cobre o RED com «da joana amanhã». Sem a preposição, a pessoa anterior ainda pode vencer. `app/core/intake_operador.py:225-243`.
- **B2 — CURADO.** `ia_perguntar` → `atender` → recusa por perda de visibilidade antes da mensageria e do lembrete. `app/core/views_ia.py:961`; `app/core/intake_operador.py:319-331`.
- **B3 — CURADO.** O sim compara a proposta persistida sob trava, registra o consumo e depois retira a proposta da sessão. `app/core/views_ia.py:925-934`.
- **B4 — CURADO quanto ao truncamento.** Todas as candidatas da busca entram na memória. Somente vinte são apresentadas. `app/core/intake_operador.py:185-188,255`.

### 2. Portões no sim

- **Sim.** A guarda de visibilidade antecede o despacho. Os portões próprios continuam julgando férias, correção de escala, declaração, cobrança, ausência e troca. `app/core/views_ia.py:166,685,716,808,886,1067,1096`.
- O lote é a proposta sem `colab`. Tem o portão da tela e o recorte das referências pela visibilidade corrente. `app/core/views_ia.py:156,190-195`; `app/chamados/views_cobrar.py:446`.

### 3. Teste do portão [nao verificado]

- **Morde pelo motivo certo.** A visão integral permite alcançar `_aplicar_escala`. O usuário continua sem `editar_escalas`. O teste exige `sem_permissao` e escritor sem chamada. `app/core/tests/test_ia_escala_com_sim.py:120-131`; `app/core/views_ia.py:685`.
- O anexo x_6 registra 50 testes verdes e a queda do n19 após retirar o portão. Execução independente [nao verificado]. [nao verificado]

### 4. Bloqueios remanescentes pelo item (9)

**B1 — Pessoa anterior indevida.**

Na cena do RED existente, substituir «da joana amanha» por «joana amanha», mantendo Joana invisível. Se o modelo devolver Ana com trecho «joana», `_quem` aceita a semelhança de 0,75. A guarda seguinte procura nomes visíveis ou nomes precedidos de preposição. Conserva Ana e completa a troca. `app/core/tests/test_ia_operador.py:250-279`; `app/core/intake_operador.py:138,225-243`; `app/core/views_ia.py:505,1045`.

Conserto literal, acrescentar após a guarda da linha 234, antes da escolha dos ativos:

```python
        elif set(busca.palavras_do_nome(trechos.get('colaborador'))) - PRONOMES - set(busca.palavras_do_nome(anterior.get('nome'))):
            candidatos = []
```

**B5 — Data diferente da expressamente pedida.**

«troca joao da silva pra 5x2 dia 30 do mês que vem», em 29/12/2026. Mesmo recebendo o trecho inteiro e 30/01/2027 do modelo, `_ditos` extrai somente 30. `_dia` escolhe 30/12/2026. `_lido` devolve essa data à prévia. `app/core/intake_operador.py:31-49,59-64,87-91,265`; `app/core/views_ia.py:1045-1047`.

Conserto literal em `_dias`, antes da linha 66:

```python
    if m := re.fullmatch(r'(?:dia )?(\d{1,2}) do mes que vem', t):
        mes = (hoje.replace(day=28) + dt.timedelta(days=4)).replace(day=1)
        d = mes + dt.timedelta(days=int(m[1]) - 1)
        return [d] if int(m[1]) and d.month == mes.month else []
```

**B6 — Horários invertidos aceitos como a escala pedida.**

«troca joao da silva pra 5x2 das 21:20 a 11:46 hoje». Com busca pelo ciclo, a escala da fixture das 11:46 às 21:20 passa em `_serve`, que confere a presença dos horários sem conferir sua ordem. Chega à prévia de troca. `app/core/tests/test_ia_operador.py:33`; `app/core/intake_operador.py:142-150,183-188,255`; `app/core/views_ia.py:1038-1047`.

Conserto literal em `_serve`, após a linha 143:

```python
    if len(horas) == 2 and horas != [e['entra'], e['sai']]:
        return False
```

Os três caminhos são contraprovas estáticas com respostas de ferramenta determinísticas. Ocorrência com Haiku real e impacto em produção [nao verificado].

### 5. Classe

**mesma classe sim.** B1 repete «mistura de pessoa» de x_2, pela conservação da pessoa anterior em `app/core/intake_operador.py:241-243`. B5 e B6 são falhas adicionais de conferência dos campos.

### 6. Tetos e L-111

- Pelo diff fornecido em x_5, entram **500 linhas de produto e 650 de teste**. Comparação Git direta com `e5ee05243` [nao verificado], pois a cópia não contém metadados Git.
- **Lista 2.** Contagem Git pendente e cobertura da data de início anterior ao primeiro plantão substituída por outra direção no teste. `app/core/tests/test_ia_operador.py:296`.
- Nenhum órfão identificado. A entrada antiga conserva seus chamadores pelo recuo previsto. `app/core/views_ia.py:971-976,992`; `app/docs/LEIS.md:139`.

### 7. Menor pedaço independente

Botões de confirmação e cancelamento, identidade da proposta, consumo sob trava e guardas do sim sobre o fluxo anterior. A preparação pelo operador permanece fora do pouso. `app/templates/core/_copiloto.html:151-192`; `app/core/views_ia.py:916-934,971-976`. A prova dessa composição isolada [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 08:11 · sessao ab232d560d7c · UNIFORMES · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 3 | proximo: montar os dois pousos | onde: app/colaboradores/services/uniformes.py:34

**(1) Mesma classe? SIM.**

- x_2: «Uma conta da empresa B pode receber um pedido de posto desativado da empresa A». `x_2_leitura_anterior.md:11`
- x_3: «alcance integral confundido com cobertura circunstancial». `x_3_leitura_nova.md:9`

**(2) QUANTO AFETA?** 26 contas cobrem todos os postos ativos, incluindo as cinco de supervisão. As cinco estão **dentro** da frase do aval. Zero contas medidas fora dessa condição. `x_5_alcance.txt:3-6`, `app/colaboradores/mixins.py:215-224`. Quantidade de pedidos e colaboradores afetados [nao verificado].

**(3) DECIDIDO PELA LEI CLAUDE.md:166-174 e 14-16: A | contestavel.**

- PRINCÍPIO: nenhum bug contrário à condição literal foi demonstrado pela medida fornecida. `CLAUDE.md:166-174`, `x_5_alcance.txt:3-6`
- LEI-AKITA 2: `recorte` consulta a autoridade existente, `get_postos_visiveis`. Um filtro próprio por papel acrescentaria outra regra de alcance. `app/colaboradores/services/uniformes.py:31-37`
- Mantém-se x_4 dentro do teto autorizado. `x_1_aval.txt:1`

**(4) Cria porta para alguém que não pode? NÃO**, pela condição literal fornecida. Continuam exigidos o direito de acesso, o recorte aplicável e as permissões de edição para os atos. `app/colaboradores/services/uniformes.py:22-37,74-106`

**LISTA (3)**

- Cobertura circunstancial e universo vazio, apontados em x_3. `app/colaboradores/services/uniformes.py:34`
- Consulta adicional de identificação da conta de campo. `app/colaboradores/mixins.py:340-345`
- Reversão da migration elimina as novas tabelas e trilhas. `app/colaboradores/migrations/0065_uniformes.py:22-54`

PERGUNTAS DE LEI: 0

## 30/12 08:07 · sessao 5dd8a66103e4 · UNIFORMES · verificador · origem=Code

RESUMO: achado | bloqueia 1 | lista 2 | proximo: devolver para conserto | onde: app/colaboradores/services/uniformes.py:34

**(1) Caso de x_3 — parcialmente fechado.**

- O cenário testado protege contra as duas supervisões e preserva o acesso do DP. `app/colaboradores/tests/test_uniformes.py:229-251`
- Lista, PDF e Histórico passam por `ler_pedidos`, que usa `recorte`. `app/colaboradores/views_uniformes.py:42-64`, `app/colaboradores/urls.py:8-11`
- Gaveta, última entrega, pílula, separação, entrega, recusa e pedido repetido respeitam `recorte`. `app/colaboradores/views_uniformes.py:108-113`, `app/colaboradores/services/uniformes.py:57,74-106,134-163`

**(2) BLOQUEIO 1 — alcance integral confundido com cobertura circunstancial.**

- `~Exists(...)` verifica se existe algum posto ativo fora do alcance da conta. Uma supervisão com alcance restrito pode satisfazer essa condição. `app/colaboradores/services/uniformes.py:33-36`, `app/colaboradores/mixins.py:215-234`
- Sem postos ativos, a expressão é verdadeira para qualquer conta. A supervisão por empresa ainda pode enxergar colaboradores. A supervisão por posto fica sem colaboradores visíveis. `app/colaboradores/mixins.py:252-260`
- `NOT IN` com nulo pode produzir resultado SQL desconhecido. Aqui a subconsulta seleciona a chave primária de `Posto`, obrigatoriamente não nula. `app/colaboradores/migrations/0001_initial.py:52`
- A supervisão por empresa possui permissões padrão de leitura e edição. A exceção pode admitir indevidamente uma conta de alcance restrito. `app/colaboradores/mixins.py:395-403`
- O teste novo cobre somente o cenário com outro posto ativo fora do alcance. `app/colaboradores/tests/test_uniformes.py:229-251`

**(3) Mesma empresa — preservado.** O pedido desativado continua visível quando a pessoa pertence ao recorte de colaboradores. `app/colaboradores/services/uniformes.py:35-37`, `app/colaboradores/tests/test_uniformes.py:192-204`

**(4) Regressões — nenhuma adicional identificada.** Pedidos sem posto e de posto ativo preservam o filtro. `Exists` integra a mesma consulta SQL. O teste compara uma e 500 linhas; medição antes/depois e tempo de execução [nao verificado]. `app/colaboradores/services/uniformes.py:33-37`, `app/colaboradores/tests/test_uniformes.py:253-267`

Prova fornecida: 55 testes da obra e 199 da casa verdes, três defeitos plantados detectados. `x_4_prova.txt:1-5` [nao verificado]

**LISTA (2), mantida**

- Consulta adicional de identificação da conta de campo. `app/colaboradores/services/uniformes.py:22-28`
- Reversão da migration elimina as novas tabelas e suas trilhas. `app/colaboradores/migrations/0065_uniformes.py:22-54`

PERGUNTAS DE LEI: 0

## 30/12 08:04 · sessao 316a500be93b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6481

Diff entregue na cópia, sem commit. Numstat contra a BASE: [nao verificado]

```text
59  13  app/ponto/turnos.py
40   2  app/ponto/tests/test_o280_bateria_da_lei.py
```

Sintaxe e `git diff --check` conferidos. Suíte e certificação formal [nao verificado]. [nao verificado]

## Decisões V-1 a V-6

- **V-1.** Ensaio incorporado a partir do texto do anexo, com quatro correções descritas abaixo. `app/ponto/turnos.py:393`
- **V-2.** Separação, herança do início e propagação da dúvida pelo mesmo juiz. `app/ponto/turnos.py:398`, `:1345`
- **V-3.** Disputa localizada por minuto, preservando a recusa e a prioridade da primeira ata. `app/ponto/turnos.py:1736`, `:1779`, `:1931`
- **V-4.** Ata aberta confirma somente entrada também gravada como entrada. `app/ponto/turnos.py:1809`
- **V-5.** Saída recuperada provoca nova consulta ao juiz, em ordem. `app/ponto/turnos.py:1562`
- **V-6.** Caso 11 fecha os 180 minutos adicionais e conserva a pendência. Caso 29 fecha 300 minutos. As demais expectativas existentes foram preservadas. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`, `:6523`

## Correções sobre x_2

| Caso | Achado e cura |
|---|---|
| 42 | A saída física de um bloco com dia ainda incerto podia resolver indevidamente a dúvida do seguinte. A prova agora exige dia resolvido e saída sem disputa. `app/ponto/turnos.py:1593` |
| 45 | O ensaio registrava somente o primeiro minuto duplicado dentro do vão. Agora registra todos. `app/ponto/turnos.py:1870` |
| 47 | Entrada disputada antes da pausa podia fechar indevidamente a manhã e deixar aberta a tarde. A separação física dos pares preserva os 240 minutos da tarde. `app/ponto/turnos.py:1349` |
| 48 | Saída recuperada às 02:00 altera o julgamento da volta às 08:00. O vão de seis horas exatas mantém os 120 minutos no dia 0. `app/ponto/turnos.py:1575` |

## Mutantes a plantar

Trechos e substituições propostos para o RED-CERTO. Resultado formal dos mutantes [nao verificado].

| Arquivo e linha | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `app/ponto/turnos.py:1809` | `if any(_minuto(b.timestamp) == _m and (b.tipo or '').upper()[:1] == 'E' for b in batidas):` | `if True:` | 37 e 29 |
| `app/ponto/turnos.py:402` | `separa or dia == dia_novo` | `separa` | 38 |
| `app/ponto/turnos.py:1779` | `out.disputadas.update(_m for _m in _luzes if _bats_min.get(_m, 0) > 1)` | `pass` | 39 |
| `app/ponto/turnos.py:1776` | `p.get('borda_externa') and _minuto(p['instante_luz']) not in _bats_min` | `_minuto(p['instante_luz']) not in _bats_min` | 40 |
| `app/ponto/turnos.py:399` | `> ENVELOPE_FECHO_SEGUNDOS` | `> float('inf')` | 41 |
| `app/ponto/turnos.py:1593` | `ant = t if not dia_incerto and t.saida and minutos[t.saida.pk] not in disputadas else None` | Retirar `not dia_incerto and` | 42 |
| `app/ponto/turnos.py:1575` | `if ant and (motivo == 'aberto' or ant.entrada.pk in rever_apos):` | `if False:` | 43 |
| `app/ponto/turnos.py:1589` | `if dia_incerto or any(` | Inserir `dias[minutos[t.entrada.pk]] in papel_por_minuto.atas_recusadas or` antes de `any(` | 44 e 11 |
| `app/ponto/turnos.py:1870` | `out.disputadas.add(_m)` seguido de `continue` | Trocar esse `continue` por `break` | 45 |
| `app/ponto/turnos.py:1748` | `p.get('borda_externa') and estado_da_lampada(p) is None` | `estado_da_lampada(p) is None` | 46 |
| `app/ponto/turnos.py:1349` | `bordas_disputadas.update((b.pk, volta.pk))` | `pass` | 47 |
| `app/ponto/turnos.py:1575` | `if ant and (motivo == 'aberto' or ant.entrada.pk in rever_apos):` | `if ant and motivo == 'aberto':` | 48 |

Os casos 37–48 estão na mesma tabela da bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:6531`

A contagem fornecida para x_2 registra zero sobras e 144 dúvidas. A recontagem após as quatro correções permanece [nao verificado].

LEI-AKITA: origem=app/ponto/turnos.py:393, testemunha=ata do dia e tipo gravado, RED=test_casos_da_lei, quem-mais-le=dia_e_pares_dos_juizes, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 07:48 · sessao cfabb1f10202 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | consertar | entram 500 de produto e 650 de teste | proximo: concluir a entrega da volta 2 | onde: app/core/intake_operador.py:228

## 1. Mesma classe?

| x_1 | Trecho de x_2 | Mesma classe |
|---|---|---|
| B1 — «mistura de pessoa» (`app/core/intake_operador.py:228`) | B1 — «a pessoa anterior ainda pode vencer a pessoa pedida» (`app/core/intake_operador.py:198`, versão anterior) | Sim |
| B2 — «regressão de visibilidade» (`app/core/intake_operador.py:331`) | B3 — «a visibilidade pode mudar durante a preparação» (`app/core/views_ia.py:469`, versão anterior) | Sim |
| B3 — «regressão na confirmação concorrente» (`app/core/views_ia.py:927`) | B7 — «a retirada da proposta pode ser desfeita» (`app/core/views_ia.py:918`, versão anterior) | Sim |
| B4 — «regressão na unicidade da escala» (`app/core/intake_operador.py:258`) | O B4 anterior tratava da escolha da ação pelo modelo (`app/core/intake_operador.py:174`, versão anterior) | Não |

Três classes recorrentes e uma regressão adicional. Dispara o LAÇO pelo critério de classe. `CLAUDE.md:224-227`.

## 2. Quais seguram pelo PRINCÍPIO?

- **B1 — SIM.** Em «da joana amanha», `_quem` pode devolver Ana pela semelhança de 0,75. A guarda W-2 fica inalcançável e a prévia conserva Ana. É precisamente o caso de origem de x_5 e a terceira linha da tabela RED. `app/core/intake_operador.py:141,228,244`; `app/core/tests/test_ia_operador.py:264`.
- **B2 — SIM.** O DP já conhecia o nome. O defeito é a emissão nova, depois da perda de visibilidade, pelo contexto enviado ao modelo e pelo lembrete da consulta. A guarda da prévia não alcança esse leitor novo. `app/core/intake_operador.py:318,331,365,383`; `app/core/intake_conversa.py:70-75`.
- **B3 — SIM, pela dúvida e pela regressão da guarda.** O DP teria visto a prévia antiga, com a data antiga, e confirmado aquele conteúdo. Na mesma página os botões são retirados ao enviar. Resta a disputa entre requisições concorrentes, inclusive de duas abas. Sob trava, a identidade consumida pode já ter sido substituída. `app/templates/core/_copiloto.html:170-206`; `app/core/views_ia.py:917-934`. Ocorrência real [nao verificado].
- **B4 — SIM, pela dúvida.** `candidatas` devolve todas as correspondências, mas somente vinte chegam à memória julgada por `_serve`. Uma compatível omitida permite falsa unicidade. `app/colaboradores/services/troca_pelo_chat.py:18-35`; `app/core/intake_operador.py:188-191,258`.

**Censo B4:** quantidade de escalas da frota com a mesma marca horária [nao verificado]. Contar `TipoEscala` com `is_template=True`, agrupando por `tipo_ciclo`, `hora_inicio`, `hora_fim`. Conferir também buscas amplas de `candidatas` com mais de vinte resultados, pois podem misturar horários diferentes. `app/escala/models.py:106-107,173,182`; `app/colaboradores/services/troca_pelo_chat.py:18-35`.

Impacto em colaboradores e minutos por competência [nao verificado]. O aval x_4 aprova expressamente esta mudança de produto. Os quatro defeitos impedem cumprir suas garantias. `CLAUDE.md:166-171,253-270`.

## 3. Decisão

**DECIDIDO PELA LEI — PARADA 3(c): consertar | contestavel.** Concluir a entrega interrompida da segunda volta, dentro do teto. `CLAUDE.md:228-235`.

As substituições abaixo cabem com saldo líquido zero. A contagem contra a base Git e a preservação dos 97 pedidos informados em x_5 permanecem [nao verificado].

## 4. Consertos literais

**B1 — `app/core/intake_operador.py:228`**

```diff
-    if candidatos is None and de_quem:
+    if de_quem and (candidatos is None or any(p['ref'] == de_quem for p in candidatos)):
```

A guarda existente passa a alcançar também a falsa identificação da pessoa anterior. A comparação com as palavras efetivamente presentes no nome continua em `app/core/intake_operador.py:236`. Nenhum limiar de semelhança novo.

**B2 — `app/core/intake_operador.py:321`**

```diff
     anterior = via._intake_vivo(request)
+    if anterior and anterior.get('colab') and not visiveis.filter(pk=anterior['colab']).exists():
+        request.session.pop(via.INTAKE_NA_SESSAO, None)
+        return JsonResponse({'resposta': 'Pessoa indisponível.', 'motivo': 'intake_recusado'})
     (anterior or {}).pop('ambig', None)
```

Aplica à leitura do contexto a mesma recusa já existente na preparação. `app/core/views_ia.py:474-477`.

**B3 — `app/core/views_ia.py:925-931`**

```diff
-        request.session.pop(PROPOSTA_NA_SESSAO, None)
         with transaction.atomic():
             sessao = request.session.model.objects.select_for_update().filter(session_key=request.session.session_key, expire_date__gt=timezone.now()).first()
-            if not sessao or not identidade or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
+            if not sessao or not identidade or sessao.get_decoded().get(PROPOSTA_NA_SESSAO) != proposta or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
                 return JsonResponse({'resposta': 'Essa proposta não vale mais. Peça de novo.', 'motivo': 'proposta_vencida'})
             evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=True)
+        request.session.pop(PROPOSTA_NA_SESSAO, None)
```

A proposta persistida precisa coincidir com a confirmada. O `pop` posterior preserva a nova proposta diante de um sim recusado. `app/config/settings/base.py:144`; `app/core/views_ia.py:925-934`.

**B4 — `app/core/intake_operador.py:188-191`**

```diff
-                      entra=e.hora_inicio.strftime('%H:%M'), sai=e.hora_fim.strftime('%H:%M')) for e in escalas[:20]]
+                      entra=e.hora_inicio.strftime('%H:%M'), sai=e.hora_fim.strftime('%H:%M')) for e in escalas]
         memoria['escalas'].update({str(e['ref']): dict(e, total=len(escalas)) for e in itens})
-        return {'total': len(escalas), 'escalas': itens}
+        return {'total': len(escalas), 'escalas': itens[:20]}
```

O julgamento considera todas as candidatas. A apresentação conserva o limite de vinte. `app/core/intake_operador.py:258,376`.

## 5. RED e defeitos plantados

Todos os testes abaixo pertencem a `app/core/tests/test_ia_operador.py`. As quedas são previstas por inspeção, execução [nao verificado].

**B1 — `test_completa_ou_substitui_acao_aberta`, linha 258.** Já contém o RED literal. Plantar a condição anterior em `intake_operador.py:228`. A linha 264 volta a falhar.

**B2 — `test_visibilidade_perdida_na_previa_e_no_sim`, linhas 406-420.** Acrescentar a consulta de outro assunto à tabela existente.

```diff
-        for fase in ('previa', 'sim'):
+        for fase in ('previa', 'sim', 'lembrete'):
-                if fase == 'previa':
+                if fase != 'sim':
-                    frase, voltas, post = 'hoje', [volta(self.preparar(data_inicio=('2026-12-29', 'hoje')))], {}
+                    frase, voltas, post = ('existe 5x2', [volta(self.escala()), volta(chamada('mostrar_achados'))], {}) if fase == 'lembrete' else ('hoje', [volta(self.preparar(data_inicio=('2026-12-29', 'hoje')))], {})
-                    r, _ = self.pedir(frase, *voltas, **post)
+                    r, serv = self.pedir(frase, *voltas, **post)
+                if fase == 'lembrete':
+                    serv.assert_not_called()
```

Defeito plantado: retirar as três linhas novas de B2. Cai a asserção de ausência da chamada ao modelo.

**B3 — `test_botoes_da_previa_velha_e_viva`, linhas 352 e 366.** Inserir após a obtenção de `velha`:

```python
        proposta_velha = self.client.session['proposta_ia']
```

Inserir imediatamente antes do sim da proposta `nova`:

```python
            with patch('core.views_ia._proposta_viva', return_value=proposta_velha):
                self.assertEqual((self.pedir('sim', proposta=velha)[0]['motivo'], dict(self.client.session.items())), ('proposta_vencida', antes))
            grava.assert_not_called()
```

Defeito plantado: retirar a comparação com `sessao.get_decoded()` em `views_ia.py:928`. Cai a recusa da proposta antiga já carregada.

**B4 — `test_regras_de_data_e_escala`, após linha 505.** Conservar as duas candidatas existentes e acrescentar dezenove intermediárias com outro horário.

```python
        self.pedir('cancela')
        for i in range(19):
            TipoEscala.objects.create(codigo=f'OP-M{i:02}', template_nome=f'Meio {i:02} 12x36 dia', descricao='12x36 dia', tipo_ciclo='12x36', hora_inicio='08:00', hora_fim='20:00', is_template=True)
        r, serv = self.pedir('troca joao da silva para 12 por 36 de dia das 07:00 a 19:00 hoje', volta(self.pessoa(), chamada('procurar_escala', termo='12x36 dia')), volta(self.troca(template_id=(a.pk, '12 por 36 de dia das 07:00 a 19:00'))))
        achados = serv.call_args_list[1].args[1]['resultados'][1]['resultado']
        self.assertEqual((achados['total'], len(achados['escalas']), b.pk in {e['ref'] for e in achados['escalas']}), (21, 20, False))
        self.assertFalta(r, 'template_id')
```

Defeito plantado: recolocar `escalas[:20]` na construção de `itens`. Cai a exigência de perguntar qual escala.

## 6. Fechamento do teto

- **Produto:** três linhas líquidas adicionais em B2. Retirar três linhas vazias de `app/core/intake_operador.py:113,116,124`.
- **Teste:** treze linhas líquidas adicionais. Retirar as linhas vazias de `app/core/tests/test_ia_operador.py:60,76,113,134,143,172,191,219,290,318,348,376,434`.
- **Saldo:** zero linha adicional e nenhuma asserção existente retirada. Total de 500/650 condicionado à contagem inicial fornecida em x_5. Numstat definitivo, suíte e repetição das duas rodadas [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:47 · sessao 76c3c87e45f4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 3 | reduzir | entram 0 de produto e 0 de teste (saldo) | proximo: retirar a nota web e conferir a leitura pela descrição | onde: app/chamados/views.py:240

## 1. Mesma classe

| Ponto | x_2 | x_1 | Classe |
|---|---|---|---|
| B1 | “fala fica completamente fora da consulta” | “FALTA atomicidade” | **Sim**, a fala pode continuar ausente. `app/chamados/views.py:223-240` |
| B2 | Desaparecimento por coincidência com nota antiga | Texto humano confundido com cobrança realizada | **Não**, nasceu outra regressão. `app/chamados/views_cobrar.py:48-50` |
| B3 | “asserções que aceitam tela errada” | “recortes ainda aceitam subconjuntos incorretos” | **Sim**, Pronto incompleto. `CLAUDE.md:167-171` |

O gatilho do LAÇO também dispara pelo mesmo arquivo e pelo aumento de dois para três bloqueios. `CLAUDE.md:217-226`.

## 2. Julgamento pelo PRINCÍPIO

- **B1 — SEGURA.** O POST de abertura web é o produtor. A criação confirma sua transação antes da escrita adicional. Retirar essa escrita elimina o defeito. `app/chamados/models.py:1156-1196`, `app/chamados/views.py:223-241`.
- **B2 — SEGURA.** Exemplo de descrição digitada: `[COBRANCA] Preciso de ajuda`. A abertura web transforma esse texto em nota. As quatro consultas o reconhecem como cobrança, podendo impedir o envio legítimo à pessoa e alterar os indicadores de enviados, abertos e respondidos. Ocorrência real [nao verificado]. `app/chamados/views_cobrar.py:48-50,95-99`, `app/chamados/services/verbos.py:300-362`, `app/chamados/services/painel.py:372-376`.
- **B3 — SEGURA.** Os produtores são os recortes e a paginação da Central. Falta comprovar a composição exata das páginas exigidas pelo aval. `app/chamados/services/painel.py:330-358`, `CLAUDE.md:168-171`.

## 3. Decisão

**Escolho (i).** A descrição já guarda a fala e sua data de nascimento. A leitura pode aproveitar a consulta existente das últimas mensagens, sem duplicar a escrita. `app/chamados/models.py:56,81`, `app/chamados/services/abertura.py:47-66`.

A sonda informa 242 chamados vivos de 137 pessoas afetadas, incluindo 38 pessoas sem fala em outro chamado vivo. Conferência independente [nao verificado].

- (ii) descumpre o item 3c do aval. A descrição continua invisível na linha. `app/templates/chamados/partials/_lista_resumo.html:62`.
- (iii) resolve B1, conserva B2 e deixa os chamados anteriores sem cobertura. `app/chamados/views.py:240`.
- (i) elimina B1 e o acréscimo de risco de B2, além de alcançar descrições anteriores identificáveis pela origem web. `app/chamados/services/abertura.py:63,118,193-195`.

**Limite da decisão:** a descrição não possui carimbo de leitura pelo DP. O item 3d permanece bloqueado para essas aberturas enquanto não existir prova de leitura aproveitável. `app/chamados/models.py:1902`, `app/chamados/views.py:1041`. Nenhuma das três opções, isoladamente, demonstra o cumprimento integral do aval.

## 4. Troca literal proposta

`app/chamados/views.py:240` — antes:

```python
        _nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

Depois: retirar a linha.

`app/chamados/services/painel.py:12` — substituir o import por:

```python
from django.db.models import Case, When, IntegerField, Q, F, Value
```

`app/chamados/services/painel.py:504-513` — substituir o bloco atual de `falas` por:

```python
    aberturas = (ChamadoColaborador.objects.filter(colaborador_id__in=ids, contexto_json__has_key='pendente_glpi',
        contexto_json__aberto_por_user_id__isnull=True).exclude(descricao='').order_by('colaborador_id', '-criado_em', '-pk').distinct('colaborador_id')
        .values('criado_em', 'pk', conteudo=F('descricao'), autor_tipo=Value('colaborador'), cid=F('colaborador_id'), fonte=Value(0)))
    falas = (FollowupChamado.objects.filter(Q(autor_tipo='colaborador') | Q(autor_tipo='dp_rh', origem_mensagem_dp='pessoa'), chamado__colaborador_id__in=ids)
        .exclude(origem_mensagem_dp='sistema').exclude(
        Q(origem_mensagem_dp__isnull=True) | Q(origem_mensagem_dp=''),
        Q(conteudo='Comprovante anexado pelo colaborador.') | Q(conteudo__startswith='✅ Agenda aceita pelo colaborador (') |
        Q(conteudo__startswith='❌ Agenda recusada pelo colaborador (') | Q(conteudo__startswith='Escala confirmada pelo colaborador.') |
        Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__in=[f'[Solicitacao de correcao - {n}/2 usadas]\nColab solicitou reabrir o questionario para corrigir respostas.' for n in (1, 2)]))
        .order_by('chamado__colaborador_id', '-criado_em', '-pk').distinct('chamado__colaborador_id').values('criado_em', 'pk', 'conteudo', 'autor_tipo', cid=F('chamado__colaborador_id'), fonte=Value(1)))
    falas = {fu['cid']: fu for fu in falas.union(aberturas).order_by('criado_em', 'fonte', 'pk')}
```

Cobertura histórica do discriminador e execução da consulta [nao verificado].

`app/chamados/tests/test_origem_mensagem_dp.py:138` — retirar somente a entrada:

```python
, ('abrir', 'chamados', {'assunto': 'Dúvida web', 'descricao': 'Abertura web do titular'})
```

No ensaio x_5, conferir a apresentação da descrição web na lista padrão e conservar a exigência de inclusão em Mensagens como RED enquanto faltar a prova de leitura. `app/chamados/services/painel.py:238-242,518-519`.

Conta física proposta: produto 350 − 1 + 1 = **350**, teste 450 − 1 + 1 = **450**. Numstat [nao verificado]. [nao verificado]

## 5. B3 — ensaio descartável

Em `test_600_pessoas_seis_itens`, preparar os esperados pela cena, sem consultar a partição sob teste: [nao verificado]

```python
pks = [p.pk for p in self.gente]
total = ordem + [pk for pk in pks if pk not in ordem]
esperados = {'validar': pks[:300] + pks[350:], 'cobrar': pks[:350] + pks[425:],
             'decidir': [pk for pk in total if pk not in pks[425:525]],
             'mensagens': [pk for pk in total if pk in pks[:274]]}
for v in esperados:
    self.assertEqual(lido['ids'][v], esperados[v][:25], v)
    self.assertEqual(ids_de_todas_as_paginas[v], esperados[v], v)
```

Capturar todas as páginas pelo navegador antes da abertura da conversa. `app/chamados/services/painel.py:330-358,495-499`.

Em `test_seta_em_pagina_nova`, preparar datas distintas nos chamados da dona para estabelecer uma ordem determinística e acrescentar:

```python
self.assertEqual(dois['ids'], esperados_sul[25:50])  # ramo resumo
self.assertEqual(dois['chamados'], esperados_detalhada[25:50])  # ramo lista
```

`app/chamados/services/painel.py:99-110,495-499`.

As seis fotos e as medidas anteriores comparáveis precisam constar da conferência do Pronto. A sessão informa que possui as fotos no log. Conteúdo visual e medidas anteriores [nao verificado].

**Pouso ainda segurado.** A redução proposta deve voltar à conferência de 3c, 3d e do Pronto. `CLAUDE.md:166-171,231-233`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:47 · sessao 05064adff901 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | recomendo fazer | 74 de produto e 120 de teste | proximo: aval somente do defeito 1 | onde: app/static/pwa.js:158-179

## 1. Como é hoje

- A pessoa toca no botão, responde à pergunta de batida repetida quando cabível e segue mesmo sem selfie ou GPS. `app/templates/ponto/bater_ponto_v2.html:373-388`
- Sem rede, ou se o envio direto lançar exceção, a batida vai para o IndexedDB. A tela mostra “salva no celular” e promete envio automático. `app/templates/ponto/bater_ponto_v2.html:122-128,399-420`
- A fila guarda tipo, horários, diferença do relógio, localização e foto. Nenhum campo identifica o colaborador. `app/static/pwa.js:107-124`
- O envio ocorre ao voltar a internet, ao carregar a página conectada ou por mensagem do service worker. O produtor dessa última mensagem de sincronização em segundo plano está [nao verificado]. `app/static/pwa.js:15-17,320-328; app/static/sw.js:112-129`
- A fila envia em ordem cronológica, usando a sessão vigente. O servidor identifica o colaborador por essa sessão. `app/static/pwa.js:126-157; app/api/views_core.py:390-396`

| Resposta da fila | Apaga? | O que a pessoa vê |
|---|---|---|
| 200 com JSON válido | Sim | Nenhuma confirmação individual. `app/static/pwa.js:158-165` |
| 400 | Sim | Aviso somente no console. `app/static/pwa.js:166-175` |
| 401, 403, 404 | Não | Indicador genérico de sincronização. `app/static/pwa.js:166-201` |
| 409, 422 | Não | Mesmo indicador genérico. `app/static/pwa.js:166-201` |
| 500 | Não | Mesmo indicador genérico. `app/static/pwa.js:177-201` |
| Sem resposta | Não | Aviso no console se houver exceção. `app/static/pwa.js:177-180` |

Na tela v2 sequer existe o elemento que recebe esse indicador. `app/templates/ponto/bater_ponto_v2.html:35-131; app/static/pwa.js:184-186`

**Há uma segunda perda silenciosa.** O servidor devolve HTTP 200 com `ignorada_intervalo` quando a batida colide com outra de tipo oposto. A fila apaga o toque, embora nenhuma batida nova tenha sido gravada. `app/api/views_core.py:677-691; app/ponto/registro_batida.py:219-227; app/static/pwa.js:158-165`

As recusas efetivamente previstas são tipo inválido (400), desligamento, férias, situação cadastral inválida (403), ausência de colaborador vinculado (404) e colisão de tipo oposto (200). `app/api/views_core.py:393-431,677-691`

Exemplo possível é trabalhar no último dia e sincronizar depois do desligamento. O juiz consulta o estado cadastral vigente no envio. `app/colaboradores/services/desligamento.py:29-43`

O anexo x_2 informa 55 pessoas expostas, 43 exclusivamente pelo site, zero chegadas identificadas pela fila e um 500. Quantidade de recusas, perdas efetivas e pessoas atingidas [nao verificado].

## 2. Desenho do defeito 1

- Conservar o item inteiro no IndexedDB, acrescentando somente o motivo da recusa e seu estado. Aproveitar a mesma guarda. `app/static/pwa.js:48-60,107-124`
- Reter definitivamente o 400, os 403 cadastrais, o 404 de colaborador, 409, 422 e `ignorada_intervalo`. Saltar esses itens nas sincronizações seguintes e continuar enviando os demais. `app/static/pwa.js:138-181; app/api/views_core.py:406-431,677-691`
- Sessão vencida, falha de autenticação, 500 e ausência de resposta continuam aguardando os gatilhos existentes. Uma resposta inconclusiva pode esconder uma gravação efetiva. `app/static/pwa.js:177-180,320-328; app/api/views_core.py:662-787`
- Remover mediante `ok` ou `ja_registrada`. JSON válido com estado desconhecido fica guardado para conferência humana. `app/api/views_core.py:539-549,805-816; app/static/pwa.js:158-165`
- Mostrar aviso persistente na tela de bater, inclusive após fechar e reabrir a página, aproveitando o indicador existente. `app/static/pwa.js:184-203; app/templates/ponto/bater_ponto_v2.html:122-131`

**Texto proposto**

> Batida das 08:00 recusada pelo servidor. Ela continua salva neste celular. Procure o DP para acertar seu ponto.

Mostrar tipo, horário local e motivo, sem expor foto ou localização no aviso. Para conta ainda não autenticada, mostrar “Entre na sua conta para conferir o envio”. `app/static/pwa.js:113-119,168-169`

A pessoa pode continuar batendo normalmente, conferir seu espelho e procurar o DP. A retirada da pendência recusada exige confirmação explícita de que o DP tratou o caso. A confirmação humana desse tratamento fica [nao verificado] pelo sistema.

O DP recebe a informação pelo atendimento da pessoa ou chamado existente. A tela administrativa de batidas offline consulta registros já existentes no servidor, portanto não enxerga a guarda do aparelho. `app/chamados/views.py:172-240; app/ponto/views.py:446-458`

## 3. Desenho do defeito 2

- Guardar o identificador do colaborador da página que recebeu o toque, junto do item, sem posteriormente substituí-lo. A autoridade já existe em `request.user.colaborador`, entregue à página pelo servidor. `app/ponto/views.py:262-270; app/static/pwa.js:113-119`
- Exibir claramente o nome da conta na tela v2, como a triagem já faz. `app/templates/ponto/triagem/base_triagem.html:7-12; app/templates/ponto/bater_ponto_v2.html:77-84`
- O aparelho compara o dono guardado com a conta da página. O servidor compara novamente com o colaborador da sessão autenticada antes de registrar. `app/static/pwa.js:128-157; app/api/views_core.py:390-396`
- Conta diferente ou sessão ausente mantém a batida guardada. Aviso “Há uma batida aguardando a conta de quem registrou”. Ao retornar à conta correspondente, os gatilhos existentes podem entregá-la. `app/static/pwa.js:126-138,320-328`
- Batidas antigas sem dono ficam guardadas para o DP identificar individualmente. A próxima conta que entrar não recebe sua autoria. `app/static/pwa.js:113-119`
- A API deverá reconhecer também o protocolo da fila antiga, que já manda a identificação textual de PWA. Recusa por autoria ausente ou diferente deve conservar o item inclusive em clientes antigos. `app/static/pwa.js:147-175`
- A conferência precisa existir nos dois kernels da API. A configuração da cópia encaminha a porta de batida ao core. `app/api/urls.py:67; app/api/urls_core.py:14; Caddyfile:8-10`

**Limite decisivo:** a identidade renderizada demonstra a conta que abriu a página. A pessoa que fisicamente tocou numa página antiga, depois da troca de usuário, permanece [nao verificado]. `app/core/views.py:85-90; app/static/pwa.js:430-431`

## 4. O toque verdadeiro

| Risco introduzido | Como o desenho trata |
|---|---|
| Recusa cadastral que desapareceria amanhã e permitiria o envio automático | Guarda e encaminhamento ao DP. Perde-se essa recuperação automática, conforme o pedido. `app/api/views_core.py:406-416; app/static/pwa.js:176-181` |
| Um 500 após gravação efetiva | Conserva o comportamento existente, sem criar gatilho adicional. `app/api/views_core.py:662-787` |
| Uma recusada impedir o envio das seguintes | Saltar somente aquela pendência. `app/static/pwa.js:138-181` |
| Falha ao consultar a fila impedir uma batida online | Consulta e aviso independentes do botão e do POST direto. `app/templates/ponto/bater_ponto_v2.html:373-423` |
| Uma batida antiga legítima ficar parada por faltar dono | Guarda visível e atendimento pelo DP. A entrega automática desse estoque deixa de existir. `app/static/pwa.js:113-119` |
| Identidade antiga atribuir o toque à pessoa errada | Nome visível e conferência na API reduzem o risco. A autoria física offline permanece [nao verificado]. `app/core/views.py:85-90; app/api/views_core.py:394` |

O defeito 2 ainda apresenta risco relevante de sacrificar uma batida verdadeira que hoje chegaria corretamente. `CLAUDE.md:166-171; app/static/pwa.js:138-165`

## 5. Fora do desenho

- Duas abas — concorrência permanece como hoje. `app/static/pwa.js:126-165`
- Repetição do mesmo toque — permanecem os julgamentos existentes. `app/ponto/registro_batida.py:187-203`
- Relógio do aparelho — permanece o tratamento existente. `app/static/pwa.js:107-117; app/api/views_core.py:501-513`

## 6. Teto proposto

| Arquivo | Defeito 1 | Defeito 2 adicional |
|---|---:|---:|
| `app/static/pwa.js` | 64 | 30 |
| `app/templates/ponto/bater_ponto_v2.html` | 5 | 2 |
| `app/templates/ponto/triagem/base_triagem.html` | 5 | 0 |
| `app/templates/base.html` | 0 | 2 |
| `app/templates/base_app.html` | 0 | 2 |
| `app/api/views_core.py` | 0 | 9 |
| `app/api/views.py` | 0 | 9 |
| **Produto** | **74** | **54** |
| `app/ponto/tests/test_fila_offline_recusa.py` (proposto) | 120 | 50 |
| `app/api/tests/test_api_bater_pwa.py` | 0 | 50 |
| **Teste** | **120** | **100** | [nao verificado]

Contagens propostas [nao verificado]. Entram efetivamente nesta leitura **0 linhas**.

Uma volta de construção e verificação para o defeito 1. Se ultrapassar o teto, regressar a batida direta ou perder uma pendência, encerrar. Antes de eventual pouso, permanece a exigência de suíte verde. `CLAUDE.md:166-177,277-281` [nao verificado]

## 7. Riscos restantes, do pior ao menor

1. **Autoria indevida.** Uma pessoa pode continuar recebendo a batida de outra enquanto o defeito 2 estiver aberto. `app/static/pwa.js:113-157`
2. **Perda do armazenamento.** A pessoa pode perder o celular ou limpar seus dados antes do atendimento. A persistência solicitada ao navegador é limitada. `app/static/pwa.js:433-443`
3. **Atraso no acerto.** Uma pessoa pode trabalhar corretamente, ter a batida recusada e depender do DP para regularizá-la. `app/api/views_core.py:406-416`
4. **Confirmação anterior enganosa.** Uma batida existente pode representar outro toque próximo. Continua valendo o julgamento atual. `app/api/views_core.py:531-549; app/ponto/registro_batida.py:187-203`

## 8. Casos de prova

| Caso | Resultado esperado |
|---|---|
| 1. Fila recebe 400 | Item preservado, motivo visível, nenhum novo envio automático. `app/static/pwa.js:166-175` |
| 2. Recebe 403 cadastral, 404, 409 ou 422 | Retém a recusada e envia as seguintes. `app/static/pwa.js:138-181` |
| 3. Recebe 200 `ignorada_intervalo` | Guarda e encaminha ao DP. `app/api/views_core.py:677-691` |
| 4. Recebe `ok` ou `ja_registrada` | Retira o item confirmado. `app/api/views_core.py:539-549,805-816` |
| 5. Sessão vencida, 500 ou rede ausente | Conserva o item até poder sincronizar pelos gatilhos existentes. `app/static/pwa.js:177-180,320-328` |
| 6. Nova batida online com recusada guardada | Novo toque segue normalmente. `app/templates/ponto/bater_ponto_v2.html:373-398` |
| 7. Batida de A com sessão de B ou com sessão ausente | Fica guardada. Sessão de A pode entregá-la. Prova do defeito 2. `app/api/views_core.py:390-396` |
| 8. Batida anterior à subida, sem dono | Conservada para atendimento humano. Prova do defeito 2. `app/static/pwa.js:113-119` |

Execução dos casos de prova [nao verificado].

## 9. Recomendação ao dono

Fazer somente a primeira cura, com teto de 74 linhas de produto, 120 de teste e uma volta, para nenhuma batida recusada desaparecer calada. Deixar a segunda encerrada, pois ainda existe o risco de atribuir autoria errada ou prender batidas legítimas que hoje chegam. `app/static/pwa.js:107-179; CLAUDE.md:166-171,277-281`

PERGUNTAS DE LEI: 0

## 30/12 07:45 · sessao 539e37023ff0 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: corrigir os quatro caminhos e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:331

## Bloqueios

### B1 — A câmera ao vivo pode substituir a selfie escolhida pela pessoa

O caminho foi aberto pela peça.

1. A pessoa toca na câmera alternativa enquanto `getUserMedia` está pendente. `app/templates/ponto/bater_ponto_v2.html:264`
2. A câmera ao vivo responde antes de o arquivo escolhido chegar ao evento `change`. O vídeo aparece e esconde o quadro da câmera alternativa. `app/templates/ponto/bater_ponto_v2.html:266–269`
3. A selfie do sistema chega e é guardada, mas o quadro permanece escondido. `app/templates/ponto/bater_ponto_v2.html:283–301`
4. No toque de bater, `capturarFrame()` pode substituir a selfie escolhida por outra imagem do vídeo. `app/templates/ponto/bater_ponto_v2.html:306–336`

Ocorrência física [nao verificado].

**Conserto literal** em `app/templates/ponto/bater_ponto_v2.html:301`:

```javascript
_fotoBlob=f;
if(_stream) _stream.getTracks().forEach(t=>t.stop());
$('v2-cam').style.display='none';
$('v2-cam-ph').style.display='';
pintarCameraDoSistema();
```

Em `app/templates/ponto/bater_ponto_v2.html:336`, dar prioridade à selfie escolhida e impedir que uma captura automática malsucedida reutilize o frame de outro toque, mantendo uma variável própria para a foto do sistema.

### B2 — A página vencida pode absorver um toque verdadeiro

Caminho de produção:

- A página sugere Entrada quando é renderizada. O colaborador registra uma entrada por outro aparelho. `app/ponto/services/triagem_batida.py:204–208`
- A página anterior é restaurada sem internet. Ambas as guardas novas impedem a atualização. `app/templates/ponto/bater_ponto_v2.html:367–369`, `app/static/pwa.js:431`
- A internet volta. O evento `online` sincroniza a fila e procura atualização do SW, mas não atualiza necessariamente o documento. `app/static/pwa.js:26,320`
- A pessoa toca para registrar a próxima batida. A página ainda manda Entrada. A API encontra a Entrada anterior dentro de cinco minutos e responde `ja_registrada`, **antes** de consultar a autoridade do tipo. `app/templates/ponto/bater_ponto_v2.html:377–395`, `app/api/views.py:554–603`

O segundo toque pode desaparecer. Para colaborador sujeito à janela de oposição de 60 segundos, existe intervalo entre essa janela e os cinco minutos do dedup. `app/ponto/registro_batida.py:54–62`

A mesma ausência de atualização ocorre quando `controllerchange` é recebido durante o envio e nunca mais acontece. `app/static/pwa.js:41–44`

**Conserto literal proposto** em `app/templates/ponto/bater_ponto_v2.html:366`:

```javascript
var _recargaPendente=false;
function pedirRecarga(){
  _recargaPendente=true;
  tentarRecarga();
}
function tentarRecarga(){
  if(!_recargaPendente || _enviando || !navigator.onLine) return;
  _recargaPendente=false;
  location.reload();
}
window.pedirRecargaBatida=pedirRecarga;
window.addEventListener('online', tentarRecarga);
```

Encaminhar as três portas de recarga a `pedirRecarga()` e consumir a pendência após o desfecho. No sucesso, aproveitar a navegação já programada ao dashboard para preservar a confirmação. `app/templates/ponto/bater_ponto_v2.html:154–184,367–373,423`, `app/static/pwa.js:41–44,431`

### B3 — A publicação pode atualizar o SW enquanto uma página antiga envia

Alterar `pwa.js` muda a identificação da versão governada pelo SW. `app/core/views.py:526–542`

O SW novo executa `skipWaiting()` e `clients.claim()`. Uma página já aberta continua executando o manipulador antigo de `controllerchange`, que pode recarregá-la durante o POST. `app/static/sw.js:9–22`, lado removido de x_4 em `app/static/pwa.js:42`

A peça precisa atravessar essa primeira atualização com segurança.

**Conserto literal proposto**, para publicação sem ativação forçada sobre documentos antigos, retirar:

```javascript
self.skipWaiting();
self.clients.claim();
```

`app/static/sw.js:13,22`

A convivência física das versões e o comportamento da atualização precisam de prova própria. [nao verificado]

### B4 — GPS vencido pode ser gravado como localização atual na nova batida sem selfie

Com posição anterior disponível há mais de 60 segundos, `garantirRequisitos()` tenta renovar o GPS. Se ambas as consultas falharem por seus callbacks normais, conserva as coordenadas anteriores. `app/templates/ponto/bater_ponto_v2.html:337–340`

A peça agora alcança o POST mesmo quando também falta a selfie. Pode gravar a localização vencida e receber classificação de geofence baseada nela. `app/templates/ponto/bater_ponto_v2.html:380–393`, `app/ponto/services/geofence.py:274–324`

O reaproveitamento do GPS vencido já existia com selfie. O caminho adicional sem selfie nasce nesta peça. `app/templates/ponto/bater_ponto_v2.html:331–340`, lado removido de x_4.

**Conserto literal** após `app/templates/ponto/bater_ponto_v2.html:340`:

```javascript
else if(!gpsCapturedAt || Date.now()-gpsCapturedAt>60000){
  gpsLat=gpsLng=gpsAccuracy=gpsCapturedAt=null;
  window._gpsAccuracy=window._gpsCapturedAt=null;
}
```

## 1. Caminho do toque

Tempos abaixo excluem a resposta humana à pergunta de batida repetida, o transporte HTTP e a escrita da fila. `app/templates/ponto/bater_ponto_v2.html:347–362,390–414`

| Estado | Resultado antes do POST | Espera adicional |
|---|---|---|
| Câmera ao vivo | Frame do vídeo, se disponível | Até 1,5 s |
| Câmera negada | Segue sem foto ou com a alternativa escolhida | Até a resolução da câmera ou 3 s |
| Câmera ausente | Segue sem foto | Imediata após detectar a ausência |
| Câmera muda | Segue sem foto e manda parar eventual stream tardio | 3 s |
| Selfie do sistema antes do toque | Segue com o arquivo, ressalvado B1 | Sem espera pela câmera pendente |
| GPS negado | Segue após os callbacks de erro | Até 22 s |
| GPS mudo | Segue após os temporizadores | 10 + 12 s |
| GPS lança erro durante a tentativa | Segue com coordenadas vazias | Até a exceção |
| GPS vencido | Tenta renovar e pode conservar posição vencida, B4 | Até 22 s |

Fontes da tabela: `app/templates/ponto/bater_ponto_v2.html:261–341,379–388`.

O teto nominal acumulado de câmera e GPS é 26,5 segundos. O tempo do POST permanece sem limite próprio. `app/templates/ponto/bater_ponto_v2.html:332–340,390–393`

## 2. Servidor e supervisão

**A ausência de foto deixou de ser barreira na v2.** O formulário envia para `/api/ponto/bater/`. Ambas as implementações da API classificam a ausência da selfie como `foto_ausente`. `app/templates/ponto/bater_ponto_v2.html:388–393`, `app/api/views_core.py:441–457`, `app/api/views.py:462–478`

O canal sem `device_id` é PWA, cujo prazo para a selfie é zero. `app/ponto/registro_batida.py:83–121`

A API passa pelo escritor único, abre ou agrega a disputa e devolve seus motivos na resposta. `app/api/views_core.py:662–675,750–815`, `app/api/views.py:768–821`

A disputa possui chamado na área `supervisao`, com motivo cadastrado e geração de perguntas. `app/chamados/services/disputa_emissao.py:622–646,742–778`, `app/chamados/catalogo/motivos.py:43`

A visualização efetiva na supervisão de uma batida nova produzida por esta peça está [nao verificado].

A porta de upload posterior recusa requisição sem foto, mas essa porta recebe anexos de batidas existentes. `app/api/views_core.py:821–845`

## 3. Foto e segundo toque

- A corrida de 1,5 segundo limita a espera pelo frame. Uma resolução tardia da promessa perdedora não executa novamente a atribuição externa. `app/templates/ponto/bater_ponto_v2.html:306–317,336`
- A câmera que responde depois dos três segundos tem suas trilhas interrompidas. `app/templates/ponto/bater_ponto_v2.html:267,332–334`
- A troca de prioridade entre a câmera ao vivo e a alternativa cria B1. `app/templates/ponto/bater_ponto_v2.html:264–301`
- Uma foto de tentativa recusada permanece em `_fotoBlob`. Se o próximo frame falhar, ela pode seguir no novo toque. Isso já existia, conforme o lado removido de x_4 e `app/templates/ponto/bater_ponto_v2.html:309,336,397–398`.

## 4. Duplo toque e botão

**A guarda funciona nos desfechos concluídos.** `_enviando` é ativado antes do primeiro `await`. A recusa humana, os erros HTTP, as exceções e a guarda local chegam ao `finally`. `app/templates/ponto/bater_ponto_v2.html:373–423`

Nos caminhos de erro, remover `disabled` antecede imediatamente a saída para o `finally`, sem espera intermediária. `app/templates/ponto/bater_ponto_v2.html:379,398,409,420–423`

Após sucesso HTTP, o botão continua desabilitado, existe a cobertura de tela cheia e a navegação ao dashboard ocorre em três segundos. Após guarda local, o botão fica escondido. `app/templates/ponto/bater_ponto_v2.html:154–184,395,406,419`

Não encontrei outro chamador de produção de `v2Confirmar` além do botão. `app/templates/ponto/bater_ponto_v2.html:109,373`

Promessa de rede ou IndexedDB que jamais resolve ainda impede alcançar o `finally`. `app/templates/ponto/bater_ponto_v2.html:390,401,414`, `app/static/pwa.js:46–60,107–124`

## 5. Recarga e convivência

| Porta | Durante `_enviando` | Depois |
|---|---|---|
| `pageshow` da v2 | Protegida | Recarrega se houver novo evento online |
| `pageshow` de PWA | Protegida | Mesma condição |
| `visibilitychange` | Protegida | Depende de novo evento de visibilidade |
| `controllerchange` | Protegida | Evento descartado, sem repetição programada |

`app/templates/ponto/bater_ponto_v2.html:367–371`, `app/static/pwa.js:41–44,431`

- Página antiga com PWA novo: a página antiga não oferece `batidaEmCurso` e conserva seus próprios manipuladores antigos.
- Página nova com PWA antigo: os manipuladores antigos do PWA desconhecem a guarda.

Lados removidos e adicionados de x_4 em `app/templates/ponto/bater_ponto_v2.html:147,367–371` e `app/static/pwa.js:42,431`.

As duas cascas usam armazenamento estático com manifesto em SaaS. O encontro dessas combinações em requisições reais está [nao verificado]. `app/config/settings/saas.py:108–112`, `app/templates/base.html:20`, `app/templates/base_app.html:20`

## 6. Sem internet e outras telas

O tipo sugerido permanece congelado enquanto o documento permanecer aberto. A pergunta usa a última batida conhecida na renderização e deixa de perguntar quando expira seu limite ou a pessoa responde Sim. `app/templates/ponto/bater_ponto_v2.html:106,149–150,347–362`

Isso produz B2 após a reconexão. Uma troca de identidade nesse encontro também merece prova, pois o POST usa a sessão autenticada no momento do pedido. A aceitação de um CSRF de documento anterior está [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:103,390–393`, `app/api/views.py:413–417`

**As outras telas também mudaram.** As duas bases carregam `pwa.js`, e a nova condição `navigator.onLine` suprime a recarga por restauração de memória em todas elas. `app/templates/base.html:20`, `app/templates/base_app.html:20`, `app/static/pwa.js:431`

O conserto de B2 deve restringir o tratamento especial à v2 e conservar o manipulador anterior nas demais telas.

## 7. Texto e guarda da lei

A mensagem sobre selfie ausente corresponde ao servidor. A mensagem sobre localização precisa de ressalva, pois GPS ausente gera alerta quando existe posto, e a classificação fora do raio depende também da precisão e do cadastro. `app/templates/ponto/bater_ponto_v2.html:100`, `app/ponto/services/geofence.py:264–324`

A apresentação da resposta HTTP distingue sucesso, duplicidade reconhecida, toque ignorado e resposta inconclusiva. Erro HTTP aparece como aviso de falha. `app/templates/ponto/bater_ponto_v2.html:173–184,395–398`

A guarda `check_a_lei_batida.py` reconhece o retorno literal de `if(!_fotoBlob)` e a frase antiga da barreira. Ela pode deixar passar uma condição composta ou outro código equivalente. `app/scripts/check_a_lei_batida.py:23–24,34–39`

## 8. Prova

Os dez defeitos plantados correspondem às seguintes asserções do teste novo. [nao verificado]

| Mutante | O que deveria fazê-lo falhar |
|---|---|
| b1 | Ausência de POST sem selfie |
| b2 | Segundo toque impedido |
| b3 | Recarga pelo `pageshow` da v2 |
| b4 | Recarga pelo `pageshow` do PWA |
| b5 | Recarga pelo `controllerchange` |
| b6 | Recarga por visibilidade |
| b7 | Câmera muda ultrapassa o prazo |
| b8 | Exceção de GPS interrompe o POST |
| b9 | Stream tardio não interrompido |
| b10 | Quadro da câmera deixa de abrir a alternativa |

`app/ponto/tests/test_camera_alternativa_previa.py:159–194,247–258`

O dado fornecido registra a cura verde e os dez mutantes vermelhos. As mensagens individuais de falha não foram fornecidas. O motivo efetivamente observado em cada execução está [nao verificado]. [nao verificado]

**Lacunas da prova:**

- O novo teste usa HTTP 400 simulado em ambos os envios. Não demonstra uma batida sem selfie gravada no banco. `app/ponto/tests/test_camera_alternativa_previa.py:165–170`
- A sonda de GPS é inserida depois do script da página. Não testa uma exceção na inicialização de `capturarGPS()`. `app/core/tests/test_smoke_chromium.py:127`, `app/templates/ponto/bater_ponto_v2.html:210–224`
- A sonda dispara novamente `volta()` no final, ocultando a ausência de retomada espontânea do evento de atualização perdido. `app/ponto/tests/test_camera_alternativa_previa.py:187–193`
- B1, B2, B3 e B4 carecem de casos específicos. O teste anterior da selfie alternativa cobre câmera rejeitada, duas fotos sucessivas e o arquivo enviado. `app/ponto/tests/test_camera_alternativa_previa.py:43–134`
- A suíte integral exigida para pouso está [nao verificado]. `CLAUDE.md:175–177` [nao verificado]

## 9. Lista de saldo

| Nº | Achado |
|---|---|
| L1 | Exceção síncrona de GPS na inicialização pode interromper o script antes de instalar `v2Confirmar`. Caminho anterior à peça. Ocorrência em navegador físico [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:210–224,373` |
| L2 | Foto de tentativa recusada pode permanecer para a próxima. O fallback de rede também pode ler foto e metadados GPS alterados após o POST original. Comportamento anterior. `app/templates/ponto/bater_ponto_v2.html:309,336,388,401` |
| L3 | Espera indefinida de rede ou IndexedDB, identidade da fila, descarte de HTTP 400 e repetição concorrente permanecem no saldo da fila anterior. `app/static/pwa.js:46–60,107–179` |
| L4 | Recusas de cadastro e deduplicação já existentes na API permanecem. A porta HTML antiga aceita foto opcional, mas carece da mesma marcação inline de selfie ausente. `app/api/views_core.py:392–431,539–554`, `app/ponto/services/triagem_batida.py:767–785` |
| L5 | As promessas gerais sobre supervisão por GPS e entrega automática da fila excedem as condições efetivamente garantidas pelo código. `app/templates/ponto/bater_ponto_v2.html:100,128`, `app/ponto/services/geofence.py:264–344`, `app/static/pwa.js:166–179` |
| L6 | A guarda da lei tem cobertura textual parcial. Seu chamador efetivo no pre-push está [nao verificado]. `app/scripts/check_a_lei_batida.py:4–6,23–39` |

**L-111:** `estadoPermissao` foi retirado junto com seu antigo chamador. `garantirRequisitos`, `capturarFrame` e `abrirCamera` mantêm chamadores. Sobrou o `return true` de `garantirRequisitos`, cujo valor já não é consultado. Pode ser retirado em `app/templates/ponto/bater_ponto_v2.html:342`. Nenhuma função de produção tornada órfã pela peça foi identificada na leitura. `app/templates/ponto/bater_ponto_v2.html:261–342,380`, `app/docs/LEIS.md:139`

PERGUNTAS DE LEI: 0

_8733 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
