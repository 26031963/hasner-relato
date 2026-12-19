# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 16:02** · publicado em **19/12/2026 16:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 16:02 · sessao e675e243bc9c · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/chamados/juizes.py:2090

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import json
import logging
import signal
from bisect import bisect_left
from collections import defaultdict
from copy import copy
from types import SimpleNamespace
from unittest.mock import patch

logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import OuterRef, Subquery
from django.utils import timezone

from colaboradores.models import Colaborador
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados import juizes as j
from chamados.services import validacao as v
from chamados.services.carga_pergunta_viva import (
    carga_da_vida, LinhasLidas,
)
from chamados.services.pergunta_no_app import particao_do_app
from escala.models import EscalaColaborador
from escala.alimentacao import vinculos_dos_dias
from ponto.models import Batida
from ponto.janelas import janela_fechamento
from ponto import turnos

PD = PerguntaDisputa
D = DecisaoPergunta
EC = EscalaColaborador
COMPETENCIAS = (202611, 202612)
MARCO_REAL = j._marco_esperado_da_grade
UM = dt.timedelta(days=1)

ESTADOS = (
    'ja_validada',
    'recusada',
    'aguardando_decisao',
    'sem_resposta',
)

MEDIDAS = (
    'universo',
    'sem_vinculo_do_dia',
    'sem_referencia_nos_dois',
    'referencia_mudou',
    'referencia_igual',
    'respostas_mensuradas',
    'classe_mudou',
    'implausibilidade_mudou',
    'virou_implausivel',
    'deixou_implausivel',
    'elegibilidade_lote_mudou',
    'entrou_no_lote',
    'saiu_do_lote',
    'recusa_porta_mudou',
    'resultados_iguais',
    'validada_virou_implausivel',
    'validada_virou_implausivel_com_plantio',
    'validada_virou_implausivel_sem_plantio',
    'validada_virou_implausivel_com_plantio_vivo',
    'recusada_deixou_implausivel',
    'recusada_indicio_implausivel_deixou_implausivel',
    'recusada_indicio_implausivel_com_plantio',
    'recusada_indicio_implausivel_sem_plantio',
    'recusada_indicio_implausivel_com_plantio_vivo',
    'recusa_indicio_sem_ato',
    'recusada_sem_resposta_recuperavel',
    'aberta_sem_resposta',
    'aberta_sem_resposta_referencia_mudou',
    'empate_vinculo_hoje',
)


def prazo(*args):
    raise SystemExit(2)


def chave(p):
    return p.disputa.colaborador_id, p.data_evento


def tipo_marco(p):
    # Mesmo direcionamento de delta_da_resposta: juizes.py:2145.
    return 'E' if p.motivo in (
        'saida_sem_entrada', 'intervalo_volta', 'ancora_ausente',
    ) else 'S'


def marco_com_vinculo(p, ec, celulas=None):
    # Executa integralmente o leitor de juizes.py:2090.
    # Substitui somente a alimentação da consulta do vínculo.
    escolhido = ec

    if ec is not None and celulas is not None:
        escolhido = SimpleNamespace(
            tipo_escala=SimpleNamespace(
                marcos_do_dia=lambda d: ec.marcos_do_dia(
                    d, celulas=celulas,
                ),
            ),
        )

    consulta = SimpleNamespace(
        order_by=lambda *args: SimpleNamespace(
            first=lambda: escolhido,
        ),
    )

    with patch.object(
        EC.objects, 'filter', new=lambda **kwargs: consulta,
    ):
        return MARCO_REAL(p, tipo_marco(p))


def foto_da_resposta(p):
    # models.py:5150 e models.py:5125.
    leitura = D.composta(p)
    respondida = j.pergunta_respondida(leitura)
    atos, reducao = D._reais_reduzidos(p)

    if leitura.validada_em is not None:
        return 'ja_validada', p if respondida else None, '', False

    fonte_v = reducao['fonte_validada']
    fonte_r = reducao['fonte_respondida']

    if respondida:
        if (
            fonte_v is not None
            and fonte_v.ato == D.DEVOLUCAO
            and fonte_v.ato_em >= leitura.respondida_em
            and fonte_v.ato_texto == p.resposta_colab
        ):
            return 'recusada', p, fonte_v.ato_motivo, False

        if p.recusa_motivo and not p.pendencia_admin:
            return 'recusada', p, p.recusa_motivo, True

        return 'aguardando_decisao', p, '', False

    # A recusa humana retira a resposta da projeção.
    # disputa_emissao.py:1867.
    if fonte_r is not None and fonte_r.ato == D.RECUSA:
        recusa = fonte_r
        anterior = copy(p)
        anterior.resposta_colab = recusa.ato_texto
        anterior.respondida_em = recusa.respondida_original_em
        anterior.validada_em = recusa.validada_original_em
        anterior.validada_por_id = recusa.validada_original_por_id

        anteriores = [
            a for a in atos
            if (a.ato_em, a.pk) < (recusa.ato_em, recusa.pk)
        ]
        anterior._prefetched_objects_cache = {
            'decisoes': LinhasLidas(anteriores),
        }

        if j.pergunta_respondida(D.composta(anterior)):
            return 'recusada', anterior, recusa.ato_motivo, False

        return 'recusada', None, recusa.ato_motivo, False

    if p.recusa_motivo and not p.pendencia_admin:
        return 'recusada', None, p.recusa_motivo, True

    return 'sem_resposta', None, '', False


def indicio_implausivel(motivo):
    return 'implausivel' in v._sem_acento(motivo or '').lower()


def carregar_conflitos(fotos, slots):
    # Universo real de batidas apuráveis: ponto/turnos.py:2992.
    # Carrega por mês do slot, inclusive data_hora fora da competência.
    grupos = defaultdict(list)
    perto = dt.timedelta(minutes=v.CONFLITO_LOTE_MIN)

    for p in fotos:
        slot = slots[p.pk]
        if slot.motivo == 'SLOT':
            grupos[(slot.ts.year, slot.ts.month)].append(
                (p.disputa.colaborador_id,
                 slot.ts - perto, slot.ts + perto)
            )

    conflitos = {}

    for janelas in grupos.values():
        ids = {cid for cid, _, _ in janelas}
        ini = min(a for _, a, _ in janelas)
        fim = max(b for _, _, b in janelas)

        por_colab = defaultdict(list)
        linhas = turnos.batidas_apuraveis(None, ini, fim).filter(
            colaborador_id__in=ids,
        ).values_list('colaborador_id', 'timestamp')

        for cid, ts in linhas:
            por_colab[cid].append(ts)

        for cid, a, b in janelas:
            instantes = por_colab[cid]
            pos = bisect_left(instantes, a)
            conflitos[(cid, a, b)] = (
                pos < len(instantes) and instantes[pos] <= b
            )

    return conflitos


def julgar(p, referencia):
    # Juízes reais: juizes.py:2244,2265;
    # validacao.py:1308 e guarda de validacao.py:794.
    with patch.object(
        j, '_marco_esperado_da_grade',
        new=lambda perg, tipo: referencia,
    ):
        c = j.classificar_resposta_validacao(p)
        imp = bool(j.motivo_implausivel_validacao(p))
        lote = v.classe_do_lote(p)[0] == v.LOTE_A

        return SimpleNamespace(
            classe=c['classe'] if c else None,
            implausivel=imp,
            lote=lote,
            recusa_porta=imp,
        )


def contagem(pares):
    colaboradores = sorted({cid for cid, _ in pares})
    perguntas = sorted({pk for _, pk in pares})

    return {
        'colaboradores': len(colaboradores),
        'perguntas': len(perguntas),
        'colaborador_pks': colaboradores,
        'pergunta_pks': perguntas,
    }


def emitir(resultados):
    for comp in COMPETENCIAS:
        for medida in MEDIDAS:
            linha = {
                'competencia': comp,
                'medida': medida,
                'total': contagem(
                    resultados[comp, medida, 'total'],
                ),
            }

            for estado in ESTADOS:
                linha[estado] = contagem(
                    resultados[comp, medida, estado],
                )

            print(json.dumps(linha, separators=(',', ':')))

    print('FIM')


def medir(agora):
    ontem = timezone.localdate(agora) - UM
    resultados = defaultdict(set)

    def marca(comp, medida, estado, p):
        par = (p.disputa.colaborador_id, p.pk)
        resultados[comp, medida, 'total'].add(par)
        resultados[comp, medida, estado].add(par)

    # Reproduz a seleção atual, inclusive a ordenação original.
    # juizes.py:2099-2101.
    atual = (
        EC.objects.filter(
            colaborador_id=OuterRef('pk'), ativa=True,
        )
        .order_by('-data_inicio')
        .values('pk')[:1]
    )

    colabs = {
        c.pk: c for c in Colaborador.objects.select_related(
            'empresa',
        ).annotate(sonda_vinculo_hoje=Subquery(atual))
    }

    janelas = defaultdict(list)

    for cid, c in colabs.items():
        for comp in COMPETENCIAS:
            ano, mes = divmod(comp, 100)
            ini, fim = janela_fechamento(mes, ano, c.empresa)
            fim = min(fim, ontem)

            if ini <= fim:
                janelas[cid].append((comp, ini, fim))

    limites = [
        (ini, fim)
        for js in janelas.values()
        for _, ini, fim in js
    ]

    if not limites:
        return resultados

    ini_global = min(ini for ini, _ in limites)
    fim_global = max(fim for _, fim in limites)

    perguntas = []
    competencia = {}

    qs = PD.objects.filter(
        tipo_resposta__in=('hora', 'data_hora'),
        data_evento__range=(ini_global, fim_global),
    ).select_related(
        'disputa__colaborador',
        'disputa__chamado',
        'chamado_destino',
        'celula',
    ).prefetch_related('decisoes')

    for p in qs.iterator(chunk_size=1000):
        cid, dia = chave(p)
        comp = next(
            (n for n, a, b in janelas[cid] if a <= dia <= b),
            None,
        )

        if comp is None:
            continue

        if j._marco_faltante(
            p.chamado_destino, p.motivo, tipo_marco(p),
        ):
            continue

        p.disputa.colaborador = colabs[cid]
        perguntas.append(p)
        competencia[p.pk] = comp

    if not perguntas:
        return resultados

    pares = {chave(p) for p in perguntas}
    ids = {cid for cid, _ in pares}

    # Juíza do vínculo do dia, com sua alimentação oficial.
    # escala/alimentacao.py:346-370.
    donos = vinculos_dos_dias(pares)

    antigas = defaultdict(list)
    for ec in EC.objects.filter(
        colaborador_id__in=ids, ativa=True,
    ).select_related('tipo_escala').order_by('-data_inicio'):
        antigas[ec.colaborador_id].append(ec)

    por_pk = {
        ec.pk: ec for es in antigas.values() for ec in es
    }

    # Seleção das perguntas realmente pendentes no aplicativo.
    # pergunta_no_app.py:49-79,106-119.
    pendentes_pre = particao_do_app(perguntas)['pendentes']
    vivas_sql = set(PD.objects.filter(
        PD.q_vivas(),
        pk__in=[p.pk for p in pendentes_pre],
    ).values_list('pk', flat=True))

    candidatas = [
        p for p in pendentes_pre if p.pk in vivas_sql
    ]

    pares_tranca = [
        (p.disputa.colaborador, j._dia_de_turno_da_pergunta(p))
        for p in candidatas
    ]

    trancados = {
        (c.pk, dia)
        for (c, dia), t in zip(
            pares_tranca, j.dias_trancados(pares_tranca),
        )
        if t
    }

    tarefa = SimpleNamespace(
        _cadastro={cid: colabs[cid] for cid in ids},
        ini=ini_global,
        fim=fim_global,
        agora=agora,
        _trancado=trancados,
    )

    carga = carga_da_vida(tarefa, candidatas)

    abertas = {
        p.pk for p in candidatas
        if j.pergunta_viva(
            p, hoje=timezone.localdate(agora),
            carga=carga, agora=agora,
        )
    }

    # Mesma derivação do slot usada pelo lote, com as fontes
    # carregadas. O slot não depende do marco de juizes.py:2090.
    carga_slot = SimpleNamespace(
        agora=None,
        slots={},
        grade=carga.grade,
        vinculo=carga.vinculo,
        celulas=carga.celulas,
    )

    fotos = {}
    respostas = []

    for p in perguntas:
        info = foto_da_resposta(p)
        fotos[p.pk] = info

        if info[1] is not None:
            respostas.append(info[1])

    slots = {
        p.pk: j._slot_esperado(p, carga=carga_slot)
        for p in respostas
    }

    conflitos = carregar_conflitos(respostas, slots)

    def batidas_perto(colab, ini, fim):
        return SimpleNamespace(
            exists=lambda: conflitos[(colab.pk, ini, fim)],
        )

    # Testemunha explícita de plantio: ponto/models.py:45.
    plantadas = set()
    plantadas_vivas = set()

    for pk, retratada in Batida.objects.filter(
        pergunta_origem_id__in=competencia,
    ).values_list('pergunta_origem_id', 'retratada_em'):
        plantadas.add(pk)
        if retratada is None:
            plantadas_vivas.add(pk)

    def marca_plantio(comp, prefixo, estado, p):
        sufixo = (
            '_com_plantio'
            if p.pk in plantadas else '_sem_plantio'
        )
        marca(comp, prefixo + sufixo, estado, p)

        if p.pk in plantadas_vivas:
            marca(comp, prefixo + '_com_plantio_vivo', estado, p)

    with patch.object(
        j, '_slot_esperado', new=lambda p: slots[p.pk],
    ), patch.object(
        turnos, 'batidas_apuraveis', new=batidas_perto,
    ):
        for p in perguntas:
            comp = competencia[p.pk]
            cid, dia = chave(p)
            estado, foto, motivo, indicio_sem_ato = fotos[p.pk]

            velho_ec = por_pk.get(colabs[cid].sonda_vinculo_hoje)
            novo_ec = donos[cid, dia]

            velho = marco_com_vinculo(p, velho_ec)
            novo = marco_com_vinculo(
                p, novo_ec, celulas=carga.celulas,
            )

            def m(medida):
                marca(comp, medida, estado, p)

            m('universo')

            es = antigas[cid]
            if len(es) > 1 and es[0].data_inicio == es[1].data_inicio:
                m('empate_vinculo_hoje')

            if novo_ec is None:
                m('sem_vinculo_do_dia')

            if velho is None and novo is None:
                m('sem_referencia_nos_dois')

            m('referencia_mudou' if velho != novo else 'referencia_igual')

            if p.pk in abertas:
                m('aberta_sem_resposta')
                if velho != novo:
                    m('aberta_sem_resposta_referencia_mudou')

            if indicio_sem_ato:
                m('recusa_indicio_sem_ato')

            if foto is None:
                if estado == 'recusada':
                    m('recusada_sem_resposta_recuperavel')
                continue

            m('respostas_mensuradas')

            a = julgar(foto, velho)
            b = julgar(foto, novo)

            if a.classe != b.classe:
                m('classe_mudou')

            if a.implausivel != b.implausivel:
                m('implausibilidade_mudou')

                if b.implausivel:
                    m('virou_implausivel')
                else:
                    m('deixou_implausivel')

            if a.lote != b.lote:
                m('elegibilidade_lote_mudou')
                m('entrou_no_lote' if b.lote else 'saiu_do_lote')

            if a.recusa_porta != b.recusa_porta:
                m('recusa_porta_mudou')

            if vars(a) == vars(b):
                m('resultados_iguais')

            if (
                estado == 'ja_validada'
                and not a.implausivel and b.implausivel
            ):
                m('validada_virou_implausivel')
                marca_plantio(
                    comp, 'validada_virou_implausivel', estado, p,
                )

            if (
                estado == 'recusada'
                and a.implausivel and not b.implausivel
            ):
                m('recusada_deixou_implausivel')

                if indicio_implausivel(motivo):
                    m('recusada_indicio_implausivel_deixou_implausivel')
                    marca_plantio(
                        comp, 'recusada_indicio_implausivel', estado, p,
                    )

    return resultados


signal.signal(signal.SIGALRM, prazo)
signal.alarm(570)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '120s'")
            cursor.execute("SELECT CURRENT_TIMESTAMP")
            agora = cursor.fetchone()[0]

        with patch.object(timezone, 'now', new=lambda: agora):
            resultados = medir(agora)

    emitir(resultados)

except Exception:
    print('FALHA', 1)
    raise SystemExit(1)

finally:
    signal.alarm(0)
```

**Suposições**

- Competências pelo corte de cada empresa, até ontem pelo relógio do banco, conforme o recorte de x_2. `app/ponto/janelas.py:66`
- A regra de classificação permanece integralmente na função original. `app/chamados/juizes.py:2244`
- Elegibilidade significa pertencer à classe A do lote, inclusive conflito com batida próxima. `app/chamados/services/validacao.py:1308`
- Recusa na porta mede a guarda sem confirmação, condicionada à chegada nela. Resultado integral da materialização e guarda da irmã [nao verificado]. `app/chamados/services/validacao.py:794`, `app/chamados/services/materializacao.py:219`
- Recusas humanas recuperam a resposta do ato anterior. Motivo textual e recusa sem ato são indícios. A guarda imediata não persiste sua negativa. `app/chamados/services/disputa_emissao.py:1867`, `app/chamados/services/validacao.py:794`
- Aguardando decisão significa resposta vigente sem validação ou recusa identificada. `app/chamados/models.py:5150`
- Plantio comprovado pela FK, inclusive retratado, com contador adicional de plantio vivo. `app/ponto/models.py:45`
- Perguntas pendentes medem divergência da referência esperada. A API entrega texto persistido; alteração efetivamente exibida ao colaborador [nao verificado]. `app/api/views.py:2488`
- Empates na ordenação do vínculo ativo são identificados separadamente. Desempate exato [nao verificado]. `app/chamados/juizes.py:2099`
- Execução, desempenho na sombra e contagens resultantes [nao verificado].

## 19/12 16:02 · sessao 6d0fd182848f · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: vermelho | proximo: completar x_2 e reconferir | onde: CLAUDE.md:233

## DIVERGENCIA

**1. x_2 omite a vigencia expressa do item (3) de x_1.** O aval alcanca toda obra viva na proxima colheita, enquanto a ENTRADA-DE-OBRA vigente fala em obra nova. A omissao perde uma condicao do aval e fere a LEI-AKITA 9. (`x_1_aval.txt:4`, `CLAUDE.md:233`, `CLAUDE.md:30`)

Frase corrigida, ao final das emendas:

> Vale ja para toda obra viva, na proxima colheita de verificador dela.

**2. A frase vizinha da quarta pergunta precisa comportar o destino em fatia.** Trocar apenas "tres" por "quatro" deixa a regra geral de registrar a "saida simples" e fechar, embora o novo item (4) determine incorporar uma fatia à dona. O PRINCIPIO exige nome canonico e registro da fatia k/N. (`CLAUDE.md:170-171`, `CLAUDE.md:237-238`, `x_1_aval.txt:2`)

Frase corrigida:

> Passou nas quatro = obra; senao, registra o destino definido pelas perguntas no RELATO e no BACKLOG e fecha a entrada como obra independente. [nao verificado]

## NOTA — Conferencia das referencias

| Referencia | Resultado |
|---|---|
| ENTRADA-DE-OBRA-1112-1620 | Confere. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:2964`. |
| LACO-PARA-SOZINHO-1112-0750 | Confere. `CLAUDE.md:204-217`, `app/docs/BACKLOG.md:2956`. |
| LACO-SUITE-1112-0820 | Confere. `CLAUDE.md:214`, `app/docs/BACKLOG.md:2958`. |
| MOTOR-VIRA-FATIA-V4-1912-1150 | Confere, inclusive 19/12 às 11:50, as duas classes barradas e o destino na DIA. `app/docs/CORTES.md:834-835`. |
| Encerramento da MOTOR | Registrado às 11:54. `app/docs/BACKLOG.md:2553`. |

As 14 versoes em 19/12, os arquivos do `onde:` dos dois laudos e o nao disparo efetivo do laco permanecem [nao verificado]. O ganho esperado tambem permanece [nao verificado].

## NOTA — Compatibilidade de x_1 com a lei

- **PRINCIPIO 7b:** compativel. A absorcao pela dona respeita o destino de ESTRUTURA elegivel, mantendo os criterios de bloqueio por achado e os destinos de CADASTRO e BATIDA. `CLAUDE.md:157-174`.
- **PARADA 2 e LEI-AKITA 9:** o encaixe como fatia e a decisao do laco permanecem sujeitos ao escopo literal e aos atos que exigem `!`. `CLAUDE.md:193-196`, `CLAUDE.md:30`.
- **PARADA 3 e L-117:** compativel. Trata-se de corte literal, com decisao pela lei viva e sem numeracao de lei por iniciativa do Code. `CLAUDE.md:197-203`, `app/docs/LEIS.md:140`.
- **PARADA 4 e B3:** compativel. A pausa de construtor decorre do laco. A liberacao do B3 segue seu rito proprio. `.claude/skills/paradas-e-avais/SKILL.md:20-38`, `bin/disjuntor.py:2473-2505`.
- **PARADA 5:** o encaixe em obra dona cabe na autonomia tecnica ja escrita. `.claude/skills/paradas-e-avais/SKILL.md:39-46`.
- **MENOS-E-MAIS:** compativel com a emenda de conduta e o aproveitamento da colheita existente. `CLAUDE.md:175-180`, `CLAUDE.md:217-218`.
- **PETREA:** o rito indicado confere para esta nova fatia. `CLAUDE.md:297-305`, `app/docs/BACKLOG.md:2986`.

## NOTA — Encaixe e demais textos

- **Item (a):** a ancora textual existe em `CLAUDE.md:217`. Convem explicitar que a falta de prova de arquivo ou contagem impede o gatilho por arquivo, preservando o gatilho independente por classe. Ajustar tambem "a condicao usa" para "os gatilhos usam".
- **Item (b):** o lugar correto e imediatamente depois de "nunca mecanismo.", antes de "Passou nas tres". As tres perguntas anteriores permanecem cumulativas. `CLAUDE.md:233-238`. [nao verificado]
- **.ref:** acrescentar o novo identificador depois da linha 60, preservando a ordenacao exigida pelo selo. `bin/tests/claude_md_regras.ref:60-61`, `bin/tests/test_claude_md_regras_preservadas.sh:11`, `bin/tests/test_claude_md_regras_preservadas.sh:53-54`.
- **Skills:** `cura-e-selos` ja manda registrar classe e remete ao LACO nos seus proprios termos. `codex-e-agentes` ja define a colheita conforme bloqueios. Ambas permanecem coerentes. `.claude/skills/cura-e-selos/SKILL.md:42-50`, `.claude/skills/codex-e-agentes/SKILL.md:61-72`.
- **Hooks:** a porta B3 e independente do novo gatilho de conduta. `bin/disjuntor.py:4363-4366`. Outra implementacao mecanica do LACO [nao verificado].

**Atencao a duas emendas anteriores ainda sem incorporacao ao texto do CLAUDE.md:**

- **LACO-MEDE-IMPACTO-1712-1530:** toda decisao de laco deve medir QUANTO AFETA antes de escolher o destino. `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2964`.
- **FOLHA-ESTRATIFICA-1712-1845:** QUANTO AFETA deve ser respondido por estratificacao, inclusive em abertura, LACO e BO. `app/docs/CORTES.md:743`, `app/docs/BACKLOG.md:2634`.

Esses dois cortes integram a lei viva que o novo laco deve consultar. A expressao "mesmo rito" preserva sua aplicabilidade. `CLAUDE.md:215-226`.

## 19/12 16:02 · sessao a8c386d05461 · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a condicao das obras antigas e reconferir; PETREA ja liberada | onde: CLAUDE.md:30–31,233–238

## DIVERGÊNCIA

**1. A frase de x_3 amplia a condição das obras antigas.** O aval diz «que nunca passou pela ENTRADA-DE-OBRA». A frase proposta diz «sem registro de entrada». A ausência de registro não comprova que a obra nunca passou pela avaliação. Aplica-se o escopo literal da LEI-AKITA 9. (CLAUDE.md:30–31,233–238) [nao verificado]

**Frase corrigida pela lei escrita:**

> LACO-MEDE-IMPACTO (corte Ronald LACO-MEDE-IMPACTO-1712-1530): antes de decidir o LACO e na proxima colheita de obra aberta antes de 11/12 que nunca passou pela ENTRADA-DE-OBRA, o Codex responde a pergunta (2) pela funcao real, em colabs e minutos por competencia. Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso, respeitados a MENOS-E-MAIS, os bloqueios e portoes vigentes; nos demais casos, segue o rito atual. [nao verificado]

A redação explicita as duas condições cumulativas do limite e preserva o destino previsto pelo aval. (CLAUDE.md:175–180,212–226,235–236; app/docs/CORTES.md:736)

## NOTAS

### 1. Referências e horários

- LACO-MEDE-IMPACTO, 17/12 às 15:30, confere com o corte registrado. (app/docs/CORTES.md:736)
- CLAUDE.md:214 pertence ao item (c). A decisão está nas linhas 215–218. A ENTRADA começa na linha 233 e a pergunta 2 está nas linhas 235–236.
- A PETREA pousou em 18/12 às 20:07. `416c4bc7e` é o commit da candidata e `4ea9994d6` é o merge registrado. A espera apontada por x_2 está vencida. (app/docs/RELATO.md:30,11375,11500; app/docs/BACKLOG.md:2986)
- Os oito casos nas competências 08 a 10 e zero na 11 constam da medida registrada. A conferência posterior encontrou diferenças na 11 em outro universo. Os 24 dias e aproximadamente 245 voltas, como contagem independentemente comprovada, ficam [nao verificado]. (app/docs/RELATO.md:124,207; app/docs/CORTES.md:736)

### 2. Compatibilidade com as leis

A ressalva de x_3 resolve a divergência principal de x_2.

| Lei | Conferência |
|---|---|
| PRINCIPIO 7b | Dinheiro errado, regressão, bug provado e PRONTO pendente continuam bloqueando, independentemente do número de afetados. CLAUDE.md:158–170 |
| PARADA 2 e AKITA 9 | Os atos sujeitos a `!` continuam sujeitos à autorização literal. CLAUDE.md:30–31,189–192 |
| PARADA 3 e L-117 | Há corte literal registrado. A correção pela lei escrita é permitida. CLAUDE.md:193–203,222–228; app/docs/LEIS.md:140,538 |
| PARADA 4 e B3 | Permanecem as condições de liberação do merge de mão única. .claude/skills/paradas-e-avais/SKILL.md:19–38 |
| PARADA 5 | Bug provado com alternativas de cura segue a mais restritiva. .claude/skills/paradas-e-avais/SKILL.md:40–46 |
| MENOS-E-MAIS | A trava na origem continua obrigatória quando aplicável. CLAUDE.md:175–180 |

### 3. Inserção

**Lugar correto.** Imediatamente depois de `PAREI so em lei ou !`, em parágrafo próprio com a mesma indentação, antes de ENTRADA-DE-OBRA. As duas frases vizinhas permanecem legíveis. (CLAUDE.md:232–233)

### 4. Textos relacionados e selos

- **CLAUDE.md:175–180,235–236.** Preservar a MENOS-E-MAIS e a medida da pergunta 2. O corte acrescenta minutos por competência à decisão de laço.
- **FOLHA-ESTRATIFICA-1712-1845.** O corte posterior acrescenta estratificação à pergunta 2, inclusive para LACO e BO. A obra de medição foi encerrada, mas não há revogação expressa da regra geral no corte de encerramento. (app/docs/CORTES.md:743; app/docs/BACKLOG.md:2634; app/docs/PROMPTS.md:3985)
- **CASO-DE-ORIGEM-1812-0825.** Acrescenta a conferência do caso de origem ao LACO e ao PRONTO. (app/docs/CORTES.md:747)
- **REGISTRO-LIMPO.** Repete o limite de redução e também se submete ao PRINCIPIO 7b. (app/docs/CORTES.md:792; CLAUDE.md:158–170)
- **Skill cura-e-selos.** Remete ao LACO nos seus próprios termos. Compatível com a inserção. (.claude/skills/cura-e-selos/SKILL.md:50)
- **Referências dos selos.** Acrescentar os novos nomes a `claude_md_regras.ref` e atualizar `claude_md_linhas.ref` no mesmo commit, conforme o selo existente. (bin/tests/test_claude_md_regras_preservadas.sh:9–11,54–56,116–121)
- **Wrapper e hooks.** A escrita do CLAUDE.md da raiz pelo Codex já está habilitada, com mão única e APROVA-DIFF. (bin/codex_pergunta.sh:324–358,961–963; bin/commit_msg.sh:31–51)

A aplicação da régua de colabs e minutos a obras exclusivamente de instrumento permanece [nao verificado]. Nenhum arquivo foi alterado. O hash da cópia não pôde ser confirmado por Git [nao verificado].

## 19/12 15:59 · sessao 7a75f46a292f · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/core/live_cell.py:23

## Entrega

- **D1.** Registro exige ação RBAC. O despachante consulta `tem_acao` antes do renderizador e devolve 403 vazio na recusa. `app/core/live_cell.py:14-30`
- **D2.** `colab-status` declara `ver_painel_situacional`, conforme a tela hospedeira. `app/colaboradores/painel_cell.py:74`, `app/colaboradores/views.py:2726`
- **D3.** Removidos o renderizador órfão `ultimas-batidas` e seu import. O template `_d2_feed.html` permanece por ter leitor em `app/core/views.py:1158`. Censo no hash confirma o único `data-cell` em `app/templates/colaboradores/partials/_ps_linha.html:1`.
- **D4.** Preservada `montar_linha_colab`. Os testes existentes consultam diretamente a função, conforme `app/colaboradores/tests/test_led_pelo_juiz.py:67`, `app/colaboradores/tests/test_o200c_raio_de_um_sitio.py:148` e `app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:115`.
- **D5.** Seis testes novos, com relógio congelado, cobrindo os casos solicitados. `app/core/tests/test_live_cell_exige_acao.py:14-77`

A catraca L-085 também dependia do módulo excluído. Retirei seus dois registros obsoletos e transferi os testes de sensibilidade para o leitor vivo `dashboard_dados`. `app/ponto/tests/test_contract_no_batida_date.py:427-453`

**Prova executada.** `python3 -m py_compile` retornou rc 0 nos cinco arquivos Python alterados ou criados. Ambos os mutantes passaram em `git apply --check --recount --unidiff-zero`. Suite, RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/live_cell.py::register, testemunha=colaboradores/mixins.py::tem_acao, RED=app/core/tests/test_live_cell_exige_acao.py, quem-mais-le=censo D3/D4, juizes novos=0, padrao=Policy Enforcement Point

## Mutantes

**M1 — Retirar a cobrança do despachante.** Deve produzir 200 onde os testes exigem 403, em `app/core/tests/test_live_cell_exige_acao.py:33`, `:40` e `:46`. [nao verificado]

```diff
diff --git a/app/core/live_cell.py b/app/core/live_cell.py
--- a/app/core/live_cell.py
+++ b/app/core/live_cell.py
@@ -7 +7 @@
-from django.http import HttpResponse, HttpResponseBadRequest, HttpResponseForbidden
+from django.http import HttpResponse, HttpResponseBadRequest
@@ -10,2 +9,0 @@
-from colaboradores.mixins import tem_acao
-
@@ -27,3 +25 @@
-    acao, fn = registro
-    if not tem_acao(request.user, acao):
-        return HttpResponseForbidden()
+    _, fn = registro
```

**M2 — Trocar a ação pela de outra tela.** `test_so_a_acao_do_painel_libera_a_linha` deve falhar na primeira requisição, recebendo 403 em vez de 200. `app/core/tests/test_live_cell_exige_acao.py:46-48` [nao verificado]

```diff
diff --git a/app/colaboradores/painel_cell.py b/app/colaboradores/painel_cell.py
--- a/app/colaboradores/painel_cell.py
+++ b/app/colaboradores/painel_cell.py
@@ -74 +74 @@
-@register('colab-status', 'ver_painel_situacional')
+@register('colab-status', 'ver_dashboard_gestao')
```

Demais motivos esperados do RED, pendentes de execução pelo Code.

| Teste | Mutação que deve fazê-lo falhar | [nao verificado]
|---|---|
| `:56` | Restaurar o registro de `ultimas-batidas`, contrariando o 400 esperado. |
| `:62` | Introduzir ação válida como argumento padrão ou aceitar ação vazia. |
| `:69` | Registrar somente a função ou declarar ação inexistente no RBAC. |

## Diff da cura

```patch
diff --git a/app/colaboradores/painel_cell.py b/app/colaboradores/painel_cell.py
--- a/app/colaboradores/painel_cell.py
+++ b/app/colaboradores/painel_cell.py
@@ -74 +74 @@
-@register('colab-status')
+@register('colab-status', 'ver_painel_situacional')
diff --git a/app/core/apps.py b/app/core/apps.py
--- a/app/core/apps.py
+++ b/app/core/apps.py
@@ -10 +9,0 @@
-        from core import cell  # noqa: F401
diff --git a/app/core/cell.py b/app/core/cell.py
deleted file mode 100644
--- a/app/core/cell.py
+++ /dev/null
@@ -1,20 +0,0 @@
-import datetime
-from core.live_cell import register, render_cell
-from ponto.models import Batida, AlertaGeofence
-
-
-@register('ultimas-batidas')
-def cell_ultimas_batidas(request, ident):
-    hoje = datetime.date.today()
-    ultimas_batidas = list(
-        Batida.objects.filter(timestamp__date=hoje)
-        .select_related('colaborador', 'colaborador__posto')
-        .order_by('-timestamp')[:30]
-    )
-    geofence_hoje = set(
-        AlertaGeofence.objects.filter(batida__timestamp__date=hoje, obsoleto_em__isnull=True)
-        .values_list('batida_id', flat=True)
-    )
-    for b in ultimas_batidas:
-        b.tem_geofence = b.pk in geofence_hoje
-    return render_cell('core/_d2_feed.html', {'ultimas_batidas': ultimas_batidas})
diff --git a/app/core/live_cell.py b/app/core/live_cell.py
--- a/app/core/live_cell.py
+++ b/app/core/live_cell.py
@@ -1,24 +1,32 @@
 """
 live-cell — resolvedor universal de celulas vivas.
 Cada celula tem um endereco "tipo:id". Um renderizador por tipo devolve o HTML
-do fragmento daquela celula. Registrar tipo novo = registrar um renderizador.
+do fragmento daquela celula. Registrar tipo novo exige declarar a acao RBAC.
 Transporte (polling escalonado) e do lado do cliente; aqui so resolve o fragmento.
 """
-from django.http import HttpResponse, HttpResponseBadRequest
+from django.http import HttpResponse, HttpResponseBadRequest, HttpResponseForbidden
 from django.template.loader import render_to_string
 
+from colaboradores.mixins import tem_acao
+
 _RENDERERS: dict = {}
 
-def register(tipo):
+def register(tipo, acao):
+    if not isinstance(acao, str) or not acao.strip():
+        raise TypeError('a celula viva exige uma acao RBAC')
+
     def deco(fn):
-        _RENDERERS[tipo] = fn
+        _RENDERERS[tipo] = (acao, fn)
         return fn
     return deco
 
 def live_cell(request, tipo, ident):
-    fn = _RENDERERS.get(tipo)
-    if fn is None:
+    registro = _RENDERERS.get(tipo)
+    if registro is None:
         return HttpResponseBadRequest(f"celula desconhecida: {tipo}")
+    acao, fn = registro
+    if not tem_acao(request.user, acao):
+        return HttpResponseForbidden()
     html = fn(request, ident)
     if html is None:
         return HttpResponse(status=204)  # nada a mostrar
diff --git a/app/ponto/tests/test_contract_no_batida_date.py b/app/ponto/tests/test_contract_no_batida_date.py
--- a/app/ponto/tests/test_contract_no_batida_date.py
+++ b/app/ponto/tests/test_contract_no_batida_date.py
@@ -199,10 +199,6 @@
 E | contexto_detalhe | 1,2 | timestamp__date__gte=geo_de | Janela civil da evidência de GPS no detalhe.
 E | contexto_detalhe | 1,2 | timestamp__date__lte=geo_ate | Janela civil da evidência de GPS no detalhe.
 
-@ core/cell.py | core
-E | cell_ultimas_batidas | 1 | timestamp__date=hoje | Contador civil de marcações e alertas da tela de hoje.
-E | cell_ultimas_batidas | 1 | batida__timestamp__date=hoje | Contador civil de marcações e alertas da tela de hoje.
-
 @ core/esteira_vigia.py | core
 P | instante_de_ontem | 1 | quando.date() | Escolhe o relógio fixo da suíte pelo dia anterior. [nao verificado]
 
@@ -437,22 +433,24 @@
                          f'Sítios sem registro: {novos}\nRegistros obsoletos: {obsoletos}')
 
     def test_mutante_novo_em_funcao_registrada(self):
-        arquivo = 'core/cell.py'
+        arquivo = 'core/views.py'
         fonte = _fonte(arquivo).replace(
-            '    hoje = datetime.date.today()',
-            '    hoje = datetime.date.today()\n    Batida.objects.filter(timestamp__date=hoje)')
+            '    ultimas = list(',
+            '    Batida.objects.filter(timestamp__date=hoje)\n    ultimas = list(')
         registrados = {chave: dados for chave, dados in ALLOWLIST.items() if chave[0] == arquivo}
         novos, obsoletos = _diferencas(_sitios(arquivo, fonte), registrados)
         self.assertEqual((len(novos), obsoletos), (1, []))
-        self.assertIn('cell_ultimas_batidas [2] timestamp__date=hoje', novos[0])
+        self.assertIn('dashboard_dados [2] timestamp__date=hoje', novos[0])
 
     def test_mutante_registro_obsoleto_na_mesma_funcao(self):
-        arquivo = 'core/cell.py'
-        fonte = _fonte(arquivo).replace('batida__timestamp__date=hoje, ', '')
+        arquivo = 'core/views.py'
+        fonte = _fonte(arquivo).replace(
+            'geo = set(AlertaGeofence.objects.filter(batida__timestamp__date=hoje, ',
+            'geo = set(AlertaGeofence.objects.filter(')
         registrados = {chave: dados for chave, dados in ALLOWLIST.items() if chave[0] == arquivo}
         novos, obsoletos = _diferencas(_sitios(arquivo, fonte), registrados)
         self.assertEqual((novos, len(obsoletos)), ([], 1))
-        self.assertIn('cell_ultimas_batidas [1] batida__timestamp__date=hoje', obsoletos[0])
+        self.assertIn('dashboard_dados [1] batida__timestamp__date=hoje', obsoletos[0])
 
     def test_mutante_localdate_terminal_com_apelido_de_modulo(self):
         fonte = """
diff --git a/app/core/tests/test_live_cell_exige_acao.py b/app/core/tests/test_live_cell_exige_acao.py
new file mode 100644
--- /dev/null
+++ b/app/core/tests/test_live_cell_exige_acao.py
@@ -0,0 +1,77 @@
+"""A celula viva cobra a acao da tela que entrega a mesma linha."""
+from unittest.mock import patch
+
+from django.contrib.auth.models import Permission, User
+from django.test import TestCase
+from django.urls import reverse
+from freezegun import freeze_time
+
+from colaboradores import painel_cell
+from colaboradores.models import Colaborador, Empresa
+from core.live_cell import _RENDERERS, register
+
+
+@freeze_time('2026-12-19 15:00:00')
+class LiveCellExigeAcaoTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        empresa = Empresa.objects.create(razao_social='EMPRESA CELULA VIVA', cnpj='45723174000114')
+        cls.alvo = Colaborador.objects.create(
+            cpf='[cpf]', nome='COLABORADOR ALVO', empresa=empresa, situacao='ativo')
+        cls.comum = User.objects.create_user(username='[cpf]')
+        Colaborador.objects.create(cpf='[cpf]', nome='COLABORADOR LEITOR',
+                                   empresa=empresa, usuario=cls.comum, perfil='colaborador',
+                                   deve_trocar_senha=False)
+        cls.leitor = User.objects.create_user(username='leitor-situacional')
+        cls.acao_painel = Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_painel_situacional')
+        cls.acao_dashboard = Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_dashboard_gestao')
+        cls.leitor.user_permissions.add(cls.acao_painel)
+        cls.url = reverse('core:live_cell', args=['colab-status', cls.alvo.pk])
+
+    def test_anonimo_recebe_403_vazio_antes_de_renderizar(self):
+        with patch.object(painel_cell, 'montar_linha_colab', wraps=painel_cell.montar_linha_colab) as montar:
+            resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+        montar.assert_not_called()
+
+    def test_colaborador_sem_acao_recebe_403_vazio(self):
+        self.client.force_login(self.comum)
+        resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+
+    def test_so_a_acao_do_painel_libera_a_linha(self):
+        self.client.force_login(self.leitor)
+        self.assertContains(self.client.get(self.url), self.alvo.nome, status_code=200)
+
+        # Uma acao real de outra tela nao autoriza esta celula.
+        self.leitor.user_permissions.set([self.acao_dashboard])
+        resposta = self.client.get(self.url)
+        self.assertEqual(resposta.status_code, 403)
+        self.assertEqual(resposta.content, b'')
+
+    def test_tipo_desconhecido_e_celula_orfa_recebem_400(self):
+        for tipo in ('desconhecido', 'ultimas-batidas'):
+            with self.subTest(tipo=tipo):
+                resposta = self.client.get(reverse('core:live_cell', args=[tipo, self.alvo.pk]))
+                self.assertContains(resposta, f'celula desconhecida: {tipo}', status_code=400)
+
+    def test_registro_sem_acao_levanta_type_error(self):
+        with self.assertRaises(TypeError):
+            register('sem-acao')
+        for acao in (None, '', ' '):
+            with self.subTest(acao=acao), self.assertRaises(TypeError):
+                register('sem-acao', acao)
+
+    def test_todo_tipo_registrado_tem_acao_no_catalogo_rbac(self):
+        self.assertTrue(_RENDERERS)
+        for tipo, registro in _RENDERERS.items():
+            with self.subTest(tipo=tipo):
+                self.assertIsInstance(registro, tuple, f'{tipo} deve declarar sua acao')
+                acao, _ = registro
+                self.assertTrue(Permission.objects.filter(
+                    content_type__app_label='colaboradores', codename='rbac_' + acao).exists(),
+                    f'{tipo} declara acao ausente do RBAC: {acao}')
```

Base conferida em `90bcd7bdb85cdee424a6551a0170cd1636ad5d2d`. Entrega escrita na cópia autorizada.

## 19/12 15:58 · sessao 8316fb3ad3c1 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/ponto/views.py:553

Cura entregue na cópia de construção. `python3 -m py_compile` retornou 0 nos cinco arquivos alterados. RED e suite [nao verificado], conforme solicitado. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| D1 | `@acao_required('autorizar_he')` nas três entradas, preservando `@login_required`. `app/ponto/views.py:553,681,733` |
| D2 | Guarda da porta preservada. `app/ponto/portas/he.py:197` |
| D3 | A listagem admite quem tem `ver_folha` ou `autorizar_he`. Os formulários de ciência e prévia já exigem `pode_autorizar`. `app/ponto/views.py:925,986` e `app/templates/ponto/gestao_he.html:61,135,171` |
| D4 | Três REDs com POST real, relógio congelado, cinco dias pendentes de 20 minutos, recusa genérica, ausência de gravação e controle positivo com a ação. `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:18,27,42,72,83,97` |
| D5 | Expectativas dos testes existentes ajustadas para a recusa na entrada. `app/ponto/tests/test_tela_gestao_he_filtros.py:251` e `app/ponto/tests/test_o214_item2_autorizar_periodo.py:652` |
| D6 | Corpos das três views preservados. `app/ponto/views.py:554,682,734` |

O teste direto da porta permanece em `app/ponto/tests/test_tela_gestao_he.py:503`. O ensaio existente do contexto de volta passou a fornecer um usuário autorizado para atravessar o decorator adicional (`app/core/tests/test_volta_ao_contexto.py:132,148`).

## Mutantes RED-CERTO

Cada bloco foi conferido individualmente com `git apply --check --recount --unidiff-zero`. A falha efetiva dos testes ainda depende da execução pelo Code. [nao verificado]

**Mutante 1 — recusa em lote**

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -552,3 +552,2 @@
 @login_required
-@acao_required('autorizar_he')
 def recusar_he_em_lote(request):
```

Teste: `test_RED_recusa_em_lote_exige_acao_antes_de_ler_pendencias`, `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:72`.

Falha esperada na mensagem genérica, pois o lote volta a devolver identificadores e datas dos dias recusados (`app/ponto/views.py:628-629`). [nao verificado]

**Mutante 2 — prévia**

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -680,3 +680,2 @@
 @login_required
-@acao_required('autorizar_he')
 def previa_he_periodo(request):
```

Teste: `test_RED_previa_exige_acao_antes_de_ler_e_ensaiar`, `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:83`.

Falha esperada na asserção de corpo vazio, pois o serviço volta a executar o ensaio e renderizar o formulário com os dados do colaborador (`app/ponto/views.py:716-728`). [nao verificado]

**Mutante 3 — confirmação**

```diff
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -732,3 +732,2 @@
 @login_required
-@acao_required('autorizar_he')
 def autorizar_he_periodo(request):
```

Teste: `test_RED_confirmacao_exige_acao_antes_de_ler_e_confirmar`, `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:97`.

Falha esperada na mensagem genérica, pois a confirmação volta a executar o serviço e pode devolver os valores por rubrica na mensagem de divergência (`app/ponto/services/autorizacao_he_periodo.py:351-355`). [nao verificado]

## Diff entregue

Arquivos na cópia de construção:

- [views.py](ponto/views.py)
- [test_atos_he_exigem_acao_na_entrada.py](ponto/tests/test_atos_he_exigem_acao_na_entrada.py)
- [test_tela_gestao_he_filtros.py](ponto/tests/test_tela_gestao_he_filtros.py)
- [test_o214_item2_autorizar_periodo.py](ponto/tests/test_o214_item2_autorizar_periodo.py)
- [test_volta_ao_contexto.py](core/tests/test_volta_ao_contexto.py)

Diff de produção:

```patch
diff --git a/app/ponto/views.py b/app/ponto/views.py
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1,4 +1,4 @@
-from colaboradores.mixins import tem_acao  # J3 classe-2
+from colaboradores.mixins import acao_required, tem_acao  # J3 classe-2
 from django.shortcuts import render, redirect, get_object_or_404
 from django.http import JsonResponse
 from django.views.decorators.csrf import csrf_exempt
@@ -550,6 +550,7 @@ def decidir_he(request):
 
 
 @login_required
+@acao_required('autorizar_he')
 def recusar_he_em_lote(request):
@@ -677,6 +678,7 @@ def _pedido_de_periodo(request):
 
 
 @login_required
+@acao_required('autorizar_he')
 def previa_he_periodo(request):
@@ -728,6 +730,7 @@ def previa_he_periodo(request):
 
 
 @login_required
+@acao_required('autorizar_he')
 def autorizar_he_periodo(request):
```

Diff completo de código e testes disponível na worktree, incluindo o novo arquivo ainda não rastreado. [nao verificado]

**LEI-AKITA** — origem `app/ponto/views.py:553,681,733`, testemunha `app/colaboradores/mixins.py:323,334`, RED `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:72,83,97`. Juízes novos: 0.

## 19/12 15:56 · sessao 9a630e77749a · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 10 | proximo: medir classes e recusas do item 2, corrigir o marco na origem | onde: app/chamados/juizes.py:2090

## 1. Censo dos 21 itens

A quarta coluna da sonda conta **pares distintos de colaborador e dia**, inclusive nos itens que percorrem perguntas, chamados e turnos. Os números abaixo são colaboradores/dias, respectivamente nas competências 10, 11 e 12. Fonte: `x_1_sonda.py`, função `marca` e impressão final.

Apliquei o corte de dez colaboradores também às consultas históricas que continuam disponíveis. Para a competência fechada, dinheiro efetivamente errado permanece [nao verificado]. `CLAUDE.md:233–239`, `app/docs/LEIS.md:127`.

| Item | 10 · 11 · 12 | O que foi medido, consequência e classificação |
|---|---|---|
| **1** | 0/0 · 89/1626 · 33/426 | **OBRA.** Dias com dono válido excluídos pelo piso visual da gaveta. A migração anterior consulta o dono diário somente depois de elevar o início da janela. O colaborador perde dias no calendário. Leitura pura. `app/ponto/services/espelho.py:43–49`, `app/colaboradores/services/drawer.py:110–124`. |
| **2** | 151/992 · 115/678 · 45/181 | **OBRA.** Dias com pergunta de hora ou data/hora, sem marco explícito no chamado, cujo HH:MM esperado diverge. Inclui diferença entre template vivo e DNA congelado da célula. A referência alimenta classificação, aviso de implausibilidade e aceitação da resposta. Quantidade de respostas, recusas, batidas e valores financeiros alterados [nao verificado]. `app/chamados/juizes.py:2090–2118`, `app/escala/models.py:1245–1280`, `app/chamados/services/validacao.py:794–810`. |
| **3** | 110/2361 · 84/1512 · 29/475 | **OBRA.** Dias sem `AgendaDia` superior em que muda trabalho/folga/indefinido ou horário inicial/final. A agenda semanal exibe essas respostas ao usuário. Sem escrita. `app/colaboradores/views.py:2354–2403`, `app/templates/colaboradores/partials/agenda_modal.html:118–135`. |
| **4** | 0/0 · 0/0 · 0/0 | **NADA.** Comparação do resultado completo de `fatos_do_periodo`, restrita aos casos em que o vínculo ativo cobre as duas extremidades da janela. Nenhuma divergência nesse recorte. Equivalência geral [nao verificado]. `app/colaboradores/services/calendario.py:632–652`. |
| **5** | 56/799 · 33/461 · 13/107 | **OBRA.** Dias com previsão positiva em que muda a presença da linha produzida por `apurar_colab`, devido ao veto da régua. A diferença chega à projeção `FuroDiario`, aos relatórios e à seleção de pessoas para cobrança. A porta grava ou apaga linhas. Quantidade de marcos e cobranças alterados [nao verificado]. `app/escala/services/furos_diarios.py:18–51`, `app/ponto/portas/celula.py:1877–1905`. |
| **6** | 16/304 · 13/199 · 3/33 | **[nao verificado].** Compara existência do vínculo, rótulo da régua e previsão de trabalho em ativos sem apuração. São entradas da classificação mensal. Combinações divergentes podem terminar na mesma classe `sem_dia`. Quantidade de classes efetivamente erradas [nao verificado]. `app/escala/services/furos_diarios.py:240–340`. |
| **7** | 168/1761 · 135/1338 · 106/566 | **[nao verificado].** Dias com batida e marcos diferentes da referência única do diagnóstico, ou diagnóstico inexistente. A sonda também alcança insuficiência de amostra e variação natural de horários. Mudança de mediana, deslocamento ou texto [nao verificado]. O diagnóstico pode alimentar uma causa e nota gravadas pelo flip automático. `app/chamados/services/desvio_escala.py:45–97`, `app/chamados/services/explicador.py:200–204`, `app/ponto/management/commands/flip_automatico.py:70–83`. |
| **8** | 19/19 · 70/461 · 29/170 | **OBRA.** Dias sem turno fechado cuja pertinência à lista `dias_furo_antes` diverge. A lista de referência da troca está errada para os dias medidos. Sua contagem alimenta a frase apresentada e registrada no histórico quando ocorre a troca. As diferenças podem se compensar na contagem. Frases e atos efetivamente alterados [nao verificado]. `app/escala/services/impacto_troca.py:22–48`, `app/colaboradores/services/vinculo.py:168–176`, `app/colaboradores/services/vinculo.py:377–386`. |
| **9** | 2/2 · 8/12 · 2/4 | **OBRA.** Dias de chamados vivos em que o PK do vínculo e o diagnóstico completo de `_completude` divergem. O detalhe exibido pode ficar errado. A decisão de reconciliar consulta núcleo e catálogo. `--apply` pode persistir o diagnóstico; o cron roda em alarme. Dez colaboradores distintos nas três competências, nove nas abertas. `app/ponto/management/commands/reconciliar_fantasmas.py:179–194`, `app/ponto/management/commands/reconciliar_fantasmas.py:229–300`, `app/config/crons.py:427`. |
| **10** | 0/0 · 0/0 · 0/0 | **NADA.** Mede chamados vivos de intervalo cujo colaborador está em operação, sem ativo hoje, com dono no fato, premissa morta e condições de reconciliação satisfeitas. Zero casos. A apuração efetiva já lê a célula. `app/ponto/management/commands/detectar_intervalo_ausente.py:29–88`, `app/ponto/management/commands/detectar_intervalo_ausente.py:117–145`. |
| **11** | 0/0 · 2/6 · 3/22 | **[nao verificado].** Divergência de PK do template em pessoas com suspeita na grade da competência. É comparação de objeto. A métrica real usa uma janela móvel de 31 dias e outros filtros. Quatro colaboradores distintos nas abertas. Mudança do resultado ou do snapshot [nao verificado]. `app/inteligencia/calculadores.py:319–345`, `app/inteligencia/metricas.py:36–57`. |
| **12** | 130/1769 · 103/1129 · 38/309 | **NADA.** Dias com `FuroDiario` cujo multiconjunto de templates ativos difere do singleton do dono. Mede atribuição potencialmente errada ou multiplicada. O eixo template de `ranking()` carece de leitor de produção encontrado. As telas atuais usam `ranking_colabs`. Consumidores externos [nao verificado]. `app/escala/services/furos_diarios.py:116–158`, `app/relatorios/views.py:1704–1705`, `app/relatorios/views_pend.py:23–26`. |
| **13** | 187/4567 · 111/2390 · 30/520 | **OBRA.** Replica em cada dia coberto a divergência de PK entre o vínculo da lista e a referência da competência. É comparação de objeto, mas a coluna exibe também a data de início, única por colaborador. Portanto pode apresentar início e escala incorretos. Sem escrita. `app/ponto/services/fechamento_lista.py:70–76`, `app/templates/ponto/_fech_linha.html:38–44`, `app/escala/models.py:1150–1151`. |
| **14** | 12/36 · 9/28 · 6/11 | **OBRA.** Células geradas de trabalho cuja pertinência à lista de contradições com o template muda. Onze colaboradores distintos nas abertas. O comando publica contador e lista detalhada. Variação líquida do contador [nao verificado]. Sem escrita. `app/escala/management/commands/celulas_contra_o_template.py:25–41`, `app/escala/management/commands/celulas_contra_o_template.py:64–69`, `bin/placar_code.sh:261–263`. |
| **15** | 47/682 · 31/411 · 13/104 | **[nao verificado].** Divergência na jornada declarada ou nos períodos calculados por célula. O alerta C2 exige pelo menos oito dias completos e média discrepante acima de 45 minutos. A sonda mede entradas, sem calcular novamente o alerta. Mudança de tela/PDF [nao verificado]. `app/escala/services/cadastro_realidade.py:270–325`, `app/escala/views.py:760–762`. |
| **16** | 0/0 · 13/25 · 2/3 | **[nao verificado].** Observações de turnos curtos de fim de semana atribuíveis a outro template/posto ou sem contribuição. Quatorze colaboradores distintos nas abertas. O pareamento e a seleção dos vínculos elegíveis da função real diferem dos usados pela sonda. Mudança dos agregados publicados [nao verificado]. `app/escala/services/meio_periodo.py:152–223`, `app/api/views_mensageria.py:1390–1417`. |
| **17** | 0/0 · 0/0 · 0/0 | **NADA.** Divergência booleana sobre override de fim de semana com jornada de até seis horas, em chamados vivos. Zero casos. O comando possui escrita auditada de fechamento quando executado com `--apply`. `app/ponto/management/commands/fechar_chamados_meio_periodo.py:60–115`. |
| **18** | 14/416 · 9/207 · 1/25 | **OBRA.** Em pessoas com HE gravada, conta dias cobertos cujo ciclo difere da referência da competência. Quando a consulta filtra por ciclo, inclui ou exclui pessoas e suas horas dos totais apresentados. Dezoito colaboradores distintos nas três competências, nove nas abertas. Sem alteração das HE gravadas ou do TXT. `app/folha/services/ranking_he.py:130–159`, `app/api/views_mensageria.py:1645–1662`. |
| **19** | 120/1573 · 88/988 · 35/316 | **[nao verificado].** Compara modalidade livre/fixa e intervalo declarado usados para alimentar o juiz de realizado. O contador real percorre todos os vínculos ativos. A sonda considera apenas o primeiro. A diferença efetiva em minutos, bordas e residual ata × juiz permanece [nao verificado]. Contador de leitura. `app/ponto/services/bordas_realizado.py:54–89`, `app/ponto/turnos.py:690–778`. |
| **20** | 53/511 · 39/400 · 17/124 | **[nao verificado].** Dias com batidas em que quantidade/identidade dos templates ativos de duração diverge do dono do dia. Mede seleção de objetos e modalidade; a sonda sequer compara numericamente as bordas. Mudança da quantidade de pausas abaixo do piso [nao verificado]. Diagnóstico informativo na API de prontidão. `app/ponto/services/piso_intervalo.py:18–62`, `app/api/views_mensageria.py:286`. |
| **90** | 290/2706 · 385/3694 · 455/4525 | **OBRA, pd1 em andamento.** Dias de perguntas em disputas abertas cujo colaborador está fora da visibilidade de pelo menos um usuário ativo. A rota entrega nome e link da gaveta a partir do coletor global. Exposição potencial comprovada pelo código; acessos efetivos [nao verificado]. Sem escrita. `app/colaboradores/views.py:3168–3183`, `app/chamados/relatorios_disputa.py:33–55`, `app/templates/colaboradores/partials/pendencias_disputa.html:9–11`. |

Fonte numérica da tabela: `x_2_saida.txt:3–65`, conforme os respectivos blocos em `x_1_sonda.py`.

## 2. Resultado da ENTRADA-DE-OBRA

Pela regra de `CLAUDE.md:233–239`:

- **OBRA — 10 itens:** 1, 2, 3, 5, 8, 9, 13, 14, 18 e 90.
- **CORREÇÃO PEQUENA — 0 itens.**
- **NADA — 4 itens:** 4, 10, 12 e 17.
- **[nao verificado] — 7 itens:** 6, 7, 11, 15, 16, 19 e 20.

Os itens 9 e 18 contam para o corte porque os chamados continuam vivos e a consulta histórica de HE continua disponível. Se o recorte fosse exclusivamente das competências abertas, ambos teriam nove colaboradores. `app/ponto/management/commands/reconciliar_fantasmas.py:140–194`, `app/api/views_mensageria.py:1645–1662`.

Nos itens 2 e 8, a promoção deve-se à divergência medida no marco de referência e na pertinência à lista de furos, respectivamente. A repercussão nos resultados finais ainda precisa ser medida antes da construção. `app/chamados/juizes.py:2090–2118`, `app/escala/services/impacto_troca.py:37–48`, `CLAUDE.md:35–36`.

**Dinheiro:** nenhum item da sonda demonstrou diferença em rubrica, valor gravado ou TXT. O item 2 tem caminho até a materialização de batida e recálculo do fechamento. O item 18 altera a consulta filtrada de HE. `app/chamados/services/validacao.py:794–825`, `app/folha/services/ranking_he.py:130–159`.

## 3. Fatias por ordem de risco

A autoridade comum é `vinculo_do_dia`, incluindo seu carregador em lote `vinculos_dos_dias`. O padrão existente é **Bitemporal data — vínculo do dia × vínculo de hoje**. `app/escala/alimentacao.py:240–299`, `app/escala/alimentacao.py:346–369`, `app/docs/GLOSSARIO.md:27`.

| Ordem | Itens | Cura na origem e juiz existente |
|---|---|---|
| 1 — risco monetário indireto | **2** | `app/chamados/juizes.py:2090`. Consultar vínculo do dia do fato e seus marcos, preservando a precedência do marco explícito. Juíza `vinculo_do_dia` e leitor `EscalaColaborador.marcos_do_dia`. |
| 2 — cobrança | **5** | `app/escala/services/furos_diarios.py:18`. Régua do dono de cada dia. Escrita pela porta existente `app/ponto/portas/celula.py:1877`. |
| 3 — cobrança e troca | **8** | `app/escala/services/impacto_troca.py:35–48`. Lista de furos anteriores à troca pela vigência de cada dia. |
| 4 — diagnóstico de cobrança | **9** | `app/ponto/management/commands/reconciliar_fantasmas.py:179`. Diagnóstico pelo vínculo do dia do fato. |
| 5 — escopo de acesso | **90** | `app/colaboradores/views.py:3168`, `app/chamados/relatorios_disputa.py:33`. Juiz `get_colaboradores_visiveis`, `app/colaboradores/mixins.py:238`. Fatia pd1 já em recorte/verificação segundo `x_3_proximo.md:1–2`. |
| 6 — consulta de HE | **18** | `app/folha/services/ranking_he.py:130`. Ler `vinculo_de_referencia` da competência, `app/ponto/services/fechamento.py:133`. |
| 7 — tela do fechamento | **13** | `app/ponto/services/fechamento_lista.py:70`. Mesmo juiz da competência do item 18. |
| 8 — calendário da gaveta | **1** | `app/ponto/services/espelho.py:17`, `app/colaboradores/services/drawer.py:110`. Corrigir o piso em função da cobertura de vigência da janela. |
| 9 — agenda | **3** | `app/colaboradores/views.py:2354`. Escolher o vínculo por data, preservando a precedência de `AgendaDia`. |
| 10 — contador | **14** | `app/escala/management/commands/celulas_contra_o_template.py:25`. Ler o vínculo do dia da célula. |

O item 6 pertence à mesma origem do item 5 e pode integrar sua fatia mediante medição da classe real. O item 12 está no mesmo arquivo, com ausência de consumidor vivo identificado. `app/escala/services/furos_diarios.py:116–158`, `app/escala/services/furos_diarios.py:240–340`.

## 4. Primeira fatia — marco esperado da resposta

**Origem:** `app/chamados/juizes.py:2090`.

**Testemunha:** `app/escala/alimentacao.py:240` e `app/escala/models.py:1245`.

### Censo de leitores

Os seguintes são os consumidores estáticos encontrados do marco, diretamente ou através de sua classificação.

| Leitor | Consequência |
|---|---|
| `app/chamados/juizes.py:2138` | Delta, hora esperada, sinal e direção da resposta. |
| `app/chamados/juizes.py:2244` | Classe da resposta para validação. |
| `app/chamados/juizes.py:2265` | Implausibilidade. |
| `app/chamados/templatetags/chamados_tags.py:35`, `app/chamados/templatetags/chamados_tags.py:194`, `app/chamados/templatetags/chamados_tags.py:226` | Aviso e frase apresentados nos cartões. |
| `app/colaboradores/services/calendario.py:131` | Aviso na ação de validar horário. |
| `app/api/views_mensageria.py:559` | Respostas na fila de validação da mensageria. |
| `app/chamados/services/validacao.py:1328`, `app/chamados/services/validacao.py:1393` | Classificação e composição da fila de validação em lote. |
| `app/chamados/services/validacao.py:1184`, `app/chamados/services/validacao.py:1205` | Seleção da classe A e releitura sob a trava. |
| `app/chamados/management/commands/validar_classe_a.py:41` | Seleção do lote assinado por comando. |
| `app/chamados/services/validacao.py:794` | Guarda de implausibilidade anterior à gravação. |
| `app/chamados/services/materializacao.py:219` | Guarda da outra metade do intervalo. |

A composição dos lotes também é consumida por `app/core/views_ia.py:140`, `app/core/views_ia.py:181`, `app/chamados/views_cobrar.py:279`, `app/chamados/views_cobrar.py:306` e `app/chamados/views_cobrar.py:371`.

### Censo de escritores alcançados

- A validação e seu carimbo passam por `app/chamados/services/validacao.py:705` e `app/chamados/services/validacao.py:165`, com registro da decisão em `app/chamados/models.py:5296`.
- As entradas dessa porta incluem `app/chamados/services/acoes_disputa.py:21`, `app/chamados/services/acoes_disputa.py:440`, `app/api/foto_recebida.py:96`, `app/chamados/services/declaracao_texto.py:747`, `app/ponto/services/veredito_celula.py:310` e `app/chamados/management/commands/validar_classe_a.py:132`.
- O materializador planta as batidas pela porta de registro. `app/chamados/services/materializacao.py:1685`, `app/chamados/services/materializacao.py:1809`, `app/ponto/registro_batida.py:171`.
- A validação agenda recálculo pela data do fato. O escritor do fechamento é o serviço existente. `app/chamados/services/validacao.py:809–825`, `app/ponto/services/fechamento.py:2219`, `app/core/portas.py:505`.

O censo acima está fechado para as referências estáticas encontradas na cópia. Chamadores externos ou indiretos por configuração dinâmica [nao verificado].

### Casos RED pela regra

Casos propostos, execução RED [nao verificado]. Regra de construção em `CLAUDE.md:11–25`, `CLAUDE.md:39–46`.

1. **Troca de vínculo:** vínculo antigo com entrada às 07:00, novo com entrada às 13:00. Pergunta sobre dia válido do antigo deve receber 07:00. `app/escala/alimentacao.py:277–299`.
2. **DNA congelado:** template editado após a geração da célula. O marco esperado deve vir do DNA daquele dia. `app/escala/models.py:1245–1280`.
3. **Marco explícito:** chamado com marco próprio deve preservar essa referência, mesmo diante de vínculo e template divergentes. `app/chamados/juizes.py:2152–2156`.
4. **Intervalos:** saída e volta devem consultar seus marcos respectivos. Exercitar inclusive a outra metade e a guarda de materialização. `app/chamados/juizes.py:2106–2116`, `app/chamados/services/materializacao.py:219–223`.
5. **Vigência:** vínculo encerrado ainda válido no fato, vínculo futuro, sobreposição e geradora fora da vigência. Ausência de referência deve continuar produzindo `None`. `app/escala/alimentacao.py:277–299`, `app/chamados/juizes.py:2117–2118`.
6. **Concordância dos leitores:** verificar esperado, delta, classe, frase, lote e recusa da porta, inclusive sob a trava. `app/chamados/juizes.py:2138–2185`, `app/chamados/services/validacao.py:1184–1208`.
7. **Dinheiro e escrita:** medir repercussão real nas competências abertas, incluindo plantio, recusa e recálculo. Aplicar a proteção da competência exportada. `app/chamados/services/validacao.py:794–825`, `app/docs/LEIS.md:127`.

### Perguntas de lei: 0

A L-002 determina a leitura da autoridade única. A juíza existente resolve a vigência e a célula fornece os marcos congelados. A precedência do marco explícito e as regras de classificação já existem. `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:240–299`, `app/escala/models.py:1245–1280`, `app/chamados/juizes.py:2138–2156`.

**Próximo passo da fatia:** medir nas perguntas efetivamente respondidas a mudança de classe, implausibilidade, elegibilidade de lote e possibilidade de materialização. Os 115/678 e 45/181 das abertas medem a referência divergente. O impacto desses consumidores permanece [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. Leitura realizada na cópia indicada; confirmação independente do hash por metadados Git [nao verificado].

## 19/12 15:53 · sessao 8d116265da95 · - · - · origem=Ronald (tmux)

## Itens 1–8 e 90

Números em colaboradores/dias, na ordem competências 10, 11 e 12, conforme x_2.

| Item | Medição efetiva da sonda e consequência | Classificação |
|---|---|---|
| 1 | **0/0, 89/1626, 33/426.** Dias com vínculo reconhecido dentro da janela da gaveta que são cortados pelo piso. A gaveta migrou a escolha diária, mas ainda corta a janela antes dessa escolha. Calendário incompleto, sem escrita. `app/ponto/services/espelho.py:43-49`, `app/colaboradores/services/drawer.py:110-137`. | **OBRA** |
| 2 | **151/992, 115/678, 45/181.** Pares colaborador/dia contendo pergunta de hora sem marco explícito cujo marco esperado diverge. Compara HH:MM ou None, inclusive divergência entre template vivo e DNA congelado. Afeta entrada da classificação e da guarda de validação. Quantas respostas, classes, recusas ou batidas efetivamente mudam [nao verificado]. `app/chamados/juizes.py:2090-2118`, `app/escala/models.py:1245-1280`, `app/chamados/services/validacao.py:794-810,1328-1341`. | **OBRA** pelo marco incorreto |
| 3 | **110/2361, 84/1512, 29/475.** Dias sem AgendaDia superior com divergência em trabalho/folga/indefinido ou nos horários inicial/final. Modal semanal navegável apresenta esses valores, sem escrita. O painel dos próximos dias compartilha o problema, mas seu impacto futuro não foi medido. `app/colaboradores/views.py:279-301,2354-2403`, `app/templates/colaboradores/partials/agenda_modal.html:118-135`. | **OBRA** |
| 4 | **0/0 nas três.** Comparação entre dois resultados completos de `fatos_do_periodo`, quando a ativa cobre as duas pontas. Nenhuma divergência medida. `app/colaboradores/services/calendario.py:632-652`. | **NADA** |
| 5 | **56/799, 33/461, 13/107.** Diferença na presença de uma linha apurada com previsão positiva, sob o rótulo da régua do dono do dia. Muda a projeção FuroDiario e pode modificar cobrança, classificação e pauta. A quantidade de marcos furados e pautas efetivamente alteradas [nao verificado]. `app/escala/services/furos_diarios.py:18-51,92-103`, `app/ponto/portas/celula.py:1877-1905`. | **OBRA** |
| 6 | **16/304, 13/199, 3/33.** Divergência de existência de vínculo, rótulo da régua ou previsão de trabalho, em ativos sem FuroDiario. A sonda não calcula a classe final. Por exemplo, True e False podem terminar igualmente em `sem_dia`. `app/escala/services/furos_diarios.py:240-340`. | **[nao verificado]** |
| 7 | **168/1761, 135/1338, 106/566.** Dias com batida cujo conjunto de marcos do dono diverge da referência única do diagnóstico ou cujo diagnóstico é None. Inclui amostra insuficiente e variação natural do template. Não mede mudança final em medianas, deslocamento ou texto. Há consumo no explicador e na causa gravada pelo flip automático. `app/chamados/services/desvio_escala.py:45-97,110-143`, `app/chamados/services/explicador.py:200-204`, `app/ponto/management/commands/flip_automatico.py:70-83`. | **[nao verificado]** |
| 8 | **19/19, 70/461, 29/170.** Dias cujo pertencimento à lista `dias_furo_antes` muda, sem turno fechado, nos últimos 60 dias. A frase produzida usa a contagem e é apresentada e gravada no histórico quando há troca. Quantas frases finais mudariam, considerando cancelamento das diferenças e períodos de trocas solicitadas [nao verificado]. `app/escala/services/impacto_troca.py:22-48`, `app/colaboradores/services/vinculo.py:168-176,377-386`. | **OBRA** pela lista divergente |
| 90 | **290/2706, 385/3694, 455/4525.** Pares colaborador/dia de perguntas em disputas abertas, cujo colaborador está fora da visibilidade de pelo menos um usuário ativo. A rota lista indiscriminadamente o coletor. Não mede acessos realizados, número de usuários atingidos ou disputas distintas. Sem escrita. `app/colaboradores/views.py:3167-3183`, `app/chamados/relatorios_disputa.py:33-55`, `app/colaboradores/mixins.py:238-264`. | **OBRA**, pd1 em construção conforme x_3 |

Classificações conforme a porta `CLAUDE.md:233-239`. Os itens 1, 2, 3, 5 e 8 têm cura na origem, lendo o juiz `app/escala/alimentacao.py:240-277,346-370`. O item 90 lê o juiz de escopo. Os itens 6 e 7 precisam de medição da saída efetiva.

## Primeira fatia candidata, apuração dos furos

O item 5 merece prioridade pela repercussão na cobrança. O item 6 pertence ao mesmo arquivo, condicionado à medição das classes finais.

**Censo dos produtores, escritores e leitores localizados**

- `escala/services/furos_diarios.py:18-51` produz linhas. O cron `escala/management/commands/apurar_furos_diarios.py:8-13` chama `apurar` (`furos_diarios.py:53-108`).
- `colaboradores/services/pos_vinculo.py:86-103` reapura e registra o placar. Chamadores em `colaboradores/services/vinculo.py:373`, `colaboradores/management/commands/corrigir_escala_retroativa.py:238` e `ponto/views.py:3576`.
- Escritor único `ponto/portas/celula.py:1877-1905`, com contrato em `core/portas.py:114`.
- Leitores da projeção: `furos_diarios.py:82-85,126-158,171-238`, `relatorios/views.py:1704-1713,1740-1767`, `relatorios/views_pend.py:23-26` e auditor `chamados/management/commands/auditar_invariantes_chamados.py:1410-1414`.
- `relatorios/pendencias.py:123-135,169-195` separa cadastro de pendências do espelho e orienta cobranças.
- `ponto/services/deslogados.py:92-103,125-195` usa FuroDiario para formar corrida de plantões sem batida. `ponto/management/commands/lavrar_deslogados.py:67-85` grava snapshot e sincroniza pauta. `ponto/services/pautas_dos_deslogados.py:52-84` abre e fecha pautas de supervisão. Cron com `--apply` em `config/crons.py:1680-1682`.
- A exportação utiliza diretamente a célula, conforme `config/crons.py:1750-1751`.

**REDs propostos**, conforme `CLAUDE.md:11-25,39-46`:

1. Vínculo antigo confiável e novo suspeito. Somente os dias do dono confiável com previsão positiva geram FuroDiario.
2. Caso inverso, incluindo linha anterior que deve desaparecer.
3. Sobreposição, vínculo encerrado com fim válido, vínculo morto sem fim, futuro e célula cuja geradora perdeu vigência. Ler `alimentacao.py:240-277,346-370`.
4. Preservar isenção, folga, ausência parcial, previsão zero e teto temporal. `furos_diarios.py:21-51`.
5. Exercitar cron e pós-vínculo, idempotência e descarte da premissa morta. `ponto/portas/celula.py:1877-1905`.
6. Conferir quem-cobrar, PDF, pendências, auditor e dependência de pauta de dois plantões sem batida.
7. Atualizar o censo estrutural `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:213-228`.

**Perguntas de lei da cura do item 5: 0.** A autoridade já existe em `LEIS.md:60`, `escala/alimentacao.py:240-277`, `escala/regua_defesa.py:618-631` e `escala/services/furos_diarios.py:31-50`.

Para eventual ampliação ao item 6, a nova classe de pessoa com trabalho previsto e sem apuração permanece expressamente sem corte em `app/docs/PENDENTES_RONALD.json:1224-1232`. A mudança de vigência pode preservar as classes atuais. Criar outra classe exige decisão específica.

## 19/12 15:52 · sessao 2f5688ee98ce · - · - · origem=Ronald (tmux)

**13 — OBRA (tela).** A lista do fechamento escolhe um vínculo ativo por sobrescrita de dicionário. A sonda conta todos os dias cobertos do colaborador quando o PK escolhido diverge da referência da competência, respectivamente 187/4567, 111/2390 e 30/520. Embora compare objetos, há consequência direta na apresentação, pois a coluna imprime a data de início, única por colaborador, além do template. Sem gravação. Fonte `app/ponto/services/fechamento_lista.py:70–76`, `app/templates/ponto/_fech_linha.html:38–44`, `app/escala/models.py:1150–1151`. Cura na origem, lendo `app/ponto/services/fechamento.py:133–150`. Leitores página e lote em `app/ponto/views.py:1106,1174`; possível alteração do contador sem escala em `:1201`, quantidade [nao verificado].

**14 — OBRA (contador).** A sonda conta células geradas de trabalho cuja inclusão no conjunto de contradições muda ao comparar o template corrente com o vínculo do dia. São 12/36, 9/28 e 6/11, com 11 colaboradores distintos nas abertas. A mudança líquida do contador [nao verificado]. O comando real percorre o acervo, opcionalmente desde uma data, enquanto a sonda delimita competências e exige dono. A sonda também capta omissões do universo que exige vínculo ativo. Sem escrita. Fonte `app/escala/management/commands/celulas_contra_o_template.py:25–41,64–69`. Consumidor `bin/placar_code.sh:261–263`. Cura na origem lendo `app/escala/alimentacao.py:346–369`.

**15 — [nao verificado].** Sonda conta dias cuja jornada declarada ou dicionário retornado por `periodos_do_dia` diverge, 47/682, 31/411 e 13/104. A saída C2 real exige pelo menos oito dias completos e média discrepante acima de 45 minutos, na competência corrente. O número de alertas efetivamente alterados e impactos financeiros [nao verificado]. A saída é aviso e botão de revisão do template para o admin, em tela e PDF. Sem escrita automática. Fonte `app/escala/services/cadastro_realidade.py:270–325,805–808,1040,1204–1207`, `app/escala/views.py:760–762`. C2 tampouco constitui dia de cobrança em `app/escala/services/cadastro_realidade.py:1365–1386`. Medir a saída real e, se passar a porta, corrigir na origem a alimentação por vínculo do dia e o template associado ao botão.

**18 — OBRA (consulta histórica de HE).** A sonda conta dias cobertos de pessoas com HE gravada cujo ciclo difere da referência da competência, 14/416, 9/207 e 1/25. São 18 pessoas distintas nas três competências, nove nas duas abertas. Com o filtro opcional por ciclo, a consulta inclui/exclui indevidamente essas pessoas e seu HE dos totais. O caminho histórico permanece selecionável. Sem modificar valores de HE gravados ou TXT. Fonte `app/folha/services/ranking_he.py:130–159`, `app/api/views_mensageria.py:1645–1662`. Cura lendo a referência existente em `app/ponto/services/fechamento.py:133–150`. O export já separa o vínculo histórico da classificação mensal vigente em `app/folha/export.py:357–398`.

Os quatro sítios constam no censo aberto `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:216–230,246`. Classificações aplicam `CLAUDE.md:233–238`. Nenhum dos quatro é escritor monetário direto.

## 19/12 15:52 · sessao 53d9da41895e · - · - · origem=Ronald (tmux)

- **9 — OBRA pelo corte de 10 colaboradores vivos**, dos quais nove estão nas competências abertas. A divergência da tupla implica diagnóstico textual diferente. A decisão de reconciliar já consulta núcleo e catálogo. O texto pode ser gravado mediante `--apply`, mas o cron roda em alarme. Quantidade de gravações efetivamente alteradas [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:179–194,229–249,262–300`, `app/config/crons.py:427`.
- **10 — NADA.** Zero casos do gate que impede reconciliação de colaborador sem vínculo ativo hoje. A apuração efetiva lê a célula. A escrita depende de premissa morta e transição autorizada. `app/ponto/management/commands/detectar_intervalo_ausente.py:29–88,117–145`.
- **11 — [nao verificado].** Quatro colaboradores únicos nas abertas com divergência de identidade de template. Sonda usa suspeita por competência, enquanto a métrica aplica janela móvel e gate por ciclo, expondo texto do template. Mudança da lista, contagem ou texto ainda não demonstrada. Persiste snapshot. `app/inteligencia/calculadores.py:319–345`, `app/inteligencia/metricas.py:36–57`, `app/api/views_mensageria.py:1190–1217`.
- **12 — NADA.** Contribuição de `FuroDiario` potencialmente atribuída ao template errado ou multiplicada. O eixo template de `ranking()` carece de consumidor de produção encontrado. Telas atuais usam `ranking_colabs`; leitores externos [nao verificado]. `app/escala/services/furos_diarios.py:113,150–156`, `app/relatorios/views.py:1704–1705`, `app/relatorios/views_pend.py:23–26`.
- **16 — [nao verificado] pela ENTRADA estrita.** Quatorze colaboradores únicos nas abertas têm contribuições candidatas divergentes. O serviço expõe totais agregados por posto/template para correção do cadastro, sem gravação. A sonda usa pareamento com autoridade do dia, enquanto o serviço usa pareamento direto e seleciona o último vínculo ativo elegível por ciclo. Diferença efetiva dos agregados [nao verificado]. `app/escala/services/meio_periodo.py:152–223`, `app/ponto/turnos.py:1864–1879,1926,1959–1964`, `app/api/views_mensageria.py:1390–1417`.
- **17 — NADA.** Zero divergência no gate de override e jornada curta em chamados vivos de fim de semana. O comando efetivamente fecha chamados apenas com `--apply`, pela porta auditada. `app/ponto/management/commands/fechar_chamados_meio_periodo.py:60–115`.

A cura comum consulta `vinculo_do_dia` por meio de `vinculos_dos_dias`, mantendo os consumidores nos respectivos arquivos. `app/escala/alimentacao.py:240–299,346–359`, `app/docs/GLOSSARIO.md:27`.

## 19/12 15:51 · sessao efb26fdd5430 · VINCULO-DE-HOJE-FORA-DO-CENSO · censo · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: fechar live-cell e as leituras de HE | onde: app/core/live_cell.py:18

## A) Alteração de dados de terceiros

**Nenhuma alteração de negócio sem autorização confirmada.** As escritas de HE continuam sujeitas à permissão `autorizar_he`. `app/ponto/portas/he.py:197`. Execução em produção [nao verificado].

## B) Exposição de dados de terceiros

| Rota | View | Dado exposto | Guarda ausente |
|---|---|---|---|
| `/colaboradores/pendencias-disputa/` | `pendencias_disputa` — app/colaboradores/views.py:3168 | Nomes, identificadores, situação e idade das disputas abertas. app/chamados/relatorios_disputa.py:48 | Apenas login. `coletar()` consulta todas as disputas abertas, sem receber o usuário. |
| `/live-cell/<tipo>/<ident>/` | `live_cell` — app/core/live_cell.py:18 | Nomes, marcações de ponto, postos, localização, situação de dispositivo e disputa. app/core/cell.py:7, app/colaboradores/painel_cell.py:75 | Dispatcher e ambos os renderizadores sem autenticação ou recorte de titularidade. |
| `/ponto/gestao-he/recusar-lote/` | `recusar_he_em_lote` — app/ponto/views.py:553 | Identificadores e datas de HE pendente, além da quantidade de recusas. app/ponto/views.py:597,628 | Consulta coletiva anterior à verificação de `autorizar_he`. A porta recusa a escrita, mas a resposta divulga os itens recusados. |
| `/ponto/gestao-he/periodo/previa/` | `previa_he_periodo` — app/ponto/views.py:680 | Nome, dias pendentes e minutos por rubrica, incluindo HE. app/templates/ponto/gestao_he_periodo_previa.html:21,51 | O serviço calcula os valores antes da permissão e devolve o resultado mesmo com as escritas recusadas. app/ponto/services/autorizacao_he_periodo.py:271,286 |
| `/ponto/gestao-he/periodo/autorizar/` | `autorizar_he_periodo` — app/ponto/views.py:731 | Nome, dias pendentes e situação da decisão de HE. app/ponto/views.py:763,769 | A recusa por falta de permissão é acumulada em `erros`, permitindo que a view devolva informações de terceiros. app/ponto/portas/he.py:642 |

**Descartadas por guarda dentro do serviço (6 views)** — duas por RBAC (`decidir_he` e `decidir_par_relampago`) e quatro por titularidade da batida (`regularizar_retorno`, as duas versões de `api_regularizar_turno` e `abrir_justificativa`). `app/ponto/portas/he.py:197`, `app/ponto/services/par_relampago_na_lista.py:387`, `app/ponto/services/regularizacao.py:52`, `app/ponto/services/justificativa.py:84`.

## 3. Guarda global

**Não encontrei bloqueio global por perfil colaborador.** A lista de middlewares está em `app/config/settings/base.py:54`. O gate de plataforma julga dispositivo e plataforma, enquanto `ServiceClassMiddleware` controla carga. `app/core/middleware.py:253`, `app/core/service_class.py:65`.

O RBAC é aplicado mediante chamadas explícitas a `tem_acao` ou seus decorators. `app/colaboradores/mixins.py:322,334`.

## 4. Exposição sem login

**Uma view confirmada, com dois renderizadores vulneráveis.**

| Rota | View |
|---|---|
| `/live-cell/<tipo>/<ident>/` | `live_cell`, app/core/live_cell.py:18. Renderizadores em app/core/cell.py:7 e app/colaboradores/painel_cell.py:75. |

As verificações públicas de holerite exigem HMAC ou link assinado. A verificação de PDF de chamado exige seu hash próprio. Essas rotas foram excluídas da fila. `app/holerite/views.py:870,893,1411`, `app/holerite/comprovante.py:105`, `app/chamados/views.py:1223`.

## 5. Universo

Contagem estática por declaração de rota, incluindo aliases. Consideradas guardas de ação, perfil, titularidade, credencial própria e destino protegido.

| Arquivo de rotas | Total | Com guarda | Sem guarda |
|---|---:|---:|---:|
| app/api/urls.py:9 e urls_core.py:7 | 97 | 90 | 7 |
| app/chamados/urls.py:9 | 47 | 47 | 0 |
| app/colaboradores/urls.py:7 | 66 | 65 | 1 |
| app/comunicados/urls.py:7 | 9 | 8 | 1 |
| app/core/urls.py:14 | 63 | 56 | 7 |
| app/escala/urls.py:7 | 27 | 27 | 0 |
| app/ferias/urls.py:6 | 20 | 20 | 0 |
| app/folha/urls.py:6 | 27 | 27 | 0 |
| app/holerite/urls.py:6 | 27 | 27 | 0 |
| app/inteligencia/urls.py:6 | 6 | 6 | 0 |
| app/pautas/urls.py:7 | 7 | 7 | 0 |
| app/ponto/urls.py:8 | 70 | 64 | 6 |
| app/relatorios/urls.py:8 | 26 | 26 | 0 |
| app/config/urls*.py:4 | 10 | 4 | 6 |
| **Total** | **502** | **474** | **28** |

Das 28 rotas sem guarda, cinco apresentam a exposição acima e 23 devolvem conteúdo fora do universo de dados pessoais pesquisado.

Foram inventariadas 533 declarações, incluindo 28 inclusões de URLconf e três montagens do Django Admin. As rotas geradas internamente pelo Admin, a configuração efetiva em produção, os 720 usuários informados e a reprodução HTTP dos achados ficam [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 19/12 15:47 · sessao 029d50828b66 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code conferir RED, mutante e suite | onde: app/colaboradores/views.py:2918

## Decisões

- **D1.** Guarda `tem_acao(request.user, 'ver_painel_situacional')` antes de `coletar()`, com 403 vazio. `app/colaboradores/views.py:3170`.
- **D2.** `coletar()` continua global, inclusive para o command. `app/chamados/relatorios_disputa.py:33`, `app/chamados/management/commands/relatorio_pendencias_disputa.py:15`.
- **D3.** Teste pela rota de produção com Client, cobrindo os três cenários, relógio congelado e criação de disputa conforme o helper vizinho. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:10`, `app/chamados/tests/test_relatorio_pendencias.py:20`.
- **D4.** Nenhum teste existente precisou de ajuste. O selo de desempenho autentica um superusuário. `app/core/tests/test_selo_performance.py:290`, `:337`, `:384`.

**Achado no brief:** `painel_situacional_linhas` usa `is_superuser or is_staff` (`app/colaboradores/views.py:2918`). A ação adotada é a do painel principal (`app/colaboradores/views.py:2726`).

## Diff da cura

```patch
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3167,6 +3167,8 @@
 @login_required
 def pendencias_disputa(request):
     """S128 - Aba de pendencias de disputas por responsavel (lazy HTMX). Leitura pura."""
+    if not tem_acao(request.user, 'ver_painel_situacional'):
+        return HttpResponse(status=403)
     from chamados.relatorios_disputa import coletar, ORDEM_HUMANA, TECNICAS
     buckets = coletar()
     titulos = {
```

Novo teste entregue em [test_pendencias_disputa_exige_acao.py](colaboradores/tests/test_pendencias_disputa_exige_acao.py).

## RED-CERTO

O mutante retira a guarda. O teste `PendenciasDisputaExigeAcaoTest.test_lista_exige_acao_do_painel_situacional` deve falhar no subcaso `colaborador sem acao`, pois receberá 200 em vez de 403 (`app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:38`). Execução [nao verificado].

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3170,2 +3169,0 @@
-    if not tem_acao(request.user, 'ver_painel_situacional'):
-        return HttpResponse(status=403)
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`. `py_compile` passou nos dois arquivos entregues. Suíte, RED e execução do mutante ficam para certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/views.py:3168, testemunha=app/colaboradores/mixins.py:322, RED=app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:31, quem-mais-le=censo do brief, juizes novos=0, padrao=Policy Enforcement Point

## 19/12 15:39 · sessao 70bf9f4d9013 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e suite | onde: app/ponto/tests/test_abono_a4_portas.py:589

**ABONO-LE-O-CATALOGO — a9**

[Diff completo, incluindo a migration 0082](</tmp/tmp.Ay2RM8Agg0/abono-a9.diff>).

`python3 -m py_compile` passou nos 16 arquivos indicados. `git diff --check` passou. A aplicabilidade dos dez mutantes foi conferida com `git apply --check --recount --unidiff-zero`. [nao verificado]

Suite, RED em execução e resultado dos mutantes: [nao verificado]. [nao verificado]

### Decisões

| Decisão | Entrega |
|---|---|
| D1 | Trava comum nas três portas. `app/ponto/services/ausencia.py:1623`, `:1717`, `:1746`. |
| D2 | Transação nas três portas e preservação da recusa por dia com Pauta. `app/ponto/services/ausencia.py:1586`, `:1648`, `:1705`, `:1741`. |
| D3 | Conferência simples, retorno sem trava quando não há escrita e releitura após a trava. `app/ponto/services/ausencia.py:1620`, `:1714`, `:1743`. |
| D4 | Migration 0082 com os três filtros, dependência da 0081 e reversão `noop`. Produção com zero linhas a alterar conforme o brief [nao verificado]. `app/ponto/migrations/0082_semente_desconta_parcial.py:1`. |
| D5 | Ambos os tipos passam a DESCONTA. `app/ponto/catalogo/ausencias.py:90`. |
| D6 | Conflito restante `suspensao` e lista exata dos três tipos que descontam. `app/ponto/tests/test_contract_rotulo_x_efeito.py:9`, `app/ponto/tests/test_rotulo_x_efeito.py:9`, `app/ponto/tests/test_catalogo_ausencias.py:36`. |
| D7 | Semente deriva os códigos da 0082. Retirados os quatro ajustes artificiais dos testes. `app/ponto/tests/semente_tipos_ausencia.py:11`, `app/ponto/tests/test_lost_update_ausencia_c12.py:17`, `app/ponto/tests/test_lost_update_ausencia_c13.py:17`, `app/ponto/tests/test_ausencia_tipo_rejulga.py:19`, `app/ponto/tests/test_ausencia_doc_na_tela.py:15`. |
| D8 | Corridas de remarcação, cancelamento admin e espelho pelo cancelamento DP, com duas conexões e cartório ativo. `app/ponto/tests/test_abono_a4_portas.py:532`, `:589`, `:604`, `:619`. |
| D9 | Admissão dos dois tipos e prova dos filtros e da idempotência da migration. `app/ponto/tests/test_abono_le_catalogo.py:128`, `:139`. |
| D10 | Fora do diff os leitores e as demais portas reservadas. `app/ponto/services/dia_decidido.py:512`, `app/folha/export.py:169`, `:1201`, `app/ponto/services/regularizacao.py:19`, `app/ponto/services/justificativa.py:159`. |
| D11 | A busca estática não encontrou outra asserção explícita que fixe os dois efeitos antigos. Suite [nao verificado]. | [nao verificado]

### RED-CERTO — mutantes

Resultados esperados, pendentes de execução pelo Code.

**1. Trava em apagar.** Deve falhar `test_remarcar_ferias_contra_lancamento_na_mesma_competencia`. A remarcação pode adquirir o fechamento antes da entrega. `app/ponto/tests/test_abono_a4_portas.py:589`.

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1717 +1716,0 @@
-    _travar_donos(colab.empresa_id, colab.pk)
```

**2. Trava em rejeitar.** Deve falhar `test_cancelamento_admin_contra_lancamento_na_mesma_competencia`. Para o cenário futuro escolhido, a base pode completar o cancelamento sem formar o ciclo. A prova exige a ordem das consultas capturadas, inclusive antes da primeira trava de Ausência. `app/ponto/services/cartorio.py:2438`, `app/ponto/tests/test_abono_a4_portas.py:584`, `:604`.

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1746 +1745,0 @@
-        _travar_donos(colab.empresa_id, colab.pk)
```

**3. Trava em espelhar.** Deve falhar `test_espelho_inativo_contra_lancamento_na_mesma_competencia`. O cancelamento DP alcança a exclusão pelo espelho. `app/ferias/services.py:674`, `app/ponto/tests/test_abono_a4_portas.py:619`.

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1623 +1622,0 @@
-    _travar_donos(colab.empresa_id, colab.pk)
```

**4. Filtro por efeito.** Deve falhar `test_migration_corrige_so_suprime_parcial_dos_dois_codigos`, pois alteraria ABONA e contaria atualizações redundantes de DESCONTA. `app/ponto/tests/test_abono_le_catalogo.py:145`.

```diff
diff --git a/app/ponto/migrations/0082_semente_desconta_parcial.py b/app/ponto/migrations/0082_semente_desconta_parcial.py
--- a/app/ponto/migrations/0082_semente_desconta_parcial.py
+++ b/app/ponto/migrations/0082_semente_desconta_parcial.py
@@ -14 +14 @@
-        codigo__in=CODIGOS, efeito='suprime', parcial=True,
+        codigo__in=CODIGOS, parcial=True,
```

**5. Filtro por parcial.** O mesmo teste deve falhar ao alterar o SUPRIME integral. `app/ponto/tests/test_abono_le_catalogo.py:147`.

```diff
diff --git a/app/ponto/migrations/0082_semente_desconta_parcial.py b/app/ponto/migrations/0082_semente_desconta_parcial.py
--- a/app/ponto/migrations/0082_semente_desconta_parcial.py
+++ b/app/ponto/migrations/0082_semente_desconta_parcial.py
@@ -14 +14 @@
-        codigo__in=CODIGOS, efeito='suprime', parcial=True,
+        codigo__in=CODIGOS, efeito='suprime',
```

**6. Filtro por código.** O mesmo teste deve falhar ao alterar `declaracao`. `app/ponto/tests/test_abono_le_catalogo.py:142`.

```diff
diff --git a/app/ponto/migrations/0082_semente_desconta_parcial.py b/app/ponto/migrations/0082_semente_desconta_parcial.py
--- a/app/ponto/migrations/0082_semente_desconta_parcial.py
+++ b/app/ponto/migrations/0082_semente_desconta_parcial.py
@@ -14 +14 @@
-        codigo__in=CODIGOS, efeito='suprime', parcial=True,
+        efeito='suprime', parcial=True,
```

**7. Catálogo de atraso.** Deve falhar `test_MORDE_nenhum_conflito_NOVO`. `app/ponto/tests/test_contract_rotulo_x_efeito.py:21`.

```diff
diff --git a/app/ponto/catalogo/ausencias.py b/app/ponto/catalogo/ausencias.py
--- a/app/ponto/catalogo/ausencias.py
+++ b/app/ponto/catalogo/ausencias.py
@@ -90 +90 @@
-    'atraso': (DESCONTA, 'Atraso - sem abono', False, False, True, DIA_UNICO, False),
+    'atraso': (SUPRIME, 'Atraso - sem abono', False, False, True, DIA_UNICO, False),
```

**8. Catálogo de saída antecipada.** Deve falhar o mesmo teste. `app/ponto/tests/test_contract_rotulo_x_efeito.py:21`.

```diff
diff --git a/app/ponto/catalogo/ausencias.py b/app/ponto/catalogo/ausencias.py
--- a/app/ponto/catalogo/ausencias.py
+++ b/app/ponto/catalogo/ausencias.py
@@ -91 +91 @@
-    'saida_antecipada': (DESCONTA, 'Saida antecipada - sem abono', False, False, True, DIA_UNICO, False),
+    'saida_antecipada': (SUPRIME, 'Saida antecipada - sem abono', False, False, True, DIA_UNICO, False),
```

**9. Escrita da migration.** Deve falhar `test_semente_migrada_admite_saida_antecipada_e_atraso_por_minutos` com cadastro recém-migrado sob o mutante, e também `test_migration_corrige_so_suprime_parcial_dos_dois_codigos`. `app/ponto/tests/test_abono_le_catalogo.py:128`, `:139`.

```diff
diff --git a/app/ponto/migrations/0082_semente_desconta_parcial.py b/app/ponto/migrations/0082_semente_desconta_parcial.py
--- a/app/ponto/migrations/0082_semente_desconta_parcial.py
+++ b/app/ponto/migrations/0082_semente_desconta_parcial.py
@@ -13,3 +13 @@
-    return TipoAusencia.objects.filter(
-        codigo__in=CODIGOS, efeito='suprime', parcial=True,
-    ).update(efeito='desconta')
+    return 0
```

**10. Correção da semente dos testes.** Deve falhar `test_semente_recompoe_catalogo_apos_esvaziamento`. `app/ponto/tests/test_abono_a4_portas.py:364`.

```diff
diff --git a/app/ponto/tests/semente_tipos_ausencia.py b/app/ponto/tests/semente_tipos_ausencia.py
--- a/app/ponto/tests/semente_tipos_ausencia.py
+++ b/app/ponto/tests/semente_tipos_ausencia.py
@@ -16 +16 @@
-            efeito='desconta' if codigo in descontam and efeito == 'suprime' and parcial else efeito,
+            efeito=efeito,
```

**Pendente:** certificação pelo Code e verificação pelo opus. [nao verificado]

## 19/12 15:34 · sessao 3d3052f2a0cc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: decompor os 160 fechamentos por dia e resolver as 25 lacunas de previsto | onde: app/escala/services/leitor_celula.py:527

## 1. Origem do número

- **Escritor:** `recalcular_fechamento_mes` soma o previsto dos dias classificados como `trabalho` ou `ausencia` e atribui o resultado a `FechamentoMensal.minutos_previstos`. Se a grade não responde, atribui `None`. `app/ponto/services/fechamento.py:1319-1322,1356-1372`.
- **Fonte:** `grade_do_fechamento` chama `grade_da_celula`, que lê o previsto lavrado na ata. Quando ausente, consulta `minutos_previstos_do_dia`. `app/folha/export.py:329-338`, `app/escala/services/leitor_celula.py:527-540`.
- **Leitores:** prontidão da folha, cartão de ponto e auditoria. `app/folha/export.py:1221-1258`, `app/relatorios/cartao_pela_celula.py:110-114`, `app/ponto/management/commands/e6_piso_autopsia.py:136-138`.

Na coleta x_2, o número sai de `recalcular_fechamento_mes`, pelo retorno `_forma_da_leitura`. O observador de `apurar_por_fatia` recolhe o trabalhado por dia. `app/ponto/services/fechamento.py:1383-1389,2171-2175`.

## 2. Mudança responsável

A main devolvia o bruto quando o dia tinha intervalo por duração, sem marcos fixos. A f19 passou a deduzir a duração declarada, em dois sítios. [nao verificado]

- `minutos_previstos_do_dia`. `app/escala/utils.py:2497-2500`.
- `montar_grade_prevista_periodo_por_turno`, antes da inserção dos intervalos derivados das batidas. `app/escala/utils.py:1784-1790`.

Ambos consultam `duracao_descontada_do_dia`, cuja regra é:

| Condição | Efeito |
|---|---|
| Jornada bruta superior a 240 minutos, duração positiva que cabe no turno | Deduz o nominal |
| Jornada bruta de até 240 minutos | Dedução zero |
| Intervalo fixo ou múltiplas pausas posicionais | Conserva o cálculo pelos marcos |
| Intervalo livre com célula | Exige `dna.intervalo_livre is True` |
| Intervalo livre sem célula | Consulta o modo cadastrado no template |

Referências: `app/ponto/juiz_batida.py:153-157,262-264,298-325`, `app/escala/utils.py:2480-2500`.

A alteração escalar abrange as famílias contínuas comercial e 12x36, inclusive suas representações previstas pelo juiz. Exclui intermitente e turno efetivamente partido. `app/ponto/juiz_batida.py:298-313`.

## 3. Por que somente dezembro?

**O mecanismo está identificado. A distribuição dos dias afetados em produção permanece [nao verificado].**

A grade tem quatro comportamentos relevantes:

| Estado do dia | Previsto utilizado |
|---|---|
| Ata com previsto lavrado | Valor da ata |
| Célula de trabalho sem previsto lavrado | Autoridade cadastral alterada pela f19 |
| Sem célula | Zero na parcela da grade |
| Fora do vínculo | Zero |

`app/escala/services/leitor_celula.py:515-551`.

O cartório em lote seleciona dias anteriores a hoje, e a porta unitária recusa dias futuros. A lavratura de hoje depende também do encerramento do turno e dos marcos vencidos. `app/ponto/management/commands/processar_cartorio.py:52-69`, `app/ponto/services/cartorio.py:2439-2462,2493-2498`.

Com o corte padrão 21, o relógio da coleta, 19/12/2026 às 14h, produz estas janelas:

| Competência | Janela | Situação |
|---|---|---|
| 10 | 21/09–20/10 | Passada |
| 11 | 21/10–20/11 | Passada |
| 12 | 21/11–20/12 | Em curso |

`app/ponto/janelas.py:22-69`.

O corte varia por empresa. Outubro e novembro estão integralmente passados para todos os cortes admitidos. Dezembro contém dias futuros se o corte for maior ou igual a 21. Os cortes efetivos das empresas estão [nao verificado].

A grade percorre a janela inteira, inclusive o futuro, pois `grade_do_fechamento` recebe a competência sem repassar o `agora` da coleta. `app/folha/export.py:329-338`, `app/escala/services/leitor_celula.py:513-540`.

A seleção do vínculo respeita sua vigência e a escala geradora da célula. `app/escala/utils.py:2343-2358`, `app/escala/alimentacao.py:213-224,284-298`.

**Limite da conclusão:** a hipótese de dezembro concentrar células ainda sem previsto lavrado é consistente com o código. Também podem existir dias passados nessa condição. As datas, atas e vigências dos 160 casos estão [nao verificado].

O próprio x_1 registra:

| Competência | Universo | Lacunas de previsto | Mudanças verificáveis |
|---|---:|---:|---:|
| 10 | 698 | 9 | 0 |
| 11 | 654 | 9 | 0 |
| 12 | 603 | 7 | 160 |

Fonte: x_1, seções `EXPORTACAO_E_GUARDA`, `COMPETENCIA` e `LACUNAS`. As 125 lacunas abrangem cinco campos que o escritor torna indisponíveis diante de uma grade sem resposta. `app/ponto/services/fechamento.py:1367-1372`.

## 4. Independência entre previsto e realizado

**A mudança escalar preserva essa propriedade.** Seus insumos são família, modo de intervalo, jornada bruta cadastrada e duração nominal. A presença ou duração de batidas fica fora dessa conta. `app/ponto/juiz_batida.py:298-325`, `app/escala/utils.py:1784-1796,2497-2500`.

Existe uma exceção preexistente no tratamento do intermitente, cujo previsto na grade nasce dos pares efetivos. A dedução nova exclui essa família. `app/escala/utils.py:1679-1723`, `app/ponto/juiz_batida.py:303-308`.

Há um selo que especifica previsto constante de 480 minutos diante de realizações distintas. `app/ponto/tests/test_intervalo_regressoes_f15.py:63-105`. Execução do teste [nao verificado].

## 5. Qual valor está certo?

Para um dia que satisfaz as guardas da nova regra, **o previsto líquido da f19 é o devido**.

Exemplos sintéticos com jornada cadastral de 07h às 19h:

| Duração cadastrada | Main | f19 | Delta diário |
|---:|---:|---:|---:|
| 60 min | 720 | 720 − 60 = 660 | −60 |
| 120 min | 720 | 720 − 120 = 600 | −120 |
| 140 min | 720 | 720 − 140 = 580 | −140 |

`app/escala/utils.py:2445-2451,2497-2500`, `app/ponto/juiz_batida.py:262-264`.

Os deltas mensais também podem resultar de vários dias. Dois dias com pausa de 70 minutos produzem −140 no fechamento. A decomposição real dos colaboradores do x_1 está [nao verificado].

Há ainda uma precisão aritmética importante no x_1. **9.905 não é múltiplo de 20.** Portanto, as três magnitudes exibidas, 60, 120 e 140, são insuficientes para explicar o agregado. A distribuição completa está [nao verificado].

## 6. Defeito ou correção devida?

**Correção devida na declaração do previsto**, condicionada ao cadastro vigente.

A L-032 determina a retirada do intervalo cadastrado da jornada. O corte `INTERVALO-TURNO-CURTO-1712-1710` estabelece a guarda superior a quatro horas. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`.

A origem corrigida é a dedução ausente em `app/escala/utils.py:2497-2500`. Existe teste que fixa 720 − 60 = 660 em `app/ponto/tests/test_intervalo_regressoes_f17.py:87-97`.

O RED complementar pela porta real seria uma célula de trabalho sem previsto lavrado, jornada de 720 minutos e pausa livre de 60. Chamar `recalcular_fechamento_mes` com `somente_leitura=True` e `calcular_devido=True` deve produzir parcela de 660 minutos. O mutante que faz `duracao_descontada_do_dia` devolver zero deve produzir 720 e derrubar o selo. Execução [nao verificado].

A certificação individual dos 160 ainda requer o cadastro de cada dia. O DNA congela o modo e os marcos, enquanto a duração numérica vem do template selecionado. `app/ponto/management/commands/gerar_celulas.py:104-113`, `app/ponto/juiz_batida.py:153-157`.

## 7. Sonda curta de leitura

Acrescentar ao observador existente em x_2, nas duas árvores, a captura da grade efetivamente consumida pelo escritor. Na f19, capturar também a resposta escalar do juiz. `app/ponto/services/fechamento.py:1285-1287,1319-1322`, `app/ponto/juiz_batida.py:315-325`.

```python
from contextlib import nullcontext
from folha import export
from ponto import juiz_batida as juiz

grade_real = export.grade_do_fechamento
desconto_real = getattr(juiz, "duracao_descontada_do_dia", None)
grades = {}

def observar_grade(fech):
    parcelas = {}

    def observar(te, dia, bruto, *, celula):
        desconto = desconto_real(te, dia, bruto, celula=celula)
        parcelas[dia] = {
            "bruto": bruto,
            "nominal": te.intervalo_duracao_min,
            "desconto": desconto,
            "tipo_escala": te.pk,
            "geradora": celula.escala_geradora_id if celula else None,
        }
        return desconto

    contexto = (
        patch.object(juiz, "duracao_descontada_do_dia", new=observar)
        if desconto_real else nullcontext()
    )

    with contexto:
        grade = grade_real(fech)

    grades[fech.colaborador_id] = {
        d["data"].isoformat(): {
            "tipo": d["tipo_dia"],
            "celula": d.get("celula_id"),
            "previsto": d["minutos_previstos"],
            "parcela": d["minutos_previstos"] or 0
            if d["tipo_dia"] in ("trabalho", "ausencia") else 0,
            **parcelas.get(d["data"], {}),
        }
        for d in grade["dias"]
    }
    return grade
```

Adicionar `patch.object(export, "grade_do_fechamento", new=observar_grade)` ao `with` existente de x_2 e incluir `grades.get(cid)` na saída de cada colaborador.

Comparar pelo identificador `(competencia, empresa, cid, dia)` e emitir somente parcelas divergentes, conferindo:

- Soma dos deltas diários igual ao delta mensal de cada fechamento.
- Total de 160 fechamentos e −9.905 minutos.
- Mapas ausentes e campos indisponíveis registrados como lacunas.

A conferência reproduz a soma do escritor, conforme `app/ponto/services/fechamento.py:1319-1322`. A sonda foi descrita, sua execução permanece [nao verificado]. Nenhum arquivo foi criado, alterado ou apagado.

## 19/12 15:32 · sessao 2a3e136898bf · - · - · origem=Ronald (tmux)

Correção devida pela L-032 (`app/docs/LEIS.md:82`) e pelo corte INTERVALO-TURNO-CURTO-1712-1710 (`app/docs/CORTES.md:719`), condicionada ao cadastro efetivamente vigente.

- A mudança está em `app/escala/utils.py:1787-1790,2497-2499`. Desconta a duração cadastrada antes de considerar batidas.
- `app/ponto/juiz_batida.py:153-157,262-264,298-325` restringe a mudança às famílias contínuas, ao modo duração e à jornada prevista superior a 240 minutos, com nominal positivo que caiba na jornada.
- O teste `app/ponto/tests/test_intervalo_regressoes_f15.py:78-105` especifica previsto constante de 480 minutos para três realizações distintas. Execução [nao verificado].
- `app/escala/services/leitor_celula.py:527-551` preserva o previsto lavrado na ata e chama a autoridade alterada quando esse valor está ausente. Esse mecanismo explica a hipótese de concentração em dezembro. A distribuição efetiva das atas [nao verificado].
- `app/escala/utils.py:1611-1616,2222-2230` mantém a exceção preexistente do intermitente.
- A duração numérica vem do template, enquanto o DNA congela o modo e os marcos (`app/ponto/management/commands/gerar_celulas.py:104-113`). A duração histórica de cada cadastro [nao verificado].

Exemplos aritméticos pela regra, com jornada bruta de 720 minutos e duração cadastrada respectivamente de 60, 120 e 140 minutos, resultam em 660, 600 e 580 minutos. Os deltas mensais também podem resultar da soma de vários dias (`app/ponto/services/fechamento.py:1321`).

Os 9.905 minutos informados são incompatíveis com uma distribuição composta exclusivamente por múltiplos de 20. Os exemplos do anexo constituem apenas uma parte da distribuição [nao verificado].

## 19/12 15:32 · sessao 7c1eae970389 · - · - · origem=Ronald (tmux)

**Origem do número.** `recalcular_fechamento_mes` soma os minutos da grade dos dias `trabalho` e `ausencia` e atribui o total a `FechamentoMensal.minutos_previstos`. Persiste por `save()` ou `update()`, e publica `None` quando a grade não responde. Na coleta, retorna o atributo em memória pelo dicionário canônico. `app/ponto/services/fechamento.py:1285-1322,1356-1372,1383-1396,1418-1438,2171-2175`.

**Por que dezembro.** A grade da folha percorre toda a janela de competência e prefere o previsto já lavrado na ata. Somente quando esse valor é `None` e `cel.trabalha` é verdadeiro chama `minutos_previstos_do_dia`, diretamente atingido pelo diff. `app/folha/export.py:329-338`, `app/escala/services/leitor_celula.py:515-552`.

O cartório em lote seleciona datas anteriores a hoje e o cartório unitário recusa futuras. A lavratura de hoje depende do encerramento do turno ou do teto do vigia. Atas antigas podem ser preservadas quando a impressão continua válida. `app/ponto/management/commands/processar_cartorio.py:52-69`, `app/ponto/services/cartorio.py:1651-1677,2439-2462,2493-2498`.

Com corte 21, a competência 12 abrange 21/11–20/12, incluindo hoje e o dia seguinte ao relógio da coleta. A competência efetiva e o horizonte dependem do corte de cada empresa. `app/ponto/janelas.py:22-72`. Os cortes reais, datas afetadas e estados das atas dos 160 colaboradores são [nao verificado].

A guarda contém somente 09/2026 e o modo `calcular_devido=True` deriva em memória, inclusive se guardada. Assim, a diferença observada decorre da leitura da grade e da mudança do juiz. `app/ponto/services/fechamento.py:39-54,746-757,792-810,1932-1944`.

**Lacunas.** O anexo x_1 registra 9, 9 e 7 fechamentos sem valor comparável para previsto nas três competências. Os universos comparáveis são 689, 645 e 596. A redução de 160 observações totaliza 9.905 minutos. Os três deltas exibidos constituem amostra, pois 9.905 não é múltiplo de 20. Distribuição integral [nao verificado].

**Leitores.** Prontidão da folha, cartão de ponto, auditoria e regeneração da exportada. `app/folha/export.py:1221-1258`, `app/relatorios/cartao_pela_celula.py:110-114`, `app/ponto/management/commands/e6_piso_autopsia.py:136-138`, `app/ponto/portas/regen_exportada.py:79-81,302-303`.

**Sonda.** Instrumentar `folha.export.grade_do_fechamento` na própria coleta x_2, observando por empresa, colaborador, competência e data o tipo, a contribuição ao somatório, a existência de célula, a origem ata/juiz e o modo do DNA. Comparar os mapas produzidos pelas duas árvores, emitir somente dias com contribuição divergente e reconciliar seus deltas à diferença mensal. `app/ponto/services/fechamento.py:1285-1322`, `app/escala/services/leitor_celula.py:515-552`. Sonda proposta, execução [nao verificado].

## 19/12 15:31 · sessao 0815fe6af562 · - · - · origem=Ronald (tmux)

A sonda deve observar `folha.export.grade_do_fechamento` durante a própria coleta, pois o fechamento soma `minutos_previstos` das parcelas diárias classificadas como trabalho ou ausência. `app/ponto/services/fechamento.py:1286-1287,1319-1322`.

Dentro da proteção transacional de x_2, acrescentar este observador no f19:

```python
from folha import export
from ponto import juiz_batida as juiz

grade_real = export.grade_do_fechamento
desconto_real = juiz.duracao_descontada_do_dia
grades = {}

def observar_grade(fech):
    parcelas = {}

    def observar(te, dia, bruto, *, celula):
        desconto = desconto_real(te, dia, bruto, celula=celula)
        parcelas[dia] = {
            "bruto": bruto,
            "nominal": te.intervalo_duracao_min,
            "desconto": desconto,
            "tipo_escala": te.pk,
            "celula": celula.pk if celula else None,
            "geradora": celula.escala_geradora_id if celula else None,
        }
        return desconto

    with patch.object(juiz, "duracao_descontada_do_dia", new=observar):
        nova = grade_real(fech)
    with patch.object(juiz, "duracao_descontada_do_dia", return_value=0):
        base = grade_real(fech)

    def por_dia(g):
        return {
            d["data"]: d["minutos_previstos"] or 0
            if d["tipo_dia"] in ("trabalho", "ausencia") else 0
            for d in g["dias"]
        }

    antes, depois = por_dia(base), por_dia(nova)
    grades[fech.colaborador_id] = [
        {
            "dia": d.isoformat(),
            "antes": antes[d],
            "depois": depois[d],
            "delta": depois[d] - antes[d],
            **parcelas.get(d, {}),
        }
        for d in depois if antes[d] != depois[d]
    ]
    return nova
```

Adicionar `patch.object(export, "grade_do_fechamento", new=observar_grade)` ao `with` original de x_2. Emitir `grades[cid]` com competência, empresa e identificador do colaborador. O mutante isola o desconto escalar introduzido em `app/escala/utils.py:2497-2500`, cuja autoridade está em `app/ponto/juiz_batida.py:315-325`. A reprodução dos 160 fechamentos e dos 9.905 minutos permanece [nao verificado].

O corte contratual é variável por empresa. Em 19/12/2026, dezembro é corrente para corte ≥20 e contém dias civis futuros para corte ≥21. Outubro e novembro estão integralmente passados para qualquer corte permitido. `app/ponto/janelas.py:22-45,48-69`.

O leitor da grade percorre toda a janela sem condição relativa a hoje. A diferença depende de existir célula trabalhável cujo previsto não esteja lavrado na ata, situação em que chama a autoridade cadastral. `app/escala/services/leitor_celula.py:513-540,573-574`.

A distribuição integral dos deltas permanece [nao verificado]. A soma fornecida de 9.905 minutos não é divisível por 20, embora os três deltas exibidos sejam. Isso exclui a hipótese de que as três magnitudes esgotem os 160 casos, caso o agregado esteja correto.

## 19/12 15:27 · sessao 4f25b7fe1906 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suíte, depois opus APROVA-DIFF | onde: app/ponto/tests/test_intervalo_regressoes_f20.py:108

## 1. Entrega

Alterações realizadas nos 18 arquivos autorizados, incluindo o novo [test_intervalo_regressoes_f20.py](ponto/tests/test_intervalo_regressoes_f20.py).

- Sintaxe dos 18 arquivos validada por AST.
- `git diff --check` passou. [nao verificado]
- **D10 permanece na fila**, conforme a condição expressa do contrato. A preservação das asserções existentes exige conservar a geometria histórica da releitura. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348`.
- Execução dos REDs, mutantes, suíte Django, DIFF financeiro na sombra e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 2. Diff por decisão

| Decisão | Alteração |
|---|---|
| D1 | O oráculo recebe as decisões por período e soma os déficits publicados. A releitura consome o déficit da valoração conservada. `app/ponto/calculador/alimentacao.py:715`, `app/ponto/calculador/regras.py:891`, `app/ponto/calculador/periodo.py:363`. |
| D2 | A mesma aritmética das pausas fixas serve ao previsto e ao declarado. O limite comercial consome o desconto integral. `app/escala/utils.py:2361`, `:2408`, `:2495`, `app/ponto/juiz_batida.py:920`. |
| D3 | `base_he_comercial` publica a referência financeira pelo juiz existente. A geometria da virada continua sendo perguntada à autoridade registrada. Motor, oráculo e releitura recebem essa referência. `app/ponto/juiz_batida.py:920`, `app/ponto/motor_calculo_v2.py:3791`, `:3881`, `app/ponto/calculador/regras.py:904`, `app/ponto/calculador/periodo.py:882`. |
| D4 | A dobra comercial é valorada nas parcelas fechadas antes da publicação no portador aberto. A reapuração mensal conserva as contribuições publicadas. `app/ponto/motor_calculo_v2.py:3153`, `:3821`, `:3856`. |
| D5 | `marcos_apagados` inclui as faltas escalares da ata. Relatório, inteligência e worklist tratam a identidade quando a hora é `None`. A prova positiva é publicada pelo cartório e lida pelo lastro. `app/ponto/services/lastro.py:120`, `:184`, `:191`, `app/relatorios/furos.py:53`, `:60`, `app/inteligencia/calculadores.py:69`, `app/ponto/worklist.py:26`. |
| D6 | A testemunha positiva exige gozo reconhecido unívoco, turno fechado e correspondência com as batidas apuráveis. `app/ponto/juiz_batida.py:298`. |
| D7 | Versão 6 declarada com horizonte `2026-11`. As duas guardas da passagem ordinária consideram a identidade escalar. `app/ponto/services/cartorio.py:162`, `:1685`, `:1801`. |
| D8 | Guarda compartilhada de competência entregue nos ramos normal e sem adesão. A lavratura unitária reconhece a ata escalar na verificação da ordem das travas. `app/ponto/services/cartorio.py:1435`, `:1512`, `:1681`, `:2515`. |
| D9 | A apuração por fatia resolve as vigências da janela do esmeril. `app/ponto/services/esmeril_espelho.py:209`. |
| D10 | Fora desta volta. A releitura das classes conservadas mantém a geometria histórica exigida pelo selo existente. `app/ponto/calculador/periodo.py:781`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348`. |
| D11 | Mantida a cobrança estrutural da autoridade da virada no motor. `app/ponto/tests/test_turno_meia_noite_comercial.py:19`, `app/ponto/motor_calculo_v2.py:3799`. Preservação de todas as asserções na execução [nao verificado]. |
| D12 | Os dois leitores de chamados consultam a testemunha escalar pela identidade cobrada. Conservada a régua de concordância. `app/chamados/juizes.py:1069`, `:1560`. |
| D13 | Constante `VERSAO_INTERVALO_ESCALAR = 6`, horizonte literal e ensaio pendente de medida na sombra. Ajustados os selos O219 e C7. `app/ponto/services/cartorio.py:162`, `:275`, `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:164`. |
| D14 | O teste cobra a base 720 na chamada feita pelo juiz e ausência de chamada a `Regua.minimo_de_intervalo` na releitura. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `:193`. |
| D15 | Entregues as alterações independentes. A pendência explícita é D10, descrita abaixo com as asserções envolvidas. |

## 3. Contas dos REDs e controles

Valores esperados pela regra. Execução [nao verificado].

| RED | Conta e motivo esperado do vermelho na base |
|---|---|
| D1 12x36 | T = 600 + 50 = 650. O primeiro período tem I60, o segundo I0. P660, referência720, HE0. A conta agregada pelo vão70 produz indevidamente I0. O RED realiza também a lavratura pelo fechamento. `app/ponto/tests/test_intervalo_regressoes_f20.py:98`, `:108`. |
| D1 comercial | T = 330 + 230 = 560. Ambos os períodos abaixo do gatilho, I0. Referência540, HE20. A conta agregada pelo vão30 produz I30. `app/ponto/tests/test_intervalo_regressoes_f20.py:117`. |
| D2 12x36 | P = 720 − 170 = 550. Gozo40, T680, I = 65 + 65 = 130. Limite680, HE0. Com declarado85, a recomposição daria limite635 e HE45. `app/ponto/tests/test_intervalo_regressoes_f20.py:126`, `:140`. |
| D2 comercial | Mesma conta P550, declarado170, T680, I130, limite680, HE0. `app/ponto/tests/test_intervalo_regressoes_f20.py:144`. |
| D2 controles de excesso | Presença750 − gozo40 = T710. I130, limite680, HE30 nas duas famílias. `app/ponto/tests/test_intervalo_regressoes_f20.py:148`, `:152`. |
| D3 | T = 250 + 360 = 610. P660, I0, referência financeira480. HE130 = HE50 de 120 + HE100 de 10. `app/ponto/tests/test_intervalo_regressoes_f20.py:156`. |
| D4 | Pago300, crédito90, gozo15, I45. Dobra390 − 45 = 345. Diurna255, noturna90. O RED usa feriado ORM e pareador real, com o destinatário do crédito identificado pela composição publicada. `app/ponto/tests/test_intervalo_regressoes_f20.py:169`. |
| D5 | E07/S16, duração60. P480, dois marcos externos acesos e duas faltas escalares. Quatro previstos, dois furados, duas linhas sem proposta de hora e duas identidades na reemissão. `app/ponto/tests/test_intervalo_regressoes_f20.py:210`. |
| D12 concordância | S12/E13 produzem gozo60. Respostas 12:00/13:00, deltas0. Fatos positivos e perguntas resolvidas. `app/ponto/tests/test_intervalo_regressoes_f20.py:253`. |
| D12 divergência | S12:40/E13:40 mantêm gozo60, mas as respostas diferem 40 minutos das luzes. Perguntas permanecem vivas. `app/ponto/tests/test_intervalo_regressoes_f20.py:266`. |
| D12 sem batida | Duas faltas permanecem lavradas. Fato `False`, concordância `None`, perguntas vivas. `app/ponto/tests/test_intervalo_regressoes_f20.py:277`. |
| D6 | Dois gozos reconhecidos, de 20 e 60 minutos. Sem identidade unívoca para escolher a pausa da pergunta, concordância `None`. `app/ponto/tests/test_intervalo_regressoes_f20.py:284`. |
| D7 estoque | Impressão da versão5, zero faltas e zero perguntas. Passagem ordinária da versão6 publica duas faltas e duas perguntas. Segunda passagem preserva a fotografia e os PKs das perguntas. `app/ponto/tests/test_intervalo_regressoes_f20.py:323`. |
| D7 guardas | Mesmo hash, ata incompleta com uma identidade. A passagem ordinária precisa repor a segunda identidade. O caso prende separadamente as duas guardas. `app/ponto/tests/test_intervalo_regressoes_f20.py:336`. |
| D7 controles | A foto entregue e a foto da competência anterior ao horizonte conservam a impressão e a ata. `app/ponto/tests/test_intervalo_regressoes_f20.py:349`, `:356`. |
| D8 | Duas marcas apuráveis passam a zero após retratação pela porta humana. O RED verifica a chamada adiada após commit e compara ata, veredito, protestos, impressão e instante de lavra. A competência aberta constitui o controle. `app/ponto/tests/test_intervalo_regressoes_f20.py:363`, `:385`, `:394`. |
| D9 | Três dias com P240/T300/HE60. Vínculo encerrado no terceiro dia, janela até o quinto. A6 deve conter os três dias. `app/ponto/tests/test_esmeril_espelho.py:199`. |
| D14 | P660/T650/A30/I60. O juiz recebe base720 para o mínimo e a releitura realiza zero chamadas a `Regua.minimo_de_intervalo`. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `:193`. |

Os casos que conservam um estado anterior constituem controles do respectivo RED causal. Placar, pilhas de falha e morte dos mutantes [nao verificado].

## 4. Contraexemplos adicionais

Contas por leitura do código. Execução [nao verificado].

| Decisão | Contraprova |
|---|---|
| D1 | Comercial E04:30/S10/E13:10/S17. T560, vão190, I0, referência540, HE20. A cura mantém esse caso vizinho. `app/ponto/tests/test_intervalo_regressoes_f17.py:207`. |
| D2 | Uma pausa85, gozo20, presença720. P635, T700, I65, limite700. A restituição integral continua correta quando existe somente uma pausa. `app/escala/utils.py:2361`, `:2408`. |
| D3 | Comercial diurno 07–17, pausa72. P528 e T558 resultam em HE30. A passagem diurna conserva a referência pelos marcos. `app/ponto/tests/test_comercial_he_marcos.py:41`. |
| D4 | Pago300, dois créditos45 e 30, I30. Dobra345, dos quais 75 noturnos. `app/ponto/tests/test_intervalo_regressoes_f15.py:44`. |
| D5 | E07 sem saída externa conserva a cobrança pela ponta externa e sua retenção. `app/ponto/tests/test_intervalo_regressoes_f17.py:249`. |
| D6 | Duas marcas separadas por 10 minutos ficam abaixo do piso de reconhecimento da pausa. A publicação positiva depende de gozo reconhecido. `app/ponto/turnos.py:482`, `app/ponto/juiz_batida.py:298`. |
| D7 | Com corte21, 20/10 pertence à competência10 e 21/10 à competência11. Somente a segunda alcança a versão6. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:42`. |
| D8 | Nova batida em dia com ata escalar entregue alcança a guarda compartilhada antes da relavratura. `app/ponto/services/cartorio.py:1681`. |
| D9 | Períodos repetidos em apenas dois dias distintos continuam insuficientes para A6. `app/ponto/tests/test_esmeril_espelho.py:243`. |
| D10 | L-084 com E08/S10:30/E11/S13:30. Motor T330 e releitura histórica T300. O selo existente cobra T300. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:338`, `:348`. |
| D11 | A retirada da consulta geométrica à travessia da meia-noite faria falhar a asserção estrutural existente. A consulta permanece como alimentação do juiz financeiro. `app/ponto/tests/test_turno_meia_noite_comercial.py:19`, `app/ponto/motor_calculo_v2.py:3799`. |
| D12 | Uma luz a quatro minutos da resposta pode resolver pela classe A se o veredito permitir. A tolerância existente é aplicada sobre a luz publicada. `app/chamados/juizes.py:1520`, `:1579`. |
| D13 | Competência08 permanece sem versão, 09 na versão1 e 10 na versão4. `app/ponto/tests/test_o219_versao_da_regra.py:94`. |
| D14 | No comercial com períodos330 e230, ambos ficam abaixo do gatilho, logo o déficit publicado é zero por período. `app/ponto/juiz_batida.py:946`. |
| D15 | O conflito do L-084 acima impede ampliar a cura da geometria conservada sem alterar as asserções de `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:348` e `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:197`. A D1 financeira prossegue e D10 permanece na fila. |

## 5. Quem mais lê os campos modificados

Os seguintes sítios incluem os leitores enumerados no censo. As referências dos arquivos preservados correspondem à base fornecida.

**Valoração financeira, déficit e referência de HE**

- Consumo pelo motor e recomposição do limite. `app/ponto/motor_calculo_v2.py:2267`, `:2092`, `:3881`.
- Projeção financeira e decisão diária. `app/ponto/calculador/alimentacao.py:106`, `:620`, `:715`, `app/ponto/calculador/regras.py:891`, `:904`.
- Releitura e limite do dia. `app/ponto/calculador/periodo.py:363`, `:882`.
- Lavratura do oráculo e coluna de intra. `app/ponto/services/fechamento.py:1510`, `app/ponto/services/dia_pago.py:354`.

**Intervalo declarado integral**

- Previsto e declarado compartilham a conta. `app/escala/utils.py:2361`, `:2375`, `:2495`.
- Memo do motor e referência conservada. `app/ponto/motor_calculo_v2.py:1516`, `app/ponto/juiz_batida.py:912`.
- Espelho, oráculo, régua da releitura e guarda da exportação. `app/ponto/services/espelho.py:1204`, `app/ponto/calculador/alimentacao.py:694`, `app/ponto/calculador/periodo.py:520`, `app/folha/porta_export.py:387`.

**Parcelas da dobra e HE100 noturna**

- Escritor único da dobra e seu portador. `app/ponto/motor_calculo_v2.py:2048`, `:3153`.
- Projeção das parcelas e releitura da composição aberta. `app/ponto/calculador/alimentacao.py:110`, `:734`, `app/ponto/calculador/periodo.py:627`.
- Fechamento e lavratura diária. `app/ponto/services/fechamento.py:1221`, `app/ponto/services/dia_pago.py:208`.

**Identidades escalares apagadas**

- Relatórios, contagem de marcos e worklist. `app/relatorios/furos.py:46`, `:60`, `:219`, `app/inteligencia/calculadores.py:69`, `:154`, `app/ponto/worklist.py:26`.
- Prévia e colaboradores sem furo. `app/folha/previa.py:85`, `app/folha/services/sem_furo.py:23`.
- Reemissão C2 e classificação da ponta. `app/chamados/reconciliador.py:895`, `app/ponto/supra_juiz.py:347`, `app/ponto/services/cartorio.py:2367`.
- Leitores adicionais da base. `app/relatorios/dia_da_frota.py:24`, `app/chamados/management/commands/nomear_marco_por_lampada.py:61`, `app/ponto/management/commands/curar_residuo_bug115.py:84`.

**Testemunha escalar positiva**

- Origem, publicação e leitura. `app/ponto/juiz_batida.py:298`, `app/ponto/services/cartorio.py:1731`, `app/ponto/services/lastro.py:184`.
- Fato do marco e concordância da resposta. `app/chamados/juizes.py:1004`, `:1520`.
- Consumidores do fato publicado e do lastro. `app/chamados/models.py:1389`, `:1632`, `:3850`, `app/chamados/services/materializacao.py:279`, `app/chamados/services/vigia_fio.py:887`, `app/chamados/services/rejuncao.py:147`, `app/chamados/reconciliador.py:1289`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:44`, `app/ponto/signals.py:231`, `app/ponto/management/commands/detectar_ausencias.py:406`.

**Versão e impressão do cartório**

- Versão declarada, leitura da competência e guardas. `app/ponto/services/cartorio.py:162`, `:284`, `:1685`, `:1801`.
- Passagem ordinária e lavratura unitária. `app/ponto/management/commands/processar_cartorio.py:70`, `app/ponto/services/cartorio.py:2439`.

**Assinaturas do esmeril**

- Apuração por fatia, retrato individual, lavra da frota e validação. `app/ponto/services/esmeril_espelho.py:209`, `:257`, `:383`, `app/api/views_mensageria.py:1825`, `app/escala/services/cadastro_realidade.py:1127`, `app/chamados/services/validacao.py:1364`.

## 6. Mutantes para o Code

Mutantes descritos abaixo para aplicação isolada. Execução e certificação [nao verificado].

### M1 — intra pelo agregado do dia

`app/ponto/calculador/regras.py:891`

```diff
-        if valoracoes and all(v['deficit'] is not None for v in valoracoes):
-            suprimido = sum(v['deficit'] for v in valoracoes)
-        else:
-            suprimido = max(0.0, _minimo - _pausa_he) if _trab_he > 360 else 0.0
-            if suprimido <= TOLERANCIA_INTRA_MIN:
-                suprimido = 0.0
+        suprimido = max(0.0, _minimo - _pausa_he) if _trab_he > 360 else 0.0
+        if suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = 0.0
```

Morte esperada pelos REDs D1, respectivamente I0 em lugar de I60 e I30 em lugar de I0. `app/ponto/tests/test_intervalo_regressoes_f20.py:108`, `:117`.

### M1b — retirar a valoração também da releitura

`app/ponto/calculador/periodo.py:363`

```diff
-    deficit = (valoracao['deficit'] if valoracao is not None
-               else intra_indenizada_do_dia(bruto, gozado, regua, trab))
+    deficit = intra_indenizada_do_dia(bruto, gozado, regua, trab)
```

Morte esperada pela chamada indevida a `Regua.minimo_de_intervalo` na D14. `app/ponto/tests/test_intervalo_regressoes_f17.py:177`.

### M2 — somente a primeira pausa no declarado

`app/escala/utils.py:2408`

```diff
-        return _desconto_das_pausas(span, pausas or ((hii, hfi),))
+        return _desconto_das_pausas(span, (pausas or ((hii, hfi),))[:1])
```

Morte esperada pelo declarado85 em lugar de170. `app/ponto/tests/test_intervalo_regressoes_f20.py:137`.

### M3 — limite comercial pela primeira pausa

`app/ponto/juiz_batida.py:939`

```diff
-                limite -= _desconto_das_pausas(limite, pausas or ((hii, hfi),))
+                limite -= _desconto_das_pausas(limite, ((hii, hfi),))
```

Morte esperada no controle comercial T710. Limite mutante635 + 130 = 765 e HE0, diante de limite680 e HE30. `app/ponto/tests/test_intervalo_regressoes_f20.py:148`.

### M4 — retirar a referência histórica480

`app/ponto/juiz_batida.py:930`

```diff
         hi, hf, hii, hfi, cruza = marcos_da_referencia(dia)
+        if hi and hf and cruza:
+            limite = contexto['ler_previsto'](dia)
         if hi and hf and not cruza:
```

Morte esperada por referência660 e HE0 em lugar de130. `app/ponto/tests/test_intervalo_regressoes_f20.py:156`.

### M5 — reapurar a dobra sobre o portador aberto

`app/ponto/motor_calculo_v2.py:3821`

```diff
-        dobras_compostas = {dia_da_jornada[id(p)] for p in resultado.periodos
-                            if (p.decisao_intervalo or {}).get('composicao_aberta')
-                            and self._feriado_dobra_no_dia(dia_da_jornada[id(p)])}
+        dobras_compostas = set()
```

O reset mensal elimina a publicação das parcelas da composição. Morte esperada pela perda do split255/90 e da HE100 noturna90. `app/ponto/tests/test_intervalo_regressoes_f20.py:169`.

### M6 — escalares fora de `marcos_apagados`

`app/ponto/services/lastro.py:139`

```diff
-    fora.extend(ata.get('marcos_intervalo_faltantes') or ())
```

Morte esperada pelas faltas omitidas e pela contagem2/0 em lugar de4/2. `app/ponto/tests/test_intervalo_regressoes_f20.py:210`.

### M7 — testemunha positiva fora da ata

`app/ponto/services/cartorio.py:1730`

```diff
-                if acesos:
-                    ata['marcos_intervalo_acesos'] = acesos
```

Morte esperada pela falta da testemunha das luzes e pela ausência de resolução da resposta concordante. `app/ponto/tests/test_intervalo_regressoes_f20.py:253`.

### M8 — versão nova fora da impressão

`app/ponto/services/cartorio.py:165`

```diff
-    (VERSAO_INTERVALO_ESCALAR, '2026-11'),
```

Morte esperada no processamento ordinário do estoque da regra5 e no selo da declaração O219. `app/ponto/tests/test_intervalo_regressoes_f20.py:323`, `app/ponto/tests/test_o219_versao_da_regra.py:79`.

### M8a — primeira guarda sem identidade escalar

`app/ponto/services/cartorio.py:1685`

```diff
         if (_em_dia and not forcar and not ata_anterior.get('batida_sem_par')
-                and not ata_anterior.get('marcos_intervalo_faltantes')
                 and not (ponta_sem_par and incluir_razoes)):
```

### M8b — segunda guarda sem identidade escalar

`app/ponto/services/cartorio.py:1801`

```diff
         if (_em_dia and not forcar
-                and all(ata_anterior.get(chave) == _ata_agora.ata.get(chave)
-                        for chave in ('batida_sem_par', 'marcos_intervalo_faltantes', 'marcos_intervalo_acesos'))):
+                and ata_anterior.get('batida_sem_par') == _ata_agora.ata.get('batida_sem_par')):
```

Morte esperada dos dois mutantes, isoladamente, pela ata com apenas uma identidade e impressão igual. `app/ponto/tests/test_intervalo_regressoes_f20.py:336`.

### M9 — guarda sem adesão sem identidade escalar

`app/ponto/services/cartorio.py:1512`

```diff
-            if _proteger_ata_entregue(cel):
+            if (getattr(cel, 'ata', None) or {}).get('batida_sem_par') and _proteger_ata_entregue(cel):
```

Morte esperada após o commit da retratação das duas batidas em competência entregue, pela alteração da fotografia protegida. `app/ponto/tests/test_intervalo_regressoes_f20.py:385`.

### M10 — exigir vínculo no último dia

`app/ponto/services/esmeril_espelho.py:209`

```diff
-        r = apurar_por_fatia(c, ini, fim, bs, _escalas, _celulas, montar_motor).resultado
+        ec = vinculo_do_dia_carregado(c.pk, fim)
+        r = (apurar_por_fatia(c, ini, fim, bs, _escalas, _celulas, montar_motor).resultado
+             if ec and ec.tipo_escala else None)
```

Morte esperada pela ausência

[truncado em 20000 de 21913 caracteres]

## 19/12 15:11 · sessao ddc911a74447 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: compatibilizar o cadastro inicial e completar a certificacao dos mutantes | onde: app/ponto/migrations/0052_seed_tipoausencia.py:12

## 7. Recusas dos atos do DP

**BLOQUEIA 1 — Cadastro inicial incompatível com a nova admissão.**

Contraexemplo determinístico em tenant recém-criado: lançar saída antecipada de 60 minutos. A migration semeia o tipo como SUPRIME parcial, a tela oferece o lançamento e a nova validação recusa essa combinação, inclusive com zero minutos. O bootstrap do tenant conserva esse cadastro. Na MAIN, a combinação era admitida. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`, `app/templates/ponto/lancar_ausencia.html:68`, `app/ponto/services/ausencia.py:75-103`, `app/tenants/bootstrap.py:19-43`, x_1.

A situação atual desses dois tipos em produção está [nao verificado].

**FILA 1 — Mensagens de recusa parcialmente acionáveis.**

- Inativação e retirada da parcialidade indicam expressamente a correção das ausências vinculadas. `app/ponto/services/ausencia.py:2030-2034`.
- Minutos em tipo integral indicam qual opção do cadastro corrigir. `app/ponto/services/ausencia.py:85-89`.
- SUPRIME parcial informa a incompatibilidade, mas o lançamento recusado não orienta o DP a corrigir o cadastro. Efeito inválido devolve mensagem igualmente genérica. Essas recusas são novas em relação à MAIN. `app/ponto/services/ausencia.py:79-83`, `app/ponto/views.py:2667-2668`, x_1.

**Alcance das recusas**

- Resolver dia em lote trata a recusa individualmente e continua processando as datas. Se todas solicitarem o mesmo tipo inválido, todas serão recusadas. `app/ponto/services/veredito_celula.py:500-513`, `app/ponto/views.py:3651-3685`.
- O abandono provisório possui transação abrangendo todo o comando. Uma recusa de `falta` pode desfazer o lote inteiro. A materialização de respostas de chamados também depende da admissão de `falta` e `atestado`. A existência de cadastro inválido desses tipos em produção está [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22,73-112`, `app/chamados/services/materializacao.py:1126,1265-1268`.
- A API devolve as novas recusas como HTTP 400. O aviso por push permanece reservado ao 409, comportamento herdado da MAIN. A apresentação efetiva no aplicativo está [nao verificado]. `app/api/views.py:1800-1819`.

## 8. Dinheiro e TXT

Nenhuma alteração direta de fórmula das rubricas foi identificada. O TXT continua lendo os campos financeiros do fechamento e as datas de falta. A mudança dos três mapas de grade materializa o previsto, realizado limitado e abono exigidos pelo contrato. `app/folha/export.py:453-466,843-855`, `app/ponto/services/fechamento.py:1320-1346`, `app/ponto/services/dia_pago.py:419-434`.

**FILA 2 — Rubrica 8792 na futura correção cadastral.**

Contraexemplo: uma saída antecipada aprovada de 60 minutos cadastrada como DESCONTA entra na seleção de datas de falta. O exportador conta a data inteira na rubrica 8792, sem distinguir a parcialidade. A MAIN já possui esse comportamento. A alteração cadastral da O28 exige conferir essa consequência na sombra. `app/folha/export.py:71-93,146-181,215-221,851-855`, `app/docs/CORTES.md:408`.

O impacto efetivo no TXT da frota está [nao verificado]. A medição reservada à sombra fica fora dos bloqueios deste laudo.

## 9. RED, mutantes, semente e concorrência

O controle apresentado executou 274 testes com sucesso. REDe e REDobra morreram. `x_6_placar.txt:1-3`. [nao verificado]

| Mutante | Avaliação |
|---|---|
| M1, M2, M4 | Falhas coerentes com as guardas cadastrais e de admissão. `app/ponto/tests/test_abono_le_catalogo.py:125-184`, `x_6_placar.txt:4-6`. |
| M5, M6 | Falhas coerentes com leitura fresca, cache e propagação de erro. `app/ponto/tests/test_abono_le_catalogo.py:186-210`, `x_6_placar.txt:7-8`. |
| M7, M8 | Falhas coerentes com a prova positiva do previsto zero. `app/relatorios/tests/test_lavratura_parcial.py:198-272`, `x_6_placar.txt:9-10`. |
| M9 | Falhas coerentes com horizonte e impressão sensível ao efeito. `app/ponto/tests/test_abono_le_catalogo.py:214-267`, `x_6_placar.txt:11`. |
| M10 | Morrem os três cenários adicionais de concorrência e os dois que exigem SHARE. O SQLSTATE 40P01 está [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:433,513-592`, `x_6_placar.txt:12`. |
| M11 | Morrem os controles de espera e serialização esperados. `app/ponto/tests/test_abono_a4_portas.py:431-452,560-592`, `x_6_placar.txt:13`. |
| M12 | Morrem precisamente os dois testes que exigem FOR SHARE quando o cadastro ganha. `app/ponto/tests/test_abono_a4_portas.py:433,457-465`, `x_6_placar.txt:14`. |
| M13 | Morre exclusivamente a recomposição do catálogo, coerente com a retirada da invalidação do cache. `app/ponto/tests/test_abono_a4_portas.py:360-373`, `x_6_placar.txt:15`. |

### Semente e asserções antigas

A semente reproduz os valores das migrations 0052, 0062 e 0063, inclusive a combinação inválida de atraso e saída antecipada. Preserva registros existentes e invalida o cache após `bulk_create`. A recomposição das fixtures transacionais é legítima. `app/ponto/tests/semente_tipos_ausencia.py:8-22`, `app/ponto/migrations/0052_seed_tipoausencia.py:9-37`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:25-55`, `app/ponto/migrations/0063_atestado_aceita_horas.py:19-20`.

As quatro fixtures que alteram os tipos para DESCONTA parcial permitem testar os comportamentos antigos, mas retiram desses cenários a regressão do cadastro original. Essa lacuna integra o **BLOQUEIA 1**. `app/ponto/tests/test_ausencia_doc_na_tela.py:22`, `app/ponto/tests/test_ausencia_tipo_rejulga.py:24`, `app/ponto/tests/test_lost_update_ausencia_c12.py:19`, `app/ponto/tests/test_lost_update_ausencia_c13.py:19`.

Não identifiquei afrouxamento das asserções antigas no diff fornecido. Os ajustes de versão, insumos da impressão e chamadas sem `checar_parcial` preservam as verificações anteriores. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:176-177`, `app/ponto/tests/test_x1_folga_sem_adesao.py:135-151`, x_1, x_2.

### Observador da corrida

**A prova permanece válida por leitura.** A limpeza da fotografia precede cada consulta. O teste exige simultaneamente o PID bloqueador, a tabela do cadastro e o modo de trava esperado, além de conferir o resultado persistido após o commit. `app/ponto/tests/test_abono_a4_portas.py:423-452`.

**FILA 3 — Certificação incompleta dos motivos das mortes.**

O placar contém nomes dos testes falhos, sem tracebacks ou SQLSTATE. M14 apresenta falhas compatíveis com ausência da semente, mas nenhuma dos quatro testes de `_corrida`. A morte específica do mutante que retira `pg_stat_clear_snapshot()` está [nao verificado]. M3 também não consta do placar. `x_6_placar.txt:1-16`, `app/ponto/tests/test_abono_a4_portas.py:423-465`.

A deficiência está na evidência apresentada para certificação da obra. A MAIN não possuía essas provas de concorrência. x_1, x_2.

## 19/12 15:10 · sessao 1440795d8f93 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/services/justificativa.py:189

**Construção entregue nos quatro arquivos autorizados.** Sintaxe conferida e `git diff --check` aprovado. RED, suíte e eficácia dos mutantes [nao verificado]. [nao verificado]

### Cura

- Cada retratação bem-sucedida soma uma unidade ao retorno inteiro. O laço alcança as cobranças elegíveis de qualquer origem. `app/ponto/services/justificativa.py:224`
- A materialização soma esse resultado à cascata e utiliza o total na auditoria, descrição e mensagem. `app/ponto/services/justificativa.py:754`
- Dublê do Resolver adequado ao contrato inteiro. `app/ponto/tests/test_resolver_f1a.py:80`

### RED-CERTO

| Caso | RED esperado no HEAD | Testemunha |
|---|---|---|
| R1 | Auditoria informa 1 em vez de 2 | `app/ponto/tests/test_materializar_saida_caracterizacao.py:314` |
| R2 | Retorno booleano viola o contrato inteiro | `app/ponto/tests/test_materializar_saida_caracterizacao.py:326` |
| R3 | Retorno booleano, com retenção preservada | `app/ponto/tests/test_materializar_saida_caracterizacao.py:363` |
| R4 | Retorno booleano, mesmo quando a soma da cascata é correta | `app/ponto/tests/test_materializar_saida_caracterizacao.py:382` |
| R5 | Mensagem do Resolver anuncia 1 | `app/ponto/tests/test_materializar_saida_caracterizacao.py:416` |
| R6 | Nova cobrança permanece viva | `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:27` |
| R7 | Cobrança ligada à origem de outro módulo permanece viva | `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:78` |

Todos os REDs acima dependem de execução pelo Code [nao verificado].

R1 usa relógio congelado às 12h, entrada às 8h, saída às 10h e escala vigente. O observador registra os estados à entrada do fecho e executa a função real. `app/ponto/tests/test_materializar_saida_caracterizacao.py:174`, `app/ponto/tests/test_materializar_saida_caracterizacao.py:249`. Montagem integral [nao verificado].

**D6:** o teste R6 inclui o envelope posterior ligado à J de origem histórica encerrada e exige que permaneça vivo, sem retratação. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:27`

### Mutantes

Os oito diffs foram conferidos individualmente com `git apply --check` sobre a cura.

**M1 — Reduzir o retorno a booleano.** R1 e R2 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -207,7 +207,7 @@
     elegiveis vivas. Chamado RETIDO (`retencao_da_retratacao`) soma zero com 1 linha de trilha da retencao enquanto
     ela nao muda (`retratacao_retida_irma_orfa` / `retratacao_retida_justificativa_alheia`), sem escrita de estado."""
     if j.status != 'aprovada' or not j.chamado_origem_id:
-        return 0
+        return False
     from chamados.catalogo.motor import VIVOS
     from chamados.models import ChamadoColaborador
     from chamados.reconciliador import retratar
@@ -217,7 +217,7 @@
     PerguntaDisputa.trava_na_ordem(j.colaborador_id, chamados=(j.chamado_origem_id,), abertas_do_colaborador=True)
     ch = ChamadoColaborador.objects.filter(pk=j.chamado_origem_id).first()
     if ch is None:
-        return 0
+        return False
     # a retencao (irma respondida, justificativa ALHEIA pendente no ato de aprovar) e da unidade: `retencao_da_retratacao`
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
@@ -229,7 +229,7 @@
         if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
             if retratar(cobranca, conteudo=conteudo):
                 n_fechados += 1
-    return n_fechados
+    return bool(n_fechados)
 
 
 def _cascata_do_turno(colaborador_id, data_turno):
```

**M2 — Somar somente uma unidade no consumidor.** R1 e R5 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -751,7 +751,8 @@
                 n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
-        n_fechados += encerrar_chamado_de_origem(j)
+        if encerrar_chamado_de_origem(j):
+            n_fechados += 1
 
         # Auditoria
         from core.auditoria import registrar_log
```

**M3 — Contabilizar tentativas, inclusive recusadas.** R3 e R7 com retenção devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -222,13 +222,14 @@
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
     n_fechados = 0
-    if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
+    if ch.status_local in VIVOS:
+        retratar(ch, conteudo=conteudo)
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
     for dia, cobranca in _cobrancas_com_dia(j.colaborador):
         if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
-            if retratar(cobranca, conteudo=conteudo):
-                n_fechados += 1
+            retratar(cobranca, conteudo=conteudo)
+            n_fechados += 1
     return n_fechados
 
 
```

**M4 — Retornar antecipadamente diante de envelope terminal.** R2 com cobrança viva deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -216,7 +216,7 @@
     # -- o `retratar`/`encerrar` -> `reconciliar` adquiria a Disputa DEPOIS do Chamado.
     PerguntaDisputa.trava_na_ordem(j.colaborador_id, chamados=(j.chamado_origem_id,), abertas_do_colaborador=True)
     ch = ChamadoColaborador.objects.filter(pk=j.chamado_origem_id).first()
-    if ch is None:
+    if ch is None or (ch.modulo_origem == 'justificativa_colab' and ch.status_local not in VIVOS):
         return 0
     # a retencao (irma respondida, justificativa ALHEIA pendente no ato de aprovar) e da unidade: `retencao_da_retratacao`
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
```

**M5 — Duplicar a contribuição da cobrança encerrada pela cascata.** R4 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -749,6 +749,8 @@
                                                f'Motivo: {motivo}'),
                                      tipo='turno_fechado_retroativo', autor_user=request.user):
                 n_fechados += 1
+                if ch.justificativa_relacionada_id == j.pk:
+                    n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
         n_fechados += encerrar_chamado_de_origem(j)
```

**M6 — Descartar o acumulado da cascata.** R4 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -751,7 +751,7 @@
                 n_fechados += 1
         # JUSTIFICATIVA-ENCERRA-ORIGEM: o chamado de origem pela porta do chamado, no mesmo atomic. Depois da cascata:
         # os ja encerrados somam zero; origem e cobranças ligadas ainda vivas passam pelo gate da premissa.
-        n_fechados += encerrar_chamado_de_origem(j)
+        n_fechados = encerrar_chamado_de_origem(j)
 
         # Auditoria
         from core.auditoria import registrar_log
```

**M7 — Restaurar a restrição do laço ao envelope.** R6 e R7 devem matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -225,10 +225,11 @@
     if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
-    for dia, cobranca in _cobrancas_com_dia(j.colaborador):
-        if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
-            if retratar(cobranca, conteudo=conteudo):
-                n_fechados += 1
+    if ch.modulo_origem == 'justificativa_colab':
+        for dia, cobranca in _cobrancas_com_dia(j.colaborador):
+            if dia == j.data_turno and cobranca.justificativa_relacionada_id == j.pk:
+                if retratar(cobranca, conteudo=conteudo):
+                    n_fechados += 1
     return n_fechados
 
 
```

**M8 — Excluir a origem viva de outro módulo da retratação.** R7 deve matar.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -209,6 +209,7 @@
     if j.status != 'aprovada' or not j.chamado_origem_id:
         return 0
     from chamados.catalogo.motor import VIVOS
+    from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
     from chamados.models import ChamadoColaborador
     from chamados.reconciliador import retratar
     from chamados.models import PerguntaDisputa   # FIO-E1-CLASSE-NA-CATRACA (2): a trava e da `trava_na_ordem`
@@ -222,7 +223,9 @@
     conteudo = ('Justificativa #%s aprovada: a premissa do chamado foi regularizada pela aprovacao '
                 '(JUSTIFICATIVA-ENCERRA-ORIGEM).' % j.pk)
     n_fechados = 0
-    if ch.status_local in VIVOS and retratar(ch, conteudo=conteudo):
+    if (ch.status_local in VIVOS
+            and (ch.modulo_origem == 'justificativa_colab' or ch.modulo_origem in COBRANCAS_DO_TURNO)
+            and retratar(ch, conteudo=conteudo)):
         n_fechados += 1
     # A origem permanece como trilha; o reenvio liga a cobrança pelo ponteiro.
     for dia, cobranca in _cobrancas_com_dia(j.colaborador):
```

**Certificação pelo Code e pelo verificador opus pendente [nao verificado].** Nenhuma suíte com banco executada. [nao verificado]

## 19/12 15:06 · sessao d15a8edb5f85 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: fechar os leitores históricos e a compatibilidade do cadastro | onde: app/ponto/services/dia_decidido.py:527

## 1. Cumprimento do contrato x_3

| Item | Veredito | Evidência |
|---|---|---|
| Cadastro validado sob trava exclusiva | Cumprido | `app/ponto/services/ausencia.py:2008-2036` |
| Admissão e edição sob trava compartilhada | Cumprido | `app/ponto/services/ausencia.py:91-103,501-508,563,791-805` |
| Fotografia fresca após selecionar cobertura | Cumprido para efeito, rótulo e parcialidade | `app/escala/utils.py:1307-1317` |
| Leitura fresca sem fallback | Cumprido | `app/ponto/catalogo/ausencias.py:240-278` |
| Transporte pela ata e impressão v6 | Cumprido nos dois ramos | `app/ponto/services/cartorio.py:1484-1497,1627-1657` |
| Derivação única dos três mapas | Cumprido | `app/ponto/services/dia_pago.py:399-434` |
| Materialização mensal e diária | Cumprido | `app/ponto/services/fechamento.py:1320-1347,1461-1462,1521-1522` |
| Prontidão e causa afastado | Cumprido no cálculo principal | `app/folha/export.py:1244-1283`, `app/folha/causas.py:28-37,80-88,162-164` |
| Prova positiva do zero | Cumprido no caminho de leitura da lavratura diária | `app/ponto/services/dia_pago.py:437-488` |
| R1–R7 | Casos presentes na cópia e controle fornecido verde | `app/ponto/tests/test_abono_le_catalogo.py:125-383`, `app/ponto/tests/test_abono_a4_portas.py:102-347,454-592`, `x_6_placar.txt:1` |
| Catraca 24/1 | Execução individual [nao verificado] | `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146` |
| Condição de acervo para liberação | Pendente | [nao verificado] |

O placar fornecido registra 274 testes verdes, RED da obra e RED da trava exclusiva. Registra também 13 mutantes vermelhos. M3, o mutante específico da limpeza de `pg_stat_activity` e a inteira permanecem sem comprovação individual. `x_6_placar.txt:1-16`. [nao verificado]

### BLOQUEIA 1 — Semente incompatível com a admissão

Uma instalação nova recebe `atraso` e `saida_antecipada` como SUPRIME parcial. Qualquer lançamento desses tipos, inclusive de zero minutos, encontra a recusa da nova guarda. Os ajustes locais dos testes permitem que suas fixtures passem, enquanto a semente histórica conserva a combinação incompatível. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`, `app/ponto/services/ausencia.py:79-89`, `app/ponto/tests/semente_tipos_ausencia.py:9-20`.

**Contraexemplo:** lançamento pelo DP de saída antecipada de 60 minutos em instalação recém-semeada. A nova porta recusa. A MAIN admitia o lançamento pela flag parcial, conforme x_1 e `app/ponto/services/ausencia.py:563`.

A necessidade de compatibilização independe da medida financeira reservada à sombra. Situação atual dos dois tipos em produção [nao verificado].

### BLOQUEIA 2 — Condição obrigatória de acervo sem prova

Uma ausência aprovada cujo tipo desapareceu do cadastro ativo recebe `ausencia_efeito=None`. A ata conserva a chave e o derivador mantém o previsto, com abono zero. Assim, um plantão de 660 minutos anteriormente abonado integralmente pode passar a 660 previstos e zero abonados. `app/escala/utils.py:1315-1317,1338`, `app/ponto/services/cartorio.py:814-815`, `app/ponto/services/dia_pago.py:420-430`.

A MAIN abonava o dia classificado como ausência, conforme x_1. O contraexemplo decorre da leitura estática. Sua existência no acervo alcançado pela v6 permanece [nao verificado].

O contrato condiciona a liberação à sonda desse universo. O material recebido ainda não comprova essa condição.

### FILA 1 — Resíduo sem efeito

`prontidao` conserva o argumento `rows` sem leitura no corpo. A lista de fechamento continua carregando `_esc_rows` para fornecê-lo, embora a resposta venha da fotografia ou da grade. `app/folha/export.py:1201-1283`, `app/ponto/services/fechamento_lista.py:66-69,97`.

**Contraexemplo:** alterar o conteúdo fornecido em `rows` conserva a resposta da função. A MAIN já apresentava esse resíduo, conforme x_1.

O parâmetro `checar_parcial` saiu da assinatura e dos chamadores encontrados. Os mecanismos de recusa tardia nominados em x_3 estão ausentes no diff final. `app/ponto/services/ausencia.py:388-392,1636-1639`, `app/ponto/services/cartorio.py:1280,1484-1505`.

Outro órfão específico da a7 [nao verificado].

## 5. Quem escreve e quem lê

| Campo ou fato | Escritor | Leitor |
|---|---|---|
| Efeito candidato | `escala/utils.py:1310-1338` | `ponto/services/cartorio.py:814-815` |
| Efeito lavrado | `ponto/portas/celula.py:1698,1725` | `escala/services/leitor_celula.py:566-567` |
| Impressão v6 | `ponto/services/cartorio.py:592-593` | `ponto/portas/celula.py:1829-1835` |
| Mapas de abono, previsto e realizado | `ponto/services/dia_pago.py:399-434` | `ponto/services/fechamento.py:1320-1324`, `folha/export.py:1271`, `folha/porta_export.py:145`, `ponto/services/dia_pago.py:548` |
| Mensal, dias previstos e incertos | `ponto/services/fechamento.py:1343-1347,1425-1433` | `folha/export.py:1225-1256`, `relatorios/cartao_pela_celula.py:110-114` |
| DiaPago, três minutos | `ponto/services/dia_pago.py:319-323,393-395,565-567` | `ponto/services/dia_pago.py:634,849`, `relatorios/cartao_pela_celula.py:137-144,338-340` |
| Causa afastado | `folha/causas.py:28-37,80-88,162-164`, materializada em `ponto/services/fechamento.py:1340` | `folha/export.py:1244`, `ponto/services/fechamento_lista.py:134`, `folha/retrato_folha.py:296`, `templates/ponto/_fech_linha.html:6,37` |
| Prova do zero | `ponto/services/dia_pago.py:437-488` | `relatorios/cartao_pela_celula.py:160-165,194-204` |

### BLOQUEIA 3 — Leitores históricos ficaram fora da mão única

O sítio principal é `veredito_do_tipo`, que continua consultando o efeito vigente. Espelho e calendário passam a ausência atual para esse julgador. `app/ponto/services/dia_decidido.py:398-399,485,527-540`, `app/ponto/services/espelho.py:329-334`, `app/colaboradores/services/calendario.py:836`.

**Contraexemplo:** dia lavrado ABONA com previsto/abono de 660/660. O DP altera validamente o tipo para DESCONTA. Antes da relavra, o leitor dos mapas conserva ABONA, mas a palavra do espelho passa a DESCONTADO. A edição do catálogo e o leitor histórico pertencem a caminhos de produção demonstrados. `app/ponto/views_tipos_ausencia.py:80-94`, `app/ponto/services/dia_pago.py:420-430`, `app/ponto/services/dia_decidido.py:527-533`.

O mesmo problema alcança a identificação das faltas decididas no cartão, que consulta `descontam_vigentes()` para datas passadas. `app/folha/export.py:169-181`, `app/relatorios/cartao_pela_celula.py:415-417`.

A MAIN já consultava o catálogo nesses leitores. A obra introduz a testemunha histórica necessária e deixa esses consumidores fora dela. Reprodução dinâmica [nao verificado].

### FILA 2 — Seleção da cobertura ainda depende do cache para ranges abertos

A fotografia fresca ocorre depois de expandir os ranges. A expansão consulta `TIPOS_EM_ABERTO`, alimentado pelo catálogo cacheado. `app/ponto/turnos.py:2894-2918`, `app/ponto/models.py:694`, `app/ponto/catalogo/ausencias.py:435-439,469`.

**Contraexemplo:** processo com cache anterior desconhece um tipo recém-cadastrado como indeterminado. Uma ausência desse tipo iniciada antes do recorte pode ficar fora da seleção, impedindo que chegue à fotografia fresca.

A MAIN já apresentava essa dependência. Ocorrência efetiva [nao verificado].

### FILA 3 — Tooltip coletivo ainda confunde afastamento com falta de vigência

A linha individual exibe corretamente afastado. O filtro coletivo de competências cegas conserva o tooltip de ausência de vigência e inclui os afastados na mesma faixa. `app/templates/ponto/_fech_linha.html:6-7`, `app/templates/ponto/fechamento.html:200`, `app/ponto/services/fechamento_lista.py:125`.

**Contraexemplo:** colaborador com escala válida e jornada integralmente suprimida entra na faixa cujo tooltip informa ausência de vigência. A MAIN já usava essa faixa, mas ainda não possuía a causa afastado.

## 6. Ata antiga, competência exportada e horizonte

- **Ata antiga:** a ausência da chave conserva o abono histórico pelo saldo entre previsto e realizado limitado. `app/ponto/services/dia_pago.py:420-430`.
- **Antes do horizonte:** v6 começa na competência 11/2026. A versão aplicável é determinada pela janela da empresa. O efeito fica fora da ata e da impressão anteriores à v6. `app/ponto/services/cartorio.py:162-165,288-307,592-593,1484-1496,1627-1630`.
- **Dentro do horizonte:** haverá relavra mesmo sem alteração de ausência, pela mudança da versão na impressão. Essa transição é intencional e possui caso de cobrança encerrada. `app/ponto/services/cartorio.py:533-534,1665-1682`, `app/ponto/tests/test_abono_a4_portas.py:184-212`.
- **Persistência:** a ata e a impressão passam pelas portas existentes. A lavra da célula acorda o recálculo mensal, que materializa os mapas no DiaPago. `app/ponto/portas/celula.py:1557-1577,1725,1829-1835`.
- **Setembro guardado:** o fechamento e o retrato consultam a guarda existente. O teste compara integralmente os registros antes e depois. `app/ponto/services/fechamento.py:773-789`, `app/ponto/services/dia_pago.py:535-544`, `app/ponto/tests/test_abono_a4_portas.py:124-141`.
- **Exportada fora da guarda:** pode relavrar pela L-113. A proteção da ata com batida sem par permanece no ramo normal. Isso corresponde ao contrato de preservar aquela ata e permitir a lavra do outro dia. `app/docs/LEIS.md:160-161`, `app/ponto/services/cartorio.py:1673-1678`, `app/ponto/tests/test_abono_a4_portas.py:214-243`.

Nos caminhos examinados, não identifiquei escrita nova fora das portas canônicas. A ausência de movimento indevido em toda a frota permanece [nao verificado].

**Veredito:** a trava a8e, a semente de testes a8f e o observador a8g estão implementados. Os três bloqueios acima permanecem. O impacto financeiro reservado à sombra não integra a contagem. `app/ponto/services/ausencia.py:91-103`, `app/ponto/tests/semente_tipos_ausencia.py:8-22`, `app/ponto/tests/test_abono_a4_portas.py:423-433`.

Laudo entregue em texto, conforme a restrição de somente leitura.

_5079 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
