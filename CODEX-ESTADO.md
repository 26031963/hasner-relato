# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 17:18** · publicado em **19/12/2026 17:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 17:18 · sessao a686c9b71d7b · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | proximo: medir a retirada do piso nas competencias 11 e 12 | onde: app/ponto/services/espelho.py:1300

## 1. Censo dos chamadores

O piso é `max(DATA_INICIO_OPERACAO, início do vínculo ativo mais recente)`, limitado ao `hoje` recebido. A escolha do vínculo ativo independe desse `hoje`. (`app/ponto/services/espelho.py:42-51`)

Chamando de P o piso, I o início da apuração e F seu fim:

- Caminho comum: `[min(P,I), hoje]`.
- Caminho `periodo_exato=True`: `[I, min(F, hoje-1)]`.
- No caminho comum, **o piso somente altera o começo quando P < I**. Ele acrescenta passado à janela solicitada. (`app/ponto/services/espelho.py:1295-1302`)

| Chamador | Janela efetivamente solicitada | Piso interfere? |
|---|---|---|
| Tela administrativa | Competência navegada até hoje | Sim, se P < I. `app/ponto/views.py:158-164` |
| App `/api/espelho/v2/` | Competência corrente ou navegada até hoje | Sim, se P < I. `app/api/views.py:1295-1304` |
| App, justificativas GET | Espelhos mensais necessários aos últimos 30 dias | Sim, se P < I em cada chamada. `app/api/views.py:1946-1965` |
| Ficha/copiloto | Competência corrente até hoje | Sim, se P < I. `app/colaboradores/services/ficha.py:117-119,198-211` |
| Extrato parcial | Mês civil até `min(último dia, hoje)` | Sim, se P < I. `app/relatorios/views.py:532-569` |
| Cartão de ponto | Competência da empresa até ontem | **Não.** `app/relatorios/pdf_espelho.py:239-243,314-323` |
| PDF livre e rescisão | Período solicitado até ontem | **Não.** Inclusive `lavratura_parcial=True`. `app/relatorios/pdf_espelho.py:239-243` |
| `e6_oraculo` | Competência até hoje, ou referência informada | Sim, se P < I. `app/ponto/management/commands/e6_oraculo.py:296-316` |
| `e6_piso_autopsia` | Competência até F+1 | Sim, se P < I. `app/ponto/management/commands/e6_piso_autopsia.py:65-67` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Competência até F+1 | Sim, se P < I. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Competência até F+1 | Sim no lado espelho. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92-108` |
| `diff_pdf_x_espelho` | Competência até ontem | Sim no lado espelho. `app/relatorios/management/commands/diff_pdf_x_espelho.py:74-76` |
| Lavrador de HE | Competência até F | Sim, se P < I. `app/ponto/services/he_pendente_lavrado.py:76-87` |
| Lavrador de Cadastro x Realidade | Competências corrente e anteriores até hoje | Sim, se P < I. `app/ponto/services/cxr_na_lista.py:34-40,78` |
| Juiz do dono, chamado por teto e pautas | Competência do dia julgado até hoje de referência | Sim, quando precisa consultar o motor. `app/ponto/management/commands/e6_oraculo.py:162-195` |
| Portão do TXT | Competência até hoje | Sim, se P < I. `app/folha/porta_export.py:399-400,540` |

Os crons efetivamente ligados a esses caminhos são HE, teto, CxR e medição do portão. Pautas discordantes e os comandos de confronto são atos sob ordem. (`app/config/crons.py:561-562,1143-1154,1577-1593,1696-1711,1923-1935`)

Quantidade de pessoas nas quais P < I nas competências 11 e 12 [nao verificado].

## 2. O que muda até o consumidor final

### Tela, cartão e app

| Leitor | Consequência de começar em I |
|---|---|
| Tela administrativa | Retira dias da faixa semanal e respectivos cards anteriores a I. A montagem percorre todos os dias recebidos e o template os desenha. `app/ponto/services/espelho.py:173-201`; `app/templates/ponto/espelho.html:149-185` |
| Cartão/PDF | O piso é inerte. O coletor já usa o período exato, e o desenho lê seus dias e resumo. `app/relatorios/pdf_espelho.py:239-259,440,572` |
| App | Mantém as datas do mês civil, pois completa os dias sem card. Podem mudar as batidas, palavras e horas dos dias sem lavratura que ficaram fora do espelho. `app/api/views.py:1427-1458,1488-1515,1543-1601` |
| Justificativas do app | Pode perder uma opção de turno sem saída quando sua data pertence à janela móvel, mas foi retirada do espelho mensal consultado. `app/api/views.py:1946-1965` |
| Extrato parcial | O único valor recebido do espelho é `turnos_abertos`. As horas vêm de DiaPago. A saída chega à tela e ao CSV. `app/relatorios/views.py:557-588,615-639` |
| Ficha/copiloto | Recebe trabalhadas, extras, turnos, abertos e fonte do resumo. O cabeçalho usa `com_horas=False`. `app/colaboradores/services/ficha.py:198-211,267-283`; `app/api/views_mensageria.py:1149-1150` |

**Onde a competência neutraliza o passado adicional.** A soma das rubricas e dos turnos, as inconsistências, as datas de furos e os minutos de relógio são recortados pela competência. (`app/ponto/services/espelho.py:473-480,371-387,694-695,949-951`)

Além disso, `folha_manda` recebe I e F independentemente do piso, lê o fechamento ou a lavratura da competência e aplica os valores disponíveis. (`app/ponto/services/espelho.py:1369-1372`; `app/relatorios/cartao_pela_celula.py:318-325,349-384`)

Há exceções no resumo bruto. `dias_abono` e `dias_acima_do_teto_da_janela` nascem do resultado da janela integral. Também é possível que a mudança dos insumos do motor altere um resultado dentro da competência. Portanto, a igualdade de todo o resumo ainda depende de medida. (`app/ponto/services/espelho.py:1313-1324`; efeito efetivo [nao verificado]).

### Comandos

| Comando | O que chega à saída |
|---|---|
| `e6_oraculo` | Comparação de minutos e dono da divergência, somente nos dias I..F. `app/ponto/management/commands/e6_oraculo.py:320-381,401-452` |
| `e6_piso_autopsia` | Soma, excesso sobre previsto e detalhe diário, limitados a I..F. `app/ponto/management/commands/e6_piso_autopsia.py:118-155` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Topo, soma da coluna recortada e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Divergências apenas nos dias presentes no PDF. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:78-108` |
| `diff_pdf_x_espelho` | Divergências de chaves comuns do resumo, inclusive tamanho das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:89-113` |

Os dias anteriores a I ficam fora dos confrontos diários. Mudanças indiretas nos valores dos dias dentro da competência [nao verificado].

### HE lavrada e escritor monetário

O caminho é:

1. `dias_na_janela` recorta o espelho em I..F antes de devolver os dias. (`app/ponto/services/he_pendente_lavrado.py:76-87`)
2. A foto de HE soma pontas, minutos, decisões e dias trabalhados desses dias. (`app/ponto/services/he_pendente_lavrado.py:98-117`)
3. O lavrador pode revogar recusas do sistema e medir novamente. Grava a foto em `MetricaSnapshot`. (`app/ponto/services/he_pendente_lavrado.py:186-258`)
4. A foto chega à Gestão de HE, ao PDF de HE e à central. (`app/ponto/views.py:809-812,942-970`; `app/ponto/services/gestao_he.py:459-483`)

Se a retirada do passado alterar minutos **dentro da competência**, uma recusa do sistema poderá passar pelo juiz de revogação e provocar recálculo de `FechamentoMensal` e `DiaPago`. (`app/ponto/portas/he.py:536-550`; `app/ponto/services/fechamento.py:1417-1478,2238-2247`)

O escritor mensal tem sua própria janela e seu próprio laço de apuração. O piso chega indiretamente, pela decisão de HE que disparou a escrita. (`app/ponto/services/fechamento.py:648-676`; `app/ponto/portas/he.py:549-550`)

A ponta pequena também utiliza essa apuração, inclusive no consumidor dos eventos, e consulta a competência inteira do dia. (`app/ponto/services/ponta_pequena.py:65-118`)

Movimento de HE, revogação ou dinheiro nas competências 11 e 12 [nao verificado].

### Portão do TXT

Há dois efeitos distintos no código atual.

- **Recusa estrutural do TXT:** mede tela versus PDF, topo versus coluna, builder e rubricas. A soma da coluna e os minutos por rubrica são recortados pela competência. O resultado chega ao carimbo e a `conferir`, que é consultado pela view de exportação. (`app/folha/porta_export.py:540-591,713-780,795-870`; `app/folha/views.py:155-162`)
- **Retenção individual por HE:** a medição preserva as pendências como informação. A elegibilidade individual usa a foto lavrada e o estado vigente da decisão. Pode devolver `status='fora'`, motivo `he_sem_decisao`. (`app/folha/porta_export.py:765-780`; `app/folha/export.py:1109-1150`)

O próprio job do portão pode atualizar a foto HE antes de concluir o carimbo, quando a competência permite. Portanto, há caminho da medição para a retenção individual. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29-60,254-257`)

A mudança efetiva da recusa do TXT ou da retenção individual [nao verificado].

### Cadastro x Realidade, teto e pautas

- **CxR:** descarta publicações do motor fora da competência antes de formar a lista. Conserva a contagem `fora_da_competencia`. Esse diagnóstico pode diminuir mesmo que os itens lavrados sejam iguais. (`app/ponto/services/cxr_na_lista.py:78-137`)
- **C9/C12:** a foto lavrada chega aos leitores de cadastro e realidade, com dia, causa e dono. (`app/ponto/services/cxr_na_lista.py:142-185`; `app/escala/services/cadastro_realidade.py:431-466,1087-1111`)
- **Teto:** os pares candidatos vêm da autoridade de turnos. A lista do motor pode alterar o dono do dia julgado. (`app/ponto/services/teto_na_lista.py:67-87,110-117`)
- **Pautas:** os candidatos vêm das células discordantes da competência. O dono pode mudar de ESTRUTURA para CADASTRO. Isso altera o alvo de abertura e fechamento de pauta. (`app/ponto/management/commands/e6_oraculo.py:104-110,182-195`; `app/ponto/management/commands/pautas_discordantes.py:86-134`; `app/ponto/services/pautas_dos_discordantes.py:147-220`)

Existe ainda um caminho indireto da lista CxR lavrada para a classificação das sobras da grade e para a ata gravada pelo cartório. (`app/escala/utils.py:1034-1058`; `app/escala/orfa_classe.py:105-108`; `app/ponto/services/cartorio.py:1614-1618,2192-2224`)

Movimento efetivo de dono, pauta e ata [nao verificado].

## 3. Quem precisa do passado anterior à apuração?

| Leitor | Necessidade |
|---|---|
| Tela administrativa | Histórico visual, faixa semanal e cards. `app/ponto/services/espelho.py:173-201` |
| App | Dias do mês civil anteriores à competência corrente, quando já passou o corte da empresa. `app/ponto/janelas.py:36-45`; `app/api/views.py:1299-1304,1543-1601` |
| Justificativas | Dias da janela móvel de 30 dias em que há turno aberto. `app/api/views.py:1946-1965` |
| Gaveta | As duas competências que sua pergunta representa. Usa diretamente o piso e pode perder o vínculo anterior. `app/colaboradores/services/drawer.py:103-135` |

O motor precisa também da **borda da jornada**. Essa necessidade já tem porta própria, que busca um dia antes e um dia depois, incluindo a geometria das células. (`app/ponto/janelas.py:9-19`; `app/ponto/services/espelho.py:1080-1089,1107-1109,1222-1229`)

Uma dependência adicional do motor em meses anteriores a essa borda [nao verificado].

## 4. A regra escrita e as três alternativas

- **L-037:** o período pedido manda, qualquer que seja o vínculo. A lei cita expressamente o `min(piso, apur_ini)`. (`app/docs/LEIS.md:87`)
- **L-038:** o PDF lê a mesma autoridade do espelho. (`app/docs/LEIS.md:88`)
- **PISO-NAO-SOBE-POR-BATIDA:** o corte ainda declara DIO e início da escala vigente como piso e impede a primeira batida de elevá-lo. (`app/docs/CORTES.md:406`)
- **JUIZ-VINCULO-DO-DIA-NASCE:** a pergunta sobre vínculo deve ser respondida para o dia. (`app/docs/CORTES.md:490`)
- **RESUMO-UMA-FONTE:** os totais da competência têm autoridade única. (`app/docs/CORTES.md:394`)

| Alternativa | Consequência |
|---|---|
| Manter | Preserva o histórico adicional atual. Seu começo continua dependendo da data de início do vínculo ativo, podendo deslocar-se após uma troca. `app/ponto/services/espelho.py:43-51,1300` |
| Perguntar ao dono dos dias | Permite reconhecer os vínculos históricos e suas geradoras. Exige definir previamente o horizonte da pergunta e o tratamento de dias sem vínculo. A autoridade em lote já existe. `app/escala/alimentacao.py:240-298,346-370` |
| Usar somente a janela pedida | Garante sua cobertura, elimina a expansão pelo piso e aproxima os leitores de competência do caminho exato já usado pelo cartão. Retira histórico hoje consumido pela tela e potencialmente pelo app. `app/docs/LEIS.md:87`; `app/ponto/services/espelho.py:1295-1302,173-201`; `app/api/views.py:1543-1601` |

**O piso precisa continuar existindo?** Para garantir a cobertura da competência, a necessidade já desapareceu com L-037. Para decidir o histórico visual, permanece uma escolha de produto documentada no corte O25 e materializada nos leitores. A eliminação integral do helper exige resolver também a gaveta. (`app/docs/LEIS.md:87`; `app/docs/CORTES.md:406`; `app/colaboradores/services/drawer.py:110-124`)

Meu parecer é medir primeiro a troca exclusivamente do começo para I, preservando o fim de cada chamador. A escolha posterior do horizonte visual poderá reutilizar o juiz do vínculo do dia. (`app/ponto/services/espelho.py:1295-1302`; `app/escala/alimentacao.py:346-370`)

## 5. Sonda de leitura

```python
# Executar em processo Django já inicializado, no tenant da cópia de ensaio,
# com filesystem somente leitura e Python -B.
# A sonda compara o começo atual com apur_ini, mantendo o teto de cada leitor.
# Nenhum --apply, CSV, PDF auditável, lavrar, relavrar ou exportar.
# Execução e compatibilidade operacional: [nao verificado].

import sys
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import Model
from django.utils import timezone
from django.test import RequestFactory
from django.core.management import call_command
from rest_framework.test import APIRequestFactory, force_authenticate

from colaboradores.models import Colaborador, Empresa
from colaboradores.services import ficha, drawer
from ponto.services import espelho as E
from ponto.services import he_pendente_lavrado as HE
from ponto.services import cxr_na_lista, teto_na_lista, ponta_pequena
from ponto.services import pautas_dos_discordantes as pautas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.janelas import janela_fechamento, janela_atual, janela_anterior
from ponto.models import projetar_revogacoes_he
from ponto.portas import he as porta_he
from folha import porta_export, export
from relatorios.pdf_espelho import _coletar_dados_espelho_mes
from relatorios import views as rv
from ponto import views as pv
from api.views import api_espelho_v2, api_justificativas

from ponto.management.commands import e6_oraculo, e6_piso_autopsia
from ponto.management.commands.pautas_discordantes import Command as Pautas
from relatorios.management.commands import (
    diff_pdf_x_espelho, pdf_x_espelho_divergentes,
    vinculo_do_dia_divergentes,
)

ANO = 2026
MESES = (11, 12)
AGORA = timezone.localtime(timezone.now())
HOJE = AGORA.date()
UM = timedelta(days=1)
GESTOR = SimpleNamespace(
    is_authenticated=True, is_superuser=True, is_staff=True,
)
stats = defaultdict(lambda: {
    'escopos_ok': 0, 'erros': 0, 'pessoas': set(),
    'pessoa_dias': set(), 'agregados': 0, 'tem_dias': False,
})


def canon(x):
    if isinstance(x, Model):
        return (x._meta.label, x.pk, getattr(x, 'orfa', None))
    if isinstance(x, (date, datetime, time, Decimal)):
        return str(x)
    if isinstance(x, dict):
        return sorted((str(k), canon(v)) for k, v in x.items())
    if isinstance(x, (list, tuple)):
        return [canon(v) for v in x]
    if isinstance(x, (set, frozenset)):
        return sorted((canon(v) for v in x), key=repr)
    if x is None or isinstance(x, (str, int, float, bool)):
        return x
    raise TypeError(type(x).__name__)


# Linhas comparáveis: (colab, data ou None, campo, valor).
# None na data significa resumo ou decisão sem localização diária.
def mapa(linhas):
    out = defaultdict(list)
    for cid, dia, campo, valor in linhas:
        chave = (cid, str(dia)[:10] if dia else None, campo)
        out[chave].append(repr(canon(valor)))
    return {k: sorted(v) for k, v in out.items()}


def par(leitor, mes, escopo, ler, piso_novo=date.max):
    s = stats[leitor, mes]
    try:
        with transaction.atomic():
            a = mapa(ler())
        # espelho.py:1300: min(date.max, apur_ini) == apur_ini.
        with transaction.atomic(), patch.object(
            E, 'piso_visual', return_value=piso_novo,
        ):
            b = mapa(ler())
    except Exception as exc:
        s['erros'] += 1
        print(leitor, mes, escopo, type(exc).__name__, '[nao verificado]')
        return

    s['escopos_ok'] += 1
    chaves = a.keys() | b.keys()
    s['tem_dias'] |= any(d is not None for _, d, _ in chaves)
    dif = {k for k in chaves if a.get(k) != b.get(k)}

    s['pessoas'].update(c for c, _, _ in dif if c is not None)
    s['pessoa_dias'].update(
        (c, d) for c, d, _ in dif if c is not None and d is not None
    )
    s['agregados'] += sum(c is None for c, _, _ in dif)


CAMPOS_DIA = (
    'status', 'status_rotulo', 'tem_card', 'batidas', 'retratadas',
    'veredito_dia', 'palavra_dia', 'cor_dia', 'minutos_realizados',
    'realizado_aberto', 'n_turnos_abertos', 'entradas_turno_aberto',
    'realizado_grade', 'pago_h', 'rubricas', 'falta_frase',
    'he_fora_da_janela', 'he_estado', 'ausencia', 'isencao',
    'folga', 'feriado', 'inconsistente',
)


def dias(c, linhas):
    return [
        (c.pk, d['data'], 'dia', {k: d.get(k) for k in CAMPOS_DIA})
        for d in linhas
    ]


def tela(c, mes):
    # ponto/views.py:158-222: captura o contexto realmente publicado.
    req = RequestFactory().get('/ponto/espelho/', {
        'mes': mes, 'ano': ANO, 'colab': c.pk,
    })
    req.user = GESTOR
    with patch.object(pv, 'render', lambda req, tpl, ctx: ctx):
        r = pv.espelho_ponto(req)
    linhas = dias(c, r['dias'])
    linhas.append((c.pk, None, 'resumo', r['resumo_mes']))
    linhas.append((c.pk, None, 'inicio',
                   min((d['data'] for d in r['dias']), default=None)))
    return linhas


def pdf(c, mes):
    # relatorios/pdf_espelho.py:239-243,314-323.
    r = _coletar_dados_espelho_mes(c, mes, ANO, agora=AGORA)
    return dias(c, r['dias']) + [(c.pk, None, 'resumo', r['resumo'])]


def app(c, mes, justificativas=False):
    # api/tests/test_espelho_app_fonte_e_geometria.py:72-75.
    view = api_justificativas if justificativas else api_espelho_v2
    req = APIRequestFactory().get('/api/', {'mes': mes, 'ano': ANO})
    force_authenticate(req, user=c.usuario)
    resposta = view(req)
    assert resposta.status_code == 200
    r = resposta.data
    if justificativas:
        return [
            (c.pk, d['data'], 'turno_aberto', d)
            for d in r['turnos_abertos']
            if janela_atual(date.fromisoformat(d['data']), c.empresa)[1].month == mes
        ]
    return [(c.pk, d['data'], 'dia', d) for d in r['dias']] + [
        (c.pk, None, 'resumo', r['resumo'])
    ]


def extrato(mes):
    # relatorios/views.py:505-639.
    req = RequestFactory().get('/relatorios/extrato/', {
        'mes': mes, 'ano': ANO,
    })
    req.user = GESTOR
    with patch.object(rv, 'render', lambda req, tpl, ctx: ctx):
        r = rv.extrato_parcial(req)
    return [
        (l['colaborador'].pk, None, 'turnos_abertos', l['turnos_abertos'])
        for l in r['linhas']
    ]


def ler_ficha(c, mes):
    # ficha.py:117-119,198-211.
    # Competência histórica: referência hipotética em seu último dia.
    _, fim = janela_fechamento(mes, ANO, c.empresa)
    r = ficha.ficha_do_colab(
        c, hoje=min(fim, HOJE), com_proposta=False, com_pendencias=False,
    )
    return [(c.pk, No

[truncado em 20000 de 35969 caracteres]

## 19/12 17:17 · sessao be8ec91e0077 · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: achado | proximo: decidir recobrar ou reabrir sob a trava da disputa, com RED do POST misto | onde: app/chamados/views.py:1468

## 1. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| O sistema já faz certo? | Parcialmente. Preserva a resposta anterior no histórico, mas retira a resposta vigente se existir qualquer resposta corrigível, mesmo havendo pendências vivas. `app/chamados/views.py:1476–1495`, `app/chamados/services/disputa_emissao.py:1871–1892` |
| Quantas pessoas afeta? | A triagem de 17/12 registra **198 pessoas**. A contagem atual e o número de pessoas que efetivamente sofreram o problema estão [nao verificado]. `app/docs/BACKLOG.md:3331` |
| Cabe na origem com validação ou aviso simples? | Sim. Os dois serviços necessários existem. O aviso também existe, mas o POST continua dando prioridade à reabertura. A decisão deve ocorrer sob a trava. `app/chamados/services/acoes_disputa.py:105–117`, `app/templates/chamados/partials/modal_fio.html:375–415`, `app/chamados/views.py:1468–1495` |
| A classe já foi curada ou está em outra obra? | A preservação do histórico foi entregue por REABRIR-NAO-DESTROI. O206 entregou o botão Cobrar resposta. A prioridade da cobrança na disputa mista permanece como complemento da porta da família chamado, com aval de 20/10. `app/docs/BACKLOG.md:1256`, `:1661`, `:3331` |

### O que acontece hoje, concretamente

Numa disputa aberta com uma pergunta respondida corrigível e uma pergunta pendente viva, o gestor confirma a retirada de uma resposta, o POST arquiva essa resposta e limpa seu estado vigente. A pergunta que já estava pendente continua pendente. O colaborador recebe a solicitação de corrigir o questionário. `app/chamados/views.py:1473–1477`, `:1496–1519`, `app/chamados/services/disputa_emissao.py:1834–1892`

**O RED da obra é inverter essa prioridade.** Havendo pendência viva, cobrar preservando a resposta vigente, seu instante, sua validação e sua trilha. Essa é a regra expressa no aval de 20/10. `app/docs/BACKLOG.md:3331`

### Sonda pela função real — descrição, sem execução

1. Percorrer as disputas abertas, considerando a eleição real do cartão por `disputas_do_chamado_em_lote`. Deduplicar por disputa e colaborador. `app/chamados/services/fio.py:121–182`
2. Obter as corrigíveis mediante `perguntas_corrigiveis(d)`. Obter as pendências vivas mediante o mesmo pré-filtro `q_nao_respondida()` e `pergunta_viva()` usados pelo POST atual. `app/chamados/juizes.py:1962–1968`, `app/chamados/views.py:1480–1485`
3. Contar disputas mistas, colaboradores distintos e respostas corrigíveis expostas à retirada. Estratificar os donos desligados pelo juiz `esta_desligado`, porque a execução atual os exclui. `app/colaboradores/services/desligamento.py:27–51`, `app/chamados/services/disputa_emissao.py:1846–1854`
4. Conferir a diferença entre o pré-filtro SQL do POST e a leitura composta usada por `espera_o_texto_do_colaborador`, chamada pelo cartão. `app/chamados/services/fio.py:226–252`
5. Medir o histórico de `DecisaoPergunta` com ato `REABERTURA`, por dia de `ato_em`, contando perguntas, disputas e colaboradores. Distinguir fotos com resposta anterior das que testemunham somente retirada de carimbo ou validação. `app/chamados/models.py:4816–4873`, `app/chamados/services/disputa_emissao.py:1871–1888`

A linha histórica testemunha o que foi retirado. A intenção do clique, a coexistência de outra pendência naquele momento e a atribuição de todos os atos ao gestor permanecem [nao verificado]. O escritor também é chamado por outras portas. `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365`

### Conferência do x_1 de 17/12

| Afirmação de x_1 | Situação nesta cópia |
|---|---|
| Histórico preservado | Confirmada. A foto integra a sequência de `DecisaoPergunta` e aparece no modal. `app/chamados/services/disputa_emissao.py:1871–1892`, `app/templates/chamados/partials/modal_fio.html:208–218` |
| Disputa mista ainda perde respostas vigentes | Confirmada. O ramo `if n` antecede a consulta às pendências vivas. `app/chamados/views.py:1476–1485` |
| Existe Cobrar resposta | Confirmada. Tem limite diário por colaborador e registra o envio. `app/templates/chamados/partials/modal_fio.html:388–390`, `app/chamados/views_cobrar.py:24–57` |
| POST sem corrigíveis recobra | Confirmada, desde que haja pergunta sem resposta viva. `app/chamados/views.py:1479–1495` |
| Confirmação avisa sobre a retirada | Confirmada nos dois formulários. `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`, `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414` |
| Decisão sob trava | A leitura das corrigíveis já ocorre sob trava. Falta aplicar a prioridade da pendência. `app/chamados/services/acoes_disputa.py:105–117` |
| Fila e lei existentes | Confirmadas. A linha atual registra também a triagem de 198 pessoas e a abertura depois do pouso da DESLIGADO. `app/docs/BACKLOG.md:3331` |

**Mudança relevante após DESLIGADO-PORTA-DO-CHAMADO.** O juiz e o escritor passaram a excluir a via `desligamento`, o escritor consulta o desligamento do dono sob trava, e a porta física do lote preserva a via terminal. A prioridade entre corrigíveis e pendências permanece igual. `app/chamados/juizes.py:1962–1968`, `app/chamados/services/disputa_emissao.py:1846–1854`, `app/chamados/models.py:4098–4107`, `app/chamados/views.py:1476–1485`

O pouso da fatia consta em `app/docs/BACKLOG.md:2366`. O diff histórico exato em relação à árvore de 17/12 está [nao verificado].

## 2. TRECHOS DAS PORTAS

### Mapa dos caminhos

| Porta | Trecho integral para recorte | Chegada |
|---|---|---|
| Detalhe do gestor | `app/templates/chamados/detalhe_local.html:320–337` | POST nativo |
| Modal do fio | `app/templates/chamados/partials/modal_fio.html:402–415` | POST HTMX na mesma rota |
| Rota comum | `app/chamados/urls.py:21` | `views.reabrir_disputa_supervisao` |
| Supervisão | `app/chamados/views.py:1415–1519` | Escritor ou recobrança |
| Correção pelo colaborador web | `app/templates/chamados/partials/_card_atendimento.html:201–211`, `app/chamados/urls.py:20`, `app/chamados/views.py:1354–1412` | `DisputaSupervisao.reabrir_por_colab` |
| Correção pelo colaborador API | `app/api/urls.py:94`, `app/api/views.py:2626–2664` | Mesma porta do modelo |
| Recusa explícita | `app/chamados/views.py:537–552`, `app/chamados/services/fio.py:898–915`, `app/ponto/services/veredito_celula.py:295–309` | `validacao.recusar_pergunta` |
| Lote de ausência rejeitada | `app/ponto/signals.py:300–301`, `app/chamados/services/materializacao.py:1307–1377` | Escritor de reabertura |
| Comando de cura do limbo | `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72` | Escritor mediante `--apply` |

Os cinco pontos de chamada de produção do escritor encontrados são `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365` e `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`. O reexport está em `app/chamados/models.py:5595`.

### Tela e fio

Os dois formulários enviam `disputa_anunciada` e `corrigiveis_anunciadas`. O detalhe usa POST nativo e o modal usa `hx-post`. Ambos consultam `perguntas_corrigiveis` pela tag/filtro. `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414`, `app/chamados/templatetags/chamados_tags.py:251–269`

A confirmação compartilhada, completa, em `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`.

```django
{% if n %}data-confirmar="Isto devolve as perguntas ao colaborador: as {{ n }} resposta(s) de agora saem da pergunta e ficam guardadas em Respostas anteriores." data-confirmar-verbo="Reabrir (guarda as respostas)"{% endif %}
```

### POST comum do gestor

Função completa em `app/chamados/views.py:1415–1519`. Imports de módulo relevantes em `:12–13`, `:22`. O trecho decisório completo está em `:1464–1495`, reproduzido abaixo.

```python
    from django.db import transaction
    from chamados.models import reabrir_para_correcao as _reabrir2
    from chamados.services.acoes_disputa import corrigiveis_sob_a_trava

    with transaction.atomic():
        qs, recusa = corrigiveis_sob_a_trava(chamado, d, disputa_anunciada=disputa_anunciada)
        if recusa:
            return _responder(*recusa)
        n = qs.count()
        if str(n) != corrigiveis_anunciadas:
            return _responder('aviso', 'A quantidade de respostas corrigiveis mudou desde que a tela foi exibida. '
                              'Recarregue a pagina.')
        if n:
            quantas = _reabrir2(qs)
        else:
            # REABRIR-PENDENTE-PELO-JUIZ: so recobra pergunta sem resposta E viva.
            from chamados.models import pergunta_viva as _viva_pend
            from chamados.juizes import q_nao_respondida
            sem_resp = list(PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=d).prefetch_related('decisoes'))
            total_pend = sum(1 for p in sem_resp if _viva_pend(p))
            if total_pend:
                from chamados.services.disputa_emissao import recobrar_questionario
                recobrar_questionario(chamado, d, request.user, request=request)
                return _responder('sucesso',
                                  'Cobrado de novo: %d pergunta(s) em aberto, aviso '
                                  'reenviado ao colaborador e prazo renovado. Se a '
                                  'resposta dele e que esta errada, use Rejeitar ou '
                                  'Corrigir.' % total_pend)
            if sem_resp:
                return _responder('aviso', '%d pergunta(s) sem resposta, nenhuma viva na fila: '
                                  'nada a cobrar do colaborador.' % len(sem_resp))
            return _responder('aviso', 'Nenhuma pergunta cadastrada nesta disputa.')
```

Na saída de reabertura, a view anexa ocorrência, tenta enviar push, registra `reabrir_disputa` e informa a quantidade reaberta. `app/chamados/views.py:1496–1519`

### Trava e releitura

Corpo completo de `app/chamados/services/acoes_disputa.py:105–117`, com imports.

```python
def corrigiveis_sob_a_trava(ch, d, *, disputa_anunciada):
    """F5 v5 achado 1 (CONTRATO-V2 (1)): o que AUTORIZA a supervisao a reabrir o questionario -- a disputa ABERTA do
    chamado (`fio._disputa_do_chamado`, a mesma que a porta resolveu) e as perguntas que o juiz da por corrigiveis --
    relido sob a trava do dono, na ordem C->D->Ch. Retorna (queryset, recusa). Chamar dentro de `atomic`."""
    from chamados.models import PerguntaDisputa, perguntas_corrigiveis as _corrig
    from chamados.services.fio import _disputa_do_chamado
    PerguntaDisputa.trava_na_ordem(d.colaborador_id, disputas=[d.pk], chamados=[ch.pk, d.chamado_id])
    fresca = _disputa_do_chamado(ch)
    if fresca is not None and fresca.colaborador_id != ch.colaborador_id:
        return None, ('erro', 'Nenhuma disputa aberta neste chamado.')
    if fresca is None or fresca.pk != d.pk or str(fresca.pk) != disputa_anunciada:
        return None, ('aviso', 'A disputa aberta mudou desde que a tela foi exibida. Recarregue a pagina.')
    return _corrig(fresca), None
```

### Escritor da reabertura

Fonte integral em `app/chamados/services/disputa_emissao.py:1801–1892`. Abaixo, corpo executável completo, com os imports. Docstring e comentários extensos foram omitidos do recorte.

```python
def reabrir_para_correcao(qs, *, por=None, motivo='', ato='reabertura'):
    campos = dict(respondida_em=None, validada_em=None, validada_por=None, resposta_colab='')
    from django.db import transaction
    from django.utils import timezone
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.services.trava_do_colaborador import exigir_colaboradores_travados
    if ato not in DecisaoPergunta.ATOS_COM_FOTO:
        raise ValueError('reabrir_para_correcao: ato %r nao leva foto (%s)' % (ato, DecisaoPergunta.ATOS_COM_FOTO))
    qs = qs.exclude(via_resolucao=PerguntaDisputa.VIA_DESLIGAMENTO)
    with transaction.atomic():
        _donos = set(qs.values_list('disputa__colaborador_id', flat=True))
        PerguntaDisputa.trava_na_ordem(_donos)
        exigir_colaboradores_travados(_donos, 'reabrir_para_correcao')
        from colaboradores.services.desligamento import esta_desligado
        qs = qs.exclude(esta_desligado(filtro=True, relacao='disputa__colaborador'))
        _agora = timezone.now()
        _linhas = PerguntaDisputa.linhas_do_evento(qs)
        _vazias = [
            _pk for _pk, _txt, _resp, _val, _mat, _via in qs.values_list(
                'pk', 'resposta_colab', 'respondida_em', 'validada_em', 'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and not ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None)]
        _so_no_ato = {
            _q.pk: DecisaoPergunta.composta(_q).validada_em
            for _q in (PerguntaDisputa.objects.filter(pk__in=_vazias).prefetch_related('decisoes')
                       if _vazias else ())}
        DecisaoPergunta.registrar([
            dict(pergunta_id=_pk, ato=ato, ato_texto=_txt or '', respondida_original_em=_resp,
                 validada_original_em=_val if _val is not None else _so_no_ato.get(_pk),
                 validada_original_por_id=_vpor, ato_em=_agora,
                 ato_por=por, ato_motivo=(motivo or '')[:240])
            for _pk, _txt, _resp, _val, _vpor, _mat, _via in qs.values_list('pk', 'resposta_colab', 'respondida_em',
                                                                            'validada_em', 'validada_por_id',
                                                                            'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None
                 or _so_no_ato.get(_pk) is not None)])
        n = PerguntaDisputa.descarimbar_em_lote(qs, **campos)
        PerguntaDisputa.acordar_celulas(_linhas)
        return n
```

A escrita física está em `app/chamados/models.py:4066–4107`, incluindo a guarda de integridade do par, a exigência de trava e a exclusão das vias preservadas. O trecho final é `:4098–4107`.

### Serviço que recobra

Fonte integral em `app/chamados/services/disputa_emissao.py:1987–2035`. Import de módulo em `:1`. Corpo executável completo, com os imports.

```python
from chamados.catalogo.motor import prazo_de_cobranca

def recobrar_questionario(chamado, disputa, autor, request=None):
    from django.utils import timezone as _tz
    from chamados.models import PerguntaDisputa
    from core.observ import engolir
    from chamados.juizes import q_nao_respondida
    pendentes = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()
    nome = getattr(autor, 'get_full_name', lambda: '')() or getattr(
        autor, 'username', 'sistema')
    if chamado is not None:
        chamado.definir_prazo_sla(prazo_de_cobranca(_tz.now()))
        with engolir('chamados', 'followup_trilha_recobranca', chamado_id=chamado.pk):
            from chamados.services import nota as _nota
            _nota.anexar_ocorrencia(chamado, '[Re-cobranca do questionario - %s]\n'
                          'Supervisao cobrou de novo as %d pergunta(s) que o '
                          'colaborador ainda nao respondeu. Push reenviado e ' [nao verificado]
                          'prazo renovado.' % (nome, pendentes), tipo='recobranca_questionario', autor_tipo='dp_rh', autor_user=autor if getattr(autor, 'pk', None) else None)
    enviou = False
    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
        push_fcm_colaborador( [nao verificado]
            disputa.colaborador, 'Voce tem pergunta em aberto',
            'A supervisao esta esperando sua resposta sobre o seu ponto.',
            tipo='disputa')
        enviou = True
    from core.auditoria import registrar_log
    registrar_log(request, 'recobrar_questionario', 'DisputaSupervisao',
                  disputa.pk,
                  'Re-cobranca por %s: %d pergunta(s) pendente(s), push ' [nao verificado]
                  'reenviado, prazo renovado' % (nome, pendentes))
    return {'pendentes': pendentes, 'push': enviou} [nao verificado]
```

Há uma divergência de universo dentro dessa porta. O POST conta pendências **vivas**, enquanto `recobrar_questionario` conta todas as perguntas selecionadas por `q_nao_respondida`. A quantidade na trilha pode divergir da quantidade apresentada ao gestor. `app/chamados/views.py:1482–1491`, `app/chamados/services/disputa_emissao.py:2010`, `:2017–2021`

### Demais chegadas ao escritor

- **Colaborador web e API.** A função compartilhada `DisputaSupervisao.reabrir_por_colab` limita as solicitações a duas, verifica disponibilidade da correção, trava o dono e relê a disputa. A chamada ao escritor passa autor e motivo. Recorte integral com imports em `app/chamados/models.py:2731–2823`, especialmente `:2769–2815`. A API traduz os estados em respostas HTTP em `app/api/views.py:2626–2664`.

- **Recusa explícita do gestor.** As cascas usam `acao_recusar_pergunta`; a regra mora em `recusar_pergunta`. O escritor recebe `ato=recusa`, preservando uma foto por ato. Recortes integrais em `app/chamados/services/acoes_disputa.py:77–102`, `app/chamados/services/validacao.py:934–1061`. Import e chamada em `app/chamados/services/validacao.py:964`, `:1032–1033`.

- **Lote de ausência rejeitada.** Revalida a rejeição e a ausência de outra cobertura sob trava. Devolve as perguntas que a ausência absorveu e reabre as disputas mediante a porta do sistema. Recorte integral com imports em `app/chamados/services/materializacao.py:1307–1377`, import `:1328`, chamada `:1365–1371`.

- **Comando de cura.** Confere o conjunto medido, apresenta diagnóstico e chama o escritor somente com `--apply`. Recorte integral com imports em `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72`, import `:45`, guarda `:49–54`, chamada `:71`.

- **Ressurreição e reabertura administrativa de disputa fechada.** São outras operações. A primeira alcança diretamente a porta de descarimbar em lote. A segunda pode abrir nova conversa/pergunta. `app/chamados/models.py:1655–1791`, `app/chamados/services/acoes_disputa.py:241–318`

## 3. ESCRITORES E LEITORES DO ESTADO

### Campos atingidos

| Estado | Efeito da reabertura |
|---|---|
| `resposta_colab` | Esvaziado |
| `respondida_em` | Anulado |
| `validada_em`, `validada_por` | Anulados |
| `materializada_em`, `materializada_por` | Anulados |
| `via_resolucao` | Esvaziada, respeitando vias preservadas |

`app/chamados/services/disputa_emissao.py:1834`, `app/chamados/models.py:4098–4107`

O estado apresentado da pergunta é propriedade derivada. A reabertura muda os insumos do cálculo. `app/chamados/models.py:3703–3722`

```python
    @property
    def estado(self):
        """Estado da pergunta. LEITURA de `pergunta_viva` (HX-ESTADO-LE-A-ORDEM, 26/08).

        Antes este corpo tinha lista propria de excecoes por via e discordava
        do juiz, do queryset e da celula sobre a MESMA pergunta. Agora a ordem
        de precedencia mora num lugar so; aqui e' so a traducao dela em rotulo.
        """
        from chamados.juizes import pergunta_respondida
        _lido = DecisaoPergunta.composta(self)
        if _lido.validada_em is not None:
            return self.RESOLVIDA if self.materializada_em is not None else self.VALIDADA
        if pergunta_viva(self):
            return self.RESPONDIDA if pergunta_respondida(_lido) else self.PENDENTE
        if self.materializada_em is not None:
            return se

[truncado em 20000 de 40847 caracteres]

## 19/12 17:13 · sessao c2c636a0f7a1 · - · - · origem=Ronald (tmux)

**Escritores fechados**

- Par texto/instante, sete sítios protegidos por selo AST. `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:45-64,244-252`.
  - `PerguntaDisputa._nascer`, `carimbar`, `descarimbar_em_lote`, `save`. `app/chamados/models.py:3476,3802,4067,4331`.
  - `responder_pergunta_disputa_core`, `responder_automaticamente`, `carimbar_resposta_pela_trilha`. `app/chamados/services/disputa_emissao.py:1636,1896,1944`.
  - Delegam ao lote `reabrir_para_correcao`, `ressuscitar_perguntas`, `devolver_instante_sem_texto_l130`. `app/chamados/services/disputa_emissao.py:1801`; `app/chamados/models.py:1790`; `app/chamados/services/validacao.py:483`.
- Veredito da resposta (`validada_em`, `validada_por`) tem os escritores acima pertinentes e `_carimbar_validacao`, `devolver_validacao_recusada`, `devolver_paridade_bug_par_103`. `app/chamados/services/validacao.py:165,243,341`; selo `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:32-43,617,629`.
- Carimbo de materialização tem dois escritores físicos na entidade PerguntaDisputa, `_escrever_carimbo` e `descarimbar_em_lote`. A via acrescenta `encerrar_por_fato_no_espelho` e `relavrar`. `app/chamados/models.py:3796,4067,4109`; `app/chamados/services/relavra_via.py:106`; selo `app/chamados/tests/test_o261e_f2_porta_carimbo.py:43-59,347-370`.
- Lavra do veredito do fato tem escritura independente por `lavrar` e backfill declarado. A reabertura não zera os campos `veredito_lavrado`, `julgado_em`, `janela_expira_em`. `app/chamados/veredito_lavrado.py:263-288`; `app/chamados/management/commands/backfill_veredito_lavrado.py:138-140`; `app/chamados/services/disputa_emissao.py:1834`; `app/chamados/models.py:4107`.
- Estado da pergunta é propriedade derivada, pela leitura composta, vitalidade e carimbo. `app/chamados/models.py:3703-3722`.
- Trilha imutável tem escritor `DecisaoPergunta.registrar`, leitura `leitura`, `_reduzir`, `composta`. Recusa e reabertura compensam tanto resposta quanto validação. `app/chamados/models.py:4816-4834,5006-5007,5024-5077,5150-5165,5296`.

**Leitores**

- Juízes centrais de vitalidade, resposta, faces SQL, corrigibilidade e fila de validação. `app/chamados/juizes.py:1595,1694,1701,1745,1777,1791,1962,1971`.
- Modelo, incluindo estado, validação, resposta atual e anteriores. `app/chamados/models.py:2102,3703,4232,4450,4458,4477`.
- Apresentação e telas. `app/chamados/services/apresentacao_resposta.py:18`; `app/chamados/templatetags/chamados_tags.py:180,252`; `app/templates/chamados/partials/modal_fio.html:207-236`; `app/templates/chamados/partials/_pergunta_card.html:25-46`; `app/templates/chamados/partials/_card_atendimento.html:97-197`.
- Fio, histórico, cobrança, tarefa e aplicativo. `app/chamados/services/fio.py:240,298,405,754,1023,1272,1560,1574,2651`; `app/chamados/services/historico.py:69,98`; `app/chamados/services/cobranca.py:221,242`; `app/chamados/services/tarefa_do_dia.py:387,450,539,680`; `app/chamados/services/pergunta_no_app.py:45,106,199`; `app/api/views.py:2442,2502,2532,2577`.
- Validação, materialização e reconciliação. `app/chamados/services/acoes_disputa.py:124,321`; `app/chamados/services/validacao.py:183,243,415,657,705,980,1144,1308`; `app/chamados/services/materializacao.py:140,186,266,298,948,1140,1474,2274,2376,2430`; `app/chamados/reconciliador.py:343,609,829,951,1372,1999`.
- Outras famílias. `app/colaboradores/services/ficha.py:173`; `app/colaboradores/services/desligamento.py:238,287`; `app/colaboradores/services/calendario.py:202,204,211,597,605`; `app/ponto/services/cartorio.py:1965`; `app/ponto/services/dia_do_colab.py:75`; `app/ponto/services/veredito_celula.py:275,278,286,376,377`; `app/folha/previa.py:152`.
- Catraca de leitores de instante cru declara esperado 0, com quatro exceções para outras perguntas, identificadas nominalmente. `app/chamados/tests/test_e3_catraca_respondedores.py:53-87,491-559`. Execução do selo e completude incluindo todos os aliases [nao verificado].

**Testes relevantes** [nao verificado]

| Teste | Comportamento fixado | [nao verificado]
|---|---|
| `test_MORDE_recobrar_nao_apaga_resposta_de_ninguem` | Disputa mista, serviço direto conserva resposta. Docstring afirma que botão misto escolhe reabertura por desenho. `app/chamados/tests/test_recobrar_questionario.py:123-142` |
| `test_RED_reabrir_renderizado_descreve_o_efeito_nos_dois_formularios` | Disputa mista anuncia retirada da resposta em detalhe/modal. Testa render, sem POST misto. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412-456` |
| `test_RED_a_resposta_reaberta_fica_como_fato`, `test_MORDE_a_pergunta_volta_a_pendente_como_antes`, `test_MORDE_pergunta_pendente_nao_fabrica_versao`, `test_MORDE_reabrir_duas_vezes_e_UMA_versao` | Foto histórica, limpeza da projeção e idempotência da foto. `app/chamados/tests/test_reabrir_nao_destroi.py:44,54,60,66` |
| `test_MORDE_a_mensagem_conta_so_a_viva`, `test_MORDE_so_a_morta_nao_cobra_ninguem` | Pendência viva distingue recobrança de recusa. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71,78` |
| `test_RED_post_recusa_corrigivel_a_mais_na_releitura_sob_a_trava`, `test_RED_post_recusa_queda_a_zero_sem_recobrar` | Anúncio obsoleto recusa inclusive quando a contagem cai a zero. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:191,205` |
| `test_z6_reabrir_pergunta_materializada_bloqueada_BUG` | Pergunta validada e materializada conserva instante. `app/chamados/tests/test_chamados_views_s109.py:375` |
| `test_sem_lastro_e_corrigivel_pelo_colab`, `test_validada_nao_e_corrigivel` | Carimbo sem lastro pode reabrir, com validação fica protegido. `app/chamados/tests/test_leitores_ouvem_a_lei.py:42,46` |
| `test_RED_corrigiveis_nao_lista_instante_sem_texto` | Par ilegal não conta como resposta corrigível. `app/chamados/tests/test_f1nova_b2_leitores.py:123` |
| `test_RED_A_reabertura_posterior_a_validacao_limpa_coluna_e_composta` | Escritor direto compensa validação chegada enquanto esperava a trava e conserva foto. `app/chamados/tests/test_e4c_f5_a1_leitura_sob_trava.py:38-60` |

**Mudança após DESLIGADO**

- A via terminal vence mesmo resposta existente. `app/chamados/models.py:3133`.
- O juiz de corrigibilidade e o escritor excluem via desligamento. O escritor também exclui colaborador desligado sob trava. `app/chamados/juizes.py:1962-1968`; `app/chamados/services/disputa_emissao.py:1846-1854`.
- O lote preserva a via. `app/chamados/models.py:4098-4107`.
- A view continua priorizando o ramo corrigível. Se o escritor devolver zero após a exclusão por desligamento, a view ainda segue para nota, push, log e mensagem de sucesso com zero. `app/chamados/views.py:1476-1519`.

**Achados adicionais**

- O juiz de corrigibilidade aceita qualquer pergunta respondida sem carimbo de materialização, mesmo que o juiz de vitalidade responda falso, devido ao `or`. Isso merece consideração nos casos de competência exportada. `app/chamados/juizes.py:1694-1698,1962-1968`.
- Recobrança conta todas as não respondidas, enquanto a mensagem do POST conta somente as vivas, podendo divergir da trilha. `app/chamados/services/disputa_emissao.py:2010-2035`; `app/chamados/views.py:1480-1495`.

Resultados de execução dos testes e impacto real em produção [nao verificado]. [nao verificado]

## 19/12 17:13 · sessao 517cb1086c54 · - · - · origem=Ronald (tmux)

**Entrada de obra:** o defeito continua no POST misto. O código prioriza `n` corrigíveis e só consulta pendentes vivas no `else`. Hoje preserva histórico, mas retira respostas vigentes. `app/chamados/views.py:1468-1495`, `app/chamados/services/disputa_emissao.py:1834-1892`.

O BACKLOG atualizado registra **198 pessoas** na triagem de 17/12, determina abrir depois da DESLIGADO e guarda o aval literal de preservar respostas e cobrar somente a pendente, com trilha. Contagem atual, execução da sonda e intenção dos cliques [nao verificado]. `app/docs/BACKLOG.md:3331`.

### Lei candidata

- L-007 exige escritor único, tripwire e trilha. Não define prioridade da disputa mista. `app/docs/LEIS.md:65`.
- L-130 define resposta pelo par texto e instante e exige limpar ambos quando realmente se reabre. Não decide quando reabrir. `app/docs/LEIS.md:153`.
- REABRIR-NAO-DESTROI preserva o fato e limita cobrança a pendentes. `app/docs/BACKLOG.md:1256`.
- O206 já curou o aviso e ofereceu Cobrar resposta. `app/docs/BACKLOG.md:1661`. Sua porta envia push, controla uma cobrança por dia e registra o envio. `app/chamados/views_cobrar.py:24-57`.
- O aval específico de 20/10 responde a prioridade da disputa mista. `app/docs/BACKLOG.md:3331`, `app/docs/PROMPTS.md:1296`.
- CORTES documenta a prévia de cobrança e o smoke das ações. Não estabelece prioridade adicional. `app/docs/CORTES.md:463,543,550`.
- O corte que preservava pergunta respondida no desligamento foi expressamente superado. Hoje a via própria encerra a respondida sem veredito, com informação ao DP. `app/docs/CORTES.md:548`, `app/docs/BACKLOG.md:744-745,1241,2366`.
- Exportação não equivale à tranca. L-113 altera L-092 e restringe a proteção especial à `GUARDA_COMPETENCIA`. CORTES:533 determina somente Validar nas perguntas vivas de disputas fechadas. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:533`.
- A regra escrita da disputa mista está respondida. Idempotência de dois cliques destinados à recobrança e tratamento do clique que abrange competências diferentes [nao verificado].

### Efeito da DESLIGADO

A reabertura exclui perguntas com via desligamento e também donos desligados sob trava. `app/chamados/services/disputa_emissao.py:1846-1854`. O juiz de corrigibilidade exclui a via. `app/chamados/juizes.py:1962-1968`.

O serviço de eleição da disputa e `corrigiveis_sob_a_trava` ainda podem selecionar disputa aberta residual sem consultar o dono desligado. A view anuncia sucesso mesmo se o escritor devolver zero. A hipótese de resíduo existente em produção [nao verificado]. `app/chamados/services/fio.py:161-182`, `app/chamados/services/acoes_disputa.py:105-117`, `app/chamados/views.py:1477,1496-1519`.

### Sonda proposta

Enumerar disputas eleitas abertas, contar corrigíveis pelo `perguntas_corrigiveis`, pendentes pelo `q_nao_respondida` mais `pergunta_viva`. Interseção positiva identifica mistura. Contar colaboradores distintos, disputas, dias e respostas vigentes atingidas. `app/chamados/juizes.py:936-977,1701-1704,1791-1794,1962-1968`.

No histórico, contar fotos `DecisaoPergunta.REABERTURA` com resposta original agrupadas pelo dia de `ato_em`, distinguindo `da_ressuscitacao`. Outros chamadores também criam fotos, logo a intenção do clique permanece [nao verificado]. `app/chamados/models.py:4834-4859,4866-4873`.

A função `recobrar_questionario` contabiliza todas não respondidas, apesar de a view exigir pelo menos uma viva. Precisa respeitar a mesma seleção para contar somente pendentes vivas. `app/chamados/services/disputa_emissao.py:2010-2035`, `app/chamados/views.py:1479-1494`.

### X_2

A cura restrita a `views.py`, `acoes_disputa.py`, templates e testes da reabertura não coincide nominalmente com os quatro caminhos do anexo x_2. `app/ponto/tests/test_resolver_f1a.py:436-445` dubla o escritor de reabertura para uma recusa explícita. Essa dependência reforça preservar a semântica do escritor genérico e colocar a decisão da cobrança na porta do questionário. `app/ponto/services/justificativa.py:72,215,262,316` usa a mesma trava. Conteúdo das alterações em voo [nao verificado].

### Demais itens de x_1

- Âncora mudou. A trava agora precede releitura do chamado, repetição do estado encerrado e guarda de duplicata, além de recusar desligado. Categoria ainda consta só antes da trava. `app/chamados/services/disputa_emissao.py:1486-1504`. O BACKLOG registra zero duplicatas e zero dias trocados em 17/12, obra não aberta. `app/docs/BACKLOG.md:3370`. A divergência de datas continua no código. `app/chamados/models.py:3443-3452,4434-4446`, `app/chamados/services/validacao.py:808-821`, `app/chamados/services/materializacao.py:623-643,1801-1821`, `app/ponto/registro_batida.py:192-201,221-229`.
- HJ-071 curada na cópia. `app/docs/BACKLOG.md:3452` registra 14 pessoas e 19 dias. `app/ponto/services/dia_decidido.py:434-440` formata o período, `app/ponto/services/espelho.py:314-337` fornece os dois atributos, `app/templates/ponto/espelho.html:207` e `app/relatorios/pdf_espelho.py:683-686` exibem. O app nativo permanece em item próprio. `app/docs/BACKLOG.md:3453`.

Nenhum arquivo foi alterado. Execução de sondas, testes e comprovação em produção [nao verificado]. [nao verificado]

## 19/12 17:12 · sessao 89b064502249 · - · - · origem=Ronald (tmux)

**Conclusão:** a disputa mista continua entrando primeiro na reabertura destrutiva das respostas vigentes, mesmo após DESLIGADO-PORTA-DO-CHAMADO. `app/chamados/views.py:1468–1495`

### Portas conferidas

| Porta | Encaminhamento |
|---|---|
| Detalhe e modal/fio | `app/templates/chamados/detalhe_local.html:320–337`; `app/templates/chamados/partials/modal_fio.html:402–415` → `app/chamados/urls.py:21` → `app/chamados/views.py:1415–1519` |
| HTML do colaborador | `app/templates/chamados/partials/_card_atendimento.html:201–211` → `app/chamados/urls.py:20` → `app/chamados/views.py:1354–1412` → `app/chamados/models.py:2731–2823` |
| API do colaborador | `app/api/urls.py:94` → `app/api/views.py:2626–2664` → mesma porta do modelo |
| Recusa explícita | `app/chamados/views.py:537–552`, `app/chamados/services/fio.py:898–911`, `app/ponto/services/veredito_celula.py:295–302` → `app/chamados/services/validacao.py:934–1061` |
| Lote de ausência rejeitada | `app/ponto/signals.py:300–301` → `app/chamados/services/materializacao.py:1307–1377` |
| Comando de cura | `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72` |

Os callsites executáveis de `reabrir_para_correcao` encontrados são `views.py:1477`, `models.py:2811`, `services/validacao.py:1032`, `services/materializacao.py:1365` e `management/commands/curar_perguntas_em_limbo.py:71`, todos sob `app/chamados/`. O reexport empregado pelo gestor está em `models.py:5595`.

### Escrita e decisão

- Escritor completo, incluindo imports internos: `app/chamados/services/disputa_emissao.py:1801–1892`.
- Recobrança completa: `app/chamados/services/disputa_emissao.py:1987–2035`, import global `:1`.
- Escritor físico em lote: `app/chamados/models.py:4066–4107`.
- Trava e releitura da disputa: `app/chamados/services/acoes_disputa.py:105–117`.
- Ordem real C→D→Ch→P: `app/chamados/models.py:3239–3342`.

O predicado de pendência já compartilhado pelo cartão é `aguarda_o_colaborador`, apoiado em `espera_o_texto_do_colaborador` e na leitura composta, combinado com o juiz de vitalidade. `app/chamados/services/fio.py:226–252`; `app/chamados/juizes.py:1707–1720`

A decisão da supervisão cabe nessa porta comum sob a trava, reusando os dois escritores conforme a intenção. A recobrança atualmente conta todas as perguntas sem resposta pelo pré-filtro SQL, embora o POST exija pelo menos uma viva. `app/chamados/views.py:1480–1495`; `app/chamados/services/disputa_emissao.py:2009–2010`

### Mudanças pós-DESLIGADO

- O juiz exclui `VIA_DESLIGAMENTO`. `app/chamados/juizes.py:1962–1968`
- O escritor exclui essa via e relê a situação de desligamento sob trava. `app/chamados/services/disputa_emissao.py:1846–1854`
- O lote preserva essa via. `app/chamados/models.py:4098–4107`
- A correção pelo próprio colaborador recusa dono desligado sob trava. `app/chamados/models.py:2797–2799`
- A recusa explícita protege pergunta encerrada no desligamento. `app/chamados/services/validacao.py:980–982`

Os 198 afetados são registrados na triagem do backlog. A contagem efetiva e a execução da sonda permanecem [nao verificado]. `app/docs/BACKLOG.md:3331`

## 19/12 17:12 · sessao 96c01ebe411e · - · - · origem=Ronald (tmux)

- HE: `dias_na_janela` chama o espelho com `hoje=fim` e recorta pela competência antes de contar pontas, minutos ou dias trabalhados. Os dias anteriores ao início da competência só podem influir indiretamente no motor e no pareamento. Impacto efetivo [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:76–117`
- Lavra HE: snapshot, revisão de recusas e recálculo de FechamentoMensal/DiaPago podem mudar se os minutos dentro da competência mudarem. `app/ponto/services/he_pendente_lavrado.py:186–258,287–310`; `app/ponto/portas/he.py:536–550`; `app/ponto/services/fechamento.py:1417–1478,2238–2247`
- Portão: mede HE mesmo de pessoas retidas por HE, filtra HE, soma realizada e teto de rubricas pela competência. HE ficou informativa no carimbo estrutural; a retenção individual do TXT usa o retrato lavrado e decisões vigentes. `app/folha/porta_export.py:187–202,345–349,532–564,706–780`; `app/folha/export.py:1109–1150`
- Há escrita adicional do retrato HE pelo próprio job do portão antes de concluir o carimbo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60,254–257`
- CxR: filtra itens do motor por competência, mas mantém contador dos itens externos descartados. A lista lavrada alimenta C12, C5 e C11, e o juiz do dono. `app/ponto/services/cxr_na_lista.py:78–149,165–185`; `app/escala/services/cadastro_realidade.py:234–244,447–466,589–599`
- Teto C9 e pautas: universo vem de pares ou células, independentemente do piso; a lista CxR pode mudar dono ESTRUTURA/CADASTRO. Pautas podem abrir/fechar como consequência. `app/ponto/services/teto_na_lista.py:67–87,110–117`; `app/ponto/management/commands/e6_oraculo.py:104–110,162–195`; `app/ponto/services/pautas_dos_discordantes.py:76–98,147–220`
- A lavra CxR também alimenta o motivo das sobras da grade, que pode chegar à ata gravada no cartório. `app/escala/utils.py:1034–1058`; `app/escala/orfa_classe.py:105–108`; `app/ponto/services/cartorio.py:807–809,1614–1618,2192–2224`; `app/ponto/portas/celula.py:1835–1838`.
- Sonda pode usar `patch.object(espelho, 'piso_visual', return_value=date.max)`, conservando os tetos reais de cada leitor, `apurar_lote(..., aplicar=False)`, `medir`, `Command.apurar`, `sincronizar(..., apply=False)` e o fechamento em `somente_leitura=True, retornar_objeto=True`. Escrita monetária hipotética requer projetar as recusas que a própria porta revogaria em `dry_run=True`. `app/ponto/services/espelho.py:1295–1302`; `app/ponto/services/he_pendente_lavrado.py:186–203`; `app/ponto/models.py:1292–1298,1316–1319`; `app/ponto/services/fechamento.py:746,1383–1389`

Nenhum arquivo criado, alterado ou apagado. Impactos em produção [nao verificado]. Na leitura, duas janelas de 125 e 135 linhas foram solicitadas sem justificativa prévia e a saída agregada foi truncada.

## 19/12 17:12 · sessao aae28dbc0b15 · - · - · origem=Ronald (tmux)

**Chamadores diretos de `espelho_do_colab`, além dos escritores de HE/CXR e portão**

| Chamador | Janela e consumidor |
|---|---|
| Admin | Competência navegada, de `min(piso,I)` até hoje. A faixa semanal usa todo o intervalo recebido, sem recorte pela competência. Os cards aparecem quando há dados do dia. `app/ponto/views.py:158-164,203-222`, `app/ponto/services/espelho.py:173-201`, `app/templates/ponto/espelho.html:149-185` |
| App | Competência atual se mês civil atual, competência navegada nos outros casos. Resposta contém todos os dias do mês civil. Cortar passado pode retirar batidas, palavras e valores do motor nos dias sem lavratura, mas a resposta mantém os dias civis. `app/api/views.py:1295-1304,1427-1458,1488-1515,1543-1601,1619-1652` |
| Cartão/PDF | Sempre `periodo_exato=True`, de I até `min(F,hoje-1)`. Piso inerte inclusive na rescisão. `app/relatorios/pdf_espelho.py:239-243,258-259,293-323`, `app/ponto/services/espelho.py:1295-1300` |
| Extrato parcial | Mês civil, até `min(hoje,último dia)`. Só consome `resumo.turnos_abertos`; dinheiro vem de DiaPago. Publicação CSV e tela. `app/relatorios/views.py:532-541,557-569,578-588,615-622,636-639` |
| Ficha/copiloto | Competência atual, até hoje. Consome resumo de trabalhadas, extras, turnos, abertos e fonte. Cabeçalho usa `com_horas=False`. `app/colaboradores/services/ficha.py:117-119,198-211,267-283`, `app/api/views_mensageria.py:1149-1150` |

**Comandos e cron**

- `e6_oraculo` usa competência e hoje opcional. Compara exclusivamente I..F e calcula dono da divergência, podendo escrever CSV se solicitado. `app/ponto/management/commands/e6_oraculo.py:296-342,362-381,406-452`.
- `InsumosDoDono.cxr()` carrega espelho quando necessário e `dono(data)` consulta pertencimento da data ao conjunto CXR. `app/ponto/management/commands/e6_oraculo.py:149-172,182-195`.
- `e6_piso_autopsia` usa F+1, mas soma, cap e detalhe só I..F. `app/ponto/management/commands/e6_piso_autopsia.py:65-67,118-150`.
- `vinculo_do_dia_divergentes --topo-x-coluna` usa F+1 e compara topo, soma da coluna limitada a I..F e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75`.
- `pdf_x_espelho_divergentes` usa F+1. Só confronta dias presentes no PDF. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:56-73,92-108`.
- `diff_pdf_x_espelho` usa hoje real menos um dia, e compara resumo por chaves e tamanho das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:50-51,74-76,89-113`.
- Esses comparadores são sob demanda. `app/config/crons.py:1023-1031,1143-1154,1163-1167,1204-1212,1225-1230`.
- Cron HE, CXR, teto e portão chegam pelos serviços escritores. `app/config/crons.py:561-562,1683-1711,1915-1935`. Pautas discordantes são sob demanda, dry por padrão. `app/config/crons.py:1577-1593`.

**Passado e recortes**

O admin efetivamente utiliza dias anteriores à apuração para a faixa e os cards. O app também pode precisar desse passado quando o dia corrente já ultrapassou o corte: a competência muda para a seguinte, mas o mês civil exibido continua inteiro. `app/ponto/services/espelho.py:173-201`, `app/templates/ponto/espelho.html:149-185`, `app/ponto/janelas.py:36-45`, `app/api/views.py:1299-1304,1543-1601`.

A autoridade já carrega a borda de um dia em cada extremidade para apurar batidas, feriados e geometria. A necessidade dessa borda já tem resposta própria. `app/ponto/janelas.py:9-19`, `app/ponto/services/espelho.py:1080-1089,1107-1109,1222-1229`.

Turnos, soma de períodos, inconsistências e abertos são recortados pela competência no montador. `app/ponto/services/espelho.py:473-480,634-637,694-695`. `folha_manda` lê a competência independentemente do piso e sobrescreve os valores disponíveis. `app/ponto/services/espelho.py:1369-1372`, `app/relatorios/cartao_pela_celula.py:189-201,318-325,349-384`. Há chaves do resumo que vêm do resultado integral, como `dias_abono` e `dias_acima_do_teto_da_janela`. `app/ponto/services/espelho.py:1313-1322`. Efeitos indiretos sobre períodos dentro da competência e quantidades reais [nao verificado].

**Sonda**

O teste existente comprova chamada da API por `APIRequestFactory` e `force_authenticate`, retornando `.data`. `app/api/tests/test_espelho_app_fonte_e_geometria.py:72-75`. Usar o coletor do PDF, pois a emissão auditável persiste registro. `app/relatorios/pdf_espelho.py:812-851`. Para simular apenas a retirada do piso, substituir temporariamente `piso_visual` por função que retorna `date.max`, forçando o `min` a escolher I sem alterar o teto. `app/ponto/services/espelho.py:1295-1300`. Execução da sonda [nao verificado].

## 19/12 17:11 · sessao 9b076cf0ff5e · - · - · origem=Ronald (tmux)

**Leitura confirmada — achado.** O período solicitado já prevalece sobre o piso no espelho. O vínculo ativo ainda determina quanto passado adicional entra na janela dos chamadores não exatos. A gaveta continua usando o piso como corte (app/ponto/services/espelho.py:1296-1302; app/colaboradores/services/drawer.py:110-124).

### 4. Regra escrita e alternativas

- **L-037:** cobertura do período solicitado pelas células de cada dia, qualquer vínculo. Cita expressamente `min(piso, apur_ini)` (app/docs/LEIS.md:87).
- **L-038:** PDF consome a mesma autoridade do espelho (app/docs/LEIS.md:88).
- **PISO-NAO-SOBE-POR-BATIDA:** ainda prescreve `max(DIO, início da escala vigente)` e impede que primeira batida eleve o piso. O corte registra que seu selo de igualdade entre dias previstos e exibidos ainda não foi construído (app/docs/CORTES.md:406).
- **JUIZ-VINCULO-DO-DIA-NASCE:** a pergunta declarada é qual vínculo vale **neste dia** (app/docs/CORTES.md:490). A autoridade considera a geradora dentro da vigência e pode devolver `None` (app/escala/alimentacao.py:240-298). Para vários dias existe o carregador único `vinculos_dos_dias` (app/escala/alimentacao.py:346-370).

| Alternativa | Consequência |
|---|---|
| Manter | Preserva histórico adicional, condicionado ao início do vínculo ativo hoje. Trocar o vínculo pode alterar esse histórico. Na gaveta pode cortar dias anteriores, inclusive dias com outro dono válido (app/ponto/services/espelho.py:43-51,1300; app/colaboradores/services/drawer.py:110-124). |
| Perguntar ao dono dos dias | Preserva a autoridade histórica por célula e vigência. Precisa de horizonte explicitamente definido, pois o juiz responde por dia e pode retornar `None` (app/escala/alimentacao.py:240-298,346-370). |
| Usar a janela solicitada | Satisfaz a cobertura de L-037. Retira a expansão anterior à apuração no espelho. O ramo `periodo_exato` já segue essa solução, com teto em `ate_ontem` (app/docs/LEIS.md:87; app/ponto/services/espelho.py:1296-1300). |

A alteração da janela cabe na origem compartilhada. A retirada do helper inteiro também exigiria resolver seu consumidor direto na gaveta e a prescrição explícita do corte de O25 (app/ponto/services/espelho.py:1300; app/colaboradores/services/drawer.py:103-124; app/docs/CORTES.md:406). Impacto efetivo nas competências 11 e 12 [nao verificado].

### 6. Testes confirmados [nao verificado]

| Arquivo e linha | Teste | Contrato | [nao verificado]
|---|---|---|
| app/ponto/tests/test_caracterizacao_espelho_unit.py:164 | `test_piso_default_dio` | DIO sem escala |
| Mesmo arquivo:170 | `test_MORDE_a_escala_puxa_o_piso_e_a_batida_NAO` | Início da escala ativa fixa piso |
| Mesmo arquivo:193 | `test_piso_clampa_em_hoje` | Piso limitado a hoje |
| app/ponto/tests/test_piso_nao_sobe_por_batida.py:71 | `test_MORDE_a_primeira_batida_nao_eleva_o_piso` | Primeira batida não eleva |
| Mesmo arquivo:79 | `test_MORDE_quem_bateu_e_quem_nao_bateu_tem_o_MESMO_piso` | Independência da batida |
| Mesmo arquivo:86 | `test_a_batida_tambem_nao_REBAIXA_o_piso` | Batida anterior não reduz |
| Mesmo arquivo:91 | `test_os_outros_dois_degraus_seguem_de_pe` | DIO e início do vínculo |
| Mesmo arquivo:104 | `test_o_piso_nunca_passa_de_hoje` | Limite superior |
| Mesmo arquivo:119 | `test_MORDE_o_dia_previsto_antes_da_1a_batida_CHEGA_ao_espelho` | Dias anteriores à primeira batida exibidos |
| app/relatorios/tests/test_cartao_cobre_o_periodo.py:66 | `test_MORDE_periodo_que_comeca_ANTES_do_vinculo_novo_cobre_TUDO` | Período partido integral |
| Mesmo arquivo:79 | `test_MORDE_o_outro_lado_periodo_curto_nao_alarga` | Cartão curto exato |
| Mesmo arquivo:88 | `test_um_vinculo_so_tambem_cobre` | Vínculo único |
| Mesmo arquivo:98,118-130 | `test_MORDE_a_TELA_tambem_cobre_o_periodo_e_nao_so_o_cartao` | Piso expressamente fixado em 12/09, vínculo novo, tela cobre anterior |
| app/ponto/tests/test_caracterizacao_espelho.py:53,75-79 | `test_contrato_context` | Começo <= apur_ini e primeira batida, fim = hoje. Aceita histórico adicional, sem exigi-lo |
| app/core/tests/test_espelho_tela_le_a_folha.py:121,133-134 | `test_o_que_ainda_NAO_fecha_esta_declarado_e_e_a_JANELA` | Começo <= apur_ini; texto registra que igualar janelas resolveria divergências geométricas |
| app/api/tests/test_bug139_espelho_app_mesma_fonte.py:73 | `test_MORDE_app_e_admin_incluem_o_vinculo_ANTERIOR_do_periodo` | App e admin somam vínculo anterior dentro da competência |
| app/ponto/tests/test_espelho_piso_adocao.py:36,60 | `test_piso_adocao_nao_floda_inconsistencia`, `test_sangria_anomalia_nao_pinta_mes_inteiro` | Limite de inconsistências |
| app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235-246 | `test_MORDE_o_recorte_da_soma_le_o_dia_da_jornada` | Soma por dia da jornada; piso não chama `dia_das_batidas` |
| app/ponto/tests/test_o81_celula_da_competencia.py:38,45 | `test_RED_a_celula_e_lida_de_max_data_ini_apur_ini`, `test_RED_o_builder_cobre_SO_o_que_vem_antes` | Recorte da célula e tratamento histórico |
| app/relatorios/tests/test_falta_um_significado.py:144,165 | `test_MORDE_ha_UM_sitio_que_aplica_a_folha_e_os_dois_caminhos_passam_por_ele` | Chamada PDF obrigatoriamente `periodo_exato=True` |
| app/relatorios/tests/test_pdf_sem_regra_propria.py:135 | `test_MORDE_nenhuma_linha_do_cartao_e_de_fora_da_competencia` | Exclui linhas e marcas de jornada fora da competência |

A gaveta também cristaliza seu piso atual nos testes `test_RED_troca_escala_ouve_a_geradora_do_dia`, linha 185, e `test_RED_consulta_em_lote_uma_vez_para_a_janela_inteira`, linhas 230-250. O primeiro exige começo no vínculo novo, o segundo exige os pares iniciados nele. O fallback em mês civil artificialmente invertido fica fixado em `test_envelope_e_valores`, linhas 97-103 (app/colaboradores/tests/test_drawer_caracterizacao.py).

### 7. ENTRADA-DE-OBRA

- **Já faz?** Sim, cobertura da competência no espelho e cartão. O uso de vínculo ativo para decidir histórico continua declarado em ABERTO (app/ponto/services/espelho.py:1296-1302; app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:242-243).
- **Quanto afeta?** [nao verificado]. A lei exige colabs e dias medidos, com corte inferior a 10 pessoas e nenhum dinheiro já exportado incorretamente (CLAUDE.md:233-238). Os cortes posteriores requerem medição real em minutos e estratificação causal, universo inteiro e conferência na competência anterior (app/docs/CORTES.md:736,743).
- **Cabe na origem?** Sim, pela escolha da janela no espelho e uso da autoridade diária existente. A gaveta requer tratamento próprio por usar o helper diretamente (app/ponto/services/espelho.py:1296-1302; app/colaboradores/services/drawer.py:103-124).
- **Mesma classe?** A obra REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE tinha a mesma classe de leitura corrente sobre período passado. O BACKLOG registra encerramento sem pouso em 17/12 após medida de alcance (app/docs/BACKLOG.md:1816). CASA-ESCALA-E4/E5 compõe a família de cobertura e escolha do vínculo (app/docs/BACKLOG.md:1885-1886). A obra atual consta como complemento de DOSSIES-DAS-CELULAS (app/docs/GRADE-MESTRA.json:566).

**Limite:** Uma janela solicitada de 135 linhas do teste de cartão excedeu a dieta de aproximadamente 120 linhas sem motivo prévio. Nenhum arquivo foi alterado. Produção e execução dos testes [nao verificado]. [nao verificado]

## 19/12 17:07 · sessao b679b166642d · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:65

Implementação entregue nos cinco arquivos da obra. `py_compile` passou em todos. Os quatro mutantes passaram em `git apply --check`. [nao verificado]

[Diff completo, incluindo o teste novo](/tmp/tmp.2art8zGM3m/VINCULO-DE-HOJE-FORA-DO-CENSO.diff). As alterações estão na cópia autorizada. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Carregador em duas etapas, com delegação a `vinculos_dos_dias` e referência ao irmão singular. `app/escala/alimentacao.py:373` |
| D2 | Janela calculada uma vez por empresa. Ausência de referência excluída do mapa. `app/ponto/services/fechamento_lista.py:75` e `:83` |
| D3 | Recorte por ciclo histórico, condicionado à presença de `ciclo`. `app/folha/services/ranking_he.py:129` |
| D4 | `tipo_escala` já carregado nas duas consultas de candidatos. `app/escala/alimentacao.py:154` e `:160` |
| D5 | Ambos os leitores transferidos para CURADOS. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44` |
| D6 | Preservados os caminhos da prontidão, TXT, travas e fechamento gravado. `app/ponto/services/fechamento_lista.py:92`, `:100`, `:117` e `app/folha/services/ranking_he.py:146` |
| D7 | Quatro testes com relógio congelado, objetos reais e células produzidas pela porta de geração. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:28`, `:58`, `:65`, `:121`, `:142` e `:152` |

A contagem de consultas compara 2 e 6 colaboradores nas mesmas duas empresas, usando o modo Todas para isolar o carregamento dos rótulos da lista. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121` e `:152`.

## Testes existentes [nao verificado]

Por inspeção, seguem válidos os contratos abaixo. Execução da suíte [nao verificado]. [nao verificado]

- Tique do TXT e ausência de veredito em Todas. Preservada a chamada ao juiz. `app/ponto/tests/test_fech_tique_pelo_juiz.py:88` e `:112`.
- Aprovação, âncora e travas. Preservada a leitura de `travas_aprovacao`. `app/ponto/tests/test_tela_fechamento_le_o_juiz.py:80` e `:113`.
- Rescisão por janela da empresa. Preservado o mesmo fim da competência. `app/ponto/tests/test_h12_rescisao_na_linha.py:41`.
- Universo da tela e do lote. Preservados os colaboradores recebidos pelo construtor. `app/ponto/tests/test_fechamento_tela_escopo.py:97` e `:109`.
- Turnos abertos gravados e retenção de HE. Preservadas as respectivas autoridades. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:68` e `app/folha/tests/test_he_retem_so_o_colab.py:600`.
- Ranking sem ciclo, ordenação, somas, filtro de posto e carimbo. Preservados os caminhos existentes. `app/folha/tests/test_ranking_he.py:57`, `:106`, `:124` e `app/folha/tests/test_k6_competencia_entregue.py:169`.
- Referência singular. Preservada sua implementação. `app/ponto/tests/test_referencia_pergunta_a_juiza.py:40`, `:45` e `:52`.

## Mutantes RED-CERTO

Os resultados comportamentais abaixo são esperados por inspeção. Execução dos mutantes [nao verificado].

### M1 — Lista volta ao vínculo ativo

Devem falhar `test_RED_lista_traz_a_escala_da_competencia_em_lote` e `test_RED_lista_sem_referencia_fica_fora_do_mapa_mesmo_com_ativo_hoje`, respectivamente pela escala posterior e pela inclusão indevida no mapa. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121` e `:142`.

```diff
diff --git a/app/ponto/services/fechamento_lista.py b/app/ponto/services/fechamento_lista.py
--- a/app/ponto/services/fechamento_lista.py
+++ b/app/ponto/services/fechamento_lista.py
@@ -81,5 +81,9 @@
     # VINCULO inteiro: a coluna usa a grafia canonica do plano de escalas
     # ({% rotulo_escala %} + 'desde'). Chave ausente alimenta sem_escala.
-    _esc_lbl = {cid: ec for cid, ec in vinculos_de_referencia(janelas).items() if ec is not None}
+    _esc_lbl = {}
+    for _e in _ECr.objects.filter(
+            colaborador__in=qs_colab, ativa=True).select_related('tipo_escala'):
+        if _e.tipo_escala:
+            _esc_lbl[_e.colaborador_id] = _e
     # FECH-TIQUE-PELO-JUIZ (22/09): quem entra no TXT e pergunta do juiz do TXT, feita UMA vez por lista.
     _veredito = {}
```

### M2 — Ranking volta ao vínculo ativo

Deve falhar `test_RED_ranking_recorta_pelo_ciclo_da_competencia_em_lote`. O mutante inverte os colaboradores incluídos e altera os totais de HE. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:171`.

```diff
diff --git a/app/folha/services/ranking_he.py b/app/folha/services/ranking_he.py
--- a/app/folha/services/ranking_he.py
+++ b/app/folha/services/ranking_he.py
@@ -128,16 +128,10 @@
 
     if ciclo:
-        from escala.alimentacao import vinculos_de_referencia
-        from folha.export import janela_competencia
-
-        janelas_por_emp = {}
-        janelas = {}
-        for x in linhas:
-            colab = x.colaborador
-            if colab.empresa_id not in janelas_por_emp:
-                janelas_por_emp[colab.empresa_id] = janela_competencia(colab.empresa, mes, ano)
-            janelas[colab.pk] = janelas_por_emp[colab.empresa_id]
-        ciclos = {cid: ec.tipo_escala.tipo_ciclo
-                  for cid, ec in vinculos_de_referencia(janelas).items() if ec is not None}
+        from escala.models import EscalaColaborador
+
+        ciclos = {ec.colaborador_id: getattr(ec.tipo_escala, 'tipo_ciclo', None)
+                  for ec in EscalaColaborador.objects.filter(
+                      ativa=True, colaborador_id__in=[x.colaborador_id for x in linhas]
+                  ).select_related('tipo_escala')}
         linhas = [x for x in linhas if ciclos.get(x.colaborador_id) == ciclo]
 
```

### M3 — Lote para no último dia

Deve falhar `test_RED_lote_iguala_singular_inclusive_quando_o_fim_e_orfao`. O colaborador com vínculo encerrado antes do fim recebe `None` indevidamente. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:85` e `:94`.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -382,13 +382,4 @@
     ultimos = vinculos_dos_dias((cid, fim) for cid, (ini, fim) in janelas.items())
     referencias = {cid: ultimos[cid, fim] for cid, (ini, fim) in janelas.items()}
-    pendentes = {cid: janelas[cid] for cid, ec in referencias.items() if ec is None}
-    if pendentes:
-        dias = vinculos_dos_dias(
-            (cid, ini + datetime.timedelta(days=n))
-            for cid, (ini, fim) in pendentes.items()
-            for n in range((fim - ini).days + 1))
-        for (cid, _dia), ec in sorted(dias.items(), reverse=True):
-            if referencias[cid] is None and ec is not None:
-                referencias[cid] = ec
     return referencias
 
```

### M4 — Lote escolhe o dia mais antigo

Deve falhar `test_RED_lote_iguala_singular_inclusive_quando_o_fim_e_orfao`. A janela órfã no final contém dois vínculos sucessivos. O mutante escolhe o 5x2 anterior ao 12x36 esperado. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81` e `:94`.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -388,5 +388,5 @@
             for cid, (ini, fim) in pendentes.items()
             for n in range((fim - ini).days + 1))
-        for (cid, _dia), ec in sorted(dias.items(), reverse=True):
+        for (cid, _dia), ec in sorted(dias.items()):
             if referencias[cid] is None and ec is not None:
                 referencias[cid] = ec
```

LEI-AKITA: origem=app/ponto/services/fechamento_lista.py::montar_resumos e app/folha/services/ranking_he.py::ranking, testemunha=escala/alimentacao.py::vinculos_dos_dias, RED=app/ponto/tests/test_vinculo_de_referencia_em_lote.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico

**Validação pendente do Code e do opus verificador.** Suíte, RED e morte comportamental dos mutantes [nao verificado]. [nao verificado]

## 19/12 17:04 · sessao cca23e99b44a · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code verifica RED, mutantes e suite; opus verifica diff | onde: app/colaboradores/services/drawer.py:73

**Entrega:** [diff integral](/tmp/tmp.TeSUe10DpG/vinculo-de-hoje-fora-do-censo.diff) e [r.md](/tmp/tmp.TeSUe10DpG/r.md).

Sintaxe conferida com `py_compile`, `git diff --check` aprovado e três patches mutantes aplicáveis pelo `git apply --check`. Execução da suíte, REDs e morte dos mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Janela inteira consultada em lote e grade iniciada pelo primeiro dia com dono. `app/colaboradores/services/drawer.py:64-75,130` |
| D2 | Janela sem dono fica sem calendário e sem aviso. `app/colaboradores/services/drawer.py:124-128` |
| D3 | Removidos o ramo invertido e seu mock. `app/colaboradores/services/drawer.py:124-137`, `app/colaboradores/tests/test_drawer_caracterizacao.py:74-97` |
| D4 | Posto da batida pelo dia do turno, com precedência da substituição. `app/colaboradores/services/drawer.py:50-92` |
| D5 | Carga única de vínculos reutilizada. Teste fixa a janela completa. `app/colaboradores/tests/test_drawer_caracterizacao.py:301-336` |
| D6 | Quatro testes novos pela porta HTTP. `app/colaboradores/tests/test_drawer_caracterizacao.py:136-200` |

## Testes existentes [nao verificado]

- `test_envelope_e_valores` perde somente o mock da janela invertida. `app/colaboradores/tests/test_drawer_caracterizacao.py:74-97`
- `test_RED_troca_escala_ouve_a_geradora_do_dia` passa a esperar o calendário histórico. Asserções do posto preservam a verificação da precedência da geradora. `app/colaboradores/tests/test_drawer_caracterizacao.py:232-277`
- O teste de lote passa a exigir a janela inteira independentemente da vigência ativa. `app/colaboradores/tests/test_drawer_caracterizacao.py:301-336`

## Mutantes

Aplicar separadamente sobre a cura. Todos passaram pela conferência de aplicabilidade. Morte dos mutantes [nao verificado].

**M1 — restaurar o começo pelo vínculo ativo.** Deve falhar `test_RED_troca_escala_grade_comeca_no_vinculo_anterior`, em `data_ini`. `app/colaboradores/tests/test_drawer_caracterizacao.py:145`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -130 +130,2 @@
-        _ini = min(_hoje, min(dia for (_, dia), v in vinculos.items() if v is not None))
+        from ponto.services.espelho import piso_visual
+        _ini = max(_ini, piso_visual(colab, _hoje))
```

**M2 — restaurar o posto de hoje nas batidas.** Devem falhar `test_RED_batidas_antes_e_depois_da_troca_mostram_seus_postos` e `test_RED_janela_sem_dono_sem_calendario_e_batidas_sem_posto`. `app/colaboradores/tests/test_drawer_caracterizacao.py:164-170,197-200`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -85 +85 @@
-            posto_b = vinculo.posto.nome if vinculo else '-'
+            posto_b = posto_nome or '-'
```

**M3 — usar o dia civil da batida.** Deve falhar `test_RED_batida_da_madrugada_da_troca_mostra_posto_do_turno`, pois a saída da madrugada receberia o posto novo. `app/colaboradores/tests/test_drawer_caracterizacao.py:172-190`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -80 +80 @@
-        dia = dias_turno.get(b.pk, local.date())
+        dia = local.date()
```

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=app/colaboradores/tests/test_drawer_caracterizacao.py, quem-mais-le=app/colaboradores/views.py:3112-3114 e app/templates/colaboradores/partials/_drawer_diagnostico.html:32-54, juizes novos=0, padrao=juiz unico

## 19/12 16:58 · sessao 177eb9f95e0e · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_contract_competencia_lavrada.py:192

**Diff entregue:** [competencia-paga-um-juiz.diff](/tmp/tmp.EVAQZaGFel/competencia-paga-um-juiz.diff).

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Normalizador único, utilizado pelas três guardas e respectivas trilhas. `app/ponto/portas/celula.py:140,175,707,1346,1396` |
| D2 | Normalização antes da projeção retroativa e da preparação da reversão. Mínimo de dez caracteres preservado na porta exportada. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:64`, `app/ponto/management/commands/aplicar_col900.py:150`, `app/ponto/portas/regen_exportada.py:102` |
| D3 | Autoridade da lavra, assinaturas, defaults e mensagens preservados. `app/ponto/portas/celula.py:145,254,669,717,1311,1353` |
| D4 | Selos das três guardas, dos comandos e do motivo normalizado na trilha. `app/ponto/tests/test_contract_competencia_lavrada.py:192,201,216,228,263,282,296,337` |
| D5 | Bordas de 21/07 e 20/08 cobertas. O colaborador sem holerite precede o regenerado tanto por nome quanto por PK. `app/ponto/tests/test_contract_competencia_lavrada.py:38,174,195,198` |
| D6 | Asserções existentes preservadas. A montagem do selo sem banco da reversão passou a carregar o normalizador real, ajuste adicional aos cinco arquivos inicialmente enumerados. `app/ponto/tests/test_reverter_exportada_sem_banco.py:31,167,511,537` |

## Censo

**Zero leitores testando `apesar_da_lavra` cru antes da guarda.**

- Regeneração, edição e reversão normalizam na entrada. `app/ponto/portas/celula.py:175,707,1346`.
- Os comandos normalizam antes de decidir a projeção ou preparar a trilha. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:64,83,86`, `app/ponto/management/commands/aplicar_col900.py:150,170`.
- A trilha composta da troca também recebe o texto normalizado. `app/ponto/portas/celula.py:907,933`.
- Os demais escritores repassam o motivo à porta responsável. `app/escala/folgas.py:395,401`, `app/escala/services/propositor.py:769`, `app/ponto/services/cadastro_futuro.py:65`, `app/ponto/management/commands/diff_col900.py:76`.

## Mutantes

Os sete blocos foram conferidos individualmente com `git apply --check --recount --unidiff-zero`. As falhas abaixo são os REDs esperados **[nao verificado]**.

### M1 — regeneração sem normalização

Deve falhar `test_MORDE_regeneracao_motivo_em_branco_barra`, pela regeneração indevida do dia. `app/ponto/tests/test_contract_competencia_lavrada.py:192`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -175 +174,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M2 — edição sem normalização

Deve falhar `test_MORDE_edicao_motivo_em_branco_barra`, pelo retorno de edição em lugar de `barrada`. `app/ponto/tests/test_contract_competencia_lavrada.py:201`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -707 +706,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M3 — reversão sem normalização

Deve falhar `test_MORDE_reversao_motivo_em_branco_barra`, pela reposição indevida do DNA anterior. `app/ponto/tests/test_contract_competencia_lavrada.py:216`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1346 +1345,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M4 — corretor retroativo sem normalização

Deve falhar `test_MORDE_comando_retroativo_motivo_em_branco_barra`, pelo anúncio indevido de abertura. A proteção da célula pela porta continua efetiva, mas a projeção mente. Portanto, o mutante tem efeito observável. `app/ponto/tests/test_contract_competencia_lavrada.py:228,246`.

```diff
diff --git a/app/colaboradores/management/commands/corrigir_escala_retroativa.py b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
--- a/app/colaboradores/management/commands/corrigir_escala_retroativa.py
+++ b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
@@ -64 +63,0 @@
-        o['apesar_da_lavra'] = normalizar_motivo_lavra(o.get('apesar_da_lavra'))
```

### M5 — comando de reversão sem normalização

Deve falhar `test_MORDE_comando_reversao_motivo_em_branco_barra_sem_preparar_trilha`, pela chamada indevida a `_preparar_reversao`. A porta ainda barra a escrita, mas a preparação de abertura foi acionada. O mutante tem efeito observável. `app/ponto/tests/test_contract_competencia_lavrada.py:263,278`.

```diff
diff --git a/app/ponto/management/commands/aplicar_col900.py b/app/ponto/management/commands/aplicar_col900.py
--- a/app/ponto/management/commands/aplicar_col900.py
+++ b/app/ponto/management/commands/aplicar_col900.py
@@ -150 +149,0 @@
-            o['apesar_da_lavra'] = normalizar_motivo_lavra(o['apesar_da_lavra'])
```

### M6 — fronteiras estritas

Devem falhar `test_MORDE_regeneracao_barra_primeiro_dia_da_competencia` e `test_MORDE_regeneracao_barra_ultimo_dia_da_competencia`, pela passagem indevida nas duas bordas. `app/ponto/tests/test_contract_competencia_lavrada.py:195,198`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -342 +342 @@
-            if any(a <= d <= z for a, z, _m, _a in _exp):
+            if any(a < d < z for a, z, _m, _a in _exp):
```

### M7 — consulta ao colaborador errado

Deve falhar `test_MORDE_sem_motivo_a_guarda_NAO_cede`, pois o primeiro colaborador da empresa está sem holerite publicado. `app/ponto/tests/test_contract_competencia_lavrada.py:38,313`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -257 +257,2 @@
-        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
+        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id),
+                                          colaborador_id=ec.colaborador.empresa.colaboradores.order_by('pk').first().pk)
```

## Prova executada

- `python3 -m py_compile` — rc 0 nos seis arquivos alterados.
- `git diff --check` — rc 0.
- Aplicabilidade dos sete mutantes — conferida por `git apply --check`.

Suite, RED e morte dos mutantes reservados à certificação pelo Code **[nao verificado]**. [nao verificado]

## 19/12 16:58 · sessao d276535a425a · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO e suite | onde: app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:72

## Entrega

Diff construído na cópia indicada, com sintaxe aprovada por `python3 -m py_compile` nos sete arquivos alterados. Os três mutantes passaram na conferência de aplicabilidade com `git apply --check --recount --unidiff-zero`.

Resultado comportamental e morte dos mutantes [nao verificado].

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Autoridade `vinculos_dos_dias`. `app/ponto/management/commands/reconciliar_fantasmas.py:33` |
| D2 | Nova assinatura, consulta de d0 e consulta em lote após pareamento. Mesmo arquivo, linhas 69, 77 e 99. |
| D3 | `_abre` consulta o vínculo de `t.data_turno`. Ausência de dono permite abertura. Mesmo arquivo, linhas 103–113. |
| D4 | Tupla de ausência de escala e caminho único de formatação. Mesmo arquivo, linhas 79 e 190. |
| D5 | Preservadas as decisões do núcleo, premissa, retratação, recusas, contadores e alarme. Mesmo arquivo, linhas 226–313. |
| D6 | Censo atualizado em `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44` e `app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:36`. |
| D7 | Chamadas adaptadas em `app/ponto/tests/test_completude_marcos_do_dia.py:53` e `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132`, com asserções preservadas. |
| D8 | Quatro casos escritos em `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:72`. |

As células de folga são produzidas pela porta real. Seu DNA possui `marcos=None`, permitindo que a escolha do template errado seja observável. A fixture verifica a geradora e a ausência de marcos congelados (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:45–64`, `app/ponto/management/commands/gerar_celulas.py:73`).

## Testes existentes [nao verificado]

Validade por inspeção:

- `app/ponto/tests/test_reconciliar_fantasmas.py:63` e `:111` continuam verificando preservação do turno aberto e encerramento pelo núcleo.
- `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:69` continua protegendo as decisões nos cenários de intervalo e virada de dia.
- `app/ponto/tests/test_selo_s141_pergunta_ao_nucleo.py:97` preserva a autoridade do núcleo.
- `app/ponto/tests/test_fantasmas_catalogo_premissa.py:57` preserva a premissa viva do catálogo.
- `app/ponto/tests/test_jz1_autoridade_unica.py:145` protege a retratação pela unidade.
- `app/ponto/tests/test_varredura_fantasmas_evento.py:38` protege alarme, código de saída e ausência de escrita.
- `app/chamados/tests/test_e4c_b2_cerca_retratar.py:397` e `:408` protegem as recusas por competência entregue.
- `app/ponto/tests/test_dia_batida_c1.py:113` continua exercitando a saída antecipada por falta de âncora.
- **Arquivo adicional necessário:** `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:116` executa `handle` isolado pela AST. Substituí o dublê da antiga consulta pelo dublê de `_completude`, preservando as asserções.

Execução desses testes [nao verificado]. [nao verificado]

## Mutantes

### M1 — Dono de d0 passa a ser o vínculo de hoje

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -77 +77,2 @@
-    vinculos = vinculos_dos_dias([(colab_id, d0)])
+    hoje = timezone.localdate()
+    vinculos = {(colab_id, d0): vinculos_dos_dias([(colab_id, hoje)])[(colab_id, hoje)]}
```

Devem falhar `test_RED_fim_do_vinculo_encerrado_no_dia_do_fato` e `test_RED_dry_run_exibe_diagnostico_antigo_sem_escrever`. Saída às 16h passa a ficar 360 minutos distante do fim previsto às 22h. (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:72` e `:96`).

### M2 — `_abre` usa o dono de d0 em todo o histórico

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -107 +107 @@
-        ec_t = vinculos.get((colab_id, t.data_turno))
+        ec_t = ec
```

Deve falhar `test_RED_proxima_abertura_le_o_vinculo_do_seu_dia`. A entrada das 13h do novo vínculo passa a parecer volta do intervalo antigo, acrescentando `S22:00` ao diagnóstico (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:78`).

### M3 — Dia sem dono cai no vínculo mais recente

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -80 +80,5 @@
-        return (False, 'sem escala no dia', 0, 0, 'sem diagnostico')
+        from escala.models import EscalaColaborador
+        ec = EscalaColaborador.objects.filter(colaborador_id=colab_id).order_by('-data_inicio', '-pk').first()
+        if ec is None:
+            return (False, 'sem escala no dia', 0, 0, 'sem diagnostico')
+        vinculos[(colab_id, d0)] = ec
```

Deve falhar `test_RED_dia_sem_dono_com_vinculo_ativo_hoje`. O diagnóstico passa a apresentar `E13:00 S22:00` com motivo `ok` (`app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:87`).

A certificação dos REDs, dos mutantes e da suite fica pendente para o Code e o opus verificador [nao verificado]. [nao verificado]

## 19/12 16:51 · sessao 37e4a9314645 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o recorte da gaveta e o rotulo da competencia; medir separadamente o piso compartilhado | onde: app/colaboradores/services/drawer.py:110-124, app/ponto/services/fechamento_lista.py:70-76, app/ponto/services/espelho.py:1300-1302

# (1) Piso visual do espelho e da gaveta

Os caminhos fornecidos estão corretos. A gaveta já consulta o dono de cada dia, mas o piso corta a janela **antes** dessa consulta. A entrega anterior da gaveta está registrada como pousada em `c9cb5068b`. (app/ponto/services/espelho.py:17–51; app/colaboradores/services/drawer.py:110–124; app/docs/RELATO.md:1279)

## a. Trechos

### app/ponto/services/espelho.py:17–51

Função inteira, incluindo os imports locais.

```python
17 def piso_visual(colaborador, hoje):
18     """Piso real do espelho: DIO / inicio-escala(ativa mais recente). -> date
19     FONTE UNICA — antes do F2.3 esse par era computado 2x na view (vis_ini e
20     data_ini), anatomia K1 de divergencia futura.
21
22     A 1a BATIDA NAO ELEVA O PISO (O25, corte Ronald 24/09 14:xx). Ela elevava, e o efeito era que o
23     dia previsto entre o inicio do vinculo e a primeira batida **nao existia** -- nem na tela, nem no
24     calendario do drawer. O chao do espelho e CADASTRO (desde quando esta pessoa devia estar
25     trabalhando aqui?), e batida e FATO: um fato que falta nao pode apagar o dia em que ele faltou,
26     porque e justamente esse dia que alguem precisa decidir.
27
28     MEDIDO em prod 02/10, so leitura, funcoes reais: a 1a batida elevava o piso em **163 de 532**
29     colaboradores, e o calendario do drawer (`colaboradores/services/drawer.py:114`, que usa este
30     piso CRU) perdia **293 dias** na janela de duas competencias -- col921 11 dias, col963 8, col909
31     7, col917 5. O caso que o corte nomeia (col905: escala e admissao 19/08, 1a batida 21/08, abono
32     aprovado no 19/08) **ja aparecia no espelho**, e isso refinou a premissa: a cura CARTAO-CORTADO
33     (`:925`) poe `vis_ini = min(piso, apur_ini)` e o periodo PEDIDO manda, entao o piso so cortava
34     quem o le CRU. A cura aqui e na origem, e serve aos dois leitores.
35
36     O dia previsto nessa faixa aparece com o veredito que tiver -- "Em aberto", abono, falta -- pela
37     mesma porta de sempre (`aplicar_palavra_do_dia`). Nenhum numero de folha muda: o resumo da tela
38     recorta pela competencia desde a O9, e isso foi medido na frota antes de subir.
39
40     Uma query a menos por chamada, de tabela quente (`Batida`), em caminho de tela.
41     """
42     from core.constants import DATA_INICIO_OPERACAO
43     from escala.models import EscalaColaborador
44     piso = DATA_INICIO_OPERACAO
45     esc = EscalaColaborador.objects.filter(
46         colaborador=colaborador, ativa=True).order_by('-data_inicio').first()
47     if esc and esc.data_inicio and esc.data_inicio > piso:
48         piso = esc.data_inicio
49     if piso > hoje:
50         piso = hoje
51     return piso
```

### Chamador 1 — app/ponto/services/espelho.py

```python
1260 def espelho_do_colab(colaborador, hoje: 'datetime.date', apur_ini, apur_fim, *, ano=None,
1261                      modo_gestor=False, agora, periodo_exato=False, lavratura_parcial: bool = False):

1295     if periodo_exato:
1296         from relatorios.cartao_pela_celula import ate_ontem
1297
1298         vis_ini, vis_fim = apur_ini, ate_ontem(apur_fim, hoje=hoje)
1299     else:
1300         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
1301     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
1302     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim)
1303     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
1304     tipo_escala, resultado = _aut.tipo_escala, _aut.resultado

1323     dias = montar_dias(colaborador, esc, resultado, batidas, vis_ini, vis_fim,
1324                        hoje=hoje, apur_ini=apur_ini, apur_fim=min(apur_fim, vis_fim),
1325                        resumo_mes=resumo, modo_gestor=modo_gestor,
1326                        # CARTAO=ESPELHO: o dia leva o feriado consigo, para o desenho nao
1327                        # ter de perguntar a ninguem.
1328                        feriados=feriados, agora=agora)

1365     from relatorios.cartao_pela_celula import folha_manda as _folha_manda
1366
1367     totais_da_folha: dict[str, float | int | str | list[datetime.date] | None] = {}
1368     # Nos cartões, hoje é o dia civil do pedido. Na tela, pode ser um teto visual.
1369     _folha_manda(colaborador, apur_ini, apur_fim, resumo, agora=agora,
1370                  hoje=hoje if periodo_exato or lavratura_parcial else None,
1371                  lavratura_parcial=lavratura_parcial,
1372                  totais_aplicados=totais_da_folha)

1391     return {'esc': esc, 'tipo_escala': tipo_escala, 'batidas': batidas, 'data_ini': vis_ini,
1392             'data_fim': vis_fim, 'resultado': resultado, 'dias': dias, 'resumo': resumo, 'autoridade': _aut,
1393             'totais_da_folha': totais_da_folha,
1394             'carimbo_convencao': carimbo_da_convencao(_aut.regua_por_fatia, apur_ini, apur_fim)}
```

### Chamador 2 — app/colaboradores/services/drawer.py:6–174

Imports e função inteira.

```python
  6 from datetime import timedelta
  7
  8 from django.utils import timezone
  9
 10 from ponto.models import Batida
 11 from escala.models import EscalaColaborador
 12 from chamados.models import DisputaSupervisao
 13 from chamados.catalogo.query import label_motivo
 14 from chamados.catalogo.motor import VIVOS
 15
 16
 17 def contexto_drawer(colab, user):
 18     """Escala, presenca 7d, ultimas batidas, falha em destaque, grade S130."""
 19     from colaboradores.mixins import tem_acao as _ta
 20
 21     _pode_reg = _ta(user, 'regularizar_batida')
 22     # UM relogio por borda (c16): o dia local do drawer (presenca 7d, janela do calendario, piso, `hoje` do template)
 23     # sai do MESMO instante que vai ao calendario -- perto da meia-noite, grade e janela nao caem em dias diferentes.
 24     agora = timezone.now()
 25     _hoje_da_borda = timezone.localtime(agora).date()
 26     corte = agora - timedelta(days=7)
 27
 28     esc = EscalaColaborador.objects.filter(
 29         colaborador=colab, ativa=True
 30     ).select_related('tipo_escala', 'posto').order_by('-data_inicio').first()
 31     escala_label = None
 32     if esc and esc.tipo_escala:
 33         te = esc.tipo_escala
 34         if te.tipo_ciclo == 'personalizado':
 35             escala_label = te.template_nome or te.descricao
 36         else:
 37             escala_label = f"{te.descricao} ({te.hora_inicio:%H:%M}-{te.hora_fim:%H:%M})"
 38     posto_nome = (esc.posto.nome if esc and esc.posto else (colab.posto.nome if colab.posto else None))
 39
 40     bs = list(Batida.objects.filter(
 41         colaborador=colab, timestamp__gte=corte
 42     ).select_related('ordem_substituicao__posto').order_by('-timestamp'))
 43
 44     # F8.5: presenca 7d pela AUTORIDADE de geometria (turnos_do_colab) —
 45     # loop manual perdia par na borda do corte e errava cross-midnight.
 46     # Soma pares E->S DENTRO de cada turno (intervalo segue descontado).
 47     from ponto.turnos import turnos_do_colab as _tdc
 48     _hoje = _hoje_da_borda
 49     total = timedelta()
 50     for _t in _tdc(colab, _hoje - timedelta(days=7), _hoje):
 51         _ab = None
 52         for _b in _t.batidas:
 53             if _b.tipo == 'E':
 54                 _ab = _b.timestamp
 55             elif _b.tipo == 'S' and _ab is not None:
 56                 total += _b.timestamp - _ab
 57                 _ab = None
 58     horas = int(total.total_seconds() // 3600)
 59     mins = int((total.total_seconds() % 3600) // 60)
 60     presenca_7d = f"{horas}h{mins:02d}"
 61
 62     batidas = []
 63     for b in bs[:8]:
 64         posto_b = b.ordem_substituicao.posto.nome if (b.ordem_substituicao_id and b.ordem_substituicao.posto) else (posto_nome or '-')
 65         batidas.append({
 66             'quando': timezone.localtime(b.timestamp).strftime('%d/%m %H:%M'),
 67             'tipo': b.tipo,
 68             'tem_gps': bool(b.latitude and b.longitude),
 69             'tem_selfie': bool(b.foto),
 70             'posto': posto_b,
 71         })
 72
 73     # falha em destaque: motivo da disputa aberta (traduzido), nao a disputa em si
 74     disp = DisputaSupervisao.objects.filter(
 75         colaborador=colab, fechada_em__isnull=True
 76     ).order_by('-aberta_em').first()
 77     falha_texto = None
 78     falha_bg, falha_fg = '#fef2f2', '#b91c1c'
 79     if disp:
 80         # S142: banner reflete perguntas PENDENTES, nao o agregado disp.motivos (que nao poda)
 81         _pend = []
 82         from chamados.models import perguntas_vivas_de as _vivas_de  # HX-LEITORES-OUVEM-A-LEI
 83         for _m in [_p.motivo for _p in _vivas_de(disp)]:
 84             if _m not in _pend:
 85                 _pend.append(_m)
 86         if _pend:
 87             falha_texto = ' · '.join(label_motivo(m) for m in _pend)
 88     # COERENCIA (Ronald 16/08): "Sem disputa em aberto" era verde mesmo com chamados [nao verificado]
 89     # de furo VIVOS na fita — o banner passa a contar o fio inteiro do colab.
 90     # BO-[nome] D: fica em VIVOS de proposito -- so conta modulos de furo, que nao nascem `registrado`
 91     # (MODULOS_AUDITORIA nao os contem, `catalogo/natureza.py`), e o aviso e do fio inteiro do colab, nao da fila.
 92     from chamados.models import ChamadoColaborador as _ChC
 93     chamados_furo_vivos = _ChC.objects.filter(
 94         colaborador=colab, status_local__in=VIVOS,
 95         modulo_origem__in=('batida_ausente', 'furo_grade', 'intervalo_ausente', 'orfao_14h')).count()
 96     if not falha_texto and chamados_furo_vivos:
 97         falha_texto = 'Sem disputa · %d chamado(s) de furo aguardando o colaborador' % chamados_furo_vivos
 98         falha_bg, falha_fg = '#fffbeb', '#b45309'
 99
100     # S130 - matriz escala x batidas (planilha) + link da falha
101     from django.urls import reverse
102     from ponto.janelas import janela_atual as _ja
103     from ponto.services.espelho import piso_visual as _pv
104     from escala.alimentacao import vinculos_dos_dias
105
106     _hoje = _hoje_da_borda
107     _emp_dw = colab.empresa if colab.empresa_id else None
108     _atual_ini, _fim = _ja(_hoje, _emp_dw)
109     _ant_ini, _ant_fim = _ja(_atual_ini - timedelta(days=1), _emp_dw)
110     _ini = _ant_ini
111     _floor = _pv(colab, _hoje)
112     if _ini < _floor:
113         _ini = _floor
114
115     if _ini > _fim:
116         # D4: conserva a condicao original para a janela invertida, que o
117         # contexto_calendario ja interpreta como mes civil.
118         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
119     else:
120         # O dono de cada dia da janela vem da autoridade da escala, em lote.
121         vinculos = vinculos_dos_dias(
122             (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
123         )
124         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
125
126     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
127     escala_sem_previsao = bool(tipos) and not _posicionavel
128     cal = None
129     if _posicionavel:
130         # UNIFICACAO (mandato Ronald 15/08 "mesmo registro em qualquer lugar"): o
131         # drawer consome o MESMO componente do calendario do perfil (grid que quebra
132         # linha, badge, espuria, ausencia, porta de ultimo recurso). Fim da tabela
133         # horizontal propria (30 colunas, rolagem) — mesma janela de sempre.
134         from colaboradores.services.calendario import contexto_calendario
135         cal = contexto_calendario(colab, {'modo': 'custom', 'data_ini': _ini.isoformat(), 'data_fim': _fim.isoformat()},
136                                   agora=agora, com_resolver_f1a=_pode_reg)
137     falha_url = None
138     if disp and disp.chamado_id:
139         try:
140             falha_url = reverse('chamados:detalhe_local', kwargs={'chamado_id': disp.chamado_id})
141         except Exception:
142             falha_url = None
143     from chamados.models import RegularizacaoExterna as _RegExt
144     _tipos_aus = []
145     if _pode_reg:
146         # O137 (03/10): o menu saia do CATALOGO CONGELADO -- tipo cadastrado pela
147         # UI nao aparecia, e cadastro que a tela nao alcanca nao e cadastro
148         # (LEI-AKITA 12). `choices_vigentes` le o cadastro. 'falta' segue fora:
149         # nao e ausencia que se escolha, e o veredito do dia.
150         from ponto.catalogo.ausencias import choices_vigentes as _choices
151         _tipos_aus = [(k, r) for k, r in _choices() if k != 'falta']
152     return {
153         'colab': colab,
154         'categorias': _RegExt.MOTIVO_CATEGORIA_CHOICES,
155         'perfil_pode_regularizar': _pode_reg,
156         'posto_nome': posto_nome,
157         'escala_label': escala_label,
158         'presenca_7d': presenca_7d,
159         'n_batidas_7d': len(bs),
160         'batidas': batidas,
161         'falha_texto': falha_texto,
162         'falha_bg': falha_bg,
163         'falha_fg': falha_fg,
164         'falha_url': falha_url,
165         'chamados_furo_vivos': chamados_furo_vivos,
166         'cal': cal,
167         'pode_veredito': _pode_reg,
168         # [nome]-FERIADO-PELA-TELA: o botao "Tornar dia de trabalho" segue o juiz da acao da view (`editar_escalas`)
169         'pode_editar_dia': _ta(user, 'editar_escalas'),
170         'tipos_ausencia': _tipos_aus,
171         'hoje': _hoje_da_borda,
172         'volta_url': reverse('colaboradores:detalhe', args=[colab.pk]),
173         'escala_sem_previsao': escala_sem_previsao,
174     }
```

### Chamador da gaveta — app/colaboradores/views.py:3105–3114

```python
3105 @login_required
3106 def colab_diagnostico_drawer(request, cid):
3107     """Diagnostico seco para o drawer (casca F2.3/F5)."""
3108     if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
3109         return HttpResponse(status=403)
3110     from colaboradores.mixins import get_colaboradores_visiveis
3111     colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
3112     from colaboradores.services.drawer import contexto_drawer
3113     return render(request, 'colaboradores/partials/_drawer_diagnostico.html',
3114                   contexto_drawer(colab, request.user))
```

### Leitor — app/templates/colaboradores/partials/_drawer_diagnostico.html:32–40

```html
32   {% if escala_sem_previsao %}
33   <div style="font-size:11px;color:#b45309;background:#fffbeb;border:1px solid #fde68a;border-radius:6px;padding:7px 10px;margin:12px 0 4px;">Escala personalizada sem blocos definidos -- sem previsao por dia. Conferir pelas batidas abaixo.</div>
34   {% endif %}
35   {% if cal %}{# UNIFICACAO 16/08: mesmo componente do calendario do perfil #}
36   <div style="font-size:11px;font-weight:700;text-transform:uppercase;color:#475569;margin:12px 0 4px;">Escala x batidas · {{ cal.data_ini|date:"d/m" }}–{{ cal.data_fim|date:"d/m" }}</div>
37   {% include 'colaboradores/partials/_calendario_grade.html' with dias=cal.dias resumo=cal.resumo colaborador=colab layout='fita' %}
38   {% if pode_veredito %}{% include 'ponto/partials/_veredito_lote_barra.html' with colab_pk=colab.pk volta=volta_url %}{% endif %}
39   {% include 'colaboradores/partials/_geo_modal.html' %}
40   {% endif %}
```

## b. Leitores e escritores

### Leitores finais de `piso_visual`, pelo espelho

O piso é uma data produzida em memória. Tem dois chamadores diretos, `espelho_do_colab` e `contexto_drawer`. A cadeia do primeiro alcança os seguintes consumidores. (app/ponto/services/espelho.py:17–51,1300; app/colaboradores/services/drawer.py:111)

| Leitor | Caminho e destino |
|---|---|
| Espelho web | `app/ponto/views.py:158–164,203,212–222` → `app/templates/ponto/espelho.html:40,60–68,149–163` |
| Espelho app | `app/api/views.py:1295–1304,1336–1341,1364–1379,1619–1632` |
| Opções de justificativa | `app/api/views.py:1946–1964,1979–1980`, lista de turnos abertos |
| Ficha e copiloto | `app/colaboradores/services/ficha.py:198–211,235–245,275–277` → `app/api/views_mensageria.py:1149–1150` |
| Extrato parcial | `app/relatorios/views.py:551–569,587,606–622,636–639` → `app/templates/relatorios/extrato_parcial.html:79–80` e CSV |
| Cartão PDF, inclusive rescisão | `app/relatorios/pdf_espelho.py:239–243` passa `periodo_exato=True`, contornando o piso por `app/ponto/services/espelho.py:1295–1300` |

### Comandos e crons do caminho compartilhado

| Comando ou serviço | Leitor ou escritor final |
|---|---|
| `vinculo_do_dia_divergentes` | Compara topo, coluna e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:68–75` |
| `pdf_x_espelho_divergentes` | Compara horas e realizado em aberto. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92–114` |
| `diff_pdf_x_espelho` | Compara resumo. `app/relatorios/management/commands/diff_pdf_x_espelho.py:74–111` |
| `e6_piso_autopsia` | Diagnóstico. `app/ponto/management/commands/e6_piso_autopsia.py:66–67,107–108` |
| `e6_oraculo` | Compara dias, dono da divergência e placar. `app/ponto/management/commands/e6_oraculo.py:162–172,316–379` |
| `lavrar_he_pendente` | Escreve retrato em `MetricaSnapshot`. `app/ponto/services/he_pendente_lavrado.py:85–95,186–258`. Cron `app/config/crons.py:1696–1698` |
| `recusar_ponta_pequena` | Mede pendência e decide recusa. `app/ponto/services/ponta_pequena.py:65–106`. Cron com `--alarme` em `app/config/crons.py:1706–1711` |
| `lavrar_cxr_do_motor` | Escreve `MetricaSnapshot` de cadastro x realidade. `app/ponto/services/cxr_na_lista.py:78–103,125–160`. Cron com `--apply` em `app/config/crons.py:1923–1925` |
| `lavrar_teto_do_dia` | Consulta `InsumosDoDono` e escreve snapshot. `app/ponto/services/teto_na_lista.py:67–86,110–117`. Cron `app/config/crons.py:561–562` |
| `pautas_discordantes` | Usa os insumos do E6. Pode abrir/fechar Pauta pelo caminho de aplicação. `app/ponto/management/commands/pautas_discordantes.py:86,101–119,133–134`; `app/ponto/services/pautas_dos_discordantes.py:168–220` |
| `selo_leitores_no_mesmo_numero` | Chama a medição do portão de exportação. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:107,254–257`. Cron `app/config/crons.py:1933–1935` |

Os comandos de comparação e autópsia constam no catálogo de atos em `app/config/crons.py:1023–1031,1143–1167,1204–1212,1225–1230`.

A lavra CXR e a lavra de teto chegam à lista de cadastro x realidade, inclusive PDF. (app/escala/services/cadastro_realidade.py:433–435,447–466,1110; app/escala/views.py:756–767; app/templates/escala/cadastro_x_realidade.html:31)

### Leitores e escritores da gaveta

- O serviço monta o contexto em memória. A rota `app/colaboradores/urls.py:86` leva à view e ao template citados. Os dias e contadores terminam em `app/templates/colaboradores/partials/_calendario_grade.html:63–69,179–218`. (app/colaboradores/services/drawer.py:126–136,152–174)
- O serviço compartilhado do calendário declara leitura sem escrita. (app/colaboradores/services/calendario.py:11)
- Comando ou cron que invoque diretamente `contexto_drawer` [nao verificado]. A busca estática encontrou a view em `app/colaboradores/views.py:3112–3114`.

## c. Dia ou período da pergunta

**Espelho.** O piso estabelece o começo visual. O parâmetro `hoje` limita a data devolvida, mas o filtro de vínculo ignora esse parâmetro. Há chamador que passa literalmente o fim da janela histórica como `hoje`. (app/ponto/services/espelho.py:45–51; app/ponto/services/he_pendente_lavrado.py:85–86)

A tela tem a proteção `min(piso, apur_ini)`. Assim, a troca de vínculo durante uma competência não elimina dias do período solicitado. (app/ponto/services/espelho.py:1283–1300)

**Gaveta.** A pergunta representa duas competências

[truncado em 20000 de 44127 caracteres]

## 19/12 16:50 · sessao 69f8da58b1d2 · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | proximo: separar o diagnostico de fantasmas do recorte historico de HE | onde: app/ponto/management/commands/reconciliar_fantasmas.py:179 e app/folha/services/ranking_he.py:130

# (9) Reconciliar fantasmas

O caminho correto é `app/ponto/management/commands/reconciliar_fantasmas.py`. O próprio censo ABERTO o identifica nesse endereço (`app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:238`).

## a. Trechos

**Imports e constante — `app/ponto/management/commands/reconciliar_fantasmas.py:28-44`**

```python
28 import datetime
29
30 from django.core.management.base import BaseCommand
31 from django.utils import timezone
32
33 from escala.models import EscalaColaborador
34 from escala.utils import _eh_abertura
35 from chamados.models import (
36     ChamadoColaborador,
37     PerguntaDisputa,
38     resolver_perguntas_por_chamado_resolvido,
39 )
40 from chamados.catalogo.premissa import avaliar as premissa_avaliar, FATO_TURNO_ABERTO
41 from chamados.catalogo.motor import VIVOS
42
43 from chamados.catalogo.premissa import MODULOS_FANTASMAS as MODULOS_ALVO
44 TOL_FIM_MIN = 180  # ultima saida tem que cair a <=3h do fim previsto (pega turno quebrado)
```

**Comando e função inteira — `app/ponto/management/commands/reconciliar_fantasmas.py:134-316`**

```python
134 class Command(BaseCommand):
135     help = (
136         "Varre e reconcilia chamados turno_aberto/entrada_bloqueada fantasmas (turno "
137         "completo, morfologia OK). Dry-run por padrao; --apply escreve (auditado, idempotente)."
138     )
139
140     def add_arguments(self, parser):
141         parser.add_argument('--colab', type=int, default=None)
142         parser.add_argument('--inicio', type=str, default=None, help='data >= AAAA-MM-DD')
143         parser.add_argument('--fim', type=str, default=None, help='data <= AAAA-MM-DD')
144         parser.add_argument('--apply', action='store_true', help='Sem isto = dry-run (nao escreve).')
145         parser.add_argument('--alarme', action='store_true',
146                             help='VIGIA: nao escreve; SystemExit(2) se houver fantasma vivo (esperado 0).')
147
148     def handle(self, *a, **o):
149         aplicar = o['apply'] and not o['alarme']
150         ini = datetime.date.fromisoformat(o['inicio']) if o['inicio'] else None
151         fim = datetime.date.fromisoformat(o['fim']) if o['fim'] else None
152
153         qs = ChamadoColaborador.objects.filter(
154             modulo_origem__in=MODULOS_ALVO,
155             status_local__in=VIVOS,
156         ).select_related('colaborador').order_by('colaborador_id', 'pk')
157         if o['colab']:
158             qs = qs.filter(colaborador_id=o['colab'])
159
160         user = None
161         if aplicar:
162             from core.utils import get_user_sistema
163             user = get_user_sistema()
164
165         fant = legit = skip = recusa_entregue = 0
166         from chamados.juizes import dia_do_fato
167         for c in qs:
168             _dia = dia_do_fato(c, estruturado=True)
169             if _dia is None:
170                 self.stdout.write(
171                     f'SKIP #{c.pk} col{c.colaborador_id} {c.colaborador.nome} sem âncora estruturada. Revisar no admin.'
172                 )
173                 skip += 1
174                 continue
175             if (ini and _dia < ini) or (fim and _dia > fim):
176                 continue
177             datas = [_dia]
178             origem = 'turno'
179             ec = EscalaColaborador.objects.filter(
180                 colaborador_id=c.colaborador_id, ativa=True
181             ).select_related('tipo_escala').first()
182             te = ec.tipo_escala if ec else None
183             tem_int = bool(te and te.hora_inicio_intervalo and te.hora_fim_intervalo)
184
185             # TURNO-ABERTO-UM-EMISSOR item 3 (aval 25/10 00:1x): `_completude` e DIAGNOSTICO -- escreve o `detalhe`
186             # legivel, e nao decide nada. Ate aqui o pareamento proprio dele (com a guarda de morfologia e o vinculo
187             # por `ativa=True`) era um TERCEIRO juiz de "o turno fechou?": dizia `legitimo` onde o nucleo dizia
188             # fechado, e `SKIP sem escala vigente` onde o nucleo nem era perguntado. Quem decide e o nucleo (abaixo)
189             # e a premissa do catalogo.
190             if te:
191                 resultados = [(d, _completude(c.colaborador_id, ec, te, tem_int, d)) for d in datas]
192                 detalhe = '; '.join('%s [%s](%s)' % (d, r[1], r[4]) for d, r in resultados)
193             else:
194                 detalhe = '%s [sem escala ativa: sem diagnostico]' % ', '.join(str(d) for d in datas)
195
196             perg = list(
197                 PerguntaDisputa.objects.filter(
198                     chamado_destino=c,
199                     materializada_em__isnull=True,
200                     disputa__fechada_em__isnull=True,
201                 ).values_list('pk', 'disputa_id')
202             )
203             lig = ' '.join(f'perg#{pk}->disp{dn}' for pk, dn in perg) or 'sem pergunta'
204
205             # BUG-TRES-PAREADORES (05/09, corte Ronald). Ate aqui o fato
206             # `turno_aberto=False` vinha do pareamento que ESTE comando faz por
207             # conta propria (`_completude`), e ele discordava das outras duas
208             # leituras da casa. Medido no acervo do A4:
209             #
210             #   col127 11/08  batidas E 18:55 · S 02:04 · E 03:05
211             #     NUCLEO ABERTO · PAREADOR ABERTO · S141 "[E18:55 S06:55](ok)"
212             #   col904 22/08  batidas E 18:50 · E 06:57 · S 07:00
213             #     NUCLEO ABERTO · PAREADOR ABERTO · S141 "[E18:50 S07:00](ok)"
214             #
215             # O mecanismo esta no laco de `saidas` (:97): ele anda pelos turnos
216             # a partir da abertura e so PARA na proxima abertura reconhecida
217             # pelo MARCO -- turno que abre fora do marco (a E das 06:57) nao
218             # para o laco, e a saida dele e' absorvida como saida do turno de
219             # ontem. Sem teto de dias: o juiz recebe TODAS as batidas do colab, e a
220             # janela atravessa dias (foi de onde saiu o "S06:55" do col127, que
221             # nao existe no dia nem no seguinte).
222             #
223             # Resultado pratico, medido hoje: reabri 49 chamados pelo A4 as
224             # 17:58 e este comando re-fechou tres deles as 18:00 chamando de
225             # fantasma turno que o nucleo diz ABERTO.
226             #
227             # Uma janela com turno aberto preserva o chamado. A completude
228             # fornece o diagnóstico exibido no comando.
229             from chamados.reconciliador import _tem_turno_aberto as _tta_s141
230             _aberto_nucleo = any(_tta_s141(c.colaborador, dia=d) for d in datas)
231             if _aberto_nucleo:
232                 legit += 1
233                 self.stdout.write(
234                     f'legitimo  #{c.pk} col{c.colaborador_id} {c.colaborador.nome} '
235                     f'[{origem}] {detalhe} -> NUCLEO diz turno ABERTO, NAO TOCA'
236                 )
237                 continue
238             _v = premissa_avaliar(c.modulo_origem, c.subcategoria,
239                                   fatos={FATO_TURNO_ABERTO: False})
240             if not _v.escopo or _v.viva:
241                 skip += 1
242                 self.stdout.write(
243                     f'SKIP #{c.pk} col{c.colaborador_id} catalogo: {_v.motivo}')
244                 continue
245
246             fant += 1
247             self.stdout.write(
248                 f'FANTASMA  #{c.pk} col{c.colaborador_id} {c.colaborador.nome} '
249                 f'[{origem}] {detalhe} | {lig}'
250             )
251             if not aplicar:
252                 continue
253
254             # JZ1: retrato pela unidade atomica S128; fallback = destravar
255             # perguntas de chamado JA resolvido (caminho vivo do vao A/B).
256             from chamados.reconciliador import RECUSA_COMPETENCIA_ENTREGUE
257             from chamados import reconciliador as _rec
258             from ponto.supra_juiz import perguntas_que_seguram_csf
259
260             # O MOTIVO E O DE HOJE, nao a etiologia de 2025: o texto vai para a trilha e a ocorrencia do chamado, e o
261             # que encerra e o nucleo dizendo turno FECHADO nas datas (TURNO-ABERTO-UM-EMISSOR item 3).
262             _motivo = (f'Reconciliacao S141 ({origem}): o nucleo diz turno FECHADO em '
263                        f'{", ".join(d.strftime("%d/%m/%Y") for d in datas)} -- {detalhe}. '
264                        f'Chamado de turno aberto sem lastro encerrado pelo sistema.')
265             rec, _por_que = False, None
266             if not perguntas_que_seguram_csf(c):
267                 rec, _por_que = _rec.retratar_com_motivo(c, conteudo=_motivo)
268             # E4C-F1-B2 volta 2 item 3: a recusa da CERCA (competencia ENTREGUE alcancada) nao cai no resolver direto --
269             # ele carimbaria exatamente o que a cerca protegeu. A recusa ja esta na trilha (`registrar_retencao`).
270             if _por_que == RECUSA_COMPETENCIA_ENTREGUE:
271                 recusa_entregue += 1
272                 self.stdout.write(f'  RECUSADO #{c.pk}: a retratacao alcanca competencia ENTREGUE, nada escrito')
273                 continue
274             res = {} if rec else resolver_perguntas_por_chamado_resolvido(c, user)
275             # E4C-F1-B2 volta 3 (verificador pv1, achado 1): o fallback (recusa por 'retencao' ou 'transicao') passa pela
276             # PORTA cercada do resolver -- a recusa dela tambem se conta, e nada foi escrito.
277             if res.get(RECUSA_COMPETENCIA_ENTREGUE):
278                 recusa_entregue += 1
279                 self.stdout.write(f'  RECUSADO #{c.pk}: o resolver gravaria pergunta de competencia ENTREGUE, nada escrito')
280                 continue
281             mudou = bool(rec or res.get('perguntas_resolvidas') or res.get('disputas_fechadas'))
282             if mudou:
283                 if not rec:
284                     from chamados.services import nota as _nota
285                     _nota.anexar_ocorrencia(c, _motivo, tipo='fantasma_reconciliado')
286                 from core.observ import evento_kw  # B7.2b: escritor unico da trilha
287                 evento_kw(
288                     usuario=user,
289                     acao='reconciliar_fantasma',
290                     modelo='ChamadoColaborador',
291                     objeto_id=c.pk,
292                     descricao=_motivo,
293                     valor_depois={
294                         'chamado_pk': c.pk,
295                         'colaborador_id': c.colaborador_id,
296                         'origem': origem,
297                         'datas': [str(d) for d in datas],
298                         'detalhe': detalhe,
299                         'reconciliado': rec,
300                         'perguntas_resolvidas': res.get('perguntas_resolvidas'),
301                         'disputas_fechadas': res.get('disputas_fechadas'),
302                         'perguntas_ligadas': [pk for pk, _ in perg],
303                     },
304                 )
305             self.stdout.write(
306                 f'   APPLIED reconciliar={rec} '
307                 f'perguntas_resolvidas={res.get("perguntas_resolvidas")} '
308                 f'disputas_fechadas={res.get("disputas_fechadas")} mudou={mudou}'
309             )
310
311         modo = 'APPLY' if aplicar else 'DRY-RUN'
312         self.stdout.write(f'[{modo}] fantasmas={fant} legitimos={legit} skip={skip} '
313                           f'recusados_competencia_entregue={recusa_entregue}')
314         if o['alarme'] and fant:
315             self.stderr.write('VIGIA reconciliar_fantasmas: %d fantasma(s) vivo(s) que o evento nao fechou (esperado 0)' % fant)
316             raise SystemExit(2)
```

**Consumidor do vínculo — `app/ponto/management/commands/reconciliar_fantasmas.py:69-131`**

```python
69 def _completude(colab_id, ec, te, tem_int, d0):
70     """Recompute turno-aware via parear_turnos com marcos fixos de d0
71     (L1, ancorado na ENTRADA real) + guarda de morfologia (L2, escala).
72     Janela = da abertura ate a proxima abertura; intervalo-volta e orfas-S do
73     mesmo turno entram (preserva a contagem all-S do desenho inline anterior).
74     Saldo da obra (B3): historico por marcos de cada dia, dono MOTOR-LE-O-TURNO.
75     Retorna (completo, marcos_str, esperado_s, n_saidas, motivo)."""
76     from ponto.turnos import batidas_apuraveis, parear_turnos
77     # CLASSE D (censo-autoridades 27/07): esperado do DIA vem da FONTE UNICA
78     # TipoEscala.marcos_do_dia (override sabado-reduzido etc.), nao do horario
79     # cru — o cru exigia 2 saidas e fim padrao num dia de override sem
80     # intervalo, e o fantasma nunca era reconhecido. `tem_int` do caller vira
81     # fallback ignorado (mantido na assinatura pelos 2 call-sites).
82     # F4-CELULA-3A: DNA congelado da celula; fallback template
83     _hi_d0, _hf_d0, _hii_d0, _hfi_d0 = ec.marcos_do_dia(d0)
84     # F2-OPCAO-A (21/08): a autoridade agora consome o intervalo como batida
85     # INTERNA do turno (marcos de d0) — saida de TURNO esperada
86     # e' sempre 1; contar a S do intervalo como saida era morfologia do
87     # pareamento cego. Falta da volta/saida final segue deixando o turno
88     # ABERTO (0 saidas) = incompleto, nao toca.
89     esp = 1
90     # O247 (L-025): o historico apuravel inteiro, inclusive a proxima abertura,
91     # pareado com os marcos fixos de d0.
92     bats = batidas_apuraveis(colab_id)
93     _mi_d0 = tuple(x for x in (_hii_d0, _hfi_d0) if x) or None
94     _mb_d0 = tuple(x for x in (_hi_d0, _hf_d0) if x) or None
95     turnos = parear_turnos(bats, marcos_intervalo=_mi_d0, marcos_borda=_mb_d0)
96
97     def _abre(t):
98         if t.entrada is None:
99             return False
100         # data do NUCLEO (t.data_turno, ancorada), nao .date() da batida
101         _x, _y, _hii_t, _hfi_t = ec.marcos_do_dia(t.data_turno)
102         if not (_hii_t and _hfi_t):
103             return True
104         return _eh_abertura(ec, timezone.localtime(t.entrada.timestamp), t.data_turno)
105
106     idx0 = next((i for i, t in enumerate(turnos)
107                  if t.data_turno == d0 and _abre(t)), None)
108     if idx0 is None:
109         return (False, 'sem abertura no dia', esp, 0, 'sem abertura')
110     ent = turnos[idx0].entrada
111     saidas = []
112     for j, t in enumerate(turnos[idx0:]):
113         if j > 0 and _abre(t):
114             break  # proxima abertura = novo turno, fecha a janela
115         if t.saida is not None:
116             saidas.append(t.saida)
117     marcos = 'E' + timezone.localtime(ent.timestamp).strftime('%H:%M')
118     for s in saidas:
119         marcos += ' S' + timezone.localtime(s.timestamp).strftime('%H:%M')
120     n = len(saidas)
121     if n < esp:
122         return (False, marcos, esp, n, 'incompleto %d<%d' % (n, esp))
123     if not _hf_d0:
124         return (False, marcos, esp, n, 'sem hora_fim')
125     ult = timezone.localtime(saidas[-1].timestamp).time()
126     dist = _dist_circular_min(ult, _hf_d0)
127     if dist > TOL_FIM_MIN:
128         return (False, marcos, esp, n,
129                 'morfologia: ult saida %s a %dmin do fim %s'
130                 % (ult.strftime('%H:%M'), dist, _hf_d0.strftime('%H:%M')))
131     return (True, marcos, esp, n, 'ok')
```

**Chamador agendado — `app/config/crons.py:427`**

```python
427     C('*/15 * * * *', 'reconciliar_fantasmas', '--alarme', estagio='continuo', depende=()),
```

**Porta que recebe o diagnóstico em `--apply` — `app/chamados/reconciliador.py:647-670`**

```python
647 def _ato_da_retratacao(ch, conteudo, *, celula_csf=None, **corte):
648     """O corpo do ATO de retratar (`retratar_com_motivo`, sob a cerca). -> bool (False = o gate `reconciliar` recusou)"""
649     from chamados.models import resolver_perguntas_por_chamado_resolvido
650     from core.utils import get_user_sistema
651     if celula_csf is not None:
652         fechou = _fechar_pela_lavra_csf(ch, celula_csf, **corte)
653     else:
654         fechou = transicionar_com_pauta(ch, 'resolvido', None, ato=ch.reconciliar, **corte)
655     if not fechou:
656         return False
657     # Fix A 10/07 (colateral latente sat.1): a justificativa automatica vinculada morre JUNTO com o chamado -- parte da
658     # unidade atomica. DST-L2-JZ1 (D1, L-111): o in-line (so o ponteiro, save sem atualizado_em) morreu; o escritor e UM,
659     # `ponto/services/justificativa.py::rejeitar_justificativas_dos_chamados` (ponteiro + chamado_origem). Sem o portao
660     # da retencao: `_retratar` ja perguntou `retencao_da_retratacao` (a MESMA regra) antes de chegar aqui -- reler seria
661     # a 2a consulta da mesma pergunta (c3). A ocorrencia deste ato e a 'retratado' abaixo, nenhuma outra.
662     from ponto.services.justificativa import rejeitar_justificativas_dos_chamados
663     rejeitar_justificativas_dos_chamados([ch], 'premissa do chamado retratada pelo reconciliador.',
664                                          portao_de_retencao=False)
665     resolver_perguntas_por_chamado_resolvido(ch, get_user_sistema(), **corte)
666     from chamados.services import nota as _nota
667     _nota.anexar_ocorrencia(ch, conteudo or (
668             'Premissa re-testada contra o nucleo: turno encerrado. '
669             'Chamado retratado automaticamente pelo reconciliador.'), tipo='retratado')
670     return True
```

## b. Leitores e escritores

`handle` termina sem retorno explícito. O dado afetado pelo vínculo é `detalhe`, composto exclusivamente de `r[1]` e `r[4]` de `_completude` (`app/ponto/management/commands/reconciliar_fantasmas.py:190-194,311-316`).

| Caminho | Destino comprovado |
|---|---|
| Cron | A cada 15 minutos, `--alarme`. `app/config/crons.py:427` |
| Saída do comando | `legitimo`, `FANTASMA`, contadores e alarme. `app/ponto/management/commands/reconciliar_fantasmas.py:233-250,311-316` |
| Log do cron | `reconciliar_fantasmas.log`, pela composição do nome e redirecionamento. `app/config/crons.py:37,2029-2033` |
| Ocorrência no chamado | `_motivo` → `retratar_com_motivo` → `_ato_da_retratacao` → `nota.anexar_ocorrencia` → `FollowupChamado.conteudo`. `app/ponto/management/commands/reconciliar_fantasmas.py:262-267`; `app/chamados/reconciliador.py:599,667-670`; `app/chamados/services/nota.py:88-103` |
| Ocorrência no fallback | `nota.anexar_ocorrencia`, tipo `fantasma_reconciliado`. `app/ponto/management/commands/reconciliar_fantasmas.py:281-285` |
| Auditoria | `descricao=_motivo` e `valor_depois['detalhe']`. `app/ponto/management/commands/reconciliar_fantasmas.py:286-304`; `app/core/observ.py:140-162` |

Leitores finais do texto persistido:

- Auditoria — `app/core/views.py:701,729` → `app/templates/core/log_auditoria.html:73`.
- Fio — `app/templates/chamados/fio_colaborador.html:239,251`; `app/templates/chamados/partials/modal_fio.html:503,515`; `app/templates/chamados/detalhe.html:108`; `app/templates/chamados/detalhe_local.html:115`; `app/templates/chamados/partials/painel_chamado_turno.html:57`.
- Listagens — `app/templates/chamados/partials/_card_atendimento.html:45-55`; `app/templates/chamados/partials/_lista_chamados.html:60`; `app/templates/colaboradores/partials/msgs_lista.html:7-10`.
- Histórico HTML e PDF — `app/templates/relatorios/historico_chamados.html:139-144`; `app/relatorios/pdf_chamados.py:135-149`; inclusive busca textual em `app/relatorios/views.py:814,987`.
- API de chamados filtra notas de sistema pela presença de `justificativa` no conteúdo. O diagnóstico S141 comum fica fora desse recorte (`app/api/views.py:65-68,1095-1107`).

A `worklist` importa `_parse_pendentes` e `MODULOS_ALVO`, com sua própria consulta ao vínculo (`app/ponto/worklist.py:43-63`).

## c. Dia da pergunta

**Dia passado 

[truncado em 20000 de 41919 caracteres]

## 19/12 16:49 · sessao 27531d77b8eb · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e matar M1–M3 | onde: app/colaboradores/views.py:2918

## Decisões

- **D1.** O lote usa a mesma ação e o mesmo `tem_acao` do painel, antes da consulta de colaboradores. `app/colaboradores/views.py:2726`, `2918`, `2943`.
- **D2.** Teste pela rota real com `Client`, cobrindo staff sem ação (403, sem nome) e usuário autorizado (200, com nome). `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:74`.
- **D3.** A lista testa a recusa do staff, `assert_not_called()` e a chamada efetiva de `coletar()` no caso autorizado, com `wraps`. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:47`.
- **D4.** Nenhum ajuste necessário nos testes existentes. Ambos usam superusuário. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:38`, `app/core/tests/test_selo_placar_situacional.py:159`.

`python3 -m py_compile` passou nos dois arquivos alterados. `git diff --check` passou. [nao verificado]

Suite e execução dos REDs pendentes do Code. [nao verificado] [nao verificado]

## Mutantes

Os três patches passaram em `git apply --check --recount --unidiff-zero`.

### M1 — Restaurar a guarda por staff

Deve falhar `test_lote_exige_acao_do_painel_situacional`, nos dois subtestes. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:81`, `87`. [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2918 +2918 @@
-    if not tem_acao(request.user, 'ver_painel_situacional'):
+    if not (request.user.is_superuser or request.user.is_staff):
```

### M2 — Remover a guarda da lista

Deve falhar `test_lista_exige_acao_do_painel_situacional` na exigência de 403 dos usuários sem ação. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:57`. [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3170,2 +3169,0 @@
-    if not tem_acao(request.user, 'ver_painel_situacional'):
-        return HttpResponse(status=403)
```

### M3 — Executar `coletar()` antes da autorização

Deve falhar `test_lista_exige_acao_do_painel_situacional` em `coleta.assert_not_called()`. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:59`. [nao verificado]

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3170,4 +3170,4 @@
+    from chamados.relatorios_disputa import coletar, ORDEM_HUMANA, TECNICAS
+    buckets = coletar()
     if not tem_acao(request.user, 'ver_painel_situacional'):
         return HttpResponse(status=403)
-    from chamados.relatorios_disputa import coletar, ORDEM_HUMANA, TECNICAS
-    buckets = coletar()
```

## Diff entregue

```diff
diff --git a/app/colaboradores/tests/test_pendencias_disputa_exige_acao.py b/app/colaboradores/tests/test_pendencias_disputa_exige_acao.py
index 389f77cee..02722678b 100644
--- a/app/colaboradores/tests/test_pendencias_disputa_exige_acao.py
+++ b/app/colaboradores/tests/test_pendencias_disputa_exige_acao.py
@@ -1,21 +1,36 @@
+from datetime import date, time
+from unittest.mock import patch
+
 from django.contrib.auth.models import Permission, User
 from django.test import Client, TestCase
 from django.urls import reverse
 from freezegun import freeze_time
 
 from chamados.models import DisputaSupervisao
+from chamados.relatorios_disputa import coletar
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import EscalaColaborador, TipoEscala
 
 
 @freeze_time('2026-12-19 15:00:00')
 class PendenciasDisputaExigeAcaoTest(TestCase):
     @classmethod
     def setUpTestData(cls):
-        empresa = Empresa.objects.create(razao_social='Pendencias', cnpj='11222333000181')
+        empresa = Empresa.objects.create(
+            razao_social='Pendencias', cnpj='11222333000181', ativa=True, em_rollout=True)
         praca = Praca.objects.create(nome='Pendencias', cidade='Londrina', estado='PR')
         posto = Posto.objects.create(nome='Pendencias', empresa=empresa, praca=praca, ativo=True)
+        usuario_colab = User.objects.create_user(username='[cpf]')
         cls.colab = Colaborador.objects.create(
-            cpf='[cpf]', nome='Colab em Disputa', empresa=empresa, posto=posto)
+            cpf='[cpf]', nome='Colab em Disputa', empresa=empresa, posto=posto,
+            usuario=usuario_colab, onboarding_completo=True, situacao='ativo')
+        tipo = TipoEscala.objects.create(
+            codigo='PEND_12X36', descricao='Pendencias', tipo_ciclo='12x36',
+            hora_inicio=time(7, 0), hora_fim=time(19, 0), minutos_jornada=720)
+        EscalaColaborador.objects.create(
+            colaborador=cls.colab, posto=posto, tipo_escala=tipo,
+            data_inicio=date(2026, 12, 1), data_ancora_colaborador=date(2026, 12, 1),
+            ativa=True)
         DisputaSupervisao.objects.create(
             colaborador=cls.colab, motivos=['orfao_14h'], contexto={})
 
@@ -24,6 +39,7 @@ class PendenciasDisputaExigeAcaoTest(TestCase):
             cpf='[cpf]', nome='Colab Leitor', empresa=empresa, posto=posto,
             usuario=cls.leitor, perfil='colaborador', onboarding_completo=True)
 
+        cls.staff = User.objects.create_user(username='pendencias_staff', is_staff=True)
         cls.autorizado = User.objects.create_user(username='pendencias_autorizado')
         cls.autorizado.user_permissions.add(Permission.objects.get(
             codename='rbac_ver_painel_situacional', content_type__app_label='colaboradores'))
@@ -31,20 +47,41 @@ class PendenciasDisputaExigeAcaoTest(TestCase):
     def test_lista_exige_acao_do_painel_situacional(self):
         url = reverse('colaboradores:pendencias_disputa')
 
-        with self.subTest('colaborador sem acao'):
-            client = Client()
-            client.force_login(self.leitor)
-            resposta = client.get(url)
-            self.assertNotContains(resposta, self.colab.nome, status_code=403)
-            self.assertEqual(resposta.content, b'')
+        for descricao, usuario in (('colaborador sem acao', self.leitor),
+                                   ('staff sem acao', self.staff)):
+            with self.subTest(descricao):
+                client = Client()
+                client.force_login(usuario)
+                with patch('chamados.relatorios_disputa.coletar', wraps=coletar) as coleta:
+                    resposta = client.get(url)
+                self.assertNotContains(resposta, self.colab.nome, status_code=403)
+                self.assertEqual(resposta.content, b'')
+                coleta.assert_not_called()
 
         with self.subTest('usuario com acao'):
             client = Client()
             client.force_login(self.autorizado)
-            resposta = client.get(url)
+            with patch('chamados.relatorios_disputa.coletar', wraps=coletar) as coleta:
+                resposta = client.get(url)
             self.assertContains(resposta, self.colab.nome, status_code=200)
+            coleta.assert_called_once_with()
 
         with self.subTest('anonimo'):
             self.assertRedirects(
                 Client().get(url), f"{reverse('core:login')}?next={url}",
                 fetch_redirect_response=False)
+
+    def test_lote_exige_acao_do_painel_situacional(self):
+        url = reverse('colaboradores:painel_situacional_linhas')
+
+        with self.subTest('staff sem acao'):
+            client = Client()
+            client.force_login(self.staff)
+            resposta = client.get(url)
+            self.assertNotContains(resposta, self.colab.nome, status_code=403)
+
+        with self.subTest('usuario com acao'):
+            client = Client()
+            client.force_login(self.autorizado)
+            resposta = client.get(url)
+            self.assertContains(resposta, self.colab.nome, status_code=200)
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
index d7575aa29..9a7f4a6ba 100644
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2915,7 +2915,7 @@ def painel_situacional_linhas(request):
     from colaboradores.queries import colaboradores_em_operacao
     from colaboradores.services.situacional import ids_do_recorte, montar_situacional
 
-    if not (request.user.is_superuser or request.user.is_staff):
+    if not tem_acao(request.user, 'ver_painel_situacional'):
         from django.http import HttpResponseForbidden
         return HttpResponseForbidden('Acesso restrito.')
 
```



## 19/12 16:48 · sessao 738c2d9ff465 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: mesma classe nao | proximo: unificar a validacao do motivo de abertura e migrar os leitores booleanos | onde: app/ponto/portas/regen_exportada.py:101

## 1. Comparação dos bloqueios

**mesma classe: nao**

Trechos literais dos laudos fornecidos:

- **x_1, bloqueio 3:** “A marca pode confirmar depois dessa leitura e a escrita prosseguir com o resultado anterior.”
- **x_2, bloqueio 1:** “A porta considera a string verdadeira, esvazia `_exp` e permite reescrever o DNA.”

O primeiro aponta uma corrida entre consulta e escrita. O segundo aponta uma abertura indevida por validação insuficiente do argumento. Ambos alcançam a mesma guarda. `app/ponto/portas/celula.py:248,267,710,726,1344,1354`

| Bloqueio de x_1 | Comparação com x_2 |
|---|---|
| 1 — F12.1 | Origem da evidência de cobrança. Classe distinta. `app/chamados/services/cobranca.py:256` |
| 2 — F12.4 | Ordem das travas e propagação de exceções. Classe distinta. `app/ponto/services/cartorio.py:2438` |
| 3 — K9 | Serialização da guarda. Mesmo sítio, mecanismo de falha distinto. `app/ponto/portas/celula.py:248,267` |
| 4 — FURO4 | Compatibilidade das rubricas do TXT. Classe distinta. `app/folha/export.py:215,280` |
| 5 — F12.5 | Dublês e evidência dos REDs. Classe distinta. `app/ponto/tests/test_cartorio_adiamento.py:28,56` |
| 6 — F12.6 | Prova de pouso e medição. Classe distinta. `app/docs/MAPA.md:215`, `app/docs/CORTES.md:636` |
| 7 — Migrações | Reversibilidade do esquema e alcance do backfill. Classe distinta conforme o laudo. [nao verificado] |

A cópia ainda contém as asserções AST antigas descritas por x_2. A correspondência integral entre esta árvore e as candidatas dos dois laudos permanece [nao verificado]. `app/ponto/tests/test_contract_competencia_lavrada.py:93,123,128-132`

## 2. Censo dos produtores

**Há produtores reais no código de produção.** As três guardas aceitam a veracidade da string, incluindo uma string composta somente de espaços. `app/ponto/portas/celula.py:248,710,1344`

| Chamador | Destino | Espaços chegam à guarda? |
|---|---|---|
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231-234` | `regenerar_celulas_vinculo` | **Sim.** Argumento CLI repassado cru. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:243-245` | Regeneração futura | **Sim.** Via `app/ponto/services/cadastro_futuro.py:65-66`. |
| `app/ponto/services/cadastro_futuro.py:65-66` | `regenerar_celulas_vinculo` | **Sim.** Repassa `**opcoes`. |
| `app/ponto/portas/regen_exportada.py:279-280` | `regenerar_celulas_vinculo` | Não. Validação prévia em `:101-104,214`. |
| `app/escala/folgas.py:399-401` | `editar_dia` | Não. O mesmo texto é passado como `motivo`, que a porta valida em `app/ponto/portas/celula.py:703-704`. |
| `app/escala/folgas.py:395,408-409,414-415,418` | Regeneração por vínculo e futura | Aceita espaços se recebidos pelo serviço. As entradas da tela fornecem motivos fixos em `app/escala/views_plano_folgas.py:166,238`. |
| `app/ponto/portas/celula.py:842-843` | `_trocar_plantao` | Sim, por repasse direto do argumento. |
| `app/ponto/portas/celula.py:901-907` | `editar_dia` | Sim, com motivo ordinário válido. A permuta concreta usa o default vazio em `:1234-1237`. |
| `app/ponto/portas/celula.py:1297-1300` | `regenerar_celulas_vinculo` pela porta de dia | Sim, por repasse direto. |
| `app/ponto/management/commands/diff_col900.py:72-76` | `regenerar_celulas_dia` | Sim, durante ensaio com rollback em `app/ponto/services/diff_frota.py:72-90`. |
| `app/ponto/management/commands/aplicar_col900.py:236-241` | `regenerar_celulas_dia` | Não. O motivo é normalizado em `:148` e exige 20 caracteres em `:207-209`. |
| `app/ponto/management/commands/aplicar_col900.py:188-189` | `reverter_regeneracao_dia` | **Sim.** `--apesar-da-lavra` segue cru. A validação em `:148-156` incide sobre o argumento separado `--motivo`. |

Há ainda o produtor indireto `escala.services.propositor.aplicar`, que repassa `apesar_da_lavra` ao comando de correção retroativa sem normalizar. Os chamadores identificados usam o default vazio. `app/escala/services/propositor.py:730,765-770`, `app/escala/management/commands/propostas_de_escala.py:68`, `app/chamados/services/proposta_no_fio.py:151`, `app/core/views_ia.py:672`

**Dois comandos permitem alcançar uma abertura persistente com espaços**, pela correção retroativa e pela reversão COL900, satisfeitas as demais condições dos respectivos atos. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-162,231-234`, `app/ponto/management/commands/aplicar_col900.py:185-189`

Ocorrência efetiva em produção [nao verificado].

## 3. Origem única da regra

### Lei viva

- **L-001 e L-007** — cura na origem, escritor único e motivo obrigatório na trilha da ação crítica. `app/docs/LEIS.md:59,65`
- **L-052, L-092 e L-113** — proteção da lavra e preservação da trilha nas correções, considerando as alterações posteriores da regra de exportação. `app/docs/LEIS.md:95,127,160`
- **CORTES** — declara K9 como autoridade da competência fechada para a célula e determina que a correção de folga alcance o dia pela mesma porta. `app/docs/CORTES.md:87,716`
- **CLAUDE.md, LEI-AKITA 1, 4 e 7** — a cura deve morar na fonte, reaproveitar a lei existente e exigir motivo na ação crítica. `CLAUDE.md:11-13,18-20,26-28`

### Validação existente

`app/ponto/portas/regen_exportada.py:101-104` já contém:

```python
motivo = (motivo or '').strip()
if len(motivo) < 10:
    raise RegenRecusada(...)
return motivo
```

A origem executável proposta é compartilhar essa validação textual entre as portas e seus leitores. O mínimo de dez caracteres já é exigido pela porta específica de exportada. Sua obrigatoriedade universal está [nao verificado]. `app/ponto/portas/regen_exportada.py:93-104`

### Leitores booleanos anteriores à porta

- `app/colaboradores/management/commands/corrigir_escala_retroativa.py:81` — elimina as competências barradas na projeção.
- `app/colaboradores/management/commands/corrigir_escala_retroativa.py:84-86` — anuncia abertura da guarda.
- `app/ponto/management/commands/aplicar_col900.py:169-172` — decide preparar a trilha de reversão.

Esses leitores precisam consumir a mesma validação usada pelas guardas de regeneração, edição e reversão. `app/ponto/portas/celula.py:248,710,1344`

Execução de testes, banco e ocorrência em produção [nao verificado]. [nao verificado]

## 19/12 16:44 · sessao d6b4739d1b3b · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: fechar a abertura por motivo em branco e completar os contracasos do selo | onde: app/ponto/portas/celula.py:248

## 1. Contrato antigo versus novo

As cinco asserções retiradas em `x_1_diff.patch` tiveram os seguintes destinos.

| Asserção antiga | Destino no contrato novo |
|---|---|
| `assertIn('colaborador_id=ec.colaborador_id', src)` | Veto comportamental ao colaborador com holerite. Linha 164. |
| `assertEqual(len(_competencias_exportadas(...)), 1)` | Permanece nas linhas 73–78, inclusive por herança. |
| `assertIn("apesar_da_lavra=''", ...)` | Chamada sem o argumento seguida de veto. Linhas 160–167. |
| `assertIn('if apesar_da_lavra:', src)` | Veto e abertura exercitados nas linhas 164 e 184. |
| `assertIn('GUARDA DE COMPETENCIA LAVRADA ABERTA POR ATO', src)` | Motivo integral conferido no JSON e na descrição. Linhas 193–194. |

Referências ao arquivo `app/ponto/tests/test_contract_competencia_lavrada.py`.

**FILA 1 — Perda de especificidade.** A chamada usando sempre o primeiro colaborador da empresa passaria pelos novos casos, pois `self.com` é criado primeiro e é o único colaborador regenerado. Também passaria uma descrição contendo o motivo sem identificar expressamente a abertura da guarda. O default literal deixou de ser exigido, embora seu efeito seja exercitado. `app/ponto/tests/test_contract_competencia_lavrada.py:38-43, 126-143, 160-194`

## 2. Fixture e relógio

A criação e a reescrita da célula atravessam a porta real. A fixture exige nascimento de uma célula de trabalho, com marco às 08h, e conserva a foto após alterar o cadastro. `app/ponto/tests/test_contract_competencia_lavrada.py:118-143`

As matrículas explícitas evitam envolver a aquisição de trava e a numeração automática do colaborador. `app/colaboradores/models.py:427-439`

**FILA 2 — Publicação simulada pelo ORM.** A fixture grava diretamente o lote e o holerite. O produtor real grava o PDF e posteriormente carimba o lote como `PUBLICADO`, enquanto a fixture conserva o estado default `PENDENTE`. O dado necessário ao K9 é equivalente, pois ele consulta `lote__publicado_em`. O fluxo completo de publicação permanece [nao verificado]. `app/ponto/tests/test_contract_competencia_lavrada.py:45-64`, `app/holerite/models.py:45-53`, `app/holerite/motor.py:504-507`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/folha/export.py:729-740`

**FILA 3 — Bordas temporais.** O dia exercitado, 10/08, está no interior da competência 21/07–20/08. Trocar a comparação inclusiva `a <= d <= z` por `a < d < z` deixaria este contrato verde e liberaria 21/07 e 20/08 indevidamente. O congelamento às 15h também não exercita a divergência de datas UTC/local próxima da meia-noite. A injeção explícita de `hoje` reduz essa dependência. `app/ponto/tests/test_contract_competencia_lavrada.py:28,35,113-114,162`, `app/ponto/janelas.py:22-33`, `app/ponto/portas/celula.py:336`, `app/config/settings/base.py:94-96`

## 3. Asserções e mutantes

As novas provas mordem pelo comportamento persistido. Conferem retorno, célula completa, eventos, auditoria, DNA anterior e motivo integral. `app/ponto/tests/test_contract_competencia_lavrada.py:154-194`

| Mutante | Falha esperada pelo código | Resultado informado |
|---|---|---|
| M01 | Retorno 1 em vez de 0, linha 164 | Teste sem motivo falhou. | [nao verificado]
| M02 | Retorno 0 em vez de 1, linha 184 | Teste com motivo falhou. | [nao verificado]
| M03 | Motivo `None` em vez do texto integral, linha 193 | Teste com motivo falhou. | [nao verificado]

`app/ponto/portas/celula.py:248-251,449-457`, `app/ponto/tests/test_contract_competencia_lavrada.py:164,184,193`, `x_4_placar.txt:2-4`

**FILA 4 — RED-CERTO incompleto.** O placar confirma a morte dos três mutantes nos métodos esperados. A asserção exata que falhou permanece [nao verificado]. M03 altera simultaneamente o JSON e a descrição, portanto sua morte isolada pela perda do motivo na descrição também permanece [nao verificado]. `x_2_construtor.md` (M03), `x_4_placar.txt:2-4`

## 4. Furos que passam verdes

**BLOQUEIA 1 — Espaços abrem a guarda.** O comando `corrigir_escala_retroativa` aceita `--apesar-da-lavra '   '` e repassa o texto sem normalização. A porta considera a string verdadeira, esvazia `_exp` e permite reescrever o DNA. Com uma célula gerada de competência exportada e um cadastro corrigido, esse caminho altera a célula sem motivo escrito inteligível.

O produtor está identificado no código. Ocorrência efetiva em produção [nao verificado]. O defeito pertence ao escritor preexistente, fora do diff desta fatia. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:42-45,158-162,231-234`, `app/ponto/portas/celula.py:248-251,349-357`, `x_1_diff.patch`

A porta específica de regeneração em exportada já demonstra a validação adequada, fazendo `strip()` e exigindo pelo menos dez caracteres. `app/ponto/portas/regen_exportada.py:93-104`

**FILA 5 — Outras portas e fontes de lavra.** Remover o veto de `editar_dia` ou de `reverter_regeneracao_dia` passaria por este contrato. Ignorar exclusivamente a lavra por TXT durante a regeneração também passaria, pois a fixture usa holerite. Existem selos específicos para exportação e reversão em outros arquivos. `app/ponto/portas/celula.py:710-725,1344-1347`, `app/ponto/tests/test_contract_competencia_lavrada.py:136-194`, `app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68-89`, `app/ponto/tests/test_porta_celula_dia.py:227-241`

**FILA 6 — Evento da abertura permitida.** Suprimir a emissão do evento da folga reescrita deixaria verde a prova com motivo, que verifica apenas célula e auditoria. O efeito financeiro também está fora dessa prova, pois ela chama a porta com `recalculo=False`. `app/ponto/portas/celula.py:382,1548-1554`, `app/ponto/tests/test_contract_competencia_lavrada.py:180-194`

## 5. Selo do relógio e volta

**Correto.** A entrada retirada corresponde ao arquivo congelado. Na cópia, as entradas vizinhas são consecutivas nas linhas 341–342. O detector reconhece `freeze_time`, e o selo exige retirar arquivos curados da lista. `app/core/tests/testes_sem_relogio.txt:341-342`, `app/core/tests/test_selo_teste_sem_relogio.py:28-35,72-74`, `app/ponto/tests/test_contract_competencia_lavrada.py:27-29`

A volta fornecida registra 20.942 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1` [nao verificado]

A autoridade permanece no K9, que compõe K6 e holerite publicado. A mudança do selo reutiliza essa autoridade. `app/core/juizes.py:352-362`, `app/folha/export.py:729-740`, `app/ponto/management/commands/gerar_celulas.py:181-189`

Certificação independente do hash da cópia, PostgreSQL e execução dos mutantes [nao verificado].

## 19/12 16:44 · sessao 5edb4aa7b78d · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: certificar a fatia e enfileirar divergencias de RBAC | onde: app/colaboradores/views.py:3170

## 1. Guarda

A guarda consulta `tem_acao` antes de importar e executar `coletar()`. A recusa devolve 403 vazio. A leitura das permissões é necessária para o próprio julgamento. `app/colaboradores/views.py:3167-3173`, `app/colaboradores/mixins.py:322-331`.

O command conserva acesso ao universo global das disputas abertas. `app/chamados/relatorios_disputa.py:33-62`, `app/chamados/management/commands/relatorio_pendencias_disputa.py:15`.

## 2. Achados

**FILA 1 — Segundo juiz preexistente no lote do painel.**

Contraexemplo: um staff sem `ver_painel_situacional` recebe 403 no painel principal, mas consegue solicitar diretamente `/colaboradores/painel-situacional/linhas/`. O lote publica nome, PK e LED vermelho dos colaboradores em disputa. A divergência já existia antes da cura.

`app/colaboradores/views.py:2726`, `:2918`, `app/colaboradores/services/situacional.py:56-63`, `:117`, `app/templates/colaboradores/partials/_ps_linha.html:1-8`.

**FILA 2 — Semeadura divergente e botão oferecido sem a ação.**

A semente atual concede a ação a Supervisão, DP e TI. A migration 0035 concede a Supervisão e TI, omitindo DP. O signal semeia somente grupos recém-criados. `app/colaboradores/mixins.py:354-388`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:17-38`, `app/colaboradores/signals.py:24-30`.

Contraexemplo: DP migrado pela 0035, sem concessão posterior, possui o botão do painel por ser staff, mas recebe 403 ao abri-lo. O botão já apresentava essa divergência antes da obra. `app/core/views_usuarios.py:54-55`, `:295-299`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2-4`, `:29-41`, `app/colaboradores/views.py:2726-2728`.

Se a aba de pendências receber 403, permanece em “Carregando...” e o toast informa sessão expirada ou página velha, inclusive quando a causa é falta de permissão. `app/templates/colaboradores/partials/painel_situacional.html:322-323`, `app/templates/core/_dialogo.html:56-73`.

Existência de DP nessa condição em produção e perda de acesso legítimo efetivo: [nao verificado].

**FILA 3 — Outros caminhos para dados de disputas.**

Contraexemplo: um staff sem a ação consegue consultar `/chamados/colaborador/<id>/disputas/`, obtendo nome, identificadores e perguntas das disputas abertas. Pelo detalhe de um chamado local vinculado, consegue também consultar a data de abertura da disputa. `app/chamados/views_disputa_admin.py:38-59`, `app/templates/chamados/disputa_admin.html:7-30`, `app/chamados/views.py:38-41`, `:389-400`, `app/templates/chamados/detalhe_local.html:41`, `:276-281`.

São portas preexistentes com autoridades próprias. A exposição da mesma lista global por essas portas e a necessidade de unificar suas permissões com a ação do painel: [nao verificado].

**FILA 4 — Cobertura incompleta da ordem da guarda.**

Contraexemplo: mover `coletar()` para antes da guarda ainda satisfaria todas as asserções do teste novo. Um mutante que concedesse acesso adicional a qualquer staff também passaria pelos três cenários atuais. `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:22-50`.

O teste cobre a recusa HTTP, mas falta provar a ausência de chamada ao coletor e a recusa de staff sem ação. [nao verificado]

## 3. RED e volta

- O teste usa `Client`, a rota real, uma disputa aberta e os três cenários solicitados. A criação da disputa segue o padrão vizinho. `app/colaboradores/urls.py:85`, `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:10-50`, `app/chamados/tests/test_relatorio_pendencias.py:20-23`.
- O controle passou e o RED registrou uma única falha no teste esperado. A remoção da guarda explica a falha esperada de 200 contra 403. A mensagem exata da asserção executada: [nao verificado]. `x_4_placar.txt:1-2`, `app/colaboradores/tests/test_pendencias_disputa_exige_acao.py:34-39`.
- O selo de desempenho autentica superusuário e exige 200 nos dois GETs. Uma recusa 403 não conseguiria mascarar seu custo. `app/core/tests/test_selo_performance.py:290`, `:337`, `:344-353`, `:384-387`.
- A volta fornecida registra 20.945 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

## 4. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Divergência preexistente, FILA 1. `app/colaboradores/views.py:2918` |
| Derivação paralela | A nova guarda delega ao juiz existente. `app/colaboradores/views.py:3170`, `app/colaboradores/mixins.py:322` |
| Selo sem mordida | Mordida na retirada da guarda registrada no RED. Lacunas na FILA 4. `x_4_placar.txt:2` |
| Órfão | Rota, consumidor HTMX e command permanecem ligados. `app/colaboradores/urls.py:85`, `app/templates/colaboradores/partials/painel_situacional.html:323`, `app/chamados/management/commands/relatorio_pendencias_disputa.py:15` |

O delta restringe a leitura da lista sem introduzir escrita de negócio. `x_7_delta.patch:57-69`. Nenhuma regressão bloqueante demonstrada no material fornecido.

## 19/12 16:44 · sessao 76937104207b · - · - · origem=Ronald (tmux)

**Sítio (1) — `piso_visual`**

O caminho permanece correto. A função seleciona o vínculo ativo com início mais recente e devolve uma data entre `DATA_INICIO_OPERACAO` e `hoje` (`app/ponto/services/espelho.py:17-51`).

### Trecho do chamador direto

`app/ponto/services/espelho.py`

```text
1260 def espelho_do_colab(colaborador, hoje: 'datetime.date', apur_ini, apur_fim, *, ano=None,
1261                      modo_gestor=False, agora, periodo_exato=False, lavratura_parcial: bool = False):
1295     if periodo_exato:
1296         from relatorios.cartao_pela_celula import ate_ontem
1297
1298         vis_ini, vis_fim = apur_ini, ate_ontem(apur_fim, hoje=hoje)
1299     else:
1300         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
1301     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
1302     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim)
1303     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
1304     tipo_escala, resultado = _aut.tipo_escala, _aut.resultado
1323     dias = montar_dias(colaborador, esc, resultado, batidas, vis_ini, vis_fim,
1324                        hoje=hoje, apur_ini=apur_ini, apur_fim=min(apur_fim, vis_fim),
1325                        resumo_mes=resumo, modo_gestor=modo_gestor,
1326                        # CARTAO=ESPELHO: o dia leva o feriado consigo, para o desenho nao
1327                        # ter de perguntar a ninguem.
1328                        feriados=feriados, agora=agora)
1365     from relatorios.cartao_pela_celula import folha_manda as _folha_manda
1366
1367     totais_da_folha: dict[str, float | int | str | list[datetime.date] | None] = {}
1368     # Nos cartões, hoje é o dia civil do pedido. Na tela, pode ser um teto visual.
1369     _folha_manda(colaborador, apur_ini, apur_fim, resumo, agora=agora,
1370                  hoje=hoje if periodo_exato or lavratura_parcial else None,
1371                  lavratura_parcial=lavratura_parcial,
1372                  totais_aplicados=totais_da_folha)
1391     return {'esc': esc, 'tipo_escala': tipo_escala, 'batidas': batidas, 'data_ini': vis_ini,
1392             'data_fim': vis_fim, 'resultado': resultado, 'dias': dias, 'resumo': resumo, 'autoridade': _aut,
1393             'totais_da_folha': totais_da_folha,
1394             'carimbo_convencao': carimbo_da_convencao(_aut.regua_por_fatia, apur_ini, apur_fim)}
```

### Dia representado

A pergunta original é onde começa o histórico visual. `hoje` também pode ser o teto de uma janela histórica, como em `he_pendente_lavrado.py:86` e `relatorios/views.py:568`. A competência pedida ganha do piso pela operação `min`, mas mudar o piso modifica a janela usada para alimentar o motor. A escolha do vínculo de cada dia já tem autoridade em `escala/alimentacao.py:240-298,346-370`. A escolha de qual data deve determinar o novo início visual exige critério explícito, pois a função atual calcula um limite de janela (`app/ponto/services/espelho.py:1295-1328,1080-1130,1222-1243`).

### Leitores e escritores

- Tela admin/perfil, `app/ponto/views.py:158-164,203,212-222` → `app/templates/ponto/espelho.html:40,60-68,149-163`.
- App, `app/api/views.py:1295-1304,1336-1341,1364-1379,1619-1652`. A mesma casca alimenta opções de justificativas de turnos abertos em `:1946-1964,1979-1980`.
- Ficha/copiloto, `app/colaboradores/services/ficha.py:198-211,235-245,275-283` → `app/api/views_mensageria.py:1149-1150`. Cabeçalho de ficha tem `com_horas=False` em `ficha.py:267-272`.
- Extrato, `app/relatorios/views.py:551-569,587,606-622,636-639` → coluna de turnos abertos de CSV e `app/templates/relatorios/extrato_parcial.html:79-80`. As horas do extrato são lidas de `DiaPago` em `views.py:551-558`.
- **PDF não passa pelo piso**, inclusive rescisão, pois `app/relatorios/pdf_espelho.py:239-243` usa `periodo_exato=True`.
- Verificadores por comando, `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:68-75`, `pdf_x_espelho_divergentes.py:92-114`, `diff_pdf_x_espelho.py:74-111`, `app/ponto/management/commands/e6_piso_autopsia.py:66-67,107-108` e `e6_oraculo.py:316-379`. Executados por ato conforme `app/config/crons.py:1023-1031,1143-1167,1204-1212,1225-1230`.
- CXR, `app/ponto/services/cxr_na_lista.py:78-103,125-149` mede e grava `MetricaSnapshot`; `:152-160` lê carimbo → `app/escala/services/cadastro_realidade.py:447-466,1110` → tela/PDF `app/escala/views.py:756-767`, `app/templates/escala/cadastro_x_realidade.html:31`. Cron `lavrar_cxr_do_motor --apply`, `app/config/crons.py:1923-1925`.
- `InsumosDoDono.cxr`, `app/ponto/management/commands/e6_oraculo.py:162-172,182-195`, consulta espelho sob demanda. Alimenta `app/ponto/services/teto_na_lista.py:67-86`, lavra `MetricaSnapshot` em `:110-117`, lido em `app/escala/services/cadastro_realidade.py:433-435`. Cron `lavrar_teto_do_dia --apply`, `app/config/crons.py:561-562`.
- Também alimenta `app/ponto/management/commands/pautas_discordantes.py:86,101-119,133-134` → `app/ponto/services/pautas_dos_discordantes.py:168-220`, que abre/fecha pauta de DP com `--apply`. Comando por ato, `app/config/crons.py:1577-1593`.
- Chamadas de dono com `sem_motor=True` consultam lavra e evitam espelho em `app/escala/services/cadastro_realidade.py:240-241,592-593,1338-1339`. A rotina de fase também evita esse ramo porque consulta precisamente os dias de fase já conhecidos (`app/ponto/management/commands/censo_fase_12x36.py:288-290`, `e6_oraculo.py:98-110,189-195`).

**Export e fechamento**.

- O portão `app/folha/porta_export.py:540-564,585-591` lê dias, resumo e resultado, compara PDF/tela e topo/coluna, mede HE. Em `:713-719,784-820` forma e grava o carimbo; `:824-870` recusa TXT divergente, lido por `app/folha/views.py:155-162`. Comando `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:254-257`, cron `app/config/crons.py:1933-1935`.
- `app/ponto/services/he_pendente_lavrado.py:85-95` recorta os dias da competência, `:165-183,186-235` pode provocar revogação de recusa, `:238-258` grava retrato de HE. Comando `app/ponto/management/commands/lavrar_he_pendente.py:29-42`, cron `app/config/crons.py:1696-1698`.
- A revogação chama `recalcular_por_evento` na mesma transação (`app/ponto/portas/he.py:536-550`), que chama o escritor de fechamento (`app/ponto/services/fechamento.py:2238-2247`). O retrato de HE também pode reter o colaborador no TXT (`app/folha/export.py:1109-1151`).
- Ponta pequena por evento lê os minutos em `app/ponto/services/ponta_pequena.py:65-106`, chamada de `app/chamados/reconciliador.py:1677,1718`. Sua recusa grava `DecisaoHE` em `app/ponto/portas/he.py:409-412`. O cron `recusar_ponta_pequena --alarme` apenas vigia (`app/config/crons.py:1706-1711`).
- Os totais da folha seguem a competência pedida independentemente de `vis_ini`, via `app/relatorios/cartao_pela_celula.py:322-325,349-351,368-384,55-70`, com `fechamento_lido` explicitamente `somente_leitura=True` em `app/ponto/services/fechamento.py:2178-2186`. Entretanto, o resultado do motor e dias usados para decisões de HE dependem da janela visual.

### Testes [nao verificado]

- `app/ponto/tests/test_caracterizacao_espelho_unit.py:164` fixa DIO sem vínculo; `:170` fixa início da escala e independência de batida; `:193` fixa clamp em hoje.
- `app/ponto/tests/test_piso_nao_sobe_por_batida.py:71,79,86` fixa independência da primeira batida; `:91` DIO e início da escala; `:104` clamp no caso de início futuro; `:119` exibição dos dias previstos anteriores à primeira batida.
- **Caracterização explícita da seleção atual do ativo**, `app/relatorios/tests/test_cartao_cobre_o_periodo.py:98`, asserção `:118-119` exige 12/09, início do vínculo novo, e `:121-130` garante os dias do antigo no espelho. Os testes `:66,79,88` guardam período exato do PDF.
- `app/ponto/tests/test_caracterizacao_espelho.py:53,75-79` exige início ≤ período pedido/primeira batida e fim hoje.
- `app/api/tests/test_bug139_espelho_app_mesma_fonte.py:68,73-107` exige igualdade app/admin e inclusão do vínculo anterior.
- `app/ponto/tests/test_espelho_piso_adocao.py:36,60-82` controla inconsistências publicadas.
- `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235-246` proíbe AST de `dia_das_batidas` em `piso_visual`.
- Testes com piso simulado, `app/ponto/tests/test_ramo2_heranca_vao.py:611-678,680-727`, guardam igualdade tela/PDF na borda da competência, mas não exercitam a consulta real do ativo.

### Censo e lei

- `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:242-243`: `'ponto/services/espelho.py::piso_visual': 'piso visual do espelho (data_inicio do vinculo ativo) para qualquer periodo pedido'`.
- `app/docs/LEIS.md:87`, L-037, período pedido e célula do dia. `:88`, L-038, PDF lê juiz do espelho.
- `app/docs/CORTES.md:406`, PISO-NAO-SOBE-POR-BATIDA, fixa `max(DIO, inicio da escala vigente)` e independência da primeira batida.
- `app/docs/CORTES.md:490`, JUIZ-VINCULO-DO-DIA-NASCE, declara a pergunta sobre qual vínculo vale em cada dia.

**Conclusão:** separar o piso da fatia declarada sem dinheiro até provar a preservação dos resultados de HE, export e fechamento, pois os respectivos leitores podem chegar a uma revogação que dispara o escritor de `FechamentoMensal` (`app/ponto/portas/he.py:536-550`, `app/ponto/services/fechamento.py:2238-2247`). Mudança efetiva de minutos em frota [nao verificado].

Leitura estática, sem testes executados. Uma janela da juíza em `escala/alimentacao.py:240-380` excedeu inadvertidamente o limite aproximado de 120 linhas. Nenhum arquivo foi alterado.

## 19/12 16:43 · sessao ae91ff6b1ef0 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar RED-CERTO, mutantes e suite inteira | onde: app/ponto/calculador/periodo.py:887

## Entrega

- **D1.** A referência financeira somente ajusta o limite quando existe previsto na régua do dia. Os dois leitores foram corrigidos. `app/ponto/calculador/periodo.py:884` e `app/ponto/calculador/regras.py:905`.
- **D2.** Novo RED com trabalhado 720, referência 480 e os dois previstos exigidos, 0 e 480. Extras esperadas de 0 e 240, respectivamente. `app/ponto/tests/test_intervalo_regressoes_f20.py:34`.
- **D3.** Completada a interface `marcos_do_dia` das fixtures c4, c5 e c7, preservando horários e asserções. `app/ponto/tests/test_feriado_um_juiz.py:1086`, `:1132` e `:1142`. Resultados numéricos dos quatro casos [nao verificado].
- **D4.** `reler` recebe `parciais_com_ponta_por_dia` do colaborador e do dia apurado. `app/ponto/tests/test_intervalo_regressoes_f20.py:222`.
- **D5.** Registradas as quatro entradas e uma saída da composição, com histórico e ordenação alfabética. `app/core/tests/test_medida_turno_do_par.py:31`, `:155`, `:164` e `:177`.

## RED e mutantes

| Ensaio isolado | Resultado | Evidência |
|---|---|---|
| D2 antes da cura | FAIL, 240 ≠ 0 | `test_intervalo_regressoes_f20.py:46` |
| D2 com a cura | OK, ambos os subcasos | `test_intervalo_regressoes_f20.py:34` |
| Mutante de regras | FAIL, 240 ≠ 0 | `regras.py:906` |
| Mutante de releitura | 240 extras, censo 0 | `periodo.py:887` |

Mutantes propostos ao Code:

- **Regras.** Retirar o ramo `if not previsto_min` e restaurar `if base_comercial is not None`. O RED novo cobra zero e recebe 240. `app/ponto/calculador/regras.py:906`.
- **Releitura.** Retirar `regua.previsto_min and` da condição que aplica a referência. O A10 deve voltar a receber 240 extras e censo zero. `app/ponto/calculador/periodo.py:887`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970`.

O A10 integral permanece [nao verificado]. Os ensaios de construção executaram os leitores reais em memória, com dependências de importação do Django substituídas.

## Contraexemplos da D1

Sondas em memória, com previsto e classificação fornecidos aos leitores.

| Caso | Trabalhado | Extra | Censo sem previsto |
|---|---:|---:|---:|
| Vínculo fora da vigência, previsto 0 | 720 | 0 | 1 |
| Folga trabalhada, partição FT | 720 | 0 | 0 |
| Feriado sem previsto, dobra fornecida | 720 | 720 de dobra | 1 |
| Dois períodos, referência somente no segundo, previsto 0 | 720 | 0 | 1 |
| Dois períodos, referência somente no segundo, previsto 480 | 720 | 240 | 0 |

Evidência em `app/ponto/calculador/periodo.py:874`, `:882` e `:896`.

Em `do_dia`, também foram conferidos 720 minutos de folga trabalhada, 720 minutos de dobra em feriado sem previsto e 240 minutos extras com previsto 660 e referência 480. `app/ponto/calculador/regras.py:814`, `:905` e `:928`.

A vigência e a partição obtidas pelo ORM estão [nao verificado].

## Prova da D5

Saída da execução em memória conforme o docstring de `app/core/tests/test_medida_turno_do_par.py:49`.

```text
Ran 43 tests in 56.816s

OK
```

Conferência específica das três catracas:

```text
test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit ... ok
test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit ... ok
test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit ... ok

Ran 3 tests in 10.574s

OK
pareadores = 8
derivacoes_de_dia = 46
composicao = registro: True
```

`py_compile` passou nos cinco arquivos editados, com a gravação de bytecode interceptada. `git diff --check` passou. [nao verificado]

**Certificação pendente.** Suite Django, A10 integral e números dos casos c4/c5/c7 [nao verificado]. A homologação RED-CERTO cabe ao Code e ao opus verificador. [nao verificado]

_5114 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
