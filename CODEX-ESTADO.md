# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 19:36** · publicado em **18/12/2026 19:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 19:36 · sessao 69dd5e82d736 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: impedir que uma resposta antiga do Raio-X sobrescreva a gaveta da Folha | onde: app/templates/core/_drawer_generico.html:12-39

## 1. Conferência do laudo s13

| Item anterior | Resultado s14 | Evidência |
|---|---|---|
| Bloqueio 1 — Raio-X antigo em Exportar | **Fechou** | A troca limpa as duas caixas e cancela o Raio-X pendente. `app/templates/folha/exportar.html:23-27,56` |
| Fila 1 — Navegação e recortes parciais | Aberta | `app/templates/ponto/fechamento.html:37-60` `app/folha/views.py:99-105` |
| Fila 2 — Visibilidade e sanitização | Aberta | `app/folha/views.py:134-145,348-361,622-626` |
| Fila 3 — Custo da prévia automática | Aberta | `app/folha/fora_da_folha.py:150-178` |
| Fila 4 — Fixture sem produtor vivo | Aberta | `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:968-972` |
| Fila 5 — Limites do selo | Aberta, com melhora | Os testes novos usam fragmentos reais, mas o POST efetivo continua interceptado nos testes anteriores. `app/folha/tests/test_fechamento_para_folha.py:127-134,361-379,419-426` |
| Fila 6 — Competência civil e relógio | Aberta | `app/folha/views.py:93-105` `app/folha/fora_da_folha.py:141-144` |
| Fila 7 — Comentário falso | Aberta | `app/templates/folha/retrato_folha.html:26` `app/templates/base.html:153` |

## 2. PRONTO — Navegação

| Caminho | Resultado |
|---|---|
| Fechamento → atalho Exportar | Preserva o trio vigente no seletor. `app/templates/ponto/fechamento.html:88` `app/templates/base.html:345-356` |
| Fechamento → menu Folha | Preserva o mesmo trio. `app/templates/ponto/fechamento.html:3-4` `app/templates/base.html:259,345-356` |
| Retrato → menu Folha | Preserva o recorte inicial e aquele escolhido após troca HTMX. `app/templates/folha/retrato_folha.html:28-50` |
| Fechamento → Voltar à Folha | Recupera o recorte empacotado na ida. `app/templates/folha/index.html:18-24,44-57` `app/core/respostas.py:97-120` |
| Fechamento → Voltar a Exportar | Recupera os filtros empacotados, condicionado à existência da seta de origem. `app/folha/views.py:405-414,738-745` |

Os quatro bloqueios de s12b permanecem fechados. O clique específico do aval, para empresa visível em 11/2026, está atendido pelo código. `app/folha/views.py:95-105` `app/folha/tests/test_fechamento_para_folha.py:136-165,207-310`

O teste desse clique com a empresa J.A em produção permanece [nao verificado]. [nao verificado]

**FILA 1 — Recortes e modalidades de navegação.** Permanecem os seguintes contraexemplos.

- Todas as empresas em 11/2026 abre Folha em 12/2026, sem empresa, conforme o fallback e o teste existente. `app/folha/views.py:99-105` `app/folha/tests/test_fechamento_para_folha.py:292-294`
- Filtrar no Fechamento perde o envelope de volta. As setas de competência herdam o envelope original. `app/templates/ponto/fechamento.html:37-60`
- Abrir em outra aba pelo menu de contexto pode usar o endereço anterior à troca, pois a atualização ocorre durante o clique. `app/templates/base.html:345-356`
- Abrir Fechamento inicialmente em Todas as empresas e selecionar E deixa o atalho Raio-X ausente até Filtrar. Sua existência depende da empresa recebida pelo servidor. `app/templates/ponto/fechamento.html:53-60,89`

## 3. SEMÂNTICA — Do GET ao TXT

| Etapa | Autoridade |
|---|---|
| Chegada | `_seletores_folha` resolve empresa, mês e ano. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem o trio resolvido. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX transmite o trio para `dias_que_seguram`. `app/folha/views.py:348-361` |
| POST | A prévia gera campos ocultos com seu recorte. Folha também possui formulário próprio com os seletores vigentes. `app/folha/views.py:465-475` `app/templates/folha/index.html:87-137` |
| TXT | O POST é sanitizado e utilizado na classificação, montagem e registro da exportação. `app/folha/views.py:134-158,204-210,257-303` |

Competência significa o mês de encerramento da janela. Com corte 21, 11/2026 corresponde a 21/10–20/11. Na chegada sem recorte permanece o mês civil como valor padrão. `app/ponto/janelas.py:22-45,66-76` `app/folha/views.py:93-105`

O contraexemplo do formulário antigo da prévia, capaz de submeter a empresa anterior, continua corrigido. Os testes conferem os campos efetivamente submetidos após respostas fora de ordem. `app/templates/folha/exportar.html:23-27` `app/templates/folha/index.html:86-99` `app/folha/tests/test_fechamento_para_folha.py:324-379`

Geração de TXT incorreto em produção [nao verificado].

## 4. VISIBILIDADE

| Entrada na Folha ou Exportar | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia e competência civil |
| Empresa textual ou ID excessivo | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano fora de 2000–2100 | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-122,480-493` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-87`

**FILA 2 — Portas diretas com validações diferentes.**

- A prévia aceita empresa excluída do dropdown. Um mês 13 passa pela conversão inteira e pode falhar na construção da janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O Raio-X sanitiza mês e ano, mas entrega o ID bruto ao ORM antes dessa validação. `empresa=lixo` pode provocar erro de conversão. `app/folha/views.py:622-626`
- O POST e o Retrato consultam o gerente geral de empresas. `app/folha/views.py:134-145` `app/folha/views_retrato.py:149-166`

A visibilidade do dropdown é definida por atividade e CNPJ de diagnóstico. A autorização RBAC julga ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

A configuração SaaS utiliza isolamento por schema. Vazamento efetivo entre clientes e eventual restrição adicional por empresa [nao verificado]. `app/config/settings/saas.py:34-95`

## 5. CHEGADA SEM RECORTE

Entrar pelo menu de outra tela conserva o comportamento da main descrito em x_1. A empresa permanece vazia, mês e ano são civis, e a prévia automática exige empresa selecionada. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:30`

**FILA 3 — Custo da prévia automática.** Abrir com empresa válida passa a classificar a competência e detalhar os dias dos colaboradores retidos. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

A prévia consulta a porta de exportação. O disparo de medição e o registro da exportação pertencem ao caminho POST. `app/folha/porta_export.py:1367-1459` `app/folha/views.py:127-158,298-303`

Tempo e carga para J.A em produção [nao verificado].

## 6. CASCAS

- `base.html` e `base_app.html` são cascas distintas, escolhidas por `base_tpl` nas telas que utilizam essa variável. As telas desta fatia estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/ponto/fechamento.html:1` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1`
- As demais telas administrativas recebem os blocos vazios. O ouvinte retorna quando inexiste formulário vinculado. `app/templates/base.html:259,345-348`
- A troca parcial HTMX do Retrato preserva o formulário consultado pelo ouvinte. O teste confere sucessivas trocas de empresa e competência. `app/templates/folha/retrato_folha.html:36-55` `app/folha/tests/test_fechamento_para_folha.py:245-294`
- Voltar pelo navegador pode recuperar o recorte original da URL, pois há recarga no `pageshow` e a URL tem precedência sobre a preferência. Permanece na fila 1. `app/static/pwa.js:431` `app/folha/views_retrato.py:155-159`

Smoke integral no WebView, restauração real pelo navegador e inserção de página inteira via HTMX [nao verificado].

## 7. RAIO-X

### Bloqueio anterior — Fechou

Em Exportar, a s14 resolve os casos identificados na s13.

| Caso | Resultado |
|---|---|
| Troca de empresa, mês ou ano | Limpa prévia e Raio-X. `app/templates/folha/exportar.html:23-27` |
| Resposta antiga pendente | Cancela a requisição antiga. `app/templates/folha/exportar.html:26` |
| Raio-X durante a prévia | Cada caixa possui sincronização independente. `app/templates/folha/exportar.html:24,56` |
| Dois cliques consecutivos | `hx-sync="…:replace"` substitui a requisição anterior, conforme o HTMX local. `app/templates/folha/exportar.html:56` `app/core/tests/vendor/htmx-1.9.10.min.js:1` |
| Atalho após trocar E por F | Consulta o seletor no clique. `app/templates/ponto/fechamento.html:89` `app/templates/base.html:345-356` |
| Atalho após trocar para Todas | A empresa vazia recebe a mensagem de seleção. `app/folha/views.py:622-626` |

A execução independente de dois cliques consecutivos no navegador permanece [nao verificado].

### BLOQUEIA 1 — Resposta atrasada na gaveta do Raio-X da Folha

Contraexemplo pelo caminho normal da interface:

1. Em Folha, selecionar E, 11/2026, e abrir Raio-X. A gaveta inicia um `fetch`. `app/templates/folha/index.html:30-38` `app/templates/core/_drawer_generico.html:12-20`
2. Antes da resposta, fechar a gaveta. O fechamento oculta a gaveta, sem cancelar a requisição. `app/templates/core/_drawer_generico.html:74-79`
3. Selecionar F, 10/2026, e abrir novamente. A segunda chamada atualiza o título e utiliza o mesmo elemento de conteúdo. `app/templates/core/_drawer_generico.html:12-20`
4. Se a resposta de F chegar primeiro e a de E chegar depois, E sobrescreve o conteúdo de F. Ambas escrevem incondicionalmente em `corpo.innerHTML`. `app/templates/core/_drawer_generico.html:26-37`

O resultado é uma gaveta intitulada 10/2026 com o fragmento e os dados de E em 11/2026. O produtor dos dados é a rota efetiva `raiox_export`, que consulta a empresa e competência recebidas. `app/folha/views.py:622-636,674-678`

O caminho já existia na main. Permanece o descumprimento do contrato de acompanhar o recorte sob respostas atrasadas. O selo da Folha intercepta `fetch` para verificar a URL e não entrega duas respostas concorrentes à gaveta. `app/folha/tests/test_fechamento_para_folha.py:381-412`

Incidente observado em produção [nao verificado].

### Cabeçalho escapado — Fechou

A razão social passa por `escape` na produção do fragmento. Exportar, o atalho do Fechamento e a gaveta da Folha recebem esse mesmo fragmento. `app/folha/views.py:674-678,747` `app/templates/folha/exportar.html:56` `app/templates/ponto/fechamento.html:89` `app/templates/folha/index.html:34-38`

O teste verifica `Empresa E &amp; &lt;Filial&gt;` e a ausência do nome bruto. `app/folha/tests/test_fechamento_para_folha.py:523-528`

## 8. SELO

O anexo x_3 informa controle com **48 testes verdes**, RED com seis falhas e **cinco mutantes mortos**. `x_3_red_mutantes.txt:1-7` [nao verificado]

Há mordida pela regra nos testes de recorte, esvaziamento, cancelamento, independência das requisições e parâmetros enviados. `app/folha/tests/test_fechamento_para_folha.py:442-458,475-521`

**FILA 4 — Órfãos com fixture impossível.** A seta condicionada a `nao_aprovado` continua sendo exercitada por um mock. O juiz vivo declara que aprovação é consequência da geração e as condições de entrada já não produzem esse motivo. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972` `app/folha/views.py:405-414,738-745`

**FILA 5 — Limites do selo.** As empresas criadas são representáveis pelo modelo e os testes novos utilizam respostas reais das views. `app/colaboradores/models.py:40-44` `app/folha/tests/test_fechamento_para_folha.py:20-26,419-426,462-470`

Persistem a elegibilidade fabricada, o POST interceptado e a preferência testada com chave artificial. `app/folha/tests/test_fechamento_para_folha.py:127-134,137,167-170,361-379` `app/folha/views_retrato.py:59,155-159`

## 9. CLASSES HISTÓRICAS

**FILA 6 — Competência civil e relógio fora da borda.** Em 25/12/2026, com corte 21, o GET contendo somente empresa seleciona 12/2026, enquanto `janela_atual` responde 01/2027. A divergência permanece registrada no cadastro de juízes. `app/folha/views.py:93-105` `app/ponto/janelas.py:36-45,72-75` `app/core/juizes.py:757,837`

A classificação também conserva leitura independente do relógio, conforme o resíduo declarado pelo serviço. `app/folha/fora_da_folha.py:141-144` `app/folha/export.py:1432-1439`

**FILA 7 — Comentário falso.** O Retrato afirma estar fora do menu, embora seja o destino do botão Fechamento. `app/templates/folha/retrato_folha.html:26` `app/folha/views_retrato.py:255` `app/templates/base.html:153`

| Classe | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6. |
| Derivação paralela | Fila 1. |
| Relógio lido fora da borda | Fila 6. |
| Selo sem mordida | Filas 4 e 5. |
| Campo com dois significados | Bloqueia 1 e fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Fila 7. |

**Veredito:** o item específico do aval está atendido e o bloqueio de Exportar foi fechado. Resta a concorrência na gaveta da Folha, cujo conteúdo ainda pode ser sobrescrito pelo Raio-X do recorte anterior. `app/folha/views.py:95-105` `app/templates/folha/exportar.html:23-27,56` `app/templates/core/_drawer_generico.html:12-39`

Identidade Git do hash, execução independente dos testes e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 19:12 · sessao 3fae24b31737 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o DIFF das fatias 2 e 3 na sombra e resolver o credito da fatia 4 | onde: app/ponto/motor_calculo_v2.py:2836-2857

- **Fatia 2.** Troca financeira nos ramos contínuos, alimentada pelo juiz de batida, leitor cadastral e geometria reais. (`app/ponto/motor_calculo_v2.py:3068-3093,3530-3550`; `app/ponto/juiz_batida.py:136,225`)
- **Fatia 3.** Troca no desconto intraperíodo e na agregação do déficit entre períodos do Partido. (`app/ponto/motor_calculo_v2.py:3198-3208,3253-3297`; `app/docs/LEIS.md:154`)
- **Fatia 4.** O juiz atual ainda carece da resposta financeira necessária à migração. A main já admite o crédito pela geometria real e transporta trabalhado e base HE. O efeito financeiro independente depende das decisões numeradas abaixo. O script entrega o censo desse caminho. (`app/ponto/juiz_batida.py:431-441`; `app/ponto/motor_calculo_v2.py:2796-2857`)

O script mede as rubricas através do fechamento real, da projeção do escritor de DiaPago e dos eventos do exportador. As classes sem julgamento suficiente ficam identificadas no resultado. A equivalência exata da classificação com o instrumento original de x₂ e a execução dos REDs na sombra permanecem [nao verificado].

**Perguntas de lei**

1. Fatia 4. Quando a pausa do par creditado produz déficit indenizável em jornada ainda aberta, como distribuir esse déficit considerando períodos já indenizados? E qual resposta financeira prevalece quando a pausa reconhecida está dentro de um par anteriormente pago? (`app/ponto/motor_calculo_v2.py:2813-2825,2847-2857`; `app/docs/LEIS.md:80,154,158`)
2. Fatia 2. Quando a pausa é exclusivamente por duração e existe cauda depois da base HE, quanto da dedução escalar pertence à base? (`app/ponto/motor_calculo_v2.py:1950-1975,3065-3083`)
3. Fatia 3. Quando o último gozo reconhecido está dentro de um período fundido, qual é o destinatário do déficit pela L-131? (`app/ponto/motor_calculo_v2.py:3198-3208`; `app/docs/LEIS.md:154`)

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import inspect
import logging
import textwrap

from collections import Counter, defaultdict
from contextlib import ExitStack
from decimal import Decimal
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import DecisaoPergunta, PerguntaDisputa
from escala.alimentacao import celulas_do_ato
from escala.models import (
    CelulaDia,
    EscalaColaborador,
    TipoEscala,
    piso_intervalo_art71,
)
from folha.models import ExportacaoDominio
from folha.export import eventos_do_fechamento_da_competencia
from ponto.models import Batida, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    empresas_exportadas_no_escopo,
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
    universo_da_competencia,
)
from ponto.janelas import janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.turnos import (
    _borda_posicional,
    _pares_marcados,
    intervalos_do_turno,
    PISO_INTERVALO_SEGUNDOS,
)

import ponto.motor_calculo_v2 as m


# ================================================================
# ENVELOPE X_3
# app/ponto/services/fechamento.py:648-676,1389
# app/ponto/services/dia_pago.py:393-396
# ================================================================

db = connection.settings_dict

if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
FATIAS = (2, 3)
EPS = Decimal('0.0000001')

MB = m.MotorBase

REAL_MES = MB.calcular_mes
REAL_12 = m.Motor12x36.calcular_periodo
REAL_COM = m.MotorComercial.calcular_periodo
REAL_PART_P = m.MotorTurnoPartido.calcular_periodo
REAL_PART_M = m.MotorTurnoPartido.calcular_mes
REAL_P = m._periodos_pelo_marco
REAL_F = recalcular_fechamento_mes
REAL_LAVRA = dia_pago.lavrar

MODELOS = (
    Batida,
    CelulaDia,
    EscalaColaborador,
    TipoEscala,
    DiaPago,
    FechamentoMensal,
    PeriodoFechado,
    ExportacaoDominio,
    PerguntaDisputa,
    DecisaoPergunta,
)

CAMPOS_DIA = tuple(dia_pago.CAMPOS_DIA)
CAMPOS_GRADE = set(dia_pago.CAMPOS_GRADE)
CAMPOS_MENSAL = tuple(dia_pago.CAMPOS) + ('horas_extras',)


class FimSonda(Exception):
    pass


class FimProjecao(BaseException):
    pass


class ErroSonda(BaseException):
    pass


class EstadoIncomparavel(Exception):
    pass


class Pendente(Exception):
    """Classe para a qual faltam dados ou julgamento aplicavel."""
    pass


def conferir(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    i = numero - inicio

    if not (0 <= i < len(linhas) and trecho in linhas[i]):
        raise RuntimeError(
            'sitio divergente %s:%d' % (funcao.__name__, numero)
        )


conferir(REAL_12, 3068, 'if _liq > 360:')
conferir(REAL_12, 3093, 'periodo.minutos_trabalhados')
conferir(REAL_COM, 3530, 'if _liq > 240:')
conferir(REAL_COM, 3550, 'periodo.minutos_trabalhados')
conferir(REAL_PART_P, 3205, 'periodo.minutos_trabalhados')
conferir(REAL_PART_M, 3268, 'import intervalos_do_turno')
conferir(REAL_PART_M, 3286, '_min2 = self._intra_minima')
conferir(REAL_PART_M, 3298, '# Zona 5:')
conferir(REAL_MES, 2839, '_pc.minutos_trabalhados')
conferir(REAL_MES, 2847, '_abs[0].minutos_trabalhados')
conferir(REAL_P, 664, 'periodos_do_dia')
conferir(REAL_F, 1389, 'leitura[colab.pk]')
conferir(REAL_LAVRA, 393, 'with transaction.atomic()')

for nome in (
    'somente_leitura', 'calcular_devido', 'propagar_falha',
    'lavrar_dias_pagos', 'retornar_objeto', 'agora',
):
    if nome not in inspect.signature(REAL_F).parameters:
        raise RuntimeError('assinatura divergente: ' + nome)


def contagens():
    return {model._meta.label: model.objects.count() for model in MODELOS}


def negar_lavra(*args, **kwargs):
    raise ErroSonda('tentativa de lavra')


def datas(ini, fim):
    return tuple(
        ini + dt.timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def dec(valor):
    return Decimal(str(valor))


def minutos(a, z):
    return (z - a).total_seconds() / 60


def em_minutos(campo, valor):
    if valor is None:
        return None

    fator = (
        60 if campo.startswith('horas_')
        or campo == 'saldo_banco_horas' else 1
    )
    return dec(valor) * fator


def ler_campos(obj, campos):
    return {
        campo: em_minutos(campo, getattr(obj, campo))
        for campo in campos
    }


def delta(a, b):
    out = {}

    for campo in a.keys() | b.keys():
        x, y = a.get(campo), b.get(campo)

        if x is None or y is None:
            if x != y:
                raise EstadoIncomparavel()
            continue

        if abs(y - x) > EPS:
            out[campo] = y - x

    return out


def publicado(valores): [nao verificado]
    return {
        k: round(float(v), 4)
        for k, v in sorted(valores.items())
    }


# ================================================================
# ESTADO DA INSTRUMENTACAO
# Cada passada recebe objetos e estado novos.
# app/ponto/services/fechamento.py:1035-1045
# ================================================================

ATUAL = None


def novo_estado(modo):
    return {
        'modo': modo,
        'classes': defaultdict(set),
        'pendencias': defaultdict(set),
        'aplicados': defaultdict(set), [nao verificado]
        'credito4': defaultdict(set),
        'erro': False,
    }


def marcar(fatia, dia, *classes):
    if dia is not None:
        ATUAL['classes'][fatia, dia].update(classes)


def pendencia(fatia, dia, classe):
    marcar(fatia, dia, classe)
    ATUAL['pendencias'][fatia, dia].add(classe)


def ativa(fatia):
    return ATUAL['modo'] == fatia


def contexto(motor, entrada, dia_jornada=None):
    """
    app/ponto/services/fechamento.py:266-276,413-418
    app/ponto/motor_calculo_v2.py:2663-2743,2838
    """
    geo, origem = motor._dia_do_turno_do_par(entrada)
    pagamento = dia_jornada or geo

    frame = sys._getframe(1)
    dono = None
    laco = None
    credito = False

    while frame is not None:
        if frame.f_code is REAL_MES.__code__:
            laco = frame.f_locals

            if frame.f_lineno == 2838:
                credito = True
                pagamento = laco['_d_a']

        if frame.f_code is apurar_por_fatia.__code__:
            dono = frame.f_locals.get('carregar_dono')
            break

        frame = frame.f_back

    return geo, origem, pagamento, dono, laco, credito


# ================================================================
# EXCLUSOES COMUNS
# x_4 A.1/A.2
# L-084: app/docs/LEIS.md:118
# L-099: app/docs/LEIS.md:124
# app/ponto/motor_calculo_v2.py:1719-1790,2186-2201
# ================================================================

def classificar_l084(motor, entrada, saida):
    entrada, saida = m.localizar(entrada), m.localizar(saida)
    dia, origem = motor._dia_do_turno_do_par(entrada)

    if getattr(motor, '_folga_do_par', {}).get(entrada):
        return 'FOLGA_SEM_MARCO'

    md = getattr(motor, '_marcos_do_dia_fn', None)

    if not callable(md):
        return 'L084_SEM_MARCOS'

    def julgar(a, z, d, referencia):
        if a is None or z is None:
            return None

        hi, hf = (md(d) or (None, None))[:2]

        if hi is None or hf is None:
            return None

        ms = marco_de_saida(z, hi, hf, a, referencia)

        if ms is None:
            return None

        return motor._cadastro_nao_descreve(
            -minutos_ate_o_marco(a, hi, referencia),
            minutos(z, ms),
        )

    resposta_par = julgar(entrada, saida, dia, origem)

    if resposta_par is True:
        return 'L084'

    turnos = sorted(
        (
            t for t in (
                getattr(motor, '_turnos_juiz_calc', None) or ()
            )
            if origem is not None
            and t.data_turno == origem
            and t.entrada is not None
        ),
        key=lambda t: t.entrada.timestamp,
    )

    resposta_dia = None

    if turnos:
        pos = _borda_posicional(turnos)
        ultimo = turnos[-1]

        a = m.localizar(turnos[0].entrada.timestamp)
        z = (
            m.localizar(pos[1].timestamp) if pos is not None
            else m.localizar(ultimo.saida.timestamp)
            if ultimo.saida is not None else None
        )

        resposta_dia = julgar(a, z, origem, origem)

    if resposta_dia is True:
        return 'L084'

    if resposta_par is False or resposta_dia is False:
        return 'L084_NEGATIVA'

    return 'L084_SEM_MARCOS'


def elegibilidade(fatia, motor, entrada, saida, ctx, bruto):
    geo, origem, dia, dono, laco, credito = ctx

    if credito:
        marcar(fatia, dia, 'CREDITO_FATIA_4')
        return False

    ec = getattr(motor, '_ec', None)

    if ec is None:
        marcar(
            fatia, dia,
            'SEM_VINCULO_MAIS_240' if bruto > 240 else 'SEM_VINCULO',
        )
        return False

    if callable(dono):
        vinculo = dono(geo)

        if vinculo is None:
            marcar(fatia, dia, 'SEM_VINCULO')
            return False

        if vinculo.pk != ec.pk:
            pendencia(fatia, dia, 'VINCULO_DA_GEOMETRIA_DIVERGENTE')
            return False

    classe = classificar_l084(motor, entrada, saida)

    if classe == 'L084':
        marcar(fatia, dia, 'L084_COM_PAUSA')
        return False

    if classe != 'L084_NEGATIVA':
        pendencia(fatia, dia, classe)
        return False

    return True


# ================================================================
# CADASTRO E MINIMO
# app/ponto/juiz_batida.py:136-188
# app/escala/models.py:6-21,594-625,713-720,1313-1355
# app/docs/LEIS.md:80
# app/docs/PROMPTS.md:3744-3759
# x_4 A.3, D
# ================================================================

def cadastro_do_dia(motor, geo):
    ec = motor._ec
    te = ec.tipo_escala
    cels = getattr(motor, 'celulas_alimentadas', None)

    if cels is None:
        raise Pendente('CELULAS_SEM_ALIMENTACAO')

    cel = cels.get((ec.colaborador_id, geo))
    pausas = tuple(ec.pausas_do_dia(geo, celulas=cels) or ())
    hi, hf = ec.marcos_do_dia(geo, celulas=cels)[:2]

    if not hi or not hf:
        raise Pendente('CADASTRO_SEM_BORDAS')

    if cel is None:
        livre = te._intervalo_livre()
    else:
        dna = cel.dna or {}

        if dna.get('intervalo_livre') not in (True, False):
            raise Pendente('DNA_SEM_MODO_DE_INTERVALO')

        livre = dna['intervalo_livre']

    if livre and pausas:
        raise Pendente('MODO_DURACAO_COM_MARCOS_FIXOS')

    nominal, fonte = intervalo_cadastrado(
        te,
        dia=geo,
        cadastro=True,
        pausas=None if livre else pausas,
    )

    bruto_cad = te._jornada_bruta_cadastro(hi, hf)

    if nominal <= 0:
        raise Pendente('SEM_PAUSA_POSITIVA_DECLARADA')

    janelas = []

    if not livre:
        marcos = {
            p['chave']: m.localizar(
                dt.datetime.fromisoformat(p['instante'])
            )
            for p in montar_lampadas(geo, hi, hf, pausas=pausas)
        }

        inicio = marcos['hi']
        fim = inicio + dt.timedelta(minutes=bruto_cad)

        if len(pausas) > len(CelulaDia.PARES_PAUSA_DNA):
            raise Pendente('PAUSAS_SEM_CHAVE_CANONICA')

        for chave, pausa in zip(CelulaDia.PARES_PAUSA_DNA, pausas):
            a, z = (marcos[k] for k in chave)

            if not inicio <= a < z <= fim:
                raise Pendente('PAUSA_FORA_DO_CADASTRO')

            n, _ = intervalo_cadastrado(
                te, dia=geo, cadastro=True, pausas=(pausa,),
            )

            janelas.append((chave, n, a, z))

        if janelas and any(
            anterior[3] > posterior[2]
            for anterior, posterior in zip(janelas, janelas[1:])
        ):
            raise Pendente('PAUSAS_CADASTRADAS_SOBREPOSTAS')

    return {
        'ec': ec,
        'te': te,
        'cel': cel,
        'livre': livre,
        'nominal': nominal,
        'fonte': fonte,
        'bruto_cad': bruto_cad,
        'janelas': janelas,
    }


def devido_do_cadastro(motor, cad):
    nominal = cad['nominal']
    te = cad['te']
    bruto = cad['bruto_cad']
    piso = piso_intervalo_art71(bruto)

    perfil = getattr(motor, '_intra_do_perfil', None)

    if perfil is not None and perfil != nominal:
        raise Pendente('PERFIL_DIVERGE_DO_NOMINAL')

    if nominal >= piso:
        return nominal

    violacao = te._validar_intervalo_piso_legal(bruto, nominal)

    # Cadastro abaixo de 30, piso de 60 e violacao reconhecida
    # pela propria validacao da origem.
    # app/docs/PROMPTS.md:3744-3759
    if piso == 60 and nominal < 30 and violacao == 60:
        return 60

    # L-031 admite devido de 30 por ajuste. O dado fornecido
    # nao prova a existencia desse ajuste para cada vinculo.
    # app/docs/LEIS.md:80
    raise Pendente('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO')


# ================================================================
# EVIDENCIA REAL DA PAUSA
# app/ponto/juiz_batida.py:109-122,225-441
# app/ponto/motor_calculo_v2.py:683-769
# app/ponto/turnos.py:485-550,781
# app/chamados/models.py:5149-5163
# app/docs/CORTES.md:460
# ================================================================

def ao_minuto(instante):
    return m.localizar(instante).replace(second=0, microsecond=0)


def instante_real(instante, raw):
    encontrados = [
        x for x in raw
        if ao_minuto(x) == ao_minuto(instante)
    ]

    if len(encontrados) != 1:
        raise Pendente('LUZ_SEM_BATIDA_UNIVOCA')

    return encontrados[0]


def turnos_do_dia(motor, geo):
    return [
        t for t in (getattr(motor, '_turnos_juiz_calc', None) or ())
        if t.data_turno == geo and t.entrada is not None
    ]


def validar_par_unico(motor, entrada, saida, geo, laco):
    if laco is None:
        raise Pendente('SEM_CONTEXTO_DO_PAR')

    pares = [
        (m.localizar(a), m.localizar(z))
        for a, z in laco.get('periodos', ())
        if motor._dia_do_turno_do_par(a)[0] == geo
    ]

    if pares != [(m.localizar(entrada), m.localizar(saida))]:
        raise Pendente('SEM_DESTINATARIO_UNICO_DA_PAUSA')


def raw_do_par(entrada, saida, laco):
    entrada, saida = m.localizar(entrada), m.localizar(saida)

    raw = sorted(
        m.localizar(b.timestamp)
        for b in laco['batidas_limpas']
        if getattr(b, 'timestamp', None) is not None
        and getattr(b, 'retratada_em', None) is None
        and entrada <= m.localizar(b.timestamp) <= saida
    )

    if not raw or raw[0] != entrada or raw[-1] != saida:
        raise Pendente('BORDAS_SEM_TESTEMUNHA_CRUA')

    if len(set(raw)) != len(raw):
        raise Pendente('BATIDAS_CRUAS_AMBIGUAS')

    return raw


def resposta_validada_sem_par(cad, geo, motivo):
    cid = cad['ec'].colaborador_id

    if cid is None:
        return False

    perguntas = PerguntaDisputa.objects.filter(
        colaborador_id=cid,
        data_evento=geo,
        motivo=motivo,
        conversa=False,
    )

    # A RECUSA desfaz a validacao na leitura vigente do ato.
    # app/chamados/models.py:5003-5006,5149-5163
    return any(
        DecisaoPergunta.composta(q).validada_em is not None
        for q in perguntas
    )


def evidencia_fixa_pela_ata(cad, geo, entrada, saida, raw):
    cel = cad['cel']

    r = periodos_do_dia(
        cel,
        cad['te'],
        vinculos_por_id={cad['ec'].pk: cad['ec']},
    )

    if r['desalinhado'] or r['em_aberto'] or r['orfas']:
        raise Pendente('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')

    if (
        instante_real(r['entrada'], raw) != m.localizar(entrada)
        or instante_real(r['saida'], raw) != m.localizar(saida)
    ):
        raise Pendente('ATA_E_PAR_DIVERGENTES')

    papeis = {p['chave']: p for p in r['papeis']}

    testemunhas = [
        instante_real(p['instante_luz'], raw)
        for p in papeis.values()
        if p['acesa'] is True and p['instante_luz'] is not None
    ]

    if sorted(testemunhas) != raw:
        raise Pendente('BATIDAS_NAO_EXPLICADAS_PELA_ATA')

    evidencias = []

    for chaves, nominal, a, z in cad['janelas']:
        pi, pf = (papeis.get(k) for k in chaves)

        if pi is None or pf is None:
            raise Pendente('PAUSA_SEM_LAMPADAS')

        li, lf = pi['acesa'], pf['acesa']

        if li not in (True, False) or lf not in (True, False):
            raise Pendente('LAMPADA_SEM_ESTADO_LAVRADO')

        if not li and not lf:
            evidencias.append(('B1', nominal, ((a, z),)))
            continue

        if li != lf:
            motivo = 'intervalo_volta' if li else 'intervalo_saida'

            if resposta_validada_sem_par(cad, geo, motivo):
                # Duas pausas ainda compartilham a identidade
                # nominal da pergunta.
                # chamados/services/declaracao_texto.py:49-58
                raise Pendente(
                    'VALIDADA_SEM_PAR_APURAVEL' if len(cad['janelas']) == 1
                    else 'VALIDADA_SEM_IDENTIDADE_DA_PAUSA'
                )

            evidencias.append(('UMA_PONTA', nominal, ()))
            continue

        ri = instante_real(pi['instante_luz'], raw)
        rf = instante_real(pf['instante_luz'], raw)

        if rf < ri:
            raise Pendente('PONTAS_DA_PAUSA_INVERTIDAS')

        # O piso e o da autoridade de turno.
        # app/ponto/turnos.py:482,527-530
        if (rf - ri).total_seconds() < PISO_INTERVALO_SEGUNDOS:
            evidencias.append(('ABAIXO_PISO', nominal, ()))
        else:
            evidencias.a

[truncado em 20000 de 66076 caracteres]

## 18/12 19:11 · sessao 0df06c3c46cd · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a ultrapassagem na fila e obter a fonte do servidor | onde: x_3_aval.txt:1

leitores:

- **Rota:** `bin/suite.sh:496-549,594-606` consulta disponibilidade, estima espera e escolhe a pista. `bin/suite.sh:665-809` pede, espera e recolhe o resultado.
- **Certificação:** `bin/pista_certifica.sh:48-119` julga as provas do job recebido.
- **Disjuntor:** `bin/disjuntor.py:4035-4040,4234-4239,4260-4300` interpreta comandos de consulta e espera.
- **Impacto:** `bin/suite_impacto_estado.py:26-60` lê recibos. `bin/suite_impacto_mapa.py:449-527` executa a suíte instrumentada da pista3.
- **Painéis:** `x_1_vercodex.py:83-105,248` consulta as pistas. `x_2_vernoc.py:37,44-49,100-101` consome o vercodex.
- **Selos:** `bin/tests/test_suite_rota_pista.sh:58-145`, `bin/tests/test_suite_pouso_na_pista.sh:128-142`, `bin/tests/test_suite_pista_c16.sh:89-163`, `bin/tests/test_acorda.sh:386-401` simulam o servidor.

escritores:

- Servidor das pistas. Deve ser a autoridade sobre admissão, reserva de peso, fila e encerramento dos jobs. Implementação atual [nao verificado]. `x_3_aval.txt:1`, `CLAUDE.md:11-15,26-28`.
- `bin/suite.sh:636,678` publica a referência Git do job e registra o aceite.
- `bin/suite_impacto_mapa.py:504` publica o mapa após execução válida. Escritor operacional de `logs/suites.log` [nao verificado].
- RELATO recebe a medição de duas horas antes e duas depois, conforme `x_3_aval.txt:1`.

DECISOES:

### 1. JA FAZ?

- **Não foi encontrado freio pela soma dos pesos no código da cópia.** Existe teto individual de `--parallel 8`, com valores aceitos de 1 a 8. O servidor efetivo está ausente. `bin/suite.sh:191-204`.
- A rota considera vaga imediata quando `rodando + fila < 2`. O peso do job solicitado, dos jobs em execução e a quantidade de núcleos sequer entram nessa comparação. `bin/suite.sh:499-516`.
- Quando cheia, calcula `D` como a maior duração válida dos últimos cinco jobs terminados. A estimativa é:

  `espera = (soma do restante estimado dos jobs em voo + quantidade na fila × D) / 2`

  O limite é 1.800 segundos ou `--espera`, quando menor. Prioriza vaga na pista3, depois na pista2, ou a menor estimativa admissível. `bin/suite.sh:518-547,553,589-606`.

- Sob admissão por peso, um job de peso 8 em execução pode impedir outro de peso 8 mesmo com uma única suíte rodando. Dois jobs leves podem deixar capacidade para outros, apesar da rota declarar a pista cheia. A divisão fixa por dois também perde o fundamento. `bin/suite.sh:514-546`, `x_3_aval.txt:1`.
- A disponibilidade deve vir do servidor, considerando o peso efetivamente solicitado. A rota precisa consumir essa informação antes de escolher o host. A admissão definitiva precisa ocorrer atomicamente no servidor. `CLAUDE.md:11-15,26-28`.
- Atenção à omissão de `--parallel`. O cliente usa 4 localmente, mas só envia a opção remota quando explicitamente fornecida. O default remoto [nao verificado]. `bin/suite.sh:191,665-668`.

### 2. CONTRATO DO SERVIDOR

O contrato abaixo é o observado pelos consumidores e pelos selos da cópia. A implementação instalada [nao verificado].

| Verbo | Formato e rc exigidos | Consequência da quebra |
|---|---|---|
| `ping` | rc 0. Linha `pista ok <campos> AAAA-MM-DD HH:MM:SS`, com data válida no final. O selo exemplifica `pista ok srv-glpi nucleos=16 2026-11-26 12:00:00`. | Host eliminado da rota. `bin/suite.sh:431-434,501-504`, `bin/tests/test_suite_rota_pista.sh:59`. |
| `estado` | rc 0. Linhas `<id> fim rc=N`, `<id> rodando desde AAAA-MM-DD HH:MM:SS`, `<id> na fila`, ou linhas brancas. ID com dez dígitos, `_` e oito hexadecimais minúsculos. | Qualquer linha não reconhecida torna a pista inelegível. A ordem dos terminados determina as cinco amostras da estimativa. `bin/suite.sh:505-524`. |
| `pede` | `pede <sha-40> [--parallel N] --only <labels...>`. Aceite pela última linha **que casa** exatamente com `<10 dígitos>_<8 primeiros hex do SHA>`. Mesmo rc 255 com ID válido significa aceite. | Sem ID, considera recusa e tenta a outra pista elegível. Com ID, coleta o job aceito. `bin/suite.sh:429,637-678`. |
| `espera` | `espera <id>`, bloqueante, rc da suíte. Recibo conforme detalhamento abaixo. | Recibo ausente, contraditório, incompleto ou rc divergente produz infra 71. `x_4_contrato_pista2.txt:1`, `bin/suite.sh:685-754`. |
| `log` | `log <id> 1000000`, rc 0, log bruto integral do mesmo job e host. | Falha após três tentativas produz infra. Log incompatível impede certificação. `bin/suite.sh:756-797`. |
| `cancela` | Contrato escrito para `cancela <id>` de volta superada da mesma obra. ID inexistente retorna 2, `espera` do cancelado retorna 130. O contrato prevê retirada do ID de `estado`, encerramento do container e limpeza do banco de teste. | Nenhum consumidor dos seis arquivos solicitados depende da resposta textual de `cancela`. Formato textual atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45752`. |

**Recibo de espera.** Forma dos selos e do contrato do cliente:

```text
id=<id> sha=<sha-40> rc=<N> inicio=AAAA-MM-DD HH:MM:SS fim=AAAA-MM-DD HH:MM:SS
imagem=<imagem> pg=<texto> nucleos=<N> oom=<N>
```

- A linha `imagem=` marca publicação do corpo. `Ran ...` e `OK`/`FAILED (...)`, quando presentes no recibo, devem coincidir com o log. Para a estimativa histórica, `inicio` e `fim` precisam ser únicos, válidos e ordenados. `bin/suite.sh:435-461,523-537,725-753,779-785`, `bin/tests/test_suite_rota_pista.sh:75-126`.
- São feitas até três esperas, com intervalo de três segundos. Rc 71 interrompe a coleta. No pouso, uma releitura com rc 255 vazio ou recibo idêntico pode preservar o recibo rc 0 já recolhido. `bin/suite.sh:688-739`.
- O certificador exige exatamente um token de cada chave `id=`, `sha=`, `rc=` e `oom=` no bloco bruto. O cabeçalho deve começar literalmente com `id=<id> sha=<sha> `, com `rc=0` nele. Exige `oom=0`. No recorte também é obrigatório um `oom=0` nas linhas `imagem=`. `bin/pista_certifica.sh:58-79`, `bin/suite.sh:751-753`.

**Log e certificação.**

- Recorte verde exige `Ran N tests in ...`, com N positivo, e `OK` ou `OK (...)`. Vermelho real com `FAILED (`, `Ran` positivo e SHA correto retorna 1. Rc remoto 3 ou 75 vira 1 fora do pouso. `bin/suite.sh:779-809`.
- Pouso preserva as três provas: `AMBIENTE imagem_camadas=<camadas da VM>`, `AMBIENTE sha=<sha pedido>` e run inteiro. Exige também `AMBIENTE job=<id>`, `AMBIENTE argv=<labels da régua e opções permitidas>`, `Found N test(s).` e `Ran N tests in ...`, com `Found − QUARENTENA-PODADO = Ran`. Campos de prova únicos. `bin/pista_certifica.sh:41-111`.
- Opções com valor permitidas no argv são `--settings`, `--parallel`, `-v`, `--verbosity`. As opções sem valor vêm de `_FLAG_SO` e `--noinput`. Rc do certificador 0 certifica, 1 recusa, 2 indica uso ou ambiente. `bin/pista_certifica.sh:26-31,80-119`.
- Vermelho real do pouso não repete em outra pista. Infra de coleta, de identidade ou certificação segue as condições específicas da rota. Pouso sem pista sai 71. `.claude/skills/suite-e-pistas/SKILL.md:18,46`.

**Demais consumidores.**

- `disjuntor.py` não interpreta stdout nem rc remoto. Reconhece literalmente `ssh pista espera` e `ssh pista estado`. Nega espera isolada sem `> arquivo` e a terceira sondagem do mesmo alvo em 600 segundos. A expressão atual nomeia `pista`, deixando `pista3` fora desse reconhecimento específico. `bin/disjuntor.py:4002-4003,4035-4040,4234-4239,4260-4300`, `bin/tests/test_agente_no_modelo.sh:266,279-281,303-304`.
- `suite_impacto_estado.py` exige cinco campos TSV por linha de `logs/suites.log`: `epoch_fim`, `pista3|pista|vm`, `job`, `inteira|recorte`, `0|1`. Deduplica por executor/job. Recibo inválido ou divergente retorna `nao sei`. Também exige `janelas.tsv` com dois timestamps e janelas completas de 24 h. `bin/suite_impacto_estado.py:14-60`, `bin/tests/test_suite_impacto.py:1172-1200`.
- `suite_impacto_mapa.py` exige `HASNER_SHA`, app materializado, `--motivo "pre-opus <OBRA>"`, labels da régua e `--parallel` de 1 a 8, default 4. Só publica mapa com descoberta, cobertura, veredito verde e identidade de fonte válidos. Seu peso também precisa entrar na admissão se executar na pista. Invocação pelo servidor [nao verificado]. `bin/suite_impacto_mapa.py:449-527`.

### 3. PAINÉIS

- **x_1:** consulta `pista` e depois `pista3`, em série, com `ConnectTimeout=8` e prazo de 25 s por comando. `x_1_vercodex.py:83-85`.
- `sh()` devolve apenas stdout, ignora o rc e transforma exceção em string vazia. A ausência de linhas não incrementa `pi_n`. O falso zero aparece expressamente no `pi_n.get('2', 0)` e `pi_n.get('3', 0)` da linha **248**. O denominador `/2` também é fixo. `x_1_vercodex.py:8-12,81-105,248`.
- **Menor cura:** usar duas consultas concorrentes, com resultado individual contendo rc, stdout e condição de timeout. Resposta válida vazia pode representar zero jobs. Falha ou timeout deve render `sem resposta`. Retirar o denominador fixo de vagas e indicar total incompleto quando uma pista falhar. `x_1_vercodex.py:8-12,81-85,248`, `x_3_aval.txt:1`.
- **x_2:** já executa os cinco quadros concorrentemente, com `ThreadPoolExecutor(5)`. Cada um possui timeout de 50 s. Ao exceder o prazo, devolve `ERRO ao rodar ...`. `x_2_vernoc.py:37,44-50,100-101`.

**Os prazos não cabem garantidamente.** Hoje, só as duas consultas podem consumir 50 s. Mesmo paralelas, 25 s de pistas mais os 30 s de `rc_sem_colher.py` chegam a 55 s, sem contar Git, processos locais e filesystem. Mantidos os 25 s individuais, o prazo externo do vercodex precisa superar 55 s mais uma margem medida para o restante. Se os 50 s forem mantidos, será necessário limitar o orçamento total do x_1. `x_1_vercodex.py:8-12,46-49,83-85,237,261`, `x_2_vernoc.py:47`.

### 4. FONTE E VERSÃO

- **Caminho proposto:** `bin/pista.sh`. O nome `pista.sh` já consta no registro do instrumento. O encaixe em `bin/` é decisão técnica. `app/docs/BACKLOG.md:2662-2663`, `.claude/skills/paradas-e-avais/SKILL.md:40-42`.
- **Versão proposta no `ping`:**

  ```text
  pista ok srv-pista3 nucleos=10 versao=<sha256> AAAA-MM-DD HH:MM:SS
  ```

  O campo entra antes da data final, preservando a gramática atual. Acrescentar campos ao `estado` quebraria seu parser estrito. `bin/suite.sh:501-512`.

- A VM compara o `versao=` de cada pista com o resultado de `git show <revisao-implantada>:bin/pista.sh | sha256sum`. O servidor deve informar o digest do código efetivamente executado. Reutiliza `ping`, Git, `sha256sum` e os selos da rota. `bin/suite.sh:501-504`, `bin/recursos.sh:172-174`.
- Conferir **ambas** as instalações separadamente, pois a rota pode encerrar a busca na primeira vaga. Ausência ou divergência do campo impede afirmar que a pista roda a versão do repositório. Caminho de instalação, configuração SSH e versão efetiva [nao verificado]. `bin/suite.sh:594-605`, `x_3_aval.txt:1`.
- A conferência pertence à instalação e à rota. O certificador continua com suas três provas previstas. `.claude/skills/suite-e-pistas/SKILL.md:46`.

### 5. CASOS DE ADMISSÃO, ANTES DO CÓDIGO

Casos segundo `x_3_aval.txt:1` e `CLAUDE.md:39-45`, para pista com dez núcleos.

| Caso | Resposta esperada |
|---|---|
| 8 sozinho | Entra. `0 + 8 = 8 ≤ 10`. |
| 8 em voo + 8 | Aguarda. `16 > 10`. |
| 8 em voo + 2 | Cabe. `10 = 10`, observada a ordem de fila. |
| Job maior que a capacidade | Jamais será admissível. Proposta técnica de recusa imediata sem ID, permitindo à rota tentar outra pista (`bin/suite.sh:637-650`). |
| Pesado na frente, leves atrás | **Lacuna de lei.** Capacidade definida, política de ultrapassagem indefinida. `x_3_aval.txt:1`, `x_4_contrato_pista2.txt:1`. |
| Job morto sem recibo | Comprovado o fim dos executores, liberar o peso e registrar falha terminal pelo escritor canônico. Recibo ausente ou contraditório é infra 71 no cliente. Mecanismo remoto [nao verificado]. `CLAUDE.md:26-28`, `bin/suite.sh:741-748`. |

- A propriedade a provar adversarialmente é `soma dos pesos reservados <= núcleos`, inclusive diante de pedidos simultâneos, cancelamento e morte. `x_3_aval.txt:1`, `CLAUDE.md:22-28`.
- **Pergunta de lei única:** qual ultrapassagem é permitida? A FIFO estrita admite zero ultrapassagens, podendo deixar núcleos ociosos até o pesado caber. A alternativa é admitir leve que caiba, com limite explícito de ultrapassagens e reserva posterior para o pesado. Exemplo contestável de limite: uma ultrapassagem por pesado. O aval estabelece capacidade e o contrato anterior estabelece fila própria, ambos sem definir essa prioridade. `x_3_aval.txt:1`, `x_4_contrato_pista2.txt:1`, `CLAUDE.md:199-203,218-221`.

### 6. ENTRADA-DE-OBRA

As três perguntas são obrigatórias em `CLAUDE.md:233-238`.

- **JA FAZ?** A rota atual decide por quantidade fixa de jobs. A contenção observada demonstra o defeito de capacidade. `bin/suite.sh:514-546`, `x_3_aval.txt:1`.
- **QUANTO AFETA?** Duas suítes de peso 8 em dez núcleos, carga 30, fila de CPU de 29 a 32, 0% ocioso, estado de 32 s na pista3 e 13 s na pista2, falso zero e timeout do NOC. Colaboradores, dias e valores financeiros afetados [nao verificado]. O corte caracteriza bug no caminho de toda obra. `x_3_aval.txt:1`, `CLAUDE.md:24-25,163-165`.
- **CABE NA ORIGEM?** Sim, na admissão do servidor e na representação da resposta pelos painéis. Aviso isolado não resolveria a saturação. `CLAUDE.md:11-15`, `x_3_aval.txt:1`.

**Arquivos previstos e classificação.**

| Arquivo | JUIZ-FECHADA |
|---|---|
| `bin/pista.sh` (proposto), `bin/suite.sh` | Fora da lista atual. |
| `x_1_vercodex.py`, `x_2_vernoc.py` | Caminhos reais de instalação [nao verificado]. |
| `bin/tests/test_suite_rota_pista.sh` | Selo fechado, nomeia `pista_certifica.sh`. `bin/tests/test_suite_rota_pista.sh:15,44,92`. |
| `bin/tests/test_suite_pista_c16.sh`, `bin/tests/test_suite_pouso_na_pista.sh`, `bin/tests/test_acorda.sh` | Selos consumidores da rota a conferir conforme o diff. |
| `bin/pista_certifica.sh`, `bin/disjuntor.py` | Fechados. Preservar contratos evita sua alteração. |
| `app/docs/RELATO.md` | Registro da medida exigida. `x_3_aval.txt:1`. |

A classificação definitiva dos selos considera o conteúdo da base e da cópia, conforme `bin/codex_pergunta.sh:293-303`. Uma alteração em selo fechado segue a cláusula pétrea vigente e depende do pouso da fatia wrapper/disjuntor para construção pelo Codex. `CLAUDE.md:293-305`.

**Sobreposição no BACKLOG.**

- PETREA-CODEX-1212-0945: fatia wrapper, disjuntor e selo aberta. `app/docs/BACKLOG.md:2966`.
- SELOS-LENTOS-CENSO-300: puxada, toca disjuntor e selos pétreos. `app/docs/BACKLOG.md:1528`.
- ESMERIL-DA-FABRICA: registro do job nos lançadores atuais e migração de leitor. Conferir sobreposição antes de alterar a coleta. `app/docs/BACKLOG.md:2965`, `app/docs/PROMPTS.md:3999`.
- ROTA-D-POR-TAMANHO: mesma estimativa de `bin/suite.sh`, aberta, com destino ao runner. `app/docs/BACKLOG.md:2444`.
- TRAVA-MENOS-FILA-COM-SELO: registro antigo aberto, toca `bin/suite.sh` e o selo de motivo. Execução atual [nao verificado]. `app/docs/BACKLOG.md:3322`.
- ROTA-PISTA-PRIMEIRO já pousou em `e4dc3c948`. SUITE-POR-IMPACTO consta pousada em `08928f59b`. `app/docs/PROMPTS.md:3480`, `app/docs/BACKLOG.md:1193`.

**Fechamento da obra:** medir por pista, duas horas antes e duas depois, suítes/hora, duração média, tempo de `estado` e carga. O anexo dá uma fotografia anterior. Séries completas e resultados posteriores [nao verificado]. `x_3_aval.txt:1`.

perguntas de lei: 1

## 18/12 19:10 · sessao 456863e62358 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

Cura da fixture entregue em [test_envio_justificativa_unico.py](ponto/tests/test_envio_justificativa_unico.py:111).

- Confirmada a causa comum de E6, E7 e R9.
- Cadastro de escala centralizado.
- 60 asserções preservadas, verificadas por AST.

A cadeia e o censo estão em [r.md](r.md:1).

O mutante reconstruído passou em `git apply --check`. O patch original da c3 e o resultado dos testes Django permanecem [nao verificado]. [nao verificado]

## 18/12 19:09 · sessao 753db3936228 · - · - · origem=Ronald (tmux)

- **Fonte** — proposta `bin/pista.sh`, nome já registrado em `app/docs/BACKLOG.md:2663`. O caminho é decisão técnica de encaixe, conforme `.claude/skills/paradas-e-avais/SKILL.md:40-42`.
- **Versão** — acrescentar `versao=<sha256-do-servidor>` ao `ping`, imediatamente antes da data/hora. `bin/suite.sh:501-504` tolera campos intermediários e exige a data/hora no final. `estado` rejeita linhas extras (`bin/suite.sh:506-512`).
- **Conferência** — comparar o campo dos dois `ping` com `git show <revisão-implantada>:bin/pista.sh | sha256sum`. Reusar a consulta existente. A rota pode parar na primeira pista disponível (`bin/suite.sh:594-605`), portanto sua execução isolada não comprova as duas instalações. O certificador mantém suas três provas previstas em `.claude/skills/suite-e-pistas/SKILL.md:46`. Instalação remota atual [nao verificado].

**Casos antes do código**, derivados do aval `x_3_aval.txt:1` e de `CLAUDE.md:39-45`:

- 8 sozinho em 10 → admite.
- 8 em voo + 8 → aguarda.
- 8 em voo + 2 → elegível, respeitada a ordem.
- Peso maior que capacidade → recusar sem ID, pois jamais cabe. A rota existente tenta outra pista após pedido sem ID (`bin/suite.sh:637-650`).
- Pesado à frente e leves atrás → lacuna da lei. O aval estabelece capacidade e o contrato anterior estabelece fila própria (`app/docs/BACKLOG.md:2662`). Nenhum fixa ultrapassagem ou duração. Opção A, FIFO estrita, zero ultrapassagem. Opção B, permitir ultrapassagem limitada, reservando capacidade ao pesado depois do limite acordado. O limite exige decisão.
- Job morto sem recibo → liberar o peso mediante comprovação da extinção dos executores, registrar falha terminal pelo escritor canônico (`CLAUDE.md:26-28`). Recibo ausente ou contraditório resulta em infra 71 no cliente (`bin/suite.sh:741-743`). Mecanismo de detecção e recuperação do servidor [nao verificado].

`perguntas de lei: 1` — política de ultrapassagem e prazo máximo antes de reservar capacidade ao pesado. A recuperação de morte é decisão técnica, preservado o contrato de falha.

A mudança segue o contrato de instrumento (`app/docs/PISTA.md:174-180`) e exige primeiro efeito medido no RELATO (`.claude/skills/raias-e-pouso/SKILL.md:67-72`), inclusive a medição de duas horas antes e depois do aval.

## 18/12 19:08 · sessao f7e71914b5e1 · - · - · origem=Ronald (tmux)

- `ping`: rc 0, linha `pista ok <campos> AAAA-MM-DD HH:MM:SS`. Data obrigatoriamente no final, parseável. `nucleos=` pode aparecer no miolo, assim como `versao=<hash>`. Qualquer quebra elimina o host da rota. `bin/suite.sh:501-504`, `bin/tests/test_suite_rota_pista.sh:59`.
- `estado`: rc 0 e linhas exclusivamente `<id> fim rc=N`, `<id> rodando desde AAAA-MM-DD HH:MM:SS`, `<id> na fila`, ou linhas brancas. ID com dez dígitos, `_`, oito hexadecimais minúsculos. Campo adicional invalida a consulta. Ordem dos terminados importa para a estimativa. `bin/suite.sh:505-524`.
- `pede`: `pede <sha> [--parallel N] --only <labels...>`. Aceite é linha exata `<10 dígitos>_<primeiros 8 hex do sha>`, mesmo se rc 255. Sem ID, há recusa e tentativa da outra pista elegível. `bin/suite.sh:637-680`.
- `espera`: rc da suíte, recibo com cabeçalho `id=<job> sha=<40> rc=N inicio=AAAA-MM-DD HH:MM:SS fim=AAAA-MM-DD HH:MM:SS`, corpo `imagem=... pg=... nucleos=N oom=N`. `Ran` e veredito opcionais, mas precisam coincidir com o log quando presentes. Contradições, recibo incompleto, rc divergente e OOM causam recusa. O tratamento especial de rc 255 preserva recibo de pouso rc 0 já recolhido, quando a releitura é vazia ou idêntica. `bin/suite.sh:685-755`, `bin/pista_certifica.sh:17-24,58-79`.
- `log <id> 1000000`: rc 0 e stdout bruto do mesmo job/host. Verde do recorte exige `Ran N` positivo e `OK`. Vermelho real exige `FAILED (` e `Ran N` positivo e SHA correto. Pouso verde exige ainda as três provas do certificador, identidade do job, camadas da imagem, SHA, argv inteiro, contagem Found−podados=Ran, rc0 e oom0. `bin/suite.sh:756-809`, `bin/pista_certifica.sh:41-117`.
- `cancela <id>`: contrato escrito de volta superada da mesma obra, ID deixa de aparecer em `estado`, `espera` retorna rc130, ID inexistente rc2, cancelamento em voo mata container e limpa banco de teste. `app/docs/RELATO-ARQUIVO.md:45752`. Rc0 de cancelamento registrado em `app/docs/RELATO.md:5482`. Texto exato da resposta do servidor [nao verificado].
- Disjuntor analiza comandos, sem consumir respostas do servidor. `ssh pista espera` sem redirecionamento é negado, terceira consulta de `ssh pista estado` ao mesmo alvo em 600 s é negada. Reconhecimento literal de `pista` deixa `pista3` escapar. `bin/disjuntor.py:4002-4003,4035-4040,4234-4239,4260-4300`; `bin/tests/test_agente_no_modelo.sh:266,279-281,303-304`.
- Impacto estado lê `logs/suites.log`, com cinco campos TSV por linha, `fim`, `executor`, `job`, `escopo`, `rc`. Executor `pista3|pista|vm`, escopo `inteira|recorte`, rc `0|1`. Recibo divergente ou inválido gera `nao sei`. `bin/suite_impacto_estado.py:26-59`, `bin/tests/test_suite_impacto.py:1172-1200`.
- Impacto mapa roda no app materializado, exige `HASNER_SHA`, motivo `pre-opus <OBRA>`, `--parallel` 1–8, padrão 4. Publica somente execução verde íntegra com cobertura e descoberta completas. Integração concreta com servidor ausente [nao verificado]. `bin/suite_impacto_mapa.py:449-527`.
- Obra concorrente SUITE-POR-IMPACTO pretende escrever `logs/suites.log` por `bin/suite.sh`, com nove campos. Alterações relatadas em `bin/suite.sh`, `bin/recursos.sh`, `bin/suite_impacto_estado.py` e `bin/tests/test_suite_impacto.py`. `app/docs/PROMPTS.md:3515`, `app/docs/RELATO.md:6801-6803,7346`. O leitor desta cópia ainda exige cinco campos, conforme `bin/suite_impacto_estado.py:46-52`.

## 18/12 19:08 · sessao 1457da3b29e2 · - · - · origem=Ronald (tmux)

- **Entrada de obra.** `CLAUDE.md:233-238` exige as três respostas. JA FAZ? O cliente ainda opera por quantidade de jobs, conforme item 1. QUANTO AFETA? Duas suites de 8 em dez núcleos, carga 30, CPU sem ociosidade, consultas de 32 s e 13 s, NOC com falso zero e timeout (`x_3_aval.txt:1`). Colaboradores, dias e impacto financeiro [nao verificado]. CABE NA ORIGEM? Sim, no servidor de admissão, conforme `CLAUDE.md:11-16,26-30`. O corte caracteriza bug no caminho de toda obra (`x_3_aval.txt:1`, `CLAUDE.md:24-25,163-165`).

- **Arquivos e classificação.** `bin/suite.sh`, novo servidor e consumidores de estado ficam fora da lista fechada atual. `bin/pista_certifica.sh` e `bin/disjuntor.py` pertencem à lista. A classificação dos selos leva em conta os nomes dos arquivos fechados no conteúdo da cópia ou base (`bin/codex_pergunta.sh:293-303`). São fechados `bin/tests/test_suite_rota_pista.sh:15,44,92`, `bin/tests/test_pista_certifica.sh:2,12,63` e `bin/tests/test_disjuntor.sh:2,6,24`. A cláusula pétrea vigente exige Codex construtor, opus conferindo, mão única, opus final e APROVA-DIFF para esta obra (`CLAUDE.md:293-304`). Localização dos painéis na cópia [nao verificado].

- **Obras concorrentes.** PETREA-CODEX-1212-0945 tem a fatia wrapper, disjuntor e selo aberta (`app/docs/BACKLOG.md:2966`). SELOS-LENTOS-CENSO-300 foi puxada e toca disjuntor e selos pétreos (`:1528`). ESMERIL-DA-FABRICA tem a fatia REGISTRO DO JOB aberta, afetando os lançadores atuais e um leitor (`:2965`, `app/docs/PROMPTS.md:3999`). ROTA-D-POR-TAMANHO está aberta para a mesma estimativa, destinada ao runner (`app/docs/BACKLOG.md:2444`). ROTA-PISTA-PRIMEIRO tem registro antigo de construção (`:2338`), mas pousou em `e4dc3c948` (`app/docs/PROMPTS.md:3480`). TRAVA-MENOS-FILA-COM-SELO registra os mesmos `suite.sh` e selo de motivo (`app/docs/BACKLOG.md:3322`), com conduta restaurada (`CLAUDE.md:146-150`). Execução efetiva atual das raias [nao verificado].

## 18/12 19:06 · sessao c56f38d08ad0 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 78 | proximo: ensaio do script integral | onde: app/docs/LEIS.md:137

| Grupo | N | Destino |
|---|---:|---|
| CURTA | 66 | Completar as células e preservar integralmente o texto antigo. `bin/backlog_estado.py:48-55` |
| REPETIDA | 3 | Desempatar pela posição histórica e pela prova textual, inclusive após arquivamento. `app/docs/BACKLOG.md:2465,2724,2914` |
| LOGS_24H | 4 | Aguardar `--libera ID`. [nao verificado] |
| SEM_DONO | 3 | Aceitar cadastro para 2617 e aguardar `--dono` para 2167 e 2652. `app/docs/BACKLOG.md:2167,2617,2652` |
| AUSENTE | 2 | Marcar nas linhas com o sufixo literal de substituição. `app/docs/BACKLOG.md:2205,2206` |

Os 78 são os casos do diagnóstico fornecido em `x_4_pedido_2.md:2-6`. O total efetivamente liberado permanece [nao verificado].

**Leitores do RELATO-ARQUIVO.md**

| Leitor | Efeito da seção nova |
|---|---|
| `bin/retencao_disco.py:354-381,537-540` | Lê todos os documentos para proteger logs citados. As referências históricas continuam acessíveis. |
| `bin/esmeril_celula_censo.py:207-234` | Lê Markdown para localizar menções textuais. Pode mudar a lista de arquivos que mencionam uma função. |
| `bin/esmeril_turno_censo.py:307-336` | Mesmo efeito sobre as menções textuais. |
| `bin/tests/test_esmeril_celula_censo.sh:30-47` e `bin/tests/test_esmeril_turno_censo.sh:40-58` | Julgam contadores derivados do código. A seção nova não interfere nesses contadores pela leitura estática. |
| `bin/relato.sh:227-246` | Publica uma lista explícita de documentos que exclui o arquivo histórico. |
| `bin/tests/test_relato_guarda_pedido_de_patch.sh:309` | Examina o RELATO vivo. |
| `app/core/tests/test_no_relato_tem_secao_pinada.py:46-53` | Exercita o escritor sobre um RELATO de teste. |

**Efeitos no BACKLOG**

- O hook reconhece a marca terminal e as linhas completadas. `bin/hook_stop_fila1.py:157-176,295-310`
- O painel de interrupções deixa de apresentar as interrupções arquivadas, pois procura essa informação na célula de estado. Isso pode atingir V3-E1 e OTIMIZA-1. `bin/interrompidas_estado.py:102-126`, `app/docs/BACKLOG.md:2836,2838`
- Persiste o achado do gerador BACKLOG-TOPO, que pode apresentar uma obra O-NN arquivada entre as abertas. `bin/gerar_backlog_topo.py:19-26`

O script reutiliza a trava de diretório adotada pelo escritor do RELATO. A coordenação com escritores que dispensam essa trava permanece [nao verificado]. `app/core/esteira_vigia.py:839-866`

**Não verificado** — execução do script, atividade viva, acesso aos logs, resultado dos selos e segunda execução sobre os arquivos efetivamente alterados. Esta leitura não realizou gravações.

```python
#!/usr/bin/env python3
import argparse
from collections import Counter, defaultdict, namedtuple
import fcntl
import hashlib
import os
from pathlib import Path
import re
import stat
import sys
import tempfile
import time

sys.dont_write_bytecode = True
sys.path.insert(0, str(Path.cwd() / "bin"))
import hook_stop_fila1 as H


BACKLOG = Path("app/docs/BACKLOG.md")
ARQUIVO = Path("app/docs/RELATO-ARQUIVO.md")
LOGS = Path("logs")

CORTE = "REGISTRO-LIMPO-1812-1830"

SECAO = (
    f"## {CORTE}: estados arquivados do BACKLOG"
)

FIM_ARQUIVO = f"<!-- {CORTE}:FIM -->"

TETO = 300
JANELA_NS = 24 * 60 * 60 * 1_000_000_000

ALVOS = {"FEITA", "ABSORVIDA", "MORTA", "SEM PROVA"}

ESPERADO = {
    "FEITA": 178,
    "ABSORVIDA": 110,
    "MORTA": 33,
    "SEM PROVA": 42,
    "DIVIDA": 229,
}

TOTAL_ALVOS = sum(ESPERADO[b] for b in ALVOS)

CABECALHO = "## OBRAS PEDIDAS POR PROMPT (fora do registro por sitio)"
FIM = "<!-- OBRAS:FIM -->"

MARCA = " **FECHADA** ARQUIVADA 18/12 REGISTRO-LIMPO"

# app/docs/BACKLOG.md:1366
LARGURA_TABELA = 7

FONTE = re.compile(
    r"logs/AUDITA-REGISTROS/consolida/"
    r"(?:x_[1-6]_cemiterio_l[1-6]\.md"
    r"|x_7_semprova_s1\.md"
    r"|x_8_semprova_s2\.md"
    r"|x_9_sonda\.txt):[1-9][0-9]*"
)

Veredito = namedtuple(
    "Veredito", "numero obra balde dinheiro fonte prova"
)

Entrada = namedtuple(
    "Entrada", "oid coluna estado"
)

Alteracao = namedtuple(
    "Alteracao", "registro marca entrada nomes_logs"
)

Foto = namedtuple("Foto", "bruto st")

ArquivoLido = namedtuple(
    "ArquivoLido", "texto entradas posicao_insercao"
)


class ErroEntrada(ValueError):
    pass


class ErroConferencia(ValueError):
    pass


# Donos expressamente presentes nas provas de x_1.
DONOS_X1 = """
1464 O271
1511 PREVISTO-ZERADO-SEM-GUARDA; REGEN-09-PREVISTO-612-935
1512 O50-DESLIGAR-ENCERRA-TUDO; O50-CELULA-APOS-DESLIGAMENTO
1564 ATA-X-TURNO; ESCALA-NAO-DESCREVE
1621 O167; O-OUTBOX; VARREDURA-VIRA-EVENTO-24-CRONS
1660 FOLHA-ESTRATIFICA-1712-1845
1730 PERGUNTA-RESPONDIDA-E-MARCO-ACESO
1737 C5-FALTA-MAIOR-QUE-PREVISTO
1741 CRON-NAO-CABE-SOMBRA-65-MIN
1758 MOTOR-LE-O-TURNO
1800 FURO-APURADO-FALSO-EM-20378-LINHAS
1829 PERGUNTA-SEM-SELO
1863 V3-BATERIA-DE-CASOS-PELA-REGRA
1890 PAR-RELAMPAGO-A-LISTA-DO-ADMIN
1945 SELOS-DE-HOST-VERMELHOS-NO-MAIN
1958 REABRIR-PERGUNTA-A-PREMISSA
1959 REABRIR-PERGUNTA-A-PREMISSA
1973 V-FASE-DONO-AS-OF
1983 MANHA-0511
1986 ORDEM-VIVA-2811-1310
1987 ORDEM-VIVA-2811-1320
1988 ORDEM-VIVA-2811-1350
1989 ORDEM-VIVA-2811-1355
1990 ORDEM-VIVA-2811-1400
1991 ORDEM-VIVA-2811-1405
1992 ORDEM-VIVA-2811-1450
2051 CODEX-FECHA-A-VOLTA-VIVA; COLHEITA-NUM-BASH
2057 FAXINA-E-N4
2063 ORDEM-POS-E4A2
2107 LEI-H12H06-B-A
2120 P4-SYNC-FERIADO; MAPA-TRAVAS
2121 SUITE-OOM-ESTADOS-ANTES-2211-1025; WATCHDOG-NOS-LANCADORES [nao verificado]
2122 SIMPLIFICA-V3-2211-1726
2147 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST; GRADE-FONTE-EM-DADOS
2154 E1-PREVISAO-24H
2178 FERIADO-UM-JUIZ
2183 BO-TRI-R6-6-CDV-D2-ROTULO
2190 E4C-F1-B2b
2191 E4C no modelo da F8
2203 FERIADO-P4-MINIMO-V2-2211-1105
2205 SIMPLIFICA-V2-2211-1202
2206 SIMPLIFICA-V3-2211-1726
2209 CLAUDE-MD-ENXUTO-2
2222 E4C-F5-CONSTROI; E4C-F5-SILENCIO-ADMIN; E4D-PROJECAO-UM-ESCRITOR
2228 RAIZ-DA-DISPUTA
2232 VINCULO-LINHA-DO-TEMPO; VIGENCIA-SOBREPOSTA-COL515
2233 E4D-PROJECAO-UM-ESCRITOR
2237 GRADE-FONTE-EM-DADOS; INVENTARIO-PELA-REGRA
2243 TIPO-NA-FONTE
2245 RAZAO-DA-SOBRA
2286 DIA-DA-BATIDA-JUIZ-UNICO; MOTOR-LE-O-TURNO
2296 BO-[nome]-0611-V2
2317 ORACULO-E6-43-DEFEITOS; MOTOR-LE-O-TURNO-DIA-DO-PAR
2320 N4-CONTRATO-V2
2323 E4D-CONTRATO-ROTA-B
2326 CUSTO-DE-COORDENACAO
2346 SELOS-DE-HOST-VERMELHOS-NO-MAIN; SELOS-DE-HOST-SALDO-M10
2347 FAXINA-E-N4
2362 E4C-F5-82-FALTA
2365 DESLIGADO-PORTA-DO-CHAMADO
2369 INVENTARIO-PELA-REGRA; INVENTARIO-GERADOR
2404 INVENTARIO-PELA-REGRA
2413 E4D-PROJECAO-UM-ESCRITOR; E4D-CONTRATO-ROTA-B
2415 E4D-PROJECAO-UM-ESCRITOR
2425 E4C-F5-INSTANTE
2448 CUSTO-DE-COORDENACAO; PISTA3-NA-ESTEIRA; CRON-15-FIM-0512-1100
2454 AGENTE-NO-MODELO-V5; CODEX-FAZ-TUDO-WRAPPER-2
2457 E4D-PROJECAO-UM-ESCRITOR
2458 E4D-PROJECAO-UM-ESCRITOR
2459 E4D-PROJECAO-UM-ESCRITOR
2460 E4D-PROJECAO-UM-ESCRITOR
2489 ESPURIA-TELA-C11-FILA
2502 E3-RESTO-R3; E4C-F1-NOVA-JUIZ-RESPONDIDA
2521 APOSENTA-ORACULO-1112-1645
2533 COMPETENCIA-PAGA-UM-JUIZ
2543 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST
2577 CLASSE-D/LU2-07
2582 INTERMITENTE-CONVOCACAO-CADASTRO; O10-TROCA-DE-PLANTAO-ENTRA
2616 FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
2648 BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS
2653 E3-RESTO-R3-MATRIZ
2658 E3-RESTO-R2
2659 E3-POUSA-O-VERDE; E3-RESTO-R3 [nao verificado]
2663 PISTA2-JA; ROTA-PISTA-PRIMEIRO; PISTA-CERTIFICA-POUSO [nao verificado]
2670 UI-ANEXO-AUSENCIA; O30; O30-F3-CONSTRUIR; HJ-058
2682 RAIZ-DA-DISPUTA
2684 GRADE-MESTRA
2685 GABARITO-FABLE-VIRA-SOMBRA
2712 GRADE-MESTRA
2740 F5-CONTRATO-V2
2775 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2778 ESMERIL-V2
2787 FERIADO-POR-POSTO
2817 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2819 E4CAL-L1-P1
2826 BACKFILL-UNICO
2838 SUITE-POR-IMPACTO [nao verificado]
2849 TIPO-ATA-12-CHAVES-A
2859 EV-NA-BRECHA-1611; R1-SEM-DONO-2611
2862 APOSENTA-ORACULO-1112-1645
2866 O48; O252; O254; O257
2867 PORTAO-FATURAMENTO-RESTO
2870 MIUDOS-REABRE-O-ITEM-3
"""


# app/docs/BACKLOG.md:2205-2206
SUBSTITUIDAS = {
    (2205, "SIMPLIFICA-2211-1040"):
        "SIMPLIFICA-V2-2211-1202",
    (2206, "SIMPLIFICA-V2-2211-1202"):
        "SIMPLIFICA-V3-2211-1726",
}


# app/docs/BACKLOG.md:2465,2724,2914
DESEMPATES = {
    (2465, "E4C-F5-FILA-OPUS"): (
        ("Iterator", "Casefold"),
        ("3 fontes de respondida", "iterator", "casefold"),
    ),
    (2724, "BUG-PLANTIO-NOTURNO-MAIS-1"): (
        ("app/api/views.py:739",
         "migrar_data_evento_dia_do_turno.py:445"),
        ("COMPLEMENTO de FIO-E0-V4-E1-ENTRADAS",
         "itens 13/14"),
    ),
    (2914, "DECLARADO-X-GRAVADO"): (
        ("14 pares de 13 colaboradores", "guarda de 60 min"),
        ("14 plantadas/13 pessoas", "janela 60"),
    ),
}


def exige_entrada(condicao, mensagem):
    if not condicao:
        raise ErroEntrada(mensagem)


def exige_conferencia(condicao, mensagem):
    if not condicao:
        raise ErroConferencia(mensagem)


def le_vereditos(caminho):
    registros = []

    for n, linha in enumerate(
        caminho.read_text(encoding="utf-8").splitlines(), 1
    ):
        if not re.match(r"^\s*\d+\s*\|", linha):
            continue

        partes = linha.strip().split(" | ", 5)

        exige_entrada(
            len(partes) == 6,
            f"x_1:{n}: formato invalido",
        )

        numero, obra, balde, dinheiro, fonte, prova = (
            campo.strip() for campo in partes
        )

        exige_entrada(
            numero.isdecimal() and bool(obra),
            f"x_1:{n}: identificacao invalida",
        )

        exige_entrada(
            balde in ESPERADO,
            f"x_1:{n}: balde invalido",
        )

        registros.append(
            Veredito(int(numero), obra, balde, dinheiro, fonte, prova)
        )

    contagem = Counter(v.balde for v in registros)
    print("BALDES X_1", dict(contagem))

    exige_entrada(
        contagem == Counter(ESPERADO),
        f"Universo divergente: {dict(contagem)}",
    )

    return registros


def assinatura(st):
    return (
        st.st_dev,
        st.st_ino,
        st.st_size,
        st.st_mtime_ns,
        st.st_ctime_ns,
        st.st_mode,
        st.st_uid,
        st.st_gid,
    )


def foto(caminho):
    antes = os.lstat(caminho)

    exige_entrada(
        stat.S_ISREG(antes.st_mode),
        f"{caminho}: arquivo regular exigido",
    )

    with caminho.open("rb") as arquivo:
        aberto = os.fstat(arquivo.fileno())
        bruto = arquivo.read()
        depois = os.fstat(arquivo.fileno())

    exige_entrada(
        assinatura(antes)
        == assinatura(aberto)
        == assinatura(depois)
        == assinatura(os.lstat(caminho)),
        f"{caminho}: mudou durante a leitura",
    )

    return Foto(bruto, antes)


def confere_foto(caminho, anterior):
    atual = foto(caminho)

    exige_entrada(
        atual.bruto == anterior.bruto
        and assinatura(atual.st) == assinatura(anterior.st),
        f"{caminho}: mudou desde a leitura",
    )

    return atual


# L-109: app/docs/LEIS.md:137
#
# Cada entrada tem:
# - numero da linha na base de x_1;
# - ID literal da linha do BACKLOG;
# - numero da celula antiga (2 ou 3);
# - SHA256 do texto antigo;
# - texto integral em bloco cercado, incluindo espacos.
#
# A cerca pode crescer conforme o conteudo.
# O marcador FIM delimita a secao para retomadas posteriores.

ENTRADA_RE = re.compile(
    r"### BACKLOG base (?P<numero>[1-9][0-9]*)"
    r" — (?P<oid>[^\r\n]+)\n\n"
    r"<!-- celula=(?P<coluna>[23])"
    r" sha256=(?P<hash>[0-9a-f]{64}) -->\n"
    r"(?P<cerca>~{3,})\n"
    r"(?P<estado>[^\r\n]*)\n"
    r"(?P=cerca)\n\n"
)


def hash_texto(texto):
    return hashlib.sha256(texto.encode("utf-8")).hexdigest()


def formata_entrada(numero, entrada):
    exige_conferencia(
        bool(entrada.oid)
        and not any(c in entrada.oid for c in "\r\n")
        and not any(c in entrada.estado for c in "\r\n"),
        f"Entrada invalida: base {numero}",
    )

    maior = max(
        [2] + [len(m.group()) for m in re.finditer(r"~+", entrada.estado)]
    )
    cerca = "~" * (maior + 1)

    return (
        f"### BACKLOG base {numero} — {entrada.oid}\n\n"
        f"<!-- celula={entrada.coluna} "
        f"sha256={hash_texto(entrada.estado)} -->\n"
        f"{cerca}\n"
        f"{entrada.estado}\n"
        f"{cerca}\n\n"
    )


def le_arquivo(bruto, exige=exige_entrada):
    texto = bruto.decode("utf-8")

    inicios = list(re.finditer(
        r"(?m)^" + re.escape(SECAO) + r"\r?$", texto
    ))

    fins = list(re.finditer(
        r"(?m)^" + re.escape(FIM_ARQUIVO) + r"\r?$", texto
    ))

    if not inicios:
        exige(
            not fins,
            "RELATO-ARQUIVO: marcador final orfao",
        )
        return ArquivoLido(texto, {}, None)

    exige(
        len(inicios) == len(fins) == 1,
        "RELATO-ARQUIVO: secao do corte ambigua ou incompleta",
    )

    inicio = inicios[0].end()
    fim = fins[0].start()

    exige(
        inicio < fim and texto[inicio:inicio + 2] == "\n\n",
        "RELATO-ARQUIVO: delimitadores invalidos",
    )

    pos = inicio + 2
    entradas = {}

    while pos < fim:
        m = ENTRADA_RE.match(texto, pos, fim)

        exige(
            m is not None,
            "RELATO-ARQUIVO: entrada malformada na secao",
        )

        numero = int(m["numero"])
        estado = m["estado"]

        exige(
            numero not in entradas,
            f"RELATO-ARQUIVO: entrada duplicada, base {numero}",
        )

        exige(
            hash_texto(estado) == m["hash"],
            f"RELATO-ARQUIVO: estado corrompido, base {numero}",
        )

        entradas[numero] = Entrada(
            m["oid"], int(m["coluna"]), estado
        )

        pos = m.end()

    exige(
        pos == fim,
        "RELATO-ARQUIVO: secao com texto residual",
    )

    return ArquivoLido(texto, entradas, fim)


def acrescenta_entradas(arquivo, desejadas):
    acrescentar = {}

    for numero, entrada in desejadas.items():
        anterior = arquivo.entradas.get(numero)

        exige_conferencia(
            anterior is None or anterior == entrada,
            f"Arquivo divergente da origem: base {numero}",
        )

        if anterior is None:
            acrescentar[numero] = entrada

    if not acrescentar:
        return arquivo.texto.encode("utf-8")

    bloco = "".join(
        formata_entrada(numero, entrada)
        for numero, entrada in sorted(acrescentar.items())
    )

    if arquivo.posicao_insercao is None:
        texto = (
            arquivo.texto
            + "\n\n"
            + SECAO
            + "\n\n"
            + bloco
            + FIM_ARQUIVO
            + "\n"
        )

        exige_conferencia(
            texto.startswith(arquivo.texto),
            "Historico anterior alterado",
        )

    else:
        pos = arquivo.posicao_insercao
        texto = arquivo.texto[:pos] + bloco + arquivo.texto[pos:]

        exige_conferencia(
            texto[:pos] + texto[pos + len(bloco):] == arquivo.texto,
            "Historico anterior alterado",
        )

    return texto.encode("utf-8")


def ponteiro(oid):
    return f"RELATO-ARQUIVO.md, secao {CORTE}, {oid}"


def marcador_unico(linhas, marcador):
    casas = [
        i for i, linha in enumerate(linhas)
        if linha.rstrip("\r\n") == marcador
    ]

    exige_entrada(
        len(casas) == 1,
        f"Marcador ambiguo ou ausente: {marcador}",
    )

    return casas[0]


def limites(linhas):
    comeco = marcador_unico(linhas, H.MARCA_OBRAS)
    inicio = marcador_unico(linhas, CABECALHO)
    fim = marcador_unico(linhas, FIM)

    exige_entrada(
        comeco < inicio < fim,
        "Marcadores OBRAS fora de ordem",
    )

    return comeco + 1, inicio + 1, fim


def id_da_linha(linha):
    return linha.split("|")[1].strip()


def indexa(linhas, inicio, fim):
    indice = defaultdict(list)

    for i in range(inicio, fim):
        linha = linhas[i]

        if not linha.startswith("|"):
            continue

        oid = id_da_linha(linha)

        if oid in {"", "#", "id", "ID"}:
            continue

        if re.fullmatch(r":?-+:?", oid):
            continue

        indice[oid].append(i)

    return indice


def candidatas(oid, indice):
    if "[nome]" not in oid:
        return list(indice.get(oid, []))

    padrao = re.compile(
        re.escape(oid).replace(re.escape("[nome]"), r".+?")
    )

    return [
        i
        for candidato, posicoes in indice.items()
        if padrao.fullmatch(candidato)
        for i in posicoes
    ]


def todas_as_candidatas(v, indice):
    casas = candidatas(v.obra, indice)
    sucessora = SUBSTITUIDAS.get((v.numero, v.obra))

    if (
        sucessora
        and v.balde == "ABSORVIDA"
        and H._casa_id_inteiro(sucessora, v.prova)
    ):
        completo = f"{v.obra} (SUBSTITUIDO por {sucessora})"
        casas.extend(indice.get(completo, []))

    return sorted(set(casas))


def contem_todos(texto, trechos):
    texto = texto.casefold()
    return all(t.casefold() in texto for t in trechos)


def posicao_corroborada(numero, i, ancoras):
    if i + 1 == numero:
        return True

    anteriores = [n for n in ancoras if n < numero]
    posteriores = [n for n in ancoras if n > numero]

    if not anteriores or not posteriores:
        return False

    anterior = max(anteriores)
    posterior = min(posteriores)
    deslocamento = i + 1 - numero

    return (
        ancoras[anterior] + 1 - anterior
        == deslocamento
        == ancoras[posterior] + 1 - posterior
    )


def marca_do_corte(celulas):
    return (
        len(celulas) >= 5
        and celulas[3].lstrip().startswith(MARCA.strip())
    )


def marca_com_arquivo(celulas, oid):
    return (
        marca_do_corte(celulas)
        and celulas[3].strip().endswith(ponteiro(oid))
    )


def linha_para_prova(v, linha, entradas):
    # Reconstrucao exclusivamente em memoria para desempate.
    # A entrada arquivada conserva o texto que saiu da celula 3.

    celulas = linha.split("|")
    oid = celulas[1].strip()
    entrada = entradas.get(v.numero)

    if (
        entrada is not None
        and entrada.oid == oid
        and marca_com_arquivo(celulas, oid)
        and entrada.coluna == 3
    ):
        celulas[3] = entrada.estado

    return "|".join(celulas)


def resolve_repetida(v, casas, linhas, ancoras, entradas):
    regra = DESEMPATES.get((v.numero, v.obra))

    if regra is None:
        return None

    prova_esperada, texto_esperado = regra

    if not contem_todos(v.prova, prova_esperada):
        return None

    if v.numero == 2724:
        # app/docs/BACKLOG.md:2296
        trecho = "itens 13+14 = BUG-PLANTIO-NOTURNO-MAIS-1"

        historiada = entradas.get(2296)

        ancora_textual = (
            any(trecho in ln for ln in linhas)
            or (
                historiada is not None
                and trecho in historiada.estado
            )
        )

        if not ancora_textual:
            return None

    textuais = [
        i for i in casas
        if contem_todos(
            linha_para_prova(v, linhas[i], entradas),
            texto_esperado,
        )
    ]

    if len(textuais) != 1:
        return None

    i = textuais[0]

    if not posicao_corroborada(v.numero, i, ancoras):
        return None

    return i


def localiza_ausente(v, linhas, indice_total, permitido):
    casas = set(candidatas(v.obra, indice_total))

    for oid, posicoes in indice_total.items():
        if "[nome]" not in v.obra and H._casa_id_inteiro(v.obra, oid):
            casas.update(posicoes)

    locais = []

    for i in sorted(casas):
        secao = "(sem cabecalho)"

        for linha in reversed(linhas[:i]):
            if linha.startswith("#"):
                secao = linha.strip()
                break

        motivo = (
            "ID ou variante sem prova suficiente"
            if i in permitido
            else "FORA DA TABELA AUTORIZADA"
        )

        locais.append(f"BACKLO

[truncado em 20000 de 48558 caracteres]

## 18/12 19:03 · sessao 7127988f5815 · REGISTRO-LIMPO-1812-1830 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o PRONTO literal | onde: app/docs/LEIS.md:62

**A. Números e referências**

- Confirmados 242 pendentes: 108 tela, 123 portas e 11 feriado/prazo. O BACKLOG ainda registra 278, diferença de 36. `app/core/juizes.py:494,770,1073`, `app/docs/BACKLOG.md:2978`.
- As somas 592, 363, 229, 74 e 105+26+111 fecham pelos anexos. Classificação integral, laudo original e medições de produção [nao verificado]. Isso condiciona os destinos e as baixas.
- Confirmadas 469 obras na GRADE. A divergência com a conciliação de 11/12 é real. `app/docs/GRADE-MESTRA.json:100`, `app/docs/BACKLOG.md:934`, `app/docs/RELATO.md:2385,2398`.

**B. Correções A–G e x_6**

- **A, B, C e G resolvem** medida causal, destino pela L-099, quarta pergunta e exportada entregue. `app/docs/CORTES.md:724`, `app/docs/LEIS.md:124`, `app/docs/PROMPTS.md:3906`, `CLAUDE.md:189`.
- **D resolve o procedimento da L-118.** Os 26 continuam candidatos à baixa. TELA-55 permanece explicitamente pendente. Smoke encontrado exige prova de execução. `app/docs/LEIS.md:141`, `app/core/juizes.py:898-900,1065-1072`.
- **E resolve a L-109**, preservando o estado anterior e respeitando o teto de 300 caracteres. Contudo, ORFAS-VOLTOU está reaberta. O saldo incompleto exige **PAROU com o número**, conforme L-004. `app/docs/LEIS.md:62,137`, `app/docs/BACKLOG.md:2247`.
- Persiste outra divergência literal: x_1 exige a peneira no RELATO, com balde e número por dívida. x_2 prevê lista externa e resumo. É preciso compatibilizar a entrega com o teto por marco da L-116. `app/docs/LEIS.md:157`.

**C. Construtor e fonte única**

A leitura sobre o construtor da baixa cabe no aval. A emenda da L-126 permite tocar `core/juizes.py`, respeitando o rito existente. `app/docs/LEIS.md:149`, `app/core/registro_baixa.py:10-19`.

Os três registros e ambos os geradores existem. A GRADE já possui fonte definida em JSON, e a tabela de sítios do BACKLOG deriva de PENDENTES, preservando as obras manuais. A fonte comum permanece decisão do contrato. **F resolve o tratamento da GRADE como insumo.** `app/docs/PROMPTS.md:3495`, `bin/gerar_inventario.py:718`, `bin/gerar_backlog.py:76-148`.

**D. PRONTO verificável**

- 363 marcas efetivas, com preservação integral dos estados antigos. `bin/hook_stop_fila1.py:157-177`, `app/docs/LEIS.md:137`.
- 229 destinos fundamentados e medidas conforme `app/docs/CORTES.md:724`.
- 111 conclusões e 26 baixas comprovadas individualmente, com contador e teste que morde. `app/docs/LEIS.md:141`.
- Contrato apresentado ao chat, respeitando a fonte já estabelecida. `app/docs/PROMPTS.md:3495`.

Execução desses critérios [nao verificado].

perguntas de lei: 0

## 18/12 19:02 · sessao 4421c22deb7f · - · - · origem=Ronald (tmux)

Fatia 2 tem intervenção financeira possível em memória nas guardas de `Motor12x36.calcular_periodo` e `MotorComercial.calcular_periodo`, antes dos escritores originais de trabalhado, base HE e noturno. (`app/ponto/motor_calculo_v2.py:3068-3101,3530-3555`)

A função real `periodos_do_dia` distingue as lâmpadas por chave e admite o par fechado com uma ponta interna faltante. A resposta validada exige testemunha na batida apurável. (`app/ponto/juiz_batida.py:109-122,351-406`; `app/chamados/juizes.py:743-825`)

Em duas pausas, o cadastro e a ata permitem julgar individualmente as evidências. A identidade atual das perguntas não distingue a primeira da segunda pausa, o que fundamenta uma classe de insuficiência quando a validação não pode ser atribuída. (`app/escala/models.py:1313-1355`; `app/chamados/services/declaracao_texto.py:45-58`)

O roteiro, os pontos de mutação e o caso RED foram enviados ao agente principal. Execução na sombra [nao verificado].

## 18/12 19:02 · sessao a1d6219f5316 · - · - · origem=Ronald (tmux)

Fatia 3 tem efeito mensurável em memória no laço de `MotorTurnoPartido.calcular_mes`, antes da Zona 5. (`app/ponto/motor_calculo_v2.py:3257-3297`)

- Recolher os vãos e respectivos mínimos no laço real, usando `intervalos_do_turno`. Aplicar o déficit agregado ao período seguinte ao último vão reconhecido, conforme L-031 e L-131. (`app/ponto/turnos.py:485-530`, `app/docs/LEIS.md:80,154`)
- Preservar dias L-084 e sem vínculo. Identificar separadamente evidência insuficiente, mínimos conflitantes e pausas internas cujo destinatário não está definido. (`app/docs/LEIS.md:118,124,154`)
- RED da matriz: motor Partido direto, cadastro 08–16:30 com pausa 12–13, batidas E08/S12/E12:15/S14/E14:15/S16:30. Espera-se trabalhado 480 em ambas as passadas, indenização 0/45/45 → 0/0/30. Execução [nao verificado]. (`app/docs/LEIS.md:154`, `app/ponto/tests/test_motor_partido_intervalo_pelo_juiz.py:43-47`)
- RED adicional pela fábrica real: mesmo caso com pausa cadastrada 12–14:30, indenização esperada 0/135/135 → 0/0/120. Execução [nao verificado]. (`app/escala/servico_jornada.py:130-164`, `app/ponto/motor_calculo_v2.py:3961-3993`)

A porta atual `periodos_do_dia` não representa os blocos do Partido. A main usa expressamente o juiz geométrico para essa família. (`app/ponto/motor_calculo_v2.py:607-618,3233-3279`)

## 18/12 19:01 · sessao 4f872e0508a0 · - · - · origem=Ronald (tmux)

**Fatia 4 — bloqueada para medida de efeito financeiro independente.**

- A geometria já usa `_borda_posicional`, `_fim_fechado` e `intervalos_do_turno`. O crédito exclui pares já pagos e exige uma cauda comprovada. `app/ponto/motor_calculo_v2.py:2801-2838`.
- O motor transporta trabalhado, minutos fora da janela e base HE. O juiz atual não fornece uma resposta financeira equivalente que possa substituir essa reapuração. `app/ponto/motor_calculo_v2.py:2838-2858`, `app/ponto/juiz_batida.py:225-241,431-441`.
- Transportar o carimbo `intra_descontada` documentaria desconto já efetuado. Transportar `minutos_intrajornada_indenizada` mudaria dinheiro, mas falta determinar a exigibilidade e a distribuição do déficit no dia ainda aberto. `app/ponto/motor_calculo_v2.py:257-261,384-392`, `app/ponto/services/dia_pago.py:200-210`, `app/docs/LEIS.md:80,154`.
- O noturno do crédito pertence à obra NOTURNO-NAO-APURADO. `app/docs/PROMPTS.md:2838`, `app/docs/BACKLOG.md:2129`.

Para o censo, instrumentar as linhas 2822 (cauda candidata), 2824 (pausa interna ao par pago), 2830 (outro par candidato), 2836 (guarda), 2838 (valoração), 2844 (admissão) e 2847 (crédito efetivo).

**Pergunta de lei 1.** Quando a jornada continua aberta, em que condições o déficit da pausa comprovada no par creditado gera indenização, e como evitar repetir o déficit já atribuído a outro período do dia? `app/docs/LEIS.md:80,154,158`, `app/ponto/motor_calculo_v2.py:2787-2794,2847-2858`.

Execução e resultado financeiro na sombra [nao verificado].

## 18/12 19:00 · sessao 150605080e16 · REGISTRO-LIMPO-1812-1830 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o PRONTO literal e conferir a GRADE | onde: app/docs/LEIS.md:62

**A. Números e referências**

- As contas fecham: 592 = 363 arquiváveis + 229 dívidas. Os baldes, as 74 de dinheiro e os vereditos individuais permanecem [nao verificado] independentemente do laudo fornecido.
- Conferidos **278 históricos, 242 atuais e 36 baixados**. São 108 de tela, 123 de portas e 11 de feriado/prazo. `app/docs/BACKLOG.md:2970–3296`, `app/core/juizes.py:494,770,1073`.
- A classificação 105/26/111 fecha aritmeticamente. Sua validade integral na frota permanece [nao verificado].

**B. Escopo**

- O construtor da baixa cabe no pedaço 3. A proibição de construtor está no pedaço 2 do aval fornecido. A baixa deve usar o rito existente, identificado por família, arquivo e impressão. `app/core/registro_baixa.py:10–19`.
- A correção E altera o PRONTO literal de 363 arquivados para marcas mais exceções. ORFAS-VOLTOU efetivamente reabriu. As exceções devem constar como saldo incompleto enquanto o critério literal vigorar. `app/docs/CORTES.md:745`, `app/docs/LEIS.md:62`.

**C. Leis e correções A–G**

- **A/G, FOLHA-ESTRATIFICA:** resolvidas. Filtro causal, universo inteiro, FP/FN zero e competência anterior sem ajuste. `app/docs/CORTES.md:724`.
- **B, L-099:** resolvida. Somente ESTRUTURA vira fatia. `app/docs/LEIS.md:124`. A referência `:534` corresponde ao registro da FOLHA-ESTRATIFICA.
- **C, quarta pergunta:** resolvida. `app/docs/PROMPTS.md:3906`.
- **D, L-118:** corrigida a conduta. Cada baixa exige condição escrita em corte, medida na frota, universo não vazio, contador com teste no mesmo commit e reversão. Os 26 são candidatos. TELA-55 permanece expressamente pendente. `app/docs/LEIS.md:141`, `app/core/juizes.py:898–900`.
- **E, L-109:** resolvido o problema de preservação e teto de 300 caracteres, exigido o arquivamento no mesmo commit. A marca `FECHADA` é reconhecida. `app/docs/LEIS.md:137`, `bin/hook_stop_fila1.py:66,157–177`.

**Fonte única — pedaço 4**

Os três registros existem. O INVENTARIO-GERADOR consome a GRADE-MESTRA e `gerar_backlog.py` deriva os sítios de PENDENTES, preservando o bloco manual. `bin/gerar_inventario.py:715–716`, `bin/gerar_backlog.py:63–134`.

Há divergência na cópia: o RELATO declara a conciliação de 11/12, mas a GRADE ainda apresenta 469 obras e estados antigos. Exemplo, FECHAR3-SOBREVIVENTE-NO-RECONCILIAR consta registrada na GRADE e fechada no BACKLOG. `app/docs/RELATO.md:2385`, `app/docs/GRADE-MESTRA.json:100`, `app/docs/BACKLOG.md:934`.

O contrato existente define o JSON como fonte da própria GRADE. A autoridade conjunta dos três registros ainda cabe ao contrato do pedaço 4. `app/docs/PROMPTS.md:3495`, `app/docs/GRADE-MESTRA.md:2–6`.

**D. PRONTO verificável**

- Arquivo: 363 marcas efetivas, estados anteriores preservados integralmente e teto de 300. `app/docs/LEIS.md:137`.
- Peneira: 229 vereditos com medida causal e destino, respeitando o teto do RELATO. `app/docs/CORTES.md:724`, `app/docs/LEIS.md:157`.
- O31: 111 conclusões e baixas individualmente comprovadas pelo rito L-118. O teste de tamanho da lista é insuficiente como prova de cura. `app/core/tests/test_contract_juiz_tela.py:56`, `app/docs/LEIS.md:141`.
- Fonte única: contrato apresentado ao chat, conforme o aval fornecido.

As correções resolvem as divergências de conduta das conferências anteriores. Permanecem a divergência do PRONTO literal e a conciliação da GRADE na cópia. Os números de produção [nao verificado] condicionam as baixas e os destinos, impedindo declarar o PRONTO antecipadamente.

**perguntas de lei: 0**

## 18/12 18:57 · sessao 9d995385e24e · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 78 | proximo: rodar o ensaio do script | onde: app/docs/BACKLOG.md:1364

| Grupo | N | Destino |
|---|---:|---|
| CURTA | 66 | Completar as células faltantes, preservando o texto. `bin/backlog_estado.py:48` |
| REPETIDA | 3 | Desempatar por posição histórica corroborada e prova textual. `app/docs/BACKLOG.md:2465,2724,2914` |
| LOGS_24H | 4 | Listar até receber `--libera ID`. `x_3_diagnostico.txt:2` |
| SEM_DONO | 3 | Aceitar cadastro para 2617. As outras duas aguardam `--dono`. `logs/AUDITA-REGISTROS/consolida/x_5_cemiterio_l5.md:41,59` |
| AUSENTE | 2 | Arquivar nas linhas que contêm o sufixo literal de substituição. `app/docs/BACKLOG.md:2205,2206` |
| **Total** | **78** | `x_3_diagnostico.txt:2` |

**Achados da leitura**

- **CURTA.** O hook aceita `len(split) >= 4`. Já `backlog_estado.py` exige pelo menos 6. Completo as linhas curtas até a largura do cabeçalho, com células vazias. Nas linhas de duas células, a antiga célula 2 permanece integral. `bin/hook_stop_fila1.py:175-177`, `bin/backlog_estado.py:48-50`, `app/docs/BACKLOG.md:1366`
- **AUSENTE.** Ambos estão na própria tabela OBRAS PEDIDAS POR PROMPT. O ID ganhou o complemento `(SUBSTITUIDO por ...)`. A prova confirma expressamente cada sucessora. Cabe a marca na coluna 3, preservando inclusive o ID completo. `app/docs/BACKLOG.md:2205-2206`, `logs/AUDITA-REGISTROS/consolida/x_3_cemiterio_l3.md:23-24`
- **REPETIDA.** Em 2465 existe uma candidata literal na cópia, com os termos sobre iterator e casefold. Em 2724, o complemento traz os itens 13/14, correspondentes ao P13 da implementação citada. Em 2914, os 14 registros, 13 pessoas e a janela de 60 minutos identificam a sonda histórica. A linha 2612 contém outro pedido, retomado em 11/12. `app/docs/BACKLOG.md:2296,2465,2724,2612,2914`, `app/api/views.py:734`
- **SEM_DONO.** A prova de 2617 destina expressamente o cadastro à lista do admin pela L-099. As provas de 2167 e 2652 carecem dessa atribuição. `logs/AUDITA-REGISTROS/consolida/x_5_cemiterio_l5.md:41,59`, `logs/AUDITA-REGISTROS/consolida/x_2_cemiterio_l2.md:97`

**Leitores e escritores conferidos**

| Leitor | Efeito |
|---|---|
| `bin/hook_stop_fila1.py:282,307,399,430` | Reconhece a marca terminal e retira a linha da fila andável. |
| `bin/backlog_estado.py:48-55` | Aceita as curtas depois do preenchimento e mantém o teto de 300 caracteres. |
| `bin/disjuntor.py:3285` | Consome a fila andável do hook. |
| `bin/rc_sem_colher.py:713-724` | Usa a primeira ocorrência do ID. Arquivar uma segunda ocorrência preserva o veredito da primeira. |
| `bin/handoff_sessao.sh:184,229` | Reconhece o fechamento pelo hook, com preferência pela primeira ocorrência na consulta de avais. |
| `bin/interrompidas_estado.py:103-126` | Reconhece o fechamento de interrompidas. Se o estado antigo precisar ser transferido, a interrupção histórica passa a constar da descrição. |
| `bin/fabricante_alvo.py:252-282` | Possui filtro próprio. Para IDs numéricos O/F, incluo `corte` na marca para evitar a seleção pelo antigo texto `livre`. |
| `bin/gerar_backlog_topo.py:19-26` | **Achado residual.** Possui filtro próprio para O-NN, buscando FEITO/NO AR na descrição e na coluna 4. Pode publicar uma obra arquivada como aberta. |

**Não verificado:** o motivo original de 2465 ter sido classificado como REPETIDA apesar de apresentar uma candidata, os logs e a atividade das obras no ambiente vivo, o total final efetivamente arquivável e a execução da bateria de selos. O script foi entregue sem execução. A primeira janela de leitura do hook excedeu o limite solicitado da dieta.

O retorno será 0 para ensaio ou aplicação com exclusões listadas, 1 para falha da conferência em memória e 2 para erro operacional ou recusa por alteração concorrente do BACKLOG. A proteção contra concorrência usa a última comparação imediatamente antes de `os.replace`, permanecendo a pequena janela entre essas duas operações. A coordenação com todos os demais escritores é [nao verificado].

```python
#!/usr/bin/env python3
import argparse
from collections import Counter, defaultdict, namedtuple
import os
from pathlib import Path
import re
import stat
import sys
import tempfile
import time

sys.dont_write_bytecode = True
sys.path.insert(0, str(Path.cwd() / "bin"))
import hook_stop_fila1 as H


BACKLOG = Path("app/docs/BACKLOG.md")
LOGS = Path("logs")

TETO = 300
JANELA_NS = 24 * 60 * 60 * 1_000_000_000

ALVOS = {"FEITA", "ABSORVIDA", "MORTA", "SEM PROVA"}

ESPERADO = {
    "FEITA": 178,
    "ABSORVIDA": 110,
    "MORTA": 33,
    "SEM PROVA": 42,
    "DIVIDA": 229,
}

CABECALHO = "## OBRAS PEDIDAS POR PROMPT (fora do registro por sitio)"
FIM = "<!-- OBRAS:FIM -->"

MARCA = " **FECHADA** ARQUIVADA 18/12 REGISTRO-LIMPO"
TRANSFERE = " [ESTADO ANTERIOR INTEGRAL] "
PONTEIRO = " Estado anterior integral na descricao. "

# app/docs/BACKLOG.md:1366
# Cinco celulas de conteudo, incluindo ID.
LARGURA_TABELA = 7

FONTE = re.compile(
    r"logs/AUDITA-REGISTROS/consolida/"
    r"(?:x_[1-6]_cemiterio_l[1-6]\.md"
    r"|x_7_semprova_s1\.md"
    r"|x_8_semprova_s2\.md"
    r"|x_9_sonda\.txt):[1-9][0-9]*"
)

Veredito = namedtuple(
    "Veredito", "numero obra balde dinheiro fonte prova"
)

Alteracao = namedtuple(
    "Alteracao", "registro marca modo nomes_logs"
)


class ErroEntrada(ValueError):
    pass


class ErroConferencia(ValueError):
    pass


# Donos expressamente presentes nas provas de x_1.
DONOS_X1 = """
1464 O271
1511 PREVISTO-ZERADO-SEM-GUARDA; REGEN-09-PREVISTO-612-935
1512 O50-DESLIGAR-ENCERRA-TUDO; O50-CELULA-APOS-DESLIGAMENTO
1564 ATA-X-TURNO; ESCALA-NAO-DESCREVE
1621 O167; O-OUTBOX; VARREDURA-VIRA-EVENTO-24-CRONS
1660 FOLHA-ESTRATIFICA-1712-1845
1730 PERGUNTA-RESPONDIDA-E-MARCO-ACESO
1737 C5-FALTA-MAIOR-QUE-PREVISTO
1741 CRON-NAO-CABE-SOMBRA-65-MIN
1758 MOTOR-LE-O-TURNO
1800 FURO-APURADO-FALSO-EM-20378-LINHAS
1829 PERGUNTA-SEM-SELO
1863 V3-BATERIA-DE-CASOS-PELA-REGRA
1890 PAR-RELAMPAGO-A-LISTA-DO-ADMIN
1945 SELOS-DE-HOST-VERMELHOS-NO-MAIN
1958 REABRIR-PERGUNTA-A-PREMISSA
1959 REABRIR-PERGUNTA-A-PREMISSA
1973 V-FASE-DONO-AS-OF
1983 MANHA-0511
1986 ORDEM-VIVA-2811-1310
1987 ORDEM-VIVA-2811-1320
1988 ORDEM-VIVA-2811-1350
1989 ORDEM-VIVA-2811-1355
1990 ORDEM-VIVA-2811-1400
1991 ORDEM-VIVA-2811-1405
1992 ORDEM-VIVA-2811-1450
2051 CODEX-FECHA-A-VOLTA-VIVA; COLHEITA-NUM-BASH
2057 FAXINA-E-N4
2063 ORDEM-POS-E4A2
2107 LEI-H12H06-B-A
2120 P4-SYNC-FERIADO; MAPA-TRAVAS
2121 SUITE-OOM-ESTADOS-ANTES-2211-1025; WATCHDOG-NOS-LANCADORES [nao verificado]
2122 SIMPLIFICA-V3-2211-1726
2147 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST; GRADE-FONTE-EM-DADOS
2154 E1-PREVISAO-24H
2178 FERIADO-UM-JUIZ
2183 BO-TRI-R6-6-CDV-D2-ROTULO
2190 E4C-F1-B2b
2191 E4C no modelo da F8
2203 FERIADO-P4-MINIMO-V2-2211-1105
2205 SIMPLIFICA-V2-2211-1202
2206 SIMPLIFICA-V3-2211-1726
2209 CLAUDE-MD-ENXUTO-2
2222 E4C-F5-CONSTROI; E4C-F5-SILENCIO-ADMIN; E4D-PROJECAO-UM-ESCRITOR
2228 RAIZ-DA-DISPUTA
2232 VINCULO-LINHA-DO-TEMPO; VIGENCIA-SOBREPOSTA-COL515
2233 E4D-PROJECAO-UM-ESCRITOR
2237 GRADE-FONTE-EM-DADOS; INVENTARIO-PELA-REGRA
2243 TIPO-NA-FONTE
2245 RAZAO-DA-SOBRA
2286 DIA-DA-BATIDA-JUIZ-UNICO; MOTOR-LE-O-TURNO
2296 BO-[nome]-0611-V2
2317 ORACULO-E6-43-DEFEITOS; MOTOR-LE-O-TURNO-DIA-DO-PAR
2320 N4-CONTRATO-V2
2323 E4D-CONTRATO-ROTA-B
2326 CUSTO-DE-COORDENACAO
2346 SELOS-DE-HOST-VERMELHOS-NO-MAIN; SELOS-DE-HOST-SALDO-M10
2347 FAXINA-E-N4
2362 E4C-F5-82-FALTA
2365 DESLIGADO-PORTA-DO-CHAMADO
2369 INVENTARIO-PELA-REGRA; INVENTARIO-GERADOR
2404 INVENTARIO-PELA-REGRA
2413 E4D-PROJECAO-UM-ESCRITOR; E4D-CONTRATO-ROTA-B
2415 E4D-PROJECAO-UM-ESCRITOR
2425 E4C-F5-INSTANTE
2448 CUSTO-DE-COORDENACAO; PISTA3-NA-ESTEIRA; CRON-15-FIM-0512-1100
2454 AGENTE-NO-MODELO-V5; CODEX-FAZ-TUDO-WRAPPER-2
2457 E4D-PROJECAO-UM-ESCRITOR
2458 E4D-PROJECAO-UM-ESCRITOR
2459 E4D-PROJECAO-UM-ESCRITOR
2460 E4D-PROJECAO-UM-ESCRITOR
2489 ESPURIA-TELA-C11-FILA
2502 E3-RESTO-R3; E4C-F1-NOVA-JUIZ-RESPONDIDA
2521 APOSENTA-ORACULO-1112-1645
2533 COMPETENCIA-PAGA-UM-JUIZ
2543 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST
2577 CLASSE-D/LU2-07
2582 INTERMITENTE-CONVOCACAO-CADASTRO; O10-TROCA-DE-PLANTAO-ENTRA
2616 FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
2648 BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS
2653 E3-RESTO-R3-MATRIZ
2658 E3-RESTO-R2
2659 E3-POUSA-O-VERDE; E3-RESTO-R3 [nao verificado]
2663 PISTA2-JA; ROTA-PISTA-PRIMEIRO; PISTA-CERTIFICA-POUSO [nao verificado]
2670 UI-ANEXO-AUSENCIA; O30; O30-F3-CONSTRUIR; HJ-058
2682 RAIZ-DA-DISPUTA
2684 GRADE-MESTRA
2685 GABARITO-FABLE-VIRA-SOMBRA
2712 GRADE-MESTRA
2740 F5-CONTRATO-V2
2775 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2778 ESMERIL-V2
2787 FERIADO-POR-POSTO
2817 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2819 E4CAL-L1-P1
2826 BACKFILL-UNICO
2838 SUITE-POR-IMPACTO [nao verificado]
2849 TIPO-ATA-12-CHAVES-A
2859 EV-NA-BRECHA-1611; R1-SEM-DONO-2611
2862 APOSENTA-ORACULO-1112-1645
2866 O48; O252; O254; O257
2867 PORTAO-FATURAMENTO-RESTO
2870 MIUDOS-REABRE-O-ITEM-3
"""


# app/docs/BACKLOG.md:2205-2206
# Sucessoras expressamente identificadas por x_1.
SUBSTITUIDAS = {
    (2205, "SIMPLIFICA-2211-1040"):
        "SIMPLIFICA-V2-2211-1202",
    (2206, "SIMPLIFICA-V2-2211-1202"):
        "SIMPLIFICA-V3-2211-1726",
}


# Cada entrada exige simultaneamente os textos da prova
# e os textos caracteristicos da linha historica.
#
# 2465: app/docs/BACKLOG.md:2465
# 2724: app/docs/BACKLOG.md:2296,2724; app/api/views.py:734
# 2914: app/docs/BACKLOG.md:2914
DESEMPATES = {
    (2465, "E4C-F5-FILA-OPUS"): (
        ("Iterator", "Casefold"),
        ("3 fontes de respondida", "iterator", "casefold"),
    ),
    (2724, "BUG-PLANTIO-NOTURNO-MAIS-1"): (
        ("app/api/views.py:739",
         "migrar_data_evento_dia_do_turno.py:445"),
        ("COMPLEMENTO de FIO-E0-V4-E1-ENTRADAS",
         "itens 13/14"),
    ),
    (2914, "DECLARADO-X-GRAVADO"): (
        ("14 pares de 13 colaboradores", "guarda de 60 min"),
        ("14 plantadas/13 pessoas", "janela 60"),
    ),
}


def exige_entrada(condicao, mensagem):
    if not condicao:
        raise ErroEntrada(mensagem)


def exige_conferencia(condicao, mensagem):
    if not condicao:
        raise ErroConferencia(mensagem)


def le_vereditos(caminho):
    registros = []

    for n, linha in enumerate(
        caminho.read_text(encoding="utf-8").splitlines(), 1
    ):
        if not re.match(r"^\s*\d+\s*\|", linha):
            continue

        partes = linha.strip().split(" | ", 5)

        exige_entrada(
            len(partes) == 6,
            f"x_1:{n}: formato invalido",
        )

        numero, obra, balde, dinheiro, fonte, prova = (
            campo.strip() for campo in partes
        )

        exige_entrada(
            numero.isdecimal() and bool(obra),
            f"x_1:{n}: identificacao invalida",
        )

        exige_entrada(
            balde in ESPERADO,
            f"x_1:{n}: balde invalido",
        )

        registros.append(
            Veredito(int(numero), obra, balde, dinheiro, fonte, prova)
        )

    contagem = Counter(v.balde for v in registros)
    print("BALDES X_1", dict(contagem))

    exige_entrada(
        contagem == Counter(ESPERADO),
        f"Universo divergente: {dict(contagem)}",
    )

    return registros


def assinatura(st):
    return (
        st.st_dev,
        st.st_ino,
        st.st_size,
        st.st_mtime_ns,
        st.st_ctime_ns,
        st.st_mode,
        st.st_uid,
        st.st_gid,
    )


def foto():
    antes = os.lstat(BACKLOG)

    exige_entrada(
        stat.S_ISREG(antes.st_mode),
        "BACKLOG nao e arquivo regular",
    )

    with BACKLOG.open("rb") as arquivo:
        aberto = os.fstat(arquivo.fileno())
        bruto = arquivo.read()
        depois = os.fstat(arquivo.fileno())

    exige_entrada(
        assinatura(antes)
        == assinatura(aberto)
        == assinatura(depois)
        == assinatura(os.lstat(BACKLOG)),
        "BACKLOG mudou durante a leitura",
    )

    return bruto, antes


def marcador_unico(linhas, marcador):
    casas = [
        i for i, linha in enumerate(linhas)
        if linha.rstrip("\r\n") == marcador
    ]

    exige_entrada(
        len(casas) == 1,
        f"Marcador ambiguo ou ausente: {marcador}",
    )

    return casas[0]


def limites(linhas):
    comeco = marcador_unico(linhas, H.MARCA_OBRAS)
    inicio = marcador_unico(linhas, CABECALHO)
    fim = marcador_unico(linhas, FIM)

    exige_entrada(
        comeco < inicio < fim,
        "Marcadores OBRAS fora de ordem",
    )

    return comeco + 1, inicio + 1, fim


def id_da_linha(linha):
    return linha.split("|")[1].strip()


def indexa(linhas, inicio, fim):
    indice = defaultdict(list)

    for i in range(inicio, fim):
        linha = linhas[i]

        if not linha.startswith("|"):
            continue

        oid = id_da_linha(linha)

        if oid in {"", "#", "id", "ID"}:
            continue

        if re.fullmatch(r":?-+:?", oid):
            continue

        indice[oid].append(i)

    return indice


def candidatas(oid, indice):
    if "[nome]" not in oid:
        return list(indice.get(oid, []))

    padrao = re.compile(
        re.escape(oid).replace(
            re.escape("[nome]"), r".+?"
        )
    )

    return [
        i
        for candidato, posicoes in indice.items()
        if padrao.fullmatch(candidato)
        for i in posicoes
    ]


def todas_as_candidatas(v, indice):
    casas = candidatas(v.obra, indice)

    # Autoriza exclusivamente os dois sufixos conferidos.
    # O ID original da celula permanece intacto.
    sucessora = SUBSTITUIDAS.get((v.numero, v.obra))

    if (
        sucessora
        and v.balde == "ABSORVIDA"
        and H._casa_id_inteiro(sucessora, v.prova)
    ):
        completo = f"{v.obra} (SUBSTITUIDO por {sucessora})"
        casas.extend(indice.get(completo, []))

    return sorted(set(casas))


def contem_todos(texto, trechos):
    texto = texto.casefold()
    return all(t.casefold() in texto for t in trechos)


def posicao_corroborada(numero, i, ancoras):
    # O numero historico e apenas corroboracao.
    # Quando houve deslocamento, exige as duas ancoras
    # univocas mais proximas, uma de cada lado.
    if i + 1 == numero:
        return True

    anteriores = [n for n in ancoras if n < numero]
    posteriores = [n for n in ancoras if n > numero]

    if not anteriores or not posteriores:
        return False

    anterior = max(anteriores)
    posterior = min(posteriores)

    deslocamento = i + 1 - numero

    return (
        ancoras[anterior] + 1 - anterior
        == deslocamento
        == ancoras[posterior] + 1 - posterior
    )


def resolve_repetida(v, casas, linhas, ancoras):
    regra = DESEMPATES.get((v.numero, v.obra))

    if regra is None:
        return None

    prova_esperada, texto_esperado = regra

    if not contem_todos(v.prova, prova_esperada):
        return None

    if v.numero == 2724:
        # O BO identifica expressamente os itens 13+14.
        # app/docs/BACKLOG.md:2296
        if not any(
            "itens 13+14 = BUG-PLANTIO-NOTURNO-MAIS-1" in ln
            for ln in linhas
        ):
            return None

    textuais = [
        i for i in casas
        if contem_todos(linhas[i], texto_esperado)
    ]

    if len(textuais) != 1:
        return None

    i = textuais[0]

    if not posicao_corroborada(v.numero, i, ancoras):
        return None

    return i


def localiza_ausente(v, linhas, indice_total, permitido):
    casas = set(candidatas(v.obra, indice_total))

    for oid, posicoes in indice_total.items():
        if "[nome]" not in v.obra and H._casa_id_inteiro(v.obra, oid):
            casas.update(posicoes)

    locais = []

    for i in sorted(casas):
        secao = "(sem cabecalho)"

        for linha in reversed(linhas[:i]):
            if linha.startswith("#"):
                secao = linha.strip()
                break

        motivo = (
            "ID ou variante sem prova suficiente"
            if i in permitido
            else "FORA DA TABELA AUTORIZADA"
        )
        locais.append(
            f"BACKLOG:{i + 1} {secao} [{motivo}]"
        )

    return locais


def casa_vereditos(
    registros, linhas, indice, indice_total, permitido
):
    casas = [
        todas_as_candidatas(v, indice)
        for v in registros
    ]

    numeros = Counter(v.numero for v in registros)
    ids_x1 = Counter(v.obra for v in registros)
    referencias = Counter(i for lista in casas for i in lista)

    # As DIVIDA reservam inclusive suas candidatas ambiguas.
    reservadas = {
        i
        for v, lista in zip(registros, casas)
        if v.balde == "DIVIDA"
        for i in lista
    }

    ancoras = {
        v.numero: lista[0]
        for v, lista in zip(registros, casas)
        if len(lista) == 1
        and numeros[v.numero] == 1
        and ids_x1[v.obra] == 1
        and referencias[lista[0]] == 1
        and id_da_linha(linhas[lista[0]]) == v.obra
    }

    casadas = {}
    fora = {}

    for k, (v, lista) in enumerate(zip(registros, casas)):
        if not lista:
            motivo = localiza_ausente(
                v, linhas, indice_total, permitido
            )
            fora[k] = ("AUSENTE", motivo)
            continue

        # Um ID raspado precisa ter uma unica candidata.
        if "[nome]" in v.obra and len(lista) != 1:
            fora[k] = (
                "REPETIDA_RASPADA",
                [i + 1 for i in lista],
            )
            continue

        # Dois vereditos com o mesmo numero historico
        # exigem esclarecimento no proprio x_1.
        if numeros[v.numero] != 1:
            fora[k] = (
                "NUMERO_X1_REPETIDO",
                [i + 1 for i in lista],
            )
            continue

        ambiguo = (
            len(lista) > 1
            or ids_x1[v.obra] > 1
            or any(referencias[i] > 1 for i in lista)
            or (v.numero, v.obra) in DESEMPATES
        )

        if ambiguo:
            i = resolve_repetida(v, lista, linhas, ancoras)

            if i is None:
                fora[k] = (
                    "REPETIDA_SEM_DESEMPATE",
                    [j + 1 for j in lista],
                )
                continue
        else:
            i = lista[0]

        casadas[k] = i

    # Uma linha por veredito e um veredito por linha.
    contagem = Counter(casadas.values())

    incertas = {
        i
        for k in fora
        for i in casas[k]
    }

    for k, i in list(casadas.items()):
        if contagem[i] > 1 or i in incertas:
            fora[k] = ("COLISAO_VEREDITOS", [i + 1])
            del casadas[k]

    return casadas, fora, reservadas


def protegidas(texto):
    topos = re.findall(
        r"<!--\s*ORDEM-VIVA-TOPO:\s*([^\r\n]+?)\s*-->",
        texto,
    )

    exige_entrada(
        len(topos) == 1,
        "ORDEM-VIVA-TOPO ambiguo ou ausente",
    )

    topo = topos[0].strip()

    # Considera a RAIAS que corresponde ao ponteiro vigente.
    raias = re.findall(
        r"<!--\s*RAIAS[ \t]+"
        + re.escape(topo)
        + r"[ \t]*:[ \t]*(.*?)-->",
        texto,
        flags=re.S,
    )

    exige_entrada(
        len(raias) == 1,
        "RAIAS vigente ambigua ou ausente",
    )

    ids = {topo}

    for parte in raias[0].strip().split(";"):
        nome, separador, itens = parte.partition("=")

        exige_entrada(
            bool(separador and nome.strip()),
            "RAIAS malformada",
        )

        ids.update(
            x.strip() for x in itens.split(",")
            if x.strip()
        )

    return ids


def esta_protegida(nomes, ids_vivos):
    return any(
        H._casa_id_inteiro(nome, vivo)
        or H._casa_id_inteiro(vivo, nome)
        for nome in nomes
        for vivo in ids_vivos
    )


def mapa_donos():
    resultado = {}

    for linha in DONOS_X1.strip().splitlines():
        numero, nomes = linha.split(" ", 1)
        resultado[int(numero)] = [
            nome.strip() for

[truncado em 20000 de 37979 caracteres]

## 18/12 18:55 · sessao 32a9f89b6ab4 · REGISTRO-LIMPO-1812-1830 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir forma E e ajustar o PRONTO | onde: app/docs/LEIS.md:137

**A. Números e referências**

- 592 = 178 + 110 + 33 + 229 + 42. Os 363 arquiváveis e as 74 dívidas de dinheiro fecham aritmeticamente com x_3. Classificação individual e execução do consolidador [nao verificado].
- 242 PENDENTES confirmados na cópia: 108 tela, 123 portas, 11 feriado/prazo. `app/core/juizes.py:387,494,770,1073`.
- A divisão 105/26/111 fecha aritmeticamente. Validade semântica integral [nao verificado].

**B. Escopo**

- **ARQUIVO:** x_2 E encolhe justificadamente o aval. Existe exceção concreta entre os 363: ORFAS-VOLTOU, classificada SEM PROVA em x_3, foi reaberta em 18/12. `app/docs/BACKLOG.md:2247`, `app/docs/CORTES.md:745`. Os números da reabertura em produção [nao verificado].
- **PENEIRA:** A, B, C e as regras finais de x_6 corrigem as divergências anteriores. Exigem causa, FP/FN zero, quarta pergunta e destino conforme L-099. A repetição na competência anterior deve usar o mesmo filtro, sem ajuste nem identificador pessoal. Exportada entregue exige também lista ao DP. `app/docs/CORTES.md:724`, `app/docs/LEIS.md:124,160`, `app/docs/PROMPTS.md:3906`.
- **O31:** a interpretação sobre o construtor da baixa cabe no aval. A proibição está no pedaço 2. A emenda vigente da L-126 permite ao Codex escrever `core/juizes.py`, pelo rito normal. `app/docs/LEIS.md:149`, `bin/codex_pergunta.sh:274`.

**C. Leis e divergências restantes**

- **L-109:** E continua divergente. O teto de 300 caracteres foi respeitado, mas transferir o histórico integral para a descrição contraria a determinação de que a história mora no RELATO. A correção é preservar o texto no destino previsto pela lei, com ponteiro. `app/docs/LEIS.md:137`.
- **L-118:** D e a correção 2 acertam o rito. Os 26 são candidatos à baixa. Cada saída exige condição escrita em corte, medição literal na frota não vazia, contador com teste que morde e reversão registrada. TELA-55 continua expressamente pendente. Encontrar smoke por correspondência textual tampouco prova clique. `app/docs/LEIS.md:141`, `app/core/juizes.py:898-900`, `app/core/portas_da_tela.py:101-106,151`.

**Fonte única:** os três registros existem. O INVENTARIO-GERADOR consome a GRADE-MESTRA.json, e o gerador do BACKLOG deriva os sítios de PENDENTES e preserva OBRAS. A correção F confere. Contudo, a GRADE da cópia ainda contém 469 obras, enquanto o BACKLOG registra a conciliação para 236. `app/docs/GRADE-MESTRA.md:2-23`, `app/docs/BACKLOG.md:2366`, `bin/gerar_inventario.py:698-719`, `bin/gerar_backlog.py:63-100,119-148`.

A fonte dos três em conjunto ainda é decisão do contrato. Já existe corte definindo o JSON como fonte da própria GRADE. `app/docs/PROMPTS.md:3495`, `app/docs/LEIS.md:59-65`.

**D. PRONTO verificável**

- Arquivo: contar marcas, exceções e preservação integral, respeitando L-109. `bin/hook_stop_fila1.py:157-177`, `app/docs/LEIS.md:137`.
- Peneira: 229 destinos contabilizados, medidas pela função real e provas conforme estratificação. Impactos em produção [nao verificado]. `app/docs/CORTES.md:717,724`.
- O31: conferir as 111 conclusões e cada baixa por arquivo/impressão, com as quatro provas da L-118. Saldo incompleto deve permanecer explícito. `app/core/registro_baixa.py:84-104`, `app/docs/LEIS.md:141`.
- Fonte única: contrato apresentado ao chat, conforme x_1. Entrega futura [nao verificado].

perguntas de lei: 0

## 18/12 18:55 · sessao 2676e5a1a425 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

Corrigida a fixture do R9 com escala noturna 19:00–07:00, vínculo vigente e geração regular das duas células. As asserções originais foram preservadas. [Teste R9](ponto/tests/test_envio_justificativa_unico.py:319)

O [r.md](/home/ronald/wt-codex-app-mensagens-msg-0-185200/app/r.md) contém a cadeia causal e o mutante `r9_dia_da_saida`, que desloca a justificativa para 21/11 e deve provocar falha na busca da pendente de 20/11.

O `git apply --check` retornou 0. [r.md:40](/home/ronald/wt-codex-app-mensagens-msg-0-185200/app/r.md:40)

Resultado do R9, suíte e morte do mutante [nao verificado]. [nao verificado]

## 18/12 18:52 · sessao b9d6bb3dd985 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: achado | bloqueia 8 | fila 5 | proximo: corrigir e reconferir a guarda antes de aplicar | onde: x_2_ato5.py:19

**O x_2 literal falha antes de remover qualquer copia.** Os oito bloqueios abaixo consideram os caminhos que ficariam acessiveis depois de corrigidos os erros de entrada. [x_2_ato5.py:19]

### 1. Perda de dados e cobertura da guarda

- **B1 — Falha de status permite apagar sem patch.** `sujeira()` devolve `None` quando Git falha. Na ultima consulta, `if sj` trata `None` como copia limpa e segue para `remove --force`. [x_2_ato5.py:108,232–240]
- **B2 — Janela de corrida.** Uma alteracao rastreada, novo arquivo, commit ou processo pode surgir depois da conferencia e antes da remocao forcada. O `flock` protege somente contra participantes que respeitam esse mesmo lock. [x_2_ato5.py:214,221–240] [nao verificado]
- **B3 — Perda de alteracao no indice.** Considere `git rm --cached arquivo`, mantendo o arquivo identico ao HEAD no disco. O indice temporario recebe novamente o caminho por `add -N`. O diff contra HEAD pode ficar vazio e o diff do indice real e descartado quando nao existe alteracao unstaged. Perde-se a exclusao staged. [x_2_ato5.py:145–150]
- **B4 — Submodulos.** O patch do repositorio principal pode representar o gitlink sem guardar alteracoes internas do submodulo. O script nao faz resgate recursivo antes do `remove --force`. [x_2_ato5.py:107,126,146,240]
- **B5 — Inventario incompleto.** Um link simbolico para diretorio dentro de diretorio ignorado pode aparecer em `ds` e nunca ser listado. Alem disso, `os.walk` pode omitir diretorios por erro de leitura. Arquivos novos `.pyc` dentro de `__pycache__` tambem sao excluidos da guarda. [x_2_ato5.py:113–118,138–142]

A politica de perda deliberada funciona assim.

| Arquivo | Guarda |
|---|---|
| Novo ate 5 MiB | Lista e tentativa de inclusao no diff. [x_2_ato5.py:135,145] |
| Novo acima de 5 MiB | Nome e tamanho. [x_2_ato5.py:131–135] |
| Ignorado comum | Nome e tamanho, sujeito a B5. [x_2_ato5.py:136–142] |
| Cache autorizado | Excluido da guarda. [x_2_ato5.py:6,114] |

O aval exige diff e lista dos novos. A perda deliberada dos respectivos conteudos acima do teto e dos ignorados comuns e compativel com essa guarda, desde que o inventario esteja completo. [x_1_aval.txt:1]

### 2. Aplicabilidade do patch

**F1 — Conferencia insuficiente.**

- O corpo do patch e conferido com `git apply --check --cached` sobre um indice temporario carregado com HEAD. Isso verifica sua aplicabilidade naquele indice. [x_2_ato5.py:147–148]
- O arquivo final com cabecalho e o patch do indice nao passam por essa mesma conferencia. Tambem nao ha comparacao entre a arvore resultante da aplicacao e o estado original. [x_2_ato5.py:146–150,235–237]
- O `git apply` normalmente aceita comentarios anteriores ao primeiro diff. Um arquivo contendo somente cabecalho, porem, pode ser recusado por ausencia de diff. O comportamento na versao instalada e [nao verificado].

### 3. Isolamento do indice

`i1` recebe uma copia do indice real. `add -N` opera em `i1`, enquanto `read-tree` e `apply --check` operam em `i2`, mediante `GIT_INDEX_FILE`. Os comandos normais de conferencia usam `GIT_OPTIONAL_LOCKS=0`. Nao identifiquei escrita intencional no indice real nesse caminho. [x_2_ato5.py:7,121–125,143–149]

As refs e os arquivos de guarda sao gravados antes da remocao. A localizacao destes depende de `AQUI`, calculado a partir da localizacao do script. A correspondencia com o diretorio exigido pelo aval e [nao verificado]. [x_2_ato5.py:5,151–158,226–240]

### 4. Refs

**B6 — Cobertura incompleta de commits.** [nao verificado]

- HEAD e ORIG_HEAD sao considerados, juntamente com os SHAs devolvidos pelo reflog de HEAD. `merge-base --independent` elimina ancestrais redundantes, que permanecem alcancaveis pelas pontas preservadas. [x_2_ato5.py:91–104]
- A leitura do reflog por `%H` nao garante capturar o SHA antigo da entrada mais antiga remanescente. Tambem nao enumera outros reflogs locais da worktree. [x_2_ato5.py:93–96]
- Duas pontas independentes com os mesmos 12 caracteres iniciais recebem a mesma chave no dicionario. Uma sobrescreve a outra silenciosamente. [x_2_ato5.py:223–225]

Os nomes adicionais sao irmaos da ref principal, evitando o conflito direto entre ela e seus sufixos. Contudo, nao existe validacao previa com `check-ref-format`, nem conferencia de conflitos de namespace para todas as refs. Uma falha de criacao interrompe a operacao, conforme B8. [x_2_ato5.py:190–191,223–231]

A validade dos nomes concretos e [nao verificado].

### 5. Excecoes do aval

**B7 — Processo vivo e voo podem escapar.**

- Processos ancestrais do limpador sao excluidos, mesmo que estejam dentro da copia. Falhas de leitura de `cmdline` tambem descartam o processo inteiro da verificacao. [x_2_ato5.py:26–30,38–41]
- Construtor ou suite iniciado por outro mecanismo, sem nome da obra no `cmdline` ou ambiente, pode escapar. [x_2_ato5.py:71–90] [nao verificado]
- Um lancador antigo, com mais de 24 horas, deixa de proteger a obra pelo criterio de ausencia de RC. Qualquer `*.rc` no mesmo diretorio tambem desativa esse criterio, ainda que pertença a outra execucao. [x_2_ato5.py:79–84]

**F2 — Vetos excedentes.** Uma copia citada por lancador recente ja concluido, uma obra com lancador abandonado sem RC ou uma copia montada por conteiner parado pode ficar mesmo sem processo vivo ou suite em voo. [x_2_ato5.py:58–64,82–90] [nao verificado]

Quais copias concretas cairiam nesses casos e [nao verificado].

### 6. Erros, parada parcial e repeticao

**F3 — Erros impeditivos de entrada.**

- `[nome]=re.compile(...)` tenta desempacotar um objeto `re.Pattern`, causando `TypeError`. Alem disso, `[nome].match(...)` tenta chamar `match` em uma lista. [x_2_ato5.py:19,57]
- `confere()` sobrescreve o parametro `v` com a saida de `rev-parse`. Depois entrega essa lista a `voo()`, que espera tres valores. No caminho normal, o `split('\n')` produz quatro elementos, causando `ValueError`. [x_2_ato5.py:87,174–186]

**B8 — Parada parcial e retomada incompleta.** Depois dos reparos de entrada, permanecem caminhos de interrupcao durante o lote.

- `docker inspect` com saida vazia ou invalida causa excecao em `json.loads`. [x_2_ato5.py:58,218]
- `soltos()` pode devolver `None` na segunda consulta, causando `TypeError` na iteracao. A segunda consulta de sujeira durante a conferencia do patch tambem pode devolver `None` e causar excecao. [x_2_ato5.py:94–104,223–224,237–238]
- Falha em criacao de ref, abertura do diretorio ou remocao pode interromper o lote depois de efeitos anteriores. [x_2_ato5.py:213,226–231,240–242]
- A repeticao pula caminhos ausentes, inclusive quando ficou registro residual da worktree. A verificacao do registro tambem ignora o codigo de retorno de Git. [x_2_ato5.py:20–25,198,241]

A repeticao reaproveita refs corretas e conserva patches anteriores divergentes mediante sufixos. Isso ajuda na retomada, mas nao recupera dados ja perdidos nem garante reconciliacao de uma remocao parcial. [x_2_ato5.py:151–158,227–242]

**F4 — RELATO ausente.** O script imprime totais ao final. A gravacao da linha no RELATO exigida pelo aval e [nao verificado]. [x_2_ato5.py:245; x_1_aval.txt:1]

### 7. Afrouxamento em relacao ao x_3

**F5 — Guardas anteriores retiradas sem autorizacao expressa.**

| Guarda anterior | Mudanca |
|---|---|
| Minimo de 10 copias e 1 GiB | Retirado. [x_3_ato4.py:120; x_2_ato5.py:208–209] |
| Lote publicado integralmente elegivel | Agora pode sair apenas um subconjunto. [x_3_ato4.py:122; x_2_ato5.py:207–211] | [nao verificado]
| Excecao de `__pycache__` limitada a ignorados | Estendida aos novos. [x_3_ato4.py:99–104; x_2_ato5.py:113–118] |
| Remocao comum | Substituida por remocao forcada, perdendo a ultima barreira contra sujeira superveniente. [x_3_ato4.py:136; x_2_ato5.py:240] |

O aval permite remover copias sujas desde que a guarda seja realizada antes de cada remocao. A autorizacao expressa para retirar o piso e a conferencia integral do lote e [nao verificado]. [x_1_aval.txt:1]

## 18/12 18:37 · sessao dd3d3cc269c1 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir o vínculo de escala da fixture R9 e repetir o controle | onde: app/ponto/tests/test_envio_justificativa_unico.py:319

## 1. Cadeia completa da execução

1. **A porta web identifica corretamente o dia do início.** `abrir_justificativa` chama `_abrir_justificativa_fluxo`, que encaminha o PK da entrada e a saída informada para `enviar_justificativa_colaborador`. O serviço encontra o turno aberto pelo PK e adota seu `data_turno`, 20/11. A cobrança é selecionada pela data da célula vinculada.  
   `app/ponto/views.py:1575-1589`, `app/ponto/views.py:1618-1642`, `app/ponto/services/justificativa.py:76-90`, `app/chamados/juizes.py:103-104`.

2. **A justificativa é inicialmente criada pendente.** Seu `post_save` chama `_cartorio_post_save_justificativa`, que executa `_julgar_dias` e chega a `julgar_celula` ainda durante o envio.  
   `app/ponto/services/justificativa.py:163-172`, `app/ponto/signals.py:197-204`, `app/ponto/signals.py:97-114`.

3. **`classificar_dia` determina o novo veredito.** O ramo exato é o de `PREVISTO_COM_DIA_INDEFINIDO`, com estas condições simultâneas:

   - célula de trabalho sem vínculo válido;
   - zero minutos previstos;
   - data civil passada;
   - dia igual ou posterior à adesão;
   - nenhuma cobrança com fio vivo;
   - nenhuma cobertura integral aprovada.

   `app/ponto/supra_juiz.py:211-224`, `app/ponto/supra_juiz.py:505-507`. O mapeamento desse código produz `indefinida`. `app/escala/models.py:1773-1789`.

4. **O próprio cartório encerra o chamado.** `_protesta` retorna falso porque a ata recém-calculada tem `tipo_dia='folga'`, mesmo com `CelulaDia.trabalha=True`. O chamado entra em `_cand_porm` e passa por `transicionar_com_pauta(... ato=x.reconciliar)`.  
   `app/ponto/services/cartorio.py:1713-1714`, `app/chamados/juizes.py:507-522`, `app/ponto/services/cartorio.py:1828-1851`.

   Para `turno_aberto`, `premissa_regularizada` consulta `_celula_furada`. Esta encontra a ata de folga, recua para 19/11 e, como a fixture não possui célula nessa data, considera regularizada a premissa. `reconciliar` grava o encerramento.  
   `app/chamados/models.py:1381-1402`, `app/chamados/juizes.py:555-568`, `app/chamados/models.py:695-710`.

5. **`rejeitar_justificativas_dos_chamados` rejeita a pendente.** Ela já pertence ao chamado por `chamado_origem`. Após o sucesso do fechamento e a verificação das retenções, `_gravar_rejeicao` grava `status='rejeitada'` e acrescenta exatamente o motivo observado em x_1.  
   `app/ponto/services/cartorio.py:1856-1859`, `app/ponto/services/cartorio.py:44`, `app/ponto/services/justificativa.py:454-467`, `app/ponto/services/justificativa.py:555-572`, `app/ponto/services/justificativa.py:474-487`.

**A ordem é importante.** O veredito é calculado e disponibilizado em memória antes do fechamento. O gate consulta a ata desse julgamento. A gravação definitiva de `indefinida` ocorre pela operação `lavrar_veredito`, seguida de `carimbar`.  
`app/ponto/services/cartorio.py:1785-1789`, `app/chamados/juizes.py:477-491`, `app/ponto/services/cartorio.py:2183-2214`, `app/ponto/portas/celula.py:1724-1732`.

## 2. Por que a entrada de 19:00 vira órfã

Falta **o vínculo `EscalaColaborador` vigente no dia, associado a um `TipoEscala` válido**. A fixture cria o colaborador e fabrica células com `trabalha=True`, sem esse cadastro.  
`app/ponto/tests/test_envio_justificativa_unico.py:34-59`.

A grade procura o vínculo e, encontrando `None`, pula a montagem dos marcos antes mesmo de consultar o DNA. Produz folga, zero minutos previstos e devolve a entrada não consumida como órfã. Isso explica as quatro variantes de x_1, inclusive aquelas com DNA preenchido.  
`app/escala/utils.py:1746-1755`, `app/escala/utils.py:1923-1946`, `app/escala/utils.py:1961-1983`.

O pareador de turnos admite uma entrada sem saída mesmo sem escala. Por isso a porta consegue selecionar o turno aberto enquanto a grade registra a mesma entrada como órfã.  
`app/ponto/turnos.py:319-331`, `app/ponto/turnos.py:1917-1933`.

A prova mais direta da incoerência da fixture está no próprio produtor de células. `montar_dna(None, data, True)` levanta `ValueError`. A geração regular grava vínculo gerador e DNA correspondente.  
`app/ponto/management/commands/gerar_celulas.py:73-113`, `app/ponto/portas/celula.py:1453-1473`.

## 3. Pode acontecer em produção?

**Com vínculo vigente, célula e previsão coerentes, o mesmo ramo de `indefinida` é impossível.** `_insumos_do_vinculo` devolve `sem_vinculo_em_dia_de_trabalho=False`.  
`app/ponto/supra_juiz.py:217-224`.

Com registros completos, porém incoerentes entre si, existe um estado capaz de reproduzi-lo:

- célula de trabalho apontando para uma geradora fora da vigência, mesmo existindo outro vínculo vigente;
- entrada sem saída, em dia passado;
- chamado preexistente vivo, sem fio impeditivo e sem cobertura integral;
- véspera sem furo.

`app/escala/alimentacao.py:281-298`, `app/ponto/supra_juiz.py:505-507`, `app/ponto/services/cartorio.py:1836-1859`, `app/chamados/juizes.py:562-568`.

Uma folga genuína também pode produzir o mesmo ramo de fechamento e rejeição de uma cobrança preexistente, desde que passe pelas guardas indicadas. Nesse caso, o código de falta de vínculo que produz `indefinida` não dispara.  
`app/chamados/juizes.py:507-522`, `app/ponto/supra_juiz.py:224`, `app/ponto/services/cartorio.py:1843-1859`.

Ocorrência efetiva em produção [nao verificado].

## 4. Responsabilidade e ajuste mínimo

**FIXTURE.** A causa material está demonstrada pela ausência de vínculo e pela fabricação de uma célula que o produtor regular recusaria.  
`app/ponto/tests/test_envio_justificativa_unico.py:34-59`, `app/ponto/management/commands/gerar_celulas.py:80-84`.

Ajuste local ao R9:

- Criar uma escala noturna 19:00–07:00 e um vínculo vigente que preveja trabalho em `DIA`.
- Gerar as células pela rotina regular, com `escala_geradora` e DNA. Um ciclo semanal que preveja ambos os dias permite conservar também a segunda cobrança como controle legítimo.
- Preservar integralmente as asserções do R9, inclusive a justificativa pendente vinculada ao chamado do dia inicial.

`app/ponto/portas/celula.py:1415-1473`, `app/escala/models.py:966-970`, `app/ponto/tests/test_envio_justificativa_unico.py:319-331`.

Resultado verde após a correção [nao verificado]. A atribuição histórica entre produto anterior e diff da obra também permanece [nao verificado], pois a cópia não disponibiliza histórico Git. [nao verificado]

## 5. Destino da saída informada

**É gravada na justificativa antes do julgamento**, como `saida_informada=21/11/2026 07:00`, mantendo `data_turno=20/11/2026`. A saída efetiva como `Batida` somente seria materializada na aprovação pelo DP.  
`app/ponto/views.py:1625-1642`, `app/ponto/services/justificativa.py:85-86`, `app/ponto/services/justificativa.py:163-172`, `app/ponto/services/justificativa.py:353-382`.

O cartório recebe as batidas apuráveis e as justificativas aprovadas como insumos. Portanto, a saída proposta ainda pendente não completa o turno durante esse julgamento.  
`app/ponto/services/cartorio.py:1365-1376`, `app/ponto/services/efeito_ausencia.py:40-45`.

Nota de leitura: os recortes `app/chamados/juizes.py:1568-1723` e `app/ponto/supra_juiz.py:345-485` excederam o limite solicitado. Nenhum arquivo foi alterado.

## 18/12 18:36 · sessao b34e8ab3190c · - · - · origem=Ronald (tmux)

**Causa material — FIXTURE.** `PortasEnvio.setUp` cria colaborador sem vínculo de escala, e `cobranca` fabrica célula de trabalho sem geradora e sem DNA (`app/ponto/tests/test_envio_justificativa_unico.py:34-59`). O produtor real recusa expressamente `montar_dna(None, data, True)` (`app/ponto/management/commands/gerar_celulas.py:73-84`).

- A grade exige vínculo válido antes de consultar os marcos do DNA. Sem vínculo, produz folga, minutos previstos zero e a entrada órfã (`app/escala/utils.py:1746-1767,1923-1946,1961-1983`).
- A correção localizada no R9 pode criar escala semanal noturna para sexta e sábado, `tipo_base='turno_partido'`, vínculo vigente e `trabalha_em_feriado=True`. Gerar ambas as células pelo produtor real antes das duas cobranças preserva a disputa entre datas e todas as asserções originais (`app/escala/models.py:362-375,966-970,1515-1527`; `app/ponto/portas/celula.py:1460-1471`; `app/ponto/tests/test_envio_justificativa_unico.py:319-331`).
- Com cadastro válido e saída faltante, o chamado protesta, fica fora do fechamento por marco e a pendência subsiste (`app/ponto/services/cartorio.py:1713-1741,1828-1858`; `app/ponto/supra_juiz.py:489-501`). Execução da fixture corrigida [nao verificado].
- Cadastro preenchido porém inconsistente também pode provocar o ramo original. A geradora fora da vigência devolve vínculo `None`, mesmo com outro vínculo vigente (`app/escala/alimentacao.py:281-298`). O caso é especificado pelo teste `test_RED_geradora_fora_da_vigencia_e_cadastro_nao_furo` (`app/ponto/tests/test_fnd_pergunta_a_juiza.py:54-76`). Ocorrência em produção pela porta web [nao verificado].
- A atribuição histórica da regra ao diff ou ao produto anterior [nao verificado]. A cópia não disponibiliza histórico Git consultável [nao verificado].

## 18/12 18:36 · sessao 2713136f96ec · - · - · origem=Ronald (tmux)

**Causa da sonda: FIXTURE.** O cadastro criado pelo teste deixa a célula de trabalho sem vínculo válido. O classificador acusa `PREVISTO_COM_DIA_INDEFINIDO` mesmo sem minutos previstos e com turno ainda aberto, conforme `app/ponto/supra_juiz.py:211-224,505-507`.

- `_protesta` considera a ata de folga suficiente para retirar o protesto do chamado. `app/ponto/services/cartorio.py:1713-1714`; `app/chamados/juizes.py:507-522`.
- O fecho imediato `_porm` acontece antes da lavra definitiva, quando não há fio vivo nem outras guardas impeditivas. `app/ponto/services/cartorio.py:1828-1859`.
- Para `turno_aberto`, a premissa consulta a célula da véspera quando a ata indica folga. A ausência dessa célula resulta em premissa regularizada. `app/chamados/models.py:1381-1402`; `app/chamados/juizes.py:555-568`.
- A justificativa já foi criada pendente com `chamado_origem` antes do julgamento síncrono disparado pelo `post_save`. `app/ponto/services/justificativa.py:163-178`; `app/ponto/signals.py:197-204,97-114`.
- A rejeição automática escreve status e descrição em `_gravar_rejeicao`, após o fechamento e a consulta das retenções. `app/ponto/services/justificativa.py:474-487,555-572`.

O mesmo resultado é possível com registros persistidos cuja célula geradora esteja fora da vigência do vínculo, mesmo existindo outro vínculo válido. `app/escala/alimentacao.py:281-298`; `app/ponto/tests/test_fnd_pergunta_a_juiza.py:38-76`. Entretanto, uma pergunta viva impede o fechamento enquanto o veredito `indefinida` continuar acusando. `app/escala/models.py:1927-1928`; `app/chamados/juizes.py:1687-1691`; `app/chamados/models.py:469-483`.

Ocorrência efetiva em produção e comparação histórica do diff [nao verificado].

_4471 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
