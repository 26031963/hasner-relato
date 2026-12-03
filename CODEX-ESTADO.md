# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 15:16** · publicado em **03/12/2026 15:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 15:16 · sessao 4d6aa6cd1a3f · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO — c18 aplicada. RED #1 e #2 em memória com rc 0, mutantes com rc 1. O teto de 55 queries e a igualdade HTML==PDF renderizada seguem [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:178`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195`, `app/core/tests/test_selo_performance.py:257`, `app/ponto/tests/test_razao_sobra_leitores.py:131`.

| Item | Sítio | Causa | Correção | rc |
|---|---|---|---|---|
| 1 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799` | Dublê sem o contrato de sobras. | Expor as funções que o calendário importa. `app/chamados/tests/e3_lu3_apoio.py:96` | 0 |
| 2 | `app/core/tests/test_selo_performance.py:409` | O anexo registrou 68 queries para o teto 55. A grade viva relia a janela. | Repassar a carga de vínculos, células e batidas ao pareador existente, preservando os recortes e as duas atas. Reusar células e vínculos nos leitores do calendário. `app/colaboradores/services/calendario.py:254`, `:360`, `:387`, `:452`, `app/escala/utils.py:1422`, `:1702`, `:2029` | 0 nos dois REDs em memória. SQL [nao verificado] |
| 3 | `app/core/tests/test_contract_esmeril.py:22` | B023 na captura de `lavra`. | Vincular `lavra` no argumento default da lambda. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:543` | Ruff 0. Base 1 |
| 4 | `app/core/tests/test_contract_juiz_tela.py:34` | Três impressões antigas ainda no registro. | Sessão. Textos e linhas abaixo. `app/core/juizes.py:911`, `:959`, `:963` | 1, três impressões ausentes |
| 5 | `app/escala/tests/test_selo_grade_pede_o_instante.py:143` | O repasse usava `_agora`. | Passar `agora=agora` ao leitor. `app/colaboradores/services/calendario.py:360` | 0 |
| 6 | `app/escala/tests/test_selo_grade_pede_o_instante.py:157` | O fallback lia o relógio dentro do chamador examinado pelo selo. | Resolver o instante na borda e usar o mesmo valor na carga. `app/colaboradores/services/calendario.py:188`, `:196` | 0 |
| 7 | `app/core/tests/test_medida_turno_do_par.py:566` | Endereços B1 deslocados. | Registrar calendário em 278, os três sítios do anexo em 1081, 442 e 292 e as seis linhas deslocadas pelo ajuste da grade. `app/core/tests/test_medida_turno_do_par.py:282`, `:288`, `:329`, `:330`, `:349` | 0 |
| 8 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:763` | O import impedia alcançar o caso sem turno aberto. | Dublê com contrato de sobras e períodos vazios. `app/chamados/tests/e3_lu3_apoio.py:72`, `:96` | 0 |
| 9 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:763` | O import impedia alcançar o caso com turno aberto. | Dublê com período aberto, batida apurada e vínculo com o dia. `app/chamados/tests/e3_lu3_apoio.py:72`, `:83`, `:120` | 0 |
| 10 | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:784` | O import falhava antes da autoridade da folha. | O dublê volta a alcançar a falha injetada na autoridade e o aviso `dia em aberto falhou`. `app/chamados/tests/e3_lu3_apoio.py:75`, `:120`, `app/colaboradores/services/calendario.py:617` | 0 |
| 11 | `app/core/tests/test_selo_mapa_contrato.py:41` | Dois módulos registrados sem inscrição de bolha. | Inscrever os contratos nas docstrings. `app/escala/orfa_classe.py:3`, `app/ponto/juiz_dia_aberto.py:3` | 0 |
| 12 | `app/core/tests/test_selo_diagrama_do_codigo.py:44` | O anexo aponta divergência entre o diagrama e o registro. | Sessão regenera `ARQUITETURA.mmd` e `MAPA.md`. `app/core/management/commands/gerar_diagrama.py:911` | [nao verificado] |
| 13 | `app/core/tests/test_selo_diagrama_do_codigo.py:85` | Após restaurar o `.mmd`, o teste volta a encontrar a divergência do item 12. | Sessão roda o teste após regenerar os dois arquivos. `app/core/tests/test_selo_diagrama_do_codigo.py:94`, `:98` | [nao verificado] |

**RED-CERTO**

- **Repasse da carga.** c17 rc 1, c18 rc 0. Mutante rc 1 ao retirar `carga=_carga` da chamada à grade viva. `app/colaboradores/services/calendario.py:360`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:49`.
- **Recorte e atas.** c17 rc 1 porque a carga ainda não aceita `dias_anteriores`, c18 rc 0. Três mutantes deram rc 1 separadamente. Retirar o dia adicional encurta a leitura de células, retirar o filtro por instante inclui a batida adicional no calendário e descartar a ata montada repete a ata anterior no segundo pareamento. `app/ponto/turnos.py:3069`, `:3120`, `:3153`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:60`.
- **#1.** c14 e mutante rc 1, c18 rc 0. Tirar da exclusão a hora atual da batida vinculada faz `21:16` reaparecer na grade regular. `app/ponto/services/espelho.py:793`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:178`.
- **#2.** c14 e mutante rc 1, c18 rc 0. Apagar o veto à entrada vinculada faz a data voltar a `datas_turno_aberto`. `app/ponto/juiz_dia_aberto.py:18`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195`.

O recorte sem banco passou 51 testes, a catraca passou 35, o selo de relógio passou os oito testes de AST e os selos vizinhos de apuração passaram 11. Os dois testes de render em memória pararam no import de `django.template`. Um recorte adicional de `test_e3_pos_suite_sem_banco` teve cinco erros de import de Django. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:407`, `app/core/tests/test_medida_turno_do_par.py:524`, `app/escala/tests/test_selo_grade_pede_o_instante.py:131`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:195`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:86`, `:176`.

**Para a sessão**

- Reancorar a impressão de períodos em `app/ponto/services/espelho.py:440` com `resultados_por_entrada = {periodo.entrada: periodo for periodo in periodos}`. Registro atual em `app/core/juizes.py:911`.
- Reancorar a célula do calendário em `app/templates/ponto/espelho.html:151` com `{% for d in sem.dias %}{% if d.tem_card %}`. Registro atual em `app/core/juizes.py:959`.
- Dar baixa no trecho **Aberto**, que agora lê `{% if dia.realizado_aberto %}` em `app/templates/ponto/espelho.html:199`. Para o trecho **Alerta/OK/Verificar**, a impressão em `app/templates/ponto/espelho.html:207` é `          {% if t.alertas %}`, com dez espaços iniciais para distinguir o outro uso da condição na linha 314. Registro atual em `app/core/juizes.py:963`.
- Regenerar `ARQUITETURA.mmd` e `MAPA.md` com `PYTHONDONTWRITEBYTECODE=1 python3 manage.py gerar_diagrama` no container da cópia. A checagem local somente leitura parou no import de Django. `app/core/management/commands/gerar_diagrama.py:920`, `:931`, `:953`, `app/ponto/services/cartorio.py:29`.

Recorte `--only` para a sessão, pelo caminho da pista definido em `bin/suite.sh:321`.

```bash
alvos=(
  chamados.tests.test_e3_degrau_dono_e_porta
  colaboradores.tests.test_calendario_le_dia_pago
  colaboradores.tests.test_relogio_riscado_calendario
  core.tests.test_selo_performance.SeloPerformanceTest.test_calendario
  core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero
  core.tests.test_medida_turno_do_par
  core.tests.test_selo_mapa_contrato
  escala.tests.test_selo_grade_pede_o_instante
  escala.tests.test_razao_sobra_fonte
  ponto.tests.test_e4_carga_paridade
  ponto.tests.test_razao_sobra_c11_sem_banco
  ponto.tests.test_razao_sobra_leitores
)
PYTHONDONTWRITEBYTECODE=1 bash bin/suite.sh \
  --dir /home/ronald/wt-codex-razao-da-sobra-121013 --only "${alvos[*]}"
```

```text
RAZAO-DA-SOBRA c18: reaproveitar a carga da janela no calendário

OBRA: RAZAO-DA-SOBRA
LEI-AKITA: origem=ORDEM-ACERTO-0303-0850 (6), app/colaboradores/services/calendario.py:360, testemunha=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:49 e app/ponto/tests/test_razao_sobra_leitores.py:131, RED=inteira_c17 13 falhas A, quem-mais-le=drawer em app/colaboradores/services/drawer.py:123 e folha em app/relatorios/cartao_pela_celula.py:302, juizes novos=0, padrao=fonte unica
```

## 03/12 15:05 · sessao e1aff676bf00 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: pronto | faltam o carimbo e a lavra da foto original, a execução na sombra e a contraprova dos cinco C [nao verificado]

O roteiro usa `a7db5c67a → 848b71c76`, os oito IDs do anexo e o cruzamento completo com 10, 11 e 12/2026. O comparador exige os 13 deltas do anexo, os selos dos dois scripts em cada lado e a mesma lavra nos dois lados. Os resultados da sonda e o K6 da foto original continuam [nao verificado]. [anexo r.md:1–26] [anexo lanca.sh:3–16]

**Execução em leitura.** `lanca.sh --com-a-sombra` toma o mesmo `flock` da casa com o descritor aberto para leitura. A opção `--wrapper-original` reproduz literalmente a chamada a `bin/sombra.sh --com-a-sombra` do anexo. Essa opção lê a lavra de produção, atualiza dois snapshots no banco lateral e escreve arquivos do wrapper. Para a restrição de leitura, use a primeira forma, na sombra já preparada, com o `leitor` já provisionado. Os conteúdos abaixo ficam nesta resposta. A disponibilidade da foto e do `leitor` no host de execução está [nao verificado]. [bin/sombra_trava.sh:15–38] [bin/sombra.sh:136–167,452–461,483–493] [bin/sonda_leitura.sh:7–15,93–105,136–193]

### `logs/RAMO2-HERANCA-VAO/sonda_dono4/lanca.sh`

Passe `FOTO_CARIMBO` como o SHA-256 de `.sombra_stamp` **do diff original**, `FOTO_DIA` como o dia daquele par em São Paulo e `FOTO_LAVRA` no formato `md5=… data_ref_prod=AAAA-MM-DD`. O launcher confere carimbo e dia dentro da trava, antes e depois das duas leituras. O anexo fornece o procedimento de comparação, e os valores originais dessas três entradas estão [nao verificado]. [anexo lanca.sh:8–14] [bin/sombra.sh:81–83,164,452–461]

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /home/ronald/saas-hasner

D="$PWD/logs/RAMO2-HERANCA-VAO/sonda_dono4"
antes=/home/ronald/wt-codex-heranca-antes-123245
obra=/home/ronald/wt-codex-heranca-pouso-123245 [nao verificado]
script=sonda_dono4.py
export SOMBRA_TRAVA_TIMEOUT="${SOMBRA_TRAVA_TIMEOUT:-7200}"

falha() {
    printf 'SONDA_DONO4_FALHA %s\n' "$1" >&2
    exit 1
}

foto() {
    local sha
    sha=$(sha256sum .sombra_stamp) || return
    [[ ${sha%% *} == "$FOTO_CARIMBO" ]] &&
        [[ $(TZ=America/Sao_Paulo date +%F) == "$FOTO_DIA" ]]
}

arvore() {
    local dir=$1 sha=$2 atual extras
    atual=$(git --no-optional-locks -C "$dir" rev-parse HEAD) || return
    [[ $atual == "$sha" ]] || return 1
    git --no-optional-locks -C "$dir" diff --quiet HEAD -- app || return
    extras=$(git --no-optional-locks -C "$dir" ls-files --others \
        --exclude-standard -- app) || return
    [[ -z $extras ]]
}

filtra() {
    grep -E '^(SONDA_(LADO|FOTO|DADO|K6|DADOS_OK|K6_OK) |lavra_de_prod=OK )'
}

leitura() {
    docker run --rm --read-only --log-driver=none --workdir /app \
        --cpuset-cpus "$TESTE_CPUSET" --cpus 1 \
        --network sonda_leitura --env-file "$PWD/logs/.env_leitor" \
        -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
        -e POSTGRES_DB=sombra -e TZ=America/Sao_Paulo \
        -e 'PGOPTIONS=-c default_transaction_read_only=on' \
        -e SONDA_DONO4_LEITOR=1 \
        --mount "type=bind,src=$SOMBRA_ARVORE,dst=/app,readonly" \
        --mount "type=bind,src=$PWD/logs/sombra,dst=/sombra,readonly" \
        saas-hasner-core:latest python -B -c '
import runpy
import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()
from django_tenants.utils import schema_context

with schema_context("juliani"):
    runpy.run_path("/sombra/sonda_dono4.py")
'
}

par() {
    local modo=$1 lado dir
    foto || falha foto_antes
    arvore "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4 ||
        falha arvore_antes
    arvore "$obra" 848b71c763f557cdb0b2801b80a3b81ca4c46556 ||
        falha arvore_obra

    for lado in antes obra; do
        dir=$antes
        if [[ $lado == obra ]]; then dir=$obra; fi
        printf 'SONDA_LADO %s\n' "$lado"
        if [[ $modo == original ]]; then
            SOMBRA_ARVORE="$dir/app" bash bin/sombra.sh \
                --rodar "$script" "sonda_dono4_$lado" 2>&1 | filtra
        else
            SOMBRA_ARVORE="$dir/app" leitura 2>&1 | filtra
        fi
    done

    foto || falha foto_depois
    arvore "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4 ||
        falha arvore_antes_depois
    arvore "$obra" 848b71c763f557cdb0b2801b80a3b81ca4c46556 ||
        falha arvore_obra_depois
}

: "${FOTO_CARIMBO:?SHA-256 do carimbo original}"
: "${FOTO_DIA:?dia do diff original em Sao Paulo}"
: "${FOTO_LAVRA:?md5 e data_ref_prod do diff original}"
export FOTO_CARIMBO FOTO_DIA FOTO_LAVRA
[[ $FOTO_CARIMBO =~ ^[0-9a-f]{64}$ ]] || falha formato_carimbo
[[ $FOTO_LAVRA =~ ^md5=[0-9a-f]{32}\ data_ref_prod=[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] ||
    falha formato_lavra

if [[ ${1:-} == --dentro ]]; then
    [[ ${SOMBRA_TRAVA_HERDADA:-} == 1 ]] || falha trava
    par original
    exit
fi

[[ ${1:-} == --com-a-sombra ]] || falha modo
unset SOMBRA_TRAVA_HERDADA SOMBRA_TRAVA_ID

case "${2:-leitura}" in
    leitura)
        source bin/recursos.sh
        [[ -r logs/.env_leitor ]] || falha leitor_preexistente
        exec 8<logs/sombra.lock
        flock -x -w "$SOMBRA_TRAVA_TIMEOUT" 8 || falha trava
        saida=$(par leitura) || falha par_leitura
        ;;
    --wrapper-original)
        foto || falha foto_antes_do_wrapper
        saida=$(SOMBRA_ARVORE="$antes/app" bash bin/sombra.sh \
            --com-a-sombra RAMO2-HERANCA-VAO-sonda_dono4 -- \
            bash "$D/lanca.sh" --dentro </dev/null) || falha par_original
        mapfile -t lacres < <(grep '^lavra_de_prod=OK ' <<<"$saida")
        [[ ${#lacres[@]} == 3 ]] || falha quantidade_lacres
        for lacre in "${lacres[@]}"; do
            [[ $lacre == "lavra_de_prod=OK $FOTO_LAVRA" ]] || falha lavra_wrapper
        done
        ;;
    *) falha modo ;;
esac

python3 -B "$D/compara.py" "$FOTO_LAVRA" <<<"$saida"
```

### `logs/sombra/sonda_dono4_k6.py`

O total usa todas as linhas de `ExportacaoDominio` da tripla. O booleano vem de `competencia_entregue`, que resolve a vigência e a invalidação. O script lê os dois na mesma transação da geometria. [app/folha/export.py:661–699]

```python
from collections import defaultdict

from folha.export import competencia_entregue
from folha.models import ExportacaoDominio


def coletar_k6(colabs, meses, ano):
    por_empresa = defaultdict(list)
    for cid, colab in sorted(colabs.items()):
        por_empresa[colab.empresa_id].append(cid)

    linhas = []
    for empresa, ids in sorted(por_empresa.items()):
        for mes in meses:
            total = ExportacaoDominio.objects.filter(
                empresa_id=empresa, mes=mes, ano=ano,
            ).count()
            linhas.append({
                "empresa": empresa,
                "competencia": f"{mes:02d}/{ano}",
                "ids": ids,
                "ExportacaoDominio": total,
                "competencia_entregue": competencia_entregue(empresa, mes, ano),
            })
    return linhas
```

### `logs/sombra/sonda_dono4.py`

A sonda chama o fechamento real com `somente_leitura=True` e observa as chamadas em memória. Para o 82 distingue **dia publicado** de **dia usado na dobra**, e identifica separadamente a promoção feita no mensal. Para o 215 lê o marco efetivamente passado à tolerância, inclusive no turno partido, e colhe cada passagem pelo teto, inclusive quando há duas. A saída órfã leva o instante da batida e o motivo do adaptador. Quando o motor não publicou um dia para aquele par, o campo vem `null`. [a7db5c67a:app/ponto/services/fechamento.py:340–349,1069–1088] [848b71c76:app/ponto/services/fechamento.py:389–422,1109–1128,1162,1260–1267] [848b71c76:app/ponto/motor_calculo_v2.py:1150–1158,1918–1939,2350–2409,2590–2654,3277–3284,3390–3394] [app/ponto/adaptador_motor.py:24–45] [app/ponto/services/dia_pago.py:126–157]

```python
import inspect
import json
import logging
import os
import runpy
import sys
from datetime import timedelta, timezone as tz

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from inteligencia.models import MetricaSnapshot
from ponto import motor_calculo_v2 as M
from ponto.adaptador_motor import periodos_de_turnos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.e6_oraculo import InsumosDoDono
from ponto.services import fechamento as F
from ponto.services.dia_pago import _dia_de, dobra_da_folga_feriado
from ponto.services.esmeril_espelho import (
    CHAVE_LAVRA, CHAVE_LAVRA_DE_PROD, _md5_da_lavra,
)

IDS = (82, 114, 215, 278, 297, 446, 468, 922)
MESES = (10, 11, 12)
ANO = 2026
UTC3 = tz(-timedelta(hours=3))
CAMPOS = (
    "inconsistencias", "horas_reflexo_dsr", "horas_extras",
    "horas_extras_100", "horas_extras_100_feriado",
    "horas_saida_antecipada", "turnos_abertos",
)
MENSAL = F.recalcular_fechamento_mes.__code__
FATIA = F.apurar_por_fatia.__code__
BASE = M.MotorBase.calcular_mes.__code__
MOTORES = {
    BASE, M.MotorTurnoPartido.calcular_mes.__code__,
    M.MotorComercial.calcular_mes.__code__,
}
TETO = M.MotorBase._aplicar_teto_pontualidade.__code__
TOLERANCIA = M.MotorBase.aplicar_tolerancia.__code__
DOBRA_NORMAL = M.MotorBase._escrever_dobra_do_dia.__code__
DOBRA_FOLGA = dobra_da_folga_feriado.__code__
ADAPTADOR = periodos_de_turnos.__code__
VIA_AUTORIDADE = M._periodos_via_autoridade.__code__
FILTRO = getattr(F, "_batidas_na_borda_do_feriado", None)
COD_FILTRO = FILTRO.__code__ if FILTRO else None


def exige(condicao, motivo):
    if not condicao:
        raise RuntimeError(motivo)


def linha(funcao, texto):
    fonte, primeira = inspect.getsourcelines(funcao)
    achadas = [i for i, s in enumerate(fonte, primeira) if s.strip() == texto]
    exige(len(achadas) == 1, "gancho de linha ambiguo ou ausente")
    return achadas[0]


GAP = linha(M.MotorBase.calcular_mes, "if 0 <= _gap_h <= 6:")
RECORTE = linha(M.MotorBase.calcular_mes, "if data_ini and data_jornada < data_ini:")
SEM_MOVIMENTO = linha(F.recalcular_fechamento_mes, "if sem_movimento:")


def instante(dt):
    return M.localizar(dt).astimezone(UTC3).isoformat() if dt is not None else None


def par(e, s):
    return [instante(e), instante(s)]


def par_turno(t):
    return par(t.entrada.timestamp if t.entrada else None,
               t.saida.timestamp if t.saida else None)


def emitir(tag, valor):
    print(tag, json.dumps(valor, ensure_ascii=False, default=str), flush=True)


class Coleta:
    def __init__(self, cid):
        self.cid = cid
        self.fatias = []
        self.atual = None
        self.retidos = []
        self.dobras = {}
        self.tetos = {}
        self.marcos = {}
        self.cxr = []
        self.sem_movimento = None
        self.gap = False

    def trace(self, f, evento, arg):
        if evento != "call":
            return
        c = f.f_code
        pai = f.f_back
        if c in MOTORES and pai.f_code is FATIA and pai.f_back.f_code is MENSAL:
            s = f.f_locals
            exige(s["colaborador_id"] == self.cid, "colaborador fora do escopo")
            exige(self.atual is None, "fatia sobreposta")
            fatia = {
                "intervalo": [s["data_ini"], s["data_fim"]],
                "motor": type(s["self"]).__name__,
                "pares_retidos_no_filtro": self.retidos,
                "pareamento": [], "anomalias": [],
            }
            self.retidos = []
            self.atual = fatia
            self.fatias.append(fatia)
            return self.fim_fatia if c is not BASE else self.base
        if c is MENSAL or (c is COD_FILTRO and pai.f_code is FATIA):
            return self.mensal
        if self.atual is None:
            return
        if c is BASE:
            return self.base
        if c is ADAPTADOR and pai.f_code is VIA_AUTORIDADE:
            if pai.f_back.f_back.f_code is BASE:
                return self.adaptador
        if self.cid == 215 and c is TETO:
            dados = f.f_locals
            mapa = dados["dia_por_periodo"]
            antes = [(p, p.minutos_saida_antecipada, mapa.get(id(p)))
                     for p in dados["resultado"].periodos]

            def fim_teto(frame, evento, arg):
                if evento == "return":
                    for p, valor, dia in antes:
                        self.tetos.setdefault(id(p), []).append({
                            "dia_usado": dia,
                            "antes_min": valor,
                            "depois_min": p.minutos_saida_antecipada,
                        })
                return fim_teto

            f.f_trace_lines = False
            return fim_teto
        if self.cid == 215 and c is TOLERANCIA:
            periodo = pai.f_locals.get("periodo")
            if pai.f_code is M.MotorTurnoPartido.calcular_mes.__code__:
                periodo = pai.f_locals.get("_melhor")
            if periodo is not None:
                self.marcos[id(periodo)] = instante(f.f_locals["prevista_saida"])
        if self.cid == 82 and c is DOBRA_NORMAL:
            dados = pai.f_locals
            dia = dados.get("dia_par", dados.get("dia"))
            for p in f.f_locals["periodos"]:
                self.dobras[id(p)] = ("periodo_normal", dia)
        return

    def fim_fatia(self, f, evento, r):
        if evento == "return":
            exige(r is not None, "motor sem resultado")
            exige(list(r.anomalias) == [a["motivo"] for a in self.atual["anomalias"]],
                   "anomalias do motor e do adaptador divergiram")
            self.atual["_resultado"] = r
            self.atual = None
        return self.fim_fatia

    def base(self, f, evento, arg):
        if evento == "line" and f.f_lineno == GAP:
            self.gap = 0 <= f.f_locals["_gap_h"] <= 6
        if evento == "line" and f.f_lineno == RECORTE:
            s = f.f_locals
            e, saida, dia = s["entrada"], s["saida"], s["data_jornada"]
            entrada_local = M.localizar(e)
            ramo = "dia_do_juiz"
            if self.gap:
                if s.get("dia_da_virada") is not None:
                    ramo = "virada_confirmada"
                elif s.get("cobertura"):
                    ramo = "cobertura"
                elif s.get("turno_distinto_no_feriado"):
                    ramo = "turnos_distintos_no_feriado"
                else:
                    ramo = "heranca_do_anterior"
            self.atual["pareamento"].append({
                "par": par(e, saida),
                "dia_do_juiz": s["_dia_turno_juiz"].get(
                    entrada_local, entrada_local.date()),
                "dia_atribuido_antes_do_recorte": dia,
                "ramo": ramo,
                "recortado": not s["data_ini"] <= dia <= s["data_fim"],
            })
            self.gap = False
        if f.f_back.f_code is FATIA:
            self.fim_fatia(f, evento, arg)
        return self.base

    def adaptador(self, f, evento, arg):
        if evento == "return":
            pontas = []
            for t in f.f_locals["turnos"] or ():
                if t.entrada is None and t.batidas:
                    pontas.append((par(None, t.batidas[0].timestamp), t.data_turno))
                elif t.entrada is not None and t.saida is None:
                    pontas.append((par_turno(t), t.data_turno))
            exige(len(arg[1]) == len(pontas), "anomalia sem ponta identificada")
            self.atual["anomalias"] = [
                {"par": p, "dia_do_turno": d, "motivo": motivo}
                for (p, d), motivo in zip(pontas, arg[1])
            ]
        return self.adaptador

    def mensal(self, f, evento, arg):
        if f.f_code is COD_FILTRO and evento == "return":
            s = f.f_locals
            self.retidos = [
                {"par": par_turno(t), "dia_do_turno": t.data_turno}
                for t in s.get("fechados", ())
                if t.data_turno in s.get("fora", ())
            ]
        if f.f_code is MENSAL and evento == "line" and f.f_lineno == SEM_MOVIMENTO:
            s = f.f_locals
            self.sem_movimento = s["sem_movimento"]
            self.cxr = [
                x["dia"] for x in s["resultado"].dias_cadastro_x_realidade
                if isinstance(x, dict) and x.get("dia") is not None
            ]
            if self.cid == 82:
                mapa = s["resultado"].dia_da_jornada
                for ft, minutos, _ in s.get("_dobra_fer", ()):
                    p = ft.periodo
                    self.dobras[id(p)] = (
                        "folga_promovida", _dia_de(p, mapa), minutos,
                    )
        return self.mensal

    def serializar(self, colab, inicio, fim, agora):
        insumos = {}
        donos = {}

        def dono(dia):
            if dia is None:
                return "[nao verificado]"
            if dia not in donos:
                janela = janela_atual(dia, colab.empresa)
                if janela not in insumos:
                    cxr = self.cxr if janela == (inicio, fim) else None
                    insumos[janela] = InsumosDoDono(
                        colab, *janela, timezone.localdate(agora),
                        agora=agora, cxr=cxr,
                    )
                donos[dia] = insumos[janela].dono(dia) or "[nao verificado]"
            return donos[dia]

        for fatia in self.fatias:
            r = fatia.pop("_resultado")
            publicados = {} [nao verificado]
            fatia["pares"] = []
            for classe, periodos in (("normal", r.periodos), ("folga", r.periodos_ft)):
                for p in periodos:
                    pid = id(p)
                    dia = r.dia_da_jornada.get(pid)
                    pontas = par(p.entrada, p.saida)
                    row = {"par": pontas, "dia_da_jornada": dia, "classe": classe}
                    publicados.setdefault(tuple(pontas), set()).add(dia) [nao verificado]

                    if self.cid == 82:
                        gravada = self.dobras.get(pid)
                        if classe == "normal" and p.minutos_extra_100_feriado > 0:
                            exige(gravada is not None, "dobra normal sem escritor")
                            row["dobra"] = {
                                "origem": gravada[0], "dia": gravada[1],
                                "minutos": p.minutos_extra_100_feriado,
                            }
                        if classe == "folga" and gravada and gravada[0] == "folga_promovida":
                            row["dobra"] = {
                                "origem": gravada[0], "dia": gravada[1],
                                "minutos": gravada[2],
                            }
                        if "dobra" in row:
                            row["dono_L099"] = dono(row["dobra"]["dia"])

                    if self.cid == 215:
                        row.update(
                            aberto=p.turno_aberto,
                            marco_saida=self.marcos.get(pid),
                            teto=self.tetos.get(pid, []),
                            antecipada_final_min=p.minutos_saida_antecipada,
                        )
                        if p.turno_aberto or p.minutos_saida_antecipada or any(
                            t["antes_min"] or t["depois_min"] for t in row["teto"]
                        ):
                            row["dono_L099"] = dono(dia)
                    fatia["pares"].append(row)

            for a in fatia["anomalias"]:
                candidatos = publicados.get(tuple(a["par"]), set()) [nao verificado]
                a["dia_da_jornada"] = next(iter(candidatos)) if len(candidatos) == 1 else None
                a["dono_L099"] = dono(a["dia_da_jornada"] or a["dia_do_turno"])

            if self.cid in (82, 215):
                for p in fatia["pareamento"]:
                    if p["recortado"]:
                        p["dono_L099"] = dono(p["dia_atribuido_antes_do_recorte"])
        return self.fatias


def lavra():
    dados = {}
    for chave in (CH

[truncado em 20000 de 30691 caracteres]

## 03/12 15:05 · sessao d4385737e0b2 · ROTA-PISTA-PRIMEIRO · censo · origem=Code

RESUMO: A inteira de pouso elegível já vai à pista3 nesta cópia. A fatia (2) troca o host fixo pela escolha por vaga, usa a lista de montagem para excluir resíduos e vincula a coleta ao host que aceitou o job. `bin/suite.sh:119–151,445–512,538–548,681–691,714–720`

## ESCRITORES

- **Entrada e pouso inteiro.** `_RP_POUSO=1` quando há `--dir`, motivo `pouso <OBRA>` e o argv efetivo tem exatamente as `LABELS` da régua. A inteira já entra em `_rota_pista`. O ramo `0:pouso*` manda à VM a seleção fora da inteira certificável. Sem `--dir`, a execução segue pelo caminho local. `--seco` termina antes da rota. `bin/suite.sh:302–318,679–692,721–723,758–768`
- **Escolha e estimativa.** `_rota_pista` fixa `pista3` no `ping`, no `estado` e no `espera` dos jobs já terminados usados para estimar a fila. O cálculo atual usa duas vagas, o relógio do `ping` e a maior duração válida entre até cinco jobs `fim`. Considera vaga imediata quando `rodando + fila < 2`. O limite é 1.800 s, reduzido por `--espera` quando menor. `_rota_vm` carimba a decisão e libera o caminho da trava. `bin/suite.sh:354–358,462–512,691,758–762`
- **Pedido e aceite.** O sítio correspondente a `_pede_pista` está dentro de `_rota_pista`. Ele publica `refs/pista/<sha>`, monta `pede <sha> [--parallel N] --only <labels>` e envia à `pista3`. Um ID válido é aceite mesmo com SSH não zero. A linha atual registra `job` e `sha`. Definição separada de `_pede_pista` [nao verificado]. `bin/suite.sh:537–549`
- **Coleta e retorno.** Há dois `espera` pós-aceite, um para pouso e outro para as demais suites, e dois `log`, com `pista3` fixo nos quatro. O pouso entrega os arquivos brutos ao certificador. Hoje, espera verde com certificador rc 1 ou vermelho remoto comprovado leva à VM. Falha de coleta ou do certificador fora do rc 1 segue pela saída de infra. `bin/suite.sh:357–358,550–624,625–649,654–676,820`
- **Bind da VM e lista do `--na-vez`.** Para pouso com SHA fixado, a VM extrai `app/` do commit. Para outra cópia, usa seu `app/`. A porta `bin/arvore_do_push.sh --montagem` escreve os destinos auxiliares, `_alvos_da_montagem` extrai `ALVOS`, e `_run` passa esses alvos ao `--na-vez` sob a trava. O `--na-vez` limpa pontos vazios e remede a cópia. Os destinos emitidos são `staticfiles` quando disponível, `.ruff_cache`, `.hypothesis`, `.mypy_cache`, `logs` e `media`. `__pycache__` e `.py[co]` já são tratados no filtro `_ignorados_app` usado pela remedição. `bin/arvore_do_push.sh:50–55,80–82,94–101` · `bin/suite.sh:49–95,119–151,703–723,752–765`

## LEITORES

- **`bin/pista_certifica.sh`.** Recebe SHA, arquivo de log e arquivo de recibo. Os exemplos usam `ssh pista`, mas a interface não recebe host e a execução atual já entrega provas buscadas na `pista3`. A origem correta é responsabilidade de quem coleta. `bin/pista_certifica.sh:13–29,59–72` · `bin/suite.sh:560,627,656`
- **`bin/volta_intermediaria.sh`.** Chama `suite.sh --dir … --volta …`, captura a saída no `.log` e decide pelo rc. Qualquer rc além de `0`, `3` e `75` entra no vermelho dos testes, inclusive `71`. Não precisa interpretar o novo campo `host=`. `bin/volta_intermediaria.sh:32–53`
- **`bin/acorda.py` e `ACORDA_*`.** Arquivo ausente da cópia. Leitura de `ACORDA_*` em `_pede_pista` e qualquer consumidor ACORDA do novo aceite [nao verificado]. O pedido visível em `suite.sh` usa SHA, paralelismo e labels. `bin/suite.sh:537–548`
- **Selos e outros leitores.** O SSH falso do selo de rota consome apenas `pista3` e descarta o host ao gravar a chamada. O selo de pouso e o C16 também esperam o formato antigo do aceite. O certificador tem selo próprio para a forma do recibo. O disjuntor e o selo de agente tratam comandos manuais `ssh pista espera/estado`. O guia de chat também mostra o aceite antigo. `bin/tests/test_suite_rota_pista.sh:43–49,177,195,274,287,506` · `bin/tests/test_suite_pouso_na_pista.sh:370–376` · `bin/tests/test_suite_pista_c16.sh:64,213,220` · `bin/tests/test_pista_certifica.sh:48–59` · `bin/disjuntor.py:2779–2782,2975–2982,3001–3011` · `bin/tests/test_agente_no_modelo.sh:264–302` · `app/docs/MODO-CHAT-CODEX.md:53–57`

**Censo dos dois greps.** A cópia não tem `.git`, então rodei `git grep --no-index -nw pista3` e `git grep --no-index -n "ssh pista"` em `bin/` e na skill. São **77** e **21** linhas, **97 linhas distintas em 9 arquivos**, com uma interseção em `bin/suite.sh:337`. Em `bin/tests/`, são **73 linhas distintas em 5 selos**. A busca literal com espaço final, `"ssh pista "`, dá **16** linhas. O hash do Git e o arquivo do aval em `logs/AVAIS-0303/rota_pista_primeiro_0312_1445.txt` ficam [nao verificado]. Usei a transcrição fornecida.

| Arquivo | `pista3` como palavra | `ssh pista` como trecho |
|---|---|---|
| `bin/tests/test_suite_rota_pista.sh` | 6 · 45, 47, 309, 315, 506, 526 | 1 · 6 |
| `bin/tests/test_suite_pouso_na_pista.sh` | 54 · 120, 129, 166, 184, 197, 251, 268, 284, 370, 371, 372, 379, 390, 391, 392, 402, 403, 406, 420, 421, 429, 432, 437, 452, 453, 463, 479, 480, 491, 493, 535, 536, 551, 552, 568, 569, 591, 598, 616, 618, 684, 685, 759, 810, 811, 831, 849, 852, 855, 862, 867, 932, 1028, 1130 | 0 |
| `bin/tests/test_suite_pista_c16.sh` | 3 · 64, 68, 213 | 0 |
| `bin/tests/test_pista_certifica.sh` | 0 | 1 · 48 |
| `bin/tests/test_agente_no_modelo.sh` | 0 | 8 · 18, 24, 264, 272, 277, 279, 301, 302 |
| `bin/suite.sh` | 12 · 31, 333, 337, 462, 466, 488, 542, 560, 586, 627, 630, 669 | 2 · 26, 337 |
| `bin/pista_certifica.sh` | 0 | 2 · 14, 15 |
| `bin/disjuntor.py` | 0 | 6 · 2781, 2962, 2981, 3002, 3005, 3010 |
| `.claude/skills/suite-e-pistas/SKILL.md` | 2 · 3, 18 | 1 · 45 |

O `PISTA3` maiúsculo da linha 16 da skill fica fora do primeiro grep. A referência congelada do selo de regras também usa `PISTA3` maiúsculo. `.claude/skills/suite-e-pistas/SKILL.md:16` · `bin/tests/claude_md_regras.ref:150` · `bin/tests/test_claude_md_regras_preservadas.sh:44`

## DECISÕES

**(a) Escolha.** Pela ordem do aval raspado e da instrução de 14:59, escolha `pista3` com vaga, senão `pista` com vaga. Se ambas estiverem cheias, escolha a menor estimativa válida dentro do limite. Na decisão por capacidade, a VM só entra quando ambas estiverem fora ou acima do limite, inclusive uma fora e a outra acima. Use relógio, estado e amostras do próprio host. Uma pista indisponível, sozinha, não encerra a escolha. Capacidade real da pista 2, contrato do lançador remoto e estimativa sem amostra válida em produção [nao verificado]. `bin/suite.sh:462–512` · `bin/tests/test_suite_pouso_na_pista.sh:601–624`

**(b) Pouso inteiro.** Use a entrada que já encaminha `pouso <OBRA>` inteiro com `--dir` à rota. A mudança nessa entrada é fazê-la escolher entre as duas pistas e certificar no host escolhido. Os outros pontos de desvio que o construtor precisa enxergar são incompatibilidade de chamada ou cópia, falha de foto/ref/pedido, recusa da certificação e vermelho remoto. Na regra nova, uma recusa do certificador impede o verde e, por si só, não autoriza VM. `bin/suite.sh:431–461,518–548,654–691`

**(c) Resíduos.** Faça a rota e a remedição consumirem a mesma fonte. Os seis destinos vêm de `--montagem` e já são lidos por `_alvos_da_montagem`. Reuse também a exclusão existente de `__pycache__` e `.py[co]`. Hoje `ALVOS` serve à limpeza de pontos vazios, enquanto `_ignorados_app` ainda usa um filtro mais estreito. Use a fonte compartilhada para que resíduos tanto `!!` quanto `??` não desqualifiquem o pouso nem entrem na foto junto com mudanças de fonte. Preserve a detecção de código alterado e de ignorados fora do conjunto. A classificação depende dos destinos da porta, inclusive quando o bind opcional de `staticfiles` não é emitido. `bin/arvore_do_push.sh:50–55,80–82` · `bin/suite.sh:74–95,119–151,445–456,514–537,717–720` · `.gitignore:2–3,12–13,53–54`

**(d) Aceite.** Imprima `ROTA PISTA: host=<h> job=<id> sha=<40>` assim que houver ID válido, inclusive quando vier com rc 255 do SSH. Passe o host do aceite a todas as releituras de `espera` e `log`. A estimativa pré-aceite usa o host de cada amostra. Falha de transporte pós-aceite segue como infra do mesmo job, rc 71. `bin/suite.sh:358,483–503,542–548,558–586,625–635`

**(e) Certificação nas duas.** O mesmo juiz compara, em **cada** pista, `AMBIENTE imagem_camadas` com o digest das `RootFS.Layers` da imagem da VM. Também confere SHA, ID comum ao log e ao recibo, `rc=0` e `oom=0` únicos, cada label da régua uma vez e `Ran = Found − podados`. O mínimo é coletar do host do aceite o log e o recibo do mesmo ID, com os campos exigidos, e chamar o certificador atual. Se um lançador não publicar a prova, o ajuste é no lançador. Paridade real de camadas e recibos reais dos dois hosts [nao verificado]. `bin/pista_certifica.sh:41–72,79–108` · `bin/recursos.sh:145–175` · `app/core/tests/test_ambiente_do_run.py:50–56` · `bin/suite.sh:656`

**(f) Chromium.** O reconhecimento de “vermelho só do smoke Chromium” **não existe hoje** na rota. O ramo atual reconhece vermelho genérico por `FAILED`, `Ran` positivo e SHA, depois de conferir o job. Nesse ponto, identifique os testes que falharam no log completo do job encerrado e só refaça em `pista` se todas as falhas forem do smoke Chromium. A repetição é um novo pedido do mesmo SHA e seleção, com aceite e provas próprios. A forma do vermelho no log de produção [nao verificado]. `bin/suite.sh:615–649,654–672` · `bin/tests/test_suite_rota_pista.sh:135` · `app/core/tests/test_smoke_chromium.py:124,146`

## CASOS DO SELO

O construtor faz o SSH falso registrar **host, comando e argumentos**, com estado e recibos independentes por host. A infraestrutura atual já registra a trava e usa o certificador real no caso de pouso. `bin/tests/test_suite_rota_pista.sh:31–69,149–161,309–324`

| Caso | Prova esperada e mutante |
|---|---|
| **Pouso → pista** | Com ambas livres, `pouso SELO` pede uma vez a `pista3` com SHA do HEAD e todas as labels, certifica e não chama a trava. **Mutante:** força o pouso inteiro à VM, como `inteira_pouso_na_vm`. `bin/tests/test_suite_rota_pista.sh:309–324,525–526` |
| **Cache → pista** | Com conteúdo nos sete diretórios, exercite resíduos ignorados e não rastreados. O pouso mantém o SHA do HEAD e certifica na pista. Em recorte com fonte alterada junto, a foto leva a fonte e deixa os resíduos de fora. **Mutante:** desliga a exclusão compartilhada e devolve VM, rc 3 ou foto contaminada. `bin/suite.sh:445–456,514–537` · `bin/tests/test_suite_rota_pista.sh:274,468` |
| **Pista3 cheia, pista 2 com vaga → pista 2** | Mesmo com estimativa aceitável na `pista3`, o único `pede` vai a `pista`, sem trava. **Mutante:** escolhe a primeira estimativa aceitável antes de consultar a outra vaga ou fixa o pedido em `pista3`. `bin/suite.sh:462–512,542` · `bin/tests/test_suite_rota_pista.sh:53–64` |
| **Pistas cheias → VM** | Com as duas estimativas acima do limite, sai `ROTA VM`, sem `pede`, e a trava roda uma vez. Na borda, com as duas cheias e estimativas distintas dentro do limite, ganha a menor. **Mutantes:** ignora o limite e pede; escolhe a primeira estimativa válida mesmo quando a segunda é menor. `bin/suite.sh:475–512` · `bin/tests/test_suite_rota_pista.sh:338–340` |
| **Espera/log no host do aceite** | `pista` aceita, inclusive na variante com ID válido e rc 255. A linha traz `host=pista` e toda coleta desse ID permanece em `pista`. **Mutantes:** fixa só `espera` ou só `log` em `pista3`; omite `host=` do aceite. `bin/suite.sh:542–548,560,586,627,630` · `bin/tests/test_suite_rota_pista.sh:60–65,170–177,517–520` |

## SKILL

**Substituir o parágrafo da rota em torno da linha 16**. `.claude/skills/suite-e-pistas/SKILL.md:15–19` · `bin/suite.sh:475–512,542–548,679–691`

> A rota de suite com `--dir` atende recortes `--only` e `--volta` e inteiras `--motivo "pre-opus <OBRA>"` e `--motivo "pouso <OBRA>"`. Escolhe `pista3` com vaga, depois a pista 2 (`pista`) com vaga. Com as duas cheias, escolhe a menor estimativa até a vaga dentro do limite. A VM entra pela trava quando ambas estão fora ou acima do limite. A rota lê os resíduos pela mesma fonte do `--na-vez`. No aceite sai `ROTA PISTA: host=<h> job=<id> sha=<40>`. `espera` e `log` usam esse host. Falha de transporte após o aceite sai `ERRO-INFRA PISTA` rc 71. Vermelho só do smoke Chromium na pista3 refaz na pista 2 depois de encerrado o primeiro job. [nao verificado]

**Substituir a linha PISTA 2.** `.claude/skills/suite-e-pistas/SKILL.md:45` · `bin/pista_certifica.sh:41–72,79–108`

> PISTA 2 (`ssh pista`) e pista3 certificam o pouso inteiro com `bin/pista_certifica.sh <sha> <log> <saida-do-espera>` rc 0. Colha log e recibo do mesmo job, no host do aceite. As três provas são camadas da imagem iguais às da VM, `AMBIENTE sha=` igual ao SHA do pouso e execução inteira com todas as `LABELS` uma vez, `Ran = Found − QUARENTENA-PODADO`, `rc=0` e `oom=0` no recibo.

**Proibido no diff** — `try/except` novo ou qualquer `except`, segunda lista, interruptor por ambiente, mover job em voo e aval por rodada. As proibições adicionais vêm do pedido e do aval transcrito, cujo arquivo original fica [nao verificado]. `bin/suite.sh:352,79–95,542–548`

## 03/12 15:01 · sessao e7cc68ee3778 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: A=13 B=0 C=0 | proximo: volta c18

Comparei o diff acumulado de `595cb42aa` até `1702efa66` com a main local `01987fb8b`. As falhas de relógio são duas regras de AST acionadas pelo novo chamador. Tempo, relógio da máquina e Chromium como causa de algum dos 13 blocos estão [nao verificado]. `app/escala/tests/test_selo_grade_pede_o_instante.py:66`, `app/escala/tests/test_selo_grade_pede_o_instante.py:96`, `.git/refs/heads/main:1`.

| # | FAIL / ERROR | Classe e prova |
|---|---|---|
| 1 | `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | **A.** O traceback chega ao novo import incondicional de `sobras_da_ata`. O módulo real define a função, mas o dublê LU3 só oferece `grade_da_celula`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:802`, `app/colaboradores/services/calendario.py:342`, `app/escala/services/leitor_celula.py:191`, `app/chamados/tests/e3_lu3_apoio.py:87`. |
| 2 | `test_calendario` | **A.** O selo mediu **68 queries com teto 55**. O diff acrescenta uma montagem da grade viva para batidas sem foto. Ela relê vínculos e células após o calendário carregar os turnos e as células da janela. A atribuição individual das 13 queries acima do teto está [nao verificado]. `app/core/tests/test_selo_performance.py:345`, `app/core/tests/test_selo_performance.py:413`, `app/colaboradores/services/calendario.py:249`, `app/colaboradores/services/calendario.py:341`, `app/colaboradores/services/calendario.py:350`, `app/escala/utils.py:1402`, `app/escala/utils.py:1414`, `app/escala/utils.py:1055`, `app/escala/utils.py:1059`. |
| 3 | `test_ruff_zero` | **A.** O Ruff aponta B023 na `lambda` que captura `lavra` do laço no teste adicionado pela obra em `c86a693c1`. `app/core/tests/test_contract_esmeril.py:24`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:486`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:493`. |
| 4 | `test_MORDE_pendente_curado_sai_da_lista` | **A.** O diff substitui a atribuição de `resultados_por_entrada`, quebra a impressão literal de `d.tem_card` e troca a condição da pílula. As três impressões antigas continuam em `PENDENTES`. `app/core/tests/test_contract_juiz_tela.py:34`, `app/ponto/services/espelho.py:440`, `app/templates/ponto/espelho.html:151`, `app/templates/ponto/espelho.html:207`, `app/core/juizes.py:911`, `app/core/juizes.py:959`, `app/core/juizes.py:963`. |
| 5 | `test_quem_recebe_agora_repassa_o_mesmo` | **A.** A chamada nova passa `agora=_agora`. O selo exige o parâmetro `agora` pelo nome, mesmo quando `_agora` contém o instante recebido. `app/colaboradores/services/calendario.py:192`, `app/colaboradores/services/calendario.py:358`, `app/escala/tests/test_selo_grade_pede_o_instante.py:85`. |
| 6 | `test_um_relogio_por_ato_em_quem_chama_o_leitor` | **A.** A mesma chamada nova põe `contexto_calendario` no alcance do selo, que conta o `timezone.now()` do fallback e aplica teto zero a quem recebe `agora`. `app/colaboradores/services/calendario.py:192`, `app/colaboradores/services/calendario.py:358`, `app/escala/tests/test_selo_grade_pede_o_instante.py:113`. |
| 7 | `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | **A.** A nova atribuição em `calendario.py:251` desloca o B1 de 273 para 274. O censo da árvore c17 mostrou ainda três registros fora da linha real, da registrada para a medida: `autoridade_do_periodo` 1100→1081, `montar_dias` 451→442 e `_coletar_dados_espelho` 290→292. O mesmo censo bateu na base e na main. `app/colaboradores/services/calendario.py:251`, `app/colaboradores/services/calendario.py:274`, `app/core/tests/test_medida_turno_do_par.py:282`, `app/core/tests/test_medida_turno_do_par.py:329`, `app/core/tests/test_medida_turno_do_par.py:349`, `app/core/tests/test_medida_turno_do_par.py:567`. |
| 8 | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=False` | **A.** Reproduzi o `ImportError` do item 1 nesse subteste. O plural captura a exceção e devolve `None`, que a tarefa publica como `nao_sei`, sem rota. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:768`, `app/colaboradores/services/calendario.py:157`, `app/colaboradores/services/calendario.py:162`, `app/colaboradores/services/calendario.py:342`, `app/chamados/services/tarefa_do_dia.py:744`, `app/chamados/services/tarefa_do_dia.py:778`. |
| 9 | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=True` | **A.** Reproduzi o mesmo `ImportError` com o turno aberto. A execução cai no mesmo retorno `None` antes de consultar a autoridade de abertos. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:768`, `app/colaboradores/services/calendario.py:162`, `app/colaboradores/services/calendario.py:342`, `app/colaboradores/services/calendario.py:599`. |
| 10 | `test_falha_capturada_da_folha_nao_vira_negativa_certa` | **A.** Reproduzi o import falhando antes da autoridade dublada que lançaria a falha da folha. Sai o aviso `oferta de Resolver dia falhou`, enquanto a asserção procura `dia em aberto falhou`. `app/chamados/tests/e3_lu3_apoio.py:69`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:790`, `app/colaboradores/services/calendario.py:164`, `app/colaboradores/services/calendario.py:342`, `app/colaboradores/services/calendario.py:626`. |
| 11 | `test_MORDE_bolha_nova_sem_contrato_e_vermelha` | **A.** A obra registra dois juízes cujos módulos ainda têm docstrings sem o contrato exigido. O censo devolveu exatamente `escala/orfa_classe.py` e `ponto/juiz_dia_aberto.py`. `app/core/juizes.py:221`, `app/core/juizes.py:1339`, `app/escala/orfa_classe.py:1`, `app/ponto/juiz_dia_aberto.py:1`, `app/core/tests/test_selo_mapa_contrato.py:41`. |
| 12 | `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | **A.** Os dois registros novos mudam o diagrama gerado de 15→16 juízes em `turno/marcos` e 2→3 em `escala`. O `MAPA.md` também enumera as perguntas do registro. `app/core/juizes.py:221`, `app/core/juizes.py:1339`, `app/core/management/commands/gerar_diagrama.py:344`, `app/core/management/commands/gerar_diagrama.py:781`, `app/docs/ARQUITETURA.mmd:330`, `app/docs/ARQUITETURA.mmd:371`, `app/core/tests/test_selo_diagrama_do_codigo.py:46`. |
| 13 | `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | **A.** A asserção que falha é a checagem **depois** de restaurar o `.mmd`. Ela reencontra a mesma divergência do item 12 nos arquivos originais. `app/core/tests/test_selo_diagrama_do_codigo.py:94`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/core/management/commands/gerar_diagrama.py:921`, `app/core/juizes.py:221`, `app/core/juizes.py:1339`. |

**O que a main já traz.** `bff3c928a`, reposto por `57796e460`, atualiza a contagem de portas no `MAPA.md`. O diagrama da main ainda tem 15 e 2 juízes nas famílias que a obra altera. Na catraca, `4e760c4c6` registra a linha 65 de `flip_automatico`, enquanto a main ainda registra 273 para o calendário, antes do deslocamento da obra. O teste do Ruff aponta para um arquivo novo da obra. Os três `PENDENTES` continuam na main junto com as impressões originais que a obra substitui. Essas correções da c18 continuam necessárias após recompor. `57796e460:app/docs/MAPA.md:236`, `main:app/docs/ARQUITETURA.mmd:330`, `main:app/docs/ARQUITETURA.mmd:371`, `main:app/core/tests/test_medida_turno_do_par.py:282`, `main:app/core/tests/test_medida_turno_do_par.py:297`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:493`, `main:app/core/juizes.py:909`, `main:app/core/juizes.py:957`, `main:app/core/juizes.py:961`.

**Volta c18.** Ajustar os dublês LU3 ao contrato de sobras e abertos, resolver o instante na borda e repassá-lo ao leitor, reaproveitar a carga da janela para voltar ao teto de 55 queries, vincular `lavra` na `lambda`, reancorar os `PENDENTES` que seguem vivos e dar baixa nos efetivamente curados, inscrever os dois juízes, atualizar a catraca pelo censo e regenerar os dois documentos sobre a árvore recomposta. Depois, rodar a inteira. O resultado da nova rodada está [nao verificado]. `app/chamados/tests/e3_lu3_apoio.py:69`, `app/chamados/tests/e3_lu3_apoio.py:82`, `app/colaboradores/services/calendario.py:342`, `app/colaboradores/services/calendario.py:358`, `app/colaboradores/services/calendario.py:600`, `app/core/tests/test_selo_performance.py:257`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:493`, `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/tests/test_selo_mapa_contrato.py:41`, `app/core/tests/test_medida_turno_do_par.py:567`, `app/core/management/commands/gerar_diagrama.py:911`.

## 03/12 14:55 · sessao f2ac6e1c7097 · ESCALA-NAO-DESCREVE · censo · origem=Code

# CENSO FECHADO — ESCALA-NAO-DESCREVE / FOLGA-ALCANCA-O-DIA / folga_c1

Escopo dos casos 1–7 conforme o pedido anexado e o aval registrado na cópia. O registro do aval está em `app/docs/CORTES.md:658`. HEAD de `main` e hash da cópia [nao verificado].

ESCRITORES:

- **`FolgaDia`, lançamento e retirada.** `lancar_folga` consulta a origem, verifica precedência e cria a foto com `get_or_create` antes de chamar a re-lavra, no mesmo `atomic`. `alterar_folga` usa `_foto_do_dia` para criar, trocar o tipo ou excluir e chama a mesma re-lavra. O lote usa `_foto_do_dia` diretamente e agrupa a re-lavra por vínculo. `app/escala/folgas.py:332` · `app/escala/folgas.py:352` · `app/escala/folgas.py:369` · `app/escala/folgas.py:375` · `app/escala/folgas.py:379` · `app/escala/folgas.py:384` · `app/escala/folgas.py:396` · `app/escala/folgas.py:424` · `app/escala/folgas.py:437`
- **Outras entradas da foto.** Declaração no chat e aceite no fio chegam a `lancar_folga` por `declarar_dia`. A materialização mensal apaga e recria as fotos de calendário, poupando as manuais. O comando de lavra chama a materialização e o editor de calendário usa o mesmo escritor com recorte futuro. Excluir apenas a linha de calendário deixa a data elegível para recriação no caso 7. `app/core/intake.py:78` · `app/chamados/services/validacao.py:602` · `app/ponto/services/declarar_dia.py:191` · `app/escala/folgas.py:180` · `app/escala/folgas.py:193` · `app/escala/folgas.py:620` · `app/escala/folgas.py:656` · `app/escala/management/commands/lavrar_foto_folgas.py:170`
- **`CelulaDia`, marcos e origem.** A TORNEIRA chama `regenerar_celulas_vinculo` até hoje e `regenerar_futuras_do_cadastro` para futuras já geradas. `montar_dna` põe marcos no DNA de trabalho. A porta cria com `origem='gerada'` ou reescreve a gerada, preservando a origem e gravando DNA anterior, carimbo, contador e trilha. A geração de rotina e a edição humana também escrevem pela porta da célula. `app/escala/folgas.py:283` · `app/escala/folgas.py:293` · `app/escala/folgas.py:298` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:289` · `app/ponto/portas/celula.py:305` · `app/ponto/portas/celula.py:369` · `app/ponto/portas/celula.py:655` · `app/ponto/portas/celula.py:950`
- **Rejulgamento e recálculo.** A porta chama `julgar_celula` para os dias tocados até hoje, preservando os vereditos humanos, e depois chama `recalcular_por_evento` uma vez por competência tocada. O evento resolve a janela do fato e agenda `recalcular_fechamento_mes` no commit. O mensal grava `FechamentoMensal` e chama a lavra de `DiaPago` quando a guarda permite. A TORNEIRA também encaminha o rejulgamento do mês que saiu do defeito de folga indefinida. `app/ponto/portas/celula.py:332` · `app/ponto/portas/celula.py:467` · `app/ponto/portas/celula.py:490` · `app/ponto/services/fechamento.py:1953` · `app/ponto/services/fechamento.py:1985` · `app/ponto/services/fechamento.py:723` · `app/ponto/services/fechamento.py:1245` · `app/ponto/services/fechamento.py:1300`
- **Pauta DP e TXT.** `pautas.services.escrever` cria a Pauta. O comando `pauta_pago_x_devido_exportada` lê o pago, compara com o retorno do recálculo em leitura e grava cabeça e filhas na âncora da competência, com deduplicação e conferência do hash do mensal. Na guardada, o recálculo genérico em leitura devolve o próprio gravado, portanto essa chamada hoje compara o pago com ele mesmo no caso 5b. O passivo validado tem outro chamador da Pauta, alimentado pelo antes e depois da retificação que chama o mensal em escrita. Para o TXT, `ExportacaoDominio.registrar` cria um registro com conteúdo e hash próprios. A view de exportação também pode carimbar fechamentos abertos como aprovados. `app/pautas/services.py:153` · `app/pautas/services.py:180` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:196` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/ponto/services/fechamento.py:659` · `app/chamados/services/passivo_validado.py:238` · `app/chamados/services/passivo_validado.py:501` · `app/ponto/portas/regen_exportada.py:184` · `app/folha/models.py:174` · `app/folha/views.py:254`

LEITORES:

- **Vínculo e precedência.** `EC.eh_dia_trabalho` devolve `CelulaDia.trabalha` quando há célula. Sem célula, usa o cálculo que consulta `FolgaDia` do vínculo, inclusive a presença de foto no mês. `EC.marcos_do_dia` lê `dna.marcos` e cai no template quando eles faltam. O previsto checa primeiro se o dia é de trabalho. A precedência carrega as folgas lançadas da pessoa e seleciona pelo juiz existente, que limita a foto de calendário ao vínculo do dia. A declaração de folga também usa essa resposta. `app/escala/models.py:1098` · `app/escala/models.py:1128` · `app/escala/models.py:1291` · `app/escala/models.py:1320` · `app/escala/alimentacao.py:81` · `app/escala/utils.py:2320` · `app/ponto/precedencia.py:194` · `app/ponto/precedencia.py:212` · `app/ponto/precedencia.py:222` · `app/ponto/precedencia.py:355` · `app/ponto/services/declarar_dia.py:73`
- **Motor, telas e PDF.** O motor lê os marcos e a condição de folga via EC. O Plano exibe a foto gravada e consulta a EC para projetar as lacunas. O espelho e o calendário consomem célula e ata por `grade_da_celula`, que usa `trabalha` quando a ata não traz o tipo do dia. O PDF de espelho também usa `grade_espelho_janela`, cujo construtor lê a EC e aplica o juiz de folga lançada. `app/ponto/motor_calculo_v2.py:2490` · `app/ponto/motor_calculo_v2.py:2648` · `app/escala/views_plano_folgas.py:65` · `app/escala/views_plano_folgas.py:81` · `app/escala/services/leitor_celula.py:397` · `app/ponto/services/espelho.py:539` · `app/ponto/services/espelho.py:699` · `app/colaboradores/services/calendario.py:363` · `app/relatorios/pdf_espelho.py:543` · `app/escala/utils.py:1170` · `app/escala/utils.py:1651` · `app/escala/utils.py:2391`
- **TXT, K6 e fechamento.** O PDF de validação e a geração do TXT usam `montar_linhas_export`. A montagem consome rubricas do fechamento recebido ou do gravado, incluindo folga trabalhada. A geração pede o mensal em leitura. `competencia_entregue` (K6) lê TXT vigente da empresa e competência. O fechamento usa o K6 em `marcos_da_competencia` e exige também a linha de guarda para proteger o gravado. A guarda em vigor é 09/2026 e alcança o retrato de `DiaPago`. `app/folha/validacao_pdf.py:66` · `app/folha/views.py:215` · `app/folha/views.py:276` · `app/folha/export.py:460` · `app/folha/export.py:693` · `app/folha/export.py:823` · `app/ponto/services/fechamento.py:37` · `app/ponto/services/fechamento.py:1667` · `app/ponto/services/fechamento.py:1696` · `app/ponto/services/dia_pago.py:485`
- **Ramo 1/3, Plano individual.** `elif anterior` devolve `competencia_anterior` na troca ou retirada. O desvio anterior manda lançamento novo ou repetição do mesmo tipo para `lancar_folga`. A URL do toggle recebe o POST individual do navegador, que também bloqueia o menu de dia anterior preenchido e esconde **Limpar**. O servidor consulta a origem da foto antes do corte de data. `app/escala/views_plano_folgas.py:117` · `app/escala/views_plano_folgas.py:132` · `app/escala/views_plano_folgas.py:135` · `app/escala/views_plano_folgas.py:143` · `app/escala/urls.py:9` · `app/templates/escala/plano_folgas.html:147` · `app/templates/escala/plano_folgas.html:175` · `app/templates/escala/plano_folgas.html:180`
- **Ramo 2/3, Plano em lote.** `aplicar_folgas_em_lote` devolve `competencia` em `data < ini_corrente`, antes de examinar a origem. A view `plano_folgas_aplicar` chama por vínculo, após o POST de **Aplicar**. O navegador lê a recusa no retorno, e o teste vizinho sela a barreira antiga. A mesma regra de 13/09 aparece no reparentamento manual, que passa `so_rejulgar` para o passado. Seus chamadores são o signal de vínculo e o comando de reparentamento. `app/escala/folgas.py:412` · `app/escala/folgas.py:427` · `app/escala/folgas.py:544` · `app/escala/views_plano_folgas.py:202` · `app/templates/escala/plano_folgas.html:203` · `app/templates/escala/plano_folgas.html:217` · `app/escala/tests/test_bug136_plano_em_lote_relavra.py:75` · `app/escala/signals.py:204` · `app/escala/management/commands/reparentar_folgas.py:34`
- **Ramo 3/3, C10.** `acao('C10', ...)` devolve “Competencia anterior: so listado” sem URL quando `aplicavel=False` e o dono lavrado é `CADASTRO`. A marca vem do piso no censo de fase. `lista()` chama o ramo e alimenta HTML, PDF, vigia do fio e os comandos de fechar avisos de régua e chamados de vínculo. O aceite de fase no fio chega à correção retroativa com `aplicar_desde` como padrão. `app/escala/services/cadastro_realidade.py:479` · `app/escala/services/cadastro_realidade.py:790` · `app/escala/services/cadastro_realidade.py:829` · `app/escala/services/cadastro_realidade.py:1092` · `app/ponto/management/commands/censo_fase_12x36.py:235` · `app/escala/views.py:528` · `app/chamados/services/vigia_fio.py:196` · `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28` · `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36` · `app/chamados/services/fio.py:666` · `app/escala/services/propositor.py:755` · `app/escala/services/propositor.py:765`
- **Guardas cruzadas.** No individual, `respeitar_k9=True` pode recusar antes da foto. Na re-lavra comum, K9 pode barrar a célula depois da foto. K9 inclui o holerite publicado do próprio colab e também é consultado na edição e reversão da célula. O Plano consulta `ativa=True` no grid e nos dois POSTs. A porta da célula verifica a vigência na data do fato. `app/escala/views_plano_folgas.py:60` · `app/escala/views_plano_folgas.py:114` · `app/escala/views_plano_folgas.py:140` · `app/escala/views_plano_folgas.py:193` · `app/escala/folgas.py:336` · `app/ponto/portas/celula.py:221` · `app/ponto/portas/celula.py:229` · `app/ponto/portas/celula.py:284` · `app/ponto/portas/celula.py:619` · `app/ponto/portas/celula.py:845` · `app/folha/export.py:723`

DECISOES:

- DECIDIDO PELA LEI FOLGA-ALCANCA-O-DIA-0312-0950 / CORTES / L-124: lançar e retirar pela porta existente em qualquer competência, com DIFF do dia antes de gravar. O corte “lavrada intocada” de 13/09 foi superado e os três ramos enumerados saem. `app/docs/CORTES.md:658` · `app/docs/LEIS.md:145`
- DECIDIDO PELA LEI L-020 / célula soberana / L-007 / escritor único: corrigir o passado errado por cadastro pela porta da célula, com trilha da reescrita e rejulgamento antes do dinheiro. O previsto segue os marcos corrigidos pela L-024. O realizado segue a apuração das mesmas batidas. `app/docs/LEIS.md:65` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:75` · `app/ponto/portas/celula.py:467` · `app/escala/services/leitor_celula.py:422`
- DECIDIDO PELA LEI FOLGA-ALCANCA-O-DIA-0312-0950 / K6: a entrega decide a consequência financeira. Só holerite publicado dá **sem entrega** no caso 2. A competência é a da janela do fato. `app/docs/CORTES.md:423` · `app/docs/CORTES.md:658` · `app/folha/export.py:693` · `app/folha/export.py:723` · `app/ponto/janelas.py:60`
- DECIDIDO PELA LEI FOLGA-ALCANCA-O-DIA-0312-0950 / V-FASE-ACAO-DO-PASSADO: a linha C10 de dono `CADASTRO` oferece ação para o vínculo do dia. A retirada pontual usa `alterar_folga` em qualquer competência e o aceite de fase usa a porta existente da proposta. `app/docs/CORTES.md:658` · `app/docs/PROMPTS.md:1669`
- DECIDIDO PELA LEI L-113 / emenda de 25/11 / escopo de `q.md`: no caso 5a, recalcular o devido, dar ciência ao DP com pago e devido e, se o export mudar, gerar TXT substituto com trilha, preservando conteúdo e hash do anterior. O pedido desta volta manda preservar o gravado financeiro da exportada. Ato de frota exige DIFF de impacto publicado antes. `app/docs/LEIS.md:155` · `app/docs/LEIS.md:156` · `q.md:2` · `q.md:4`
- DECIDIDO PELA LEI L-092 / L-113 / emenda de 25/11: no caso 5b, re-lavrar o dia após o DIFF e levar a diferença à Pauta DP com pago e devido, preservando `FechamentoMensal`, `DiaPago` e o TXT vigente da guardada. `app/docs/LEIS.md:125` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:658` · `app/ponto/services/fechamento.py:1696`
- DECIDIDO PELA LEI FOLGA-ALCANCA-O-DIA-0312-0950 / END-L2-1800 / GRADE-FOLGA-JUIZ: nos casos 6 e 7, desmentir a folga do dia, preservar calendário e demais datas e manter o desmentido após nova materialização. O caso-prova registrado é `col991`, 01/11, escala 1425, calendário 151 e `FolgaDia` 2405. Batidas, célula, entrega e valores em produção [nao verificado]. `app/docs/CORTES.md:509` · `app/docs/CORTES.md:602` · `app/docs/CORTES.md:658` · `app/docs/BACKLOG.md:2743`

perguntas de lei: 0

> perguntas de lei: 0 (caso 8 fora do escopo da volta; aberto no topo do RELATO)

A contagem fica na linha própria e a nota fica em citação porque o leitor interpreta texto após o `0` como pergunta. Formato conferido em memória com o leitor do disjuntor. A execução de `--censo` escreve trilha e pode escrever no RELATO. `bin/disjuntor.py:2397` · `bin/disjuntor.py:2457` · `bin/disjuntor.py:2494` · `bin/disjuntor.py:3595`

## 03/12 14:54 · sessao c571a985b5a9 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: pronto | sombra.sh --rodar aceita arquivo Python em logs/sombra/ | exportadas tocadas medidas em `obra.wrapper`, por empresa e competência [bin/sombra.sh:483] [nao verificado]

O `--rodar` resolve o basename em `logs/sombra/` e executa o conteúdo com `tenant_command shell --schema=juliani`. A extensão `.py` é uma convenção. O argumento seguinte é o rótulo do log. O roteiro exige marcadores das sondas porque o `echo` final do wrapper pode devolver zero após falha do processo Python. [bin/sombra.sh:483] [bin/sombra.sh:493]

Uma chamada a `--com-a-sombra` segura a trava do ANTES até o fim do comparador. Os dois `--rodar` herdam essa trava. O roteiro confere o SHA-256 do `.sombra_stamp`, o dia em São Paulo, o status do portão e a cobertura das janelas. O cartório grava em `sombra_db/sombra`, com `config.settings.sombra`. As duas portas fazem a leitura padrão da lavra via `saas_core` e importam o snapshot na sombra. Se “nada em `saas_hasner`” incluir zero leitura, essas portas não atendem a essa condição. [bin/sombra_trava.sh:21] [bin/sombra.sh:136] [bin/sombra.sh:151] [bin/sombra.sh:182] [bin/sombra.sh:452] [app/config/settings/sombra.py:47] [app/core/sombra_cobertura.py:32]

O DRY conta os dias-colab com abono positivo na grade. Para cada exportada, o comando informa `exportadas_puladas=1` e sai antes de projetar os dias, de modo que a previsão de toque pelo comando é zero. No apply, `dias_relavrados` vem de `carimbadas`. A conferência de `exportadas_tocadas` compara o estado persistido de células, eventos de célula, fechamentos mensais, `DiaPago`, períodos fechados e registros de exportação, incluindo o TXT guardado. Ela usa todas as competências com exportação vigente e lista cada par empresa/competência que mudar. Qualquer toque nas tabelas conferidas interrompe o roteiro. O recorte do cartório pula exportadas também no apply, portanto este roteiro não aciona o caminho da L-113. [app/ponto/management/commands/processar_cartorio.py:51] [app/ponto/management/commands/processar_cartorio.py:99] [app/ponto/services/cartorio.py:1215] [app/ponto/services/cartorio.py:1942] [app/ponto/portas/celula.py:1218] [app/folha/export.py:661] [app/folha/models.py:75] [app/docs/LEIS.md:155]

O `compara.py` da HERANÇA serve para os campos mensais comuns aos dois lados. Para esta entrega ele precisa do dump enriquecido e do comparador abaixo. A 8069 é composta de atraso e saída antecipada. O dump usa a composição da folha e o catálogo ativo por empresa, e compara os valores projetados em horas ou dias, antes dos filtros de entrada e do arredondamento do TXT. Os totais saem por empresa e para a frota, com os deltas individuais por ID de colab. [logs/RAMO2-HERANCA-VAO/diff_frota3/compara.py:11] [logs/sombra/diff_ramo2_frota.py:9] [app/folha/export.py:34] [app/folha/export.py:400] [app/folha/export.py:819] [app/folha/export.py:1102]

Na sessão que vai lançar, coloque `lanca.sh` e `compara.py` em `/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/diff_frota22/` e os outros dois `.py` em `/home/ronald/saas-hasner/logs/sombra/`. O launcher prepara `app/logs` e `app/media`, que a montagem da OBRA requer. O resultado sai em `logs/sombra/abono_diff22/comparacao.txt`. Validei a sintaxe dos blocos e o comparador com entradas sintéticas em memória. Execução na sombra, contagens reais e impacto real [nao verificado]. [bin/sombra.sh:180] [bin/sombra.sh:483] [logs/ABONO-X-SAIDA-ANTECIPADA/PROXIMO.md:5]

```bash
#!/usr/bin/env bash
# lanca.sh
set -euo pipefail
export TZ=America/Sao_Paulo
cd /home/ronald/saas-hasner

antes=/home/ronald/wt-codex-heranca-antes-123245
obra=/home/ronald/wt-codex-abono-pouso-144436 [nao verificado]
comparador="$PWD/logs/ABONO-X-SAIDA-ANTECIPADA/diff_frota22/compara.py"

test "$(git -C "$antes" rev-parse HEAD)" = a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4
test "$(git -C "$obra" rev-parse HEAD)" = a558b47409f02b04fca7c3d0719c6e77584ac018
test -f "$comparador"
test -f logs/sombra/abono_diff22_dump.py
test -f logs/sombra/abono_diff22_obra.py
# bin/sombra.sh:180-191
mkdir -p "$antes/app/logs" "$antes/app/media" "$obra/app/logs" "$obra/app/media"

unset SOMBRA_TRAVA_HERDADA SOMBRA_TRAVA_RAIZ
SOMBRA_ARVORE="$antes/app" SOMBRA_TRAVA_TIMEOUT=7200 \
  bash bin/sombra.sh --com-a-sombra ABONO-DIFF-FROTA22 -- \
  bash -euo pipefail -s -- "$antes/app" "$obra/app" "$comparador" <<'SOMBRA'
# bin/sombra.sh:452-461 e bin/sombra_trava.sh:21-39
D="$PWD/logs/sombra/abono_diff22"
mkdir -p "$D"
dia=$(date +%F)
carimbo=$(sha256sum .sombra_stamp)
printf '%s\n' "$carimbo" > "$D/carimbo.sha256"
cp .sombra_stamp "$D/carimbo.inicio"
: > "$D/comparacao.txt"

confere_carimbo() {
  test "$dia" = "$(date +%F)" &&
    sha256sum --status -c "$D/carimbo.sha256"
}
ao_sair() {
  rc=$?
  if ! confere_carimbo; then
    printf '%s\n' 'PAREI carimbo ou dia mudou' >&2
    rc=1
  fi
  exit "$rc"
}
trap ao_sair EXIT

# bin/sombra.sh:410-434
grep -Fxq "SOMBRA_DIA=$(date +%Y%m%d)" "$D/carimbo.inicio"
grep -Fxq 'SOMBRA_STATUS=OK' "$D/carimbo.inicio"

SOMBRA_ARVORE="$1" bash bin/sombra.sh --rodar abono_diff22_dump.py abono_diff22_antes \
  > "$D/antes.wrapper" 2>&1 </dev/null
grep -Fxq 'ABONO_DUMP_OK' "$D/antes.wrapper"
python3 "$3" --validar "$D/antes.wrapper"
confere_carimbo

rc=0
SOMBRA_ARVORE="$2" bash bin/sombra.sh --rodar abono_diff22_obra.py abono_diff22_obra \
  > "$D/obra.wrapper" 2>&1 </dev/null || rc=$?
awk '/^ABONO_(DRY|APPLY) |^exportadas_tocadas=|^ABONO_FALHA /' "$D/obra.wrapper"
test "$rc" -eq 0
grep -Fxq 'ABONO_OBRA_OK' "$D/obra.wrapper"
# bin/sombra.sh:164-167,483-493 e logs/RAMO2-HERANCA-VAO/diff_frota3/lanca.sh:15
grep '^lavra_de_prod=OK ' "$D/antes.wrapper" |
  cmp - <(grep '^lavra_de_prod=OK ' "$D/obra.wrapper")
confere_carimbo
python3 "$3" "$D/antes.wrapper" "$D/obra.wrapper" > "$D/comparacao.txt"
printf 'DIFF %s\n' "$D/comparacao.txt"
SOMBRA
```

```python
# abono_diff22_dump.py
import io
import json
import logging
import os
import re
import sys
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date
from decimal import Decimal
from pathlib import Path

from django.db import connection, transaction

from colaboradores.models import Empresa
from core.sombra_cobertura import cobre, ler_carimbo
from folha.export import (
    _rubricas_map, datas_falta, eventos_do_fechamento_da_competencia,
    janela_competencia,
)
from inteligencia.models import MetricaSnapshot
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD, _md5_da_lavra
from ponto.services.fechamento import recalcular_fechamento_mes

ANO = 2026
MESES = (10, 11, 12)
D = Path("/sombra/abono_diff22")


def falha_limpa(tipo, erro, traceback):
    print(f"ABONO_FALHA {tipo.__name__}", file=sys.stderr, flush=True)


def guarda():
    # bin/sombra.sh:80,183-191,490 e app/config/settings/sombra.py:29,47-51
    logging.disable(logging.CRITICAL)
    sys.excepthook = falha_limpa
    if (os.environ.get("DJANGO_SETTINGS_MODULE") != "config.settings.sombra"
            or connection.settings_dict["HOST"] != "sombra_db"
            or connection.settings_dict["NAME"] != "sombra"):
        raise RuntimeError("settings da sombra")
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise RuntimeError("banco ou tenant da sombra")

    empresas = Empresa.objects.only("dia_inicio_competencia")
    janelas = [janela_competencia(empresa, mes, ANO)
               for empresa in empresas for mes in MESES]
    carimbo = ler_carimbo((D / "carimbo.inicio").read_text())
    if carimbo.get("SOMBRA_STATUS") != "OK" or not cobre(
        carimbo, min(ini for ini, _ in janelas), max(fim for _, fim in janelas)
    )[0]:
        raise RuntimeError("dia, status ou cobertura do carimbo")

    # bin/sombra.sh:151-167
    lavra = json.loads(Path("/sombra/lavra_prod.json").read_text())
    md5 = _md5_da_lavra(lavra["detalhe"])
    ref = lavra["data_ref"]
    marca = MetricaSnapshot.objects.get(
        chave=CHAVE_LAVRA_DE_PROD, escopo="frota", escopo_id=None, data_ref=date.today(),
    )
    if marca.detalhe != {"md5": md5, "data_ref_em_prod": ref}:
        raise RuntimeError("importacao da lavra")
    return f"lavra_de_prod=OK md5={md5} data_ref_prod={ref}"


def somente_leitura():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")


def rubricas(fech, empresa, mapa):
    # app/folha/export.py:388-416,453-475,835-848,1102-1109
    eventos = eventos_do_fechamento_da_competencia(fech)
    if "falta_diurna" in mapa:
        faltas = datas_falta(fech.colaborador, empresa, fech.mes, fech.ano)
        eventos.append(("falta_diurna", len(faltas)))
    totais = defaultdict(Decimal)
    for evento, valor in eventos:
        rubrica = mapa.get(evento)
        if rubrica and valor:
            codigo = rubrica.codigo_fopag.zfill(4)
            if not re.fullmatch(r"[0-9]+", codigo) or rubrica.tipo not in {"dias", "horas"}:
                raise ValueError("rubrica com codigo ou unidade invalida")
            totais[f"{codigo}/{rubrica.tipo}"] += Decimal(str(valor))
    return {codigo: str(valor) for codigo, valor in totais.items()}


def dump():
    guarda()
    campos = sorted(set(CAMPOS) - {"mes", "ano"})
    for mes in MESES:
        with transaction.atomic():
            somente_leitura()
            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                # app/ponto/services/fechamento.py:528-547,1231-1237
                fechamentos = recalcular_fechamento_mes(
                    mes, ANO, somente_leitura=True, retornar_objeto=True, propagar_falha=True,
                )
                dados = {}
                mapas = {}
                for cid, fech in fechamentos.items():
                    empresa = fech.colaborador.empresa
                    if empresa.pk not in mapas:
                        mapas[empresa.pk] = _rubricas_map(empresa)
                    dados[str(cid)] = {
                        "empresa": empresa.pk,
                        "fm": {campo: getattr(fech, campo) for campo in campos},
                        "rubricas": rubricas(fech, empresa, mapas[empresa.pk]),
                    }
        print("JSONDUMP " + json.dumps({
            "banco": "sombra", "schema": "juliani", "ano": ANO, "mes": mes,
            "campos": campos, "colabs": len(dados), "dados": dados,
        }, sort_keys=True, default=str, allow_nan=False), flush=True)
    print("ABONO_DUMP_OK", flush=True)


if not globals().get("CARREGAR_FUNCOES"):
    dump()
```

```python
# abono_diff22_obra.py
import hashlib
import io
import json
import re
import runpy
from contextlib import ExitStack, redirect_stderr, redirect_stdout

from django.core.management import call_command
from django.db import transaction

from colaboradores.models import Colaborador, Empresa
from escala.models import CelulaDia, EventoCelula
from folha.export import competencia_entregue, janela_competencia
from folha.models import ExportacaoDominio
from ponto.models import DiaPago, FechamentoMensal, PeriodoFechado

base = runpy.run_path("/sombra/abono_diff22_dump.py", init_globals={"CARREGAR_FUNCOES": True})
ANO, MESES, D = (base[chave] for chave in ("ANO", "MESES", "D"))
EMPRESAS = (2, 3, 4)


def digest(qs):
    h = hashlib.sha256()
    for linha in qs.order_by("pk").values_list().iterator(chunk_size=1000):
        h.update(json.dumps(linha, sort_keys=True, default=str).encode() + b"\n")
    return h.hexdigest()


def foto_exportadas():
    # app/folha/export.py:47-51,661-699
    triplas = ExportacaoDominio.objects.order_by().values_list("empresa_id", "mes", "ano").distinct()
    empresas = Empresa.objects.in_bulk()
    fotos = {}
    for empresa, mes, ano in triplas:
        if not competencia_entregue(empresa, mes, ano):
            continue
        ini, fim = janela_competencia(empresas[empresa], mes, ano)
        colabs = Colaborador.objects.filter(empresa_id=empresa).values("pk")
        mensal = {"colaborador__empresa_id": empresa, "mes": mes, "ano": ano}
        comp = {"empresa_id": empresa, "mes": mes, "ano": ano}
        fotos[empresa, mes, ano] = (
            digest(CelulaDia.objects.filter(colaborador__empresa_id=empresa, data__range=(ini, fim))),
            digest(EventoCelula.objects.filter(colaborador_id__in=colabs, data__range=(ini, fim))),
            digest(FechamentoMensal.objects.filter(**mensal)),
            digest(DiaPago.objects.filter(**mensal)),
            digest(PeriodoFechado.objects.filter(**comp)),
            digest(ExportacaoDominio.objects.filter(**comp)),
        )
    return fotos


def confere_exportadas(antes, fase):
    depois = foto_exportadas()
    tocadas = sorted(chave for chave in antes.keys() | depois.keys()
                     if antes.get(chave) != depois.get(chave))
    print(f"exportadas_tocadas={len(tocadas)} fase={fase}", flush=True)
    for empresa, mes, ano in tocadas:
        print(f"exportadas_tocadas=empresa:{empresa} competencia:{mes:02d}/{ano} fase={fase}", flush=True)
    if tocadas:
        raise RuntimeError("exportadas tocadas")


def rodar_cartorio(empresa, mes, aplicar, exportada):
    # app/ponto/management/commands/processar_cartorio.py:27-59,91-103
    texto = io.StringIO()
    args = ["--empresa", str(empresa), "--abono-parcial", str(mes), str(ANO)]
    if aplicar:
        args.append("--apply")
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        call_command("processar_cartorio", *args, stdout=texto, stderr=texto, no_color=True)

    linhas = texto.getvalue().splitlines()
    prefixo = "" if aplicar else "[DRY] "
    escopo = f"empresa={empresa} competencia={mes:02d}/{ANO}"
    if linhas.count(f"{prefixo}{escopo} exportadas_puladas={int(exportada)}") != 1:
        raise RuntimeError("cabecalho do cartorio")
    if exportada:
        candidatos = carimbadas = 0
    else:
        finais = [linha for linha in linhas if linha.startswith(prefixo + "fim: ")]
        if len(finais) != 1:
            raise RuntimeError("fim do cartorio")
        carimbadas = int(re.search(r"\bcarimbadas=(\d+)\b", finais[0])[1])
        dia_projetado = re.compile(r"\[DRY\] col(\d+) (\d{4}-\d{2}-\d{2}) minutos_abonados=\S+")
        candidatos = len({m.groups() for linha in linhas if (m := dia_projetado.fullmatch(linha))})
    if aplicar:
        print(f"ABONO_APPLY {escopo} dias_relavrados={carimbadas} exportadas_puladas={int(exportada)}", flush=True)
    else:
        print(f"ABONO_DRY {escopo} dias_candidatos={candidatos} exportadas_previstas_tocar=0 "
              f"exportadas_puladas={int(exportada)}", flush=True)


def roda_lote(aplicar, foto):
    for empresa in EMPRESAS:
        for mes in MESES:
            rodar_cartorio(empresa, mes, aplicar, (empresa, mes, ANO) in foto)


def confere_lavra():
    lavra = base["guarda"]()
    with (D / "antes.wrapper").open() as entrada:
        marcadores = [l.rstrip("\n") for l in entrada if l.startswith("lavra_de_prod=OK ")]
    if marcadores != [lavra]:
        raise RuntimeError("lavra diferente de ANTES")


confere_lavra()
foto = foto_exportadas()
with transaction.atomic():
    base["somente_leitura"]()
    roda_lote(False, foto)

confere_exportadas(foto, "DRY")
confere_lavra()
with ExitStack() as ao_sair:
    ao_sair.callback(confere_exportadas, foto, "APPLY")
    roda_lote(True, foto)

base["dump"]()
print("ABONO_OBRA_OK", flush=True)
```

```python
# compara.py
import json
import re
import sys
from collections import defaultdict
from decimal import Decimal

MESES = {10, 11, 12}
ZERO = Decimal(0)


def le(path):
    meses = {}
    with open(path, encoding="utf-8") as entrada:
        for linha in entrada:
            if not linha.startswith("JSONDUMP "):
                continue
            dump = json.loads(linha[9:], parse_float=Decimal)
            mes = dump["mes"]
            if mes in meses or (dump["banco"], dump["schema"], dump["ano"]) != ("sombra", "juliani", 2026):
                raise SystemExit("INCOMPLETO banco, schema ou competencia")
            dados = dump["dados"]
            if dump["colabs"] != len(dados):
                raise SystemExit("INCOMPLETO colabs")
            for cid, item in dados.items():
                if not re.fullmatch(r"[0-9]+", cid) or type(item["empresa"]) is not int:
                    raise SystemExit("INCOMPLETO chaves")
                if set(item["fm"]) != set(dump["campos"]):
                    raise SystemExit("INCOMPLETO campos")
            meses[mes] = dump
    if set(meses) != MESES:
        raise SystemExit("INCOMPLETO meses")
    return meses


def numero(valor):
    return ZERO if valor is None else Decimal(str(valor))


def compara(antes, obra, secao, mes):
    a = antes["dados"]
    b = obra["dados"]
    totais = defaultdict(list)
    for cid in sorted(a.keys() | b.keys(), key=int):
        item_a, item_b = a.get(cid), b.get(cid)
        x = item_a[secao] if item_a else {}
        y = item_b[secao] if item_b else {}
        empresa = (item_b or item_a)["empresa"]
        if item_a and item_b and item_a["empresa"] != item_b["empresa"]:
            raise SystemExit(f"INCOMPLETO mudou empresa colab={cid} mes={mes}")
        for chave in sorted(x.keys() | y.keys()):
            va, vb = x.get(chave), y.get(chave)
            delta = numero(vb) - numero(va)
            if secao == "rubricas" and not delta:
                continue
            if secao == "fm" and va == vb and (chave in x) == (chave in y):
                continue
            totais[empresa, chave].append(delta)
            print(f"{secao} {chave} empresa={empresa} colab={cid} antes={va} obra={vb} delta={delta:+f}")

    frota = defaultdict(list)
    for (empresa, chave), deltas in sorted(totais.items()):
        print(f"TOTAL {secao} {chave} empresa={empresa} colabs={len(deltas)} delta={sum(deltas):+f}")
        frota[chave].extend(deltas)
    for chave, deltas in sorted(frota.items()):
        print(f"TOTAL {secao} {chave} frota colabs={len(deltas)} delta={sum(deltas):+f}")


if sys.argv[1] == "--validar":
    le(sys.argv[2])
else:
    a, b = (le(path) for path in sys.argv[1:])
    for mes in sorted(MESES):
        antes, obra = a[mes], b[mes]
        so_antes = sorted(antes["dados"].keys() - obra["dados"].keys(), key=int)
        so_obra = sorted(obra["dados"].keys() - antes["dados"].keys(), key=int)
        print(f"== {mes:02d}/2026 so_antes={so_antes} so_obra={so_obra}")
        compara(antes, obra, "fm", mes)
        compara(antes, obra, "rubricas", mes)
```

## 03/12 14:50 · sessao 0f58710164e9 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: A=2 B=6 C=5 | exportada tocada: nao sei | proximo: dono ESTRUTURA — pareamento da borda

Contagem por **competência × ID × rubrica**: 13 deltas em 8 IDs, no par `a7db5c67a → 848b71c76`. [comparacao.txt:1–23, anexo] [PROXIMO.md:2–3, anexo]

| Comp. | ID | Rubrica, antes → obra | Classe e ramo |
|---|---:|---|---|
| 10 | 297 | `horas_reflexo_dsr` 0,8367 → 0,6529 | **A — HERANÇA.** A semana das extras e o divisor de dias trabalhados passam a usar o dia publicado da jornada. O teste da obra fixa esse comportamento. Semana, classe do motor e parcela exata do delta [nao verificado]. [comparacao.txt:4, anexo] [app/docs/PROMPTS.md:3328] [app/ponto/motor_calculo_v2.py:2850–2874 e 3679–3695] [app/ponto/tests/test_ramo2_heranca_vao.py:383–394 e 430–436] | [nao verificado]
| 11 | 82 | `horas_extras` 8,18 → 15,29<br>`horas_extras_100` 6,96 → 14,07<br>`horas_extras_100_feriado` 6,96 → 14,07 | **C nas três.** Os três `+7,11 h` têm a assinatura da dobra de feriado. O fechamento propaga a dobra às três rubricas tanto a partir dos períodos normais quanto pela promoção de folga trabalhada. Para ligar o delta à herança autorizada, faltam os pares antes/depois, o dia publicado e o caminho da dobra. [nao verificado] [comparacao.txt:14, anexo] [app/ponto/motor_calculo_v2.py:1918–1939 e 2595–2629] [app/ponto/calculador/regras.py:404–432] [app/ponto/services/fechamento.py:1109–1128] [app/docs/CORTES.md:654] | [nao verificado]
| 11 | 82 | `inconsistencias` 3 → 2 | **B — pareamento da borda.** Mudou a contagem de anomalias emitidas antes do laço de herança. Motivo da anomalia removida [nao verificado]. [comparacao.txt:14, anexo] [rastreio B abaixo] |
| 11 | 114 | `inconsistencias` 8 → 7 | **B — pareamento da borda.** Uma anomalia líquida a menos. Dia e motivo [nao verificado]. [comparacao.txt:15, anexo] [rastreio B abaixo] |
| 11 | 215 | `horas_saida_antecipada` 0 → 1,05 | **C.** A rubrica soma as antecipadas dos períodos normais, e o teto de pontualidade agrupa esses períodos pelo dia da jornada. Falta o par que gerou o valor, sua classificação normal/folga, o marco de saída e o valor antes/depois do teto. [nao verificado] [comparacao.txt:16, anexo] [app/ponto/motor_calculo_v2.py:352–361, 1150–1158 e 2667–2682] [app/ponto/services/fechamento.py:1162] |
| 11 | 215 | `inconsistencias` 3 → 2 | **B — pareamento da borda.** Uma anomalia líquida a menos. A identidade com o período aberto que saiu da contagem [nao verificado]. [comparacao.txt:16, anexo] [rastreio B abaixo] |
| 11 | 215 | `turnos_abertos` 3 → 2 | **C.** O contador olha apenas os períodos normais com `turno_aberto`. Falta saber se o par ganhou saída no pareamento, saiu do recorte da competência ou passou para folga trabalhada. [nao verificado] [comparacao.txt:16, anexo] [app/ponto/motor_calculo_v2.py:374–375, 2651–2654, 2690–2716 e 2972–2977] | [nao verificado]
| 11 | 278 | `inconsistencias` 1 → 0 | **B — pareamento da borda.** Uma anomalia líquida a menos. Dia e motivo [nao verificado]. [comparacao.txt:17, anexo] [rastreio B abaixo] |
| 11 | 468 | `inconsistencias` 5 → 3 | **B — pareamento da borda.** Duas anomalias líquidas a menos. Dias e motivos [nao verificado]. [comparacao.txt:18, anexo] [rastreio B abaixo] |
| 11 | 922 | `horas_reflexo_dsr` 0 → 5,4463 | **A — HERANÇA.** A apuração semanal usa o dia publicado para atribuir extras e contar dias trabalhados. A semana que passou a contribuir e o par que explica o valor [nao verificado]. [comparacao.txt:19, anexo] [app/docs/PROMPTS.md:3328] [app/ponto/motor_calculo_v2.py:2850–2874 e 3679–3695] [app/ponto/tests/test_ramo2_heranca_vao.py:383–394 e 430–436] | [nao verificado]
| 12 | 446 | `inconsistencias` 1 → 2 | **B — pareamento da borda.** Uma anomalia líquida a mais. Dia e motivo [nao verificado]. [comparacao.txt:23, anexo] [rastreio B abaixo] |

**Rastreio B.** Na main, `_batidas_na_borda_do_feriado` podia retirar batidas de turnos fechados da borda antes de chamar o motor. A obra entrega a borda ao motor, que emite as anomalias em `montar_periodos` **antes** de decidir a herança. O mensal conta essas anomalias e tem um acréscimo separado para `sem_movimento`, calculado sobre a carga bruta. O dono do efeito estrutural no contador é o pareamento da borda (`parear_turnos` → `periodos_de_turnos`). O dono L-099 de cada ocorrência original depende do fato do dia [nao verificado]. O aval vigente autoriza a remoção do filtro para preservar a cauda do feriado e substitui o item anterior que remetia os casos à `FERIADO-POR-POSTO`. [a7db5c67a, app/ponto/services/fechamento.py:155–173 e 340–349] [app/ponto/services/fechamento.py:389–399, 774–783 e 1260–1266] [app/ponto/motor_calculo_v2.py:531–559, 2522–2533 e 2595–2629] [app/ponto/adaptador_motor.py:24–45] [app/docs/LEIS.md:122] [app/docs/PROMPTS.md:3396 e 3401] [app/docs/CORTES.md:654]

**Exportação.** A cópia registra que a **10** foi paga à mão e que a checagem de 25/11 encontrou zero `ExportacaoDominio` em todas as empresas. Para a **11**, o corte registra pagamento e manda recalcular pela L-113 sem TXT de reposição. O estado de exportação das **10, 11 e 12 na foto do diff** está [nao verificado]. A medição é por empresa e competência, pelo K6 `competencia_entregue`, que exige uma `ExportacaoDominio` vigente e sem invalidação. [app/ponto/services/fechamento.py:38–51 e 1662–1684] [app/docs/CORTES.md:654] [app/folha/export.py:661–699] [comparacao.txt:1–23, anexo]

**Sonda pendente, só leitura.** Na mesma foto, comparar os dois SHAs para os oito IDs e emitir apenas ID, competência, fatia, pares, dia da jornada e motivo da anomalia. Para 82, incluir a origem da dobra. Para 215, incluir o estado aberto, o marco e a antecipada antes/depois do teto. Consultar o K6 para as empresas desses IDs. Sonda e reversão com SHA [nao verificado]. [app/ponto/services/fechamento.py:389–417 e 1109–1128] [app/ponto/motor_calculo_v2.py:1150–1158 e 2590–2654] [app/folha/export.py:685–699] [PROXIMO.md:5, anexo]

## 03/12 14:45 · sessao a229ff52c129 · ESCALA-NAO-DESCREVE · sonda · origem=Code

RESUMO — A sonda registrou 212 `FolgaDia` ainda presentes. As seis contagens conferem com os IDs do dado raspado. `sonda/anexos:3–8`

| empresa | origem | contagem |
|---:|---|---:|
| 2 | `sem_calendario` | 47 |
| 2 | `com_calendario` | 147 |
| 3 | `sem_calendario` | 10 |
| 3 | `com_calendario` | 8 |
| 4 | `sem_calendario` | 0 |
| 4 | `com_calendario` | 0 |

A proxy conta registros criados nos últimos 30 dias cujo dia antecede o início da competência atual da empresa. O agrupamento usa a origem atual e inclui recriações de calendário ainda presentes. Nova execução de `sonda.py` em banco [nao verificado]. `folga_mapa1/r.md:26` · `app/ponto/janelas.py:60` · `app/escala/models.py:1600,1609` · `app/escala/folgas.py:193`

A proxy não mede tentativas recusadas, trocas de tipo nem remoções. Os ramos de recusa citados devolvem erros sem gravar trilha de auditoria. Retenção de logs HTTP [nao verificado]. `app/escala/views_plano_folgas.py:117,143,206` · `app/escala/folgas.py:375,383,427,432`

Perguntas de lei: 0 (`app/docs/RELATO.md:255`)

## 03/12 14:42 · sessao f1a624abdc5d · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: 0/5 canonicos [nao verificado] | fora: 0 | proximo: DINHEIRO

```python
# quem_mudou_v13 — TURNO-ABERTO-CLASSE
# Os dois zeros contam atribuições confirmadas. Os cinco escritores e autores
# permanecem [nao verificado]. O anexo r.md só traz os carimbos atualizado_em.
# A v12 imprime fechamento_id=pk e colaborador_id separadamente em RECENTE.
# O r.md omite o rótulo de 493, 259, 298, 843 e 137. O tipo de cada número
# está [nao verificado] até o confronto com o carimbo exato. Fonte: anexo sonda.py,
# sondar_competencia; app/ponto/models.py:408–412,481–490.
# Execução em PROD [nao verificado]. Envelope: bin/sonda_leitura.sh:93–97,235–240.

import json
from datetime import datetime, timedelta

from django.db import connection, transaction
from django.db.models import Case, CharField, F, Func, Q, Value, When
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    PerguntaDisputa, RegularizacaoExterna, RegularizacaoItemBatida,
)
from colaboradores.models import Colaborador, HistoricoVinculo
from config import crons
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador, EventoCelula
from folha.models import ExportacaoDominio
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal
from ponto.models import Justificativa, PeriodoFechado

NV = "[nao verificado]"
MES, ANO = 10, 2026
FUSO = timezone.get_default_timezone()  # app/config/settings/base.py:94–96
TOQUES = (  # anexo r.md
    (2, 493, "10:14:18.717026"),
    (2, 259, "10:15:30.431219"),
    (2, 298, "10:15:59.529346"),
    (2, 843, "10:16:18.269894"),
    (3, 137, "09:36:54.872198"),
)
MENSAL = "app/ponto/models.py:408–413,456–490"
AUDITORIA = "app/core/models.py:295–307"
RECALCULO = "app/ponto/services/fechamento.py:1238–1245,1261–1298,1327–1342"
CRON = "app/config/crons.py:281–398,731–739,1905–1935"
OUTBOX = "app/escala/models.py:1858–1886; app/chamados/reconciliador.py:1547–1565"

# Rótulos fixos de código. A consulta conserva o ID de qualquer outra linha
# de auditoria encontrada, mantendo ações desconhecidas como [nao verificado].
FONTES_ACAO = {
    "reabrir_fech_colab": "app/ponto/views.py:1482–1486",
    "reavaliar_vazios": "app/ponto/views.py:1452–1459",
    "regen_em_exportada": "app/ponto/portas/regen_exportada.py:174–217",
    "recalculo_barrado_guarda": "app/ponto/services/fechamento.py:1410–1426",
    "aprovacao_por_geracao": "app/folha/views.py:254–264",
    "export_txt": "app/folha/views.py:294–301",
    "criar": AUDITORIA,
    "editar": AUDITORIA,
    "aprovar": AUDITORIA,
    "materializar_batida": "app/chamados/services/materializacao.py:1339–1345",
    "materializar_ancora": "app/chamados/services/materializacao.py:1339–1345",
    "corrigir_batida": "app/chamados/services/regularizacao_ext.py:150–165",
    "remover_batida": "app/chamados/services/regularizacao_ext.py:132–141",
    "retratar_par_relampago": "app/ponto/services/par_relampago_na_lista.py:11–31",
    "restaurar_retratacao_cron": "app/ponto/services/par_relampago_na_lista.py:480–499",
    "decidir_he": "app/ponto/portas/he.py:226–250",
    "recusar_ponta_pequena": "app/ponto/portas/he.py:409–412",
    "revogar_recusa_do_sistema": "app/ponto/portas/he.py:542–550",
    "val_perg_folga": "app/chamados/services/validacao.py:611–642",
    "val_perg_folga_ja": "app/chamados/services/validacao.py:578–581",
    "val_perg_disp": "app/chamados/services/validacao.py:802–814,860–864",
    "regularizar_disputa_granular": "app/chamados/services/acoes_disputa.py:151–154",
    "reabrir_disputa": "app/chamados/views.py:1474–1475",
    "reabrir_disputa_admin": "app/chamados/services/acoes_disputa.py:306–310",
    "estado_chamado": "app/chamados/models.py:429–432",
    "editar_dia": "app/ponto/portas/celula.py:665–666",
    "trocar_plantao": "app/ponto/portas/celula.py:747–748",
    "mat_saida_retro": "app/ponto/services/justificativa.py:509–533",
    "apurar_furo_da_exportada": "app/ponto/services/dia_pago.py:678–710",
}
ATORES = {"sistema:" + crons.nome_do_cron(e) for e in crons.CRONS}
ATORES.add("sistema:recalcular_fechamento")


def serializar(valor):
    if isinstance(valor, datetime):
        return timezone.localtime(valor, FUSO).isoformat()
    return valor.isoformat()


def emitir(tag, contexto, **dados):
    print(tag, json.dumps({**contexto, **dados}, default=serializar,
                          ensure_ascii=False, sort_keys=True), flush=True)


def campo_cron(expr, numero):
    # Sintaxe das entradas literais da cópia. app/config/crons.py:281–755
    return any(
        parte == "*" or
        (parte.startswith("*/") and numero % int(parte[2:]) == 0) or
        (parte.isdigit() and int(parte) == numero)
        for parte in expr.split(",")
    )


def ler_cron(emit, empresa, de, ate):
    for entrada in crons.CRONS:
        expr = dict.get(entrada, "sched")
        if callable(expr):
            # Horários derivados de madrugada. app/config/crons.py:350,594–595
            continue
        empresas = crons.EMPRESAS if entrada.get("por_empresa") else (None,)
        for indice, escopo in enumerate(empresas):
            if escopo not in (None, empresa):
                continue
            campos = crons._minuto_mais(expr, indice * entrada.get("passo", 0)).split()
            minuto = timezone.localtime(de, FUSO).replace(second=0, microsecond=0)
            while minuto <= ate:
                valores = (minuto.minute, minuto.hour, minuto.day, minuto.month,
                           minuto.isoweekday() % 7)
                if minuto >= de and all(campo_cron(c, v) for c, v in zip(campos, valores)):
                    emit("CRON_PREVISTO", comando=crons.nome_do_cron(entrada),
                         empresa_cron_id=escopo, quando=minuto, executou=NV, fonte=CRON)
                minuto += timedelta(minutes=1)


def trilhas(emit, linha, empresa, t, de, ate):
    pk, cid = linha["pk"], linha["colaborador_id"]
    empresas = {empresa, linha["colaborador__empresa_id"]} - {None}
    comp = f"{MES:02d}/{ANO}"
    inicio, fim = janela_fechamento(MES, ANO, empresa)

    def marcas(qs, fonte, campos, *extras):
        # Cada carimbo é consultado pelo próprio relógio e pela janela inclusiva.
        for carimbo, autor in campos:
            colunas = ("pk", carimbo, *extras) + ((autor,) if autor else ())
            for registro in qs.filter(**{carimbo + "__range": (de, ate)}).order_by(
                carimbo, "pk",
            ).values(*colunas):
                emit("CARIMBO", modelo=qs.model._meta.object_name,
                     objeto_id=registro["pk"], campo=carimbo, quando=registro[carimbo],
                     usuario_id=(registro[autor] or NV) if autor else NV,
                     fonte=fonte, **{chave: registro[chave] for chave in extras})

    def por_objeto(qs, nome=None):
        return Q(modelo=nome or qs.model._meta.object_name,
                 objeto_id__in=qs.order_by().values("pk"))

    batidas = Batida.objects.filter(colaborador_id=cid)
    regs = RegularizacaoExterna.objects.filter(colaborador_id=cid)
    itens = RegularizacaoItemBatida.objects.filter(regularizacao__colaborador_id=cid)
    disputas = DisputaSupervisao.objects.filter(colaborador_id=cid)
    perguntas = PerguntaDisputa.objects.filter(Q(colaborador_id=cid) |
                                             Q(disputa__colaborador_id=cid))
    chamados = ChamadoColaborador.objects.filter(
        Q(colaborador_id=cid) | Q(pk__in=regs.values("chamado_id"))
        | Q(pk__in=disputas.values("chamado_id"))
        | Q(pk__in=perguntas.values("chamado_destino_id"))
    )
    followups = FollowupChamado.objects.filter(chamado_id__in=chamados.values("pk"))
    he = DecisaoHE.objects.filter(colaborador_id=cid)
    just = Justificativa.objects.filter(colaborador_id=cid)
    aus = Ausencia.objects.filter(colaborador_id=cid)
    celulas = CelulaDia.objects.filter(colaborador_id=cid)
    escalas = EscalaColaborador.objects.filter(colaborador_id=cid)
    eventos = EventoCelula.objects.filter(colaborador_id=cid)
    periodos = PeriodoFechado.objects.filter(empresa_id__in=empresas, mes=MES, ano=ANO)
    exportacoes = ExportacaoDominio.objects.filter(
        empresa_id__in=empresas, mes=MES, ano=ANO,
    )
    vinculos = HistoricoVinculo.objects.filter(colaborador_id=cid).annotate(
        marca_cnpj=Case(When(obs__contains=" [CNPJ mudou: ", then=Value(True)),
                        default=Value(False))
    )

    marcas(FechamentoMensal.objects.filter(pk=pk), MENSAL,
           (("criado_em", None), ("previsto_em", None), ("derivado_em", None),
            ("aprovado_em", "aprovado_por_id"), ("atualizado_em", None)))
    marcas(periodos, "app/ponto/services/fechamento.py:1527–1579",
           (("fechado_em", "fechado_por_id"), ("reaberto_em", "reaberto_por_id")),
           "empresa_id")
    marcas(exportacoes, "app/folha/models.py:75–86",
           (("gerado_em", "gerado_por_id"),), "empresa_id")

    # Inclui batidas antigas cujo ato ocorreu na janela e batidas cujo dia
    # civil esteja na borda do período. app/ponto/services/fechamento.py:730–738
    marcas(batidas, "app/ponto/models.py:25–26,65–82; app/ponto/registro_batida.py:170–202,255–320",
           (("criado_em", None), ("retratada_em", None),
            ("aprovada_em", "aprovada_por_id")), "timestamp", "pergunta_origem_id")
    marcas(regs, "app/chamados/models.py:5211–5230; app/chamados/services/regularizacao_ext.py:198–225",
           (("criada_em", "criada_por_id"), ("confirmada_em", None),
            ("materializada_em", "materializada_por_id")), "chamado_id")
    marcas(itens, "app/chamados/models.py:5256–5287; app/chamados/services/regularizacao_ext.py:122–189",
           (("aplicada_em", None),), "regularizacao_id", "data", [nao verificado]
           "batida_alvo_id", "batida_entrada_id", "batida_saida_id")
    for item in itens.filter(
        Q(regularizacao__materializada_em__range=(de, ate))
        | Q(batida_entrada__criado_em__range=(de, ate))
        | Q(batida_saida__criado_em__range=(de, ate))
    ).order_by("pk").values("pk", "regularizacao_id", "data",
                            "batida_entrada_id", "batida_saida_id", "batida_alvo_id"):
        emit("ITEM_REGULARIZACAO", fonte="app/chamados/services/regularizacao_ext.py:122–201",
             **item)

    marcas(disputas, "app/chamados/models.py:1930–1952; app/chamados/signals.py:126–173",
           (("aberta_em", None), ("fechada_em", "fechada_por_id")), "chamado_id")
    marcas(perguntas, "app/chamados/models.py:2890–2906,4034–4059",
           (("respondida_em", None), ("validada_em", "validada_por_id"),
            ("materializada_em", "materializada_por_id")), "disputa_id", "data_evento",
           "chamado_destino_id", "batida_origem_id")
    decisoes = DecisaoPergunta.objects.filter(pergunta_id__in=perguntas.values("pk"))
    marcas(decisoes, "app/chamados/models.py:4555–4594,4621–4639",
           (("ato_em", "ato_por_id"), ("entrada_em", None)), "pergunta_id")
    marcas(chamados, "app/chamados/models.py:64–80",
           (("criado_em", None), ("atualizado_em", None),
            ("resolvido_em", "respondido_por_id")), "celula_id")
    marcas(followups, "app/chamados/models.py:1841–1847",
           (("criado_em", "autor_user_id"),), "chamado_id")
    marcas(eventos, OUTBOX, (("criado_em", None), ("processado_em", None)),
           "celula_id", "data", "tentativas")
    marcas(celulas, "app/escala/models.py:1743–1746; app/ponto/portas/celula.py:428–503",
           (("editada_em", "editada_por_id"),), "data")
    marcas(he, "app/ponto/models.py:1319–1356; app/ponto/portas/he.py:226–250,542–550",
           (("decidida_em", "decidida_por_id"), ("atualizada_em", None),
            ("revogada_em", None)), "data")
    marcas(just, "app/ponto/models.py:162–183; app/ponto/services/justificativa.py:214–230,509–533",
           (("aprovada_em", "aprovada_por_id"), ("atualizado_em", None)),
           "data_turno", "batida_gerada_id", "chamado_origem_id")
    marcas(aus, "app/ponto/models.py:814–827; app/ponto/services/ausencia.py:179–195",
           (("criado_em", "registrado_por_id"), ("aprovada_em", "aprovado_por_id"),
            ("atualizado_em", None)), "data", "data_fim")
    marcas(vinculos.filter(motivo="transferencia"),
           "app/colaboradores/views.py:343–353,1435–1458",
           (("criado_em", "registrado_por_id"),), "posto_id", "posto__empresa_id",
           "marca_cnpj")
    marcas(vinculos.exclude(motivo="transferencia"), "app/colaboradores/models.py:548–584",
           (("criado_em", "registrado_por_id"),), "posto_id")
    marcas(Colaborador.objects.filter(pk=cid), "app/colaboradores/models.py:380–381",
           (("atualizado_em", None),), "empresa_id")

    alvos = Q(modelo="FechamentoMensal", objeto_id=pk) & ~Q(acao="regen_em_exportada")
    alvos |= Q(modelo="FechamentoMensal", acao="regen_em_exportada", objeto_id=cid,
               descricao__startswith=f"REGEN-EM-EXPORTADA competencia {comp},")
    alvos |= Q(modelo="FechamentoMensal", acao="recalculo_barrado_guarda",
               descricao__startswith=f"{comp} ", valor_depois__colaboradores__contains=[cid])
    for emp in empresas:
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="reavaliar_vazios",
                   descricao__startswith=f"Reavaliacao {comp} empresa {emp}:")
        alvos |= Q(modelo="FechamentoMensal", objeto_id=0, acao="aprovacao_por_geracao",
                   descricao__startswith=f"Competencia {comp} empresa {emp}:")
    alvos |= Q(modelo="ExportacaoDominio", acao="export_txt", objeto_id=0,
               valor_depois__empresa__in=empresas, valor_depois__mes=MES,
               valor_depois__ano=ANO)
    alvos |= Q(modelo__in=("Colaborador", "DiaPago"), objeto_id=cid)
    alvos |= Q(modelo="Batida") & (
        Q(valor_depois__colaborador_id=cid) |
        Q(valor_depois__regularizacao_pk__in=regs.order_by().values("pk"))
    )
    alvos |= por_objeto(chamados, "Chamado") | por_objeto(batidas, "ParRelampago")
    for qs in (batidas, regs, itens, disputas, perguntas, chamados, followups,
               periodos, exportacoes, he, just, aus, celulas, escalas, vinculos):
        alvos |= por_objeto(qs)

    # Extrai só campos autorizados. A descrição do lote contém até 20 PKs.
    # app/ponto/views.py:1452–1459; app/core/models.py:295–307
    logs = LogAuditoria.objects.filter(alvos, criado_em__range=(de, ate)).annotate(
        pks_lote=Func(F("descricao"), Value(r"\(pks ([0-9,]+(?:\.\.\.)?)\)\.$"),
                      function="substring", output_field=CharField()),
        reg_id=F("valor_depois__regularizacao_pk"),
        muda_retratada=Case(
            When(Q(valor_antes__has_key="retratada_em") |
                 Q(valor_depois__has_key="retratada_em"), then=Value(True)),
            default=Value(False),
        ),
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "modelo", "objeto_id", "usuario_id", "ator", "criado_em",
        "pks_lote", "reg_id", "muda_retratada",
    )
    for log in logs:
        acao = log["acao"]
        lista = log["pks_lote"] if acao == "reavaliar_vazios" else None
        listado = NV
        if lista:
            pks = [int(n) for n in lista.removesuffix("...").split(",")]
            listado = True if pk in pks else (NV if lista.endswith("...") else False)
        emit("AUDITORIA", log_id=log["pk"], modelo=log["modelo"],
             objeto_id=log["objeto_id"], acao=acao if acao in FONTES_ACAO else NV,
             quando=log["criado_em"], usuario_id=log["usuario_id"] or NV,
             ator=log["ator"] if log["ator"] in ATORES else NV,
             regularizacao_id=log["reg_id"] if type(log["reg_id"]) is int else None,
             menciona_retratada_em=log["muda_retratada"], fechamento_listado=listado,
             fonte=FONTES_ACAO.get(acao, AUDITORIA))

    # A linha de ajuste nasce na própria lavra. O backfill de furo só altera DIA.
    # app/ponto/services/dia_pago.py:367–395,678–706
    pagos = DiaPago.objects.filter(colaborador_id=cid, mes=MES, ano=ANO,
                                   lavrado_em__range=(de, ate))
    origens = {"recalcular_fechamento_mes", "backfill", "retrato"}
    for pago in pagos.order_by("lavrado_em", "pk").values(
        "pk", "lavrado_em", "versao", "evento_origem", "tipo",
    ):
        origem = pago["evento_origem"]
        emit("DIA_PAGO", dia_pago_id=pago["pk"], quando=pago["lavrado_em"],
             origem=origem if origem in origens else NV,
             versao=pago["versao"] if pago["versao"] in ("motor", "oraculo") else NV,
             ajuste=pago["tipo"] == DiaPago.TIPO_AJUSTE, fonte=RECALCULO)

    derivado = linha["derivado_em"]
    if linha["atualizado_em"] == t and derivado is not None and de <= derivado <= ate:
        ajustes = list(pagos.filter(
            tipo=DiaPago.TIPO_AJUSTE, versao="motor",
            evento_origem="recalcular_fechamento_mes",
            lavrado_em__gte=max(t, derivado),
        ).order_by("pk").values_list("pk", flat=True))
        if ajustes:
            emit("INDICIO_RECALCULO", escritor="recalcular_fechamento_mes",
                 dia_pago_ids=ajustes, derivado_em=derivado, fonte=RECALCULO)

    emit("ALCANCE", primeiro_dia_comp=inicio, ultimo_dia_comp=fim,
         fonte="app/ponto/janelas.py:54–57; app/ponto/services/fechamento.py:730–738")


def sondar_toque(emp, rotulo, hora):
    t = datetime.fromisoformat(f"2026-12-03T{hora}-03:00")
    de, ate = t - timedelta(minutes=3), t + timedelta(minutes=1)
    contexto = dict(empresa_v12_id=emp, rotulo_v12=rotulo, toque=t, de=de, ate=ate)

    def emitir_toque(tag, **dados):
        emitir(tag, contexto, **dados)

    # Inclui o candidato mesmo que a empresa atual tenha mudado desde a v12.
    # app/ponto/models.py:408–412,481–490; app/colaboradores/views.py:1441–1458
    candidatos = list(FechamentoMensal.objects.filter(mes=MES, ano=ANO).filter(
        Q(pk=rotulo) | Q(colaborador_id=rotulo)
    ).order_by("pk").values("pk", "colaborador_id", "colaborador__empresa_id",
                            "atualizado_em", "derivado_em"))
    exatos = [linha for linha in candidatos if linha["atualizado_em"] == t]
    identificada = exatos[0] if len(exatos) == 1 else None
    tipo_id = NV
    if identificada:
        if identificada["pk"] == identificada["colaborador_id"]:
            tipo_id = "ambos_campos_coincidem"
        else:
            tipo_id = "pk" if identificada["pk"] == rotulo else "colaborador_id"
    emitir_toque("TOQUE", identificador_v12=tipo_id, classificacao=NV, autor=NV,
                 fechamento_id=identificada["pk"] if identificada else NV,
                 colaborador_id=identificada["colaborador_id"] if identificada else NV,
                 fonte=MENSAL)
    ler_cron(emitir_toque, emp, de, ate)

    for linha in exatos or candidatos:
        detalhes = dict(contexto, fechamento_id=linha["pk"],
                        colaborador_id=linha["colaborador_id"],
                        empresa_atual_id=linha["colaborador__empresa_id"])

        def emitir_linha(tag, **dados):
            emitir(tag, detalhes, **dados)

        emitir_linha("IDENTIDADE", confirmado_por_carimbo=linha is identificada, fonte=MENSAL)
        trilhas(emitir_linha, linha, emp, t, de, ate)


def sondar():
    if connection.vendor != "postgresql" or connection.settings_dict["HOST"] not in {"db", "saas_db"}:
        raise RuntimeError("Esperado PostgreSQL em db ou saas_db.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("Esperada transação própria de leitura.")
    with timezone.override(FUSO), schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    

[truncado em 20000 de 21543 caracteres]

## 03/12 14:42 · sessao 91079eed5c2a · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — A c7 alinha os dois selos à lei. O de ausência cobra `admin/resolver_dia` e conserva as asserções da razão `ausencia_aprovada` e da identidade da dependente. O da batida cobra o argumento exato do recálculo e verifica que a batida é devolvida mesmo se ele falhar. A trava de último recurso tem o mesmo comportamento de `fdb85b0f5`. Na sonda sem pergunta, c5 e c6 ofereceram o Resolver para o dia elegível da competência passada e recusaram o da corrente. `app/docs/CORTES.md:635` · `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:78` · `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:90` · `app/colaboradores/services/calendario.py:117` · `app/colaboradores/services/calendario.py:819`

| Teste | Antes, sem c7 | Depois, com c7 | rc sem c7 / com c7 | [nao verificado]
|---|---|---|---|
| `test_controle_falta_exige_razao_e_identidade_da_dependente` | Cobrava `('nada', None)`. A falha fornecida no anexo ocorreu na asserção do dia, após a checagem do marco. | Cobra `('admin', 'resolver_dia')`. A identidade e a razão continuam cobertas. `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:81` · `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:99` · `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:101` | [nao verificado] / [nao verificado] para a fixture Django |
| `test_a_BATIDA_chama_a_porta_sem_poder_barrar` | Falhava ao buscar a chamada literal com `timestamp`. `app/ponto/registro_batida.py:183` | Executa a porta real com o recálculo dublado. Cobra `timestamp` na batida de chão, a data do turno quando fornecida e o retorno da batida após a falha simulada. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:94` · `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:111` | `1` / `0` em memória, com `SimpleTestCase` substituído por `unittest.TestCase` |

**RED observado.** Remover a oferta por pergunta aberta fez cair R2, R6 e a sonda de competência passada com uma pergunta aberta e outra respondida, com `rc=1` e zero erros. Forçar `timestamp` fez cair o caso manual do selo da batida e o C5b, também com `rc=1` e zero erros. Com o registro pré-c3, o selo atualizado falhou pelo mesmo argumento. Passaram 39 testes no recorte sem banco e 35 na catraca em memória. A suíte integral e o RED do selo de ausência com a fixture Django ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_resolver_passa_na_frente.py:460` · `app/ponto/tests/test_resolver_passa_na_frente.py:496` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:328` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:621` · `app/core/tests/test_medida_turno_do_par.py:29` · `app/docs/LEIS.md:147`

**Quem mais lê (`git grep -n`)**

- **Oferta do Resolver.** O calendário publica o campo diário, o template usa o campo para mostrar o botão e a tarefa consulta a porta plural. O cadastro de realidade lê a porta publicada pela tarefa. `app/colaboradores/services/calendario.py:857` · `app/templates/colaboradores/partials/_calendario_grade.html:138` · `app/chamados/services/tarefa_do_dia.py:765` · `app/escala/services/cadastro_realidade.py:557`
- **Porta do evento.** O Resolver fornece `data_turno`. O registro chama a mesma porta na batida comum, na batida com conflito revisado e na retratação, que passa seu próprio `timestamp`. A validação de pergunta também chama o serviço de recálculo pela data do fato. `app/ponto/services/veredito_celula.py:390` · `app/ponto/registro_batida.py:177` · `app/ponto/registro_batida.py:183` · `app/ponto/registro_batida.py:304` · `app/chamados/services/validacao.py:813`

**Módulos para o RED-CERTO**

```modulos
chamados.tests.test_e4c_f5_volta3_ausencia
ponto.tests.test_e5_evento_mantem_o_gravado
ponto.tests.test_resolver_passa_na_frente
chamados.tests.test_e3_r3_c5_sem_banco
chamados.tests.test_e2_tarefa_do_dia
ponto.tests.test_cxr_tela_le_o_motor
chamados.tests.test_o44_tranca_nao_barra_o_toque
chamados.tests.test_e3_degrau_dono_e_porta
core.tests.test_medida_turno_do_par
```

**Mutantes.** O primeiro retira `pergunta_aberta` do predicado e deixa a oferta depender do último recurso. O segundo força o instante da batida mesmo quando o Resolver fornece a data do turno. `app/colaboradores/services/calendario.py:103` · `app/ponto/registro_batida.py:165`

```json
[
  {
    "nome": "resolver_so_por_ultimo_recurso",
    "arquivo": "app/colaboradores/services/calendario.py",
    "antes": "(pergunta_aberta or dia.get('pode_ultimo_recurso'))",
    "depois": "dia.get('pode_ultimo_recurso')",
    "deve_cair": [
      "chamados.tests.test_e4c_f5_volta3_ausencia.AusenciaVolta3Test.test_controle_falta_exige_razao_e_identidade_da_dependente",
      "ponto.tests.test_resolver_passa_na_frente.MatrizResolverTest.test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve",
      "chamados.tests.test_e3_r3_c5_sem_banco.R6SemBanco.test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario"
    ]
  },
  {
    "nome": "evento_ignora_dia_do_turno",
    "arquivo": "app/ponto/registro_batida.py",
    "antes": "dia_do_evento = data_turno if data_turno is not None else timestamp",
    "depois": "dia_do_evento = timestamp",
    "deve_cair": [
      "ponto.tests.test_e5_evento_mantem_o_gravado.PortaDoEventoTest.test_a_BATIDA_chama_a_porta_sem_poder_barrar",
      "ponto.tests.test_resolver_passa_na_frente.MatrizResolverTest.test_c5b_saida_depois_da_meia_noite_pertence_ao_dia_do_turno"
    ]
  }
]
```

```text
RESOLVER-PASSA-NA-FRENTE c7: alinha os selos à oferta e ao dia do turno

OBRA: RESOLVER-PASSA-NA-FRENTE

Cobra a oferta do Resolver com pergunta aberta e conserva a prova da
razão do marco e da identidade da dependente.
Cobra a data exata do evento e o retorno da batida quando o recálculo falha.

LEI-AKITA: origem=app/docs/CORTES.md:635 + RESOLVER-B3-0312-1325 (2b) + app/ponto/tests/test_e5_evento_mantem_o_gravado.py:13, testemunha=app/chamados/services/tarefa_do_dia.py:765 + app/ponto/registro_batida.py:183, RED=app/chamados/tests/test_e4c_f5_volta3_ausencia.py:101 + app/ponto/tests/test_e5_evento_mantem_o_gravado.py:112 + app/ponto/tests/test_resolver_passa_na_frente.py:460, quem-mais-le=app/templates/colaboradores/partials/_calendario_grade.html:138 + app/escala/services/cadastro_realidade.py:557 + app/ponto/registro_batida.py:304, juizes novos=0, padrao=juiz unico

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 14:38 · sessao 4d8acd9a9027 · FIO-DUP · construtor · origem=Code

**RESUMO** — Os dois fechos FIO-DUP agora passam pelo gate existente com `ato=x.reconciliar` e `ato=y.reconciliar`. A condição de conversa da c7 roda na mesma transação, antes do gate. [FIO-DUP](/home/ronald/wt-codex-fio-dup-143112/app/ponto/services/cartorio.py:1721) · [FIO-DUP-C8](/home/ronald/wt-codex-fio-dup-143112/app/ponto/services/cartorio.py:1737) · [Transação do fecho](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/fecho_runtime.py:168)

A guarda O168 no gate segue restrita a `disputa_supervisao`. A lista O168 ficou intacta, e o manifesto E4B recebeu apenas o texto atualizado dos sítios S37 e S38. [Guarda O168](/home/ronald/wt-codex-fio-dup-143112/app/chamados/models.py:742) · [Lista O168](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:151) · [Manifesto E4B](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/e4b_c12_sitios.json:294)

| item | sítio | RED | rc |
|---|---|---|---|
| Catraca O168 | [Lista fechada](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171) · [MORDE](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221) | A c7 acusou dois fechos. Na c8, passaram os 9 testes de AST com `unittest.TestCase`. Cada mutante sem `ato=` voltou a acusar um fecho. | c7 `1`, c8 `0`, mutantes `1` | [nao verificado]
| Conversa só na origem | [RED FIO-DUP](/home/ronald/wt-codex-fio-dup-143112/app/ponto/tests/test_fechar3_troca_escala_gate.py:436) · [RED FIO-DUP-C8](/home/ronald/wt-codex-fio-dup-143112/app/ponto/tests/test_fechar3_troca_escala_gate.py:475) | A sonda com dublês confirmou a recusa antes do gate nos dois fechos. Retirar a condição fez ambos chegarem ao gate. | sonda `0`, ORM [nao verificado] |
| E4B e OS6 | [Selo E4B](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_e4b_c12_selo.py:21) · [Base E4B](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19) · [Coletor E4B](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_e4b_c12_memoria.py:11) · [OS6](/home/ronald/wt-codex-fio-dup-143112/app/ponto/tests/test_os6_turno_aberto_saida.py:90) | 33 testes passaram. | `0` | [nao verificado]
| Demais módulos ORM | [BUG 31](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_laco_hx_x_bug31.py:45) · [Fio da disputa](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_fio_disputa_resolvido.py:22) · [Chokepoint](/home/ronald/wt-codex-fio-dup-143112/app/ponto/tests/test_selo_chokepoint_escrita.py:322) | Execução depende de banco, vedado no brief. | [nao verificado] |
| Compilação e lint | [Cartório](/home/ronald/wt-codex-fio-dup-143112/app/ponto/services/cartorio.py:1721) · [Porta](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/fecho_runtime.py:146) · [Ruff](/home/ronald/wt-codex-fio-dup-143112/app/ruff.toml:4) | `py_compile` dos dois arquivos Python em memória e Ruff em `app/` passaram. | `0` |

```json
[
  {
    "nome": "fio_dup_sem_ato",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "x, 'resolvido', None, ato=x.reconciliar, condicao_do_ato=_liberar_fecho_fio_dup",
    "depois": "x, 'resolvido', None, condicao_do_ato=_liberar_fecho_fio_dup",
    "deve_cair": ["test_lista_fechada_bate_com_o_codigo", "test_MORDE_7o_fechador_de_sistema"]
  },
  {
    "nome": "fio_dup_c8_sem_ato",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "y, 'resolvido', None, ato=y.reconciliar, condicao_do_ato=_liberar_fecho_fio_dup",
    "depois": "y, 'resolvido', None, condicao_do_ato=_liberar_fecho_fio_dup",
    "deve_cair": ["test_lista_fechada_bate_com_o_codigo", "test_MORDE_7o_fechador_de_sistema"]
  },
  {
    "nome": "fio_dup_sem_condicao_de_conversa",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "x, 'resolvido', None, ato=x.reconciliar, condicao_do_ato=_liberar_fecho_fio_dup",
    "depois": "x, 'resolvido', None, ato=x.reconciliar",
    "deve_cair": ["test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem"]
  },
  {
    "nome": "fio_dup_c8_sem_condicao_de_conversa",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "y, 'resolvido', None, ato=y.reconciliar, condicao_do_ato=_liberar_fecho_fio_dup",
    "depois": "y, 'resolvido', None, ato=y.reconciliar",
    "deve_cair": ["test_RED_fio_dup_c8_preserva_irmao_com_resposta_so_na_origem"]
  }
]
```

```text
FIO-DUP c8: passar os dois fechos do cartório pelo gate reconciliar

OBRA: FIO-DUP

Passa reconciliar como ato nos dois fechos e executa a condição de
conversa existente dentro da transação de transicionar_com_pauta.

LEI-AKITA: origem=ponto/supra_juiz.py:561 e chamados/models.py:2026, testemunha=ponto/services/cartorio.py:1721 e ponto/services/cartorio.py:1737, RED=chamados/tests/test_o168_fechadores_fora_do_gate.py:171, quem-mais-le=chamados/models.py:734 e ponto/supra_juiz.py:578, juizes novos=0, padrao=juiz unico
```

## 03/12 14:38 · sessao 67f8104a0d39 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — As cascas REST e Web agora entregam `chamado_id` inteiro à D1. O assert original com inteiro foi preservado. (`app/api/views.py:2709`, `app/chamados/views.py:1340`, `app/api/tests/test_chamados_v2_destino.py:134`)

As duas cascas enviam `None` quando o campo é omitido. Para um valor malformado, elas reutilizam a resposta «Correcao indisponivel para este cartao.» antes de chamar a D1, pois `None` na D1 aciona a busca por um cartão vinculado. A conversão aceita de 1 a 19 dígitos ASCII. (`app/api/views.py:2708`, `app/chamados/views.py:1339`, `app/chamados/models.py:2519`)

| item | sítio | RED | rc |
|---|---|---|---|
| c16 existente | `app/api/tests/test_chamados_v2_destino.py:134` | O mutante repassa o valor cru no REST. O assert recebe `'8'` e espera `8`. | Anexo `green_falha.txt:60` e mutante local `1`. Recorte corrigido `0`. |
| c21 tipos nas duas cascas | `app/api/tests/test_chamados_v2_destino.py:136` | O mutante troca `chamado_id=chamado_id` por `chamado_id=valor`, uma casca por vez. A casca mutada volta a entregar texto. | Base e cada mutante local `1`. Recorte corrigido `0`. |
| c21 campo malformado | `app/api/tests/test_chamados_v2_destino.py:148` | O mutante remove a condição que protege a chamada, uma casca por vez. A D1 recebe `None` para `²` e o `assert_not_called` falha. | Base e cada mutante local `1`. Recorte corrigido `0`. |
| Demais vereditos | `app/api/tests/test_chamados_v2_destino.py:20`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409` | Os testes preexistentes têm a mesma AST. No recorte com a D1 e consultas simuladas, a pendência conservou a recusa REST e Web, com e sem ID, antes e depois da cura. | Recorte `0`. Módulos Django completos `[nao verificado]`. |

Os `rc` locais vêm de execução em memória com dependências simuladas. Para o c16, o recorte executou apenas o bloco do POST e seu assert. A certificação da suíte e do RED cabe ao Code e ao opus verificador. (`app/api/tests/test_chamados_v2_destino.py:128`)

**Quem mais lê, por `git grep -n`.** Os chamadores de produção encontrados são REST e Web. As demais chamadas e os mocks estão nos testes de destino, cartão misto, ciclo, cadeia, ORM e guardas. (`app/api/views.py:2712`, `app/chamados/views.py:1343`, `app/api/tests/test_chamados_v2_destino.py:129`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:424`, `app/chamados/tests/test_porta_disputa_ciclo.py:229`, `app/chamados/tests/test_e1_v13_cadeia.py:125`, `app/chamados/tests/test_e4_expand_orm.py:259`, `app/chamados/tests/test_e4c_f5_guarda_par_s143.py:132`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:208`, `app/chamados/tests/test_f5_v4_guarda_sob_trava.py:56`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:97`)

```text
OBRA: E4C-F5-82-FALTA

Traduz o ID do cartão nas cascas REST e Web antes de chamar a D1

LEI-AKITA (origem=app/api/views.py::api_solicitar_correcao_disputa + app/chamados/views.py::solicitar_correcao_disputa, testemunha=app/chamados/models.py::DisputaSupervisao.reabrir_por_colab, RED=api.tests.test_chamados_v2_destino::test_RED_c16_disputa_do_destino_e_botao_leem_o_cartao_do_fio, quem-mais-le=cascas REST e Web + testes de destino, cartão misto, ciclo, cadeia, ORM e guardas, juizes novos=0, padrao=Policy Enforcement Point)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 14:35 · sessao 97d7efc61fa0 · TURNO-ABERTO-CLASSE · sonda · origem=Code

RESUMO: [nao verificado] 03/12/2026 09:36–10:16 UTC−03 (app/ponto/models.py:457–482) | exportada: nao | proximo: SO_FOTO v12 + HASH_RECIBO novo

| empresa | linhas | escritor | autor | horas locais de `atualizado_em` (UTC−03) |
|---|---|---|---|---|
| 2 | 4 com toque de 533 no universo hash | [nao verificado] | [nao verificado] | 493 às 10:14:18.717026, 259 às 10:15:30.431219, 298 às 10:15:59.529346, 843 às 10:16:18.269894 (app/ponto/models.py:457–482) |
| 3 | 1 com toque de 124 no universo hash | [nao verificado] | [nao verificado] | 137 às 09:36:54.872198 (app/ponto/models.py:457–482) |

A competência **10/2026 estava aberta nas duas empresas** pela autoridade lida pela sonda. O `COMP` retornou `exportada=nao` e `fechada=nao` para ambas. (logs/sombra/ta_apply_v11.py:727–748, anexo; app/folha/export.py:661–699; app/ponto/services/fechamento.py:1600–1607)

Os cinco horários são os carimbos de última atualização registrados após o recibo das 08:11. (logs/sombra/ta_apply_v11.py:727–748, anexo; app/ponto/models.py:457–482) Origem, porta, trilha do ato, delta por linha contra o recibo e classificação como escrita canônica ou fora do escritor ficam [nao verificado].

## 03/12 14:32 · sessao dd3191ce4bd1 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — A c6 corrige em lote a origem da falha de consultas e dos três C11. Dois selos ficam em PAREI por conflito com o contrato da obra. [app/colaboradores/services/calendario.py:125] [app/ponto/tests/test_resolver_passa_na_frente.py:460] [app/docs/CORTES.md:635]

| Teste | Nasce desta obra? | Sítio no diff `c4b20682b..fdb85b0f5` | Cura ou PAREI |
|---|---|---|---|
| `test_a_BATIDA_chama_a_porta_sem_poder_barrar` | Sim, c3 | O disparo passou a receber `dia_do_evento`, com o dia do turno quando o Resolver o fornece. [app/ponto/registro_batida.py:165] | **PAREI: `test_a_BATIDA_chama_a_porta_sem_poder_barrar` cobra a chamada literal com `timestamp`, o aval manda recalcular pelo dia do turno quando o Resolver materializa a batida.** O C5b exige que entrada e saída após a meia-noite recalculem o mesmo dia. [app/ponto/tests/test_e5_evento_mantem_o_gravado.py:91] [app/ponto/services/veredito_celula.py:388] [app/ponto/tests/test_resolver_passa_na_frente.py:460] | [nao verificado]
| `test_controle_falta_exige_razao_e_identidade_da_dependente` | Sim, c4 | A oferta passou a aceitar pergunta aberta. A fixture deixa a dependente sem absorção e relavra a célula como `furo`, que mantém a pergunta viva pelo C6. [app/colaboradores/services/calendario.py:103] [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:57] [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:94] [app/chamados/juizes.py:1569] | **PAREI: `test_controle_falta_exige_razao_e_identidade_da_dependente` cobra `('nada', None)` para o dia, o aval manda oferecer `Resolver dia` quando há pergunta aberta.** A própria falha fornecida mostra que a razão do marco, `ausencia_aprovada`, passou pela asserção anterior. [app/chamados/tests/test_e4c_f5_volta3_ausencia.py:99] [app/docs/CORTES.md:635] | [nao verificado]
| `test_lote_tem_queries_constantes` | Sim, c4 | A porta plural perdeu o corte que dispensava montar o calendário para dias da competência corrente. A tarefa passou a pagar essa montagem por colaborador. [fdb85b0f5:app/colaboradores/services/calendario.py:140] [app/chamados/services/tarefa_do_dia.py:765] | A porta usa as perguntas já carregadas e consulta C6 e D4 uma vez por carga para a competência corrente. O selo continua comparando os dois totais de consultas. [app/colaboradores/services/calendario.py:125] [app/colaboradores/services/calendario.py:180] [app/chamados/tests/test_e2_tarefa_do_dia.py:938] |
| `test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor` | Sim, c4 | A montagem nova alcança o motor bloqueado pela fixture. A falha vira oferta desconhecida, e o C11 descarta o dia ao ler o envelope `nao_sei`. [app/ponto/tests/test_cxr_tela_le_o_motor.py:397] [app/colaboradores/services/calendario.py:647] [app/colaboradores/services/calendario.py:670] [app/chamados/services/tarefa_do_dia.py:874] [app/escala/services/cadastro_realidade.py:557] | A leitura em lote responde `False` para esse dia da competência corrente com pergunta já respondida. O C11 pode então chegar à leitura da lavra. [app/ponto/tests/test_cxr_tela_le_o_motor.py:367] [app/colaboradores/services/calendario.py:135] [app/escala/services/cadastro_realidade.py:586] |
| `test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor` | Sim, c4 | A mesma oferta desconhecida elimina o dia antes de ler a lavra vazia. [app/ponto/tests/test_cxr_tela_le_o_motor.py:423] [app/escala/services/cadastro_realidade.py:557] | Mesma cura na porta plural. [app/colaboradores/services/calendario.py:180] |
| `test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor` | Sim, c4 | A mesma oferta desconhecida elimina o dia antes de ler a lavra que contém `2026-10-25`. [app/ponto/tests/test_cxr_tela_le_o_motor.py:410] [app/escala/services/cadastro_realidade.py:557] | Mesma cura na porta plural. [app/colaboradores/services/calendario.py:180] |

`py_compile` em memória e Ruff 0.17.4 passaram nos 13 arquivos do diff. A versão 0.16.4 fixada no repositório fica [nao verificado]. Ajustei os dublês para receberem `carga` e registrei na catraca o deslocamento B1 de 270 para 311. Passaram 42 testes sem banco no recorte e 35 na catraca, estes com `SimpleTestCase` substituído por `unittest.TestCase`. [app/requirements.txt:34] [app/chamados/tests/test_e3_degrau_dono_e_porta.py:643] [app/core/tests/test_medida_turno_do_par.py:282] [app/colaboradores/services/calendario.py:311] [nao verificado]

Na checagem local do selo novo, a c5 e o mutante deram uma falha de asserção cada, com zero erros. Ambos publicaram `nao_sei` nos três dias da fixture. A c6 publicou `nada`, `admin/resolver_dia` e `nada`, com uma carga de C6 e uma chamada ao D4. O total de SQL e o resultado dos seis testes da inteira ficam [nao verificado]. O D4 recebe a janela da tarefa e seu ramo A2 ainda tem leitura por colaborador quando precisa apurar um dia sem lavra. [app/chamados/tests/test_e3_r3_c5_sem_banco.py:328] [app/colaboradores/services/calendario.py:151] [app/ponto/status_dia.py:230] [nao verificado]

**Módulos para a sessão.** Os seis selos ocupam quatro módulos. Somar ao `red_c5` o selo novo, a compatibilidade da porta plural e a catraca deslocada. [app/chamados/tests/test_e3_r3_c5_sem_banco.py:281] [app/chamados/tests/test_e3_degrau_dono_e_porta.py:621] [app/core/tests/test_medida_turno_do_par.py:568]

```text
ponto.tests.test_e5_evento_mantem_o_gravado
chamados.tests.test_e4c_f5_volta3_ausencia
chamados.tests.test_e2_tarefa_do_dia
ponto.tests.test_cxr_tela_le_o_motor
ponto.tests.test_resolver_passa_na_frente
chamados.tests.test_o44_tranca_nao_barra_o_toque
chamados.tests.test_e3_r3_c5_sem_banco
chamados.tests.test_e3_degrau_dono_e_porta
core.tests.test_medida_turno_do_par
```

```json
{
  "nome": "resolver_corrente_sem_carga",
  "arquivo": "app/chamados/services/tarefa_do_dia.py",
  "antes": "sem_dono, agora=self.agora, carga=self)",
  "depois": "sem_dono, agora=self.agora)",
  "deve_cair": [
    "chamados.tests.test_e3_r3_c5_sem_banco.R6SemBanco.test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario",
    "chamados.tests.test_e2_tarefa_do_dia.SeloDeterminismoERelogio.test_lote_tem_queries_constantes",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_fora_da_lavra_fica_sem_resposta_e_nao_chama_o_motor",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_lavra_que_cobre_sem_dia_e_lista_vazia_sem_motor",
    "ponto.tests.test_cxr_tela_le_o_motor.C11SemMotorTest.test_MORDE_C11_le_a_lista_lavrada_e_nao_chama_o_motor"
  ]
}
```

```text
RESOLVER-PASSA-NA-FRENTE c6: lê a oferta da competência corrente em lote

OBRA: RESOLVER-PASSA-NA-FRENTE

A tarefa reaproveita as perguntas carregadas e consulta C6 e D4 em lote.
Registra na catraca a linha B1 deslocada no calendário.

LEI-AKITA: origem=app/colaboradores/services/calendario.py:125, testemunha=app/chamados/services/tarefa_do_dia.py:765, RED=app/chamados/tests/test_e3_r3_c5_sem_banco.py:328, quem-mais-le=app/escala/services/cadastro_realidade.py:557, juizes novos=0, padrao=juiz unico
```

## 03/12 14:32 · sessao c8a797278fd9 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: recálculo de outubro pela tela ou por comando é candidato [nao verificado] | exportada: [nao verificado] | proximo: rodar a sonda e cruzar os carimbos por empresa, hora e autor do ato

- **O que os anexos mostram.** Divergiram os hashes de 10/2026 das empresas 2 e 3, com 533 e 124 linhas na sombra. Os três hashes de setembro e o de outubro da empresa 4 bateram. A v11 seleciona `FechamentoMensal` pela empresa **atual** do colaborador e hasheia o grupo. Uma transferência entre empresas pode mudar esse universo sem alterar o carimbo do mensal. A autoria e o delta por linha estão [nao verificado]. `sombra_v10_hash.txt:4–10`, `logs/sombra/ta_apply_v11.py:727–748,764`, `app/colaboradores/views.py:1435–1458`.
- **Escritores a conferir.** O botão **Recalcular** e o comando `recalcular_fechamento --apply` chegam ao mesmo escritor, que carimba `derivado_em` e `atualizado_em`. Restauração e invalidação também podem avançar `atualizado_em`. Aprovação em lote e reabertura individual ou em lote podem mudar o hash com `atualizado_em` parado. Por isso a sonda lê as trilhas também para linhas fora da contagem horária. `app/ponto/views.py:1259–1285`, `app/ponto/management/commands/recalcular_fechamento.py:111–132`, `app/ponto/services/fechamento.py:1238–1262,1287–1291,1445–1476,1517–1522,1752–1758,1795–1804`.
- **09:09 — C7-TELA-ADMIN-ENCERRA, `57796e460`.** O relato registra deploy e aplicação da `chamados/0059`, que adiciona uma coluna à disputa. O caminho indireto a conferir é um fechamento de disputa que retome uma regularização pendente. Se isso criar uma batida cujo fato pertence a outubro, a porta agenda o recálculo de outubro. O disparo em PROD para os pares em questão está [nao verificado]. `app/docs/RELATO.md:216,250,255`, `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:4–18`, `app/chamados/views_disputa_admin.py:63–77`, `app/chamados/signals.py:126–150`, `app/chamados/services/regularizacao_ext.py:71–103,211–226`, `app/ponto/registro_batida.py:170–198`, `app/ponto/services/fechamento.py:1941–1966,1984–1985`.
- **10:00, 12:25 e 12:26 — INVENTARIO-PELA-REGRA.** O relato registra o pouso2 com deploy recusado e revertido em `231a21666`, o pouso3 recusado às 12:25 com `rc=4` e o **pouso4** `a7db5c67a` no ar às 12:26. O relato descreve o delta da obra como testes e documentação. O `git log --since` falhou porque a cópia não tem metadados Git. O diff exato dos pousos e a lista exaustiva de commits da janela estão [nao verificado]. `app/docs/RELATO.md:145–146,241–244,18188`, `app/docs/BACKLOG.md:2290`.
- **Crons na janela.** O candidato indireto com caminho até o mensal é `consumir_eventos_celula`, agendado a cada minuto. Ele lê pendências por `criado_em`, sem corte inferior por competência, e pode fechar disputas, acionando a retomada de regularização descrita acima. `vigia_de_hora --apply`, a cada 10 minutos, alimenta o outbox a partir de hoje e ontem. A recusa automática de ponta pequena do consumidor grava `DecisaoHE`; a porta de **revogação** é que relavra o mensal. `lavrar_he_pendente --apply` pode acionar essa revogação, mas é elo do cartório das 06:27 e, com os argumentos agendados, pega a competência corrente e a anterior elegível, fora de 10/2026 em 03/12. `recalcular_fechamento` está fora do cron. Às 08:30 o Esmeril grava um retrato, e às 08:40 `pautas_do_esmeril` está em dry-run. Execuções efetivas e escritas nos dois pares estão [nao verificado]. `app/config/crons.py:367–368,394,616,640–643,1158–1165,1541–1588`, `app/chamados/reconciliador.py:1407–1410,1482–1512,1575–1591,714–726`, `app/ponto/services/vigia_de_hora.py:22–30,173–185`, `app/ponto/portas/he.py:409–412,542–550`, `app/ponto/management/commands/lavrar_he_pendente.py:21–38`, `app/ponto/services/he_pendente_lavrado.py:184–207,328–344`, `app/ponto/janelas.py:10–33,36–51,60–72`, `app/ponto/services/esmeril_espelho.py:321–355`, `app/ponto/management/commands/pautas_do_esmeril.py:12–22`.
- **Exportada e fechada.** A sonda chama `competencia_entregue` para TXT vigente e `competencia_trancada` para a tranca da empresa. O código registra uma medição anterior sem exportação de outubro em 25/11. Para 03/12, ambos os estados estão [nao verificado] em ambas as empresas. `RecalculoFolha` está [nao verificado] na cópia. A origem disponível em `DiaPago` identifica a lavratura, e a de `DecisaoHE` identifica a origem da decisão. A execução da sonda está [nao verificado]. `app/folha/export.py:661–699`, `app/ponto/services/fechamento.py:37–51,1292–1337,1600–1607`, `app/ponto/models.py:376–383,1309–1336`.

```python
import json
import re
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta

from django.db import connection, transaction
from django.db.models import Count, Max, Q
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import HistoricoVinculo
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.models import Batida, DecisaoHE, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import competencia_trancada

NV = "[nao verificado]"
RECIBO_EM = datetime.fromisoformat("2026-12-03T08:11:00-03:00")
ANO = 2026
PARES = ((2, 10), (3, 10))
FUSO = timezone.get_default_timezone()  # app/config/settings/base.py:94–96
FONTE_HASH = "logs/sombra/ta_apply_v11.py:727–748 (anexo)"
FONTE_TOQUE = "app/ponto/models.py:457–482"
FONTE_LOG = "app/core/models.py:295–307"
ORIGENS_DIA_PAGO = {"recalcular_fechamento_mes", "backfill", "retrato"}


def local(instante):
    return timezone.localtime(instante, FUSO).isoformat() if instante is not None else None


def desde_recibo(instante):
    return instante is not None and instante >= RECIBO_EM


def autor(usuario_id=None, ator=None):
    # app/core/observ.py:22–32,112–127
    dados = {}
    if type(usuario_id) is int:
        dados["usuario_id"] = usuario_id
    if isinstance(ator, str) and re.fullmatch(r"sistema:[a-zA-Z0-9_-]{1,56}", ator):
        dados["ator"] = ator
    return dados or NV


def logs(alvos, *campos):
    return LogAuditoria.objects.filter(
        alvos, criado_em__gte=RECIBO_EM,
    ).order_by("criado_em", "pk").values(
        "pk", "acao", "modelo", "objeto_id", "usuario_id", "ator", "criado_em", *campos,
    )


def dados_do_log(log):
    return dict(
        ato=log["acao"], quando=local(log["criado_em"]), log_id=log["pk"],
        autor_do_ato=autor(log["usuario_id"], log["ator"]), fonte_auditoria=FONTE_LOG,
    )


def delta_regen(depois):
    # app/ponto/portas/regen_exportada.py:77–84,194–214
    if not isinstance(depois, dict):
        return NV
    valores, mudaram = depois.get("campos"), depois.get("campos_que_mudaram")
    if not isinstance(valores, dict) or not isinstance(mudaram, list):
        return NV
    campos_modelo = {campo.name for campo in FechamentoMensal._meta.concrete_fields}
    return {
        campo: valores[campo]
        for campo in mudaram
        if isinstance(campo, str) and campo in campos_modelo and campo in valores
        and (valores[campo] is None or type(valores[campo]) in (int, float))
    }


def trilhas_mensais(emp, mes, por_pk, por_colab, emitir, registrar):
    comp = f"{mes:02d}/{ANO}"
    # app/ponto/views.py:1453–1459,1484–1486
    # app/ponto/portas/regen_exportada.py:204–214; app/folha/views.py:254–264,294–301
    alvos = Q(modelo="FechamentoMensal") & (
        Q(acao="reabrir_fech_colab", objeto_id__in=por_pk)
        | Q(acao="regen_em_exportada", objeto_id__in=por_colab,
            descricao__startswith=f"REGEN-EM-EXPORTADA competencia {comp},")
        | Q(acao="reavaliar_vazios", objeto_id=0,
            descricao__startswith=f"Reavaliacao {comp} empresa {emp}:")
        | Q(acao="aprovacao_por_geracao", objeto_id=0,
            descricao__startswith=f"Competencia {comp} empresa {emp}:")
    )
    alvos |= Q(
        modelo="ExportacaoDominio", acao="export_txt", objeto_id=0,
        valor_depois__empresa=emp, valor_depois__mes=mes, valor_depois__ano=ANO,
    )
    for log in logs(alvos, "descricao", "valor_depois"):
        dados = dados_do_log(log)
        if log["acao"] == "reabrir_fech_colab":
            registrar(por_pk[log["objeto_id"]], fonte="app/ponto/views.py:1484–1486",
                      delta_do_ato={"status": "aberto"}, **dados)
        elif log["acao"] == "regen_em_exportada":
            registrar(por_colab[log["objeto_id"]],
                      fonte="app/ponto/portas/regen_exportada.py:184–214",
                      delta_do_ato=delta_regen(log["valor_depois"]), **dados)
        elif log["acao"] == "reavaliar_vazios":
            fonte = "app/ponto/views.py:1453–1459"
            trecho = re.search(r"\(pks ([0-9,]+)(\.\.\.)?\)\.$", log["descricao"])
            emitir("TRILHA_COMP", fonte=fonte,
                   lista_pks_truncada=bool(trecho[2]) if trecho else NV, **dados)
            if trecho:
                for pk in map(int, trecho[1].split(",")):
                    if pk in por_pk:
                        registrar(por_pk[pk], fonte=fonte, vinculo="pk_listado_no_lote",
                                  delta_do_ato={"status": "aberto"}, **dados)
        else:
            fonte = ("app/folha/views.py:294–301" if log["acao"] == "export_txt"
                     else "app/folha/views.py:254–264")
            emitir("TRILHA_COMP", fonte=fonte, **dados)

    # Reaberturas seguidas de nova tranca podem persistir só na auditoria.
    # app/ponto/services/fechamento.py:1530–1546,1559–1579; app/ponto/views.py:1572–1579
    periodos = PeriodoFechado.objects.filter(empresa_id=emp, mes=mes, ano=ANO)
    for log in logs(Q(
        modelo="PeriodoFechado", acao="editar",
        objeto_id__in=periodos.values("pk"),
        descricao__startswith=f"Reabertura de periodo {comp} empresa {emp} - motivo:",
    )):
        emitir("TRILHA_COMP", periodo_id=log["objeto_id"],
               fonte="app/ponto/views.py:1572–1579", **dados_do_log(log))
    for periodo in periodos.values("pk", "fechado_em", "fechado_por_id",
                                    "reaberto_em", "reaberto_por_id"):
        for ato, campo, usuario, fonte in (
            ("trancar_periodo", "fechado_em", "fechado_por_id",
             "app/ponto/services/fechamento.py:1527–1546"),
            ("reabrir_periodo", "reaberto_em", "reaberto_por_id",
             "app/ponto/services/fechamento.py:1559–1579"),
        ):
            if desde_recibo(periodo[campo]):
                emitir("CARIMBO_PERIODO", ato=ato, periodo_id=periodo["pk"],
                       quando=local(periodo[campo]), autor_do_ato=autor(periodo[usuario]),
                       fonte=fonte)


def trilhas_relacionadas(emp, mes, por_colab, emitir):
    # app/ponto/janelas.py:54–57; app/ponto/services/fechamento.py:1704–1715,1747–1749
    inicio, fim = janela_fechamento(mes, ANO, emp)
    de = timezone.make_aware(datetime.combine(inicio, time.min), FUSO)
    ate = timezone.make_aware(datetime.combine(fim + timedelta(days=1), time.min), FUSO)

    # app/ponto/models.py:16–26,48,82; app/ponto/registro_batida.py:170–198
    batidas = Batida.objects.filter(
        colaborador_id__in=por_colab, timestamp__gte=de, timestamp__lt=ate,
        criado_em__gte=RECIBO_EM,
    ).order_by("pk").values("pk", "colaborador_id", "origem", "criado_em")
    batidas = {linha["pk"]: linha for linha in batidas}
    origens_batida = {valor for valor, _ in Batida.ORIGEM_CHOICES}
    for batida in batidas.values():
        origem = batida["origem"]
        emitir("BATIDA_CRIADA", batida_id=batida["pk"], colaborador_id=batida["colaborador_id"],
               quando=local(batida["criado_em"]), origem=origem if origem in origens_batida else NV,
               fonte="app/ponto/models.py:16–48,82")

    # app/ponto/models.py:1309–1357; app/ponto/portas/he.py:89–99,409–412,448–453
    decisoes = dict(DecisaoHE.objects.filter(
        colaborador_id__in=por_colab, data__range=(inicio, fim),
    ).values_list("pk", "colaborador_id"))
    alvos = Q(
        modelo="Batida", objeto_id__in=batidas, acao__in=("criar", "materializar_batida", "materializar_ancora"),
    ) | Q(
        modelo="DecisaoHE", objeto_id__in=decisoes,
        acao__in=("decidir_he", "recusar_ponta_pequena", "revogar_recusa_do_sistema"),
    )
    origens_he = {DecisaoHE.ORIGEM_ADMIN, DecisaoHE.ORIGEM_SISTEMA}
    for log in logs(alvos, "valor_depois"):
        objeto_id = log["objeto_id"]
        if log["modelo"] == "Batida":
            batida = batidas[objeto_id]
            origem = batida["origem"]
            emitir("TRILHA_BATIDA", batida_id=objeto_id, colaborador_id=batida["colaborador_id"],
                   origem_atual=origem if origem in origens_batida else NV,
                   fontes=["app/chamados/services/materializacao.py:1339–1345",
                           "app/chamados/services/regularizacao_ext.py:91–103"], **dados_do_log(log))
        else:
            depois = log["valor_depois"]
            origem = depois.get("origem") if isinstance(depois, dict) else None
            emitir("TRILHA_HE", decisao_id=objeto_id, colaborador_id=decisoes[objeto_id],
                   origem_do_ato=origem if isinstance(origem, str) and origem in origens_he else NV,
                   fontes=["app/ponto/portas/he.py:89–99,226–250,409–412,448–453,542–550"],
                   **dados_do_log(log))

    # Origem correlata, por colaborador e competência. app/ponto/models.py:376–383
    lavras = DiaPago.objects.filter(
        colaborador_id__in=por_colab, mes=mes, ano=ANO, lavrado_em__gte=RECIBO_EM,
        versao__in=("motor", "oraculo"),
    ).order_by().values("colaborador_id", "versao", "evento_origem").annotate(
        linhas=Count("pk"), ultima=Max("lavrado_em"),
    ).order_by("colaborador_id", "versao", "evento_origem")
    for lavra in lavras:
        origem = lavra["evento_origem"]
        emitir("ORIGEM_DIA_PAGO", colaborador_id=lavra["colaborador_id"], versao=lavra["versao"],
               origem=origem if origem in ORIGENS_DIA_PAGO else NV, linhas=lavra["linhas"],
               ultima_lavra=local(lavra["ultima"]), autor_do_ato=NV,
               fontes=["app/ponto/services/fechamento.py:1292–1337,1381–1383",
                       "app/ponto/services/dia_pago.py:508–575"])

    # Triagem de vínculo dos colaboradores presentes no universo atual.
    # app/colaboradores/views.py:1435–1458; app/colaboradores/models.py:570–584
    mudancas = HistoricoVinculo.objects.filter(
        colaborador_id__in=por_colab, criado_em__gte=RECIBO_EM, motivo="transferencia",
    ).order_by("criado_em", "pk").values("pk", "colaborador_id", "criado_em", "registrado_por_id")
    for mudanca in mudancas:
        emitir("TRILHA_TRANSFERENCIA", historico_id=mudanca["pk"], colaborador_id=mudanca["colaborador_id"],
               quando=local(mudanca["criado_em"]), autor_do_ato=autor(mudanca["registrado_por_id"]),
               mudanca_de_empresa=NV, fonte="app/colaboradores/views.py:1435–1458")


def sondar_competencia(emp, mes):
    comp = f"{mes:02d}/{ANO}"

    def emitir(tag, **dados):
        print(tag, json.dumps(dict(empresa_id=emp, comp=comp, **dados),
                              ensure_ascii=False, sort_keys=True), flush=True)

    # Queryset literal de logs/sombra/ta_apply_v11.py:729–731 (anexo).
    qs = FechamentoMensal.objects.filter(
        colaborador__empresa_id=emp, mes=mes, ano=2026,
    )
    linhas = list(qs.order_by("-atualizado_em", "-pk").values(
        "pk", "colaborador_id", "atualizado_em", "criado_em", "previsto_em",
        "derivado_em", "aprovado_em", "aprovado_por_id",
    ))
    por_pk = {linha["pk"]: linha for linha in linhas}
    por_colab = {linha["colaborador_id"]: linha for linha in linhas}
    tocadas = [linha for linha in linhas if desde_recibo(linha["atualizado_em"])]
    horas = Counter(
        timezone.localtime(linha["atualizado_em"], FUSO)
        .replace(minute=0, second=0, microsecond=0).isoformat()
        for linha in tocadas
    )

    entregue = competencia_entregue(emp, mes, ANO)
    fechada = competencia_trancada(emp, mes, ANO)
    emitir("COMP", recibo_em=local(RECIBO_EM), universo_hash=len(linhas),
           linhas_com_toque=len(tocadas), exportada="sim" if entregue else "nao",
           fechada="sim" if fechada else "nao", recalculo_folha=NV,
           fontes=[FONTE_HASH, FONTE_TOQUE, "app/folha/export.py:661–699",
                   "app/ponto/services/fechamento.py:1600–1607"])
    for hora, total in sorted(horas.items()):
        emitir("HORA", hora_local=hora, linhas=total, campo="atualizado_em", fonte=FONTE_TOQUE)

    trilhas = defaultdict(list)

    def registrar(linha, **dados):
        trilhas[linha["pk"]].append(dados)
        emitir("TRILHA_LINHA", fechamento_id=linha["pk"],
               colaborador_id=linha["colaborador_id"], **dados)

    trilhas_mensais(emp, mes, por_pk, por_colab, emitir, registrar)
    trilhas_relacionadas(emp, mes, por_colab, emitir)
    for linha in linhas:
        if desde_recibo(linha["aprovado_em"]):
            registrar(linha, ato="aprovacao_carimbada", quando=local(linha["aprovado_em"]),
                      autor_do_ato=autor(linha["aprovado_por_id"]),
                      delta_do_ato={"status": "aprovado"},
                      fonte="app/ponto/services/fechamento.py:1445–1463")
    for linha in tocadas:
        emitir("RECENTE", fechamento_id=linha["pk"], colaborador_id=linha["colaborador_id"],
               atualizado_em=local(linha["atualizado_em"]),
               carimbos_atuais={campo: local(linha[campo])
                                for campo in ("criado_em", "previsto_em", "derivado_em")},
               trilhas_do_ato=sorted(trilhas[linha["pk"]], key=lambda ato: ato["quando"],
                                    reverse=True) or NV,
               autor_do_ultimo_toque=NV, delta_contra_recibo=NV, fonte=FONTE_TOQUE)


def sondar():
    # Host do shell de PROD em app/docs/RELATO.md:288.
    # Host do leitor dedicado em bin/sonda_leitura.sh:38–46,93–97.
    if connection.vendor != "postgresql" or connection.settings_dict["HOST"] not in {"db", "saas_db"}:
        raise RuntimeError("A sonda exige PostgreSQL no host db ou saas_db.")
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige transação própria de leitura.")

    with timezone.override(FUSO), schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("saas_hasner", "juliani"):
                raise RuntimeError("A sonda exige o banco saas_hasner e o schema juliani.")
        for emp, mes in PARES:
            sondar_competencia(emp, mes)


sondar()
```

## 03/12 14:25 · sessao 3b3702a77a7e · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO — Os oito casos da O280 agora cobram a jornada líquida da L-031. `py_compile` e Ruff 0.17.4 passaram nos dez módulos do recorte. Suíte na pista, RED-CERTO e Ruff 0.16.4 [nao verificado]. [r.md:1](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:1) · [requirements.txt:34](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/requirements.txt:34) [nao verificado]

Cada expectativa cita a L-031 e o cadastro `intervalo_indenizavel=False`. As fixtures COM e D12 têm pausa de 12:00 a 13:00. Nos dois casos I26, o líquido também determina o teto de atraso pela L-093. [Fixtures:1162](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:1162) · [Cadastro:108](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/escala/models.py:108) · [L-031](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/docs/LEIS.md:79) · [L-093](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/docs/LEIS.md:111)

| Caso | Arquivo:linha | Conta pela L-031 em minutos | Antigo → novo |
|---|---|---|---|
| O280 A15 | [test_o280_bateria_da_lei.py:2568](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2568) | Span 1.439 − pausa 60 = líquido 1.379 | `trab` 1.439 → 1.379 |
| O280 A7 | [test_o280_bateria_da_lei.py:2372](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2372) | Span 1.560 − pausa 60 = líquido 1.500 | `trab` 1.560 → 1.500 |
| O280 A9 | [test_o280_bateria_da_lei.py:2418](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:2418) | Span 900 − pausa 60 = líquido 840 | `trab` 900 → 840 |
| O280 v3_A9 | [test_o280_bateria_da_lei.py:4882](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4882) | Span 900 − pausa 60 = líquido 840 | `trab` 900 → 840 |
| O280 v3_A_a_resposta A7 | [test_o280_bateria_da_lei.py:4759](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4759) | Span 1.560 − pausa 60 = líquido 1.500 | `trab` 1.560 → 1.500 |
| O280 v3_A_a_resposta A15 | [test_o280_bateria_da_lei.py:4779](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:4779) | Span 1.439 − pausa 60 = líquido 1.379 | `trab` 1.439 → 1.379 |
| I26-E2 | [test_o280_bateria_da_lei.py:5882](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:5882) | Span 630 − pausa 60 = líquido 570. Teto 660 − 570 = 90 | `trab` 630 → 570, `atraso` 30 → 90 |
| I26-E5 | [test_o280_bateria_da_lei.py:5908](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/ponto/tests/test_o280_bateria_da_lei.py:5908) | Span 540 − pausa 60 = líquido 480. Teto 660 − 480 = 180 | `trab` 540 → 480, `atraso` 120 → 180 |

O comando exato para a sessão está em [r.md:21](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:21). Cada substituição abaixo corresponde a um trecho único e compila em memória. As falhas esperadas são 60 minutos de indenização com `False`, zero com `True` após remover a guarda, e 360 em vez de 420 minutos de adicional noturno ao usar a janela contratual. [r.md:24](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-114642/app/r.md:24)

```json
[
  {
    "nome": "sempre_indenizavel",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "                or vinculo.tipo_escala.intervalo_indenizavel\n",
    "depois": "                or vinculo.tipo_escala.intervalo_indenizavel or True\n",
    "deve_cair": [
      "ponto.tests.test_he_intra_dobrada.HeIntraDobradaTest.test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia"
    ]
  },
  {
    "nome": "sem_guarda_da_flag",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "                or vinculo.tipo_escala.intervalo_indenizavel\n",
    "depois": "",
    "deve_cair": [
      "ponto.tests.test_he_intra_dobrada.HeIntraDobradaTest.test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia",
      "ponto.tests.test_e3_metade_intervalo_cadastrado.MetadeIntervaloCadastradoTest.test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel"
    ]
  },
  {
    "nome": "an_pela_janela_contratual",
    "arquivo": "app/ponto/motor_calculo_v2.py",
    "antes": "        self._escrever_noturnas(periodo, e, s, intervalos)\n        # Hora extra — acima da jornada contratual\n",
    "depois": "        self._escrever_noturnas(periodo, e, s, janelas if pre_assinalado is not None else intervalos)\n        # Hora extra — acima da jornada contratual\n",
    "deve_cair": [
      "ponto.tests.test_noturno_desconta_intervalo.NoturnoDescontaIntervalo.test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno"
    ]
  }
]
```

```text
INTERVALO c3: cobrar a jornada líquida da L-031 na O280

OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Descontar nas oito expectativas a pausa pré-assinalada do cadastro e
recalcular o teto da L-093 nos dois casos de pontualidade.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel + test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno + oito casos O280 em app/r.md, quem-mais-le=motor (total:363, dobra:1937, limite de HE:1960) + DiaPago (app/ponto/services/dia_pago.py:203) + exportação (app/folha/porta_export.py:550) + calculador (app/ponto/calculador/periodo.py:741) + espelho/PDF (app/relatorios/pdf_espelho.py:850), juizes novos=0, padrao=celula soberana
```

## 03/12 14:24 · sessao 1f78be36818c · FIO-DUP · construtor · origem=Code

RESUMO — Os dois fechos FIO-DUP passam `ato=<ch>.reconciliar`. A guarda da conversa continua dentro da transação do fecho, e a guarda do modelo segue restrita ao pai de `disputa_supervisao`. [cartorio.py:1720](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1720) · [cartorio.py:1736](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1736) · [fecho_runtime.py:168](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:168) · [models.py:734](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:734)

O wrapper recebe a guarda que o cartório já usava e a executa antes do ato, sob a mesma trava. Atualizei o texto das chamadas S37 e S38 no manifesto E4B para que o selo encontre os mesmos dois sítios. [cartorio.py:1690](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1690) · [fecho_runtime.py:147](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:147) · [e4b_c12_sitios.json:294](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_sitios.json:294)

| Item | Sítio | RED | rc |
|---|---|---|---|
| Catraca O168 | [test_o168_fechadores_fora_do_gate.py:171](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171) | A cópia pré-cura acusa dois fechos fora do gate. Cada mutante que remove um `ato` acusa um. | Pré-cura `1`, mutantes `1`, c8 `0` em 9 testes com `unittest.TestCase` no lugar de `SimpleTestCase` | [nao verificado]
| Autorização do ato | [test_e4b_c12_memoria.py:36](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_memoria.py:36) | A cópia pré-cura rejeita o argumento `autorizar_ato`. Com o mutante, o gate executa apesar da recusa e o teste acusa `True is not False`. | Pré-cura `1`, mutante `1`, c8 `0` | [nao verificado]
| Selos E4B | [test_e4b_c12_selo.py:21](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:21) · [test_e4b_c12_base_sitio_mudou.py:19](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19) | Identidade dos sítios na árvore atual e na base congelada. | `0`, 26 testes com o módulo em memória | [nao verificado]
| OS6 e selo D2 | [test_os6_turno_aberto_saida.py:90](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) · [test_dst_l2_jz1_rejeita_justificativa.py:414](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:414) | Regressões existentes de saída e dos fechos nomeados. | `0`, 8 testes OS6 e 3 do selo D2 executado em isolamento | [nao verificado]
| Preservação da conversa na origem | [test_fechar3_troca_escala_gate.py:436](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:436) · [test_fechar3_troca_escala_gate.py:475](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:475) | Os dois REDs da c7 dependem de banco. | [nao verificado] |
| Demais módulos com banco | [test_laco_hx_x_bug31.py:45](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:45) · [test_fio_disputa_resolvido.py:22](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:22) · [test_selo_chokepoint_escrita.py:322](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_selo_chokepoint_escrita.py:322) | Execução pendente na pista. | [nao verificado] |
| `py_compile` e Ruff | [fecho_runtime.py:153](/home/ronald/wt-codex-fio-dup-103832/app/chamados/services/fecho_runtime.py:153) · [cartorio.py:1720](/home/ronald/wt-codex-fio-dup-103832/app/ponto/services/cartorio.py:1720) · [test_e4b_c12_memoria.py:36](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_memoria.py:36) | Compilação em memória e lint nos três arquivos Python alterados. | `0` nos dois com Ruff local `0.17.4`. A versão fixada `0.16.4` fica [nao verificado]. [requirements.txt:34](/home/ronald/wt-codex-fio-dup-103832/app/requirements.txt:34) |

Certificação pelo Code e parecer do opus verificador [nao verificado].

```json
[
  {
    "nome": "tirar_ato_fio_dup",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "transicionar_com_pauta(x, 'resolvido', None, ato=x.reconciliar,\n                                              autorizar_ato=_liberar_fecho_fio_dup)",
    "depois": "transicionar_com_pauta(x, 'resolvido', None,\n                                              autorizar_ato=_liberar_fecho_fio_dup)",
    "deve_cair": [
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171",
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221"
    ]
  },
  {
    "nome": "tirar_ato_fio_dup_c8",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "transicionar_com_pauta(y, 'resolvido', None, ato=y.reconciliar,\n                                                               autorizar_ato=_liberar_fecho_fio_dup)",
    "depois": "transicionar_com_pauta(y, 'resolvido', None,\n                                                               autorizar_ato=_liberar_fecho_fio_dup)",
    "deve_cair": [
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171",
      "app/chamados/tests/test_o168_fechadores_fora_do_gate.py:221"
    ]
  },
  {
    "nome": "ignorar_autorizacao_do_ato",
    "arquivo": "app/chamados/services/fecho_runtime.py",
    "antes": "ato = partial(_executar_ato_autorizado, chamado, autorizar_ato, ato)",
    "depois": "pass",
    "deve_cair": [
      "app/chamados/tests/test_e4b_c12_memoria.py:36"
    ]
  }
]
```

```text
FIO-DUP c8: passar os dois fechos do cartório por reconciliar

OBRA: FIO-DUP

Passa os atos de FIO-DUP e FIO-DUP-C8 por reconciliar e avalia
a guarda do cartório dentro da transação do ato.
Atualiza o texto dos sítios S37 e S38 no manifesto E4B.

LEI-AKITA: origem=app/ponto/services/cartorio.py:1690, testemunha=app/chamados/tests/test_o168_fechadores_fora_do_gate.py:171, RED=app/chamados/tests/test_e4b_c12_memoria.py:36, quem-mais-le=app/chamados/models.py:734, juizes novos=0, padrao=juiz unico
```

## 03/12 14:18 · sessao f52f6a310650 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO — Dos 37 FAIL do anexo, classifiquei 2 como R, 27 como F e 0 como L. Oito ficaram para decisão da sessão. A catraca passou com 35 testes (`rc=0`). O verde dos módulos Django segue [nao verificado]. `docs/LEIS.md:79`, `escala/models.py:108`, `core/tests/test_medida_turno_do_par.py:566`

No 12x36 e no comercial, o adicional noturno do motor voltou a usar a pausa batida. A pausa pré-assinalada continua entrando no desconto contratual e no carimbo da jornada líquida. O `DiaPago` da versão `motor` recebe o adicional do período. A releitura v3 usa o carimbo para recalcular o noturno, e a equivalência entre as duas leituras segue [nao verificado]. `ponto/motor_calculo_v2.py:3011`, `ponto/motor_calculo_v2.py:3488`, `ponto/services/dia_pago.py:203`, `ponto/calculador/periodo.py:741`

**Triagem dos 37 blocos.** `—` indica caso fora de R/F/L, com a asserção preservada. `NV` significa `[nao verificado]` para o `rc` do módulo Django. Em F, `True` é declarado na fixture e a asserção original é preservada. `docs/LEIS.md:79`, `escala/models.py:108`

| Teste | Classe R/F/L | Regra citada | Mudança ou decisão da sessão | rc | [nao verificado]
|---|---|---|---|---|
| DiaPago `MORDE_intra_e_HE` | F | O dia sem batida «tem intra indenizada» em `ponto/tests/test_dia_pago_soma.py:170` | `DP-12x36=True` | NV |
| Feriado `B1_o_dia_em_dobra` | F | O dia paga 480 de HE100 e 60 de intra em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:203` | `COM=True` | NV |
| Feriado `CONTROLE_o_mesmo_dia` | F | Controle da mesma geometria sem feriado, com 60 de intra em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:192` | `COM=True` | NV |
| Feriado `SEM_PAUSA_noturna_da_dobra` | F | «S 60 → 420», saindo dos diurnos, em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:185` | `COM=True` | NV |
| Noturno `sem_intervalo_batido_conta_janela_cheia` | F | «Intra suprimida/indenizada» em `ponto/tests/test_noturno_desconta_intervalo.py:61` | `NI_1236=True` | NV |
| Troca `G03_substituto` | R | «AN igual ao do mesmo turno sem troca» em `ponto/tests/test_o10b_editar_dia_troca.py:186` | Corrigida a entrada do cálculo de AN no motor | NV |
| O280 `B_O273` | F | L-097 com «60 suprimidos e indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:2696` | `D12=True` | NV |
| O280 `FC4` | F | Feriado sem dobra, com intra de 60, em `ponto/tests/test_o280_bateria_da_lei.py:6293` | `D12=True` | NV |
| O280 `FC5` | F | Dia comum, «os 60 são a intra», em `ponto/tests/test_o280_bateria_da_lei.py:6299` | `COM=True` | NV |
| O280 `FC6` | F | Controle do mesmo suprimido, com 120 de excesso, em `ponto/tests/test_o280_bateria_da_lei.py:6298` | `COM=True` | NV |
| O280 `FN1` | F | 60 suprimidos saem dos diurnos da dobra em `ponto/tests/test_o280_bateria_da_lei.py:6207` | `N12=True` | NV |
| O280 `FS1` | F | «540 trabalhados, 60 indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:6157` | `COM=True` | NV |
| O280 `FS3` | F | Dobra de 720 menos 60 de intra no cenário indenizado em `ponto/tests/test_o280_bateria_da_lei.py:6136` e `:6173` | `D12=True` | NV |
| O280 `FS5` | F | 60 suprimidos saem dos diurnos em `ponto/tests/test_o280_bateria_da_lei.py:6198` | `N12=True` | NV |
| O280 `A15` | — | Envelope de 26 h, com asserção de 1.439 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2556` | Para provar o fecho, o teste deve cobrar o span bruto ou o trabalhado líquido da L-031? | NV |
| O280 `A6` | F | «60 suprimidos indenizados» em `ponto/tests/test_o280_bateria_da_lei.py:2277` | `D12=True` | NV |
| O280 `A6b` | F | «60 min de intervalo suprimido indenizado» em `ponto/tests/test_o280_bateria_da_lei.py:2347` | `COM=True` | NV |
| O280 `A7` | — | Borda de 26 h e asserção de 1.560 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2360` | A borda deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `A9` | — | L-073 e testemunha do par futuro com 900 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:2397` | A testemunha do futuro deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A6_e_A6b`, A6 | F | 60 suprimidos indenizados com excesso real em `ponto/tests/test_o280_bateria_da_lei.py:3939` | `D12=True` | NV |
| O280 `v3_A6_e_A6b`, A6b | F | «Mínimo 60, gozado 0 → 60» em `ponto/tests/test_o280_bateria_da_lei.py:3940` | `COM=True` | NV |
| O280 `v3_A9` | — | Mesmo total da testemunha do futuro em `ponto/tests/test_o280_bateria_da_lei.py:4866` | O v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A_a_resposta`, A6 | F | Cenário dos «60 suprimidos indenizados» reaplicado à releitura em `ponto/tests/test_o280_bateria_da_lei.py:2277` e `:4749` | `D12=True` no subcaso | NV |
| O280 `v3_A_a_resposta`, A6b | F | Cenário dos «60 min de intervalo suprimido indenizado» em `ponto/tests/test_o280_bateria_da_lei.py:2347` e `:4752` | `COM=True` no subcaso | NV |
| O280 `v3_A_a_resposta`, A7 | — | Releitura da borda com 1.560 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:4755` | A borda em v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `v3_A_a_resposta`, A15 | — | Releitura do envelope com 1.439 trabalhados em `ponto/tests/test_o280_bateria_da_lei.py:4774` | O caso em v3 deve cobrar o span bruto ou o trabalhado líquido? | NV |
| O280 `I26-E2` | — | L-084/L-093 fixam o teto como `660 − 630` em `ponto/tests/test_o280_bateria_da_lei.py:5874` | O teto deve usar o realizado líquido da L-031 ou o cenário deve declarar `D12=True`? | NV |
| O280 `I26-E5` | — | L-084/L-093, controle com janela cadastrada e teto `660 − 540` em `ponto/tests/test_o280_bateria_da_lei.py:5892` e `:5902` | O controle deve usar o realizado líquido ou declarar `D12=True`? | NV |
| O280 `v3_B_P4b` | F | Um só turno, com «60 min suprimidos e indenizados», em `ponto/tests/test_o280_bateria_da_lei.py:5403` | `D12=True` | NV |
| O287 `B17`, rubricas | F | L-090/L-085 e «o intervalo não gozado se indeniza» em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:267` | `N12=True` | NV |
| O287 `B17`, soma das competências | F | L-090 conserva o total do mesmo turno indenizado em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:269` | Mesma fixture de B17 | NV |
| O287 `B21`, rubricas | F | Mesmo turno de B17 com 60 de intra, em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:281` | `N12=True` | NV |
| O287 `B21`, soma de trabalho e abono | F | Uma jornada paga no mesmo cenário de B21 em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:315` | Mesma fixture de B21 | NV |
| O287 `caso_a_caso`, B19 | F | L-084 e 60 de intervalo não gozado indenizados em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:201` | `N12=True` | NV |
| O287 `caso_a_caso`, B22 | F | R3/L-115 e par fechado com «intervalo indenizado» em `ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209` | `N12=True` | NV |
| V3 dobra `MORDE_gemeos_sem_pausa` | F | A dobra retira 60 suprimidos em `ponto/tests/test_v3_dobra_split_noturno_porta.py:88` | `N6=True` | NV |
| Core `CATRACA_linhas_reais_congeladas` | R | Registro das ocorrências A1/B1 e nomeadas em `core/tests/test_medida_turno_do_par.py:25` | Atualizados 11 endereços do motor em `core/tests/test_medida_turno_do_par.py:254` | **0** |

**RED e mutantes.** As sondas em memória, com a aritmética do motor da cópia, deram `rc=1` em `edf254f7d` e `rc=0` com a cura para as verificações correspondentes aos dois RED da c1. O mutante que força sempre o caminho indenizável morreu no caso `False`. O mutante que remove a guarda da flag e pré-assinala também com `True` morreu no caso `True`. O mutante que volta a alimentar o AN com a janela contratual morreu com **360 contra 420 minutos**, a mesma falha observada na c1 pela sonda do novo RED. `ponto/tests/test_he_intra_dobrada.py:78`, `ponto/tests/test_e3_metade_intervalo_cadastrado.py:152`, `ponto/tests/test_noturno_desconta_intervalo.py:66`, `ponto/motor_calculo_v2.py:2058`

A execução integral de `red_c1`, `red_c1b`, dos módulos afetados e dos vizinhos está **[nao verificado]**. O Python disponível retornou `ModuleNotFoundError` para `django.test`, e a configuração da suíte aponta para PostgreSQL. `requirements.txt:13`, `config/settings/ci.py:6`

```text
INTERVALO c2: preservar o adicional noturno na pausa pré-assinalada

OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Manter a pausa contratual no cálculo da jornada líquida e usar a pausa batida
no adicional noturno do motor. Declarar a flag nas fixtures indenizáveis
e registrar os endereços deslocados da catraca.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel + test_RED_L031_pausa_pre_assinalada_nao_reduz_adicional_noturno, quem-mais-le=motor (total:363, dobra:1937, limite de HE:1960) + DiaPago (app/ponto/services/dia_pago.py:203) + exportação (app/folha/porta_export.py:550) + calculador (app/ponto/calculador/periodo.py:741) + espelho/PDF (app/relatorios/pdf_espelho.py:850), juizes novos=0, padrao=celula soberana
```

## 03/12 14:11 · sessao 88c45fd59b87 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A guarda de correção está na D1. Ela devolve `correcao_indisponivel` antes da trava e repete a leitura sob a trava. O botão usa o predicado exposto pela porta, e WEB e API traduzem o estado em toast e JSON. [app/chamados/models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) [app/chamados/models.py:2546](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2546) [app/chamados/models.py:2568](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2568) [app/chamados/views.py:1320](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1320) [app/api/views.py:2689](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2689)

A API sem `chamado_id` passa `None` à D1, que procura um cartão vinculado elegível. A chamada interna que omite o argumento preserva a correção de disputa sem cartão. A comparação AST confirmou que a âncora da lista da c19 segue igual. [app/api/views.py:2706](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2706) [app/chamados/models.py:2475](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2475) [app/chamados/services/fio.py:97](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:97) [app/api/views.py:1015](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1015)

| item | sítio | RED e mutante | rc sem cura / com cura / mutante |
| --- | --- | --- | --- |
| D1 direta, antes da trava | [cartao_misto.py:455](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:455) | A c19 reabre. Apagar a recusa barata faz a porta chegar à trava. | `1 / 0 / 1` |
| D1 sob a trava | [cartao_misto.py:469](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:469) | A pergunta da outra disputa volta a pender antes da trava. Apagar a releitura permite a reabertura. | `1 / 0 / 1` |
| POST WEB | [cartao_misto.py:432](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:432) | O teste exige o mesmo erro da API, resposta e contador intactos e uma chamada à D1. Restaurar a pré-guarda WEB deixa a chamada em zero. | `1 / 0 / 1` | [nao verificado]
| POST API, com e sem ID | [cartao_misto.py:409](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409) | A c19 recusa antes da D1. Restaurar a pré-guarda REST volta a deixar a chamada em zero nos dois pedidos. | `1 / 0 / 1` |
| Botão | [cartao_misto.py:488](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:488) | Repor a expressão copiada no fio deixa o botão disponível quando o predicado da D1 devolve `False`. | `1 / 0 / 1` |
| Selo AST das cascas | [test_porta_disputa_ciclo.py:216](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:216) | O selo acusa as duas pré-guardas da c19. Reintroduzir a consulta antes da D1 em cada casca, separadamente, derruba o selo. | `1 / 0 / 1` em cada casca |
| Vocabulário da D1 | [test_porta_disputa_ciclo.py:247](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:247) | Trocar `correcao_indisponivel` pelo estado anterior nos dois retornos faz o literal novo faltar no selo. | `1 / 0 / 1` |

Os rc do selo AST foram medidos sobre o código-fonte. Os rc comportamentais foram medidos em memória com dublês de ORM, HTTP e trava. Execução da suíte Django com banco e certificação pelo Code e Opus [nao verificado]. [nao verificado]

**Quem-mais-lê (`git grep -n`)**

- `reabrir_por_colab` — os dois POSTs. [app/chamados/views.py:1320](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1320) [app/api/views.py:2689](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2689)
- `pode_solicitar_correcao` — o serializador da API, o montador do fio e o template WEB. [app/api/views.py:1162](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1162) [app/chamados/services/fio.py:526](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:526) [app/templates/chamados/partials/_card_atendimento.html:199](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/templates/chamados/partials/_card_atendimento.html:199)
- `aguarda_o_colaborador` — o predicado da D1, `todas_respondidas` no fio e o relatório de disputas. [app/chamados/models.py:2473](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2473) [app/chamados/services/fio.py:527](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:527) [app/chamados/relatorios_disputa.py:28](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/relatorios_disputa.py:28)

```text
OBRA: E4C-F5-82-FALTA
Aplica a guarda de correção do cartão na porta D1

LEI-AKITA: origem=app/chamados/models.py::DisputaSupervisao.reabrir_por_colab, testemunha=app/chamados/services/fio.py::aguarda_o_colaborador, RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409 e app/chamados/tests/test_porta_disputa_ciclo.py:216 (rc 1/0/1 em memória), quem-mais-le=app/chamados/views.py:1320 + app/api/views.py:2689 + app/api/views.py:1162 + app/chamados/services/fio.py:526 + app/chamados/relatorios_disputa.py:28 + app/templates/chamados/partials/_card_atendimento.html:199, juizes novos=0, padrao=Policy Enforcement Point

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 13:54 · sessao 2ba1e3385b13 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — Atualizei duas linhas de `LINHAS_REGISTRADAS`. O módulo passou sem banco com **35 testes, rc=0**. [Registro](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:282) [Comando documentado](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]

A comparação da c4 com o commit pai `e3bed7c8` encontrou os mesmos sítios A1, B1 e nomeados. As duas expressões registradas são idênticas às do pai. [Censo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/medida_turno_do_par.py:392)

| Chave | Linha antes | Linha depois | Por que mudou |
|---|---:|---:|---|
| `colaboradores/services/calendario.py::contexto_calendario` · B1 | 273 | [270](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:270) | O hunk de `resolver_dia_oferecido_nas_datas` encurtou em três linhas o trecho acima da ocorrência. [Hunk da c4](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:140) |
| `ponto/janelas.py::competencia_fechada` · B1 | 120 | [84](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/janelas.py:84) | O hunk no topo removeu 36 linhas com `recorte_do_resolver`, `trechos_do_resolver` e seus imports. [Hunk da c4](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/janelas.py:7) |

**RED e mutante.** Antes da edição, o mesmo comando retornou `rc=1` com falha apenas na igualdade de `LINHAS_REGISTRADAS`. O mutante restaurou em memória `[273]` e `[120]` nas duas entradas. O teste focal retornou `rc=1` pela mesma asserção, pois o censo mediu `[270]` e `[84]`. [Asserção](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

**Comando executado em `app/`**

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B - <<'PY'
import pathlib
import types
import unittest

path = pathlib.Path('core/tests/test_medida_turno_do_par.py').resolve()
suite = types.ModuleType('suite_turno') [nao verificado]
suite.__file__ = str(path) [nao verificado]
source = path.read_text().replace('from django.test import SimpleTestCase',
                                  'from unittest import TestCase as SimpleTestCase')
exec(compile(source, str(path), 'exec'), suite.__dict__) [nao verificado]
unittest.main(module=suite, verbosity=1) [nao verificado]
PY
```

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Atualiza na catraca as duas linhas B1 deslocadas pela c4.

LEI-AKITA: origem=app/core/tests/test_medida_turno_do_par.py, testemunha=app/core/tests/test_medida_turno_do_par.py:569, RED=red_c4 GREEN 1 falha da catraca, quem-mais-le=app/chamados/tests/e3_r3_c12_verificar.py:78 e app/chamados/tests/e3_pos_suite_sem_banco.py:23, juizes novos=0, padrao=n/a (instrumento).
```

_9941 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
