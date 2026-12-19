# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 05:52** · publicado em **19/12/2026 05:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 05:52 · sessao ce50a148d5d7 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 2 | proximo: continuar, medir o impacto antes de abrir construtor e aplicar a reducao se abaixo do corte | onde: app/chamados/reconciliador.py:1141

**DECIDIDO PELA LEI — LACO-MEDE-IMPACTO-1712-1530 e ENTRADA-DE-OBRA: decisão condicional, contestável.** O número de colaboradores efetivamente atingidos e o impacto financeiro em produção estão [nao verificado]. O corte determina a saída abaixo de dez colaboradores, sem dinheiro exportado errado. `app/docs/CORTES.md:717`, `CLAUDE.md:212-238`.

## 1. BLOQUEIA 1 — Autorização vencida

A main já possuía a mesma lacuna lógica para B encerrado. Os sete vetos eram consultados antes de `_ctx_c2` e de `abrir`. A c10 acrescentou a aquisição antecipada de C e as releituras, aumentando o trabalho entre a autorização inicial e a abertura. A autorização continua sendo reaplicada somente quando B passa de vivo para encerrado. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1111-1171`.

Há três níveis de compromisso.

- **Aval original x_6:** escritor único da justificativa, eleição da cobrança pelo dia, envelope e formulário. A proteção concorrente do C2 ficou fora desse pedido literal. `app/docs/BACKLOG.md:2693`, `app/docs/PROMPTS.md:2105`.
- **Contrato posterior x_3:** classificação de B e consulta D1 sob C, inclusive quando a costura se transforma em renascimento. O caso encerrado → encerrado com alteração independente de cadastro ultrapassa a corrida especificamente examinada naquele contrato. `x_3_laco_c9.md`, `app/chamados/reconciliador.py:1143-1152`.
- **Promessa escrita pela c10:** a leitura antecipada somente autoriza recusa. O ramo encerrado → encerrado contraria essa afirmação, pois conserva a autorização inicial dos sete vetos. `app/chamados/reconciliador.py:1139-1170`.

### Os sete vetos

| Veto | Proteção posterior em `abrir` ou no renascimento | Escritor que pode alterar a resposta |
|---|---|---|
| Piso | Dispensado pela porta de renascimento. `app/chamados/models.py:1105-1126` | Alteração do corte da empresa. `app/colaboradores/views.py:550-578`, `app/colaboradores/services/estrutura.py:18-22` |
| Isenção | A releitura do colaborador existe, porém o fluxo verifica desligamento e régua. O silenciador posterior mantém o estado do chamado. `app/chamados/models.py:1105-1126,1560-1567`, `app/chamados/services/silencio_isentos.py:44-50` | Passe livre, pela porta `gravar`. `app/colaboradores/views.py:181-185`, `app/colaboradores/services/colaborador.py:126-137` |
| Ausência | Proteção parcial. O renascimento pede efeito de folha, que considera aprovada. A emissão pede efeito de cobrança, que inclui pendente. `app/chamados/models.py:1452-1454`, `app/ponto/turnos.py:2599-2608` | Lançamento pela porta de ausência, que adquire os donos do ato. `app/ponto/services/ausencia.py:75-85,466-478` |
| Protesto | A premissa consulta a célula, mas o veredito `furo` pode coexistir com `FURO_PRE_ADOCAO`. O conjunto de protestos cobráveis do C2 é mais específico. `app/escala/models.py:1770,1927`, `app/chamados/reconciliador.py:1070-1074,1291-1295` | `lavrar_veredito`. `app/ponto/portas/celula.py:1724-1739` |
| Parcial | A premissa consulta cobertura e lâmpadas. A condição específica `parcial_so_lista`, dependente também do fato novo, permanece no emissor. `app/chamados/models.py:1376-1403`, `app/ponto/services/cartorio.py:424-455` | Lavra da ata pelo cartório. `app/ponto/portas/celula.py:1670-1685,1724-1739` |
| Célula | Existem proteções posteriores para célula absolutória, folga, decisão humana e marcos regularizados. Equivalência integral com `celula_veta_cobranca` [nao verificado]. `app/chamados/models.py:1204-1217,1376-1403`, `app/ponto/marcos.py:205-210` | Lavra do veredito da célula. `app/escala/models.py:1979-1989` |
| Régua | Reconsulta explícita pelo juiz canônico no nascimento e no renascimento automático. `app/chamados/models.py:1068-1072,1115-1120,1227-1244` | Alteração do template ou do escore do vínculo. `app/escala/services/cadastro_tipo.py:310-311`, `app/colaboradores/services/vinculo.py:1086-1122` |

**Uma ressalva decisiva para a cura proposta em x_1:** reaplicar `_vetada(False)` sob C pode continuar lendo a instância antiga de `colab.empresa`. Além disso, a atualização do corte da empresa e a gravação do escore da régua possuem escritores próprios que não adquirem explicitamente C. A trava do colaborador, por si, não garante estabilidade conjunta dos sete vetos. `app/chamados/reconciliador.py:1043-1044`, `app/ponto/janelas.py:49-62`, `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

**Classificação:**

- Regressão de autorização causada pela c10: [nao verificado].
- Bug demonstrável por caminhos de produção: autorização anterior pode permitir renascimento posteriormente vetado, inclusive pelo piso. `app/chamados/reconciliador.py:1148,1167`, `app/chamados/models.py:1105-1126`.
- Resíduo anterior à MSG-0: a lacuna temporal dos vetos no emissor. Ela volta a ser relevante enquanto a proteção concorrente integrar o contrato da obra. `x_5_diff_inteiro.patch`, `CLAUDE.md:163-170`.

## 2. BLOQUEIA 2 — SQL fora do savepoint

**A consulta de `:1164` é regressão da c10. A classe de falha já existia na main.** `x_4_volta_c10.patch`, `app/chamados/reconciliador.py:1162-1170`.

Na main, o caminho já executava consultas capazes de falhar dentro da transação da batida:

| Sítio | Operação anterior |
|---|---|
| `app/chamados/reconciliador.py:1111-1114` | Primeira leitura de B e vetos. |
| `app/chamados/reconciliador.py:1070-1089` | Consultas de protestos e ata. |
| `app/chamados/reconciliador.py:883-900` | Consultas da célula antes e depois de tentar lavrá-la. |
| `app/chamados/services/fio.py:1177-1188` | Costura sob `atomic(savepoint=False)`. |

O tratador externo captura a exceção individualmente. Capturá-la não recupera uma transação PostgreSQL abortada. A aprovação que criou a batida pode falhar nas consultas seguintes e sofrer rollback integral. `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:362-397`.

A c10 acrescenta uma oportunidade concreta dessa falha no ramo pré-travado, que utiliza `nullcontext()`. No ramo que adquire C, o atomic externo oferece isolamento adicional em relação à main. `app/chamados/reconciliador.py:1141-1184`.

O precedente executável da classe de falha está em `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`. Perda efetiva de batida em produção [nao verificado].

## 3. A fonte — Comparação das três alternativas

**Existe uma redução por subtração. A cura integral dos dois bloqueios, preservando toda a ampliação D1 e sem consultas adicionais, permanece [nao verificado].** `app/chamados/reconciliador.py:1111-1184`.

| Alternativa | Resultado |
|---|---|
| **(a) Reaplicar autorização sob C** | Pode fechar a variação encerrado → encerrado ocorrida antes de C, desde que leia dados atuais. Conserva as proteções de x_2 e da lavra. Exige resolver também a fronteira transacional de `:1164`. Escritores independentes de C continuam exigindo demonstração específica. `app/chamados/reconciliador.py:1042-1108,1141-1170` |
| **(b) Retirar a releitura posterior à lavra** | Elimina a consulta nova apontada pelo BLOQUEIA 2. Conserva a classificação protegida na entrada, mas devolve a corrida em que a própria lavra encerra B, mantendo T vivo. Reabre o caso do RED da lavra. `app/chamados/tests/test_emissao_reemite_c2.py:557-587` |
| **(c) Restaurar o trecho da main** | Retira a ampliação D1, a trava antecipada, a classificação adicional e a releitura posterior à lavra. Devolve as corridas antigas e o comportamento sequencial de emitir ou renascer mesmo havendo outra cobrança do dia. Elimina a regressão SQL específica da c10. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1111-1184` |

A opção **(b) é insuficiente** para conservar o contrato D1. A opção **(c) é a redução coerente** quando o corte quantitativo permite retirar essa ampliação da MSG-0. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

### Consultas

| Alternativa | Custo estático |
|---|---|
| (a) | Cada reaplicação integral pode repetir ausência, protestos, parcial, célula e régua. A releitura do dono pode acrescentar um SELECT. Um savepoint adicional custa SAVEPOINT + RELEASE no caminho bem-sucedido. `app/chamados/reconciliador.py:1042-1108`, `app/chamados/services/trava_do_colaborador.py:103-105,137-145` |
| (b) | Retira um SELECT de B por tentativa de lavra e, quando B está encerrado, a eventual repetição dos vetos e da consulta D1. `app/chamados/reconciliador.py:1162-1170` |
| (c) | Retira os custos acrescentados pelo bloco concorrente. A main volta a executar a consulta de protestos também na costura viva. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1070-1074,1124-1170` |

Os tetos são **224 e 32**, com contagem efetiva em `registrar_batida`. O cenário de 32 exige que a órfã vetada saia antes da cerca cara. A c8 acrescentou três operações no cenário de costura, segundo x_2. A aprovação independente dos totais da c10 está [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296,404-414,519-534`.

### REDs e mutantes

| Selo | (a), mantendo a proteção da c10 | (b) | (c) |
|---|---|---|---|
| REDs sequenciais D1 | Preservados | Preservados | Perdem a proteção introduzida pela obra |
| R1, alertador primeiro | Preservado | Preservado | Volta o contraexemplo original |
| A, B fecha entre as leituras | Preservado | Preservado | Volta o contraexemplo de x_2 |
| B, B renasce entre as leituras | Preservado | Preservado | `abrir` ainda relê B, podendo costurá-lo |
| C, piso após fechamento | Preservado | Preservado | Pode voltar a autorização vencida |
| RED da lavra | Preservado | Reaberto | Reaberto |

Fontes: `app/chamados/tests/test_emissao_reemite_c2.py:163-248,402-440,496-587`, `app/chamados/models.py:1005-1024`.

No ramo (a), faltam os REDs de B encerrado nas duas leituras com mudança de veto e de erro SQL após lavra no ramo pré-travado. Os mutantes correspondentes devem retirar somente a revalidação ou o isolamento, respectivamente. `app/chamados/reconciliador.py:1141-1170`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

No ramo (c), saem junto os testes e dublês acrescentados exclusivamente para certificar D1. Os selos anteriores à obra conservam suas asserções. Os REDs retirados ficam documentados como evidência do saldo. `x_5_diff_inteiro.patch`, `app/docs/LEIS.md:139`, `CLAUDE.md:168-175`.

## 4. SONDA — Quanto afeta

A sonda abaixo mede três coisas pelas autoridades existentes:

- Renascimentos registrados pela transição `ENCERRADOS → VIVOS`, com outra cobrança compatível com os motivos do C2 viva naquele instante pela trilha. `app/chamados/models.py:330-337`, `app/chamados/juizes.py:2443-2455`.
- Os sete vetos aplicáveis **hoje**, consultando os mesmos predicados do emissor. `app/chamados/reconciliador.py:1042-1108`.
- Competência pelo dia forte e pelo corte da empresa, com exportação vigente pelo K6. `app/chamados/juizes.py:90-133`, `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`.

A trilha permite reconstruir a sequência registrada dos estados. Visibilidade exata entre transações, completude da auditoria e autoria específica do C2 permanecem [nao verificado]. O escritor de auditoria trabalha em regime best-effort. `app/core/observ.py:94-110`.

O vigia existente serve como confirmação complementar de chamados em loop. Para identificar o evento individual, a sonda usa a trilha e o mesmo juiz `houve_fato_novo`. `app/chamados/services/vigia_loop.py:19-58`.

O número de renascimentos em competência entregue e o número de TXT divergentes são medidas de exposição. A atribuição de minutos errados ao renascimento permanece [nao verificado], inclusive quando existe divergência atual do TXT. `app/folha/export.py:743-793`.

Script para `bin/sonda_leitura.sh`, sem `--sombra`. O wrapper fornece a role de leitura e a árvore montada em modo somente leitura. `bin/sonda_leitura.sh:4-17,235-241`. Execução em produção [nao verificado].

```python
import logging
from collections import defaultdict

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.modulos import MOTIVOS, cala_para_isento
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, motivos_atendidos
from chamados.models import ChamadoColaborador, MOTIVOS_DO_DIA_SEM_FECHAR
from chamados.services.materializacao import _coberto_por_ausencia
from chamados.services.vigia_loop import trocas_de_estado_em_loop
from core.constants import isento_ponto
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_entregue, txt_vigente_x_gravado
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.marcos import celula_veta_cobranca
from ponto.services.cartorio import (
    emissao_no_horizonte,
    houve_fato_novo,
    parcial_so_lista,
    julgada_antes_deste_julgamento,
)
from ponto.services.furos_sem_cobranca import PROTESTOS_QUE_COBRAM
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor

COMPS = ("2026-10", "2026-11", "2026-12")
ESTADOS = set(dict(ChamadoColaborador.STATUS_CHOICES))

# app/chamados/reconciliador.py:1042-1108
def vetos_hoje(colab, dia, agora):
    cel = CelulaDia.objects.filter(
        colaborador_id=colab.pk, data=dia
    ).values("protestos", "ata", "julgada_em").first()

    parcial = bool(
        cel and parcial_so_lista(
            colab.pk, dia, cel["ata"],
            julgada_antes_deste_julgamento(
                colab.pk, dia, cel["julgada_em"]
            ),
            agora,
        )
    )
    motivos = {
        "piso": not emissao_no_horizonte(dia, colab.empresa),
        "isento": cala_para_isento("batida_ausente") and isento_ponto(colab),
        "ausencia": _coberto_por_ausencia(colab, dia),
        "protesto": not bool(
            set((cel or {}).get("protestos") or [])
            & set(PROTESTOS_QUE_COBRAM)
        ),
        "parcial": parcial,
        "celula": bool(celula_veta_cobranca(colab.pk, dia)),
        "regua": bool(
            motivo_do_veto(colab, vinculo_do_emissor(colab, dia), dia)
        ),
    }
    return {nome for nome, veta in motivos.items() if veta}


medidas = defaultdict(lambda: defaultdict(set))
exemplos = []
exportacoes = {}
empresas_afetadas = {}

def registrar(comp, grupo, evento, cid, dia, exportada, ja_gerou):
    for periodo in (comp, "TOTAL"):
        for sufixo in ("", "_exportada", "_ja_gerou_txt"):
            if sufixo == "_exportada" and not exportada:
                continue
            if sufixo == "_ja_gerou_txt" and not ja_gerou:
                continue
            campos = medidas[periodo]
            campos[grupo + sufixo].add((evento, cid, dia))


def imprimir(comp, grupo):
    linhas = medidas[comp][grupo]
    if not medidas[comp]["universo"]:
        print(grupo, "nao sei")
        return
    print(
        grupo,
        "eventos", len({e for e, c, d in linhas}),
        "datas", len({d for e, c, d in linhas}),
        "colab_dias", len({(c, d) for e, c, d in linhas}),
        "colabs", len({c for e, c, d in linhas}),
    )


# Reconstrucao da trilha pelo molde x_7.
# app/chamados/models.py:330-337,1310-1322
def viva_em(ch, instante):
    if ch.criado_em > instante[0]:
        return False

    anterior = None
    posterior = ch.status_local
    encontrou_anterior = False
    encontrou_posterior = False

    for chave, acao, antes, depois in trilhas[ch.pk]:
        if acao == "fechamento_por_dedup":
            continue
        if chave < instante:
            anterior = (depois or {}).get("status_local")
            encontrou_anterior = True
        else:
            posterior = (antes or {}).get("status_local")
            encontrou_posterior = True
            break

    if not encontrou_anterior:
        if encontrou_posterior and posterior in ESTADOS:
            return posterior in VIVOS
        return None

    if anterior not in ESTADOS or anterior != posterior:
        return None
    return anterior in VIVOS


nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()

        # Transicoes, inclusive as que ocorreram depois do mes do fato.
        # app/chamados/catalogo/motor.py:24-30
        renascimentos = LogAuditoria.objects.filter(
            modelo="ChamadoColaborador",
            acao="estado_chamado",
            criado_em__lte=agora,
            valor_antes__status_local__in=ENCERRADOS,
            valor_depois__status_local__in=VIVOS,
        )

        bases = {}
        sem_dia_forte = 0
        sem_competencia = 0

        qs = ChamadoColaborador.objects.filter(
            modulo_origem="batida_ausente",
            pk__in=renascimentos.values("objeto_id"),
        ).select_related("celula", "colaborador__empresa")

        for b in qs.iterator(chunk_size=500):
            dia = dia_do_fato(b, fortes=True)
            if dia is None:
                sem_dia_forte += 1
                continue

            colab = b.colaborador
            if colab.empresa_id is None:
                sem_competencia += 1
                continue

            _, fim = janela_atual(dia, colab.empresa)
            comp = fim.strftime("%Y-%m")
            if comp in COMPS:
                bases[b.pk] = (b, dia, comp, fim)

        chaves = {
            (b.colaborador_id, dia)
            for b, dia, comp, fim in bases.values()
        }
        colabs = {cid for cid, _ in chaves}

        # Mesmo universo e mesmas autoridades de D1.
        # app/chamados/reconciliador.py:1124-1137
        por_dia = defaultdict(list)
        sem_dia = defaultdict(list)
        chamados = {pk: base[0] for pk, base in bases.items()}

        outras = ChamadoColaborador.objects.filter(
            colaborador_id__in=colabs,
            modulo_origem__in=MOTIVOS,
        ).select_related("celula")

        for ch in outras.iterator(chunk_size=500):
            if not set(motivos_atendidos(
                ch.categoria, ch.subcategoria
            )).intersection(MOTIVOS_DO_DIA_SEM_FECHAR):
                continue

            dia = dia_do_fato(ch, fortes=True)
            if dia is None:
                sem_dia[ch.colaborador_id].append(ch)
                chamados[ch.pk] = ch
            elif (ch.colaborador_id, dia) in chaves:
                por_dia[(ch.colaborador_id, dia)].append(ch)
                chamados[ch.pk] = ch

        trilhas = defaultdict(list)

        for oid, pk, em, acao, antes, depois in (
            LogAuditoria.objects.filter(
                modelo="ChamadoColaborador",
                objeto_id__in=list(chamados),
                criado_em__lte=agora,
                acao__in=(
                    "estado_chamado",
                    "nascimento_chamado",
                    "fechamento_por_dedup",
                ),
            ).order_by("criado_em", "pk").values_list(
                "objeto_id", "pk", "criado_em", "acao",
                "valor_antes", "valor_depois",
            ).iterator(chunk_size=2000)
        ):
            trilhas[oid].append(((em, pk), acao, antes, depois))

        vetos_por_dia = {}
        inicio_vigia = None

        for chave, acao, antes, depois in (
            linha
            for pk in bases
            for linha in trilhas[pk]
            if linha[1] == "estado_chamado"
        ):
            # Os eventos sao processados abaixo por objeto.
            # A trilha de cada objeto preserva a ordem cronologica.
            pass

        for pk, (b, dia, comp, fim) in bases.items():
            colab = b.colaborador
            cid = b.colaborador_id
            dia_colab = (cid, dia)
       

[truncado em 20000 de 32332 caracteres]

## 19/12 05:51 · sessao f2980fc2a88a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra e cruzar com o DIFF de folha | onde: app/ponto/services/fechamento.py:648

A medição pode usar o fechamento real em modo leitura, observando os motores efetivamente instanciados em cada fatia e os dias publicados por eles. `app/ponto/services/fechamento.py:342`, `:413`, `:438`, `:648`.

O script abaixo segue quatro cuidados:

- **B1 e B2:** mede a incidência na f11 e as HE que chegam à folha. Os minutos devidos pela main dependem da comparação externa. `app/ponto/motor_calculo_v2.py:3275`, `:2959`, `app/ponto/services/dia_pago.py:195`.
- **B3 e B5:** utiliza as valorações publicadas pelo juiz e observa o retorno da função histórica quando efetivamente chamada. `app/ponto/juiz_batida.py:285`, `:343`, `:758`.
- **B4:** preserva a distinção entre perda do crédito, perda do trabalhado das parcelas e recusa do calculador. `app/ponto/motor_calculo_v2.py:2964`, `:3002`, `app/ponto/calculador/alimentacao.py:601`.
- **Saldo misto:** exige evidência de base líquida mista. Na presença de cauda, utiliza o medidor noturno empregado pelo próprio juiz e os descontos publicados. `app/ponto/juiz_batida.py:343`, `app/ponto/motor_calculo_v2.py:121`.

## Script

Executar o conteúdo abaixo mediante `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>`. O envelope monta a árvore selecionada em modo somente leitura e utiliza a role `leitor`. `bin/sonda_leitura.sh:42`, `:232`, `:238`.

```python
import logging
import sys
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")

ZERO = Decimal(0)
EPS = Decimal("0.0000001")
NS = "nao sei"

CRITERIOS = ("B1", "B2", "B3", "B4", "B5", "SALDO_MISTO")

# app/ponto/motor_calculo_v2.py:213-225
RUBRICAS_HE = (
    "he50", "he100", "he50_noturna",
    "he100_noturna", "he100_feriado",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def numero(v):
    if isinstance(v, bool):
        raise TypeError()
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError()
    return n


def opcional(v):
    return None if v is None else numero(v)


def soma(valores):
    valores = list(valores)
    if any(v is None for v in valores):
        return None
    return sum(valores, ZERO)


def diferenca(a, b):
    return None if a is None or b is None else a - b


def absoluto(v):
    return None if v is None else abs(v)


def positivo(v):
    return v is not None and v > EPS


def mostrar(v):
    if v is None:
        return NS
    if isinstance(v, Decimal):
        return str(round(v, 6))
    return v


def erros_limpos(erro):
    vistos = set()
    while erro is not None and id(erro) not in vistos:
        vistos.add(id(erro))
        quadros = traceback.extract_tb(erro.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        yield type(erro).__name__, local
        erro = erro.__cause__


class Medida:
    def __init__(self):
        self.universo = set()
        self.casos = {}

    def registrar(self, chave, caso, valores):
        self.universo.add(chave)
        if not caso:
            return

        linha = self.casos.setdefault(chave, {})
        for campo, valor in valores.items():
            linha[campo] = soma(
                (linha.get(campo, ZERO), valor)
            )

    def imprimir(self, nome, universo=None, exemplos=False):
        u = self.universo if universo is None else universo
        casos = {k: v for k, v in self.casos.items() if k in u}

        print(
            nome,
            "universo_dias", len(u) if u else NS,
            "universo_colabs", len({k[1] for k in u}) if u else NS,
            "dias", len(casos) if u else NS,
            "colabs", len({k[1] for k in casos}) if u else NS,
        )

        campos = {"minutos_afetados"}
        for valores in casos.values():
            campos.update(valores)

        for campo in sorted(campos):
            valores = [
                linha.get(campo)
                for linha in casos.values()
            ]

            total = soma(valores) if u else None

            if campo == "minutos_afetados" and (
                nome.split("/")[0] in ("B1", "B2")
            ):
                total = None

            print(" ", campo, mostrar(total))

            if campo.startswith("delta_"):
                print(
                    " ", campo + "_absoluto",
                    mostrar(soma(absoluto(v) for v in valores)
                            if u else None),
                )

            if any(v is None for v in valores):
                conhecidos = [v for v in valores if v is not None]
                print(
                    " ", campo + "_subtotal_conhecido",
                    mostrar(soma(conhecidos) if conhecidos else None),
                    "dias_conhecidos", len(conhecidos),
                    "dias_sem_resposta", len(valores) - len(conhecidos),
                )

        if exemplos:
            print(
                " EXEMPLOS",
                [(k[1], k[2].isoformat())
                 for k in sorted(casos)[:10]],
            )


class Relatorio:
    def __init__(self):
        self.medidas = defaultdict(Medida)
        for criterio in CRITERIOS:
            self.medidas[criterio]

        for subtipo in (
            "B4/perda_integral_credito",
            "B4/perda_parcial_credito",
            "B4/perda_integral_trabalhado",
            "B4/perda_parcial_trabalhado",
            "B4/recusa_declarada",
            "B4/sem_rubrica",
            "B4/credito_indeterminado",
            "SALDO_MISTO/base_indeterminada",
        ):
            self.medidas[subtipo]

        self.erros = []
        self.contadores = Counter()
        self.oficial = set()
        self.apurados = set()

    def erro(self, exc):
        self.erros.extend(erros_limpos(exc))

    def imprimir(self, ano, mes):
        print("\nCOMPETENCIA", f"{mes:02d}/{ano}")

        total = self.contadores["empresas"]
        for campo in (
            "empresas",
            "exportadas",
            "guardadas",
            "exportadas_e_guardadas",
            "excluidas",
            "empresas_medidas",
            "empresas_com_falha",
        ):
            print(campo, self.contadores[campo] if total else NS)

        print("universo_oficial_colabs",
              len(self.oficial) if self.oficial else NS)
        print("apurados",
              len(self.apurados) if self.oficial else NS)
        print("oficiais_sem_apuracao",
              len(self.oficial - self.apurados) if self.oficial else NS)

        # Pares temporarios observados sem identidade publicada no resultado. [nao verificado]
        # app/ponto/motor_calculo_v2.py:2950-2954
        print("B1_pares_sem_dia_publicado",
              self.contadores["b1_sem_dia"] if self.apurados else NS)

        for nome, medida in sorted(self.medidas.items()):
            medida.imprimir(nome, exemplos=nome in CRITERIOS)

            if nome not in CRITERIOS:
                continue

            grupos = defaultdict(set)
            for chave in medida.universo:
                empresa, _, _, dono = chave
                grupos[(empresa, dono)].add(chave)

            for (empresa, dono), universo in sorted(grupos.items()):
                medida.imprimir(
                    f"{nome}/emp{empresa}/{dono}",
                    universo=universo,
                )

        if self.erros:
            print("COBERTURA", "PARCIAL")
            for tipo, local in self.erros:
                print("ERRO", tipo, local)

        print("DELTA_MAIN", NS)


def coletar():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    # app/colaboradores/models.py:40
    from colaboradores.models import Empresa

    from folha import export as folha_export
    from ponto import juiz_batida as jb
    from ponto import motor_calculo_v2 as mv
    from ponto.calculador import regras

    # app/ponto/calculador/alimentacao.py:355,449
    from ponto.calculador.alimentacao import (
        insumos_do_calculador,
        rubricas_por_dia,
    )

    # app/ponto/calculador/nucleo.py:367
    from ponto.calculador.nucleo import periodos_do_resultado

    # app/ponto/management/commands/e6_oraculo.py:113,182
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # app/ponto/models.py:1301,1322,1353,1400
    from ponto.models import DecisaoHE

    # app/ponto/janelas.py:66
    from ponto.janelas import janela_fechamento

    from ponto.services import dia_pago, fechamento

    def tentar(rel, funcao):
        try:
            with transaction.atomic():
                return True, funcao()
        except Exception as exc:
            rel.erro(exc)
            return False, None

    def calcular_empresa(emp, ano, mes, universo):
        observadas = {}
        particoes = {}
        apurar_real = fechamento.apurar_por_fatia
        particionar_real = regras.particionar_ft
        juiz_real = jb.periodos_do_dia
        valorar_real = jb._valorar_pausa
        historico_real = jb._valoracao_intervalo_main

        def particionar(colab, resultado, contexto, cache, **kw):
            resposta = particionar_real(
                colab, resultado, contexto, cache, **kw
            )
            a = observadas.get(colab.pk)
            if a is not None and resultado is a.ap.resultado:
                particoes[colab.pk] = resposta, cache
            return resposta

        # app/ponto/services/fechamento.py:167,342,413,991
        def observar(colab, ini, fim, batidas, escalas,
                     celulas, montar_motor, **kw):
            fatias = []
            atingiram_excedente = {}
            eventos_juiz = {}
            defaults = montar_motor.__kwdefaults__ or {}

            # app/ponto/juiz_batida.py:285,483-514,758,1102
            # Observar UMA_PONTA somente apos a porta de validacao.
            def observar_juiz(*args, **kwargs):
                if kwargs.get("contexto_intervalo") is None:
                    return juiz_real(*args, **kwargs)

                pontas = []
                referencias = []

                def valorar(pausa, pecas, devido, qtd, contexto):
                    resposta = valorar_real(
                        pausa, pecas, devido, qtd, contexto
                    )
                    if (
                        pausa["modo"] == "fixo"
                        and pausa["estado"] == "UMA_PONTA"
                    ):
                        e = mv.localizar(contexto["efetivo_entrada"])
                        z = mv.localizar(contexto["saida_base_he"])
                        base = numero((z - e).total_seconds()) / 60

                        pontas.append((
                            tuple(pausa["chaves"]),
                            pausa["flag_indenizavel"],
                            base,
                        ))
                    return resposta

                def historico(contexto):
                    resposta = historico_real(contexto)
                    referencias.append(numero(resposta["deficit"]))
                    return resposta

                with (
                    patch.object(jb, "_valorar_pausa", new=valorar),
                    patch.object(
                        jb, "_valoracao_intervalo_main", new=historico
                    ),
                ):
                    resposta = juiz_real(*args, **kwargs)

                decisao = resposta["decisao_intervalo"]
                eventos_juiz[id(decisao)] = (
                    decisao, pontas, referencias
                )
                return resposta

            with ExitStack() as pilha:

                def montar(esc, inicio_fatia, fim_fatia):
                    motor = montar_motor(esc, inicio_fatia, fim_fatia)
                    calcular_real = motor.calcular_mes

                    def calcular(*args, **kwargs):
                        r = calcular_real(*args, **kwargs)
                        fatias.append((motor, r))
                        return r

                    pilha.enter_context(
                        patch.object(motor, "calcular_mes", new=calcular)
                    )

                    # app/ponto/motor_calculo_v2.py:3275,3927
                    if isinstance(motor, mv.MotorPlantao):
                        periodo_real = motor.calcular_periodo
                        jornada_real = motor._jornada_do_dia

                        def periodo(*args, **kwargs):
                            chamadas = []

                            def jornada(*aa, **kk):
                                resposta = jornada_real(*aa, **kk)
                                chamadas.append(resposta)
                                return resposta

                            with patch.object(
                                motor, "_jornada_do_dia", new=jornada
                            ):
                                p = periodo_real(*args, **kwargs)

                            if chamadas and p.saida is not None:
                                # Conservar a identidade do objeto.
                                atingiram_excedente[id(p)] = p

                            return p

                        pilha.enter_context(patch.object(
                            motor, "calcular_periodo", new=periodo
                        ))

                    return motor

                pilha.enter_context(patch.object(
                    jb, "periodos_do_dia", new=observar_juiz
                ))

                ap = apurar_real(
                    colab, ini, fim, batidas, escalas,
                    celulas, montar, **kw
                )

            if colab.pk in observadas:
                raise RuntimeError()

            observadas[colab.pk] = SimpleNamespace(
                colab=colab,
                ap=ap,
                fatias=fatias,
                atingiram_excedente=atingiram_excedente,
                eventos_juiz=eventos_juiz,
                batidas=batidas,
                escalas=escalas,
                celulas=celulas,
                defaults=defaults,
            )

            return ap

        # app/ponto/services/fechamento.py:648-678,746,1383
        # calcular_devido somente nas empresas previamente liberadas.
        with (
            patch.object(
                fechamento, "apurar_por_fatia", new=observar
            ),
            patch.object(
                regras, "particionar_ft", new=particionar
            ),
        ):
            calculado = fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=AGORA,
            )

        if set(calculado) - universo or set(observadas) - universo:
            raise ValueError()

        return calculado, observadas, particoes

    def hes_pagas(r, particao):
        # app/ponto/services/dia_pago.py:195-210,240-280
        # app/ponto/services/fechamento.py:1217-1248
        por_periodo = {}

        for p in r.periodos:
            por_periodo[id(p)] = tuple(map(numero, (
                p.minutos_extra_50,
                p.minutos_extra_100,
                p.minutos_extra_50_noturna,
                p.minutos_extra_100_noturna,
                p.minutos_extra_100_feriado,
            )))

        for p in r.periodos_ft:
            por_periodo[id(p)] = (ZERO,) * 5

        # Autoridade real da promocao de folga-feriado.
        # app/ponto/services/dia_pago.py:139-158
        for f, he, noturna in dia_pago.dobra_da_folga_feriado(
            particao[1], r.dia_da_jornada
        ):
            por_periodo[id(f.periodo)] = (
                ZERO, numero(he), ZERO,
                numero(noturna), numero(he),
            )

        return por_periodo

    def valores_he(ps, pagas):
        valores = [
            soma(pagas[id(p)][i] for p in ps)
            for i in range(5)
        ]

        return {
            "f11_" + campo: v
            for campo, v in zip(RUBRICAS_HE, valores)
        }

    def duracao_b1(dec):
        # app/ponto/juiz_batida.py:255-271,352-357
        return (
            dec is not None
            and dec["classe"] == "DETERMINADO"
            and any(
                pausa["modo"] == "duracao"
                and pausa["estado"] == "B1"
                and positivo(opcional(pausa["desconto"]))
                for pausa in dec["pausas"]
            )
        )

    def base_mista(p, dec, motor):
        # app/ponto/motor_calculo_v2.py:282-286
        base_liquida = numero(mv._trabalhado_da_base_da_he(p))
        if base_liquida <= EPS:
            return False

        if dec["base_integral_noturna"]:
            return False

        if p.saida_da_base_da_he is None:
            noturno = numero(p.minutos_noturnos_relogio)
            return EPS < noturno < base_liquida - EPS

        # app/ponto/juiz_batida.py:343-350
        # Usa o medidor existente, no envelope do juiz.
        # Limites do desconto escalar noturno na base.
        e = p.efetivo_entrada
        s = p.efetivo_saida
        z = p.saida_da_base_da_he

        if e is None or s is None:
            return None

        bruto_noturno = numero(mv.minutos_noturnos_dos_intervalos(
            e, s, ((e, z),),
            prorrogacao=motor.prorrogacao_noturna_pos5h,
        ))

        desconto = numero(dec["desconto"])
        desconto_base = numero(dec["desconto_base"])
        desconto_noturno = numero(dec["desconto_noturno"])

        inferior = bruto_noturno - min(
            desconto_base, desconto_noturno
        )
        superior = bruto_noturno - max(
            ZERO, desconto_noturno - (desconto - desconto_base)
        )

        if superior <= EPS:
            return False
        if inferior > EPS and superior < base_liquida - EPS:
            return True

        return None

    def ler_oraculo(a, ano, mes, ini, fim, particao, cache):
        # app/ponto/services/fechamento.py:1087,1514-1524
        r = a.ap.resultado
        c = a.colab

        insumos = insumos_do_calculador(
            c, r, ini, fim, celulas=a.celulas
        )

        esc = fechamento.vinculo_de_referencia(
            c.pk, ini, fim, a.escalas, a.celulas
        )

        classificado = (
            (ano, mes) >= folha_export._FERIADO_CLASSIFICADO_NO_MENSAL
        )

        return rubricas_por_dia(
            c, r, ini, fim,
            insumos=insumos,
            celulas=a.celulas,
            certa_cache=cache,
            tipo_escala=esc.tipo_escala if esc else None,
            escala_colaborador=esc,
            feriados=a.defaults["feriados"],
            particao_ft=particao if classificado else None,
            feriado_classificado=classificado,
            batidas_locais=[
                timezone.localtime(b.timestamp)
                for b in a.batidas
            ],
            dias_com_ausencia_inteira=a.defaults["_dias_aus_inteira"],
        )

    def medir_colab(rel, emp, ano, mes, ini, fim, a, particao_cache):
        c = a.colab
        r = a.ap.resultado
        particao, cache = particao_cache
        pagas = hes_pagas(r, particao)

        motores = {}
        por_dia = defaultdict(list)

        # app/ponto/services/fechamento.py:413-443
        # app/ponto/motor_calculo_v2.py:

[truncado em 20000 de 42816 caracteres]

## 19/12 05:51 · sessao 2fd6d41093f6 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: curar a HE da parcela recomposta, a distribuição noturna e conferir o cumprimento da flag | onde: app/ponto/motor_calculo_v2.py:2992

**Veredito da f11:** confirmo o argumento de inalcançabilidade de `UMA_PONTA` sem `valoracao_main` pelos produtores financeiros localizados na árvore. Os três bloqueios abaixo independem da retirada da tolerância. `app/ponto/juiz_batida.py:316,965,1125`, `app/ponto/motor_calculo_v2.py:2138,2979`.

A identidade Git da cópia, a íntegra dos anexos x_7, x_8 e x_9, a inteira e a incidência dos contraexemplos na produção estão [nao verificado].

## BLOQUEIOS

### 1. Jornada aberta recomposta conserva HE de uma parcela cujo trabalhado mudou

O motor recalcula trabalhado, base, indenização e noturno das parcelas anteriormente pagas. A HE dessas parcelas permanece com o valor calculado antes da recomposição. O oráculo copia essa HE. `app/ponto/motor_calculo_v2.py:2990-2998`, `app/ponto/calculador/alimentacao.py:728-741`.

Contraexemplo sintético pela mesma geometria admitida em `test_r1_recompoe_par_anteriormente_pago`, com o juiz de turno entregando um par fechado e uma entrada aberta.

- Escala 07h–15h, duração cadastrada de pausa de 60 minutos, previsto geométrico de 480 minutos.
- Batidas 07h E, 17h S, 21h E.
- Janela desligada.

`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:38,62`, `app/escala/utils.py:2358,2466`.

| Parcela | Valoração histórica | Após recomposição | Pela regra |
|---|---:|---:|---:|
| Trabalhado | 600 | 540 | 540 |
| Indenização | 60 | 0 | 0 |
| HE50 | 120 | **120** | **60** |

O previsto por geometria sem marcos internos não devolve duração ao limite da HE. O excesso inicialmente calculado é 120 minutos. Após o desconto de 60, o excesso passa a 60, porém o escritor conserva 120. `app/escala/utils.py:2378-2389`, `app/ponto/motor_calculo_v2.py:2084,3282-3296,2992-2998`.

A lavra soma a HE conservada e o oráculo a reproduz. **Excesso de 60 minutos pagos na nova apuração.** `app/ponto/services/dia_pago.py:202-208`, `app/ponto/calculador/alimentacao.py:728-741`.

Execução deste contraexemplo [nao verificado].

### 2. R2 admite distribuição incompatível entre base, cauda e adicional noturno

Considere um turno 22h–05h com duração cadastrada de 60 minutos, saída real às 06h, janela ativa, cauda sem autorização e régua noturna estrita. A janela mantém a cauda no trabalhado e no noturno, deixando a base terminar às 05h. `app/ponto/motor_calculo_v2.py:1978-1984`.

| Medida, em minutos | Resultado do juiz |
|---|---:|
| Presença bruta | 480 |
| Base bruta | 420 |
| Noturno bruto | 420 |
| Desconto total | 60 |
| Desconto da base | 60 |
| Desconto noturno | **0** |
| Base líquida | 360 |
| Cauda líquida | 60 |
| Noturno líquido | **420** |

Os valores decorrem diretamente de `min(nominal, base)` e `max(0, nominal - (bruto - n_bruto))`. `app/ponto/juiz_batida.py:262-272`.

A base é inteiramente noturna e perdeu 60 minutos. A cauda é inteiramente diurna e conservou seus 60 minutos. Portanto, o noturno líquido de 420 não cabe nas parcelas resultantes. As guardas atuais conferem somente os totais do envelope. `app/ponto/juiz_batida.py:337-356`.

Falta resolver a precedência quando a prioridade da base e a prioridade do diurno entram em conflito. Os testes de R2 exercitam uma base que já possui diurno suficiente ou uma jornada inteira noturna. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129,144,158`. A resposta literal de x_8 sobre esse conflito [nao verificado].

### 3. A flag não determina a indenização da pausa não batida

A invariante escrita exige indenização pela flag. A L-031 atribui essa decisão ao cadastro, com ressalva histórica sobre sua ativação. `app/docs/PROMPTS.md:3700`, `app/docs/LEIS.md:79-80`.

Entretanto:

- B1 com `flag=True` desconta 60 minutos e entrega indenização zero. `app/ponto/juiz_batida.py:255-272,462-479,294-322`.
- `UMA_PONTA` com `flag=False` pode indenizar 60 minutos pela valoração histórica. `app/ponto/juiz_batida.py:316-318,778-782`.

A situação anterior da flag está documentada como adiada. A resposta financeira B1 muda o dinheiro inclusive quando ela é verdadeira. O teste novo exige expressamente esse resultado. `app/ponto/motor_calculo_v2.py:933-938`, `app/ponto/tests/test_intervalo_nucleo_f2.py:168`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:461`.

Pelo invariante literal do pedido, a certificação fica bloqueada. Eventual autorização posterior para essa exceção em x_7 [nao verificado].

## FILA

| Nº | Achado preexistente ou conservado |
|---|---|
| F1 | O Partido continua calculando mínimo, déficit e tolerância. Oráculo e releitura mantêm fórmulas próprias para classes reservadas. `app/ponto/motor_calculo_v2.py:3415-3426`, `app/ponto/calculador/regras.py:831-876`, `app/ponto/calculador/periodo.py:308-332`. |
| F2 | A valoração histórica ainda consulta o previsto pela data civil do instante efetivo. O problema permanece especialmente relevante na madrugada. `app/ponto/juiz_batida.py:778`, `app/ponto/motor_calculo_v2.py:1394-1418,2114-2117`. |
| F3 | A publicação L-084 da janela foi deduplicada. A pontualidade conserva seu `append` por chamada, e o caso com janela desligada ainda admite dia L-084 sem acusação. `app/ponto/motor_calculo_v2.py:1845-1873,2322-2343`, `app/ponto/tests/test_l084_acusa_com_dia.py:75-81`. |

## 0. Os cinco bloqueios da f8

Identificados pelos cinco casos B1–B5 e pelos respectivos mutantes de x_10. A redação integral de x_9 está [nao verificado].

| Bloqueio | Veredito do caso original | Teste que morde | [nao verificado]
|---|---|---|
| B1 — Plantão 24x48 | **CURADO.** Preserva 480 minutos de jornada legal e 960 de excedente. `app/ponto/motor_calculo_v2.py:3901-3930`. | `test_B1_plantao_24x48_excedente_da_oitava_hora`, `app/ponto/tests/test_intervalo_reducao_f9.py:20`. D1 morto [nao verificado independentemente de x_10]. |
| B2 — Borda posicional | **CURADO no caso original.** Trabalhado 780, déficit 30 e HE zero. O oráculo lê a HE do motor. `app/ponto/calculador/alimentacao.py:728-741`. | `test_B2_borda_posicional_sem_he_por_jornada`, `app/ponto/tests/test_intervalo_reducao_f9.py:35`. D2 morto [nao verificado independentemente de x_10]. |
| B3 — Base líquida noturna | **MUDOU.** O caso autorizado com base integralmente noturna está coberto. A distribuição com cauda diurna continua inconsistente, conforme bloqueio 2. `app/ponto/juiz_batida.py:343-356`, `app/ponto/motor_calculo_v2.py:458-459`. | `test_B3_base_liquida_noturna_inclui_toda_he`, `app/ponto/tests/test_intervalo_reducao_f9.py:55`. |
| B4 — Crédito pendente | **CURADO.** A recusa explícita conserva os 300 minutos do motor. `app/ponto/calculador/alimentacao.py:601-615`, `app/ponto/services/dia_pago.py:356-365`. | `test_B4_credito_pendente_recusa_rubrica_e_preserva_300`, `app/ponto/tests/test_intervalo_reducao_f9.py:82`. |
| B5 — Uma ponta curta | **CURADO.** A presença de 355 minutos conserva déficit zero. `app/ponto/juiz_batida.py:313-318`. | `test_B5_uma_ponta_curta_preserva_valor_historico`, `app/ponto/tests/test_intervalo_reducao_f9.py:96`. |

Duas marcas abaixo do piso continuam entregando gozo zero. O teste exige 720 minutos trabalhados e déficit de 60. O dia curto por duração até quatro horas conserva a presença integral. `app/ponto/juiz_batida.py:264,507-514`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:254-273`.

### A prova específica da f11

| Caminho | Resultado |
|---|---|
| Comercial e 12x36, par fechado | `_consumir_intervalo` fornece obrigatoriamente `valoracao_main`. `app/ponto/motor_calculo_v2.py:2130-2141`. |
| Plantão e intermitente | Reutilizam a porta do 12x36, com classe de conservação. `app/ponto/motor_calculo_v2.py:2131-2134,3927-3930,3964`. |
| Jornada aberta | `parcelas_fechadas` encaminha à composição, que injeta `evidencia_composicao` e segue pela geometria. `app/ponto/juiz_batida.py:1049-1052,1111-1125,940-965`. |
| Geometria | Produz `B1`, `BATIDA` ou `ABAIXO_PISO`. `UMA_PONTA` não nasce nesse caminho. `app/ponto/juiz_batida.py:829-856`. |
| Ata legada | Os chamadores localizados deixam `contexto_intervalo` ausente. A decisão financeira exige esse contexto. `app/ponto/motor_calculo_v2.py:670`, `app/ponto/turnos.py:1645`, `app/ponto/juiz_batida.py:750-754`. |
| Testes com contexto artificial | Podem remover `valoracao_main` e alcançar `UMA_PONTA`. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-240`, `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97-125`. |

A ressalva numérica do construtor procede. Jornada cadastrada de 240 minutos, nominal de 1 minuto e presença de 361 podem alcançar devido de 1. Em produção, a tolerância histórica chega no contexto e conserva déficit zero. `app/ponto/juiz_batida.py:275-283,316-318`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:242-251`.

O selo AST proíbe precisamente o nome removido pela f11. `app/ponto/tests/test_juiz_batida.py:222-242`.

## 1. Escopo das mudanças do motor

Os trechos de x_1 ligados ao transporte da decisão, atribuição ao dia, carimbo da base, abatimento noturno e composição da jornada aberta têm relação direta com o contrato. `app/ponto/motor_calculo_v2.py:263,1133-1145,2120-2166,2838-2858,2960-3008,3219,3643`.

A publicação L-084 também possui fundamento explícito no corte de 18/12. `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:1777,1817,1845-1873`.

Os efeitos que excedem a cura demonstrada são a conservação da HE após mudar o trabalhado da parcela e a combinação incompatível de descontos de R2, descritas nos bloqueios 1 e 2. `app/ponto/motor_calculo_v2.py:2992-2998`, `app/ponto/juiz_batida.py:270-272`.

## 2. As quatro invariantes

| Invariante | Veredito |
|---|---|
| (a) Juiz único | **Cumpre quanto à autoridade nova.** `periodos_do_dia` continua registrado em `app/core/juizes.py:1220`. A migração dos leitores históricos permanece parcial, F1. |
| (b) Sem default fora do juiz ou data civil substituindo o dia julgado | **Parcial.** A resposta determinada exige coincidência dos dias e vínculo válido. A referência conservada mantém o problema F2. `app/ponto/juiz_batida.py:867-903,778`. |
| (c) L-031, L-032, CLT 58 §1 e flag | **Não cumpre integralmente.** Bloqueio 3. O limite de tolerância da HE permanece nos escritores, e o déficit de pausa batida determinada é exato. `app/ponto/motor_calculo_v2.py:3285,3800`, `app/ponto/juiz_batida.py:305-322`. |
| (d) DIFF e opus final | Portões posteriores, conforme `app/docs/CORTES.md:767`. Resultado [nao verificado]. |

## 3. Respostas R1/R2 nos quatro motores e respectivos leitores

| Família | R1 e R2 |
|---|---|
| Comercial | Consome decisão por par e composição aberta. `app/ponto/motor_calculo_v2.py:2958-2998,3643`. |
| 12x36 | Mesma porta, inclusive na classe com escala. `app/ponto/motor_calculo_v2.py:3219,3941-3942`. |
| Plantão | Conservação histórica. `app/ponto/motor_calculo_v2.py:2131-2134,3927-3930`. |
| Partido | Valoração própria histórica. `app/ponto/motor_calculo_v2.py:3387-3426`. |

O oráculo transporta a decisão determinada pelo próprio `PeriodoCalculo`, mas recompõe a valoração nas classes conservadas e chamadas avulsas. `app/ponto/calculador/alimentacao.py:106-108,616-638`, `app/ponto/calculador/regras.py:866-876`.

O `diff_calculador` lê `rubricas_por_dia` quando recebe os pares da autoridade. `app/ponto/management/commands/diff_calculador.py:301,325-328,431-440`.

A cobertura integral dos quatro motores exigida no enunciado permanece aberta, F1. O alcance exato das exceções autorizadas pelo contrato integral [nao verificado].

## 4. Conservação dos minutos

| Caso | Conferência |
|---|---|
| Dois pares no dia | O juiz recusa destinatário múltiplo e conserva a referência. `app/ponto/juiz_batida.py:895-903`. |
| Cauda de madrugada | A soma aritmética de base líquida e cauda líquida fecha o trabalhado. A distribuição noturna pode falhar, bloqueio 2. `app/ponto/juiz_batida.py:337-356`. |
| Jornada aberta | O juiz confere trabalhado, base e noturno pela soma das parcelas. A HE fica inconsistente após recomposição, bloqueio 1. `app/ponto/juiz_batida.py:1068-1097`. |
| Par herdado da véspera | Divergência entre dia original e dia pago produz conservação. `app/ponto/juiz_batida.py:873-874`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:391`. |
| Dia autorizado | O controle B3 prende 390 trabalhados, 30 HE e 30 HE noturna. `app/ponto/tests/test_intervalo_reducao_f9.py:55-67`. |
| Dia L-084 | A decisão devolve a valoração histórica. `app/ponto/juiz_batida.py:895-925,1131-1132`. |

A base da HE inclui a parcela que pode virar HE paga. A conservação deve conferir o trabalho normal, a HE paga e a cauda trabalhada pendente como parcelas distintas de minutos. `app/ponto/motor_calculo_v2.py:282,3276-3296`.

## 5. HE e noturno adicionais

Existem dois aumentos explicitamente previstos pelo contrato.

- Na pausa fixa parcialmente alcançada, o caso C71 entrega 450 trabalhados, 30 descontados e 90 HE, preservando 60 fora da janela. Há aval expresso para o desconto parcial e o excedente normal. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:380`, `app/docs/PROMPTS.md:3990`.
- Na parte fechada da jornada aberta noturna, R1 passa a pagar o adicional correspondente. O teste exige 360 trabalhados e 180 noturnos. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:81-101`.

Os aumentos indevidos ou inconsistentes identificados são os dos bloqueios 1 e 2. A incidência em colaboradores reais está [nao verificado].

## 6. Publicação L-084

**A linha nova da janela está protegida contra duplicação pelos dois ramos.** A pontualidade prevalece, e as demais linhas conservam sua ordem relativa. `app/ponto/motor_calculo_v2.py:1845-1873,2322-2343`.

A lista e as pendências são reiniciadas por cálculo. A composição mensal usa o dia do juiz e mantém as referências dos períodos. `app/ponto/motor_calculo_v2.py:2620,2743-2744,2839-2857`.

| Leitor | Resultado |
|---|---|
| `cxr_na_lista` | Aceita `causa` e os campos da L-084, filtra a competência e conta repetidos. `app/ponto/services/cxr_na_lista.py:30,79-113`. |
| Espelho | O filtro de chegada acima do teto exige a causa específica. `app/ponto/services/espelho.py:1319-1321`. |
| `janela_he` | `pontas_do_relato` exige a expressão `janela de HE` na causa. `l084_do_dia` fica fora. `app/ponto/janela_he.py:355-360`. |
| `e6_oraculo` | Consome o conjunto dos dias publicados. `app/ponto/management/commands/e6_oraculo.py:170-171,194-195`. |

Os testes cobrem precedência, dois pares, madrugada, ausência de mapa e ausência de nova pendência. `app/ponto/tests/test_l084_acusa_com_dia.py:65,85,112,137`.

Ressalva F3. A unicidade absoluta de todas as acusações de pontualidade do mesmo dia permanece sem garantia. Equivalência monetária de toda a frota nessa mudança [nao verificado].

## 7. As cinco asserções antigas de x_11

| Nº | Conta pela regra | Conferência na f11 |
|---|---|---|
| 37 | 721 − 60 = 661 min. Uma casa decimal = 11,0 h. | **Correta.** Fotografia 12,0, autoridade 11,0, igualdade com payload preservada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:98,120-124`. |
| 38 | Assumido (420 − 60) ÷ 52,5 = 6,857142857 h. Folga 420 ÷ 52,5 = 8 h. | **Correta.** CLT explícita e controle adicional do turno normal com os mesmos marcos. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-89,188-198`. |
| 39 | Fatia A 480 ÷ 52,5 = 9,14. Fatia B 420 ÷ 52,5 = 8,00. Soma 17,14. | **Correta.** Preserva a rejeição de 16,00. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,203-209`. |
| 40 | PDF deve entregar 17,14, pela mesma conta. | **Correta.** `app/ponto/tests/test_regua_por_fatia_na_janela.py:223-224`. |
| 42 | Prorrogação ligada 480 ÷ 52,5 = 9,14. Desligada 420 ÷ 52,5 = 8,00. | **Correta.** Conserva a pergunta da lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:669-673,691,709`. |

As cinco expectativas têm fundamento na L-020, L-032 e L-035. `app/docs/LEIS.md:71,82,85`.

Outras alterações dos selos antigos:

- Déficit de um minuto passa a ser indenizado por força do complemento da L-031. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/docs/LEIS.md:80`.
- O selo do mínimo cadastral acompanha a chamada até o juiz e continua exigindo o piso legal. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:201-206`.
- O selo do escritor noturno passa a exigir o transporte do abatimento decidido. `app/ponto/tests/test_noturno_sitio_unico.py:154-158`.
- A alteração da catraca de 9/54 para 8/53 registra a mudança da composição. A contagem independente e a mordida da catraca inteira estão [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:134-136,537,563`.

A expectativa de B1 com flag verdadeira merece tratamento próprio, pelo bloqueio 3. `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`.

## 8. Exportadas, guarda, batidas e banco

A mudança financeira alcança o fechamento pelos escritores existentes de `DiaPago`. `app/ponto/services/fechamento.py:1514-1544`, `app/ponto/services/dia_pago.py:202-208,356-365`.

A guarda da competência 09 permanece definida e reconfirmada no caminho de escrita. `app/ponto/services/fechamento.py:39-45,1106-1130`.

Competência entregue fora de `GUARDA_COMPETENCIA` pode passar pelo recálculo vigente da L-113. A integridade das exportadas exige comprovação no DIFF. `app/ponto/services/fechamento.py:755-774,1932-1944`.

O juiz financeiro consulta perguntas validadas. A consulta localizada é de leitura. `app/ponto/juiz_batida.py:483-499`. Alterações efetivas em batidas, atas, banco ou exportadas em produção [nao verificado].

## 9. DIFF obrigatório na sombra de 10, 11 e 12

A comparação deve usar os períodos do fechamento e os pares da autoridade. A opção `--intervalos-f5` publica R1/R2 e uma ponta quando essa alimentação está presente. `app/ponto/management/commands/diff_calculador.py:50-61,301,440-467,539-570`.

Separar por empresa, competência, colaborador, dia do juiz, dono e rubrica:

1. **B1 fixa** integral, parcialmente alcançada e fora da presença. `app/ponto/juiz_batida.py:479-480,285-322`.
2. **B1 duração/R2** diurno, misto, inteiramente noturno, base insuficiente, cauda diurna e dia até quatro horas. `app/ponto/juiz_batida.py:262-272,343-356`.
3. **Pausa batida** déficit exato, segundos reais, duas marcas abaixo do piso e múltiplas pausas. `app/ponto/juiz_batida.py:505-518,294-322`.
4. **Uma ponta** com e sem validação, base até 240, 241–360 e acima de 360, flag verdadeira e falsa. `app/ponto/juiz_batida.py:313-318,481-501`.
5. **R1** crédito novo, parcela anteriormente paga, conflito, composição recusada e HE preservada após recomposição. `app/ponto/motor_calculo_v2.py:2920-3008`.
6. **Conservação** L-084, folga, véspera, ausência de vínculo, perfil divergente e famílias reservadas. `app/ponto/juiz_batida.py:867-936,968-974`.
7. **Financeiro** trabalhado, base da HE, pendente, HE50, HE100, splits noturnos, adicional noturno, indenização, pontualidade, DSR e banco. `app/ponto/motor_calculo_v2.py:282,317-364,3731-3820`.
8. **Competência entregue e guarda**, incluindo equivalência do gravado anterior e posterior. `app/ponto/services/fechamento.py:39-55,755-774`.

O dado de x_11 registra historicamente 2.853 dias R2 e redução de 171.180 minutos nas três competências. A reprodução desse universo na f11 está [nao verificado].

**Conclusão:** a retirada da tolerância na f11 está fundamentada pelos caminhos de produção localizados. Os três bloqueios restantes envolvem recomposição financeira, distribuição noturna e cumprimento literal da flag. `app/ponto/juiz_batida.py:270-272,316-318`, `app/ponto/motor_calculo_v2.py:2992-2998`, `app/docs/PROMPTS.md:3700`.

A inteira, a prova na sombra e o opus final permanecem [nao verificado].

## 19/12 05:45 · sessao 4d47b519559e · - · - · origem=Ronald (tmux)

**B3.** Contar períodos com decisão `DETERMINADO`, pausa `modo='duracao'`, `estado='B1'`, desconto positivo, segmentos vazios, `base_integral_noturna=True` e HE50+HE100 positiva. Medir HE total menos HE noturna pelos campos publicados, estratificando `saida_da_base_da_he` e `regua_noturna[0]`. (`app/ponto/juiz_batida.py:255-271`, `:326-357`, `:1133-1134`; `app/ponto/motor_calculo_v2.py:213-225`, `:235-263`, `:1147-1166`.)

**B5.** Observar a chamada real de `_valorar_pausa` para pausa fixa `UMA_PONTA` comprova que passou pela verificação de validação. Observar o retorno real de `_valoracao_intervalo_main` permite comparar o déficit histórico com `minutos_intrajornada_indenizada`. Na composição aberta, o histórico pode estar ausente. Estratificar flag, base efetiva bruta até/acima de 360, déficit publicado e histórico conhecido. O DIFF externo responde pelo delta de HE. (`app/ponto/juiz_batida.py:244-252`, `:285-323`, `:465-516`, `:758-783`, `:1131-1135`; `app/ponto/motor_calculo_v2.py:2138-2153`, `:2977-2986`.)

**Saldo do split misto.** Sem cauda, a base mista é aferível por `0 < minutos_noturnos_relogio < _trabalhado_da_base_da_he(p)`, juntamente com o predicado de duração B1, HE positiva e flag integral falsa. Com cauda, a decisão publica descontos de base e noturno total, permitindo limites mediante o medidor existente `minutos_noturnos_dos_intervalos`. Os casos cuja mistura não puder ser comprovada devem aparecer como desconhecidos. (`app/ponto/motor_calculo_v2.py:121-196`, `:235-243`, `:282-286`; `app/ponto/juiz_batida.py:343-357`.)

Os testes escritos ilustram B3, saldo misto e B5. (`app/ponto/tests/test_intervalo_reducao_f9.py:55-80`, `:96-106`.) Execução dos testes, incidência na sombra e deltas contra a main [nao verificado].

## 19/12 05:45 · sessao dd032ec26bb5 · - · - · origem=Ronald (tmux)

- **B1:** observar a chamada real a `_jornada_do_dia` durante `MotorPlantao.calcular_periodo`, incluindo quando o excedente calculado termina em zero. O ponto é `app/ponto/motor_calculo_v2.py:3275`. O teste f9 afirma 120 minutos HE50 e 840 HE100 em seu caso nominal. `app/ponto/tests/test_intervalo_reducao_f9.py:20`. Execução histórica do teste e minutos da main [nao verificado].
- **B2:** selecionar `Motor12x36`, excluindo `MotorIntermitente`, e ler `composicao_aberta` no portador. `app/ponto/motor_calculo_v2.py:2959`, `app/ponto/motor_calculo_v2.py:2986`, `app/ponto/juiz_batida.py:1098`.
- A ausência de decisão vigente difere da ausência de registro. `app/ponto/models.py:1315`, `app/ponto/motor_calculo_v2.py:1588`. A dobra efetiva é publicada por `feriado_em_dobra` e `_feriado_dobra_no_dia`. `app/ponto/motor_calculo_v2.py:1045`, `app/ponto/motor_calculo_v2.py:4091`.
- O DIFF interno confronta motor e calculador, excluindo rubricas recusadas. `app/ponto/management/commands/diff_calculador.py:589`. O delta entre árvores exige a coleta externa com insumos idênticos [nao verificado].

## 19/12 05:45 · sessao 43e43092348d · - · - · origem=Ronald (tmux)

B4 pode ser observado sem lavrar:

- `pendencia_credito`, `parcelas_referencia` e `credito_com_autoridade` são publicados em `app/ponto/juiz_batida.py:1111-1131`. Referência vazia deixa o crédito desconhecido.
- O crédito histórico é a soma de `parcela['referencia']['trabalhado']` das parcelas `creditada=True`. O motor gera essas parcelas em `app/ponto/motor_calculo_v2.py:2950-2984` e entrega o crédito final em `portador.minutos_trabalhados`, em `:3002-3017`. Compare os valores observados para distinguir perda integral e parcial.
- O trabalho normal que chega à lavra é somado por jornada em `app/ponto/services/dia_pago.py:195-210`. Compare adicionalmente a soma de todas as parcelas de referência ao trabalho normal observado no mesmo dia.
- `rubricas_por_dia` publica a recusa em `app/ponto/calculador/alimentacao.py:601-617`. O DIFF considera recusa a ausência da rubrica ou `bool(rubrica.nao_decide)` em `app/ponto/management/commands/diff_calculador.py:444-467`. A ausência exige registro separado de eventual perda financeira.
- `InsumosDoDono` permite agrupar pelo dono usando a lista de cadastro × realidade já produzida pelo motor, conforme `app/ponto/management/commands/e6_oraculo.py:113-196` e `app/ponto/management/commands/diff_calculador.py:459-466`.
- O DIFF local compara motor e calculador, exclui rubricas cegas e apresenta deltas em horas, conforme `app/ponto/management/commands/diff_calculador.py:568-623`. O contraste main × f11 exige coleta das duas árvores.

Incidências reais e deltas da sombra [nao verificado].

## 19/12 05:43 · sessao b89f190a83fd · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: completar a revalidacao sob C e isolar a releitura posterior a lavra | onde: app/chamados/reconciliador.py:1141-1170

## 1. Corrida que reprovou a j3

**Fechou para o contraexemplo de x_5.**

| Intercalamento | Resultado na c10 |
|---|---|
| C2 lê B vivo | Dispensa inicialmente os vetos exclusivos de emissão. |
| Outra transação encerra B por dedup, conservando T | C2 espera pela trava do colaborador. |
| Outra transação confirma | C2 relê B encerrado. |
| Os vetos de emissão permitem prosseguir | `_outra_cobranca_responde()` encontra T e devolve `False`. |

Fonte: `app/chamados/reconciliador.py:1111-1152`.

O sentido inverso também funciona quando alcança a trava. B encerrado na primeira leitura e vivo na segunda passa a ser destino da costura. Os testes A, B e C exigem, inclusive, o número de renascimentos registrado na trilha. `app/chamados/tests/test_emissao_reemite_c2.py:477-555`.

O placar fornecido em x_8 registra a aprovação do controle e a morte dos mutantes correspondentes. Execução independente [nao verificado].

### BLOQUEIA 1 — A autorização de emissão ainda pode estar vencida

Quando B está encerrado **nas duas leituras**, `_vetada(False)` roda somente antes da aquisição da trava. A condição `_era_costura and not _costura_no_vivo` impede sua reaplicação. Depois da lavra existe exatamente a mesma condição. `app/chamados/reconciliador.py:1114,1148,1167`.

Contraexemplo concreto:

1. Dia 25/08/2026, empresa com corte 21, B encerrado pelo sistema, régua válida e marco de saída apagado. O dia pertence à competência 09/2026 e passa pelo piso. `app/ponto/janelas.py:36-46`, `app/ponto/services/cartorio.py:324,366-379`.
2. C2 lê os vetos e recebe autorização. O administrador muda o corte da empresa para 28 pela porta existente. O mesmo dia passa à competência 08/2026, abaixo do piso. `app/colaboradores/views.py:550-578`, `app/colaboradores/services/estrutura.py:18-22`.
3. C2 adquire C, encontra B ainda encerrado e nenhuma outra cobrança viva. Continua sem reaplicar o piso. `app/chamados/reconciliador.py:1142-1152`.
4. Com competência destrancada e demais guardas satisfeitas, `abrir` pode renascer B. A porta de renascimento consulta tranca, régua e premissa, porém dispensa o piso da emissão. `app/chamados/models.py:1005-1024,1105-1126,1419-1464`.

O resultado é uma cobrança renascida abaixo do piso. O escritor de cadastro e o reate são caminhos de produção. Ocorrência efetiva desse intercalamento [nao verificado].

### Os sete vetos pedidos

Todos passam pela mesma janela quando B permanece encerrado.

| Veto | Alteração intermediária e consequência possível |
|---|---|
| Piso | Mudança do corte descrita acima. O nascimento ou renascimento pode prosseguir. `app/chamados/reconciliador.py:1043-1044` |
| Protesto | Cartório substitui protesto cobrável por `FURO_PRE_ADOCAO`, mantendo veredito `furo`. A porta de nascimento pode aceitar esse veredito, apesar da proibição do emissor. `app/ponto/supra_juiz.py:385-388`, `app/escala/models.py:1770,1927`, `app/chamados/reconciliador.py:1070-1074,1291-1295` |
| Parcial | A ata passa a declarar cobertura parcial destinada somente à lista. O cartório veta a emissão, mas C2 conserva a autorização anterior. `app/ponto/services/cartorio.py:450-455,2076-2095,2147-2152`, `app/chamados/reconciliador.py:1079-1089` |
| Ausência | Nasce ausência integral pendente. A regra de cobrança já suspende o dia, enquanto a premissa de renascimento pergunta pelo efeito de folha, que exige aprovação. `app/ponto/services/ausencia.py:466-478`, `app/ponto/turnos.py:2599-2608`, `app/chamados/models.py:1401-1403,1452-1454` |
| Isento | O DP liga o passe livre. C2 continua usando a instância antiga de `colab`. O receiver posterior silencia o chamado, preservando seu estado. `app/colaboradores/views.py:181-185`, `app/core/constants.py:13-19`, `app/chamados/services/silencio_isentos.py:44-50` |
| Veto de célula | A consulta anterior recebeu `None` e a célula passou a vetar. A porta de nascimento e a premissa de renascimento barram diversos desses casos. A equivalência integral entre essas guardas e `celula_veta_cobranca` [nao verificado]. `app/ponto/marcos.py:166-210`, `app/chamados/models.py:1204-1217,1376-1403` |
| Régua | A régua passa a degenerada ou suspeita. `abrir` e o renascimento consultam novamente o juiz canônico, protegendo o nascimento se o veto persistir. `app/chamados/models.py:1068-1072,1115-1120,1227-1244` |

A ausência integral **aprovada** também possui proteção posterior na premissa. A combinação de ausência pendente com ata ainda furada merece o RED específico. `app/chamados/juizes.py:520-546`.

Essa janela já existia na main, conforme o lado removido de x_1. A c10 acrescenta proteção à mudança de estado de B, mas deixa incompleto o compromisso D1 de decidir sob C para quem chega a `abrir`. Por isso considero o conjunto um único bloqueio. Dinheiro errado, minutos afetados e cobrança indevida efetivamente persistida em produção [nao verificado].

A cerca do alcance novo também continua antes da trava, inclusive com memo de instância para competência entregue. Uma exportação intermediária permanece uma janela possível. Efeito efetivo sobre gravado ou TXT [nao verificado]. `app/chamados/reconciliador.py:932-943,1118-1119`, `app/folha/views.py:157`.

## 2. Registro de colaboradores travados

| Situação | Resultado |
|---|---|
| Rollback de `atomic` aninhado | O registro acompanha o savepoint. Há selo específico. `app/chamados/services/trava_do_colaborador.py:32-41`, `app/chamados/tests/test_e1_v13_ordem.py:120-135` |
| Commit ou saída do atomic | O leitor devolve vazio fora de atomic e os sentinelas são funções sem efeito. `app/chamados/services/trava_do_colaborador.py:48-62` |
| Outra conexão ou alias | O registro pertence à conexão selecionada por `transaction.get_connection(using)`. As chamadas da c10 e da catraca utilizam o default. `app/chamados/services/trava_do_colaborador.py:55-84`, `app/chamados/models.py:3301-3306` |
| Colaborador inexistente | Pode constar como travado sem linha adquirida. O próprio contrato do registro documenta essa condição. `app/chamados/services/trava_do_colaborador.py:40-41,55-58` |

### FILA 13 — Savepoint manual

Contraexemplo: abrir um savepoint manual, adquirir C pela primeira vez dentro dele e executar `savepoint_rollback`. O Django não inclui o identificador desse savepoint manual na associação dos callbacks. O sentinela pode sobreviver à trava desfeita. A própria ferramenta de backfill documenta e trata essa diferença. `app/chamados/management/commands/backfill_fio_morto_e4b.py:573-576`.

Nos dois produtores de savepoint manual encontrados, os colaboradores são travados anteriormente ao savepoint. `app/chamados/services/limbo_folgas.py:267-270`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:322-336,475-489`.

Produtor pertinente de falso positivo que alcance C2 [nao verificado]. Troca de schema dentro da mesma transação com PK coincidente também permanece [nao verificado].

### Atomicidade de `_ja_travado`

Com registro válido, existe uma transação envolvente mantendo C. `abrir` possui atomic próprio e a costura toma novamente C e relê a pergunta e o destino. `app/chamados/models.py:998-1024`, `app/chamados/services/fio.py:1177-1188,1035-1050`.

A serialização do nascimento está protegida nesse ramo. O isolamento de falhas SQL apresenta a brecha abaixo.

## 3. Lavra do contexto e ordem das travas

A marca `tentou_lavrar` é colocada antes da chamada ao cartório. Depois dela, C2 atualiza a classificação nos dois sentidos. Se a lavra levantar exceção capturada e a conexão continuar utilizável, a releitura também acontece. `app/chamados/reconciliador.py:892-907,1153-1170`.

Permanece a autorização vencida quando B continua encerrado após a lavra, conforme BLOQUEIA 1.

### Ordem de aquisição

O cartório reconhece a chegada com C adquirido e Empresa ainda livre. Lavras ordinárias podem prosseguir. Quando a lavra exige Empresa, o cartório desfaz a unidade e agenda outra execução após commit. `app/ponto/services/cartorio.py:1055-1068,1082-1095,1735-1738,2421-2447,2495-2499`.

| Chamador | Conferência |
|---|---|
| Batida | Pode adquirir C previamente no retratador. `app/chamados/reconciliador.py:726-747,1830-1831` |
| Emissão | C precede o universo das disputas e chamados. Há savepoint envolvendo o reate. `app/chamados/services/disputa_emissao.py:490-504,704-720` |
| Encerramento do filho | Executa o reconciliador após commit. `app/chamados/signals.py:397-403` |
| Cron do reconciliador | Consulta as órfãs como vigia. `app/chamados/management/commands/reconciliar_chamados.py:113-114` |
| Reate | Captura exceções individualmente. `app/chamados/reconciliador.py:1953-1958` |

Ciclo novo demonstrado de Empresa contra Colaborador [nao verificado]. Há mudança real de caminho para a costura que chega sem C e precisa lavrar, pois agora pode cair no adiamento do cartório. Efeito prejudicial desse adiamento [nao verificado].

### BLOQUEIA 2 — Nova releitura SQL sem savepoint na batida

Contraexemplo condicionado a falha SQL:

1. A aprovação de justificativa toma C, trava J e registra a batida de saída dentro do mesmo atomic. `app/ponto/services/justificativa.py:283-318,362-367`.
2. O receiver alcança uma órfã de outro dia, com B vivo e ata sem lâmpadas. C2 entra em `nullcontext()` porque já possui C. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1141,1159`.
3. Após a tentativa de lavra, a **nova consulta** em `:1164` sofre erro SQL, por exemplo cancelamento da consulta pelo PostgreSQL.
4. O reate captura a exceção sem desfazer savepoint próprio. A transação da aprovação pode permanecer abortada. A próxima consulta da aprovação falha e o atomic devolve a batida junto com a aprovação. `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:373-397`.

A classe de falha possui precedente e RED específico no reconciliador. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

O ponto de falha em `:1164` foi acrescentado pela c10. Classifico como bloqueio pela nova exposição no caminho da batida. Execução desse contraexemplo e frequência de erro SQL em produção [nao verificado].

## 4. BATIDA

- **Pode esperar.** Na costura sem C, a trava passou a anteceder a preparação do contexto. O alertador pode obrigá-la a esperar antes mesmo da lavra. `app/chamados/reconciliador.py:1141-1159`, `app/chamados/tests/test_emissao_reemite_c2.py:327-384`.
- **Pode falhar.** O BLOQUEIA 2 demonstra a nova fronteira de falha SQL quando existe atomic envolvente.
- **Pode perder a gravação da tentativa dentro do atomic.** A aprovação avulsa possui rollback integral diante da exceção. `app/ponto/services/justificativa.py:393-397`.
- Na costura sem posse anterior de C, o atomic acrescentado protege as consultas do novo bloco contra propagação de transação abortada. `app/chamados/reconciliador.py:1141-1184`.

Perda silenciosa de batida de chão causada pela volta, impasse observado e latência em produção [nao verificado].

## 5. Gerador da régua e selo AST

O gerador é uma adaptação explícita ao censo sintático. `_corpo_proprio` exclui funções aninhadas e inclui os nós da expressão geradora. `app/chamados/tests/test_o261_veto_na_porta.py:160-169`.

A cada `next(_reguas)`, Python avalia novamente `vinculo_do_emissor` e `motivo_do_veto`. A expressão não armazena a resposta anterior. Na costura viva, nenhum `next` é executado. `app/chamados/reconciliador.py:1036-1039,1103-1108`.

O import passou a acontecer antecipadamente. Fora essa diferença, o comportamento ordinário das consultas é equivalente ao da chamada direta. `app/chamados/reconciliador.py:1038-1039,1104`.

**A pergunta do selo continua respondida com verdade.** Existe uma cópia da consulta do veto antes de pedir `abrir`, exatamente o que a allowlist declara. O gerador mantém essa ocorrência visível ao contador. `app/chamados/tests/test_o261_veto_na_porta.py:52-53,203-232,292-295`.

O censo da parcial também enxerga a função local, pois usa `ast.walk` sobre a função externa. `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:374-409`.

## 6. Comparação dos vetos com a main

Conferida a sequência removida de x_1 contra o corpo presente na cópia.

| Guarda | Emissão | Costura no vivo |
|---|---|---|
| Piso | Exigido | Dispensado |
| Isenção | Exigida | Exigida |
| Ausência | Exigida | Exigida |
| Protesto | Exigido | Dispensado |
| Parcial | Exigida | Dispensada |
| Célula | Exigida | Exigida |
| Régua | Exigida | Dispensada |

Fonte da sequência atual: `app/chamados/reconciliador.py:1042-1108`.

A ordem e os predicados são equivalentes em uma fotografia estável. A diferença na costura é a eliminação da consulta inútil de protestos que a main executava mesmo com B vivo. O motor e a cerca continuam depois desses vetos. A consulta de cobrança concorrente foi acrescentada pela obra. `app/chamados/reconciliador.py:1070-1074,1114-1152`.

A divergência temporal está concentrada no BLOQUEIA 1.

## 7. Testes, dublê e tetos [nao verificado]

**Os novos selos mordem pela regra que exercitam.**

- A exige fechamento por dedup e zero renascimento de B.
- B exige costura no renascido e exatamente um renascimento.
- C exige que o piso impeça o renascimento mesmo sem T.
- O selo da lavra exige fechamento síncrono de B, preservação de T e prova de que C estava registrada durante a tentativa.

`app/chamados/tests/test_emissao_reemite_c2.py:496-587`.

O placar fornecido registra quatro REDs correspondentes e a morte dos quatro mutantes. A lacuna é que nenhum deles mantém B encerrado nas duas leituras enquanto altera um veto de emissão. Tampouco o selo da lavra provoca exceção ou executa o cartório completo. `app/chamados/tests/test_emissao_reemite_c2.py:264,496-587`.

**Asserções antigas:** x_2 acrescenta testes e adapta o dublê, preservando as asserções anteriores. No diff inteiro, C14, C15 e o teste da API mudam expectativas conforme a eleição e o envelope aprovados. `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173`.

**Dublê de memória:** continua exigindo passagem pelos protestos, chamada única de `abrir` e costura do destino. O `lambda *a, **kw` descarta o callback de lavra, portanto esse selo jamais certificará a revalidação posterior à lavra. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.

**Tetos:** 224 e 32 continuam declarados, com o contador real em torno de `registrar_batida`. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296,404-414,519-534`.

A economia da consulta de protestos no vivo e o retorno barato anterior à trava são confirmados pelo código. Os números efetivamente medidos nesses dois casos [nao verificado]. `app/chamados/reconciliador.py:1070-1074,1114-1152`.

## 8. Restante do diff

Os 16 hashes de conteúdo calculados na cópia coincidem com os prefixos dos blobs finais de x_1. Identidade integral do commit e comparação direta com a árvore Git da main [nao verificado]. [nao verificado]

Conferidas as entregas principais:

- Escritor compartilhado pelas duas fronteiras. `app/api/views.py:1938-1944`, `app/ponto/views.py:1639-1648`.
- Eleição delegada ao C8 e envelope identificado pelo dia. `app/ponto/services/justificativa.py:29-40,105-121`.
- Releitura da pendente sob trava e rollback por vinculação incompleta. `app/ponto/services/justificativa.py:127-180`.
- Ícones e formulário direcionados às cobranças vivas. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/ponto/views.py:1585-1614`.

O julgamento de x_6 sobre essas entregas permanece. Igualdade financeira antes/depois e suite integral da c10 [nao verificado]. [nao verificado]

## 9. Classes e filas

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum novo. Os predicados consultados continuam pertencendo aos juízes existentes. `app/chamados/reconciliador.py:1038-1108,1124-1137` |
| Segundo escritor | Nenhum novo na c10. Nascimento e costura continuam nas respectivas portas. `app/chamados/reconciliador.py:1171,1215` |
| Relógio fora da borda | A reaplicação do veto parcial lê o instante do julgamento em curso. Fora dele, conserva a leitura de relógio anterior. `app/ponto/services/cartorio.py:105-111,398,455` |
| Derivação paralela do dia | Nenhuma acrescentada pela c10. `app/chamados/reconciliador.py:1028-1033,1209-1215` |
| Órfão deixado pela volta | Sentido inverso corrigido quando chega à trava. Uma recusa barata anterior à trava continua possível pelo contrato D1. `app/chamados/reconciliador.py:1114-1119,1145-1152` |
| Comentário falso causado pela volta | A afirmação de que a leitura barata só autoriza recusa é contrariada pelo caso terminal → terminal. Integra BLOQUEIA 1. `app/chamados/reconciliador.py:1139-1149` |

**Mudança nas filas anteriores:**

- FILA 12 resolvida no intercalamento coberto por D3. `app/chamados/tests/test_emissao_reemite_c2.py:515-532`.
- FILA 7 permanece parcialmente, pois a lavra real continua sem certificação concorrente. `app/chamados/tests/test_emissao_reemite_c2.py:557-587`.
- A nova exposição SQL amplia o problema transacional anteriormente identificado na FILA 10, agora com um ponto introduzido pela volta, classificado como BLOQUEIA 2.
- Nenhuma outra fila anterior ganhou evidência suficiente de mudança de classe. A frequência de reenvio após rejeição continua [nao verificado], inclusive no anexo x_10.

A contagem do resumo considera dois bloqueios atuais e uma fila nova.

**Próximo passo:** manter a recusa barata e exigir autorização atualizada para emissão ou renascimento, inclusive após lavra com B terminal nas duas leituras. Selar a falha SQL no ramo pré-travado, preservando os tetos 224 e 32. `app/chamados/reconciliador.py:1114-1170`.

Verificação realizada somente por leitura da cópia e do material fornecido. Nenhum teste executado nesta revisão. Resultados independentes em PostgreSQL [nao verificado]. [nao verificado]

## 19/12 05:18 · sessao 6348eb2b9285 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | proximo: certificação Code e opus verificador | onde: app/ponto/turnos.py:1974.

### D1 e D2 — cura

- Os escritores passaram a usar `dono_aberto` e `dono_orfa`, e o leitor usa `dono_aberto`. O diff contém exclusivamente as três substituições de rótulo. `app/ponto/turnos.py:1974`, `:1976`, `:1988`.
- O registro passou para `_materializar_fecho_com_aviso`, preservando classe, expressão, ordinal e motivo. `app/ponto/tests/test_contract_no_batida_date.py:367`.
- A classe **P** continua correta. A função recebe `dia` já decidido e compara a data civil da saída para preencher `cross_meianoite`. `app/ponto/turnos.py:1178`, `:1182`, `:1559`.

### D3 — RED-CERTO

Executei os métodos originais dos selos sobre a árvore `app/`, carregados por AST com `unittest.TestCase`, sem importar Django. [nao verificado]

| Selo | Base | Cura | Mutante |
|---|---|---|---|
| Status literal (`app/chamados/tests/test_contract_status_literal.py:70`) | RED | Verde | RED |
| Registro por sítio (`app/ponto/tests/test_contract_no_batida_date.py:437`) | RED | Verde | RED |

**Mutantes executados em memória**

- D1. Restaurar os três rótulos antigos. O selo acusa novamente `app/ponto/turnos.py:1974` e `:1988`.
- D2. Restaurar o escopo `parear_turnos` no registro. O selo acusa um sítio sem registro e um registro obsoleto. `app/ponto/tests/test_contract_no_batida_date.py:367`, `:437`.

**Medição AST antes e depois**

| Contador | Antes | Depois |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações | 47 | 47 |
| Funções na composição | 60 | 60 |
| Arquivos examinados | 804 | 804 |
| Ilegíveis | 0 | 0 |

O resultado integral do censo apresentou SHA-256 idêntico nas duas medições. As três catracas existentes passaram. `app/core/medida_turno_do_par.py:335`, `app/core/tests/test_medida_turno_do_par.py:499`, `:525`, `:555`.

### D4 — censo de leitores

A busca textual na cópia localizou todos os usos de `votos` dentro de `_compor_fechos_adiados`. Nenhum outro leitor, teste ou mutante refere os rótulos antigos. As referências externas encontradas nomeiam a função. `app/ponto/turnos.py:1942`, `:2073`, `app/core/tests/test_medida_turno_do_par.py:158`.

### Entrega

- Diff restrito a quatro linhas nos dois arquivos autorizados. `app/ponto/turnos.py:1974`, `app/ponto/tests/test_contract_no_batida_date.py:367`.
- Juízes novos e testes novos = 0. LEI-AKITA preservada. [nao verificado]
- `git diff --check` limpo. HEAD conferido na base solicitada. Ausência de bytecode e `__pycache__` conferida por `find`.
- Suíte Django inteira após a cura e certificação final pelo Code e opus [nao verificado]. [nao verificado]

## 19/12 05:17 · sessao 6faea2b6b846 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 9 | proximo: executar a sonda de leitura na sombra | onde: app/docs/BACKLOG.md:2079,2137,2139,2141,2170,2410,2475,2512,2536

## Resultado da leitura

| Obra | BACKLOG atual | Sonda | Estado na main |
|---|---:|---|---|
| V3-ALIMENTACAO-VAZIA | 2079 | SIM | CURADA no caso original |
| NOTURNO-A-ACHADOS-OPUS-V10B | 2137 | SIM | Cura parcial |
| PARTIDO-HE-NOTURNA-SAIDA-BRUTA | 2139 | SIM | Aberta |
| INTERVALO-12X36-PAUSA-ENTRE-PARES | 2141 | SIM | Aberta |
| PORTA-DO-RESOLVER-CONFERE-OFERTA | 2170 | NÃO | Aberta |
| RELAVRA-11-DOS-50 | 2410 | NÃO | Reversão [nao verificado] |
| INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | 2475 | NÃO | Cura parcial |
| PORTA-EXPORT-FOTO-NAO-INVALIDA | 2512 | NÃO | Aberta |
| V2-I2-FILA | 2536 | SIM | Cura parcial |

Referências das linhas na tabela em `app/docs/BACKLOG.md`. As provas de código e testes seguem abaixo.

A cópia está identificada pelo hash informado. A confirmação independente do commit pelo Git ficou indisponível porque a cópia não contém os metadados do repositório. [nao verificado] [nao verificado]

As contagens atuais de colaboradores e dias das três competências ainda são [nao verificado]. Foram inspecionados os testes existentes, cuja execução também permanece [nao verificado]. [nao verificado]

## 1. V3-ALIMENTACAO-VAZIA

**BACKLOG:** `app/docs/BACKLOG.md:2079`.

**CURADA no caso original de ausência de pares.**

A validação de procedência passou a distinguir os dias com contribuições financeiras efetivas dos dias sem rubricas. A recusa de rubrica sem dono continua existindo. `app/ponto/services/dia_pago.py:285-338`.

O calculador também passou a visitar explicitamente os dias bloqueados pelo motor, incluindo-os no universo das rubricas. `app/ponto/calculador/alimentacao.py:533-544`.

**Provas:**

- O teste `test_c10_R5_sem_pares_grava_as_duas_linhas_de_ajuste` verifica rubricas vazias e a existência dos ajustes motor e oráculo, sem falha técnica. `app/ponto/tests/test_feriado_um_juiz.py:596-606`.
- O teste de saída antecipada sem procedência mantém a recusa. `app/ponto/tests/test_feriado_um_juiz.py:531-540`.

**Medir por competência:**

- Colaboradores para os quais `rubricas_por_dia` devolve vazio.
- Dias cobertos pela apuração desses colaboradores.
- Quantos desses colaboradores continuam sem linha de ajuste do oráculo.

**SIM.** As autoridades são `insumos_do_calculador` e `rubricas_por_dia`, alimentadas pelo resultado real do fechamento. `app/ponto/calculador/alimentacao.py:322,416`; `app/ponto/services/fechamento.py:1514-1524`.

A causa histórica da ausência de uma linha lavrada permanece [nao verificado].

## 2. NOTURNO-A-ACHADOS-OPUS-V10B

**BACKLOG:** `app/docs/BACKLOG.md:2137`.

**CURADA parcialmente.**

A grade passou a ler as pontas efetivamente recortadas pelo motor. O teste da cauda noturna confirma essa leitura. `app/ponto/janela_he.py:203-310`; `app/colaboradores/tests/test_relogio_riscado_calendario.py:127-163`.

A regra de feriado no cálculo mensal recebe o dia da jornada resolvido pelo motor. `app/ponto/motor_calculo_v2.py:1039-1054`; `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:305-315`.

Continua sendo necessário conferir a divergência entre o dia lido pela janela e o dia publicado após a resolução de herança e virada. `app/ponto/motor_calculo_v2.py:2663-2695,2744-2748`.

**Medir por competência:**

- Dias cuja data da janela diverge do mapa `dia_da_jornada`.
- Dias em que a janela recorreu à data civil por falta de resposta do juiz.
- Dias em que essa diferença de data altera a resposta do predicado da dobra.
- Dias com acusação L-084 e recorte efetivo simultâneos.

**SIM.** As funções reais são `MotorBase._dia_do_turno_do_par`, `MotorBase._feriado_dobra_no_dia` e `recortes_da_janela_por_dia`. `app/ponto/motor_calculo_v2.py:1017,1039,1797-1809`; `app/ponto/janela_he.py:203`.

O efeito financeiro de uma correção integral e a preservação do gravado durante REGEN permanecem [nao verificado].

## 3. PARTIDO-HE-NOTURNA-SAIDA-BRUTA

**BACKLOG:** `app/docs/BACKLOG.md:2139`.

**Aberta.**

O Partido calcula o trabalhado pelas pontas efetivas. O split da HE noturna utiliza a saída bruta quando não existe `saida_da_base_da_he`. `app/ponto/motor_calculo_v2.py:3198-3209,1138-1143`.

**Medir por competência:**

- Colaboradores e dias do Partido com cauda recortada e split de HE realizado.
- Desses, quantos apresentam diferença de HE noturna quando o mesmo juiz recebe as pontas efetivas.

**SIM.** Observar a chamada verdadeira de `_aplicar_he_noturna` e chamar `he_noturna` com os mesmos insumos, modificando somente as pontas da comparação. `app/ponto/motor_calculo_v2.py:430-471,1127-1147,3445`.

O teste existente comprova a permanência do recorte da cauda no Partido. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:141-152`.

A diferença medida nesse split isolado ainda precisa ser confrontada com a rubrica final da jornada para quantificar a correção financeira. [nao verificado]

## 4. INTERVALO-12X36-PAUSA-ENTRE-PARES

**BACKLOG:** `app/docs/BACKLOG.md:2141`.

**Aberta.**

O `Motor12x36.calcular_periodo` calcula a intrajornada suprimida por par, considerando a pausa interna. `app/ponto/motor_calculo_v2.py:3044,3072-3093`.

O teste F10h caracteriza dois pares, 660 minutos trabalhados, 60 minutos suprimidos e 600 minutos de HE 100 de feriado. O teste que exige a correção para 660 minutos de HE continua marcado como `expectedFailure`. `app/ponto/tests/test_o280_bateria_da_lei.py:1625-1677`.

**Medir por competência:**

- Universo de dias 12x36 com par fechado.
- Dias com dois ou mais pares fechados, pausa entre pares reconhecida pelo núcleo e intrajornada indenizada pelo motor.

**SIM.** O motor fornece os períodos e a intrajornada. `minutos_do_oraculo` reconhece a pausa entre pares pertencentes ao mesmo dia da jornada. `app/ponto/calculador/nucleo.py:42,120-158`.

Essa contagem identifica candidatos ao defeito. O direito à pausa e o valor integral da correção precisam ser confirmados para cada caso. [nao verificado]

## 5. PORTA-DO-RESOLVER-CONFERE-OFERTA

**BACKLOG:** `app/docs/BACKLOG.md:2170`.

**Aberta. NÃO para reprodução integral.**

O POST delega diretamente para `veredito_celula`, que verifica impedimentos e pode materializar batidas ou ausências. `app/ponto/views.py:3651-3665`; `app/ponto/services/veredito_celula.py:349-384,480-508`.

O teste demonstra a ausência de oferta em dia sem pergunta e o sucesso do POST direto em dias sem pergunta. `app/ponto/tests/test_resolver_passa_na_frente.py:332-347,531-543`.

**Medida de leitura mais próxima:**

- Dias passados materializados, por colaborador.
- Dias com oferta atual falsa, sem tranca.
- Dias cuja oferta é desconhecida.

A autoridade é `resolver_dia_oferecido_nas_datas`, combinada com `dias_trancados(..., acervo=True)`. `app/colaboradores/services/calendario.py:218-265`; `app/chamados/juizes.py:1126-1135`.

A sonda reutiliza a apuração mensal quando o calendário solicita o motor. A reprodução exata da oferta histórica e a aceitação efetiva do POST continuam [nao verificado].

## 6. RELAVRA-11-DOS-50

**BACKLOG:** `app/docs/BACKLOG.md:2410`.

**NÃO.** A prova exigida envolve fotografia anterior à relavratura, execução e reversão. O comando fotografa os campos do mensal e recalcula. A lavratura substitui linhas de `DiaPago`. `app/ponto/management/commands/recalcular_fechamento.py:54-71,121-146`; `app/ponto/services/dia_pago.py:394`.

A lista completa dos 47 colaboradores e a conclusão da reversão estão [nao verificado].

**Medida de leitura mais próxima, nas três competências:**

- Colaboradores cujo fechamento recalculado diverge do mensal gravado.
- Dias com divergência de abono, previsto ou realizado onde existe resposta da grade.
- Dias cujo furo lavrado diverge do furo afirmável calculado.
- Dias com furo afirmável sem a correspondente linha lavrada.

As autoridades são `recalcular_fechamento_mes`, seu parâmetro `coletar_furos` e `por_dia_da_grade`. `app/ponto/services/fechamento.py:648-653,684-696,1140-1145`; `app/ponto/services/dia_pago.py:399-439`.

A identidade do TXT 11, os hashes 09/10, o INSS da relavratura e a reversão dos 47 permanecem [nao verificado].

## 7. INVALIDAR-PREVISTO-ALCANCA-EXPORTADA

**BACKLOG:** `app/docs/BACKLOG.md:2475`.

**CURADA parcialmente. NÃO para reprodução integral.**

`invalidar_previsto` passou a excluir as competências guardadas. A guarda depende também da presença da competência em `GUARDA_COMPETENCIA`. `app/ponto/services/fechamento.py:39-53,1932-1944,2019-2031`.

**Provas:**

- A edição real preserva o mensal e o hash da competência guardada. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99-120`.
- O teste da competência de outubro exportada fora da guarda confirma a invalidação de `previsto_em` e `derivado_em`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145-156`.

**Medida de leitura mais próxima:**

- Colaboradores com mensal exportado fora da guarda.
- Desses, quantos possuem carimbo preenchido e quantos já estão sem carimbo.
- Dias da janela potencialmente alcançada pelo carimbo mensal.

As autoridades são `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. `app/ponto/services/fechamento.py:1867-1889,1932-1944`.

O número de dias cujo valor efetivamente mudou após a edição e a causa do carimbo ausente estão [nao verificado].

## 8. PORTA-EXPORT-FOTO-NAO-INVALIDA

**BACKLOG:** `app/docs/BACKLOG.md:2512`.

**Aberta. NÃO para reprodução da mutação.**

`estado_da_porta` verifica o dia, a tentativa e o carimbo correspondente. A resposta `PRONTA` deriva dessa fotografia. `app/folha/porta_export.py:1367-1407`.

A medição real dos insumos está em `medir`. Ela executa testemunhas do espelho, PDF e TXT, incluindo uma conferência que percorre a frota. `app/folha/porta_export.py:374-378,532-554,690-701`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-78`.

**Medida de leitura próxima incluída na sonda:**

- Colaboradores em empresas cuja porta está `PRONTA`.
- Colaboradores cujo mensal foi tocado depois do carimbo.
- Colaboradores e dias cujo `DiaPago` foi lavrado depois do carimbo.

A sonda usa `estado_da_porta` e os timestamps dos registros, evitando outra apuração completa da frota. `app/folha/porta_export.py:1367-1407`; `app/inteligencia/models.py:81-96`; `app/ponto/models.py:385,483-484`.

Uma nova chamada de `medir` permitiria confrontar a fotografia com as falhas atuais. O toque posterior isoladamente não comprova alteração dos valores nem a permanência indevida do verde. [nao verificado] [nao verificado]

## 9. V2-I2-FILA

**BACKLOG:** `app/docs/BACKLOG.md:2536`.

**CURADA parcialmente.**

| Achado | Prova da cura na cópia |
|---|---|
| Esmeril contava períodos como dias | `app/ponto/services/esmeril_espelho.py:185-207`; `app/ponto/tests/test_esmeril_espelho.py:170-206` |
| Duplicação da dobra | `app/ponto/motor_calculo_v2.py:1994-2017`; `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385-395` |
| Predicado de dobra na releitura V3 | `app/ponto/calculador/periodo.py:794-796`; `app/ponto/tests/test_o280_bateria_da_lei.py:4542-4558` |
| Testemunha por data civil | `app/folha/porta_export.py:103-126`; `app/folha/tests/test_porta_do_export.py:362-423` |
| Banco e DSR comerciais | `app/ponto/motor_calculo_v2.py:3735-3795`; `app/ponto/tests/test_ramo2_heranca_vao.py:532-557` |
| Espelho e PDF por jornada | `app/ponto/services/espelho.py:54-88,360-366`; `app/relatorios/pdf_espelho.py:176-179`; `app/relatorios/tests/test_ramo2_c15_pdf.py:63-67` |

**SIM para os seguintes pontos:**

- Divergências do split entre as pontas brutas e as efetivas, usando `he_noturna`. `app/ponto/motor_calculo_v2.py:430,1127-1147`; `app/ponto/calculador/alimentacao.py:83-125`.
- Exposição ao guarda das 26 horas, usando `minutos_noturnos` e `MAX_TURNO_MIN`. `app/ponto/motor_calculo_v2.py:82-95,204`.
- Divergências entre o motor recalculado e o `DiaPago`, usando `dias_fora_do_dia_pago` e `he_acima_do_teto_por_dia`. `app/folha/porta_export.py:26-126,319-372`.
- Assinaturas A1/A6 do esmeril, alimentadas com o resultado mensal já calculado. `app/ponto/services/esmeril_espelho.py:79,165-207`.
- Ausência de dias do oráculo correspondentes aos do motor e diferenças em `horas_extras_100_noturna` nas datas comuns. `app/ponto/models.py:317-350`.

O limite de 26 horas também atua antes do cálculo, rejeitando o fechamento de determinados pares. `app/ponto/turnos.py:1430-1463`; `app/ponto/tests/test_o280_bateria_da_lei.py:2349-2366`. O alcance dos pares descartados antes de chegar ao motor permanece [nao verificado].

A causa das 184 falhas históricas de lavratura permanece [nao verificado].

## Sonda única

A sonda abaixo conserva a proteção transacional do anexo x_3. Calcula o fechamento uma vez por empresa e competência, reaproveitando resultados, fatias, splits e grade nas nove seções. A entrada utilizada admite explicitamente leitura sem lavratura. `app/ponto/services/fechamento.py:648-678,746,1383-1389`.

As testemunhas do espelho, calendário e esmeril alimentadas pela apuração mensal são identificadas como aproximações quando a chamada original possui outra janela ou alimentação. `app/folha/porta_export.py:76`; `app/ponto/services/espelho.py:388-406`; `app/ponto/services/esmeril_espelho.py:165-183`.

Execução e validação integral da sonda na sombra [nao verificado].

```python
import logging
import math
import traceback
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime, timedelta
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    resolver_dia_oferecido_nas_datas,
)
from chamados.juizes import dias_trancados
from escala.models import CelulaDia
from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from folha import export as folha_export
from folha import porta_export
from ponto import motor_calculo_v2 as mv
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)
from ponto.calculador.nucleo import (
    minutos_do_oraculo,
    periodos_do_resultado,
)
from ponto.calculador.regras import particionar_ft
from ponto.janela_he import recortes_da_janela_por_dia
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import espelho, fechamento
from ponto.services.dia_pago import por_dia_da_grade
from ponto.services.esmeril_espelho import assinaturas_do_colab
from ponto.management.commands.recalcular_fechamento import RUBRICAS

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")
HOJE = AGORA.date()
UM_DIA = timedelta(days=1)

OBRAS = (
    "V3-ALIMENTACAO-VAZIA",
    "NOTURNO-A-ACHADOS-OPUS-V10B",
    "PARTIDO-HE-NOTURNA-SAIDA-BRUTA",
    "INTERVALO-12X36-PAUSA-ENTRE-PARES",
    "PORTA-DO-RESOLVER-CONFERE-OFERTA",
    "RELAVRA-11-DOS-50",
    "INVALIDAR-PREVISTO-ALCANCA-EXPORTADA",
    "PORTA-EXPORT-FOTO-NAO-INVALIDA",
    "V2-I2-FILA",
)

logging.disable(logging.CRITICAL)


def dia(valor):
    return date.fromisoformat(valor) if isinstance(valor, str) else valor


def janela(ini, fim):
    return {
        ini + timedelta(days=i)
        for i in range(max(0, (fim - ini).days + 1))
    }


def numero(valor):
    if valor is None:
        return None
    if isinstance(valor, bool):
        raise TypeError("valor_numerico")
    n = Decimal(str(valor))
    if not n.is_finite():
        raise ValueError("valor_finito")
    return n


def diferentes(a, b):
    return numero(a) != numero(b)


def ler(funcao):
    try:
        with transaction.atomic():
            return funcao()
    except Exception as erro:
        return erro


def exigir(valor):
    if isinstance(valor, Exception):
        raise valor
    return valor


class Medicao:
    def __init__(self):
        self.universo = set()
        self.medidas = defaultdict(lambda: [set(), set()])
        self.erros = Counter()

    def contar(self, nome, cid, universo, casos):
        universo = {(cid, d) for d in universo}
        casos = {(cid, d) for d in casos}
        if not casos <= universo:
            raise ValueError("casos_fora_do_universo")
        self.medidas[nome][0] |= universo
        self.medidas[nome][1] |= casos

    def mensal(self, nome, cid, caso):
        self.contar(nome, cid, [None], [None] if caso else [])

    def erro(self, nome, exc):
        quadros = traceback.extract_tb(exc.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        self.erros[(nome, type(exc).__name__, local)] += 1

    def executar(self, nome, funcao):
        resultado = ler(funcao)
        if isinstance(resultado, Exception):
            self.erro(nome, resultado)

    def imprimir(self, ano, mes):
        print(f"COMPETENCIA {mes:02d}/{ano}")
        print("UNIVERSO_OFICIAL_COLABS", len(self.universo))
        if not self.universo:
            print("UNIVERSO_OFICIAL", "nao sei")

        amostra = set()

        for nome, (u, a) in sorted(self.medidas.items()):
            uc = {cid for cid, d in u}
            ac = {cid for cid, d in a}
            ud = {(cid, d) for cid, d in u if d is not None}
            ad = {(cid, d) for cid, d in a if d is not None}
            amostra |= ac

            print(
                nome,
                "universo_colabs", len(uc),
                "casos_colabs", len(ac) if uc else "nao sei",
                "universo_dias", len(ud),
                "casos_dias", len(ad) if ud else "nao sei",
            )

        if not self.medidas:
            print("RESULTADO", "nao sei")

        for (nome, tipo, local), quantidade in sorted(self.erros.items()):
            print("ERRO", nome, tipo, local, "quantidade", quantidade)

        if self.erros:
            print("COBERTURA", "PARCIAL; resultados faltantes nao sei")

        return amostra


# app/ponto/services/fechamento.py:167,342,413,991,1389
# app/ponto/motor_calculo_v2.py:1127-1147
def calcular_frota_empresa(s, colaboradores):
    aps = {}
    grades = {}
    furos = {}

    apurar_real = fechamento.apurar_por_fatia
    grade_real = folha_export.grade_do_fechamento
    juiz_split = mv.he_noturna

    def observar_grade(mensal):
        grade = grade_real(mensal)
        grades[mensal.colaborador_id] = grade
        return grade

    def observar(
        colab, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs
    ):
        fatias = []
        splits = {}
        defaults = montar_motor.__kwdefaults__ or {}

        with ExitStack() as pilha:

            def montar(esc, inicio_fatia, fim_fatia):
                motor = montar_motor(esc, inicio_fatia, fim_fatia)
                calcular_real = motor.calcular_mes
                split_real = motor._aplicar_he_noturna

                def calcular(*args, **kw):
                    resultado = calcular_real(*args, **kw)
                    fatias.append((motor, esc, resultado))
                    return resultado

                def observar_split(periodo):
                    def julgar(**insumos):
                        resposta = juiz_split(**insumos)
                        splits[id(periodo)] = SimpleNamespace(
                            motor=motor,
                            entrada=periodo.efetivo_entrada,
                            saida=periodo.efetivo_saida,
                            saida_bruta=periodo.saida,
                            fim_base=periodo.saida_da_base_da_he,
                            insumos=dict(insumos),
                            resposta=resposta,
                        )
                        return resposta

                    with patch.object(mv, "he_noturna", n

[truncado em 20000 de 43082 caracteres]

## 19/12 05:11 · sessao d5877b5064b1 · - · - · origem=Ronald (tmux)

- **INTERVALO-12X36-PAUSA-ENTRE-PARES — SIM, aberta.** A medição por leitura conta colaboradores e dias de motor `Motor12x36` com múltiplos pares fechados, pausa entre pares reconhecida por `minutos_do_oraculo` e intrajornada indenizada pelo motor. O teste F10h caracteriza 60 minutos indevidamente indenizados e a diferença entre 600 e 660 minutos de HE 100 de feriado. O teste da correção permanece `expectedFailure`. `app/docs/BACKLOG.md:2141`, `app/ponto/motor_calculo_v2.py:3044`, `app/ponto/motor_calculo_v2.py:3072`, `app/ponto/calculador/nucleo.py:156`, `app/ponto/tests/test_o280_bateria_da_lei.py:1665`. O valor da correção na frota permanece [nao verificado].

- **V2-I2-FILA — parcialmente curada.** Permanecem mensuráveis divergência do split com pontas efetivas, divergência entre versões lavradas e exposição ao guarda de 26 horas. `app/docs/BACKLOG.md:2536`, `app/ponto/motor_calculo_v2.py:1127`, `app/ponto/calculador/alimentacao.py:83`, `app/ponto/motor_calculo_v2.py:94`.

- Curas comprovadas por código e testes existentes: [nao verificado]
  - Esmeril conta dias únicos pelo juiz. `app/ponto/services/esmeril_espelho.py:185`, `app/ponto/tests/test_esmeril_espelho.py:170`.
  - Dobra centralizada em um escritor. `app/ponto/motor_calculo_v2.py:1994`, `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385`.
  - Testemunha agrupa por dia da jornada. `app/folha/porta_export.py:106`, `app/folha/tests/test_porta_do_export.py:362`.
  - Banco e DSR comercial leem o dia publicado. `app/ponto/motor_calculo_v2.py:3737`, `app/ponto/motor_calculo_v2.py:3780`, `app/ponto/tests/test_ramo2_heranca_vao.py:532`.
  - Espelho e PDF reutilizam a apuração por dia. `app/ponto/services/espelho.py:54`, `app/relatorios/pdf_espelho.py:176`, `app/relatorios/tests/test_ramo2_c15_pdf.py:63`.
  - Releitura v3 lê a dobra do período. `app/ponto/calculador/periodo.py:794`, `app/ponto/tests/test_o280_bateria_da_lei.py:4542`.

As 184 recusas históricas dependem de logs indisponíveis [nao verificado]. A leitura próxima compara as linhas `DiaPago` de ambas as versões, contando ausências e divergências nas datas comuns, sem atribuir motivo à ausência. `app/ponto/services/fechamento.py:1507`, `app/ponto/services/dia_pago.py:583`.

Os testes foram inspecionados no código. Resultado de execução [nao verificado]. [nao verificado]

## 19/12 05:10 · sessao db56136a3ec4 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar REDs, mutantes e inteira | onde: app/ponto/juiz_batida.py:285

## D1 e D3 — Cura

Retirei o import de `TOLERANCIA_INTRA_MIN` e simplifiquei o ramo `UMA_PONTA` sem `valoracao_main` para `deficit = devido_total if base > 360 else 0.0`. `app/ponto/juiz_batida.py:286,318`.

## D2 — Prova da comparação morta em produção

**Há uma distinção importante entre jornada cadastral e base efetiva.**

As duas chamadas de `_valorar_pausa` obtêm o devido por `_devido_intervalo`, que consulta o piso da jornada **cadastral**. `app/ponto/juiz_batida.py:458,514,853,856`.

| Jornada cadastral | Menor devido positivo aceito |
|---|---:|
| Até 240 min | 1 min |
| 241–360 min | 15 min |
| Acima de 360 min | 60 min |

Fonte: `app/escala/models.py:6,594,713`, `app/ponto/juiz_batida.py:275-283`.

Acima de 360 minutos **cadastrais**, a prova fecha:

- Nominal de pelo menos 60 minutos retorna o próprio nominal.
- Nominal inferior a 30 minutos, pausa única e violação comprovada do piso de 60 retornam 60.
- Os demais cadastros sublegais retornam `None` e entram em conservação.
- Perfil divergente do nominal entra em conservação antes da valoração.

`app/ponto/juiz_batida.py:275-301,804,972`, `app/escala/models.py:594-607`.

A segurança da retirada em produção decorre também dos caminhos de chamada:

| Caminho | `valoracao_main` | Estado `UMA_PONTA` |
|---|---|---|
| Motor mensal | Presente | Possível |
| Composição aberta | Ausente | Inalcançável |
| Ata com contexto fornecido diretamente nos testes | Ausente | Possível | [nao verificado]

O motor mensal fornece a valoração completa. A composição aberta usa `contextos_abertos`, acrescenta `parcelas_fechadas` e chega obrigatoriamente à geometria pela presença de `evidencia_composicao`. A geometria produz `B1`, `BATIDA` ou `ABAIXO_PISO`. `app/ponto/motor_calculo_v2.py:2138,2841-2852,2979-2984`, `app/ponto/juiz_batida.py:829-856,940-965,1051`.

**Ressalva numérica.** Cadastro de 240 minutos, pausa nominal de 1 minuto e presença de 361 minutos podem produzir devido de 1 minuto. No motor mensal, a valoração histórica recebe a tolerância como dado e entrega déficit zero. Acrescentei esse controle. Num contexto fornecido diretamente sem `valoracao_main`, esse mesmo caso passaria de zero para 1 minuto pela f11. Execução [nao verificado]. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:242-251`, `app/ponto/juiz_batida.py:275,316-318,778-782`.

Adotei, portanto, a prova de inalcançabilidade do ramo em produção como fundamento da cura. A hipótese numérica isolada seria insuficiente.

## D5 — Controles construídos

| Base efetiva | Trabalhado | Desconto | Déficit esperado |
|---:|---:|---:|---:|
| 241 | 241 | 0 | 0 |
| 355 | 355 | 0 | 0 |
| 360 | 360 | 0 | 0 |
| 361 | 361 | 0 | 60 |
| 720 | 720 | 0 | 60 |

Todos os casos usam `UMA_PONTA`, cadastro com pausa de 60 minutos e contexto sem `valoracao_main`. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-240`.

O segundo teste prende o mínimo cadastral com jornada de 361 minutos, nominais de 1, 10, 29 e 60 minutos e perfil correspondente. Em cada caso, exige devido de 60, desconto zero, trabalhado de 361 e uma hora indenizada tanto na decisão quanto na rubrica lavrada. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97-125`.

Execução dos controles [nao verificado].

## D6 — Selos conferidos

| Selo | Conferência por fonte |
|---|---|
| `test_juiz_batida.py:222` | Nenhum nome proibido na AST entregue. |
| `test_c19_pergunta_propria.py:124` | Zero leituras cruas de `acesa`. |
| `test_e3_metade_intervalo_cadastrado.py:202` | `minimo_intervalo_legado` continua consultando `piso_intervalo_art71`. |
| `test_contract_juiz_batida.py:68,161` | Autoridade `periodos_do_dia` presente. |
| `core/tests/test_medida_turno_do_par.py:537` | Composição idêntica de 82 funções, oito pareadores e 53 derivações de dia, medida antes e depois. |
| `core/tests/test_medida_leitor_do_dia.py:39-55` | Resultados dos detectores de status e dinheiro idênticos para a fonte alterada. |
| `test_tripwire_b5j_universo_de_apuracao.py:206` | AST das chamadas idêntica. |
| `bin/esmeril_batida_censo.py:181,214` | Chamadas e nomes das funções idênticos. |

Os carregadores de fonte em `app/ponto/tests/test_atela_pergunta_sem_par.py:596` e `app/ponto/tests/test_resolver_f1a.py:408` também foram localizados. Execução dos respectivos testes [nao verificado].

## RED-CERTO — Mutantes sobre a entrega

### 1. Tolerância de volta ao juiz

Deve morrer `test_o_juiz_NAO_paga_nada`, pela presença do nome proibido. Conferi o predicado da AST na f10, na entrega e no mutante em memória. `app/ponto/tests/test_juiz_batida.py:233-242`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -283,7 +283,7 @@
 
 
 def _valorar_pausa(pausa, pecas, devido_total, quantidade, contexto):
-    from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
+    from ponto.motor_calculo_v2 import MotorBase, TOLERANCIA_INTRA_MIN, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
     recorte = MotorBase._intervalos_na_janela(e, s, pecas)
@@ -315,7 +315,7 @@
         if legado is not None:
             deficit = _valoracao_intervalo_main(contexto)['deficit']
         else:
-            deficit = devido_total if base > 360 else 0.0
+            deficit = devido_total if base > 360 and devido_total > TOLERANCIA_INTRA_MIN else 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
     pausa.update(segmentos=recorte, desconto=desconto, desconto_base=desconto_base,
```

### 2. Déficit zerado sem `valoracao_main`

Devem morrer:

- `test_uma_ponta_sem_valoracao_main_preserva_minutos`, nos casos de 361 e 720 minutos. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217`.
- `test_uma_ponta_sem_valoracao_main_minimo_do_cadastro_acima_de_seis_horas`, pela perda dos 60 minutos de déficit. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -315,7 +315,7 @@
         if legado is not None:
             deficit = _valoracao_intervalo_main(contexto)['deficit']
         else:
-            deficit = devido_total if base > 360 else 0.0
+            deficit = 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
     pausa.update(segmentos=recorte, desconto=desconto, desconto_base=desconto_base,
```

## Entrega

Somente os três arquivos autorizados foram alterados. Parse AST dos três arquivos e `git diff --check` concluídos. REDs, execução dos mutantes, inteira e certificação final **[nao verificado]**.

**LEI-AKITA:** origem=`app/ponto/juiz_batida.py:285`, testemunha=decisão da pausa, RED=`app/ponto/tests/test_juiz_batida.py:222`, quem-mais-le=`app/ponto/motor_calculo_v2.py:2153`, `app/ponto/calculador/regras.py:869` e `app/ponto/calculador/periodo.py:357`, juízes novos=0, padrão=juiz único.

## 19/12 05:10 · sessao f1dad9b9e8e8 · - · - · origem=Ronald (tmux)

- **PORTA-DO-RESOLVER-CONFERE-OFERTA, NAO.** O POST delega diretamente para `veredito_celula`, que confere tranca e perguntas e materializa batidas ou ausências. A oferta do calendário é outro juiz. Os testes demonstram dias sem oferta e POST em dias sem perguntas com sucesso. Proxy de leitura, por competência e colaborador, contar dias materializados sem oferta atual e sem tranca, usando `resolver_dia_oferecido_nas_datas` e `dias_trancados(..., acervo=True)`. Oferta `None` significa desconhecida. Oferta no instante histórico e êxito de POST direto permanecem [nao verificado]. `app/docs/BACKLOG.md:2170`; `app/ponto/views.py:3651-3665`; `app/ponto/services/veredito_celula.py:349-384,480-508,532-534`; `app/colaboradores/services/calendario.py:218-265`; `app/chamados/juizes.py:1092-1106,1126-1131`; `app/ponto/tests/test_resolver_passa_na_frente.py:332-347,531-543`.

- **RELAVRA-11-DOS-50, NAO.** `foto()` lê exclusivamente FechamentoMensal e o comando fotografa novamente após recalcular. `DiaPago.lavrar` apaga linhas existentes. Não há prova da foto anterior ao apagamento, reversão nem preservação de TXT e hashes nos dados fornecidos. Proxy comparar as rubricas canônicas atuais com a apuração mensal reutilizada, preservando `None`, e os dias de furo com o `coletar_furos` do mesmo cálculo, que aplica o teto temporal real. Os únicos IDs excluídos do grupo de 47 constam do BACKLOG; a lista completa de candidatos está [nao verificado]. `app/docs/BACKLOG.md:2410`; `app/ponto/management/commands/recalcular_fechamento.py:54-71,121-146`; `app/ponto/services/dia_pago.py:394`; `app/ponto/services/fechamento.py:648-653,684-696,1140-1145`; `app/ponto/models.py:358-376`.

- **INVALIDAR-PREVISTO-ALCANCA-EXPORTADA, NAO, cura parcial.** A main preserva as competências guardadas; a guarda exige chave em `GUARDA_COMPETENCIA` e exportação vigente. A chave da 10 saiu. O teste de edição real preserva linha e hash da 09 guardada; o teste de exportada fora da guarda confirma invalidação de outubro. Proxy contar mensais exportados não guardados com `previsto_em` preenchido e mensais sem carimbo, com a autoridade `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. O carimbo é mensal; dias de alteração de valores e causa de carimbo ausente ficam [nao verificado]. `app/docs/BACKLOG.md:2475`; `app/ponto/services/fechamento.py:39-53,1867-1889,1932-1944,2019-2031`; `app/escala/signals.py:137-146`; `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99-120,145-156`.

- **PORTA-EXPORT-FOTO-NAO-INVALIDA, NAO para reprodução da mutação.** O leitor `estado_da_porta` confere dia, tentativa e carimbo, sem reconsultar os insumos. A leitura mais direta é `medir`, que pode confrontar `falhas` atuais com carimbo verde vigente, mas roda espelho e PDF por pessoa, incluindo comando global `cartao_x_txt_divergentes` em cada empresa. Proxy de menor custo usar `estado_da_porta`, selecionar `PRONTA` e contar colaboradores com FechamentoMensal tocado ou DiaPago lavrado depois de `carimbo.calculado_em`, contando também os dias do DiaPago. Identifica toque posterior observável, perda de linhas e alteração dos valores continuam [nao verificado]. `app/docs/BACKLOG.md:2512`; `app/folha/porta_export.py:374-378,532-554,690-701,716-780,784-821,1367-1407`; `app/inteligencia/models.py:81-96`; `app/ponto/models.py:385,483-484`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-78`.

As APIs e os testes foram inspecionados na cópia. Resultados de produção e execução da sonda estão [nao verificado]. [nao verificado]

## 19/12 05:09 · sessao b738a14bc663 · - · - · origem=Ronald (tmux)

- **V3-ALIMENTACAO-VAZIA — CURADA no caso original sem pares.** A validação exige procedência para dias com rubricas ou contribuições não nulas de períodos, e continua recusando rubricas sem dono. O teste de ausência de pares exige as duas linhas de ajuste, motor e oráculo. A recusa quando há antecipação sem rubrica permanece testada. `app/ponto/services/dia_pago.py:285-338`, `app/ponto/tests/test_feriado_um_juiz.py:597-606`, `:531-540`. A leitura pode medir os colaboradores cujo `rubricas_por_dia` retorna vazio e a ausência do ajuste oráculo persistido, sem atribuir causalidade histórica. `app/ponto/calculador/alimentacao.py:416`, `:522-544`, `app/ponto/models.py:317`.

- **NOTURNO-A-ACHADOS-OPUS-V10B — cura parcial.** A marcação visual agora lê o recorte publicado pelo motor, com teste do cenário da cauda noturna trabalhada. `app/ponto/janela_he.py:203-231`, `:234-310`, `app/colaboradores/tests/test_relogio_riscado_calendario.py:127-163`. A janela ainda pode ler o dia cru do juiz ou a data civil, enquanto o dia publicado pela apuração considera herança e virada. Medir por fatia as diferenças entre `motor._dia_do_turno_do_par(p.entrada)` e `resultado.dia_da_jornada[id(p)]`, o retorno sem juiz, diferenças do predicado `_feriado_dobra_no_dia` entre as datas e coincidências dos recortes com dias acusados. `app/ponto/motor_calculo_v2.py:1039-1054`, `:2663-2695`, `:2744-2748`, `:1797-1809`. O impacto financeiro histórico permanece [nao verificado].

- **PARTIDO-HE-NOTURNA-SAIDA-BRUTA — SIM, permanece aberta.** O período partido calcula trabalho entre pontas efetivas, enquanto o split usa a saída bruta quando o campo da base é ausente. Medir na mesma apuração, nos eventos reais de `_aplicar_he_noturna`, o split de `he_noturna` com a saída bruta e com a efetiva, mantendo extras, intervalos e prorrogação. Agrupar diferenças por dia de jornada e colaborador. `app/ponto/motor_calculo_v2.py:3198-3209`, `:1127-1147`, `:3445`, `:430-471`. O caso de teste mantém a cauda do Partido recortada. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:141-152`.

Backlog atual em `app/docs/BACKLOG.md:2079`, `:2137`, `:2139`. Nenhum resultado de execução da sonda em sombra verificado.

## 19/12 05:06 · sessao 24b66e5aa9fa · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/views.py:3107

**Entrega construída. Verificação estática concluída.** Execução Django e homologação [nao verificado].

## 1. Mudanças

- x_1 aplicado integralmente por `git apply`. O blob de `drawer.py` corresponde a `82d37b010076c19264c888300b985ebbc9ddf903`. Os testes de x_1 foram preservados integralmente, com o blob original `db4d5c20365eb3d6b5b250c5a959a5eb77ca7c0d` conferido antes dos acréscimos.
- A view exige `ACAO_ABRIR_CALENDARIO`, devolvendo 403 quando ausente. Busca o colaborador no queryset de `get_colaboradores_visiveis`, devolvendo 404 fora do escopo. `app/colaboradores/views.py:3107-3113`.
- Supervisão e DP possuem `ver_cadastro` no catálogo existente. Os novos testes utilizam setores reais, com permissões semeadas pelo signal. `app/colaboradores/mixins.py:355-368`, `app/colaboradores/signals.py:24-33`.
- D4 conserva a condição original para janela invertida, exercitada pelo controle que espera o calendário do mês civil. `app/colaboradores/services/drawer.py:115-118`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

`git diff --check`, análise sintática via AST e conferência dos blobs passaram. A identidade da base foi confirmada como `1cce2d11c5e377bf164361cfffc323869b6d8038`.

## 2. Censo D9

| Leitor | Acesso conferido pelo código |
|---|---|
| `test_guarda_views_smoke.py:24,34,60` | Superusuário |
| `test_volta_calendario_chamado.py:25,140` | Superusuário e renderização direta do parcial |
| `test_chip_ausencia_duas_linhas.py:146,168,403` | Superusuário |
| `test_kaua_feriado_pela_tela.py:46,115` | Superusuário |
| `test_kaua_feriado_pela_tela.py:47,125-126,139` | Staff com `ver_cadastro` explícito, perfil legado `dp_rh` |
| `test_selo_volta_ao_contexto.py:557-575` | Renderização direta do parcial |

O perfil legado `dp_rh` possui visibilidade integral. D9 não encontrou impedimento na leitura estática. `app/colaboradores/mixins.py:177-178,248-250`.

## 3. REDs

Respostas previstas pela leitura da base. Resultados efetivos [nao verificado].

Todos os testes pertencem a `app/colaboradores/tests/test_drawer_caracterizacao.py`.

| Caso | Linha | Base esperada | Entrega esperada |
|---|---:|---|---|
| A — Encerrado com batidas | 125 | `cal=None` | Calendário contém D |
| B — Encerrado sem batidas | 137 | `cal=None` | Calendário contém D |
| C — Sem vigência declarada | 142 | `cal=None` | `cal=None` |
| D — Ativo | 73 | Calendário presente | Calendário presente |
| E — Troca com geradora válida | 155 | Aviso verdadeiro | Calendário presente, aviso falso |
| F — Lote | 216 | Nenhuma chamada à autoridade em lote | Uma chamada para toda a janela, consultas constantes |
| Personalizado encerrado | 194 | Aviso falso | Aviso verdadeiro |
| Ativo fora da janela | 203 | Calendário presente | `cal=None` |
| G — Colaborador comum | 252 | HTTP 200 | HTTP 403 |
| H — Supervisão fora da empresa | 269 | HTTP 200 | HTTP 404 |
| I — Supervisão dentro da empresa | 298 | HTTP 200 | HTTP 200 |
| J — DP e superusuário | 292 | HTTP 200 | HTTP 200 |

G e H verificam o status, a ausência do nome e posto do colaborador, a ausência do marcador do drawer e a ausência de renderização do parcial. `app/colaboradores/tests/test_drawer_caracterizacao.py:264-267,303-306`.

## 4. Mutantes

Os sete diffs abaixo passaram em `git apply --check` sobre a entrega. A morte efetiva de cada mutante permanece [nao verificado].

### M1 — Voltar a decidir pelo vínculo ativo

Devem morrer A, B, E, personalizado encerrado, ativo fora da janela e F.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -112,16 +112,7 @@
     if _ini < _floor:
         _ini = _floor
 
-    if _ini > _fim:
-        # D4: conserva a condicao original para a janela invertida, que o
-        # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
-    else:
-        # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+    tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M2 — Substituir a autoridade por filtro próprio

Deve morrer E na primeira consulta, pois o candidato encerrado com blocos passa a abrir o calendário mesmo quando o ativo sem blocos vence. `app/colaboradores/tests/test_drawer_caracterizacao.py:168-173`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,10 +118,14 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(
+            Q(ativa=True) | Q(data_fim__isnull=False),
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M3 — Ignorar o tipo do vínculo do dia

Devem morrer E, personalizado encerrado e F, pela abertura indevida da grade quando todos os tipos são personalizados sem blocos. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200-201,242-243`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -123,7 +123,7 @@
         )
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
     if _posicionavel:
```

### M4 — Retirar a ação da view

Deve morrer G. O escopo restante devolve 404, contrariando o 403 obrigatório. `app/colaboradores/tests/test_drawer_caracterizacao.py:264`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3104,8 +3104,6 @@
 @login_required
 def colab_diagnostico_drawer(request, cid):
     """Diagnostico seco para o drawer (casca F2.3/F5)."""
-    if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
-        return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
     colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
     from colaboradores.services.drawer import contexto_drawer
```

### M5 — Retirar o escopo de visibilidade

Deve morrer H, recebendo HTTP 200 da outra empresa. `app/colaboradores/tests/test_drawer_caracterizacao.py:303`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3107,7 +3107,7 @@
     if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
         return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
-    colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
+    colab = get_object_or_404(Colaborador.objects, pk=cid)
     from colaboradores.services.drawer import contexto_drawer
     return render(request, 'colaboradores/partials/_drawer_diagnostico.html',
                   contexto_drawer(colab, request.user))
```

### M6 — Consultar um dia por vez

Deve morrer F, pela multiplicação das consultas e das chamadas. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,9 +118,9 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

### M7 — Apagar a preservação da janela invertida

Deve morrer o controle D4. `app/colaboradores/tests/test_drawer_caracterizacao.py:102`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -115,7 +115,7 @@
     if _ini > _fim:
         # D4: conserva a condicao original para a janela invertida, que o
         # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
+        tipos = []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
         vinculos = vinculos_dos_dias(
```

## 5. Comandos para a sessão

Executar na raiz da cópia de verificação, com os testes da entrega preservados. A porta de recorte aceita labels pontuados. `bin/suite.sh:26,226-231`.

**RED contra a base**

```bash
patch_red="$(mktemp /tmp/vinculo-red.XXXXXX)"
git diff 1cce2d11c5e377bf164361cfffc323869b6d8038 \
  -- app/colaboradores/views.py \
     app/colaboradores/services/drawer.py > "$patch_red"

git apply -R "$patch_red"
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --only colaboradores.tests.test_drawer_caracterizacao --parallel 1
git apply "$patch_red"
```

**Entrega e leitores**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" --parallel 1 --only \
"colaboradores.tests.test_drawer_caracterizacao \
colaboradores.tests.test_guarda_views_smoke \
colaboradores.tests.test_volta_calendario_chamado \
colaboradores.tests.test_chip_ausencia_duas_linhas \
ponto.tests.test_kaua_feriado_pela_tela \
core.tests.test_selo_volta_ao_contexto \
ponto.tests.test_e3_badge_chamado \
ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro \
chamados.tests.test_e3_r3_c16_sem_banco \
escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada mutante, aplicar seu diff individualmente, executar `test_drawer_caracterizacao` pelo mesmo recorte, conferir o motivo da falha e reverter com `git apply -R`.

**Inteira**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## 6. Pendências de prova

- Motivos efetivos dos REDs, morte dos mutantes, controles HTTP e suíte inteira [nao verificado]. [nao verificado]
- Igualdade efetiva das consultas em F [nao verificado].
- Permanecem as ressalvas de x_2 sobre o piso visual em trocas normais e o relógio dos testes. `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:40,225-250`.
- O anexo x_3 informa oito acessos, todos de `admin_ti`, zero fora do escopo. Conferência independente em produção [nao verificado].

**LEI-AKITA:** origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5 e g, h de D8, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico.

A entrega contém alterações nos três arquivos autorizados. Nenhum commit foi criado e nenhum Django foi executado. [nao verificado]

## 19/12 04:57 · sessao b9338f63e5bb · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir o escopo de acesso e repetir os REDs HTTP | onde: app/colaboradores/views.py:3107

## 1. Autoridade — conforme

- A entrega consulta `vinculos_dos_dias` uma única vez, incluindo ambas as extremidades da janela. A decisão de abertura do calendário usa exclusivamente os tipos dos vínculos devolvidos pela autoridade. `app/colaboradores/services/drawer.py:119-128`.
- A vigência é inclusiva. Sem geradora, vence o vínculo ativo mais recente que cobre o dia. Com geradora válida, prevalece o vínculo que gerou a célula. `app/escala/alimentacao.py:213-225,281-298`.
- A janela invertida conserva a condição da MAIN, conforme D4. Na implementação atual, o piso é limitado a hoje e a competência corrente contém hoje. `app/colaboradores/services/drawer.py:106-118`, `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`.

**Ressalva sobre a troca normal:** o produtor encerra o vínculo anterior em D−1 e o novo começa em D. O piso visual pode excluir D−1. Portanto, uma troca normal para personalizado sem blocos pode continuar sem calendário. A MAIN já apresenta esse comportamento e D4 determina a conservação do piso. O teste E exercita especificamente a sobreposição inclusiva. `app/colaboradores/services/vinculo.py:241-247`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.

## 2. Leitores

| Leitor | Resultado da conferência |
|---|---|
| View do diagnóstico | Consome diretamente `contexto_drawer`. `app/colaboradores/views.py:3105-3110` |
| Casca da gaveta | Aceita `cal=None` e apresenta o rótulo independentemente da grade. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39` |
| Calendário do perfil | Consome `contexto_calendario` diretamente. `app/colaboradores/views.py:2081-2116` |
| Ficha | Possui leitura própria do vínculo vigente. `app/colaboradores/services/ficha.py:121-129` |
| Componente compartilhado | As cascas usam a mesma grade, nos layouts fita e mês. `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/colaboradores/calendario_partial.html:72` |

A combinação de rótulo atual vazio com calendário histórico é compatível com D1 e D2. O envelope de retorno aceita filtros vazios quando `cal=None`. `app/core/templatetags/nav_extras.py:60-72`.

### BLOQUEIA 1 — Ampliação da exposição de dados entre empresas

A rota do diagnóstico exige autenticação e busca o colaborador por PK, sem aplicar o escopo de colaboradores visíveis. Esse escopo já existe e restringe a supervisão às suas empresas e o colaborador comum à própria pessoa. `app/colaboradores/views.py:3104-3110`, `app/colaboradores/mixins.py:238-267`.

**Contraexemplo:** usuário comum da empresa A consulta o diagnóstico de um colaborador da empresa B cujo vínculo terminou há 14 dias, dentro da janela. Na MAIN, esse encerramento impedia a abertura da grade. Na entrega, a grade pode revelar marcações históricas anteriores aos sete dias já exibidos. `app/colaboradores/services/drawer.py:24-30,40-42,121-136`, `app/templates/colaboradores/partials/_calendario_grade.html:141`.

**Produtor existente:** a porta de desvinculação grava o encerramento, assim como o fluxo de desligamento. `app/escala/views.py:490-505`, `app/colaboradores/services/desligamento.py:232`.

A falha de autorização já existia na MAIN. O dado histórico adicional exposto é consequência da entrega. Ocorrência efetiva de acesso indevido em produção [nao verificado].

### FILA 1 — Controle de retratação sem motivos

A grade oferece retratação de marcações, mas o contexto da gaveta não fornece `motivos_retratacao`. O servidor exige um motivo válido. Um gestor pode abrir o formulário de uma batida histórica e encontrar o seletor vazio. A MAIN já apresentava essa deficiência nos calendários que abria. `app/templates/colaboradores/partials/_calendario_grade.html:141`, `app/colaboradores/services/drawer.py:153-174`, `app/ponto/services/retratar_humano.py:175-183`.

## 3. Ativo fora da janela — conforme

Com início em `_fim + 1 dia`, o vínculo ativo continua fornecendo o rótulo atual, mas nenhum dia da janela lhe pertence. `cal=None` e aviso falso cumprem D1–D3. A alteração em relação à MAIN é intencional e está coberta pelo RED. `app/colaboradores/services/drawer.py:28-38,119-128`, `app/colaboradores/tests/test_drawer_caracterizacao.py:203-214`.

## 4. Custo

| Caminho | Variação estrutural |
|---|---|
| Calendário presente antes e depois | +2 a +3 consultas |
| Calendário ausente antes e depois | +3 a +4 consultas, mais uma se a empresa precisar ser carregada |
| Calendário passa a aparecer | Custo anterior, acrescido da execução do calendário |
| Calendário deixa de aparecer | +2 a +3 consultas, descontado o custo do calendário dispensado |

A autoridade executa uma consulta às células, uma aos vínculos candidatos e, quando necessário, outra às geradoras faltantes. O piso custa uma consulta. `app/escala/alimentacao.py:76-79,149-162,364-370`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/services/drawer.py:107-124`.

### FILA 2 — Consultas por dia preexistentes na grade

A nova decisão de abertura possui custo constante em consultas. O calendário compartilhado consulta a trilha de inversões por dia com batida. Assim, abrir uma grade histórica de dez dias com marcações pode acrescentar dez consultas dessa espécie. A MAIN já tinha esse custo quando montava a grade. `app/colaboradores/services/calendario.py:722-731`, `app/ponto/services/flip_batida.py:77-89`.

O teste F isola corretamente o custo da nova decisão, mantendo o calendário dispensado. O total efetivo de consultas HTTP com calendário aberto permanece [nao verificado]. [nao verificado]

## 5. Testes [nao verificado]

- A, B, C e D exercitam as expectativas do brief pela porta HTTP, incluindo a ausência de batidas e a falta de vigência declarada. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-153`.
- E distingue candidato, vínculo escolhido e geradora fora da vigência. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.
- F verifica chamada única, conjunto completo de dias e igualdade das contagens. A captura de `perguntas` por argumento default mantém o registro da iteração correspondente. `app/colaboradores/tests/test_drawer_caracterizacao.py:233-250`.
- As asserções antigas de caracterização foram conservadas no diff fornecido. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-115`.

### FILA 3 — Relógio solto nos testes [nao verificado]

O serviço preserva um único instante para a janela e entrega esse mesmo instante ao calendário. `app/colaboradores/services/drawer.py:24-25,135-136`.

Os testes capturam `cls.hoje` durante a preparação, enquanto a requisição consulta o relógio real. Contraexemplo: preparação no dia 20 e execução após a meia-noite do dia 21, quando muda a competência. As datas esperadas pelo teste F podem divergir da janela real. A MAIN já utilizava datas relativas ao relógio real. `app/colaboradores/tests/test_drawer_caracterizacao.py:40,56,225-250`, `app/ponto/janelas.py:36-45`.

O placar fornecido registra 59 testes de controle aprovados, seis falhas no RED e a morte dos quatro mutantes. Execução independente, motivos exatos das falhas, comparação integral entre a1 e a2 e suíte inteira [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Parecer |
|---|---|
| Segundo juiz | Ausente na nova decisão. `app/colaboradores/services/drawer.py:121-127` |
| Segundo escritor | Ausente no trecho alterado. `app/colaboradores/services/drawer.py:106-136` |
| Derivação paralela de dinheiro | Nenhuma introduzida. As rubricas seguem a linha lavrada. `app/colaboradores/services/calendario.py:769-773` |
| `except` que engole | Nenhum introduzido na nova decisão. `app/colaboradores/services/drawer.py:106-136` |
| Vínculo de outro colaborador | A autoridade agrupa os vínculos pelo colaborador proprietário e consulta somente o balde correspondente. `app/escala/alimentacao.py:152-162,366-370` |
| Dado de outra empresa | **Bloqueio 1**, pela ampliação da exposição na porta HTTP. `app/colaboradores/views.py:3107` |

**Parecer:** a alteração da autoridade satisfaz D1–D4. O bloqueio está na exposição do calendário histórico pela rota sem controle de escopo. `app/colaboradores/services/drawer.py:106-136`, `app/colaboradores/views.py:3107`.

A identidade Git da cópia e a confirmação independente do hash da MAIN permanecem [nao verificado]. A comparação utilizou o código disponível e o diff fornecido.

## 19/12 04:53 · sessao 2ba81e9407d5 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: achado 0 | proximo: Code certificar os RED, os mutantes e a volta inteira | onde: app/ponto/services/cartorio.py:2498

## 1. Entrega

Corrigi os dublês, as fixtures incompatíveis com o contrato A2 e a borda unitária do cartório. O mapa explícito e a recusa `TipoSemFaixa` continuam sendo a autoridade da precedência. `app/ponto/precedencia.py:50–109`

Foram executados **57 testes em memória, todos passando**, com o `Q` de teste do próprio repositório. A certificação pelo Code, os três casos dependentes de banco e a volta inteira permanecem [nao verificado]. [nao verificado]

A comparação por AST confirmou as asserções existentes idênticas nos oito arquivos de teste alterados. Os nove arquivos modificados passaram pela compilação sintática. [nao verificado]

## 2. Pré-conferência do cartório — D2

A pré-conferência precisa detectar qualquer ausência não rejeitada com tipo sem faixa, inclusive quando outra ausência vence a disputa. A grade recebe somente a cobertura aprovada vencedora. `ausencia_cobre` também devolve uma única linha. Esses insumos são insuficientes para responder à pergunta da A2. `app/escala/utils.py:1274–1310`, `app/ponto/turnos.py:2599–2608,2625–2644,2867–2920`

**Conta de consultas:** uma consulta adicional de `Ausencia` por passada do corpo do cartório em relação à main, já introduzida pela h4. Até três passadas possíveis por ato. O catálogo pode exigir uma leitura adicional quando seu cache estiver frio. A contagem SQL efetiva permanece [nao verificado]. A entrega preserva a consulta da h4. `app/ponto/services/cartorio.py:1113,1148,1205,1286–1293`, `app/ponto/precedencia.py:291–331`, `app/ponto/catalogo/ausencias.py:257–281`

## 3. Censo individual das falhas — D1

### Cartório C13

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado` | Importação antecipada de `registrar_engolido` | (a) Restaurar a borda `engolir` | `app/ponto/tests/test_cartorio_c13_sem_banco.py:88` |
| `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado` | Mesma importação | (a) Mesma cura | `app/ponto/tests/test_cartorio_c13_sem_banco.py:69` |

A cura utiliza `engolir` para falhas ordinárias e propaga a recusa A2 após a saída do savepoint, permitindo o rollback do ato. `app/ponto/services/cartorio.py:2498–2513`

### O66

O dublê passa a fornecer as ausências descritas pelos próprios casos, inclusive declaração aprovada e férias integrais. `app/chamados/tests/test_o66_classe_c_memoria.py:162–174,271–275,315–319`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_cura_pos_demissao_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:200` |
| `test_RED_d5_em_entregue_encontra_status_completavel_nos_dois_ramos` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:415` |
| `test_RED_demissao_sem_situacao_desligada_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:258` |
| `test_RED_ferias_integrais_dentro_do_vinculo_conservam_ausencia` | Dublê sem a ausência de férias | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:315` |
| `test_RED_k9_congela_cura_dp_e_bordas` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:390` |
| `test_RED_k9_nao_congela_reativacao_que_voltou_ao_vinculo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:339` |
| `test_RED_pos_demissao_aberta_com_batida_no_dia_e_dp` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:296` |
| `test_RED_pos_demissao_com_batida_apuravel_em_outro_dia_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:279` |
| `test_RED_pos_demissao_sem_desligamento_efetivado_continua_exigivel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:306` |
| `test_RED_sem_adesao_com_veredito_canonico_recebe_primeiro_carimbo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:360` |
| `test_RED_t42_conta_lampada_dispensada_nos_limites_do_vinculo` | Dublê sem a declaração | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:271` |
| `test_demissao_com_batida_preserva_o_fio` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:247` |
| `test_demissao_sem_batida_apuravel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:209` |
| `test_dia_antes_da_admissao` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:228` |
| `test_reativacao_relavra_na_competencia_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:352` |

Os erros de serialização dos subtestes aparecem subsequentemente ao `ImportError` nas pilhas de x_1. A correção da alimentação passou pelos subtestes na execução em memória. [nao verificado]

### C7

O modelo de ausência recebe a consulta vazia correspondente aos casos de sobra, com suporte ao conjunto de tipos em aberto. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:115–116`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_primeiro_supra_le_a_ata_em_curso_com_a_razao_da_sobra` | Dublê sem `TIPOS_EM_ABERTO` | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:169` |
| `test_fato_novo_rejulga_antes_do_horizonte_pela_v4` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:176` |
| `test_foto_antes_do_horizonte_com_impressao_vencida_sem_fato_novo` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:150` |
| `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160` |

### E4B

A alimentação compartilhada passou a fornecer `Ausencia`. No caso de cobertura pendente, escolhi `atestado`, faixa declarada, conservando a pendência descrita pelo teste. `app/ponto/tests/test_e4b_c5_sem_banco.py:1200–1203,1238–1239,1553–1555`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c21_cartorio_respeita_as_guardas_do_classificador` | Falta de modelo e alimentação da cobertura pendente | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1553` |
| `test_RED_c21_folga_editada_com_admin_trabalhou` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1562` |
| `test_RED_c21_folga_sem_admin_lavra_pelo_escritor_unico` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1535` |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1515` |
| `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | Mesma falha | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1528` |
| `test_RED_cartorio_conserva_conversa_com_e_sem_fio` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1644` |
| `test_RED_cartorio_lavra_e_baixa_cobranca_com_dia_so_na_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1571` |
| `test_RED_cartorio_ordinario_le_lavra_gravada_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1592` |
| `test_RED_cartorio_preserva_nota_do_marco_aceso_no_dia_da_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1580` |
| `test_RED_cartorio_reclassifica_antes_de_tentar_fechar_lavra_existente` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1653` |
| `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1508` |
| `test_RED_csf_baixa_a_ancora_sem_resposta_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1601` |
| `test_RED_folga_conta_apenas_cobrancas_legadas_da_fila` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1542` |
| `test_RED_folga_legada_lavra_antes_do_c6_e_fecha_antes_de_reler` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1666` |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` | ImportError capturado durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1490` |

### A tela sem par

Os seis testes compartilham a alimentação corrigida em E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:1238–1239`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c10_B5_o_cartorio_lavra_o_furo_classificado_fora_da_cobertura` | Falta de `Ausencia` em E4B | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` |
| `test_RED_reserva_csf_le_a_lavra_deste_julgamento` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29` |
| `test_RED_B3_entrega_com_impressao_igual_preserva_a_ata_gravada` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:105` |
| `test_RED_c10_B3_instancia_do_lote_anterior_a_lavra_e_entrega` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` |
| `test_RED_c11_B3_unitaria_e_vinculo_releem_a_ata_sob_a_trava` | Mesma falta nas três portas | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67` |
| `test_RED_c9_B3_entrega_entre_leitura_e_lavra_preserva_a_fotografia` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:94` |

### OS6 — exame específico de D4

Reproduzi os oito RED da h4 em memória. Em todos, o receiver registrou o `ImportError` de `Ausencia`. A saída ficava registrada, porém o julgamento conservava o furo anterior. A seleção de perguntas absolvíveis exclui células que acusam. `app/ponto/signals.py:97–114`, `app/ponto/tests/test_os6_turno_aberto_saida.py:164–171`, `app/chamados/reconciliador.py:798–825`

A alimentação foi completada com a coleção vazia de ausências que o caso já descrevia. Os oito testes passaram posteriormente em memória. `app/ponto/tests/test_os6_turno_aberto_saida.py:504–506,528`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | Total 5 contra 4, uma falha adicional do receiver | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:103,668` |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Total 12 contra 11, mesma operação adicional | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:106,668` |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | Outbox com zero falhas porque a pergunta ficou fora do caminho de C7 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:109,632` |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | Mesmo impedimento anterior à falha preparada em C6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:112,632` |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | Carimbo preparado para falhar ficava fora da execução | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:115,632` |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A cópia da célula de setembro herdava o veredito acusador | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:118,581–591` |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A mesma exclusão impedia chegar à retenção K6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:121,591` |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A fábrica falhava posteriormente, mas a materialização anterior continuava `None` | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:124,622` |

**Relógio 13:59 contra 14:00.** Reproduzi também os dois subcasos da frota na h4. A regeneração registrava 14:00, o rejulgamento encontrava o mesmo `ImportError` e a captura em `salvar_tipo` deixava persistir a lavra de 13:59. Com a alimentação corrigida, ambos passaram. `app/ponto/tests/test_e4b_c5_sem_banco.py:37,989,1366`, `app/escala/services/cadastro_tipo.py:328`

### Calendário, R6, inventário e RC1

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario` | Dublê D4 sem `fonte`, exigida pelo leitor | (b) Completar com `lavrado` | `app/chamados/tests/test_e3_r3_c5_sem_banco.py:282,298–299` |
| `test_MORDE_tipo_novo_que_desconta_e_falta_na_tela` | `desconto_teste` sem faixa | (c) `abono` com efeito `desconta` | `app/colaboradores/tests/test_calendario_ausencia_pela_autoridade.py:52–60` |
| `test_AUS_10_licenca_casamento_tres_dias` | `licenca_casamento_inventario` sem faixa | (c) `abono`, efeito `abona`, documento e três dias preservados | `app/ponto/tests/test_inventario_ausencia.py:229–254` |
| `test_recebimento_anexo_e_lancamentos_administrativos` | `comprovante_rc1` e `sem_exigencia_rc1` sem faixa | (c) `abono` e `treinamento`, ambos com efeito `desconta` e respectivas exigências documentais | `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37–84` |

A escolha de `abono` no calendário conserva a capacidade de detectar uma implementação que decide falta pelo código cru. O código continua diferente de `falta`, com efeito cadastrado `desconta`. `app/ponto/status_dia.py:323–325`

Em RC1, `desconta` era o efeito padrão das fixtures inventadas. Os códigos substitutos têm faixa declarada e cadastro semeado. `app/ponto/models.py:586`, `app/ponto/precedencia.py:50–75`, `app/ponto/migrations/0052_seed_tipoausencia.py:24–25`

Os três casos dependentes de banco permanecem [nao verificado].

## 4. Mutantes para certificação

### M1 — Reintroduzir a dependência antecipada de `registrar_engolido`

Reproduz o defeito da h4. Na execução diagnóstica em memória, os dois testes C13 abaixo morreram por `ImportError`. [nao verificado]

- `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado`
- `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado`

`app/ponto/tests/test_cartorio_c13_sem_banco.py:37,69,88`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2495,22 +2495,19 @@
             relida = selecao.celula
             if (apply_ and not out.get('lavras_o66_bloqueadas_competencia_fechada')
                     and relida is not None and getattr(relida, 'data', None) is not None):
-                from core.observ import engolir
+                from core.observ import registrar_engolido
                 from ponto.precedencia import TipoSemFaixa
 
                 # Só abre savepoint se o julgamento iniciou a transação da lavra.
                 savepoint = _tx_fecho.atomic() if selecao.em_transacao else nullcontext()
-                # A recusa sai do savepoint com rollback e chega à transação
-                # do ato após a borda best-effort dos demais erros.
-                recusa = None
-                with engolir('ponto.cartorio', 'aplicar_precedencia_na_celula', colab=colaborador.pk, data=data):
-                    try:
-                        with savepoint:
-                            aplicar_precedencia_na_celula(relida)
-                    except TipoSemFaixa as exc:
-                        recusa = exc
-                if recusa is not None:
-                    raise recusa
+                try:
+                    with savepoint:
+                        aplicar_precedencia_na_celula(relida)
+                except TipoSemFaixa:
+                    raise
+                except Exception as exc:
+                    registrar_engolido('ponto.cartorio', 'aplicar_precedencia_na_celula', exc,
+                                       colab=colaborador.pk, data=data)
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

### M2 — Suprimir a propagação da recusa

Teste que deve morrer: `test_legado_recusa_no_carimbo_unitario_desfaz_o_ato`. A recusa deixaria de chegar à transação do ato. `app/ponto/tests/test_faixa_sem_default.py:325–342`

Execução desse selo com o mutante [nao verificado].

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2510,7 +2510,7 @@
                     except TipoSemFaixa as exc:
                         recusa = exc
                 if recusa is not None:
-                    raise recusa
+                    pass
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

## 5. Fecho

- A reprodução diagnóstica confirmou a causa dos oito RED de OS6 e dos dois subcasos do relógio da frota.
- Os 57 testes em memória passaram após a correção. Durante a construção, identifiquei e corrigi uma colisão entre o nome do módulo de precedência e o mock local de E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:28,1239`
- A entrega contém uma alteração de produção e oito arquivos de teste. As asserções preexistentes foram preservadas, conforme comparação por AST. [nao verificado]
- Não identifiquei conflito entre as asserções de x_1 e o contrato de x_3 após a adequação das fixtures. A confirmação dos três casos com banco permanece [nao verificado].
- Volta inteira, teto efetivo de consultas e homologação dos mutantes pelo Code e pelo opus verificador [nao verificado].

## 19/12 04:49 · sessao 505750383689 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 5 arquivaveis | proximo: arquivar 5 e manter os restos de ORFAS e E4B | onde: app/docs/CORTES.md:745, app/docs/GRADE-MESTRA.md:765.

Leitura da cópia indicada. Execução dos testes, logs externos, produção e confirmação independente do hash [nao verificado]. As provas abaixo são do código e das asserções existentes nos testes. [nao verificado]

## 1. QUEIMA-ATE-1800

Anexo BACKLOG.md:2168; cópia `app/docs/BACKLOG.md:2160`.

| Item pedido | Estado | Prova |
|---|---|---|
| FERIADO-SEM-LIMITE | **FEITO** | Motor corrige a dobra e o vigia consulta o cálculo corrigido. `app/ponto/motor_calculo_v2.py:774`, `app/folha/porta_export.py:341`. Testes `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172`, `:367`. |
| E4d matriz e respostas de lei | **SUPERADO** | Aval E4D-MATRIZ-RESPOSTAS-2511 encaminhou à E4D-CONTRATO-ROTA-B. `app/docs/PROMPTS.md:2950`, `app/docs/BACKLOG.md:841`. Implementação e teste da reabertura em `app/chamados/views.py:1459`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121`. |
| DXG apply33 e col516 | **SUPERADO** | O despacho v11g passou à DXG-R1-RODA-2511, v11k. `app/docs/PROMPTS.md:2961`, `app/docs/BACKLOG.md:2153`. Cura efetiva, rollback e apply [nao verificado]. |

**Destino: ARQUIVA SUPERADA.** A ordem de abertura paralela foi absorvida pelas linhas das três obras. A pendência DXG permanece na sua linha própria. `app/docs/PROMPTS.md:2946`, `app/docs/BACKLOG.md:2142`, `:841`, `:2153`.

## 2. GUARDA-LE-O-JUIZ

Anexo BACKLOG.md:2175; cópia `app/docs/BACKLOG.md:2167`.

- **SUPERADO — substituir cadastro manual pelo juiz das exportadas.** LEI-EXPORTADA-B-2511 e DINHEIRO-2-x-L113-2511 mantiveram a guarda nas competências cadastradas. Código `app/ponto/services/fechamento.py:39`, `:1867`, `:1932`. Aval `app/docs/PROMPTS.md:2957`, `:2958`. Lei `app/docs/LEIS.md:161`.
- **SUPERADO — incluir 06/07/08.** O aval determina expressamente que essas competências não pousam na guarda. Outubro também saiu pelo GUARDA-10-B. O teste demonstra recálculo de outubro exportada sem chave de guarda. `app/docs/PROMPTS.md:2957`, `:2967`, `app/ponto/tests/test_guarda_10_b.py:152`.

**Destino: ARQUIVA SUPERADA.** `app/docs/PROMPTS.md:2957`.

## 3. ORFAS-VOLTOU

Anexo BACKLOG.md:2255; cópia `app/docs/BACKLOG.md:2247`. O prefixo FATIA 2 NO AR e a fila ORFAS-FILA-DO-VERIFICADOR constam do anexo. Deploy informado [nao verificado].

| Item pedido | Estado | Prova |
|---|---|---|
| Reatar pela porta existente | **FEITO** | `app/chamados/reconciliador.py:1890`, `app/chamados/services/disputa_emissao.py:490`. Teste `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53`, `:114`. |
| Trilha de nascimento e tentativa de reate | **FEITO** | `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`. Teste `app/chamados/tests/test_emissao_reata_orfa.py:57`, `:123`, `:294`. Registro `app/docs/RELATO.md:10386`. |
| Vigia da frota | **FEITO** | `app/chamados/reconciliador.py:1842`, `app/chamados/management/commands/reconciliar_chamados.py:113`. Teste `app/chamados/tests/test_selo_universo_reconciliador.py:70`. |
| Publicação do contador | **ABERTO** | Fila VIGIA-ORFAS-NO-ESTADO, `app/docs/BACKLOG.md:2192`. |
| Estancar a causa na emissão | **ABERTO** | Continua possível nascer com destino nulo. O teste admite permanência da órfã após tentativa. `app/chamados/models.py:3679`, `app/chamados/tests/test_emissao_reata_orfa.py:137`. |
| Destino terminal e coerência pai/disputa | **ABERTO** | Existe tratamento da premissa morta, mas o teste preserva pergunta viva sem destino. `app/chamados/reconciliador.py:1968`, `app/chamados/tests/test_raiz_disputa_acervo.py:174`. Acervo pai/disputa em `app/docs/BACKLOG.md:2348`. |
| Retenção do colaborador | **FEITO** | Regra de retenção implementada e testada. `app/folha/export.py:1096`, `app/folha/tests/test_classificar_export.py:55`. Aval `app/docs/PROMPTS.md:3197`. |
| Layout TXT e casos sem porta | **SUPERADO** | CODIGO-DOMINIO-VALIDO, OS6 e RAIZ-DA-DISPUTA-17-SEM-PORTA. `app/docs/BACKLOG.md:2179`, `:2181`, `:2187`. |

**Aceite ainda pendente:**

- Queda dos 4.758 registros do anexo [nao verificado]. Função `app/chamados/reconciliador.py:1842`, `perguntas_orfas_reatavies`.
- Validação das perguntas 72012 a 72015 na tela [nao verificado]. Função `app/chamados/services/fio.py:380`, `pode_validar_pergunta_no_fio`. Caminho testado em `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- DIFF de dinheiro [nao verificado]. Funções `app/folha/services/vigia_txt.py:120`, `diff_de_linhas`, e `app/folha/export.py:802`, `montar_linhas_export`.

**Destino: ABERTA COM RESTO.**

Estancar nascimento sem destino, destinar estoque, alinhar pai/disputa, publicar vigia e provar queda, validação dos quatro casos e DIFF.

`app/docs/CORTES.md:745`, `app/docs/BACKLOG.md:2192`.

## 4. E4C-F5-FILA-OPUS

Anexo BACKLOG.md:2474; cópia `app/docs/BACKLOG.md:2465`.

| Item pedido | Estado | Código e teste | [nao verificado]
|---|---|---|
| Unificar três fontes de respondida | **FEITO** | `app/chamados/models.py:5150`, `:4450`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45`, `test_e4c_f5_opus_models.py:88`. |
| Iterator no vigia | **FEITO** | `app/chamados/services/vigia_texto_resposta.py:11`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`. |
| Contador sem leitor | **FEITO** | Retirado de `app/chamados/management/commands/vigiar_fio_morto.py:294`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:55`. |
| Selo dependente do nome `p` | **FEITO** | Selo deriva parâmetro e alvo. Mutantes de renomeação em `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155`, `:222`, `:232`. |
| Casefold | **FEITO** | Comparação literal em `app/chamados/services/vigia_texto_resposta.py:21`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:52`. |

Registros complementares em `app/docs/RELATO.md:11852`, `:11982`, `:13205`, `app/docs/RELATO-ARQUIVO.md:44490`.

**Destino: ARQUIVA FEITA.**

## 5. FIO-E0-V4-E4B

Anexo BACKLOG.md:2603; cópia `app/docs/BACKLOG.md:2594`.

- **FEITO — backfill pela porta canônica e append-only.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79`, `:202`, `:241`. Testes `app/chamados/tests/test_e4_backfill.py:117`, `:167`, `app/chamados/tests/test_e4_passivo.py:57`.
- **FEITO — DRY padrão, competência, DIFF e lista de exportadas.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358`, `:435`, `:594`, `:646`. Teste `app/chamados/tests/test_e4b_classe_e_memoria.py:733`. Ordem executada em produção [nao verificado].
- **SUPERADO — divergência tarefa/vigia de 116+112.** E3-TROCA-PELO-DIFF. Vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644`. Teste `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174`. Aval `app/docs/PROMPTS.md:2078`.
- **SUPERADO — lei dos 42+3 sem porta.** E4B-CLASSE-E-ALCANCE. `app/docs/PROMPTS.md:2075`, `app/chamados/services/disputa_emissao.py:2102`, `app/chamados/tests/test_e4_passivo.py:74`.
- **ABERTO — itens 18–19.** Permanecem expressamente no fim do programa. `app/docs/PROMPTS.md:2141`, `:2320`, `:2326`, `app/docs/GRADE-MESTRA.md:765`. Apply dos 24 condicionado à COMP-PAGA, `app/docs/BACKLOG.md:2411`. Execução, push e números atuais [nao verificado].

**Destino: ABERTA COM RESTO.**

Itens 18–19: DIFF das exportadas, autorização ! e apply/recálculo.

`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320`.

## 6. GRADE-MESTRA

Anexo BACKLOG.md:2659; cópia `app/docs/BACKLOG.md:2650`.

- **FEITO — grade por obra, nove casas, contagem, complementos e obsoletas.** `app/docs/GRADE-MESTRA.md:1`, `:574`, `:1608`. Gerador `bin/placar_grade.py:32`, `:415`, `:443`. Teste `bin/tests/test_grade_fonte_em_dados.py:146`.
- **SUPERADO — Markdown como fonte e ausência de montador.** Aval GRADE-FONTE-EM-DADOS tornou o JSON a fonte e o Markdown uma projeção. `app/docs/PROMPTS.md:3495`, `:3551`, `app/docs/GRADE-MESTRA.json:3`, `bin/placar_grade.py:520`.
- **FEITO — escritor único do PLACAR e cabeçalho, selo e publicação.** `bin/placar_grade.py:520`, `:722`, `bin/relato.sh:114`, `:224`. Testes `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_fonte_em_dados.py:289`.
- **FEITO — estrutura da segunda passada e manutenção prevista pela L-106.** `app/docs/GRADE-MESTRA.md:7`, `app/docs/LEIS.md:134`. Amostras históricas, publicação externa e cumprimento em cada commit [nao verificado].

**Destino: ARQUIVA FEITA.** A entrega material existe na forma aprovada pela GRADE-FONTE-EM-DADOS. `bin/placar_grade.py:520`, `bin/tests/test_grade_fonte_em_dados.py:146`.

## 7. E3-10-CURA-NO-ESCRITOR

Anexo BACKLOG.md:2661; cópia `app/docs/BACKLOG.md:2652`.

- **SUPERADO — censo do escritor pela trilha.** O registro da apuração encaminhou a cura às duas portas candidatas, `_nascer` e `responder_automaticamente`. `app/docs/RELATO-ARQUIVO.md:46486`. Atribuição individual das 143 perguntas [nao verificado].
- **FEITO — cura nas portas.** Ambas recusam o par ilegal através de `recusa_par_ilegal`. `app/chamados/models.py:3492`, `app/chamados/services/disputa_emissao.py:1910`, `app/chamados/services/fio.py:2075`. REDs em `app/chamados/tests/test_e3_10_cura_no_escritor.py:55`, `:96`, `:162`. Selo de escritores com mutantes em `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:261`. Resultado histórico dos mutantes M1–M3 [nao verificado].
- **FEITO — respostas_sem_veredito consulta o predicado vigente.** Delega a `pergunta_respondida` da L-130. `app/chamados/models.py:2103`, `app/chamados/juizes.py:1745`. Teste `app/chamados/tests/test_e3_10_cura_no_escritor.py:127`.
- **SUPERADO — 142 passivas na lista do admin sem zerar carimbo.** L-130 e F5-L1-VALE-L130-1811 determinam pendência no app para instante sem texto em disputa aberta. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`. Código `app/chamados/services/pergunta_no_app.py:106`. Teste `app/chamados/tests/test_o261e_f5_alcance.py:184`.
- **SUPERADO — tratamento do estoque pelo critério anterior.** L-130 define devolução com trilha das abertas e autorização própria para entregues. Porta `app/chamados/services/validacao.py:442`, comando `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:31`, teste `app/chamados/tests/test_f1nova_b2_leitores.py:258`. Apply efetivo e situação atual de #22394 [nao verificado].

**Destino: ARQUIVA SUPERADA.** Cura na origem implementada. O estoque segue o corte posterior L-130. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`.

## 19/12 04:48 · sessao 91c211756336 · - · - · origem=Ronald (tmux)

### E4C-F5-FILA-OPUS — ARQUIVA FEITA

Todos os cinco itens têm implementação e testes na cópia. [nao verificado]

- **FEITO:** três fontes unificadas por `DecisaoPergunta.composta`. `app/chamados/models.py:4450,5150`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45,55,67` e `test_e4c_f5_opus_models.py:88`.
- **FEITO:** iteração em lotes com prefetch. `app/chamados/services/vigia_texto_resposta.py:11`, teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`.
- **FEITO:** campo sem leitor removido. `app/chamados/management/commands/vigiar_fio_morto.py:294`, teste de ausência `app/chamados/tests/test_e4c_f5_contador_texto.py:71`.
- **FEITO:** selo identifica variáveis renomeadas. `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155,222,232`.
- **FEITO:** comparação literal de caixa e espaços. `app/chamados/services/vigia_texto_resposta.py:23`, testes `app/chamados/tests/test_e4c_f5_contador_texto.py:41,52`.

Avais e decisões registrados em `app/docs/RELATO-ARQUIVO.md:44476,44490` e `app/docs/RELATO.md:11852,13205,13214`. Execução das suítes [nao verificado].

### ORFAS-VOLTOU — ABERTA COM RESTO

- **FEITO:** trilhas do nascimento e reate. `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`, testes `app/chamados/tests/test_emissao_reata_orfa.py:57,137,151,230,257,294,303`.
- **FEITO:** porta canônica de reate e contador. `app/chamados/reconciliador.py:1842,1890`, `app/chamados/management/commands/reconciliar_chamados.py:113,132`, testes `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53,61,114` e `test_selo_universo_reconciliador.py:70`.
- **ABERTO:** publicação do contador no estado e RELATO. `app/docs/BACKLOG.md:2192`.
- **SUPERADO:** layout inválido pela CODIGO-DOMINIO-VALIDO. `app/docs/BACKLOG.md:2181`, `app/folha/export.py:993`, `app/folha/tests/test_codigo_dominio_invalido.py:90,96`. Correção cadastral individual [nao verificado].
- **ABERTO:** estancar o nascimento sem destino. `app/chamados/services/disputa_emissao.py:490`, teste que conserva órfã `app/chamados/tests/test_emissao_reata_orfa.py:137`.
- **FEITO:** validação pela porta existente, inclusive órfã no cartão do pai. `app/chamados/services/fio.py:845`, teste `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- **ABERTO:** destino terminal de todo estoque residual. `app/chamados/tests/test_raiz_disputa_acervo.py:174`, `app/chamados/services/vigia_fio.py:210`.
- **ABERTO:** alinhamento do acervo pai/disputa. `app/docs/BACKLOG.md:2348`. Guarda existente em `app/chamados/models.py:185`, teste `app/chamados/tests/test_disputa_s127.py:58`.
- **ABERTO:** critérios do corte de reabertura, queda do contador, quatro perguntas 72012–72015 validáveis e DIFF de dinheiro [nao verificado]. Funções reais `app/chamados/reconciliador.py:1842`, `app/chamados/services/fio.py:380`, `app/folha/services/vigia_txt.py:120`.

**Resto:** Estancar nascimento sem destino, dar destino terminal ao estoque, alinhar pai/disputa, publicar vigia e provar queda, quatro validações e DIFF. `app/docs/CORTES.md:745-750`.

## 19/12 04:48 · sessao 39dbc46812d9 · - · - · origem=Ronald (tmux)

### FIO-E0-V4-E4B — ABERTA COM RESTO

- **FEITO** — backfill pela porta canônica, com planejamento pelo C19, reabertura pelo S143, registro append-only e fábrica/materializador. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-121,202-238`. Testes `app/chamados/tests/test_e4_backfill.py:117-145,167-184` e `test_e4_passivo.py:57-97`. Aval `app/docs/PROMPTS.md:2042,2075`.
- **FEITO** — DRY padrão por competência, rollback, DIFF, relação de exportadas, guarda e revalidação. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358-405,435-446,509-510,594-613,646-656`. Testes `app/chamados/tests/test_e4b_classe_e_memoria.py:733-798` e `test_e4b_c4_orm.py:668-687`.
- **SUPERADO** — divergência de 116+112 dias entre tarefa e vigia, pela E3-TROCA-PELO-DIFF (`app/docs/PROMPTS.md:2078`, `app/docs/BACKLOG.md:2570`). O vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644-654`, testado em `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174-198`. Contagem atual [nao verificado].
- **SUPERADO** — pergunta de lei dos 42+3 dias pelo aval E4B-CLASSE-E-ALCANCE (`app/docs/PROMPTS.md:2075`, `app/docs/RELATO-ARQUIVO.md:46969`). Implementação `app/chamados/services/disputa_emissao.py:2102-2150`, testes `app/chamados/tests/test_e4_passivo.py:74-97`.
- **ABERTO** — itens 18–19 permanecem no fim do programa, expressamente em `app/docs/PROMPTS.md:2141,2320,2326` e `app/docs/GRADE-MESTRA.md:765`. O apply dos 24 depende da COMP-PAGA (`app/docs/BACKLOG.md:2411`). Execução produtiva, DIFF atual, push e números atuais [nao verificado]. Funções reais `app/chamados/services/vigia_fio.py:524`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:365`.

**Resto** — Itens 18–19 no fim do programa: DIFF das exportadas, autorização ! e apply/recalculo. (`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320,2326`)

### GRADE-MESTRA — ARQUIVA FEITA

- **FEITO** — documento por obra, nove casas, estados, contagem por balde, complementos por mãe e obsoletas separadas. `app/docs/GRADE-MESTRA.md:1-30,574,1608`, `bin/placar_grade.py:32-45,72-85,415-511`. Testes `bin/tests/test_grade_fonte_em_dados.py:146-175,608-656`.
- **SUPERADO** — Markdown como fonte, pelo aval GRADE-FONTE-EM-DADOS (`app/docs/PROMPTS.md:3495,3551`). JSON com um registro por linha (`app/docs/GRADE-MESTRA.json:3-8`), Markdown gerado (`bin/placar_grade.py:520-550`). MAPA-20-DERIVADO declarado obsoleto em `app/docs/GRADE-MESTRA.md:1674`.
- **FEITO** — escritor único do cabeçalho e placar, selo e caminho de publicação. `bin/placar_grade.py:520-550,722-746`, `bin/relato.sh:114-127,224,246,260-262`, `bin/tests/test_placar_grade.sh:8-21`, `bin/tests/test_grade_fonte_em_dados.py:289-332`.
- A segunda passada histórica está registrada em `app/docs/GRADE-MESTRA.md:7`. O instrumento prova a existência das categorias, a amostra histórica, os logs e a publicação externa permanecem [nao verificado]. A manutenção em cada commit é conduta pela L-106, `app/docs/LEIS.md:134`. Cumprimento em todos os commits [nao verificado].

## 19/12 04:47 · sessao bbe992f5a8be · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, R1–R4, tetos e suite | onde: app/chamados/reconciliador.py:1141

## 1. Cura entregue

- **D1.** A posse da trava é consultada antes da primeira leitura de `_ex`. Quem chega a `abrir` sem essa posse adquire a trava e relê o chamado. A recusa barata antecede o atomic. `app/chamados/reconciliador.py:1111-1152`.
- **D2.** A função local `_vetada` reúne os vetos existentes. Quando B perde a condição de vivo, eles voltam a valer sob a trava, seguidos da consulta de cobrança viva. `app/chamados/reconciliador.py:1042-1108,1144-1152`.
- **D3.** A classificação é atualizada nos dois sentidos. Se B passou a vivo, a costura prossegue pelo destino vigente. `app/chamados/reconciliador.py:1145-1152`.
- **D6.** R1–R3 foram preservados integralmente. Os testes novos foram acrescentados depois deles. `app/chamados/tests/test_emissao_reemite_c2.py:402-441,496-587`.

A chamada da régua permanece na origem, avaliada sob demanda, para preservar o censo AST existente. A conferência isolada desse censo em memória encontrou a ocorrência esperada. `app/chamados/reconciliador.py:1039,1104`, `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

`abrir` continua sendo a porta de nascimento e renascimento. O reaponte permanece posterior ao atomic da emissão. `app/chamados/models.py:998-1024`, `app/chamados/reconciliador.py:1171,1215`.

## 2. D5 — lavra no mesmo ato

**A lavra pode invalidar a classificação mesmo com o Colaborador travado.**

`julgar_celula` admite julgamento síncrono sob essa trava e o cartório pode executar `reconciliar` por dedup. `app/ponto/services/cartorio.py:2426-2447,2482,1113,1966`.

Por isso, `_ctx_c2` registra a tentativa de lavra. Depois dela, o C2 relê B e recompõe a autorização, inclusive quando a tentativa levantou uma exceção capturada pelo contexto. `app/chamados/reconciliador.py:865,895,1162-1170`.

Acrescentei um RED específico que simula a chamada síncrona do cartório utilizando as portas reais de lavra e encerramento. `app/chamados/tests/test_emissao_reemite_c2.py:557-587`. Execução PostgreSQL [nao verificado].

## 3. D4 — conta de consultas

Convenções da conta estática:

- **G** — consultas dos gates comuns.
- **E** — consultas adicionais dos vetos de emissão.
- **V** — custo de reaplicar `_vetada(False)`.
- **Q** — consulta C8 e eventual busca das outras cobranças.
- **A** — preparação do contexto, `abrir` e costura, quando autorizados.

`app/chamados/reconciliador.py:1042-1137,1159-1215`.

| Caminho | Base | Entrega | Delta |
|---|---:|---:|---:|
| Recusa barata de emissão | Mesmo prefixo de gates | Mesmo prefixo | 0 |
| B vivo, C já travado | 1 + G + 1 + A | 1 + G + A | −1 |
| B continua vivo, C ainda livre | 1 + G + 1 + A | 1 + G + 4 + A | +3 |
| Emissão, C já travado | 1 + G + E + 3 + Q + A | 1 + G + E + 2 + Q + A | −1 |
| Emissão, C ainda livre | 1 + G + E + 3 + Q + A | 1 + G + E + 4 + Q + A | +1 |

A conta considera uma execução sem tentativa de lavra, com o custo transacional equivalente ao caminho medido no anexo x_3. A consulta de protestos anteriormente feita na costura viva foi dispensada. `app/chamados/reconciliador.py:1068-1075,1141-1152`.

Nos caminhos de mudança de estado:

- **Vivo → terminal:** a emissão passa a pagar V e, se autorizada, Q.
- **Terminal → vivo:** a releitura acrescenta uma consulta e dispensa Q.
- **Tentativa de lavra:** acrescenta uma releitura, com reposição dos vetos se B perdeu a condição de vivo.

`app/chamados/reconciliador.py:1144-1170`.

**Teto 224:** a fixture cria os chamados pela porta que registra C antes da medição. A costura ordinária reutiliza essa posse, com delta estático de −1 por costura. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-534`, `app/chamados/models.py:1157-1165`, `app/chamados/services/trava_do_colaborador.py:55-84`.

**Teto 32:** o veto barato permanece anterior à aquisição da trava, com delta estático zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:404-414`, `app/chamados/reconciliador.py:1111-1118`.

Os dois tetos permanecem intactos. Resultado medido [nao verificado].

## 4. RED-CERTO

| Teste | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| RED A — B fecha por dedup | False, B resolvido, T único vivo, zero renascimentos | M1 |
| RED B — B renasce durante a espera | True, pergunta costurada em B | M3 |
| Controle — B continua vivo | Costura mesmo abaixo do piso e com T vivo | Controle |
| RED C — B fecha sem T | False, B terminal, zero renascimentos | M2 |
| RED da lavra síncrona | B terminal, T único vivo, zero renascimentos | M4 |

`app/chamados/tests/test_emissao_reemite_c2.py:496,515,534,547,557`.

O intercalador existente confirma a espera pela trava através de `pg_blocking_pids`. O primeiro encerramento permanece sem commit enquanto a segunda conexão lê o estado anteriormente confirmado. A trilha de renascimento é conferida diretamente em `LogAuditoria`. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,466-493`.

Os REDs A e C também verificam que o próprio gate admitiria o renascimento pelo marco de saída, evitando um teste verde por recusa independente da cura. `app/chamados/tests/test_emissao_reemite_c2.py:466-475`.

Execução dos REDs e morte dos mutantes [nao verificado].

## 5. Mutantes sobre a entrega

Os quatro textos mutantes foram compilados em memória. Execução ORM [nao verificado].

### M1 — retira a releitura sob C

RED esperado em `test_RED_A_b_fecha_por_dedup_entre_leitura_e_trava`, pela transição indevida de renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:486,496`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1142,8 +1142,6 @@
         if not _ja_travado:
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M2 — relê sem repor os vetos de emissão

RED esperado em `test_RED_C_b_fecha_sem_outra_cobranca_e_o_piso_veta_renascimento`. A consulta C8 encontra o dia sem cobrança viva e o piso deixa de impedir o renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:547`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1144,9 +1144,6 @@
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
-            if _era_costura and not _costura_no_vivo and _vetada(False):
-                return False
         if not _costura_no_vivo and _outra_cobranca_responde():
             return False
 
```

### M3 — elimina o sentido inverso

RED esperado em `test_RED_B_b_renasce_entre_leitura_e_trava`, porque C8 veta a costura no próprio B renascido. `app/chamados/tests/test_emissao_reemite_c2.py:515`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1143,7 +1143,7 @@
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+            _costura_no_vivo = _era_costura and _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M4 — elimina a revalidação após a lavra

RED esperado em `test_RED_lavra_do_contexto_fecha_b_sob_a_trava`, pela possibilidade de renascimento de B após o encerramento síncrono. `app/chamados/tests/test_emissao_reemite_c2.py:557`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1159,15 +1159,6 @@
         contexto = _ctx_c2(colab, dia, data_ctx, ao_tentar_lavra=_avisar_lavra)
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if tentou_lavrar:
-            _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            if not _costura_no_vivo:
-                if _era_costura and _vetada(False):
-                    return False
-                if _outra_cobranca_responde():
-                    return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

## 6. Verificações realizadas

- Compilação em memória dos três arquivos alterados: OK.
- Selo de memória: 2 testes OK, com ajuste exclusivo dos dublês. `app/chamados/tests/test_e4b_c4v11_memoria.py:89,115`.
- Censo AST isolado da régua: ocorrência esperada preservada. `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

Django, PostgreSQL, R1–R4, REDs ORM, mutantes executados, tetos medidos, suite integral e causalidade em produção [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:953`, testemunha=`_ex` lido sob a trava em `:1145`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:496`, quem-mais-le=reates por batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:498`, `app/chamados/signals.py:383`), juízes novos=0, padrão=escritor único.

_4822 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
