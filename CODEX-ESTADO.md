# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 04:08** · publicado em **26/12/2026 04:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 04:08 · sessao 8cf4d0705406 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: certificar col1023 fechado na bateria e medir o credito R3 ausente no calculador antes da fatia O280 | onde: app/docs/BACKLOG.md:1780-1781

## A. ENTRADA-DE-OBRA

### Item 1 — col1023, 06/11, turno fechado

**Decisão: entra como caso da bateria existente, com teto de uma volta.**

| Pergunta | Resposta |
|---|---|
| 1. Já faz certo? | No caso nominal, motor e calculador entregaram 500,8402 minutos, conforme x_1, x_3 e x_4 fornecidos. O deslocamento da escala tem dono CADASTRO, pela L-099. A certificação da partição e publicação permanece pendente. `app/docs/LEIS.md:118,124` |
| 2. Quanto afeta? | O alcance atual nas competências 10, 11 e 12 está [nao verificado]. A extensão da sonda abaixo mede a classe. A medida histórica de 23/12 sobre desconto indevido de pausa foi zero, num universo de 753 pessoas e 24.797 turnos. `app/docs/RELATO.md:1764-1765` |
| 3. Cabe em saída existente? | Sim, na bateria pela regra da O280. O saldo já menciona expressamente partição e calculador no col1023. `app/docs/BACKLOG.md:1781` |
| 4. Depende de juiz em obra? | A DIA-DA-BATIDA-JUIZ-UNICO atua na origem dos turnos consumidos pelo motor. O caso de teste pode ser certificado com as portas atuais e a batida posterior. A alteração do motor deve respeitar a precedência da DIA. `app/docs/CORTES.md:1614-1620,2060-2067` |
| 5. Que teto cabe? | Uma volta, um arquivo novo de teste. Se a montagem fiel não puder ser demonstrada dentro do teto, reduzir ou encerrar. `CLAUDE.md:277-283` | [nao verificado]

O registro de cadastro pode seguir ao DP pela saída existente. A cobertura de regressão fica na bateria da O280, conforme `CLAUDE.md:270-275` e `app/docs/BACKLOG.md:1781`.

### Item 2 — turno efetivamente aberto com crédito de par fechado

**Decisão: destinar à O280 como fatia da regra R3, condicionada à medida de alcance.**

| Pergunta | Resposta |
|---|---|
| 1. Já faz certo? | Existe defeito estrutural. O motor credita os pares fechados e conserva o turno aberto. A alimentação entrega o par sem saída, que o núcleo descarta. `app/ponto/motor_calculo_v2.py:2932-2993`; `app/ponto/calculador/alimentacao.py:96-106`; `app/ponto/calculador/nucleo.py:118-127` |
| 2. Quanto afeta? | Colaboradores, dias e minutos atuais [nao verificado]. A sonda B mede diretamente essa divergência. |
| 3. Cabe em saída existente? | Sim. O caso col349 já pertence ao portão da O280. O teste existente certifica 357 minutos com turno aberto, pelo R3. `app/docs/BACKLOG.md:1780`; `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131-141` |
| 4. Depende de juiz em obra? | Sim. A DIA unifica a origem dos turnos, e a O280 concentra a regra de cálculo. A certificação do R3 cabe na bateria e a cura respeita a precedência da DIA. `app/docs/BACKLOG.md:1945`; `app/docs/CORTES.md:1614-1620,2060-2067` |
| 5. Que teto cabe? | Uma passagem de medida e, se houver alcance que justifique a cura, uma volta da fatia O280. Abaixo de dez colaboradores e sem dinheiro errado exportado, vale a saída ao DP prevista na ENTRADA-DE-OBRA. `CLAUDE.md:263-283` |

**Resposta da regra para o produtor conhecido:** col349, 07/10, escala 07:00–15:20, batidas E 07:02, S 12:59, E 13:53. O dia leva **357 minutos**, permanece aberto e a saída final continua ausente. `app/docs/PROMPTS.md:1356-1358`; `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:19-21,131-141`.

A presença atual desse caso específico na sombra está [nao verificado].

## B. Sonda de leitura

### B1. O que a sonda mede

Existe uma consequência adicional da ausência do dia nas rubricas. A falta de procedência pode recusar a lavratura inteira do oráculo daquele colaborador e preservar as linhas anteriores. `app/ponto/services/dia_pago.py:331-340,381-384`; `app/ponto/services/fechamento.py:1555-1567`.

Por isso a saída `calculador=0[ausente]` significa zero minutos entregues pela resposta atual de rubricas daquele dia. A existência ou o conteúdo de uma lavratura anterior permanece [nao verificado].

A sonda usa as seguintes portas reais.

| Função | Finalidade e fonte |
|---|---|
| `universo_da_competencia` | Universo do fechamento. `app/ponto/services/fechamento.py:511-574` |
| `recalcular_fechamento_mes` | Apuração mensal em memória, incluindo empresas guardadas, com `calcular_devido=True`. `app/ponto/services/fechamento.py:654-681,755-815` |
| `apurar_por_fatia` | Motor chamado pelo próprio fechamento, com vínculo, células e último fato. `app/ponto/services/fechamento.py:345-348,419-424,869-872,1007-1010` |
| `_dia_de` | Identidade do dia publicada pelo motor. `app/ponto/services/dia_pago.py:108-119` |
| `insumos_do_calculador`, `rubricas_por_dia` | As mesmas portas usadas na lavratura do oráculo. `app/ponto/services/fechamento.py:1526-1535` |
| `competencia_entregue` | Juiz da existência de TXT vigente. `app/folha/export.py:670-707` |

### B2. Script

Pronto para fornecer como payload ao ambiente Django da sombra já configurado com o leitor. O invólucro existente aceita `bin/sonda_leitura.sh --sombra <arquivo.py>`. `bin/sonda_leitura.sh:4-13,39-45,55-60`.

A sonda usa o próprio fechamento para obter os insumos. A captura ocorre na fronteira de retorno do modo leitura em `fechamento.py:1389-1395`, seguindo o precedente de instrumentação de `app/ponto/management/commands/diff_calculador.py:131-143`.

Execução do script [nao verificado].

```python
import io
import logging
import sys
import traceback

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from os.path import basename
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.services.dia_pago import _dia_de
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)

ANO = 2026
AGORA = timezone.now()
forma_original = f._forma_da_leitura

CAMPOS = (
    'colab', 'resultado', '_data_ini', '_data_fim',
    '_cels_lote', '_certa_cache', 'tipo_escala', 'esc',
    'feriados', '_particao_ft', 'feriado_classificado',
    'batidas', '_dias_aus_inteira', 'escalas_periodo',
    '_ap',
)


def trava_leitura():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION READ ONLY')
        cursor.execute("""
            SELECT current_database(),
                   current_user,
                   current_setting('transaction_read_only')
        """)
        if cursor.fetchone() != ('sombra', 'leitor', 'on'):
            raise RuntimeError('ambiente_de_leitura_incorreto')


def capturar_fechamento(pk, mes):
    capturas = []

    def observar(obj, retornar_objeto):
        quadro = sys._getframe(1)
        if quadro.f_code is not f.recalcular_fechamento_mes.__code__:
            raise RuntimeError('fronteira_inesperada')

        locais = quadro.f_locals
        if locais['grava']:
            raise RuntimeError('modo_escrita')

        capturas.append({k: locais[k] for k in CAMPOS})
        return forma_original(obj, retornar_objeto)

    with patch.object(f, '_forma_da_leitura', observar):
        resposta = f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if pk not in resposta or len(capturas) != 1:
        raise RuntimeError('captura_ausente_ou_ambigua')

    return capturas[0]


def calcular_rubricas(x):
    c = x['colab']
    r = x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']

    ins = insumos_do_calculador(
        c, r, ini, fim, celulas=x['_cels_lote'],
    )

    rub = rubricas_por_dia(
        c, r, ini, fim,
        insumos=ins,
        celulas=x['_cels_lote'],
        certa_cache=x['_certa_cache'],
        tipo_escala=x['tipo_escala'],
        escala_colaborador=x['esc'],
        feriados=x['feriados'],
        particao_ft=(
            x['_particao_ft'] if x['feriado_classificado'] else None
        ),
        feriado_classificado=x['feriado_classificado'],
        batidas_locais=[
            timezone.localtime(b.timestamp) for b in x['batidas']
        ],
        dias_com_ausencia_inteira=x['_dias_aus_inteira'],
    )
    return ins, rub


def apurar_r3(x):
    r = x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']
    motor = defaultdict(float)
    credito = defaultdict(float)

    for p in r.periodos:
        dia = _dia_de(p, r.dia_da_jornada)
        if dia is None or not ini <= dia <= fim:
            continue

        motor[dia] += p.minutos_trabalhados
        if p.turno_aberto and p.saida is None and p.minutos_trabalhados > 0:
            credito[dia] += p.minutos_trabalhados

    if not credito:
        return []

    _, rubricas = calcular_rubricas(x)

    return [
        (dia, motor[dia], credito[dia])
        for dia in sorted(credito)
        if dia not in rubricas
    ]


def erro_seguro(exc):
    partes = []
    while exc is not None:
        quadros = traceback.extract_tb(exc.__traceback__)
        q = quadros[-1] if quadros else None
        local = f'@{basename(q.filename)}:{q.lineno}' if q else ''
        partes.append(type(exc).__name__ + local)
        exc = exc.__cause__
    return '<-'.join(partes)


def rodar():
    logging.disable(logging.CRITICAL)

    for mes in (10, 11, 12):
        pessoas = set()
        dias = falhas = 0
        min_motor = min_credito = 0.0

        try:
            with (
                redirect_stdout(io.StringIO()),
                redirect_stderr(io.StringIO()),
                transaction.atomic(),
            ):
                trava_leitura()
                universo = list(
                    f.universo_da_competencia(mes, ANO)
                    .order_by('pk')
                    .values_list('pk', 'empresa_id')
                )
        except Exception as exc:
            print(f'ERRO UNIVERSO {mes}/{ANO} {erro_seguro(exc)}')
            universo = []
            falhas += 1

        for pk, emp in universo:
            try:
                with (
                    redirect_stdout(io.StringIO()),
                    redirect_stderr(io.StringIO()),
                    transaction.atomic(),
                ):
                    trava_leitura()
                    x = capturar_fechamento(pk, mes)
                    achados = apurar_r3(x)
                    situacao = (
                        'exportada' if competencia_entregue(emp, mes, ANO)
                        else 'nao exportada'
                    )
            except Exception as exc:
                falhas += 1
                print(f'ERRO col{pk} {mes}/{ANO} {erro_seguro(exc)}')
                continue

            for dia, minutos, cr in achados:
                pessoas.add(pk)
                dias += 1
                min_motor += minutos
                min_credito += cr
                print(
                    f'col{pk} {dia} {mes}/{ANO} '
                    f'motor={minutos:.4f} calculador=0[ausente] '
                    f'credito_R3={cr:.4f} {situacao}'
                )

        print(
            f'TOTAL {mes}/{ANO} universo={len(universo)} '
            f'colabs={len(pessoas)} dias={dias} '
            f'motor={min_motor:.4f} calculador=0[ausente] '
            f'credito_R3={min_credito:.4f} falhas={falhas}'
        )


rodar()
```

### B3. Por que não grava

- `somente_leitura=True` e `lavrar_dias_pagos=False` determinam `grava=False`. O fechamento retorna o objeto em memória antes do ramo escritor. `app/ponto/services/fechamento.py:755,1389-1415,1459-1468`.
- O motor fornece os períodos e seus resultados em memória. O crédito R3 está no próprio período aberto. `app/ponto/motor_calculo_v2.py:2978-2993`.
- As portas do calculador constroem os insumos e devolvem um mapa de rubricas. A lavratura acontece em outra chamada. `app/ponto/calculador/alimentacao.py:341-353,436-465`; `app/ponto/services/fechamento.py:1536-1555`.
- A consulta de competência entregue usa as exportações vigentes. `app/folha/export.py:697-707`.
- O script proposto exige transação PostgreSQL somente leitura e usuário `leitor` no banco `sombra`, conforme a configuração de `bin/sonda_leitura.sh:39-45,142`.

A captura usa variáveis locais privadas desta versão do fechamento. Uma mudança nessa fronteira será reportada como erro de apuração. A compatibilidade executada está [nao verificado].

Cada erro individual é impresso com identificador `colNNN`, competência, tipo da exceção e arquivo/linha de origem. O texto bruto da exceção é omitido porque o próprio fechamento pode incluir nome do colaborador nas mensagens. `app/ponto/services/fechamento.py:1586-1593`.

### B4. Custo esperado

Uma apuração mensal por pessoa e competência, seguida de uma chamada ao calculador para os fechamentos que apresentam crédito aberto. O custo é proporcional ao universo de pessoas-competências e ao volume de batidas apuradas. A fonte desse universo é `app/ponto/services/fechamento.py:511-574`.

O histórico registra 605 pessoas na medição de 20/10. Isso dá ordem de grandeza de milhares de apurações mensais nas três competências. `app/ponto/services/fechamento.py:521-523`.

Tempo de execução, número atual de consultas e incidência [nao verificado].

A saída informa falhas por competência. Enquanto houver falhas, o total constitui a incidência encontrada nas apurações bem-sucedidas.

### B5. Sonda complementar do item 1

Para medir a classe do col1023, reutilizar `capturar_fechamento` e `calcular_rubricas` da sonda anterior.

A seleção usa o cadastro do dia, um único período normal fechado e a função real que julga as duas pontas da L-084. `app/escala/alimentacao.py:240-285`; `app/ponto/motor_calculo_v2.py:2321-2337`; `app/ponto/janela_he.py:20-70`.

Isso permite encontrar a classe inclusive quando faltar uma acusação de Cadastro x Realidade publicada pelo calculador. [nao verificado]

```python
from copy import deepcopy
from dataclasses import replace
from math import isclose

from escala.alimentacao import vinculo_do_dia
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.calculador.periodo import regua_do_dia, reler


def apurar_l084_fechada(x):
    c, r = x['colab'], x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']
    ins, rubricas = calcular_rubricas(x)

    normais = defaultdict(list)
    dias_ft = set()

    for p in r.periodos:
        normais[_dia_de(p, r.dia_da_jornada)].append(p)

    for p in r.periodos_ft:
        dias_ft.add(_dia_de(p, r.dia_da_jornada))

    linhas = []

    for dia, ps in sorted(normais.items()):
        if dia is None or not ini <= dia <= fim:
            continue
        if len(ps) != 1 or dia in dias_ft:
            continue

        p = ps[0]
        if p.turno_aberto or p.saida is None:
            continue

        ec = vinculo_do_dia(
            c.pk, dia, x['escalas_periodo'], x['_cels_lote'],
        )
        if ec is None:
            continue

        te = ec.tipo_escala
        if (
            te.tipo_ciclo != '6x1'
            or te.tipo_base != 'comercial'
            or te.intervalo_modo != 'fixo'
            or te.intervalo_indenizavel
        ):
            continue

        marcos = ins['marcos'].get(dia)
        if not marcos or not marcos[0] or not marcos[1]:
            continue

        hi, hf = marcos[:2]
        ms = marco_de_saida(p.saida, hi, hf, p.entrada, dia)
        de = -minutos_ate_o_marco(p.entrada, hi, dia)
        ds = (ms - p.saida).total_seconds() / 60

        if not x['_ap'].motor._cadastro_nao_descreve(de, ds):
            continue

        q = deepcopy(p)
        recorte = replace(
            r,
            periodos=[q],
            periodos_ft=[],
            dia_da_jornada={id(q): dia},
        )

        _, censo = reler(
            recorte,
            lambda d: regua_do_dia(c, d, te),
            parciais_por_dia={},
        )

        rub = rubricas.get(dia)
        calc = None
        if rub is not None and 'horas_trabalhadas' in rub.valores:
            calc = rub.valores['horas_trabalhadas'] * 60

        motor = p.minutos_trabalhados
        v3 = q.minutos_trabalhados

        divergente = (
            (censo.relidos, censo.abertos) != (1, 0)
            or calc is None
            or not isclose(calc, motor, rel_tol=0, abs_tol=1e-6)
            or not isclose(v3, motor, rel_tol=0, abs_tol=1e-6)
        )

        linhas.append({
            'dia': dia,
            'motor': motor,
            'calculador': calc,
            'v3': v3,
            'desconto_pausa': p.intra_descontada,
            'relidos': censo.relidos,
            'abertos': censo.abertos,
            'divergente': divergente,
        })

    return linhas
```

A extensão mede a partição de ensaio por `reler`, cuja contagem de abertos e relidos está em `app/ponto/calculador/periodo.py:541-546,661-667,822`. A releitura opera sobre uma cópia com o mapa de identidade reconstruído, conforme `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:181-188`.

No laço de competências de B2, recolher separadamente:

- Total de candidatos da classe, pessoas e dias.
- Total de candidatos divergentes, pessoas e dias.
- Soma dos minutos do motor, calculador e releitura.
- Delta de minutos e situação exportada, incluindo a indicação de rubrica ausente.

Conferir o mesmo filtro na competência anterior, sem ajuste, conforme `CLAUDE.md:263-269`. Execução, falsos positivos, falsos negativos e totais [nao verificado].

## C. Contrato do caso do col1023

### C1. Resposta da regra antes do código

Cadastro e fatos do caso, conforme x_3 e x_4 fornecidos. Conferência independente dos dados de produção [nao verificado].

| Entrada | Valor |
|---|---|
| Competência | 11/2026, corte dia 21 |
| Vínculo | Início 03/11, 6x1 comercial |
| Jornada cadastrada | 500 minutos |
| Marcos | 14:40–23:00 |
| Pausa | 18:00–19:00, fixa, 60 minutos, indenizável=False |
| Previsto | 440 minutos |
| Janela HE | Ativa |
| Entrada real, 06/11 | 10:00:07.385 |
| Saída real, 06/11 | 18:20:57.797 |
| Fato posterior conhecido | 12/11, 10:00:05.982 |

O caso existente do lote 2 utiliza esse cadastro e as batidas do alvo. `app/ponto/tests/test_v3_pausa_l084.py:73-109`.

A conta pela L-084 e pelo corte da pausa pré-assinalada é:

- Entrada a aproximadamente 279,877 minutos do marco.
- Saída a aproximadamente 279,037 minutos do marco.
- Duração real de 8h20min50,412s, equivalente a **500,8402 minutos**.
- Desconto de pausa de zero minuto.
- Atraso e saída antecipada de zero minuto.

`app/docs/LEIS.md:113,118`; `app/docs/PROMPTS.md:3996`.

A saída exigida do caso é:

| Fronteira | Esperado |
|---|---:|
| Períodos normais do alvo | 1 |
| Turno aberto | False |
| Relidos | 1 |
| Abertos | 0 |
| Sem carimbo | 0 |
| Sem dia | 0 |
| Efetivo invertido | 0 |
| Par duplicado | 0 |
| Horas trabalhadas no calculador, em minutos | 500,8402 |
| Horas trabalhadas no DiaPago oráculo, em minutos | 500,8402 |

Fundamento da partição em `app/ponto/calculador/periodo.py:227-245,661-667,751-766,822`. Porta de publicação em `app/ponto/services/fechamento.py:1526-1555`.

### C2. Montagem fiel com as fixtures existentes

Reutilizar `criar_vinculo`, `criar_celula`, `criar_batidas`, `instante_local`, `ANTERIORES`, `DISTANTES`, `DIA` e `AGORA`. A montagem de empresa, vínculo e células já existe em `app/ponto/tests/test_v3_pausa_l084.py:25-109`.

Gravar no banco de teste os seguintes fatos. [nao verificado]

| Dia | Batida |
|---|---|
| 05/11 | E 12:00:10.856 |
| 05/11 | S 20:22:03.639 |
| 06/11 | E 10:00:07.385 |
| 06/11 | S 18:20:57.797 |
| 12/11 | E 10:00:05.982 |

As quatro primeiras constam de `app/ponto/tests/test_v3_pausa_l084.py:73-80`. A quinta é o fato posterior demonstrado no anexo x_4, cuja conferência independente está [nao verificado].

O anexo x_4 também apresenta período de 12/11 com saída às 18:22:04.148. Se usada na montagem, 

[truncado em 20000 de 27440 caracteres]

## 26/12 04:04 · sessao c3962e4b5c77 · - · - · origem=Ronald (tmux)

**Item 1 abre como caso da bateria nominal, com uma volta e um arquivo de teste novo.** O saldo está explicitamente registrado em `app/docs/BACKLOG.md:1781`. A produção fornecida confirma o resultado financeiro de 500,8402 minutos, enquanto a certificação da nova montagem permanece [nao verificado].

### Contrato

**CASO-DE-ORIGEM:** col1023, 06/11/2026, competência 11 → turno fechado, 500,8402 minutos trabalhados, pausa descontada zero, pontualidade zero, partição com um período relido e nenhum aberto, dia publicado pelo calculador. `app/docs/LEIS.md:113,118-119,138`, `app/docs/PROMPTS.md:3996`, `CLAUDE.md:39-53`. Estado produtivo conforme dado fornecido x_3 e x_4, comprovação independente [nao verificado].

Reutilizar as fixtures de `app/ponto/tests/test_v3_pausa_l084.py:25-80,87-119`, incluindo as quatro batidas anteriores e do alvo. Acrescentar a entrada posterior de 12/11 às 10:00:05.982 e fornecer o último fato ao motor por `ultimas_batidas_apuraveis`, como faz o fechamento. `app/ponto/turnos.py:3032-3038`, `app/ponto/services/fechamento.py:345-348,869-872,1007-1010`.

A S reconhecida como ida ao intervalo fecha retroativamente com o fato posterior. O teto implementado é 500+240=740 minutos. `app/ponto/turnos.py:73-89,1141-1173`. Limitar `calcular_mes` ao dia 06/11, preservando os fatos externos à janela. O motor já exclui as jornadas externas após o pareamento. `app/ponto/motor_calculo_v2.py:2734-2740,2794-2798,2842-2851`.

Asserir um único período do alvo, nenhuma FT, ambas as pontas reais e efetivas, turno fechado, pausa pré-assinalada ausente, desconto zero. O contador da releitura deve apresentar `(1,0,0,0,0,0)` na ordem relidos, abertos, sem_carimbo, sem_dia, efetivo_invertido, par_duplicado. `app/ponto/calculador/periodo.py:227-245,661-667,751-766,822`.

Chamar `insumos_do_calculador`, `rubricas_por_dia` e `reler` com cópia e remapeamento das identidades, conforme testes existentes. `app/ponto/tests/test_teto_pausa_batida.py:156-163,188-192`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:178-203`. A publicação usa as mesmas portas do fechamento. `app/ponto/services/fechamento.py:1524-1555`.

Mutantes propostos: ignorar fato posterior no pareador, classificar fechado como aberto na releitura e descartar o carimbo fechado na alimentação. `app/ponto/turnos.py:1141-1159`, `app/ponto/calculador/periodo.py:661-663`, `app/ponto/calculador/alimentacao.py:99-108,558-571`. Mortes [nao verificado]. Para o primeiro mutante, manter a batida de 12/11 fora do recorte de entrada e disponibilizá-la pelo provedor global.

CxR deve identificar o dia e as pontas reais pela L-084 e `PROMPTS.md:1482`. A implementação do calculador pode retirar o marco de saída pela proximidade da pausa. `app/ponto/calculador/regras.py:274-289,985-998`. A eventual divergência exige medição própria antes de criar pino. Resultado atual [nao verificado].

### Perguntas de lei

- L-084 e corte de 18/12 respondem desconto da pausa e trabalhado. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.
- L-085 fixa dia da jornada. `app/docs/LEIS.md:119`.
- L-093 responde o teto de pontualidade. `app/docs/LEIS.md:113`.
- L-097 e a L-084 retiram o par da janela. `app/docs/LEIS.md:117-118`, `app/ponto/motor_calculo_v2.py:1809-1829`.
- L-031 disciplina intra, com texto parcialmente superado. A divergência da intra observada e a HE ficam fora do contrato de trabalhado e desconto. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:3996`. Resposta integral dessas rubricas [nao verificado].
- R3 aplica-se ao dia genuinamente aberto. `app/docs/PROMPTS.md:1356-1358`.
- L-099 atribui o deslocamento da escala a CADASTRO. `app/docs/LEIS.md:124`.
- O corte de refatoração da pausa encaminha o col1023 à bateria, usando os juízes existentes. `app/docs/CORTES.md:906,387,1024`.
- L-110 exige a resposta da regra antes do código. `app/docs/LEIS.md:138`.

**ARQUIVOS:** um novo `app/ponto/tests/test_v3_col1023_particao_calculador.py`, conforme a restrição expressa em `app/docs/BACKLOG.md:1781`.

**LEITORES:** teste, releitura da bateria e portas existentes do calculador. **ESCRITORES:** fixtures e cartório exclusivamente no banco de teste, releitura na cópia em memória e eventual lavratura pela porta existente no teste. `app/ponto/tests/test_v3_pausa_l084.py:25-68,98-121`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:181-188`, `app/ponto/services/fechamento.py:1536-1555`.

**Teto:** uma volta, um novo arquivo de teste, zero juiz novo. Se não demonstrar o estado do caso nominal e a morte dos mutantes, reduzir ou encerrar. `CLAUDE.md:231-235`. [nao verificado]

Não executei a montagem e não escrevi arquivos. Na leitura inicial, uma janela de 149 linhas extrapolou a dieta solicitada. [nao verificado]

## 26/12 04:04 · sessao 9a7c09db5bc6 · - · - · origem=Ronald (tmux)

Item 2 tem defeito estrutural confirmado. A sonda proposta chama o fechamento em modo de leitura, recolhe os insumos reais sem nova apuração do motor e executa as mesmas portas do calculador utilizadas na lavratura. `app/ponto/services/fechamento.py:1389-1395,1526-1535`.

A ausência de rubrica de um dia creditado também pode provocar a recusa da lavratura integral do oráculo, preservando os dados anteriores. A incidência e os minutos afetados permanecem [nao verificado]. `app/ponto/services/dia_pago.py:331-340,381-384`.

Enviei ao agente principal o script completo, a extensão para medir a classe L-084 fechada e as referências. Nenhum arquivo foi escrito.

## 26/12 04:04 · sessao 12ffc403b95b · - · - · origem=Ronald (tmux)

## A. Entrada de obra

### 1. Col1023 fechado, 06/11, competência 11

1. **O sistema calcula corretamente o caso nominal.** Os anexos x_3 e x_4 demonstram 500,8402 minutos no motor e no calculador. O cadastro deslocado tem dono CADASTRO, pela L-099. A cobertura da partição e publicação permanece pendente. `app/docs/LEIS.md:118,124`; `app/docs/BACKLOG.md:1781`.
2. Incidência atual por competência [nao verificado]. O histórico registra 753 pessoas, 24.797 turnos e zero descontos indevidos em L-084. Essa medida anterior cobre descontos, enquanto a presente sonda deve cobrir partição e publicação. `app/docs/RELATO.md:1764-1765`.
3. Cabe como caso da bateria existente, conforme L-110 e a decisão registrada em 23/12. `app/docs/LEIS.md:138`; `app/docs/RELATO.md:1764`.
4. A DIA-DA-BATIDA-JUIZ-UNICO modifica a origem dos períodos consumidos pelo motor. Pode-se certificar o caso pela bateria hoje, usando a origem real e a batida posterior. A cura do juiz precede alterações no motor. `app/docs/CORTES.md:1614-1620,2060-2065`; `app/ponto/turnos.py:1141-1173`.
5. Teto proposto de uma volta, somente teste novo. `CLAUDE.md:277-283`; `app/docs/BACKLOG.md:1781`.

**Destino:** caso da bateria existente da O280. O cadastro deslocado segue para DP. `CLAUDE.md:270-275`; `app/docs/LEIS.md:124`.

#### Sonda adicional à B

Na mesma passagem pela frota:

- Agrupar os períodos pelo `resultado.dia_da_jornada[id(p)]`, usando `periodos_do_resultado`. Selecionar dias da geometria do caso, com único período normal fechado, sem período FT. `app/ponto/motor_calculo_v2.py:297-325`; `app/ponto/calculador/nucleo.py:346-350`.
- Obter o vínculo por `vinculo_do_dia` e a régua pela `regua_do_dia`. Selecionar pela acusação da função `pontualidade_no_dia`, alimentada pelos insumos reais, minutos do motor, marcos e parciais. `app/ponto/calculador/alimentacao.py:213-233,341-353,617-625`; `app/ponto/calculador/periodo.py:432-475,514-521`.
- Para cada candidato, conferir desconto, publicação de horas trabalhadas e acusação em `rubricas[d].detalhe['cadastro_x_realidade']`. `app/ponto/calculador/regras.py:685-690,985-998`.
- Calcular a partição com `reler` sobre resultado diário contendo cópia do período e mapa de identidade atualizado. Esperar um relido, zero abertos. `app/ponto/calculador/periodo.py:541-619,661-667,822`.
- Contar candidatos e divergências, pessoas, dias, minutos e competência exportada. Aplicar o mesmo filtro à competência anterior sem ajuste. `CLAUDE.md:263-269`.

Não pré-selecionar desconto zero nem `pausa_pre_assinalada_min` preenchida. O primeiro é resultado da medição e o segundo vem `None` no anexo x_4.

### 2. Dia genuinamente aberto com par fechado creditado

1. **Defeito estrutural demonstrado no código.** O motor credita os pares fechados enquanto conserva o período aberto. O calculador entrega um par sem saída ao núcleo, que o descarta da soma. O dia pode desaparecer das rubricas. `app/ponto/motor_calculo_v2.py:2932-2993,3640-3643`; `app/ponto/calculador/alimentacao.py:99-106,558-571`; `app/ponto/calculador/nucleo.py:118-128`.
2. Incidência atual por competência [nao verificado]. Executar a sonda B sobre o universo integral, com controle positivo col349, 357 minutos, pelo R3. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131-141`; `CLAUDE.md:263-269`.
3. O caso col349 já é requisito explícito do portão da O280. Cabe acrescentar sua publicação pelo calculador à bateria. `app/docs/PROMPTS.md:1356-1358`; `app/docs/BACKLOG.md:1780`.
4. Depende das entradas do juiz do turno que a DIA-DA-BATIDA-JUIZ-UNICO está unificando e da regra de cálculo que a O280 concentra. A DIA tem precedência sobre alteração do motor. `app/docs/BACKLOG.md:1945`; `app/docs/CORTES.md:1614-1620,2061-2065`.
5. Teto proposto de uma passagem da sonda e uma volta de fatia após a medida e a definição do juiz. Abaixo de dez colaboradores e sem dinheiro errado exportado, a saída operacional é lista ao DP ou aviso, preservando o caso de certificação já exigido no portão. `CLAUDE.md:250-253,263-283`; `app/docs/PROMPTS.md:1358`.

**Destino:** fatia da O280, com precedência da DIA, usando o caso existente da bateria. A incidência e o impacto determinarão a extensão de eventual cura. `app/docs/BACKLOG.md:1780-1781,1945`; `CLAUDE.md:273-283`.

O identificador literal `V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO` não foi localizado na cópia. O saldo está na linha `app/docs/BACKLOG.md:1781`. A identidade Git do lote reduzido permanece [nao verificado]. Nenhum arquivo foi alterado.

## 26/12 03:59 · sessao b189ac284c3c · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: suite e verificador | onde: app/chamados/models.py:1936

**J-1/J-2.** `FuroAindaAberto` foi movida integralmente para antes de `RecusaDaPorta`. `ChamadoColaborador` recuperou as linhas 41–1884 da base anterior. O `raise` foi preservado (app/chamados/models.py:224).

**J-3.** As nove tuplas de `CORPO` conferem por AST em Python. Todas pertencem a `chamados/models.py::ChamadoColaborador`.

| Método | Linha | Chamada | Resultado |
|---|---:|---|---|
| transicionar | 231 | _aplicar | OK |
| _gravar_estado | 337 | save | OK |
| _aplicar | 502 | _gravar_estado | OK |
| reconciliar | 709 | _gravar_estado | OK |
| cancelar | 881 | _gravar_estado | OK |
| analisar | 901 | _gravar_estado | OK |
| reabrir | 1547 | _gravar_estado | OK |
| encerrar | 1845 | _gravar_estado | OK |
| encerrar_por_competencia_trancada | 1865 | _gravar_estado | OK |

Mutante em memória que devolve a classe à posição original produziu as nove divergências de oito linhas (app/chamados/tests/e4b_c12_ast.py:20–28).

**J-4.** Nenhum outro selo dependente das linhas deslocadas foi encontrado no censo estático. Conferidos:

- `e4b_c12_selo.py:22` e `test_e4b_c12_base_sitio_mudou.py:54`, cobertos pelo mesmo `CORPO`.
- `e4b_c12_sitios.json:382` e `e4b_c12_verificar.py:157`, identidade atual obtida dinamicamente.
- `test_e1_v7_catracas.py:421`, linha de fonte sintética.
- `bin/tests/test_esmeril_chamado_censo.sh:38` e `bin/tests/test_esmeril_batida_censo.sh:29`, comparação por contadores.

Suite e casos de origem em execução **[nao verificado]**. [nao verificado]

## 26/12 03:47 · sessao 90c0a49f54f4 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir o custo residual de D-11 | onde: app/ponto/precedencia.py:434

## Entrega por arquivo

| Arquivo | Alteração |
|---|---|
| `app/core/ia_catalogo.py:580` | Descritor do catálogo, rótulos das colunas, apresentação textual, escolhas resolvidas e retoques de datas e saldo. |
| `app/core/views_ia.py:886` | Entrada do catálogo pelo chat, precedência, desempate, continuidade e proteção do histórico enviado ao serviço. |
| `app/core/intake.py:208` | Reconhecimento dos pedidos de relatório, lista e arquivo. |
| `app/ferias/situacao.py:323` | Avisos de agendamento em lote, com a função singular delegando à plural. |
| `app/core/tests/test_ia_catalogo_chat.py:22` | 23 testes pela rota real, com o serviço em duble. |
| `app/core/tests/test_ia_catalogo.py:1016` | Testes do descritor e custo por janela. Atualização das expectativas diretamente modificadas por D-10, D-11 e D-15. |
| `app/core/tests/test_ia_demora_nao_e_indisponivel.py:24` | Duble do descritor e atualização do corpo esperado. |
| `app/ferias/test_a3_situacao_de_ferias.py:750` | Comparação dos avisos em lote com a implementação singular anterior. |

Os oito arquivos passaram por `ast.parse` e `git diff --check`. RED executado, Ruff, mutantes e suíte [nao verificado]. [nao verificado]

## Achado de D-11

A plural executa uma chamada de `fatos_do_periodo` para a janela inteira e carrega as colisões uma vez. A parada antecipada foi retirada. `app/ferias/situacao.py:323`, `app/core/ia_catalogo.py:550`.

Contudo, a autoridade existente ainda possui chamadas internas que podem fazer o número de consultas crescer:

- Cálculo do dia sem célula previamente gerada. `app/ponto/precedencia.py:434`.
- Consulta individual de feriado por vínculo. `app/escala/models.py:1518`, `app/escala/models.py:1550`.
- Consulta do nome de cada feriado encontrado. `app/ponto/precedencia.py:495`, `app/core/feriados.py:108`.

O teste de 30 e 300 dias cobre a montagem sem escala. A constância para todos os cadastros permanece [nao verificado]. Os sítios que precisam ser examinados para completar essa garantia estão fora dos arquivos autorizados nesta parte. [nao verificado]

## Contrato D-1 para a sessão

O core envia `cliente`, `pergunta`, `historico`, `catalogo` e, quando presente, `pedido_anterior`. O descritor nasce em `app/core/ia_catalogo.py:637`. O transporte está em `app/core/views_ia.py:1001`.

Exemplo completo de corpo, com nomes inventados e cadastro ilustrativo contendo dois tipos médicos [nao verificado].

```json
{
  "cliente": "juliani",
  "pergunta": "agora só do posto Jardim",
  "historico": [],
  "pedido_anterior": {
    "assunto": ["ausencia"],
    "pessoas": ["Maria Silva", "João Reis"],
    "recorte": {"tipo": "medico"},
    "periodo": {"inicio_dia": 13, "fim_dia": 22},
    "saida": ["resposta", "pdf"]
  },
  "catalogo": {
    "versao": 1,
    "hoje": "2026-12-26",
    "saidas": ["resposta", "lista", "pdf", "csv"],
    "assuntos": {
      "ausencia": {
        "rotulo": "ausência",
        "descricao": "Lançamentos de ausências e atestados, total de lançamentos e dias, por tipo.",
        "filtros": {
          "empresa": null,
          "praca": null,
          "posto": null,
          "tipo": {
            "medico": "Todos os tipos médicos (atestados e declarações)",
            "atestado": "Atestado médico",
            "declaracao": "Declaração de comparecimento"
          },
          "situacao": {
            "aguardando_documento": "Aguardando documento do colaborador",
            "aguardando_decisao": "Aguardando decisao do DP",
            "aprovada": "Aprovada"
          }
        },
        "colunas": {
          "pessoa": "Pessoa",
          "tipo": "Tipo",
          "data": "Data",
          "data_fim": "Data final",
          "dias": "Dias",
          "dias_no_periodo": "Dias no período",
          "situacao": "Situação",
          "documento": "Documento"
        },
        "uma_pessoa": false,
        "colunas_com_periodo": ["dias_no_periodo"],
        "sentido_periodo": "recente"
      },
      "ferias": {
        "rotulo": "férias",
        "descricao": "Agendamentos de férias e saldo atual por pessoa ou posto.",
        "filtros": {
          "empresa": null,
          "praca": null,
          "posto": null,
          "situacao_ferias": {
            "agendado": "Agendado",
            "em_gozo": "Em gozo",
            "concluido": "Concluído"
          }
        },
        "colunas": {
          "pessoa": "Pessoa",
          "inicio": "Início",
          "fim": "Fim",
          "dias": "Dias",
          "dias_no_periodo": "Dias no período",
          "situacao": "Situação",
          "aviso_emitido": "Aviso emitido",
          "periodo_aquisitivo": "Período aquisitivo"
        },
        "uma_pessoa": false,
        "colunas_com_periodo": ["dias_no_periodo"],
        "sentido_periodo": "recente"
      },
      "escala": {
        "rotulo": "escala",
        "descricao": "Escala vigente e histórico de vínculos de escala.",
        "filtros": {"empresa": null, "praca": null, "posto": null},
        "colunas": {
          "pessoa": "Pessoa",
          "escala": "Escala",
          "horario": "Horário",
          "posto": "Posto",
          "de": "De",
          "ate": "Até"
        },
        "uma_pessoa": false,
        "colunas_com_periodo": [],
        "sentido_periodo": "recente"
      },
      "cadastro": {
        "rotulo": "cadastro",
        "descricao": "Cadastro atual e situação das pessoas.",
        "filtros": {
          "empresa": null,
          "praca": null,
          "posto": null,
          "situacao_cadastro": {
            "ativo": "Ativo",
            "afastado": "Afastado",
            "ferias": "Em ferias",
            "desligado": "Desligado"
          }
        },
        "colunas": {
          "matricula": "Matrícula",
          "nome": "Nome",
          "empresa": "Empresa",
          "posto": "Posto",
          "escala": "Escala",
          "sistema": "Plataforma",
          "situacao": "Situação",
          "admissao": "Admissão"
        },
        "uma_pessoa": false,
        "colunas_com_periodo": [],
        "sentido_periodo": "recente"
      },
      "conselho_escala": {
        "rotulo": "conselho de escala",
        "descricao": "Qual escala se aplica melhor à pessoa segundo as batidas e propostas abertas.",
        "filtros": {"empresa": null, "praca": null, "posto": null},
        "colunas": {"pessoa": "Pessoa", "conselho": "Conselho"},
        "uma_pessoa": true,
        "colunas_com_periodo": [],
        "sentido_periodo": "recente"
      },
      "conselho_ferias": {
        "rotulo": "conselho de férias",
        "descricao": "Até três datas para dar férias, com avisos e colegas fora.",
        "filtros": {
          "empresa": null,
          "praca": null,
          "posto": null,
          "dias": [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30]
        },
        "colunas": {
          "pessoa": "Pessoa",
          "inicio": "Início",
          "fim": "Fim",
          "dias": "Dias",
          "avisos": "Avisos",
          "fora": "Colegas fora"
        },
        "uma_pessoa": true,
        "colunas_com_periodo": [],
        "sentido_periodo": "proximo"
      }
    },
    "periodos": [
      null,
      {"inicio": "2026-12-13"},
      {"inicio": "2026-12-13", "fim": "2026-12-22"},
      {"inicio_dia": 13},
      {"inicio_dia": 13, "fim_dia": 22},
      {"mes": 12},
      {"ano": 2026},
      {"mes": 12, "ano": 2026},
      {"mes": 12, "inicio_dia": 13},
      {"mes": 12, "ano": 2026, "inicio_dia": 13, "fim_dia": 22}
    ],
    "regra_periodo": "Os períodos são exemplos de forma. Use as datas pedidas; sem período, use null. Sem mês, vale o início mais recente ou o próximo, conforme o assunto. O intervalo de datas é inclusivo.",
    "periodo_por_assunto": {
      "por_assunto": {
        "ausencia": {"inicio_dia": 13},
        "conselho_ferias": {"inicio_dia": 13}
      }
    },
    "recortes_pessoa": "Empresa, praça e posto aceitam ID ou nome cadastral exato."
  }
}
```

Exemplo de corpo devolvido pelo serviço para a continuidade ilustrada. `app/core/views_ia.py:1017`.

```json
{
  "pedido": {
    "assunto": ["ausencia"],
    "pessoas": ["Maria Silva", "João Reis"],
    "recorte": {
      "tipo": "medico",
      "posto": "Jardim"
    },
    "periodo": {
      "inicio_dia": 13,
      "fim_dia": 22
    },
    "saida": ["resposta", "pdf"]
  }
}
```

Os filtros são cumulativos. As duas pessoas continuam sujeitas ao recorte solicitado e à visibilidade do usuário. `app/core/ia_catalogo.py:798`.

Retornos compatíveis com o serviço anterior e com a recusa nova, respectivamente. `app/core/views_ia.py:1024`.

```json
{"resposta": "A fila tem 3.", "motivo": "ok"}
```

```json
{"motivo": "fora_do_catalogo"}
```

A compatibilidade do serviço novo recebendo o corpo antigo está representada no duble. A implementação real desse lado pertence à sessão. `app/core/tests/test_ia_catalogo_chat.py:339`.

## Testes e RED esperado [nao verificado]

A tabela descreve o motivo esperado de cada RED. A execução fica para o Code [nao verificado].

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_ia_catalogo_chat.py:73` | Resposta do modelo em vez da contagem oficial, ausência de auditoria ou escrita indevida. |
| `:96` | Perda de pessoa, período, duração ou seleção de colunas. |
| `:110` | Conselho ausente ou repetição textual das linhas. |
| `:127` | Relatório, lista ou arquivo interceptado pelo intake. |
| `:139` | Ação legítima com menção a lista ou arquivo desviada ao serviço. |
| `:155` | Homônimo escolhido automaticamente ou desempate inválido. |
| `:174` | Perda da segunda ambiguidade ou ampliação dos candidatos. |
| `:191` | Pendência sobrevivendo a pergunta nova. |
| `:201` | Seleção de pessoa cuja visibilidade foi revogada. |
| `:210` | Perda da continuidade após recusa ou reaproveitamento indevido depois de trocar pessoas. |
| `:226` | Novo desempate apesar da mesma lista de pessoas. |
| `:236` | Continuidade indevida após resposta convencional. |
| `:246` | Relatório preenchendo a data de uma ação em andamento. |
| `:258` | Confirmação de proposta anterior à consulta. |
| `:272` | Permissão concedida pela união das ações. |
| `:283` | Pedido torto ou assunto desconhecido sem recusa apropriada. |
| `:293` | Regressão do serviço antigo ou indisponibilidade. |
| `:301` | Resultado longo voltando ao modelo, inclusive com lembrete e sessão nova. |
| `:326` | Entrega de dado diante de falha na auditoria. |
| `:333` | Pessoa inexistente sem sugestão de nomes semelhantes. |
| `:339` | Texto ou proposta do modelo prevalecendo sobre o pedido estruturado. |
| `:362` | Fala parcialmente cortada, com marca preservada, chegando ao serviço. |
| `:373` | Resultado guardado na sessão ou perda dos parâmetros de desempate. |
| `test_ia_catalogo.py:1016` | Divergência entre descritor e validação, ou ausência de novo tipo médico cadastrado. |
| `test_ia_catalogo.py:1040` | Crescimento de consultas entre janelas de 30 e 300 dias na montagem sem escala. |
| `ferias/test_a3_situacao_de_ferias.py:815` | Divergência dos avisos oficiais em 60 dias, inclusive recusa, folga, feriado e colisões. |

## Casos de origem

Exemplos ilustrativos, derivados das montagens dos testes, sem prova de execução [nao verificado]. [nao verificado]

**(b) Quantos atestados tem Maria Silva?** (`app/core/tests/test_ia_catalogo_chat.py:73`)

> Maria Silva tem 1 lançamento médico, 14 dias, desde 10/02/2026, no histórico inteiro. Por tipo: Atestado médico: 1 lançamento, 14 dias. Aguardando documento: 0. Aguardando decisão: 0. Férias e rejeitadas ficam fora.
>
> Pessoa: Maria Silva — Jardim | Tipo: Atestado médico | Data: 10/02/2026 | Data final: 23/02/2026 | Dias: 14 | Situação: Aprovada | Documento: Não
>
> Consultado no sistema em 26/12/2026 às 12:30.

**(c) Relatório de atestados da Maria e do João, dias 13 a 22.** (`app/core/tests/test_ia_catalogo_chat.py:96`)

> Maria Silva, João Reis têm 2 lançamentos médicos, 11 dias, no período de 13/12/2026 a 22/12/2026. Por tipo: Atestado médico: 2 lançamentos, 11 dias. Aguardando documento: 0. Aguardando decisão: 0. Férias e rejeitadas ficam fora.
>
> Pessoa: Maria Silva — Jardim | Data: 13/12/2026 | Dias no período: 10  
> Pessoa: João Reis — Lago | Data: 22/12/2026 | Dias no período: 1
>
> Consultado no sistema em 26/12/2026 às 12:30.

## Mutantes para certificação

Trechos atuais e respectivas substituições propostas. Morte dos mutantes [nao verificado].

| Nº | Sítio | Antes → depois |
|---|---|---|
| 1 | `views_ia.py:1001` | `'catalogo': descritor(agora.date())` → retirar a chave. |
| 2 | `views_ia.py:1017` | `if 'pedido' in dados:` → `if False:`. |
| 3 | `ia_catalogo.py:575` | Tipos provenientes de `CAT.choices_vigentes()` → lista fixa. |
| 4 | `intake.py:234` | `or pede_relatorio(t)` → retirar essa condição. |
| 5 | `intake.py:213` | Verificação do verbo explícito de ação → `return True`. |
| 6 | `views_ia.py:991` | `not _ik.pede_relatorio(pergunta) and _completar_intake(...)` → `_completar_intake(...)`. |
| 7 | `views_ia.py:897` | Guardar refs dos candidatos na ordem apresentada → `refs = []`. |
| 8 | `views_ia.py:925` | `refs[n - 1]` → `refs[0]`. |
| 9 | `views_ia.py:927` | Busca limitada por `pk__in=refs` → busca em todos os colaboradores. |
| 10 | `ia_catalogo.py:822` | Restringir candidatos aos achados no desempate → retirar a interseção. |
| 11 | `ia_catalogo.py:827` | Conferir escolha entre candidatos visíveis → aceitar diretamente a referência fornecida. |
| 12 | `views_ia.py:918` | `session.pop(PENDENCIA_CATALOGO_NA_SESSAO, None)` → `session.get(...)`. |
| 13 | `views_ia.py:1019` | Comparação da lista ordenada de pessoas → reaproveitar escolhas sempre. |
| 14 | `views_ia.py:1027` | Retirar o `pop` do último pedido após resposta convencional. |
| 15 | `views_ia.py:1003` | Retirar o envio de `pedido_anterior`. |
| 16 | `views_ia.py:973` | Retirar o descarte da proposta anterior. |
| 17 | `views_ia.py:88` | Retirar a exclusão da fala marcada antes do corte do histórico. |
| 18 | `ia_catalogo.py:670` | `restantes = 10` → `restantes = 1000`. |
| 19 | `ia_catalogo.py:672` | Condição `frase_completa` → `if False:`. |
| 20 | `ia_catalogo.py:754` | `estrito=True` → `estrito=False`. |
| 21 | `ia_catalogo.py:550` | Chamada plural → chamadas singulares por candidata. |
| 22 | `ferias/situacao.py:101` | Retirar `not f.get('recusa')` da identificação de descanso. |
| 23 | `ferias/situacao.py:381` | `if colisoes == 3:` → `if False:`. |
| 24 | `ia_catalogo.py:317` | `abs(s["saldo_negativo"])` → `s["saldo_negativo"]`. |
| 25 | `ia_catalogo.py:462` | Formatação de data de aplicação → exibir diretamente `p["aplicar_desde"]`. |

## Escopo restante

- PDF, CSV, download autenticado e clique pertencem à parte seguinte. `x_1_aval.txt`, item (6).
- Interpretação da frase, precedência na mensageria, diário e golden pertencem à sessão. `x_1_aval.txt`, itens (10) e (11).
- O navegador atualmente corta a quantidade de turnos. O teste também cobre um texto cortado que conserva a marca. A identificação de um texto arbitrariamente truncado que perdeu a marca, em sessão nova, permanece [nao verificado]. `app/templates/core/_copiloto.html:176`, `app/core/views_ia.py:84`.
- Garantia integral do custo de D-11 permanece pendente pelo achado acima.
- Certificação do RED-CERTO, mutantes, suíte inteira e prova em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`app/core/ia_catalogo.py:580`, `app/ferias/situacao.py:323`; testemunha=`app/ponto/precedencia.py:333`, `app/core/observ.py:94`; RED=`app/core/tests/test_ia_catalogo_chat.py:73`, `app/ferias/test_a3_situacao_de_ferias.py:815`; quem-mais-le=`app/ferias/views.py:528`, `app/api/views_mensageria.py:840`; juízes novos=0; padrão=Single Source of Truth / Clock Injection / Policy Enforcement Point (`app/docs/GLOSSARIO.md:11,20,33`).

## 26/12 03:39 · sessao 7dbc442a1300 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: sessao regenerar diagrama e conferir RED, mutantes e suite | onde: app/chamados/services/fio.py:1123

## Alterações por arquivo

| Arquivo | Alteração |
|---|---|
| `app/chamados/services/fio.py:1114` | Um único sítio de transição atende as duas ordens de resposta. |
| `app/chamados/services/apresentacao_resposta.py:27` | Propriedade `validada` delega à autoridade existente. |
| `app/chamados/services/resolver_caso.py:75` | Leitura da validação, status do catálogo e quatro imports locais. |
| `app/chamados/views_resolver.py:175` | Dois imports de `ponto` deslocados para `pessoa`. |
| `app/templates/chamados/partials/_js_resolver.html:39` | Uma função encontra a próxima pessoa por `data-pessoa`. |
| `app/chamados/tests/test_resolver_decide.py:144` | Dois testes de falha na gravação da nota. |
| `app/core/tests/test_smoke_resolver.py:392` | Teste da retirada da pessoa do meio nas duas cascas. |

### Decisões

- **I-1.** Comparado com `56517eafc:app/chamados/services/fio.py:1084`. O fio mantém nota, estado e aviso. A gaveta usa transação, guarda da decisão, estado, nota e aviso após commit. A chamada E08 conserva inclusive o texto literal exigido pelo manifesto. `app/chamados/services/fio.py:1114`, `app/chamados/tests/e4b_c12_sitios.json:436`.
- **I-2.** Escolhida `_resposta_validada`, cuja finalidade declarada inclui servir aos leitores da tela. Ela consulta `DecisaoPergunta.composta`, considerando a validação vigente pelos atos. A propriedade em `RespostaParaTela` reutiliza essa autoridade. `app/chamados/services/declaracao_texto.py:217`, `app/chamados/models.py:5158`, `app/chamados/services/apresentacao_resposta.py:27`.
- **I-3.** Escolhido `COBRANCA`, que representa os estados em que alguém deve agir, exatamente o caso dos botões da régua. `app/chamados/catalogo/motor.py:25`, `app/chamados/services/resolver_caso.py:185`.
- **I-4.** O anexo aponta seis imports, todos deslocados para as funções consumidoras. `app/chamados/services/resolver_caso.py:128`, `app/chamados/services/resolver_caso.py:178`, `app/chamados/views_resolver.py:175`.
- **I-5.** A próxima pessoa é encontrada entre os elementos identificados por `data-pessoa`, na ordem da lista. A releitura guarda a próxima antes de retirar a linha atual. `app/templates/chamados/partials/_js_resolver.html:39`, `app/templates/chamados/partials/_js_resolver.html:124`.

## Os 12 vermelhos

O resultado esperado de cada cura decorre da leitura estática. A execução permanece [nao verificado].

| Nº | Contrato e localização | Acusação do anexo | Cura |
|---|---|---|---|
| 1 | `test_ninguem_julga_vitalidade_por_carimbo_cru` — `app/chamados/tests/test_contract_leitores_vitalidade.py:364` | Leitura de `validada_em` | Autoridade existente pela projeção. |
| 2 | `test_nenhuma_tupla_literal_de_status_fora_do_catalogo` — `app/chamados/tests/test_contract_status_literal.py:50` | Tupla literal | Uso de `COBRANCA`. |
| 3 | `test_MORDE_7o_fechador_de_sistema` — `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221` | Fechador adicional | Chamada restaurada em `processar_post_fio`. |
| 4 | `test_lista_fechada_bate_com_o_codigo` — `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171` | Sítio não listado | Identidade nominal restaurada. |
| 5 | `test_chamados_NAO_importa_ponto_no_topo` — `app/core/tests/test_contract_direcao_a16.py:112` | Seis imports de topo | Imports locais. |
| 6 | `test_MORDE_nenhum_js_novo_acha_elemento_por_posicao` — `app/core/tests/test_selo_js_por_posicao.py:14` | Três `nextElementSibling` | Busca compartilhada por atributo. |
| 7 | `test_MORDE_o_mmd_commitado_bate_com_o_codigo` — `app/core/tests/test_selo_diagrama_do_codigo.py:44` | MAPA divergente | Regeneração pela sessão, pendente conforme I-6. |
| 8 | `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` — `app/core/tests/test_selo_diagrama_do_codigo.py:85` | MAPA divergente após restauração | Mesma regeneração pendente. |
| 9 | `test_RED_um_subTest_por_sitio` — `app/chamados/tests/test_e4b_c12_selo.py:22` | E08 com zero chamadas | Uma chamada literal restaurada. |
| 10 | `test_RED_base_acusa_cada_sitio_S_pelo_id` — `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36` | E08 perdido | Identidade E08 recuperada. |
| 11 | `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` — `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:46` | E08 perdido | Sítio nominal recuperado. |
| 12 | `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` — `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` | E08 perdido | Chamada direta recuperada. |

## REDs acrescentados

- `test_erro_da_nota_no_fio_sobe_antes_de_mudar_estado_ou_avisar` — exige propagação da exceção, estado aberto, ausência de nota e dos dois avisos. `app/chamados/tests/test_resolver_decide.py:144`.
- `test_erro_da_nota_na_gaveta_desfaz_estado_e_nota_sem_aviso` — simula erro após gravar a nota, comprova a ordem pelo estado observado e exige rollback da nota e do encerramento. `app/chamados/tests/test_resolver_decide.py:154`.
- `test_encerrar_pessoa_do_meio_abre_a_seguinte_por_identidade` — três pessoas e uma linha intermediária sem `data-pessoa`. Exercita o botão Próxima pessoa, o encerramento da pessoa do meio, a abertura automática da seguinte e as pilulas. A busca anterior pelo irmão imediato falharia nesse cenário. `app/core/tests/test_smoke_resolver.py:166`, `app/core/tests/test_smoke_resolver.py:392`.

As duas recusas de estado já estavam cobertas pelos testes existentes em `app/chamados/tests/test_resolver_decide.py:102` e `app/chamados/tests/test_resolver_decide.py:112`. Os novos testes de erro na nota protegem comportamento preexistente, com RED esperado pelos mutantes abaixo. Execução [nao verificado].

## Nove mutantes para o Code

Trechos indicados no sentido **cura → mutante**.

| Nº | Antes | Depois | RED esperado |
|---|---|---|---|
| M1 | `transicionar_com_pauta(...)` no corpo de `processar_post_fio` | Reintroduzir a função interna `_mudar_o_estado` | Os seis contratos E08/O168. `app/chamados/services/fio.py:1123`. |
| M2 | `'' if tela.validada else SEM_RESPOSTA` | `'' if tela.validada_em else SEM_RESPOSTA` | Vitalidade. `app/chamados/services/resolver_caso.py:76`. |
| M3 | `status_local in COBRANCA` | `status_local in ('aberto', 'em_analise')` | Status literal. `app/chamados/services/resolver_caso.py:185`. |
| M4 | Import dentro de `pessoa` | Mover `from ponto.janelas import janela_atual` para o topo | A16. `app/chamados/views_resolver.py:176`. |
| M5 | Corpo de `proximaPessoa` seleciona por `data-pessoa` | Substituí-lo por `return linha?.nextElementSibling` | Selo JS e smoke da pessoa do meio. `app/templates/chamados/partials/_js_resolver.html:39`. |
| M6 | `_anotar()` legado antes do `try` | Mover a anotação para dentro do `try` | Erro da nota do fio deixa de propagar. `app/chamados/tests/test_resolver_decide.py:144`. |
| M7 | `with transaction.atomic() if estado_primeiro else nullcontext():` | `with nullcontext():` | Falha da nota deixa estado e nota gravados. `app/chamados/tests/test_resolver_decide.py:154`. |
| M8 | `transaction.on_commit(_avisar)` | `_avisar()` | Aviso antecipado. `app/chamados/tests/test_resolver_decide.py:136`. |
| M9 | Estado antes de `_anotar()` na gaveta | Mover a nota da gaveta para antes da transição | Estado ainda aberto quando a nota é gravada. `app/chamados/tests/test_resolver_decide.py:154`. |

Mutantes descritos para execução pelo Code **[nao verificado]**.

## Conferência da entrega

- Sintaxe Python conferida nos seis arquivos Python alterados.
- E08 conferido por AST, com uma chamada no corpo nominal e correspondência literal ao manifesto. `app/chamados/services/fio.py:1123`.
- Ausência dos padrões proibidos no trecho JavaScript conferida com as expressões de `app/core/selo_js.py:13`.
- `git diff --check` sem ocorrências. Alterações restritas aos sete arquivos acima.
- Node indisponível. Sintaxe JavaScript, navegador, REDs, mutantes e suíte inteira **[nao verificado]**. [nao verificado]

A regeneração do diagrama e a certificação ficam pendentes para a sessão.

## 26/12 03:36 · sessao 80a33a6e8110 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | decisao: reduzir | proximo: retirar o arquivo do col1023 e certificar o lote reduzido | onde: CLAUDE.md:277-283

## 1. O achado procede?

**Sim.** O teste afirma que o turno está aberto. A sonda fornecida demonstra que o período real tem saída. `app/ponto/tests/test_v3_col1023_particao_calculador.py:58`, `contraprova_l084/n.out:6`.

As quatro batidas gravadas pelo teste são: [nao verificado]

| Dia | Entrada | Saída |
|---|---|---|
| 05/11 | 12:00:10.856 | 20:22:03.639 |
| 06/11 | 10:00:07.385 | 18:20:57.797 |

Fonte: `app/ponto/tests/test_v3_pausa_l084.py:73-80`.

O percurso de `_fechar_aberto_na_pausa_sem_volta` é o seguinte:

- Em 05/11, a saída das 20:22 tem batidas posteriores. Caso absorvida como intervalo, pode ser recuperada como saída definitiva. `app/ponto/turnos.py:1151-1173`.
- Em 06/11, a saída das 18:20 está a aproximadamente 21 minutos do marco da pausa. O pareador pode absorvê-la e carimbá-la com `_intra_dur=True`. `app/ponto/turnos.py:1363-1384`.
- Com somente quatro batidas, `_ult_fato()` devolve 06/11 às 18:20:57.797. A condição `_last.timestamp >= _ult_fato()` conserva o turno aberto. `app/ponto/turnos.py:1141-1160`.
- Com a entrada posterior de 12/11 às 10:00:05.982, essa condição deixa de valer. A duração de 500,8402 minutos passa pelas guardas de duração e o turno recebe `saida=_last, aberto=False`. `app/ponto/turnos.py:1161-1173`.

Uma correção numérica ao laudo x_1: o teto implementado é **500 + 240 = 740 minutos**, pois `_teto_da_jornada` calcula a distância entre os marcos 14:40 e 23:00. Os 500,8402 minutos cabem nesse teto. `app/ponto/turnos.py:74-90`, `app/escala/utils.py:85-109`.

| Resultado em 06/11 | Quatro batidas | Com o fato posterior |
|---|---:|---:|
| Turno aberto | Sim | Não |
| Trabalhado | 500,8402 min | 500,8402 min |
| Desconto cadastral | 0 | 0 |
| Relidos | 0 | 1 |
| Abertos | 1 | 0 |
| Dia publicado pelo calculador | Não | Sim | [nao verificado]

Fontes: `app/ponto/tests/test_v3_col1023_particao_calculador.py:58-128`, `app/ponto/calculador/periodo.py:661-667`, `app/ponto/calculador/periodo.py:822`, `contraprova_l084/n.out:6`, `roda_dados2/sombra.log:770-790`, conforme x_1. A execução da fixture com a quinta batida está [nao verificado].

O fechamento de produção fornece a última batida apurável, inclusive fora da janela. O teste omite essa alimentação. `app/ponto/services/fechamento.py:869-872`, `app/ponto/services/fechamento.py:345-348`, `app/ponto/services/fechamento.py:1010`, `app/ponto/turnos.py:3032-3038`.

## 2. É da mesma classe do bloqueio anterior?

**Não.**

- **x_2, B1:** «bloqueio por entrega obrigatória incompleta». Faltava cobrar a identidade do dia na acusação de CxR. A versão atual passou a cobrá-la com pino e gêmeo próprios. `app/ponto/tests/test_v3_l084_turno_fechado.py:109-125`, `app/docs/PROMPTS.md:1482`.
- **x_1, B1:** «O caso de origem do lote já sai certo no calculador [...]. O lote registra o contrário». A montagem atribui ao caso nominal um estado diferente daquele demonstrado pela sonda. `app/ponto/tests/test_v3_col1023_particao_calculador.py:53-79`, `contraprova_l084/n.out:6-7`.

São causas distintas. O teto gasto continua determinando o rito aplicável. `CLAUDE.md:222-235`.

## 3. Decisão pelo teto

**Reduzir aos três arquivos aprovados.** A ENTRADA-DE-OBRA item (5) autoriza expressamente reduzir ao que cabe no teto. A própria obra já teve essa saída aplicada em 23/12. `CLAUDE.md:277-283`, `app/docs/RELATO.md:1743`.

Tirar integralmente o arquivo do col1023 é uma redução de escopo. A construção realizada dentro do teto permanece aproveitável nos outros três arquivos. `CLAUDE.md:231-235`.

| Arquivo que permanece | Cobertura preservada |
|---|---|
| `test_v3_intra_dia_misto.py` | Intra de 60/100 min, dois pinos e dois gêmeos. `app/ponto/tests/test_v3_intra_dia_misto.py:76-90` |
| `test_v3_justificativa_sem_aprovacao.py` | Justificativas pendente e rejeitada, abono zero no dia e no mês. `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:66-75` |
| `test_v3_l084_turno_fechado.py` | Turno fechado, 300 minutos, CxR, identidade do dia, controles e dois pinos com gêmeos. `app/ponto/tests/test_v3_l084_turno_fechado.py:48-151` |

Nenhum dos três importa o arquivo retirado. Seus auxiliares vêm dos testes do lote 2. Cada classe possui sua própria montagem. `app/ponto/tests/test_v3_intra_dia_misto.py:19-42`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:18-41`, `app/ponto/tests/test_v3_l084_turno_fechado.py:25-45`.

Os três satisfazem seus respectivos itens do contrato x_3. A leitura final x_1 aprova expressamente a alternativa de preservá-los. O limite de cobertura do dia misto continua declarado no próprio teste. `app/ponto/tests/test_v3_intra_dia_misto.py:1-8`.

A redução retira somente testes. Seu impacto financeiro direto é zero. A quantidade de pessoas atualmente afetadas pelas divergências registradas nos pinos permanece [nao verificado]. `CLAUDE.md:249-253`, `app/docs/BACKLOG.md:1781`.

A junção reduzida deve passar pelos portões de certificação correspondentes à sua árvore. A inteira verde de 22.062 pertence à junção anterior. `CLAUDE.md:175-178`, x_4, registro de 26/12 às 02:52. Nova certificação [nao verificado]. [nao verificado]

## 4. Destino do saldo

### Col1023 com turno fechado

Registro no saldo da **V3-BATERIA-DE-CASOS-PELA-REGRA**, dono ESTRUTURA/V3 para a cobertura pendente da partição e publicação. O deslocamento da jornada tem dono CADASTRO, pela L-099. `app/docs/BACKLOG.md:1781`, `app/docs/LEIS.md:124`.

Os testes do lote 2 continuam cobrindo os 500 minutos inteiros e o desconto zero, com e sem janela. `app/ponto/tests/test_v3_pausa_l084.py:124-134`.

A questão residual de intra e HE permanece registrada como questão de LEI, conforme x_1, fila 4, e x_3, perguntas de lei. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:3996`.

### Dia efetivamente aberto com par fechado

Destino: **O280/V3, dono ESTRUTURA**, como saldo da bateria pela regra R3. `app/docs/BACKLOG.md:1780-1781`, `app/docs/PROMPTS.md:1356-1358`.

**Existe produtor em código de produção.** O próprio motor:

1. Cria um período aberto com saída `None`. `app/ponto/motor_calculo_v2.py:3640-3643`.
2. Recupera os pares fechados pelo juiz de turno. `app/ponto/turnos.py:592-605`.
3. Credita seus minutos ao período aberto, preservando a ausência da saída. `app/ponto/motor_calculo_v2.py:2931-2989`.

O fechamento chama esse motor e entrega seu resultado ao calculador. `app/ponto/services/fechamento.py:419-424`, `app/ponto/services/fechamento.py:1526-1549`.

Há inclusive o precedente do col349, 07/10, com 357 minutos creditados e o turno efetivamente aberto. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131-141`, `app/docs/PROMPTS.md:1358`.

**O defeito estrutural existe no código atual.** A alimentação entrega o período como par sem saída. O núcleo descarta esse par antes da soma. Se for o único período do dia, o dia pode desaparecer do universo de rubricas. `app/ponto/calculador/alimentacao.py:96-106`, `app/ponto/calculador/nucleo.py:118-127`, `app/ponto/calculador/alimentacao.py:558-565`.

A incidência atual em produção e seu impacto em colaboradores e minutos por competência estão [nao verificado].

Os dois saldos ficam registrados no BACKLOG e no RELATO, conforme a ENTRADA-DE-OBRA, sem abrir obra. `CLAUDE.md:282-283`.

## 5. Aval CODEX-VOLTOU-2612-0045

**Sim.** A redução entrega três dos quatro itens do saldo solicitado no BACKLOG, respeitando o teto da obra. O aval pede o saldo «em curso», conforme x_4, item (3) e PRONTO. `app/docs/BACKLOG.md:1781`, `CLAUDE.md:277-283`.

Ficam devendo a certificação nominal da partição e publicação do col1023 fechado e a cobertura própria do crédito R3 no calculador para um dia realmente aberto. `app/ponto/calculador/periodo.py:661`, `app/ponto/calculador/nucleo.py:121-124`.

## 6. Mensagem de merge corrigida

Os seguintes trechos de x_4 precisam mudar.

**Título**

> Merge V3-BATERIA terceiro lote (@HASH_REDUZIDO@): três casos do saldo e o dia da acusação, pela resposta da regra

O hash reduzido está [nao verificado].

**Descrição dos casos**

Retirar integralmente a frase sobre o col1023. Os três casos restantes constam em `app/ponto/tests/test_v3_intra_dia_misto.py:1-8`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:1-6` e `app/ponto/tests/test_v3_l084_turno_fechado.py:1-9`.

**Descrição dos pinos**

> O que o código de hoje não cumpre fica pinado em quatro casos, com o gêmeo medido ao lado: a intra do dia misto sai zero nos dois cenários, realizado_do_dia desconta 60 na L-084 fechada e a acusação sai sem o dia. Só testes. Nenhuma linha de produção muda. [nao verificado]

`app/ponto/tests/test_v3_intra_dia_misto.py:76-90`, `app/ponto/tests/test_v3_l084_turno_fechado.py:109-125`, `app/ponto/tests/test_v3_l084_turno_fechado.py:143-151`.

**Leituras e certificação**

> Verificador Codex: achado de identidade do dia curado. Leitura final da junção original reprovada pela montagem do col1023. Escopo reduzido pelo rito do teto. Suíte inteira @NUMEROS@. Leitura final da árvore reduzida @LAUDO@. Bateria de selos de host @SELOS@. [nao verificado]

Fontes: x_1, x_2 e x_4. Os novos resultados estão [nao verificado].

A conta esperada da redução é 22.062 − 6 = **22.056 testes**, com 40 − 2 = **38 falhas esperadas**. A execução está [nao verificado]. `app/ponto/tests/test_v3_col1023_particao_calculador.py:85-128`, x_1, pergunta 4.

**CASO-DE-ORIGEM**

> CASO-DE-ORIGEM: col428, 25/09, comp 10, variantes de justificativa pendente e rejeitada -> previsto 660 min, realizado 589 min, abono sem aprovação zero no dia e no mês.

`app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:1-6`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:66-75`, `app/docs/CORTES.md:735`, `CLAUDE.md:46-48`.

**LEI-AKITA**

> LEI-AKITA: origem=app/ponto/tests, testemunha=as portas reais do ponto e da folha, RED=os quatro casos com expectedFailure e os mutantes certificados no recorte reduzido, quem-mais-le=nenhum codigo de producao, juizes novos=0, padrao=n/a (medida)

Os mutantes M4 e M5 pertenciam ao arquivo retirado, conforme x_2, F2. A conta dos mutantes remanescentes é cinco. Sua certificação na árvore reduzida está [nao verificado].

---

Leitura realizada sobre os arquivos da cópia, sem escrita. A identidade Git do conteúdo entregue está [nao verificado], pois a cópia não disponibiliza os metadados Git.

DECIDIDO PELA LEI ENTRADA-DE-OBRA (5), CLAUDE.md:277-283: reduzir aos tres arquivos aprovados, registrar o saldo e certificar a reducao | contestavel

## 26/12 02:48 · sessao de1ae87bbc78 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, Ruff e suíte | onde: app/core/tests/test_ia_catalogo.py:680

## Entrega por arquivo

| Arquivo | Alteração |
|---|---|
| `app/core/ia_catalogo.py:393` | Conselho de escala com percentuais, evidências, proposta e permissão de correção. |
| `app/core/ia_catalogo.py:467` | Contagem de colegas distintos do mesmo posto, respeitando a visibilidade. |
| `app/core/ia_catalogo.py:482` | Conselho de férias, ordenação das datas e parada antecipada. |
| `app/core/ia_catalogo.py:282,328` | Retoques da parte (b) no saldo de férias e no consumo do `groupby`. |
| `app/core/ia_acoes.py:53` | Ações individuais dos dois assuntos novos. |
| `app/core/intake.py:191` | Fonte compartilhada dos padrões de férias. |
| `app/core/views_ia.py:502` | A ação de férias passa a consultar a fonte compartilhada. |
| `app/core/tests/test_ia_catalogo.py:616,680` | Correção dos nomes ambíguos do teste anterior e 20 testes novos. |

Os cinco arquivos passaram por `ast.parse` e `git diff --check`. Os testes iniciais foram escritos antes da cura, com complementos durante a revisão. Execução do RED-CERTO, mutantes, Ruff e suíte [nao verificado]. [nao verificado]

## Testes e RED esperado [nao verificado]

As falhas abaixo são expectativas para certificação pelo Code [nao verificado]. Todos os caminhos da tabela referem-se a `app/core/tests/test_ia_catalogo.py`.

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `:680` origem escala | Ausência do conselho ou divergência dos percentuais, dias, mudança e vigência do propositor. |
| `:695` escala sem permissão de corrigir | Oferta de correção a quem possui somente leitura. |
| `:705` grade por dia | Caminho incorreto da tela ou oferta indevida de aplicação. |
| `:717` horário discordante com batidas | Perda da proposta de horário errado no dia certo. |
| `:747` mais de uma proposta | Escolha diferente da primeira proposta ou omissão da existência da outra. |
| `:757` recusa recente | Reapresentação da proposta recusada ou afirmação de que a escala atual é a melhor. |
| `:779` diagnóstico | Omissão da janela, paridade, troca de ritmo, folga ou pausa sem cadastro. |
| `:793` origem férias | Ordenação incorreta, colega invisível contado ou exposição de informação médica. |
| `:838` pessoa distinta | Contagem repetida do mesmo colega em dias diferentes, da própria pessoa ou de outro posto. |
| `:851` quantidade e período | Período mais recente escolhido, quantidade pedida ignorada ou duração inválida aceita. |
| `:871` padrões compartilhados | Divergência entre os padrões do chat e do conselho. |
| `:888` pontas inclusivas | Perda da única data admissível na janela. |
| `:897` sem saldo | Sugestão de datas sem saldo positivo ou saldo negativo omitido. |
| `:911` limites | Falta de distinção entre vencimento e prazo anterior ao aviso, ou ordenação indevida das primeiras datas. |
| `:931` sem posto | Apresentação de uma contagem de colegas sem posto conhecido. |
| `:940` períodos combinados | Resolução de janeiro e dezembro no mesmo sentido ou perda das datas na continuação. |
| `:960` parada antecipada | Resultado diferente da varredura completa ou consultas desnecessárias após três candidatas sem avisos. |
| `:974` pessoa e autorização | Leitura sem permissão, sem pessoa ou com duas pessoas. |
| `:990` somente auditoria | Escrita de negócio ou inclusão de resultado na trilha. |
| `:1003` frase de férias | Saldo negativo zero apresentado ou limite de concessão omitido. |

O teste anterior de consultas constantes conserva a comparação original. Os nomes agora usam números de dois algarismos, seguindo a montagem do teste irmão. `app/core/tests/test_ia_catalogo.py:308,616`.

## Exemplos ilustrativos de resposta

Nomes, datas e valores inventados [nao verificado].

### Conselho de escala

**Com proposta e permissão** — `app/core/ia_catalogo.py:422`

> Helena Duarte. Escala de hoje: Plantão diurno. A escala atual coincide com 20% dos dias batidos. A sugerida coincide com 100%, em cinco dias batidos. Mudar o dia em que o ciclo começa de 09/01/2027 para 24/12/2026. A sugestão valeria desde 01/12/2026. Se quiser corrigir, peça “corrigir a escala de Helena Duarte” para conferir e confirmar.

**Sem permissão de corrigir** — `app/core/ia_catalogo.py:438`

> A correção fica com quem tem permissão para editar escalas.

**Horário errado no dia certo** — `app/core/ia_catalogo.py:416`

> Os dias batidos coincidem com a escala, mas os horários divergem. Confira o horário do vínculo na tela de escala.

**Grade por dia** — `app/core/ia_catalogo.py:416`

> Nenhum modelo existente cobre os dias batidos. Confira a grade dia a dia no assistente de escala.

**Sem proposta aberta** — `app/core/ia_catalogo.py:446`

> Helena Duarte. Escala de hoje: Diurna. De 29/11/2026 a 26/12/2026, dias trabalhados: 3 em dias de trabalho e 8 em dias de folga. Houve troca de ritmo desde 10/12/2026. Nenhuma sugestão está aberta para esta pessoa.

### Conselho de férias

**Com saldo e datas sugeridas** — `app/core/ia_catalogo.py:496,544`

> Marcelo Nunes. Período aquisitivo mais antigo com saldo de 01/01/2026 a 31/12/2026, 14 dias de saldo. Sugestões para 14 dias (quantidade padrão).

| Início | Fim | Avisos | Colegas fora |
|---|---|---|---:|
| 28/01/2027 | 10/02/2027 | Sem avisos | 0 |
| 27/01/2027 | 09/02/2027 | Sem avisos | 1 |
| 29/01/2027 | 11/02/2027 | Sem avisos | 1 |

**Sem saldo** — `app/core/ia_catalogo.py:490`

> Marcelo Nunes. Sem saldo positivo para agendar férias. Saldo negativo de -5 dias.

**Prazo vencido** — `app/core/ia_catalogo.py:507`

> Limite de concessão vencido. Primeiras datas depois do aviso prévio, em ordem de calendário.

**Prazo anterior ao aviso prévio** — `app/core/ia_catalogo.py:509`

> Limite de concessão antes do primeiro início que o aviso prévio permite.

Nos dois últimos casos, são apresentadas até três datas com os respectivos avisos oficiais.

**Sem posto** — `app/core/ia_catalogo.py:500`

> Sem posto cadastrado, não dá para contar quem estará fora.

**Período pedido sem início disponível** — `app/core/ia_catalogo.py:520`

> Inícios solicitados em 13/01/2027. Nenhum início na janela solicitada.

## Custo por leitura

Contagem estática pelas chamadas dos leitores. Consultas SQL efetivamente executadas [nao verificado].

| Leitura | Custo identificado |
|---|---|
| Propostas de escala | Uma chamada restrita à pessoa. `app/core/ia_catalogo.py:395` |
| Escala vigente | Duas a três consultas adicionais para identificar a escala de hoje, inclusive quando a proposta pertence a um vínculo anterior. `app/escala/alimentacao.py:332` |
| Diagnóstico sem proposta | Uma chamada singular. Custo interno variável. `app/core/ia_catalogo.py:446` |
| Situação de férias | Três consultas principais, acrescidas das leituras por período e agendamento. `app/ferias/situacao.py:159,226,264` |
| Colegas fora | Até três consultas principais para IDs visíveis, férias e ausências da janela inteira. `app/core/ia_catalogo.py:467` |
| Avisos por candidata | Uma consulta de colisão e duas chamadas de `fatos_do_dia`. `app/ferias/situacao.py:99,309` |

**Caso comum:** três candidatas sem avisos exigem três chamadas de `avisos_de_agendamento`. Pela composição direta de `fatos_do_dia`, são aproximadamente 33 a 39 consultas nessa etapa, além das leituras iniciais. `app/ponto/precedencia.py:333-403`, `app/core/ia_catalogo.py:534`.

**Pior caso de 330 candidatas:** aproximadamente 3.630 a 4.290 consultas principais, acrescidas das consultas condicionais dos leitores. Ultrapassa 1.000. `app/ferias/situacao.py:309`, `app/ponto/precedencia.py:333-403`.

Proposta para trabalho posterior: acrescentar uma porta em lote na própria autoridade `avisos_de_agendamento`, reaproveitando a alimentação de `fatos_do_periodo` e a leitura de colisões da janela. A regra dos avisos continuaria na fonte oficial.

## Mutantes para certificação

Trechos atuais → substituições propostas. A morte dos mutantes permanece [nao verificado].

| Nº | Sítio | Mutação |
|---|---|---|
| 1 | `ia_catalogo.py:701` | `if faltam or (uma_pessoa and len(termos) != 1)` → `if False` |
| 2 | `ia_catalogo.py:395` | `propostas(hoje=hoje, colaborador_id=pessoa.pk)` → `propostas(hoje=hoje)` |
| 3 | `ia_catalogo.py:426` | Percentual `p["casa_hoje"]` → `p["casaria"]` |
| 4 | `ia_catalogo.py:438` | Julgamento da ação em `INTENCOES` → `if True` |
| 5 | `ia_catalogo.py:416` | Ramo `grade_por_dia` → acrescentar `resultado['acao'] = 'aplicar_proposta_escala'` |
| 6 | `ia_catalogo.py:399` | `p = abertas[0]` → `p = abertas[-1]` |
| 7 | `ia_catalogo.py:459` | Frase de nenhuma sugestão aberta → afirmar que a escala atual é a melhor |
| 8 | `ia_catalogo.py:453` | Suprimir os três achados de ritmo, folga e pausa |
| 9 | `intake.py:200` | `pa = pas[0] if pas else None` → `pa = pas[-1] if pas else None` |
| 10 | `intake.py:205` | `dias or (min(30, pa.dias_saldo) if pa else 30)` → somente a quantidade padrão |
| 11 | `ia_catalogo.py:468` | `get_colaboradores_visiveis(user)` → `Colaborador.objects.all()` |
| 12 | `ia_catalogo.py:474` | Suprimir a contribuição de férias na contagem de colegas |
| 13 | `ia_catalogo.py:529` | `len(set().union(...))` → soma das contagens diárias |
| 14 | `ia_catalogo.py:526` | `fim.toordinal() + 1` → `fim.toordinal()` |
| 15 | `ia_catalogo.py:493,289` | Condições de saldo negativo → `if True` |
| 16 | `ia_catalogo.py:542` | `if not atrasado` → `if True`, ordenando por avisos também no prazo vencido |
| 17 | `ia_catalogo.py:529` | `else None` → `else 0` para pessoa sem posto |
| 18 | `ia_catalogo.py:654` | Sentido declarado no assunto → `sentido='recente'` |
| 19 | `ia_catalogo.py:540` | Suprimir o `break` após três candidatas sem avisos |
| 20 | `ia_catalogo.py:767` | Acrescentar uma segunda chamada de auditoria após a chamada existente |

## Escopo e decisões de construção

- Em pedidos com sentidos de período diferentes, `periodo.por_assunto` preserva as datas normalizadas na continuação. Pedidos com período comum conservam o formato anterior. `app/core/ia_catalogo.py:104,648`.
- A identificação da escala vigente usa o carregador oficial quando existe proposta aplicável, pois uma proposta pode pertencer a um vínculo anterior. `app/core/ia_catalogo.py:424`.
- A correção de escala continua passando pelo preview e pela confirmação existentes. `app/core/views_ia.py:603`.
- Rota, modelo, tela, diário e arquivos para download pertencem à parte seguinte, conforme o aval fornecido.
- Certificação pelo Code, verificador e prova em produção [nao verificado].

**LEI-AKITA:** origem=`app/core/ia_catalogo.py:393,482`, testemunha=`app/escala/services/propositor.py:382`, `app/ponto/services/diagnostico_escala.py:115`, `app/ferias/situacao.py:138,309`, RED=`app/core/tests/test_ia_catalogo.py:680,793`, quem-mais-le=`app/core/views_ia.py:502,579`, juízes novos=0, padrão=Single Source of Truth / Clock Injection / Policy Enforcement Point (`app/docs/GLOSSARIO.md:11,20,33`).

## 26/12 02:43 · sessao 4d2924b3b13c · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir contrato, mutante e suíte na pista | onde: app/templates/ponto/partials/_troca_de_plantao_botao.html:3

## Antes e depois

Trecho alterado da linha 3, antes:

```django
{% if na_gaveta %}data-troca-url="{% else %}onclick="abrirDrawer('Troca de plantão', '{% endif %}{{ troca_url }}?{% if troca_chamado %}chamado={{ troca_chamado|stringformat:'d' }}{% else %}colab={{ troca_colab|stringformat:'d' }}&amp;dia={{ troca_dia|date:'Y-m-d' }}{% endif %}{% if not na_gaveta %}'){% endif %}"
```

Depois:

```django
{% if na_gaveta %} data-troca-url="{{ troca_endereco }}"{% else %} onclick="abrirDrawer('Troca de plantão', '{{ troca_endereco }}')"{% endif %}
```

O endereço é montado uma vez com `firstof`, `add` e `force_escape`, recursos nativos do Django. Os espaços e o `&amp;` do HTML renderizado foram preservados por construção. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`

## Limpeza manual do contrato

O que sobra após `_so_html`:

```html
<button type="button" data-troca-de-plantao data-troca-url="X" onclick="abrirDrawer('Troca de plantão', 'X')" title="Registrar ou desfazer uma troca de plantão neste dia" style="cursor:pointer;font-size:9px;padding:1px 6px;border-radius:999px;background:#eef2ff;color:#3730a3;border:1px solid #c7d2fe;font-weight:700;line-height:1.2;white-space:nowrap;">Trocar</button>
```

Os seis nomes de atributos satisfazem `_NOME_OK`. Resultado esperado de `_Leitor.nomes_ruins`: `[]`. `app/core/tests/test_contract_template_bem_formado.py:49-70`

## Outros moldes conferidos

| Molde | Leitura manual |
|---|---|
| `app/templates/chamados/partials/_js_resolver.html:3` | Conteúdo dentro de `script`. |
| `app/templates/chamados/partials/_resolver_celula_he.html:2-5` | Aspas completas. |
| `app/templates/chamados/partials/_resolver_pessoa.html:4-156` | Atributos completos ou condições internas ao valor. |
| `app/templates/chamados/resolver.html:13-68` | Atributos completos. |
| `app/templates/colaboradores/partials/_calendario_grade.html:110-161` | A limpeza concatena `span` e `a` em `spana` na linha 110, porém os nomes dos atributos continuam válidos. |

Nenhuma outra ocorrência do mesmo defeito encontrada na leitura manual.

## Mutante

Restaurar a abertura condicional das aspas de `data-troca-url` e `onclick`, com fechamento compartilhado, na linha 3. O contrato deverá acusar novamente os atributos-lixo do RED fornecido. `app/core/tests/test_contract_template_bem_formado.py:162-167`

## Verificação

`git diff --check` passou. Somente o partial autorizado foi alterado. Renderização byte a byte, RED, mutante e suíte aguardam certificação do Code [nao verificado]. [nao verificado]

## 26/12 02:32 · sessao 0b13cbd7fb4a · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, conferir consultas e encaminhar ao verificador | onde: app/core/tests/test_ia_catalogo.py:326

## Entrega por arquivo

| Arquivo | Alteração |
|---|---|
| `app/core/ia_catalogo.py:108` | Projeção e identificação das pessoas compartilhadas pelos quatro assuntos. |
| `app/core/ia_catalogo.py:239` | Férias, com agendamentos, situação, saldo atual, limite de concessão e avisos oficiais. |
| `app/core/ia_catalogo.py:293` | Escalas agrupadas em trechos consecutivos segundo o vínculo oficial de cada dia. |
| `app/core/ia_catalogo.py:352` | Cadastro pelas colunas do Gerador, com escala vigente e contagem por situação. |
| `app/core/ia_catalogo.py:380` | Três assuntos novos e recusa do tipo férias em ausência. |
| `app/core/ia_acoes.py:53` | Ações individuais dos três assuntos novos. |
| `app/core/tests/test_ia_catalogo.py:326` | 17 testes novos, preservados os 19 da parte (a). |

Os três arquivos passaram por `ast.parse` e `git diff --check`. Os REDs iniciais foram escritos antes da implementação. Execução do RED-CERTO, suíte e mutantes [nao verificado]. [nao verificado]

## Testes e RED esperado [nao verificado]

As falhas abaixo são expectativas para certificação pelo Code [nao verificado]. Na base, os três novos assuntos ainda eram desconhecidos pelo catálogo.

| Teste em `app/core/tests/test_ia_catalogo.py` | O que acusa sem a cura |
|---|---|
| `:326` ausência recusa férias | Zero falso para férias. |
| `:333` frase por recorte | Enumeração de nomes sem pedido individual. |
| `:362` férias, janela e situação | Agendamentos fora do período, cancelados e duração incorreta na janela. |
| `:389` saldo atual | Perda do saldo negativo, do limite mais antigo ou dos avisos oficiais. |
| `:406` saldo por pessoa ou posto | Consultas individuais de saldo em empresa, praça ou cadastro inteiro. |
| `:437` escala por vínculo diário | Escolha da escala ativa em lugar da geradora, com trechos incorretos. |
| `:472` janela longa | Carga integral da janela ou divisão indevida de um trecho entre lotes. |
| `:492` dia sem vínculo | Desaparecimento dos dias sem escala ou fusão de vínculos distintos do mesmo modelo. |
| `:503` cadastro e Gerador | Escala vigente diferente da primeira ativa, ou divergência das colunas oficiais. |
| `:521` situações cadastrais | Desligados omitidos ou filtro ignorado. |
| `:537` privacidade e projeção | CPF, telefone, acessores copiados ou leitura de coluna omitida. |
| `:557` decisão sobre cada coluna | Coluna nova no Gerador sem decisão de inclusão ou exclusão. |
| `:565` ações individuais | Acesso por permissão de outro assunto. |
| `:580` assuntos combinados | Filtro próprio interferindo nos demais resultados. |
| `:596` homônimo invisível | Dados de pessoa fora do recorte autorizado. |
| `:616` consultas constantes | Aumento das consultas entre uma e nove pessoas. |
| `:636` projeção de férias e escala | Avaliação de colunas que ficaram fora da seleção. |

## Custo dos leitores

Leitura estática. Quantidades efetivamente executadas [nao verificado].

- **Escala:** `celulas_do_periodo` carrega a célula inteira, inclusive DNA, junto com o vínculo gerador. A unicidade é por pessoa e dia. `app/escala/alimentacao.py:54-86`, `app/escala/models.py:1994`.
- A consulta histórica usa lotes de até 366 dias. Para nove pessoas, cada lote pode carregar até **3.294 linhas de células**. Para N pessoas e D dias inclusivos, o pior caso total é N × D células, além dos vínculos candidatos. `app/core/ia_catalogo.py:293-330`.
- Cada lote utiliza as duas ou três consultas do carregador oficial. A busca do primeiro vínculo acrescenta uma consulta quando há pessoas citadas e nenhum período. `app/escala/alimentacao.py:346-370`, `app/core/ia_catalogo.py:295-309`.
- **Férias:** uma consulta para os agendamentos de todas as pessoas. Cada saldo individual custa três consultas principais, mais uma por período aquisitivo, uma por agendamento não cancelado e duas leituras de `fatos_do_dia` por agendamento vivo. Sem períodos, são três consultas. Com um período e um agendamento concluído, são cinco. `app/ferias/situacao.py:72-123,159-171,226-305`.
- **Cadastro:** reaproveita as pessoas carregadas pelo recorte. A coluna escala acrescenta duas ou três consultas em lote quando selecionada. `app/core/ia_catalogo.py:352-361`, `app/escala/alimentacao.py:332-370`.

## Exemplos ilustrativos

Nomes e valores inventados [nao verificado].

**Férias** — `app/core/ia_catalogo.py:239-284`

> Marcelo Dias: 2 agendamentos de férias, no histórico inteiro. Saldo de hoje (26/12/2026), por pessoa. Marcelo Dias: 20 dias de saldo, saldo negativo de -5 dias.

A resposta estruturada inclui os agendamentos, o limite de concessão e os avisos.

**Escala** — `app/core/ia_catalogo.py:293-350`

> Escala de hoje (26/12/2026): João Alves: Noturna. Consulta do primeiro vínculo de cada pessoa, quando houver, até hoje (26/12/2026).

| Pessoa | Escala | Horário | Posto | De | Até |
|---|---|---|---|---|---|
| João Alves | Diurna | 07:00–19:00 | Jardim | 20/12/2026 | 23/12/2026 |
| João Alves | Noturna | 19:00–07:00 | Jardim | 24/12/2026 | 26/12/2026 |

**Cadastro** — `app/core/ia_catalogo.py:352-377`

> 40 pessoas do posto Jardim: cadastro de hoje (26/12/2026): 28 ativas, 12 desligadas.

Os nomes ficam em `pessoas` e nas linhas das colunas selecionadas.

## Mutantes para certificação

Trechos atuais → substituições propostas. A morte dos 20 mutantes permanece [nao verificado].

| Nº | Sítio | Antes → depois |
|---|---|---|
| 1 | `ia_catalogo.py:384` | Predicado que exclui `ferias` → aceitar explicitamente esse tipo. |
| 2 | `ia_catalogo.py:116` | `_quem` respeita `citadas` → retornar sempre a lista de nomes. |
| 3 | `ia_catalogo.py:242` | `ferias_na_janela(de, ate, por_pessoa)` → queryset de agendamentos das mesmas pessoas, omitindo janela e exclusão dos cancelados. |
| 4 | `ia_catalogo.py:247` | Aplicar `situacao_ferias` → retirar o filtro. |
| 5 | `ia_catalogo.py:272` | `s['saldo_negativo']` → `0`. |
| 6 | `ia_catalogo.py:270` | Percorrer `s['periodos']` → percorrer `reversed(s['periodos'])`. |
| 7 | `ia_catalogo.py:267` | `if citadas or 'posto' in recorte` → `if True`. |
| 8 | `ia_catalogo.py:309` | Consultar cada par pessoa/dia → preencher todos os dias com o vínculo de hoje. |
| 9 | `ia_catalogo.py:318` | Unir trechos consecutivos entre lotes → desativar essa união. |
| 10 | `ia_catalogo.py:318` | Comparar a identidade do vínculo → comparar somente o modelo de escala. |
| 11 | `ia_catalogo.py:358` | Substituir o acessor de escala pelo vínculo vigente → conservar `_acc_escala` do Gerador. |
| 12 | `ia_catalogo.py:355` | Selecionar pela situação cadastral → `selecionadas = pessoas`. |
| 13 | `ia_catalogo.py:406` | Lista autorizada de colunas → acrescentar `cpf` e `telefone`. |
| 14 | `ia_catalogo.py:356` | Acessor oficial de nome → sobrescrever com `lambda p: p.nome`. |
| 15 | `ia_catalogo.py:495` | Julgar cada ação → `faltam = []`. |
| 16 | `ia_catalogo.py:445` | `.get(k)` → `.get(k, ())`, recusando filtros próprios de outro assunto. |
| 17 | `ia_catalogo.py:509` | `get_colaboradores_visiveis(user)` → `Colaborador.objects.all()`. |
| 18 | `ia_catalogo.py:482,559` | `select_related('empresa', 'posto__praca')` → retirar o carregamento conjunto, introduzindo consultas por pessoa. |
| 19 | `ia_catalogo.py:109` | Projetar somente `colunas` → avaliar todas as chaves de `valores`. |
| 20 | `test_ia_catalogo.py:557` | Colunas oficiais do Gerador → injetar em memória uma coluna fictícia `nova_coluna` sem decisão no catálogo. |

## Escopo restante

Conselhos de férias e escala, integração com o chat, PDF, CSV e modelo pertencem às partes seguintes do aval fornecido, itens (4), (6), (7) e (8).

A certificação da suíte, dos mutantes e a prova em produção permanecem [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`app/core/ia_catalogo.py:380`; testemunha=`app/ferias/services.py:49`, `app/ferias/situacao.py:138`, `app/escala/alimentacao.py:346`, `app/relatorios/views.py:1392`; RED=`app/core/tests/test_ia_catalogo.py:326`; quem-mais-le=`app/api/views_mensageria.py:828`, `app/relatorios/views.py:1492`; juízes novos=0; padrão=Single Source of Truth / Clock Injection / Policy Enforcement Point (`app/docs/GLOSSARIO.md:11,20,33`).

## 26/12 02:15 · sessao a072b7ab6b9f · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e encaminhar ao verificador | onde: app/core/tests/test_ia_catalogo.py:63

## Entrega por arquivo

| Arquivo | Alteração |
|---|---|
| `app/core/ia_catalogo.py:198` | Catálogo extensível com o assunto ausência. Validação, autorização, resolução de pessoas e períodos, leitura em lote, projeção e auditoria. |
| `app/core/ia_acoes.py:53` | Declaração de `ausencia → ver_ausencias`, preservando o MAPA e suas uniões. |
| `app/core/busca.py:119` | Parâmetro `visiveis` para busca restrita por nome ou CPF. Os chamadores anteriores conservam o comportamento padrão. |
| `app/core/tests/test_ia_catalogo.py:63` | 19 testes de contrato e comportamento. |

O arquivo inicial de testes foi escrito antes da implementação e ampliado durante a revisão. Os quatro arquivos passaram pela análise sintática com `ast.parse`. A execução do RED, dos mutantes e da suíte permanece [nao verificado]. [nao verificado]

## Decisões de construção

- A janela seleciona as raízes mediante `ausencias_do_dp`. Outra expressão do mesmo leitor fornece o histórico das raízes selecionadas, compondo uma única consulta SQL para todas as pessoas. A quantidade efetivamente executada será conferida pelo teste. `app/core/ia_catalogo.py:108-131`.
- A raiz rejeitada com filha viva conserva sua identidade para agrupamento. A primeira linha viva fornece os dados do lançamento, excluindo os dados da raiz rejeitada. `app/core/ia_catalogo.py:132-156`.
- Como a extração de `linha_do_tempo` exigiria alteração fora dos arquivos autorizados, a projeção utiliza `cartao_do_dia`, `veredito_do_lancamento` e a regra de duração indicada no aval. `app/core/ia_catalogo.py:91-105,144-158`.
- Para afastamento sem data final, a duração utiliza os dias registrados, conforme a linha do tempo. `app/core/ia_catalogo.py:155-158`.
- A continuação preserva as pessoas resolvidas, as escolhas e o período já convertido em datas, inclusive quando a resposta chega em outro mês. `app/core/ia_catalogo.py:322-350`.
- Empresa, praça e posto aceitam ID ou nome cadastral exato, independentemente de maiúsculas. Essa foi a forma escolhida para o contrato do recorte. `app/core/ia_catalogo.py:19-23,307-315`.
- A recusa por falta de ação registra os filtros conhecidos sem consultar o cadastro. Valores que dependeriam dessa consulta ficam sem confirmação na auditoria. `app/core/ia_catalogo.py:294-300`.

## Testes e RED esperado [nao verificado]

Todos os resultados abaixo são expectativas para certificação pelo Code [nao verificado].

| Teste | O que acusa sem a regra | [nao verificado]
|---|---|
| `catalogo_todo_assunto_tem_leitor_e_acao` | Declaração incompleta ou ação órfã. `test_ia_catalogo.py:63` |
| `origem_atestados_historico` | Contagem de filhas como lançamentos, perda de dias ou mistura de declarações e atestados. `:76` |
| `origem_relatorio_duas_pessoas` | Inclusão de terceira pessoa ou de dias fora do período. `:97` |
| `nome_repetido_preserva_pedido` | Escolha automática, perda de pessoa resolvida ou alteração do período na continuação. `:113` |
| `homonimo_fora_do_recorte` | Exposição de homônimo invisível, inclusive como semelhante. `:133` |
| `recorte_sem_pessoa` | Inclusão de pessoas fora do posto, praça ou empresa solicitados. `:147` |
| `sem_acao_assunto` | Consulta de ausência por usuário autorizado somente a cadastro. `:157` |
| `assuntos_combinados_acao_parcial` | Permissão concedida pela união OU das ações. `:170` |
| `tipo_medico_novo_no_cadastro` | Tipo médico cadastrado ignorado por lista fixa. `:183` |
| `raiz_fora_filha_dentro` | Perda da raiz anterior ao período ou divergência entre lançamento antigo e novo. `:192` |
| `mesmas_raizes_do_leitor` | Divergência da mesa do DP, inclusive na presença de rejeições e esperas. `:207` |
| `saude_projecao_antes_da_saida` | Exposição de descrição, documento, CPF, telefone ou avaliação de coluna não solicitada. `:226` |
| `auditoria_falha` | Resposta entregue sem auditoria estrita. `:245` |
| `auditoria_pedido_sem_resultado` | Auditoria sem autoria, referência ou pedido saneado. `:253` |
| `colunas_vazias_e_pedido_desconhecido` | Aceitação de campo, filtro, assunto, saída ou coluna desconhecida. `:263` |
| `periodos` | Datas erradas em faixas, viradas de mês e ano ou dias inexistentes. `:275` |
| `matricula_e_ref_so_na_busca_anterior` | Matrícula ou `colNNN` aceitos pelo catálogo, ou regressão na busca anterior. `:295` |
| `zero_explicito` | Ausência de frase explicativa quando não há lançamentos. `:302` |
| `consultas_constantes_uma_e_nove_pessoas` | Consultas que crescem com o número de pessoas. `:308` |

## Contrato

Entrada pública `consultar(user, pedido, hoje=hoje, escolhas=None)`. `app/core/ia_catalogo.py:288`.

Exemplo de pedido:

```json
{
  "assunto": ["ausencia"],
  "pessoas": ["Maria Silva", "João Reis"],
  "recorte": {"tipo": "medico"},
  "periodo": {"inicio_dia": 13, "fim_dia": 22},
  "saida": ["resposta", "pdf"]
}
```

Exemplo ilustrativo de resposta, considerando dois lançamentos fictícios e hoje em 26/12/2026. Estrutura definida em `app/core/ia_catalogo.py:133-195,356-367`.

```json
{
  "ok": true,
  "status": "respondido",
  "frase": "Maria Silva, João Reis têm 2 lançamentos médicos, 4 dias, no período de 13/12/2026 a 22/12/2026.",
  "pessoas": [
    {"ref": 101, "nome": "Maria Silva", "posto": "Jardim"},
    {"ref": 102, "nome": "João Reis", "posto": "Lago"}
  ],
  "periodo": {
    "inicio": "2026-12-13",
    "fim": "2026-12-22"
  },
  "saida": ["resposta", "pdf"],
  "resultados": {
    "ausencia": {
      "frase": "Maria Silva, João Reis têm 2 lançamentos médicos, 4 dias, no período de 13/12/2026 a 22/12/2026.",
      "totais": {
        "lancamentos": 2,
        "dias": 4,
        "desde": "2026-12-13",
        "aguardando_documento": 1,
        "aguardando_decisao": 0,
        "por_tipo": [
          {"tipo": "Atestado médico", "lancamentos": 1, "dias": 3},
          {"tipo": "Declaração de comparecimento", "lancamentos": 1, "dias": 1}
        ]
      },
      "colunas": [
        "pessoa", "tipo", "data", "data_fim", "dias",
        "dias_no_periodo", "situacao", "documento"
      ],
      "linhas": [
        {
          "pessoa": {"nome": "João Reis", "posto": "Lago"},
          "tipo": "Declaração de comparecimento",
          "data": "2026-12-18",
          "data_fim": null,
          "dias": 1,
          "dias_no_periodo": 1,
          "situacao": "Aguardando documento",
          "documento": "Não"
        },
        {
          "pessoa": {"nome": "Maria Silva", "posto": "Jardim"},
          "tipo": "Atestado médico",
          "data": "2026-12-13",
          "data_fim": "2026-12-15",
          "dias": 3,
          "dias_no_periodo": 3,
          "situacao": "Aprovada",
          "documento": "Sim"
        }
      ],
      "exclui": ["Férias", "Rejeitadas"]
    }
  }
}
```

Na ambiguidade, a resposta contém `status="escolher_pessoa"`, `indice`, `candidatos` e `pendencia`. Após a escolha humana, o chamador reapresenta `pendencia.pedido` com `pendencia.escolhas` acrescida da referência escolhida no índice correspondente. A visibilidade é conferida novamente. `app/core/ia_catalogo.py:316-350`.

## Mutantes para certificação

Trechos atuais e substituições propostas. A morte dos mutantes permanece [nao verificado].

| Nº | Sítio | Antes → depois |
|---|---|---|
| 1 | `ia_catalogo.py:198` | `'leitor': _ler_ausencias` → `'leitor': None` |
| 2 | `ia_catalogo.py:198` | Declaração de `filtros` → `'filtros': {}` |
| 3 | `ia_catalogo.py:198` | Declaração de `colunas` → `'colunas': ()` |
| 4 | `ia_acoes.py:53` | `'ausencia': 'ver_ausencias'` → `'fantasma': 'ver_ausencias'` |
| 5 | `ia_catalogo.py:294` | Julgamento individual → `faltam = [] if tem_acao(user, *(ACOES_CATALOGO[a] for a in assuntos)) else list(ACOES_CATALOGO.values())` |
| 6 | `ia_catalogo.py:294` | Compreensão de ações faltantes → `faltam = []` |
| 7 | `ia_catalogo.py:305` | `get_colaboradores_visiveis(user)` → `get_colaboradores_visiveis(user).model.objects.all()` |
| 8 | `ia_catalogo.py:340` | `parecidos(termos[ausentes[0]], visiveis=visiveis)` → `parecidos(termos[ausentes[0]])` |
| 9 | `ia_catalogo.py:308` | `if chave in recorte:` → `if False:` |
| 10 | `ia_catalogo.py:350` | `'escolhas': {k: p.pk for k, p in resolvidas.items()}` → `'escolhas': {}` |
| 11 | `ia_catalogo.py:80` | `inicio <= hoje` → `fim <= hoje` |
| 12 | `ia_catalogo.py:111` | `set(CAT.TIPOS_MEDICOS)` → `{'atestado', 'atestado_inss', 'declaracao'}` |
| 13 | `ia_catalogo.py:121` | `Coalesce('documento_referencia_id', 'pk', ...)` → `Coalesce('pk', 'documento_referencia_id', ...)` |
| 14 | `ia_catalogo.py:123` | `ausencias_do_dp(date.min, date.max)` → `Ausencia.objects.all()` |
| 15 | `ia_catalogo.py:105` | `return {c: valores[c]() for c in colunas}` → `return {c: valores[c]() for c in valores}` |
| 16 | `ia_catalogo.py:268` | `ator=user, estrito=True` → `ator=None, estrito=False` |
| 17 | `ia_catalogo.py:251` | Retirar `or not colunas` e a verificação de interseção; em `:360`, selecionar `colunas or item['colunas']` |
| 18 | `ia_catalogo.py:278` | `qs_colaborador(termo.strip(), visiveis=visiveis)` → `qs_colaborador(termo.strip())` |
| 19 | `ia_catalogo.py:194` | `'frase': frase` → `'frase': frase if n else ''` |
| 20 | `ia_catalogo.py:130` | `for a in historico:` → `for a in (a for p in pessoas for a in historico.filter(colaborador_id=p.pk)):` |

## Fora desta parte

- Férias, escala e cadastro ficam para as partes seguintes do aval. `app/core/ia_catalogo.py:198`.
- Interpretação da pergunta, armazenamento da continuação, diário, PDF, CSV e reautorização no download pertencem à integração posterior. O contrato já recebe a intenção de saída. `app/core/ia_catalogo.py:24,288`.
- Certificação do RED, mutantes, suíte inteira, medição de consultas e prova em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`core/ia_catalogo.py:198`; testemunha=`ponto/turnos.py:3473`; RED=`core/tests/test_ia_catalogo.py:63`; quem-mais-le=`core/busca.py:163`, `api/views_mensageria.py:1029`, `core/views_ia.py:244`; juizes novos=0; padrao=Policy Enforcement Point / Clock Injection / Single Source of Truth (`docs/GLOSSARIO.md:11,19,32`).

## 26/12 02:10 · sessao 784aef53abf0 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suíte na pista | onde: app/core/tests/test_smoke_resolver.py:325

## Entrega

- **D-1.** Após rejeitar a ausência, o teste exige exclusivamente Responder, com os dois botões previstos no aval. A segunda rejeição continua recusada. `app/chamados/tests/test_resolver_decide.py:620`
- **D-2.** O teste usa a gaveta real e confirma assunto, descrição e título das férias, preservando o sigilo do título médico. `app/chamados/tests/test_resolver_decide.py:958`
- **D-3.** Cobrar e Aceitar a batida exercitam os dois comportamentos de `data-mesmo-caso` pela gaveta real. `app/chamados/tests/test_resolver_decide.py:972`
- **D-4.** O dublê devolve os três campos de `da_pessoa`. As verificações da virada de competência foram preservadas. `app/chamados/tests/test_resolver_decide.py:836`
- **D-5.** O smoke recupera a pergunta emitida pelo cartório e registra a resposta pela porta existente. A contagem inicial considera também o chamado-pai, quando distinto. Continua exigindo batida gravada, redução exata das pílulas, retirada da linha e abertura da próxima pessoa nas duas cascas. `app/core/tests/test_smoke_resolver.py:325`
- **D-6.** Retirados `casos_contados_json` e `data-casos-contados`. O teste confere o contexto e o conteúdo do retrato assinado. `app/chamados/views_resolver.py:219`, `app/templates/chamados/partials/_resolver_pessoa.html:5`, `app/chamados/tests/test_resolver_decide.py:198`

O smoke aproveita os atributos existentes da barra compartilhada. `app/templates/core/_barra_gestao.html:67`

## Mutantes para o Code

| Ponto | Mutante proposto |
|---|---|
| D-1 | Suprimir `_responder()`. `app/chamados/services/resolver_caso.py:255` |
| D-2 | Retirar `com_resposta` do retorno de `da_pessoa`. `app/chamados/services/resolver.py:187` |
| D-3 | Retirar a condição que escreve `data-mesmo-caso`. `app/templates/chamados/partials/_resolver_pessoa.html:136` |
| D-4 | Usar o mês civil no lugar da competência da empresa. `app/chamados/views_resolver.py:205` |
| D-5 | Suprimir a aplicação do delta na pílula. `app/templates/chamados/partials/_js_resolver.html:97` |
| D-6 | Restaurar `data-casos-contados`. `app/templates/chamados/partials/_resolver_pessoa.html:5` |

## Verificação

AST e `git diff --check` passaram nos arquivos alterados. A suíte, os REDs, os mutantes e o Chromium permanecem [nao verificado], conforme o rito solicitado. [nao verificado]

## 26/12 01:57 · sessao 5d083d86b1cc · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 8fc304590c79b181eec4e03957dc4f7851ee42ff | proximo: colher suíte inteira e selos de host, incluindo inventário, para pouso | onde: CLAUDE.md:175

## 1. B1 curado

**Sim.** O caso novo cobra `(DIA, DIA)` nas acusações da releitura e do calculador. Seu gêmeo exige exatamente uma acusação em cada lista, confere a entrada real e somente então cobra `(None, None)`. `app/ponto/tests/test_v3_l084_turno_fechado.py:109-125`

A montagem comprova que o dia pertence ao turno efetivamente fechado. O gabarito decorre diretamente do aval de 26/10, que manda a V3 herdar o campo. `app/ponto/tests/test_v3_l084_turno_fechado.py:50-71`, `app/docs/PROMPTS.md:1482`

**Classe:** bloqueio anterior resolvido. **Destino:** liberar a revisão desta volta. `CLAUDE.md:166-169`

## 2. O vermelho é pela regra

A causa está demonstrada no código:

- `MotorBase.aplicar_tolerancia` busca o dia no mapa `_dia_turno_juiz_calc`. `app/ponto/motor_calculo_v2.py:2385`
- `_ContextoPontualidade` não recebe esse mapa. `app/ponto/calculador/regras.py:118-124`
- A releitura e o calculador consomem a resposta desse mesmo contexto. `app/ponto/calculador/periodo.py:472-475`, `app/ponto/calculador/regras.py:988-998`

Quando ambas as listas receberem o dia correto, o pino produzirá sucesso inesperado e o gêmeo falhará. Uma correção parcial também derruba o gêmeo. `app/ponto/tests/test_v3_l084_turno_fechado.py:109-125`

O mutante novo de x_6 demonstra precisamente essa transição ao preencher `dia` na resposta compartilhada. Sua morte foi informada no pedido. A saída individual da execução está [nao verificado]. `app/ponto/calculador/regras.py:305`

## 3. Preservação do lote

A volta fornecida acrescenta dois testes, uma linha ao docstring e uma asserção compartilhada pelos dois pinos do col1023. Os casos anteriores foram preservados. `app/ponto/tests/test_v3_l084_turno_fechado.py:97-151`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:100-128`

No col1023, a cobrança do dia será alcançada quando o calculador voltar a publicar a rubrica, tanto com janela ligada quanto desligada. `app/ponto/tests/test_v3_col1023_particao_calculador.py:102-125`

## 4. Gabaritos do lote inteiro

| Caso | Gabarito conferido | Fonte |
|---|---|---|
| S2 | Intra de **60/100 min** | `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:299` |
| col428 | 660 previstos, 589 realizados, abono sem aprovação **0** | `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/turnos.py:588` |
| col1023 | Um período aberto, **500,8402 min** creditados, desconto cadastral zero | `app/docs/PROMPTS.md:1356`, `app/docs/PROMPTS.md:3996` |
| L-084 fechada | **300 min**, duas pontas distantes 210 min, desconto zero, CxR datado | `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`, `app/docs/PROMPTS.md:1482` |

Os quatro gabaritos permanecem corretos pela regra. Nenhum defeito novo identificado nas asserções examinadas. `CLAUDE.md:39-45`, `app/ponto/tests/test_v3_intra_dia_misto.py:76-90`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:59-75`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:75-128`, `app/ponto/tests/test_v3_l084_turno_fechado.py:97-151`

### Filas remanescentes

**F1 — Fila ESTRUTURA.** O S2 certifica a composição posterior à classificação. A origem das parcelas e a exclusão do vão 14–15 da pausa continuam sem cobertura direta. **Destino:** complementar na cura do S2, conforme o contrato original. `app/ponto/tests/test_v3_intra_dia_misto.py:52-74`, `app/ponto/calculador/nucleo.py:132-136`

**F2 — Fila ESTRUTURA.** Permanecem os mutantes específicos da composição da intra, publicação do crédito, desconto em `realizado_do_dia` e filtro de aprovação. **Destino:** executá-los nas respectivas curas, conforme o PRINCÍPIO 7b. `app/ponto/calculador/alimentacao.py:390-433`, `app/ponto/calculador/nucleo.py:122-128`, `app/ponto/turnos.py:743-750`, `app/ponto/services/fechamento.py:913-917`, `CLAUDE.md:172-174`

Os sete mutantes fornecidos têm correspondência com as asserções do lote. A execução foi informada como verde no controle, com seis vermelhos sem pino e sete mutantes mortos. Conferência independente das saídas [nao verificado]. [nao verificado]

## 5. Mensagens dos commits [nao verificado]

**Ambas são fiéis aos diffs fornecidos.** A primeira descreve os quatro casos e os cinco pinos originais. A segunda descreve corretamente a lacuna do dia, o sexto pino, seu gêmeo e o reforço do col1023. `app/ponto/tests/test_v3_intra_dia_misto.py:76-90`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:112-128`, `app/ponto/tests/test_v3_l084_turno_fechado.py:109-151`

A exclusividade a testes está demonstrada pelos diffs fornecidos. A identidade e a ancestralidade dos commits pelos metadados Git estão [nao verificado]. [nao verificado]

**Laudo final:** revisão liberada, B1 resolvido, zero bloqueios e duas filas anteriores preservadas. A suíte integral e os selos de host permanecem como próximos portões de pouso, com resultado [nao verificado]. `CLAUDE.md:166-178` [nao verificado]

## 26/12 01:56 · sessao 8006d5f7196d · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes, suíte e navegador | onde: app/chamados/tests/test_resolver_decide.py:169

## Cura entregue

| Arquivo | Alteração |
|---|---|
| `app/chamados/services/resolver.py:166` | Leitura única dos casos da pessoa, abrangendo ambos os lados e todos os motivos do período. |
| `app/chamados/views_resolver.py:73` | Retrato assinado dos casos contados, vinculado à pessoa e ao filtro. Diferença calculada pelo servidor. |
| `app/templates/chamados/resolver.html:50` | Cada linha conserva o retrato usado na contagem da lista. |
| `app/templates/chamados/partials/_resolver_pessoa.html:5` | A gaveta entrega as chaves, a diferença e a quantidade de casos restantes. |
| `app/templates/chamados/partials/_js_resolver.html:72` | Atualização das pílulas, dos outros casos e do total de pessoas. |
| `app/templates/chamados/partials/_js_resolver.html:52` | Próxima pessoa, fim da página, mensagem da porta e paginação. |
| `app/core/tests/test_smoke_resolver.py:251` | Roteiros de decisão nas duas cascas, com POSTs reais pelo cliente de teste. |

A barra compartilhada foi aproveitada pelo atributo `attrs` existente em `app/templates/core/_barra_gestao.html:69`.

## Testes e RED esperado [nao verificado]

Os REDs abaixo são os resultados esperados pela leitura do código. A execução permanece [nao verificado].

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_resolver_decide.py:184` | Faltam os casos dos outros motivos e do lado Cobrar no retrato da gaveta. |
| `test_resolver_decide.py:202` | A decisão não devolve a redução de Pedido. |
| `test_resolver_decide.py:212` | A transferência de Resolver para Cobrar não é contabilizada. |
| `test_resolver_decide.py:222` | Falta demonstrar a diferença zero após recusa ou resposta sem encerramento. |
| `test_resolver_decide.py:236` | O caso encerrado por outro admin não entra na diferença. |
| `test_resolver_decide.py:254` | Falta validar a origem do retrato recebido na URL. |
| `test_resolver_decide.py:265` | A contagem original da lista se perde quando há uma decisão antes da abertura da gaveta. |
| `test_resolver_decide.py:278` | Falta o retrato relido necessário para conferir o custo e a leitura única. |
| `test_smoke_resolver.py:91` | O roteiro tenta clicar no botão retirado da gaveta. |
| `test_smoke_resolver.py:308` | A autorização de HE não reduz a pílula nem atualiza os outros casos. |
| `test_smoke_resolver.py:322` | A validação não retira a linha, não abre a pessoa seguinte e não oferece a próxima página. |
| `test_smoke_resolver.py:351` | Falta verificar que responder conserva a pessoa e os números. |
| `test_smoke_resolver.py:364` | A mudança de lado e o novo motivo não aparecem nas pílulas. |

## Mutantes para o Code

Trechos da cura e respectivas substituições propostas. A morte dos mutantes permanece [nao verificado].

| # | Arquivo e linha | Antes → Depois do mutante | Testemunha |
|---|---|---|---|
| 1 | `resolver.py:177` | `for c in vivos` → `for c in do_quadro(vivos, lado, motivo)` | Retrato de todos os motivos. |
| 2 | `resolver.py:175` | `no_recorte(casos_de_he(...), entradas, empresa)` → `casos_de_he(...)` | HE fora do período. |
| 3 | `views_resolver.py:84` | `pessoa != colab_id or filtro_anterior != busca` → `filtro_anterior != busca` | Retrato alheio. |
| 4 | `views_resolver.py:84` | Mesma condição → `pessoa != colab_id` | Retrato de outro período. |
| 5 | `resolver.py:195` | `variacao[tuple(par)] -= 1` → `variacao[tuple(par)] += 0` | Decisão que retira caso. |
| 6 | `resolver.py:198` | `variacao[tuple(par)] += 1` → `variacao[tuple(par)] += 0` | Troca de lado. |
| 7 | `resolver.py:171` | Uma chamada de `casos_de_chamado` → duas chamadas | Leitura única e custo. |
| 8 | `views_resolver.py:187` | Dia solicitado condicionado à chave → `_dia(request.GET.get('dia'))` | Caso encerrado durante a releitura. |
| 9 | `_js_resolver.html:79` | `Number(numero.textContent) + delta` → `Number(numero.textContent)` | Pílulas de Resolver e Cobrar. |
| 10 | `_js_resolver.html:92` | Criação da pílula ausente → `continue` | Novo motivo GPS. |
| 11 | `_js_resolver.html:100` | `nova.dataset.totalCasos === '0'` → `true` | HE com dia restante. |
| 12 | `_js_resolver.html:103` | `Number(total.textContent) - 1` → `Number(total.textContent)` | Total de pessoas após validar. |
| 13 | `_js_resolver.html:106` | Atribuição de `nova.dataset.outros` → remoção da atribuição | Outros casos de HE. |
| 14 | `_js_resolver.html:130` | `avancar(proxima, aviso)` → remoção da chamada | Próxima pessoa automática. |
| 15 | `_js_resolver.html:128` | Condição `nova.dataset.totalCasos === '0'` → remoção da condição | Responder sem encerrar. |
| 16 | `_js_resolver.html:134` | `avisarFalha(...)` → remoção da chamada | Falha da releitura após gravação. |
| 17 | `_js_resolver.html:64` | `pagina.cloneNode()` → link com outro endereço | Próxima página. |
| 18 | `_js_resolver.html:250` | Pular diretamente → retirar a linha antes de pular | Pular conserva os números. |

## Verificação pendente

- AST dos quatro arquivos Python e `git diff --check` passaram.
- O teto de 75 consultas foi preservado no teste de custo. A medida efetiva permanece [nao verificado]. `app/chamados/tests/test_resolver_decide.py:278`
- RED, mutantes, suíte, execução JavaScript e Chromium permanecem [nao verificado]. [nao verificado]
- As portas de decisão continuam sob a implementação existente. A fatia de cobrança coletiva, seleção múltipla e velocidade permanece fora deste corte. `app/chamados/views_resolver.py:244`

O próximo passo pertence ao Code e ao verificador, conforme o rito solicitado.

## 26/12 01:38 · sessao 7c2a16143da1 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code medir RED, gêmeo e mutante | onde: app/ponto/tests/test_v3_l084_turno_fechado.py:117

### B1 — Cobertura acrescentada

- **LEI:** exige `dia == date(2026, 11, 6)` nas duas acusações, com `expectedFailure` e dono ESTRUTURA. `app/ponto/tests/test_v3_l084_turno_fechado.py:109`
- **Gêmeo:** exige exatamente uma acusação em cada lista, com entrada real às 10:30, antes de conferir `(None, None)`. `app/ponto/tests/test_v3_l084_turno_fechado.py:119`
- **Col1023:** os dois pinos existentes passam a cobrar também o dia da acusação. `app/ponto/tests/test_v3_col1023_particao_calculador.py:112`

### Regra e resultado esperado

A V3 deve publicar a acusação com o dia do juiz do turno, conforme `app/docs/PROMPTS.md:1482`.

Espera-se RED na LEI e verde no gêmeo, pois o contexto não alimenta o mapa consultado pelo motor. `app/ponto/calculador/regras.py:124`, `app/ponto/motor_calculo_v2.py:2385` [nao verificado].

### Mutante proposto

Em `app/ponto/calculador/regras.py:305`, substituir uma linha.

**Antes**

```python
return _atraso, _antecipada, list(getattr(_ctx, '_cadastro_x_realidade', None) or [])
```

**Depois**

```python
return _atraso, _antecipada, [dict(cxr, dia=dia) for cxr in (getattr(_ctx, '_cadastro_x_realidade', None) or [])]
```

Espera-se que o gêmeo caia na asserção dos dois `None`. `app/ponto/tests/test_v3_l084_turno_fechado.py:125` [nao verificado].

Sintaxe conferida. Diff restrito aos dois testes autorizados. Suíte e mutante sem execução, conforme o brief. [nao verificado]

## 26/12 01:36 · sessao a37d05295f03 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/views_resolver.py:157

Construção da parte (e) entregue na cópia, sobre a BASE `8714a7f8825810a4a1eafbe2289054e26c28524f`.

**[r.md — relato completo](/tmp/tmp.8XVkcXZaRv/r.md)**

### O que mudou

| Arquivo | Entrega |
|---|---|
| `resolver_caso.py:214` | Acertos D-0, resposta livre, aviso, anuência e proposta. |
| `views_resolver.py:157` | Endereço do espelho pela competência ou semana. |
| `colaboradores/views.py:2240` | Parâmetro `na_gaveta`. |
| `_resolver_pessoa.html:47` | Mapa, espelho, dia marcado e Resolver dia. |
| `_calendario_grade.html:110` | Chip da ausência e abertura de chamados dentro da gaveta. |
| `_js_resolver.html:70` | Envio pelas portas existentes e releitura do mesmo caso. |
| `geo-colab-map.js:112` | Desenho do GPS com posto, raio, batida, seta e distância. |
| `test_resolver_decide.py:696` | Selos das decisões, espelho, mapa e gestos. |
| `test_calendario_na_gaveta.py:45` | Selos da ficha legada e navegação do espelho. |

### Mutantes para o Code

| Nº | Trecho da cura → mutante | Local |
|---|---|---|
| 1 | `if not porta` → excluir Batida, Escala e Ausência da resposta livre | `resolver_caso.py:252` |
| 2 | `return False` → `return True` na ausência inexistente ou decidida | `resolver_caso.py:139` |
| 3 | Disponibilidade pela porta → disponibilidade pelos atos permitidos | `resolver_caso.py:211` |
| 4 | Aviso único da pergunta pendente → concatenar o aviso antigo | `resolver_caso.py:80` |
| 5 | `anuencia :=` → `motivo :=` | `resolver_caso.py:244` |
| 6 | `ancora_br` → `ancora` | `_resolver_pessoa.html:82` |
| 7 | `modulo_origem != 'ausencia_colab'` → `motivo != 'Ausência'` | `_resolver_pessoa.html:47` |
| 8 | `ato.mesmo_caso` → `ato.rotulo == 'Cobrar'` | `_resolver_pessoa.html:132` |
| 9 | `janela_atual(dia, colab.empresa)` → mês civil | `views_resolver.py:162` |
| 10 | Guarda `ACAO_ABRIR_CALENDARIO` → `True` | `views_resolver.py:158` |
| 11 | HE `modo='semana'` → `modo='competencia'` | `views_resolver.py:160` |
| 12 | `hx-vals="{{ espelho_vals }}"` → apagar atributo | `_resolver_pessoa.html:141` |
| 13 | Leitura de `na_gaveta` → `False` | `colaboradores/views.py:2240` |
| 14 | `chave in casos_gaveta` → `chave` | `_calendario_grade.html:121` |
| 15 | Contorno do dia → remover regra CSS | `_resolver_pessoa.html:143` |
| 16 | `painel?.popoverOrigem \|\| form` → `form` | `_js_resolver.html:72` |
| 17 | `formaction \|\| form.action` → `form.action` | `_js_resolver.html:46` |
| 18 | Interceptação de `form.submit()` → apagar atribuição | `_js_resolver.html:124` |
| 19 | `reler(secao, aviso, true)` → `reler(secao, aviso, false)` | `_js_resolver.html:98` |
| 20 | `google.maps.Polyline` → remover a seta | `geo-colab-map.js:135` |

### Conferências e limites

- Pauta DP ocultada no espelho porque seu painel fica atrás da gaveta. `templates/core/_copiloto.html:19` e `templates/core/_drawer_generico.html:4`.
- As três portas consultadas devolvem mensagem pelo `HX-Trigger`. `core/respostas.py:176`, `ponto/views.py:3683`, `ponto/views.py:3740`, `chamados/views_cobrar.py:363`.
- `git diff --check` e análise sintática dos cinco arquivos Python concluídos. As sondas de navegador e o teste do rótulo do ato foram acrescentados durante a revisão da primeira implementação. A cronologia está registrada no [r.md](/tmp/tmp.8XVkcXZaRv/r.md). [nao verificado]

**RED executado, morte dos mutantes, igualdade do HTML renderizado, suíte e smoke real ficam [nao verificado].** A certificação cabe ao Code e ao verificador. [nao verificado]

## 26/12 01:36 · sessao 7cc1f6279964 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit d80338b29dbedd8e2bc12d61b40f6c6f50b89dfb | proximo: completar o selo de CxR e apresentar as provas de pouso | onde: app/ponto/tests/test_v3_l084_turno_fechado.py:101

## 1. Gabaritos refeitos pela regra

| Caso | Conta independente | Veredito |
|---|---|---|
| S2 pré-assinalada | 420 − 60 = 360 trabalhados. Intra normal 0 + FT 60 = **60**. | Correto. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:299` |
| S2 pausa batida | 420 − 20 = 400 trabalhados. Intra normal 60 − 20 = 40. Somada à FT = **100**. | Correto. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` |
| col428 | Previsto 720 − 60 = **660**. Pelas marcas HH:MM, 229 + 360 = **589**. Déficit 71. Sem aprovação, abono **0**. | Correto. `app/docs/CORTES.md:735`, `app/docs/BACKLOG.md:2575`, `app/ponto/turnos.py:588` |
| col1023 | 8h20min50,412s = **500,8402 min**. Ambas as pontas distam mais de 180 minutos dos marcos. Desconto cadastral zero, crédito conservado. | Correto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`, `app/docs/PROMPTS.md:1356` |
| L-084 fechada | 15:30 − 10:30 = **300**. Ambas as pontas distam 210 minutos dos marcos. Desconto cadastral zero. | Correto. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1265`, `app/docs/PROMPTS.md:3996` |
| Controles L-084 | 720 − 60 = **660**. No segundo, 300 + 150 = **450**, antecipada 19:00 − 15:30 = **210**. | Correto. `app/docs/LEIS.md:82`, `app/docs/LEIS.md:118` |

A ressalva do col428 é que o corte citado estabelece a condição de aprovação. Os 589 minutos dependem da convenção HH:MM da grade. Com segundos integrais, seriam aproximadamente 588,0212 minutos. A convenção está documentada em `app/ponto/turnos.py:567` e implementada em `app/ponto/turnos.py:588`.

O contador `abertos=1` do col1023 corresponde à montagem de um único período aberto, cuja contribuição financeira vem do par fechado. `app/ponto/tests/test_v3_col1023_particao_calculador.py:53`, `app/ponto/calculador/periodo.py:661`, `app/docs/PROMPTS.md:1244`

## 2. Achados bloqueantes

### B1. Cadastro x Realidade publicado sem identidade do dia [nao verificado]

**Prova:** o teste L-084 fechado confere os quatro horários da acusação, mas não confere `cxr['dia']`. O teste col1023 tem a mesma omissão. `app/ponto/tests/test_v3_l084_turno_fechado.py:101`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:107`

O problema é concreto. `_ContextoPontualidade` não alimenta `_dia_turno_juiz_calc`, mapa que `aplicar_tolerancia` utiliza para preencher o dia. Pela leitura, a acusação pode sair com `dia=None` e satisfazer todas as asserções atuais, inclusive as do censo. `app/ponto/calculador/regras.py:124`, `app/ponto/motor_calculo_v2.py:2385`, `app/ponto/calculador/periodo.py:839`

O aval determina expressamente que a V3 herde esse campo. O contrato x_1 também exige a identificação pelo dia e pelos horários. `app/docs/PROMPTS.md:1482`

**Classe:** bloqueio por entrega obrigatória incompleta. `CLAUDE.md:166`

**Destino:** nesta bateria, acrescentar a asserção de identidade do dia e medir o eventual vermelho com pino e gêmeo próprios. A medição dessa divergência está [nao verificado].

### B2. Provas de pouso incompletas no material entregue [nao verificado]

O anexo x_3 comprova, conforme o relato fornecido, controle de 25 testes, cinco vermelhos sem pino e seis mutantes mortos. `x_3_provas.txt:2-21` [nao verificado]

A execução da suíte integral e o selo do inventário exigidos pelo contrato estão [nao verificado]. A suíte verde é condição expressa de pouso. `CLAUDE.md:175` [nao verificado]

**Classe:** bloqueio de certificação até apresentação das provas.

**Destino:** apresentar as saídas correspondentes ao hash verificado.

## 3. Achados de fila

### F1. Limite da cobertura do S2

A montagem introduz manualmente três respostas intermediárias:

- Trabalhado normal de 360 ou 400.
- Intra normal de 0 ou 40.
- Intra FT de 60.

`app/ponto/tests/test_v3_intra_dia_misto.py:52-60`

São insumos legítimos para o teste de **composição posterior à classificação**, conforme contratado. O total 60 ou 100 ainda precisa ser produzido pelo calculador. Entretanto, essa montagem não certifica a geração dessas parcelas pelo motor. `app/ponto/calculador/alimentacao.py:390-433`

Também não há asserção isolada de que o vão 14–15 foi excluído da pausa intrajornada. O núcleo agrega esse vão e o teste consulta somente a rubrica indenizada ao final. `app/ponto/calculador/nucleo.py:135`, `app/ponto/tests/test_v3_intra_dia_misto.py:71-74`

**Classe:** fila ESTRUTURA.

**Destino:** completar a cobertura da geometria e da origem das parcelas quando houver produtor do dia misto demonstrado. A ocorrência dessa montagem completa em produção está [nao verificado].

### F2. Cobertura adversarial parcial

Os seis mutantes fornecidos têm correspondência com as falhas relatadas:

| Mutante | O que prova |
|---|---|
| M3 | Abono indevido nos dois estados sem aprovação. |
| M4 | Contagem obrigatória do período aberto. |
| M5 | Conservação do crédito R3. |
| M7 | Aplicação da L-084. |
| M8 | Conservação do desconto das pausas nos controles. |
| M9 | Necessidade das duas pontas distantes. |

`x_3_provas.txt:3-8`

Ficaram sem mutante executado a composição da intra do S2, a publicação do crédito pelo calculador, a isenção da pausa em `realizado_do_dia` e a alteração específica do filtro de aprovação. `app/ponto/calculador/alimentacao.py:390`, `app/ponto/calculador/nucleo.py:122`, `app/ponto/turnos.py:743`, `app/ponto/services/fechamento.py:913`

**Classe:** fila ESTRUTURA.

**Destino:** executar os mutantes das respectivas regras durante suas curas. Os vermelhos atuais já estão demonstrados no anexo x_3.

## 4. Pinos e gêmeos

| Pino | Gêmeo | Resultado atual fornecido |
|---|---|---|
| S2 pré-assinalada, 60 | Linha 81 | 0 |
| S2 pausa batida, 100 | Linha 89 | 0 |
| Col1023, janela ligada | Linha 118 | Dia ausente |
| Col1023, janela desligada | Linha 126 | Dia ausente |
| L-084 realizado, 300/0 | Linha 130 | 240/60 |

`app/ponto/tests/test_v3_intra_dia_misto.py:76-90`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:113-127`, `app/ponto/tests/test_v3_l084_turno_fechado.py:124-132`, `x_3_provas.txt:11-21`

Os cinco donos ESTRUTURA são coerentes com a L-099. A inadequação cadastral do col1023 tem dono CADASTRO, enquanto a perda do crédito pelo calculador tem dono ESTRUTURA. `app/docs/LEIS.md:124`, `app/docs/PROMPTS.md:1356`

Todos compartilham a montagem com seus gêmeos. Um erro comum de montagem também derrubaria o gêmeo. O sucesso integral da asserção legal produz sucesso inesperado e deixa o gêmeo vermelho, conforme o contrato dos pinos. `app/ponto/tests/test_o280_bateria_da_lei.py:50-62`

O anexo SEM_PINO confirma que os cinco vermelhos reportados ocorreram nas divergências pretendidas. `x_3_provas.txt:11-21`

## 5. Portas e competências

- **S2:** utiliza a fronteira real `insumos_do_calculador → rubricas_por_dia`, com a partição FT consumida pelo fechamento a partir da competência 11. `app/ponto/tests/test_v3_intra_dia_misto.py:65-70`, `app/ponto/services/fechamento.py:1525-1534`, `app/folha/export.py:385`
- **Col428:** atravessa julgamento, grade, fechamento efetivo da competência 10 e releitura diária e mensal. `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:47-69`
- **Col1023:** utiliza motor, lavra, releitura e calculador, cobrindo as duas configurações da janela. `app/ponto/tests/test_v3_col1023_particao_calculador.py:48-97`
- **L-084 fechada:** utiliza o juiz de turno, o motor, a releitura, o calculador e a lavra, na sequência contratada para a V3. `app/ponto/tests/test_v3_l084_turno_fechado.py:47-93`

O lote corrige o problema de competência do S2. O fechamento usa corte 21, e 06/11 pertence à competência 11. `app/ponto/tests/test_v3_pausa_l084.py:35`, `app/ponto/janelas.py:22-34`

## 6. Isolamento e auxiliares

Os quatro arquivos congelam o relógio e utilizam `TestCase`. Os auxiliares criam cadastro, célula e batidas para cada cenário. Seus parâmetros contemplam ciclo, jornada, âncora e configuração da janela. `app/ponto/tests/test_v3_pausa_l084.py:29-68`

Não identifiquei dependência de execução prévia ou ordem entre testes nas montagens examinadas. Há dependência de importação dos auxiliares do lote 2, prevista pelo contrato. `app/ponto/tests/test_v3_intra_dia_misto.py:19`, `app/ponto/tests/test_v3_justificativa_sem_aprovacao.py:18`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:24`, `app/ponto/tests/test_v3_l084_turno_fechado.py:24`

A correspondência dos nomes e identificadores documentais das fixtures com pessoas reais está [nao verificado].

## 7. Escopo do contrato

Os quatro casos estão representados. A lacuna obrigatória identificada é a identidade do dia na publicação de CxR, descrita em B1. `app/docs/BACKLOG.md:1781`, `app/ponto/tests/test_v3_l084_turno_fechado.py:101-106`

HE e intra indenizada do col1023 ficaram expressamente fora do julgamento, no lugar correto, antes da montagem. `app/ponto/tests/test_v3_col1023_particao_calculador.py:7`

## 8. Mensagem do commit [nao verificado]

A mensagem fornecida em x_4 descreve corretamente os gabaritos, os três grupos de divergências pinadas e seus respectivos gêmeos. `x_4_commit.txt:1-9`, `x_3_provas.txt:11-21`

A expressão “com Cadastro x Realidade” precisa da ressalva de B1 para representar uma certificação completa. `app/ponto/tests/test_v3_l084_turno_fechado.py:101-106`

A cópia disponível não contém metadados Git acessíveis. O hash, o pai e a exclusividade do diff aos quatro arquivos de teste estão [nao verificado]. [nao verificado]

**Laudo final:** os números da bateria são defensáveis pela regra. O pouso fica condicionado ao selo da identidade do dia em CxR e à apresentação das provas integrais exigidas. `CLAUDE.md:40-58`, `CLAUDE.md:166-176`, `app/docs/PROMPTS.md:1482`

## 26/12 01:26 · sessao 70d5de14b09a · CENTRAL-DE-ACAO · leitura · origem=Code

RESUMO: achado | proximo: decidir entre curar as leituras caras e autorizar a lista pronta | onde: app/ponto/turnos.py:3154

# CONTRATO FINAL — CENTRAL-DE-ACAO-LISTA-5000

A sonda terminou com zero erros nas três partes. A abertura sem filtro custou 25,0 s e 1.809 consultas, o dia 24/12 custou 15,5 s e 976 consultas, e a gaveta custou 3,0 s e 993 consultas. (x_3, partes 1–3.)

## 1. O que a tabela guarda

Uma linha por **caso**, inclusive os de folha já paga, para conservar os contadores. A página continua mostrando uma linha por pessoa. `app/chamados/services/resolver.py:47-74,109-129`

| Campos | Fonte e autoridade existente |
|---|---|
| Chave do chamado | PK de `ChamadoColaborador`. `app/chamados/services/resolver.py:53` |
| Chave da HE | Empresa + competência + colaborador + dia do turno. `app/chamados/services/resolver.py:55-74` |
| Verbo, lado e motivo | `particionar_verbos`, `LADO_DO_VERBO` e `motivo_do_modulo`. `app/chamados/services/resolver.py:27-54` |
| Dia do fato | `dias_do_fato`. No Pedido, a data exibida continua sendo a abertura. `app/chamados/services/resolver.py:76-82` |
| Competência | `competencia_do_chamado`, pelo fato datado mais recente, ou competência do retrato de HE. `app/chamados/juizes.py:2651-2674` |
| Folha paga | K10, `competencias_ja_pagas`. `app/folha/services/competencia_paga.py:21-59` |
| Minutos e situação da HE | Retrato lavrado, `estado_do_dia` e `acima_do_limite`. `app/ponto/services/gestao_he.py:234-291` |
| Abertura, última resposta e sua data | Chamado, `q_respondida_com_texto` e `chamado_que_lista`. `app/chamados/services/resolver.py:136-157` |
| Colaborador, empresa, posto e praça | Cadastro existente. `app/chamados/services/resolver.py:41-54` |
| Supervisor | `donos_dos_postos`, em lote para a página. `app/colaboradores/services/estrutura.py:145-161` |

**Decisão técnica:** guardar referências às origens, datas, classificações, versão dos juízes e instante da atualização. Nome, supervisor e demais dados cadastrais podem ser unidos na leitura pelo banco. Calcular Esperando há a partir das datas guardadas, com o relógio da requisição. `app/docs/PLANO-PADROES.md:11`; x_1, item (2). 

A frase O que falta deve sair da função compartilhada com a gaveta, prevista no aval. Sua implementação na cópia ainda está [nao verificado].

## 2. Quem escreve

**Um escritor único em `chamados/services/`**, que relê os fatos pelos juízes atuais e insere, atualiza ou retira os casos afetados. O comando proposto `reconstruir_lista_resolver` chama esse mesmo escritor, com comparação antes de publicar e reversão disponível. `app/docs/PLANO-PADROES.md:10-11,28-34`

| Mecanismo existente | Aproveitamento |
|---|---|
| `EventoCelula` | Serve como aviso durável das mudanças de célula. Já tem consumidor, tentativas e processamento por colaborador. `app/escala/models.py:2006-2040` |
| Lavrador da navbar | Serve como precedente de escritor único, comando idempotente e carimbo de atualização. Sua linha agregada é insuficiente para filtrar casos. `app/core/management/commands/lavrar_badge_navbar.py:1-11,73-93` |
| Retrato de HE | Serve como fonte e precedente de atualização individual e reconstrução por competência. `app/ponto/services/he_pendente_lavrado.py:238-319` |

Falta estender a cobertura do mecanismo de eventos para fatos sem célula, cadastro, competência e relógio, com confirmação própria do processamento da lista. A pergunta recém-nascida e aquela sem célula já demonstram essa lacuna. `app/chamados/signals.py:269-291`, `app/chamados/models.py:4043-4065`

Reutilizar a infraestrutura de consumo existente, conservando sua idempotência. Carimbar a versão dos juízes e reconstruir a projeção quando ela mudar, conforme a L-121. `app/chamados/reconciliador.py:1654-1741`, `app/docs/PLANO-PADROES.md:28-34`

## 3. Atos que alteram a lista

Os 31 atos do x_2 cabem nestes sete grupos, mais o relógio. A cobertura efetiva da futura lista depende da construção e da prova de cada aviso [nao verificado].

| Grupo | Aviso existente e lacuna |
|---|---|
| **1. Nasce ou muda o fato:** batida, retratação, célula, julgamento, detecção de alertas | Sinais, cartório, `EventoCelula` e reconciliador. Falta alcançar todos os casos afetados pelo novo julgamento. `app/ponto/signals.py:167-187`, `app/ponto/portas/celula.py:1726-1740` |
| **2. Chamado nasce, sai ou volta:** inclusive arquivo e ausência | Portas, eventos de auditoria e outbox nos nascimentos de turno. Falta cobertura geral de nascimento, fechamento e resgate. `app/chamados/models.py:929,1078,1199,1468`, `app/chamados/services/arquivo.py:141-177` |
| **3. Muda de lado:** contexto, disputa, pergunta, resposta, validação, reapontamento, vida da pergunta | Sinais, decisões e lavrador de perguntas. Falta alcançar pai e destino antigos e novos, inclusive sem célula. `app/chamados/signals.py:252-291`, `app/chamados/services/fio.py:1205,1404,1919` |
| **4. HE nasce, muda ou sai:** decisão, recusa, revogação e retrato | Portas de HE e relavratura. Falta avisar a lista a cada atualização da fonte. `app/ponto/portas/he.py:178,317,461`, `app/ponto/services/he_pendente_lavrado.py:286-319` |
| **5. Muda a escala ou ausência:** ausência, vínculo, folga, feriado | Regeneração e reconciliação das células. Falta garantir o alcance retroativo dos casos afetados. `app/ponto/services/ausencia.py:1156`, `app/escala/signals.py:35,87,138`, `app/colaboradores/services/feriado_do_posto.py:298-374` |
| **6. Muda de lugar, dono ou cadastro:** posto, praça, supervisor, desligamento | Portas de cadastro e cascata do desligamento. Dados unidos ao cadastro são imediatamente atuais. Falta aviso quando a alteração também muda um julgamento. `app/colaboradores/services/estrutura.py:145-186`, `app/colaboradores/services/desligamento.py:230-269` |
| **7. Muda a folha:** tranca, fechamento, TXT, pagamento externo e reversões | Portas e auditoria. Falta invalidar todos os casos da competência afetada. `app/ponto/services/fechamento.py:1646-1835`, `app/folha/models.py:173-219`, `app/folha/services/competencia_paga.py:94-138` |
| **8. Muda pelo relógio** | Vigia de hora, lavrador de perguntas e transição de arquivo. Falta programar as invalidações da lista na virada das respectivas janelas. `app/config/crons.py:402,425,429`, `app/chamados/services/verbos.py:48-51` |

## 4. O caso decidido some na hora

Contrato proposto, a provar [nao verificado].

- Na mesma transação da porta que decide, gravar o aviso durável da alteração.
- Após o commit, chamar o escritor único para atualizar todos os casos implicados, em transação própria, e renovar a lista. [nao verificado]
- Se essa atualização falhar, o ato decidido permanece gravado. O aviso permanece pendente e a próxima abertura recorre à leitura viva, inclusive para as contagens.
- O consumidor tenta novamente. A baixa do aviso acompanha a publicação da projeção na mesma transação.

O consumidor atual já possui precedente de preservar o fato confirmado quando uma etapa posterior falha. `app/chamados/reconciliador.py:1703-1737`

A confirmação da decisão continua vindo da porta original. O atraso da lista jamais condiciona o registro de uma batida. `CLAUDE.md:121-127`, `app/docs/PLANO-PADROES.md:10`

## 5. Tabela atrasada

Decisão técnica proposta, baseada no ciclo de um minuto do consumidor. `app/config/crons.py:429`

| Situação | O que o administrador vê |
|---|---|
| Atualizada | Lista e números com horário da atualização. |
| Aviso pendente há menos de um minuto | Indicação visível de atualização pendente e sua idade. |
| Atraso de um minuto ou mais | Leitura viva automática, com indicação dessa origem. |
| Decisão pendente de publicação | Leitura viva imediatamente. |
| Versão incompatível, tabela ausente ou evento morto | Leitura viva e aviso de indisponibilidade da lista pronta. |

Os prazos propostos ainda precisam de prova de vazão [nao verificado]. A navbar e o placar da Central já têm precedentes de carimbo e retorno à leitura viva. `app/core/context_processors.py:59-118`, `app/chamados/views.py:936-973`

Medir idade do evento mais antigo, eventos mortos e última reconstrução completa. A ausência de retrato de HE continua sendo ausência de informação. `app/chamados/reconciliador.py:1579-1603`, `app/chamados/views.py:855-868`

## 6. Quem mais leria

| Leitor | Aproveitamento |
|---|---|
| **Central** | Partição dos verbos dos chamados vivos. `app/chamados/services/painel.py:198-235` |
| Navbar e placar JSON | Contagens equivalentes de Validar e Decidir. `app/core/context_processors.py:59-90` |
| Relatórios e Central de HE | Dias sem decisão, inclusive os abaixo do limite. `app/ponto/services/gestao_he.py:459-527` |
| Copiloto, ficha e cobrança | Partição por verbo ou colaborador. `app/api/views_mensageria.py:403,465`, `app/colaboradores/services/ficha.py:154`, `app/chamados/views_cobrar.py:69` |

**Se a Central entrar desde o início:** incluir todos os chamados vivos, registros, arquivados, histórico do silêncio, urgência e dados de prazo. A HE precisa abranger também os dias abaixo do limite para os contadores compartilhados. Histórico de encerramentos e produtividade continuam com suas fontes próprias inicialmente. `app/chamados/services/verbos.py:30-61`, `app/chamados/services/painel.py:198-279`

**Se entrar depois:** limitar o universo aos casos da Resolver e Cobrar, conservando verbo original e folha paga. A ampliação futura exige completar os grupos de casos e provar novamente a igualdade. `app/chamados/services/resolver.py:27-38,108-114`

## 7. Tempo com 5.000 pessoas e 46 mil casos

O universo medido no x_3 foi de 556 pessoas com casos, 7.625 casos brutos e 6.917 vivos depois da exclusão de 708 pagos. O fator de crescimento adotado é aproximadamente 9 para pessoas e 6 para casos brutos. (x_3, parte 1.)

### Leitura atual, estimativa condicional

| Parcela | Medido | Estimativa no tamanho futuro |
|---|---:|---:|
| Histórico das batidas | 10,43 s | 94 s, mantendo o histórico médio por pessoa |
| Restante de `dias_do_fato` | 1,84 s | 11 s, por caso |
| Folha paga, exceto histórico das batidas | 4,39 s | 26 s, por caso |
| Histórico dentro da folha paga | 1,99 s | 18 s, por pessoa |
| HE, incluindo pendência inicial | 2,97 s | 27 s, por pessoa |
| Partição e montagem de chamados | 2,57 s | 15 s, por caso |
| Paginação e resposta das 50 pessoas | Cerca de 0,8 s | Cerca de 0,8 s, mantida a distribuição |

**Total estimado sem filtro: aproximadamente 192 s**, pouco mais de três minutos. Para o filtro de um dia, aproximadamente 127 s, sob as mesmas hipóteses. A abertura pelo período do item (3) fica sem estimativa medida, pois a sonda só testou um dia e todos os dias. O crescimento efetivo e a linearidade dessas parcelas estão [nao verificado]. (x_3, partes 1–2.)

A idade do histórico pode aumentar ainda mais o custo. O carregador parte da primeira batida apurável da pessoa. `app/ponto/turnos.py:3154-3240`

### Lista pronta

Consulta prevista no banco:

- Filtrar empresa, praça, posto, busca e dia, preservando casos sem dia em Ver todos.
- Contar lados, motivos e folha entregue sobre o recorte correspondente.
- Agrupar por colaborador, escolher o caso mais antigo, contar Outros casos e retornar 50 pessoas.

`app/core/filtro.py:159-205`, `app/chamados/services/resolver.py:99-129`, x_1, itens (2–3).

Índices propostos: unicidade das duas chaves de caso; `(lado, dia, colaborador_id)`; `(empresa_id, lado, dia)`; `(colaborador_id, dia)`; e índice da competência para invalidação. A necessidade de índices adicionais para busca e localização será decidida pelo plano de execução [nao verificado].

**Expectativa de aceite:** abertura completa abaixo dos 3,03 s que a gaveta leva hoje. É uma meta proposta, não uma medição. O tempo da consulta indexada e o custo da escrita estão [nao verificado]. (x_3, parte 3.)

### Como provar

Montar dados sintéticos com 5.000 pessoas, 46 mil casos e histórico proporcional aos retornos da sonda, incluindo folhas pagas, HE, perguntas, casos sem dia e turnos noturnos. Comparar integralmente chaves, classificações, competência, contagens, ordem e paginação com o leitor vivo.

Medir abertura, filtros, Ver todos, páginas seguintes, decisão, atraso e reconstrução. Registrar p50, p95, consultas, linhas retornadas, plano SQL e idade da fila, inclusive com escrita concorrente. A execução dessa prova permanece [nao verificado].

## 8. Ganhos possíveis só pela leitura

| Ganho | Parcela medida no x_3 | Risco, beneficiários e escopo |
|---|---:|---|
| Compartilhar carregamento e julgamento do histórico por pessoa durante a requisição | 10,43 s | Alto se o universo mudar. Beneficia Resolver, gaveta e leitores do dia. Reuso interno em `chamados/juizes.py:177-235` cabe na LISTA; alteração de `app/ponto/turnos.py:3154` exige aval próprio. |
| Reaproveitar cargas equivalentes da vida das perguntas | 5,33 s, 832 consultas | Preservar `pergunta_viva` e o relógio comum. Beneficia os leitores de competência. Cabe em `app/chamados/juizes.py:2718-2753`, condicionado à igualdade. |
| Eliminar carga dispensável da apresentação de HE e consultas individuais de cadastro | 2,30 s; mais 0,67 s da pendência inicial | Beneficia Resolver, gaveta e Gestão de HE. Exige aval próprio para `app/ponto/services/gestao_he.py:61-66,234-435,459-493`. |
| Retirar ordenação dispensável da partição dos verbos | 1,12 s | Beneficia Central, Copiloto e Resolver. Cabe em `app/chamados/services/painel.py:96-117`, `app/chamados/services/verbos.py:30-61`, preservada a ordem dos leitores que dela dependem. |

As parcelas acima são custos medidos. A economia efetiva de cada intervenção está [nao verificado]. A referência de 25/12 registra especificamente 875 consultas evitáveis de HE, aproximadamente 0,6 s. `app/docs/BACKLOG.md:3049`

### Os 10,4 segundos do dia das batidas

O emissor de GPS guarda `batida_id` sem declarar o dia do turno. O juiz do chamado recorre à identificação da batida. `app/ponto/services/geofence.py:344-397`, `app/chamados/juizes.py:193-235`

`dias_das_batidas_identificadas` recebe as PKs desejadas, carrega os históricos inteiros das pessoas e só então devolve os dias pedidos. O coletor carrega batidas apuráveis, células, vínculos e DNA, e julga novamente os turnos. `app/ponto/turnos.py:3071-3076,3154-3247`

As 224 pessoas estão registradas na medida anterior. O x_3 confirma 237 batidas resolvidas, 88.862 linhas SQL retornadas e 10,43 s de processamento, dos quais 0,94 s em SQL. `app/docs/BACKLOG.md:3049`; x_3, parte 1.

**Há leitura mais curta com a mesma resposta?**

- Compartilhar um julgamento integral por pessoa entre as necessidades da mesma requisição é possível quando os insumos são idênticos. Há precedente em `CargaDaJanela`. `app/ponto/turnos.py:3370-3409`
- Um corte arbitrário por dia ou competência pode alterar a resposta. A própria função documenta que sucessivas saídas órfãs carregam efeitos de turnos anteriores por vários dias. `app/ponto/turnos.py:3041-3063`
- Um histórico efetivamente mais curto exige demonstrar um ponto de início equivalente para o mesmo pareador. Essa equivalência ainda está [nao verificado].

A prova deve comparar o mapa **PK → dia**, inclusive valores nulos, em todo o universo-alvo, com os mesmos insumos. Acrescentar casos de madrugada, saídas órfãs consecutivas, retratação, turnos sem escala e troca de vínculo. Já há testes de igualdade entre janelas e lote, incluindo saídas órfãs. `app/ponto/tests/test_juiz_unico_eventos.py:196-213,270-275`

**Cruza com DIA-DA-BATIDA-JUIZ-UNICO? Sim.** A obra atua na mesma autoridade e já tem registrado o custo de carregar históricos inteiros. A cura desse carregador deve ser coordenada com ela, mediante aval próprio. `app/docs/BACKLOG.md:1945-1952`

O período inicial da Resolver corta depois de calcular o dia. Por isso a parte de 10,4 s ainda custou 9,84 s quando se escolheu somente 24/12. `app/chamados/services/resolver.py:105-109`; x_3, partes 1–2.

## 9. Quantas voltas e fatias vale

Proponho a sequência abaixo, com até duas voltas corretivas depois da primeira verificação de cada fatia, seguindo o teto do x_1, item (7).

| Fatia | Entrega independente |
|---|---|
| 1. Curar leituras | Ganhos sem migration, com igualdade comprovada e nova medida. As intervenções em ponto/ seguem para aval próprio. |
| 2. Escritor e reconstrução | Tabela em paralelo, comando de reconstrução, versões e comparação integral com a leitura viva. |
| 3. Atualização e frescor | Cobertura dos 31 atos, atualização após decisão, recuperação de falhas e vigia de atraso. |
| 4. Leitor Resolver | Filtros, contagens e paginação no banco, prova com 5.000 pessoas e 46 mil casos. |
| 5. Central, se autorizada | Adoção dos dados equivalentes pela Central e seus leitores. |

A construção da lista pronta requer novo aval, pois envolve migration e integração com ponto/ e folha/. Encaixa-se no programa O-PROJECOES. `app/docs/PLANO-PADROES.md:11,88-95`; x_1, Proibido.

**Quando a lista pronta deixaria de valer a pena:** as quatro parcelas candidatas somam aproximadamente 19,8 s, deixando cerca de **5,2 s** da abertura atual no cenário teórico de eliminação integral. A economia real será menor ou igual a esse limite para as parcelas analisadas. Se a nova medida atingir um tempo aceitável para a frota atual, pode-se adiar a tabela e repetir a avaliação no tamanho futuro. (x_3, parte 1.)

## 10. A pergunta para Ronald

**Qual caminho você quer autorizar para a velocidade da Resolver?**

- **A. Curar primeiro as leituras e medir novamente.** Menor obra inicial. A lista pronta pode ser adiada se o resultado atender à operação.
- **B. Curar as leituras e depois construir a lista pronta da Resolver.** Quatro fatias propostas. Resolve a escala de 5.000 pessoas e deixa a Central para uma ampliação futura.
- **C. Construir a lista compartilhada com a Central desde o início.** Cinco fatias propostas, universo maior e mais leitores para conferir. Permite aproveitar o investimento nas duas telas.

**Recomendação: B, com ponto de decisão após a primeira fatia.** Há 10,43 s concentrados no histórico das batidas e 5,33 s na vida das perguntas. Vale medir quanto se consegue retirar antes de assumir o custo permanente de manter uma projeção. A duração das obras e os ganhos finais estão [nao verificado]. (x_3, parte 1.)



## 26/12 01:18 · sessao 4217041bc1bf · CENTRAL-DE-ACAO · leitura · origem=Code

RESUMO: achado | proximo: rodar as três partes da sonda e decidir o contrato de atualização da lista pronta | onde: app/docs/BACKLOG.md:3049

## 1. Mapa da abertura

### Medidas disponíveis

| Medida em produção | Resultado | Fonte |
|---|---:|---|
| Fila inteira, sem filtro | 22,5 s | anexo x_2_smoke.txt:6 |
| Tela filtrada em 24/12/2026 | 16,3 s | anexos x_2_smoke.txt:7 e x_3_smoke.py:18 |
| Gaveta | 3,4 s | anexo x_2_smoke.txt:8 |
| Juiz do dia, histórico de 224 pessoas com GPS | 9 s | app/docs/BACKLOG.md:3049 |
| Vida das perguntas para determinar folha paga | 4,4 + 0,5 s | app/docs/BACKLOG.md:3049 |
| HE | 1.587 casos, 925 consultas, das quais 875 evitáveis | app/docs/BACKLOG.md:3049 |

O juiz do dia e a vitalidade das perguntas são os maiores custos individualizados na medição de 25/12. Juntos, consomem aproximadamente 14 s dos 23 a 25 s registrados. `app/docs/BACKLOG.md:3049`

### Ordem efetiva da abertura

| Ordem | Função | O que lê | Com que cresce |
|---:|---|---|---|
| 1 | `_exige_acesso` | Gestor e permissão `ver_saude_sistema` | Permissões do usuário. `app/chamados/views_resolver.py:28` |
| 2 | `filtro.ler`, `empresas_visiveis` | Parâmetros e empresas ativas visíveis | Empresas. `app/chamados/views_resolver.py:86-92`, `app/colaboradores/queries.py:78` |
| 3 | `_pendencia_de_he` | Competências, retratos de HE, decisões vigentes e contadores | Empresa × competência × dias com HE. `app/chamados/views.py:855`, `app/ponto/services/gestao_he.py:459` |
| 4 | `chamados_por_lado` | `qs_vivos`, crédito das perguntas e partição pelos verbos da Central | Chamados e perguntas. `app/chamados/services/resolver.py:35`, `app/chamados/services/verbos.py:30` |
| 5 | `casos_de_chamado` | Chamado, colaborador, empresa, posto, praça e célula | Chamados selecionados. `app/chamados/services/resolver.py:47` |
| 6 | `casos_de_he` | Relê os retratos, enriquece os dados e extrai os dias sem decisão acima do limite | Pessoas × dias × competências. `app/chamados/services/resolver.py:55` |
| 7 | Opções de praça e posto | Cadastro já carregado nos casos e validação dos seletores | Casos e postos distintos. `app/chamados/services/resolver.py:99-104` |
| 8 | `no_recorte` | Empresa, praça, posto e busca | Casos. `app/chamados/services/resolver.py:85,105` |
| 9 | `_com_dia` → `dias_do_fato` | Célula, contexto, batida, disputa e histórico de turno | Casos, pessoas e extensão do histórico. `app/chamados/services/resolver.py:76`, `app/chamados/juizes.py:177` |
| 10 | `no_recorte` | Dia calculado pelo juiz | Casos. `app/chamados/services/resolver.py:107` |
| 11 | `chamados_de_folha_paga` | Ausências, perguntas vivas, janelas e pagamento | Casos, perguntas, pessoas, dias e competências. `app/chamados/juizes.py:2676` |
| 12 | Final de `fila` | Separa entregues de vivos e recorta a HE | Casos. `app/chamados/services/resolver.py:109-114` |
| 13 | `por_pessoa`, `Paginator` | Agrupa, ordena e seleciona 50 pessoas | Todos os casos do lado escolhido. `app/chamados/services/resolver.py:121`, `app/chamados/views_resolver.py:95-96` |
| 14 | `com_resposta` | Perguntas respondidas, disputa, célula e decisões | Casos principais das 50 pessoas. `app/chamados/services/resolver.py:136-157` |
| 15 | `_quadros` | Contagens por lado, motivo e folha entregue | Casos do recorte. `app/chamados/views_resolver.py:55` |
| 16 | `render` | Tabela, seletores, barra, paginação e navbar | 50 pessoas, opções e leitores da casca. `app/templates/chamados/resolver.html:9-68`, `app/config/settings/base.py:77-85` |

### As três leituras mais caras

**Fila da Central.** `qs_vivos` parte do universo vivo do painel. `creditos_perguntas` consulta perguntas candidatas e usa o veredito lavrado. A partição distingue validar, decidir, cobrar, arquivado e histórico. A Resolver aproveita os três primeiros verbos. `app/chamados/services/painel.py:135`, `app/chamados/services/raiox.py:65-176`, `app/chamados/services/verbos.py:30-61`

**HE.** A primeira passagem conta os dias sem decisão. A segunda chama `itens_sem_decisao`, que passa por `enriquecer`, incluindo cadastro, decisões, DiaPago e dados de apresentação para a Gestão de HE. Só ao final extrai pessoa, dia e minutos. `app/ponto/services/gestao_he.py:234-435,459-527`

**Dia e folha.** `dias_do_fato` tenta primeiro célula e contexto declarado. Para batidas identificadas, carrega o histórico apurável das pessoas, células, vínculos e DNA. Para folha paga, a competência considera o fato mais recente, incluindo perguntas vivas. O leitor em lote só julga a vida das perguntas quando isso pode alterar a resposta sobre pagamento. `app/chamados/juizes.py:90-238,2651-2753`, `app/ponto/turnos.py:3071,3154-3247`

### A gaveta

A gaveta faz uma nova leitura de HE, obtém os casos da pessoa, calcula os dias, exclui a folha paga, busca as respostas e chama o juiz `tarefa_do_dia` para o dia escolhido. Também lê a célula, as marcações cruas e os alertas de GPS. `app/chamados/views_resolver.py:110`, `app/chamados/services/resolver.py:159-197`

As perguntas adicionais da gaveta dependem desses leitores, portanto o custo de abrir uma pessoa não é equivalente ao custo marginal de exibir uma linha da tabela. `app/templates/chamados/partials/_resolver_pessoa.html:20-38`

## 2. SONDA

O envelope aceita somente o caminho do arquivo Python, executa no tenant `juliani` e utiliza a role de leitura. A seleção por variável dentro do Python é compatível com o envelope atual. `bin/sonda_leitura.sh:63-68,235-241`

As guardas são usuário sem privilégios de escrita nas tabelas, transações de leitura, rede própria e montagem do código somente para leitura. O envelope mantém seus próprios registros de credencial e execução. `bin/sonda_leitura.sh:107-193,235-251`

Não encontrei um timeout de execução no trecho que lança o container. A sonda estabelece seu próprio limite de 48 s, dentro do teto solicitado de 50 s. `bin/sonda_leitura.sh:235-241`

**Partes propostas:**

| PARTE | Execução |
|---:|---|
| 1 | View inteira, sem filtros |
| 2 | View inteira, com o dia do smoke de 24/12 |
| 3 | Seleção de uma pessoa pela fila real e abertura da gaveta |

A instrumentação chama as funções originais, mede inclusive e exclusivo, agrega chamadas repetidas e captura as etapas embutidas entre as funções de `fila`. O padrão segue o smoke fornecido e a exigência de sonda pela função real. `anexo x_3_smoke.py:1-19`, `.claude/skills/cura-e-selos/SKILL.md:18`

A coluna `linhas_sql` conta linhas retornadas informadas pelo cursor. Consultas sem essa informação aparecem em `rowcount_desconhecido`. Linhas fisicamente examinadas pelo PostgreSQL, tamanho dos objetos completos em memória e desempenho da sonda em execução continuam [nao verificado].

```python
# Alterar PARTE para 1, 2 ou 3 antes de passar ao bin/sonda_leitura.sh.
# Não grava dados, não grava cache persistente e não imprime conteúdo dos casos.
PARTE = 1

import builtins
import logging
import os
import signal
import threading
import time
import warnings

from collections import Counter
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from functools import wraps
from unittest.mock import patch

logging.disable(logging.CRITICAL)
warnings.filterwarnings("ignore")


class Prazo(BaseException):
    pass


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def prazo(sig, frame):
    raise Prazo()


def limite_duro():
    os.write(1, f"CONCLUIU parte={PARTE} erros=1\n".encode())
    os._exit(124)


inicio = time.perf_counter()
signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 42)

vigia = threading.Timer(48, limite_duro)
vigia.daemon = True
vigia.start()

sql = Counter()
medidas = {}
pilha = []
universo = Counter()
pessoas_brutas = set()
erros = 0
status = 0


def consulta(execute, comando, params, many, context):
    inicio_sql = time.perf_counter()
    sql["consultas"] += 1
    try:
        resultado = execute(comando, params, many, context)
        linhas = context["cursor"].rowcount
        if linhas is not None and linhas >= 0:
            sql["linhas_sql"] += linhas
        else:
            sql["rowcount_desconhecido"] += 1
        return resultado
    finally:
        sql["s_sql"] += time.perf_counter() - inicio_sql


def retrato():
    return time.perf_counter(), sql.copy()


def delta(antes, depois):
    fora = Counter()
    fora["s"] = depois[0] - antes[0]
    for chave in depois[1].keys() | antes[1].keys():
        fora[chave] = depois[1][chave] - antes[1][chave]
    return fora


def tamanho(resultado):
    if isinstance(resultado, (list, tuple, dict, set, frozenset)):
        return len(resultado)
    return 0


def tamanho_he(resultado):
    return len(resultado["atalhos"]) if resultado else 0


def tamanho_foto(resultado):
    foto = resultado[0]
    return sum(len(c.get("dias") or ()) for c in
               ((foto or {}).get("colabs") or ()))


def tamanho_enriquecido(resultado):
    return sum(len(c.get("dias") or ()) for c in resultado["colabs"])


def captura(tag, args, resultado, caminho):
    # Somente contagens. As chaves ficam em memória durante esta execução.
    if tag in ("casos_de_chamado", "casos_de_he") and "fila" in caminho:
        universo["casos_brutos"] += len(resultado)
        pessoas_brutas.update(c["colab"].pk for c in resultado)
        universo[tag] += len(resultado)

    if tag == "fila":
        vivos = resultado["vivos"]
        universo["casos_vivos"] = len(vivos)
        universo["pessoas_vivas"] = len({c["colab"].pk for c in vivos})
        universo["entregues"] = sum(resultado["entregues"].values())
        universo["pracas"] = len(resultado["pracas"])
        universo["postos"] = len(resultado["postos"])
        universo["sem_dia"] = sum(c["dia"] is None for c in vivos)

    if tag == "por_pessoa":
        universo["casos_lado"] = len(args[0])
        universo["pessoas_lado"] = len(resultado)

    if tag == "get_page":
        universo["pessoas_pagina"] = len(resultado.object_list)


def medir(tag, funcao, contar=tamanho):
    @wraps(funcao)
    def envolvida(*args, **kwargs):
        antes = retrato()
        pai = pilha[-1] if pilha else None
        nome = tag

        if pai and pai["tag"] == "fila" and tag == "no_recorte":
            pai["recortes"] += 1
            nome = f"no_recorte_{pai['recortes']}"

            # Entre a montagem da HE e o primeiro recorte estão
            # as opções de praça, posto e a divisão dos filtros.
            if pai["recortes"] == 1 and pai["ultimo"] is not None:
                caminho_gap = pai["caminho"] + (
                    "praca_posto_e_entradas",
                )
                m = medidas.setdefault(caminho_gap, Counter())
                custo_gap = delta(pai["ultimo"], antes)
                m.update(custo_gap)
                m["s_proprios"] += custo_gap["s"]
                m["chamadas"] += 1

        caminho = tuple(x["tag"] for x in pilha) + (nome,)
        registro = medidas.setdefault(caminho, Counter())
        quadro = {
            "tag": nome,
            "caminho": caminho,
            "filhos_s": 0.0,
            "recortes": 0,
            "ultimo": None,
        }
        pilha.append(quadro)

        ok = False
        resultado = None
        try:
            resultado = funcao(*args, **kwargs)
            ok = True
            return resultado
        finally:
            depois = retrato()
            custo = delta(antes, depois)
            pilha.pop()

            registro.update(custo)
            registro["chamadas"] += 1
            registro["s_proprios"] += custo["s"] - quadro["filhos_s"]

            if not ok:
                registro["falhas"] += 1
            else:
                registro["tamanho"] += contar(resultado)
                captura(tag, args, resultado, caminho)

            if pai:
                pai["filhos_s"] += custo["s"]
                pai["ultimo"] = retrato()

    return envolvida


def instalar(patches, modulo, nome, contar=tamanho, rotulo=None):
    original = getattr(modulo, nome)
    patches.enter_context(
        patch.object(modulo, nome, medir(rotulo or nome, original, contar))
    )


try:
    with redirect_stdout(Silencio()), redirect_stderr(Silencio()):
        from django.conf import settings
        from django.contrib.auth.models import User
        from django.core.paginator import Paginator
        from django.db import connection, transaction
        from django.test import RequestFactory, override_settings
        from django.utils import timezone

        from chamados import juizes, views_resolver as vr
        from chamados.services import resolver, verbos
        from chamados.services import tarefa_do_dia as td
        from chamados.services import carga_pergunta_viva as cv
        from escala.services import leitor_celula
        from folha import export
        from folha.services import competencia_paga
        from ponto import turnos
        from ponto.services import dia_pago, gestao_he
        from ponto.services import he_pendente_lavrado as hl

        def preparar_gaveta(adm):
            # Mesma escolha de pessoa feita pelo smoke.
            agora = timezone.now()
            he = vr._pendencia_de_he(adm)
            dados = resolver.fila({}, "", he, agora)
            linhas = resolver.por_pessoa(dados["vivos"])
            if not linhas:
                raise LookupError
            return linhas[0]["caso"]["colab"].pk

        caches = {
            alias: {"BACKEND": "django.core.cache.backends.dummy.DummyCache"}
            for alias in settings.CACHES
        }

        with override_settings(CACHES=caches), ExitStack() as patches:
            # A renderização usa as funções reais, inclusive a casca.
            patches.enter_context(
                patch.object(vr, "list",
                             medir("empresas_lista", builtins.list, len),
                             create=True)
            )

            for nome in ("_exige_acesso", "_dia", "_quadros"):
                instalar(patches, vr, nome)
            instalar(patches, vr, "_pendencia_de_he", tamanho_he)
            instalar(patches, vr, "render", lambda r: len(r.content))

            instalar(patches, resolver, "chamados_por_lado", len)
            instalar(patches, resolver, "particionar_verbos",
                     lambda r: len(r["mapa"]))
            instalar(patches, verbos, "particionar_verbos",
                     lambda r: len(r["mapa"]))
            instalar(patches, verbos, "creditos_perguntas",
                     lambda r: len(r[0]) + len(r[1]))
            instalar(patches, resolver, "casos_de_chamado", len)
            instalar(patches, resolver, "casos_de_he", len)
            instalar(patches, resolver, "no_recorte", len)
            instalar(patches, resolver, "_com_dia", len)
            instalar(patches, resolver, "dias_do_fato", len)
            instalar(patches, resolver, "chamados_de_folha_paga", len)
            instalar(patches, resolver, "fila", lambda r: len(r["vivos"]))
            instalar(patches, resolver, "por_pessoa", len)
            instalar(patches, resolver, "com_resposta", len)
            instalar(patches, resolver, "da_pessoa", lambda r: len(r[0]))
            instalar(patches, resolver, "dia_da_pessoa")

            instalar(patches, gestao_he, "pendentes_na_central", tamanho_he)
            instalar(patches, gestao_he, "itens_sem_decisao", len)
            instalar(patches, gestao_he, "_cadastro", len)
            instalar(patches, gestao_he, "estado_por_dia", tamanho)
            instalar(patches, gestao_he, "enriquecer", tamanho_enriquecido)
            instalar(patches, hl, "ler", tamanho_foto)
            instalar(patches, dia_pago, "soma_do_periodo",
                     lambda r: len(r[0]))

            instalar(patches, turnos, "dias_das_batidas_identificadas", len)
            instalar(patches, turnos, "_carregar_dias_das_batidas", len)
            instalar(patches, turnos, "marcacoes_cruas_por_dia",
                     lambda r: sum(map(len, r.values())))
            instalar(patches, juizes, "_pergunta_viva_mais_nova", len)
            instalar(patches, juizes, "_dias_com_pergunta_viva", len)
            instalar(patches, competencia_paga, "competencias_ja_pagas", len)
            instalar(patches, export, "competencia_entregue")
            instalar(patches, leitor_celula, "grade_da_celula",
                     lambda r: len(r["dias"]))
            instalar(patches, td, "carga_da_tarefa")
            instalar(patches, td, "tarefa_do_dia")
            instalar(patches, cv, "carga_da_vida")
            instalar(patches, Paginator, "get_page",
                     lambda r: len(r.object_list))

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '6000ms'")

                with connection.execute_wrapper(consulta):
                    adm = User.objects.filter(
                        is_superuser=True, is_active=True
                    ).order_by("pk").first()

                    if adm is None:
                        raise LookupError

                    rf = RequestFactory()

                    if PARTE in (1, 2):
                        filtros = {} if PARTE == 1 else {"dia": "2026-12-24"}
                        req = rf.get("/chamados/resolver/", filtros)
                        req.user = adm
                        resposta = medir(
                            "VIEW", vr.pagina, lambda r: len(r.content)
                        )(req)
                    elif PARTE == 3:
                        pk = medir("PREPARO_GAVETA", preparar_gaveta)(adm)
                        req = rf.get("/chamados/resolver/")
                        req.user = adm
                        resposta = medir(
                            "GAVETA", vr.pessoa, lambda r: len(r.content)
                        )(req, pk)
                    else:
                        raise ValueError

                    status = resposta.status_code
                    if status != 200:
                        erros += 1

                transaction.set_rollback(True)

except BaseException:
    erros += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)

    for caminho, m in medidas.items():
        print(
            f"parte={PARTE} etapa={'/'.join(caminho)} "
            f"chamadas={m['chamadas']} "
            f"s={m['s']:.4f} s_proprios={m['s_proprios']:.4f} "
            f"s_sql={m['s_sql']:.4f} "
            f"consultas={m['consultas']} linhas_sql={m['linhas_sql']} "
            f"rowcount_desconhecido={m['rowcount_desconhecido']} "
            f"tamanho={m['tamanho']} falhas={m['falhas']}",
            flush=True,
        )

    universo["pessoas_brutas"] = len(pessoas_brutas)
    print("UNIVERSO", " ".join(
        f"{k}={v}" for k, v in sorted(universo.items())
    ), flush=True)

    raiz = ("VIEW",) if PARTE in (1, 2) else ("GAVETA",)
    total = medidas.get(raiz, Counter())

    print(
        f"TOTAL status={status} s={total['s']:.4f} "
        f"consultas={total['consultas']} "
        f"linhas_sql={total['linhas_sql']} "
        f"bytes_html={total['tamanho']}",
        flush=True,
    )

    if PARTE in (1, 2) and status == 200:
        for unidade in ("pessoas_brutas", "casos_brutos",
                        "pessoas_lado", "casos_lado"):
            n = universo[unidade]
            if n:
                print(
                    f"CUSTO unidade={unidade} n={n} "
                    f"s_por_unidade={total['s']/n:.6f} "
                    f"consultas_por_unidade={total['consultas']/n:.4f} "
                    f"linhas_por_unidade={total['linhas_sql']/n:.4f}",
                    flush=True,
                )

    print(f"SONDA s={time.perf_counter()-inicio:.3f}", flush=True)
    vigia.cancel()
    print(f"CONCLUIU parte={PARTE} erros={erros}", flush=True)
```

**Como

[truncado em 20000 de 36694 caracteres]

_7030 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
