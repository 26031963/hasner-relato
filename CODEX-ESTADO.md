# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 08:07** · publicado em **31/12/2026 08:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 08:07 · sessao f815981f3b65 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes, suíte e fotos | onde: app/colaboradores/tests/test_vincular_linha.py:50

Peça 1 entregue na cópia. A execução das provas e as medidas reais de navegador estão [nao verificado].

### Entrega

| Decisão | Implementação |
|---|---|
| L-1 | Inicial, nome, empresa e alfinete. `app/templates/colaboradores/partials/vinculo_row.html:10` |
| L-2 | Matrícula, posto e pílulas compactas. `vinculo_row.html:6`, `:23`, `:38`, `:49` |
| L-3 | Ficha curta opcional, pausas completas, horário, dica e fallback escapado. `app/core/templatetags/hasner_filters.py:77` |
| L-4 | Assinatura atualizada. `app/core/juizes.py:1032` |
| L-5 | Tarja na primeira célula e seleção azul. `app/templates/colaboradores/vincular.html:16` |
| L-6 | Botão nativo, foco sem rolagem e restauração após swap. `vincular.html:117`, `:146` |
| L-7 | Seis colunas, chaves históricas, reticências e largura inicial da escala. `vinculo_row.html:6`, `vincular.html:22`, `:63` |
| L-8 | Vão removido e indicador de espera preservado. `vincular.html:9`, `:43` |
| L-9 | Duas classes compartilhadas. `app/static/css/hasner-ponto.css:483` |
| L-10 | Contrato da linha antiga preservado e prova de propagação do clique. `vinculo_row.html:2`, `app/colaboradores/tests/test_vincular_linha.py:80` |
| L-11 | Provas de geometria, ordenação, teclado e quatro contratos da ficha longa. `test_vincular_linha.py:50`, `:80`, `:97` |
| L-12 | Prova específica no Modelo da Casa, restrita a 1920 e 1366. `app/core/tests/test_modelo_da_casa.py:89` |

### Teto

| Categoria | Entradas | Limite |
|---|---:|---:|
| Produto | 65 | 88 |
| Testes | 126 | 126 | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, incluindo as 118 linhas do arquivo novo medidas por `git diff --no-index`.

### Oito defeitos para plantar

| Nº | Sítio | Troca literal | Teste esperado | [nao verificado]
|---|---|---|---|
| 1 | `vincular.html:22` | `font-size:12px` → `font-size:13px` | `test_medidas_e_ordenacao` |
| 2 | `vincular.html:22` | `white-space:nowrap` → `white-space:normal` | `test_medidas_e_ordenacao` |
| 3 | `hasner_filters.py:100` | `pausas.replace('–', '-')` → `pausas.split(' e ')[0].replace('–', '-')` | `test_quatro_contratos_longos_e_forma_curta` |
| 4 | `hasner_filters.py:77` | `curta=False` → `curta=True` | `test_quatro_contratos_longos_e_forma_curta` |
| 5 | `vincular.html:17` | `.vinc-pendente>td:first-child{box-shadow:inset 3px 0 #f59e0b;}` → `.vinc-pendente{border-left:3px solid #f59e0b;}` | `test_medidas_e_ordenacao` |
| 6 | `vincular.html:16` | `#tbody-vinculos .vinc-row.ativo td` → `.vinc-row.ativo td` | `test_mouse_teclado_e_swap` |
| 7 | `vinculo_row.html:10` | Acrescentar ao botão `onclick="abrirPainelVinculo({{ d.colaborador.pk }}, this.closest('tr'))"` | `test_mouse_teclado_e_swap` |
| 8 | `vinculo_row.html:23` | `data-value="{{ d.posto_atual.nome\|default:'zzz' }}"` → `data-value="{% if d.sem_posto %}A definir{% else %}{{ d.posto_atual.nome }}{% endif %}"` | `test_medidas_e_ordenacao` |

Mordidas dos mutantes [nao verificado]. As provas correspondentes estão em `app/colaboradores/tests/test_vincular_linha.py:50`, `:80` e `:97`.

Pendente para a sessão: RED-CERTO, execução dos mutantes, suíte e fotos antes/depois [nao verificado]. [nao verificado]

## 31/12 08:05 · sessao 20bb402aa918 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: rodar lista.py em produção somente leitura e dinheiro.py na sombra | onde: app/escala/folgas.py:767

**Há uma recusa importante para Ronald:** uma folga lançada à mão até 31 dias antes ou depois da data proposta pode impedir a troca de posto inteira. [app/escala/folgas.py:764]

Dos 71 colaboradores do aval, 47 pertencem aos grupos inicialmente elegíveis e 24 aos grupos excluídos. Ainda faltam aplicar as exclusões individuais e o mínimo de 20 batidas no outro posto. A quantidade final e o impacto financeiro em produção são [nao verificado].

Os três anexos foram considerados pelo conteúdo fornecido na mensagem. Os programas abaixo foram conferidos por leitura estática, sem execução.

## 1. `lista.py`

Preserva o universo, a ordem de classificação, o centroide, os colegas e o juiz da x_2. Usa os identificadores numéricos dos postos e do colaborador, incluindo a matrícula Hasner. A empresa é comparada pelo `empresa_id`. [app/ponto/services/vinculo_evidencia.py:48] [app/colaboradores/models.py:222] [app/colaboradores/models.py:304] [app/colaboradores/models.py:323]

```python
import datetime as dt
import json
from collections import Counter, defaultdict
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador, Posto
from colaboradores.services.feriado_do_posto import chave_ao_nascer
from escala.models import EscalaColaborador, FolgaDia
from escala.alimentacao import vinculo_do_dia_carregado, tem_vigencia_declarada
from ponto.models import Batida
from ponto.services.geofence import raio_do_posto
from ponto.services.vinculo_evidencia import classificar_evidencia
from ponto.services.vinculo_na_lista import _hav
from ponto.janelas import janela_fechamento
from core.feriados import feriados_de, feriados_do_colab

PISO = dt.date(2026, 12, 21)
UM = dt.timedelta(days=1)

def tem(p):
    return p is not None and p.latitude is not None and p.longitude is not None

def longe(lat, lon, p):
    return _hav(lat, lon, float(p.latitude), float(p.longitude))

def meio(v):
    return sorted(v)[len(v) // 2]

def marca(p):
    return (p.municipio_id, p.praca_id, p.opera_em_feriado) if p else None

def feriados_anteriores(c, p, desde):
    if desde is None or desde >= PISO:
        return 0
    a = feriados_do_colab(c, desde, PISO - UM)
    b = feriados_de(p.municipio, desde, PISO - UM)
    dif = a ^ b
    for d in a & b:
        e = vinculo_do_dia_carregado(c, d)
        if e and e.posto_id != p.pk:
            if chave_ao_nascer(p, e.tipo_escala, c.cargo, e.trabalha_em_feriado) != e.trabalha_em_feriado:
                dif.add(d)
    return len(dif)

def main():
    hoje = timezone.localdate()
    vinc = {}
    for e in EscalaColaborador.objects.filter(ativa=True, colaborador__situacao='ativo', colaborador__empresa_id__in=(2, 3, 4)).select_related('posto', 'tipo_escala').order_by('data_inicio'):
        vinc[e.colaborador_id] = e
    cs = {c.pk: c for c in Colaborador.objects.filter(pk__in=vinc).select_related('posto', 'empresa')}
    alvo = sorted(pk for pk, c in cs.items() if vinc[pk].posto_id != c.posto_id)
    postos = [p for p in Posto.objects.filter(ativo=True) if tem(p)]
    pts, cent, time = defaultdict(list), {}, defaultdict(list)
    for cid, lat, lon, ts in Batida.objects.filter(colaborador_id__in=cs, timestamp__date__gte=hoje-dt.timedelta(days=90), latitude__isnull=False, longitude__isnull=False, gps_accuracy__isnull=False).order_by('timestamp').values_list('colaborador_id', 'latitude', 'longitude', 'timestamp'):
        pts[cid].append((float(lat), float(lon), timezone.localtime(ts).date()))
    mes = {cid: [x for x in v if x[2] >= hoje-dt.timedelta(days=30)] for cid, v in pts.items()}
    for cid, v in mes.items():
        if v:
            cent[cid] = (meio([x[0] for x in v]), meio([x[1] for x in v]))
    for pk, c in cs.items():
        time[c.posto_id].append(pk)

    def juiz(pk, posto):
        v, (clat, clon) = mes[pk], cent[pk]
        disp = meio([_hav(clat, clon, x[0], x[1]) for x in v])
        outros = sorted((longe(clat, clon, p), p.pk, p) for p in postos if p.pk != posto.pk)
        cols = [x for x in time[posto.pk] if x in cent]
        juntos = [x for x in cols if _hav(clat, clon, *cent[x]) <= 150]
        r, _ = classificar_evidencia(n=len(v), dispersao=disp, dist_atual=longe(clat, clon, posto), raio_atual=raio_do_posto(posto), dist_proximo=outros[0][0], raio_proximo=raio_do_posto(outros[0][2]), frac_colegas_mesmo_ponto=len(juntos)/len(cols) if cols else 0.0, colegas_no_ponto=len(juntos))
        return r, outros[0][2]

    grupos, acoes, cruzado, lista = Counter(), Counter(), Counter(), []
    anteriores = feriados = 0
    for pk in alvo:
        c, e, certo = cs[pk], vinc[pk], None
        v, r, acao = mes.get(pk, []), 'poucas batidas no mes', 'fora'
        if len(v) >= 10:
            rf = juiz(pk, c.posto) if tem(c.posto) else ('sem_posto', None)
            rv = juiz(pk, e.posto) if tem(e.posto) else ('sem_coordenada', None)
            if rf[0] == rv[0] == 'ok':
                r, certo, acao = 'nos dois, vizinhos', c.posto, 'escala'
            elif rf[0] == 'ok':
                r, certo, acao = 'FICHA certa', c.posto, 'escala'
            elif rv[0] == 'ok':
                r, certo, acao = 'ESCALA certa', e.posto, 'ficha'
            elif 'coordenada_errada' in (rf[0], rv[0]):
                r = 'pino do posto errado'
            elif 'vinculo_divergente' in (rf[0], rv[0]):
                r, certo, acao = 'OUTRO posto', rf[1] if rf[0] == 'vinculo_divergente' else rv[1], 'ambos'
            elif 'itinerante' in (rf[0], rv[0]):
                r = 'circula entre lugares'
            else:
                r = 'lugar sem posto cadastrado'
        la = [x[2] for x in pts[pk] if certo and longe(x[0], x[1], certo) <= raio_do_posto(certo)]
        desde = min(la, default=None)
        n30 = sum(d >= hoje-dt.timedelta(days=30) for d in la)
        data = max(PISO, desde) if desde else None
        motivo = [r] if acao == 'fora' else []
        if pk == 398: motivo.append('exclusao expressa 398')
        if certo and certo.empresa_id != c.empresa_id: motivo.append('troca empresa')
        if r == 'OUTRO posto' and n30 < 20: motivo.append('menos de 20 batidas la')
        if certo and not desde: motivo.append('sem primeira batida observada la')
        if motivo: acao = 'fora'
        me = bool(certo and marca(certo) != marca(e.posto))
        mf = bool(certo and marca(certo) != marca(c.posto))
        modo = ('só troca' if e.data_inicio >= data else 'parte') if data else '-'
        atual = vinculo_do_dia_carregado(c, data-UM) if data else None
        folga31 = bool(data and atual and FolgaDia.objects.filter(escala_colaborador=atual, calendario_origem__isnull=True, data__range=(data-dt.timedelta(days=31), data+dt.timedelta(days=31))).exists())
        futuros = sum(tem_vigencia_declarada(x) for x in c.escalas.filter(data_inicio__gte=data)) if data else 0
        ant = feriados_anteriores(c, certo, desde) if certo else 0
        grupos[r] += 1
        acoes[acao] += 1
        cruzado[(r, acao)] += 1
        anteriores += ant
        feriados += acao != 'fora' and (me or mf)
        print(pk, c.matricula_hasner, r, acao, 'ficha', c.posto_id, 'escala', e.posto_id, 'certo', certo.pk if certo else None, 'data', data, 'primeira90', desde, 'batidas30', n30, modo, 'feriado_escala', me, 'feriado_ficha', mf, 'feriados_anteriores_potenciais', ant, 'folga31', folga31, 'vinculos_desde', futuros, 'janela', janela_fechamento(1, 2027, c.empresa), 'motivo', ', '.join(motivo))
        if acao != 'fora':
            lista.append(dict(cid=pk, ec=e.pk, empresa=c.empresa_id, ficha_de=c.posto_id or 0, escala_de=e.posto_id, certo=certo.pk, data=data.isoformat(), inicio_ec=e.data_inicio.isoformat(), acao=acao))
    assert sum(grupos.values()) == sum(acoes.values()) == len(alvo)
    print('TOTAL', len(alvo), 'aval', 71, 'hoje', hoje, 'grupos', dict(grupos), 'acoes', dict(acoes), 'cruzado', dict(cruzado), 'muda_feriado_elegiveis', feriados, 'feriados_anteriores_potenciais', anteriores)
    print('LISTA_JSON', json.dumps(lista, ensure_ascii=True))

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    main()
```

**Leitura da data.** A primeira batida é a primeira evidência encontrada dentro dos 90 dias. Se ela for anterior a 21/12, a data proposta será 21/12. Uma presença anterior à própria janela permanece [nao verificado]. O programa também conta possíveis divergências de calendário ou chave de feriado anteriores ao corte, usando o vínculo que respondia pelo dia. [app/core/feriados.py:135] [app/colaboradores/services/feriado_do_posto.py:194]

O número original de 18 pessoas com mudança de feriado não é necessariamente o resultado da lista ampliada, que inclui os postos vizinhos e a comparação pelo lado da ficha. [nao verificado]

## 2. `dinheiro.py`

Colar o conteúdo de `LISTA_JSON` no literal `LISTA`. O programa utiliza a mesma função invocada pela emissão da folha, calcula também os eventos destinados ao TXT e desfaz cada ensaio individual e a transação externa. [app/folha/views.py:259] [app/folha/export.py:449] [app/config/settings/sombra.py:29]

```python
LISTA = []  # Colar aqui a lista produzida por lista.py.

import datetime as dt
from collections import Counter, defaultdict
from decimal import Decimal
from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from freezegun import freeze_time
from colaboradores.models import Colaborador, Posto
from colaboradores.services.vinculo import levar_vinculo_para_posto
from colaboradores.services.colaborador import salvar_inteiro
from colaboradores.services.historico_vinculo import registrar_mudanca
from chamados.models import PerguntaDisputa
from escala.models import EscalaColaborador
from folha.export import (
    travar_entrega, EntregaNaoTravada, classificar_export,
    eventos_do_fechamento_da_competencia,
)
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, GUARDA_COMPETENCIA
from ponto.catalogo.ausencias import invalidar_cache

MES, ANO = 1, 2027
PISO = dt.date(2026, 12, 21)

def conta(cid, empresa, agora):
    invalidar_cache()
    f = recalcular_fechamento_mes(
        MES, ANO, empresa_id=empresa, colaborador_ids=[cid],
        somente_leitura=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).get(cid)
    if f is None:
        raise RuntimeError('sem fechamento calculado')
    valores = {}
    for campo in f._meta.concrete_fields:
        k = campo.name
        if k.startswith(('horas_', 'minutos_')) or k == 'saldo_banco_horas':
            v = getattr(f, k)
            fator = 1 if k.startswith('minutos_') else 60
            valores[k] = None if v is None else Decimal(str(v)) * fator
    for evento, v in eventos_do_fechamento_da_competencia(f):
        valores['evento.' + evento] = Decimal(round(float(v) * 100)) * Decimal('0.6')
    gravados = dict(FechamentoMensal.objects.filter(
        colaborador_id=cid, mes=MES, ano=ANO
    ).values_list('colaborador_id', 'turnos_abertos'))
    item = classificar_export(f.colaborador.empresa, MES, ANO,
                             fechamentos=[f], abertos_gravados=gravados)[0]
    return valores, (item['status'], item['motivo'])

def verificar(r, c, p, inicio):
    e = EscalaColaborador.objects.filter(colaborador=c, ativa=True).order_by('data_inicio').last()
    if (c.pk == 398 or c.situacao != 'ativo' or not p.ativo
            or inicio < PISO or c.empresa_id != p.empresa_id
            or c.empresa_id != r['empresa'] or (c.posto_id or 0) != r['ficha_de']
            or e is None or e.pk != r['ec'] or e.posto_id != r['escala_de']
            or e.data_inicio.isoformat() != r['inicio_ec']):
        raise ValueError('Cadastro divergiu da lista ou pessoa excluída.')
    if r['acao'] not in ('escala', 'ficha', 'ambos'):
        raise ValueError('Ação inválida.')
    if r['acao'] == 'escala' and c.posto_id != p.pk:
        raise ValueError('Destino diverge da ficha.')
    if r['acao'] == 'ficha' and e.posto_id != p.pk:
        raise ValueError('Destino diverge da escala.')

def main():
    assert settings.SETTINGS_MODULE == 'config.settings.sombra'
    assert connection.schema_name == 'juliani'
    assert connection.get_autocommit()
    assert (MES, ANO) not in GUARDA_COMPETENCIA
    with connection.cursor() as cur:
        cur.execute('SELECT current_database()')
        assert cur.fetchone()[0] == 'sombra'
    assert len({r['cid'] for r in LISTA}) == len(LISTA)
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    soma, desconhecidos, n = defaultdict(Decimal), Counter(), Counter()
    with freeze_time(agora), transaction.atomic():
        for r in sorted(LISTA, key=lambda x: x['cid']):
            cid, c = r['cid'], None
            try:
                with transaction.atomic():
                    inicio = dt.date.fromisoformat(r['data'])
                    p = Posto.objects.get(pk=r['certo'])
                    travar_entrega(r['empresa'])
                    PerguntaDisputa.trava_na_ordem(cid)
                    c = Colaborador.objects.get(pk=cid)
                    verificar(r, c, p, inicio)
                    antes, txt_a = conta(cid, c.empresa_id, agora)
                    levar_vinculo_para_posto(c, p, inicio, hoje=hoje, autor=None)
                    if r['acao'] in ('ficha', 'ambos'):
                        anterior = c.posto
                        c.posto = p
                        salvar_inteiro(c, 'posto')
                        registrar_mudanca(c, 'posto', str(anterior or '-'), str(p),
                                          hoje, posto=p, motivo='transferencia')
                    depois, txt_b = conta(cid, c.empresa_id, agora)
                    transaction.set_rollback(True)
                mudou = txt_a != txt_b
                for campo in sorted(antes.keys() | depois.keys()):
                    a, b = antes.get(campo), depois.get(campo)
                    if a == b:
                        continue
                    mudou = True
                    delta = b - a if a is not None and b is not None else None
                    print(cid, campo, 'antes_min', a, 'depois_min', b, 'delta_min', delta)
                    if delta is None:
                        desconhecidos[campo] += 1
                    else:
                        soma[campo] += delta
                if txt_a != txt_b:
                    print(cid, 'classificacao_TXT', txt_a, '->', txt_b)
                n['mudou' if mudou else 'sem_delta'] += 1
            except (ValueError, EntregaNaoTravada) as exc:
                frase = str(exc)
                if c:
                    for segredo in (c.nome, c.cpf):
                        if segredo:
                            frase = frase.replace(segredo, '[oculto]')
                print(cid, 'RECUSA', frase)
                n['recusa'] += 1
            except Exception as exc:
                print(cid, 'FALHA', type(exc).__name__)
                n['falha'] += 1
        transaction.set_rollback(True)
    for k in sorted(soma.keys() | desconhecidos.keys()):
        print('SOMA', k, 'delta_min_conhecido', soma.get(k, 0),
              'deltas_desconhecidos', desconhecidos[k])
    print('TOTAL', len(LISTA), dict(n), 'hoje', hoje)

main()
```

### Qual é a conta que paga?

`recalcular_fechamento_mes`, com `somente_leitura=True` e `retornar_objeto=True`. A emissão do TXT utiliza o resultado dessa função para classificar os colaboradores e montar as rubricas. [app/folha/views.py:259] [app/folha/views.py:314]

- Cada chamada recarrega as células, os feriados e os vínculos. O objeto mensal é reconstruído e seus campos calculados são sobrescritos. Assim, a segunda chamada enxerga as escritas da própria transação. [app/ponto/services/fechamento.py:840] [app/ponto/services/fechamento.py:849] [app/ponto/services/fechamento.py:910] [app/ponto/services/fechamento.py:1199]
- Os caches da última batida e da escala certa nascem dentro da apuração. O cache persistente do catálogo de ausências é invalidado explicitamente pelo programa. O memo de janela da folha guarda o início por empresa e competência. [app/ponto/services/fechamento.py:869] [app/ponto/services/fechamento.py:1242] [app/ponto/catalogo/ausencias.py:263] [app/folha/export.py:1275]
- A troca agenda efeitos posteriores ao commit, incluindo recálculo, rejunção e reavaliação de faltas. O rollback descarta esses callbacks. A medição é da conta imediatamente após a alteração cadastral e das células. O efeito financeiro eventual desses callbacks permanece [nao verificado]. [app/ponto/portas/celula.py:645] [app/ponto/portas/celula.py:659] [nao verificado]

Os campos mensais de horas são convertidos para minutos preservando a precisão disponível. A emissão fornece quantidades de horas centesimais e dias. O valor final em reais calculado pelo Domínio permanece [nao verificado]. [app/ponto/models.py:417] [app/ponto/models.py:437] [app/folha/export.py:38]

## 3. A função aceita 21/12 no passado?

**Sim, condicionalmente, tanto em 31/12/2026 quanto em 02/01/2027.** A função recebe `inicio` explicitamente e utiliza a véspera dele para encontrar o vínculo anterior. Pode encerrá-lo nessa véspera e criar o sucessor com início em 21/12. [app/colaboradores/services/vinculo.py:1238] [app/colaboradores/services/vinculo.py:1261] [app/colaboradores/services/vinculo.py:1272]

| Situação | Comportamento | Fonte |
|---|---|---|
| Dia anterior a 21/12 | Permanece fora do alcance da troca | app/colaboradores/services/vinculo.py:1253 |
| Célula editada à mão | Preserva o conteúdo e altera a geradora e o identificador do vínculo no DNA | app/ponto/portas/celula.py:371 |
| Célula gerada já vivida | Pode ter trabalho, DNA e geradora reescritos | app/ponto/portas/celula.py:374 |
| Célula futura | Também desfaz o julgamento anterior | app/ponto/portas/celula.py:383 |
| Competência entregue | Recusa a troca inteira | app/colaboradores/services/vinculo.py:1259 |
| Folga manual próxima | Pode recusar a troca inteira | app/escala/folgas.py:767 |

Com `hoje=02/01`, os dias 01/01 e 02/01 já recebem o tratamento de dias vividos. Com `hoje=31/12`, recebem o tratamento de futuras. [app/ponto/portas/celula.py:383]

A guarda da competência entregue contempla também holerite publicado. [app/folha/export.py:772] [nao verificado]

## 4. Janeiro começa em 21/12?

Começa em **21/12/2026 e termina em 20/01/2027 se o corte da empresa for 21**. Esse é o default do modelo. O fechamento consulta o corte efetivo de cada empresa. [app/colaboradores/models.py:46] [app/ponto/janelas.py:22] [app/ponto/janelas.py:66] [app/ponto/services/fechamento.py:875]

O valor efetivamente cadastrado nas empresas 2, 3 e 4 está [nao verificado]. Por isso a lista imprime a janela de cada pessoa.

## 5. O que Ronald precisa saber antes do aval

- **Folgas manuais podem impedir a correção.** A coluna `folga31` antecipa uma das recusas da porta. [app/escala/folgas.py:767]
- **A troca alcança todos os vínculos com vigência declarada que começam desde a data indicada.** Isso inclui vínculos posteriores ao escolhido pela sonda. Até uma ação classificada como `ficha` pode alcançar outros vínculos. [app/colaboradores/services/vinculo.py:1244] [app/colaboradores/services/vinculo.py:1274]
- **O dinheiro pode mudar por outros motivos além do feriado.** A praça participa da resolução da convenção coletiva, e o posto pode determinar a carga semanal aplicável. [app/core/regua_cct.py:378] [app/core/regua_cct.py:390] [app/core/regua_cct.py:418]

Esses três pontos justificam apresentar a lista fechada junto com o resultado individual da sombra antes da autorização de gravação. As identidades dos 71, as recusas efetivas e os valores financeiros continuam [nao verificado].

## 31/12 08:04 · sessao b6e40b4a650f · - · - · origem=Ronald (tmux)

NC4 e AP20 conferidos e blocos de medição encaminhados ao agente principal.

- NC4 1/3: condição literal e guarda ato × projeção confirmadas. `app/chamados/management/commands/validar_classe_a.py:39-42,81`.
- NC4 2/3: a diferença de ordenação antecede o limite global de 200 perguntas. `app/api/views_mensageria.py:558`, `app/chamados/juizes.py:2002`, `mensageria/nucleo/ferramentas.py:198-218`.
- NC4 3/3: o chat conta todos os elegíveis, enquanto o juiz limita o lote. `mensageria/nucleo/ferramentas.py:1533,1542`, `app/chamados/services/validacao.py:1603-1608`.
- AP20: condição literal confirmada. A guarda de resposta é pura. `app/api/views.py:2517-2520`, `app/chamados/services/disputa_emissao.py:1610-1639`.

A leitura encontrou uma chamada indireta a `get_or_create` pelo juiz da tranca. O contexto oficial `tranca_em_lote`, alimentado por consulta somente leitura do usuário de sistema, evita esse caminho. `app/core/utils.py:19`, `app/chamados/juizes.py:1347-1373,1430-1436`.

Tempo e números produtivos [nao verificado].

## 31/12 08:03 · sessao 4f423019b7c2 · - · - · origem=Ronald (tmux)

- **HL31** — condição e linha exatas em `app/holerite/views.py:1080`. A gaveta usa `_filtrar_universal`, que inclui os estados do grupo sem ciência em `app/holerite/matriz.py:379-380`.
- **HL07** — condições e linhas exatas em `app/holerite/views.py:299,306-307` e `app/holerite/matriz.py:262,265`. A atribuição das pessoas pode ser feita em lote e conferida contra a agregação do juiz real em `matriz.py:154-160`. Os dois lugares produzem o mesmo conjunto divergente.
- **HL27** — a medida da prova persistente pode usar `entrega_comprovada` com sessão vazia e restringir titulares com conta, conforme `app/holerite/views.py:1491-1508`, `app/colaboradores/models.py:353` e `app/templates/holerite/meus.html:26-35`. Histórico de cliques [nao verificado].
- **FE08 tela** — condição e linha exatas em `app/templates/ferias/saldo.html:70`. O juiz puro recebe a data de hoje em `app/ferias/models.py:342-343`.
- **FE07** — o juiz real pode ser chamado sobre os estados carregados em lote, preservando a interface de `exclude().exists()`, conforme `app/ferias/models.py:247-248`. A outra condição consta de `app/ferias/services.py:889-890`.
- **FE25** — `vencendo` é puro e usa somente os campos do período em `app/ferias/models.py:99-106,220-222,257-263`. A condição da lista está em `app/ferias/views.py:65`.

As três amostras da primeira leitura conferidas, HL31, HL07 1/2 e FE08 tela, têm condições literais e coordenadas corretas. Código dos blocos enviado ao agente principal. Execução em produção [nao verificado].

## 31/12 08:03 · sessao b843c8254cf0 · - · - · origem=Ronald (tmux)

Parte A concluída. Sugiro 11 lugares já curados e AP28 ainda refazendo a conta.

AP28 tem divergência demonstrável para código contendo apenas espaços. O juiz `pendencias_do_colaborador` detecta ausência após `strip()`, enquanto o contador da API reconhece somente nulo ou vazio literal. `app/colaboradores/services/cadastro.py:26-30,49-50,84-97`, `app/api/views_mensageria.py:1292-1297`.

CO45/1 exige ressalva sobre a intenção do CSV. O botão está dentro do formulário dos filtros e transmite apenas mês e ano. A intenção de exportar a tabela filtrada permanece [nao verificado]. `app/templates/colaboradores/beneficios_lista.html:24-60`.

Com a classificação sugerida, são 35 fichas e 55 lugares, dos quais 34 ainda refazem, 14 já curados e 7 duplicados. A conta resulta dos anexos fornecidos, cuja numeração física permanece [nao verificado].

Todas as provas e detalhes de implementação foram encaminhados ao agente principal. Nenhum arquivo foi alterado. [nao verificado] quanto ao hash Git.

## 31/12 08:03 · sessao 4365a002e9ad · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar brief e abrir construtor | onde: app/docs/LEIS.md:117

- O corte Ronald escolhe exatamente a opção (a) oferecida na pergunta. (anexos x_1:1 e x_2:1)
- Fatia 4: a causa única respeita a autoridade da juíza da escala. (app/escala/alimentacao.py:299-306)
- Fatia 3: a segunda permissão nominal foi autorizada expressamente, preservando o predicado da L-097 e a rejeição de leitores adicionais. (anexo x_2:1; app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549-557)
- O teto conjunto de 5 linhas de produto, 20 de teste e uma volta corresponde ao aval. (anexo x_1:1) [nao verificado]
- A sequência 5, 6 e 7 corresponde à opção escolhida, mantidas as condições de abertura do segundo bloco. (anexos x_1:1 e x_3:7)
- O rito proposto respeita a L-110, a mão única e os portões de pouso. (app/docs/LEIS.md:138; app/docs/CORTES.md:3901-3908; .claude/skills/raias-e-pouso/SKILL.md:17-19)
- Observação 1 — A prova do dinheiro inclui a mesma hora nas duas rodadas e a medida de desempenho da batida e do recálculo. (app/docs/CORTES.md:3902)
- Observação 2 — Os avais mais recentes foram conferidos pelo texto fornecido. Seu registro na cópia está [nao verificado].
- Observação 3 — Código final das fatias, contagem efetiva do diff, plantios, suíte e igualdade financeira [nao verificado]. [nao verificado]

## 31/12 07:59 · sessao e5e50d000649 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: consolidar os destinos e medir os casos divergentes | onde: app/docs/RELATO.md:4523

**24 lugares nas 14 fichas solicitadas, mais 1 da NK30.** A contagem considera os sítios R dos laudos antigos. `x_4_p0_c15.md:142,153,156,161,163,166-168,178,180,182-183,186,188-189`.

Os anexos foram fornecidos no corpo do pedido. A numeração de suas linhas foi reconstruída pela sequência das tabelas [nao verificado] quanto à numeração física. As referências ao código correspondem à cópia examinada.

**Sonda:** o material fornecido contém laudos anteriores, mas faltam os registros cadastrais necessários para contar pessoas e dias nas competências 12/2026 e 01/2027. As medidas produtivas permanecem [nao verificado]. Os casos abaixo são contraprovas sintéticas derivadas do código.

## Mapa dos lugares

| Ficha e quantidade histórica | Lugar atual e destino | Juiz, tela e pagamento | Caso e condição para a sonda | Dona e tamanho estimado |
|---|---|---|---|---|
| NC4 — 1/3. `x_4:182` | **AINDA REFAZ**. `app/chamados/management/commands/validar_classe_a.py:41` | `classe_do_lote`, `app/chamados/services/validacao.py:1502-1545`. Comando que valida respostas após trava e pode repercutir na apuração. `validar_classe_a.py:124-133` | Resposta do tipo escolha, afirmativa, com projeção de ato. O juiz genérico dá A e o específico do lote dá C. Condições `c = classificar_resposta_validacao(q)` e `if k == CLASSE_A:` em `validar_classe_a.py:41,81`. Pessoas e dias. Faltam perguntas, respostas e projeções. | Sem dona localizada [nao verificado]. 5–10 linhas estimadas. |
| FE09 — 1/1. `x_4:142` | **AINDA REFAZ**. `app/ferias/services.py:695-696` | `AgendamentoFerias.pode_cancelar_admin` e `pode_corrigir_concluida`, `app/ferias/models.py:346-357`. Tela de férias, correção administrativa, com efeito sobre reserva e ausências. `app/templates/ferias/_secao_colab.html:161-163`, `app/ferias/services.py:697-706`. Efeito indireto na folha, `app/folha/export.py:268-275`. | Agendamento concluído de 01/12/2026 a 15/12/2026 passa pela guarda da tela. Antes da trava, uma correção concorrente muda as datas para janeiro e o estado para agendado. A porta ainda admite o cancelamento. `recusa = AgendamentoFerias.RECUSA_ESCRITA if permitir_concluido else AgendamentoFerias.RECUSA_CANCELAMENTO`, `services.py:695`. A união das duas guardas dá igual nos quatro estados válidos. A divergência está na rota específica sob concorrência. `app/ferias/views.py:439-452,533-542`, `app/ferias/services.py:724-746`. Pessoas e dias. Faltam estados e sequência dos atos. | FERIAS-2X-FILA, `app/docs/BACKLOG.md:2584`. 3–6 linhas estimadas [nao verificado]. |
| NK25 — 1/1. `x_4:183` | **AINDA REFAZ**. `app/folha/pdf_export.py:86-101` | `_catalogo_inequivoco`, `app/folha/rubricas.py:11-14`. PDF do histórico de exportações e da folha. `app/folha/views.py:961-979`. PDF informativo. Utilização externa do TXT [nao verificado]. | Código 270 com descrições distintas A e B, rubrica ativa sem FK e uma linha no TXT com esse código. O juiz recusa a associação, mas o PDF escolhe uma descrição. `if r.catalogo_id:` e `return _cat.get(str(r.codigo_fopag).strip().lstrip('0') or '0', '')`, `pdf_export.py:91,93`. Pessoas. Faltam catálogo, associações e linhas do TXT. | Sem dona localizada [nao verificado]. 5–12 linhas estimadas. |
| NK31 — 1/1. `x_4:189` | **AINDA REFAZ**. `app/core/services/aplicacao_convencao.py:51-64` | `_aplicacao_vigente`, `app/core/regua_cct.py:237-281`. Configurações de aplicações de convenção, `app/templates/core/config/aplicacoes.html:67-71,84`. Tela informativa de cadastro. A apuração utiliza a régua em `regua_cct.py:404-432`. | Duas aplicações ativas de convenções distintas na mesma empresa e praça. Uma vigente em dezembro e janeiro e outra vencida em 30/11/2026. A tela acusa empate e o juiz encontra uma aplicação vigente. `if not linha.ativo:` e `return {k: v for k, v in por_nivel.items() if len(v) > 1}`, `aplicacao_convencao.py:61,64`. Pessoas. Faltam aplicações e vínculos. A competência de referência da tela também está indefinida. | EMPATES-SEM-VIGENCIA, `app/docs/BACKLOG.md:1830`. 8–15 linhas após definição da referência [nao verificado]. |
| FE25 — 1/1. `x_4:153` | **AINDA REFAZ**. `app/ferias/views.py:65-75` | `vencendo`, `app/ferias/models.py:257-263`, que consulta `status_de_periodo`, `:99-106`. Lista e PDF de férias. `app/relatorios/services.py:312-321`, `app/templates/ferias/lista.html:63-70`. Informativos. | Em 31/12/2026, período com estado gravado adquirido, saldo 30 e limite de concessão em 29/12/2026. A lista inclui, o juiz considera vencido. `qs = qs.filter(status='adquirido', data_limite_concessao__lte=hoje + timedelta(days=60))`, `views.py:65`. Há também diferença de posto entre lista e PDF, pois o botão encaminha empresa e situação. Pessoas. Faltam períodos, saldos, estados e postos. | Sem dona da lista localizada [nao verificado]. 3–5 linhas estimadas. |
| IN06 — 1/1. `x_4:166` | **AINDA REFAZ**. `app/templates/inteligencia/index.html:255` | `_filtros`, `app/inteligencia/views.py:48-67`. Painel Inteligência, detalhes e PDF. `index.html:255-272`. Informativos. | Período personalizado de 01/12 a 10/12/2026, com ausência em 15/12/2026. Painel respeita a data final escolhida e o detalhe recebe 31/12. Condição literal `&data_fim={{ hoje\|date:"Y-m-d" }}`, `index.html:255`. O filtro de ausências usa `Ausencia.objects.filter(data__gte=data_inicio, data__lte=data_fim)`, `views.py:88,256`. Pessoas e dias. Faltam consultas realizadas e ausências. | Sem dona localizada [nao verificado]. 4 linhas estimadas entre contexto e template. |
| NC4 — 2/3. `x_4:182` | **AINDA REFAZ**. `mensageria/nucleo/ferramentas.py:198-218` | `fila_validar_classificada`, `app/chamados/services/validacao.py:1583-1608`. Proposta intermediária da IA. A porta atual recompõe os refs canônicos antes de apresentar e assinar o lote. `app/core/views_ia.py:137-162,195-200`. | 201 perguntas A, com ordem de resposta diferente da ordem dos dias de evento. A seleção dos primeiros 200 pode diferir. `if classe == 'a_obvio':`, `if ref is not None and ref not in refs:` e `'refs': refs[:TETO_LOTE],`, `ferramentas.py:198,200,218`. Pessoas e dias. A divergência do JSON intermediário é demonstrável. Divergência efetiva após a porta atual [nao verificado]. | Sem dona localizada [nao verificado]. 10–25 linhas estimadas. |
| NC4 — 3/3. `x_4:182` | **AINDA REFAZ**. `mensageria/nucleo/ferramentas.py:1533` | `fila_validar_classificada`, `app/chamados/services/validacao.py:1583-1608`. Chat informa quantidade validável, Central apresenta o lote limitado. `app/chamados/views_cobrar.py:397-414,464-472`. | 201 respostas A no mesmo universo. Chat informa 201 elegíveis e a prévia do lote contém 200. `a = [i for i in itens if i.get('classe') == 'a_obvio']` e `'elegiveis': len(a), 'lote': _rot(a),`, `ferramentas.py:1533,1542`. Pessoas e dias. Faltam respostas e recortes por operador. | Sem dona localizada [nao verificado]. 5–15 linhas estimadas. |
| IN07 — 1/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:168` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:979-985`. Cartão de custo VT, `app/templates/inteligencia/index.html:207`. Estimativa informativa. | Passagem R$ 0,10, três viagens e 22 dias úteis. Juiz Decimal = 6,60. Fórmula float = 6,600000000000001. `sum(float(lt.valor_passagem) * lt.viagens_dia * dias_uteis for lt in qs_lt)`, `views.py:168`. Pessoas. Faltam linhas de transporte e valores. Diferença monetária após formatação do cartão [nao verificado]. | Sem dona localizada [nao verificado]. 1 linha no sítio e limpeza compartilhada de até 4 linhas estimadas. |
| IN07 — 2/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:475` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:979-985`. Detalhe do custo VT, `app/inteligencia/views.py:475-481`. Informativo. | Mesmo cadastro da linha anterior. `custo = float(lt.valor_passagem) * lt.viagens_dia * dias_uteis`, `views.py:475`. Divergência numérica bruta. Exibição em duas casas decimais, `:481`. Pessoas. Faltam linhas e valores. | Sem dona localizada [nao verificado]. 1 linha no sítio, com limpeza compartilhada. |
| H15 — 1/2. `x_4:178` | **AINDA REFAZ**. `app/ponto/management/commands/gerar_celulas.py:128` | `TipoEscala.extra_declarada_do_dia`, `app/escala/models.py:376-390`. Congela DNA da célula. Consumido pelo espelho, `app/ponto/services/espelho.py:750-763`, e pela apuração da HE, `app/ponto/motor_calculo_v2.py:1916-1923`. | **Hoje dá igual sempre**, para uma escala válida e o mesmo dia de trabalho. `_ex_a = int(getattr(te, 'he_extra_antes_min', 0) or 0)`, `gerar_celulas.py:128`, equivale à primeira posição do retorno em `escala/models.py:390`. Pessoas e dias. Nenhum caso divergente demonstrado. | TIPO-DNA-9-CHAVES, cruzamento pelo arquivo, `app/docs/BACKLOG.md:2900`. 2 linhas conjuntamente com o lugar seguinte, estimativa [nao verificado]. |
| H15 — 2/2. `x_4:178` | **AINDA REFAZ**. `app/ponto/management/commands/gerar_celulas.py:129` | Mesmo juiz, `app/escala/models.py:376-390`. DNA gravado em `app/ponto/portas/celula.py:1691-1704`. Também consumido pelo calendário, `app/colaboradores/services/calendario.py:646-654`. | **Hoje dá igual sempre** para o mesmo domínio. `_ex_d = int(getattr(te, 'he_extra_depois_min', 0) or 0)`, `gerar_celulas.py:129`, equivale à segunda posição do retorno em `escala/models.py:390`. Pessoas e dias. Nenhum caso divergente demonstrado. | TIPO-DNA-9-CHAVES, `app/docs/BACKLOG.md:2900`. Mesmas 2 linhas conjuntas da H15. |
| NE2 — 1/1. `x_4:180` | **AINDA REFAZ**. `app/escala/services/fase_na_tela.py:25` | `EscalaColaborador.recusa_ancora_futura`, `app/escala/models.py:1205,1229-1239`. Assistente de fase mostra início de turno proposto, `app/templates/colaboradores/partials/_fase_12x36.html:20,27-29`. Tela de cadastro. | **Hoje dá igual sempre** para as mesmas datas válidas. `return max(hoje, data_inicio) if data_inicio else hoje`, `fase_na_tela.py:25`, reproduz literalmente o teto em `escala/models.py:1233`. Pessoas e datas. Nenhum caso divergente demonstrado. | Sem dona. JUIZ-UNICO-DA-ANCORA fechada em `app/docs/BACKLOG.md:1168`. Wizard pousado, `app/docs/RELATO.md:16465`. Uma expressão duplicada. Tamanho integral [nao verificado]. |
| PA10 — 1/1. `x_4:161` | **AINDA REFAZ**. `app/pautas/views.py:58` | `cancelar`, `app/pautas/services.py:322-339`. Botão de cancelar pauta, `app/templates/core/_copiloto.html:433-440`. Informativo quanto ao pagamento. | **Hoje dá igual sempre** no universo oferecido. `d['pode_cancelar'] = not p.feito_em`, `views.py:58`. A listagem já contém somente pautas próprias e não canceladas, `services.py:368-370`, `app/pautas/models.py:60-64`. Pessoas associadas às pautas [nao verificado]. | Sem dona localizada [nao verificado]. 2–4 linhas estimadas. |
| IN07 — 3/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:175-176` | Dois respondedores reais, `index` e `api_financeiro`, `views.py:71,460`. Cartão VA e detalhe informativos. `app/templates/inteligencia/index.html:210-216`. Autoridade exclusiva do custo VA [nao verificado]. | **Hoje dá igual sempre** para mesma empresa, mês e fotografia cadastral. `ativos = qs_colab.filter(situacao='ativo', empresa=va.empresa).count()` e `custo_va += float(va.valor_mensal) * ativos`, `views.py:175-176`. O outro lugar aplica os mesmos filtros. Pessoas. | Sem dona localizada [nao verificado]. 2 linhas de fórmula no lugar. Tamanho integral [nao verificado]. |
| IN07 — 4/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:495-496` | Respondedor correspondente `index`, `views.py:170-176`. Detalhe VA, `views.py:487-505`. Informativo. Autoridade exclusiva [nao verificado]. | **Hoje dá igual sempre** no mesmo universo. `ativos = Colaborador.objects.filter(situacao='ativo', empresa=va.empresa).count()` e `custo = float(va.valor_mensal) * ativos`, `views.py:495-496`. Ambos restringem situação ativa e empresa. Pessoas. | Sem dona localizada [nao verificado]. 2 linhas de fórmula. Tamanho integral [nao verificado]. |
| IN08 — 1/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:132-142` | `fechamentos_da_competencia_corrente`, `app/ponto/janelas.py:117-133`, responde pelo universo. `index` e `exportar_pdf` respondem pelos totais. Painel Jornada e PDF informativos. `app/inteligencia/views.py:536-553`. | **Hoje dá igual sempre** quanto à soma de inconsistências, na mesma janela e fotografia. Ambos usam `total_inconsistencias=Sum('inconsistencias')`. `views.py:132-137,536-553`. Pessoas. Autoridade exclusiva do total [nao verificado]. | Sem dona. Registros livres TELA-72 a TELA-74, `app/docs/BACKLOG.md:3232-3234`. Tamanho integral [nao verificado]. |
| IN08 — 2/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:403` | `index`, `views.py:142`, responde pelo alerta. Ambos consultam `fechamentos_da_competencia_corrente`. Cartão e modal Jornada, `app/templates/inteligencia/index.html:191-193`. Informativos. | **Hoje dá igual sempre** no mesmo recorte. `qs_fech = fechamentos_da_competencia_corrente(hoje, empresa_id, horas_extras__gt=10)`, `views.py:403`; painel usa `qs_fech.filter(horas_extras__gt=10).count()`, `:142`. Pessoas. Nenhum caso divergente demonstrado. | Sem dona, `app/docs/BACKLOG.md:3232-3234`. 2–6 linhas estimadas [nao verificado]. |
| IN08 — 4/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:536-553` | `index`, `views.py:132-141`, responde pelo mesmo total. PDF executivo, `views.py:602-606,656-659`. Informativo. | **Hoje dá igual sempre** para as inconsistências no mesmo recorte. Ambos somam o campo gravado com `Sum('inconsistencias')`, `views.py:132-137,536-553`. Pessoas. Autoridade exclusiva da composição [nao verificado]. | Sem dona, `app/docs/BACKLOG.md:3233`. Tamanho integral [nao verificado]. |
| CF02 — 1/1. `x_4:163` | **AINDA REFAZ**. `app/config/crons.py:2106-2119` | `corrente`, `app/config/crons.py:1989-2033`. Ensaio da sombra, publicado em `/sombra/bloco.txt`, `bin/sombra.sh:472-480`. Arquivo de conferência. | **Hoje dá igual a ordem relativa** dos 16 elos declarados. `app/config/crons.py:1677-1960,2106-2119`. Um catálogo com descendente do primeiro irmão declarado antes do segundo irmão distinguiria as travessias. `_fim = [x['minuto'] for x in out if x['cmd'] == _enc['gatilho']]`, `crons.py:2110`. Unidade elos. Contagem por pessoa ou dia inaplicável. | Sem dona localizada [nao verificado]. 10–15 linhas estimadas. |
| IN08 — 3/4. `x_4:168` | **JA CURADO**. `app/inteligencia/views.py:417-428` | Consulta diretamente o juiz da competência e seleciona o campo de DSR já lavrado. `app/ponto/janelas.py:117-133`, `app/ponto/services/fechamento.py:1382`, `app/ponto/models.py:471`. Commit específico da cura [nao verificado]. | — | — |
| PA03 — 1/2. `x_4:156` | **NAO DEU PARA DIZER**. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142` | Chama `recalcular_fechamento_mes`, `app/ponto/services/fechamento.py:654-658`, para IDs explícitos e competência entregue. A identidade da pergunta com o outro lugar permanece [nao verificado]. | — | — |
| PA03 — 2/2. `x_4:156` | **NAO DEU PARA DIZER**. `app/escala/folgas.py:1004-1077` | Chama o mesmo recálculo em `:1049-1053`, com universo das folgas editadas e guardas próprias. Equivalência entre universos e cura histórica [nao verificado]. | — | — |
| NK28 — 1/1. `x_4:186` | **NAO DEU PARA DIZER**. `app/folha/porta_export.py:1413-1417,1438-1443` | Hoje `bloco_do_estado` consulta `estado_da_porta`. O resultado de uma tentativa medida possui juiz próprio, `resultado_de`, `:1247-1264`. A identidade do R histórico permanece [nao verificado]. | — | — |
| NK30 — 1/1, somente copiada do censo. `x_2_censo_c03b.md:78` | **JA CURADO** no censo de 21/12. | Ambos os caminhos consultavam `apurar_por_fatia`. `app/ponto/services/fechamento.py:167-209,991-994`, `app/ponto/services/espelho.py:1223-1246`. O ramo sem vigência preservava o universo de batidas da tela por corte explícito. | — | — |

## Conta por destino

| Destino | 14 fichas solicitadas | NK30 copiada | Total |
|---|---:|---:|---:|
| AINDA REFAZ | 20 | 0 | 20 |
| JA CURADO | 1 | 1 | 2 |
| SAI COM O MOTOR NOVO | 0 | 0 | 0 |
| DUPLICADO DE outra ficha | 0 | 0 | 0 |
| FONTE PERDIDA | 0 | 0 | 0 |
| NAO DEU PARA DIZER | 3 | 0 | 3 |
| **Soma** | **24** | **1** | **25** |

Fonte da soma histórica e dos destinos: linhas individualizadas na tabela, `x_4_p0_c15.md:142-189` e `x_2_censo_c03b.md:78`.

**AVISO — cinco primeiros:** NC4 (comando de validação), FE09 (correção administrativa), NK25 (descrição de rubrica), NK31 (empate de convenções) e FE25 (lista de vencendo). São os primeiros cinco lugares da tabela, com contraprovas documentadas.

Nenhuma cura executada. Medição produtiva de pessoas, dias e valores das duas competências [nao verificado].

## 31/12 07:59 · sessao 52f31023b9b2 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: executar as provas de pouso | onde: app/docs/CORTES.md:3970

**1. Sim.** Identidade coletiva retirada, guarda geral aplicada aos três botões e cancelamento do Enter repetido preservado. `app/templates/core/partials/_supervisores_script.html:8,457–462,758–761`.

**2. Sim, pela guarda.** `detail=1` e `detail=0` passam nos três botões, respeitando as condições normais de gravação. Mouse, toque e teclado reais [nao verificado]. `app/templates/core/partials/_supervisores_script.html:341–344,457–462`.

**3. Sim.** Arrasto, Desfazer, escolha do supervisor e escolha do lado têm caminhos independentes da guarda. `app/templates/core/partials/_supervisores_script.html:453–456,472,508–539`.

**4. O teste morde.** Abre Curitiba, vincula Norte e, após liberar a releitura, dispara `detail=2` no primeiro botão de posto restante, Sul. Exige ausência de novo pedido e os dois donos corretos. Mesma posição na lista comprovada pelo código. Mesmas coordenadas físicas [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:865–877,901–902`.

**5. Sim, quanto às expectativas anteriores.** A negativa da praça migrou para o teste dos três botões. Permanecem as três gravações ordenadas, a deduplicação de Sul e as expectativas da fila. `app/core/tests/test_smoke_supervisao_campo.py:282–297,548–563,1521–1550`.

**6. Obra inteira.**

- Férias pelo juiz das datas, excluindo canceladas. Linha sem Habilitar, busca filtrada e recusa antes de criar ou reativar. `app/ferias/services.py:49–69`, `app/core/views_supervisao_campo.py:74–86,219–224`, `app/colaboradores/services/contas_setores.py:445–456`.
- Quem some deixa a escolha vazia. Clique e arrasto sem escolhido ficam protegidos. `app/templates/core/partials/_supervisores_script.html:34–36,341,513`, `app/core/tests/test_smoke_supervisao_campo.py:567–587`.
- A porta de postos conserva a conferência de elegibilidade e do dono anterior. `app/colaboradores/services/estrutura.py:320–331`.
- Criação com pessoa na mesma transação, superusuário obrigatório e conferência de código e revisão preservadas. `app/colaboradores/services/contas_setores.py:142–149,215–235,408–459`, `app/colaboradores/mixins.py:348–358`.

**7. Bloqueios encontrados na leitura: zero.** Regressão efetiva no ar, execução dos testes e comparação Git integral [nao verificado]. [nao verificado]

**Fila**

1. Cliques intencionais rápidos em botões vizinhos contados como repetidos. `app/templates/core/partials/_supervisores_script.html:458`.
2. Ativação involuntária com `detail=1` ou `0` sobre lista relida. `app/templates/core/partials/_supervisores_script.html:457–462`.
3. Enter segurado após recusa de pedido concorrente. `app/templates/core/partials/_supervisores_script.html:383–394,758–761`.
4. Cobertura dos limites civis de férias e sobreposição com afastamento. `app/core/tests/test_supervisao_campo.py:804–828`.
5. Prova do realce visual do arrasto sem escolhido. `app/core/tests/test_smoke_supervisao_campo.py:567–587`.

## 31/12 07:59 · sessao 57f2e5ef34ed · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: sondas de 12/2026 e 01/2027 | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61

**PIRAMIDE-VOLTA-3112-0750 — passo 1, leitura 31/12**

As 15 fichas atribuídas somam **19 lugares R históricos**. O censo de 21/12 acrescenta três lugares nas mesmas fichas, AP28 e FE08. As cinco fichas cuja disposição deve ser copiada somam outros oito lugares. `x_4_p0_c15.md:57,89,92-93,107,116,124-127,138-141,14,37,60,84-85,102`, `x_2_censo_c03b.md:32,54`.

Os números de linha dos anexos seguem a numeração do texto fornecido no pedido, pois os arquivos dos anexos estão ausentes na cópia.

## Mapa dos lugares

**Sonda:** as contagens produtivas de pessoas e dias nas competências 12/2026 e 01/2027 permanecem **não medidas**, pois o material fornecido não contém os registros cadastrais necessários. As identidades de predicados e os contraexemplos abaixo são provas de código.

Os tamanhos de conserto são estimativas de linhas de produto, todos [nao verificado] até eventual construção.

| Ficha / lugar histórico | Lugar de hoje / destino | Juiz, saída e pagamento | Caso para sonda e condição literal | Dona e tamanho |
|---|---|---|---|---|
| HL31 — 1/1. `x_4_p0_c15.md:14` | **AINDA REFAZ**. `exportar_filtro`, `app/holerite/views.py:1079-1080` | `_filtrar_universal`, `app/holerite/views.py:398-411`, consulta `aplicar`, `app/core/filtro.py:187-206`. CSV da célula de holerites, `views.py:1083-1100`. Pagamento pelo CSV [nao verificado]. | Recibo visto e não assinado, estado `lido`, filtro `sem_ciencia`: gaveta inclui 1, CSV inclui 0. Literal `alvo = [x for x in linhas if chip in ('todos', x['estado'])]`, `views.py:1080`. Unidade pessoas. Juiz de estado em `matriz.py:472-475`; conjunto em `matriz.py:379-380`. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 2–4 linhas. |
| HL07 — 1/2. `x_4_p0_c15.md:116` | **AINDA REFAZ**. `_pessoas_da_celula`, `app/holerite/views.py:262-307` | `matriz_holerites`, juiz histórico, `app/holerite/matriz.py:138-210`. Gaveta da célula, `app/holerite/views.py:435,501,510,534-545`. Saída informativa. | Pessoa com dois recibos na mesma empresa e competência, sequência 1 assinada e sequência 2 sem assinatura. Matriz conta 1 sem ciência, gaveta conta 0. Literais `h = desta[0] if desta else None`, `estado = mtz.estado_da_pessoa(empresa_id, desta, outras, h)` e `contagem[estado] += 1`, `views.py:299,306-307`. Unidade pessoas. Autoridade definitiva sobre múltiplas sequências [nao verificado]. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 10–20 linhas. |
| HL07 — 2/2. `x_4_p0_c15.md:116` | **AINDA REFAZ**. `resumo_entrega`, `app/holerite/matriz.py:262-265` | `matriz_holerites`, `matriz.py:154-160,203-207`. Barra Sem ciência, `app/holerite/views.py:75-78,152-154`. Saída informativa. | Mesmo cadastro do lugar anterior. Barra 0, matriz 1 sem ciência. Literais `estado = estado_da_pessoa(emp, meus, [], meus[0])` e `if estado in BADGE_ESTADOS[chave]:`, `matriz.py:262,265`. Unidade pessoas. Contar a pessoa uma única vez na união dos dois lugares. | Sem dona. `app/docs/BACKLOG.md:1829,3255`. 8–20 linhas. |
| HL27 — 1/1. `x_4_p0_c15.md:126` | **AINDA REFAZ**. `app/templates/holerite/meus.html:22-35,52-55` | `entrega_comprovada`, `app/holerite/views.py:1491-1508`. Botão Confirmar ciência, porta em `views.py:1531-1534`. Saída informativa e de oferta de ação. | Holerite sem assinatura, com visto já preenchido. O juiz permite ciência, mas a página abre com botão desabilitado. Literal `onclick="liberarCiencia({{ h.pk }})"` e `if (b) { b.disabled = false; b.title = ''; }`, `meus.html:22-23,32,52-54`. Unidade pessoas. O caso adicional de clique sem entrega efetiva exige registros de sessão e navegação, ausentes. | Sem dona [nao verificado]. 8–15 linhas. |
| FE08 — adicional do censo. `x_2_censo_c03b.md:54` | **AINDA REFAZ**. `app/templates/ferias/saldo.html:70-76` | `AgendamentoFerias.pode_cancelar_em(hoje)`, `app/ferias/models.py:336-343`. Saldo de Férias, botão Cancelar. POST em `app/ferias/views.py:349-368`. Não é arquivo pagador. | Agendamento `agendado` com início igual ou anterior ao dia da consulta. Tela oferece Cancelar, juiz nega. Literal `{% if ag.status == 'agendado' %}`, `saldo.html:70`. Unidades pessoas e dias reservados (`ag.dias`). | Sem dona [nao verificado]. 3 linhas. Já há leitura do juiz em `app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159`. |
| FE07 — 1/1. `x_4_p0_c15.md:140` | **AINDA REFAZ**. `app/ferias/services.py:889-890` | `PeriodoAquisitivo.pode_excluir`, `app/ferias/models.py:247-248`. Botão Excluir e resultado da porta, `app/templates/ferias/_secao_colab.html:100-101`, `app/ferias/views.py:915-933`. Ato sobre ciclo de férias. | Ciclo com único agendamento em estado irregular `status=''`. Juiz impede exclusão, porta admite. Literais `ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()` e `if ativos:`. Para os quatro estados válidos, hoje dá igual sempre, `models.py:298-303`. Existência de cadastro irregular em produção [nao verificado]. Unidade pessoas. | FERIAS-2X-FILA, arquivo de serviço comum, `app/docs/BACKLOG.md:2584`. 2–4 linhas. |
| AP20 — 1/1. `x_4_p0_c15.md:89` | **AINDA REFAZ**. `_opcoes_servidas`, `app/api/views.py:2518-2519` | `_resposta_invalida_para`, `app/chamados/services/disputa_emissao.py:1610-1639`. Opções da pergunta no aplicativo, JSON em `app/api/views.py:2533`. Consumo no cliente nativo e pagamento [nao verificado]. | Literal `if p.tipo_resposta == 'hora':` seguido de `return [o for o in ops if not (isinstance(o, dict) and o.get('valor') == 'OUTRO_MOTIVO')]`. Hoje dá igual quanto a retirar `OUTRO_MOTIVO` nas opções produzidas pelo catálogo, `app/chamados/catalogo/perguntas.py:47-62,123-139`. JSON legado irregular `opcoes=['OUTRO_MOTIVO']` passa pelo leitor, mas a porta recusa a resposta, `disputa_emissao.py:1624-1627`. Unidades pessoas e dias da pergunta. | APP-MENSAGENS-MSG-0, obra aberta com arquivo comum, `app/docs/BACKLOG.md:2742`. 3–6 linhas. |
| HL26 — 1/2. `x_4_p0_c15.md:125` | **AINDA REFAZ**. `download_holerite`, `app/holerite/views.py:1475-1477` | `_carimbar_entrega`, `app/holerite/views.py:1281-1302`. Download e prova de entrega na tela do holerite. Saída de ciência, sem arquivo pagador demonstrado. | **Hoje dá igual sempre quanto ao carimbo de sessão.** Mesmas operações `_entregues = request.session.get(SESSAO_ENTREGUES) or []`, `if holerite.pk not in _entregues:` e `request.session[SESSAO_ENTREGUES] = _entregues + [holerite.pk]`, `views.py:1293-1295,1475-1477`. Equivalência de visto entre visualizar e baixar [nao verificado]. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 3–5 linhas. |
| HL26 — 2/2. `x_4_p0_c15.md:125` | **AINDA REFAZ**. `api_holerite_download`, `app/api/views.py:1269-1273` | `_carimbar_entrega`, `app/holerite/views.py:1296-1302`. Visto na matriz e no CSV, `app/holerite/matriz.py:472-492`, `app/holerite/views.py:1094`. Saídas informativas. | **Hoje dá igual sempre quanto à condição de primeiro visto do titular.** Literal `Holerite.objects.filter(pk=h.pk, visto_em__isnull=True).update(visto_em=_tz.now())`, `api/views.py:1272-1273`. Os dois escritores gravam somente visto antes nulo. | APP-MENSAGENS-MSG-0, arquivo comum, `app/docs/BACKLOG.md:2742`. 3–6 linhas. |
| HL28 — 1/1. `x_4_p0_c15.md:127` | **AINDA REFAZ**. `api_holerite_ciencia`, `app/api/views.py:1307-1323` | `confirmar_ciencia`, `app/holerite/views.py:1513-1554`. Ciência na gaveta e CSV, `app/templates/holerite/_celula_lista.html:138`, `app/holerite/views.py:1095`. Saída de comprovação. | **Hoje dá igual sempre** quanto à aceitação e assinatura para a mesma titularidade, prova e dados da requisição. Ambos fazem `AssinaturaHolerite.objects.get_or_create(...)`. Mesmos critérios de IP e agente, `api/views.py:1317-1323`, `holerite/views.py:1535-1542`. Unicidade da assinatura em `app/holerite/models.py:193-196`. | APP-MENSAGENS-MSG-0, arquivo comum, `app/docs/BACKLOG.md:2742`. 15–30 linhas. |
| FE05 — 1/1. `x_4_p0_c15.md:138` | **AINDA REFAZ**. `app/templates/ferias/saldo.html:46` | `PeriodoAquisitivo.pode_agendar`, `app/ferias/models.py:235-236`. Botão Agendar férias, `saldo.html:46-50`, `app/ferias/views.py:108-129`. Oferta de ação. | **Hoje dá igual sempre.** Literal `{% if p.status == 'adquirido' and p.dias_saldo > 0 %}`. O juiz retorna exatamente a mesma conjunção. Diferença lógica zero para o mesmo cadastro. | Sem dona. `app/docs/BACKLOG.md:2349`. 1 linha. |
| AP28 — adicional do censo. `x_2_censo_c03b.md:32` | **AINDA REFAZ**. `faltas_de_hoje_sem_cobranca`, `app/ponto/services/faltas_de_hoje.py:55` | `ids_com_adesao`, `app/ponto/services/adesao.py:32-49`. Placar de faltas sem cobrança, `bin/placar_code.sh:414-416`. Saída informativa. | **Hoje dá igual sempre na mesma fotografia.** Literal `if not _B.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`. O juiz retorna os IDs com batida não retratada e sem janela quando chamado sem datas. Unidades pessoas e dia da apuração. | VINCULO-DE-HOJE-FORA-DO-CENSO, `app/docs/BACKLOG.md:1977`. 3–4 linhas. |
| AP28 — adicional do censo. `x_2_censo_c03b.md:32` | **AINDA REFAZ**. `apurar`, `app/ponto/services/deslogados.py:161` | `ids_com_adesao`, `app/ponto/services/adesao.py:32-49`. Métrica e pauta de deslogados, `app/ponto/management/commands/lavrar_deslogados.py:38,57-82`. Pagamento direto [nao verificado]. | **Hoje dá igual sempre na mesma fotografia.** Literal `if not Batida.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`. Mesmo predicado de adesão. Unidades pessoas e dias do recorte, `deslogados.py:146-195`. | VINCULO-DE-HOJE-FORA-DO-CENSO, `app/docs/BACKLOG.md:1977`. 3–4 linhas. |
| CO45 — 1/2. `x_4_p0_c15.md:57` | **NAO DEU PARA DIZER**. `exportar_beneficios_csv`, `app/colaboradores/views.py:2202,2210-2212` | CSV por competência e ativos. A lista possui ainda recortes por empresa, posto e tipo, `views.py:1991-2000,2044-2057`. | Equivalência dos universos e destino monetário do CSV [nao verificado]. O botão transmite mês e ano, `app/templates/colaboradores/beneficios_lista.html:59`. | — |
| CO45 — 2/2. `x_4_p0_c15.md:57` | **NAO DEU PARA DIZER**. `beneficios_colaborador`, `app/colaboradores/views.py:2233-2242` | Consulta pessoal dos benefícios ativos de todas as competências. | Identidade da pergunta com o CSV mensal [nao verificado]. | — |
| AP24 — 1/2. `x_4_p0_c15.md:92` | **NAO DEU PARA DIZER**. Leitura do snapshot, `app/api/views_mensageria.py:262-285` | `prontidao_folha`, `app/inteligencia/calculadores.py:208-235`. | `den - num - modulo_proprio`, `views_mensageria.py:280`. Igualdade aritmética com a classificação na mesma fotografia demonstrada; equivalência temporal e de universo com o cálculo ao vivo [nao verificado]. | — |
| AP24 — 2/2. `x_4_p0_c15.md:92` | **NAO DEU PARA DIZER**. Ramo ao vivo, `app/api/views_mensageria.py:292-315` | Consulta `classificar_export`, `app/folha/export.py:960`, e agrega suas respostas. | Identidade com o universo do snapshot encerrado [nao verificado]. A seleção da fonte é explícita em `views_mensageria.py:257-261`. | — |
| AP28 — 1/1. `x_4_p0_c15.md:93` | **NAO DEU PARA DIZER**. `app/api/views_mensageria.py:1289-1302` | Contador de código ausente literal em `:1297`. `codigo_dominio_e_numerico`, `app/colaboradores/services/cadastro.py:53-60`, responde validade. | Código `ABC` escapa do contador de ausência e falha no juiz de validade. Identidade das duas perguntas [nao verificado]. A componente de adesão da API já chama a autoridade, `views_mensageria.py:1254`. | — |
| RL18 — 1/1. `x_4_p0_c15.md:107` | **NAO DEU PARA DIZER**. `app/relatorios/views.py:1270-1275` | Seleção explícita de IDs. `colaboradores_do_lote`, `app/relatorios/services.py:124-130`, seleciona por empresa e situação. | Os dois recortes são preservados pelo job, `app/relatorios/lote_espelho.py:191-208`, `app/relatorios/services.py:247-249`. Equivalência da pergunta [nao verificado]. | — |
| HL23 — 1/1. `x_4_p0_c15.md:124` | **NAO DEU PARA DIZER**. `_gravar`, `app/holerite/motor.py:434-448` | Guarda de ciência na publicação incremental. Avulso em `app/holerite/views.py:1169-1203`. | Incremental cria documentos faltantes; avulso pode substituir sequências. Identidade das guardas sobre o mesmo ato [nao verificado]. O arquivo é motor de publicação de holerites, `motor.py:490-510`. | — |
| FE06 — 1/1. `x_4_p0_c15.md:139` | **NAO DEU PARA DIZER**. `_preview_ferias`, `app/core/views_ia.py:594-601` | Prévia de quantidade de venda. `pode_vender`, `app/ferias/models.py:243-244`, e `checar_ferias_com_abono`, `app/ferias/services.py:337-357`. | A prévia calcula a quantidade solicitada, consulta o teto e entrega a quantidade ao escritor, `app/core/views_ia.py:746-750`. Equivalência integral entre oferta, quantidade e validade [nao verificado]. | — |
| FE08 — 1/1. `x_4_p0_c15.md:141` | **NAO DEU PARA DIZER**. `cancelar_agendamento_dp`, `app/ferias/services.py:661-676` | Porta consulta `RECUSA_CANCELAMENTO`, `app/ferias/models.py:308-310`, sob trava, `services.py:647,669`. | A porta aceita `em_gozo`, enquanto o juiz de oferta temporal recusa. Identidade da pergunta de oferta com a guarda documentada do escritor [nao verificado]. O lugar adicional da tela foi classificado acima. | — |
| CO18 — 1/2. `x_4_p0_c15.md:37` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:152` | Recálculo de custo VT. Copiado do `x_2_censo_c03b.md:25`. | — | — |
| CO18 — 2/2. `x_4_p0_c15.md:37` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:460` | Recálculo de custo VT. Copiado do `x_2_censo_c03b.md:25`. | — | — |
| CO48 — 1/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/colaboradores/models.py:826` | Fórmula de custo VT. Copiado do `x_2_censo_c03b.md:27`. | — | — |
| CO48 — 2/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:152` | Copiado do `x_2_censo_c03b.md:27`. | — | — |
| CO48 — 3/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:460` | Copiado do `x_2_censo_c03b.md:27`. | — | — |
| AP12 — 1/1. `x_4_p0_c15.md:84` | **DUPLICADO DE HL26**. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` | Primeiro visto. Copiado do `x_2_censo_c03b.md:28`. | — | — |
| AP13 — 1/1. `x_4_p0_c15.md:85` | **DUPLICADO DE HL28**. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` | Ato de ciência. Copiado do `x_2_censo_c03b.md:29`. | — | — |
| RL09 — 1/1. `x_4_p0_c15.md:102` | **JA CURADO**. Antigo `bin/gate_cobranca.sh:63` | Retirado pela LIMPEZA-1. Leitores preservam ausência de medição em `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332`. Copiado do `x_2_censo_c03b.md:38`. | — | — |

## AVISO AO RONALD

Os cinco primeiros lugares pela divergência demonstrável na saída são:

1. **HL31** — CSV omite pessoa incluída pela gaveta. `app/holerite/views.py:1079-1080`
2. **HL07** — gaveta indica zero sem ciência para o caso de dois recibos. `app/holerite/views.py:299-307`
3. **HL07** — resumo repete a divergência de ciência. `app/holerite/matriz.py:262-265`
4. **HL27** — botão de ciência diverge da prova de entrega. `app/templates/holerite/meus.html:22-35`
5. **FE08** — botão de cancelamento diverge do juiz temporal. `app/templates/ferias/saldo.html:70`

Pagamento efetivamente incorreto em produção e ordenação por quantidade de pessoas atingidas [nao verificado].

## Total por destino

| Destino | 15 fichas, R históricos | Adicionais do x_2 | Fichas copiadas | Total |
|---|---:|---:|---:|---:|
| JA CURADO | 0 | 0 | 1 | 1 |
| AINDA REFAZ | 10 | 3 | 0 | 13 |
| SAI COM O MOTOR NOVO | 0 | 0 | 0 | 0 |
| DUPLICADO | 0 | 0 | 7 | 7 |
| FONTE PERDIDA | 0 | 0 | 0 | 0 |
| NAO DEU PARA DIZER | 9 | 0 | 0 | 9 |
| **Soma** | **19** | **3** | **8** | **30** |

**Conta histórica da lista atribuída: 10 + 9 = 19 lugares.** Com as cópias do censo, 19 + 8 = 27 lugares históricos. Os três adicionais elevam o inventário apresentado a 30. A conta deriva das linhas individualizadas dos anexos citados na tabela.

**Ressalva da DIETA:** na leitura delegada, duas janelas ultrapassaram o limite sem justificativa prévia, `app/holerite/matriz.py:138-270` e `app/holerite/views.py:104-250`. Houve também sobreposição em `app/holerite/views.py:445-449`.

Nenhum arquivo foi criado, editado ou apagado.

## 31/12 07:56 · sessao bd1581f7f16a · - · - · origem=Ronald (tmux)

**7 lugares históricos:** CO45 2, AP20 1, AP24 2, AP28 1, RL18 1. AP20 permanece **AINDA REFAZ**, os outros 6 permanecem **NAO DEU PARA DIZER** pelas diferenças de universo e de pergunta. Fontes: anexo x_5, §3, linhas respectivas das fichas.

As duas cópias adicionais de adesão identificadas pelo x_2 continuam **AINDA REFAZ**, com equivalência lógica comprovada na mesma fotografia. `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161`, `app/ponto/services/adesao.py:32-49`. Permanecem fora da soma histórica.

Nenhuma ocorrência produtiva foi medida [nao verificado].

## 31/12 07:56 · sessao 2ab612907a69 · - · - · origem=Ronald (tmux)

**NC4, NK25, NK28 e NK31 — 6 lugares históricos** (`x_4_p0_c15.md:182-183,186,189`).

| Ficha | Lugar atual | Destino |
|---|---|---|
| NC4 | `app/chamados/management/commands/validar_classe_a.py:41` | AINDA REFAZ |
| NC4 | `mensageria/nucleo/ferramentas.py:198` | AINDA REFAZ. A proposta intermediária recompõe a seleção, embora a porta atual reconstrua o lote canônico em `app/core/views_ia.py:137-162`. |
| NC4 | `mensageria/nucleo/ferramentas.py:1533` | AINDA REFAZ. A contagem do lote pode superar as 200 perguntas da prévia (`app/chamados/services/validacao.py:1603-1608`). |
| NK25 | `app/folha/pdf_export.py:93` | AINDA REFAZ |
| NK28 | `app/folha/porta_export.py:1413-1417,1438-1443` | NAO DEU PARA DIZER. O leitor atual consulta o estado publicado. A identidade da recomposição histórica permanece [nao verificado]. |
| NK31 | `app/core/services/aplicacao_convencao.py:64` | AINDA REFAZ |

**Total:** 5 AINDA REFAZ + 1 NAO DEU PARA DIZER = 6 lugares.

Os casos, condições literais, autoridades, consumidores e estimativas foram encaminhados ao agente principal. Contagens produtivas para 12/2026 e 01/2027 [nao verificado]. Nenhum arquivo criado, editado ou apagado.

## 31/12 07:55 · sessao 955cab8e66ea · - · - · origem=Ronald (tmux)

| Ficha / R histórico | Lugar atual e destino | Complemento |
|---|---|---|
| FE05 — 1, anexo x_4, linha FE05, `saldo.html:46` | **AINDA REFAZ** — `app/templates/ferias/saldo.html:46` | O botão Agendar férias repete literalmente `{% if p.status == 'adquirido' and p.dias_saldo > 0 %}`. Juiz `PeriodoAquisitivo.pode_agendar`, `app/ferias/models.py:235-236`. Hoje dá igual sempre sobre o mesmo período. Tela Saldo de Férias, sem arquivo pagador (`app/ferias/views.py:108-129`). Sem dona. Estimativa de 1 linha. |
| FE06 — 1, anexo x_4, linha FE06, `core/views_ia.py:544` | **NAO DEU PARA DIZER** — `app/core/views_ia.py:594-601` | A quantidade solicitada de abono é calculada pela prévia. O teto vem de `dias_vendaveis`; o juiz `checar_ferias_com_abono` valida a quantidade recebida (`app/ferias/models.py:239-244`, `app/ferias/services.py:337-357`). O escritor recebe a mesma quantidade da proposta (`app/core/views_ia.py:746-750`). Identidade da pergunta de oferta com a quantidade solicitada [nao verificado]. |
| FE07 — 1, anexo x_4, linha FE07, `services.py:872` | **AINDA REFAZ** — `app/ferias/services.py:889-890` | `ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()` seguido por `if ativos:`. Juiz `PeriodoAquisitivo.pode_excluir`, `app/ferias/models.py:247-248`. Iguais para os quatro estados válidos do catálogo (`:298-303`). Cadastro irregular com único filho `status=''` distingue os predicados. Existência produtiva desse cadastro [nao verificado]. Tela de férias, ação Excluir (`app/templates/ferias/_secao_colab.html:100-101`, `app/ferias/views.py:915-933`), sem arquivo pagador. Sem dona. Estimativa de 2–4 linhas. |
| FE08 — 1, anexo x_4, linha FE08, `services.py:652` | **NAO DEU PARA DIZER** — `app/ferias/services.py:669` | Lê `RECUSA_CANCELAMENTO`, `app/ferias/models.py:308-310`, pela guarda sob trava `app/ferias/services.py:647`. O serviço aceita `em_gozo`; a oferta temporal `AgendamentoFerias.pode_cancelar_em` recusa. Equivalência entre a oferta e a guarda documentada do escritor [nao verificado]. |

**FE08, sítio adicional registrado no x_2:** **AINDA REFAZ**, `app/templates/ferias/saldo.html:70`, literalmente `{% if ag.status == 'agendado' %}`. Juiz `AgendamentoFerias.pode_cancelar_em`, `app/ferias/models.py:336-343`. Cadastro com estado `agendado` e início igual ou anterior ao dia da consulta mostra Cancelar, embora o juiz negue. A tela é acessível ao próprio colaborador ou perfil autorizado (`app/ferias/views.py:108-129`). O POST exige permissão de edição (`:349-351`). Sem arquivo pagador, sem dona da tela. Estimativa de 3 linhas envolvendo a oferta e seu contexto, que já possui precedente em `app/ferias/views.py:846` e `app/templates/ferias/_secao_colab.html:159`.

**Sonda:** FE05 diferença zero por identidade dos predicados. FE07 contar pessoas com ciclo sem filhos nos três estados vivos e com filho em estado diferente de `cancelado`. FE08 contar pessoas e dias reservados nos agendamentos de estado `agendado` cujo início seja igual ou anterior ao dia de consulta. Quantidades produtivas nas duas competências [nao verificado], por ausência dos registros de cadastro.

**Subtotal histórico:** 4 lugares, 2 AINDA REFAZ e 2 NAO DEU PARA DIZER. FE08 possui também o lugar adicional de oferta identificado no x_2. Nenhum arquivo alterado.

## 31/12 07:55 · sessao 2885c5a01c88 · - · - · origem=Ronald (tmux)

Lote HL concluído com **8 lugares históricos, 7 AINDA REFAZ e 1 NAO DEU PARA DIZER**. Coordenadas históricas do anexo x_4_p0_c15.md:14,116,124–127.

| Ficha | Lugar atual | Destino |
|---|---|---|
| HL07 | `app/holerite/views.py:262–307` | AINDA REFAZ |
| HL07 | `app/holerite/matriz.py:262–265` | AINDA REFAZ |
| HL23 | `app/holerite/motor.py:439–448` | NAO DEU PARA DIZER. Atos e universos distintos, conforme `app/holerite/views.py:1169–1203`. |
| HL26 | `app/holerite/views.py:1475–1477` | AINDA REFAZ |
| HL26 | `app/api/views.py:1272–1273` | AINDA REFAZ |
| HL27 | `app/templates/holerite/meus.html:22–35,52–55` | AINDA REFAZ |
| HL28 | `app/api/views.py:1307–1323` | AINDA REFAZ |
| HL31 | `app/holerite/views.py:1079–1080` | AINDA REFAZ |

Casos, funções dos juízes, predicados literais, referências de telas, estimativas e lacunas de medição encaminhados ao agente principal. Sem dona comprovada para os oito lugares. Os dados produtivos das competências solicitadas permanecem [nao verificado].

Nota de método. Duas janelas ultrapassaram 120 linhas sem justificativa prévia, `app/holerite/matriz.py:138–270` e `app/holerite/views.py:104–250`. Houve sobreposição de cinco linhas em `app/holerite/views.py:445–449`. Nenhum arquivo foi criado, editado ou apagado.

## 31/12 07:55 · sessao 9b4572ae5572 · - · - · origem=Ronald (tmux)

| Ficha / lugar histórico | Destino | Prova atual |
|---|---|---|
| FE09, 1 (`x_4_p0_c15.md:142`) | AINDA REFAZ | `app/ferias/services.py:695-696,647`. Juízes `pode_cancelar_admin`, `pode_corrigir_concluida` em `app/ferias/models.py:346-357`. Caso de corrida confirmado estruturalmente: agendamento concluído passa na guarda da view, sofre correção concorrente de datas para o futuro e vira agendado antes da trava, que admite seu cancelamento. `app/ferias/views.py:439-452,533-542`, `app/ferias/services.py:724-746`. Dona FERIAS-2X-FILA, `app/docs/BACKLOG.md:2584`. Estimativa 3–6 linhas. |
| FE25, 1 (`x_4_p0_c15.md:153`) | AINDA REFAZ | `app/ferias/views.py:65-75`. Juiz `vencendo`, `app/ferias/models.py:257-263,99-106`. Período adquirido gravado, limite passado e saldo positivo entra na lista, enquanto o juiz dá vencido. PDF repete filtro e ignora posto `app/relatorios/services.py:312-321`, `app/templates/ferias/lista.html:63-70`. Sem dona da lista. Estimativa 3–5 linhas. |
| PA03, 1/2 (`x_4_p0_c15.md:156`) | NAO DEU PARA DIZER | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`. Chama o juiz `recalcular_fechamento_mes`. Universo explicitamente solicitado. |
| PA03, 2/2 (`x_4_p0_c15.md:156`) | NAO DEU PARA DIZER | `app/escala/folgas.py:1004-1077`, chama o mesmo juiz em `:1049-1053`, com universo de edições e guardas de competência. Equivalência dos universos sem prova. |
| PA10, 1 (`x_4_p0_c15.md:161`) | AINDA REFAZ | `app/pautas/views.py:58`. Juiz `cancelar`, `app/pautas/services.py:322-339`. Hoje dá igual no universo oferecido, autor titular e não canceladas `:368-370`, `app/pautas/models.py:60-64`. Botão `app/templates/core/_copiloto.html:433-440`. Sem dona. Estimativa 2–4 linhas. |
| CF02, 1 (`x_4_p0_c15.md:163`) | AINDA REFAZ | `app/config/crons.py:2106-2119`. Juiz `corrente`:1989-2033. Ordem relativa atualmente igual nos 16 elos declarados, raiz `:697`, encadeamentos `:1677-1960`. Sombra geral, não exclusiva do motor, `:2076-2103`. Sem dona. Estimativa 10–15 linhas. |

**Total, 6 lugares: 4 AINDA REFAZ e 2 NAO DEU PARA DIZER.** Medição de produção não disponível [nao verificado]. Nenhum arquivo alterado.

## 31/12 07:55 · sessao fd07c4f273c4 · - · - · origem=Ronald (tmux)

IN06, IN07 e IN08 somam **9 lugares históricos** (`x_4_p0_c15.md:166-168`).

| Ficha | Lugar atual | Destino |
|---|---|---|
| IN06 | `app/templates/inteligencia/index.html:255` | AINDA REFAZ |
| IN07 | `app/inteligencia/views.py:168` | AINDA REFAZ |
| IN07 | `app/inteligencia/views.py:176` | AINDA REFAZ |
| IN07 | `app/inteligencia/views.py:475` | AINDA REFAZ |
| IN07 | `app/inteligencia/views.py:496` | AINDA REFAZ |
| IN08 | `app/inteligencia/views.py:132-142` | AINDA REFAZ |
| IN08 | `app/inteligencia/views.py:403` | AINDA REFAZ |
| IN08 | `app/inteligencia/views.py:417` | JA CURADO |
| IN08 | `app/inteligencia/views.py:553` | AINDA REFAZ |

**Subtotal:** 8 AINDA REFAZ + 1 JA CURADO = 9. A autoridade exclusiva das composições de VA e dos totais de jornada permanece [nao verificado]. A prova detalhada, condições literais, casos, estimativas e referências foram encaminhados ao agente principal. Nenhuma quantidade produtiva medida [nao verificado].

## 31/12 07:55 · sessao 9ba5ee4d8a93 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED e mutantes | onde: app/templates/core/partials/_supervisores_script.html:458

**E-1 a E-4 implementadas**

- E-1. Guarda geral dos três botões e retirada de `ultimoColetivo`. `app/templates/core/partials/_supervisores_script.html:8,458`
- E-2. Cancelamento do Enter repetido preservado. `app/templates/core/partials/_supervisores_script.html:758`
- E-3. Vincular distinto e fila com `detail=1`. Os três botões são provados com `detail=2`, preservando a comparação do Enter. `app/core/tests/test_smoke_supervisao_campo.py:292,548–564,1521`
- E-4. Após a gravação do Norte e a releitura, o clique repetido na primeira posição da praça deve deixar o Sul sem dono. `app/core/tests/test_smoke_supervisao_campo.py:865–877`

**Contagem conferida**

| Arquivo | Entra | Sai | Saldo |
|---|---:|---:|---:|
| `_supervisores_script.html:458` | 3 | 7 | −4 |
| `test_smoke_supervisao_campo.py:548` | 10 | 10 | 0 |

`git diff --check HEAD` sem apontamentos.

**Três defeitos para plantar**

1. Trocar `if (evento.detail > 1) return;` por `if (evento.detail > 1 && !alvo.matches('[data-acao-posto]')) return;`. Queda esperada em `test_historico_espera_a_gravacao_e_a_releitura_mesmo_quando_falha`, linha 877.
2. Trocar a mesma guarda por `if (evento.detail > 1 && alvo.matches('[data-acao-posto]')) return;`. Queda esperada em `test_vincular_tardio_nao_transfere_posto_de_outro`, linha 549.
3. Trocar `evento.preventDefault();` por `void 0;` no ramo do Enter repetido, linha 759 do produto. Queda esperada em `test_vincular_tardio_nao_transfere_posto_de_outro`, linha 564.

Execução da suíte, RED e mutantes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:52 · sessao 9c1bd399bbab · O280 · leitura · origem=Code

RESUMO: achado | proximo: curar F1/F2 e fechar a permissao nominal de F3 | onde: app/ponto/calculador/cadastro.py:57

## F1 e F2 — Fatia 4

**Basta `sem vinculo no dia`.** O único consumidor de produção encontrado para `CadastroDia.causas` é o comando de diagnóstico `diff_calculador`, que imprime a tupla. Nenhuma decisão depende dessas distinções. (app/ponto/management/commands/diff_calculador.py:77-79)

A bateria distingue geradora vencida no caso 13 e buraco entre vínculos no caso 19. Ambos já exigem vínculo ausente, previsto zero e uma causa de cadastro. Geradora ausente sequer tem expectativa própria. (app/ponto/tests/test_v3_cadastro_por_dia.py:36,41,69-70)

A juíza devolve `None` para geradora ausente, vencida ou inexistência de vínculo válido. Essa resposta basta ao leitor. (app/escala/alimentacao.py:299-306)

**Diff conjunto mínimo — app/ponto/calculador/cadastro.py, linhas originais 57-62:**

```diff
-57                ger = getattr(cel, 'escala_geradora_id', None)
-58                if ger:
-59                    causas.append('geradora fora da vigencia' if any(v.pk == ger for v in vs) else 'geradora ausente')
-60                else:
-61                    buraco = any(v.data_fim and v.data_fim < dia for v in vs) and any(v.data_inicio and v.data_inicio > dia for v in vs)
-62                    causas.append('buraco entre vinculos' if buraco else 'sem vinculo no dia')
+57                causas.append('sem vinculo no dia')
```

- F1, segunda opção — acrescentar motivo à resposta da juíza existente. Perde porque ampliaria seu contrato sem necessidade demonstrada. (app/escala/alimentacao.py:248-249,299-306)
- F2, segunda opção — centralizar o diagnóstico de buraco na autoridade de vigência. Perde porque cobertura e geometria do buraco são perguntas distintas. (app/escala/alimentacao.py:230-232)
- `TOMADORES`, `COPIAS` e `PENDENTES` continuam vazios. (app/escala/tests/test_contract_juiz_escala.py:70-84; app/core/censo_pergunta2.py:37; app/core/juizes.py:1391)

## F3 — Fatia 3

A porta existente não oferece a leitura necessária. `_vigente` consulta uma linha vigente e `dias_sem_decisao_vigente` devolve datas de decisões envelhecidas, sem distinguir sua origem. (app/ponto/portas/he.py:132-157)

Usar somente `vigentes()` perderia o bloqueio financeiro da recusa envelhecida do sistema, inclusive na projeção. (app/ponto/models.py:1320-1324; app/ponto/motor_calculo_v2.py:1669-1675; app/ponto/calculador/pausa_janela.py:70-72)

**A exceção material da L-097 é a mesma.** O carregador V3 já tem o predicado correto. A cura mínima é admitir nominalmente os dois carregadores, exigindo exatamente uma ocorrência do predicado original em cada um. Isso acrescenta uma permissão estrutural que o selo atual limita expressamente a um sítio. (app/ponto/calculador/dia_e_pares.py:88; app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:511,549-557)

**Diff proposto, condicionado ao aval dessa segunda entrada — app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:**

```diff
-509 ... o carregador lê a recusa envelhecida do sistema.
+509 ... os carregadores leem a recusa envelhecida do sistema.
-511 A lista tem uma entrada pelo efeito financeiro da L-097. Fora dela, do modelo e da porta,
+511 A lista tem duas entradas pelo mesmo efeito financeiro da L-097. Fora delas, do modelo e da porta,
-518        _permitido = ast.dump(ast.parse(
-519            '_DHE.objects.filter(origem=_DHE.ORIGEM_SISTEMA, estado=_DHE.NAO)', mode='eval').body)
+518        _permitidos = {
+519            ('ponto/motor_calculo_v2.py', 'MotorBase', '_carregar_decisoes_he'):
+520                '_DHE.objects.filter(origem=_DHE.ORIGEM_SISTEMA, estado=_DHE.NAO)',
+521            ('ponto/calculador/dia_e_pares.py', None, 'carga_dia_e_pares'):
+522                'DecisaoHE.objects.filter(origem=DecisaoHE.ORIGEM_SISTEMA, estado=DecisaoHE.NAO)',
+523        }
-549                if (_rel == 'ponto/motor_calculo_v2.py' and isinstance(_dono, ast.FunctionDef)
-550                        and _dono.name == '_carregar_decisoes_he' and isinstance(_classe, ast.ClassDef)
-551                        and _classe.name == 'MotorBase' and isinstance(_chamada, ast.Call)
-552                        and ast.dump(_chamada) == _permitido):
-553                    _excecoes.append(_no.lineno)
+                    _sitio = (_rel, getattr(_classe, 'name', None), getattr(_dono, 'name', None))
+                    if (_sitio in _permitidos and isinstance(_dono, ast.FunctionDef)
+                            and isinstance(_classe, (ast.ClassDef, ast.Module)) and isinstance(_chamada, ast.Call)
+                            and ast.dump(_chamada) == ast.dump(ast.parse(_permitidos[_sitio], mode='eval').body)):
+                        _excecoes.append(_sitio)
-557        self.assertEqual(1, len(_excecoes), 'a lista admite um leitor da recusa envelhecida no carregador')
+           self.assertCountEqual(_excecoes, list(_permitidos), 'uma leitura exata por carregador da L-097')
```

Segunda opção — criar uma leitura na porta `he.py`. Perde porque conservaria o predicado duplicado com o V2 congelado e esconderia o segundo sítio do censo, que exclui a porta inteira. (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:526; app/docs/CORTES.md:3902)

## Testes que mudam de afirmação [nao verificado]

- `test_v3_cadastro_por_dia.py:36`, caso 13 — `'geradora fora da vigencia'` → `'sem vinculo no dia'`.
- `test_v3_cadastro_por_dia.py:41`, caso 19 — `'buraco entre vinculos'` → `'sem vinculo no dia'`.
- A asserção que exige exatamente uma causa permanece integral. (app/ponto/tests/test_v3_cadastro_por_dia.py:70)
- F3 — uma ocorrência admitida → uma ocorrência exata em cada carregador nominal, preservando `_crus == []`. (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:556-557)

## Conta do diff proposto

| Fatia | Produto entra/sai | Teste entra/sai | [nao verificado]
|---|---:|---:|
| 4 — F1/F2 | +1 / −6 | +2 / −2 |
| 3 — F3 | +0 / −0 | +14 / −10 |

Contagem pelos trechos acima. Tetos complementares de 25/40 para a fatia 4 e 15/30 para a fatia 3 constam do corte posterior. (app/docs/CORTES.md:4527,4530)

## Outros contratos e defeitos plantados

O selo `test_MORDE_porta_de_dia_e_pares_exclusiva_da_v3` acende se a solução recorrer ao carregador V2, inclusive por referência textual ao módulo. (app/ponto/tests/test_s5b_porta_unica.py:49-54)

| Plantio | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| F1 | Restaurar linhas 57-59 originais | `test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run` (app/escala/tests/test_contract_juiz_escala.py:223-245) |
| F2 | Restaurar `buraco = any(...) and any(...)` original | `test_o_censo_e_a_lista_congelada_nos_dois_sentidos` (app/escala/tests/test_contract_juiz_escala.py:373-384) |
| F3 | `estado=DecisaoHE.NAO` → `estado=DecisaoHE.AUTORIZADO` | Selo de leitores (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549-557) |
| F3 | Retirar `\| DecisaoHE.objects.filter(...)` | Mesmo selo, por ausência do sítio obrigatório. |
| F3 | Retirar `DecisaoHE.objects.vigentes() \|` | `test_carga_lote_um_e_trinta` (app/ponto/tests/test_o280_bateria_da_lei.py:6604-6613) |

## Palavra do Ronald

**1 pergunta de autorização estrutural.** Recomendo autorizar exclusivamente a segunda entrada nominal da exceção financeira existente. O aval autoriza a fatia 3, mas não explicita ampliar aquele selo de um para dois leitores. (app/docs/CORTES.md:3899,3906,3908)

Nenhuma lei de cálculo nova é necessária. F1/F2 podem seguir independentemente. (app/docs/CORTES.md:3903)

Zero arquivos alterados nesta leitura. Suite após cura, plantios e igualdade efetiva dos valores pagos nas quatro competências **[nao verificado]**. [nao verificado]

## 31/12 07:52 · sessao d6a6d99bcdf1 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar o teste | onde: app/colaboradores/tests/test_fase_12x36_tela.py:589

- Dublê de `PushSubscription.objects.filter` acrescentado. Diff de +1 linha, produto intacto e afirmações preservadas (`app/colaboradores/tests/test_fase_12x36_tela.py:589`).
- Mutante descrito: remover o dublê acrescentado, expondo a consulta responsável pelo RED fornecido (`app/colaboradores/views.py:495`).

Resultado da execução: [nao verificado].

## 31/12 07:51 · sessao 5302035c7a0d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os RED e mutantes | onde: app/ponto/calculador/pontualidade.py:78

**O280, fatia 5 construída na cópia.** A porta nova publica atraso, saída antecipada, tolerância, créditos utilizados, trabalho real, teto e causas de pendência. `app/ponto/calculador/pontualidade.py:78–143`

## Teto

| Arquivo | Linhas que entram |
|---|---:|
| `pontualidade.py` | 143 |
| `pausa_janela.py` | 15 |
| `cadastro.py` | 5 |
| `dia_e_pares.py` | 8 |
| `diff_calculador.py` | 9 |
| **Produto** | **180/180** |
| `test_o280_bateria_da_lei.py` | 175 |
| `test_s5b_porta_unica.py` | 21 |
| `test_v3_cadastro_por_dia.py` | 4 |
| **Teste** | **200/200** | [nao verificado]

Contagem por `git diff --numstat HEAD`, acrescida das 143 linhas do arquivo novo, ainda não rastreado. Os oito arquivos passaram pela leitura sintática AST.

## Decisões

| Decisão | Entrega |
|---|---|
| P-1 | Porta exclusiva chamada pelo DIFF. `app/ponto/management/commands/diff_calculador.py:79–90` |
| P-2 | Tolerância vigente por marcação e dia, com valores vazios ou zero remetidos à `REGUA_LEGAL`. `app/ponto/calculador/pontualidade.py:123–128` |
| P-3 | Marcos encadeados pelo dia julgado, pontas externas e turno partido. `app/ponto/calculador/pontualidade.py:46–71,110` |
| P-4 | Ausência integral, deduplicação, tolerância, união das coberturas, teto e crédito próprio. `app/ponto/calculador/pontualidade.py:80–142` |
| P-5 | Entrada diurna bloqueada retirada do trabalho publicado, com o real preservado para o teto. `app/ponto/calculador/pausa_janela.py:115–126,143–147` |
| P-6 | Classificação encaminhada e certeza consultada pela autoridade existente. `app/ponto/calculador/dia_e_pares.py:100–105` |
| P-7 | Descontos indeterminados acompanhados da causa. `app/ponto/calculador/pontualidade.py:94–120` |
| P-8 | Crédito limitado ao próprio dia. `app/ponto/calculador/pontualidade.py:141` |
| P-9 | Reuso das autoridades existentes de vínculo, ausência, marcos e formação dos pares. `app/ponto/calculador/pontualidade.py:5–14` |
| P-10 | Pendência quando falta atribuição normal/folga por bloco. `app/ponto/calculador/pontualidade.py:114–117` |
| P-11 | B07, B14 e B15 com as correções da conferência. `app/ponto/tests/test_o280_bateria_da_lei.py:6861,6894,6900` |
| P-12 | Selo da exclusividade, inclusive chamadas internas e apelidos de importação. `app/ponto/tests/test_s5b_porta_unica.py:76–95` |

## RED-CERTO

Os B01–B20 encontram a porta ausente na BASE em `app/ponto/tests/test_o280_bateria_da_lei.py:94,6797`. Os resultados abaixo são os gabaritos escritos nos testes. Execução [nao verificado].

| Caso | Resultado esperado (atraso / antecipada) | Teste em `app/ponto/tests/test_o280_bateria_da_lei.py` |
|---|---|---|
| B01 | 0 / 0 | :6839 |
| B02 | 6 / 0 | :6839 |
| B03 | 0 / 0 | :6839 |
| B04 | 6 / 5 | :6839 |
| B05 | 6 / 0 em 31/12 | :6839 |
| B06 | 6 / 0 e 0 / 0 após troca | :6854 |
| B07 | 9 / 0, real 441, teto 39 | :6861 |
| B08 | 1 e 6 minutos indeterminados; 7 minutos dão 0 / 233 | :6865 |
| B09 | 2 / 10 | :6873 |
| B10 | 0 / 0, autorizado ou sem autorização | :6879 |
| B11 | 0 / 15, real 465, trabalho 445 | :6879 |
| B12 | Indeterminado por aberto | :6888 |
| B13 | Indeterminado pela L-084, conforme P-7 | :6888 |
| B14 | 0 / 0, teto zero | :6894 |
| B15 | 0 / 0, trabalho 450, parcela descoberta 30 | :6900 |
| B16 | 30 / 0 | :6900 |
| B17 | 240 / 0 | :6906 |
| B18 | 0 / 0 | :6906 |
| B19 | 0 / 240 | :6912 |
| B20 | 12 / 7 | :6894 |

**RED adicionais**

- Caso 08. Na BASE, trabalho 540 contra os 520 exigidos. `app/ponto/tests/test_o280_bateria_da_lei.py:6664,6762`
- Classificação. Na BASE, falta a consulta da escala certa e permanece a causa de classificação indisponível. `app/ponto/tests/test_o280_bateria_da_lei.py:6623–6628`
- Exclusividade e repasse da classificação. `app/ponto/tests/test_s5b_porta_unica.py:76–95`
- Carga dos créditos com uma e 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6630`
- Transporte da tolerância e elegibilidade da pausa por duração. `app/ponto/tests/test_v3_cadastro_por_dia.py:43,73`
- Idempotência, conservação do total e independência do previsto de outro dia. `app/ponto/tests/test_o280_bateria_da_lei.py:6830–6838`

## Dez defeitos para plantar

Todos os mutantes abaixo estão descritos para execução pelo Code. Captura efetiva [nao verificado].

| Nº | Arquivo e trecho literal | Troca do mutante | Caso que deve cair |
|---:|---|---|---|
| 1 | `app/ponto/calculador/pontualidade.py:123` — `REGUA_LEGAL[k]` | Substituir pelos padrões 10/20. | B02 |
| 2 | `app/ponto/calculador/pontualidade.py:125` — `and sum(magnitudes) <= td` | Remover a condição diária. | B04 |
| 3 | `app/ponto/calculador/pontualidade.py:128` — `_minutos(a, z)` | Usar `max(0, _minutos(a, z)-tm)` na soma das pontas. | B02 |
| 4 | `app/ponto/calculador/pontualidade.py:110` — `cadeia_do_dia(dia, c.marcos, c.pausas)` | Ancorar pelo dia civil da entrada do último par. | B05 |
| 5 | `app/ponto/calculador/pontualidade.py:89` — `cadastros_por_dia.get(dia)` | Ler sempre o primeiro cadastro do recorte. | B06 |
| 6 | `app/ponto/calculador/pausa_janela.py:100` — `_unir(fechados + list(menores))` | Usar diretamente `fechados + list(menores)`, duplicando o trabalho. | B07, teto zero |
| 7 | `app/ponto/calculador/pontualidade.py:100` — `TETO_RETRATACAO_SEG` | Substituir pelo piso de formação `DURACAO_ECO_SEG`. | B08 |
| 8 | `app/ponto/calculador/pontualidade.py:80` — `_unir(...)` | Somar os períodos sem união. Alternativamente, inverter `tem_ponta(a)` na carga. | B09 e carga de créditos |
| 9 | `app/ponto/calculador/pontualidade.py:136` — `previsto-real` | Usar `previsto-trabalho` ou descontar novamente `fora_entrada` do déficit. | B11 |
| 10 | `app/ponto/calculador/pontualidade.py:135` — `previsto -= duracao` | Remover a dedução. | B14 |

## Pendências para certificação

1. **Certeza da escala em lote.** A carga de créditos tem teste de quantidade fixa de consultas. A autoridade `escala_certa_no_dia` ainda consulta vínculo por dia e assinaturas por pessoa e competência. Falta cumprir a mesma propriedade de lote para a classificação. `app/escala/services/escala_certa.py:31–51`

2. **Dia misto.** A atribuição normal/folga individual por bloco continua indisponível. Foi aplicada a pendência conservadora prevista em P-10. `app/ponto/calculador/pontualidade.py:114–117`

3. **Certificação.** Suíte, execução dos RED, mutantes e verificação do dinheiro ficam com o Code e o opus. [nao verificado] [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

**LEI-AKITA:** origem=app/ponto/calculador/pontualidade.py:78, testemunha=dia e pares julgados, pausa, janela e cadastro, RED=test_o280_bateria_da_lei.py:6794, quem-mais-le=diff_calculador.py:88, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 31/12 07:51 · sessao 4183be6950c3 · VINCULAR-UI · leitura · origem=Code

RESUMO: a gaveta da casa já oferece a abertura, a aposentadoria de respostas antigas e o evento de fechamento | proximo: brief do construtor | onde: app/templates/core/_drawer_generico.html:13-53,87-101

**Veredito da leitura:** a peça 3 tem desenho viável dentro dos componentes existentes. A confirmação positiva do posto precisa de um cabeçalho próprio. As demais portas já oferecem confirmação positiva identificável. `app/colaboradores/views.py:463,518,540,303-309,2646-2652,2677,2737-2742`

A dependência POSTO-LEVA-A-ESCALA está presente na cópia. As peças 1 e 2 ainda devem ser consideradas dependências conforme o aval fornecido. O pouso efetivo em produção, o hash Git e a execução das provas estão [nao verificado]. `app/colaboradores/views.py:429-438`, `app/templates/colaboradores/vincular.html:5-15`, `app/colaboradores/views.py:96`

## A. MAPA

### A.1. Da linha ao painel

| Passo | Caminho atual |
|---|---|
| Entrada | `vincular_colaboradores` exige `editar_cadastro`, monta ativos, escala, posto, APP, filtros, contadores e paginação. `app/colaboradores/views.py:91-156` |
| Linha | `vinculo_row.html` chama `abrirPainelVinculo(cid, this)`. `app/templates/colaboradores/partials/vinculo_row.html:2-5` |
| Seleção | Retira a classe `ativo` da linha anterior, marca a escolhida e guarda `_painelAtualCid`. `app/templates/colaboradores/vincular.html:103-110` |
| Leitura | `carregarPainel` pede `/colaboradores/vincular/<cid>/painel/`, injeta HTML, executa scripts e chama `htmx.process`. `app/templates/colaboradores/vincular.html:112-132` |
| Conteúdo | A porta exige `ver_cadastro`, lê posto, escala ativa, histórico, estado do aplicativo, calendários e agenda. `app/colaboradores/views.py:314-394` |
| Releitura | Após troca HTMX da linha selecionada, agenda outro GET do painel para 200 ms depois. `app/templates/colaboradores/vincular.html:134-139` |

O laço atual é particularmente importante. O formulário grava mirando a linha da lista e a troca da linha provoca a releitura do painel. A peça 3 deve retirar essa ligação. `app/templates/colaboradores/partials/painel_vinculo.html:127-130,151-154`, `app/templates/colaboradores/vincular.html:134-139`

### A.2. Portas e respostas atuais

Na tabela abaixo, **toast** significa o objeto `showToast` dentro de `HX-Trigger`. O código da casa também interpreta esse cabeçalho em `htmx:afterRequest`. `app/templates/core/_dialogo.html:78-88`

| Porta | Gravou | Recusou | Perguntou |
|---|---|---|---|
| POST `vincular_posto` | HTTP 200, HTML da linha. Toast `info` quando existe aviso. Quando o aviso é vazio, nenhum `HX-Trigger`. | HTTP 200, HTML da linha relida do banco e toast `erro`, com `Erro: ...`. Exceções técnicas específicas da transferência propagam. | Nenhuma confirmação intermediária encontrada. `app/colaboradores/views.py:396-468`, `app/core/respostas.py:204-207` |
| POST `vincular_escala` | HTTP 200, HTML da linha e toast `sucesso`. | HTTP 200, HTML da linha e toast `erro`. Defeito técnico propaga. | `modo=aceite` grava a escala e cria a confirmação para o colaborador, retornando `sucesso`. A própria pergunta integra a gravação. `app/colaboradores/views.py:499-543`, `app/colaboradores/services/vinculo.py:428-484` |
| Escala sem alteração | HTTP 200, HTML da linha e toast `info`, com “Escala ja estava configurada (sem alteracoes).” | — | — `app/colaboradores/views.py:506-511` |
| POST `vincular_folga` | HTTP 200, corpo vazio, toast `sucesso` ou `aviso` quando há dias preservados. | HTTP 204, corpo vazio, toast `erro` para recusa de negócio. HTTP 400 com texto para ausência de vínculo ou calendário inexistente. | Nenhuma confirmação intermediária encontrada. `app/colaboradores/views.py:245-311`, `app/core/respostas.py:176-181` |
| POST `agenda_enviar_aceite` | HTTP 200, JSON `ok: true`, `chamado_id`, IDs dos dias e período. | HTTP 400, JSON `erro` se não há rascunhos. HTTP 409, JSON `ok: false` e `erro` quando a confirmação não pode ser criada. | `hxConfirm` antes do POST. Cancelar não envia pedido. `app/templates/colaboradores/partials/agenda_modal.html:195-218`, `app/colaboradores/views.py:2680-2742` |
| POST `agenda_bloco_criar` | HTTP 200, JSON `ok: true`, ID do dia, ID do bloco e horários. | HTTP 400 para data, hora ou intervalo inválidos. HTTP 409 se o dia está em situação não editável. JSON `erro`. | Nenhum diálogo intermediário encontrado. `app/colaboradores/views.py:2601-2652` |
| DELETE `agenda_bloco_deletar` | HTTP 200, JSON `ok: true`. | HTTP 400 para bloco de outra pessoa, 409 para agenda não editável, 404 para objeto inexistente. | Nenhum diálogo intermediário encontrado. `app/colaboradores/views.py:2655-2677` |

A escala usa ainda uma confirmação textual destinada à trilha, montada no botão Salvar. A declaração de data e a projeção de fase precedem o POST e devem continuar funcionando. `app/templates/colaboradores/partials/_salvar_vinculo.html:4-8`, `app/templates/colaboradores/partials/_fase_12x36.html:58-99`

### A.3. Sem direito e sessão vencida

| Porta | Sem direito | Sessão vencida |
|---|---|---|
| Posto | HTTP 302, `Location` para dashboard. | Decorador de autenticação encaminha ao login. `app/colaboradores/views.py:396-402`, `app/config/settings/base.py:108` |
| Escala | HTTP 302 para Vincular, com mensagem Django de permissão. | Encaminhamento ao login. `app/colaboradores/views.py:471-484`, `app/config/settings/base.py:108` |
| Folga | HTTP 403, corpo textual `Sem permissão para editar escalas.` | A mesma guarda recusa usuário anônimo com 403, ressalvada recusa anterior de CSRF. `app/colaboradores/views.py:226-244`, `app/colaboradores/mixins.py:348-354`, `app/config/settings/base.py:59` |
| Agenda e dia, gravações | HTTP 403, JSON `erro: Acesso restrito.` | Encaminhamento ao login pelas três portas autenticadas. `app/colaboradores/views.py:2601-2614,2655-2662,2680-2692` |
| GET do painel | HTTP 404 se não tem `ver_cadastro`. | A mesma guarda devolve 404 ao usuário anônimo. `app/colaboradores/views.py:314-319`, `app/colaboradores/mixins.py:348-354` |
| GET agenda completa | HTTP 403, texto de acesso restrito. | Encaminhamento ao login. `app/colaboradores/views.py:2526-2539` |
| GET editor do dia | HTTP 403, texto de acesso restrito. | Encaminhamento ao login. `app/colaboradores/views.py:2746-2763` |

Um redirecionamento seguido pelo navegador pode terminar em HTTP 200 com HTML de login ou de outra tela. O 200 final, portanto, é insuficiente. O código também admite respostas de troca obrigatória de senha e acrescenta `mensagem` às recusas JSON. `app/core/views.py:50-83`, `app/core/middleware.py:7-26,52-74`

Posto e escala também oferecem respostas não HTMX por `resposta_acao`, normalmente HTTP 302 com mensagem Django. A folga não HTMX devolve JSON positivo ou HTTP 400 com JSON/texto negativo. Esses contratos podem continuar intactos. `app/colaboradores/views.py:456-468,535-543,275-311`, `app/core/respostas.py:183-192`

### A.4. O que muda na tela hoje

| Ato | Atualização atual |
|---|---|
| Posto | Substitui a linha com `outerHTML` e provoca releitura do painel. `app/templates/colaboradores/partials/painel_vinculo.html:127-130`, `app/templates/colaboradores/vincular.html:134-139` |
| Escala | Mesmo mecanismo do posto. `app/templates/colaboradores/partials/painel_vinculo.html:151-154` |
| Folga | `hx-swap="none"`. A caixa alterna localmente a projeção escolhida e o resultado aparece em toast. Histórico e agenda compacta permanecem como estavam. `app/templates/colaboradores/partials/painel_vinculo.html:200-230` |
| Enviar agenda | Mostra toast e fecha a agenda completa. `app/templates/colaboradores/partials/agenda_modal.html:201-218` |
| Adicionar/remover bloco | Pede novamente o editor do dia. Ao fechar o editor, pede novamente a semana da agenda. `app/templates/colaboradores/partials/agenda_edit_dia.html:154-160,163-235` |
| Colar intervalo | Executa uma sequência de DELETEs e POSTs e relê o editor. Hoje cada resposta intermediária é descartada pelo chamador. `app/templates/colaboradores/partials/agenda_edit_dia.html:257-287` |

**Acréscimo mínimo:** em `vincular_posto`, atribuir `X-Vinculo-Gravado: 1` exclusivamente à resposta HTMX do ramo positivo, depois do `atomic`. Conservar o corpo da linha e o `HX-Trigger` existente. O teste de mesmo posto exige expressamente ausência de `HX-Trigger`, razão para usar cabeçalho separado. `app/colaboradores/views.py:429-463`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:138-147`

## B. CENSO

### B.1. Quem abre especificamente o painel do vínculo

| Leitor | Abertura |
|---|---|
| Vincular Colaboradores | Painel fixo pela função `carregarPainel`. `app/templates/colaboradores/vincular.html:105-132` |
| Retrato da Folha, inclusive na ficha de colaborador aberta pela Gestão | Gaveta genérica pelo botão do motivo de retenção. `app/folha/portas_retencao.py:41,53-55,69`, `app/templates/folha/_retrato_o_que_fazer.html:77-85` |
| Destinos históricos do Retrato | Tipos `escala`, `folga`, `sem_escala` apontam para a mesma porta. `app/folha/retrato_folha.py:1192-1195` |
| Tarefa publicada por dia | Publica a rota `painel_vinculo` quando a ação é `vinculo`. `app/chamados/services/tarefa_do_dia.py:974-978` |
| Desligamento | Publica o endereço em notificação. É um leitor do endereço. A abertura efetiva em produção está [nao verificado]. `app/colaboradores/services/desligamento.py:294` |

Existe prova que enumera os seis arquivos produtores da rota, incluindo `urls.py`, e outra que exige a abertura pelo drawer da Folha. Convém conservar esse censo. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:466-498`

### B.2. Quem usa a gaveta genérica

| Chamadores | Contrato de fechamento existente |
|---|---|
| Resolver, inclusive abertura administrativa e troca de caso | Descarta abertura antecipada e limpa o dono local. `app/templates/chamados/partials/_js_resolver.html:311-330`, `app/templates/chamados/partials/_resolver_pessoa.html:41,51,68,121`, `app/templates/chamados/partials/_js_resolver_gaveta.html:330`, `app/templates/chamados/resolver.html:148` |
| Central, Arquivados, Raio-X, lote de validação e HE | Arquivados devolve foco e retira `aria-pressed` da pílula. `app/templates/chamados/painel_gestao.html:15,122,416-424,622`, `app/templates/chamados/partials/_busca_arquivados.html:75`, `app/templates/chamados/partials/_raiox_lente.html:5` |
| Meu atendimento, Arquivados | Fechamento da casa. Efeito adicional específico [nao verificado]. `app/templates/chamados/meu_atendimento.html:45` |
| Plano de Escalas, Quem usa | Devolve foco ao acionador, conferindo o número da abertura. `app/templates/escala/tipos_lista.html:102-125` |
| Supervisores, Gestão de Campo | Limpa histórico pendente, devolve foco e descarta supervisor aberto. `app/templates/core/partials/_supervisores_script.html:575,691,713-719` |
| Histórico e dia a dia de campo | Abertura e navegação na gaveta existente. Efeito adicional específico no fechamento [nao verificado]. `app/templates/core/painel_campo.html:27`, `app/templates/core/partials/_painel_campo_abrir.html:1`, `app/templates/core/partials/_painel_campo_dia.html:6`, `app/templates/core/partials/_painel_campo_historico.html:3` |
| Contas e Setores | Limpa conteúdo, restaura largura, endereço e foco. `app/templates/core/config/contas_setores.html:220,245-257` |
| Gaveta do posto | Cancela espera e refaz tabela quando houve mudança. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31,277-280` |
| Ficha de colaborador, lista, postos e benefícios | Usa a abertura da casa, inclusive retorno ao calendário. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/core/_drawer_generico.html:109-136` |
| Folha, Gestão, Retrato, Raio-X e Rescisão | A Gestão devolve foco ao link da Resolver; os demais usam o fechamento da casa. `app/templates/folha/gestao.html:50-63`, `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_gestao_colunas.html:18`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_barra.html:75`, `app/templates/folha/_retrato_raiox.html:70`, `app/templates/folha/index.html:16,37` |
| Holerites, férias, ausências, troca de plantão, uniformes e diagnóstico | Fechamento da casa. Efeitos particulares adicionais [nao verificado]. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/lista_dp.html:12`, `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/ferias/lista.html:81`, `app/templates/ponto/ausencias.html:205`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/templates/colaboradores/uniformes/lista.html:20,44`, `app/colaboradores/views_uniformes.py:84`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10` |

Há também consumidor transversal do fechamento que recolhe popovers de ação pertencentes à gaveta. `app/static/js/popover-acao.js:174-176`

O contrato comum é aposentar a abertura, esconder o backdrop, recolher a gaveta e emitir `drawer:fechou`. A promessa da abertura aposentada fica pendente de propósito. Qualquer proteção local precisa conservar esse contrato. `app/templates/core/_drawer_generico.html:13-17,41-52,87-92`

### B.3. Agenda e editor do dia

| Leitor | Contrato |
|---|---|
| Vincular | Botão “Ver agenda completa”, com `abrirModalAgenda` definido na tela Vincular. `app/templates/colaboradores/partials/painel_vinculo.html:263-267`, `app/templates/colaboradores/vincular.html:142-170` |
| Agenda completa | Navega por semana, abre editor por dia e oferece envio dos rascunhos. `app/templates/colaboradores/partials/agenda_modal.html:60-68,138-143,165-177,247-277` |
| Folha e Retrato | Abrem diretamente o editor dentro da gaveta genérica e ativam seu script irmão pelo callback. `app/folha/portas_retencao.py:55`, `app/templates/folha/_retrato_o_que_fazer.html:78-85` |
| Tarefa por dia | Publica o destino `agenda_edit_dia`, com `abrir='editor'`. `app/chamados/services/tarefa_do_dia.py:976-978` |

O botão de agenda completa também está no painel compartilhado com a Folha. A definição de `abrirModalAgenda` encontrada pertence a Vincular. O funcionamento desse botão no hospedeiro da Folha está [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:264`, `app/templates/colaboradores/vincular.html:142`

## C. DESENHO PARA O CONSTRUTOR

As contagens abaixo são orçamento de implementação, incluindo linhas substituídas como adições. O diff efetivo e o cabimento definitivo estão [nao verificado].

### (3.1) Abrir pela gaveta e parar a lista

**Estimativa: +32 / −53 linhas.**

Em `app/templates/colaboradores/vincular.html`:

1. Retirar CSS do painel lateral, seus dois hospedeiros e o HTML de seleção vazia. Deixar a tabela ocupar a área disponível. Linhas de origem 5-11,48-73.
2. Conservar `abrirPainelVinculo` como entrada da linha. Substituir o carregador fixo e o ouvinte de `afterSwap` por `abrirDrawer(nome, urlPainel, 1100, callback)`. Linhas de origem 103-139.
3. Usar o callback para ativar scripts inline do painel. A casa já chama `htmx.process(corpo)`. `app/templates/core/_drawer_generico.html:32-44`
4. Guardar a pessoa, o acionador e `numeroAberturaDrawer`. A casa já aposenta GETs de aberturas anteriores. `app/templates/core/_drawer_generico.html:14-17,27-52`
5. Enquanto a gaveta estiver aberta, tornar a região da lista e do filtro `inert`, preservando a linha marcada. Restaurar o foco no acionador quando fechar sem navegação. A região está delimitada em `app/templates/colaboradores/vincular.html:18-74`.

**Cancelamento da busca.** Registrar o XHR originado de `#vinculo-form` em `htmx:beforeRequest`. Ao abrir, marcar esse pedido como aposentado e chamar `xhr.abort()`. Bloquear também pedidos do filtro disparados pelo debounce enquanto a gaveta estiver aberta, registrando que existe busca a refazer. `app/templates/colaboradores/vincular.html:28-34`, `app/templates/core/_filtro_campos.html:141-144`

A proteção principal deve ocorrer em `htmx:beforeOnLoad`, cancelando integralmente o processamento de resposta aposentada. Esse evento precede o processamento de cabeçalhos e swaps pelo HTMX. Proteger apenas `tbody` deixa a barra OOB e o endereço expostos. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`, `app/templates/colaboradores/partials/_vinculo_barra.html:1`, `app/colaboradores/views.py:151-155`

Quando fechar sem gravação, disparar `htmx.trigger('#fu-q', 'search')` uma vez se houve cancelamento ou edição pendente do filtro. A mesma entrada já existe no submit atual. `app/templates/colaboradores/vincular.html:84-87`

A abertura por teclado depende da linha da peça 1. Nesta cópia, o acionador ainda é `onclick` no `<tr>`. Não refazer a peça 1 dentro da peça 3. `app/templates/colaboradores/partials/vinculo_row.html:2-5`

### (3.2) Trava de gravação e 60 segundos

**Estimativa: +27 / −0 linhas.**

Manter um único pedido de gravação em curso por gaveta. A trava começa antes de enviar a mutação e inclui os três formulários, as operações da agenda e a sequência completa de colar intervalo. `app/templates/colaboradores/partials/painel_vinculo.html:127-230`, `app/templates/colaboradores/partials/agenda_modal.html:201-218`, `app/templates/colaboradores/partials/agenda_edit_dia.html:163-215,268-287`

| Fechamento | Proteção local |
|---|---|
| X da gaveta | Interceptação de `fecharDrawer` instalada localmente quando abrir Vincular. `app/templates/core/_drawer_generico.html:7,87` |
| Clique fora | A mesma função interceptada. `app/templates/core/_drawer_generico.html:3,87` |
| Esc | A mesma função, chamada pelo ouvinte comum. Modal superior exige precedência própria, descrita em 3.5. `app/templates/core/_drawer_generico.html:94-101` |

Guardar a função original e restaurá-la quando terminar o ciclo daquela gaveta. Instalar a proteção depois de a casa ter definido a função, pois o partial é incluído após o bloco da página. `app/templates/base.html:330,406`

Durante a gravação, inibir novos envios no evento anterior ao POST, bloquear os controles pertinentes e escrever “Gravando…” em região visível com `role="status"`. O bloqueio de interação complementa a proteção contra envio repetido por teclado ou script. `app/docs/LEIS-UI.md:56-66`

O relógio de 60 segundos pertence ao ato corrente:

- Resposta válida recebida dentro do prazo: cancelar o temporizador.
- Sem resposta após 60 segundos: escrever “Não foi possível saber se gravou. Feche para recarregar a página.” Aposentar o pedido, liberar o fechamento e marcar recarga obrigatória.
- Impedir novas mutações nessa gaveta até recarregar. O usuário pode fechar imediatamente.
- Se o servidor responder depois, o identificador aposentado impede alteração de mensagem, DOM ou dívida de recarga.

Esse é o desenho proposto para eliminar a espera ilimitada registrada em x_4, usando os pontos de entrada atuais. `app/templates/colaboradores/vincular.html:105-139`, `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:87-92`

A interrupção de transporte não fornece prova de rollback. O resultado efetivo de pedido abandonado está [nao verificado].

### (3.3) Resposta escrita e painel relido

**Estimativa: +61 / −4 linhas.**

Criar uma região de resultado dentro de `#drawer-geral-corpo`, exterior ao fragmento substituível do painel. Escrever com `textContent`, mantendo o conteúdo durante as releituras. A casa hoje oferece toasts transitórios de dez segundos. `app/templates/core/_drawer_generico.html:9,23-24`, `app/templates/core/_dialogo.html:26-43`

Para os três formulários, configurar localmente o alvo HTMX dentro da gaveta e `hx-swap="none"`. Consumir a resposta em `htmx:beforeOnLoad` e impedir seu processamento automático, inclusive eventuais `HX-Redirect` e swaps. Usar o contrato original da porta para interpretar o resultado. `app/templates/

[truncado em 20000 de 48086 caracteres]

_2453 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
