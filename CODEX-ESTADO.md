# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 09:07** · publicado em **21/12/2026 09:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 09:07 · sessao 56ea92d31a97 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

## DIA-DA-BATIDA-JUIZ-UNICO — grupo (a), volta 2

Correção construída em [cinco arquivos autorizados](escala/utils.py). Certificação integral pendente.

| Regressão | Correção |
|---|---|
| C1 | Fatiamento AST ajustado, com as asserções preservadas. `escala/tests/test_dia_batida_c1.py:136-152` |
| C2 | Saída legada já pareada deixa de ser regularizável, preservando a cobrança da saída genuinamente órfã. `chamados/services/disputa_emissao.py:786-826` |
| C3 e os dois vermelhos adicionais | A sobra alinhada conserva sua linha e a reconciliação procura a ocorrência por identidade. `escala/utils.py:1960-2001,2112-2149` |

## RED e controles

Execução local em memória, com os corpos reais das funções e injeção da fonte da base pelo `FONTES_MUTADAS` (`chamados/tests/e4_catracas.py:6-9`).

| Prova | Resultado |
|---|---|
| RED original sobre `5a7e7f6c6` | 4 testes, 11 falhas de asserção |
| RED das duas novas provas sobre `fff4262de` | 2 testes, 3 falhas, 0 erros |
| Cura em memória de disputa, grade e vigia | 6 testes, **OK** | [nao verificado]
| C1 — módulo completo | 10 testes, **OK** | [nao verificado]
| Duas catracas em memória | 54 testes, **OK** | [nao verificado]

Referências dos RED: `chamados/tests/test_cross_meianoite_nucleo.py:59-116`, `escala/tests/test_razao_sobra_fonte.py:86-198`, `ponto/tests/test_vigia_pareador_celula.py:18-45`.

A reprodução em memória da fixture da parcial retornou `['23:45']`, identidade da S correta e `periodo_parcial='fora'`. `ponto/tests/test_parcial_borda_v2_direcao.py:215-268`.

## Mutantes

Os 11 mutantes executados em memória morreram por falhas de asserção.

- **M_disputa** — restaura as datas civis.
- **M_grade** — devolve a sobra livre à linha civil.
- **M_sobra** — desloca a sobra alinhada para a data civil.
- **M_reconc** — procura a saída na linha seguinte.
- **M_vigia** — restaura o leitor da base.
- **M_mapa** — descarta a projeção por PK.
- **M_lote / M_avulsa** — omitem a entrega do mapa pelo julgamento.
- **M_C2** — remove o reconhecimento da saída legada.
- **M_C2_controle** — remove a proteção da saída genuinamente órfã.
- **M_C3** — restaura a redistribuição indevida das sobras alinhadas de `fff4262de`.

Sítios dos mutantes em `chamados/services/disputa_emissao.py:804-824`, `escala/utils.py:1968-2001,2112-2149`, `ponto/turnos.py:1883-1886,3116-3133,3384-3396` e `ponto/services/vigia_pareador_celula.py`.

A baixa de três J permanece (`ponto/tests/test_contract_no_batida_date.py:405-406`).

## Execução pendente

```text
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest escala.tests.test_dia_batida_c1
Ran 10 tests — OK

ruff check <cinco Python alterados>
ruff: command not found

PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings_test <módulos do brief e regressões>
ModuleNotFoundError: No module named 'django.core'
```

Recorte Django, Ruff, DIFF das competências e opus final [nao verificado]. Os cinco arquivos compilam e `git diff --check` passou. [nao verificado]

## Entrega ao wrapper

**Base:** `fff4262de11ec98dbc3a8189e9086976c9ed8eaa`

**Hash do diff:** `a57b851aabe9094f4229ae2c5b5f87000a20c119`

Commit novo e respectivo SHA [nao verificado]. A escrita do commit está vedada nas regras do wrapper deste despacho. [nao verificado]

```text
LEI-AKITA: origem=disputa_emissao.py:786 e escala/utils.py:1960, testemunha=turnos.py:2214 e mapa por identidade da sobra, RED=test_fabrica_distingue_saida_legada_fechada_da_saida_orfa_do_dia e test_sobra_alinhada_na_ponta_fim_conserva_a_linha_da_regua, quem-mais-le=pergunta_no_app.py:176 e cartorio.py:818,1388, juizes novos=0, padrao=juiz unico / escritor unico
```

**Perguntas de lei: 0.**

## 21/12 09:07 · sessao 6d7255856ab4 · - · - · origem=Ronald (tmux)

RESUMO: lista+roteiro | proximo: corrida f4 por bin/sonda_leitura.sh | onde: app/ponto/portas/celula.py:1415-1473

## 1. Lista ao DP — fatia 3/4

A projeção x_2 fornecida cobre integralmente a empresa 2, com **138 dias positivos e 80.220 minutos**. Faltam as linhas individuais da empresa 4, que responde pelos outros 184 dias e 78.370 minutos. (`x_2_dias_previsto_positivo.txt:2-140`, `x_1_leitura_f3.md:46-48`.)

| Colab PK | Empresa PK | Primeiro positivo | Último positivo | Dias | Minutos | Classe O66 | Passado/hoje/futuro | Universo folha | Fonte x_2 |
|---:|---:|---|---|---:|---:|---|---|---|---|
| 305 | 2 | 21/09/26 | 20/10/26 | 30 | 12.600 | pos_demissao_cura | 30/0/0 | 0/30 | 2-31 |
| 393 | 2 | 22/09/26 | 20/01/27 | 61 | 36.600 | pos_demissao_cura | 45/1/15 | 0/61 | 32-46,49-63,79-93,109-124 |
| 970 | 2 | 20/10/26 | 20/01/27 | 47 | 31.020 | pos_demissao_cura | 31/1/15 | 1/47, em 20/10 | 48,64-78,94-108,125-140 |

**Saldo sem identificação individual:** empresa 4, dois colaboradores, classe `pos_demissao_dp`, 184 dias, 78.370 minutos, sendo 136 dias passados, dois hoje e 46 futuros. Ambos fora do universo mensal da folha nos dias positivos. PKs e datas extremas individuais [nao verificado]. (`x_1_leitura_f3.md:34-38,46-48,96-98`, `x_2_dias_previsto_positivo.txt:2-140`.)

### Faltas decididas — 10/2026

| Colab PK | Empresa PK | Dia | Falta decidida | Previsto atual | Competência | Fonte |
|---:|---:|---|---:|---:|---|---|
| 954 | 2 | 05/10/2026 | 440 min | 0 min | Paga | x_2:47; x_1:85 |
| [nao verificado] | 4 | [nao verificado] | 420 min | Positivo | Aberta | x_1:84 |

As referências aos anexos nesta resposta numeram o texto colado a partir de sua primeira linha.

### Encaminhamento ao DP

> Conferir, pelos PKs informados, a situação cadastral, a data da demissão e as datas de início e fim dos vínculos de escala, inclusive vínculos futuros. Conferir as duas faltas decididas preservando a lavratura e o passivo da O66. (`app/colaboradores/models.py:323-325`, `app/escala/models.py:1007-1013`, `app/docs/CORTES.md:888-893`.)

- **Tela do colaborador:** `/colaboradores/<pk>/editar/`. (`app/config/urls.py:26`, `app/colaboradores/urls.py:50`, `app/templates/colaboradores/editar.html:269-294`.)
- **Painel do vínculo:** `/colaboradores/vincular/<pk>/painel/`. (`app/colaboradores/urls.py:12`, `app/colaboradores/views.py:269-335`.)
- **Porta de correção do encerramento:** `encerrar_vinculo(ec, data_fim, autor=..., motivo=...)`, pelo responsável autorizado, com validação e trilha. A ação de desvincular disponível na tela fixa o encerramento em hoje. Tela específica para corrigir retroativamente apenas `data_fim` [nao verificado]. (`app/colaboradores/services/vinculo.py:854-880`, `app/escala/views.py:490-514`.)

Para completar a lista ao DP, faltam as linhas DIA da empresa 4 na projeção x_2. [nao verificado]

## 2. A fatia 4/4 já pode fechar?

**Ainda não.** A ENTRADA-DE-OBRA exige a incidência medida da classe que se pretende corrigir. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:757,927`.)

O estoque posterior sem batida própria é calculável com os números existentes. (`x_1_leitura_f3.md:20-24,129`.)

| Competência | Células posteriores | Dias com batida própria e célula | Células sem batida própria |
|---|---:|---:|---:|
| 10/2026 | 1.666 | 21 | 1.645 |
| 11/2026 | 1.773 | 8 | 1.765 |
| 12/2026 | 1.330 | 1 | 1.329 |
| 01/2027 | 322 | 0 | 322 |
| **Total** | **5.091** | **30** | **5.061** |

Fonte: `x_1_leitura_f3.md:20-24,129`.

A cronologia de nascimento dessas 5.061 células, sua relação com a gravação do desligamento e com o pouso da 2/4 estão [nao verificado]. [nao verificado]

### Constatações para o método f4

- **Nascimento:** `CelulaDia.gerada_em`, campo `DateTimeField(auto_now_add=True)`. (`app/escala/models.py:1860`.)
- **Escritor:** o comando `gerar_celulas` chama `gerar_celulas_periodo`, que cria a célula com `origem='gerada'`. A guarda exige cobertura do vínculo. O predicado T4.2 ainda não é chamado nesse nascimento, permitindo a criação quando o vínculo cadastral indevidamente cobre o dia posterior. (`app/ponto/management/commands/gerar_celulas.py:337-357`, `app/ponto/portas/celula.py:1415-1473`, `app/escala/alimentacao.py:213-224`.)
- **Origem:** geração e regeneração gravam igualmente `origem='gerada'`. A edição pode criar uma célula ou alterar a origem de uma existente. A identificação de criação pela edição usa a trilha `editar_dia` com `valor_antes=None`. O escritor automático exato permanece [nao verificado] quando os dois caminhos são indistinguíveis. (`app/ponto/portas/celula.py:343-348,648-655,742-772,1467-1473`.)
- **Gravação do desligamento:** a trilha estrita registra `efetivado_em`, anterior à escrita, e `historico_vinculo_id`, cujo `HistoricoVinculo.criado_em` é posterior à escrita. O intervalo entre esses carimbos fica indeterminado. (`app/colaboradores/services/desligamento.py:184,230-266`, `app/colaboradores/models.py:584`.)
- **Batida própria:** o dia é atribuído pela mesma autoridade consumida pela O143. O corte adicional no instante da criação usa as batidas atualmente apuráveis até aquele horário. A situação histórica de aprovação das batidas e os nascimentos de células posteriormente excluídas estão [nao verificado]. (`app/ponto/turnos.py:2992-3024,3380-3383`, `app/escala/services/previsto_cego.py:150-170`.)

## 3. Roteiro Python completo — f4

Para execução pelo `bin/sonda_leitura.sh <arquivo.py>`, em PROD. O roteiro consulta as tabelas persistidas de histórico e auditoria, emprega as travas do x_3 e emite somente identificadores, datas, classificações e contagens. (`bin/sonda_leitura.sh:4,38-58,235-240`, `app/core/models.py:285-308`.)

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — medida_f4.

LEI-AKITA 8: CLAUDE.md:29-30.
ENTRADA-DE-OBRA: CLAUDE.md:233-238.
Pouso 2/4: app/docs/RELATO.md:1300.

Mede células existentes de dia posterior ao desligamento
efetivado, com e sem batida própria atribuída pelo juiz.

Distingue estoque anterior, nascimento posterior à gravação
do desligamento e nascimento posterior ao pouso da 2/4. [nao verificado]

Não reconstrói células excluídas nem o estado histórico de
aprovação das batidas: [nao verificado].

Execução em PROD: [nao verificado].
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import (
    Colaborador,
    Empresa,
    HistoricoVinculo,
)
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import (
    celulas_do_periodo,
    folgas_do_periodo,
)
from escala.services.leitor_celula import (
    dia_posterior_ao_desligamento,
)
from escala.utils import minutos_previstos_do_dia
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela


[nome] = {
    "posterior": "app/escala/services/leitor_celula.py:39-46",
    "desligado": "app/colaboradores/services/desligamento.py:27-54",
    "janela": "app/ponto/janelas.py:54-69",
    "celulas": "app/escala/alimentacao.py:54-80",
    "criacao": "app/escala/models.py:1860",
    "unicidade": "app/escala/models.py:1991-1998",
    "origem_atual": "app/escala/models.py:1848-1849",
    "gerador": "app/ponto/portas/celula.py:1415-1473",
    "regenerador": "app/ponto/portas/celula.py:343-348",
    "edicao": "app/ponto/portas/celula.py:648-655,742-772",
    "guarda_vigencia": "app/escala/alimentacao.py:213-224",
    "comando_gerador": (
        "app/ponto/management/commands/gerar_celulas.py:337-357"
    ),
    "trilha_desligamento": (
        "app/colaboradores/services/desligamento.py:184,230-266"
    ),
    "leitor_trilha": (
        "app/chamados/services/trilha_reabertura.py:45-65"
    ),
    "historico": "app/colaboradores/models.py:548-589",
    "auditoria": "app/core/models.py:285-308",
    "batida": "app/ponto/turnos.py:3295-3318,3380-3383",
    "batida_limite": "app/ponto/turnos.py:2992-3024",
    "o143": "app/escala/services/previsto_cego.py:150-170",
    "previsto": "app/escala/utils.py:2395-2436",
    "universo": "app/ponto/services/fechamento.py:505-565",
    "marcos": "app/ponto/services/fechamento.py:1880-1905",
    "entrega": "app/folha/export.py:668-692",
    "pouso": "app/docs/RELATO.md:1300", [nao verificado]
    "fuso": "app/config/settings/base.py:94-96",
    "travas": "bin/sonda_leitura.sh:38-58,235-240",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

CRONOLOGIAS = (
    "antes_da_gravacao",
    "depois_da_gravacao",
    "intervalo_indeterminado",
    "sem_trilha_validada",
)

POUSO = ( [nao verificado]
    "antes",
    "minuto_indeterminado",
    "depois",
    "indeterminado",
)

ORIGENS = (
    "editada_com_trilha_de_nascimento",
    "gerar_celulas_ou_regenerar",
    "indeterminada",
)

REGISTROS = []
FALHAS = defaultdict(Counter)


def emitir(prefixo, dados):
    print(
        prefixo + json.dumps(
            dados,
            ensure_ascii=False,
            allow_nan=False,
        ),
        flush=True,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura e supressão de saída incidental.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        FALHAS[ref["competencia"]][alvo] += 1
        emitir("NAO_MEDIU ", {
            **ref,
            "alvo": alvo,
            "excecao": type(exc).__name__,
            "fonte": [nome][alvo],
            "resultado": "[nao verificado]",
        })
        return None


def iso(valor):
    return valor.isoformat() if valor is not None else None


def datas(ini, fim):
    return [
        ini + timedelta(days=i)
        for i in range((fim - ini).days + 1)
    ]


def aware(valor):
    return valor is not None and timezone.is_aware(valor)


def trilha_desligamento(pessoa):
    # Mesmo predicado e seleção cronológica do leitor existente.
    # app/chamados/services/trilha_reabertura.py:45-65
    evento = (
        LogAuditoria.objects.filter(
            esta_desligado(
                filtro=True,
                relacao="valor_depois",
            ),
            modelo="Colaborador",
            objeto_id=pessoa.pk,
            acao="editar",
        )
        .order_by("-criado_em", "-pk")
        .values("pk", "criado_em", "valor_depois")
        .first()
    )

    if evento is None:
        return {"estado": "sem_evento"}

    depois = evento["valor_depois"] or {}

    # Validação do evento contra o cadastro atual.
    if depois.get("data_demissao") != iso(pessoa.data_demissao):
        return {"estado": "evento_diverge_do_cadastro"}

    texto = depois.get("efetivado_em")
    inicio = parse_datetime(texto) if isinstance(texto, str) else None
    historico_pk = depois.get("historico_vinculo_id")

    if not aware(inicio) or not historico_pk:
        return {"estado": "evento_incompleto"}

    historico = (
        HistoricoVinculo.objects.filter(
            pk=historico_pk,
            colaborador_id=pessoa.pk,
            data=pessoa.data_demissao,
            motivo="desligamento",
        )
        .values("pk", "criado_em")
        .first()
    )

    if historico is None:
        return {"estado": "historico_ausente"}

    fim = historico["criado_em"]
    auditoria = evento["criado_em"]

    if not (
        aware(fim)
        and aware(auditoria)
        and inicio <= fim <= auditoria
    ):
        return {"estado": "cronologia_inconsistente"}

    return {
        "estado": "validada",
        "efetivado_em": inicio,
        "historico_criado_em": fim,
        "auditoria_criada_em": auditoria,
        "historico_pk": historico["pk"],
        "auditoria_pk": evento["pk"],
    }


def momento_desligamento(criacao, trilha):
    # Os limites circundam o save cadastral.
    # app/colaboradores/services/desligamento.py:184,230-266
    if not aware(criacao) or trilha.get("estado") != "validada":
        return "sem_trilha_validada"

    if criacao < trilha["efetivado_em"]:
        return "antes_da_gravacao"

    if criacao > trilha["historico_criado_em"]:
        return "depois_da_gravacao"

    return "intervalo_indeterminado"


def momento_pouso(criacao, inicio, fim):
    # RELATO:1300 informa o minuto 08:38.
    if not aware(criacao):
        return "indeterminado"

    if criacao < inicio:
        return "antes"

    if criacao >= fim:
        return "depois"

    return "minuto_indeterminado"


def primeiras_edicoes(celulas):
    eventos = (
        LogAuditoria.objects.filter(
            modelo="CelulaDia",
            acao="editar_dia",
            objeto_id__in=[c.pk for c in celulas],
        )
        .order_by("objeto_id", "criado_em", "pk")
        .values(
            "objeto_id",
            "valor_antes",
            "valor_depois",
        )
    )

    primeiras = {}

    for evento in eventos:
        primeiras.setdefault(evento["objeto_id"], evento)

    return primeiras


def origem_nascimento(celula, edicoes):
    # A primeira edição distingue nascimento de alteração.
    # app/ponto/portas/celula.py:742-772
    if edicoes is None:
        return "indeterminada"

    evento = edicoes.get(celula.pk)

    if evento is None:
        if celula.origem == "gerada":
            return "gerar_celulas_ou_regenerar"

        return "indeterminada"

    antes = evento["valor_antes"]
    depois = evento["valor_depois"] or {}

    if antes is None and depois.get("origem") == "editada":
        return "editada_com_trilha_de_nascimento"

    if isinstance(antes, dict) and antes.get("origem") == "gerada":
        return "gerar_celulas_ou_regenerar"

    return "indeterminada"


def estrato_batida(contagem):
    if contagem is None:
        return "indeterminada"

    return "propria" if contagem > 0 else "sem_batida"


def medir_batidas(carga, pessoa, ate):
    return Counter(
        carga.dia_das_batidas(
            pessoa,
            ate=ate,
        ).values()
    )


def medir_cortes_de_criacao(carga, pessoa, posteriores, agora):
    # A mesma autoridade, com corte temporal adicional.
    por_instante = {}
    por_dia = {}

    for dia, celula in posteriores:
        instante = celula.gerada_em

        if not aware(instante) or instante > agora:
            por_dia[dia] = None
            continue

        if instante not in por_instante:
            por_instante[instante] = medir_batidas(
                carga, pessoa, instante,
            )

        por_dia[dia] = por_instante[instante].get(dia, 0)

    return por_dia


def medir_previsto(pessoa, ini, fim, posteriores, celulas):
    escalas = list(
        pessoa.escalas.select_related("tipo_escala")
    )

    folgas = folgas_do_periodo(
        [e.pk for e in escalas], ini, fim,
    )

    return {
        dia: minutos_previstos_do_dia(
            pessoa,
            dia,
            celulas=celulas,
            folgas=folgas,
            escalas=escalas,
        )
        for dia, _ in posteriores
    }


def sondar(
    pessoa, comp, ini, fim, entrega, universo,
    agora, pouso_ini, pouso_fim,
):
    ref = {
        "empresa_pk": pessoa.empresa_id,
        "colab_pk": pessoa.pk,
        "competencia": comp,
    }

    dias = tentar(
        ref,
        "posterior",
        lambda: {
            d for d in datas(ini, fim)
            if dia_posterior_ao_desligamento(pessoa, d)
        },
    )

    if not dias:
        return

    celulas = tentar(
        ref,
        "celulas",
        lambda: celulas_do_periodo([pessoa.pk], ini, fim),
    )

    if celulas is None:
        return

    posteriores = sorted(
        (dia, celula)
        for (colab_pk, dia), celula in celulas.items()
        if colab_pk == pessoa.pk and dia in dias
    )

    if not posteriores:
        return

    carga = tentar(
        ref,
        "batida",
        lambda: CargaDaJanela([pessoa], ini, fim),
    )

    atuais = cortes = None

    if carga is not None:
        atuais = tentar(
            ref,
            "batida",
            lambda: medir_batidas(carga, pessoa, agora),
        )

        cortes = tentar(
            ref,
            "batida_limite",
            lambda: medir_cortes_de_criacao(
                carga, pessoa, posteriores, agora,
            ),
        )

    trilha = tentar(
        ref,
        "trilha_desligamento",
        lambda: trilha_desligamento(pessoa),
    )

    if trilha is None:
        trilha = {"estado": "falha_da_leitura"}

    edicoes = tentar(
        ref,
        "edicao",
        lambda: primeiras_edicoes(
            [celula for _, celula in posteriores]
        ),
    )

    previsto = tentar(
        ref,
        "previsto",
        lambda: medir_previsto(
            pessoa, ini, fim, posteriores, celulas,
        ),
    )

    for dia, celula in posteriores:
        antes_agora = (
            atuais.get(dia, 0)
            if atuais is not None else None
        )

        antes_criacao = (
            cortes.get(dia)
            if cortes is not None else None
        )

        criacao = celula.gerada_em

        linha = {
            **ref,
            "dia": iso(dia),
            "celula_pk": celula.pk,
            "data_demissao": iso(pessoa.data_demissao),
            "gerada_em": iso(criacao),
            "trabalha": celula.trabalha,
            "origem_atual": (
                celula.origem
                if celula.origem in ("gerada", "editada")
                else "outra"
            ),
            "origem_nascimento": origem_nascimento(
                celula, edicoes,
            ),
            "batidas_proprias": antes_agora,
            "batida": estrato_batida(antes_agora),
            "batidas_ate_geracao": antes_criacao,
            "batida_ate_geracao": estrato_batida(antes_criacao),
            "estado_trilha": trilha["estado"],
            "efetivado_em": iso(trilha.get("efetivado_em")),
            "historico_criado_em": iso(
                trilha.get("historico_criado_em")
            ),
            "auditoria_criada_em": iso(
                trilha.get("auditoria_criada_em")
            ),
            "historico_pk": trilha.get("historico_pk"),
            "auditoria_pk": trilha.get("auditoria_pk"),
            "momento_desligamento": momento_desligamento(
                criacao, trilha,
            ),
            "momento_pouso": momento_pouso(
                criacao, pouso_ini, pouso_fim,
            ),
            "previsto_min": (
                previsto[dia]
                if previsto is not None else None
            ),
            "entrega": entrega,
            "universo_folha": (
                pessoa.pk in universo
                if universo is not None else None
            ),
        }

        REGISTROS.append(linha)
        emitir("CELULA ", linha)


def resumir(linhas):
    valores = [
        r["previsto_min"]
        for r in linhas
        if r["previsto_min"] is not None
    ]

    return {
        "celulas": len({r["celula_pk"] for r in linhas}),
        "colabs": len({r["colab_pk"] for r in linhas}),
        "dias_colab": len({
            (r["colab_pk"], r["dia"]) for r in linhas
        }),
        "trabalha": sum(r["trabalha"] is True for r in linhas),
        "folga": sum(r["trabalha"] is False for r in linhas),
        "previsto_min_conhecido": sum(valores),
        "celulas_sem_medida_previsto": len(linhas) - len(valores),
    }


def por(linhas, campo, rotulos):
    return {
        rotulo: resumir([
            r for r in linhas if r[campo] == rotulo
        ])
        for rotulo in rotulos
    }


def estratificar(linhas):
    campos = (
        "

[truncado em 20000 de 29359 caracteres]

## 21/12 09:06 · sessao b3529b612d9d · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: lista+roteiro | proximo: DP recebe lista e PROD roda f4 | onde: app/ponto/portas/celula.py:1467-1473

## 1. Lista ao DP — fatia 3/4

Os números abaixo abrangem exclusivamente os dias de previsto positivo. As referências a x_2 contam o cabeçalho do anexo como linha 1.

| colab_pk | empresa_pk | Primeiro dia | Último dia | Dias | Minutos | classe_o66 | Passado/hoje/futuro | Universo folha | Fonte |
|---:|---:|---|---|---:|---:|---|---|---|---|
| 305 | 2 | 21/09/26 | 20/10/26 | 30 | 12.600 | pos_demissao_cura | 30/0/0 | Não | x_2:2-31 |
| 393 | 2 | 22/09/26 | 20/01/27 | 61 | 36.600 | pos_demissao_cura | 45/1/15 | Não | x_2:32-46,49-63,79-93,109-124 |
| 970 | 2 | 20/10/26 | 20/01/27 | 47 | 31.020 | pos_demissao_cura | 31/1/15 | Sim, 1 dia/660 min | x_2:48,64-78,94-108,125-140 |
| 41 | 4 | 21/09/26 | 20/01/27 | 100 | 43.090 | pos_demissao_dp | 74/1/25 | Não | x_2:141-165,187-211,233-256,277-302 |
| 510 | 4 | 21/09/26 | 20/01/27 | 84 | 35.280 | pos_demissao_dp | 62/1/21 | Não | x_2:166-186,212-232,257-276,303-324 |
| **Total** | | | | **322** | **158.590** | | **242/4/76** | **1 dia/660 min** | x_2:2-324 |

### Duas faltas decididas — competência 10/2026

| colab_pk | empresa_pk | Dia | Falta decidida (min) | Previsto atual (min) | Universo folha | Marco | Fonte |
|---:|---:|---|---:|---:|---|---|---|
| 954 | 2 | 05/10/26 | 440 | 0 | Sim | Paga | x_2:47; x_1:53,59 |
| 510 | 4 | 08/10/26 | 420 | 420 | Não | Aberta | x_2:179; x_1:53,59 |

### Texto para o DP

> Conferir pelos PKs acima a data de desligamento efetivado e as vigências das escalas cadastradas. Verificar vínculos que ainda cobrem dias posteriores à demissão, inclusive vínculos cadastrados para começar depois dela. Conferir também as duas faltas decididas de outubro, preservando as decisões existentes.

Autoridades cadastrais em `app/colaboradores/models.py:323-325`, `app/escala/models.py:1007-1013` e `app/colaboradores/services/vinculo.py:883-893`.

**Portas existentes**

- Consultar **Editar Colaborador**, por PK. A tela apresenta o desligamento e a respectiva data. `app/colaboradores/urls.py:50-53`, `app/templates/colaboradores/editar.html:269-285`.
- Encaminhar a correção de vigência remanescente pela porta `encerrar_vinculo`, que valida a data de fim e grava antes/depois. `app/colaboradores/services/vinculo.py:854-880`.
- Para vínculos futuros que nunca vigoraram, existe a porta `absorver_vigencias_posteriores`. A aplicabilidade aos cinco casos depende da conferência cadastral. `app/colaboradores/services/vinculo.py:784-851`.
- As ocorrências com batida própria dispõem do encaminhamento C14 existente. `app/escala/services/previsto_cego.py:150-170`.

**Fatia 3/4 encerrada sem construtor**, conforme a medida anterior e a ENTRADA-DE-OBRA. `CLAUDE.md:233-238`, x_1:35,46-57.

## 2. Método da sonda f4

### Autoridades e limites da medição

| Pergunta | Autoridade | Fonte |
|---|---|---|
| Quando nasceu a célula? | `CelulaDia.gerada_em`, campo `auto_now_add` preservado durante regenerações | `app/escala/models.py:1860-1875` |
| O dia é posterior ao desligamento efetivado? | `dia_posterior_ao_desligamento` | `app/escala/services/leitor_celula.py:39-46` |
| Tem batida própria atribuída ao dia? | `CargaDaJanela.dia_das_batidas` | `app/ponto/turnos.py:3380-3383` |
| Quando ocorreu a efetivação? | `LogAuditoria.valor_depois.efetivado_em` e `criado_em` | `app/colaboradores/services/desligamento.py:260-266`, `app/core/models.py:307` |
| Qual foi a origem? | `CelulaDia.origem` e trilha `editar_dia` | `app/escala/models.py:1848-1849`, `app/ponto/portas/celula.py:742-769` |

**A guarda T4.2 ainda não corta o nascimento no gerador.** O comando `gerar_celulas` chama `gerar_celulas_periodo`. A porta consulta a vigência da escala e cria a célula ausente sem consultar o predicado T4.2 ou a batida própria. `app/ponto/management/commands/gerar_celulas.py:349`, `app/ponto/portas/celula.py:1415-1473`.

Há três ressalvas relevantes.

- `origem='gerada'` é compartilhada pelo gerador e pela regeneração de vínculo. A atribuição exclusiva ao comando `gerar_celulas` está [nao verificado]. `app/ponto/portas/celula.py:345-346,1468-1473`.
- Uma célula editada pode ter nascido automaticamente. A primeira trilha `editar_dia`, com `valor_antes=None`, identifica o nascimento pela edição humana. `app/ponto/portas/celula.py:648-655,742-769`.
- A sonda mede nascimentos das células ainda existentes, com ausência de batida pela apuração corrente. Células posteriormente apagadas e a situação histórica exata das batidas no instante do nascimento estão [nao verificado]. `app/escala/alimentacao.py:54-81`, `app/ponto/turnos.py:2992-3024,3158-3163,3380-3383`.

O instante `efetivado_em` antecede a escrita do cadastro, e o carimbo da auditoria sucede a cascata. A sonda apresenta ambos e identifica o intervalo do próprio ato como indeterminado. O instante exato do commit está [nao verificado]. `app/colaboradores/services/desligamento.py:156-185,230-266`.

### Roteiro Python completo

Entregue em texto para execução posterior pelo `bin/sonda_leitura.sh`, com as travas do x_3. Execução em PROD [nao verificado].

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — f4.

ENTRADA-DE-OBRA: CLAUDE.md:233-238.
Contrato: app/docs/CORTES.md:887-894.
LEI-AKITA 8: CLAUDE.md:29-30.

Medida de nascimentos sobreviventes em dias posteriores ao
desligamento efetivado, sem batida própria na apuração corrente.

Execução exclusivamente leitora, pelo bin/sonda_leitura.sh.
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import celulas_do_periodo
from escala.services.leitor_celula import (
    _fora,
    dia_posterior_ao_desligamento,
)
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela


NV = "[nao verificado]"

[nome] = {
    "posterior": "app/escala/services/leitor_celula.py:39-46",
    "o66": "app/escala/services/leitor_celula.py:49-67",
    "celulas": "app/escala/alimentacao.py:54-81",
    "criacao": "app/escala/models.py:1860-1875",
    "origem": "app/escala/models.py:1848-1854",
    "gerador": "app/ponto/portas/celula.py:1415-1473",
    "command": "app/ponto/management/commands/gerar_celulas.py:349",
    "regenerador": "app/ponto/portas/celula.py:345-346",
    "edicao": "app/ponto/portas/celula.py:742-769",
    "estado_edicao": "app/ponto/portas/celula.py:648-655",
    "desligado": "app/colaboradores/services/desligamento.py:27-46",
    "efetivacao": "app/colaboradores/services/desligamento.py:230-266",
    "leitura_efetivacao": "app/chamados/services/trilha_reabertura.py:45-64",
    "trilha": "app/core/models.py:296-307",
    "batidas": "app/ponto/turnos.py:3380-3383",
    "janela": "app/ponto/janelas.py:66-69",
    "folha": "app/ponto/services/fechamento.py:505-566",
    "marcos": "app/ponto/services/fechamento.py:1880-1906",
    "travas": "bin/sonda_leitura.sh:39-59,235-240",
    "entrada": "CLAUDE.md:233-238",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

# Marco informado no enunciado. Segundos do pouso: NV. [nao verificado]
POUSO_INICIO = datetime(
    2026, 12, 21, 8, 38,
    tzinfo=ZoneInfo("America/Sao_Paulo"),
)
POUSO_FIM = POUSO_INICIO + timedelta(minutes=1)

REGISTROS = []
FALHAS = Counter()


def emitir(prefixo, dados):
    print(
        prefixo + json.dumps(
            dados, ensure_ascii=False, allow_nan=False,
        ),
        flush=True,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura. Mesmo padrão de proteção do x_3.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        FALHAS[alvo] += 1
        emitir("NAO_MEDIU ", {
            **ref,
            "alvo": alvo,
            "fonte": [nome][alvo],
            "excecao": type(exc).__name__,
            "resultado": NV,
        })
        return None


def instante(valor):
    if isinstance(valor, str):
        valor = parse_datetime(valor)

    if isinstance(valor, datetime) and timezone.is_aware(valor):
        return valor

    return None


def iso(valor):
    return valor.isoformat() if valor is not None else None


def ler_efetivacoes(ids):
    # Mesma autoridade e ordenação do leitor existente:
    # chamados/services/trilha_reabertura.py:45-64.
    ultimas = {}

    linhas = LogAuditoria.objects.filter(
        esta_desligado(filtro=True, relacao="valor_depois"),
        modelo="Colaborador",
        acao="editar",
        objeto_id__in=ids,
    ).order_by("criado_em", "pk").values(
        "pk",
        "objeto_id",
        "criado_em",
        "valor_depois__data_demissao",
        "valor_depois__efetivado_em",
    )

    for linha in linhas:
        ultimas[linha["objeto_id"]] = linha

    return ultimas


def ler_primeiras_edicoes(ids):
    primeiras = {}

    linhas = LogAuditoria.objects.filter(
        modelo="CelulaDia",
        acao="editar_dia",
        objeto_id__in=ids,
    ).order_by("criado_em", "pk").values(
        "pk",
        "objeto_id",
        "criado_em",
        "valor_antes",
        "valor_depois__origem",
    )

    for linha in linhas:
        primeiras.setdefault(linha["objeto_id"], linha)

    return primeiras


def comparar(a, b):
    if a is None or b is None:
        return NV

    if a < b:
        return "antes"

    if a > b:
        return "depois"

    return "igual"


def cronologia(celula, pessoa, evento):
    nascimento = instante(celula.gerada_em)
    efetivacao = carimbo = None
    trilha_pk = None

    # Associação ao desligamento que consta no cadastro corrente.
    if (
        evento is not None
        and evento["valor_depois__data_demissao"]
        == pessoa.data_demissao.isoformat()
    ):
        efetivacao = instante(
            evento["valor_depois__efetivado_em"]
        )
        carimbo = instante(evento["criado_em"])
        trilha_pk = evento["pk"]

    relacao = NV

    if (
        nascimento is not None
        and efetivacao is not None
        and carimbo is not None
        and efetivacao <= carimbo
    ):
        if nascimento < efetivacao:
            relacao = "antes_da_efetivacao"
        elif nascimento > carimbo:
            relacao = "depois_do_carimbo"
        else:
            relacao = "intervalo_do_ato"

    pos_pouso = NV

    if nascimento is not None:
        if nascimento < POUSO_INICIO:
            pos_pouso = "antes"
        elif nascimento >= POUSO_FIM:
            pos_pouso = "depois"
        else:
            pos_pouso = "minuto_do_pouso"

    return {
        "gerada_em": iso(nascimento),
        "efetivado_em": iso(efetivacao),
        "trilha_desligamento_em": iso(carimbo),
        "trilha_desligamento_pk": trilha_pk,
        "relacao_efetivado_em": comparar(
            nascimento, efetivacao,
        ),
        "relacao_carimbo": comparar(nascimento, carimbo),
        "cronologia_nascimento": relacao,
        "pouso_2_4": pos_pouso,
    }


def proveniencia(celula, primeira):
    # origem é estado registrado no modelo.
    origem = (
        celula.origem
        if celula.origem in ("gerada", "editada")
        else "outra"
    )

    escritor = NV

    if origem == "gerada":
        escritor = "gerador_ou_regenerador"

    if (
        origem == "editada"
        and primeira is not None
        and primeira["valor_depois__origem"] == "editada"
        and primeira["criado_em"] >= celula.gerada_em
    ):
        antes = primeira["valor_antes"]

        if antes is None:
            escritor = "editar_dia"
        elif isinstance(antes, dict):
            if antes.get("origem") == "gerada":
                escritor = "gerador_ou_regenerador"

    return {
        "origem_registrada": origem,
        "escritor_nascimento": escritor,
        "primeira_trilha_edicao_pk": (
            primeira["pk"] if primeira is not None else None
        ),
        "editada_em": iso(celula.editada_em),
        "regenerada_em": iso(celula.regenerada_em),
    }


def medir_batidas(pessoa, ini, fim, agora):
    # Mesma autoridade da f3 e da C14.
    carga = CargaDaJanela([pessoa], ini, fim)
    return Counter(
        carga.dia_das_batidas(pessoa, ate=agora).values()
    )


def medir_o66(pessoa, celulas):
    juiz = _fora(pessoa)
    return {
        c.data: str(juiz(c.data, None))
        for c in celulas
    }


def sondar_empresa(empresa, pessoas, ano, mes, agora):
    comp = f"{ano:04d}-{mes:02d}"
    ref = {
        "empresa_pk": empresa.pk,
        "competencia": comp,
    }

    ini, fim = janela_fechamento(mes, ano, empresa)

    marcos = tentar(
        ref, "marcos",
        lambda: marcos_da_competencia(empresa.pk, mes, ano),
    )

    if marcos is None:
        entrega = NV
    elif marcos["exportada"]:
        entrega = "exportada"
    elif marcos["marco"] == "aberta":
        entrega = "aberta"
    else:
        entrega = "nao_exportada_outro_marco"

    universo = tentar(
        ref, "folha",
        lambda: set(
            universo_da_competencia(
                mes, ano, empresa_id=empresa.pk,
            ).values_list("pk", flat=True)
        ),
    )

    emitir("JANELA ", {
        **ref,
        "inicio": iso(ini),
        "fim": iso(fim),
        "entrega": entrega,
        "marco": marcos["marco"] if marcos is not None else NV,
    })

    celulas = tentar(
        ref, "celulas",
        lambda: celulas_do_periodo(list(pessoas), ini, fim),
    )

    if celulas is None:
        return

    posteriores = defaultdict(list)

    for (cid, dia), celula in celulas.items():
        if dia_posterior_ao_desligamento(pessoas[cid], dia):
            posteriores[cid].append(celula)

    if not posteriores:
        return

    efetivacoes = tentar(
        ref, "efetivacao",
        lambda: ler_efetivacoes(list(posteriores)),
    )

    edicoes = tentar(
        ref, "edicao",
        lambda: ler_primeiras_edicoes([
            c.pk
            for grupo in posteriores.values()
            for c in grupo
            if c.origem == "editada"
        ]),
    )

    for cid, grupo in sorted(posteriores.items()):
        pessoa = pessoas[cid]
        ref_colab = {**ref, "colab_pk": cid}

        batidas = tentar(
            ref_colab, "batidas",
            lambda: medir_batidas(pessoa, ini, fim, agora),
        )

        o66 = tentar(
            ref_colab, "o66",
            lambda: medir_o66(pessoa, grupo),
        )

        evento = (
            efetivacoes.get(cid)
            if efetivacoes is not None else None
        )

        for celula in sorted(grupo, key=lambda c: c.data):
            dia = celula.data

            n_batidas = (
                batidas.get(dia, 0)
                if batidas is not None else None
            )

            if n_batidas is None:
                batida = "indeterminada"
            elif n_batidas:
                batida = "propria"
            else:
                batida = "sem_batida"

            primeira = (
                edicoes.get(celula.pk)
                if edicoes is not None else None
            )

            linha = {
                **ref_colab,
                "celula_pk": celula.pk,
                "dia": iso(dia),
                "data_demissao": iso(pessoa.data_demissao),
                "trabalha": celula.trabalha,
                "escala_geradora_pk": celula.escala_geradora_id,
                "batidas_proprias": n_batidas,
                "batida_estrato": batida,
                "classe_o66": o66[dia] if o66 is not None else NV,
                "entrega": entrega,
                "universo_folha": (
                    cid in universo if universo is not None else NV
                ),
                **cronologia(celula, pessoa, evento),
                **proveniencia(celula, primeira),
            }

            REGISTROS.append(linha)
            emitir("CELULA ", linha)


def resumir(linhas):
    return {
        "celulas": len(linhas),
        "colabs": len({r["colab_pk"] for r in linhas}),
    }


def estratificar(linhas, campos):
    grupos = defaultdict(list)

    for linha in linhas:
        chave = tuple(linha[campo] for campo in campos)
        grupos[chave].append(linha)

    return [
        {
            **dict(zip(campos, chave)),
            **resumir(grupo),
        }
        for chave, grupo in grupos.items()
    ]


def contagens(linhas):
    sem_batida = [
        r for r in linhas
        if r["batida_estrato"] == "sem_batida"
    ]

    apos_efetivacao = [
        r for r in sem_batida
        if r["relacao_efetivado_em"] == "depois"
    ]

    apos_carimbo = [
        r for r in sem_batida
        if r["cronologia_nascimento"] == "depois_do_carimbo"
    ]

    return {
        "estoque_posterior": resumir(linhas),
        "com_batida": resumir([
            r for r in linhas
            if r["batida_estrato"] == "propria"
        ]),
        "batida_indeterminada": resumir([
            r for r in linhas
            if r["batida_estrato"] == "indeterminada"
        ]),
        "sem_batida": resumir(sem_batida),
        "sem_batida_apos_efetivado_em": resumir(apos_efetivacao),
        "sem_batida_apos_carimbo": resumir(apos_carimbo),
        "sem_batida_apos_pouso": resumir([
            r for r in sem_batida
            if r["pouso_2_4"] == "depois"
        ]),
        "sem_batida_apos_carimbo_e_pouso": resumir([
            r for r in apos_carimbo
            if r["pouso_2_4"] == "depois"
        ]),
        "por_cronologia": estratificar(
            sem_batida, ("cronologia_nascimento",),
        ),
        "por_origem": estratificar(
            sem_batida, ("origem_registrada",),
        ),
        "por_escritor": estratificar(
            sem_batida, ("escritor_nascimento",),
        ),
        "gerar_celulas_exclusivo": NV,
        "por_pouso": estratificar(
            sem_batida, ("pouso_2_4",),
        ),
        "estratos": estratificar(sem_batida, (
            "empresa_pk",
            "cronologia_nascimento",
            "pouso_2_4",
            "origem_registrada",
            "escritor_nascimento",
            "classe_o66",
            "trabalha",
            "entrega",
            "universo_folha",
        )),
    }


def executar():
    banco = connection.settings_dict

    if (
        getattr(settings, "HASNER_SOMBRA", False)
        or banco["HOST"] != "saas_db"
        or banco["NAME"] != "saas_hasner"
        or banco["USER"] != "leitor"
        or connection.vendor != "postgresql"
        or connection.schema_name != "juliani"
        or connection.in_atomic_block
    ):
        raise SystemExit("trava da producao/leitor")

    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ, READ ONLY"
        )

        cursor.execute(
            "SELECT current_database(), current_user, session_user, "
            "current_setting('transaction_read_only')"
        )

        if cursor.fetchone() != (
            "saas_hasner", "leitor", "leitor", "on",
        ):
            raise SystemExit("trava SQL da producao/leitor")

        agora = timezone.localtime()

        emitir("METODO ", {
            "executado_em": iso(agora),
            "competencias": [
                f"{a:04d}-{m:02d}"
                for a, m in COMPETENCIAS
            ],
            "campo_nascimento": "CelulaDia.g

[truncado em 20000 de 23812 caracteres]

## 21/12 09:02 · sessao a52c68fdb000 · - · - · origem=Ronald (tmux)

- Nascimento da célula medido por `CelulaDia.gerada_em`, campo `auto_now_add=True` preservado nas reescritas. `app/escala/models.py:1860-1875`. Unicidade colaborador/data em `app/escala/models.py:1991-1998`.
- Escritores de nascimento: `gerar_celulas_periodo` em `app/ponto/portas/celula.py:1460-1473`, regeneração em `:343-348` e edição humana em `:749-758`. Ambos os escritores automáticos gravam `origem='gerada'`, impossibilitando atribuição individual ao cron pelo campo. Edição também altera a origem de células preexistentes.
- Para identificar nascimento humano, consultar a primeira trilha `LogAuditoria(acao='editar_dia', modelo='CelulaDia', objeto_id=cel.pk)`. `valor_antes=None` demonstra criação, enquanto um estado anterior com origem gerada demonstra edição posterior. A gravação da trilha é obrigatória. `app/ponto/portas/celula.py:648-655,742-772`.
- T4.2 julga o cadastro em `app/escala/services/leitor_celula.py:39-46`. O escritor exige cobertura da vigência, sem consultar T4.2 diretamente. `app/ponto/portas/celula.py:1460-1473`, `app/escala/alimentacao.py:213-224`.
- A efetivação cadastral possui trilha estrita com `valor_depois['efetivado_em']` e `historico_vinculo_id`. `app/colaboradores/services/desligamento.py:230-232,260-266`. A leitura existente dessa trilha usa `esta_desligado(filtro=True, relacao='valor_depois')` e o último evento por colaborador. `app/chamados/services/trilha_reabertura.py:45-65`.
- O intervalo entre `efetivado_em` e o `LogAuditoria.criado_em` abrange a gravação, sem identificar seu instante exato. Cronologia interna a esse intervalo [nao verificado]. `app/colaboradores/services/desligamento.py:156-184,230-266`, `app/core/models.py:307`.

## 21/12 09:02 · sessao 33c619872eab · - · - · origem=Ronald (tmux)

**Cadastro e correção**

- Conferir `Colaborador.situacao`, `data_demissao` e `EscalaColaborador.data_inicio`, `data_fim`, `ativa` (app/colaboradores/models.py:323-325; app/escala/models.py:1007-1013).
- Tela Editar Colaborador, por PK, exibe o desligamento e usa a porta `executar_desligamento`, que encerra os vínculos ativos na data informada (app/colaboradores/urls.py:50-53; app/templates/colaboradores/editar.html:269-292; app/colaboradores/services/desligamento.py:230-232).
- Para corrigir vínculo remanescente, existe `encerrar_vinculo(ec, data_fim, autor=..., motivo=...)`, com validação de vigência e trilha antes/depois. A porta já serve ao backfill de desligados (app/colaboradores/services/vinculo.py:854-880; app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:52-61). O admin de vínculos é somente leitura (app/escala/admin.py:31-49).
- A tela de desvinculação encerra na data de hoje (app/escala/views.py:488-514). Para correção retroativa, existe `corrigir_vinculo_retroativo` (app/colaboradores/services/vinculo.py:1012-1019).

**Carimbo de desligamento**

O executor registra `efetivado_em` no JSON `LogAuditoria.valor_depois`, vinculado ao registro de `HistoricoVinculo` (app/colaboradores/services/desligamento.py:256-266). A leitura existente da cronologia em `classificar_vivos_desligados` consulta os eventos `editar/Colaborador` pelo predicado real `esta_desligado`, ordena por `criado_em, pk` e utiliza `parse_datetime` e `timezone.is_aware` para interpretar `efetivado_em` (app/chamados/services/trilha_reabertura.py:45-64). Essa função inteira mede chamados vivos, mas documenta a autoridade temporal empregada pelo código.

Os carimbos `HistoricoVinculo.criado_em` e `LogAuditoria.criado_em` são `auto_now_add` (app/colaboradores/models.py:584; app/core/models.py:307). `Colaborador.atualizado_em` é genérico (app/colaboradores/models.py:381).

A intenção agendada escreve a data antecipadamente, preservando a situação até a efetivação (app/colaboradores/services/desligamento.py:191-205). Deve ser distinguida da efetivação. Ausência de evento inequívoco, histórico legado e horário de commit exato ficam [nao verificado].

## 21/12 09:02 · sessao 52f003a83099 · - · - · origem=Ronald (tmux)

- Use `dia_posterior_ao_desligamento` para selecionar os dias e `_fora` para classificação O66. São autoridades distintas da batida própria por dia. `app/escala/services/leitor_celula.py:39-67`.
- Use `janela_fechamento`, `celulas_do_periodo` e `CargaDaJanela(...).dia_das_batidas(pessoa, ate=agora)`. `app/ponto/janelas.py:66-69`, `app/escala/alimentacao.py:54-80`, `app/ponto/turnos.py:3380-3383`.
- A absence de batida é a resposta da apuração corrente. O estado histórico no instante do nascimento está [nao verificado]. `app/ponto/turnos.py:2992-3024,3158-3163,3202-3232`.
- As travas da x_3 são compatíveis com o executor real. `bin/sonda_leitura.sh:39-71,235-240`.
- A incidência dos nascimentos efetivos ainda está [nao verificado]. A medida da f3 contém estoque de células. A decisão da 4/4 depende do roteiro novo. `app/docs/CORTES.md:888-894`, `CLAUDE.md:233-238`, `x_1:43-45`.

Nenhum arquivo alterado.

## 21/12 09:02 · sessao 0219ce79e69c · - · - · origem=Ronald (tmux)

- `CelulaDia.gerada_em` é o campo de nascimento, `auto_now_add=True`. A regeneração preserva esse instante. `app/escala/models.py:1860-1875`.
- `gerar_celulas_periodo` cria a célula em `app/ponto/portas/celula.py:1467-1473`. A guarda atual consulta vigência e atividade da escala, sem consumir T4.2 ou consultar batida própria. `app/ponto/portas/celula.py:1435-1473`.
- `origem='gerada'` também é escrita pela regeneração, tornando indeterminada a distinção entre esses dois escritores. `app/ponto/portas/celula.py:344-346,1467-1473`.
- `origem='editada'` pode representar nascimento ou edição posterior. A trilha `editar_dia` permite identificar nascimento humano pelo `valor_antes=None`, conforme `app/ponto/portas/celula.py:648-655,742-769`.
- A trilha da efetivação fornece `efetivado_em`, consultado pela autoridade existente em `app/chamados/services/trilha_reabertura.py:45-64`. O ato antecede a gravação e a trilha sucede a cascata. O instante exato do commit está [nao verificado]. `app/colaboradores/services/desligamento.py:156-185,230-266`.
- O DP deve conferir inclusive vínculos ativos começando depois da demissão, expressamente recusados pela rotina de encerramento. `app/colaboradores/services/vinculo.py:883-893`.

Os números de nascimentos efetivos e suas origens individuais em PROD estão [nao verificado].

## 21/12 09:02 · sessao f99b339faa0c · - · - · origem=Ronald (tmux)

- **Conferência do DP por PK:** `/colaboradores/<pk>/editar/`, que exibe o desligamento, e `/colaboradores/vincular/<pk>/painel/`, para conferir o vínculo e histórico. Verificar `situacao`, `data_demissao`, `data_inicio`, `data_fim` e `ativa`. (`app/colaboradores/urls.py:12,50`, `app/templates/colaboradores/editar.html:281-294`, `app/colaboradores/models.py:323-325`, `app/escala/models.py:1007-1013`).
- **Porta de correção:** `encerrar_vinculo(ec, data_fim, *, autor=None, motivo='')`, com validação e trilha. O desvínculo disponível na tela fixa o dia de hoje. A existência de tela para corrigir retroativamente apenas `data_fim` está [nao verificado]. (`app/colaboradores/services/vinculo.py:854-880`, `app/escala/views.py:490-514`).
- **Carimbo do desligamento:** `HistoricoVinculo.criado_em`, gravado na transação de efetivação. Filtrar pelo colaborador, data da demissão e motivo `desligamento`, identificando a efetivação pelo evento emitido em `_efetivar`, distinguindo a intenção agendada. (`app/colaboradores/models.py:584`, `app/colaboradores/services/desligamento.py:155,184,195-205,230-234,258-266`).
- A confirmação estruturada adicional existe em `LogAuditoria.valor_depois`, que registra `efetivado_em`, `historico_vinculo_id`, situação e data da demissão. Para registros legados sem evidência inequívoca, marcar [nao verificado]. (`app/core/models.py:285-308`, `app/colaboradores/services/desligamento.py:263-266`).

O instante exato do commit está [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 21/12 09:01 · sessao 0d1c6c836c3c · - · - · origem=Ronald (tmux)

- T4.2 deve ser chamado por `dia_posterior_ao_desligamento(pessoa, dia)`. O predicado consulta desligamento efetivado conforme `esta_desligado`, que julga a situação gravada. (`app/escala/services/leitor_celula.py:39-46`, `app/colaboradores/services/desligamento.py:27-54`.)
- Carregar `celulas_do_periodo([pessoa.pk], ini, fim)` e `CargaDaJanela([pessoa], ini, fim).dia_das_batidas(pessoa, ate=agora)`. O primeiro retorna células persistidas, o segundo permite agrupar PKs pelo dia atribuído pelo juiz. (`app/escala/alimentacao.py:54-80`, `app/ponto/turnos.py:3295-3318,3380-3383`, `app/escala/services/previsto_cego.py:155-170`.)
- A ausência de batida é contemporânea à medição. O `ate` filtra timestamp no universo atualmente apurável, de modo que a ausência histórica no instante da criação permanece [nao verificado]. (`app/ponto/turnos.py:2992-3024,3156-3165`.)
- O escritor `gerar_celulas_periodo` ainda admite nascimento por vigência declarada, sem consultar T4.2. Fim de vínculo correto corta esse caminho por `vinculo_cobre_a_data`. (`app/ponto/portas/celula.py:1415-1473`, `app/escala/alimentacao.py:197-224`.)
- `origem='gerada'` é compartilhada pelos escritores de geração e regeneração. Uma edição pode criar uma célula ou mudar sua origem atual. A identificação inequívoca do escritor de nascimento permanece [nao verificado]. (`app/ponto/portas/celula.py:346,749-755,1468-1471`.)
- O estoque fornecido soma 5.061 células posteriores sem batida própria, distribuídas em 1.645, 1.765, 1.329 e 322. A incidência de nascimentos após a gravação do desligamento ou o pouso permanece [nao verificado]. (`x_1:40,43-45,62`.) [nao verificado]

## 21/12 09:01 · sessao ece97c4f4296 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 1 | proximo: registro E4D e opus final novo | onde: app/chamados/services/fio.py:325

**1. Bloqueio DESENHO da i10b curado.** O wrapper entrega `self._pergunta.resposta_colab` e conserva `self._leitura.respondida_em`, conforme o contrato da composta. A validação continua reduzida pelo ato. (`app/chamados/services/fio.py:314-330`, `app/chamados/models.py:5150-5163`)

**2. Fonte única do texto vigente restabelecida.**

- Web, modelo e fio administrativo conservam a carga convencional. (`app/chamados/views.py:235`, `app/chamados/models.py:2725`, `app/chamados/services/fio.py:349-351,517,567`)
- GET, janela, C6, espera e correção compartilham o texto da projeção. (`app/api/views.py:1097-1152`, `app/chamados/services/janela_colab.py:94-99`, `app/chamados/juizes.py:1599-1631`, `app/chamados/services/fio.py:252-269`)
- Cobrança, aviso e consulta avulsa conservam a mesma autoridade. (`app/chamados/services/cobranca.py:48`, `app/chamados/services/aviso_pendencia.py:9`, `app/api/views.py:2471`)
- `resposta_display` conserva a exceção expressamente autorizada pela F5. (`app/chamados/models.py:4477-4480`, `app/docs/BACKLOG.md:2433`)

Nenhuma segunda definição do texto vigente identificada no delta. (`app/chamados/services/fio.py:325-326`, `app/chamados/models.py:5158-5163`)

**3. Órfão eliminado.** As três asserções de `disputa_id`, disponibilidade de correção e `status_display` permanecem intactas. (`app/folha/tests/test_os6_botao_do_dia_c6.py:319-326`)

**4. Curas anteriores preservadas.**

- B1 — eleição após reabertura preservada. (`app/chamados/services/fio.py:353-377`, `app/api/tests/test_rotulo_da_espera_no_app.py:485-515`)
- B2 — recuo exclusivo do texto, com convergência comprovada pelos casos de resposta e correção entre consulta e prefetch. (`app/api/tests/test_rotulo_da_espera_no_app.py:517-600`)
- B3 — carga e julgamento únicos por PK preservados. (`app/chamados/services/pergunta_no_app.py:86-89`, `app/api/tests/test_rotulo_da_espera_no_app.py:602-640`)
- Preservados o pré-filtro `q_vivas` e a ausência de escrita do par no ORM. (`app/chamados/services/fio.py:314-330,358-369`)

**Evidência fornecida:** controle 450 verdes, RED e M1 com cinco falhas nos casos esperados (x_4:1-3). Volta do hash solicitado com 21.178 testes, zero vermelhos e Ruff verde (x_5:1). [nao verificado]

Nenhuma regressão bloqueante identificada pelo delta, conforme o PRINCÍPIO (`CLAUDE.md:158-174`). Identidade Git, execução independente e ocorrência em produção [nao verificado].

**Fila F1:** registrar a janela aceita na E4D pela sessão coordenadora. O registro ainda está pendente na cópia (`app/docs/BACKLOG.md:2433`). O comentário do serializador sobre a redução do par ficou impreciso, sem efeito funcional (`app/api/views.py:1148-1149`).

**APROVADO pelo verificador para seguir ao opus final novo.**

## 21/12 08:58 · sessao f6f97baf957b · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: lista | proximo: DP, fechar 3/4 sem construtor | onde: CLAUDE.md:233-238

**Decisão:** a GRADE ainda produz previsto positivo após o desligamento efetivado, mas a incidência medida é de **5 colaboradores, 322 dias e 158.590 minutos**, sem nenhuma competência ENTREGUE pelo K6 no universo medido. Aplica-se a saída simples da ENTRADA-DE-OBRA. (`app/escala/utils.py:2395-2436`, `CLAUDE.md:233-238`, x_1, CONTAGEM `previsto_positivo`.)

## 1. Medição por classe e competência

As referências `x_1:N` seguem a numeração do anexo colado, contando o comentário inicial como linha 1. Identifico também as classes para permitir a conferência de cada número. A correspondência com a numeração física do arquivo original está [nao verificado].

### Universo examinado

Cada valor representa **colaboradores distintos / dias-colaborador** na respectiva competência.

| Classe | 10 | 11 | 12 | 01 | Total distinto | Fonte |
|---|---:|---:|---:|---:|---:|---|
| Posterior | 358/10.196 | 412/11.933 | 441/12.784 | 441/13.671 | 441/48.584 | x_1:34 |
| Previsto positivo | 5/92 | 4/76 | 4/74 | 4/80 | 5/322 | x_1:35 |
| Previsto zero | 357/10.104 | 412/11.857 | 441/12.710 | 441/13.591 | 441/48.262 | x_1:36 |
| O66 cura | 347/9.886 | 400/11.589 | 428/12.402 | 428/13.268 | 428/47.145 | x_1:38 |
| O66 DP | 11/310 | 12/344 | 13/382 | 13/403 | 13/1.439 | x_1:39 |
| Batida própria | 4/21 | 2/8 | 1/1 | 0/0 | 6/30 | x_1:40 |
| Sem batida própria | 358/10.175 | 412/11.925 | 441/12.783 | 441/13.671 | 441/48.554 | x_1:41 |
| Célula trabalha | 72/1.109 | 81/1.131 | 49/324 | 4/80 | 150/2.644 | x_1:43 |
| Célula folga | 57/557 | 76/642 | 60/1.006 | 22/242 | 139/2.447 | x_1:44 |
| Sem célula | 285/8.530 | 328/10.160 | 383/11.454 | 437/13.349 | 437/43.493 | x_1:45 |

Autoridades consultadas: `app/escala/services/leitor_celula.py:39-67`, `app/escala/alimentacao.py:54-81`, `app/ponto/turnos.py:3380-3383`.

### Previsto positivo pela GRADE

Cada valor representa **colaboradores / dias / minutos de previsto**.

| Classe | 10 | 11 | 12 | 01 | Fonte |
|---|---:|---:|---:|---:|---|
| Todos os positivos | 5/92/41.910 | 4/76/38.550 | 4/74/37.430 | 4/80/40.700 | x_1:35 |
| O66 cura | 3/46/22.260 | 2/30/18.900 | 2/30/18.900 | 2/32/20.160 | x_1:38 |
| O66 DP | 2/46/19.650 | 2/46/19.650 | 2/44/18.530 | 2/48/20.540 | x_1:39 |
| Com batida própria | 1/18/7.560 | 1/7/2.940 | 0/0/0 | 0/0/0 | x_1:40 |
| Sem batida própria | 5/74/34.350 | 4/69/35.610 | 4/74/37.430 | 4/80/40.700 | x_1:41 |

Os 322 dias positivos têm `celula_trabalha=True`. Nenhum positivo foi encontrado em dia de folga ou sem célula. (`app/escala/models.py:1216-1243`, `app/escala/utils.py:2421-2436`, x_1:43-45.)

O impacto está concentrado em duas empresas.

| Empresa | Colabs distintos | Dias positivos | Minutos |
|---|---:|---:|---:|
| 2 — O66 cura | 3 | 138 | 80.220 |
| 4 — O66 DP | 2 | 184 | 78.370 |
| **Total** | **5** | **322** | **158.590** |

Fonte: x_1:35,38-39 e x_5:3, `ESTRATOS previsto_positivo`.

### Motor e assinaturas

| Classe | 10 | 11 | 12 | 01 | Fonte |
|---|---:|---:|---:|---:|---|
| FT motor | 0 | 0 | 0 | 0 | x_1:46 |
| HE motor | 0 | 0 | 0 | 0 | x_1:48 |
| Furo motor — colabs/dias/previsto | 5/75/34.770 | 4/69/35.610 | 4/74/37.430 | 4/80/40.700 | x_1:47 |
| FT folha | 0 | 0 | 0 | 0 | x_1:50 |
| FT comum | 0 | 0 | 0 | 0 | x_1:51 |
| HE feriado vinda de FT | 0 | 0 | 0 | 0 | x_1:52 |
| A8 e A2 em dia posterior | 0 | 0 | 0 | 0 | x_1:54-55 |
| A8 e A2 sustentadas exclusivamente por posteriores | 0 | 0 | 0 | 0 | x_1:56-57 |

**Furo:** 5 colaboradores, 298 dias e 148.510 minutos de previsto da GRADE. O valor monetário da falta calculada pelo motor está [nao verificado]. A sonda mede a presença em `resultado.datas_falta` e soma o previsto daqueles dias. (`app/ponto/motor_calculo_v2.py:2891-2911`, x_1:47, x_2, `medir_motor`.)

A ausência de A8/A2 posteriores foi verificada pelo juiz existente, incluindo a retirada contrafactual das células posteriores em memória. (`app/ponto/services/esmeril_espelho.py:81-132`, x_1:54-57, x_2, `medir_assinaturas`.)

### Lavratura e falta decidida

| Medida | 10 | 11 | 12 | 01 | Total | Fonte |
|---|---:|---:|---:|---:|---:|---|
| Dias com linha lavrada | 171 | 247 | 342 | 157 | 917 | x_1:34,62 |
| Previsto lavrado, min | 83.130 | 117.910 | 155.220 | 71.210 | 427.470 | x_1:34 |
| Linhas em dias de GRADE positiva | 62 | 46 | 0 | 0 | 108 | x_1:35 |
| Previsto lavrado nesses dias, min | 28.230 | 19.650 | 0 | 0 | 47.880 | x_1:35 |
| Previsto lavrado com GRADE zero, min | 54.900 | 98.260 | 155.220 | 71.210 | 379.590 | x_1:36 |
| Falta decidida e lavrada, colabs/dias/min | 2/2/860 | 0/0/0 | 0/0/0 | 0/0/0 | 2/2/860 | x_1:53,59 |

Os 917 dias lavrados resultam de `48.584 − 47.667`. A quantidade distinta de colaboradores com alguma linha lavrada está [nao verificado]. As FT e HE lavradas somam zero. (`app/ponto/services/dia_pago.py:930-953`, `app/ponto/models.py:333-374`, x_1:34,58-62.)

Das duas faltas decididas em outubro:

- Empresa 4, competência aberta, **420 minutos**, com previsto positivo.
- Empresa 2, competência marcada como paga, **440 minutos**, com previsto atual zero.

Fonte: `app/folha/export.py:169-181`, x_1:53,59 e x_5:2.

### Passado, hoje e futuro

A referência temporal é 21/12/2026, às 08:47, conforme x_1:4. As competências 10, 11 e 12 são integralmente passadas. A competência 01 começa naquele dia. (`app/ponto/janelas.py:66-69`, x_1:5-33.)

| Medida | Passado | Hoje, 21/12 | Futuro |
|---|---:|---:|---:|
| Dias posteriores | 34.913 | 441 | 13.230 |
| Colabs com previsto positivo | 5 | 4 | 4 |
| Dias com previsto positivo | 242 | 4 | 76 |
| Minutos de previsto positivo | 117.890 | 2.150 | 38.550 |
| Furo motor, dias | 218 | 4 | 76 |
| Batida própria, dias | 30 | 0 | 0 |
| Linhas lavradas | 760 | 14 | 143 |
| Previsto lavrado, min | 356.260 | 6.500 | 64.710 |
| Falta decidida, dias/min | 2/860 | 0/0 | 0/0 |

Fontes: x_1:34-35,40,47,53,62 e x_5:2-3. Na competência 01, a classe `falta_motor_furo` coincide integralmente com a classe `previsto_positivo`, permitindo deduzir sua divisão temporal.

Os furos futuros são resultado da apuração da janela integral. A autoridade da falta decidida é consultada separadamente. (`app/ponto/motor_calculo_v2.py:2878-2904`, `app/folha/export.py:169-181`.)

### Competência ENTREGUE — K6

**Zero dias e zero colaboradores em competência ENTREGUE**, em todas as classes das quatro competências medidas. (x_1:34-63, `por_entrega.exportada`.)

Em outubro, as empresas 2 e 3 possuem marco `paga`, com K6 falso. Nesse estrato estão 46 dias de previsto positivo, equivalentes a 22.260 minutos, dos quais 9.000 minutos de previsto lavrado. Há ainda os 440 minutos de falta decidida com GRADE zero. (`app/ponto/services/fechamento.py:1880-1905`, `app/folha/export.py:668-692`, x_1:9,13,35,53.)

O holerite publicado participa da guarda K9, consultada por colaborador. Dinheiro incorreto efetivamente pago, proteção K9 individual e erro causal em TXT anterior estão [nao verificado]. (`app/folha/export.py:709-740`, x_1:34-63, `erro_causal_no_txt_exportado`.)

## 2. ENTRADA-DE-OBRA — fatia 3/4

| Pergunta | Parecer |
|---|---|
| **1. JÁ FAZ?** | Parcialmente. O T4.1 apresenta previsto zero em `fora_vinculo`. A GRADE ainda resolve vínculo, trabalho e marcos, permitindo previsto positivo posterior. (`app/escala/services/leitor_celula.py:525-528`, `app/escala/utils.py:2421-2436`, x_1:35.) |
| **2. QUANTO AFETA?** | Cinco colaboradores e 322 dias, com FT, HE e A8/A2 posteriores zerados. O limite de abertura de obra por incidência deixou de ser atingido e nenhuma competência medida tem K6 verdadeiro. (`CLAUDE.md:233-238`, x_1:35,46-48,54-57.) |
| **3. CABE NA ORIGEM?** | Sim. A autoridade da GRADE possui sítio único para o previsto e a 2/4 entregou o predicado cadastral. A correção dos casos individuais cabe na conferência do vínculo pelo DP. A seleção vigente já considera sua cobertura temporal. (`app/escala/utils.py:2395`, `app/escala/services/leitor_celula.py:39-46`, `app/escala/alimentacao.py:282-298`.) |

**Fecha a 3/4 sem construtor e encaminha lista ao DP.** A lacuna semântica permanece registrada. A decisão de reduzir o escopo decorre da ENTRADA-DE-OBRA e da revisão expressamente determinada para a O50. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:889,927`.)

Uma eventual correção estrutural precisaria considerar também a alimentação do motor. O espelho constrói os dias previstos em `previstas_do_periodo`, e o fechamento tem seu próprio cursor de `eh_dia_trabalho`. Ambos são consumidores pertinentes da semântica. (`app/escala/alimentacao.py:396-432`, `app/ponto/services/espelho.py:1125-1131`, `app/ponto/services/fechamento.py:961-978`.)

**4/4 —** lista ao DP para o nascimento excepcional, pois os 6 colaboradores/30 dias com batida própria já têm célula e lavratura, conforme a interseção de x_1:40,45,62. A proteção contra novos nascimentos sem batida ainda carece da medida dos nascimentos efetivos. A competência 01 contém 322 células posteriores sem batida, de estoque, em pelo menos 22 colaboradores (x_1:40,43-44), cuja data de criação está [nao verificado]. A guarda da escrita e o passivo devem ser avaliados pelo contrato existente de `app/docs/BACKLOG.md:1515-1516`, `app/docs/CORTES.md:888-894` e `app/ponto/portas/celula.py:1415-1473`.

## 3. Saída simples

**Texto para o DP**

> Conferir o cadastro de vínculo de cinco colaboradores desligados que ainda apresentam jornada prevista após o desligamento efetivado.
>
> - Empresa 2 — três colaboradores, 138 dias e 80.220 minutos.
> - Empresa 4 — dois colaboradores, 184 dias e 78.370 minutos.
>
> Conferir também as duas faltas decididas em outubro, de 420 e 440 minutos. Preservar as decisões existentes, o passivo da O66 e as guardas da lavratura. Encaminhar os fatos com batida própria pela C14 e pela pauta do DP existente.

Fontes: x_1:35,38-40,53,59, x_5:3, `app/escala/services/previsto_cego.py:150-170`, `app/chamados/services/fabrica_da_celula.py:413-445`, `app/docs/LEIS.md:124`.

A relação nominal e a existência das pautas individuais estão [nao verificado]. A saída raspada contém os agregados por empresa. A C14 aplica ainda seus próprios limites de janela e elegibilidade. (`app/escala/services/previsto_cego.py:137-170,199-205`.)

**Linha proposta para o BACKLOG** (`app/docs/BACKLOG.md:1516`):

> 21/12 — fatia 3/4 FECHADA SEM CONSTRUTOR pela ENTRADA-DE-OBRA. Medida f3: previsto positivo pós-desligamento 5 colabs/322 dias/158.590 min; furo 5/298; FT, HE, A8/A2 posteriores e K6 entregue = 0. Lista DP, emp2 e emp4; conferir duas faltas decididas em 10. Passivo preservado. Fatia 4/4: nascimento excepcional com lista existente; incidência de novos nascimentos sem batida [nao verificado]. Fonte: x_1:35,38-40,43-63; CLAUDE.md:233-238.

## 4. Contradições e LEI-AKITA 8

**Números históricos.** O x_3 registra 108 colaboradores/2.546 células `trabalha=True` e 4.811 células posteriores no estoque de 11/11. A corrida atual encontra 150 colaboradores/2.644 células `trabalha=True` e 5.091 células posteriores nas quatro janelas selecionadas. São fotografias com recortes temporais distintos. A variação de estoque em universo idêntico está [nao verificado]. (`app/docs/BACKLOG.md:1516`, x_1:43-45.)

Os 4, 2 e 1 colaboradores com batida posterior das competências 10, 11 e 12 coincidem com o x_3. A invariância das respostas afirmada pelo x_4 exige comparação entre bases, ausente nesta medida. (`app/docs/CORTES.md:927`, x_1:40, x_4, seção “O que a fatia promete”.)

### Conferência dos universos

As partições de dias fecham aritmeticamente.

| Partição | Soma | Fonte |
|---|---:|---|
| Positivo + zero + indeterminado | 322 + 48.262 + 0 = 48.584 | x_1:34-37 |
| O66 cura + DP | 47.145 + 1.439 = 48.584 | x_1:34,38-39 |
| Com batida + sem batida + indeterminada | 30 + 48.554 + 0 = 48.584 | x_1:34,40-42 |
| Célula trabalha + folga + ausência de célula | 2.644 + 2.447 + 43.493 = 48.584 | x_1:34,43-45 |
| Com lavratura + sem lavratura | 917 + 47.667 = 48.584 | x_1:34,62 |

Há quatro ressalvas de universo, conforme LEI-AKITA 8 (`CLAUDE.md:29-30`).

- **Universo da folha:** dos 322 dias positivos, somente **1 dia/660 minutos** pertence ao universo mensal da folha. Os demais 321 dias/157.930 minutos estão fora dele. O impacto financeiro do escritor mensal precisa respeitar esse recorte. (`app/ponto/services/fechamento.py:505-565`, x_1:35, x_5:3.)
- **O66 DP:** os 13 colaboradores da classe global e os 6 com batida própria nas datas medidas respondem a perguntas diferentes. O T4.2 consulta existência de batida apurável posterior, enquanto a carga atribui cada batida ao dia da jornada. (`app/escala/services/leitor_celula.py:49-67`, `app/ponto/turnos.py:3380-3383`, x_1:39-40.)
- **Rótulo impreciso:** `ft_sem_escala_certa` mede o balde `comum` da partição. Esse balde também pode receber intermitentes. A contagem atual é zero, portanto o erro de rótulo está demonstrado no roteiro e não produz diferença numérica nesta corrida. (`app/ponto/calculador/regras.py:370-376,398-455`, x_2, `medir_particao` e `CLASSES`, x_1:51.)
- **Cobertura da medição:** `medicao_indeterminada=0`, mas o total de `falhas_da_sonda` previsto pelo roteiro não aparece no anexo podado. O contador também precisa ser interpretado pelos campos efetivamente testados em sua classe. Cobertura de todos os campos omitidos está [nao verificado]. (x_1:63, x_2, `CLASSES` e `contagens_finais`.)

**Parecer final:** os totais sustentam a saída simples para a 3/4. A distinção entre estoque histórico, incidência da GRADE, universo mensal da folha e fatos encaminháveis ao DP é indispensável para decidir a 4/4. (`CLAUDE.md:29-30,233-238`, `app/docs/CORTES.md:764,927`, x_1:34-45, x_5:3.)

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 08:51 · sessao 025980deafb3 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar selos integrados, inteira e sombra | onde: app/manage.py:11

**Cura e5 entregue na cópia, sem commit**, conforme a proibição expressa do wrapper. [nao verificado]

- HEAD confirmado: `fe01d16da862d6efbdfd9466c8933de5712aaf36`.
- SHA-256 do diff: `ad37b79539c98dc606389309e2280a1be1a47bee43da6a7c04a678329c081cb3`.
- Oito arquivos alterados, todos autorizados.

### Cura

- Noturno devido na FT bloqueada, conservando a decisão de HE. `app/ponto/motor_calculo_v2.py:1659`
- Recuperação da entrada no alcance V2, conservando a base recortada da HE. `app/ponto/motor_calculo_v2.py:1956`
- Proteção contra duplicação do par cru na mesma jornada. `app/ponto/motor_calculo_v2.py:2766`
- Transporte do adicional ao calculador e conservação na releitura. `app/ponto/calculador/alimentacao.py:380`, `app/ponto/calculador/periodo.py:780`

### RED e verde [nao verificado]

Execução isolada com `PYTHONDONTWRITEBYTECODE=1 python3 -B`, carregando as funções reais e substituindo em memória as dependências indisponíveis do Django.

| Execução | Resultado |
| "---" | "---" |
| RED antes da cura | 5 testes, 9 falhas | [nao verificado]
| Reexecução sobre a base | 7 testes, 11 falhas | [nao verificado]
| Candidata e5 | 7 testes, OK | [nao verificado]

Testemunhas em `app/ponto/tests/test_ramo2b_turno_que_cruza.py:304`, `app/ponto/tests/test_he100_dia_sem_previsto.py:367` e `app/ponto/tests/test_o280_bateria_da_lei.py:5559`.

### Mutantes finais

Todos executados em memória, com retorno 1.

| Mutante | Resultado observado |
|---|---|
| Restaurar entrada recortada | 360 em vez de 390 |
| Recuperar entrada diurna | 390 em vez de 360 |
| Recuperar entrada do Partido | 390 em vez de 360 |
| Usar entrada recuperada na base HE | HE indevida de 30 min |
| Usar base HE no teto de pontualidade | Desconto indevido de 30 min |
| Zerar noturno da FT | 0 em vez de 240 |
| Liberar demais horas da FT | 240 min indevidos |
| Retirar projeção do adicional | `KeyError: horas_noturnas` |
| Retirar proteção do motor | 411,4286 em vez de 205,7143 min legais |
| Retirar portão da releitura | Contador de duplicação zero |
| Zerar adicional na releitura | 0 em vez de 205,7143 |
| Usar entrada integral no leitor da base HE | Base 390 em vez de 360 |

Testes correspondentes em `app/ponto/tests/test_ramo2b_turno_que_cruza.py:326`, `:344`, `:355`, `app/ponto/tests/test_he100_dia_sem_previsto.py:370` e `app/ponto/tests/test_o280_bateria_da_lei.py:5585`, `:5600`.

O valor de 205,7143 minutos pertence à fixture sintética de 180 minutos de relógio × 8/7. A unidade dos 205 minutos de produção permanece [nao verificado].

### Selos e pendências

- Composição congelada e contagens estruturais passaram em memória. `app/core/tests/test_medida_turno_do_par.py:492`, `:518`
- Censo da geradora passou em memória. `app/escala/tests/test_contract_juiz_escala.py:220`
- Escritor único do noturno, sete testes passaram em memória. `app/ponto/tests/test_noturno_sitio_unico.py:107`
- Compilação dos oito arquivos e `git diff --check` passaram.
- Módulos integrados, API e inteira [nao verificado]. `python3 manage.py test ... --settings=config.settings_test` retornou `ModuleNotFoundError: No module named 'django.core'`. `app/manage.py:11`
- Ruff e mypy [nao verificado]. Ambos indisponíveis no Python local.
- DIFF por colaborador e rubrica das competências 11 e 12 [nao verificado].

### LEI-AKITA

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:1598,1961,2766, testemunha=app/ponto/calculador/alimentacao.py:380, RED=app/ponto/tests/test_ramo2b_turno_que_cruza.py:326 e app/ponto/tests/test_o280_bateria_da_lei.py:5585, quem-mais-le=app/ponto/calculador/periodo.py:739; app/ponto/services/dia_pago.py:238; app/folha/porta_export.py:341; app/ponto/janela_he.py:203, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

**Certificação RED-CERTO e APROVA-DIFF pendentes do Code e do opus verificador.**

## 21/12 08:46 · sessao 060fbe79c0fa · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor Codex da PROVA-POR-ENTRADA | onde: bin/tests/test_censo_antes_da_vaga.sh:2245

## PARTE A — Conferência do aval

**O aval confere com a lei viva.** É corte literal de Ronald, permitido pela L-117 e pela PARADA 2, que exige autorização expressa para dispensar execução de teste. A autorização delimita o selo, a ocasião e a condição da dispensa. (x_aval.txt:1-3; CLAUDE.md:189-192; app/docs/LEIS.md:140)

| Ponto | Julgamento |
|---|---|
| Substituição integral do CENSO-420-JA | Verde. Caem a cura por reaproveitamento de payloads, as três medições e a proibição de relançar a a16c antes do pouso. (app/docs/CORTES.md:932; x_aval.txt:1,5,7) |
| SELOS-LENTOS-JA | Verde. Continua proibido aumentar teto ou retirar selo. (app/docs/CORTES.md:767) |
| TRES-PARADAS | Verde. O novo corte excepciona a execução dos mutantes exclusivamente na volta do meio, mediante prova. (app/docs/CORTES.md:822; x_aval.txt:2-4) |
| Contagem | Verde. São 168 declarações `_mutante`, oito famílias de origem e oito de controle. (bin/tests/test_censo_antes_da_vaga.sh:34,2220-2243,2260-2567) |
| Pétrea | Verde. Construção pelo Codex, mão única, opus final completo e APROVA-DIFF. (CLAUDE.md:293-305) | [nao verificado]
| Instrumento novo | Verde. O trabalho cabe nas portas existentes de execução e certificação. (bin/volta_intermediaria.sh:16-32; bin/suite_impacto.py:289-315; bin/suite_impacto_host.sh:16-68) |

### Correções de redação e referências

- O número 168 está correto. A exigência explícita dos 168 consta do TRES-PARADAS; o SELOS-LENTOS-JA estabelece o objetivo de desempenho e as restrições da bateria. (app/docs/CORTES.md:767,822)
- As referências `CORTES.md:766,821,872` da conferência anterior correspondem nesta cópia a `:767,822,873`.
- Os tempos de 389,67 s e 601,84 s têm condições de carga diferentes. O encerramento do c420 está autorizado pelo novo aval. A equivalência das cargas permanece [nao verificado]. (x_aval.txt:5; app/docs/RELATO.md:1271)

### Condição necessária para construir

Há dois detalhes importantes no código vivo:

- O runner de host **remove expressamente** `SUITE_IMPACTO_VOLTA` e `VOLTA_PORQUE` ao entrar no isolamento. O selo atualmente não recebe a distinção entre volta intermediária e bateria final. (bin/suite_impacto_host.sh:218-220)
- O runner captura a saída dos selos e publica seu conteúdo quando há falha. Para a linha `prova=<commit>` aparecer também no verde, é necessário encaminhar a saída pertinente do censo pelo runner existente. (bin/suite_impacto_host.sh:47-67)

O item 5 autoriza decidir esse encaixe técnico. A excepcionalidade continua circunscrita ao censo, conforme o PROIBIDO do aval. (x_aval.txt:6,9)

## PARTE B — BRIEF AO CONSTRUTOR CODEX

**OBRA: ESMERIL-DA-FABRICA — PROVA-POR-ENTRADA-2112-0845**

PAPEL: construir

ARQUIVOS: bin/tests/test_censo_antes_da_vaga.sh, bin/suite_impacto.py, bin/volta_intermediaria.sh, bin/suite_impacto_host.sh, bin/tests/test_suite_impacto.py, bin/tests/test_volta_intermediaria_rc.sh, bin/tests/test_suite_impacto_host_mundo.sh

Os três arquivos de execução recebem somente o encaminhamento necessário da ocasião da bateria e da prova no log. Os respectivos selos existentes verificam esse encaminhamento. (bin/suite_impacto.py:303; bin/volta_intermediaria.sh:16-32; bin/suite_impacto_host.sh:47-67)

### DECISOES

**D1. Ocasião da execução.** A cadeia da volta do meio é:

```text
volta_intermediaria.sh <wt> <base> <saida>
  suite.sh --volta <base> [nao verificado]
    vizinhos_da_volta.py
      suite_impacto.executar(host=True)
        volta_intermediaria.sh --somente-host
          suite_impacto_host.sh
            test_censo_antes_da_vaga.sh
```

(bin/volta_intermediaria.sh:68-72; bin/suite.sh:271-274; bin/vizinhos_da_volta.py:27-33; bin/suite_impacto.py:289-305)

Encaminhar explicitamente a ocasião intermediária desde `suite_impacto.py:303`, pelas portas existentes, até exclusivamente a chamada do censo dentro de `selos_host`. A chamada tradicional de `--somente-host`, a bateria avulsa, o pre-opus e o pouso conservam execução integral. Ausência de indicação positiva significa execução integral. (bin/suite.sh:265-269; bin/volta_intermediaria.sh:30-32,73-84; bin/suite_impacto_host.sh:16-48)

Preservar a limpeza de ambiente do isolamento. A indicação da ocasião deve vir do argumento da porta, com encaminhamento restrito ao censo. (bin/suite_impacto_host.sh:218-220)

**D2. Fecho das entradas.** Comparar o selo e o seguinte núcleo de dependências, incluindo os imports tardios.

| Arquivo | Evidência de entrada |
|---|---|
| `bin/disjuntor.py` | Selo executa o CLI e pretool. (bin/tests/test_censo_antes_da_vaga.sh:729,1492) |
| `bin/hook_stop_fila1.py` | Leitores do topo, papel e espera. (bin/tests/test_censo_antes_da_vaga.sh:1738-1777) |
| `bin/orcamento_contexto.py` | Importado pelo disjuntor e hook. (bin/disjuntor.py:216,511; bin/hook_stop_fila1.py:1207,1250,1360) |
| `bin/relato_afirma_com_prova.py` | Imports tardios do disjuntor. (bin/disjuntor.py:316,348) |
| `bin/handoff_sessao.sh` | Executado em raiz de fixture. (bin/tests/test_censo_antes_da_vaga.sh:1750-1754) |
| `bin/codex_pergunta.sh` | Texto da gramática e das guardas lidas pelos juízes. (bin/tests/test_censo_antes_da_vaga.sh:752; bin/disjuntor.py:4101,4114) |
| `bin/mao_unica.py` | Import tardio e leitura do JUIZ-FECHADA. (bin/disjuntor.py:2498,4121,4204) |
| `bin/codex_limite_estado.py` | Import tardio do disjuntor, que também importa `orcamento_contexto`. (bin/disjuntor.py:4584-4585,4684; bin/codex_limite_estado.py:138) |
| `bin/disco_estado.py` | Import dinâmico do handoff. (bin/handoff_sessao.sh:98-99) |
| `bin/retencao_disco.py` | Import tardio de `disco_estado`, com dependência circular. (bin/disco_estado.py:269,469; bin/retencao_disco.py:502,509) |
| `bin/gerar_avais.py` | Execução condicional pelo handoff. (bin/handoff_sessao.sh:283-284) |
| `app/core/esteira_vigia.py` | Carregado por caminho pelo disjuntor, pelo módulo de disco e pelo próprio selo. (bin/disjuntor.py:278-282; bin/disco_estado.py:451-454; bin/tests/test_censo_antes_da_vaga.sh:1836-1842) |
| `bin/tests/test_censo_antes_da_vaga.sh` | Contém fixtures, executor, controles, inventário e mutações. (bin/tests/test_censo_antes_da_vaga.sh:25-34,2219-2259) |

Conferir também as dependências condicionais de `app/core/placar_estrutural.py`, `app/core/quarentena_lista.py` e a leitura de `app/core/juizes.py`, conforme o caminho efetivamente alcançado nas fixtures. A presença desses arquivos nas raízes artificiais precisa ser considerada, pois `_hf_topo` copia os Python de `bin/` e os documentos da fixture. (bin/handoff_sessao.sh:207-218; app/core/esteira_vigia.py:1219,1284; bin/mao_unica.py:204-214; bin/tests/test_censo_antes_da_vaga.sh:1752)

Há ainda duas leituras de universo amplo que devem continuar executando nesta rodada:

- A busca de `confere.rc` nos `.py` e `.sh` de `bin/` e `app/`. (bin/tests/test_censo_antes_da_vaga.sh:115-119,1466-1470)
- A cópia e compilação de `bin/` e do escritor do RELATO, necessárias aos controles. (bin/tests/test_censo_antes_da_vaga.sh:2231-2234)

Fechar a resolução de imports, inclusive eventual arquivo novo capaz de alterar a resolução de módulos. Se algum componente da entrada efetiva ficar indeterminado, executar os 168. (x_aval.txt:3)

**D3. Autoridade da prova.** Usar o commit mais recente da ancestralidade da `refs/heads/main` para o qual os registros existentes comprovem pouso e bateria integral de host verdes, vinculados à árvore efetivamente certificada. (x_aval.txt:2-4,9; .claude/skills/raias-e-pouso/SKILL.md:46-49)

O RELATO registra, por exemplo, o pouso `72b4c4691` e os 142 selos verdes da ABONO a11. É candidato à pesquisa da prova. O pouso mais recente localizado, `b62eb68f7`, tem registro de inteira e deploy verdes. A bateria completa de host desse último commit permanece [nao verificado]. (app/docs/RELATO.md:660-661,1294-1297)

O SHA certificado mais recente é **[nao verificado]** nesta leitura. A sessão deve resolvê-lo pelo Git e pelos registros de pouso e host já existentes, conferindo: [nao verificado]

- SHA completo, pertencimento à main por `git merge-base --is-ancestor` e identidade da árvore testada com a que pousou. [nao verificado]
- RC verde da bateria integral de host, vinculado ao mesmo pouso. O `CERTIFICA sha=...` da pista comprova a inteira Django e precisa da evidência complementar de host. (bin/suite.sh:792-795; bin/pista_certifica.sh:81-114)
- Ausência de ambiguidade quanto à execução integral dos mutantes. A prova pode ser reaproveitada somente se o selo certificado contiver exatamente a mesma implementação da candidata. (x_aval.txt:2-4)

Usar os recibos em `logs/<OBRA>/<etapa>/` e o RELATO existentes. A presença e o conteúdo bruto desses recibos permanecem [nao verificado]. Nenhum registro persistente novo deve ser criado para a prova. (.claude/skills/raias-e-pouso/SKILL.md:59-65; x_aval.txt:9)

**D4. Porteiro e inventário.** Decidir uma única vez no pai da execução, antes de lançar os quatro lotes. A decisão deve examinar os arquivos reais executados na candidata, comparando seus bytes com os blobs do SHA certificado em Git. Verificar todos os RCs do Git e da comparação, arquivos ausentes, tipos inesperados e resolução da raiz. Qualquer incerteza exige a rodada integral. (bin/tests/test_censo_antes_da_vaga.sh:121-140; x_aval.txt:2-3)

Local da redução de trabalho: `_mutante`, em `bin/tests/test_censo_antes_da_vaga.sh:2245-2248`, depois da declaração da unidade e antes de copiar, mutar e executar a família.

Preservar as 168 declarações e distinguir contabilmente unidades executadas de unidades cobertas pela prova. Adaptar a conferência do pai em `:143-161` para exigir resultados dos 16 grupos executados e a cobertura explícita dos 168 reaproveitados. Nenhuma unidade coberta pode receber um recibo falso de mutante morto. (bin/tests/test_censo_antes_da_vaga.sh:143-161,205-218,2245-2259)

As oito famílias seguintes rodam **tanto na origem quanto no controle**, em todas as execuções:

- `casos_rc`
- `casos_pretool`
- `casos_topo`
- `casos_papel`
- `casos_import`
- `casos_linha`
- `casos_pertenca`
- `casos_caminho`

(bin/tests/test_censo_antes_da_vaga.sh:2220-2243)

No verde por reaproveitamento, publicar pelo canal existente de saída do censo: [nao verificado]

```text
censo_antes_da_vaga: origem=8 controle=8 mutantes_executados=0 mutantes_por_prova=168 prova=<SHA completo>
```

A bateria integral deve declarar 168 executados e mortos. Encaminhar a linha do censo no runner também quando o RC for zero. (bin/tests/test_censo_antes_da_vaga.sh:157-161; bin/suite_impacto_host.sh:47-67)

**D5. Rito e limites.** O selo nomeia expressamente `disjuntor.py`, `hook_stop_fila1.py` e `codex_pergunta.sh`. É pétrea pelo JUIZ-FECHADA e pertence à classe entregue ao Codex na vigência atual. (bin/tests/test_censo_antes_da_vaga.sh:25; bin/codex_pergunta.sh:345-358; CLAUDE.md:293-305; app/docs/RELATO.md:1252)

Construir em cópia própria nova. Uma volta de construtor e verificador. O wrapper recusa HEAD avançado pelo construtor. Entregar a linha LEI-AKITA para o commit pela sessão. Mão única, verificador independente, inteira, opus final completo, APROVA-DIFF e pouso próprio de instrumento. (x_aval.txt:6; bin/codex_pergunta.sh:413-414; .claude/skills/codex-e-agentes/SKILL.md:28-35; .claude/skills/raias-e-pouso/SKILL.md:46-49)

### CASOS RED, controle e mutantes do porteiro

Casos exigidos pelo aval, exercitando o porteiro real com repositório Git de fixture:

| Caso | Resultado exigido |
|---|---|
| Volta do meio, certificado na main, entradas iguais | 16 famílias executadas, 168 cobertas pela prova, SHA no log. |
| Um byte diferente no arquivo diretamente testado | Execução integral. |
| Um byte diferente em dependência importada tardiamente | Execução integral. |
| Um byte diferente no escritor carregado por caminho ou no selo | Execução integral. |
| Git indisponível, blob ausente ou comparação inconclusiva | Execução integral. |
| Commit verde fora da main ou sem prova integral de host | Execução integral. | [nao verificado]
| Pre-opus, pouso, bateria avulsa ou modo ausente, mesmo com tudo igual | Execução integral. | [nao verificado]

(x_aval.txt:2-6,9; bin/tests/test_censo_antes_da_vaga.sh:128-161,2245-2259)

Mutantes adicionais do porteiro, julgados pela asserção correspondente:

1. Dispensar sempre.
2. Executar sempre, inclusive no caso de prova válida.
3. Ignorar diferença de bytes em entrada direta.
4. Excluir import tardio ou carregado por caminho da comparação.
5. Aceitar falha do Git como igualdade.
6. Aceitar SHA fora da main ou sem certificação integral.
7. Permitir reaproveitamento no pre-opus ou pouso. [nao verificado]
8. Omitir uma família de origem ou controle.
9. Contabilizar mutante reaproveitado como morto nesta execução.
10. Publicar SHA diferente daquele efetivamente comparado.

São mutantes propostos para a regra nova, além dos 168 históricos. O vermelho deve acontecer por asserção do comportamento exigido. O executor atual já separa falhas de preparação e execução de morte legítima de mutante. (CLAUDE.md:22-23; bin/tests/test_censo_antes_da_vaga.sh:2206-2213,2245-2259)

### Censo

leitores:

- bin/suite_impacto.py:303 — chamada da bateria na volta por impacto.
- bin/volta_intermediaria.sh:16 — execução e classificação do RC de host.
- bin/suite.sh:265 — bateria no caminho de motivo final.
- bin/suite_impacto_host.sh:16 — descoberta e execução dos selos.
- bin/tests/test_censo_antes_da_vaga.sh:143 — julgamento dos resultados dos lotes.
- bin/codex_pergunta.sh:406 — leitura textual do selo para classificação da permissão.
- bin/mao_unica.py:254 — classificação da petreidade.
- bin/tests/test_suite_impacto.py:957 — contrato dos tetos.
- bin/tests/test_suite_impacto_host_mundo.sh:409 — contrato de ambiente isolado.
- bin/tests/test_volta_intermediaria_rc.sh:63 — contrato da chamada somente-host.

escritores:

- bin/suite.sh:272 — origem da indicação intermediária na seleção por impacto.
- bin/suite_impacto.py:303 — encaminhamento da ocasião ao executor.
- bin/volta_intermediaria.sh:18 — encaminhamento à bateria de host.
- bin/tests/test_censo_antes_da_vaga.sh:138 — publicação da busca de sítios.
- bin/tests/test_censo_antes_da_vaga.sh:212 — recibo de unidade.
- bin/tests/test_censo_antes_da_vaga.sh:2568 — declaração das unidades de cada lote.
- bin/tests/test_censo_antes_da_vaga.sh:160 — veredito do selo.
- bin/suite_impacto_host.sh:47 — execução e captura da saída.
- bin/volta_intermediaria.sh:106 — publicação do resultado da volta.

### Recortes de partida

Comece daqui, explore somente o que faltar. (app/docs/CORTES.md:873)

`bin/suite_impacto.py:302-305`

```python
volta = Path(__file__).with_name('volta_intermediaria.sh')
rc = subprocess.run(['bash', str(volta), '--somente-host', str(raiz)], stdout=sys.stderr).returncode
if rc:
    print('FALHA IMPACTO: bateria de selos da candidata', file=sys.stderr)
```

`bin/suite_impacto_host.sh:218-220`

```bash
"${limite_cmd[@]}" bwrap --die-with-parent --unshare-net --unshare-pid --ro-bind / / --proc /proc --dev /dev --tmpfs /tmp --tmpfs /run \
  "${montagem_worktrees[@]}" "${montagem[@]}" "${git_mount[@]}" --chdir "$copia" --setenv TMPDIR /tmp \
  --unsetenv VOLTA_PORQUE --unsetenv SUITE_IMPACTO_VOLTA "$@" </dev/null
```

`bin/tests/test_censo_antes_da_vaga.sh:2245-2249`

```bash
_mutante() {  # <nome> <velho> <novo> <funcao de casos> [arquivo de bin/, default disjuntor.py]
  local M="$_JULGADA"
  _vez "mutante $1 | ${5:-disjuntor.py} | $4 | linha ${BASH_LINENO[0]}" || return 0
  _copia_limpa   # antes, e nao depois: cobre tambem a unidade anterior que parou no meio
  _mao muta "$M/${5:-disjuntor.py}" "$2" "$3" || { _executor "mutante-$1" "ancora nao casou 1x, ou a copia mutada nao compila"; _fecha_vez fim; return; }
```

### Módulos e selos a rodar

- RED e mutantes do porteiro dentro de `bin/tests/test_censo_antes_da_vaga.sh`.
- `bin/tests/test_suite_impacto.py`
- `bin/tests/test_volta_intermediaria_rc.sh`
- `bin/tests/test_suite_impacto_host_mundo.sh`
- `bin/tests/test_suite_motivo.sh`
- Selo integral, com 168 mutantes históricos mortos, no teto existente de 420 s.
- Volta, verificador, inteira, opus final e bateria integral de pouso. [nao verificado]

(bin/suite_impacto_host.sh:25-27; bin/tests/test_censo_antes_da_vaga.sh:34,157-161; CLAUDE.md:146-150,301-305)

### Fechamento pela sessão

Executar o item 6 imediatamente e preservar as cadeias em voo. O dado raspado já reporta o relançamento da a16c às 08:4x. Resultado [nao verificado]. Seguir com a volta_pr7, retomadas por teto após o pouso da fatia e LAÇO para vermelho real ou bloqueio do verificador. (x_aval.txt:7) [nao verificado]

Reescrever o RUNNER.md pela sessão, conforme o item 7 e o corte RUNNER-QUADRO-VIVO. Registrar o tempo antes/depois do selo na volta, com a prova do commit e o efeito real. Julgar as duas voltas e, verde a cadeia da a16c, seguir à etapa 2. (x_aval.txt:7-10; app/docs/CORTES.md:863)

LEI-AKITA: origem=bin/tests/test_censo_antes_da_vaga.sh::_mutante e bin/suite_impacto_host.sh::selos_host, testemunha=PROVA-POR-ENTRADA-2112-0845 e Git da main certificada, RED=igual-dispensa/diferente-executa/indisponivel-executa, quem-mais-le=censo acima, juizes novos=0, padrao=Architecture Conformance Test (armadilha: selar a FORMA e nao o SIGNIFICADO)

(Referência do padrão e da linha: app/docs/GLOSSARIO.md:15; CLAUDE.md:59-66.)

perguntas de lei: 0

## 21/12 08:45 · sessao 296b38e2d9ac · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: roteiro pronto | proximo: corrida por bin/sonda_leitura.sh | onde: app/escala/services/leitor_celula.py:39

```python
"""
O50-CELULA-APOS-DESLIGAMENTO — sonda da fatia 3/4.
Base informada: 1ce6b897707422bf2052e0ed036368e5a4a49d67.

ENTRADA-DE-OBRA — app/docs/CORTES.md:927; CLAUDE.md:233-238.

1. JA FAZ?

   Parcialmente. T4.1 apresenta previsto zero em fora_vinculo,
   mas a autoridade da GRADE ainda consulta o vínculo, o trabalho
   da célula e seus marcos.
   app/escala/services/leitor_celula.py:527-528
   app/escala/utils.py:2421-2436
   app/escala/models.py:1216-1243

   O motor ainda pode classificar como FT pelo vínculo, e A8/A2
   ainda consideram células posteriores ao desligamento.
   app/ponto/motor_calculo_v2.py:2729-2778
   app/ponto/services/esmeril_espelho.py:81-91

   A incidência contemporânea dessas classes está [nao verificado].

2. QUANTO AFETA?

   Medida histórica: 108 colaboradores, 2546 células trabalha=True.
   app/docs/CORTES.md:892

   Batida posterior: 4, 2 e 1 colaboradores nas competências
   10, 11 e 12, respectivamente.
   app/docs/CORTES.md:927

   Previsto positivo atual, minutos, FT, falta, HE, A8/A2,
   competência 01 e dinheiro errado já exportado [nao verificado].

3. CABE NA ORIGEM?

   A semântica do previsto cabe na autoridade existente da GRADE,
   consumindo o predicado cadastral T4.2 entregue pela 2/4.
   app/escala/utils.py:2395
   app/escala/services/leitor_celula.py:39-46

   O fato individual com batida própria já tem encaminhamento ao DP.
   app/escala/services/previsto_cego.py:150-170

   A necessidade quantitativa da construção da 3/4 depende desta
   medição [nao verificado].

CRITERIOS DE LEITURA

   Competências 10/2026, 11/2026, 12/2026 e 01/2027, pelas
   janelas integrais de cada empresa, com indicação de dia passado,
   hoje ou futuro. app/ponto/janelas.py:66

   O universo inclui desligados fora do universo mensal da folha,
   que também é consultado para estratificação.
   app/ponto/services/fechamento.py:505

   A classe global O66 e a batida própria atribuída ao dia são
   respostas distintas das autoridades existentes.
   app/escala/services/leitor_celula.py:49-67
   app/ponto/turnos.py:3380

   A8/A2 são consultadas na competência integral. A retirada, em
   memória, das células posteriores permite perguntar ao mesmo
   juiz se a assinatura sobreviveria.
   app/ponto/services/esmeril_espelho.py:81-132
   app/escala/services/escala_certa.py:35-45

   datas_falta do motor representa furo apurado. A falta decidida
   possui autoridade própria.
   app/ponto/models.py:359-374
   app/folha/export.py:169

   A entrega vigente é medida por K6. As rubricas lavradas são
   lidas adicionalmente por dia. A atribuição de erro monetário
   causal ao TXT entregue permanece [nao verificado].
   app/ponto/services/fechamento.py:1880
   app/folha/export.py:668
   app/ponto/services/dia_pago.py:930

   Execução deste roteiro em PROD [nao verificado].
"""

import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import celulas_do_periodo, folgas_do_periodo
from escala.services.leitor_celula import (
    _fora,
    dia_posterior_ao_desligamento,
)
from escala.utils import minutos_previstos_do_dia
from folha.export import datas_falta_janela
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import ResultadoMes
from ponto.services.dia_pago import (
    dobra_da_folga_feriado,
    linhas_do_periodo,
)
from ponto.services.esmeril_espelho import (
    _escala_do_colab,
    assinaturas_do_colab,
)
from ponto.services.espelho import autoridade_do_periodo
from ponto.services.fechamento import (
    marcos_da_competencia,
    universo_da_competencia,
)
from ponto.turnos import CargaDaJanela, turnos_do_colab


[nome] = {
    "Colaborador": "app/colaboradores/models.py:283",
    "Empresa": "app/colaboradores/models.py:40",
    "posterior": "app/escala/services/leitor_celula.py:39",
    "classe_o66": "app/escala/services/leitor_celula.py:49",
    "celulas_do_periodo": "app/escala/alimentacao.py:54",
    "folgas_do_periodo": "app/escala/alimentacao.py:83",
    "previsto": "app/escala/utils.py:2395",
    "janela": "app/ponto/janelas.py:66",
    "universo_folha": "app/ponto/services/fechamento.py:505",
    "marcos": "app/ponto/services/fechamento.py:1880",
    "entrega_k6": "app/folha/export.py:668",
    "motor": "app/ponto/services/espelho.py:1031",
    "ResultadoMes": "app/ponto/motor_calculo_v2.py:289",
    "ft_motor": "app/ponto/motor_calculo_v2.py:2729-2778",
    "furo_motor": "app/ponto/motor_calculo_v2.py:2903",
    "particao_ft": "app/ponto/calculador/regras.py:398",
    "dobra_feriado": "app/ponto/services/dia_pago.py:139",
    "falta_decidida": "app/folha/export.py:169",
    "carga_batidas": "app/ponto/turnos.py:3295",
    "batida_propria": "app/ponto/turnos.py:3380",
    "turnos": "app/ponto/turnos.py:1864",
    "assinaturas": "app/ponto/services/esmeril_espelho.py:94",
    "juiz_a8_a2": "app/ponto/services/esmeril_espelho.py:81",
    "escala_certa": "app/escala/services/escala_certa.py:35-45",
    "lavrado": "app/ponto/services/dia_pago.py:930",
    "campos_lavrados": "app/ponto/models.py:333-374",
    "travas": "bin/sonda_leitura.sh:39-58,235-240",
}

COMPETENCIAS = (
    (2026, 10),
    (2026, 11),
    (2026, 12),
    (2027, 1),
)

ENTREGAS = (
    "exportada",
    "aberta",
    "nao_exportada_outro_marco",
    "indeterminada",
)

REGISTROS = []
FALHAS = Counter()


def emitir(prefixo, dados):
    print(prefixo + json.dumps(
        dados,
        ensure_ascii=False,
        allow_nan=False,
    ), flush=True)


def tentar(ref, alvo, funcao):
    # Savepoint de leitura, conforme o molde x_3 fornecido.
    # Saídas incidentais e mensagens de exceção podem conter PII.
    try:
        with transaction.atomic():
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    return funcao()
    except Exception as exc:
        FALHAS[alvo] += 1
        emitir("NAO_MEDIU ", {
            **ref,
            "alvo": alvo,
            "excecao": type(exc).__name__,
            "fonte": [nome][alvo],
            "resultado": "[nao verificado]",
        })
        return None


def datas(ini, fim):
    return [
        ini + timedelta(days=i)
        for i in range((fim - ini).days + 1)
    ]


def medir_grade(pessoa, ini, fim, dias, celulas):
    # Lista inteira de vínculos, como exige utils.py:2415-2420.
    escalas = list(
        pessoa.escalas.select_related("tipo_escala")
    )
    folgas = folgas_do_periodo(
        [e.pk for e in escalas], ini, fim,
    )

    return {
        d: minutos_previstos_do_dia(
            pessoa, d,
            celulas=celulas,
            folgas=folgas,
            escalas=escalas,
        )
        for d in dias
    }


def medir_batidas(pessoa, ini, fim, agora):
    # Mesma porta da seleção O143.
    # app/escala/services/previsto_cego.py:155-170
    carga = CargaDaJanela([pessoa], ini, fim)
    mapa = carga.dia_das_batidas(pessoa, ate=agora)
    return Counter(mapa.values())


def medir_motor(aut, dias):
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    normais = defaultdict(list)
    folgas = defaultdict(list)

    # A atribuição é publicada pelo motor. [nao verificado]
    # app/ponto/motor_calculo_v2.py:313,3011
    for p in resultado.periodos:
        normais[dono[id(p)]].append(p)

    for p in resultado.periodos_ft:
        folgas[dono[id(p)]].append(p)

    faltas = set(resultado.datas_falta)
    medida = {}

    for d in dias:
        dia = ResultadoMes(
            periodos=normais[d],
            periodos_ft=folgas[d],
        )
        medida[d] = {
            "ft_periodos": len(folgas[d]),
            "ft_motor_min": 60 * dia.horas_ft,
            "furo_motor": d in faltas,
            "he50_motor_min": 60 * dia.horas_extra_50,
            "he100_motor_min": 60 * dia.horas_extra_100,
        }

    return medida


def medir_particao(pessoa, aut, dias, ano, mes):
    # Mesma partição consumida pelo fechamento.
    # app/ponto/services/fechamento.py:1223-1244
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    certas, feriados, comuns = particionar_ft(
        pessoa,
        resultado,
        aut.contexto_por_periodo_ft,
        {},
        competencia=(ano, mes),
    )

    ft_certa = Counter()
    ft_comum = Counter()
    he_feriado = Counter()

    for p in certas:
        ft_certa[dono[id(p)]] += p.minutos_trabalhados

    for p in comuns:
        ft_comum[dono[id(p)]] += p.minutos_trabalhados

    for f, he, _noturna in dobra_da_folga_feriado(
        feriados, dono,
    ):
        he_feriado[dono[id(f.periodo)]] += he

    return {
        d: {
            "ft_folha_min": ft_certa[d],
            "ft_sem_escala_min": ft_comum[d],
            "he100_feriado_ft_min": he_feriado[d],
        }
        for d in dias
    }


def medir_assinaturas(pessoa, ini, fim, celulas):
    # Resposta efetiva do juiz consultado pela escala certa.
    atual = assinaturas_do_colab(
        pessoa, ini, fim, so_escala=True,
    )

    if celulas is None:
        celulas = celulas_do_periodo(
            [pessoa.pk], ini, fim,
        )

    # Alimentação do mesmo núcleo de A8/A2.
    # app/ponto/services/esmeril_espelho.py:122-132
    cels = {d: c for (_, d), c in celulas.items()}
    turnos = [
        t for t in turnos_do_colab(pessoa, ini, fim)
        if t.data_turno
    ]
    por_dia = Counter(t.data_turno for t in turnos)
    bat_dia = Counter(
        t.data_turno for t in turnos for _ in t.batidas
    )

    # Controle da identidade da alimentação.
    controle = _escala_do_colab(cels, por_dia, bat_dia)

    assert all(
        set(controle.get(a, ())) == set(atual.get(a, ()))
        for a in ("A8", "A2")
    )

    # Contrafactual exclusivamente em memória.
    anteriores = {
        d: c for d, c in cels.items()
        if not dia_posterior_ao_desligamento(pessoa, d)
    }

    sem_posterior = _escala_do_colab(
        anteriores, por_dia, bat_dia,
    )

    return {
        a: {
            "atual": set(atual.get(a, ())),
            "sem_posterior": set(sem_posterior.get(a, ())),
        }
        for a in ("A8", "A2")
    }


def ler_lavrado(pessoa, ini, fim, ano, mes):
    linhas = linhas_do_periodo(pessoa, ini, fim)

    return {
        d: {
            "previsto_lavrado_min": float(l.minutos_previstos),
            "ft_lavrada_min": 60 * float(l.horas_folga_trabalhada),
            "falta_lavrada_min": 60 * float(l.horas_falta),
            "he50_lavrada_min": 60 * float(l.horas_extras_50),
            "he100_lavrada_min": 60 * float(l.horas_extras_100),
            "furo_lavrado": l.furo_apurado,
        }
        for d, l in linhas.items()
        if (l.ano, l.mes) == (ano, mes)
    }


CAMPOS_MOTOR = (
    "ft_periodos",
    "ft_motor_min",
    "furo_motor",
    "he50_motor_min",
    "he100_motor_min",
)

CAMPOS_PARTICAO = (
    "ft_folha_min",
    "ft_sem_escala_min",
    "he100_feriado_ft_min",
)

CAMPOS_LAVRADO = (
    "previsto_lavrado_min",
    "ft_lavrada_min",
    "falta_lavrada_min",
    "he50_lavrada_min",
    "he100_lavrada_min",
    "furo_lavrado",
)


def campos_do_dia(medida, dia, campos):
    resposta = medida.get(dia, {}) if medida is not None else {}
    return {campo: resposta.get(campo) for campo in campos}


def estrato_previsto(valor):
    if valor is None:
        return "indeterminado"
    if valor > 0:
        return "positivo"
    if valor == 0:
        return "zero"
    return "negativo"


def sondar(pessoa, ano, mes, janela, entrega,
           universo, agora):
    ini, fim = janela
    hoje = agora.date()

    # Nenhuma comparação própria com data_demissao.
    dias = [
        d for d in datas(ini, fim)
        if dia_posterior_ao_desligamento(pessoa, d)
    ]
    if not dias:
        return

    ref = {
        "colab_pk": pessoa.pk,
        "empresa_pk": pessoa.empresa_id,
        "competencia": f"{ano:04d}-{mes:02d}",
    }

    celulas = tentar(
        ref, "celulas_do_periodo",
        lambda: celulas_do_periodo([pessoa.pk], ini, fim),
    )

    grade = tentar(
        ref, "previsto",
        lambda: medir_grade(pessoa, ini, fim, dias, celulas),
    )

    def classes_o66():
        julgar = _fora(pessoa)
        return {d: str(julgar(d, None)) for d in dias}

    o66 = tentar(ref, "classe_o66", classes_o66)

    batidas = tentar(
        ref, "batida_propria",
        lambda: medir_batidas(pessoa, ini, fim, agora),
    )

    aut = tentar(
        ref, "motor",
        lambda: autoridade_do_periodo(
            pessoa, ini, fim, competencia=(ano, mes),
        ),
    )

    motor = particao = None

    if aut is not None:
        motor = tentar(
            ref, "motor",
            lambda: medir_motor(aut, dias),
        )

        particao = tentar(
            ref, "particao_ft",
            lambda: medir_particao(
                pessoa, aut, dias, ano, mes,
            ),
        )

    faltas_decididas = tentar(
        ref, "falta_decidida",
        lambda: set(datas_falta_janela(pessoa, ini, fim)),
    )

    assinaturas = tentar(
        ref, "assinaturas",
        lambda: medir_assinaturas(
            pessoa, ini, fim, celulas,
        ),
    )

    lavrado = tentar(
        ref, "lavrado",
        lambda: ler_lavrado(pessoa, ini, fim, ano, mes),
    )

    if assinaturas is not None:
        posteriores = set(dias)

        for a, sig in assinaturas.items():
            ocorrencias = sig["atual"] & posteriores
            if ocorrencias:
                emitir("ASSINATURA ", {
                    **ref,
                    "entrega": entrega,
                    "assinatura": a,
                    "dias_posteriores": [
                        d.isoformat() for d in sorted(ocorrencias)
                    ],
                    "dias_na_assinatura": len(sig["atual"]),
                    "dias_sem_posteriores": len(sig["sem_posterior"]),
                    "desaparece_sem_posteriores": (
                        bool(sig["atual"])
                        and not sig["sem_posterior"]
                    ),
                    "fonte": [nome]["juiz_a8_a2"],
                })

    for d in dias:
        previsto = grade[d] if grade is not None else None
        n_batidas = batidas.get(d, 0) if batidas is not None else None

        if n_batidas is None:
            estrato_batida = "indeterminado"
        elif n_batidas > 0:
            estrato_batida = "propria"
        else:
            estrato_batida = "sem_batida"

        tempo = (
            "passado" if d < hoje
            else "hoje" if d == hoje
            else "futuro"
        )

        celula = (
            celulas.get((pessoa.pk, d))
            if celulas is not None else None
        )

        linha = {
            **ref,
            "dia": d.isoformat(),
            "tempo": tempo,
            "entrega": entrega,
            "classe_o66": (
                o66[d] if o66 is not None else "indeterminada"
            ),
            "universo_folha": (
                pessoa.pk in universo
                if universo is not None else None
            ),
            "previsto_estrato": estrato_previsto(previsto),
            "previsto_min": previsto,
            "batida_estrato": estrato_batida,
            "batidas_proprias": n_batidas,
            "celula_existe": (
                celula is not None
                if celulas is not None else None
            ),
            "celula_trabalha": (
                celula.trabalha if celula is not None else None
            ),
            "falta_decidida": (
                d in faltas_decididas
                if faltas_decididas is not None else None
            ),
            "linha_lavrada_existe": (
                d in lavrado if lavrado is not None else None
            ),
            **campos_do_dia(motor, d, CAMPOS_MOTOR),
            **campos_do_dia(particao, d, CAMPOS_PARTICAO),
            **campos_do_dia(lavrado, d, CAMPOS_LAVRADO),
        }

        for a in ("A8", "A2"):
            sig = assinaturas[a] if assinaturas is not None else None

            linha[a] = (
                d in sig["atual"] if sig is not None else None
            )
            linha[a + "_sustenta_assinatura"] = (
                d in sig["atual"] and not sig["sem_posterior"]
                if sig is not None else None
            )

        REGISTROS.append(linha)
        emitir("DIA ", linha)


def positivo(r, campo):
    return r[campo] is not None and r[campo] > 0


# Classes de contagem sobre respostas já produzidas pelas autoridades.
# As classes podem se sobrepor.
CLASSES = {
    "posterior": lambda r: True,
    "previsto_positivo": lambda r: r["previsto_estrato"] == "positivo",
    "previsto_zero": lambda r: r["previsto_estrato"] == "zero",
    "previsto_indeterminado": lambda r: r["previsto_min"] is None,
    "pos_demissao_cura": lambda r: r["classe_o66"] == "pos_demissao_cura",
    "pos_demissao_dp": lambda r: r["classe_o66"] == "pos_demissao_dp",
    "batida_propria": lambda r: r["batida_estrato"] == "propria",
    "sem_batida_propria": lambda r: r["batida_estrato"] == "sem_batida",
    "batida_indeterminada": lambda r: r["batidas_proprias"] is None,
    "celula_trabalha": lambda r: r["celula_trabalha"] is True,
    "celula_folga": lambda r: r["celula_trabalha"] is False,
    "sem_celula": lambda r: r["celula_existe"] is False,
    "ft_motor": lambda r: positivo(r, "ft_periodos"),
    "falta_motor_furo": lambda r: r["furo_motor"] is True,
    "he_motor": lambda r: (
        positivo(r, "he50_motor_min")
        or positivo(r, "he100_motor_min")
    ),
    "ft_falta_he_motor": lambda r: (
        positivo(r, "ft_periodos")
        or r["furo_motor"] is True
        or positivo(r, "he50_motor_min")
        or positivo(r, "he100_motor_min")
    ),
    "ft_folha": lambda r: positivo(r, "ft_folha_min"),
    "ft_sem_escala_certa": lambda r: positivo(r, "ft_sem_escala_min"),
    "he_feriado_vinda_de_ft": lambda r: positivo(r, "he100_feriado_ft_min"),
    "falta_decidida": lambda r: r["falta_decidida"] is True,
    "A8": lambda r: r["A8"] is True,
    "A2": lambda r: r["A2"] is True,
    "A8_sustentada_por_posteriores": lambda r: (
        r["A8_sustenta_assinatura"] is True
    ),
    "A2_sustentada_por_posteriores": lambda r: (
        r["A2_sustenta_assinatura"] is True
    ),
    "ft_lavrada": lambda r: positivo(r, "ft_lavrada_min"),
    "falta_lavrada": lambda r: positivo(r, "falta_lavrada_min"),
    "he_lavrada": lambda r: (
        positivo(r, "he50_lavrada_min")
        or positivo(r, "he100_lavrada_min")
    ),
    "ft_falta_he_lavrada": lambda r: any(
        positivo(r, c)
        for c in (
            "ft_lavrada_min",
            "falta_lavrada_min",
            "he50_lavrada_min",
            "he100_lavrada_min",
        )
    ),
    "sem_lavratura": lambda r: r["linha_lavrada_existe"] is False,
    "medicao_indeterminada": lambda r: (
        r["classe_o66"] == "indeterminada"
        or r["entrega"] == "indeterminada"
        or r["universo_folha"] is None
        or r["linha_lavrada_existe"] is None
        or any(r[c] is None for c in (
            "previsto_min",
            "batidas_proprias",
            "ft_periodos",
            "furo_motor",
            "he50_motor_min",
            "he100_motor_min",
            "ft_folha_min",
            "falta_decidida",
            "A8",
            "A2",
        ))
    ),
}

METRICAS = (
    "previsto_min",
    "ft_motor_min",
    "he50_motor_min",
    "he100_motor_min",
    "ft_folha_min",
    "ft_sem_escala_min",
  

[truncado em 20000 de 27079 caracteres]

## 21/12 08:42 · sessao ba72b2451f14 · LOTE-CONHECE-A-IRMA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suíte ORM e ruff, contador na sombra e opus final | onde: app/chamados/services/validacao.py:1385

**LOTE-CONHECE-A-IRMA l1 construído nos seis arquivos autorizados.**

- A classificação admite a irmã única pelo elo `pergunta_origem` e mantém o conflito quando existem duas ou mais batidas apuráveis próximas. (`app/chamados/services/validacao.py:1385`)
- A identidade é compartilhada com a eleição para plantio, preservando suas guardas. (`app/chamados/services/materializacao.py:140–171`)
- Textos da Central e da prévia atualizados. (`app/templates/chamados/painel_gestao.html:17`, `app/templates/chamados/partials/_lote_preview.html:14`)

### RED-CERTO

Antes da cura, a matriz em memória apresentou quatro falhas de classificação, todas por obter B quando a regra exigia A. Após a cura e a ampliação das provas, o resultado observado foi:

```text
Criterio da base (reposto em memoria) testes= 5 falhas= 6 erros= 0 [nao verificado]
Cura testes= 5 falhas= 0 erros= 0 [nao verificado]
```

(`app/chamados/tests/test_fila_validar_lote.py:22`, `app/chamados/tests/test_bug_par_projetado.py:55`)

Comando reproduzível, executado em memória:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import ast, datetime, io, unittest
from pathlib import Path
from types import SimpleNamespace
from unittest import TestCase as MemoryTestCase
from unittest.mock import patch
from zoneinfo import ZoneInfo
from chamados.tests.e4_catracas import FONTES_MUTADAS
dt = datetime
class DatabaseError(Exception):
    pass
classes = []
for path, names, test in [
    ('chamados/tests/test_fila_validar_lote.py', {'LoteIrmaMemoriaTest'}, 'LoteIrmaMemoriaTest'),
    ('chamados/tests/test_bug_par_projetado.py', {'DIA', 'D1', 'TZ', 'ts', '_foto_volta_apagada', 'LoteGuardaParidadeMemoriaTest'}, 'LoteGuardaParidadeMemoriaTest'),
]:
    nodes = [n for n in ast.parse(Path(path).read_text()).body if getattr(n, 'name', '') in names or
             isinstance(n, ast.Assign) and isinstance(n.targets[0], ast.Name) and n.targets[0].id in names]
    exec(compile(ast.Module(body=nodes, type_ignores=[]), path, 'exec'))
    classes.append(globals()[test])
def rodar(rotulo):
    suite = unittest.TestSuite(unittest.defaultTestLoader.loadTestsFromTestCase(c) for c in classes) [nao verificado]
    r = unittest.TextTestRunner(stream=io.StringIO()).run(suite) [nao verificado]
    print(rotulo, 'testes=', r.testsRun, 'falhas=', len(r.failures), 'erros=', len(r.errors)) [nao verificado]
    return r
path = 'chamados/services/validacao.py'
fonte = Path(path).read_text()
ini = fonte.index('    proximas = list(')
fim = fonte.index('\n        return LOTE_B', ini)
FONTES_MUTADAS[path] = fonte[:ini] + '    if batidas_apuraveis(perg.disputa.colaborador, slot.ts - perto, slot.ts + perto).exists():' + fonte[fim:]
red = rodar('Criterio da base (reposto em memoria)')
FONTES_MUTADAS.clear()
verde = rodar('Cura') [nao verificado]
assert len(red.failures) == 6 and not red.errors and verde.wasSuccessful() [nao verificado]
PY
```

### Mutantes

Os 16 mutantes aplicados individualmente em memória produziram as falhas esperadas. [nao verificado]

| Mutação | Testemunha |
|---|---|
| Retirar PK distinta, mesma disputa, mesmo dia, motivo complementar ou mesmo sufixo, separadamente | `test_fila_validar_lote.py:77` |
| Aceitar batida sem elo, aceitar qualquer irmã, ignorar segunda batida ou deduplicar pela pergunta | `test_fila_validar_lote.py:77` |
| Tornar cada borda estrita, incluir retratadas ou derivar pela data civil | `test_fila_validar_lote.py:77` |
| Engolir falha de consulta | `test_fila_validar_lote.py:121` |
| Retirar reclassificação sob trava | `test_fila_validar_lote.py:135` |
| Desarmar guarda de paridade com `_viz = None` | `test_bug_par_projetado.py:56` |

### Provas pela porta real

Escritas e pendentes de execução ORM [nao verificado]:

- Plantio E 13:00, irmã preservada e sequência E–S–E–S. (`app/chamados/tests/test_fila_validar_lote.py:451`)
- Multiplicidade física pelo mesmo elo. (`app/chamados/tests/test_fila_validar_lote.py:469`)
- Conflito após prévia e antes da trava. (`app/chamados/tests/test_fila_validar_lote.py:498–504`)
- Slot noturno e recusa por paridade com devolução da validação. (`app/chamados/tests/test_bug_par_projetado.py:200–213`)

### Censo e portão

Fila, contador e prévia leem o classificador compartilhado (`validacao.py:1438`, `views_cobrar.py:306`, `:371`, `:384`). Chat e mensageria também o consomem (`core/views_ia.py:140`, `api/views_mensageria.py:560`). A eleição para plantio e as irmãs em voo permanecem na mesma autoridade (`materializacao.py:216`, `:2333`). O CLI utiliza sua classificação própria (`validar_classe_a.py:41`).

- Sintaxe Python dos quatro arquivos alterados verificada.
- Ruff indisponível (`command not found`). Resultado [nao verificado].
- Módulos ORM indisponíveis (`ModuleNotFoundError: No module named 'django.test'`). Suíte inteira [nao verificado]. [nao verificado]
- Contador de irmã ambígua na sombra e certificação Code/opus [nao verificado].

Base informada `fe01d16da862d6efbdfd9466c8933de5712aaf36`. Commit reservado ao wrapper, conforme proibição expressa. SHA-256 dos seis arquivos, na ordem do brief, concatenando caminho e conteúdo delimitados por NUL:

`c9797d453dd940afdb41b95d097de2fa4bfc86981fc6f86be0139c8b5a4fb2b2`

LEI-AKITA: origem=app/chamados/services/validacao.py:1385, testemunha=app/chamados/services/materializacao.py:140 + app/ponto/models.py:45 + app/ponto/turnos.py:2992, RED=app/chamados/tests/test_fila_validar_lote.py:77 + app/chamados/tests/test_bug_par_projetado.py:213, quem-mais-le=validacao.py:1224 + :1245 + :1438 + views_cobrar.py:306 + :371 + :384 + core/views_ia.py:140 + api/views_mensageria.py:560 + materializacao.py:216 + :2333, juizes novos=0, padrao=juiz unico.

## 21/12 08:35 · sessao bfdea17e7222 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: gravar confere.rc pelo escritor existente e liberar construtor_e5 na vez da fila, com brief_e5 pronto | onde: app/docs/PROMPTS.md:4160

## 1. Reconferência do 1025 — VERDE [nao verificado]

A única divergência do laudo das 08:27 está respondida pelo corte 0835, que fixa expressamente o contador em 128. `x_aval_0835.txt:2`

| Contagem | Resultado |
|---|---:|
| Contador corrigido | 128 |
| Classes: 91 + 22 + 2 + 12 + 1 | 128 |
| Destinos: 111 + 13 + 4 | 128 |
| Divergência restante | 0 |

Fontes: `x_aval_0835.txt:2`, `app/docs/BACKLOG.md:2146`, `app/docs/RELATO.md:13155` (recorte fornecido).

A entrega registrada cumpre o contador corrigido do 1025. A ressonda com zero diferença também consta do RELATO fornecido. `app/docs/RELATO.md:13151,13155`

Permanecem **[nao verificado]** os detalhes individuais das listas, a exatidão dos totais por empresa, os motivos individuais das exclusões, a preservação efetiva do gravado, TXT e motor e a execução da ressonda. Pelo item (2) do 0835, essas pendências de verificação não seguram código. `x_aval_0835.txt:3`

## 2. Compatibilidade do 0835 com a regra viva — VERDE [nao verificado]

- **Item (4), PARADA 3.** Compatível. A regra viva prevê corrigir e registrar divergência respondida pela lei escrita e prosseguir, preservando a reconferência obrigatória. `CLAUDE.md:193-225`
- **Item (5), ENTRADA-DE-OBRA.** Compatível. Remedir o impacto no dia e encerrar pela saída simples quando houver menos de 10 colaboradores e nenhum dinheiro errado exportado respeita o critério vigente. Continuam aplicáveis as demais perguntas de entrada e o teto da obra. `CLAUDE.md:233-238`, `app/docs/CORTES.md:757,868,927`
- **Gravado, TXT e exportada.** Compatível com a L-113. A proibição específica delimita os atos autorizados nesta obra, preservando o regime geral de recálculo e as guardas vigentes. `app/docs/LEIS.md:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-44`
- **Preservar a trava e limitar o ! do motor.** Compatível com a LEI-AKITA, a PARADA 2 e o próprio ! do NOTURNO. `CLAUDE.md:26-32,189-192`, `app/docs/PROMPTS.md:2838`
- **Reconferência real.** O item (3) respeita a exigência de laudo verde com prova da chamada real pelo escritor existente. `CLAUDE.md:223-225`, `bin/disjuntor.py:3686-3726`

## 3. Itens 1 e 3 do laudo anterior — VERDE [nao verificado]

- A lista ao DP, a regra de folga trabalhada, o alcance da entrada antecipada e o destino dos pares abertos e repetidos continuam compatíveis com os cortes e a L-099. `app/docs/CORTES.md:755,766`, `app/docs/LEIS.md:124`
- As horas de relógio e reduzidas permanecem compatíveis com o cálculo existente e a rubrica do Domínio. `app/ponto/motor_calculo_v2.py:1089`, `app/folha/export.py:461`
- A cura e5 permanece autorizada dentro do ! existente, reconstruída sobre a main. O 0835 reafirma expressamente o teto de uma volta e o alcance do motor. `app/docs/PROMPTS.md:2838,4157`, `x_aval_0835.txt:4,7`

**Nota:** o literal independente do item (2) do 0815 permanece [nao verificado]. Seus limites estão expressamente incorporados ao 0835. `x_aval_0835.txt:4`

**Conclusão:** os dois avais conferem. A e5 pode abrir conforme a fila e o rito de gravação existente, com registro do contador 128 no RELATO. `x_aval_0835.txt:4,8`

Gravação do recibo e estado efetivo do construtor: [nao verificado].

## 21/12 08:31 · sessao fa8a31ea7b04 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

## DIA-DA-BATIDA-JUIZ-UNICO — B2

**Cura construída na cópia, com certificação pendente.**

Base confirmada: `5a7e7f6c67165aa3a22b6d55a1c6550c042a6632`. Alterados os 11 arquivos autorizados, conforme `git diff --name-only`. O SHA da cura depende do commit pelo wrapper.

### Entrega

| Sítio | Cura |
|---|---|
| Cartório | Piso de adesão pelo dia atribuído à primeira PK apurável. `cartorio.py:1430` |
| Núcleo | Dia atribuído obrigatório nos pares julgados. Ausência declara cobertura incompleta. `nucleo.py:115` |
| Alimentação | Recusa de rubricas com períodos sem dia atribuído. `alimentacao.py:440` |
| DiaPago | Recusa antes da substituição da lavratura quando falta autoridade. `dia_pago.py:112,376` |
| Testemunhas | Ausência declarada na comparação espelho–DiaPago e na medição do teto de HE. `porta_export.py:115,351` |

**Baixa efetiva de três J:** 30 → 27. O segundo instrumento passou de B1=44 para 43 e de 47 para 46 derivações. `test_contract_no_batida_date.py:407`, `test_medida_turno_do_par.py:131-132`. [nao verificado]

### RED e mutantes

Execuções com `PYTHONDONTWRITEBYTECODE=1 python3 -`, carregando as funções reais em memória e substituindo as dependências de infraestrutura indisponíveis.

| Caso | Base | Cura | Mutante |
|---|---|---|---|
| Cartório, ambas as marcas em D+1 | Piso D+1 | Piso D | Restaurar primeira marca pela data civil reproduz D+1. `test_pisos_adesao_f5.py:134` |
| Núcleo, dia ausente | 2 falhas | 4 testes OK | Restaurar derivação civil ou aceitar pares sem dia. Mutantes vermelhos. `test_e6_oraculo_julga_impar.py:151-187` | [nao verificado]
| Alimentação, cobertura incompleta | 1 falha | 1 OK | Remover guarda de `sem_dia_da_jornada`. Vermelho. `test_e6_oraculo_julga_impar.py:188` |
| DiaPago, mapa ausente | 4 subcasos vermelhos | 3 testes OK | Restaurar `_dia_de` pela entrada civil. Vermelho. `test_o116_lavratura_le_o_dia_do_motor.py:53-69` | [nao verificado]
| Testemunhas | 2 falhas | 2 OK | Restaurar o dia civil. Ambas vermelhas. `test_o116_lavratura_le_o_dia_do_motor.py:71-103` |
| Lavratura, ORM em memória | 4 subcasos vermelhos | 2 testes OK | Restaurar dia civil. 5 falhas, incluindo a atribuição das rubricas. `test_dia_pago_soma.py:297-345` | [nao verificado]

O caso integrado do cartório e a preservação da lavratura em banco real permanecem **[nao verificado]**.

### Verificações

- Catracas em memória — `Ran 54 tests`, `OK`.
- Pareamento reservado do oráculo — `Ran 7 tests`, `OK`.
- Sintaxe dos 11 Python alterados e `git diff --check` — aprovados.
- Ruff — `ruff: command not found`.
- Módulos solicitados — tentativa na base e na cura interrompida por `ModuleNotFoundError: No module named 'django.core'`. `manage.py:11`.

Comando dos módulos:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_pisos_adesao_f5 \
  ponto.tests.test_e6_oraculo_julga_impar \
  ponto.tests.test_o116_lavratura_le_o_dia_do_motor \
  ponto.tests.test_dia_pago_soma \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par --noinput
```

### Pendências para a junção

- Adequar os fixtures externos que ainda entregam pares ou períodos sem dia atribuído. `test_calculador_regras.py:171,187`, `test_o140_furo_lavrado.py:81,97,107,157,160,171,175`, `folha/tests/test_porta_do_export.py:502`.
- A apropriação dos órfãos permanece na raia cl1d. `fechamento.py:1076-1081`.
- DIFF de impacto das competências 10, 11 e 12, suíte inteira, revisão Code e opus final **[nao verificado]**. [nao verificado]

### Linha para o commit [nao verificado]

```text
LEI-AKITA: origem=cartorio._julgar_colab_corpo/nucleo.minutos_do_oraculo/dia_pago._dia_de, testemunha=dia_das_batidas/ResultadoMes.dia_da_jornada, RED=test_pisos_adesao_f5/test_e6_oraculo_julga_impar/test_o116_lavratura_le_o_dia_do_motor/test_dia_pago_soma, quem-mais-le=processar_cartorio/julgar_celula/diff_calculador/periodo_do_dia/fechamento/porta_export, juizes novos=0, padrao=Duplicated business logic / logic drift
```

Censo dos leitores em `processar_cartorio.py:69`, `cartorio.py:2498`, `diff_calculador.py:448-451`, `periodo.py:350`, `fechamento.py:1231,1466,1523` e `porta_export.py:109,351`. Padrão registrado em `docs/GLOSSARIO.md:28`.

**Estado: construção entregue, aguardando certificação e junção.**

## 21/12 08:27 · sessao e1c8846a1d0a · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: roteiro pronto | saída pelo stdout, como x_3, com quatro contagens para o RELATO | comp 12 preservada e comp 01 medida novamente em 05/01 | referência mensal C1 disponível, resposta literal das PA do DOSSIE_v3 [nao verificado] (app/docs/RELATO.md:4631-4633; bin/sonda_leitura.sh:235-240).

```python
import json
import logging
import sys

from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction
from types import SimpleNamespace

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.constants import isento_ponto
from escala.alimentacao import (
    celulas_do_periodo,
    folgas_do_periodo,
    vinculo_do_dia,
    vinculos_do_dia_carregado,
)
from escala.models import TipoEscala, EscalaColaborador
from escala.utils import minutos_previstos_do_dia
from ponto.calculador.regras import (
    intermitente_do_tipo,
    particionar_ft,
)
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import (
    ResultadoMes,
    _trabalhado_da_base_da_he,
)
from ponto.services.espelho import (
    autoridade_do_periodo,
    datas_anomalia_janela,
    somar_periodos,
    _realizado_do_dia_tela,
)
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import turnos_do_colab, dias_encerrados


EMPRESAS = (2, 3, 4)
COMP12 = (2026, 12)
COMP01 = (2027, 1)
SEG12 = date(2026, 12, 14)
DOM12 = date(2026, 12, 20)
VIRADA = date(2026, 12, 16)

MESES_CIVIS = (
    (date(2026, 12, 1), date(2026, 12, 31)),
    (date(2027, 1, 1), date(2027, 1, 31)),
)

TETO12 = Fraction(2 * 2640 + 5 * 2520, 7)
TETO01 = Fraction(2520)

FIXAS = frozenset({"5x2", "6x1", "semanal"})
CICLICAS = {"12x36": 2, "24x48": 3}
TETO_ANTERIOR = FIXAS | {"personalizado"}

ACAO_PENDENTE = (
    "Regularizar a pendencia e repetir a medida antes de concluir."
)
ACAO_A = (
    "Conferir o residual comprovado, encaminhar pela via vigente "
    "e ajustar o cadastro da comp 01."
)
ACAO_C1 = (
    "Ajustar pelo cadastro para 42 h e dois repousos."
)
ACAO_C2 = (
    "Conferir fase, carga e repousos mensais pelo cadastro "
    "e pelas PA do dossie v3."
)

FONTE_AB = (
    "app/ponto/services/espelho.py:54-119,250-290,1031-1230; "
    "app/ponto/turnos.py:2094-2128; "
    "app/ponto/motor_calculo_v2.py:281-365; "
    "app/docs/CORTES.md:929"
)
FONTE_C = (
    "app/escala/models.py:116-124,192-211,952-1004,"
    "1216-1244,1399-1546; "
    "app/escala/utils.py:2395-2485; "
    "app/escala/alimentacao.py:54-108,240-298"
)
FONTE_PA = (
    "app/docs/PROMPTS.md:3680,3751; "
    "app/docs/RELATO.md:4631-4633; "
    "resposta literal do DOSSIE_v3 [nao verificado]"
)

# Coortes raspadas de x_5 e x_6.
# A nova medida conserva os casos anteriores, inclusive os regularizados.
ANTERIOR_A = {
    (2, pk) for pk in (
        205, 252, 1036, 349, 587, 307, 266, 256, 221,
        1007, 215, 1050, 922, 203, 869, 575, 43, 994,
        1057, 985, 849, 833, 826, 990, 899,
    )
} | {
    (3, pk) for pk in (996, 82, 87, 1060)
}

ANTERIOR_B = {
    (2, pk) for pk in map(int, """
        43 200 203 204 205 206 207 212 214 215 217 218
        220 224 235 242 245 248 258 259 263 278 297 298
        301 307 309 317 327 349 354 362 368 369 371 379
        384 390 391 392 415 440 444 446 468 469 474 476
        489 504 529 532 534 564 574 575 583 587 592 598
        600 607 618 622 631 644 648 655 677 701 717 735
        741 784 787 788 789 819 822 825 826 833 836 849
        864 865 869 879 885 899 903 915 917 919 922 923
        924 926 933 944 961 962 964 968 985 987 988 990
        991 992 994 1000 1003 1005 1023 1026 1030 1036
        1044 1046 1047 1050 1051 1053 1055 1057 1058
        1077 1079 1081 1084 1085 1087 1090 1091 1098
        1104 1105 1107 1109 1111
    """.split())
} | {
    (3, pk) for pk in (
        66, 75, 82, 83, 87, 107, 114, 129, 131, 155,
        749, 829, 911, 996, 1001, 1024, 1060, 1074, 1113,
    )
} | {(4, 51), (4, 758)}

contagens = defaultdict(Counter)
contagem_c = Counter()
distintos = defaultdict(set)
pendencias = defaultdict(list)

semanas_a = []
semanas_b = []
dias_a = []
dias_b = []
tipos_c1 = []
tipos_c2 = []
fases_c2 = []
colabs_c2 = []


def dias_entre(ini, fim):
    return tuple(
        ini + timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def numero(valor):
    return round(float(valor), 6) if valor is not None else None


def minutos(valor):
    return Fraction(str(round(valor, 9)))


def mostrar(valor):
    if valor is None:
        return "[nao verificado]"
    if isinstance(valor, Fraction):
        return str(numero(valor))
    if isinstance(valor, bool):
        return "sim" if valor else "nao"
    if isinstance(valor, (tuple, list, set, frozenset)):
        return ", ".join(str(x) for x in sorted(valor))
    return str(valor).replace("|", r"\|").replace("\n", " ")


def tabela(cabecalho, linhas):
    return "\n".join([
        "| " + " | ".join(cabecalho) + " |",
        "| " + " | ".join("---" for _ in cabecalho) + " |",
        *(
            "| " + " | ".join(mostrar(v) for v in linha) + " |"
            for linha in linhas
        ),
    ])


def ref_pessoa(pessoa):
    return pessoa.empresa_id, pessoa.pk, None


def nao_mediu(lista, ref, motivo, dias=(), excecao=None):
    pendencias[lista].append(
        (*ref, motivo, tuple(sorted(dias)), excecao or "-", ACAO_PENDENTE)
    )


def tentar(lista, ref, alvo, funcao):
    # Savepoint por operacao, conforme x_3_roteiro_comp12.py.
    # Nunca emitir a mensagem da excecao.
    try:
        with transaction.atomic():
            return funcao()
    except Exception as exc:
        nao_mediu(
            lista, ref, alvo,
            excecao=type(exc).__name__,
        )
        return None


def ciclo(tipo):
    if tipo is None:
        return "indeterminado"
    if intermitente_do_tipo(tipo):
        return "intermitente"
    valor = tipo.tipo_ciclo
    if valor in FIXAS | set(CICLICAS) | {"personalizado"}:
        return valor
    return "indeterminado"


def familia(tipo):
    # app/escala/models.py:116-124,192-211,952-1004
    c = ciclo(tipo)

    if c in FIXAS:
        return "c1"

    if c in CICLICAS:
        return "c2"

    if c == "personalizado":
        grade = tipo.horarios_por_dia

        if (
            tipo.ciclo_dias == 7
            and isinstance(grade, dict)
            and grade
            and set(grade) <= set("0123456")
        ):
            return "c1"

        if tipo.ciclo_dias and tipo.ciclo_dias != 7:
            return "c2_indeterminado"

    return "indeterminado"


def carregar_grade(pessoa, dias, celulas, escalas, folgas):
    vinculos = {}
    trabalha = {}
    grade = {}

    for d in dias:
        v = vinculo_do_dia(pessoa.pk, d, escalas, celulas)
        vinculos[d] = v

        if v is None or intermitente_do_tipo(v.tipo_escala):
            trabalha[d] = None
            grade[d] = None
            continue

        trabalha[d] = v.eh_dia_trabalho(
            d, celulas=celulas, folgas=folgas,
        )

        if trabalha[d] is True:
            grade[d] = minutos_previstos_do_dia(
                pessoa, d,
                celulas=celulas,
                folgas=folgas,
                escalas=escalas,
            ) or None
        else:
            grade[d] = 0 if trabalha[d] is False else None

    return SimpleNamespace(
        celulas=celulas,
        escalas=escalas,
        folgas=folgas,
        vinculos=vinculos,
        trabalha=trabalha,
        grade=grade,
    )


def carregar(pessoa, ini, fim):
    # Lista INTEIRA dos vinculos.
    # app/escala/utils.py:2415-2420
    escalas = list(pessoa.escalas.select_related("tipo_escala"))
    celulas = celulas_do_periodo([pessoa.pk], ini, fim)
    folgas = folgas_do_periodo(
        [v.pk for v in escalas], ini, fim,
    )
    return carregar_grade(
        pessoa, dias_entre(ini, fim), celulas, escalas, folgas,
    )


def he_diaria(periodos):
    diarios = ResultadoMes(periodos=[
        p for p in periodos
        if not any(a.startswith("HE semanal:") for a in p.alertas)
    ])
    return minutos(
        60 * (diarios.horas_extra_50 + diarios.horas_extra_100)
    )


def medir_he(pessoa, aut, dias_teto, teto, comp):
    # Mesma base e particao de x_3.
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    normais = [
        p for p in resultado.periodos
        if dono[id(p)] in dias_teto
    ]
    folgas = [
        p for p in resultado.periodos_ft
        if dono[id(p)] in dias_teto
    ]

    dias_em_dobra = {
        dono[id(p)] for p in normais
        if p.minutos_extra_100_feriado > 0
    }

    normais = [
        p for p in normais
        if dono[id(p)] not in dias_em_dobra
    ]

    _, _, ft_comum = particionar_ft(
        pessoa,
        ResultadoMes(periodos_ft=folgas, dia_da_jornada=dono),
        aut.contexto_por_periodo_ft,
        {},
        competencia=comp,
    )

    def componentes(norm, ft):
        base = minutos(sum(
            _trabalhado_da_base_da_he(p) for p in norm
        ))
        base += minutos(
            60 * ResultadoMes(periodos=ft).horas_trabalhadas
        )
        return base, he_diaria(norm)

    base, diaria = componentes(normais, ft_comum)
    residual = max(Fraction(0), base - teto - diaria)

    por_dia = {
        d: componentes(
            [p for p in normais if dono[id(p)] == d],
            [p for p in ft_comum if dono[id(p)] == d],
        )
        for d in dias_teto
    }

    return base, diaria, residual, por_dia


def faixa_repousos(dias, trabalho, sem_trabalho):
    minimo = len(sem_trabalho)
    maximo = len(dias - trabalho)

    if maximo < 2:
        deficit = "sim"
    elif minimo >= 2:
        deficit = "nao"
    else:
        deficit = "indeterminado"

    return minimo, maximo, deficit


def estado(d, trabalho, repouso):
    if d in trabalho:
        return "trabalho"
    if d in repouso:
        return "repouso"
    return "indeterminado"


def medir_repousos(pessoa, aut, carga, semana, recorte, agora, historica):
    # Preserva o metodo de x_3 para a comp 12.
    # Comp 01 usa os dias encerrados pela autoridade.
    dias = set(semana)
    ini, fim = min(recorte), max(recorte)
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    turnos = turnos_do_colab(pessoa, ini, fim, ate=agora)
    encerramento = dias_encerrados(
        pessoa, ini, fim,
        agora=agora,
        celulas=carga.celulas,
        turnos=turnos,
        motivos=True,
    )

    observados = set(recorte) if historica else {
        d for d in recorte if encerramento[d] is None
    }

    periodos = [
        p for p in resultado.periodos + resultado.periodos_ft
        if dono[id(p)] in observados
    ]

    trabalho_real = {
        dono[id(p)] for p in periodos
        if p.minutos_trabalhados > 0 or p.minutos_fora_janela > 0
    }
    abertos = {
        dono[id(p)] for p in periodos if p.turno_aberto
    }

    anomalias = datas_anomalia_janela(
        resultado.anomalias, ini, fim,
    )
    cobertos = set().union(
        aut.efeitos["justificadas"],
        aut.efeitos["suprimidas"],
        aut.efeitos["dia_inteiro"],
    )

    motivos = defaultdict(set)
    cadastro = defaultdict(set)
    sem_trabalho = set()
    trabalho_celula = set()
    repouso_celula = set()
    reais = {}

    previstos = {
        d for d in observados
        if carga.trabalha[d] is True
        or (
            carga.trabalha[d] is None
            and d in aut.previstas
        )
    }

    for d in semana:
        if d not in observados:
            motivos[d].add(
                encerramento.get(d) or "fora_do_recorte_encerrado"
            )
            continue

        real = _realizado_do_dia_tela(
            pessoa, d, turnos, carga.escalas, carga.celulas,
        )
        reais[d] = real.minutos

        if real.minutos is not None and real.minutos > 0:
            trabalho_real.add(d)

        if d in abertos or real.aberto:
            motivos[d].add("turno_aberto")

        if d in anomalias:
            motivos[d].add("anomalia_do_motor")

        if encerramento[d] is not None and (
            d in previstos or not real.sem_turno
        ):
            motivos[d].add(encerramento[d])

        if carga.vinculos[d] is None:
            cadastro[d].add("vinculo_sem_resposta")
        elif carga.grade[d] is None:
            cadastro[d].add("grade_sem_resposta")

        if (
            d in previstos
            and d not in trabalho_real
            and d not in cobertos
            and not isento_ponto(pessoa)
        ):
            motivos[d].add("previsto_sem_trabalho_apuravel")

        if (
            d not in trabalho_real
            and not real.sem_turno
            and not real.aberto
        ):
            motivos[d].add("turno_sem_minutos_positivos")

        cel = carga.celulas.get((pessoa.pk, d))

        if cel is not None and cel.trabalha is True:
            trabalho_celula.add(d)
        elif cel is not None and cel.trabalha is False:
            repouso_celula.add(d)
        else:
            cadastro[d].add("celula_sem_resposta")

        if d in trabalho_real:
            continue

        if isento_ponto(pessoa):
            cadastro[d].add("isento_sem_prova_de_trabalho")
            continue

        if motivos[d]:
            continue

        if d in cobertos or (
            carga.trabalha[d] is False
            and carga.vinculos[d] is not None
        ):
            sem_trabalho.add(d)

    return SimpleNamespace(
        celula=faixa_repousos(dias, trabalho_celula, repouso_celula),
        batidas=faixa_repousos(dias, trabalho_real, sem_trabalho),
        trabalho_celula=trabalho_celula,
        repouso_celula=repouso_celula,
        trabalho_real=trabalho_real,
        sem_trabalho=sem_trabalho,
        observados=observados,
        motivos=motivos,
        cadastro=cadastro,
        reais=reais,
        incompleta=any(motivos.values()),
    )


def contar(comp, chave, pessoa):
    contagens[comp][chave] += 1
    distintos[(comp, chave)].add(pessoa.pk)


def acao_b(b):
    if b is None:
        return ACAO_PENDENTE

    celula, batidas = b.celula[2], b.batidas[2]

    if celula == "sim" and batidas == "sim":
        return (
            "Conciliar cadastro e trabalho efetivo; "
            "tratar repousos pelo regime correspondente."
        )

    if celula == "sim":
        return "Rever cadastro e conferir repousos efetivamente fruidos."

    if batidas == "sim":
        return "Conciliar trabalho efetivo e tratar repousos pelo regime."

    if b.incompleta or "indeterminado" in (celula, batidas):
        return ACAO_PENDENTE

    return "Conferir regularizacao na nova leitura."


def rotulo_comp(comp):
    ano, mes = comp
    return f"{ano}-{mes:02d}"


def registrar_dias(
    destino, pessoa, comp, semana, carga, aut, b, medida, acao,
):
    for d in semana:
        v = carga.vinculos.get(d) if carga else None
        observado = b is not None and d in b.observados
        motivos = set()
        trabalhado = None
        realizado = None
        diaria = None
        base_dia = None
        he_residual_dia = None
        repouso_celula = "indeterminado"
        repouso_batidas = "indeterminado"

        if b is not None:
            motivos.update(b.motivos.get(d, ()))
            motivos.update(b.cadastro.get(d, ()))

            repouso_celula = estado(
                d, b.trabalho_celula, b.repouso_celula,
            )
            repouso_batidas = estado(
                d, b.trabalho_real, b.sem_trabalho,
            )
        else:
            motivos.add("apuracao_sem_resposta")

        if observado and aut is not None:
            # A soma oficial recorta pelo dia_da_jornada.
            resultado = aut.resultado
            rubricas = somar_periodos(resultado, dentro=(d, d))
            trabalhado = minutos(60 * rubricas["total_trabalhadas"])

            diaria = he_diaria([
                p for p in resultado.periodos
                if resultado.dia_da_jornada[id(p)] == d
            ])
            realizado = b.reais.get(d)

            if trabalhado == 0 and (
                b.motivos.get(d)
                or repouso_batidas == "indeterminado"
            ):
                trabalhado = None

            if diaria == 0 and b.motivos.get(d):
                diaria = None

        if medida is not None and d in medida[3]:
            base_dia, he_residual_dia = medida[3][d]

            if b is None or b.motivos.get(d):
                if base_dia == 0:
                    base_dia = None
                if he_residual_dia == 0:
                    he_residual_dia = None

        destino.append((
            rotulo_comp(comp),
            semana[0],
            pessoa.empresa_id,
            pessoa.pk,
            d,
            v.pk if v else None,
            v.tipo_escala_id if v else None,
            ciclo(v.tipo_escala) if v else "indeterminado",
            carga.grade.get(d) if carga else None,
            trabalhado,
            realizado,
            diaria,
            base_dia,
            he_residual_dia,
            repouso_celula,
            repouso_batidas,
            "sim" if motivos else "nao",
            sorted(motivos),
            ACAO_PENDENTE if motivos else acao,
        ))


def sondar_semana(pessoa, comp, semana, recorte, carga, aut, agora):
    ref = ref_pessoa(pessoa)
    chave = (pessoa.empresa_id, pessoa.pk)
    historica = comp == COMP12
    teto = TETO12 if historica else TETO01

    contar(comp, "universo_colab_semana", pessoa)

    b = None

    if carga is not None and aut is not None:
        b = tentar(
            "b", ref, "repousos_sem_resposta",
            lambda: medir_repousos(
                pessoa, aut, carga, semana, recorte, agora, historica,
            ),
        )

    if b is None:
        contar(comp, "b_nao_mediu", pessoa)
        nao_mediu("b", ref, "insumo_sem_resposta", semana)
    else:
        for fonte in ("celula", "batidas"):
            deficit = getattr(b, fonte)[2]
            contar(comp, f"b_{fonte}_{deficit}", pessoa)

        if b.celula[2] == b.batidas[2] == "sim":
            contar(comp, "b_ambas_sim", pessoa)

        if b.incompleta:
            contar(comp, "b_incompleta", pessoa)

        if any(b.cadastro.values()):
            contar(comp, "b_cadastro_pendente", pessoa)

    selecionar_b = (
        b is None
        or b.celula[2] != "nao"
        or b.batidas[2] != "nao"
        or b.incompleta
        or any(b.cadastro.values())
        or (historica and chave in ANTERIOR_B)
    )

    if selecionar_b:
        acao = acao_b(b)
        semanas_b.append((
            rotulo_comp(comp), semana[0], pessoa.empresa_id, pessoa.pk,
            b.celula[:2] if b else None,
            b.celula[2] if b else None,
            b.batidas[:2] if b else None,
            b.batidas[2] if b else None,
            b.incompleta if b else None,
            historica and chave in ANTERIOR_B,
            acao,
        ))

    medida = None
    parcial = True
    situacao = "nao_mediu"

    if carga is not None and aut is not None:
        observados = (
            b.observados if b is not None
            else set(recorte) if historica else set()
        )

        ciclos = {
            d: ciclo(carga.vinculos[d].tipo_escala)
            for d in observados
            if carga.vinculos[d] is not None
        }

        if historica:
            dias_teto = {
                d for d, c in ciclos.items() if c in TETO_ANTERIOR
            }
        else:
            dias_teto = {
                d for d in observados
                if carga.vinculos[d] is not None
                and familia(carga.vinculos[d].tipo_escala) == "c1"
            }

        sem_regime = {
            d for d in observados
            if d not in ciclos or ciclos[d] == "indeterminado"
    

[truncado em 20000 de 51444 caracteres]

## 21/12 08:27 · sessao 509aa71af07c · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: vermelho | proximo: conciliar os totais da lista comp 11 e reconferir o aval para liberar e5 | onde: app/docs/BACKLOG.md:2146

**1. Compatibilidade do aval com a lei viva — verde** [nao verificado]

- A lista ao DP está expressamente autorizada pelo corte 1505. A entrada antecipada segue o alcance definido pelo V2-1915. `app/docs/CORTES.md:755,766`.
- Par aberto e repetido destinados ao admin respeitam a L-099. A exclusão de D+1 respeita o escopo do corte 1505. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:755`.
- Horas de relógio e reduzidas são compatíveis com o cálculo existente, observada a CCT aplicável. A rubrica consome as horas noturnas e o pagamento cabe ao Domínio. `app/ponto/motor_calculo_v2.py:1089`, `app/folha/export.py:461`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:44`.
- Preservar gravado, TXT e motor durante a montagem da lista respeita o escopo literal do aval e a L-113. `CLAUDE.md:31`, `app/docs/LEIS.md:160`, `app/docs/PROMPTS.md:3992`.

**2. Entrega registrada — vermelho**

Há uma divergência numérica comprovável nos próprios documentos.

| Contagem | Linhas |
|---|---:|
| Universo declarado no aval | 131 |
| Soma dos cinco grupos enumerados no aval | 128 |
| Contador exigido pelo item 2 | 129 |
| Entrega registrada (111 + 13 + 4) | 128 |

Fontes — `x_aval.txt:6,8`, `app/docs/BACKLOG.md:2146`.

Falta conciliar uma linha perante o contador exigido de 129. O escopo literal e o cumprimento da entrega são condições expressas. `CLAUDE.md:31,164`.

- Listas separadas e cabeçalho do admin confirmados. `x_lista_estrutura.md:2-9`.
- Colunas completas do DP, unicidade por colaborador/dia, ausência de reais/CPF/id no conteúdo, motivo das exclusões D+1, totais por empresa no RELATO e preservação efetiva do gravado/TXT/motor — [nao verificado].

**3. Compatibilidade com a cura e5 — verde** [nao verificado]

A proibição de tocar o motor restringe-se à fatia lista. O `! NOTURNO-NAO-APURADO-V2-2311-1700` autoriza expressamente a cura no motor, dentro do seu escopo. A ordem de 21/12 manda reconstruir sobre a main. `app/docs/PROMPTS.md:2838,3992,4157`.

**Única divergência comprovada:** o contador da entrega. A causa da diferença permanece [nao verificado]. Resolvida a conciliação, o aval da lista é compatível com o prosseguimento da e5. `app/docs/BACKLOG.md:2146`, `app/docs/PROMPTS.md:4157`.

## 21/12 08:27 · sessao b9efcb299d1f · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: aplicar os oito patches e rodar o controle | onde: app/escala/tests/test_dia_batida_c1.py:131

A cópia disponível contém os corpos anteriores à cura (`app/chamados/services/disputa_emissao.py:810`, `app/ponto/turnos.py:1864`). As coordenadas dos patches abaixo foram reconstruídas pelo lado `+` de x_1.

A identidade exata com os mutantes executados em memória por x_2, a aplicação sobre `fff4262de` e os respectivos RCs na pista ficam [nao verificado].

## 1. Mutantes

**Disputa pela data civil** — `app/chamados/services/disputa_emissao.py:792`, `app/chamados/services/disputa_emissao.py:810`.

```diff
# mut: Disputa pela data civil
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -792,0 +793 @@
+    from django.utils import timezone as _tz
@@ -810 +811,3 @@
-        if t.cross_meianoite and t.data_turno == dref:
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if de != ds and dref in (de, ds):
```

**Grade pela data civil** — `app/escala/utils.py:1981`.

```diff
# mut: Grade pela data civil
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1981 +1981 @@
-        _dia_sobra = _dias_das_marcas[identidade_batida(locs[_k][3])]
+        _dia_sobra = locs[_k][0].date()
```

**Sobra alinhada pela data civil** — `app/escala/utils.py:1974`.

```diff
# mut: Sobra alinhada pela data civil
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1974 +1974 @@
-        _dia_sobra = _dias_das_marcas[identidade_batida(_loc[3])]
+        _dia_sobra = _loc[0].date()
```

**Reconciliação pela data civil** — restaura a procura da saída em `data_turno + 1` quando `cross_meianoite`, conforme a base em `app/escala/utils.py:2124`, `app/escala/utils.py:2150` e `app/escala/utils.py:2160`.

```diff
# mut: Reconciliação pela data civil
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -2122,0 +2123,3 @@
+        _ix_s = _ixt
+        if getattr(_t, 'cross_meianoite', False):
+            _ix_s = _idx_por_data.get(_t.data_turno + datetime.timedelta(days=1))
@@ -2146,2 +2149 @@
-            _dia_orf = _dias_das_marcas.get(_id_t)
-            _ix_orf = _idx_por_data.get(_dia_orf)
+            _ix_orf = _ixt if _i_borda == 0 else _ix_s
@@ -2156,0 +2159 @@
+            _dia_orf = _t.data_turno + datetime.timedelta(days=_ixt - _ix_orf)
```

**Vigia pela data civil** — restaura a busca civil por instante e a janela necessária para essa busca, conforme a base em `app/ponto/services/vigia_pareador_celula.py:67`, `app/ponto/services/vigia_pareador_celula.py:85` e `app/ponto/services/vigia_pareador_celula.py:111`.

```diff
# mut: Vigia pela data civil
--- a/app/ponto/services/vigia_pareador_celula.py
+++ b/app/ponto/services/vigia_pareador_celula.py
@@ -46,0 +47 @@
+    import datetime
@@ -60,0 +62 @@
+    um = datetime.timedelta(days=1)
@@ -63 +65 @@
-    for cid, emp, data, ata in (CelulaDia.objects.filter(data__gte=ini_g, data__lte=fim_g,
+    for cid, emp, data, ata in (CelulaDia.objects.filter(data__gte=ini_g - um, data__lte=fim_g + um,
@@ -70,3 +72 @@
-        if not ini <= data <= fim:
-            continue
-        if orfas:
+        if orfas and ini <= data <= fim:
@@ -77,0 +78,7 @@
+    def _dia_civil(ts, d):
+        """A data civil do instante `ts`, entre as tres em volta de `d`, por comparacao de INSTANTE."""
+        for dd in (d - um, d, d + um):
+            if ts < timezone.make_aware(datetime.datetime.combine(dd + um, datetime.time.min)):
+                return dd
+        return d + um
+
@@ -90 +97 @@
-            orfas, lamps = dias[t.data_turno]
+            lamps = dias[t.data_turno][1]
@@ -99 +106,2 @@
-                if hh in orfas:
+                orfas_civil = dias.get(_dia_civil(b.timestamp, t.data_turno), (set(), []))[0]
+                if hh in orfas_civil:
```

**Supressão do mapa julgado** — `app/ponto/turnos.py:3133` no lado curado de x_1.

```diff
# mut: Supressão do mapa julgado
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3133 +3132,0 @@
-        marcas.update({identidade_batida(b): out[b.pk] for b in apresentadas if getattr(b, 'pk', None) in out})
```

**Supressão da publicação em lote** — `app/ponto/turnos.py:3393` no lado curado de x_1.

```diff
# mut: Supressão da publicação em lote
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3393,2 +3392,0 @@
-        if dias_por_pk is not None:
-            dias_por_pk.update(dias)
```

**Supressão da publicação avulsa** — `app/ponto/turnos.py:1880` no lado curado de x_1.

```diff
# mut: Supressão da publicação avulsa
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1880,2 +1879,0 @@
-    if dias_por_pk is not None:
-        dias_por_pk.update(dias)
```

## 2. RED

Os quatro arquivos de produção de x_1 que devem voltar à base são os seguintes.

```text
app/chamados/services/disputa_emissao.py
app/escala/utils.py
app/ponto/services/vigia_pareador_celula.py
app/ponto/turnos.py
```

Referências na base: `app/chamados/services/disputa_emissao.py:786`, `app/escala/utils.py:1409`, `app/ponto/services/vigia_pareador_celula.py:42`, `app/ponto/turnos.py:1864`.

Os cinco arquivos de teste ficam na cura, incluindo os registros atualizados das duas catracas. `app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/escala/tests/test_razao_sobra_fonte.py:85`, `app/ponto/tests/test_vigia_pareador_celula.py:17`, `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/tests/test_contract_no_batida_date.py:427` (coordenadas de x_1/x_2).

## 3. N e NM

Seleção de controle proposta, com vizinhos dos pontos alterados. A execução integral permanece [nao verificado].

```text
N="chamados.tests.test_cross_meianoite_nucleo escala.tests.test_razao_sobra_fonte ponto.tests.test_vigia_pareador_celula core.tests.test_medida_turno_do_par ponto.tests.test_contract_no_batida_date chamados.tests.test_guard_cross_meianoite chamados.tests.test_orfao_data_turno ponto.tests.test_intervalo_fio_escopo escala.tests.test_dia_batida_c1 escala.tests.test_grade_por_turno escala.tests.test_grade_por_turno_override_ponta escala.tests.test_ata_x_turno_entrada escala.tests.test_saida_valida_vira_orfa escala.tests.test_saida_valida_cross_meia_noite escala.tests.test_juiz_do_par_ata_casa_pelo_turno escala.tests.test_sobra_na_borda_nao_vira_intervalo escala.tests.test_montador_realizado_pela_autoridade escala.tests.test_regua_invariante ponto.tests.test_atela_pergunta_sem_par ponto.tests.test_pareador_cluster_marco ponto.tests.test_c19_pergunta_propria ponto.tests.test_dia_batida_leitores_c10 ponto.tests.test_dia_das_batidas_estavel_na_janela ponto.tests.test_e4_carga_paridade ponto.tests.test_turnos_borda_direita ponto.tests.test_turnos_do_colab_troca_escala ponto.tests.test_premarcacao_sem_marcos ponto.tests.test_razao_sobra_c11_sem_banco chamados.tests.test_e3_c8b_sem_banco"
NM="chamados.tests.test_cross_meianoite_nucleo escala.tests.test_razao_sobra_fonte ponto.tests.test_vigia_pareador_celula"
```

Vizinhança constatada:

- **Disputa:** `app/chamados/tests/test_guard_cross_meianoite.py:30`, `app/chamados/tests/test_orfao_data_turno.py:45`, `app/ponto/tests/test_intervalo_fio_escopo.py:60`.
- **Grade e reconciliação:** `app/escala/tests/test_dia_batida_c1.py:84`, `app/escala/tests/test_grade_por_turno.py:92`, `app/escala/tests/test_grade_por_turno_override_ponta.py:60`, `app/escala/tests/test_ata_x_turno_entrada.py:65`, `app/escala/tests/test_saida_valida_vira_orfa.py:74`, `app/escala/tests/test_saida_valida_cross_meia_noite.py:86`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:82`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:41`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:53`, `app/escala/tests/test_regua_invariante.py:37`, `app/ponto/tests/test_atela_pergunta_sem_par.py:273`, `app/ponto/tests/test_pareador_cluster_marco.py:49`.
- **Vigia:** `app/ponto/tests/test_c19_pergunta_propria.py:132`.
- **Turnos e mapa:** `app/ponto/tests/test_dia_batida_leitores_c10.py:210`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:52`, `app/ponto/tests/test_e4_carga_paridade.py:107`, `app/ponto/tests/test_turnos_borda_direita.py:37`, `app/ponto/tests/test_turnos_do_colab_troca_escala.py:53`, `app/ponto/tests/test_premarcacao_sem_marcos.py:410`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:169`, `app/chamados/tests/test_e3_c8b_sem_banco.py:577`.

### Correspondência de NM

| Mutante | Testemunha de x_1 | Falhas informadas em x_2 |
|---|---|---:|
| Disputa civil | `app/chamados/tests/test_cross_meianoite_nucleo.py:58` | 2 |
| Grade civil | `app/escala/tests/test_razao_sobra_fonte.py:85` | 10 |
| Sobra alinhada civil | `app/escala/tests/test_razao_sobra_fonte.py:85` | 2 |
| Reconciliação civil | `app/escala/tests/test_razao_sobra_fonte.py:85` | 2 |
| Vigia civil | `app/ponto/tests/test_vigia_pareador_celula.py:17` | 1 |
| Supressão do mapa | `app/escala/tests/test_razao_sobra_fonte.py:85` | 10 |
| Supressão em lote | `app/escala/tests/test_razao_sobra_fonte.py:85` | 5 |
| Supressão avulsa | `app/escala/tests/test_razao_sobra_fonte.py:85` | 5 |

NM reúne os três módulos das testemunhas informadas por x_2. Sua minimalidade empírica e a reprodução dessas contagens pelos patches entregues ficam [nao verificado].

## Achado para o controle

- A montagem parcial da grade em `app/escala/tests/test_dia_batida_c1.py:131` inicializa `orfas_por_data` e `_sobras_por_linha`. A cura passa a ler `_sobras_alinhadas` em `app/escala/utils.py:1967`. Há incompatibilidade estática entre o fixture e a cura. O resultado em execução fica [nao verificado].
- `app/chamados/tests/test_guard_cross_meianoite.py:37` espera a absolvição de um chamado datado de D+1. A cura exige `t.data_turno == dref` em `app/chamados/services/disputa_emissao.py:810`. O resultado desse vizinho na pista fica [nao verificado].

**Exigência final:** a PRIMEIRA linha do `r.md` é `RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha`. [nao verificado]

_6106 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
