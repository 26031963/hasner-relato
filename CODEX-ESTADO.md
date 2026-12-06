# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 14:05** · publicado em **06/12/2026 14:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 14:05 · sessao e4378fbcffb3 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher os CASOS e comparar as rubricas com apenas a regra isolada na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-008 `app/docs/LEIS.md:66`, L-085 `app/docs/LEIS.md:117`, L-092 `app/docs/LEIS.md:125`, L-097 `app/docs/LEIS.md:115`, L-099 `app/docs/LEIS.md:122`, L-113 `app/docs/LEIS.md:155`, RAMO2-LEI-A `app/docs/CORTES.md:657`, CINCO `app/docs/PROMPTS.md:3462`, HERANCA-PELO-CINCO `app/docs/PROMPTS.md:3579` e DINHEIRO `.claude/skills/dinheiro-e-exportacao/SKILL.md:15`.

A cópia já contém a decisão da D1. O `RELATO` registra delta de código de produção zero para a D1 e situa o pouso da herança na RAMO2. A lista de PKs e rubricas que mudam **por esta regra** continua `[nao verificado]`. O delta fornecido compara duas árvores inteiras e seu script só imprime totais mensais. A correspondência entre a cópia sem `.git` e o hash informado também fica `[nao verificado]`. `app/docs/RELATO.md:424`, `app/docs/RELATO.md:437`, `app/docs/RELATO.md:21646`, `delta_c4/script.py:40`, `delta_c4/script.py:57`

## Funções reais na cópia

- **Dia da jornada.** `MotorBase.calcular_mes` começa pelo dia do juiz do turno, mede o vão desde a saída do par anterior e decide entre virada de vínculo, cobertura e herança. A atribuição por herança é `data_jornada = _prev_dj`. O dia resolvido segue para `calcular_periodo`, para a guarda L-097 e para o mapa `ResultadoMes.dia_da_jornada`. `_dia_do_turno_do_par` consulta a geometria do turno e fornece o caminho do cálculo avulso. A comparação do motor é `<= 6`, incluindo 360 minutos exatos. O aval pede `< 6` e a borda exata tem ticket próprio. `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2660`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2741`, `app/ponto/motor_calculo_v2.py:3011`, `app/docs/TICKETS.md:1206`
- **Folga comum e zero HE100-feriado.** O mesmo laço julga a folga em `data_jornada`, via `EscalaColaborador.eh_dia_trabalho` ou pelo fallback `_folga_pelo_dia_previsto`, e registra a resposta em `_folga_do_par`. `_dia_sem_previsto_fora_da_janela` usa **D** para a dispensa de autorização por feriado. Quando incide o bloqueio da folga comum, zera o par e publica a pendência em D. A classificação em dinheiro de `periodos_ft` passa por `particionar_ft` e `rubrica_da_folga`, que leem a jornada publicada e o calendário aplicável. Assim, D comum tem zero HE100-feriado mesmo quando uma autorização permite pagar a folga. O teste integrado exige zero HE100-feriado e duas pendências de 240 min em D no caso sem autorização. `app/ponto/motor_calculo_v2.py:2729`, `app/escala/models.py:1080`, `app/ponto/motor_calculo_v2.py:1620`, `app/ponto/motor_calculo_v2.py:1651`, `app/ponto/motor_calculo_v2.py:1674`, `app/ponto/calculador/regras.py:370`, `app/ponto/calculador/regras.py:398`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

## SCRIPT

A sonda chama o fechamento real em memória, com as janelas de cada empresa e todas as empresas do tenant `juliani`. Observa a atribuição no laço da fatia mensal e conta pares fechados cuja data **muda** pelo ramo do vão `< 6 h`. Uma entrada que já veio atribuída a D pela geometria fica fora desse recorte. A apuração auxiliar de órfãos usa a data civil na soma mensal e fica fora do censo de jornadas publicadas pela fatia. `app/ponto/services/fechamento.py:412`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:961`, `app/ponto/services/fechamento.py:1035`, `app/ponto/motor_calculo_v2.py:2663`, `app/ponto/motor_calculo_v2.py:2691`

`minutos` soma o `minutos_trabalhados` dos pares herdados imediatamente antes da guarda de dia sem previsto. Assim, uma cauda bloqueada pode aparecer no censo com seus minutos apurados no par. `d_folga=1` exige a folga que o motor registrou em D e D fora do calendário de feriados do próprio motor. `app/ponto/motor_calculo_v2.py:1076`, `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2741`

Validei em memória a sintaxe e os três pontos observados. A execução na sombra e a saída `CASO` ficam `[nao verificado]`. O Python abaixo é compatível com a entrada do wrapper. O wrapper em si regrava o env do leitor, cria e apaga um temporário e acrescenta trilha, operações incompatíveis com a restrição de arquivos desta leitura. `bin/sonda_leitura.sh:132`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:239`, `bin/sonda_leitura.sh:248`

```python
import logging
import sys
from datetime import timedelta
from inspect import getsourcelines
from math import fsum

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido
from ponto.services import fechamento

motor_base = MotorBase.calcular_mes
overrides = (
    MotorComercial.calcular_mes.__code__,
    MotorTurnoPartido.calcular_mes.__code__,
)
fatia = fechamento.apurar_por_fatia.__code__
mensal = fechamento.recalcular_fechamento_mes.__code__
inicio_par, atribui_heranca, antes_guarda = 2661, 2691, 2745
um_dia = timedelta(days=1)


def observar_passada(casos):
    def selecionar(frame, evento, _retorno):
        if evento != "call" or frame.f_code is not motor_base.__code__:
            return None
        chamador = frame.f_back
        while chamador is not None and chamador.f_code in overrides:
            chamador = chamador.f_back
        if (chamador is None or chamador.f_code is not fatia
                or chamador.f_back is None or chamador.f_back.f_code is not mensal):
            return None

        herdou = False

        def observar(frame, evento, _retorno):
            nonlocal herdou
            if evento != "line":
                return observar
            if frame.f_lineno == inicio_par:
                herdou = False
            elif frame.f_lineno == atribui_heranca:
                dados = frame.f_locals
                herdou = (dados["data_jornada"] != dados["_prev_dj"]
                          and dados["_gap_h"] < 6 and dados["saida"] is not None)
            elif frame.f_lineno == antes_guarda and herdou:
                dados = frame.f_locals
                motor = dados["self"]
                periodo = dados["periodo"]
                d = dados["_dia_jornada_por_periodo"][id(periodo)]
                entrada = dados["entrada_local"]
                d1 = entrada.date()
                if d1 == d + um_dia and motor.eh_feriado(d1):
                    folga = int(motor._folga_do_par[entrada] and not motor.eh_feriado(d))
                    chave = (dados["colaborador_id"], d, d1)
                    pares = casos.setdefault(chave, {})
                    medida = (folga, periodo.minutos_trabalhados)
                    if pares.setdefault(dados["_par"], medida) != medida:
                        raise RuntimeError("medidas_conflitantes_do_mesmo_par")
            return observar

        return observar

    return selecionar


if (not getattr(settings, "HASNER_SOMBRA", False)
        or connection.schema_name != "juliani"
        or connection.settings_dict["NAME"] != "sombra"
        or connection.settings_dict["HOST"] != "sombra_db"
        or connection.settings_dict["USER"] != "leitor"):
    raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

fonte, primeira = getsourcelines(motor_base)
ancoras = (
    (inicio_par, "entrada_local = localizar(entrada)"),
    (atribui_heranca, "data_jornada = _prev_dj"),
    (antes_guarda, "self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)"),
)
linhas = dict(enumerate(fonte, primeira))
if any(linhas.get(numero, "").strip() != texto for numero, texto in ancoras):
    raise SystemExit("FIM_SONDA status=erro motivo=ancoras_do_motor_divergentes")

ano = 2026
saida = []
pares_medidos = 0
escopo = "abertura"
nivel_log = logging.root.manager.disable
trace_anterior = sys.gettrace()

try:
    logging.disable(logging.CRITICAL)
    with transaction.atomic(durable=True):
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            agora = timezone.now()
            empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
            for mes in (10, 11):
                for empresa_id in empresas:
                    escopo = f"comp={mes:02d}/{ano} empresa_id={empresa_id}"
                    casos = {}
                    sys.settrace(observar_passada(casos))
                    try:
                        fechamento.recalcular_fechamento_mes(
                            mes, ano, empresa_id, somente_leitura=True,
                            calcular_devido=True, propagar_falha=True, agora=agora,
                        )
                    finally:
                        sys.settrace(trace_anterior)
                    pares_medidos += 1
                    for (pk, d, d1), pares in sorted(casos.items()):
                        folgas = {folga for folga, _minutos in pares.values()}
                        if len(folgas) != 1:
                            raise RuntimeError("folga_divergente_no_mesmo_dia")
                        minutos = fsum(valor for _folga, valor in pares.values())
                        saida.append(
                            f"CASO {escopo} colaborador_pk={pk} D={d} D1={d1} "
                            f"d_folga={folgas.pop()} minutos={minutos:.3f}"
                        )
        finally:
            transaction.set_rollback(True)
except Exception as erro:
    raise SystemExit(f"FIM_SONDA status=erro {escopo} classe={type(erro).__name__}") from None
finally:
    logging.disable(nivel_log)

for linha in saida:
    print(linha)
print(f"FIM_SONDA status=ok pares_medidos={pares_medidos} casos={len(saida)}")
```

## Rubricas e dono do delta

| Alcance | Rubricas e motivo |
|---|---|
| Pode mover diretamente | `horas_extras_100_feriado`, `horas_extras_100`, `horas_extras`, `horas_extras_100_noturna` e `horas_folga_trabalhada`. A dobra e a folga usam o dia atribuído, com o ramo histórico da FT em outubro. O campo mensal para feriado é `horas_extras_100_feriado`, lido no export como `hora_extra_feriado_diurna`. `app/ponto/calculador/regras.py:398`, `app/ponto/services/fechamento.py:1183`, `app/ponto/services/fechamento.py:1199`, `app/folha/export.py:385`, `app/folha/export.py:437`, `app/folha/export.py:457` |
| Pode mover conforme o par e a semana | `horas_trabalhadas`, `horas_noturnas` e `horas_intra_indenizada` quando a janela bloqueia ou libera minutos. `horas_atraso` e `horas_saida_antecipada` dependem da classificação e dos marcos. HE50, HE50 noturna, banco e DSR podem mudar pela composição diária e semanal. O reflexo exclui a dobra de feriado da base e usa os dias trabalhados da semana. `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2865`, `app/ponto/motor_calculo_v2.py:2922`, `app/ponto/motor_calculo_v2.py:3624`, `app/ponto/motor_calculo_v2.py:3729`, `app/ponto/motor_calculo_v2.py:3751`, `app/ponto/services/fechamento.py:1211`, `app/ponto/services/fechamento.py:1233` |
| Fora do efeito direto sobre o par fechado | `inconsistencias` vêm das anomalias produzidas antes da herança e do indicador de mês sem movimento. `turnos_abertos` conta períodos abertos descontadas as sobras vinculadas. Uma mudança nesse contador exige investigar quais abertos entraram na apuração ou passaram pelo filtro. `horas_falta` vem do mapa de ausências, e `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados` e `minutos_realizados` vêm da grade da célula. `app/ponto/motor_calculo_v2.py:2607`, `app/ponto/adaptador_motor.py:60`, `app/ponto/services/fechamento.py:847`, `app/ponto/services/fechamento.py:1132`, `app/ponto/services/fechamento.py:1240`, `app/ponto/services/fechamento.py:1287`, `app/ponto/services/fechamento.py:1302`, `app/ponto/services/fechamento.py:1341` |

No anexo, `hoje` é o valor calculado por cada árvore contra o mesmo `gravado` informado. Para uma chave que desaparece do diff, o `hoje` do lado omitido é igual a `gravado` **se o gravado era o mesmo nas duas passadas**. Com essa leitura, seguem as atribuições que o dado permite. `delta_c4/script.py:57`, `delta_c4/script.py:67`

| Comp. | Empresa | PK | Linhas do delta e atribuição |
|---|---:|---:|---|
| 10/2026 | 2 | 297 | `horas_reflexo_dsr` **0,8367 → 0,6529**. O `RELATO` registra os valores exatos no laudo da RAMO2 e a etapa que mediu o efeito da semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A coincidência de PK e rubrica não atribui as outras linhas desse PK. Hunk `17a55,71` do anexo. `app/docs/RELATO.md:874`, `app/docs/RELATO.md:2812` |
| 11/2026 | 2 | 922 | `horas_reflexo_dsr` **0 → 5,4463**. O mesmo efeito está documentado na medição da RAMO2 semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A linha de `turnos_abertos` desse PK exige outra evidência. Hunk `1193,1238c1315,1316` do anexo. `app/docs/RELATO.md:2720`, `app/docs/RELATO.md:2812`, `app/ponto/services/fechamento.py:1241` |
| 11/2026 | 3 | 82 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` sobem **7,11 h** cada. O histórico identifica a dobra de 20/11 com esse valor na remoção do filtro de borda do feriado. Dono provável **ESTRUTURA**, item (c) da RAMO2, fora da D1 de folga comum. Hunk `1357,1437c1420,1428` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281`, `app/docs/PROMPTS.md:3401` |
| 11/2026 | 2 | 215 | `horas_saida_antecipada` **0 → 1,05 h** e `turnos_abertos` **3 → 2**. O histórico liga a saída antecipada de 20/11 e o fechamento do turno à remoção do filtro de borda. Dono provável **ESTRUTURA**, item (c) da RAMO2. Hunk `930,1118c1247,1263` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281` |
| 11/2026 | 2 | 174 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` caem **7,72 → 6,67 h**. São compatíveis com perda de dobra. O dia, o vão e o nexo com a D1 ficam `[nao verificado]`. Hunk `930,1118c1247,1263` do anexo. `app/ponto/services/fechamento.py:1199`, `delta_c4/script.py:57` |

**Demais linhas de `inconsistencias` e `turnos_abertos`.** As linhas de `inconsistencias` pertencem à apuração de anomalias ou movimento, fora da guarda D1. Para `turnos_abertos`, a **RAZAO-DA-SOBRA** é candidata **ESTRUTURA** quando muda o filtro que publica o aberto. Uma mudança no pareamento ou na atribuição da batida também tem caminho próprio, com **DIA-DA-BATIDA-JUIZ-UNICO** como candidata estrutural. O dono L-099 por PK permanece `[nao verificado]`: o juiz precisa do dia, da batida fora do turno ou ímpar, do vínculo, da folga definida e de Cadastro × Realidade. Esses insumos também podem levar a **BATIDA** ou **CADASTRO**. `delta_c4/delta.txt:3`, `delta_c4/delta.txt:16`, `app/docs/CORTES.md:659`, `app/docs/RELATO.md:143`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/ponto/management/commands/e6_oraculo.py:182`

A saída `CASO` dá a população atingida pelo ramo. O PRONTO ainda exige a diferença de rubricas por PK sob os mesmos insumos e relógio, com a mudança isolada. Os números mensais do anexo e as medições históricas identificam as pistas acima. O delta isolado da D1 permanece `[nao verificado]`. `app/docs/PROMPTS.md:3579`, `app/docs/RELATO.md:424`, `delta_c4/script.py:31`, `delta_c4/script.py:57`

## 06/12 13:59 · sessao 5ccf40ef6cb0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs ORM e os mutantes, depois opus verificar | onde: app/ponto/tests/test_atela_pergunta_sem_par_orm.py:143  
leis lidas: L-061, L-088 e L-126 (`app/docs/LEIS.md:95`, `:120`, `:147`) · RESPOSTA-LEI-A-TELA-2411-0050 item 1 (`app/docs/CORTES.md:649`) · RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`).

Apliquei primeiro os dez arquivos da c1, conferidos pelos hashes do anexo. A edição da c2 ficou no teste ORM. O RED 6 agora registra um atestado aprovado com `data`, `data_fim` e `registrado_por`. O teste exige que a célula grave essa ausência e que o dia tenha zero perguntas e zero marco `batida_sem_par`. (`app/ponto/models.py:666`, `:706`, `:753`, `:814` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:180`)

| Mutante | Asserção que detecta a remoção |
|---|---|
| `M_sem_append` — trocar `out.append(FURO_PARCIAL_SEM_PAR[ponta_sem_par])` por `pass`. (`app/ponto/supra_juiz.py:485`) | `test_red3_entrada_sem_saida_e_saida_orfa_lavram_furo_parcial` esperava `batida sem par: falta saída` e recebeu `None`. Falha observada com o mutante em memória e com o classificador da base. Os cinco testes sem ORM passaram com a cura. (`app/ponto/tests/test_atela_pergunta_sem_par.py:30`) |
| `M_sem_repasse` — trocar `self._repassar_sem_par(colab, chamado)` por `pass`. (`app/ponto/management/commands/detectar_ausencias.py:783`) | `test_red5_o_detector_repassa_ao_chamado_do_dia_que_renasce` exige `[(chamado.pk, 'orfao_14h')]` na saída do detector real. A expectativa é receber `[]` com o mutante, antes que a releitura do cartório possa repassar. O controle anterior segue exigindo uma única pergunta e que o chamado regularizado permaneça resolvido. ORM [nao verificado]. (`app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119`, `:143`, `:152` · `app/ponto/services/cartorio.py:1132`, `:2044`) |

A execução ORM ficou pendente pela restrição de acesso ao banco. O Python disponível também falhou ao importar `django.test`. (`app/config/settings/ci.py:6` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:5`)

**Arquivos tocados**

- Cura c1 · `app/chamados/juizes.py:567`, `app/chamados/services/disputa_emissao.py:1108`, `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/services/cartorio.py:1590`, `app/ponto/services/lastro.py:62`, `app/ponto/supra_juiz.py:485`.
- Testes · `app/ponto/tests/test_atela_pergunta_sem_par.py:30` da c1 e `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119` com os ajustes da c2.

**Quem lê e quem escreve.** A grade e os juízes de lastro leem a ata. Calendário e gaveta da A-TELA, App, fio do painel e prévia da folha consomem a pergunta gravada. A prévia da folha exige lâmpada apagada com hora para gerar a linha. (`app/escala/services/leitor_celula.py:506` · `app/ponto/services/lastro.py:179` · `app/colaboradores/services/calendario.py:596` · `app/colaboradores/services/drawer.py:110` · `app/chamados/services/pergunta_no_app.py:45` · `app/chamados/services/fio.py:322` · `app/folha/previa.py:64`, `:84`)

**Single Writer Principle.** A lavra grava `batida_sem_par`, o emissor espelha o marco no chamado e o repasse usa `PerguntaDisputa.abrir` para nascer a pergunta datada. (`app/docs/GLOSSARIO.md:12` · `app/ponto/services/cartorio.py:1590`, `:2044` · `app/chamados/services/disputa_emissao.py:1204` · `app/chamados/models.py:3273`)

## 06/12 13:46 · sessao 06e1a8d7ce43 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado 54 | proximo: registrar a remedição e o achado do placar no RELATO | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16,29–32`), L-002, L-032, L-084, L-085, L-099 e L-114 (`app/docs/LEIS.md:60,80,116–117,122,154`).

## A. 24/11 × 04/12 × 06/12 por dono

A ordem das parcelas é **ESTRUTURA + CADASTRO + BATIDA = TOTAL**, em dias-colab. O método do aval usa a tabela e o CSV do mesmo julgamento por competência. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

| Comp. | 24/11 | 04/12 | 06/12 |
|---|---|---|---|
| 10/2026 | **26 + 75 + 217 = 318** · `app/docs/BACKLOG.md:835` | **28 + 71 + 209 = 308** · `r1_dono_20261204.txt:4–9` | [nao verificado] |
| 11/2026 | **37 + 79 + 275 = 391** · `app/docs/BACKLOG.md:835` | **37 + 73 + 245 = 355** · `r1_dono_20261204.txt:40–45` | **37 + 73 + 245 = 355** · `c11_s.r:14–19` |
| 12/2026 parcial | [nao verificado] | [nao verificado] | **17 + 36 + 97 = 150** · `c12_s.r:16–21` |

**Falta zero nas cinco contas disponíveis.** Em 06/12, `AUTORIDADE SOMA` e `CSV_POR_DONO` batem com a soma das classes de `AUTORIDADE`: comp. 11, `21 + 270 + 41 + 23 = 355`, também `7.795 − 7.440 = 355`; comp. 12, `20 + 106 + 12 + 12 = 150`, também `3.691 − 3.541 = 150`. `app/docs/BACKLOG.md:835`, `r1_dono_20261204.txt:4–9,40–45`, `c11_s.r:9–19`, `c12_s.r:11–21`, `app/ponto/management/commands/e6_oraculo.py:425–439`.

A comp. 12 é parcial. No corte 21, a janela nominal é de 21/11 a 20/12 e a comparação em 06/12 vai até 06/12 inclusive. As 14 datas futuras dessa janela ficam fora das divergências. O corte efetivo por empresa e o carimbo da sombra fora dos anexos ficam [nao verificado]. `confere_r.md:12`, `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:315–338`, `app/ponto/services/espelho.py:1272–1279,1300–1305`.

## B. Dias ESTRUTURA por obra dona

O E6 calcula `dif = piso − espelho`, aplica a tolerância de 10 min e classifica pelos zeros ou pelo limite de 60 min antes do arredondamento. O juiz do R1 preenche `dono_da_divergencia` separadamente. `CORTE_do_oraculo` vem do corte marcado pelo núcleo, e `/faixa` e `/FORA` vêm da posição do espelho no intervalo piso–teto, com tolerância de 10 min. A obra dona é atribuída pelo escopo registrado no bloco OBRAS. `app/ponto/management/commands/e6_oraculo.py:98–110,182–195,359–404,445–451`, `app/ponto/calculador/nucleo.py:219–228`, `app/docs/BACKLOG.md:717,2843`, `app/docs/LEIS.md:122`.

### ORACULO-E6-43-DEFEITOS, via EV-NA-BRECHA-1611 — comp. 11: 9 · comp. 12: 9

Os três `CORTE_do_oraculo` entram pelo carimbo do núcleo. Para col252, usei o escopo de pausa curta pelo padrão recorrente das linhas, com quatro batidas, `diverge_10_60` e diferença de +45 a +48 min. A causa de cada dia novo de col252 fica [nao verificado]. `app/docs/BACKLOG.md:827`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:1244,6323`, `app/ponto/management/commands/e6_oraculo.py:395–403`, `c11_s.r:34–40,51,54`, `c12_s.r:27–35`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:34` | `ESTRUTURA 2\|252\|2026-11-09\|ESTRUTURA\|551\|597\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:35` | `ESTRUTURA 2\|252\|2026-11-10\|ESTRUTURA\|551\|598\|611\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:36` | `ESTRUTURA 2\|252\|2026-11-11\|ESTRUTURA\|550\|598\|611\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:37` | `ESTRUTURA 2\|252\|2026-11-13\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:38` | `ESTRUTURA 2\|252\|2026-11-17\|ESTRUTURA\|553\|598\|612\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:39` | `ESTRUTURA 2\|252\|2026-11-18\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:40` | `ESTRUTURA 2\|252\|2026-11-19\|ESTRUTURA\|554\|599\|613\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:51` | `ESTRUTURA 3\|909\|2026-11-11\|ESTRUTURA\|831\|245\|374\|-586\|diverge_acima_60/FORA\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:54` | `ESTRUTURA 2\|922\|2026-11-02\|ESTRUTURA\|419\|282\|479\|-137\|diverge_acima_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:27` | `ESTRUTURA 2\|218\|2026-12-01\|ESTRUTURA\|421\|381\|632\|-40\|diverge_10_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=6` |
| 12 | `c12_s.r:28` | `ESTRUTURA 2\|252\|2026-11-23\|ESTRUTURA\|552\|599\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:29` | `ESTRUTURA 2\|252\|2026-11-24\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:30` | `ESTRUTURA 2\|252\|2026-11-25\|ESTRUTURA\|549\|594\|609\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:31` | `ESTRUTURA 2\|252\|2026-11-26\|ESTRUTURA\|551\|598\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:32` | `ESTRUTURA 2\|252\|2026-11-27\|ESTRUTURA\|550\|595\|610\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:33` | `ESTRUTURA 2\|252\|2026-12-01\|ESTRUTURA\|553\|601\|614\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:34` | `ESTRUTURA 2\|252\|2026-12-03\|ESTRUTURA\|554\|599\|614\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:35` | `ESTRUTURA 2\|252\|2026-12-04\|ESTRUTURA\|552\|598\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |

### EV-NA-BRECHA-1611 — comp. 11: 2 · comp. 12: 0

O complemento da obra registra col114 de 08/11 e col884 de 08/11 pelos papéis das batidas internas e pela origem dos descontos de pausa. `app/docs/BACKLOG.md:827`, `r1_dono_20261204.txt:51,74`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:27` | `ESTRUTURA 3\|114\|2026-11-08\|ESTRUTURA\|439\|429\|499\|-10\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:50` | `ESTRUTURA 2\|884\|2026-11-08\|ESTRUTURA\|679\|699\|739\|20\|diverge_10_60\|par\|4\|rejeitado \|n_batidas=4` |

### MOTOR-LE-O-TURNO — comp. 11: 11 · comp. 12: 0

São as dez chaves da primeira atribuição de 04/12 mais col302 de 20/11, registrada como R66 no complemento. As onze têm classe `e6_zero_esp_trabalho`. `app/docs/BACKLOG.md:2470`, `app/docs/RELATO.md:1244,1279`, `r1_dono_20261204.txt:66`, `app/ponto/management/commands/e6_oraculo.py:370–372`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:22` | `ESTRUTURA 4\|37\|2026-11-14\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:25` | `ESTRUTURA 3\|113\|2026-10-30\|ESTRUTURA\|242\|0\|0\|-242\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:26` | `ESTRUTURA 3\|113\|2026-11-01\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:30` | `ESTRUTURA 2\|200\|2026-10-29\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:31` | `ESTRUTURA 2\|200\|2026-11-02\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:41` | `ESTRUTURA 2\|296\|2026-11-02\|ESTRUTURA\|345\|0\|0\|-345\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:42` | `ESTRUTURA 2\|302\|2026-11-20\|ESTRUTURA\|296\|0\|0\|-296\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:44` | `ESTRUTURA 2\|382\|2026-11-10\|ESTRUTURA\|418\|0\|0\|-418\|e6_zero_esp_trabalho\|par\|3\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:46` | `ESTRUTURA 2\|516\|2026-10-23\|ESTRUTURA\|361\|0\|0\|-361\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |
| 11 | `c11_s.r:47` | `ESTRUTURA 2\|727\|2026-11-10\|ESTRUTURA\|307\|0\|0\|-307\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:48` | `ESTRUTURA 2\|841\|2026-11-16\|ESTRUTURA\|178\|0\|0\|-178\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |

### MOTOR-LE-O-TURNO-DIA-DO-PAR — comp. 11: 2 · comp. 12: 0

O complemento registra R56 e R69, as duas chaves de oito batidas, pelo pertencimento dos pares de madrugada. `app/docs/BACKLOG.md:2097`, `r1_dono_20261204.txt:56,69`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:32` | `ESTRUTURA 2\|200\|2026-11-03\|ESTRUTURA\|420\|598\|720\|178\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | `c11_s.r:45` | `ESTRUTURA 2\|382\|2026-11-11\|ESTRUTURA\|437\|854\|949\|417\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |

### O54 · ESPELHO-VERDADE — comp. 11: 4 · comp. 12: 0

O complemento registra R67, R77 e R79 em **E3-geometria**, e R80 em **E1-sem-previsão**. `app/docs/BACKLOG.md:1505`, `r1_dono_20261204.txt:67,77,79–80`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:43` | `ESTRUTURA 2\|334\|2026-11-17\|ESTRUTURA\|300\|682\|805\|382\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |
| 11 | `c11_s.r:53` | `ESTRUTURA 2\|922\|2026-11-01\|ESTRUTURA\|1382\|68\|68\|-1314\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:55` | `ESTRUTURA 2\|935\|2026-11-18\|ESTRUTURA\|720\|160\|160\|-560\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:56` | `ESTRUTURA 3\|996\|2026-10-28\|ESTRUTURA\|0\|580\|580\|580\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |

### R1-NOTURNO-DOIS-CASOS — comp. 11: 2 · comp. 12: 0

O BACKLOG registra os dois casos. As duas linhas de 06/12 trazem `ESTRUTURA` no campo do R1. `app/docs/BACKLOG.md:2278`, `app/docs/RELATO.md:1244`, `c11_s.r:52,58`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:52` | `ESTRUTURA 2\|922\|2026-10-29\|ESTRUTURA\|577\|402\|478\|-175\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:58` | `ESTRUTURA 2\|1010\|2026-11-05\|ESTRUTURA\|982\|687\|747\|-295\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |

### SEM DONO — comp. 11: 7 · comp. 12: 8

Obra dona por chave [nao verificado]. Na comp. 11, col112 tem candidatura registrada para pareamento posicional. Para os outros cinco dias deste grupo na comp. 11, o RELATO aponta mecanismo no oráculo e deixa a equivalência com `ORACULO-E6-43-DEFEITOS` a conferir. O RELATO posterior registra 65/65 atribuídos em 04/12, mas as atribuições nominais desses sete dias ficam [nao verificado] no material fornecido. `app/docs/BACKLOG.md:827,839`, `app/docs/RELATO.md:1279,3170`, `c12_s.r:24–26,36–40`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:23` | `ESTRUTURA 3\|112\|2026-10-21\|ESTRUTURA\|546\|838\|838\|292\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:24` | `ESTRUTURA 3\|112\|2026-10-22\|ESTRUTURA\|541\|835\|835\|294\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:28` | `ESTRUTURA 3\|114\|2026-11-15\|ESTRUTURA\|499\|440\|499\|-59\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 11 | `c11_s.r:29` | `ESTRUTURA 3\|130\|2026-10-29\|ESTRUTURA\|335\|672\|730\|337\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:33` | `ESTRUTURA 2\|220\|2026-11-10\|ESTRUTURA\|337\|430\|486\|93\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:49` | `ESTRUTURA 2\|874\|2026-10-22\|ESTRUTURA\|667\|383\|383\|-284\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:57` | `ESTRUTURA 3\|996\|2026-11-10\|ESTRUTURA\|443\|1026\|1116\|583\|diverge_acima_60\|par\|5\|em_aberto \|n_batidas=6` |
| 12 | `c12_s.r:24` | `ESTRUTURA 2\|202\|2026-11-26\|ESTRUTURA\|481\|529\|541\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:25` | `ESTRUTURA 2\|218\|2026-11-21\|ESTRUTURA\|98\|0\|0\|-98\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:26` | `ESTRUTURA 2\|218\|2026-11-30\|ESTRUTURA\|91\|0\|0\|-91\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:36` | `ESTRUTURA 2\|272\|2026-12-03\|ESTRUTURA\|252\|0\|0\|-252\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:37` | `ESTRUTURA 2\|348\|2026-11-21\|ESTRUTURA\|750\|694\|694\|-56\|diverge_10_60\|par\|2\|folga \|n_batidas=2` |
| 12 | `c12_s.r:38` | `ESTRUTURA 2\|516\|2026-11-29\|ESTRUTURA\|667\|245\|245\|-422\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 12 | `c12_s.r:39` | `ESTRUTURA 2\|601\|2026-11-22\|ESTRUTURA\|576\|0\|0\|-576\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 12 | `c12_s.r:40` | `ESTRUTURA 4\|857\|2026-11-28\|ESTRUTURA\|303\|0\|0\|-303\|e6_zero_esp_trabalho\|par\|1\|trabalhou \|n_batidas=0` |

**Conferência dos grupos, na ordem das tabelas.** Comp. 11: `9 + 2 + 11 + 2 + 4 + 2 + 7 = 37`. Comp. 12: `9 + 0 + 0 + 0 + 0 + 0 + 8 = 17`. **Total: `37 + 17 = 54`**, uma vez por linha `ESTRUTURA` dos anexos. `c11_s.r:14,22–58`, `c12_s.r:16,24–40`.

**Entradas e saídas desde 04/12.** Na comp. 11, pela chave empresa + colab + dia, **37 ficaram, 0 saíram e 0 entraram**. As **17** linhas da comp. 12 são entradas na lista fornecida de 06/12. Entradas e saídas da própria comp. 12 desde 04/12 ficam [nao verificado], pois a rodada anterior cobre as comps. 10 e 11. Os 28 dias da comp. 10 ficam fora da comparação de chaves. `r1_dono_20261204.txt:2,10–38,46–82`, `c11_s.r:22–58`, `c12_s.r:24–40`, `aval_remede_r1_0612_1320.txt:1`.

## C. Achado do placar

**06/12 — ACHADO REMEDE-R1-0612.** O campo `numero de hoje` do R1 ainda cita a remedição de 24/11 e a prova correspondente, de 12 dias antes. Para `medido em`, o gerador extrai a maior data dos nomes que casam com `logs/r1remede/r1_dono_*.txt`. O RELATO registra `r1_dono_20261204.txt` nessa fonte. Com essa data, o veredito em 06/12 dá `VERDE (termometro em dia)` porque passaram dois dias e o limite é de sete. A saída efetivamente publicada em 06/12 fica [nao verificado]. `app/core/placar_estrutural.py:64,126,133–135,653–655,660–671,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO.md:1244`.

## 06/12 13:42 · sessao 7195935bfb2e · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: registrar os 17 dia-colab ESTRUTURA da fila 1 | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 8 (CLAUDE.md:29), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154)

O único `rc_sombra` no dado fornecido é `0`. O código do envelope devolve o status da execução. [bin/sonda_leitura.sh:241] [bin/sonda_leitura.sh:251]

A transcrição abaixo é do dado raspado fornecido para a competência 12/2026 e a sombra de 06/12 às 06:04. O envelope mostra como o cabeçalho é emitido e o oráculo mostra como os totais por dono são calculados. A confirmação independente do carimbo, do hash da cópia, do hash de `script.py` e de eventuais linhas fora do recorte fica [nao verificado]. [bin/sonda_leitura.sh:219] [bin/sonda_leitura.sh:221] [app/ponto/management/commands/e6_oraculo.py:427]

```text
sonda_leitura: script.py [4cd42fa5b9168435] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 3892, 'dias_comparados': 3691, 'bate_ate_10min': 3541, 'esp_desconta_janela_declarada': 140, 'dia_batida_impar': 243, 'diverge_acima_60': 106, 'dono_BATIDA': 97, 'impar_que_DIVERGE': 111, 'impar_no_conjunto_do_dia': 110, 'impar_dentro_da_faixa': 100, 'dia_sem_linha_no_espelho': 7182, 'dia_isento_ou_ausencia': 355, 'impar_que_BATE': 132, 'dia_sem_trabalho_ambos': 130, 'diverge_10_60': 20, 'dono_ESTRUTURA': 17, 'e6_zero_esp_trabalho': 12, 'impar_SO_POR_CORTE_do_oraculo': 1, 'dono_CADASTRO': 36, 'impar_FORA_da_faixa': 11, 'esp_zero_e6_trabalho': 12}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.9% de 3691 dias comparados
AUTORIDADE dos que divergem: 100 dentro da faixa piso..teto (indecidivel sem DNA), 11 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 110 com contagem impar no conjunto do dia (falta OU sobra batida), 1 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    17 dia-colab      37.6 h    8 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     36 dia-colab     151.5 h   26 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA       97 dia-colab     523.7 h   65 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        150   <- tem de ser igual a soma das classes (150)
AUTORIDADE colabs com divergencia: 92
CSV_POR_DONO {'BATIDA': 97, 'ESTRUTURA': 17, 'CADASTRO': 36} TOTAL 150
CSV_PARIDADE {('IMPAR', 'BATIDA'): 83, ('par', 'ESTRUTURA'): 16, ('IMPAR', 'ESTRUTURA'): 1, ('IMPAR', 'CADASTRO'): 27, ('par', 'CADASTRO'): 9, ('par', 'BATIDA'): 14}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 2|202|2026-11-26|ESTRUTURA|481|529|541|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|218|2026-11-21|ESTRUTURA|98|0|0|-98|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-11-30|ESTRUTURA|91|0|0|-91|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-12-01|ESTRUTURA|421|381|632|-40|diverge_10_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=6
ESTRUTURA 2|252|2026-11-23|ESTRUTURA|552|599|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-24|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-25|ESTRUTURA|549|594|609|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-26|ESTRUTURA|551|598|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-27|ESTRUTURA|550|595|610|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-01|ESTRUTURA|553|601|614|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-03|ESTRUTURA|554|599|614|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-04|ESTRUTURA|552|598|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|272|2026-12-03|ESTRUTURA|252|0|0|-252|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|348|2026-11-21|ESTRUTURA|750|694|694|-56|diverge_10_60|par|2|folga |n_batidas=2
ESTRUTURA 2|516|2026-11-29|ESTRUTURA|667|245|245|-422|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 2|601|2026-11-22|ESTRUTURA|576|0|0|-576|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 4|857|2026-11-28|ESTRUTURA|303|0|0|-303|e6_zero_esp_trabalho|par|1|trabalhou |n_batidas=0
FIM_LISTA
E6_COLABS_DIVERGENTES 92
FIM_SONDA
rc_sombra=0
```

## 06/12 13:39 · sessao ecec569ad46a · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**Bloqueia 1 — falta rodar P1 na pista.** Corrigi a âncora de `regenerar_perde_o_dia` no teste. O mutante continua trocando `hoje=hoje` por `hoje=timezone.localdate()` na chamada final da regeneração. A quebra de linha fixa a indentação e evita que o padrão também case com a chamada interna do outbox. [Âncora corrigida](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/colaboradores/tests/test_feriado_matriz_p1.py:61) · [Chamada do outbox](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:402) · [Chamada final](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:448) [nao verificado]

- **Antes**, reproduzi em memória o `RuntimeError` do anexo. A âncora casava duas vezes e o executor exigia uma. **Depois**, os dois testes R6 passaram em memória, com dublês de CLI, relógio e persistência. Na regeneração real, o mutante fez D+1 entrar em `despachados` e acionou a asserção `MORDE:`. [Evidência no relatório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:12) [nao verificado]
- **Execução normal.** O isolado e o módulo inteiro pararam no mesmo erro de importação, `_FailedTest.test_feriado_matriz_p1`, por falta de `django.core`. A busca textual e por AST encontrou zero módulos vizinhos que importam `_mutante`. [Resultados](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:14)
- **Histórico.** O literal do anexo corresponde à chamada final da regeneração na cópia. A linha exata em `8274f718e^` segue [nao verificado]. [Registro](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:6)

## 06/12 13:39 · sessao 195161b68a94 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: comprovar a lista de PKs e rubricas com o delta do motor na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-085 (`app/docs/LEIS.md:117`), L-092 (`app/docs/LEIS.md:125`), L-097 (`app/docs/LEIS.md:115`), L-099 (`app/docs/LEIS.md:122`), L-113 (`app/docs/LEIS.md:155`), RAMO2-LEI-A (`app/docs/CORTES.md:657`), CINCO (`app/docs/PROMPTS.md:3462`), HERANCA-PELO-CINCO (`app/docs/PROMPTS.md:3579`), DINHEIRO (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15`).

### 1. Onde mora a cura

**A herança já está no código da cópia.** O `RELATO` registra o pouso da `RAMO2-HERANCA-VAO` na `main` pelo merge `54f9b267e`, em 04/12 às 20:25. A cópia de pouso registrada é `/home/ronald/wt-pouso-ramo2-193120`, commit `a2df72fdf`. Para a `FERIADO-L097-HERANCA-D1`, o resumo do `resto_c1` registra **delta de produção zero, com prova e frota pendentes naquela etapa**. A cópia não contém `.git` nem os arquivos de `dossie_c1` e `resto_c1`. A ancestralidade do hash informado e uma wt ou commit separado da D1 ficam [nao verificado]. `app/docs/RELATO.md:9` `app/docs/RELATO.md:415` `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535`

No motor, `calcular_mes` resolve `data_jornada` pela herança e pelas exceções de cobertura e virada de vínculo. Usa esse dia para julgar a folga do par, calcular o período e aplicar a guarda da L-097. A partição da folga também lê o dia publicado antes de classificar a rubrica. O teste da D1 fixa o caso de vão de 5 h, D de folga comum, D+1 feriado e zero HE100-feriado sem autorização. `app/ponto/motor_calculo_v2.py:2660` `app/ponto/motor_calculo_v2.py:2729` `app/ponto/motor_calculo_v2.py:1643` `app/ponto/calculador/regras.py:398` `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

As **1.552 linhas** são `FechamentoMensal` gravado × motor carregado na rodada. O cabeçalho identifica o hash do **script**, e o wrapper usa a árvore padrão ou o override `SONDA_ARVORE`. O hash do motor executado fica [nao verificado]. Se a rodada usou a `main` documentada no `RELATO`, ela já incluía a herança. Em qualquer caso, o anexo contém uma única execução e o delta antes × depois da cura fica [nao verificado]. `s.out:1` `s.out:1747` `script.py:40` `script.py:51` `bin/sonda_leitura.sh:216` `bin/sonda_leitura.sh:232` `app/docs/RELATO.md:21535`

### 2. Linhas por causa e dono

**HERANCA — nenhum PK confirmado pelo anexo.** A sonda imprime totais mensais. Para casar qualquer um dos dois predicados, faltam o dia D, sua classe, o feriado de D ou D+1, o par e seu dia atribuído e, para a cauda, o vão desde a saída anterior. O dono L-099 também depende de insumos do dia, como vínculo, folga definida, batidas e Cadastro × Realidade. A classificação nominal fica [nao verificado]. `script.py:57` `script.py:70` `app/docs/PROMPTS.md:3579` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/management/commands/e6_oraculo.py:113`

**Outra causa ou causa em aberto — triagem das diferenças numéricas de HE100-feriado.** São 15 PKs em outubro. Cada célula abaixo mostra `gravado → hoje`. O código pode mover as três rubricas juntas ao somar a dobra de uma folga em feriado. Há registro no código do PK **784** como folga em feriado trabalhado com 5,03 h. A causa de cada diferença mensal desta rodada fica [nao verificado]. `app/ponto/services/fechamento.py:1184` `app/ponto/services/fechamento.py:1195` `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:13` `s.out:578`

| Comp. | Empresa | PK | `horas_extras_100_feriado` | `horas_extras` | `horas_extras_100` | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 10/2026 | 2 | 191 | 8.00 → 7.0 | 8.00 → 7.0 | 8.00 → 7.0 | `s.out:30–32` |
| 10/2026 | 2 | 203 | 0.00 → 7.08 | 0.00 → 7.08 | 0.00 → 7.08 | `s.out:43–45` |
| 10/2026 | 2 | 242 | 0.00 → 6.85 | 0.00 → 6.85 | 0.00 → 6.85 | `s.out:65–67` |
| 10/2026 | 2 | 263 | 7.00 → 6.0 | 11.37 → 10.37 | 7.37 → 6.37 | `s.out:76–78` |
| 10/2026 | 2 | 309 | 0.00 → 7.16 | 0.00 → 7.16 | 0.00 → 7.16 | `s.out:101–103` |
| 10/2026 | 2 | 382 | 7.18 → 6.99 | 7.53 → 7.34 | 7.18 → 6.99 | `s.out:141–144` |
| 10/2026 | 2 | 476 | 0.00 → 7.4 | 0.00 → 7.4 | 0.00 → 7.4 | `s.out:326–328` |
| 10/2026 | 2 | 617 | 0.00 → 7.01 | 0.00 → 7.01 | 0.00 → 7.01 | `s.out:455–457` |
| 10/2026 | 2 | 784 | 0.00 → 5.03 | 0.00 → 5.03 | 0.00 → 5.03 | `s.out:578–580` |
| 10/2026 | 2 | 864 | 0.00 → 7.48 | 0.00 → 7.48 | 0.00 → 7.48 | `s.out:680–683` |
| 10/2026 | 2 | 941 | 7.64 → 6.64 | 7.64 → 6.64 | 7.64 → 6.64 | `s.out:909–911` |
| 10/2026 | 2 | 944 | 0.00 → 7.04 | 0.00 → 7.04 | 0.00 → 7.04 | `s.out:912–914` |
| 10/2026 | 2 | 951 | 0.00 → 7.35 | 0.00 → 7.35 | 0.00 → 7.35 | `s.out:921–923` |
| 10/2026 | 3 | 82 | 7.88 → 6.71 | 9.38 → 8.21 | 7.88 → 6.71 | `s.out:1121–1123` |
| 10/2026 | 3 | 87 | 6.24 → 6.04 | 6.24 → 6.04 | 6.24 → 6.04 | `s.out:1128–1130` |

**ESTRUTURA — diferença observável de universo.** São 47 combinações de empresa, PK e competência com um lado `AUSENTE`, gerando 24 linhas cada, **1.128 ao todo**. A sonda emite todas as rubricas quando falta o registro de um lado, inclusive HE100-feriado `0.00 → AUSENTE` e `AUSENTE → 0.0`. O motivo da entrada ou saída de cada PK e seu dono formal L-099 ficam [nao verificado]. Em novembro, as 40 diferenças entre dois valores presentes são de `turnos_abertos`. `script.py:57–73` `s.out:104–127` `s.out:942–965` `s.out:1371–1543` `s.out:1568–1650` `s.out:1675–1722` `app/ponto/management/commands/e6_oraculo.py:98–110`

### 3. `exportada=0` em 10/2026

**É o resultado esperado, sem evidência de furo da sonda.** A flag imprime `competencia_entregue(empresa_id, mes, ano)`. O juiz procura o `ExportacaoDominio` vigente e não invalidado dessa tripla. O corte GUARDA-10-B registra outubro como pago à mão, sem TXT, e retirou `(10, 2026)` da `GUARDA_COMPETENCIA`. A guarda de recálculo exige **entrada na guarda e exportação vigente**. A flag por si só é informativa e a sonda continua em leitura. O estado atual de produção fica [nao verificado]. `s.out:3–1322` `script.py:34–53` `app/folha/export.py:661–699` `app/folha/models.py:192–225` `app/ponto/services/fechamento.py:38–52` `app/ponto/services/fechamento.py:1826–1838` `app/docs/PROMPTS.md:2967`

### 4. Comando para medir na sombra existente

A interface da casa é `SONDA_ARVORE="$CURA_APP" bin/sonda_leitura.sh --sombra "$SONDA"`. O wrapper regrava o env do leitor, cria uma cópia temporária, reafirma grants e acrescenta uma linha à trilha. Com a restrição de escrita, a invocação abaixo usa a credencial e a rede **já provisionadas**, monta o código somente para leitura e passa o mesmo `script.py` por stdin. A execução e a disponibilidade dessas precondições ficam [nao verificado]. `bin/sonda_leitura.sh:93–104` `bin/sonda_leitura.sh:115–164` `bin/sonda_leitura.sh:216–250` `app/config/settings/sombra.py:29–60` `app/config/settings/saas.py:119–166` `script.py:22–29`

```bash
SONDA="$PWD/logs/FERIADO-L097-HERANCA-D1/sonda_frota_c1/script.py"

medir() {
  docker run --rm -i --pull=never --read-only --log-driver=none \
    --cpuset-cpus 4-7 --network sonda_leitura \
    --env-file "$PWD/logs/.env_leitor" \
    -e POSTGRES_USER=leitor -e POSTGRES_DB=sombra -e TZ=America/Sao_Paulo \
    -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
    --mount "type=bind,source=$1,target=/app,readonly" \
    -w /app saas-hasner-core:latest python -B -c '
from django.conf import settings
from django.core.management import execute_from_command_line

settings.LOGGING_CONFIG = None
execute_from_command_line([
    "manage.py", "tenant_command", "shell", "--schema=juliani",
    "--command", "exec(__import__(\"sys\").stdin.read())",
])
' < "$SONDA"
}

antes=$(medir "$BASE_APP") && depois=$(medir "$CURA_APP")
```

Para medir a **RAMO2 histórica**, `BASE_APP` é o `app/` de uma árvore existente no primeiro pai documentado do pouso, `175155eb8`, e `CURA_APP` é o `app/` da cópia certificada em `a2df72fdf`. Para medir um delta **adicional da D1**, é preciso uma árvore candidata sobre a mesma base. O `resto_c1` reporta delta de produção zero e essa candidata fica [nao verificado]. Compare `hoje` pela chave `(comp, empresa_id, colaborador_pk, rubrica)`, na união das duas saídas e com o mesmo gravado. Quando a chave aparece em só uma saída, o lado omitido vale `gravado`, pois a sonda omite igualdades. Cada execução captura seu próprio `agora`, então o anexo não comprova que duas rodadas têm o mesmo relógio de referência. `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535` `app/docs/RELATO.md:21622` `script.py:31` `script.py:57–73`

## 06/12 13:36 · sessao 90bb488e7f58 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda Rescisao e Contrato na pista e encaminha ao opus | onde: folha/tests/test_rescisao.py:7  
leis lidas: L-126 (`docs/LEIS.md:147`), L-073 (`docs/LEIS.md:100`), CODEX-FAZ-TUDO-2811-1735 (`docs/PROMPTS.md:3258`), WRAPPER-JA-2811-1840 (`docs/PROMPTS.md:3265`)

**M8 corrigido e passando.** A c10 passou a enviar `para_apuracao=True`. No M8, só `turno_aberto=True` preenche `datas_turno_aberto` e leva `folha_manda` a chamar o dublê de `turno_aberto_de`. O dublê rejeitava a palavra-chave com `TypeError`. O calendário convertia a falha em oferta `None` e a tarefa publicava `('nao_sei', None, None)`. Retirar só a palavra-chave em memória fez a c10 original passar. O diff completo com `5f90d9407` está [nao verificado]. [Caminho completo e referências em r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:5)

O dublê agora exige `para_apuracao=True` e continua verificando o instante e o dia civil. A asserção original segue intacta. No caminho real, `turno_aberto_de` chega a `turno_aberto_vivo`, que consulta `expiracao_da_aberta`. O M8 intercepta essa chamada no dublê. [Dublê:88](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/e3_lu3_apoio.py:88) · [M8:788](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/test_e3_degrau_dono_e_porta.py:788) · [Cadeia do juiz](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:8)

- **RED e verde.** Com `timezone.now` congelado em 10/11 e 06/12, houve zero leituras do relógio. Antes, o M8 falhou nos dois instantes com `('nao_sei', None, None) != ('admin', 'porta_acao', 'resolver_dia')`. Depois, passou nos dois instantes e nos 12 casos da classe. [Resultados:12](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:12) [nao verificado]
- **Mutantes.** Omitir `para_apuracao=True` ou trocar `True` por `False` na chamada de produção fez cada mutante falhar na asserção original do M8. [Chamada:450](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/relatorios/cartao_pela_celula.py:450)
- **Rescisão e contrato.** `test_rescisao.py` parou na importação de `django.conf` e `test_contract_juiz_expiracao.py` na de `django.test`. As falhas individuais no executor Django estão [nao verificado]. Os dois casos AST do contrato passaram na execução auxiliar com `unittest` e varredura restrita aos arquivos autorizados. O módulo inteiro de chamados teve um erro por falta de `django.utils`, em `test_consulta_default_preserva_em_lote_e_agora_atual`. [Resultados:14](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:14)

## 06/12 13:31 · sessao 2edea011adbc · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: repassar a saida integral | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 2 e 8 (CLAUDE.md:14 e CLAUDE.md:29), L-002 (app/docs/LEIS.md:60), L-084 (app/docs/LEIS.md:116), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154), papel sonda (.claude/skills/codex-e-agentes/SKILL.md:16)

O único `rc_sombra` no anexo é `0`. O achado registrado é de 37 dias-colab `ESTRUTURA`. A transcrição abaixo reproduz o anexo da REMEDE-R1-0612, competência 11/2026, com carimbo informado de 06/12 06:04. A execução, o carimbo e os valores têm como fonte o anexo fornecido [nao verificado] de forma independente.

```text
sonda_leitura: script.py [610485ed8a793071] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 9397, 'dias_comparados': 7795, 'bate_ate_10min': 7440, 'dia_batida_impar': 398, 'diverge_acima_60': 270, 'dono_BATIDA': 245, 'impar_que_DIVERGE': 254, 'impar_no_conjunto_do_dia': 249, 'impar_dentro_da_faixa': 216, 'dia_isento_ou_ausencia': 1758, 'e6_zero_esp_trabalho': 23, 'dono_CADASTRO': 73, 'esp_zero_e6_trabalho': 41, 'impar_FORA_da_faixa': 38, 'dia_sem_trabalho_ambos': 146, 'impar_que_BATE': 144, 'dono_ESTRUTURA': 37, 'esp_desconta_janela_declarada': 279, 'diverge_10_60': 21, 'impar_SO_POR_CORTE_do_oraculo': 5}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.4% de 7795 dias comparados
AUTORIDADE dos que divergem: 216 dentro da faixa piso..teto (indecidivel sem DNA), 38 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 249 com contagem impar no conjunto do dia (falta OU sobra batida), 5 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    37 dia-colab     165.1 h   22 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     73 dia-colab     284.3 h   33 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA      245 dia-colab    1339.7 h  124 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        355   <- tem de ser igual a soma das classes (355)
AUTORIDADE colabs com divergencia: 157
CSV_POR_DONO {'BATIDA': 245, 'CADASTRO': 73, 'ESTRUTURA': 37} TOTAL 355
CSV_PARIDADE {('IMPAR', 'BATIDA'): 200, ('par', 'CADASTRO'): 21, ('IMPAR', 'CADASTRO'): 52, ('par', 'ESTRUTURA'): 35, ('par', 'BATIDA'): 45, ('IMPAR', 'ESTRUTURA'): 2}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 4|37|2026-11-14|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|112|2026-10-21|ESTRUTURA|546|838|838|292|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|112|2026-10-22|ESTRUTURA|541|835|835|294|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|113|2026-10-30|ESTRUTURA|242|0|0|-242|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|113|2026-11-01|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|114|2026-11-08|ESTRUTURA|439|429|499|-10|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 3|114|2026-11-15|ESTRUTURA|499|440|499|-59|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 3|130|2026-10-29|ESTRUTURA|335|672|730|337|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|200|2026-10-29|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-02|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-03|ESTRUTURA|420|598|720|178|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|220|2026-11-10|ESTRUTURA|337|430|486|93|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-09|ESTRUTURA|551|597|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-10|ESTRUTURA|551|598|611|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-11|ESTRUTURA|550|598|611|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-13|ESTRUTURA|551|597|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-17|ESTRUTURA|553|598|612|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-18|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-19|ESTRUTURA|554|599|613|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|296|2026-11-02|ESTRUTURA|345|0|0|-345|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 2|302|2026-11-20|ESTRUTURA|296|0|0|-296|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|334|2026-11-17|ESTRUTURA|300|682|805|382|diverge_acima_60|par|4|em_aberto |n_batidas=4
ESTRUTURA 2|382|2026-11-10|ESTRUTURA|418|0|0|-418|e6_zero_esp_trabalho|par|3|trabalhou |n_batidas=0
ESTRUTURA 2|382|2026-11-11|ESTRUTURA|437|854|949|417|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|516|2026-10-23|ESTRUTURA|361|0|0|-361|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|727|2026-11-10|ESTRUTURA|307|0|0|-307|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|841|2026-11-16|ESTRUTURA|178|0|0|-178|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|874|2026-10-22|ESTRUTURA|667|383|383|-284|diverge_acima_60|par|3|trabalhou |n_batidas=2
ESTRUTURA 2|884|2026-11-08|ESTRUTURA|679|699|739|20|diverge_10_60|par|4|rejeitado |n_batidas=4
ESTRUTURA 3|909|2026-11-11|ESTRUTURA|831|245|374|-586|diverge_acima_60/FORA|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-10-29|ESTRUTURA|577|402|478|-175|diverge_acima_60|par|3|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-11-01|ESTRUTURA|1382|68|68|-1314|diverge_acima_60|par|4|trabalhou |n_batidas=2
ESTRUTURA 2|922|2026-11-02|ESTRUTURA|419|282|479|-137|diverge_acima_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|935|2026-11-18|ESTRUTURA|720|160|160|-560|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|996|2026-10-28|ESTRUTURA|0|580|580|580|esp_zero_e6_trabalho|par|1|folga |n_batidas=2
ESTRUTURA 3|996|2026-11-10|ESTRUTURA|443|1026|1116|583|diverge_acima_60|par|5|em_aberto |n_batidas=6
ESTRUTURA 2|1010|2026-11-05|ESTRUTURA|982|687|747|-295|diverge_acima_60|par|3|trabalhou |n_batidas=4
FIM_LISTA
E6_COLABS_DIVERGENTES 157
FIM_SONDA
rc_sombra=0
```

## 06/12 13:29 · sessao faf0c4f5e5ed · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar o RED-CERTO com Django e encaminhar ao opus | onde: app/manage.py:11  
leis lidas: L-061, L-085, L-088, L-092, L-099, L-124, L-126, L-129 e L-130 (`app/docs/LEIS.md:95,117,120,125,122,145,147,149,151`) | corte A-TELA (`app/docs/CORTES.md:649`) | RED-CERTO (`app/docs/PROMPTS.md:3258,3265,3578`)

Implementei a cura na cópia. O juiz existente acusa `FURO_PARCIAL` quando o turno encerrou, há batida sem par, as lâmpadas estão acesas e o realizado fica abaixo do previsto. O cartório grava `batida_sem_par` na ata, passa o marco ao escritor de `batida_ausente` e repassa após o carimbo. A pergunta usa os motivos existentes `orfao_14h` para pedir saída e `saida_sem_entrada` para pedir entrada. A identidade continua na porta `PerguntaDisputa.abrir`, por colaborador, motivo e dia do turno. **Single Writer Principle.** `app/ponto/supra_juiz.py:482`, `app/ponto/services/cartorio.py:1587,2034`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/chamados/services/disputa_emissao.py:1203`, `app/chamados/models.py:3273`.

**RED-CERTO.** Na base, o teste sem banco falhou porque o classificador devolveu `None` para `FURO_PARCIAL`. Na cópia, passaram **39 testes sem banco**, incluindo cinco da obra e os vizinhos de turno, sobras, repasse e app. A suíte ORM parou ao importar Django. O RED de ponta a ponta pelo motivo exato «nenhuma pergunta nasceu» e a confirmação do gravado exportado ficam **[nao verificado]**. `app/ponto/tests/test_atela_pergunta_sem_par.py:30`, `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:87,161`, `app/ponto/tests/test_os6_turno_aberto_saida.py:92`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:38`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:206`, `app/chamados/tests/test_e3_pendentes_app.py:118`, `app/manage.py:11`.

| RED | Mutante |
|---|---|
| 3 | Apagar o `out.append` em `app/ponto/supra_juiz.py:485` fez voltar o `None`. Suprimir o repasse do marco em `app/ponto/management/commands/detectar_ausencias.py:783` deve devolver zero perguntas no ORM [nao verificado]. |
| 4 | Desativar o ramo de marco apagado em `app/ponto/supra_juiz.py:434` fez sumir o protesto tipado. |
| 5 | Ignorar o marco no lastro em `app/ponto/services/lastro.py:179` devolveu `None` para o marco ainda aberto. Retirar o dedup do repasse ou a recusa `premissa_regularizada` são os mutantes ORM [nao verificado]. `app/chamados/services/disputa_emissao.py:848`, `app/chamados/models.py:1416`. |
| 6 | Retirar as guardas de turno encerrado, dia cheio ou ausência aprovada produziu `FURO_PARCIAL` indevido. Aceitar sobra repetida como saída órfã também falhou. O controle de encaminhamento às espúrias está no ORM [nao verificado]. `app/ponto/supra_juiz.py:482`, `app/escala/orfa_classe.py:48`, `app/ponto/services/cartorio.py:1101`. |
| 7 | Contornar a guarda de competência entregue em `app/ponto/services/cartorio.py:1587` deve fazer aparecer o marco na ata exportada [nao verificado]. `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:161`. |

**Arquivos tocados.** Além dos arquivos da cura e dos dois testes citados acima, a leitura do marco na ata e no lastro passa por `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/services/lastro.py:62` e `app/chamados/juizes.py:567,1053`.

**Quem lê.** A-TELA e gaveta consultam a pergunta datada. App e API publicam o questionário. Painel e fio leem o chamado e a pergunta vinculada. Folha lê protestos para retenção e perguntas para a prévia. Efeito nessas superfícies em produção [nao verificado]. `app/colaboradores/services/calendario.py:602`, `app/colaboradores/services/drawer.py:110`, `app/chamados/services/pergunta_no_app.py:70`, `app/api/views.py:1139`, `app/chamados/services/painel.py:96`, `app/chamados/services/fio.py:323`, `app/folha/export.py:1298`, `app/folha/previa.py:65`.

## 06/12 13:24 · sessao 6373ae987ebf · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: medir 10 e 11/2026 na sombra antes do pouso | onde: app/docs/PROMPTS.md:3579
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16`, `:29–32`), DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval HERANCA-PELO-CINCO-0612-1315 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

```python
import logging
from decimal import Decimal

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

ano = 2026
rubrica_feriado = "horas_extras_100_feriado"
rubricas = (rubrica_feriado, *(r for r in RUBRICAS if r != rubrica_feriado))
ausente = "AUSENTE"
pares_medidos = total_linhas = 0
exportadas_ignoradas = []
nivel_log = logging.root.manager.disable

with transaction.atomic():
    try:
        if not getattr(settings, "HASNER_SOMBRA", False) or connection.schema_name != "juliani":
            raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

        logging.disable(logging.CRITICAL)
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))

        for mes in (10, 11):
            competencia = f"{mes:02d}/{ano}"
            for empresa_id in empresas:
                if competencia_entregue(empresa_id, mes, ano):
                    exportadas_ignoradas.append(f"{competencia}@{empresa_id}")
                    continue

                mensais = FechamentoMensal.objects.filter(
                    mes=mes, ano=ano, colaborador__empresa_id=empresa_id,
                ).order_by()
                gravados = {
                    pk: dict(zip(rubricas, valores))
                    for pk, *valores in mensais.values_list("colaborador_id", *rubricas)
                }
                if not gravados and not universo_da_competencia(mes, ano, empresa_id).exists():
                    continue

                motor = recalcular_fechamento_mes(
                    mes, ano, empresa_id,
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                pares_medidos += 1
                contagem = dict.fromkeys(rubricas, 0)
                for pk in sorted(gravados.keys() | motor.keys()):
                    linha_gravada = gravados.get(pk)
                    linha_motor = motor.get(pk)
                    for rubrica in rubricas:
                        gravado = ausente if linha_gravada is None else linha_gravada[rubrica]
                        hoje = ausente if linha_motor is None else linha_motor[rubrica]
                        if isinstance(gravado, Decimal) and isinstance(hoje, float):
                            hoje = Decimal(str(hoje))
                        if gravado == hoje:
                            continue

                        contagem[rubrica] += 1
                        total_linhas += 1
                        print(
                            f"LINHA comp={competencia} empresa_id={empresa_id} "
                            f"colaborador_pk={pk} rubrica={rubrica} "
                            f"gravado={gravado if gravado is not None else 'NULL'} "
                            f"hoje={hoje if hoje is not None else 'NULL'}"
                        )

                for rubrica, quantidade in contagem.items():
                    print(
                        f"CONTA comp={competencia} empresa_id={empresa_id} "
                        f"rubrica={rubrica} linhas={quantidade}"
                    )
    finally:
        transaction.set_rollback(True)
        logging.disable(nivel_log)

print(
    f"FIM_SONDA status=ok pares_medidos={pares_medidos} linhas={total_linhas} "
    f"exportadas_ignoradas={','.join(exportadas_ignoradas) or '-'}"
)
```

- **Retorno real.** `recalcular_fechamento_mes` preenche `leitura[colab.pk]` e, com `somente_leitura=True`, retorna esse mapa. Na chamada acima, cada valor é um dicionário `{campo: valor}` montado a partir de `CAMPOS`. `RUBRICAS` reutiliza essa lista e retira `mes` e `ano`. `app/ponto/services/fechamento.py:1351–1357`, `:1554–1557`, `:2056–2060`; `app/ponto/management/commands/recalcular_fechamento.py:32–54`.
- **Escopo e contagem.** A sonda consulta `competencia_entregue` antes de carregar o gravado ou chamar o motor. Para cada empresa e competência elegível, compara a união dos PKs do gravado e do retorno do motor, que usa `universo_da_competencia` e a janela da empresa. `AUSENTE` indica falta da linha no respectivo lado. `NULL` indica campo nulo numa linha existente. Cada `CONTA` soma as `LINHA` da mesma empresa, competência e rubrica, inclusive quando a contagem é zero. A 09 fica fora do laço. `app/folha/export.py:661–699`; `app/ponto/services/fechamento.py:38–51`, `:550–565`, `:716–723`, `:824–831`, `:1328–1339`; `app/ponto/models.py:484–488`.
- **Atribuição à regra.** Com o gravado e o motor de hoje, a sonda entrega o diff total. O motor publica o dia herdado por par no resultado intermediário, e o retorno do recálculo contém os valores mensais. Mesmo quando o motor encontra o caso D/D+1, a ocorrência por si só não demonstra a causa do delta mensal. Isolar esse efeito exigiria duas apurações dos mesmos insumos, com a regra como única diferença. A atribuição dos deltas desta frota fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2738–2745`, `:3011–3015`; `app/ponto/services/fechamento.py:2056–2060`; `app/ponto/services/diff_frota.py:7–12`.
- **Envelope.** A chamada prevista é `bin/sonda_leitura.sh --sombra <arquivo.py>`, com `SONDA_ARVORE=<cópia>/app` para selecionar esta árvore. O envelope usa o schema `juliani`, monta a árvore em leitura e tem escritas próprias de credencial, temporário e trilha. As leituras e comparações do Python ficam na transação, e `FIM_SONDA status=ok` sai depois do rollback. Execução na sombra, PKs, valores e contagens reais [nao verificado]. `bin/sonda_leitura.sh:84–95`, `:115–143`, `:216–240`, `:245–250`; `app/chamados/management/commands/medir_ramo_slot_celula.py:264–268`.

## 06/12 13:19 · sessao 754deb9d6991 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado | proximo: medir 11 e 12 na sombra já carimbada e registrar a diferença entre a data citada no R1 e a data usada pelo placar | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (CLAUDE.md:14–16,29–32), L-099, L-114 e L-123 (app/docs/LEIS.md:122,154,144).

### 1. Método do aval

O aval de 06/12 repete o método de 24/11 **uma execução real do `e6_oraculo` por competência**, com tabela e CSV do mesmo julgamento. ESTRUTURA + CADASTRO + BATIDA somam o total de divergências. O aval original pediu as comps 10 e 11. O novo pede 11 e 12 parcial. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

Os dois anexos cumprem o método. Cada um chama `call_command('e6_oraculo', ...)` uma vez e agrupa o CSV pela coluna `dono_da_divergencia` já preenchida pelo comando. A sonda lê o julgamento sem criar leitor próprio de dia, hora ou dono. A lista de ESTRUTURA traz os dias, e a atribuição de cada dia à obra dona fica para a leitura posterior, como no precedente de 04/12. `script_c11.py:8–26`, `script_c12.py:8–26`, `app/ponto/management/commands/e6_oraculo.py:378–404,425–451`, `app/docs/RELATO.md:1235,1244`.

### 2. Competência parcial

O comando aceita `mes=12, ano=2026` em curso. Para empresas com corte 21, a janela nominal é **21/11 a 20/12**. Em 06/12 o E6 pode comparar **de 21/11 até 06/12 inclusive**, pois chama o espelho no modo cujo teto é `hoje`. O laço percorre até o fim nominal, mas as **14 datas futuras**, de 07/12 a 20/12 nesse corte, só entram em `dia_sem_linha_no_espelho`. **Zero divergências por dia futuro.** O corte efetivo por empresa e a presença de fechamentos da comp 12 na sombra estão [nao verificado]. `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:276–280,296–338`, `app/ponto/services/espelho.py:1237–1238,1272–1279,1300–1305`.

A janela parcial permite o PRONTO. Os totais de 06/12 e a lista de dias ESTRUTURA com obra dona estão [nao verificado]. `aval_remede_r1_0612_1320.txt:1`, `app/ponto/management/commands/e6_oraculo.py:425–451`.

### 3. Envelope e portão

O envelope chama `sonda_leitura.sh --sombra`. A rota usa `sombra_db/sombra` com a role `leitor`, e os anexos marcam rollback no `finally`. A preparação sobe ou ajusta o Postgres de ensaio, sem restaurar o dump ou acessar o banco de prod. Credencial, grants, trilha e CSV temporário ficam fora do rollback. `envelope.sh:3–4`, `script_c11.py:6–12`, `script_c12.py:6–12`, `bin/sonda_leitura.sh:38–45,93–108,115–164,235–251`, `bin/sombra_db.sh:86–109`.

A sonda não toma a trava da sombra. O portão do deploy chama `sombra.sh --conferir`, que lê **`.sombra_stamp`**, exige dia atual e status `OK` e consulta `juliani.django_migrations` na sombra. `logs/fim/sombra.sh.-.<dia>` segue o formato do carimbo do cron. O estado do carimbo de hoje e da fila de pousos está [nao verificado]. O envelope imprime o retorno da sonda em `rc_sombra`, mas seu próprio retorno é o do `echo`. `bin/deploy.sh:132–149`, `bin/sombra.sh:81–83,542–565,568–595`, `bin/cron_run.sh:15–25`, `envelope.sh:4`.

### 4. Referência de 24/11

| Competência | Total | ESTRUTURA | CADASTRO | BATIDA | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 318 | 26 | 75 | 217 | `app/docs/BACKLOG.md:835` |
| 11/2026 | 391 | 37 | 79 | 275 | `app/docs/BACKLOG.md:835` |

A comparação direta com a rodada do aval é a da comp 11. Para 12/2026 em 24/11, a referência está [nao verificado]. `app/docs/BACKLOG.md:835`, `aval_remede_r1_0612_1320.txt:1`.

### 5. Placar e registro do achado

A frase **“termometro em dia”** sai de `veredito()` e é publicada no `ESTADO.md` por `bin/gerar_estado.py`. As ocorrências históricas no RELATO arquivado citam 09/10. O texto e a prova do R1 na cópia citam **24/11/2026**, 12 dias antes do aval. Já o campo `medido em` usa a maior data encontrada no nome dos arquivos da fonte declarada. O RELATO registra uma medição de **04/12/2026** nessa fonte, dois dias antes do aval. `app/core/placar_estrutural.py:126–135,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO-ARQUIVO.md:41090–41092`, `app/docs/RELATO.md:1244`.

Com `medido em 24/11`, o código daria **AMARELO**, pois vence a partir de sete dias. O achado comprovado é que o texto do R1 ainda cita 24/11 enquanto o RELATO registra 04/12 na fonte usada para a data. A saída publicada em 06/12 está [nao verificado]. O registro cabe no **RELATO de 06/12**, junto ao resultado do REMEDE-R1-0612, seguindo o precedente de `app/docs/RELATO.md:1244`. `app/core/placar_estrutural.py:64,133–135,660–697`, `app/docs/RELATO.md:401–402,1244`.

## 06/12 13:10 · sessao 8d8f739b6e94 · CURA-DE-FASE-NO-OP-APOS-FALHA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO com Django e PostgreSQL de teste, depois opus verificar | onde: app/escala/tests/test_cura_de_fase_virada_data.py:155  
leis lidas: L-001, L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-126 e L-128 (`app/docs/LEIS.md:59,60,65,71,72,122,125,138,144,147,150,155,157`), LEI-AKITA 7 e P13 (`CLAUDE.md:26,126,131`), RED-CERTO (`app/docs/PROMPTS.md:3224,3225,3258,3265`).

**Arquivos tocados**

- [app/colaboradores/services/vinculo.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/colaboradores/services/vinculo.py:330) — a falha da regeneração retroativa sai pelo `atomic` externo e desfaz o segmento. O censo usa a saída `RECUSADO` existente. `app/colaboradores/services/vinculo.py:170`, `app/ponto/management/commands/censo_fase_12x36.py:425`.
- [app/ponto/tests/test_cadastro_futuro_c3.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/ponto/tests/test_cadastro_futuro_c3.py:128) — RED antes da reescrita. Na base e no mutante, caiu na asserção com `Escala vinculada`, juíza `None` e uma chamada ao histórico. O recorte local sem banco passou com **108 testes**. `app/ponto/tests/test_cadastro_futuro_c3.py:159`, `app/ponto/tests/test_cadastro_futuro_c5e.py:1`.
- [app/escala/tests/test_cura_de_fase_virada_data.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/escala/tests/test_cura_de_fase_virada_data.py:155) — injeta a falha após a reescrita real e exige rollback de vínculos, células, carimbos, eventos e trilhas. A mesma lista deve aplicar na retomada e dar `NO_OP` sem chamar o executor na repetição seguinte. O ambiente falhou no import de `django.contrib`. Execução ORM na base, na cura e no mutante [nao verificado]. `app/escala/tests/test_cura_de_fase_virada_data.py:26,175,184,198,203,212`.

**Mutante.** Recolocar o `try/except Exception` em `app/colaboradores/services/vinculo.py:324–332`, com o handler da base `:334–335` que só registra o erro e segue. O RED sem banco caiu novamente em `app/ponto/tests/test_cadastro_futuro_c3.py:159`. No ORM, a asserção que deve cair exige `RECUSADO` em `app/escala/tests/test_cura_de_fase_virada_data.py:198` [nao verificado].

**Quem mais lê.** Os chamadores diretos do executor são o censo, a tela de vínculo, a troca pelo chat e a régua de defesa. A juíza consultada no `NO_OP` também alimenta o supra-juiz e o espelho. O vizinho citado em `alimentacao.py:269` é documentação da juíza. `app/ponto/management/commands/censo_fase_12x36.py:417,427`, `app/colaboradores/views.py:449`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/escala/regua_defesa.py:324`, `app/escala/servico_jornada.py:63`, `app/ponto/supra_juiz.py:174`, `app/ponto/services/espelho.py:272`, `app/escala/alimentacao.py:240,269`.

## 06/12 13:08 · sessao f11ebcf086c5 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: certificar o RED vigente e medir a frota 10/11 na sombra | onde: app/ponto/tests/test_feriado_um_juiz_porta.py:1253
leis lidas: DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval de 06/12 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

### 1. Confere do aval

**Nenhuma contradição com as leis vigentes consultadas.** CINCO item 1, L-085 e RAMO2-LEI-A atribuem o segundo par à jornada iniciada em D. A L-097 mantém a folga comum pendente sem autorização. A dobra de feriado segue o ciclo e o dia de início, conforme a emenda da L-086. A instrução anterior de pagar 4 h em D+1 está expressamente revogada pelo aval de 06/12. `app/docs/PROMPTS.md:3187`, `:3462`, `:3579`, `app/docs/LEIS.md:115–118`, `app/docs/CORTES.md:657`.

A L-113 permite o recálculo genérico fora da guarda e preserva a trilha e o TXT anterior. A L-092 segue protegendo a 09 na guarda. O aval desta obra exclui qualquer exportada e exige a lista por colaborador e rubrica antes do pouso. Esse prazo é condição expressa do aval, embora o rito geral do ESPELHO-ONLINE dispense a medição antecipada como portão. `app/docs/LEIS.md:125`, `:155–156`, `app/ponto/services/fechamento.py:38–51`, `app/docs/PROMPTS.md:3437`, `:3579`.

### 2. Motor e testes [nao verificado]

**Sim, pela leitura da cópia.** No cenário do RED, com vínculo único, escala certa, previsto zero, janela vigente e sem autorização, o vão de 5 h faz o segundo par herdar D. O laço usa D para consultar a folga e passa D à guarda. Como D é comum, a guarda zera as rubricas e registra **0 h HE100-feriado e duas pendências em D**, uma de **240 min às 18:00** e outra de **240 min às 03:00**. A partição também lê o dia publicado da jornada. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2729–2745`, `:1620–1675`, `:3011–3014`, `app/ponto/calculador/regras.py:398–431`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1213–1257`.

- O **RED alvo** é teste comum, sem `expectedFailure` ou `skip`. Confere zero no `FechamentoMensal` e a lista exata das duas pendências do motor. O controle parcial confere a pendência das 18:00. O inverso, com D feriado, exige 8 h, zero pendência e ambos os pares em D. Os três são testes comuns. `app/ponto/tests/test_feriado_um_juiz_porta.py:1182–1211`, `:1240–1257`.
- A virada confirmada `12x36 → 6x1` tem teste comum que exige 4 h no feriado de D+1. O RAMO2 também tem teste comum de herança e rubrica para o vão de 5 h. A fronteira de **6 h exatas** tem teste próprio e ficou em outra fatia. `app/ponto/tests/test_feriado_um_juiz_porta.py:1280–1283`, `app/ponto/tests/test_ramo2_heranca_vao.py:123–149`, `:377–395`, `app/docs/PROMPTS.md:3481`.

**obra = so prova e frota.** O diff de produção necessário para este caso é zero. O `!` v2 tinha escopo literal para implementar as 4 h revogadas. Qualquer outra intervenção no motor exige `!` específico. O registro antigo de dois `xfail` ficou desatualizado. Faltam a certificação dos testes vigentes e o DIFF nominal antes do pouso. Execução dos testes e identidade Git do HEAD da cópia [nao verificado]. `CLAUDE.md:170–173`, `app/docs/PROMPTS.md:3187`, `:3579`, `app/docs/BACKLOG.md:2296`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`, `:1280–1283`.

### 3. DINHEIRO

- **10/2026** saiu da guarda. O registro descreve pagamento manual sem TXT. Medir o DIFF pela L-113 e levar ao DP **pago × devido** por colaborador e rubrica. **11/2026 J.A.** é a competência corrente do recorte. A sonda registrada a encontrou aberta nas quatro empresas. A lista nominal da 11 faz parte do pronto. Estado atual de entrega por empresa e impacto desta obra [nao verificado]. `app/ponto/services/fechamento.py:38–51`, `app/docs/RELATO.md:1652`, `app/docs/BACKLOG.md:2123`, `:2296`.
- **Medida na sombra.** Usar o mesmo retrato e a janela de cada empresa, com a frota de `universo_da_competencia`. O comando real é `recalcular_fechamento --mes <mes> --ano 2026 --empresa <id> --apply`. Para medir, chamar na sombra a mesma função do comando e do botão, `recalcular_fechamento_mes(mes, 2026, empresa_id, somente_leitura=True, propagar_falha=True)`. O CLI sem `--apply` só fotografa o gravado. `app/ponto/management/commands/recalcular_fechamento.py:77–81`, `:110–132`, `app/ponto/views.py:1284`, `app/ponto/services/fechamento.py:626–650`, `:716–723`, `app/ponto/janelas.py:66–69`.
- **Entrega antes do pouso.** Publicar no RELATO a tabela completa por competência, empresa, `colNN` e rubrica, com **gravado, base reapurada, árvore candidata e deltas**. Incluir as rubricas canônicas, começando por `horas_extras_100_feriado`, e registrar linhas novas ou ausentes. Guardar o snapshot anterior por colaborador em `logs/FERIADO-L097-HERANCA-D1/reversao_antes.json` como caminho proposto. Para eventual aplicação autorizada, provar por hash a integridade das exportadas, inclusive a 09, e publicar a prova de frota depois. Lista, deltas, snapshot e hashes desta obra [nao verificado]. `app/ponto/services/diff_frota.py:7–12`, `:101–126`, `app/ponto/management/commands/recalcular_fechamento.py:32–71`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24`, `app/docs/PROMPTS.md:3579`.

## 06/12 13:08 · sessao ee45d8512ddb · INVENTARIO-GERADOR · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 06/12 13:06 · sessao 486cf826d69e · INVENTARIO-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: transcrever DESENHO, conferir sombra verde na sessao e pousar na vez | onde: app/docs/PROMPTS.md:3577  
leis lidas: app/docs/PROMPTS.md:3568,3569,3574,3575,3577 · .claude/skills/paradas-e-avais/SKILL.md:20 · .claude/skills/dinheiro-e-exportacao/SKILL.md:15 · app/docs/LEIS.md:155 · .claude/skills/codex-e-agentes/SKILL.md:28

### 1. Árvore e recibo da INV

**A árvore bate.** `git rev-parse 'cbd6437f9^{tree}'` na worktree indicada devolveu `991877187acce0ddec1036b0b188877d9460f543`, idêntica à do aval e à do APROVA c20. O aval estava na última linha na primeira leitura e segue na linha 3577 do PROMPTS vivo. `app/docs/PROMPTS.md:3577` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:1` · `/home/ronald/saas-hasner/.git/worktrees/wt-fila-inv-121050/HEAD:1`

A base comum é `30ed57d31`. Conferi o histórico até `55093e3de` e até `659cd8703`, o `main` vivo na última leitura. As mudanças desde a base ficaram em `app/docs/BACKLOG.md`, `app/docs/PROMPTS.md` e `app/docs/RELATO.md`. A INV muda `app/docs/FILA.md` e dez caminhos fora de `app/docs/`. A composição em memória do merge sobre `55093e3de` deu `85dea93e1d335263c061fb7e3a2882a311831c64`, com **zero diferenças fora de `app/docs/`** contra a árvore aprovada. O digest medido com o `main` como base bate com o recibo c20, `0ca0ee6ded14b96dfb2c1eefa961d17e8db5c4ce94cb9a45fbb38b412c4860ae`. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:4` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2243`

### 2. Linha que o B3 lê

Transcrição literal proposta da palavra do Ronald, testada no reconhecedor. Deve ficar em uma das **duas primeiras linhas úteis** do RELATO, abaixo de eventual faixa de censo. A frase `libera B3 ...` do aval precisa dessa forma para casar com o parser. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:804` · `bin/disjuntor.py:2346` · `bin/hook_stop_fila1.py:473` · `bin/hook_stop_fila1.py:500`

```text
DESENHO INVENTARIO-GERADOR: lei=juiz unico pergunta=A arvore aprovada no laudo c20 pode pousar? Sim, somente arvore=991877187acce0ddec1036b0b188877d9460f543, aval LIBERA-INVENTARIO-0612-1305 app/docs/PROMPTS.md:3577 logs/INVENTARIO-GERADOR/final/laudo_c20.md:1
```

A sessão marca o `PAREI` da INV como `RESPONDIDA por LIBERA-INVENTARIO-0612-1305 (06/12 13:05): antes: PAREI: ! b3-INVENTARIO-GERADOR | espera Ronald`. A linha `DESENHO` fica disponível para o B3 consumir. O reconhecimento de `DESENHO` não reescreve o `PAREI` nem grava `arvore_solta`, então a sessão confere a restrição literal de árvore antes do commit. O marcador atual `b3-INVENTARIO-GERADOR` também fica fora do padrão que o rearme automático marca. `app/docs/RELATO.md:5` · `.claude/skills/paradas-e-avais/SKILL.md:47` · `bin/disjuntor.py:1671` · `bin/disjuntor.py:1882`

O commit de etiqueta prova o OID, mas `_tree_da_obra` devolveu `False` para a INV. O pai alcançável `b1578ee5d` tem a mesma árvore e não declara `OBRA:`. Isso afeta a prova de soltura automática, não a via `DESENHO` do aval. A função citada como `_aprovacao_que_solta` aparece no código vivo como `_candidata_solta`, e o c20 declara que `ERRO-BOBO` não cabe. `bin/disjuntor.py:1298` · `bin/disjuntor.py:1682` · `bin/disjuntor.py:1731` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:3` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:9`

### 3. O que medir logo após o pouso [nao verificado]

- **REGEN-09 c8** ganhou APROVADO, `APROVA-DIFF` e `ERRO-BOBO` durante a conferência. A árvore `1c33ed9c57354c6887a823eb7239d74425ec6063` já contém a INV. A recomposição em memória depois da INV manteve essa árvore fora de `app/docs/`. Com a INV como base, o delta próprio da REGEN tem sete arquivos e `--digest-guardado` devolve `guardado=nenhum`. O recibo `1533aeb4…` cobre o diff combinado que ainda incluía o `bin/` da INV. **O pouso isolado da INV preserva a equivalência da árvore aprovada da REGEN.** `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:3` · `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:8` · `app/docs/RELATO.md:407` · `bin/disjuntor.py:2243`
- **E4B** estava na c45, com REPROVA no último laudo final encontrado. **EXPIRAÇÃO c9** teve inteira vermelha. A soltura da c8 para `d55026ffb088` já havia envelhecido na recomposição sobre `30ed57d31`, antes da INV. Nessas duas voltas, nenhuma soltura aprovada foi encontrada para o pouso da INV fazer caducar. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/final/laudo_c41.md:1` · `app/docs/RELATO.md:414` · `app/docs/RELATO.md:415` · `app/docs/RELATO.md:443`

Depois do pouso, releia os laudos e o topo do RELATO, liste o delta efetivo da INV e compare cada árvore aprovada com a árvore que a respectiva obra gravaria sobre a nova base. Diff vazio fora de docs preserva a equivalência da árvore. Se o novo delta tocar `bin/` ou `migrations/`, o digest precisa casar com o `APROVA-DIFF` daquela obra. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2223`

```bash
git diff-tree -r --no-renames --name-status "$pouso_inv^1" "$pouso_inv" -- . ':(exclude)app/docs/**'
git diff-tree -r --no-renames --name-status "$arvore_aprovada" "$arvore_recomposta" -- . ':(exclude)app/docs/**'
python3 -I -B bin/disjuntor.py --digest-guardado "$arvore_recomposta" "$pouso_inv"
```

### 4. Leis candidatas

- **DINHEIRO e exportada.** Nenhuma contradição encontrada. O c20 classifica a INV como mão única pelo caminho e registra que ela não move dinheiro. O aval libera o pouso da INV. As condições de apply e da competência guardada seguem aplicáveis à REGEN. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:8` · `app/docs/PROMPTS.md:3577` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:156`
- **Sombra.** Nenhuma contradição encontrada. `SOMBRA-DIVERGE-1-0612-0200` veda `--sem-sombra` sem palavra do Ronald, e `SOLTA-POS-JANELA-0612-0900` exige `--conferir` verde em cada pouso. O carimbo tem `OK`, `diverge=0`, `erros=0`. Nesta sessão, `--conferir` retornou 1 porque o acesso ao socket do Docker foi negado. **Verde do portão na hora do pouso: [nao verificado].** `app/docs/PROMPTS.md:3568` · `app/docs/PROMPTS.md:3569` · `.sombra_stamp:9` · `.sombra_stamp:14` · `.sombra_stamp:17` · `bin/sombra.sh:542` · `bin/sombra.sh:561`
- **APROVA-DIFF para `bin/`.** Nenhuma contradição encontrada. Os quatro caminhos de `bin/` da INV acionam o portão e o recibo c20 bate com o digest medido. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `.claude/skills/codex-e-agentes/SKILL.md:28` · `bin/disjuntor.py:2313`

## 06/12 13:05 · sessao 75160dd712df · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 73 | proximo: Code rodar a suite com as dependências, conferir os RED e mutantes e encaminhar ao opus verificador | onde: app/r.md:22  
leis lidas: LEI-AKITA, cláusula pétrea, L-020, L-099, L-113, L-123, L-124, L-126, L-128, RED-CERTO e cortes E4B. [Referências em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:2)

- **C7.** Os dois casos falhavam no import de `anexar_nota_de_lastro`. Corrigi esse dublê e o retorno de `dias_encerrados(motivos=True)`, que introduzia `enc:0` nas impressões. Os quatro testes passaram com as asserções intactas. Remover o horizonte da v5 ou a condição de fato novo produziu zero lavras nos casos respectivos. Suprimir `razoes_orfas` também derrubou a asserção da ata. [Dublês e asserções](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:117) · [Resultados dos mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:8) [nao verificado]
- **S4.** A chamada é o **escritor** do recálculo mensal solicitado pelo outbox. Declarei o evento e seu motivo no censo, preservando o teto de 12 para os demais sítios. O selo acusava `chamados/reconciliador.py:1648` fora do censo. Os três testes passaram com um dublê em memória de `SimpleTestCase`. Remover a entrada reproduziu a falha, e um leitor sintético também foi rejeitado. [Consumidor](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/chamados/reconciliador.py:1648) · [Gravação mensal](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/services/fechamento.py:1368) · [Censo e mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:10)

Na varredura nativa, **24 de 97 módulos passaram e 73 tiveram erros de importação**. O relatório lista os módulos e os pontos de falha, incluindo Django e `freezegun`. Suite completa, banco e efeito em produção **[nao verificado]**. [Varredura em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:20) [nao verificado]

## 06/12 13:04 · sessao 51b13facd3ec · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte Django e a inteira c10, conferir RED e mutantes, depois encaminhar ao opus | onde: app/manage.py:11  
leis lidas: LEI-AKITA (CLAUDE.md:8), L-025, L-026, L-085 e L-126 (app/docs/LEIS.md:76, :77, :117, :147), RED-CERTO e avais do construtor (app/docs/PROMPTS.md:3225, :3258, :3265).

**Rescisão.** As duas falhas eram regressões de comportamento. Os símbolos observados pelos testes continuavam no caminho, mas a guarda de presença da c9 retornava antes deles para a fixture desligada. `folha_manda` agora pede `para_apuracao=True` ao mesmo juiz e repassa o dia civil recebido. A consulta de presença continua vetando desligados, e o pareador continua recebendo as marcas pela porta `batidas_apuraveis`. `app/folha/tests/test_rescisao.py:40`, `app/ponto/turnos.py:2259`, `app/ponto/turnos.py:2343`, `app/relatorios/cartao_pela_celula.py:450`.

**RED e mutantes.** Executei os corpos dos dois testes com adaptadores locais para Django, ORM e a carga do espelho. Antes da cura, reproduziram `_turno_aberto_calc` chamado zero vezes e `False is not true`. Depois, ambos passaram com as asserções originais. Reaplicar a guarda de desligamento à apuração derrubou os dois. Trocar `hoje` por `agora.date()` derrubou o primeiro com `07/10` em vez de `06/10`. Ler `Batida.objects` diretamente derrubou o segundo com duas marcas em vez de uma. `app/folha/tests/test_rescisao.py:430`, `app/folha/tests/test_rescisao.py:431`, `app/folha/tests/test_rescisao.py:780`, `app/folha/tests/test_rescisao.py:782`.

**Diagrama.** Regenerei `ARQUITETURA.mmd` e `MAPA.md` pela função que o selo chama. Os 21 testes do selo passaram com o adaptador local. Nenhuma aresta mudou. O nó `tela` passou de 109 para 108 pendentes e a pergunta de turno vivo, de 9 para 8. A c9 passou a importar `turnos_abertos_de` nos leitores de presença, e o gerador refletiu a redução no contador. `app/core/tests/test_selo_diagrama_do_codigo.py:29`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/docs/ARQUITETURA.mmd:360`, `app/docs/MAPA.md:222`, `app/core/views.py:119`, `app/ponto/views.py:385`.

**Varredura.** Zero falhas nos três testes de período de rescisão e nos 25 testes de ponto executados localmente. O recorte Django parou antes da coleta por falta de `django.core`. As demais falhas e o resultado da inteira c10 ficam **[nao verificado]**. `app/folha/tests/test_rescisao_periodo.py:10`, `app/manage.py:11`. [Relato completo](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-125438/app/r.md)

## 06/12 13:02 · sessao 0a1fa7db6209 · NASCE-EM-ENTREGUE · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar NASCE-EM-ENTREGUE à fila própria fora da cerca | onde: app/docs/BACKLOG.md:2837  
leis lidas: L-113 (app/docs/LEIS.md:155) e L-113 x DINHEIRO 2 (app/docs/LEIS.md:156)

**Sim. `com_guarda + exportada_sem_guarda = 11 + 21 = 32 > 0`.** O grupo `usuarios` concentra **20 dos 32 casos (62,5%)**, com 7 `com_guarda` e 13 `exportada_sem_guarda`. `sistema:vigia_de_hora` responde pelos outros 12 e tem o maior total geral, 8.751. `sonda/anexos:4–14`

Na cópia, a regra da **fila própria fora da cerca** está no [BACKLOG.md:2837](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/BACKLOG.md:2837) e no [RELATO.md:5931](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/RELATO.md:5931). A linha 2836 é de `C6-PROJECAO-X-QVIVAS-ATO`. `app/docs/BACKLOG.md:2836`

As referências `sonda/anexos` apontam para o bloco fornecido, com o cabeçalho `sonda_leitura` na linha 1.

| Emissor | `com_guarda` | `exportada_sem_guarda` | `aberta` | Total | Fonte |
|---|---:|---:|---:|---:|---|
| `sistema:censo_fase_12x36` | 0 | 0 | 24 | 24 | `sonda/anexos:4` |
| `sistema:consumir_eventos_celula` | 0 | 0 | 26 | 26 | `sonda/anexos:5` |
| `sistema:detectar_ausencias` | 0 | 0 | 2 | 2 | `sonda/anexos:6` |
| `sistema:disparar_perguntas_competencia` | 0 | 0 | 5 | 5 | `sonda/anexos:7` |
| `sistema:lavrar_foto_folgas` | 0 | 0 | 2 | 2 | `sonda/anexos:8` |
| `sistema:marcar_foto_ausente_retro` | 0 | 0 | 102 | 102 | `sonda/anexos:9` |
| `sistema:processar_alertas_avancados` | 0 | 0 | 2 | 2 | `sonda/anexos:10` |
| `sistema:processar_alertas_turno` | 0 | 0 | 631 | 631 | `sonda/anexos:11` |
| `sistema:processar_cartorio` | 0 | 0 | 363 | 363 | `sonda/anexos:12` |
| `sistema:vigia_de_hora` | 4 | 8 | 8.739 | 8.751 | `sonda/anexos:13` |
| `usuarios` | 7 | 13 | 3.006 | 3.026 | `sonda/anexos:14` |
| **Total** | **11** | **21** | **12.902** | **12.934** | `sonda/anexos:4–14` |

**Controle do stderr.** `trilhas_excluidas {'conversa': 1}`, uma trilha excluída da matriz. O trecho fornecido termina nesse controle, sem linha de erro. `sonda/anexos:3–15`

Outros contadores, o código de saída e a correspondência entre o script executado e o texto do dossiê ficam [nao verificado].

## 06/12 13:01 · sessao 03d848beef42 · CURA-DE-FASE-NO-OP-APOS-FALHA · leitura · origem=Code

RESUMO: achado | proximo: abrir RED da falha de regeneracao retroativa no executor de vinculo | onde: app/colaboradores/services/vinculo.py:334  
leis lidas: L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-128 (`app/docs/LEIS.md:60`, `:65`, `:71`, `:72`, `:125`, `:122`, `:157`, `:155`, `:138`, `:144`, `:150`), P13 e LEI-AKITA 7 (`CLAUDE.md:126`, `:131`, `:26`), FAMILIA-FASE-12x36, VINCULO-LINHA-DO-TEMPO, E1 opção A e recusa sem vigência (`app/docs/PROMPTS.md:265`, `:272`, `:1409`, `:1450`), K9 e CURA-DE-FASE-1800 (`app/docs/CORTES.md:426`, `:607`).

# CURA-DE-FASE-NO-OP-APOS-FALHA · dossie_c1 · MÃO ÚNICA

A obra está registrada e a ordem viva manda serializar arquivos em comum. O RELATO confirma o lançamento de `vagas_c2`. A colheita nominal desta puxada e o hash `50ee59a6c44a941dc9e0d4912aa0c66721ae4539` ficaram [nao verificado]. Entrega em texto, em somente leitura. `app/docs/BACKLOG.md:2838`, `app/docs/BACKLOG.md:1982`, `app/docs/PROMPTS.md:3575`, `app/docs/RELATO.md:406`.

## 1. Mapa curto

- **Já faz no caminho íntegro.** `_curar` converte a virada ISO para `date`, pergunta `escala_vigente` e imprime `NO_OP` quando o vínculo devolvido começa na virada e tem a âncora proposta. O R2 usa a mesma lista duas vezes e confere a geradora da célula e os vínculos campo a campo. Na célula existente que ainda nomeia a geradora encerrada em D−1, a juíza devolve `None`. Dia sem célula ou sem geradora segue o caminho de vigência previsto pela própria juíza. `app/ponto/management/commands/censo_fase_12x36.py:400`, `app/escala/services_jornada.py:63` [nao verificado], `app/escala/servico_jornada.py:63`, `app/escala/alimentacao.py:281`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`.
- **Atravessa** `_curar` → `julgar_vinculo` → `executar_vinculo` → fechamento e absorção de vigências → regeneração retroativa pela porta da célula → suplemento futuro → reconciliação e trilha. O executor tem um `atomic` externo. Uma exceção capturada na chamada retroativa que deixe a transação utilizável permite seguir com o vínculo gravado e a célula velha. Na repetição, o juiz do cadastro pode dizer `no_op` para a linha já existente, mas `_curar` ainda chama o executor. Ele volta a fechar, absorver e salvar. `app/ponto/management/commands/censo_fase_12x36.py:423`, `app/colaboradores/services/vinculo.py:101`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:284`, `app/colaboradores/services/vinculo.py:318`.
- **Quanto se usa pela função real.** `_curar` tem uma entrada produtiva estática, sob `--curar`, com teto padrão de **5 colaboradores**. O cron das 07:38 usa `--lavrar`. O RELATO registra duas corridas de setembro antes da quebra, uma queda em 17/11 com zero escrita e a corrida real de 18/11 com **4 colaboradores, 76 células regeneradas e 32 chamados encerrados**. Frequência atual da falha retroativa e estoque atual de células afetadas [nao verificado]. `app/ponto/management/commands/censo_fase_12x36.py:34`, `app/ponto/management/commands/censo_fase_12x36.py:267`, `app/ponto/management/commands/censo_fase_12x36.py:371`, `app/config/crons.py:638`, `app/docs/RELATO.md:5901`, `app/docs/RELATO.md:5818`.

## 2. Censo fechado do ato

**Escritores.** Para esta cura, `executar_vinculo` grava o vínculo da virada, delega os fins a `fechar_vigencia` e a absorção a `absorver_vigencias_posteriores`. A âncora explícita faz a recalibração voltar sem escrita. A casa da proveniência da célula é `ponto/portas/celula.py`: nascimento em `gerar_celulas_periodo`, correção em `regenerar_celulas_vinculo`, edição humana em `editar_dia` e reversão por `dna_anterior` em `reverter_regeneracao_dia`. O FK também pode ficar nulo por `SET_NULL` na exclusão do vínculo. `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:242`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:281`, `app/colaboradores/services/vinculo.py:288`, `app/colaboradores/services/vinculo.py:644`, `app/colaboradores/services/vinculo.py:802`, `app/escala/utils.py:2244`, `app/ponto/portas/celula.py:285`, `app/ponto/portas/celula.py:318`, `app/ponto/portas/celula.py:331`, `app/ponto/portas/celula.py:683`, `app/ponto/portas/celula.py:897`, `app/ponto/portas/celula.py:998`, `app/escala/models.py:1703`.

**Entradas do executor.** Quatro chamadas diretas. Tela, chat e régua de defesa respeitam o `no_op` do juiz do cadastro antes de invocar o executor. No comando de fase, a juíza do dia decide o `NO_OP` e, se ela calar, o comando chama o executor mesmo com `v['acao'] == 'no_op'`. `app/colaboradores/views.py:442`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/escala/regua_defesa.py:319`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/ponto/management/commands/censo_fase_12x36.py:425`.

**Chamadas à regeneração.** São **16 sítios diretos em 10 arquivos**, por varredura estática de código Python fora de testes e migrações, incluindo o reexport do comando. A implementação é `app/ponto/portas/celula.py:137` e o reexport está em `app/ponto/management/commands/gerar_celulas.py:13`.

| Chamador | Sítio |
|---|---|
| Executor de vínculo, alteração de feriado no vínculo, alteração de município do posto | `app/colaboradores/services/vinculo.py:331`, `:918`, `:967` |
| Correção retroativa por comando | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` |
| Sinais de vigência e âncora | `app/escala/signals.py:73`, `:125` |
| Relavra da foto de folgas e correção de folgas | `app/escala/folgas.py:308`, `:408`, `:414` |
| Propagação de template | `app/escala/services/cadastro_tipo.py:352` |
| Escala automática e desfazimento | `app/escala/services/escala_auto_executor.py:107`, `:147` |
| Suplemento futuro do cadastro | `app/ponto/services/cadastro_futuro.py:58` |
| Regeneração autorizada em exportada | `app/ponto/portas/regen_exportada.py:185` |
| Gerador, manutenção de hoje | `app/ponto/management/commands/gerar_celulas.py:323` |
| Casca de regeneração de um dia, usada pelo apply e pelo diff COL900 | `app/ponto/portas/celula.py:829`, `app/ponto/management/commands/aplicar_col900.py:236`, `app/ponto/management/commands/diff_col900.py:72` |

**Quem lê o `None` deste estado.**

| Leitor | Consequência no caminho |
|---|---|
| Censo da fase | Exclui o dia do agrupamento 12x36. Se nenhum dia responder, pula a linha. `app/ponto/management/commands/censo_fase_12x36.py:157` |
| Repetição da mesma lista em `_curar` | `escala_vigente` entrega à juíza a geradora nomeada. `None` impede o `NO_OP` e a linha cai na porta de vínculo. `app/escala/servico_jornada.py:46`, `app/escala/servico_jornada.py:61`, `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417` |
| Suplemento futuro e gerador de hoje | O suplemento de atributo admite o dia com `None` no universo estritamente futuro. A manutenção de hoje pula `None`. O gerador de período cria a célula ausente e pode completar DNA histórico nulo. A célula antiga com DNA e geradora já gravados fica para a porta de correção. `app/ponto/services/cadastro_futuro.py:22`, `app/ponto/services/cadastro_futuro.py:49`, `app/ponto/management/commands/gerar_celulas.py:321`, `app/ponto/portas/celula.py:997` |
| Diagnóstico do dia, espelho, fechamento e cartório | O supra-juiz aproveita `None` para alimentar o diagnóstico de cadastro com a célula e a demissão. O espelho consulta a mesma juíza. O fechamento deixa de atribuir esse dia à geradora na primeira passagem por dono. O cartório recebe lista vazia de marcos nessa leitura. `app/ponto/supra_juiz.py:174`, `app/ponto/supra_juiz.py:185`, `app/ponto/supra_juiz.py:194`, `app/ponto/services/espelho.py:272`, `app/ponto/services/fechamento.py:235`, `app/ponto/services/cartorio.py:925`, `app/ponto/services/cartorio.py:940` |
| Auditoria e lavra da fase | O auditor consulta a juíza para identificar geradora fora da vigência. A reabertura da lavra de fase lê os carimbos da célula, inclusive `regenerada_em`. `app/chamados/management/commands/auditar_invariantes_chamados.py:390`, `app/escala/services/fase_12x36.py:151`, `app/escala/services/fase_12x36.py:188` |

O censo fecha as chamadas de regeneração e as **duas decisões de leitura dentro da cura de fase**. O resultado também circula pelas cascas gerais da juíza, incluindo o carregador de pares e a carga de turnos. O inventário transitivo de todas as telas, relatórios e consumidores a jusante ficou [nao verificado]. Em vínculo novo, os sinais de vigência e âncora pulam `created`. Ao salvar vínculo existente, eles podem regenerar se o respectivo campo mudar e também capturam falhas do passado. Isso exige fixture separada para atribuir a falha ao sítio certo. `app/escala/alimentacao.py:329`, `app/escala/alimentacao.py:342`, `app/escala/alimentacao.py:370`, `app/ponto/turnos.py:3276`, `app/escala/signals.py:54`, `app/escala/signals.py:76`, `app/escala/signals.py:111`, `app/escala/signals.py:128`.

## 3. Leis herdadas

| Lei | Obrigação para a volta |
|---|---|
| **L-020, célula soberana, e P13** | Dia e marcos são dados com DNA congelado. A escrita automática passa pela porta da célula. A mão humana fica identificada por `origem='editada'`. `CLAUDE.md:126`, `CLAUDE.md:131`, `app/docs/LEIS.md:71` |
| **Exceção formal de 16/08** | Passado errado por cadastro pode ser corrigido por `regenerar_celulas_vinculo`. A célula registra `dna_anterior`, `regenerada_em` e `regeneracoes` na reescrita em jogo. `app/ponto/portas/celula.py:137`, `app/ponto/portas/celula.py:322`, `app/escala/models.py:1715` |
| **L-007 e LEI-AKITA 7** | Um escritor canônico por estado, tripwire, ato crítico com usuário, antes/depois e motivo. Log de erro identifica falha. A trilha do ato identifica a mudança efetivada. `CLAUDE.md:26`, `app/docs/LEIS.md:65`, `app/ponto/portas/celula.py:395` |
| **L-002, L-021, E1 opção A e L-099** | A juíza decide pela geradora nomeada dentro da vigência. Fora dela, `None` preserva o diagnóstico de cadastro. A falha técnica de concluir o ato é o defeito estrutural desta obra. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/docs/PROMPTS.md:1409`, `app/docs/LEIS.md:72`, `app/docs/LEIS.md:122` |
| **Família de fase e linha do tempo** | O ato aceito fecha a vigência anterior em D−1, regenera e re-julga com trilha. A repetição de cura concluída deve dar `NO_OP`. Uma reaplicação indevida pode absorver as vigências posteriores. `app/docs/PROMPTS.md:265`, `app/docs/PROMPTS.md:272`, `app/docs/RELATO.md:5900` |
| **K9, L-092 e L-113 × DINHEIRO 2** | Preservar a guarda de célula vigente, que distingue TXT entregue e holerite publicado da pessoa, e o regime próprio do fechamento guardado. O corte de REGEN-09 tem universo e exceção nominais. `app/docs/CORTES.md:426`, `app/folha/export.py:702`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:3562` |

## 4. Contrato de entrada

- **Fonte e unidade.** Uma lista `_auto` produzida pelo censo, com uma linha por colaborador × competência e um segmento a aplicar por virada. O previsto vem de `eh_dia_trabalho` sobre as células, o realizado de `turnos_do_colab`, a hipótese de `_previsto_do_template`. Campos usados por `_curar`: `colab`, `competencia`, `virada` e `proposta_ancora`. Virada e âncora saem em ISO. A consulta da juíza recebe `date`, o POST mantém o formato da porta. `app/ponto/management/commands/censo_fase_12x36.py:98`, `:174`, `:203`, `:213`, `:224`, `:371`, `:402`, `:417`, `:423`.
- **Universo, escala e exclusões.** Seleção com no mínimo seis plantões, paridade do cadastro abaixo de 90% e proposta de pelo menos 90%. Janelas reabertas ficam fora da cura. Linha sem virada fica fora da execução. O teto conta colaboradores, os segmentos entram por virada crescente e a execução exige autor ativo capaz de assinar. `app/ponto/management/commands/censo_fase_12x36.py:254`, `:339`, `:367`, `:371`, `:402`.
- **Entrada do escritor.** Vínculo alvo, intervalo inclusivo `[virada, hoje]`, autor, motivo, `barrados`, `julgados` e `hoje` da borda, com `estender_horizonte=False`. A porta conta células alteradas. Zero pode significar igualdade, falta de vigência declarada ou dias excluídos pelas guardas. O suplemento futuro tem recorte próprio. `app/colaboradores/services/vinculo.py:190`, `:321`, `:331`, `:341`, `app/ponto/portas/celula.py:137`, `:163`, `:178`, `:309`, `:322`, `:421`, `app/ponto/services/cadastro_futuro.py:22`.
- **Prova do estado.** Comparar vigências e células campo a campo, inclusive geradora, DNA e carimbos. Confirmar a virada pela função real `escala_vigente`. O JSON de reversão é gravado antes da execução e do `NO_OP`, fora do `atomic` do executor. A colisão de nome por minuto já tem item próprio. `app/escala/tests/test_cura_de_fase_virada_data.py:134`, `:145`, `app/ponto/management/commands/censo_fase_12x36.py:380`, `:397`, `app/colaboradores/services/vinculo.py:170`, `app/docs/BACKLOG.md:2839`.

## 5. Matriz de transições e REDs

A decisão técnica proposta para a falha nova é usar o `atomic` externo existente para desfazer o segmento quando a regeneração necessária falhar. O comando deve tornar a falha observável. Se o ato foi desfeito, a próxima tentativa é uma aplicação efetiva. O `NO_OP` é devido na primeira repetição **depois que a cura se completou**. O suplemento futuro já tem um teste de contrato de propagação e rollback com dublê. `app/colaboradores/services/vinculo.py:170`, `:318`, `:336`, `app/ponto/management/commands/censo_fase_12x36.py:418`, `app/ponto/tests/test_cadastro_futuro_c3.py:118`, `.claude/skills/paradas-e-avais/SKILL.md:35`.

| Caso | RED e asserção de aceite |
|---|---|
| **R1. Falha antes de reescrever o passado** | Começar com célula `gerada` do vínculo velho e injetar exceção na regeneração retroativa do executor, depois de ele gravar a nova vigência. Exigir falha observável, sem recibo de cura, e igualdade do estado de negócio anterior para vínculos, células e trilhas de sucesso. O retorno normal após só registrar o erro deve derrubar o RED. `app/colaboradores/services/vinculo.py:170`, `:288`, `:331`, `:334`, `app/ponto/management/commands/censo_fase_12x36.py:425` |
| **R2. Falha depois de começar a regeneração** | Injetar falha após uma escrita real de célula e antes de concluir o ato. Conferir rollback do vínculo, da célula, dos três carimbos e dos efeitos transacionais do segmento. Usar banco no RED para provar a fronteira entre o `atomic` interno da reescrita e o externo do vínculo. `app/ponto/portas/celula.py:250`, `:330`, `:395`, `:417`, `app/colaboradores/services/vinculo.py:170` |
| **R3. Mesma lista depois de rollback** | Retirar a injeção. A tentativa seguinte deve aplicar pela porta, a célula deve nomear o vínculo certo e a juíza deve devolver início e âncora esperados. Repetir a lista mais uma vez e exigir `NO_OP`, zero nova entrada no executor e snapshots iguais. O R2 existente já cobre a parte íntegra. `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `:134`, `:145` |
| **R4. Estado parcial legado** | Montar vínculo da proposta já gravado, célula ainda apontando para o vencido e uma vigência posterior válida. Pré-condição pela função real: juíza retorna `None`. Exigir que a repetição preserve cada vigência e explicite a pendência se a célula continuar divergente. Onde houver correção demonstrada e admissível, ela passa pela porta canônica da célula, com seu próprio registro de ato. Um `NO_OP` com `None` ou uma nova absorção derruba o RED. `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/colaboradores/services/vinculo.py:119`, `:254`, `:791`, `app/ponto/portas/celula.py:137` |
| **R5. Duas viradas e falha na primeira** | Fixar D1 e D2 do mesmo colaborador, mais uma linha independente. Fazer D1 falhar e repetir a lista. Exigir que a retomada de D1 preserve qualquer D2 já confirmada, com a saída indicando o que ficou pendente. Verificar separadamente a linha independente. A ordem atual é crescente e o laço segue depois de imprimir `RECUSADO`. `app/ponto/management/commands/censo_fase_12x36.py:339`, `:400`, `:425`, `app/colaboradores/services/vinculo.py:254`, `app/docs/PROMPTS.md:272` |
| **R6. Lavra barra a virada** | Cobrir TXT entregue e holerite publicado por pessoa. Exigir célula e gravado protegido intactos, com dia e autoridade do barrado visíveis na saída. A CLI recorta a mensagem atual em 120 caracteres. Peça a guarda real na fixture e confira a razão completa para o dia alvo. `app/folha/export.py:702`, `app/ponto/portas/celula.py:309`, `:421`, `app/colaboradores/services/vinculo.py:344`, `app/ponto/management/commands/censo_fase_12x36.py:428` |
| **R7. Edição humana, recusa de vigência e zero legítimo** | Três fixtures. Célula `editada` conserva seus campos. Vínculo sem vigência declarada devolve recusa motivada. Célula gerada já igual pode produzir zero alterações com leitura coerente da juíza. Um teste que trate todos os zeros como cura ou todos como exceção deve falhar. `app/ponto/portas/celula.py:140`, `:178`, `:317`, `:322`, `:427`, `app/escala/alimentacao.py:281` |
| **R8. Controles da juíza e da trilha** | Preservar R3/R4/R5 existentes para início, âncora e inativo que a juíza aceita. Em correção efetiva, verificar autor, motivo, antes/depois e carimbos no ato. A captura de falha de trilha e as capturas de re-julgamento e agendamento são sítios distintos da exceção em `executar_vinculo`. `app/escala/tests/test_cura_de_fase_virada_data.py:155`, `:175`, `:196`, `CLAUDE.md:26`, `app/ponto/portas/celula.py:330`, `:395`, `:413`, `:500`, `:516`, `app/colaboradores/services/vinculo.py:334` |

O RED principal deve falhar pela asserção esperada na base e voltar a falhar com o mutante que restaura a captura e a continuação. Em R1, usar criação de vínculo para que os dois sinais de `post_save` não façam uma segunda regeneração do passado. A matriz é de aceite para construção. Execução dos REDs com banco [nao verificado]. `app/docs/PROMPTS.md:3224`, `app/docs/PROMPTS.md:3225`, `app/escala/signals.py:54`, `app/escala/signals.py:111`.

## 6. Padrão nomeado

`padrao=celula soberana` é o alias registrado de **Single Source of Truth / Aggregate Root**. O vínculo explica qual cadastro deveria reger o dia. A porta efetiva a correção na célula e a juíza confirma o que o leitor pode afirmar. O P13 e a L-007 mantêm essa escrita na mesma casa. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:144`, `CLAUDE.md:126`, `app/escala/alimentacao.py:240`.

## 7. Arquivos candidatos × obras em voo

O recorte de construção indicado é `app/colaboradores/services/vinculo.py` para a falha, `app/ponto/management/commands/censo_fase_12x36.py` para a saída e a reentrada, e `app/escala/tests/test_cura_de_fase_virada_data.py` para a prova. `app/escala/signals.py` entra na revisão do caso de vínculo existente. A alteração desses arquivos é uma indicação de sítio, sujeita ao RED e à conferência dos diffs em voo. `app/colaboradores/services/vinculo.py:318`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `app/escala/signals.py:54`, `app/escala/signals.py:111`, `app/docs/PROMPTS.md:3575`.

| Voo | Arquivos reservados e cruzamento |
|---|---|
| **E4B** | `app/chamados/models.py`, `app/ponto/portas/celula.py`, `app/escala/services/cadastro_tipo.py`, `app/ponto/services/fechamento.py`. A cura chama a porta de célula. Se o RED exigir editar o escritor compartilhado, entra em série. O recálculo da regeneração já tem encaminhamento próprio na E4B. `app/docs/RELATO.md:5`, `:414`, `:415`, `:417`, `app/docs/PROMPTS.md:3575` |
| **REG** | `app/ponto/portas/regen_exportada.py` e `app/ponto/services/fechamento.py` no previsto da 09. O recorte da cura usa a regeneração 

[truncado em 20000 de 23408 caracteres]

## 06/12 13:00 · sessao 3734360e2e70 · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda de leitura em juliani | onde: app/docs/BACKLOG.md:2836
leis lidas: L-050/O44 (`app/docs/LEIS.md:91`, `app/docs/RELATO.md:8953`), L-092 (`app/docs/LEIS.md:125`), L-113 × DINHEIRO 2 (`app/docs/LEIS.md:155–156`), F1C4-3-EMISSORES (`app/docs/PROMPTS.md:1719`), RESPOSTAS-1711-1750 item 1 (`app/docs/PROMPTS.md:2489`, `app/docs/RELATO.md:5942`).

## Mapa curto

A ORDEM-VIVA-0612-1210 manda puxar o bloco estrutural depois das vagas nomeadas, e o RELATO registra o despacho de `vagas_c2`. A puxada específica de NASCE-EM-ENTREGUE em `vagas_c2` está [nao verificado] na árvore consultada. `app/docs/BACKLOG.md:1982` · `app/docs/RELATO.md:406`

A medição anterior encontrou **1.845 de 13.909 perguntas de fato** com o dia em competência entregue **na hora da consulta**. Eram 13.910 trilhas, com uma conversa, zero duplicadas e zero sem objeto. Das 1.845, 1.804 estavam atribuídas a `sistema:processar_cartorio`. O número ao nascer segue [nao verificado]. `app/docs/BACKLOG.md:2836` · `app/docs/RELATO.md:5923`

## Censo de escritores e leitores

| Superfície | Escritores e leitores |
|---|---|
| Nascimento e trilha | `abrir` e `abrir_conversa` convergem em `_nascer`. O reuso retorna antes da trilha. O INSERT novo emite `pergunta_emitida` via `registrar_log` → `core.observ.evento`. A tela de auditoria lê `LogAuditoria` e o selo verifica uma trilha para duas chamadas idênticas. `app/chamados/models.py:3273–3325,3509–3532` · `app/core/auditoria.py:17–26` · `app/core/observ.py:94–102,137–152` · `app/core/views.py:709–737` · `app/chamados/tests/test_porta_pergunta_identidade.py:162–176` |
| Entradas da porta | Quatro chamadas diretas de fato, duas em `disputa_emissao` e duas em `declaracao_texto`. Três de conversa, duas em `disputa_emissao` e uma em `acoes_disputa`. `app/chamados/services/disputa_emissao.py:448,453,851,1385` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` |
| Emissores a montante | Cartório, vigia de hora e consumidor de eventos chegam à fábrica da célula. Há também entradas pelas APIs de batida, triagem e foto retroativa. `reconciliar_chamados` aparece como ator na medida anterior e o comando na revisão consultada é um vigia de leitura. `app/ponto/management/commands/processar_cartorio.py:65` · `app/ponto/services/cartorio.py:1104,2173` · `app/ponto/services/vigia_de_hora.py:183–186` · `app/chamados/reconciliador.py:1545` · `app/chamados/services/fabrica_da_celula.py:288–301` · `app/api/views.py:775` · `app/api/views_core.py:767` · `app/ponto/services/triagem_batida.py:734` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` · `app/docs/RELATO.md:5923` · `app/chamados/management/commands/reconciliar_chamados.py:16–29` |
| Destino e consumo | A fábrica emite a pergunta ou escreve a Pauta DP pela porta de Pautas. `motivos_que_o_evento_deixou` lê o mesmo predicado e a mesma deduplicação. O contador de fio mudo ainda lê os motivos antes do desvio, divergência já registrada. O app e a tarefa do dia leem a vida da pergunta pelo C6. `app/chamados/services/fabrica_da_celula.py:210–245,251–285` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–119,181–189` · `app/docs/BACKLOG.md:2678` · `app/chamados/services/pergunta_no_app.py:45–79` · `app/chamados/services/tarefa_do_dia.py:671–688` |
| Exportação e guarda | A exportação web e a regeração usam `ExportacaoDominio.registrar`. A regeração invalida o anterior com trilha, preservando o registro. K6 lê a versão vigente por empresa e competência. A guarda de fechamento exige linha cadastrada e exportação vigente da mesma empresa. `app/folha/views.py:254–270` · `app/folha/management/commands/regerar_txt_dominio.py:121–129` · `app/folha/models.py:143–188` · `app/folha/export.py:661–699` · `app/ponto/services/fechamento.py:1826–1838` |

## Destino e decisão de fila

**DECIDIDO PELA LEI L-050/O44 e F1C4-3-EMISSORES.** `limbo_vai_a_pauta` manda **limbo com motivo e competência entregue** para a **Pauta DP**, com dia e motivo, antes de emitir pergunta ao colaborador. Dia de trabalho confirmado segue podendo perguntar. A L-113 permite que chamado nasça em competência já paga, e RESPOSTAS-1711-1750 põe a inserção da pergunta fora da cerca B2. `app/docs/RELATO.md:8953,5942` · `app/chamados/services/fabrica_da_celula.py:210–231,268–285` · `app/docs/LEIS.md:155`

A **L-092** dá destino à diferença do gravado protegido, com os dois números na Pauta DP. A **L-113 × DINHEIRO 2** limita essa proteção às competências com linha de guarda. Fora dela, vale o recálculo genérico, com preservação do TXT anterior, DIFF antes de ato de frota e aviso ao DP se os números mudarem. A fórmula **“exportada = Pauta DP”** se aplica ao limbo entregue e aos casos expressamente encaminhados, como o sinal C13. `app/docs/LEIS.md:125,155–156` · `app/chamados/services/fabrica_da_celula.py:210–231` · `app/ponto/services/par_relampago_na_lista.py:24–26`

**Perguntas de lei para esta volta: 0.** Pelo aval, `com_guarda + exportada_sem_guarda > 0` põe a investigação em **fila própria, fora da cerca**. A soma mede nascimentos em competência entregue. Para identificar quais eram limbo, seria preciso comprovar `trabalha=None` no ato, valor que a trilha de emissão não carimba. `app/docs/BACKLOG.md:2836` · `app/docs/PROMPTS.md:2489` · `app/chamados/models.py:3524–3528` · `app/chamados/services/fabrica_da_celula.py:223–231`

## Contrato de entrada

- **Fonte** — `LogAuditoria` com `acao='pergunta_emitida'` e `modelo='PerguntaDisputa'`. `criado_em` é o instante e `dia=` da descrição é o dia registrado na emissão. O dia da pergunta pode ser rechaveado depois. A competência é o mês e ano do fim de `janela_atual(dia, empresa)`. `app/core/models.py:295–307` · `app/chamados/models.py:3431–3459,3524–3528` · `app/chamados/services/vigia_fio.py:839–861`
- **Unidade** — Uma pergunta de fato por `objeto_id`, pela primeira trilha em ordem `(criado_em, pk)`. O emissor é o comando em `ator` ou o grupo `usuarios` quando há autoria humana. A ausência de autoria fica em `sem_atribuicao`. `app/chamados/models.py:2916–2924,3509–3532` · `app/core/observ.py:22–32,112–127`
- **Universo** — Tenant `juliani`, 30 dias em `[fim − 30 dias, fim)`, por horário da trilha. Para cada tripla `(empresa, mês, ano)`, a sonda escolhe o último TXT com `gerado_em < criado_em`, desempata por maior `pk` e **depois** testa a invalidação. Pelo literal “não invalidada antes”, igualdade em `invalidada_em` entra. Uma versão anterior substituída continua fora. `bin/sombra.sh:502–505` · `app/docs/BACKLOG.md:2836` · `app/folha/models.py:75–102,120–137,192–200` · `app/folha/export.py:669–699`
- **Exclusões e limites** — Conversas, duplicatas, alvos ausentes e casos sem dia ou identidade recuperável saem em contagens de controle. A trilha é parcial. A sonda usa **empresa e corte do cadastro disponível**, pois a emissão não os fotografa e ambos podem mudar. A classe `com_guarda` cruza a exportação histórica com a **linha da guarda nesta revisão**, que lista 09/2026. Sem TXT vigente no instante, a classe é `aberta`, mesmo quando a chave consta na guarda. `app/chamados/models.py:2916–2924,3524–3531` · `app/core/observ.py:128–152` · `app/colaboradores/views.py:545–549,1389–1390,1462–1484` · `app/ponto/services/par_relampago_na_lista.py:68–77` · `app/ponto/services/fechamento.py:38–52,1826–1838`

## Texto da sonda

Corpo para o Django shell já aberto no schema `juliani` com conexão de leitura. A saída padrão é a matriz CSV por emissor e classe. As exclusões vão para `stderr` em contagens agregadas. Ambos os fluxos omitem nomes, CPF e identificadores individuais. Execução no tenant e resultado histórico [nao verificado]. `bin/sombra.sh:502–505` · `bin/sonda_leitura.sh:223–240` · `app/core/observ.py:112–127`

```python
import csv
import re
import sys
from bisect import bisect_left
from collections import Counter, defaultdict
from datetime import date, timedelta
from operator import itemgetter
from types import SimpleNamespace

from django.db import connection
from django.db.models import OuterRef, Subquery
from django.utils import timezone

from chamados.models import PerguntaDisputa
from core.models import LogAuditoria
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.services.fechamento import GUARDA_COMPETENCIA

if connection.schema_name != "juliani":
    raise SystemExit("Abra o shell no schema juliani.")

fim = timezone.now()
inicio = fim - timedelta(days=30)
origem = LogAuditoria.objects.filter(acao="pergunta_emitida", modelo="PerguntaDisputa")
janela = origem.filter(criado_em__gte=inicio, criado_em__lt=fim)
primeiro_log = origem.filter(objeto_id=OuterRef("objeto_id")).order_by("criado_em", "pk")
logs = janela.annotate(primeiro_pk=Subquery(primeiro_log.values("pk")[:1]))
perguntas = {
    pk: (conversa, colab, empresa, corte)
    for pk, conversa, colab, empresa, corte in PerguntaDisputa.objects.filter(
        pk__in=janela.order_by().values("objeto_id")
    ).values_list(
        "pk", "conversa", "colaborador_id", "colaborador__empresa_id",
        "colaborador__empresa__dia_inicio_competencia",
    )
}

formato = re.compile(r"^HX-LOG-EMISSAO: colab=([0-9]+) motivo=.+? dia=(\d{4}-\d{2}-\d{2}) disputa=")
comando = re.compile(r"sistema:[a-z][a-z0-9_]*")
exclusoes = Counter()
chaves = set()
nascimentos = []
linhas = logs.order_by().values_list(
    "pk", "primeiro_pk", "objeto_id", "criado_em", "descricao", "ator", "usuario_id"
)

for pk, primeiro_pk, alvo, instante, descricao, ator, usuario in linhas.iterator(chunk_size=2000):
    if alvo is None:
        exclusoes["sem_objeto_id"] += 1
        continue
    if pk != primeiro_pk:
        exclusoes["trilha_duplicada"] += 1
        continue
    if alvo not in perguntas:
        exclusoes["alvo_ausente"] += 1
        continue
    conversa, colab, empresa, corte = perguntas[alvo]
    if conversa:
        exclusoes["conversa"] += 1
        continue
    marca = formato.match(descricao)
    if marca is None:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    try:
        dia = date.fromisoformat(marca[2])
    except ValueError:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    if colab != int(marca[1]) or empresa is None:
        exclusoes["sem_empresa_confirmavel"] += 1
        continue

    fim_comp = janela_atual(dia, SimpleNamespace(dia_inicio_competencia=corte))[1]
    chave = (empresa, fim_comp.month, fim_comp.year)
    emissor = "usuarios" if usuario is not None else "sem_atribuicao"
    if ator:
        emissor = ator if comando.fullmatch(ator) else "ator_fora_do_formato"
    chaves.add(chave)
    nascimentos.append((emissor, chave, instante))

historico = defaultdict(list)
exportacoes = ExportacaoDominio.objects.filter(
    empresa_id__in={empresa for empresa, mes, ano in chaves},
    mes__in={mes for empresa, mes, ano in chaves},
    ano__in={ano for empresa, mes, ano in chaves},
    gerado_em__lt=fim,
).order_by("gerado_em", "pk").values_list(
    "empresa_id", "mes", "ano", "gerado_em", "invalidada_em",
)
for empresa, mes, ano, gerado, invalidada in exportacoes.iterator(chunk_size=2000):
    if (empresa, mes, ano) in chaves:
        historico[empresa, mes, ano].append((gerado, invalidada))

classes = ("com_guarda", "exportada_sem_guarda", "aberta")
contagens = defaultdict(Counter)
for emissor, chave, instante in nascimentos:
    versoes = historico[chave]
    indice = bisect_left(versoes, instante, key=itemgetter(0)) - 1
    vigente = indice >= 0 and (versoes[indice][1] is None or versoes[indice][1] >= instante)
    classe = "aberta"
    if vigente:
        classe = "com_guarda" if chave[1:] in GUARDA_COMPETENCIA else "exportada_sem_guarda"
    contagens[emissor][classe] += 1

saida = csv.writer(sys.stdout)
saida.writerow(("emissor", *classes))
for emissor, contagem in sorted(contagens.items()):
    saida.writerow((emissor, *(contagem[classe] for classe in classes)))
print("trilhas_excluidas", dict(sorted(exclusoes.items())), file=sys.stderr)
```

_10935 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
