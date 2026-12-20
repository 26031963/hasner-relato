# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 13:19** · publicado em **20/12/2026 13:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 13:19 · sessao e121499f5244 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: medir a concordancia dos leitores apos o pouso e o frescor do gravado | onde: app/docs/BACKLOG.md:933

## 1. Quem passou a cobrar a parcial [nao verificado]

| Leitor atual | O que passou a considerar | Consumidor | [nao verificado]
|---|---|---|
| `apurar_colab` | Marcos exigíveis da parcial | `FuroDiario`, ranking e Quem Cobrar |
| `preenchimento_espelho` | Dia parcial no denominador e no furo | Indicadores |
| `preenchimento_marcos` | Marcos exigíveis e faltantes da parcial | Indicadores |
| `classificar_causa` | Previstos e furos da parcial, distinguindo cadastro sem período | Fechamento, lista e Retrato |

Referências respectivas:

- `app/escala/services/furos_diarios.py:33–56,177–185`, `app/relatorios/views.py:1706`.
- `app/inteligencia/calculadores.py:50–78,147–164`, `app/api/views_mensageria.py:613–622`.
- `app/folha/causas.py:51–65,133–150`, `app/ponto/services/fechamento.py:1337–1342`, `app/ponto/services/fechamento_lista.py:135`, `app/folha/retrato_folha.py:1249–1269`.

A autoridade continua sendo `ausencia_parcial_cobra_o_resto`. O cartório grava os carimbos e o leitor da célula os transporta. (`app/chamados/juizes.py:489–500`, `app/ponto/services/cartorio.py:805–813`, `app/escala/services/leitor_celula.py:558–565`)

**A obra de 17/12 alcança especialmente o classificador da causa.** Os leitores de acompanhamento e indicadores já incorporavam a parcial. (`app/docs/RELATO.md:160`, `app/escala/tests/test_cobparc7_furos_le_o_resto.py:4–16`)

Três pontos permanecem com o filtro de trabalho:

- `simular_dia.dia_perfeito` — `app/ponto/services/simular_dia.py:11–23`.
- `veredito_celula`, ramo `trabalhou` — `app/ponto/services/veredito_celula.py:349–401`.
- `_data_furo_da_grade` — `app/chamados/services/disputa_emissao.py:87–94`.

Seu efeito em produção está [nao verificado].

## 2. O antes contra o depois

| Competência | Dias parciais antes | Dias com furo omitido na causa |
|---|---:|---:|
| 10/2026 | 23 | 10 |
| 11/2026 | 23 | 11 |
| 12/2026 | 6 | 2 |
| **Total** | **52** | **23** |

Fonte: anexo x_2, `x1_medicao.txt:17–39`.

A distinção decisiva hoje é que a parcial sem período declarado conta como cadastro. O classificador preserva seu diagnóstico sem contabilizá-la como furo de batida. (`app/folha/causas.py:141–150`, `app/folha/tests/test_causas.py:1171–1180`)

Portanto, exigir simplesmente 23 furos recuperados seria um critério incorreto. A quantidade atual de parciais com período declarado e furo recuperado está [nao verificado].

## 3. O que fecha e o que reabre

**Fecha** quando:

- Os dias parciais elegíveis, com período declarado e marco apagado, aparecem nos leitores correspondentes, respeitadas isenção, régua e ausência de previsão. (`app/escala/services/furos_diarios.py:23–56`, `app/folha/causas.py:47–65,133–150`)
- A divergência restante do gravado é explicada pela defasagem da apuração, com concordância após a regravação. (`app/ponto/portas/celula.py:1877–1905`)
- O `CausaExaustivaTest` passa. (`app/folha/tests/test_retrato_folha_quadros.py:316–379`)

**Reabre** se um furo exigível da ata continuar omitido pelo cálculo atual, se houver acusação indevida em parcial dispensada, ou se persistir divergência no gravado depois de reapurado sobre os mesmos fatos. (`app/escala/tests/test_cobparc7_furos_le_o_resto.py:43–94`, `app/folha/tests/test_causas.py:1077–1124`)

### Quem regrava

- **FuroDiario:** `gravar_furos`, chamado pelo cron `apurar_furos_diarios`, encadeado ao término dos cartórios. Apura a competência corrente até ontem e a anterior quando destrancada. Também é chamado na reconciliação pós-vínculo. Outubro e demais janelas antigas podem exigir reprocessamento específico. (`app/ponto/portas/celula.py:1877–1905`, `app/config/crons.py:1645–1651`, `app/escala/services/furos_diarios.py:59–108`, `app/colaboradores/services/pos_vinculo.py:86–95`)
- **Causa gravada:** `recalcular_fechamento_mes`, no recálculo solicitado pelo usuário ou disparado por evento. (`app/ponto/services/fechamento.py:1337–1342,1432–1434,2207–2284`, `app/ponto/views.py:1252–1278`)
- **Indicadores:** `calcular_metricas`, às 04:07, materializa os snapshots. (`app/config/crons.py:435`, `app/inteligencia/metricas.py:36–60`)

O horário da regravação efetivamente ocorrida em produção está [nao verificado].

## 4. Sonda integral

Salvar como `sonda_cobparc.py` e executar com `bin/sonda_leitura.sh sonda_cobparc.py`. A porta usa a role `leitor`, monta a árvore em leitura e executa o shell Django no schema `juliani`. (`bin/sonda_leitura.sh:4–16,141–142,235–240`)

A pasta `logs/` está ausente da cópia. Exemplo de execução consultado somente no anexo x_2. [nao verificado quanto ao arquivo original]

A sonda usa as empresas 2, 3 e 4 da medida anterior, as janelas reais de competência e os carimbos atuais das atas. Inclui antigos colaboradores com parcial lavrada. Para os indicadores, restringe apenas a alimentação do queryset ao colaborador examinado e executa os calculadores reais. (`app/ponto/janelas.py:66–83`, `app/inteligencia/calculadores.py:40–78,139–164`)

Limita o processamento Python a 510 segundos. O tempo efetivo em produção, incluindo a inicialização do container, está [nao verificado]. Atas antigas sem carimbo de parcial permanecem fora do universo identificável por esta sonda. (`app/escala/services/leitor_celula.py:558–563`)

```python
"""COBPARC-FUROS-LEITOR-PARCIAL — remedição somente leitura.

bin/sonda_leitura.sh sonda_cobparc.py

Fontes:
    chamados/juizes.py:489-500
    escala/services/furos_diarios.py:18-57
    inteligencia/calculadores.py:11-175
    folha/causas.py:40-67,133-199
    ponto/services/lastro.py:120-145
    ponto/services/fechamento.py:1337-1342
    bin/sonda_leitura.sh:235-240
"""

import datetime as dt
import io
import json
import logging
import signal
import sys
import time
import unittest

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from colaboradores.queries import colaboradores_em_operacao
from colaboradores.services.desligamento import esta_desligado
from chamados.juizes import (
    ausencia_parcial_cobra_o_resto,
    dia_sem_trabalho,
)
from core.constants import isento_ponto
from escala.alimentacao import (
    vinculos_de_referencia,
    vinculos_dos_dias,
)
from escala.models import CelulaDia, FuroDiario
from escala.regua_defesa import rotulo_regua_para_espelho
from escala.services.furos_diarios import apurar_colab
from folha.causas import classificar_causa
from folha.export import grade_do_fechamento
from inteligencia.calculadores import (
    preenchimento_espelho,
    preenchimento_marcos,
)
from ponto.janelas import (
    janela_atual,
    janela_anterior,
    janela_fechamento,
)
from ponto.models import FechamentoMensal
from ponto.services.fechamento import competencia_trancada
from ponto.services.lastro import marcos_apagados, marcos_pendentes
from relatorios.furos import furos_por_dia, faltas_na_ata


ANO = 2026
MESES = (10, 11, 12)
EMPRESAS = (2, 3, 4)
PRAZO = 510

HOJE = timezone.localdate()
POUSO = timezone.make_aware(dt.datetime(2026, 12, 17, 9, 8)) [nao verificado]

INICIO = time.monotonic()
SAIDA = sys.stdout

logging.disable(logging.CRITICAL)


class PrazoExcedido(BaseException):
    pass


def alarme(*args):
    raise PrazoExcedido()


def emitir(obj):
    print(json.dumps(obj, ensure_ascii=False, sort_keys=True),
          file=SAIDA, flush=True)


def conferir_leitura():
    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT current_user, current_schema(),
                   current_setting('transaction_read_only')
        """)
        if cursor.fetchone() != ('leitor', 'juliani', 'on'):
            raise RuntimeError('ambiente incorreto')

        cursor.execute("""
            SELECT set_config('statement_timeout', '15000', false),
                   set_config('default_transaction_isolation',
                              'repeatable read', false)
        """)


def comparar(calculo, gravado):
    """Compara presença de furo, sem derivar a regra do sistema."""
    if calculo and gravado:
        return 'ambos'
    if calculo:
        return 'so_calculo'
    if gravado:
        return 'so_gravado'
    return 'nenhum'


def indicador(funcao, colaborador, data):
    """Executa o calculador real, limitando sua alimentação.

    A ausência de resposta de um colaborador elegível é erro:
    os calculadores de produção podem omitir uma grade que falhou.
    """
    if esta_desligado(colaborador):
        return None

    manager = Colaborador.objects
    filtro_original = manager.filter

    def filtro_restrito(*args, **kwargs):
        return filtro_original(*args, **kwargs).filter(
            pk=colaborador.pk
        )

    with patch.object(manager, 'filter', filtro_restrito):
        linhas = funcao(data, data)

    respostas = [
        linha for linha in linhas
        if linha['escopo'] == 'colaborador'
        and linha['escopo_id'] == colaborador.pk
    ]
    if len(respostas) != 1:
        raise RuntimeError('indicador sem resposta')

    return respostas[0]


def selo_causa():
    # Teste real de exaustividade da fonte e do mapa. [nao verificado]
    # SimpleTestCase, sem banco.
    from folha.tests.test_retrato_folha_quadros import (
        CausaExaustivaTest,
    )

    suite = unittest.defaultTestLoader.loadTestsFromTestCase( [nao verificado]
        CausaExaustivaTest
    )
    resultado = unittest.TestResult()
    suite.run(resultado) [nao verificado]

    return {
        'testes': resultado.testsRun, [nao verificado]
        'falhas': len(resultado.failures),
        'erros': len(resultado.errors),
        'pulados': len(resultado.skipped),
    }


def janelas_cron(empresa):
    atual = janela_atual(HOJE, empresa)
    anterior = janela_anterior(HOJE, empresa)
    fim_anterior = anterior[1]

    janelas = [atual]
    if not competencia_trancada(
        empresa.pk, fim_anterior.month, fim_anterior.year
    ):
        janelas.append(anterior)

    return janelas


def descobrir():
    """Universo: par colaborador/data com carimbo de parcial."""
    universo = {mes: defaultdict(list) for mes in MESES}
    empresas = {
        e.pk: e
        for e in Empresa.objects.filter(pk__in=EMPRESAS)
    }

    if set(empresas) != set(EMPRESAS):
        raise RuntimeError('empresa ausente')

    for mes in MESES:
        for empresa in empresas.values():
            ini, fim = janela_fechamento(mes, ANO, empresa)
            ate = min(fim, HOJE - dt.timedelta(days=1))

            if ate < ini:
                continue

            pares = CelulaDia.objects.filter(
                colaborador__empresa_id=empresa.pk,
                data__range=(ini, ate),
                ata__cobertura_parcial=True,
            ).order_by('colaborador_id', 'data').values_list(
                'colaborador_id', 'data'
            )

            for cid, data in pares.iterator(chunk_size=500):
                universo[mes][cid].append(data)

    return universo


def medir_colaborador(cid, mes, datas):
    colab = Colaborador.objects.select_related(
        'empresa', 'posto'
    ).get(pk=cid)

    empresa = colab.empresa
    ini, fim = janela_fechamento(mes, ANO, empresa)
    ate = min(fim, HOJE - dt.timedelta(days=1))

    fechamento = FechamentoMensal.objects.filter(
        colaborador_id=cid, mes=mes, ano=ANO
    ).first()

    # A mesma entrada mensal usada pelo escritor de causa.
    grade = grade_do_fechamento(
        fechamento or SimpleNamespace(
            colaborador=colab, mes=mes, ano=ANO
        )
    )
    dias_grade = {
        dia['data']: dia for dia in grade['dias']
    }

    referencia = vinculos_de_referencia({
        cid: (ini, fim)
    })[cid]
    regua = {
        'classe': getattr(referencia, 'regua_classe', '') or ''
    }

    causa_mes = classificar_causa(grade, regua=regua)
    causa_gravada = (
        fechamento.causa_espelho if fechamento else None
    )

    comparavel = (
        isinstance(causa_gravada, dict)
        and 'dias_furo' in causa_gravada
        and 'dias_previstos' in causa_gravada
    )

    mensal = {
        'id': cid,
        'data': fim.isoformat(),
        'dias_previstos_calculo': causa_mes['dias_previstos'],
        'dias_furo_calculo': causa_mes['dias_furo'],
        'dias_previstos_gravado': (
            causa_gravada['dias_previstos'] if comparavel else None
        ),
        'dias_furo_gravado': (
            causa_gravada['dias_furo'] if comparavel else None
        ),
        'causa_hoje': causa_mes['causa'],
        'causa_mudou': (
            int(causa_gravada.get('causa') != causa_mes['causa'])
            if comparavel else None
        ),
        'gravado_pre_pouso': (
            int(fechamento.derivado_em < POUSO) [nao verificado]
            if fechamento and fechamento.derivado_em else None
        ),
    }

    calculados = {
        data: (prev, fur, orfas)
        for data, prev, fur, orfas in apurar_colab(
            colab, ini, fim, hoje=HOJE
        )
    }

    raio_x = {
        data: len(faltas)
        for data, _, faltas, _ in furos_por_dia(colab, ini, ate)
    }

    celulas = {
        cel.data: cel for cel in CelulaDia.objects.filter(
            colaborador_id=cid, data__in=datas
        )
    }

    gravados = {
        f.data: f for f in FuroDiario.objects.filter(
            colaborador_id=cid, data__in=datas
        )
    }

    donos = vinculos_dos_dias((cid, data) for data in datas)

    janelas = janelas_cron(empresa)
    em_operacao = colaboradores_em_operacao().filter(pk=cid).exists()
    cron_inicio = min(j[0] for j in janelas)
    cron_fim = max(j[1] for j in janelas)

    tem_fd_na_janela = FuroDiario.objects.filter(
        colaborador_id=cid,
        data__range=(cron_inicio, cron_fim),
    ).exists()

    cron_pessoa = empresa.em_rollout and (
        em_operacao or tem_fd_na_janela
    )

    linhas = []

    for data in sorted(datas):
        cel = celulas[data]
        dia = dias_grade[data]
        ata = cel.ata or {}

        if not ausencia_parcial_cobra_o_resto(ata):
            raise RuntimeError('carimbo divergente')

        parcial_grade = ausencia_parcial_cobra_o_resto(dia)

        periodo = ata.get('periodo_parcial')
        if periodo == 'sem_periodo':
            recorte = 'cadastro_sem_periodo'
        elif periodo:
            recorte = 'periodo_declarado'
        else:
            recorte = 'periodo_sem_carimbo'

        # Consulta direta à ata, pela autoridade do lastro.
        faltantes_ata = len(marcos_apagados(
            cel, incluir_sem_par=True,
            apenas_apagados=True,
            somente_lavrado=True,
        ))

        # Leitura histórica realmente usada pelos relatórios.
        faltantes_grade = len(faltas_na_ata(dia))

        prev, fur, orfas = calculados.get(data, (0, 0, 0))
        fd = gravados.get(data)
        fd_fur = fd.marcos_furados if fd else 0

        # Recorte de um dia real para isolar a contribuição
        # da parcial ao classificador. A causa mensal acima
        # foi calculada com a janela completa.
        grade_dia = dict(
            grade,
            dias=[dia],
            marcos=dia.get('marcos') or [],
        )
        causa_dia = classificar_causa(grade_dia, regua=regua)

        espelho = indicador(preenchimento_espelho, colab, data)
        marcos = indicador(preenchimento_marcos, colab, data)

        ec = donos[(cid, data)]
        veto = rotulo_regua_para_espelho(ec) is not None

        cron_janela = any(
            i <= data <= min(f, HOJE - dt.timedelta(days=1))
            for i, f in janelas
        )

        linhas.append({
            'id': cid,
            'data': data.isoformat(),
            'recorte': recorte,

            'parcial_grade': int(parcial_grade),
            'isento': int(isento_ponto(colab)),
            'sem_ancora': int(bool(dia.get('sem_ancora'))),
            'dia_sem_trabalho': int(dia_sem_trabalho(cel)),
            'veto_regua': int(veto),
            'pendentes': len(marcos_pendentes(cel)),
            'ata_sem_lampadas': int(not ata.get('lampadas')),

            'minutos_previstos': dia['minutos_previstos'],
            'minutos_realizados': dia['minutos_realizados'],

            'ata_n_missing': ata.get('n_missing'),
            'ata_faltantes_lavrados': faltantes_ata,
            'grade_faltantes': faltantes_grade,

            'calculo_presente': int(data in calculados),
            'calculo_previstos': prev,
            'calculo_furados': fur,
            'calculo_orfas': orfas,

            'fd_presente': int(fd is not None),
            'fd_previstos': fd.marcos_previstos if fd else None,
            'fd_furados': fd_fur,
            'fd_orfas': fd.orfas if fd else None,

            'fd_pre_pouso': (
                int(fd.avaliada_em < POUSO) if fd else None [nao verificado]
            ),
            'fd_anterior_ata': (
                int(fd.avaliada_em < cel.julgada_em)
                if fd and cel.julgada_em else None
            ),
            'cron_alcanca': int(cron_pessoa and cron_janela),

            'raio_x_furados': raio_x.get(data, 0),

            'indicador_dias_previstos': (
                espelho['denominador'] if espelho else None
            ),
            'indicador_dias_furados': (
                espelho['denominador'] - espelho['numerador']
                if espelho else None
            ),
            'indicador_marcos_previstos': (
                marcos['denominador'] if marcos else None
            ),
            'indicador_marcos_furados': (
                marcos['detalhe']['faltantes'] if marcos else None
            ),

            'causa_dias_previstos': causa_dia['dias_previstos'],
            'causa_dias_furo': causa_dia['dias_furo'],
            'causa': causa_dia['causa'],

            'calculo_x_fd': comparar(fur, fd_fur),
            'calculo_x_ata': comparar(fur, faltantes_ata),
            'causa_x_ata': comparar(
                causa_dia['dias_furo'], faltantes_ata
            ),
            'quantidade_fd_diverge': int(
                fd is not None and fur != fd_fur
            ),

            'previstos_fd_diverge': int(
                fd is not None and prev != fd.marcos_previstos
            ),
        })

    return linhas, mensal


def resumo(linhas):
    return {
        'colaboradores': len({r['id'] for r in linhas}),
        'dias': len(linhas),
        'minutos_previstos': sum(
            r['minutos_previstos'] for r in linhas
        ),
        'minutos_realizados': sum(
            r['minutos_realizados'] for r in linhas
        ),
        'marcos_ata': sum(
            r['ata_faltantes_lavrados'] for r in linhas
        ),
        'marcos_calculo': sum(
            r['calculo_furados'] for r in linhas
        ),
        'marcos_fd': sum(r['fd_furados'] for r in linhas),
        'dias_furo_causa': sum(
            r['causa_dias_furo'] for r in linhas
        ),
        'ids': sorted({r['id'] for r in linhas}),
        'pares': sorted(
            [r['id'], r['data']] for r in linhas
        ),
    }


def publicar_mes(mes, universo, linhas, mensais, erros, visitados,
                 segundos):
    emitir({
        'competencia': f'{mes:02d}/{ANO}',
        'universo_colaboradores': len(universo),
        'universo_dias': sum(len(d) for d in universo.values()),
        'medidos': resumo(linhas),
        'colaboradores_com_erro': len(erros),
        'erros': erros,
        'ids_nao_processados': sorted(set(universo) - visitados),
        'minutos_execucao': round(segundos / 60, 3),
    })

    for recorte in (
        'periodo_declarado',
        'cadastro_sem_periodo',
        'periodo_sem_carimbo',
    ):
        grupo = [r for r in linhas if r['recorte'] == recorte]

        

[truncado em 20000 de 26060 caracteres]

## 20/12 13:16 · sessao 83855d28df1f · - · - · origem=Ronald (tmux)

- Retenção ainda recorta pelas datas cadastrais em `app/folha/export.py:1434–1440`. A borda ainda dispensa `sem_celula` pela igualdade com D em `app/folha/export.py:1472–1482`.
- Prontidão mantém dois portões próprios, snapshot em `app/folha/export.py:1243–1245` e cálculo ao vivo em `app/folha/export.py:1263–1267`. A grade consultada após o portão já usa o leitor único em `app/folha/export.py:329–338`.
- A sonda pode chamar os retentores reais com o cadastro original e, para os dias `DENTRO` recuperados por `_fora`, com uma cópia em memória sem as datas que causam o recorte. Preserva as isenções, o veredito e os destinos de retenção e informativo. `app/folha/export.py:1378–1402,1416–1484`.
- Para dinheiro, chamar `classificar_export` por lote de fechamentos afetados, com os motivos contrafactuais já medidos, e `montar_linhas_export` nos dois cenários. H12 continua anterior ao retentor e pode impedir alterações no TXT. `app/folha/export.py:802–852,879–904,983–988,1096–1102`.
- Prova quantitativa, hashes e duração em produção [nao verificado]. Nenhum arquivo alterado.

## 20/12 13:15 · sessao d168f006acf3 · - · - · origem=Ronald (tmux)

- Entrada de obra em `CLAUDE.md:233–238`. Abaixo de 10 colaboradores, sem dinheiro errado exportado, encaminha-se cadastro ou lista ao DP. A estratificação por causa, com universo completo e controle de falsos positivos/negativos, está em `app/docs/CORTES.md:751`.
- Fatia aberta, com DINHEIRO 1 e lista antes, em `app/docs/BACKLOG.md:1549` e `app/docs/PROMPTS.md:3571,3574`.
- Validação cadastral já admite desligamento futuro legítimo. O agendamento grava a data e preserva o estado até efetivação. A reativação limpa a data. `app/colaboradores/services/desligamento.py:26–39,63–87,190–205,314–326`. A divergência entre leitores exige autoridade comum. `app/docs/LEIS.md:60,124`.
- Travas antigas encerradas. ATELA pousada `app/docs/BACKLOG.md:2290`, PAR encerrada `:2179`, FOLHA-ONLINE encerrada `:2633`.
- A sonda utiliza role `leitor`, GRANT SELECT, rede isolada e `tenant_command shell --schema=juliani`. `bin/sonda_leitura.sh:4–26,137–178,226–240`. Exemplo em `logs/` [nao verificado], diretório ausente na cópia.
- Janela real por empresa em `app/ponto/janelas.py:48–69`.
- Comparação real do TXT e dos retidos em `app/folha/management/commands/simular_folha.py:58–92,94–176`. A sonda deve chamar diretamente as funções da competência indicada e manter as linhas em memória. O modo `recalcular=True` grava, enquanto a consulta gravada e a modalidade `lido` têm autoridades distintas.
- DINHEIRO 1 em `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–30`. O impacto da fatia, o hash exportado e o tempo de execução em produção estão [nao verificado].

## 20/12 13:14 · sessao 1c928277b108 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e suíte [nao verificado] | onde: app/templates/core/dashboard_colaborador_v2.html:65

## r.md — VINCULO-DE-HOJE-FORA-DO-CENSO, pr7

### Alterações

- `app/templates/core/dashboard_colaborador_v2.html:16,65,104,109` — matrícula, empresa e os três cartões condicionados à existência do colaborador.
- `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:244` — asserções de HTTP 200 e ausência dos três links e da matrícula, preservando as asserções anteriores.
- `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:257` — teste novo conferindo os três links com o ID da ficha do usuário e sua ausência para outro usuário sem ficha.
- `app/core/tests/test_smoke_clique_painel_situacional_busca.py:746` — concedida `rbac_ver_inconsistencias` conforme exigida pela aba Disponibilidade (`app/colaboradores/views.py:2994`).

### Conferência sem ficha

- Os demais reverses do dashboard dispensam argumentos. Os filtros `default` e `capfirst` são compatíveis com o contexto fornecido pela view (`app/templates/core/dashboard_colaborador_v2.html:14,31,56,60,78,82,88,100,133,137`).
- A view inicializa os indicadores e as iniciais mesmo sem ficha (`app/core/views.py:231–260`).
- A comparação estática confirmou igualdade byte a byte com a base ao retirar exclusivamente os quatro pares de tags condicionais acrescentados. HTML efetivamente renderizado [nao verificado].

### Mutantes para o RED-CERTO

| Teste | Mutante exato | Falha esperada | [nao verificado]
|---|---|---|
| `test_regularizar_sem_dashboard_de_gestao_e_botao_pela_acao_situacional` | Retirar a guarda de Confirmar Batidas, mantendo seu conteúdo (`dashboard_colaborador_v2.html:65,71`). | `NoReverseMatch` no POST com `follow=True` (`test_painel_situacional_recorte_pr4.py:242`). |
| `test_dashboard_exibe_atalhos_somente_com_ficha_do_usuario` | Apagar o bloco de Benefícios (`dashboard_colaborador_v2.html:104–107`). | `assertContains` falha para o usuário com ficha (`test_painel_situacional_recorte_pr4.py:268`). |
| `test_botao_abre_painel_para_usuario_sem_staff_nem_dashboard_de_gestao` | Retirar `rbac_ver_inconsistencias` da lista (`test_smoke_clique_painel_situacional_busca.py:746`). | `403 != 200` em Disponibilidade (`test_smoke_clique_painel_situacional_busca.py:516`). |

### Verificação

Diff restrito aos três arquivos autorizados. `git diff --check` e análise sintática dos dois arquivos Python passaram.

Execução dos testes Django, mutantes, smoke Chromium e suíte inteira [nao verificado]. Certificação pelo Code e opus [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/core/dashboard_colaborador_v2.html, testemunha=ficha do usuario lida pela view dashboard, RED=app/colaboradores/tests/test_painel_situacional_recorte_pr4.py, quem-mais-le=app/core/views.py::dashboard, juizes novos=0, padrao=escritor unico

## 20/12 13:14 · sessao 6a447564cf66 · - · - · origem=Ronald (tmux)

- **Raio-X já corrigido.** A matriz usa os dias de `dias_que_seguram` para a pintura, e `furos_por_dia` só acrescenta detalhes dos marcos apagados. `app/folha/views.py:632–660,707–712`. O antigo recorte por demissão desapareceu. O rótulo de desligamento ainda consulta diretamente a data, `app/folha/views.py:701`.
- `dias_que_seguram` chama `classificar_export` e obtém as datas pelo retentor real, `motivos_retencao_celula(com_dias=True)`. Portanto, a divergência que restar no retentor chega ao Raio-X. `app/folha/fora_da_folha.py:119–126,150–170`. Para medir os dias pintados, basta comparar as datas publicadas, mantendo a classificação real `fora/furo_espelho`. O detalhe dos marcos consulta a grade. `app/relatorios/furos.py:210–235`.
- **Obra viva em ambos os arquivos:** RC1-6-EXPORT-FILTRO-NO-JUIZ, explicitamente registrada em `app/docs/BACKLOG.md:806`. A PAR deixou de travá-la em 17/12. A view passa os mesmos itens de `classificar_export` a `montar_linhas_export`. `app/folha/views.py:207–213,248–260`. Colisão de hunks atual [nao verificado], pois a cópia carece do repositório Git.
- A RAIOX-DIAS-DERIVA está no ar desde 13/12, merge `00d5b2e31`, com sobras abertas na fila própria. `app/docs/BACKLOG.md:749–750`. A RAZAO-DA-SOBRA pousou em `c45e9d33a`. `app/docs/RELATO.md:4672`.
- Validação ou aviso cadastral não resolve a divergência estrutural perante a autoridade única. `app/docs/LEIS.md:60,124`.

## 20/12 12:55 · sessao f2586d47c027 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED e mutantes, seguido do opus verificador | onde: bin/pista.sh:166

## Entrega c12

| Decisão | Resultado |
|---|---|
| D1 | `roda.out` criado antes do lançamento e da publicação, com stdout e stderr herdados pelo executor. `bin/pista.sh:162-175` |
| D2 | `ValueError` capturado estritamente no `Popen`. A liberação do peso ocorre após a limpeza. `bin/pista_roda.sh:95-104,135-144` |
| D3 | Criado `bin/pista_retorno.sh`, com diretório exclusivo e recusa de colisão por rc 71. A igualdade com o predecessor, descontada a guarda, é testada. `bin/pista_retorno.sh:24-27`, `bin/tests/test_pista_admissao.sh:846` |
| D4 | Retirada a interpretação de calendário da volta. Preservada a conferência de colisão entre as raízes. `bin/pista.sh:295-302` |

## Casos executados

| Caso | Testemunha | Resultado |
|---|---|---|
| 07 | Abertura recusada, ausência de órfão, pedido seguinte concluído e conteúdo de `roda.out` preservado. | OK — `bin/tests/test_pista_admissao.sh:413-425` |
| 16 | Colisão após a volta, recibo e logs intactos, pedido do segundo seguinte concluído. Espera pelo conteúdo `1` do rc. | OK — `bin/tests/test_pista_admissao.sh:827-846` |
| 18 | `LABELS` com NUL, rc 71, peso liberado e cópia limpa. | OK — `bin/tests/test_pista_admissao.sh:67,900-920` |
| 23 | Histórico com `fim` truncado restaurado e colisão posterior recusada. | OK — `bin/tests/test_pista_admissao.sh:1057-1081` |

**Saída da execução local**, rc 0, pelo seletor de casos de `bin/tests/test_pista_admissao.sh:1084-1095`.

```text
bash -n: OK (4 arquivos)
OK caso07
OK caso16
OK caso18
OK caso23
```

## RED e mutantes

Os quatro mutantes foram executados em cópias temporárias isoladas. Cada execução terminou em rc 1, na asserção correspondente.

| Mutante | Alteração exata | Caso e asserção observada |
|---|---|---|
| D1 | Substituir `bin/pista.sh:166-169` pelo `Popen` original da base, linhas 187-189. Restaurar em `bin/pista_roda.sh:119` a abertura posterior, linhas 120-125 da base. | 07 — `roda.out recusado publicou pedido`. O mutante devolveu rc 0 e ID. `bin/tests/test_pista_admissao.sh:416` |
| D2 | Trocar `except (OSError, ValueError) as e:` por `except OSError as e:` em `bin/pista_roda.sh:97`. | 18 — `labels_nul: falha anterior ao run prendeu pedido`. `bin/tests/test_pista_admissao.sh:909` |
| D3 | Trocar a guarda de `bin/pista_retorno.sh:25` por `mkdir -p "$P/runs/$id"`. | 16 — `colisao aceitou id na volta`. O mutante devolveu rc 0 e ID. `bin/tests/test_pista_admissao.sh:745` |
| D4 | Reinserir `segundo_id()` da base, linhas 113-131, antes de `bin/pista.sh:113`, e as conferências temporais da base, linhas 321-326, antes de `bin/pista.sh:301`. | 23 — `fim truncado impediu a volta`. O mutante devolveu rc 71 com `Invalid isoformat string: '2026-12-20 07:'`. `bin/tests/test_pista_admissao.sh:1075` |

## Enumeração do arquivo novo

A busca local por `bin/pista*`, `bin/pista_*`, `pista*.sh` e `pista_*.sh` retornou zero ocorrências. O selo acessa os scripts por nome explícito. `bin/tests/test_pista_admissao.sh:179-180,726-727`.

## LEI-AKITA

- **Origem** — `bin/pista.sh:131`, `bin/pista_retorno.sh:12`.
- **Testemunha** — publicação exclusiva e preservação do recibo. `bin/tests/test_pista_admissao.sh:745-752`.
- **RED** — casos 07, 16, 18 e 23.
- **Quem mais lê** — `bin/suite.sh:670,732`, `bin/pista_certifica.sh:48`.
- **Juízes novos** — 0.
- **Padrão** — n/a, instrumento.

Certificação pelo Code, verificação pelo opus, suite inteira e instalação nas pistas [nao verificado]. [nao verificado]

## 20/12 12:47 · sessao 894c11257642 · PISTA-PESO · leitura · origem=Code

RESUMO: reduzir | proximo: proteger a publicacao do pedido e retirar a inferencia de calendario da volta | onde: bin/pista.sh:113

## 1. Julgamento dos três bloqueios

| Achado | Julgamento pelo PRINCIPIO 7b |
|---|---|
| B1 — falhas anteriores ao lançamento | **Bloqueia parcialmente.** `bin/pista_roda.sh:95-98,119-139` |
| B2 — reutilização de ID na volta | **Bloqueia.** `bin/pista.sh:321-328`, `x_7_servidor_atual.sh:24-33` |
| B3 — recibo com `fim` truncado | **Bloqueia por regressão da c11.** `bin/pista.sh:113-131,321-328` |

O critério aplicado é o PRINCIPIO 7b, que distingue regressão, bug provado na porta de produção e reprodução sem produtor demonstrado. `CLAUDE.md:163-170`. [nao verificado]

### B1 — Falhas anteriores ao lançamento

**B1a. NUL nos labels — fila se considerado isoladamente.**

- O cliente ordinário monta `--only` com a seleção ou os labels da régua. A gramática SSH recusa NUL no comando recebido. `bin/suite.sh:665-668`, `bin/pista.sh:331-333`.
- Existe uma porta de produção que permite omitir `--only`. Nesse caminho, o executor lê `LABELS` da régua do SHA solicitado. `app/docs/RELATO-ARQUIVO.md:60990`, `bin/pista_roda.sh:54-62`.
- A expressão regular admite NUL dentro da string extraída. Se esse conteúdo chegar ao `Popen`, o contraexemplo do laudo procede. A exceção escapa da captura local e a reserva permanece inconclusiva. `bin/pista_roda.sh:61,92-98,147-151`.
- A régua da cópia contém labels ordinários. Um SHA efetivamente solicitado com NUL nessa declaração está [nao verificado]. `bin/regua.sh:23`.

Portanto, existe a porta que poderia transportar a condição, mas o produtor do conteúdo anômalo permanece [nao verificado].

**B1b. Abertura de `roda.out` — bloqueia.**

O produtor é o próprio executor de um `pede` válido. A publicação do diretório e da identidade do dono acontece antes da abertura de `roda.out`. `bin/pista.sh:183-195`, `bin/pista_roda.sh:119-126`.

Se o filesystem recusar a abertura, o executor termina antes da admissão. O pedido publicado fica sem `rc` e sem `inicio`. A FIFO considera esse pedido indefinidamente. `bin/pista.sh:73-74,198-204`, `bin/pista_roda.sh:119-139`.

O predecessor abre `roda.out` antes de publicar `pid`, e a sua fila pula pedidos sem `pid`. A nova disciplina transforma essa falha inicial em impedimento para os pedidos seguintes. `x_8_roda_atual.sh:6-20`.

O gesto de produção é ordinário, `pede` seguido do nascimento do executor. Falha efetiva de abertura por espaço, quota ou erro de filesystem nas pistas [nao verificado].

O bloqueio é a regressão da fila diante de uma falha anterior ao lançamento. O NUL pode ser absorvido pela mesma correção de classificação, sem abrir outra fatia. `CLAUDE.md:163-170`.

### B2 — Reutilização do ID depois da volta

**Procedente, inclusive com relógio normal. Bloqueia.**

A sequência apresentada em x_2 é possível porque:

1. O recibo legado pode ter sido produzido em dezembro de um ano anterior. O predecessor usa mês, dia, hora, minuto, segundo e prefixo do SHA. `x_7_servidor_atual.sh:24-27`.
2. A c11 atribui ao ID o ano inferido pelo `fim`. O recibo do ano anterior passa pela conferência da volta. `bin/pista.sh:127-131,321-328`.
3. No segundo seguinte à volta, outro pedido do mesmo SHA pode coincidir com aquele nome. O `mkdir -p` aceita o diretório existente. `x_7_servidor_atual.sh:24-27`.
4. O executor substitui `pid`, trunca `roda.out` e pode terminar imediatamente ao encontrar o `rc` anterior. `x_8_roda_atual.sh:6-9,24`.
5. O cliente recebe um ID aparentemente válido. Se o recibo e o log anteriores satisfizerem as provas daquele mesmo SHA, existe possibilidade de aceitar um verde antigo. `x_7_servidor_atual.sh:28-33`, `bin/suite.sh:670-678,783-797`.

O produtor é o `pede` normal após a restauração. A coincidência anual específica e a existência desse histórico nas pistas estão [nao verificado].

Há também a variante introduzida pela obra, na qual a geração nova antecipa segundos e devolve esses IDs ao predecessor. `bin/pista.sh:172-181`.

A integridade do resultado da suite justifica o bloqueio independentemente da frequência medida. `CLAUDE.md:163-166`. [nao verificado]

### B3 — `fim` ilegível impede a volta

**Procedente como regressão da c11. Bloqueia.**

A c11 passou a interpretar `fim` com `datetime.fromisoformat()`. Na c10, a volta conferia colisões de diretórios e os restaurava sem essa interpretação. `x_4_so_c11.patch:14-47`, `bin/pista.sh:127,321-328`.

O predecessor escreve `rc` antes de executar a gravação de `fim`. Isso acontece no término normal, na classificação de abandono e no cancelamento. `x_8_roda_atual.sh:8,20`, `x_7_servidor_atual.sh:51`.

Uma precisão importante ao laudo:

- A janela entre as duas gravações é demonstrável pelo código.
- `fim` ausente ou vazio tem tratamento na c11. `bin/pista.sh:108-110`.
- Um `fim` parcialmente escrito e não vazio provoca a falha apontada. A ocorrência efetiva desse truncamento nas pistas está [nao verificado].

A regressão demonstrável é que um histórico anteriormente restaurável passa a impedir todas as voltas por causa da interpretação de um campo secundário. `bin/pista.sh:127,325,361-364`.

## 2. O laço e a classe comum

Os laudos apresentam dois problemas recorrentes.

- **Conclusão de pedido antes do lançamento.** A reserva persiste em caminhos nos quais o executor já perdeu a possibilidade de lançar a suite. `bin/pista_roda.sh:75-98,119-154`.
- **Identidade do pedido durante a volta.** A c11 tenta compensar, pela interpretação do histórico e do relógio, uma publicação que admite reutilização de diretório. `bin/pista.sh:113-131,321-328`, `x_7_servidor_atual.sh:24-27`.

Há uma divergência documental no disparo do laço. O `onde` da primeira linha de x_1 aponta `bin/pista_roda.sh:83`, enquanto x_2 aponta `bin/pista.sh:113`. Assim, pelos dois resumos apresentados, a igualdade literal de arquivo não se confirma. A decisão técnica de redução continua pertinente à leitura solicitada. `x_1_laudo_c10c.md:1`, `x_2_laudo_c11.md:1`, `CLAUDE.md:212-219`.

## 3. Quanto da proteção da volta é exigido

Os avais exigem admissão ponderada, versionamento dos scripts, retenção, painéis e medição. `x_5_avais.txt:1-2`.

O contrato vigente acrescenta a volta operacional com drenagem, restituição do histórico, conferência do par e de um pedido completo. `app/docs/RELATO.md:11323,11473,11493`.

**Preservar os recibos e conseguir voltar é parte da entrega. Inferir o ano dos IDs é uma escolha técnica acrescentada na c11.** `x_4_so_c11.patch:14-47`.

### Redução proposta

Proteger a criação do diretório no servidor que será reinstalado durante a volta. O `mkdir` deve ser exclusivo, e uma colisão deve devolver erro sem ID, antes de lançar o executor. `x_7_servidor_atual.sh:24-27`.

Essa guarda atua no momento em que a colisão realmente acontece. Cobre ID corrente, adiantado, aniversário de ID e retrocesso do relógio, independentemente de `fim`. `bin/pista.sh:113-131`, `x_7_servidor_atual.sh:24-27`.

**Consequência contratual:** o servidor de retorno passa a ser o predecessor com essa única guarda. Seu hash será diferente do predecessor original. Essa escolha técnica precisa ser registrada no contrato antes da construção. O executor anterior continua utilizável. `app/docs/RELATO.md:11323`, `CLAUDE.md:10-11,175-180`.

Restaurar o predecessor byte a byte, conservar todos os recibos consultáveis e garantir exclusividade permanente de ID são condições incompatíveis diante do `mkdir -p` atual. `x_7_servidor_atual.sh:24-33`.

## 4. Quanto afeta

O corte LACO-MEDE-IMPACTO exige medir antes de escolher o destino da obra. Para este instrumento, a unidade pertinente é pedido, volta de teste e tempo de espera. `app/docs/CORTES.md:736`, `app/docs/BACKLOG.md:2919`.

### Medida disponível

| Indicador | Registro |
|---|---|
| Sobrecarga da pista3 | Duas suites, 16 trabalhadores em 10 núcleos, carga 30 e 0% ocioso. `x_5_avais.txt:1` |
| Tempo de estado no incidente | 32 s na pista3 e 13 s na pista2. `x_5_avais.txt:1` |
| Pedidos aguardando resposta da pista3 | 15, entre 30 e 55 minutos. `app/docs/RELATO.md:11452` |
| Pista2 naquele momento | Dois rodando e dois na fila. `app/docs/RELATO.md:11452` |
| Histórico na pista3 | 5.566 entradas, ocupando 1,7 GB. `x_5_avais.txt:2` |

A cópia também contém o registro de duas horas da medida de base, com 24 amostras por pista. `app/docs/RELATO.md:11296`.

| Medida | Pista2 | Pista3 |
|---|---:|---:|
| Mediana de estado | 2,372 s | 0,944 s |
| Máximo de estado | 20,645 s | 20,089 s |
| Mediana da fila | 0 | 11 |
| Máximo da fila | 3 | 18 |

Fonte dos quatro indicadores: `app/docs/RELATO.md:11296`. Os registros sustentam impacto operacional da obra original. A parcela causada especificamente pelos três achados da c11 está [nao verificado].

### Custo do laço

- c3, c4, c5 e c6 tiveram respectivamente 4, 5, 7 e 6 bloqueios registrados. `app/docs/RELATO.md:1628,746,788,886`.
- c10 e c11 tiveram respectivamente 2 e 3 bloqueios declarados. `x_1_laudo_c10c.md:1`, `x_2_laudo_c11.md:1`.
- A volta c7 terminou por infraestrutura, no teto de 300 segundos do selo da B3. `app/docs/RELATO.md:926`.

O total de voltas efetivamente executadas pela obra e seus minutos consumidos estão [nao verificado]. A numeração c11, por si, não permite essa contagem.

### Leitura exata que falta

| Medida | Fonte existente a consultar |
|---|---|
| Número de pedidos aceitos | Contar os registros de aceite por host e ID emitidos em `bin/suite.sh:678`. |
| Pedidos concluídos e duração | Recibos por ID com `inicio`, `fim` e `rc`, emitidos em `bin/pista_roda.sh:117,142-146`. |
| Voltas executadas | Colheitas de `volta_*` no RELATO, distinguindo execução, recusa e infraestrutura. Exemplos em `app/docs/RELATO.md:926,1628`. |
| Frequência de colisão na volta | Inventário de IDs históricos e registros dos pedidos aceitos depois de cada restauração. `x_7_servidor_atual.sh:24-33`. |
| Benefício final da obra | Repetir a medida existente por duas horas, com suites por hora, duração média, estado e carga por pista. `x_5_avais.txt:1`, `app/docs/RELATO.md:11455`. |

Esses dados adicionais estão [nao verificado].

A aplicação do limite de dez colaboradores exigiria uma medida de negócio que este instrumento não produz. O corte específico do Ronald já estabelece sua medida operacional. `app/docs/CORTES.md:736`, `x_5_avais.txt:1`.

## 5. Menor conjunto de mudanças

**DECIDIDO PELA LEI PRINCIPIO 7b, MENOS-E-MAIS e LEI-AKITA 1 e 9 — REDUZIR | contestável.** `CLAUDE.md:10-11,30-32,163-180`.

### Mudanças que entram no pouso A [nao verificado]

| Mudança | RED | Mutante que deve morrer |
|---|---|---|
| Criar `roda.out` no diretório temporário antes da publicação e entregar seu descritor ao executor no `Popen`. Retirar a abertura posterior. `bin/pista.sh:183-195`, `bin/pista_roda.sh:119-126`. | Caso07 com abertura recusada. `pede` sai sem ID, nenhum pedido órfão aparece e o pedido seguinte entra. `bin/tests/test_pista_admissao.sh:377-401`. | Restaurar a abertura somente depois da publicação. |
| Classificar argumento local inválido na captura estreita do `Popen`, antes de haver lançamento. `bin/pista_roda.sh:95-98`. | Caso18 com `LABELS` contendo NUL. Exigir 71, peso liberado e ausência de container, com limpeza concluída. `bin/tests/test_pista_admissao.sh:821-859`. | Restaurar a captura exclusiva de `OSError`. |
| Proteger a publicação do predecessor reinstalável por criação exclusiva do diretório. `x_7_servidor_atual.sh:24-27`. | Caso16 com pedido colidente após a restauração. Exigir erro sem ID, nenhum executor novo e recibo anterior intacto. `bin/tests/test_pista_admissao.sh:768-791`. | Restaurar `mkdir -p` ou ignorar a falha do `mkdir`. |
| Retirar `segundo_id()` e as verificações temporais do `--volta`. Conservar a conferência de colisões entre as raízes. `bin/pista.sh:113-131,315-328`. | Caso23 com recibo legado de `fim` truncado. A volta restaura o histórico, e a publicação protegida recusa a colisão posterior. `bin/tests/test_pista_admissao.sh:996-1026`. | Reintroduzir a dependência da interpretação de `fim` para permitir a volta. |

Todos esses REDs e mutantes são propostas para a próxima construção. Execução [nao verificado].

A primeira mudança elimina uma etapa falível entre publicação e admissão. Ela também permite conservar a captura de `roda.out` sem prometer gravação de recibo quando o próprio armazenamento estiver indisponível. `bin/pista.sh:183-195`, `bin/pista_roda.sh:119-126`.

A captura do `wait` e do `inspect` continua fora do tratamento de falhas anteriores ao lançamento. `bin/pista_roda.sh:95-104`.

### Destino do restante

| Destino | Conteúdo |
|---|---|
| Pouso A | Admissão ponderada, FIFO, identidade do dono, reserva diante de Docker inconclusivo, histórico e troca drenada. `bin/pista.sh:57-82,134-204,296-328`, `bin/pista_roda.sh:99-154`. |
| Pouso B | Estimativa ponderada e compatibilidade dos consumidores. `bin/suite.sh:501-547,725-748`. |
| Painéis | NOC e vercodex, consultas paralelas, prazo próprio e indicação de ausência de resposta. `x_5_avais.txt:1`, `app/docs/BACKLOG.md:2919`. |
| Pouso próprio do cancela | Classificação causal, término confirmado, limpeza do banco e auditoria. `app/docs/RELATO-ARQUIVO.md:45752`. |
| BACKLOG | Recuperação automática de Docker inconclusivo, limpeza abandonada, custo residual das consultas e demais itens F1–F8 da c10. `app/docs/BACKLOG.md:2919`, `bin/pista_roda.sh:100-118,142-154`, `bin/pista.sh:257-272`. |
| Selo tocado nesta volta | Corrigir também F9, aguardando o conteúdo de `rc` do predecessor antes de chamar `espera`. `bin/tests/test_pista_admissao.sh:789-790`, `x_8_roda_atual.sh:8`. |

## 6. O que se perde do já verificado

- Sai a propriedade de aguardar o relógio ultrapassar todos os IDs anteriores à volta. As asserções correspondentes dos casos16 e 23 precisam ser substituídas pela prova de recusa na publicação. `bin/tests/test_pista_admissao.sh:772-791,996-1026`.
- Sai a igualdade byte a byte entre o servidor reinstalado e o predecessor original. A conferência passa a usar o hash da versão de retorno com a guarda. `bin/tests/test_pista_admissao.sh:780-781`.
- Permanecem pertinentes as provas de admissão, exclusão, FIFO, reserva inconclusiva, log direto, retenção, consulta histórica e barreira de instalação. `bin/tests/test_pista_admissao.sh:290-554,807-986`.
- Permanecem pertinentes os dois REDs de decodificação corrigidos na c11. `bin/tests/test_pista_admissao.sh:845-859`.

A execução independente dos selos, o placar completo dos mutantes da c11 e a validade deles após a redução estão [nao verificado].

**LEI-AKITA** — origem=bin/pista.sh:113, bin/pista_roda.sh:119 e x_7_servidor_atual.sh:24, testemunha=publicação exclusiva e recibo preservado, RED=bin/tests/test_pista_admissao.sh:700,821,996, quem-mais-le=bin/suite.sh:665 e bin/pista_certifica.sh:48, juízes novos=0, padrão=n/a (instrumento).

O próximo passo é a sessão conferir e aplicar a redução do contrato, reancorar os REDs e abrir o construtor pelo rito existente. `CLAUDE.md:212-225`, `app/docs/PISTA.md:174-179`.

Nenhum arquivo foi criado, editado ou apagado por esta leitura.

## 20/12 12:46 · sessao fd7138546add · ROTULO-APLICADA-SEM-BATIDA · sonda · origem=Code

RESUMO: reduzir | proximo: incorporar o recorte residual à O38 | onde: app/chamados/services/desenlace.py:81

## 1. Validade e cobertura da sonda

**A sonda mede parcialmente o impacto solicitado pelo laço.** Os critérios de resolução, resposta e prova de batida têm fundamento nos juízes existentes. A incidência do defeito no HTML efetivamente apresentado permanece [nao verificado]. (`app/chamados/services/explicador.py:96-183`, `app/chamados/services/fio.py:558-573`)

Segundo o dado raspado:

| Universo | Quantidade |
|---|---:|
| Disputas abertas em chamado vivo | 386 |
| Disputas lidas | 329 |
| Cobertura | 85,23% |
| Disputas restantes | 57 |
| Perguntas contabilizadas | 18.087 |
| Perguntas em disputa que pode fechar | 4 |
| Pessoas dessas quatro perguntas | 3 |

O código de `sonda.py` não foi localizado na cópia. A seleção exata do universo, a deduplicação e a execução dos predicados estão [nao verificado]. Os totais acima são os fornecidos no dado raspado.

### Conferência dos critérios

| Critério | Conferência no código |
|---|---|
| Disputa aberta | `app/chamados/models.py:2079` |
| Chamado vivo | Estados `aberto`, `em_analise` e `registrado`. `app/chamados/catalogo/motor.py:24` |
| Possibilidade de fechar | C7 exige ausência de resposta sem veredito e de pergunta viva. `app/chamados/models.py:2137-2146` |
| Pergunta respondida | Instante e texto pela leitura composta. `app/chamados/juizes.py:1745-1754`, `app/chamados/models.py:5150-5165` |
| Prova de batida | Ramos `slot_vinculada`, `lampada_espelho` e `slot`, com testemunhas identificáveis. `app/chamados/juizes.py:817,838,886` |
| Competência | Deve seguir a janela da empresa e o dia do turno. A implementação dessa classificação na sonda está [nao verificado]. `app/ponto/janelas.py:66-74`, `app/chamados/juizes.py:346-350` |

O juiz também admite resolução por identidade, escolha, retratação, destino encerrado e completude do turno. Portanto, veredito positivo de materialização, sozinho, é insuficiente para afirmar a gravação da batida correspondente à resposta. (`app/chamados/juizes.py:747,785-801,867,890`)

Há ainda dois limites relevantes:

- O fio pode eleger disputas pelo chamado-destino e apresentar perguntas vivas de disputas fechadas. A população da sonda tem cobertura mais estreita. (`app/chamados/services/fio.py:330-347,558-573`)
- Os registros `tipo_marco_divergente` decorrem da divergência entre o marco cobrado e a ata. O código registra a ocorrência e retorna o tipo prevalecente. `ERROS {}` pode coexistir com essas mensagens. Elas não permitem contar batidas erradas, pessoas afetadas ou exportações incorretas. (`app/chamados/services/materializacao.py:583-590`, `app/core/observ.py:73-82`)

## 2. Impacto por bloqueio

Todas as competências abaixo são de 2026. As contagens são de perguntas, conforme o dado raspado. Pessoas distintas por competência estão [nao verificado].

### B1 — Pergunta encerrada com indicação de espera

| C7 | Perguntas | Pessoas | Competências |
|---|---:|---:|---|
| Não fecha | 433 | 48 | 06=1, 07=3, 08=420, 12=9 |
| Pode fechar | 4 | 3 | 12=4 |

Total de 437 perguntas, entre 48 e 51 pessoas distintas, considerando a possível interseção dos dois grupos.

**O caminho é confirmado estaticamente.** C6 pode considerar morta uma pergunta sem carimbo por causa da tranca, enquanto `estado` ainda retorna `PENDENTE`. O explicador apresenta `sem_resposta` e a área de ação apresenta a espera. (`app/chamados/juizes.py:1603-1606`, `app/chamados/models.py:3718-3722`, `app/chamados/services/explicador.py:101-104`, `app/templates/chamados/partials/modal_fio.html:356-358`)

A verificação de C20 em cada caso, a variante respondida, os formulários efetivamente oferecidos e a incidência no HTML integral estão [nao verificado]. A guarda de validação tem condições adicionais. (`app/chamados/services/fio.py:380-386`)

### B2 — Encaminhamento à Pauta do DP

Perguntas, pessoas e competências [nao verificado].

O defeito do publicador permanece demonstrável. `medir` preenche `decidir_pelo_dp`, mas `acoes` não inclui essa lista. O disparo retorna quando `acoes=0`. Uma Pauta anterior viva ou a ausência de assinante também podem impedir a publicação correspondente. (`app/chamados/services/competencia_trancada.py:117-139,184,241-261,305-312`)

A promessa adicional da volta 3 está ausente do explicador da main. (`app/chamados/services/explicador.py:101-110`)

### B3 — Regressão de consultas

Perguntas afetadas, pessoas, competências e acréscimo de SQL [nao verificado].

As 437 perguntas de B1 são candidatas à leitura adicional, caso satisfaçam C20. O custo efetivo depende da carga e do memo. A ausência de toque administrativo pode repetir consultas porque o memo conserva apenas resultados positivos. (`app/chamados/juizes.py:968-981,1382-1418,1450-1507`)

Os 421 segundos da sonda não fornecem comparação de desempenho entre a main e a volta 3. [nao verificado]

### B4 — Resolução sem resposta contabilizada como resposta

Todas as linhas seguintes pertencem a disputas que **não podem fechar**, segundo o dado raspado.

| Via | Perguntas | Pessoas | Competências |
|---|---:|---:|---|
| adesao | 56 | 6 | 08=2, 10=46, 11=8 |
| admin_decidiu | 107 | 12 | 09=13, 10=19, 11=47, 12=28 |
| ausencia_dia | 237 | 21 | 09=72, 10=127, 11=38 |
| cadastro_folga | 61 | 19 | 08=33, 09=3, 10=23, 11=2 |
| celula_absolveu | 4.540 | 248 | 08=4, 09=54, 10=358, 11=1.673, 12=2.451 |
| competencia_trancada | 19 | 3 | 08=19 |
| completude_turno | 297 | 72 | 08=9, 09=24, 10=198, 11=61, 12=5 |
| fantasma | 269 | 70 | 08=9, 09=25, 10=116, 11=69, 12=50 |
| motivo_retratado | 17 | 10 | 11=2, 12=15 |
| sem_turno_aberto | 357 | 42 | 08=233, 09=85, 10=36, 11=3 |
| **Total** | **5.960** | **248 a 311** | **08=309, 09=276, 10=923, 11=1.903, 12=2.549** |

A distinção semântica tem fundamento. O produtor de `motivo_retratado`, por exemplo, preserva a pergunta e carimba sua resolução por identidade, inclusive quando estava muda. (`app/escala/signals.py:156-182`, `app/chamados/models.py:2549-2569,3974-3984`)

**As 5.960 perguntas medem a população candidata de B4.** A incidência da frase agregada incorreta exige adicionalmente C7 favorável. Nenhuma linha desse grupo foi reportada nessa condição. A aplicação completa do predicado de B4 pela sonda está [nao verificado]. (`app/chamados/services/desenlace.py:63-84`)

### B5 — Pendência administrativa com batida comprovável

| Prova | Perguntas | Pessoas | Competências |
|---|---:|---:|---|
| Com batida provada | 17 | 3 | 07=1, 10=14, 11=2 |
| Sem batida provada | 5 | 3 | 10=2, 12=3 |

Ambos os grupos foram reportados com C7 desfavorável.

O defeito medido de B5 compreende as **17 perguntas de três pessoas**. A derivação pode plantar pelo motivo e registrar pendência de conferência. O explicador retorna antecipadamente a mensagem de que o sistema não plantou a batida, omitindo o exame da testemunha. (`app/chamados/services/materializacao.py:729-744,1554-1562`, `app/chamados/services/explicador.py:113-132`)

A batida ter sido criada naquele ato específico, reaproveitada ou posteriormente encontrada está [nao verificado]. A contagem indevida de B5 no resumo de uma disputa que pode fechar também está [nao verificado].

### Defeito original — «Tudo validado e gravado»

| Resolução sem prova | Perguntas | Pessoas | Competências |
|---|---:|---:|---|
| Sem resposta (B4) | 5.960 | 248 a 311 | 08=309, 09=276, 10=923, 11=1.903, 12=2.549 |
| Respondida | 596 | 111 | 08=12, 09=93, 10=159, 11=160, 12=172 |
| **Total** | **6.556** | **248 a 311** | **08=321, 09=369, 10=1.082, 11=2.063, 12=2.721** |

Todos esses registros estão no estrato `nao fecha`.

A frase original exige chamado vivo, explicação presente, C7 favorável, ausência de item com `gravou=False` e ausência da precedência do aviso sobre filhos vivos. (`app/chamados/services/desenlace.py:48-82`)

As quatro perguntas de B1, das três pessoas da competência 12, são os casos candidatos ao resumo enganoso entre as disputas lidas que podem fechar. O item `sem_resposta` não fornece `gravou=False`, permitindo alcançar a frase. (`app/chamados/services/explicador.py:101-104`, `app/chamados/services/desenlace.py:67-82`)

**Incidência exata da frase no cartão real e impacto nas 57 disputas restantes** [nao verificado].

Também falta o cruzamento dos 596 casos respondidos com o retorno literal `aplicada`. Essa testemunha exige resposta de hora, carimbo e precedências de recusa/desligamento. (`app/chamados/services/materializacao.py:958-975`)

## 3. Decisão pelo corte

**REDUZIR permanece de pé.** O BACKLOG registra a medida histórica do rótulo original de 361 perguntas de 88 pessoas. A sonda atual mede outra população e identifica apenas três pessoas candidatas à manifestação do resumo enganoso no estrato C7 favorável. (`app/docs/BACKLOG.md:2520`, `app/chamados/services/desenlace.py:63-82`)

A condição integral para fechar pelo limite de impacto ainda está [nao verificado]. Faltam a cobertura restante, os minutos por competência e a verificação de exportação incorreta exigida pelo corte. (`app/docs/CORTES.md:744`)

| Fica no recorte | Fundamentação |
|---|---|
| Testemunha `carimbada` | Defeito original medido em 88 pessoas. `app/docs/BACKLOG.md:2520`, `app/chamados/services/materializacao.py:973-974` |
| Resumo condicionado à prova positiva | A frase atual excede o veredito de C7. `app/chamados/services/desenlace.py:63-82` |
| Linguagem neutra para resoluções sem resposta e pendências de conferência | Saldo semântico de B4 e B5 dentro do mesmo resumo. `app/chamados/services/explicador.py:113-132` |

| Sai do recorte | Destino |
|---|---|
| B1 integral | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO, conforme a responsabilidade pela apresentação e cobrança. `app/docs/BACKLOG.md:1499,3331` |
| B2 | Família da porta de competência. `app/docs/BACKLOG.md:2140`, `app/chamados/services/competencia_trancada.py:184-261` |
| B3 | Retirada da ampliação da volta 3. Saldo anterior na EXPLICADOR-EM-LOTE. `app/docs/BACKLOG.md:2231` |

B5 isoladamente está abaixo de dez pessoas no universo lido. Cabe aviso ou lista ao DP se a condição de exportação do corte for satisfeita. (`app/docs/CORTES.md:744`)

## 4. Incorporação pela O38

**Sim. O recorte residual deve nascer sobre a árvore da O38.** O diff fornecido já entrega parte substancial da redução proposta em x_1.

As referências à O38 abaixo correspondem às linhas posteriores dos hunks de x_2.

| Arquivo | Entrega da O38 |
|---|---|
| `app/chamados/juizes.py:752` | Introduz `RAMOS_COM_BATIDA` com os três ramos de testemunha positiva. |
| `app/chamados/services/materializacao.py:972-976` | Troca `aplicada` por `carimbada`, preservando as precedências. |
| `app/chamados/services/explicador.py:120-131` | Consome o juiz detalhado e fornece `prova_batida`. |
| `app/chamados/services/desenlace.py:63-94` | Condiciona «Tudo validado e gravado» à prova dos itens e trata disputa vazia. |
| `app/chamados/services/materializacao.py:1778,1867,1890,2525-2530` | Distingue criação, reaproveitamento e resolução sem batida no resultado da escrita. |

Há dois saldos no próprio diff:

- **B4:** `_sem_prova` ainda agrega itens mudos sob a expressão «desta resposta». Deve ficar a formulação neutra de resolução e fechamento. (`app/chamados/services/desenlace.py:71-92`, x_2)
- **B5:** a saída antecipada de `pendencia_admin` continua anterior à consulta detalhada. Deve reconhecer a prova positiva existente e conservar o aviso de conferência. (`app/chamados/services/explicador.py:113-121`, main e x_2)

Quanto a B1, a O38 já introduz cobrança restrita às perguntas vivas sem resposta, consumindo os juízes existentes. A harmonização integral da área de ação permanece [nao verificado]. (`app/chamados/services/acoes_disputa.py:92-119`, x_2)

A alteração do carregamento do fio também alcança disputas anteriormente fora da carga de perguntas. O efeito quantitativo sobre B3 permanece [nao verificado]. (`app/chamados/services/fio.py:477-503`, x_2)

As expectativas antigas de `aplicada` ainda existem na cópia. Sua atualização e a execução dos REDs na árvore da O38 estão [nao verificado]. (`app/chamados/tests/test_estado_aplicacao.py:75`, `app/chamados/tests/test_bug_par_projetado.py:1168,1173,1213`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:123`)

## 5. Conclusão

O corte ENTRADA-E-LACO-POR-CLASSE está presente nesta cópia e determina o encaixe na obra dona quando há dependência de autoridade em unificação. A O38 já implementa a classificação de prova e o rótulo pretendidos, sustentando a incorporação do saldo. (`app/docs/CORTES.md:854-857`)

**REDUZIR por incorporação à O38**, com o saldo de B4 e B5 limitado à honestidade da apresentação. O encerramento autônomo da obra poderá decorrer da entrega comprovada desse recorte pela O38. A baixa integral pelo critério de impacto permanece [nao verificado]. (`app/docs/CORTES.md:744,855`, `app/docs/BACKLOG.md:2520`)

Leitura realizada sem alteração de arquivos e sem subagentes. A identificação do hash pelo Git, a execução independente da sonda e os resultados de testes permanecem [nao verificado]. [nao verificado]

## 20/12 12:41 · sessao 52cb0abe9bad · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: completar D1 e corrigir a proteção da volta | onde: bin/pista.sh:113

## BLOQUEIO — 3

### B1. A classificação anterior ao lançamento continua incompleta

**Fechado para os dois caminhos específicos da c10.** Bytes inválidos no SSH e no `nproc` agora resultam em rc 71. O placar confirma os dois mutantes mortos pelos motivos esperados. `bin/pista_roda.sh:78-93`, `bin/pista.sh:85-93`, `x_b_placar.txt:7-9`.

D1, entretanto, exige cobertura de toda exceção comum anterior ao lançamento. Restam dois contraexemplos:

- Um `LABELS` contendo byte NUL passa pela extração dos labels, mas provoca `ValueError` no `Popen`, antes de executar Docker. O tratamento externo conserva a reserva. `bin/pista_roda.sh:61,95-98,149-154`.
- Uma falha na abertura de `roda.out`, após a publicação do pedido, encerra o executor sem rc e deixa a cabeça da fila ocupada. O selo já dispõe de mecanismo para suspender o executor antes dessa abertura. `bin/pista_roda.sh:119-139`, `bin/tests/test_pista_admissao.sh:377-389`.

**Correção mínima:** tratar a validação dos argumentos e as falhas comprovadamente anteriores ao envio, incluindo a abertura de `roda.out`, concluindo com rc 71. Execução desses contraexemplos [nao verificado].

### B2. A volta ainda admite reutilização imediata de ID

**Aberto.** Considere este histórico legítimo:

| Campo | Valor |
|---|---|
| ID | `1220075800_12345678` |
| Fim | `2025-12-20 07:58:00` |
| Relógio durante a volta | `2026-12-20 07:57:59` |

`segundo_id()` atribui 2025 ao recibo. A igualdade dos segundos também é falsa. A volta passa. Um segundo depois, o predecessor pode gerar exatamente o ID restaurado e devolver seu recibo anterior. `bin/pista.sh:127-131,321-328`, `x_5_servidor_atual.sh:24-33`.

O mesmo defeito ocorre com retrocesso do relógio antes da gravação do `fim`. A comparação pode atribuir ao ID o ano anterior indevidamente. `bin/pista.sh:127-131`.

**Correção mínima:** proteger a publicação do predecessor contra diretório existente. A garantia permanente de exclusividade é incompatível com restaurar integralmente seu `mkdir -p` e conservar os recibos consultáveis. `x_5_servidor_atual.sh:24-33`.

### B3. Histórico com `fim` ilegível impede indefinidamente a volta

**Regressão da c11.** Um recibo legado com rc válido e `fim` truncado, por exemplo `2026-12-20 07:`, provoca `ValueError` em `fromisoformat()`. Toda tentativa posterior de volta termina em 71, independentemente do relógio. O predecessor escreve rc antes de gravar `fim`, permitindo esse estado intermediário. `bin/pista.sh:108-110,127,325,361-364`, `x_6_roda_atual.sh:8`, `x_2_so_c11.patch:14-35`.

**Correção mínima:** tratar explicitamente a data indeterminada, associando sua recuperação à proteção contra colisões na publicação. Ocorrência desse histórico nas pistas [nao verificado].

## Decisões da c11

| Decisão | Julgamento | Evidência |
|---|---|---|
| D1 | Parcial | Corrige decodificação. Permanecem os caminhos do B1. `bin/pista_roda.sh:92-98,119-126` |
| D2 | Parcial | Corrige a colisão corrente e a antecipação ordinária. Permanecem B2 e B3. `bin/pista.sh:113-131,321-328` |
| D3 | Cumprida | Alterações de produção restritas à classificação anterior ao lançamento e à guarda da volta. `x_2_so_c11.patch` — hunks de `bin/pista.sh:87,110,297` e `bin/pista_roda.sh:80` |
| D4 | Cumprida | Os casos exigidos exercitam as portas instaladas. `bin/tests/test_pista_admissao.sh:700-791,821-859` |
| D5 | Cumprida no relatório fornecido | Quatro mutações específicas, com falhas correspondentes no placar. `x_9_entrega_c11.md:27-32`, `x_b_placar.txt:7-10`. Existência física de `r.md` [nao verificado]. |

## Segurança da captura ampla

A captura acrescentada pela c11 termina antes do `Popen` do container da suite. O `wait`, o `inspect` e a confirmação do término continuam fora dela. Portanto, a ampliação examinada conserva a reserva diante de lançamento inconclusivo. `bin/pista_roda.sh:75-105,149-154`.

O retorno explícito 130 permanece quando a preparação termina e o marcador de cancelamento está presente. As exceções anteriormente não tratadas passam a produzir 71 conforme D1. Não identifiquei conversão de um rc terminal anteriormente produzido pela c10. `bin/pista_roda.sh:78-98`, `x_2_so_c11.patch` — hunk de `bin/pista_roda.sh:80`.

## Casos de calendário e integridade da recusa

| Situação | Resultado |
|---|---|
| Virada ordinária dezembro/janeiro | Tratada, inclusive ID de janeiro antecipado em dezembro. `bin/pista.sh:118-131` |
| 29 de fevereiro | A base bissexta 2000 permite interpretar o ID. Em ano comum, uma colisão às 23:59:59 de 28/02 pode gerar um ID sintético de 29/02 e prolongar a recusa até março. `bin/pista.sh:120,173-180,325` |
| `fim` ausente ou vazio | Usa o mtime do diretório. A confiabilidade desse ano diante de alterações históricas [nao verificado]. `bin/pista.sh:108-110` |
| `fim` malformado ou ilegível | Recusa persistente, conforme B3. `bin/pista.sh:127,361-364` |
| Relógio recuado | A inferência pelo `fim` pode subestimar o ano do ID. A `ordem` monotônica também pode conservar um instante futuro. `bin/pista.sh:118-131,181` |

**A recusa preserva os recibos.** Todas as verificações precedem os renames. A entrada permanece fechada. Pode haver criação do diretório de arquivo, caso esteja ausente. `bin/pista.sh:309-328`.

## Validade dos selos

- **16:** exercita a porta nova e o predecessor restaurado. Contudo, a primeira recusa pode ser satisfeita pelo ID corrente do pedido antigo. A segunda pode ser satisfeita pela igualdade do ID novo. Isoladamente, o caso aceita uma implementação que só confira igualdade. `bin/tests/test_pista_admissao.sh:772-791`.
- **18:** exercita realmente os dois erros de decodificação, exige rc 71, ausência de peso e conclusão de outro pedido. Os mutantes confirmam a sensibilidade às duas correções. `bin/tests/test_pista_admissao.sh:41-61,845-859`, `x_b_placar.txt:7,9`.
- **23:** supre a lacuna do 16 quanto ao ID adiantado. Na primeira tentativa, nenhum ID coincide com o segundo corrente. Também verifica a aceitação depois da virada. `bin/tests/test_pista_admissao.sh:996-1026`, `x_b_placar.txt:5,8`.

Os três controles passaram segundo o placar recebido. Execução independente e estabilidade sob carga [nao verificado]. `x_b_placar.txt:1-4`.

## FILA — 1

**F9. Corrida na nova testemunha do caso16.** O teste espera apenas a existência de `rc`. O predecessor cria esse arquivo por redirecionamento antes de escrever seu conteúdo. Sob carga, o leitor pode encontrar o arquivo ainda vazio. [nao verificado]

**Correção mínima:** aguardar o conteúdo `1` antes de chamar `espera`. `bin/tests/test_pista_admissao.sh:789-790`, `x_6_roda_atual.sh:8`. Oscilação efetivamente observada nesse caminho [nao verificado].

## Veredito do diff inteiro

Além dos caminhos anteriores ao lançamento e das falhas da proteção da volta, nenhum outro bloqueio identificado por leitura. A conferência ponderada, a decisão FIFO e a reserva continuam na mesma exclusão. `bin/pista.sh:196-204`, `bin/pista_roda.sh:127-139`.

Instalação, barreira operacional, histórico efetivo, medições nas pistas e inteira dos 23 casos [nao verificado].

**Conferência exclusivamente por leitura.** A janela `bin/pista.sh:219-367` excedeu o limite solicitado da dieta. Nenhum selo foi executado nesta verificação.

## 20/12 12:41 · sessao 78b2ffab28e0 · ORFAS-VOLTOU · sonda · origem=Code

RESUMO: nao abre | proximo: lista ao DP para triagem humana e preservacao das respostas na validacao existente | onde: CLAUDE.md:235-238

## 1. Dispensa expressa de cobrança

O conjunto `NAO_COBRAVEIS_DO_COLABORADOR` contém exclusivamente `FURO_PRE_ADOCAO`. A regra atribui a dívida ao sistema e dispensa a cobrança do colaborador. `app/ponto/supra_juiz.py:31–51`.

| Protesto | Perguntas | Pessoas | Dias | Dispensa expressa |
|---|---:|---:|---:|---|
| `FURO_PRE_ADOCAO` | 74 | 5 | 23 | Sim |
| `PREVISTO_COM_DIA_INDEFINIDO` | 107 | 31 | 40 | Não |
| `BATIDA_ORFA_FORA_TOLERANCIA` | 4 | 1 | 1 | Não |
| `FURO_COM_COBRANCA_MORTA` | 3 | 2 | 2 | Não |
| `REALIZADO_INFLADO` | 3 | 3 | 3 | Não |
| `REALIZADO_ZERO_COM_TURNO` | 2 | 1 | 1 | Não |
| Nenhum | 11 | 9 | 10 | Sem protesto |

Fonte das quantidades: `DADO RASPADO:3–19`. Classificação: `app/ponto/supra_juiz.py:31–51` e `app/ponto/services/furos_sem_cobranca.py:35`.

O leitor da retenção exige um conjunto **não vazio, integralmente contido nos protestos dispensados**. O teste existente protege também o dia misto, com protesto dispensado e protesto cobravel. `app/folha/export.py:1416–1423` · `app/folha/tests/test_borda_celula.py:90–121`.

**Resultado medido: 74 perguntas, cinco pessoas e 23 dias exclusivamente dispensados.** `DADO RASPADO:5,9,15`.

## 2. Preservação das portas existentes

### App e validação

| Classe da pré-adoção | Perguntas | Pessoas | Dias |
|---|---:|---:|---:|
| Vivas e mudas | 70 | 4 | 22 |
| Vivas e respondidas | 4 | 1 | 1 |
| **Total** | **74** | **5** | **23** |

Fonte: `DADO RASPADO:5,9,15`.

A recusa indiscriminada no nascimento apresenta perda de funcionalidade:

- O app lê as perguntas vivas pelo C6 e distribui entre pendências e histórico. `app/chamados/services/pergunta_no_app.py:45–79,106–118`.
- As quatro respondidas possuem a destinação prevista para validação administrativa. A fila global seleciona perguntas vivas com resposta. `app/chamados/juizes.py:1745–1754,1971–1976`.
- Sem pergunta, a tarefa do marco pode voltar a publicar `PERGUNTAR/SISTEMA`. `app/chamados/services/tarefa_do_dia.py:347–350`.

A presença efetiva das 74 nas respectivas telas e a dispensa já vigente no instante do nascimento estão [nao verificado].

### Porta administrativa

A **Auditoria de Espelhos** lê o status lavrado do dia e os marcos da ata, independentemente da existência da pergunta. O veredito `furo` integra o conjunto que produz o status `irregular`. `app/relatorios/views.py:1571–1580` · `app/relatorios/furos.py:146–171` · `app/ponto/status_dia.py:68,147–155`.

O supra-juiz determina expressamente que a pré-adoção permaneça como classe própria **no placar para triagem humana**. O comando existente publica os protestos, colaboradores e exemplos datados. `app/ponto/supra_juiz.py:364–388` · `app/ponto/management/commands/supra_juiz.py:193–208,236–258`.

A publicação efetiva dos 23 dias nessas portas está [nao verificado].

## 3. ENTRADA-DE-OBRA

| Pergunta | Resultado |
|---|---|
| Já faz? | Parcialmente. A folha dispensa a retenção e o C2 veta a emissão, mas a pergunta ainda nasce órfã. `app/folha/export.py:1421–1423` · `app/chamados/tests/test_emissao_reata_orfa.py:183–195` |
| Quanto afeta? | Cinco pessoas e 23 dias. Abaixo do limiar de dez pessoas. `DADO RASPADO:5,9,15` · `CLAUDE.md:235–237` |
| Cabe na origem? | Existe escritor único com retorno regular de recusa. A preservação integral das portas pela recusa está [nao verificado]. `app/chamados/models.py:3467–3479` |
| Depende de juiz em obra? | O nascimento consome a identidade do dia do fato. A DIA permanece responsável pela unificação dessa autoridade. `app/chamados/models.py:3534–3537` · `app/docs/CORTES.md:780,855` |

Dinheiro errado já exportado nessa classe [nao verificado].

### Endereços para a fila

- Escritor do nascimento: `PerguntaDisputa._nascer`, com a inserção em `app/chamados/models.py:3668–3685`.
- Teste que caracteriza a órfã de pré-adoção: `app/chamados/tests/test_emissao_reata_orfa.py:183–195`.
- Arquivo comum às três frentes: `app/chamados/services/disputa_emissao.py`, emissão e reabertura nas linhas 471–498 e 1801–1839, com dívida do juiz do dia registrada em `app/ponto/tests/test_contract_no_batida_date.py:172–174`. A interseção efetiva das cópias em construção está [nao verificado].

## 4. Decisão

**Não abre a fatia de recusa no nascimento.** Mesmo tomando as 74 perguntas como candidatas, o universo alcança somente cinco pessoas. A saída prevista é a lista ao DP, preservando a destinação das quatro respondidas pela validação existente. `CLAUDE.md:235–238` · `DADO RASPADO:15` · `app/docs/CORTES.md:773–776`.

A medida encerra a dúvida quantitativa deixada pelo x_1. A incidência da dispensa no instante do nascimento permanece [nao verificado].

Leitura somente. Hash informado pelo envelope, sem confirmação independente por metadados Git [nao verificado]. Nenhum arquivo alterado.

## 20/12 12:39 · sessao 0118640a79c5 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar a juncao B2 | onde: app/chamados/reconciliador.py:1725

## 1. Cura da m5

- **B1 — Outbox.** Todo colaborador presente passa pela porta existente `_colaborador_do_evento_travado`. O decisor recebe o cadastro relido sob as travas Empresa → Colaborador. A fábrica conserva seu atomic separado. `app/chamados/reconciliador.py:1715`, `:1725`, `:1730`.
- **D2 — Desaparecimento do colaborador.** `ExitStack` permite capturar exclusivamente `Colaborador.DoesNotExist` durante a entrada na porta. A baixa normal é preservada. Exceções durante a decisão seguem para o tratamento de falha existente. `app/chamados/reconciliador.py:1724`, `:1726`, `:1731`, `:1744`.
- **B3 — Pauta.** A Empresa é relida imediatamente após `travar_entrega`. Empresa desativada é descartada. Fonte, janela, dias e pautas utilizam a instância relida. O modo seco continua sem trava. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103`, `:105`, `:108`, `:120`, `:152`.
- **D6 — T9 existente.** Retirada a exigência de ausência da trava no limite zero. Permanecem as exigências de zero consulta ao espelho, zero decisão e baixa do evento. `app/folha/tests/test_consumidores_competencia_paga.py:306`.

## 2. Testemunhas e RED esperado

Os casos novos utilizam `TransactionTestCase`, confirmação em outra conexão e conferência de PIDs PostgreSQL distintos. Os casos de HE registram as batidas pela porta real, lavram a célula pelo cartório e exigem nove minutos medidos pelo leitor real. `app/folha/tests/test_consumidores_competencia_paga.py:60`, `:318`, `:330`, `:335`, `:340`.

| Teste | Resultado esperado na BASE | Linha da cura | [nao verificado]
|---|---|---|
| T9a — 0 → 15 | Zero decisões devido ao limite antigo. Esperada uma recusa NAO, sistema, nove minutos e baixa normal. `app/folha/tests/test_consumidores_competencia_paga.py:381` | `app/chamados/reconciliador.py:1725` |
| T9b — 15 → 0 | Controle inverso. A BASE já relê o limite quando inicialmente positivo. Esperado verde na BASE e vermelho no mutante M2. `app/folha/tests/test_consumidores_competencia_paga.py:386` | `app/chamados/reconciliador.py:1730` |
| T9c — transferência A → B | A BASE trava A, relê B e chega à recusa sem a trava exigida de B. Esperada decisão efetiva sob B, com ordem registrada. `app/folha/tests/test_consumidores_competencia_paga.py:391` | `app/chamados/reconciliador.py:1725` |
| T6b — corte 21 → 15 | A janela antiga inclui indevidamente 18/10 em outubro. O controle exige cabeça e filha em novembro quando pago. `app/folha/tests/test_consumidores_competencia_paga.py:633` | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105` |
| T6c — desativação | A BASE continua consultando a fonte da Empresa desativada. O teste exige ausência dessa consulta na execução de escrita e zero pauta. `app/folha/tests/test_consumidores_competencia_paga.py:650` | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106` |

T6b e T6c reutilizam a montagem do beco da fixture existente. O comando, o predicado do beco e os escritores cadastrais e da pauta são reais. A produção integral do beco desde seu nascimento permanece [nao verificado]. `app/escala/tests/test_f3_beco1_folga_na_lista.py:91`, `app/folha/tests/test_consumidores_competencia_paga.py:584`, `:607`.

## 3. Mutantes para o Code

| Mutante | Arquivo e linha | Original → mutado | Teste que deve cair | [nao verificado]
|---|---|---|---|
| M1 | `app/chamados/reconciliador.py:1722` | `if colab is not None` → `if colab is not None and colab.empresa.limite_decisao_he_min` | T9a |
| M2 | `app/chamados/reconciliador.py:1730` | `decidir_eventos(atual, lote, agora)` → `decidir_eventos(colab, lote, agora)` | T9b, T9c |
| M3 | `app/chamados/reconciliador.py:1725` | Porta composta → atomic com trava da Empresa do objeto anterior à fábrica, trava do dono e releitura simples do colaborador | T9c |
| M4 | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105` | `emp = Empresa.objects.get(pk=emp.pk)` → `pass` | T6b |
| M5 | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:106` | Remover `if not emp.ativa: continue` | T6c |
| M6 | `app/chamados/reconciliador.py:1723` | Captura específica durante a entrada na porta → captura genérica envolvendo também `decidir_eventos`, com `pass` | T10, que exige evento pendente após falha da recusa |

Mortes dos mutantes e REDs executados [nao verificado].

## 4. B2 — leitura de x_3

**A junção com K10 fecha a corrupção pela Empresa antiga, com uma ressalva de execução.**

O x_3 trava as empresas candidatas, depois os colaboradores, relê o cadastro e confere se a Empresa efetiva pertence ao conjunto travado. Com K10 no leitor das competências do intervalo, a falta fica protegida pela Empresa efetiva. `app/ponto/management/commands/marcar_abandono_provisorio.py:79`, `:90`, `:100`, `:117` (numeração de x_3).

Quando B ficou fora do conjunto inicial, o x_3 adia integralmente aquele colaborador. Para satisfazer também o resultado na mesma execução proposto em x_1, seção 6, falta reiniciar o ato com a Empresa B incluída na aquisição ordenada. `app/ponto/management/commands/marcar_abandono_provisorio.py:100` (x_3).

A junção também precisa importar `competencia_ja_paga` de `folha.services.competencia_paga` e utilizá-la em cada chave do intervalo. `app/ponto/management/commands/marcar_abandono_provisorio.py:38`, `:117` (x_3).

## 5. Compatibilidade dos testes existentes [nao verificado]

Foram necessários três ajustes adicionais nos dublês antigos do consumidor para representar a porta composta. Suas asserções foram preservadas.

- `app/chamados/tests/test_os6_relogio_memoria.py:750`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:247`
- `app/ponto/tests/test_os6_turno_aberto_saida.py:520`

## 6. Validação

`python3 -m py_compile` concluído com sucesso nos seis arquivos alterados. `git diff --check` concluído sem apontamentos.

Suíte Django, REDs executados, mutantes e comportamento em produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 20/12 12:37 · sessao b28af76f9e3c · ORFAS-VOLTOU · sonda · origem=Code

RESUMO: nao abre | proximo: medir a dispensa efetiva no nascimento e a preservacao das portas existentes | onde: app/chamados/reconciliador.py:1081

## 1. Resultado da sonda

**As 187 perguntas continuam sem recusa segura comprovada no instante do nascimento.** O veto medido pelo C2 impede a emissão ou reemissão do chamado do dia. A exigibilidade da pergunta possui leitores próprios, inclusive quando seu destino está vazio. `DADO RASPADO:3–47` · `app/chamados/reconciliador.py:1081–1087` · `app/chamados/services/pergunta_no_app.py:45–79`.

| Classe medida | Perguntas | Pessoas |
|---|---:|---:|
| Vivas, mudas | 167 | União [nao verificado] |
| Vivas, respondidas | 8 | União [nao verificado] |
| Mortas | 12 | 11 |
| **Total** | **187** | **43** |

Fonte dos números e dos agrupamentos: `DADO RASPADO:3–46`. O universo possui 80 dias.

### A distinção decisiva da lei

A ausência de protesto pertencente a `PROTESTOS_QUE_COBRAM` admite situações diferentes:

- `FURO_PRE_ADOCAO` possui dispensa expressa de cobrança do colaborador. `app/ponto/supra_juiz.py:31–51`.
- `PREVISTO_COM_DIA_INDEFINIDO` pode representar dívida de cadastro, com destinação administrativa. `app/ponto/supra_juiz.py:40–48` · `app/escala/services/cadastro_realidade.py:501–517`.
- Uma batida órfã fora da tolerância pode representar trabalho efetivamente realizado e ainda sem reconhecimento no cálculo. `app/ponto/supra_juiz.py:42–48`.
- Furo exclusivamente de intervalo mantém a pergunta aberta, embora o dia possa ser pago pela L-033. `app/docs/LEIS.md:83`.

O conjunto de protestos que autoriza o C2 possui três elementos. A ausência desses elementos não identifica qual das situações acima ocorreu. `app/ponto/services/furos_sem_cobranca.py:35` · `app/chamados/reconciliador.py:1083–1087`.

## 2. Classificação dos 40 grupos

Agrupei as linhas da sonda com a mesma resposta da regra. As quatro colunas de motivos conservam a distribuição original.

- **S** = `saida_sem_entrada`
- **O** = `orfao_14h`
- **IS** = `intervalo_saida`
- **IV** = `intervalo_volta`

Referência dos motivos: `app/chamados/juizes.py:996–1001`.

| Vitalidade, resposta, veredito e chamado do dia | S | O | IS | IV | Total | Regra aplicável |
|---|---:|---:|---:|---:|---:|---|
| Viva, muda, indefinida, resolvido | 38 | 14 | 15 | 13 | 80 | A |
| Viva, muda, furo, nenhum | 14 | 14 | 11 | 11 | 50 | B |
| Viva, muda, furo, resolvido | 8 | 8 | 2 | 2 | 20 | B |
| Viva, muda, indefinida, nenhum | 2 | 2 | 2 | 2 | 8 | A |
| Viva, muda, discordante, resolvido | 1 | 1 | 1 | 1 | 4 | C |
| Viva, muda, discordante, nenhum | 0 | 1 | 1 | 0 | 2 | C |
| Morta, muda, concorde, nenhum | 4 | 2 | 1 | 0 | 7 | D |
| Morta, muda, concorde, resolvido | 2 | 0 | 0 | 0 | 2 | D |
| Morta, muda, discordante, nenhum | 0 | 1 | 0 | 0 | 1 | E |
| Morta, muda, discordante, resolvido | 1 | 0 | 0 | 1 | 2 | E |
| Viva, muda, furo, ausência cobre, aberto | 1 | 1 | 0 | 0 | 2 | F |
| Viva, respondida, indefinida, resolvido | 1 | 1 | 1 | 1 | 4 | G |
| Viva, respondida, furo, nenhum | 1 | 1 | 1 | 1 | 4 | G |
| Viva, muda, indefinida, régua degenerada, nenhum | 0 | 1 | 0 | 0 | 1 | H |
| **Total** | | | | | **187** | |

Fonte de todas as quantidades da tabela: `DADO RASPADO:4–43`. Exceto F, todos os grupos possuem o veto `sem_protesto_que_cobra`.

### A. Indefinidas vivas e mudas — 88 perguntas

**Existe lei de destinação conforme o dono da pendência.** Quando o colaborador deve resposta, a L-129 mantém a tarefa com ele. Quando a divergência pertence ao cadastro ou à batida, a L-099 determina a lista administrativa. `app/docs/LEIS.md:151,127`.

A C11 depende da existência de perguntas vivas para publicar determinados dias indefinidos sem folga cadastrada. Recusar indiscriminadamente o nascimento pode eliminar esse insumo. `app/escala/services/cadastro_realidade.py:538–560,581–602`.

Quantas das 88 pertencem efetivamente à C11 ou a outra assinatura administrativa: [nao verificado].

### B. Furos vivos e mudos — 70 perguntas

**A L-088 mantém o marco faltante como pergunta em aberto.** Para intervalo pré-assinalado, a L-031 determina a pergunta pela batida faltante. A L-033 preserva essa cobrança mesmo quando o furo exclusivamente de intervalo permite pagar o dia. `app/docs/LEIS.md:79,83,122`.

A dispensa escrita para `FURO_PRE_ADOCAO` existe, porém a quantidade de perguntas dessa classe nas 70 está [nao verificado]. `app/ponto/supra_juiz.py:31–51`.

### C. Discordantes vivas e mudas — 6 perguntas

**Nenhuma dispensa geral comprovada.** `discordante` pertence aos vereditos que acusam. A destinação depende do dono da divergência e da tarefa efetivamente exigível. `app/escala/models.py:1927–1928` · `app/docs/LEIS.md:127,151`.

### D. Mortas, mudas e concordes — 9 perguntas

**Existe lei para encerrar quando o fato está resolvido.** O corte autoriza encerramento com motivo e trilha. O C6 ainda considera o teto temporal e a lâmpada do marco perguntado. `app/docs/CORTES.md:774` · `app/chamados/juizes.py:1654–1665`.

O juiz já reconhecer a pergunta como morta hoje é evidência favorável. A resolução do fato antes do nascimento está [nao verificado].

### E. Mortas, mudas e discordantes — 3 perguntas

**Nenhuma dispensa comprovada pela classe medida.** Como `discordante` acusa, é necessário identificar qual degrau do C6 encerrou a pergunta. Tranca, validação e vias de identidade podem produzir essa condição. A reabertura da competência pode devolver perguntas à fila. `app/chamados/juizes.py:1599–1648` · `app/chamados/models.py:4151–4162`.

### F. Ausência cobre — 2 perguntas

**Existe regra expressa de suspensão da cobrança**, inclusive para ausência pendente. A composição de `_coberto_por_ausencia` preserva os marcos restantes de ausência parcial com período declarado. A parcial sem período pertence ao cadastro. `app/chamados/services/materializacao.py:60–87`.

O agrupador de perguntas já aplica essa guarda antes de chamar o escritor. A tarefa do dia possui portas próprias para entregar documento ou decidir ausência. `app/chamados/services/disputa_emissao.py:921–951` · `app/chamados/services/tarefa_do_dia.py:328–337`.

As duas são candidatas à recusa na origem. Ausência vencedora no instante do nascimento e preservação da destinação administrativa concreta: [nao verificado].

### G. Respondidas vivas — 8 perguntas

**Devem alcançar a validação administrativa pela porta existente.** A resposta prevalece na ordem do C6, ressalvadas as decisões e testemunhas previstas pelo juiz. A fila global de validação recebe as respondidas vivas, inclusive órfãs. `app/chamados/juizes.py:1619–1631,1971–1976` · `app/docs/CORTES.md:773–774`.

Uma recusa dessas classes no nascimento poderia impedir justamente a declaração que o colaborador posteriormente apresentou.

### H. Régua degenerada — 1 pergunta

**Existe dispensa expressa da cobrança do colaborador enquanto o cadastro apresentar régua degenerada.** O efeito correspondente é o chamado administrativo de cadastro. `app/ponto/services/furos_vetados.py:30–47` · `app/escala/regua_defesa.py:36–80`.

Entretanto, o leitor `furos_vetados_por_regua` seleciona células com veredito `furo`, enquanto esta ocorrência está `indefinida`. Sua presença numa porta administrativa independente da pergunta está [nao verificado]. `app/ponto/services/furos_vetados.py:50–75` · `DADO RASPADO:38`.

## 3. Quanto pode ser recusado no nascimento

| Resultado | Perguntas | Pessoas | Dias |
|---|---:|---:|---:|
| Recusa integralmente comprovada | **0** | **0** | **0** |
| Candidatas com dispensa explícita por ausência ou régua | 3 | 1–3 | 1–3 |
| Somente `sem_protesto_que_cobra`, sem dispensa individualizada | 184 | União [nao verificado] | União [nao verificado] |
| **Sem autorização comprovada para recusar o nascimento** | **187** | **43** | **80** |

Fonte: `DADO RASPADO:3–46` · `app/chamados/reconciliador.py:1045–1129` · `app/docs/CORTES.md:774`.

As três candidatas possuem regra escrita favorável à dispensa da cobrança. Ainda falta provar a preservação das demais portas e a incidência da regra no momento do nascimento.

**As 12 mortas, de 11 colaboradores, seriam suficientes em quantidade para o portão de entrada.** Falta demonstrar que já estavam dispensadas quando nasceram. O C6 atual admite morte reversível por tranca, além de morte por resolução do fato. `DADO RASPADO:46` · `CLAUDE.md:235–237` · `app/chamados/juizes.py:1601–1613`.

### Quem perderia a pergunta

| Leitor existente | Consequência da recusa indiscriminada |
|---|---|
| App e histórico do colaborador | Perde perguntas vivas pendentes ou respondidas. `app/chamados/services/pergunta_no_app.py:45–79,106–118` |
| Aviso de pendência | Perde o insumo da cobrança. `app/chamados/services/aviso_pendencia.py:8–9` |
| Tarefa do dia | Sem pergunta, o marco pode voltar à ação `PERGUNTAR/SISTEMA`. `app/chamados/services/tarefa_do_dia.py:347–354,667–684` |
| Folha, dono da pendência | A classificação depende da porta publicada pela tarefa. `app/folha/fora_da_folha.py:72–80` |
| Lista administrativa C11 | Pode perder o dia que dependia da pergunta viva para aparecer. `app/escala/services/cadastro_realidade.py:549–560,581–602` |
| Fio administrativo | Perde o cartão da pergunta, que hoje pode ser apresentado sob o pai da disputa. `app/chamados/services/fio.py:98–118,331–347` |
| Fila de validação | Perde a resposta identificada pela pergunta. `app/chamados/juizes.py:1971–1976` |
| Vigia e reconciliador | Deixam de contar ou tratar a órfã. `app/chamados/reconciliador.py:1951–1972,1987–1996` |

A quantidade efetivamente alcançada por cada leitor, além da classificação de vitalidade e resposta fornecida pela sonda, está [nao verificado].

## 4. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **1. Já faz?** | Parcialmente. O agrupador já recusa ausência coberta. O escritor de perguntas ainda aceita destino nulo e o emissor tenta o reate posteriormente. `app/chamados/services/disputa_emissao.py:929–930,480–521` |
| **2. Quanto afeta?** | Três candidatas com dispensa expressa, no máximo três pessoas. A classe segura com pelo menos dez pessoas está [nao verificado]. `DADO RASPADO:25,38–39` |
| **3. Cabe na origem?** | Sim. Existe escritor único, com trava do colaborador, identidade canônica e retorno regular de recusa. `app/chamados/models.py:3455–3479,3497–3505,3564–3583` |
| **4. Depende de juiz em obra?** | A recusa pode consumir autoridades existentes. Caso a cura exija mudar a identidade do dia ou o julgamento da pausa, pertence à obra que está unificando a respectiva autoridade. `app/docs/CORTES.md:780,794,855` |

**Decisão da entrada: nao abre a fatia de construção.** A condição quantitativa de `CLAUDE.md:235–237` permanece sem demonstração.

## 5. Escritor e REDs condicionados à medida

O endereço da eventual cura já está identificado. `PerguntaDisputa._nascer`, depois da eleição da pergunta canônica e antes de `p.save(force_insert=True)`, sob a trava do colaborador. A recusa regular já é reconhecida por `_sob_contrato` e por `gerar_perguntas_disputa`. `app/chamados/models.py:3467–3473,3668–3685` · `app/chamados/services/disputa_emissao.py:480–483`.

O padrão aplicável é **Single Writer Principle**, com leitura das autoridades existentes conforme **Single Source of Truth**. `app/docs/GLOSSARIO.md:11–12` · `CLAUDE.md:11–29`.

Casos que delimitam a eventual fatia, após passar pela entrada:

| Caso RED | Resposta da regra | Mutante a matar |
|---|---|---|
| Pré-adoção expressamente dispensada | Recusar a nova cobrança quando comprovada a dispensa. `app/ponto/supra_juiz.py:31–51` | Ignorar o protesto específico |
| Ausência parcial com marco devido fora do período | Preservar cobrança do restante. `app/chamados/services/materializacao.py:71–87` | Vetar qualquer presença de ausência |
| Régua degenerada | Preservar a destinação administrativa de cadastro. `app/escala/regua_defesa.py:36–80` | Suprimir pergunta e seu único destino |
| Dia com entrada e saída, falta somente intervalo | Dia pagável e pergunta exigível. `app/docs/LEIS.md:83` | Calar toda pergunta sem destino |
| Dia indefinido elegível à C11 | Preservar sua publicação administrativa. `app/escala/services/cadastro_realidade.py:549–602` | Eliminar o insumo da lista |
| Reuso de pergunta com resposta | Preservar identidade, resposta e trilha. `app/chamados/models.py:3564–3594` | Aplicar a recusa antes do dedup canônico |
| Recusa de todos os filhos | Respeitar o contrato de recusa da emissão. `app/chamados/services/disputa_emissao.py:767–778` | Criar questionário vazio |

O RED de pré-adoção tem base concreta na cópia. O teste atual exige que a pergunta permaneça órfã após o veto do C2. `app/chamados/tests/test_emissao_reata_orfa.py:183–195`.

### Cruzamento com as obras vivas

| Obra | Conflito ou dependência |
|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | A identidade usada pelo nascimento passa pelo juiz do dia em `models.py:3534–3537` e `disputa_emissao.py:410–413`. Alteração dessa identidade pertence à DIA. `app/docs/CORTES.md:780,843–845` |
| REABRIR-QUESTIONARIO-DESTRUTIVO | Compartilha a família escritora de `PerguntaDisputa`. A reabertura preserva a resposta anterior na trilha. `app/docs/BACKLOG.md:3331` · `app/chamados/services/disputa_emissao.py:1801–1839` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | Possui a autoridade sobre intervalo não batido, com atuação em `ponto/juiz_batida.py` e no motor. A guarda deve respeitar a L-031 e a L-033. `app/docs/CORTES.md:794,810` · `app/docs/LEIS.md:79,83` |

A interseção exata dos arquivos modificados pelas cópias em construção está [nao verificado].

## 6. O que faltou medir

- O conjunto completo de protestos de cada uma das 185 ocorrências com `sem_protesto_que_cobra`, individualizando `FURO_PRE_ADOCAO` e as demais classes. `app/ponto/supra_juiz.py:31–51`.
- A foto desses predicados **no instante do nascimento**, sob a autoridade do dia do fato. O C2 inclusive relê os vetos após eventual lavra. `app/chamados/reconciliador.py:1194–1208`.
- O degrau que determinou a morte das 12 perguntas, distinguindo resolução do fato, tranca e demais vias. `app/chamados/juizes.py:1595–1665`.
- A lâmpada específica e o vencimento do marco perguntado. `app/chamados/juizes.py:996–1009,1654–1665`.
- A presença da resposta anterior na trilha, inclusive nas marcadas como mudas após reabertura. `app/chamados/services/disputa_emissao.py:1834–1839`.
- A porta da tarefa, o formulário administrativo e a assinatura publicada na lista, demonstrando que sobrevivem à eventual ausência da pergunta. `app/chamados/services/tarefa_do_dia.py:1198–1219` · `app/chamados/services/fio.py:405–445` · `app/escala/services/cadastro_realidade.py:549–602`.
- A união de colaboradores e colab-dias da classe efetivamente dispensada, para conferir o limiar da entrada. `CLAUDE.md:233–239`.

**Conclusão:** a sonda explica uma parcela importante das recusas do C2. A prova restante é identificar quais dessas recusas também autorizavam impedir o nascimento da pergunta, preservando a tarefa, a lista administrativa e a resposta. `app/chamados/reconciliador.py:1081–1087` · `app/docs/CORTES.md:773–776`.

Leitura somente da cópia e dos dados fornecidos. Nenhum arquivo alterado.

## 20/12 12:34 · sessao 35c15b8a7f10 · ROTULO-APLICADA-SEM-BATIDA · leitura · origem=Code

RESUMO: reduzir | proximo: medir por classe e recortar ao rotulo e ao resumo comprovavel | onde: app/chamados/services/materializacao.py:973

## 1. Conferência dos cinco bloqueios

Os cinco achados têm fundamento no código. A distinção decisiva é entre os defeitos introduzidos pela apresentação nova e os defeitos anteriores que essa apresentação tornou mais evidentes. O delta da ap4 acrescenta exclusivamente a declaração do leitor C20 no selo estrutural. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`, anexo x_3)

### B1 — Contradição entre encerramento e área de ação

**Confirmado.**

1. Uma pergunta muda pertence a uma disputa aberta. A competência do seu dia é trancada. O C6 considera a pergunta morta, mas seu estado continua `PENDENTE`. (`app/chamados/juizes.py:1603-1610`, `app/chamados/models.py:3714-3722`)
2. O explicador produz `resolvida`, `sem_resposta=True` e «Nada a fazer». (`app/chamados/services/explicador.py:105-113`)
3. O C7 permite fechar a disputa, e o desenlace contabiliza o encerramento sem resposta. (`app/chamados/models.py:2137-2146`, `app/chamados/services/desenlace.py:70-82`)
4. O carregador conserva todas as perguntas da disputa aberta na área de ação. O filtro de vitalidade é aplicado às perguntas de disputas fechadas. (`app/chamados/services/fio.py:330-347`)
5. A área de ação imprime «Aguardando resposta do colaborador». (`app/templates/chamados/partials/modal_fio.html:356-358`)

Na variante respondida, a escolha sem validação retorna `None` na testemunha de aplicação. A guarda permite Validar, e a disputa aberta permite Rejeitar. (`app/chamados/services/materializacao.py:972-976`, `app/chamados/services/fio.py:380-386`, `app/templates/chamados/partials/modal_fio.html:285-338`)

O RED atual procura uma grafia diferente daquela exibida pela área de ação. (`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347`)

**Origem:** a espera e os formulários já existiam na main. A contradição explícita com o encerramento individual foi introduzida pela volta 3. A main também admitia a contradição entre «Tudo validado e gravado» e a espera. (`app/chamados/services/desenlace.py:63-104`, `app/chamados/services/explicador.py:105-124`, anexo x_5)

**Princípio 7b:** regressão de apresentação e bug no caminho da fatia pela porta real do modal. A existência dos botões, isoladamente, não prova uma escrita proibida, pois a O44 admite o toque administrativo sobre o dia arquivado. (`CLAUDE.md:163-169`, `app/chamados/views.py:924,962`, `app/docs/BACKLOG.md:1505`)

### B2 — Promessa de encaminhamento à Pauta do DP

**Confirmado.**

1. Uma disputa possui uma resposta sem veredito de 29/09 e uma pergunta viva de 22/10.
2. Tranca-se a competência 10, cujo corte é dia 21. A competência do chamado-container segue o fato mais recente, permanecendo na competência 11. (`app/chamados/juizes.py:2642-2677`)
3. `competencia_trancada.medir` encontra a primeira pergunta pela data e inclui sua resposta em `decidir_pelo_dp`. (`app/chamados/services/competencia_trancada.py:101-139`)
4. A segunda pergunta impede o fechamento da disputa. O contador `acoes` soma encerramentos de chamados, perguntas e disputas, deixando de fora `decidir_pelo_dp`. (`app/chamados/services/competencia_trancada.py:174-184`)
5. Sem outros encerramentos, `acoes=0`. O disparo retorna antes da publicação. (`app/chamados/services/competencia_trancada.py:188-193,305-312`)
6. Apesar disso, o explicador afirma que a decisão vai para a Pauta. (`app/chamados/services/explicador.py:119-124`)

Mesmo com ações positivas, uma Pauta anterior viva pode ser devolvida sem atualização, e a ausência de superusuário ativo impede a publicação. (`app/chamados/services/competencia_trancada.py:241-261`)

**Origem:** a lacuna do publicador já existia na main pelo mesmo gesto de trancar. A promessa textual foi trazida pela volta 3. (`app/chamados/services/competencia_trancada.py:188-261`, `app/chamados/services/explicador.py:119-124`, anexo x_5)

**Princípio 7b:** bloqueia como regressão de apresentação e promessa descumprida no escopo ampliado. A publicação individual é alheia à entrega original registrada para o rótulo. (`CLAUDE.md:163-169`, `app/docs/BACKLOG.md:2520`)

### B3 — Consultas adicionais por pergunta trancada

**Confirmado por inspeção estática.**

1. A leitura de `p.estado` passa pelo C6. (`app/chamados/models.py:3714-3722`)
2. O C6 consulta a tranca e memoriza o veredito de vitalidade. (`app/chamados/juizes.py:968-981,1603-1610`)
3. O explicador consulta o C20 novamente nas perguntas mudas encerradas e nas respondidas. (`app/chamados/services/explicador.py:105-124`)
4. A procura pelo toque administrativo memoriza o resultado positivo. A ausência de toque pode repetir as consultas. (`app/chamados/juizes.py:1382-1418`)
5. As leituras adicionais percorrem as trilhas, a célula e o chamado vinculado. O acréscimo estático é de duas a cinco consultas por pergunta no cenário descrito. (`app/chamados/juizes.py:1450-1507`)

O teste de cinco consultas utiliza perguntas já validadas e deixa esses ramos descobertos. (`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`)

**Origem:** regressão introduzida pela volta 3. A ap4 apenas regularizou a declaração do consumidor. (`app/chamados/services/explicador.py:109,119`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`)

**Princípio 7b:** regressão de desempenho criada pela volta, no caminho de renderização da fatia. O SQL efetivamente capturado e seu impacto em produção estão [nao verificado]. (`CLAUDE.md:163-169`)

### B4 — Pergunta carimbada sem resposta contabilizada como resposta

**Confirmado.**

1. A calibração da âncora aciona `remover_motivo` numa disputa que possui outro motivo. (`app/escala/signals.py:156-182`)
2. A pergunta muda recebe o carimbo de `VIA_MOTIVO_RETRATADO`, preservando a resposta vazia. (`app/chamados/models.py:2549-2569,3974-3984`)
3. A propriedade `estado` retorna `RESOLVIDA`, e o juiz de materialização aceita a via de identidade. (`app/chamados/models.py:3714-3722`, `app/chamados/juizes.py:776-789`)
4. O explicador atribui `prova_batida=False`. (`app/chamados/services/explicador.py:139-155`)
5. Se a outra pergunta estiver resolvida e C7 permitir fechar, o desenlace contabiliza a muda carimbada como «sem prova de batida desta resposta». (`app/chamados/models.py:2137-2146`, `app/chamados/services/desenlace.py:72-80`)

O teste da calibração demonstra o produtor real da pergunta muda retratada. Para reproduzir também a frase agregada, é necessário que o motivo restante permita o fechamento pelo C7. (`app/escala/tests/test_signal_ancora.py:38-73`)

**Origem:** o produtor e a resolução por identidade já existiam na main. A categoria incorreta nasceu com a obra, nas primeiras voltas, e permaneceu após a cura parcial da volta 3. (`app/chamados/services/explicador.py:105-155`, `app/chamados/services/desenlace.py:72-80`, anexos x_4, x_2 e x_5)

**Princípio 7b:** bug de apresentação provado no caminho da fatia. (`CLAUDE.md:163-169`)

### B5 — Pendência administrativa oculta batida comprovável

**Confirmado.**

1. Uma resposta de 13h sem régua identificável entra na derivação pelo motivo. (`app/chamados/tests/test_hx_tipo_pelo_marco.py:124-136`)
2. O materializador pode plantar a batida e registrar a pendência de conferência do tipo. (`app/chamados/services/materializacao.py:729-744,1554-1562,1746-1750`)
3. A batida vinculada viva pode ser reconhecida pelo ramo `slot_vinculada`. (`app/chamados/juizes.py:816-821`)
4. O explicador retorna antecipadamente `pendencia_admin`, afirmando que o sistema não plantou a batida. (`app/chamados/services/explicador.py:132-138`)
5. Se C7 permitir fechar, a ausência da chave `prova_batida` faz o desenlace contabilizar o item entre aqueles sem prova. (`app/chamados/services/desenlace.py:67-80`)

**Origem:** a mensagem antecipada e incorreta já existia na main. A contagem incorreta no resumo nasceu com a obra. (`app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:67-80`, anexo x_5)

**Princípio 7b:** bug no caminho da fatia, enquanto a fatia se comprometer a informar a prova de gravação. (`CLAUDE.md:163-169`)

## 2. Enquadramento consolidado pelo PRINCÍPIO

| Bloqueio | Origem do defeito apresentado na ap4 | Enquadramento |
|---|---|---|
| B1 | Volta 3 sobre área de ação preexistente | Regressão e bug no caminho do modal. `explicador.py:105-124`, `fio.py:330-347` |
| B2 | Publicador preexistente, promessa nova na volta 3 | Regressão de apresentação e entrega prometida sem garantia. `competencia_trancada.py:188-261`, `explicador.py:119-124` | [nao verificado]
| B3 | Volta 3 | Regressão de consultas. `explicador.py:109,119`, `juizes.py:1382-1418` |
| B4 | Primeiras voltas da obra | Bug no caminho do resumo. `desenlace.py:72-80` |
| B5 | Mensagem antiga, contagem nova | Bug no caminho do resumo. `explicador.py:132-146`, `desenlace.py:67-80` |

Dinheiro errado gravado, alteração de competência exportada, corrupção silenciosa de dados ou efeito financeiro decorrente desses cinco achados estão [nao verificado].

A última volta regularizou o selo estrutural, mas manteve os cinco comportamentos. (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`, anexo x_3)

## 3. Classe comum e fonte única

**Classe:** apresentação que atribui à resposta, à batida ou ao encerramento consequências que a autoridade consultada não demonstrou. (`app/chamados/services/explicador.py:98-155`, `app/chamados/services/desenlace.py:63-104`, `app/docs/LEIS.md:60`)

Essa classe explica os bloqueios semânticos da ap1, da ap2 e os B1, B2, B4 e B5 da ap4. B3 é a regressão de custo causada pela ampliação da leitura. A falha efetiva de publicação de B2 pertence ainda ao produtor da Pauta. (`app/chamados/services/explicador.py:105-155`, `app/chamados/services/competencia_trancada.py:188-261`, `app/chamados/juizes.py:1382-1418`)

A fonte única de **apresentação por pergunta** já existe em `explicador.explicar_pergunta`. O agregador `por_que_nao_fecha` reúne os itens, consulta C7 e é consumido pelo resumo e pela gaveta. (`app/chamados/services/explicador.py:98-209`, `app/chamados/services/desenlace.py:63-106`, `app/templates/chamados/partials/modal_fio.html:477-489`)

O fio já possui cache por disputa e compartilha as instâncias das perguntas. A área de ação, entretanto, continua consumindo separadamente a resposta vigente e a testemunha de aplicação. (`app/chamados/services/fio.py:558-599`)

Para a cura integral dessa classe, a área de ação pode consumir a mesma explicação por `pergunta_id`, preservando as autoridades existentes:

- C6 para vitalidade.
- C7 para possibilidade de fechamento.
- C20 para arquivamento pela tranca.
- Juiz detalhado da materialização para prova de batida.
- Guarda existente para possibilidade de validar.

`app/core/juizes.py:300-314`, `app/chamados/juizes.py:754-895`, `app/chamados/services/fio.py:380-386`.

## 4. Decisão de laço — REDUZIR

O laço está caracterizado. A ap2 apresenta um bloqueio em `explicador.py`. A ap4 apresenta cinco, no mesmo arquivo. A condição está prevista no item (c) da LEI-PELO-CODEX. (`CLAUDE.md:210-218`, anexos x_1 e x_2)

A origem registrada é suficientemente medida para justificar a cura do rótulo: **361 perguntas de 88 colaboradores**. O próprio BACKLOG registra que passou pela pergunta 2 da ENTRADA-DE-OBRA e falta responder à pergunta 3. (`app/docs/BACKLOG.md:2520`)

| Caminho | O que sustenta | O que pesa contra |
|---|---|---|
| CONTINUAR | Aproveita a classificação de prova e os testes das primeiras voltas. | Exige harmonizar a área de ação, garantir a publicação da Pauta e corrigir o custo do C20. `explicador.py:105-155`, `competencia_trancada.py:188-261` | [nao verificado]
| REDUZIR | Preserva a correção do defeito medido e a afirmação honesta de gravação no resumo. | Deixa a harmonização integral da área de ação e os defeitos do publicador para suas obras donas. `materializacao.py:948-976`, `BACKLOG.md:1499,2140,2520,3331` | [nao verificado]
| REDESENHAR | Permite organizar os três leitores em torno da explicação existente. | Amplia o trabalho para uma classe cuja incidência ainda precisa ser medida e envolve arquivos compartilhados. `fio.py:558-599`, `modal_fio.html:159-358,477-489` |

### O que fica para pousar

- O retorno `carimbada` da testemunha já existente. (`app/chamados/services/materializacao.py:948-976`)
- A classificação dos ramos que efetivamente fornecem prova de batida. (`app/chamados/juizes.py:752`)
- Um resumo conservador, que afirma gravação somente quando os itens possuem prova positiva. Nos demais casos, informa a possibilidade de fechamento dada pelo C7. (`app/chamados/services/desenlace.py:63-104`)
- A correção de B4 e B5 na linguagem que permanecer nesse resumo. (`app/chamados/services/explicador.py:132-155`, `app/chamados/services/desenlace.py:72-80`)

A simples troca de `aplicada` por `carimbada` seria insuficiente para resolver a afirmação incorreta visível no resumo. O template atual sequer imprime diretamente esses dois literais. (`app/templates/chamados/partials/modal_fio.html:237-283`, `app/chamados/services/desenlace.py:102-104`)

### O que sai e para onde

| Saldo | Destino sustentado pelo código e registro |
|---|---|
| B1 — Cobrança e ações oferecidas para pergunta encerrada | O38 quanto à comunicação da ação administrativa e REABRIR-QUESTIONARIO-DESTRUTIVO quanto à cobrança exclusivamente da pendente. `app/docs/BACKLOG.md:1499,3331` |
| B2 — Garantia de publicação individual | Família da porta de competência. PORTA-CONFERE-TRAVA-C3 já registra outra interrupção do mesmo publicador. É candidata a receber esse caso. `app/docs/BACKLOG.md:2140`, `app/chamados/services/competencia_trancada.py:188-261` |
| B3 — Acréscimo de consultas | Sai pela retirada da ampliação da volta 3. Eventual saldo de custo anterior pertence à EXPLICADOR-EM-LOTE. `app/chamados/services/explicador.py:109,119`, `app/docs/BACKLOG.md:2231` |

O encaixe preciso do saldo de B1 e B2 nessas obras deve considerar suas medidas próprias. [nao verificado]

**Condição da decisão:** LACO-MEDE-IMPACTO exige a medida por função real antes da decisão definitiva entre os três caminhos. Os 88 colaboradores sustentam o recorte original, mas a distribuição entre B1–B5 é desconhecida. A redução acima é o desenho candidato sustentado pela evidência disponível. (`app/docs/CORTES.md:736`, `CLAUDE.md:233-238`)

O corte ENTRADA-E-LACO-POR-CLASSE-1912-1600 não foi localizado no CORTES da cópia. Seu teor literal está [nao verificado].

## 5. Menor conjunto de mudanças e REDs

| Arquivo | Mudança proposta |
|---|---|
| `app/chamados/services/materializacao.py:948-976` | Preservar `carimbada` e as precedências existentes. |
| `app/chamados/juizes.py:752` | Preservar a classificação dos ramos com testemunha de batida. |
| `app/chamados/services/explicador.py:98-128` | Retirar os ramos acrescentados pela volta 3 sobre mudas encerradas, tranca e promessa da Pauta. |
| `app/chamados/services/explicador.py:132-155` | Aproveitar uma consulta ao juiz detalhado também quando houver pendência administrativa. Preservar simultaneamente a prova da batida e a necessidade de conferência. |
| `app/chamados/services/desenlace.py:63-104` | Retirar as categorias ampliadas e as promessas de detalhe correspondentes. Manter as recusas e falhas existentes, a afirmação positiva condicionada à prova e uma frase neutra de fechamento nos demais casos. |
| `app/templates/chamados/partials/modal_fio.html:480-486` | Retirar o hunk da obra que amplia a gaveta. |
| `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379` | Retirar a declaração do consumidor C20, junto com a chamada retirada. |

As expectativas de teste da testemunha `carimbada` permanecem em `app/chamados/tests/test_estado_aplicacao.py:72-78`, `app/chamados/tests/test_bug_par_projetado.py:1165-1173,1210-1220` e `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:120-123`.

### REDs dos bloqueios que permanecem no recorte

| Bloqueio | Teste que deve ficar vermelho na ap4 | [nao verificado]
|---|---|
| B4 | Calibrar a âncora pelo produtor real, mantendo outro motivo já resolvido. Exigir C7 favorável, ausência de resposta pela leitura composta, preservação do carimbo e ausência da afirmação «desta resposta» no resumo. Base da fixture em `app/escala/tests/test_signal_ancora.py:38-73`. |
| B5 | Validar pelo fluxo real a resposta sem régua identificável. Exigir batida vinculada viva, testemunha positiva, pendência preservada e explicação que reconheça a batida juntamente com a conferência necessária. Base da fixture em `app/chamados/tests/test_hx_tipo_pelo_marco.py:124-136`. |

A mordida original de `carimbada` já está expressa no teste da pergunta carimbada sem nenhuma batida. (`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:226-230`)

Para os saldos encaminhados às respectivas obras:

- **B1:** estender o teste ao HTML integral da pergunta, abrangendo a segunda grafia da espera e os formulários efetivamente oferecidos. (`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347`)
- **B2:** passar pela porta de trancar e exigir o ID da resposta no conteúdo da Pauta publicada, inclusive no cenário do container misto. (`app/chamados/tests/test_competencia_trancada.py:140-162`)
- **B3:** comparar o SQL antes e depois do render com uma e várias perguntas trancadas, mudas e respondidas. (`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`)

A execução desses REDs está [nao verificado].

## 6. Arquivos compartilhados

| Arquivo | Situação |
|---|---|
| `app/chamados/services/fio.py` | Consumidor das testemunhas e da explicação, também responsável pela área de ação. Ausente do diff fornecido da obra. Uma cura integral de B1 alcançaria suas linhas 330–386 e 558–599. |
| `app/templates/chamados/partials/modal_fio.html` | Alterado diretamente pela obra nas linhas 480–486. Contém também a área de validação, rejeição e histórico de respostas nas linhas 206–220 e 285–358. |

A O38 tem o fio e os avisos da validação em seu escopo. A REABRIR-QUESTIONARIO-DESTRUTIVO tem a preservação das respostas e a cobrança exclusivamente da pendente. (`app/docs/BACKLOG.md:1499,3331`)

**Sim, a redução pode evitar os dois arquivos no diff final contra a main.** A testemunha permanece em `materializacao.py`, sua classificação em `juizes.py`, e o resumo honesto em `explicador.py` e `desenlace.py`. O hunk novo do template sai do recorte. (`app/chamados/services/materializacao.py:948-976`, `app/chamados/juizes.py:752`, `app/chamados/services/explicador.py:139-155`, `app/chamados/services/desenlace.py:63-104`, anexo x_5)

Os diffs efetivos em construção das outras duas obras estão [nao verificado].

## 7. Medida faltante por função real

A L-003 exige medir pela função real, e LACO-MEDE-IMPACTO exige o impacto antes da decisão definitiva. (`app/docs/LEIS.md:61`, `app/docs/CORTES.md:736`)

O universo deve partir dos cartões efetivamente carregados por `montar_chamados_fio(com_explicacao=True)`, usando o explicador e o desenlace reais. Contar colaboradores distintos e perguntas distintas por competência, deduplicando a mesma pergunta quando sua disputa aparece em vários cartões. (`app/chamados/services/fio.py:558-573,661-664`)

| Bloqueio | Leitura exata |
|---|---|
| B1 | Cruzar o item de `por_que_nao_fecha` com `pergunta_viva`, `dia_da_pergunta_trancado`, `RespostaParaTela`, `pode_validar_pergunta_no_fio` e o HTML renderizado. Contar perguntas declaradas encerradas que ainda exibem espera ou ações divergentes. Separar mudas, respondidas e dias tocados pelo admin. `app/chamados/services/fio.py:330-386,578-599` |
| B2 | Por empresa e competência trancada, chamar `competencia_trancada.medir`. Cruzar os IDs de `decidir_pelo_dp` com o conteúdo das Pautas vivas da competência. Separar `acoes=0`, Pauta anterior e ausência de assinante ativo. `app/chamados/services/competencia_trancada.py:66-184,241-261` |
| B3 | Contar as perguntas efetivamente explic

[truncado em 20000 de 21879 caracteres]

## 20/12 12:34 · sessao 2ffe30b6af95 · COMPETENCIA-PAGA-UM-JUIZ · sonda · origem=Code

RESUMO: achado | proximo: curar os tres bloqueios e repetir a certificacao | onde: CLAUDE.md:162

## 1. A trilha cobre os escritores?

**A cobertura é incompleta.** Existem portas de produção que alteram os campos investigados sem gravar o respectivo antes/depois.

| Campo | Escritor | Trilha |
|---|---|---|
| Limite de HE | Django admin | Usa `ModelAdmin` convencional. O campo é editável. `app/colaboradores/admin.py:7-19` |
| Dia de corte | Django admin | Mesma porta do limite de HE. `app/colaboradores/admin.py:7-19` |
| Dia de corte | Tela de Empresa | Grava diretamente por `atualizar_empresa`, sem auditoria própria. `app/colaboradores/views.py:551-579`, `app/colaboradores/services/estrutura.py:18-22` |
| Empresa do colaborador | Edição cadastral | Atribui `empresa_id` e grava por `salvar_inteiro`, sem trilha da mudança empresarial. `app/colaboradores/views.py:1432-1461`, `app/colaboradores/services/colaborador.py:152-160` |
| Empresa do colaborador | Transferência de posto | Grava histórico com autor e observação explícita quando o CNPJ muda. `app/colaboradores/views.py:1515-1529`, `app/colaboradores/services/historico_vinculo.py:20-27` |

O admin de Colaborador é somente leitura. `app/colaboradores/admin.py:48`, `app/core/admin.py:53-75`.

Há ainda gravações integrais que podem repor valores cadastrais carregados anteriormente.

- `vincular_posto` grava o colaborador inteiro, mas registra somente a mudança de posto. `app/colaboradores/views.py:370-379`.
- A reativação também grava o colaborador inteiro e registra o evento de reativação. `app/colaboradores/services/colaborador.py:184-201`, `app/colaboradores/services/desligamento.py:315-338`.
- `aplicar_janela_he_total` grava a Empresa inteira, mas sua auditoria enumera outros parâmetros da janela de HE, deixando fora o limite de decisão e o corte. `app/ponto/management/commands/aplicar_janela_he_total.py:34-35`, `:119-134`, `app/colaboradores/services/estrutura.py:18-22`.

O texto da consulta da sonda, as tabelas selecionadas e a correspondência das palavras procuradas com as mensagens do Django admin e do `HistoricoVinculo` estão [nao verificado].

**Consequência:** os resultados vazios da trilha não permitem concluir que houve zero alterações cadastrais.

## 2. Medida dos três bloqueios

### Medido no dado fornecido

| Indicador | Quantidade |
|---|---:|
| Empresas ativas com limite HE de 15 minutos | 4 |
| Empresas ativas com corte 21 | 4 |
| Colaboradores ativos em empresas com limite positivo | 562 |
| Mudanças encontradas na trilha em 120 dias | 0 |
| Mensagens encontradas no admin em 120 dias | 0 |
| Mudanças encontradas com evento pendente | 0 |
| Recusas do sistema em 120 dias | 13.893 |
| Registros de abandono provisório | 152 |
| Colaboradores com esses registros | 9 |

Fonte: dado raspado fornecido da `sonda.py`, hash `709a8f9dd758eb71`. Execução independente [nao verificado].

### Tetos por bloqueio

| Bloqueio | Teto das alterações encontradas pela sonda que poderiam coincidir com a janela | Teto real em 120 dias |
|---|---:|---|
| B1 — limite HE anterior à trava | 0 | [nao verificado] |
| B2 — transferência entre empresas | 0 | [nao verificado] |
| B3 — corte anterior à trava | 0 | [nao verificado] |

Os tetos reais permanecem desconhecidos pelas lacunas de cobertura demonstradas no item 1.

- **B1.** Os 562 colaboradores representam o universo atual informado pela sonda. As 13.893 recusas contam decisões realizadas. Uma decisão omitida pelo desvio da m4 pode ficar fora dessa contagem. `app/chamados/reconciliador.py:1721-1741`.
- **B2.** Os 9 colaboradores são o teto de pessoas afetáveis dentro dos 152 registros existentes informados. O total histórico de candidatos e transferências concorrentes está [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:42-112`.
- **B3.** Quatro empresas compõem o universo ativo atual informado. Uma alteração de corte pode afetar vários colaboradores na mesma execução da pauta. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-129`.

Existe uma limitação adicional na comparação histórica com o outbox. A cópia elimina eventos processados após sete dias. A reconstrução de todas as pendências dos últimos 120 dias está [nao verificado]. `app/chamados/reconciliador.py:1543`, `:1749`.

O cruzamento com o outbox também não mede a simultaneidade das execuções do comando de abandono e do comando de pauta. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-118`.

**Colaboradores e minutos afetados por competência pela função real:** [nao verificado].

## 3. A m4 está em produção?

Pelo registro da obra, ainda aguarda pouso. `app/docs/BACKLOG.md:2546`, `app/docs/CORTES.md:787`. O hash efetivamente implantado e o conteúdo atual da main estão [nao verificado]. A cópia disponibilizada não contém metadados Git acessíveis.

A comparação possível é a seguinte.

| Bloqueio | Caminho anterior documentado | M4 |
|---|---|---|
| B1 | O consumidor chama o decisor do evento, conforme a comparação k3–m4 fornecida em x_1. A proteção anterior considera a competência entregue pelo K6. `app/ponto/tests/test_ponta_pequena_na_borda.py:11-14` | Introduz o desvio pelo limite carregado durante a fábrica, podendo baixar o evento sem decidir a HE. `app/chamados/reconciliador.py:1716-1741` |
| B2 | A main exigia quatro dias civis desde a entrada e marcava a partir do dia civil seguinte. `app/ponto/management/commands/marcar_abandono_provisorio.py:31-33`, `:93-97` | O alcance adicional consulta K10 usando o colaborador carregado antes das travas. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |
| B3 | A pauta era destinada à competência exportada. `app/pautas/tests/test_f3_beco1_pauta_exportada.py:1-7`, `:75-80` | Passa a alcançar também pagamento externo, conservando o corte anterior à trava. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-118` |

A comparação independente com a main atual permanece [nao verificado]. O laudo fornecido sustenta uma regressão específica da m4 em B1 e a ampliação de janelas preexistentes em B2 e B3.

## 4. Destino pelo corte

**DECIDIDO PELA LEI L-001, L-099, L-123 E PRINCÍPIO 7b — CONTINUAR A CURA | contestável.** `app/docs/LEIS.md:59`, `:124`, `:146`, `CLAUDE.md:162-170`.

Três fundamentos:

- O corte exige impacto medido pela função real, em colaboradores e minutos por competência. A condição para redução permanece [nao verificado]. `app/docs/CORTES.md:736`.
- Regressão criada pela volta e bug provado no caminho da fatia bloqueiam o pouso. O bug encontrado na própria fatia exige cura imediata. `CLAUDE.md:24-25`, `:162-167`. [nao verificado]
- As três janelas decorrem da coerência temporal do código, portanto pertencem a ESTRUTURA pela L-099. `app/docs/LEIS.md:124`.

A cura cabe nas portas existentes de trava e releitura, inclusive na aquisição ordenada de Empresa e Colaborador já implementada. `app/folha/export.py:599-618`, `app/ponto/services/fechamento.py:2323-2343`.

**Veredito:** os três bloqueios permanecem. A saída sustentada pela lei é curá-los na própria volta e repetir a certificação. O teto observado de zero alterações na trilha é insuficiente para aplicar a redução à lista do DP. `CLAUDE.md:162-170`, `app/docs/CORTES.md:736`.

Leitura exclusiva. Nenhum arquivo criado, editado ou apagado.

## 20/12 12:32 · sessao 437cf10b1028 · - · - · origem=Ronald (tmux)

**B1 confirmado.** A pergunta muda trancada continua `PENDENTE`, embora o C6 a considere morta. O explicador da volta 3 informa encerramento, enquanto a área de ação recebe todas as perguntas da disputa aberta e exibe a espera. Na respondida de escolha, a guarda também permite Validar e Rejeitar. `app/chamados/models.py:3718-3722`, `app/chamados/juizes.py:1599-1613`, `app/chamados/services/explicador.py:105-124`, `app/chamados/services/fio.py:330-347,380-386`, `app/templates/chamados/partials/modal_fio.html:285-358`.

A área de ação e sua espera antecedem a obra. A contradição com o encerramento explícito nasceu na volta 3. É regressão de apresentação alcançável pelas portas do modal, segundo `CLAUDE.md:163-169`, `app/chamados/views.py:924,962`, `app/chamados/services/fio.py:697-706,754-758`. O RED deve conferir a ausência da segunda grafia da espera e os formulários da pergunta específica. A possibilidade de toque administrativo precisa respeitar a O44, registrada em `app/docs/BACKLOG.md:1505`.

**B2 confirmado.** `medir` encontra a resposta de 29/09 por data e a inclui em `decidir_pelo_dp`. O container permanece na competência 11 pela pergunta viva de 22/10. A disputa permanece aberta pelo C7. Sem outras ações, `acoes=0` e não há publicação. `app/chamados/juizes.py:2642-2677`, `app/chamados/services/competencia_trancada.py:101-139,174-193,305-312`. A Pauta anterior viva e a ausência de superusuário ativo são outras saídas sem entrega individual, `app/chamados/services/competencia_trancada.py:241-261`.

O produtor deficiente antecede a obra. A promessa explícita acrescentada na volta 3 constitui regressão de apresentação e bug no caminho da fatia enquanto prometida. `app/chamados/services/explicador.py:119-124`, `CLAUDE.md:163-169`. O RED precisa passar por `trancar_periodo`, verificar a inclusão do ID no conteúdo da Pauta efetivamente publicada e exercitar o container misto, a Pauta preexistente e a falta de assinante. `app/ponto/services/fechamento.py:1778-1800`, `app/chamados/tests/test_competencia_trancada.py:140-162`. O teste atual cria diretamente o período e comprova somente mensagem e liberação pelo C7, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:83-86,421-454`.

**Redução sugerida.** Retirar a extensão de tranca, inclusive a promessa da Pauta e selo acrescentado na última volta. A origem medida permanece em `app/docs/BACKLOG.md:2520`. O retorno `carimbada` por si só não corrige a frase do resumo, pois o template não imprime aquele literal. Manter a testemunha real e a afirmação de gravação condicionada à prova, com linguagem que dispense promessa de detalhe, permite evitar os arquivos compartilhados. `app/chamados/services/materializacao.py:948-976`, `app/chamados/services/desenlace.py:67-104`, `app/templates/chamados/partials/modal_fio.html:237-283`. O saldo de cobrança e ações deve ser analisado junto da O38 e REABRIR-QUESTIONARIO-DESTRUTIVO, `app/docs/BACKLOG.md:1499,3331`. A propriedade exata da falha de publicação precisa ser conferida entre C7 e a família da porta de competência, `app/docs/BACKLOG.md:1696,2140`.

**Medida faltante.** B1 deve contar pares de colaboradores e perguntas efetivamente carregadas pelo modal cuja explicação e área de ação divergem, usando C6, C20, `RespostaParaTela` e a guarda existente. B2 deve executar somente `medir` nas competências trancadas, cruzar `decidir_pelo_dp` com os IDs presentes na Pauta viva e segmentar os casos por zero ações, Pauta anterior e assinante ausente. `app/chamados/services/fio.py:298-386,558-599`, `app/chamados/services/competencia_trancada.py:66-184,241-261`. Incidência em produção [nao verificado].

## 20/12 12:32 · sessao 3888c5b69fcd · - · - · origem=Ronald (tmux)

**B4 confirmado.** A calibração da âncora entra pelo signal, retrata a pergunta muda e mantém a disputa aberta quando há outro motivo. O carimbo não cria resposta. O juiz aceita a via de identidade, mas o novo desenlace contabiliza o item como “sem prova de batida desta resposta” quando C7 permite fechar. `app/escala/signals.py:156-182`, `app/escala/tests/test_signal_ancora.py:38-73`, `app/chamados/models.py:2549-2569,3714-3722,3974-3984`, `app/chamados/juizes.py:776-789`, `app/chamados/services/desenlace.py:72-80`.

O produtor já existia na main. O rótulo específico surgiu com a obra e permanece após a volta 3. A ap1 já registrava o problema de classificação da ausência de prova. O delta ap4 só declara o leitor C20 no selo O44. `x_5_obra.patch`, `x_4_laudo_ap1.md`, `x_3_delta.patch`.

Para o RED, usar a calibração real com uma segunda pergunta já resolvida, verificar C7, a ausência de resposta pela leitura composta e a renderização integral da Central. `app/chamados/models.py:2137-2146,5150-5163`, `app/chamados/juizes.py:1749-1758`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-256,333-347`. Execução [nao verificado].

**Fonte compartilhável:** `explicador.explicar_pergunta`, cujo item já chega ao resumo e à gaveta através do cache por disputa. A área de ação atualmente lê as perguntas e seus estados separadamente. `app/chamados/services/explicador.py:98-209`, `app/chamados/services/fio.py:558-599`, `app/templates/chamados/partials/modal_fio.html:159-358,477-489`.

**Redução recomendada, condicionada à medida:** preservar a correção `aplicada` → `carimbada` e suas asserções, conforme a origem medida. O recorte evita alterações em `fio.py` e `modal_fio.html`, deixando a harmonização integral das mensagens para o tratamento da classe de apresentação. `app/docs/BACKLOG.md:2520`, `app/chamados/services/materializacao.py:948-976`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:226-230`.

A validação e seus avisos pertencem também à O38. A reabertura que conserva respostas e cobra exclusivamente pendentes pertence à REABRIR-QUESTIONARIO-DESTRUTIVO. `app/docs/BACKLOG.md:1499,3331`.

Para medir B4, carregar as disputas pelo montador real, obter os itens da explicação e o desenlace correspondente, contar perguntas e colaboradores únicos nos itens elegíveis à contagem sem prova cujo juiz de resposta retorna falso. Separar vias, competência, disputas com C7 favorável e ocorrência no HTML. `app/chamados/services/fio.py:558-573`, `app/chamados/services/desenlace.py:63-80`, `app/chamados/juizes.py:1749-1758`. Incidência [nao verificado].

## 20/12 12:31 · sessao 2a46c219f491 · - · - · origem=Ronald (tmux)

**B3 confirmado.** O memo do C6 conserva o resultado de vitalidade. A procura pelo toque administrativo conserva somente resultados positivos. A chamada suplementar ao C20 acrescentada pela volta 3, para cada pergunta de dia trancado sem toque, repete de duas a cinco consultas. É regressão criada pela volta, bloqueante pelo PRINCÍPIO. `app/chamados/models.py:3714-3722`, `app/chamados/juizes.py:968-981,1111-1118,1382-1418,1450-1507,1603-1610`, `app/chamados/services/explicador.py:105-124`, `CLAUDE.md:162-167`.

O teste atual usa duas perguntas validadas e passa ao largo dessas chamadas. O RED deve comparar o custo da mesma fotografia com uma e várias perguntas mudas e respondidas, trancadas e sem toque, com e sem célula e chamado vinculados. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`.

**B5 confirmado.** O materializador pode plantar pelo motivo, registrar pendência de conferência e vincular uma batida viva. O explicador retorna antecipadamente dizendo que não plantou, deixando o resumo sem a prova que o juiz poderia fornecer. `app/chamados/services/materializacao.py:729-744,1554-1562,1746-1750,2191-2250`, `app/chamados/juizes.py:816-821`, `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:67-80`.

A mensagem da pendência preexiste na main. A contagem como falta de prova nasceu com a obra. A segunda é bug no caminho da fatia pelo gesto real de abrir o modal após validar. A volta 4 acrescenta somente a declaração estrutural do leitor C20. `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:67-80`, `app/chamados/services/acoes_disputa.py:13-21`, `app/chamados/services/validacao.py:827-841`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379`, anexos x_3 e x_5.

O RED deve validar a resposta de 13:00 sem régua, exigir a batida vinculada viva e a prova do juiz, conservar a pendência e conferir que a mensagem reconhece tanto a batida quanto a conferência necessária. O teste existente verifica o fallback e a pendência através do derivador. `app/chamados/tests/test_hx_tipo_pelo_marco.py:125-136`.

**Medida faltante.** Para B3, contar perguntas e colaboradores distintos que chegam ao explicador pelas cascas administrativas, com estado efetivo pendente/respondida, C6 falso e C20 verdadeiro. Comparar as consultas dos renders equivalentes. Para B5, selecionar itens efetivamente apresentados como `pendencia_admin`, consultar o juiz detalhado, identificar testemunhas em `RAMOS_COM_BATIDA` e discriminar as disputas com C7 favorável, pois estas entram na contagem equivocada. Agrupar ambos por competência e deduplicar perguntas repetidas em cartões. `app/chamados/services/fio.py:558-573,697-706`, `app/chamados/services/explicador.py:174-233`, `app/chamados/juizes.py:752,1096-1118,1203-1222`, `app/chamados/services/desenlace.py:63-80`. Resultado da medida [nao verificado].

## 20/12 12:27 · sessao 06ae6a62d352 · ORFAS-VOLTOU · sonda · origem=Code

RESUMO: abre | proximo: RED da entrega administrativa das respostas vivas sem formulario proprio | onde: app/chamados/services/fio.py:260

## 1. O contador continua subindo

As referências aos anexos e ao DADO RASPADO usam as linhas do texto fornecido na solicitação, contadas a partir de `sonda_leitura`.

| Medida | 18/12 | Hoje | Variação | Fonte |
|---|---:|---:|---:|---|
| Universo | 4.758 | 4.930 | **+172** | x_2:4; DADO RASPADO:4 |
| Colaboradores | 215 | 222 | +7 | mesmas fontes |
| Disputas | 215 | 222 | +7 | mesmas fontes |
| Respondidas | 353 | 373 | +20 | x_2:7; DADO RASPADO:7 |
| Validadas | 4 | 4 | 0 | mesmas fontes |
| Mudas vivas | 4.011 | 4.163 | +152 | x_2:11; DADO RASPADO:11 |
| Mudas mortas | 394 | 394 | 0 | mesmas fontes |
| Respondidas vivas | 349 | 369 | +20 | mesmas fontes |
| Pais abertos | 150 | 156 | +6 | x_2:13; DADO RASPADO:13 |
| Pais em análise | 21 | 21 | 0 | mesmas fontes |
| `sem_pai` | 44 | 45 | +1 | mesmas fontes |

| Motivo | 18/12 | Hoje | Crescimento |
|---|---:|---:|---:|
| `saida_sem_entrada` | 1.273 | 1.334 | +61 |
| `intervalo_volta` | 1.232 | 1.263 | +31 |
| `intervalo_saida` | 1.202 | 1.234 | +32 |
| `orfao_14h` | 1.051 | 1.099 | +48 |

Fonte: x_2:6; DADO RASPADO:6.

O crescimento está nos fatos de novembro (+1) e dezembro (+171). Entre as respondidas, `indefinida` caiu de 209 para 197 e `furo` subiu de 99 para 131. Fonte: x_2:5,8; DADO RASPADO:5,8.

**O universo cresceu 3,6%.** Das órfãs atuais, 174 nasceram desde o pouso da fatia 2, envolvendo 38 colaboradores. Quantos colab-dias distintos representam e quais perguntas antigas saíram do universo estão [nao verificado]. DADO RASPADO:63. [nao verificado]

O contador mede perguntas dos quatro motivos, sem FK de destino, em disputa aberta e sem carimbo de materialização. A vitalidade é julgada separadamente. `app/chamados/reconciliador.py:1951–1972`.

O rótulo `sem_pai` merece cuidado. `chamado_pai_da_defesa_1` devolve `None` tanto na ausência do pai quanto quando ele está encerrado. A distribuição real dos 45 entre essas situações está [nao verificado]. `app/chamados/services/disputa_emissao.py:2243–2248`.

### Caso de origem

| Pergunta | Resposta do corte | Estado hoje | Destino |
|---|---|---|---|
| 72012 | 08:00 | Respondida, sem validação | Nulo |
| 72013 | 12:00 | Respondida, sem validação | Nulo |
| 72014 | 13:00 | Respondida, sem validação | Nulo |
| 72015 | 17:00 | Respondida, sem validação | Nulo |

As quatro continuam na disputa 8979, aberta, com pai 45261 aberto e veredito `furo`. Fonte: x_1; x_2:16–19; DADO RASPADO:16–19.

A medida nominal de 18/12 já demonstrava formulário de validação disponível para as quatro, na competência aberta. O acesso hoje e a execução efetiva do POST permanecem [nao verificado]. x_4:3–6.

## 2. Estado dos três objetivos do corte

| Objetivo de `app/docs/CORTES.md:774` | Estado comprovado |
|---|---|
| **1. Estancar o nascimento** | **Falta.** O escritor ainda aceita destino nulo e o emissor tenta reatar depois do INSERT. `app/chamados/models.py:3674–3700`; `app/chamados/services/disputa_emissao.py:480–521`. |
| **2. Destinar o estoque** | **Parcial.** Existem validação administrativa, encerramento por absolvição, encerramento pela lâmpada e lista administrativa. A cobertura integral está pendente. `app/chamados/services/fio.py:405–445,845–882`; `app/chamados/reconciliador.py:680–760,1372–1426`; `app/chamados/services/vigia_fio.py:202–278`. |
| **3. Pai e disputa com um estado** | **Falta.** Há C7 e tratamento nos dois sentidos, porém os receivers admitem recusa e falha independente. `app/chamados/models.py:2137–2146`; `app/chamados/signals.py:20–55,97–128`. |

**Fatia 1.** A porta nominal já existia. `chamado_que_lista` apresenta a pergunta sem destino no cartão do pai, e o POST confere essa mesma âncora. Há teste de materialização sem destino. `app/chamados/services/fio.py:98–118,845–882`; `app/chamados/tests/test_materializar_sem_destino.py:36–45`.

A correção mais abrangente proposta em x_3 continua faltando no produtor dos cartões. `_carga_disputas_do_fio` inclui apenas as disputas abertas eleitas no corpo do fio. Uma concorrente aberta pode ficar de fora. `app/chamados/services/fio.py:260–276,324–349`.

**Fatia 2.** Comprovada na cópia e registrada como no ar desde 19/12 às 02:33. A trilha grava `destino_no_nascimento` e o resultado da tentativa imediata. A sonda encontrou zero nascimento sem o campo. `app/docs/BACKLOG.md:2261`; `app/chamados/models.py:3692–3696`; `app/chamados/services/disputa_emissao.py:490–519`; DADO RASPADO:20.

**Vigia.** O produtor da contagem existe. A publicação no ESTADO e RELATO continua registrada na obra própria `VIGIA-ORFAS-NO-ESTADO`. `app/chamados/management/commands/reconciliar_chamados.py:113–114,132–133`; `app/docs/BACKLOG.md:2206`.

PRONTO do corte ainda vermelho pela subida do contador. DIFF de dinheiro e smoke atual das quatro respostas [nao verificado]. `app/docs/CORTES.md:775`.

## 3. Nascimentos sem destino

Dos 961 nascimentos, 474 tiveram destino inicialmente nulo, equivalentes a 49,3%. A decomposição abaixo usa a trilha da fatia 2. DADO RASPADO:20–62.

### 3.1. Grupo que segue pela pergunta de escolha ou cadastro

| Motivo | Perguntas | Pessoas distintas por motivo | Ramo |
|---|---:|---|---|
| `batida_fora_escala_grave` | 165 | Pelo menos 69 | Escolha |
| `foto_ausente` | 99 | Pelo menos 59 | Escolha |
| `sem_posto` | 3 | Pelo menos 1 | Posto |
| `device_comprometido` | 3 | Pelo menos 2 | Escolha |
| **Total** | **270** | União [nao verificado] | `nao_tentou` |

Fontes: DADO RASPADO:21–62; `app/chamados/catalogo/perguntas.py:36–40,82–110`.

Esses motivos ficam fora dos dois conjuntos que derivam destino. `_ch_dest` começa nulo e a emissão pode chegar a `abrir` ou `abrir_conversa`. O reate imediato é restrito aos quatro motivos do dia. `app/chamados/models.py:4617,4660–4661`; `app/chamados/services/disputa_emissao.py:414–479,490`.

A escolha possui tratamento próprio no materializador. Pergunta viva, muda e em disputa aberta aparece no app, inclusive sem destino. Uma resposta pode chegar ao admin pelo cartão do pai. `app/chamados/services/materializacao.py:2184–2195`; `app/chamados/services/pergunta_no_app.py:44–80,106–119`; `app/chamados/services/fio.py:98–118,380–386`.

Dos 270, 191 estão em `concorde`, 37 em `fato_sem_previsao`, 33 em `furo`, 3 em `cobrado`, 2 em `discordante`, 2 em `cobranca_indevida` e 2 sem veredito. DADO RASPADO:21–62.

Esses vereditos sozinhos são insuficientes para decidir a cobrança. C6 também lê resposta, tranca, decisão humana, teto e testemunha. Quantas dessas 270 têm efetivamente app, validação ou lista está [nao verificado]. `app/chamados/juizes.py:1595–1688`.

### 3.2. Grupo dos quatro motivos do vigia

| Motivo | Recusou e segue sem destino | Ligou | Recusou com destino | Encerrou | Total |
|---|---:|---:|---:|---:|---:|
| `saida_sem_entrada` | 71 | 2 | 1 | 2 | 76 |
| `orfao_14h` | 47 | 5 | 0 | 0 | 52 |
| `intervalo_saida` | 34 | 5 | 1 | 0 | 40 |
| `intervalo_volta` | 32 | 4 | 0 | 0 | 36 |
| **Total** | **184** | **16** | **2** | **2** | **204** |

Fonte: DADO RASPADO:21–62.

- **Saída sem entrada e órfão 14h.** Passam pelo derivador obrigatório dos motivos que precisam de chamado de destino. `app/chamados/services/disputa_emissao.py:435–449`.
- **Intervalos.** Deduplicam pelo dia e também pedem a resolvedora ao derivador. `app/chamados/services/disputa_emissao.py:416–434`.
- **Recusou e segue sem destino.** Nasce primeiro, depois o reate percorre derivação, histórico, C1 e C2. As recusas deixam a pergunta gravada. A primeira guarda que recusou em cada ocorrência está [nao verificado]. `app/chamados/services/disputa_emissao.py:471–521`; `app/chamados/reconciliador.py:1999–2111`.
- **Ligou.** O tratamento imediato conseguiu registrar destino. `app/chamados/services/disputa_emissao.py:497–519`.
- **Encerrou.** Existe o ramo C1 que carimba sem costurar, com teste específico do resultado. `app/chamados/tests/test_emissao_reata_orfa.py:197–217`.
- **Recusou com destino.** A trilha registra retorno e destino separadamente. O caminho exato que produziu as duas ocorrências está [nao verificado]. `app/chamados/services/disputa_emissao.py:513–519`.

As 184 recusadas que seguiram sem destino se distribuem assim.

| Veredito | Quantidade | Destinação já escrita |
|---|---:|---|
| `indefinida` | 92 | App se exigível e viva. Lista quando houver assinatura administrativa aplicável. |
| `furo` | 76 | Cobrança do marco devido, preservando pergunta de intervalo. |
| `concorde` | 7 | Encerramento quando o próprio fato estiver resolvido. Resposta viva pode ainda exigir validação. |
| `discordante` | 9 | Destinação pelo dono da divergência. |

Fontes: DADO RASPADO:21–62; `app/docs/LEIS.md:83,122,124,151`; `app/chamados/juizes.py:1619–1665`; `app/chamados/services/tarefa_do_dia.py:307–350`.

A maior classe isolada é `saida_sem_entrada`, recusou, `indefinida`, com 41 perguntas de 30 pessoas. Dias distintos e pessoas realmente sem qualquer porta [nao verificado]. DADO RASPADO:23.

### 3.3. Menor mudança admissível na origem

O ponto de escrita é `PerguntaDisputa._nascer`, sob a trava do colaborador e antes de `save(force_insert=True)`. O retorno regular de recusa já existe e é propagado pelo emissor. `app/chamados/models.py:3455–3469,3488–3506,3674–3685`; `app/chamados/services/disputa_emissao.py:480–483,767–778`.

O recorte mínimo é a pergunta nova dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, com recusa somente quando a autoridade existente comprovar a dispensa da cobrança ou a sua destinação legítima por outra porta. Preservar o contrato da conversa, da declaração e das perguntas de escolha. `app/chamados/models.py:3443–3451,4660–4661`; `app/chamados/services/declaracao_texto.py:403–406`; `app/docs/LEIS.md:83,122,124,151`.

Há um caso concreto para o primeiro RED. O teste atual exige que o veto `FURO_PRE_ADOCAO` impeça o chamado, mas ainda conserve a pergunta órfã. A regra de cobrança já está decidida pela origem. `app/chamados/tests/test_emissao_reata_orfa.py:183–195`; `app/chamados/reconciliador.py:998–1114`.

**Uma guarda universal `chamado_destino is None` seria incorreta.** Ela alcançaria as escolhas e poderia eliminar a cobrança exigível que hoje chega pelo app. Também retiraria o insumo de publicação da C11. `app/chamados/services/pergunta_no_app.py:44–80,106–119`; `app/chamados/services/tarefa_do_dia.py:347–350`; `app/escala/services/cadastro_realidade.py:549–599`.

A menor mudança deve reutilizar os vetos existentes cuja resposta já autoriza recusar o nascimento. Para as demais recusas de C2, falta demonstrar o destino que sobra. O retorno falso do reate, isoladamente, não fornece essa prova. `app/chamados/reconciliador.py:1999–2095`; `app/docs/CORTES.md:776`.

## 4. ENTRADA-DE-OBRA das fatias restantes

Aplicam-se as três perguntas de `CLAUDE.md:233–239` e a quarta, vigente pelo corte de `app/docs/CORTES.md:855`. A unidade da medida é pessoa e colab-dia afetados pela classe.

| Fatia | Já faz? | Quanto afeta | Cabe na origem? | Depende de juiz em obra? | Decisão |
|---|---|---|---|---|---|
| Entrega nominal 72012–72015 | Sim, formulário comprovado em 18/12. | 1 pessoa, 1 dia. | Porta existente. | O38 se houver problema na efetiva validação. | **Não abre isoladamente.** Smoke pelo pai 45261. |
| Entrega das respondidas vivas sem formulário próprio | Parcial. | 66 perguntas, 20 pessoas, 31 dias na competência aberta, em 18/12. | Sim, produtor administrativo do fio. | Independente para corrigir seleção de cartões. O38 possui a validação e o seu resultado. | **Abre a fatia de entrega**, começando pelo RED do leitor. |
| Estancar o nascimento | Parcial. | 174 perguntas novas no universo atual, 38 pessoas. Dias e incidência específica da ausência de porta [nao verificado]. | Sim, escritor único. | DIA se alterar identidade do dia. Q-VIVAS se alterar julgamento de vitalidade. | Continua pendente sob o corte atual. Falta estratificar a recusa admissível antes de liberar a guarda geral. |
| Encerrar mudas já resolvidas | Sim, há consumidores próprios. | No residual aberto, 54 perguntas de 13 pessoas e 28 dias. Nenhuma reconhecida pelos leitores de absolvição ou encerramento pela lâmpada. | Consumidores existentes. | Q-VIVAS, ABSOLVIDA e DIA. | **Não abre encerramento em massa.** |
| Resíduo mudo, trancado e sem lista | Parcial. | 52 perguntas, 12 pessoas, 27 dias na competência aberta. | Lista administrativa existente, quando o dono reconhecido permitir. | Juiz do dono e tranca. | Entregar o residual ao admin/DP pela porta cabível. Classe estrutural específica [nao verificado]. |
| Pai e disputa | Parcial. | 45 `sem_pai`. Quantos efetivamente inconsistentes e seus dias [nao verificado]. | Sim, agregado da disputa. | RAIZ-DA-DISPUTA e REABRIR. | **Fatia da dona RAIZ-DA-DISPUTA.** |

Fontes por linha:

- Nominal e entrega residual: x_4:3–6,30,33,41–44,51–56; `app/chamados/services/fio.py:260–276,405–445`; `app/docs/BACKLOG.md:1499`.
- Nascimento: DADO RASPADO:63; `app/chamados/models.py:3476–3700`; `app/docs/BACKLOG.md:1722,1929`.
- Mudas e lista: x_4:16–30,37–40; `app/chamados/reconciliador.py:829,1372–1426`; `app/chamados/services/vigia_fio.py:202–278`; `app/docs/BACKLOG.md:2741`.
- Pai: DADO RASPADO:13; `app/chamados/signals.py:20–55,97–128`; `app/docs/BACKLOG.md:2620,3331`.

A medida das 66 justifica investigar e corrigir a classe sem entrega própria. A atribuição das 66 especificamente ao filtro da disputa eleita permanece [nao verificado]. O RED deve comprovar o defeito concreto antes da alteração, preservando as recusas legítimas de validação. `CLAUDE.md:22–25`; `app/chamados/services/fio.py:260–276,380–386`.

### Saída dos demais restos

- **4.071 no app**, 157 pessoas e 1.279 dias. Prosseguem pela cobrança existente.
- **188 com validação**, 22 pessoas e 69 dias. Prosseguem pela validação administrativa.
- **39 respondidas sem porta própria em competência exportada**, até oito pessoas pela soma dos grupos, seguem para apreciação do DP pela regra da competência. Valor exportado indevidamente [nao verificado].
- **335 mudas em competência exportada sem lista**, 57 pessoas e 190 dias. Lista ao DP para exame do passivo. A prova de fato resolvido continua faltando.
- **84 instantes sem texto**, dos quais 82 em competência entregue, 10 pessoas e 38 dias, e duas perguntas de uma pessoa e um dia com porta L-130 admissível. A L-130 já determina o tratamento do estoque.

Fontes: x_4:7–15,31–36; `app/docs/LEIS.md:124,153,160–161`.

## 5. Brief da fatia que abre

**Unidade** — resposta viva em competência aberta, sem formulário administrativo próprio, preservando sua identidade e a autoridade de validação. `app/docs/CORTES.md:773–776`; `app/chamados/services/fio.py:380–445`.

**Padrão** — Single Source of Truth para a leitura e Single Writer Principle para a validação. `app/docs/GLOSSARIO.md:11–12`.

### Arquivos, leitores e escritores

| Papel | Endereço |
|---|---|
| Eleição do cabeçalho e carga do corpo | `app/chamados/services/fio.py:260–276,298–358` |
| Âncora única da pergunta | `app/chamados/services/fio.py:98–118` |
| Guarda e leitor do formulário disponível | `app/chamados/services/fio.py:380–445` |
| Formulário existente | `app/templates/chamados/partials/modal_fio.html:285–322` |
| Detalhe local | `app/chamados/views.py:516–535`; `app/templates/chamados/partials/_pergunta_card.html:54–108` |
| Fio completo | `app/chamados/views.py:694–732` |
| POST administrativo | `app/chamados/services/fio.py:845–882` |
| Escritor da validação | `app/chamados/services/validacao.py:705–842` |
| Escritor da materialização | `app/chamados/services/materializacao.py:2098–2236` |

O menor recorte de código proposto é fazer o corpo administrativo receber as respostas vivas das disputas concorrentes que pertencem à âncora correta, reutilizando o formulário e o POST existentes. `app/chamados/services/fio.py:260–276,331–349,380–386,845–882`.

### Casos RED e mutantes

| Caso RED | Resposta da regra | Mutante que deve morrer |
|---|---|---|
| Quatro perguntas do caso de origem no pai vivo | As quatro aparecem e oferecem validação quando admissíveis. `app/docs/CORTES.md:773` | Excluir perguntas de destino nulo. |
| Duas disputas abertas sob o mesmo pai, respostas em ambas | O administrador alcança cada resposta viva pela sua identidade e âncora. `app/chamados/services/fio.py:98–118,260–276` | Restaurar o filtro exclusivo pela disputa eleita. |
| Cartão de outro chamado ou colaborador | POST recusado. `app/chamados/services/fio.py:858–882` | Retirar a conferência da âncora. |
| Pergunta morta, bloqueada ou já validada | A guarda existente impede validação indevida. `app/chamados/services/fio.py:380–386,430–443` | Liberar todo formulário com resposta. |
| Acesso ao GET sem decisão humana | Nenhuma batida materializada. `app/docs/CORTES.md:776` | Invocar materialização pela exposição do cartão. |
| Validação legítima das horas, inclusive o par do intervalo | Passa pelo escritor existente e respeita a guarda do par. `app/chamados/services/validacao.py:657–705,827–842` | Plantar uma metade indevidamente ou contornar a validação. |

Bases existentes: `app/chamados/tests/test_validar_pergunta_listada.py:75–83,145–175`; `app/chamados/tests/test_materializar_sem_destino.py:36–45`.

### REDs necessários para a fatia posterior do nascimento

| Caso | Resultado exigido |
|---|---|
| Veto legítimo de pré-adoção | Recusa regular quando a regra dispensa a cobrança. `app/chamados/tests/test_emissao_reata_orfa.py:183–195`. |
| Chamado admissível do mesmo fato | Pergunta nova com destino correto. `app/chamados/tests/test_emissao_reata_orfa.py:111–127`. |
| Furo exclusivamente de intervalo | Cobrança do colaborador preservada e dia pagável. `app/docs/LEIS.md:83`. |
| Escolha e conversa legítimas | Preservar nascimento e acesso existentes. `app/chamados/models.py:3443–3451`; `app/chamados/catalogo/perguntas.py:82–110`. |
| Fato repetido ou resposta anterior | Reuso canônico e preservação da resposta. `app/chamados/models.py:3560–3666`; `app/docs/LEIS.md:153`. |
| Recusa de todos os filhos da emissão | Sem disputa vazia. Batida de origem preservada. `app/chamados/services/disputa_emissao.py:767–778`; `app/api/views.py:757`; `app/ponto/services/triagem_batida.py:747`. |

Mutantes obrigatórios do nascimento: recusar toda FK nula, ignorar o veto, retirar a guarda de identidade, descartar o retorno da recusa e liberar push para filho recusado. O contrato de emissão e sua trilha são as testemunhas. `app/chamados/services/disputa_emissao.py:480–519,767–782`; `app/chamados/models.py:3674–3700`.

### Cruzamento com obras vivas

| Obra | Arquivos ou autoridade compartilhada | Encaixe |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | `models.py`, `disputa_emissao.py`, juiz de `ponto/turnos.py:3027` | Toda mudança de identidade do dia pertence à DIA. `app/docs/BACKLOG.md:1929`; `app/docs/CORTES.md:779–782`. |
| REABRIR-QUESTIONARIO-DESTRUTIVO | `models.py`, `disputa_emissao.py:1801,1987` | Preservação de resposta, reabertura e recobrança na porta da família chamado. `app/docs/BACKLOG.md:3331`. |
| Q-VIVAS | `raiox.py:65–89`, `cobranca.py:221–237`, `janela_colab.py:63`, `veredito_celula.py:204–209` | Mudança de julgamento da vitalidade vai à dona. O escritor do veredito já refina candidatas pelo C6. `app/docs/BACKLOG.md:1722`. |
| O38 | `fio.py`, `validacao.py:705` | Motivo da validação sem batida e retorno administrativo pertencem à O38. `app/docs/BACKLOG.md:1499`. |
| ABSOLVIDA-PELA-FOLGA | `fio.py:1313`, identidade do fato e consumidor de absolvição | Absolvição pelo dia errado pertence à ABSOLVIDA. `app/docs/BACKLOG.md:2741`. |
| RAIZ-DA-DISPUTA | `models.py:2137–2148`, `signals.py`, `disputa_emissao.py` | Agregado, fechamento consistente e disputa vazia. `app/docs/BACKLOG.md:2620`. |

A certificação inclui RED pela porta real, mutantes e DIFF dos dias que mudarem antes do pouso. Nenhum juiz novo é necessário para a fatia de entrega administrativa. `CLAUDE.md:22–29,17

[truncado em 20000 de 20608 caracteres]

## 20/12 12:27 · sessao ee30c4932d2b · ROTULO-APLICADA-SEM-BATIDA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir a apresentação integral do encerramento, a promessa da Pauta e o custo da leitura da tranca | onde: app/chamados/services/explicador.py:105

## Achados bloqueantes

### B1 — BLOQUEIA — O resumo e a área de ação do modal ainda se contradizem

Contraexemplo concreto. Uma disputa aberta contém uma pergunta muda de dia trancado, exatamente como a fixture de `test_RED_muda_trancada_encerrada_no_cartao_e_no_modal`. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347`

- O explicador informa encerramento sem resposta e «Nada a fazer». `app/chamados/services/explicador.py:105-113`
- O carregador inclui as perguntas da disputa aberta na área de ação, inclusive as mortas pelo C6. `app/chamados/services/fio.py:330-347`
- Essa área continua exibindo «Aguardando resposta do colaborador». `app/templates/chamados/partials/modal_fio.html:356-358`

O RED procura a ausência de `Aguardando o COLABORADOR`, frase da gaveta. A frase contraditória da área de ação tem outra grafia e escapa à asserção. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:347`

Na respondida de dia trancado há outra manifestação da contradição. A gaveta declara encerramento, enquanto a área de ação pode oferecer Validar e Rejeitar. A guarda do formulário admite, por exemplo, uma escolha respondida sem validação e sem pendência administrativa. `app/chamados/services/explicador.py:117-124`, `app/chamados/services/fio.py:380-386`, `app/templates/chamados/partials/modal_fio.html:285-338`

### B2 — BLOQUEIA — A entrega à Pauta do DP não está garantida

Contraexemplo concreto. Uma disputa tem uma pergunta respondida de 29/09 e outra viva de 22/10, ambas no mesmo chamado-container. Tranca-se a competência 10, com corte no dia 21.

O explicador promete que a primeira resposta vai para a Pauta. Contudo, a competência do chamado segue o fato mais recente e a segunda pergunta impede o fechamento da disputa. Sem outros chamados ou disputas a encerrar, `acoes=0` e o processo de publicação retorna antes de escrever a Pauta. `app/chamados/services/explicador.py:119-124`, `app/chamados/juizes.py:2642-2677`, `app/chamados/services/competencia_trancada.py:101-110,174-193,305-312`

Há ainda duas saídas adicionais sem publicação da resposta individual:

- Pauta anterior ainda viva para a competência: devolve seu ID sem atualizar o conteúdo.
- Ausência de superusuário ativo para assinar: retorna `None`.

`app/chamados/services/competencia_trancada.py:241-261`

O teste novo confere a promessa textual e a liberação pelo C7. Ele cria diretamente `PeriodoFechado` e nunca exige a Pauta correspondente. O teste antigo que efetivamente verifica a publicação cobre o caso favorável. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:83-86,421-454`, `app/chamados/tests/test_competencia_trancada.py:140-162`

### B3 — BLOQUEIA — A volta 3 acrescenta consultas por pergunta trancada no render

O memo do C6 guarda o resultado de vitalidade. O resultado negativo da procura por toque administrativo tem outra política de memoização e é consultado novamente. `app/chamados/juizes.py:968-981,1382-1418`

O explicador acrescentou uma chamada avulsa ao C20 tanto na muda encerrada quanto na respondida. Cada pergunta trancada sem toque administrativo pode pagar novamente de duas a cinco consultas da trilha e dos respectivos vínculos. `app/chamados/services/explicador.py:107-123`, `app/chamados/juizes.py:1111-1118,1450-1507`

O teste de cinco consultas usa duas perguntas já validadas. Portanto, passa ao largo dos ramos novos que consultam a tranca. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`, `app/chamados/models.py:3714-3722`

### B4 — BLOQUEIA — Pergunta carimbada sem resposta continua entrando na categoria «desta resposta»

Contraexemplo concreto. A calibração da âncora retrata uma pergunta muda de âncora enquanto a disputa conserva outro motivo. O produtor real chama `remover_motivo`, que grava `VIA_MOTIVO_RETRATADO` e preserva o texto vazio. A existência dessa classe é coberta pelo teste da calibração. `app/escala/signals.py:168-182`, `app/chamados/models.py:2540-2569,3974-3984`, `app/escala/tests/test_signal_ancora.py:38-41,61-73`

A pergunta carimbada entra em `RESOLVIDA`, passa pelo ramo verdadeiro de identidade, recebe `prova_batida=False` e acaba contabilizada como «sem prova de batida desta resposta». Nenhuma resposta existiu. `app/chamados/models.py:3718-3722`, `app/chamados/juizes.py:776-789`, `app/chamados/services/explicador.py:139-155`, `app/chamados/services/desenlace.py:72-80`

A cura da volta 3 alcança a muda sem carimbo. Falta contemplar o encerramento carimbado sem resposta.

### B5 — BLOQUEIA — A pendência administrativa pode ocultar uma batida comprovável

Contraexemplo concreto. Uma resposta de 13:00 sem régua identificável planta pelo motivo e acende a pendência de conferência do tipo. Esse comportamento tem produtor e teste próprios. `app/chamados/tests/test_hx_tipo_pelo_marco.py:124-136`, `app/chamados/services/materializacao.py:729-744,1554-1562,1684-1694,1746-1750`

O explicador retorna antecipadamente `pendencia_admin`, com a mensagem de que o sistema não plantou a batida, antes de consultar o juiz de materialização. Se C7 permite fechar, esse item entra em «sem prova de batida desta resposta», mesmo quando a batida está presente e pode ser identificada pelo juiz. `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:67-80`, `app/chamados/juizes.py:816-821`

A mensagem precisa preservar simultaneamente a existência da batida e a pendência de conferência.

## Achados de fila

| Achado | Contraexemplo concreto |
|---|---|
| **F1 — FILA — Escolha com motivo genérico** | Uma confirmação de presença legítima aparece como «Encerrada: encerrada sem prova de batida desta resposta». O motivo poderia explicar que a escolha resolve por decisão. `app/chamados/catalogo/perguntas.py:87-98`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:293-308` |
| **F2 — FILA — Repetição entre cartões** | Uma disputa com container A e destino B fornece a mesma explicação aos dois cartões. Ambos exibem o item encerrado sem prova. `app/chamados/services/fio.py:161-182,319-349,558-573` |
| **F3 — FILA — Contagem positiva omitida** | Uma batida comprovada, uma recusa e uma resolução por outra via resultam numa frase que enumera a recusa e a outra via. A batida comprovada fica sem contagem visível pela condição da linha 77. `app/chamados/services/desenlace.py:74-94`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:258-277` |
| **F4 — FILA — Registro documental incompleto** | O registro C20 enumera seus leitores e omite o explicador, o Resolver e o leitor em lote do calendário. `app/core/juizes.py:159-164`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:379-384` |

A incidência desses casos no acervo de produção está [nao verificado].

## 1. Ramos verdadeiros do juiz

| Ramo | Testemunha de batida viva desta resposta | Fundamento |
|---|---|---|
| `slot` | Sim, pelo slot | Colaborador, tipo, janela e ausência de retratação. `app/chamados/juizes.py:241-253,887-890` |
| `slot_vinculada` | Sim, pelo vínculo e horário | Batida vinculada, viva e na janela. `app/chamados/juizes.py:256-287,816-821` |
| `lampada_espelho` | Sim, pelo vínculo com a luz | Instantes e tipos das lâmpadas correspondem às batidas vinculadas vivas. `app/chamados/juizes.py:825-842` |
| `escolha_carimbo` | Dispensada | Carimbo da escolha. `app/chamados/juizes.py:803-806` |
| `via_identidade_ou_sem_dia` | Indeterminada | Via de resolução. `app/chamados/juizes.py:776-789` |
| `via_fora_da_janela` | Indeterminada | Via e horizonte temporal. `app/chamados/juizes.py:790-791` |
| `via_lei_sem_acusacao_ou_indisponivel` | Indeterminada | Via aceita após consulta à lei ou indisponibilidade dela. `app/chamados/juizes.py:792-802` |
| `destino_encerrado` | Indeterminada | Chamado-destino encerrado. `app/chamados/juizes.py:859-871` |
| `turno_saida` | Completude do turno | Turnos do dia fechados. `app/chamados/juizes.py:437-461,893-894` |
| `retratacao_com_trilha` | Indeterminada | Ato de auditoria. `app/chamados/juizes.py:294-305,744-748` |

**A constante está correta para classificar a testemunha retornada.** Os quatro retornos indiretos por `_materializacao_por_retratacao` também foram contemplados. `app/chamados/juizes.py:752,812,872,891,895`

O alcance é a prova fornecida pelo juiz. O ramo `slot` admite reaproveitamento de batida existente. O ramo `slot_vinculada` confere vínculo e instante. Uma via de identidade pode coexistir com batida viva, como prova o teste de retratação do motivo. `app/chamados/juizes.py:241-287`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-256`

## 2. Leitores

| Leitor | Consumo |
|---|---|
| Explicador Python | Veredito, ramo, tranca, vitalidade e estados de recusa. `app/chamados/services/explicador.py:98-171` |
| Desenlace | Estado e indicadores dos itens. `app/chamados/services/desenlace.py:67-106` |
| Fio | Explicação por disputa, testemunha e guarda de validação. `app/chamados/services/fio.py:362-386,558-599,661-667` |
| Materializador | Estados da testemunha, incluindo espera e paridade. `app/chamados/services/materializacao.py:360-377,830-838` |
| Calendário | `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126-133` |
| Templates | Frase do desenlace, estado de aplicação e detalhes dos itens. `app/templates/chamados/partials/modal_fio.html:118-121,237-283,477-489`, `app/templates/chamados/partials/_pergunta_card.html:47-48` |
| JavaScript | Recebe e insere o HTML. `app/templates/chamados/painel_gestao.html:556-564` |
| API do colaborador | Serializa pergunta, resposta e rótulo próprios. `app/api/views.py:1127-1152,2485-2497` |
| App web do colaborador | Chama o montador com o explicador desativado. `app/chamados/views.py:601-604`, `app/chamados/services/fio.py:448,556-558` |

Entre os consumidores internos examinados, nenhuma comparação depende do antigo estado `aplicada` ou da frase literal do resumo. As ocorrências homônimas no intake e na IA pertencem a outros atos. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`

Consumidores externos por API, e-mail e aplicativos nativos [nao verificado].

## 3. Matriz do resumo

Considerando chamado vivo, C7 favorável e ausência da precedência de filhos vivos. `app/chamados/services/desenlace.py:48-63`

| Combinação | Resultado |
|---|---|
| Tudo com prova | Tudo validado e gravado. `:102-104` |
| Batida e outra via | Tudo resolvido: N com batida no espelho e M sem prova de batida desta resposta (motivo por pergunta abaixo). `:77-80,98-101` |
| Somente outra via | Tudo resolvido: M sem prova de batida desta resposta (motivo por pergunta abaixo). `:79-80,98-101` |
| Recusa | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N encerrada(s) pela recusa da porta (o fato de chao prevaleceu). `:85-94` |
| Validada sem gravar | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N validada(s) e NAO gravada(s) (motivo por pergunta abaixo). `:85-94` |
| Sem itens | Nenhuma pergunta nesta disputa. `:102-104` |
| Escolha confirmada | Tudo resolvido: N sem prova de batida desta resposta (motivo por pergunta abaixo). `:79-80,98-101` |
| Muda encerrada sem carimbo | Tudo resolvido: N encerrada(s) sem resposta do colaborador (motivo por pergunta abaixo). `:81-82,98-101` |
| Respondida trancada | Tudo resolvido: N encerrada(s) com resposta para decisao na Pauta do DP (motivo por pergunta abaixo). `:83-84,98-101` |

Referências da tabela em `app/chamados/services/desenlace.py`.

Com C7 desfavorável, o desenlace usa o resumo por responsável do explicador. A precedência de filhos vivos produz «Resposta em outro cartao deste mesmo caso». `app/chamados/services/desenlace.py:57-61,105-106`, `app/chamados/services/explicador.py:206-233`

## 4. Escolha e confirmação

A frase nova é literalmente verdadeira para a escolha legítima. Seu escritor resolve deliberadamente sem criar ou remover batida, e o juiz aceita o carimbo. O problema restante é explicar a finalidade da escolha, conforme F1. `app/chamados/services/materializacao.py:1866-1885`, `app/chamados/juizes.py:803-806`

## 5. Custo antes e depois

Na fixture de materialização, a decomposição registrada é:

| Operação | Antes | Depois |
|---|---:|---:|
| Carga compartilhada | 3 | 3 |
| Pergunta data/hora provada pelo slot | 2 | 2 |
| Escolha carimbada | 0 | 0 |
| Total | 5 | 5 |

`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224`

A substituição da projeção booleana pela leitura do ramo conserva uma chamada ao mesmo juiz. `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:140-142`

Para uma disputa isolada de uma pergunta trancada, com os demais memos aquecidos e sem consulta em lote:

| Estado | Leituras da trilha antes | Depois |
|---|---:|---:|
| Muda, dia sem célula | 2 | 4 |
| Muda, dia com célula e chamado vinculado | 5 | 10 |
| Respondida, dia sem célula | 4 | 6 |
| Respondida, dia com célula e chamado vinculado | 10 | 15 |

Contagem estática das etapas do toque, incluindo a leitura de célula e chamado. O C7 também pergunta ao C20 diretamente para a respondida. `app/chamados/juizes.py:1203-1222,1382-1418,1450-1507`, `app/chamados/models.py:2127-2146`, `app/chamados/services/explicador.py:105-124`

As consultas iniciais de empresa, período e usuário de sistema dependem do estado dos memos. SQL efetivamente capturado antes/depois para esses casos [nao verificado].

## 6. RED, mutantes e testes alterados [nao verificado]

O placar fornecido registra controle de 172 testes e seis falhas no RED da volta 3. Na volta 4, registra controle de 30 testes e duas falhas no RED. `x_4_placar.txt:1-8` [nao verificado]

A correspondência entre as falhas da volta 3 e as propriedades testadas é:

| Mutante | Falhas | Mordida observável pelo nome e pela asserção do teste | [nao verificado]
|---|---:|---|
| M1 | 7 | Classificação sem prova e apresentação da recusa e do legado. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:136-154,177-198,258-292` |
| M2 | 10 | Prova positiva/negativa, retratação, escolha e custo. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:155-175,210-256,293-308` |
| M3 | 3 | Contagens exclusivas na mistura de recusa e falha. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:177-198,393-419` |
| M4 | 6 | Estado `carimbada` da testemunha. `app/chamados/tests/test_estado_aplicacao.py:72-78`, `app/chamados/tests/test_bug_par_projetado.py:1165-1173` |
| M5 | 10 | Mesmo conjunto de falhas de M2. `x_4_placar.txt:10,13` |
| M6 | 7 | Exibição dos itens encerrados na gaveta. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:258-308,333-375,442-446` |
| M7 | 1 | Prova da lâmpada vinculada. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:310-325` |
| M8 | 1 | Disputa vazia. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:327-331` |
| M9 | 6 | Mesmo conjunto do RED da volta 3. `x_4_placar.txt:8,17` |
| M10 | 4 | Itens encerrados e sua composição. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-347,367-375,393-446` |
| M11 | 4 | Tranca, destranca e distinção da espera viva. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:333-365,377-391,421-454` |
| M12 | 1 | Frase e indicador da resposta encaminhada ao DP. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:421-454` |

Os patches dos mutantes da volta 3 e as mensagens completas de falha não foram fornecidos. O motivo exato de execução de cada morte está [nao verificado].

**Volta 4, certificação estrutural aprovada.**

- RED e M12 removem a permissão necessária. A diferença de conjuntos detecta a chamada não declarada. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448`
- M13 declara `competencia_trancada`. A chamada real fica fora da lista e a interseção do papel declarado com as chamadas encontradas fica vazia. As duas asserções mordem. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-448,475-479`
- O teste R6 executa as próprias asserções de O44, justificando sua falha nos três casos. `app/ponto/tests/test_resolver_passa_na_frente.py:545-554`

**Testes alterados.** As duas ordens de validação continuam exigindo batidas, horários, vínculo com pergunta, carimbo e idempotência. O teste do passivo conserva a igualdade da fotografia e ausência de plantio indevido. `app/chamados/tests/test_bug_par_projetado.py:108-117,1150-1173,1208-1220`

As alterações de literais conservam a exigência do estado da testemunha. O dublê do resumo positivo ganhou a prova explícita, acompanhada pela contraparte legada sem prova. `app/chamados/tests/test_estado_aplicacao.py:72-78`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123`, `app/chamados/tests/test_bug_par_projetado.py:310-313`, `app/chamados/tests/test_desenlace.py:40-45`

## 7. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo identificado. C6, C7 e C20 conservam suas autoridades. `app/chamados/services/explicador.py:100-119,206` |
| Derivação paralela | A classificação de ramos usa a testemunha existente. A promessa da Pauta excede o que C20 responde, conforme B2. `app/chamados/juizes.py:752,1096-1118` |
| Import circular | Importações novas locais à função. `app/chamados/services/explicador.py:98-101` |
| Consulta por pergunta no render | **B3 confirmado.** `app/chamados/services/explicador.py:109,119` |
| Selo sem mordida | O44 morde os dois mutantes. Os REDs de apresentação, entrega e custo deixam os casos B1–B5 descobertos. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:444-479`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:210-224,333-454` |
| Órfão | Os três indicadores novos têm produtores e leitores. `app/chamados/services/explicador.py:112,121,144`, `app/chamados/services/desenlace.py:70-74`, `app/templates/chamados/partials/modal_fio.html:480` |
| Rótulo que mente para o outro lado | B4 e B5 permanecem no caminho de apresentação. `app/chamados/services/explicador.py:132-146`, `app/chamados/services/desenlace.py:72-80` |

A volta fornecida registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1` [nao verificado]

Alteração de dinheiro, exportação ou batidas pelo delta da obra não foi identificada. Efeitos efetivamente observados em produção [nao verificado].

## 8. Destino dos achados de x_9

| Achado de x_9 | Situação |
|---|---|
| B1 — Contradição da pergunta trancada | **Parcialmente corrigido.** Resumo e gaveta concordam. A área de ação mantém a espera, conforme B1 atual. `app/chamados/services/explicador.py:105-124`, `app/templates/chamados/partials/modal_fio.html:356-358,483-486` |
| F1 — Motivo genérico da escolha | Permanece em fila. `app/chamados/services/explicador.py:145-146` |
| F2 — Repetição entre cartões | Permanece em fila. `app/chamados/services/fio.py:558-573` |

## 9. Modal e as duas cascas

O GET inicial e o re-render parcial usam `com_explicacao=True` e o mesmo template. `app/chamados/views.py:924,962-979`, `app/chamados/services/fio.py:697-706,754-758`

| Estado do item | Gaveta de explicação |
|---|---|
| `sem_resposta` | Dia, pergunta e espera pelo colaborador. |
| `aguarda_validacao` | Dia, pergunta e resposta aguardando decisão. |
| `validada_sem_gravar` | Dia, pergunta, motivo, responsável e ação. |
| `pendencia_admin` | Dia, pergunta e ação. |
| `resolvida`, prova falsa ou ausente | Dia, pergunta e motivo do encerramento. |
| `resolvida`, recusa | Motivo da recusa. |
| `resolvida`, prova verdadeira e sem recusa | Ocultada na gaveta. |

`app/templates/chamados/partials/modal_fio.html:480-489`

As interpolações da gaveta usam o escape ordinário do Django. A pergunta é truncada a 60 caracteres. A execução de teste de escape com conteúdo malicioso está [nao verificado]. `app/templates/chamados/partials/modal_fio.html:479-48

[truncado em 20000 de 23078 caracteres]

## 20/12 12:26 · sessao fed929166051 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: continuar | proximo: curar a classe de cadastro anterior à trava e repetir a certificação | onde: app/chamados/reconciliador.py:1721

## 1. Veredito dos três bloqueios

**Os três procedem.** A m4 introduz uma regressão específica no outbox e amplia o alcance de duas janelas concorrentes preexistentes. A cura cabe nas portas de trava e releitura que o sistema já possui. (`app/chamados/reconciliador.py:1721`, `app/ponto/management/commands/marcar_abandono_provisorio.py:72`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`, `app/ponto/services/fechamento.py:2323`)

### BLOQUEIA 1 — Limite de HE anterior à trava

**CONFIRMADO.**

Intercalação:

1. Empresa A possui limite zero. O consumidor trava o Colaborador C e materializa C com A pelo `select_related('empresa')`. (`app/chamados/reconciliador.py:1714–1716`)
2. A fábrica trabalha com o PK de C e consulta suas próprias instâncias pelas células. A instância entregue pelo consumidor conserva A com limite zero. (`app/chamados/services/fabrica_da_celula.py:290–304`)
3. Durante a fábrica, o administrador confirma limite 15. O cadastro permite editar esse campo e o `save` grava a linha de Empresa. (`app/colaboradores/admin.py:7–19`, `app/colaboradores/models.py:172–175`)
4. O atomic da fábrica termina. A condição externa consulta A antiga, encontra zero e pula integralmente o atomic da HE. (`app/chamados/reconciliador.py:1719–1727`)
5. A baixa ocorre normalmente, sem recusa e sem tentativa adicional. (`app/chamados/reconciliador.py:1733–1741`)

**Travas do escritor.** O escritor cadastral não chama `travar_entrega`. Seu `UPDATE`, entretanto, disputa fisicamente a mesma linha de Empresa protegida pelo `SELECT FOR NO KEY UPDATE` dessa porta. A trava de Colaborador mantida pela fábrica protege outra linha. (`app/colaboradores/models.py:172–175`, `app/folha/export.py:611–618`, `app/chamados/models.py:3304`)

Portanto, adquirir Empresa e reler o cadastro antes de decidir pelo limite fecha essa janela. A m4 deixa de adquirir a trava precisamente no caso que precisa dessa releitura. (`app/chamados/reconciliador.py:1721–1725`)

### BLOQUEIA 2 — Abandono entre empresas

**CONFIRMADO.**

Intercalação:

1. O comando materializa C pertencente à empresa A, aberta, e conserva C na lista de candidatos. (`app/ponto/management/commands/marcar_abandono_provisorio.py:42`, `:72`)
2. O cadastro transfere C para B. A edição direta aceita `empresa_id` e chama `salvar_inteiro`. A transferência de posto também pode alterar a empresa pela mesma porta. (`app/colaboradores/views.py:1432`, `:1461`, `:1516–1517`)
3. O escritor trava C, confere sua situação e grava. Pode confirmar a transferência mesmo depois de o comando ter travado A, desde que C ainda esteja livre. (`app/colaboradores/services/colaborador.py:72–91`, `:152–160`, `app/ponto/management/commands/marcar_abandono_provisorio.py:77–78`)
4. O comando continua com C antigo. Mesmo que `C.empresa` seja carregada posteriormente, o identificador conservado pela instância é A. Calcula a competência e consulta K10 para A. (`app/ponto/management/commands/marcar_abandono_provisorio.py:99–100`, `app/ponto/services/fechamento.py:1983–1993`)
5. A porta da ausência recebe C antigo, utiliza seus identificadores para as travas e grava a falta vinculada ao PK de C, cuja empresa atual é B. (`app/ponto/services/ausencia.py:84–95`, `:480–486`, `:674`, `:706`)

**Travas do escritor.** A transferência toma a trava de Colaborador pela `PerguntaDisputa.trava_na_ordem`. A trava de Empresa A não impede essa transferência. (`app/colaboradores/services/colaborador.py:72–91`, `app/chamados/models.py:3304`)

Reler somente A sob a sua trava é insuficiente. É necessário travar C, reler C com sua Empresa e conferir que a Empresa efetiva foi travada anteriormente. A recusa automática de HE já demonstra essa conferência. (`app/ponto/portas/he.py:398–410`)

### BLOQUEIA 3 — Pauta com corte antigo

**CONFIRMADO.**

Intercalação:

1. O queryset da pauta materializa A com corte 21. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`)
2. O cadastro confirma corte 15 pela tela de Empresa. (`app/colaboradores/views.py:551–554`, `:575–579`, `app/colaboradores/services/estrutura.py:18–22`)
3. A pauta trava A pelo PK, descartando o resultado da consulta da trava, e lê K10 para outubro. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–105`, `app/folha/export.py:612–618`)
4. A janela é calculada pela instância anterior. Corte 21 produz 21/09–20/10. Corte 15 produz 15/09–14/10. Assim, 18/10 pertence a novembro pelo cadastro confirmado. (`app/ponto/janelas.py:22–44`, `:48–69`)
5. O predicado do beco consulta os limites recebidos. A pauta pode escrever 18/10 sob a âncora de outubro. (`app/escala/services/cadastro_realidade.py:538–542`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:117–129`, `:149–157`)

**Travas do escritor.** `atualizar_empresa` faz `save()` da Empresa. O admin também permite alterar o corte. Ambos disputam fisicamente a linha que `travar_entrega` protege. (`app/colaboradores/services/estrutura.py:18–22`, `app/colaboradores/admin.py:7–19`, `app/folha/export.py:612–613`)

Reler Empresa após adquirir essa trava fecha a janela do corte. A transferência de colaboradores exige adicionalmente a proteção de C, quando a decisão depende da sua filiação empresarial. (`app/chamados/services/trava_do_colaborador.py:103–123`, `app/ponto/portas/he.py:398–400`)

## 2. Origem e classificação pelo PRINCÍPIO (7b)

O portão considera regressão criada pela volta, corrupção silenciosa, alteração de exportada, dinheiro errado e bug provado no caminho da fatia por porta de produção. A dúvida bloqueia. (`CLAUDE.md:162–167`)

| Bloqueio | Origem demonstrável | Classificação |
|---|---|---|
| **1 — Outbox** | A m4 introduz o `select_related` antecipado e o desvio pelo limite antigo antes do segundo atomic. No lado removido de x_3, `decidir_eventos` era chamado diretamente depois da fábrica. A base já admitia mudança de limite depois da leitura feita pelo decisor, mas a janela específica durante a fábrica aumenta com a m4. `app/chamados/reconciliador.py:1716–1727`, `app/ponto/services/ponta_pequena.py:94`, `:117` | **Regressão da volta e bug no caminho da fatia.** |
| **2 — Abandono** | A sequência candidato → empresa antiga → consulta → ausência já existia na k3. O patch x_3 troca K6 por K10 naquele mesmo gesto. A m4 amplia a falha para uma B exclusivamente marcada. `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105` | **Mistura silenciosa de dado e bug no caminho da fatia.** |
| **3 — Pauta** | O lado removido de x_3 já calculava a janela pela Empresa materializada antes da escrita. A m4 acrescenta a trava, conserva a instância e amplia o universo para pagamento externo. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–118` | **Mistura silenciosa de competência e bug no caminho da fatia.** |

A comparação histórica está demonstrada entre k3 e m4 pelo patch fornecido. Uma comparação independente com o HEAD anterior à abertura da obra está [nao verificado].

Sobre dinheiro e exportada:

- B1 deixa uma decisão automática por fazer. O próprio cadastro declara que esse limite determina a necessidade de intervenção administrativa e não altera o pagamento dos minutos. (`app/colaboradores/models.py:82–89`)
- B2 nasce como falta aguardando decisão. O desconto efetivo ou a alteração de valor exportado está [nao verificado]. (`app/ponto/management/commands/marcar_abandono_provisorio.py:105–112`, `app/ponto/services/ausencia.py:173–186`)
- B3 escreve uma pauta com competência incorreta. Alteração do TXT ou do gravado financeiro por esse caminho está [nao verificado]. (`app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149–157`)

**Conclusão do portão.** Os três continuam bloqueando. O ramo de bug provado no caminho da fatia também alcança defeito preexistente que a fatia atravessa. (`CLAUDE.md:24–25`, `:162–167`)

## 3. Mesma classe do bloqueio da k3?

**Não, considerando a causa concreta que a cura precisa eliminar.** Existe uma família comum de incoerência temporal, com mecanismos distintos nos dois laudos. (`app/folha/models.py:234–270`, `app/chamados/reconciliador.py:1721`)

| Laudo | Trecho determinante |
|---|---|
| x_2, bloqueio 1 | “`anotar_vigencia` consulta novamente o banco, encontra B e anota A como não vigente.” A eleição combinava dois acervos de instantes diferentes. `app/folha/models.py:244`, `app/folha/export.py:700` |
| x_1, bloqueio 1 | “O consumidor usa o zero anteriormente carregado, pula a HE e baixa o evento.” `app/chamados/reconciliador.py:1721–1741` |
| x_1, bloqueio 2 | “A consulta K10 e a criação da ausência continuam usando essa instância.” `app/ponto/management/commands/marcar_abandono_provisorio.py:99–106` |
| x_1, bloqueio 3 | “Calcula a janela usando a mesma instância depois de adquirir a trava.” `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–117` |

A cura da k3 está presente. K6 e K10 elegem a vigência pelo próprio acervo materializado, com o desempate `(gerado_em, pk)`. Os três bloqueios da m4 sobrevivem mesmo com essa eleição correta. (`app/folha/models.py:234–270`, `app/folha/export.py:700`, `app/folha/services/competencia_paga.py:59`)

Há ainda uma distinção no gatilho literal da PARADA 3(c). Os dois `onde` fornecidos apontam para arquivos diferentes e as suítes fornecidas estão verdes. O gatilho por repetição do mesmo arquivo ou dos mesmos testes vermelhos não se configura pelas evidências dadas. (`CLAUDE.md:212–218`, primeiras linhas de x_1 e x_2) [nao verificado]

O corte **ENTRADA-E-LACO-POR-CLASSE-1912-1600** não foi localizado no `app/docs/CORTES.md` desta cópia. Seu teor literal está [nao verificado].

## 4. Caminho sustentado pela lei e pelos fatos

**DECIDIDO PELA LEI L-001, L-002, L-123 e PRINCÍPIO (7b) — CONTINUAR | contestável.** (`app/docs/LEIS.md:59–60`, `:146`, `CLAUDE.md:162–170`)

Continuar significa curar a classe antes de prosseguir com a migração dos consumidores. Há uma autoridade de pagamento implementada, uma autoridade de janela e portas existentes de trava e releitura. (`app/folha/services/competencia_paga.py:23–69`, `app/ponto/janelas.py:48–72`, `app/ponto/services/fechamento.py:2323–2343`)

A redução permanente dos consumidores contraria o escopo registrado, que exige migração na mesma obra e veda meia migração no pouso. (`app/docs/BACKLOG.md:2546`)

O redesenho integral de K10 também carece de justificativa pelos três bloqueios, pois os erros ocorrem na alimentação da decisão e nas fronteiras dos atos de escrita. (`app/chamados/reconciliador.py:1721`, `app/ponto/management/commands/marcar_abandono_provisorio.py:99`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:117`)

**O que pesa contra continuar:** a multiplicação de sítios que usam cadastro anterior às travas e o custo de corrigir a ordem em operações de lote. A releitura unitária já existente precisa respeitar as fronteiras transacionais de cada chamador. (`app/ponto/services/fechamento.py:2323–2343`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `:77`)

**Impacto.** O corte LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência pela função real antes da decisão de laço. Os anexos contêm contraexemplos e certificação, sem a medida produtiva desses três defeitos. Quantidade de colaboradores, minutos e frequência das intercalações estão [nao verificado]. Por isso, a decisão de direção acima permanece condicionada à medida exigida pelo corte. Não há fundamento para aplicar a redução por menos de dez colaboradores. (`app/docs/CORTES.md:736`, `CLAUDE.md:233–238`)

## 5. Censo da classe e portas existentes

### Consumidores já migrados

| Sítio | Achado |
|---|---|
| Outbox e recusa da ponta | A instância antiga seleciona se haverá atomic. Dentro da porta de recusa escrita, C e E são relidos e a precedência é conferida, mas somente depois dos atalhos do consumidor. `app/chamados/reconciliador.py:1721–1727`, `app/ponto/services/ponta_pequena.py:49–66`, `:94–117`, `app/ponto/portas/he.py:398–410` |
| Abandono | Conserva C anterior à trava. `app/ponto/management/commands/marcar_abandono_provisorio.py:72–105` |
| Pauta de folga | Conserva E anterior à trava. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101–118` |
| Lavra de HE | O comando seleciona Empresa e competência antes de apurar. A apuração captura janela e limite antes da revisão de recusas e da trava do retrato. `app/ponto/management/commands/lavrar_he_pendente.py:31–38`, `app/ponto/services/he_pendente_lavrado.py:192–230` |
| Revogação de recusa automática | Recebe o limite calculado externamente, trava o dono e decide utilizando aquele limite. `app/ponto/portas/he.py:517–558` |
| Relavra individual do retrato | Conserva empresa e janela na operação de atualização do retrato. `app/ponto/services/he_pendente_lavrado.py:292–310` |
| Vigia seco de ponta pequena | Carrega E, limite e C antes da consulta seca que trava C e DecisaoHE. O efeito desse caminho é de leitura. `app/ponto/management/commands/recusar_ponta_pequena.py:56–100`, `app/ponto/portas/he.py:379–416` |

A cobrança, a central de HE e a seleção de competências também possuem leituras cadastrais, mas sem aquisição da trava de Empresa nessa seleção. São janelas adjacentes que precisam ser distinguidas do uso literal de instância anterior à trava. (`app/chamados/services/cobranca_folha.py:62–70`, `app/chamados/views_cobrar.py:91–116`, `app/ponto/services/gestao_he.py:469–494`, `app/ponto/services/he_pendente_lavrado.py:330–346`)

### Consumidores da espinha ainda a migrar

O escopo formal identificável nesta cópia está em `app/docs/BACKLOG.md:2546`. A composição exata de cada lote posterior está [nao verificado].

| Sítio | Achado |
|---|---|
| Exportação pela view | Carrega E antes de `travar_entrega` e passa a instância anterior à classificação e montagem do TXT. Corte e parâmetros cadastrais continuam sendo lidos dessa instância. `app/folha/views.py:145–158`, `:209`, `:260`, `app/folha/export.py:851`, `:935`, `:1137` |
| Fechamento em lote | Materializa C e E antes de travar empresas. Usa o corte carregado e, posteriormente, confere somente o identificador da Empresa. Uma mudança de corte na mesma empresa escapa dessa conferência. `app/ponto/services/fechamento.py:771–791`, `:859`, `:1111–1138` |
| Regeneração de células | Calcula `_exp` antes do atomic e das travas E/C, depois utiliza esse resultado na escrita. `app/ponto/portas/celula.py:257`, `:273–285`, `:316`, `:342` |
| Edição de célula | Consulta a guarda antes da trava C. `app/ponto/portas/celula.py:716–735` |
| Reversão de regeneração | Consulta a guarda antes do ato de atualização, sem reconferência equivalente demonstrada. `app/ponto/portas/celula.py:1354–1376` |
| Encerramento humano de chamado | Consulta a competência pelas ancoradas antes da trava C adquirida pelo escritor do estado. `app/chamados/models.py:142`, `:180–203`, `:231`, `:325`, `:397–416` |
| Re-chaveamento no reuso | Calcula o veto antes da porta que trava C. Essa porta relê a pergunta, sem repetir o veto cadastral. `app/chamados/services/fio.py:1403–1409`, `:1339–1345` |
| Cartório | Recebe C previamente carregado, escolhe E por essa instância, trava E/C e relê células. Posteriormente consulta a competência por C recebido. `app/ponto/management/commands/processar_cartorio.py:62–71`, `app/ponto/services/cartorio.py:1067`, `:1091–1113`, `:1414` |

Outros sítios adjacentes identificados:

- A pauta de pago versus devido fotografa C e a competência antes da trava C. O hash posterior protege o gravado, mas não reconfirma a filiação empresarial. Sua inclusão formal no próximo lote está [nao verificado]. (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102–137`, `:163–168`, `:198–208`)
- O selo de leitores recebe E e consulta a ativação da HE antes da trava de Empresa, passando a instância anterior ao retrato. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–53`)
- O enumerador de competências protegidas da célula materializa Empresa e corte e enumera TXT/holerite. Uma migração que altere apenas o predicado final deixará incompleto o universo quando existir somente marca externa. (`app/ponto/management/commands/gerar_celulas.py:163–185`, `app/folha/export.py:709–740`)

### Portas que já resolvem a classe

| Porta existente | O que entrega |
|---|---|
| `travar_entrega` | Trava Empresa, registra a aquisição e retorna sem entregar a instância. `app/folha/export.py:599–618` |
| `trava_na_ordem` | Trava os colaboradores em PK crescente pela ordem canônica. `app/chamados/models.py:3239`, `:3301–3306` |
| `donos_relidos_sob_a_trava` | Confere C travado e devolve C com E materializada sob a trava. `app/chamados/services/trava_do_colaborador.py:103–123`, `:135–143` |
| `exigir_entrega_travada` | Confere existência e precedência da trava E. `app/folha/export.py:650–665` |
| **`_colaborador_do_evento_travado`** | **Já toma E→C, relê C+E, confere a empresa efetiva e repete quando houve transferência.** `app/ponto/services/fechamento.py:2322–2343` |

Existe, portanto, uma porta composta para o ato unitário, já utilizada pelo efeito financeiro. A sua reutilização no outbox é o caminho mais curto. (`app/ponto/services/fechamento.py:2261–2276`, `:2323–2343`)

Ela precisa de adequação para o abandono em lote. Seu `continue` dentro de um atomic aninhado pode conservar as travas da transação externa. Reiniciar a aquisição de E após C nessa situação violaria a ordem. (`app/ponto/services/fechamento.py:2334–2342`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/folha/export.py:664`)

O regerador de TXT já oferece o exemplo correto para operações somente de Empresa, tomando a trava e carregando E em seguida. (`app/folha/management/commands/regerar_txt_dominio.py:67–68`)

## 6. Menor cura e RED de cada bloqueio

### B1 — Outbox

Mudança mínima:

- Em `app/chamados/reconciliador.py:1721–1727`, remover a seleção pelo limite anterior à trava. Todo colaborador presente passa pelo ato separado de HE, reutilizando a aquisição e releitura de `app/ponto/services/fechamento.py:2323–2343`.
- Entregar C relido a `decidir_eventos`. O limite zero continua sendo decidido pelo leitor existente, com os demais atalhos e cálculos feitos depois da confirmação de E/C. (`app/ponto/services/ponta_pequena.py:49`, `:94`, `:117`)
- Ajustar o T9, que hoje exige ausência de trava E no limite zero estável. A expectativa funcional continua sendo zero decisão e zero consulta ao espelho. (`app/folha/tests/test_consumidores_competencia_paga.py:252–295`)

**RED proposto.** Estender T9 em `TransactionTestCase`.

1. Competência aberta, janela de HE vigente e dia encerrado com ponta real de nove minutos. Limite inicial zero.
2. Emitir o evento pela porta real.
3. Intercalar o POST do admin em conexão independente imediatamente depois de `1716`, durante a fábrica. Confirmar limite 15 antes do fim da fábrica.
4. Consumir e exigir uma decisão `NAO`, origem sistema, nove minutos e baixa normal.
5. Controle inverso de 15→0, exigindo ausência de recusa. Controle de transferência A→B entre os atomics, exigindo que a decisão utilize B sob a ordem correta.

Hoje o primeiro caso deixa a decisão ausente. A testemunha atual usa espelho simulado, portanto o novo RED deve utilizar a janela vigente e a produção real dos minutos. (`app/ponto/portas/celula.py:1513`, `app/chamados/reconciliador.py:1716–1741`, `app/folha/tests/test_consumidores_competencia_paga.py:217`, `:252`, `app/colaboradores/models.py:58`)

Execução do RED proposto [nao verificado].

### B2 — Abandono

Mudança mínima:

- Depois de adquirir todas as empresas candidatas em `app/ponto/management/commands/marcar_abandono_provisorio.py:77–78`, adquirir todos os C candidatos em ordem crescente, antes da primeira consulta K10.
- Util

[truncado em 20000 de 28317 caracteres]

_5635 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
